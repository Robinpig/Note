## Introduction

Go 的垃圾回收器是**并发标记清除（concurrent mark-sweep）**：与业务 goroutine（mutator）并发运行、类型精确（type-accurate）、支持多核并行标记，通过写屏障保证并发正确性；它**不分代、不压缩**，因此对象地址在生命周期内稳定（这对指针、cgo、`unsafe` 与外部 C 库都友好），代价是存在内存碎片，需要 scavenger 归还空闲页给操作系统。

本文以 go1.27.5 源码（`runtime/mgc*.go`、`runtime/mgcpacer.go`、`runtime/mgclimit.go`、`runtime/mgcscavenge.go`）为基线，讲清一个 GC 周期、写屏障与分配辅助、GOGC/`GOMEMLIMIT`/CPU 限流、1.26 默认启用的 Green Tea 标记算法与 scavenger 归还链路。分配器侧的对象/span 组织见 [memory](/docs/CS/Go/Runtime/memory.md)，调度器与 sysmon 的协作见 [GMM](/docs/CS/Go/Runtime/GMM.md)、[sysmon](/docs/CS/Go/Runtime/sysmon.md)。

## Mental Model

`runtime/mgc.go` 开头的总注释把设计口径写得很完整（节选）：

```go
// The GC runs concurrently with mutator threads, is type accurate (aka precise), allows multiple
// GC threads to run in parallel. It is a concurrent mark and sweep that uses a write barrier. It is
// non-generational and non-compacting. Allocation is done using size segregated per P allocation
// areas to minimize fragmentation while eliminating locks in the common case.
//
// The algorithm decomposes into several steps.
// ...
// 1. GC performs sweep termination.
//    a. Stop the world. This causes all Ps to reach a GC safe-point.
//    b. Sweep any unswept spans. There will only be unswept spans if
//    this GC cycle was forced before the expected time.
// 2. GC performs the mark phase.
//    a. Prepare for the mark phase by setting gcphase to _GCmark
//    (from _GCoff), enabling the write barrier, enabling mutator
//    assists, and enqueueing root mark jobs. ...
// 3. GC performs mark termination.
// 4. GC performs the sweep phase.
// 5. When sufficient allocation has taken place, replay the sequence
```

要点拆开：

| 设计选择 | 含义 | 工程后果 |
| :--- | :--- | :--- |
| 并发标记 | 标记与业务 goroutine 同时跑，只有开始/结束两个短 STW | 暂停通常亚毫秒到毫秒级；代价是写屏障与分配辅助税 |
| 非移动（non-moving） | 对象分配后地址不变 | Go 指针、`unsafe.Pointer`、cgo 传指针、外部库持有 Go 地址都依赖这个；代价是无压缩、有碎片 |
| 非分代（non-generational） | 每轮标记整个存活堆 | 没有年轻代/老年代复制，弱引用/终结器语义简单；短命对象靠逃逸分析、tiny/小对象分配器与栈上分配消化 |
| 精确扫描 | 依赖编译器生成的指针图，而不是保守猜指针 | 栈、全局、堆对象都能精确找到指针；仅极少数 runtime 特殊位置保守扫描 |
| 写屏障 + 分配辅助 | 并发标记期间写入指针要着色；分配要按比例替 GC 干活 | 高分配速率会转化为主业务延迟（assist），这就是 pacer 存在的理由 |

## GC Cycle

触发入口是 `gcTrigger`：`gcTriggerHeap`（堆目标）、`gcTriggerTime`（`forcegcperiod` 2 分钟兜底）、`gcTriggerCycle`（`runtime.GC()` 等显式触发）。`gcStart` 完成以下阶段：

