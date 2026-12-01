---
title: 《鸣潮》TypeScript、PuerTS 与 V8 优化实践
tags:
  - UE
id: v8-optimize
categories:
  - 笔记
date: 2026-12-01 17:17:11
---

# 《鸣潮》TypeScript、PuerTS 与 V8 优化实践 —— 视频内容总结

> - **视频标题**：`[UnrealCircle]鸣潮——TypeScript、PuerTS、V8优化实践 | 库洛游戏 王宏波`
> - **视频链接**：https://www.bilibili.com/video/BV1vW4y117Kh/
> - **来源 / 时长**：虚幻引擎官方（UnrealCircle），29 分 37 秒
> - **整理依据**：基于完整视频音轨与 PPT 画面逐段整理，文中所列数据、API 及代码示例均来自原视频内容。

---

## 目录

1. [脚本技术选型](#一脚本技术选型0203---0549)
2. [V8 GC 优化](#二v8-gc-优化0549---1509)
3. [游戏启动速度优化（V8 & PuerTS）](#三游戏启动速度优化v8--puerts1510---2039)
4. [TS 框架工程化完善（PuerTS 扩展）](#四ts-框架工程化完善puerts-扩展2040---2824)
5. [未来展望](#五未来展望2825---2925)
6. [后续项目 V8 优化参考核查清单](#六后续项目-v8-优化参考核查清单待验证)

---

## 一、脚本技术选型（02:03 - 05:49）

演讲首先横向对比了 **Blueprint**、**Lua** 与 **TypeScript** 在大型 UE 项目中的优缺点：

### 1.1 各方案优缺点对比

| 维度 | TypeScript | Lua | Blueprint |
| :--- | :---: | :---: | :---: |
| **热更新**（重点） | ✓ | ✓ | ✓ |
| **双端逻辑共享共用**（重点） | ✓ | ✓ | ✗ |
| 可视化编程 | ✗ | ✗ | ✓ |
| 编码效率 | 中等 | 中等 | 快 |
| **上手难度**（重点） | 中等 | 中等 | 简单 |
| **多人协作性**（重点） | ✓ | ✓ | ✗ |
| 第三方库可用性 | 高 | 聊胜于无 | 少 |
| **配套开发工具完备性**（重点） | 完备 | 聊胜于无 | 少部分 |
| 运行时性能 | 和 Lua 等同 | 中 | 略低于 Lua |
| **脚本引擎定制难度**（重点） | 高 | 中 | 中 |
| **可维护性**（重点） | 高 | 中 | 低 |
| 社区成熟度 | 高 | 中 | 中 |
| 业内人才密度 | 低 | 高 | 中 |
| 团队内熟悉程度 | 低 | 高 | 中 |

### 1.2 关键取舍说明
- **Blueprint**：策划/美术参与度高，资源、配置、逻辑三位一体；但二进制资产导致多人协作与版本管理困难、运行时崩溃难回溯、复杂逻辑可维护性差，且依赖 UE 蓝图虚拟机，难以运行在非 DS 服务器上实现双端逻辑共用。
- **Lua**：Runtime 简单（约 1 万多行代码）、易定制、业内人才多；但无类型系统维护成本高，IDE、性能分析、远程调试等周边工具短缺，第三方库少。
- **TypeScript**：强类型、可多人协作、周边工具完备（IDE、Profiler、Debugger、混淆器等）、Web 生态丰富、性能与 Lua 等同；主要缺点是 **JS 引擎（V8/JSC/SpiderMonkey）复杂度极高（V8 代码量十万~几十万行级别），定制维护成本高**，且游戏行业存量人才较少。

---

## 二、V8 GC 优化（05:49 - 15:09）

### 2.1 V8 GC 基础原理与堆结构（06:42 - 09:38）

1. **分代 GC 哲学（两代模型）**
   - 假设大部分对象生命周期很短，存活对象通常较长寿。
   - **Minor GC（Scavenger）**：仅收集新生代垃圾，通过 `From-space` 与 `To-space` 半空间复制倒腾存活对象。
   - **Major GC（Mark-Sweep-Compact）**：全量 GC，回收所有已死亡对象。
2. **V8 堆内存结构**
   - `New Space`（新生代）：`From-space (semi)` + `To-space (semi)`，大部分对象诞生于此。
   - `Old Space`（老生代）：`Old Pointer Space` + `Old Data Space`，存放新生代晋升或直接创建的对象。
   - `Large Object Space`：单个 1MB 页无法容纳的大对象直接分配于此，**不可进行复制和移动**。
   - `Map Space`：保存对象结构（Hidden Class / Map）。
   - `JIT Code Space`：存储编译器 JIT 编译生成的代码。
3. **Orinoco 垃圾收集器三大策略**
   - **Parallel（并行）**：主线程与辅助线程同时 GC（主线程暂停，产生 STW 卡顿）。
   - **Incremental（增量）**：主线程间歇执行少量 GC 工作，类似分帧计算。
   - **Concurrent（并发）**：主线程继续执行 JS，辅助线程完全在后台执行 GC。

### 2.2 优化前 Profile 基线（09:38）
- GC 单次峰值耗时约 **66.9ms**；
- 平均每 **20~40 秒** 发生一次大 GC，每次耗时均超过 **50ms**，每次触发必然造成明显掉帧卡顿。

### 2.3 四步 V8 GC 优化实践

#### 优化 1：基础优化 —— 通用 GC 减负策略（10:09）
- 减少脚本创建的临时对象数量；
- 引入对象池复用高频对象；
- 慎用 JS 字符串相关操作函数；
- 慎用 `FString` / `FName` / `FText` 从 JS 向 UE 传递参数（存在隐式编码转换与对象分配）；
- 警惕隐式创建对象的场景（如 `Vector3` 等数学库操作会隐式创建新对象）。
- *实践结论*：仅靠业务层基础优化远远达不到让 GC 可控的目标，必须结合底层调度与绑定层改造。

#### 优化 2：Idle GC —— 利用帧空闲时间执行增量 GC（10:49 - 11:32）
- **核心思路**：计算 GameThread 每帧实际耗时，若低于目标帧预算（30fps 为 `33ms`，60fps 为 `16.6ms`），则利用剩余空闲时间主动做增量 GC。
- **实现方式**：在 UE 主循环中通过计算出的 `WaitTime` 判断是否存在空闲时间，将 Idle Time 通过 V8 接口 **`Isolate::IdleNotificationDeadline`** 通知 V8 执行增量 GC。

#### 优化 3：GC 调度策略优化 —— 主动触发平摊卡顿（11:33 - 12:33）
- **背景矛盾**：V8 默认 GC 触发条件为（1）分配新对象且堆内存不足、（2）达到内存使用量阈值、（3）内存增长过快/分配速率达阈值。V8 的首要目标是保证内存可控与宿主不 Crash，而游戏在此基础上存在 **强实时性（30fps/60fps）** 要求，等 V8 自主触发时积压垃圾往往过大。
- **核心策略**：
  - 不等 V8 自行决定，主动触发强制 GC（Parallel GC）；
  - **根据新增的被 JS 引用的 `UObject` 对象数量** 来决定是否主动 GC；
  - 阈值为可配置参数，鸣潮实测在新增 **3000 ~ 4000 个对象** 左右触发一次效果较好。

#### 优化 4：PuerTS GC Callback（Weak Callback）优化（12:34 - 14:20）
- **关键定位**：对比 `GC STW 总时间` 与 `Weak global Handles` 曲线，发现两者高度重合——**约 90% 的 GC 暂停时间实际消耗在 Weak Callback**。
- **根因分析**：
  - Weak Callback 负责在 V8 回收 JS 对象时通知 UE/PuerTS 结束对应生命周期引用。
  - 进一步 Profiling 发现，最耗时的操作是对 PuerTS 对象映射表（`ClassToTemplateMap`、`TypeReflectionMap`、`ObjectMap`、`GeneratedObjectMap`、`StructMap`）的**查找与删除**。
  - 原实现使用 `std::map`（复杂度 `O(log n)`）：若当前活跃对象 50,000 个、单次 GC 回收 10,000 个，一次 GC 约产生 `log2(50000 + 10000) * 10000 ≈ 16万次` 比较与跳转。
- **解决方案**：将 `std::map` 替换为 **`std::unordered_map`**（演讲 PPT 备注：新版 PuerTS 官方也已改用 UE 的 `TMap` 替代 `std::map`）。

### 2.4 优化前后效果对比（14:21）

| 指标 | 优化前 | 优化后 |
| :--- | :---: | :---: |
| **GC 峰值耗时** | `66.9ms` | `8ms` |
| **大次 GC 均值** | `>90ms` | `3ms` |
| **每帧平均 GC 耗时** | `0.7ms` | `0.33ms` |

### 2.5 GC 优化后续计划（14:37）
- 让 PuerTS 与 V8 支持 **Inline Structure**：将 `Vector3`、`Quat`、`Matrix` 等高频轻量 Struct 实现为语言内置类型，在 UE 与 JS 间直接**值传递**而非导出成引用对象，从而在 GC 时**不再触发 Weak Callback**，也无需在映射表中维护引用。

---

## 三、游戏启动速度优化（V8 & PuerTS）（15:10 - 20:39）

### 3.1 JS Code Caching（15:28 - 17:49）
- **背景**：JS 的 Parse 与 Compile 通常占执行总耗时的 10%~30%。Code Caching 可近似理解为 V8 版本的 IR/ByteCode，以源码为 Key 存入 HashTable。
- **策略简化**：Chrome 原生为三步（`Cold Run` 编译 → `Warm Run` 再次编译并序列化 → `Hot Run` 反序列化）；鸣潮针对游戏场景简化为**两步**：
  1. **Cold Run**：首次加载新 JS 文件时，V8 编译生成 Code Caching 并直接存盘；
  2. **Hot Run**：第二次使用时直接从缓存/文件读取 Code Caching，跳过 Parse 与 Compile。
- **优化效果**：`EvalScript` 时间从 **`763ms` 下降到 `460ms`**。
- **已知局限**：
  1. 对小文件收益很小；
  2. V8 Code Caching 并非完整意义的 ByteCode/IR，特定情况下会**回源读取源代码**，因此必须**与源代码一同发布**，无法单独用于代码加密。

### 3.2 脚本加载优化（`LoadModule` 优化）（17:50 - 20:39）
此项是启动速度优化中收益最大的一块，主要解决了 C++ 与 JS 两侧的两个瓶颈：

1. **C++ 侧消除冗余字符串转码（`FJsEnvImpl::LoadModule`）**
   - 原实现存在 4 步冗余编码转换链路：
     1. `UTF-8 -> UTF-16`（`FFileHelper::BufferToString` 转成 UE `FString`）；
     2. 拼接包名/路径与 JS 源码（`FString::Printf`）；
     3. `UTF-16 -> UTF-8`（`TCHAR_TO_UTF8`）；
     4. `UTF-8 -> V8String`。
   - **优化**：重构 `LoadModule`，消除中间无意义的 UTF-8 ↔ UTF-16 反复转码。
2. **JS 侧扩展 Module Cache 作用域**
   - 原 PuerTS `require` 内的 `LocalModuleCache` 仅在单次 `require` 调用链内生效，跨文件加载时无法命中。
   - **优化**：将 `LocalModuleCache` 改造为 **Global Module Cache**，对启动期间加载的所有模块生效。
- **优化效果**：PC 平台游戏启动加载脚本耗时从 **25 秒** 下降到 **1 秒以内**（演讲口述实测约 **0.3 ~ 0.4 秒**）。

---

## 四、TS 框架工程化完善（PuerTS 扩展）（20:40 - 28:24）

### 4.1 跨语言对象生命周期管理与典型踩坑（21:43 - 23:03）
UE `UObject` ↔ `PuerTS: ObjectMap` ↔ `V8: JS Object` 之间存在三种持有模式（JS 持有 UObject、UObject 持有 JS、两者组合）。团队在实际项目中遇到过 30~40 类相关问题，PPT 列举了以下 8 个典型问题：
1. 开着蓝图编辑器切换场景 → JS 环境重置 → Dump Crash；
2. 子蓝图继承父蓝图时，加载子蓝图导致父蓝图被重新 Binding，TS 中使用 `StaticClass` 导致 Crash；
3. 蓝图 CDO 初始化未完成时导出对象赋值问题；
4. 未处理 `UObject` 多线程 GC 时的 `ObjectMap` 问题；
5. 加载的蓝图无更新但依然重新 Binding，导致运行时崩溃；
6. V8 运行堆栈太小导致蓝图 Binding 失败；
7. 蓝图循环依赖会 CrashDump 但错误信息不足；
8. TS 继承 `UObject` 类修改大小写后重新生成蓝图，会残留修改前的大小写，手机包因文件系统大小写敏感崩溃。

### 4.2 通用脚本 Wrapper 必备模块与 PuerTS 扩展（23:04 - 27:35）

1. **统一 V8 和 UE 的内存分配机制**
   - 定制 V8 Platform 与 Allocator：
     - `JSPageAllocator` 继承 `v8::PageAllocator`；
     - `JSArrayBufferAllocator` 继承 `v8::ArrayBuffer::Allocator`，内部接入 UE `FMalloc` 与 LLM（如 `LLM_SCOPE` / `LLM_IF_ENABLED`）。
   - 收益：可直接通过 UE 既有内存分析体系统一排查 V8 内存占用。
2. **JS Crash Dump Stack 获取**
   - 在崩溃回调中调用 `FJsEnvImpl::CurrentStackTrace()`（底层调用 `v8::StackTrace::CurrentStackTrace(Isolate, 50, v8::StackTrace::kDetailed)`）将当前 JS 堆栈写入 Log。
   - *注意点*：必须限制抓取栈层数（如 50），避免崩溃阶段系统可用时间与内存极度受限时触发二次崩溃导致无日志输出。
3. **日志统一输出到引擎侧**
   - 将 `console.log` 及 V8 内部 Log 统一重定向至 UE 日志体系。
4. **远程真机 HotReload / 动态脚本注入**
   - 支撑移动/主机真机调试时的脚本热更与动态注入。
5. **统一性能 Profiler 到 UE Stat 中**
   - 解决 Chrome DevTools 与 UE Stat 割裂、无法从 C++ 掉帧堆栈直接定位对应 JS 热点的问题。
   - 鸣潮通过在 JS 侧打点 UE Stat 的方式，实现在同一份 Stat 调用栈中穿透查看 C++ 与 JS 耗时（演讲提到也可以通过修改 DevTools 实现更通用但成本更高的方案）。
6. **代码打包混淆与两级 SourceMap 还原**
   - 构建管线：`Source*.ts` --(`tsc`)--> `Source*.js` --(`Pack & JS Obfuscator`)--> `Final.js`。
   - 配套维护两级映射：`SourceMapping 0 (TS -> JS)` 与 `SourceMapping 1 (JS -> Final.js)`，兼顾发布代码安全与线上崩溃精准还原到 TS 原始文件与行号。

### 4.3 其他架构减负实践（27:35 - 28:24）
- **Bp 2 TS Translator**：将蓝图编译转换为 TypeScript 的工具链；
- **Event / Tick 集中分发**：原则上尽量隔离 JS 与 UE、减少跨语言交互频次（如 UE 侧仅统一 Tick 一次，JS 内部自行分发所有业务 Tick）；
- **分离 UE Component 与 TS Component**：保证逻辑代码独立完整性，便于客户端与服务端之间或跨引擎移植。

---

## 五、未来展望（28:25 - 29:25）

1. **`FString` / `FName` / `FText` 池化**：消除跨语言传参时每次在 UE `UTF-16`、`UTF-8`、`V8String` 之间的重复创建与转码；
2. **进一步完善远程真机 Hot Reload / 动态注入支持**；
3. **启用 Custom Snapshot**：将 V8 Snapshot 从 V8 系统库扩充到项目底层框架库，进一步压缩启动耗时；
4. **解除 Code Caching 回源限制，实现 IR 加密**（改动量较大，但主讲人认为对上线安全最为关键）。

---

## 六、后续项目 V8 优化参考核查清单（待验证）

> 注：以下条目仅基于本视频实践整理，**尚未对当前项目代码做任何实际核查**，可作为下一阶段摸底本项目的检查入口：

- [ ] **PuerTS 与 V8 版本基线**：核查当前项目集成的 PuerTS / V8 版本及编译选项（是否已包含 `TMap` 替代 `std::map`、`LoadModule` 转码与模块缓存优化等上游改进）。
- [ ] **GC 调度现状**：核查是否接入 `Isolate::IdleNotificationDeadline`（Idle GC），以及是否存在按新增 JS 引用 `UObject` 数或帧预算主动调度 GC 的机制。
- [ ] **Weak Callback 与跨语言高频对象**：Profile 确认 GC STW 中 Weak Callback 占比，排查高频 `FVector` / `FRotator` / `FTransform` / `FString` / `FName` 跨语言传参与临时对象创建。
- [ ] **Tick / Event 跨语言边界**：检查当前业务 Tick 与事件回调是否已在 TS 侧集中分发，还是分散在大量 UE→JS 独立回调中。
- [ ] **启动耗时拆解**：测量当前脚本加载（`LoadModule` I/O 与转码）和解析编译（`EvalScript` / Code Caching / Snapshot）各阶段耗时。
- [ ] **工程化可观测性**：核查 V8 内存是否已接入 UE `FMalloc` / LLM、Crash 时是否能抓全 JS 堆栈、JS 热点是否已打通 UE Stat / Unreal Insights。
