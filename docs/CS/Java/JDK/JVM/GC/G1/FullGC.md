## Introduction

G1 正常情况下靠 Young GC / Mixed GC 增量回收，但在以下场景会退化到 **Full GC（整堆 Mark-Compact）**：

- 分配失败且扩容失败：对象分配在年轻代、Humongous 或老年代都无法满足，`satisfy_failed_allocation()` 先尝试普通 Full GC，失败后再尝试**清除全部软引用 + maximal compaction** 的 Full GC；
- Evacuation 失败/to-space exhausted：Young/Mixed 暂停无法完成复制，且失败 Region 无法保留；
- 显式 `System.gc()`（未设置 `DisableExplicitGC`）且不满足并发清理条件时；
- 元空间等非堆分配失败触发 VM 级 Full GC 请求。

Full GC 与 Young/Mixed 是两个不同的引擎：**没有 CSet、没有 Evacuation、没有 RSet 扫描**，而是对全堆做并行标记，再按 Region 的存活率选择性压缩。

<div style="text-align: center;">

![G1 Full GC 阶段](./img/g1-fullgc-phases-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 Full GC 阶段：Prepare → Phase 1 并行标记与引用处理 → Phase 2 确定压缩队列 / 转发对象 / 必要时追加 serial 与 humongous 压缩 → Phase 3 调整指针 → Phase 4 并行压缩 → Phase 5 重置元数据 → Complete 恢复 mark word 与元数据。</p>

## Entry and Two-Stage Allocation Failure

分配失败的兜底路径（JDK 25 `G1CollectedHeap::satisfy_failed_allocation()`）：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 25 摘录，节选）
HeapWord* result =
  satisfy_failed_allocation_helper(word_size, true /* do_gc */,
                                   false /* maximal_compaction */, false);
if (result != nullptr) return result;

result = satisfy_failed_allocation_helper(word_size, true /* do_gc */,
                                          true /* maximal_compaction */, true);
if (result != nullptr) return result;

// 最后再尝试一次不触发 GC 的分配
result = satisfy_failed_allocation_helper(word_size, false, false, true);
```

`G1CollectedHeap::do_full_collection(clear_all_soft_refs, do_maximal_compaction, allocation_word_size)` 会：

- 在日志中打印 `Pause Full` 的 `GCTraceTime(Info, gc) tm("Pause Full", nullptr, gc_cause(), true)`；
- 构造 `G1FullCollector` 并执行 `collect()`；
- 执行 `complete_collection(allocation_word_size)`，最后尝试满足那次失败分配。

两种模式的差别：

| 维度 | 普通 Full GC | maximal compaction Full GC |
| :--- | :--- | :--- |
| `clear_all_soft_refs` | 由调用方决定（分配失败路径为非 maximal 时 false） | true，回收所有软引用 |
| `do_maximal_compaction` | false | true |
| Region 压缩阈值 | `(1 - MarkSweepDeadRatio/100) × GrainWords`，默认 95% 容量 | `GrainWords`，即所有可移动 Region 进入压缩队列 |
| 是否追加 serial compaction | 仅当并行压缩后没有空闲目标 Region 时 | 始终执行 |
| Humongous 压缩 | 不移动 | 可对未 pinned 的 Humongous 起始 Region 追加 `phase2d_prepare_humongous_compaction()` |

## Prepare Collection

Full GC 本身是 STW，但完整流程还包含进入暂停前/后的元数据准备与恢复。

`G1FullCollector::prepare_collection()`：

1. `policy()->record_full_collection_start()` 记录 Full GC 开始统计；
2. `abort_concurrent_cycle()`：中止正在进行的并发标记周期；如果之前有并发周期在跑，清空 mark bitmap；
3. `gc_prologue(true)` 与 `retire_tlabs()`：进入 Full GC 前奏，让 mutator 线程放弃当前 TLAB；
4. `flush_region_pin_cache()`：把线程本地 pin 计数刷回 Region；
5. `prepare_heap_for_full_collection()`：关闭并发分配等 Mutator 入口；
6. 遍历 Region（`PrepareRegionsClosure`）重置 Region 类型/状态、收集 pinned 标记；
7. `reference_processor()->start_discovery(should_clear_soft_refs())`：启动引用发现；
8. `clear_and_activate_derived_pointers()`：清空并激活 derived pointer 收集（压缩后需要修正）。

## Scope, Workers and Region Attributes

Full GC 的“外层壳”由 `G1FullGCScope` 负责：它把一次 Full GC 需要成对出现的对象全部放进同一个 RAII 作用域，包括 `ResourceMark`、`SvcGCMarker`、`STWGCTimer`、`G1FullGCTracer`、`IsSTWGCActiveMark`、`G1FullGCJFRTracerMark`、`ClearedAllSoftRefs`、`G1FullGCMonitoringScope`、`G1HeapPrinterMark` 与压缩阈值。

```cpp
// src/hotspot/share/gc/g1/g1FullGCScope.hpp（JDK 25 摘录，节选）
class G1FullGCScope : public StackObj {
  ResourceMark            _rm;
  bool                    _do_maximal_compaction;
  G1CollectedHeap*        _g1h;
  SvcGCMarker             _svc_marker;
  STWGCTimer              _timer;
  G1FullGCTracer*         _tracer;
  IsSTWGCActiveMark       _active;
  G1FullGCJFRTracerMark   _tracer_mark;
  ClearedAllSoftRefs      _soft_refs;
  G1FullGCMonitoringScope _monitoring_scope;
  G1HeapPrinterMark       _heap_printer;
  size_t                  _region_compaction_threshold;
};
```

两个容易混淆的点：

- **软引用清除不是 Full GC 自己决定的**：`_soft_refs` 是 `ClearedAllSoftRefs`，`scope()->should_clear_soft_refs()` 直接返回它；分配失败路径先尝试的普通 Full GC 传 `false`，第二次 maximal compaction 才传 `true`。
- **压缩阈值按模式取值**：普通模式是 `(1 - MarkSweepDeadRatio / 100.0) * G1HeapRegion::GrainWords`（默认 `MarkSweepDeadRatio = 5`，即 Region 存活量不超过约 95% 容量才参与压缩）；maximal 模式直接取 `GrainWords`，让所有未被 pin、非 Humongous 的 Region 都进入压缩队列。

```cpp
// src/hotspot/share/gc/g1/g1FullGCScope.cpp（JDK 25 摘录，节选）
_region_compaction_threshold(do_maximal_compaction ?
                             G1HeapRegion::GrainWords :
                             (1 - MarkSweepDeadRatio / 100.0) * G1HeapRegion::GrainWords)
```

**worker 数也不是直接取 `ParallelGCThreads`。** `G1FullCollector::calc_active_workers()` 会把 `UseDynamicNumberOfGCThreads` 打开时的上限压到三个约束的最小值：

1. **waste 约束**：Full GC 每个 worker 平均会造成半个 Region 的碎片，允许浪费的 Region 数为 `heap_regions * G1HeapWastePercent / 100`，可支撑的 worker 数为 `max(waste_regions * 2, 1)`；
2. **`WorkerPolicy::calc_active_workers()` 的自适应约束**：按当前 active worker 数与 CPU 配额收敛；
3. **已用 Region 数约束**：`num_used_regions()`，没有足够 Region 可处理时没必要开那么多 worker。

三者取 `MIN3` 后再 `set_active_workers()`。这就是为什么 Full GC 日志里 `Using N workers of M` 的 N 往往小于最大并行线程数，尤其是在堆里只有少量 Region 或 `G1HeapWastePercent` 很小时。

**Region 状态用一张按地址索引的字节表加速。** `G1FullGCPrepareTask` 之后，Phase 3 的指针修正、Phase 4 的压缩与对象遍历都需要快速回答“这个对象所在 Region 是否会被压缩、是否已经是空闲 Region”。如果每次都去读 `G1HeapRegion` 的状态，缓存局部性差且要处理 Region 查找；G1 用 `G1FullGCHeapRegionAttr`（继承 `G1BiasedMappedArray<uint8_t>`）给每个 Region 存一个字节：

```cpp
// src/hotspot/share/gc/g1/g1FullGCHeapRegionAttr.hpp（JDK 25 摘录，节选）
class G1FullGCHeapRegionAttr : public G1BiasedMappedArray<uint8_t> {
  static const uint8_t Compacting = 0;       // Region will be compacted.
  static const uint8_t SkipCompacting = 1;   // Region should not be compacted, but otherwise handled as usual.
  static const uint8_t Free = 2;             // Region is free.
  static const uint8_t Invalid = 255;
};
```

三种状态对应不同的“是否搬移”：

- `Compacting`：Region 中存活对象会被搬到目标 Region，旧对象在 Phase 4 被复制走；
- `SkipCompacting`：高存活率 Region、Humongous 或带 pinned 对象的 Region，原地保留；Phase 3 仍需修正其中的指针（因为它的引用可能指向被搬走的对象），但 Phase 4 不搬它自己；
- `Free`：空 Region，不在压缩队列里，后续可重新分配。

在 `phase2c_prepare_serial_compaction()` 截断并行压缩队列时，被截断 Region 的属性会通过 `update_from_compacting_to_skip_compacting()` 从 `Compacting` 改成 `SkipCompacting`，并转到 `serial_compaction_point` / `humongous_compaction_point` 统一处理；`G1FullCollector::is_compacting(oop)` 和 `is_free(region_index)` 都是对这张表的直接查询。

## Phase 1: Parallel Mark Live Objects

`phase1_mark_live_objects()`：

- 调用 `start_codecache_marking_cycle_if_inactive(false)` 激活 code cache 标记周期；
- 使用 **并行** `G1FullGCMarkTask` 从 GC Roots、RSet/卡表、对象图遍历，把所有存活对象标记在 `G1FullCollector` 的 mark bitmap 中；
- 标记结束后处理 Reference：`process_discovered_references()` 处理软/弱/虚/终引用与 `WeakProcessor::weak_oops_do`；引用处理是并行的（`ParallelRefProcEnabled` 在 G1 且并行线程 >1 时默认开启）；
- `verify_after_marking()`（校验/断言级别）；
- `deactivate_derived_pointers()`：之后阶段不再产生新的 derived pointer。

Full GC 不使用 SATB 写前屏障，因为整个标记在 STW 暂停内完成，堆不会变化；也不需要 TAMS——标记过程中不会限制分配，因为分配入口已暂停。

### Mark Task, Queues and Closures

Full GC 的标记任务建立在 `G1FullGCTask` 基类之上：每个 worker 持有独立的 `G1FullGCMarker`，marker 内部有 `oop_stack` 与 `objarray_stack` 两个标记栈，分别存普通 oop 与需要分片处理的对象数组地址；两套队列又注册到 `_oop_queue_set` / `_array_queue_set`，供 `TaskTerminator` 在并行标记阶段偷任务和判终止。对象数组不会整块压入 oop 栈，而是像并发标记一样切成 `ObjArrayMarkingStride` 大小的片段，避免单个巨型数组霸占一个 worker 的栈。

标记闭包是 `G1FullGCOopClosures` 里的 `G1MarkAndPushClosure`：它继承 `ClaimMetadataVisitingOopIterateClosure`，构造时同时拿到 worker id、`G1FullGCMarker*`、claim 位与 `ReferenceDiscoverer*`。这意味着标记对象时走的是与并发标记同一条“先标位、再压栈、必要时登记引用”的路径，只是目标数据结构换成了 Full GC 自己的 marker 与 mark bitmap。Phase 1 的 `G1FullGCRefProcProxyTask` 又复用同一批 marker：`G1IsAliveClosure` 读 bitmap，`G1FullKeepAliveClosure` 调用 `mark_and_push()`，`G1FollowStackClosure` 排空 marker 的栈，因此“强标记”与“引用保活”共享同一套存活判定和栈结构，不会出现两套位图口径。

### Ordering: References, Weak Oops, Class Unloading

`phase1_mark_live_objects()` 内部的顺序对正确性有直接约束：

1. **并行强标记**：沿强引用图把所有可达对象标到；遇到 `Reference` 子类对象时只标记引用对象本身，暂不沿 referent 强走，交发现器登记；
2. **引用处理**：临时把 STW 处理器的 `active_mt_degree` 设为 `workers()`，用 `G1FullGCRefProcProxyTask` 执行三阶段；`G1IsAliveClosure` 以当前 bitmap 判断 referent 是否已被强标记；
3. **断言 oop 标记栈为空**：`marker(0)->oop_stack()->is_empty()`，再恢复旧的 active degree；
4. **flush mark stats cache**：把每个 marker 本地的 `G1RegionMarkStats` 刷到全局 `_live_stats`，后续 `live_words(region_index)` 与压缩阈值判断都依赖这份统计；
5. **`WeakProcessor::weak_oops_do()`**：清理非 `java.lang.ref.Reference` 子类的弱根（如 VM 内部弱 oop 位置）；此时 keep-alive 闭包是 `do_nothing`，因为 Full GC 按整堆 bitmap 重新计算存活，不需要额外保活；
6. **类卸载**：只有 `ClassUnloading` 开启时才调用 `unload_classes_and_code()`；
7. **`deactivate_derived_pointers()`**：之后阶段不再产生新的 derived pointer，Phase 3 只做修正。

引用处理排在类卸载之前、压缩之前是硬约束：被 Final / Phantom 保活的对象必须先进 bitmap，类卸载才能看到完整存活集合；压缩又会移动对象地址，`discovered` 链与 `ReferenceQueue` 的入队指针不能等到压缩后再处理。

## Phase 2: Prepare Compaction

`phase2_prepare_compaction()` 分步执行：

### Phase 2a: Determine Work Lists

`G1FullGCPrepareTask` 遍历全部 Region，通过 `G1DetermineCompactionQueueClosure::should_compact(hr)` 决定是否把 Region 放入压缩队列：

```cpp
// src/hotspot/share/gc/g1/g1FullGCPrepareTask.inline.hpp（JDK 25 摘录）
inline bool G1DetermineCompactionQueueClosure::should_compact(G1HeapRegion* hr) const {
  // There is no need to iterate and forward objects in non-movable regions ie.
  // prepare them for compaction.
  if (hr->is_humongous() || hr->has_pinned_objects()) {
    return false;
  }
  size_t live_words = _collector->live_words(hr->hrm_index());
  size_t live_words_threshold = _collector->scope()->region_compaction_threshold();
  // High live ratio region will not be compacted.
  return live_words <= live_words_threshold;
}
```

因此：

- **Humongous Region 和 pinned Region 不参与普通压缩**：前者不动，后者保留原址；存活 Humongous 会被记录 `has_humongous`，空 Humongous 直接释放相邻 Region；
- **存活率高的 Region 不压缩**（普通模式阈值 = 95% 容量）：避免搬移大量存活对象却只能腾出很少空间；
- 符合压缩条件的 Region 分配给多个 worker 的 `G1FullGCCompactionPoint`，作为并行压缩的目标队列。

### Phase 2b: Forward Oops

如果有压缩目标，`phase2b_forward_oops()` 执行的是 `G1FullGCPrepareTask`——JDK 25 中不存在名为 `G1FullGCForwardingTask` 的类，旧文若这样写属于把“转发动作”误当成了任务类名。这一步只**规划并写转发指针**，不复制字节：

```cpp
// src/hotspot/share/gc/g1/g1FullCollector.cpp（JDK 25 摘录）
bool G1FullCollector::phase2b_forward_oops() {
  GCTraceTime(Debug, gc, phases) debug("Phase 2: Prepare parallel compaction", scope()->timer());

  G1FullGCPrepareTask task(this);
  run_task(&task);

  return task.has_free_compaction_targets();
}
```

`G1FullGCPrepareTask::work()` 对每个 worker 的 `G1FullGCCompactionPoint` 调 `prepare_for_compaction()`，用 `G1CalculatePointersClosure` 遍历该 worker 队列里的 Region；遇到存活对象时由 `G1PrepareCompactLiveClosure` 调 `compaction_point->forward(obj, size)`：

- `object_will_fit(dest, obj)` 判断当前目标 Region 的 `_compaction_top` 剩余空间是否够放；
- 不够则 `switch_region()` 取下一条 Region，并推进 `_compaction_top`；
- 够则在目标地址写 forwarding pointer，返回新地址。**真正的内存拷贝发生在 Phase 4 的 `G1FullGCCompactTask`**，所以 Phase 2b 只改 mark word、改 `_compaction_top`，速度很快；
- 转发时若对象旧 mark word 不是“纯转发”能表达的内容（例如带 identity hash 或自膨胀/偏向锁痕迹），会把旧 mark word 压入该 compaction point 关联的 `PreservedMarks` 栈，等待恢复。

`G1FullGCCompactionPoint` 就是“一段可写的目标 Region 序列 + 一个游标”：核心字段是 `_current_region`、`_compaction_top`、`_compaction_regions` 与 `_compaction_region_iterator`，并持有一条 `PreservedMarks` 栈。每个 worker 一个 point，各自持有自己的目标 Region 队列与 preserved 栈；`_serial_compaction_point` 与 `_humongous_compaction_point` 则共享 worker 0 的 preserved 栈。Phase 2b 返回的 `has_free_compaction_targets` 表示某个 worker 的队列里 `current_region() != regions()->last()`，也就是并行转发阶段结束时还有“空目标 Region”可用——它直接决定 Phase 2c 是否需要把队列尾部截出来做串行压缩。

### Phase 2c / 2d: Serial and Humongous Compaction

- `phase2c_prepare_serial_compaction()`：当 `do_maximal_compaction` 为 true，或并行转发后已经没有空闲目标 Region（`!has_free_compaction_targets`）时，选定队列尾部的部分 Region 由**串行 compaction point** 再压缩，确保 Full GC 结束后至少留下可用空间（避免刚结束又立刻分配失败）；
- `phase2d_prepare_humongous_compaction()`：仅在 **maximal compaction + 堆中存在存活 Humongous + serial compaction point 有 Region** 时执行。它把 serial compaction 目标之后的空闲 Region 作为 `humongous_compaction_point`，对未 pinned 的 Humongous 起始 Region 调用 `forward_humongous()` 安排搬移，使最终手段下也能整理 Humongous 占用的连续 Region；pinned Humongous 仍不移动。

## Phase 3: Adjust Pointers

`phase3_adjust_pointers()` 使用 `G1FullGCAdjustTask` 并行遍历所有存活对象：

- 对象内引用（oop 字段、数组元素、Klass 元数据指针）通过 forwarding pointer 转换为新地址；
- 更新外部根（线程栈、JNI handle、CodeCache、ClassLoaderData 等）；
- 修正 derived pointers（`derived_pointer_table`）；
- 使所有指针都指向 Phase 2/4 规划的新位置。

## Phase 4: Compact Heap

`phase4_do_compaction()` 才是真正搬字节的阶段：

1. `G1FullGCCompactTask` 并行处理每个 worker 的 compaction queue。对队列中每个 `Compacting` Region，`compact_region()` 用 `hr->apply_to_marked_objects(mark_bitmap, &compact)` 按地址顺序扫描 mark bitmap；`G1CompactRegionClosure::apply()` 只对 `FullGCForwarding::is_forwarded(obj)` 为真的对象执行复制，`copy_object_to_new_location()` 用 `Copy::aligned_conjoint_words()` 把对象整体拷到 Phase 2b 计划的新地址，再 `init_mark()` 清成普通对象头（不再保留转发指针），并把旧位置的 mark bit 清掉；扫描结束后 `hr->reset_compacted_after_full_gc(compaction_top)` 把 Region 的 top 收到目标游标位置；
2. `serial_compaction()` 遍历 `serial_compaction_point`，把 Phase 2c 截断出来的尾部 Region 串行压完；
3. 如果存在 Humongous 搬移，`humongous_compaction()` 遍历 `_humongous_compaction_regions`，调 `compact_humongous_obj()`：从源 Region 的起始 Humongous 对象拿到 forwarding 后的目标地址，清源 mark bitmap、复制整个对象、`set_humongous_metadata()` 重设目标各连续 Region 的 humongous 元数据，再用 `free_non_overlapping_regions()` 把源/目标不重叠的旧 Region 释放；重叠部分不能整块释放，因为目标对象可能正在使用其中一些 Region；
4. 复制过程中对象的旧 mark word 已经进入 preserved 栈，Phase 4 不改写它，留给 `complete_collection()` 统一还原。

## Preserved Marks and Mark Word Restoration

Full GC 与并发标记最大的不同之一，是它必须在 mark word 里写 forwarding pointer：Phase 2b 把 `oop` 的 mark word 换成“新地址 + 转发标记”，Phase 3 才能沿引用一步跳到新位置。但 mark word 同时还是 Java 对象的身份信息载体——identity hash、偏向锁/自膨胀锁、GC 年龄位都挤在里面。如果直接把 mark word 全当转发指针覆盖，压缩结束后这些信息就丢了。

G1 的解法是 `PreservedMarks`：每个 worker 的 compaction point 持有一条 `PreservedMarks` 栈，栈元素 `PreservedMark` 保存对象指针 `_o` 与旧 mark word `_m`。`forward()` 在写 forwarding pointer 前调 `push_if_necessary(obj, old_mark)`，只有 mark word 里含无法由“新对象头”重新推导的信息时才入栈（例如已有 identity hash 的对象）；`restore()` 在压缩完成后把旧 mark word 写回新地址上的对象。`PreservedMarksSet` 是 per-worker 的 `_stacks`，`G1FullCollector` 以 `_preserved_marks_set(true)` 在 C heap 上初始化 `_num_workers` 条栈，并通过 `set_preserved_stack()` 把 worker 0 的栈同时交给 `_serial_compaction_point` 与 `_humongous_compaction_point`。

```cpp
// src/hotspot/share/gc/shared/preservedMarks.hpp（JDK 25 摘录，节选）
class PreservedMark {
 private:
  oop _o;
  markWord _m;
};

class PreservedMarks {
private:
  typedef Stack<PreservedMark, mtGC> PreservedMarkStack;

  PreservedMarkStack _stack;
public:
  inline void push_if_necessary(oop obj, markWord m);
  void restore();
  static void adjust_preserved_mark(PreservedMark* elem);
  void adjust_during_full_gc();
  void restore_and_increment(volatile size_t* const _total_size_addr);
};
```

还原分两步而不是一步，原因是 Phase 4 会移动对象：**Phase 3 的 `G1FullGCAdjustTask::work()` 在调整弱根和普通引用之前，先对每个 worker 的 `preserved_stack()` 调用 `adjust_during_full_gc()`**，其中 `adjust_preserved_mark()` 检查栈里保存的旧 `_o` 是否已被转发（`FullGCForwarding::is_forwarded`），是则改用 `forwardee()` 更新为压缩后的新地址；随后 `complete_collection()` 调用 `_preserved_marks_set.restore(workers)`，用 `RestorePreservedMarksTask` 并行对每条栈执行 `restore()`，逐个 `PreservedMark::set_mark()` 把旧 mark word 写回新对象，最后 `reclaim()` 释放栈内存。若跳过 Phase 3 的 adjust 直接 restore，就会把 mark word 写进已经被释放或即将被覆盖的旧地址。

## Phase 5 and Complete Collection

`phase5_reset_metadata()` 执行 `G1FullGCResetMetadataTask`。这里的职责常被误会成“把压缩过的 Region 恢复成可分配”——压缩目标 Region 的 top/end 早已由 Phase 4 的 `reset_compacted_after_full_gc()` 重置；Phase 5 真正处理的是**没被搬走的 `SkipCompacting` Region 与所有 Region 的辅助元数据**：

- 对不是 compaction target 的 Region，断言它必为 `SkipCompacting`（`Free` Region 都应当是压缩目标）；若 `needs_scrubbing_during_full_gc()` 为真，`scrub_skip_compacting_region()` 沿 mark bitmap 扫描，把连续的死亡对象区间用 `fill_range_with_dead_objects()` 填成 filler 对象并更新 BOT（年轻代 Region 还要为存活对象更新 BOT），然后 `reset_skip_compacting_after_full_gc()` 完成该 Region 的收尾；
- 对每个 Region，非 Humongous 的调用 `uninstall_cset_group()`，并统一 `reset_region_metadata()`：清空 `rem_set()` 与 card table。因为 Full GC 之后旧 RSet 与 card table 都不再可信，后续写屏障和重建会重新积累；
- 日志里的 `Reset Metadata` 就是这个阶段；它并不负责重新标记 Humongous/archived 状态，那些状态在压缩和搬移时已经由对应任务维护。

`complete_collection()` 在 `collect()` 之后调用：

1. `restore_marks()`：`PreservedMarksSet::restore()` 并行还原 mark word（地址修正已在 Phase 3 的 `G1FullGCAdjustTask` 完成），并 `reclaim()` 释放 preserved 栈；
2. `update_derived_pointers()`：完成 derived pointer 表更新；
3. `ClassLoaderDataGraph::clear_claimed_marks()`；
4. `concurrent_mark()->clear_bitmap(workers)`：清空 mark bitmap；
5. `prepare_for_mutator_after_full_collection()`、`resize_all_tlabs()`；
6. 清理年轻代 CSet 状态、记录 Full GC 统计、`gc_epilogue(true)`；
7. 如果 `allocation_word_size > 0`，尝试满足引发 Full GC 的那次分配。

## Logging and Diagnostics

```bash
# 查看 Full GC 的触发原因与整体耗时
-Xlog:gc*=info

# 查看 Phase 1 ~ Phase 5 每个阶段的耗时、Region 判定与压缩信息
-Xlog:gc+phases=debug

# 查看压缩队列、引用处理与 marking 细节
-Xlog:gc+marking=debug,gc+ref=debug

# 观察分配失败、扩容尝试与 GC Overhead Limit
-Xlog:gc+ergo+heap=debug,gc+ergo=debug

# Full GC 频发时先看堆直方图和 Region 分布
jcmd <pid> GC.class_histogram
jcmd <pid> GC.heap_info
```

常见 Full GC 原因与排查：

| 触发原因日志 | 本质 | 排查方向 |
| :--- | :--- | :--- |
| `GCCause: G1 Compaction Pause`（分配失败） | 年轻代/老年代/Humongous 都无法分配，且扩容失败 | 堆是否太小、是否存在分配尖峰、Humongous 过多；检查 `gc+ergo+heap` 扩容日志 |
| `GCCause: G1 Evacuation Pause` 后紧跟 Full GC / `to-space exhausted` | Evacuation Failure：复制目标不足或 pinned | 检查 CSet 大小、`G1ReservePercent`、老年代占用、pinned Region |
| `GCCause: System.gc()` | 显式调用 | 检查是否应设置 `-XX:+DisableExplicitGC` 或迁移调用方 |
| `GCCause: Metadata GC Threshold` | Metaspace 分配失败 | 检查 Metaspace 大小、类加载泄漏 |
| 连续两次 Full GC 日志（普通 → maximal） | 第一次 Full GC 后仍无法分配，进入 maximal compaction + 清软引用 | 说明堆确实接近耗尽或存在大对象/碎片；看 `Attempting maximal full compaction clearing soft references` |

## Tuning Notes

- **Full GC 频发不是暂停时间问题**：先增大堆或降低分配速率，`MaxGCPauseMillis` 调小反而会让 Mixed/Young 更保守，可能推高 Full GC 概率；
- **`MarkSweepDeadRatio`（默认 5）**：决定普通 Full GC 跳过多少高存活率 Region 的压缩；一般不建议修改，调大可以少搬对象但会留下更多碎片；
- **Humongous 对象**：普通 Full GC 不移动 Humongous，只有 maximal compaction 的 `phase2d` 才会整理；大对象频繁创建/丢弃会造成 Region 碎片和 Full GC，优先从应用侧复用缓冲区；
- **Full GC 后老年代仍然很高**：可能是 Live 对象多（内存泄漏或缓存无上限），而不是 GC 参数问题；用 `GC.class_histogram`/`jmap` 确认。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)
- [G1 Mixed GC](/docs/CS/Java/JDK/JVM/GC/G1/MixedGC.md)
- [G1 Concurrent Marking](/docs/CS/Java/JDK/JVM/GC/G1/ConcurrentMarking.md)
- [G1 Humongous](/docs/CS/Java/JDK/JVM/GC/G1/Humongous.md)
- [G1 Reference Processing](/docs/CS/Java/JDK/JVM/GC/G1/ReferenceProcessing.md)

## References

1. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
2. [Oracle HotSpot Virtual Machine Garbage Collection Tuning Guide - Garbage-First Collector](https://docs.oracle.com/en/java/javase/11/gctuning/garbage-first-garbage-collector.html)
3. [G1: One Garbage Collector To Rule Them All](https://www.infoq.com/articles/G1-One-Garbage-Collector-To-Rule-Them-All/)