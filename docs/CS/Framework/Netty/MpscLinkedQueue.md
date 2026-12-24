## Introduction

MPSC 是 **Multi-Producer, Single-Consumer** 的缩写：任意多个线程可以并发 `offer()`，但**只有一个线程**允许 `poll()`。Netty 的 EventLoop 恰好就是这种访问模式——外部线程往队列里塞任务，唯一的 EventLoop 线程取出并执行——所以无锁队列在这里成立的前提不是「只有一个生产者」，而是「只有一个消费者」。

本页要讲清两件容易混在一起的事：

1. **`PlatformDependent.newMpscQueue()` 这条路径**：它返回的不是 Netty 自己写的队列，而是 JCTools 的数组队列，编译期被 shade 进 `io.netty.util.internal.shaded.org.jctools`
2. **`MpscIntQueue`**：这是 Netty 自己写的一个 **int 专用** MPSC 队列，4.2 里给 `AdaptivePoolingAllocator` 的分段空闲表用

> [!WARNING]
>
> **文件名 `MpscLinkedQueue` 是历史命名：这个类在 4.2.22 里不存在。** 全树搜 `MpscLinkedQueue` 只剩一处注释——`HashedWheelTimer` 里那句「we can make again use of our MpscLinkedQueue」是旧实现留下的残留文字，不是类引用。4.1 时代那个自己写的链式队列已经被 JCTools 的数组队列取代。

## Where MPSC Is Used

全树 `newMpscQueue` 的调用点，每一条都是「多线程塞、单线程取」：

| 调用点 | 队列 | 生产者 | 消费者 |
| :--- | :--- | :--- | :--- |
| `SingleThreadIoEventLoop.newTaskQueue0` | 无界 / 有界 chunked | 任意线程 `execute()` | EventLoop 线程 `pollTask()` |
| `HashedWheelTimer` | 两个无界队列 `timeouts` / `cancelledTimeouts` | 业务线程 | worker 线程 |
| `Recycler`（`createExternalScPool`） | 有界 chunked，转成 `MessagePassingQueue` | 任意线程回收对象 | 对象所属线程取用 |
| `NonStickyEventExecutorGroup` | 无界 | 任意线程 | 组内挑出的单线程 |
| `ManualIoEventLoop` | 无界 | 任意线程 | 手工驱动的线程 |
| `AbstractEpollStreamChannel` | 无界 `spliceQueue` | 任意线程提交 splice | EventLoop 线程 |

模式完全一致：**写侧人多、读侧只有一个人**。这就是 MPSC 的全部适用条件。

## PlatformDependent Factory

<div style="text-align: center;">

![MPSC 队列的选型与无锁前提](./img/mpsc-queue.svg)

</div>

<p style="text-align: center;">图 1. 选型与无锁前提：第一行是「有界 / 无界」的选择，第二行是同一语义的三种底层实现，第三行才是它能无锁的原因——顺序不能倒。</p>

对外是三个静态重载：`newMpscQueue()`（无界）、`newMpscQueue(int maxCapacity)`（有界）、`newMpscQueue(int chunkSize, int maxCapacity)`（指定块大小，`Recycler` 专用）。

```java
    /**
     * Create a new {@link Queue} which is safe to use for multiple producers (different threads) and a single
     * consumer (one thread!).
     */
    public static <T> Queue<T> newMpscQueue(final int maxCapacity) {
        return Mpsc.newMpscQueue(maxCapacity);
    }
```

三个入口都收敛到私有的 `Mpsc` 里，真正的分派在那里：

```java
        static <T> Queue<T> newMpscQueue(final int maxCapacity) {
            // Calculate the max capacity which can not be bigger than MAX_ALLOWED_MPSC_CAPACITY.
            // This is forced by the MpscChunkedArrayQueue implementation as will try to round it
            // up to the next power of two and so will overflow otherwise.
            final int capacity = max(min(maxCapacity, MAX_ALLOWED_MPSC_CAPACITY), MIN_MAX_MPSC_CAPACITY);
            return newChunkedMpscQueue(MPSC_CHUNK_SIZE, capacity);
        }

        static <T> Queue<T> newChunkedMpscQueue(final int chunkSize, final int capacity) {
            if (USE_MPSC_CHUNKED_ARRAY_QUEUE) {
                return new MpscChunkedArrayQueue<T>(chunkSize, capacity);
            }
            return hasJctoolsVarHandle() ?
                    VarHandleQueueHolder.newMpscChunkedQueue(chunkSize, capacity) :
                    new MpscChunkedAtomicArrayQueue<T>(chunkSize, capacity);
        }

        static <T> Queue<T> newMpscQueue() {
            if (USE_MPSC_CHUNKED_ARRAY_QUEUE) {
                return new MpscUnboundedArrayQueue<T>(MPSC_CHUNK_SIZE);
            }
            return hasJctoolsVarHandle() ?
                    VarHandleQueueHolder.newMpscUnboundedQueue(MPSC_CHUNK_SIZE) :
                    new MpscUnboundedAtomicArrayQueue<T>(MPSC_CHUNK_SIZE);
        }
```

