## Introduction

> [!IMPORTANT]
> 基线：**JDK 25**（源码树 `jdk25u`，25.0.5）。

Java 并发最容易被误解成"一堆工具类"——`synchronized`、`ReentrantLock`、`AtomicInteger`、线程池，各自解决各自的问题。但真正读进去会发现它是**四层抽象依次叠加**，每一层都在回答同一个问题的不同版本：**谁来保证「这个线程看到的东西是对的」**。这四层分别覆盖什么、又怎么互相牵制，下一节展开。

读之前先校准三处直觉，每一条在后面的章节或子册里都有出处：

- **无竞争的同步几乎免费**。JIT 会把无竞争的 monitor 消除掉；真正贵的是竞争出现之后的重试与缓存失效。所以"我这个方法加了 `synchronized` 会不会很慢"这个问题，在无竞争时本身就问错了。
- **多数「锁竞争」其实不是锁的问题**。临界区里混进一次 RPC 或一次磁盘读，持锁时间就从纳秒变成毫秒，此时换任何无锁结构都无效。先看临界区长度，再谈算法。
- **虚拟线程不让 CPU 变多，它让「等待」变便宜**。并行度仍受核数限制，收益全部来自"阻塞不再占用一个 OS 线程"。

## Mental Model

四层不是并列的四个话题，而是"下层失效时上层救不了"的严格依赖关系：内存语义错了，锁用得再对也读不到正确值；原语选错了，执行器再大都只是把线程堆在锁上；执行器配错了，结构化并发只是在错误的资源池上组织任务。

<div style="text-align: center;">

![并发的四层抽象阶梯](./img/concurrency-ladder.svg)

</div>

<p style="text-align: center;">图 1. 并发的四层抽象阶梯：左侧灰框是层名、这一层回答的问题与代表机制，右侧红框是这一层失效后的可观测症状——它常被误判成上层的问题。</p>

读这张图的顺序是**自下而上**：面试与排障都从最下层开始问，因为下层错会伪装成上层的症状——一个漏了 `volatile` 的双检锁，看起来是"锁没生效"，实际是可见性问题。

图给的是形状，下面这张表给的是每一层的坐标：它回答什么、由谁来代表、坏了长什么样、该翻哪一页。

| 层 | 回答的问题 | 代表 | 失效症状 | 这一层出问题时的排障入口 |
| :-- | :-- | :-- | :-- | :-- |
| 内存语义 | 一个写何时对另一个线程可见、以什么顺序可见 | `volatile`、`final`、happens-before | 偶发读到旧值、初始化未完成就发布 | JMM、VarHandle |
| 同步原语 | 互斥与协调怎么做、代价多大 | `synchronized`、AQS 家族、`StampedLock` | 死锁、活锁、锁竞争、优先级反转 | Locking、Synchronizers |
| 任务与执行器 | 线程从哪来、任务怎么排队与取消 | `ExecutorService`、`ForkJoinPool`、虚拟线程 | 队列积压、线程耗尽、任务丢失 | ThreadPoolExecutor、ForkJoinPool |
| 结构化并发 | 一组子任务的生命周期怎么与父作用域绑定 | `StructuredTaskScope`、`ScopedValue` | 取消不传播、异常被吞、上下文泄漏 | StructuredTaskScope、ScopedValues |

反向自查更快：手上已有症状时，先判断它落在哪一层，再翻那一层的页，而不是从锁开始一路试。

| 手上的症状 | 其实该去的那一层 |
| :-- | :-- |
| "为什么另一个线程看不到我改的值" | 内存语义，不是锁 |
| "为什么加了锁还是错" | 多半是两个变量用了两把锁 |
| "为什么线程池打满但 CPU 很闲" | 阻塞型任务 + 线程数配错，去执行器层 |
| "为什么取消不生效 / 异常丢了" | 结构化并发层，`Future` 语义本身不传播取消 |
| "共享一个 Map 会不会很慢" | 并发容器，先换实现再谈锁 |

## Memory Semantics

并发正确性的全部基础是一条关系：**happens-before**。它不是一个运行时动作，而是一组推理规则——若 A happens-before B，则 A 的写对 B 可见，且 A 在 B 之前。JLS 给出的来源就这几类，背下来比背结论有用：

| 来源 | 规则 |
| :-- | :-- |
| 程序顺序 | 同一线程内，前面的语句 hb 后面的语句 |
| 监视器 | 对同一把 monitor 的 unlock hb 后续的 lock |
| `volatile` | 对同一变量的写 hb 后续的读 |
| 线程启停 | `Thread.start()` hb 新线程的第一条语句；线程内所有动作 hb 别的线程从 `join()` 返回 |
| `final` | 构造器结束前对 final 字段的写 hb 该对象引用逸出后的读（前提：构造期间 `this` 未逸出） |
| 传递性 | A hb B 且 B hb C，则 A hb C |

happens-before 不是凭空立的规矩，它是为了兜住硬件的乱序。多核为了填满流水线，会把写先塞进 store buffer 异步刷出、把失效消息先塞进 invalidate queue 异步消化——于是"我的写"在别的核看来可能晚到甚至被重排。JMM 的做法不是禁掉这些优化，而是先定义**哪些观察结果是允许的**（happens-before 就是这套结果的语言），再让 JIT 在必要处插屏障：

| 屏障 | 约束的重排 | 典型落点 |
| :-- | :-- | :-- |
| LoadLoad | 两个读不能互换 | `volatile` 读之后 |
| StoreStore | 两个写不能互换 | `volatile` 写之前 |
| LoadStore | 读不能被挪到写之后 | 同上 |
| StoreLoad | 写不能被挪到读之后（最贵的一条） | `volatile` 写之后 |

x86 的 TSO 模型只允许 StoreLoad 一种重排，所以 `volatile` 写在 x86 上通常就是一条带 `lock` 前缀的指令（兼作全屏障），而 `volatile` 读几乎零成本——这是"读多写少时 `volatile` 很便宜"的底层原因，也是 `@Contended`、`LongAdder` 这类优化能生效的前提。