1. **Sweep termination（STW）**：所有 P 到安全点；如果上一轮还有未清扫的 span（强制 GC 时可能发生），先清扫完。
2. **Mark setup（STW）**：`gcphase` 从 `_GCoff` 切到 `_GCmark`，开启写屏障（`writeBarrier.enabled`），开启 mutator assist，准备根标记任务；随后 start the world。
3. **Concurrent mark**：标记由三类工作共同推进——后台 mark worker（调度器每轮在 `findRunnable` 里按比例安排）、分配辅助 assist（每当分配超过配额，分配方先做等量扫描工作）、以及根扫描（所有 goroutine 栈、全局变量、运行时数据结构）。根扫描会暂停单个 goroutine 的栈，但不需要 STW。
4. **Mark termination（STW）**：分布式终止检测（`gcMarkDone`）确认没有根任务和灰色对象后，进入 `_GCmarktermination`，关闭 worker/assist，flush 各 P 的 mcache，统计本轮存活与开销。
5. **Sweep**：`_GCoff`，关闭写屏障；清扫是**并发、惰性**的——分配需要 span 时先清扫可回收的 span，后台 sweeper 同时按 span 逐个清扫；finalizer 在所有 span 清扫完后才被启动。

标记阶段写屏障同时着色"被覆盖的旧指针"和"写入的新指针"（Dijkstra + Yuasa 混合，`mbarrier.go`），新分配对象在标记期间直接标黑（allocate-black），所以新对象无需再扫。标记期间分配的对象不会因为"分配时未初始化"被 GC 误扫，靠的是写屏障与 publication barrier 的配合。

## Assists and Write Barriers

- **Assist（分配辅助）**：`gcController` 根据当前堆增长与剩余标记工作给每个 P 记"信用"；分配超过阈值时 `deductAssistCredit` 让当前 goroutine 自己执行 `gcDrainN` 偿还信用。它保证"分配得越多，帮 GC 扫得越多"，防止 mutator 在标记完成前把堆撑爆。
- **写屏障**：只在 `_GCmark`/`_GCmarktermination` 期间启用；对指针字段的写入走混合屏障，确保"删除的旧引用"与"写入的新引用"都不会丢标记。栈上的写屏障历史版本会记录增量，栈被重新扫描后清除。
- **分配黑**：标记期间新分配的对象直接视为已标记（其字段初始全 nil，无需扫描），`gcmarknewobject` 在 `writeBarrier.enabled` 时设置标记位。
- **非抢占安全区**：`mallocgc` 会在关键段 `acquirem`/`releasem`，避免被抢占；assist 本身要求可抢占，在 `mp.locks > 0 || mp.preemptoff != ""` 时会跳过。

## Pacing: GOGC, GOMEMLIMIT, and CPU Limiter

### GOGC 与堆目标

默认 `GOGC=100`：下一次 GC 在"上次存活堆 × 2"附近触发。`gcControllerState.heapGoalInternal` 以 `gcPercentHeapGoal` 为起点，若有更小的 `memoryLimitHeapGoal` 则取内存限制目标；否则再做两项修正：至少保持 `sweepDistTrigger` 的清扫距离；保证目标比实际触发点至少高 `minRunway = 64 KiB`，避免 assist 距离过小。`debug.SetGCPercent` 运行时修改，负值关闭 GC（`GOGC=off`）。

### GOMEMLIMIT

`GOMEMLIMIT`（1.19）是**软上限**，口径来自 `runtime/mgcpacer.go` 与 `mgclimit.go`：

- 它限制的是"运行时尚未释放的映射内存"（`mappedReady`），不是单纯堆对象；换算成堆目标时从限制中减去非堆开销（`mappedReady - heapFree - heapAlloc`）与超限部分，再扣掉 3% 余量（最小 1 MiB）作为 pacing 误差与未归还内存的缓冲。
- `memoryLimitHeapGoal` 的计算可概括为：

```go
// 来自 runtime/mgcpacer.go 的注释公式
//    goal := memoryLimit - ((mappedReady - heapFree - heapAlloc) + max(mappedReady - memoryLimit, 0))
//    goal -= goal / 100 * memoryLimitHeapGoalHeadroomPercent
```

- `debug.SetMemoryLimit` 动态修改；设为 `math.MaxInt64` 等价关闭。内存限制不会自动读取容器 cgroup 限额，必须由应用显式设置；超限时 GC 会更激进，但 **Go 仍可能在非堆内存、cgo、页缓存或分配尖峰上 OOM**。
- 当非堆开销本身已超过限制时，`memoryLimitHeapGoal` 退回 `heapMarked`（最低目标），GC 会尽力连续触发，剩下的交给 GC CPU limiter 兜底。

