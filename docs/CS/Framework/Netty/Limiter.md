## Introduction

Netty 的「限流」指**流量整形（Traffic Shaping）**：对读写带宽做限速，让单位时间内通过的字节数不超过设定速率。它由 `AbstractTrafficShapingHandler` 实现，放进 pipeline 就对经过的字节流生效。

先和另一类「限流」划清界限：

- **流量整形（本页）**：限制**字节/秒**，在网络读写层生效，单位 B/s。手段是**延迟**，不丢消息
- **应用层限流（QPS）**：限制单位时间请求数，令牌桶 / 漏桶属于算法层面（见 [RateLimiter](/docs/CS/SE/RateLimiter.md)）

它**不是令牌桶**：没有桶、没有令牌实体，而是每次读写时算一个「还要等多少毫秒」，用定时任务把这次读写推迟到那个时刻。

## The Three Handlers

<div style="text-align: center;">

![两条路径：读靠先不读，写靠排队](./img/limiter-two-paths.svg)

</div>

<p style="text-align: center;">图 1. 两条路径：左列入站的落点是「关自动读 + 定时重开」，右列出站的落点是「进队列 + 定时放行」；两条都不丢消息。</p>

| 类 | 计数范围 | 可写性位下标 |
| :--- | :--- | :--- |
| `ChannelTrafficShapingHandler` | 单 channel | 1（`CHANNEL_DEFAULT_USER_DEFINED_WRITABILITY_INDEX`） |
| `GlobalTrafficShapingHandler` | 整个 handler 实例下的所有 channel | 2（`GLOBAL_DEFAULT_USER_DEFINED_WRITABILITY_INDEX`） |
| `GlobalChannelTrafficShapingHandler` | 全局 + 每 channel 双份计数 | 3（`GLOBALCHANNEL_DEFAULT_USER_DEFINED_WRITABILITY_INDEX`） |

三个下标**必须互不相同**。`ChannelOutboundBuffer` 的 `unwritable` 是一个 `int` 位图，两个 handler 用了同一个下标就会互相清掉对方的位，表现为「限速莫名失效」。`userDefinedWritabilityIndex()` 是给子类覆写的钩子，构造函数里取一次存到 final 字段。

## Knobs

| 参数 | 默认值 | 含义 |
| :--- | :--- | :--- |
| `writeLimit` / `readLimit` | `0` | B/s，**0 表示不限制** |
| `checkInterval` | `1000` ms | 计数器的采样窗口 |
| `maxTime` | `15000` ms | 单次等待的上限 |
| `maxWriteDelay` | `4 * 1000` ms | 排队延迟超过它就降可写性 |
| `maxWriteSize` | `4 * 1024 * 1024` B | 单 channel 排队字节超过它就降可写性 |
| `maxGlobalWriteSize` | `DEFAULT_MAX_SIZE * 100` = 400 MB | 全局排队字节上限 |
| `MINIMAL_WAIT` | `10` ms | 小于这个等待就干脆不等 |

`maxGlobalWriteSize` 的计算写得很直白：`DEFAULT_MAX_SIZE * 100`，也就是 4 MB 乘 100。改 `maxWriteSize` 不会连带改它——两个是独立字段。

## Read Path

入站的限速手段不是「拒绝读」，而是**先不读**：

```java
    public void channelRead(final ChannelHandlerContext ctx, final Object msg) throws Exception {
        long size = calculateSize(msg);
        long now = TrafficCounter.milliSecondFromNano();
        if (size > 0) {
            // compute the number of ms to wait before reopening the channel
            long wait = trafficCounter.readTimeToWait(size, readLimit, maxTime, now);
            wait = checkWaitReadTime(ctx, wait, now);
            if (wait >= MINIMAL_WAIT) { // At least 10ms seems a minimal
                // time in order to try to limit the traffic
                // Only AutoRead AND HandlerActive True means Context Active
                Channel channel = ctx.channel();
                ChannelConfig config = channel.config();
                if (logger.isDebugEnabled()) {
                    logger.debug("Read suspend: " + wait + ':' + config.isAutoRead() + ':'
                            + isHandlerActive(ctx));
                }
                if (config.isAutoRead() && isHandlerActive(ctx)) {
                    config.setAutoRead(false);
                    channel.attr(READ_SUSPENDED).set(true);
                    // Create a Runnable to reactive the read if needed. If one was create before it will just be
                    // reused to limit object creation
                    Attribute<Runnable> attr = channel.attr(REOPEN_TASK);
                    Runnable reopenTask = attr.get();
                    if (reopenTask == null) {
                        reopenTask = new ReopenReadTimerTask(ctx);
                        attr.set(reopenTask);
                    }
                    ctx.executor().schedule(reopenTask, wait, TimeUnit.MILLISECONDS);
                    if (logger.isDebugEnabled()) {
                        logger.debug("Suspend final status => " + config.isAutoRead() + ':'
                                + isHandlerActive(ctx) + " will reopened at: " + wait);
                    }
                }
            }
        }
        informReadOperation(ctx, now);
        ctx.fireChannelRead(msg);
    }
```

