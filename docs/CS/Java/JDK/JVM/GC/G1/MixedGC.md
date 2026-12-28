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

### Candidate Construction Happens at Remark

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

### Early Pruning with G1HeapWastePercent

候选数组按 gc efficiency 从高到低排序后，`G1BuildCandidateRegionsTask::prune()` 从效率最低的尾部开始剪枝：

- 允许“浪费”的总可回收字节上限为 `G1HeapWastePercent × 堆容量 / 100`（默认 5%）；
- 只要剪掉当前 Region 后累计浪费不超过上限，且剩余候选数仍不少于 `calc_min_old_cset_length(candidates)`，就把它移出候选/清掉其 CardSet；
- 这样避免为了回收“只多出一点点空间”的昂贵 Region 而消耗暂停时间。

注意：**`G1HeapWastePercent` 是候选构建时的剪枝阈值，不是每次 Mixed 暂停的即时开关**。候选一旦构建出来，Mixed 阶段会把剩余候选按效率逐批消费完（除非中途再次进入并发标记/Full GC）。

### Cleanup Ordering and Phase Transition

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

### Inside G1CSetCandidateGroup

把候选组当作一个整体来理解，才能明白 G1 为什么要在 JDK 25 里引入“组”这层结构。`G1CSetCandidateGroup` 的成员是：

```cpp
// src/hotspot/share/gc/g1/g1CollectionSetCandidates.hpp（JDK 25 摘录，节选）
class G1CSetCandidateGroup : public CHeapObj<mtGCCardSet>{
  GrowableArray<G1CollectionSetCandidateInfo> _candidates;

  G1CardSetMemoryManager _card_set_mm;

  // The set of cards in the Java heap
  G1CardSet _card_set;

  size_t _reclaimable_bytes;
  double _gc_efficiency;

  const uint _group_id;
  static uint _next_group_id;
```

各项职责如下：

- **`_candidates` 存的是 `G1CollectionSetCandidateInfo`**，不只存 Region 指针：结构体里还有 `_num_unreclaimed`，记录该 Region 在 retained 列表里已连续多少次因为被 pinned 而选不走，供后来的保留淘汰逻辑使用。
- **`_card_set` 由组内所有 Region 共享**。`add()` 把 `G1CollectionSetCandidateInfo` 追加进 `_candidates` 后调用 `hr->install_cset_group(this)`，此后该 Region 的 `G1HeapRegionRemSet::card_set()` 直接返回组里的 `_card_set`。这不仅省掉了每个 Region 各自一套卡集容器的开销，还带来一个算法上的好处：**同一组内的 Region 会在同一轮被一起疏散，源对象和目标对象“同生共死”，它们之间的引用无需记入任何 RSet**。组释放时 `clear(true)` 逐个 `uninstall_cset_group()` 并只清卡集。
- **`_group_id` 用于日志关联**：`0` 保留给 retained 那种单 Region 组，`1` 保留给包含全部 Young Region 的组；每次 `create_marking_groups()` 开头调用 `reset_next_group_id()` 把 `_next_group_id` 重置为 `2`，新的 marking 组从 2 开始编号。这样 `-Xlog:gc+liveness` 打印每个 Region 的存活信息时，能直接看出它属于哪个候选组。
- **`liveness()` 是组级存活率**，不是组内各 Region 存活率的简单平均：`ceil(((length() * GrainBytes) - _reclaimable_bytes) * 100.0 / capacity)`，即用整组容量减去可回收字节后再除以容量，按字节加权。

`predict_group_total_time_ms()` 是组效率公式的分母，拆开看可以清楚 G1 在预测什么：

