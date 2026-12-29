## Introduction

Java 的垃圾回收（Garbage Collection, GC）是 Java 程序实现[自动内存管理](/docs/CS/memory/GC.md)的机制。JVM 规范只约束可达性语义：对象若不再被任何可达引用链引用，其内存可以被回收；规范并不规定必须使用哪种算法，也不要求压缩。具体怎么找、搬不搬、什么时候停，由各收集器实现决定。

理解 GC 先要接受两个角色：

- **Mutator（变更者）**：执行应用代码，分配对象、修改引用字段，使对象图不断变化。
- **Collector（回收者）**：遍历对象图、判定可达性、回收或搬迁对象；它可能暂停所有 Mutator（STW），也可能与 Mutator 并发执行。

GC 的所有设计取舍，最终都能归到三个问题：

1. **怎么找到垃圾？** 从 GC Roots 做可达性分析，核心是标记方式与并发标记的正确性。
2. **搬不搬、怎么搬？** 复制、标记-清除、标记-整理，以及分代与跨代引用记录。
3. **什么时候停？** 哪些阶段 STW、哪些阶段并发，停顿与吞吐如何交换。

<div style="text-align: center;">

![GC 三问与演进主线](./img/gc-landscape-sketch.svg)

</div>

<p style="text-align: center;">图 1. GC 三问与演进主线：先看 Mutator 与 Collector 共享对象图，再按「找垃圾 → 搬不搬 → 何时停」定位任意收集器；底部是演进主线。</p>

**本文主线**：先回答判定问题（[How GC Decides What Is Garbage](/docs/CS/Java/JDK/JVM/GC/GC.md?id=how-gc-decides-what-is-garbage)），再展开空间组织（[Generational Heap and Remembered Sets](/docs/CS/Java/JDK/JVM/GC/GC.md?id=generational-heap-and-remembered-sets)）和时间组织（[Shape of a GC Cycle](/docs/CS/Java/JDK/JVM/GC/GC.md?id=shape-of-a-gc-cycle)），随后是特殊引用（[Reference Processing](/docs/CS/Java/JDK/JVM/GC/GC.md?id=reference-processing)）、收集器谱系与选型（[Collectors](/docs/CS/Java/JDK/JVM/GC/GC.md?id=collectors)），最后落到分配、事件、可观测性与调优（[Allocation, Young GC and Full GC](/docs/CS/Java/JDK/JVM/GC/GC.md?id=allocation-young-gc-and-full-gc) → [Metaspace](/docs/CS/Java/JDK/JVM/GC/GC.md?id=metaspace) → [Observability, Troubleshooting and Tuning](/docs/CS/Java/JDK/JVM/GC/GC.md?id=observability-troubleshooting-and-tuning) → [LTS Differences](/docs/CS/Java/JDK/JVM/GC/GC.md?id=lts-differences)）。

## How GC Decides What Is Garbage

### Reachability and GC Roots

垃圾回收器以 **GC Roots** 为起点遍历对象图，沿引用逐跳标记所有可达对象；遍历结束后仍不可达的对象就是垃圾。HotSpot 中典型的 GC Roots 包括：

- 系统类加载器加载的类（不含自定义类加载器）：`ClassLoaderDataGraph::roots_cld_do`
- 存活线程：`Threads::possibly_parallel_oops_do`
- 当前执行方法的局部变量与参数
- JNI 方法的局部变量与参数、全局 JNI 引用：`JNIHandles::oops_do`
- 作为同步监视器（monitor）使用的对象
- JVM 内部为自身目的持有的对象
- CodeCache 中记录的引用：`CodeCache::blobs_do`

这里说的是**强可达**。Soft / Weak / Phantom 等特殊引用会先被标记为可达，再由引用处理阶段按强度决定是否清除，见 [Reference Processing](/docs/CS/Java/JDK/JVM/GC/GC.md?id=reference-processing)。

### Marking Mechanisms

“标记”需要把“这个对象已访问”记录下来。不同收集器的记录位置不同：

| 方式 | 做法 | 典型收集器 | 特点 |
| :--- | :--- | :--- | :--- |
| 对象头标记字 | 在对象头的 mark word 中置标记位；复制收集时还可在对象头写入转发指针 | Serial、Parallel | 无需额外元数据；会改写对象头 |
| 位图（Mark Bitmap） | 用堆外的位图按地址索引对象 | G1、Shenandoah 等 | 不污染对象头；需要额外位图与置位/清除成本 |
| 着色指针（Colored Pointer） | 把标记、转发等状态编码进引用指针的低位，读引用时由读屏障解释 | ZGC | 指针不再只是地址；需要读屏障配合 |

### Tri-color Marking and Concurrent Correctness

并发标记时，标记线程与 Mutator 同时运行。为了描述“标记到哪了”，把对象抽象成三种颜色：

| 颜色 | 含义 |
| :--- | :--- |
| 白（White） | 尚未被访问；标记结束时仍为白，视为不可达 |
| 灰（Gray） | 自身已被发现，但其引用的对象尚未全部扫描完 |
| 黑（Black） | 自身及其可达引用都已扫描完 |

标记从 GC Roots 出发：Root 直接可达对象置灰；不断从灰色队列取出对象，扫描其引用并把子对象置灰；某对象的所有引用扫描完毕后置黑。灰色队列清空时，仍为白的对象就是垃圾。

并发场景下，必须维持**三色不变式**：**黑对象不能直接指向白对象**。一旦破坏，白色对象可能在标记结束后仍为白，被错误回收。Mutator 有两种动作会破坏它：

1. **新增引用**：黑对象指向白对象。黑对象已经扫完，不会再扫这条新边；白对象虽可达，却无人再访问它。
2. **删除引用**：灰/黑对象到白对象的边被覆盖或删除。白对象原本靠这条边可达，边没了，标记线程可能再也找不到它。

对应的两种正确性算法：

