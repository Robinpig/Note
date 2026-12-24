## Introduction

HTTP/2（RFC 9113）是二进制分帧、多路复用的协议：一条 TCP 连接上并发承载多条 stream，头部用 HPACK 压缩，流量按连接和按 stream 两级做窗口控制。Netty 的实现全在 `codec-http2` 模块，包名 `io.netty.handler.codec.http2`，HPACK 的静态表、动态表、Huffman 编解码也在同一个包里。

接入方式有两种，差别很大：

- **`Http2FrameCodec` + `Http2MultiplexHandler`**：帧对象进出，每条 stream 映射成一个**子 Channel**，业务 handler 装在子 Channel 上。这是 4.x 的推荐形态
- **`Http2ConnectionHandler` 族直接使用**：自己实现 `Http2FrameListener`，在连接级回调里处理帧，不建子 Channel

先讲清「谁管连接、谁管流」，再看参数与坑。

## Three Layers

<div style="text-align: center;">

![连接级两层 + 流级一层](./img/http2-layers.svg)

</div>

<p style="text-align: center;">图 1. 三层分工：上面两层都在连接 channel 的 pipeline 里，只有最下面那层是每流一份；写数据必须落到具体 stream channel。</p>

| 层 | 实例数 | 职责 |
| :--- | :--- | :--- |
| `Http2FrameCodec` | 每连接 1 个 | 连接前言、SETTINGS 握手、PING/GOAWAY、stream id 分配、帧编解码 |
| `Http2MultiplexHandler` | 每连接 1 个 | 按 stream id 建/拆子 Channel，把帧转给它 |
| stream channel | 每流 1 个 | 装业务 handler，收发 `Http2HeadersFrame` / `Http2DataFrame` |

`Http2FrameCodec` 本身**继承自 `Http2ConnectionHandler`**，所以它同时是「连接状态机」和「帧编解码器」；`Http2MultiplexHandler` 是个普通 `ChannelDuplexHandler`，靠监听 stream 的激活/关闭事件来建拆子 Channel。

## Frames

Netty 把每种帧映射成一个 `Http2Frame` 子类型，业务只和这些对象打交道：

| 帧类型 | Netty 对象 | 常见方向 |
| :--- | :--- | :--- |
| HEADERS | `Http2HeadersFrame` | 双向（请求 / 响应头） |
| DATA | `Http2DataFrame` | 双向（body） |
| SETTINGS | `Http2SettingsFrame` / `Http2SettingsAckFrame` | 双向 |
| WINDOW_UPDATE | `Http2WindowUpdateFrame` | 双向（流控） |
| RST_STREAM | `Http2ResetFrame` | 双向（中止流） |
| PING | `Http2PingFrame` | 双向（保活 / RTT） |
| GOAWAY | `Http2GoAwayFrame` | 双向（优雅关闭连接） |
| PUSH_PROMISE | `Http2PushPromiseFrame` | 服务端 → 客户端 |
| PRIORITY | `Http2PriorityFrame` | 已废弃语义，仍可收 |
| 其他 | `Http2UnknownFrame` | 未识别的类型码透传 |

几个常量钉住协议边界：`CONNECTION_STREAM_ID = 0`（连接级操作走这条伪流）、`HTTP_UPGRADE_STREAM_ID = 1`（h2c 升级时占用的流号）、`FRAME_HEADER_LENGTH = 9`、`PING_FRAME_PAYLOAD_LENGTH = 8`、`MAX_PADDING = 256`。

## The Codec Chain

`Http2FrameCodecBuilder.build()` 展示了 4.2 里编解码器的**洋葱结构**：

