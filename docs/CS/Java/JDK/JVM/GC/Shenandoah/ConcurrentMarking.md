## Introduction

Shenandoah 的并发标记建立在 **SATB（Snapshot-At-The-Beginning）** 之上：在 Init Mark 暂停时建立快照边界，之后用写屏障把被覆盖的旧引用入队，保证「快照时刻活着的对象在本轮标记结束前不会丢失」。标记过程本身在并发线程中进行，Final Mark 暂停只做排空队列、弱引用处理和敲定 CSet 这些必须同步的收尾工作。

JDK 25 的一个关键变化是**阶段拆分**：`ShenandoahConcurrentGC::collect` 依次执行 Init Mark、Concurrent Mark、Final Mark、Concurrent Evacuate、Concurrent Update Refs、Final Update Refs。引用更新（Update References）是疏散之后独立的并发阶段，不再和标记合在一起。

## Mental Model

把一轮 Shenandoah 并发周期拆成五层来读：

| 层 | 关键对象 / 函数 | 要回答的问题 | 对应章节 |
| :-- | :-- | :-- | :-- |
| 周期层 | `ShenandoahConcurrentGC::collect`、`entry_*`、`vmop_entry_*` | 一轮 GC 分哪些阶段、哪些是 STW、哪些可以跳过？ | GC Cycle Overview / Two Pauses vs Three Pauses |
| 快照层 | SATB barrier、SATB 队列、remembered set | 并发标记怎么保证「快照时刻活着的对象不漏标」？ | SATB Marking |
| 标记层 | `ShenandoahMarkBitMap` / marking context、mark queue、`mark_loop` | 三色抽象怎么落到位图与任务队列上？ | Three-Color Abstraction / Concurrent Marking Details |
| 暂停层 | Init Mark、Final Mark、Init/Final Update Refs | 每次 STW 各做什么、耗时由什么决定？ | Initial Mark / Final Mark / Two Pauses vs Three Pauses |
| 退化层 | `ShenandoahDegenPoint`、`check_cancellation_and_abort`、Degenerated GC | 并发阶段跑不赢分配时怎么收场？ | Concurrent Marking Details |

一条主线：**Init Mark 只划快照边界并推根 → Concurrent Mark 填位图 → Final Mark 排空队列并选 CSet → Concurrent Evacuate 在转发指针里搬对象 → Update Refs 修全堆引用 → Final Update Refs 同步收尾**。任何并发阶段跑不赢分配速率，就在对应的 degen point 转成 STW 的 Degenerated GC，从断点续跑而不是从头再来。

## GC Cycle Overview

`ShenandoahConcurrentGC::collect`（节选）把整轮周期的顺序写得非常清楚：

```cpp
bool ShenandoahConcurrentGC::collect(GCCause::Cause cause) {
  ShenandoahHeap* const heap = ShenandoahHeap::heap();

  ShenandoahBreakpointGCScope breakpoint_gc_scope(cause);

  // Reset for upcoming marking
  entry_reset();

  // Start initial mark under STW
  vmop_entry_init_mark();

  {
    ShenandoahBreakpointMarkScope breakpoint_mark_scope(cause);

    // Reset task queue stats here, rather than in mark_concurrent_roots,
    // because remembered set scan will `push` oops into the queues and
    // resetting after this happens will lose those counts.
    TASKQUEUE_STATS_ONLY(_mark.task_queues()->reset_taskqueue_stats());

    // Concurrent remembered set scanning
    entry_scan_remembered_set();

    // Concurrent mark roots
    entry_mark_roots();
    if (check_cancellation_and_abort(ShenandoahDegenPoint::_degenerated_roots)) {
      return false;
    }

    // Continue concurrent mark
    entry_mark();
    if (check_cancellation_and_abort(ShenandoahDegenPoint::_degenerated_mark)) {
      return false;
    }
  }

  // Complete marking under STW, and start evacuation
  vmop_entry_final_mark();
  ...
```

后续阶段按顺序是：

