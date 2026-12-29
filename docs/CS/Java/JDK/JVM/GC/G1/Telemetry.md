## Introduction

[YoungCollector](/docs/CS/Java/JDK/JVM/GC/G1/YoungCollector.md) 讲一次暂停“做了什么”，[Policy](/docs/CS/Java/JDK/JVM/GC/G1/Policy.md) 讲 G1“下一步怎么决策”。两者之间还缺一层：**这些动作、耗时和堆占用，是如何变成外部能看到的数据的**。这就是 G1 的 Telemetry 层。

它和 [Diagnostics](/docs/CS/Java/JDK/JVM/GC/G1/Diagnostics.md) 的角度不同：Diagnostics 讲“用 `G1HeapVerifier`、`G1HeapTransition`、`jcmd`、JFR 去查什么”；本页讲“这些数字从哪来、口径是什么、什么时候会骗人”。G1 的 Telemetry 要同时供四类消费者使用：

- **日志 `gc+phases` / `gc+heap` / `gc+plab` / `gc+ihop`**：给人看的文本，按 `info / debug / trace` 分层展开；
- **JFR**：给飞行记录器看的结构化事件，有稳定事件名、字段类型和 `gcId` 关联；
- **MXBean / `jstat`**：给 JMX 客户端和运维脚本看的“逻辑年轻代 / 老年代 / Eden / Survivor”；
- **Region 级 JFR 事件**：单独描述每个 Region 的类型与历史变化。

难点在于：G1 的堆是一组**不连续的 Region**，没有真正的 Eden 区间、Old 区间；暂停执行时也是**多 worker 并行任务 + 串行阶段**混合。Telemetry 要做两件翻译：

1. 把并行 worker 的采样，翻译成人能读的 `min / avg / max / diff / sum` 和可比较的阶段树；
2. 把“Eden / Survivor / Old Region 的实时账本”，翻译成外部工具预期的“分代容量与使用量”。

<div style="text-align: center;">

