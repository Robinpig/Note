## Introduction

GC 日志里的暂停名不是 `G1CollectedHeap` 里某个枚举变量直接打印出来的。G1 只维护一组布尔“相位位”，真正的暂停名由 `G1CollectorState::young_gc_pause_type()` 在触发暂停时推导：

```text
Pause Young (Normal)
Pause Young (Concurrent Start)
Pause Young (Prepare Mixed)
Pause Young (Mixed)
Pause Remark
Pause Cleanup
Pause Full
```

同一轮“年轻代收集”在不同相位位下会得到四个不同名字，而 `Remark` / `Cleanup` 是并发周期里的独立 STW 暂停。理解这套状态机，才能回答三个常见问题：

- 为什么日志里先出现 `Concurrent Start`，后面却是一次 `Mixed` 而不是 `Prepare Mixed`；
- 为什么 `Cleanup` 之后有时直接回到 `Young-only`，有时要先来一次 `Prepare Mixed`；
- 为什么 `System.gc()`、`CodeCache`、`Humongous` 分配都能触发并发周期，但进入的路径和结果不一样。

G1 的状态切换还必须跨 Safepoint：mutator 线程在 `try_collect()` 里决定要 GC，真正执行却由 VMThread 在 VM Operation 里完成。**相位位解决“现在处于哪一段”，VM Operation 解决“谁在什么时候改这段状态”**。

<div style="text-align: center;">

