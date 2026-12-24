## Introduction

Transport 层回答一个问题：**用什么系统调用把字节搬到 Socket 上**。Netty 把这件事从 `Channel` / `EventLoop` 里剥离出来，同一份 pipeline 代码因此可以跑在 NIO、epoll、kqueue、io_uring 四种后端上——换后端只换 `IoHandlerFactory`，不改业务代码。

4.2 在这一层完成了自 4.0 以来最大的一次重构：**把 IO 循环从 `EventLoop` 抽出来，变成 `IoHandler` 接口**。4.1 时代 NIO / epoll / kqueue 各自实现一个 `EventLoop` 子类、各自写一份几乎同构的 `run()`；4.2 只留一份通用的 `SingleThreadIoEventLoop`，后端差异全部收进 `IoHandler`。

本页负责「后端之间的差异与边界」；io_uring 的内核模型（SQ/CQ 环、CQE、buffer ring）在 [io_uring](/docs/CS/Framework/Netty/ioUring.md) 里展开，线程与任务调度在 [EventLoop](/docs/CS/Framework/Netty/EventLoop.md) 里展开。

## IoHandler Abstraction

`IoHandler` 的签名如下（为省篇幅略去方法之间的 javadoc，方法顺序与原文一致）：

```java
public interface IoHandler {

    /**
     * Initialize this {@link IoHandler}.
     */
    default void initialize() { }

    int run(IoHandlerContext context);

    /**
     * Prepare to destroy this {@link IoHandler}. This method will be called before {@link #destroy()} and may be
     * called multiple times.
     */
    default void prepareToDestroy() { }

    default void destroy() { }

    IoRegistration register(IoHandle handle) throws Exception;

    void wakeup();

    boolean isCompatible(Class<? extends IoHandle> handleType);
}
```

四条读法：

- **线程约束**：除 `wakeup()` 与 `isCompatible()` 之外，所有方法都**必须**跑在实现了 `ThreadAwareExecutor` 的托管线程上（也就是 loop 线程），用户代码不应直接调用。
- **`register` 抛的是 `Exception`**，不是 `IOException`——因为不同后端可能抛 `UnsatisfiedLinkError` 之外的各类异常，接口干脆放开。
- **`run()` 返回的是「本轮处理过 IO 的 `IoHandle` 数量」**，wakeup、定时器到期这类内部事件**不计入**。这个数字是给外层做忙闲判断用的，不是「处理了多少字节」。
- **`prepareToDestroy()` 的接口注释说「可能被多次调用」**，但 4.2.22 的 `SingleThreadIoEventLoop.run()` 用局部标志保证**只调一次**（netty#18483）：`IoUringIoHandler` 在这里会往 eventfd 写一个字节，重复调用可能写到已被 `destroy()` 释放的缓冲。实现方不能假设「会被调多次」，调用方也不能假设「可以随便重复调」。

配套三个接口：

| 接口 | 一句话职责 |
| :-- | :-- |
| `IoHandle extends AutoCloseable` | 能被注册的对象（Channel 的底层句柄），事件到达时回调 `handle(IoRegistration, IoEvent)` |
| `IoRegistration` | 注册句柄：`submit(IoOps)` 改关注事件、`cancel()` 注销、`attachment()` 取实现相关对象 |
| `IoHandlerContext` | 反向通道：告诉 handler 能不能阻塞、下一个定时任务还有多久、这轮 IO 花了多少时间 |

### Core Quartet

四个接口构成两对「前置声明 → 后置通知」：

| 接口 | 语义 | 谁实现 |
| :-- | :-- | :-- |
| `IoHandle` | 事件的消费者 | `AbstractNioUnsafe`（Channel 内部类），native 侧是各自的 `*IoHandle` |
| `IoOps` | 「我想监听什么」 | `NioIoOps` / `EpollIoOps` / `KQueueIoOps` / `IoUringIoOps` |
| `IoEvent` | 「实际发生了什么」 | `NioIoEvent` / `EpollIoEvent` / `KQueueIoEvent` / `IoUringIoEvent` |
| `IoRegistration` | 两者之间的闸 | `DefaultNioRegistration` / `DefaultEpollIoRegistration` / `DefaultKqueueIoRegistration` / `DefaultIoUringIoRegistration` |

<div style="text-align: center;">

![IoHandler 四件套与注册调用序](./img/transport-quartet.svg)

</div>

<p style="text-align: center;">图 1. 四件套与一次注册的调用序：读法为「上面一行是四个接口的分工，左列是一次注册的调用链，右侧是四条边界」。</p>

一次注册的完整链路：

```text
Channel.doRegister()
  → IoEventLoop.register(IoHandle)          // 不在 loop 线程则 execute 投递
    → ioHandler.register(handle)            // NIO 下创建 DefaultNioRegistration
  → 回调把 IoRegistration 存进 Channel 的 volatile 字段

Channel 侧随时改兴趣：
  → registration.submit(NioIoOps.READ)      // NIO 下就是 key.interestOps(OP_READ)

IoHandler 侧 select / epoll_wait / kevent 到就绪：
  → registration.handle(readyOps)
    → IoHandle.handle(registration, IoEvent)
      → AbstractNioUnsafe.handle() → 分发 CONNECT / WRITE / READ_AND_ACCEPT
```

> [!TIP]
> 改兴趣位**不再直接写 `SelectionKey.interestOps`**——`registration.submit(ops)` 之后由各自的 registration 去改底层句柄。Channel 层只声明意图，epoll 的状态机、kqueue 的 changeList 批处理都封在注册层里。

#### IoHandle

`AbstractNioUnsafe implements NioIoHandle`——`Channel.unsafe()` 本身就是 `IoHandle`，中间没有包装对象。`handle()` 的分发顺序有讲究：

```java
        public void handle(IoRegistration registration, IoEvent event) {
            try {
                NioIoEvent nioEvent = (NioIoEvent) event;
                NioIoOps nioReadyOps = nioEvent.ops();
                // We first need to call finishConnect() before try to trigger a read(...) or write(...) as otherwise
                // the NIO JDK channel implementation may throw a NotYetConnectedException.
                if (nioReadyOps.contains(NioIoOps.CONNECT)) {
                    // remove OP_CONNECT as otherwise Selector.select(..) will always return without blocking
                    // See https://github.com/netty/netty/issues/924
                    removeAndSubmit(NioIoOps.CONNECT);

                    unsafe().finishConnect();
                }

                // Process OP_WRITE first as we may be able to write some queued buffers and so free memory.
                if (nioReadyOps.contains(NioIoOps.WRITE)) {
                    // Call forceFlush which will also take care of clear the OP_WRITE once there is nothing left to
                    // write
                    forceFlush();
                }
```

顺序的理由写在注释里：**先 `finishConnect`**（否则 NIO 会抛 `NotYetConnectedException`）、再 `forceFlush`（先清写队列释放内存）、最后 read；NIO 还额外处理 `readyOps == 0` 的 JDK bug，避免空转。

`NioIoHandle` 只比 `IoHandle` 多一个 `selectableChannel()`，把 `SelectableChannel` 暴露给 `DefaultNioRegistration` 去调 `register(selector, ops, attachment)`。

#### IoOps

`NioIoOps` 把 `SelectionKey` 的四个位封成不可变对象，一共 **7 个常量**：

