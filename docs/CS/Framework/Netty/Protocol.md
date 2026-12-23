## Introduction

协议支持层是在 [Pipeline](/docs/CS/Framework/Netty/ChannelHandler.md) 上叠加的一组开箱即用 handler：TLS、HTTP/1.1、WebSocket、HTTP/2、HTTP/3。它们不参与 Reactor 线程模型，只做两件事——入站把字节解成协议对象，出站把协议对象编回字节。

本文以本地 `netty-4.2.22.Final` 源码为唯一基线。四个模块各管一段：

| 模块 | 源码路径 | 承载 |
| :--- | :--- | :--- |
| `handler` | `handler/src/main/java/io/netty/handler/ssl/` | `SslHandler`、`SslContext`、`SslEngineType`、ALPN |
| `codec-http` | `codec-http/src/main/java/io/netty/handler/codec/http/` | HTTP/1.1、WebSocket、压缩、Upgrade |
| `codec-http2` | `codec-http2/src/main/java/io/netty/handler/codec/http2/` | HTTP/2 帧、HPACK、多路复用 |
| `codec-http3` | `codec-http3/src/main/java/io/netty/handler/codec/http3/` | HTTP/3 连接与请求流 |

> [!NOTE]
>
> 4.2 把老 `netty-codec` 拆成了 `codec-base` + 若干子协议模块，但 HTTP 相关类的**包路径没变**，仍是 `io.netty.handler.codec.http` / `...http.websocketx`。写代码 import 不受影响；找源码要去 `codec-http/` 而不是 `codec/`。

阅读顺序建议按「分界 → 最底层 → 上层」推进：先看一条典型 pipeline 里密文与明文的分界在哪，再看 TLS 这一层怎么把 record 变成明文，然后看 HTTP/1.1 的编解码与聚合，最后看 WebSocket 与 HTTP/2/3。

## Pipeline Order

协议 handler 的能力全部来自**位置**：位置错了，功能不是变弱而是完全失效。

<div style="text-align: center;">

![一条典型 pipeline：密文与明文的分界在 SslHandler 出口](./img/protocol-pipeline-boundary.svg)

</div>

<p style="text-align: center;">图 1. 密文/明文分界与 handler 顺序：`SslHandler` 之下必须是密文 `ByteBuf`，其上才是明文与协议对象，右侧三条是放错位置的代价。</p>

三条硬规则：

1. **`SslHandler` 必须靠近 Head、在一切协议 codec 之前**。它向下收密文 record、向上吐明文 `ByteBuf`；一旦放到 `HttpServerCodec` 之后，pipeline 里流动的已经是 `HttpObject` 而非 `ByteBuf`，`SslHandler` 拿到手就直接抛类型异常。
2. **`HttpObjectAggregator` 必须在 `HttpServerCodec` 之后**。聚合器处理的是 `HttpObject`，它需要解码器先把字节切成 HTTP 块。
3. **`HttpContentCompressor` 必须在聚合器之后**。压缩要判断「整条响应有多大」，只有 `FullHttpResponse` 才能给出这个答案；放在聚合前只能看到分块内容，无法按 `contentSizeThreshold` 决策。

典型顺序：

```
SslHandler → HttpServerCodec → HttpObjectAggregator → HttpContentCompressor → 业务 handler
```

WebSocket 升级会在这个顺序上做手术（见 [Handshake](/docs/CS/Framework/Netty/Protocol.md?id=handshake)）：移除聚合器与压缩器、在原 codec 位置插入 `wsdecoder` / `wsencoder`，等 101 响应写完才删掉原 HTTP codec。

## TLS

### SslHandler

```java
public class SslHandler extends ByteToMessageDecoder implements ChannelOutboundHandler {
```

一个类同时承担两个方向：入站继承 `ByteToMessageDecoder`（密文 → 明文），出站实现 `ChannelOutboundHandler`（明文 → 密文）。继承解码器基类不是随手选的——TLS 是 record 协议，密文侧必须先攒够一个完整 record 才能 `unwrap`，这正好是 `ByteToMessageDecoder` 的累积能力。

### Inbound

JDK 兼容模式下的入站逻辑：先解析 record 头拿到这一条 record 的长度，不够就等。

```java
    private void decodeJdkCompatible(ChannelHandlerContext ctx, ByteBuf in) throws NotSslRecordException {
        int packetLength = this.packetLength;
        // If we calculated the length of the current SSL record before, use that information.
        if (packetLength > 0) {
            if (in.readableBytes() < packetLength) {
                return;
            }
        } else {
            // Get the packet length and wait until we get a packets worth of data to unwrap.
            final int readableBytes = in.readableBytes();
            if (readableBytes < SslUtils.SSL_RECORD_HEADER_LENGTH) {
                return;
            }
            packetLength = getEncryptedPacketLength(in, in.readerIndex(), true);
            if (packetLength == SslUtils.NOT_ENCRYPTED) {
                // Not an SSL/TLS packet
                NotSslRecordException e = new NotSslRecordException(
                        "not an SSL/TLS record: " + ByteBufUtil.hexDump(in));
                in.skipBytes(in.readableBytes());

                // First fail the handshake promise as we may need to have access to the SSLEngine which may
                // be released because the user will remove the SslHandler in an exceptionCaught(...) implementation.
                setHandshakeFailure(ctx, e);

                throw e;
            }
            if (packetLength == NOT_ENOUGH_DATA) {
                return;
            }
            assert packetLength > 0;
            if (packetLength > readableBytes) {
                // wait until the whole packet can be read
                this.packetLength = packetLength;
                return;
            }
        }

        // Reset the state of this class so we can get the length of the next packet. We assume the entire packet will
        // be consumed by the SSLEngine.
        this.packetLength = 0;
        try {
            final int bytesConsumed = unwrap(ctx, in, packetLength);
            if (bytesConsumed != packetLength && !engine.isInboundDone()) {
                // The JDK equivalent of getEncryptedPacketLength has some optimizations and can behave slightly
                // differently to ours, but this should always be a sign of bad input data.
                throw new NotSslRecordException();
            }
        } catch (Throwable cause) {
            handleUnwrapThrowable(ctx, cause);
        }
    }
```

四个要点：

