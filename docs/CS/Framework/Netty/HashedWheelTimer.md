## Introduction

`HashedWheelTimer` 是 Netty `common` 包里唯一的通用定时器：**一个 worker 线程 + 一个哈希时间轮**，把「海量、精度要求不高」的超时管理从 O(log n) 的堆降成 O(1) 的数组定位。它和事件循环没有关系，`IdleStateHandler` 之类的组件走的是 `ctx.executor().schedule(...)`，不是它。

读这篇要抓住三件事：**槽位怎么算**（`deadline / tickDuration` 再 `& mask`）、**还剩几圈**（`remainingRounds` 把大于一圈的延迟摊到后续圈）、**任务在哪跑**（4.2 起可以交给 `taskExecutor`，不再强制在 worker 线程里）。第三点是 4.2 相对旧资料最容易读错的地方，本文按本地 `netty-4.2.22.Final` 源码取证。

## Timer and Timeout

三接口一个实现类，职责切得很干净：`Timer` 是调度入口，`Timeout` 是句柄，`TimerTask` 是任务体。

`Timer` 只有两个方法：`newTimeout(TimerTask task, long delay, TimeUnit unit)` 与 `Set<Timeout> stop()`。

`Timeout` 暴露 `timer()` / `task()` / `isExpired()` / `isCancelled()` / `cancel()`——**句柄本身就是状态载体**，没有额外的查询接口。

### TimerTask

```java
public interface TimerTask {

    /**
     * Executed after the delay specified with
     * {@link Timer#newTimeout(TimerTask, long, TimeUnit)}.
     *
     * @param timeout a handle which is associated with this task
     */
    void run(Timeout timeout) throws Exception;

    /**
     * Called for {@link TimerTask}s that are successfully canceled via {@link Timeout#cancel()}. Overriding this
     * method allows to for example run some cleanup.
     *
     * @param timeout a handle which is associated with this task
     */
    default void cancelled(Timeout timeout) {
        // By default do nothing.
    }
}
```

### Cancellation Hook

`cancelled(Timeout)` 是第二个回调，默认空实现。它解决的是「取消之后的清理」，有三点必须知道：

- `cancel()` 只把状态改成 `ST_CANCELLED` 并把句柄丢进 `cancelledTimeouts` 队列，**真正的摘链发生在下一个 tick**
- 摘链时调用 `task.cancelled(this)`，业务可以在这里释放自己挂在任务上的资源
- 它由 worker 线程调用，**不要在里面做阻塞操作**，否则整个轮子都被拖慢

只讲 `run(Timeout)` 的旧资料会漏掉这个钩子，结果就是「取消了但资源没释放」。

## Why a Wheel

定时器的常见实现有三类，选择取决于「任务数量 × 精度要求」：

| 实现 | 插入 | 取最近到期 | 适用 |
| :--- | :--- | :--- | :--- |
| `PriorityQueue` / `DelayQueue` | O(log n) | O(log n) | 任务数少、精度要求高 |
| `ScheduledThreadPoolExecutor` | O(log n) + 线程池开销 | O(log n) | 通用，Netty 的 `EventLoop` 调度就用它 |
| 哈希时间轮 | O(1) | 每 tick O(桶内条数) | 海量超时、精度容忍一个 tick |

时间轮把「时间」离散成固定长度的刻度（`tickDuration`），把「延迟」映射成「槽号 + 圈数」。因为槽号是数组下标，插入不需要比较大小；因为每 tick 只扫一个槽，到期处理也不需要全局排序。代价是**精度被 tick 量化**——延迟 1ms 的任务在 100ms 的轮子上最坏要等 100ms。

Netty 选它，是因为连接超时、重连退避这类场景的共同特征是「数量大、差几十毫秒无所谓」。

## HashedWheelTimer

<div style="text-align: center;">

![时间轮的结构与一个 tick](./img/hashed-wheel.svg)

</div>

<p style="text-align: center;">图 1. 时间轮结构与一个 tick：上行是静态结构，中行是提交怎么落地，下行是 worker 每格做的四件事。</p>