```cpp
// src/hotspot/share/gc/g1/g1CollectionSetCandidates.cpp（JDK 25 摘录，节选）
double G1CSetCandidateGroup::predict_group_total_time_ms() const {
  G1Policy* p = G1CollectedHeap::heap()->policy();

  double predicted_copy_time_ms = 0.0;
  double predict_code_root_scan_time_ms = 0.0;
  size_t predict_bytes_to_copy = 0.0;

  for (G1CollectionSetCandidateInfo ci : _candidates) {
    G1HeapRegion* r = ci._r;
    assert(r->rem_set()->cset_group() == this, "Must be!");

    predict_bytes_to_copy += p->predict_bytes_to_copy(r);
    predicted_copy_time_ms += p->predict_region_copy_time_ms(r, false /* for_young_only_phase */);
    predict_code_root_scan_time_ms += p->predict_region_code_root_scan_time(r, false /* for_young_only_phase */);
  }

  size_t card_rs_length = _card_set.occupied();

  double merge_scan_time_ms = p->predict_merge_scan_time(card_rs_length);
  double non_young_other_time_ms = p->predict_non_young_other_time_ms(length());

  double total_time_ms = merge_scan_time_ms +
                         predict_code_root_scan_time_ms +
                         predicted_copy_time_ms +
                         non_young_other_time_ms;
  // ...
  return total_time_ms;
}
```

- **逐 Region 累加的部分**：复制字节数、复制时间、code root 扫描时间。复制时间用 Region 的实际活对象字节与 PLAB/复制吞吐预测，并传入 `for_young_only_phase=false`，表示这里按非 Young-only 阶段的复制模型估算 Old Region 的疏散耗时。
- **整组只算一次的部分**：`card_rs_length` 取组共享卡集的 `occupied()`，喂给 `predict_merge_scan_time()`；再加 `predict_non_young_other_time_ms(length())` 这种随 Region 数增长的固定开销。
- **组结构对效率的放大效应**：同一组内引用不记卡，卡集更小、`merge_scan_time` 更低；而 merge、code root、other 三项都是按组只算一次或按组共享，不随组内 Region 数线性翻倍。因此把会一起回收的 Region 放进同一组，比分 Region 独立的“效率 = 回收字节 / 预测时间”更有利。

组成员本身在 `create_marking_groups()` 里切分：第一组大小取 `p->calc_min_old_cset_length(num_infos)`（保证候选在 `G1MixedGCCountTarget` 轮内能被消化），第一组装满后，后续每组固定为 `G1OldCSetGroupSize`（默认 5，EXPERIMENTAL）；每装满一组就 `append(current)` 并新建下一组，末尾记录 `_last_marking_candidates_length = num_infos`，并输出 `Finished creating %u collection groups from %u regions` 调试日志。

需要注意的是，**分组时的顺序不等于最终选择顺序**。建组只是把按 Region 效率排好的候选按上述大小切成连续组；随后 `sort_marking_by_efficiency()` 会先对每个组调用 `calculate_efficiency()` 重新计算“组级”效率，再按组效率对整个 `_from_marking_groups` 排序并 `verify()` 断言降序。因为组效率的分母里含有组共享卡集、code root、固定开销这些“整组只算一次”的项目，组的排序结果可能与组内单个 Region 的排序不完全一致，最终选择 CSet 时看的是 `G1CSetCandidateGroup::compare_gc_efficiency()` 排序后的组列表。

retained 组不走这套批量切分：`add_retained_region_unsorted()` 为每个 retained Region 单独 `new G1CSetCandidateGroup()` 再 `add(r)`，注释给出的理由是单 Region 组更方便逐个疏散 retained Region；`remove()` 也因此只需看组内第一个 Region 的来源，就能决定把它从 `from_marking_groups` 还是 `retained_groups` 删除（组内不允许混合两种来源）。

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

### Step 1: Young Part Consumes Budget First

`finalize_young_part()`：

- 计算全部 Eden + Survivor 的 `predicted_base_time_ms`（RSet/card 相关固定开销）与 `predicted_eden_time`（Eden 复制时间）；
- `remaining_time_ms = max(target_pause_time_ms - base - eden, 0)`；
- Survivor 全部转为 Eden（`survivors->convert_to_eden()`），年轻代 Region 无条件进入 CSet。因此 **Mixed GC 首先必须完成 Young GC**，Old 只能用剩下的预算。

### Step 2: Old Part Fills by Group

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

### Retained Regions: Origin, Pinning and Budget

