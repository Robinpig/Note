## Introduction

TCP 是字节流协议，一次 `read` 拿到的既可能不足一个请求，也可能包含多个请求——这就是粘包/拆包。Netty 把这件事从业务 handler 里剥离出来，交给 `io.netty.handler.codec`：入站方向把 `ByteBuf` 解成消息对象，出站方向把消息对象编成 `ByteBuf`。

本文以本地 `netty-4.2.22.Final` 源码为唯一基线。4.2 的模块拆分要注意：老 `netty-codec` 现在是**纯聚合包**，自身没有 `src/`，只依赖 `netty-codec-base` + `netty-codec-compression` + `netty-codec-protobuf`。因此 `ByteToMessageDecoder`、`LengthFieldBasedFrameDecoder`、`ReplayingDecoder`、`MessageAggregator` 的源码都在 `codec-base/src/main/java/io/netty/handler/codec/` 下，而不是 `codec/` 下；HTTP 在 `codec-http`，压缩在 `codec-compression`。

> [!NOTE]
>
> 本机只 checkout 了 4.2.22 一个版本，无法就地比对 4.1。下文凡涉及「与旧版/旧认知不同」的判断，都以 4.2.22 源码里确实存在的写法为准，不反向断言 4.1 没有；确实无法复核的地方会标明。

这一层可以用三件事切开，三者各自有独立的失败模式：

| 要解决的问题 | 由谁负责 | 弄错的后果 |
| :--- | :--- | :--- |
| 帧在哪里断开 | Frame Decoders | 粘包错位、把帧内数据当成帧头 |
| 不足一帧的半包放哪、这一轮解码有没有进展 | `ByteToMessageDecoder` | 空转烧 CPU，或误抛 `DecoderException` |
| 出站 buffer 谁分配、谁负责 release | `Encoder` | 泄漏、double free、promise 永不完成 |

先从「家族长什么样」看起，再逐个下钻。

<div style="text-align: center;">

![编解码家族：入站两段、出站两段](./img/codec-family.svg)

</div>

<p style="text-align: center;">图 1. 编解码家族与相位：入站与出站各由「边界层 + 转换层」两段构成，靠近 ByteBuf 的两个基类带连接级状态。</p>

## Codec Family

### Inbound and Outbound

入站是一条两段的链：`ByteToMessageDecoder` 先把字节流切成帧、再把帧变成消息对象；如果帧还需要再转换（例如协议消息转业务对象），后面接 `MessageToMessageDecoder`。

出站方向反过来、但同样是两段：`MessageToMessageEncoder` 先把业务对象转成协议消息，`MessageToByteEncoder` 负责分配 `ByteBuf`、写长度字段、把字节交给下层。

关键区别在**状态归属**：

- 靠 ByteBuf 一侧的两个基类（`ByteToMessageDecoder` / `MessageToByteEncoder`）手里握着累积区或分配策略，是**连接级**状态
- 靠消息一侧的两个基类（`MessageToMessageDecoder` / `MessageToMessageEncoder`）只做对象转换，只要子类自己无状态就可以共享

双工编解码器（`ByteToMessageCodec` / `MessageToMessageCodec`）不是新的机制，只是把上面两个单向基类包成一个 `ChannelDuplexHandler`，让同一个 handler 同时处理两个方向——好处是编解码的对称逻辑写在一处，参数不会左右不一致。

### Sharable Matrix

| 基类 | 入站 | 出站 | `@Sharable` |
| :--- | :--- | :--- | :--- |
| `ByteToMessageDecoder` | ByteBuf → 消息 | — | 构造器 `ensureNotSharable()`，禁止 |
| `MessageToMessageDecoder` | 消息 → 消息 | — | 子类无状态才可 |
| `MessageToByteEncoder` | — | 消息 → ByteBuf | 子类无状态才可 |
| `MessageToMessageEncoder` | — | 消息 → 消息 | 子类无状态才可 |
| `ByteToMessageCodec` | ByteBuf → 消息 | 消息 → ByteBuf | 禁止（内侧解码器有状态） |
| `MessageToMessageCodec` | 消息 → 消息 | 消息 → 消息 | 内侧 `isSharable()` 委托外层，外层无状态才可 |

`ByteToMessageDecoder` 的禁止不是约定而是硬约束，构造器里就做了：

```java
    protected ByteToMessageDecoder() {
        ensureNotSharable();
    }
```

原因直白：它持有 `cumulation`——属于某一条连接的半包。共享它等于让两条连接的字节混进同一个缓冲区。

`MessageToMessageCodec` 是唯一能让「双工 + 共享」成立的基类，因为它的两个匿名内层 handler 都把 `isSharable()` 委托给外层；但这只表示「允许共享」，不表示「线程安全」——子类若持有可变字段，照样会出错。

### MessageToMessageDecoder

入站转换层的基类，逻辑比 `ByteToMessageDecoder` 短得多：判类型、调 `decode`、把结果按序传出。

```java
    public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
        decodeCalled = true;
        CodecOutputList out = CodecOutputList.newInstance();
        try {
            if (acceptInboundMessage(msg)) {
                @SuppressWarnings("unchecked")
                I cast = (I) msg;
                try {
                    decode(ctx, cast, out);
                } finally {
                    ReferenceCountUtil.release(cast);
                }
            } else {
                out.add(msg);
            }
        } catch (DecoderException e) {
            throw e;
        } catch (Exception e) {
            throw new DecoderException(e);
        } finally {
            try {
                int size = out.size();
                messageProduced |= size > 0;
                for (int i = 0; i < size; i++) {
                    ctx.fireChannelRead(out.getUnsafe(i));
                }
            } finally {
                out.recycle();
            }
        }
    }
```

三个要点：

- **匹配路径会释放入参**（`finally` 里的 `release(cast)`），语义与 `SimpleChannelInboundHandler` 一致：`decode` 里想把原消息往下传，必须自己 `retain()`
- **不匹配路径原样透传**（`out.add(msg)`，不 `retain` 也不 `release`），这就是「一个 pipeline 里串多种解码器」互不干扰的机制
- **`channelReadComplete` 的自动读兜底只在不可共享时生效**：实现外面套了 `if (!isSharable())`，因为共享实例的 `decodeCalled` / `messageProduced` 是两个连接的共同状态，用它判断「本轮没解出消息」会误判

## Frame Decoders

帧解码器的全部工作就是回答一个问题：**这段字节里，一帧到哪儿结束**。判据只有四类，四类的成本与风险完全不同。

<div style="text-align: center;">

![帧边界：定长、行分隔、自定义分隔符、长度字段](./img/frame-boundary.svg)

</div>

<p style="text-align: center;">图 2. 四种帧边界判据：前三种靠「找结束标记」，第四种靠「先读长度再攒够」，超长保护都落在 `maxFrameLength` 上。</p>

四个类都继承 `ByteToMessageDecoder`，因此「攒不够就返回 `null`、等下一包」这套语义是共同的；差异只在判据与失败处理。

### FixedLengthFrameDecoder

最简单的一种：长度写死在构造器里，每次取满就交出去。

```java
    protected Object decode(
            @SuppressWarnings("UnusedParameters") ChannelHandlerContext ctx, ByteBuf in) throws Exception {
        if (in.readableBytes() < frameLength) {
            return null;
        } else {
            return in.readRetainedSlice(frameLength);
        }
    }
```

两个细节：`readRetainedSlice` 是**视图 + 引用计数 +1**，不是拷贝，下游必须 `release()`；`frameLength` 由构造器 `checkPositive` 校验，负数或 0 在启动时就会炸，不会拖到线上。

定长适用于协议本身等长（如某些二进制遥测帧），一旦某一帧长度可变就整条流水错位，没有任何补救余地——所以实际项目里更多见的是下面两种。

### LineBasedFrameDecoder

