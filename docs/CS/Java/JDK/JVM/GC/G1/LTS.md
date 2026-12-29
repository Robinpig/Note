## Introduction

G1 从 JDK 7 起就存在，但它在 **8 / 11 / 17 / 21 / 25** 五条 LTS 上的源码形状差别很大：同一个参数名，背后的类可能已经消失；同一条日志，可能是从完全不同的阶段树打印出来的；同一个“疏散失败”，在 11 里靠清理队列修复，在 25 里还要处理 JNI critical 固定住的 Region。

对排障和升级来说，这比“G1 有哪些参数”更要紧。把 JDK 8 的 `-XX:+PrintGCDetails`、`Update RS`、`Scan RS` 经验直接套到 JDK 25，或者以为 JDK 21 已经有 Region Pinning，都会得出相反结论。所以本页不按 release notes 罗列新特性，而是把五份源码摊开，对同一套 G1 机制做**横向对照**：

- 哪些类被拆开、合并或删除；
- 年轻代、Full GC、RSet、疏散失败的处理方式怎样变化；
- IHOP、周期性 GC、NUMA、pinning 在哪一条 LTS 才真正可用；
- 日志阶段名与 JFR 事件在哪个版本换了口径。

<div style="text-align: center;">

![G1 跨 LTS 演进总览](./img/g1-lts-evolution-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 跨 LTS 演进总览：横轴为 8 → 11 → 17 → 21 → 25，五条泳道分别对照默认定位、年轻代与 Full GC、RSet 与疏散失败、策略与并发、日志与 JFR；每格列出该 LTS 源码中实际存在的类、阶段或开关。</p>

## Source Baselines

本页的结论以对应 tag 的 HotSpot 源码为准；JDK 25 继续沿用 [JDK 枢纽页](/docs/CS/Java/JDK/JDK.md) 的 `jdk-25.0.5-ga` 基线，其余四条 LTS 按各自最新 GA tag 在本地做稀疏检出。只检出 G1 与共享 GC 相关子树，足够支撑本页的类结构、阶段枚举、开关默认值与 JFR 结论；未检出的模块不在本页断言范围内。

| LTS | 上游 tag | 本地参考树 | G1 源码路径（相对仓库根） | 主要取证范围 |
| :-- | :-- | :-- | :-- | :-- |
| 8 | `jdk8u514-ga` | `E:\Projects\refs\jdk8u514-ga` | `hotspot/src/share/vm/gc_implementation/g1/` | `g1CollectorPolicy`、`g1MarkSweep`、`g1GCPhaseTimes`、`g1Log`、`g1EvacFailure`、`g1_globals.hpp` |
| 11 | `jdk-11.0.33.1-ga` | `E:\Projects\refs\jdk11u-11.0.33.1-ga` | `src/hotspot/share/gc/g1/` | `G1Policy`、`G1CollectorPolicy`、`g1FullCollector`、`g1GCPhaseTimes`、`gc/shared/gcTrace` |
| 17 | `jdk-17.0.21.1-ga` | `E:\Projects\refs\jdk17u-17.0.21.1-ga` | 同上 | `g1NUMA`、`g1Trace`、`g1GCParPhaseTimesTracker`、`g1YoungGCPostEvacuateTasks`、`g1_globals.hpp` |
| 21 | `jdk-21.0.13.1-ga` | `E:\Projects\refs\jdk21u-21.0.13.1-ga` | 同上 | `G1YoungCollector`、`g1BatchedTask`、`g1CardSet`、`g1EvacFailureRegions`、`g1FullCollector` |
| 25 | `jdk-25.0.5-ga` | `~/IdeaProjects/jdk25u`（Mac 完整树） | 同上 | 沿用本子树既有 JDK 25 源码取证；与 21 的差异集中核对 pinning、CardSet 归属与阶段名 |

> [!NOTE]
> 下面引用 JDK 8 源码时保留它自己的历史路径 `hotspot/src/share/vm/...`；JDK 11 起 HotSpot 源码统一到 `src/hotspot/share/...`。源码摘录只标 tag，不写行号。

## Evolution Map at a Glance

先给结论表。它回答的是“升级到某条 LTS 后，哪些机制真的换实现了”，细节在后文逐段展开。

| 维度 | 8 | 11 | 17 | 21 | 25（基线） |
| :-- | :-- | :-- | :-- | :-- | :-- |
| server-class 默认 GC | Parallel | G1 | G1 | G1 | G1 |
| G1 开关默认值 | `UseG1GC=false`，需显式开启 | 由人机工程学选中 | 同 11 | 同 11 | 同 11（受限环境仍回退 Serial，JEP 523 在 27） |
| 策略类 | `G1CollectorPolicy` 一个大类 | `G1Policy`（决策）+ 薄 `G1CollectorPolicy`（初始化） | 只剩 `G1Policy` | 同 17 | 同 17 |
| 年轻代暂停入口 | `G1CollectedHeap::do_collection_pause_at_safepoint` 单体 | 同左，单体 | 拆出 `do_collection_pause_at_safepoint_helper`，仍无 `G1YoungCollector` | `G1YoungCollector` + `G1BatchedTask` | 沿用 `G1YoungCollector`，任务与阶段继续细化 |
| Full GC | 串行 `G1MarkSweep`，`mark_sweep_phase1..4` | 并行 `G1FullCollector`，4 阶段 | 并行 `G1FullCollector`，4 阶段 | 并行 `G1FullCollector`，5 阶段 | 5 阶段，语义沿用 |
| 自适应 IHOP | 无 `G1UseAdaptiveIHOP`，静态 `IHOP=45` | `G1UseAdaptiveIHOP=true` | 同 11 | 同 11 | 同 11 |
| 周期性 GC / 空闲归还 | 无 | 无 | `G1PeriodicGCInterval=0`（JEP 346） | 同 17 | 同 17 |
| NUMA 感知分配 | 无 | 无 | `G1NUMA`（JEP 345） | 有 | 有 |
| RSet 的 CardSet | 无 `G1CardSet`，旧 `HeapRegionRemSet` | 同左 | 同左 + `G1RemSetTrackingPolicy` | 每个 `HeapRegionRemSet` 各持一个 `G1CardSet` | 由候选组共享 `G1CardSet`（见 [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)） |
| 疏散失败登记 | `g1EvacFailure` 按队列修复 | 同左 | 同左，任务化 | `G1EvacFailureRegions` 位图登记失败 Region | 失败 Region + pinned Region 分开统计与恢复 |
| JNI critical pin | 无 | 无 | 无 | 无（JEP 423 在 22） | 有 `_pinned_object_count`、`G1NumCollectionsKeepPinned` |
| 日志框架 | `G1Log` + `PrintGCDetails`，无 `-Xlog` | 统一日志 `-Xlog`，顶层 Pre / Evacuate / Post | 增加 `Merge Heap Roots`、Cleanup 1 / 2、Optional | 增加 Prep / Cleanup 细项，阶段名换一批 | 再改失败恢复阶段名，pinned 进入 work item |
| JFR | OpenJDK 8 无 JFR | 有 JFR；G1 tracer 在 `gc/shared/gcTrace` | G1 tracer 收进 `g1Trace`，增加 `GCPhaseParallel` | 沿用并补新阶段 | 沿用并补 pinned 统计 |

三条最容易被忽略的结论：

1. **8 → 11 不是“G1 没变”**：默认开启只是入口，真正改变行为的是并行 Full GC、自适应 IHOP、统一日志和 JFR 同时到位。
2. **11 → 17 是“任务化 + 可观测性”**：年轻代仍是一个大函数，但 post-evacuation 已经拆成任务类；日志和 JFR 都开始按并行阶段报告。
3. **21 → 25 表面只多 pinning，实际有两处结构变化**：`G1CardSet` 从“每 Region 一份”变成“候选组共享”，疏散失败阶段也从 `RestoreRetainedRegions` 改名为 `RestoreEvacuationFailedRegions`。

## 8 to 11: Policy Split and Parallel Full GC

### JDK 8: One Policy Class, One Pause Function, Serial Full GC

JDK 8 的 `UseG1GC` 默认关闭：

```cpp
// hotspot/src/share/vm/runtime/globals.hpp（JDK 8 摘录）
product(bool, UseG1GC, false,                                             \
        "Use the Garbage-First garbage collector")
```

这意味着 8 上如果不显式加 `-XX:+UseG1GC`，server-class 机器默认跑 Parallel；研究 G1 行为时必须先确认启动参数，否则看到的日志与参数根本不对应。

策略只有一个大类：

```cpp
// hotspot/src/share/vm/gc_implementation/g1/g1CollectorPolicy.hpp（JDK 8 摘录）
class G1CollectorPolicy: public CollectorPolicy {
private:
  // either equal to the number of parallel threads, if ParallelGCThreads
  // has been set, or 1 otherwise
  int _parallel_gc_threads;
```

年轻代暂停入口是 `G1CollectedHeap::do_collection_pause_at_safepoint`，预选 CSet、根扫描、转移、收尾都堆在同一个调用链里；没有独立的 Young 收集器对象。Full GC 则直接走 `G1MarkSweep` 的串行四阶段：

```cpp
// hotspot/src/share/vm/gc_implementation/g1/g1MarkSweep.cpp（JDK 8 摘录）
  mark_sweep_phase1(marked_for_unloading, clear_all_softrefs);

  mark_sweep_phase2();

  // Don't add any more derived pointers during phase3
  COMPILER2_PRESENT(DerivedPointerTable::set_active(false));

  mark_sweep_phase3();

  mark_sweep_phase4();
```

所以 JDK 8 的 G1 Full GC 是**单线程 Mark-Compact**，暂停长；如果生产上看到 Full GC 几百毫秒到秒级，不要拿 JDK 11+ 的并行 Full GC 经验去解释。日志也还停留在 `G1Log` 体系：`PrintGCDetails` 映射到 `finer`，更多细节要用实验开关 `-XX:+UnlockExperimentalVMOptions -XX:G1LogLevel=finest` 才能看到，且不存在 `-Xlog:gc+phases`。

### JDK 11: G1Policy Extracted, Full GC Parallelized

JDK 11 同时保留两个类，但职责已经完全分开：

```cpp
// src/hotspot/share/gc/g1/g1CollectorPolicy.hpp（JDK 11 摘录）
// G1CollectorPolicy is primarily used during initialization and to expose the
// functionality of the CollectorPolicy interface to the rest of the VM.
class G1CollectorPolicy: public CollectorPolicy {
protected:
  void initialize_alignments();

public:
  G1CollectorPolicy();
};
```

它只负责初始化和对外的 `CollectorPolicy` 接口；真正的年轻代 sizing、IHOP、CSet 预算都在 `G1Policy`：

```cpp
// src/hotspot/share/gc/g1/g1Policy.hpp（JDK 11 摘录）
class G1Policy: public CHeapObj<mtGC> {
```

到 JDK 17 时，`g1CollectorPolicy.hpp` 文件已被删除，`G1Policy` 成为唯一策略实现。这一点对读旧文章很有用：JDK 8 里搜到的 `G1CollectorPolicy::...` 决策方法，在 11 里已经搬去 `G1Policy`，而在 17+ 的 `G1CollectorPolicy` 里根本搜不到。

年轻代本身在 JDK 11 仍是 `do_collection_pause_at_safepoint` 单体，但阶段日志已从 8 的“Parallel Time + 一串 phase”改成三段式：

```text
Pre Evacuate Collection Set
Evacuate Collection Set
Post Evacuate Collection Set
```

源码中的三个 `info_time` 调用就是这三段的来源；此时还没有单独的 `Merge Heap Roots` 大段，也没有 `Optional` 阶段。

Full GC 则换成并行四阶段 `G1FullCollector`：

```cpp
// src/hotspot/share/gc/g1/g1FullCollector.cpp（JDK 11 摘录）
phase1_mark_live_objects();
phase2_prepare_compaction();
phase3_adjust_pointers();
phase4_do_compaction();
```

配合 `G1FullGCMarkTask`、多 worker 的标记与压缩点数组，Full GC 从串行变成多线程；不过阶段划分沿用“标记 → 准备压缩 → 调指针 → 压缩”四步，到 JDK 21 才多出第五步。

其余在 11 落地的分水岭：

- **自适应 IHOP 默认开启**：`G1UseAdaptiveIHOP=true`，`InitiatingHeapOccupancyPercent=45` 退化成初始阈值；8 没有这个开关。
- **统一日志**：JDK 9 落地 JEP 158 / 271，到 11 已经成为 G1 日志唯一主入口；`G1Log` 与 `PrintGCDetails` 不再是源码级日志框架。
- **JFR 开源**：JDK 11 起 OpenJDK 自带 JFR（JEP 328）。此时 `G1NewTracer`、`G1MMUTracer` 等类还放在 `gc/shared/gcTrace.hpp`，事件由 `gc/shared/gcTraceSend.cpp` 发送；G1 JFR 事件已经包含 `G1GarbageCollection`、`EvacuationInformation`、`G1Evacuation*Statistics`、`G1BasicIHOP` / `G1AdaptiveIHOP`、`G1MMU`，但**没有** `GCPhaseParallel`，并行阶段仍只有日志可看。

## 11 to 17: Taskization, NUMA and Parallel Phase Events

### Young Gen: Helpers Split from the Large Function, Post-Evac Taskified

JDK 17 仍是“暂停函数驱动”，但入口已经拆成薄包装与实现：

```cpp
bool G1CollectedHeap::do_collection_pause_at_safepoint(double target_pause_time_ms) {
  ...
  do_collection_pause_at_safepoint_helper(target_pause_time_ms);
  ...
}

void G1CollectedHeap::do_collection_pause_at_safepoint_helper(double target_pause_time_ms) {
```

同时出现 `g1YoungGCPostEvacuateTasks.hpp`，把 post-evacuation 的引用处理、失败恢复、释放 CSet、重建 free list 等拆成任务类。但此时还没有 `G1YoungCollector` 这个类；真正的收集器对象化要等到 JDK 21。

### Phase Enum Reshuffle: UpdateRS / ScanRS Become MergeRS / ScanHR

JDK 11 的 `GCParPhases` 还保留大量老根与 HCC 阶段：

```cpp
// src/hotspot/share/gc/g1/g1GCPhaseTimes.hpp（JDK 11 摘录，节选）
enum GCParPhases {
  GCWorkerStart,
  ExtRootScan,
  ThreadRoots,
  StringTableRoots,
  UniverseRoots,
  JNIRoots,
  ObjectSynchronizerRoots,
  ManagementRoots,
  SystemDictionaryRoots,
  CLDGRoots,
  JVMTIRoots,
  CMRefRoots,
  WaitForStrongCLD,
  WeakCLDRoots,
  SATBFiltering,
  UpdateRS,
  ScanHCC,
  ScanRS,
  CodeRoots,
  ...
```

JDK 17 把根扫描合并为 `OopStorageSet` 的强根枚举，并把 RSet 处理拆成“先合并、再扫描”：

```cpp
// src/hotspot/share/gc/g1/g1GCPhaseTimes.hpp（JDK 17 摘录，节选）
enum GCParPhases {
  GCWorkerStart,
  ExtRootScan,
  ThreadRoots,
  CLDGRoots,
  CMRefRoots,
  // For every strong OopStorage there will be one element in this enum,
  // starting with StrongOopStorageSetRoots.
  StrongOopStorageSetRoots,
  MergeER = StrongOopStorageSetRoots + EnumRange<OopStorageSet::StrongId>().size(),
  MergeRS,
  OptMergeRS,
  MergeLB,
  MergeHCC,
  ScanHR,
  OptScanHR,
  CodeRoots,
  OptCodeRoots,
  ObjCopy,
  OptObjCopy,
  Termination,
  OptTermination,
  ...
```

这张枚举藏了三件事：

1. **旧根阶段消失**：`StringTableRoots`、`UniverseRoots`、`JNIRoots` 等按 `OopStorage` 重新归类，固定字符串抓日志会漏项。
2. **RSet 拆成 Merge 与 Scan**：`UpdateRS` → `MergeRS`、`ScanRS` → `ScanHR`；这也对应实现上“先把 RSet 投影到卡表，再按 chunk 扫描”的两段式流程。
3. **Optional 转移出现**：`OptMergeRS / OptScanHR / OptObjCopy / OptTermination` 来自 JEP 344（Abortable Mixed Collections），对应 17 日志中的 `Merge Optional Heap Roots` 与 `Evacuate Optional Collection Set`。

JDK 17 的顶层日志也扩展为四段再加 `Other`：`Pre Evacuate`、`Merge Heap Roots`、`Evacuate`、`Post Evacuate`，并把 `Post Evacuate` 再拆成 Cleanup 1 / 2。

### JFR and NUMA: Two Pieces Added in 17

- **并行阶段 JFR**：`G1GCParPhaseTimesTracker` 从 `g1GCPhaseTimes.hpp` 独立成文件，内部多了一个 `EventGCPhaseParallel _event`。tracker 在析构时既记录阶段耗时，也提交 `GCPhaseParallel` 事件；11 只有前者。
- **G1 tracer 归位**：`G1NewTracer`、`G1OldTracer`、`G1MMUTracer` 从 `gc/shared/gcTrace.hpp` 收进 `gc/g1/g1Trace.hpp`，G1 自身的事件发射逻辑不再与共享 GC 框架混在一起。
- **NUMA 感知分配**：`g1NUMA.hpp` / `g1NUMAStats.hpp` 出现，对应 JEP 345（JDK 14 引入，17 LTS 首次包含）。JDK 11 源码树里没有 `G1NUMA`。
- **周期性 GC / 空闲归还**：`G1PeriodicGCInterval`、`G1PeriodicGCInvokesConcurrent`、`G1PeriodicGCSystemLoadThreshold` 出现在 17 的 `g1_globals.hpp`，对应 JDK 12 的 JEP 346；11 没有这些开关。

## 17 to 21: YoungCollector and G1CardSet

### Young Gen Moves from Functions to Objects

JDK 21 的 `G1CollectedHeap` 不再直接铺开年轻代逻辑，而是在 helper 中构造收集器：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 21 摘录）
// Perform the collection.
G1YoungCollector collector(gc_cause());
collector.collect();
```

配合新文件 `g1YoungCollector.hpp/cpp`、`g1BatchedTask.hpp/cpp`、`g1YoungGCPreEvacuateTasks`，一次年轻代暂停被组织成：

- `G1YoungCollector::collect()` 五段主干；
- pre batch、prepare、initial / optional evacuation、post cleanup 1 / 2 的批次化任务；
- 每个批次的子任务可按 serial / parallel 语义并行执行。

阶段名的变化也反映了这次重构。JDK 21 相对 17 新增 `RetireTLABsAndFlushLogs`、`NonJavaThreadFlushLogs`、`ResizeThreadLABs`、`SampleCollectionSetCandidates`、`ResetMarkingState`、`NoteStartOfMark`、`RestoreRetainedRegions`、`ClearRetainedRegionBitmaps`；去掉 `MergeHCC`、`ResetHotCardCache`、`PurgeCodeRoots`；旧名 `RemoveSelfForwardingPtr` 换成 `RemoveSelfForwards`，`RestorePreservedMarks` 在 21 仍保留（到 25 才消失）。

Full GC 也在这个版本从四阶段变成五阶段：

```cpp
// src/hotspot/share/gc/g1/g1FullCollector.cpp（JDK 21 摘录，节选）
void G1FullCollector::phase1_mark_live_objects() {
void G1FullCollector::phase2_prepare_compaction() {
void G1FullCollector::phase2a_determine_worklists() {
void G1FullCollector::phase2c_prepare_serial_compaction() {
void G1FullCollector::phase2d_prepare_humongous_compaction() {
void G1FullCollector::phase3_adjust_pointers() {
void G1FullCollector::phase4_do_compaction() {
void G1FullCollector::phase5_reset_metadata() {
```

多了 phase5 重置元数据，phase2 内部再拆 a / b / c / d 处理工作列表、转发指针、串行压缩与 Humongous 压缩；所以 JDK 17 与 21 的 Full GC 日志阶段数量不能直接对齐。

### RSet: G1CardSet Arrives, Still Per-Region

JDK 21 把 `HeapRegionRemSet` 的内部卡集合换成 `G1CardSet`：

```cpp
// src/hotspot/share/gc/g1/heapRegionRemSet.hpp（JDK 21 摘录，节选）
class HeapRegionRemSet : public CHeapObj<mtGC> {
  friend class VMStructs;

  // A set of code blobs (nmethods) whose code contains pointers into
  // the region that owns this RSet.
  G1CodeRootSet _code_roots;

  G1CardSetMemoryManager _card_set_mm;

  // The set of cards in the Java heap
  G1CardSet _card_set;

  HeapRegion* _hr;
```

注意成员归属：**每个** `HeapRegionRemSet` 自己持有一个 `G1CardSetMemoryManager` 和一个 `G1CardSet`。JDK 17 还是 `HeapRegionRemSet` + `G1RemSet` 的旧结构，没有 `g1CardSet.hpp`；JDK 21 已经有 `G1CardSet` 的容器与内存管理器，但尚没有候选组共享的 `G1CSetCandidateGroup`，每个 Region 各自记账。

这一区别到 25 才变：按 [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md) 的归属模型，25 中 `G1HeapRegionRemSet` 只保留 code roots、候选组指针与 tracking 状态，真正的 `G1CardSet` 由 `G1CSetCandidateGroup` 持有，同组 Region 共享。排查 RSet 内存占用时，21 应看 per-region `CardSet` 与内存管理器，25 还要看候选组数量与共享后的段池。

### Evacuation Failure: From Queue Repair to Region Bitmaps

JDK 8 / 11 / 17 的 `g1EvacFailure` 主要围绕“失败后如何修复仍留在原 Region 的对象引用”展开：修复脏卡 / 重脏队列、移除 self-forwarding、恢复 remset。JDK 21 新增 `G1EvacFailureRegions`，在每个收集周期用位图登记哪些 Region 转移失败：

```cpp
// src/hotspot/share/gc/g1/g1EvacFailureRegions.hpp（JDK 21 摘录，节选）
// This class records for every region on the heap whether evacuation failed for it,
// and records for every evacuation failure region to speed up iteration of these
// regions in post evacuation phase.
class G1EvacFailureRegions {
  // Records for every region on the heap whether evacuation failed for it.
  CHeapBitMap _regions_failed_evacuation;
  // Regions (index) of evacuation failed in the current collection.
  uint* _evac_failure_regions;
  // Number of regions evacuation failed in the current collection.
  volatile uint _evac_failure_regions_cur_length;
```

失败 Region 会进入 retained 候选，由后续收集继续尝试回收；JDK 21 的阶段名叫 `RestoreRetainedRegions`，统计的是“保留 Region”，不是 JNI 临界区对象固定。**Region Pinning（JEP 423）是 JDK 22 才进入的特性，21 源码没有 `_pinned_object_count` 这条 pin 路径**——这是升级文档里最容易误写的一点。

## 21 to 25: Region Pinning and Shared CardSet

### New Mechanisms in 25

JDK 25 在 21 的基础上吸收了两项 G1 特性：

- **JEP 423 Region Pinning（JDK 22）**：JNI critical 区域固定的对象不再迫使整个 Region 失败或整堆 Full GC；对象固定状态记录在每个 Region 的 `_pinned_object_count`，年轻代撤离时只让该 Region 进入失败 / retained 路径，同 Region 的其他对象仍可复制。25 还保留 `G1NumCollectionsKeepPinned` 这类预算，用于限制 pinned Region 在 retained 候选中停留的收集次数。
- **JEP 475 Late Barrier Expansion（JDK 24）**：G1 的写屏障桩改为在 C2 编译后期再展开，减少优化阶段对 G1 屏障形状的依赖。这属于编译 / 屏障实现变化，不改变 `G1BarrierSet` 的对外语义。

21 → 25 的阶段名也做了对应调整：

| 位置 | JDK 21 | JDK 25 | 说明 |
| :-- | :-- | :-- | :-- |
| 失败 Region 恢复 | `RestoreRetainedRegions` | `RestoreEvacuationFailedRegions` | 25 的 work item 直接给出失败 Region 数、pinned 数、分配失败数 |
| 失败 Region 后处理 | 并入 Cleanup / Recalculate | `ProcessEvacuationFailedRegions` | 在 Cleanup 2 中再处理失败 Region |
| PartialArray 状态 | 无 | `ResetPartialArrayStateManager` | 对应 `PartialArrayState` 分段扫描的生命周期管理 |
| 旧阶段 | `RestorePreservedMarks`、`ClearRetainedRegionBitmaps` | 不再保留 | 25 的 retained / failure 管理已经换了内部结构 |

### RSet Ownership Changes in 25

25 的 `G1HeapRegionRemSet` 不再像 21 那样直接持有 `_card_set` 与 `_card_set_mm`，而是通过 `G1CSetCandidateGroup` 共享 `G1CardSet`；候选组内的 Region 会一起被转移，因此组内部互相引用可以省略记录，既省 CardSet 内存也减少合并工作量。源码结构、容器粗化与内存池见 [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md) 与 [CardSet 内存管理](/docs/CS/Java/JDK/JVM/GC/G1/CardSetMemory.md)。

这里有一个容易误判的边界：25 的 `G1EvacFailureRegions` 仍在，但它现在同时服务**疏散失败**与 **pinned** 两类保留原因；不能把 `RestoreEvacuationFailedRegions` 的 work item 直接当成“只有分配失败”。看日志 / JFR 时要结合 pinned、allocation failure 分组读。

## Reading Logs and JFR Across Versions

### Log Command Reference

| LTS | 典型写法 | 注意 |
| :-- | :-- | :-- |
| 8 | `-XX:+UseG1GC -XX:+PrintGCDetails -XX:+PrintGCTimeStamps` | 需要更多细节时加 `-XX:+UnlockExperimentalVMOptions -XX:G1LogLevel=finest`；没有 `-Xlog` |
| 11 / 17 / 21 / 25 | `-Xlog:gc*,gc+phases=debug,gc+heap=debug` | `PrintGCDetails` 只是遗留别名，不应再作为主配置；阶段 tag 与名称随版本变化 |

同一件事在不同版本里的日志位置：

- **JDK 8 的账本**是 `Parallel Time` + `Code Root Fixup` + `Code Root Purge` + `String Dedup Fixup` + `Clear CT` + `Other`，`Other` 是 `pause_time - accounted_time_ms()` 的残差；而 `accounted_time_ms()` 还把 root region scan wait、code root fixup/purge、string dedup、clear CT 计入已记账时间，它不是 25 的“四段之后残差”。
- **JDK 11 的顶层**已经是 `Pre Evacuate` / `Evacuate` / `Post Evacuate` 三段；还没有 `Merge Heap Roots`、`Post Evacuate Cleanup 1 / 2` 这些大段。
- **JDK 17 的顶层**才出现 `Merge Heap Roots`、Optional 两段与 Cleanup 1 / 2；因此拿 JDK 11 日志做解析的脚本，在 17 上会漏掉新出现的段名，不能假定顶层行数固定。
- **JDK 21 / 25** 再把 pre / cleanup 内部细项补全，并机械地改名（如 `RemoveSelfForwardingPtr` → `RemoveSelfForwards`、`RestoreRetainedRegions` → `RestoreEvacuationFailedRegions`）。

### JFR Event Reference

| 能力 | 8 | 11 | 17 | 21 | 25 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| OpenJDK JFR | 无 | 有（JEP 328） | 有 | 有 | 有 |
| G1 暂停 / 疏散 / IHOP / MMU 事件 | 无 | `G1GarbageCollection`、`EvacuationInformation`、`EvacuationFailed`、`G1Evacuation*Statistics`、`G1Basic/AdaptiveIHOP`、`G1MMU` | 同左 | 同左 | 同左，pinned 统计进入 evacuation failure / restore 事件 |
| `GCPhaseParallel` 每 worker 阶段事件 | 无 | 无 | 有 | 有 | 有 |
| `GCPhasePause` / `Level1..4` | 无 | 有（来自 `GCTimer`） | 有 | 有 | 有 |
| Region 级事件 | 无 | `G1HeapRegionInformation` / `G1HeapRegionTypeChange`（高成本默认关） | 同左 | 同左 | 同左 |

使用 JFR 分析跨版本问题时，事件名比日志字符串稳定得多；但 `GCPhaseParallel` 在 11 上不存在，`GCPhasePauseLevel*` 对 G1 young 子阶段覆盖有限（详见 [Telemetry](/docs/CS/Java/JDK/JVM/GC/G1/Telemetry.md)），所以“同一个 JFR 查询在 11 上没结果”不一定是没发生，而是事件还没被采集。

## Upgrade Checklist

把五条 LTS 的源码差异压成按升级路径检查的清单：

1. **8 → 11**
   - 确认启动脚本不再依赖“默认 Parallel”，并核对 G1 的 `UseG1GC` 是否被显式锁定；
   - 把 `PrintGCDetails` / `G1LogLevel` 相关解析切换到 `-Xlog`；
   - 重跑 Full GC 压测：11 的 Full GC 已变成并行 4 阶段，停顿构成与 worker 占用和 8 不同；
   - 若依赖 IHOP=45 的固定阈值，注意 11 默认启用自适应 IHOP，`InitiatingHeapOccupancyPercent` 只是初始值；
   - 需要飞行记录器时可开始使用 JFR，但不要指望 11 有 `GCPhaseParallel`。
2. **11 → 17**
   - 依赖“空闲时归还堆”时，才使用 `G1PeriodicGCInterval` 与 `G1PeriodicGCInvokesConcurrent`（11 无此开关）；
   - 多路 NUMA 机器上可评估 `-XX:+UseNUMA` 与 `G1NUMA`（11 无 `G1NUMA`）；
   - 日志解析要兼容 `Merge Heap Roots`、Optional、Cleanup 1 / 2 与 `MergeRS / ScanHR` 新名称；
   - JFR 分析可加入 `GCPhaseParallel` 看每 worker 阶段时间线。
3. **17 → 21**
   - 年轻代源码已对象化为 `G1YoungCollector`，排查时优先结合 [YoungCollector](/docs/CS/Java/JDK/JVM/GC/G1/YoungCollector.md) 的任务批次而不是单个函数；
   - Full GC 阶段增加 phase5 与 phase2a-d，旧日志规则需要更新；
   - RSet 是 per-region `G1CardSet`，但还没有 25 的候选组共享；
   - 不要使用 Region Pinning 作为 21 的能力前提。
4. **21 → 25**
   - JNI critical 固定大数组的场景可以按 JEP 423 评估 pinning；同时检查 `G1NumCollectionsKeepPinned` 与 pinned / retained 日志；
   - 升级 RSet 容量与性能分析口径：25 的 `G1CardSet` 由候选组共享，单独看 Region RSet 的 `occupied()` 不再是完整图景；
   - 更新日志 / 告警规则中的 `RestoreRetainedRegions` → `RestoreEvacuationFailedRegions`、`RemoveSelfForwardingPtr` → `RemoveSelfForwards` 等改名；
   - 25 仍是 server-class 默认 G1，受限环境回退 Serial；JEP 523 的“所有环境默认 G1”属于 JDK 27，不要提前写进 25 的基线。

## Pitfalls

- **拿 8 的 `Update RS` / `Scan RS` 去 grep 17+ 日志**：17 已经改名为 `MergeRS` / `ScanHR`，还拆出 Optional 版本；`MergeHCC` / `ResetHotCardCache` 在 21 又消失。
- **认为 JDK 11 已经有 `G1YoungCollector`**：11 只有 `do_collection_pause_at_safepoint` 单体函数；17 拆出 helper 与 post-evac 任务类；21 才构造 `G1YoungCollector`。
- **把 21 的 `G1EvacFailureRegions` 当成 Region Pinning**：21 只是登记疏散失败 / retained Region，没有 JNI critical pin；pinning 的 `_pinned_object_count` 与 JEP 423 在 22 才进入，25 LTS 才包含。
- **把 21 的 `HeapRegionRemSet` 结构套到 25**：21 每个 Region 自己持有 `G1CardSet` 与内存管理器；25 已改成候选组共享 `G1CardSet`。
- **把日志里的阶段名当作跨版本 API**：日志是给人看的耗时树，阶段会随任务编排重排；跨版本监控优先用 JFR 事件名 + `gcId` 关联，文本匹配只作为辅助。
- **把 8 的 `Other` 含义套到现代 G1**：8 的 `accounted_time_ms()` 包含 root scan wait、code root fixup/purge、string dedup、clear CT 等项；25 的顶层 `Other = _gc_pause_time_ms - 四段之和`，两者不是同一个残差。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [GC 总览](/docs/CS/Java/JDK/JVM/GC/GC.md)
- [G1 YoungCollector](/docs/CS/Java/JDK/JVM/GC/G1/YoungCollector.md)
- [G1 Policy](/docs/CS/Java/JDK/JVM/GC/G1/Policy.md)
- [G1 Telemetry](/docs/CS/Java/JDK/JVM/GC/G1/Telemetry.md)
- [G1 RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)

## References

1. [OpenJDK jdk8u `jdk8u514-ga`](https://github.com/openjdk/jdk8u/tree/jdk8u514-ga)
2. [OpenJDK jdk11u `jdk-11.0.33.1-ga`](https://github.com/openjdk/jdk11u/tree/jdk-11.0.33.1-ga)
3. [OpenJDK jdk17u `jdk-17.0.21.1-ga`](https://github.com/openjdk/jdk17u/tree/jdk-17.0.21.1-ga)
4. [OpenJDK jdk21u `jdk-21.0.13.1-ga`](https://github.com/openjdk/jdk21u/tree/jdk-21.0.13.1-ga)
5. [OpenJDK jdk25u `jdk-25.0.5-ga`](https://github.com/openjdk/jdk25u/tree/jdk-25.0.5-ga)
6. [JEP 248: Make G1 the Default Garbage Collector](https://openjdk.org/jeps/248)
7. [JEP 307: Parallel Full GC for G1](https://openjdk.org/jeps/307)
8. [JEP 344: Abortable Mixed Collections for G1](https://openjdk.org/jeps/344)
9. [JEP 345: NUMA-Aware Memory Allocation for G1](https://openjdk.org/jeps/345)
10. [JEP 346: Promptly Return Unused Committed Memory from G1](https://openjdk.org/jeps/346)
11. [JEP 423: Region Pinning for G1](https://openjdk.org/jeps/423)
12. [JEP 475: Late Barrier Expansion for G1](https://openjdk.org/jeps/475)
13. [JEP 523: Make G1 the Default Garbage Collector in All Environments](https://openjdk.org/jeps/523)