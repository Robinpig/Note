## Introduction

CMS（Concurrent Mark Sweep）是 HotSpot 家族中**首个把并发引入生产**的收集器，也是**第一个被整体移除**的收集器（JDK 14，JEP 363）。从 JDK 5（2004）引入到 JDK 14（2020）移除，CMS 服务了 Java 生态整整 16 年，为低延迟应用建立了"大部分 GC 工作并发、仅两次 STW"的设计范式。

但 CMS 的设计是**过渡性的**——它的并发标记（增量更新）和标记-清除本质上无法解决**浮动垃圾 → CMF → Full GC**的问题链。G1（Region 化）、Shenandoah（并发重定位）、ZGC（着色指针+读屏障）分别从不同方向突破了 CMS 的限制。

## Mental Model

CMS 的移除不是一则版本公告，而是一条完整的因果链。可以按五层来读：

| 层 | 要回答的问题 | 关键事实 | 对应章节 |
| :-- | :-- | :-- | :-- |
| 时间层 | 为什么是这 5 年、这个版本？ | JDK 5 引入 → JDK 9 弃用且 G1 转正 → JDK 11/12 继任者实验 → JDK 14 移除 → JDK 15 继任者转正 | JEP Timeline / Why Removed in JDK 14, Not Earlier |
| 机制层 | 为什么不能靠修 bug 救回来？ | 不压缩、浮动垃圾、长期占 CPU、与 ParNew 紧耦合，四条结构性缺陷互相放大 | Four Structural Flaws |
| 失败层 | CMS 撑不住时会发生什么？ | 浮动垃圾或碎片触发 CMF / 大对象分配失败 → Full GC mark-compact，等于放弃低延迟承诺 | Flaw 1 / Flaw 2 |
| 继任层 | 后来者各自改了什么？ | G1 缩成 Region + STW evacuation；Shenandoah/ZGC 做并发重定位，兜底仍保留自身压缩语义 | Four Structural Flaws |
| 迁移层 | JDK 14+ 传旧参数会怎样？ | 选项被忽略并告警，回退默认 G1；迁移要换调优目标、日志解析与压测口径 | Removal Scope / Migration Path |

一句话：CMS 的兜底是**换一种收集器**（退回 Full GC mark-compact），而继任者的兜底是**把自身的 STW 模式拉长**——后者的失败路径仍然保留压缩与碎片控制，这是范式差别，不是参数差别。

### JEP Timeline

| 版本 | JEP / 动作 |
| --- | --- |
| **JDK 5（2004）** | 首次引入 CMS（实验性，`-XX:+UseConcMarkSweepGC`），HotSpot 第一个并发收集器 |
| **JDK 9（2017）** | **JEP 291 弃用 CMS**：`-XX:+UseConcMarkSweepGC` 开始打印弃用警告；同年 G1 成为默认收集器（JEP 248） |
| **JDK 11（2018）** | **JEP 333 ZGC（实验性）**：`-XX:+UseZGC`，Linux/x64，暂停目标 <10ms |
| **JDK 12（2019）** | **JEP 189 Shenandoah（实验性）**：`-XX:+UseShenandoahGC`，并发 evacuation |
| **JDK 14（2020）** | **JEP 363 移除 CMS**：`gc/cms` 源码目录整体删除，命令行选项被忽略并告警（回退到默认收集器） |
| **JDK 15（2020）** | **JEP 377** ZGC 转正；**JEP 379** Shenandoah 转正 |

CMS 的移除与 ZGC/Shenandoah 转正几乎在同一年完成——这不是巧合。

![CMS 十六年生命周期](./img/cms-removal-timeline-sketch.svg)

<p style="text-align: center;">图 1. CMS 十六年生命周期：读法从左上的版本卡片顺时间线向右下，再看下方为什么弃用后又隔了 5 年。</p>

## Four Structural Flaws

CMS 的问题不是"实现 bug"，而是**架构设计缺陷**。G1/ZGC/Shenandoah 的继任都是在架构层面解决了这些缺陷。

### Flaw 1: Mark-Sweep Does Not Compact