以 `\n` 或 `\r\n` 定界，`stripDelimiter` 决定换行符是剥掉还是留在帧里。判定换行符长度只需看前一个字节：

```java
            final int delimLength = buffer.getByte(eol) == '\r'? 2 : 1;
```

它有两个参数值得单独记：

- `maxLength`：**没有默认值可选，必须显式给**。一行没有换行符时就靠它兜底，超过长度抛 `TooLongFrameException`
- `failFast`：超长时立刻抛，还是先把这一行读完再抛

`LineBasedFrameDecoder` 是文本协议（SMTP、Redis、日志流）最省事的边界方案，代价是**依赖对端不发超长行**——一旦有人在没有换行符的情况下灌几个 GB，`maxLength` 就是唯一的内存闸门。

### DelimiterBasedFrameDecoder

自定义分隔符版本，持有 `ByteBuf[] delimiters`。它有两种运行模式：

- 构造期检测到分隔符就是 `\r\n` / `\n` 且自己不是子类时，内部造一个 `LineBasedFrameDecoder` 全权委派（`isLineBased(delimiters) && !isSubclass()`）。这条捷径保证「用分隔符模拟行协议」时行为和行解码器完全一致
- 否则逐个分隔符扫描，取**最早出现的那个**作为帧边界

「取最早」是必须的：多个分隔符可能同时在缓冲区里命中（比如 `\r\n` 与 `\n` 都存在），只有位置最靠前的才是真正的边界；实现里维护 `minFrameLength` 与 `minDelim`，并在扫描窗口内比较 `from + index < minFrameLength`。

它同样带 `maxFrameLength`：找不到分隔符时按 `maxFrameLength` 判定超长，而不是无限攒。

### LengthFieldBasedFrameDecoder

私有协议最常见的形式：帧头里有一个长度字段。它是四个帧解码器里唯一有**跨读状态**的，也是唯一有「丢弃模式」的。

#### Frame Parameters

五个核心参数，外加 `failFast`：

| 参数 | 语义 | 校验 |
| :--- | :--- | :--- |
| `maxFrameLength` | 帧长上限，超过即 `TooLongFrameException` | `checkPositive` |
| `lengthFieldOffset` | 长度字段的起始偏移 | `checkPositiveOrZero` |
| `lengthFieldLength` | 长度字段占几个字节 | 只支持 1 / 2 / 3 / 4 / 8 |
| `lengthAdjustment` | 对长度字段值的补偿，可为负 | 无校验 |
| `initialBytesToStrip` | 交出帧前从头剥掉几个字节 | `checkPositiveOrZero` |
| `failFast` | 超长时立刻抛还是读完再抛（默认 `true`） | — |

`lengthFieldEndOffset` **不是参数**，是构造器里派生出来的字段：

```java
        this.lengthFieldEndOffset = lengthFieldOffset + lengthFieldLength;
```

它参与每一次帧长计算，但只能由这两个参数推出——看懂这一点，后面公式里的每一项才有出处。

构造器还有一条容易忽略的交叉校验：`lengthFieldOffset > maxFrameLength - lengthFieldLength` 直接抛 `IllegalArgumentException`，也就是「长度字段必须落在 `maxFrameLength` 之内」。这条校验防的是「长度字段自己就在帧外」这种参数错误。

#### Decode Formula

```java
    protected Object decode(ChannelHandlerContext ctx, ByteBuf in) throws Exception {
        long frameLength = 0;
        if (frameLengthInt == -1) { // new frame

            if (discardingTooLongFrame) {
                discardingTooLongFrame(in);
            }

            if (in.readableBytes() < lengthFieldEndOffset) {
                return null;
            }

            int actualLengthFieldOffset = in.readerIndex() + lengthFieldOffset;
            frameLength = getUnadjustedFrameLength(in, actualLengthFieldOffset, lengthFieldLength, byteOrder);

            if (frameLength < 0) {
                failOnNegativeLengthField(in, frameLength, lengthFieldEndOffset);
            }

            frameLength += lengthAdjustment + lengthFieldEndOffset;

            if (frameLength < lengthFieldEndOffset) {
                failOnFrameLengthLessThanLengthFieldEndOffset(in, frameLength, lengthFieldEndOffset);
            }

            if (frameLength > maxFrameLength) {
                exceededFrameLength(in, frameLength);
                return null;
            }
            // never overflows because it's less than maxFrameLength
            frameLengthInt = (int) frameLength;
        }
        if (in.readableBytes() < frameLengthInt) { // frameLengthInt exist , just check buf
            return null;
        }
        if (initialBytesToStrip > frameLengthInt) {
            // Reset the state before failing so the next frame is decoded again. Use frameLengthInt, as frameLength
            // is 0 if the length field was decoded by a previous call.
            int frameLengthToSkip = frameLengthInt;
            frameLengthInt = -1;
            failOnFrameLengthLessThanInitialBytesToStrip(in, frameLengthToSkip, initialBytesToStrip);
        }
        in.skipBytes(initialBytesToStrip);

        // extract frame
        int readerIndex = in.readerIndex();
        int actualFrameLength = frameLengthInt - initialBytesToStrip;
        ByteBuf frame = extractFrame(ctx, in, readerIndex, actualFrameLength);
        in.readerIndex(readerIndex + actualFrameLength);
        frameLengthInt = -1; // start processing the next frame
        return frame;
    }
```

整段可以压缩成两行公式：

```
帧总长 frameLength = 长度字段原始值 + lengthAdjustment + (lengthFieldOffset + lengthFieldLength)
实际交出的帧长 = frameLength - initialBytesToStrip
```

`lengthAdjustment` 的用途是修正「长度字段只算 body、不含头」这类偏移：值 = body 长度时取 `-(lengthFieldEndOffset)` 才能让总长对齐；长度为负则说明参数本身错了，会落到下面的失败分支。

#### Failure Branches

四个失败分支各有明确的异常与副作用：

| 分支 | 触发条件 | 异常 | 副作用 |
| :--- | :--- | :--- | :--- |
| `failOnNegativeLengthField` | 长度字段原始值 < 0（4/8 字节字段可能读到负数） | `CorruptedFrameException` | 跳过 `lengthFieldEndOffset` 字节 |
| `failOnFrameLengthLessThanLengthFieldEndOffset` | 调整后帧长 < `lengthFieldEndOffset` | `CorruptedFrameException` | 同上 |
| `exceededFrameLength` | 调整后帧长 > `maxFrameLength` | 视 `failFast` 而定 | 进入丢弃模式，不立刻断开 |
| `failOnFrameLengthLessThanInitialBytesToStrip` | `initialBytesToStrip > frameLengthInt` | `CorruptedFrameException` | 先复位 `frameLengthInt = -1` 再抛 |

最后一个分支的复位顺序值得注意：源码注释说得清楚——`frameLength` 在「长度字段是上一次调用解析出来的」那种情况下已经是 0，所以必须用缓存的 `frameLengthInt` 去跳过，并且**先复位再抛**，否则下一帧会沿用错误的帧长。

取长度字段的实现支持五种宽度，这也是 `lengthFieldLength` 的合法取值集合：

```java
    protected long getUnadjustedFrameLength(ByteBuf buf, int offset, int length, ByteOrder order) {
        buf = buf.order(order);
        long frameLength;
        switch (length) {
        case 1:
            frameLength = buf.getUnsignedByte(offset);
            break;
        case 2:
            frameLength = buf.getUnsignedShort(offset);
            break;
        case 3:
            frameLength = buf.getUnsignedMedium(offset);
            break;
        case 4:
            frameLength = buf.getUnsignedInt(offset);
            break;
        case 8:
            frameLength = buf.getLong(offset);
            break;
        default:
            throw new DecoderException(
                    "unsupported lengthFieldLength: " + lengthFieldLength + " (expected: 1, 2, 3, 4, or 8)");
        }
        return frameLength;
    }
```

