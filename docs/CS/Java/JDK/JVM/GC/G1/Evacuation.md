## Introduction

G1 的 Young GC 与 Mixed GC 在实现上是同一套 **Evacuation（转移）** 流程，区别只在 CSet 的组成：

- **Young GC**：CSet = 全部 Eden Region + 本次要晋升/复制的 Survivor Region；
- **Mixed GC**：CSet = 年轻代 Region + 从 Old 候选里选出的部分 Region（可能含 optional Region）；
- **Full GC**：不使用 Evacuation，而是整堆 Mark-Compact（见 [Full GC](/docs/CS/Java/JDK/JVM/GC/G1/FullGC.md)）。

Evacuation 全程 STW：暂停内把 CSet 中存活对象复制到空闲 Region（Survivor 或 Old），把 CSet 中已死对象丢弃，从而一次性回收整批 Region。它是 G1 停顿时间的主要来源，也是“复制式收集器”区别于“标记-清除/标记-整理”的地方。

<div style="text-align: center;">

![G1 Evacuation 流程](./img/g1-evacuation-flow-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 Evacuation 流程：左侧是暂停前准备（确定 CSet、根集合、GC 分配 Region）；中间是并行 worker 的 `do_oop_work` 分支与 `copy_to_survivor_space` 的 PLAB 快速路径；右侧是转发指针写回与失败处理（forward-to-self、pinned、retained）。</p>

## Pre-Evacuation Pipeline

JDK 25 中一次 Young/Mixed 暂停由 `G1YoungCollector::collect()` 驱动，主干顺序如下：

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录，主干）
wait_for_root_region_scanning();

policy()->record_young_collection_start();
pre_evacuate_collection_set(jtm.evacuation_info());

G1ParScanThreadStateSet per_thread_states(_g1h, workers()->active_workers(),
                                          collection_set(), &_evac_failure_regions);
bool may_do_optional_evacuation = collection_set()->num_optional_regions() != 0;
evacuate_initial_collection_set(&per_thread_states, may_do_optional_evacuation);
if (may_do_optional_evacuation) {
  evacuate_optional_collection_set(&per_thread_states);
}
post_evacuate_collection_set(jtm.evacuation_info(), &per_thread_states);
policy()->record_young_collection_end(_concurrent_operation_is_full_mark, evacuation_alloc_failed());
```

### 1. Wait for Root Region Scan

`wait_for_root_region_scanning()` 等待并发标记的 root regions 扫描结束。原因：root regions 中包含将要被转移的对象，必须保证所有 root region 的引用都已被并发标记处理过，否则可能在转移后出现标记遗漏。

### 2. Pre-Evacuate Batching

`pre_evacuate_collection_set()` 顺序做这些事：

1. `G1PreEvacuateCollectionSetBatchTask`：flush 线程本地队列与统计数据（包括 JNI pin count cache）、更新 RSet tracking 等；
2. `calculate_collection_set(evacuation_info, policy()->max_pause_time_ms())`：释放 mutator 分配 Region（它们也可能被选入 CSet），调用 `collection_set()->finalize_initial_collection_set()` 计算本次 CSet —— 先 `finalize_young_part()`，再用剩余时间预算 `finalize_old_part()`；
3. 如果是 Concurrent Start 暂停，调用 `concurrent_mark()->pre_concurrent_start()`：重置标记状态、记录 TAMS、激活 SATB 队列；
4. `ref_processor_stw()->start_discovery(false)`：开启 STW 引用处理发现；
5. `_evac_failure_regions.pre_collection(max_num_regions)` 与 `gc_prologue(false)`；
6. `allocator()->init_gc_alloc_regions()`：为本次 GC 准备目标 Region（Survivor / Old）；
7. `rem_set()->prepare_for_scan_heap_roots()`、`prepare_group_cardsets_for_scan()`：初始化要扫描的 RSet / CardSet；
8. `G1PrepareEvacuationTask`：遍历 Region，准备 evacuation failure 记录、Humongous 候选（eager reclaim）与 region attribute table；
9. 清理 derived pointers 并 arm allocation failure injector（测试用）。

### 3. CSet Budget and Young/Old Composition

`G1CollectionSet::finalize_initial_collection_set()` 的两段式预算：

- `finalize_young_part()` 用 **整个 CSet 的目标暂停时间** 估算 `pending cards + card_rs_length` 的固定开销与 Eden Region 的复制成本，剩余时间才留给 Old；
- `finalize_old_part()` 只在 `in_mixed_phase()` 时把 marking candidates 加入；按 efficiency 从高到低，至少选 `calc_min_old_cset_length()` 个 Old Region 保进度，至多 `calc_max_old_cset_length()`（由 `G1OldCSetRegionThresholdPercent` 限制）；超过预算但仍在剩余时间内的候选放入 optional CSet；
- retained Region 也可能被选入 Old CSet（见 [Mixed GC](/docs/CS/Java/JDK/JVM/GC/G1/MixedGC.md)）。

## Root Scanning and Closure

暂停开始后的转移由 `G1EvacuateRegionsTask`（并行 worker + 任务队列）完成。初始任务来自各类根：

- 线程栈与寄存器中的 oop（`Threads::oops_do`）；
- JNI handles、全局引用、对象监视器；
- 系统类加载器、ClassLoaderData 中的类与静态字段；
- CodeCache / nmethod 中的 oop、`G1CodeRootSet`；
- SATB 队列中尚未处理的旧引用；
- 本次 CSet 之前选出的候选 Region / optional Region 的根（`enqueue_candidates_as_root_regions()`）。

每个 worker 的 `G1ParScanThreadState` 持有一个 `G1ScannerTasksQueue` 与 PLAB 分配器。引用处理的核心闭包是 `G1ParCopyClosure<barrier, should_mark>::do_oop_work`：

```cpp
// src/hotspot/share/gc/g1/g1OopClosures.inline.hpp（JDK 25 摘录）
template <G1Barrier barrier, bool should_mark>
template <class T>
void G1ParCopyClosure<barrier, should_mark>::do_oop_work(T* p) {
  T heap_oop = RawAccess<>::oop_load(p);
  if (CompressedOops::is_null(heap_oop)) {
    return;
  }
  oop obj = CompressedOops::decode_not_null(heap_oop);

  const G1HeapRegionAttr state = _g1h->region_attr(obj);
  if (state.is_in_cset()) {
    oop forwardee;
    markWord m = obj->mark();
    if (m.is_forwarded()) {
      forwardee = obj->forwardee(m);
    } else {
      forwardee = _par_scan_state->copy_to_survivor_space(state, obj, m);
    }
    assert(forwardee != nullptr, "forwardee should not be null");
    RawAccess<IS_NOT_NULL>::oop_store(p, forwardee);

    if (barrier == G1BarrierCLD) {
      do_cld_barrier(forwardee);
    }
  } else {
    if (state.is_humongous_candidate()) {
      _g1h->set_humongous_is_live(obj);
    } else if ((barrier != G1BarrierNoOptRoots) && state.is_optional()) {
      _par_scan_state->remember_root_into_optional_region(p);
    }
    if (should_mark) {
      mark_object(obj);
    }
  }
  trim_queue_partially();
}
```

三种分支对应三种语义：

1. **对象在 CSet 中**：读对象头的 mark word：
   - 已经转发（`m.is_forwarded()`）：说明别的 worker 已复制它，直接读 `obj->forwardee(m)` 得到新地址；
   - 尚未转发：调用 `copy_to_survivor_space()` 复制并安装 forwarding pointer；
   - 把新地址写回引用槽 `p`，并视情况执行 CLD barrier；
2. **对象不在 CSet 中**：
   - 是 Humongous 候选：标记 `humongous_is_live`，供并发/清理阶段判断是否可回收；
   - 是 optional Region 对象：记录到 optional region 的根集合；
   - `should_mark`（根扫描）时在 bitmap 中标记对象（供后续可选转移/并发引用处理）；
3. **收尾**：`trim_queue_partially()` 在扫描引用时顺便处理本地队列，避免待处理任务无限堆积。

## Parallel Evacuation Task and Work Distribution

`G1YoungCollector::evacuate_initial_collection_set()` 建立 `G1RootProcessor`，然后以 `G1EvacuateRegionsTask` 在所有 active worker 上并行执行；`G1EvacuateRegionsBaseTask::work()` 是每个 worker 的统一入口：

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录，节选）
void work(uint worker_id) {
  start_work(worker_id);

  {
    ResourceMark rm;

    G1ParScanThreadState* pss = _per_thread_states->state_for_worker(worker_id);
    pss->set_ref_discoverer(_g1h->ref_processor_stw());

    if (!Atomic::cmpxchg(&_pinned_regions_recorded, false, true)) {
      record_pinned_regions(pss, worker_id);
    }
    scan_roots(pss, worker_id);
    evacuate_live_objects(pss, worker_id);
  }

  end_work(worker_id);
}
```

这里有四个关键设计：

- **每个 worker 一个 `G1ParScanThreadState`**：内含本 worker 的 `G1ScannerTasksQueue`、PLAB 分配器、`AgeTable`、本地 tenuring threshold、`PartialArraySplitter`、NUMA 分配统计、evacuation failure 记录与 `G1OopStarChunkedList` 等。worker 之间只通过任务队列、转发指针 CAS 与共享 RSet/统计交互，大部分热路径无锁。
- **pinned Region 必须先登记**：`record_pinned_regions()` 遍历 CSet，把所有 `has_pinned_objects()` 的 Region 调 `record_evacuation_failed_region(r, worker_id, true)`。原因是 JNI critical 区域可能只被 native 代码持有，没有任何 Java 引用会触发 `G1ParCopyClosure` 的 pinned 分支；如果只靠引用遇到对象时再登记，就会漏掉整个 Region。`Atomic::cmpxchg(&_pinned_regions_recorded, false, true)` 保证只有一个 worker 做这件事。
- **`scan_roots` 按任务类型不同**：初始疏散任务的 `G1EvacuateRegionsTask::scan_roots()` 依次调用 `_root_processor->evacuate_roots()`、`rem_set()->scan_heap_roots(pss, worker_id, ScanHR, ObjCopy, has_optional)` 与 `scan_collection_set_code_roots(pss, worker_id, CodeRoots, ObjCopy)`；传入 `ObjCopy`/`OptObjCopy` 作为 trim 阶段名，是为了让 RSet/code root 扫描中顺手做的对象复制时间被正确扣除并计入复制阶段（见 [Telemetry](/docs/CS/Java/JDK/JVM/GC/G1/Telemetry.md) 的 trim-time 转移）。
- **optional 任务重扫范围更小**：`G1EvacuateOptionalRegionsTask::scan_roots()` 不建 `G1RootProcessor`，只扫描 heap roots、CSet code roots 与 optional roots，全部使用 `OptScanHR / OptCodeRoots / OptObjCopy` 独立记时，避免 optional 尝试污染 initial 段的统计。传入 `remember_already_scanned_cards=true` 的效果是：这次扫描过的卡写回 `g1_scanned_card_val` 而不是 `clean_card_val`，相关 Region 被记入 `_all_dirty_regions`，在 GC 收尾时统一清理；若本次只跑了 initial pass，则卡在 initial 扫描时已清成 `clean_card_val`，不会进入该清理集合。

<div style="text-align: center;">

![G1 Evacuation 并行任务分发](./img/g1-evacuation-task-queue-sketch.svg)

</div>

<p style="text-align: center;">图 2. 并行疏散任务分发：上方是每个 worker 的本地队列、overflow stack 与 `ScannerTask` 三类分流（`oop*`、`narrowOop*`、`PartialArrayState*`）；中部是队列空后从其他 worker 窃取任务与 `TaskTerminator` 的空投票终止；下方是大对象数组复制后按 chunk 切分、由当前 worker 处理初始段、其他 worker 原子 claim 后续段的流程。</p>

### ScannerTask: Reference Slots as Work Items

疏散队列里流动的不是“待复制的对象”，而是**引用槽地址**：worker 扫描一个对象时，把它的每个引用字段地址压入本地队列；真正处理任务时再去读字段当前指向的对象并决定是否复制。JDK 25 把这些工作项统一成带 2 bit 标签的 `ScannerTask`：

```cpp
// src/hotspot/share/gc/shared/taskqueue.hpp（JDK 25 摘录，节选）
class ScannerTask {
  void* _p;
  static const uintptr_t OopTag = 0;
  static const uintptr_t NarrowOopTag = 1;
  static const uintptr_t PartialArrayTag = 2;
  static const uintptr_t TagSize = 2;
  static const uintptr_t TagAlignment = 1 << TagSize;
  static const uintptr_t TagMask = TagAlignment - 1;
  // ...
};
```

三种任务分别对应：普通 `oop*` 字段、压缩指针 `narrowOop*` 字段、以及大对象数组的 `PartialArrayState*` 分片状态。队列类型是 `OverflowTaskQueue<ScannerTask, mtGC>`：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.hpp（JDK 25 摘录）
typedef OverflowTaskQueue<ScannerTask, mtGC>           G1ScannerTasksQueue;
typedef GenericTaskQueueSet<G1ScannerTasksQueue, mtGC> G1ScannerTasksQueueSet;
```

`OverflowTaskQueue` 在本地队列满时把任务溢出到 overflow stack，因此“扫描对象时产生新引用”不会因为队列容量不足而阻塞。`G1ParScanThreadState::trim_queue_to_threshold()` 的消费顺序是**先排空 overflow，再弹本地队列**：

```cpp
// src/hotspot/share/gc/g1/g1ParScanThreadState.cpp（JDK 25 摘录）
void G1ParScanThreadState::trim_queue_to_threshold(uint threshold) {
  ScannerTask task;
  do {
    while (_task_queue->pop_overflow(task)) {
      if (!_task_queue->try_push_to_taskqueue(task)) {
        dispatch_task(task, false);
      }
    }
    while (_task_queue->pop_local(task, threshold)) {
      dispatch_task(task, false);
    }
  } while (!_task_queue->overflow_empty());
}
```

`trim_queue()` 以 `threshold = 0` 完全排空；`trim_queue_partially()` 只在“overflow 非空或本地队列长度超过上阈值”时触发，排到 `_stack_trim_lower_threshold` 为止。两个阈值由 `GCDrainStackTargetSize` 导出（上阈值 `GCDrainStackTargetSize * 2 + 1`，下阈值 `GCDrainStackTargetSize`）。这样扫描过程既不会让本地栈无限增长，也不会每发现一个引用就立刻深度优先地追下去，而是在“广度排队”和“及时消化”之间保持节奏。

`dispatch_task()` 对引用槽任务调用 `do_oop_evac()`：读取字段对象、**重新检查 `region_attr(obj)`**（RSet 扫描允许同一张卡被多个 worker 重复 claim，发现的任务可能已不在 CSet，源码注释明确把这种竞争视为 benign race），再根据 mark word 是否已转发决定读 `forwardee` 还是调用 `do_copy_to_survivor_space()`，把新地址写回槽位并执行 `write_ref_field_post()`。

### Work Stealing and Termination

`G1ParEvacuateFollowersClosure::do_void()` 是每个 worker 在根/RSet 扫描之后的主循环：

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录，节选）
void do_void() {
  EventGCPhaseParallel event;
  G1ParScanThreadState* const pss = par_scan_state();
  pss->trim_queue();
  event.commit(GCId::current(), pss->worker_id(), G1GCPhaseTimes::phase_name(_phase));
  do {
    EventGCPhaseParallel event;
    pss->steal_and_trim_queue(queues());
    event.commit(GCId::current(), pss->worker_id(), G1GCPhaseTimes::phase_name(_phase));
  } while (!offer_termination());
}
```

- **先处理自己的队列**：`trim_queue()` 把根扫描与 RSet 扫描压入的本地任务全部消化；
- **偷任务**：`steal_and_trim_queue()` 反复调用 `task_queues->steal(_worker_id, stolen_task)`；每偷到一个任务就 `dispatch_task(stolen_task, true)`，并 `trim_queue()` 消化处理它新产生的本地任务，直到没有可偷任务。`stolen` 标志会让部分数组任务走不同策略（偷来的分片处理完后由本 worker 继续处理下一个分片，避免把任务放回原队列）；
- **终止协议**：偷不到任务后调用 `offer_termination()`，底层是 `TaskTerminator`（用 `num_workers` 与 `G1ScannerTasksQueueSet` 构造）。只有所有 worker 都表示“我空了”且队列集合确实为空，终止才成立；如果其他 worker 中途又推入任务，终止计数会被重置。`offer_termination()` 自己单独计时并提交一个 `GCPhaseParallel` 事件（阶段名 `Termination`），`evacuate_live_objects()` 再从 `ObjCopy` 总时间里减去 `term_time`、单独记录 `Termination` 与 `term_attempts`，因此 `gc+phases` 里 `Object Copy` 与 `Termination` 不会重复计入等待时间。

### Large Object Arrays as Split Tasks

大对象数组是并行疏散的典型拖尾源：一个存活的大数组被复制到目标 Region 后，扫描它的每个元素引用如果全由同一个 worker 做，其他 worker 只能干等。`G1ParScanThreadState::start_partial_objarray()` 在复制完成后调用 `PartialArraySplitter::start(_task_queue, nullptr, to_array, array_length)`：

- 数组长度不超过 chunk 大小时，`start()` 返回整个长度，当前 worker 直接扫描完，不产生额外任务；
- 超过 chunk 大小时，分配一个 `PartialArrayState`（保存 `_source`、`_destination`、`_length` 与原子 `_index`，并用引用计数管理生命周期），按 `ParGCArrayScanChunk` 把后续区间包装成 `PartialArrayTag` 的 `ScannerTask` 压入队列，当前 worker 只扫描初始 chunk；
- 其他 worker 可以偷到这些分片任务，通过 `PartialArrayState::index_addr()` 上的原子加来 claim 下一个连续区间；`PartialArrayTaskStepper` 决定是否继续投放新的分片任务，避免队列被一个大数组一次性塞满；
- `PartialArrayStateManager` 为每个 worker 提供带 free-list 的 allocator，且 state 从 arena 分配；如果并发标记中止或暂停提前结束，可以直接丢弃队列并按 arena 整体回收，不必遍历队列逐个减引用计数。

因此大数组的引用扫描从“复制它的 worker 独自完成”变成“可被多 worker 并行消费的分片任务”，同时不会像并发标记的 continuation 那样在每个 `do_marking_step` 之间反复中断单个 worker。

## Copy and PLAB Allocation

`G1ParScanThreadState::do_copy_to_survivor_space(region_attr, old, old_mark)` 负责分配目标空间、复制对象与安装转发指针。核心流程：

```cpp
// src/hotspot/share/gc/g1/g1ParScanThreadState.cpp（JDK 25 摘录，节选）
oop G1ParScanThreadState::do_copy_to_survivor_space(G1HeapRegionAttr const region_attr,
                                                    oop const old,
                                                    markWord const old_mark) {
  // pinned region 中的 typeArray 不能移动，走 evacuation failure 路径
  if (region_attr.is_pinned() && klass->is_typeArray_klass()) {
    return handle_evacuation_failure_par(old, old_mark, klass, region_attr, word_sz, true);
  }

  uint age = 0;
  G1HeapRegionAttr dest_attr = next_region_attr(region_attr, old_mark, age);
  G1HeapRegion* const from_region = _g1h->heap_region_containing(old);
  uint node_index = from_region->node_index();

  HeapWord* obj_ptr = _plab_allocator->plab_allocate(dest_attr, word_sz, node_index);
  if (obj_ptr == nullptr) {
    obj_ptr = allocate_copy_slow(&dest_attr, klass, word_sz, age, node_index);
    if (obj_ptr == nullptr) {
      return handle_evacuation_failure_par(old, old_mark, klass, region_attr, word_sz, false);
    }
  }

  Prefetch::write(obj_ptr, PrefetchCopyIntervalInBytes);
  Copy::aligned_disjoint_words(cast_from_oop<HeapWord*>(old), obj_ptr, word_sz);

  const oop obj = cast_to_oop(obj_ptr);
  const oop forward_ptr = old->forward_to_atomic(obj, old_mark, memory_order_relaxed);
  if (forward_ptr == nullptr) {
    // 本 worker 成功拥有复制结果：更新年龄、PLAB/region 统计、扫描新对象引用
    // ...
    return obj;
  } else {
    _plab_allocator->undo_allocation(dest_attr, obj_ptr, word_sz, node_index);
    return forward_ptr;
  }
}
```

关键点：

- **PLAB（Promotion Local Allocation Buffer）**：每个 worker 在目标 Region（Survivor 或 Old）中申请一块线程私有 PLAB，复制对象时使用 `plab_allocate()` 做 bump-pointer 分配；PLAB 用尽时 `allocate_copy_slow()` 申请新 PLAB 或直接从目标 Region 分配。PLAB 属于线程本地，不需要原子操作，显著减少多 worker 竞争。
- **目标代数由年龄决定**：`next_region_attr(region_attr, old_mark, age)` 读取对象年龄（mark word 的 age 位；若有 displaced mark helper 也从 helper 读）；年轻对象年龄 `< _tenuring_threshold` 时目标仍为 young（Survivor），否则目标为 Old（晋升）。年龄上限为 `markWord::max_age`（15），对应 `MaxTenuringThreshold=15`。
- **复制与转发**：`Copy::aligned_disjoint_words()` 复制对象体；`forward_to_atomic()` 用 CAS 把旧对象的 mark word 改为“已转发 + 新地址”，保证并发 worker 中只有一个成功者（`forward_ptr == nullptr`），其他 worker 的 `undo_allocation()` 归还 PLAB 空间并返回已存在的 forwardee。
- **age 与 Survivor 压力**：成功复制到 young 时 `age++` 并写入 `_age_table`；如果 PLAB 分配失败，`allocate_in_next_plab()` 会尝试直接在 Old 分配（失败时甚至把 `_tenuring_threshold` 降为 0，强制后续对象晋升），这就是 Survivor 压力下的提前晋升机制。
- **新对象引用扫描**：复制完成后 `do_iterate_object(obj, old, klass, region_attr, dest_attr, age)` 立刻扫描新对象的引用，把新发现的引用继续入队（宽度优先遍历对象图；`G1SkipCardEnqueueSetter` 对 young 目标跳过 card enqueue）。

### Why Not Mark-Sweep

G1 的 Evacuation 会把 CSet 中所有存活对象搬到新的 Region。好处是：

- 回收后整个旧 Region 可以一次性变为 Free，没有“先标记再逐个释放”的碎片整理；
- 存活对象在新 Region 中重新紧凑排列（在一个 Region 内部），自然避免 CSet 内部的碎片；
- 年轻代复制成本低（存活率低），因此可以把 Eden 做大而不用扫描全部对象。

代价是：需要额外的空闲 Region 作为复制目标（`G1ReservePercent` 预留）、需要复制大对象/大图，并且复制失败必须有恢复路径。

## Evacuation Failure and Pinning

当目标空间不足或对象被 pin 时，`G1ParScanThreadState::handle_evacuation_failure_par()` 处理：

```cpp
// src/hotspot/share/gc/g1/g1ParScanThreadState.cpp（JDK 25 摘录，节选）
oop G1ParScanThreadState::handle_evacuation_failure_par(oop old, markWord m, Klass* klass,
                                                        G1HeapRegionAttr attr, size_t word_sz,
                                                        bool cause_pinned) {
  assert(_g1h->is_in_cset(old), "Object should be in the CSet");
  oop forward_ptr = old->forward_to_self_atomic(m, memory_order_relaxed);
  if (forward_ptr == nullptr) {
    // forward-to-self 成功：本 worker 拥有该对象
    G1HeapRegion* r = _g1h->heap_region_containing(old);
    record_evacuation_failed_region(r, _worker_id, cause_pinned);
    _g1h->mark_evac_failure_object(_worker_id, old, word_sz);
    _evacuation_failed_info.register_copy_failure(word_sz);
    // ... 扫描该对象引用 ...
    return old;
  } else {
    // 其他 worker 已经复制成功或标记了 self-forward
    return forward_ptr;
  }
}
```

关键语义：

- **forward-to-self**：把旧对象 mark word 标记为“转发到自身”，表示它留在原址；其他 worker 再遇到该对象时会直接得到 `old`，不会重复失败。
- **Region 记录**：`_evac_failure_regions` 记录哪些 Region 发生过 evacuation failure 以及是否由 pin 引起；暂停后通过 post-evacuate cleanup 任务（`G1PostEvacuateCollectionSetCleanupTask1/2`）修复引用、更新 RSet，将 Region 转为 Old 或保留集合。
- **Pinned Region**：JEP 423 下的 pinned Region 中，pin 住的 `typeArray` 必然走 failure 路径（`cause_pinned=true`）；同 Region 其他对象可以部分搬出。全部对象留在原址的 Region 会进入 retained 集合，后续 Mixed GC 继续尝试；连续多次仍被 pin 的 Region 会放弃保留并降级为普通 Old（`G1NumCollectionsKeepPinned` 控制，默认 8，DIAGNOSTIC）。
- **to-space exhausted**：当空闲 Region 无法提供足够的 PLAB / 直接分配空间，且失败积累到无法通过后续步骤容纳时，G1 会在本轮暂停后（或本轮中）升级为 Full GC；日志出现 `to-space exhausted` / `Evacuation Failure`。

## Post-Evacuation Pipeline

`post_evacuate_collection_set()` 按顺序完成收尾：

1. `process_discovered_references(per_thread_states)`：处理 STW 引用发现结果；软/弱/虚/终引用按强度清理，需要保留的 referent 用 `G1STWIsAliveClosure` / `G1KeepAliveClosure` 继续复制；
2. `WeakProcessor::weak_oops_do(...)`：处理 VM 弱引用（如 `OopStorage` 中的弱引用）；
3. `allocator()->release_gc_alloc_regions(evacuation_info)`：回收本次 GC 使用的目标分配 Region，更新统计；
4. `post_evacuate_cleanup_1()`：更新 Card Table / RSet、处理 region attribute table、修正统计；
5. `post_evacuate_cleanup_2()`：处理 evacuation failure 修复、释放已清空 Region、重建 free list 等；
6. 如果本轮是 Concurrent Start，`enqueue_candidates_as_root_regions()` 把候选 Old Region 加入 root regions，供并发标记把它们当作根扫描（不通过普通标记遍历它们）；
7. `_evac_failure_regions.post_collection()`、`rebuild_free_region_list()`、`prepare_for_mutator_after_young_collection()`、`gc_epilogue(false)`；
8. `expand_heap_after_young_collection()`：必要时扩容，降低下一次分配失败概率。

## Optional Regions and Time Budget

Mixed GC 的 CSet 可能包含 **initial** 与 **optional** 两部分：

- `evacuate_initial_collection_set()` 先转移 initial CSet；如果存在 optional Region，worker 在转移过程中记录 optional roots（`remember_root_into_optional_region`），为后续尝试做准备；
- `evacuate_optional_collection_set()` 在 initial 完成后检查剩余暂停时间，如果还来得及，再尝试转移一部分 optional Region；
- 未能在时间内完成的 optional Region 会调用 `abandon_optional_collection` 归还，不产生错误；这保证 Mixed GC 可以在不超时的前提下逐步回收更多 Old Region（如 `G1CollectionSet::finalize_optional_for_evacuation()` 与 `select_optional_collection_set_regions()`）。

## Logging and Tuning

```bash
# 查看每次暂停的类型、耗时、CSet 大小与失败原因
-Xlog:gc+phases=debug,gc+ergo+heap=debug

# 查看 CSet 选择与 optional 区域尝试
-Xlog:gc+cset=debug,gc+ergo+cset=debug

# 查看 evacuation failure / pinned / humongous 统计
-Xlog:gc+phases=debug,gc+remset=trace

# 关键阶段耗时（ObjCopy、ScanHR、MergeRS、ExtRootScan、Evac）
-Xlog:gc+phases=trace
```

调优要点：

1. **先看 CSet 组成**：Mixed GC 中 Old Region 占比过高会把暂停时间推高；检查 `gc+cset` 中 `initial` / `optional` 数量与 `G1MixedGCCountTarget`、`G1OldCSetRegionThresholdPercent`。
2. **Young GC 太频繁**：增大堆或提高 `G1NewSizePercent`/`G1MaxNewSizePercent` 的允许区间（需要解锁实验选项），前提是暂停目标允许；不要用 `-Xmn` 固定死年轻代。
3. **Evacuation Failure / to-space exhausted**：检查 `G1ReservePercent`、堆剩余空间、Humongous 数量和并发周期是否及时启动；这种问题不能靠调 `MaxGCPauseMillis` 解决。
4. **pinned Region 长期存在**：排查 JNI critical 区域是否持有时间过长；`gc+phases` 中的 pinned 统计可以定位问题是否由 pin 引起。
5. **PLAB 浪费**：`gc+phases` 中的 `PLAB` 与复制统计能反映 PLAB 使用效率；过小的堆或过于激进的暂停目标会让 PLAB refill 频繁，导致复制成本上升。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 Barrier](/docs/CS/Java/JDK/JVM/GC/G1/Barrier.md)
- [G1 RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)
- [G1 Mixed GC](/docs/CS/Java/JDK/JVM/GC/G1/MixedGC.md)
- [G1 Full GC](/docs/CS/Java/JDK/JVM/GC/G1/FullGC.md)
- [G1 Humongous](/docs/CS/Java/JDK/JVM/GC/G1/Humongous.md)

## References

1. [JEP 423: Region Pinning for G1](https://openjdk.org/jeps/423)
2. [JEP 475: Late Barrier Expansion for G1](https://openjdk.org/jeps/475)
3. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
4. [G1: One Garbage Collector To Rule Them All](https://www.infoq.com/articles/G1-One-Garbage-Collector-To-Rule-Them-All/)