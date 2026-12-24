## Introduction

`Channel` 在 Netty 里不是一个"能干活的类"，而是一组句柄的集合：**它本身不做 IO**，用户方法全部转成 pipeline 调用，真正的动作落在内部类 `Unsafe` 上，而 fd 操作再下沉到具体实现（`NioSocketChannel` 包着的那条 `java.nio.channels.SocketChannel`）。

这条分工决定了三件事：

- **线程约束只有一处**：所有真实动作都在该 Channel 的 `eventLoop` 上执行；
- **事件顺序只有一处**：`channelRegistered` / `channelActive` / `channelInactive` / `channelUnregistered` 都由 pipeline 按顺序 fire；
- **状态只有三个布尔**：`isOpen` / `isRegistered` / `isActive`，其余（可写、输入关没关、对端地址）都是派生。

<div style="text-align: center;">

![Channel 的六个把手与三条必经之路](./img/channel-anatomy.svg)

</div>

<p style="text-align: center;">图 1. Channel 的六个把手与三条必经之路：六个句柄都是只读视图，写/读/关三条路径都先经过 pipeline 再落到 unsafe。</p>

阅读路线：先看契约（六个把手、继承树、状态判定），再看 `AbstractChannel` 的模板方法（子类只需实现 `doXxx`），最后看 `Unsafe` 的四个关键动作（register / beginRead / close / deregister）与它们的时序陷阱。配置与 option 放在后面，因为它们只影响"动作怎么做"，不影响"动作从哪来"。

本文口径取自本地 `netty-4.2.22.Final`，不引行号。

## Source Baseline

| 类 | 职责 |
| :--- | :--- |
| `Channel` | 契约：状态查询、地址、pipeline/unsafe/config 访问、全部 outbound 默认方法 |
| `AbstractChannel` | 骨架：id、pipeline、unsafe 的创建与持有；地址缓存；`register`/`bind`/`close`/`deregister` 的通用实现 |
| `AbstractChannel.AbstractUnsafe` | 内部动作的实际实现（outboundBuffer、recvHandle、register0、bind、close、beginRead） |
| `AbstractServerChannel` | 服务端骨架：无 remoteAddress，写/连/断全部抛 `UnsupportedOperationException` |
| `AbstractNioChannel` | NIO 骨架：非阻塞配置、`IoRegistration` 注册、读写事件分派 |
| `AbstractNioByteChannel` / `AbstractNioMessageChannel` | 面向字节（TCP）与面向消息（accept 出来的连接）两种读循环 |
| `DefaultChannelConfig` | 通用配置：autoRead、水位线、分配器、连接超时 |
| `ChannelOption` | 强类型常量 + `validate`，是"配置项"的类型系统 |

4.2 的实现族里有一个必须先记住的结构变化：**NIO Channel 不再长期持有 `SelectionKey`**。注册结果是 `IoRegistration`，读写/连接/接受统一用 `NioIoOps` 位掩码提交；`selectionKey()` 已标记 `@Deprecated`，只剩 `registration().attachment()` 这一个来源（详见 [Transport](/docs/CS/Framework/Netty/Transport.md?id=nio)）。

## Channel Contract

### The Six Handles

| 把手 | 类型 | 语义 | 陷阱 |
| :--- | :--- | :--- | :--- |
| `id()` | `ChannelId` | 全局唯一，兼作 Map key | 跨进程可读（含 machineId/processId/timestamp/sequence/random） |
| `eventLoop()` | `EventLoop` | 注册后才有值 | 未注册时调用抛 `IllegalStateException("channel not registered to an event loop")` |
| `config()` | `ChannelConfig` | 参数与水位线 | 由具体实现给，`NioSocketChannelConfig` 才有 `TCP_NODELAY` |
| `pipeline()` | `ChannelPipeline` | 事件唯一出口 | 任何 handler 变更都要走它 |
| `unsafe()` | `Unsafe` | 真实动作 | 只给内部组件用，业务代码不该碰 |
| `metadata()` | `ChannelMetadata` | 能力位 | `hasDisconnect` 决定能不能 `disconnect()` 后再 `connect()` |

`attrs` 严格说不算第七个把手：`AbstractChannel` 继承 `DefaultAttributeMap`，`attr(...)` 直接存在 Channel 上。这是唯一"用户可以随便写"的存储位。

### Hierarchy

```
Channel                       ← 契约
├── AbstractChannel           ← 骨架 + AbstractUnsafe
│   ├── AbstractServerChannel            ← server 侧：无 remoteAddress
│   │   └── AbstractNioMessageChannel     ← 读循环按"条"计数（accept）
│   │       └── NioServerSocketChannel
│   └── AbstractNioChannel                ← NIO 侧：IoRegistration + readOps
│       ├── AbstractNioMessageChannel      ← accept / 数据报的按条读
│       │   ├── NioDatagramChannel
│       │   └── NioServerSocketChannel
│       └── AbstractNioByteChannel          ← 字节流读循环
│           └── NioSocketChannel
└── (epoll / kqueue / io_uring 各自的同构实现)
```