```java
    public Http2FrameCodec build() {
        Http2FrameWriter frameWriter = this.frameWriter;
        if (frameWriter != null) {
            // This is to support our tests and will never be executed by the user as frameWriter(...)
            // is package-private.
            DefaultHttp2Connection connection = new DefaultHttp2Connection(isServer(), maxReservedStreams());
            Long maxHeaderListSize = initialSettings().maxHeaderListSize();
            Http2FrameReader frameReader = new DefaultHttp2FrameReader(maxHeaderListSize == null ?
                    new DefaultHttp2HeadersDecoder(isValidateHeaders()) :
                    new DefaultHttp2HeadersDecoder(isValidateHeaders(), maxHeaderListSize),
                    decoderEnforceMaxSmallContinuationFrames());

            if (frameLogger() != null) {
                frameWriter = new Http2OutboundFrameLogger(frameWriter, frameLogger());
                frameReader = new Http2InboundFrameLogger(frameReader, frameLogger());
            }
            Http2ConnectionEncoder encoder = new DefaultHttp2ConnectionEncoder(connection, frameWriter);
            if (encoderEnforceMaxConcurrentStreams()) {
                encoder = new StreamBufferingEncoder(encoder);
            }
            Http2ConnectionDecoder decoder = new DefaultHttp2ConnectionDecoder(connection, encoder, frameReader,
                    promisedRequestVerifier(), isAutoAckSettingsFrame(), isAutoAckPingFrame(), isValidateHeaders(),
                    isValidateRequiredPseudoHeaders());
            int maxConsecutiveEmptyDataFrames = decoderEnforceMaxConsecutiveEmptyDataFrames();
            if (maxConsecutiveEmptyDataFrames > 0) {
                decoder = new Http2EmptyDataFrameConnectionDecoder(decoder, maxConsecutiveEmptyDataFrames);
            }
            return build(decoder, encoder, initialSettings());
        }
        return super.build();
    }
```

逐层读：

- **`DefaultHttp2Connection`** 是连接状态：stream 表、stream id、SETTINGS 当前值都在这里
- **`StreamBufferingEncoder` 默认不装**（`encoderEnforceMaxConcurrentStreams()` 未设置时返回 `false`）。装了的语义是「超出对端 max concurrent streams 的请求先排队，等流释放再发」，不装则直接失败
- **`Http2EmptyDataFrameConnectionDecoder` 默认装**（`maxConsecutiveEmptyFrames = 2`）。空 DATA 帧（无 END_STREAM）连续超过 2 个就关连接——这是防帧洪泛的
- **`Http2FrameLogger`** 两头都包，抓帧调试时用它；生产别开
- **`MaxRst` 防护**在 `build(decoder, encoder, settings)` 那层继续包，见下文

## Settings and Defaults

`Http2Settings.defaultSettings()` 是握手时第一帧 SETTINGS 的内容：

```java
    public static Http2Settings defaultSettings() {
        return new Http2Settings().maxHeaderListSize(DEFAULT_HEADER_LIST_SIZE)
                .maxConcurrentStreams(DEFAULT_MAX_CONCURRENT_STREAMS);
    }
```

| 常量 | 值 | 含义 |
| :--- | :--- | :--- |
| `DEFAULT_HEADER_LIST_SIZE` | `8192` | 头部字段总长上限（字节） |
| `DEFAULT_MAX_CONCURRENT_STREAMS` | `100`（= `SMALLEST_MAX_CONCURRENT_STREAMS`） | 同时活跃流上限 |
| `DEFAULT_MAX_RESERVED_STREAMS` | 同上 | 服务端 push 预留流上限 |
| `DEFAULT_MAX_FRAME_SIZE` | `0x4000` = `16384` | 单帧载荷上限（协议下限） |
| `MAX_FRAME_SIZE_UPPER_BOUND` | `0xffffff` | 上限 16 MB-1 |
| `DEFAULT_HEADER_TABLE_SIZE` | `4096` | HPACK 动态表初始大小 |

**`8192` 的头部上限偏紧**。现代浏览器的请求头（Cookie、UA、traceparent）很容易超，超了就 `431`/`RST_STREAM`。生产一般要抬到 16~32 KB，并同步抬 `maxHeaderListSize` 与 `Http2HeadersDecoder` 的容量。

**`maxConcurrentStreams = 100` 是「我允许对端并发」**，不是「我最多开 100」。客户端发请求受**服务端**广告值约束；服务端限制客户端靠自己的 SETTINGS 广告 + `StreamBufferingEncoder`（可选）。

`gracefulShutdownTimeoutMillis` 默认 `Http2CodecUtil.DEFAULT_GRACEFUL_SHUTDOWN_TIMEOUT_MILLIS`，即 **30 秒**——`close()` 时先发 GOAWAY、等 30 秒让在途流走完再真正断。

## Flow Control

HTTP/2 有**两级窗口**，混起来是常见 bug 来源：

| 窗口 | 归属 | 更新方式 | 谁消费 |
| :--- | :--- | :--- | :--- |
| 连接窗口 | 整个连接（stream 0） | `WINDOW_UPDATE` on stream 0 | 所有流共享 |
| 流窗口 | 每条 stream | `WINDOW_UPDATE` on 该流 | 该流独享 |