留意 `case 1/2/3/4` 都用 `getUnsigned*`，只有 8 字节走有符号 `getLong`——所以「长度字段原始值 < 0」这条失败分支实际只对 8 字节字段有意义。方法是 `protected` 的，自定义编码（例如 varint 长度）可以直接重写它。

#### State Across Reads

`frameLengthInt` 初值 `-1`，含义是「还没解析长度字段」。它的存在让同一帧的多次 `channelRead` 不必重复解析长度字段：第一次解析成功后写入，后续只做 `in.readableBytes() < frameLengthInt` 这一次比较。

类型是 `int` 而非 `long`，这一点在源码注释里有交代：`frameLength <= maxFrameLength` 已经保证过，而 `maxFrameLength` 是 `int`，所以不会溢出。

超长帧的处理是所有帧解码器里最讲究的一处：

```java
    private void exceededFrameLength(ByteBuf in, long frameLength) {
        long discard = frameLength - in.readableBytes();
        tooLongFrameLength = frameLength;

        if (discard < 0) {
            // buffer contains more bytes then the frameLength so we can discard all now
            in.skipBytes((int) frameLength);
        } else {
            // Enter the discard mode and discard everything received so far.
            discardingTooLongFrame = true;
            bytesToDiscard = discard;
            in.skipBytes(in.readableBytes());
        }
        failIfNecessary(true);
    }
```

如果整个超长帧已经在缓冲区里（`discard < 0`），直接跳过去、当场恢复；否则进入丢弃模式，把还差的 `bytesToDiscard` 记下来，之后每次读都先丢够再谈解析。`bytesToDiscard` 与 `tooLongFrameLength` 都是 `long`，因为丢弃量可能远超单个 `int`。

抛错时机由 `failFast` 控制：

```java
    private void failIfNecessary(boolean firstDetectionOfTooLongFrame) {
        if (bytesToDiscard == 0) {
            // Reset to the initial state and tell the handlers that
            // the frame was too large.
            long tooLongFrameLength = this.tooLongFrameLength;
            this.tooLongFrameLength = 0;
            discardingTooLongFrame = false;
            if (!failFast || firstDetectionOfTooLongFrame) {
                fail(tooLongFrameLength);
            }
        } else {
            // Keep discarding and notify handlers if necessary.
            if (failFast && firstDetectionOfTooLongFrame) {
                fail(tooLongFrameLength);
            }
        }
    }
```

两种取值的取舍要说清：`failFast = true`（默认）在**第一次发现**超长时就抛，省内存也省等待，但连接状态已经乱，通常紧接着就得关连接；`failFast = false` 不抛到丢完为止，好处是连接还能继续解析后续帧，代价是要先把这堆本该丢掉的字节从网络上全部读完——它**不是**「更快止损」，而是「尽量不打断连接」。

#### Extract Frame

```java
    protected ByteBuf extractFrame(ChannelHandlerContext ctx, ByteBuf buffer, int index, int length) {
        return buffer.retainedSlice(index, length);
    }
```

`retainedSlice` 让累积区的引用计数 +1，交出的是视图而不是拷贝：零成本，但**下游必须 `release()`**。这条约束的连锁反应是：只要有一帧没被释放，累积区 `refCnt() > 1`，`discardSomeReadBytes()` 就不会生效（它的守卫条件正是 `refCnt() == 1`），已读空间无法回收，最终表现为「内存只涨不降」。

#### Parameter Recipes

四种常见组合同一张表：

| 场景 | `lengthFieldOffset` | `lengthFieldLength` | `lengthAdjustment` | `initialBytesToStrip` |
| :--- | :--- | :--- | :--- | :--- |
| 长度字段在头部，值 = body 长度 | 0 | 2 | 0 | 0 |
| 同上，但要把长度字段剥掉 | 0 | 2 | 0 | 2 |
| 长度字段值 = 整帧长度（含自身） | 0 | 2 | -2 | 0 |
| 长度字段前还有 2 字节魔数 | 2 | 2 | 0 | 0 |

第二行和第三行最常被写混：`initialBytesToStrip` 是「交出前剥掉多少字节」，`lengthAdjustment` 是「修正长度字段的语义」，前者不参与帧长计算，后者参与。

### LengthFieldPrepender

编码侧的对端，`@Sharable`（它除了固定参数没有状态）。三个开关：

- `lengthFieldLength`：写出几字节的长度字段
- `lengthAdjustment`：写出前对长度值做的补偿，与解码侧的 `lengthAdjustment` 方向相反
- `lengthIncludesLengthFieldLength`：长度值是否包含长度字段自身，等价于写值时的 `+ lengthFieldLength`

两侧参数必须成对配置：解码侧按 `frameLength = 值 + adjustment + endOffset` 算，编码侧就要保证写出的值满足这个等式，否则表现为「第一帧正常、第二帧开始错位」——因为错位只在第二次读累积时才暴露。

## ByteToMessageDecoder

帧解码器定的是边界，`ByteToMessageDecoder` 定的是**怎么把一个持续到来的字节流变成一串消息**。它只做三件事：把新数据并进累积区、循环调用子类 `decode`、把解出的消息按顺序往下传；难的是这三件事在「数据不够」「handler 被摘除」「连接关闭」「decode 里再次触发读事件」这四种情况下都要正确。

### Type and State

抽象方法只有一个签名，`decode` 允许往 `out` 里放 0 到多条消息：

```java
    protected abstract void decode(ChannelHandlerContext ctx, ByteBuf in, List<Object> out) throws Exception;
```

所有复杂度都来自它持有的字段：

```java
    private static final byte STATE_INIT = 0;
    private static final byte STATE_CALLING_CHILD_DECODE = 1;
    private static final byte STATE_HANDLER_REMOVED_PENDING = 2;

    // Used to guard the inputs for reentrant channelRead calls
    private Queue<Object> inputMessages;
    ByteBuf cumulation;
    private Cumulator cumulator = MERGE_CUMULATOR;
    private boolean singleDecode;
    private boolean first;
```

```java
    private byte decodeState = STATE_INIT;
    private int discardAfterReads = 16;
    private int numReads;

    protected ByteToMessageDecoder() {
        ensureNotSharable();
    }
```

逐个读：

- **`cumulation`** 是连接级的半包缓冲区，`null` 表示当前没有未处理数据
- **`cumulator`** 默认是 `MERGE_CUMULATOR`，即「拷贝合并」，**不是** `COMPOSITE_CUMULATOR`
- **`discardAfterReads = 16`**：累积区每参与 16 次读就强制压缩一次，防止长时间没有 `channelReadComplete` 时空间回收不了
- **`first`** 标记本次 `channelRead` 进来时累积区是否为 `null`，后面的压缩逻辑要用它
- **`decodeState`** 三态是「重入 + 摘除」两个场景的合体，`STATE_HANDLER_REMOVED_PENDING` 表示「正在 decode 时被要求移除，先记账」
- **`inputMessages`** 是重入队列：在 `decode()` 里再次触发 `channelRead` 时不递归，先排队

还有一个「不存在」的字段值得记：旧资料里常出现的 `decodeWasNull` 在 4.2.22 里没有。判活完全靠比较 `oldInputLength == in.readableBytes()`。

### channelRead

