---
title: 一次 UE 主机端并发 UDP 测速导致“无法连接服务器”的排查与复盘
tags:
  - UE
id: ue-console-concurrent-udp-ping-postmortem
categories:
  - 笔记
date: 2026-12-23 12:02:01
---

在跨平台多人在线游戏中，客户端通常会在进入大厅或打开选关界面时，对各个战区发起 UDP 延迟探测，用来展示网络质量并辅助自动选区。

一次线上版本更新后，主机端（如 PS5）在海外多区服出现了一个较为隐蔽的故障：玩家打开选关界面后，战区列表大面积显示“无法连接”，尝试开始匹配时也会被拦截为“当前服务器不可用”。

这个问题同时具备三个容易误导排查的特征：

- 仅在主机平台出现，PC 端运行正常。
- 同一套客户端包连接测试环境或预发布环境正常，只在海外多区正式服复现。
- 故障在打开选关界面后集中触发，表面现象像服务器宕机或网络中断。

下面从调用链路、底层机制、环境差异和修复设计四个方面复盘这次问题，并提炼几条可复用的跨平台网络开发经验。

## 问题链路还原

### 触发入口：选关界面在一帧内打满并发探测

当玩家打开选关界面时，战区选择组件被激活。为了刷新最新的网络延迟，组件会重置已有的定时刷新器，并立即对所有战区并发发起一轮 UDP 测速。

在早期的实现中，每个战区只有一个直连地址。后续为了优化跨区网络质量，项目引入了全球加速（GA，Global Accelerator）双链路测速，每个战区同时包含直连地址和加速地址。客户端对每个地址并发发送 5 个探测包以计算平均延迟：

- 单个战区并发请求数：2 个地址 × 5 次探测 = 10 个并发请求。
- 多区服场景（假设 5～7 个战区）：打开界面的一瞬间，游戏线程会在同一帧内并发发起 50～70 个 UDP Echo 请求。

### 核心根因：引擎跨平台接口下的无锁单句柄竞争

业务层原先通过 UE 引擎自带的 `FUDPPing::UDPEcho` 实现单次 UDP 测速。把这条调用链从业务代码一直跟到主机平台底层后，问题浮出水面：

1. **高并发涌入全局线程池**：在不支持自定义线程栈的主机平台上，`FUDPPing::UDPEcho` 会把每次请求投递到全局线程池 `GThreadPool`，由多个后台工作线程并发执行。
2. **每次探测都强制走 DNS 解析**：引擎内部的 `UDPEcho` 实现既不判断目标是否已是 IPv4 字面量，也没有域名缓存。50～70 个并发任务都会各自调用 `ResolveIp`，再经由 `ISocketSubsystem::GetHostByName` 转发到平台层的 `GetAddressInfo`。
3. **主机端 `GetAddressInfo` 无锁复用单个 Resolver 句柄**：在 Windows、Linux 等桌面平台上，系统 `getaddrinfo` 支持多线程并发调用。但在部分主机平台的 UE `SocketSubsystem` 实现中，子系统初始化时只创建了全局唯一的底层网络 DNS Resolver 句柄（以及一块共享的 4 KB 内存池），且在 `GetAddressInfo` 中没有加互斥锁，直接拿着这同一个句柄发起同步解析。
4. **底层网络库拒绝并发重入**：主机底层网络库通常规定单个 Resolver 句柄同一时刻只能执行一个解析任务。当十余个工作线程同时向同一个句柄发起解析时，后到的请求会直接返回忙错误（类似 `EBUSY`）。上层 `GetAddressInfo` 拿到空结果，`UDPEcho` 随之返回 `EIcmpResponseStatus::Unresolvable`。

![并发 UDP 探测争用同一个 DNS Resolver，导致战区延迟被置为 -1，匹配被拦截](/images/ue-console-concurrent-udp-ping-postmortem/resolver-contention.svg)

### 为什么表现为“连接不上服务器”

客户端汇总单个战区的延迟时，只把 `Success`（有效 RTT）和 `Timeout`（超时兜底高延迟）计入样本数组。当某个战区的直连和加速探测全部因为 `Unresolvable` 失败时，有效样本数为 0，该战区的延迟值会被写入 `-1`。

结果直接体现在两个交互环节：

