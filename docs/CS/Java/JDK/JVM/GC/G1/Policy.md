## Introduction

[YoungCollector](/docs/CS/Java/JDK/JVM/GC/G1/YoungCollector.md) 讲的是“一次暂停怎么执行”，[Predictions](/docs/CS/Java/JDK/JVM/GC/G1/Predictions.md) 讲的是“耗时怎么估”。夹在中间的是 **`G1Policy`**：它不搬对象、不扫卡表，却决定了 G1 几乎所有的“何时做、做多少”：

- 这次暂停要不要顺带启动并发标记（Concurrent Start），还是只做普通 Young GC？
- 下一轮年轻代该有多大：先由暂停目标、MMU 目标、可用空闲 Region 算出 `desired → target`，mutator 运行期间还可由并发精炼线程按 RSet 实际长度不断修订；
- Survivor 最多占多少、晋升年龄阈值是多少；
- Old 区占用是否越过 IHOP 阈值，要不要在暂停结尾置位 `initiate_conc_mark_if_possible`；
- 本轮 Mixed GC 之后要不要继续 Mixed，每轮最多 / 最少选多少 Old Region，允许多少 waste；
- 暂停结束后更新哪些统计、跳过哪些统计、MMU 账本怎么记、堆要不要扩缩。

本页按“对象组成 → 三个闭环 → 暂停前决策 → 年轻代 sizing → Survivor 策略 → IHOP / 标记触发 → **暂停结尾的完整决策顺序与短路条件** → 堆伸缩”的顺序展开。公式细节与各预测序列的数学含义以 [Predictions](/docs/CS/Java/JDK/JVM/GC/G1/Predictions.md) 为准，这里讲它们如何被串成一条决策链。

<div style="text-align: center;">

