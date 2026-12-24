## Introduction

引导器（Bootstrap）要干的事只有三件，但三件事的边界最容易被混在一起：

1. **装配**——把 group、Channel 实现类、options/attrs、handler 收进一份配置；
2. **注册**——建出 Channel，挑一个 EventLoop 把它挂上去，此刻 pipeline 已经能跑事件；
3. **触发**——服务端 `bind(localPort)` 让内核开始 accept，客户端 `connect(remote)` 让内核发起握手。

Netty 给了两个实现，差别只在第一步怎么装配、第三步触发什么：

| | `Bootstrap` | `ServerBootstrap` |
| :--- | :--- | :--- |
| 目标 Channel | 普通 `Channel`（TCP 客户端、UDP） | `ServerChannel`（监听端口的那条） |
| group 数量 | 1 个 | 2 个（parent + child），也可只设 1 个复用 |
| 终态动作 | `connect(...)` | `bind(...)` |
| 是否有 child 概念 | 无 | `childGroup` / `childHandler` / `childOption` / `childAttr` |

两者都继承 `AbstractBootstrap`，所以 `validate()`、`initAndRegister()`、`doBind0()` 这些骨架代码只有一份。

<div style="text-align: center;">

![Bootstrap 与 ServerBootstrap 的装配主线](./img/bootstrap-init-register.svg)

</div>

<p style="text-align: center;">图 1. 两个启动器的装配主线：第一行是唯一硬差别（一个 group 还是两个），第二行是共用的 initAndRegister 三步，第三行是 init(channel) 内部的分叉。</p>

阅读路线建议按"公共骨架 → 服务端分叉 → 客户端分叉"走：先看 `AbstractBootstrap` 怎么把配置变成一条注册好的 Channel，再看 `ServerBootstrap.init` 为什么要把 child 的装配推迟到 accept 之后，最后看 `Bootstrap` 为什么在连之前还要多一段地址解析。

本文所有代码与默认值取自本地 `netty-4.2.22.Final` 源码树，不引行号。

## Source Baseline

先认人。整条主线上真正干活的类只有这些：

| 类 | 职责 |
| :--- | :--- |
| `AbstractBootstrap` | 装配容器；`initAndRegister` 与 `bind` 骨架 |
| `Bootstrap` | 客户端：`remoteAddress`、`resolver`、`disableResolver`、`connect` |
| `ServerBootstrap` | 服务端：`childGroup`/`childHandler`/`childOption`/`childAttr`；`init` 里挂 `ChannelInitializer` |
| `AbstractBootstrapConfig` | 配置只读视图的基类（`group`/`channelFactory`/`options`/`attrs`/`handler`） |
| `BootstrapConfig` / `ServerBootstrapConfig` | 各自补上 `remoteAddress`/`resolver` 或 `child*` 视图 |
| `ReflectiveChannelFactory` | 按无参构造反射造 Channel |
| `ChannelInitializer` | 一次性的 pipeline 装配器（`@Sharable`） |
| `ServerBootstrapAcceptor` | 只处理 child 的 inbound handler，藏在 `ServerBootstrap.init` 里 |
| `ChannelInitializerExtension` | ServiceLoader 扩展点，默认关闭 |
| `FailedChannel` | "Channel 根本没建出来"时的占位对象 |

引导器本身不定义默认值，默认值都在 ChannelConfig 上。排障时最常撞到的几个：

| 配置项 | 4.2.22 默认值 | 出处 |
| :--- | :--- | :--- |
| `CONNECT_TIMEOUT_MILLIS` | `30000` | `DefaultChannelConfig.DEFAULT_CONNECT_TIMEOUT` |
| `SO_BACKLOG` | `NetUtil.SOMAXCONN` | `DefaultServerSocketChannelConfig` 字段初值，跟着内核 somaxconn 走 |
| `AUTO_READ` | `true` | `DefaultChannelConfig` |
| `WRITE_BUFFER_WATER_MARK` | 32 KiB / 64 KiB | `WriteBufferWaterMark.DEFAULT` |
| `RCVBUF_ALLOCATOR` | `AdaptiveRecvByteBufAllocator(64, 2048, 65536)` | `AdaptiveRecvByteBufAllocator.DEFAULT` |
| `ALLOCATOR` | `ByteBufAllocator.DEFAULT`（4.2 默认 adaptive） | 见 [Allocator](/docs/CS/Framework/Netty/memory.md?id=allocator) |