- **表现**：老年代碎片化——长期运行后即使总空闲足够，也无法分配大对象（没有连续空闲块）
- **触发**：大对象分配失败时，CMS 会触发一次 **Full GC mark-compact**（等价 CMF 路径）
- **根因**：增量更新 + 标记-清除 = CMS **无法做并发重定位**（参见 [Incremental Update](/docs/CS/Java/JDK/JVM/GC/CMS/IncrementalUpdate.md)）
- **继任者怎么解**：
  - **G1**：Region 化 + STW evacuation（young/mixed GC 期间搬运存活对象），消除碎片化
  - **Shenandoah**：**并发重定位**（speculative copy + Brooks pointer），evacuation 与 mutator 并发
  - **ZGC**：**并发重定位**（self-healing + colored pointer），relocation 与 mutator 并发

### Flaw 2: Floating Garbage + CMF

- **表现**：增量更新不取消标记 → 标记期间变成不可达的对象不会被取消标记 → 这些浮动垃圾**占据真实内存直到下一周期**
- **后果**：如果浮动垃圾太多、CMS 没在老年代填满前完成 sweep → **CMF** → 退化成 Full GC mark-compact
- **根因**：增量更新的 correctness 语义决定了浮动垃圾必然存在
- **继任者怎么解**：
  - **G1**：SATB 快照保证**快照可达性** → 标记期间变成不可达的对象不需要取消标记，SATB 语义天然保证"只标记快照中的可达对象"
  - **Shenandoah/ZGC**：SATB + 并发重定位 → 即使有浮动垃圾（实际也很少），evacuation/relocation 阶段**顺手搬掉**
  - **所有现役收集器**：**没有 CMF 这种退化机制**——最差也是 Shenandoah Degenerated GC（STW 并发 evacuation）或 ZGC Emergency Collection，不放弃自身逻辑

![CMS 失败链：从并发周期到 Full GC](./img/cms-removal-cmf-chain-sketch.svg)

<p style="text-align: center;">图 3. CMS 失败链：读法沿上方并发周期从左到右，再看浮动垃圾与碎片两条触发路径如何汇入 Full GC mark-compact。</p>

### Flaw 3: High CPU Usage

- **表现**：CMS 并发阶段持续占用 **1 ~ ceil(N/4)** 个处理器（N = CPU 核数）
- **根因**：CMS 必须全程维持并发标记线程——增量更新写屏障 + 并发标记线程的标记队列持续工作
- **与 G1 对比**：G1 也有并发标记线程，但并发标记由堆占用阈值触发、只在标记周期内运行；young GC 本身仍是 STW 的 evacuation。CMS 的并发标记-清除则**贯穿整个老年代占用周期**
- **继任者怎么解**：
  - **G1**：并发标记按占用阈值触发、有明确的周期边界，减少并发阶段常驻时间
  - **Shenandoah**：并发重定位与 mutator 并发，读屏障（LRB）开销低，写屏障 fast path 很短
  - **ZGC**：load barrier fast path 1-2 条指令；JDK 25 上默认分代 ZGC，分代模式的写屏障具有 act-once 语义——mutator 开销在所有现役收集器中最低

### Flaw 4: Maintenance Cost + Tight ParNew Coupling

- **表现**：CMS 代码路径复杂（`gc/cms/` 目录约 20 KLOC），与 ParNew（新生代收集器）**紧耦合**——CMS 直接调用 ParNew 的 live bits、young→old 引用扫描、tenuring 等
- **根因**：CMS 是 HotSpot 中**第一个并发收集器**，没有现代 GC 框架（CollectedHeap、GC 接口、统一 barrier set）——很多基础设施是为 CMS 定制的
- **继任者怎么解**：
  - **G1**：与 Parallel GC 共享新生代框架（ParNew 退役后），现代 GC 接口
  - **Shenandoah/ZGC**：从头设计在现代 GC 框架上，不依赖任何历史遗留
  - **最终结果**：CMS 源码树中 `gc/cms/` 目录整个删除（JEP 363 描述），JDK 源码中再无 CMS 代码

![CMS 四个结构性缺陷](./img/cms-removal-four-flaws-sketch.svg)

<p style="text-align: center;">图 2. CMS 四个结构性缺陷：读法为每个方框按「表现 → 根因 → 继任者」推进，再看下方四条缺陷如何互相放大。</p>

## Why Removed in JDK 14, Not Earlier

JEP 291（JDK 9）弃用 CMS，JEP 363（JDK 14）才移除——中间隔了 5 年。原因：

1. **大量生产系统依赖 CMS**：迁移成本高，社区需要缓冲时间
2. **G1 在 JDK 9 转正**（替代 Parallel 成为默认收集器），但 G1 有自己的学习曲线
3. **ZGC/Shenandoah 从 JDK 11/12 开始实验，JDK 15 转正**——在 CMS 移除后真正提供同等或更好的低延迟能力
4. **没有社区维护者**：JEP 291 描述"没有可信的贡献者接手 CMS 维护"