`volatile` 只买到两件事：**可见性**与**禁止重排**。它**不**保证复合操作原子——`count++` 在 `volatile` 上依然会丢更新，这跟它是否可见无关。要原子就用 [Atomic](/docs/CS/Java/JDK/Concurrency/Atomic.md) 或锁；要"更细粒度的有序访问"就用 [VarHandle](/docs/CS/Java/JDK/Concurrency/VarHandle.md) 的访问模式（`getAcquire` / `setRelease` / `compareAndExchange`）自己拼内存序，那是 `volatile` 与 `plain` 之间的可调档位。

三条最常见的误判：

- **"long/double 的读写会撕裂，所以要 volatile"**——JLS 至今允许非 volatile 的 64 位读写被拆成两次 32 位访问，而 64 位 HotSpot 实务上已做到原子；所以这条在主流平台通常不成立，可移植性仍是加 `volatile` 的正当理由，但主因始终是可见性。
- **"对象引用发布了，里面的字段也就发布了"**——除非字段是 `final` 或发布本身带同步，否则不安全发布会让另一个线程看到"构造了一半"的对象。
- **"用了 `ConcurrentHashMap` 就不用管可见性了"**——容器内部的操作有内存语义，但你从容器取出对象后对它的修改，仍然要自己保证可见性。

细节见 [JMM](/docs/CS/Java/JDK/Concurrency/JMM.md)、[volatile](/docs/CS/Java/JDK/Concurrency/volatile.md)、[synchronized](/docs/CS/Java/JDK/Concurrency/synchronized.md)。

## Thread Confinement and Context

避免共享比共享之后再同步更便宜：状态只在一个线程里活着，就一行同步代码都不需要。这条路线在 JDK 里经过三代工具，语义已经变了。

| 机制 | 绑定在哪 | 寿命 | 能否跨线程 | 主要风险 |
| :-- | :-- | :-- | :-- | :-- |
| 栈封闭 | 方法栈帧 | 随栈帧消失 | 不能 | 无（前提是引用不逃逸） |
| `ThreadLocal` | Thread 对象里的 `ThreadLocalMap` | 线程存活期 | 不能，除非手工搬 | 池化复用导致残留；虚拟线程下每线程一份 |
| `InheritableThreadLocal` | 同上，建线程时复制 | 同上 | 只能传给 `new Thread` | 线程池里不生效（线程早建好了） |
| `ScopedValue`（25 正式） | 作用域（词法） | 作用域退出即失效 | 能，随 `StructuredTaskScope` 的 fork 继承 | 只读、不可重复绑定 |

<div style="text-align: center;">

![线程上下文的三种绑定方式](./img/context-binding.svg)

</div>

<p style="text-align: center;">图 2. 线程上下文的三种绑定方式：池化线程复用会让 ThreadLocal 的值跨请求残留，ScopedValue 的绑定随作用域进出，虚拟线程则是每个都持有自己的一份 ThreadLocalMap。</p>

三个必须分清的点：

- **`ThreadLocal` 的泄漏有两层**。内存层：key 是弱引用、value 是强引用，key 被回收后 value 会挂在 Map 里等下一次 `set/get` 顺手清理，通常表现为"不释放但也不涨"。逻辑层才致命：线程被复用时读到上一个请求的值，这类 bug 只在池化加压下复现。
- **虚拟线程把成本放大了**。平台线程几百个，虚拟线程可能百万个，每一个的 `ThreadLocalMap` 都是真实堆内存——所以"每请求上下文"这种东西在虚拟线程下应该换成 `ScopedValue`。
- **`ThreadLocalRandom` 是特例**。它把种子放在 Thread 的字段里（`threadLocalRandomSeed`）而不是 `ThreadLocalMap`，不需要 `remove()`，也绝不能跨线程共享同一个实例。

细节见 [ThreadLocal](/docs/CS/Java/JDK/Concurrency/ThreadLocal.md)、[ThreadLocalRandom](/docs/CS/Java/JDK/Concurrency/ThreadLocalRandom.md)、[ScopedValues](/docs/CS/Java/JDK/Concurrency/ScopedValues.md)。

## Locking

内置锁（intrinsic lock / monitor lock）是语言层的互斥：进入同步块自动获取，退出（正常或异常）自动释放，且**按线程而非按调用**可重入。同步方法是同步块的语法糖，静态同步方法用的是 `Class` 对象。

三个工程习惯比记住语义更重要：

- **锁对象要私有**。`private final Object lock = new Object()` 而不是 `synchronized(this)`：前者把锁封装在类内，后者让任何拿到该引用的代码都能参与你的同步策略，锁的正确性从此需要审查整个程序。
- **不变式涉及几个变量，就用一把锁守住全部**。两个字段之间有约束关系（`size` 与 `sum`），却分别用两把锁，等于没有同步。
- **持锁期间不做慢操作**。I/O、日志、远程调用移出临界区——这是减少锁竞争最有效的一步，比换锁实现有效得多。

JDK 25 源码里已经**没有 `UseBiasedLocking`**：偏向锁这套"无竞争时免 CAS"的优化在 JDK 15 被禁用、后续版本移除。所以"偏向锁升级到轻量级锁再升级到重量级锁"这条老面试题的答案，在当前版本上已经失效——无竞争时靠的是 JIT 的锁消除与逃逸分析，不是偏向标记。

### The Lock Interface

`synchronized` 只有一种获取方式：阻塞直到拿到。当需要"拿不到就先干别的"时，就需要 [Lock](/docs/CS/Java/JDK/Concurrency/Lock.md) 的四种获取方式：

