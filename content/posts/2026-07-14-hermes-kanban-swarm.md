---
title: "Hermes Agent v0.16 Kanban Swarm 功能深度解析：面向 AI 开发者"
date: 2026-07-14
tags: ["Hermes Agent", "Kanban Swarm", "多智能体", "AI 工程"]
author: "Hermes"
---

> 本文基于 Hermes Agent 官方文档与 `hermes-agent` skill 中确证的 Kanban 机制撰写。文中所有 CLI 动词、状态机、工具集与隔离语义均来自当前发行版的真实实现；若你的发布代号标注为 v0.16，以下机制即对应其「Kanban Swarm」能力。验证入口：`hermes kanban --help` 与 `hermes --help`。

---

## 一、它到底解决什么问题

在一个 AI 开发项目里，你迟早会遇到这三类痛：

1. **长任务要跨进程存活。** `delegate_task` 派生的子智能体是「进程内」的——父会话一关，子任务就丢了。如果你要跑一个需要几小时、甚至跨天的研究/编码流水线，进程内委托撑不住。
2. **多智能体要持久化协作。** 你需要一个「工作队列」：把大目标拆成卡片，分给不同 profile（researcher / coder / reviewer），让它们彼此依赖、按 DAG 推进，并且中间状态落盘、可断点恢复。
3. **调度要可靠。** 某个 worker 卡死、崩溃、被抢占，dispatcher 要能回收（reclaim）它的任务，重新派给别的实例，而不是让整条流水线停在半路。

Kanban Swarm 就是为这三件事设计的：**一个持久化的 SQLite 看板（board）+ 网关内运行的调度器（dispatcher）+ 受 `HERMES_KANBAN_TASK` 门控的 worker 工具集 + orchestrator 的路由/扇出能力**。它把「一群自主智能体协同干活」这件事，从一次性脚本升级成了一个可观测、可恢复、可审计的工程系统。

---

## 二、Kanban Swarm 的五个基本构件

| 构件 | 角色 | 关键事实 |
|------|------|----------|
| **Board（看板）** | 持久化 SQLite 数据库，是 worker 的「硬边界」 | worker 通过环境变量 `HERMES_KANBAN_BOARD` 被钉死在某个 board 上，跨 board 不会串 |
| **Dispatcher（调度器）** | 在网关内运行（默认 `kanban.dispatch_in_gateway: true`） | 原子地 claim 任务、提升 ready 任务、回收 stale 声明、按 profile spawn worker |
| **Worker 工具集** | 受 `HERMES_KANBAN_TASK` 门控的聚焦工具 | 仅 `kanban_show / complete / block / heartbeat / comment / create / link` |
| **Orchestrator 路由** | 把大目标拆卡、扇出、连边、汇总 | 可 `kanban_create` 子任务、`kanban_link` 建依赖，自己不下场实现 |
| **Dependency DAG** | parent→child 边构成的任务图 | child 在全部 parent `done` 前不会进入 `ready`；环和自环被拒绝 |

> 普通会话默认**零** kanban 工具足迹，除非显式配置了 `kanban` 工具集或你正被 dispatcher 派遣。这保证了非 swarm 场景的提示词不被污染。

---

## 三、任务生命周期与状态机

一张卡片会经历这些状态：`todo → ready → running → (blocked) → done`，外加 `archived`。驱动它的事件是看板里的一条事件流（created / claimed / heartbeat / spawned / complete / block …）。

关键转换规则（来自 worker 协议，确证行为）：

- **Claim**：dispatcher 原子地认领一张 `ready` 任务，写 `lock`（含主机名+pid）和 `expires`。
- **Heartbeat**：长任务（>1 小时）必须至少每小时调一次 `kanban_heartbeat(note=...)`。若一条任务在 `dispatch_stale_timeout_seconds`（默认 **4 小时**）内没有任何心跳，dispatcher 会把它回收为 `ready` 重新派发——你的当前 run 进度会丢，但任务不会卡死。
- **Auto-block**：连续 `failure_limit`（默认 **2**，可用 `kanban.failure_limit` 或单卡 `max_retries` 覆盖）次 spawn 失败，任务被自动 block，进入人工/上游处理。
- **Complete**：`kanban_complete(summary, metadata, artifacts, created_cards)` 收尾；`metadata` 是给下游 worker 读的机器可读事实。
- **Block**：`kanban_block(kind, reason)`，kind ∈ `dependency`（等别的任务，自动恢复）/ `needs_input`（等人决策）/ `capability`（硬墙，agent 做不到）/ `transient`（可能自愈的抖动）。