## Migration Path

CMS 移除后的官方推荐：

| 场景 | 替代方案 |
| --- | --- |
| 一般服务端应用（中堆） | **G1**（Region 化、可预测暂停、官方默认） |
| 低延迟 + 大堆（TB 级） | **ZGC** 或 **Shenandoah**（并发重定位、暂停与堆解耦） |
| 需要 CMS 的增量模式（i-cms） | JDK 8 或更早版本（i-cms 早在 Java 8 就已弃用） |

典型迁移命令行：

```shell
# CMS（JDK 8 及更早）
java -XX:+UseConcMarkSweepGC

# 迁移到 G1（JDK 9+ 默认）
java -XX:+UseG1GC

# 迁移到 Shenandoah
java -XX:+UseShenandoahGC

# 迁移到 ZGC
java -XX:+UseZGC
```

![CMS 迁移路线](./img/cms-removal-migration-sketch.svg)

<p style="text-align: center;">图 4. CMS 迁移路线：读法从顶部决策点分三支，再看下方 G1、ZGC/Shenandoah 各自的调优要点与上线检查清单。</p>

## Removal Scope of JEP 363

JEP 363（JDK 14）移除的内容：

1. **编译时**：CMS 源码树 `src/hotspot/share/gc/cms/` 整个删除
2. **编译时**：CMS 专属选项（`-XX:+UseConcMarkSweepGC`、`-XX:+CMSIncrementalMode`、`-XX:+UseCMSCompactAtFullCollection` 等）从 VM 移除
3. **编译时**：CMS 专属统计、日志、诊断（`-XX:+PrintGCDetails` 中的 `CMS-*` 输出）移除
4. **运行时**：命令行传 CMS 选项打印弃用警告 + `support was removed in <version>` + **回退到默认收集器**（不是报错退出）

⚠️ 回退到默认收集器容易被忽略——JDK 14 上跑着的 CMS 应用，把 `-XX:+UseConcMarkSweepGC` 去掉就是 G1，加回去只是打印警告然后继续 G1。

![JEP 363 移除范围与回退路径](./img/cms-removal-jdk14-fallback-sketch.svg)

<p style="text-align: center;">图 5. JEP 363 移除范围与回退路径：读法为左侧编译期删掉什么、右侧运行时传旧参数会发生什么，最后看下方最容易踩的坑。</p>

## Links

- [CMS 枢纽页与知识地图](/docs/CS/Java/JDK/JVM/GC/CMS.md)
- [CMS Incremental Update（架构根源问题）](/docs/CS/Java/JDK/JVM/GC/CMS/IncrementalUpdate.md)
- [CMS Concurrent Mode Failure（浮动垃圾 → CMF → Full GC）](/docs/CS/Java/JDK/JVM/GC/CMS/ConcurrentModeFailure.md)
- [G1 Garbage Collector（CMS 的继任者）](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [ZGC（并发重定位解决了 CMS 的碎片问题）](/docs/CS/Java/JDK/JVM/GC/ZGC.md)
- [Shenandoah（并发重定位 + Brooks pointer）](/docs/CS/Java/JDK/JVM/GC/Shenandoah.md)

## References

1. [JEP 291: Deprecate CMS](https://openjdk.org/jeps/291) — 弃用 CMS 的设计动机
2. [JEP 363: Remove CMS](https://openjdk.org/jeps/363) — 移除 CMS 的具体范围
3. [JEP 333: ZGC: A Scalable Low-Latency Garbage Collector (Experimental)](https://openjdk.org/jeps/333) — ZGC 在 JDK 11 以实验性引入
4. [JEP 189: Shenandoah: A Low-Pause-Time Garbage Collector (Experimental)](https://openjdk.org/jeps/189) — Shenandoah 在 JDK 12 以实验性引入
5. [JEP 377: ZGC: A Scalable Low-Latency Garbage Collector (Production)](https://openjdk.org/jeps/377) — ZGC 转正时间线
6. [JEP 379: Shenandoah: A Low-Pause-Time Garbage Collector (Production)](https://openjdk.org/jeps/379) — Shenandoah 转正时间线
7. [CMS Documentation (Java 8)](https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/cms.html) — 官方文档，现已归档