- `entry_thread_roots()`：疏散开始前的并发线程根处理（若正在疏散）
- `entry_weak_refs()` / `entry_weak_roots()` / `entry_class_unloading()`：弱引用、弱根与类卸载
- `entry_evacuate()`：并发疏散 CSet
- `entry_concurrent_update_refs_prepare(heap)` → `entry_update_refs()` → `entry_update_thread_roots()` → `vmop_entry_final_update_refs()`
- `entry_cleanup_complete()`：回收 CSet 的 Region

这意味着「标记阶段」只负责确定存活对象和 CSet；真正的引用修复在疏散之后才进行。

![Shenandoah 并发周期全景](./img/shenandoah-cm-cycle-overview-sketch.svg)

<p style="text-align: center;">图 1. Shenandoah 并发周期全景：读法先沿上排完成标记与选 CSet，再沿下排看疏散、引用修复与收尾；红框是 STW。</p>

## Three-Color Abstraction

Shenandoah 的标记用 **marking bitmap / marking context** 记录对象是否被标记，而不是直接在对象头里染色（对象头 mark word 要留给锁和转发指针）。抽象上仍是三色：

| 颜色 | 含义 | 在源码中的表现 |
| --- | --- | --- |
| White | 尚未被标记，可能不可达 | 标记位图中对应 bit 为 0 |
| Gray | 已标记但字段尚未扫描完 | 已入队到标记队列，等待 `mark_loop` 消费 |
| Black | 已标记且字段已扫描完 | 标记位已置位，相关引用都已入队 |

`ShenandoahMarkBitMap` 按 Region 维护位图；并发标记线程从队列取对象、把字段标灰入队，直到队列为空且所有线程完成终止探测。

## Initial Mark (STW)

Init Mark 暂停只做跟根集相关的短工作：

1. **扫描根集**：线程栈、JNI 句柄、全局根、类加载器、代码根等，遇到未标记对象就标记并入队
2. **武装 SATB 屏障**：把 SATB 队列置为 active，之后所有写操作前的旧值都会被入队
3. **初步记录 CSet**：根据当前 Region 垃圾比例做第一版收集集估计

Init Mark 不遍历整个对象图，所以暂停时间与堆大小无关；对象图遍历留给 Concurrent Mark。

## SATB Marking

并发标记期间有三条队列来源，最终都汇聚到标记队列：

- **Concurrent Mark Roots**：`entry_mark_roots()` 扫描根对象并把引用推入队列
- **SATB 队列**：写屏障把被覆盖的旧引用入队；线程本地饱和时溢出到 global SATB queue
- **Remembered Set 扫描**：分代模式下 `entry_scan_remembered_set()` 把 old→young 引用推入队列

SATB 写屏障的源码（见 [Barriers](/docs/CS/Java/JDK/JVM/GC/Shenandoah/Barriers.md)）在写之前读旧值；如果当前没有在并发标记，`ShenandoahSATBBarrier` 标志位会让屏障直接跳过。

![三色抽象与 SATB](./img/shenandoah-cm-satb-three-color-sketch.svg)

<p style="text-align: center;">图 2. 三色抽象与 SATB：读法为先看左上三色对应位图/队列的哪一侧，再看右上写前读旧值的 SATB 屏障，最后看下方三条队列来源如何汇流。</p>

### Immediate Garbage Region (IGR)

如果一个 Region 在标记过程中被发现完全不可达（Region 内没有存活对象），它称为 **Immediate Garbage Region**。IGR 不需要等到疏散阶段，Final Mark 之后可以直接回收其空间，这也是 Shenandoah「暂停短、并发回收快」的一个细节。

## Final Mark (STW)

Final Mark 暂停做四件事：

1. **排空 SATB 队列**：把并发标记期间积压的 SATB 队列全部处理完，确保快照内可达对象都被标记
2. **处理弱引用/软引用/虚引用/`FinalReference`**：按标记结果决定是否清除引用、是否保留对象；这部分往往是 Final Mark 的主要耗时
3. **敲定 CSet**：根据最终存活数据计算每个 Region 的垃圾比例，选出收集集
4. **启动并发疏散**：如果 CSet 非空，将堆状态推进到 evacuation 阶段（`entry_evacuate()` 紧接着执行）