整体是「一个数组 + 一个指针 + 两个无锁队列」：

- `wheel[]`：长度是 2 的幂，默认 512 个槽，每槽一条双向链表
- `tick`：worker 的圈内计数，只增不减；数组下标是 `(int) (tick & mask)`
- `timeouts` / `cancelledTimeouts`：两个 MPSC 队列，业务线程与 worker 之间唯一的交界面
- `taskExecutor`：4.2 新增，决定任务体最终在哪执行

### Construction

最内层构造器有七个参数，其余五个都往它收敛：

```java
    public HashedWheelTimer(
            ThreadFactory threadFactory,
            long tickDuration, TimeUnit unit, int ticksPerWheel, boolean leakDetection,
            long maxPendingTimeouts, Executor taskExecutor) {
```

| 参数 | 缺省值来源 | 说明 |
| :--- | :--- | :--- |
| `threadFactory` | `Executors.defaultThreadFactory()` | worker 线程的工厂 |
| `tickDuration` | `100` + `MILLISECONDS` | 刻度长度 |
| `ticksPerWheel` | `512` | 槽数，向上取 2 的幂 |
| `leakDetection` | `true` | 只有置 `false` 且 worker 是守护线程时才不跟踪 |
| `maxPendingTimeouts` | `-1` | `<= 0` 表示不限 |
| `taskExecutor` | `ImmediateExecutor.INSTANCE` | **4.2 才有**，决定任务体执行线程 |

所以 `new HashedWheelTimer()` 的实际形态是「100ms 刻度 × 512 槽 × 默认线程工厂 × 就地执行」。51.2 秒以内的延迟都落在一圈之内，更长的靠圈数摊。

构造器的核心几步：

```java
        // Normalize ticksPerWheel to power of two and initialize the wheel.
        wheel = createWheel(ticksPerWheel);
        mask = wheel.length - 1;

        // Convert tickDuration to nanos.
        long duration = unit.toNanos(tickDuration);

        // Prevent overflow.
        if (duration >= Long.MAX_VALUE / wheel.length) {
            throw new IllegalArgumentException(String.format(
                    "tickDuration: %d (expected: 0 < tickDuration in nanos < %d",
                    tickDuration, Long.MAX_VALUE / wheel.length));
        }

        if (duration < MILLISECOND_NANOS) {
            logger.warn("Configured tickDuration {} smaller than {}, using 1ms.",
                        tickDuration, MILLISECOND_NANOS);
            this.tickDuration = MILLISECOND_NANOS;
        } else {
            this.tickDuration = duration;
        }

        workerThread = threadFactory.newThread(worker);

        leak = leakDetection || !workerThread.isDaemon() ? leakDetector.track(this) : null;

        this.maxPendingTimeouts = maxPendingTimeouts;
```

### Wheel Normalization

槽数必须是 2 的幂，这样才能用 `& mask` 代替 `%`：

```java
    private static HashedWheelBucket[] createWheel(int ticksPerWheel) {
        ticksPerWheel = MathUtil.findNextPositivePowerOfTwo(ticksPerWheel);

        HashedWheelBucket[] wheel = new HashedWheelBucket[ticksPerWheel];
        for (int i = 0; i < wheel.length; i ++) {
            wheel[i] = new HashedWheelBucket();
        }
        return wheel;
    }
```

传 300 会得到 512，传 512 还是 512。槽数直接决定两件事：内存（每槽一个 `HashedWheelBucket` 对象）和「一圈能覆盖多长时间」。槽数越大，同样精度下能覆盖的延迟跨度越长，但每 tick 扫到的桶里任务更分散——**没有免费的覆盖范围**。

### Tick Floor

`tickDuration` 小于 1ms 会被**静默拉回 1ms**（只打一条 warn）。原因是 worker 用 `Thread.sleep(...)` 对齐刻度，平台 sleep 的粒度不足以支撑亚毫秒。所以**不要指望靠压这个参数拿到更细的精度**，需要更准就应该换实现。

另外有个溢出保护：`duration >= Long.MAX_VALUE / wheel.length` 直接抛 `IllegalArgumentException`——内部按纳秒算 deadline，刻度 × 槽数会溢出。