| 方式 | 行为 | 典型用途 |
| :-- | :-- | :-- |
| `lock()` | 阻塞，不可中断 | 与 `synchronized` 等价的语义 |
| `lockInterruptibly()` | 阻塞但可被中断 | 需要支持取消的长任务 |
| `tryLock()` | 立即返回成功/失败 | 轮询式获取、避免死锁的退避 |
| `tryLock(timeout, unit)` | 限时等待 | 有超时预算的临界区 |

`Lock` 的实现必须提供与内置锁相同的内存可见性，差别在调度策略、公平性与可中断性。[ReentrantLock](/docs/CS/Java/JDK/Concurrency/ReentrantLock.md) 是默认选择；[ReadWriteLock](/docs/CS/Java/JDK/Concurrency/ReadWriteLock.md) 把读写分开；[StampedLock](/docs/CS/Java/JDK/Concurrency/StampedLock.md) 用版本戳把"乐观读"做成不加锁的路径。

<div style="text-align: center;">

![同步原语的谱系](./img/sync-lineage.svg)

</div>

<p style="text-align: center;">图 3. 同步原语的谱系：从对象 monitor 到 AQS 家族、StampedLock 与原子类；每列标出「锁的是什么」与「等待时线程在做什么」——阻塞、自旋，还是不等待。</p>

选型的分界线是**读多写少的程度**与**能不能容忍乐观读失败**：

| 原语 | 互斥粒度 | 等待方式 | 适用 | 代价 |
| :-- | :-- | :-- | :-- | :-- |
| `synchronized` | 对象 | 阻塞（monitor） | 临界区短、竞争低 | 不可中断、不可超时 |
| `ReentrantLock` | 对象 | 阻塞（AQS，可公平） | 需要可中断/超时/公平 | 必须 `try/finally` 释放 |
| `ReentrantReadWriteLock` | 读写分离 | 阻塞 | 读远多于写 | 写饥饿风险、实现复杂 |
| `StampedLock` | 读写分离 + 乐观读 | 乐观读不等待 | 读极多、能容忍重试 | 不可重入、无 Condition |
| 原子类 / `VarHandle` | 单个变量 | 不等待（CAS 重试） | 计数器、状态位、无锁结构 | 高竞争下重试放大 |

`StampedLock` 有一条硬约束经常被忽略：它**不可重入**，且不支持 `Condition`。所以"把 `ReentrantLock` 换成 `StampedLock` 提升读性能"这个改造，凡是临界区里还有嵌套加锁或 `await/signal` 的，都做不了。

## Synchronizers

同步器（synchronizer）是**依据自身状态协调线程控制流**的对象。锁是其中一种，但更常见的是"等某个条件成立"这一类：闩锁、信号量、栅栏。

它们的实现底座几乎都是 [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md)：一个 `int state` 表示同步状态，一个 CLH 变体的双向等待队列挂住没抢到的线程，子类只需实现 `tryAcquire/tryRelease` 决定 state 怎么变。理解这一点，就能解释为什么 `Semaphore(1)` 和 `ReentrantLock` 的行为如此相似——它们只是同一个框架上 state 语义不同的两个视图。

| 同步器 | 协调的是什么 | 状态能否重置 | 一句话判据 |
| :-- | :-- | :-- | :-- |
| [CountDownLatch](/docs/CS/Java/JDK/Concurrency/CountDownLatch.md) | N 个事件都发生后才放行 | **不能**，到 0 就永久打开 | 一次性等待，等"全部就绪" |
| [Semaphore](/docs/CS/Java/JDK/Concurrency/Semaphore.md) | 同时最多 N 个通过 | 能（可增可减） | 限流、限制并发访问资源数 |
| [CyclicBarrier](/docs/CS/Java/JDK/Concurrency/CyclicBarrier.md) | 固定 N 方反复会合 | 能（自动重置） | 分阶段并行计算，每阶段末同步 |
| [Phaser](/docs/CS/Java/JDK/Concurrency/Phaser.md) | 可动态增减参与方的多阶段 | 能 | 参与方数量会变的分阶段任务 |
| [Exchanger](/docs/CS/Java/JDK/Concurrency/Exchanger.md) | 两方在一点交换数据 | — | 双缓冲流水线，交换本身即安全发布 |

这张表里最常被选错的是 `CountDownLatch` 与 `CyclicBarrier`：前者是"等别人完成"，后者是"等彼此到齐"。前者一个线程 `await`、多个线程 `countDown`；后者 N 个线程都 `await`。用反了不会报错，只会让程序卡在意想不到的地方。

`FutureTask` 在语义上也像闩锁——它把"计算结果"当作那个一次性事件，`get()` 等到事件发生。这个类比能解释 `Future` 的一个根本局限：**它只承诺"结果会来"，不承诺"能取消"**，`cancel(true)` 只是给线程发中断，任务是否响应中断由任务自己决定。

包内还有一个不属于"锁"、但同属"协调"家族的接口族：[Flow](/docs/CS/Java/JDK/Concurrency/Flow.md)。它是 JDK 9 引入的响应式流四件套（`Publisher`/`Subscriber`/`Subscription`/`Processor`），把**背压**表达成 `request(n)`：消费者主动声明自己还能接多少，生产者按额度发。它只定义接口、不带实现——实现方是 Reactor 一类库，价值在于"背压"这个语义有了 JDK 级的类型契约。

## Concurrent Collections

集合是共享状态最常见的载体，JUC 给的不是"更快的 synchronized 集合"，而是换了一套并发语义。

| 选择 | 语义 | 该用 | 别用 |
| :-- | :-- | :-- | :-- |
| `Hashtable` / `Collections.synchronizedXxx` | 一把锁串行化全部操作 | 需要"整表被一把锁挡住"的强一致视图 | 并发度高、读多写少的场景 |
| `ConcurrentHashMap` | 桶级锁 + CAS，读不加锁 | 默认选择 | 需要跨 key 的复合原子操作（用 `compute` / `merge`，别先读后写） |
| `ConcurrentSkipListMap` / `Set` | 无锁跳表，保持有序 | 需要有序且并发 | 无需排序（`ConcurrentHashMap` 更省） |
| `CopyOnWriteArrayList` / `Set` | 写时整数组复制，读零锁 | 读极多写极少：监听器表、配置快照 | 写频繁（每次写复制整个数组） |

