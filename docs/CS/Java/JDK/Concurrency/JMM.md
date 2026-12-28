## Introduction

Java 内存模型（Java Memory Model，JMM）是 **JLS 第 17 章**定义的一套抽象执行合法性规则，不是某款 CPU、某个 JVM 实现的缓存协议，也不是 HotSpot 的源码模块。它回答三个问题：

1. 给定一段程序和它的一条执行轨迹（execution trace），这条轨迹是否合法？
2. 哪些同步动作会在动作之间建立 *happens-before*（先行发生）关系？
3. 在允许编译器、JIT 和处理器重排序的前提下，一次读操作可以观察到哪一次写操作的结果？

JLS 的原话是：**memory model 描述程序的可能行为；只要所有执行结果都能被内存模型预测，实现就可以自由地生成任意代码**，包括重排序和删除不必要的同步。因此 JMM 既是程序员的契约，也是编译器编写者和 JVM 实现的约束。

> 本文事实以 **JLS SE 25 第 17 章（Threads and Locks）**为规范基线，并以 **JDK 25（`jdk-25.0.5-ga`）HotSpot 源码**说明「规范如何落地到实现」。规范与实现必须分开看：JLS 规定必须满足什么，HotSpot 的 `OrderAccess`、`MO_*` 装饰器、C2 `MemBar*` 节点只是其中一种满足方式。

旧页面中有几个需要纠正或补全的点：

- 原文把「Memory Barriers」写成空章节，并混入 MESI、NUMA、总线嗅探等硬件实现细节；这些属于**缓存一致性（cache coherence）**，与 JMM 的**内存一致性/顺序性（memory consistency）**是正交概念。
- 原文称 `happens-before consistency` 是「完整校验」，实际上 JLS 17.4.8 明确说它**必要但不充分**，还必须满足因果性（causality）要求，否则允许「凭空出现」的值。
- 原文的 `FutureTask` 搭便车示例描述的是早期基于 AQS 的版本；JDK 25 的 `FutureTask` 已改为 `VarHandle` + `Treiber stack`，但「用状态字段的发布/读取保护非 volatile 的 `outcome`」这一搭便车思路仍然成立。
- 原文引用的是 JLS 8 链接和旧译文，本文统一到 JLS SE 25 与 JDK 25。

## Mental Model

### What the Memory Model Specifies

先澄清三个容易混为一谈的概念：

| 概念 | 关注点 | 典型机制 |
| --- | --- | --- |
| 缓存一致性 Cache Coherence | 多个核心的本地缓存对同一地址看到的值最终是否一致 | MESI、目录协议、总线嗅探 |
| 内存一致性 Memory Consistency | 多个地址上的读写允许以什么顺序被其他线程观察到 | JMM、TSO、ARM/POWER 弱内存模型 |
| 同步与可见性 Synchronization | 哪些动作之间建立 happens-before，保证一个线程的写对另一个线程可见 | 锁、volatile、`Thread.start/join`、并发库 |

现代主流 CPU 都是缓存一致的：如果一个核心写了某地址，另一个核心读取同一地址，硬件会通过缓存一致性协议保证最终读到新值（而不是永久读到旧缓存）。但**缓存一致不等于顺序一致**：CPU 和编译器仍然可以把不同地址上的读写重排，或者让一个读先执行、后一个写稍后才对其他核心可见。JMM 要约束的正是后者。

因此，「volatile 会刷新 CPU 缓存」「总线嗅探导致总线风暴」这类说法不是 JMM 的规范语言。volatile 在 JMM 中的核心效果是建立同步顺序与 happens-before，而不是逐条 cache line 执行 flush；HotSpot 在不同架构上把它映射成不同的内存屏障或带序指令。

### Variables, Actions, and Conflicting Accesses

JLS §17.4.1 把线程之间可以共享的内存称为 *shared memory* 或 *heap memory*。以下内容都算作共享变量（variable）：

- 实例字段（instance fields）；
- `static` 字段；
- 数组元素（array elements）。

局部变量、方法形参、异常处理器参数永远不会在线程间共享，因此不受 JMM 影响。对同一变量的两次访问（读或写）只要至少有一次是写，就称为**冲突访问（conflicting access）**。

线程间动作（inter-thread action）分为几类（JLS §17.4.2）：

- 普通读 / 普通写（non-volatile read / write）；
- **同步动作（synchronization actions）**：
  - volatile 读、volatile 写；
  - 监视器 lock、unlock；
  - 线程的合成首动作、合成尾动作；
  - 启动线程的动作、检测线程已终止的动作；
- 外部动作（external actions）：结果依赖外部环境、可被外部观察的动作，例如 I/O；
- 线程发散动作（thread divergence actions）：只由「无限循环且不执行任何内存/同步/外部动作」的线程执行，用来建模线程可能让其他线程永远无法推进。

每个动作可表示为四元组 `<t, k, v, u>`：线程、动作种类、涉及的变量或监视器、唯一标识。外部动作的元组还包含外部结果。规范只关心这些线程间动作；局部算术等线程内动作由 *intra-thread semantics*（单线程语义）负责。

### Execution Tuple

JLS §17.4.6 把一次执行描述为：

```
E = <P, A, po, so, W, V, sw, hb>
```

| 分量 | 含义 |
| --- | --- |
| `P` | 程序 |
| `A` | 本次执行中的动作集合 |
| `po` | program order：每个线程内所有动作的全序，反映单线程语义决定的执行顺序 |
| `so` | synchronization order：所有同步动作上的全序，且在每个线程内与 `po` 一致 |
| `W` | write-seen 函数：每个读 `r` 映射到它观察到的写 `W(r)` |
| `V` | value-written 函数：每个写 `w` 映射到它写入的值 `V(w)` |
| `sw` | synchronizes-with：同步动作之间的偏序 |
| `hb` | happens-before：动作之间的偏序，由 `po` 与 `sw` 的传递闭包确定 |

`sw` 与 `hb` 并不是独立选择的，而是由其他分量和良构执行（well-formed execution）规则唯一决定。JLS §17.4.7 只考虑良构执行，它必须满足：

1. **同变量**：每个读看到的写写的是同一个变量；volatile 读只能看到 volatile 写；
2. **偏序**：`hb` 是合法偏序（自反、传递、反对称）；
3. **线程内一致**：每个线程的动作与它在单线程下按 `po` 执行的结果一致，其中每个读使用 `W(r)` 写入的值；
4. **happens-before 一致**：对每个读 `r`，不存在 `hb(r, W(r))`，也不存在中间写 `w` 使 `hb(W(r), w)` 且 `hb(w, r)`；
5. **同步顺序一致**：对每个 volatile 读 `r`，不存在 `so(r, W(r))`，也不存在写 `w` 使 `so(W(r), w)` 且 `so(w, r)`——也就是 volatile 读必须看到同步顺序中位于它之前的最近一次写（包括默认写）。

