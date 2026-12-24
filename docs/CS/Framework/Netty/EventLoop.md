## Introduction

EventLoop 是 Netty 的**执行单元**：一条线程、一个 IO 多路复用器，加上普通任务队列与按截止时间排序的定时任务队列（另有一个每轮收尾用的 tail 队列）。EventLoopGroup 是这些执行单元的容器，负责按序把 Channel 分配出去，并在关闭时统一收尾。

三条硬约束决定了此后所有设计：

1. **一个 EventLoop 只绑一条线程**，一条线程在任一时刻只服务一个 EventLoop；
2. **一个 Channel 在生命周期内固定绑在同一个 EventLoop 上**，注册时定下来，之后不迁移；
3. Channel 上的所有回调（accept、read、write、用户 handler、定时任务）都在这条线程上**串行**执行。

| 设计 | 直接后果 | 代价 |
| :-- | :-- | :-- |
| 一 loop 一线程，线程上挂多个 Channel | 同一 Channel 的回调天然串行，业务代码不必加锁 | 任何一次阻塞调用都会冻结该 loop 上的**所有**连接 |
| 任务与 IO 共用这条线程 | 免锁、免线程切换、缓存友好 | 任务多时 IO 被饿住，只能靠时间片（quantum）兜底 |
| 4.2 把 IO 循环下放到 `IoHandler` | NIO / epoll / kqueue / io_uring 共用同一套调度骨架 | 换后端只换 handler，不再有各自的 EventLoop 子类 |
| 4.2 允许 loop **挂起** | 空闲 loop 不再白占一条线程 | 状态机复杂化：`ST_SUSPENDING` / `ST_SUSPENDED` / `attemptRestart` |

本页按「谁在跑 → 怎么开始跑 → 每一轮做什么 → 怎么把活干完 → 怎么停下来」的顺序展开，最后给迁移与调优口径。IO 语义（注册、interestOps、accept/read 循环）不在本页，见 [Transport](/docs/CS/Framework/Netty/Transport.md?id=iohandler-abstraction)。

> [!WARNING]
> **读这页前先校准四个最常见的老口径**：
>
> 1. `ioRatio` 默认已是 **100**（4.1 是 50）；任务时间片的实际上限由 `io.netty.eventLoop.maxTaskProcessingQuantumMs` 决定，默认 1000 ms、下限 100 ms。
> 2. 往 loop 提交任务**一定会唤醒 selector**，`addTaskWakesUp` 是 `false`；4.2 用三态 `wakeupState` 把「醒着时的唤醒」变成纯内存操作。
> 3. `maxPendingTasks` 默认是 `Integer.MAX_VALUE`（不是 65536），任务队列实际上无界，积压只能靠自己监控。
> 4. `closeAll()` 在 4.2 已经不存在，关连接的责任移到了 `IoHandler.prepareToDestroy()`。

## Source Baseline

本页所有行为以本地源码树 `E:\Projects\netty-4.2.22.Final` 为基线（根 pom 版本 `4.2.22.Final`）。主要落点：

| 关注点 | 类 |
| :-- | :-- |
| 调度骨架 | `io.netty.channel.SingleThreadIoEventLoop`（`transport`） |
| 线程与任务队列 | `io.netty.util.concurrent.SingleThreadEventExecutor`、`AbstractScheduledEventExecutor`（`common`） |
| 分组与选择器 | `io.netty.channel.MultiThreadIoEventLoopGroup`、`DefaultEventExecutorChooserFactory` |
| NIO 后端 | `io.netty.channel.nio.NioIoHandler` |
| 旧的 4.1 门面 | `SingleThreadEventLoop`、`NioEventLoop`、`NioEventLoopGroup`（均保留，标注废弃） |

源码里 4.2 的类名是 `MultiThreadIoEventLoopGroup`（`Thread` 大写），与 4.1 的 `MultithreadEventExecutorGroup`（小写 `t`）不是同一个类，搜索时容易混淆。

## Reactor Model

Reactor 的核心思想：用少量事件循环线程批量等待 IO 事件（epoll/select，见 [multiplexing](/docs/CS/OS/Linux/IO/multiplexing.md)），就绪后分发给处理逻辑。按「IO 线程 × 业务处理」的组合分三种形态：

| 形态 | 结构 | 瓶颈 |
| :-- | :-- | :-- |
| 单 Reactor 单线程 | 一个线程包揽 accept + read/write + 业务 | 一个慢 handler 拖死全局（Redis 6.0 前） |
| 单 Reactor 多线程 | Reactor 只管 IO，业务丢线程池 | Reactor 是单点，高并发时 IO 线程抢不过来 |
| 主从 Reactor 多线程 | MainReactor 管 accept，SubReactor 管 read/write | Netty 的默认形态 |

Netty 的对应关系：

- `bossGroup` = **MainReactor**：只处理 accept，把新连接注册到某个 `workerGroup` 的 EventLoop 上；
- `workerGroup` = **SubReactor**：默认 `max(1, 核数 × 2)` 条线程（`-Dio.netty.eventLoopThreads` 可调），每个 EventLoop 绑一条线程、管多个 Channel，在单线程内无锁串行处理这些 Channel 的全部事件与 Pipeline；
- 耗时业务应转交业务线程池，避免阻塞 EventLoop。

与 Proactor 的分野：Reactor 关心「**就绪**」——内核通知 fd 可读，用户线程自己拷贝（同步 IO）；Proactor 关心「**完成**」——内核完成拷贝后回调（Windows IOCP）。Linux 的 epoll 属于前者，所以 NIO/Netty 都是 Reactor 模型；io_uring 补上真异步后，Proactor 才有了 Linux 落地（见 [io_uring](/docs/CS/OS/Linux/IO/io_uring.md)，Netty 侧的 `IoHandler` 实现见 Transport 的 io_uring 段）。