- 入站方向用 `DefaultHttp2LocalFlowController`，默认 **`DEFAULT_WINDOW_UPDATE_RATIO = 0.5f`**：窗口消耗过半就回一个 `WINDOW_UPDATE`，不必等耗尽
- 出站方向用 `DefaultHttp2RemoteFlowController`，默认 `WeightedFairQueueByteDistributor`，按流权重分配可用窗口；`UniformStreamByteDistributor` 是平均分配
- **`Http2DataFrame.refCnt()` 必须释放**：流控的「消费」发生在 `release()` 时（`LocalFlowController` 靠它记账）。忘了释放不只是内存泄漏，**窗口也不会归还**，连接最后会卡死

想改窗口大小：`initialSettings().initialWindowSize(...)` 改的是**我允许对端发多少**；要让对端多发给我，得改 `localFlowController` 的初始窗口。

## HPACK

`HpackEncoder` / `HpackDecoder` 成对出现，压缩是有状态的：

- **动态表跨 stream 共享**：一条连接上的 HPACK 上下文是唯一的，所以 `maxHeaderListSize` 是**解压后**的限制，防的是「少量字节膨胀成巨量头部」（HPACK bomb）
- **`maxHeaderTableSize`** 决定动态表容量，改小会让后续请求退回更多字面量
- **`HpackHuffmanDecoder` / `HpackHuffmanEncoder`** 处理静态 Huffman 表；编码器默认用 Huffman
- `initialHuffmanDecodeCapacity` 控制解码初容量，长头部多时可抬，减少扩容

`Http2Headers` 的默认实现 `DefaultHttp2Headers` 校验伪头（`:method`、`:path`、`:scheme`、`:authority`）顺序与必需性；`validateRequiredPseudoHeaders` 可关，但**关掉就有协议兼容风险**。

## Multiplexing

`Http2MultiplexHandler` 靠两个构造参数决定子 Channel 里装什么：

```java
    public Http2MultiplexHandler(ChannelHandler inboundStreamHandler, ChannelHandler upgradeStreamHandler) {
        this.inboundStreamHandler = ObjectUtil.checkNotNull(inboundStreamHandler, "inboundStreamHandler");
        this.upgradeStreamHandler = upgradeStreamHandler;
    }
```

- **`inboundStreamHandler`**：对端发起的流（服务端的请求流）用它
- **`upgradeStreamHandler`**：h2c 升级时那条流（stream 1）用它；为 `null` 时升级流走 `inboundStreamHandler`
- **子 Channel 的 `parent()` 是连接 channel**，默认复用同一个 `EventLoop`，所以流内 handler 不加锁也能访问连接状态
- **流关闭 → 子 Channel 关闭**，反之不成立：关子 Channel 会发 `RST_STREAM`，连接还活着

`Http2StreamChannelBootstrap` 是**主动开流**的入口（客户端发请求、服务端 push）：`new Http2StreamChannelBootstrap(connectionChannel)`，配 handler 后 `open()` 拿 `Http2StreamChannel`，再写 `Http2HeadersFrame`。

`Http2StreamChannelOption` 里有子 Channel 专属选项，比如 `AUTO_READ`、`WRITE_BUFFER_WATER_MARK`。

## h2c Upgrade

明文 HTTP/1.1 升级到 HTTP/2 走 `Upgrade: h2c`，Netty 的接法是 `CleartextHttp2ServerUpgradeHandler`：

- 前置一个 HTTP/1 编解码器，再加 `CleartextHttp2ServerUpgradeHandler`
- 收到带 `Upgrade: h2c` 的请求时，切换到 HTTP/2 pipeline 并在 stream 1 上补发那条请求
- **`HTTP_UPGRADE_STREAM_ID = 1`** 就是为这条流固定的

服务端侧由 `Http2ServerUpgradeCodec` 实现升级逻辑；客户端由 `Http2ClientUpgradeCodec`。升级流就是前面 `upgradeStreamHandler` 接管的那条——**h2c 的第一条请求必须用 `upgradeStreamHandler` 处理，不能用普通 inbound handler**，否则会丢第一条请求。

TLS 上的 HTTP/2 走 ALPN 协商（见 [Protocol](/docs/CS/Framework/Netty/Protocol.md?id=alpn)），不经过这里。

## RST Flood Protection

4.2 新增了对 `RST_STREAM` 洪泛的防护：

```java
/**
 * Enforce a limit on the maximum number of RST frames that are allowed per a window
 * before the connection will be closed with a GO_AWAY frame.
 */
final class Http2MaxRstFrameDecoder extends DecoratingHttp2ConnectionDecoder {
```