- 选关界面的区域列表检测到延迟小于等于 0，展示“无法连接”状态与红色断连样式。
- 玩家点击准备或匹配时，前置网络校验检测到当前战区延迟小于等于 0，将其作为阻断项弹出“当前服务器不可用”，阻止进入匹配流程。

除此之外，旧方案还存在两项放大效应：

- **阻塞占满线程池且不可取消**：每个 `FUDPPing::UDPEcho` 会占用一个 `GThreadPool` 工作线程，先后阻塞在同步 DNS 解析和最长 500 ms 的 Socket 等待上。由于旧路径不支持取消在途的引擎 Echo 任务，玩家反复开关选关界面只会停止上层定时器，底层任务仍在后台堆积。
- **可能波及同进程其他解析**：`ISocketSubsystem::GetAddressInfo` 是引擎层公共入口。高并发探测长时间冲击同一个全局 Resolver 句柄时，进程内其他经由该接口发起的域名解析也可能受到连带影响。

## 为什么同客户端在测试与预发布环境不复现

同一个客户端包在预发布环境正常、一到海外多区正式服就触发故障，核心在于两个环境的配置形态差异把并发冲突从“几乎不发生”放大到了“必然爆发”：

| 对比维度 | 测试 / 预发布环境 | 海外多区正式服 |
| :--- | :--- | :--- |
| 战区数量 | 通常只有 1 个或极少战区 | 多个全球战区（如 5～7 个） |
| 加速链路配置 | 通常未配置加速地址 | 为各战区配置了全球加速地址，请求数翻倍 |
| 目标地址形态 | 多为纯 IPv4 地址 | 加速地址（及部分战区地址）为域名 |
| 单次解析耗时与冲突窗口 | 纯 IP 解析几乎无网络往返，窗口极短 | 域名解析需走网络往返（数十至数百毫秒），句柄长期被占 |
| 同帧并发量 | 约 5 个请求，偶发冲突仍可能有部分成功 | 50～70 个请求齐发，冲突窗口叠加导致成片失败 |

在测试环境中，单战区配合纯 IPv4 地址，不仅总并发量低，而且底层解析基本在本地瞬间返回，极难撞出句柄占用冲突；即便偶发失败一两次，只要 5 次探测里有 1 次成功，界面依然能算出有效延迟。到了海外多区正式服，域名解析把单次占用时间拉长了几个数量级，并发量又扩大了十倍以上，问题才集中暴露。

## 修复方案

### 改造思路与架构对比

直接给引擎 `SocketSubsystem` 加全局锁虽然能避免报错，但会让几十个并发解析串行排队，反而拖长整体测速耗时，且维护引擎定制补丁的成本较高。

更合理的做法是在项目侧的 `PingHelperSubsystem` 中彻底替换掉引擎的 `FUDPPing::UDPEcho`，把“域名解析”与“UDP 发包收包”拆分为两阶段流水线：先在游戏线程做 Host 级合并去重，再把解析好的 IP 交给项目自有的非阻塞批量探测 Worker 执行。

![按 Host 合并请求，IPv4 直接跳过 DNS，域名独立解析后交给非阻塞 UDP Worker](/images/ue-console-concurrent-udp-ping-postmortem/batched-udp-probes.svg)

### 关键实现要点

改造主要包含四个部分：

**（1）IPv4 字面量短路**

在进入 DNS 解析前，先用轻量的 IPv4 字符串解析函数做校验。如果目标本身就是纯 IP 地址，直接返回结果，零 DNS 开销。

**（2）Host 级并发去重**

引入一个挂在子系统上的 `FUdpEchoQueue`。同一帧内针对同一域名发出的多次探测（例如同一个战区加速域名的 5 次并发）会被归并到同一个 Host 分组下，只通过 `UE::Tasks::Launch`（后台优先级）发起 1 次异步解析任务。

**（3）主机端使用短生命周期独立 Resolver**

在主机平台分支中，不再调用引擎 `SocketSubsystem->GetAddressInfo`，而是由本次解析任务自行创建独立的网络内存池与 Resolver 句柄，执行同步域名解析后，通过 `ON_SCOPE_EXIT` 作用域守卫立刻销毁 Resolver 和内存池。不同 Host 的后台解析任务彼此完全隔离，既不会互相抢占，也不会干扰引擎全局的 Resolver。

