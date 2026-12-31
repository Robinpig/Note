## Introduction

分代 Shenandoah 在 JDK 24 作为 JEP 404 实验性引入，**JDK 25 由 [JEP 521](https://openjdk.org/jeps/521) 转为 product feature**：不再需要 `-XX:+UnlockExperimentalVMOptions`，但默认模式仍然是单代 `satb`，分代要显式选择 `-XX:ShenandoahGCMode=generational`。

它复用非分代的 LRB、SATB 标记、转发指针和并发疏散，只在这套底盘上增加：

- Region 的 `YOUNG_GENERATION` / `OLD_GENERATION` 归属（`ShenandoahAffiliation`）
- 对象年龄与晋升策略（`ShenandoahAgeCensus`）
- old→young 的卡表记录与并发 remembered set 扫描
- young / old / global 三类收集周期，以及 mixed evacuation

## Mental Model

分代 Shenandoah 是在单代底盘上做增量，按五层来记：

| 层 | 关键对象 / 参数 | 要回答的问题 | 对应章节 |
| :-- | :-- | :-- | :-- |
| 开关层 | `ShenandoahGCMode=generational`、`ShenandoahGCHeuristics` | JDK 25 怎么开分代？默认为什么还是 satb？ | How to Enable |
| 归属层 | `ShenandoahAffiliation`、`ShenandoahGenerationType`、`ShenandoahGenerationalHeap` | 这块 Region 属于 young 还是 old？这一轮收哪些代？ | Generation Model |
| 晋升层 | `ShenandoahAgeCensus`、`is_tenurable`、`evacuate_object` | 对象年龄怎么累加？什么时候尝试晋升 old？失败怎么办？ | Age Census and Tenuring |
| 跨代层 | 卡表、`write_ref_field_post`、`entry_scan_remembered_set` | young GC 如何找到 old 对象里指向 young 的引用？ | Remembered Set and Card Table |
| 周期层 | Young / Global / Mixed、old 状态机、`ShenandoahGenerationalControlThread` | 什么时候只收 young、什么时候带 old？ | Collection Types |

一句话：**Region 归属决定回收范围，Age Census 决定晋升，卡表决定跨代可见性，old 状态机决定周期编排**；LRB、SATB、转发 mark word、Degenerated 流程则原样复用。

![分代 Shenandoah 的增量式改造](./img/shenandoah-gen-delta-sketch.svg)

<p style="text-align: center;">图 1. 分代 Shenandoah 的增量式改造：读法为左侧列出复用的四件底盘、右侧列出新增的四块零件，再看下方三种 GCMode 由哪个堆实现负责。</p>

## How to Enable

```shell
# JDK 25：分代模式是 product feature，无需 UnlockExperimentalVMOptions
java -XX:+UseShenandoahGC -XX:ShenandoahGCMode=generational ...

# 默认仍是单代 SATB
java -XX:+UseShenandoahGC ...
```

`shenandoah_globals.hpp` 中 `ShenandoahGCMode` 的可选值：

```cpp
product(ccstr, ShenandoahGCMode, "satb",
        "GC mode to use.  Among other things, this defines which "
        "barriers are in in use. Possible values are:"
        " satb - snapshot-at-the-beginning concurrent GC (three pass mark-evac-update);"
        " passive - stop the world GC only (either degenerated or full);"
        " generational - generational concurrent GC")
```

注意：`ShenandoahGCHeuristics` 在分代模式下只支持 `adaptive`（默认值）；传入其他值会被警告忽略。

## Generation Model

分代模式在 `ShenandoahHeap::initialize` 中根据 `ShenandoahGCMode` 选择具体堆实现：`satb` 用 `ShenandoahHeap`，`generational` 用 `ShenandoahGenerationalHeap`。Region 有归属：

```cpp
enum ShenandoahAffiliation {
  FREE,
  YOUNG_GENERATION,
  OLD_GENERATION,
};
```

代类型由 `ShenandoahGenerationType` 枚举表达：

```cpp
enum ShenandoahGenerationType {
    NON_GEN,         // non-generational
    GLOBAL,          // generational: Global
    YOUNG,           // generational: Young
    OLD              // generational: Old
};
```

`GLOBAL` 是覆盖 young+old 的全局代（用于 full/global 周期或全局标记），`YOUNG` 与 `OLD` 分别对应单独的年轻代/老年代收集。这与 G1 的固定分区不同：Shenandoah 的 young/old 按 Region 动态归属，边界可以随周期调整。

![开启方式与代模型](./img/shenandoah-gen-model-sketch.svg)

<p style="text-align: center;">图 2. 开启方式与代模型：读法为左上怎么开分代、右上堆实现与两个枚举，再看下方 Region 归属如何随周期切换。</p>

## Age Census and Tenuring

分代 Shenandoah 不是一次性把 `eden` 对象晋升到 old，而是维护每个对象的年龄，并用 `ShenandoahAgeCensus` 计算十进阈值：

```cpp
class ShenandoahAgeCensus: public CHeapObj<mtGC> {
  ...
  AgeTable** _global_age_tables;      // Global age tables used for adapting tenuring threshold, one per snapshot
  ...
  uint* _tenuring_threshold;         // An array of the last N tenuring threshold values we
  ...
  bool is_tenurable(uint age) const {
    return age >= tenuring_threshold();
  }
};
```

对象年龄存在哪？对象 mark word 的年龄位（`mark.age()`）；Region 也有年龄（`r->age()`）。疏散时：

```cpp
// Update the age of the evacuated object
if (target_gen == YOUNG_GENERATION && is_aging_cycle()) {
  ShenandoahHeap::increase_object_age(copy_val, from_region->age() + 1);
}
```

而是否晋升到 old 由 `ShenandoahGenerationalHeap::evacuate_object` 判断：

```cpp
if (age_census()->is_tenurable(r->age() + mark.age())) {
  oop result = try_evacuate_object(p, thread, r, OLD_GENERATION);
  if (result != nullptr) {
    return result;
  }
  // If we failed to promote this aged object, we'll fall through to code below and evacuate to young-gen.
}
```

年龄阈值的边界由一组 EXPERIMENTAL 参数控制（需要 unlock 才能调）：`ShenandoahGenerationalMinTenuringAge`（默认 1）、`ShenandoahGenerationalMaxTenuringAge`（默认 15）、`ShenandoahGenerationalTenuringMortalityRateThreshold`、`ShenandoahGenerationalTenuringCohortPopulationThreshold`。`ShenandoahExpeditePromotionsThreshold`（默认 5）则用于「预计会晋升大量 young 对象时提前触发一次 young collection」，避免晋升压力堆积。

![年龄与晋升](./img/shenandoah-gen-age-tenuring-sketch.svg)

<p style="text-align: center;">图 3. 年龄与晋升：读法为左上年龄来源与 Age Census，再看右上 evacuate_object 的晋升判定与失败回退，最后看下方阈值参数与因果链。</p>

## Remembered Set and Card Table

分代模式必须追踪 **old → young** 的引用，否则 young GC 无法从 old 对象找到指向 young 的活对象。JDK 25 Shenandoah 用卡表实现：

- 写屏障在 old 字段写入 young 引用时把 card 标脏（源码见 [Barriers](/docs/CS/Java/JDK/JVM/GC/Shenandoah/Barriers.md) 的 `write_ref_field_post`）
- 并发标记开始时 `entry_scan_remembered_set()` 扫描脏卡，把 old→young 引用推入标记队列
- 扫描完成后清脏卡，等待下一轮写入重新标脏

卡表是粗粒度（一个 card 覆盖多个字段），相比 ZGC 的字段级 remembered set 精度低，但实现与维护成本低；代价是扫描时会多读一些同卡上的非跨代字段。

![跨代引用：卡表与并发 RSet 扫描](./img/shenandoah-gen-rset-card-sketch.svg)

<p style="text-align: center;">图 4. 跨代引用：读法为先沿左上四步看写屏障标脏到清卡的循环，再看右上卡表如何汇入标记队列，最后看下方为什么用卡表。</p>

## Collection Types

分代模式下的收集周期不是简单的「young 或 old 二选一」，常见三类：

| 周期 | 回收范围 | 触发方式 |
| --- | --- | --- |
| Young collection | 只回收 young 代 Region | young 代占用/分配速率达到阈值 |
| Global cycle | young + old 一起标记与回收 | old 代需要回收或全局触发（full/global GC） |
| Mixed evacuations | 在 old 周期中夹带一部分 young/old Region 疏散 | `ShenandoahExpediteMixedThreshold` 等策略驱动，old 状态机协调 |

`ShenandoahOldGeneration` 维护 old 回收的状态机：`FILLING` → `WAITING_FOR_BOOTSTRAP` → `BOOTSTRAPPING` → `MARKING` → `EVACUATING` → `EVACUATING_AFTER_GLOBAL`；`ShenandoahGenerationalControlThread` 在这些状态之间调度，并决定何时发起 old cycle 或 mixed evacuation。

![三类周期与 old 状态机](./img/shenandoah-gen-collections-oldstates-sketch.svg)

<p style="text-align: center;">图 5. 三类周期与 old 状态机：读法为先看上方 Young / Global / Mixed 的分工，再沿下方状态链读 old 周期的推进与收尾。</p>

## Reused Mechanisms

分代模式没有另起炉灶，以下几项直接复用非分代：

- **LRB**：转发解析与按需疏散逻辑不变，只是对象目标代可能是 old
- **SATB 标记**：young/old 周期都使用 SATB，写屏障逻辑不变
- **转发 mark word**：仍然由 `ShenandoahForwarding::try_update_forwardee` 安装
- **Degenerated / Full GC**：取消点与退化流程共用，分代版本只是多了 old 代的分配失败处理（`handle_failed_promotion` / `handle_failed_evacuation`）

差异集中在「选择哪些 Region」「目标代是谁」「晋升失败怎么回退」这三件事上。

## Comparison with ZGC Generational

| 维度 | Shenandoah Generational（JDK 25） | ZGC Generational（JDK 25） |
| --- | --- | --- |
| 模式地位 | product feature，默认仍是 satb | 唯一模式（非分代已移除） |
| 代划分 | Region affiliation（FREE/YOUNG/OLD），可 mixed | Page age：eden/survivor1..15/old |
| 年龄/晋升 | `ShenandoahAgeCensus` 年龄表 + `is_tenurable` | `ZTenuringThreshold` + `ZRelocate::compute_to_age` |
| 跨代引用 | old→young 卡表（粗粒度）+ 并发 RSet 扫描 | 字段级 remembered 位 + 双缓冲位图 |
| 屏障 | LRB + SATB pre-barrier + card post-barrier | load + store + mark + remset 屏障 |
| 默认 | `UseShenandoahGC` 时默认 satb，需显式切 generational | 直接 `UseZGC` 即分代 |

## Links

- [Shenandoah 枢纽页与知识地图](/docs/CS/Java/JDK/JVM/GC/Shenandoah.md)
- [Shenandoah Evacuation](/docs/CS/Java/JDK/JVM/GC/Shenandoah/Evacuation.md)
- [Shenandoah Barriers](/docs/CS/Java/JDK/JVM/GC/Shenandoah/Barriers.md)
- [ZGC Generational](/docs/CS/Java/JDK/JVM/GC/ZGC/Generational.md)
- [Card Table](/docs/CS/Java/JDK/JVM/GC/CardTable.md)

## References

1. [JEP 404: Generational Shenandoah (Experimental)](https://openjdk.org/jeps/404)
2. [JEP 521: Generational Shenandoah (Product)](https://openjdk.org/jeps/521)
3. [Shenandoah source: shenandoahGenerationalHeap.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shenandoah/shenandoahGenerationalHeap.cpp)
4. [Shenandoah source: shenandoahAgeCensus.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shenandoah/shenandoahAgeCensus.hpp)
5. [Shenandoah source: shenandoah_globals.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shenandoah/shenandoah_globals.hpp)
6. [Shenandoah source: shenandoahGenerationType.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shenandoah/shenandoahGenerationType.hpp)