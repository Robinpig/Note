## Introduction

写后屏障只做一件很轻的事：发现跨 Region 引用时，把对应的 512 B 卡标脏，再把卡地址塞进线程本地缓冲。真正把“一张脏卡”变成“目标 Region 的 RSet 条目”的，是 **Concurrent Refinement（并发精炼）**。如果把这步全部留给 GC 暂停，暂停就要在有限的 `MaxGCPauseMillis` 里一次性消化自上次 GC 以来积累的所有脏卡；并发精炼的目的，就是在 mutator 运行期间把这批工作做掉，并让下一次 GC 开始时剩下的脏卡数量落在暂停预算可以接受的范围。

这条链路有三层，理解时要分开看：

- **数据平面**：写后屏障 → 线程本地 `G1DirtyCardQueue`（容量 `G1UpdateBufferSize=256`）→ `G1DirtyCardQueueSet`（DCQS）的 completed queue → 精炼线程取 buffer → 清理、排序、调用 `G1RemSet::refine_card_concurrently()` → 目标 Region 的 `G1HeapRegionRemSet::add_reference()`。
- **控制平面**：GC 暂停用本轮卡处理耗时（按脏卡 / 总扫描卡数的比例估算）与 `MergeLB` 脏卡数 → `G1Policy` 算出留给 RSet 更新的 `goal_ms` → `G1ConcurrentRefine` 反推“下一次 GC 前允许多少 pending cards” → primary 线程根据分配速率、脏卡产生速率与单线程精炼速率，决定 wanted 线程数和 mutator 协助阈值。
- **协作平面**：精炼线程加入 `SuspendibleThreadSet`；遇到 safepoint 请求时在卡边界 `yield()`，把没做完的 buffer 放进 paused 列表；下一次取 buffer 前再把上一轮 paused 列表接回 completed queue。

<div style="text-align: center;">