## Group and Loop

### EventLoopGroup

`EventLoopGroup` 只做两件事：`next()` 挑一个执行器、统一关闭。真正干活的是 `EventLoop`。


```java
public interface IoEventLoopGroup extends EventLoopGroup {

    @Override
    IoEventLoop next();

    /**
     * @deprecated Use {@link #register(IoHandle)}
     */
    @Deprecated
    @Override
    default ChannelFuture register(Channel channel) {
        return next().register(channel);
    }

    /**
     * @deprecated Use {@link #register(IoHandle)}
     */
    @Deprecated
    @Override
   default ChannelFuture register(ChannelPromise promise) {
        return next().register(promise);
    }

    /**
     * Register the {@link IoHandle} to the {@link EventLoop} for I/O processing.
     *
     * @param handle        the {@link IoHandle} to register.
     * @return              the {@link Future} that is notified once the operations completes.
     */
    default Future<IoRegistration> register(IoHandle handle) {
        return next().register(handle);
    }
```

这段代码把 4.2 的迁移方向写得很清楚：**注册单位从 `Channel` 变成了 `IoHandle`**（`Channel` 只是其中一种实现），旧的 `register(Channel...)` 降级为转发到新方法的默认实现并标注 `@Deprecated`。新方法返回的也不是 `ChannelFuture`，而是 `Future<IoRegistration>`——拿到的是「注册句柄」，之后关注哪些事件、何时注销都通过它操作。

<div style="text-align: center;">

![group 与 loop 的组成](./img/eventloop-structure.svg)

</div>

<p style="text-align: center;">图 1. Group 与 Loop 的组成：读法为「Group 只管分配，Loop 内部固定四件东西（线程、selector、任务队列、定时任务队列），每轮循环做三件事」。</p>

> [!TIP]
> group 不排队、不均衡负载，只是按序把 Channel 分给某个 loop（见下节 chooser）；一个 loop 可以管成千上万个 Channel。

### Create a Group

构造 `MultiThreadIoEventLoopGroup` 至少要给一个 `IoHandlerFactory`，线程数传 0 表示用默认值：

```java
EventLoopGroup group = new MultiThreadIoEventLoopGroup(NioIoHandler.newFactory());
```

要点：