另有两个系统属性直接改变引导期的失败语义：

| 属性 | 默认 | 作用 |
| :--- | :--- | :--- |
| `io.netty.bootstrap.closeOnSetOptionFailure` | `true` | `setOption` 抛异常时是否连带关闭 Channel |
| `io.netty.bootstrap.extensions` | 空（关闭） | 设为 `serviceload` 启用扩展，设为 `log` 只加载并打日志 |

## The Two Bootstraps

### Assembly Surface

装配 API 全部返回 `this`（`AbstractBootstrap` 内部用 `self()` 做泛型自类型转换），所以能一路链下去。每个方法落到哪个字段、什么时候生效，差别很大：

| 方法 | 落到 | 何时生效 |
| :--- | :--- | :--- |
| `group(EventLoopGroup)` | `group` 字段，**只能设一次** | `initAndRegister` 注册时 |
| `channel(Class)` | 包一层 `ReflectiveChannelFactory` | `newChannel()` 时 |
| `channelFactory(ChannelFactory)` | 自定义工厂 | `newChannel()` 时 |
| `localAddress(...)` | `localAddress` 字段 | `bind()` 时 |
| `option(...)` / `attr(...)` | 服务端/客户端**自身** Channel | `init(channel)` 时 |
| `childOption(...)` / `childAttr(...)` | 存快照给 child 用 | accept 之后 |
| `handler(...)` | 该 Channel 的 pipeline | `init(channel)` 时 |
| `childHandler(...)` | 该 Channel 的 pipeline | accept 之后 |

`ServerBootstrap` 对 `group` 的重载是唯一会把一个参数拆成两个字段的地方：

```java
    @Override
    public ServerBootstrap group(EventLoopGroup group) {
        return group(group, group);
    }

    /**
     * Set the {@link EventLoopGroup} for the parent (acceptor) and the child (client). These
     * {@link EventLoopGroup}'s are used to handle all the events and IO for {@link ServerChannel} and
     * {@link Channel}'s.
     * <p>
     * <strong>Important:</strong> Usually this is only useful for advanced use-cases and usually
     * {@link #group(EventLoopGroup)} is the preferred way to configure the group.
     */
    public ServerBootstrap group(EventLoopGroup parentGroup, EventLoopGroup childGroup) {
        super.group(parentGroup);
        if (this.childGroup != null) {
            throw new IllegalStateException("childGroup set already");
        }
        this.childGroup = ObjectUtil.checkNotNull(childGroup, "childGroup");
        return this;
    }
```

单参调用等价于 `group(group, group)`，父子共用一个池子——这不是"偷懒写法"，在连接数不大时反而更省线程。`childGroup` 不设也能跑，`validate()` 会打一条 warn 然后回落到 parentGroup。

### Validation

校验是逐层加码的：基类只管"有没有 group 和 Channel 实现"，`Bootstrap` 追加 handler，`ServerBootstrap` 追加 childHandler。

```java
    public B validate() {
        if (group == null) {
            throw new IllegalStateException("group not set");
        }
        if (channelFactory == null) {
            throw new IllegalStateException("channel or channelFactory not set");
        }
        return self();
    }
```

```java
    @Override
    public Bootstrap validate() {
        super.validate();
        if (config.handler() == null) {
            throw new IllegalStateException("handler not set");
        }
        return this;
    }
```

```java
    @Override
    public ServerBootstrap validate() {
        super.validate();
        if (childHandler == null) {
            throw new IllegalStateException("childHandler not set");
        }
        if (childGroup == null) {
            logger.warn("childGroup is not set. Using parentGroup instead.");
            childGroup = config.group();
        }
        return this;
    }
```

调用点很关键：`register()`、`bind()`、`connect()` 每个入口的第一句都是 `validate()`。所以配置错误在**建连之前**就暴露，不会留下一条"跑到一半才发现没 handler"的连接。

注意 `childGroup` 与另两个条件的不对称：handler 缺失是硬错误，childGroup 缺失只是 warn 并回填。因为 childGroup 有明确默认值（parentGroup），而 handler 没有。

### Configuration View

`config()` 返回的实例在 Bootstrap 构造时就 new 好了，是 `final` 字段，所以拿到的是**活视图**而非快照：