```java
    public void channelRead(ChannelHandlerContext ctx, Object input) throws Exception {
        if (decodeState == STATE_INIT) {
            do {
                if (input instanceof ByteBuf) {
                    selfFiredChannelRead = true;
                    CodecOutputList out = CodecOutputList.newInstance();
                    try {
                        first = cumulation == null;
                        cumulation = cumulator.cumulate(ctx.alloc(),
                                first ? EMPTY_BUFFER : cumulation, (ByteBuf) input);
                        callDecode(ctx, cumulation, out);
                    } catch (DecoderException e) {
                        throw e;
                    } catch (Exception e) {
                        throw new DecoderException(e);
                    } finally {
                        try {
                            if (cumulation != null && !cumulation.isReadable()) {
                                numReads = 0;
                                try {
                                    cumulation.release();
                                } catch (IllegalReferenceCountException e) {
                                    //noinspection ThrowFromFinallyBlock
                                    throw new IllegalReferenceCountException(
                                            getClass().getSimpleName() +
                                                    "#decode() might have released its input buffer, " +
                                                    "or passed it down the pipeline without a retain() call, " +
                                                    "which is not allowed.", e);
                                }
                                cumulation = null;
                            } else if (++numReads >= discardAfterReads) {
                                // We did enough reads already try to discard some bytes, so we not risk to see a OOME.
                                // See https://github.com/netty/netty/issues/4275
                                numReads = 0;
                                discardSomeReadBytes();
                            }

                            int size = out.size();
                            firedChannelRead |= out.insertSinceRecycled();
                            fireChannelRead(ctx, out, size);
                        } finally {
                            out.recycle();
                        }
                    }
                } else {
                    ctx.fireChannelRead(input);
                }
            } while (inputMessages != null && (input = inputMessages.poll()) != null);
        } else {
            // Reentrant call. Bail out here and let original call process our message.
            if (inputMessages == null) {
                inputMessages = new ArrayDeque<>(2);
            }
            inputMessages.offer(input);
        }
    }
```

按执行顺序拆成四段：

1. **累积**：`first = cumulation == null` 先记状态，再把输入并进累积区。`first ? EMPTY_BUFFER : cumulation` 是给 cumulator 一个安全的初值。
2. **解码**：`callDecode` 内部会循环调 `decode`，并把解出的消息分批 `fireChannelRead`。
3. **收尾（finally 的两层）**：先处理累积区——已无剩余数据就 `release()` 并置 `null`；仍有数据则累计读次数，到 16 次就压缩一次。再处理输出列表——把 `out` 里还没传的消息传下去，然后 `recycle()`。
4. **重入排空（do-while）**：`inputMessages` 非空说明 `decode` 里又触发了读事件，本轮把这些排队消息一条条处理掉，而不是让它们递归进 `channelRead`。

`decodeState != STATE_INIT` 那一支是重入保护：直接把消息塞进队列，交给外层调用处理。这就是「同一条连接上自触发的读事件不会递归」的实现方式。

<div style="text-align: center;">

![一次 channelRead 的四个阶段](./img/bytetomessage-decode-loop.svg)

</div>

<p style="text-align: center;">图 3. 一次 channelRead 的四个阶段：累积 → 解码 → 收尾 → 重入排空；第四步是循环出口的判断，不是顺序里的下一步，右侧是四个最容易记错的点。</p>

`IllegalReferenceCountException` 的捕获是一条诊断性代码：如果 `decode()` 自己释放了输入 buffer、或者把它往下传却没 `retain()`，压缩时就会踩到引用计数为 0；Netty 把这个原本难查的错误换成了带解释的异常信息。

> [!TIP]
>
> 半包不是靠抛异常处理的：解不出就留在 `cumulation` 里，等下一条报文进来接在后面重新解码。

注意职责边界：**`channelRead` 里不触发 `channelReadComplete`**，只负责累积、解码、逐条传递。

### callDecode

循环出口的判定是这段代码最容易读错的地方：

```java
                if (out.isEmpty()) {
                    if (oldInputLength == in.readableBytes()) {
                        break;
                    } else {
                        continue;
                    }
                }

                if (oldInputLength == in.readableBytes()) {
                    throw new DecoderException(
                            StringUtil.simpleClassName(getClass()) +
                                    ".decode() did not read anything but decoded a message.");
                }

                if (isSingleDecode()) {
                    break;
                }
```

展开成三种情形：

| 情形 | 结果 |
| :--- | :--- |
| `out` 空 + 可读字节未变 | 数据不够，跳出循环等下一次读 |
| `out` 空 + 可读字节变少 | 消费了但没产出（例如只丢掉了分隔符），`continue` 继续 |
| `out` 非空 + 可读字节未变 | **异常**：产出了消息却没移动 readerIndex，说明 `decode` 实现有 bug |

循环里还有两处 `ctx.isRemoved()` 检查——在 `fireChannelRead` 之后一次、`decode` 之后一次。原因是：`decode` 里可能把 handler 自己从 pipeline 摘掉（协议升级换解码器），此时累积区所有权已经转移，继续操作它就是 use-after-free。

`isSingleDecode()` 打开时，一次 `channelRead` 最多产出一条消息，用于「协议升级」这类必须严格逐条推进的场景。

### Cumulator

累积策略由 `Cumulator` 接口决定，契约只有一条：**返回值持有累积后的全部字节，实现方负责 `in` 的引用计数**（用完就 `release()`）。默认实现 `MERGE_CUMULATOR`，可通过 `setCumulator(...)` 替换。

4.2.22 里共有三个实现：

| 实现 | 位置 | 策略 |
| :--- | :--- | :--- |
| `MERGE_CUMULATOR` | `ByteToMessageDecoder` 内的匿名 `Cumulator` | 拷贝合并成一块连续内存（**默认**） |
| `COMPOSITE_CUMULATOR` | 同上 | 不拷贝，用 `CompositeByteBuf` 挂组件 |
| `AdaptiveCumulator` | 独立文件 `AdaptiveCumulator.java` | 按 `composeMinSize` 阈值在「挂组件」与「合并进尾组件」之间切换 |

#### MERGE_CUMULATOR

```java
    public static final Cumulator MERGE_CUMULATOR = new Cumulator() {
        @Override
        public ByteBuf cumulate(ByteBufAllocator alloc, ByteBuf cumulation, ByteBuf in) {
            if (cumulation == in) {
                // when the in buffer is the same as the cumulation it is doubly retained, release it once
                in.release();
                return cumulation;
            }
            if (!cumulation.isReadable() && in.isContiguous()) {
                // If cumulation is empty and input buffer is contiguous, use it directly
                cumulation.release();
                return in;
            }
            try {
                final int required = in.readableBytes();
                if (required > cumulation.maxWritableBytes() ||
                    required > cumulation.maxFastWritableBytes() && cumulation.refCnt() > 1 ||
                    cumulation.isReadOnly()) {
                    // Expand cumulation (by replacing it) under the following conditions:
                    // - cumulation cannot be resized to accommodate the additional data
                    // - cumulation can be expanded with a reallocation operation to accommodate but the buffer is
                    //   assumed to be shared (e.g. refCnt() > 1) and the reallocation may not be safe.
                    return expandCumulation(alloc, cumulation, in);
                }
                cumulation.writeBytes(in, in.readerIndex(), required);
                in.readerIndex(in.writerIndex());
                return cumulation;
            } finally {
                // We must release in all cases as otherwise it may produce a leak if writeBytes(...) throw
                // for whatever release (for example because of OutOfMemoryError)
                in.release();
            }
        }
    };
```

三条分支依次是：

1. **零拷贝接管**：累积区已空（`!cumulation.isReadable()`）且输入是连续内存（`in.isContiguous()`），释放空累积区、把 `in` 提为新的累积区。这是最常见路径——上一包刚好解完、这一包刚好完整时，全程没有拷贝。
2. **原地追加**：容量够就一次 `writeBytes` 拷进去，然后 `in.readerIndex(in.writerIndex())` 表示读空。
3. **扩容搬运**：`required > maxWritableBytes()`、或是「快写不可用且 buffer 被共享」（`refCnt() > 1`，说明下游 `slice().retain()` 过，原地扩容会踩别人的内存）、或是只读 buffer，都改走新分配再整体搬运。

