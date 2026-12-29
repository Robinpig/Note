## Introduction

ZGC 的目标是**把停顿时间从「与堆大小、存活对象数量成正比」变成「只与当时的线程栈、根集规模有关」**：哪怕堆有 TB 级，单次暂停仍控制在亚毫秒到毫秒级。它采用与 Azul Pauseless GC 同源的设计路线——**着色指针（colored pointer）+ 读屏障（load barrier）**，把标记、重定位、引用修复的大部分工作放进并发阶段，只在最少数同步点暂停。

本篇按 **JDK 25 LTS（`jdk-25.0.5-ga`）** 口径叙述。JDK 25 的 ZGC 只有**分代模式**：JDK 21 引入实验性的分代 ZGC（JEP 439），JDK 23 起成为默认（JEP 474），JDK 25 移除了非分代模式（JEP 490）。此时 `-XX:+UseZGC` 直接启用分代 ZGC，源码中也不再有 `ZGenerational` 开关。

### Key Features

- **并发标记与并发重定位**：标记线程、重定位线程与业务线程同时运行，常规周期就包含对象搬迁与堆压缩
- **分代**：堆分 young / old 两代，young 回收更频繁、成本更低；年龄粒度比「两代」更细（eden + survivor1..15 + old）
- **着色指针 + 显式屏障**：低 16 位存放元数据（remembered / marked / remapped），由 load / store / mark 三类屏障拼接出完整状态机
- **基于页的堆管理**：Small / Medium / Large 三类页，支持 NUMA 感知与空闲内存归还（`ZUncommit`）
- **暂停与堆大小解耦**：暂停只发生在根集扫描、标记结束、重定位开始等同步点；存活对象复制与引用修复都在并发阶段完成

### Page Types

| 类型 | 页大小 | 对象大小 | 说明 |
| --- | --- | --- | --- |
| Small | 2 MB（`ZPageSizeSmall`） | ≤ 256 KB（`ZObjectSizeLimitSmall = 2 MB / 8`） | 线程本地共享页分配，最常见的分配路径 |
| Medium | 动态：`clamp(maxHeap × 3.125%, 2 MB, 32 MB)` 向下取 2 的幂；`ZUseMediumPageSizeRange` 开启时页大小可在 `[mediumMax/8 向上取整, mediumMax]` 间变化 | ≤ `ZPageSizeMediumMax / 8` | 仅在动态页尺寸大于 2 MB 时启用 |
| Large | `N × 2 MB`（`ZGranuleSize` 对齐） | 超过 Medium 上限 | 每个对象独占一个 large page |

> [!NOTE]
> 旧资料常写「Medium 固定 32 MB」，这只在最大堆足够大（`maxHeap × 3.125% ≥ 32 MB`）时成立。JDK 25 的 `ZHeuristics::set_medium_page_size()` 按最大堆动态计算页大小，小堆上 Medium 页会退化为 4 MB、8 MB 甚至不启用。

### Collection Cycle

分代 ZGC 由两个驱动线程驱动，回收周期因此分为两类：

- **Minor GC**（`ZDriverMinor`）：只回收 young generation，阶段为 `Pause Mark Start Young → Concurrent Mark → Pause Mark End Young → Concurrent Mark Free / Reset & Select Relocation Set → Pause Relocate Start Young → Concurrent Relocate`
- **Major GC**（`ZDriverMajor`）：先收集 young（根因不同走 preclean 或 partial roots 路径），再收集 old。old 的标记与重定位同样是并发进行的，同步点与 young 类似

暂停次数的关键不是「固定三次」，而是**每次暂停都只做与根集和标记终止有关的工作**：扫描线程栈/根、完成标记收尾、切换屏障颜色、启动并发重定位。对象图遍历、引用修正、拷贝全部放在并发阶段。

![ZGC 分代回收周期：Minor 与 Major 的暂停点和并发阶段](./img/zgc-cycle-sketch.svg)

<p style="text-align: center;">图 1. ZGC 分代回收周期：Minor 与 Major 的暂停点和并发阶段：Minor 只对 young 做标记/重定位；Major 先收集 young（preclean 或 partial roots），再并发收集 old；红色为短暂 STW 暂停，蓝色为并发阶段</p>

### Generational Timeline