![JMM 执行模型](./img/jmm-execution-model-sketch.svg)
<p style="text-align: center;">图 1. JMM 的执行元组与合法性检查：程序产生动作集合 A，线程内形成 po，同步动作再形成同步顺序 so；W 决定每次读看到哪个写，最终由良构规则、happens-before 一致性与因果性共同判定执行是否合法。</p>

注意 `po` 不是硬件实际执行时间顺序，而是「如果只看这个线程、按单线程语义执行，这些动作会按什么顺序出现」。编译器、JIT、CPU 可以在不改变单线程可观察结果的前提下重排动作；JMM 关心的是重排后的执行是否仍存在合法的 `W` 和 `V`。

## Program Order and Synchronization Order

### Program Order

对每个线程 `t`，`po` 是该线程所有线程间动作的全序，反映单线程语义。它有几个重要性质：

- 同线程动作天然按 `po` 排序，这是 happens-before 的第一条来源；
- `po` 不保证跨越 `synchronized`、`volatile` 以外的动作不被编译器重排；只要重排后的执行仍符合 JMM 的可观察行为，编译器可以这样做；
- `po` 与 `so` 在同一线程内必须一致：线程执行同步动作的顺序不能和它的同步顺序矛盾。

### Synchronization Actions and Synchronization Order

JLS §17.4.4 定义：**每次执行都有一个 synchronization order（同步顺序），它是本次执行所有同步动作的全序**。对每个线程 `t`，`t` 的同步动作在 `so` 中的顺序必须与 `t` 的 `po` 一致。

同步顺序导出 `synchronizes-with`（同步于）关系，规则的起点是 *release*，终点是 *acquire*：

| # | synchronizes-with 规则 |
| --- | --- |
| 1 | 对监视器 `m` 的 unlock synchronizes-with 其后对 `m` 的所有 lock（「其后」按 `so` 定义） |
| 2 | 对 volatile 变量 `v` 的写 synchronizes-with 其后任意线程对 `v` 的所有读 |
| 3 | 启动线程的动作 synchronizes-with 被启动线程的首个动作 |
| 4 | 对每个变量写入默认值（`0`/`false`/`null`）synchronizes-with 每个线程的首个动作 |
| 5 | 线程 `T1` 的最后动作 synchronizes-with 另一线程 `T2` 中检测到 `T1` 已终止的任意动作（如 `T1.join()` 成功返回或 `T1.isAlive()` 返回 `false`） |
| 6 | 若 `T1` 中断 `T2`，该中断 synchronizes-with 任意线程（包括 `T2`）判定 `T2` 已被中断的时点（抛 `InterruptedException`、`Thread.interrupted` 或 `isInterrupted`） |

第 4 条看起来抽象：从概念上讲，每个对象在程序开始时就已经以默认初始值创建，因此默认写的同步边先于线程的首个动作。`Object.wait()` 的锁释放/重新获取、`Thread.start()` 的启动动作、`Thread.join()` 的终止检测，都是这条规则的具体来源。

### Synchronization Order vs Program Order

- `po` 是**每个线程各自的全序**，不同线程之间没有天然的 `po` 边；
- `so` 是**所有同步动作的全序**，它把不同线程的锁、volatile 读写等动作放进同一个顺序里；
- `sw` 只从某些同步动作对导出，不是所有 `so` 相邻动作之间都有 `sw`；
- `hb` 是 `po` 与 `sw` 的传递闭包，是偏序，不是全序；
- 没有 `so` 关系的普通读写之间，可能根本没有 `hb` 关系，也可能通过锁或 volatile 的传递得到 `hb`。

## Happens-Before

### Definition and Rules

两个动作 `x`、`y` 之间存在 happens-before 关系记为 `hb(x, y)`，含义是：`x` 可见并且在 `y` 之前发生。JLS §17.4.5 的规则可以合并成：

1. **程序顺序规则**：同一线程中 `x` 在 `po` 中先于 `y`，则 `hb(x, y)`；
2. **监视器锁规则**：对监视器的 unlock happens-before 其后对同一监视器的每次 lock；
3. **volatile 规则**：对 volatile 字段的写 happens-before 其后对该字段的每次读；
4. **线程启动规则**：`Thread.start()` happens-before 被启动线程中的任何动作；
5. **线程终止规则**：线程中的所有动作 happen-before 其他线程成功从该线程 `join()` 返回，或通过 `isAlive()` 返回 `false` 检测到终止；
6. **中断规则**：`interrupt()` happens-before 被中断线程检测到中断；
7. **终结器规则**：对象构造函数的结束 happens-before 该对象 finalizer 的开始；
8. **默认初始化规则**：任意对象的默认初始化 happens-before 程序中其他所有动作（默认写本身除外）；
9. **传递性**：`hb(x, y)` 且 `hb(y, z)`，则 `hb(x, z)`。

工程上还会用到很多由库规范提供的扩展规则：

- `ReentrantLock`、`Semaphore`、`CountDownLatch` 等同步器的释放动作 happens-before 对应获取动作；
- 并发集合的插入 happens-before 另一线程读取/删除该元素；
- 向 `Executor` 提交任务 happens-before 任务开始执行；
- `Future.get()` 成功返回 happens-before 对应的结果可见；
- `CyclicBarrier` 的到达与屏障动作、`Phaser` 的阶段推进都有相应的 happens-before 保证；
- `Exchanger` 每对成功交换的线程，各自 `exchange()` 之前的动作 happens-before 对方 `exchange()` 之后的动作。

这些规则不是 JLS 第 17 章逐条列出的底层同步动作，而是各并发类 Javadoc 对其内部同步机制导出的保证；实现可以用锁、CAS、volatile、`VarHandle` 等任意方式满足它们。

### What Happens-Before Does and Does Not Promise

`hb(x, y)` 不意味着实现必须按 `x` 然后 `y` 的真实时间顺序执行。JLS 明确说明：

> 若两个动作之间存在 happens-before 关系，并不意味着它们必须在实现中按这个顺序发生；只要重排产生的结果与某个合法执行一致，这种重排就不违法。

例如，一个线程构造对象时对各字段的默认写不必真的在「该线程开始」之前发生，只要没有任何读观察到这一事实即可。更具体地说，若动作 `x`、`y` 与另一组动作不共享 happens-before 关系，它们相对于那组动作仍可能表现为乱序。

因此，正确的心智模型是：**happens-before 是约束读能看到哪些写的偏序，而不是「所有操作按时间排成一条线」的承诺**。`hb` 的作用是：