### Instance Cap

`INSTANCE_COUNT_LIMIT = 64`，超过就**打一次**错误日志（`WARNED_TOO_MANY_INSTANCES` 保证只报一次）：

```java
        if (INSTANCE_COUNTER.incrementAndGet() > INSTANCE_COUNT_LIMIT &&
            WARNED_TOO_MANY_INSTANCES.compareAndSet(false, true)) {
            reportTooManyInstances();
        }
```

日志原文很直白：`HashedWheelTimer is a shared resource that must be reused across the JVM, so that only a few instances are created.` 每个实例至少占一个线程 + 一套 512 槽数组，按连接新建就是灾难。

计数器在 `stop()` 和 `finalize()` 里递减；`finalize` 只是兜底——正常路径必须显式 `stop()`，因为 worker 默认不是守护线程，JVM 会退不出去。

## newTimeout

创建超时的全部逻辑都在这个方法里，包括三个容易被忽略的边界。

```java
        long pendingTimeoutsCount = pendingTimeouts.incrementAndGet();

        if (maxPendingTimeouts > 0 && pendingTimeoutsCount > maxPendingTimeouts) {
            pendingTimeouts.decrementAndGet();
            throw new RejectedExecutionException("Number of pending timeouts ("
                + pendingTimeoutsCount + ") is greater than or equal to maximum allowed pending "
                + "timeouts (" + maxPendingTimeouts + ")");
        }

        try {
            start();
        } catch (Throwable cause) {
            pendingTimeouts.decrementAndGet();
            throw cause;
        }

        // Add the timeout to the timeout queue which will be processed on the next tick.
        // During processing all the queued HashedWheelTimeouts will be added to the correct HashedWheelBucket.
        long deadline = System.nanoTime() + unit.toNanos(delay) - startTime;

        // Guard against overflow.
        if (delay > 0 && deadline < 0) {
            deadline = Long.MAX_VALUE;
        }
        HashedWheelTimeout timeout = new HashedWheelTimeout(this, task, deadline);
        timeouts.add(timeout);

        // stop() might have been called after start() returned, in which case the worker might have already drained
        // the timeouts queue for the last time. If we can still cancel the timeout it was neither expired nor returned
        // by stop(), so reject it as if start() had failed.
        if (WORKER_STATE_UPDATER.get(this) == WORKER_STATE_SHUTDOWN &&
                timeout.compareAndSetState(HashedWheelTimeout.ST_INIT, HashedWheelTimeout.ST_CANCELLED)) {
            pendingTimeouts.decrementAndGet();
            throw new IllegalStateException("cannot be started once stopped");
        }
        return timeout;
```

### Deadline

`deadline` 存的是**相对 `startTime` 的纳秒偏移**，不是绝对时间戳。这样后续所有比较都在同一时钟基准上进行，不受系统时间调整影响（用的是 `System.nanoTime()`，单调时钟）。

溢出用一条很具体的规则兜住：`delay > 0` 但算出来的 `deadline < 0` 说明加爆了，直接置 `Long.MAX_VALUE`——效果是「近似无限期」，排在最后一圈。

### Pending Cap and Shutdown Race

两个边界：

- **`maxPendingTimeouts` 是准入控制**，超了抛 `RejectedExecutionException` 并回滚计数。它是防止「业务把定时器当无界队列」的唯一闸门
- **`stop()` 与 `newTimeout()` 的竞态被显式处理**：先入队再检查状态，若此刻已经 SHUTDOWN 且还能把状态从 `ST_INIT` 改成 `ST_CANCELLED`，说明这条既没跑也没被 `stop()` 返回，于是回滚计数并抛 `IllegalStateException("cannot be started once stopped")`。否则就是一条**永远不会触发**的超时被静默接受

`start()` 是惰性的：构造时只建线程不启动，第一次 `newTimeout` 才真正 `workerThread.start()`，然后自旋等 `startTime` 初始化完成（`startTimeInitialized` 这个 `CountDownLatch` 就是给这里用的）。所以「建了但没用」的定时器不占线程。