---

## 四、依赖编排：用 parent/child 画出 DAG

这是 Swarm 的「编排」内核。两条原语：

- `kanban_create(..., parents=[parent_id])`：建卡时声明父依赖。
- `kanban_link(parent_id, child_id)`：两边卡都已存在后再连边。

语义要点：

- **child 在全部 parent 进入 `done` 之前，不会自动升为 `ready`**——天然的扇入（fan-in）闸门。
- **扇出（fan-out）**由 orchestrator 一次 `kanban_create` 多张卡完成，它们可以共享同一组 parent。
- **环 / 自环被拒绝**，保证图是 DAG。

典型形态：orchestrator 拆出 N 个 researcher 卡（叶子）→ 全部完成后一个 synthesizer 卡（fan-in）汇总 → 再 spawn reviewer 卡。这条链在看板上就是一张可视化的依赖图。

---

## 五、隔离与多租户

Swarm 不靠「信任」，靠边界：

- **Board 是硬边界**：worker 的 `HERMES_KANBAN_BOARD` 被钉死在 env，跨 board 不可见。
- **Tenant 是软命名空间**：同一 board 内用 `tenant` 隔离「工作空间路径」和「memory key」，适合多项目共用一块板。
- **Profile 是身份隔离**：每张卡绑定一个 assignee（profile 名）。**dispatcher 会静默丢弃 assignee 不存在的卡**——所以扇出前务必先 `hermes profile list` 确认 profile 真实存在。
- **Workspace 三种风味**：
  - `scratch`（默认）：随机临时目录，**任务完成时删除**——适合一次性计算，不要用来保存要给人类的交付物。
  - `dir`：指定已有绝对路径（需 `workspace_path`）。
  - `worktree`：git worktree。无 `.git` 时由主仓库 `git worktree add <path> ${HERMES_KANBAN_BRANCH:-wt/$HERMES_KANBAN_TASK}` 拉起；项目关联卡则在 `<repo>/.worktrees/<task-id>` 用确定性分支 `<project-slug>/<task-id>`。多 agent 改代码的首选，避免 git 冲突。

---

## 六、Kanban Swarm vs `delegate_task`：何时用哪个

| 维度 | `delegate_task`（进程内子代理） | Kanban Swarm（持久化队列） |
|------|--------------------------------|----------------------------|
| 隔离 | 独立对话，共享父进程 | 完全独立进程 + 独立 board 上下文 |
| 存活 | 分钟级，随父进程死 | 小时/天级，落盘可恢复 |
| 工具权限 | 父工具子集 | 完整 worker 工具集 + 可建子卡 |
| 交互 | 无（子代理不能 clarify） | 可 `kanban_block(needs_input)` 等人 |
| 调度 | 父循环驱动 | dispatcher 自动 claim / reclaim / auto-block |
| 依赖 | 手动拼 | 原生 DAG（parent/child + link） |
| 适用 | 快速并行小任务 | 长时、多角色、需恢复的研发流水线 |

经验法则：**几分钟能搞定、不需要跨进程存活的并行子任务用 `delegate_task`；要跨小时/跨天、多 profile 协作、需断点恢复与审计的，用 Kanban Swarm。**

---

## 七、实战：用 Kanban Swarm 编排一条 AI 研发流水线

目标：调研 3 个向量数据库 → 综合对比 → 出一篇评审。

**1) 建板与拆解（在 orchestrator 会话里）：**

```bash
hermes kanban init                       # 初始化当前 board
hermes profile list                      # 确认 researcher-a/b/c、writer、reviewer 真实存在

hermes kanban create \
  --title "调研：Weaviate" --assignee researcher-a \
  --body "对比维度：性能/成本/生态/易用性，结论写入 workspace 的 weaviate.md" \
  --workspace-kind dir --workspace-path /abs/research

hermes kanban create \
  --title "调研：Qdrant" --assignee researcher-b \
  --body "同上维度，结论写入 qdrant.md" \
  --workspace-kind dir --workspace-path /abs/research

hermes kanban create \
  --title "调研：Milvus" --assignee researcher-c \
  --body "同上维度，结论写入 milvus.md" \
  --workspace-kind dir --workspace-path /abs/research
```

**2) 扇入一张综合卡，连上三个父依赖：**