- 定义哪些冲突访问之间存在顺序，从而定义数据竞争；
- 在正确同步的前提下，排除违反 `hb` 的可见性结果；
- 让程序员可以通过 `po` + `sw` + 传递性推理，而不用直接推理每一种 CPU 重排。

### Data Races and Correct Synchronization

JLS §17.4.5 的定义：

- 当一个程序包含两个**未被 happens-before 定序的冲突访问**时，称程序包含 *data race*（数据竞争）；
- 当且仅当程序的所有**顺序一致执行（sequentially consistent executions）**都不含数据竞争时，称程序是 *correctly synchronized*（正确同步的）；
- 若程序正确同步，则程序的所有执行看上去都是顺序一致的。

这里有两个容易混淆的地方：

1. 「没有数据竞争」通常指某一条具体执行中没有未定序的冲突访问；「correctly synchronized」是对程序所有 SC 执行的量化判断。一个程序可能在 SC 执行下没有竞争，但在弱内存模型下通过重排产生竞争行为。
2. 正确同步是**避免重排序反直觉行为**的充分条件，不是程序业务正确的充分条件。一个正确同步的程序仍然可能算错金额、死锁或违反业务不变量；它只是保证并发语义看起来像顺序一致执行。

JLS 还指出：数组长度读取、受检类型转换、虚方法调用等非线程间动作的语义**不直接受数据竞争影响**。因此数据竞争不会导致「数组返回错误长度」这类类型安全层面的破坏——类型安全、对象布局等由 JVM 规范单独保证，与 JMM 的可见性/有序性问题分开。

### Allowed to Observe

对变量 `v` 的读 `r` 来说，写 `w` 是「允许被 `r` 观察到」的，当且仅当在执行轨迹的 `hb` 偏序中：

- `r` 不在 `w` 之前（不存在 `hb(r, w)`）；并且
- 不存在中间写 `w'` 满足 `hb(w, w')` 且 `hb(w', r)`。

直观地说：只要没有 happens-before 关系阻止，读就可能看到这个写。但注意这只是**允许**，不是「读必须看到最近的写」。一个读具体看到哪个写，还要同时满足良构性、同步顺序一致性和因果性。

### Message Passing Example

最典型的 happens-before 推理是发布/订阅：

```java
class Publisher {
    int data;                    // 非 volatile
    volatile boolean ready;      // volatile 发布标志

    void publish() {
        data = 42;               // A: 普通写
        ready = true;            // B: volatile 写
    }

    void consume() {
        if (ready) {             // C: volatile 读
            System.out.println(data); // D: 普通读
        }
    }
}
```

若线程 T2 在 `consume()` 中读到 `ready == true`，则：

- 同一线程内：`hb(data = 42, ready = true)`（`A po B`），`hb(ready 读, data 读)`（`C po D`）；
- volatile 规则：`hb(ready = true, ready 读)`（`B sw C`）；
- 传递性：`hb(data = 42, data 读)`（`A hb B hb C hb D`）。

于是 `data` 的读不能再看到默认值 `0` 或更早的写（若 `data = 42` 是 `hb` 之前唯一写入）。这就是 volatile 的「发布」能力：**volatile 只保护它自己那次读写，但通过 `po + sw` 把之前所有普通写一并发布出去**。

反过来，如果 `ready` 不是 volatile，两个线程对 `data` 的写和读、对 `ready` 的写和读都没有 `hb` 边，读可能看到旧值，也可能出现 Table 17.4-A 那种重排结果；这就是数据竞争。

![happens-before 关系与数据竞争](./img/jmm-happens-before-graph-sketch.svg)
<p style="text-align: center;">图 2. happens-before 图：每个线程内部的 po 边、volatile 写/读或解锁/加锁产生的 sw 边，经过传递闭包得到 hb 边；没有 hb 边连接的冲突访问构成数据竞争，正确同步程序的所有执行都表现得像顺序一致。</p>

## Causality and Happens-Before Consistency

### Why Happens-Before Consistency Is Not Enough

JLS §17.4.8 用 Table 17.4.8-A 说明：**happens-before consistency 是必要但不充分的**。考虑：

| Thread 1 | Thread 2 |
| --- | --- |
| `r1 = x;` | `r2 = y;` |
| `if (r1 != 0) y = 1;` | `if (r2 != 0) x = 1;` |

初始 `x == y == 0`。如果只看 happens-before 一致性，下面这条执行似乎合法：

- T1 的读 `r1` 看到 T2 中 `x = 1`，得到 `1`，于是 T1 写 `y = 1`；
- T2 的读 `r2` 看到 T1 中 `y = 1`，得到 `1`，于是 T2 写 `x = 1`；
- 两个读都没有被 `hb` 禁止看到对应的写，因为两个线程之间没有同步边。

这会让两个读都读到 `1`，但没有任何「第一个原因」：写是被读触发的，读又依赖另一个写。这就是 *out-of-thin-air*（无中生有）值。JLS 用**因果性要求（causality requirements）**排除这种循环论证。

值得注意的是，JLS 在这个例子里明确说：**这段程序是 correctly synchronized 的**——因为如果在顺序一致的方式下执行，第一个读只能看到初始值 `0`，所以不会有写发生，所有 SC 执行都没有数据竞争；于是按定义它是正确同步的，所有实际执行都必须看起来顺序一致，不能出现 `r1 == r2 == 1`。这说明「correctly synchronized」的定义是围绕 SC 执行量化的，初学者容易误以为「没有同步动作 = 不正确同步」。

### Commit Sets

JLS §17.4.8 的因果性形式化用「提交动作集合」描述：

- 存在动作集合序列 `C0, C1, ...`，其中 `C0 = ∅`，`Ci` 是 `Ci+1` 的真子集，且所有 `Ci` 的并集等于本次执行的动作集合 `A`；
- 对每个 `Ci`，存在一条良构执行 `Ei`（包含 `Ci` 中的动作），并且在 `Ci` 上，`Ei` 与最终执行 `E` 的 `hb`、`so` 关系一致；
- `Ci` 中写动作写入的值与 `E` 一致；只有 `Ci-1` 中的读动作必须看到与 `E` 相同的写；
- 对 `Ci - Ci-1` 中新提交的读，必须看到 `Ci-1` 中的写（在 `Ei` 与 `E` 中都是如此），不允许「新提交的读依赖自己这一轮才刚提交的写」；
- 若某条足够的 `sw` 边在 `Ci` 中已经把一个 release-acquire 对放在被提交动作之前，则后续所有 `Ej` 必须保留这条边；
- 若提交了动作 `y`，所有 happens-before `y` 的外部动作也必须被提交。