## Worker

### The Loop

worker 的一次循环做四件事，顺序有讲究：

```java
            // Initialize the startTime.
            startTime = System.nanoTime();
            if (startTime == 0) {
                // We use 0 as an indicator for the uninitialized value here, so make sure it's not 0 when initialized.
                startTime = 1;
            }

            // Notify the other threads waiting for the initialization at start().
            startTimeInitialized.countDown();

            do {
                final long deadline = waitForNextTick();
                if (deadline > 0) {
                    int idx = (int) (tick & mask);
                    processCancelledTasks();
                    HashedWheelBucket bucket =
                            wheel[idx];
                    transferTimeoutsToBuckets();
                    bucket.expireTimeouts(deadline);
                    tick++;
                }
            } while (WORKER_STATE_UPDATER.get(HashedWheelTimer.this) == WORKER_STATE_STARTED);
```

顺序是「清取消 → 取桶 → 搬新任务 → 到期」：

- **先 `processCancelledTasks()`**：把上一 tick 里被取消的句柄摘链，避免它们在本轮到期检查里再走一遍
- **再 `transferTimeoutsToBuckets()`**：本 tick 新提交的超时被放进各自的桶。它排在取桶之后，意味着**本 tick 刚搬进来的任务可以立刻到期**（否则永远慢一拍）
- **`bucket.expireTimeouts(deadline)`** 用的是搬完之后的状态
- `deadline <= 0` 表示收到关闭信号（`Long.MIN_VALUE` 溢出成负值），跳过本轮

`startTime == 0` 那个特判是因为 0 被当作「未初始化」的标记，`System.nanoTime()` 恰好返回 0 的概率极低但不能不管。

### Sleep Until Next Tick

```java
                long sleepTimeMs = (deadline - currentTime + 999999) / 1000000;

                if (sleepTimeMs <= 0) {
                    if (currentTime == Long.MIN_VALUE) {
                        return -Long.MAX_VALUE;
                    } else {
                        return currentTime;
                    }
                }

                // Check if we run on windows, as if that's the case we will need
                // to round the sleepTime as workaround for a bug that only affect
                // the JVM if it runs on windows.
                //
                // See https://github.com/netty/netty/issues/356
                if (PlatformDependent.isWindows()) {
                    sleepTimeMs = sleepTimeMs / 10 * 10;
                    if (sleepTimeMs == 0) {
                        sleepTimeMs = 1;
                    }
                }
```

三个细节：

- `+ 999999) / 1000000` 是**向上取整到毫秒**，保证不会因为截断提前醒
- Windows 上把毫秒数**向下取整到 10 的倍数**（`sleepTimeMs / 10 * 10`），绕 JVM 在 Windows 上 `Thread.sleep` 的精度问题（源码挂了 issue 356）；归零则抬回 1ms
- `Long.MIN_VALUE` 是关闭信号哨兵，返回值刻意改成 `-Long.MAX_VALUE`，以免和「时间恰好是 Long.MIN_VALUE」混淆

`Thread.sleep` 被中断时先看状态：已经 SHUTDOWN 就返回哨兵退出，否则吞掉中断继续等——**worker 只有一个退出条件**，业务线程 `interrupt` 它不会中断任何任务。

### Transfer

```java
        private void transferTimeoutsToBuckets() {
            // transfer only max. 100000 timeouts per tick to prevent a thread to stale the workerThread when it just
            // adds new timeouts in a loop.
            for (int i = 0; i < 100000; i++) {
                HashedWheelTimeout timeout = timeouts.poll();
                if (timeout == null) {
                    // all processed
                    break;
                }
                if (timeout.state() == HashedWheelTimeout.ST_CANCELLED) {
                    // Was cancelled in the meantime.
                    continue;
                }

                long calculated = timeout.deadline / tickDuration;
                timeout.remainingRounds = (calculated - tick) / wheel.length;

                final long ticks = Math.max(calculated, tick); // Ensure we don't schedule for past.
                int stopIndex = (int) (ticks & mask);

                HashedWheelBucket bucket = wheel[stopIndex];
                bucket.addTimeout(timeout);
            }
        }
```