`finally` 里的 `in.release()` 是无条件执行的——即便走了 `expandCumulation`（那里已经把 `in` 读完），也仍然由这一层负责释放，避免 `writeBytes` 抛 `OutOfMemoryError` 时泄漏。

```java
    static ByteBuf expandCumulation(ByteBufAllocator alloc, ByteBuf oldCumulation, ByteBuf in) {
        int oldBytes = oldCumulation.readableBytes();
        int newBytes = in.readableBytes();
        int totalBytes = oldBytes + newBytes;
        ByteBuf newCumulation = alloc.buffer(alloc.calculateNewCapacity(totalBytes, Integer.MAX_VALUE));
        ByteBuf toRelease = newCumulation;
        try {
            // This avoids redundant checks and stack depth compared to calling writeBytes(...)
            newCumulation.setBytes(0, oldCumulation, oldCumulation.readerIndex(), oldBytes)
                .setBytes(oldBytes, in, in.readerIndex(), newBytes)
                .writerIndex(totalBytes);
            in.readerIndex(in.writerIndex());
            toRelease = oldCumulation;
            return newCumulation;
        } finally {
            toRelease.release();
        }
    }
```

`toRelease` 的翻转是这段代码的精髓：默认释新块（失败路径），只有拼装成功后才改成释放旧块。`alloc.calculateNewCapacity()` 会把容量倍增到最近的 2 的幂，所以反复扩容的拷贝量摊还是 O(n) 而不是 O(n²)。

#### COMPOSITE_CUMULATOR

```java
    public static final Cumulator COMPOSITE_CUMULATOR = new Cumulator() {
        @Override
        public ByteBuf cumulate(ByteBufAllocator alloc, ByteBuf cumulation, ByteBuf in) {
            if (cumulation == in) {
                // when the in buffer is the same as the cumulation it is doubly retained, release it once
                in.release();
                return cumulation;
            }
            if (!cumulation.isReadable()) {
                cumulation.release();
                return in;
            }
            CompositeByteBuf composite = null;
            try {
                if (cumulation instanceof CompositeByteBuf && cumulation.refCnt() == 1) {
                    composite = (CompositeByteBuf) cumulation;
                    // Writer index must equal capacity if we are going to "write"
                    // new components to the end
                    if (composite.writerIndex() != composite.capacity()) {
                        composite.capacity(composite.writerIndex());
                    }
                } else {
                    composite = alloc.compositeBuffer(Integer.MAX_VALUE).addFlattenedComponents(true, cumulation);
                }
                composite.addFlattenedComponents(true, in);
                in = null;
                return composite;
            } finally {
                if (in != null) {
                    // We must release if the ownership was not transferred as otherwise it may produce a leak
                    in.release();
                    // Also release any new buffer allocated if we're not returning it
                    if (composite != null && composite != cumulation) {
                        composite.release();
                    }
                }
            }
        }
    };
```

`addFlattenedComponents(true, in)` 的第二个参数会让 `CompositeByteBuf` 把 `in` 自身**摊平**成若干组件（若 `in` 也是组合 buffer），避免嵌套组合导致索引退化。`in = null` 与 `finally` 的配合是所有权转移的标记：转移成功就不释放。

#### AdaptiveCumulator

`COMPOSITE_CUMULATOR` 有个攻击面：如果对端每次只发 1 字节，累积区会挂出成百上千个组件，内存与读取成本被同时放大。`AdaptiveCumulator` 按「尾组件 + 本次输入」的总大小做判断：

```java
    private static boolean shouldCompose(CompositeByteBuf composite, ByteBuf in, int composeMinSize) {
        int componentCount = composite.numComponents();
        if (componentCount == 0) {
            return true;
        }
        int inputSize = in.readableBytes();
        int tailStart = composite.toByteIndex(componentCount - 1);
        long tailSize = composite.writerIndex() - tailStart;
        return tailSize + inputSize >= composeMinSize;
    }
```

- 达到 `composeMinSize` → `addFlattenedComponents(true, in)`，零拷贝挂组件
- 未达到 → `mergeWithCompositeTail(...)`，把输入合并进尾组件：尾组件能原地写就 `writeBytes`，否则按倍增容量重分配，把病态场景的 O(n²) 摊还成 O(n)

用「尾 + 输入之和」而不是单看输入大小，是为了防对端**交替发送大小包**把策略稳在 compose 侧。

4.2.22 的实现比早期形态更谨慎：它把「挂组件还是合并」抽到 `addInput(...)`，用 `isOwnedCompositeBuf(...)`（`CompositeByteBuf` 且 `refCnt() == 1`）判断能否原地复用；异常路径上还有一段 `cumulation.retain()`——因为包裹已经成功后若在 `finally` 里释放 composite，会把引用计数直接打到 0。

> [!NOTE]
>
> `AdaptiveCumulator` 在 4.2.22 中**只被定义、没有被任何主源码默认使用**（默认仍是 `MERGE_CUMULATOR`，`SslHandler` 换的仍是 `COMPOSITE_CUMULATOR`）。要用必须显式 `setCumulator(new AdaptiveCumulator(composeMinSize))`。

#### Why MERGE by Default

| 维度 | `MERGE_CUMULATOR` | `COMPOSITE_CUMULATOR` |
| :--- | :--- | :--- |
| 写入 | 每次读一次 memcpy（或零拷贝接管） | 挂组件，O(1) |
| 读取 / 随机访问 | 连续内存，`getInt` / `array()` 直取 | 需二分定位组件再叠加组件内偏移 |
| 组件数增长 | 恒为 1 | 随读次数线性增长，查找成本同涨 |
| 与 `discardSomeReadBytes` 配合 | 有效，已读字节可直接回收 | 组件被整体持有，单组件内已读字节回收不了 |

默认选 MERGE 的现实理由是：**绝大多数协议下累积区里的数据量很小（一帧通常几 KB 以内）**，一次 memcpy 的绝对成本远低于后续每次解码读取都要走的间接寻址；而且累积区始终是单块连续内存，解码器可以放心用 `getInt(in.readerIndex())` 这类快速路径，同样的代码在组合 buffer 上会退化。只有当「每包很大且大多一次解不完」时组合才划算——`SslHandler` 就是按引擎类型主动换成 `COMPOSITE_CUMULATOR` 的，见 [TLS 与 SslHandler](/docs/CS/Framework/Netty/Protocol.md?id=sslhandler)。

### Removal Reentry

```java
    final void decodeRemovalReentryProtection(ChannelHandlerContext ctx, ByteBuf in, List<Object> out)
            throws Exception {
        decodeState = STATE_CALLING_CHILD_DECODE;
        try {
            decode(ctx, in, out);
        } finally {
            if (inputMessages == null || inputMessages.isEmpty()) {
                boolean removePending = decodeState == STATE_HANDLER_REMOVED_PENDING;
                decodeState = STATE_INIT;
                if (removePending) {
                    fireChannelRead(ctx, out, out.size());
                    out.clear();
                    handlerRemoved(ctx);
                }
            }
        }
    }
```

场景是「在 `decode()` 里把自己从 pipeline 移除」（例如握手完成后换掉解码器）。若立即执行 `handlerRemoved`，累积区会在消息传播完之前被释放，形成 use-after-free。做法是先记 `STATE_HANDLER_REMOVED_PENDING`，把已解码消息传播干净，再真正走 `handlerRemoved`。

`inputMessages` 非空时不结账，是因为还有排队消息没处理——把「移除」推迟到队列排空的那一轮。

### Read Complete

`channelReadComplete` 是每次读事件结束时的压缩点：