- **`packetLength` 是跨调用的状态**：record 头解析过一次就记住长度，后续 `channelRead` 只做比较，不重复解析
- **不是 TLS 就立刻失败**：`getEncryptedPacketLength` 返回 `SslUtils.NOT_ENCRYPTED` 时先把输入 `skipBytes` 干净、**先 `setHandshakeFailure(ctx, e)` 再抛异常**——因为用户常在 `exceptionCaught` 里把 `SslHandler` 移除，引擎随之释放，拖到抛异常之后就没有引擎可用了
- **消费不等于整条 record**：`bytesConsumed != packetLength` 且对端还没发完（`!engine.isInboundDone()`）就是坏数据，直接 `NotSslRecordException`
- **另一条分支**：tcnative / conscrypt 走 `decodeNonJdkCompatible`，把全部可读字节一次喂给 `unwrap(ctx, in, in.readableBytes())`，不做 record 头部预解析

### Cumulator Choice

`SslHandler` 是少见的**主动换掉默认 `Cumulator`** 的解码器，在构造链里就做了：

```java
        engineType = SslEngineType.forEngine(engine);
        this.startTls = startTls;
        this.jdkCompatibilityMode = engineType.jdkCompatibilityMode(engine);
        setCumulator(engineType.cumulator);
```

`SslEngineType` 是 `SslHandler` 内部的私有枚举，只有三个常量，构造参数就是 `(wantsDirectBuffer, cumulator)`：

| 枚举值 | 对应引擎 | `wantsDirectBuffer` | `cumulator` | `jdkCompatibilityMode` |
| :--- | :--- | :--- | :--- | :--- |
| `TCNATIVE` | `ReferenceCountedOpenSslEngine`（netty-tcnative / BoringSSL） | `true` | `COMPOSITE_CUMULATOR` | `false` |
| `CONSCRYPT` | `ConscryptAlpnSslEngine`（Google Conscrypt） | `true` | `COMPOSITE_CUMULATOR` | `true` |
| `JDK` | JSSE `SSLEngine` | `false` | `MERGE_CUMULATOR` | `true` |

分派只按实例类型判断，不看 provider：

```java
        static SslEngineType forEngine(SSLEngine engine) {
            return engine instanceof ReferenceCountedOpenSslEngine ? TCNATIVE :
                   engine instanceof ConscryptAlpnSslEngine ? CONSCRYPT : JDK;
        }
```

<div style="text-align: center;">

![三种 SslEngineType 与 cumulator 的对应](./img/protocol-ssl-engine-cumulator.svg)

</div>

<p style="text-align: center;">图 2. 引擎 → `unwrap` 能接受的形状 → 因此必须选哪个 cumulator；箭头表示因果关系，不是调用关系。</p>

为什么 cumulator 必须跟着引擎走：JDK `SSLEngine.unwrap(ByteBuffer, ByteBuffer)` 只吃**单个** `ByteBuffer`，所以密文必须先合并成一块连续内存（`MERGE_CUMULATOR`）；`ReferenceCountedOpenSslEngine` 支持 `unwrap(ByteBuffer[], ByteBuffer[])` 的 gather 形式，可以直接喂多块，于是用 `COMPOSITE_CUMULATOR` 省掉拷贝。上一层怎么攒半包，见 [编解码器体系 - Cumulator](/docs/CS/Framework/Netty/Codec.md?id=cumulator)。

> [!WARNING]
>
> 不要混淆两个名字相近的枚举：`SslEngineType` 是**运行期**、随 `SSLEngine` 实例而定的内部枚举（`SslHandler` 私有）；`SslProvider` 是**构建期**、在 `SslContextBuilder.sslProvider(...)` 指定的公开枚举，取值为 `JDK` / `OPENSSL` / `OPENSSL_REFCNT`。`SslProvider.OPENSSL` 造出的引擎在运行期仍然映射为 `SslEngineType.TCNATIVE`。

### Handshake State Machine

握手由 `SSLEngineResult.HandshakeStatus` 驱动，状态机在 `wrap(...)` 的循环里：

```java
                HandshakeStatus status = result.getHandshakeStatus();
                switch (status) {
                    case FINISHED:
                        // We may be here because we read data and discovered the remote peer initiated a renegotiation
                        // and this write is to complete the new handshake. The user may have previously done a
                        // writeAndFlush which wasn't able to wrap data due to needing the pending handshake, so we
                        // attempt to wrap application data here if any is pending.
                        if (setHandshakeSuccess() && inUnwrap && !pendingUnencryptedWrites.isEmpty()) {
                            wrap(ctx, true);
                        }
                        return false;
                    case NEED_TASK:
                        if (!runDelegatedTasks(inUnwrap)) {
                            // We scheduled a task on the delegatingTaskExecutor, so stop processing as we will
                            // resume once the task completes.
                            break outer;
                        }
                        break;
                    case NEED_UNWRAP:
                        if (inUnwrap || unwrapNonAppData(ctx) <= 0) {
                            // If we asked for a wrap, the engine requested an unwrap, and we are in unwrap there is
                            // no use in trying to call wrap again because we have already attempted (or will after we
                            // return) to feed more data to the engine.
                            return false;
                        }
                        break;
                    case NEED_WRAP:
                        break;
                    case NOT_HANDSHAKING:
                        if (setHandshakeSuccess() && inUnwrap && !pendingUnencryptedWrites.isEmpty()) {
                            wrap(ctx, true);
                        }
                        // Workaround for TLS False Start problem reported at:
                        // https://github.com/netty/netty/issues/1108#issuecomment-14266970
                        if (!inUnwrap) {
                            unwrapNonAppData(ctx);
                        }
                        return true;
                    default:
                        throw new IllegalStateException("Unknown handshake status: " + result.getHandshakeStatus());
                }
```

`NEED_TASK` 是唯一能把工作从 EventLoop 上挪走的分支。TLS 握手里的 RSA / ECDH 这类计算由 `SSLEngine` 以 `Runnable` 形式交出，执行策略取决于 `delegatedTaskExecutor`（注意字段名不是 `delegatingTaskExecutor`），默认值是 `ImmediateExecutor.INSTANCE`：