这段是整个类的算法核心，四个量：

1. **`calculated = deadline / tickDuration`**：deadline 换算成「第几个 tick 到期」
2. **`remainingRounds = (calculated - tick) / wheel.length`**：还要转几圈，`wheel.length` 就是一圈的 tick 数
3. **`ticks = Math.max(calculated, tick)`**：**防过期任务的补丁**。若 deadline 已经过去（业务线程算 deadline 与搬进桶之间隔了几个 tick），直接按当前 tick 落槽，让它在本次扫描里立刻到期，而不是扔进一个已经走过的槽白等一圈
4. **`stopIndex = ticks & mask`**：落槽

`100000` 的硬上限注释写得很明确：防止「有人在循环里疯狂 `newTimeout`」把 worker 饿死。代价是极端情况下新任务会滞留队列到下一 tick——一个 tick 内提交超过 10 万条超时，就要接受这份排队延迟。

### Cancellation Drain

```java
        private void processCancelledTasks() {
            for (;;) {
                HashedWheelTimeout timeout = cancelledTimeouts.poll();
                if (timeout == null) {
                    // all processed
                    break;
                }
                try {
                    timeout.removeAfterCancellation();
                } catch (Throwable t) {
                    if (logger.isWarnEnabled()) {
                        logger.warn("An exception was thrown while process a cancellation task", t);
                    }
                }
            }
        }
```

取消不设上限（和搬移不同），因为每条 `cancel()` 都必须被兑现，否则链表里永远留着垃圾。`removeAfterCancellation()` 做两件事：摘链、回调 `task.cancelled(this)`。

`catch Throwable` 包住单条，保证一条业务回调抛异常不会让整个队列卡死。

## HashedWheelTimeout

### State

句柄自己就是状态机，三个状态用 `AtomicIntegerFieldUpdater` 维护，避免每个对象多一个 `AtomicInteger` 字段的开销：

```java
        private static final int ST_INIT = 0;
        private static final int ST_CANCELLED = 1;
        private static final int ST_EXPIRED = 2;
```

合法迁移只有两条：`ST_INIT → ST_CANCELLED`（取消）和 `ST_INIT → ST_EXPIRED`（到期）。两条都用 `compareAndSet`，所以**取消与到期谁先赢谁生效**，不存在「取消了还被执行」。

它同时还实现了 `Runnable`，这直接对应 4.2 的 `taskExecutor` 机制。

### cancel

```java
        public boolean cancel() {
            // only update the state it will be removed from HashedWheelBucket on next tick.
            if (!compareAndSetState(ST_INIT, ST_CANCELLED)) {
                return false;
            }
            // If a task should be canceled we put this to another queue which will be processed on each tick.
            // So this means that we will have a GC latency of max. 1 tick duration which is good enough. This way
            // we can make again use of our MpscLinkedQueue and so minimize the locking / overhead as much as possible.
            timer.cancelledTimeouts.add(this);
            return true;
        }
```

取消是**延迟生效**的：状态立刻变，但链表里的节点要等下一次 `processCancelledTasks()`。源码注释自己给出了代价——「GC 延迟最多一个 tick」。这是拿「取消后对象多活一会儿」换「取消路径完全无锁」。

若一个 tick 内取消大量任务，`cancelledTimeouts` 会瞬时堆积；但它们不影响到期判断，因为 `expireTimeouts` 里对 `remainingRounds > 0` 的分支会先判 `isCancelled()`。

### expire

```java
        public void expire() {
            if (!compareAndSetState(ST_INIT, ST_EXPIRED)) {
                return;
            }

            try {
                remove();
                timer.taskExecutor.execute(this);
            } catch (Throwable t) {
                if (logger.isWarnEnabled()) {
                    logger.warn("An exception was thrown while submit " + TimerTask.class.getSimpleName()
                            + " for execution.", t);
                }
            }
        }

        @Override
        public void run() {
            try {
                task.run(this);
            } catch (Throwable t) {
                if (logger.isWarnEnabled()) {
                    logger.warn("An exception was thrown by " + TimerTask.class.getSimpleName() + '.', t);
                }
            }
        }
```