retained Region 是指“疏散失败后没有直接释放、留下来等下一轮再试”的 Old Region。它只在 post-evacuate 阶段产生，且不是所有失败 Region 都配得上这个待遇。`G1YoungGCPostEvacuateTasks` 对每个疏散失败的 Region 调用 `policy()->should_retain_evac_failed_region(r)`：

```cpp
// src/hotspot/share/gc/g1/g1Policy.cpp（JDK 25 摘录）
bool G1Policy::should_retain_evac_failed_region(uint index) const {
  size_t live_bytes = _g1h->region_at(index)->live_bytes();
  size_t threshold = G1RetainRegionLiveThresholdPercent * G1HeapRegion::GrainBytes / 100;
  return live_bytes < threshold;
}
```

`G1RetainRegionLiveThresholdPercent` 默认 85（EXPERIMENTAL）：只有存活字节低于 Region 85% 的失败 Region 才保留。存活太高的 Region 即使疏散失败也不值得下一轮再花复制成本，不如继续留在 Old set 里。被保留的 Region 走 `handle_evacuation_failure(retain_region=true)`，其 remembered set 保持 tracked（代码用 `assert(retain_region == r->rem_set()->is_tracked())` 保证），然后由 `G1CollectedHeap::retain_region()` 在 `G1RareEvent_lock` 保护下加入 `retained_groups`。

到了下一次选择 CSet 时，`G1CollectionSet::finalize_old_part()` 无论当前是否处于 Mixed 阶段，都会在 marking 选择之后调用 `select_candidates_from_retained(time_remaining_ms)`；但 `next_gc_should_be_mixed()` 只看 marking 候选，所以 **retained Region 不会单独把一次暂停变成 Mixed，也不会延长 Mixed 阶段**。它的挑选规则是：

- **预算先被截断**：`optional_time_remaining_ms = policy->max_time_for_retaining()`，然后 `time_remaining_ms = MIN2(time_remaining_ms, optional_time_remaining_ms)`，避免 retained 候选吃掉全部剩余预算；
- **按组（即按单个 Region）效率降序遍历**，每次同时扣减 `time_remaining_ms` 与 `optional_time_remaining_ms`；
- **pinned 的 Region 选不走**：若 `r->has_pinned_objects()`，计数并在 `ci->update_num_unreclaimed()` 仍为真（累计次数小于 `G1NumCollectionsKeepPinned`，默认 8，DIAGNOSTIC）时跳过；超过次数后认为它是“长期 pinned”的 Region，调用 `clear_region_attr(r)` 并把它从 retained 列表移除，释放其 RSet/组结构，避免无限期占用候选跟踪成本；
- **保证至少推进 1 个**：`min_retained_old_cset_length()` 返回 1。即使剩余时间不够，第一个未 pinned 的 retained Region 仍会被塞进 initial CSet（记为 `num_expensive_regions`）；
- **时间仍充裕**：预测耗时不超过剩余时间的 retained Region 直接进 initial CSet；
- **时间只够 optional**：预测耗时不超过 `optional_time_remaining_ms` 的放进 optional 组，留待 initial 疏散之后的剩余时间尝试；
- **两者都放不下**：停止遍历，后面的 retained Region 留给下一轮。

这样，retained Region 既不会因为一次疏散失败就永久滞留在 Old 区，也不会在下一次暂停里无条件强行回收；它被纳入“效率排序 + 时间预算 + 最多保 8 轮”的三重约束中，与 marking 候选共享同一套预测和 optional 机制。

<div style="text-align: center;">

![G1 候选组共享 CardSet 与 retained 预算](./img/g1-candidate-group-shared-cardset-sketch.svg)

</div>

<p style="text-align: center;">图 2. G1 候选组内部结构：上方是组内 Region 共享一个 `G1CardSet`、组内互指引用不记卡以及 `_group_id` 的编号约定；中部把 `predict_group_total_time_ms()` 拆成逐 Region 项与整组一次项，并说明建组后还要按组级效率重排；下方是 retained Region 的 85% 存活阈值、pinned 次数上限与独立时间预算。</p>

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