```java
    private boolean runDelegatedTasks(boolean inUnwrap) {
        if (delegatedTaskExecutor == ImmediateExecutor.INSTANCE || inEventLoop(delegatedTaskExecutor)) {
            // We should run the task directly in the EventExecutor thread and not offload at all. As we are on the
            // EventLoop we can just run all tasks at once.
            for (;;) {
                Runnable task = engine.getDelegatedTask();
                if (task == null) {
                    return true;
                }
                setState(STATE_PROCESS_TASK);
                if (task instanceof AsyncRunnable) {
                    // Let's set the task to processing task before we try to execute it.
                    boolean pending = false;
                    try {
                        AsyncRunnable asyncTask = (AsyncRunnable) task;
                        AsyncTaskCompletionHandler completionHandler = new AsyncTaskCompletionHandler(inUnwrap);
                        asyncTask.run(completionHandler);
                        pending = completionHandler.resumeLater();
                        if (pending) {
                            return false;
                        }
                    } finally {
                        if (!pending) {
                            // The task has completed, lets clear the state. If it is not completed we will clear the
                            // state once it is.
                            clearState(STATE_PROCESS_TASK);
                            directDelegatedTaskCompleted();
                        }
                    }
                } else {
                    try {
                        task.run();
                    } finally {
                        clearState(STATE_PROCESS_TASK);
                        directDelegatedTaskCompleted();
                    }
                }
            }
        } else {
            executeDelegatedTask(inUnwrap);
            return false;
        }
    }
```

三种执行形态：

1. **executor 是 `ImmediateExecutor`、或当前线程已经在该 executor 上**：就地循环取完所有 task 同步执行，返回 `true` 让状态机继续
2. **task 是 `AsyncRunnable`**（主要是 tcnative）：交给引擎自己的线程池跑，`resumeLater()` 返回 `true` 说明任务还没完，于是 `return false`，外层 `break outer` 退出——任务完成后由回调在 EventLoop 上续跑
3. **配了专用 executor 且不在其上**：提交任务后 `return false`，同样跳出循环，避免阻塞 EventLoop

关键含义是：**默认配置下，握手计算全在 EventLoop 线程上同步执行**。大并发握手会把这个线程上所有已建连的 Channel 一起拖住，生产环境应显式传专用 executor。

<div style="text-align: center;">

![握手状态循环与两条退出路径](./img/protocol-handshake-loop.svg)

</div>

<p style="text-align: center;">图 3. 握手状态循环：`NEED_WRAP` / `NEED_TASK`（同步执行完）/ `NEED_UNWRAP`（成功取到数据）回到循环开头，另外三条直接结束本轮；虚线是唯一的回边。</p>

### Handshake Timeout

握手超时是 `SslHandler` 自己的字段，不是 `SslContext` 的配置：

```java
    private volatile long handshakeTimeoutMillis = 10000;
```

`10000` 是**字面量**，没有对应的 `public static final` 常量；改它走 `setHandshakeTimeoutMillis(long)`，`0` 表示不设超时（`checkPositiveOrZero` 校验，负数直接抛）。调度点在 `handshake(...)` 里：

```java
        // Set timeout if necessary.
        final long handshakeTimeoutMillis = this.handshakeTimeoutMillis;
        if (handshakeTimeoutMillis <= 0 || localHandshakePromise.isDone()) {
            return;
        }

        final Future<?> timeoutFuture = ctx.executor().schedule(() -> {
            if (localHandshakePromise.isDone()) {
                return;
            }
            SSLException exception =
                    new SslHandshakeTimeoutException("handshake timed out after " + handshakeTimeoutMillis + "ms");
            try {
                if (localHandshakePromise.tryFailure(exception)) {
                    SslUtils.handleHandshakeFailure(ctx, exception, true);
                }
            } finally {
                releaseAndFailAll(ctx, exception);
            }
        }, handshakeTimeoutMillis, TimeUnit.MILLISECONDS);
```

用 `ctx.executor()`（该 Channel 绑定的 EventLoop）定时，超时后先 `tryFailure` 让 `handshakeFuture` 以失败完成、再 `releaseAndFailAll` 把待写数据全部失败掉；定时任务在握手完成时用 `localHandshakePromise.addListener` 取消。

### Outbound

明文不直接进 `ChannelOutboundBuffer`，而是先缓存在一个按 record 切分的队列里；队列在 `handlerAdded` 时按引擎偏好构造：

```java
        pendingUnencryptedWrites = new SslHandlerCoalescingBufferQueue(channel, 16, engineType.wantsDirectBuffer) {
            @Override
            protected int wrapDataSize() {
                return SslHandler.this.wrapDataSize;
            }
        };
```

三个参数各有含义：初始容量 16、`preferDirect = engineType.wantsDirectBuffer`（JDK 引擎要堆内存，tcnative/conscrypt 要 direct），以及把 `wrapDataSize` 反查回 `SslHandler`——单次 wrap 的明文上限就是 `MAX_PLAINTEXT_LENGTH`（`16 * 1024`）。

flush 时会走这条路径：

```java
    private void wrapAndFlush(ChannelHandlerContext ctx) throws SSLException {
        if (pendingUnencryptedWrites.isEmpty()) {
            // It's important to NOT use a voidPromise here as the user
            // may want to add a ChannelFutureListener to the ChannelPromise later.
            //
            // See https://github.com/netty/netty/issues/3364
            pendingUnencryptedWrites.add(Unpooled.EMPTY_BUFFER, ctx.newPromise());
        }
        if (!handshakePromise.isDone()) {
            setState(STATE_FLUSHED_BEFORE_HANDSHAKE);
        }
        try {
            wrap(ctx, false);
        } finally {
            // We may have written some parts of data before an exception was thrown so ensure we always flush.
            // See https://github.com/netty/netty/issues/3900#issuecomment-172481830
            forceFlush(ctx);
        }
```

三个设计点：

- **队列为空也要塞一个 `EMPTY_BUFFER`**：flush 本身就可能是握手推进的触发点（需要回写 Finished / alert），没有待写数据就什么都不做会让握手停在这里
- **必须用 `ctx.newPromise()` 而不是 voidPromise**：调用方之后可能给这个 promise 挂监听器，用 voidPromise 会静默丢掉通知
- **`forceFlush` 放在 `finally`**：wrap 中途抛异常时，已经产出的部分 record 也要发出去，否则对端会读到半条记录