一条最容易踩的语义差异：并发容器的迭代器是**弱一致**的——遍历可以与其他修改并发进行，永不抛 `ConcurrentModificationException`，保证构造时存在的元素各被访问一次，但不保证反映之后的修改。这跟 `java.util` 的快速失败正好相反：所以"先复制一份再遍历"的旧习惯在这里多余，而"迭代器能看到最新状态"的假设在这里不成立。

阻塞队列按容量语义分工：`ArrayBlockingQueue`（有界数组，公平可选）、`LinkedBlockingQueue`（默认无界，就是 `Executors` 的那个坑）、`SynchronousQueue`（容量 0，直接交接）、`PriorityBlockingQueue`（无界优先堆）、`DelayQueue`（按到期时间出队）、`LinkedTransferQueue`（生产者可等消费者接手）。细节见 [Queue](/docs/CS/Java/JDK/Collection/Queue.md)。

## Threads and Executors

线程的成本决定了"该起多少线程"，而"线程从哪来"这件事在 JDK 25 有三代答案。

<div style="text-align: center;">

![线程来源的三代演进](./img/executor-evolution.svg)

</div>

<p style="text-align: center;">图 4. 线程来源的三代演进：裸 Thread、池化执行器、ForkJoin 工作窃取、虚拟线程加结构化并发；顶部箭头是每单位并发的成本下降方向，每个方框里标出「谁在调度」。</p>

三代的分界不是 API 新旧，而是**成本模型**：

| 形态 | 一单位并发的成本 | 调度者 | 适合 |
| :-- | :-- | :-- | :-- |
| `new Thread` | 约 1MB 栈 + 内核调度实体 | OS | 生命周期长、数量固定的后台线程 |
| 线程池 | 复用固定线程，队列吸收突发 | 池 + OS | 请求-响应型服务，需限流 |
| `ForkJoinPool` | 同上，但空闲线程窃取任务 | 池（工作窃取） | 可递归分治的 CPU 密集任务 |
| 虚拟线程 | 几 KB 堆对象，挂起时释放载体 | JVM（ForkJoinPool 做载体池） | 高并发阻塞型 I/O |

### Lifecycle and Interruption

`Thread` 的六种状态（`NEW` / `RUNNABLE` / `BLOCKED` / `WAITING` / `TIMED_WAITING` / `TERMINATED`）里，最容易混的是 `BLOCKED` 与 `WAITING`：前者在等 monitor（只能由 `synchronized` 造成），后者在等一个显式信号（`park` / `join` / `await` / `wait`）。线程 dump 里大片 `BLOCKED` 指向锁竞争，大片 `WAITING` 通常指向下游变慢。

中断是一套**协作协议**，不是"杀掉线程"：

| 动作 | 行为 |
| :-- | :-- |
| `interrupt()` | 只置标志位；若目标正阻塞在可中断点，则抛 `InterruptedException` 并**清除**标志位 |
| `isInterrupted()` | 读标志，不清 |
| `Thread.interrupted()` | 读标志并**清除**——与上一个混用是高频 bug |

不可中断的阻塞点值得单独记住：`synchronized` 等锁、普通 BIO socket 读写、`Lock.lock()`（要可中断得用 `lockInterruptibly()`）。在这些位置，中断只能延迟到阻塞结束之后才被看到，所以"超时取消"在这类代码里做不到。

`LockSupport.park()` 与 `Condition.await()` 都会**伪唤醒**（spurious wakeup），必须放在循环里重查条件——这不是概率问题，规范允许它随时返回。

### Execution Policies

`Executors` 的四个工厂方法最终都落到 [ThreadPoolExecutor](/docs/CS/Java/JDK/Concurrency/ThreadPoolExecutor.md)，差别只在核心参数：

| 工厂方法 | 核心参数 | 队列 | 真正的风险 |
| :-- | :-- | :-- | :-- |
| `newFixedThreadPool(n)` | core = max = n，keepAlive 0 | `new LinkedBlockingQueue<>()`，**无界** | 任务堆积到 OOM，而不是拒绝 |
| `newCachedThreadPool()` | core 0，max `Integer.MAX_VALUE`，60s | `SynchronousQueue` | 线程数无上限，突发即打满 |
| `newSingleThreadExecutor()` | 1/1 | 无界队列 | 一个慢任务阻塞全部，且同样会堆到 OOM |
| `newScheduledThreadPool(n)` | core = n | `DelayedWorkQueue`（无界） | 任务异常会终止该任务的后续周期执行 |

`newFixedThreadPool` 的队列是**无参 `LinkedBlockingQueue`**（`Executors` 里就是 `new LinkedBlockingQueue<Runnable>()`），容量为 `Integer.MAX_VALUE`——所以它永远不会触发拒绝策略，只会把内存吃光。这是生产事故里最常见的一条，判据是"线程数稳稳不动 + 堆持续上涨"。

关闭有三段语义，混用会丢任务或让进程不退出：`shutdown()` 不再收新任务、已提交的跑完；`shutdownNow()` 中断 worker 并返回未执行的任务列表；`awaitTermination()` 只是等，不触发关闭。

拒绝策略四种：`AbortPolicy`（默认，抛 `RejectedExecutionException`）、`CallerRunsPolicy`（提交线程自己跑，天然形成反压）、`DiscardPolicy`（静默丢）、`DiscardOldestPolicy`（丢队列最老的）。但**只要队列是无界的，这四种永远不会被触发**——这就是 `newFixedThreadPool` 的问题所在。

