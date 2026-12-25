## Introduction

Mixed GC 不是“边标记边回收”，也不是一种独立的收集器，而是 G1 在**并发标记 + Cleanup 之后进入的回收阶段**：每次暂停仍是一次 Young GC，只是 CSet 额外加入了一批 Old Region。它的核心问题是：

1. **哪些 Old Region 值得回收？** —— 存活率不能太高，否则搬完释放的空间还不够赔复制成本；
2. **一次回收多少？** —— 不能超过暂停时间预算，也要保证能在一轮 Mixed 阶段内把候选处理完；
3. **什么时候结束？** —— 候选耗尽就回到 Young-only，并重新判断是否启动下一轮并发标记。

<div style="text-align: center;">

![G1 Mixed GC 候选与 CSet 选择](./img/g1-cset-selection-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 Mixed GC 候选与 CSet 选择：上方从并发标记结束的 Region liveness 出发，经过存活率过滤、waste 剪枝和效率排序生成候选组；下方展示一次 Mixed 暂停如何把时间预算先给 Young、再按效率装 Old 初始组与 optional 组，并在候选耗尽后回到 Young-only。</p>

## From Marking to Mixed Phase

### 候选构建发生在 Remark

在 `G1ConcurrentMark::remark()` 的后半段，`G1UpdateRegionLivenessAndSelectForRebuildTask` 遍历所有 Region（统计口径、`incoming_refs` 与 RSet tracking 状态机见 [Concurrent Marking](/docs/CS/Java/JDK/JVM/GC/G1/ConcurrentMarking.md?id=region-liveness-and-rset-tracking)）：

- 根据 mark bitmap 与 TAMS 计算每个 Region 的存活字节；
- 完全空的 Old / Humongous Region 放入 cleanup list，由 Cleanup 阶段回收；
- 存活率低、跨 Region 引用稀疏的 Region 被选中做 RSet rebuild；
- 如果存在需要 rebuild 的 Region，调用 `G1CollectionSetChooser::build(...)` 构建 Old 候选：

```cpp
// src/hotspot/share/gc/g1/g1CollectionSetChooser.cpp（JDK 25 摘录，节选）
bool should_add = !G1CollectedHeap::heap()->is_old_gc_alloc_region(r) &&
                  G1CollectionSetChooser::region_occupancy_low_enough_for_evac(r->live_bytes());
if (should_add) {
  add_region(r);
} else {
  r->rem_set()->clear(true /* only_cardset */);
}
```

候选 Region 必须满足：

| 条件 | 说明 |
| :--- | :--- |
| 是 Old Region 且 RSet 已被跟踪 | `r->is_old()`、`r->rem_set()->is_tracked()`；Untracked Region 不参与 |
| 不是当前 Old GC 分配 Region | 还在用于分配的 Old Region 尾部可能继续追加对象，回收收益低且会干扰分配 |
| 存活字节 `< G1MixedGCLiveThresholdPercent × Region 大小` | 默认 85%，即存活率达到或超过 85% 的 Region 不选（`region_occupancy_low_enough_for_evac` 为严格小于） |

### G1HeapWastePercent 的早期剪枝

候选数组按 gc efficiency 从高到低排序后，`G1BuildCandidateRegionsTask::prune()` 从效率最低的尾部开始剪枝：

- 允许“浪费”的总可回收字节上限为 `G1HeapWastePercent × 堆容量 / 100`（默认 5%）；
- 只要剪掉当前 Region 后累计浪费不超过上限，且剩余候选数仍不少于 `calc_min_old_cset_length(candidates)`，就把它移出候选/清掉其 CardSet；
- 这样避免为了回收“只多出一点点空间”的昂贵 Region 而消耗暂停时间。

注意：**`G1HeapWastePercent` 是候选构建时的剪枝阈值，不是每次 Mixed 暂停的即时开关**。候选一旦构建出来，Mixed 阶段会把剩余候选按效率逐批消费完（除非中途再次进入并发标记/Full GC）。

### Cleanup 排序与阶段切换

Cleanup 暂停中的 `G1Policy::record_concurrent_mark_cleanup_end()`：

```cpp
// src/hotspot/share/gc/g1/g1Policy.cpp（JDK 25 摘录）
void G1Policy::record_concurrent_mark_cleanup_end(bool has_rebuilt_remembered_sets) {
  bool mixed_gc_pending = false;
  if (has_rebuilt_remembered_sets) {
    candidates()->sort_marking_by_efficiency();
    mixed_gc_pending = next_gc_should_be_mixed();
  }
  // ...
  collector_state()->set_in_young_gc_before_mixed(mixed_gc_pending);
  collector_state()->set_mark_or_rebuild_in_progress(false);
  collector_state()->set_clearing_bitmap(true);
}
```

- 如果候选非空（`has_more_marking_candidates()`），设置 `in_young_gc_before_mixed=true`；
- 紧接着的下一次 Young GC 是 **`Pause Young (Prepare Mixed)`**：只回收年轻代，暂停结束后把状态推进到 `in_mixed_phase()`；
- 如果候选为空，则直接回到 Young-only，不进入 Mixed 阶段。

## Candidate Groups and GC Efficiency

JDK 25 中候选不是裸 Region 列表，而是 `G1CSetCandidateGroup` 的数组。分组的意义：

- 每个组内的 Region 会在**同一次 Mixed GC** 一起转移；
- 同组 Region 共享一个 `G1CardSet`，组内 Region 之间的引用无需记录（因为它们同生共死）；
- 组大小：第一组按 `calc_min_old_cset_length(num_candidates)` 确定（让候选至少能在 `G1MixedGCCountTarget` 轮内完成），后续组默认为 `G1OldCSetGroupSize`（默认 5，EXPERIMENTAL）。

组的效率公式在 `G1CSetCandidateGroup::calculate_efficiency()`：

```cpp
// src/hotspot/share/gc/g1/g1CollectionSetCandidates.cpp（JDK 25 摘录）
void G1CSetCandidateGroup::calculate_efficiency() {
  _reclaimable_bytes = 0;
  uint num_candidates = _candidates.length();
  for (uint i = 0; i < num_candidates; i++) {
    G1HeapRegion* hr = region_at(i);
    _reclaimable_bytes += hr->reclaimable_bytes();
  }
  _gc_efficiency = _reclaimable_bytes / predict_group_total_time_ms();
}
```

- `reclaimable_bytes`：该组存活对象之外可回收的字节数（Region 容量减 live bytes）；
- `predict_group_total_time_ms()`：`G1Policy` 用历史复制成本、RSet/card 扫描与合并成本、常量开销预测的本组转移耗时；
- 因此 `gc_efficiency` 的单位是“**每毫秒能回收多少字节**”，值越高越优先回收。

Cleanup 之后 `sort_marking_by_efficiency()` 对所有 from-marking 组按该值降序排序；retained 组单独维护并排序。

## Selecting Old Regions for a Mixed Pause

一次 Mixed GC 的 CSet 选择发生在 `G1CollectionSet::finalize_initial_collection_set()`：

```cpp
// src/hotspot/share/gc/g1/g1CollectionSet.cpp（JDK 25 摘录，节选）
void G1CollectionSet::finalize_initial_collection_set(double target_pause_time_ms,
                                                      G1SurvivorRegions* survivor) {
  double time_remaining_ms = finalize_young_part(target_pause_time_ms, survivor);
  finalize_old_part(time_remaining_ms);
}
```

### Step 1: Young part 先占预算

`finalize_young_part()`：

- 计算全部 Eden + Survivor 的 `predicted_base_time_ms`（RSet/card 相关固定开销）与 `predicted_eden_time`（Eden 复制时间）；
- `remaining_time_ms = max(target_pause_time_ms - base - eden, 0)`；
- Survivor 全部转为 Eden（`survivors->convert_to_eden()`），年轻代 Region 无条件进入 CSet。因此 **Mixed GC 首先必须完成 Young GC**，Old 只能用剩下的预算。

### Step 2: Old part 按组装入

`finalize_old_part()` 在 `in_mixed_phase()` 时调用 `select_candidates_from_marking(time_remaining_ms)`，之后还会处理 retained 候选。核心循环：

1. **范围约束**：
   - `min_old_cset_length = ceil(last_marking_candidates_length / G1MixedGCCountTarget)`：至少选这么多 Old Region，保证候选能在目标轮数内被消化；
   - `max_old_cset_length = max(min_old_cset_length, ceil(num_committed_regions × G1OldCSetRegionThresholdPercent / 100))`：单次不选太多 Old Region；
2. **按组遍历效率降序的 `from_marking_groups`**：
   - 预测本组耗时 `predicted_time_ms`，从 `time_remaining_ms` 扣除（不小于 0）；
   - 若已选 Region 数不足 `min_old_cset_length`：无视时间预算，强制加入 initial CSet，确保前进；
   - 否则如果 `time_remaining_ms` 仍高于 `optional_threshold_ms = time_remaining_ms × optional_prediction_fraction()`：加入 initial CSet；
   - 否则如果 `time_remaining_ms > 0`：加入 **optional 组**，等 initial CSet 转移完成后再按剩余时间尝试；
   - 否则停止（`Predicted time too high`）；
3. **达到 max 上限**时停止；
4. 选中的组从候选列表移除；加入 CSet 的 Old Region 会从 old set 移除并注册 region attr，等待 Evacuation。

`finalize_old_part()` 之后还会 `select_candidates_from_retained(time_remaining_ms)`，以单 Region 组处理 retained 候选：

- pinned Region 跳过，必要时将其从 retained 列表移除（降级）；
- 未 pinned 且预测时间可容纳的 retained Region 优先加入；时间不够时只取 `min_retained_old_cset_length()`（至少 1 个）保证进展；
- retained Region 连续 `G1NumCollectionsKeepPinned`（默认 8，DIAGNOSTIC）次无法回收则放弃保留，避免无限占用 RSet/候选跟踪成本。

## Optional Regions and Evacuation

Initial CSet 转移完成后，如果存在 optional Region 且暂停时间还有剩余，G1 进入 `evacuate_optional_collection_set()`：

- 逐个 optional group 尝试转移，直到时间用完或 optional 列表为空；
- 未处理的 optional 组由 `abandon_optional_collection()` 归还到候选集合，下一轮 Mixed 继续尝试；
- optional 中的对象若被引用，会在 initial 转移阶段通过 `remember_root_into_optional_region(p)` 记录根，保证尝试转移时一致性；
- optional 选择不是“全有或全无”，因此可以在不冒超时风险的前提下最大化单次回收量。

Evacuation 细节见 [Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)。

## When Mixed Phase Ends

每次 Mixed Young GC 结束后，`G1Policy::record_collection_pause_end()` 检查：

```cpp
// src/hotspot/share/gc/g1/g1Policy.cpp（JDK 25 摘录，节选）
if (G1GCPauseTypeHelper::is_mixed_pause(this_pause)) {
  if (!next_gc_should_be_mixed()) {
    log_debug(gc, ergo)("do not continue mixed GCs (candidate old regions not available)");
    collector_state()->set_in_young_only_phase(true);
    maybe_start_marking();
  }
}
```

`next_gc_should_be_mixed()` 的判定非常直接：

```cpp
bool G1Policy::next_gc_should_be_mixed() const {
  // Mixed GCs should continue until marking candidates are completely consumed.
  return candidates()->has_more_marking_candidates();
}
```

也就是说：

- 只要 `from_marking_groups` 还有 Region，就继续 Mixed；
- 一旦标记候选耗尽，不管 retained Region 是否还存在，都会切回 Young-only 阶段，并调用 `maybe_start_marking()` 判断是否需要启动下一轮并发标记（基于 IHOP/占用阈值）。

## Logging and Tuning

```bash
# 看候选构建、waste 剪枝、组排序与 CSet 选择决策
-Xlog:gc+ergo+cset=debug,gc+cset=debug

# 看 Mixed 暂停类型与 Old/Young CSet 数量
-Xlog:gc+phases=debug,gc+ergo=debug

# 看 retained / pinned 处理
-Xlog:gc+ergo+cset=debug,gc+phases=debug

# 汇总参数最终值
java -XX:+PrintFlagsFinal -version | grep -E 'G1HeapWaste|G1MixedGC|G1OldCSet|G1NumCollectionsKeepPinned'
```

调优要点：

| 现象 | 可能原因 | 调整方向 |
| :--- | :--- | :--- |
| Mixed 次数太多、单次 Old 太少 | `G1MixedGCCountTarget` 太大，或暂停目标太紧 | 降低 `G1MixedGCCountTarget`（默认 8），或放宽 `MaxGCPauseMillis` / 扩大堆 |
| Mixed 次数少但每次停顿过长 | 单次选了太多 Old，`G1OldCSetRegionThresholdPercent` 过大，或效率预测偏低 | 降低 `G1OldCSetRegionThresholdPercent`（默认 10），检查 `gc+cset` 中 initial/optional 组成 |
| 候选大多被剪掉、很快回到 Young-only | `G1HeapWastePercent` 过大、`G1MixedGCLiveThresholdPercent` 过低 | 根据日志中 `Pruned ...` 信息调整；存活率高时不要强行回收 Old |
| Retained/pinned Region 堆积 | JNI critical 长期持有或大量 evacuation failure | 先修应用侧 pin/失败；不要只调大 `G1NumCollectionsKeepPinned` |
| 候选耗尽后并发周期没及时启动 | `maybe_start_marking()` 的 IHOP 阈值尚未达到或自适应预测偏低 | 看 `gc+ihop` 日志，结合 [Predictions](/docs/CS/Java/JDK/JVM/GC/G1/Predictions.md) 分析 |

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 Concurrent Marking](/docs/CS/Java/JDK/JVM/GC/G1/ConcurrentMarking.md)
- [G1 Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)
- [G1 Predictions](/docs/CS/Java/JDK/JVM/GC/G1/Predictions.md)
- [G1 RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)
- [G1 Humongous](/docs/CS/Java/JDK/JVM/GC/G1/Humongous.md)

## References

1. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
2. [JDK-8343782: G1: Group regions in the Collection Set Candidates](https://bugs.openjdk.org/browse/JDK-8343782)
3. [Oracle HotSpot Virtual Machine Garbage Collection Tuning Guide - Garbage-First Collector](https://docs.oracle.com/en/java/javase/11/gctuning/garbage-first-garbage-collector.html)
4. [G1: One Garbage Collector To Rule Them All](https://www.infoq.com/articles/G1-One-Garbage-Collector-To-Rule-Them-All/)