### GC CPU Limiter

`gcCPULimiter`（`runtime/mgclimit.go`）是防"GC 死亡螺旋"的漏桶：桶装 GC 占用的 CPU 时间，业务运行时间把桶排空；容量决定窗口，长期平均把 GC CPU 限制在约 50%。它不会让 GC 完全停止，而是推迟 mark worker/assist 的启动，让业务至少能继续推进。排查高 GC CPU 时先确认是分配率过高还是存活集过大，不要只靠放宽限制。

### 背景标记的工作分配

`gcBackgroundUtilization = 0.25`：调度器把约 25% 的 P 时间留给后台标记（`findRunnableGCWorker` 按 `gcController` 分配的 worker credit 启动），其余 75% 通过 assist 补足。空闲 P 会优先做 GC 工作（`gcDrainIdle`），所以低负载时标记更快、业务延迟更小。

## Green Tea GC

Green Tea 是 1.25 引入实验、1.26 默认启用的标记扫描优化，核心是**延迟扫描以批量处理同一 span 的对象，提高缓存局部性**。`runtime/mgcmark_greenteagc.go` 顶部注释：

```go
// The core idea behind Green Tea is simple: achieve better locality during
// mark/scan by delaying scanning so that we can accumulate objects to scan
// within the same span, then scan the objects that have accumulated on the
// span all together.
//
// ... The basic idea here is to have two sets of mark bits. One set is the
// regular set of mark bits ("marks"), while the other essentially says that the
// objects have been scanned already ("scans"). When we see a pointer for the first
// time we set its mark and enqueue its span. We track these spans in work queues
// with a FIFO policy, unlike workbufs which have a LIFO policy. ...
// Later, when we dequeue the span, we find both the union and intersection of the
// mark and scan bitsets. The union is then written back into the scan bits, while
// the intersection is used to decide which objects need scanning, such that the GC
// is still precise.
```

实现上，小对象的标记位内联在 span 里（`spanInlineMarkBits`），包含 `marks`、`scans`、`class` 与 `spanScanOwnership`：

- **marks**：第一次发现指向对象的指针时置位，表示"对象已着色"；**scans**：已扫描对象的位图。队列按 span（而不是单个对象）FIFO 入队，出队时把 marks 与 scans 求交/求并，决定本轮要扫描哪些对象，再把并集写回 scans。这样同一 span 内多个对象一起扫，元数据访问摊销、预取机会更好。
- **所有权协议**：`spanScanOwnership` 用 `spanScanUnowned`/`spanScanOneMark`/`spanScanManyMark` 区分"只有一个新标记"与"多个新标记"：单个标记可走快速路径直接置位，多个标记才走 merge-and-diff；用 `atomic.Or32` 对齐到 4 字节做位操作，避免 8 位原子指令无返回值的问题。
- **启用条件**：构建标签 `goexperiment.greenteagc`，在 `internal/buildcfg/exp.go` 的默认基线中 `GreenTeaGC: true`；大对象（超过缓存行数量级）仍走通用扫描路径，Green Tea 主要优化最差局部性的小对象。
- **影响**：不改变 GC 的精确性与非移动语义，只改变扫描顺序与批处理；升级到 1.26/1.27 后 GC CPU 通常下降，但标记完成的节奏与缓存行为变化，容量规划应以实测为准。

## Sweeping and Finalizers

清扫在 `mgcsweep.go` 中按 span 进行，遵循 `mgc.go` 注释描述的规则：

- 清扫是**惰性 + 并发**的：分配新 span 时先清扫同 size class 的未清扫 span，直到腾出至少一个对象；大量 span 由后台 sweeper 慢慢清。这样既避免在 STW 里扫整个堆，又保证不会在还有可回收 span 时向 OS 要新内存。
- 正在使用或刚释放的对象访问前会确保对应 span 已清扫，避免与 mark bits 竞争；`mcache` 在每次 GC 开始时全部 flush 到 `mcentral`。
- **finalizer**：带 finalizer 的对象在标记时被标记为可达并加入待执行队列；finalizer goroutine 只在所有 span 清扫完后启动（`runfinq`），每个 finalizer 在独立 goroutine 里执行，panic 会导致程序崩溃。finalizer 执行顺序、执行次数（零或一次）都不保证，对象可能"复活"；新代码优先用 `runtime.AddCleanup`（1.24）替代 `SetFinalizer`，它把清理函数与对象身份分开，允许回调接收独立参数，降低复活与生命周期错误。