- `config().options()` / `attrs()` 每次都拷贝一份（`copiedMap`），改副本不影响 bootstrap；
- `toString()` 会把 group、channelFactory、localAddress、options、attrs、handler 全打出来。

线上排查"到底哪个 group 在跑、handler 有没有真挂上"时，`log.info("{}", bootstrap)` 比猜快得多。

## Server Side: bind

`bind()` 的顺序是固定的三拍：`validate()` → `initAndRegister()` → `doBind0()`。中间没有别的分支。

（`bind()` 不只服务端能用：`Bootstrap` 也继承了它，UDP 这类无连接的 transport 就是"建个 `DatagramChannel` 再 bind"，不需要 connect。）

### initAndRegister

这是全篇最核心的一段代码，服务端和客户端共用：

```java
    final ChannelFuture initAndRegister() {
        Channel channel = null;
        try {
            channel = channelFactory.newChannel();
            init(channel);
        } catch (Throwable t) {
            if (channel != null) {
                // channel can be null if newChannel crashed (eg SocketException("too many open files"))
                channel.unsafe().closeForcibly();
                // as the Channel is not registered yet we need to force the usage of the GlobalEventExecutor
                return new DefaultChannelPromise(channel, GlobalEventExecutor.INSTANCE).setFailure(t);
            }
            // as the Channel is not registered yet we need to force the usage of the GlobalEventExecutor
            return new DefaultChannelPromise(new FailedChannel(), GlobalEventExecutor.INSTANCE).setFailure(t);
        }

        final ChannelFuture regFuture = config().group().register(channel);
        if (regFuture.cause() != null) {
            if (channel.isRegistered()) {
                channel.close();
            } else {
                channel.unsafe().closeForcibly();
            }
        }

        // If we are here and the promise is not failed, it's one of the following cases:
        // 1) If we attempted registration from the event loop, the registration has been completed at this point.
        //    i.e. It's safe to attempt bind() or connect() now because the channel has been registered.
        // 2) If we attempted registration from the other thread, the registration request has been successfully
        //    added to the event loop's task queue for later execution.
        //    i.e. It's safe to attempt bind() or connect() now:
        //         because bind() or connect() will be executed *after* the scheduled registration task is executed
        //         because register(), bind(), and connect() are all bound to the same thread.

        return regFuture;
    }
```

注释里藏了三个常被误解的点：

- **Channel 可能压根没建出来**。`newChannel()` 抛异常（最典型是 fd 用尽 `too many open files`）时 `channel` 还是 `null`，只能造一个 `FailedChannel` 占位，promise 挂到 `GlobalEventExecutor` 上——因为此时没有任何 eventLoop 可用，通知只能靠全局执行器。
- **init 失败要就地回滚**。此时 Channel 已存在但没注册，`closeForcibly()` 是唯一安全的选择（正常 close 需要走 pipeline，而 pipeline 可能还没配好）。
- **注册失败要分两种关法**。已注册的走 `close()`，没注册的走 `closeForcibly()`。

还有一条写在注释里的重要前提：`register` 返回后即使 future 未完成，也可以安全地发起 bind/connect。原因是 register、bind、connect 都绑定在同一个 EventLoop 线程上，投递到队列后顺序天然正确——所以后面 `doBind0` / `doConnect` 里都会再 `execute` 一次，只是为了让动作落在注册任务之后。

### Channel Creation

`channel(Class)` 只做一件事：包一个 `ReflectiveChannelFactory`。真正的价值在于"错误提前"：

```java
    public ReflectiveChannelFactory(Class<? extends T> clazz) {
        ObjectUtil.checkNotNull(clazz, "clazz");
        try {
            this.constructor = clazz.getConstructor();
        } catch (NoSuchMethodException e) {
            throw new IllegalArgumentException("Class " + StringUtil.simpleClassName(clazz) +
                    " does not have a public non-arg constructor", e);
        }
    }
```

构造函数在**配置阶段**就被缓存并校验。所以传一个没有 public 无参构造的类，`bootstrap.channel(BadChannel.class)` 这一行就抛 `IllegalArgumentException`，不会等到 bind 才炸。`newChannel()` 里的反射失败则被包成 `ChannelException("Unable to create Channel from class ...")`。

需要给 Channel 传构造参数时改用 `channelFactory(...)`；包内那个旧的 `io.netty.bootstrap.ChannelFactory` 版本在 4.2 已标记 `@Deprecated`，新代码统一走 `io.netty.channel.ChannelFactory`。