这套规则读起来绕，但核心直觉只有一个：**每个新提交的动作，必须能由已经提交的历史动作解释**。因此不能出现「读取一个新的写 `x = 1`，再用它触发 `y = 1`，而这个 `x = 1` 又依赖 `y = 1`」的闭环。最终执行必须能从一个空集合开始，一步步构造出所有动作。

### Synchronization-Order Consistency for Volatile

因果性之外，volatile 读还要满足同步顺序一致性：对 volatile 读 `r`，它看到的写 `W(r)` 必须是同步顺序 `so` 中位于 `r` 之前**最近**的对同一变量的写。等价地，JLS §17.4.7 第 5 条要求：

- 不存在 `so(r, W(r))`（`r` 在写之前）；
- 不存在对同一变量的写 `w` 满足 `so(W(r), w)` 且 `so(w, r)`（`w` 夹在 `W(r)` 和 `r` 之间）。

注意这个规则只对 volatile 读生效；普通读不进入同步顺序，它只需要满足 happens-before 一致性和因果性。这也是为什么「volatile 读总能看到最新值」这句话要加限定：**最新**是相对于同步顺序中它之前的最近一次写，不是相对于墙上时钟的某个全局最新。

## Volatile and Synchronization Semantics

### Volatile Fields

JLS §17.4.4 把 volatile 读、写归为同步动作，并规定 volatile 写 synchronizes-with 其后对同一变量的所有读。由此得到：

- **可见性**：写 `v` 之前的普通写，在 `hb` 上先于读 `v`，因此读 `v` 之后的普通读能看到这些写；
- **有序性**：volatile 读/写前后有动作顺序约束，不能随意与相邻普通访问重排到违反 `hb` 的位置；
- **原子性**：volatile 读和写本身是原子的；`volatile long` / `volatile double` 也保证 64 位原子性（见 JLS §17.7）；
- **同步顺序**：所有 volatile 读/写在 `so` 中有全序，并且单个 volatile 读看到 `so` 中最近的前驱写。

volatile **不提供**：

- **互斥性**：`count++` 仍然由「读、加、写」三个动作组成，两个线程可以交错，仍会丢更新；
- **复合原子性**：`if (flag) { ... }` 中的判断和后续操作不是原子的；多个 volatile 变量的组合不变量也不能靠单个变量保证；
- **对象内部状态的自动保护**：volatile 引用发布对象后，读线程能看到发布前该对象的写入（通过 `hb`），但如果对象在发布后又被其他线程无同步地修改，仍然会产生新的数据竞争。

还有两个规范层面的细节：

- 字段声明为 `volatile` 时，普通字节码 `getfield`/`putfield` 带有 volatile 访问标志，JVM 必须按 volatile 语义执行；
- 通过 `VarHandle` 访问时，内存语义由所选访问模式决定（`get`/`set` 是 plain，`getVolatile`/`setVolatile` 才是 volatile 语义），不能因为字段本身声明为 `volatile` 就假定 `VarHandle.get` 也带 volatile 语义。详见 [VarHandle](/docs/CS/Java/JDK/Concurrency/VarHandle.md)。

### Monitors and Locks

`synchronized` 的监视器规则是 JMM 最基础的同步来源：

- 进入 `synchronized` 块/方法对应 lock，退出对应 unlock；
- 对监视器 `m` 的 unlock happens-before 其后对 `m` 的每次 lock；
- 同一时刻只能有一个线程持有 `m`，因此临界区形成互斥；
- `Object.wait()` 会释放监视器并在返回前重新获取，其关联的 lock/unlock 动作按同样规则进入 `hb`；
- `Object.notify()` / `notifyAll()` 只负责唤醒，不释放锁；被唤醒线程必须重新竞争监视器，因此等待条件必须放在循环里检查。

JLS 只形式化内置监视器；`ReentrantLock`、`Semaphore`、`CountDownLatch` 等 `java.util.concurrent` 同步器的 happens-before 保证来自它们各自规范与实现。HotSpot 在 C2 中把 monitor 进入/退出显式建模为 `Op_MemBarAcquireLock` / `Op_MemBarReleaseLock`（见后文源码映射），与 JLS 的 unlock→lock 规则对应。

### Thread Lifecycle and Interrupts

JLS 规定的线程生命周期同步边：

- `start()` synchronizes-with 被启动线程的首个动作；
- 被启动线程的所有动作 happens-before 其他线程从 `join()` 成功返回，或通过 `isAlive()` 返回 `false` 检测到终止；
- `interrupt()` synchronizes-with 被中断线程（或其他线程）检测到中断的时点；
- 默认初始化 synchronizes-with 每个线程首动作。

注意这些保证的范围：

- `start()` 只保证启动线程在 `start()` 之前的动作对新线程可见；它不保证新线程一定先于调用线程的后续动作执行；
- `join()` 只提供终止检测的可见性，不负责取消或超时语义；
- `interrupt()` 只提供中断状态/异常的可见性，**不保证被中断线程会立刻停止**，也不保证 `InterruptedException` 一定被抛出；
- 线程对象自身的字段访问仍然需要遵守普通共享变量规则，除非使用了同步。

### Library-Level Happens-Before

JLS §17.4.5 的注释和 `java.util.concurrent` 包的规范把 happens-before 扩展到常用并发库：

- `Executor`：向 `Executor` 提交 `Runnable`/`Callable` 之前的动作 happens-before 任务开始执行；
- `Future`：异步计算的动作 happens-before 另一线程从 `Future.get()` 成功返回；
- 并发集合：将元素放入集合 happens-before 另一线程从该集合读取/移除该元素；
- `Lock` / `Semaphore` / `CountDownLatch`：释放动作 happens-before 对应的获取动作；
- `CyclicBarrier`：各方到达屏障的动作 happens-before 屏障动作，屏障动作 happens-before 各方从 `await()` 返回；
- `Phaser`：到达动作 happens-before 阶段推进与根 phaser 的 `onAdvance`，阶段推进 happens-before 等待线程从 `awaitAdvance` / `arriveAndAwaitAdvance` 返回；
- `Exchanger`：成功交换的一对线程，各自 `exchange()` 之前的动作 happens-before 对方 `exchange()` 之后的动作。

这些库级规则让业务代码不必直接操作 `Unsafe` 或裸 `volatile`，但底层仍然必须由 JMM 的同步边实现；这也是后文「搭便车」出现的地方：库可以复用一个已有的 `hb` 边来发布额外数据，而不必为每个字段单独加同步。

### Piggybacking Case Study: FutureTask in JDK 25

「搭便车」（piggybacking）指复用一个因为其他原因已经存在的 happens-before 边，来保证另一份数据的可见性。旧版 `FutureTask` 基于 AQS，`tryReleaseShared` 写 volatile 状态、`tryAcquireShared` 读状态，借此保护计算结果。

