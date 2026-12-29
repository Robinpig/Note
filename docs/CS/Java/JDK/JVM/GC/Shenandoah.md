## Introduction

Shenandoah 是一个**基于 Region 的低暂停并发**垃圾回收器：标记用 SATB 快照，疏散在并发阶段完成，引用修复用 LRB（Load Reference Barrier）按需解析。它和 ZGC 一样把「暂停」与「堆大小、存活对象数量」解耦，但走的是另一条路线——**不改进指针，而是把转发地址编码进对象自己的 mark word**。

在 **JDK 25 LTS** 里，需要记住两条模式事实：

- `ShenandoahGCMode` 默认是 `satb`（单代）；`generational` 在 JDK 24 作为 JEP 404 实验性引入，**JDK 25 由 JEP 521 转正为 product feature**，默认仍不变
- 选择分代模式不再需要 `-XX:+UnlockExperimentalVMOptions`：

```shell
# 单代 SATB（默认）
java -XX:+UseShenandoahGC ...

# 分代模式（JDK 25 起无需 UnlockExperimentalVMOptions）
java -XX:+UseShenandoahGC -XX:ShenandoahGCMode=generational ...
```

Shenandoah 与 ZGC 的核心差异（JDK 25 口径）：

| 维度 | Shenandoah | ZGC |
| --- | --- | --- |
| 转发信息放哪 | **对象 mark word**（`ShenandoahForwarding`，无额外对象头 word） | 指针元数据位（`zpointer`） |
| 读屏障 | LRB：检查 `gc_state`/是否 forwarded，必要时解析或触发疏散 | 检查 load-good 掩码，必要时 remap / relocate + CAS 自愈 |
| 压缩指针 | 支持 CompressedOops（堆 < 32 GB 可受益） | 不支持 |
| per-object 开销 | JDK 25 无独立 Brooks pointer word | 无 |
| 并发标记 | SATB | 分代 ZGC 也采用 SATB 风格的写屏障标记 |
| 周期阶段 | Init Mark / Concurrent Mark / Final Mark / **Concurrent Evacuate** / **Concurrent Update Refs** / Final Update Refs | young/old 各自完成 mark、select、relocate |
| STW 暂停次数 | Init Mark、Final Mark、Final Update Refs（约 3 次；pacing/verify 时还有 Init Update Refs） | 每代 Mark Start / Mark End / Relocate Start |
| 默认模式 | JDK 25 默认 `satb` | JDK 25 只有分代 |

> [!WARNING]
> 旧文章里的「LRB 只要一条 `movptr`」「Shenandoah 每个对象多 8 字节 Brooks pointer」「Update References 合并在标记阶段」「有独立疏散写屏障」都已不适用于 JDK 25：转发在 mark word，引用更新是独立并发阶段，写屏障在 JDK 25 是 **SATB pre-barrier + 分代 card post-barrier**。

### Heap Layout

堆被切分为大小相等的 Region：

- **非分代（satb）**：Region 不区分 young/old，靠 SATB + LRB 完成一次并发回收
- **分代（generational）**：Region 有 `ShenandoahAffiliation`（`YOUNG_GENERATION` / `OLD_GENERATION` / `FREE`），由 `ShenandoahGenerationalHeap` 管理跨代引用与年龄统计
- Region 大小可动态确定：`ShenandoahMinRegionSize`（默认 256 KB）、`ShenandoahMaxRegionSize`（默认 32 MB）、`ShenandoahTargetNumRegions`（默认 2048）都是 EXPERIMENTAL 参数，需要 `-XX:+UnlockExperimentalVMOptions` 才能调
- 默认启发式 `adaptive`：已分配 Region 达到阈值触发并发周期，CSet 优先选择垃圾比例高的 Region

### Generational Transition Timeline

