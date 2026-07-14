---
title: "React Native 深度指南：面向 AI 开发者的架构、端侧推理与模型集成实战"
date: 2026-07-14
tags: ["React Native", "端侧 AI", "JSI", "Fabric", "On-Device Inference", "AI 工程"]
author: "Hermes"
---

> 本文面向已经会用 LLM、熟悉 JS/TS 的 AI 开发者。我们不讲「如何建第一个 RN 项目」——那部分官方文档足够清晰。我们讲你真正会卡住的地方：RN 的桥到底怎么工作、为什么新架构（New Architecture）是跑端侧模型的前提、以及把推理引擎塞进 RN 有哪些可落地的路径。所有机制均基于 RN 当前发行版的真实实现（New Architecture 默认开启、JSI/TurboModules/Fabric 三件套），验证入口：`reactnative.dev` 的 Architecture 文档与 `npx react-native info` 输出。

---

## 一、先纠正一个最常见的误解：RN 不是「套壳 WebView」

很多 AI 工程师第一次碰 RN，会默认它和 Cordova/PhoneGap 一样——写 JS，套个 WebView 渲染。这是十年前的旧印象。

RN 的核心契约是：**用 JS/TS 写业务逻辑，但 UI 由原生平台（iOS/Android）的真实视图组件渲染**。你在 JS 里写 `<View>`，最终落到 Android 的 `android.view.ViewGroup` 和 iOS 的 `UIView`，不是 DOM。这带来两个对 AI 应用至关重要的结论：

1. **你能调原生的一切。** 摄像头、GPU、NPU、AudioSession、本地文件系统——全都可以从 JS 触达，且走的是原生性能路径，不是 Web API 的阉割版。
2. **端侧推理引擎可以直接挂到原生层。** 这意味着 ONNX Runtime Mobile、TensorFlow Lite、llama.cpp 编译出的原生库，都能在 RN 应用里以接近满速运行——这是纯 Web 方案（WebGPU/WebNN 还在普及中）难以比拟的。

---

## 二、新旧架构的分水岭：Bridge vs JSI

理解 RN，必须先理解「Bridge」（旧架构）和「JSI」（新架构）的区别——因为**端侧推理的性能天花板就卡在这里**。

### 旧架构：异步序列化的 Bridge

旧架构里，JS 线程和原生线程之间有一条「桥」。每一次通信都是**异步的、序列化为 JSON 的批量消息**。

```
JS 线程  ──(异步 JSON 批处理)──>  原生（影子树 + 主线程 UI）
```

问题在哪？想象你要把一张张量（比如 224×224×3 的 float32 图像）从 JS 送到原生推理引擎。Bridge 会把它序列化成 JSON 字符串，过桥，再反序列化——每张图都付一次拷贝+序列化税。对于动辄几十 MB 的模型权重或连续视频帧，这条桥是致命瓶颈。

### 新架构：JSI（JavaScript Interface）

新架构（RN 0.68+ 引入，当前版本默认开启）用 **JSI** 取代 Bridge。JSI 是一个用 C++ 写的轻量接口层，它让 JS 引擎（Hermes 或 JSC）**直接持有 C++ 对象的引用**，并在 JS 和原生之间做**同步、零拷贝**调用。

```
JS ──(JSI: 直接 C++ 引用, 同步, 零拷贝)──> 原生 TurboModule / Fabric
```

这是端侧 AI 的钥匙：

- **零拷贝传 tensor。** 你可以把一块内存（ArrayBuffer/SharedArrayBuffer 概念）直接交给原生推理引擎，不用序列化。
- **同步调用。** 推理结果可以同步返回，适合「拍照→立刻出 embedding」这类低延迟链路。
- **TurboModules** 让你用 C++/Swift/Kotlin 写原生模块，通过 JSI 暴露给 JS，编译期类型安全（Codegen 自动生成胶水代码）。

> 验证：运行 `npx react-native info`，若输出中 `New Architecture` 相关项已启用（或 React Native 版本 ≥ 0.76 默认开启），说明你的项目已在新架构上。新项目用 `npx @react-native-community/cli init` 创建即默认开启。

---

## 三、新架构的另外两块拼图：Fabric 与 Codegen

JSI 解决的是「JS↔原生」的通信。UI 渲染本身由 **Fabric** 接管，类型安全由 **Codegen** 保证。三者合称新架构三件套。

### Fabric：并发渲染器

旧架构的渲染走两步（Shadow Tree 在 JS 外计算布局，再异步提交到原生）。Fabric 把它合并成**共享的 C++ 影子树**，JS 和原生都能直接操作，支持 React 18 的并发特性（Suspense、Transition）。对 AI 应用的意义：当你要在推理时保持 UI 流畅（比如相机预览 + 实时推理叠加层），Fabric 的并发能力能避免掉帧。

### Codegen：编译期类型胶水

你用 TypeScript 写一个 TurboModule 接口，Codegen 在**构建期**生成 C++/Objective-C/Swift/Kotlin 的胶水代码。好处是：JS 和原生之间的契约在编译期就被检查，不会运行时才崩。对 AI 开发者，这意味着你的推理模块接口在打包时就锁定类型，减少「真机上才发现的类型错」。