### Bounded and Unbounded

两个常量决定边界：

```java
    private static final int MPSC_CHUNK_SIZE =  1024;
    private static final int MIN_MAX_MPSC_CAPACITY =  MPSC_CHUNK_SIZE * 2;
    private static final int MAX_ALLOWED_MPSC_CAPACITY = Pow2.MAX_POW2;
```

所以 `newMpscQueue(maxCapacity)` 传进去的数会先被**双向夹紧**到 `[2048, 2^30]`：

- 传 128 → 实际是 2048（块大小 1024 的两倍是下限）
- 传 `Integer.MAX_VALUE` → 实际是 2^30（上限来自 JCTools 的 `Pow2.MAX_POW2`，再大就会在向上取 2 的幂时溢出）

> [!NOTE]
>
> **「有界」并不等于「固定大小数组」**。chunked 队列按 `chunkSize` 一块一块申请，容量在增长中逼近上限；`offer` 在满时返回 `false`，**不阻塞**。想要「一次分配、永不增长」应该用 `MpscArrayQueue` 系，但 Netty 的 `newMpscQueue` 并不提供那条路径。

### Three Implementations

同一套语义由三种底层技术实现，选谁取决于运行环境：

```java
            if (unsafe == null) {
                logger.debug("org.jctools-core.MpscChunkedArrayQueue: unavailable");
                USE_MPSC_CHUNKED_ARRAY_QUEUE = false;
            } else {
                logger.debug("org.jctools-core.MpscChunkedArrayQueue: available");
                USE_MPSC_CHUNKED_ARRAY_QUEUE = true;
            }
```

```java
    static boolean hasJctoolsVarHandle() {
        return javaVersion() >= 11;
    }
```

- **Unsafe 分支**（`MpscUnboundedArrayQueue` / `MpscChunkedArrayQueue`）：首选。检测方式是让类初始化时去碰一下 `UnsafeAccess.UNSAFE`，成功才用
- **VarHandle 分支**（`MpscUnboundedVarHandleArrayQueue` 等）：Java 11+ 且拿不到 Unsafe 时，用 `VarHandle` 拼同样的语义
- **Atomic 分支**（`MpscUnboundedAtomicArrayQueue` 等）：最后兜底，用 `AtomicLongFieldUpdater` / `AtomicReferenceArray`，语义等价但指令更多

三者行为一致，**性能不一致**。检测发生在 `PlatformDependent` 类初始化时，只做一次；启动日志里那两条 `org.jctools-core.MpscChunkedArrayQueue: available/unavailable` 就是它的痕迹。

### Shading

这些类不是 Netty 写的，源码也不在本仓库：

- 依赖版本在根 `pom.xml` 的 `<jctools.version>4.0.7</jctools.version>`
- `common/pom.xml` 里 `jctools-core` 与 `jctools-core-jdk11` 都是 `<scope>compile</scope>`，注释写明 `Need compile scope to be taken into account by shade plugin`
- shade 配置把 `org.jctools.` 重定位到 `io.netty.util.internal.shaded.org.jctools.`
- `import org.jctools.queues.*` 是**源码里的写法**；打进 jar 后包名已经变了。所以你在运行时看到的类名带 `shaded`，在源码里看到的 import 不带

仓库里 `io/netty/util/internal/shaded/org/jctools/**` 只有占位文件：

```java
package io.netty.util.internal.shaded.org.jctools.queues;

// Placeholder for module-info maven plugin to add the package to the module-info descriptor
class DoNotRemove {
}
```

它的唯一作用是让 module-info 插件把这个包写进模块描述符。**因此本页凡涉及 JCTools 内部算法的部分都不贴源码**——仓库里没有，贴了就是编。

## Consumer Contract

单消费者是**语义前提**，不是建议：

- `poll` / `drain` 只读 `consumerIndex` 并 `lazySet` 推进，**没有 CAS**。两个线程同时 poll 会拿到同一个元素
- `size()` / `isEmpty()` 是「先读 consumer 再读 producer」的保守估计，注释明确写着 `inherently racy`
- Netty 只在 `pollTask()` 里加 `assert inEventLoop()` 兜住——**默认关闭断言时不检查**，破坏契约是静默的