## Scavenger: Returning Memory to the OS

`mgcscavenge.go` 顶部注释把两条归还路径与目标写得很清楚：

- **后台 scavenger（异步）**：按 `scavengePercent = 1`（约 1% 的 mutator 时间预算）限速，目标是让估算的堆 RSS 回落到目标：
  - 未设内存限制时：目标为 `(retainExtraPercent+100)/100 * (heapGoal / lastHeapGoal) * lastHeapInUse`，即让 RSS 跟随堆目标并留 10% 缓冲，覆盖 span 内部碎片；
  - 设了内存限制时：同时看 `(100-reduceExtraPercent)/100 * memoryLimit`（默认目标为限制的 95%），`mappedReady` 必须降到限制以下，越接近限制越激进。
- **同步 scavenger（分配时）**：分配即将超过内存限制时立即归还；或者堆刚发生增长（说明现有碎片无法满足页分配）时，提前归还碎片以抵消 RSS 增长。
- **密度启发式**：后台与堆增长触发的归还只处理"至少一个完整 GC 周期内都不密集"的 chunk（`scavChunkHiOccFrac = 0.96875`，即 96.875% 以上占用视为密集），避免破坏大页与刚被压缩的堆；而内存限制/`debug.FreeOSMemory` 触发的强制归还不受此限制。
- **RSS 不降的常见原因**：堆已释放但归还滞后、`MADV_FREE` 惰性回收（Linux 内核在内存压力下才真正回收）、`sync.Pool` 缓存、cgo 内存、goroutine 栈未回收。用 `runtime/metrics` 的 `/memory/classes/*` 与 `runtime.MemStats` 的 `HeapReleased`/`HeapSys`/`Sys` 对比，而不是只看 `HeapAlloc`。

## Observability and Tuning

| 指标 / 信号 | 来源 | 解读 |
| :--- | :--- | :--- |
| GC 周期数、暂停时间 | `runtime/metrics` 的 `/gc/cycles/total:gc-cycles`、`/sched/pauses/total/gc:seconds`、`/sched/pauses/total/gc:seconds-histogram` | 看 P99/最大值而非平均值；STW 长通常与清扫积压、栈扫描或大对象扫描有关 |
| 堆存活与目标 | `/gc/heap/live:bytes`、`/gc/heap/goal:bytes`、`/gc/heap/objects:objects` | live 持续上涨且不回落 = 泄漏或缓存无上限；goal 由 GOGC 与 GOMEMLIMIT 共同决定 |
| GC CPU 占比 | `/cpu/classes/gc/total:cpu-seconds`、`/cpu/classes/total:cpu-seconds` | 接近 25% 以上说明分配率/存活集压力大；持续接近 50% 说明 limiter 在工作 |
| 内存分类 | `/memory/classes/heap/objects:bytes`、`/memory/classes/heap/unused:bytes`、`/memory/classes/os-stacks:bytes`、`/memory/classes/other:bytes` | 区分堆对象、空闲未归还、栈与运行时/OS 开销，定位 RSS 与堆差异 |
| 清扫/归还 | `/gc/heap/frees:bytes`、`/memory/classes/heap/released:bytes` | 判断 RSS 不降是清扫未完成还是 scavenger 未触发 |
| 分配热点 | `go test -bench -benchmem`、pprof `alloc_objects`/`alloc_space`、`inuse_space` | 先降分配率，再谈调 GOGC；优化拼接、复用 buffer、预分配切片/map 容量 |
| gctrace | `GODEBUG=gctrace=1` | 临时排障看每轮耗时、堆大小与目标；不要长期开启 |

调优顺序建议：先用 profile 找分配热点并消除泄漏/无界缓存；再设 `GOMEMLIMIT` 给容器兜底；最后在延迟与 CPU 之间微调 `GOGC`。不要用 `debug.FreeOSMemory` 周期性强行归还来掩盖泄漏，它会带来额外 GC 与页错误开销。