为什么每次 flush 都要 wrap 成**独立 record**：`SSLEngine.wrap()` 一次产出一个完整 TLS record，写进 `ChannelOutboundBuffer` 的必须是 record 边界对齐的数据，否则对端解析错位。所以出站是「wrap 一条 record、立刻 `ctx.write`」，而不是把明文拼成一个大包。

### Config

| 项 | 位置 | 默认值 |
| :--- | :--- | :--- |
| `handshakeTimeoutMillis` | `SslHandler` 字段（不是 `SslContext`） | `10000`；`0` 表示不设 |
| `startTls` | `SslHandler(SSLEngine, boolean startTls)` | `false`；为 `true` 时首个写请求明文透传，之后才握手 |
| `delegatedTaskExecutor` | `SslHandler(SSLEngine, boolean, Executor)` | `ImmediateExecutor.INSTANCE`（当前 EventLoop） |
| `MAX_PLAINTEXT_LENGTH` | `SslHandler` 私有常量 | `16 * 1024`，单次 wrap 的明文上限 |
| `wrapDataSize` | `SslHandler.setWrapDataSize(int)` | 与 `MAX_PLAINTEXT_LENGTH` 同量级 |
| `closeNotifyFlushTimeoutMillis` | `SslHandler` 字段 | `3000` |
| `closeNotifyReadTimeoutMillis` | `SslHandler` 字段 | `0`（不等待对端 `close_notify`） |
| SNI | `SslContext.newHandler(alloc, peerHost, peerPort)` | 引擎构造期传入，`SslHandler` 里没有 SNI 代码 |

两个异步结果：`handshakeFuture()` 返回 `handshakePromise`，`sslCloseFuture()` 返回 `sslClosePromise`。

### ALPN

应用层协议协商（RFC 7301）让双方在 TLS 握手内就选定上层协议，省掉额外往返。入口是 `ApplicationProtocolConfig`：

```java
    public enum Protocol {
        NONE, NPN, ALPN, NPN_AND_ALPN
    }
```

- 选 `ALPN`（`NPN` 是已废弃的旧方案）；`supportedProtocols` 的**顺序即偏好顺序**
- 通过 `SslContextBuilder.applicationProtocolConfig(...)` 挂到 `SslContext`
- 协商结果从 `SslHandler.applicationProtocol()` 取，本质是引擎的 `getNegotiatedApplicationProtocol()`
- 常用协议名：`h2`、`http/1.1`。**`h2c` 不是 ALPN 名**——它是明文升级 / prior-knowledge 的称谓，见 [HTTP/2 专题 - h2c Upgrade](/docs/CS/Framework/Netty/HTTP2.md?id=h2c-upgrade)

> [!NOTE]
>
> ALPN 能否使用取决于引擎：JDK 9+ 的 JSSE 原生支持，老 JDK（≤8）没有；OpenSSL 系看 `OpenSsl.isAlpnSupported()`。因此「服务端配了 ALPN 但客户端拿不到 `h2`」时，先确认引擎而不是先怀疑配置。

### Close and Half-Close

TCP 的 `close()` 与 TLS 的 `close_notify` 是两件独立的事：

- `Channel.close()` 走 `SslHandler.close(ctx, promise)` → 先 `closeOutbound()`（发 `close_notify` 并 flush），再按两个超时决定何时真正关 TCP
- `closeOutbound()` **只发 `close_notify`、不关 Channel**，用于「优雅结束 TLS 但保留连接」
- `closeNotifyFlushTimeoutMillis`（默认 3000ms）：`close_notify` 没在时限内发完就强制关 TCP
- `closeNotifyReadTimeoutMillis`（默认 0 = 不等待）：大于 0 时才等对端的 `close_notify` 到齐再关
- `sslCloseFuture()` 在不做 TLS 关闭时可能永远不完成——它只在 SSL 层真正关闭后完成

> 只想结束 TLS 会话（发 `close_notify`）用 `closeOutbound()`；想彻底断开连接用 `Channel.close()`。混用会造成「以为发了告警、其实连接还开着」或「对端还没读完就被 TCP 掐断」。

### Session Resumption

握手是 TLS 最大的成本项（TLS 1.2 完整握手 2-RTT，TLS 1.3 1-RTT），复用能把后续连接降到 0-RTT / 1-RTT：

- **会话缓存**：`SslContextBuilder.sessionCacheSize(long)` / `sessionTimeout(long)` 把容量与超时交给底层 `SSLContext` / `SSL_CTX`
- **会话票据**：OpenSSL 系引擎支持无状态复用，服务端不存会话、把状态加密进票据
- **OCSP Stapling**：`SslContextBuilder.enableOcsp(boolean)`，服务端在握手时附带 OCSP 响应，客户端免做吊销查询

4.2 在 `SslHandler` 构造链里引入了一个 `ResumptionController` 参数，把「是否允许恢复、恢复到什么程度」从引擎细节里抽出来统一控制——多引擎混用时，恢复策略不必每种引擎各写一套。

### Cost

- **握手**：非对称运算以 `Runnable` 形式从 `engine.getDelegatedTask()` 返回，默认在 EventLoop 上同步执行。一次握手的几毫秒会拖慢同线程上所有 Channel，**握手风暴是 EventLoop 停顿的常见来源**
- **稳态**：每个 record 一次 `wrap` / `unwrap`，对称加密有 AES-NI 加速，主要成本是**缓冲区拷贝**——JDK 引擎走堆内存且至少一个 packet buffer（约 16KB），堆↔直接内存各多一次拷贝；tcnative 用直接内存 + 多 buffer gather 可以直接消掉这部分
- **内存**：`SslHandler` 的累积区（record 级）+ 上层 codec 的累积区（消息级）是两层各自独立的缓冲，容量都要按记录/帧的最大尺寸估

## HTTP/1.1

### HttpServerCodec

```java
public final class HttpServerCodec extends CombinedChannelDuplexHandler<HttpRequestDecoder, HttpResponseEncoder>
```

`CombinedChannelDuplexHandler` 把一对编解码器合并成一个 handler，只占 pipeline 一个位置；内部 init 的是它的两个私有子类 `HttpServerRequestDecoder`（`extends HttpRequestDecoder`）与 `HttpServerResponseEncoder`（`extends HttpResponseEncoder`）。

