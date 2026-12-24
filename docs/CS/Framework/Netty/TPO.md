## Introduction

`TPO` 是本仓库里的历史文件名，内容是 **TCP Fast Open（TFO）在 Netty 中的支持**。TCP 协议侧的握手细节、Fast Open Cookie 选项（Kind = 34）、TFO 的重传策略见 [TCP Fast Open](/docs/CS/CN/TCP/TCP.md?id=fast-open)。

一句话回忆 TFO 要解决什么：标准三次握手完成之前，应用的字节不准上车，短连接每次都得白付一个 RTT。TFO 允许客户端在**拿到 Cookie 之后**，把数据直接塞进 SYN 段一起走，把「握手 + 首包」压成一个往返。**首次连接仍要走普通三次握手**，顺带领一张 Cookie。

Netty 这一侧的全部工程量，就是把「数据在连接建立之前就发出去」这件事在 epoll 的异步 connect 流程里摆平——难点不在发，而在发完之后**谁负责把已经发出的字节从缓冲区里摘掉**。

## Where TFO Lives

TFO 只在 **native epoll transport** 上可用，`NioChannel` 完全忽略这个选项：

- 选项定义在 `transport-classes-epoll` 的 `EpollChannelOption`（4.2 起已迁到公共的 `ChannelOption`）
- 真正下发到内核靠 JNI：`transport-native-epoll`
- 是否可用由 `/proc/sys/net/ipv4/tcp_fastopen` 的位掩码决定，**运行时读一次、缓存在静态字段**

所以 `NioServerSocketChannel` + `TCP_FASTOPEN` 是「配了也不报错、就是不生效」的静默失效，排查时要先确认 transport 类型。

## Options

### Option Names

| 选项 | 类型 | 语义 | 生效侧 |
| :--- | :--- | :--- | :--- |
| `ChannelOption.TCP_FASTOPEN` | `Integer` | 允许同时处于「已收 SYN+data、尚未完成握手」状态的连接数上限 | 服务端 |
| `ChannelOption.TCP_FASTOPEN_CONNECT` | `Boolean` | 让客户端在 connect 时就走 TFO | 客户端 |

4.2 把这两个选项从 `EpollChannelOption` **上移**到了 `ChannelOption`，`EpollChannelOption` 里保留的只是过期别名：

- `EpollChannelOption.TCP_FASTOPEN` 的 javadoc 写着 `@deprecated Use {@link ChannelOption#TCP_FASTOPEN} instead.`
- `EpollChannelOption.TCP_FASTOPEN_CONNECT` 同理
- 上移的理由是让 `SslHandler` 这类**不依赖 epoll 包**的 handler 也能读到它——见下面的客户端一节

`TCP_FASTOPEN` 的整数值不是「开关」，而是**待处理请求阈值**。内核拿它当安全阀：超过这个数量的半开 TFO 连接会被丢弃，避免 SYN 洪泛借 TFO 打穿服务端。

### Availability Checks

内核把 TFO 能力编码成一个位掩码：bit 0 是客户端模式，bit 1 是服务端模式。

```java
    private static final int TFO_ENABLED_CLIENT_MASK = 0x1;
    private static final int TFO_ENABLED_SERVER_MASK = 0x2;
    private static final int TCP_FASTOPEN_MODE = tcpFastopenMode();
```

`tcpFastopenMode()` 是 JNI 方法（声明在 `NativeStaticallyReferencedJniMethods`），读的就是 `/proc/sys/net/ipv4/tcp_fastopen`。两个布尔开关按位与出来：

```java
    static final boolean IS_SUPPORTING_TCP_FASTOPEN_CLIENT =
            (TCP_FASTOPEN_MODE & TFO_ENABLED_CLIENT_MASK) == TFO_ENABLED_CLIENT_MASK;
```

- `IS_SUPPORTING_TCP_FASTOPEN_CLIENT`：客户端可发 SYN+data
- `IS_SUPPORTING_TCP_FASTOPEN_SERVER`：服务端可接受 SYN+data
- `IS_SUPPORTING_TCP_FASTOPEN`：两者取或

对应的公开查询接口在 `Epoll` 上（`isTcpFastOpenClientSideAvailable()` / `isTcpFastOpenServerSideAvailable()`），实现是 `isAvailable() && Native.IS_SUPPORTING_TCP_FASTOPEN_*`——**先判断 epoll 本身可用**，再判断内核位。

注意这三个都是 `static final`，类初始化时定死。**运行中改 sysctl 不会让 JVM 认账**，必须重启。

## Server Side

<div style="text-align: center;">

![服务端与客户端各自在哪儿动手](./img/tpo-two-sides.svg)

</div>

<p style="text-align: center;">图 1. 两侧落点：服务端在 `bind` 时就把阈值交给内核，客户端则在 `connect` 之前先把首包写进 outbound buffer，两者不在同一阶段。</p>

服务端只有一个动作，位置很关键——**`listen` 之前**：