**这是 4.2 与旧资料差异最大的地方**：

- 旧实现里 `expire()` 直接调 `task.run(this)`，任务体和到期扫描在同一个 worker 线程上串行
- 4.2 插入了 `taskExecutor.execute(this)`，任务体变成一次「提交」，`run()` 成为提交后的执行体

当 `taskExecutor` 是默认的 `ImmediateExecutor.INSTANCE` 时，`execute` 就是就地 `run()`——行为与旧版等价，没有额外开销。**默认配置下不必担心这层间接**；只有显式换执行器（比如独立线程池）时才获得「慢任务不拖住 worker」的性质。

单条任务的异常在 `run()` 里被 `catch Throwable` 吞掉并记 warn，所以**一条任务抛异常不会让整个时间轮停摆**，也不会传播到 `newTimeout` 的调用方。

### remove

```java
        private void remove() {
            HashedWheelBucket bucket = this.bucket;
            if (bucket != null) {
                bucket.remove(this);
            }
            timer.pendingTimeouts.decrementAndGet();
        }
        void removeAfterCancellation() {
            remove();
            task.cancelled(this);
        }
```

`pendingTimeouts` 的递减只发生在这里和 `stop()`——所以 `pendingTimeouts()` 读到的是「还没到期也没取消」的数量，可以拿它做容量监控。

## HashedWheelBucket

### Expiring a Bucket

```java
        public void expireTimeouts(long deadline) {
            HashedWheelTimeout timeout = head;

            // process all timeouts
            while (timeout != null) {
                HashedWheelTimeout next = timeout.next;
                if (timeout.remainingRounds <= 0) {
                    if (timeout.deadline <= deadline) {
                        timeout.expire();
                    } else {
                        // The timeout was placed into a wrong slot. This should never happen.
                        throw new IllegalStateException(String.format(
                                "timeout.deadline (%d) > deadline (%d)", timeout.deadline, deadline));
                    }
                } else if (!timeout.isCancelled()) {
                    timeout.remainingRounds --;
                }
                timeout = next;
            }
        }
```

三种情形：

- **圈数已归零且 deadline 到了**：`expire()`
- **圈数已归零但 deadline 没到**：抛 `IllegalStateException`。这属于**内部不变量被打破**（算槽位时把任务放错了桶），不是业务能触发的错误——源码注释直接写着 `This should never happen`
- **还有圈数**：`remainingRounds--`，留在桶里等下一圈

注意 `next` 在循环头就取下来，因为 `expire()` 会摘链把 `timeout.next` 置空。这是链表遍历中删除节点的标准写法。

### Unlink

`remove(HashedWheelTimeout)` 摘除双向链表节点后，把 `prev` / `next` / `bucket` **全部置 null**：

```java
            // null out prev, next and bucket to allow for GC.
            timeout.prev = null;
            timeout.next = null;
            timeout.bucket = null;
```

不置 null 的话，已到期的句柄会被前驱/后继互相引用住，等于白等一次 GC。动机与 `MpscLinkedQueue` 里 `lazySet(null)` 完全相同：**链式结构必须主动切断引用**。

## Task Executor

换上非默认执行器是这个能力唯一起作用的场景：

| 选择 | 行为 | 适用 |
| :--- | :--- | :--- |
| `ImmediateExecutor.INSTANCE`（默认） | 在 worker 线程就地跑 | 任务体极短（改状态、置标志位） |
| 独立 `ExecutorService` | 任务体交给别的线程 | 任务体可能阻塞 / 可能耗时 |

一旦任务体交给独立线程池，就要自己负责它的关闭——构造器 javadoc 明确写了 `The caller is responsible to shutdown the {@link Executor} once it is not needed anymore.`。`stop()` **不会**帮你关这个执行器。

## stop

`stop()` 是一个同步阻塞的完整关闭流程：

