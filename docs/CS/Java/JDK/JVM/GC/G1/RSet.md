## Introduction

G1 的写后屏障只做“标脏 card + 入队”，真正的跨 Region 引用提取由**并发精炼（Concurrent Refinement）**完成：DCQS 生产者-消费者模式在 JDK 25 中保持不变。

```text
mutator store
  └─ G1BarrierSet::write_ref_field_post()
       ├─ young card?  → 直接返回（年轻代内部引用不入队）
       └─ 非 young 卡   → 标 dirty，enqueue 到线程本地 G1DirtyCardQueue
                              └─ 队列满 / 线程退出 → 提交到 G1DirtyCardQueueSet（DCQS）
                                                     └─ 并发精炼线程取出 completed buffer
                                                          └─ G1RemSet::refine_card_concurrently()
                                                               └─ 扫描 card 内对象 → 目标 Region RSet.add_reference()
```

<div style="text-align: center;">

![G1 RSet 精炼链路](./img/g1-rset-refine-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 RSet 精炼链路：左侧 mutator 的写后屏障把 dirty card 推入线程本地队列并提交 DCQS；中间 primary/secondary 精炼线程按预算消费；右侧 `refine_card_concurrently` 把跨 Region 引用写入候选组共享的 `G1CardSet`，容器按 InlinePtr → ArrayOfCards → Howl → Full 粗化。</p>

> [!NOTE]
> **版本口径：JDK 25 基线**（`jdk-25.0.5-ga`）。JDK 25 仍是 **DirtyCardQueueSet（DCQS）生产者-消费者模式**：写屏障 enqueue → refinement thread dequeue → `G1RemSet::refine_card_concurrently()`。JDK 26 的 **JEP 522**（G1 GC: Improve Throughput by Reducing Synchronization）才引入第二张卡表：写屏障无同步地标脏当前卡表，精炼线程在另一张卡表上工作，必要时原子交换；那是基线之后的前瞻。下文按 JDK 25 的 DCQS 机制描述。

## RSet 的表示：G1CardSet 与 Container 逐级粗化

JDK 25 中每个 Region 的记忆集对象是 `G1HeapRegionRemSet`（`gc/g1/g1HeapRegionRemSet.hpp`）。它自身只保留：

- `G1CodeRootSet _code_roots`：指向该 Region 的 nmethod 代码根集合；
- `G1CSetCandidateGroup* _cset_group`：所属候选组；
- `G1HeapRegion* _hr`：所属 Region；
- `RemSetState _state`：`Untracked / Updating / Complete`。

真正的 card 集合 `card_set()` 来自 `G1CSetCandidateGroup`：同一候选组内的 Region 共享一个 `G1CardSet`，`add_reference()` 把 `from` 地址换算成 group 内的 region index + card index 后加入共享集合。JDK 25 中同一组 Region 会被安排在同一轮 Evacuation 一起回收，组内互相引用不需要记录，因此共享 CardSet 既省去重复记录，也减少每个 Region 独立维护 CHT 节点的内存开销。

```cpp
// src/hotspot/share/gc/g1/g1HeapRegionRemSet.inline.hpp（JDK 25 摘录）
void G1HeapRegionRemSet::add_reference(OopOrNarrowOopStar from, uint tid) {
  assert(is_added_to_cset_group(), "pre-condition");
  assert(_state != Untracked, "must be");

  uint cur_idx = _hr->hrm_index();
  uintptr_t from_card = uintptr_t(from) >> CardTable::card_shift();

  if (G1FromCardCache::contains_or_replace(tid, cur_idx, from_card)) {
    return;
  }
  card_set()->add_card(to_card(from));
}
```

`G1FromCardCache` 是每个 worker 的最近 card 去重缓存，避免在密集引用场景中对同一 card 反复执行 `add_card()`。

`G1CardSet`（`gc/g1/g1CardSet.hpp`）的主存储是一个 `G1CardSetHashTable`（`ConcurrentHashTable`），值为 `ContainerPtr`；低两位编码 container 类型：

| 状态 | 低两位编码 | 含义 |
| :-- | :--: | :--- |
| `ContainerInlinePtr` | `00` | 少量 card 直接编码在 `ContainerPtr` 的高位里 |
| `ContainerArrayOfCards` | `01` | 连续数组保存 card index |
| `ContainerHowl` | `11` | 一个 `ContainerPtr` 数组，每个子项覆盖子区间；子项可进一步粗化成 BitMap / Full |
| `Full` | `...11111` | 覆盖的整个区域都算脏，不再记录具体 card |
| `ContainerBitMap` | `10` | 位图；只作为 Howl 内部子容器出现，不作为顶层 container 覆盖整个 Region |

粗化顺序在源码注释里写得很明确：

- 顶层：`ContainerInlinePtr → ContainerArrayOfCards → ContainerHowl → Full`
- Howl 内部：`Free → ContainerInlinePtr → ContainerArrayOfCards → ContainerBitMap → Full`

也就是说，**refinement 不是“把 coarse 降级成 fine”**，而是把新发现的 card 通过 `add_card()` 逐步加入目标 Region 的 `G1CardSet`；装不下时按上表向更粗的 container 升级（coarsen）。GC 时遍历 RSet 会把 container 中的 card 批量 merge 到 card table；container 越粗，记录越省内存，但扫描时可能覆盖更大的范围。

## 精炼线程模型

`G1ConcurrentRefine`（`gc/g1/g1ConcurrentRefine.hpp`）持有 `G1ConcurrentRefineThreadControl _thread_control`（最大线程数来自 `-XX:G1ConcRefinementThreads`，0 表示按 `ParallelGCThreads`/CPU 数 ergonomics 推导）和 `G1DirtyCardQueueSet& _dcqs`。线程按 worker_id 懒创建：

- **primary thread**（`G1PrimaryConcurrentRefineThread`）：负责 `adjust_threads_periodically()` / `adjust_threads_wanted()`，周期调整并发精炼速率、目标 pending cards 并唤醒/停用 secondary 线程。
- **secondary thread**（`G1SecondaryConcurrentRefineThread`）：按 `_threads_wanted` 动态激活，与 primary 一起执行 `do_refinement_step()`；GC 之后 `G1ConcurrentRefine::adjust_after_gc()` 用本轮实际精炼速率更新 `_pending_cards_target` 与 mutator 协助精炼的阈值。

线程循环（`G1ConcurrentRefineThread::run_service()`）大致是：`wait_for_completed_buffers()` → 加入 `SuspendibleThreadSetJoiner` → 循环 `maybe_deactivate()` / `do_refinement_step()`，期间在安全点协作时 `yield()`，避免拖住 STW 暂停。

相关真实参数：

| 参数 | JDK 25 默认 | 作用 |
| :-- | :-- | :-- |
| `G1ConcRefinementThreads` | 0（ergonomics = `ParallelGCThreads`） | refinement 线程上限 |
| `G1UseConcRefinement` | true（DIAGNOSTIC） | 并发精炼总开关 |
| `G1UpdateBufferSize` | 256 | 每个线程本地 dirty card buffer 的容量（card 数） |
| `G1RSetUpdatingPauseTimePercent` | 10 | 留给 GC pause 内更新 RSet 的时间预算占比，同时用于反推 `_pending_cards_target` |
| `G1SummarizeRSetStatsPeriod` | 0（DIAGNOSTIC） | 周期性打印 RSet 汇总统计的间隔 |

## Refinement 的单个 card 流程

`G1RemSet::refine_card_concurrently(CardValue* card_ptr, uint worker_id)`（`gc/g1/g1RemSet.cpp`）是并发精炼的核心：

1. 由 `card_ptr` 计算 `start` 与所属 Region `r`，扫描上界取 `r->top()`，构造 `MemRegion dirty_region(start, MIN2(scan_limit, card_end))`；
2. 用 `G1ConcurrentRefineOopClosure` 调用 `r->oops_on_memregion_seq_iterate_careful<false>(dirty_region, &conc_refine_cl)` 扫描 card 内对象；
3. 回调对每个跨 Region 引用调用目标 Region 的 `add_reference(from, worker_id)`，最终 `G1CardSet::add_card(to_card(from))`；
4. 如果遇到尚未分配完、暂时不可解析的对象，`oops_on_memregion_seq_iterate_careful` 返回非 null；函数先检查 card 是否已被其他线程重新标脏（`dirty_card_val`），若没有则 `enqueue_for_reprocessing(card_ptr)`：重新标脏并分配一个独立 buffer 把该 card 重新塞回 DCQS，等待下次精炼；
5. 进入该函数前，`clean_card_before_refine()` 会用 CAS 把 dirty 清成 clean 并处理“已被别的线程清理/已经扫描”的竞争。

`G1ConcurrentRefineThread::do_refinement_step()` 并不逐 card 自己取队列，而是调用 `try_refinement_step(stop_at)` → `_dcqs.refine_completed_buffer_concurrently(worker_id, stop_at, &stats)`：从已完成 buffer 队列取 buffer，按 `stop_at` 预算限制本轮扫描量，再逐 card 调上面的函数。

## Refinement 的保护机制

1. **暂停协作**：精炼线程在 `SuspendibleThreadSetJoiner` 中运行；VM 进入安全点时，若 `should_yield()` 为真，线程 `yield()` 等待，不会拖着 STW 停顿。
2. **目标与阈值**：primary thread 周期性调整 `_pending_cards_target` 与 `_threads_wanted`；GC 后 `adjust_after_gc()` 更新目标并设置 mutator 协助精炼阈值（无可用精炼线程时直接把目标作为 mutator 阈值）。
3. **GC 内兜底**：若并发精炼来不及，Young/Mixed GC 的 pause 会同步 merge 或处理未消费的 dirty card；`G1RSetUpdatingPauseTimePercent` 控制 pause 内愿意花在 RSet 更新上的时间，`G1EvacuateRegionsTask` 等并行转移任务内也会按需调用 RSet 更新。
4. **日志中的 `MergeRS` / `ScanHR`**：`gc+phases` 里的 `MergeRS`（合并 RSet）与 `ScanHR`（扫描 heap roots/cards）耗时正是 RSet 处理成本的直接指标。

## RSet 与候选组、转移的关系

RSet 不只是一个“查询结构”，它和 Evacuation 的 CSet 选择是联动的：

- **候选组**：`G1CollectionSetCandidates` 把 Old 候选 Region 组织成 `G1CSetCandidateGroup`。首组按 `calc_min_old_cset_length(num_infos)`（候选数 / `G1MixedGCCountTarget` 向上取整）打包，保证一轮 Mixed GC 能消化完；之后每组最多 `G1OldCSetGroupSize=5` 个 Region。候选组内共享 `G1CardSet`。
- **组内引用跳过**：同一组 Region 会在同一次 Mixed GC 中被转移，组内跨 Region 引用不需要记录进 RSet；这既省 CardSet 空间，也减少精炼开销。
- **组外引用**：组外 Region（包括年轻代）的引用照常写入组 CardSet；Mixed GC 时按组的 `predict_group_total_time_ms()` 计算 GC efficiency（`reclaimable_bytes / 预测耗时`），效率高的组优先进入 CSet。
- **retained Region**：Evacuation Failure / Pinning 留下的 Region 以单 Region 组形式进入 retained 集合，后续 Mixed GC 继续尝试回收；它们同样使用共享 CardSet。

候选与分组细节见 [Mixed GC](/docs/CS/Java/JDK/JVM/GC/G1/MixedGC.md) 与 [Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)。

## 监控与调优

```bash
# 打开 RSet / refine 相关日志（JDK 25 实际 tag：gc+remset、gc+refine）
java -Xlog:gc+remset=trace,gc+refine=trace -jar app.jar

# 诊断命令观察 RSet 汇总（每 N 次 GC 打印一次）
java -XX:+UnlockDiagnosticVMOptions -XX:G1SummarizeRSetStatsPeriod=5 -jar app.jar

# 确认 RSet/卡表相关 flag 的最终值
java -XX:+PrintFlagsFinal -version | grep -E 'G1ConcRefinement|G1RSetUpdating|G1UpdateBufferSize|UseCondCardMark'
```

常用调优（务必以 `java -XX:+PrintFlagsFinal -version` 的实际输出核对）：

```text
-XX:G1ConcRefinementThreads=4         # 固定 refinement 线程上限（默认随 ParallelGCThreads）
-XX:G1RSetUpdatingPauseTimePercent=10 # pause 内允许花在 RSet 更新上的时间占比
-XX:G1UpdateBufferSize=512            # 增大线程本地 dirty card buffer，减少共享队列竞争
```

调优判断顺序：

1. 观察 `gc+phases` 中 `MergeRS`、`ScanHR` 与 `ObjCopy` 的耗时占比；如果 RSet 相关阶段不是瓶颈，优先看对象复制/根扫描，而不是盲调 RSet 参数。
2. 如果 `MergeRS` 在 pause 内持续偏高且 `gc+refine` 显示精炼线程长期追不上，检查 CPU 配额与 `G1ConcRefinementThreads`；线程被限流时，增加参数没有效果。
3. 如果 RSet 内存占用偏高，优先看跨 Region 引用密度与 `G1HeapWastePercent` / `G1MixedGCLiveThresholdPercent` 的候选过滤是否过于宽松；容器粗化统计可通过 `gc+remset` 日志观察。
4. JDK 26 之后可评估 JEP 522（双卡表、去同步）带来的吞吐收益，但每次升级都要重新采集基线，不能把新版行为套到 JDK 25 的调优经验上。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 Barrier](/docs/CS/Java/JDK/JVM/GC/G1/Barrier.md)
- [G1 Code Root 与类卸载](/docs/CS/Java/JDK/JVM/GC/G1/ClassUnloading.md)
- [G1 Mixed GC](/docs/CS/Java/JDK/JVM/GC/G1/MixedGC.md)
- [G1 Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)
- [CardTable](/docs/CS/Java/JDK/JVM/GC/CardTable.md)

## References

1. [JEP 522: G1 GC: Improve Throughput by Reducing Synchronization](https://openjdk.org/jeps/522)
2. [JDK-8343782: G1: Group regions in the Collection Set Candidates](https://bugs.openjdk.org/browse/JDK-8343782)
3. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
4. [OpenJDK Bug System - G1 RSet / CardSet 相关缺陷列表](https://bugs.openjdk.org/issue?jql=project=JDK%20AND%20component=hotspot%20AND%20labels%3Dgc-g1-remset)