```java
    public void channelReadComplete(ChannelHandlerContext ctx) throws Exception {
        numReads = 0;
        discardSomeReadBytes();
        if (selfFiredChannelRead && !firedChannelRead && !ctx.channel().config().isAutoRead()) {
            ctx.read();
        }
        firedChannelRead = false;
        selfFiredChannelRead = false;
        ctx.fireChannelReadComplete();
    }
```

压缩本身有两条守卫：

```java
    protected final void discardSomeReadBytes() {
        if (cumulation != null && !first && cumulation.refCnt() == 1) {
```

- **`!first`**：`first == true` 说明累积区是刚从输入零拷贝接管来的、还没经过合并，此时压缩既没必要也可能动到刚接管的 buffer
- **`cumulation.refCnt() == 1`**：被共享说明下游可能 `slice().retain()` / `duplicate().retain()` 过，搬字节会破坏别人的视图

第三个压缩点在 `channelRead` 的 finally 里：累积满 `discardAfterReads`（默认 16）次读就强制压一次，避免长时间不触发 `channelReadComplete` 时空间只涨不降。

`selfFiredChannelRead && !firedChannelRead && !isAutoRead()` 这一段是**半包兜底**：本轮确实过了数据，但一条消息都没解出来（`firedChannelRead == false`），且用户关了自动读——此时不主动 `ctx.read()` 就永久卡住，因为不会再有读事件来触发下一轮解码。

### Removal and Release

```java
    public final void handlerRemoved(ChannelHandlerContext ctx) throws Exception {
        if (decodeState == STATE_CALLING_CHILD_DECODE) {
            decodeState = STATE_HANDLER_REMOVED_PENDING;
            return;
        }
        ByteBuf buf = cumulation;
        if (buf != null) {
            // Directly set this to null, so we are sure we not access it in any other method here anymore.
            cumulation = null;
            numReads = 0;
            int readable = buf.readableBytes();
            if (readable > 0) {
                ctx.fireChannelRead(buf);
                ctx.fireChannelReadComplete();
            } else {
                buf.release();
            }
        }
        handlerRemoved0(ctx);
    }
```

`handlerRemoved` 是 `final` 的，子类想挂清理逻辑只能重写 `handlerRemoved0(ctx)`。对累积区的处理值得注意：**还有可读字节时不直接释放，而是 `fireChannelRead` + `fireChannelReadComplete` 把所有权移交下游**；只有不可读时才 `release()`。这样「解码器被摘掉但半包还没解完」不会丢数据——但下游拿到的是一个可能不完整的帧，语义上只能当成原始字节处理。

### Input Close and decodeLast

输入侧关闭（对端 FIN 或半关闭）走另一条路径：

```java
    void channelInputClosed(ChannelHandlerContext ctx, List<Object> out) throws Exception {
        if (cumulation != null) {
            callDecode(ctx, cumulation, out);
            // If callDecode(...) removed the handle from the pipeline we should not call decodeLast(...) as this would
            // be unexpected.
            if (!ctx.isRemoved()) {
                // Use Unpooled.EMPTY_BUFFER if cumulation become null after calling callDecode(...).
                // See https://github.com/netty/netty/issues/10802.
                ByteBuf buffer = cumulation == null ? Unpooled.EMPTY_BUFFER : cumulation;
                decodeLast(ctx, buffer, out);
            }
        } else {
            decodeLast(ctx, Unpooled.EMPTY_BUFFER, out);
        }
    }
```

```java
    protected void decodeLast(ChannelHandlerContext ctx, ByteBuf in, List<Object> out) throws Exception {
        if (in.isReadable()) {
            // Only call decode() if there is something left in the buffer to decode.
            // See https://github.com/netty/netty/issues/4386
            decodeRemovalReentryProtection(ctx, in, out);
        }
    }
```

`decodeLast` 的意义是**收尾**：`decode()` 只在攒够完整帧时产出，连接关闭时缓冲区里剩下的半帧永远等不到下一包，需要一次「不再等了」的回调，做三件事之一：

1. **再试一次解码**：默认实现只在还有可读字节时再跑一遍 `decode`
2. **产终止消息**：例如 `HttpObjectDecoder.decodeLast` 在可变长度内容状态且已无字节时补一个 `LastHttpContent.EMPTY_LAST_CONTENT`，让下游看到完整的「请求 + 结束」序列
3. **产错误信号**：仍在读头部状态就关闭（连头都没收全），HTTP 解码器会补一个带 `PrematureChannelClosureException` 的无效消息，使下游能区分「正常结束」与「被掐断」

两点容易踩：

- `decodeLast` **只在 `ctx.isRemoved()` 为 false 时调用**——`callDecode` 若把 handler 摘了（协议升级常见），就不再调用，因为 buffer 所有权已经移交
- `channelInactive` 走 `channelInputClosed(ctx, true)`；半关闭走 `userEventTriggered` 里的 `ChannelInputShutdownEvent` → `channelInputClosed(ctx, false)`，后者不传播 `channelInactive`，因为连接还能往回写

## ReplayingDecoder

`ByteToMessageDecoder` 的 `decode()` 里必须自己判 `in.readableBytes() >= N`，协议字段一多，代码里到处是长度检查。`ReplayingDecoder` 用异常把这个检查藏起来：数据不够时，读取操作直接抛 `REPLAY`，由框架回卷到检查点。

### Error Is Replay

```java
public abstract class ReplayingDecoder<S> extends ByteToMessageDecoder {

    static final Signal REPLAY = Signal.valueOf(ReplayingDecoder.class, "REPLAY");

    private final ReplayingDecoderByteBuf replayable = new ReplayingDecoderByteBuf();
    private S state;
    private int checkpoint = -1;
```

三个设计点：

- **`REPLAY` 是类初始化时构造一次的 `Signal` 单例**，不带栈回溯，所以「用异常表达数据不足」的成本远低于 `new Exception()`；`replay.expect(REPLAY)` 顺手充当「别把别的异常吞了」的断言
- **`replayable`** 是包装累积区的特殊 `ByteBuf`，子类 `decode` 拿到的是它而不是原始 `in`；所有 `readXxx` 在越界时抛 `REPLAY`
- **`state` / `checkpoint`** 是给状态机解码准备的：`checkpoint(S state)` 等价于「记回卷点 + 换状态」

### Checkpoint Discipline

每轮循环的起点就把 `checkpoint` 重置为当前 `readerIndex`，因此即便从不显式调 `checkpoint()`，REPLAY 时也只会回卷到**本轮开始处**，不会重复解码整包。判活规则比父类多一个维度：

```java
                    if (outSize == out.size()) {
                        if (oldInputLength == in.readableBytes() && oldState == state) {
                            throw new DecoderException(
                                    StringUtil.simpleClassName(getClass()) + ".decode() must consume the inbound " +
                                    "data or change its state if it did not decode anything.");
                        } else {
                            // Previous data has been discarded or caused state transition.
                            // Probably it is reading on.
                            continue;
                        }
                    }
```

父类只看 `readableBytes` 是否变化，这里还要求 `oldState == state`：状态机解码允许「读了数据不产出」也允许「没读数据但推进状态」，条件是**消费数据或切换状态，二者至少做一件**。

回卷的代价是 `decode` 必须**幂等**：REPLAY 之后循环 `break`，本次已解出的消息照常传递，等下一包到达时 `decode` 会从检查点重新执行一遍。所以不能在 `decode` 里做累加型副作用——典型的错法是往集合里 `offer` 后再抛 REPLAY，正确做法是每轮先 `clear()`。

4.2.22 里还有一处细节：在把上一轮解出的消息 `fireChannelRead` 并 `out.clear()` 之后，会把 `outSize` 显式置 0。否则「已清空但 `outSize` 仍是旧值」会让紧接着的 `outSize == out.size()` 判断恒为假，判活就失效了。

### Input Close