### Channel Init

服务端的 `init` 顺序有讲究：**先把 options/attrs 落到服务端 Channel 自己身上，再挂 ChannelInitializer**。

```java
    @Override
    void init(Channel channel) throws Throwable {
        setChannelOptions(channel, newOptionsArray(), logger);
        setAttributes(channel, newAttributesArray());

        ChannelPipeline p = channel.pipeline();

        final EventLoopGroup currentChildGroup = childGroup;
        final ChannelHandler currentChildHandler = childHandler;
        final Entry<ChannelOption<?>, Object>[] currentChildOptions = newOptionsArray(childOptions);
        final Entry<AttributeKey<?>, Object>[] currentChildAttrs = newAttributesArray(childAttrs);
        final Collection<ChannelInitializerExtension> extensions = getInitializerExtensions();

        p.addLast(new ChannelInitializer<Channel>() {
            @Override
            public void initChannel(final Channel ch) {
                final ChannelPipeline pipeline = ch.pipeline();
                ChannelHandler handler = config.handler();
                if (handler != null) {
                    pipeline.addLast(handler);
                }

                ch.eventLoop().execute(new Runnable() {
                    @Override
                    public void run() {
                        pipeline.addLast(new ServerBootstrapAcceptor(
                                ch, currentChildGroup, currentChildHandler, currentChildOptions, currentChildAttrs,
                                extensions));
                    }
                });
            }
        });
        if (!extensions.isEmpty() && channel instanceof ServerChannel) {
            ServerChannel serverChannel = (ServerChannel) channel;
            for (ChannelInitializerExtension extension : extensions) {
                try {
                    extension.postInitializeServerListenerChannel(serverChannel);
                } catch (Exception e) {
                    logger.warn("Exception thrown from postInitializeServerListenerChannel", e);
                }
            }
        }
    }
```

三个细节值得单独说：

1. **child 配置在这里被拍成快照**。`newOptionsArray(childOptions)` 把 `LinkedHashMap` 转成数组，之后 Acceptor 拿的是这份数组。所以 `bind()` 之后再调 `childOption(...)` 对任何连接都不会生效——不是"只对旧连接无效"，而是对新连接也无效。所有 child 配置必须在 bind 之前设完。
2. **匿名 Initializer 只做两件事**：把 `config.handler()`（也就是 `handler()` 设的那个）挂到服务端 pipeline；再把 `ServerBootstrapAcceptor` 的安装**推迟**到 `ch.eventLoop().execute(...)`。
3. **为什么必须推迟**。`initChannel` 是在 register 流程里被 `handlerAdded` 调起的，此时 `channelRegistered` 事件还没 fire。把 Acceptor 的安装排到队尾，用户 handler 才能先收到 `channelRegistered`，随后才开始接新连接——否则"注册回调里改 pipeline"和"Acceptor 已经在接连接"会撞在一起。

### ChannelInitializer

`ChannelInitializer` 是个"一次性 handler"：装配完自己就从 pipeline 消失。它有两个入口，都会走到同一个私有方法：

```java
    @Override
    public void handlerAdded(ChannelHandlerContext ctx) throws Exception {
        if (ctx.channel().isRegistered()) {
            // This should always be true with our current DefaultChannelPipeline implementation.
            // The good thing about calling initChannel(...) in handlerAdded(...) is that there will be no ordering
            // surprises if a ChannelInitializer will add another ChannelInitializer. This is as all handlers
            // will be added in the expected order.
            if (initChannel(ctx)) {

                // We are done with init the Channel, removing the initializer now.
                removeState(ctx);
            }
        }
    }
```

```java
    @SuppressWarnings("unchecked")
    private boolean initChannel(ChannelHandlerContext ctx) throws Exception {
        if (initMap.add(ctx)) { // Guard against re-entrance.
            try {
                initChannel((C) ctx.channel());
            } catch (Throwable cause) {
                // Explicitly route the failure into the pipeline. Re-entrance is guarded by
                // the initMap.add(ctx) check above; the finally block below removes the handler.
                exceptionCaught(ctx, cause);
            } finally {
                if (!ctx.isRemoved()) {
                    ctx.pipeline().remove(this);
                }
            }
            return true;
        }
        return false;
    }
```