Final Mark 完成后，标记阶段的对象图工作结束；但引用字段里仍可能指向 CSet 中的旧对象，所以需要后面的 Update Refs 阶段。

![Init Mark 与 Final Mark](./img/shenandoah-cm-init-final-sketch.svg)

<p style="text-align: center;">图 3. Init Mark 与 Final Mark：读法为左右两列分别对照两次 STW 的工作清单，再看下方两次暂停之间的衔接与耗时预算。</p>

## Concurrent Marking Details

并发标记线程的主循环大致是：

- 从任务队列取对象/字段引用
- 检查标记位图：已标记则跳过，未标记则标记并推入其引用的字段
- 处理 SATB 队列与标记队列的合并；任务窃取应对负载不均
- 每次循环检查取消条件（`check_cancellation_and_abort`）：如果分配速率过快、疏散空间不足，周期会在指定 degen point 取消，退回 STW 的 Degenerated GC

取消点与服务化状态在源码里对应 `ShenandoahDegenPoint`：

- `_degenerated_roots`：并发根扫描阶段取消
- `_degenerated_mark`：并发标记阶段取消
- `_degenerated_evac`：并发疏散阶段取消
- `_degenerated_update_refs`：并发引用更新阶段取消

![并发标记循环与退化点](./img/shenandoah-cm-mark-loop-degen-sketch.svg)

<p style="text-align: center;">图 4. 并发标记循环与退化点：读法为先看左侧 mark_loop 五个步骤，再看右上四个 degen point，最后看下方取消后如何转 STW Degenerated GC。</p>

## Two Pauses vs Three Pauses

旧资料常写「Shenandoah 只有两个 STW 暂停：Init Mark 和 Final Mark」。在 JDK 25 的源码里，标准并发周期至少还有第三个暂停 `vmop_entry_final_update_refs()`；另外在开启 `ShenandoahVerify` 或 `ShenandoahPacing` 时还会有 `vmop_entry_init_update_refs()`。因此更准确的说法是：

| 暂停 | 触发条件 | 目的 |
| --- | --- | --- |
| Init Mark | 每轮 | 扫根、武装 SATB、初步 CSet |
| Final Mark | 每轮 | 排空 SATB、弱引用处理、敲定 CSet |
| Init Update Refs | `ShenandoahVerify` / `ShenandoahPacing` 时 | 引用更新阶段的准备同步点 |
| Final Update Refs | 每轮（CSet 非空时） | 更新引用收尾、完成清理前的同步 |

![Shenandoah 暂停次数核对](./img/shenandoah-cm-pauses-sketch.svg)

<p style="text-align: center;">图 5. Shenandoah 暂停次数核对：读法为从左上的旧说法对比右上的 JDK 25 实际，再对照下方四次暂停的触发条件与源码入口。</p>

## Links

- [Shenandoah 枢纽页与知识地图](/docs/CS/Java/JDK/JVM/GC/Shenandoah.md)
- [Shenandoah Barriers](/docs/CS/Java/JDK/JVM/GC/Shenandoah/Barriers.md)
- [Shenandoah Evacuation](/docs/CS/Java/JDK/JVM/GC/Shenandoah/Evacuation.md)
- [Shenandoah Brooks Pointer](/docs/CS/Java/JDK/JVM/GC/Shenandoah/BrooksPointer.md)

## References

1. [Shenandoah source: shenandoahConcurrentGC.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shenandoah/shenandoahConcurrentGC.cpp)
2. [Shenandoah source: shenandoahConcurrentMark.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shenandoah/shenandoahConcurrentMark.cpp)
3. [Shenandoah source: shenandoahBarrierSet.inline.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shenandoah/shenandoahBarrierSet.inline.hpp)
4. [PPPJ 2016: Shenandoah](https://tech-notes.accel.dk/programming/java/java12/docs/PPPJ2016.pdf)
5. [JEP 521: Generational Shenandoah](https://openjdk.org/jeps/521)