| 版本 | 变化 |
| --- | --- |
| JDK 12 | 实验特性（[JEP 189](https://openjdk.org/jeps/189)） |
| JDK 15 | 生产特性（[JEP 379](https://openjdk.org/jeps/379)），非分代默认 |
| JDK 24 | 分代模式实验性引入（[JEP 404](https://openjdk.org/jeps/404)，需 `UnlockExperimentalVMOptions`） |
| **JDK 25（基线）** | 分代模式转为 product feature（[JEP 521](https://openjdk.org/jeps/521)），不再需要 unlock；**默认仍是 `satb`** |
| JDK 28 目标 | 分代成为默认（[JEP 535](https://openjdk.org/jeps/535)，Targeted） |

### GC Cycle Phases

JDK 25 的并发周期把「标记」「疏散」「引用更新」拆成独立阶段：

```
Init Mark (STW)           根集扫描 + 激活 SATB 写屏障 + 初步记录修改
  │
Concurrent Mark            并发 SR 根/ remembered set / 对象图遍历（SATB 队列持续排空）
  │
Final Mark (STW)           排空 SATB、处理弱引用/软引用/虚引用、敲定 CSet
  │
Concurrent Evacuate        拷贝 CSet 中存活对象到 to-region，CAS 安装 forwardee
  │
Concurrent Update Refs     并发遍历并更新根/对象图里的旧引用（独立阶段，不再塞进标记里）
  │
Final Update Refs (STW)    收尾引用更新（开启 Verify/Pacing 时前面还会有 Init Update Refs）
  │
Cleanup                    回收 CSet 的 Region，准备下一轮
```

![Shenandoah 一个并发周期：三个 STW 暂停与两段并发重定位收尾](./img/shenandoah-cycle-sketch.svg)

<p style="text-align: center;">图 1. Shenandoah 一个并发周期：三个 STW 暂停与两段并发重定位收尾：Init Mark / Final Mark / Final Update Refs 是 STW 暂停，中间依次是 Concurrent Mark、Concurrent Evacuate、Concurrent Update Refs；JDK 25 中引用更新是独立阶段</p>

## Knowledge Map

Shenandoah 拆成 5 篇子册，建议按 **BrooksPointer → Barriers → ConcurrentMarking → Evacuation → Generational** 顺序阅读：先理解转发指针与内存布局，再看三类屏障、标记、疏散与引用更新，最后是分代模式。

### Brooks Pointer

**转发指针在 JDK 25 中如何编码进 mark word、CAS 安装 forwardee、为什么不再有独立 object word。**

- `ShenandoahForwarding::get_forwardee` / `is_forwarded` / `try_update_forwardee`
- `markWord::encode_pointer_as_mark` 与 `cas_set_mark` 竞争
- LRB 读到 forwarded 对象时返回新地址，并原子更新读到的字段
- 历史名称「Brooks pointer」与当前实现的差异

👉 [**跳转 → Shenandoah/BrooksPointer.md**](/docs/CS/Java/JDK/JVM/GC/Shenandoah/BrooksPointer.md)

### Barriers

**JDK 25 实际存在的三类屏障：LRB、SATB pre-barrier、分代 card post-barrier；不存在独立的疏散写屏障。**

- LRB 汇编：`testb(gc_state, HAS_FORWARDED)` 快速路径 + runtime slow path
- `load_reference_barrier_mutator`：发现对象在 CSet 且未转发时主动触发 `evacuate_object`
- SATB pre-barrier：写前把旧值 `enqueue` 进 SATB 队列
- 分代 card barrier：只在 old→young 写入时置脏卡
- 与 ZGC load/store/mark 屏障体系对比

👉 [**跳转 → Shenandoah/Barriers.md**](/docs/CS/Java/JDK/JVM/GC/Shenandoah/Barriers.md)

### Concurrent Marking

**SATB 标记的完整阶段：根扫描、SATB 队列、Final Mark 的弱引用处理、Immediate Garbage Region。**

- `ShenandoahConcurrentGC::collect` 的阶段编排
- 三色抽象与 marking bitmap、`ShenandoahMarkBitMap`
- 并发标记期间的 `entry_mark_roots` / `entry_mark` / SATB 队列
- Final Mark：排空队列、处理 weak/soft/phantom、确定 CSet
- Immediate Garbage Region 在 Final Mark 阶段的回收

👉 [**跳转 → Shenandoah/ConcurrentMarking.md**](/docs/CS/Java/JDK/JVM/GC/Shenandoah/ConcurrentMarking.md)

### Evacuation

**CSet 选择、并发疏散与 mark word 转发、mutator 触发的按需疏散、Degenerated / Full GC。**

- CSet 选择与 `ShenandoahEvacReserve` / `ShenandoahEvacWaste`
- `try_evacuate_object`：拷贝 → 发布前处理 → `try_update_forwardee` → 失败回退
- OOM during evacuation 协议与 `ShenandoahEvacOOMScope`
- 并发 Update Refs 与 Final Update Refs 收尾
- Degenerated GC（STW 续跑当前阶段）与 Full GC

👉 [**跳转 → Shenandoah/Evacuation.md**](/docs/CS/Java/JDK/JVM/GC/Shenandoah/Evacuation.md)

### Generational Shenandoah

**JEP 521（JDK 25 product）分代模式：Region affiliation、young/old 两代、card table、年龄普查与收集类型。**

- `ShenandoahGCMode=generational` 的启用方式与参数门槛
- `ShenandoahGenerationType`：NON_GEN / GLOBAL / YOUNG / OLD
- 对象从 young 晋升到 old 的年龄策略（`ShenandoahAgeCensus` / tenuring）
- old→young 卡表记录与并发 RSet 扫描
- young / mixed evacuations / global 周期与 ZGC Generational 对比

👉 [**跳转 → Shenandoah/Generational.md**](/docs/CS/Java/JDK/JVM/GC/Shenandoah/Generational.md)

## Pros, Cons and Fitness

| 维度 | 说明 |
| --- | --- |
| 主要优势 | 暂停与堆大小基本解耦；支持 CompressedOops（32 GB 以下堆比 ZGC 省内存）；JDK 25 无独立 Brooks pointer word；generation 模式已转正 |
| 主要缺点 | LRB 在每次引用加载上都有 `gc_state` 检查与转发解析开销；并发疏散和引用更新消耗 CPU；吞吐通常低于 G1 |
| 最佳场景 | 大堆且要求稳定低延迟，同时希望保留 CompressedOops；或希望从 G1 平滑切换到低延迟收集器 |
| 关键限制 | 默认不是 GC 选项，需要 `-XX:+UseShenandoahGC`；JDK 25 默认仍是单代 `satb`，分代模式要显式 `ShenandoahGCMode=generational` |
| 启用方式 | `-XX:+UseShenandoahGC`；分代加 `-XX:ShenandoahGCMode=generational`（JDK 25 起无需 unlock） |

## Links

- [Garbage Collection](/docs/CS/Java/JDK/JVM/GC/GC.md)
- [ZGC（同为低延迟 GC，对比屏障体系）](/docs/CS/Java/JDK/JVM/GC/ZGC.md)
- [Card Table（分代模式 RSet 的基础）](/docs/CS/Java/JDK/JVM/GC/CardTable.md)
- [TLAB](/docs/CS/Java/JDK/JVM/TLAB.md)

## References

1. [Shenandoah Proposal PDF (OpenJDK)](https://mail.openjdk.org/pipermail/hotspot-gc-dev/attachments/20160513/cde124dd/ShenandoahProposal.pdf) — Shenandoah 原始设计论文
2. [PPPJ 2016: Shenandoah](https://tech-notes.accel.dk/programming/java/java12/docs/PPPJ2016.pdf) — concurrent compacting GC 学术论文
3. [JEP 189: Shenandoah (Experimental)](https://openjdk.org/jeps/189)
4. [JEP 379: Shenandoah (Production)](https://openjdk.org/jeps/379)
5. [JEP 404: Generational Shenandoah (Experimental)](https://openjdk.org/jeps/404)
6. [JEP 521: Generational Shenandoah (Product)](https://openjdk.org/jeps/521)
7. [JEP 535: Shenandoah GC: Generational Mode by Default](https://openjdk.org/jeps/535)
8. [Shenandoah source: shenandoahForwarding.inline.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shenandoah/shenandoahForwarding.inline.hpp)
9. [Shenandoah source: shenandoahConcurrentGC.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shenandoah/shenandoahConcurrentGC.cpp)