四个要点：

- **当前这条消息照常往下传**（`ctx.fireChannelRead(msg)`），被推迟的是**下一条**。所以读限速不会让已经收到的数据卡在这层
- **`wait < 10ms` 直接放行**：为几 KB 数据起一个定时任务，调度开销比省下的带宽更贵
- **必须同时满足 `isAutoRead()` 与 `isHandlerActive(ctx)`** 才挂起。否则说明用户自己关了自动读，或者是 handler 已移除——这时贸然 `setAutoRead(true)` 会破坏用户的配置
- **`ReopenReadTimerTask` 缓存在 channel 属性上**：同一 channel 反复挂起时复用同一个 Runnable，省掉每次分配一个定时任务对象

重开读的动作在到点后执行：

```java
        @Override
        public void run() {
            Channel channel = ctx.channel();
            ChannelConfig config = channel.config();
            if (!config.isAutoRead() && isHandlerActive(ctx)) {
                // If AutoRead is False and Active is True, user make a direct setAutoRead(false)
                // Then Just reset the status
                if (logger.isDebugEnabled()) {
                    logger.debug("Not unsuspend: " + config.isAutoRead() + ':' +
                            isHandlerActive(ctx));
                }
                channel.attr(READ_SUSPENDED).set(false);
            } else {
                // Anything else allows the handler to reset the AutoRead
                if (logger.isDebugEnabled()) {
                    if (config.isAutoRead() && !isHandlerActive(ctx)) {
                        if (logger.isDebugEnabled()) {
                            logger.debug("Unsuspend: " + config.isAutoRead() + ':' +
                                    isHandlerActive(ctx));
                        }
                    } else {
                        if (logger.isDebugEnabled()) {
                            logger.debug("Normal unsuspend: " + config.isAutoRead() + ':'
                                    + isHandlerActive(ctx));
                        }
                    }
                }
                channel.attr(READ_SUSPENDED).set(false);
                config.setAutoRead(true);
                channel.read();
            }
```

`READ_SUSPENDED` 这个属性是「这次挂起是我做的」的标记：如果到点时发现用户已经把 `autoRead` 关掉了，就只清标记、**不恢复**，把控制权还给人。

### What Read Limiting Really Does

关掉自动读之后，数据并不会消失——它留在**内核接收缓冲区**里，TCP 接收窗口随之缩小，对端自然会发慢。所以读限速的底气不在 Netty 里，而在 TCP 的流量控制。这条反压链在中间有大缓冲代理时会被拉长甚至断开，那时读限速基本失效；**真正在本进程内截流的是写限速**。

## Write Path

出站的限速是「排队 + 定时放行」，入口在 `submitWrite`：

```java
    void submitWrite(final ChannelHandlerContext ctx, final Object msg,
            final long size, final long delay, final long now,
            final ChannelPromise promise) {
        final ToSend newToSend;
        // write order control
        synchronized (this) {
            if (delay == 0 && messagesQueue.isEmpty()) {
                trafficCounter.bytesRealWriteFlowControl(size);
                ctx.write(msg, promise);
                return;
            }
            newToSend = new ToSend(delay + now, msg, promise);
            messagesQueue.addLast(newToSend);
            queueSize += size;
            checkWriteSuspend(ctx, delay, queueSize);
        }
        final long futureNow = newToSend.relativeTimeAction;
        ctx.executor().schedule(new Runnable() {
            @Override
            public void run() {
                sendAllValid(ctx, futureNow);
            }
        }, delay, TimeUnit.MILLISECONDS);
    }
```

- **快路径只在「不需要等」且「队列为空」时成立**：还没排队就 `ctx.write` 直接出去
- **`delay == 0` 但队列非空也必须入队**：否则这条会插到前面已排队的消息之前，**写顺序被破坏**。这是本页最容易读漏的一条——限速器顺便承担了保序职责
- **`queueSize` 累计的是排队字节**，超限就调 `checkWriteSuspend`
- 每次都起一个 `sendAllValid` 定时任务，到点批量放行

### Writability

<div style="text-align: center;">

![isWritable() 的四个位](./img/limiter-writable-bits.svg)

</div>

<p style="text-align: center;">图 2. 可写性位图：`unwritable` 是 int 位图，任一位为 1 就不可写；水位线、Channel 级、Global 级各有主人，彼此不感知。</p>

