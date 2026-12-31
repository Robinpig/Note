## Introduction

CMS（JDK 6–14）是 HotSpot 中以**增量更新（incremental update）**作为并发标记正确性方案的收集器；G1 与 Shenandoah 则采用 **SATB（Snapshot-At-The-Beginning）**，ZGC 依赖自己的读屏障与染色指针体系。

增量更新和 SATB 解决的是同一个问题：**mutator 在并发标记期间修改对象图，怎么保证存活对象不被漏标**。两者的方向相反：

| 维度 | CMS 增量更新 | SATB（G1 / Shenandoah） |
| --- | --- | --- |
| 写屏障记什么 | 把字段所在 **card 标脏**，等后续重扫 | 把被覆盖的**旧值**放入 SATB 队列 |
| 正确性靠什么 | 增量更新：Remark 重扫脏卡与根，补追新边 | 快照：保留标记开始时可达的所有旧边 |
| 浮动垃圾 | 有；标记期间死亡且已标记的对象会残留 | 有，且通常更多；快照里可达、标记期间死亡的对象仍保活 |
| 与并发重定位的关系 | CMS 本身是 mark-sweep，不做重定位 | SATB 只解决标记正确性；并发重定位还需要读屏障与转发指针 |
| Remark 压力 | 取决于并发期间写脏的 card 数量，需要重扫脏卡与根 | 需要排空 SATB 队列并处理 RSet / 引用，同样存在 Remark 成本 |

## Mental Model

CMS 增量更新按五层来记：

| 层 | 关键对象 / 函数 | 要回答的问题 | 对应章节 |
| :-- | :-- | :-- | :-- |
| 问题层 | Lost Pointer、Black→White、新引用 | 并发标记会遇到哪几种漏标？ | Two Schools |
| 方案层 | 增量更新 vs SATB | 为什么一个记录新边、一个保留旧值？ | How Incremental Update Solves It |
| 实现层 | `CardTableModRefBS::write_ref_field_post`、card table | HotSpot CMS 的写屏障到底把什么记下来？ | HotSpot Write Barrier |
| 收口层 | `CMSParRemarkTask`、`MarkFromDirtyCardsClosure`、Precleaning | 脏卡在哪里补扫？Remark 为什么贵？ | Remark and Precleaning |
| 代价层 | Floating Garbage、CMF | 为什么会残留浮动垃圾，进而触发 CMF？ | Floating Garbage |

一句话：**CMS 在写引用时只把 card 标脏，不立刻标记对象；并发 Precleaning 尽量提前扫，Remark STW 兜底重扫，这就是 HotSpot 版增量更新；代价是浮动垃圾与越来越长的 Remark / CMF 风险**。

## Two Schools of HotSpot Concurrent Marking

并发标记在 mutator 同时修改对象图时，会出现几类典型不一致：

1. **Lost Pointer（丢失指针）**：GC 已扫描完 A，mutator 把 A 的引用从 B 改成 C，同时断开 B 到 D 的边；GC 可能既没看见 C，也错过了 D
2. **Black → White**：mutator 把一条引用写入已经扫描完的黑色对象，指向尚未发现的白对象；黑对象不会被再次扫描，白对象就可能漏标
3. **Mutator 在自己的白色对象里新建引用**：对象本身还没被 GC 扫到，通常不会遗漏；但如果它已经变黑，就回到第 2 类

增量更新主要处理 **Black → White** 这类新边；SATB 则通过保留覆盖前的旧值，让「标记开始时刻」的可达图保持不变，从而同时规避 Lost Pointer 与黑→白新边。

![增量更新与 SATB 的对照](./img/cms-iu-update-vs-satb-sketch.svg)

<p style="text-align: center;">图 1. 增量更新与 SATB 的对照：读法为左侧看增量更新如何把 card 标脏再由 Remark 补扫新边，右侧看 SATB 如何记录被覆盖的旧值并保住快照，最后看下方两者浮动垃圾的共同点。</p>

### How Incremental Update Solves It

教科书里的增量更新：mutator 写 `x.f = y` 时，如果 `x` 已经被标记（黑），就把 `y` 标记/入队，或者把 `x` 重新置灰让 GC 重扫。它不撤销已经完成的标记，因此对象在标记后死亡不会被取消标记，会留下浮动垃圾。

SATB 则相反：写屏障在覆盖字段前保存**旧值** `old`，把它放入 SATB 队列；Remark 排空队列并标记这些旧值。这样「标记开始时所有可达对象」都能被覆盖，代价是快照里可达、标记期间死亡的对象也会被保留，形成更多浮动垃圾。