- 构造时**只创建 EventLoop 对象，不启动线程**；线程在第一次提交任务（通常是 bind/register）时才起来，见 [Loop Start](#loop-start)。
- 默认线程数 `DEFAULT_EVENT_LOOP_THREADS = max(1, io.netty.eventLoopThreads)`，属性缺省时取 `核数 × 2`。注意它是 **static 常量、类加载时算一次，所有 group 共用**：boss 和 worker 都无参构造时线程数相同，boss 必须显式写 `1`。
- 每个 EventLoop 内部有一个 `ThreadPerTaskExecutor` 加 `DefaultThreadFactory`，最终跑在 `FastThreadLocalThread` 上，所以 loop 线程内用 `FastThreadLocal` 比 `ThreadLocal` 快。

### Chooser

`next()` 的实现取决于线程数是否为 2 的幂：

```java
    private static final class PowerOfTwoEventExecutorChooser implements EventExecutorChooser {
        private final AtomicInteger idx = new AtomicInteger();
        private final EventExecutor[] executors;

        PowerOfTwoEventExecutorChooser(EventExecutor[] executors) {
            this.executors = executors;
        }

        @Override
        public EventExecutor next() {
            return executors[idx.getAndIncrement() & executors.length - 1];
        }
    }
```

不是 2 的幂时退化为 `GenericEventExecutorChooser`，用 `AtomicLong` 做 `Math.abs(idx.getAndIncrement() % executors.length)`——注释里点明用 long 是为了避开 32 位溢出后的轮转错位。

4.2 还提供了 `AutoScalingEventExecutorChooserFactory`：在轮询之外按 `consecutiveIdleCycles` / `consecutiveBusyCycles` 判断忙闲，连续满载就扩容、连续空闲就缩容（缩容用的就是 `trySuspend()`，见 [Suspend and Auto-Scaling](#suspend-and-auto-scaling)）。默认仍是 `DefaultEventExecutorChooserFactory` 的纯轮询，要显式在构造器里传 chooser 工厂才会启用。

## Loop Start

EventLoop 是**懒启动**的：`execute()` 发现当前不在 loop 线程上，就尝试把状态从 `ST_NOT_STARTED` 推到 `ST_STARTED`，成功的那条线程负责起线程。

```java
    private void startThread() {
        for (;;) {
            int currentState = state;
            if (currentState == ST_NOT_STARTED || currentState == ST_SUSPENDED) {
                if (STATE_UPDATER.compareAndSet(this, currentState, ST_STARTED)) {
                    resetIdleCycles();
                    resetBusyCycles();
                    boolean success = false;
                    try {
                        doStartThread();
                        success = true;
                    } finally {
                        if (!success) {
                            STATE_UPDATER.compareAndSet(this, ST_STARTED, ST_NOT_STARTED);
                        }
                    }
                    return;
                }
```

三个分支对应三种处境：

- `ST_NOT_STARTED` / `ST_SUSPENDED`：正常起步，或从挂起状态**重新拉起一条线程**；
- `ST_SUSPENDING`：挂起请求还没被 loop 线程确认，此时把状态拽回 `ST_STARTED` 并置 `attemptRestart`，等于取消这次挂起；
- 其它（已启动或正在关闭）：直接返回，不再起线程。

`doStartThread()` 在新线程里做这几件事：先拿 `processingLock`（保证挂起/重启切换期间不会有两条线程同时处理同一个 loop）、记录 `thread = Thread.currentThread()`、`updateLastExecutionTime()`，然后进一个 `for (;;)` 反复调用 `run()`——这个循环不是「跑一轮」，而是为挂起/恢复准备的：每次 `run()` 返回后判断能不能挂起，能挂起就 CAS 到 `ST_SUSPENDED` 并跳出，不能就继续跑。

线程真正退出时的收尾顺序（**顺序错了就会丢任务或漏通知**）：

1. 把状态推到 `ST_SHUTTING_DOWN`；
2. 反复 `confirmShutdown()` 直到返回 true（静默期 + 超时逻辑见 [Shutdown](#shutdown)）；
3. 状态推到 `ST_SHUTDOWN`，此后新任务一律被拒绝；
4. 再 `confirmShutdown()` 做最后一轮清扫；
5. `cleanup()` → `FastThreadLocal.removeAll()` → `ST_TERMINATED` → `threadLock.countDown()` → `drainTasks()`（队列还有剩任务会打 warn）→ 完成 `terminationFuture`。

如果是挂起退出（`suspend == true`），则跳过 2~5，只清 `FastThreadLocal`、把 `threadProperties` 置空，让线程正常结束——**挂起的本质是线程退出，恢复的本质是重新建线程**，不是把线程 park 住。

## The Run Loop

4.2 的 `run()` 是纯调度骨架：自己不算 IO，只负责「给 IO 一段时间、给任务一段时间」。


```java
    protected void run() {
        assert inEventLoop();
        ioHandler.initialize();
        boolean preparedToDestroy = false;
        do {
            final int ioRatio = this.ioRatio;
            final long taskQuantumNs;

            // reset before calling runIo() which is responsible for calling reportActiveIoTime(...).
            activeIoTimeNanos = -1;
            runIo();
            if (ioRatio == 100 || activeIoTimeNanos == -1) {
                taskQuantumNs = maxTaskProcessingQuantumNs;
            } else {
                // Give tasks a budget proportional to the time just spent on IO, still bounded by the
                // configured maximum so a burst of IO activity cannot starve the task queue indefinitely.
                long quantum = Math.min(maxTaskProcessingQuantumNs, activeIoTimeNanos * (100 - ioRatio) / ioRatio);
                if (quantum == 0) {
                    // Ensure we always use a "deadline"
                    taskQuantumNs = maxTaskProcessingQuantumNs;
                } else {
                    taskQuantumNs = quantum;
                }
            }
            if (!preparedToDestroy && isShuttingDown()) {
                // Only call this once: confirmShutdown() keeps returning false for the whole quiet period, so we
                // would otherwise call it on every iteration. Registrations after this point are rejected in
                // registerForIo0, so a second call has nothing left to close.
                ioHandler.prepareToDestroy();
                preparedToDestroy = true;
            }
            // Now run tasks for the computed amount of time before trying to run IO again.
            runAllTasks(taskQuantumNs);

            // We should continue with our loop until we either confirmed a shutdown or we can suspend it.
        } while (!confirmShutdown() && !canSuspend());

        if (isShuttingDown() && !preparedToDestroy) {
            // confirmShutdown() can return true without prepareToDestroy() having run, for example when
            // shutdownGracefully(0, ...) is called while tasks are running. Close everything that is still registered
            // now. The resulting close callbacks are run by the remaining confirmShutdown() calls of
            // SingleThreadEventExecutor. Registrations that run after this point are rejected in registerForIo0.
            //
            // Only do this if prepareToDestroy() did not run in the loop above: once it ran, the shutdown had started,
            // so registerForIo0 rejected every later registration and nothing new can be left to close. Calling it a
            // second time is not safe for every IoHandler. IoUringIoHandler writes to its eventfd in
            // prepareToDestroy(), and a second write whose read completion is never reaped lets the kernel copy into
            // the eventfd read buffer after destroy() freed it.
            // See https://github.com/netty/netty/issues/18483
            ioHandler.prepareToDestroy();
        }
    }
```

<div style="text-align: center;">

![4.2 run loop 的六个决策点](./img/eventloop-run-loop.svg)

</div>

<p style="text-align: center;">图 2. 4.2 一轮循环的六个决策点：读法为「左列是一轮而非一次调用，最后一步是循环条件，判完为 false 就回到第一步」。</p>

几个容易读错的点：

- **`ioHandler.initialize()` 在进入循环前调一次，是给后端留的初始化钩子**。NIO 后端并没有覆写它（等于空实现），因为 selector 早在 `NioIoHandler` 构造时就由 `openSelector()` 建好了——所以「进循环才建 selector」这个印象是错的。
- **`prepareToDestroy()` 只调一次**。`preparedToDestroy` 是 `run()` 里的**局部变量**，不是字段。循环里必须判它，因为 `confirmShutdown()` 在整个静默期都返回 false，不判的话每轮都要 `prepareToDestroy()` 一次，把 selector 上的 key 反复关一遍（netty#18483）。循环外那次补调只服务 `shutdownGracefully(0, ...)` 这种「一轮都没进就退出」的场景；注释里还专门写了不能再调第二次的原因——`IoUringIoHandler` 会在 `prepareToDestroy()` 里往 eventfd 写一个字节，第二次写的读完成没人收割，内核可能往已被 `destroy()` 释放的读缓冲里写。
- **`activeIoTimeNanos` 初值是 -1**，含义是「这轮没上报 IO 耗时」。只有 handler 认为值得计时（`context.shouldReportActiveIoTime()`）才会填真值，见下节。
- **顺序是 `runIo()` → 算预算 →（该关就）`prepareToDestroy()` → `runAllTasks(预算)`**。关闭动作夹在中间是有意的：让「本轮 IO 收尾」的关闭回调当作普通任务，在同一轮里被跑掉。
- **循环出口是两个条件之一**：`confirmShutdown()` 为真（该关了）或 `canSuspend()` 为真（可以挂起）。`ioRatio` 每轮重新读一次，运行时改配置下一轮就生效。

### The task quantum

任务时间片不是固定值，它跟着上一轮 IO 耗时反比走：

```text
taskQuantum = min(maxQuantum, activeIoTime * (100 - ioRatio) / ioRatio)
```

也就是「IO 花得越多，任务分得越少」，但永远不超过 `maxQuantum`。代入默认值（`ioRatio = 100`、`maxQuantum = 1000 ms`）会得到「任务可劲跑，直到队列空或 1 秒上限」。若把 `ioRatio` 调到 50，含义变成「IO 与任务各占一半」：上一轮 IO 花了 10 ms，任务就只分 10 ms；上一轮没上报耗时（`activeIoTimeNanos < 0`）则直接给满 1000 ms。

两个参数：

| 参数 | 系统属性 | 默认 | 约束 |
| :-- | :-- | :-- | :-- |
| `ioRatio` | `io.netty.eventLoop.ioRatio` | 100 | 1~100 |
| 时间片上限 | `io.netty.eventLoop.maxTaskProcessingQuantumMs` | 1000 ms | 低于 100 按 100 取 |

历史上 `ioRatio` 默认 50，4.2 改为 100 的理由很实际：任务队列几乎总是很短，按比例切反而让 IO 多等；真需要限制时用 quantum 更直接。

### canSuspend

`canSuspend(int state)` 是「现在能不能放手」的唯一判据：

- 父类条件：`supportSuspension` 为真，状态是 `ST_SUSPENDED` 或 `ST_SUSPENDING`，且**没有任务**、**没有定时任务**；
- 子类补充：`numRegistrations.get() == 0`，即这个 loop 上一个注册的 `IoHandle` 都没有。

也就是说，一个还在服务连接的 loop 永远不会挂起；`trySuspend()` 只是「申请」，`ST_NOT_STARTED → ST_SUSPENDED` 或 `ST_STARTED → ST_SUSPENDING` 都是申请路径，真正的确认发生在 `doStartThread()` 的循环里。

## Selector

`runIo()` 调的是 `ioHandler.run(context)`；在 NIO 后端，这一轮做的事就是围绕一个 `Selector` 的 select。后端先问策略，再决定这轮是立刻返回还是真去 select：

```java
                switch (selectStrategy.calculateStrategy(selectNowSupplier, !context.canBlock())) {
                    case SelectStrategy.CONTINUE:
                        if (context.shouldReportActiveIoTime()) {
                            context.reportActiveIoTime(0); // Report zero as we did no I/O.
                        }
                        return 0;
```

`CONTINUE` 的语义容易被误解：它不是「跳过这轮」，而是「本轮 IO 什么也不做、直接交给任务阶段」。它还会显式上报 0 纳秒，让 `activeIoTimeNanos` 不再是 -1；这样当 `ioRatio != 100` 时公式算出 0，代码再回落到上限——否则「没上报」和「花了 0 纳秒」会得到两种不同的预算。`BUSY_WAIT` 对 NIO 不支持，注释里直接 fall-through 到 `SELECT`。

`canBlock()` 的定义来自 `IoHandlerContext`：

- `canBlock() = !hasTasks && !hasScheduledTasks && !canSuspend()`——有任务、有定时任务、或马上要挂起，都不许阻塞（挂起那条最绕，原因见 [Suspend and Auto-Scaling](#suspend-and-auto-scaling)）；
- `shouldReportActiveIoTime() = isSuspensionSupported() || ioRatio != 100`——只有需要按比例切时间片、或需要统计空闲周期时才计时，避免默认路径上一次 `nanoTime()` 的开销。

`processSelectedKeys` 前后各取一次时钟，差值就是 `activeIoTimeNanos`，由 `context.reportActiveIoTime()` 上报给 loop——这正是上一节时间片的输入。

### wakeup without touching the selector

4.1 的 `wakeup` 是「CAS 一个 boolean，成了就 `selector.wakeup()`」。4.2 改成三态：

```java
    @Override
    public void wakeup() {
        if (!executor.isExecutorThread(Thread.currentThread()) && wakeupState.get() != WAKEUP_REQUESTED
                && wakeupState.getAndSet(WAKEUP_REQUESTED) == SELECTING) {
            selector.wakeup();
        }
    }
```

状态含义：`AWAKE = 0`（loop 正在跑，不在 select 里）、`SELECTING = 1`（正在 select 阻塞）、`WAKEUP_REQUESTED = 2`（有人要唤醒，尚未消费）。

只有「当前确实阻塞在 select 里」才真的碰 selector——`getAndSet` 的返回值是 `SELECTING` 才调 `selector.wakeup()`。这一改解决了 4.1 的两个老问题：

1. **醒着时的唤醒是纯内存操作**。4.1 每投一个任务都要评估要不要唤醒，`selector.wakeup()` 本身是系统调用级别开销；现在 loop 醒着时只是把状态置成 `WAKEUP_REQUESTED`。
2. **不再有「提前置位导致下一轮 select 白醒」的竞态**。`select()` 入口先 `CAS(AWAKE → SELECTING)`，失败说明已经有人请求唤醒，直接 `selectNow()` 返回，不进入阻塞；进入阻塞前还会再查一次 `canBlock()` 与 `WAKEUP_REQUESTED`，覆盖「刚发布 SELECTING 后任务才到」的窗口；出口用 `finally { wakeupState.lazySet(AWAKE); }` 复位。

### The deadline

select 的超时由「最近一个定时任务」决定：

```java
            int selectCnt = 0;
            long currentTimeNanos = System.nanoTime();
            final long delayNanos = runner.delayNanos(currentTimeNanos);
            // that's some special value which is used to indicate that no scheduled task is present.
            // we set the deadline to a bogus (unused) value for us to represent infinity
            long selectDeadLineNanos = Long.MAX_VALUE;
            if (delayNanos != Long.MAX_VALUE) {
                selectDeadLineNanos = currentTimeNanos + runner.delayNanos(currentTimeNanos);
            }
```

这里有一个**反直觉但正确**的事实：单线程 loop 的 `delayNanos` 在「没有定时任务」时并不返回无穷大，而是返回 `SCHEDULE_PURGE_INTERVAL`（1 秒）。所以空闲 loop 的 select **最长阻塞约 1 秒就会醒一次**，醒来后继续下一轮——这是为清理已取消的定时任务留的兜底节拍，不是 bug。`Long.MAX_VALUE` 那一支（对应 `select(0)` 的无限阻塞语义）对 `SingleThreadIoEventLoop` 实际不会命中。

细节：

- `millisBeforeDeadline()` 把纳秒**向上取整**成毫秒，避免算成 0 后被解释成「无限阻塞」而忙死；
- 截止时间已到（`millisBeforeDeadline <= 0`）时只做一次 `selectNow()`，不再阻塞。

### Premature returns and rebuild

JDK 的经典问题：已连接 socket 的 interestOps 为 0 时被 RST，`poll` 会带着 `POLLHUP` 返回，但没有任何 selected key，于是 `select` 立刻返回 0（见 JDK bug 2147719）。Netty 的应对是数「连续空转次数」：

- 每次 select 返回后判断「是否真的等满了超时」：`time - timeout >= 起点` 说明正常超时，`selectCnt` 归 1；否则累加；
- 累加到 `SELECTOR_AUTO_REBUILD_THRESHOLD`（`io.netty.selectorAutoRebuildThreshold`，默认 512，**小于 3 视为关闭该特性**）就重建 selector；
- 线程被 `interrupt()` 导致的提前返回不重建，只打一条 debug 日志并把 `selectCnt` 归 1，否则会变成忙循环；
- `select` 抛 `IOException` 时也走重建，并 `handleLoopException`（睡 1 秒后返回 0，避免异常循环打满 CPU）。

`rebuildSelector0()` 的步骤固定三步：开新 selector → 把每个注册重新注册过去（失败的直接 cancel 并关闭对应 handle）→ 关旧 selector，最后打一条 `Migrated N channel(s)` 的 debug 日志。注意 4.2 迁移的单位是 `DefaultNioRegistration`，不是 4.1 的 `AbstractNioChannel`。

## Selected Keys

JDK 的 `Selector` 每次 `select` 都要把就绪 key 塞进 `HashSet`，高并发下是明显的分配与哈希开销。Netty 用反射（Java 9+ 走 `Unsafe`）把 `sun.nio.ch.SelectorImpl` 的 `selectedKeys` 与 `publicSelectedKeys` 两个字段替换成自己的 `SelectedSelectionKeySet`（底层是 `SelectionKey[]` 数组，容量满则翻倍），并额外包一层 `SelectedSelectionKeySetSelector` 供外部使用。

- `openSelector()` 时完成替换；任何一步失败都**静默退回**普通 selector，不影响功能；
- `-Dio.netty.noKeySetOptimization=true` 可整体关闭该优化，用于排查 selector 相关的诡异问题；
- 数组版 key set 一旦被复用就必须正确复位：处理完一批 key 时逐个把槽位置 `null`（释放 `SelectionKey` 引用），再 `reset(i + 1)` 把游标归零，否则会漏事件或把 key 一直挂在数组里。

```java
    private void processSelectedKey(SelectionKey k) {
        final DefaultNioRegistration registration = (DefaultNioRegistration) k.attachment();
        if (!registration.isValid()) {
            try {
                registration.handle.close();
            } catch (Exception e) {
                logger.debug("Exception during closing " + registration.handle, e);
            }
            return;
        }
        registration.handle(k.readyOps());
    }
```

注意这里**没有**任何 `interestOps` 操作：4.2 的事件处理只负责把「就绪了哪些事件」原样交给注册对象，注册对象再回调 `NioIoHandle#handle`；关注哪些事件是 `submit(IoOps)` 的事。

`cancelledKeys` 是另一个容易忽略的计数器：每取消一个注册就 `+1`，累计到 `CLEANUP_INTERVAL`（256）时置 `needsToSelectAgain = true`。原因是 JDK 的 cancelled key 要等到下一次 select 才真正从 selected set 里摘掉，处理到中途发现集合已脏，就得 `selectNow()` 重来一遍，否则会漏事件。

## Tasks

### execute

提交与唤醒是同一件事的两半：所有外部提交最终都落到同一个 `addTask` + 条件唤醒。

```java
    public void execute(Runnable task) {
        execute0(task);
    }

    @Override
    public void lazyExecute(Runnable task) {
        lazyExecute0(task);
    }

    private void execute0(@Schedule Runnable task) {
        ObjectUtil.checkNotNull(task, "task");
        execute(task, wakesUpForTask(task));
    }

    private void lazyExecute0(@Schedule Runnable task) {
        execute(ObjectUtil.checkNotNull(task, "task"), false);
    }
```

区别只在 `immediate` 参数：

- `execute` 会问 `wakesUpForTask(task)`（默认 true），需要唤醒；
- `lazyExecute` 明确不唤醒，适合「反正马上就要进 IO 循环，顺手带走」的场景，例如写完数据后登记 flush。

`private execute(task, immediate)` 的顺序是：`addTask(task)` → 若不在 loop 线程则 `startThread()` → **再检查 `isShutdown()`**，是关闭态就把刚加的任务 `removeTask` 撤回来并 `reject()`（撤不回来只能寄希望于关闭前被捞走）→ 最后 `if (!addTaskWakesUp && immediate) wakeup(inEventLoop)`。

`addTaskWakesUp` 为 `false` 是 Netty 的既定选择：唤醒交给显式的 `wakeup()`，而不是「往队列塞个 WAKEUP_TASK」——后者会让每次提交都多一个入队/出队。也正因如此，`SingleThreadIoEventLoop` 覆写了 `wakeup(boolean)`，转成 `ioHandler.wakeup()`，走进上一节的三态逻辑。

队列与限额：

- 队列是 MPSC 结构（多线程并发投递、单线程消费），所以 `addTask` 不需要锁；
- `DEFAULT_MAX_PENDING_EXECUTOR_TASKS = max(16, io.netty.eventexecutor.maxPendingTasks)`，而该属性默认 `Integer.MAX_VALUE`，等于不设上限；
- 真设了上限时，满了走 `RejectedExecutionHandler`，默认抛 `RejectedExecutionException`；**这个异常是在提交线程上抛的**，请务必捕获。

### Running tasks

`runAllTasks(timeoutNanos)` 是「先搬定时任务、再跑普通任务、最后跑 tail 任务」：

- `fetchFromScheduledTaskQueue(taskQueue)` 把已到期的定时任务搬进普通队列（已取消的直接丢弃），队列满时把没搬进去的塞回定时队列并返回 false，等下次再搬——所以任务队列一旦被限容，定时任务的落地也要分几次完成；
- 计时用 `nanoTime` 每 **64** 个任务检查一次（`(runTasks & 0x3F) == 0`），因为 `nanoTime()` 相对昂贵；
- 结束时把本轮耗时累加到 `accumulatedActiveTimeNanos`、记录 `lastActivityTimeNanos`，这两个值供自动伸缩的 chooser 判断忙闲；
- `afterRunningAllTasks()` 在 `SingleThreadEventLoop` 里被覆写为 `runAllTasksFrom(tailTasks)`——tail 队列由 `executeAfterEventLoopIteration(task)` 投递，每轮都在普通任务之后跑一次，通常是「把攒下的写请求统一 flush」这类收尾动作；它同样会按 `wakesUpForTask` 决定要不要唤醒 selector。

定时任务队列是按 deadline 排序的优先队列，`delayNanos` 只看队头；队头被取消时不会立刻重排，而是靠前面说的 1 秒节拍做惰性清理（`SCHEDULE_PURGE_INTERVAL`）。

## Suspend and Auto-Scaling

挂起机制把「空闲 loop 占着线程」的成本降到接近零：`run()` 返回后线程直接结束，下次有任务再 `startThread()` 新建一条。它成立的前提有两层：状态机允许（`ST_SUSPENDING` / `ST_SUSPENDED`），且这个 loop 上**一个注册都没有**（`numRegistrations == 0`），判断口径见 [canSuspend](#cansuspend)。

两个前提的来源值得记一下：

- `supportSuspension` 直接取 `IoHandlerFactory.isChangingThreadSupported()`，NIO 与 epoll 的工厂都返回 true，所以默认就支持；
- 但「支持」不等于「会挂」——必须有代码去调 `trySuspend()`，否则 loop 一直停在 `ST_STARTED`。

调 `trySuspend()` 的是自动伸缩的 chooser（`AutoScalingEventExecutorChooserFactory`）：它按 `consecutiveIdleCycles` / `consecutiveBusyCycles` 判断哪些 loop 连续空转、哪些连续满载，缩容时对连续空闲的 loop 调 `trySuspend()`（受 `minChildren` 与 `maxRampDownStep` 限制，不会一次缩到底），扩容时抬高线程数；`startThread()` 重新拉起线程时会把两个计数器清零，避免刚唤醒就被判为空闲又挂回去。

一个容易被忽略的细节是 `canBlock()` 里为什么要带上 `!canSuspend()`：`trySuspend()` 只唤醒 handler、不投递任务，而 handler 允许「loop 醒着时丢掉唤醒」（它假定你宣告即将阻塞后才会重新找工作）。所以在可挂起状态下必须报告「不能阻塞」，否则这次挂起请求会一直悬着，直到别的事件把 loop 叫醒。

## Shutdown

### State machine

| 值 | 状态 | 含义 |
| :-- | :-- | :-- |
| 1 | `ST_NOT_STARTED` | 建好了，线程还没起 |
| 2 | `ST_SUSPENDING` | 申请挂起，等 loop 线程确认 |
| 3 | `ST_SUSPENDED` | 已挂起，线程已退出 |
| 4 | `ST_STARTED` | 正在跑 |
| 5 | `ST_SHUTTING_DOWN` | 关闭中，**仍接受任务**（静默期需要） |
| 6 | `ST_SHUTDOWN` | 不再接受新任务 |
| 7 | `ST_TERMINATED` | 线程已结束，`terminationFuture` 完成 |

`shutdownGracefully(quietPeriod, timeout, unit)` 走 CAS 把状态推到 `ST_SHUTTING_DOWN`，并记下两个时间；`EventLoopGroup` 的默认值是 **quiet 2 秒 / timeout 15 秒**（`AbstractEventExecutor.DEFAULT_SHUTDOWN_QUIET_PERIOD` 与 `DEFAULT_SHUTDOWN_TIMEOUT`）。若线程还没起，用 `ensureThreadStarted()` 直接起一条来跑关闭流程。

### confirmShutdown

```java
    protected boolean confirmShutdown() {
        if (!isShuttingDown()) {
            return false;
        }

        if (!inEventLoop()) {
            throw new IllegalStateException("must be invoked from an event loop");
        }

        cancelScheduledTasks();

        if (gracefulShutdownStartTime == 0) {
            gracefulShutdownStartTime = getCurrentTimeNanos();
        }

        if (runAllTasks() || runShutdownHooks()) {
            if (isShutdown()) {
                // Executor shut down - no new tasks anymore.
                return true;
            }

            // There were tasks in the queue. Wait a little bit more until no tasks are queued for the quiet period or
            // terminate if the quiet period is 0.
            // See https://github.com/netty/netty/issues/4241
            if (gracefulShutdownQuietPeriod == 0) {
                return true;
            }
            taskQueue.offer(WAKEUP_TASK);
            return false;
        }

        final long nanoTime = getCurrentTimeNanos();

        if (isShutdown() || nanoTime - gracefulShutdownStartTime > gracefulShutdownTimeout) {
            return true;
        }

        if (nanoTime - lastExecutionTime <= gracefulShutdownQuietPeriod) {
            // Check if any tasks were added to the queue every 100ms.
            // TODO: Change the behavior of takeTask() so that it returns on timeout.
            taskQueue.offer(WAKEUP_TASK);
            try {
                Thread.sleep(100);
            } catch (InterruptedException e) {
                // Ignore
            }

            return false;
        }

        // No tasks were added for last quiet period - hopefully safe to shut down.
        // (Hopefully because we really cannot make a guarantee that there will be no execute() calls by a user.)
        return true;
    }
```

两种路径都要注意：

- **有任务在跑**：只要静默期不是 0，就塞一个 `WAKEUP_TASK` 并返回 false，等于把静默期从头计时——这就是「关闭期间还允许提交，且每次提交都重新计时」的实现（对应 netty#4241）；
- **没有任务**：距上次执行不足静默期，先塞 `WAKEUP_TASK` 再 `sleep(100)` 并返回 false（注释里自己承认这是 busy wait），超过静默期或总超时则返回 true。

一个常见事故：关闭时上游还在往 loop 里丢任务，quiet period 被无限重置，直到 15 秒 timeout 才强行结束——表现为「关闭要等很久」，本质是任务来源没先停。

### What gets closed

4.2 把「关闭所有连接」这件事从 EventLoop 移到了 handler：

- `cleanup()` → `ioHandler.destroy()`：关掉 selector 等后端资源；
- 关闭开始时的 `prepareToDestroy()`：4.2 的 `NioIoHandler` 实现是「先 select 一轮，再遍历 selector 上所有 key，逐个关闭对应注册」——4.1 的 `closeAll()` 就此消失，别再按老代码找它；
- `terminationFuture` 完成前会 `drainTasks()`，队列里还有剩任务就打 warn `An event executor terminated with non-empty task queue (N)`，这是排查「任务静默丢失」的第一现场。

阻塞式等待有坑：`awaitTermination()` 在 loop 线程内调用会直接抛 `IllegalStateException("cannot await termination of the current thread")`（等自己退出必然死锁，所以 Netty 干脆拦下来），关闭后要等必须在外部线程等。

## IoHandler

这一层是 4.2 与 4.1 最大的结构差异，边界要记清：

| 动作 | 4.1（EventLoop 亲自做） | 4.2（EventLoop 委托） |
| :-- | :-- | :-- |
| 注册 | `Channel.register` 直接把 `SelectionKey` 存在 Channel 上 | `IoEventLoop.register(IoHandle)` → `ioHandler.register` 返回 `Future<IoRegistration>` |
| 关注事件 | 直接改 `SelectionKey.interestOps` | `IoRegistration.submit(IoOps)`，失败的注册返回 `-1` |
| 注销 | `key.cancel()` + 计数 | `IoRegistration.cancel()`（CAS 保证只成功一次） |
| 唤醒 | `selector.wakeup()` | `IoEventLoopGroup.wakeup()` → `ioHandler.wakeup()` |
| 关闭 | `closeAll()` | `ioHandler.prepareToDestroy()` / `destroy()` |

`IoEventLoop#isIoType(Class<? extends IoHandler>)` 用 `getClass().equals` 判断，所以「这个 loop 能不能接 epoll 的 handle」是一次精确类型比对，不做继承推断。具体 API 与各后端差异见 [Transport](/docs/CS/Framework/Netty/Transport.md?id=iohandler-abstraction)。

## Migration from 4.1

代码迁移的对照表：

| 4.1 写法 | 4.2 写法 | 备注 |
| :-- | :-- | :-- |
| `new NioEventLoopGroup(n)` | `new MultiThreadIoEventLoopGroup(n, NioIoHandler.newFactory())` | `NioEventLoopGroup` 仍可用但已 `@Deprecated`，内部就是前者 |
| `new EpollEventLoopGroup(n)` | `new MultiThreadIoEventLoopGroup(n, EpollIoHandler.newFactory())` | 需要 `netty-transport-native-epoll` 与对应 classifier |
| `new KQueueEventLoopGroup(n)` | `new MultiThreadIoEventLoopGroup(n, KQueueIoHandler.newFactory())` | 4.2 有 `KQueueEventLoopGroup` 但没有 `KQueueEventLoop`，旧 group 内部直接建 `SingleThreadIoEventLoop` |
| `new AioEventLoopGroup()` | —— | 4.1 已移除 AIO transport |
| `channel.eventLoop().execute(...)` | 不变 | 任务 API 未变 |
| `key.interestOps(...)` | `IoRegistration.submit(IoOps)` | 业务代码通常碰不到，编解码器/自定义 transport 才会 |
| 自定义 `EventLoop` 子类 | 自定义 `IoHandler` | 这是 4.2 的主要扩展点 |

`NioEventLoop` 与 `SingleThreadEventLoop` 这一层壳仍在（为了兼容 `Channel` 那套 API），但 IO 循环已经搬空，只剩委托。读源码时不要从 `NioEventLoop` 找 `select`，那里已经没有。

## Tuning

| 想解决的问题 | 调什么 | 注意 |
| :-- | :-- | :-- |
| 吞吐上不去、CPU 没吃满 | `-Dio.netty.eventLoopThreads` | 默认 `核数 × 2`；static 常量，所有 group 共用 |
| 任务延迟高、被 IO 拖着 | `-Dio.netty.eventLoop.ioRatio=50` 配合 quantum | 比例过低会让 IO 也变慢，先测量再调 |
| 单轮任务跑太久，心跳/accept 变慢 | `-Dio.netty.eventLoop.maxTaskProcessingQuantumMs=200` | 低于 100 会被抬到 100 |
| 任务积压把内存吃爆 | `-Dio.netty.eventexecutor.maxPendingTasks` | 默认无上限；设了要有拒绝处理 |
| selector 空转打满 CPU | `-Dio.netty.selectorAutoRebuildThreshold` | 默认 512；小于 3 等于关闭自动重建 |
| 怀疑 key set 优化引发怪问题 | `-Dio.netty.noKeySetOptimization=true` | 只是排查手段，别长期开 |
| 大量空闲连接占线程 | 挂起 + `AutoScalingEventExecutorChooserFactory` | 只在注册数归零时生效 |

几条经验口径：

- **任何阻塞都是全局故障**。`Thread.sleep`、同步 DB 调用、阻塞队列 `take`、`future.get()` 出现在 handler 里，等于把这条 loop 上所有连接一起挂起。
- 业务逻辑别用 `group.next().execute()` 当线程池，它是**事件循环**，不是业务池；用独立的 `ExecutorService` 或 `DefaultEventExecutorGroup`。
- 关闭顺序是「先停流量（关 accept）→ 再关连接 → 最后 `shutdownGracefully` 并等 `terminationFuture`」，反过来就会触发静默期被反复重置。

## Common Pitfalls

1. **在 loop 线程里 `awaitTermination()`**：抛 `IllegalStateException`（"cannot await termination of the current thread"），因为等自己退出必然死锁。
2. **以为 `ioRatio` 还是 50**：4.2 默认 100，按老经验调参会把 IO 压慢。
3. **以为提交任务不会唤醒 selector**：`addTaskWakesUp=false`，唤醒是显式做的；自定义 `EventExecutor` 时若漏掉 `wakeup`，任务会等到下一次 select 超时才跑。
4. **依赖 `closeAll()`**：4.2 已删除，关闭时连接由 `IoHandler.prepareToDestroy()` 统一收掉。
5. **把 `execute` 的拒绝异常吞掉**：`RejectedExecutionException` 在**提交线程**上抛，关闭期最容易撞上。
6. **任务队列无限增长**：`maxPendingTasks` 默认 `Integer.MAX_VALUE`，「没报错」不等于「没积压」。
7. **在 handler 里改 `SelectionKey`**：4.2 里 key 归 `DefaultNioRegistration` 私有，改 interestOps 要用 `IoRegistration.submit`。
8. **把 selector 提前返回当成正常空转**：连续空转是 JDK bug 的信号，靠重建阈值兜底；阈值能调的最小有效值是 3，设成 1 或 2 会被直接夹到 0（等于关掉自动重建）。
9. **boss 与 worker 都用无参构造**：`DEFAULT_EVENT_LOOP_THREADS` 是 static 常量，两个 group 都会按 `核数 × 2` 建线程，boss 必须显式传 `1`。

## Links

- [Java NIO · Selector](/docs/CS/Java/JDK/IO/NIO.md?id=selectors)
- [Framework 总索引](/docs/CS/Framework/README.md)

## References

- Netty 4.2 `IoHandler` 与 `SingleThreadIoEventLoop` 源码：本地基线 `E:\Projects\netty-4.2.22.Final`（`transport`、`common` 模块）
- JDK bug 2147719，Selector 在 interestOps 为 0 时不阻塞：[view_bug.do?bug_id=2147719](https://bugs.java.com/bugdatabase/view_bug.do?bug_id=2147719)
- netty#18483，`prepareToDestroy` 重复调用问题：[netty/netty#18483](https://github.com/netty/netty/issues/18483)
- netty#6596，线程终止前清理 `FastThreadLocal`：[netty/netty#6596](https://github.com/netty/netty/issues/6596)
- netty#2426，`Thread.interrupt()` 导致 select 提前返回：[netty/netty#2426](https://github.com/netty/netty/issues/2426)