```java
    void setUserDefinedWritability(ChannelHandlerContext ctx, boolean writable) {
        ChannelOutboundBuffer cob = ctx.channel().unsafe().outboundBuffer();
        if (cob != null) {
            cob.setUserDefinedWritability(userDefinedWritabilityIndex, writable);
        }
    }

    /**
     * Check the writability according to delay and size for the channel.
     * Set if necessary setUserDefinedWritability status.
     * @param delay the computed delay
     * @param queueSize the current queueSize
     */
    void checkWriteSuspend(ChannelHandlerContext ctx, long delay, long queueSize) {
        if (queueSize > maxWriteSize || delay > maxWriteDelay) {
            setUserDefinedWritability(ctx, false);
        }
    }
    /**
     * Explicitly release the Write suspended status.
     */
    void releaseWriteSuspended(ChannelHandlerContext ctx) {
        setUserDefinedWritability(ctx, true);
    }
```

- **降可写性的条件**：排队字节超 `maxWriteSize`，或排队延迟超 `maxWriteDelay`
- **恢复时要等队列真的清空**（`releaseWriteSuspended` 在 `sendAllValid` 尾部调用），不是「降到阈值以下」就立刻恢复，避免抖动
- **写入器的水位线位（bit 0）与整形器的位彼此不感知**：`isWritable()` 是「四位全 0 才为真」，所以业务只查 `channel.isWritable()` 即可，不用自己判断是谁压的

### What Counts as Size

```java
    protected long calculateSize(Object msg) {
        if (msg instanceof ByteBuf) {
            return ((ByteBuf) msg).readableBytes();
        }
        if (msg instanceof ByteBufHolder) {
            return ((ByteBufHolder) msg).content().readableBytes();
        }
        if (msg instanceof FileRegion) {
            return ((FileRegion) msg).count();
        }
        return -1;
    }
```

**返回 `-1` 表示「不算大小、完全不限速」**。`channelRead` 里用 `size > 0` 判断，所以任何不是 `ByteBuf` / `ByteBufHolder` / `FileRegion` 的消息（比如已经解码成 POJO 的对象）都会**绕过整形**。这是排查「配了限速但没效果」时要先看的一条：整形器必须放在**字节还在**的位置——通常在 `ByteToMessageDecoder` 之前、`MessageToByteEncoder` 之后。

## Wait Formula

<div style="text-align: center;">

![还要等多久](./img/limiter-wait-formula.svg)

</div>

<p style="text-align: center;">图 3. 一条时间轴上的三个量：这批字节本该花的时间、窗口里已经过去的时间、上次没还完的欠账。</p>

```java
    public long readTimeToWait(final long size, final long limitTraffic, final long maxTime, final long now) {
        bytesRecvFlowControl(size);
        if (size == 0 || limitTraffic == 0) {
            return 0;
        }
        final long lastTimeCheck = lastTime.get();
        long sum = currentReadBytes.get();
        long localReadingTime = readingTime;
        long lastRB = lastReadBytes;
        final long interval = now - lastTimeCheck;
        long pastDelay = Math.max(lastReadingTime - lastTimeCheck, 0);
        if (interval > AbstractTrafficShapingHandler.MINIMAL_WAIT) {
            // Enough interval time to compute shaping
            long time = sum * 1000 / limitTraffic - interval + pastDelay;
            if (time > AbstractTrafficShapingHandler.MINIMAL_WAIT) {
                if (logger.isDebugEnabled()) {
                    logger.debug("Time: " + time + ':' + sum + ':' + interval + ':' + pastDelay);
                }
                if (time > maxTime && now + time - localReadingTime > maxTime) {
                    time = maxTime;
                }
                readingTime = Math.max(localReadingTime, now + time);
                return time;
            }
            readingTime = Math.max(localReadingTime, now);
            return 0;
        }
```

四个量：

1. **`sum * 1000 / limitTraffic`**：本窗口累计的字节按限速「本该花多少毫秒」。`sum` 已经把本次 `size` 算进去了（方法第一行 `bytesRecvFlowControl(size)` 就加了），所以不是「减去本批之前的历史」
2. **`- interval`**：窗口里已经过去的时间，从「本该花的」里扣掉，剩下的才是要等
3. **`+ pastDelay`**：上一次算出还没走完的欠账。结算时把它并进目标时刻，欠账不会凭空消失
4. **`maxTime` 截断**：`time > maxTime && now + time - localReadingTime > maxTime` 同时成立才截。第二个条件是防「反复截断」——把当前进度也算进去，避免每次都重新从 `maxTime` 起算导致永远走不动