## Event Loop Task Queue

### Selection

`SingleThreadIoEventLoop` 覆写了 `newTaskQueue`，按 `maxPendingTasks` 二选一：

```java
    @Override
    protected Queue<Runnable> newTaskQueue(int maxPendingTasks) {
        return newTaskQueue0(maxPendingTasks);
    }

    protected static Queue<Runnable> newTaskQueue0(int maxPendingTasks) {
        // This event loop never calls takeTask()
        return maxPendingTasks == Integer.MAX_VALUE ? PlatformDependent.<Runnable>newMpscQueue()
                : PlatformDependent.<Runnable>newMpscQueue(maxPendingTasks);
    }
```

`// This event loop never calls takeTask()` 这句注释解释了为什么敢用非阻塞队列：EventLoop 的循环是 select → 处理 IO → 跑任务，**从不阻塞等任务**，所以不需要 `BlockingQueue` 提供的「空则挂起」。有界的意义也随之变成「满了就拒，让上层看见背压」。

对照一下：`SingleThreadEventExecutor` 的**默认**实现反而是阻塞队列——

```java
    protected Queue<Runnable> newTaskQueue(int maxPendingTasks) {
        return new LinkedBlockingQueue<Runnable>(maxPendingTasks);
    }
```

不覆写的子类（比如某些老的自定义 executor）走的是 `LinkedBlockingQueue`，它是 MPMC + 加锁的。**MPSC 不是 EventLoop 的必然属性，是 Netty 4.2 的 IO 事件循环特意选的。**

### Producer Path

```java
    protected void addTask(Runnable task) {
        ObjectUtil.checkNotNull(task, "task");
        if (!offerTask(task)) {
            reject(task);
        }
    }

    final boolean offerTask(Runnable task) {
        if (isShutdown()) {
            reject();
        }
        return taskQueue.offer(task);
    }
```

生产者路径上只有一次 `offer`：

- 先查 `isShutdown()`，已关就直接走拒绝，**不浪费一次入队**
- `offer` 返回 `false` 说明有界队列满了 → `reject(task)` → `RejectedExecutionHandler`，默认实现是抛 `RejectedExecutionException`
- **没有自旋重试**。JCTools 的 `offer` 内部已经有 CAS 重试，外层再套一层只会掩盖背压

### Consumer Path

```java
    protected Runnable pollTask() {
        assert inEventLoop();
        return pollTaskFrom(taskQueue);
    }
```

```java
    protected static Runnable pollTaskFrom(Queue<Runnable> taskQueue) {
        for (;;) {
            Runnable task = taskQueue.poll();
            if (task != WAKEUP_TASK) {
                return task;
            }
        }
    }
```

`pollTaskFrom` 里那个 `WAKEUP_TASK` 是**唤醒哨兵**：别的线程想让 EventLoop 从 `select` 里醒来，就往队列里塞一个空任务再 `selector.wakeup()`。这种「用队列本身当唤醒通道」的做法，正是无锁队列敢替代 `BlockingQueue` 的底气——**唤醒不需要队列提供阻塞能力**。

## MpscIntQueue

`io.netty.util.concurrent.MpscIntQueue` 是 4.2 里 Netty **自己实现**的 MPSC 队列，和上面 JCTools 那条路完全无关。它是给 `AdaptivePoolingAllocator` 的分段空闲表用的（见 [memory](/docs/CS/Framework/Netty/memory.md)）。

### Why Primitives

`AdaptivePoolingAllocator` 的空闲表里存的是**段下标**（`int`），不是对象：

- 用 `Queue<Integer>` 每条都要装箱 → 一个 `Integer` 对象 + 一个数组槽引用
- 用 `int[]` + 索引协议 → 零对象、零 GC 压力

接口的最小创建方式是：

```java
    static MpscIntQueue create(int size, int emptyValue) {
        return new MpscAtomicIntegerArrayQueue(size, emptyValue);
    }
```

容量会被向上取 2 的幂（`MathUtil.safeFindNextPositivePowerOfTwo`），于是下标运算又能用 `& mask`。

### Empty Sentinel

队列不返回 `null`（基本类型没有 null），所以**用一个「空值」当哨兵**：