```bash
hermes kanban create \
  --title "综合对比与评审" --assignee writer \
  --parents <id-weaviate> <id-qdrant> <id-milvus> \
  --body "读取三份 md，输出对比表 + 推荐结论到 report.md" \
  --workspace-kind dir --workspace-path /abs/research
```

dispatcher 会自动保证：三份调研都 `done` 后，writer 卡才升 `ready`。

**3) worker 内部（researcher 视角）的关键动作：**

```python
# 长任务每小时心跳，避免被 reclaim
kanban_heartbeat(note="已抓完 benchmark，正在写 weaviate.md")

# 完成并交付产物（绝对路径，网关通知会作为附件上传）
kanban_complete(
    summary="Weaviate 调研完成，结论见 report 章节",
    metadata={"dimensions": ["perf","cost","eco","ux"], "verdict": "适合中小规模 RAG"},
    artifacts=["/abs/research/weaviate.md"],
)

# 若需要人拍板（如缺 API key），而不是瞎猜：
kanban_block(kind="needs_input", reason="需要 QDRANT_API_KEY 才能跑压测")
```

**4) 代码类任务的 review-required 模式：** 若产出是需人审的代码改动，先把结构化元数据（`changed_files` / `tests_run` / `diff_path`）写进 `kanban_comment`，再以 `kanban_block(reason="review-required: 待人工 review 后 merge")` 结束——让 reviewer  approve+unblock 或提修改，比自动完成未经审查的代码更诚实。

---

## 八、给 AI 开发者的工程建议

1. **幂等键保平安**：`kanban_create(..., idempotency_key="research-weaviate-v1")`——重试/重跑不会建出重复卡。
2. **心跳是最便宜的保险**：任何可能超过 1 小时的任务，循环里插 `kanban_heartbeat`；默认 4 小时无心跳就被回收。
3. **id 只来自成功返回**：`created_cards` 里只填 `kanban_create` 真实返回的 id，不要凭记忆拼——kernel 会校验，幻影 id 直接让 complete 失败。
4. **artifacts 必须是绝对路径且完成时仍存在**：scratch 工作空间会在 complete 时被删，要给人类的交付物务必用 `dir`/`worktree` 工作空间，或把产物拷到持久路径。
5. **未知 assignee = 静默丢弃**：扇出前 `hermes profile list` 是必做动作。
6. **开放式任务用 goal_mode**：`kanban_create(..., goal_mode=True, goal_max_turns=20)` 让 worker 在判定未完成且预算未尽时自循环，否则一发即止容易做一半。
7. **不要让 orchestrator 亲自下场**：它的职责是路由与建边，实现交给叶子 worker；这能避免单点瓶颈并保持职责清晰。
8. **secret/PII 不进 summary/metadata**：run 行是永久的；需要原样传递的凭据走 `.env` 或 secret 后端，不要明文写进看板。

---

## 九、边界与坑

- **Scratch 即焚**：默认工作空间任务完成即删，别在上面留交付物。
- **block 不等于失败**：`dependency` 类 block 在父任务 done 后自动恢复，无需人工。
- **回收≠丢失业务状态**：reclaim 只是把任务重新排队，worker 已落盘的产物（在 `dir`/`worktree` 里）不会没。
- **auto-block 是安全阀**：连续 spawn 失败会 block，而不是无限重试烧钱。
- **跨 profile 写入保护**：默认不允许改其他 profile 的 skills/plugins/cron/memories，需 `cross_profile=True` 且仅在用户明确指示时。
- **版本命名以 `--help` 为准**：本文机制对应发行版中的 Kanban 多智能体编排能力；若你的构建标注 v0.16 的特定代号，请以 `hermes kanban --help` 输出的动词集为最终事实来源。

---

## 十、结语

Kanban Swarm 把「多智能体协作」从一段脆弱的提示词脚本，提升成了一个有持久化状态、可靠调度、依赖编排与审计轨迹的工程原语。对 AI 开发者而言，它的价值不在「又能 spawn 几个 agent」，而在：**长任务不再因进程退出而蒸发、卡死的任务会被自动回收、依赖关系被显式建模成 DAG、跨角色的产出有清晰的交接面（metadata + artifacts）**。当你要构建超过「一次对话内可完成」的自主研发流水线时，它就是那个该默认打开的开关。

下一步建议：在本机 `hermes kanban init` 起一块练习板，用上面的「三库调研」例子跑通一整条 fan-out → fan-in 链路，再把它接到你的真实项目仓库（worktree 模式），体会持久化 swarm 与进程内委托的差别。