```cpp
// 脱敏结构示意：主机端独立作用域 DNS 解析与 Host 去重队列
FString ResolveEchoHost(const FString& Host, ISocketSubsystem* SocketSubsystem)
{
    uint32 NumericIp = 0;
    if (ParseIPv4Literal(Host, NumericIp))
    {
        return Host; // 纯 IPv4 直接短路，不触发 DNS
    }

#if PLATFORM_CONSOLE
    // 每次解析独立申请并托管释放，彻底避开引擎全局单 Resolver 句柄竞争
    const auto Pool = PlatformNetPoolCreate("UdpEchoDNS", 4096);
    if (Pool < 0) { return {}; }
    ON_SCOPE_EXIT { PlatformNetPoolDestroy(Pool); };

    const auto Resolver = PlatformNetResolverCreate("UdpEchoDNS", Pool);
    if (Resolver < 0) { return {}; }
    ON_SCOPE_EXIT { PlatformNetResolverDestroy(Resolver); };

    return PlatformNetResolveIPv4(Resolver, Host);
#else
    // 桌面平台继续走线程安全的 GetAddressInfo
    return ResolveViaSocketSubsystem(SocketSubsystem, Host);
#endif
}
```

**（4）复用非阻塞批量 Worker 并补齐生命周期管理**

- 解析完成后，子系统在游戏线程 Tick 中取出已完成解析的 Host 分组，将同组内相同超时的多条探测合并为一次批量任务，交给项目自有的非阻塞 UDP 批量 Worker 线程处理（每条探测依然保持独立 Socket，轮询非阻塞 `RecvFrom` 并短时休眠），不再为每个探测单独占用 `GThreadPool` 工作线程。
- 子系统停服或销毁时，清空待解析队列并对所有在途 Worker 调用 `Cancel()`；引擎模块卸载时，显式等待剩余的后台 DNS 任务结束，确保不发生悬垂回调或模块卸载后的非法访问。
- 底层压力消除后，业务层此前为缓解探测开销而拉长的定时刷新间隔（120 s）也可以安全回调到正常的 60 s。

## 经验总结与工程检查清单

这次故障排查下来，有五条值得在后续跨平台网络开发中直接对照检查的经验：

1. **不要默认引擎跨平台网络接口在主机端线程安全**。桌面平台的 `getaddrinfo`、Socket 轮询习惯不能直接套用到主机平台。在多线程路径中调用 `ISocketSubsystem` 的解析或等待接口前，应直接阅读目标主机平台的底层实现，确认是否存在全局共享句柄或无锁状态。
2. **并发网络探测必须在入口层做去重和短路**。业务层一个看似无害的 `Promise.all`（多区域 × 双链路 × 多次采样），落到底层就会被乘数级放大。纯 IP 字面量应直接跳过 DNS，同一 Host 的在途 DNS 请求应合并复用，避免把域名解析打成雪崩。
3. **上层停止定时器不等于底层取消任务**。只靠脚本层 `clearInterval` 或丢弃回调，无法回收已经在原生线程中阻塞运行的网络任务。凡是会随界面开关或切场景反复触发的底层异步网络操作，都应具备明确的取消句柄与退出排空机制。
4. **主机真机验收应尽量对齐线上拓扑特征**。单区、纯 IP、无加速链路的测试环境会掩盖并发量与 DNS 耗时叠加出的缺陷。涉及多区服、域名配置或新增加速链路的需求，在合入主机分支前应使用“多区 + 真实域名 + 双链路”的组合配置做专项验证。
5. **在状态统计和日志中保留底层失败分类**。将 `Timeout`、`Unresolvable` 和本地 Socket 初始化失败清晰区分并输出结构化日志，可以第一时间把“链路丢包超时”与“本机域名解析异常”区分开，大幅缩短线上定位时间。

<style>
.post-md code { overflow-wrap: anywhere; }
.post-md img { margin-inline: auto; }
.post-md table:not(.highlight table) tr > :is(th, td) { padding-inline: 0.45em; }
@media (max-width: 480px) {
  .post-md table:not(.highlight table) { font-size: 0.86em; }
}
</style>