| 算法 | 保住什么 | 写屏障何时动作 | 代价 | 代表收集器 |
| :--- | :--- | :--- | :--- | :--- |
| 增量更新（Incremental Update） | 新连上的边 | 黑对象字段写入白引用时，把黑对象重新置灰或记录下来重扫 | 写屏障更重；无浮动垃圾，但漏处理会直接丢对象 | CMS（JDK 14 已移除） |
| SATB（Snapshot At The Beginning） | 断开前的旧值 | 引用字段被覆盖前，把旧引用压入 SATB 队列，随后按开始快照补扫 | 实现简单、写路径侵入较小；留下浮动垃圾到下一周期 | G1、Shenandoah（`satb` 模式） |

SATB 的直觉是“以标记开始那一刻的堆快照为准”：标记期间新死亡的对象可以晚点再收，但开始时活着的对象一个都不能丢。因此 SATB 允许**多标**（浮动垃圾），避免**漏标**（活对象被回收）。两种算法的共同点是：都需要屏障把 Mutator 的改动告诉收集器。

<div style="text-align: center;">

![三色标记与两类漏标](./img/gc-tricolor-barrier-sketch.svg)

</div>

<p style="text-align: center;">图 2. 三色标记与两类漏标：上方是白→灰→黑的正常推进；中间对比「新增黑→白」与「删除灰/黑→白」两种并发破坏及各自解法；下方归纳增量更新与 SATB 的本质差异。</p>

JDK 25 的 G1 用 `G1BarrierSet` 持有 `G1SATBMarkQueueSet`：引用被覆盖前把旧值写入线程本地的 SATB 队列，最终标记阶段再把队列排空。旧资料中的 `G1SATBCardTableModRefBS` 是早期类名，已不适用于 25。

### Write and Read Barriers

**写屏障（Write Barrier）** 是编译器或 VM 在“对象引用字段被写入”前后插入的一小段检查代码。它让收集器在 Mutator 改引用时得到通知，常见职责有：

- **卡表标脏（Card Marking）**：写入跨代或跨区域引用时，把对应卡标记为脏；用于 Minor GC 快速定位老年代里可能指向新生代的位置。
- **SATB**：引用被覆盖前记录旧值，维护“开始时刻快照”。
- **增量更新**：把“黑指向白”的黑对象重新拉回灰色队列。
- **并发转移写屏障**：Shenandoah 等在写入前先确保目标已处于正确位置，维持并发重定位期间的不变式。

**读屏障（Read Barrier）** 则插在“引用被读取”时，主要服务于**并发重定位**：对象可能已经被搬到新地址，但仍有旧引用指向它，读屏障在加载引用时把旧地址纠正为新地址。

- **ZGC**：引用是着色指针，读屏障检查指针元数据位；发现对象已转发时自愈（self-heal）到新地址，并把修正后的引用写回。
- **Shenandoah**：对象头中有 Brooks 指针，读屏障读取引用时穿过 Brooks 指针到达对象当前位置。

各收集器的屏障组合大致如下：

| 收集器 | 写屏障 | 读屏障 | 重定位方式 |
| :--- | :--- | :--- | :--- |
| Serial / Parallel | 卡表标脏（处理老→新引用） | 无 | STW 复制 / 标记-整理 |
| G1 | SATB + 卡表标脏 | 无 | STW 转移（Evacuation） |
| Shenandoah | SATB 或分代卡表 + 并发转移写屏障 | Brooks 指针读屏障 | 并发重定位 |
| ZGC | 分代卡表 / 记忆集 + 转发处理 | 着色指针读屏障 | 并发重定位 |
| CMS（已移除） | 卡表标脏 + 增量更新 | 无 | STW 清除，不压缩 |

一句话记忆：**只有把对象搬迁也做成并发的收集器（Shenandoah、ZGC），才需要读屏障；G1 的转移仍然 STW，因此它只需要写屏障。**

## Generational Heap and Remembered Sets

### Eden, Survivor and Old

分代收集建立在**弱分代假说**上：绝大多数对象朝生夕死，而跨代引用（尤其是老→新）远少于同代引用。于是把堆按对象年龄分区，让 Minor GC 只处理“年轻的一小块”，把老年代留到更少的 Major GC 再管。

- **Eden**：新对象主要从这里分配；线程本地分配缓冲（TLAB）也位于 Eden。
- **Survivor（From / To，常记作 S0 / S1）**：经历一次 Minor GC 仍存活的对象，被复制到 Survivor，年龄加一；两块 Survivor 交替作为复制目标，任意时刻通常有一块为空。
- **Old（Tenured）**：在 Survivor 间熬过晋升阈值（或大对象直接分配）的对象进入老年代。

以 Serial / Parallel 这类连续分代收集器为例，Minor GC 的过程是：Eden 满 → 暂停 → 存活对象复制到空的 Survivor（年龄 +1）→ 可达阈值的对象晋升老年代 → 清空 Eden 与原 Survivor。老年代触发的收集称为 Major GC；G1 还会把“只回收部分老年代 Region”的收集称为 Mixed GC。

> [!NOTE]
> **关于 `-Xmn` 与默认比例**：`-Xmn`（以及“老年代:新生代 = 2:1、Eden:From:To = 8:1:1”）是 Serial / Parallel 连续分代模型下的参数与常见初始比例，不是所有收集器的统一默认。G1 把堆切成 Region 并按停顿目标动态选择回收集合，**不应依赖 `-Xmn` 固定新生代大小**；G1 下要控制年轻代规模与暂停，应使用 `-XX:MaxGCPauseMillis`、`-XX:G1NewSizePercent` / `-XX:G1MaxNewSizePercent` 等 G1 参数。

### Promotion and Allocation Pressure

晋升策略决定了对象何时从新生代进入老年代，也决定老年代何时被填满：

- **晋升失败（Promotion Failure）**：Minor GC 时老年代没有足够连续空间容纳晋升对象，可能退化为 Full GC；这是 Serial / Parallel 的连续分代模型下的说法。G1 的 Evacuation Failure 是另一回事：它在当前暂停内就地恢复失败对象，日志前缀是 `(Evacuation Failure: Allocation)` / `(Pinned)`，JDK 25 的 G1 没有 `to-space exhausted` 后缀，也不因失败本身自动升级 Full GC（见 [G1 Evacuation Failure](/docs/CS/Java/JDK/JVM/GC/G1/EvacuationFailure.md)）。
- **过早晋升（Premature Promotion）**：对象在新生代还没“熬够”就被晋升，老年代很快膨胀，Major / Mixed GC 频繁。
- **大对象直接进入老年代**：连续大数组、大字符串等会绕过新生代；G1 中超过 Region 一半的对象按 Humongous 对象处理，连续占用多个 Region。