4.2 推荐用 `HttpDecoderConfig` 构造：

```java
    public HttpServerCodec(HttpDecoderConfig config, int maxPipelineDepth) {
        this.maxPipelineDepth = ObjectUtil.checkPositive(maxPipelineDepth, "maxPipelineDepth");
        init(new HttpServerRequestDecoder(config), new HttpServerResponseEncoder());
    }
```

老的 `(int maxInitialLineLength, int maxHeaderSize, int maxChunkSize, ...)` 系列构造器在 4.2.22 里共 **8 处** `@Deprecated` 标注——因为它们允许把 `validateHeaders` 传成 `false`，而这正是响应拆分（CWE-113）的入口。新增配置项一律往 `HttpDecoderConfig` 里加，构造器不再膨胀。

### Defaults

默认值都定义在 `HttpObjectDecoder`，`HttpServerCodec` 用静态导入引用：

| 常量 | 值 | 含义 |
| :--- | :--- | :--- |
| `DEFAULT_MAX_INITIAL_LINE_LENGTH` | `4096` | 起始行上限 |
| `DEFAULT_MAX_HEADER_SIZE` | `8192` | 头部总大小上限 |
| `DEFAULT_MAX_CHUNK_SIZE` | `8192` | 单个 chunk 上限 |
| `DEFAULT_CHUNKED_SUPPORTED` | `true` | 支持 `Transfer-Encoding: chunked` |
| `DEFAULT_ALLOW_PARTIAL_CHUNKS` | `true` | 允许 chunk 跨读边界 |
| `DEFAULT_VALIDATE_HEADERS` | `true` | 头部校验（默认开启） |
| `DEFAULT_INITIAL_BUFFER_SIZE` | `128` | 起始行解析的初始缓冲 |
| `DEFAULT_ALLOW_DUPLICATE_CONTENT_LENGTHS` | `false` | 拒绝重复 `Content-Length` |
| `DEFAULT_STRICT_LINE_PARSING` | 系统属性 `io.netty.handler.codec.http.defaultStrictLineParsing`，默认 `true` | 严格按 RFC 7230 解析行结束符 |
| `RFC9112_TRANSFER_ENCODING` | 系统属性 `io.netty.handler.codec.http.rfc9112TransferEncoding`，默认 `true` | 按 RFC 9112 处理 `Transfer-Encoding` |

后两条是兼容老对端的逃生口：只有在明确知道对面是不合规客户端时才考虑关掉，正常部署不应改动。

### Pipelining Depth

4.2 的 `HttpServerCodec` 多了一层 in-flight 请求深度保护。解码结果里每出现一个 `HttpRequest` 就记一次方法，超出上限就整体丢弃：

```java
            for (int i = oldSize; i < size; i++) {
                Object obj = out.get(i);
                if (obj instanceof HttpRequest) {
                    if (!enqueueMethod(((HttpRequest) obj).method())) {
                        // We hit the limit, let's discard everything and release everything and also ensure
                        // we close the connection once the first response is written back.
                        mustCloseAfterResponse = true;
                        discard = true;
                        ReferenceCountUtil.release(obj);
                        while (++i < size) {
                            ReferenceCountUtil.release(out.get(i));
                        }
                        out.clear();
                        throw new IllegalStateException("maxPipelineDepth exceeded: " + maxPipelineDepth);
                    }
                }
            }
```

`maxPipelineDepth` 默认 `128`（`DEFAULT_MAX_PIPELINE_DEPTH`，包私有常量，外部只能走构造器传）。

方法记录本身是零分配的：每个请求的方法压成 2 bit 标志塞进 `long methodQueue`（`Long.SIZE / 2 = 32` 个槽位），超过 32 个才退化成 `ArrayDeque<Byte>`：

```java
        final byte flag;
        if (HttpMethod.HEAD.equals(method)) {
            flag = METHOD_FLAG_HEAD;
        } else if (HttpMethod.CONNECT.equals(method)) {
            flag = METHOD_FLAG_CONNECT;
        } else {
            flag = METHOD_FLAG_OTHER;
        }
```

```java
            if (methodQueueSize < INLINE_QUEUE_CAPACITY) {
                methodQueue |= (long) flag << (methodQueueSize << 1);
```

记 HEAD / CONNECT 不是为了统计，而是为了正确判断响应是否「内容恒空」：HEAD 的响应没有 body，CONNECT 成功后的响应要剥掉 `Transfer-Encoding` 头。

超限之后的收尾是成套的：`discard = true`（后续字节直接 `skipBytes`）、释放本轮全部产物、抛 `IllegalStateException`，并置 `mustCloseAfterResponse` 让 encoder 在写完下一个 `LastHttpContent` 后关连接——**不立刻 close**，因为还有一条响应要发出去。

同一层还挡了请求走私：`handleTransferEncodingChunkedWithContentLength` 被重写为「遇到同时带 `Transfer-Encoding: chunked` 与 `Content-Length` 的消息就置 `mustCloseAfterResponse`」，两种长度语义并存的请求处理完后必须断开连接。

### HttpObjectEncoder

出站基类，`HttpRequestEncoder` / `HttpResponseEncoder` 都是它的子类。它是 `MessageToMessageEncoder<Object>`，所以编码结果是**一组 `ByteBuf`**（起始行、头、内容体可能分开），由基类的 `PromiseCombiner` 逻辑合成一个 promise。

状态机只有四态：

```java
    private static final int ST_INIT = 0;
    private static final int ST_CONTENT_NON_CHUNK = 1;
    private static final int ST_CONTENT_CHUNK = 2;
    private static final int ST_CONTENT_ALWAYS_EMPTY = 3;
```

状态机兼作协议正确性检查：`state != ST_INIT` 时再收到 `HttpMessage` 会走 `throwUnexpectedMessageTypeEx`，即「上一条响应还没写完又来一条」会在编码侧被立刻发现，而不是写出一串让对端解析错位的字节。

两个性能优化：

1. **头部大小预测器**。用指数加权平均（`HEADERS_WEIGHT_NEW = 1/5f`）预测下一次要分配的 buffer 大小，避免每次从默认容量开始扩容：

   ```java
   headersEncodedSizeAccumulator = HEADERS_WEIGHT_NEW * padSizeForAccumulation(buf.readableBytes()) +
           HEADERS_WEIGHT_HISTORICAL * headersEncodedSizeAccumulator;
   ```