但 **JDK 25 的 `FutureTask` 已经不再依赖 AQS**。其源码注释写得很清楚：

```java
/*
 * Revision notes: This differs from previous versions of this
 * class that relied on AbstractQueuedSynchronizer, mainly to
 * avoid surprising users about retaining interrupt status during
 * cancellation races. Sync control in the current design relies
 * on a "state" field updated via CAS to track completion, along
 * with a simple Treiber stack to hold waiting threads.
 */
private volatile int state;
private Object outcome; // non-volatile, protected by state reads/writes
```

完成路径与读取路径：

```java
protected void set(V v) {
    if (STATE.compareAndSet(this, NEW, COMPLETING)) {
        outcome = v;
        STATE.setRelease(this, NORMAL); // final state
        finishCompletion();
    }
}

public V get() throws InterruptedException, ExecutionException {
    int s = state;                 // volatile 读
    if (s <= COMPLETING)
        s = awaitDone(false, 0L);
    return report(s);
}

private V report(int s) throws ExecutionException {
    Object x = outcome;            // 普通读，由 state 的发布/读取保护
    ...
}
```

这里仍然是搭便车：

- `outcome` 不是 `volatile`，写入它之前先通过 `STATE.compareAndSet(NEW, COMPLETING)` 抢到完成权；
- 写入 `outcome` 之后，用 `STATE.setRelease(this, NORMAL/EXCEPTIONAL)` 做 release 发布；
- 读线程先读 `volatile` 的 `state`，看到完成状态后才读 `outcome`。

与旧 AQS 版本的差别在于：现在完成状态用 `VarHandle` CAS/release 写和 Treiber stack 等待，而不是 AQS 的 `tryReleaseShared`/`tryAcquireShared`；但「状态字段的读/写为 `outcome` 提供 happens-before 保护」的模式没有变。分析 JDK 库的并发代码时，不能停留在旧版本的实现笔记上。

## Final Fields

### Freeze Action and Guarantee

JLS §17.5 给了 `final` 字段一套额外的语义，使得**正确构造的不可变对象可以安全地跨线程发布，即使发布引用本身存在数据竞争**。

核心定义：

- 对对象 `o` 和设置 `final` 字段 `f` 的构造函数 `c`，当 `c` 退出（正常或异常）时，会有一个针对 `f` 的 **freeze 动作**；
- 如果构造函数 `c` 调用了另一个构造函数，而被调用构造函数设置了 `final` 字段，则 freeze 发生在**被调用构造函数**退出时；
- 一个对象在构造函数结束后称为 **completely initialized**（完全初始化）；
- 若一个线程只能在对象完全初始化之后看到它的引用，则保证看到该对象所有 `final` 字段的正确初始化值；
- 它还保证看到 `final` 字段所引用的对象/数组「至少与 `final` 字段一样新」的版本（但不代表这些对象之后不会被继续修改）。

最经典的例子（JLS §17.5 Example 17.5-1）：

```java
class FinalFieldExample {
    final int x;
    int y;

    static FinalFieldExample f;

    FinalFieldExample() {
        x = 3;
        y = 4;
    }

    static void writer() {
        f = new FinalFieldExample();
    }

    static void reader() {
        if (f != null) {
            int i = f.x;   // 保证看到 3
            int j = f.y;   // 可能看到 0
        }
    }
}
```

`writer` 在构造函数结束后才把引用写入 `f`，因此 `reader` 看到 `f != null` 时，`f.x` 保证是 `3`；`y` 不是 `final`，没有额外冻结语义，可能看到 `0`。

### Complete Initialization and this Escape

`final` 保证有一个关键前提：**对象的引用不能在构造函数完成之前泄露到其他线程**。否则另一个线程可能看到默认值，或在 freeze 之前读取 `final` 字段。

错误示例（典型 `this` 逃逸）：

```java
class Broken {
    final int id;

    Broken(int i) {
        new Thread(this::print).start();  // this 在构造完成前逃逸
        id = i;
    }

    void print() {
        System.out.println(id);           // 可能打印 0
    }
}
```

这里 `new Thread(...).start()` 使 `this` 在构造函数结束前被另一个线程看到；`start()` 只能保证启动前的动作对子线程可见，并不保证构造函数已经完成或 freeze 已经发生。正确做法是：

- 绝不在构造函数中把 `this` 发布到其他线程/静态字段/集合/事件总线；
- 若必须启动线程，等构造函数完成后再启动；
- 对复杂的不可变对象，考虑用静态工厂方法在构造完成后再发布。

JLS §17.5.2 还规定：在构造线程内部读取 `final` 字段，按普通的 happens-before 规则处理——在字段赋值之后读会看到赋值，之前读会看到默认值。这与跨线程的 freeze 语义不同。

### Subsequent Modification and Final-Field-Safe Context

JLS §17.5.3 承认反序列化、反射等机制可能修改 `final` 字段：

- 唯一有合理语义的模式是：对象先构造完成且未被其他线程看到，再通过反射/反序列化更新所有 `final` 字段，更新全部完成后再发布；每次修改后也会发生 freeze；
- 如果 `final` 字段初始化为**常量表达式**，编译器可能把读取替换成编译期常量，后续反射修改不一定能被观察到；
- 编译器可以对 `final` 字段做激进优化，例如把 `a.x` 的读取与反射修改 `a.x` 的调用重排；`new A().f()` 这类代码可能返回 `-1`、`0` 或 `1`；
- 实现可以提供 *final-field-safe context*，把上下文内构造/读取的对象视为独立线程，以减少反射修改对 `final` 保证的影响（例如某些执行器/线程池实现会考虑这种上下文）。

`VarHandle` 对 `final` 字段的态度也体现了同一原则：普通 `Lookup.findVarHandle` 对 `final` 字段只生成只读句柄，写入模式抛 `UnsupportedOperationException`；`Unsafe`/反射属于受约束的低层手段，不应当用来破坏 `final` 的不可变语义。

![final 字段的冻结与发布](./img/jmm-final-fields-sketch.svg)
<p style="text-align: center;">图 3. final 字段从构造写入到 freeze、再到发布与读取的保证链：构造函数退出时的 freeze 动作把字段写入与后续通过引用读取连接起来；this 提前逃逸会绕过这条保证链，非 final 字段也不享受冻结。</p>

## Word Tearing and 64-bit Atomicity

### Word Tearing

JLS §17.6 *Word Tearing* 规定：**每个字段和每个数组元素都是彼此独立的**；对一个字段/元素的更新不能与对相邻字段/元素的读取或更新相互干扰。

