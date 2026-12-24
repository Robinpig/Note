## Introduction

G1 正常情况下靠 Young GC / Mixed GC 增量回收，但在以下场景会退化到 **Full GC（整堆 Mark-Compact）**：

- 分配失败且扩容失败：对象分配在年轻代、Humongous 或老年代都无法满足，`satisfy_failed_allocation()` 先尝试普通 Full GC，失败后再尝试**清除全部软引用 + maximal compaction** 的 Full GC；
- Evacuation 失败/to-space exhausted：Young/Mixed 暂停无法完成复制，且失败 Region 无法保留；
- 显式 `System.gc()`（未设置 `DisableExplicitGC`）且不满足并发清理条件时；
- 元空间等非堆分配失败触发 VM 级 Full GC 请求。

Full GC 与 Young/Mixed 是两个不同的引擎：**没有 CSet、没有 Evacuation、没有 RSet 扫描**，而是对全堆做并行标记，再按 Region 的存活率选择性压缩。

<div style="text-align: center;">

![G1 Full GC 阶段](./img/g1-fullgc-phases-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 Full GC 阶段：Prepare → Phase 1 并行标记与引用处理 → Phase 2 确定压缩队列 / 转发对象 / 必要时追加 serial 与 humongous 压缩 → Phase 3 调整指针 → Phase 4 并行压缩 → Phase 5 重置元数据 → Complete 恢复 mark word 与元数据。</p>

## Entry and Two-Stage Allocation Failure

分配失败的兜底路径（JDK 25 `G1CollectedHeap::satisfy_failed_allocation()`）：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 25 摘录，节选）
HeapWord* result =
  satisfy_failed_allocation_helper(word_size, true /* do_gc */,
                                   false /* maximal_compaction */, false);
if (result != nullptr) return result;

result = satisfy_failed_allocation_helper(word_size, true /* do_gc */,
                                          true /* maximal_compaction */, true);
if (result != nullptr) return result;

// 最后再尝试一次不触发 GC 的分配
result = satisfy_failed_allocation_helper(word_size, false, false, true);
```

`G1CollectedHeap::do_full_collection(clear_all_soft_refs, do_maximal_compaction, allocation_word_size)` 会：

- 在日志中打印 `Pause Full` 的 `GCTraceTime(Info, gc) tm("Pause Full", nullptr, gc_cause(), true)`；
- 构造 `G1FullCollector` 并执行 `collect()`；
- 执行 `complete_collection(allocation_word_size)`，最后尝试满足那次失败分配。

两种模式的差别：

| 维度 | 普通 Full GC | maximal compaction Full GC |
| :--- | :--- | :--- |
| `clear_all_soft_refs` | 由调用方决定（分配失败路径为非 maximal 时 false） | true，回收所有软引用 |
| `do_maximal_compaction` | false | true |
| Region 压缩阈值 | `(1 - MarkSweepDeadRatio/100) × GrainWords`，默认 95% 容量 | `GrainWords`，即所有可移动 Region 进入压缩队列 |
| 是否追加 serial compaction | 仅当并行压缩后没有空闲目标 Region 时 | 始终执行 |
| Humongous 压缩 | 不移动 | 可对未 pinned 的 Humongous 起始 Region 追加 `phase2d_prepare_humongous_compaction()` |

## Prepare Collection

Full GC 本身是 STW，但完整流程还包含进入暂停前/后的元数据准备与恢复。

`G1FullCollector::prepare_collection()`：

1. `policy()->record_full_collection_start()` 记录 Full GC 开始统计；
2. `abort_concurrent_cycle()`：中止正在进行的并发标记周期；如果之前有并发周期在跑，清空 mark bitmap；
3. `gc_prologue(true)` 与 `retire_tlabs()`：进入 Full GC 前奏，让 mutator 线程放弃当前 TLAB；
4. `flush_region_pin_cache()`：把线程本地 pin 计数刷回 Region；
5. `prepare_heap_for_full_collection()`：关闭并发分配等 Mutator 入口；
6. 遍历 Region（`PrepareRegionsClosure`）重置 Region 类型/状态、收集 pinned 标记；
7. `reference_processor()->start_discovery(should_clear_soft_refs())`：启动引用发现；
8. `clear_and_activate_derived_pointers()`：清空并激活 derived pointer 收集（压缩后需要修正）。

## Phase 1: Parallel Mark Live Objects

`phase1_mark_live_objects()`：

- 调用 `start_codecache_marking_cycle_if_inactive(false)` 激活 code cache 标记周期；
- 使用 **并行** `G1FullGCMarkTask` 从 GC Roots、RSet/卡表、对象图遍历，把所有存活对象标记在 `G1FullCollector` 的 mark bitmap 中；
- 标记结束后处理 Reference：`process_discovered_references()` 处理软/弱/虚/终引用与 `WeakProcessor::weak_oops_do`；引用处理是并行的（`ParallelRefProcEnabled` 在 G1 且并行线程 >1 时默认开启）；
- `verify_after_marking()`（校验/断言级别）；
- `deactivate_derived_pointers()`：之后阶段不再产生新的 derived pointer。

Full GC 不使用 SATB 写前屏障，因为整个标记在 STW 暂停内完成，堆不会变化；也不需要 TAMS——标记过程中不会限制分配，因为分配入口已暂停。

## Phase 2: Prepare Compaction

`phase2_prepare_compaction()` 分步执行：

### Phase 2a: Determine Work Lists

`G1FullGCPrepareTask` 遍历全部 Region，通过 `G1DetermineCompactionQueueClosure::should_compact(hr)` 决定是否把 Region 放入压缩队列：

```cpp
// src/hotspot/share/gc/g1/g1FullGCPrepareTask.inline.hpp（JDK 25 摘录）
inline bool G1DetermineCompactionQueueClosure::should_compact(G1HeapRegion* hr) const {
  // There is no need to iterate and forward objects in non-movable regions ie.
  // prepare them for compaction.
  if (hr->is_humongous() || hr->has_pinned_objects()) {
    return false;
  }
  size_t live_words = _collector->live_words(hr->hrm_index());
  size_t live_words_threshold = _collector->scope()->region_compaction_threshold();
  // High live ratio region will not be compacted.
  return live_words <= live_words_threshold;
}
```

因此：

- **Humongous Region 和 pinned Region 不参与普通压缩**：前者不动，后者保留原址；存活 Humongous 会被记录 `has_humongous`，空 Humongous 直接释放相邻 Region；
- **存活率高的 Region 不压缩**（普通模式阈值 = 95% 容量）：避免搬移大量存活对象却只能腾出很少空间；
- 符合压缩条件的 Region 分配给多个 worker 的 `G1FullGCCompactionPoint`，作为并行压缩的目标队列。

### Phase 2b: Forward Oops

如果有压缩目标，`phase2b_forward_oops()` 并行执行 `G1FullGCForwardingTask`：

- 按压缩队列顺序，在目标 Region 内为每个存活对象分配新地址（类似复制分配）；
- 把旧对象 mark word 改写成 forwarding pointer（指向新地址）；
- 同时检查压缩后是否还有空闲的目标 Region，返回 `has_free_compaction_targets`。

### Phase 2c / 2d: Serial and Humongous Compaction

- `phase2c_prepare_serial_compaction()`：当 `do_maximal_compaction` 为 true，或并行转发后已经没有空闲目标 Region（`!has_free_compaction_targets`）时，选定队列尾部的部分 Region 由**串行 compaction point** 再压缩，确保 Full GC 结束后至少留下可用空间（避免刚结束又立刻分配失败）；
- `phase2d_prepare_humongous_compaction()`：仅在 **maximal compaction + 堆中存在存活 Humongous + serial compaction point 有 Region** 时执行。它把 serial compaction 目标之后的空闲 Region 作为 `humongous_compaction_point`，对未 pinned 的 Humongous 起始 Region 调用 `forward_humongous()` 安排搬移，使最终手段下也能整理 Humongous 占用的连续 Region；pinned Humongous 仍不移动。

## Phase 3: Adjust Pointers

`phase3_adjust_pointers()` 使用 `G1FullGCAdjustTask` 并行遍历所有存活对象：

- 对象内引用（oop 字段、数组元素、Klass 元数据指针）通过 forwarding pointer 转换为新地址；
- 更新外部根（线程栈、JNI handle、CodeCache、ClassLoaderData 等）；
- 修正 derived pointers（`derived_pointer_table`）；
- 使所有指针都指向 Phase 2/4 规划的新位置。

## Phase 4: Compact Heap

`phase4_do_compaction()`：

1. `G1FullGCCompactTask` 并行把存活对象从旧 Region 复制到 Phase 2 规划的新地址，并填充/清理旧空间；
2. `serial_compaction_point` 按规划串行完成尾部压缩；
3. 如果存在 Humongous 搬移，对应 `humongous_compaction_point` 完成 Humongous 起始 Region 及其连续 Region 的处理；
4. 更新 Region 状态与 top/end，使压缩后的 Region 成为普通 Old / Survivor / Eden Region。

## Phase 5 and Complete Collection

`phase5_reset_metadata()`：`G1FullGCResetMetadataTask` 遍历 Region，把压缩后的 Region 重设为普通可分配状态、恢复 humongous/archived 等标记、清理 pin 计数等元数据。

`complete_collection()` 在 `collect()` 之后调用：

1. `restore_marks()`：恢复存活的 mark word（Full GC 标记期间 mark word 被临时替换为标记/转发信息，需要还原成真实对象头）；
2. `update_derived_pointers()`：完成 derived pointer 表更新；
3. `ClassLoaderDataGraph::clear_claimed_marks()`；
4. `concurrent_mark()->clear_bitmap(workers)`：清空 mark bitmap；
5. `prepare_for_mutator_after_full_collection()`、`resize_all_tlabs()`；
6. 清理年轻代 CSet 状态、记录 Full GC 统计、`gc_epilogue(true)`；
7. 如果 `allocation_word_size > 0`，尝试满足引发 Full GC 的那次分配。

## Logging and Diagnostics

```bash
# 查看 Full GC 的触发原因与整体耗时
-Xlog:gc*=info

# 查看 Phase 1 ~ Phase 5 每个阶段的耗时、Region 判定与压缩信息
-Xlog:gc+phases=debug

# 查看压缩队列、引用处理与 marking 细节
-Xlog:gc+marking=debug,gc+ref=debug

# 观察分配失败、扩容尝试与 GC Overhead Limit
-Xlog:gc+ergo+heap=debug,gc+ergo=debug

# Full GC 频发时先看堆直方图和 Region 分布
jcmd <pid> GC.class_histogram
jcmd <pid> GC.heap_info
```

常见 Full GC 原因与排查：

| 触发原因日志 | 本质 | 排查方向 |
| :--- | :--- | :--- |
| `GCCause: G1 Compaction Pause`（分配失败） | 年轻代/老年代/Humongous 都无法分配，且扩容失败 | 堆是否太小、是否存在分配尖峰、Humongous 过多；检查 `gc+ergo+heap` 扩容日志 |
| `GCCause: G1 Evacuation Pause` 后紧跟 Full GC / `to-space exhausted` | Evacuation Failure：复制目标不足或 pinned | 检查 CSet 大小、`G1ReservePercent`、老年代占用、pinned Region |
| `GCCause: System.gc()` | 显式调用 | 检查是否应设置 `-XX:+DisableExplicitGC` 或迁移调用方 |
| `GCCause: Metadata GC Threshold` | Metaspace 分配失败 | 检查 Metaspace 大小、类加载泄漏 |
| 连续两次 Full GC 日志（普通 → maximal） | 第一次 Full GC 后仍无法分配，进入 maximal compaction + 清软引用 | 说明堆确实接近耗尽或存在大对象/碎片；看 `Attempting maximal full compaction clearing soft references` |

## Tuning Notes

- **Full GC 频发不是暂停时间问题**：先增大堆或降低分配速率，`MaxGCPauseMillis` 调小反而会让 Mixed/Young 更保守，可能推高 Full GC 概率；
- **`MarkSweepDeadRatio`（默认 5）**：决定普通 Full GC 跳过多少高存活率 Region 的压缩；一般不建议修改，调大可以少搬对象但会留下更多碎片；
- **Humongous 对象**：普通 Full GC 不移动 Humongous，只有 maximal compaction 的 `phase2d` 才会整理；大对象频繁创建/丢弃会造成 Region 碎片和 Full GC，优先从应用侧复用缓冲区；
- **Full GC 后老年代仍然很高**：可能是 Live 对象多（内存泄漏或缓存无上限），而不是 GC 参数问题；用 `GC.class_histogram`/`jmap` 确认。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)
- [G1 Mixed GC](/docs/CS/Java/JDK/JVM/GC/G1/MixedGC.md)
- [G1 Concurrent Marking](/docs/CS/Java/JDK/JVM/GC/G1/ConcurrentMarking.md)
- [G1 Code Root 与类卸载](/docs/CS/Java/JDK/JVM/GC/G1/ClassUnloading.md)
- [G1 String Deduplication](/docs/CS/Java/JDK/JVM/GC/G1/StringDedup.md)
- [G1 堆布局与 Region](/docs/CS/Java/JDK/JVM/GC/G1.md?id=heap-layout-and-region-roles)

## References

1. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
2. [Oracle HotSpot Virtual Machine Garbage Collection Tuning Guide - Garbage-First Collector](https://docs.oracle.com/en/java/javase/11/gctuning/garbage-first-garbage-collector.html)
3. [G1: One Garbage Collector To Rule Them All](https://www.infoq.com/articles/G1-One-Garbage-Collector-To-Rule-Them-All/)