![G1 并发精炼的闭环控制](./img/g1-refinement-loop-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 并发精炼的闭环控制：上方是写后屏障到 RSet 的数据通路；下方是 GC 预算 → pending cards 目标 → 线程需求与 mutator 协助阈值的控制回路；最右侧是 safepoint 下的暂停缓冲与统计出口。</p>

本文只追控制回路与 buffer 处理机制；RSet 的 `G1CardSet` 容器如何按 InlinePtr → ArrayOfCards → Howl → Full 粗化、候选组如何共享 CardSet，见 [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md) 与 [CardSet 内存管理](/docs/CS/Java/JDK/JVM/GC/G1/CardSetMemory.md)；写前 / 写后屏障本身见 [Barrier](/docs/CS/Java/JDK/JVM/GC/G1/Barrier.md)。

## Three Roles and One Feedback Loop

JDK 25 的并发精炼可以概括成三个角色：

| 角色 | 主要对象 | 做什么 | 什么时候退出 / 让出 |
| :--- | :--- | :--- | :--- |
| 生产者 | mutator Java 线程 | 写屏障标脏卡、入线程本地 buffer；buffer 满时提交到 DCQS；超过阈值时自己顺手精炼一个 buffer | 线程退出或 GC 前 flush |
| 中转站 | `G1DirtyCardQueueSet` | 维护 `_completed` 无锁队列、`_paused` 暂停列表、`_num_cards` 与 `_mutator_refinement_threshold` | 不主动消费；由精炼线程或 mutator 取走 |
| 消费者 | primary + secondary 精炼线程 | 从 DCQS 取 buffer，清理、排序、逐卡精炼；primary 还负责线程数控制 | yield / 线程数降为 0 / VM 退出 |

有两个常见配置误区，先校准：

1. `-XX:G1ConcRefinementThreads=0` **不是关闭精炼**。它只是取消专用精炼线程，所有并发精炼都由 mutator 线程在提交 buffer 时顺手完成；`G1ConcurrentRefine::adjust_after_gc()` 在 `max_num_threads() == 0` 时直接把 `pending_cards_target` 设为 mutator 阈值。
2. `-XX:-G1UseConcRefinement` 才会关闭这套并发精炼控制（DIAGNOSTIC 参数）；此时 `G1Policy` 的 RSet 更新时间预算等于失效，剩余脏卡在 GC 暂停内由 `MergeRS` / `MergeLB` 处理。

JDK 25 中旧版的 `G1ConcRefinementGreenZone` / `YellowZone` / `RedZone` 与 `G1ConcRefinementServiceIntervalMillis` 已不存在，取而代之的是 `pending_cards_target` + “预测到下一次 GC 的时间 + 预测脏卡产生率 + 预测单线程精炼速率”的模型。源码里也没有“固定间隔轮询队列长度”的绿黄红三区控制；primary 线程按 50 ms 的调整周期或显式请求触发重算。

## Producer Side: Dirty Card Buffer and DCQS

### From Write Barrier to Thread-Local Buffer

`G1BarrierSet::write_ref_field_post_slow()` 是脏卡入队的起点。它先检查卡是否已经是 dirty，避免重复入队；然后置 dirty 并调用 `G1DirtyCardQueueSet::enqueue()`：

```cpp
// src/hotspot/share/gc/g1/g1BarrierSet.cpp（JDK 25 摘录）
void G1BarrierSet::write_ref_field_post_slow(volatile CardValue* byte) {
  assert(*byte != G1CardTable::g1_young_card_val(), "slow path invoked without filtering");
  OrderAccess::storeload();
  if (*byte != G1CardTable::dirty_card_val()) {
    *byte = G1CardTable::dirty_card_val();
    Thread* thr = Thread::current();
    G1DirtyCardQueue& queue = G1ThreadLocalData::dirty_card_queue(thr);
    G1BarrierSet::dirty_card_queue_set().enqueue(queue, byte);
  }
}
```

每个线程的 `G1DirtyCardQueue` 是一个 `PtrQueue`：内部是一块容量为 `G1UpdateBufferSize` 的 `BufferNode`，`_index` 指向下一个可写槽位。写入用 `try_enqueue()` 快速路径；如果 buffer 已满（`try_enqueue()` 失败），`G1DirtyCardQueueSet::enqueue()` 会先调用 `handle_zero_index(queue)` 把旧 buffer 交换出去并提交，再重试入队：

```cpp
// src/hotspot/share/gc/g1/g1DirtyCardQueue.cpp（JDK 25 摘录）
void G1DirtyCardQueueSet::enqueue(G1DirtyCardQueue& queue,
                                  volatile CardValue* card_ptr) {
  CardValue* value = const_cast<CardValue*>(card_ptr);
  if (!try_enqueue(queue, value)) {
    handle_zero_index(queue);
    retry_enqueue(queue, value);
  }
}

void G1DirtyCardQueueSet::handle_zero_index(G1DirtyCardQueue& queue) {
  assert(queue.index() == 0, "precondition");
  BufferNode* old_node = exchange_buffer_with_new(queue);
  if (old_node != nullptr) {
    assert(old_node->index() == 0, "invariant");
    G1ConcurrentRefineStats* stats = queue.refinement_stats();
    stats->inc_dirtied_cards(old_node->capacity());
    handle_completed_buffer(old_node, stats);
  }
}
```

注意统计口径：`dirtied_cards` 在 buffer 提交时按 **buffer 容量** 累加（`old_node->capacity()`），而不是逐张卡计入；`flush_queue()` 则按 `queue.size()` 累加。这是后面读 `gc+refine+stats` 日志时卡数与实际写入次数不完全相等的原因。

### Completed Buffers, Paused Buffers and ABA Safety

`G1DirtyCardQueueSet` 不是简单的 `Queue<BufferNode>`。它把“已完成的 buffer”“被 safepoint 打断的半成品 buffer”“当前有多少张卡”分开维护：

```cpp
// src/hotspot/share/gc/g1/g1DirtyCardQueue.hpp（JDK 25 摘录，字段节选）
class G1DirtyCardQueueSet: public PtrQueueSet {
  volatile size_t _num_cards;                    // completed + paused 的 card 数上界
  volatile size_t _mutator_refinement_threshold; // 超过它 mutator 就要帮忙
  NonblockingQueue<BufferNode, &BufferNode::next_ptr> _completed;
  PausedBuffers _paused;                         // 按 safepoint 分批的暂停 buffer
  G1FreeIdSet _free_ids;                         // mutator / GC worker 用的并行 id
  G1ConcurrentRefineStats _concatenated_refinement_stats;
  G1ConcurrentRefineStats _detached_refinement_stats;
};
```

`enqueue_completed_buffer()` 先 `Atomic::add(&_num_cards, cbn->size())`，再在 `GlobalCounter::CriticalSection` 中 push。`dequeue_completed_buffer()` 同样在 critical section 中 `try_pop()`；如果一次尝试失败会继续循环。为什么要用 `GlobalCounter`：buffer 回收后会被 allocator 复用，而 pop 线程可能正在读 `node->next()`；`GlobalCounter::write_synchronize()` 与 critical section 配合，保证一个 node 在 pop 完成前不会回到 allocator 的空闲链，从而避免 ABA。源码注释也提醒：critical section 要包在单次尝试外面，不能包住整个循环，否则迟迟不释放的 buffer 会拖慢 allocator 复用。

`PausedBuffers` 是理解 safepoint 协作的关键。并发精炼线程可能在一个 buffer 中间被要求让出（`SuspendibleThreadSet::should_yield()`）；此时不能把半成品 buffer 直接塞回 `_completed`，因为“取出它的操作”可能和另一个 pop 线程交错，引入新的 ABA 源。G1 的做法是：

- `record_paused_buffer(node)` 先调用 `enqueue_previous_paused_buffers()`，保证不会把一个新 safepoint 的 buffer 和上一个 safepoint 的 buffer 混在一起；然后 `Atomic::add(&_num_cards, node->size())` 并挂进 `_paused` 的“下一次 safepoint”列表。
- `get_completed_buffer()` 先从 `_completed` pop；如果为空，就先 `enqueue_previous_paused_buffers()` 把上一轮 safepoint 的 paused buffer 接回 `_completed`，再尝试一次。
- `take_all_completed_buffers()` 在 safepoint 内调用：它先 `enqueue_all_paused_buffers()` 把当前列表也全部接回，再一次性取走并清零 `_num_cards`。

之所以能安全地跨 safepoint 搬运：在 safepoint 期间所有 Java 线程停止，不会有线程正处在 `_completed.try_pop()` 的中段；而“上一轮 safepoint 的 paused 列表”在下一个 safepoint 到来前已经被搬运或仍由 G1 独占，不会出现两代列表混用。

### Mutator Assistance Threshold

`handle_completed_buffer()` 是“提交 buffer 后是否让当前线程顺手精炼”的分叉点：

```cpp
// src/hotspot/share/gc/g1/g1DirtyCardQueue.cpp（JDK 25 摘录）
void G1DirtyCardQueueSet::handle_completed_buffer(BufferNode* new_node,
                                                  G1ConcurrentRefineStats* stats) {
  enqueue_completed_buffer(new_node);

  // No need for mutator refinement if number of cards is below limit.
  if (Atomic::load(&_num_cards) <= Atomic::load(&_mutator_refinement_threshold)) {
    return;
  }

  if (SuspendibleThreadSet::should_yield()) {
    return;
  }

  // Only Java threads perform mutator refinement.
  if (!Thread::current()->is_Java_thread()) {
    return;
  }

  BufferNode* node = get_completed_buffer();
  if (node == nullptr) return;

  uint worker_id = _free_ids.claim_par_id();
  bool fully_processed = refine_buffer(node, worker_id, stats);
  _free_ids.release_par_id(worker_id);

  handle_refined_buffer(node, fully_processed);
}
```

几个容易忽略的细节：

- 先入队、再判断阈值。因此 mutator 取到的 buffer **不一定是自己刚提交的那个**；它只是从 `_completed` 取一个最老的 buffer。
- 阈值判断用的是 `_num_cards` 的原子读；`mutator_refinement_threshold` 默认是 `SIZE_MAX`，所以启动阶段不会触发 mutator 帮忙；GC 后由 `G1ConcurrentRefine::adjust_after_gc()` 和 primary 线程更新。
- 只有 Java 线程会做 mutator refinement；非 Java 线程即使提交了 buffer 也不会在 `handle_completed_buffer()` 里顺手精炼，避免在 VM 线程 / 后台线程上引入不可控的停顿。
- 正在 safepoint 边缘（`should_yield()` 为真）时直接返回，避免刚精炼完一张卡就被 safepoint 打断。
- mutator 用的 worker id 来自 `_free_ids`（`0 .. num_par_ids-1`），与专用精炼线程的 id 空间错开，避免在 `G1FromCardCache` 里撞槽位。

## Controller: From Pause Budget to Pending Cards Target

并发精炼不是“有多少线程就开多少线程”，而是一个围绕 `pending_cards_target` 的反馈控制。控制链路可以写成四步：

1. GC 暂停先估算本轮“处理日志缓冲脏卡”占用了多少卡处理时间、处理了多少张脏卡；这个时间不是单看 `MergeLB`，而是用 `ScanHR` / `OptScanHR` 的总卡处理时间按脏卡占比折算，再加 `MergeLB` 与分发日志缓冲的耗时；
2. `G1Policy` 用 `MaxGCPauseMillis` 推导出的 MMU 目标时间乘以 `G1RSetUpdatingPauseTimePercent`，得到本轮 RSet 更新预算 `goal_ms`；
3. `G1ConcurrentRefine` 用估算速率反推“下一次 GC 开始时允许多少张 pending cards”，即 `_pending_cards_target`；
4. primary 线程预测“到下一次 GC 还有多久、会再产生多少脏卡、每个精炼线程每毫秒能处理多少卡”，算出需要几个线程，并设置 mutator 协助阈值。

### GC Measures the Budget

预算计算发生在 `G1Policy::record_young_collection_end()` 的尾部。它不是用固定的 10 ms，而是用当前 MMU 跟踪器给出的 `max_gc_time()` 乘以百分比：

```cpp
// src/hotspot/share/gc/g1/g1Policy.cpp（JDK 25 摘录，节选）
double logged_cards_time_goal_ms = _mmu_tracker->max_gc_time() * MILLIUNITS
                                   * G1RSetUpdatingPauseTimePercent / 100.0;

double const logged_cards_time_ms = logged_cards_processing_time();
size_t logged_cards =
  phase_times()->sum_thread_work_items(G1GCPhaseTimes::MergeLB,
                                       G1GCPhaseTimes::MergeLBDirtyCards);
bool exceeded_goal = logged_cards_time_goal_ms < logged_cards_time_ms;
size_t predicted_thread_buffer_cards = _analytics->predict_dirtied_cards_in_thread_buffers();
G1ConcurrentRefine* cr = _g1h->concurrent_refine();

log_debug(gc, ergo, refine)
         ("GC refinement: goal: %zu + %zu / %1.2fms, actual: %zu / %1.2fms, %s",
          cr->pending_cards_target(),
          predicted_thread_buffer_cards,
          logged_cards_time_goal_ms,
          logged_cards,
          logged_cards_time_ms,
          (exceeded_goal ? " (exceeded goal)" : ""));

cr->adjust_after_gc(logged_cards_time_ms,
                    logged_cards,
                    predicted_thread_buffer_cards,
                    logged_cards_time_goal_ms);
```

这里有两个“估算值”和一个“预测值”：

- `logged_cards_time_ms`：`logged_cards_processing_time()` 的返回值。它**不是**单纯 `MergeLB` 的计时，而是一个按比例分摊的估算：先用 `ScanHR + OptScanHR` 得到所有 heap root 卡的总处理时间，再乘以 `logged_dirty_cards / scan_heap_roots_cards`（当 `logged_dirty_cards < scan_heap_roots_cards` 时），最后加上 `MergeLB` 与 `cur_distribute_log_buffers_time_ms()`。源码注释说明，不同日志缓冲里可能有重复卡，这个估算可能偏高；但当卡数很少、重复占比大时误差才明显。这样做的原因是：暂停里扫描的卡既包括 `G1RemSet` 的 CSet heap root，也包括 `MergeLB` 从 DCQS 取出的脏卡；预算只该为“脏卡积压”负责，不能把 CSet 自身的固定扫描成本全算到并发精炼头上。

```cpp
// src/hotspot/share/gc/g1/g1Policy.cpp（JDK 25 摘录，节选）
double G1Policy::logged_cards_processing_time() const {
  double all_cards_processing_time = average_time_ms(G1GCPhaseTimes::ScanHR) +
                                     average_time_ms(G1GCPhaseTimes::OptScanHR);
  size_t logged_dirty_cards =
    phase_times()->sum_thread_work_items(G1GCPhaseTimes::MergeLB,
                                         G1GCPhaseTimes::MergeLBDirtyCards);
  size_t scan_heap_roots_cards =
    phase_times()->sum_thread_work_items(G1GCPhaseTimes::ScanHR, G1GCPhaseTimes::ScanHRScannedCards) +
    phase_times()->sum_thread_work_items(G1GCPhaseTimes::OptScanHR, G1GCPhaseTimes::ScanHRScannedCards);

  double merge_logged_cards_time = average_time_ms(G1GCPhaseTimes::MergeLB) +
                                   phase_times()->cur_distribute_log_buffers_time_ms();

  if (logged_dirty_cards >= scan_heap_roots_cards) {
    return all_cards_processing_time + merge_logged_cards_time;
  }
  return (all_cards_processing_time * logged_dirty_cards / scan_heap_roots_cards) +
         merge_logged_cards_time;
}
```

- `logged_cards`：本轮 `MergeLB` 处理的脏卡数（`MergeLBDirtyCards` 工作项的线程求和），也就是“并发精炼没做完、留给暂停兜底”的那部分卡数。
- `predicted_thread_buffer_cards`：`G1Analytics` 预测的、当前还散落在各 mutator 线程本地 buffer 里的脏卡数。这些卡在 GC 前 `pre_evacuate` 的 `RetireTLABAndFlushLogs` 中会被 flush 进 DCQS，因此计算目标时要先从预算中扣掉。

`gc+ergo+refine=debug` 的这行 `GC refinement: goal: ... actual: ...` 是调优时最有用的入口：它直接告诉你本轮目标是 `pending_cards_target + predicted_thread_buffer_cards` 张卡 / `goal_ms`，实际是 `logged_cards` 张 / `logged_cards_time_ms`，以及是否 `exceeded goal`。如果 `logged_cards_time_ms` 长期超过目标，说明按比例折算的脏卡处理成本偏高，可能是并发精炼没跟上，也可能是 `logged_cards` 相对 `scan_heap_roots_cards` 的占比高（很多卡来自日志缓冲而不是 CSet 根集合）；如果实际值远低于目标，说明线程可能开多了或预算偏松。

### Target Derivation and Hysteresis

`G1ConcurrentRefine::update_pending_cards_target()` 用本轮实测速率把“毫秒预算”换算成“卡数预算”：

```cpp
// src/hotspot/share/gc/g1/g1ConcurrentRefine.cpp（JDK 25 摘录）
void G1ConcurrentRefine::update_pending_cards_target(double logged_cards_time_ms,
                                                     size_t processed_logged_cards,
                                                     size_t predicted_thread_buffer_cards,
                                                     double goal_ms) {
  size_t minimum = minimum_pending_cards_target();
  if ((processed_logged_cards < minimum) || (logged_cards_time_ms == 0.0)) {
    log_debug(gc, ergo, refine)("Unchanged pending cards target: %zu",
                                _pending_cards_target);
    return;
  }

  // Base the pending cards budget on the measured rate.
  double rate = processed_logged_cards / logged_cards_time_ms;
  size_t budget = static_cast<size_t>(goal_ms * rate);
  // Deduct predicted cards in thread buffers to get target.
  size_t new_target = budget - MIN2(budget, predicted_thread_buffer_cards);
  // Add some hysteresis with previous values.
  if (is_pending_cards_target_initialized()) {
    new_target = (new_target + _pending_cards_target) / 2;
  }
  // Apply minimum target.
  new_target = MAX2(new_target, minimum_pending_cards_target());
  _pending_cards_target = new_target;
  log_debug(gc, ergo, refine)("New pending cards target: %zu", new_target);
}
```

拆开看：

- **最小样本门槛**：`processed_logged_cards < minimum` 或耗时为 0 时不更新目标。`minimum_pending_cards_target()` 的定义是 `ParallelGCThreads * G1UpdateBufferSize`，按源码注释就是“每个线程至少一个 buffer”，避免样本太小导致速率抖动。
- **预算 = 预算时间 × 实测处理速率**：`goal_ms * (processed_logged_cards / logged_cards_time_ms)`，单位是卡。
- **扣除线程本地缓冲中的预测卡数**：这些卡最终也会进入 `MergeLB`，所以从目标里扣掉，避免把“肯定会在 GC 前 flush 的卡”重复算进并发精炼目标。
- **50/50 滞回**：目标已经初始化时取新旧平均，避免一次异常暂停把目标拉得过低或过高。
- **下限**：不低于 `ParallelGCThreads * G1UpdateBufferSize`，保证即使预测很乐观，也允许至少一个线程一轮的缓冲量。

还有一个启动期特判：`_pending_cards_target` 的初值是 `PendingCardsTargetUninitialized = SIZE_MAX`。在积累到足够样本前，目标保持未初始化，`adjust_after_gc()` 不会唤醒 primary 线程，也基本不开展并发精炼——源码注释说得很直接：前几个 collection 还没有足够的暂停时间样本来做有效预测，不如先不做。

### Predicting Threads Needed

目标确定后，primary 线程要回答“从现在到下一次 GC，需要几个线程才能把 pending cards 压到目标以下”。这部分在 `G1ConcurrentRefineThreadsNeeded::update()` 里：

```cpp
// src/hotspot/share/gc/g1/g1ConcurrentRefineThreadsNeeded.cpp（JDK 25 摘录，节选）
void G1ConcurrentRefineThreadsNeeded::update(uint active_threads,
                                             size_t available_bytes,
                                             size_t num_cards,
                                             size_t target_num_cards) {
  const G1Analytics* analytics = _policy->analytics();

  double alloc_region_rate = analytics->predict_alloc_rate_ms();
  double alloc_bytes_rate = alloc_region_rate * G1HeapRegion::GrainBytes;
  if (alloc_bytes_rate == 0.0) {
    _predicted_time_until_next_gc_ms = 0.0;
  } else {
    const double one_hour_ms = 60.0 * 60.0 * MILLIUNITS;
    double raw_time_ms = available_bytes / alloc_bytes_rate;
    _predicted_time_until_next_gc_ms = MIN2(raw_time_ms, one_hour_ms);
  }

  size_t incoming_cards = 0;
  if (_predicted_time_until_next_gc_ms > _update_period_ms) {
    double incoming_rate = analytics->predict_dirtied_cards_rate_ms();
    double raw_cards = incoming_rate * _predicted_time_until_next_gc_ms;
    incoming_cards = static_cast<size_t>(raw_cards);
  }
  size_t total_cards = num_cards + incoming_cards;
  _predicted_cards_at_next_gc = total_cards;

  if (total_cards <= target_num_cards) {
    _threads_needed = 0;
    return;
  }

  if (_predicted_time_until_next_gc_ms <= _update_period_ms) {
    _threads_needed = MAX2(active_threads, 1u);
    return;
  }

  size_t cards_needed = total_cards - target_num_cards;
  double refine_rate = analytics->predict_concurrent_refine_rate_ms();
  if (refine_rate == 0.0) {
    _threads_needed = 1;
    return;
  }

  double thread_capacity = refine_rate * _predicted_time_until_next_gc_ms;
  double nthreads = cards_needed / thread_capacity;

  if (_predicted_time_until_next_gc_ms <= _update_period_ms * 5.0) {
    nthreads = ::ceil(nthreads);
  } else {
    nthreads = ::round(nthreads);
  }

  _threads_needed = static_cast<uint>(MIN2<size_t>(nthreads, UINT_MAX));
}
```

这个模型有几个刻意的取舍：

1. **时间预测上限 1 小时**：`available_bytes / alloc_bytes_rate` 在堆很大、分配很慢时可能大到溢出后续计算；源码把预测截断到 `one_hour_ms`。
2. **剩余时间不足一个调整周期时，不预测新增脏卡**：`_predicted_time_until_next_gc_ms <= _update_period_ms` 时把 `incoming_cards` 视为 0，并且只保留 `max(active_threads, 1)` 个线程，不再试图按公式增减；因为最后 50 ms 内速率估计不稳，启动大量线程也来不及起作用，反而制造抖动。
3. **至少保留一个线程**：只要预测会超过目标，哪怕只剩最后一个调整周期，也保持至少 1 个线程在跑。
4. **四舍五入策略随距离变化**：离 GC 还远（> 5 个调整周期）时用 `round`，更接近“按需启动、减少线程数”，同时给精炼工作留出“延迟做”的空间；接近 GC（≤ 5 个周期）时用 `ceil`，避免临门一脚差一点没做完。源码注释把“延迟精炼”列为次要目标：同一张卡在被反复写时，晚一点精炼可以合并掉多次写，减少重复扫描。
5. **精炼速率未知时先要 1 个线程**：`predict_concurrent_refine_rate_ms() == 0`（预测器还没热起来）时，不猜 0 也不猜很多，先给 1 个线程积累样本。

### Activating and Deactivating Threads

`G1ConcurrentRefine::adjust_threads_wanted()` 把“需要多少线程”变成 `_threads_wanted` 和 `_mutator_refinement_threshold`：

```cpp
// src/hotspot/share/gc/g1/g1ConcurrentRefine.cpp（JDK 25 摘录，节选）
void G1ConcurrentRefine::adjust_threads_wanted(size_t available_bytes) {
  assert_current_thread_is_primary_refinement_thread();
  size_t num_cards = _dcqs.num_cards();
  size_t mutator_threshold = SIZE_MAX;
  uint old_wanted = Atomic::load(&_threads_wanted);

  _threads_needed.update(old_wanted,
                         available_bytes,
                         num_cards,
                         _pending_cards_target);
  uint new_wanted = _threads_needed.threads_needed();
  if (new_wanted > _thread_control.max_num_threads()) {
    mutator_threshold = _pending_cards_target;
    new_wanted = _thread_control.max_num_threads();
  } else if (is_in_last_adjustment_period()) {
    mutator_threshold = _pending_cards_target;
  }
  Atomic::store(&_threads_wanted, new_wanted);
  _dcqs.set_mutator_refinement_threshold(mutator_threshold);
  log_debug(gc, refine)("Concurrent refinement: wanted %u, cards: %zu, "
                        "predicted: %zu, time: %1.2fms",
                        new_wanted,
                        num_cards,
                        _threads_needed.predicted_cards_at_next_gc(),
                        _threads_needed.predicted_time_until_next_gc_ms());
  for (uint i = MAX2(old_wanted, 1u); i < new_wanted; ++i) {
    if (!_thread_control.activate(i)) {
      Atomic::store(&_threads_wanted, i);
      _dcqs.set_mutator_refinement_threshold(_pending_cards_target);
      break;
    }
  }
}
```

这里有三个容易漏看的分支：

- **wanted 超过线程上限**：说明“即使所有专用线程都开满也追不上目标”，此时直接把 mutator 阈值降到目标值，让 Java 线程提交 buffer 时也参与精炼；`_threads_wanted` 夹到 `max_num_threads()`。
- **进入最后调整周期**：即使当前 wanted 没超上限，也把 mutator 阈值设为目标值。原因是要防止“目标刚达到、精炼线程随后降到 0，结果又涨回去”；让 mutator 在这个窗口内继续兜底，把 pending cards 稳在目标附近。
- **线程创建失败**：`_thread_control.activate(i)` 返回 false（内存不足或 OS 线程创建失败）时，把 wanted 回退到 `i`，并同样把 mutator 阈值设为目标值，用 mutator 精炼补缺口。

`adjust_threads_periodically()` 每 50 ms（`adjust_threads_period_ms()` 返回硬编码的 50）最多重算一次。重算前需要拿 `Heap_lock` 读 `estimate_used_young_bytes_locked()`，但这里用的是 `try_lock()` 而不是阻塞拿锁：源码注释解释，若阻塞在 `Heap_lock` 上，可能与持锁的 GC VM Operation 请求 safepoint 形成死锁；拿不到锁就跳过本轮调整，先做精炼，下一轮再试。拿到锁后还会调用 `adjust_young_list_target_length()`，用当前候选组 CardSet 的占用与 code root 数量修正年轻代目标长度，再把 `young_bytes - used_bytes` 作为 `available_bytes` 传给 `adjust_threads_wanted()`。

primary 线程空闲时的等待时间也不是固定 50 ms：`adjust_threads_wait_ms()` 用 `sqrt(available_ms) * 4.0` 估算，下限是 50 ms；离下一次 GC 越远，唤醒越稀疏。目标未初始化时返回 0，表示无限等待，直到被显式 `activate(0)` 唤醒；`adjust_after_gc()` 只在目标已初始化时才会主动 `activate(0)`。

## Threads: Primary, Secondary and Safepoint Yield

`G1ConcurrentRefineThreadControl` 管理一组 `G1ConcurrentRefineThread`，其中 worker id 0 是唯一的主线程（`G1PrimaryConcurrentRefineThread`），1..N-1 是辅助线程（`G1SecondaryConcurrentRefineThread`）：

```cpp
// src/hotspot/share/gc/g1/g1ConcurrentRefineThread.cpp（JDK 25 摘录，节选）
void G1ConcurrentRefineThread::run_service() {
  _vtime_start = os::elapsedVTime();

  while (wait_for_completed_buffers()) {
    SuspendibleThreadSetJoiner sts_join;
    G1ConcurrentRefineStats active_stats_start = _refinement_stats;
    report_active("Activated");
    while (!should_terminate()) {
      if (sts_join.should_yield()) {
        report_inactive("Paused", _refinement_stats - active_stats_start);
        sts_join.yield();
        active_stats_start = _refinement_stats;
        report_active("Resumed");
      } else if (maybe_deactivate()) {
        break;
      } else {
        do_refinement_step();
      }
    }
    report_inactive("Deactivated", _refinement_stats - active_stats_start);
    track_usage();
  }
}
```

线程的生命周期由两类方法组成：

- **`wait_for_completed_buffers()`**：primary 版本在未激活时带超时等待（`adjust_threads_wait_ms()`），醒来就设置 `_needs_adjust = true`；secondary 版本无超时，一直等到 `_requested_active` 为真或 termination。primary 在初始化时一定会被创建；如果 `UseDynamicNumberOfGCThreads` 为真，secondary 等到第一次 `activate(worker_id)` 才创建，否则启动时全部创建。
- **`maybe_deactivate()` 与 `do_refinement_step()`**：基类 `maybe_deactivate()` 在 `!cr()->is_thread_wanted(_worker_id)` 时，拿 `_notifier` 锁再看一次 `_requested_active`：如果刚好有人请求激活，就保持运行；否则清掉 `_requested_active` 并退出内层循环。这个“二次检查”避免了“primary 刚决定加线程，secondary 同时决定退出”的抖动。

primary 和 secondary 的 `do_refinement_step()` 分工不同：

```cpp
// src/hotspot/share/gc/g1/g1ConcurrentRefineThread.cpp（JDK 25 摘录）
void G1PrimaryConcurrentRefineThread::do_refinement_step() {
  if (!cr()->adjust_threads_periodically()) {
    if (!try_refinement_step(cr()->pending_cards_target())) {
      cr()->reduce_threads_wanted();
    }
  }
}

void G1SecondaryConcurrentRefineThread::do_refinement_step() {
  try_refinement_step(0);
}
```

- primary 先尝试做线程数调整；如果本轮调整成功，这一拍就不再做精炼（避免“刚算完 wanted 又立刻消耗一个 buffer”导致状态抖动）。如果调整没做成（比如 `Heap_lock` 没拿到，或还没到 50 ms），它就以 `pending_cards_target` 为 cutoff 做一次精炼；如果返回 false（说明当前卡数已经 <= target，没有工作可做），就调用 `reduce_threads_wanted()` 把 wanted 降 1。
- secondary 不关心 target，直接以 `stop_at = 0` 一直接着干，把 `_num_cards` 往下压；线程数是否减少由 primary 根据 target 判断。源码注释解释了这样分工的原因：把 wanted 的修改集中在 primary，避免多个 secondary 同时改 wanted 造成竞态；代价是可能出现“队列已经空了，secondary 还在空转一下”的短暂窗口，但源码认为这很少见。
- 精炼线程取 buffer 的实际入口是 `G1ConcurrentRefine::try_refinement_step()`：

```cpp
// src/hotspot/share/gc/g1/g1ConcurrentRefine.cpp（JDK 25 摘录）
bool G1ConcurrentRefine::try_refinement_step(uint worker_id,
                                             size_t stop_at,
                                             G1ConcurrentRefineStats* stats) {
  uint adjusted_id = worker_id + worker_id_offset();
  return _dcqs.refine_completed_buffer_concurrently(adjusted_id, stop_at, stats);
}
```

`worker_id_offset()` 是 `G1DirtyCardQueueSet::num_par_ids()`，也就是 `os::initial_active_processor_count()`。这样专用精炼线程的 worker id（1 + offset, 2 + offset, ...）与 mutator / GC worker 的 `_free_ids`（0 .. offset-1）不重叠；`G1FromCardCache` 用 `tid` 做槽位索引时不会互相踩踏。`G1ConcurrentMark` 的 worker 偏移还会再往后加上 `G1ConcRefinementThreads`，三套并行 worker 的 id 空间是连续分段排布的。

## Consuming a Buffer: Clean, Sort, Refine

### Two-Finger Cleaning

`G1DirtyCardQueueSet::refine_completed_buffer_concurrently()` 从 DCQS 取一个 buffer 后，会构造 `G1RefineBufferedCards` 处理它。这个类先做清理，再做排序，最后逐卡精炼：

```cpp
// src/hotspot/share/gc/g1/g1DirtyCardQueue.cpp（JDK 25 摘录，节选）
class G1RefineBufferedCards : public StackObj {
  void sort_cards(size_t start_index) {
    QuickSort::sort(&_node_buffer[start_index],
                    _node_buffer_capacity - start_index,
                    compare_cards);
  }

  size_t clean_cards() {
    const size_t start = _node->index();
    CardTable::CardValue** src = &_node_buffer[start];
    CardTable::CardValue** dst = &_node_buffer[_node_buffer_capacity];
    for ( ; src < dst; ++src) {
      if (_g1rs->clean_card_before_refine(src)) {
        while (src < --dst) {
          if (!_g1rs->clean_card_before_refine(dst)) {
            *dst = *src;
            break;
          }
        }
      }
    }
    const size_t first_clean = dst - _node_buffer;
    _stats->inc_refined_cards(first_clean - start);
    _stats->inc_precleaned_cards(first_clean - start);
    return first_clean;
  }

  bool refine_cleaned_cards(size_t start_index) {
    bool result = true;
    size_t i = start_index;
    for ( ; i < _node_buffer_capacity; ++i) {
      if (SuspendibleThreadSet::should_yield()) {
        redirty_unrefined_cards(i);
        result = false;
        break;
      }
      _g1rs->refine_card_concurrently(_node_buffer[i], _worker_id);
    }
    _node->set_index(i);
    _stats->inc_refined_cards(i - start_index);
    return result;
  }
};
```

`clean_cards()` 是“双指针压缩”：

- `src` 从 `_node->index()`（上次中断的位置，或 0）向右扫，寻找**值得保留**的卡；`clean_card_before_refine()` 返回 true 表示这张卡仍然需要精炼。
- `dst` 从 `_node_buffer_capacity` 向左扫，寻找**可以丢弃**的卡；找到一个 discard 后，把 `src` 位置的 keeper 交换到 `dst`，继续外层循环。
- 循环结束时，`dst` 指向最后一段保留区的起点 `first_clean`；`[first_clean, capacity)` 全是需要精炼的脏卡，`[start, first_clean)` 是被过滤掉的卡。被过滤掉的卡也算作“已精炼”，同时计入 `precleaned_cards`。

`G1RemSet::clean_card_before_refine()` 的过滤规则决定了哪些卡会被丢掉：

```cpp
// src/hotspot/share/gc/g1/g1RemSet.cpp（JDK 25 摘录，节选）
bool G1RemSet::clean_card_before_refine(CardValue** const card_ptr_addr) {
  assert(!SafepointSynchronize::is_at_safepoint(), "Only call concurrently");

  CardValue* card_ptr = *card_ptr_addr;
  HeapWord* start = _ct->addr_for(card_ptr);
  G1HeapRegion* r = _g1h->heap_region_containing_or_null(start);

  if (r == nullptr) {
    return false;
  }

  if (*card_ptr != G1CardTable::dirty_card_val()) {
    return false;
  }

  if (!r->is_old_or_humongous()) {
    return false;
  }

  HeapWord* scan_limit = r->top();
  if (scan_limit <= start) {
    return false;
  }

  *const_cast<volatile CardValue*>(card_ptr) = G1CardTable::clean_card_val();
  return true;
}
```

过滤条件按顺序是：

1. 卡落在未提交 Region（`heap_region_containing_or_null()` 返回 null）——stale 卡，丢弃；
2. 卡已经不是 dirty（别的线程已经清理过）——丢弃；
3. 卡所在 Region 不是 old / humongous（例如 Region 已经被回收、复用成 young，或卡表在 young 区间被过滤过）——丢弃；
4. `r->top() <= start`：卡完全越过已分配区，stale 卡，丢弃。

通过检查的卡才会被置为 `clean_card_val()` 并返回 true。这里直接覆盖写 clean，没有 CAS；源码注释只说明“现在可以安全地清理并处理这张卡”，并提醒迭代阶段仍可能发现 stale card 并按 iteration failure 处理。之所以能容忍多个线程同时处理同一张卡，是因为：`G1FromCardCache` 与 `G1CardSet::add_reference()` 对同一 worker 的重复添加有去重，且 `refine_card_concurrently()` 在迭代失败时会先检查卡是否又被重新标脏（下一节展开）。统计上，`clean_cards()` 把所有被过滤掉的卡都计入 `precleaned_cards`（包含“已被别的线程清理”和“stale / uncommitted / young 过滤”），所以它不等于“重复精炼的卡数”。

### Fence and Descending Sort

清理之后，`G1RefineBufferedCards::refine()` 在扫描之前插入一个 `OrderAccess::fence()`，然后把保留的卡按**地址从高到低**排序：

```cpp
// src/hotspot/share/gc/g1/g1DirtyCardQueue.cpp（JDK 25 摘录，节选）
static inline ptrdiff_t compare_cards(const CardTable::CardValue* p1,
                                      const CardTable::CardValue* p2) {
  return p2 - p1;
}

bool refine() {
  size_t first_clean_index = clean_cards();
  if (first_clean_index == _node_buffer_capacity) {
    _node->set_index(first_clean_index);
    return true;
  }
  // This fence serves two purposes. First, the cards must be cleaned
  // before processing the contents. Second, we can't proceed with
  // processing a region until after the read of the region's top in
  // collect_and_clean_cards(), for synchronization with possibly concurrent
  // humongous object allocation (see comment at the StoreStore fence before
  // setting the regions' tops in humongous allocation path).
  OrderAccess::fence();
  sort_cards(first_clean_index);
  return refine_cleaned_cards(first_clean_index);
}
```

这里的 fence 不是为了排序，而是两个同步需求的合并：

- **先清卡、后扫描**：`clean_card_before_refine()` 把卡置 clean 之后，如果还有新写入把同一张卡重新标脏，新写入必须能看到 clean 状态并重新入队；fence 保证“清理”对后续扫描和写入可见。
- **与 Humongous top 发布的同步**：`clean_cards()` 读取了 Region 的 `top`；Humongous 分配路径在设置 Region `top` 前有 `StoreStore` fence。这里的 `OrderAccess::fence()` 保证扫描不会在读到旧的 `top` 之后、却看到新的对象内容，避免把部分初始化的 Humongous 对象当成可解析对象。

排序的 comparator 是 `p2 - p1`，即**递减地址顺序**。源码注释只说“Tests showed that this order is preferable to not sorting or increasing address order”，没有展开原因；我们只需记住这是一个经过测量的选择，不是随意写的。一个直观解释是：递减扫描更接近“从高地址向低地址回退”，与对象分配 top 从低到高的增长方向相反，在高密度卡场景下更利于缓存与卡内对象边界的回退解析；但这只是解释性直觉，源码本身只给出了“测试表明更优”的结论。

### Refining One Card and Reprocessing Race

`G1RemSet::refine_card_concurrently()` 处理单张卡：

```cpp
// src/hotspot/share/gc/g1/g1RemSet.cpp（JDK 25 摘录，节选）
void G1RemSet::refine_card_concurrently(CardValue* const card_ptr,
                                        const uint worker_id) {
  assert(!_g1h->is_stw_gc_active(), "Only call concurrently");
  check_card_ptr(card_ptr, _ct);

  HeapWord* start = _ct->addr_for(card_ptr);
  G1HeapRegion* r = _g1h->heap_region_containing(start);
  HeapWord* scan_limit = r->top();
  assert(scan_limit > start, "sanity");

  HeapWord* end = start + G1CardTable::card_size_in_words();
  MemRegion dirty_region(start, MIN2(scan_limit, end));
  assert(!dirty_region.is_empty(), "sanity");

  G1ConcurrentRefineOopClosure conc_refine_cl(_g1h, worker_id);
  if (r->oops_on_memregion_seq_iterate_careful<false>(dirty_region, &conc_refine_cl) != nullptr) {
    return;
  }

  if (*card_ptr == G1CardTable::dirty_card_val()) {
    return;
  }

  enqueue_for_reprocessing(card_ptr);
}
```

注意这里的分支顺序：

- `r->oops_on_memregion_seq_iterate_careful<false>()` 返回非 null 表示“这个 MemoryRegion 里存在暂时不可解析的部分”（例如 stale 卡指向的区域已经被复用、或者对象还没完全初始化）。正常情况下返回 null，表示这张卡扫描完成。
- 返回非 null 时，先检查卡是不是已经被别的线程重新标脏并重新入队了：如果是，直接返回，不再额外重投；否则说明这张卡虽然被我们置了 clean，但实际没扫成功，需要 `enqueue_for_reprocessing()` 补扫。
- `enqueue_for_reprocessing()` 的做法很直接：把卡重新置 dirty，`allocate_buffer()` 申请一整块新 buffer，把这张卡放到 `capacity - 1`（这样 `BufferNode` 的 `size` 为 1），然后 `enqueue_completed_buffer()`。源码注释说明了为什么不用线程本地队列：当前线程可能正是被征召来精炼自己队列的 Java 线程，如果再往自己的线程本地队列塞，就会出现“自己处理自己”的递归；这个 race 很罕见，用“整块 buffer 换简单”比维护复杂的无锁队列更划算。由于 buffer 大致 FIFO 处理，等它再被取出时，导致不可解析的并发状态通常已经消失。

真正把引用写进 RSet 的是 `G1ConcurrentRefineOopClosure`：

```cpp
// src/hotspot/share/gc/g1/g1OopClosures.inline.hpp（JDK 25 摘录，节选）
template <class T>
inline void G1ConcurrentRefineOopClosure::do_oop_work(T* p) {
  T o = RawAccess<MO_RELAXED>::oop_load(p);
  if (CompressedOops::is_null(o)) {
    return;
  }
  oop obj = CompressedOops::decode_not_null(o);

  if (G1HeapRegion::is_in_same_region(p, obj)) {
    return;
  }

  G1HeapRegionRemSet* to_rem_set = _g1h->heap_region_containing(obj)->rem_set();
  if (to_rem_set->is_tracked()) {
    G1HeapRegion* from = _g1h->heap_region_containing(p);
    if (from->rem_set()->cset_group() != to_rem_set->cset_group()) {
      to_rem_set->add_reference(p, _worker_id);
    }
  }
}
```

它做三层过滤：

1. 同一 Region 内的引用不需要 RSet（目标 Region 整体回收时，源对象和目标对象一起被处理），直接返回；
2. 目标 Region 的 RSet 必须处于 tracked 状态；如果目标 Region 还没有被 RSet tracking 跟踪（例如刚开始的 Old Region 或未完成重建），跳过；
3. 源和目标属于同一个候选组（`cset_group()` 相同）时跳过——它们会在同一次 Evacuation 里一起回收，组内互相引用不需要记录。

通过过滤后调用 `to_rem_set->add_reference(p, _worker_id)`，后面的 `G1FromCardCache` 去重与 `G1CardSet::add_card()` 容器粗化在 [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md) 里展开。

## Buffer State, Index and Yield

把上面的处理按时间顺序排起来，一个 buffer 的生命周期可以画成下面这条状态链：

<div style="text-align: center;">

![一个 dirty card buffer 的精炼流水线](./img/g1-refinement-buffer-sketch.svg)

</div>

<p style="text-align: center;">图 2. 一个 dirty card buffer 的精炼流水线：取 buffer → 双指针清理过滤 → fence 与递减地址排序 → 逐卡精炼；yield 时只把未处理后缀重新标脏并记录 index，下一次从 index 继续；不可解析的卡通过独立 one-card buffer 重投 DCQS。</p>

几个状态字段要分清：

- `BufferNode::index()`：buffer 中已经处理到的位置。初始是 0；`clean_cards()` 之后是 `first_clean`；yield 时是 `i`（下一张未处理卡的位置）；全部处理完时是 `capacity`。`refine_cleaned_cards()` 在开始时从 `_node->index()` 取 `start_index`，所以恢复时不会重扫已处理前缀。
- `_node->capacity()`：buffer 容量，通常等于 `G1UpdateBufferSize`；`sort_cards()` 和 `refine_cleaned_cards()` 都以它为右边界。
- `handle_refined_buffer(node, fully_processed)`：`fully_processed == true` 时 `deallocate_buffer(node)`；否则 `record_paused_buffer(node)`。注意 `refine_cleaned_cards()` 在 yield 分支里已经把 `[i, capacity)` 的卡重新标成 dirty，所以 paused buffer 里保留的是“待重试的脏卡”，不会丢失新写入的可见性。
- `get_completed_buffer()`：在从 `_completed` 取不到 buffer 时，会尝试把上一个 safepoint 的 paused buffer 接回队列；因此即使某个 buffer 长期在 paused 列表里，只要后续还有 safepoint 或 GC，它最终会被重新消费。

如果 buffer 在 `clean_cards()` 阶段就全部被过滤掉，`refine()` 会把 `index` 设为 `capacity` 并直接返回 true，`handle_refined_buffer()` 随即释放 buffer；不会进入排序与逐卡扫描，也不会出现“空 buffer 被 paused”的情况。

## Statistics and Observability

### What the Stats Count

`G1ConcurrentRefineStats` 只有四个计数器：

| 字段 | 何时增加 | 读法 |
| :--- | :--- | :--- |
| `dirtied_cards` | buffer 满/提交时按 capacity 加；线程 flush 时按 size 加 | 产生脏卡的速率，用来预测下一次 GC 前的 incoming cards |
| `refined_cards` | `clean_cards()` 丢弃的卡 + 实际扫描的卡 | 已经“处理掉”的卡；包含 precleaned，不等于真正扫描的卡数 |
| `precleaned_cards` | `clean_cards()` 中过滤掉的卡 | 被其他线程清理或 stale/young 过滤的卡 |
| `refinement_time` | 每个 buffer 处理前后计时 | 精炼耗时，用于计算 `cards/ms` 速率 |

`G1ConcurrentRefine::get_and_reset_refinement_stats()` 在每次 GC 时收集所有精炼线程的 per-thread stats 并清零；`G1DirtyCardQueueSet` 里的 mutator stats 则来自各线程的 `G1DirtyCardQueue::refinement_stats()`，在 pre-evacuate 的 `concatenate_log_and_stats()` 中拼接并清零。`G1Policy::record_concurrent_refinement_stats()` 把两者相加，输出：

```text
# gc+refine+stats=debug（示意）
Mutator refinement: 0.42ms, refined: 128, precleaned: 0, dirtied: 196
Concurrent refinement: 3.10ms, refined: 768, precleaned: 48, dirtied: 0
Total refinement: 3.52ms, refined: 896, precleaned: 48, dirtied: 196
Concurrent refinement rate: 255.81 cards/ms
Generate dirty cards rate: 0.31 cards/ms
```

（数值为示意，格式按 JDK 25 `log_refinement_stats` 与 `report_*` 日志拼接；真实输出以你的 `-Xlog` 为准。）

### Logs and Flags

```bash
# 看 target / wanted / predicted（每次调整与 GC 后）
java -Xlog:gc+ergo+refine=debug,gc+refine=debug -jar app.jar

# 看每轮 GC 的 Mutator / Concurrent / Total 精炼统计与速率
java -Xlog:gc+refine+stats=debug -jar app.jar

# 看线程激活/停用与逐 buffer 的 yield/deactivate 细节（很多，按需开）
java -Xlog:gc+refine=trace -jar app.jar

# 看暂停内 MergeLB / MergeRS / ScanHR 的耗时占比，判断精炼是否真的落在预算内
java -Xlog:gc+phases=debug -jar app.jar
```

| 参数 | JDK 25 默认 | 作用与边界 |
| :--- | :--- | :--- |
| `G1UseConcRefinement` | true（DIAGNOSTIC） | 并发精炼总开关；关闭后 `G1RSetUpdatingPauseTimePercent` 实际失效，脏卡留到暂停内处理 |
| `G1ConcRefinementThreads` | 0（ergonomics = `ParallelGCThreads`；`G1UseConcRefinement=false` 时强制 0） | 专用精炼线程上限；0 表示没有专用线程、由 mutator 按阈值协助，不是关闭精炼 |
| `G1UpdateBufferSize` | 256 | 每线程 dirty card buffer 容量（卡数），也参与 `minimum_pending_cards_target()` |
| `G1RSetUpdatingPauseTimePercent` | 10 | 用 `max_gc_time * 10%` 作为 `goal_ms`；调大把更多 RSet 工作移出暂停，但会降低并发线程可用的 CPU 或拉长暂停 |
| `G1SummarizeRSetStatsPeriod` | 0（DIAGNOSTIC） | 每 N 次 GC 打印 RSet 汇总；与 `gc+remset=trace` 配合看容器分布 |

调优时按下面顺序看，避免直接拍参数：

1. **先看 `gc+phases=debug` 与 `gc+ergo+refine=debug` 的 goal / actual**：`logged_cards_time_ms` 是按 `logged_dirty_cards / scan_heap_roots_cards` 分摊的，所以如果 `MergeLB` 很小、`ScanHR` 很大、`logged_dirty_cards` 占比也低，说明主导成本是 CSet RSet 自身的 heap root 扫描，加精炼线程不会改善暂停；反过来，如果 `logged_cards` 大且 `actual` 经常 `exceeded goal`，才是并发精炼没追上。
2. **再看 `gc+ergo+refine=debug` 的 goal vs actual**：如果 `actual` 经常 `exceeded goal`，说明目标卡数没有达成，检查 CPU 配额、并发精炼线程是否被容器限流、`G1ConcRefinementThreads` 是否低于 `ParallelGCThreads`。
3. **区分“线程不够”与“mutator 被拖慢”**：如果 `Concurrent refinement` 的 `refine_rate` 正常，但 `mutator` 的 `refined` 很高且应用吞吐下降，说明线程上限不够或最后一个调整周期太长，mutator 在替精炼线程干活；适当提高 `G1ConcRefinementThreads` 或检查 `MaxGCPauseMillis` 是否压得过紧。
4. **不要只看 `G1ConcRefinementThreads=0`**：它只表示“不创建专用线程”，此时 `adjust_after_gc()` 会把 `pending_cards_target` 直接设成 mutator 阈值，所有精炼成本都落在 Java 线程上；如果应用对尾延迟敏感，通常应保留默认 ergonomics 的专用线程。
5. **内存问题另查 RSet**：如果 `gc+remset` 显示容器粗化严重、CardSet 内存高，应回到 [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md) 与 [CardSet 内存管理](/docs/CS/Java/JDK/JVM/GC/G1/CardSetMemory.md) 看跨 Region 引用密度与候选组划分，而不是调精炼线程数。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [Barrier](/docs/CS/Java/JDK/JVM/GC/G1/Barrier.md)
- [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)
- [CardSet 内存管理](/docs/CS/Java/JDK/JVM/GC/G1/CardSetMemory.md)
- [Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)
- [Diagnostics](/docs/CS/Java/JDK/JVM/GC/G1/Diagnostics.md)

## References

1. [OpenJDK g1ConcurrentRefine.cpp（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/g1/g1ConcurrentRefine.cpp)
2. [OpenJDK g1ConcurrentRefineThread.cpp（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/g1/g1ConcurrentRefineThread.cpp)
3. [OpenJDK g1ConcurrentRefineThreadsNeeded.cpp（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/g1/g1ConcurrentRefineThreadsNeeded.cpp)
4. [OpenJDK g1DirtyCardQueue.cpp（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/g1/g1DirtyCardQueue.cpp)
5. [OpenJDK g1RemSet.cpp（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/g1/g1RemSet.cpp)
6. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)