一个直观例子：两个线程分别更新 `byte[]` 的相邻元素 `counts[0]` 和 `counts[1]`，即使处理器没有单字节写指令，JVM 也不能用「读取整个 word → 修改其中一字节 → 写回整个 word」的方式实现单字节更新，否则另一个线程对相邻字节的更新会被覆盖。这种问题称为 **word tearing**。

因此：

- 相邻 `byte` 数组元素由不同线程分别写入时，不需要额外同步就必须保持彼此独立；
- 字段/数组元素不会被其他字段的写「撕裂」；
- 但 **`long` / `double` 的单个变量**是例外，见下一节。word tearing 讨论的是「不同变量之间不能互相覆盖」，而 64 位原子性讨论的是「同一个 64 位变量的读写能否被拆成两半」。

### Non-Atomic double and long

JLS §17.7 规定：对 **非 volatile** 的 `long` / `double` 的单次写，在 JMM 中可以视为两个 32 位半写；因此一个线程可能看到「第一个 32 位来自某次写、第二个 32 位来自另一次写」的混合值。具体来说：

- **volatile** 的 `long` / `double` 读写永远是原子的；
- **引用**读写永远是原子的（无论实现是 32 位还是 64 位）；
- 非 volatile 的 `long` / `double` 实现可以选择原子写，也可以拆成两半；JVM 规范鼓励尽量不拆，但允许拆；
- 对共享 64 位值，程序员应使用 `volatile`、锁、`AtomicLong` 或 `VarHandle` 原子模式来避免混合值。

需要区分：

- `long` 变量被声明为 `volatile`，则普通字节码 `getfield/putfield` 是原子 volatile 访问；
- 通过 `VarHandle` 访问时：`get`/`set` 是 plain，原子性只保证到「≤32 位基本类型与引用」；`getOpaque` 及以上模式对 64 位类型提供原子访问；`compareAndSet`、`getAndAdd` 等自然是原子读改写；
- `AtomicLong`、`LongAdder` 等类提供 64 位原子操作，但它们建立在 `Unsafe`/`VarHandle` 的原子访问之上，与 plain `long` 字段的可见性规则不是一回事。

## From Specification to HotSpot

这一节说明 JDK 25 HotSpot 如何把 JMM 概念映射到内部访问装饰器和屏障。再次强调：**这是实现策略，不是 JLS 的唯一实现方式**；不同架构、不同 GC 组合可能选择不同的屏障/指令。

### Access Decorators and C2 Mapping

HotSpot 在 `oops/accessDecorators.hpp` 中定义了五档内存序装饰器，并在注释里直接给出与 JMM 的对应关系：

```text
MO_UNORDERED is equivalent to JMM plain.
MO_RELAXED   is equivalent to JMM opaque.
MO_ACQUIRE   is equivalent to JMM acquire.
MO_RELEASE   is equivalent to JMM release.
MO_SEQ_CST   is equivalent to JMM volatile.
```

五档的语义摘要：

| HotSpot 装饰器 | 对应访问 | 保证 |
| --- | --- | --- |
| `MO_UNORDERED` | plain | 不保证原子/顺序；编译器和硬件可自由重排 |
| `MO_RELAXED` | opaque | 访问原子；编译器和硬件可能重排，但同一变量相干有序 |
| `MO_ACQUIRE` | acquire | 在 `MO_RELAXED` 之上，看到 release 写后，后续访问能看到 release 之前的访问 |
| `MO_RELEASE` | release | 在 `MO_RELAXED` 之上，之前的访问对观察到该 release 写的 acquire 读可见 |
| `MO_SEQ_CST` | volatile | 与其它 `MO_SEQ_CST` 访问保持全局观察顺序，前后访问不重排；拥有 acquire/release 的全部保证 |

C2 在编译字段访问时，把字段的 `volatile` 标志映射为 `MO_SEQ_CST` / `MO_UNORDERED`（`opto/parse3.cpp`）：

```cpp
bool is_vol = field->is_volatile();
DecoratorSet decorators = IN_HEAP;
decorators |= is_vol ? MO_SEQ_CST : MO_UNORDERED;
```

在编译 `Unsafe`/`VarHandle` 的内联访问时，C2 通过 `LibraryCallKit::mo_decorator_for_access_kind` 把访问种类映射为装饰器（`opto/library_call.cpp`）：

```cpp
DecoratorSet LibraryCallKit::mo_decorator_for_access_kind(AccessKind kind) {
  switch (kind) {
      case Relaxed:  return MO_UNORDERED;
      case Opaque:   return MO_RELAXED;
      case Acquire:  return MO_ACQUIRE;
      case Release:  return MO_RELEASE;
      case Volatile: return MO_SEQ_CST;
      default:       ShouldNotReachHere();
  }
}
```

`Relaxed` / `Opaque` / `Acquire` / `Release` / `Volatile` 的名字与 `VarHandle` 访问模式的语义一致；这里 C2 的 `Relaxed` 对应 JMM plain，而不是 Java `volatile` 的简单替代。

### RawAccessBarrier and OrderAccess

`RawAccessBarrier` 根据装饰器把 load/store 分派到具体的内存序原语（`oops/accessBackend.inline.hpp`）：

```cpp
// MO_SEQ_CST load
if (support_IRIW_for_not_multiple_copy_atomic_cpu) {
  OrderAccess::fence();
}
return Atomic::load_acquire(reinterpret_cast<const volatile T*>(addr));

// MO_ACQUIRE load
return Atomic::load_acquire(reinterpret_cast<const volatile T*>(addr));

// MO_RELAXED load
return Atomic::load(reinterpret_cast<const volatile T*>(addr));

// MO_SEQ_CST store
Atomic::release_store_fence(reinterpret_cast<volatile T*>(addr), value);

// MO_RELEASE store
Atomic::release_store(reinterpret_cast<volatile T*>(addr), value);

// MO_RELAXED store
Atomic::store(reinterpret_cast<volatile T*>(addr), value);
```

`OrderAccess` 是 HotSpot 对内存屏障的架构抽象（`runtime/orderAccess.hpp`），它定义了四类基本屏障：

- `LoadLoad`：保证前面的 load 在后面的 load 之前完成；
- `StoreStore`：保证前面的 store 对内存的效果在后面的 store 之前可见；
- `LoadStore`：保证前面的 load 在后面的 store 之前完成；
- `StoreLoad`：保证前面的 store 在后面的 load 之前完成；
- 以及 `acquire` / `release` / `fence` 三种组合操作。

不同架构的实现差异很大。以 JDK 25 源码为例：