窗口太短时走后半段：

```java
        // take the last read interval check to get enough interval time
        long lastsum = sum + lastRB;
        long lastinterval = interval + checkInterval.get();
        long time = lastsum * 1000 / limitTraffic - lastinterval + pastDelay;
```

原因是「刚 reset 完，`interval` 还不足 10ms」，此时拿**上一个窗口的字节数与时长**一起并进来，否则每次结算完都会「忘记」上一窗口的突发，限速形同虚设。

`writeTimeToWait` 与它形状完全对称，只是换 `writtenBytes` 计数器——**读方向和写方向是同一个公式的两个实例**。

## TrafficCounter

`TrafficCounter` 做窗口采样，每个窗口结束时把累计值折算成瞬时速率：

- `currentReadBytes` / `currentWrittenBytes`：本窗口的原子计数，热路径只碰它
- `cumulativeReadBytes` / `cumulativeWrittenBytes`：全程累计，给监控用
- `lastTime` + `lastReadBytes` / `lastWrittenBytes`：上一次结算的快照，就是上面公式里的 `lastRB`
- `readingTime` / `lastReadingTime`：欠账的落点，`pastDelay` 从这里算
- `checkInterval` 放到 `AtomicLong` 里，运行期可改

还有一个细节：`bytesRealWriteFlowControl(size)` 是在**真正写出去**的时候才计数的，而不是入队时。所以 `currentWrittenBytes` 反映的是「实际已发送」，排队中的字节不算进去——否则限速会把「排队量」也算成「已发送量」，越排越慢，最后卡死。

`TrafficCounter` 启动时可能带一个 `monitor` 定时任务，周期性 `reset()` 并输出日志；`stop()` 会取消它。

## Global vs Channel

| 维度 | `ChannelTrafficShapingHandler` | `GlobalTrafficShapingHandler` |
| :--- | :--- | :--- |
| 计数器 | 每 channel 一个 | 实例内共享一个 |
| 排队 | 每 channel 一个 `messagesQueue` | 每 channel 一个队列，但 `queuesSize` 全局累计 |
| 降可写性 | 只看本 channel 的 `queueSize` 与 `delay` | 另加全局 `queuesSize > maxGlobalWriteSize` |
| 适用 | 单连接限速 | 整机出口限速 |

`GlobalTrafficShapingHandler` 在全局超限时会把**新连接**也挂起（`writeSuspendedChannel` 集合），这样压力不会继续堆到新连接上。

`GlobalChannelTrafficShapingHandler` 是两者的叠加：全局一份、每 channel 一份，两份都参与判定；可写性下标固定用 3。

## Pitfalls

- **把整形器放在 codec 之后**：消息已经是 POJO，`calculateSize` 返回 `-1`，整层静默不生效
- **同一个 pipeline 里放两个整形器而没改 `userDefinedWritabilityIndex`**：默认都是 1（Channel 级），一个释放位就把另一个的挂起清掉
- **以为读限速能压住对端**：它靠 TCP 窗口；中间有代理缓冲时反压链会断
- **`writeLimit` 配成很小的值**：每次等待都远超 `MINIMAL_WAIT`，每批写都要起一个定时任务，调度开销把省下的带宽吃掉
- **只看 `maxWriteSize` 不看 `maxGlobalWriteSize`**：单连接限速正常，整机仍可能被几千条连接堆爆内存
- **期望 `channelWritabilityChanged` 每次写都触发**：它只在 `false ↔ true` 翻转时触发
- **在 `handlerRemoved` 之后还指望自动恢复读**：`ReopenReadTimerTask` 里会检查 `isHandlerActive(ctx)`，handler 走了就不恢复

## Links

- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [ChannelHandler](/docs/CS/Framework/Netty/ChannelHandler.md)
- [ByteBuf](/docs/CS/Framework/Netty/ByteBuf.md)
- [Channel](/docs/CS/Framework/Netty/Channel.md)
- [RateLimiter](/docs/CS/SE/RateLimiter.md)
- [Framework 总索引](/docs/CS/Framework/README.md)

## References

1. [Netty 4.2 Javadoc - AbstractTrafficShapingHandler](https://netty.io/4.2/api/io/netty/handler/traffic/AbstractTrafficShapingHandler.html)
2. [Netty 4.2 Javadoc - TrafficCounter](https://netty.io/4.2/api/io/netty/handler/traffic/TrafficCounter.html)
3. [Netty 4.2 Javadoc - ChannelTrafficShapingHandler](https://netty.io/4.2/api/io/netty/handler/traffic/ChannelTrafficShapingHandler.html)
4. [Netty Source (GitHub)](https://github.com/netty/netty)
