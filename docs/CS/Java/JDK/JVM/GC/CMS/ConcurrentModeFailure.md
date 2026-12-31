## Introduction

**Concurrent Mode Failure（CMF）** 是 CMS 最典型的退化路径：CMS 原本期望**并发标记-清除在老年代填满之前完成**，但如果 mutator 分配太快，后台周期还没收尾，老年代就先发生分配失败。此时 VM 线程发起一次**前沿（foreground）收集**，CMS 前台收集器从后台周期手里接管控制权，在 STW 下把这一轮收完；默认情况下还会做一次全堆 mark-compact。

需要先纠正一个常见误解：**CMF 不是「CMS 彻底放弃自己、换成 Serial Old 收集器」**。接管后跑的仍是 CMS 自己的 `collect_in_foreground` 路径：不压缩时走前台 mark-sweep，压缩时调用所有压缩式 Full GC 共用的 `GenMarkSweep::invoke_at_safepoint` 引擎。日志里的 `(concurrent mode failure)` 只是在接管点对「后台周期被非外部原因打断」的归类结果。

其他收集器也有各自的兜底，但退化后都留在自己的算法家族里：

| 收集器 | 退化机制 | 退化后做什么 |
| --- | --- | --- |
| CMS | Concurrent Mode Failure | CMS 前台接管，STW 完成周期；默认调用 `GenMarkSweep` 做全堆 mark-compact |
| G1 | Evacuation Failure / to-space exhausted | 未搬走对象留在原 Region，必要时由 G1 自己的 Full GC 兜底 |
| Shenandoah | Degenerated GC / Full GC | 从 degen point 以 STW 续跑，仍复用 Shenandoah 的标记与疏散代码 |
| ZGC | Allocation Stall / Emergency Collection | 分配线程等待回收，必要时由 ZGC 自己的周期兜底 |

## Mental Model

CMS 的 CMF 按五层来记：

| 层 | 关键对象 / 函数 | 要回答的问题 | 对应章节 |
| :-- | :-- | :-- | :-- |
| 触发层 | 老年代分配失败、`GCCause::_allocation_failure` | 什么情况下会打断后台 CMS 周期？ | Trigger Conditions |
| 接管层 | `CMSCollector::collect_in_foreground`、`acquire_control_and_collect`、`first_state` | 前台怎样从后台周期手里拿到控制权？ | Trigger Conditions |
| 分类层 | `is_external_interruption`、`report_concurrent_mode_interruption` | 为什么日志有时是 interrupted、有时是 failure？ | CMF vs CM Interruption |
| 决策层 | `decide_foreground_collection_type`、`do_compaction_work`、`do_mark_sweep_work` | 接管后是 compact 还是只做前台 mark-sweep？ | Foreground Collection |
| 代价层 | `CMSInitiatingOccupancyFraction`、`CMSTriggerRatio`、`should_concurrent_collect` | 能否提前启动周期避免 CMF？阈值和 SafetyFactor 怎么理解？ | Initiating Occupancy |

一句话：**分配失败触发前台接管，接管时按 cause 归类为 CMF，接管后由 `should_compact` 决定是否 mark-compact；所谓「退化成 Serial Old」只是借用了共享的压缩引擎，不是换收集器**。

## Trigger Conditions

CMS 的后台线程与应用并发运行。正常情况下，老年代占用率越过触发阈值后 CMS 开始一轮周期，并在老年代耗尽前完成 sweep。一旦分配速率超过回收速率，就会走到下面的链路：

```text
mutator 在老年代分配 → 空闲块不足，分配失败
  → VM 线程发起 foreground GC（cause = _allocation_failure）
  → CMSCollector::collect_in_foreground 夺取后台周期的 baton
  → first_state > Idling：后台周期仍在跑
  → report_concurrent_mode_interruption() 归类并打印日志
```

![CMF 在 CMS 周期中的位置](./img/cms-cmf-cycle-position-sketch.svg)

<p style="text-align: center;">图 1. CMF 在 CMS 周期中的位置：读法为上方正常周期跑到 Concurrent Sweep 回收空间，下方周期在 sweep 未完成时先遇到分配失败，于是由 foreground 接管收尾。</p>

### Direct Detection Points

真实源码中并不存在 `CMSCollector::handle_allocation_failure()` 或者 `_cmf = true` 这样的字段。判断发生在后台周期与前台接管的交界处，按顺序看四步：