- **x86（TSO）**：`loadload`、`storestore`、`loadstore`、`acquire`、`release` 只需要编译器屏障 `compiler_barrier()`（因为 x86 硬件已经保证除 StoreLoad 外的顺序）；`fence()` 用 `lock; addl $0, 0(%rsp)` 而非 `mfence`，源码注释说 `mfence is sometimes expensive`；
- **aarch64（弱内存模型）**：`acquire()` 用 `__atomic_thread_fence(__ATOMIC_ACQUIRE)`，`release()` 用 `__atomic_thread_fence(__ATOMIC_RELEASE)`，`fence()` 用 `__sync_synchronize()`，`loadload` / `loadstore` 退化为 `acquire()`，`storestore` 退化为 `release()`。

`OrderAccess` 头文件还专门解释了 acquire/release 的配对语义：release 写在某变量 `X` 之后、acquire 读在 `X` 之后，若 acquire 读观察到 release 写的值，则 release 之前的访问 happens-before acquire 之后的访问。这正是 JMM 中 volatile 写→读、以及 `VarHandle` 的 `setRelease`/`getAcquire` 所依赖的语义。注释同时提醒：**acquire/release 只成对使用才有意义**，不成对时应该使用更保守的 fence。

![内存屏障与访问模式映射](./img/jmm-memory-barriers-sketch.svg)
<p style="text-align: center;">图 4. 从 JMM 到 HotSpot：plain/opaque/acquire/release/volatile 映射到 MO_* 装饰器，再落到 RawAccessBarrier 的 Atomic 原语与 OrderAccess 屏障；x86 与 aarch64 对同一语义给出不同指令组合。</p>

### Volatile Field Access in C2

对于普通 Java 字段访问，JLS 的 volatile 规则通过字节码访问标志进入 C2：

- `getfield` / `putfield` 带 `ACC_VOLATILE` 时，`Parse::do_get_xxx` / `do_put_xxx` 构造 `MO_SEQ_CST` 装饰器；
- `RawAccessBarrier` 的 load 侧使用 `Atomic::load_acquire`，store 侧使用 `Atomic::release_store_fence`；
- 如果某平台不保证 IRIW（independent reads of independent writes）或存在多副本原子性限制，`MO_SEQ_CST` load 还会在 acquire 前补一个完整的 `OrderAccess::fence()`。

对于 `VarHandle`：

- `get` / `set`（plain）走 `MO_UNORDERED`；
- `getOpaque` / `setOpaque` 走 `MO_RELAXED`；
- `getAcquire` / `setRelease` 走 `MO_ACQUIRE` / `MO_RELEASE`；
- `getVolatile` / `setVolatile` 走 `MO_SEQ_CST`；
- CAS、`getAndAdd` 等原子更新由 `Unsafe`/`Atomic` 原语实现，其排序由对应的访问模式决定。

### Monitor and Constructor Barriers

监视器的 acquire/release 在 C2 中有显式的内存屏障节点（`opto/graphKit.cpp`）：

```cpp
// shared_lock：进入监视器之后
insert_mem_bar(Op_MemBarAcquireLock);

// shared_unlock：退出监视器之前
insert_mem_bar(Op_MemBarReleaseLock);
```

这两个节点保证临界区外的访问不会越过加锁/解锁边界，与 JLS 的「unlock happens-before 后续 lock」对应。锁对象内部的实现（偏向锁/轻量级锁/重量级锁、`ObjectMonitor`）可以变化，但 JMM 要求的 acquire/release 语义不变。

`final` 字段的冻结在 C2 中体现为对象初始化结束处的 `MemBarStoreStore`（`opto/macro.cpp` 的 `PhaseMacroExpand::expand_initialize_membar` 与 `opto/c2_globals.hpp` 的 `UseStoreStoreForCtor`）：

- `UseStoreStoreForCtor` 默认是 `true`，含义是「在构造函数末尾使用 StoreStore 屏障代替 Release 屏障」；
- 如果对象不会逃逸，`expand_initialize_membar` 可以省略这个屏障，因为其他线程/GC 看不到未发布的对象；
- 如果对象逃逸，则在对象初始化的存储完成之后、把引用发布给其他线程的 store 之前插入 `MemBarStoreStore`，防止「初始化字段的写」被重排到「发布引用的写」之后；
- 这对应 JLS §17.5 的 freeze 语义：`final` 字段写入不能拖到对象引用发布之后。

### Coherence Is Not the Whole Story

MESI 等缓存一致性协议解决的是「同一 cache line 的多个副本如何保持一致」；JMM 解决的是「不同地址上的操作允许以什么顺序被观察到」。二者关系可以这样理解：

- 缓存一致是硬件前提：现代 CPU 通常不会让某核心永远读不到另一个核心已经写入的值；
- 内存序是额外约束：即便缓存一致，CPU 仍可能把 store 放进写缓冲延迟提交，把后续 load 提前执行，或让不同 store 以不同于程序顺序的顺序对其他核心可见；
- JMM 的 `hb` 与 `volatile` 规则约束的是观察顺序；HotSpot 的 `OrderAccess`、`MO_*`、C2 `MemBar*` 再把这种约束翻译成各架构的屏障/带序指令。

因此，把 volatile 理解成「强制刷新缓存」既不准确也不足以解释 JMM；把 JMM 理解成「只有 volatile 才可见」也不对——锁、`start/join`、`final`、并发库都能建立可见性。

## Examples

### Correct Double-Checked Locking

```java
class Singleton {
    private static volatile Singleton instance;

    static Singleton getInstance() {
        Singleton local = instance;       // 第一次读，局部变量避免重复读
        if (local == null) {
            synchronized (Singleton.class) {
                local = instance;
                if (local == null) {
                    local = new Singleton();
                    instance = local;   // volatile 写，发布构造完成的实例
                }
            }
        }
        return local;
    }
}
```

关键点：

- `instance` 必须 `volatile`，否则第一次读可能看到**部分构造**的对象（构造函数的写被重排到引用发布之后）；
- 用局部变量 `local` 承接第一次读，避免第二次读再次访问 volatile 字段，也避免在已初始化后仍进入锁/重复读导致不一致；
- `volatile` 写保证构造函数中的写 happens-before 引用写，`volatile` 读保证后续字段读能看到这些写。

### Safe Publication with Final Fields

```java
final class Point {
    final int x;
    final int y;

    Point(int x, int y) {
        this.x = x;
        this.y = y;
    }
}
```

如果 `Point` 的引用在构造完成后通过普通非 volatile 字段 `shared = new Point(1, 2)` 发布，另一个线程竞争性地读取 `shared`：

- 读到引用的线程保证看到 `x == 1`、`y == 2`；
- 但 `shared` 本身的读写存在数据竞争（可能读到 `null` 或旧引用）；`final` 保证的是**一旦看到非空引用，其 final 字段已正确初始化**，而不是保证引用本身的可见时机；
- 如果 `Point` 还包含非 final 的 `int z`，`z` 不享受 final 冻结保证，除非通过同步/volatile/构造完成后再修改等额外机制保护。