![G1 暂停与周期状态机](./img/g1-pause-state-machine-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 暂停与周期状态机：上半部分是 `Young-only → Concurrent Start → Concurrent Mark → Remark → Cleanup → Prepare Mixed → Mixed → Young-only` 的轮转，以及 Full GC 旁路；下半部分列出 `G1CollectorState` 八个字段的置位/清除时机与四类跨 Safepoint 的 VM Operation。虚线表示不经过完整并发周期的返回路径。</p>

## Phase Bits

`G1CollectorState` 没有用单个枚举表示“当前阶段”，而是把阶段拆成可独立变化的位。原因是同一次暂停可能同时承担两个语义：`Concurrent Start` 既是 Young GC，又是并发周期的起点；`Prepare Mixed` 既是 Young GC，又是“下一次进入 Mixed”的标记。如果用一个枚举，暂停开始时就要提前知道终点，代码会被迫在多个位置预判未来。

```cpp
// src/hotspot/share/gc/g1/g1CollectorState.hpp（JDK 25 摘录）
bool _in_young_only_phase;
bool _in_young_gc_before_mixed;
bool _in_concurrent_start_gc;
bool _initiate_conc_mark_if_possible;
bool _mark_in_progress;
bool _mark_or_rebuild_in_progress;
bool _clearing_bitmap;
bool _in_full_gc;
```

| 字段 | 置位时机 | 清除时机 | 语义 |
| :-- | :-- | :-- | :-- |
| `_in_young_only_phase` | 初始为 true；Mixed 结束、Full GC 结束 | `Prepare Mixed` 暂停结束置 false；Full GC 开始置 false | 原始相位位：true 表示 Young-only，false 表示 Mixed（Full GC 期间另由 `_in_full_gc` 屏蔽） |
| `_in_young_gc_before_mixed` | Cleanup 结束且 `next_gc_should_be_mixed()` 为真 | `Prepare Mixed` 暂停结束；Cleanup 发现没有候选；Full GC 结束 | “下一次年轻代暂停是进入 Mixed 前的最后一次 Young GC” |
| `_in_concurrent_start_gc` | `decide_on_concurrent_start_pause()` 调 `initiate_conc_mark()` | 本次 Concurrent Start 暂停结束的 `record_concurrent_mark_init_end()` | **只在暂停期间有效**，决定本轮暂停名叫 Concurrent Start |
| `_initiate_conc_mark_if_possible` | `maybe_start_marking()`、`force_concurrent_start_if_outside_cycle()`、Full GC 结束 | `initiate_conc_mark()` 消费；Full GC 结束会重算 | “下一次暂停开始时，如果条件允许就启动并发周期” |
| `_mark_in_progress` | Concurrent Start 暂停结束且本轮是 full mark | Remark 结束的 `record_concurrent_mark_remark_end()` | 并发标记正在进行（从 Concurrent Start 结束到 Remark 结束） |
| `_mark_or_rebuild_in_progress` | 同上（Concurrent Start 结束且 full mark） | Cleanup 结束 | 标记或 RSet 重建窗口；此窗口内保持 young-only，不允许叠加 Mixed |
| `_clearing_bitmap` | Cleanup 结束 | `G1ConcurrentMark::concurrent_cycle_end()` 收尾 | 下一个标记位图正由并发线程清理；这期间 CSet 里的 Old Region 可能还带旧标记，暂停清 CSet 时要据此决定是否 `clear_bitmap_for_region()` 并重置 TAMS |
| `_in_full_gc` | `record_full_collection_start()` | `record_full_collection_end()` | Full GC 旁路标记，使两个 phase getter 都返回 false |

两个对外 phase getter 都加了 `!_in_full_gc` 保护：

```cpp
// src/hotspot/share/gc/g1/g1CollectorState.hpp（JDK 25 摘录）
bool in_young_only_phase() const { return _in_young_only_phase && !_in_full_gc; }
bool in_mixed_phase() const { return !_in_young_only_phase && !_in_full_gc; }
```

这意味着 Full GC 期间既不是 Young-only，也不是 Mixed；要判断“是否在完整堆压缩”，必须看 `in_full_gc()`，不能靠 `!in_young_only_phase()` 反推。

## Pause Type Derivation

### `young_gc_pause_type()`

年轻代暂停的类型只取决于四个条件，按优先级从高到低：

```cpp
// src/hotspot/share/gc/g1/g1CollectorState.cpp（JDK 25 摘录）
G1GCPauseType G1CollectorState::young_gc_pause_type(bool concurrent_operation_is_full_mark) const {
  assert(!in_full_gc(), "must be");
  if (in_concurrent_start_gc()) {
    return concurrent_operation_is_full_mark ? G1GCPauseType::ConcurrentStartMarkGC :
                                               G1GCPauseType::ConcurrentStartUndoGC;
  } else if (in_young_gc_before_mixed()) {
    return G1GCPauseType::LastYoungGC;
  } else if (in_mixed_phase()) {
    return G1GCPauseType::MixedGC;
  } else {
    return G1GCPauseType::YoungGC;
  }
}
```

`G1GCPauseTypeHelper::to_string()` 再把内部枚举翻译成日志字符串：

| 枚举 | 日志名 | 触发条件 |
| :-- | :-- | :-- |
| `YoungGC` | `Normal` | Young-only 阶段，未请求并发启动，也不在进入 Mixed 前的最后一轮 |
| `ConcurrentStartMarkGC` | `Concurrent Start` | `in_concurrent_start_gc()` 且 `concurrent_operation_is_full_mark == true` |
| `ConcurrentStartUndoGC` | `Concurrent Start` | `in_concurrent_start_gc()` 且 `concurrent_operation_is_full_mark == false`，本轮会撤销并发标记 |
| `LastYoungGC` | `Prepare Mixed` | `in_young_gc_before_mixed()` 为真，本次 Young GC 是 Mixed 开始前的最后一步 |
| `MixedGC` | `Mixed` | `in_mixed_phase()` 为真，CSet 里带有 Old 候选 |
| `Remark` | `Remark` | 独立暂停，不走 `young_gc_pause_type()` |
| `Cleanup` | `Cleanup` | 独立暂停，不走 `young_gc_pause_type()` |
| `FullGC` | `Full` | Full GC 旁路 |

注意两点：

1. **`Concurrent Start` 的 Mark 与 Undo 在日志里同名**。`to_string()` 对两者都返回 `"Concurrent Start"`，要区分必须看前后是否真的启动了 `G1ConcurrentMarkThread`、是否有 `Remark/Cleanup`，或者开 `gc+ergo=debug` / JFR 的并发阶段事件。
2. **`Prepare Mixed` 本身就是一次 Young GC**。它只回收 Eden / Survivor，不搬 Old；把它理解成“为 Mixed 做准备的 Young GC”比“Mixed 的第一轮”准确。

### When Is It an Undo GC?

`concurrent_operation_is_full_mark()` 决定 `ConcurrentStartMarkGC` 还是 `ConcurrentStartUndoGC`：

```cpp
// src/hotspot/share/gc/g1/g1Policy.cpp（JDK 25 摘录）
bool G1Policy::concurrent_operation_is_full_mark(const char* msg) {
  return collector_state()->in_concurrent_start_gc() &&
    ((_g1h->gc_cause() != GCCause::_g1_humongous_allocation) ||
     need_to_start_conc_mark(msg));
}
```

- 如果触发原因是普通分配失败、显式 `System.gc()`、CodeCache GC 等，只要 `in_concurrent_start_gc()` 为真，就是 full mark。
- 如果触发原因是 `_g1_humongous_allocation`，它还要再查一次 `need_to_start_conc_mark()`：Humongous 分配在 `attempt_allocation_humongous()` 一开始就可能请求并发周期，但到真正决定暂停时，堆占用可能因为别的原因回落、或已经进入 `about_to_start_mixed_phase()`，此时 IHOP 不再要求标记，本次 Concurrent Start 就退化为 Undo GC。

真正重新判断的时机是在 `G1YoungCollector::collect()` 里：`post_evacuate_collection_set()` 返回之后、`record_young_collection_end()` 之前，会再执行一次 `concurrent_operation_is_full_mark("Revise IHOP")`：

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录）
_concurrent_operation_is_full_mark = policy()->concurrent_operation_is_full_mark("Revise IHOP");
jtm.report_pause_type(collector_state()->young_gc_pause_type(_concurrent_operation_is_full_mark));
policy()->record_young_collection_end(_concurrent_operation_is_full_mark, evacuation_alloc_failed());
```

之所以要等 Evacuation 之后再判断，是因为 Evacuation 本身会释放 Region、改变老年代占用；如果 Evacuation 后 IHOP 已经不需要标记，再启动并发周期只会白做一轮。Undo GC 结束时，`record_young_collection_end()` 仍然会清 `_in_concurrent_start_gc`，但不会置 `_mark_in_progress` 和 `_mark_or_rebuild_in_progress`——这就是“Concurrent Start 暂停发生了，但并发标记没开始”的状态。

## Transitions

### Young Pause End

所有年轻代暂停（Normal、Concurrent Start、Prepare Mixed、Mixed）结束时都走 `G1Policy::record_young_collection_end()`。它是状态位最集中的改写点：

```cpp
// src/hotspot/share/gc/g1/g1Policy.cpp（JDK 25 摘录，节选）
G1GCPauseType this_pause = collector_state()->young_gc_pause_type(concurrent_operation_is_full_mark);

if (G1GCPauseTypeHelper::is_concurrent_start_pause(this_pause)) {
  record_concurrent_mark_init_end();   // 清 _in_concurrent_start_gc
} else {
  maybe_start_marking();               // 以 "end of GC" 重新评估 IHOP，可能置 _initiate_conc_mark_if_possible
}

if (G1GCPauseTypeHelper::is_last_young_pause(this_pause)) {
  collector_state()->set_in_young_only_phase(false);
  collector_state()->set_in_young_gc_before_mixed(false);
} else if (G1GCPauseTypeHelper::is_mixed_pause(this_pause)) {
  if (!next_gc_should_be_mixed()) {
    collector_state()->set_in_young_only_phase(true);
    maybe_start_marking();
  }
} else {
  assert(is_young_only_pause, "must be");
}

if (G1GCPauseTypeHelper::is_concurrent_start_pause(this_pause)) {
  collector_state()->set_mark_in_progress(concurrent_operation_is_full_mark);
  collector_state()->set_mark_or_rebuild_in_progress(concurrent_operation_is_full_mark);
}
```

按暂停类型展开：

| 本轮暂停 | 结束时状态变化 | 下一轮会怎样 |
| :-- | :-- | :-- |
| `YoungGC`（Normal） | 不走 `record_concurrent_mark_init_end()`；进入 `else` 分支调 `maybe_start_marking()`，可能置 `_initiate_conc_mark_if_possible` | 仍是 Young-only；若 IHOP 达标，下一轮变成 Concurrent Start |
| `ConcurrentStartMarkGC` | `record_concurrent_mark_init_end()` 清 `_in_concurrent_start_gc`；置 `_mark_in_progress = true`、`_mark_or_rebuild_in_progress = true`；`start_concurrent_cycle(true)` 唤醒标记线程 | 进入并发标记；这期间的 Young GC 仍是 `Normal`（因为相位位还是 young-only） |
| `ConcurrentStartUndoGC` | 清 `_in_concurrent_start_gc`；不置 `_mark_in_progress` / `_mark_or_rebuild_in_progress`；`start_concurrent_cycle(false)` 让标记线程执行 undo | 回到 Young-only，继续按 IHOP 等下一次触发 |
| `LastYoungGC`（Prepare Mixed） | 清 `_in_young_only_phase = false`；清 `_in_young_gc_before_mixed = false` | 下一轮 `in_mixed_phase()` 为真，进入第一轮 Mixed GC |
| `MixedGC` | 若 `next_gc_should_be_mixed()` 为真，保持 Mixed；否则置 `_in_young_only_phase = true` 并 `maybe_start_marking()` | 有候选继续 Mixed；候选耗尽则回 Young-only，可能准备下一轮并发启动 |
| `FullGC` | 见下方 Full GC 复位 | 回到 Young-only |

注意 `maybe_start_marking()` 不只在 `Mixed` 结束后调用：任何非 Concurrent-Start 的年轻代暂停结束都会调一次。`need_to_start_conc_mark()` 会在 `about_to_start_mixed_phase()` 为真时返回 false，所以混合阶段窗口里它不会错误地置位。

### Concurrent Cycle Middle

并发周期中间的三个暂停由 `G1ConcurrentMarkThread` 通过 VMThread 发起，分别调用 `remark()` 与 `cleanup()`，状态切换在 `G1Policy` 的 `record_*` 钩子里完成：

- **`record_concurrent_mark_remark_end()`**：`set_mark_in_progress(false)`。Remark 结束后，标记位图不再变化，RSet 重建可以继续。
- **`record_concurrent_mark_cleanup_end(has_rebuilt_remembered_sets)`**：
  - 若 `has_rebuilt_remembered_sets` 为真，先按 GC 效率排序候选，再计算 `mixed_gc_pending = next_gc_should_be_mixed()`；
  - `set_in_young_gc_before_mixed(mixed_gc_pending)`；
  - `set_mark_or_rebuild_in_progress(false)`；
  - `set_clearing_bitmap(true)`；
  - 若没有候选，还会 `abort_time_to_mixed_tracking()` 并记录 `request young-only gcs`。
- **`G1ConcurrentMark::concurrent_cycle_end()`**：在并发标记线程收尾阶段清 `_clearing_bitmap`。在此之前，年轻代暂停合并 RSet、为 Evacuation Failure 做准备时，`G1ClearBitmapClosure::should_clear_region()` 会检查这个位（或 `concurrent_mark_is_terminating()`）且要求 `hr->is_old()`：满足就把 CSet 中 Old Region 的标记位图清掉并重置 TAMS，避免旧标记被误当成 Evacuation Failure 的存活记录。

因此 Cleanup 之后有两条分支：

```text
Cleanup ──(有 Old 候选)──► _in_young_gc_before_mixed=true ──► 下一次 Young GC 是 Prepare Mixed ──► Mixed 阶段
   │
   └──(无 Old 候选)────► _in_young_gc_before_mixed=false ──► 保持 Young-only ──► 继续按 IHOP 触发
```

### Full GC Reset

Full GC 不是 `Young-only / Mixed` 中的第三态，而是旁路。开始时 `record_full_collection_start()` 把 `_in_young_only_phase` 置 false、`_in_full_gc` 置 true，并丢弃候选集合；结束时 `record_full_collection_end()` 一次性把所有周期位归零并回到 Young-only：

```cpp
// src/hotspot/share/gc/g1/g1Policy.cpp（JDK 25 摘录，节选）
collector_state()->set_in_full_gc(false);
collector_state()->set_in_young_only_phase(true);
collector_state()->set_in_young_gc_before_mixed(false);
collector_state()->set_initiate_conc_mark_if_possible(need_to_start_conc_mark("end of Full GC"));
collector_state()->set_in_concurrent_start_gc(false);
collector_state()->set_mark_in_progress(false);
collector_state()->set_mark_or_rebuild_in_progress(false);
collector_state()->set_clearing_bitmap(false);
```

这里有两个细节：

1. Full GC 结束后不是无条件保持 Young-only，而是立刻用 `need_to_start_conc_mark("end of Full GC")` 重新算一次 IHOP；如果老年代占用仍然高于阈值，`_initiate_conc_mark_if_possible` 会置位，下一次 Young GC 可能直接成为 Concurrent Start。
2. Full GC 期间会放弃所有 Old 候选与并发周期状态；如果 Full GC 是由 Evacuation Failure 触发的，它在 [Full GC](/docs/CS/Java/JDK/JVM/GC/G1/FullGC.md) 里会先走非 maximal 模式，堆仍然紧张时才在分配失败路径升级为 maximal Full GC。

## Starting a Concurrent Cycle

### IHOP Requests a Start

正常运行的 G1 不需要外部显式请求并发周期，而是由 IHOP 在每次暂停结束时提出请求：

```cpp
// src/hotspot/share/gc/g1/g1Policy.cpp（JDK 25 摘录）
bool G1Policy::need_to_start_conc_mark(const char* source, size_t alloc_word_size) {
  if (about_to_start_mixed_phase()) {
    return false;
  }

  size_t marking_initiating_used_threshold = _ihop_control->get_conc_mark_start_threshold();

  size_t cur_used_bytes = _g1h->non_young_capacity_bytes();
  size_t alloc_byte_size = alloc_word_size * HeapWordSize;
  size_t marking_request_bytes = cur_used_bytes + alloc_byte_size;

  bool result = false;
  if (marking_request_bytes > marking_initiating_used_threshold) {
    result = collector_state()->in_young_only_phase();
    log_debug(gc, ergo, ihop)("%s occupancy: %zuB allocation request: %zuB threshold: %zuB (%1.2f) source: %s", ...);
  }
  return result;
}
```

注意 `about_to_start_mixed_phase()` 等价于 `cm_thread()->in_progress() || in_young_gc_before_mixed()`，所以只要并发周期还没收尾、或 Cleanup 已经标记下一轮准备进 Mixed，IHOP 就不会再提出新请求；第二个条件 `in_young_only_phase()` 则防止在 Mixed 阶段重复申请。

`maybe_start_marking()` 把 `need_to_start_conc_mark("end of GC")` 的结果写进 `_initiate_conc_mark_if_possible`。注意它只“记一个待办”，并不直接启动并发线程；真正决定是否启动的是下一次暂停开始时的 `decide_on_concurrent_start_pause()`：

```cpp
// src/hotspot/share/gc/g1/g1Policy.cpp（JDK 25 摘录，节选）
void G1Policy::decide_on_concurrent_start_pause() {
  if (_g1h->concurrent_mark_is_terminating()) {
    return;
  }
  if (collector_state()->initiate_conc_mark_if_possible()) {
    GCCause::Cause cause = _g1h->gc_cause();
    if ((cause != GCCause::_wb_breakpoint) && ConcurrentGCBreakpoints::is_controlled()) {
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
      log_debug(gc, ergo)("Do not initiate concurrent cycle (concurrent cycle already in progress)");
    }
  }
}
```

三条路径的差别：

- **普通 IHOP 请求**：只有 `!about_to_start_mixed_phase() && in_young_only_phase()` 才启动；如果在并发周期收尾或已经准备进入 Mixed，请求会被推迟，`_initiate_conc_mark_if_possible` 保持置位，等下一次合适的暂停。
- **显式并发 Full GC（`System.gc()` + `ExplicitGCInvokesConcurrent`）**、**CodeCache GC**、**WhiteBox breakpoint**：即使当前处于 Mixed 阶段，也强行把 `_in_young_only_phase` 拉回 true、清掉 `_in_young_gc_before_mixed`，丢弃已有 Old 候选并中止 time-to-mixed 跟踪，然后启动一个 Concurrent Start。日志里表现为一次 Mixed 阶段中的 `Concurrent Start` 打断。
- **WhiteBox 控制**：`ConcurrentGCBreakpoints::is_controlled()` 为真且不是 breakpoint 本身时，不启动周期；这个检查放在 `force_concurrent_start_if_outside_cycle()` 之后，因此请求仍然会被记住。

`initiate_conc_mark()` 只做两件事：

```cpp
collector_state()->set_in_concurrent_start_gc(true);
collector_state()->set_initiate_conc_mark_if_possible(false);
```

随后本轮暂停在 `young_gc_pause_type()` 里被命名为 Concurrent Start。注意 `start_concurrent_cycle()` 不是 `record_young_collection_end()` 调用的：`G1CollectedHeap::do_collection_pause_at_safepoint()` 在 `decide_on_concurrent_start_pause()` 之后、执行收集之前就先记下 `should_start_concurrent_mark_operation = collector_state()->in_concurrent_start_gc()`；等 `G1YoungCollector::collect()` 返回后，只要这个快照为真，就带着收集阶段重算出的 `collector.concurrent_operation_is_full_mark()` 调用 `start_concurrent_cycle()`（调用前还有一次 `verify_bitmap_clear(true)` 开发期检查）。`start_concurrent_cycle()` 在 `CGC_lock` 保护下唤醒标记线程：

- full mark：`_cm->post_concurrent_mark_start()` + `_cm_thread->start_full_mark()`；
- undo：`_cm->post_concurrent_undo_start()` + `_cm_thread->start_undo_mark()`。

### Explicit Requests via VM Operation

`VM_G1TryInitiateConcMark` 是显式触发并发周期的统一入口，构造时带 `gc_count_before` 与 `GCCause`：

```cpp
// src/hotspot/share/gc/g1/g1VMOperations.cpp（JDK 25 摘录，节选）
bool VM_G1TryInitiateConcMark::doit_prologue() {
  bool result = VM_GC_Operation::doit_prologue();
  if (!result) _transient_failure = true;
  return result;
}

void VM_G1TryInitiateConcMark::doit() {
  GCCauseSetter x(g1h, _gc_cause);
  _terminating = g1h->concurrent_mark_is_terminating();
  _mark_in_progress = g1h->collector_state()->mark_in_progress();
  _cycle_already_in_progress = g1h->concurrent_mark()->cm_thread()->in_progress();

  if (_terminating && GCCause::is_user_requested_gc(_gc_cause)) {
    // VM 正在退出，显式请求直接忽略
  } else if (!g1h->policy()->force_concurrent_start_if_outside_cycle(_gc_cause)) {
    // 已有并发周期在进行，已经设置好 flags，直接返回
  } else if ((_gc_cause != GCCause::_wb_breakpoint) &&
             ConcurrentGCBreakpoints::is_controlled()) {
    _whitebox_attached = true;
  } else {
    g1h->do_collection_pause_at_safepoint();
    _gc_succeeded = true;
  }
}
```

`force_concurrent_start_if_outside_cycle()` 只在 `cm_thread()->in_progress()` 为 false 时置 `_initiate_conc_mark_if_possible = true` 并返回 true；如果周期已在运行，它返回 false，`VM_G1TryInitiateConcMark` 不会重复触发暂停。调用方 `try_collect_concurrently()` 随后读取这些结果：自动触发（Humongous 分配、周期 GC）只要 `gc_succeeded()`、`cycle_already_in_progress()`、`whitebox_attached()` 任一为真，或 `old_marking_cycles_started` 相比调用前发生变化，就认为请求已完成；CodeCache 与用户显式请求还会在需要时调用 `wait_full_mark_finished()` 等待本轮完整标记结束，再用 `should_retry_vm_op()` 处理“周期已在跑”或 WhiteBox 接管导致的普通失败。若走到底仍然没有进展，代码用 `assert(op.transient_failure())` 确认这只是一次 prologue 被别的 GC 抢先的瞬时失败，然后进入下一轮重试。`_transient_failure` 本身是这个断言的依据，不是分支条件。

## VM Operations

所有改变堆级状态的操作最终都在 VMThread 上、Safepoint 中执行。G1 的四类 VM Operation 分工如下：

| VM Operation | 发起者 | 主要动作 | 一致性检查 |
| :-- | :-- | :-- | :-- |
| `VM_G1TryInitiateConcMark` | 显式并发 GC、Humongous 分配前置请求、周期 GC（当 `G1PeriodicGCInvokesConcurrent`）、CodeCache / WhiteBox | 置 `_initiate_conc_mark_if_possible`，执行一次 `do_collection_pause_at_safepoint()` 让本轮成为 Concurrent Start | 继承 `VM_GC_Operation`，prologue 对比 `gc_count_before`；已有周期时不重复启动 |
| `VM_G1CollectForAllocation` | 分配失败（`do_collection_pause(word_size, gc_count_before, ...)`） | 先执行一次年轻代/混合暂停；若 `_word_size > 0`，调 `satisfy_failed_allocation()`；无具体 word_size 且 `should_upgrade_to_full_gc()` 为真，则 `upgrade_to_full_collection()` | prologue 检查 `gc_count_before`，避免在别的 GC 之后重复做分配失败收集 |
| `VM_G1CollectFull` | 显式 Full GC、周期 GC（不并发时）、兜底 Full GC | `do_full_collection(false, false, 0)` | `skip_operation()` 对周期 GC 额外检查 `total_collections() != _gc_count_before` |
| `VM_G1PauseRemark` / `VM_G1PauseCleanup` | `G1ConcurrentMarkThread` 在并发阶段之间 | prologue 锁 `Heap_lock`；基类 `VM_G1PauseConcurrent::doit()` 创建 `GCTraceTime` 系的 Logger / Timer / Driver、`G1ConcGCMonitoringScope`、`SvcGCMarker` 与 `IsSTWGCActiveMark`，再调子类的 `work()`，分别执行 `concurrent_mark()->remark()` / `cleanup()`；epilogue 在 `Universe::has_reference_pending_list()` 为真时 `notify_all()` 后解锁 | 由并发标记线程在周期内串行调用，不需要 `gc_count_before` |

```cpp
// src/hotspot/share/gc/g1/g1VMOperations.cpp（JDK 25 摘录）
void VM_G1CollectForAllocation::doit() {
  GCCauseSetter x(g1h, _gc_cause);
  g1h->do_collection_pause_at_safepoint();

  if (_word_size > 0) {
    _result = g1h->satisfy_failed_allocation(_word_size);
  } else if (g1h->should_upgrade_to_full_gc()) {
    g1h->upgrade_to_full_collection();
  }
}
```

几个容易混淆的点：

- **`VM_G1CollectForAllocation` 不是只做 Young GC**。`do_collection_pause_at_safepoint()` 会根据当前状态执行 Normal / Concurrent Start / Prepare Mixed / Mixed 中的一种；如果分配失败仍无法满足，才会进入 `satisfy_failed_allocation()` 或升级 Full GC。
- **Remark / Cleanup 也走 VMThread**。它们是 STW 暂停，但不是“GC 线程直接停世界”；`G1ConcurrentMarkThread` 通过 `VMThread::execute(&op)` 把工作交给 VMThread，`VM_G1PauseConcurrent::doit_prologue()` 先拿 `Heap_lock`，这与普通 GC 在 safepoint 下的堆锁约定一致。
- **并发周期的启动不在 `VM_G1TryInitiateConcMark::doit()` 里直接唤醒标记线程**。它只让本轮暂停成为 Concurrent Start；真正 `start_concurrent_cycle()` 发生在暂停收尾的 `G1CollectedHeap::do_collection_pause_at_safepoint()` 中，且需要 `CGC_lock`。
- **周期 GC 的 Full 分支可能直接取消**。`VM_G1CollectFull::skip_operation()` 在 `gc_cause == _g1_periodic_collection` 且期间已有 GC 时返回 true，避免在活跃应用突然恢复后补做一次无意义的 Full GC。

## Reading the State

### Logs

排查状态机问题时，以下日志最直接：

| 日志 | 级别 | 能确认什么 |
| :-- | :-- | :-- |
| `gc` | info | 暂停名（`Pause Young (Concurrent Start)` 等）与前后 Region 数 |
| `gc+ergo` | debug | `Initiate concurrent cycle (...)`、`Do not initiate concurrent cycle (...)`、`do not continue mixed GCs` |
| `gc+ergo+ihop` | debug | 每次 IHOP 判断的 `occupancy / allocation request / threshold / source` |
| `gc+phases` | debug / trace | 本次暂停内是否真的执行了并发相关阶段，以及 Remark / Cleanup 的子阶段 |
| `gc+task` | trace | `G1ConcurrentMarkThread` 的并发阶段与 VM Operation 调度顺序 |
| `gc+liveness` | trace | Cleanup 前后的 Region 存活信息，判断 `next_gc_should_be_mixed()` 为何为真 / 假 |

典型日志组合：

```bash
-Xlog:gc,gc+ergo=debug,gc+ergo+ihop=debug,gc+phases=debug
```

一次正常的 `Young-only → Concurrent Start` 至少应同时出现以下关键行（日志行序随具体打印点略有差异，不要只按相邻行判断）：

```text
[gc,ergo,ihop] Request concurrent cycle initiation (occupancy higher than threshold) ... source: end of GC
[gc     ] Pause Young (Concurrent Start) (G1 Humongous Allocation) ...
[gc,ergo] Initiate concurrent cycle (concurrent cycle initiation requested)
```

一次被推迟的请求会看到 `Request concurrent cycle initiation`，但下一轮暂停仍是 `Pause Young (Normal)`，随后出现：

```text
[gc,ergo] Do not initiate concurrent cycle (concurrent cycle already in progress)
```

### Common Misreadings

1. **看到 `Concurrent Start` 就以为并发标记一定在跑**：如果是 Undo GC，日志同样是 `Concurrent Start`，但没有后续 `Remark / Cleanup`；用 `gc+phases` 或 `gc+task` 确认 `G1ConcurrentMarkThread` 是否真的进入 `Concurrent Mark`。
2. **把 `Prepare Mixed` 当成 Mixed**：`Prepare Mixed` 的 CSet 只有 Eden / Survivor；它的意义是把 `_in_young_only_phase` 置 false，让下一轮 `young_gc_pause_type()` 返回 `MixedGC`。如果 `Prepare Mixed` 之后又回到 `Normal`，只可能是中间发生了 Full GC 的 `record_full_collection_end()` 复位，或显式并发 Full GC 路径把它重新拉回 Young-only。
3. **认为 `Cleanup` 后必然进入 Mixed**：`mixed_gc_pending` 取决于 `has_rebuilt_remembered_sets` 与 `next_gc_should_be_mixed()`。并发周期被中止、或者候选 Old Region 的回收效率都被剪枝掉时，Cleanup 会把 `_in_young_gc_before_mixed` 清掉，直接回到 Young-only。
4. **把 `gc+ergo` 的 `Do not initiate` 当成错误**：它通常表示已有并发周期或即将进入 Mixed，是防重叠的正常分支；只有在 Young-only、无并发周期且 IHOP 持续超阈值却一直打印 `Do not initiate` 时，才需要检查是否是 WhiteBox 控制或线程终止状态。
5. **用 `!in_young_only_phase()` 判断 Mixed**：Full GC 期间该表达式也为真；应使用 `in_mixed_phase()` 或直接判断暂停类型。

## Observability and Tuning

与状态机直接相关的配置不多，但都影响“何时进入哪个阶段”：

| 参数 | JDK 25 默认 | 作用 |
| :-- | :-- | :-- |
| `G1HeapWastePercent` | 5 | 允许留下不回收的堆空间比例（占整堆容量）；`G1CollectionSetChooser` 据此从低效尾部剪枝候选，但会保留最小 Old CSet 长度保证前进 |
| `G1MixedGCLiveThresholdPercent` | 85（EXPERIMENTAL） | Old Region 存活率超过该值不进入 Mixed 候选 |
| `G1MixedGCCountTarget` | 8 | 期望在多少轮 Mixed 里处理完候选，影响 `Prepare Mixed` 后混合轮的节奏 |
| `G1PeriodicGCInvokesConcurrent` | true | 周期 GC 是否走并发周期（`VM_G1TryInitiateConcMark`）；为 false 时走同步 `VM_G1CollectFull` |
| `ExplicitGCInvokesConcurrent` | false | `System.gc()` 是否走并发周期；打开后可在日志中看到 Mixed 阶段被 Concurrent Start 打断 |

调优建议：

1. **不要为了“让 Mixed 出现”去硬调 `G1HeapWastePercent`**：Mixed 是否出现首先取决于 Cleanup 是否收集到可回收的 Old 候选；候选不足往往说明老年代真的没有多少可回收空间，或者并发标记启动过早。
2. **`ExplicitGCInvokesConcurrent` 要谨慎**：它能让 `System.gc()` 不阻塞应用线程，但在 Mixed 阶段打断会丢弃候选集合、重置 time-to-mixed 跟踪；如果应用频繁调用 `System.gc()`，可能不断把 Mixed 推回 Young-only，表现为 Old 回收不足。
3. **用日志验证“状态 → 行为”一致**：打开 `gc+ergo=debug` 与 `gc+ergo+ihop=debug`，观察每次 `Request concurrent cycle initiation` 后下一轮暂停是否真的变成 `Concurrent Start`；如果没有，日志里一定有 `Do not initiate concurrent cycle (...)` 给出原因。
4. **Full GC 后观察是否立刻再启动周期**：Full GC 结束会按 `need_to_start_conc_mark("end of Full GC")` 重算，如果老年代占用仍高，下一次 Young GC 很快就会是 Concurrent Start；若 Full GC 后连续多次 Full GC，问题在堆容量或对象存活率，不在状态机，需要回到 [Full GC](/docs/CS/Java/JDK/JVM/GC/G1/FullGC.md) 排查。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 Concurrent Marking](/docs/CS/Java/JDK/JVM/GC/G1/ConcurrentMarking.md)
- [G1 Mixed GC](/docs/CS/Java/JDK/JVM/GC/G1/MixedGC.md)
- [G1 Full GC](/docs/CS/Java/JDK/JVM/GC/G1/FullGC.md)
- [G1 Diagnostics](/docs/CS/Java/JDK/JVM/GC/G1/Diagnostics.md)
- [G1 Predictions](/docs/CS/Java/JDK/JVM/GC/G1/Predictions.md)

## References

1. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
2. [OpenJDK gc/shared 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/shared)
3. [Oracle HotSpot Virtual Machine Garbage Collection Tuning Guide - G1](https://docs.oracle.com/en/java/javase/11/gctuning/garbage-first-garbage-collector.html)
4. [JEP 307: Parallel Full GC for G1](https://openjdk.org/jeps/307)