要点：

- **两个入口**。`handlerAdded` 是 bootstrap 路径上的实际入口（`addLast` 时 Channel 已注册）；`channelRegistered` 是兜底，防止 `handlerAdded` 时尚未注册而漏掉初始化。兜底分支里如果真由它触发了初始化，还要补一次 `pipeline().fireChannelRegistered()`，避免事件丢失。
- **防重入用 Set 不用 Attribute**。类注释写明：一个 Initializer 通常被所有 Channel 共享，用 `Set<ChannelHandlerContext>` 比给每个 Channel 挂 Attribute 更省内存。
- **异常默认关连接**。`exceptionCaught` 打一条 warn 然后 `ctx.close()`；子类可以覆写这个行为，但绝大多数情况就该关——半装配的 pipeline 跑起来只会产生更难查的问题。
- **必须 `@Sharable`**。同一个实例会被所有 child 共用，所以 `childHandler` 传 `ChannelInitializer` 是标准做法，传一个普通 handler 实例则要求它自己 `@Sharable`。

### ServerBootstrapAcceptor

acceptor 是"child 的入口"，它只做一件半事：装配 child，然后把它丢给 Worker。

```java
        @Override
        @SuppressWarnings("unchecked")
        public void channelRead(ChannelHandlerContext ctx, Object msg) {
            final Channel child = (Channel) msg;

            child.pipeline().addLast(childHandler);

            try {
                setChannelOptions(child, childOptions, logger);
            } catch (Throwable cause) {
                forceClose(child, cause);
                return;
            }
            setAttributes(child, childAttrs);

            if (!extensions.isEmpty()) {
                for (ChannelInitializerExtension extension : extensions) {
                    try {
                        extension.postInitializeServerChildChannel(child);
                    } catch (Exception e) {
                        logger.warn("Exception thrown from postInitializeServerChildChannel", e);
                    }
                }
            }

            try {
                childGroup.register(child).addListener(future -> {
                    if (!future.isSuccess()) {
                        forceClose(child, future.cause());
                    }
                });
            } catch (Throwable t) {
                forceClose(child, t);
            }
        }
```

顺序固定为：`addLast(childHandler)` → `setChannelOptions` → `setAttributes` → 扩展点 → `childGroup.register(child)`。

- **childOption 失败即关闭**。`setChannelOptions` 抛异常时直接 `forceClose` 并 `return`，不会带着半套配置去注册。这个行为受 `io.netty.bootstrap.closeOnSetOptionFailure` 控制，默认 `true`；设成 `false` 就退回"只打日志、继续注册"的宽松模式。
- **注册失败也关闭**。监听器里 `!future.isSuccess()` 时 `forceClose`，日志是 warn 级 "Failed to register an accepted channel"。
- **异常要退避**。`exceptionCaught` 会先把服务端 `autoRead` 关掉，1 秒后再恢复，然后把异常继续往下抛。这是 issue 1328 的补丁：accept 循环遇到 EMFILE 这类错误时如果继续空转，会把 CPU 和日志一起打爆。

<div style="text-align: center;">

![一条接入连接的三段路径](./img/bootstrap-accept-path.svg)

</div>

<p style="text-align: center;">图 2. 一条接入连接的三段：①② 在 Boss 线程，③ 已在 Worker 线程，线程边界正好落在 childGroup.register 这一步。</p>

### doBind0

注册完成后才轮到真正的端口绑定：

```java
    private static void doBind0(
            final ChannelFuture regFuture, final Channel channel,
            final SocketAddress localAddress, final ChannelPromise promise) {

        // This method is invoked before channelRegistered() is triggered.  Give user handlers a chance to set up
        // the pipeline in its channelRegistered() implementation.
        channel.eventLoop().execute(new Runnable() {
            @Override
            public void run() {
                if (regFuture.isSuccess()) {
                    channel.bind(localAddress, promise).addListener(ChannelFutureListener.CLOSE_ON_FAILURE);
                } else {
                    promise.setFailure(regFuture.cause());
                }
            }
        });
    }
```

注释解释了为什么要多这一层 `execute`：这个方法在 `channelRegistered()` 触发**之前**被调用，必须让用户 handler 有机会在 `channelRegistered` 里往 pipeline 里加东西，bind 得排在那些回调之后。