### Broken Message Passing

```java
class BrokenPublisher {
    int data;
    boolean ready;       // 缺少 volatile

    void publish() {
        data = 42;
        ready = true;
    }

    void consume() {
        if (ready) {
            System.out.println(data); // 可能输出 0
        }
    }
}
```

由于 `ready` 不是 volatile，两个线程之间没有 `sw` 边，`hb(data = 42, data 读)` 不成立；`ready` 的写和读、`data` 的写和读都是数据竞争。修复方式是给 `ready` 加 `volatile`，把 `data` 也改成 `volatile`（如果需要在无锁下独立读写），或使用锁/并发容器/`VarHandle` 的 release/acquire 模式。

### Long Publication

```java
class LongBox {
    long value;                 // 非 volatile：plain 访问
    volatile long published;    // volatile：64 位原子
}
```

- `published` 的普通字段访问是 atomic volatile；
- `value` 若是非 volatile，在 32 位平台可能被拆成两个 32 位写，读线程可能看到混合值；
- 若通过 `VarHandle` 访问 `value`：`get`/`set` 是 plain，不保证 64 位原子；`getOpaque`/`getAcquire`/`getVolatile` 提供原子性，`compareAndSet`/`getAndAdd` 提供原子读改写。

## Pitfalls

1. **把 happens-before 当成实际执行顺序**。`hb` 只约束可观察的读结果；实现仍可重排，只要不存在违反 `hb` 的观察。不要用 `hb` 推断耗时、线程调度顺序或 `println` 先后。
2. **只做 happens-before 一致性分析，忽略因果性**。OOTA 例子在 HB 一致性下看似合法，但被 JLS §17.4.8 的因果性拒绝；分析无同步的循环依赖时必须考虑「第一个原因」。
3. **把 `volatile` 当成互斥锁**。`count++`、`check-then-act`、多个 volatile 变量的组合不变量都不是原子的；需要 `AtomicInteger`/`VarHandle` CAS/锁。
4. **以为 `volatile` 引用会冻结对象内部状态**。volatile 只发布写之前的动作；对象发布后的字段修改仍需自身同步；`final` 引用同理只保证冻结的 final 字段，不冻结普通字段或 final 数组的元素内容。
5. **在构造完成前用 `this` 逃逸**。`new Thread(this).start()`、把 `this` 放入静态集合/事件总线/缓存，都会破坏 `final` 字段的完全初始化保证。
6. **忽略 `long`/`double` 的 64 位原子性例外**。非 volatile 的 long/double 可能被拆成两个 32 位访问；需要原子性时用 volatile、锁、`AtomicLong` 或 `VarHandle` 的原子模式。
7. **把 `VarHandle` plain 模式当作字段声明的 volatile**。`VarHandle.get` 是 plain，即使字段写成 `volatile` 也不会自动继承 volatile 语义；必须显式选 `getVolatile`/`getAcquire` 等模式。
8. **把缓存一致性和内存序混为一谈**。MESI 只保证同一地址的缓存副本一致；不同地址的读写重排是内存序问题，需要 JMM 的同步规则和屏障解决。
9. **用旧版本 JDK 的 `FutureTask` 实现解释新代码**。JDK 25 的 `FutureTask` 已从 AQS 改为 `VarHandle` + Treiber stack；读源码时要确认当前版本的实现，不能照搬旧笔记。
10. **把 `final` 字段的 freeze 当成所有字段的通用屏障**。`final` 只保证自身冻结与通过该引用可达的已构造状态；非 final 字段、构造后修改、final 数组元素内容仍需要同步。

## Summary

- JMM 是 JLS 第 17 章的抽象执行模型：执行由 `<P, A, po, so, W, V, sw, hb>` 描述，合法性由良构性（同变量、偏序、线程内一致、HB 一致、同步顺序一致）与因果性共同决定。
- `po` 是线程内语义顺序，`so` 是同步动作全序，`sw` 由 volatile、monitor、线程启动/终止、中断等规则产生，`hb` 是 `po` 与 `sw` 的传递闭包。
- `happens-before consistency` 必要但不充分；JLS §17.4.8 用提交集合 `C0 ⊂ C1 ⊂ ...` 排除无中生有等循环因果执行。
- 数据竞争是「未被 `hb` 定序的冲突访问」；程序正确同步当且仅当所有顺序一致执行都无数据竞争，此时所有执行都表现为顺序一致。
- `volatile` 提供写→读同步、原子访问与同步顺序一致性，但不提供互斥或复合原子性；monitor、线程生命周期、并发库和 `final` 字段分别提供各自的 happens-before 保证。
- `final` 字段靠构造函数退出时的 freeze 动作实现完全初始化保证；`this` 逃逸会破坏它；JLS §17.6 禁止 word tearing，§17.7 允许非 volatile 64 位 long/double 被拆成两个 32 位访问。
- JDK 25 HotSpot 用 `MO_UNORDERED/MO_RELAXED/MO_ACQUIRE/MO_RELEASE/MO_SEQ_CST` 对应 JMM 的 plain/opaque/acquire/release/volatile，并在 x86 与 aarch64 等架构上通过 `OrderAccess`、`Atomic`、C2 `MemBar*` 节点实现；具体屏障是实现策略，不是 JMM 的唯一形态。

## Links

- [VarHandle](/docs/CS/Java/JDK/Concurrency/VarHandle.md)
- [volatile](/docs/CS/Java/JDK/Concurrency/volatile.md)
- [synchronized](/docs/CS/Java/JDK/Concurrency/synchronized.md)
- [Atomic](/docs/CS/Java/JDK/Concurrency/Atomic.md)
- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)
- [MethodHandle](/docs/CS/Java/JDK/Basic/MethodHandle.md)

## References

1. [JLS SE 25, Chapter 17: Threads and Locks](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html)
2. [JLS SE 25 §17.4: Memory Model](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4)
3. [JLS SE 25 §17.4.8: Executions and Causality Requirements](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4.8)
4. [JLS SE 25 §17.5: final Field Semantics](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.5)
5. [JLS SE 25 §17.6: Word Tearing](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.6)
6. [JLS SE 25 §17.7: Non-Atomic Treatment of double and long](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.7)
7. [JSR 133: Java Memory Model and Thread Specification Revision](https://jcp.org/en/jsr/detail?id=133)
8. [JEP 188: Java Memory Model Update](https://openjdk.org/jeps/188)
9. [JSR 133 FAQ](https://www.cs.umd.edu/~pugh/java/memoryModel/jsr-133-faq.html)
10. [JLS SE 25 §8.3.1.4: volatile Fields](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.3.1.4)