JDK 25 中 `-XX:+HandlePromotionFailure` 已不存在，不要再把它当作可调开关；晋升担保由各收集器内部的空间预留与退化策略承担。

### Card Table, RSet and G1 CardSet

分代收集要解决一个关键问题：**Minor GC 如何找到老年代中指向新生代的引用？** 全扫老年代代价太高，因此用记忆集记录跨代引用。

**卡表（Card Table）** 是最经典的粗粒度记忆集：

- 把堆按固定大小（HotSpot 为 512 字节）划分为卡，一张卡对应一个字节的脏标记。
- 老对象写入指向年轻对象的引用时，写屏障把对应卡标记为 `DIRTY`。
- Minor GC 只扫描被标脏的卡中的对象，再加上 GC Roots 和新生代自身，而不必扫描整个老年代。

**RSet（Remembered Set，记忆集）** 是收集器视角的“记录谁指向我”的数据结构。卡表是“地址空间的脏页表”，RSet 是“按 Region 汇总的入边表”：G1 为每个 Region 维护 `G1HeapRegionRemSet`，内部用 `G1CardSet` 保存来自其他 Region 的卡信息。并发精炼线程扫描脏卡队列，把跨 Region 引用精炼进目标 Region 的 RSet；随着记录增多，`G1CardSet` 的容器从 `InlinePtr` → `ArrayOfCards` → `Howl` → `Full` 逐级粗化，用空间换维护成本。Serial / Parallel 只使用卡表，不建 per-region RSet。

写屏障更新卡表时还有一个性能细节：相邻卡可能落在同一缓存行，多线程同时写不同卡会互相无效化缓存行，形成**伪共享（False Sharing）**。`-XX:+UseCondCardMark` 默认 `false`；开启后写屏障先读卡状态，已经是 `DIRTY` 就不再写，减少无谓的缓存行争用，但多一次读与分支。卡表与 G1 RSet 的细节分别见 [CardTable](/docs/CS/Java/JDK/JVM/GC/CardTable.md) 与 [G1 RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)。

<div style="text-align: center;">

![分代堆与跨代引用记录](./img/gc-generation-rset-sketch.svg)

</div>

<p style="text-align: center;">图 3. 分代堆与跨代引用记录：上半部是 Eden/Survivor/Old 的对象流向与写屏障处理跨代引用的完整链路；左下是卡表的字节视图，右下是 G1 CardSet 的逐级粗化结构。</p>

## Shape of a GC Cycle

### STW and Concurrent Phases

不同收集器的阶段名称和数量不同，但拓扑高度一致：短暂停负责“定住边界”，长并发阶段负责“做重活”，最后再短暂停收尾。

| 阶段 | 是否 STW | 作用 | 典型停顿来源 |
| :--- | :--- | :--- | :--- |
| 初始标记（Initial Mark） | STW，极短 | 标记 GC Roots 直接可达对象；G1 常搭在 Young GC 上完成 | 根集合与少量对象 |
| 并发标记（Concurrent Mark） | 并发 | 遍历对象图；SATB 队列持续记录引用变化 | 不直接造成 STW，但抢占 CPU |
| 最终标记 / 重新标记（Remark / Final Mark） | STW，中等 | 排空 SATB / 脏卡队列，修正并发期间的改动 | 变化量、引用处理、屏障队列 |
| 并发清理（Concurrent Cleanup） | 并发 | 回收完全空闲的 Region，更新空闲列表 | 不直接造成 STW |
| 转移 / 压缩（Evacuation） | 视收集器而定 | 复制存活对象、整理碎片 | G1/Serial/Parallel 在此 STW；Shenandoah/ZGC 并发重定位 |
| 引用处理（Reference Processing） | 视收集器而定 | 发现、处理、入队软/弱/虚/终引用 | 引用对象数量与嵌套深度 |

G1 的转移阶段仍然是 STW 的，所以它的停顿主要来自 **Evacuation** 与 **Remark**；ZGC、Shenandoah 把重定位并发化，STW 只剩极短的根处理与同步步骤，因此停顿上限与堆大小基本解耦。

### Safepoints

所有 STW 阶段都要求 Java 线程先到达**安全点（Safepoint）**：线程在安全点轮询标志位，主动停在可被 GC 安全扫描的状态，VM 线程才能开始根扫描或对象转移。GC 是触发 Safepoint 的主要来源之一。线程如何进入安全点、为何会卡在 Safepoint 上，见 [Safepoint](/docs/CS/Java/JDK/JVM/Safepoint.md)。

### What Triggers a Collection

- **Young GC / Minor GC**：Eden 满或分配时 TLAB 无法满足（Allocation Failure）；G1 中对应 `G1 Evacuation Pause`。
- **并发标记周期启动**：老年代/整堆占用达到阈值（G1 用自适应 IHOP 控制并发标记启动时机，目标是赶在堆满前完成标记）；也可能由 Humongous 分配或元空间压力触发。
- **Full GC**：老年代空间不足且并发回收来不及、晋升失败（Serial / Parallel）、Metaspace 耗尽、`System.gc()` 未禁用等。G1 的 Evacuation Failure 本身不直接触发 Full GC；只有失败后堆余量不足以继续分配、或并发周期无法推进时才会走到 Full GC。Full GC 通常暂停最长，应作为异常路径排查。

## Reference Processing

Java 在强引用之外，提供了 `SoftReference`、`WeakReference`、`PhantomReference` 与 `FinalReference` 四类特殊引用（位于 `java.lang.ref` 包），把对象生命周期与 GC 解耦。它们不是普通强引用：GC 标记阶段仍能把它们当普通对象扫描，但在引用处理阶段必须按强度决定是否清除、是否入队。