两个分叉点要记住：

- **Byte vs Message**：`AbstractNioByteChannel` 一次读一块内存（`doReadBytes`），`AbstractNioMessageChannel` 一次读一条消息（`doReadMessages` 往 `List` 里塞对象）。TCP 是前者，accept 与 UDP 是后者。
- **Server vs 普通**：`AbstractServerChannel` 只覆写了 `newUnsafe()` 与若干"不允许"的方法；`remoteAddress()` 恒为 `null`，`doDisconnect()` / `doWrite()` / `filterOutboundMessage()` / `connect()` 全部抛 `UnsupportedOperationException`。

> [!WARNING]
>
> `io.netty.channel.socket.oio` 整个包（`OioServerSocketChannel` / `OioSocketChannel` / `OioDatagramChannel`）自 4.1 起已整体 `@Deprecated`，官方建议改用 NIO / epoll / kqueue。4.2 中 `NioEventLoopGroup` / `EpollEventLoopGroup` / `KQueueEventLoopGroup` 也已 `@Deprecated`，见 [EventLoop](/docs/CS/Framework/Netty/EventLoop.md) 与 [Transport](/docs/CS/Framework/Netty/Transport.md)。

### Metadata and Identity

```java
    public ChannelMetadata(boolean hasDisconnect) {
        this(hasDisconnect, 16);
    }
```

两个参数：`hasDisconnect` 与 `defaultMaxMessagesPerRead`（默认 16）。前者决定 `disconnect()` 是否可用（UDP 需要，TCP 不需要），后者被 `DefaultChannelConfig` 拿去初始化 `RecvByteBufAllocator` 的 `maxMessagesPerRead`。

单参构造 `ChannelMetadata(false)` 在 `FailedChannel` 与 `AbstractServerChannel` 里都用到——它们的共同点是"不是可断开的连接"。

`ChannelId` 的默认实现 `DefaultChannelId` 由五段拼成：`MACHINE_ID` + 4 字节 `PROCESS_ID` + 8 字节 `TIMESTAMP` + 4 字节 `SEQUENCE` + 4 字节随机。`toString()` 直接返回压缩后的短串（`asShortText()`），所以日志里出现的是 `0x...` 这种短码，而不是一长串十六进制。

### Address and State

`localAddress()` / `remoteAddress()` 都**懒加载并缓存**：

```java
    @Override
    public SocketAddress localAddress() {
        SocketAddress localAddress = this.localAddress;
        if (localAddress == null) {
            try {
                this.localAddress = localAddress = unsafe().localAddress();
            } catch (Error e) {
                throw e;
            } catch (Throwable t) {
                // Sometimes fails on a closed socket in Windows.
                return null;
            }
        }
        return localAddress;
    }
```

这段代码解释了一个常见现象：**Windows 上对一个已关闭的 socket 调 `localAddress()` 会返回 `null` 而不是抛异常**，源码注释就写着 `Sometimes fails on a closed socket in Windows`。排障时看到 `L:null`，先怀疑"这条连接已经关了"，而不是怀疑地址没绑上。

三个状态布尔的定义分散在各实现里，这是最容易记错的地方：

| 状态 | 通用判定 | 服务端实现 | 客户端实现 |
| :--- | :--- | :--- | :--- |
| `isOpen()` | `closeFuture` 未完成 | 同左 | 同左 |
| `isRegistered()` | `registered` 字段 | 同左 | 同左 |
| `isActive()` | 由子类决定 | `isOpen() && javaChannel().socket().isBound()` | `javaChannel().isOpen() && javaChannel().isConnected()` |

`NioServerSocketChannel.isActive()` 的注释写得很明确：`ServerSocketChannel.isBound()` 在通道关闭后仍可能返回 `true`，所以必须与 `isOpen()` 相与。客户端同理：只看 `isConnected()` 会在半关状态下误判。

`toString()` 的格式值得记：

```
[id: 0x3f2a1c8b, L:/127.0.0.1:8080 - R:/127.0.0.1:52341]
```

中间那个符号是有含义的：`-` 表示 `isActive()`，`!` 表示未激活。日志里扫一眼分隔符就能判断连接死活，比去查 `isActive()` 快。`strVal` 与 `strValActive` 做了缓存，只有 active 状态变化时才重算。

### Identity

`equals` 是引用相等，`hashCode` 取 `id.hashCode()`，`compareTo` 按 `id` 排序：

```java
    @Override
    public final int hashCode() {
        return id.hashCode();
    }

    /**
     * Returns {@code true} if and only if the specified object is identical
     * with this channel (i.e: {@code this == o}).
     */
    @Override
    public final boolean equals(Object o) {
        return this == o;
    }

    @Override
    public final int compareTo(Channel o) {
        if (this == o) {
            return 0;
        }

        return id().compareTo(o.id());
    }
```