```java
    @Override
    protected void doBind(SocketAddress localAddress) throws Exception {
        super.doBind(localAddress);
        final int tcpFastopen;
        if (IS_SUPPORTING_TCP_FASTOPEN_SERVER && (tcpFastopen = config.getTcpFastopen()) > 0) {
            socket.setTcpFastOpen(tcpFastopen);
        }
        socket.listen(config.getBacklog());
        active = true;
        // We now listen for new connections, submit the ops so we receive events.
        submitCurrentOps();
    }
```

三个细节：

- **顺序不可换**。`setTcpFastOpen` 必须在 `listen` 之前，否则内核已经把监听套接字建好，socket 选项不再回头生效。`EpollServerChannelConfig.setTcpFastopen` 的 javadoc 明写了这句：`This has to be set before doing listen on the socket otherwise this takes no effect.`
- **`> 0` 才下发**。配 0 等于关闭，不会去调 JNI
- **不支持时不报错**。`IS_SUPPORTING_TCP_FASTOPEN_SERVER` 为假就直接跳过，`bind` 照常成功——这是 TFO 一贯的「优雅降级」姿态

阈值本身用 `checkPositiveOrZero` 校验，负数会在调用 `setTcpFastopen` 时抛出来，而不是等到 `bind`。

## Client Side

### The Connect Path

客户端比服务端复杂得多，因为要处理两种结局：**有 Cookie（真的走了 TFO）** 和 **没 Cookie（退化成普通 connect）**。

```java
    @Override
    boolean doConnect0(SocketAddress remote) throws Exception {
        if (IS_SUPPORTING_TCP_FASTOPEN_CLIENT && config.isTcpFastOpenConnect()) {
            ChannelOutboundBuffer outbound = unsafe().outboundBuffer();
            outbound.addFlush();
            Object curr;
            if ((curr = outbound.current()) instanceof ByteBuf) {
                ByteBuf initialData = (ByteBuf) curr;
                // If no cookie is present, the write fails with EINPROGRESS and this call basically
                // becomes a normal async connect. All writes will be sent normally afterwards.
                long localFlushedAmount = doWriteOrSendBytes(
                        initialData, (InetSocketAddress) remote, true);
                if (localFlushedAmount > 0) {
                    // We had a cookie and our fast-open proceeded. The written data is removed once the connect
                    // is complete, then we continue with normal TCP operation.
                    fastOpenDataSent(outbound, initialData, localFlushedAmount);
                    return true;
                }
            }
        }
        return super.doConnect0(remote);
    }
```

- **`outbound.current()` 必须是 `ByteBuf`**。若队列头是 `FileRegion` 或已被别的 handler 包装，就不走 TFO，直接退化
- **`outbound.addFlush()` 是借用**：先让 outbound buffer 把这批数据算作「已提交待写」，`doWriteOrSendBytes` 才有东西可取
- **`localFlushedAmount > 0` 是唯一成功信号**。返回 0 说明内核没让我们发（无 Cookie、或 sysctl 关了客户端模式），此时**数据还在缓冲区里**，接着走 `super.doConnect0` 的普通路径
- **成功后 `return true`**：告诉上层「连接已经在进行中，别再来一次」

### Bookkeeping After the Send

TFO 把「数据已发送」和「连接已建立」两个时刻拆开了，于是必须记住**哪一段字节是提前发出去的**：

- `fastOpenDataSent(outbound, initialData, localFlushedAmount)` 把这段字节的**长度**记在 channel 上（`AbstractEpollChannel` 的字段），并把它从 `ChannelOutboundBuffer` 的待写计数里扣掉——否则这条数据会既算「已发」又算「待发」，`isWritable()` 永远不恢复
- 连接完成时（`AbstractEpollChannel` 里 connect 回调的成功分支）调用 `removeFastOpenData()`，把这段字节真正从缓冲区摘除
- 连接失败时**不能**把这段算作写失败——它可能压根没上车，也可能上车了但对端没收到
- `EpollSocketChannelUnsafe.prepareToClose()` 里再调一次 `removeFastOpenData()`，注释写着 `The initial data that was sent by TCP_FASTOPEN_CONNECT must not be failed when closing.`。**关闭流程不能把它当作「未写完的失败数据」去 fail 掉 promise**，否则业务会收到一个假的写失败

这条「谁扣账」的链路是 TFO 在 Netty 里最容易出 bug的地方，也是 4.2 相对旧版本改动集中的地方。

### TLS Handshake Before Connect

4.2 里 `SslHandler` 也认识这个选项，为的是让 ClientHello 挤进 SYN：

```java
        boolean fastOpen = Boolean.TRUE.equals(channel.config().getOption(ChannelOption.TCP_FASTOPEN_CONNECT));
        boolean active = channel.isActive();
        if (active || fastOpen) {
            // Explicitly flush the handshake only if the channel is already active.
            // With TCP Fast Open, we write to the outbound buffer before the TCP connect is established.
            // The buffer will then be flushed as part of establishing the connection, saving us a round-trip.
            startHandshakeProcessing(active);
```