```java
    public static final NioIoOps NONE = new NioIoOps(0);
    public static final NioIoOps ACCEPT = new NioIoOps(SelectionKey.OP_ACCEPT);
    public static final NioIoOps CONNECT = new NioIoOps(SelectionKey.OP_CONNECT);
    public static final NioIoOps WRITE = new NioIoOps(SelectionKey.OP_WRITE);
    public static final NioIoOps READ = new NioIoOps(SelectionKey.OP_READ);
    public static final NioIoOps READ_AND_ACCEPT = new NioIoOps(SelectionKey.OP_READ | SelectionKey.OP_ACCEPT);
    public static final NioIoOps READ_AND_WRITE = new NioIoOps(SelectionKey.OP_READ | SelectionKey.OP_WRITE);
```

位操作：`isIncludedIn(int)` / `isNotIncludedIn(int)`、`with(ops)`（OR）、`without(ops)`（AND-NOT）、`contains(NioIoOps)`（复合位判定，`IoHandle.handle` 里就靠它分派）。缓存在 **Event** 层：`eventOf(value)` 走 `EVENTS[]`（`all.value + 1` 开班，`all` = 四个位的并），命中就复用同一个 `NioIoEvent`；`valueOf(int)` 本身就是 `eventOf(value).ops()`，所以热路径里 `addAndSubmit(NioIoOps.WRITE)` 这类调用不会反复分配对象。

#### IoEvent

`NioIoEvent` 只是对 `NioIoOps` 的一层包装；native 侧不同：

| 后端 | IoEvent 形态 |
| :-- | :-- |
| NIO / epoll | 包一层 ops（epoll 的 `EpollIoEvent` 对应 native 位掩码） |
| kqueue | 镜像 `struct kevent` 的六字段（`ident` / `filter` / `flags` / `fflags` / `data` / `udata`） |
| io_uring | 镜像 CQE（`res` / `flags` / `opcode` / `userData`），`extraCqeData` 只在 `IORING_SETUP_CQE32` 下非空 |

kqueue 与 io_uring 的 event 对象由 registration 持有一个实例、通过包私有 `update(...)` 原地复用，分派热路径同样零分配。`extraCqeData` 映射的是共享完成队列内存，**不能在 `handle()` 之外持有引用**。

#### IoRegistration

`DefaultNioRegistration` 持有 `SelectionKey` + `AtomicBoolean canceled`，`submit` 就是一行：

```java
        public long submit(IoOps ops) {
            if (!isValid()) {
                return -1;
            }
            int v = cast(ops).value;
            key.interestOps(v);
            return v;
        }
```