所以 `Channel` 可以安全地当 `Map` key、放进 `TreeSet` 做稳定排序，而不需要重写 `equals`。反过来说：两个 `Channel` 即使 `toString()` 看起来一模一样（同一对地址），也一定是不同对象。

## AbstractChannel

### Construction

```java
    protected AbstractChannel(Channel parent) {
        this.parent = parent;
        id = newId();
        unsafe = newUnsafe();
        pipeline = newChannelPipeline();
    }
```

构造只做三件事：给 id、建 unsafe、建 pipeline。`config()` 故意不在这里建——它是抽象方法，由具体实现提供（`NioSocketChannel` 返回 `NioSocketChannelConfig`）。这个顺序很关键：`unsafe` 在构造期就要 `new`，因为 `AbstractUnsafe` 构造里会 `new ChannelOutboundBuffer(this)`，而 outboundBuffer 需要 Channel 引用；pipeline 依赖 unsafe 的地方则延后到第一次写。

`parent` 是"谁创建了我"：accepted 出来的 `NioSocketChannel` 的 parent 是服务端 Channel；客户端连出去的 Channel parent 为 `null`。这也是除 `ChannelPipeline` 之外唯一能从子通道反查服务端的口子。

### Template Methods

`AbstractChannel` 把所有差异收敛成一组 `doXxx`：

| 抽象/钩子 | 谁实现 | 语义 |
| :--- | :--- | :--- |
| `newUnsafe()` | 每个具体实现 | 返回该实现自己的 `AbstractUnsafe` 子类 |
| `newChannelPipeline()` | 默认 `DefaultChannelPipeline` | 想换 pipeline 实现时覆写 |
| `newId()` | 默认 `DefaultChannelId` | 想换 id 生成策略时覆写 |
| `isCompatible(EventLoop)` | NIO：`loop instanceof IoEventLoop && group.isCompatible(AbstractNioUnsafe.class)` | 阻止把 NIO Channel 注册到不兼容的 loop |
| `localAddress0()` / `remoteAddress0()` | 具体实现 | 真正读 fd 的地址 |
| `doRegister()` / `doDeregister()` | 具体实现 | 与 selector / registration 打交道 |
| `doBind` / `doDisconnect` / `doClose` | 具体实现 | 三个终态动作 |
| `doBeginRead` | 具体实现 | 登记"我要读" |
| `doWrite` | 具体实现 | 真正写 fd |
| `doShutdownOutput` | 具体实现 | 半关（`shutdownOutput`） |
| `filterOutboundMessage` | 具体实现 | 写之前转换消息类型（如 `ByteBuf` 转 `ByteBuffer`） |

4.2 在 `doRegister` 上开了一个新口子：老的 `doRegister()` 变成 `@Deprecated` 的默认空实现，新代码应覆写 `doRegister(ChannelPromise)`：

```java
    protected void doRegister(ChannelPromise promise) {
        try {
            doRegister();
        } catch (Throwable cause) {
            promise.setFailure(cause);
            return;
        }
        promise.setSuccess();
    }
```

意义是**注册可以异步**：NIO 的实现就覆写了它，把"向 `IoEventLoop` 注册 `IoHandle`"变成一个带监听的异步动作，注册结果（`IoRegistration`）在监听器里才赋值。老的同步版本仍然兼容——只要覆写 `doRegister()`，默认实现会替你把 promise 收尾。

## Unsafe

### Why Unsafe

`Unsafe` 是"内部 API"的显式边界，接口上就写明这些方法只应由 Netty 内部调用。它存在的两个理由：

1. **线程约束**：所有方法内部都以 `assertEventLoop()` 开头，语义是"必须在该 Channel 的 eventLoop 上执行"；
2. **绕过 pipeline**：`closeForcibly()`、`doRegister()` 这类动作在 pipeline 还没装配好时就要能跑。

关于第一条有个反直觉的事实：`assertEventLoop()` 就是一行 Java `assert`——

```java
        private void assertEventLoop() {
            assert !registered || eventLoop.inEventLoop();
        }
```

**JVM 默认不启用 assert**（要 `-ea`）。也就是说生产环境里这道"线程门"并不真的拦截，它只是开发期断言。真正的线程安全靠两件事保证：pipeline 在跨线程调用时会自动把回调投递到 eventLoop；以及 `DefaultPromise.sync()` 在 loop 内会直接抛 `BlockingOperationException`（`checkDeadLock()`）。把"有 assert 所以安全"当结论，是排查并发怪异现象时最常见的误判。

<div style="text-align: center;">

![Channel 与 Unsafe 之间的线程门](./img/channel-unsafe.svg)

</div>

<p style="text-align: center;">图 2. 用户 API 与 Unsafe 之间的线程门：用户方法只是转发并可能投递，真正动 fd 的动作全部落在 unsafe 里。</p>

### register

注册是全篇最值得逐行看的方法。入口先做三项检查，然后把动作投递：