```java
        try {
            boolean interrupted = false;
            while (workerThread.isAlive()) {
                workerThread.interrupt();
                try {
                    workerThread.join(100);
                } catch (InterruptedException ignored) {
                    interrupted = true;
                }
            }

            if (interrupted) {
                Thread.currentThread().interrupt();
            }
        } finally {
            INSTANCE_COUNTER.decrementAndGet();
            if (leak != null) {
                boolean closed = leak.close(this);
                assert closed;
            }
        }
```

要点：

- **`stop()` 不能在 worker 线程里调**（入口直接抛 `IllegalStateException`），否则就是自己 join 自己
- 循环 `interrupt()` + `join(100)`：worker 在 sleep 里被打断后看状态，只有 SHUTDOWN 才退出
- 调用方自己的中断标志最后被**还原**（`Thread.currentThread().interrupt()`），不吞中断语义
- 返回值是「被这次 stop 取消掉的未处理超时集合」：worker 退出前把桶和队列里没到期、没取消的句柄收集起来，逐个 `cancel()` 后返回。**调用方必须处理这个集合**——它们代表「本该发生但被关闭掐掉」的任务

## Precision and Cost

把它和 `ScheduledThreadPoolExecutor` 放在一张表里对比，选择就没有争议了：

| 维度 | `HashedWheelTimer` | `ScheduledThreadPoolExecutor` |
| :--- | :--- | :--- |
| 插入成本 | O(1)（一次入队 + 一次落槽） | O(log n) + 任务对象 |
| 到期扫描 | 每 tick 一个桶 | 每任务一次堆顶比较 |
| 精度 | 一个 `tickDuration`（默认 100ms） | 纳秒级 |
| 线程 | 固定 1 个 | 可配 |
| 任务乱序容忍 | 天然无序，按槽聚合 | 严格按时间排序 |
| 典型用途 | 海量连接超时、退避重试 | 少量精确定时任务 |

一个反直觉的点：**槽数变大不提升精度**。精度只由 `tickDuration` 决定，槽数只影响「一圈覆盖多久」和每 tick 桶内的平均条数。想让 10 秒的超时更准，应该把 tick 调小（下限 1ms），而不是加槽。

## Pitfalls

- **每个连接建一个 `HashedWheelTimer`**：单实例占一条线程 + 512 槽，64 个就报警；实践是 JVM 级共享一两个
- **忘了 `stop()`**：worker 默认非守护线程，JVM 退不出去；`finalize` 只是兜底，不能依赖
- **在 `TimerTask.run` 里做阻塞 IO**：默认 `taskExecutor` 是 `ImmediateExecutor`，慢任务直接拖住整个轮子的扫描节奏，所有超时一起延迟
- **指望 `cancel()` 立即摘链**：真正摘链在下一 tick，密集取消会短暂堆积，`pendingTimeouts()` 也要等下一 tick 才降下来
- **`tickDuration` 设成亚毫秒**：会被静默拉到 1ms，配了等于没配
- **把 `stop()` 返回的集合丢掉**：那些被掐掉的超时对应「已排队的重连 / 已登记的租约」，丢掉就是状态泄漏
- **`maxPendingTimeouts` 不设**：业务循环里 `newTimeout` 没有闸门，队列无界增长直到 OOM
- **在 `cancelled(Timeout)` 里抛异常**：会被 `processCancelledTasks` 的 `catch Throwable` 吞成一条 warn，取消的清理逻辑实际没跑完

## Links

- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [EventLoop](/docs/CS/Framework/Netty/EventLoop.md)
- [MpscLinkedQueue](/docs/CS/Framework/Netty/MpscLinkedQueue.md)
- [Future](/docs/CS/Framework/Netty/Future.md)
- [定时任务](/docs/CS/SE/Scheduled_Task.md)
- [Framework 总索引](/docs/CS/Framework/README.md)

## References

1. [Netty 4.2 Javadoc - HashedWheelTimer](https://netty.io/4.2/api/io/netty/util/HashedWheelTimer.html)
2. [Netty issue 356 - Thread.sleep precision on Windows](https://github.com/netty/netty/issues/356)
3. [Netty Source (GitHub)](https://github.com/netty/netty)