2. **小内容内联**。`FullHttpMessage` 且非 chunked 时，内容体小于「头部预估的 1/8 与 `COPY_CONTENT_THRESHOLD`（128）取大」就拷进同一个 buffer，一次分配搞定「头 + 内容」：

   ```java
                                           state == ST_CONTENT_NON_CHUNK &&
                                           // try embed the content if less or equals than
                                           // the biggest of ~12.5% of the header estimated size and COPY_DATA_THRESHOLD:
                                           // it limits a wrong estimation to waste too much memory
                                           content.readableBytes() <=
                                           Math.max(COPY_CONTENT_THRESHOLD, ((int) headersEncodedSizeAccumulator) / 8);
   ```

   阈值取「头部预估的 1/8」是为了让预测偏差带来的浪费有上界。

### HttpObjectAggregator

```java
    public HttpObjectAggregator(int maxContentLength) {
        this(maxContentLength, true);
    }
```

单参构造的第二个参数是 `true`，这一点值得记牢：**`closeOnExpectationFailed` 默认为 `true`**，即带 `Expect` 的请求一旦被拒（417，或 100-continue 且长度超限的 413）就关闭连接。

源码 javadoc 直接写了为什么不能设 `false`：连接保持打开意味着后续到达的内容会被当成**下一个请求**解析——这正是请求走私的形状；只有在「链路上每个客户端都可信且被拒后绝不再发内容」时才可以关掉。

4.2 还有两处细化：

```java
    protected Object newContinueResponse(HttpMessage start, int maxContentLength, ChannelPipeline pipeline) {
        Object response = continueResponse(start, maxContentLength, pipeline);
        // we're going to respond based on the request expectation so there's no
        // need to propagate the expectation further.
        if (response != null) {
            start.headers().remove(EXPECT);
        }
        return response;
    }
```

- **回复了就摘掉 `Expect` 头**：已经由聚合器自己应答，不必再让下游 handler 看到这个头
- **`closeAfterContinueResponse` / `ignoreContentAfterContinueResponse` 两个钩子**：前者决定要不要关连接（`closeOnExpectationFailed && 后者`），后者按响应码是否 4xx 判断「后续内容是否该丢弃」

> [!WARNING]
>
> `HttpObjectAggregator` **没有无参构造、也没有默认 `maxContentLength`**，必须显式传。`maxContentLength` 是内存上界而非业务上界：聚合用 `CompositeByteBuf`，超限之前不会拒绝，所以按**峰值**而不是平均值设。

### Compression and Upgrade

`HttpContentCompressor` 在 4.2 支持 `CompressionOptions` 组合与 `contentSizeThreshold`（小于阈值的响应不压缩，省 CPU）。默认算法集合在类初始化时按可用性装配：

```java
    static {
        List<CompressionOptions> options = new ArrayList<>(5);
        options.add(StandardCompressionOptions.gzip());
        options.add(StandardCompressionOptions.deflate());
        options.add(StandardCompressionOptions.snappy());
        if (Brotli.isAvailable()) {
            options.add(StandardCompressionOptions.brotli());
        }
        if (Zstd.isAvailable()) {
            options.add(StandardCompressionOptions.zstd());
        }
        DEFAULT_COMPRESSION_OPTIONS = options.toArray(new CompressionOptions[0]);
    }
```

gzip / deflate / snappy 恒在；brotli、zstd 取决于类路径上是否有对应 native 库——所以「同一份代码在不同环境支持不同编码」是正常现象。

升级路径：

```java
public class HttpServerUpgradeHandler extends HttpObjectAggregator {
```

它**本身就是一个聚合器**（升级请求必须完整才能判断），内部有三个接口 `SourceCodec` / `UpgradeCodec` / `UpgradeCodecFactory`，握手成功时 fire `UpgradeEvent`。`HttpServerCodec` 实现 `SourceCodec`，其 `upgradeFrom(ctx)` 就是从 pipeline 移除自己，把位置让给新协议的 codec。

## WebSocket

### Handlers

服务端入口只有一个 handler：`WebSocketServerProtocolHandler`。它在 `handlerAdded` 时**在自己前面**插入握手处理器与 UTF-8 校验器：

```java
    public void handlerAdded(ChannelHandlerContext ctx) {
        ChannelPipeline cp = ctx.pipeline();
        if (cp.get(WebSocketServerProtocolHandshakeHandler.class) == null) {
            // Add the WebSocketHandshakeHandler before this one.
            cp.addBefore(ctx.name(), WebSocketServerProtocolHandshakeHandler.class.getName(),
                    new WebSocketServerProtocolHandshakeHandler(serverConfig));
        }
        if (serverConfig.decoderConfig().withUTF8Validator() && cp.get(Utf8FrameValidator.class) == null) {
            // Add the UFT8 checking before this one.
            cp.addBefore(ctx.name(), Utf8FrameValidator.class.getName(),
                    new Utf8FrameValidator(serverConfig.decoderConfig().closeOnProtocolViolation()));
        }
    }
```

两处 `cp.get(...) == null` 判断保证重复添加不会插出两个；UTF-8 校验器受 `withUTF8Validator()` 控制，是否「违规即关」由 `closeOnProtocolViolation()` 决定（默认 `false`，即只丢帧不断连）。

### Config

`WebSocketServerProtocolConfig` 走 builder，默认值来自 `newBuilder()`：

```java
    public static Builder newBuilder() {
        return new Builder("/", null, false, DEFAULT_HANDSHAKE_TIMEOUT_MILLIS,
            DEFAULT_FORCE_CLOSE_TIMEOUT_MILLIS, true, WebSocketCloseStatus.NORMAL_CLOSURE, true,
            WebSocketDecoderConfig.DEFAULT, Collections.<String>emptySet());
    }
```

| 配置项 | 默认值 |
| :--- | :--- |
| `websocketPath` | `"/"` |
| `subprotocols` | `null`（不协商子协议） |
| `checkStartsWith` | `false`（路径必须完全匹配） |
| `handshakeTimeoutMillis` | `10000` |
| `forceCloseTimeoutMillis` | `10000` |
| `handleCloseFrames` | `true`（框架自己处理 close 帧） |
| `sendCloseFrame` | `WebSocketCloseStatus.NORMAL_CLOSURE` |
| `dropPongFrames` | `true` |
| `decoderConfig` | `WebSocketDecoderConfig.DEFAULT` |
| `allowedOrigins` | 空集合（不校验 Origin） |