```java
        public final void register(EventLoop eventLoop, final ChannelPromise promise) {
            ObjectUtil.checkNotNull(eventLoop, "eventLoop");
            if (isRegistered()) {
                promise.setFailure(new IllegalStateException("registered to an event loop already"));
                return;
            }
            if (!isCompatible(eventLoop)) {
                promise.setFailure(
                        new IllegalStateException("incompatible event loop type: " + eventLoop.getClass().getName()));
                return;
            }

            AbstractChannel.this.eventLoop = eventLoop;

            // Clear any cached executors from prior event loop registrations.
            AbstractChannelHandlerContext context = pipeline.tail;
            do {
                context.contextExecutor = null;
                context = context.prev;
            } while (context != null);

            if (eventLoop.inEventLoop()) {
                register0(promise);
            } else {
                try {
                    eventLoop.execute(new Runnable() {
                        @Override
                        public void run() {
                            register0(promise);
                        }
                    });
                } catch (Throwable t) {
                    logger.warn(
                            "Force-closing a channel whose registration task was not accepted by an event loop: {}",
                            AbstractChannel.this, t);
                    closeForcibly();
                    closeFuture.setClosed();
                    safeSetFailure(promise, t);
                }
            }
        }
```

四个细节：

- **重复注册直接失败**：`"registered to an event loop already"`，不是静默忽略；
- **loop 类型不兼容也失败**：`isCompatible` 拦住"把 NIO Channel 丢进 epoll 的 loop"；
- **清空 pipeline 上缓存的 executor**：每个 `AbstractChannelHandlerContext` 都缓存了 `contextExecutor`，换 loop 后必须全部失效，否则事件会投到旧线程；
- **投递被拒绝就强制关闭**：loop 已 shutdown 时 `execute` 抛异常，不能留一个"活着但永远收不到事件"的 Channel，所以 `closeForcibly()` + `closeFuture.setClosed()` + promise 失败。

真正的工作在 `register0` 的监听器里，**顺序是这段代码的灵魂**：

```java
            registerPromise.addListener(future -> {
                if (future.isSuccess()) {
                    neverRegistered = false;
                    registered = true;

                    // Ensure we call handlerAdded(...) before we actually notify the promise. This is needed as the
                    // user may already fire events through the pipeline in the ChannelFutureListener.
                    pipeline.invokeHandlerAddedIfNeeded();

                    safeSetSuccess(promise);
                    pipeline.fireChannelRegistered();
                    // Only fire a channelActive if the channel has never been registered. This prevents firing
                    // multiple channel actives if the channel is deregistered and re-registered.
                    if (isActive()) {
                        if (firstRegistration) {
                            pipeline.fireChannelActive();
                        } else if (config().isAutoRead()) {
                            // This channel was registered before and autoRead() is set. This means we need to
                            // begin read again so that we process inbound data.
                            //
                            // See https://github.com/netty/netty/issues/4805
                            beginRead();
                        }
                    }
```

三句注释各对应一个坑：

1. **`invokeHandlerAddedIfNeeded()` 必须在 `safeSetSuccess` 之前**。否则用户在 `register` 返回的 future 监听器里就 `write` 了，而 handler 的 `handlerAdded` 还没跑——Bootstrap 页里那个 `ChannelInitializer` 正是在 `handlerAdded` 里装配 pipeline 的。
2. **`channelActive` 只在首次注册时 fire**。同一 Channel 被 deregister 再 register 到新 loop 时不能重复触发 active，否则状态机会乱。
3. **重注册后如果 autoRead 为真，要主动 `beginRead()`**（issue 4805）。因为这次不 fire active 了，没有别人替你重新登记读事件。

### beginRead

`beginRead` 只做一件事——把"我要读"落实到兴趣集，但失败处理很讲究：

```java
        public final void beginRead() {
            assertEventLoop();

            try {
                doBeginRead();
            } catch (final Exception e) {
                invokeLater(new Runnable() {
                    @Override
                    public void run() {
                        pipeline.fireExceptionCaught(e);
                    }
                });
                close(voidPromise());
            }
        }
```

`doBeginRead` 抛异常时先把异常**投递**成 pipeline 事件（而不是当场 fire），再关闭通道。当场 fire 会让异常回调嵌套在出站调用的栈里，容易触发重入。

NIO 侧的 `doBeginRead` 在 4.2 里换了个形态：

```java
    protected void doBeginRead() throws Exception {
        // Channel.read() or ChannelHandlerContext.read() was called
        IoRegistration registration = this.registration;
        if (registration == null || !registration.isValid()) {
            return;
        }

        readPending = true;

        addAndSubmit(readOps);
    }
```

`readOps` 在构造时固定：`NioSocketChannel` 用 `NioIoOps.READ`，`NioServerSocketChannel` 用 `NioIoOps.ACCEPT`，`NioDatagramChannel` 用 `READ`。`addAndSubmit` 会先读当前兴趣集，只有真的没登记过才提交新掩码（避免每次 `read()` 都触发一次兴趣集变更）。