1. 应用线程在老年代分配失败，堆层以分配失败原因发起一次前台收集
2. 前台路径进入 `CMSCollector::collect_in_foreground`，调用 `acquire_control_and_collect` 等待后台线程交出控制权
3. 记下接管时的 `first_state`；如果 `first_state > Idling`，说明后台周期确实在运行
4. 调用 `report_concurrent_mode_interruption()`：若 `is_external_interruption()` 为假，打印 `(concurrent mode failure)` 并上报给 GC tracer

```cpp
bool CMSCollector::is_external_interruption() {
  GCCause::Cause cause = GenCollectedHeap::heap()->gc_cause();
  return GCCause::is_user_requested_gc(cause) ||
         GCCause::is_serviceability_requested_gc(cause);
}

void CMSCollector::report_concurrent_mode_interruption() {
  if (is_external_interruption()) {
    if (PrintGCDetails) {
      gclog_or_tty->print(" (concurrent mode interrupted)");
    }
  } else {
    if (PrintGCDetails) {
      gclog_or_tty->print(" (concurrent mode failure)");
    }
    _gc_tracer_cm->report_concurrent_mode_failure();
  }
}
```

这也解释了为什么 CMF 只在「后台周期进行中」才成立：如果 CMS 已经回到 `Idling`，前台收集就只是一次普通的 STW 收集，没有「并发被打断」的对象。

![从分配失败到 CMF 日志的触发链路](./img/cms-cmf-trigger-chain-sketch.svg)

<p style="text-align: center;">图 2. 从分配失败到 CMF 日志的触发链路：读法为沿四个节点看分配失败如何进入前台接管，再看 `is_external_interruption()` 怎样把同一个接管点分成 interrupted 与 failure 两种日志。</p>

### CMF vs CM Interruption

CMS 的前台接管还有一个类似但不同的归类：**Concurrent Mode Interruption**。两者走同一套前台收集路径，区别只在 GC cause：

| 维度 | CMF | CM Interruption |
| --- | --- | --- |
| 触发 | 老年代分配失败等非外部原因 | 用户请求或诊断/服务性 GC，且未走并发路径 |
| 根本原因 | CMS 自己没在分配耗尽前完成周期 | CMS 被外部请求打断 |
| 日志 | `(concurrent mode failure)` | `(concurrent mode interrupted)` |
| 判定 | `is_external_interruption() == false` | `is_external_interruption() == true` |
| 可避免 | 可通过堆余量、提前触发、降低晋升速率缓解 | 外部请求本身就需要一次 STW 收集 |

## Fallback Path: Foreground Collection

CMF 触发后，前台收集器在 `collect_in_foreground` 里调用 `decide_foreground_collection_type`，决定这一轮怎么收：

```cpp
*should_compact =
  UseCMSCompactAtFullCollection &&
  ((_full_gcs_since_conc_gc >= CMSFullGCsBeforeCompaction) ||
   GCCause::is_user_requested_gc(gch->gc_cause()) ||
   gch->incremental_collection_will_fail(true /* consult_young */));
```

如果 `should_compact` 为真，走 `do_compaction_work`：清空 mod-union table、重置引用处理器状态，然后调用 `GenMarkSweep::invoke_at_safepoint` 做 STW 全堆 mark-compact。如果为假，走 `do_mark_sweep_work`：在 STW 下继续/重做 CMS 前台标记-清除，不搬动对象。

![foreground 接管后的 compact 与 mark-sweep 分支](./img/cms-cmf-foreground-decision-sketch.svg)

<p style="text-align: center;">图 3. foreground 接管后的 compact 与 mark-sweep 分支：读法为先看 `should_compact` 由哪三个条件组成，再看 true 走 `do_compaction_work`、false 走 `do_mark_sweep_work`，最后用默认值推演为什么会 compact。</p>

### Default Flags Decide the Pause Shape

JDK 8u 的默认参数组合是：

- `UseCMSCompactAtFullCollection = true`
- `CMSFullGCsBeforeCompaction = 0`

因此 `_full_gcs_since_conc_gc >= 0` 恒真，默认的 CMF 前台收集会进入 `do_compaction_work`，也就是一次全堆 STW mark-compact。若显式关闭 `UseCMSCompactAtFullCollection`，前台只做 mark-sweep，虽然省去对象搬移，但仍要 STW 完成整轮标记与清除，延迟依然远高于 CMS 的常规并发周期。

调用 `GenMarkSweep` 并不代表「换成了 Serial Old 收集器」：它是 JDK 8 中压缩式 Full GC 共用的 mark-compact 实现，入口和参数仍由 CMS 前台收集组织。更准确的说法是：**CMF 让 CMS 前台 STW 收尾，并在需要时借用共享的 mark-compact 引擎压缩老年代**。