`newBuilder()` 的最后一个参数 `Collections.<String>emptySet()` 对应 4.2 新增的 `allowedOrigins`——**空集合表示不校验**，填了就要求每个 `Origin` / `Sec-WebSocket-Origin` 值都在白名单里。

帧级参数不在顶层，而是 handler 的转发方法，实际落在解码器配置上：

```java
    static final WebSocketDecoderConfig DEFAULT =
        new WebSocketDecoderConfig(65536, true, false, false, true, true);
```

即 `maxFramePayloadLength = 65536`、`expectMaskedFrames = true`、`allowMaskMismatch = false`、`allowExtensions = false`、`closeOnProtocolViolation = false`、`withUTF8Validator = true`。

> [!NOTE]
>
> `WebSocketDecoderConfig.DEFAULT`、`DEFAULT_HANDSHAKE_TIMEOUT_MILLIS`、`DEFAULT_FORCE_CLOSE_TIMEOUT_MILLIS` 都是**包私有**的 `static final`，外部代码引用不到，只能通过 builder 或直接构造配置对象来设置。

### Handshake

握手处理器收到请求后做四件事：判路径、判 Origin、解析 handshaker、先改 pipeline 再发握手响应。

```java
                    WebSocketServerProtocolHandler.setHandshaker(ctx.channel(), handshaker);
                    ctx.pipeline().remove(this);

                    // The write via the removed handler's ctx still starts at this handler's former position.
                    final ChannelFuture handshakeFuture = handshaker.handshake(ctx, req);
```

**顺序不能反**：先 `setHandshaker` 再 `remove(this)` 再发握手，是为了避免「握手响应还没写、后续 WebSocket 字节已经到达这个 handler」的竞态（源码注释引 issue 9471）。而 `ctx` 虽然已从 pipeline 移除，写操作仍然从它**原来的位置**向后传播——这正是注释那句话的含义。

Origin 校验发生在任何升级响应写出之前：

```java
        return areOriginsAllowed(req, HttpHeaderNames.ORIGIN, allowedOrigins) &&
                areOriginsAllowed(req, HttpHeaderNames.SEC_WEBSOCKET_ORIGIN, allowedOrigins);
```

两条都要满足：`Sec-WebSocket-Origin` 是老版 hybi-07/08 协议里 `Origin` 的替代名，浏览器的不同版本发其中一个。没有任何 Origin 头说明不是浏览器发起的，视为允许。

真正的 pipeline 替换在 `WebSocketServerHandshaker.handshake0(...)`：

```java
        FullHttpResponse response = newHandshakeResponse(req, responseHeaders);
        ChannelPipeline p = channel.pipeline();
        if (p.get(HttpObjectAggregator.class) != null) {
            p.remove(HttpObjectAggregator.class);
        }
        if (p.get(HttpContentCompressor.class) != null) {
            p.remove(HttpContentCompressor.class);
        }
        ChannelHandlerContext ctx = p.context(HttpRequestDecoder.class);
        final String encoderName;
        if (ctx == null) {
            // this means the user use an HttpServerCodec
            ctx = p.context(HttpServerCodec.class);
            if (ctx == null) {
                promise.setFailure(
                        new IllegalStateException("No HttpDecoder and no HttpServerCodec in the pipeline"));
                response.release();
                return promise;
            }
            p.addBefore(ctx.name(), "wsencoder", newWebSocketEncoder());
            p.addBefore(ctx.name(), "wsdecoder", newWebsocketDecoder());
            encoderName = ctx.name();
        } else {
            p.replace(ctx.name(), "wsdecoder", newWebsocketDecoder());

            encoderName = p.context(HttpResponseEncoder.class).name();
            p.addBefore(encoderName, "wsencoder", newWebSocketEncoder());
        }
```

<div style="text-align: center;">

![WebSocket 升级时的 pipeline 替换序列](./img/protocol-ws-upgrade.svg)

</div>

<p style="text-align: center;">图 4. 升级序列：移除聚合器与压缩器 → 插入 wsencoder / wsdecoder → 写完 101 后删除原 HTTP codec；右列是四处容易读漏的边界。</p>

四处边界：

- **先移除聚合器与压缩器**：它们处理的是 HTTP 对象，留着会在 WebSocket 帧到达时抛类型异常
- **`p.context(HttpRequestDecoder.class)` 先找独立解码器，找不到才找 `HttpServerCodec`**：`HttpServerCodec` 是 `CombinedChannelDuplexHandler`，pipeline 里的 ctx 属于它自己，按内部类查是查不到的
- **两个都找不到不是静默失败**：`promise.setFailure(...)` + `response.release()`，避免刚构造的 101 响应泄漏
- **写完 101 才删原 encoder**（`p1.remove(encoderName)`）：提前删掉会让 101 响应发不出去

握手超时：

```java
        final Future<?> timeoutFuture = ctx.executor().schedule(new Runnable() {
            @Override
            public void run() {
                if (!localHandshakePromise.isDone() &&
                    localHandshakePromise.tryFailure(new WebSocketServerHandshakeException("handshake timed out"))) {
                    ctx.flush()
                       .fireUserEventTriggered(ServerHandshakeStateEvent.HANDSHAKE_TIMEOUT)
                       .close();
                }
            }
        }, handshakeTimeoutMillis, TimeUnit.MILLISECONDS);
```

注意是 `close()` 而不是发 close 帧：此时握手还没完成，对端仍在 HTTP 语义下，发 WebSocket 关闭帧没有意义。`forceCloseTimeoutMillis` 用在另一处——正常关闭流程里发完 close 帧后起一个兜底强制关闭，防对端不回帧导致连接悬挂。

### Frames

六种帧类型都 `extends WebSocketFrame`（`WebSocketFrame` 本身 `extends DefaultByteBufHolder`）：`TextWebSocketFrame`、`BinaryWebSocketFrame`、`PingWebSocketFrame`、`PongWebSocketFrame`、`CloseWebSocketFrame`、`ContinuationWebSocketFrame`。