**`autoRead=false` 的真相**藏在这里：读循环的尾部条件是 `!readPending && !config.isAutoRead()` 才 `removeReadOp()`。也就是说——不是"设了 autoRead=false 就不再读"，而是"读完这一轮、且没人再 `read()`，才把 READ 摘掉"。手工流的正确写法是：先 `config().setAutoRead(false)`，处理完一批之后在 `channelRead` 尾部显式调 `ctx.read()` 再要下一批。不显式 `read()`，读事件就停在这里——这正是背压的抓手（细节见 [ChannelHandler](/docs/CS/Framework/Netty/ChannelHandler.md?id=traffic)）。

### close

`close` 的关键是**幂等**与**顺序**。入口很薄：

```java
        public void close(final ChannelPromise promise) {
            assertEventLoop();

            ClosedChannelException closedChannelException =
                    StacklessClosedChannelException.newInstance(AbstractChannel.class, "close(ChannelPromise)");
            close(promise, closedChannelException, closedChannelException);
        }
```

注意 `StacklessClosedChannelException`：这是为了不让每个正常关闭都生成一份栈（关闭是高频操作，栈没有诊断价值）。异常只用来填 promise 的失败原因。

真正的关闭逻辑分四步：置 `closeInitiated`、摘掉 `outboundBuffer`（之后所有 write 直接失败）、`doClose0`、失败排队消息并 fire 事件：

```java
        private void doClose0(ChannelPromise promise) {
            try {
                doClose();
                closeFuture.setClosed();
                safeSetSuccess(promise);
            } catch (Throwable t) {
                closeFuture.setClosed();
                safeSetFailure(promise, t);
            }
        }
```

三个顺序约束：

- **`outboundBuffer = null` 在 `doClose` 之前**。这样关闭过程中新的 write 会立刻失败（fail-fast），而不是排进一个已经没人消费的队列；
- **`closeFuture.setClosed()` 早于 `fireChannelInactive`**。所以 `closeFuture` 的监听器看到的是"已关闭"，而 `channelInactive` 的处理还在后面；
- **`inFlush0` 为真时要延后 fire**。正在 flush 的栈里直接 fire `channelInactive`，会让同一个 handler 的两个回调嵌套执行。

`closeForcibly()` 是另一条路：只调 `doClose()`，不置状态、不 fire 事件、不碰 outboundBuffer。它只该出现在"Channel 还没注册、pipeline 不可用"的场合（`initAndRegister` 失败、注册被拒）。

### deregister

`deregister` 看起来简单，实际上被刻意做成了**异步 + 延后**：

```java
        private void deregister(final ChannelPromise promise, final boolean fireChannelInactive) {
            if (!promise.setUncancellable()) {
                return;
            }

            if (!registered) {
                safeSetSuccess(promise);
                return;
            }

            // As a user may call deregister() from within any method while doing processing in the ChannelPipeline,
            // we need to ensure we do the actual deregister operation later. This is needed as for example,
            // we may be in the ByteToMessageDecoder.callDecode(...) method and so still try to do processing in
            // the old EventLoop while the user already registered the Channel to a new EventLoop. Without delay,
            // the deregister operation this could lead to have a handler invoked by different EventLoop and so
            // threads.
            //
            // See:
            // https://github.com/netty/netty/issues/4435
            invokeLater(new Runnable() {
                @Override
                public void run() {
                    try {
                        doDeregister();
                    } catch (Throwable t) {
                        logger.warn("Unexpected exception occurred while deregistering a channel.", t);
                    } finally {
                        if (fireChannelInactive) {
```

注释里的场景很具体：你在 `ByteToMessageDecoder.callDecode` 里把 Channel 重注册到另一个 loop，如果 deregister 当场执行，剩下的解码回调就会在新线程上跑，同一个 handler 被两个线程同时进入。延后到当前任务结束后执行，才能保证"这一轮 pipeline 事件自始至终在同一个线程"。

`finally` 块里做三件事：按需 `fireChannelInactive`、`registered = false`、`fireChannelUnregistered()`，最后才 `safeSetSuccess(promise)`。

`invokeLater` 本身也值得看一眼，它是"出站动作要触发入站事件"的统一投递器：

```java
        private void invokeLater(Runnable task) {
            try {
                // This method is used by outbound operation implementations to trigger an inbound event later.
                // They do not trigger an inbound event immediately because an outbound operation might have been
                // triggered by another inbound event handler method.  If fired immediately, the call stack
                // will look like this for example:
                //
                //   handlerA.inboundBufferUpdated() - (1) an inbound handler method closes a connection.
                //   -> handlerA.ctx.close()
                //      -> channel.unsafe.close()
                //         -> handlerA.channelInactive() - (2) another inbound handler method called while in (1) yet
                //
                // which means the execution of two inbound handler methods of the same handler overlap undesirably.
                eventLoop().execute(task);
            } catch (RejectedExecutionException e) {
                logger.warn("Can't invoke task later as EventLoop rejected it", e);
            }
        }
```

注释里的调用栈就是"为什么不能当场 fire"的标准答案：出站调用（`close`）可能是在某个入站回调里发起的，当场 fire `channelInactive` 会造成同一 handler 的两个入站方法嵌套重入。