| 版本 | 变化 |
| --- | --- |
| JDK 11 | 实验特性（[JEP 333](https://openjdk.org/jeps/333)） |
| JDK 15 | 生产特性（[JEP 377](https://openjdk.org/jeps/377)） |
| JDK 21 | 分代模式可选（[JEP 439](https://openjdk.org/jeps/439)，`-XX:+ZGenerational`） |
| JDK 23 | 分代模式成为默认（[JEP 474](https://openjdk.org/jeps/474)），非分代模式废弃 |
| JDK 25 | 非分代模式移除（[JEP 490](https://openjdk.org/jeps/490)），`ZGenerational` 参数不复存在 |

## Knowledge Map

ZGC 拆成 5 篇子册，建议按 **ColoredPointers → LoadBarrier → Generational → ObjectAllocation → CollectionCycle** 顺序阅读：先理解指针对状态怎么编码、屏障怎么修复指针，再看分代设计、对象怎么分配，最后跟一次完整回收周期。

### Colored Pointers

**zpointer 的 16 位元数据布局、good/bad 掩码、地址位宽与最大堆约束。**

- `zAddress.hpp` 中 `RRRRMMmmFFrr0000` 的逐位含义
- remembered / finalizable / marked young / marked old / remapped 五组位
- load-good、mark-good、store-good 掩码与位图状态机
- x86_64 与 AArch64 的地址位宽（4–16 TB）和「为什么不能开 CompressedOops」

👉 [**跳转 → ZGC/ColoredPointers.md**](/docs/CS/Java/JDK/JVM/GC/ZGC/ColoredPointers.md)

### Load Barrier

**读屏障如何检查并剥离元数据、如何 remap / relocate、如何 self-heal；store barrier 如何承担标记与 remembered set。**

- `ZBarrier::barrier` 的 fast path / slow path / self-heal 三段式
- `make_load_good` 里的 `relocate_or_remap`，以及 `self_heal` 的 CAS 循环
- `zBarrier.hpp` 对 nmethod 投机移位优化的注释：为什么只能识别 4 种 good pattern
- load / store / mark / remset 屏障的职责划分

👉 [**跳转 → ZGC/LoadBarrier.md**](/docs/CS/Java/JDK/JVM/GC/ZGC/LoadBarrier.md)

### Generational ZGC

**JDK 25 的分代模型：两个 Driver、年龄阶梯、tenuring、双缓冲 remembered set、major GC 的 preclean 语义。**

- `ZDriverMinor` 与 `ZDriverMajor` 的分工
- `ZPageAge`：eden、survivor1..15、old，以及 `ZRelocate::compute_to_age`
- `ZGenerationYoung::select_tenuring_threshold` 与 `ZTenuringThreshold`
- `ZRemembered::FoundOld` 的两张位图交替翻转
- Full GC / `System.gc()` 在分代 ZGC 中实际走哪条路径

👉 [**跳转 → ZGC/Generational.md**](/docs/CS/Java/JDK/JVM/GC/ZGC/Generational.md)

### Object Allocation

**从 `ZAllocatorEden` 到 `ZObjectAllocator` 再到 `ZPageAllocator`：三种尺寸对象的分配路径与 stall 机制。**

- `ZAllocator` 的 eden / relocation 两套分配器
- `alloc_object` 按 Small / Medium / Large 分发
- shared page 的 CAS 安装与失败回退
- `ZPageAllocator::alloc_page` 的 page cache → 扩堆 → flush cache → stall 流程

👉 [**跳转 → ZGC/ObjectAllocation.md**](/docs/CS/Java/JDK/JVM/GC/ZGC/ObjectAllocation.md)

### Collection Cycle

**C++ 源码层：`ZDirector` 轮询采样、GC 触发规则、`ZDriver` 线程循环、`ZGenerationYoung/Old::collect` 的阶段序列。**

- `ZDirector::run_thread` 的 100 ms tick 与四种触发规则
- `ZDriverMinor::run_thread` 与 `ZDriverMajor::run_thread`
- `ZGenerationYoung::collect` 的 8 个阶段
- `ZGenerationOld::collect` 的 10 个阶段与 `should_preclean_young`

👉 [**跳转 → ZGC/CollectionCycle.md**](/docs/CS/Java/JDK/JVM/GC/ZGC/CollectionCycle.md)

## Pros, Cons and Fitness

| 维度 | 说明 |
| --- | --- |
| 主要优势 | 停顿与堆大小、存活对象量基本解耦；分代后 young 回收成本低；常规周期就并发压缩，不需要额外的 Full GC 兜底 |
| 主要缺点 | 指针占 48 位有效地址空间，最大堆受限于 4–16 TB（视平台）；运行期屏障与 remembered set 消耗 CPU/内存；不能使用 CompressedOops |
| 最佳场景 | 超大堆（数百 GB 到数 TB）、对尾延迟敏感的服务（交易、风控、实时推荐） |
| 关键限制 | 小堆（几 GB）上收益不明显，吞吐通常不如 G1/Parallel；大量老对象长期驻留时需要关注 old GC 的 CPU 占用 |
| 启用方式 | `-XX:+UseZGC`（JDK 25 只有分代模式；按需配合 `-XX:ZCollectionIntervalMinor` / `-XX:ZCollectionIntervalMajor`） |

## Links

- [Garbage Collection](/docs/CS/Java/JDK/JVM/GC/GC.md)
- [Shenandoah](/docs/CS/Java/JDK/JVM/GC/Shenandoah.md)
- [G1 Garbage Collector](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [TLAB](/docs/CS/Java/JDK/JVM/TLAB.md)
- [Card Table](/docs/CS/Java/JDK/JVM/GC/CardTable.md)

## References

1. [JEP 439: Generational ZGC](https://openjdk.org/jeps/439) — 分代 ZGC 的设计概念与屏障优化
2. [JEP 474: ZGC: Generational Mode by Default](https://openjdk.org/jeps/474)
3. [JEP 490: ZGC: Remove the Non-Generational Mode](https://openjdk.org/jeps/490)
4. [Deep Dive into ZGC: A Modern Garbage Collector in OpenJDK](https://dl.acm.org/doi/pdf/10.1145/3538532) — ACM TOSEM 2022
5. [The Pauseless GC Algorithm](https://www.usenix.org/legacy/events/vee05/full_papers/p46-click.pdf) — ZGC 与 Azul Pauseless GC 的设计渊源
6. [ZGC source: zAddress.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/z/zAddress.hpp)
7. [ZGC source: zBarrier.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/z/zBarrier.hpp)
8. [ZGC source: zGeneration.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/z/zGeneration.cpp)