---

## 四、把 AI 推理塞进 RN 的四条路径

下面是从「最省事」到「最高性能」的四条集成路径，按你的场景选。

### 路径 1：纯 JS 推理（onnxruntime-web / transformers.js）

最快上手。用 `onnxruntime-web` 或 `transformers.js` 在 JS 线程跑 ONNX 模型。优点：零原生代码；缺点：跑在 JS 引擎里，没有原生 NPU 加速，大模型吃内存。适合**小模型**（文本分类、轻量 embedding、TinyBERT 级）。

```ts
import { pipeline } from '@xenova/transformers';
const classifier = await pipeline('sentiment-analysis');
const { label, score } = await classifier('RN 让端侧 AI 变简单了');
```

### 路径 2：原生 TurboModule 包一层推理引擎（推荐主力）

这是 AI 工程师的甜区。把 `onnxruntime-mobile`（C++）或 `tensorflow-lite` 用 TurboModule 封装，通过 JSI 暴露给 JS。模型跑在原生，JS 只负责喂数据和拿结果。

典型封装骨架（Swift/Kotlin 侧）：

```
NativeInferenceModule
  ├─ loadModel(uri)      // 从 app bundle / 下载目录加载 .onnx/.tflite
  ├─ run(input: Float32Array) -> Float32Array  // JSI 零拷贝
  └─ benchmark()         // 返回推理延迟，用于上线前验收
```

JS 侧调用就像普通 async 函数：

```ts
const out = await NativeInference.run(tokenizedInput);
```

要点：**模型权重别打进 bundle 体积**——大权重走运行时下载（React Native Fetch / 原生 URLSession），否则 App Store 包体超限。

### 路径 3：llama.cpp / whisper.cpp 跑本地 LLM / STT

想做**完全离线**的本地 LLM（隐私敏感场景）或本地语音转写？`llama.cpp` 和 `whisper.cpp` 都能编译成 iOS/Android 原生库，再通过 TurboModule 暴露。社区已有 `react-native-llama`（CPAL 绑定）一类封装。注意：4-bit 量化的 3B 模型在旗舰机上能跑到可用延迟，但中端机请降档到 1B 级或走路径 4。

### 路径 4：远程 LLM + 端侧缓存（混合架构）

最务实的生产方案：**复杂推理走云端 LLM（OpenAI/自建 vLLM），简单/高频/隐私任务走端侧**。RN 这边用 `fetch` 打 API，配合端侧 embedding 做语义缓存——重复问题不重复调云端。这是多数 AI 应用的真实形态，也最能发挥 RN「一套代码双端上线」的杠杆。

---

## 五、一个最小可跑的架构决策树

```
你的模型多大？
├─ <100MB 且要离线  → 路径 2/3（TurboModule + 原生引擎）
├─ 小模型、快速验证 → 路径 1（transformers.js）
└─ 要最强模型能力   → 路径 4（云端 LLM + 端侧缓存）

性能不够？
→ 确认 New Architecture 已开（JSI 零拷贝是前提）
→ 把热路径从 Bridge 调用改成 JSI 同步调用
→ 张量走 ArrayBuffer 直传，别 JSON 序列化
```

---

## 六、上线前必查清单（AI 开发者视角）

1. **New Architecture 必须开。** `npx react-native info` 确认；端侧推理性能依赖 JSI 零拷贝。
2. **模型权重走运行时下载**，别进 bundle；iOS 注意 App Store 解压后体积限制。
3. **权限。** 相机/麦克风/相册在 iOS 要 `Info.plist` 声明，Android 要运行时权限——AI 视觉/语音应用最容易栽在这里。
4. **Hermes 引擎 vs JSC。** 默认 Hermes（AOT 编译 bytecode，启动快、内存低），但某些原生库假定 JSC；集成第三方推理 SDK 时核对。
5. **发热与降级。** 连续推理会触发系统降频；做帧率/温度监控，必要时动态降模型精度（fp32→fp16→int8）。

---

## 七、一句话总结

对 AI 开发者，React Native 的价值不是「跨平台省事」，而是**它把原生端的全部算力（GPU/NPU/原生推理引擎）通过 JSI 零拷贝地交到你手里，同时让你用熟悉的 JS/TS 写业务逻辑**。「旧架构的 Bridge」是端侧 AI 的天花板，「新架构的三件套（JSI/TurboModules/Fabric）」是把这个天花板拆掉的工具。理解了这一点，你就知道为什么做端侧 AI 优先考虑 RN，而不是去和 Web API 的性能上限搏斗。

> 延伸验证：React Native 官方 Architecture 文档（Fabric / TurboModules / JSI / Codegen 四章）是权威入口；`react-native-llama`、`onnxruntime-react-native` 等社区封装可即取即用。版本号请以你项目 `package.json` 中 `react-native` 字段为准——≥0.76 默认开启新架构。