### write and flush

写路径不在本页展开（分组、水位、引用计数在 [ByteBuf](/docs/CS/Framework/Netty/ByteBuf.md?id=outbound-buffer)），但有两个入口事实必须记住：

- `unsafe.write(msg, promise)`：先 `filterOutboundMessage(msg)`（子类在这里做类型转换，如 `ByteBuf → ByteBuffer`），再按 `MessageSizeEstimator` 估大小，最后 `outboundBuffer.addMessage(...)`；
- `unsafe.flush()`：`flush0()` 里循环 `doWrite(outboundBuffer)`，直到写完或本次 write 配额用尽。NIO 实现在 `flush0` 前先判断 `isFlushPending()`，避免重复提交 WRITE 兴趣集。

通道已关时 `outboundBuffer == null`，`write` 会立刻 `release` 消息并让 promise 失败——这是"关闭后还能不能 write"的标准答案：能调，但一定失败，且消息会被释放，不会泄漏。

## Lifecycle

把状态与事件放在一条时间线上，四个事件、五个状态：

<div style="text-align: center;">

![Channel 的生命周期](./img/channel-lifecycle.svg)

</div>

<p style="text-align: center;">图 3. 一条 TCP 连接的生命周期：状态迁移与事件 fire 是同一条时间线的两面，channelInactive 一定早于 channelUnregistered。</p>

一个容易被忽略的细节：**`channelActive` 的触发时机可能比你想象的晚**。服务端 `bind` 成功后，`AbstractUnsafe.bind` 是用 `invokeLater(fireChannelActive)` 投递的（见 [Bootstrap](/docs/CS/Framework/Netty/Bootstrap.md?id=server-side-bind)），所以 `bind` 的 promise 成功回调可能先于 `channelActive` 到达 handler。写测试时别假设"promise 成功 ⇒ 已经 active"。

## ChannelConfig

### Defaults

`DefaultChannelConfig` 的字段只有五个，但每一个都跟线上行为直接相关：

| 字段 | 默认 | 语义 |
| :--- | :--- | :--- |
| `autoRead` | `1`（int，0/1 表示） | 读事件是否自动续订 |
| `autoClose` | `true` | 读到 EOF 是否自动关闭 |
| `writeBufferWaterMark` | `WriteBufferWaterMark.DEFAULT` | 高低水位 |
| `pinEventExecutor` | `true` | 同组内是否固定 EventExecutor（`SINGLE_EVENTEXECUTOR_PER_GROUP`） |
| `channel` | 构造传入 | 反向引用 |

构造时还会 `setRecvByteBufAllocator(allocator, channel.metadata())`，用 metadata 的 `defaultMaxMessagesPerRead` 去初始化接收缓冲区分配器。

### setOption

`setOption` 是"一条 if-else 链"，不认识就返回 `false`：

```java
    public <T> boolean setOption(ChannelOption<T> option, T value) {
        validate(option, value);

        if (option == CONNECT_TIMEOUT_MILLIS) {
            setConnectTimeoutMillis((Integer) value);
        } else if (option == MAX_MESSAGES_PER_READ) {
            setMaxMessagesPerRead((Integer) value);
        } else if (option == WRITE_SPIN_COUNT) {
```

三个行为要点：

- **先 `validate(option, value)`**：它调 `option.validate(value)`，值为 null 或类型不符直接抛异常。所以"设错类型"是异常，"设了不认识的项"是返回 false——两者不是一回事；
- **`DefaultChannelConfig` 只认自己这一层**：`SO_KEEPALIVE`、`TCP_NODELAY` 这些由 `NioSocketChannelConfig` 覆写 `setOption` 后再处理，基类链上看不到；
- **返回 false 表示"我不认识"**：Bootstrap 的 `setChannelOption` 就是靠这个返回值决定要不要 warn（见 [Bootstrap](/docs/CS/Framework/Netty/Bootstrap.md?id=options-and-attributes)）。

### autoRead

`setAutoRead` 只有六行，但有两个副作用必须知道：

```java
    public ChannelConfig setAutoRead(boolean autoRead) {
        boolean oldAutoRead = AUTOREAD_UPDATER.getAndSet(this, autoRead ? 1 : 0) == 1;
        if (autoRead && !oldAutoRead) {
            channel.read();
        } else if (!autoRead && oldAutoRead) {
            autoReadCleared();
        }
        return this;
    }
```

- 从 `false` 变 `true` 会立刻 `channel.read()`——这就是"恢复读取"的唯一入口，不需要你再手动 `read()`；
- 从 `true` 变 `false` 只是调 `autoReadCleared()`（基类是空实现，子类可覆写），**不会**立刻摘掉 READ 兴趣集；摘除发生在读循环尾部那个 `!readPending && !autoRead` 判断里。所以设完 `autoRead=false` 后可能还会收到一批数据，这是设计如此，不是 bug。