- `poll()` 在空队列上返回 `emptyValue`
- `offer(emptyValue)` 直接抛 `IllegalArgumentException`——「往队列里塞空值」会把「空」和「有值」混淆
- 构造时把整个数组 `lazySet` 成 `emptyValue`；最后用一次 `getAndSet(end, emptyValue)` 当全屏障，保证初始化对其他线程可见

`AdaptivePoolingAllocator` 传的是 `SizeClassedChunk.FREE_LIST_EMPTY`，一个不可能与真实段下标冲突的负数。

### offer

```java
        @Override
        public boolean offer(int value) {
            if (value == emptyValue) {
                throw new IllegalArgumentException("Cannot offer the \"empty\" value: " + emptyValue);
            }
            // use a cached view on consumer index (potentially updated in loop)
            final int mask = this.mask;
            long producerLimit = this.producerLimit;
            long pIndex;
            do {
                pIndex = producerIndex;
                if (pIndex >= producerLimit) {
                    final long cIndex = consumerIndex;
                    producerLimit = cIndex + mask + 1;
                    if (pIndex >= producerLimit) {
                        // FULL :(
                        return false;
                    } else {
                        // update producer limit to the next index that we must recheck the consumer index
                        // this is racy, but the race is benign
                        PRODUCER_LIMIT.lazySet(this, producerLimit);
                    }
                }
            } while (!PRODUCER_INDEX.compareAndSet(this, pIndex, pIndex + 1));
            /*
             * NOTE: the new producer index value is made visible BEFORE the element in the array. If we relied on
             * the index visibility to poll() we would need to handle the case where the element is not visible.
             */
            // Won CAS, move on to storing
            final int offset = (int) (pIndex & mask);
            lazySet(offset, value);
            // AWESOME :)
            return true;
        }
```

三处设计：

- **`producerLimit` 是批量缓存**：生产者抢到一批槽位后，把「最多能写到哪」缓存本地，这一批内不再读 `consumerIndex`（跨缓存行的 volatile 读）。`producerLimit` 过期了才重新算一次，注释说这个竞争 `benign`
- **先推进索引、再写元素**：`PRODUCER_INDEX` 的 CAS 在前，`lazySet(offset, value)` 在后。这直接决定了 `poll()` 必须处理「索引已前进但元素还没写进去」的中间态
- **`lazySet` 而不是 `set`**：元素存储不需要立即可见，`poll()` 那边会重试

### poll

```java
        @Override
        public int poll() {
            final long cIndex = consumerIndex;
            final int offset = (int) (cIndex & mask);
            // If we can't see the next available element we can't poll
            int value = get(offset);
            if (emptyValue == value) {
                /*
                 * NOTE: Queue may not actually be empty in the case of a producer (P1) being interrupted after
                 * winning the CAS on offer but before storing the element in the queue. Other producers may go on
                 * to fill up the queue after this element.
                 */
                if (cIndex != producerIndex) {
                    do {
                        value = get(offset);
                    } while (emptyValue == value);
                } else {
                    return emptyValue;
                }
            }
            lazySet(offset, emptyValue);
            CONSUMER_INDEX.lazySet(this, cIndex + 1);
            return value;
        }
```

这段是整个类最值得读的地方，它把「单消费者」换来的东西全展示出来了：

- **读侧没有一次 CAS**：`consumerIndex` 用 `lazySet` 推进，只有写侧才有 `compareAndSet`
- **空值不等于空队列**：`cIndex != producerIndex` 说明索引已经前进、元素还没落盘，于是**自旋等元素出现**。这是 offer 里「先索引后元素」的必然代价，源码注释把场景写得很清楚（P1 赢了 CAS 但被中断，其他生产者继续填）
- **`cIndex == producerIndex` 才敢返回 `emptyValue`**：这是唯一能判定「真空」的条件
- 消费后把槽位写回 `emptyValue`，让下一圈 `offer` 写进这个位置时不会和旧值混淆

> [!NOTE]
>
> 自旋那段 `do { value = get(offset); } while (emptyValue == value);` 是**没有退避的死等**。前提是「赢下 CAS 的生产者一定会把元素写进去」——如果生产者线程在赢 CAS 之后被 `Thread.stop` 或崩溃，消费者就会**永久卡在这里**。这是 MPSC 队列在「生产者可能中途死亡」场景下的固有风险，Netty 接受它，因为 EventLoop 里没有这种生产者。

### drain and fill

两个批量方法都是「一次 CAS 占一段，再逐个搬」：

