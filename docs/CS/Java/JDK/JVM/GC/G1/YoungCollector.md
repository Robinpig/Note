## Introduction

前几篇分别讲了对象怎么复制（[Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)）、复制失败怎么办（[Evacuation Failure](/docs/CS/Java/JDK/JVM/GC/G1/EvacuationFailure.md)）、RSet 怎么合并成卡表（[RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)）。但一次真实的 G1 Young / Mixed 暂停并不是“worker 直接开始扫对象”，而是由 **`G1YoungCollector::collect()`** 串起的一整套任务图：

1. 暂停前先把 mutator 线程的 TLAB、SATB 队列、dirty card 日志、pin cache 清干净，才能算出可信的 CSet；
2. 用 `G1PrepareEvacuationTask` 建立本轮 `region_attr`、标记 Humongous 候选、给每个 Region 准备 RSet 扫描状态；
3. Initial CSet 转移时，worker 先 `G1RootProcessor.evacuate_roots()`，再按 RSet 合并后的卡表扫堆根，再扫 code roots，最后进入 `trim → steal → termination` 的引用处理循环；
4. Optional Evacuation 在同一暂停内按剩余时间反复“选组 → merge → 转移”；
5. 收尾分两批 `G1BatchedTask`：Cleanup 1 汇总结算、清卡表、恢复失败 Region；Cleanup 2 释放 CSet、redirty 卡片、释放 Humongous、重置 partial-array 状态。

这套任务图是理解“为什么某些工作能并行、某些必须先做”的关键。本页只聚焦**编排与根处理**；复制细节、失败恢复、RSet 合并分别以指针交回对应子册，不重复展开。

<div style="text-align: center;">