`autoRead` 用 int 而不是 boolean，是为了配合 `AtomicIntegerFieldUpdater` 做无锁更新——`volatile boolean` 没有对应的 updater。

### Writability

可写性是**从 outboundBuffer 派生**的，不在 config 里：

```java
    default boolean isWritable() {
        ChannelOutboundBuffer buf = unsafe().outboundBuffer();
        return buf != null && buf.isWritable();
    }

    /**
     * Get how many bytes can be written until {@link #isWritable()} returns {@code false}.
     * This quantity will always be non-negative. If {@link #isWritable()} is {@code false} then 0.
     *
     * {@link WriteBufferWaterMark} can be used to define writability settings.
     */
    default long bytesBeforeUnwritable() {
        ChannelOutboundBuffer buf = unsafe().outboundBuffer();
        // isWritable() is currently assuming if there is no outboundBuffer then the channel is not writable.
        // We should be consistent with that here.
        return buf != null ? buf.bytesBeforeUnwritable() : 0;
    }
```

注意 `buf != null` 这个判断：**通道关闭后 `outboundBuffer` 被置空，此时 `isWritable()` 返回 false**。有些代码用 `isWritable()` 当"连接还活着吗"的判据，会因此把"已关闭"误判成"只是背压"，进而永远等不到可写。

`bytesBeforeWritable()` 是对称的另一个数字：还需要排空多少字节才能重新变可写。做自适应限流时，`isWritable()` + `bytesBeforeWritable()` 比单看 `isWritable()` 更有信息量。

### WriteBufferWaterMark

`WriteBufferWaterMark` 就两个数：`low` 与 `high`，约束是 `low >= 0` 且 `high >= low`，`DEFAULT` 为 32 KiB / 64 KiB。

水位线只影响 `isWritable()` 的翻转，不影响"能不能写"：

- 积压超过 `high` → `isWritable()` 变 `false`，并 fire `channelWritabilityChanged`；
- 排空到低于 `low` → 变回 `true`，再 fire 一次。

中间的滞回区间是**故意的**：若只用单阈值，积压量在阈值附近抖动会导致 `channelWritabilityChanged` 疯狂触发，业务侧每次都要做全量决策。两个阈值把抖动吸收掉。

## ChannelOption

`ChannelOption<T>` 继承 `AbstractConstant`，本质是"带名字的强类型常量"：

| API | 用途 |
| :--- | :--- |
| `valueOf(String)` | 按名字取常量，已存在则复用同一实例 |
| `valueOf(Class, String)` | 带命名空间，防止跨组件重名污染 |
| `exists(String)` | 判断是否已定义 |
| `newInstance(String)` | 新建私有常量（不进全局池） |
| `validate(T)` | 赋值前校验，默认只查 null |

按来源分三层，排查"设了没生效"时按这三层找：

| 层 | 典型项 | 在哪处理 |
| :--- | :--- | :--- |
| 通用 Config | `AUTO_READ`、`AUTO_CLOSE`、`ALLOCATOR`、`RCVBUF_ALLOCATOR`、`CONNECT_TIMEOUT_MILLIS`、`WRITE_BUFFER_WATER_MARK`、`MAX_MESSAGES_PER_READ/WRITE`、`WRITE_SPIN_COUNT`、`MESSAGE_SIZE_ESTIMATOR`、`SINGLE_EVENTEXECUTOR_PER_GROUP` | `DefaultChannelConfig.setOption` 的 if-else 链 |
| Socket Config | `TCP_NODELAY`、`TCP_FASTOPEN`、`TCP_FASTOPEN_CONNECT`、`SO_KEEPALIVE`、`SO_REUSEADDR`、`SO_LINGER`、`SO_TIMEOUT`、`ALLOW_HALF_CLOSURE` | `NioSocketChannelConfig` 覆写 `setOption` |
| 其他 transport | `SO_BACKLOG`（服务端）、`SO_BROADCAST` / `IP_MULTICAST_*` / `DATAGRAM_CHANNEL_ACTIVE_ON_REGISTRATION`（数据报） | 各自的 Config |

两个坑：

- `RCVBUF_ALLOCATOR` 是 `RECVBUF_ALLOCATOR` 的**别名**（同一个对象），不是两个配置项——按名字查常量时别以为是拼错；
- `valueOf(String)` 在已有常量名但类型不匹配时会抛异常，所以自定义 option 名字最好加前缀，别跟 `SO_*` / `TCP_*` 抢名字。

## Threading Rules

把散在各处的约束收成四条：

1. **一切 unsafe 动作都在该 Channel 的 eventLoop 上**。`register` / `bind` / `connect` / `write` / `close` 的用户入口是线程安全的，但它们只是"转发 + 可能投递"，执行点永远在 loop 内。
2. **handler 回调永远在 eventLoop 上**。pipeline 在跨线程调用时会 `executor.execute(...)` 投递，所以 `channelRead` 里不需要再同步，也不该在里面做阻塞操作。
3. **`sync()` / `await()` 不能在 loop 内调**。`DefaultPromise.checkDeadLock()` 在 `executor().inEventLoop()` 为真时直接抛 `BlockingOperationException`——这是防死锁，不是 bug。
4. **`attr()` 是唯一无锁的用户存储位**。`DefaultAttributeMap` 用数组 + CAS，任意线程写都安全；但别把可变大对象塞进去当缓存，它没有淘汰机制。