## Failure Modes

- **GC 死亡螺旋**：存活集接近内存限制、分配率高 → GC 频繁且每次标记工作量大 → CPU 被 GC 占满 → 业务几乎不推进。信号是 GC CPU 接近 50%、`GOMEMLIMIT` 触发、延迟飙升；缓解是降存活集/分配率、提高内存限制、避免在 GC 期间同步做大量分配。CPU limiter 只能兜底，不能解决存活集过大的根因。
- **Assist 拖慢尾延迟**：分配速率超过标记速率时，业务 goroutine 被拉去做 GC 工作，P99 抖动。用 alloc profile 降分配率，或提高 GOGC/内存限制给标记更多时间。
- **STW 偶发长暂停**：大量 goroutine 栈需要暂停扫描、超大对象/大量 finalizer、OS 调度延迟、STW 期间清扫未完成 span。检查 goroutine 数量、`gcMarkTermination` 前是否被强制提前触发，以及 `GODEBUG=gctrace=1` 的 pause 分布。
- **RSS 高但堆低**：归还滞后、`MADV_FREE`、cgo、栈与 `other` 类内存；用内存分类指标确认，而不是盲目调 GOGC。
- **finalizer 不执行**：程序退出前不保证运行；finalizer 阻塞会延迟后续清理；对象复活会让释放延后一轮以上。改用 `AddCleanup` 并保持清理函数无阻塞。
- **对象地址被假设固定却跨 GC**：Go 堆对象本来不移动，但 goroutine 栈会移动、切片底层数组可能被 append 换掉；不要把栈上变量地址或旧切片指针长期保存在 cgo/C 侧，规则见 [CGO](/docs/CS/Go/Toolchain/CGO.md)。

## Version Notes

| 版本 | GC 相关变化 |
| :--- | :--- |
| Go 1.19 | `GOMEMLIMIT`/`debug.SetMemoryLimit` 软内存上限；GC pacer 重写；内存模型修订 |
| Go 1.22 | GC 元数据靠近堆对象存放，size class 边界与对齐调整 |
| Go 1.23 | timer 堆重写间接影响 netpoll/GC 唤醒；`unique` 包减少重复对象 |
| Go 1.24 | `weak` 包、`runtime.AddCleanup`；Green Tea 仍在实验 |
| Go 1.25 | Green Tea GC 作为实验；容器感知 `GOMAXPROCS` 影响后台标记并行度 |
| Go 1.26 | Green Tea GC 默认启用；64 位堆基址随机化；`goroutineleak` profile 实验 |
| Go 1.27 | `goroutineleak` profile 转正；`<80B` 分配走 size-specialized malloc（见 [memory](/docs/CS/Go/Runtime/memory.md)）；`json/v2` 转正影响分配特征 |

## Links

- [Go 语言总览](/docs/CS/Go/Go.md)
- [memory](/docs/CS/Go/Runtime/memory.md)
- [GMM](/docs/CS/Go/Runtime/GMM.md)
- [sysmon](/docs/CS/Go/Runtime/sysmon.md)
- [Production](/docs/CS/Go/Engineering/Production.md)
- [pprof](/docs/CS/Go/Engineering/pprof.md)

## References

1. [Go 1.27.5 源码：runtime/mgc.go](https://github.com/golang/go/blob/go1.27.5/src/runtime/mgc.go)
2. [Go 1.27.5 源码：runtime/mgcmark_greenteagc.go](https://github.com/golang/go/blob/go1.27.5/src/runtime/mgcmark_greenteagc.go)
3. [Go 1.27.5 源码：runtime/mgcpacer.go](https://github.com/golang/go/blob/go1.27.5/src/runtime/mgcpacer.go)
4. [Go 1.27.5 源码：runtime/mgcscavenge.go](https://github.com/golang/go/blob/go1.27.5/src/runtime/mgcscavenge.go)
5. [A Guide to the Go Garbage Collector](https://go.dev/doc/gc-guide)
6. [Go 1.26 Release Notes](https://go.dev/doc/go1.26)