| 引用类型 | 可达性 | GC 处理语义 | 典型用途 |
| :--- | :--- | :--- | :--- |
| 强引用（Strong） | 强可达 | 只要强可达就不回收 | 普通对象引用 |
| SoftReference | 软可达 | 内存充足时保留；内存压力下由 GC 清除 | 内存敏感缓存 |
| WeakReference | 弱可达 | 一旦只被弱引用可达，下一次 GC 就清除 | `WeakHashMap`、规范化映射、缓存键 |
| PhantomReference | 虚可达 | 不能通过 get 取到对象；对象回收后入队，用于回收前清理 | 替代 finalization 的清理通知 |
| FinalReference | 终可达 | 对象被再次判定为不可达时，交给 finalizer 执行 `finalize()` | 历史兼容；JDK 18 起 finalization 已弃用（JEP 421） |

引用处理由 HotSpot 的 `ReferenceProcessor` 驱动，分三步：

1. **发现（discover）**：标记期间把遇到的引用对象按类型挂到 discovered 链表。
2. **处理（process）**：根据引用强度与可达性清除 referent（虚引用只清 referent、不入队前的逻辑按实现处理）；finalizer 对象保留下来等待执行。
3. **入队（enqueue）**：处理后的引用挂到 pending 链表，Java 侧的 `ReferenceHandler` 线程再搬运到应用注册的 `ReferenceQueue`。

引用处理可以在 STW 阶段完成（CMS），也可以在并发阶段发现（G1、ZGC 在不同阶段处理软/弱/虚引用）。诊断时使用：

```text
-Xlog:gc+ref=debug                # 查看各阶段引用处理数量与耗时（JDK 25 准确用法）
-XX:+ParallelRefProcEnabled       # 多线程处理引用；默认 false，在大量引用场景可开启
```

注意：`-XX:+PrintReferenceGC` 在 JDK 25 已不存在，不应再写进启动参数；旧版看引用处理耗时统一改为 `-Xlog:gc+ref=debug`。关于引用类层次与 `ReferenceQueue` 的用法，见 [Reference Types](/docs/CS/Java/JDK/Basic/Ref.md)。

## Collectors

评估一个收集器通常看这几组指标：**吞吐量**（应用时间占比）、**暂停时间**（尤其是 p99 与最大停顿）、**内存占用 / Footprint**、**停顿可预测性**、**大堆可扩展性**以及实现与调优复杂度。不同收集器的取舍可以放在同一张图上观察。

<div style="text-align: center;">

![收集器谱系与时间线](./img/gc-collector-landscape-sketch.svg)

</div>

<p style="text-align: center;">图 4. 收集器谱系与时间线：上方六个方框按并发程度排列，标明各收集器「做什么、怎么做、在 JDK 25 状态」；中间是 8/11/17/21/25/27 的默认与关键变化；底部是选型顺序。</p>

### Collector Comparison

| 收集器 | 并发程度 | 主要优势 | 主要代价 | 典型场景 | JDK 25 状态 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Serial | 全程 STW，单线程 | 实现简单、运行时开销与内存占用最低 | 暂停随堆线性增长，无法利用多核 | 小堆、单 CPU、容器边缘服务 | 可用；受限环境默认回落 |
| Parallel | STW，多线程 | 吞吐量最高 | 暂停长，可到秒级 | 批处理、离线计算 | 可用；JDK 8 默认 |
| CMS（已移除） | 并发标记/清除 | 首次把低延迟带入生产 | 碎片、CMF、浮动垃圾、CPU 开销 | JDK 14 之前的中堆低延迟服务 | **已移除**；传入 flag 启动失败 |
| G1 | 并发标记 + STW 转移 | 吞吐/延迟平衡、可预测停顿、大堆友好 | 屏障与 RSet 开销，调优面较宽 | 通用服务端、>4 GB 堆 | **server-class 默认** |
| Shenandoah | 并发标记 + 并发重定位 | 停顿与堆大小基本无关、可主动还内存 | 读屏障与并发线程带来吞吐成本 | 大堆且要求稳定低延迟 | 可用；默认 `satb`，分代可选 |
| ZGC | 并发标记 + 并发重定位 | 停顿极短（毫秒/亚毫秒级）、可扩展到 TB 级堆 | 着色指针读屏障、CPU 与元数据开销 | 超大堆、超低延迟 SLA | 可用；**仅分代模式** |
| Epsilon | 不回收 | 零 GC 开销、性能可预测 | 堆耗尽即 OOM | 基准测试、已知短命进程 | 可用（EXPERIMENTAL） |

### Epsilon

Epsilon 是“什么都不做（No-Op）”的收集器，JDK 11 引入（JEP 318）。它只负责分配，不回收；堆耗尽即退出。适合性能基准测试、GC 开销对照实验，或明确知道生命周期足够短的进程。显式启用 `-XX:+UseEpsilonGC`。

### Serial

Serial 使用单线程完成所有回收，没有线程间同步开销。新生代采用复制算法，老年代采用标记-整理（Serial Old），全程 STW。它适合单处理器或堆很小的场景（典型是几百 MB 以内）；也可显式用 `-XX:+UseSerialGC` 启用。

JDK 25 仍保留一组 ergonomics 规则：检测到单 CPU 或物理内存小于 1792 MB 时，未显式指定收集器会回落 Serial；server-class 机器默认 G1。JDK 27 的 JEP 523 将取消这一回落，未指定时一律选 G1，Serial 仍可显式启用。

### Parallel

Parallel（Parallel Scavenge + Parallel Old）用多线程并行执行 STW 收集，目标是把吞吐量做大、把 GC 时间占比压低，而不是压短单次停顿。它适合多核机器上的批处理、离线计算、科学计算等对暂停不敏感的服务。

常用参数：

```text
-XX:+UseParallelGC
-XX:ParallelGCThreads=<n>
-XX:GCTimeRatio=99          # 默认 99：GC 时间占比目标约 1%
-XX:MaxGCPauseMillis=<ms>   # 可选；不设时默认追求吞吐
```