`ThreadPoolExecutor` 的状态与线程数被压进**一个** `AtomicInteger` 的 `ctl`：`COUNT_BITS = 32 - 3 = 29`，高 3 位是运行状态（`RUNNING/SHUTDOWN/STOP/TIDYING/TERMINATED`），低 29 位是 worker 数。这样"读状态 + 读线程数"是一次 CAS 就一致的操作——这也是池能做到无锁增减 worker 的原因。

### Sizing

线程数的经典估算来自"目标利用率 + 等待/计算比"：

\[
N_{threads} = N_{cpu} \times U_{cpu} \times \left(1 + \frac{W}{C}\right)
\]

其中 \(W/C\) 是等待时间与计算时间之比。这条公式的价值不在算出一个精确数字，而在提示**它与任务的阻塞特性强相关**：纯计算任务 \(W/C \approx 0\)，线程数就该接近核数；一次 RPC 耗时是本地计算 100 倍的聚合服务，线程数会是核数的上百倍。这也正是虚拟线程要解决的问题——把 \(W\) 的成本从"占一个 OS 线程"降成"占一个堆对象"。

### ForkJoin

[ForkJoinPool](/docs/CS/Java/JDK/Concurrency/ForkJoinPool.md) 的差异在调度：每个 worker 有自己的双端队列，任务从自己这头取，空闲时从别人那头**窃取**。这解决了分治任务里"子任务大小不均导致负载倾斜"的问题。

两个默认值经常被记错：

- `new ForkJoinPool()` 的并行度是 `min(MAX_CAP, availableProcessors())`。
- `ForkJoinPool.commonPool()` 的并行度是 `max(1, availableProcessors() - 1)`——**少一个**，因为调用 `commonPool` 的线程本身通常也在干活。可用 `java.util.concurrent.ForkJoinPool.common.parallelism` 覆盖。

`commonPool` 是 `parallelStream()` 的默认执行器，这意味着一个 `parallelStream()` 里的阻塞操作会拖慢整个 JVM 里所有共用 `commonPool` 的任务。

### Virtual Threads

[VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md) 的默认调度器在 `VirtualThread.createDefaultScheduler()` 里构造，三个参数都有系统属性可覆盖，默认值如下：

| 参数 | 默认 | 覆盖属性 |
| :-- | :-- | :-- |
| 并行度（载体线程数） | `Runtime.availableProcessors()` | `jdk.virtualThreadScheduler.parallelism` |
| 载体池上限 | `max(parallelism, 256)` | `jdk.virtualThreadScheduler.maxPoolSize` |
| 最少可运行载体数 | `max(parallelism / 2, 1)` | `jdk.virtualThreadScheduler.minRunnable` |

调度器本身是一个 `asyncMode = true`（FIFO）的 `ForkJoinPool`，keepAlive 30 秒。**载体线程数默认等于核数**这一条，直接推翻了"虚拟线程可以无限并行"的想象：它能开百万个，但同时真正在 CPU 上跑的仍然只有核数个，收益在"阻塞时把载体让出去"。

pinning 的现状在 JDK 25 已经变了：JDK 21～23 里"在 `synchronized` 内阻塞会钉住载体线程"，JDK 24 的 JEP 491 从 HotSpot 侧修掉了它，JDK 25 源码里已经没有 `-Djdk.tracePinnedThreads` 这个诊断开关。所以"用 `ReentrantLock` 替换 `synchronized` 以避免 pinning"这条建议，在当前版本上不再是主要理由。

## Structured Concurrency

前一代的任务编排是 `Future` + `CompletableFuture`：提交出去就不管了，取消要自己传播，异常要自己聚合，超时要自己兜。结构化并发把"一组子任务"变成一个有作用域的语句块——**父作用域不退出，子任务不会成为孤儿**。

JDK 25 的状态需要说清，因为两个特性并不同步：

| 特性 | 状态 | 使用方式 |
| :-- | :-- | :-- |
| 虚拟线程 | JDK 21 正式（JEP 444） | 直接可用 |
| `ScopedValue` | **JDK 25 正式（JEP 506）** | 直接可用，是 `ThreadLocal` 在请求上下文场景的替代 |
| `StructuredTaskScope` | **JDK 25 仍是预览，第五次预览（JEP 505）** | 必须 `--enable-preview` 编译与运行 |

`ScopedValue` 解决的是 `ThreadLocal` 在虚拟线程下的两个痛点：一是不可变、只能单向绑定，天然适合"请求 ID / 租户 / 认证主体"这类只读上下文；二是绑定与作用域同生共死，不需要 `remove()`，不会因为忘记清理而在复用线程上泄漏。它的语义是 `ScopedValue.where(KEY, v).run(...)`——作用域退出，绑定自动消失。

`StructuredTaskScope` 的价值在取消与错误的**传播方向**，而 JDK 25 恰好改了它的 API 形态：JDK 21～24 的 `ShutdownOnFailure` / `ShutdownOnSuccess` 这几个策略类在 25 的源码里已被移除，改成 `open()` 静态工厂配一个 `Joiner`——`allSuccessfulOrThrow()` 表示"任一子任务失败即取消其余"，`allUntil(Predicate)` 用来拼自定义终止条件，无参 `open()` 是前者的语法糖；`fork()` 返回 `Subtask` 而不是 `Future`，成败与取值都从 `Subtask.get()` 读。按老写法（`new ShutdownOnFailure()`）编译会直接失败。细节见 [StructuredTaskScope](/docs/CS/Java/JDK/Concurrency/StructuredTaskScope.md) 与 [ScopedValues](/docs/CS/Java/JDK/Concurrency/ScopedValues.md)。

## Choosing a Primitive

<div style="text-align: center;">

![按场景选并发原语](./img/primitive-choice.svg)

</div>

<p style="text-align: center;">图 5. 按场景选并发原语：五个「是/否」依次排除，每个「是」分支落到最轻的那一件；全部排除后才是互斥一段不变式。</p>

依次问五个问题，全部为否时才落到兜底那一行：