要点：

- **`SslHandler` 通常等 `channelActive` 才开始握手**，那样 ClientHello 必然赶不上 SYN。设了 `TCP_FASTOPEN_CONNECT` 就在 handler 加入时提前启动握手，把 ClientHello 写进 outbound buffer
- **`startHandshakeProcessing(active)` 的布尔参数**决定是否立刻 flush：连接还没建立（`active == false`）时只写不刷，等着 connect 流程来取
- **挤不进 SYN 也要能补刷**：后面还有一段判断，若 outbound buffer 里仍有待写字节（说明 ClientHello 没进 SYN），就置 `STATE_NEEDS_FLUSH`，等 `channelActive` 再刷。注释的原话是 `If we weren't able to include client_hello in the TCP SYN (e.g. no token, disabled at the OS) we have to flush pending data in the outbound buffer later in channelActive().`
- 这正是选项要上移到 `ChannelOption` 的原因：`SslHandler` 在 handler 包里，不该为读一个选项而依赖 epoll 包

**只有 `TCP_FASTOPEN_CONNECT` 在客户端侧有意义**；给客户端配 `TCP_FASTOPEN` 是空操作。

## Kernel Prerequisites

<div style="text-align: center;">

![Cookie 的时间线：首连申领，后续复用](./img/tpo-cookie-timeline.svg)

</div>

<p style="text-align: center;">图 2. Cookie 时间线：首次连接正常握手并申领 Cookie，之后每次都能把首包塞进 SYN；Cookie 过期或换了服务端就得重新申领。</p>

| 前提 | 检查方式 | 说明 |
| :--- | :--- | :--- |
| 内核版本 | `uname -r` | TFO 自 Linux 3.7 起有，客户端模式 3.6+，稳定可用一般要 4.x |
| 客户端模式 | `/proc/sys/net/ipv4/tcp_fastopen` bit 0 | 值为 1 或 3 |
| 服务端模式 | 同上，bit 1 | 值为 2 或 3 |
| 双方都开 | 值为 `3` | 客户端要发、服务端要收，**两个位都得置** |

`tcp_fastopen` 的取值就是位掩码：`0` 全关、`1` 只开客户端、`2` 只开服务端、`3` 全开。改它要 root：

```
sysctl -w net.ipv4.tcp_fastopen=3
```

注意还有一层：**客户端 Cookie 缓存**。内核按「服务端 IP」缓存 Cookie，所以第一次连某台服务端一定是普通握手；Cookie 过期（默认 16 小时量级、由服务端控制）后也会退化。压测时看到「第一波没走 TFO、第二波才走」是正常现象，不是配置错了。

## Pitfalls

- **给 NIO transport 配 TFO**：`NioChannelOption` 不认这个键，行为是静默忽略
- **配了 `TCP_FASTOPEN` 但值是 0**：`doBind` 里 `> 0` 判断直接跳过，等于没配
- **在 `bind` 之后才设阈值**：`EpollServerChannelConfig` 不会拦你，但内核已经 listen 完了，不生效
- **改了 sysctl 没重启 JVM**：`IS_SUPPORTING_TCP_FASTOPEN_*` 是 `static final`
- **指望首连就快**：没有 Cookie 必然退化，TFO 的收益从第二次连接开始
- **期望 TFO 数据被当作「写成功」**：它只是「已送出」，连接可能仍失败，promise 的完成时机没变
- **中间设备吃掉了 TFO 选项**：不少防火墙 / NAT 会剥掉未知 TCP 选项，此时对端看不到 Cookie 请求，表现是「配置都对但永远退化」
- **`maxPendingFastOpenRequests` 设太小**：突发短连接会被内核直接拒，表现为偶发连接重置

## Links

- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [Transport](/docs/CS/Framework/Netty/Transport.md)
- [Bootstrap](/docs/CS/Framework/Netty/Bootstrap.md)
- [ChannelOption](/docs/CS/Framework/Netty/Channel.md?id=channeloption)
- [ioUring](/docs/CS/Framework/Netty/ioUring.md)
- [TCP Fast Open](/docs/CS/CN/TCP/TCP.md?id=fast-open)
- [Framework 总索引](/docs/CS/Framework/README.md)

## References

1. [Netty 4.2 Javadoc - ChannelOption](https://netty.io/4.2/api/io/netty/channel/ChannelOption.html)
2. [Netty 4.2 Javadoc - EpollChannelOption](https://netty.io/4.2/api/io/netty/channel/epoll/EpollChannelOption.html)
3. [RFC 7413 - TCP Fast Open](https://tools.ietf.org/html/rfc7413)
4. [Linux ip-sysctl - tcp_fastopen](https://www.kernel.org/doc/Documentation/networking/ip-sysctl.txt)