JDK 25 中 `UseParallelOldGC` 已不存在；开启 `UseParallelGC` 即使用完整的 Parallel 分代组合。历史资料中的 ParNew 是 CMS 的年轻代搭档，CMS 移除后不再作为独立选型对象；Parallel Scavenge 相比 ParNew 更强调吞吐，并具备自适应大小策略。

### CMS: Removed in JDK 14

CMS 是 HotSpot 第一个生产级并发收集器：并发标记、并发清除，只有初始标记、重新标记等短暂 STW，不压缩老年代，因此会碎片化并可能发生 [Concurrent Mode Failure](/docs/CS/Java/JDK/JVM/GC/CMS/ConcurrentModeFailure.md)。它使用增量更新写屏障修正黑→白的新增引用。

CMS 已在 JDK 14 通过 JEP 363 完全移除。JDK 25 源码中已经没有 `UseConcMarkSweepGC`，传入 `-XX:+UseConcMarkSweepGC` 会得到 `Unrecognized VM option` 并启动失败，**不是“告警后回退默认收集器继续运行”**；只有显式加 `-XX:+IgnoreUnrecognizedVMOptions` 才会忽略该选项。升级老服务时，若脚本仍带 CMS 参数，应直接改为 G1 或其它现役收集器并重新压测。

### G1

G1（Garbage-First）在 JDK 9 成为 server-class 默认（JEP 248），JDK 25 仍是默认收集器。它把堆划分为大小相等的 Region（以约 2048 个 Region 为目标计算 Region 大小，堆越大单个 Region 越大），年轻代和老年代不再是连续地址空间，而是 Region 的动态集合。

- **并发标记**：使用 SATB 写屏障维护开始快照；跨 Region 引用记录在 per-region RSet（基于卡表精炼）。
- **停顿模型**：暂停目标由 `-XX:MaxGCPauseMillis` 指导（G1 下默认 200 ms）；G1 根据目标动态选择回收价值最高的 Region 组成回收集合，必要时触发 Mixed GC 清理部分老年代。
- **转移**：存活对象复制到空闲 Region，STW 完成；目标空间不足或对象被 JNI Critical pin 住时发生 **Evacuation Failure**，G1 用 `G1EvacFailureRegions` 按 Region 记账，暂停内就地修复、去自转发并决定 retain 或降级为 Old，而不是直接 `to-space exhausted` 退化为 Full GC。
- **典型参数**：`-XX:+UseG1GC`（显式启用）、`-XX:MaxGCPauseMillis`、`-XX:G1HeapRegionSize`。G1 下不要用 `-Xmn` 强行固定年轻代，也不建议同时把年轻代上限压得过小。

G1 的 Region、RSet、SATB 队列与屏障实现见 [G1](/docs/CS/Java/JDK/JVM/GC/G1.md)、[G1 Barrier](/docs/CS/Java/JDK/JVM/GC/G1/Barrier.md) 与 [G1 RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)。

### Shenandoah

Shenandoah 在并发标记之外，把**对象重定位**也做成并发：通过 Brooks 指针与读屏障，应用线程访问旧地址时被转发到新地址。它的停顿与堆大小基本无关，并会在空闲时把内存归还给操作系统，适合大堆且对停顿抖动敏感的服务；代价是读屏障与并发线程带来的吞吐下降。

JDK 25 中 Shenandoah 的默认模式仍是 `satb`（非分代）；分代模式通过 `-XX:ShenandoahGCMode=generational` 显式开启，并在 JDK 25 由 JEP 521 从实验特性转为正式产品特性。选择它之前，应确认应用在吞吐与 CPU 预算上能接受读屏障成本。细节见 [Shenandoah](/docs/CS/Java/JDK/JVM/GC/Shenandoah.md)。

### ZGC

ZGC 用着色指针与读屏障实现并发标记 + 并发重定位，停顿通常在毫秒甚至亚毫秒级，且基本不随堆大小增长，面向超大堆与严格延迟 SLA。

JDK 25 中 ZGC **只有分代模式**：JDK 21 通过 JEP 439 引入分代 ZGC 时还需 `-XX:+ZGenerational` 显式开启，JDK 23 默认开启，JDK 24 移除非分代实现并将 `ZGenerational` 变为 obsolete 选项。因此在 JDK 25 上 `-XX:+UseZGC` 就是分代 ZGC，不要再把“ZGC 不支持分代”的旧结论带进来；旧启动脚本中的 `-XX:+ZGenerational` 也不应继续保留。细节见 [ZGC](/docs/CS/Java/JDK/JVM/GC/ZGC.md)。

### Selection Guide

1. **先确认是否真的需要换收集器**：多数“GC 慢”来自分配速率过高、堆设置不当或内存泄漏，换收集器只是掩盖症状。
2. **吞吐优先、暂停不敏感**：批处理、离线任务选 Parallel；极小堆或单核选 Serial。
3. **通用服务端默认**：直接用 G1；先调堆上限与 `-XX:MaxGCPauseMillis`，再考虑 G1 专有参数。
4. **延迟优先、超大堆或停顿抖动敏感**：在 Shenandoah 与 ZGC 之间按实测吞吐、CPU 与版本可用性选择。
5. **特殊场景**：基准测试或已知短命进程用 Epsilon；不要在生产长期服务中使用。

## Allocation, Young GC and Full GC

### Allocation Path and TLAB

对象分配的快路径发生在 **TLAB（Thread Local Allocation Buffer）**：每个 Java 线程在 Eden 中有一块私有缓冲区，分配对象只需移动指针（bump-the-pointer），无需全局锁。快路径失败时进入慢路径：

- 当前 TLAB 剩余空间不足：尝试分配新的 TLAB，或把对象直接分配到 Eden 共享区；
- Eden 仍无法满足：触发 Young GC（Allocation Failure）；
- 对象过大（G1 中超过 Region 一半）：按 Humongous 对象直接走大对象分配路径。

因此 **GC 频率首先由分配速率决定**：不管哪个收集器，降低临时对象分配通常比调收集器参数更有效。