![G1Policy 三个闭环与协作者](./img/g1-policy-control-loops-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1Policy 三个闭环与协作者：左上是暂停前 Concurrent Start 判定；右上与右中是年轻代 sizing（暂停结尾定目标、mutator 期间并发精炼修订）；下方是 IHOP 阈值更新与暂停结尾的统计反馈环，以及 Mixed GC 的退出判定。</p>

## Object Anatomy: Who Owns What

`G1Policy` 构造时就把几乎所有“决策所需的账本”收拢到自己名下，`G1CollectedHeap` 与 `G1YoungCollector` 只通过指针调用：

| 成员 | 类型 | 职责 | 谁更新 |
| :-- | :-- | :-- | :-- |
| `_predictor` | `G1Predictions` | 带保守项的预测：`davg + stddev_scale × stddev_estimate`；尺度来自 `(100 - G1ConfidencePercent) / 100` | 只读；各 `TruncatedSeq` 提供样本 |
| `_analytics` | `G1Analytics*` | 所有预测序列的集合：分配速率、pending cards、卡合并 / 扫描单价、code root 单价、复制单价、常量其它耗时、暂停时间占比等 | Policy 在各阶段 `report_*` |
| `_remset_tracker` | `G1RemSetTrackingPolicy` | 判定 Region 的 RSet 是否可被标记为 Complete（见 [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)） | 并发标记 / GC |
| `_mmu_tracker` | `G1MMUTracker*` | 滑动时间窗内的 GC 时间预算；`max_pause_time_ms()` 即 `max_gc_time()×1000` | `record_pause()` 加账，`when_sec()` 反推 |
| `_old_gen_alloc_tracker` | `G1OldGenAllocationTracker` | 上一 mutator 周期的 Old 分配字节、增长字节、Humongous 增量 | 分配路径累加，GC 结束 `reset_after_gc()` |
| `_ihop_control` | `G1IHOPControl*` | 计算并发标记启动阈值；自适应或静态实现 | GC 结束 `update_ihop_prediction()` |
| `_young_gen_sizer` | `G1YoungGenSizer` | 年轻代 Region 数上下界；决定是否启用自适应 sizing | 构造与堆扩缩时 |
| `_eden_surv_rate_group` / `_survivor_surv_rate_group` | `G1SurvRateGroup*` | 分别记录 Eden 与 Survivor 按 age 的存活率预测；Eden 的累加存活率用于估复制字节 | GC 结束 `cset_regions_freed()` |
| `_concurrent_start_to_mixed` | `G1ConcurrentStartToMixedTimeTracker` | 记录“并发启动到首次 Mixed”的标记耗时，供自适应 IHOP 用 | 暂停与 Full GC 记录 |
| `_reserve_factor` / `_reserve_regions` | `double` / `uint` | 堆保留比例与 Region 数；目标长度“吃保留区”的上限与它相关 | 堆大小变化 `record_new_heap_size()` |
| `_free_regions_at_end_of_collection` | `uint` | 上次 GC 结束时看到的空闲 Region 数；年轻代目标长度只用这个快照 | 暂停结束更新 |
| `_card_rs_length` / `_pending_cards_at_gc_start` | `size_t` | 本轮进入暂停时记录的 RSet 卡长度与待处理卡数，用于预测和采样 | 本轮开始 / pre-evac 记录 |
| `_young_list_desired_length` / `_young_list_target_length` | `volatile uint` | 期望年轻代长度与受空闲空间约束的目标长度 | `update_young_length_bounds()` |
| `_tenuring_threshold` / `_max_survivor_regions` / `_survivors_age_table` | — | 晋升阈值、Survivor 区 Region 上限、本轮年龄表 | `update_survivors_policy()` 等 |

几个关键设计点：

- **Policy 不持有锁，也不算“当前堆容量”**：它读 `_g1h` 的查询接口，写自己的 `volatile` 字段；年轻代长度修订是无锁的“尽力而为”，注释明确接受“有时早一点或晚一点触发 GC”。
- **两类预测数据分开放**：耗时 / 卡数等样本进 `G1Analytics` 的 `G1PhaseDependentSeq`，按 young-only 与 mixed 两个相位分别维护；存活率进 `G1SurvRateGroup` 的 per-age `TruncatedSeq(10)`，只由 Eden / Survivor Region 自己持有。
- **MMU 账本和 IHOP 账本互不替代**：`G1MMUTracker` 管“`GCPauseIntervalMillis` 窗口内 GC 占了多少时间，离 `MaxGCPauseMillis` 还有多少余量”，IHOP 管“Old 区还能再涨多少就必须开始标记”。

## Three Control Loops

把 Policy 的调用点连起来，会看到三条不同周期的闭环：

| 闭环 | 触发时机 | 输入 | 输出 | 相关方法 |
| :-- | :-- | :-- | :-- | :-- |
| 年轻代 sizing | ① 暂停结束；② 堆初始化 / 扩缩；③ mutator 期间并发精炼线程周期调整 | sizer 上下界、MMU 下次可 GC 时间、分配速率、预估 base time、RSet 长度 | `desired` / `target` 年轻代 Region 数 | `update_young_length_bounds()`、`revise_young_list_target_length()`、`calculate_young_desired_length()`、`calculate_young_target_length()` |
| 并发标记触发 | ① 分配失败路径 / `satisfy_failed_allocation`；② 暂停结尾 `maybe_start_marking()`；③ Full GC 结尾 | Old 占用、本次分配字节、IHOP 阈值、collector state | `initiate_conc_mark_if_possible` 置位；下一轮暂停开头决定是否 Concurrent Start | `need_to_start_conc_mark()`、`maybe_start_marking()`、`decide_on_concurrent_start_pause()` |
| Mixed 推进 / 退出 | Cleanup 暂停结尾排序候选；每轮 Mixed 暂停结尾 | `candidates()->has_more_marking_candidates()`、已选 min/max、waste、optional 预算 | 继续保持 Mixed 或回到 young-only；CSet 大小与 optional 选择 | `record_concurrent_mark_cleanup_end()`、`next_gc_should_be_mixed()`、`calc_min_old_cset_length()`、`calc_max_old_cset_length()` |

三条环并不是独立线程：sizing 与 Mixed 闭环都在 STW 暂停的 Policy 回调中推进；只有“mutator 期间修订年轻代长度”由并发精炼线程（`G1ConcurrentRefine::adjust_young_list_target_length()`）在安全点之外触发，它读 `young_regions_cardset()->occupied()` 与采样的 code roots，再调用 `revise_young_list_target_length()`。这解释了为什么 `_young_list_target_length` 是 `volatile`：写可能来自精炼线程，读来自分配路径的判断 `should_allocate_mutator_region()`。

## Pause-Start Gate: Concurrent Start or Not

`decide_on_concurrent_start_pause()` 在 `G1CollectedHeap::do_collection_pause_at_safepoint_helper()` 的**第一行**、构造 `G1YoungCollector` 之前调用。它只决定“这一轮是不是 Concurrent Start 暂停”，不真正启动并发标记线程；后者由 `record_young_collection_end()` 写状态，返回堆后再 `start_concurrent_cycle()`。

```cpp
// src/hotspot/share/gc/g1/g1Policy.cpp（JDK 25 摘录，节选）
if (_g1h->concurrent_mark_is_terminating()) {
  return;
}
if (collector_state()->initiate_conc_mark_if_possible()) {
  GCCause::Cause cause = _g1h->gc_cause();
  if ((cause != GCCause::_wb_breakpoint) &&
      ConcurrentGCBreakpoints::is_controlled()) {
    log_debug(gc, ergo)("Do not initiate concurrent cycle (whitebox controlled)");
  } else if (!about_to_start_mixed_phase() && collector_state()->in_young_only_phase()) {
    initiate_conc_mark();
  } else if (_g1h->is_user_requested_concurrent_full_gc(cause) ||
             GCCause::is_codecache_requested_gc(cause) ||
             (cause == GCCause::_wb_breakpoint)) {
    collector_state()->set_in_young_only_phase(true);
    collector_state()->set_in_young_gc_before_mixed(false);
    abandon_collection_set_candidates();
    abort_time_to_mixed_tracking();
    initiate_conc_mark();
  } else {
    // 上一轮并发标记线程还在清理 bitmap，不能叠第二轮
  }
}
```

决策树与短路条件：

1. **并发标记线程正在终止**：直接返回，本轮不允许 Concurrent Start；
2. **`initiate_conc_mark_if_possible()` 为 false**：什么都不做，普通暂停；
3. **whitebox 断点控制中且 cause 不是断点**：不启动（断点自身可用于驱动标记）；
4. **没在 Mixed 准备期且处于 `in_young_only_phase()`**：正常路径，调用 `initiate_conc_mark()`；
5. **用户在 Mixed 准备阶段强制发起**（`_g1_user_requested_concurrent_full_gc`、CodeCache GC、`_wb_breakpoint`）：先把状态强行切回 young-only、丢弃当前候选集、清掉 time-to-mixed 记录，再启动。否则 Mixed 候选组的“回收效率”会在 Remark 后被改写，留下过期的 CSet 候选；
6. **其它情况**（上一轮并发标记仍在清理 bitmap）：不启动，避免新周期的 bitmap 被旧线程清掉。并发标记线程清理时会在 yield point 等待停顿，所以这里也不能等它。

`about_to_start_mixed_phase()` 的定义是 `cm_thread()->in_progress() || in_young_gc_before_mixed()`：前者表示标记周期仍在跑，后者表示 Cleanup 已经决定进入 Mixed、但还没开始第一轮 Mixed。两者都意味着“当前已有标记结果待消费”，不应叠加新周期。

`initiate_conc_mark()` 只做两件事：`set_in_concurrent_start_gc(true)`、`set_initiate_conc_mark_if_possible(false)`。`in_concurrent_start_gc` 标志只在这一轮暂停期间有效，暂停结束时由 `record_concurrent_mark_init_end()` 清掉；后续真正表示“标记进行中”的是 `mark_in_progress` 与 `mark_or_rebuild_in_progress`。

## Young Generation Sizing

### Sizer: Fixed or Adaptive

`G1YoungGenSizer` 在构造时看命令行参数选模式：

| 命令行 | `_sizer_kind` | `_use_adaptive_sizing` | min / max 怎么定 |
| :-- | :-- | :-- | :-- |
| 什么都没设 | `SizerDefaults` | true | `G1NewSizePercent` / `G1MaxNewSizePercent` × 堆 Region 数 |
| 只设 `NewSize` | `SizerNewSizeOnly` | true | min = NewSize，max = `G1MaxNewSizePercent` |
| 只设 `MaxNewSize` | `SizerMaxNewSizeOnly` | true | min = `G1NewSizePercent`，max = MaxNewSize |
| 同时设 `NewSize` 与 `MaxNewSize`，且二者不等 | `SizerMaxAndNewSize` | true | 固定上下界，堆大小变化也不重算 |
| `NewSize == MaxNewSize`（含 `-Xmn`） | `SizerMaxAndNewSize` | **false** | 固定年轻代；Mixed 选组走固定策略 |
| 只设 `NewRatio` | `SizerNewRatio` | **false** | min = max = `heap_regions / (NewRatio + 1)`；堆变化时重算比例 |
| 同时设 `NewRatio` 与 `NewSize` / `MaxNewSize` | 打印 warning | 忽略 `NewRatio` | 由 NewSize / MaxNewSize 决定 |

`use_adaptive_young_list_length()` 为 false 时，`calculate_young_desired_length()` 直接返回 `min_young_length_by_sizer`；G1 不再根据暂停目标伸缩年轻代，`revise_young_list_target_length()` 也会被断言拦住不调用。

### Desired: Compute the "Ideal Young Length" First

`update_young_length_bounds()` 是暂停结尾统一入口：先由 `G1Analytics` 预测下一轮的 pending cards、card RSet 长度、code root RSet 长度，然后调用三参数版本。真正计算在 `calculate_young_desired_length()`：

1. **绝对边界**：
   - `absolute_min_young_length = MAX3(sizer.min, survivor_length + 1, allocated_young_length)`。至少保留一个 Eden Region 以保证 Mutator 能推进；已分配超过下界时不能算出比现状更小的值；
   - `absolute_max_young_length = MAX2(sizer.max, absolute_min_young_length)`，容忍 Evac Failure 或修订期间已经超出的现状。
2. **MMU 下限**：`calculate_desired_eden_length_by_mmu()` = `ceil(predict_alloc_rate_ms() × when_max_gc_sec(now) × 1000)`。`predict_alloc_rate_ms()` 在样本不足 3 个时返回 0；`when_sec` 是“按过去窗口的 GC 预算，下一次暂停最早可等到多久之后”（细节见 [Predictions](/docs/CS/Java/JDK/JVM/GC/G1/Predictions.md)）。
3. **Base time**：`predict_base_time_ms()` = 卡合并 + 卡扫描 + code root 扫描 + 常量其它耗时 + Survivor 搬运预测。再把 `predict_retained_regions_evac_time()`（至少 `min_retained_old_cset_length() = 1` 个 retained 组的预测搬运时间）加上，得到 `total_time_ms`。
4. **按暂停目标的 Eden 上限**：`calculate_desired_eden_length_by_pause()` 按 `next_gc_should_be_mixed()` 分支：
   - 下一轮仍是 young-only：走 `calculate_desired_eden_length_before_young_only()`；
   - 下一轮是 Mixed：走 `calculate_desired_eden_length_before_mixed()`，把 `calc_min_old_cset_length(last_marking_candidates_length)` 个 marking 候选组（不超过当前 `from_marking_groups` 里的 Region 数）的预测耗时加到 `base_time_ms`，先替 Old 预留时间，剩下的才给 Eden。

   两个分支都用同一个 `G1YoungLengthPredictor::will_fit(young_length)` 判定，三个“放不下”条件：
   - `young_length >= _base_free_regions`：连空闲 Region 都不够；
   - `base + copy_time + young_other_time > target_pause`：预测暂停超时；
   - `expected_bytes_to_copy > free_bytes`：复制空间不够。`expected_bytes_to_copy = bytes_to_copy × (100 / G1ConfidencePercent) × (100 + TargetPLABWastePct) / 100`；空闲字节扣掉预留的 Eden Region。

   若最小 Eden 都放不下，返回最小值并接受本轮可能超时；若最大值放得下，直接取最大值；否则在 `[min_eden, max_eden]` 上做二分查找，最后保证 `will_fit(result) && !will_fit(result+1)`（除非触到边界）。
5. **合并与钳制**：`desired_eden = max(by_pause, by_mmu)`，`desired_young = desired_eden + survivor_length`，最后 `clamp` 到绝对上下界。

注意 `G1YoungLengthPredictor` 构造时用的是 `_free_regions_at_end_of_collection` 与 `_mmu_tracker->max_gc_time()`，而不是当前实时空闲 Region 数：这样同一次计算对所有候选长度看到的是同一个可用空间基线。

### Target: Constrained by Free Regions and Reserve

`calculate_young_target_length(desired)` 不改“想让年轻代多大”，只决定“在 `free_regions_at_end_of_collection` 与 `_reserve_regions` 下，**现在还能多给多少 Eden Region**”：

| 情形 | 允许新增的 Eden | 说明 |
| :-- | :-- | :-- |
| `allocated_young >= desired` | 0 | 已经达到或超过目标，不再追加，避免提前触发 GC |
| `free <= reserve` | `min(free, desired_eden, max_to_eat)`，且至少 1 | 已经吃到保留区；`max_to_eat_into_reserve = min(sizer.min, ceil(reserve / 2))`，最多再吃这么多，但必须保证 mutator 至少有 1 个 Eden Region |
| `free < desired_eden + reserve` | `free - reserve + min(desired_eden - (free - reserve), max_to_eat)` | 先吃保留区外的空闲，再最多吃 `max_to_eat` 进保留区 |
| `free >= desired_eden + reserve` | `desired_young - allocated_young` | 完全不动保留区 |

最终 `target = allocated_young_length + receiving_additional_eden`。保留区上限同时受两个约束：不能超过 sizer 的最小年轻代，也不能超过保留区的一半（向上取整）；`_reserve_regions = ceil(max_regions × G1ReservePercent / 100)`，在 `record_new_heap_size()` 里随堆扩缩重算。

### Runtime Revision: Only from Concurrent Refinement Threads

`G1ConcurrentRefine::adjust_young_list_target_length()` 调用 `revise_young_list_target_length(card_rs_length, sampled_code_root_rs_length)` 时：

- `pending_cards` 不是用预测值，而是“DCQS 当前卡数 + `predict_dirtied_cards_in_thread_buffers()`”，更贴近即将合并的真实卡数；
- `card_rs_length` 取 `young_regions_cardset()->occupied()`，`code_root_rs_length` 取遍历 CSet Region 累加的 `code_roots_list_length()`；
- 仍走同一套 `calculate_young_desired_length → calculate_young_target_length`，只是 `_free_regions_at_end_of_collection` 还是上次 GC 结束时的快照。

因此运行期修订能对“RSet 长得比预期快”迅速收紧 Eden 目标，但不会凭空知道新的空闲 Region；如果 mutator 已经分配到超过新 target，`should_allocate_mutator_region()` 立刻返回 false，下一次分配触发 GC。

## Survivor Policy and Surv Rate Groups

### Start of Each Pause: Set Promotion Threshold

`record_young_collection_start()` 在 `collect()` 最前面调用（`G1YoungGCNotifyPauseMark` 另记 phase timer 的起止）：

```cpp
// src/hotspot/share/gc/g1/g1Policy.cpp（JDK 25 摘录，节选）
void G1Policy::record_young_collection_start() {
  Ticks now = Ticks::now();
  update_survivors_policy();
  ...
  phase_times()->record_cur_collection_start_sec(now.seconds());
  _eden_surv_rate_group->stop_adding_regions();
  _survivors_age_table.clear();
  assert(_g1h->collection_set()->verify_young_ages(), "region age verification failed");
}
```

`update_survivors_policy()`：

- `desired_max_survivor_regions = ceil(young_list_target_length() / SurvivorRatio)`；用 target 而非实际分配数，避免接近堆尾时因可用 Region 少而错误压低 Survivor，导致本可留在 Survivor 的对象被提前晋升；
- `survivor_size = GrainWords × desired_max_survivor_regions × TargetSurvivorRatio / 100`；
- `_tenuring_threshold = _survivors_age_table.compute_tenuring_threshold(survivor_size)`；年龄表是由上一次 GC 结束时所有 worker 的 `AgeTable` 合并而来；
- `_max_survivor_regions = min(desired_max_survivor_regions, num_available_regions())`，真正能分配的上限再受当前可用 Region 约束；
- `UsePerfData` 下把 tenuring threshold 与 desired survivor size 写入 `GCPolicyCounters`。

### End of Pause: Record Live Words and Prediction Accumulation

`_eden_surv_rate_group` 在暂停开始 `stop_adding_regions()`，暂停结束后 CSet 释放时 `start_adding_regions()` 重新开始记录下一轮新增的 Eden Region。每个新 Eden Region 会被 `set_region_eden(hr)` 安装同一个 group；Region 按 age 对应 `_surv_rate_predictors[age]`。

GC 结束时的 `cset_regions_freed()` 调用两组 `all_surviving_words_recorded(predictor, update)`：

- `update` 仅在 `should_update_surv_rate_group_predictors()` 为真时打开，即 `in_young_only_phase() && !mark_or_rebuild_in_progress()`——Mixed / 标记 / rebuild 期间的存活率不具有“纯年轻代”的代表性，不能污染样本；
- 若本轮某些 age 没有 Region 被记录，`fill_in_last_surv_rates()` 用最后一个已知 age 的存活率补齐，避免序列断档；
- `finalize_predictions()` 对每个 age 做 `predictor.predict_in_unit_interval(seq)`，再累加为 `_accum_surv_rate_pred[i]`；
- `predict_eden_copy_time_ms(count)` 直接取 `accum_surv_rate_pred(count - 1) × GrainBytes` 作为期望复制字节，再乘复制单价；`age` 超过已记录数组长度时以最后一个预测率线性外推。

`G1SurvRateGroup` 的 `TruncatedSeq` 长度固定 10，初始值 `InitialSurvivorRate` 只放在 age 0，新 age 的初始值继承前一个 age 的最新预测；这避免了“新扩展的 age 从 0 开始”导致复制时间严重低估。

## IHOP and Concurrent Mark Trigger

### Old Generation Allocation Ledger

`G1OldGenAllocationTracker` 在两个维度记 Old 分配：

- **毛分配**：`_allocated_bytes_since_last_gc`（非 Humongous Old 分配）与 `_allocated_humongous_bytes_since_last_gc`（Humongous 分配）；两者之和是 `last_period_old_gen_bytes()`，日志 `Old generation allocation in the last mutator period` 打印这个；
- **净增长**：`reset_after_gc(humongous_bytes_after_gc)` 时算
  `last_period_old_gen_growth = 非 Humongous 分配 + max(0, 本轮结束 Humongous 字节 - 上次结束 Humongous 字节)`。
  Eager Reclaim 掉的 Humongous 不会计入增长，只有真正留到本轮结束的 Humongous 增量才算。IHOP 用净增长率乘预测标记耗时，估算标记期间会涨多少 Old；如果误用毛分配，频繁创建又立即回收的大数组会把阈值压得过低。

`record_young_collection_end()` 在普通暂停结尾调用 `reset_after_gc(humongous_regions_count() × GrainBytes)`；Full GC 结束也做同样重置。`record_collection_pause_humongous_allocation(bytes)` 用于把暂停期间分配的 Humongous 字节记到上一个 mutator 周期。

### Static and Adaptive IHOP

`create_ihop_control()` 按 `G1UseAdaptiveIHOP` 选择：

- **`G1StaticIHOPControl`**：阈值恒为 `InitiatingHeapOccupancyPercent × target_occupancy / 100`，只更新 `target_occupancy`（堆扩缩时）与最近 mutator 分配时长；
- **`G1AdaptiveIHOPControl`**：维护长度 10、半衰期 0.05 的 `_marking_times_s` 与 `_allocation_rate_s` 两个 `TruncatedSeq`，至少各有 `G1AdaptiveIHOPNumInitialSamples` 个样本才启用预测，否则退回初始百分比。

自适应阈值公式：

```text
internal_threshold = min(max_capacity × (100 - min(reserve% + waste%, 100)) / 100,
                         target_occupancy × (100 - waste%) / 100)
needed_during_marking = predict(marking_time) × predict(old_growth_rate)
                        + last_unrestrained_young_size
threshold = max(0, internal_threshold - needed_during_marking)
```

- `predict` 使用与其它预测相同的 `G1Predictions` 保守项；
- `last_unrestrained_young_size` 由 `update_allocation_info(mutator_time, young_gen_size)` 传入，取 `young_list_desired_length() × GrainBytes`，表示“若不受保留区约束，标记期间年轻代最多可能有多大”，作为保守缓冲；
- `internal_threshold` 同时受 `max_capacity` 与 `target_occupancy`（提交容量）约束，并扣掉 `G1ReservePercent` 与 `G1HeapWastePercent`。

### Trigger Chain: Set Flag First, Decide at Next Pause Start

`need_to_start_conc_mark(source, alloc_word_size)` 的判定顺序：

1. `about_to_start_mixed_phase()` 为 true → 返回 false（标记/回收周期已在跑或 ready to mixed，不能再叠）；
2. 计算 `marking_request_bytes = non_young_capacity_bytes() + alloc_word_size × HeapWordSize`；
3. 超过 `_ihop_control->get_conc_mark_start_threshold()` 且 `in_young_only_phase()` 才返回 true。

调用点有两类：

- **分配路径**：`satisfy_failed_allocation` 等在大对象 / Old 分配失败时带 `alloc_word_size` 询问；此时可能顺手决定“下一轮暂停用 Concurrent Start”；
- **暂停结尾**：`maybe_start_marking()` 调 `need_to_start_conc_mark("end of GC")`（不带分配字节），若为 true 则 `set_initiate_conc_mark_if_possible(true)`。Concurrent Start 暂停自身结尾不调用 `maybe_start_marking()`，而是清 `in_concurrent_start_gc`；Mixed 退出时回到 young-only 后会再次调用。

置位只表示“下一轮暂停可以启动并发标记”；真正的 `decide_on_concurrent_start_pause()` 在下一轮暂停最开头看 `initiate_conc_mark_if_possible` 与当前状态再决定。这个延迟让“分配失败发现需要标记”和“暂停内状态切换”不会交错。

`update_ihop_prediction(mutator_time_s, this_gc_was_young_only)` 在暂停结尾更新样本：

- 非 young-only 暂停（通常为 Mixed / Last Young 之后的首次 Mixed）且有 `_concurrent_start_to_mixed.has_result()`：把 `last_marking_time()`（Concurrent Start 结束到首次 Mixed 开始的墙钟时间）喂给 `update_marking_length()`；
- young-only 暂停且 `mutator_time_s > 1e-6`：用 `young_list_desired_length()` 作为 `_last_unrestrained_young_size`，并用 `old_gen_alloc_tracker.last_period_old_gen_growth() / mutator_time_s` 计算分配速率加入 `_allocation_rate_s`；同时记录 `mutator_time_s`；
- 样本 `< 1e-6` 秒的极短 mutator 周期被忽略，避免连续 GC 产生极端速率样本。

## Pause-End Decision Chain

`record_young_collection_end(concurrent_operation_is_full_mark, allocation_failure)` 是 Policy 最重的一次回调。它既要在正确时点改状态，又要保证异常路径不污染统计。完整顺序如下，序号与图 2 对应。

<div style="text-align: center;">

![G1Policy 暂停结尾的决策顺序与短路条件](./img/g1-policy-pause-end-sketch.svg)

</div>

<p style="text-align: center;">图 2. G1Policy 暂停结尾的决策顺序与短路条件：从暂停类型判定、状态迁移、统计采样到 IHOP / 年轻代 / 精炼调整；虚线框是跳过分支（allocation failure、GC cause 为 periodic collection）与其影响范围。</p>

### 1. Determine Pause Type and Duration

```cpp
double start_time_sec = phase_times()->cur_collection_start_sec();
double end_time_sec = Ticks::now().seconds();
double pause_time_ms = (end_time_sec - start_time_sec) * 1000.0;

G1GCPauseType this_pause =
  collector_state()->young_gc_pause_type(concurrent_operation_is_full_mark);
bool is_young_only_pause = G1GCPauseTypeHelper::is_young_only_pause(this_pause);
```

`young_gc_pause_type` 结合 collector state 与 `concurrent_operation_is_full_mark` 区分 `YoungGC`、`LastYoungGC`、`ConcurrentStartMarkGC`、`ConcurrentStartUndoGC`、`MixedGC`。`ConcurrentStartUndoGC` 只在“由 Humongous 分配触发、且 IHOP 条件不满足”时出现：它带 `in_concurrent_start_gc`，但只是撤销/回退一次并发启动，不设置真正的 `mark_in_progress`。

### 2. Marking State: Two Mutually Exclusive Branches

- 若 `is_concurrent_start_pause(this_pause)`：调用 `record_concurrent_mark_init_end()`，仅清 `in_concurrent_start_gc`，并断言 `initiate_conc_mark_if_possible` 已清；
- 否则：调用 `maybe_start_marking()`。它会检查 `need_to_start_conc_mark("end of GC")`；注意在 `LastYoungGC` 时 `in_young_gc_before_mixed` 仍为 true，`about_to_start_mixed_phase()` 让检查直接返回 false；Mixed 时还没切回 young-only，也返回 false；只有 young-only 普通暂停或 Mixed 退出后（此时状态已切回 young-only）才可能置位。

### 3. Compute Mutator Time and Stats Flags

- `app_time_ms = start_time_sec × 1000 - analytics->prev_collection_pause_end_ms()`；小于 `MIN_TIMER_GRANULARITY`（`1e-7` ms）时设为 `1.0` ms，避免计时器粒度导致的除零或极小值；
- `update_stats = !allocation_failure`。`allocation_failure` 指“发生 evacuation failure，且因此分配失败”，不是任意 evacuation failure；发生它时本轮暂停时间与卡统计会严重偏斜，全部跳过采样，但不跳过状态迁移与 MMU 记账；
- `update_stats` 为真时：`alloc_rate_ms = collection_set()->eden_region_length() / app_time_ms`；只统计 Eden Region 数，Humongous 单独分配且不影响本轮停顿窗口，故忽略。

### 4. record_pause: Record MMU, Pause Ratio, and Time-to-Mixed

`record_pause(this_pause, start, end, allocation_failure)`：

- 非 `FullGC` 一律 `_mmu_tracker->add_pause(start, end)`，溢出队列时丢掉最旧条目，仍按当前窗口累计 GC 时间；超过 `max_gc_time` 时打 `MMU target violated`；
- `!allocation_failure` 才调用 `update_gc_pause_time_ratios()`：更新 `recent_gc_times_ms` 与 `recent_prev_end_times_for_all_gcs_sec`，算短期 / 长期暂停占比；对 Cleanup / Remark 用 `append_prev_collection_pause_end_ms(pause_time_ms)`，其余用 `set_prev_collection_pause_end_ms(end_sec × 1000)`，因为 Cleanup / Remark 不是完整 mutator 周期的结束点，需要把暂停时间补进“上次暂停到下次暂停”的间隔；
- 无论是否 allocation failure，都调用 `update_time_to_mixed_tracking()`：
  - Full GC：清空 tracker；
  - Cleanup / Remark / YoungGC / LastYoungGC：累加非 mutator 暂停时间；
  - ConcurrentStartMarkGC：非 periodic collection 才记录“并发启动暂停结束时间”；
  - ConcurrentStartUndoGC：断言 cause 是 `_g1_humongous_allocation`，不记；
  - MixedGC：记录首次 Mixed 暂停开始时间，形成 `last_marking_time()`（并发启动到首次 Mixed 之间的 mutator 时间，扣掉中间暂停）。

### 5. State Transition Branches

| 暂停类型 | 动作 |
| :-- | :-- |
| `LastYoungGC`（Mixed 前最后一次 young-only） | 断言不是 Concurrent Start；`in_young_only_phase=false`，`in_young_gc_before_mixed=false`；Cleanup 早已决定 Mixed ready，这里只推进状态 |
| `MixedGC` | 若 `!next_gc_should_be_mixed()`（`has_more_marking_candidates()` 为 false）：`in_young_only_phase=true`，断言 marking 候选已全部处理，调用 `maybe_start_marking()`；否则继续留在 Mixed |
| 其余 young-only | 不改这两项状态 |

### 6. Restore Eden Age Groups

`_eden_surv_rate_group->start_adding_regions()`：无论哪种暂停、是否 allocation failure，都把 Eden 存活率记录指针归零，下一轮分配的 Eden Region 从 age 0 开始挂到这个组。Survivor 组的管理在 `transfer_survivors_to_cset()` 内独立进行。

### 7. Sample Prediction Data (update_stats Only)

若未发生 allocation failure，从 `G1GCPhaseTimes` 的 work items 汇总真实工作量并更新 `G1Analytics`：

| 指标 | 样本来源 | 采样门槛 / 计算 | 更新到 |
| :-- | :-- | :-- | :-- |
| 卡合并单价 | `MergeRS` + `OptMergeRS` 的 `MergeRSCards` + `MergeLB` 的 `MergeLBDirtyCards`；时间含 `MergeER / MergeRS / MergeLB / OptMergeRS` 平均时长 + distribute log buffers 时间 | 合并卡数 `≥ G1NumCardsCostSampleThreshold` | `_cost_per_card_merge_ms_seq`（按 young-only 分相位） |
| 卡扫描单价 | `ScanHR` + `OptScanHR` 的 `ScanHRScannedCards` | 扫描卡数 `≥ G1NumCardsCostSampleThreshold` | `_cost_per_card_scan_ms_seq` |
| 扫描 / 合并比 | `scanned_cards_from_rs = max(0, 总扫描卡 - 日志缓冲合并卡)` / `merged_cards_from_rs` | 有 RSet 合并卡才算，日志重复使扫描卡可能更少 | `_card_scan_to_merge_ratio_seq` |
| Code root 单价 | `CodeRoots` + `OptCodeRoots` 的 `CodeRootsScannedNMethods` | 数量 `≥ G1NumCodeRootsCostSampleThreshold` | `_cost_per_code_root_ms_seq` |
| 每字节复制单价 | `(ObjCopy + OptObjCopy) / MergePSS.CopiedBytes` | `copied_bytes > 0` | `_cost_per_byte_copied_ms_seq` |
| 每年轻 Region 其它耗时 | `young_other_time_ms() / young_region_length` | young Region 数 > 0 | `_young_other_cost_per_region_ms_seq` |
| 每 Old Region 其它耗时 | `non_young_other_time_ms() / initial_old_region_length` | Old Region 数 > 0 | `_non_young_other_cost_per_region_ms_seq` |
| 常量其它耗时 | `constant_other_time_ms(pause_time_ms)` | 每轮 | `_constant_other_time_ms_seq` |
| pending cards / card RSet 长度 / code root 数 | `_pending_cards_at_gc_start`、`_card_rs_length`、`total_code_roots_scanned` | 每轮 | 对应 phase-dependent 序列 |

`other_time_ms()` 定义为 `pause_time_ms - cur_collection_par_time_ms()`；`constant_other_time_ms()` 再从其它时间里扣掉 young / non-young 的按 Region 其它耗时。这个定义保证并行阶段都被 `cur_collection_par_time_ms` 覆盖，非并行固定开销不会混进 Region 单价里。

### 8. Commit Marking State for Concurrent Start

```cpp
if (G1GCPauseTypeHelper::is_concurrent_start_pause(this_pause)) {
  collector_state()->set_mark_in_progress(concurrent_operation_is_full_mark);
  collector_state()->set_mark_or_rebuild_in_progress(concurrent_operation_is_full_mark);
}
```

- 正常 Concurrent Start（MarkGC）：`concurrent_operation_is_full_mark=true`，两个标志置 true；后续并发标记线程开始真正标记；
- Humongous 分配触发的 Concurrent Start 但没有越过 IHOP：`concurrent_operation_is_full_mark=false`，两个标志保持 false，本轮只是 Undo GC——SATB 启动后又撤销，不进入完整标记周期；
- 在此之前断言 `!(is_concurrent_start_pause && mark_or_rebuild_in_progress())`：Concurrent Start 不可能叠在上一轮标记还在进行时。

`concurrent_operation_is_full_mark()` 的定义进一步确认了这点：`in_concurrent_start_gc() && (gc_cause != _g1_humongous_allocation || need_to_start_conc_mark())`。

### 9. Free Region Snapshot

`_free_regions_at_end_of_collection = _g1h->num_free_regions()`：放在年轻代与 IHOP 重算之前，给它们同一个“暂停刚结束时空闲空间”的视图。注意 CSet 已在 `post_evacuate_collection_set` 释放，所以这里读到的是已归还 Region 后的数量。

### 10. Recompute Young Gen and IHOP (Periodic GC Short-Circuit)

```cpp
if (_g1h->gc_cause() != GCCause::_g1_periodic_collection) {
  update_young_length_bounds();
  _old_gen_alloc_tracker.reset_after_gc(_g1h->humongous_regions_count() * G1HeapRegion::GrainBytes);
  update_ihop_prediction(app_time_ms / 1000.0,
                         G1GCPauseTypeHelper::is_young_only_pause(this_pause));
  _ihop_control->send_trace_event(_g1h->gc_tracer_stw());
} else {
  abort_time_to_mixed_tracking();
}
```

**periodic collection 短路的原因**：周期 GC（`G1PeriodicGCInvokesConcurrent` 或服务线程触发）通常在应用空闲时发生，mutator 时间与并发标记速度都不具代表性，若喂给 IHOP 会让预测标记时间偏短、启动过晚；因此只清空 time-to-mixed 记录，不更新年轻代边界、Old 分配账本与 IHOP 样本。

### 11. Concurrent Refinement Adjustment

最后把本轮“日志缓冲卡”处理时间与下一轮需要的精炼量交给并发精炼：

- 目标时间 `logged_cards_time_goal_ms = max_gc_time_ms × G1RSetUpdatingPauseTimePercent / 100`；
- `logged_cards_processing_time()` 用 `logged_dirty_cards / scan_heap_roots_cards` 把 `ScanHR + OptScanHR` 总时间按比例缩放，再加 `MergeLB` 与 distribute log buffers 时间；当日志卡数不少于扫描卡数时不做缩放，全算给日志卡（注释说明日志缓冲可能重复，但重复在缓冲区里就已被脏标记去重，误差有限）；
- `G1ConcurrentRefine::adjust_after_gc(logged_cards_time_ms, logged_cards, predicted_thread_buffer_cards, logged_cards_time_goal_ms)` 据此调整精炼线程目标与待处理卡预算；
- 日志 `gc+ergo+refine` 会打印 goal / actual 与是否 exceeded，和 [Refinement](/docs/CS/Java/JDK/JVM/GC/G1/Refinement.md) 的线程数模型直接对应。

### Short-Circuit Conditions Quick Reference

| 条件 | 跳过什么 | 保留什么 | 备注 |
| :-- | :-- | :-- | :-- |
| `allocation_failure=true` | 所有统计样本采样（年轻代分配率、卡单价、复制单价、常量耗时等）；`record_pause` 里的暂停占比更新 | 状态迁移、MMU 加账、time-to-mixed、eden 组重启、标记状态、年轻代重算、IHOP 更新、精炼调整 | `update_stats=false`；`record_pause` 的 `allocation_failure` 参数只跳过占比 |
| cause 为 `_g1_periodic_collection` | `update_young_length_bounds()`、`reset_after_gc`、`update_ihop_prediction`、trace event | 状态迁移、MMU、统计采样（若未 allocation failure）、精炼调整 | 额外 `abort_time_to_mixed_tracking()` |
| Concurrent Start（MarkGC） | `maybe_start_marking()`（改走 `record_concurrent_mark_init_end()`） | 统计采样、MMU、年龄组、标记标志 = true、年轻代重算 | 真正 `start_concurrent_cycle` 在暂停返回后由堆执行 |
| Concurrent Start Undo | 同上 | 标记标志 = false | cause 必须为 `_g1_humongous_allocation`；`in_concurrent_start_gc` 仍在本轮置位 |
| 暂停为 `LastYoungGC` | 不切 young-only（Cleanup 时已 ready） | 只清 `in_young_gc_before_mixed` | `maybe_start_marking()` 被 `about_to_start_mixed_phase()` 挡掉 |
| Mixed 且候选耗尽 | 继续 Mixed | 切回 `in_young_only_phase=true`；再次 `maybe_start_marking()` | 断言 `!has_more_marking_candidates()` |

## Cleanup, Remark and Full GC Transitions

### Cleanup: Finalizing Mixed Candidates

`record_concurrent_mark_cleanup_end(has_rebuilt_remembered_sets)` 在 Cleanup 暂停末尾：

- 若带有 RSet rebuild：`candidates()->sort_marking_by_efficiency()` 按回收效率排序 marking 候选组；`mixed_gc_pending = next_gc_should_be_mixed()`；
- 若 `!mixed_gc_pending`：清空 time-to-mixed，日志提示“candidate old regions not available”；
- `in_young_gc_before_mixed = mixed_gc_pending`；清 `mark_or_rebuild_in_progress`，置 `clearing_bitmap`；
- 记录 cleanup 耗时样本并 `record_pause(Cleanup, ...)`。

此后若 `in_young_gc_before_mixed=true`，下一次暂停类型是 `LastYoungGC`，再下一次才是 `MixedGC`；若没有 Mixed 候选，则直接回到普通 young-only，不会凭空进入 LastYoung 状态。

Remark 的 `record_concurrent_mark_remark_start/end()` 只负责记录时间与调用 `record_pause(Remark, ...)`；Remark 本身在 `G1ConcurrentMark` 里执行类卸载与弱引用处理，Policy 只记账。

### Full GC: Reset Heuristics and Restart

`record_full_collection_start()`：

- 记 `_full_collection_start_sec`；
- `set_in_young_only_phase(false)`、`set_in_full_gc(true)`；
- `_collection_set->abandon_all_candidates()`：Full GC 会重置堆布局，Mixed 候选不能再用；
- `_pending_cards_at_gc_start = 0`。

`record_full_collection_end()`：

- `set_in_full_gc(false)`；强制 `in_young_only_phase=true`、`in_young_gc_before_mixed=false`；
- `initiate_conc_mark_if_possible = need_to_start_conc_mark("end of Full GC")`：Full GC 后 Old 若仍高位，允许下次暂停直接并发启动；
- 清 `in_concurrent_start_gc`、`mark_in_progress`、`mark_or_rebuild_in_progress`、`clearing_bitmap`；
- `_eden_surv_rate_group->start_adding_regions()`；`_survivor_surv_rate_group->reset()`；
- 刷新 `_free_regions_at_end_of_collection`；`update_young_length_bounds()`；`old_gen_alloc_tracker.reset_after_gc(...)`；
- `record_pause(FullGC, ...)`：MMU **不加账**（`record_pause` 对 FullGC 跳过 `add_pause`），暂停占比更新；time-to-mixed 清空。

### Mixed Budget Parameters

| 方法 / 常量 | 计算 | 用途 |
| :-- | :-- | :-- |
| `allowed_waste_in_collection_set()` | `G1HeapWastePercent × capacity / 100` | CSet 允许的未回收字节上限；超过则停止加入低效 Old Region |
| `min_retained_old_cset_length()` | 固定 1 | 保证 Retained 组至少有 1 个 Region 进入 CSet，避免饥饿 |
| `calc_min_old_cset_length(num_candidate_regions)` | `ceil(num_candidate_regions / max(G1MixedGCCountTarget, 1))` | 分母用**首次** marking 候选总数，而不是当前剩余数；保证一个周期内不超过目标轮数吃完候选 |
| `calc_max_old_cset_length()` | `ceil(num_committed_regions × G1OldCSetRegionThresholdPercent / 100)` | 单轮 Mixed 的 Old Region 上限，按已提交 Region 数而非堆最大容量算 |
| `optional_prediction_fraction()` | 0.2 | 预估时间时把 20% 留给 optional / retained |
| `optional_evacuation_fraction()` | 0.75 | optional 转移循环中，把剩余暂停预算的 75% 作为下一组的时间上限 |
| `max_time_for_retaining()` | `max_pause_time_ms × 0.2` | Retained Region 的总时间预算 |

这些参数在 CSet Chooser 与 [Mixed GC](/docs/CS/Java/JDK/JVM/GC/G1/MixedGC.md) 的候选筛选里使用；`calc_min_old_cset_length()` 还被 `calculate_desired_eden_length_before_mixed()` 用来为下一轮 Mixed 预留 Old 组耗时。

## Heap Resizing Policy

堆伸缩决策由 `G1HeapSizingPolicy` 负责，对象归 `G1CollectedHeap` 所有，但读的是 `G1Analytics` 的暂停占比与 `G1HeapRegion` 常量。

### Expansion After Young Collection

`young_collection_expansion_amount()` 在每次年轻代 / Mixed 暂停收尾的 `expand_heap_after_young_collection()` 中调用，只扩不缩：

- 目标阈值 `pause_time_threshold = 1 / (1 + GCTimeRatio)`；当 `capacity <= max_capacity / 2` 时，阈值按 `capacity / (max_capacity / 2)` 线性缩小，下限 1%，让小堆更容易扩容；
- 短期占比 `short_term_pause_time_ratio` 高于阈值时计一次超出并累计超出量；当超出次数达到 `MinOverThresholdForGrowth`，或历史窗口已填满且长期占比仍高于阈值，则触发扩容；
- 扩容基准：小于 `InitialHeapSize / 4` 时取“回到 Initial 的一半差额”；否则取 `min(uncommitted × G1ExpandByPercentOfAvailable / 100, committed)`，再按超出幅度线性缩放：
  - 超出量小于 `StartScaleDownAt`（= pause threshold）：按比例缩小，下限 0.2；
  - 超出量大于 `StartScaleUpAt`（= 1.5× threshold）：线性放大，上限 2；
- 最终 clamp 到 `[1 Region, uncommitted]`，然后清空计数窗口；
- 若 `capacity` 已等于 `max_capacity`，直接清空窗口返回 0。

### Resizing on the Full Collection / Remark Path

`full_collection_resize_amount(expand, allocation_word_size)` 由 Full GC 分配失败路径与 Remark 调用：

- 把本次 `allocation_word_size` 计入 `used_after_gc`；若为 Humongous 分配，按整 Region 对齐；再扣除 `unused_committed_regions` 与当前 Eden Region 占用（避免 Remark 时任意 Eden Region 数扭曲判断）；
- 由 `MinHeapFreeRatio`、`MaxHeapFreeRatio` 反推目标容量上下界：`desired_capacity = used_after_gc / (1 - free_ratio)`；夹到 `[MinHeapSize, MaxHeapSize]`；
- `capacity < minimum_desired_capacity` → 扩容差额；`capacity > maximum_desired_capacity` → 缩容差额；否则不变；
- 与 young collection 的扩张策略互补：只有 Full GC / Remark 这条路径会缩容。

## Observability and Tuning

```bash
# 年轻代 sizing 全过程：sizer、绝对边界、MMU / pause 目标、reserve 吃进多少、最终 target
-Xlog:gc+ergo+heap=trace

# IHOP 阈值、internal threshold、分配速率、预测标记时间、是否启用预测
-Xlog:gc+ihop=debug

# 暂停占比与扩容决策
-Xlog:gc+ergo+heap=debug

# 查看生效参数
java -XX:+PrintFlagsFinal -version | grep -E 'GCPauseIntervalMillis|MaxGCPauseMillis|GCTimeRatio|G1NewSizePercent|G1MaxNewSizePercent|G1UseAdaptiveIHOP|InitiatingHeapOccupancyPercent|G1AdaptiveIHOPNumInitialSamples|G1HeapWastePercent|G1OldCSetRegionThresholdPercent|G1MixedGCCountTarget|G1ReservePercent'
```

读日志时的几个对应关系：

| 日志字段 / 阶段 | 对应方法 | 怎么读 |
| :-- | :-- | :-- |
| `Young list length update: ... desired ... target` | `update_young_length_bounds()` | desired 由暂停 / MMU 目标算出；target 是受空闲 Region 与 reserve 夹过后的值 |
| `Young target length: Fully / Partially / No need to use reserve` | `calculate_young_target_length()` | 出现 Fully eat 说明堆已接近 reserve，target 被压到最多 `max_to_eat_into_reserve` 且至少 1 个 Eden |
| `Predicted base time: ...` | `predict_base_time_ms()` | 拆分卡合并、卡扫描、code root、常量其它、Survivor 搬运，看哪一项占主导 |
| `Request concurrent cycle initiation ... occupancy higher than threshold` | `need_to_start_conc_mark()` | 注意 `source` 是分配失败还是 `end of GC`；被 `about_to_start_mixed_phase` 挡掉时不会有这条日志 |
| `Do not initiate concurrent cycle (concurrent cycle already in progress)` | `decide_on_concurrent_start_pause()` | 上轮标记清理未结束，本轮被迫继续 young-only |
| `Basic information ... threshold` / `Adaptive IHOP information` | `G1IHOPControl::print()` | adaptive 阈值 = internal target −（预测标记时间 × 预测 Old 增长率 + unrestrained young 大小）；预测未启用时显示 initial 百分比 |
| `MMU target violated` | `G1MMUTracker::add_pause()` | 过去 `GcPauseIntervalMillis` 窗口内 GC 总时间超过 `MaxGCPauseMillis` |
| `Heap expansion: short term ... long term ... threshold ... resize by` | `G1HeapSizingPolicy` | 看阈值、短期 / 长期占比与 scale 后的扩容字节 |

调优原则：

1. **不要把 `G1NewSizePercent` 当固定年轻代**：它只是自适应下界；要固定用 `NewSize == MaxNewSize`（或 `NewRatio`），此时 `use_adaptive_young_list_length=false`，Policy 不再按暂停目标伸缩；
2. **`MaxGCPauseMillis` 先影响的是 Eden 目标而非硬保证**：`G1YoungLengthPredictor` 用预测值做二分；若日志一直显示“最小 Eden 也放不下”，说明 Survivor / base time / retained 已经吃掉预算，应先看 Survivor 是否过大、RSet 扫描是否过贵，而不是继续压低 `MaxGCPauseMillis`；
3. **IHOP 启动太晚先看 `gc+ihop=debug` 的预测样本数**：`G1AdaptiveIHOPNumInitialSamples` 不足时使用 initial 百分比；样本足够后阈值由 `predict(marking_time) × predict(old_growth_rate) + last_unrestrained_young_size` 决定。若应用 Old 增长很慢但堆很快满，检查 `G1HeapWastePercent` / `G1ReservePercent` 是否让 `internal_threshold` 偏低；
4. **频繁 `MMU target violated` 不等于 G1 失控**：MMU 窗口长度由 `GCPauseIntervalMillis` 决定，预算由 `MaxGCPauseMillis` 决定；如果单次暂停已接近预算上限，窗口滑出前再发生第二次暂停就必然触发 violation。先看 `gc+phases` 的真实主导阶段，再考虑是否需要调整 `GCPauseIntervalMillis`；
5. **Mixed 预算先看 `G1MixedGCCountTarget` 与候选数**：`calc_min_old_cset_length` 决定“至少吃多少”，`calc_max_old_cset_length` 决定“至多吃多少”；调大 `G1MixedGCCountTarget` 会降低每轮最小旧区数，但增加 Mixed 轮数；调大 `G1OldCSetRegionThresholdPercent` 会抬高单轮上限，需要确认 Eden 目标仍给 Old 留够时间；
6. **`-Xlog:gc+ergo+heap=trace` 是验证 sizing 因果的最直接证据**：它把绝对边界、MMU / pause 两个 Eden 候选、reserve 分支都打出来，比只看最终 `target` 更可靠。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 停顿预测模型](/docs/CS/Java/JDK/JVM/GC/G1/Predictions.md)
- [G1 YoungCollector 任务编排](/docs/CS/Java/JDK/JVM/GC/G1/YoungCollector.md)
- [G1 Mixed GC](/docs/CS/Java/JDK/JVM/GC/G1/MixedGC.md)
- [G1 暂停状态机](/docs/CS/Java/JDK/JVM/GC/G1/PauseStateMachine.md)
- [G1 并发精炼](/docs/CS/Java/JDK/JVM/GC/G1/Refinement.md)

## References

1. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
2. [JEP 423: Region Pinning for G1](https://openjdk.org/jeps/423)
3. [JEP 522: G1: Improve Throughput by Reducing Synchronization](https://openjdk.org/jeps/522)