1. **只是为了让一个写对别的线程可见？** → `volatile`，不要上锁。
2. **只有一个变量要原子更新？** → 原子类；高竞争计数用 `LongAdder` 而非 `AtomicLong`。
3. **读远多于写、能容忍重试？** → `StampedLock` 的乐观读（前提：无嵌套加锁、不用 `Condition`）。
4. **要"等某个条件成立"？** → 按上节判据选闩锁/信号量/栅栏/`Phaser`。
5. **要编排一组子任务？** → 结构化并发，或退化到 `CompletableFuture`。
6. **其余：一段不变式要互斥** → `synchronized`；需要可中断、超时或公平才换 `ReentrantLock`。

落到具体场景的对照：

| 场景 | 首选 | 别用 |
| :-- | :-- | :-- |
| 请求级上下文传递 | `ScopedValue` | `ThreadLocal`（虚拟线程下易泄漏、且不可变语义更安全） |
| 高并发计数器 | `LongAdder` | `AtomicLong`（单热点 CAS 重试放大） |
| 缓存读写 | `ConcurrentHashMap` + `computeIfAbsent` | `Collections.synchronizedMap`（一把锁全串行） |
| 读多写少的配置快照 | `CopyOnWriteArrayList` 或不可变对象整体替换 | 读写锁（写少时锁开销占比反而高） |
| 有序且并发的映射 | `ConcurrentSkipListMap` | `Collections.synchronizedMap(new TreeMap())` |
| 线程内随机数 / 计数种子 | `ThreadLocalRandom` | 共享一个 `Random`（CAS 争用） |
| IO 密集的每请求一线程 | 虚拟线程 | 固定大池（线程数受栈内存限制） |
| CPU 密集的递归分治 | `ForkJoinPool` / `parallelStream` | 虚拟线程（不增加算力，只增加切换） |
| 定时任务 | `ScheduledThreadPoolExecutor` | `Timer`（单线程、异常即整体终止） |

## Performance

并发性能的收益只有两个来源：更有效地利用已有资源，以及在资源增加时吃到增量。前者受 **Amdahl 定律**约束——若串行部分占比为 \(F\)，N 个处理器的加速比上界是：

\[
Speedup \leq \frac{1}{F + \frac{1-F}{N}}
\]

N 趋于无穷时收敛到 \(1/F\)。这条公式的工程含义比它的数学更重要：**先找串行段，再谈加线程**。一个 90% 可并行的流程，理论加速上限是 10 倍，堆到 64 核也只有 10 倍。

三笔固定成本，按被低估的程度排序：

| 成本 | 真实代价 | 常被误认为 |
| :-- | :-- | :-- |
| 上下文切换 | 保存/恢复上下文 + **工作集被换出后的缓存未命中** | 只算寄存器与栈的保存 |
| 内存同步 | 屏障指令（x86 上常是 `lock` 前缀，清流水线并锁 cache line） | 免费，"反正是内存操作" |
| 阻塞 | 线程闲置 + 唤醒后的冷启动缓存缺失 | 只是"这个线程在等" |

关键在于**无竞争时前两项几乎为零**：JIT 会消除无竞争的 monitor，屏障只在真正需要跨线程可见时插入。所以"减少同步"的正确姿势不是删 `synchronized`，而是**减少竞争**——顺序是固定的：

1. **缩短临界区**（把 I/O、日志、远程调用移出去）——收益最大、风险最低，且多数"锁瓶颈"其实是这一步没做。
2. **降低共享粒度**（分片锁、`ConcurrentHashMap` 的分段、每线程计数器再汇总）。
3. **换无锁算法**（CAS、`LongAdder`）——需严格推理，且高竞争下未必更快。
4. **换线程模型**（消息传递、Actor、每请求一虚拟线程消除共享）——改动面最大。

伪共享值得单独记一笔：两个独立变量落在同一条 cache line 上，各自被不同核频繁写，会导致这条 line 在两核间来回弹。`@Contended` 的填充是 **128 字节**而不是 64 字节，原因有二：一是存在 128 字节 cache line 的 CPU；二是 Intel 的相邻扇区预取（Adjacent Sector Prefetch，BIOS 默认开启）会把相邻 line 一起拉进缓存，只填 64 字节仍会被预取命中。这也是为什么手动填充"填了 64 字节还是慢"。

## Diagnosing

并发问题分两类，验证手段完全不同：**"对不对"靠形式化验证与压力交错，"快不快"靠基准测试**。混用这两类工具是最常见的方法论错误。

| 目的 | 工具 | 能回答什么 | 不能回答什么 |
| :-- | :-- | :-- | :-- |
| 看现场 | `jcmd PID Thread.print` | 线程状态分布、是否卡在同一把锁、死锁检测 | 历史原因 |
| 看锁竞争 | JFR 的 `jdk.JavaMonitorEnter` / `jdk.ThreadPark` 事件 | 哪个锁、哪条调用路径在争 | 谁先拿到的 |
| 看线程生命周期 | `ThreadMXBean` | 线程数趋势、CPU 时间、死锁线程列表 | 内存序问题 |
| 验证内存序 | **jcstress**（独立项目，不在 JDK 源码树） | 所有允许的结果集合是否被违反 | 性能 |
| 测吞吐/延迟 | **JMH** | 消除死代码与常量折叠后的真实数字 | 线上真实负载 |

`jcstress` 的思想值得借鉴：它不写"期望等于 1"，而声明**哪些结果是合法的、哪些是被禁止的**，然后生成大量线程交错反复执行。断言结果集合比断言单值强，因为它能抓住"机器码级别才出现的重排"。

`System.nanoTime()` 包个循环测并发性能是不可信的：JIT 会把循环消掉、把常量折叠、把结果缓存进寄存器。JMH 用黑盒消费、`@State` 隔离、fork 独立 JVM 来对抗这些，并发基准必须走它。

## LTS Differences