### Minor GC and Young GC Issues

Minor GC / Young GC 只处理年轻代（G1 中是 Young Evacuation Pause），停顿通常远小于 Full GC。常见问题：

- **Young GC 过于频繁**：Eden 太小或分配速率过高；优先看日志中各次 Young GC 的间隔与回收集合，再决定调大年轻代（Serial / Parallel 的 `-Xmn` 或 G1 的 `G1NewSizePercent`）。
- **晋升失败 / 提前晋升**：Survivor 过小、晋升阈值过低、老年代碎片或空间不足；频繁晋升会把压力传导到老年代，最终表现为 Mixed GC 或 Full GC 增多。
- **G1 Evacuation Failure**：日志标题出现 `(Evacuation Failure: Allocation)`、`(Evacuation Failure: Pinned)` 或两者兼有；G1 会在当前暂停内恢复失败 Region，不自动升级 Full GC。应检查堆余量、Humongous 对象、JNI Critical 与并发标记是否及时完成。

### Full GC

Full GC 回收整堆（包括老年代与 Metaspace 相关的类卸载），通常是最长的一次停顿。常见原因：

- 老年代空间不足，且并发周期来不及回收；
- 晋升失败（Serial / Parallel）或老年代空间不足且并发回收来不及；
- Metaspace 耗尽触发类卸载与整堆收集；
- 显式调用 `System.gc()`，且未用 `-XX:+DisableExplicitGC` 屏蔽。

**`System.gc()` 的链路**：`System.gc()` → `Runtime.getRuntime().gc()` → native `JVM_GC()`。JDK 25 的 `JVM_GC` 逻辑是：

```cpp
JVM_ENTRY_NO_ENV(void, JVM_GC(void))
  if (!DisableExplicitGC) {
    EventSystemGC event;
    event.set_invokedConcurrent(ExplicitGCInvokesConcurrent);
    Universe::heap()->collect(GCCause::_java_lang_system_gc);
    event.commit();
  }
JVM_END
```

也就是说：默认情况下 `System.gc()` 会真正触发一次 GC；`-XX:+DisableExplicitGC` 会让它变成空操作；`-XX:+ExplicitGCInvokesConcurrent` 在 G1 下会把它转成并发周期而不是 Full GC（该选项默认 `false`）。生产服务应尽量避免依赖 `System.gc()` 做内存管理，并留意第三方库或 RMI 触发的显式 GC。

## Metaspace

类元数据（Klass、方法字节码、常量池、注解等）在 JDK 8 起从永久代移到 **Metaspace**（JEP 122），位于本地内存而非 Java 堆。它由类加载器持有，类加载器可回收时，它加载的类及元数据也会在 GC 的类卸载阶段释放。

- `-XX:MetaspaceSize`：初始高水位阈值，达到后触发一次 GC 以促使类卸载（64 位默认约 21 MB）。
- `-XX:MaxMetaspaceSize`：元空间上限，默认不限制；生产建议设置上限，避免泄漏时吃光容器内存。
- 诊断与观察：`-Xlog:class+load,class+unload` 查看类加载/卸载；`jcmd <pid> VM.metaspace` 查看各 Metaspace 区容量与占用；`jcmd <pid> VM.classloader_stats` 查看类加载器统计。
- 常见泄漏来源：动态生成类（Groovy 脚本、CGLIB、表达式引擎）、自定义类加载器未释放、大量 `String.intern`、反射代理滥用。

Metaspace 的布局、类卸载与诊断细节见 [Metaspace](/docs/CS/Java/JDK/JVM/Metaspace.md)。

## Observability, Troubleshooting and Tuning

### Unified Logging

JDK 9 起 GC 日志统一到 `-Xlog`（JEP 158 / JEP 271）。基本语法：

```text
-Xlog[:[<what>][:[<output>][:[<decorators>][:<output-options>]]]]
  <what>      := <tag-set>[=<level>]
                  * 表示"至少包含该 tag"
  <level>     := off | error | warning | info | debug | trace | develop
  <output>    := stderr | stdout | file=<name>
  <decorators>:= time,uptime,pid,tid,level,tags
```

常用配方：

```text
# 全部 GC 日志（info 级，输出到 stdout，带 uptime / level / tags）
-Xlog:gc*

# 全部细节输出到文件，带时间戳与线程号，轮转
-Xlog:gc*=info:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20M

# 各分区容量与前后变化（debug 级）
-Xlog:gc+heap=debug

# 引用处理、类加载/卸载
-Xlog:gc+ref=debug
-Xlog:class+load,class+unload

# Safepoint 与暂停
-Xlog:safepoint=info

# ZGC / Shenandoah 专有 tag
-Xlog:gc,zgc=debug
-Xlog:gc,shenandoah=info
```

运行中可用 `jcmd <pid> VM.log what="gc*=debug:file=gc-debug.log"` 动态调级，无需重启。关键日志行：

| 日志 | 含义 |
| :--- | :--- |
| `Pause Young` / `GC (Allocation Failure)` | 年轻代收集（STW） |
| `Pause Full` / `Full GC` | 整堆收集（STW，最长） |
| `Concurrent Cycle` / `Concurrent Mark` | 并发标记周期开始 |
| `Pause Initial Mark` / `Pause Remark` | 并发周期的两次短暂停 |
| `Uncommit` / `Commit` | 把内存归还给 OS 或重新申请 |
| `(Evacuation Failure: Allocation / Pinned)` | G1 转移失败并就地恢复；日志还可能出现 `RestoreEvacuationFailedRegions` / `RemoveSelfForwards` 阶段 |

> [!NOTE]
> **旧日志参数口径**：`-XX:+PrintGCDetails`、`-XX:+PrintGC` 在 JDK 25 中仍能被识别，但会发出弃用告警并翻译成 `-Xlog:gc*` / `-Xlog:gc`；新配置一律直接写 `-Xlog`。`-Xloggc:<file>` 等旧多参数组合同理，不要在新脚本中继续使用。

### Memory Leak