`CLOSE_ON_FAILURE` 是另一半保险：端口被占用时要关掉 Channel，否则你会拿到一个"没绑上端口却还活着"的对象，后面所有 accept 都无从谈起。

`AbstractBootstrap.doBind` 本身还分了快慢两支：`regFuture` 已完成（绝大多数情况）就直接 `doBind0`；未完成则造一个 `PendingRegistrationPromise`，在监听器里先 `promise.registered()` 再 `doBind0`。

### Bind Chain

从 `bind()` 到内核，一共四层：

| 层 | 动作 |
| :--- | :--- |
| `AbstractBootstrap.doBind` | 拿 regFuture；已完成走快支，否则挂 `PendingRegistrationPromise` |
| `AbstractChannel.bind` | pipeline 从 tail 往前传，最终到 head 的 unsafe |
| `AbstractChannel.AbstractUnsafe.bind` | `doBind(localAddress)`；若 `wasActive` 变 `isActive` 则 `invokeLater(fireChannelActive)`，最后 `safeSetSuccess(promise)` |
| `NioServerSocketChannel.doBind` | `javaChannel().bind(localAddress, config.getBacklog())` |

两个容易忽略的细节：`fireChannelActive` 是 `invokeLater` 投递的，不在 bind 的调用栈里当场回调用户代码；`getBacklog()` 取的是 `SO_BACKLOG`，默认 `NetUtil.SOMAXCONN`（跟内核 somaxconn 走），不是写死的 128。绑定失败时 `safeSetFailure` + `closeIfClosed`，不会留活口。

## Client Side: connect

客户端比服务端多一段：地址解析。`initAndRegister` 完全复用，后半段才是 `Bootstrap` 自己的逻辑。

### Resolve

`remoteAddress(String host, int port)` 存的是 `InetSocketAddress.createUnresolved(host, port)`——**故意不解析**。解析被留到 EventLoop 上执行，避免在调用线程上阻塞，也避免把一个可能很慢的 DNS 查询塞进用户的 main 线程。

`doResolveAndConnect0` 的分支顺序是：

1. 先给 promise 挂 `CLOSE_ON_FAILURE`（后面任何一步失败都能自动关 Channel）；
2. `disableResolver` 为真 → 直接 `doConnect`；
3. 否则从 `AddressResolverGroup` 取 `AddressResolver`（按 eventLoop 分）；取不到就 `channel.close()` + `tryFailure`；
4. `resolver.isSupported(remote)` 为假、或 `isResolved(remote)` 为真 → 直接 `doConnect`；
5. 否则 `resolver.resolve(remote)`：已完成的就地处理，未完成的挂监听，失败则 close + fail。

第 4 步是最多误解的地方：**只要地址已经是 `isResolved` 的，自定义 resolver 根本不会被调用**。想把域名解析换成自研实现，必须让地址保持 unresolved 形态（别在外面先 `new InetSocketAddress(host, port)`）。

4.2 新增的两处：

- `disableResolver()`——显式关掉解析。地址本来就是 IP、或者不想引入 resolver 模块时用它，比"配一个空 resolver"干净。
- `ExternalAddressResolver` 这层 holder——把 `AddressResolverGroup` 的引用包起来再 lazy 取默认值，目的是"没引 `netty-resolver` 依赖时，加载 Bootstrap 类不该炸 `NoClassDefFoundError`"。

### doConnect

连接动作本身仍然要投递到 EventLoop：

```java
    private static void doConnect(
            final SocketAddress remoteAddress, final SocketAddress localAddress, final ChannelPromise connectPromise) {

        // This method is invoked before channelRegistered() is triggered.  Give user handlers a chance to set up
        // the pipeline in its channelRegistered() implementation.
        final Channel channel = connectPromise.channel();
        channel.eventLoop().execute(new Runnable() {
            @Override
            public void run() {
                if (localAddress == null) {
                    channel.connect(remoteAddress, connectPromise);
                } else {
                    channel.connect(remoteAddress, localAddress, connectPromise);
                }
            }
        });
    }
```

和 `doBind0` 同一套路：`execute` 保证 connect 排在注册任务之后，同一条 EventLoop 上的顺序就是"注册 → 连接"，不需要额外加锁或状态机。

### Connect Chain