### CMF and GC Pause Timeline

```text
[正常运行]
  ├─ CMS 并发标记/清除中...
  ├─ [minor GC (ParNew)]   ← 应用短暂停顿
  ├─ CMS 周期继续...
  ├─ 老年代分配失败，后台周期尚未完成
  │
  ▼
[CMF → Foreground CMS]
  ├─ 应用线程全部暂停
  ├─ decide_foreground_collection_type
  ├─ 默认：GenMarkSweep 全堆 mark-compact
  │  或：前台 CMS mark-sweep（关闭压缩时）
  ▼
[恢复运行]  ← 暂停随堆大小与存活对象量增长
```

## Initiating Occupancy and Trigger Signals

CMS 通过提前启动并发周期来降低 CMF 概率。老年代占用率超过 **initiating occupancy** 时，`should_concurrent_collect()` 让后台周期开始。这个阈值不是固定写死的 92%，而是由两个参数推导。

### How the Threshold Is Computed

`CMSInitiatingOccupancyFraction` 默认值是 `-1`，表示不直接使用显式百分比，而是用 `CMSTriggerRatio` 和 `MinHeapFreeRatio` 计算：

```text
initiating_occupancy =
    (100 - MinHeapFreeRatio) + CMSTriggerRatio * MinHeapFreeRatio / 100
```

按 JDK 8 默认值 `MinHeapFreeRatio = 40`、`CMSTriggerRatio = 80`：

```text
60 + 80 * 40 / 100 = 92%
```

所以「默认约 92%」是对的，但它是推导结果；如果显式设置 `-XX:CMSInitiatingOccupancyFraction=75` 且不使用 `-XX:+UseCMSInitiatingOccupancyOnly`，CMS 还会结合其他空间信号决定是否启动，而不是机械地只看 75%。

### Four Trigger Signals

`ConcurrentMarkSweepGeneration::should_concurrent_collect()` 并不只看占用率，而是依次检查：

1. `occupancy() > initiating_occupancy()`：老年代占用超过阈值
2. `expansion_cause() == CMSExpansionCause::_satisfy_allocation`：上一轮扩容是为了满足分配，暗示分配压力
3. `_cmsSpace->should_concurrent_collect()`：free list 空间判断碎片或线性分配即将失败
4. `MetaspaceGC::should_concurrent_collect()`：元空间也需要并发收集

若 `UseCMSInitiatingOccupancyOnly` 为 `true`，只保留第 1 条；默认为 `false`，所以后面几条补充信号可以更早触发周期。

![阈值计算与 SafetyFactor 的误读](./img/cms-cmf-threshold-safetyfactor-sketch.svg)

<p style="text-align: center;">图 4. 阈值计算与 SafetyFactor 的误读：读法为左侧按 `CMSInitiatingOccupancyFraction = -1` 推导出 92%，右上列出 `should_concurrent_collect` 的四个信号，右下说明 `CMSIncrementalSafetyFactor` 只属于已移除的增量模式。</p>

### What About SafetyFactor

源码里确实有 `CMSIncrementalSafetyFactor`（默认 10），但它属于 JDK 8 的增量模式 `CMSIncrementalMode`，控制增量步进的安全余量，**不是「并发周期总耗时 × 1.1」的通用预留公式**，也不是 CMF 的硬保险；JDK 9 起 CMS 增量模式已被移除。

调参的直觉仍然成立：

- **调小**阈值（如 75）：CMS 更早启动，留给并发周期的空间更多，CMF 概率下降，代价是更多并发 GC CPU 与更早产生的浮动垃圾
- **调大**阈值（如 95）：堆利用率更高，但一旦分配速率突增，周期未完成就会撞上 CMF
- 生产环境应结合 GC 日志里的周期耗时、晋升速率与 concurrent mode failure 次数调整，而不是依赖一个系数

## Comparison with G1 Evacuation Failure

G1 也会遇到「没有空间继续分配/疏散」的场景，但退化行为与 CMS 不同：

| 维度 | CMS CMF | G1 Evacuation Failure |
| --- | --- | --- |
| 触发 | 老年代分配失败，后台 CMS 周期未完成 | young/mixed GC 疏散时没有足够空闲 Region |
| 处理 | CMS 前台接管，STW 完成周期；默认 mark-compact | 对象就地留在原 Region，记录失败 Region 并更新 remembered set |
| 后续 | 收尾后恢复 CMS 并发周期 | 必要时由 G1 自己的 STW Full GC 兜底，仍是 G1 逻辑 |
| 是否换收集器 | 不换；压缩时复用 `GenMarkSweep` 引擎 | 不换，始终是 G1 的 Region 体系 |
| 延迟可控性 | 一次分配突增即可触发全堆 STW | 可通过 IHOP、mixed GC 参数与 Region 级回收逐步缓解 |