### HotSpot Write Barrier

HotSpot CMS 的实现比教科书更「懒」：写屏障并不在 mutator 路径上直接 push 标记栈，而是**只把字段所在的 card 标脏**，把补扫推到并发的 Precleaning 与最终 STW 的 Remark：

```cpp
// 概念示意：HotSpot CMS 的 post-barrier 等价行为
// 字段被写入 → card table 对应字节置 dirty
// 具体实现见 CardTableModRefBS::write_ref_field_post / write_ref_field_work
*byte_for(field) = dirty;
```

因此源码里找不到名为 `CMSIncrementalUpdateBarrier` 的类；真正的增量更新路径由三块组成：

- **写屏障**：`CardTableModRefBS` 把 card 标脏，供后续扫描
- **并发 Precleaning**：`preclean_mod_union_table` / `preclean_card_table` 迭代扫描脏卡，能吃掉多少算多少
- **Remark 兜底**：`CMSParRemarkTask::do_dirty_card_rescan_tasks` 把剩余脏卡转存到 mod-union table 并重扫

![CMS 写屏障与脏卡补扫路径](./img/cms-iu-write-barrier-path-sketch.svg)

<p style="text-align: center;">图 2. CMS 写屏障与脏卡补扫路径：读法为上方看 mutator 写字段如何只把 card 标脏，中间看 Precleaning 并发吃脏卡，最后看 Remark STW 中 `MarkFromDirtyCardsClosure` 如何兜底重扫。</p>

## CMS Concurrent Mark Full Flow

CMS 用 mark bitmap 记录「是否已标记」，用标记栈/工作队列记录「哪些已标记对象还没扫描子引用」。等价于三色抽象：

- **白**：bitmap = 0，尚未发现
- **灰**：bitmap = 1 且在标记栈/队列里，子引用未扫描
- **黑**：bitmap = 1 且子引用已扫描完

![CMS 并发周期时间线](./img/cms-iu-cycle-timeline-sketch.svg)

<p style="text-align: center;">图 3. CMS 并发周期时间线：读法为沿 Initial Mark、Concurrent Mark、Remark、Concurrent Sweep 四个阶段看每段做什么，再看下方三色抽象在 mark bitmap 与 mark stack 中的落点。</p>

### Initial Mark → Concurrent Mark → Remark Timeline

```text
Initial Mark (STW)
  └─ 扫描 GC Roots，标记 young→old 引用与根可达的第一层
      │
      ▼
Concurrent Mark（并发）
  ├─ CMS 标记线程从灰对象出发遍历老年代对象图
  ├─ 写屏障持续把被修改的字段所在 card 标脏
  ├─ Concurrent Precleaning 并发扫描脏卡，降低 Remark 压力
      │
      ▼
Remark (STW)
  ├─ 重扫年轻代根与其余 GC Roots
  ├─ 扫描新增 CLD、dirty Klass
  ├─ 重扫剩余脏卡（card table + mod-union table）
  └─ 排空标记栈/溢出栈，必要时引用处理
      │
      ▼
Concurrent Sweep（并发）
  └─ 按 mark bitmap 判断存活，未标记对象归还 free list
```

### Remark and Precleaning

Remark 是 CMS 周期中最长的 STW 暂停。它的工作不只是「扫脏卡」，`CMSParRemarkTask::work` 的实际清单包括：

1. **年轻代根重扫**：`work_on_young_gen_roots` 处理 eden/survivor 中并发期间晋升的引用
2. **其余 GC Roots 重扫**：静态字段、线程栈、JNI 句柄等
3. **新增 CLD 扫描**：并发期间新加载的 `ClassLoaderData`
4. **dirty Klass 扫描**：并发期间被修改的类元数据
5. **脏卡重扫**：`dirty_card_iterate` → mod-union table → `MarkFromDirtyCardsClosure`
6. **工作窃取与溢出栈处理**：`do_work_steal`、排空 overflow list

![Remark 的补扫工作清单](./img/cms-iu-remark-works-sketch.svg)

<p style="text-align: center;">图 4. Remark 的补扫工作清单：读法为按编号看年轻代根、其余 Roots、新增 CLD、dirty Klass、脏卡重扫、工作窃取六项工作，再看为何这些工作全部发生在 STW 内。</p>

并发 Precleaning 只能在 Remark 前尽可能多地消耗脏卡：它循环执行 `preclean_mod_union_table` / `preclean_card_table`，当脏卡数量低于 `CMSPrecleanThreshold` 或迭代不再收敛时就停下，把剩余工作交给 Remark。因此 Remark 的暂停时间与 mutator 并发期间写了多少引用直接相关。