内存泄漏指不再使用的对象持续占有内存，或内存得不到及时释放。判断泄漏的关键不是“内存上涨”，而是 **Full GC 之后老年代 / Metaspace 占用是否回落**：若 Full GC 后仍不下降，或下降极少且持续上涨，才高度怀疑泄漏。

常见场景：

- **堆**：静态集合持有对象；监听器注册后未注销；数据库/网络/IO 连接未关闭；`ThreadLocal` 未 `remove`；非静态内部类隐式持有外部类。
- **Metaspace**：动态类生成、自定义类加载器未释放、大量 `String.intern`（Groovy 动态编译类是典型）。
- **本地内存**：DirectByteBuffer、JNI 分配的 native 内存；这类问题堆 dump 看不出来，需要结合 NMT（`-XX:NativeMemoryTracking=summary`）与 `jcmd VM.native_memory` 观察。

排查顺序：先确认 GC 后占用曲线（日志或 `jcmd GC.heap_info`），再取 heap dump（`jcmd <pid> GC.heap_dump` / `jmap -dump`）分析支配树，或对 Metaspace 用 `VM.metaspace` / 类加载器统计定位。

### Tuning Workflow

调优不是背参数表，而是有顺序的排除法：

1. **明确目标**：是吞吐、p99 停顿，还是内存占用？先定义可度量的验收指标。
2. **固定堆边界**：生产通常把 `-Xms` 与 `-Xmx` 设为相同值，避免堆动态伸缩本身带来的抖动；容器中确认 `-XX:MaxRAMPercentage` 与容器 limit 匹配。
3. **采集基线日志**：至少覆盖一个业务高峰，记录 Young GC 间隔、停顿分布、晋升速率、Full GC 次数与原因。
4. **区分问题类型**：分配速率高 → 先减少临时对象 / 调大年轻代；老年代持续上涨且 GC 不回落 → 排查泄漏；停顿长但吞吐尚可 → 调收集器停顿目标或换低延迟收集器。
5. **一次只改一个变量**：每次只动一个参数或一个收集器，做同样负载的 A/B 对比，确认收益后再进入下一步。
6. **回归验证**：用同样负载与日志配方验证 p99、吞吐和 CPU，避免只看平均值。

常见误区：

- 使用 G1 仍设 `-Xmn` 或把 `NewRatio` 当成硬约束；
- 以为调大 `MaxGCPauseMillis` 或换 ZGC 就能治疗内存泄漏；
- 看到 Full GC 就盲目加堆，却忽略 Metaspace、Humongous 对象或显式 GC；
- 拿 JDK 8 的默认参数与 CMS 调优经验直接套到 JDK 25。

### OOM

| OOM 信息 | 含义 | 首要排查方向 |
| :--- | :--- | :--- |
| `Java heap space` | Java 堆不足 | 泄漏、堆上限、单次大对象/大数组、堆 dump |
| `GC overhead limit exceeded` | GC 占用时间过长但回收甚微 | 内存泄漏或堆远小于工作集 |
| `Metaspace` | 元空间耗尽 | 类加载器泄漏、动态类生成、`MaxMetaspaceSize` |
| `Direct buffer memory` | 堆外直接内存耗尽 | `-XX:MaxDirectMemorySize`、Netty/IO 缓冲未释放 |
| `Requested array size exceeds VM limit` | 申请数组长度超出 VM 限制 | 业务侧超大数组计算错误 |
| `Unable to create native threads` | 无法创建本地线程 | 线程数、`ulimit`、容器 pids 限制、栈大小 |
| `Out of swap space` | 交换空间或本地内存不足 | 系统内存、swap、容器内存 limit |

## LTS Differences

以 **8 / 11 / 17 / 21 / 25** 五条 LTS 为横轴，GC 侧真正会在升级时踩到的差异如下（25 列按 `jdk25u` 源码核对，其余列按对应版本 JEP / release notes）：

| 维度 | 8 | 11 | 17 | 21 | 25（基线） |
| :-- | :-- | :-- | :-- | :-- | :-- |
| 默认 GC（server-class） | Parallel | G1（9 起，JEP 248） | G1 | G1 | G1 |
| 默认 GC（受限环境：单 CPU 或物理内存 < 1792 MB） | Serial | Serial | Serial | Serial | Serial（27 才由 JEP 523 取消回落） |
| 可选收集器 | Serial / Parallel / CMS / G1 | Serial / Parallel / G1 / CMS（deprecated）/ Epsilon（11，318）/ ZGC（11，实验 333） | Serial / Parallel / G1 / ZGC（15 转正 377）/ Shenandoah（15 转正 379）/ Epsilon；**CMS 已于 14 移除（363）** | 同 17 + 分代 ZGC 可选（439，`-XX:+ZGenerational`，默认仍非分代） | Serial / Parallel / G1 / ZGC（仅分代，`ZGenerational` 在 24 obsolete，490）/ Shenandoah（默认 `satb`，分代模式可用，JEP 521 转正）/ Epsilon（EXPERIMENTAL） |
| 元空间 | 8 起用 Metaspace 取代 PermGen（JEP 122） | 同左 | 已包含弹性元空间（16/387） | 同左 | 默认 `MaxMetaspaceSize` 无上限、`MetaspaceSize` 64 位默认约 21M |
| 关键默认/行为变化 | 无 | G1 并行 Full GC（10/307）；CMS 弃用 | ZGC/Shenandoah 可上生产；CMS 启动即失败 | 分代 ZGC 需显式开启 | 紧凑对象头可选开启（519，默认 false）；32 位 x86 移除（503）；`UseCompressedClassPointers` 弃用（deprecated=25, obsolete=26） |
| 写日志 | `-XX:+PrintGCDetails` 等旧 GC 日志 | 统一日志 `-Xlog`（9/158、271） | `-Xlog` 常规使用 | 同左 | `PrintGC`/`PrintGCDetails` 仍可翻译并告警 |

要点：