`ReplayingDecoder` 重写了 `channelInputClosed`，因为关闭时不能再让 `replayable` 抛 REPLAY：它先调 `replayable.terminate()` 关掉「数据不足就抛」的行为，再照常走 `callDecode` / `decodeLast`，外层只保留一个 `catch (Signal replay)` 兜底。含义是：**连接关闭后剩下的半帧会被尽力解码一次，解不出就当数据不足，不再等待**。

### Cost

代价有两层：每次读操作都可能抛异常（`Signal` 很轻，但仍有 try/catch 与回卷开销），以及 `ReplayingDecoderByteBuf` 这层间接；好处是能用近乎阻塞式的写法表达复杂协议，字段长度不必反复判。

不需要状态机时 `extends ReplayingDecoder<Void>` 即可；但只要 `decode` 有副作用，就该换回普通 `ByteToMessageDecoder`——幂等性是这套机制的前提，不是可选项。

## Encoder

出站方向的难点不是「怎么把对象写成字节」，而是**谁分配 buffer、谁释放入参、promise 怎么完成**。三个问题答错任意一个，症状都是「内存泄漏」或「写完不回调」。

### MessageToByteEncoder

```java
public abstract class MessageToByteEncoder<I> extends ChannelOutboundHandlerAdapter {

    private final TypeParameterMatcher matcher;
    private final boolean preferDirect;
```

`matcher` 由 `TypeParameterMatcher.find(this, MessageToByteEncoder.class, "I")` 反射解析泛型实参得到，用来判断「这条消息是不是我该编码的」。四个构造器本质是 `preferDirect` 与「自动推断 vs 显式传 `Class`」的组合；子类写成匿名类或 lambda 时泛型信息会丢，必须走带 `Class` 的构造器。

### Allocate and Write

```java
    public void write(ChannelHandlerContext ctx, Object msg, ChannelPromise promise) throws Exception {
        ByteBuf buf = null;
        try {
            if (acceptOutboundMessage(msg)) {
                @SuppressWarnings("unchecked")
                I cast = (I) msg;
                buf = allocateBuffer(ctx, cast, preferDirect);
                try {
                    encode(ctx, cast, buf);
                } finally {
                    ReferenceCountUtil.release(cast);
                }

                if (buf.isReadable()) {
                    ctx.write(buf, promise);
                } else {
                    buf.release();
                    ctx.write(Unpooled.EMPTY_BUFFER, promise);
                }
                buf = null;
            } else {
                ctx.write(msg, promise);
            }
        } catch (EncoderException e) {
            throw e;
        } catch (Throwable e) {
            throw new EncoderException(e);
        } finally {
            if (buf != null) {
                buf.release();
            }
        }
    }
```

按执行顺序看五步：

1. **类型匹配**：`acceptOutboundMessage(msg)` 不匹配就原样 `ctx.write`，不做任何分配。这是「一个 pipeline 里串多个 encoder」能成立的原因。
2. **分配目标 buffer**：默认实现按 `preferDirect` 二选一：

   ```java
       protected ByteBuf allocateBuffer(ChannelHandlerContext ctx, @SuppressWarnings("unused") I msg,
                                  boolean preferDirect) throws Exception {
           if (preferDirect) {
               return ctx.alloc().ioBuffer();
           } else {
               return ctx.alloc().heapBuffer();
           }
       }
   ```

   注意是 `ioBuffer()` 而非 `directBuffer()`：`ioBuffer()` 会在能安全使用直接内存时才给 direct，否则退回 heap。子类重写它可以按消息预估大小给 `initialCapacity`，省掉扩容拷贝——这是 encoder 最划算的一处优化。
3. **编码并释放原消息**：`encode` 之后立刻 `ReferenceCountUtil.release(cast)`，且放在 `finally` 里，`encode` 抛异常也释放。**这意味着 `MessageToByteEncoder` 消费掉入参的引用**：业务侧 `writeAndFlush(msg)` 之后不能再碰 `msg`，更不能自己再 `release()`。
4. **空结果处理**：编码后 `buf` 不可读就释放它、改写一个 `Unpooled.EMPTY_BUFFER`。不能什么都不写——否则调用方拿到的 promise 永远不会完成。
5. **异常路径**：`buf != null` 时由最外层 `finally` 释放，避免 `encode` 中途抛异常导致泄漏；`buf = null` 这一句正是「成功写出后不再释放」的标记。

### MessageToMessageEncoder

消息到消息的转换，允许一对多：

```java
                    encode(ctx, cast, out);
                } catch (Throwable th) {
                    ReferenceCountUtil.safeRelease(cast);
                    PlatformDependent.throwException(th);
                }
                ReferenceCountUtil.release(cast);

                if (out.isEmpty()) {
                    throw new EncoderException(
                            StringUtil.simpleClassName(this) + " must produce at least one message.");
                }
```

`encode` 抛异常时先 `safeRelease(cast)` 再把异常抛出去，保证入参不泄漏；产出为空则直接抛 `EncoderException`，因为「编码成功但什么都没产出」一定是实现错误。

多条消息的写出策略：

```java
                    final int sizeMinusOne = out.size() - 1;
                    if (sizeMinusOne == 0) {
                        ctx.write(out.getUnsafe(0), promise);
                    } else if (sizeMinusOne > 0) {
                        // Check if we can use a voidPromise for our extra writes to reduce GC-Pressure
                        // See https://github.com/netty/netty/issues/2525
                        if (promise == ctx.voidPromise()) {
                            writeVoidPromise(ctx, out);
                        } else {
                            writePromiseCombiner(ctx, out, promise);
                        }
                    }
```

单条直接转发原始 promise；多条时如果调用方给的是 `voidPromise`（根本不关心结果），就全部用同一个 void promise 写，省掉 `PromiseCombiner` 的分配；否则用 `PromiseCombiner` 把多个 promise 聚合成一个——这样调用方拿到的 `ChannelFuture` 仍然代表「这批消息都写完」。

4.2.22 里的 `PromiseCombiner` 是带 executor 构造的（`new PromiseCombiner(ctx.executor())`），聚合后的完成通知会落在正确的 EventLoop 上，而不是「谁最后一个完成就在谁的线程里触发」。另外这个类攒中间结果的容器用的是池化的 `CodecOutputList`，不是 `ArrayList`。

## Duplex Codecs

`ByteToMessageCodec<I>` 与 `MessageToMessageCodec<INBOUND_IN, OUTBOUND_IN>` 都是 `ChannelDuplexHandler`，内部各持一个匿名解码器与一个匿名编码器；外层把 `decode` / `encode` 抽象方法转发给它们。差别只有一处：

- `ByteToMessageCodec` 的两个内层构造器都调 `ensureNotSharable()`，因此外层永远不可共享
- `MessageToMessageCodec` 的两个内层把 `isSharable()` 委托给外层，外层标 `@Sharable` 时内层跟着生效

选择建议：编解码参数强对称（同一套魔数、版本、长度约定）时用双工基类，写在一处就不会出现「解码侧 `lengthAdjustment` 与编码侧不一致」这类错位；但一旦两侧生命周期不同（例如入站要状态机、出站无状态），拆成两个单向 handler 反而更清楚，也更容易单独共享。

## MessageAggregator

HTTP 的「一个逻辑消息被切成一串」（`HttpRequest` + N 个 `HttpContent` + `LastHttpContent`）由聚合器重新拼起来。它在帧解码之上再做一层：帧解码器保证「每个 HTTP 块是完整的一段」，聚合器负责把这一串块变回一个整体。

聚合过程三步：

1. start 消息到达时建 `CompositeByteBuf`，组件上限 `maxCumulationBufferComponents`（`DEFAULT_MAX_COMPOSITEBUFFER_COMPONENTS = 1024`）
2. 后续 content 依次追加，只在 `isReadable()` 时占一个组件
3. 判定为 last 消息时收尾，把完整消息放进 `out`

