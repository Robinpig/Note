## Introduction

**JDK（Java Development Kit）** 是 Java 语言的官方开发与运行环境：**javac + 模块化标准类库 + JVM（HotSpot）+ 一组工具** 被打成一个版本化的发行包，上游是 [OpenJDK](https://openjdk.org/)。它同时是编译器（源码 → class 文件）、运行时（装载并执行 class 文件）和工具箱（jshell / jlink / jpackage / jcmd / jfr …）。

> [!NOTE]
> Java is a blue collar language. It’s not PhD thesis material but a language for a job.
>
> -- by James Gosling

Java 里「一切皆对象」（见 [Basic](/docs/CS/Java/JDK/Basic/Basic.md) 的 Object 模型），但 JDK 的形状是被下面这几条约束推出来的，每一条同时是承诺和包袱：

| 约束 | 带来的设计 | 直接后果 |
| :-- | :-- | :-- |
| 一次编译、到处运行 | 源码先编成 class 文件，由 JVM 解释 + JIT 执行 | 字节码是唯一契约，JVM 可独立换实现（HotSpot / GraalVM / OpenJ9） |
| 向后兼容是硬承诺 | 旧 class 文件永远能跑在新 JVM 上，移除一个 API 要走多轮弃用 | 生态极厚；但高版本 class 不能跑低版本 JVM，迁移要靠 `--release` / `jdeprscan` |
| 半年一个特性版、约每三年一个 LTS | 非 LTS（如 26、27）只支持半年，LTS 才有多年支持 | 升级是周期性工程（[Upgrade](/docs/CS/Java/JDK/Upgrade.md)），写文档必须说清版本口径 |
| 模块化运行时（JPMS，JDK 9 起） | `java.base` 为根，其余模块按依赖组织，运行时镜像可裁剪 | 可用 jlink 裁最小运行时；JDK 17 起强封装默认打开，反射内部包要逐包 `--add-opens` |
| HotSpot 用 C++ 实现、C1/C2 两套 JIT、多 GC 并存 | 热点代码先 C1 后 C2（分层编译），GC 可插拔 | 峰值性能高，代价是启动慢、常驻内存大（见 Tuning） |

读之前先校准几处直觉，每条都按基线 JDK 25.0.5 的源码核过（口径见下文 Source Baseline）：

- **默认 GC 不是「一律 G1」**：只有 server-class 机器（active CPU ≥ 2 且物理内存 ≥ 1792 MB）才由人机工程学选 G1，否则回落 Serial（`gc/shared/gcConfig.cpp` 的 `select_gc_ergonomically` + `runtime/os.cpp` 的 `is_server_class_machine`）。JDK 27 的 [JEP 523](https://openjdk.org/jeps/523) 才取消回落
- **默认最大堆是物理内存的 25%**（`MaxRAMPercentage=25.0`），初始堆 1.5625%（`InitialRAMPercentage`）；容器里按 cgroup 限额算（Linux 的 `UseContainerSupport` 默认 true）
- **紧凑对象头在 JDK 25 只是产品特性，不是默认**：`UseCompactObjectHeaders` 默认 `false`，需显式 `-XX:+UseCompactObjectHeaders`；[JEP 534](https://openjdk.org/jeps/534) 在 27 才改成默认
- **`SecurityManager` 已经退场**：17 弃用（[JEP 411](https://openjdk.org/jeps/411)），24 永久禁用（[JEP 486](https://openjdk.org/jeps/486)），`-Djava.security.manager` 不再提供保护
- **不需要先 `javac`**：`java Foo.java` 直接编译运行单文件（JDK 11 起，JEP 330），22 起支持多文件（JEP 458）；交互式用 `jshell`
- **Metaspace 没有默认上限**（`MaxMetaspaceSize=max_uintx`），但 `MetaspaceSize`（首次触发 GC 的高水位）在 64 位平台默认 21 MB（`LP64_ONLY(21 * M)`）
- **CMS 已经不在**（JDK 14 移除，[JEP 363](https://openjdk.org/jeps/363)）；`-XX:+UseConcMarkSweepGC` 在新版本是启动失败而不是回退

## Version Baseline

本页与 `JDK/` 下各子页的**默认值、命令行选项与 API 状态，凡未注明版本的，一律以 JDK 25 LTS 为准**；源码事实基线是 `jdk25u` 的 tag **`jdk-25.0.5-ga`**（`make/conf/version-numbers.conf`：feature 25、update 5、版本日期 2026-10-20、`DEFAULT_VERSION_CLASSFILE_MAJOR=69`）。

### LTS Ladder

JDK 的版本是一条「半年特性版 + 约三年一个 LTS」的阶梯。本子树要覆盖所有仍有存量的 LTS —— **8 / 11 / 17 / 21 / 25**；每条 LTS 的定位与必须覆盖的差异如下（表是子树总线，机制在分册展开）：

| LTS | GA | class major | 默认 GC（无显式指定） | 相对上一条 LTS 的标志性变化 | Oracle Premier / Extended |
| :-- | :-- | :-- | :-- | :-- | :-- |
| **8** | 2014-03 | 52 | Parallel（短 `MaxGCPauseMillis` 可自动选 CMS；非 server-class 回落 Serial） | Lambda / Stream、`java.time`、`CompletableFuture`；PermGen 被 Metaspace 取代 | 至 2022-03 / 至 2030-12 |
| **11** | 2018-09 | 55 | G1（非 server-class 回落 Serial） | JPMS（9）、`var`（10）、标准 HTTP Client、ZGC / Epsilon 实验性、移除 Java EE 与 CORBA 模块 | 至 2023-09 / 至 2032-01 |
| **17** | 2021-09 | 61 | 同上 | 强封装默认（JEP 403）、Records / Sealed 终版、`SecurityManager` 弃用（411）、移除 CMS（14）与 Nashorn（15） | 至 2026-09 / 至 2029-09 |
| **21** | 2023-09 | 65 | 同上 | 虚拟线程终版（444）、Sequenced Collections（431）、分代 ZGC（439）、模式匹配 switch（441） | 至 2028-09 / 至 2031-09 |
| **25** | 2025-09 | 69 | 同上 | Scoped Values 终版（506）、紧凑对象头产品化（519，默认关）、分代 Shenandoah（521）、移除 32 位 x86（503） | 至 2030-09 / 至 2033-09 |

<div style="text-align: center;">

![LTS 阶梯：8 → 11 → 17 → 21 → 25（基线）](./img/jdk-lts-ladder-sketch.svg)

</div>

<p style="text-align: center;">
图 1. LTS 阶梯：8 → 11 → 17 → 21 → 25（基线）：每列一个 LTS，「GA / class major / 默认 GC」在上，「标志性变化」在下，27 只作前瞻。
</p>

补充口径：

- **当前最新非 LTS 是 JDK 27**（2026-09-15 GA，Premier 至 2027-03）；它有两处改变默认行为的变化：JEP 523（G1 成为所有环境的默认 GC）与 JEP 534（紧凑对象头默认开启）。**只作前瞻，不作正文默认值**。下一条 LTS 是 **29**（2027-09）
- 8 的默认 GC 除了 Parallel 之外，还有一条「`-XX:MaxGCPauseMillis` 足够短时自动选 CMS」的人机工程学分支（`should_auto_select_low_pause_collector`）；11–25 的默认 GC 逻辑完全一致（`select_gc_ergonomically`），27 起不再回落 Serial
- 支持期是 Oracle 的口径（各厂商 OpenJDK 发行版另有自己的期限，见 Ecosystem）；版本事实以 Oracle roadmap 与各 tag 的 `version-numbers.conf` 为准
- 逐版本特性清单见 [New](/docs/CS/Java/JDK/New.md)，升级检查表见 [Upgrade](/docs/CS/Java/JDK/Upgrade.md)

### Known Drift and Follow-up

基线切到 25 之后，P0 与 P1 覆盖已补齐并接入 [Basic](/docs/CS/Java/JDK/Basic/Basic.md)：P0 补了现代语言特性、日期时间、正则、安全与进程；P1 补了 FFM、JMX、HttpClient、Class-File API、JAXP 与字符集/国际化。广度复检后又闭合四项 P0 缺口：[Stream](/docs/CS/Java/JDK/Collection/Stream.md)（`java.util.stream` 源码级）、[MethodHandle](/docs/CS/Java/JDK/Basic/MethodHandle.md)（`java.lang.invoke` / invokedynamic / condy）、[VectorAPI](/docs/CS/Java/JDK/Basic/VectorAPI.md)（`jdk.incubator.vector`：species/mask/内存段访问、`VectorSupport` → C2 向量内建与标量回退）、重写 [Tools](/docs/CS/Java/JDK/Basic/Tools.md) 为 JDK 工具链分册（模块入口、诊断三通道、JFR、jshell）。agent 这条链随后补成三层：[Agent](/docs/CS/Java/JDK/Agent.md) 讲打包与两条装载路径，[Instrumentation](/docs/CS/Java/JDK/Basic/Instrumentation.md) 重写为源码级链路（双 JVMTI 环境、ClassFileLoadHook 派发、重定义代价），[JVMTI](/docs/CS/Java/JDK/JVM/JVMTI.md) 新增 `JVM/` 专页（阶段、能力集、事件控制器、虚拟线程支撑）。Loom 机制层一并补齐：[Continuation](/docs/CS/Java/JDK/JVM/Continuation.md) 与 [StackChunk](/docs/CS/Java/JDK/JVM/StackChunk.md) 两篇源码级分册，[Loom](/docs/CS/Java/JDK/Loom.md) 重写为含 Mechanism Map 与 LTS 差异表的枢纽。HttpClient 实现层再往下钻一层：[HttpClient 实现层](/docs/CS/Java/JDK/IO/HttpClient.md) 新增 `IO/` 分册，讲 `jdk.internal.net.http` 的 `MultiExchange` 循环、`SelectorManager` 线程模型、HTTP/1.1 连接池、HTTP/2 流准入与收发窗口，[HttpClient](/docs/CS/Java/JDK/Basic/HttpClient.md) 只保留 API 契约。FFM 实现层再往下钻一层：[FFM 实现层](/docs/CS/Java/JDK/JVM/FFM.md) 新增 `JVM/` 分册，讲 `jdk.internal.foreign.abi` 的 `CallArranger` / `CallingSequence` / `Binding` 配方、`DowncallLinker` / `UpcallLinker` 与 HotSpot `nep_invoker_blob` / `upcall_stub` 的桩生成、线程状态切换及 `critical` 的真实代价，[FFM](/docs/CS/Java/JDK/Basic/FFM.md) 只保留 API 契约。TLS 再往下钻一层新建 [TLS](/docs/CS/Java/JDK/Basic/TLS.md)（`Basic/` 分册）：讲 `SSLContextImpl` / `SSLConfiguration` 默认值、`SSLSocketImpl` 与 `SSLEngineImpl` 共用的 `TransportContext`、`SSLHandshake` 的 consumer / producer 消息驱动状态机、TLS 1.3 的 `SSLSecretDerivation` HKDF 标签与 Master Secret 切换顺序、`NewSessionTicket` / PSK 1-RTT resumption（**修正：JDK 25 不支持 0-RTT**）、记录层 AEAD / KeyUpdate 与 `X509TrustManagerImpl` 校验；[Security](/docs/CS/Java/JDK/Basic/Security.md) 只保留 API 契约并回链分册。**下表只跟踪尚未闭合的 P2 项**；已完成 25 回核的页面以表中「27 → 25 回核」行为准，正文里明确标注为前瞻的 JDK 27 变化（如 JEP 523 / JEP 534）属于版本说明，不再视为未核对。

| 范围 | 现状 | 后续需要 |
| :-- | :-- | :-- |
| 27 → 25 回核 | 已完成并回 `jdk-25.0.5-ga` 复核：`JVM/` 的 Object_Header、GC/CardTable、GC/Epsilon、Metaspace、Stack、Deoptimization、Startup_Acceleration、Handles、SymbolTable、ExecutionEngine、destroy、c2、JVM、JIT、TLAB、ClassFile、frame、Serviceability、Oop-Klass；`GC/` 的 GC、Serial、Parallel、G1（含堆布局）、G1/Barrier、G1/RSet、G1/ConcurrentMarking、G1/Evacuation、G1/MixedGC、G1/FullGC、G1/Predictions、G1/ClassUnloading、G1/StringDedup、G1/NUMA、G1/CardSetMemory、G1/Diagnostics、G1/PauseStateMachine、G1/Humongous、G1/Allocation、G1/RegionManager、G1/ReferenceProcessing、G1/Refinement、G1/EvacuationFailure、Shenandoah、Shenandoah/Generational | G1 子树已按 jdk-25 口径重写，并补齐 Code Root/类卸载、Region liveness/RSet tracking、String Deduplication、NUMA、CardSet 内存管理、诊断验证、暂停状态机与 VM Operations、Humongous 全生命周期、并发精炼与 Evacuation Failure 主题。G1 Barrier 已按 25 修正：JEP 475 走 `PhaseOutput::late_barrier_analysis()` 加 `G1BarrierStubC2`/`emit_stubs`，不是虚构的 `CodeGenerator`；RSet 已按 25 重写为归属模型（Region / 候选组共享 CardSet、FromCardCache、young / marking / retained / humongous 四类组）、tracking 三态与并发 rebuild、GC 内 merge → card table → ScanHR → ClearCardTable 全链路，DCQS 精炼拆到独立 Refinement 子册；枢纽页 `Region Types and Lifecycle` 已修正为 Remark 回收空 Region、Eager Reclaim、retained 在每次 Evacuation 的 `finalize_old_part()` 按预算尝试回收与 Full GC 处理 Humongous 的口径；P3 新增 Allocation（TLAB / outside-TLAB、G1Allocator 四类分配区、G1AllocRegion 退休与 retained、GC 期间 PLAB、satisfy_failed_allocation 兜底）与 RegionManager（四套 G1RegionToSpaceMapper、G1CommittedRegionMap 三态与锁协议、单条有序 free list 与 claimer、shrink 只标 Inactive 与后台 G1UncommitRegionTask）；P4 新增 Refinement（DCQS 与 paused buffer、primary / secondary / 协助 mutator 三类消费者、`pending_cards_target` 预算与迟滞、线程需求预测、buffer 的 clean / sort / refine 流水线、yield 断点与失败重投）与 EvacuationFailure（`G1EvacFailureRegions` 位图记账、pinned 预登记、self-forward、Restore / Process / Redirty 任务、retain 85% 阈值与 pinned 8 次老化；JDK 25 G1 无 `to-space exhausted` 后缀）；P5 新增 YoungCollector（`collect()` 五段主干、`G1BatchedTask` 的 serial / parallel 语义与 worker 数估算、Pre batch → `G1PrepareEvacuationTask` → initial / optional Evacuation → Cleanup 1 / 2 的任务编排、`G1RootProcessor` 根集合与三类根闭包、`PartialArrayState` 分段扫描与 `G1ParScanThreadStateSet` 状态流）；P6 新增 Policy（`G1Policy` 协作者与三个闭环、`decide_on_concurrent_start_pause()` 门控与短路、`G1YoungGenSizer` 五种模式与 desired / target 年轻代 sizing、Survivor 年龄组与 `G1SurvRateGroup`、`G1OldGenAllocationTracker` 毛分配 / 净增长、自适应 / 静态 IHOP、`record_young_collection_end()` 的 11 步顺序与 allocation failure / periodic collection 短路、Cleanup / Full GC 状态迁移、Mixed 预算与堆伸缩）；P7 新增 Telemetry（`G1GCPhaseTimes` 的 `_gc_pause_time_ms` 边界、serial 段与 `WorkerDataArray` 的阶段树、`min / avg / max / diff / sum / Workers` 与 work items、`G1GCParPhaseTimesTracker` / `G1EvacPhaseTimesTracker` 的 RAII 与 trim 时间转移、JFR 事件族及 young / Full / 并发的 phase 事件口径、`G1MonitoringSupport` / `G1MonitoringScope` 的逻辑分代与 jstat / MXBean 换算、Region 级 JFR 快照与变化）；P8 新增 LTS（G1 跨 8 / 11 / 17 / 21 / 25 源码对照：JDK 8 `UseG1GC=false` 与 `G1CollectorPolicy`、`G1MarkSweep` 串行 Full GC；JDK 11 `G1Policy` 拆分与并行 4 阶段 `G1FullCollector`、自适应 IHOP、统一日志；JDK 17 `G1NUMA`、PeriodicGC、`g1Trace` 与 `GCPhaseParallel`、`MergeRS` / `ScanHR` 阶段改名；JDK 21 `G1YoungCollector` + `G1BatchedTask`、per-region `G1CardSet`、`G1EvacFailureRegions`、Full GC 5 阶段；JDK 25 候选组共享 `G1CardSet`、JEP 423 Region Pinning、`RestoreEvacuationFailedRegions` 等阶段名更新）；P9 新增 ReferenceProcessing（双 `ReferenceProcessor` 的互补发现域：STW 负责 CSet / Survivor、CM 负责 Old / Humongous，Full GC 临时以整堆 subject 闭包托管 STW；共享三阶段协议与四个闭包；Young/Mixed 的 `G1STWRefProcProxyTask`、复制保活与 GC 本地脏卡队列；Remark 的 Preclean、`G1CMKeepAliveAndDrainClosure` 每 `G1RefProcDrainInterval` 排空与溢出 fatal；Full GC 的 `G1FullGCRefProcProxyTask` 复用 marker 标记栈） |
| 源码行号清理 | 全子树 0 处 `file:line` 引证。本轮清掉 frame（151）、c2（128）、SymbolTable（91）、Startup_Acceleration（74）、Stack（67）、Handles（63）、ClassFile（61）、TLAB（53）、Serviceability（49）、Deoptimization（46）、ExecutionEngine（44）、Metaspace（31）、destroy（24）及小页，共约 1150 处 | 后续新增/改动直接贴原文片段，不再写行号 |
| 8 / 11 / 17 / 21 源码基线 | 已按各自最新 GA tag（`jdk8u514-ga` / `jdk-11.0.33.1-ga` / `jdk-17.0.21.1-ga` / `jdk-21.0.13.1-ga`）稀疏检出 HotSpot G1 与共享 GC 相关源码到本机 `E:\Projects\refs\`；只覆盖 G1 取证所需子树，完整树仍按需补检 | G1 的 LTS 差异已按这四份源码复核（见 [G1 LTS](/docs/CS/Java/JDK/JVM/GC/G1/LTS.md)）；其余分册的 8 / 11 / 17 / 21 结论仍只引用 JEP 与 release notes，按各自主题补检对应子树 |
| LTS 差异表 | 六个子树枢纽均已补 `## LTS Differences`：[GC](/docs/CS/Java/JDK/JVM/GC/GC.md)（收集器，另含 [G1 LTS](/docs/CS/Java/JDK/JVM/GC/G1/LTS.md) 子册，收集器差异按 8 / 11 / 17 / 21 四份源码复核）、[Basic](/docs/CS/Java/JDK/Basic/Basic.md)（语言与 `java.lang` 核心库）、[Collection](/docs/CS/Java/JDK/Collection/Collection.md)（集合与 `Stream`）、[Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)（并发 API、`ForkJoinPool` / 虚拟线程默认值）、[IO](/docs/CS/Java/JDK/IO/IO.md)（IO/NIO/Socket 与直接内存上限）、[JVM](/docs/CS/Java/JDK/JVM/JVM.md)（class major、默认 GC、已移除 VM flag）；分册已展开到 `VirtualThread`、`ForkJoinPool`、`ThreadPoolExecutor`、`CompletableFuture`、`Thread`、`Future`、`Direct Buffer`、`NIO`、`Selector_Epoll`、`Object_Header`（`StructuredTaskScope` / `ScopedValues` 正文已有版本演进表）。JDK 25 列均核对 `jdk-25.0.5-ga` 源码，其他 LTS 列按 JEP 与 API 文档口径（G1 各册除外，已按四份旧 LTS 源码复核） | 其余重点分册按需展开（如 `FileChannel` 细节、`AsyncFileChannel` / `WatchService`、`Atomic` / `AQS`）；其他主题补齐 8 / 11 / 17 / 21 对应模块源码后，把「按 JEP 口径」的条目回核为源码结论 |

顺序建议：先做 27 → 25 回核（决定现有内容是否可信），再按 8 → 11 → 17 → 21 补差异 —— 8 和 11 是存量系统升级的主要起点。

## Source Baseline

本子树所有源码引证以 **OpenJDK `jdk25u` 仓库的 `jdk-25.0.5-ga` tag** 为准。它是完整源码树（`src/` + `make/` + `test/` 都在），本机检出在 `~/IdeaProjects/jdk25u/`，可直接 grep 与断点；路径口径与默认值的取证方式如下：

| 路径（相对源码根） | 放什么 | 示例 |
| :-- | :-- | :-- |
| `make/conf/version-numbers.conf` | 版本与 class major 的唯一事实源 | `DEFAULT_VERSION_FEATURE=25`、`DEFAULT_VERSION_CLASSFILE_MAJOR=69`、`DEFAULT_VERSION_DATE=2026-10-20` |
| `src/java.base/share/classes/` | 标准库主体（`java.lang` / `java.util` / `java.io` / `java.nio` / `java.net` / `java.time` / `java.util.concurrent` …） | `java/lang/String.java`、`java/util/HashMap.java` |
| `src/hotspot/share/` | JVM 跨平台源码（runtime、gc、compiler、classfile、oops、services …） | `runtime/os.cpp`、`gc/shared/gcConfig.cpp`、`compiler/compiler_globals.hpp` |
| `src/hotspot/os/`、`os_cpu/`、`cpu/` | 平台相关部分（Linux / BSD / Windows；x86 / aarch64 / riscv / s390 …） | `os/linux/globals_linux.hpp`、`os_cpu/linux_x86/globals_linux_x86.hpp` |
| `src/<module>/share/classes/` | 其余 JDK 模块 | `java.net.http`、`jdk.jfr`、`jdk.attach`、`jdk.incubator.vector` |

- 正文里的 HotSpot 路径相对 `src/hotspot/` 写（如 `gc/shared/gcConfig.cpp`），类库路径相对 `src/<module>/share/classes/` 写（如 `java/util/HashMap.java`）；**不写行号**，讲机制就贴该处原文片段，非连续代码不拼成一段
- 默认值优先取 `runtime/globals.hpp`、`gc/shared/gc_globals.hpp`、`os_cpu/*/globals_*.hpp` 里的字段定义与 ergonomics 代码，不沿用旧资料或二手文章的数字
- 换基线时先换 tag 与版本号，再按上节「Known Drift and Follow-up」逐条回核，不要批量替换正文
- 8 / 11 / 17 / 21 的源码树已为 G1 取证按 tag 稀疏检出到 `E:\Projects\refs\`（`jdk8u514-ga` / `jdk-11.0.33.1-ga` / `jdk-17.0.21.1-ga` / `jdk-21.0.13.1-ga`），路径与取证口径同 Source Baseline；只覆盖各自 G1 与共享 GC 相关子树，其他主题使用这些 LTS 前仍需补检对应模块

## Quick Start

JDK 发行包解压即用，没有服务端配置；日常最短的一条链路是「编译 → 运行 → 诊断」：

```shell
javac -d out src/Hello.java          # 编译：生成 out/Hello.class（major 69）
java -cp out Hello                   # 运行：启动 HotSpot，Bootstrap ← Platform ← System 装载
java src/Hello.java                  # 11+：单文件源码直接运行（JEP 330）；22+ 支持多文件（JEP 458）
jshell                               # 9+：交互式 REPL（JEP 222）

java --list-modules                  # 列出运行时镜像内的模块
jlink --add-modules java.base --output runtime-min   # 裁一个只含 java.base 的运行时
jpackage --name app --input lib --main-jar app.jar   # 打原生安装包（16+ 产品特性）

jdeps --jdk-internals app.jar        # 列出对 JDK 内部 API 的依赖（17+ 迁移必查）
jdeprscan --release 25 app.jar       # 扫 deprecated-for-removal 的 API
jcmd <pid> VM.flags -all             # 看该进程实际生效的全部 VM 选项与来源
```

几个容易混淆的入口：`java` 启动器自己会做「取参 → 预置环境 → 加载 `libjvm` → 解析参数与路径 → 创建 VM 并调 `main`」（细节见 [JVM](/docs/CS/Java/JDK/JVM/JVM.md) 的启动链路）；`javac` 是 Java 写的编译器（`jdk.compiler` 模块），不是 JVM 的一部分；`jar` 只是 zip 打包，运行时靠的是 classpath / module path，不是 jar 本身。

## Architecture

JDK 由三块组成：**工具链**、**模块化类库**、**JVM**。工具链与类库帮助「把 Java 源码变成 class 文件」，JVM 负责「把 class 文件跑起来」。图中所有默认值与阈值都来自 `jdk-25.0.5-ga`：

<div style="text-align: center;">

![JDK 25 全景：工具链、模块化类库与 HotSpot 四段](./img/jdk-overview-sketch.svg)

</div>

<p style="text-align: center;">
图 2. JDK 25 全景：工具链、模块化类库与 HotSpot 四段：上排是组成，中排是 .java 到 JVM 的路径，下排是横向设施与 native / OS。
</p>

### Three Parts

| 部分 | 典型内容 | 归属分册 |
| :-- | :-- | :-- |
| 工具链 | javac、jar、jlink、jpackage、jshell、javadoc、jdb、jcmd、jfr、jhsdb、jdeprscan、jdeps、keytool、jarsigner | [Basic](/docs/CS/Java/JDK/Basic/Basic.md)（Tools）、本页 Quick Start |
| 类库 | `java.base`（根模块，含 `java.lang` / `java.util` / `java.io` / `java.nio` / `java.net` / `java.time` / `java.util.concurrent` …）、`java.net.http`、`java.sql`、`java.xml`、`java.desktop` 等标准模块 + `jdk.compiler` / `jdk.jfr` / `jdk.attach` / `jdk.jlink` / `jdk.incubator.vector` 等实现模块 | [Basic](/docs/CS/Java/JDK/Basic/Basic.md)、[Collection](/docs/CS/Java/JDK/Collection/Collection.md)、[Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)、[IO](/docs/CS/Java/JDK/IO/IO.md) |
| JVM（HotSpot） | 类加载、运行时数据区、解释器与 C1/C2 分层编译、GC、Serviceability（JFR / JVMTI / dcmd）、JNI / FFM 边界 | [JVM](/docs/CS/Java/JDK/JVM/JVM.md)、[GC](/docs/CS/Java/JDK/JVM/GC/GC.md) |

### Modules

JDK 25 的 `src/` 下有 **70 个模块目录**（`hotspot`、`demo`、`utils` 不是模块）。它们不是扁平的：

- **`java.base` 是唯一的根**：其余所有模块都依赖它；没有 `java.base` 就没有 `Object`、`String`、`Class`，连模块系统本身也无法描述
- **`java.se` 是标准库聚合模块**：它只把一组 SE 模块 `requires transitive` 起来，本身不含类
- **`jdk.*` 两类**：一类是工具与实现（`jdk.compiler`、`jdk.jartool`、`jdk.jlink`、`jdk.jfr`、`jdk.attach`…），一类是内部实现（`jdk.internal.*`，17 起强封装，外部不能直接访问），还有孵化模块（`jdk.incubator.vector`）
- 运行时镜像由这些模块拼成：`jlink` 只保留下游 `requires` 的闭包，所以「最小运行时」的代价就是丢掉标准库的一部分模块

### Layer Ladder

从读者视角，整个子树是四层，自上而下逐层变慢但更接近硬件：

1. **源码与语言**（`Basic`）：类型系统、对象模型、泛型擦除、Lambda、注解、反射、模块
2. **class 文件**：字节码 + 常量池 + 属性表（`ClassFile`）；major 版本 = feature + 44
3. **JVM 运行时**（`JVM` / `GC`）：类加载 → 运行时数据区 → 执行引擎 → GC
4. **native / OS**：`java` 进程最终是 `pthread` + `mmap` + 系统调用；JNI（旧）与 FFM API（Panama，22 终版）是仅有的两道门

## Execution Pipeline

一份源码到进程退出要走五段，每一段对应一个子树的落点：

1. **编译**：`javac` 解析、属性检查、符号解析、生成 class 文件；`--release 25` 决定目标 major，不是用哪个 JDK 编译就生成哪个版本
2. **装载与链接**：Bootstrap（`lib/modules`，含 `java.base`）← Platform ← System 三层类加载器委派；链接含校验、准备、解析；JDK 17 起强封装默认打开，反射访问 `jdk.internal.*` 会抛 `InaccessibleObjectException`
3. **初始化**：执行 `<clinit>`，与父类、接口有严格的初始化顺序（`Basic` 的对象模型）
4. **执行**：解释器 → C1（Tier 3 编译阈值默认 `Tier3InvocationThreshold=200`）→ C2（Tier 4 默认 `Tier4InvocationThreshold=5000`）；分层编译默认开启，推测失败时去优化回退解释
5. **内存回收与退出**：堆 / 元空间 / 线程栈 / 直接内存分别受不同参数约束，GC 按收集器策略触发；进程退出走 shutdown hooks，异常崩溃路径与 `halt` 见 `JVM` 的 destroy 篇

## Tuning

调 JVM 先分清「堆内 / 堆外 / 栈 / 元空间」四笔账，再谈收集器；大多数「慢」是与负载不匹配，而不是缺少魔法开关（`Performance` 一节的常识仍然成立：没有普适的 go faster 开关，只有用测量换来的取舍）。

- **堆**：`-Xms` / `-Xmx` 显式定上下界；默认上限是物理内存（容器内是 cgroup 限额）的 25%，初始堆只有 1.5625%。生产一般把 `-Xms` 与 `-Xmx` 设成相等，避免扩容抖动
- **GC**：25 上 server-class 机器默认 G1；超大堆低暂停优先评估分代 ZGC（JDK 23 起为默认模式），低延迟但中等堆可看 Shenandoah（25 起分代模式转正），吞吐优先才考虑 Parallel，仅调试用 Epsilon；选型见 [GC](/docs/CS/Java/JDK/JVM/GC/GC.md)
- **元空间**：`MaxMetaspaceSize` 默认无上限，`MetaspaceSize`（首次触发 GC 的高水位）默认 21 MB（64 位）；类加载器泄漏时 Heap 正常而 Metaspace 一路涨
- **线程与栈**：64 位平台 `ThreadStackSize` 默认 1024 KB；高并发 I/O 场景优先虚拟线程（21+，见 [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)），而不是把线程池开大
- **启动**：CDS 默认开启，配合 AppCDS（`-XX:SharedArchiveFile`）可省类加载时间；AOT 类加载与链接（24+）和后续 Leyden 见 `JVM` 的 Startup_Acceleration 篇
- **编译**：分层编译默认开；短命批处理可用 `-XX:TieredStopAtLevel=1` 缩短启动，长服务不建议关 C2；CodeCache 打满会退化解译，用 `-Xlog:compilation` 与 `-XX:+PrintCompilation` 看
- **容器**：Linux 上 `UseContainerSupport` 默认 true，CPU 与内存按 cgroup 限额计算；不要在容器里再写死宿主机大小的 `-Xmx`
- **测量**：先用 JFR / async-profiler 定位再改参数；不要靠拍脑袋抄别人的启动脚本

## Troubleshooting

排查顺序是「先分层、再抓现场」，不是先调大参数：

| 症状 | 更可能的一层 | 第一步 |
| :-- | :-- | :-- |
| `OutOfMemoryError: Java heap space` | 堆 | `-Xlog:gc*` 看增长形态；`jcmd <pid> GC.heap_info`；必要时 dump 堆分析持有链 |
| `OutOfMemoryError: Metaspace` | 元空间 / 类加载器泄漏 | `jcmd <pid> VM.metaspace`、`VM.classloader_stats`；查动态生成类与 ClassLoader 引用 |
| `OutOfMemoryError: Direct buffer memory` | 堆外内存 | 查 `-XX:MaxDirectMemorySize` 与 NIO 直接缓冲；`-XX:NativeMemoryTracking=summary` |
| `unable to create native thread` | 线程 / 栈 / 进程上限 | `ulimit -u`、线程数、`-Xss`；容器 PID 限额 |
| `UnsupportedClassVersionError` | class 文件版本 | `javap -v` 看 major，对照 Version Baseline 的 LTS 表 |
| `InaccessibleObjectException` | 强封装（17+） | 确认要访问的包，启动参数逐包 `--add-opens` / `--add-exports`，或升级依赖 |
| `NoSuchMethodError` / `NoClassDefFoundError` | 依赖冲突 / module path | `jdeps`、依赖树、`--describe-module`；排查同名类多版本 |
| CPU 高但吞吐低 | 编译线程 / GC / 自旋 | `top -H` + `jstack`；`-XX:+PrintCompilation`；`-Xlog:gc*` |
| 停顿时间长 | GC 或 safepoint | `-Xlog:gc*:file=gc.log:time,uptime,level,tags`；看 Young / Mixed / Full 与 safepoint 原因 |
| 启动慢 | 类加载 / JIT | `-Xlog:class+load`、CDS、`-XX:TieredStopAtLevel=1` 对比 |

常用观测入口：`jcmd`（dcmd 与 JFR 的统一入口）、`jstack` / `jmap` / `jstat`（经典三件套）、JFR（事件式剖析）、NMT（native 内存账本）、`jhsdb`（挂起或 core 的 HotSpot 结构检视）。Serviceability 的机制见 [JVM](/docs/CS/Java/JDK/JVM/JVM.md) 的 Serviceability 篇。

## Common Pitfalls

- **把「默认 GC 是 G1」当铁律**：25 及以前只在 server-class 机器上成立；1 CPU 或内存不足 1792 MB 的容器 / 小机回落 Serial，27 才堵上这条路
- **把某条 LTS 的行为默认为所有版本**：`--illegal-access` 在 17 已被移除、CMS 在 14 已删除、32 位 x86 在 25 已移除 —— 正文未标版本的「默认」只属于 25
- **把 27 的前瞻表述抄进默认值**：紧凑对象头默认开启、G1 全环境默认都是 27 的事；在 25 上照写会得到相反的结论
- **用 `-Xmx` 解决一切 OOM**：先分清堆 / 元空间 / 直接内存 / 线程栈 / native；堆外与元空间涨时调 `-Xmx` 无济于事
- **以为 `System.gc()` 一定能回收、`finalize` 还会被调用**：`System.gc()` 只是建议；`finalize` 已弃用，新代码用 `Cleaner` / `Arena`
- **依赖 `sun.*` / `jdk.internal.*` 反射**：17 起默认强封装，旧库要么升级要么逐包 `--add-opens`，不能指望 `--illegal-access=permit`
- **在容器里不设堆、或按宿主机内存设 `-Xmx`**：25 默认感知 cgroup，写死反而容易 OOMKill
- **把失败当异常忽略**：`NoClassDefFoundError` 往往是初始化失败的二次异常，要向上看最初的 `ExceptionInInitializerError`

## Version Changes

跨 LTS 升级时，真正会「静默改变行为」或直接编译失败的变化集中在下面这几组（逐版本特性见 [New](/docs/CS/Java/JDK/New.md)，迁移步骤见 [Upgrade](/docs/CS/Java/JDK/Upgrade.md)）：

| 跳变 | 升级前必查 | 关键 JEP / 版本 |
| :-- | :-- | :-- |
| **8 → 11** | 移除 Java EE / CORBA 模块（`java.xml.bind`、`javax.annotation` 等）；模块路径与 `--add-modules`；G1 成为默认 GC | [JEP 320](https://openjdk.org/jeps/320)、[JEP 248](https://openjdk.org/jeps/248)（9）、[JEP 261](https://openjdk.org/jeps/261) |
| **11 → 17** | `--illegal-access` 被移除（强封装默认）；CMS / Nashorn 已删除；`SecurityManager` 弃用；Records / Sealed 可用于新代码 | [JEP 403](https://openjdk.org/jeps/403)、[JEP 363](https://openjdk.org/jeps/363)、[JEP 372](https://openjdk.org/jeps/372)、[JEP 411](https://openjdk.org/jeps/411) |
| **17 → 21** | 虚拟线程可选启用；动态加载 Agent 会告警；分代 ZGC 成为默认模式（23 起） | [JEP 444](https://openjdk.org/jeps/444)、[JEP 451](https://openjdk.org/jeps/451)、[JEP 474](https://openjdk.org/jeps/474)（23） |
| **21 → 25** | 32 位 x86 端口移除；`SecurityManager` 永久禁用（24）；`Unsafe` 内存访问方法告警 / 弃用；紧凑对象头可显式开启 | [JEP 503](https://openjdk.org/jeps/503)、[JEP 486](https://openjdk.org/jeps/486)、[JEP 471](https://openjdk.org/jeps/471)、[JEP 498](https://openjdk.org/jeps/498) |
| **25 → 27（前瞻）** | G1 全环境默认；紧凑对象头默认开启 | [JEP 523](https://openjdk.org/jeps/523)、[JEP 534](https://openjdk.org/jeps/534) |

## Security

`SecurityManager` 自 JDK 17 弃用（[JEP 411](https://openjdk.org/jeps/411)），JDK 24 永久禁用（[JEP 486](https://openjdk.org/jeps/486)）——`-Djava.security.manager` 在新版本不再提供保护，反而会在启动时报错。现代 Java 应用的安全边界应依赖：

- 模块强封装（[Basic](/docs/CS/Java/JDK/Basic/Basic.md) 的 module 篇）与 `--add-opens` / `--add-exports` 的最小授权
- 对外部来源（反序列化、JNI、native access）的显式校验；24+ 对 JNI 使用有受限告警（[JEP 472](https://openjdk.org/jeps/472)），可用 `--enable-native-access` 逐模块放行
- 加密与协议：TLS 1.3 自 JDK 11 提供（[JEP 332](https://openjdk.org/jeps/332)）；JDK 25 交付 PEM 编码与 KDF API（JEP 470 / 510），`jdk-25.0.5-ga` 源码的 `NamedGroup` / `KEMKeyExchange` 已支持混合 KEM 且默认 named group 首位为 `X25519MLKEM768`（见 [TLS](/docs/CS/Java/JDK/Basic/TLS.md)，不要再沿用「JDK 27 起才支持后量子混合密钥交换」的旧口径）；JDK 25 的 TLS 1.3 不支持 0-RTT，会话恢复只走 1-RTT PSK
- 相关命令行工具：`keytool`（密钥与证书库管理）、`jarsigner`（JAR 签名）、`jdeps`（查内部 API 耦合）

### Zip Bomb Attack

The central idea of zip bomb attacks is to exploit the characteristics of the zip compressor and its techniques to create small and easy-to-transport zip files. However, these files require many computational resources (time, memory, or disk) to uncompress. The most common objective is to rapidly consume available memory or CPU; an application that accepts untrusted archives should cap decompressed size, entry count and ratio, or validate upstream.

## Ecosystem

### Distributions

除 Oracle JDK / OpenJDK 官方构建外，国内外厂商与组织维护着各自的 JDK 分支：

- [毕昇 JDK](https://www.openeuler.org/zh/other/projects/bishengjdk/)（openEuler，ARM 优化）、阿里巴巴 Dragonwell（支持 JWarmup，灰度预热后可把编译结果带到生产）、腾讯 Kona 8（把高版本 JFR / CDS 移植到 8）、龙芯 JDK（带 JIT 的 MIPS 支持）
- 以及 Amazon Corretto、Azul Zulu、BellSoft Liberica、Eclipse Temurin、Microsoft Build of OpenJDK、Red Hat build of OpenJDK、GraalVM 等；各家的支持期与默认收集器可能和 Oracle 不同，选型时看发行方自己的支持矩阵

自建 / 学习构建见 [Robinpig/jdk](https://github.com/Robinpig/jdk)（分支 jdk8 / jdk11 / jdk17 / jdk21 / main）；标准构建入口是 `bash configure` 后 `make images`（见 Source Reading and Debugging）。

### OpenJDK Projects and JEP

OpenJDK 下辖多个子项目，多是为某一较大特性立项，关注它们可以了解 Java 社区的最新动向：

1. **Amber**：面向生产力提升的语言特性孵化，产出模式匹配、switch 表达式、文本块、局部变量类型推导
2. **Coin**：决定进入 JDK 7 的小改动（钻石类型推导、try-with-resources）
3. **Graal**：基于 JVMCI 的编译器与 GraalVM，目标是一套 VM 运行多语言
4. **Jigsaw**：孵化了 Java 9 的模块系统
5. **Kulla**：交互式 REPL 工具，即 JEP 222 的 JShell
6. **Loom**：虚拟线程、Continuation 与轻量级并发，见 [Loom](/docs/CS/Java/JDK/Loom.md)
7. **Panama**：JVM 与机器代码的桥（FFM API、Vector API、新 JNI）
8. **Shenandoah**：低暂停收集器，在并发标记上增加了并发压缩
9. **Sumatra**：让 Java 利用 GPU / APU 等异构算力
10. **Tsan**：Thread Sanitizer 检查，发现 Java 与 JNI 代码的数据竞争
11. **Valhalla**：值类型、嵌套访问控制与基本类型泛型，见 [Valhalla](/docs/CS/Java/JDK/Valhalla.md)
12. **ZGC**：低延迟、暂停时间不随堆扩大而增长的分代收集器（着色指针、读屏障、Region、NUMA）
13. **Lilliput**：缩小对象头（已产出 JEP 450 / 519 / 534 系列）

**JEP（Java Enhancement Proposal）** 是 Java 改进提案：社区需要较大代码变更或值得广泛讨论的工作时起草正式 JEP。JEP 之于 Java 如同 PEP 之于 Python、RFC 之于 Rust；处于草案与候选状态的 JEP 不能保证最终进入发行版。**JSR（Java Specification Request）** 常与 JEP 一起出现：少数成熟的 JEP 会由 JSR 进一步规范化，形成或修改语言规范。

### Sibling Java Notes

同级 `CS/Java/` 目录还有：连接池 [ConnectionPool](/docs/CS/Java/ConnectionPool/ConnectionPool.md)（HiKariCP、Druid、DBCP）、工具 [Tools](/docs/CS/Java/Tools/Tools.md)（Arthas、JFR、Lombok）、序列化与缓存（Jackson、Gson、Codec、JCache、Ehcache、Guava_Cache）、并发框架 Disruptor、HTTP 客户端 Retrofit、AOP AspectJ、测试 JUnit、日志 Log4j、运行时 Quarkus、以及语言层 OOP。它们与 JDK 的关系是「构建在标准库之上」，JDK 本身的内部机制只看本子树。

## Source Reading and Debugging

### Build from Source

```shell
bash configure --with-conf-name=jdk25    # 依赖按 distro 安装文档补齐（autoconf / gcc 等）
make images                              # 产出 build/jdk25/images/jdk
make CONF=jdk25 images                   # 指定 conf 名称构建
```

构建产物在 `build/<conf>/images/jdk`；调试 `libjvm` 用 `--with-debug-level=slowdebug` 重新配置。源码树里 grep 是最有效的入口：先定位文件（`git grep` / `rg`），再断点。

### Inspect and Debug

- `-XX:+PrintFlagsFinal -version | grep -i <flag>`：看默认值与最终值；`jcmd <pid> VM.flags -all` 看运行中进程
- `-Xlog:gc*:file=gc.log:time,uptime,level,tags`：统一日志（9+）；`-Xlog:class+load=info` 看类加载，`-Xlog:compilation` 看编译
- `-XX:+PrintCompilation`：C1/C2 编译事件与去优化；`-XX:NativeMemoryTracking=summary` + `jcmd <pid> VM.native_memory summary` 看 native 账本
- `jcmd <pid> help`：列出该版本可用的诊断命令；`jcmd <pid> VM.metaspace` / `VM.classloader_stats` / `GC.heap_info` 是排查元空间与堆的常用入口（命令名前缀以 `jcmd help` 的实际输出为准）
- `jhsdb`：附加到进程或 core 文件检视 HotSpot 结构；JFR 录制用 `jcmd <pid> JFR.start duration=60s filename=rec.jfr`
- 本地复现优先用 `jshell` 或单文件源码启动（`java Test.java`），不必起构建工具

## How to Read This Subtree

这棵树回答两个问题：**Java 代码在语言层是什么形状**，以及**它在 HotSpot 里怎么被执行、分配和回收**。按因果顺序而不是重要性排列：

先读 [Basic](/docs/CS/Java/JDK/Basic/Basic.md)（对象与类型模型、语言语义、现代语言特性与日期时间 / 正则 / 安全 / 进程 / HTTP / XML / 字符集等标准库基础，以及反射 / `Unsafe` / JNI / FFM 的边界），它决定了一切上层行为的语义；接着是 [Collection](/docs/CS/Java/JDK/Collection/Collection.md)（集合的遍历、四类实现与 [Stream](/docs/CS/Java/JDK/Collection/Stream.md) 惰性流水线，接口契约如何约束实现）与 [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)（JMM、锁与同步器、线程池、Loom 虚拟线程），两者共同回答「日常代码怎么写」；再往下一层是 [IO](/docs/CS/Java/JDK/IO/IO.md)（BIO / NIO / AIO、Selector 与 epoll / io_uring、Direct Buffer），把 Java 与操作系统接起来；最后是 [JVM](/docs/CS/Java/JDK/JVM/JVM.md)（类加载、运行时数据区、解释器与 C1/C2、JIT、去优化、CodeCache、启动与销毁、Serviceability）与 [GC](/docs/CS/Java/JDK/JVM/GC/GC.md)（收集器全景、写屏障与三色标记、G1 / ZGC / Shenandoah 等分页）。

请求之外还有几条横切主题：版本演进读 [New](/docs/CS/Java/JDK/New.md)（逐版本 JEP），升级迁移读 [Upgrade](/docs/CS/Java/JDK/Upgrade.md)，孵化中的大方向读 [Loom](/docs/CS/Java/JDK/Loom.md) 与 [Valhalla](/docs/CS/Java/JDK/Valhalla.md)；运行时增强链路是 [ASM](/docs/CS/Java/JDK/ASM.md) / [Class-File API](/docs/CS/Java/JDK/ClassFileAPI.md) → [Agent](/docs/CS/Java/JDK/Agent.md) → Instrumentation（示例见 `Extension/AgentDemoExample.md`），运行时管理面见 [JMX](/docs/CS/Java/JDK/JMX.md)；Web 规范与 Servlet 容器接口在 [Servlet](/docs/CS/Java/JDK/Servlet.md)（实现见 `Framework/Tomcat`、`Jetty`、`Undertow` 子树）；Java 生态里的定时任务总览在 `sche.md`。生态库（连接池、JSON、日志、测试、Quarkus 等）留在同级 `CS/Java/` 目录，不归本子树。

带着具体目的进来时，不必按因果顺序读，直接走这张表：

| 目的 | 起点 |
| :-- | :-- |
| 第一次编译运行、搞清 JDK 有什么 | Quick Start → [JVM](/docs/CS/Java/JDK/JVM/JVM.md) → [Basic](/docs/CS/Java/JDK/Basic/Basic.md) |
| 线上 OOM / CPU 高 / 停顿长 | Troubleshooting → [GC](/docs/CS/Java/JDK/JVM/GC/GC.md) → Tuning |
| 面试或源码深挖 | [JVM](/docs/CS/Java/JDK/JVM/JVM.md) → [GC](/docs/CS/Java/JDK/JVM/GC/GC.md) → [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md) |
| 准备升级 LTS（8/11/17/21/25） | Version Baseline → [Upgrade](/docs/CS/Java/JDK/Upgrade.md) → [New](/docs/CS/Java/JDK/New.md) |
| 写/用 Agent、字节码增强 | [Agent](/docs/CS/Java/JDK/Agent.md) → [Class-File API](/docs/CS/Java/JDK/ClassFileAPI.md) / [ASM](/docs/CS/Java/JDK/ASM.md) → [Basic](/docs/CS/Java/JDK/Basic/Basic.md) |
| 线上观测与运行时管理 | [JMX](/docs/CS/Java/JDK/JMX.md) → [Tools](/docs/CS/Java/JDK/Basic/Tools.md) → [JVM](/docs/CS/Java/JDK/JVM/JVM.md) |
| 学 IO 模型与 Linux 机制对应 | [IO](/docs/CS/Java/JDK/IO/IO.md) → [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md) |
| 读源码、断点调试 HotSpot | Source Reading and Debugging → [JVM](/docs/CS/Java/JDK/JVM/JVM.md) |

## Links

- [JVM](/docs/CS/Java/JDK/JVM/JVM.md)
- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)
- [IO](/docs/CS/Java/JDK/IO/IO.md)
- [New](/docs/CS/Java/JDK/New.md)
- [Upgrade](/docs/CS/Java/JDK/Upgrade.md)
- [Java 语言入口](/docs/CS/Java/Java.md)

## References

1. [OpenJDK JDK 25 Project](https://openjdk.org/projects/jdk/25/)
2. [Java SE 25 API Specification](https://docs.oracle.com/en/java/javase/25/docs/api/)
3. [The Java Language Specification, Java SE 25 Edition](https://docs.oracle.com/javase/specs/jls/se25/html/)
4. [The Java Virtual Machine Specification, Java SE 25 Edition](https://docs.oracle.com/javase/specs/jvms/se25/html/)
5. [OpenJDK jdk25u: jdk-25.0.5-ga](https://github.com/openjdk/jdk25u/tree/jdk-25.0.5-ga)
6. [OpenJDK JEP Index](https://openjdk.org/jeps/0)
7. [Oracle Java SE Support Roadmap](https://www.oracle.com/java/technologies/java-se-support-roadmap.html)
8. [Java Version Almanac](https://javaalmanac.io/jdk/)
9. [The Java Language Environment: Contents A White Paper](https://www.oracle.com/java/technologies/language-environment.html)
10. [The Java Tutorial](https://docs.oracle.com/javase/tutorial/)