- **跨 8 → 11 的默认 GC 变化最大**：G1 从可选变成默认，CMS 走向弃用；G1 的卡表、RSet、写屏障机制参见 [G1](/docs/CS/Java/JDK/JVM/GC/G1.md)。
- **11 → 17 是收集器“增删”的分界**：ZGC / Shenandoah 在 15 转正，CMS 在 14 被删除；升级脚本里出现 `-XX:+UseConcMarkSweepGC` 应直接判为不兼容，JDK 25 会因无法识别该选项而启动失败。
- **17 → 21 → 25 是 ZGC 分代化**：21 的分代 ZGC 需显式 `-XX:+ZGenerational`；23 默认分代；24 移除非分代并将 `ZGenerational` 变为 obsolete；到 25，`-XX:+UseZGC` 就是分代 ZGC。
- **25 的 Shenandoah**：默认仍是 `satb`；分代模式在 25 由 JEP 521 转为正式产品特性，但不会自动切换，需要显式 `-XX:ShenandoahGCMode=generational`。
- **21 → 25 的 GC 默认值基本不变**：G1 仍只在 server-class 默认，受限环境依旧回落 Serial（JEP 523 是 27）；25 的日志与 dcmd 仍以 `-Xlog` 和 `VM.` 前缀为准（见 [Serviceability](/docs/CS/Java/JDK/JVM/Serviceability.md)）。

## This Directory Navigation

- **判定与屏障**：[How GC Decides What Is Garbage](/docs/CS/Java/JDK/JVM/GC/GC.md?id=how-gc-decides-what-is-garbage)（GC Roots / 标记方式 / 三色标记 / SATB vs 增量更新 / 写屏障与读屏障）
- **分代与时间模型**：[Generational Heap and Remembered Sets](/docs/CS/Java/JDK/JVM/GC/GC.md?id=generational-heap-and-remembered-sets)（Eden-Survivor-Old / 晋升 / 卡表与 RSet）→ [Shape of a GC Cycle](/docs/CS/Java/JDK/JVM/GC/GC.md?id=shape-of-a-gc-cycle)（STW 与并发阶段 / Safepoint / 触发时机）
- **引用与收集器**：[Reference Processing](/docs/CS/Java/JDK/JVM/GC/GC.md?id=reference-processing)（四类引用 / discover-process-enqueue）；逐篇：[Serial](/docs/CS/Java/JDK/JVM/GC/Serial.md)、[Parallel](/docs/CS/Java/JDK/JVM/GC/Parallel.md)、[CMS](/docs/CS/Java/JDK/JVM/GC/CMS.md)、[G1](/docs/CS/Java/JDK/JVM/GC/G1.md)、[Shenandoah](/docs/CS/Java/JDK/JVM/GC/Shenandoah.md)、[ZGC](/docs/CS/Java/JDK/JVM/GC/ZGC.md)、[Epsilon](/docs/CS/Java/JDK/JVM/GC/Epsilon.md)
- **事件与诊断**：[Allocation, Young GC and Full GC](/docs/CS/Java/JDK/JVM/GC/GC.md?id=allocation-young-gc-and-full-gc) / [Metaspace](/docs/CS/Java/JDK/JVM/GC/GC.md?id=metaspace) / [Observability, Troubleshooting and Tuning](/docs/CS/Java/JDK/JVM/GC/GC.md?id=observability-troubleshooting-and-tuning) / [LTS Differences](/docs/CS/Java/JDK/JVM/GC/GC.md?id=lts-differences)
- **卡表与写屏障**：[CardTable](/docs/CS/Java/JDK/JVM/GC/CardTable.md)、[G1 RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)、[G1 Barrier](/docs/CS/Java/JDK/JVM/GC/G1/Barrier.md)

## Links

- [Garbage Collection](/docs/CS/memory/GC.md)
- [JVM](/docs/CS/Java/JDK/JVM/JVM.md)
- [Object Header](/docs/CS/Java/JDK/JVM/Object_Header.md)
- [Metaspace](/docs/CS/Java/JDK/JVM/Metaspace.md)
- [Handles](/docs/CS/Java/JDK/JVM/Handles.md)
- [Reference Types (java.lang.ref)](/docs/CS/Java/JDK/Basic/Ref.md)

## References

1. [Java Platform, Standard Edition HotSpot Virtual Machine Garbage Collection Tuning Guide](https://docs.oracle.com/en/java/javase/25/gctuning/index.html)
2. [HotSpot Virtual Machine Garbage Collection Tuning Guide - JDK 11](https://docs.oracle.com/en/java/javase/11/gctuning/index.html)
3. [Our Collectors](https://blogs.oracle.com/jonthecollector/our-collectors)
4. [Garbage Collection in Java – What is GC and How it Works in the JVM](https://www.freecodecamp.org/news/garbage-collection-in-java-what-is-gc-and-how-it-works-in-the-jvm/)
5. [HotSpot Storage Management](https://openjdk.org/groups/hotspot/docs/StorageManagement.html)
6. [JEP 248: Make G1 the Default Garbage Collector](https://openjdk.org/jeps/248)
7. [JEP 318: Epsilon: A No-Op Garbage Collector](https://openjdk.org/jeps/318)
8. [JEP 363: Remove the Concurrent Mark Sweep (CMS) Garbage Collector](https://openjdk.org/jeps/363)
9. [JEP 377: ZGC: A Scalable Low-Latency Garbage Collector (Production)](https://openjdk.org/jeps/377)
10. [JEP 379: Shenandoah: A Low-Pause-Time Garbage Collector (Production)](https://openjdk.org/jeps/379)
11. [JEP 439: Generational ZGC](https://openjdk.org/jeps/439)
12. [JEP 490: ZGC: Remove the Non-Generational Mode](https://openjdk.org/jeps/490)
13. [JEP 521: Generational Shenandoah](https://openjdk.org/jeps/521)
14. [JEP 523: Make G1 the Default Garbage Collector in All Environments](https://openjdk.org/jeps/523)
15. [Unnecessary GCLocker-initiated young GCs](https://bugs.openjdk.org/browse/JDK-8048556)
16. [Eliminating Large JVM GC Pauses Caused by Background IO Traffic](https://www.linkedin.com/blog/engineering/archive/eliminating-large-jvm-gc-pauses-caused-by-background-io-traffic)