跨越线程的三条正路：`channel.eventLoop().execute(task)`、`channel.writeAndFlush(msg)`（自带投递）、`promise.addListener(...)`（在完成线程上回调）。除此之外"自己开线程直接调 unsafe"都是错的。

## Common Pitfalls

1. **把 `Channel` 当 IO 对象**，直接 `channel.unsafe().write(...)` 绕过 pipeline。绕过后 handler 链、编码器、`filterOutboundMessage` 全部失效。
2. **未注册就调 `eventLoop()`**。抛 `IllegalStateException("channel not registered to an event loop")`，在 `ChannelInitializer.initChannel` 之前尤其容易踩。
3. **把 `assertEventLoop()` 当保护**。它是 JVM assert，默认关闭；线程违规在现场表现为"偶发的事件顺序错乱"，不是异常。
4. **`autoRead=false` 之后不再 `read()`**。数据会停在 socket 缓冲区，表现为"对端说发了、这边没收到"；而设完之后还收到一批是正常现象。
5. **用 `isWritable()` 判断连接存活**。关闭后 `outboundBuffer` 为 `null`，`isWritable()` 也是 `false`，与背压不可区分。
6. **在 handler 里调 `closeFuture().sync()`**。loop 内同步等待自己 → `BlockingOperationException`；要在关闭后做事，用 `closeFuture().addListener(...)`。
7. **`deregister` 后立刻在新 loop 上写**。`deregister` 是延后执行的（issue 4435），此刻 `registered` 还是 true，写到旧 loop 上会被拒或乱序。正确做法是等 `deregister` 的 promise 完成。
8. **`channelActive` 与 `bind` 的 promise 顺序**。`fireChannelActive` 是 `invokeLater` 投递的，promise 成功可能更早。断言"promise 成功即 active"会偶发失败。

## Version Changes

| 4.1 的形态 | 4.2.22 实际 |
| :--- | :--- |
| Channel 持有 `SelectionKey`，`selectionKey()` 是主路径 | 持 `IoRegistration`，`selectionKey()` 已 `@Deprecated`，只剩 `registration().attachment()` |
| `doRegister()` 同步、无 promise | 新增 `doRegister(ChannelPromise)`；老的 `doRegister()` 退为 `@Deprecated` 默认实现 |
| 兴趣集直接 `interestOps(...)` | `addAndSubmit(NioIoOps)` / `removeAndSubmit(NioIoOps)`，按位掩码提交 |
| 读事件分派写在 `processSelectedKey` | 收敛为 `IoHandle.handle(IoRegistration, IoEvent)` |
| `NioEventLoop` 直连 Selector | `IoEventLoop` + `IoHandler`，`isCompatible` 检查 `IoEventLoop` 与 `AbstractNioUnsafe` |
| `shutdownOutput` 无专门事件 | fire `ChannelOutputShutdownEvent`（半关语义） |

> [!NOTE]
>
> 上表左列是"常见旧写法/旧认知"，本机只有 4.2.22 源码，左列无法逐字复核；右列每一行都能在 4.2.22 源码里找到对应实现或 `@Deprecated` 注解。

## Links

- [Netty 总纲](/docs/CS/Framework/Netty/Netty.md)
- [Bootstrap 与装配](/docs/CS/Framework/Netty/Bootstrap.md?id=server-side-bind)
- [ChannelHandler 与 Pipeline](/docs/CS/Framework/Netty/ChannelHandler.md?id=channelpipeline)
- [Transport 与 NIO 实现](/docs/CS/Framework/Netty/Transport.md?id=nio)
- [EventLoop 与线程模型](/docs/CS/Framework/Netty/EventLoop.md?id=the-run-loop)
- [ByteBuf 与出站缓冲](/docs/CS/Framework/Netty/ByteBuf.md?id=outbound-buffer)
- [ChannelConfig 与 ChannelOption](/docs/CS/Framework/Netty/Channel.md?id=channelconfig)

## References

- Netty 4.2.22.Final 源码：`transport/src/main/java/io/netty/channel/{Channel,AbstractChannel,AbstractServerChannel,DefaultChannelConfig,ChannelOption,ChannelMetadata,ChannelConfig}.java`
- Netty 4.2.22.Final 源码：`transport/src/main/java/io/netty/channel/nio/{AbstractNioChannel,AbstractNioByteChannel,AbstractNioMessageChannel}.java`、`channel/socket/nio/{NioSocketChannel,NioServerSocketChannel}.java`
- Netty issue #4435（deregister 延后）、#4805（重注册后的 beginRead）、#2254（autoRead 摘除读事件）
- Netty 官方文档 *User guide — Channel*、*Channel lifecycle*
