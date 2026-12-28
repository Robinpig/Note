## Introduction

G1 的“自适应”不是玄学，而是**三套独立的反馈环路**：

1. **年轻代大小预测**：用 `G1Predictions` 对历史停顿成本建模，决定 Eden 大小与 Survivor 晋升，核心约束是 `MaxGCPauseMillis`；
2. **堆伸缩与 IHOP**：用分配速率、标记耗时和占用阈值决定何时扩容、何时进入并发标记（`G1AdaptiveIHOPControl`、`G1HeapSizingPolicy`）；
3. **Mixed CSet 选择**：用 `G1CSetCandidateGroup::calculate_efficiency()` 对候选 Old Region 的回收字节/预测耗时排序，决定每轮 Mixed 回收哪些 Region。

理解这些环路，就能解释“为什么调大 `-Xmx` 后暂停反而变长/变短”“为什么 Mixed 阶段暂停很短却没有继续回收”“为什么并发标记启动得太晚”等现象。

<div style="text-align: center;">

![G1 预测与反馈环路](./img/g1-predictions-loops-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 预测与反馈环路：左侧是历史序列（默认窗口 10）经 `davg + scale × stddev` 得到带安全余量的预测；中间三条分支分别驱动 Young 长度（pause / MMU / 空间）、IHOP（标记耗时 × 晋升速率）和 Mixed 效率排序；右侧是每次 GC 后的观测结果回写到序列形成闭环。</p>

## The Prediction Primitive: G1Predictions

G1 的所有预测几乎共用一套统计原语：`G1Analytics` 保存 `TruncatedSeq` 序列，`G1Predictions` 给出带置信度放大的预测值。

### TruncatedSeq and Sample Count

序列只保留最近一段样本（`TruncatedSeq` 的容量由各序列定义，预测相关核心序列默认长度 `TruncatedSeqLength = 10`），提供：

- `avg()`：普通算术平均；
- `davg()`：带衰减的平均（越近的样本权重越大）；
- `dsd()`：带衰减的标准差；
- `num()`：已有样本数量。

`G1Analytics` 同时保存 10 次最近 GC 的停顿数据（`_recent_gc_times_ms`、`_recent_prev_end_times_for_all_gcs_sec` 等），`NumPrevPausesForHeuristics = 10`；还保存 `_recent_gc_times_ms`、`_concurrent_mark_remark_times_ms`、`_concurrent_mark_cleanup_times_ms`、`_alloc_rate_ms_seq`、`_concurrent_refine_rate_ms_seq`、`_dirtied_cards_rate_ms_seq`、`_cost_per_card_scan_ms_seq`、`_cost_per_card_merge_ms_seq`、`_cost_per_code_root_ms_seq`、`_cost_per_byte_copied_ms_seq`、`_pending_cards_seq`、`_card_rs_length_seq`、`_constant_other_time_ms_seq` 等序列。

部分序列是 **`G1PhaseDependentSeq`**（例如 pending cards、card RSet length、扫描成本等）：它分别为 **young-only** 和 **mixed** 两个阶段维护样本，因为 Mixed GC 多了 Old Region 扫描，直接混用会低估/高估成本。

### Prediction Formula and Confidence

```cpp
// src/hotspot/share/gc/g1/g1Predictions.hpp（JDK 25 摘录）
double stddev_estimate(TruncatedSeq const* seq) const {
  double estimate = seq->dsd();
  int samples = seq->num();
  // predict a bit above the average to compensate for the fact that
  // we only know the average from a few samples.
  if (samples < 5) {
    estimate = MAX2(seq->davg() * (5 - samples) / 2.0, estimate);
  }
  return estimate;
}

double predict(TruncatedSeq const* seq) const {
  return seq->davg() + _stddev_scale * stddev_estimate(seq);
}
```

- `_stddev_scale = (100 - G1ConfidencePercent) / 100.0`；`G1ConfidencePercent` 默认 **50**，即 `stddev_scale = 0.5`。置信度越低，`scale` 越大，预测越保守；
- `predict()` 取“衰减平均 + 0.5 × 标准差”，本质是对波动大的成本多留余量；
- 样本少于 5 时增加一项 `davg × (5 - samples) / 2` 的下界，避免小样本下 `dsd` 很小导致过度乐观；
- 对于耗时类预测使用 `predict_zero_bounded()`（`MAX2(predict, 0)`），避免负值；对于比例使用 `predict_in_unit_interval()`（裁剪到 [0,1]）。

### Initializing Predicted Values

`G1Analytics` 构造时不是从 0 开始学习，而是用一组**按并行 GC 线程数索引的默认值**填充序列（`cost_per_card_ms_defaults`、`cost_per_byte_ms_defaults`、`young_other_cost_per_region_ms_defaults` 等），并加入初始分配率 0；这样启动初期不会因为样本空而随意选个极大/极小的年轻代。这也是为什么日志里的预测值从一开始就比较合理，而不是“冷启动抖动”。

## Loop 1: Young Length Selection

每次 GC 结束后，`G1Policy::update_young_length_bounds()` 决定下一次 Young GC 的年轻代长度（返回 **Region 数量**）。

### Absolute Lower and Upper Bounds

`sizer`（`G1YoungGenSizer`）根据 `-Xms/-Xmx`、`G1NewSizePercent=5`、`G1MaxNewSizePercent=60`（均 EXPERIMENTAL，均为堆容量百分比）计算 `min_young_length_by_sizer` / `max_young_length_by_sizer`；再结合当前情况：

- `absolute_min = MAX3(min_by_sizer, survivor_length + 1, allocated_young_length)`：至少保留 1 个 Eden，且不能小于已经分配在年轻代的 Region 数（GC 可能需要扩充而不是缩小）；
- `absolute_max = MAX2(max_by_sizer, absolute_min)`。

如果使用 `-Xmn` / `NewSize`+`MaxNewSize` / `NewRatio`，自适应被关闭：`use_adaptive_young_list_length()` 为 false，`desired_young_length = min_young_length_by_sizer`（固定值），不会被 pause/MMU 预测影响。因此“设置 `-Xmn` 等于把年轻代策略交给手动，G1 不再自适应”是准确描述。

### Two Candidate Targets: Pause and MMU

自适应开启时，同时计算：

1. **`desired_eden_length_by_mmu`**：
   - `G1MMUTracker` 维护一个长度为 64 的时间片队列，记录最近 GC 的暂停；`GCPauseIntervalMillis` 默认 `MaxGCPauseMillis + 1`（即 201 ms）；
   - MMU 约束是：任意长度为 `GCPauseIntervalMillis` 的滑动窗口内，GC 暂停总时长不超过 `MaxGCPauseMillis`（`_max_gc_time`）；`when_max_gc_sec(now)` 返回“当前剩余 GC 预算还能支持 Mutator 运行多少秒”，预算有剩余时返回 0；
   - `desired_eden_length_by_mmu = ceil(predict_alloc_rate_ms × when_max_gc_sec × 1000)`：按预测的 Eden 分配速率，让 Eden 恰好能撑到 MMU 允许的下一次暂停边界；
2. **`desired_eden_length_by_pause`**：按 `MaxGCPauseMillis`（G1 默认 200 ms）做预算，见下节。

```cpp
// src/hotspot/share/gc/g1/g1Policy.cpp（JDK 25 摘录）
double alloc_rate_ms = _analytics->predict_alloc_rate_ms();
double when_ms = _mmu_tracker->when_max_gc_sec(now_sec) * 1000.0;
return (uint) ceil(alloc_rate_ms * when_ms);
```

最终 `desired_eden_length = MAX2(by_pause, by_mmu)`，再加 `survivor_length` 得到 `desired_young_length`，再 clamp 到 `[absolute_min, absolute_max]`。注意 `MAX2`：源码注释明确说“MMU concerns will override the pause time goal”，因为默认 MMU 间隔被刻意设为比 pause target 略大；如果用户把 `GCPauseIntervalMillis` 调小（或调大 `MaxGCPauseMillis` 与间隔的差距），MMU 会进一步限制 Eden，而不是被 pause target 覆盖。

### How the Pause Budget Is Estimated

`calculate_desired_eden_length_by_pause(base_time_ms, min_eden, max_eden)` 对 `[min_eden, max_eden]` 做二分搜索，用 `G1YoungLengthPredictor::will_fit(eden_length)` 判断某 Eden 大小是否能放下。三个条件缺一不可：

1. **空间条件**：`eden_length >= _base_free_regions` 时直接失败——没有足够空闲 Region 容纳新 Eden；
2. **时间条件**：`pause_time_ms = base_time_ms + predict_eden_copy_time_ms(young_length) + predict_young_other_time_ms(young_length)`，超过 `MaxGCPauseMillis` 即失败；
3. **复制空间条件**：`expected_bytes_to_copy = safety_factor × bytes_to_copy`，若超过 `(base_free_regions - young_length) × GrainBytes` 则失败。`safety_factor = (100 / G1ConfidencePercent) × (100 + TargetPLABWastePct) / 100`，默认 `2.0 × 1.1 = 2.2`，为预测误差和 PLAB 浪费留出 2.2 倍余量。

其中 `base_time_ms` 来自 `predict_base_time_ms(pending_cards, card_rs_length, code_root_rs_length)`：

```cpp
// src/hotspot/share/gc/g1/g1Policy.cpp（JDK 25 摘录，节选）
size_t unique_cards_from_rs = _analytics->predict_scan_card_num(card_rs_length, in_young_only_phase);
size_t effective_scanned_cards = unique_cards_from_rs + pending_cards;
double card_merge_time = _analytics->predict_card_merge_time_ms(pending_cards + card_rs_length, in_young_only_phase);
double card_scan_time = _analytics->predict_card_scan_time_ms(effective_scanned_cards, in_young_only_phase);
double code_root_scan_time = _analytics->predict_code_root_scan_time_ms(code_root_rs_length, in_young_only_phase);
double constant_other_time = _analytics->predict_constant_other_time_ms();
double survivor_evac_time = predict_survivor_regions_evac_time();
return card_merge_time + card_scan_time + code_root_scan_time + constant_other_time + survivor_evac_time;
```

- `pending_cards`：日志缓冲中脏卡数量，全部按扫描处理；
- `unique_cards_from_rs`：`card_rs_length × 扫描去重比例` 后的 RSet 卡数；
- `predict_eden_copy_time_ms(count)`：对 Eden 每个 Region，按 **`G1SurvRateGroup` 的累计存活率预测**（`accum_surv_rate_pred(count - 1)`）估算复制字节，再乘以 `cost_per_byte_copied_ms` 预测；
- `predict_survivor_regions_evac_time()`：Survivor Region 的复制与 scan 成本；
- 如果接下来可能有 Mixed GC，`calculate_desired_eden_length_before_mixed()` 还会把“至少会选的旧候选组的预测转移时间”加进 `base_time_ms`，避免因 Eden 太大挤掉必须回收的 Old 候选。

### From Desired to Target

`desired_young_length` 是“理想值”，实际下一次能分配多少 Eden 还受当前空闲 Region 限制。`calculate_young_target_length(desired)`：

- 当前已分配 Eden 已经达到 desired，不再追加；
- 空闲 Region 充足且不碰 `G1ReservePercent` 预留区：按 desired 补齐；
- 空闲不足：最多从预留区“借” `min(min_desired_young_length, ceil(reserve_regions / 2))` 个 Region，并保证至少能拿到 1 个 Eden；
- 结果 `target_young_length = allocated + receiving_additional_eden`。

这条路径保证 G1 **优先保护老年代晋升所需的 reserve Region**，在真正的空间压力下才小幅突破 reserve，而不是把年轻代无限拉大。

### Stop Conditions and Feedback Failure

如果 `min_eden` 都放不下（连最小年轻代也超过 `MaxGCPauseMillis`），二分搜索不会失败退出，而是直接返回 `min_eden`，并让下一次 GC 触发暂停超标；`G1HeapSizingPolicy` 会根据连续超阈值决定扩容（下节）。如果实际 `Evacuation Failure` 发生，预测统计不会更新（`update_stats = !allocation_failure`），避免失败停顿污染正常序列。

## Loop 2: Heap Sizing Policy

`G1HeapSizingPolicy` 在 Young GC 后决定是否扩容，在 Full GC 后决定扩容/缩容。

### Expansion Decision After Young GC

```cpp
// src/hotspot/share/gc/g1/g1HeapSizingPolicy.cpp（JDK 25 摘录，节选）
const double pause_time_threshold = 1.0 / (1.0 + GCTimeRatio);
double threshold = scale_with_heap(pause_time_threshold);

if (short_term_pause_time_ratio > threshold) {
  _ratio_over_threshold_count++;
  _ratio_over_threshold_sum += short_term_pause_time_ratio;
}

bool filled_history_buffer = _pauses_since_start == _num_prev_pauses_for_heuristics;
if ((_ratio_over_threshold_count == MinOverThresholdForGrowth) ||
    (filled_history_buffer && (long_term_pause_time_ratio > threshold))) {
  // 触发扩容
}
```

- `GCTimeRatio`：G1 默认设为 **12**（`g1Arguments.cpp` 在未显式设置时 `FLAG_SET_DEFAULT(GCTimeRatio, 12)`），所以 `pause_time_threshold = 1 / (1 + 12) ≈ 7.69%`，即 GC 时间占应用运行时间的比例阈值；
- `scale_with_heap()`：当当前容量 `<= MaxHeapSize / 2` 时，把阈值按 `capacity / (max_capacity / 2)` 缩小，下限 1%——堆还很小的时候更容易扩容，尽早拿到所需内存；
- 触发条件二选一：
  1. 最近 10 次 GC 中 `pause_time_ratio > 阈值` 的次数达到 **4 次**（`MinOverThresholdForGrowth = 4`）；
  2. 记录满 10 次后，**长期平均** `long_term_pause_time_ratio` 仍超过阈值；
- 扩容大小由 `G1ExpandByPercentOfAvailable`（默认 20，EXPERIMENTAL）和堆历史最小值 `MinHeapDeltaBytes`、Region 大小共同决定，最终不超过 `MaxHeapSize`。

这里 `pause_time_ratio` 来自 `G1Analytics` 的 short-term / long-term pause time ratio：`short_term_pause_time_ratio = 当前暂停时间 / 距上一次 GC 结束的时间`；`long_term_pause_time_ratio = 近 10 次 GC 暂停时间之和 / 从最早记录 GC 结束到现在的总时长`（两者都 clamp 到 [0,1]）；前者反映最近一次 GC 是否过密，后者反映较长窗口内 GC 是否占用过多应用时间。

### Resizing After Full GC

`full_collection_resize_amount()` 不使用 `GCTimeRatio`，而是按 Full GC 后的存活占用计算目标容量：

- `minimum_desired_capacity = used_after_gc / (1 - MinHeapFreeRatio / 100)`；
- `maximum_desired_capacity = used_after_gc / (1 - MaxHeapFreeRatio / 100)`；
- 当前容量小于 minimum → 扩容；大于 maximum → 缩容；否则不变；
- 计算 `used_after_gc` 时会把引发 Full GC 的待分配字节（Humongous 按整 Region 对齐）加回去，避免刚缩容又立刻分配失败；
- `MinHeapFreeRatio`/`MaxHeapFreeRatio` 在 JDK 25 的默认值仍是 **40/70**；JDK-8238686 在 JDK 27 中把默认值改为 0/100（即默认不再按 Full GC 结果自动缩容，具体版本以该 bug 的修复版本为准）。

## Loop 3: IHOP and Concurrent Start

G1 何时启动并发标记由 `G1Policy::need_to_start_conc_mark()` 判断，其背后的阈值来自 `G1IHOPControl`。

### Adaptive IHOP Threshold

默认 `G1UseAdaptiveIHOP=true`，使用 `G1AdaptiveIHOPControl`（`InitiatingHeapOccupancyPercent` 默认 **45**，仅在**样本不足**时作为初始阈值）：

```cpp
// src/hotspot/share/gc/g1/g1IHOPControl.cpp（JDK 25 摘录，节选）
size_t G1AdaptiveIHOPControl::get_conc_mark_start_threshold() {
  if (have_enough_data_for_prediction()) {
    double pred_marking_time = predict(&_marking_times_s);
    double pred_promotion_rate = predict(&_allocation_rate_s);
    size_t pred_promotion_size = (size_t)(pred_marking_time * pred_promotion_rate);
    size_t predicted_needed_bytes_during_marking =
      pred_promotion_size + _last_unrestrained_young_size;

    size_t internal_threshold = actual_target_threshold();
    return predicted_needed_bytes_during_marking < internal_threshold ?
             internal_threshold - predicted_needed_bytes_during_marking : 0;
  } else {
    return (size_t)(_initial_ihop_percent * _target_occupancy / 100.0);
  }
}
```

- `have_enough_data_for_prediction()` 要求**标记耗时序列**和**老年代分配速率序列**都至少有 `G1AdaptiveIHOPNumInitialSamples`（默认 **3**，EXPERIMENTAL）个样本，否则退化为 `45% × target_occupancy`；
- `pred_needed = 预测标记耗时 × 预测老年代分配速率 + 最坏情况下年轻代占用`：意义是“从并发标记开始到结束，老年代还会涨这么多”；
- `actual_target_threshold()`：
  ```cpp
  // src/hotspot/share/gc/g1/g1IHOPControl.cpp（JDK 25 摘录）
  double safe_total_heap_percentage = MIN2((double)(_heap_reserve_percent + _heap_waste_percent), 100.0);
  return (size_t)MIN2(
    max_capacity * (100.0 - safe_total_heap_percentage) / 100.0,
    _target_occupancy * (100.0 - _heap_waste_percent) / 100.0
  );
  ```
  其中 `_heap_reserve_percent = G1ReservePercent`（默认 10）、`_heap_waste_percent = G1HeapWastePercent`（默认 5）、`_target_occupancy` 是当前堆总 Region 容量（`record_new_heap_size()` 时更新）；
- 起始阈值 = `internal_threshold - pred_needed`：**标记期间涨得越快、标记耗时越长，就越早启动并发标记**（阈值越低）。如果 `pred_needed >= internal_threshold`，返回 0（立即需要启动）。

### Trigger Decision

`G1Policy::need_to_start_conc_mark(source, alloc_word_size)` 比较：

- `marking_request_bytes = non_young_capacity_bytes() + alloc_word_size × HeapWordSize`；
- 如果 `marking_request_bytes > threshold` 且当前处于 `in_young_only_phase()`（且 `!about_to_start_mixed_phase()`），返回 true。
- `non_young_capacity_bytes()` 包括 Old 与 Humongous 占用的容量，因此 **Humongous 分配**会直接推动并发标记启动。

### How Samples Are Collected

每次 GC 结束后 `G1Policy::update_ihop_prediction()` 更新 IHOP：

- 如果刚完成一次 Concurrent Start 到 Mixed 的周期，记录 **`marking_to_mixed_time = concurrent_start_to_mixed.last_marking_time()`**（从 Concurrent Start 暂停结束到第一次 Mixed GC 暂停开始之间的墙钟时间，**扣除**中间所有 GC 暂停，即标记期间 Mutator 实际运行时间），加入 `_marking_times_s`；
- 用 `G1OldGenAllocationTracker` 记录的 **老年代分配字节 / 应用运行时间** 计算 `last_mutator_period_old_allocation_rate()`，加入 `_allocation_rate_s`；
- 同时更新 `_last_unrestrained_young_size`（每次 Young-only GC 记录 `young_list_desired_length() × Region 大小`，即假设不受堆 reserve 限制时年轻代能达到的大小），用于下一次预测；
- 日志通过 `gc+ihop=debug` 打印 `Basic information (value update): threshold / target occupancy / current occupancy / recent allocation rate / recent marking phase length`。

如果关闭 `G1UseAdaptiveIHOP`，则使用 `G1StaticIHOPControl`：阈值固定为 `InitiatingHeapOccupancyPercent × target_occupancy / 100`，不随标记耗时/分配速率变化；这通常只在对比实验或特殊调优中使用。

## Loop 4: Mixed Candidate Efficiency

Mixed 候选组的 `predict_group_total_time_ms()`、`reclaimable_bytes / 预测耗时` 的组效率、组级排序以及 retained / optional 时间预算，归 [MixedGC 的候选组内部结构](/docs/CS/Java/JDK/JVM/GC/G1/MixedGC.md?id=inside-g1csetcandidategroup) 展开，这里只保留预测回路的视角：

- 组效率分母复用 `G1Analytics` 的卡扫描/合并/复制成本序列，`G1PhaseDependentSeq` 为 mixed 阶段单独积累样本，因此 Loop 4 是 `G1Predictions` 原语在 Young 长度、堆 sizing、IHOP 之后的第四个消费者；
- 实际暂停超出预测时，未完成的组以 optional 形式留到下一轮，同时超时样本抬高 `_cost_per_card_scan_ms_seq` 等序列，后续预测自动变保守，形成负反馈；
- 这也意味着 Mixed 预测的误差会跨轮累积：单次低估会让更多组被归入 optional，而 optional 的跳过本身又让下一轮候选更集中，需要结合 `gc+ergo+cset=debug` 一起看。

## Why Predictions Go Wrong

1. **阶段切换未完成学习**：刚进入 Mixed 时 young-only 序列不能直接代表 Mixed 成本；`G1PhaseDependentSeq` 虽有分阶段序列，但 Mixed 样本初期仍可能不足。
2. **负载突变**：突发大对象/Humongous 分配、RSet 突然变稠密（跨 Region 引用暴增）、大量线程竞争分配，历史平均值反应慢；`G1Predictions` 用标准差和 `G1ConfidencePercent` 补偿，但不能预测完全新型的负载。
3. **小样本偏差**：`samples < 5` 的保护只能缓解，无法替代真实样本；`G1AdaptiveIHOPNumInitialSamples=3` 也意味着新堆启动后 IHOP 很快使用预测值，如果前几次标记被异常事件（如 Full GC、显式 GC）影响，阈值会暂时偏离。
4. **天花板效应**：`MaxGCPauseMillis` 的预算无法突破 `G1NewSizePercent`/`G1MaxNewSizePercent` 和 reserve Region 的硬约束，预算计算再准也受区域数量离散化影响。
5. **统计污染**：Evacuation Failure 的停顿不更新普通统计，但会通过 `record_full_collection`/失败路径改变状态；连续 Full GC 会清空部分历史，需结合日志判断。

调试预测问题时，不要只看 `-Xlog:gc` 的停顿结果，应同时打开 `gc+ergo+heap=debug`（Young/堆调整的预测输入）、`gc+ihop=debug`（阈值与实际占用）、`gc+ergo+cset=debug`（Mixed 候选效率与选择）。

## Logging and Tuning

```bash
# 预测输入/输出：Young 长度、base time、Eden copy time、堆扩缩容
-Xlog:gc+ergo+heap=trace

# IHOP 预测：阈值、目标占用、分配率、标记耗时、是否达到采样数
-Xlog:gc+ihop=debug

# Mixed 候选效率、waste 剪枝与 CSet 选择
-Xlog:gc+ergo+cset=debug,gc+cset=debug

# 汇总生效参数
java -XX:+PrintFlagsFinal -version | grep -E 'G1ConfidencePercent|MaxGCPauseMillis|GCPauseIntervalMillis|GCTimeRatio|G1UseAdaptiveIHOP|InitiatingHeapOccupancyPercent|G1AdaptiveIHOPNumInitialSamples|MinHeapFreeRatio|MaxHeapFreeRatio'
```

调优建议：

- **暂停时间有要求**：首先确认 `MaxGCPauseMillis` 不是设得过小（例如 20ms 以下），G1 的暂停粒度是 Region 级；过小的目标会导致 young 极小、GC 频繁、晋升提前，反而 worsen 吞吐。必要时看 `gc+ergo+heap=trace` 中 `will_fit` 是被空间条件还是时间条件拒绝。
- **不要同时固定 `-Xmn` 又期待 G1 自适应**：`-Xmn`/`NewSize` 会关闭自适应 young 长度，`MaxGCPauseMillis` 对年轻代选择的调节空间基本消失。
- **延迟并发标记**：如果 `gc+ihop=debug` 显示阈值长期很低但旧占用已经很高，检查 `G1UseAdaptiveIHOP` 是否被关闭、`G1ReservePercent`/`G1HeapWastePercent` 是否被调得过大、或者标记耗时样本被一次异常 Full GC 污染。
- **扩容不积极**：在 G1 中，Young GC 后扩容需要连续 4/10 次（或长期平均）超过 `1/(1+GCTimeRatio)`；如果应用只是偶尔超时，不会触发扩容，这是有意避免堆无谓增长。可评估增大 `-Xms` 或 `-XX:MinHeapSize`，而不是随意调小 `GCTimeRatio`。
- **完整闭环**：每次调整后，用 `gc+ergo+heap`、`gc+ihop`、`gc+ergo+cset` 三个视角交叉验证，不要仅凭一次日志片段判断预测是否有效。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 堆布局与 Region](/docs/CS/Java/JDK/JVM/GC/G1.md?id=heap-layout-and-region-roles)
- [G1 Concurrent Marking](/docs/CS/Java/JDK/JVM/GC/G1/ConcurrentMarking.md)
- [G1 Mixed GC](/docs/CS/Java/JDK/JVM/GC/G1/MixedGC.md)
- [G1 Full GC](/docs/CS/Java/JDK/JVM/GC/G1/FullGC.md)

## References

1. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
2. [JDK-8238686: Change default value of MinHeapFreeRatio and MaxHeapFreeRatio to 0 and 100](https://bugs.openjdk.org/browse/JDK-8238686)
3. [Oracle HotSpot Virtual Machine Garbage Collection Tuning Guide - Garbage-First Collector](https://docs.oracle.com/en/java/javase/11/gctuning/garbage-first-garbage-collector.html)
4. [G1: One Garbage Collector To Rule Them All](https://www.infoq.com/articles/G1-One-Garbage-Collector-To-Rule-Them-All/)