**核心差异**：G1 的退化更像「同一套 Region 算法换挡」，哪怕走到 Full GC 也是 G1 自己的 STW mark-compact；CMS 的 CMF 则是后台并发周期被分配失败打断，前台只能以 STW 方式收尾。

## Comparison with Shenandoah/ZGC Degradation

| 维度 | Shenandoah | ZGC |
| --- | --- | --- |
| 退化机制 | Degenerated GC（从退化点以 STW 续跑）+ 必要时 Full GC | Allocation Stall / Emergency Collection |
| 是否放弃自己的逻辑 | 不放弃，STW 疏散仍走 Shenandoah 标记与疏散代码 | 不放弃，stall 是等待 ZGC 自身周期释放空间 |
| Full GC 时 | 仍是 Shenandoah 自己的 STW 完整回收 | 仍由 ZGC 自己的回收周期兜底 |
| 与 CMS CMF 的本质差异 | 已完成的阶段不白做，属于同算法内的续跑 | 没有切换到另一个收集器，只是更紧急的等待与回收 |

![CMS CMF 与其他收集器退化机制对照](./img/cms-cmf-vs-other-degradation-sketch.svg)

<p style="text-align: center;">图 5. CMS CMF 与其他收集器退化机制对照：读法为四列分别看 CMS、G1、Shenandoah、ZGC 的触发与处理，再看下方一句话总结各收集器是否切换算法家族。</p>

## Why CMF Is So Fatal

CMF 之所以成为 CMS 被弃用与移除的重要推手，原因在于它的退化代价和不可预测性：

1. **并发承诺随时可能被分配突增打破**：CMS 依赖占用率与空间信号提前启动，但无法保证并发周期一定跑在分配耗尽之前
2. **退化后暂停量级骤增**：默认走全堆 STW mark-compact，暂停随存活对象量与堆大小增长；即使不压缩，也要 STW 完成整轮标记清除
3. **可调空间有限但并非完全没有**：CMS 可调 initiating occupancy、堆大小、晋升速率、大对象分配等，但没有 G1 的 Region 级 mixed GC 与渐进回收手段；增量模式在 JDK 9 已被移除
4. **与 ParNew 紧耦合**：CMS 必须配合 ParNew 等新生代收集器，无法单独替换新生代方案；迁移到 G1/ZGC 通常意味着整体切换收集器
5. **对延迟 SLA 不友好**：一次 CMF 就可能让「低延迟」承诺变成数秒级停顿，且难以从阈值上完全杜绝

JEP 291 在 JDK 9 弃用 CMS，JEP 363 在 JDK 14 移除 CMS。CMF 的不可控长暂停正是 CMS 退出历史舞台的核心原因之一。

## Links

- [CMS 枢纽页与知识地图](/docs/CS/Java/JDK/JVM/GC/CMS.md)
- [CMS Incremental Update（浮动垃圾来源）](/docs/CS/Java/JDK/JVM/GC/CMS/IncrementalUpdate.md)
- [CMS Removal（CMF 是 CMS 被移除的核心原因）](/docs/CS/Java/JDK/JVM/GC/CMS/Removal.md)
- [G1 Garbage Collector](/docs/CS/Java/JDK/JVM/GC/G1.md)

## References

1. [OpenJDK 8u: concurrentMarkSweepGeneration.cpp](https://github.com/openjdk/jdk8u/blob/jdk8u492-ga/hotspot/src/share/vm/gc_implementation/concurrentMarkSweep/concurrentMarkSweepGeneration.cpp)
2. [OpenJDK 8u: globals.hpp（CMS 参数默认值）](https://github.com/openjdk/jdk8u/blob/jdk8u492-ga/hotspot/src/share/vm/runtime/globals.hpp)
3. [OpenJDK 11u: concurrentMarkSweepGeneration.cpp](https://github.com/openjdk/jdk11u/blob/jdk-11.0.35%2B0/src/hotspot/share/gc/cms/concurrentMarkSweepGeneration.cpp)
4. [Java 8 CMS Collector Documentation](https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/cms.html)
5. [JEP 291: Deprecate the Concurrent Mark Sweep (CMS) Garbage Collector](https://openjdk.org/jeps/291)
6. [JEP 363: Remove the Concurrent Mark Sweep (CMS) Garbage Collector](https://openjdk.org/jeps/363)
