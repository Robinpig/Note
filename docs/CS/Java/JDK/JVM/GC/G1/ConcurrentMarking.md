## Introduction

G1 的并发标记要同时回答两个问题：

1. **并发期间堆还在变**：Mutator 会新增引用、删除引用，标记线程如何保证不漏标存活对象？
2. **标记结果怎么被后续 Mixed GC 使用**：每个 Region 的存活率、可回收字节与 RSet 重建需求如何得到？

G1 用 **SATB + 单 mark bitmap + TAMS + 任务式并发标记** 回答第一个问题，用 Remark / Cleanup 阶段的 Region liveness 统计与候选构建回答第二个问题。

<div style="text-align: center;">

![G1 并发标记的快照与任务模型](./img/g1-mark-snapshot-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 并发标记的快照与任务模型：上方是一个 Region 的 TAMS 边界——TAMS 以下靠 mark bitmap 记录存活，TAMS 以上的新分配对象隐式存活；中间是任务队列、全局栈与 theft；下方是并发阶段与 Remark 兜底的关系。</p>

## Data Model in JDK 25

过去不少资料按“previous bitmap + next bitmap”讲 G1 并发标记，但 JDK 25 的实现已经简化为**单 mark bitmap** 配合 TAMS 数组：

```cpp
// src/hotspot/share/gc/g1/g1ConcurrentMark.hpp（JDK 25 摘录，节选）
class G1ConcurrentMark : public CHeapObj<mtGC> {
  // ...
  G1CMBitMap              _mark_bitmap;
  HeapWord* volatile*     _top_at_mark_starts;
  G1CMMarkStack           _global_mark_stack; // Grey objects behind global finger
  // ...
  G1CMRootMemRegions      _root_regions;
  uint                    _num_active_tasks;
};
```

| 数据结构 | 含义 |
| :--- | :--- |
| `_mark_bitmap` | 每个 Region 一份位图，记录对象起始地址是否已被标记；不再是 previous / next 双位图 |
| `_top_at_mark_starts[i]` | Region i 的 **TAMS（Top At Mark Start）**：本轮标记开始时该 Region 的 `top()`；TAMS 以下的对象通过 bitmap 判断存活，TAMS 以上新分配的对象默认视为存活（`obj_allocated_since_mark_start()`） |
| `_top_at_rebuild_starts[i]` | RSet rebuild / scrub 使用的边界，标记对象在重建期间是否需要重新扫描以此为准 |
| `G1CMMarkStack` | 全局灰色对象栈，当任务本地队列溢出时接收对象 |
| `G1CMTask` | 每个并发 worker 一个任务，保存本地队列、`_finger`、`_region_limit`、扫描量/引用数配额与统计 |
| `G1CMRootMemRegions` | 需要在并发阶段优先扫描的 root regions（年轻代 Survivor、并发起点时的候选 Region 等） |

TAMS 的核心不变量是：**并发标记开始后新分配的对象不会被本轮标记漏掉，也不需要在 Concurrency Mark 阶段逐个扫描**。但它们的引用若指向 TAMS 以下的白色对象，依然要靠 SATB 写前屏障把旧值入队，避免“看起来是新对象，实际把不可达旧对象变可达”的漏标。

## Start: Concurrent Start Pause and Root Regions

并发周期由一次 **Concurrent Start Young GC** 启动（日志中的 `Pause Young (Concurrent Start)`）。这次暂停里，`G1PreConcurrentStartTask` 做事前准备：

1. 重置标记状态（`ResetMarkingStateTask`）；
2. 对每个 Region 记录 `start_of_mark`，把当前 `top()` 写入 `_top_at_mark_starts[i]`（`NoteStartOfMarkTask`）；
3. 把需要优先扫描的 Region（Survivor Regions、老年代候选 Region 等）加入 root regions；
4. 激活所有线程的 SATB 队列（`satb_mark_queue_set().set_active_all_threads(true, ...)`）；
5. 唤醒并发标记线程 `G1ConcurrentMarkThread`。

并发标记线程启动后，第一阶段是 `phase_scan_root_regions()`：调用 `G1ConcurrentMark::scan_root_regions()` 扫描并清空 root regions，把发现的引用压入任务队列/全局栈。这一步必须在下一次 GC 开始前完成；Young GC 暂停会通过 `wait_for_root_region_scan_finished()` 等待 root region scan 结束，否则正在转移的对象可能尚未被正确标记。

## Concurrent Mark Loop

`phase_mark_loop()` 是并发的核心阶段，内部由 `G1CMTask` 驱动。JDK 25 的 `G1CMTask::do_marking_step(double time_target_ms, bool do_termination, bool is_serial)` 主循环如下：

```cpp
// src/hotspot/share/gc/g1/g1ConcurrentMark.cpp（JDK 25 摘录）
void G1CMTask::do_marking_step(double time_target_ms,
                               bool do_termination,
                               bool is_serial) {
  // ... 计算本次时间预算、设置 closures ...
  drain_satb_buffers();
  drain_local_queue(true);
  drain_global_stack(true);

  do {
    process_current_region(bitmap_closure);
    drain_local_queue(true);
    drain_global_stack(true);
    claim_new_region();
  } while (_curr_region != nullptr && !has_aborted());

  drain_satb_buffers();
  drain_local_queue(false);
  drain_global_stack(false);

  if (do_stealing && !has_aborted()) {
    attempt_stealing();
  }
  if (do_termination && !has_aborted()) {
    attempt_termination(is_serial);
  }
  // ...
}
```

执行步骤如下：

1. **领取 Region**：`claim_new_region()` 通过 CAS 推进全局 `_finger`（或等价的任务区域划分），拿到下一个待处理 Region；设置 `_finger = region->bottom()`、`_region_limit = top_at_mark_start(region)`。`claim_region()` 中的 `Atomic::cmpxchg(&_finger, finger, end)` 保证一个 Region 只会被一个任务领取。
2. **扫描 Region**：`process_current_region()` 使用 `G1CMBitMapClosure` 从 `_finger` 到 `_region_limit` 遍历位图中已标记对象的起点；每个已标记对象交给 `G1CMOopClosure` 扫描其引用，把可达的白色对象标记为灰色并放入本地队列/全局栈。
3. **处理本地队列与全局栈**：`drain_local_queue` 处理本任务队列；`drain_global_stack` 从全局栈切分一段到本地队列；`drain_satb_buffers` 排空 SATB completed buffers，把快照中存活但当前未被标记的对象重新变灰。
4. **协同与偷任务**：当本地队列耗尽时，`attempt_stealing()` 从其他任务队列偷取任务；`attempt_termination()` 在全局任务都耗尽后执行终止协议（保证所有任务看到一致的队列/栈状态，避免过早结束）。
5. **时间/工作量配额**：`_time_target_ms` 来自 `G1ConcMarkStepDurationMillis`（默认 10 ms）；`recalculate_limits()` 根据 `_words_scanned` / `_refs_reached` 控制何时重新调用时钟检查，避免单次 `do_marking_step` 超出预算；耗尽预算时 `has_aborted()` 置位并提前返回，下一轮再继续。

### Task Queues, Stealing and Termination

并发标记的工作项不是裸 `oop`，而是一个**带标签的任务项** `G1TaskQueueEntry`：内部只有一个 `void* _holder`，最低位 `ArraySliceBit = 1` 用来区分“普通对象”与“对象数组分片地址”。堆对象按字对齐，地址最低位恒为 0，所以把分片地址 `| 1` 就能无损携带类型信息，不必额外包一层结构体或分配对象。

```cpp
// src/hotspot/share/gc/g1/g1ConcurrentMark.hpp（JDK 25 摘录，节选）
class G1TaskQueueEntry {
  void* _holder;
  static const uintptr_t ArraySliceBit = 1;
public:
  static G1TaskQueueEntry from_slice(HeapWord* what) { return G1TaskQueueEntry(what); }
  static G1TaskQueueEntry from_oop(oop obj) { return G1TaskQueueEntry(obj); }
  oop obj() const;
  HeapWord* slice() const;
  bool is_oop() const { return !is_array_slice(); }
  bool is_array_slice() const { return ((uintptr_t)_holder & ArraySliceBit) != 0; }
};

typedef GenericTaskQueue<G1TaskQueueEntry, mtGC> G1CMTaskQueue;
typedef GenericTaskQueueSet<G1CMTaskQueue, mtGC> G1CMTaskQueueSet;
```

每个 `G1CMTask` 有一个本地 `G1CMTaskQueue`，所有任务的队列注册进共享的 `G1CMTaskQueueSet`。`GenericTaskQueue` 是固定容量环形队列，提供 `push`、`pop`、`offer`、`take`、`steal` 等原子操作：`push/pop` 给所有者用；当本地队列装不下时，任务会把一批元素 `offer` 到全局 `G1CMMarkStack`，自己随后再从全局栈 `take` 回本地——全局栈是“所有 worker 共享的溢出缓冲区”，不是普通意义上的全局工作队列。

**偷任务**发生在本地队列和全局栈都取不到工作、但标记尚未结束时：空闲 worker 调用队列集合的 `steal`，从其他 worker 的本地队列取走一批任务项。因此任务队列必须是可并发偷取的结构，而不是单线程栈。偷任务的价值在于负载均衡：某个 worker 可能正处理一大棵对象图，其他 worker 提前空闲，偷走一部分灰色对象后可以并行展开。

**终止协议**由 `TaskTerminator` 协调，不能靠“我的队列空了”就直接退出，否则其他 worker 可能刚把一个引用放进全局栈或刚把自己的队列填满，导致漏标。G1 的终止路径遵循经典的 offer / 检查语义：

1. worker 本地队列、全局栈、SATB 队列都取不到工作时，在 terminator 上登记“我准备终止”（原子增加 `offered_termination`）；
2. 只要还有活跃 worker 未登记，就继续自旋/短暂等待，并周期性复查全局栈与其他队列；
3. 所有参与 worker 都登记后，再确认一次全局工作确实为空，才真正返回终止；
4. 如果中途有 worker 偷到了任务或发现新工作，就把终止计数重置，其他 worker 重新进入工作循环。

`do_marking_step()` 里的 `do_termination` 为 false 时（例如周期性让出控制权、回去检查并发周期是否被取消），只做一轮有限预算扫描就返回，不参与终止判定；为 true 时才进入上述协议。Remark 的 `finalize_marking()` 正是用 `do_termination=true` 的串行/并行任务，把并发阶段最后一小段工作收口。

### Large Object Arrays as Continuations

普通对象压栈，扫描时一次性处理；**超大对象数组**如果也整块压栈，会让一个 worker 长时间霸占队列头，栈深度和单步延迟都不可控。G1 用 `G1CMObjArrayProcessor` 把大数组切成固定步长的“分片”，栈里只放**下一次继续扫描的地址（continuation）**，并用 `G1TaskQueueEntry` 的最低位标记它是分片而不是对象：

```cpp
// src/hotspot/share/gc/g1/g1ConcurrentMarkObjArrayProcessor.cpp（JDK 25 摘录，节选）
size_t G1CMObjArrayProcessor::process_array_slice(objArrayOop obj, HeapWord* start_from, size_t remaining) {
  size_t words_to_scan = MIN2(remaining, (size_t)ObjArrayMarkingStride);

  if (remaining > ObjArrayMarkingStride) {
    push_array_slice(start_from + ObjArrayMarkingStride);
  }

  // Then process current area.
  MemRegion mr(start_from, words_to_scan);
  return _task->scan_objArray(obj, mr);
}
```

`process_slice(HeapWord* slice)` 收到一个 continuation 地址后，先反查它所属的 `G1HeapRegion`：普通 Region 用 `r->block_start(slice)`（基于 BOT）找对象起始；Humongous 则直接取 `r->humongous_start_region()->bottom()`，避免大对象跨 Region 时走 BOT。拿到 `objArrayOop` 后计算 `already_scanned = pointer_delta(slice, start_address)`，`remaining = objArray->size() - already_scanned`，再交给 `process_array_slice()` 处理 `min(remaining, ObjArrayMarkingStride)` 个元素并决定是否压入下一个分片。

这套机制有两个直接收益：标记栈的最大深度与数组元素个数解耦；一个巨数组可以在多个 `do_marking_step` 调用之间被逐步处理，worker 仍能按时间预算返回检查循环条件。对象数组分片只在并发标记栈中出现，**Full GC 的 `G1FullGCMarker` 也用同样的 `objarray_stack` 思路**，只是队列类型换成 Full GC 自己的 `TaskQueue`。

### Overflow Mark Stack in Chunks

`G1CMMarkStack` 是一块按 **chunk** 管理的大缓冲区，而不是 `GrowableArray` 或 `std::deque`。每个 chunk 的头部是一个 `next` 指针，后面跟 `1024 - 1` 个 `G1TaskQueueEntry`；chunk 内部按地址递增方向填充，未填满的 chunk 以一个 null 元素作为终止标记。chunk 之间用两个单链表维护：`_chunk_list` 是“当前装有数据”的链表，`_free_list` 是“已分配但空闲”的链表；`_chunks_in_chunk_list` 记录数据链表的长度。

```cpp
// src/hotspot/share/gc/g1/g1ConcurrentMark.hpp（JDK 25 摘录，节选）
static const size_t EntriesPerChunk = 1024 - 1 /* One reference for the next pointer */;

struct TaskQueueEntryChunk {
  TaskQueueEntryChunk* next;
  G1TaskQueueEntry data[EntriesPerChunk];
};
```

内存分配由 `ChunkAllocator` 负责，它用“数组的数组”（buckets）实现可增长数组：首个 bucket 容量是 2 的幂 `_min_capacity`，之后每新增一个 bucket 容量翻倍。这样扩容时不需要搬运已有 chunk，只要追加 bucket 并更新 `_capacity`；`try_expand()` 把容量翻倍，`try_expand_to()` 扩到指定容量。每个 chunk 只浪费一个头部指针，相对 1023 个任务项不到 0.1%。

`ChunkAllocator` 的注释把溢出策略讲得很清楚：

- **并发标记 / finalize_marking 期间**：`_should_grow` 为 false。全局栈溢出时优先**重启标记**——因为重启后可以遍历更少未标记节点，内存利用率更好；溢出路径会尝试扩容，但扩容动作之后仍安排重启标记，扩容失败也只是直接返回并强制重启，最终由 Remark 的 `_restart_for_overflow` 把并发周期重新拉回标记循环；
- **引用处理阶段**：`weak_refs_work()` 会先调用 `set_should_grow()`，`_should_grow` 为 true。此时不能重启标记——引用对象已经按当前位图做过发现和部分处理，重启会破坏已完成的引用状态——所以溢出时必须扩容并继续，扩容失败就是硬错误，而不是“再标一遍”。

这段设计正好呼应 [G1 引用处理](/docs/CS/Java/JDK/JVM/GC/G1/ReferenceProcessing.md)：同一个 `G1CMMarkStack`，在普通标记阶段把溢出当“可以重来的信号”，在引用处理阶段把溢出当“必须兜住的工作量”。

### How SATB Queues Drain During Concurrent Phases

- 每个 Java 线程维护一个 `SATBMarkQueue`；写前屏障把旧引用追加到队列中。
- 当线程本地队列满，或 `G1SATBBufferEnqueueingThresholdPercent`（默认 60）判断过滤后保留比例过高时，线程把 buffer 提交到 `G1SATBMarkQueueSet` 的 completed buffers。
- 并发标记任务在 `do_marking_step()` 开头、循环中以及末尾都会 `drain_satb_buffers()`；队列活跃期间进来的引用被尽快转为灰色对象标记。
- 并发阶段结束后，`set_active_all_threads(false, true)` 关闭 SATB 队列的活跃状态；但仍可能残留 partial buffer，由 Remark 暂停排空。

### Preclean

`phase_mark_loop()` 在 `mark_from_roots()` 之后，如果 `G1UseReferencePrecleaning`（默认 true）开启，会执行 `subphase_preclean()`：单线程、可暂停地预清洁引用对象，把软/弱/虚引用中“显然已死”的引用提前清理、并让存活 referent 入队，从而减少 Remark 的 STW 工作量。Preclean 不是正确性所必需，而是把引用处理成本从 Remark 挪到并发阶段；关闭后 Remark 会更重。

### MMU Delay and Remark

`subphase_delay_to_keep_mmu_before_remark()` 使用 `G1MMUTracker` 判断：如果距离上一次暂停的时间太短、立即进入 Remark 会破坏 MMU（Mutator Utilisation）目标，就延迟进入 Remark，让应用线程多运行一会儿。

`Remark` 是 STW 暂停（`VM_G1PauseRemark` → `G1ConcurrentMark::remark()`），完成以下工作：

1. `finalize_marking()`：唤醒所有 worker 执行最后的 `G1CMTask::do_marking_step(很大的时间预算, do_termination=true, is_serial=false)`，排空本地队列、全局栈和 SATB completed buffers；所有 Java 线程的 partial SATB buffer 也会在 `G1RemarkThreadsClosure` 中 flush；
2. 如果全局栈在并发阶段发生 **overflow**（`has_overflown()`），Remark 不尝试在 STW 内补完，而是设置 `_restart_for_overflow = true`、`reset_marking_for_restart()`，标记线程重新进入并发标记循环；
3. 处理弱引用 / 清理引用（`weak_refs_work()`）、类卸载（`ClassUnloadingWithConcurrentMark` 相关逻辑）、字符串去重等；
4. 执行 `G1UpdateRegionLivenessAndSelectForRebuildTask`：根据每个 Region 的标记字节数与 `incoming_refs` 估算 liveness、把完全空的 Region 放进 cleanup list、选出需要重建 RSet 的 Region；
5. 如果 `needs_remembered_set_rebuild`，调用 `G1CollectionSetChooser::build(...)` 构建旧候选并做 `G1HeapWastePercent` 早期剪枝；同时可能根据当前堆占用调整容量、去提交 Region、更新 Metaspace 大小；
6. 标记状态复位（`reset_at_marking_complete()`），结束本次 Remark。

## Region Liveness and RSet Tracking

并发标记除了回答“对象是否存活”，还要回答两个决定 Mixed GC 的问题：**每个 Old Region 有多少活数据**，以及**哪些 Region 的 RSet 需要重建**。这两件事在 Remark 结束阶段由同一套 liveness 数据驱动。

### Region Statistics During Marking

每个 Region 有一份 `G1RegionMarkStats`，由所有标记任务共同累加：

```cpp
// src/hotspot/share/gc/g1/g1RegionMarkStatsCache.hpp（JDK 25 摘录）
struct G1RegionMarkStats {
  size_t _live_words;
  size_t _incoming_refs;

  void clear() { _live_words = 0; _incoming_refs = 0; }
  void clear_during_overflow() { _incoming_refs = 0; }
};
```

- `_live_words`：TAMS 以下被标记对象的**精确**字节数；每个对象第一次成功标记时累加。
- `_incoming_refs`：标记过程中从其他 Region 指向本 Region 的引用计数（`G1CMTask::deal_with_reference()` 中 `!is_in_same_region(p, obj)` 才 `inc_incoming_refs(obj)`）。它是**近似值**——部分对象不会遍历引用，所以不是精确 RSet 大小，但足以作为“扫描该 Region 需要多少张卡”的预测输入。
- 乐观统计由每个标记任务私有的 `G1RegionMarkStatsCache`（**1024** 项、2 的幂、直接映射）缓存，哈希冲突时将缓存项原子累加到全局数组 `_region_mark_stats[region_idx]`；`flush_all_task_caches()` 在 Remark 结束前把所有 worker 缓存刷回全局数组，避免每个对象都做原子加。
- **溢出时只清 incoming refs**：`clear_during_overflow()` 清空 `_incoming_refs`，保留 `_live_words`——因为重启标记会重新扫描所有引用，而 `live_words` 的累加与标记位图同步，不会重复计数。

### End of Remark: Update Liveness, Reclaim Empty Regions, Pick Rebuild Candidates

`G1ConcurrentMark::remark()` 完成标记和类卸载后，调用 `G1UpdateRegionLivenessAndSelectForRebuildTask` 并行遍历 Region：

1. **Humongous Region**（只看 `StartsHumongous`）：存活条件为 `top_at_mark_start(hr) == hr->bottom()`（标记开始时 Region 尚无对象，之后才分配 → 视为存活）或 `contains_live_object(hr->hrm_index())` 或 `has_pinned_objects()`。死亡则整组 Humongous 立即回收到 free list（`reclaim_empty_humongous_region`，且要求无 pinned 对象）；存活则调用 `tracker->update_humongous_before_rebuild(hr)`，只有“对象是 `typeArray` 且 RSet 尚未 tracked”时才 set `Updating` 并选中 rebuild（为了恢复 typeArray Humongous 的 eager reclaim 能力），并更新 `top_at_rebuild_start`。
2. **Old Region**：调用 `hr->note_end_of_marking(TAMS, live_bytes, incoming_refs)`，其公式如下：

```cpp
// src/hotspot/share/gc/g1/g1HeapRegion.inline.hpp（JDK 25 摘录）
inline void G1HeapRegion::note_end_of_marking(HeapWord* top_at_mark_start,
                                              size_t marked_bytes,
                                              size_t incoming_refs) {
  if (top_at_mark_start != bottom()) {
    _garbage_bytes = byte_size(bottom(), top_at_mark_start) - marked_bytes;
    _incoming_refs = incoming_refs;
  }
  if (needs_scrubbing()) {
    _parsable_bottom = top_at_mark_start;
  }
}
```

`live_bytes = used() - garbage_bytes`（`reclaimable_bytes = capacity() - live_bytes`）。若 `TAMS == bottom()`，说明整个 Region 都在标记开始后分配、全部算活，`garbage_bytes` 保持 0。判定存活的条件是 `live_bytes != 0 || has_pinned_objects()`：
   - 死亡（`live_bytes == 0` 且无 pinned）→ 立即回收进 free list（`reclaim_empty_old_region`），RSet 清空；这就是“并发周期的 Remark 末尾就能直接回收空 Old Region，不需要等到 Mixed GC 搬运”的原因。
   - 存活 → 调用 `G1Policy::remset_tracker()->update_old_before_rebuild(hr)`：当 `live_bytes < G1MixedGCLiveThresholdPercent% × GrainBytes`（默认 85%，`G1CollectionSetChooser::region_occupancy_low_enough_for_evac()` 严格小于）且 RSet 尚未 tracked 时，set 状态 `Updating` 并标记为 selected for rebuild。
3. **统计与门控**：任务返回 `_total_selected_for_rebuild`；只有 `> 0` 时才设置 `_needs_remembered_set_rebuild = true`，并调用 `G1CollectionSetChooser::build()` 构建 Old 候选并行做 `G1HeapWastePercent` 早期剪枝（见下一节）。如果没有选中任何 rebuild Region，Cleanup 会跳过 RSet 更新。

### Three RSet Tracking States

`G1RemSetTrackingPolicy` 决定一个 Region 的 remembered set 是否被维护，以及是否需要重建：

| 状态 | 含义 | 进入条件 |
| :--- | :--- | :--- |
| `Untracked` | 不维护 Card Set，RSet 基本为空 | 新分配的 Old Region（`update_at_allocate` 对 Old 设为 Untracked）；RSet 被清空后 |
| `Updating` | 已选中 rebuild，等待并发 rebuild 重建卡片 | `update_old_before_rebuild` 满足 liveness 阈值且 Untracked；或 typeArray Humongous 需要恢复 eager reclaim 且 Untracked |
| `Complete` | Card Set 完整可用，写屏障持续维护 | 初始状态：Young Region 与 Humongous Region 默认 Complete；并发 rebuild 完成后 `G1UpdateRegionsAfterRebuild` 调用 `update_after_rebuild` 将 Updating → Complete |

补充细节：

- **为什么新 Old Region 从 Untracked 开始**：G1 的默认策略是不为新建的 Old Region 创建卡集（注释原文：*By default, do not create remembered set for new old regions*），避免为大量长期存活、近期不会被回收的 Old Region 维护卡片。之后如果它存活率低、被选为 Mixed 候选，才在 Remark 中进入 Updating 并重建 RSet。
- **rebuild 之后**：`update_after_rebuild()` 对 Old/Humongous 的 Updating → Complete；对于不是 “potential eager reclaim candidate” 的 Humongous，还会清掉整个对象的 Card Set（因为已放弃通过 RSet 精确追踪来回收它，继续维护卡片不划算）。
- **`incoming_refs` 的下游用途**：Mixed GC 计算候选区域 gc efficiency 时，`G1Policy::predict_gc_efficiency()` 把 `hr->incoming_refs()` 当作 RSet 卡片数的近似值，计入 `predict_merge_scan_time()`；它不是判定是否 rebuild 的条件，只影响候选排序与选择。

## Rebuild, Cleanup and Candidate Build

Remark 之后不是立刻开始 Mixed GC，还有两步：

1. **Concurrent Rebuild Remembered Sets and Scrub Regions**：`phase_rebuild_and_scrub()` → `G1ConcurrentMark::rebuild_and_scrub()` → `G1ConcurrentRebuildAndScrub::rebuild_and_scrub()`。对 Remark 选出的稀疏 Region 重建 RSet（清理已经死亡的跨 Region 引用），同时 scrub 已死对象，使 Region 重新可解析；期间仍处于并发阶段。
2. **Cleanup Pause**（`VM_G1PauseCleanup` → `G1ConcurrentMark::cleanup()`）：STW 内更新 RSet tracking 信息（`G1UpdateRegionsAfterRebuild`），然后调用 `G1Policy::record_concurrent_mark_cleanup_end()`：
   - 对 from-marking 候选按 gc efficiency 排序（`sort_marking_by_efficiency()`）；
   - 如果存在候选，`set_in_young_gc_before_mixed(true)`，下一次 Young GC（Prepare Mixed）后进入 Mixed 阶段；
   - 如果没有候选，直接回到 Young-only。

Cleanup 结束后，并发线程还会执行 `phase_clear_cld_claimed_marks()`（清理 `ClassLoaderDataGraph` 的 claim mark）和 `phase_clear_bitmap_for_next_mark()`（`cleanup_for_next_mark()` 清空位图），整个并发周期结束。

## Abort, Overflow and Undo Cycle

并发标记不是不可中断的，JDK 25 中主要异常路径有：

- **Mark stack overflow**：并发阶段 `_global_mark_stack` 溢出时，`mark_loop_needs_restart()` 为 true，`phase_mark_loop()` 在 Remark 后检查溢出并重启并发标记循环，直到完成或再次溢出；Remark 内溢出则触发前述 `_restart_for_overflow`。
- **Full GC / 显式回收打断**：Full GC 开始前会调用 `abort_concurrent_cycle()` 中止当前并发周期并清空位图（`prepare_collection()` 中 `in_concurrent_cycle` 分支）。
- **Humongous 分配/并发启动失败**：如果并发启动失败或标记被中止，`G1ConcurrentMarkThread` 根据状态进入 `concurrent_undo_cycle_do()`：
  1. `flush_all_task_caches()`；
  2. `phase_clear_cld_claimed_marks()`；
  3. `phase_clear_bitmap_for_next_mark()`。
  
  Undo 周期只清理状态和位图，不改变 Region 存活状态；它同样记录一次并发周期结束，供 `G1CollectedHeap::wait_full_mark_finished()` 等调用方等待。

## Metaspace / CodeCache / Reference Hooks

并发标记并非只处理堆对象：

- **CodeCache**：并发标记启动/结束时调用 `G1CollectedHeap::start_codecache_marking_cycle_if_inactive()` 与 `finish_codecache_marking_cycle()`，维护 nmethod 的活跃标记，供后续 CodeCache 清理与 `G1CodeRootSet` 维护使用。
- **ReferenceProcessor**：并发阶段使用 `ref_processor_cm()` 发现引用（discovery）；Remark 通过 `weak_refs_work()` 处理发现的弱引用并把需要保留的 referent 交由 `G1CMKeepAliveAndDrainClosure` 标记；STW Young GC 则使用 `ref_processor_stw()`，两条引用处理路径不能混用。
- **RSet tracking**：`G1RemSetTrackingPolicy` 在标记前后更新 Region 的 `Untracked / Updating / Complete` 状态，决定哪些 Region 需要 RSet rebuild；完整机制见上节 Region Liveness and RSet Tracking。
- **Code Root 与类卸载**：Remark 的 `weak_refs_work()` 之后会执行 `unload_classes_and_code()` 清理类与 nmethod，详见 [G1 Code Root 与类卸载](/docs/CS/Java/JDK/JVM/GC/G1/ClassUnloading.md)。

## Logging and Diagnostics

```bash
# 观察并发标记启动、阶段切换与中止
-Xlog:gc+marking=debug,gc+phases=debug

# 观察每个 Region 的 liveness 信息（需要 trace 级，数据量较大）
-Xlog:gc+liveness=trace

# 观察并发标记任务的扫描量、溢出与终止
-Xlog:gc+task=debug,gc+stats=debug

# 观察 IHOP 决策（何时触发并发启动）
-Xlog:gc+ihop=debug,gc+ergo*=debug

# 查询当前并发周期与 GC 计数
jcmd <pid> GC.heap_info
```

排查并发标记问题的思路：

1. **并发周期启动太频繁**：看 `gc+ihop` 中阈值与实际占用；可能是老年代分配速率预测偏高，或 `-Xmx` 过小、晋升速率过高。
2. **Remark 停顿特别长**：用 `gc+phases` 看 Remark 内部是 `Finalize Marking`、`Weak Refs`、`Class Unloading` 还是 `Select For Rebuild` 占大头；再结合 `gc+ref` 看引用处理量。
3. **并发标记总被中止 / 重启**：看日志中的 `Concurrent Mark Restart for Mark Stack Overflow`、`Concurrent Undo Cycle`、`G1 Humongous Allocation` 等关键字；大量 Humongous 分配会频繁打断并发周期。
4. **Remark 后没有 Mixed GC**：检查 `gc+ergo+cset` 是否提示 `No regions selected from marking` / `No candidates to reclaim`，通常是 `G1MixedGCLiveThresholdPercent` 或 `G1HeapWastePercent` 把候选剪掉了。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 Barrier](/docs/CS/Java/JDK/JVM/GC/G1/Barrier.md)
- [G1 RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)
- [G1 Mixed GC](/docs/CS/Java/JDK/JVM/GC/G1/MixedGC.md)
- [G1 Humongous](/docs/CS/Java/JDK/JVM/GC/G1/Humongous.md)
- [G1 暂停状态机](/docs/CS/Java/JDK/JVM/GC/G1/PauseStateMachine.md)

## References

1. [JEP 475: Late Barrier Expansion for G1](https://openjdk.org/jeps/475)
2. [JEP 522: G1 GC: Improve Throughput by Reducing Synchronization](https://openjdk.org/jeps/522)
3. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
4. [G1: One Garbage Collector To Rule Them All](https://www.infoq.com/articles/G1-One-Garbage-Collector-To-Rule-Them-All/)