| 层 | 动作 |
| :--- | :--- |
| `AbstractChannel.connect` → pipeline → unsafe | 设置 `remoteAddress`，调 `doConnect` |
| `NioSocketChannel.doConnect` | 有 localAddress 就先 `doBind0`；`SocketUtils.connect` 返回 false 时 `addAndSubmit(NioIoOps.CONNECT)` |
| `doFinishConnect` | `javaChannel().finishConnect()`，未就绪直接抛 |

4.2 在这一层动过刀：4.1 里注册连接事件是直接操作 `selectionKey().interestOps(SelectionKey.OP_CONNECT)`，4.2 换成 `addAndSubmit(NioIoOps.CONNECT)`，走新的 IoOps 抽象（见 [Transport](/docs/CS/Framework/Netty/Transport.md?id=nio)）。这层抽象是 4.2 支持 io_uring 之类新 transport 的前提。

<div style="text-align: center;">

![connect 的两段流程](./img/bootstrap-connect-path.svg)

</div>

<p style="text-align: center;">图 3. connect 的两段：① 决定"有没有 channel"，② 决定"这个 channel 连不连得上"，两段之间只共享一个 regFuture。</p>

还有一个小设计值得注意：`PendingRegistrationPromise` 覆写了 `executor()`。注册成功前它返回 `GlobalEventExecutor.INSTANCE`，成功后返回 Channel 自己的 EventLoop。原因是注册失败时没有合法的 executor 可以通知监听器——见 issue 2586。这也是为什么注册失败路径上不能用 `channel.eventLoop()` 直接设失败。

## Options and Attributes

`option` 与 `childOption` 不是同一层的东西，搞混会出现"设了但没生效"：

| 设在哪 | 落到哪 | 何时落地 |
| :--- | :--- | :--- |
| `option(ChannelOption, value)` | 服务端/客户端**自身** Channel 的 Config | `init(channel)` 里 |
| `attr(AttributeKey, value)` | 自身 Channel 的 `AttributeMap` | `init(channel)` 里 |
| `childOption(...)` | Acceptor 持有的快照数组 | accept 后的 child |
| `childAttr(...)` | Acceptor 持有的快照数组 | accept 后的 child |
| 直接 `channel.config().setOption(...)` | 指定那条 Channel | 立即 |

落地的代码只有一处，服务端和客户端都调它：

```java
    private static void setChannelOption(
            Channel channel, ChannelOption<?> option, Object value, InternalLogger logger) throws Throwable {
        try {
            if (!channel.config().setOption((ChannelOption<Object>) option, value)) {
                logger.warn("Unknown channel option '{}' for channel '{}' of type '{}'",
                        option, channel, channel.getClass());
            }
        } catch (Throwable t) {
            logger.warn(
                    "Failed to set channel option '{}' with value '{}' for channel '{}' of type '{}'",
                    option, value, channel, channel.getClass(), t);
            if (CLOSE_ON_SET_OPTION_FAILURE) {
                // Only rethrow if we want to close the channel in case of a failure.
                throw t;
            }
        }
    }
```

失败分两种，语义完全不同：

- `setOption` 返回 `false`——这条 Channel 不认识这个 option（比如给 `NioSocketChannel` 设 `SO_BACKLOG`），只 warn，继续走；
- `setOption` 抛异常——值本身非法（比如 `SO_SNDBUF` 传负数），默认**把异常重新抛出去**，于是 `init` 失败、连接/通道被关。只想打日志不关连接，把 `io.netty.bootstrap.closeOnSetOptionFailure` 设成 `false`。

`attrs` 没有这个问题：`setAttributes` 只是往 `AttributeMap` 里塞键值，不会抛。

## Shutdown

引导器**不管生命周期**，它身上没有 `shutdown()`。启动完成后 bootstrap 就可以丢掉，只留 `Channel` 和 `EventLoopGroup` 两个句柄：

- 关服务端：`channel.close()` 停止 accept，但已接入的 child 不会自动断（`ServerChannel` 的关闭语义见 [Channel](/docs/CS/Framework/Netty/Channel.md?id=unsafe)）；
- 停线程：`group.shutdownGracefully()`，两个 group 都要停，`childGroup` 忘了停会留下静默线程（细节见 [EventLoop](/docs/CS/Framework/Netty/EventLoop.md?id=shutdown)）。

顺序反了不会崩，但会出现"端口还占着、线程先死"的窗口期。

## Common Pitfalls