`attachment()` 返回 `key.attachment()`，而注册时 `DefaultNioRegistration` 自己就是 attachment（`selectableChannel.register(selector, ops, this)`），所以 NIO 的 attachment 是 registration 自身。另外三个后端的 attachment 完全不同，见 [Across Transports](#across-transports)。

#### Driving submit from AbstractNioChannel

`AbstractNioChannel` 把 `IoRegistration` 存在 `volatile registration` 字段里，两个辅助方法封装「读改-提交」：

```java
    protected void addAndSubmit(NioIoOps addOps) {
        int interestOps = selectionKey().interestOps();
        if (!addOps.isIncludedIn(interestOps)) {
            try {
                registration().submit(NioIoOps.valueOf(interestOps).with(addOps));
            } catch (Exception e) {
                throw new ChannelException(e);
            }
        }
    }
```

（`removeAndSubmit` 结构相同，判断条件反过来、用 `without`。）这两个方法是 4.2 新增：4.1 里各处直接调 `SelectionKey.interestOps(...)`，现在全部委托给 registration，且把异常统一包成 `ChannelException`。注意它们仍是「先读当前位、再整体提交」——`submit` 的入参是**完整的** ops 集合，不是增量。

#### Registration Flow

注册发生在 `AbstractNioChannel.doRegister()`：

```java
    @SuppressWarnings("unchecked")
    @Override
    protected void doRegister(ChannelPromise promise) {
        assert registration == null;
        ((IoEventLoop) eventLoop()).register((AbstractNioUnsafe) unsafe()).addListener(f -> {
            if (f.isSuccess()) {
                registration = (IoRegistration) f.getNow();
                promise.setSuccess();
            } else {
                promise.setFailure(f.cause());
            }
        });
    }
```

注销走 `doDeregister()`：把字段置 `null` 后 `cancel()`。这就是 4.2 的注册契约——**`IoRegistration` 是 Channel 与后端之间的唯一凭证**。

`NioEventLoop` 这个 4.1 门面还在，但 `run()` 里已经没有 select 循环，只剩几个委派（`selectorProvider()` / `rebuildSelector()` / `registeredChannels()`）；唯一还有真实逻辑的是 `register(SelectableChannel, int interestOps, NioTask<?>)`——它把旧式 `NioTask` 包成 `NioSelectableChannelIoHandle` 再注册，并且为了避免 `AbstractSelectableChannel.register` 抢 Selector 内部锁而阻塞，整个动作先 `submit(...).sync()` 投到 loop 线程执行。

#### Across Transports

`IoOps` 在四个后端里有三种完全不同的形态，差异直接来自底层系统调用模型：

| Transport | IoOps 形态 | 设计要点 |
| :-- | :-- | :-- |
| NIO | 位掩码（`SelectionKey.OP_*`） | 7 个常量 + `EVENTS[]` 缓存 |
| epoll | 位掩码（native `EPOLL*` 常量） | 与 NIO 同构，但 `EPOLLOUT` 兼作 connect 完成通知，`EPOLLRDHUP` 提供半关闭 |
| kqueue | **kevent 四元组**（filter/flags/fflags/data） | 不是位掩码；每个 filter（`EVFILT_READ` / `EVFILT_WRITE`）各一条 kevent |
| io_uring | **完整 SQE 镜像** | 不是「兴趣声明」而是「操作本身」——completion-based 模型 |

`EpollIoOps` 的 6 个常量来自 `Native`：`EPOLLIN` / `EPOLLOUT` / `EPOLLERR` / `EPOLLRDHUP` / `EPOLLET` / `NONE`，另有三条包私有组合掩码（`EPOLL_ERR_OUT_MASK` 等）供内部快速判定。它的 `EVENTS` 数组按 `all.value + 2` 开班，`all` **不含 `EPOLLET`**——ET 是修饰位，不参与「就绪事件组合」。

`KQueueIoOps` 直接镜像 `struct kevent` 字段，**没有预定义常量、没有位运算、没有缓存数组**，只有一个工厂方法 `newOps(filter, flags, fflags)`；`IoUringIoOps` 则是 64 字节 `io_uring_sqe` 的完整镜像，每个 opcode 一个静态工厂（`newAccept` / `newConnect` / `newPollAdd` / `newAsyncCancel` 等）。

`attachment()` 的语义四家全不同，这点最容易踩：

| Transport | `attachment()` 返回 |
| :-- | :-- |
| NIO | registration 自身 |
| epoll / kqueue | 各自的 `nativeArrays`（native 事件数组等资源持有者） |
| io_uring | `IoUringIoHandler` 本体 |

### IoHandlerContext

`SingleThreadIoEventLoop` 实现了 `IoHandlerContext`，给 handler 暴露五个方法。它是 4.2.22 里变化最大的一块：

| 方法 | 语义 |
| :-- | :-- |
| `canBlock()` | `!hasTasks && !hasScheduledTasks && !canSuspend()`——有任务、有定时任务、或马上要挂起，都不许阻塞 |
| `delayNanos(long)` | 最近一个定时任务还有多久；**没有定时任务时返回 1 秒兜底**（`SCHEDULE_PURGE_INTERVAL`），不是无穷大 |
| `deadlineNanos()` | 最近定时任务的绝对截止时间，没有则 `-1` |
| `shouldReportActiveIoTime()` | `isSuspensionSupported() \|\| ioRatio != 100`——只在需要统计时才计时，避免默认路径多一次 `nanoTime()` |
| `reportActiveIoTime(long)` | handler 把「真正处理就绪事件」的耗时上报给 loop，作为任务时间片的输入 |

三个读点：

- **`canBlock()` 里那条 `!canSuspend()` 不是凑数**：`trySuspend()` 只唤醒 handler、不投递任务，而 handler 允许「loop 醒着时丢掉唤醒」（它假定你宣告即将阻塞后才会重新找工作）。不报告「不能阻塞」，挂起请求会一直悬着。
- **`canSuspend` 本身还被覆写成 `super.canSuspend(state) && numRegistrations.get() == 0`**：**只要这个 loop 上还挂着注册（还有 Channel），它就永远不会被挂起**。自动伸缩只对「彻底空闲的 loop」生效，不会把正在服务的 loop 缩掉。
- **`delayNanos` 有 1 秒兜底**，所以空闲 loop 的 select 最长约 1 秒就会醒一次——这是给「已取消的定时任务惰性清理」留的节拍。真正想无限阻塞，只有自定义 `IoHandler` 返回 `Long.MAX_VALUE` 才会走到 `select(0)` 那一支。

### Migration

4.2 中所有 transport-specific 的 `EventLoopGroup` 均已 `@Deprecated`，Javadoc 一律指向 `MultiThreadIoEventLoopGroup` + 对应 `IoHandler.newFactory()`：

| 旧类 | 4.2 状态 | 新写法 |
| :-- | :-- | :-- |
| `NioEventLoopGroup` | 保留，`@Deprecated`，继承 `MultiThreadIoEventLoopGroup` | `new MultiThreadIoEventLoopGroup(NioIoHandler.newFactory())` |
| `EpollEventLoopGroup` | 保留，`@Deprecated` | `new MultiThreadIoEventLoopGroup(EpollIoHandler.newFactory())` |
| `KQueueEventLoopGroup` | 保留，`@Deprecated` | `new MultiThreadIoEventLoopGroup(KQueueIoHandler.newFactory())` |
| `NioEventLoop` / `EpollEventLoop` | 保留，`@Deprecated`；`run()` 已无 IO 循环，仅剩委派与兼容逻辑 | 不要再继承它；扩展点换 `IoHandler` |
| `KQueueEventLoop` | **不存在** | kqueue 只有 handler |
| `IoUringEventLoopGroup` / `IoUringEventLoop` | **不存在** | io_uring 只有 handler |

四个 `newFactory()` 的重载：

| Transport | 重载 |
| :-- | :-- |
| NIO | `newFactory()` / `newFactory(SelectorProvider)` / `newFactory(SelectorProvider, SelectStrategyFactory)` |
| epoll | `newFactory()` / `newFactory(int maxEvents, SelectStrategyFactory)` |
| kqueue | `newFactory()` / `newFactory(int maxEvents, SelectStrategyFactory)` |
| io_uring | `newFactory()` / `newFactory(int ringSize)` / `newFactory(IoUringIoHandlerConfig)` |

返回的都是函数式接口 `IoHandlerFactory`，唯一方法是 `IoHandler newHandler(ThreadAwareExecutor ioExecutor)`，所以也可以自己写 lambda 替换后端。

> [!NOTE]
> 三个原生后端的 `newFactory(...)` 在**构造工厂时**就调 `ensureAvailability()`，原生库缺失或内核过低会在这里立刻抛 `UnsatisfiedLinkError` / `UnsupportedOperationException`，而不是等 bind 才炸。NIO 没有这道检查（JDK 自带，必然可用）。

`MultiThreadIoEventLoopGroup` 有 7 个 public 构造器（`(IoHandlerFactory)`、`(int, IoHandlerFactory)`、`(ThreadFactory, IoHandlerFactory)`、`(Executor, IoHandlerFactory)`、`(int, Executor, IoHandlerFactory)`、`(int, ThreadFactory, IoHandlerFactory)`、`(int, Executor, EventExecutorChooserFactory, IoHandlerFactory)`），`new MultiThreadIoEventLoopGroup(factory)` 转发为 `this(0, factory)`，`nThreads == 0` 用默认线程数。它**没有静态 `create(...)` 工厂方法**，也没有 `MultiThreadIoEventLoop` 这个类——单线程侧叫 `SingleThreadIoEventLoop`。

## NIO

### Run and Select

`NioIoHandler#run(IoHandlerContext)` 只做三件事：问策略、select、处理就绪：

```java
    public int run(IoHandlerContext context) {
        int handled = 0;
        try {
            try {
                switch (selectStrategy.calculateStrategy(selectNowSupplier, !context.canBlock())) {
                    case SelectStrategy.CONTINUE:
                        if (context.shouldReportActiveIoTime()) {
                            context.reportActiveIoTime(0); // Report zero as we did no I/O.
                        }
                        return 0;

                    case SelectStrategy.BUSY_WAIT:
                        // fall-through to SELECT since the busy-wait is not supported with NIO

                    case SelectStrategy.SELECT:
                        select(context);
                        // fall through
                    default:
                }
            } catch (IOException e) {
                // If we receive an IOException here its because the Selector is messed up. Let's rebuild
                // the selector and retry. https://github.com/netty/netty/issues/8566
                rebuildSelector0();
                handleLoopException(e);
                return 0;
            }
```

没有 4.1 式的 `fallthrough` 布尔标志，靠 switch 穿透落到 `SELECT`。`CONTINUE` 要**显式上报 0 纳秒**：否则 `activeIoTimeNanos` 是 -1（未上报），任务预算会走「直接给满」那条分支，两种情况就分不开了。

select 本体在 4.2.22 已被三态唤醒重写（详见 [EventLoop 的 Selector 段](/docs/CS/Framework/Netty/EventLoop.md?id=selector)），这里只抓两个与 transport 相关的点：

```java
    public void wakeup() {
        if (!executor.isExecutorThread(Thread.currentThread()) && wakeupState.get() != WAKEUP_REQUESTED
                && wakeupState.getAndSet(WAKEUP_REQUESTED) == SELECTING) {
            selector.wakeup();
        }
    }
```

- **只有正在 select 阻塞时才碰 selector**；loop 醒着时唤醒是纯内存操作。
- **超时由 `context.delayNanos()` 决定，且永不无限**（无定时任务时 1 秒兜底）。4.1 里 select 的 timeout 由 `taskQueue.poll(...)` 自己算，两套逻辑合一在 EventLoop 里；4.2 把「下一个定时任务什么时候到期」的决策收到 context，handler 只负责用这个值约束阻塞。

空轮询（JDK epoll bug）的防护仍在 handler 里：连续提前返回累计到 `SELECTOR_AUTO_REBUILD_THRESHOLD`（`io.netty.selectorAutoRebuildThreshold`，默认 512，小于 3 会被夹成 0 等于关闭）就重建 selector；线程被 `interrupt()` 导致的提前返回**不重建**，只打 debug 日志。重建逻辑 `rebuildSelector0()` 从 `NioEventLoop` 搬到了 `NioIoHandler`，`NioEventLoop#rebuildSelector()` 只剩委派。

### SelectedKeys Optimization

JDK 的 `Selector.selectedKeys()` 返回 `Set<SelectionKey>`，遍历要建 Iterator、要算哈希。Netty 用反射（Java 9+ 走 `Unsafe`）把 `sun.nio.ch.SelectorImpl` 的 `selectedKeys` 与 `publicSelectedKeys` 换成自己的数组实现：

- `-Dio.netty.noKeySetOptimization=true` 整体关闭，任何一步替换失败都静默退回普通 selector（`processSelectedKeysPlain`，空集就返回，不建 Iterator，netty#597）；
- 优化路径里逐个把 `keys[i]` 置 `null`：让已关闭 Channel 的 `SelectionKey` 能被 GC（netty#2363）。一旦本轮 `needsToSelectAgain`（累计注销 key 到 256 个触发），先 `reset(i + 1)` 清掉剩下的槽位，再 `selectAgain()` 并把下标倒回 0 —— 不在过期的就绪集上继续分派。

这段逻辑在 `NioIoHandler#openSelector()` 里，4.1 时它位于 `NioEventLoop`。

### Read and Write

读是把 JDK channel 的字节读进 `ByteBuf`，`attemptedBytesRead` 与 `recvBufAllocHandle` 决定本次读多少：

```java
    protected int doReadBytes(ByteBuf byteBuf) throws Exception {
        final RecvByteBufAllocator.Handle allocHandle = unsafe().recvBufAllocHandle();
        allocHandle.attemptedBytesRead(byteBuf.writableBytes());
        return byteBuf.writeBytes(javaChannel(), allocHandle.attemptedBytesRead());
    }
```

写侧先把 `ChannelOutboundBuffer` 转成 `ByteBuffer[]`，再按段数分派给 JDK。`nioBufferCount() == 0` 说明队头不是纯 `ByteBuf`（`FileRegion` 之类），退回 `doWrite0(in)` 逐个处理：

- 单段 → `javaChannel().write(buffer)`
- 多段 → `javaChannel().write(nioBuffers, 0, nioBufferCnt)`（`writev` 语义）
- 代码里特意保留注释：即使只有一段也优先用 `nioBuffers()`，绕开 JDK 的一个数据损坏 bug（netty#2761）

`writeSpinCount` 默认 **16**（`DefaultChannelConfig`），预算用尽后走 `incompleteWrite(writeSpinCount < 0)`：

- 传 `true`（`write` 返回 ≤ 0，socket 暂时写不进去）→ `setOpWrite()`，即 `addAndSubmit(NioIoOps.WRITE)`
- 传 `false`（预算耗尽但 socket 仍可写）→ `clearOpWrite()`，并把 `flushTask` 重新投回 loop：让出这一轮，下一轮再试

这两个动作在 4.2 里**不再直接改 `SelectionKey.interestOps`**，而是走 `addAndSubmit` / `removeAndSubmit`——transport 只声明意图，翻译交给 registration。

### Limits

NIO 的短板不在性能而在**能力**：JDK `SocketChannel` 拿不到 `TCP_CORK`、`TCP_NOTSENT_LOWAT`、`SO_BUSY_POLL`、`sendmmsg` 这类 Linux 特有选项（见 [Options](#options)）；读必须经 `ByteBuffer` 中转（堆外地址不能直传 syscall）；JDK Selector 自身有空轮询的历史 bug。跨平台、零依赖是它唯一的、也是决定性的优势。

## epoll

### Handler and Loop

`EpollEventLoop` 在 4.2 同样 `@Deprecated`，类体里只有 `registeredChannels()` / `registeredChannelsIterator()` 两个委派方法，**不含任何 `epoll_wait` 逻辑**；真正的循环在 `EpollIoHandler#run`。epoll 包**同时保留了 group 与 loop**（都已废弃），这一点与 kqueue 不同。

`run()` 的关键是把 `epoll_wait` 的返回值**打包/解包两次**，省掉额外的布尔返回：

- 内核返回的是一个 long：`Native.epollReady(result)` = `(int) (result >> 32)` 取出就绪数，`Native.epollTimerWasUsed(result)` = `(result & 0xff) != 0` 取出「timerfd 是否被触发」；
- `processReady` 处理时又重新打包进一个 int：普通 fd 事件 `result += 2`、timerfd 事件 `result |= 1`，于是 `packed >>> 1` 是就绪数、`packed & 1` 是 timer 标志。`run()` 只读 `handled = packed >>> 1`，看到 `(packed & 1) != 0` 就把 `prevDeadlineNanos` 重置为 `NONE`。

事件数组默认 4096 且**可随负载翻倍增长**：`newFactory()` 走 `maxEvents = 0`，此时 `allowGrowing = true`、`events = new EpollEventArray(4096)`；某一轮 `strategy == events.length()`（数组被填满）就 `events.increase()`。显式传 `maxEvents` 则关闭增长。

### Wakeup and Timerfd

epoll 的超时与唤醒**不靠 `epoll_wait` 的 timeout 参数**，而是两个额外 fd，都在 handler 构造时以 `EPOLLIN | EPOLLET` 注册——用户 Channel 一律水平触发（见 [Trigger Mode](#trigger-mode)），所以 `EPOLLET` 在 4.2 只剩这两个内部 fd 和 `EpollIoOps` 的常量定义用得上：

- **eventFd（唤醒）**：`wakeup()` 先把 `nextWakeupNanos` 置成哨兵值 `AWAKE`，**只有当它原来的值不是 `AWAKE`**（说明 loop 真的在等）才 `Native.eventFdWrite(eventFd, 1L)`。loop 在 wait 结束后回读这个字段，发现是 `AWAKE` 就置 `pendingWakeup = true`，下一轮改走 timeboxed 路径。若下一轮没取到 eventFd 事件，先用 1 秒兜底的 `epollWaitTimeboxed()` 再等一次；超时仍无则记 `Missed eventfd write (not seen after > 1 second)` 警告并清标志——防止一次丢失的 write 让 loop 永久阻塞。
- **timerFd（超时）**：阻塞前比较 `context.deadlineNanos()`（没有定时任务时置 `NONE`）与缓存的 `prevDeadlineNanos`。两者相同就 `epollWaitNoTimerChange()`——照旧 `epoll_wait`，但**不重新 arm timerfd**；变了才 `epollWait(context, curDeadlineNanos)` 把 timerfd 重新装填，并据 `epollTimerWasUsed` 更新 `prevDeadlineNanos`（timer 已触发就重置为 `NONE`，强制下轮重新 arm）。

唤醒竞态全靠 `nextWakeupNanos` 这一个 AtomicLong：阻塞前写入「下一个 deadline」，唤醒方 `getAndSet(AWAKE)` 把它翻成哨兵；wait 返回后若发现哨兵还在（没人翻过，说明有人在 wait 期间提交了任务而没写 eventfd），就置 `pendingWakeup = true` 让下一轮立刻返回。这和 NIO / kqueue 的三态 `wakeupState` 是两套实现，目的相同。

### Registration

`DefaultEpollIoRegistration` 的核心是一个三态状态机：`Pending`（还没 `epoll_ctl(ADD)`）→ `Added` → `Cancelled`。`submit` 整个方法体 `synchronized (this)`：

```java
        public long submit(IoOps ops) {
            EpollIoOps epollIoOps = cast(ops);
            try {
                synchronized (this) {
                    switch (state) {
                        case Cancelled:
                            return -1;
                        case Pending:
                            if (epollIoOps.value == EpollIoOps.NONE.value) {
                                // 0 is a special value that basically means we should remove the registration.
                                // As we did not add the fd yet we should just return.
                                return 0;
                            }
                            Native.epollCtlAdd(epollFd.intValue(), handle.fd().intValue(), epollIoOps.value);
                            state = RegistrationState.Added;
                            return epollIoOps.value;
                        case Added:
                            if (epollIoOps.value == EpollIoOps.NONE.value) {
                                // 0 means there is nothing to handle anymore, unregister the fd as otherwise
                                // we might get notified forever because of EPOLLHUP / EPOLLERR.
                                Native.epollCtlDel(epollFd.intValue(), handle.fd().intValue());
                                return 0;
                            }
                            Native.epollCtlMod(epollFd.intValue(), handle.fd().intValue(), epollIoOps.value);
                            return epollIoOps.value;
                        default:
                            throw new IllegalStateException();
                    }
                }
            } catch (IOException e) {
                throw new UncheckedIOException(e);
            }
        }
```

与 NIO 的 `DefaultNioRegistration` 对照，四个关键差异：

- **锁**：NIO 的 `key.interestOps()` 由 Selector 内部锁保护，`epoll_ctl` 没有这层保证，registration 自己 `synchronized`；异常也被包成 `UncheckedIOException`。
- **`NONE` 必须真的 `DEL`**：不是「什么都不关注」，而是「注销」。留在 epoll 兴趣集里的 fd 会因 `EPOLLHUP` / `EPOLLERR` 永远触发通知。
- **`register()` 不调任何 `epoll_ctl`**：只把 registration 放进以 fd 为键的 `IntObjectHashMap`（初容量 4096），真正的 `ADD` 推迟到第一次提交非 `NONE` 的 ops——这就是 `Pending` 初态的意义。
- **cancel 有 FD 复用防护**：先在 synchronized 块置 `Cancelled`，再按调用线程分流（loop 线程内直接 `cancel0()`，否则 `executor.execute(this::cancel0)`）。`cancel0()` 从 map 按 fd 摘除时，若摘出来的不是自己（fd 关闭后被内核复用给新 Channel），要放回原 registration 并直接返回；`epollCtlDel` 也只在 fd 仍打开时调用——fd 关闭时内核会自动把它从 epoll 移除。

就绪分派是 fd → registration 的查表：查不到说明 fd 已废弃但还留在兴趣集里，此时**主动 `epollCtlDel` 清理**，否则这个僵尸 fd 的 HUP/ERR 会每轮都触发一次空分派。

### Read Loop

epoll 侧的读循环用「读满即可能还有」的启发式，方法名与 NIO 不同：

- `AbstractEpollChannel#shouldBreakEpollInReady(config)`：输入已关闭、且不允许半关闭（或已见过错误）时跳出；
- `EpollRecvByteAllocatorHandle#maybeMoreDataToRead()`：`lastBytesRead() == attemptedBytesRead()` 就认为可能还有。

kqueue 侧有同名的 `maybeMoreDataToRead()`，但 `continueReading` 的条件换成 `readEOF`；NIO 侧的方法名是 `shouldBreakReadReady()`。

> [!NOTE]
> 4.2 中 `epollInReadyRunnablePending` 字段已完全移除——「边缘触发下必须循环读到 EAGAIN」的旧逻辑被上述启发式统一取代。

### Trigger Mode

**4.2 里 `EpollMode` 整个枚举已 `@Deprecated`，Netty 一律使用水平触发**：

```java
/**
 * @deprecated Netty always uses level-triggered mode.
 */
@Deprecated
public enum EpollMode {
    EDGE_TRIGGERED,
    LEVEL_TRIGGERED
}
```

`EpollChannelConfig#getEpollMode()` 恒返回 `LEVEL_TRIGGERED`，`setEpollMode(...)` 只打一条 debug 日志然后返回 `this`（no-op）。`EpollChannelOption.EPOLL_MODE` 同样是废弃常量。用户 Channel 全部 LT，**没有任何系统属性可以改回边缘触发**；`EPOLLET` 只剩内部 eventFd / timerFd 注册和 `EpollIoOps` 里的常量定义。

### Write

分派先看 `ByteBuf` 有没有内存地址：

```java
        if (buf.hasMemoryAddress() || buf.nioBufferCount() == 1) {
            return doWriteBytes(in, buf);
        } else {
            ByteBuffer[] nioBuffers = buf.nioBuffers();
            return writeBytesMultiple(in, nioBuffers, nioBuffers.length, readableBytes,
                    config().getMaxBytesPerGatheringWrite());
        }
```

三条路径：

| 场景 | 系统调用 | 说明 |
| :-- | :-- | :-- |
| 单缓冲、有堆外地址 | `sendAddress` | 地址直传，不构造 `ByteBuffer` |
| 单缓冲、无地址 | `send` | 走 `ByteBuffer` |
| 多段 | `writevAddresses`（`IovArray`）或 `writev` | `IovArray` 复用 native 内存，避免每次建 `ByteBuffer[]` |

与 NIO 的直接差异：

| 维度 | NIO | epoll |
| :-- | :-- | :-- |
| 单缓冲写 | `ch.write(ByteBuffer)` | `sendAddress` / `send` |
| 批量写 | `ch.write(ByteBuffer[], ...)` | `writev` / `writevAddresses` |
| 文件传输 | `FileChannel.transferTo` | `sendFile` / `splice` |
| 重试驱动 | `OP_WRITE` 兴趣位 | `setFlag(EPOLLOUT)` / `clearFlag(EPOLLOUT)` |
| UDP 批量 | 逐个收发 | `sendmmsg` / `recvmmsg` |

### Options

`EpollChannelOption` 继承 `UnixChannelOption`，4.2.22 中自有 **20 个**常量。注意它们的静态类型都是 `ChannelOption<X>` 而不是 `EpollChannelOption<X>`（`valueOf(...)` 返回核心 `ChannelOption`），所以和核心选项混用不会报类型错：

| 常量 | 类型 | 语义 |
| :-- | :-- | :-- |
| `TCP_CORK` | `Boolean` | 攒包，抑制部分发送 |
| `TCP_NOTSENT_LOWAT` | `Long` | 未发送字节水位 |
| `TCP_KEEPIDLE` / `TCP_KEEPINTVL` / `TCP_KEEPCNT` | `Integer` | keepalive 三参数 |
| `TCP_USER_TIMEOUT` | `Integer` | 未确认数据的最长等待 |
| `TCP_DEFER_ACCEPT` | `Integer` | 延迟 accept 到有数据 |
| `TCP_QUICKACK` | `Boolean` | 关闭延迟 ACK |
| `TCP_MD5SIG` | `Map<InetAddress, byte[]>` | TCP MD5 签名 |
| `TCP_FASTOPEN` / `TCP_FASTOPEN_CONNECT` | `Integer` / `Boolean` | 已 `@Deprecated`，指向核心 `ChannelOption` 同名项 |
| `IP_FREEBIND` | `Boolean` | 允许 bind 非本地地址 |
| `IP_BIND_ADDRESS_NO_PORT` | `Boolean` | bind 时不占端口 |
| `IP_TRANSPARENT` / `IP_RECVORIGDSTADDR` | `Boolean` | 透明代理 |
| `IP_MULTICAST_ALL` | `Boolean` | 接收所有组播组 |
| `SO_BUSY_POLL` | `Integer` | 忙轮询微秒数 |
| `MAX_DATAGRAM_PAYLOAD_SIZE` | `Integer` | 单数据报最大载荷 |
| `UDP_GRO` | `Boolean` | UDP 通用接收卸载 |
| `EPOLL_MODE` | `EpollMode` | 已 `@Deprecated`，no-op |

另有从 `UnixChannelOption` 继承的 `SO_REUSEPORT`、`DOMAIN_SOCKET_READ_MODE`。

### Availability

三个原生后端共用一个总开关 `io.netty.transport.noNative`（默认 `false`），`Epoll` / `KQueue` / `IoUring` 的静态块各自读取。不可用有两类原因：显式禁用，或静态块里 `Native.newEpollCreate()` / `newEventFd()` 抛异常（缺 JNI 库、glibc 版本过低、memlock 限制等）。

| Transport | 判定 | 原因 |
| :-- | :-- | :-- |
| epoll | `Epoll.isAvailable()` | `Epoll.unavailabilityCause()` |
| kqueue | `KQueue.isAvailable()` | `KQueue.unavailabilityCause()` |
| io_uring | `IoUring.isAvailable()` | `IoUring.unavailabilityCause()` |

> [!WARNING]
> 官方 Linux 构建链接 GLIBC，使用 musl libc 的发行版（Alpine）不被官方原生库支持，只能退回 NIO。

## kqueue

`KQueueIoHandler` 的用法与 epoll 对称，差别在于类集合：4.2 有 `KQueueEventLoopGroup`（已 `@Deprecated`）但**没有 `KQueueEventLoop`**；epoll 两个都有。真正承载 `kevent` 循环的从来是 `KQueueIoHandler`。适用于 macOS / BSD。

读循环的方法名保留 `shouldBreakReadReady()`（与 NIO 同名），与 epoll 的 `shouldBreakEpollInReady()` 不同。

### Registration via changeList

kqueue 的 `submit` **不立即做系统调用**：它把 kevent 追加到 `changeList`（native 内存的 `KQueueEventArray`），等下一轮 `Native.keventWait(kqueueFd, changeList, eventList, ...)` 时随 changelist 一起提交内核，返回后清空。

要点：

- **`udata` 固定写 registration id**：kevent 返回时靠它把事件路由回 registration（`KQueueIoEvent.udata()`）。
- **跨线程提交要转投**：不在 loop 线程时 `executor.execute(() -> evSet(...))`。`submit` 的返回值只有 `-1`（registration 已失效）和 `0`（已追加进 changeList）两种，没有可用的提交 token——kqueue 的取消从不靠返回值。
- **`KQUEUE_WAKE_UP_IDENT = 0` 被保留**给内部 wakeup user event，`register()` 会拒绝这个 ident。
- **cancel 是两段式**：CAS 置 `canceled` 后不立刻从 registrations map 删除，而是置 `cancellationPending` 并投入 `cancelledRegistrations` 队列，等本轮已取出的事件全部处理完再统一移除——否则「已取出但还没分派」的事件会查到空注册。取消之后 `isValid()` 立刻为 false（`submit` 返回 `-1`），已排队的事件则由 `handle()` 里的 `cancellationPending` 检查直接丢弃。

### Wakeup via EVFILT_USER

kqueue 没有 eventfd / timerfd，它把唤醒建模成一个 **`EVFILT_USER` 类型的 kevent**：ident 固定 0，构造时用 `Native.keventAddUserEvent(kqueueFd, 0)` 注册，之后唤醒就是 `Native.keventTriggerUserEvent(kqueueFd, 0)`。

4.2.22 的唤醒与 NIO 走**同一套三态状态机**（`AWAKE` / `SELECTING` / `WAKEUP_REQUESTED`），而不是 4.1 的布尔 `wakenUp`：

```java
    public void wakeup() {
        if (!executor.isExecutorThread(Thread.currentThread()) && wakeupState != WAKEUP_REQUESTED
                && WAKEUP_STATE_UPDATER.getAndSet(this, WAKEUP_REQUESTED) == SELECTING) {
            // Only needed if the event loop is about to block or already blocked. In every other state it will
            // see the request (or the work that came with it) before it blocks the next time.
            wakeup0();
        }
    }
```

`kqueueWait(context)` 的口径与 NIO 的 `select()` 完全一致：先 `CAS(AWAKE → SELECTING)`，失败说明「醒着时有人请求过唤醒」，`lazySet` 回 `AWAKE` 后走 `kqueueWaitNow()`（timeout 0）立刻收割一次；成功则在 try 里再查一次 `canBlock()` 与 `WAKEUP_REQUESTED`（覆盖「刚发布 SELECTING、任务才到」的窗口，否则任务可能被压到 wait 超时、装了 `IdleStateHandler` 时甚至压到 idle 超时），最后 `finally` 里 `lazySet(AWAKE)` 复位。

超时把 `context.delayNanos()` 拆成秒 + 纳秒传进 `keventWait`（秒数受 `KQUEUE_MAX_TIMEOUT_SECONDS` 夹取），没有定时任务时就是 1 秒兜底；`eventList` 会 grow（`strategy == eventList.capacity()` 时 `eventList.realloc(false)`），与 epoll 的 `allowGrowing` 同构。`BUSY_WAIT` 同样不支持，fall-through 到 `SELECT`。

## io_uring

包路径 `io.netty.channel.uring`（4.1 时代的孵化器包 `io.netty.incubator.channel.uring` 已迁入正式包）。4.2 中**只有 `IoUringIoHandler`，没有 `IoUringEventLoopGroup` / `IoUringEventLoop`**——旧写法在这里没有对应的过时类，必须直接按 `IoHandler` 写。它是 `public final class`，没有任何 `@Deprecated`。

<div style="text-align: center;">

![epoll 与 io_uring 的两次/一次系统调用](./img/uring-proactor-lanes.svg)

</div>

<p style="text-align: center;">图 2. Reactor 与 Proactor 的调用次数差别：读法为「左列 epoll 先通知就绪再同步 read，右列 io_uring 提交 recv 后由内核搬数据、CQE 回来时 buffer 已满」。</p>

内核模型、SQ/CQ 环结构、CQE 语义见 [io_uring](/docs/CS/Framework/Netty/ioUring.md)，本节只讲「Netty 怎么把它接进 `IoHandler`」。

### Configuration

```java
// 默认 ring size（128）
EventLoopGroup group = new MultiThreadIoEventLoopGroup(IoUringIoHandler.newFactory());

// 只指定 ring size
EventLoopGroup group2 = new MultiThreadIoEventLoopGroup(IoUringIoHandler.newFactory(256));

// 完整配置：ring size / cq size 等
IoUringIoHandlerConfig config = new IoUringIoHandlerConfig()
        .setRingSize(256)
        .setCqSize(512);
EventLoopGroup group3 = new MultiThreadIoEventLoopGroup(IoUringIoHandler.newFactory(config));
```

`IoUringIoHandlerConfig` 的可调项（setter 都返回 `this`，可链式）：`ringSize`、`cqSize`、`maxBoundedWorker`、`maxUnboundedWorker`、`bufferRingConfigs`、`singleIssuer`（默认 `true`）；字段默认值直接取 `IoUring.DEFAULT_RING_SIZE` / `DEFAULT_CQ_SIZE`。

门槛与默认值：

| 项 | 值 |
| :-- | :-- |
| JDK | 9+（`PlatformDependent.javaVersion() >= 9`） |
| 内核 | 硬下限 **5.9**（`Native.checkKernelVersion`，`-Dio.netty.transport.iouring.enforceKernelVersion=false` 可降级为只告警）；README 推荐 5.14 |
| ring 大小 | `DEFAULT_RING_SIZE = max(16, io.netty.iouring.ringSize)`，默认 **128** |
| CQ 大小 | `DEFAULT_CQ_SIZE = max(DEFAULT_RING_SIZE, io.netty.iouring.cqSize)`，cqSize 默认 4096；内核不支持 `IORING_SETUP_CQ_SIZE` 时不用该值，可 `setCqSize` 覆盖 |
| iovec | `io.netty.iouring.numElementsIoVec` 默认 `10 * IOV_MAX` |

能力探测（`Native.ioUringProbe`，缺失即降级，无需开关）：multishot accept / recv、zero-copy send、splice、UDS 查询、buffer ring incremental。

### Submission and Completion

`IoRegistration.submit()` 在 io_uring 下**返回值有真实语义**：它返回一个 long 型提交标识，之后连同 opcode 一起塞进 `IoUringIoOps.newAsyncCancel(flags, userData, data)` 就能取消这次操作。内部有快慢两条路径：

- **fast path**：`userData` 装得进 short 时，把 `registrationId + opcode + data` 打包进 SQE 的 `user_data` 字段，CQE 回来一次解包即可路由，不查表；
- **slow path**：否则走 `pendingOps` 旁表，token 形如 `Long.MIN_VALUE | sequence`（负号位天然与 fast path 分区），内部保留值 `EVENTFD_TOKEN`（sequence 1）与 `RINGFD_TOKEN`（sequence 2），普通提交从 3 起。

其余三条：

- **`registrationId` 恒为正**：从 1 递增、到 `Integer.MAX_VALUE` 回绕到 1——正值就是「普通 Channel 完成事件」的标识。
- **跨线程提交**：不在 loop 线程时 `executor.execute(...)` 转投后再入 SQ；入队不触发 `io_uring_enter`，由 handler 主循环统一 submit。
- **`IOSQE_CQE_SKIP_SUCCESS` 不支持**：设计前提是「每次提交至少回一个 CQE」，这个标志只在失败时产生 CQE，所以直接抛 `IllegalArgumentException`。

### UserData Encoding

fast path 的打包位布局（`UserData.encode`，注释里带 ASCII 图）：

```text
 63             32 31      24 23      16 15       0
[      id        ][ unused ][   op    ][   data    ]
```

即 `(id << 32) | (op << 16) | data`。因为 `id` 恒正，编码结果符号位恒 0——完成侧只需判断 **`udata >= 0` 即 fast path**，一次解包拿到 registrationId 直接查 `registrations` map。

<div style="text-align: center;">

![CQE 的路由链与各操作的 opcode](./img/uring-cqe-dispatch.svg)

</div>

<p style="text-align: center;">图 3. CQE 回来后的路由链：读法为「user_data 解码出 id 与 op，查 registrations 表，落到当初提交这次操作的那个 handle」。</p>

### Completion Dispatch

`IoUringIoHandler#handle` 的分派顺序就是一张四分支表：

```java
    private boolean handle(int res, int flags, long udata, ByteBuffer extraCqeData) {
        try {
            if (udata == EVENTFD_TOKEN) {
                handleEventFdRead();
                return false;
            }
            if (udata == RINGFD_TOKEN) {
                return false;
            }
            if (udata >= 0) {
                handleFastPath(res, flags, udata, extraCqeData);
                return true;
            }
            handleSlowPath(res, flags, udata, extraCqeData);
            return true;
        } catch (Error e) {
            throw e;
        } catch (Throwable throwable) {
            handleLoopException(throwable);
            return true;
        }
    }
```

1. `EVENTFD_TOKEN` → eventfd 读完成（唤醒回执）：`handleEventFdRead()` 把 `eventfdReadSubmitted`（在途 eventfd read 的提交 token，0 表示没有）置 0、放开 `eventfdAsyncNotify` 闸门，并在未关闭时**重新提交下一次 eventfd 读**——「一次唤醒对应一次预挂的 eventfd read」，不重新 arm 下一次唤醒就发不出去；
2. `RINGFD_TOKEN` → 内部超时 NOP / timeout SQE 完成，直接忽略；
3. `udata >= 0` → fast path，解包查 map；registration 已取消则 debug 日志丢弃（迟到的 CQE）；
4. 其余 → slow path，`pendingOps` 查旁表取 id / op / userData 再路由——两条路径共用同一张 live 表，取消语义一致。

slow path 的槽位回收有一个 multishot 细节：**只有 CQE 未置 `IORING_CQE_F_MORE`**（内核声明这个 SQE 不会再产出 CQE）才 `release(slot)`；multishot 是一个 token 对应一串 CQE，提前释放会把后续完成路由成 unknown sequence。

### Timeout and Wakeup

阻塞超时**不用 `io_uring_enter` 的参数**，而是往 SQ 里追加一条 `IORING_OP_TIMEOUT`（`addTimeout(timeoutMemoryAddress, RINGFD_TOKEN)`）或 `addLinkTimeout(...)`，随 `submitAndGet()` 一起提交。所有超时共用同一块 `timeoutMemory`，源码注释写明前提：「只有紧随其后立刻 submit 才安全」，因为内核在 submit 后才把 timespec 视为 stable。

唤醒走 eventfd + 一个布尔闸，4.2.22 还多了一层**写入者闸门**防止写已关闭的 fd：

```java
    public void wakeup() {
        if (!executor.isExecutorThread(Thread.currentThread()) &&
            !eventfdAsyncNotify.getAndSet(true)) {
            // Reserve a writer slot so the event-loop thread cannot close the eventfd while we are in the
            // middle of eventFdWrite(). If the gate has already been closed (loop is being destroyed),
            // simply drop the wakeup: there is no loop left to wake up, and writing to a closed (and
            // possibly recycled) fd would either throw EBADF or, worse, hit an unrelated fd.
            int s;
            do {
                s = wakeupWriters.get();
                if ((s & WAKEUP_CLOSED) != 0) {
                    return;
                }
            } while (!wakeupWriters.compareAndSet(s, s + 1));
```

`eventfdAsyncNotify` 保证同一时刻只有一个待处理的 eventfd write；`WAKEUP_CLOSED` 位表示 loop 正在销毁，此时**宁可丢掉这次唤醒**，也不能写一个可能已被复用的 fd。拿到写入槽位后才是 `Native.eventFdWrite(eventfd, 1L)`，并在 `finally` 里 `wakeupWriters.decrementAndGet()` 归还槽位。

一轮的阻塞策略：`!completionQueue.hasCompletions() && context.canBlock()` → 若 `eventfdReadSubmitted == 0` 先 `submitEventFdRead()` arm 好唤醒回执（`deadlineNanos == -1` 时 timeout 传 -1，否则 `delayNanos`），再 `submitAndWaitWithTimeout(sq, false, timeoutNanos)`；已有完成事件则只 `submitAndClearNow`（顺手再捞一次），不阻塞。每轮最多收割 128 批，检测到 `IORING_SQ_CQ_OVERFLOW` 会 warn 提示调大 ring——CQ 溢出时内核把事件攒着，延迟会出现毛刺。

### Buffer Ring

io_uring 独有的**内核侧 buffer pool**：handler 启动时按每个 `bgId` 调 `Native.ioUringRegisterBufRing(ringFd, bufferRingSize, bufferGroupId, flags)` 注册到内核，返回的内存地址包成 `IoUringBufferRing`，放进 `registeredIoUringBufferRing` 按 `bgId` 查找。

- `IoUringBufferRingConfig` 的旧 public 构造器已 `@Deprecated`，应改用 `IoUringBufferRingConfig.builder()`；`batchSize`（每次扩容批增多少 buffer）被限制在 `[1, bufferRingSize]` 且取 2 的幂，默认取 `bufferRingSize / 2`；
- `incremental = true` 要求 `IoUring.isRegisterBufferRingIncSupported()`，否则构造时直接抛 `IllegalArgumentException`；
- `IOU_PBUF_RING_INC` 走 incremental 模式，允许运行时扩容/缩容，不必一次注册定死；
- 提交 recv 类 SQE 时把 `IOSQE_BUFFER_SELECT` 塞进 flags，内核从指定 `bgId` 的 ring 里自动分配 buffer，CQE 附带回分配的 buffer ID，用户侧经 `IoUringBufferRingAllocator` 回收。

这是 epoll / kqueue 拿不到的：它们只能让用户预分配好 `ByteBuffer` 交给 syscall，内核看不到 buffer pool 结构。

### Zero-Copy and Multishot

两个包私有的 zero-copy 发送工厂（供 `IoUringStreamChannel` 等实现类组装 SQE 用，不是公开 API）：

- `newSendZc(...)` → `IORING_OP_SEND_ZC`，内核从用户指针直接 DMA 到网卡，省一次拷贝；运行时探测 `IORING_SEND_ZC_SUPPORTED`，不支持退回普通 send。
- `newSendmsgZc(...)` → `IORING_OP_SENDMSG_ZC`，zero-copy 的 gather send。

multishot 不靠统一开关，而是**按操作类型分开的 flag**，且位置在 SQE 的 `ioprio` 字段而不是 `flags`：

| 操作 | flag | 启用条件 |
| :-- | :-- | :-- |
| accept | `IORING_ACCEPT_MULTISHOT`（`ioPrio`） | 内核支持 + `io.netty.iouring.acceptMultiShotEnabled`（默认 true） |
| recv | `IORING_RECV_MULTISHOT`（`ioPrio`），另有专门 opcode `IORING_OP_READ_MULTISHOT` | 内核支持 + `io.netty.iouring.recvMultiShotEnabled`（默认 true） |
| poll | multishot poll（`newPollAdd`） | 内核支持 + `io.netty.iouring.pollAddMultishotEnabled` |

一次 multishot 提交会持续产出 CQE，直到显式取消或内核判定结束。它与 `IORING_CQE_F_MORE` 直接联动：multishot 期间的 CQE 都带这个标志，最后一条不带——handler 的 slow path「未置位才 release 槽位」就是为这个语义写的，上层 `AbstractIoUringChannel` 则据此判断是否需要 rearm，否则会漏数据。

## Choice

| Transport | 平台 | Maven 依赖 | 运行时门槛 | 4.2 构造 |
| :-- | :-- | :-- | :-- | :-- |
| NIO | 全平台 | 仅 `netty-transport` | 无 | `new MultiThreadIoEventLoopGroup(NioIoHandler.newFactory())` |
| epoll | Linux | `netty-transport-native-epoll` | JNI 库可用 | `new MultiThreadIoEventLoopGroup(EpollIoHandler.newFactory())` |
| kqueue | macOS / BSD | `netty-transport-native-kqueue` | JNI 库可用 | `new MultiThreadIoEventLoopGroup(KQueueIoHandler.newFactory())` |
| io_uring | Linux | `netty-transport-native-io_uring` | JDK 9+ 且内核 ≥ 5.9 | `new MultiThreadIoEventLoopGroup(IoUringIoHandler.newFactory())` |

原生传输还需要带 classifier 的 JNI 产物（形如 `linux-x86_64` / `osx-aarch_64`），classifier 由 os-maven-plugin 的 `os.detected.classifier` 注入。这也是 `netty-transport-native-epoll` 与 `netty-transport-classes-epoll` 分成两个构件的原因：后者是纯 Java 类，前者只装 JNI 库。

性能与能力取舍：

| 维度 | NIO | epoll | kqueue | io_uring |
| :-- | :-- | :-- | :-- | :-- |
| 系统调用/轮 | 1 次 `select` | 1 次 `epoll_wait` | 1 次 `kevent` | 1 次 `io_uring_enter` 同时完成提交与收割 |
| 就绪获取 | `SelectionKey` 迭代器 | `EpollEventArray`（数组，零迭代） | `KQueueEventArray` | 直接从 CQ ring 取 CQE |
| 批量收发 | 逐个 | `sendmmsg` / `recvmmsg` | 逐个 | multishot recv |
| 零拷贝 | `transferTo` | `sendFile` / `splice` | 无 | zero-copy send / buffer ring / splice |
| 独有 TCP 选项 | 无 | `TCP_CORK`、`TCP_NOTSENT_LOWAT`、`SO_BUSY_POLL`、`TCP_MD5SIG` | 无 | 同 epoll 体系 |
| 门槛 | 零依赖 | JNI + glibc | JNI | JNI + JDK 9+ + 内核 5.9+ |

结论：跨平台与 musl 发行版只能 NIO；Linux 上追求功能与吞吐选 epoll（成熟、能力最全）；内核足够新、能接受更高运维门槛再上 io_uring；macOS/BSD 只有 kqueue。

## Links

- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [EventLoop 与线程模型](/docs/CS/Framework/Netty/EventLoop.md)
- [Channel](/docs/CS/Framework/Netty/Channel.md)
- [TCP Fast Open](/docs/CS/Framework/Netty/TPO.md)
- [Linux IO 多路复用](/docs/CS/OS/Linux/IO/multiplexing.md)
- [Linux TCP 实现](/docs/CS/OS/Linux/net/TCP/TCP.md)

## References

1. [Netty 4.2 Javadoc - IoHandler](https://netty.io/4.2/api/io/netty/channel/IoHandler.html)
2. [Netty 4.2 Javadoc - MultiThreadIoEventLoopGroup](https://netty.io/4.2/api/io/netty/channel/MultiThreadIoEventLoopGroup.html)
3. [Netty native transports (wiki)](https://netty.io/wiki/native-transports.html)
4. [Netty 4.2 Javadoc - IoUringIoHandler](https://netty.io/4.2/api/io/netty/channel/uring/IoUringIoHandler.html)
5. [Netty 4.2.0 release notes](https://netty.io/news/2025/04/03/4-2-0.html)
6. [io_uring 论文](https://kernel.dk/io_uring.pdf)