长度守卫发生在每次追加之前：

```java
            @SuppressWarnings("unchecked")
            final C m = (C) msg;
            // Handle oversized message.
            if (content.readableBytes() > maxContentLength - m.content().readableBytes()) {
                // By convention, full message type extends first message type.
                @SuppressWarnings("unchecked")
                S s = (S) currentMessage;
                invokeHandleOversizedMessage(ctx, s);
                return;
            }
```

这个比较用的是**减法**而不是「累加后再比」：`content.readableBytes() > maxContentLength - m.content().readableBytes()` 等价于「加上这一块就超了」，但避免了把 `maxContentLength + 1` 这种边界写成两处判断。`invokeHandleOversizedMessage` 把超限处理交给子类：

- `HttpObjectAggregator` 覆写的 `newContinueResponse` 按 `content-length` 决定回 `100 Continue` 还是 `413`，三个响应常量（`CONTINUE` / `TOO_LARGE` / `TOO_LARGE_CLOSE`）在类初始化时就构造好，超限路径不必临时拼响应

`maxContentLength` 是内存上界而不是业务上界：聚合用的是 `CompositeByteBuf`，在超限之前不会主动拒绝，所以这个值要按**峰值**而不是平均值设。

## CodecOutputList

编解码是最热的路径，每次 `channelRead` / `write` 都要一个临时 `List` 装结果。用 `ArrayList` 会产生大量短命对象与扩容拷贝，所以这里用池化实现：

```java
final class CodecOutputList extends AbstractList<Object> implements RandomAccess {

    private static final CodecOutputListRecycler NOOP_RECYCLER = new CodecOutputListRecycler() {
        @Override
        public void recycle(CodecOutputList object) {
            // drop on the floor and let the GC handle it.
        }
    };
```

```java
    private static final FastThreadLocal<CodecOutputLists> CODEC_OUTPUT_LISTS_POOL =
            new FastThreadLocal<CodecOutputLists>() {
                @Override
                protected CodecOutputLists initialValue() throws Exception {
                    // 16 CodecOutputList per Thread are cached.
                    return new CodecOutputLists(16);
                }
            };
```

池子是**每线程 16 个**实例、每个内部数组初始容量 16。池子取空时不阻塞，而是降级成一个不回收的临时实例：

```java
        public CodecOutputList getOrCreate() {
            if (count == 0) {
                // Return a new CodecOutputList which will not be cached. We use a size of 4 to keep the overhead
                // low.
                return new CodecOutputList(NOOP_RECYCLER, 4);
            }
```

`NOOP_RECYCLER` 让这个降级实例的 `recycle()` 变成空操作，直接交给 GC——既不会污染池子，也不至于因为池空而抛异常。

三个 API 细节：

- **`clear()` 只把 `size` 置 0，不清空数组引用**，因为紧接着就要复用；`recycle()` 才把引用清掉，防止对象被池长期持有
- **`getUnsafe(int)`** 跳过边界检查，配合已知的 `size` 使用——`MessageToMessageEncoder` 正是用它逐条写出
- **`insertSinceRecycled()`** 记录「自上次 `recycle()` 以来有没有真的插入过元素」，`ByteToMessageDecoder.channelRead` 用它累积 `firedChannelRead`，从而在关闭自动读时判断本轮是否真的有消息传给下游

用 `FastThreadLocal` 池而不是 `Recycler` 对象池，是因为它的生命周期严格限制在单次调用栈内，不需要跨线程回收、也不需要「被别的线程回收」的兜底逻辑。

## Version Changes

| 主题 | 4.2.22 现状 | 旧资料 / 旧认知 |
| :--- | :--- | :--- |
| 模块位置 | 基类在 `netty-codec-base`，`netty-codec` 仅聚合 | 认为在 `netty-codec` |
| 累积策略 | 三个实现，新增 `AdaptiveCumulator`（必须显式启用） | 只有 MERGE / COMPOSITE 两个 |
| 重入保护 | `inputMessages` 队列 + `decodeState` 三态，重入不抛异常 | 认为重入会抛异常或直接丢弃 |
| `ReplayingDecoder` 判活 | 每轮开始记 `checkpoint`，flush 后显式 `outSize = 0` | 只比较 `readableBytes` |
| 超长帧丢弃 | `bytesToDiscard` / `tooLongFrameLength` 均为 `long` | 按 `int` 理解 |
| 多消息出站 | `CodecOutputList` 池化容器 + `PromiseCombiner(ctx.executor())` | `ArrayList` + 无参 `PromiseCombiner` |
| 分隔符解码器 | 带 `maxFrameLength` 上限，行协议场景内部委派 `LineBasedFrameDecoder` | 只当作「无限扫描直到找到分隔符」 |

> [!NOTE]
>
> 右列是旧资料与旧笔记里的常见说法，本机没有 4.1 源码，**无法逐字复核**，只能作为「读旧文时的对照」使用；左列全部可在 4.2.22 源码中直接查证。

## Pitfalls

- **不要在 `ByteToMessageDecoder` 子类上加 `@Sharable`**：构造器就 `ensureNotSharable()`，因为它持有连接级 `cumulation`
- **不要在 `decode()` 里阻塞或做耗时操作**：它跑在 EventLoop 线程上，会拖住同一线程上的所有连接；需要阻塞就配一个带独立 executor 的 handler
- **`decode()` 读了数据却没产出、也没推进状态，等于白跑**：父类会 `break`（不会死循环）但每轮都白跑一遍；`ReplayingDecoder` 上更严格，既不消费也不换状态直接抛 `DecoderException`
- **`decode()` 产出了消息却不移动 readerIndex 会抛异常**：`callDecode` 里 `out` 非空且 `readableBytes` 未变即触发
- **`LengthFieldBasedFrameDecoder` 交出的帧必须释放**：`extractFrame` 返回 `retainedSlice`，不放会让累积区 `refCnt() > 1`，`discardSomeReadBytes` 失效，内存只涨不降
- **超长帧不能只靠 `failFast` 兜**：即便抛了 `TooLongFrameException`，连接通常已经不可用，应配 `ChannelFutureListener.CLOSE` 或直接 `ctx.close()`
- **`MessageToByteEncoder` 会释放入参**：`write` 之后不要再碰消息对象，也不要重复 `release()`
- **`encode` 后 buffer 为空要写 `EMPTY_BUFFER`**：什么都不写会让 promise 永不完成，表现为调用方永久挂起
- **`HttpObjectAggregator` 的 `maxContentLength` 要按峰值设**：聚合用 `CompositeByteBuf`，超限前不拒绝，按平均值设会被单个大请求打穿

## Links

- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [ByteBuf](/docs/CS/Framework/Netty/ByteBuf.md)
- [ChannelHandler](/docs/CS/Framework/Netty/ChannelHandler.md)
- [HTTP / WebSocket / TLS 协议栈](/docs/CS/Framework/Netty/Protocol.md)
- [内存池](/docs/CS/Framework/Netty/memory.md)
- [Bootstrap](/docs/CS/Framework/Netty/Bootstrap.md)

## References

1. [Netty 4.2 Javadoc - ByteToMessageDecoder](https://netty.io/4.2/api/io/netty/handler/codec/ByteToMessageDecoder.html)
2. [Netty 4.2 Javadoc - LengthFieldBasedFrameDecoder](https://netty.io/4.2/api/io/netty/handler/codec/LengthFieldBasedFrameDecoder.html)
3. [Netty 4.2 Javadoc - ReplayingDecoder](https://netty.io/4.2/api/io/netty/handler/codec/ReplayingDecoder.html)
4. [Netty 4.2 Javadoc - MessageToByteEncoder](https://netty.io/4.2/api/io/netty/handler/codec/MessageToByteEncoder.html)
5. [Netty Source (GitHub)](https://github.com/netty/netty)