1. **把 `childHandler` 当 `handler`**。`handler` 进的是服务端那条 Channel 的 pipeline，`childHandler` 才是给接入连接的。写错的表现是：连接能建，但数据进来没人处理。
2. **`childHandler` 传非 `@Sharable` 实例**。所有 child 共用同一实例，pipeline 会因为"handler 被重复使用"抛 `is not a @Sharable handler`。正确做法是传 `ChannelInitializer`。
3. **bind 之后再设 `childOption`**。child 配置在 `init` 里就拍成快照了，bind 之后改对**所有**连接（含新连接）都无效。
4. **两次 `group(...)`**。第二次直接抛 `group set already`；`ServerBootstrap` 的 `childGroup` 同理。
5. **`channel(Class)` 传了没有 public 无参构造的类**。配置阶段就抛 `IllegalArgumentException`，这是好事，别去 catch 它掩盖问题。
6. **`bind` 不 `sync()` 也不挂监听**。`bind` 是异步的，main 线程直接结束会导致端口没绑上进程就退了；`sync()` 或 `addListener` 二选一。
7. **给已解析的地址配自定义 resolver**。`isResolved` 为真会短路整个解析链，自研 `NameResolver` 一次都不会被调用。
8. **在 `initChannel` 里做阻塞操作**。它在 EventLoop 线程上跑，读配置中心、连数据库、打同步日志都会直接卡住该 loop 上的所有连接。初始化只做"挂 handler"这件事。

## Version Changes

按 4.2.22 源码核对，与常见旧写法/旧认知差异最大的几处：

| 容易踩的旧写法 | 4.2.22 实际 |
| :--- | :--- |
| 以为 `setOption` 失败只 warn | 默认 **抛异常并关闭** Channel（`closeOnSetOptionFailure=true`） |
| 没有关解析的开关 | `Bootstrap.disableResolver()` |
| 直接用 `AddressResolverGroup` 静态引用 | 经 `ExternalAddressResolver` holder，缺依赖不炸类加载 |
| NIO 连接注册 `interestOps(OP_CONNECT)` | `addAndSubmit(NioIoOps.CONNECT)` |
| `bootstrap.group()` 取值 | 已 `@Deprecated`，改 `config().group()` |
| 无扩展点 | `ChannelInitializerExtension` SPI，`-Dio.netty.bootstrap.extensions=serviceload` 启用 |
| `SO_BACKLOG` 常被当作 128 | 默认 `NetUtil.SOMAXCONN` |
| `NioEventLoopGroup` | 已废弃，改 `MultiThreadIoEventLoopGroup` + `IoHandler.newFactory()`（见 [EventLoop](/docs/CS/Framework/Netty/EventLoop.md?id=migration-from-41)） |

## Links

- [Netty 总纲](/docs/CS/Framework/Netty/Netty.md)
- [Channel 与 Unsafe](/docs/CS/Framework/Netty/Channel.md?id=unsafe)
- [ChannelConfig 与 ChannelOption](/docs/CS/Framework/Netty/Channel.md?id=channeloption)
- [ChannelHandler 与 Pipeline](/docs/CS/Framework/Netty/ChannelHandler.md?id=channelpipeline)
- [Transport 与 NIO 实现](/docs/CS/Framework/Netty/Transport.md?id=nio)
- [EventLoop 与线程模型](/docs/CS/Framework/Netty/EventLoop.md?id=the-run-loop)
- [ByteBuf 与引用计数](/docs/CS/Framework/Netty/ByteBuf.md?id=reference-counting)

## References

- Netty 4.2.22.Final 源码：`transport/src/main/java/io/netty/bootstrap/{AbstractBootstrap,Bootstrap,ServerBootstrap,AbstractBootstrapConfig,BootstrapConfig,ServerBootstrapConfig,ChannelInitializerExtension,ChannelInitializerExtensions,FailedChannel}.java`
- Netty 4.2.22.Final 源码：`transport/src/main/java/io/netty/channel/{ChannelInitializer,ReflectiveChannelFactory,AbstractChannel,DefaultChannelConfig}.java`、`channel/socket/nio/{NioServerSocketChannel,NioSocketChannel}.java`、`channel/socket/DefaultServerSocketChannelConfig.java`
- Netty issue #2586（注册失败时的 promise executor 回退）、#1328（accept 出错后的 autoRead 退避）
- Netty 官方文档 *User guide — Bootstrap*