### Why No Concurrent Relocation

CMS 只做 mark-sweep，**不移动对象**，所以根本不需要 forwarding pointer 或读屏障。但这不代表「增量更新和并发重定位不兼容」：

- 并发重定位需要的是**读屏障/转发指针**，让 mutator 读到旧地址时能自动找到新地址；SATB 与增量更新解决的是「标记是否正确」的另一维度问题
- ZGC 用 load barrier + 染色指针，Shenandoah 用 LRB + Brooks pointer；G1 的疏散则是 STW 的，不需要读屏障
- CMS 的问题是它既不压缩、也没有并发重定位，只能靠下一轮 mark-sweep 慢慢回收碎片与浮动垃圾

## Floating Garbage

浮动垃圾指**在本轮周期中已经无法回收、只能留到下一轮的对象**。CMS 和 SATB 都有浮动垃圾，只是来源与多少不同：

- **已标记后死亡**：并发标记时对象仍可达，标记完成后 mutator 断开引用；本轮不会撤销标记
- **并发标记期间新分配的对象**：必须按存活处理，否则会在本轮被误清
- **并发 Sweep 期间继续分配**：回收速度跟不上分配速度，加上空闲块碎片化，占用继续上升

![浮动垃圾的空间账本](./img/cms-iu-floating-garbage-sketch.svg)

<p style="text-align: center;">图 5. 浮动垃圾的空间账本：读法为上方容量条看存活对象、浮动垃圾与空闲空间的占比，再看并发期间占用如何上涨并可能撞上 CMF，最后看下方三类浮动垃圾来源。</p>

### Size Estimation

浮动垃圾的规模主要取决于并发周期时长、期间的对象死亡率与新分配速率；不存在一个精确公式。Oracle 的 CMS 调优指南建议为 CMS 留出额外堆空间（常见经验是 10%–20%），用来吸收浮动垃圾与晋升波动，但这只是降低 CMF 概率的余量，不是硬保证。

### Why CMS Is Especially Severe

- CMS 不压缩，浮动垃圾与碎片一起留在老年代，抬高下一轮触发时的基线占用
- 浮动垃圾 + 不压缩碎片 → 连续空闲块更少 → 更容易在老年代分配失败 → 触发 CMF
- G1 / Shenandoah / ZGC 同样有浮动垃圾，但它们在后续疏散或并发重定位中回收空间；CMS 只能等下一轮 mark-sweep

浮动垃圾因此直接驱动 **CMF**：如果浮动垃圾与并发分配让老年代在周期完成前耗尽，就会进入 STW 的 foreground collection。

## Links

- [CMS 枢纽页与知识地图](/docs/CS/Java/JDK/JVM/GC/CMS.md)
- [CMS Concurrent Mode Failure（浮动垃圾导致 CMF）](/docs/CS/Java/JDK/JVM/GC/CMS/ConcurrentModeFailure.md)
- [CMS Removal（增量更新的结构性缺陷导致 CMS 被移除）](/docs/CS/Java/JDK/JVM/GC/CMS/Removal.md)
- [G1 Concurrent Marking（对比：G1 SATB 原理）](/docs/CS/Java/JDK/JVM/GC/G1/ConcurrentMarking.md)
- [Shenandoah Concurrent Marking（SATB 实现）](/docs/CS/Java/JDK/JVM/GC/Shenandoah/ConcurrentMarking.md)

## References

1. [OpenJDK 8u: concurrentMarkSweepGeneration.cpp](https://github.com/openjdk/jdk8u/blob/jdk8u492-ga/hotspot/src/share/vm/gc_implementation/concurrentMarkSweep/concurrentMarkSweepGeneration.cpp)
2. [OpenJDK 8u: cardTableRS.cpp](https://github.com/openjdk/jdk8u/blob/jdk8u492-ga/hotspot/src/share/vm/memory/cardTableRS.cpp)
3. [OpenJDK 8u: cardTableModRefBS.cpp](https://github.com/openjdk/jdk8u/blob/jdk8u492-ga/hotspot/src/share/vm/memory/cardTableModRefBS.cpp)
4. [Java 8 CMS Collector Documentation](https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/cms.html)
5. [JEP 291: Deprecate the Concurrent Mark Sweep (CMS) Garbage Collector](https://openjdk.org/jeps/291)
6. [JEP 363: Remove the Concurrent Mark Sweep (CMS) Garbage Collector](https://openjdk.org/jeps/363)
7. [Bacon et al.: A Unified Theory of Garbage Collection](https://doi.org/10.1145/1028976.1029004)