![G1 Telemetry 数据来源与四类出口](./img/g1-telemetry-pipeline-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 Telemetry 数据来源与四类出口：左侧是暂停内的阶段采样、worker 采样、疏散与 IHOP 账本、Region 类型变换；中间是 G1GCPhaseTimes、JFR Tracer、G1MonitoringSupport 与 Region Tracer；右侧分别落到 gc+phases 日志、JFR 事件、MXBean / jstat 计数器和 Region 级 JFR 事件。</p>

## Object Anatomy: Producers and Surfaces

G1 的 Telemetry 没有一个“总控类”，而是四条独立链路：

| 生产者 | 主要成员 | 负责翻译什么 | 输出到哪 |
| :-- | :-- | :-- | :-- |
| `G1GCPhaseTimes` | `_gc_par_phases[]`（`WorkerDataArray<double>*`）、serial 计时字段、`_gc_pause_time_ms` | 串行阶段耗时、每 worker 阶段耗时、work item 计数 | `gc+phases` 日志 |
| `G1GCParPhaseTimesTracker` / `G1EvacPhaseTimesTracker` | `Ticks _start_time`、`EventGCPhaseParallel _event` | 一个阶段的 RAII 计时，并在析构时提交 JFR | `G1GCPhaseTimes` + JFR |
| `G1MonitoringSupport` / `G1MonitoringScope` | 3 个 `GCMemoryManager`、3 个 `MemoryPool`、perf counters、`recalculate_sizes()` | 非连续 Region → 逻辑 Generation / Space | MXBean、`jstat`、`MemoryService` |
| `G1NewTracer` / `G1OldTracer` / `G1HeapRegionTracer` / `G1HeapRegionEventSender` | JFR `Event*` 对象、`G1HeapRegionTraceType` | GC 事件、疏散统计、IHOP、MMU、Region 类型 | JFR |

几个容易误判的边界：

- **`gc+phases` 不是从 JFR 渲染出来的**：它由 `G1GCPhaseTimes` 直接写 LogStream；JFR 的 `GCPhaseParallel` 是 tracker 顺手提交的另一份数据，两者聚合口径和粒度都不同。
- **`G1MonitoringSupport` 不负责 JFR 的 `G1HeapSummary`**：后者由 `G1CollectedHeap::create_g1_heap_summary()` 直接根据 Region 状态构造。两者都在“翻译 G1 堆”，但不是同一条代码路径。
- **`G1OldTracer` 不是 G1 专属事件的入口**：它继承 `OldGCTracer`，只覆盖 Full GC 与旧代通用事件；G1 自己的疏散、IHOP、MMU 事件都在 `G1NewTracer` / `G1MMUTracer` 上。
- **`G1HeapRegionEventSender` 与 `G1HeapRegionTracer` 不是一条路**：前者按周期做**全 Region 快照**（`G1HeapRegionInformation`），后者在类型切换的瞬间发**变化事件**（`G1HeapRegionTypeChange`）。

## The Pause Account: What `_gc_pause_time_ms` Measures

在看阶段之前，先要弄清一次暂停的“总账”从哪里开始、到哪里结束。`G1YoungCollector::collect()` 开头按顺序建立四个作用域：

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录，节选）
G1YoungGCTraceTime tm(this, _gc_cause);

// JFR
G1YoungGCJFRTracerMark jtm(gc_timer_stw(), gc_tracer_stw(), _gc_cause);
// JStat/MXBeans
G1YoungGCMonitoringScope ms(monitoring_support(),
                            !collection_set()->candidates()->is_empty());
// Create the heap printer before internal pause timing to have
// heap information printed as last part of detailed GC log.
G1HeapPrinterMark hpm(_g1h);
```

紧接着才建立 `G1YoungGCPhaseTimeMark`，它调用 `phase_times()->record_gc_pause_start()`；函数结束前析构，调用 `record_gc_pause_end()`。因此 `_gc_pause_time_ms` 是这两个点之间的**墙钟时间**，不是所有 worker 的 CPU 时间之和：

```cpp
// src/hotspot/share/gc/g1/g1GCPhaseTimes.cpp（JDK 25 摘录，节选）
void G1GCPhaseTimes::record_gc_pause_start() {
  _gc_start_counter = os::elapsed_counter();
  reset();
}

void G1GCPhaseTimes::record_gc_pause_end() {
  _gc_pause_time_ms = TimeHelper::counter_to_millis(os::elapsed_counter() - _gc_start_counter);
  ...
}
```

`reset()` 会把所有 `_gc_par_phases[]` 置回 `uninitialized`，把 serial 字段清零；也就是说每一轮暂停都是“全新的一张表”，不会把上一轮的时间累进来。

### Boundary Inside and Outside Pauses

`G1GCPhaseTimes::print()` 会把顶层耗时拼成四段，再与 `_gc_pause_time_ms` 对账：

```text
accounted_ms = Pre Evacuate Collection Set
             + Evacuate Collection Set（含 Merge Heap Roots）
             + Optional 部分（Merge Optional + Evacuate Optional）
             + Post Evacuate Collection Set
Other = _gc_pause_time_ms - accounted_ms
```

源码最后有断言 `_gc_pause_time_ms >= accounted_ms`，并打印顶层 `Other`。这解释了为什么日志里 `Other` 通常很小：它专门接住四个大段之外、尚未归类的零散时间；如果 `Other` 很大，说明有阶段没有记账，或暂停前后有额外工作，而不是“worker 在偷懒”。

有两个明确的“不计入”：

- `Root Region Scan Waiting`、`Verify Before`、`Verify After` 虽然发生在 young GC 期间，但不在 `G1Policy` 的暂停计时区间内，也不计入 `_gc_pause_time_ms`；日志会在最前 / 最后用 `debug_time` 单独打印它们。
- `Prepare Concurrent Start` 里的 `ResetMarkingState` / `NoteStartOfMark` 是并发任务的**触发**开销；真正并发执行的时间不在暂停墙钟里。

### Per-Worker `GCWorkerTotal` and `Other`

`record_gc_pause_end()` 还会为每个启动过的 worker 算两行账：

```cpp
// src/hotspot/share/gc/g1/g1GCPhaseTimes.cpp（JDK 25 摘录，节选）
double total_worker_time = _gc_par_phases[GCWorkerEnd]->get(i) -
                           _gc_par_phases[GCWorkerStart]->get(i);
record_time_secs(GCWorkerTotal, i, total_worker_time);

double worker_known_time = worker_time(ExtRootScan, i) +
                           worker_time(ScanHR, i) +
                           worker_time(CodeRoots, i) +
                           worker_time(ObjCopy, i) +
                           worker_time(Termination, i);
record_time_secs(Other, i, total_worker_time - worker_known_time);
```

这里有三个细节：

1. **只统计真正启动过的 worker**：`GCWorkerStart` 为 `uninitialized` 的槽不会写 `GCWorkerTotal`；断言会检查这些槽上的其他阶段也保持未初始化。
2. **`Workers: N` 是贡献者数量**：空槽不参与 `min / avg / max / sum`，不是 `_max_gc_threads`。
3. **per-worker `Other` 与顶层 `Other` 不是同一个口径**：per-worker 公式只减掉 `ExtRootScan / ScanHR / CodeRoots / ObjCopy / Termination`，没有减 `Opt*` 阶段；所以一个参与 optional evacuation 的 worker，其 `OptScanHR / OptObjCopy / OptCodeRoots / OptTermination` 会计入该 worker 的 `Other`。顶层 `Other` 则已经把 optional 大段加进 `accounted_ms`。看到 `Other` 数组很大而顶层 `Other` 很小，先考虑 optional 阶段，而不是调整参数。

## Phase Tree: From Instrumentation to Log Tree

`G1GCPhaseTimes` 的核心结构是一个按枚举索引的指针数组：

```cpp
// src/hotspot/share/gc/g1/g1GCPhaseTimes.hpp（JDK 25 摘录，节选）
WorkerDataArray<double>* _gc_par_phases[GCParPhasesSentinel];
```

每个枚举值对应一个 `WorkerDataArray<double>`，构造时带上短名、日志显示标题与 `max_gc_threads`；有些阶段还通过 `create_thread_work_items(...)` 挂上最多 `MaxThreadWorkItems` 个计数数组。API 语义要分清：

- `record_time_secs()`：**覆盖写**该 worker 的该阶段；
- `add_time_secs()`：在该值上累加；
- `record_or_add_time_secs()`：看数组是否已有值，再决定写或加；tracker 的 `allow_multiple_record` 就对应它。

打印时按日志级别分层，而不是一次把所有细节倒出来：

| 级别 / tag | 打什么 | 适合回答 |
| :-- | :-- | :-- |
| `gc+phases=info` | 串行大段与总分：Pre Evacuate、Merge Heap Roots、Evacuate Collection Set、Optional、Post Evacuate、Other | 这次暂停主要花在哪一段 |
| `gc+phases=debug` | 大段内的 serial 子项 + 各 `WorkerDataArray` 的 `min / avg / max / diff / sum` 摘要 + work item 摘要 | 哪一段、哪个 worker、哪类工作量异常 |
| `gc+phases=trace` | 更细的阶段、`GCWorkerStart / GCWorkerEnd`、root 子阶段、serial free / rebuild 等 | 把并行段的边界拆开看 |
| `gc+phases+task=trace` | `WorkerDataArray::print_details_on()` 的逐 worker 明细 | 对照单个 worker 是否拖尾 |

图 2 把“阶段树”和“单个阶段的 worker 聚合”放在一张图里：左边是日志中真实的嵌套顺序，右边是一个 `WorkerDataArray<double>` 如何从 per-worker 槽变成一行摘要。

<div style="text-align: center;">

![G1 阶段树与 WorkerDataArray 汇总](./img/g1-phase-times-aggregation-sketch.svg)

</div>

<p style="text-align: center;">图 2. G1 阶段树与 WorkerDataArray 汇总：左侧为 `gc+phases` 的顶层串行段及其 debug / trace 子阶段；右侧为 worker 槽上的未初始化值、有效采样如何变成 min / avg / max / diff / sum / Workers，以及 work item 数组并排打印。</p>

### Top-Level Phase Tree (JDK 25)

下表按 `G1GCPhaseTimes::print()` 的调用顺序列出主要节点。`enum` 名用于源码检索，日志里优先看显示标题；例如 `ScanHR` 的标题是 `Scan Heap Roots (ms):`，`ObjCopy` 的标题是 `Object Copy (ms):`。

| 顶层段 | 子项 / `WorkerDataArray` | 最小可见级别 | 读法 |
| :-- | :-- | :-- | :-- |
| `Pre Evacuate Collection Set` | `Prepare Concurrent Start`（`ResetMarkingState`、`NoteStartOfMark`）、`Pre Evacuate Prepare`、`Choose Collection Set`、`Region Register`、`Prepare Heap Roots` | info 总计 / debug 明细 / trace 更细 | 不搬对象的前置准备：TLAB 退役、选 CSet、注册 Region、准备根扫描；突然升高先看线程数、CSet 数和 Heap Root 准备 |
| `Merge Heap Roots` | `Prepare Merge Heap Roots`、`MergeER`（Eager Reclaim）、`MergeRS`（Remembered Sets + 合并 work items）、`Distribute Log Buffers`、`MergeLB`（Log Buffers） | info 总计 / debug 明细 | 暂停内合并 RSet、处理日志缓冲与 eager reclaim 候选；大头通常是 `MergeRS`，结合 work item 判断卡数、容器类型还是合并策略问题 |
| `Evacuate Collection Set` | `GCWorkerStart`（trace）、`ExtRootScan`（debug，下含 `ThreadRoots`、`CLDGRoots`、`CMRefRoots`、各强 `OopStorage` 根、`MergeER`，均 trace）、`ScanHR`、`CodeRoots`、`ObjCopy`、`Termination`、`Other`、`GCWorkerTotal`（以上 debug）、`GCWorkerEnd`（trace） | info 总计 / debug 并行摘要 / trace root 细分与 worker 边界 | 真正并行的转移：根扫描 → 扫描堆根 → 复制对象 → 终止协议；看 `avg / max / diff` 判断并行均衡，看 `sum` 判断总工作量 |
| `Merge Optional Heap Roots` | `Prepare Optional Merge Heap Roots`、`OptMergeRS` | 仅当 optional 总耗时 > 0 才打印；debug 子项 | Mixed 的 optional CSet 候选：先试合并 RSet，量小才进入可选转移 |
| `Evacuate Optional Collection Set` | `OptScanHR`、`OptObjCopy`、`OptCodeRoots`、`OptTermination` | 同上有值才打印；debug 子项 | optional 部分被真正选中转移后的并行时间；与 initial 段分开看，避免把“尝试”与“成功”混在一起 |
| `Post Evacuate Collection Set` | `NMethod List Cleanup`、`Reference Processing`（引用 / weak 子项）、`Post Evacuate Cleanup 1`、`Post Evacuate Cleanup 2` | info 总计 / debug 子项 / trace 更细 | 转移后的收尾：引用处理、Cleanup 1（PSS / 清卡 / 重算使用量 / 失败恢复）、Cleanup 2（失败 Region、派生指针、Humongous 立即回收、Redirty Cards、释放 CSet、重建 free list、Prepare For Mutator、扩容） |
| `Other` | 顶层只打印一个标量 | info | `_gc_pause_time_ms` 未归入前四段的时间；过大先查暂停前后边界与未记账路径 |
| `Verify Before` / `Verify After` | 顶层标量 | 非零时 debug | 验证耗时，**不计入** `_gc_pause_time_ms` |

`Post Evacuate Collection Set` 的展开值得单独记：

- **Cleanup 1**：`MergePSS`（合并 `G1ParScanThreadState` 的 PLAB 统计）、`ClearCardTable`、`RecalculateUsed`；若发生 evacuation failure，再出现 `RestoreEvacuationFailedRegions` 与 `RemoveSelfForwards`。
- **Cleanup 2**：失败时先 `RecalculateUsed`、`ProcessEvacuationFailedRegions`；随后 `UpdateDerivedPointers`（仅 `COMPILER2_OR_JVMCI`）、`EagerlyReclaimHumongousObjects`、`ResetPartialArrayStateManager`（trace）、条件性的 `SampleCollectionSetCandidates`、`RedirtyCards`、条件性的 `ResizeThreadLABs`、`FreeCollectionSet`、`YoungFreeCSet` / `NonYoungFreeCSet`（trace）、`Serial Free Collection Set`（trace）、`RebuildFreeList` 与串行版本、`Prepare For Mutator`、`Expand Heap After Collection`。

这棵树对应的是 [YoungCollector](/docs/CS/Java/JDK/JVM/GC/G1/YoungCollector.md) 中的任务批次：`Pre batch` 落到 `Pre Evacuate`，`PrepareEvacuationTask` 落到 `Region Register`，`G1MergeHeapRootsTask` 落到 `Merge Heap Roots`，`Evacuate` 落到并行段，`post_evacuate_cleanup_1 / 2` 落到两个 Cleanup 段。但两者不是一一同名的：日志节点按**可比较的耗时**组织，任务批次按**可并行的调度**组织。

### Why the Top Level Is Serial Time While Children Are Parallel

顶层 `Pre Evacuate / Merge Heap Roots / Evacuate / Post Evacuate` 多数来自 serial 计时字段，是墙钟意义下的一段；而 `Evacuate` 内的 `WorkerDataArray` 是每个 worker 各自记账，`sum` 可以远大于墙钟时间。例如 8 个 worker 各运行 10ms，`Evacuate Collection Set` 可能只有约 12ms，而 `ScanHR` 这一行的 `Sum` 可达 80ms。这不是日志矛盾，而是两种视角：

- **墙钟视角**回答“用户停顿多久”；
- **worker 视角**回答“总工作量多少、是否均衡”。

所以调优时不要用 `Workers: 8` 的 `Sum` 去和顶层 `Evacuate` 的毫秒直接做加减。应该用 `avg` 与 `max / diff` 看尾部，用 `sum` 看工作量。

## WorkerDataArray: How a Summary Line Is Built

`WorkerDataArray<T>::print_summary_on(out, print_sum)` 是 `gc+phases` 摘要行的来源，它的流程很朴素：

```cpp
// src/hotspot/share/gc/shared/workerDataArray.inline.hpp（JDK 25 摘录，节选）
void WorkerDataArray<T>::print_summary_on(outputStream* out, bool print_sum) const {
  out->print("%-30s", title());
  ...
  T min = get(start);
  T max = min;
  T sum = 0;
  uint contributing_threads = 0;
  for (uint i = start; i < _length; ++i) {
    T value = get(i);
    if (value != uninitialized()) {
      max = MAX2(max, value);
      min = MIN2(min, value);
      sum += value;
      contributing_threads++;
    }
  }
  T diff = max - min;
  double avg = (double) sum / (double) contributing_threads;
  WDAPrinter::summary(out, min, avg, max, diff, sum, print_sum);
  out->print_cr(", Workers: %d", contributing_threads);
}
```

读一行摘要时按这个顺序拆：

1. **前置跳过未初始化槽**：第一个有效值初始化 `min / max`；全空直接打印 `skipped`。
2. **`min / max` 只来自有效 worker**：没有参与该阶段的 worker 不会以 0 拉低最小值或平均值。
3. **`avg = sum / contributing_threads`**：是“参与者的平均”，不是“全部配置 worker 的平均”。
4. **`diff = max - min`**：并行均衡的直接信号；结合 `avg` 看，如果 `avg` 不大而 `max` 接近墙钟，说明被单个 worker 拖住。
5. **`sum` 由 `print_sum` 控制**：`debug_phase` 传 `true`，`trace_phase` 传 `false`，所以有的行在 debug 下带 `Sum`，在 trace 下反而不带；看日志级别时要留意。
6. **`Workers: N` 是贡献者数**：若 N 远小于 GC 线程数，先查任务是否切得太碎，或阶段只由少量 worker 承担。

阶段后紧跟的 `Work Items` 摘要来自同一套逻辑：每个 work item 是独立的 `WorkerDataArray<size_t>`，用来记录次数、字节数、卡数等**工作量计数**，不是时间。JDK 25 中常用的 work item 组如下：

| 所属阶段 | work item 组 | 主要字段 |
| :-- | :-- | :-- |
| `MergeRS` / `OptMergeRS` | `GCMergeRSWorkItems` | `Merged Inline / ArrayOfCards / Howl / Full`、`Howl Inline / ArrayOfCards / BitMap / Full`、`Merged Cards` 等，用于观察合并过程中消费了哪些容器、多少张卡 |
| `ScanHR` / `OptScanHR` | `GCScanHRWorkItems` | 扫描卡数、扫描块数、claimed chunks、发现的根数、扫描 optional 引用数、使用内存字节 |
| `MergeLB` | `GCMergeLBWorkItems` | `Dirty Cards`、`Skipped Cards` |
| `CodeRoots` / `OptCodeRoots` | `GCCodeRootsWorkItems` | 扫描的 nmethod 数 |
| `MergePSS` | `GCMergePSSWorkItems` | 复制字节、LAB 大小、LAB 浪费、undo 浪费、失败额外开销 |
| `RestoreEvacuationFailedRegions` | `RestoreEvacFailureRegionsWorkItems` | 失败 Region 数、pinned 数、分配失败数 |
| `RemoveSelfForwards` | `RemoveSelfForwardsWorkItems` | chunk 数、空 chunk 数、对象数、对象字节 |
| `EagerlyReclaimHumongousObjects` | `GCEagerlyReclaimHumongousObjectsItems` | 总候选数、候选数、实际回收数 |

一句话：**时间行回答“花了多久”，work item 回答“干了多少活”**。如果 `ScanHR` 时间高、`Scanned Cards` 少，可能不是卡多而是单卡扫描慢；如果 `Merged Cards` 多、`MergeRS` 高，更像 RSet 合并本身的成本。

## Trackers: RAII Timing and the Trim-Time Transfer

日志之外的另一个采样入口是阶段 tracker。`G1GCParPhaseTimesTracker` 是 `CHeapObj`（不是栈对象），构造 / 析构各做一件事：

```cpp
// src/hotspot/share/gc/g1/g1GCPhaseTimes.cpp（JDK 25 摘录，节选）
G1GCParPhaseTimesTracker::~G1GCParPhaseTimesTracker() {
  if (_phase_times != nullptr) {
    if (_allow_multiple_record) {
      _phase_times->record_or_add_time_secs(_phase, _worker_id, (Ticks::now() - _start_time).seconds());
    } else {
      _phase_times->record_time_secs(_phase, _worker_id, (Ticks::now() - _start_time).seconds());
    }
    _event.commit(GCId::current(), _worker_id, G1GCPhaseTimes::phase_name(_phase));
  }
}
```

- **`_phase_times == nullptr` 时完全静默**：不计时、不提交 JFR `GCPhaseParallel`，供没有 GC 上下文的初始化 / 测试路径复用。
- **`allow_multiple_record` 决定覆盖还是累加**：默认 `false` 表示每 worker 每暂停只记一次；设成 `true` 后同一 worker 可以多次进入同一阶段，耗时累加。
- **析构时提交 JFR**：`_event` 是 `EventGCPhaseParallel`，事件名取 `phase_name(_phase)`（即 `short_name()`），时间区间是 `Ticks::now() - _start_time`，自动带 `gcId` 与 `gcWorkerId`。

### Trim Time Transfer in the Evacuation Phase

疏散扫描中有一个特殊情况：worker 在扫描 RSet / code root 时，可能调用 `pss->trim_queue()` 顺手把已经入队的对象复制掉。如果这段复制时间留在 `ScanHR` 或 `CodeRoots` 里，会得出“根扫描很贵、对象复制很便宜”的假象。G1 用三层 tracker 专门修这个口径：

```cpp
// src/hotspot/share/gc/g1/g1GCPhaseTimes.cpp（JDK 25 摘录，节选）
void G1EvacPhaseWithTrimTimeTracker::stop() {
  _total_time += (Ticks::now() - _start) - _pss->trim_ticks();
  _trim_time += _pss->trim_ticks();
  _pss->reset_trim_ticks();
  _stopped = true;
}

G1EvacPhaseTimesTracker::~G1EvacPhaseTimesTracker() {
  if (_phase_times != nullptr) {
    _trim_tracker.stop();
    // Exclude trim time by increasing the start time.
    _start_time += _trim_time;
    _phase_times->record_or_add_time_secs(G1GCPhaseTimes::ObjCopy, _worker_id, _trim_time.seconds());
  }
}
```

这一串动作的净效果是：

1. 扫描阶段的 `_start_time` 被往后推了 `_trim_time`，所以析构时记入 `ScanHR` / `CodeRoots` 的时间**扣除了 trim**；
2. `pss->trim_ticks()` 在 `stop()` 后被清零，避免下一次阶段重复扣减；
3. 扣下来的时间被 `record_or_add_time_secs(ObjCopy, ...)` 加回 `ObjCopy`（或 `OptObjCopy`），复制账本仍然是完整的；
4. 基类析构随后提交的 `EventGCPhaseParallel` 名称仍是扫描阶段，但事件区间同样排除了 trim；随后 `G1ParEvacuateFollowersClosure::do_void()` 又在每次 `trim_queue()` / `steal_and_trim_queue()` 后手动提交 `ObjCopy` / `OptObjCopy` 的 `EventGCPhaseParallel`。因此 JFR 里看 `ObjCopy` 可能有多段事件，而日志里是累加值。

这也是“日志时间”和“JFR 事件区间”不能简单求和的典型例子：日志把重复片段累加到 phase 槽，JFR 则把每次进入阶段记成独立事件。

## JFR: Event Families and Trigger Points

JFR 是 G1 对外最完整的结构化接口。理解它要先分清两类事件：

- **单事件**：一次 GC 一次提交，字段描述结果（复制了多少字节、IHOP 阈值、MMU 账本）；
- **区间事件**：带 `startTime` / `duration`，每个 worker 或每次尝试单独记录（`GCPhaseParallel`、`GCPhasePause*`）。

常用 G1 相关事件如下（默认开关来自 JDK 25 `default.jfc`）：

| 事件名 | 来源 | 何时发 / 关键字段 | `default.jfc` |
| :-- | :-- | :-- | :-- |
| `jdk.GCPhaseParallel` | tracker 析构；`offer_termination()`、`do_void()` 等手动提交 | 每 worker 的阶段区间：`gcId`、`gcWorkerId`、`name`（`startTime=true`） | `gc-enabled-normal=true`，threshold 0ms |
| `jdk.GCPhasePause` / `Level1..4` | `GCTracer::send_phase_events()` 遍历 `GCTimer` 的 `TimePartitions`，按 `GCPhase::level()` 选事件 | 暂停内 `GCPhase` 树：`gcId`、`name` | `Level0/1/2` 默认 true，`Level3/4` 默认 false（`gc-enabled-high`） |
| `jdk.GCPhaseConcurrent` / `Level1..2` | 并发周期的 `ConcurrentGCTimer` | 并发标记 / rebuild / cleanup 等阶段，`gcId`、`name` | `gc-enabled-high=true` |
| `jdk.G1GarbageCollection` | `G1NewTracer::send_g1_young_gc_event()` | young pause 结束时：`gcId`、`type`（young pause 子类型），`starttime / endtime` | `gc-enabled-normal=true`，threshold 0ms |
| `jdk.EvacuationInformation` | `G1NewTracer::report_evacuation_info()` | young 暂停尾声：`cSetRegions`、`cSetUsedBefore/After`、`allocationRegions`、`bytesCopied`、`regionsFreed` 等 | `gc-enabled-normal=true` |
| `jdk.EvacuationFailed` | `G1NewTracer::report_evacuation_failed()` | 目标复制失败时：`evacuationFailed` 内 `objectCount / firstSize / smallestSize / totalSize` | `gc-enabled-normal=true` |
| `jdk.G1EvacuationYoungStatistics` / `OldStatistics` | `record_obj_copy_mem_stats()` → `report_evacuation_statistics()` | 每次疏散后：`allocated / wasted / used / undoWaste / regionEndWaste / regionsRefilled / directAllocated / failureUsed / failureWaste` | 默认 true |
| `jdk.G1MMU` | `G1MMUTracer::report_mmu()` | MMU 记账：`timeSlice`、`gcTime`、`pauseTarget`，单位毫秒 | 默认 true |
| `jdk.G1BasicIHOP` | `G1IHOPControl::send_trace_event()` | 每次更新 IHOP 后：`threshold`、`targetOccupancy`、`currentOccupancy`、分配速率、上次标记耗时 | 默认 true |
| `jdk.G1AdaptiveIHOP` | `G1AdaptiveIHOPControl::send_trace_event()` | 自适应 IHOP：`ihopTargetOccupancy`、`additionalBufferSize`、`predictedAllocationRate`、`predictedMarkingDuration`、`predictionActive` | 默认 true |
| `jdk.G1HeapRegionTypeChange` | `G1HeapRegion::report_region_type_change()` → `G1HeapRegionTracer` | Region 类型切换瞬间：`index`、`from`、`to`、`start`、`used` | 默认 false（`gc-enabled-high=false`） |
| `jdk.G1HeapRegionInformation` | `G1HeapRegionEventSender::send_events()` | 周期性全量快照：`index`、`type`、`start`、`used`，period `everyChunk` | 默认 false |

### JFR Timeline of Young GC

`G1YoungCollector::collect()` 中 `G1YoungGCJFRTracerMark` 的基类 `G1JFRTracerMark` 负责“开一圈”：

- 构造：`timer->register_gc_start()`、`tracer->report_gc_start(...)`、打印/记录 `trace_heap_before_gc()`；
- 析构：`trace_heap_after_gc()`、`timer->register_gc_end()`、`tracer->report_gc_end(...)`，其中基类 `GCTracer::report_gc_end_impl()` 会 `send_phase_events(time_partitions)` 并发送通用 `GarbageCollection` 事件；`G1NewTracer::report_gc_end_impl()` 额外发送 `G1GarbageCollection`。

派生类 `G1YoungGCJFRTracerMark` 的析构还会先调用 `report_evacuation_info()` 与 `report_tenuring_threshold()`。结合前面的调用点，一次混合 / young 暂停里与 G1 有关的 JFR 顺序大致是：

1. 暂停开始：`G1JFRTracerMark` 建立 GC 标识与开始时间，`trace_heap_before_gc()`；
2. 暂停中：tracker 不断提交 `GCPhaseParallel`；
3. 疏散后：`record_obj_copy_mem_stats()` 提交 `G1EvacuationYoungStatistics` / `G1EvacuationOldStatistics`；若失败，`report_evacuation_failed()` 提交 `EvacuationFailed`；
4. 暂停收尾：`G1YoungGCNotifyPauseMark` 里 policy 更新 IHOP / MMU，可能提交 `G1BasicIHOP` / `G1AdaptiveIHOP` / `G1MMU`；
5. `G1YoungGCJFRTracerMark` 析构：提交 `EvacuationInformation`、tenuring threshold；
6. 基类析构：提交 `GCPhasePause`（至少顶层 `GC Pause`）与通用 GC 事件；`G1NewTracer` 再补 `G1GarbageCollection`。

这里有一个常被误解的点：**G1 young / mixed 暂停的日志子阶段不会自动变成 JFR `GCPhasePause` 的 Level1..4 事件**。因为 `G1YoungGCTraceTime` 构造时传的 timer 是 `nullptr`（只用于 `gc` Info 日志），真正的子阶段记录在 `G1GCPhaseTimes` 的 serial 字段与 `WorkerDataArray` 里，另外通过 `GCPhaseParallel` 暴露给 JFR。相反，Full GC 的 `GCTraceTime(Info, gc, phases)` 会传入 `scope()->timer()`，所以它的 `Phase 1..5` 会进入 `GCTimer`，从而在 JFR 中按层级发出 `GCPhasePause*` 事件；并发阶段由 `ConcurrentGCTimer` 发出 `GCPhaseConcurrent*`，而 Remark / Cleanup 这两个用同一 `gc_timer_cm` 注册的 STW 阶段则要另算，见下一节。想在 JFR 里看 young 暂停的 `MergeRS / ScanHR / ObjCopy` 分阶段耗时，应该看 `GCPhaseParallel`（按 worker 聚合）或直接看 `gc+phases` 日志，而不是期待 `GCPhasePauseLevel2` 出现这些名字。

### Trigger Points for IHOP, MMU, and Evacuation Stats

- **IHOP 事件在 `G1Policy::record_young_collection_end()` 中触发**：只有当 `gc_cause != GCCause::_g1_periodic_collection` 时才执行 `update_ihop_prediction()`，随后 `_ihop_control->send_trace_event(...)`。周期性 GC 不会更新 IHOP 也不会发这组事件，因为该场景下的分配速率与标记时长不具代表性。`G1BasicIHOP` 是基类事件，`G1AdaptiveIHOP` 额外带预测字段，自适应开关关闭时通常只看得到 `Basic`。
- **MMU 事件在 `G1MMUTracker` 里触发**：每次 `record_pause()` 都会用滑动窗口计算 `slice_time` 与 `max_gc_time`，再调用 `G1MMUTracer::report_mmu()`。字段单位是毫秒：`timeSlice`、`gcTime`、`pauseTarget`。它不是“暂停耗时事件”，而是“窗口预算事件”。
- **疏散统计的字段来自 `G1EvacStats`**：`_survivor_evac_stats` 与 `_old_evac_stats` 在 `G1CollectedHeap` 中维护；`create_g1_evac_summary()` 把 `allocated / wasted / undo_wasted / unused / used / region_end_waste / regions_filled / num_plab_filled / direct_allocated / num_direct_allocated / failure_used / failure_waste` 打包成 `G1EvacSummary`，经 `G1NewTracer::report_evacuation_statistics()` 发出。`record_obj_copy_mem_stats()` 还顺手把 old 侧的 `allocated + direct_allocated` 折算后交给 `G1OldGenAllocationTracker`，这就是“毛分配字节”与“净增长”账本的来源之一（见 [Policy](/docs/CS/Java/JDK/JVM/GC/G1/Policy.md)）。
- **`G1EvacStats::adjust_desired_plab_size()` 的日志**：`gc+plab=debug` 会打印 PLAB allocation、other allocation 和 sizing 两行；它和 JFR 的 `G1EvacuationYoungStatistics` / `OldStatistics` 共享同一份计数器，但日志多出 `unused`、`num_plab_filled`、`num_direct_allocated` 以及滤波后的 `calculated / actual` 大小，适合调 PLAB 尺寸时看。

## Beyond Young Pauses: Full GC, Remark and Cleanup

前面的 `G1GCPhaseTimes`、`WorkerDataArray` 和 `G1MonitoringSupport` 主要围绕 Young / Mixed 暂停展开。G1 还有三类同样会产生日志、JFR 和 MMU 账本的执行形态，它们使用的计时器不同，混着看最容易把“阶段名字出现在哪里”理解错。

| 执行形态 | 计时器 / 生产者 | 日志出口 | JFR 出口 |
| :-- | :-- | :-- | :-- |
| Young / Mixed 暂停 | `G1GCPhaseTimes` + `G1YoungGCPhaseTimeMark` | `gc` Info（暂停总行）、`gc+phases=debug`（阶段树与 worker 摘要） | `GCPhaseParallel`、`G1GarbageCollection`、`EvacuationInformation` 等 |
| 并发阶段（Root Scan / Mark From Roots / Preclean / Rebuild / Cleanup Next Mark） | `G1ConcPhaseTimer` → `ConcurrentGCTimer::register_gc_concurrent_start/end` | `gc+marking=info` | `GCPhaseConcurrent` / `GCPhaseConcurrentLevel1..2` |
| Remark / Cleanup 暂停 | `VM_G1PauseConcurrent::doit()` 的 `GCTraceTimePauseTimer` + `gc_timer_cm`；内部子阶段用 `GCTraceTime(..., _gc_timer_cm)` | `gc` Info（`Pause Remark` / `Pause Cleanup`）、`gc+phases=debug`（内部子阶段） | `GCPhasePause` / `GCPhasePauseLevel*`（注册为 pause 类型） |
| Full GC | `G1FullGCScope` 的 `STWGCTimer` + `G1FullGCTracer` | `gc` Info / `gc+phases=info`（`Phase 1..5`）、`gc+phases=debug`（Phase 2 子阶段、引用处理等） | `GCPhasePause*`、`GarbageCollection`、Full GC 专属统计 |

### Remark and Cleanup: Pauses on the Concurrent Timer

`VM_G1PauseRemark` / `VM_G1PauseCleanup` 都继承 `VM_G1PauseConcurrent`，`doit()` 为它们建立顶层日志与 timer：

```cpp
// src/hotspot/share/gc/g1/g1VMOperations.cpp（JDK 25 摘录）
void VM_G1PauseConcurrent::doit() {
  GCIdMark gc_id_mark(_gc_id);
  G1CollectedHeap* g1h = G1CollectedHeap::heap();
  GCTraceCPUTime tcpu(g1h->concurrent_mark()->gc_tracer_cm());

  // GCTraceTime(...) only supports sub-phases, so a more verbose version
  // is needed when we report the top-level pause phase.
  GCTraceTimeLogger(Info, gc) logger(_message, GCCause::_no_gc, true);
  GCTraceTimePauseTimer timer(_message, g1h->concurrent_mark()->gc_timer_cm());
  GCTraceTimeDriver t(&logger, &timer);

  G1ConcGCMonitoringScope monitoring_scope(g1h->monitoring_support());
  SvcGCMarker sgcm(SvcGCMarker::CONCURRENT);
  IsSTWGCActiveMark x;

  work();
}
```

这里有两个反直觉之处：

- **顶层用 `GCTraceTimePauseTimer` 注册，但 timer 是 `gc_timer_cm()`**：`GCTraceTimePauseTimer::at_start()` 调用 `register_gc_pause_start()`，所以 Remark / Cleanup 的顶层阶段按 pause 类型进入 `TimePartitions`，而不是 concurrent 类型；`GCTraceTimeLogger(Info, gc)` 则让 `gc` Info 日志打印 `Pause Remark` / `Pause Cleanup`。
- **内部子阶段也挂在同一个 `gc_timer_cm` 上**：`G1ConcurrentMark::remark()` 里的 `Finalize Marking`、`Reference Processing`、`Weak Processing`、`Select For Rebuild and Reclaim Empty Regions`，以及 `cleanup()` 的 `Update Remembered Set Tracking After Rebuild` / `Finalize Concurrent Mark Cleanup`，都用 `GCTraceTime(Debug, gc, phases)` 并传入 `_gc_timer_cm`。因此 `gc+phases=debug` 能在 `Pause Remark` 下面看到这些子阶段，JFR 也能看到对应的 Pause 子阶段事件——**它们不是 `GCPhaseConcurrent`**，只是因为父阶段是 Pause。
- **它们不走 `G1GCPhaseTimes`**：Remark / Cleanup 的耗时由 `G1Policy` 记录（`record_concurrent_mark_remark_start/end`、`record_concurrent_mark_cleanup_end` 里的 `report_pause`），供 MMU 与 ergonomics 使用；`gc+phases` 的顶层段、worker `WorkerDataArray` 摘要只服务 Young / Mixed 暂停。所以查 `Pause Remark` 的顶层耗时要看 `gc` Info 或 JFR `GCPhasePause`，查 `Finalize Marking` 占比看 `gc+phases=debug`；不要指望在 `gc+phases` 里找到一个叫 `Pause Remark` 的顶层段。

### Concurrent Phases: `G1ConcPhaseTimer`

并发标记线程的顶层阶段由 `G1ConcPhaseTimer` 包裹：

```cpp
// src/hotspot/share/gc/g1/g1ConcurrentMarkThread.cpp（JDK 25 摘录）
class G1ConcPhaseTimer : public GCTraceConcTimeImpl<LogLevel::Info, LOG_TAGS(gc, marking)> {
  G1ConcurrentMark* _cm;

 public:
  G1ConcPhaseTimer(G1ConcurrentMark* cm, const char* title) :
    GCTraceConcTimeImpl<LogLevel::Info, LogTag::_gc, LogTag::_marking>(title),
    _cm(cm)
  {
    _cm->gc_timer_cm()->register_gc_concurrent_start(title);
  }

  ~G1ConcPhaseTimer() {
    _cm->gc_timer_cm()->register_gc_concurrent_end();
  }
};
```

`phase_scan_root_regions()`、`subphase_mark_from_roots()`、`subphase_preclean()`、`phase_rebuild_and_scrub()`、`phase_clear_bitmap_for_next_mark()` 各建一个 `G1ConcPhaseTimer`，日志在 `gc+marking=info` 打出 `Concurrent Scan Root Regions`、`Concurrent Mark From Roots`、`Concurrent Preclean`、`Concurrent Rebuild Remembered Sets and Scrub Regions`、`Concurrent Cleanup for Next Mark`；`register_gc_concurrent_start()` 把顶层阶段标成 `GCPhase::ConcurrentPhaseType`，JFR 对应 `GCPhaseConcurrent*`。而 `phase_mark_loop()` 自己用 `log_info(gc, marking)("Concurrent Mark ...")` 打印整轮耗时，不注册成额外 phase。

一个跨阶段的对应关系要记清：`G1ConcurrentMark::remark()` 内部阶段虽然发生在 Remark 暂停中，却由 `gc_timer_cm` 注册成 Pause 子阶段；`G1ConcPhaseTimer` 注册的并发阶段则属于 `GCPhaseConcurrent`。同一个 `ConcurrentGCTimer` 对象同时承载这两类 phase，判断依据是**注册入口**（`register_gc_pause_start` vs `register_gc_concurrent_start`），不是 timer 对象类型。

### Full GC: `G1FullGCScope` and `G1FullGCTracer`

Full GC 不使用 `G1GCPhaseTimes`，而是由 `G1FullGCScope` 自带一套 `STWGCTimer` 与 `G1FullGCTracer`：

```cpp
// src/hotspot/share/gc/g1/g1Trace.hpp（JDK 25 摘录）
class G1FullGCTracer : public OldGCTracer {
public:
  G1FullGCTracer() : OldGCTracer(G1Full) {}
};
```

`G1FullGCScope` 构造时创建 `_timer`（`STWGCTimer`）、`_tracer_mark(&_timer, _tracer)`、`_monitoring_scope` 与 `_heap_printer`；`G1FullCollector` 里的阶段计时统一写成 `GCTraceTime(Info, gc, phases) info("Phase 1: Mark live objects", scope()->timer())` 这类形式：

- 因为传入的是非空 `scope()->timer()`，`Phase 1..5` 会注册进 `GCTimer`，既出现在 `gc+phases=info` 日志，也作为 `GCPhasePause*` / `GCPhasePauseLevel*` 进入 JFR；
- 各 Phase 内部的子阶段（如 `Phase 1: Reference Processing`、`Phase 1: Flush Mark Stats Cache`、`Phase 2: Prepare parallel compaction`）使用 `Debug` 级别，所以 `gc+phases=debug` 才展开；
- Full GC 的并行阶段没有 `WorkerDataArray` 的 `min / avg / max / diff` 摘要，日志给的是阶段墙钟；要知道实际用了多少 worker，需查并行任务相关日志或 JFR，不能从 `gc+phases` 的 `Workers: N` 行推出（那一行只属于 Young / Mixed 的 `G1GCPhaseTimes`）；
- `G1FullGCTracer` 继承 `OldGCTracer(G1Full)`，所以 Full GC 的 JFR `GarbageCollection` / 统计事件走 old/full 路径；`G1FullGCScope` 中的 `_heap_printer` 生命周期覆盖整个 `G1FullCollector::collect()`，其析构发生在 Phase 1..5 之后，因此 `gc+heap` 的详细堆信息会打印在详细 GC 日志的最后，避免被各 Phase 行穿插打散——这与 Young GC 中先建 `G1HeapPrinterMark`、再建暂停计时作用域的手法一致。

### Cross-Check: Which Log to Read for the Same Data

| 你看到的现象 | 属于哪条计时链路 | 验证方式 |
| :-- | :-- | :-- |
| `gc+phases=info` 有 `Phase 1..5` | Full GC 的 `GCTraceTime` + `STWGCTimer` | `gc+phases=debug` 看 Phase 2 子阶段；JFR `GCPhasePause` |
| `gc+phases=debug` 出现 `Finalize Marking` / `Reference Processing` | Remark 的 `_gc_timer_cm` 子阶段 | 外层 `gc` Info 的 `Pause Remark`；JFR 是 Pause 类型 |
| `gc+marking=info` 出现 `Concurrent Mark From Roots` 等 | `G1ConcPhaseTimer` 注册的并发阶段 | JFR `GCPhaseConcurrent*`；`gcId` 与并发周期对齐 |
| `gc+phases=debug` 出现 `MergeRS / ScanHR / ObjCopy` | Young / Mixed 的 `G1GCPhaseTimes` | worker 摘要 `Avg / Max / Diff`；JFR `GCPhaseParallel` |

## Monitoring Support: Making G1 Look Like Generations

### Why a Translation Is Needed

JMX 的 `GarbageCollectorMXBean`、`MemoryPoolMXBean`、`MemoryManagerMXBean` 和 `jstat` 假设“堆 = 年轻代 + 老年代，各自是连续地址空间，Young 下再有 Eden + S0 + S1”。G1 的实际结构是 `G1HeapRegionTable` + 多种 Region 类型（见 [RegionManager](/docs/CS/Java/JDK/JVM/GC/G1/RegionManager.md)），并不存在固定的 Eden 区间。`G1MonitoringSupport` 就是把这套 Region 账本投影成上述逻辑模型的适配层。

```cpp
// src/hotspot/share/gc/g1/g1MonitoringSupport.cpp（JDK 25 摘录，节选）
_overall_used = _g1h->used_unlocked();
_eden_space_used = _g1h->eden_regions_used_bytes();
_survivor_space_used = _g1h->survivor_regions_used_bytes();

// _overall_used and _eden_space_used are obtained concurrently so
// may be inconsistent with each other. To prevent _old_gen_used going negative,
// use smaller value to subtract.
_old_gen_used = _overall_used - MIN2(_overall_used, _eden_space_used + _survivor_space_used);
```

### Managers, Pools, and Counters

| 对象 | 名称 | 关联 / 说明 |
| :-- | :-- | :-- |
| `GCMemoryManager` | `G1 Young Generation` | 关联 Eden、Survivor、Old 三个池；Old 池设置 `always_affected_by_gc=false`，普通 young 暂停不把它算作受影响池 |
| `GCMemoryManager` | `G1 Old Generation` | Full GC 管理器，关联三个池 |
| `GCMemoryManager` | `G1 Concurrent GC` | 并发周期管理器，只关联 Old 池 |
| `MemoryPool` | `G1 Eden Space` | `max_size = undefined_size()`，`support_usage_threshold=false` |
| `MemoryPool` | `G1 Survivor Space` | 只有一个逻辑 Survivor 池；`max_size = undefined_size()`，`support_usage_threshold=false` |
| `MemoryPool` | `G1 Old Gen` | 包含 Old Region 与 Humongous Region；`max_size = max_capacity`，支持 collection usage threshold |
| `CollectorCounters` | `G1 young collection pauses`（ordinal 0）、`G1 full collection pauses`（ordinal 1）、`G1 concurrent cycle pauses`（ordinal 2） | jstat 的 `YGC / FGC / ...` 次数与耗时来源；young 计数器包含 young-only 与 mixed 暂停 |
| `GenerationCounters` | `young`（3 spaces）、`old`（1 space） | jstat 的 `NGCMN / NGCMX / NGC / OGCMN / OGCMX / OGC` 类字段 |
| `HSpaceCounters` | `eden`、`s0`、`s1`、`space` | `s0` 保留但从不使用（capacity 0），Survivor 映射到 `s1`；`space` 对应 Old |

因此 `jstat -gc` 的读法要经过一次换算：

- `S0C / S0U` 在 G1 下通常恒为 0，真正有意义的是 `S1C / S1U`；
- `EC / EU` 是逻辑 Eden 容量 / 使用量，不等于堆里“已经提交的 Eden Region 数 × 2MB”；
- `OC / OU` 是逻辑 Old Gen，既包括 Old Region，也包括 Humongous Region；`OGC` 是“剩余已提交空间”的推导值，不是物理 Region 监视；
- `NGC` 是 Eden + Survivor 的逻辑容量，`G1MonitoringSupport` 保证它和 `OGC` 加起来恰好等于整体 `capacity()`。

### The Logical Partition Formula

`recalculate_sizes()` 在持有 `MonitoringSupport_lock`、且满足 `Heap_lock` 或 safepoint 时计算：

```text
survivor_committed = survivor_region_count × GrainBytes
old_used           = overall_used - min(overall_used, eden_used + survivor_used)
old_committed      = align_up_to_region_byte_size(old_used)

rest               = overall_committed - survivor_committed - old_committed
eden_max_regions   = young_list_target_length - survivor_region_count
eden_committed     = min(eden_max_regions × GrainBytes, rest)
rest              -= eden_committed
old_committed     += rest

young_committed    = eden_committed + survivor_committed
eden_used          = min(eden_used, eden_committed)
```

这段公式解释了三个现象：

1. **Eden 容量由 young sizing 的目标推出**：`young_list_target_length` 来自 `G1Policy`（见 [Policy](/docs/CS/Java/JDK/JVM/GC/G1/Policy.md)），不是物理 Eden Region 的当前数量。所以即使 Eden Region 还没实际提交那么多，`EU / EC` 也可能显示一个按目标摊出来的容量；反过来，mutator 刚分配新 Eden Region 时，逻辑容量不会立刻逐 Region 精确变化。
2. **Old 容量是“兜底剩余量”**：先扣 Survivor、再给 Eden 按目标留出容量，剩下的 committed 全部算给 Old。`OGC` 因此更像“逻辑预算”，不要拿它和 `G1HeapTransition` 的 Region 物理账本逐 MB 对齐（见 [Diagnostics](/docs/CS/Java/JDK/JVM/GC/G1/Diagnostics.md)）。
3. **并发读的防御**：overall used 与 eden / survivor used 并非同一把锁下读取，所以 `old_used` 用 `min(overall, eden + survivor)` 做减法，避免出现负数；`eden_used` 也 clamp 到 `eden_committed`。

### Lifecycle: `G1MonitoringScope`

监控不是每分配一个对象都刷新，而是 RAII 地在 GC 结束后统一结算：

```cpp
// src/hotspot/share/gc/g1/g1MonitoringSupport.cpp（JDK 25 摘录，节选）
G1MonitoringScope::~G1MonitoringScope() {
  _monitoring_support->update_sizes();
  // Needs to be called after updating pool sizes.
  MemoryService::track_memory_usage();
}
```

- **`G1YoungGCMonitoringScope`**：构造时带 `G1 young collection pauses` 计数器、`G1 Young Generation` 管理器和 `"end of minor GC"` 消息；`all_memory_pools_affected` 取 `!collection_set()->candidates()->is_empty()`，即 Mixed GC 时把 Old 池也标记为受影响，普通 Young GC 不改 Old 池的“受影响”语义。
- **`G1FullGCMonitoringScope`**：Full 计数器、`G1 Old Generation` 管理器、`"end of major GC"`。
- **`G1ConcGCMonitoringScope`**：并发计数器、`G1 Concurrent GC` 管理器、`"end of concurrent GC pause"`，只关联 Old 池。
- 析构顺序是**先 `update_sizes()` 重算并写 perf counters，再 `MemoryService::track_memory_usage()`**，保证 JMX 通知读到的是新容量。`update_sizes()` 会全量重算并更新 Eden / Survivor / Old / Generation 计数器；`update_eden_size()` 则只重算并刷新 Eden used，用于新 Eden Region 分配路径上的低开销更新。

`G1MonitoringSupport::memory_usage()` 返回 `MemoryUsage(InitialHeapSize, _overall_used, _overall_committed, max_capacity)`，pool 的 `Usage` 也在同一把 `MonitoringSupport_lock` 下读取快照。因此 JMX 看到的“堆整体”是直接的 used / committed / max，而“分代 / 分池”是上述规则推导出来的逻辑视图。

### JFR `G1HeapSummary` Is Not Part of This Path

`G1HeapSummary` 由 `G1CollectedHeap::create_g1_heap_summary()` 直接构造：`heap_summary` 来自 `create_heap_space_summary()`，`heap_used` 取 `used()` 或 `used_unlocked()`，`eden_used_bytes`、`survivor_used_bytes`、`old_gen_used_bytes` 从 Region 状态直接取，`eden_capacity_bytes = young_list_target_length × GrainBytes - survivor_used_bytes`，`numberOfRegions`（源码取 `num_committed_regions()`）是物理提交 Region 数。它和 `G1MonitoringSupport` 的“逻辑 Eden / Old committed”不是同一套公式，所以在 JFR 里看到 `edenTotalSize` 与 JMX 的 `EC` 不一致是正常的。

## Region-Level JFR: Snapshot and Transitions

`G1HeapRegionTypeChange` 和 `G1HeapRegionInformation` 是 G1 特有的细粒度事件，默认都关闭，因为打开后在 Region 频繁切换或大堆下会产生大量数据。

### Type Change

```cpp
// src/hotspot/share/gc/g1/g1HeapRegion.cpp（JDK 25 摘录，节选）
void G1HeapRegion::report_region_type_change(G1HeapRegionTraceType::Type to) {
  G1HeapRegionTracer::send_region_type_change(_hrm_index,
                                              get_trace_type(),
                                              to,
                                              (uintptr_t)bottom(),
                                              used());
}
```

- `G1HeapRegionTraceType::Type` 有 `Free`、`Eden`、`Survivor`、`StartsHumongous`、`ContinuesHumongous`、`Old`，JFR 中对应字符串为 `"Free"`、`"Eden"`、`"Survivor"`、`"Starts Humongous"`、`"Continues Humongous"`、`"Old"`。
- 调用发生在 Region 类型切换前，事件记录 `from` 与 `to`、起始地址与当前 `used()`；字段是 `startTime=false`，因为它是瞬时状态变化而非区间。
- 适合回答“一个 Region 何时从 Eden 变 Old / 变 Humongous / 被回收成 Free”，以及定位晋升或 Humongous 抖动的具体 Region；但高分配速率下事件量很大，通常只在短时诊断中打开。

### Periodic Snapshot

`G1HeapRegionInformation` 是周期性事件：

- 元数据声明 `period="everyChunk"`，由 `JfrPeriodic` 的 `TRACE_REQUEST_FUNC(G1HeapRegionInformation)` 发起；
- `G1HeapRegionEventSender::send_events()` 在 `UseG1GC` 时执行 `VM_G1SendHeapRegionInfoEvents`（`VMOp_HeapIterateOperation`），**在 safepoint 遍历所有 Region**，用 `DumpEventInfoClosure` 逐个提交 `index / type / start / used`；
- 因为要 safepoint 全堆遍历，默认 `gc-enabled-high=false`；打开后建议限制采集时长或只在复现场景使用。

配合 `G1HeapRegionTypeChange` 可以做“快照 + 变化”的回放：快照给出某一时刻所有 Region 的类型与占用，变化事件给出它们之间的迁移。但要注意 `everyChunk` 的触发粒度是 JFR chunk 级别，不是每次 GC；不要把快照间隔当成精确的 GC 时间线。

## Cross-Check: One Pause, Four Views

同一个问题，不同接口给出的答案和口径如下：

| 你想知道 | 首选接口 | 关键字段 / 日志行 | 边界与坑 |
| :-- | :-- | :-- | :-- |
| 暂停总墙钟多久 | 日志 `gc+phases=info` 的 `Pause Young` 行 / JFR `GarbageCollection` | 顶层各段与 `Other`；`duration` | 不是所有 worker 时间之和；`Verify*` 与 `Root Region Scan Waiting` 不在 `_gc_pause_time_ms` 内 |
| 哪个子阶段慢 | `gc+phases=debug` | `Merge RS`、`Scan Heap Roots`、`Object Copy`、`Termination` 等摘要 | 先看顶层段，再下钻子项；不要把 `sum` 当墙钟 |
| 并行是否均衡 | `gc+phases=debug` 的 `Avg / Max / Diff`；`gc+phases+task=trace` 逐 worker；JFR `GCPhaseParallel` 时间线 | `Diff = max - min`、`Workers: N` | `Workers` 只统计贡献者；一个 worker 拖尾时 `Avg` 可能很低但 `Max` 接近墙钟 |
| 这次复制了多少对象 / 释放多少 Region | JFR `EvacuationInformation`；`G1EvacuationYoungStatistics / OldStatistics` | `bytesCopied`、`regionsFreed`、`cSetRegions`；`allocated / wasted / used` | `G1Evacuation*Statistics` 的字节按 `HeapWordSize` 换算；`EvacuationInformation` 在 young 暂停收尾提交，失败时另有 `EvacuationFailed` |
| PLAB 大小是否合理 | `gc+plab=debug` | `allocated / wasted / unused / used / undo waste`、`calculated / actual` | `adjust_desired_plab_size()` 只在 `ResizePLAB=true` 时更新目标；`unused` 是最后一个 buffer 的尾部 |
| IHOP 为什么在这个点启动标记 | JFR `G1BasicIHOP` / `G1AdaptiveIHOP`；`gc+ihop=debug` | `threshold`、`targetOccupancy`、`currentOccupancy`、预测分配率 / 标记时长、`predictionActive` | 周期性 GC 不更新 IHOP 也不发事件；`Basic` 与 `Adaptive` 可能同时出现，但后者才带预测字段 |
| MMU 是否超预算 | JFR `G1MMU` | `timeSlice`、`gcTime`、`pauseTarget` | 这是滑动窗口记账，不是单次暂停 duration |
| JMX / `jstat` 的 Eden / Old 为什么和 Region 数对不上 | MXBean `MemoryUsage` / `jstat -gc` | `G1MonitoringSupport::recalculate_sizes()` 推导 | `S0` 恒 0、`S1` 映射 Survivor；`EC / OC` 是逻辑容量；`OGC` 是剩余 committed 的兜底 |
| 某个 Region 何时变质 | JFR `G1HeapRegionTypeChange`（默认关） | `index`、`from`、`to`、`used` | 瞬时事件、量大；与 `gc+region=trace` 日志可互相对照，但日志是文本不是结构化时间线 |
| 某一时刻所有 Region 的布局 | JFR `G1HeapRegionInformation`（默认关，period `everyChunk`） | `index`、`type`、`start`、`used` | 触发时在 safepoint 遍历全堆；周期是 chunk 粒度，不是每 GC |

### A Practical Drill-Down Order

1. **先用顶层日志 / JFR 定暂停类型与总耗时**：`gc` Info 或 JFR `GarbageCollection` / `G1GarbageCollection` 确认是 Young、Mixed、Remark、Cleanup 还是 Full。
2. **用 `gc+phases=debug` 找大段**：看 `Pre Evacuate`、`Merge Heap Roots`、`Evacuate`、`Post Evacuate` 与 `Other` 哪个占大头；只有 `Other` 大时才去查边界（`Verify*`、暂停外工作）。
3. **在并行大段里看 `Avg / Max / Diff / Workers`**：如果 `Diff` 大，再用 `gc+phases+task=trace` 或 `GCPhaseParallel` 找拖尾 worker；如果 `Avg / Sum` 整体高，转去看 work item（卡数、扫描块、复制字节），判断是工作量还是单价。
4. **需要跨事件关联时用 JFR**：以 `gcId` 把 `G1GarbageCollection`、`EvacuationInformation`、`G1Evacuation*Statistics`、`G1BasicIHOP` / `G1AdaptiveIHOP`、`G1MMU` 串起来；`GCPhaseParallel` 里的 `gcWorkerId` 可以继续定位到 worker 时间线。
5. **怀疑 Region 级别问题时才开高成本事件**：短时打开 `G1HeapRegionTypeChange`，必要时再加 `G1HeapRegionInformation`；不要在长跑生产进程上长期打开。
6. **MXBean / jstat 只用于趋势与告警**：看到 `EC / OC` 异常时，回到 `gc+heap=debug` 的 Region 账本和 `G1MonitoringSupport` 公式核对逻辑口径，不要直接拿 `OC` 当物理 Old Region 已提交字节。

## Logging Recipes

```bash
# 常规：暂停总账 + 子阶段 + work item 摘要
-Xlog:gc+phases=debug

# 追拖尾 worker：在 debug 基础上加逐 worker 明细（日志量较大）
-Xlog:gc+phases=debug,gc+phases+task=trace

# 追特定阶段内部：root 子阶段、FreeCSet 细分、GCWorkerStart/End
-Xlog:gc+phases=trace

# PLAB 尺寸与浪费
-Xlog:gc+plab=debug

# 自适应 IHOP 与堆伸缩
-Xlog:gc+ihop=debug,gc+ergo=debug

# 只用 JFR 采集（不要在长跑进程默认打开 Region 级高成本事件）
-XX:StartFlightRecording=name=g1,settings=profile,filename=g1.jfr,duration=60s

# 运行时观察逻辑分代与计数器（字段口径见上文）
jstat -gc <pid> 1000

# 看 Region 级文本日志（需要逐 Region 追踪时）
-Xlog:gc+region=trace,gc+heap=debug
```

三个取舍：

- **`gc+phases=debug` 是日常最优解**：信息足够定位大段与并行均衡，开销远低于 `gc+phases=trace,gc+phases+task=trace`。
- **`gc+phases+task=trace` 只在“怀疑单个 worker”时开**：它会为每个阶段打印所有 worker 槽，线程数多时日志体积增长很快。
- **JFR `profile` 也不等于全开**：`default.jfc` / `profile` 中 `GCPhasePauseLevel3/4`、`G1HeapRegionTypeChange`、`G1HeapRegionInformation` 仍可能受 `gc-enabled-high` 控制；需要 Region 级事件时显式配置对应事件为 enabled。

## Pitfalls

- **把 `Sum` 当暂停耗时**：`WorkerDataArray` 的 `Sum` 是参与 worker 的时间之和，并行下大于墙钟。暂停耗时看顶层段与 `_gc_pause_time_ms`。
- **把 `Workers` 当配置的 GC 线程数**：它是贡献者数；`gc+task=debug` 的 “Using N workers of M for evacuation” 才是调度层的 worker 数。
- **把 per-worker `Other` 与顶层 `Other` 混为一谈**：per-worker 公式不扣 optional 阶段，顶层 `Other` 是扣掉含 optional 在内的四段之后的残差。
- **以为 `Avg` 是全部 worker 平均**：未启动的 worker 槽为 `uninitialized`，不进入 `Avg`；全空显示 `skipped`。
- **以为 JFR `GCPhasePauseLevel*` 会包含 G1 young 的所有子阶段**：young 的 `G1YoungGCTraceTime` 没有把子阶段注册进 `GCTimer`；young 子阶段的 JFR 视图是 `GCPhaseParallel` 与 `G1GCPhaseTimes` 分开提供的。
- **把 `jstat` 的 `S0C / EC / OC` 当物理 Region 容量**：`G1MonitoringSupport` 把 non-contiguous Region 投影为逻辑 generation；`EC / OC` 是按 young target 与剩余 committed 推导出来的。
- **把 `G1HeapSummary` 与 MXBean 的 `MemoryUsage` 对齐**：两者公式不同；前者直接用 Region 计数与 `eden_capacity_bytes`，后者走 `recalculate_sizes()` 的逻辑分区。
- **把 `G1EvacPhaseTimesTracker` 的 trim 时间重复计算**：trim 时间已经从扫描阶段扣除并加回 `ObjCopy` / `OptObjCopy`；如果你手工把 `ScanHR + ObjCopy` 相加，结果仍应接近原总时间，不要再次把 `trim_ticks` 加进去。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 YoungCollector](/docs/CS/Java/JDK/JVM/GC/G1/YoungCollector.md)
- [G1 Policy](/docs/CS/Java/JDK/JVM/GC/G1/Policy.md)
- [G1 Diagnostics](/docs/CS/Java/JDK/JVM/GC/G1/Diagnostics.md)
- [G1 RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)
- [G1 暂停状态机](/docs/CS/Java/JDK/JVM/GC/G1/PauseStateMachine.md)

## References

1. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
2. [OpenJDK gc/shared 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/shared)
3. [OpenJDK JFR 元数据（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/jfr/metadata/metadata.xml)
4. [OpenJDK 默认 JFR 配置（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/jdk.jfr/share/conf/jfr/default.jfc)