- 统计**窗口期内收到的 RST_STREAM 数量**，超限就发 GOAWAY 关连接
- 窗口由 `maxDecodedRstFramesSecondsPerWindow` 控制，默认 **30 秒**
- `maxDecodedRstFramesPerWindow` 未设置（`null`）时该防护不生效
- 出站方向有一份对称的 `Http2MaxRstFrameLimitEncoder`，报错类型是 `Http2MultiplexActiveStreamsException`

背景很直接：一条恶意客户端可以对每条流狂发 RST，让服务端反复建流/拆流，CPU 被打满而连接始终不断。这个防护是 4.2 相对 4.1 的**行为差异**——同一条连接在 4.1 下可能活着，在 4.2 下会被 GOAWAY。

## Converting to HTTP/1 Objects

不想直接处理 `Http2Frame` 时，可以在 stream channel 上挂转换器：

- **`Http2StreamFrameToHttpObjectCodec`**：`Http2HeadersFrame`/`Http2DataFrame` ↔ `HttpRequest`/`HttpResponse`/`HttpContent`，让业务复用 HTTP/1 的 handler（`HttpObjectAggregator`、`ChunkedWriteHandler` 都能用）。这是**最省事**的路径
- **`InboundHttp2ToHttpAdapter`**：连接级适配，把帧拼成完整的 `FullHttpRequest`，不建子 Channel；适合简单代理
- **`DelegatingDecompressorFrameListener`**：给 DATA 帧加解压（对应 `content-encoding`）

转换器的代价是**多一次对象拷贝与聚合**；追求吞吐时直接吃 `Http2DataFrame` 更好，注意手动 `release()`。

## Pitfalls

- **在连接 channel 上写数据**：`Http2FrameCodec` 不知道这条数据属于哪条流，会抛错或写错流。业务写只能落到 stream channel
- **忘了释放 `Http2DataFrame`**：内存泄漏 + 流控窗口不归还，最终连接卡死
- **`DEFAULT_HEADER_LIST_SIZE = 8192` 不抬**：大 Cookie / 长 UA 直接 431
- **`maxConcurrentStreams` 当成本地并发上限**：它是**广告给对端**的值
- **`StreamBufferingEncoder` 默认没开**：超并发时请求直接失败而不是排队，需要排队行为要显式 `encoderEnforceMaxConcurrentStreams(true)`
- **h2c 升级丢了第一条请求**：`upgradeStreamHandler` 没配
- **`gracefulShutdownTimeoutMillis` 用默认 30 秒**：在途流多时关闭会慢，或反过来等不及就断
- **`Http2FrameLogger` 留在生产**：每条帧都打日志，吞吐断崖
- **连接级 PING 当流级用**：PING 的 stream id 必须是 0
- **以为 `RST_STREAM` 关掉流就完事**：4.2 会统计频率，狂发 RST 会被 GOAWAY

## Version Changes

- **模块合并**：老的 `netty-codec-http2` 归并进 `codec-http2` 模块，**包路径不变**
- **RST 洪泛防护**：`Http2MaxRstFrameDecoder` / `Http2MaxRstFrameLimitEncoder` / `Http2MaxRstFrameListener` 是新增的，配 `maxDecodedRstFramesPerWindow` 才生效
- **`Http2StreamChannelBootstrap`** 提供主动开流的统一入口（不再需要自己拼 `Http2StreamChannelBootstrap` 手工逻辑）
- **`Http2DataWriter`** 支持分块写 DATA 帧，配合 `ChunkedInput` 做背压
- **`decoupleCloseAndGoAway`**：可选把「关 channel」与「发 GOAWAY」解耦，便于先发 GOAWAY 再慢关

## Links

- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [Codec](/docs/CS/Framework/Netty/Codec.md)
- [Protocol](/docs/CS/Framework/Netty/Protocol.md?id=alpn)
- [ChannelHandler](/docs/CS/Framework/Netty/ChannelHandler.md)
- [Framework 总索引](/docs/CS/Framework/README.md)

## References

1. [RFC 9113 - HTTP/2](https://www.rfc-editor.org/rfc/rfc9113)
2. [RFC 7541 - HPACK](https://www.rfc-editor.org/rfc/rfc7541)
3. [Netty 4.2 Javadoc - Http2FrameCodec](https://netty.io/4.2/api/io/netty/handler/codec/http2/Http2FrameCodec.html)
4. [Netty 4.2 Javadoc - Http2MultiplexHandler](https://netty.io/4.2/api/io/netty/handler/codec/http2/Http2MultiplexHandler.html)