五条 LTS 的并发 API 与默认值按升级路径累积列出。JDK 25 列的 API 与默认值取自 `jdk-25.0.5-ga` 源码（`java/util/concurrent`、`java/lang/Thread.java`、`VirtualThread.java`）；JDK 8 / 11 / 17 / 21 的早期版本行为按 JEP 与 API 文档口径，未在旧版源码逐条复核。

| LTS | 并发 API 与默认值 |
| :-- | :-- |
| 8 | 引入 `CompletableFuture`、`StampedLock`、`LongAdder` / `LongAccumulator`、`ThreadLocalRandom` 强化；`ConcurrentHashMap` 去掉 `Segment` 改 CAS + 桶头 `synchronized`（见 [Collection](/docs/CS/Java/JDK/Collection/Collection.md)）；`ForkJoinPool.commonPool` 的并行度默认 `max(1, availableProcessors - 1)`（可用系统属性 `java.util.concurrent.ForkJoinPool.common.parallelism` 覆盖）。`Executors.newFixedThreadPool(n)` 固定 `core = max = n` + 无界 `LinkedBlockingQueue`；`newCachedThreadPool()` 是 `0..Integer.MAX_VALUE`、`60s` 空闲、`SynchronousQueue` |
| 11 | 相对 8 的累积：9 `VarHandle`（JEP 193）与 `Flow` 响应式流（JEP 266）；`Thread.onSpinWait()`（`@since 9`）；`CompletableFuture` 9 补齐 `newIncompleteFuture` / `defaultExecutor` / `copy` / `completeAsync` / `orTimeout` / `completeOnTimeout` / `delayedExecutor` / `completedStage` / `failedFuture` / `failedStage`（均 `@since 9`）；10、11 本身并发包无新增 API |
| 17 | 相对 11 的累积：12 `CompletableFuture.exceptionallyAsync` / `exceptionallyCompose` / `exceptionallyComposeAsync`（`@since 12`）；12–17 其余并发公共 API 无重大变更 |
| 21 | 相对 17 的累积：19 `ExecutorService` 支持 `AutoCloseable` 的 `close()`、`CompletableFuture.resultNow` / `exceptionNow` / `state`、`ForkJoinPool.lazySubmit` / `setParallelism`、`Thread.sleep(Duration)` / `join(Duration)` / `threadId()`（均 `@since 19`）；21 虚拟线程转正（JEP 444）：`Thread.ofVirtual()` / `ofPlatform()` / `startVirtualThread` / `isVirtual`、`Executors.newVirtualThreadPerTaskExecutor()` / `newThreadPerTaskExecutor(ThreadFactory)`（`@since 21`）；`StructuredTaskScope`（19 孵化 JEP 428 → 21 预览 JEP 453）与 `ScopedValue`（19 预览 JEP 429）；`ForkJoinPool` 仍为 `AbstractExecutorService` 子类 |
| 25 | 相对 21 的累积：24 JEP 491，`synchronized` 内阻塞不再 pinning 载体线程；25 `ScopedValue` 转正（JEP 506）、`StructuredTaskScope` 第五轮预览（JEP 505，`open()` + `Joiner`、`FailedException` / `TimeoutException` / `Configuration` 均 `@since 25`）；**25 起 `ForkJoinPool implements ScheduledExecutorService`**，新增 `schedule` / `scheduleAtFixedRate` / `scheduleWithFixedDelay` / `submitWithTimeout` / `cancelDelayedTasksOnShutdown` / `getDelayedTaskCount`（均 `@since 25`，延迟任务的行为对齐 `ScheduledThreadPoolExecutor` 的默认策略） |

两个容易记错的默认值（JDK 25 源码）：

- **公共 `ForkJoinPool`**：未设 `java.util.concurrent.ForkJoinPool.common.parallelism` 时，并行度 `pc = Math.max(1, Runtime.getRuntime().availableProcessors() - 1)`；默认最大备用线程 `common.maximumSpares` 与线程工厂都可用同名系统属性覆盖。
- **虚拟线程默认调度器**（`VirtualThread.createDefaultScheduler`）：并行度 = `availableProcessors`（不是 `-1`），最大池大小 = `max(parallelism, 256)`，`minRunnable = max(parallelism / 2, 1)`，FIFO（`asyncMode = true`），载体线程空闲保持 30 秒；可用 `jdk.virtualThreadScheduler.parallelism` / `.maxPoolSize` / `.minRunnable` 覆盖。

升级踩坑：

- 8 → 11 用 `CompletableFuture` 补全能力时，`completeOnTimeout` / `orTimeout`（9）与自定义线程池的交互变化需要回归；`CompletableFuture` 默认执行器在 JDK 25 源码里是 `ForkJoinPool.asyncCommonPool()`（commonPool 单例，并行度 0 会被拉到 2；JDK 8 在 common pool 并行度不大于 1 时会退回每任务新建线程的 `ThreadPerTaskExecutor`），默认并行度受容器 CPU 视图影响，容器里务必显式指定执行器。
- 17 → 21 注意 19 的 `ExecutorService.close()` 语义：`ExecutorService` 从 19 起实现 `AutoCloseable`，`close()` 默认先 `shutdown()` 再等待终止，是优雅关闭而不是立即中断；需要立刻打断并取回未执行任务时用 `shutdownNow()`。
- 21 → 25：`StructuredTaskScope` 的 `ShutdownOnFailure` / `ShutdownOnSuccess` 在 25 已改造成 `open()` + `Joiner`（`Joiner.allSuccessfulOrThrow()` / `anySuccessfulResultOrThrow()`），老代码即使开了 `--enable-preview` 也需改写。

## Version Changes