- **`drain(limit, consumer)`**：从 `consumerIndex` 连续取，遇到 `emptyValue` 就停，返回实际取出数。`lazySet` 推进 `consumerIndex`，注释说明这里的 store 可以弱化成 plain store
- **`fill(limit, supplier)`**：一次 CAS 抢 `actualLimit = min(available, limit)` 个槽，再逐个 `lazySet` 写入。**这是「填满空闲表」的批量入口**，避免每个元素一次 CAS

批量接口存在的原因很直接：`AdaptivePoolingAllocator` 空闲表增长/回收时是成批操作的，逐条 `offer` 会把 CAS 成本放大到元素个数。

### size and isEmpty

两者都是**估计值**，注释里明确写了 `inherently racy`：

- `isEmpty()` 先读 `consumerIndex` 再读 `producerIndex`，保证判断「空」时是保守的（可能漏判刚入队的元素，但不会误判非空）
- `size()` 循环读两边索引直到自洽，仍然只是估计——**不要拿它做容量判断**，它的用途是监控和调试

## Cache Line Padding

JCTools 的队列分 padded / unpadded 两套：头部索引与尾部索引**各占一条缓存行**。

原因：`producerIndex` 被所有生产者 CAS、`consumerIndex` 被消费者推进。若两个字段落在同一条 64 字节缓存行里，生产者每次 CAS 都会把消费者的缓存行弄失效（伪共享），CAS 的代价成倍上升。padding 用几十字节的空字段把二者隔开，**拿内存换 CAS 吞吐**。

`unpadded` 变体（`MpscUnpaddedArrayQueue` 等）去掉这段填充，用于「内存比吞吐更敏感」的场合。`MpscIntQueue` 没有做 padding——它的字段声明就是裸的三个 `volatile long`，因为 `AdaptivePoolingAllocator` 的空闲表争用没有 EventLoop 任务队列那么极端。

## Failure Modes

- **两个线程 poll 同一个队列**：会取到同一个元素，且没有任何异常。断言默认关闭，线上表现是「任务被执行两次」或「元素凭空消失」
- **把 MPSC 当 MPMC 用**：`newTaskQueue` 覆写错了、或自定义 executor 里多个线程 `takeTask()`，都会踩到上面那条
- **无界队列 + 无上限 `maxPendingTasks`**：`execute()` 永不拒绝，业务侧提交风暴直接吃满内存。要背压就传一个有限值
- **有界队列但没配 `RejectedExecutionHandler`**：默认 `RejectedExecutionHandler` 抛异常，而异常发生在**调用方线程**（`execute()` 的调用处），不在 EventLoop 里
- **拿 `size()` 做容量判断**：它是估计值，边界处会误判；有界队列满不满只能信 `offer` 的返回值
- **依赖 `MpscIntQueue.poll()` 的自旋**：生产者若中途死亡，消费者会永久自旋，没有任何超时
- **以为 `newMpscQueue()` 每次返回同一个实现**：Unsafe / VarHandle / Atomic 三选一取决于运行环境，跨环境性能差异明显，benchmark 要在目标环境跑

## Version Changes

| 变化 | 影响 |
| :--- | :--- |
| Netty 自写的 `MpscLinkedQueue` 被移除 | 页名成为历史名词；只剩 `HashedWheelTimer` 注释里的残留文字 |
| 队列统一走 `PlatformDependent.newMpscQueue()` | 依赖 JCTools 4.0.7，编译期 shade 改名 |
| 新增 VarHandle 实现分支 | Java 11+ 且无 Unsafe 时不再退化到 Atomic 版本 |
| 新增 `MpscIntQueue` | int 专用、无装箱，服务 `AdaptivePoolingAllocator` |
| `SingleThreadIoEventLoop` 覆写 `newTaskQueue` | IO 事件循环用 MPSC；`SingleThreadEventExecutor` 默认仍是 `LinkedBlockingQueue` |

## Links

- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [EventLoop](/docs/CS/Framework/Netty/EventLoop.md)
- [HashedWheelTimer](/docs/CS/Framework/Netty/HashedWheelTimer.md)
- [memory](/docs/CS/Framework/Netty/memory.md)
- [Future](/docs/CS/Framework/Netty/Future.md)
- [Framework 总索引](/docs/CS/Framework/README.md)

## References

1. [JCTools (GitHub)](https://github.com/JCTools/JCTools)
2. [Netty 4.2 Javadoc - PlatformDependent](https://netty.io/4.2/api/io/netty/util/internal/PlatformDependent.html)
3. [Netty 4.2 Javadoc - MpscIntQueue](https://netty.io/4.2/api/io/netty/util/concurrent/MpscIntQueue.html)
4. [Netty Source (GitHub)](https://github.com/netty/netty)
