## Introduction

[Netty](https://netty.io) 是*一个异步的、事件驱动的网络应用框架*，用来快速开发可维护的高性能协议服务端与客户端。

它没有「一个魔法优化撑起全部」的叙事。Netty 的形状是被一个约束推出来的：**一条线程要串行驱动成百上千条连接，而「协议怎么解」「内存怎么分」「用哪个系统调用」这三件事必须能各自独立替换**。下面每条设计，都是对这个约束的一次回答：

| 设计 | 带来的直接后果 |
| :-- | :-- |
| `Channel` 是门面，`Unsafe` 才是动作 | 换传输实现只换 `Channel` / `Unsafe` 子类，pipeline 里的代码不动 |
| 一个 `EventLoop` 独占一条线程、绑多个 `Channel` | 单连接内天然串行、几乎不用锁；代价是线程亲和——一次阻塞冻住整条 loop |
| 事件只沿 `ChannelPipeline` 传播 | 编解码、超时、限流、日志全是可插拔 handler，框架本身不认识协议 |
| `ByteBuf` 自带引用计数与池化 | 堆外内存可预期、GC 压力小；代价是每个出口都要 `release` |
| 所有异步动作都返回 `Future` / `Promise` | 调用立即返回，结果与失败从同一处取 |
| 4.2 把 IO 循环抽成 `IoHandler` | NIO / epoll / kqueue / io_uring 共用一套 loop 骨架，只换 handler |

> [!NOTE]
> **基线：4.2.22.Final。** 本子树的源码基线是本地源码树 `E:\Projects\netty-4.2.22.Final`（取证口径见下文 Source Baseline）；本页的默认值与源码结论已按 4.2.22 复核，专题页按批次逐篇对齐。4.2 相对 4.1 没有推倒 API，但**默认行为变了四处**：IO 循环抽成 `IoHandler`、默认分配器改为 `adaptive`、引用计数换成 `RefCnt`、`ioRatio` 语义反转。照 4.1 的教程调参之前，先看 [Version Changes](#version-changes)。

读之前先校准几处直觉，每条都在下文或专题页里有出处：

- `SO_BACKLOG` 默认**不是 128**：Netty 启动时读内核 `/proc/sys/net/core/somaxconn`（读不到按平台回退 200 / 128 / 4096），源码 `NetUtil.SOMAXCONN`
- read loop 的「最多 16 次」来自 `AbstractNioByteChannel.METADATA = new ChannelMetadata(false, 16)`，含义是**一次就绪事件最多触发 16 次 `channelRead`**，不是「读 16 个包」
- `write()` 不碰 socket，`flush()` 才碰；判断「发不出去」要看 `isWritable`，阈值是 32 KB / 64 KB 两条水位线
- `WRITE_SPIN_COUNT` 默认 16：一次 flush 最多自旋 16 次；`writeSpinCount < 0` 表示 socket 真满，`== 0` 表示次数用完，两者退出后的动作完全不同
- 4.2 的 `ioRatio` 默认 **100**，语义与 4.1 相反：不再按比例给任务分时间，任务预算统一受 `io.netty.eventLoop.maxTaskProcessingQuantumMs`（默认 1000 ms）约束
- 4.2 默认分配器是 `adaptive`（`ByteBufUtil` 里的默认值就是 `adaptive`），不是 `pooled`；`adaptive` 是另一套池化实现，不是 `pooled` 的别名
- `NioEventLoopGroup` / `NioEventLoop` 都还能用但已 `@Deprecated`；kqueue 侧**没有** `KQueueEventLoop` 类
- `shutdownGracefully()` 不替你把没写出去的数据 flush 掉——要保数据，先 `close()` 等 `closeFuture`，再关 group

## Source Baseline

本子树所有源码引证都以这份官方源码树为准，路径口径与默认值的取证方式先在这里说清，后文不再重复：

`E:\Projects\netty-4.2.22.Final`

- 版本取自根 `pom.xml`：`<version>4.2.22.Final</version>`
- 它是**源码树**而不是 jar 包：`buffer/`、`common/`、`transport/`、`codec-*/`、`handler/`、`resolver*/`、`transport-native-*/`、`example/` 都在，可以直接 grep 与断点
- 文中路径相对于**所属模块**的 `src/main/java`（如 `io/netty/channel/ChannelOutboundBuffer.java`），不写行号；片段为原文摘录，省略处标 `// ...`
- 默认值优先取源码里的 `SystemPropertyUtil.getInt(...)` 与字段初始值，取不到才退回官方文档；所以「默认值」一律指**未设任何 `-D` 时的值**
- 全子树各专题页已统一按 4.2.22 复核，若个别页面仍出现「4.2.19」字样，那是历史表述，以 4.2.22 源码为准

模块与职责的对应关系：

| 模块 | 内容 | 谁依赖它 |
| :-- | :-- | :-- |
| `common` | `FastThreadLocal`、`Recycler`、`MpscLinkedQueue`、`Promise`、`HashedWheelTimer`、`NetUtil` | 所有模块 |
| `buffer` | `ByteBuf` 家族、`PooledByteBufAllocator`、4.2 的 `AdaptiveByteBufAllocator` | `transport`、codec |
| `transport` | `Channel` / `Unsafe` / `EventLoop` / `Pipeline` / `Bootstrap` / NIO 后端 | codec、handler |
| `codec-*`、`handler` | 帧解码、HTTP/1.1/2/3、DNS、压缩、`SslHandler` | 应用 |
| `transport-native-*` | epoll / kqueue / io_uring 的 JNI 与 native 库 | 只想换系统调用的应用 |

## Quick Start

一个能跑的服务端只需要两段 group、一个 bootstrap 和一条 pipeline。下面是 4.2 的写法（`MultiThreadIoEventLoopGroup` + `NioIoHandler.newFactory()`）；`example/` 模块里的 `EchoServer` 在此基础上多了 SSL 与 POJO 编解码：

```java
EventLoopGroup boss = new MultiThreadIoEventLoopGroup(1, NioIoHandler.newFactory());
EventLoopGroup worker = new MultiThreadIoEventLoopGroup(NioIoHandler.newFactory());

ServerBootstrap b = new ServerBootstrap();
b.group(boss, worker)
 .channel(NioServerSocketChannel.class)
 .option(ChannelOption.SO_BACKLOG, 1024)
 .childOption(ChannelOption.TCP_NODELAY, true)
 .childHandler(new ChannelInitializer<SocketChannel>() {
     @Override
     protected void initChannel(SocketChannel ch) {
         ch.pipeline().addLast(
                 new LengthFieldBasedFrameDecoder(65536, 0, 4, 0, 4),
                 new LengthFieldPrepender(4),
                 new EchoHandler());
     }
 });

ChannelFuture f = b.bind(8080).sync();
f.channel().closeFuture().sync();
```

三段要点：

1. `group(boss, worker)` 的第二个参数只服务端有：boss 只做 accept，worker 承担所有连接的读写。客户端用 `Bootstrap`，只有一个 group。
2. `childHandler` **不会**在 `bind()` 时挂上去——它先被存进 `ServerBootstrapAcceptor`，accept 到新连接时才 `addLast` 到子 Channel（见 [Bootstrap](/docs/CS/Framework/Netty/Bootstrap.md?id=server-side-bind)）。
3. `bind()` 返回 `ChannelFuture` 不等于端口已监听成功；`sync()` 抛异常就说明没绑上，此时 accept 还没开始。

4.1 的 `new NioEventLoopGroup()` 还能编译、还能跑，但类上已经有 `@Deprecated`；迁移只改构造这一处，见 [Version Changes](#version-changes)。

`EchoHandler` 的关键一行是 `ctx.write(msg)`：入站拿到的 `ByteBuf` 所有权随之交给出站，写出去之后由 pipeline 负责释放，业务里**不要**再 `release`。完整可运行版本在 `example/` 模块，起法见 [Source Reading and Debugging](#source-reading-and-debugging)。

## Architecture

Netty 的结构有两张常见的图、两个不同的视角：**模块视角**回答「代码分成哪几块」，**逻辑视角**回答「一次请求穿过哪些层」。先分模块，再分层。

### Modules

三个模块是**纵向的能力切分**，不是运行期层次：

- **Core**：底层网络通信的通用抽象与实现——可扩展的事件模型、通信 API、零拷贝的 [ByteBuf](/docs/CS/Framework/Netty/ByteBuf.md)、线程与并发工具件。
- **Protocol Support**：覆盖主流协议的编解码实现——HTTP、HTTP/2、HTTP/3、WebSocket、TLS、DNS、压缩、Protobuf、文本与二进制，也支持自定义应用层协议。
- **Transport Service**：传输能力的定义与实现——NIO 与 epoll / kqueue / io_uring 原生后端，另外还留着 OIO / UDT / SCTP / RXTX 这些边缘传输。

### Logical Layers

逻辑上是典型的三层，各司其职：

<div style="text-align: center;">

![Netty 逻辑架构的三层与模块划分](./img/netty-logical-arch.svg)

</div>

<p style="text-align: center;">
图 1. Netty 逻辑架构的三层与模块划分：上面三行是「一次请求穿过什么」，最后一行是「代码分成哪几块」，两张经典图其实是两个维度。
</p>

- **网络通信层**：`Bootstrap` / `ServerBootstrap` 负责装配，`Channel` 负责承载一条连接。
- **事件调度层**：`EventLoopGroup` 与 `EventLoop` 用 Reactor 模型聚合事件，把 IO、定时任务、普通任务都收敛到同一条线程上。
- **服务编排层**：`ChannelPipeline`、`ChannelHandler`、`ChannelHandlerContext` 组成处理链，实现事件的动态编排与有序传播。

> [!TIP]
> 模块划分里的 Core / Protocol Support / Transport Service 不对应这三层——`ByteBuf` 属于 Core，却被三层里每一层都用着。把两张图叠在一起看，就会得出「ByteBuf 在网络通信层」这种错误结论。

### Four Abstractions

三层之上还有一条更好用的读法：把「装配 → 调度 → 载体 → 编排」当成四级抽象，每级只回答一个问题、只承担一个约束。

<div style="text-align: center;">

![Netty 的四层抽象与各自的约束](./img/netty-four-layers.svg)

</div>

<p style="text-align: center;">
图 2. Netty 的四层抽象与各自的约束：从上到下是「装配 → 调度 → 载体 → 编排」，最后一条是另一条轴（数据与结果），它不属于这四层但四层都在用。
</p>

| 层 | 组件 | 回答的问题 | 越界的代价 |
| :-- | :-- | :-- | :-- |
| 装配 | `Bootstrap` / `ServerBootstrap` | 这套程序用哪个 group、哪种 Channel、哪些 option 和 handler | 装配与运行混在一起，改一个参数要动运行期代码 |
| 调度 | `EventLoopGroup` / `EventLoop` | 谁来 select、谁来跑任务、一条连接归哪条线程 | 用 group 跑业务，阻塞直接顶在 IO 线程上 |
| 载体 | `Channel` / `ChannelConfig` / `Unsafe` | 这条连接的状态、配置、真正的读写动作放哪 | 绕过 `Unsafe` 直接操作 socket，状态机与 pipeline 脱节 |
| 编排 | `Pipeline` / `Handler` / `Context` | 事件按什么顺序经过谁、在哪个线程上经过 | 把业务塞进编解码 handler，或者运行期想换整条链 |

> [!TIP]
> 这四层之间只有**引用**，没有继承：`Bootstrap` 持有 group 的引用，group 创建 loop，loop 注册 channel，channel 持有 pipeline。所以任何一层都能单独替换，也正是 4.2 能只改 `EventLoop`、不动 `Channel` 的原因。

### Bootstrap

`Bootstrap` 与 `ServerBootstrap` 的唯一硬差别是 group 数量：客户端一个，服务端两个（boss / worker）。其余装配项一一对应：`channel()` 定 Channel 类型，`option()` 作用于服务端 Channel，`childOption()` 作用于 accept 出来的子 Channel，`attr()` / `childAttr()` 则是挂在 Channel 上的用户态属性。

真正干活的是三步：`newChannel()` 造 Channel → `init()` 把 option、attr、handler 装进去 → `register()` 投给 EventLoop。`bind()` 只是在这三步之后追加一次 `doBind0`。4.2 把 `AbstractBootstrap#init` 的签名从 4.1 的 `ChannelFuture init(Channel)` 改成了 `void init(Channel) throws Throwable`，老代码里 `if (init(channel) == null)` 那种写法会编译失败。

装配顺序、`initAndRegister` 的线程切换、accepted Channel 的注册路径，见 [Bootstrap](/docs/CS/Framework/Netty/Bootstrap.md)。

### EventLoop

`EventLoop` 就是那条线程本身，不是「线程池里的一条任务」。它做三件事：select 就绪事件、处理就绪的 `Channel`、顺带跑任务队列（普通任务 + 定时任务）。一个 loop 绑多个 `Channel`，同一条连接的所有事件因此天然串行，pipeline 里的 handler 字段可以不加锁。

4.2 的 `run()` 里，每一轮的顺序是「先跑 IO、再算任务预算、最后跑任务」，循环条件是 `!confirmShutdown() && !canSuspend()`。预算这一段是 4.2 新写的：

```java
// transport/src/main/java/io/netty/channel/SingleThreadIoEventLoop.java
// ...（initialize 只调一次；进入循环前重置 activeIoTimeNanos，随后 runIo()）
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
// ...
runAllTasks(taskQuantumNs);
```

IO 与任务的配比由 `ioRatio` 决定：默认 100 表示「不按比例分」，任务预算固定取 `maxTaskProcessingQuantumMs`（默认 1000 ms）；设成 50 才恢复 4.1 那种「按刚花掉的 IO 时间等比例给任务」的行为。线程数默认 `2 × 核数`（`io.netty.eventLoopThreads`）。

selector 的优化、`rebuildSelector` 的触发条件、4.2 的 `IoHandler` 接口与迁移写法，见 [EventLoop](/docs/CS/Framework/Netty/EventLoop.md)；四种传输后端的差异见 [Transport](/docs/CS/Framework/Netty/Transport.md?id=iohandler-abstraction)。

### Channel

`Channel` 是门面：它把 JDK `SocketChannel` 的复杂度收敛成 `read()` / `write()` / `close()` / `pipeline()`，但自己不实现这些动作。真正的动作在 `Unsafe` 上——`register`、`close`、`beginRead`、`finishConnect` 全是 `Unsafe` 的方法，`AbstractChannel` 只把 public API 转发过去。

`ChannelConfig` 是每条连接的参数面：`AUTO_READ`、`WRITE_BUFFER_WATER_MARK`、`ALLOCATOR`、`RCVBUF_ALLOCATOR` 都在这里，`ChannelOption` 是它的类型化键。**改配置只影响这一条连接**，进程级的 `io.netty.*` 系统属性才影响全局。

继承结构、`Unsafe` 四个核心方法的语义、`ChannelConfig` 的默认值，见 [Channel](/docs/CS/Framework/Netty/Channel.md)。

### Pipeline

每个 `Channel` 在创建时就固定一条 `ChannelPipeline`：一条 `Head ↔ ... ↔ Tail` 的双向链表，节点是 `ChannelHandlerContext`，每个 context 包一个 handler 并持有 `prev` / `next`。

两个方向是硬规则：**入站从 Head 往 Tail 走，出站从 Tail 往 Head 走**。`ctx.write()` 从当前节点向前找，`channel.write()` 从 Tail 向前找，所以出站 handler 必须放在业务 handler **前面**（更靠 Head），否则 `ctx.write()` 永远轮不到编码器。

每个 handler 被加进链时，Netty 会按它实现的回调方法算出一个 `executionMask` 位掩码；传播时用 `skipContext()` 跳过没有该事件资格的节点，避免每个事件都做一次 `instanceof`。这就是「入站 handler 收不到 write」的实现方式，细节见 [ChannelHandler](/docs/CS/Framework/Netty/ChannelHandler.md)。

## Request Lifecycle

进程与装配回答了「谁在处理」，这一节回答「一个连接的一生怎么走」。五张图对应五个阶段：Bind（监听）→ Accept（收连接）→ Read（读）→ Write（写）→ Shutdown（关停）。

### Bind

服务端从配置到监听就绪是八步；图 3 只画了其中 `bind()` 那一段的六步：

1. 创建 [EventLoopGroup](/docs/CS/Framework/Netty/EventLoop.md?id=eventloopgroup)
2. 创建 `ServerBootstrap`
3. 设置 [Channel](/docs/CS/Framework/Netty/Channel.md) 类型
4. 设置 `handler` / `childHandler`
5. `option()`（服务端 Channel）
6. `childOption()`（子 Channel）
7. `bind()` → 依次走图 3 的 `initAndRegister` 与 `doBind0`
8. 拿到 [ChannelFuture](/docs/CS/Framework/Netty/Future.md)

<div style="text-align: center;">

![bind 的六步与线程切换](./img/netty-bind.svg)

</div>

<p style="text-align: center;">
图 3. bind 的六步与线程切换：左列自上而下是一次 bind 的六步，第三步之后执行者从主线程换成 boss 线程；右侧是四条容易读错的边界。
</p>

> [!TIP]
> 首次 `register` 时 `IoRegistration` 里没有任何兴趣位，`ACCEPT` 是在 `doBeginRead()` 里由 `addAndSubmit(readOps)` 补上的——「注册成功」与「能接连接」是两件事。

### Accept

boss 线程 select 到 `ACCEPT` 后，`NioServerSocketChannel.doReadMessages()` 调 `SocketUtils.accept()` 拿到 JDK `SocketChannel`，包成 `NioSocketChannel`（连带它的 `ChannelConfig`），再把这条 Channel 当**入站消息**往下传。

接住它的是 `ServerBootstrapAcceptor`——一个只存在于服务端 Channel pipeline 里的特殊 handler。它在 `channelRead()` 里做三件事：挂 `childHandler`、应用 `childOption` / `childAttr`、把注册动作投给 `childGroup.register(child)`。

<div style="text-align: center;">

![accept 与新连接的分发](./img/netty-accept.svg)

</div>

<p style="text-align: center;">
图 4. accept 与新连接的分发：boss 线程只做「接住 + 转交」，第五步把注册动作投给 `childGroup` 挑出的 worker，此后的读写在 worker 上。
</p>

> [!TIP]
> 4.2 的 `ServerBootstrapAcceptor` 没有 `initChild` 方法，逻辑已内联进 `channelRead`；注册用的是 `childGroup.register(child)`，不是 `child.register()`。

### Read

`OP_READ` 就绪后，`AbstractNioByteChannel.read()` 进入一个 `do { ... } while (continueReading())` 的读循环：

```java
// transport/src/main/java/io/netty/channel/nio/AbstractNioByteChannel.java
do {
    byteBuf = allocHandle.allocate(allocator);
    allocHandle.lastBytesRead(doReadBytes(byteBuf));
    if (allocHandle.lastBytesRead() <= 0) {
        // nothing was read. release the buffer.
        byteBuf.release();
        byteBuf = null;
        close = allocHandle.lastBytesRead() < 0;
        if (close) {
            // There is nothing left to read as we received an EOF.
            readPending = false;
        }
        break;
    }

    allocHandle.incMessagesRead(1);
    readPending = false;
    pipeline.fireChannelRead(byteBuf);
    byteBuf = null;
} while (allocHandle.continueReading());
```

每一轮只做四件事：分一块 buffer、读一次 socket、记一次读取量、触发一次 `channelRead`；退出循环后再 `readComplete()` + `fireChannelReadComplete()`。

`continueReading()` 要同时满足四个条件：`AUTO_READ` 为真、上一轮正好读满请求的字节数（`attemptedBytesRead == lastBytesRead`）、已读次数小于 `maxMessagesPerRead`、累计读到过字节。`maxMessagesPerRead` 的 16 来自 `AbstractNioByteChannel` 的 `ChannelMetadata(false, 16)`。

<div style="text-align: center;">

![read loop 的十六轮与三条出口](./img/netty-read-loop.svg)

</div>

<p style="text-align: center;">
图 5. read loop 的十六轮与三条出口：左列是一轮内循环，第五步是循环判断而不是顺序里的下一步；右侧是三条退出条件与两条异常出口。
</p>

> [!TIP]
> 退出循环触发的 `ChannelReadComplete` 只代表**本次 `OP_READ` 处理完毕**，不代表对端数据读完了：读满 16 次就停，剩下的等下一轮就绪。

#### Adaptive Recv Allocator

循环里「这次该分多大」由 `RecvByteBufAllocator.Handle.guess()` 给出，默认实现是 `AdaptiveRecvByteBufAllocator`：下界 64、初始 2048、上界 65536。它只给建议，真正分配仍是 `ByteBufAllocator`（4.2 默认 `adaptive`）。

4.2 把扩容缩容的状态机从 allocator 里抽到了 `common` 的 `AdaptiveCalculator`：`SIZE_TABLE`（16~512 步长 16，之后翻倍）、二分查找、`INDEX_INCREMENT = 4` / `INDEX_DECREMENT = 1` 都集中在那里，`HandleImpl` 只剩三层薄壳。

```java
// common/src/main/java/io/netty/util/internal/AdaptiveCalculator.java
public void record(int size) {
    if (size <= SIZE_TABLE[max(0, index - INDEX_DECREMENT)]) {
        if (decreaseNow) {
            index = max(index - INDEX_DECREMENT, minIndex);
            nextSize = min(max(SIZE_TABLE[index], minCapacity), maxCapacity);
            decreaseNow = false;
        } else {
            decreaseNow = true;
        }
    } else if (size >= nextSize) {
        index = min(index + INDEX_INCREMENT, maxIndex);
        nextSize = max(min(SIZE_TABLE[index], maxCapacity), minCapacity);
        decreaseNow = false;
    }
}
```

两个调用点分工明确：`lastBytesRead()` 只在**读满**时调用 `record(bytes)`，用来快速放大；`readComplete()` 用本轮总量 `totalBytesRead()` 再校准一次。语义与 4.1 一致（一次就扩、两次才缩），变的是代码位置。

内存规格、Chunk / Page 的切分与线程缓存，统一见 [Memory Pool](/docs/CS/Framework/Netty/memory.md?id=recv-allocator)。

### Write

有两个入口，传播逻辑相同、起点不同：`ctx.write()` 从当前 handler 向前找，`channel.write()` 从 Tail 向前找。二者最终都落到 `HeadContext`，由它调 `unsafe.write()`。

`write` 只做两件事：把消息包成 `Entry` 挂到 `ChannelOutboundBuffer` 的未刷新区、累加待发字节数；**`flush` 才碰 socket**。缓冲区的结构是单向链表加三个指针：

```java
// transport/src/main/java/io/netty/channel/ChannelOutboundBuffer.java
// Entry(flushedEntry) --> ... Entry(unflushedEntry) --> ... Entry(tailEntry)
//
// The Entry that is the first in the linked-list structure that was flushed
private Entry flushedEntry;
// The Entry which is the first unflushed in the linked-list structure
private Entry unflushedEntry;
// The Entry which represents the tail of the buffer
private Entry tailEntry;
```

`flush()` 把 `flushedEntry` 指向 `unflushedEntry`，于是 `[flushedEntry, tailEntry)` 这一段就是本次要写出去的；`doWrite` 把它们聚成 JDK `ByteBuffer[]` 一次写。

背压靠两条水位线：`WriteBufferWaterMark` 默认低 32 KB、高 64 KB。待发字节超过 high 就把 `isWritable()` 置 false 并触发 `ChannelWritabilityChanged`，降到 low 以下再恢复。写入本身受 `WRITE_SPIN_COUNT`（默认 16）限制：

<div style="text-align: center;">

![write 入队与 flush 落地](./img/netty-write-flush.svg)

</div>

<p style="text-align: center;">
图 6. write 入队与 flush 落地：前三步是一次 write 调用（只入队），第三到五步是一次 flush 调用（才碰 socket）；写不完的部分挂 `OP_WRITE` 等下一轮。
</p>

退出循环时 `incompleteWrite(writeSpinCount < 0)` 的两个分支语义完全不同：

- **`< 0`（socket 真满，`WRITE_STATUS_SNDBUF_FULL`）**：`setOpWrite()` 注册 `OP_WRITE`，等内核缓冲区可写再回来接着写。
- **`== 0`（次数用完但 socket 还能写）**：`clearOpWrite()` + `eventLoop().execute(flushTask)` 排队稍后继续——先把这条线程让给别的 Channel。

> [!TIP]
> `flush()` 不是「清空缓冲」，是「尽量写出去」；只 `write` 不 `flush`，数据会一直躺在 `ChannelOutboundBuffer` 里。反过来，`write` 返回成功也只代表**入队**成功。

### Shutdown

4.2 的关停顺序跟着 `IoHandler` 走：

1. `shutdownGracefully()` 把 loop 状态 CAS 成 `ST_SHUTTING_DOWN`
2. 主循环下一轮检测到 shutting down，调 `ioHandler.prepareToDestroy()`
3. 下一轮 `runIo()` → `runAllTasks()` → `confirmShutdown()`
4. `canSuspend()` 要求 `numRegistrations == 0`（所有 IO handle 都已取消）才能挂起
5. cleanup 时 `ioHandler.destroy()` 释放 selector / epoll / kqueue

<div style="text-align: center;">

![shutdown 的五步](./img/netty-shutdown.svg)

</div>

<p style="text-align: center;">
图 7. shutdown 的五步：五步都在同一条 EventLoop 线程上靠状态机推进；`prepareToDestroy` 在这一版里只调一次，`destroy` 也只在最后调一次。
</p>

`prepareToDestroy()` 的接口注释允许被多次调用，但 4.2.22 的 `run()` 特意用 `preparedToDestroy` 标志保证只调一次，源码注释里写明了原因：`IoUringIoHandler` 会在 `prepareToDestroy()` 里写 eventfd，若第二次写之后没人收那次读完成，内核就会往 `destroy()` 已释放的读缓冲区里拷数据（issue 18483）。这是「接口允许」与「实现安全」不一致的典型例子。

> [!TIP]
> shutdown 不会替你 flush 未写完的数据。要保数据：先 `close()`、等 `closeFuture()`，再 `shutdownGracefully()`；直接 `System.exit` 会连同缓冲区一起丢。

### Read vs Write

读写都跑在同一条 `EventLoop` 上、都有 16 的循环上限，但缓冲策略与背压手段完全不同：

| 维度 | Read | Write |
| :-- | :-- | :-- |
| 缓冲 | 每轮 `allocate` 一块，容量由 `AdaptiveCalculator` 预测 | 统一挂在 `ChannelOutboundBuffer`，flush 时聚成 `ByteBuffer[]` |
| 16 的含义 | 一次就绪最多 16 次 `channelRead`（`maxMessagesPerRead`） | 一次 flush 最多自旋 16 次（`WRITE_SPIN_COUNT`） |
| 背压 | `AUTO_READ` 关闭 + 手动 `read()`，或靠水位线间接抑制 | 水位线直接决定 `isWritable`，write 前先判 |
| 收尾 | `readComplete` → `channelReadComplete` | 写完 `clearOpWrite`；写不完 `setOpWrite` 或排队 `flushTask` |

## Beyond the Main Line

主干走完，剩下四件事的共同点是**都不在「一条连接的读写」这条线上**，却每条连接都在用：数据放哪（ByteBuf / 内存池）、结果从哪取（Future）、定时谁来管（时间轮）、协议怎么叠（Protocol）。

### ByteBuf and Memory

`ByteBuf` 是 Netty 的字节容器，比 JDK `ByteBuffer` 多三样东西：读写双指针（`readerIndex` / `writerIndex`）、按需扩容、引用计数。引用计数决定这块内存何时能回池：`retain()` / `release()` 配平到 0 才归还，漏一次就是泄漏。

4.2 把引用计数实现换成了 `RefCnt`：一个 `volatile int` 打包编码（偶数是真实计数右移一位，奇数是已释放），类加载时在 `Unsafe` / `VarHandle` / `AtomicIntegerFieldUpdater` 三种后端里选一种并固化，JIT 只看到一条路径。层次结构、派生 buffer、`CompositeByteBuf` 与泄漏检测的用法见 [ByteBuf](/docs/CS/Framework/Netty/ByteBuf.md?id=reference-counting)。

零拷贝在这个框架里有三种形态，容易被混成一种：`CompositeByteBuf` 把多块 buffer 组成一个逻辑视图（不搬字节）、`slice()` / `duplicate()` 共享同一块内存只分读写指针（不复制数据）、`FileRegion` 走 `FileChannel.transferTo` 让文件数据直接进内核通道（不经过用户态缓冲）。前两种靠引用计数保命，最后一种靠 `FileRegion` 自己的引用计数——三者都是「换指针不换字节」，但省掉的东西不同。

内存池这边，4.2 的默认值是 `adaptive`（`AdaptiveByteBufAllocator` → `AdaptivePoolingAllocator`：按线程分 magazine，每个 magazine 自带一块 chunk 缓冲，再按分配尺寸的直方图调整 chunk 大小），与 `pooled` 的 Arena / Chunk / Subpage 是**两套实现**，默认值变了不等于行为不变。`PoolArena` 数量默认 `2 × 核数`、Chunk 默认 4 MB 这套参数是 `pooled` 的账，见 [Memory Pool](/docs/CS/Framework/Netty/memory.md?id=adaptivebytebufallocator)。

### Future and Promise

所有异步动作都返回 `Future`：`bind()`、`connect()`、`write()`、`close()`、`shutdownGracefully()`。`Promise` 是「可写的 Future」，由框架内部在事件真正完成时 `setSuccess` / `setFailure`。

三条实用语义：监听器若在 EventLoop 线程上添加会**立即执行**，否则投成任务稍后执行；在 EventLoop 里 `await()` 会直接抛 `BlockingOperationException`（死锁保护）；`write()` 的失败只有挂了 listener 才会被你看见，否则静默消失。

状态机、`LeanCancellationException`、`VoidChannelPromise` 与 `PendingRegistrationPromise` 各自的用途，见 [Future and Promise](/docs/CS/Framework/Netty/Future.md)。

### Timers, Queues and Thread Locals

三个支撑件各修一个 JDK 层缺陷：

- [HashedWheelTimer](/docs/CS/Framework/Netty/HashedWheelTimer.md)：时间轮把海量超时的管理成本从 O(log n) 降到 O(1)，代价是精度受 tick 限制。
- [MpscLinkedQueue](/docs/CS/Framework/Netty/MpscLinkedQueue.md)：EventLoop 的任务队列是**多生产者单消费者**无锁队列——提交来自任意线程，消费只发生在 loop 线程。
- [FastThreadLocal](/docs/CS/Framework/Netty/FastThreadLocal.md)：用数组寻址替代 `ThreadLocal` 的哈希探测，并支持在池化对象上批量清理。

### Protocol Stack

协议支持层是叠在 pipeline 上的一组 handler：入站把字节解成协议对象，出站反过来。这一层不参与线程模型，换协议不动 `EventLoop`。

| 能力 | 关键 handler | 落点 |
| :-- | :-- | :-- |
| 粘包拆包 | `ByteToMessageDecoder` / `LengthFieldBasedFrameDecoder` | [Codec](/docs/CS/Framework/Netty/Codec.md) |
| TLS | `SslHandler`（入站解码 + 出站编码合一体） | [Protocol](/docs/CS/Framework/Netty/Protocol.md) |
| HTTP/1.1 | `HttpServerCodec` / `HttpObjectAggregator` | [Protocol](/docs/CS/Framework/Netty/Protocol.md) |
| WebSocket | `WebSocketServerProtocolHandler` / 帧编解码 | [Protocol](/docs/CS/Framework/Netty/Protocol.md) |
| HTTP/2 | `Http2FrameCodec` / `Http2MultiplexHandler` | [HTTP2](/docs/CS/Framework/Netty/HTTP2.md) |
| DNS | `DnsNameResolver` 替代阻塞的 `InetAddress` | [Resolver](/docs/CS/Framework/Netty/Resolver.md) |

## Tuning

调优面分三层：进程级的 `io.netty.*` 系统属性、每连接的 `ChannelOption`、以及业务侧的线程安排。先分清「慢在哪一层」，再动参数。

### EventLoop and Tasks

- 线程数默认 `2 × 核数`（`io.netty.eventLoopThreads`）。不是越大越好：每条 loop 都是一个线程上下文，连接在 loop 间不迁移，多开只是多分片。
- `io.netty.eventLoop.ioRatio` 默认 100：任务预算固定为 `maxTaskProcessingQuantumMs`；设成 50 才恢复「按 IO 耗时等比例给任务」的旧语义。
- `io.netty.eventLoop.maxTaskProcessingQuantumMs` 默认 1000（下限 100）：任务队列再忙，也不会一次霸占超过这个时长。

### Connections and Buffers

| `ChannelOption` | 默认值 | 说明 |
| :-- | :-- | :-- |
| `SO_BACKLOG` | 平台 `somaxconn`（Linux 常见 4096） | 全连接队列长度；大于内核值会被截断，只调它没用 |
| `TCP_NODELAY` | `true` | 禁 Nagle，小包即时发；批量小包场景可关 |
| `SO_KEEPALIVE` | `false` | 内核保活，间隔以小时计；应用层心跳用 `IdleStateHandler` |
| `SO_SNDBUF` / `SO_RCVBUF` | `-1`（取内核默认） | 显式设置会关掉内核自适应，通常别动 |
| `SO_LINGER` | `-1` | close 时是否等数据发完 |
| `WRITE_BUFFER_WATER_MARK` | 32 KB / 64 KB | 超过 high 判不可写，见 [Limiter](/docs/CS/Framework/Netty/Limiter.md) |
| `WRITE_SPIN_COUNT` | 16 | 一次 flush 的自旋上限 |
| `CONNECT_TIMEOUT_MILLIS` | 30000 | 连接建立超时 |
| `AUTO_READ` | `true` | 关掉即手动 `read()`，用于精细背压 |
| `MAX_MESSAGES_PER_READ` | 16（来自 `ChannelMetadata`） | 一次就绪最多读几次 |

### Memory and Allocation

| 系统属性 | 4.2.22 默认值 | 说明 |
| :-- | :-- | :-- |
| `io.netty.allocator.type` | `adaptive` | `pooled` / `unpooled` / `adaptive`；4.1 默认是 `pooled` |
| `io.netty.leakDetection.level` | `simple` | `disabled` < `simple` < `advanced` < `paranoid`，`paranoid` 压测慎用 |
| `io.netty.maxDirectMemory` | `-1` | 不额外设定，从 JVM 继承（`-XX:MaxDirectMemorySize`） |
| `io.netty.threadLocalDirectBufferSize` | `0` | 线程本地直接缓冲缓存，默认**关闭**；开启后按该字节数缓存 |
| `io.netty.recycler.maxCapacityPerThread` | 4096 | 每线程 `Recycler` 对象池上限 |
| `io.netty.recycler.ratio` | 8 | 新对象每 8 次回收尝试只有 1 次真正入池，抑制争用与容量突增 |
| `io.netty.allocator.numDirectArenas` | `2 × 核数` | 仅对 `pooled` 生效 |
| `io.netty.native.workdir` | `java.io.tmpdir`（未设时再回退 `io.netty.tmpdir`） | native transport 库的解压目录 |

### Traffic Shaping

`AbstractTrafficShapingHandler` 通过「算等待时间 → 排延迟任务 → 到点再写」实现限速，读侧对应关 `AUTO_READ`。它与写水位线会叠加：限速把写压慢之后，缓冲区里的待发字节会先撞上 high 水位，于是 `isWritable` 变 false。两者的相互作用与公式见 [Traffic Shaping](/docs/CS/Framework/Netty/Limiter.md)。

## Troubleshooting

调优处理「还没坏」，这一节处理「已经坏了」。先判断症状属于哪一层：

| 症状 | 先看 | 判据 |
| :-- | :-- | :-- |
| 新连接进不来 | boss loop 是否被阻塞、`SO_BACKLOG` 与内核 `somaxconn` | accept 线程卡住时，队列再长也没人取 |
| 连接正常但延迟抖动、吞吐上不去 | worker loop 的线程名、任务队列、handler 里有没有同步调用 | 单条 loop 被一个慢 handler 拖住，整片 Channel 一起慢 |
| 内存缓慢上涨 | 泄漏检测级别、`ByteBuf` 引用计数、写水位 | 未 `release` 的 buffer 或对端不收导致的堆积 |
| 消息偶发丢失 | `ChannelFuture` 是否挂 listener、`isWritable` | 写失败无监听 = 静默丢 |
| 关停时数据丢 | 关停顺序 | 先 `shutdownGracefully` 再 close，未 flush 的直接丢 |

三个最快的观测点：

1. **线程**：4.2 默认线程名是 `multiThreadIoEventLoopGroup-N-M`（老笔记里的 `nioEventLoopGroup-N-M` 是 4.1 写法）。`jstack` 里数一下有几条 loop、哪条在跑业务代码。
2. **水位**：`channel.isWritable()` 与 `ChannelOutboundBuffer.totalPendingWriteBytes()`，能立刻区分「对端不收」和「本地没写」。
3. **泄漏**：临时开 `-Dio.netty.leakDetection.level=paranoid`，泄漏的 `ByteBuf` 会在被 GC 时打印分配栈。

## Common Pitfalls

> [!WARNING]
> 下面每一条都是「代码看起来没问题，但行为与直觉不符」的类型，排查时优先怀疑它们。

1. **在 EventLoop 里阻塞**：同步 RPC、慢 SQL、大 JSON 序列化都会把这条线程上所有 Channel 拖死。要么给重 handler 配独立 `EventExecutorGroup`，要么丢业务线程池——不要用 `EventLoopGroup` 跑业务。
2. **ByteBuf 泄漏**：解出 `msg` 后忘记 `release`；`SimpleChannelInboundHandler` 会自动释放收到的 msg，`ChannelInboundHandlerAdapter` 不会。用 `paranoid` 级别抓现场。
3. **出站 handler 放反了**：出站事件从当前节点往 Head 走，编码器必须放在业务 handler **前面**（更靠 Head）；放在后面时 `ctx.write()` 永远经过不了它。
4. **只 write 不 flush**：`write` 只入队，`flush` 才写 socket；忘了 flush 表现为「对端一直收不到」。
5. **忽略 `ChannelFuture` 失败**：对端已关闭时写失败若无 listener，错误静默消失，表现为「偶发丢消息」。
6. **跨线程改 handler 字段**：`channel.write()` 跨线程调用是安全的（内部转任务），但 handler 里的普通字段没有同步——只有 loop 线程访问的状态才不用管可见性。
7. **不优雅停机**：直接退出 JVM 会丢 `ChannelOutboundBuffer` 里未写完的数据；正确顺序是 close → 等 `closeFuture` → `shutdownGracefully`。
8. **4.2 的 `ioRatio` 当 4.1 用**：默认 100 表示「不按比例分」，照 4.1 的经验设 50 反而会把任务预算压到 IO 耗时的等比值。
9. **把 `adaptive` 当 `pooled` 调**：两套池化实现，`numDirectArenas`、Chunk 相关参数对 `adaptive` 不生效，压测数字要重测。
10. **找不到 `KQueueEventLoop`**：4.2 只有 `KQueueIoHandler`，`KQueueEventLoopGroup` 也只剩废弃壳；kqueue 的 `kevent` 循环整体迁进了 IoHandler。
11. **`ServerBootstrapAcceptor` 没有 `initChild`**：4.2 已内联进 `channelRead`，照旧教程重写 `initChild` 会编译失败。
12. **类名大小写**：`MultiThreadIoEventLoopGroup` 里 `Thread` 的 T 是大写，父类 `MultithreadEventLoopGroup` 是小写 t——写错就是编译不过。

## Version Changes

4.2 不是 5.0 那种重写，但内部结构、默认值与接口动了八处：

| 变化 | 4.1 | 4.2.22 | 落点 |
| :-- | :-- | :-- | :-- |
| IO 循环 | 每个 transport 自己实现 `EventLoop.run()` | 统一走 `IoHandler` + `SingleThreadIoEventLoop` | [Transport](/docs/CS/Framework/Netty/Transport.md?id=iohandler-abstraction) |
| 默认分配器 | `pooled` | `adaptive` | [Memory Pool](/docs/CS/Framework/Netty/memory.md?id=adaptivebytebufallocator) |
| 引用计数 | `ReferenceCountUpdater` | `RefCnt`（三后端单选、奇偶打包） | [ByteBuf](/docs/CS/Framework/Netty/ByteBuf.md?id=reference-counting) |
| `ioRatio` | 默认 50，按 IO 耗时等比例给任务预算 | 默认 100，预算统一受 `maxTaskProcessingQuantumMs` 约束 | [EventLoop](/docs/CS/Framework/Netty/EventLoop.md) |
| 地址解析 | 只能用 `AddressResolverGroup` | 新增 `disableResolver()`，默认解析器经 holder 惰性取 | [Bootstrap](/docs/CS/Framework/Netty/Bootstrap.md?id=resolve) |
| acceptor | `initChild(child)` | 内联进 `channelRead`，`childGroup.register(child)` | [Bootstrap](/docs/CS/Framework/Netty/Bootstrap.md) |
| kqueue | `KQueueEventLoop` | 只有 `KQueueIoHandler` | [Transport](/docs/CS/Framework/Netty/Transport.md) |
| 线程命名 | `nioEventLoopGroup-N-M` | `multiThreadIoEventLoopGroup-N-M` | 本文 Troubleshooting |

迁移只改一处构造：

```java
// 4.1
EventLoopGroup group = new NioEventLoopGroup();
// 4.2
EventLoopGroup group = new MultiThreadIoEventLoopGroup(NioIoHandler.newFactory());
```

`EpollEventLoop` 在 4.2 还留着（`@Deprecated` 兼容壳），所以老代码不会立刻炸；但 kqueue 侧没有对应类，跨平台项目升级时要改全。

## Ecosystem

同一个位置上还站着这些网络层与容器，选型与排障时值得对照：

| 项目 | 与 Netty 的关系 |
| :-- | :-- |
| [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md) | Servlet 容器：有规范约束，请求模型是「一个请求一条线程」，不像 Netty 那样由业务自己定义协议与线程 |
| [Jetty](/docs/CS/Framework/Jetty/Jetty.md) | 同为 NIO 容器，selector 与请求处理同线程的做法与 Netty 的 loop 亲和是同一思路的两种实现 |
| [Undertow](/docs/CS/Framework/Undertow/Undertow.md) | 站在 XNIO 上的非阻塞容器，用 handler 链而不是 pipeline |
| [gRPC](/docs/CS/Framework/gRPC/gRPC.md) | 跑在 Netty 上的 RPC：传输、编解码、流控都由 Netty 提供 |
| [Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md) | 默认 `netty4` 传输，协议编解码叠在 pipeline 上 |
| [RocketMQ](/docs/CS/MQ/RocketMQ/RocketMQ.md) | 自己封了一套 Netty 传输层做 broker / client 通信 |
| [Flink](/docs/CS/Framework/Flink/Flink.md) | RPC 与网络栈基于 Netty，背压靠 credit 机制 |
| [Elasticsearch](/docs/CS/Framework/ES/ES.md) | transport 与 REST 层都用 Netty |

## Source Reading and Debugging

读源码之前先把工程跑起来，比对着断点看注释快得多。

### Build

```shell
git clone git@github.com:netty/netty.git
cd netty
git switch netty-4.2.22.Final        # 本子树基线

./mvnw -pl transport -am -DskipTests package   # 只编 transport 及其依赖
./mvnw -pl example -am -DskipTests package     # 编译示例
```

Windows 上用 `mvnw.cmd`。只想跑一个示例时，`run-example.sh` 会替你拼 classpath：

```shell
./run-example.sh io.netty.example.echo.EchoServer 8007
```

### Debug

- 想跟一次请求，断点打在 `AbstractNioByteChannel.read()` 与 `HeadContext.write()`：前者看读循环怎么退出，后者看 flush 怎么落地。
- 想跟一次 accept，断点在 `ServerBootstrapAcceptor.channelRead()` 与 `SingleThreadIoEventLoop.run()`。
- 系统属性调参一律走 JVM 参数（`-Dio.netty.leakDetection.level=paranoid`），不要改源码里的默认值再编译。

### Testing with EmbeddedChannel

handler 可以脱离 socket 单测：`EmbeddedChannel`（`io.netty.channel.embedded`）在内存里模拟整条 pipeline，`writeInbound` 送入字节，`readInbound` 取解码结果：

```java
EmbeddedChannel channel = new EmbeddedChannel(
        new LengthFieldBasedFrameDecoder(65536, 0, 4, 0, 4),
        new StringDecoder(CharsetUtil.UTF_8));

channel.writeInbound(Unpooled.wrappedBuffer(frameBytes));
String decoded = channel.readInbound();
assertEquals("hello", decoded);
channel.finishAndReleaseAll();     // 断言无残留并释放
```

它是 transport 层的测试替身，不覆盖 selector、真实 socket 选项与 native transport 行为——那部分仍要上真机。

## How to read this subtree

本页讲的是「一次连接的一生」，以及框架在读写之外替应用兜住了什么。18 篇专题按因果顺序排列如下，不按重要性：

装配是起点。[Bootstrap](/docs/CS/Framework/Netty/Bootstrap.md) 把 group、Channel 类型、option、handler 攒成配置，直到 `bind()` / `connect()` 才实例化并注册，所以它是穿过其余组件的那条主线。被它引导起来的是线程模型：[EventLoop](/docs/CS/Framework/Netty/EventLoop.md) 讲一个 loop 怎么独占线程、怎么 select、怎么顺带跑任务，以及 4.2 为什么把 IO 循环抽进 `IoHandler`；`select` / `epoll` 的能力本身记在 [Linux IO 多路复用](/docs/CS/OS/Linux/IO/multiplexing.md)。

同一层还有传输后端：[Transport](/docs/CS/Framework/Netty/Transport.md) 对比 NIO / epoll / kqueue / io_uring 的注册方式、唤醒方式与读写循环，[TPO](/docs/CS/Framework/Netty/TPO.md) 讲 TCP Fast Open 为什么只有 native epoll 拿得到，[ioUring](/docs/CS/Framework/Netty/ioUring.md) 讲 SQ / CQ 共享内存环形队列这套真异步模型。

连接本身被抽象成 [Channel](/docs/CS/Framework/Netty/Channel.md)：注册、读、写、关闭这些动作挂在 `Unsafe` 上，pipeline 只是它持有的一个字段。事件到达后交给 [ChannelHandler](/docs/CS/Framework/Netty/ChannelHandler.md) 组成的链传播——粘包拆包、空闲检测、异常兜底、流量整形都发生在这一层，帧解码的累积与判活机制单列在 [Codec](/docs/CS/Framework/Netty/Codec.md)。

协议是叠在链上的：[Protocol](/docs/CS/Framework/Netty/Protocol.md) 讲 TLS、HTTP/1.1、WebSocket 的 handler 组装与握手，[HTTP2](/docs/CS/Framework/Netty/HTTP2.md) 单列二进制帧层、HPACK、多路复用与流控，[Resolver](/docs/CS/Framework/Netty/Resolver.md) 讲非阻塞 DNS 与缓存，[Limiter](/docs/CS/Framework/Netty/Limiter.md) 讲读写限速与写水位线的相互作用。

数据与内存是另一条线：[ByteBuf](/docs/CS/Framework/Netty/ByteBuf.md) 讲缓冲区的层次、引用计数与派生 buffer，[Memory Pool](/docs/CS/Framework/Netty/memory.md) 讲 `Arena` / `Chunk` / `Subpage`、`Recycler` 与 4.2 的 `AdaptiveByteBufAllocator`。[Future and Promise](/docs/CS/Framework/Netty/Future.md) 是所有异步动作的出口。

支撑件各有一篇：[FastThreadLocal](/docs/CS/Framework/Netty/FastThreadLocal.md)、[MpscLinkedQueue](/docs/CS/Framework/Netty/MpscLinkedQueue.md)、[HashedWheelTimer](/docs/CS/Framework/Netty/HashedWheelTimer.md)。目录级导航见 [Netty 目录索引](/docs/CS/Framework/Netty/README.md)。

带着具体目的进来时，不必按上面的顺序读，直接走这张表：

| 目的 | 起点 |
| :-- | :-- |
| 第一次写一个服务端 | Quick Start → [Bootstrap](/docs/CS/Framework/Netty/Bootstrap.md) → [ChannelHandler](/docs/CS/Framework/Netty/ChannelHandler.md) |
| 线上延迟抖动、吞吐上不去 | Tuning → [EventLoop](/docs/CS/Framework/Netty/EventLoop.md) → [Transport](/docs/CS/Framework/Netty/Transport.md) |
| 内存涨、怀疑泄漏 | [ByteBuf](/docs/CS/Framework/Netty/ByteBuf.md) → [Memory Pool](/docs/CS/Framework/Netty/memory.md) |
| 要接 HTTP/2、WebSocket | [Protocol](/docs/CS/Framework/Netty/Protocol.md) → [HTTP2](/docs/CS/Framework/Netty/HTTP2.md) |
| 要限速、做背压 | [Limiter](/docs/CS/Framework/Netty/Limiter.md) → Tuning 的水位线一节 |
| 从 4.1 升级 | [Version Changes](#version-changes) → [Bootstrap](/docs/CS/Framework/Netty/Bootstrap.md?id=version-changes) |
| 读源码、挂断点 | [Source Reading and Debugging](#source-reading-and-debugging) → [Transport](/docs/CS/Framework/Netty/Transport.md) |

## Links

- [Java NIO](/docs/CS/Java/JDK/IO/NIO.md)
- [Framework 总索引](/docs/CS/Framework/README.md)

## References

1. [Netty Project](https://netty.io/)
2. [Netty User Guide (4.x)](https://netty.io/wiki/user-guide-for-4.x.html)
3. [Netty 4.2.22.Final 源码](https://github.com/netty/netty/tree/netty-4.2.22.Final)
4. [Netty API Reference (4.2)](https://netty.io/4.2/api/index.html)
5. [Netty Thread Model](https://netty.io/wiki/thread-model.html)
6. [Reference Counted Objects](https://netty.io/wiki/reference-counted-objects.html)