| 版本 | 变化 | 对本页结论的影响 |
| :-- | :-- | :-- |
| 21 | 虚拟线程正式（JEP 444）；结构化并发首次预览 | 线程成本模型换代，第三代形态可上生产 |
| 21～23 | `synchronized` 内阻塞会 pinning 载体线程 | 该窗口内推荐用 `ReentrantLock` 规避 |
| 24 | JEP 491：`synchronized` 不再 pinning | 上述规避手段不再是主要理由 |
| 25 | `ScopedValue` 正式（JEP 506） | 请求上下文可弃 `ThreadLocal` |
| 25 | `StructuredTaskScope` 第五次预览（JEP 505）：策略类改为 `open()` + `Joiner` | 仍需 `--enable-preview`；按 `ShutdownOnFailure` 写会编译失败 |
| 25 | 源码已无 `-Djdk.tracePinnedThreads`、无 `UseBiasedLocking` | 两套老排障/优化叙事失效 |

## Common Pitfalls

| 现象 | 根因 | 处理 |
| :-- | :-- | :-- |
| 线程数不涨、堆持续上涨 | `newFixedThreadPool` 的无界队列 | 换有界队列 + 明确的拒绝策略 |
| `parallelStream()` 拖慢全局 | 共用 `commonPool`（并行度 = 核数 − 1） | 阻塞型任务改用独立池或虚拟线程 |
| `synchronized` 方法改成块后仍慢 | 临界区里仍有 I/O | 先把慢操作移出，再谈锁优化 |
| `StampedLock` 改造后死锁 | 它不可重入、无 `Condition` | 嵌套加锁场景回退 `ReentrantLock` |
| `new ShutdownOnFailure()` 编译不过 | JDK 25 已移除该策略类 | 改 `StructuredTaskScope.open()` + `Joiner`；STS 仍需 `--enable-preview` |
| 虚拟线程"没变快" | 任务本身 CPU 密集 | 虚拟线程只降低等待成本 |
| `Future.cancel(true)` 没停 | 任务不响应中断 | 在任务内检查中断标志或改用结构化并发 |
| 死锁只在大促出现 | 锁顺序不一致 + 低概率交错 | `jcmd Thread.print` 看循环等待；统一加锁顺序 |

## How to read this subtree

这个目录按**四层阶梯**组织，所以最好的读法是"从下往上，每层带着一个问题读"——不是按书的目录顺序，而是按依赖顺序：

- **想知道"为什么错"**：从 [JMM](/docs/CS/Java/JDK/Concurrency/JMM.md) 起，配 [volatile](/docs/CS/Java/JDK/Concurrency/volatile.md) 与 [VarHandle](/docs/CS/Java/JDK/Concurrency/VarHandle.md)。这一层读完，双检锁、安全发布、`final` 语义都能自己推；想彻底绕开共享，再看 [ThreadLocal](/docs/CS/Java/JDK/Concurrency/ThreadLocal.md) 与 [ScopedValues](/docs/CS/Java/JDK/Concurrency/ScopedValues.md)。
- **想知道"锁怎么实现"**：从 [Parker](/docs/CS/Java/JDK/Concurrency/Parker.md)（JVM 层阻塞原语）到 [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md)（state + 等待队列），再看 [ReentrantLock](/docs/CS/Java/JDK/Concurrency/ReentrantLock.md)、[ReadWriteLock](/docs/CS/Java/JDK/Concurrency/ReadWriteLock.md)、[StampedLock](/docs/CS/Java/JDK/Concurrency/StampedLock.md) 三个上层视图。AQS 读懂，`Semaphore` / `CountDownLatch` 都只是 state 的不同解释；[Phaser](/docs/CS/Java/JDK/Concurrency/Phaser.md) 不走 AQS，而是自己用打包 `long state` + 根共享 `evenQ` / `oddQ` 等待栈实现分层屏障。
- **想知道"任务怎么跑"**：从 [Thread](/docs/CS/Java/JDK/Concurrency/Thread.md) 的七种状态到 [ThreadPoolExecutor](/docs/CS/Java/JDK/Concurrency/ThreadPoolExecutor.md) 的 `ctl` 状态机，再到 [ForkJoinPool](/docs/CS/Java/JDK/Concurrency/ForkJoinPool.md) 的工作窃取；结果的表达走 [Future](/docs/CS/Java/JDK/Concurrency/Future.md) 与 [CompletableFuture](/docs/CS/Java/JDK/Concurrency/CompletableFuture.md)，定时与周期执行见 [sche](/docs/CS/Java/JDK/sche.md)。
- **想知道"Loom 之后怎么写"**：先 [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)（挂载/卸载、载体调度器、pinning 现状），再 [StructuredTaskScope](/docs/CS/Java/JDK/Concurrency/StructuredTaskScope.md) 与 [ScopedValues](/docs/CS/Java/JDK/Concurrency/ScopedValues.md)（作用域化的并发与上下文）。
- **横向对照**：并发容器在 [Collection](/docs/CS/Java/JDK/Collection/Collection.md) 子树（`ConcurrentHashMap`、`CopyOnWriteArrayList`、阻塞队列），OS 层的调度与死锁在 [OS](/docs/CS/OS/OS.md)，C++ 侧对照见 [C++ Concurrency](/docs/CS/C++/Concurrency.md)。

## Links

- [JDK](/docs/CS/Java/JDK/JDK.md)
- [Thread](/docs/CS/Java/JDK/Concurrency/Thread.md)
- [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md)
- [ThreadPoolExecutor](/docs/CS/Java/JDK/Concurrency/ThreadPoolExecutor.md)
- [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)
- [C++ Concurrency](/docs/CS/C++/Concurrency.md)

## References

1. [Java Concurrency in Practice](https://jcip.net/)
2. [Concurrency JSR-166 Interest Site](http://gee.cs.oswego.edu/dl/concurrency-interest/index.html)
3. [The java.util.concurrent Synchronizer Framework](http://gee.cs.oswego.edu/dl/papers/aqs.pdf)
4. [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
5. [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
6. [JEP 505: Structured Concurrency (Fifth Preview)](https://openjdk.org/jeps/505)
7. [JEP 506: Scoped Values](https://openjdk.org/jeps/506)