![G1 YoungCollector 一次暂停的任务图](./img/g1-young-collector-task-graph-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 YoungCollector 一次暂停的任务图：顶部是 collect() 的五段主干；中间是 G1BatchedTask 的 serial / parallel 执行模型；下方三列展开 pre batch task、post cleanup 1 与 cleanup 2 的子任务及触发条件。</p>

## Top-Level Sequence: collect() and the Five Stages

`G1YoungCollector::collect()` 是 STW 暂停的总入口。它先建立日志、JFR、MXBean、计时与校验的 RAII 作用域，再按固定顺序推进：

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录，节选）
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

| 阶段 | 入口 | Worker 形态 | 产出 |
| :-- | :-- | :-- | :-- |
| 1. Pre-evacuate | `pre_evacuate_collection_set()` | `G1PreEvacuateCollectionSetBatchTask` + 独立的 `G1PrepareEvacuationTask` | 刷新 TLAB / DCQS / pin cache；算出 CSet；建立 region attr 与 Humongous 候选；初始化 GC 分配 Region；准备 RSet 扫描 |
| 2. Initial Evacuation | `evacuate_initial_collection_set()` | `G1EvacuateRegionsTask`（`WorkerTask`） | 合并 initial CSet RSet 与日志缓冲到卡表；根扫描 + 堆根扫描 + code roots；复制可达对象；终止任务 |
| 3. Optional Evacuation | `evacuate_optional_collection_set()` | `G1EvacuateOptionalRegionsTask`，每轮 repeat | 按剩余暂停预算把 optional 组转成 CSet，重复 merge → scan → copy |
| 4. Post Cleanup 1 | `post_evacuate_cleanup_1()` | `G1PostEvacuateCollectionSetCleanupTask1` | 合并每 worker 统计、重算 used、采样候选 CardSet、清卡表、恢复 evacuation failure Region |
| 5. Post Cleanup 2 | `post_evacuate_cleanup_2()` | `G1PostEvacuateCollectionSetCleanupTask2` | 更新 derived pointer、Eager Reclaim Humongous、处理失败 Region、redirty 卡片、释放 CSet、resize TLAB、重置 partial-array 状态 |

`collect()` 在五段之外还做了两件容易被忽略的事：开头 `wait_for_root_region_scanning()` 等并发标记的 root regions 扫完，避免对象转移后与并发标记的状态冲突；结尾在 Concurrent Start 暂停中调用 `enqueue_candidates_as_root_regions()`，把 Old 候选 Region 直接作为并发标记的 root regions，因为它们的对象不会被正常标记遍历，而是留到后续 Mixed 处理。

### G1PrepareEvacuationTask 为什么不放进 BatchedTask

`G1PrepareEvacuationTask` 是在 `pre_evacuate_collection_set()` 中间单独 `run_task_timed()` 的 `WorkerTask`，不参与 `G1BatchedTask`。原因从它的工作内容能直接看出来：

- 它按 Region 并行遍历（`G1HeapRegionClaimer`），但必须在 `rem_set()->prepare_for_scan_heap_roots()` 和 `prepare_group_cardsets_for_scan()` **之后**运行，才能把刚准备好的 RSet 扫描状态与 `region_attr` 一次写全；
- 它顺手统计 Humongous 总数 / 候选数、采样 Humongous 的 CardSet 内存，并把结果回写 `G1CollectedHeap`（`set_humongous_stats`、`set_young_gen_card_set_stats`）；
- 每个 worker 的 CardSet 统计最后要在 `G1RareEvent_lock` 下累加，属于一次性汇总，不适合塞进无依赖顺序保证的 batched subtask。

它对应的 phase 是 `Register Regions`；内部细节见下一节。

## The Batched Task Framework: G1BatchedTask

G1 的许多收尾工作由许多小任务组成，单独起 `WorkerTask` 的开销比工作本身还大。JDK 25 用 `G1BatchedTask` 把多个 `G1AbstractSubTask` 打包成一次并行任务，并统一记录阶段耗时。

### 两种子任务：serial 与 parallel

`g1BatchedTask.hpp` 的注释把语义写得很清楚：

```cpp
// src/hotspot/share/gc/g1/g1BatchedTask.hpp（JDK 25 摘录，节选）
// During execution in workers, this class will make sure that the "serial"
// tasks are executed by a single worker exactly once, but different "serial"
// tasks may be executed in parallel using different workers. "Parallel" tasks'
// do_work() method may be called by different workers passing a different
// worker_id at the same time, but at most once per given worker_id.
//
// The constructor, destructor and the do_work() methods from different
// G1AbstractSubTasks may run in any order so they must not have any
// dependencies at all.
```

执行逻辑只有几行：

```cpp
// src/hotspot/share/gc/g1/g1BatchedTask.cpp（JDK 25 摘录）
void G1BatchedTask::work(uint worker_id) {
  int t = 0;
  while (try_claim_serial_task(t)) {
    G1AbstractSubTask* task = _serial_tasks.at(t);
    G1GCParPhaseTimesTracker x(_phase_times, task->tag(), worker_id);
    task->do_work(worker_id);
  }
  for (G1AbstractSubTask* task : _parallel_tasks) {
    G1GCParPhaseTimesTracker x(_phase_times, task->tag(), worker_id);
    task->do_work(worker_id);
  }
}
```

- **serial 任务**：用 `Atomic::fetch_then_add(&_num_serial_tasks_done, 1)` 领取下标，每个下标只执行一次；但多个 serial 任务可以分别被不同 worker 同时领走，所以 **batched 内没有执行顺序保证**。
- **parallel 任务**：每个参与的 worker 都按顺序执行全部 parallel 任务，拿到自己的 `worker_id`，自行按 `worker_id` 分片或 claim。
- **worker 数估算**：`num_workers_estimate()` 把所有 subtask 的 `worker_cost()` 求和后向上取整；`G1CollectedHeap::run_batch_task()` 实际取 `MAX2(1u, MIN2(estimate, workers()->active_workers()))`，再调用 `set_max_workers(num_workers)`，让需要预分配数组的 subtask（例如 `JavaThreadRetireTLABAndFlushLogs`）提前按 worker 数开好 per-worker 缓冲区。
- **空任务成本**：不耗时的任务返回 `G1AbstractSubTask::AlmostNoWork = 0.01`，避免一个几乎无工作的 serial 任务把 worker 估算抬高。

这也解释了 post cleanup 为什么要拆成 **Cleanup 1 与 Cleanup 2 两次 batch**：同一个 batch 内不允许依赖顺序，而 Cleanup 2 的 `FreeCollectionSetTask`、`RedirtyLoggedCardsTask` 依赖 Cleanup 1 已经 flush 完 per-worker 统计、清完卡表、恢复完失败 Region；拆成两次 `run_batch_task()` 就用两道 worker 栅栏把依赖关系表达出来了。

### BatchedTask 的构造与销毁不变量

- 每个 `G1AbstractSubTask` 在所属 batch 的构造函数里 `new`，由 batch 析构时统一 `delete`；
- 构造、`worker_cost()`、`set_max_workers()`、`do_work()`、析构之间有固定调用顺序（见 `g1BatchedTask.hpp` 注释），所以 subtask 可以在 `set_max_workers()` 中分配 per-worker 数组；
- 同一个 batch 内 subtask 之间必须无依赖；需要顺序的地方要么放在阶段之间的显式调用里，要么拆成两个 batch。

## Pre-Evacuate: Flush, Choose CSet, Prepare Regions

`pre_evacuate_collection_set()` 的顺序本身就是一组因果依赖：

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录，节选）
G1PreEvacuateCollectionSetBatchTask cl;
G1CollectedHeap::heap()->run_batch_task(&cl);
...
calculate_collection_set(evacuation_info, policy()->max_pause_time_ms());
...
ref_processor_stw()->start_discovery(false);
_evac_failure_regions.pre_collection(_g1h->max_num_regions());
_g1h->gc_prologue(false);
allocator()->init_gc_alloc_regions(evacuation_info);
rem_set()->prepare_for_scan_heap_roots();
_g1h->prepare_group_cardsets_for_scan();
...
G1PrepareEvacuationTask g1_prep_task(_g1h);
Tickspan task_time = run_task_timed(&g1_prep_task);
```

### G1PreEvacuateCollectionSetBatchTask

它只有两个 subtask：

| Subtask | 类型 | 干什么 | 记录阶段 |
| :-- | :-- | :-- | :-- |
| `JavaThreadRetireTLABAndFlushLogs` | parallel | 按 `G1JavaThreadsListClaimer` 分批领 Java 线程（每 worker 250 个线程）；逐个 `BarrierSet::make_parsable()` 刷延迟卡标记 → `retire_tlab()` → `concatenate_log_and_stats()` 拼接 DCQS 日志 → flush `G1RegionPinCache` | `RetireTLABsAndFlushLogs` |
| `NonJavaThreadFlushLogs` | serial | 遍历非 Java 线程，拼接其 dirty card 日志；断言非 Java 线程没有 pin 计数 | `NonJavaThreadFlushLogs` |

几个关键点：

- 构造函数先 `dirty_card_queue_set().set_mutator_refinement_threshold(SIZE_MAX)`，在暂停期间禁止 mutator 线程继续做精炼，避免“算 CSet 的同时队列又变了”；
- `make_parsable()` 必须在线程日志拼接前执行，先把线程本地 buffer 里的延迟卡标记刷成可解析状态；
- 析构函数发布 TLAB 统计、把 Java / 非 Java 线程的 `G1ConcurrentRefineStats` 相加写回 DCQS，并在 debug 下断言所有线程的 dirty card queue 为空；
- 最后用 `pending_cards = qset.num_cards()` 与 `_old_pending_cards` 的差算出本轮新增的 `thread_buffer_cards`，调用 `policy()->record_concurrent_refinement_stats(pending_cards, thread_buffer_cards)`，供后面 CSet 预算与年轻代 sizing 使用。

### calculate_collection_set 与后续准备

日志、TLAB、pin cache 都刷完后，才能安全地选出本轮 CSet：`calculate_collection_set()` 释放 mutator 的分配 Region，调用 `collection_set()->finalize_initial_collection_set()`；若是 Concurrent Start 暂停，再调用 `concurrent_mark()->pre_concurrent_start()` 重置标记状态、记录 TAMS、激活 SATB 队列。

后面的顺序也不能乱：

1. `ref_processor_stw()->start_discovery(false)`：开启 STW 引用发现；
2. `_evac_failure_regions.pre_collection(max_num_regions)`：为失败 Region 记录表预留容量；
3. `gc_prologue(false)`、`allocator()->init_gc_alloc_regions(evacuation_info)`：准备目标分配 Region；
4. `rem_set()->prepare_for_scan_heap_roots()` + `prepare_group_cardsets_for_scan()`：重置 chunk 扫描状态，把 CSet 组 CardSet 纳入本轮合并范围（细节见 [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)）；
5. `G1PrepareEvacuationTask`：遍历所有 Region，调用 `prepare_region_for_scan()`；对每个 Region 重置 RSet 扫描器、准备 `region_attr`；采样 Humongous CardSet 内存；筛选 Eager Reclaim 候选并注册 `is_humongous_candidate()`；
6. `DerivedPointerTable::clear()`（C2 / JVMCI）与 `allocation_failure_injector()->arm_if_needed()`。

### G1PrepareEvacuationTask：region attr 与 Humongous 候选

`G1PrepareRegionsClosure::do_heap_region()` 的骨架是：

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录，节选）
_g1h->rem_set()->prepare_region_for_scan(hr);
sample_card_set_size(hr);
if (!hr->is_starts_humongous()) {
  _g1h->register_region_with_region_attr(hr);
  return false;
}
uint index = hr->hrm_index();
if (humongous_region_is_candidate(hr)) {
  _g1h->register_humongous_candidate_region_with_region_attr(index);
  _worker_humongous_candidates++;
} else {
  _g1h->register_region_with_region_attr(hr);
}
```

`humongous_region_is_candidate()` 的判定条件值得记住：

- 对象不能已死（`!is_obj_dead`）；
- 该 Region 的 RSet 必须是 `Complete`（否则无法确认所有引用都已记录）；
- Region 不能有 pinned 对象；
- 对象必须是 `typeArray`，且 `is_potential_eager_reclaim_candidate(region)` 为 true。

前两条与并发标记的安全约束有关，最后一条是 G1 对 Eager Reclaim 的一贯限制：只提名无引用字段的 `typeArray`，否则回收时还得清理它的 RSet 条目；`typeArray` 的元数据内置、不会进 mark stack，因此即使它在并发标记开始前分配也可以安全提名。详细回收路径见 [Humongous](/docs/CS/Java/JDK/JVM/GC/G1/Humongous.md) 与 [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)。

## Evacuation Workers: Root Scan, Queue, Termination

Initial Evacuation 的入口是 `evacuate_initial_collection_set()`：

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录，节选）
rem_set()->merge_heap_roots(true /* initial_evacuation */);
...
G1RootProcessor root_processor(_g1h, num_workers);
G1EvacuateRegionsTask g1_par_task(_g1h, per_thread_states, task_queues(),
                                  &root_processor, num_workers,
                                  has_optional_evacuation_work);
task_time = run_task_timed(&g1_par_task);
...
rem_set()->complete_evac_phase(has_optional_evacuation_work);
```

`merge_heap_roots(true)` 先把 young 共享 CardSet、CSet 候选组、Humongous Eager Reclaim 候选和剩余 DCQS 日志缓冲统一标脏到卡表，因此 worker 开始扫根时卡表已经就绪。`G1RootProcessor` 的析构时间减去 `G1EvacuateRegionsTask` 的时间，就是日志里的 `NMethod List Cleanup`（STW two-phase nmethod root processing 的收尾）。

### Worker 生命周期：G1EvacuateRegionsBaseTask

`G1EvacuateRegionsTask` 与 `G1EvacuateOptionalRegionsTask` 共享基类 `G1EvacuateRegionsBaseTask`：

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录，节选）
void work(uint worker_id) {
  start_work(worker_id);
  {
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

每个 worker 做四件事：

1. **认领 pinned Region**：只有一个 worker 通过 `Atomic::cmpxchg` 抢到 `_pinned_regions_recorded=false→true`，遍历当前 CSet increment，把 `has_pinned_objects()` 的 Region 记为 evacuation failed（`cause_pinned=true`）。即使没有 Java 引用指向被 pin 的 `typeArray`，也必须登记，否则失败 Region 会漏掉；
2. **绑定引用发现器**：把 `G1ParScanThreadState` 的扫描闭包指向 `ref_processor_stw()`；
3. **`scan_roots`**：initial 任务依次做 `RootProcessor.evacuate_roots()` → `rem_set()->scan_heap_roots()`（`ScanHR`）→ `rem_set()->scan_collection_set_code_roots()`（`CodeRoots`）；optional 任务则做 `scan_heap_roots(OptScanHR)` → `scan_collection_set_code_roots(OptCodeRoots)` → `scan_collection_set_optional_roots()`（从 initial 阶段暂存的 optional 引用）；
4. **`evacuate_live_objects`**：进入 `G1ParEvacuateFollowersClosure` 循环，先 `pss->trim_queue()`，然后反复 `pss->steal_and_trim_queue(&task_queues)`，直到 `TaskTerminator::offer_termination()` 同意终止；`term_time` 与 `term_attempts` 分别记到 `Termination` / `OptTermination`。

`G1EvacuateRegionsTask` 还会在 `start_work` / `end_work` 记录每个 worker 的 `GCWorkerStart` / `GCWorkerEnd`。

### ScannerTask：三种可转移的队列项

`G1ScannerTasksQueue` 的类型是 `OverflowTaskQueue<ScannerTask, mtGC>`，集合 `G1ScannerTasksQueueSet` 是 `GenericTaskQueueSet`。`ScannerTask` 不只有引用指针，而是三种形态：

- `oop*` / `narrowOop*`：待处理的引用槽地址；
- `PartialArrayState*`：大对象数组的“分段扫描任务”。

`G1ParScanThreadState::dispatch_task()` 按类型分流：

```cpp
// src/hotspot/share/gc/g1/g1ParScanThreadState.cpp（JDK 25 摘录）
void G1ParScanThreadState::dispatch_task(ScannerTask task, bool stolen) {
  verify_task(task);
  if (task.is_narrow_oop_ptr()) {
    do_oop_evac(task.to_narrow_oop_ptr());
  } else if (task.is_oop_ptr()) {
    do_oop_evac(task.to_oop_ptr());
  } else {
    do_partial_array(task.to_partial_array_state(), stolen);
  }
}
```

队列本身是 `OverflowTaskQueue`：本地队列满时进入 overflow 栈，`trim_queue_to_threshold()` 先把 overflow 全部弹出，能重新入队就入队，否则立即 `dispatch_task(task, false)`；然后按阈值从本地队列处理，直到 overflow 清空。`steal_and_trim_queue()` 则从其他 worker 偷任务，处理后再 `trim_queue()` 把新产生的任务清掉，避免无限堆积。

### 大对象数组：PartialArrayState 与分段扫描

复制完一个 `objArray` 后，`do_iterate_object()` 不会在当前 worker 里一口气扫完整个数组，而是调用 `start_partial_objarray(old, obj)`：

```cpp
// src/hotspot/share/gc/g1/g1ParScanThreadState.cpp（JDK 25 摘录，节选）
size_t array_length = to_array->length();
size_t initial_chunk_size =
  _partial_array_splitter.start(_task_queue, nullptr, to_array, array_length);
...
to_array->oop_iterate_range(&_scanner, 0, checked_cast<int>(initial_chunk_size));
```

- `PartialArraySplitter::start(...)` 创建一个 `PartialArrayState`（源 / 目标数组、长度、下一个未扫描下标、引用计数），把若干个分段任务放入 `_task_queue`，返回当前 worker 先处理的初始分段长度；
- 后续 worker 处理 `PartialArrayState*` 时进入 `do_partial_array()`：

```cpp
// src/hotspot/share/gc/g1/g1ParScanThreadState.cpp（JDK 25 摘录，节选）
objArrayOop to_array = objArrayOop(state->destination());
PartialArraySplitter::Claim claim =
  _partial_array_splitter.claim(state, _task_queue, stolen);
G1HeapRegionAttr dest_attr = _g1h->region_attr(to_array);
G1SkipCardEnqueueSetter x(&_scanner, dest_attr.is_new_survivor());
to_array->oop_iterate_range(&_scanner,
                            checked_cast<int>(claim._start),
                            checked_cast<int>(claim._end));
```

- `claim()` 原子递增状态的 `_index`，领取一段 `[start, end)`，并视需要继续往队列补分段任务；`stolen` 用来通知 splitter 这个任务是被偷来的，便于调整后续分段大小（偷任务说明其他 worker 空闲，可以切细一点）；
- `G1SkipCardEnqueueSetter` 在目标为新 Survivor 时跳过 card enqueue，避免把 young 内部引用写进 RSet；
- `PartialArrayState` 由 CHeap 的 arena 管理（`PartialArrayStateManager`），所有状态在整个暂停结束后于 Cleanup 2 的 `ResetPartialArrayStateManagerTask` 统一重置。之所以能“一键重置”，是因为状态由每个 allocator 的 arena 分配；即使队列被丢弃或暂停提前失败，也不必逐个追踪释放。

一个容易忽略的细节：`PartialArrayState` 的 `_source` 在对象数组复制后可能已经失效，实际处理只使用 `destination()` 与 `oop_iterate_range`；`start()` 传入 `nullptr` 作为源，也是因为这个阶段扫描的是新地址上的数组。

## Root Processing: G1RootProcessor and Closure Sets

根扫描是暂停内最容易被低估的部分。`G1RootProcessor` 不是简单遍历几个根列表，而是一个带 `SubTasksDone` 与 `StrongRootsScope` 的并行协调器。

### 根的遍历顺序

`G1RootProcessor::evacuate_roots(pss, worker_id)` 在一次 `ExtRootScan` 计时内做三件事：

1. **`process_java_roots()`**：
   - `ThreadRoots`：`Threads::possibly_parallel_oops_do(is_par, strong_oops, strong_nmethods)`，处理 Java 线程栈、寄存器、JNI handle 等；同时把 nmethod 里的 oop 交给 `NMethodClosure`；
   - 用一个 `try_claim_task` 抢 `G1RP_PS_ClassLoaderDataGraph_oops_do`；抢到的 worker 在 `CLDGRoots` 下调用 `ClassLoaderDataGraph::roots_cld_do(strong_clds, weak_clds)`；
2. **`process_vm_roots()`**：遍历 `OopStorageSet::StrongId` 的每个强 OopStorage，分别记到 `StrongOopStorageSetRoots + index` 的阶段里；
3. **CM RefProcessor 根**：`try_claim_task(G1RP_PS_refProcessor_oops_do)` 的 worker 在 `CMRefRoots` 下调用 `_g1h->ref_processor_cm()->weak_oops_do(closures->strong_oops())`。这些是并发标记发现、还没处理完的引用列表，必须把其中对象当作强根保活到标记结束；
4. 最后 `all_tasks_claimed(G1RP_PS_CodeCache_oops_do)` 确认 CodeCache 根已处理（CodeCache 已在 Java roots 的 nmethod 路径中扫过）。

`SubTasksDone` 保证每个“只需做一次”的根集合（CLDG、CM ref、CodeCache）不会被每个 worker 重复执行；而线程根、OopStorage 强根天然可以按线程 / storage 并行。

### 三种根闭包组合

`G1RootClosures` 是根扫描的闭包集合抽象：`strong_oops()`、`strong_clds()`、`weak_clds()`、`strong_nmethods()`；`G1EvacuationRootClosures` 额外有 `weak_nmethods()`。`create_root_closures()` 按暂停类型选择具体实现：

```cpp
// src/hotspot/share/gc/g1/g1RootClosures.cpp（JDK 25 摘录，节选）
if (g1h->collector_state()->in_concurrent_start_gc()) {
  if (ClassUnloadingWithConcurrentMark) {
    res = new G1ConcurrentStartMarkClosures<false>(g1h, pss);
  } else {
    res = new G1ConcurrentStartMarkClosures<true>(g1h, pss);
  }
} else {
  res = new G1EvacuationClosures(g1h, pss, process_only_dirty_klasses);
}
```

| 场景 | 闭包实现 | strong oops | strong / weak CLD | strong / weak nmethod |
| :-- | :-- | :-- | :-- | :-- |
| 普通 Young / Mixed（非 Concurrent Start） | `G1EvacuationClosures` | `G1SharedClosures<false>::_oops` | 同一个 `G1CLDScanClosure` | 同一个 `G1NMethodClosure` |
| Concurrent Start + 类卸载 | `G1ConcurrentStartMarkClosures<false>` | `G1SharedClosures<true>::_oops`（标记） | strong 用 `<true>` 的 CLD 闭包，weak 用 `<false>` 的 CLD 闭包 | strong 用 `<true>` 的 nmethod 闭包，weak 用 `<false>` 的 |
| Concurrent Start 关闭类卸载 | `G1ConcurrentStartMarkClosures<true>` | `G1SharedClosures<true>::_oops` | strong / weak 都用 `<true>` | strong / weak 都用 `<true>` |

`G1SharedClosures<should_mark>` 里实际有三个 `G1ParCopyClosure`、一个 CLD 扫描闭包和一个 nmethod 闭包：

```cpp
// src/hotspot/share/gc/g1/g1SharedClosures.hpp（JDK 25 摘录）
template <bool should_mark>
class G1SharedClosures {
public:
  G1ParCopyClosure<G1BarrierNone, should_mark> _oops;
  G1ParCopyClosure<G1BarrierCLD,  should_mark> _oops_in_cld;
  G1ParCopyClosure<G1BarrierNoOptRoots, should_mark> _oops_in_nmethod;
  G1CLDScanClosure                _clds;
  G1NMethodClosure                _nmethods;
};
```

三个 `G1ParCopyClosure` 的差异在 barrier 模板参数：

- `G1BarrierNone`：普通 oop 根，转移后不需要额外 barrier；
- `G1BarrierCLD`：来自 CLD 的引用，转移后要执行 `do_cld_barrier()`，维护类加载器的引用追踪；
- `G1BarrierNoOptRoots`：nmethod 内嵌 oop 专用，故意不把引用记进 optional region roots——nmethod 本身已由 Region 的 `G1CodeRootSet` 记录，若再记一次会让多个线程并发改同一个非字对齐 oop，可能造成 word tearing。

`should_mark` 是 Concurrent Start 的关键：Concurrent Start 同时要“转移年轻代”并“为即将开始的并发标记建立初始标记”，所以根闭包除复制外还要 `mark_object(obj)`；普通 Young GC 只需复制，不需要 mark。

### 强 / 弱 nmethod 的交错处理

Concurrent Start + 类卸载时，nmethod 分两类：

- **strong nmethod**：从线程栈帧可达。对它执行 `strong_nmethods()`：转移其内嵌 oop、修正地址、**并标记**，从而保住这些 oop 和它们所属的类；
- **weak nmethod**：只从 `G1CodeRootSet` 可达。对它执行 `weak_nmethods()`：只转移和修正，**不标记**，因此其引用的类可能被卸载。

G1 不在“全部 strong 做完”与“全部 weak 做完”之间设全局栅栏，而是通过 nmethod 自身的 claimed 协议交错处理：nmethod 先被 weak claim，之后若发现它其实是强可达，可以再被 strong claim 做 mark（见 `nmethod.hpp` 的 `oops_do_process_weak` / `oops_do_process_strong`）。这样避免一个慢线程拖住所有其他线程，提高并行利用率；代价是同一个 nmethod 可能被访问两次，但每次的职责是幂等的。

根闭包最终把引用交给 `G1ParCopyClosure::do_oop_work()`：对象在 CSet 就复制 / 读转发指针写回，不在 CSet 就按 `should_mark` 标记、Humongous 候选调用 `set_humongous_is_live()`、optional 对象调用 `remember_root_into_optional_region()`。复制细节与 PLAB 路径已在 [Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md) 展开，这里不重复。

<div style="text-align: center;">

![G1 根处理与 worker 任务循环](./img/g1-root-scan-worker-sketch.svg)

</div>

<p style="text-align: center;">图 2. G1 根处理与 worker 任务循环：左上 G1RootProcessor 的根集合与扫描顺序；右上三种闭包组合；中间 worker 的 scan_roots → trim → steal → TaskTerminator 循环；下方是 ScannerTask 三种形态、PartialArrayState 分段扫描与 per-worker 资源。</p>

## Post-Evacuation: Cleanup 1 and Cleanup 2

Initial 与 optional 转移全部结束后，`post_evacuate_collection_set()` 按顺序执行：

```text
process_discovered_references(per_thread_states)   // STW 引用处理，可能继续复制可达 referent
WeakProcessor::weak_oops_do(workers, is_alive, keep_alive)
allocator()->release_gc_alloc_regions(evacuation_info)
post_evacuate_cleanup_1(per_thread_states)         // G1BatchedTask #1
post_evacuate_cleanup_2(per_thread_states, evacuation_info)  // G1BatchedTask #2
if concurrent start: enqueue_candidates_as_root_regions()
_evac_failure_regions.post_collection()
rebuild_free_region_list()
prepare_for_mutator_after_young_collection()
gc_epilogue(false)
expand_heap_after_young_collection()
```

引用处理必须在释放 GC 分配 Region 之前，因为引用处理可能还要复制对象；`enqueue_candidates_as_root_regions()` 放在两个 cleanup 之后，确保所有 Region 状态已经稳定。

### Cleanup 1：统计、清卡表、恢复失败 Region

`G1PostEvacuateCollectionSetCleanupTask1` 的 subtask 由是否发生 evacuation failure 动态决定：

| Subtask | 类型 | 触发条件 | 工作内容 | 阶段 tag |
| :-- | :-- | :-- | :-- | :-- |
| `MergePssTask` | serial | 总是 | `_per_thread_states->flush_stats()`：把每个 worker 的 `G1ParScanThreadState` 统计、redirty buffers、surviving words 汇总到共享结构 | `MergePSS` |
| `RecalculateUsedTask` | serial | 总是 | `update_used_after_gc(evac_failed)`；若此前 `allocation_failed`，重置 `G1GCAllocationFailureInjector` | `RecalculateUsed` |
| `SampleCollectionSetCandidatesTask` | serial | `should_sample_collection_set_candidates()` | 汇总 `from_marking_groups` 与 `retained_groups` 的 CardSet 内存统计，写入 `G1CollectedHeap` 供周期汇总 | `SampleCollectionSetCandidates` |
| `G1ClearCardTableTask` | parallel | 总是 | 由 `rem_set()->create_cleanup_after_scan_heap_roots_task()` 创建，清空 `_all_dirty_regions` 的卡表（见 [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)） | `ClearCardTable` |
| `RestoreEvacFailureRegionsTask` | parallel | `has_regions_evac_failed()` | 把失败 Region 的 self-forward 对象恢复原 mark word（`RemoveSelfForwards`）；按 `G1RestoreRetainedRegionChunksPerWorker` 计算并行度，按 chunk 原子 claim | `RestoreEvacuationFailedRegions` |

注意 `MergePssTask`、`RecalculateUsedTask`、`SampleCollectionSetCandidatesTask` 虽然都是 serial，但由不同 worker 并发执行；因此它们之间不能有依赖：`RecalculateUsedTask` 读的是已更新的 used 统计，`Sample...` 只读候选组，`MergePssTask` 只 flush per-worker 统计，各自独立。如果有“先 flush 再 sample”这种依赖，就必须拆到 Cleanup 2 或显式调用里。

`RestoreEvacFailureRegionsTask` 的 `worker_cost()` 是 `(chunks_per_region / G1RestoreRetainedRegionChunksPerWorker) × num_failed_regions`，它用 `CHeapBitMap` 建一张 `total_chunks = num_chunks_per_region × num_failed_regions` 的位图，worker 从 `worker_id * total_chunks / total_workers` 开始环形扫描并 `claim_chunk()`，保证每个 chunk 恰好恢复一次；恢复完成后对象才能被 Cleanup 2 的释放逻辑安全处理。

### Cleanup 2：释放 CSet 与收尾

`G1PostEvacuateCollectionSetCleanupTask2` 同样按条件装配：

| Subtask | 类型 | 触发条件 | 工作内容 | 阶段 tag |
| :-- | :-- | :-- | :-- | :-- |
| `UpdateDerivedPointersTask` | serial | `COMPILER2_OR_JVMCI` | `DerivedPointerTable::update_pointers()`，修正 derived pointer | `UpdateDerivedPointers` |
| `EagerlyReclaimHumongousObjectsTask` | serial | `has_humongous_reclaim_candidates()` | 遍历堆，对无引用、未被标活的 Humongous 候选整组释放；析构时从 old gen 集合与 summary bytes 中扣除 | `EagerlyReclaimHumongousObjects` |
| `ResetPartialArrayStateManagerTask` | serial | 总是 | 重置 `partial_array_state_manager()`，必须在 Cleanup 1 已销毁所有相关 allocator 之后执行 | `ResetPartialArrayStateManager` |
| `ProcessEvacuationFailedRegionsTask` | parallel | `has_regions_evac_failed()` | 失败 Region 要么清 bitmap（不保留），要么更新 TAMS 与 live bytes（retained，后续并发标记会穿过它） | `ProcessEvacuationFailedRegions` |
| `RedirtyLoggedCardsTask` | parallel | 总是 | 消费 per-worker `rdc_buffers`：把“不会在本轮被释放的 Region”中的卡重新置 dirty；被释放的 CSet Region 卡直接丢弃 | `RedirtyCards` |
| `ResizeTLABsTask` | parallel | `UseTLAB && ResizeTLAB` | 按 `G1JavaThreadsListClaimer` 分批遍历 Java 线程，调用 `thread->tlab().resize()` | `ResizeThreadLABs` |
| `FreeCollectionSetTask` | parallel | 总是 | 按 `collection_set_par_iterate_all()` 并行释放 CSet Region：成功搬空的 Region 归还 free list；失败 / retained Region 按类型处理；汇总 before / after used bytes；析构函数执行 `clear_collection_set()` 并记录 `serial_free_cset_time` | `FreeCollectionSet` / `YoungFreeCSet` / `NonYoungFreeCSet` |

几个依赖细节：

- `EagerlyReclaimHumongousObjectsTask` 的任务类析构函数记录 `remove_from_old_gen_sets` 与 `decrement_summary_bytes`，所以它的回收统计在 batch 析构时统一生效；
- `ProcessEvacuationFailedRegionsTask` 中 `clear_mark_data` 的判断是 `!in_concurrent_start_gc() || should_retain_evac_failed_region(r)`：普通 Young GC 或最终放弃保留时清 bitmap；Concurrent Start 且要保留的 Region 则把 TAMS 推到当前 top，并把 live bytes 写回 CM 统计，让后续并发标记把它当作 root region 穿过；
- `RedirtyLoggedCardsTask` 的 worker 用 `Atomic::cmpxchg` 从 `_rdc_buffers[index]._head` 逐个摘取 buffer，遇到竞争就切换下一个 buffer list；`RedirtyLoggedCardTableEntryClosure` 只对 `!will_become_free(hr)` 的卡置 dirty；
- `FreeCollectionSetTask` 的 `worker_cost()` 等于 `collection_set()->region_length()`，并行度随 CSet 大小增长；它在析构函数里才 `clear_collection_set()`，确保并行遍历时 CSet 列表仍然有效。

## Per-Worker Resources and Optional Roots

`G1ParScanThreadState` 是每个 worker 的工作台，除了队列 / PLAB 外，还持有几张容易被忽略的结构：

| 字段 | 类型 | 作用 |
| :-- | :-- | :-- |
| `_task_queue` | `G1ScannerTasksQueue*` | 本地扫描任务队列（oop* / narrowOop* / PartialArrayState）；支持 overflow 与窃取 |
| `_rdc_local_qset` | `G1RedirtyCardsLocalQueueSet` | 线程本地 redirty card staging 区；`flush()` 返回 `BufferNodeList`，供 Cleanup 2 的 `RedirtyLoggedCardsTask` 使用 |
| `_closures` | `G1EvacuationRootClosures*` | 由 `create_root_closures()` 创建的本 worker 闭包集合 |
| `_plab_allocator` | `G1PLABAllocator*` | 复制目标空间分配；PLAB 用尽时进入 slow path |
| `_partial_array_splitter` | `PartialArraySplitter` | 大对象数组分段扫描；与全局 `PartialArrayStateManager` 配合 |
| `_oops_into_optional_regions` | `G1OopStarChunkedList*` | 每个 optional Region 一个 `G1OopStarChunkedList`，存 initial 阶段发现但指向 optional Region 的根 / 引用 |
| `_string_dedup_requests` | `StringDedup::Requests` | 复制过程中发现的 String dedup 候选，由 `G1StringDedup` 异步消费 |
| `_evac_failure_regions` / `_evacuation_failed_info` | 失败记录 | 记录本 worker 失败的 Region、失败对象与 pin 原因 |
| `_surviving_young_words` | `size_t*` | 按 age index 累计本 worker 复制到 young 的字节数，最终汇入 `AgeTable` |

`G1ParScanThreadStateSet` 则代表整组 worker：

```cpp
// src/hotspot/share/gc/g1/g1ParScanThreadState.hpp（JDK 25 摘录，节选）
class G1ParScanThreadStateSet : public StackObj {
  G1CollectedHeap* _g1h;
  G1CollectionSet* _collection_set;
  G1RedirtyCardsQueueSet _rdcqs;
  G1ParScanThreadState** _states;
  BufferNodeList* _rdc_buffers;
  size_t* _surviving_young_words_total;
  uint _num_workers;
  bool _flushed;
  G1EvacFailureRegions* _evac_failure_regions;
};
```

`flush_stats()` 遍历每个 worker 的 state，把 `rdc_local_qset` 的结果写到 `_rdc_buffers[worker_id]`，把 `surviving_young_words` 累加到 `_surviving_young_words_total`，把 copied bytes 计入 `EvacInfo`；然后 `_flushed=true` 防止重复 flush。`rdc_buffers()` 与 `surviving_young_words()` 后续分别交给 `RedirtyLoggedCardsTask` 和 `FreeCollectionSetTask`，这就是“worker 状态 → 全局后处理”的数据流。

### G1OopStarChunkedList：optional Region 的引用暂存

`G1OopStarChunkedList` 内部维护四条 `ChunkedList`：`oop*` / `narrowOop*` 的 roots 与非 roots 各一条；两者的区别是：

- `push_root(oop*)`：来自根 / 根闭包发现、指向 optional Region 的引用；
- `push_oop(oop*)`：卡表 / RSet 扫描过程中发现的普通引用，指向 optional Region。

`oops_do(OopClosure* obj_cl, OopClosure* root_cl)` 在扫描 optional Region 时把 roots 交给 `root_cl`、普通引用交给 `obj_cl`，因为根引用的处理可能需要 additional marking 或特殊 barrier，而普通引用按普通扫描处理。这个结构与 RSet 页里 `remember_root_into_optional_region()` / `remember_reference_into_optional_region()` 的两个方法一一对应。

## Observability and Tuning

### 看哪些日志与阶段

```bash
# 每次暂停的任务耗时与并行阶段（Pre/Post batch、MergeRS、ScanHR、ObjCopy、Termination、Cleanup1/2）
-Xlog:gc+phases=debug

# worker 数与任务分配
-Xlog:gc+task=debug

# 暂停前 TLAB 退役、DCQS 日志拼接与精炼统计
-Xlog:gc+remset=debug,gc+refine=debug

# 失败 Region 恢复与 pin 相关统计
-Xlog:gc+phases=debug,gc+ergo+cset=debug

# 查看相关 flag 最终值
java -XX:+PrintFlagsFinal -version | grep -E 'G1RestoreRetainedRegionChunksPerWorker|G1NumCollectionsKeepPinned|ResizeTLAB|UseTLAB|ParallelGCThreads'
```

`gc+phases=debug` 中与本页直接对应的阶段名：

| 阶段 | 对应工作 | 正常预期 | 值得排查的信号 |
| :-- | :-- | :-- | :-- |
| `Pre Evacuate Prepare` | `G1PreEvacuateCollectionSetBatchTask` | 随 Java 线程数线性变化，通常很小 | 偏高说明线程数多、日志缓冲填充或 TLAB 退役抖动 |
| `Prepare Concurrent` | `concurrent_mark()->pre_concurrent_start()` | 仅 Concurrent Start 出现 | 偏高看标记栈 / root region 初始化 |
| `Prepare Heap Roots` | `prepare_for_scan_heap_roots` + `prepare_group_cardsets_for_scan` | 与 CSet 组数量相关 | 偏高看 CSet 分组与 CardSet 数量 |
| `Register Regions` | `G1PrepareEvacuationTask` | 与 Region 总数、Humongous 数量相关 | 偏高看 Region 数与 Humongous 扫描 |
| `Ext Root Scan` | `G1RootProcessor::evacuate_roots` | 其中 `Thread Roots`、`CLDG Roots`、`CM Ref Roots`、强 OopStorage 子阶段可细分 | 若 `CM Ref Roots` 高，检查并发标记是否被拖慢或引用列表积压 |
| `Scan Heap Roots` / `Scan HR` | `scan_heap_roots()` | 见 [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md) 的 `MergeRS` / `ScanHR` | 主导成本时先看合并卡数而非根扫描 |
| `Code Roots` | CodeRoot 扫描 | 与 CSet Region 的 code roots 数量相关 | 偏高检查 nmethod / CodeCache 压力 |
| `Termination` / `Opt Termination` | `TaskTerminator::offer_termination()` | 正常只有末尾几毫秒 | 偏高说明任务不均衡，可能被单个大对象数组 / 大图拖尾 |
| `Post Evacuate Cleanup 1` / `2` | 两批 batched task | 随 CSet 大小与失败 Region 数变化 | 分别看子阶段定位到 `Clear Card Table`、`Free Collection Set`、`Redirty Cards` 等 |
| `Free Collection Set` / `Young Free CSet` / `Non Young Free CSet` | `FreeCollectionSetTask` | 与 CSet Region 数相关 | 偏高先看 CSet 是否过大、Young/Old 占比 |
| `Redirty Cards` | `RedirtyLoggedCardsTask` | 与 `_rdc_buffers` 条目数相关 | 偏高说明扫描过程中写后屏障重入队多，或 optional 尝试多 |
| `Resize Thread LABs` | `ResizeTLABsTask` | 随 Java 线程数变化 | 线程数很多时可观察是否成为固定成本 |

### 调优判断

1. **先看 worker 数**：`gc+task=debug` 中 `Using N workers of M for evacuation` 给出实际 worker 数；如果活跃 worker 远小于 CPU 核数，检查 `ActiveProcessorCount`、容器配额与 `ParallelGCThreads`，不要先调 G1 参数。
2. **`G1RestoreRetainedRegionChunksPerWorker` 只影响失败恢复并行度**：它把每个失败 Region 按 chunk 切给 worker（`G1CollectedHeap::get_chunks_per_region()` 随 Region 大小变化），默认值面向常见 Region 尺寸；只有日志显示 `Restore Evacuation Failed Regions` 成为异常大头时才值得评估，且必须先处理频繁 evacuation failure 的根因。
3. **任务不均衡优先查大对象数组与并行度**：`Termination` 偏高而 `Scan Heap Roots` / `Object Copy` 不大时，往往是某个 worker 拿到的 `PartialArrayState` 过大，或 CSet 组切分不均；先看是否有超大对象数组、大量 optional 组或极少的活跃 worker。
4. **Cleanup 2 的 `Redirty Cards` 高不是独立问题**：它与 `ScanHR` 中 `enqueue_card_if_tracked()` 的次数同源；如果同时看到 optional 反复尝试或 evacuation failure 多，先按 [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md) 与 [Evacuation Failure](/docs/CS/Java/JDK/JVM/GC/G1/EvacuationFailure.md) 的路径分析，而不是调 `ParallelGCThreads`。
5. **不要混淆 `G1BatchedTask` 的 serial 与“单线程阶段”**：serial subtask 之间可以并行，日志中看到同一 batch 内多个阶段同时有 worker 时间是正常的；判断瓶颈要看每个子阶段的 worker 时间之和与墙钟时间之比。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)
- [G1 Evacuation Failure](/docs/CS/Java/JDK/JVM/GC/G1/EvacuationFailure.md)
- [G1 RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)
- [G1 并发精炼](/docs/CS/Java/JDK/JVM/GC/G1/Refinement.md)
- [G1 暂停状态机](/docs/CS/Java/JDK/JVM/GC/G1/PauseStateMachine.md)

## References

1. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
2. [JEP 423: Region Pinning for G1](https://openjdk.org/jeps/423)
3. [JEP 475: Late Barrier Expansion for G1](https://openjdk.org/jeps/475)