分片合法性由 `WebSocket08FrameDecoder` 的 `fragmentedFramesCount` 维护，违规一律走 `protocolViolation(...)`：

- **控制帧禁止分片**：`if (!frameFinalFlag) { protocolViolation(ctx, in, "fragmented control frame"); }`
- **控制帧载荷 ≤ 125 字节**：超过即 `"control frame with payload length > 125 octets"`
- **孤立 CONT 帧违规**：`fragmentedFramesCount == 0` 时收到 `OPCODE_CONT` 报 `"received continuation data frame outside fragmented message"`
- **分片未结束又收到新数据帧违规**：`fragmentedFramesCount != 0` 且 `frameOpcode != OPCODE_CONT`
- **长度必须用最短编码**：`"invalid data frame length (not using minimal length encoding)"`
- **RSV 位非 0 且没协商扩展**：`"RSV != 0 and no extension negotiated, RSV:" + frameRsv`
- **掩码不符**：服务端要求掩码，`"received a frame that is not masked as expected"`

需要把分片拼回完整消息，加 `WebSocketFrameAggregator`；不做聚合时，业务侧必须自己按 `frameFinalFlag` 判断消息结束。

## HTTP/2 and HTTP/3

`codec-http2` 的核心类：

- `Http2FrameCodec`：HTTP/2 帧与 `Http2StreamFrame` 对象互转
- `Http2MultiplexHandler`：把一条连接的多路复用流映射成多个子 `Channel`
- `Http2ConnectionHandler`：连接级状态机（帧读写、流控、SETTINGS 协商）的基类
- `CleartextHttp2ServerUpgradeHandler`：h2c 升级（基于 HTTP/1.1 Upgrade）

帧层、HPACK、流控与 h2c 升级细节见 [HTTP/2 专题](/docs/CS/Framework/Netty/HTTP2.md)。

`codec-http3` 的服务端入口是 `Http3ServerConnectionHandler`，配套类按职责分组：

| 组 | 类 |
| :--- | :--- |
| 连接级 | `Http3ConnectionHandler` / `Http3ClientConnectionHandler` / `Http3ControlStreamInboundHandler` / `Http3ControlStreamOutboundHandler` |
| 编码 | `Http3FrameCodec` / `Http3FrameToHttpObjectCodec` / `Http3HeadersSink` |
| 请求流 | `Http3RequestStreamInitializer` / `Http3RequestStreamValidationHandler` / `Http3RequestStreamEncodeStateValidator` / `Http3RequestStreamDecodeStateValidator` |
| 推流 | `Http3PushStreamServerInitializer` / `Http3ServerPushStreamManager` / `Http3PushStreamServerValidationHandler` |

> [!NOTE]
>
> 常见误记：**没有 `Http3RequestStreamCodec` 这个类**。只有 `Http3RequestStreamCodecState`——它是一个**接口**（带内置 `NO_STATE` 实现），用于跟踪该流是否已 `started()` / `receivedFinalHeaders()` / `terminated()`。请求流编解码由 `Http3FrameCodec` + `Http3FrameToHttpObjectCodec` + 若干 `*ValidationHandler` 组合完成。
>
> 另外 `codec-http3` 整包在 4.2.22 中**没有任何一个类标注 `@UnstableApi`**（全包 grep 为 0）——这不等于 API 已冻结，只是 Netty 没给这些类打该注解。

## Pitfalls

- **`SslHandler` 放到 codec 之后**：它只处理 `ByteBuf`，拿到 `HttpObject` 会直接抛类型异常；这条错误在压测前很难暴露，因为明文链路一切正常
- **握手计算默认跑在 EventLoop 上**：`delegatedTaskExecutor` 默认 `ImmediateExecutor`，握手风暴会拖慢同线程上所有连接；要么传专用 executor，要么在接入层卸载
- **`handshakeFuture()` 完成不代表连接可用**：还要看 `SslHandshakeCompletionEvent`；`channelActive` 只表示 TCP 通了
- **`closeOutbound()` 不等于 `close()`**：前者只发 `close_notify` 保留连接，后者才是断 TCP；`sslCloseFuture()` 在没做 TLS 关闭时可能永不完成
- **`HttpObjectAggregator` 必须显式传 `maxContentLength`**：没有默认值；且要按峰值设，聚合用 `CompositeByteBuf`，超限前不拒绝
- **`closeOnExpectationFailed = false` 是危险配置**：被拒请求的后续内容会被当成新请求解析，正是请求走私的形状；源码 javadoc 明确要求「只有可信客户端才这么设」
- **pipelining 超限不是断开而是丢弃**：`maxPipelineDepth` 触发后本轮产物全被释放、`discard = true`，并等第一条响应写完才关连接；监控上表现为 `IllegalStateException` 而不是连接错误
- **WebSocket 升级必须「先改 pipeline 再发 101」**：顺序反了会丢早期帧；同时 101 响应要等原 encoder 移除得足够晚才发得出去
- **`allowedOrigins` 默认不校验**：空集合等于任意 Origin 都放行，生产上跨域风险全靠这一项
- **帧级参数在解码器配置里，不在顶层 builder**：`maxFramePayloadLength` 等要通过 `decoderConfig(...)` 设

## Links

- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [编解码器体系](/docs/CS/Framework/Netty/Codec.md)
- [ChannelHandler 与 Pipeline](/docs/CS/Framework/Netty/ChannelHandler.md)
- [HTTP/2 专题](/docs/CS/Framework/Netty/HTTP2.md)
- [HTTP 协议](/docs/CS/CN/HTTP/HTTP.md)
- [TCP](/docs/CS/CN/TCP/TCP.md)

## References

1. [Netty 4.2 Javadoc - SslHandler](https://netty.io/4.2/api/io/netty/handler/ssl/SslHandler.html)
2. [Netty 4.2 Javadoc - HttpServerCodec](https://netty.io/4.2/api/io/netty/handler/codec/http/HttpServerCodec.html)
3. [Netty 4.2 Javadoc - WebSocketServerProtocolHandler](https://netty.io/4.2/api/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandler.html)
4. [RFC 6455 - The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455)
5. [RFC 9113 - HTTP/2](https://datatracker.ietf.org/doc/html/rfc9113)
