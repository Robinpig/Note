## Introduction

**Connector 是 Tomcat 的门：把 TCP 上的字节变成一次 servlet 调用，再把结果变回字节。** 它不管业务、不管容器树，只管两件事——怎么收发连接，怎么把字节翻译成 `HttpServletRequest`。

这两件事被拆成三个组件接力完成，每个只做一件事，因为它们的**替换频率完全不同**：

| 组件 | 拿到什么 | 交出什么 | 换它意味着 |
| :-- | :-- | :-- | :-- |
| `Endpoint` | TCP 连接 | 字节流（`SocketWrapper`） | 换 I/O 模型：NIO / NIO2 / 虚拟线程 |
| `Processor` | 字节流 | Tomcat 自己的 `Request` / `Response` | 换应用层协议：HTTP/1.1 / AJP |
| `Adapter` | Tomcat `Request` | `HttpServletRequest`，并调用 `Engine` | 基本不换，它是两半之间唯一的缝合点 |

<div style="text-align: center;">

![Connector 的三层抽象](./img/connector-three-layers.svg)

</div>

<p style="text-align: center;">图 1. Connector 的三层抽象：左边三层写明各自拿到什么、交出什么，右边是这套设计留下的四个约定——协议与 I/O 的组合、SocketState 这个枚举、endpoint 不看 HTTP 语义、协议名只认 HTTP/1.1 与 AJP/1.3。</p>

读完这张图，全文的路线是四段，由浅入深：

1. **它怎么被装起来**：[Connector as a component](#connector-as-a-component) 讲四个生命周期回调的先后，[The numbers that actually bite](#the-numbers-that-actually-bite) 把线上最常「配了没生效」的属性一次列清；
2. **连接怎么进来**：[ProtocolHandler](#protocolhandler) → [NioEndpoint](#nioendpoint) → [Acceptor](#acceptor) / [setSocketOptions](#setsocketoptions) / [register](#register) / [SynchronizedQueue](#synchronizedqueue)，再到 [Poller](#poller) 与 [run](#run)——这一段是「三条线程和一道闸门」的全部；
3. **请求怎么变成 servlet 调用**：[Processing](#processing) 下的 [Processor](#processor) → [Adapter](#adapter) → [URI decoding and mapping](#uri-decoding-and-mapping) → [Pipeline](#pipeline)；
4. **回程与设计意图**：[Response path](#response-path) 讲响应的两次攒批与 sendfile 旁路，[Why this shape](#why-this-shape) 把前面所有「为什么这么拆」收在一起。

[What the base class holds](#what-the-base-class-holds) 可以最后再看：它讲的是两条协议共用的四个字段，属于「回头查账」，不在主线里。

> [!TIP]
> HTTP/2 不在 `protocol` 的取值里——它挂成 HTTP/1.1 之上的 `UpgradeProtocol`。

### What changed since 9.0

本页按 **Tomcat 11.0.26** 重写，源码位置相对 `java/` 根。相对 9.0 / 10.1 的实质改动集中在六处，读下面的代码时按这几条对照：

| 变化 | 11.0.26 的现实 | 出处 |
| :-- | :-- | :-- |
| endpoint 继承链 | `NioEndpoint extends AbstractNetworkChannelEndpoint<NioChannel, SocketChannel>`，`AbstractJsseEndpoint` 已消失 | `NioEndpoint.java` |
| 连接上限默认值 | `maxConnections = 8 * 1024`（10000 是已删除的 APR connector 的默认值） | `AbstractEndpoint.java` |
| Poller 线程 | 线程名 `-Poller`（不再是 `-ClientPoller`），优先级用独立的 `pollerThreadPriority` | `NioEndpoint.java` |
| `SelectorPool` | **整体删除**，`bind()` 不再 open 它 | 全树零命中 |
| key 取消的所有权 | `Poller.cancelledKey()` 已不存在，所有取消路径改为 `socketWrapper.close()` | `NioEndpoint.java` |
| native 后端 | APR connector 移除，只剩 JSSE 与 OpenSSL 两条 TLS 路线 | 见 [Native layer](#native-layer) |

另外 `SecurityManager` 支持在 11 被彻底移除，旧版 `ApplicationFilterFactory` / `ApplicationFilterChain` 里成段的 `Globals.IS_SECURITY_ENABLED` 与 `AccessController.doPrivileged` 分支都不存在了——这直接改变了 FilterChain 的复用策略，见 [createFilterChain](#createfilterchain)。


## Connector as a component

三层抽象讲的是内部分工，这里补它的**装配**：`Connector` 自己不碰字节，只做四件事——造 protocol handler、把 `CoyoteAdapter` 装进去、把 utility executor 借给它、把生命周期事件转发下去。四个动作分别落在四个回调里，顺序都是设计出来的：

```java
// initInternal：两半在这里缝合
adapter = new CoyoteAdapter(this);
protocolHandler.setAdapter(adapter);
```

```java
// startInternal：先把 utility executor 交过去，再启动
if (protocolHandler != null && service != null) {
    protocolHandler.setUtilityExecutor(service.getServer().getUtilityExecutor());
}

try {
    protocolHandler.start();
} catch (Exception e) {
    // Includes NPE - protocolHandler will be null for invalid protocol if throwOnFailure is false
    throw new LifecycleException(sm.getString("coyoteConnector.protocolHandlerStartFailed"), e);
}
```

```java
// stopInternal：先停 protocol handler，再把 executor 收回
setState(LifecycleState.STOPPING);

try {
    if (protocolHandler != null) {
        protocolHandler.stop();
    }
} catch (Exception e) {
    throw new LifecycleException(sm.getString("coyoteConnector.protocolHandlerStopFailed"), e);
}

// Remove the utility executor once the protocol handler has been stopped
if (protocolHandler != null) {
    protocolHandler.setUtilityExecutor(null);
}
```

这个顺序不能反：async 的超时扫描就挂在 utility executor 上（[threads](/docs/CS/Framework/Tomcat/threads.md) 里那张「每秒遍历 `waitingProcessors`」的计划），`stop()` 之前把它置空，正在跑的异步判定会拿到 null。`pause()` / `resume()` 是纯转发；`destroyInternal()` 末尾还有 `service.removeConnector(this)`，所以热移除 connector 之后 `findConnectors()` 立刻少一个，而端口要等 `protocolHandler.destroy()` 才释放。

### The numbers that actually bite

Connector 上有二十多个属性，线上真正会「配了没生效」的只有一小撮。11.0.26 的默认值：

| 属性 | 默认 | 影响面与超限后的行为 |
| :-- | --: | :-- |
| `maxParameterCount` | 1000 | GET+POST 参数总数；超了 `Parameters.addParameter` 抛 `InvalidParameterException`（`IllegalStateException` 子类），应用看到的是异常，不是 400 |
| `maxPostSize` | 2 MB | 自动解析的 form body 上限；超了抛 `IllegalStateException`（`coyoteRequest.maxPostSizeExceeded`） |
| `maxSavePostSize` | 4 KB | 认证期间缓存 body 的上限，和 `maxPostSize` 是两个不相干的数 |
| `maxCookieCount` | 200 | 超了抛 `IllegalArgumentException`，`postParseRequest` 捕到后回 400 |
| `maxPartCount` / `maxPartHeaderSize` | 50 / 512 | multipart 的 part 数、单个 part 头大小 |
| `parseBodyMethods` | `POST` | 只有这些方法按 form 规则解析 body；`PUT`/`PATCH` 用 `getParameter` 拿不到参数 |
| `URIEncoding` | UTF-8 | 11 只接受 US-ASCII 超集，配 GBK 会退化为默认值 |
| `encodedSolidusHandling` | `REJECT` | 路径里的 `%2F` 默认直接 400 |
| `encodedReverseSolidusHandling` | `DECODE` | `%5C` 默认先解成 `\`，再交给 `normalize` 判定 |
| `allowBackslash` | false | 未编码的 `\` 一律视为非法路径 |
| `rejectSuspiciousURIs` | false | 打开后额外拦控制字符等可疑 URI |
| `allowTrace` | false | `TRACE` 返回 405 并带 `Allow` 头 |
| `xpoweredBy` | false | 打开后每个响应多一个 `X-Powered-By: Servlet/6.1 JSP/4.0 (...)` |
| `proxyName` / `proxyPort` | 空 / 0 | 反代后覆盖 `serverName`/`serverPort`，直接影响重定向与 cookie 作用域 |
| `scheme` / `secure` | http / false | 决定 `isSecure()`，也决定 `redirectPort` 是否触发跳转 |
| `maxSwallowSize` | 2 MB | **在 protocol handler 上**（`AbstractHttp11Protocol`），不在 `Connector.java` 里 |

表里有两处最容易找错地方：`maxSwallowSize` 写在 `<Connector>` 上能生效（digester 会把它设到 protocol handler），但翻 `Connector.java` 找不到这个字段；`maxParameterCount` 的默认值在 11 是 **1000**，网上大量文章里的 10000 对不上现在的代码，照抄会以为自己在放宽限制、其实什么都没做。

### Pause, resume, and 503

`Connector.pause()` 只是一层转发（`protocolHandler.pause()`），真正的动作在 endpoint：

```java
public void pause() {
    if (running && !paused) {
        paused = true;
        releaseConnectionLatch();
        unlockAccept();
        getHandler().pause();
    }
}
```

三件事各有理由：`paused = true` 既让 accept 循环退出、也让 `isPaused()` 变真；`releaseConnectionLatch()` 把卡在 `maxConnections` 上的 acceptor 放出来，否则它永远退不了；`unlockAccept()` 用一个自连接把阻塞在 `accept()` 里的线程叫醒。`resume()` 只做两件事——重建 latch、清标志，**监听套接字从头到尾没有关**。

于是暂停期间的行为很具体：

- 端口仍在 listen，新连接不会被拒，而是堆在 backlog 里等 `resume()`，堆满之后由内核丢 SYN；
- 已建立的 keep-alive 连接上再来请求，会命中 `Http11Processor` 的这个分支，拿到 503 并被标记为干净关闭：

```java
if (protocol.isPaused()) {
    // 503 - Service unavailable
    response.setStatus(503);
    setErrorState(ErrorState.CLOSE_CLEAN, null);
}
```

- 它和 [threads](/docs/CS/Framework/Tomcat/threads.md?id=shutdown-how-the-pool-drains) 里的优雅停机不是一回事：那边是 `closeServerSocketGraceful()` + `awaitConnectionsClose()`，关监听、等连接自然结束；`pause()` 是软停，为热部署和临时摘流量设计。JMX 上 `Catalina:type=Connector,port=8080` 的 `pause` / `resume` 两个操作就是它。

## ProtocolHandler

**这一节回答一个问题：为什么「换 I/O 模型」和「换协议」是同一个类的两个参数。**

`ProtocolHandler` 就是「I/O 模型 × 应用层协议」的组合体。两个维度正交，组合起来只需要四个类，`protocol` 属性写协议名或实现类全名都能命中：

| `protocol` 取值 | 实现类 | I/O | 协议 |
| :-- | :-- | :-- | :-- |
| `HTTP/1.1`（默认） | `org.apache.coyote.http11.Http11NioProtocol` | NIO | HTTP/1.1 |
| 实现类全名 | `Http11Nio2Protocol` | NIO2（异步 IO） | HTTP/1.1 |
| `AJP/1.3` | `org.apache.coyote.ajp.AjpNioProtocol` | NIO | AJP |
| 实现类全名 | `AjpNio2Protocol` | NIO2 | AJP |

下面这几行代码就是这张表的全部实现。

`ProtocolHandler` 在 11 是接口，工厂方法是接口上的 `static` 方法（`coyote/ProtocolHandler.java`）。默认映射与 9.x 一致：

```java
public Connector() {
    this("HTTP/1.1");
}

public Connector(String protocol) {
    // ...
    p = ProtocolHandler.create(protocol);
}

static ProtocolHandler create(String protocol)
        throws ClassNotFoundException, InstantiationException, IllegalAccessException, IllegalArgumentException,
        InvocationTargetException, NoSuchMethodException, SecurityException {
    if (protocol == null || "HTTP/1.1".equals(protocol) ||
            org.apache.coyote.http11.Http11NioProtocol.class.getName().equals(protocol)) {
        return new org.apache.coyote.http11.Http11NioProtocol();
    } else if ("AJP/1.3".equals(protocol) ||
            org.apache.coyote.ajp.AjpNioProtocol.class.getName().equals(protocol)) {
        return new org.apache.coyote.ajp.AjpNioProtocol();
    } else {
        // Instantiate protocol handler
        Class<?> clazz = Class.forName(protocol);
        return (ProtocolHandler) clazz.getConstructor().newInstance();
    }
}
```

值得注意的不是这个 `if` 链，而是它**只认两个协议名**：`HTTP/1.1` 与 `AJP/1.3`。HTTP/2 不在这里——它是通过 `<UpgradeProtocol>` 挂在 HTTP/1.1 这个 handler 之上的，不是一个独立的 `protocol` 取值，见 [HTTP2](/docs/CS/Framework/Tomcat/HTTP2.md)。其余情况一律 `Class.forName(protocol)`，所以 `protocol` 属性填的是**实现类全名**，这也是自定义 endpoint 的接入点。

默认就是 HTTP/1.1 + NIO：无参构造直接把 `NioEndpoint` 塞给协议处理器。

```java
public Http11NioProtocol() {
    this(new NioEndpoint());
}
```

无参构造委托给 `this(Endpoint)`，因此内嵌使用时直接传入别的 endpoint 实例就能换 I/O 模型，不必改协议名。

### NioEndpoint

NIO endpoint 是「一个定制的线程池 + 三层分工」。它对外提供三件东西，数字只记两个就够：

1. **acceptor 线程**（恰好 1 个，没有开关）：接新连接，把 channel 交给 poller；
2. **poller 线程**（同样恰好 1 个）：用 `Selector` 挑出就绪的 channel，包装成 `SocketProcessor` 丢给 executor；
3. **worker 线程池 + 一道连接闸门**：`SocketProcessor.run()` 在池里执行；`LimitLatch` 卡住同时握着的连接数，默认 **8192**；backlog `acceptCount` 默认 **100**。

线程池怎么建、队列怎么反转、容量怎么定，全部在 [threads](/docs/CS/Framework/Tomcat/threads.md) 里，这里只关心「这些线程在连接生命周期的哪一刻被用到」。

启动时它要做的就是把这三层线程建起来：

```java
public class NioEndpoint extends AbstractNetworkChannelEndpoint<NioChannel,SocketChannel> {

@Override
public void startInternal() throws Exception {

    if (!running) {
        running = true;
        paused = false;

        if (socketProperties.getProcessorCache() != 0) {
            processorCache =
                    new SynchronizedStack<>(SynchronizedStack.DEFAULT_SIZE, socketProperties.getProcessorCache());
        }
        if (socketProperties.getEventCache() != 0) {
            eventCache = new SynchronizedStack<>(SynchronizedStack.DEFAULT_SIZE, socketProperties.getEventCache());
        }
        int actualBufferPool = socketProperties.getActualBufferPool(isSSLEnabled() ? getSniParseLimit() * 2 : 0);
        if (actualBufferPool != 0) {
            nioChannels = new SynchronizedStack<>(SynchronizedStack.DEFAULT_SIZE, actualBufferPool);
        }

        // Create worker collection
        if (getExecutor() == null) {
            createExecutor();
        }

        initializeConnectionLatch();

        // Start poller thread
        poller = new Poller();
        Thread pollerThread = new Thread(poller, getName() + "-Poller");
        pollerThread.setPriority(pollerThreadPriority);
        pollerThread.setDaemon(true);
        pollerThread.start();

        startAcceptorThread();
    }
}
```

三个和 9.x 不同的点都在这里。

**其一，NIO channel 池的大小不再由 `bufferPool` 直接决定**，而是走 `getActualBufferPool(bufferOverhead)`，且 SSL 开启时额外预留 `sniParseLimit * 2`（默认 `64 * 1024 * 2`，`AbstractEndpoint.java`）——因为 SNI 解析要为每个连接缓冲 ClientHello。这个方法的实现里藏着一个容易踩的行为：

```java
// SocketProperties.java
public int getActualBufferPool(int bufferOverhead) {
    if (bufferPool != -2) {
        return bufferPool;
    } else {
        // ...
        if (actualBufferPoolSize == -2) {
            long maxMemory = Runtime.getRuntime().maxMemory();
            if (maxMemory > Integer.MAX_VALUE) {
                actualBufferPoolSize = maxMemory / 32;
            } else {
                return 0;
            }
        }
        int bufSize = appReadBufSize + appWriteBufSize + bufferOverhead;
        // ...
        return (int) (actualBufferPoolSize / bufSize);
    }
}
```

`bufferPool` 的哨兵值 `-2` 表示「按堆自动算」：堆大于 2 GiB 时取 `maxMemory / 32` 再除以单连接缓冲开销；**堆不大于 2 GiB 时直接返回 0，也就是池不启用**。所以小堆容器里看不到 channel 复用不是配置错了，而是默认策略如此。另外 `directBuffer` 与 `directSslBuffer` 默认都是 `false`（`SocketProperties.java`），网络缓冲默认在堆上。

**其二，Poller 线程名与优先级**。名字是 `getName() + "-Poller"`；优先级用 `pollerThreadPriority` 而非 connector 的 `threadPriority`——调 `threadPriority` 只影响工作线程，不影响 Poller。排障时 jstack 里的线程名因此是 `http-nio-8080-Poller`、`http-nio-8080-Acceptor`、`http-nio-8080-exec-N`，若开了虚拟线程则是 `http-nio-8080-virt-N`（见 [threads](/docs/CS/Framework/Tomcat/threads.md)）。

**其三，`startAcceptorThread()` 上提到了基类**（`AbstractEndpoint.java`），不再各 endpoint 各写一份：

```java
protected void startAcceptorThread() {
    acceptor = new Acceptor<>(this);
    String threadName = getName() + "-Acceptor";
    acceptor.setThreadName(threadName);
    Thread t = new Thread(acceptor, threadName);
    t.setPriority(getAcceptorThreadPriority());
    t.setDaemon(getDaemon());
    t.start();
}
```

##### bind

`bind()` 只剩三步，**旧版第四行 `selectorPool.open(getName())` 随 `SelectorPool` 一起删除了**：

```java
// NioEndpoint.java
public void bind() throws Exception {
    initServerSocket();

    setStopLatch(new CountDownLatch(1));

    // Initialize SSL if needed
    initialiseSsl();
}
```

`initServerSocket()` 的分支持续膨胀成三条，且**判断顺序反过来了**：9.x 先走常规路径，11 先判 `getUseInheritedChannel()`：

```java
protected void initServerSocket() throws Exception {
    if (getUseInheritedChannel()) {
        // Retrieve the channel provided by the OS
        Channel ic = System.inheritedChannel();
        if (ic instanceof ServerSocketChannel) {
            serverSock = (ServerSocketChannel) ic;
        }
        if (serverSock == null) {
            throw new IllegalArgumentException(sm.getString("endpoint.init.bind.inherited"));
        }
    } else if (getUnixDomainSocketPath() != null) {
        // ... 一大段父目录权限与属主校验（注释明写是为避免 TOCTOU）
        SocketAddress sa = UnixDomainSocketAddress.of(getUnixDomainSocketPath());
        serverSock = ServerSocketChannel.open(StandardProtocolFamily.UNIX);
        serverSock.bind(sa, getAcceptCount());
        // ... 按 PosixFilePermissions 设置 socket 文件权限
    } else {
        serverSock = ServerSocketChannel.open();
        socketProperties.setProperties(serverSock.socket());
        InetSocketAddress addr = new InetSocketAddress(getAddress(), getPortWithOffset());
        serverSock.bind(addr, getAcceptCount());
    }
    serverSock.configureBlocking(true); // mimic APR behavior
}
```

中间那条 **Unix Domain Socket** 分支是 10.1/11 新增的实质能力：`ServerSocketChannel.open(StandardProtocolFamily.UNIX)` 配 `UnixDomainSocketAddress`，附带父目录权限、属主与 socket 文件权限的完整校验。这是「Tomcat 与同 Pod 的 nginx 之间走 UDS 而非 TCP」能成立的原因；相应地 `setSocketOptions()` 对 UDS 会跳过 TCP 选项设置。

末行注释 `// mimic APR behavior` 是历史痕迹：APR 后端已经没了，但「监听 socket 必须阻塞」的语义保留下来——accept 阻塞在 Acceptor 线程上，事件驱动交给 Poller。

#### LimitLatch

`LimitLatch` 是一个基于 [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md) 的共享锁，语义上像可扩容的 [CountDownLatch](/docs/CS/Java/JDK/Concurrency/CountDownLatch.md)：允许被获取有限次，超出的请求进入 FIFO 队列等待，直到有连接释放。

```java
public abstract class AbstractEndpoint<S, U> {
    private int maxConnections = 8 * 1024;

    public void setMaxConnections(int maxCon) {
        this.maxConnections = maxCon;
        LimitLatch latch = this.connectionLimitLatch;
        if (latch != null) {
            // Update the latch that enforces this
            if (maxCon == -1) {
                releaseConnectionLatch();
            } else {
                latch.setLimit(maxCon);
            }
        } else if (maxCon > 0) {
            initializeConnectionLatch();
        }
    }

    protected LimitLatch initializeConnectionLatch() {
        if (maxConnections == -1) {
            return null;
        }
        if (connectionLimitLatch == null) {
            connectionLimitLatch = new LimitLatch(getMaxConnections());
        }
        return connectionLimitLatch;
    }
}
```

它的实现要点是「限额可变」：`setMaxConnections()` 可以在运行期改限额，改成 `-1` 就释放整个 latch（不再限制连接数），改成正数则同步到现有 latch 或新建一个。调大调小分别影响什么、为什么调小不踢已连上的连接，见 [threads](/docs/CS/Framework/Tomcat/threads.md?id=turning-the-knobs-at-runtime)。

```java
public class LimitLatch {

    public LimitLatch(long limit) {
        this.limit = limit;
        this.count = new AtomicLong(0);
        this.sync = new Sync();
    }
}
```

Sync extends AQS

countUpOrAwait

```java
protected void countUpOrAwaitConnection() throws InterruptedException {
    if (maxConnections==-1) {
        return;
    }
    LimitLatch latch = connectionLimitLatch;
    if (latch!=null) {
        latch.countUpOrAwait();
    }
}

public void countUpOrAwait() throws InterruptedException {
    sync.acquireSharedInterruptibly(1);
}

@Override
protected int tryAcquireShared(int ignored) {
    long newCount = count.incrementAndGet();
    if (!released && newCount > limit) {
        // Limit exceeded
        count.decrementAndGet();
        return -1;
    } else {
        return 1;
    }
}
```

`maxConnections` 限制的是**已接受的连接数**，不是并发处理数：超限时 Acceptor 不拒绝连接，而是阻塞在 latch 上不再 `accept`，新连接堆在 backlog 里等内核拒绝——现场特征是 `ss` 里 `Recv-Q` 打满，而不是 Tomcat 日志里有异常。开虚拟线程也改变不了这一层，它只换工作线程的实现。

##### countDownConnection

```java
protected long countDownConnection() {
        if (maxConnections==-1) {
            return -1;
        }
        LimitLatch latch = connectionLimitLatch;
        if (latch!=null) {
            return latch.countDown();
        } else {
            return -1;
        }
    }

public long countDown() {
    sync.releaseShared(0);
    return getCount();
}

@Override
protected boolean tryReleaseShared(int arg) {
    count.decrementAndGet();
    return true;
}
```

<div style="text-align: center;">

![NIO endpoint 的三条线程与三个上限](./img/connector-nio-threads.svg)

</div>

<p style="text-align: center;">图 2. NIO endpoint 的三条线程、两处共享状态、三个上限：上部是线程分工，中部是 events 队列与 wakeupCounter，下部是 LimitLatch 8192 / maxThreads 200 / processorCache 200 这三个数字，它们不属于同一个池，别混着调。</p>

> [!TIP]
> `maxConnections` 默认 8192，10000 是已删除的 APR connector 的默认值。

### Acceptor

Acceptor 是个独立线程，循环里只干三件事：撞到 `maxConnections` 就先停下等闸门、从 server socket 接一个新连接、把它交给 [setSocketOptions()](/docs/CS/Framework/Tomcat/Connector.md?id=setsocketoptions) 决定归谁。

`Acceptor` 在 11 是独立的泛型类 `org.apache.tomcat.util.net.Acceptor<U>`（`Acceptor.java`），不再嵌在 endpoint 里。它的暂停循环被重写过，是本页最值得读的改动之一：

```java
// Acceptor.java
@Override
public void run() {

    int errorDelay = 0;
    long pauseStart = 0;

    try {
        // Loop until we receive a shutdown command
        while (!stopCalled) {

            // Loop if endpoint is paused.
            // There are two likely scenarios here.
            // The first scenario is that Tomcat is shutting down. In this
            // case - and particularly for the unit tests - we want to exit
            // this loop as quickly as possible. The second scenario is a
            // genuine pause of the connector. In this case we want to avoid
            // excessive CPU usage.
            // Therefore, we start with a tight loop but if there isn't a
            // rapid transition to stop then sleeps are introduced.
            // < 1ms - tight loop
            // 1ms to 10ms - 1ms sleep
            // > 10ms - 10ms sleep
            while (endpoint.isPaused() && !stopCalled) {
                if (state != AcceptorState.PAUSED) {
                    pauseStart = System.nanoTime();
                    // Entered pause state
                    state = AcceptorState.PAUSED;
                }
                if ((System.nanoTime() - pauseStart) > 1_000_000) {
                    // Paused for more than 1ms
                    try {
                        if ((System.nanoTime() - pauseStart) > 10_000_000) {
                            Thread.sleep(10);
                        } else {
                            Thread.sleep(1);
                        }
                    } catch (InterruptedException e) {
                        // Ignore
                    }
                }
            }

            if (stopCalled) {
                break;
            }
            state = AcceptorState.RUNNING;

            try {
                // if we have reached max connections, wait
                endpoint.countUpOrAwaitConnection();

                // Endpoint might have been paused while waiting for latch
                // If that is the case, don't accept new connections
                if (endpoint.isPaused()) {
                    continue;
                }

                U socket;
                try {
                    // Accept the next incoming connection from the server
                    // socket
                    socket = endpoint.serverSocketAccept();
                } catch (Exception e) {
                    // We didn't get a socket
                    endpoint.countDownConnection();
                    if (endpoint.isRunning()) {
                        // Introduce delay if necessary
                        errorDelay = handleExceptionWithDelay(errorDelay);
                        // re-throw
                        throw e;
                    } else {
                        break;
                    }
                }
                // Successful accept, reset the error delay
                errorDelay = 0;

                // Configure the socket
                if (!stopCalled && !endpoint.isPaused()) {
                    // setSocketOptions() will hand the socket off to
                    // an appropriate processor if successful
                    if (!endpoint.setSocketOptions(socket)) {
                        endpoint.closeSocket(socket);
                    }
                } else {
                    endpoint.destroySocket(socket);
                }
            } catch (Throwable t) {
                ExceptionUtils.handleThrowable(t);
                log.error(sm.getString("endpoint.accept.fail"), t);
            }
        }
    } finally {
        stopLatch.countDown();
    }
    state = AcceptorState.ENDED;
}
```

**为什么暂停要分三档**：9.x 是固定 `Thread.sleep(50)`，代价是停机时最多白等 50ms（单测里尤其明显），收益是暂停期间不烧 CPU。11 的做法是 1ms 以内空转（保证「pause 后立刻 stop」几乎零延迟），1ms~10ms 用 1ms 睡眠，超过 10ms 才用 10ms 睡眠——同时满足「摘流后马上退出」和「长时间挂起不烧 CPU」。

另一处删除：9.x 在 `catch (Throwable t)` 里有一段 APR 专属判断（`t instanceof Error && e.getError() == 233`，为 HP-UX 上的 accept 假错误降级别，bug 50273）。APR 移除后这段连带消失，现在只剩一行 `log.error`。

摘流与停机的完整路径（`pause()`、`resume()`、`closeServerSocketGraceful()`、`awaitConnectionsClose()`、`Acceptor.stopMillis()`）见 [Tomcat 的故障处理一节](/docs/CS/Framework/Tomcat/Tomcat.md?id=troubleshooting)。

### setSocketOptions

新连接在这里真正「落地」：套用 socket 选项、包成 `SocketWrapper`、判断该交给谁（普通 HTTP、升级后的 WebSocket / HTTP/2，还是直接丢掉），最后 [register](/docs/CS/Framework/Tomcat/Connector.md?id=register) 到 Poller。

```java
// NioEndpoint.java
@Override
protected boolean setSocketOptions(SocketChannel socket) {
    NioSocketWrapper socketWrapper = null;
    try {
        // Allocate channel and wrapper
        NioChannel channel = null;
        if (nioChannels != null) {
            channel = nioChannels.pop();
        }
        if (channel == null) {
            SocketBufferHandler bufhandler = new SocketBufferHandler(socketProperties.getAppReadBufSize(),
                    socketProperties.getAppWriteBufSize(), socketProperties.getDirectBuffer());
            channel = createChannel(bufhandler);
        }
        NioSocketWrapper newWrapper = new NioSocketWrapper(channel, this);
        channel.reset(socket, newWrapper);
        connections.put(socket, newWrapper);
        socketWrapper = newWrapper;

        // Set socket properties
        // Disable blocking, polling will be used
        socket.configureBlocking(false);
        if (getUnixDomainSocketPath() == null) {
            socketProperties.setProperties(socket.socket());
        }

        socketWrapper.setReadTimeout(getConnectionTimeout());
        socketWrapper.setWriteTimeout(getConnectionTimeout());
        socketWrapper.setKeepAliveLeft(NioEndpoint.this.getMaxKeepAliveRequests());
        poller.register(socketWrapper);
        return true;
    } catch (Throwable t) {
        ExceptionUtils.handleThrowable(t);
        try {
            log.error(sm.getString("endpoint.socketOptionsError"), t);
        } catch (Throwable tt) {
            ExceptionUtils.handleThrowable(tt);
        }
        if (socketWrapper == null) {
            destroySocket(socket);
        }
    }
    // Tell to close the socket if needed
    return false;
}
```

与 9.x 唯一的结构差别：`if (isSSLEnabled()) new SecureNioChannel(...) else new NioChannel(...)` 被抽成可覆写的工厂方法。

```java
@Override
protected NioChannel createChannel(SocketBufferHandler buffer) {
    if (isSSLEnabled()) {
        return new SecureNioChannel(buffer, this);
    }
    return new NioChannel(buffer);
}
```

`@Override` 说明它声明在 `AbstractNetworkChannelEndpoint` 上，是模板方法——**换 TLS 实现不再需要改 endpoint 的构造逻辑**。这与下面的 `createPollerEvent()` 是同一套设计：把「每种 I/O 模型各自决定怎么造对象」的分支收敛成工厂钩子。

`getUnixDomainSocketPath() == null` 才设 TCP 选项，因为 `socketProperties.setProperties()` 对 UNIX channel 无意义。

### Socket options

`socketProperties` 上的开关在 11 大量改成了**可空包装**（`Boolean` / `Integer`，`null` 表示「不动内核默认值」），所以「默认值」要分两层看：字段默认与 JDK 默认。真正会在线上被调的只有前三个：

| 属性 | 字段默认 | 行为 |
| :-- | :-- | :-- |
| `tcpNoDelay` | `Boolean.TRUE` | `setSocketOptions()` 里直接下发 `setTcpNoDelay(true)`；关掉等于让 Nagle 生效，小响应会攒包，延迟上升 |
| `connectionLinger` | -1 | `setSoLingerOn(connectionLinger >= 0)`：-1 = 关闭 SO_LINGER，正常四次挥手；设 0 会在 `close()` 时发 RST，可用来快速丢弃，但可能把还在路上的响应打成 RST |
| `socket.rxBufSize` / `txBufSize` | null | 不设就交给内核自动调优；手工设死反而容易压吞吐，只在特定内核参数下才有必要 |
| `socket.directBuffer` / `directSslBuffer` | false | 11 默认用**堆内**缓冲，堆外要显式打开；TLS 有独立开关 |
| `appReadBufSize` / `appWriteBufSize` | 8192 | 应用层读写缓冲，和响应那条 8KB 输出缓冲不是同一个东西 |
| `socket.bufferPool` | -2 | 自动按连接数算，SSL 时再加 `sniParseLimit * 2`（见上面 `getActualBufferPool`） |
| `socket.processorCache` | 0 | `SocketProcessorBase` 对象池，默认关闭 |

一个容易搞错的点：`connectionTimeout` **不走 socket 层的 `SO_TIMEOUT`**。NIO 是非阻塞的，读超时由 Poller 自己按 `socketWrapper` 上的记录判（空闲多久、是否已读到半个请求），所以调 `socket.soTimeout` 对 keep-alive 空闲超时没有影响。

### register

`register()` 自己并不碰 `Selector`：它把「请把这个 socket 注册进去」做成一个事件塞进队列，再唤醒 Poller。事件码 `OP_REGISTER = 0x100` 是 Tomcat 自造的，不是 NIO 的位——Poller 看到它才真正调 `selector.register()`；`interestOps(OP_READ)` 只是占位，因为「注册」这个动作本身也要表达成一次读关注。

```java
public void register(final NioSocketWrapper socketWrapper) {
    socketWrapper.interestOps(SelectionKey.OP_READ);// this is what OP_REGISTER turns into.
    PollerEvent pollerEvent = createPollerEvent(socketWrapper, OP_REGISTER);
    addEvent(pollerEvent);
}

private void addEvent(PollerEvent event) {
    events.offer(event);
    if (wakeupCounter.incrementAndGet() == 0) {
        selector.wakeup();
    }
}
```

两个变化：

1. `register()`、`addEvent()` 与 `events` 队列现在都属于 **`Poller` 内部类**（`NioEndpoint.java`），不再是 endpoint 字段。endpoint 侧只留 `poller.register(socketWrapper)` 一个调用点。
2. 事件对象的取用从「内联 `eventCache.pop()` + `new PollerEvent(...)` + `reset(...)`」抽成 `createPollerEvent(socketWrapper, interestOps)`，归还统一在 `events()` 末尾做。`OP_REGISTER` 定义在 `NioEndpoint` 里、值为 `0x100`，它是 JDK `SelectionKey` 兴趣位之外的自定义标记——正因为不是 NIO 的位，它不会被写进真正的 key，只活在事件队列里。

`wakeupCounter` 值得单独说明，这是 JDK NIO 老坑的标准解法：`Selector.wakeup()` 会给下一次 `select()` 留下「立即返回」的标记，每次都调就会让 Poller 空转。这里用 `incrementAndGet() == 0` 判断「在我之前有没有人已经请求过唤醒」，只有从 0 变 1 的那次真调 `wakeup()`；`run()` 里则用 `getAndSet(-1) > 0` 把状态切到「已知有活」并改用 `selectNow()`。

<div style="text-align: center;">

![一次注册的三跳](./img/connector-register-hops.svg)

</div>

<p style="text-align: center;">图 3. 一次注册的三跳：Acceptor 线程只负责把 OP_REGISTER 事件塞进队列，真正的 selector.register 发生在 Poller 线程里，两条虚线就是线程边界。</p>

### SynchronizedQueue

先别和 [threads](/docs/CS/Framework/Tomcat/threads.md) 里的 `TaskQueue` 混：**这个队列装的是 Poller 事件（`PollerEvent`），不是待执行的任务**；`TaskQueue` 才是工作线程池的取任务队列，两者的容量语义也不一样（前者无界、只在扩容时增长，后者靠 `offer()` 覆写骗出非核心线程）。

This is intended as a (mostly) GC-free alternative to [java.util.concurrent.ConcurrentLinkedQueue](/docs/CS/Java/JDK/Collection/Queue.md?id=concurrentlinkedqueue)
when the requirement is to create an unbounded queue with no requirement to shrink the queue.
The aim is to provide the bare minimum of required functionality as quickly as possible with minimum garbage.

⚠️ **包位置变了**：11 里它是 `org.apache.tomcat.util.collections.SynchronizedQueue`（`tomcat-util` 模块，），不再属于 `org.apache.tomcat.util.net`——和 `SynchronizedStack` 搬到了一起。实现本身没变（环形数组 + `synchronized` 的 `offer`/`poll`/`size`/`clear`，`offer`、`poll`、`expand`）：

```java
public class SynchronizedQueue<T> {

    public static final int DEFAULT_SIZE = 128;

    private Object[] queue;
    private int size;
    private int insert = 0;
    private int remove = 0;

    public SynchronizedQueue() {
        this(DEFAULT_SIZE);
    }

    public SynchronizedQueue(int initialSize) {
        queue = new Object[initialSize];
        size = initialSize;
    }

    public synchronized boolean offer(T t) {
        queue[insert++] = t;

        // Wrap
        if (insert == size) {
            insert = 0;
        }

        if (insert == remove) {
            expand();
        }
        return true;
    }

    public synchronized T poll() {
        if (insert == remove) {
            // empty
            return null;
        }

        @SuppressWarnings("unchecked")
        T result = (T) queue[remove];
        queue[remove] = null;
        remove++;

        // Wrap
        if (remove == size) {
            remove = 0;
        }

        return result;
    }

    private void expand() {
        int newSize = size * 2;
        Object[] newQueue = new Object[newSize];

        System.arraycopy(queue, insert, newQueue, 0, size - insert);
        System.arraycopy(queue, 0, newQueue, size - insert, insert);

        insert = size;
        remove = 0;
        queue = newQueue;
        size = newSize;
    }
}
```

与 `SynchronizedStack` 对照着记最省事，两者是同一套取舍（`synchronized` + 数组，不用 CAS）但语义不同：**队列只增不减、`offer` 恒返回 true、`poll` 空时返回 null**；栈有 `limit`，`push` 满了会返回 false。所以事件队列的峰值会被永久记住，而 processor 缓存可以被限住——后者见 [memory](/docs/CS/Framework/Tomcat/memory.md)。

`expand()` 里那两次 `arraycopy` 是环形缓冲展平的经典写法：先把 `insert` 之后的段搬到新数组开头，再把 `0..insert` 段接在后面，于是新数组里数据连续、`insert = size`（旧容量）、`remove = 0`。

## Poller

**Poller 是「问内核谁好了」的那一环**：一个线程守着 `Selector`，把就绪的连接包装成 `SocketProcessor` 丢进线程池。它不懂 HTTP，只认 `SocketEvent` 与 `SocketState`——这正是 `Endpoint` 与 `Processor` 能分开的前提。

> [!TIP]
>
> 在 Nio2Endpoint 即异步 IO 模式下没有 Poller，Selector 的工作由 Kernel 完成

```java
public class Poller implements Runnable {

    private final Selector selector;
    private final SynchronizedQueue<PollerEvent> events = new SynchronizedQueue<>();

    private volatile boolean close = false;
    // Optimize expiration handling
    private long nextExpiration = 0;

    private final AtomicLong wakeupCounter = new AtomicLong(0);

    private volatile int keyCount = 0;

    public Poller() throws IOException {
        this.selector = Selector.open();
    }
}
```

`selector` 与 `wakeupCounter` 在 11 都加了 `final`——它们从构造起就不变，可变状态收敛到 `close`/`keyCount` 两个 `volatile` 上。

还有一个容易混淆的点：字段 `keyCount` 与方法 `getKeyCount()` **不是一回事**。

```java
public int getKeyCount() {
    return selector.keys().size();
}
```

字段是「本轮 `select()` 返回的就绪数」，方法是「注册在该 selector 上的 key 总数」（≈ 连接数）。JMX 里看到的连接数走的是后者。

### run

`Poller.run()` 就是这条线程的一生，三个动作循环：收事件（新连接注册进来）、`select()` 等就绪、把就绪的连接按三种优先级处置，最后交给合适的 [processor](/docs/CS/Framework/Tomcat/Connector.md?id=socketprocessor)。

```java
// NioEndpoint.java: Poller.run()
@Override
public void run() {
    // Loop until destroy() is called
    while (true) {

        boolean hasEvents = false;

        try {
            if (!close) {
                hasEvents = events();
                if (wakeupCounter.getAndSet(-1) > 0) {
                    // If we are here, means we have other stuff to do
                    // Do a non-blocking select
                    keyCount = selector.selectNow();
                } else {
                    keyCount = selector.select(selectorTimeout);
                }
                wakeupCounter.set(0);
            }
            if (close) {
                events();
                timeout(0, false);
                try {
                    selector.close();
                } catch (IOException ioe) {
                    log.error(sm.getString("endpoint.nio.selectorCloseFail"), ioe);
                }
                break;
            }
            // Either we timed out or we woke up, process events first
            if (keyCount == 0) {
                // Non-shorrt-circuit OR since events() always needs to run here.
                hasEvents = (hasEvents | events());
            }
        } catch (Throwable x) {
            ExceptionUtils.handleThrowable(x);
            log.error(sm.getString("endpoint.nio.selectorLoopError"), x);
            continue;
        }

        Iterator<SelectionKey> iterator =
                keyCount > 0 ? selector.selectedKeys().iterator() : null;
        // Walk through the collection of ready keys and dispatch
        // any active event.
        while (iterator != null && iterator.hasNext()) {
            SelectionKey sk = iterator.next();
            iterator.remove();
            NioSocketWrapper socketWrapper = (NioSocketWrapper) sk.attachment();
            // Attachment may be null if another thread has called
            // cancelledKey()
            if (socketWrapper != null) {
                processKey(sk, socketWrapper);
            }
        }

        // Process timeouts
        timeout(keyCount, hasEvents);
    }

    getStopLatch().countDown();
}
```

循环骨架与 9.x 相同，三处细节值得注意：

- `selectorTimeout` 默认 **1000** ms（`NioEndpoint.java`），所以这个线程每秒至少醒一次去跑 `timeout()`——超时清理不靠事件驱动，靠这个兜底轮询。
- `hasEvents = (hasEvents | events())` 用的是**非短路或**，注释原文写着 `Non-shorrt-circuit OR since events() always needs to run here.`（源码里 `shorrt` 是真实拼写错误）。若改成 `||`，`hasEvents` 为 true 时 `events()` 就不会被调用，积压事件不会被消费。
- 注释里「another thread has called `cancelledKey()`」是**过时注释**：该方法在 11 已不存在，现在等价路径是 `NioSocketWrapper.close()`。这类残留注释是本库坚持回源核对的理由之一。

### events: the event queue

`events()` 消费的是 `register()` 塞进队列的 `PollerEvent`——新连接注册、兴趣位变更、注销，全走这一条队列。它一次最多处理「进循环时队列长度」那么多事件（`size` 在循环前就取好），避免事件持续涌入时 Poller 线程被活埋。

```java
public boolean events() {
    boolean result = false;

    PollerEvent pe;
    for (int i = 0, size = events.size(); i < size && (pe = events.poll()) != null; i++) {
        result = true;
        NioSocketWrapper socketWrapper = pe.getSocketWrapper();
        SocketChannel sc = socketWrapper.getSocket().getIOChannel();
        int interestOps = pe.getInterestOps();
        if (sc == null) {
            if (log.isDebugEnabled()) {
                log.debug(sm.getString("endpoint.nio.nullSocketChannel"));
            }
            socketWrapper.close();
        } else if (interestOps == OP_REGISTER) {
            try {
                sc.register(getSelector(), SelectionKey.OP_READ, socketWrapper);
            } catch (Exception e) {
                log.error(sm.getString("endpoint.nio.registerFail"), e);
            }
        } else {
            final SelectionKey key = sc.keyFor(getSelector());
            if (key == null) {
                // The key was cancelled (e.g. due to socket closure)
                // and removed from the selector while it was being
                // processed. Count down the connections at this point
                // since it won't have been counted down when the socket
                // closed.
                socketWrapper.close();
            } else {
                final NioSocketWrapper attachment = (NioSocketWrapper) key.attachment();
                if (attachment != null) {
                    // We are registering the key to start with, reset the fairness counter.
                    try {
                        int ops = key.interestOps() | interestOps;
                        attachment.interestOps(ops);
                        key.interestOps(ops);
                    } catch (CancelledKeyException ckx) {
                        socketWrapper.close();
                    }
                } else {
                    socketWrapper.close();
                }
            }
        }
        if (running && eventCache != null) {
            pe.reset();
            eventCache.push(pe);
        }
    }

    return result;
}
```

与 9.x 的四处差异，全部指向同一次重构：

1. 三处 `cancelledKey(key, socketWrapper)` 变成 `socketWrapper.close()`——**key 取消的所有权从 Poller 移交给 SocketWrapper**。
2. `nullSocketChannel` 从 `log.warn` 降级为 `log.debug`（且带 `isDebugEnabled` 保护）：这是连接被客户端提前关闭的常态路径，不该刷 WARN。
3. 归还缓存的条件从 `running && !paused && eventCache != null` 变成 `running && eventCache != null`——**`paused` 判断去掉了**。暂停期间事件仍会归还缓存，这在旧版会导致暂停时事件对象改为每次新建。
4. `PollerEvent pe;` 不再赋初值 null，因为循环条件已保证非空。

### processKey: three priorities

`processKey()` 拿到一个就绪的 key，决定这个 socket 现在怎么处置——整篇 NIO 调度策略都落在这一段里。

```java
protected void processKey(SelectionKey sk, NioSocketWrapper socketWrapper) {
    try {
        if (close) {
            socketWrapper.close();
        } else if (sk.isValid()) {
            if (sk.isReadable() || sk.isWritable()) {
                if (socketWrapper.getSendfileData() != null) {
                    processSendfile(sk, socketWrapper, false);
                } else {
                    unreg(sk, socketWrapper, sk.readyOps());
                    boolean closeSocket = false;
                    // Read goes before write
                    if (sk.isReadable()) {
                        if (socketWrapper.readOperation != null) {
                            if (!socketWrapper.readOperation.process()) {
                                closeSocket = true;
                            }
                        } else if (socketWrapper.readBlocking) {
                            synchronized (socketWrapper.readLock) {
                                socketWrapper.readBlocking = false;
                                socketWrapper.readLock.notify();
                            }
                        } else if (!processSocket(socketWrapper, SocketEvent.OPEN_READ, true)) {
                            closeSocket = true;
                        }
                    }
                    if (!closeSocket && sk.isWritable()) {
                        if (socketWrapper.writeOperation != null) {
                            if (!socketWrapper.writeOperation.process()) {
                                closeSocket = true;
                            }
                        } else if (socketWrapper.writeBlocking) {
                            synchronized (socketWrapper.writeLock) {
                                socketWrapper.writeBlocking = false;
                                socketWrapper.writeLock.notify();
                            }
                        } else if (!processSocket(socketWrapper, SocketEvent.OPEN_WRITE, true)) {
                            closeSocket = true;
                        }
                    }
                    if (closeSocket) {
                        socketWrapper.close();
                    }
                }
            }
        } else {
            // Invalid key
            socketWrapper.close();
        }
    } catch (CancelledKeyException ckx) {
        socketWrapper.close();
    } catch (Throwable t) {
        ExceptionUtils.handleThrowable(t);
        log.error(sm.getString("endpoint.nio.keyProcessingError"), t);
    }
}
```

这个方法是理解 Tomcat NIO 调度策略的关键，三层优先级很清楚：

1. **`readOperation` / `writeOperation` 非空优先**——这是异步读写（`ReadListener` / `WriteListener`）注册的挂起操作，由 Poller 线程**直接执行**，不进线程池。
2. **`readBlocking` / `writeBlocking` 为真时只做 `notify`**——工作线程正阻塞等在锁上等资源就绪，唤醒它即可。
3. 两者都没有才 `processSocket(..., dispatch=true)`，把 `SocketProcessor` 丢进工作线程池。

`unreg(sk, socketWrapper, sk.readyOps())` 在处理前先取消兴趣位，配合「处理完后由 processor 重新注册兴趣」的模式，避免同一事件被重复投递。`// Read goes before write` 是规范语义：一次迭代里读优先于写，保证请求体先被消费。

所有 `cancelledKey(...)` 已替换为 `socketWrapper.close()`，与 `events()` 的变化一致。

### processSocket: dispatch to a worker

`processSocket()` 是「把连接交给 worker」的唯一出口：构造 `SocketProcessor` 再交给 executor。线程池满或建线程失败（OOM 一类）时只打一条 WARN 返回 false，Poller 不会因此挂掉。

<div style="text-align: center;">

![processSocket 的两个分支](./img/connector-process-socket.svg)

</div>

<p style="text-align: center;">图 4. processSocket 的两个分支：只有 dispatch 为 true 且线程池存在才进 worker，否则整条请求就在 Poller 线程上跑完，这期间没有人在 select。</p>

```java
public boolean processSocket(SocketWrapperBase<S> socketWrapper,
                             SocketEvent event, boolean dispatch) {
    try {
        if (socketWrapper == null) {
            return false;
        }
        SocketProcessorBase<S> sc = null;
        if (processorCache != null) {
            sc = processorCache.pop();
        }
        if (sc == null) {
            sc = createSocketProcessor(socketWrapper, event);
        } else {
            sc.reset(socketWrapper, event);
        }
        Executor executor = getExecutor();
        if (dispatch && executor != null) {
            executor.execute(sc);
        } else {
            sc.run();
        }
    } catch (RejectedExecutionException ree) {
        getLog().warn(sm.getString("endpoint.executor.fail", socketWrapper), ree);
        return false;
    } catch (Throwable t) {
        ExceptionUtils.handleThrowable(t);
        // This means we got an OOM or similar creating a thread, or that
        // the pool and its queue are full
        getLog().error(sm.getString("endpoint.process.fail"), t);
        return false;
    }
    return true;
}
```

这一段在 11 与 9.x 基本一致。两个排障要点：`RejectedExecutionException` 只打 **WARN** 并返回 false，调用方 `processKey` 会因此 `closeSocket`——所以「线程池满导致连接被直接关掉」在日志里是一条 warn，而不是 error；而 `sc.run()` 这条非 dispatch 路径是**在 Poller 线程上同步执行**的，任何用 `dispatch=false` 的调用点都要保证不阻塞。

### SocketProcessor

`SocketProcessor` 就是 worker 线程里跑的那个 Runnable：先把没做完的 TLS 握手补完，再调 `handler.process()`（`AbstractProtocol.process()`）。到这一行，协议层才正式接手字节。

```java
protected class SocketProcessor extends SocketProcessorBase<NioChannel> {

    public SocketProcessor(SocketWrapperBase<NioChannel> socketWrapper, SocketEvent event) {
        super(socketWrapper, event);
    }

    @Override
    protected void doRun() {
        /*
         * Do not cache and re-use the value of socketWrapper.getSocket() in this method. If the socket closes the
         * value will be updated to CLOSED_NIO_CHANNEL and the previous value potentially re-used for a new
         * connection. That can result in a stale cached value which in turn can result in unintentionally closing
         * currently active connections.
         */
        Poller poller = NioEndpoint.this.poller;
        if (poller == null) {
            socketWrapper.close();
            return;
        }

        try {
            int handshake;
            try {
                if (socketWrapper.getSocket().isHandshakeComplete()) {
                    // No TLS handshaking required. Let the handler
                    // process this socket / event combination.
                    handshake = 0;
                } else if (event == SocketEvent.STOP || event == SocketEvent.DISCONNECT ||
                        event == SocketEvent.ERROR) {
                    // Unable to complete the TLS handshake. Treat it as
                    // if the handshake failed.
                    handshake = -1;
                } else {
                    handshake = socketWrapper.getSocket().handshake(event == SocketEvent.OPEN_READ,
                            event == SocketEvent.OPEN_WRITE);
                    // ... 握手完成后状态必然是 OPEN_READ
                    event = SocketEvent.OPEN_READ;
                }
            } catch (IOException ioe) {
                handshake = -1;
                if (logHandshake.isDebugEnabled()) {
                    logHandshake.debug(sm.getString("endpoint.err.handshake", socketWrapper.getRemoteAddr(),
                            Integer.toString(socketWrapper.getRemotePort())), ioe);
                }
            } catch (CancelledKeyException ckx) {
                handshake = -1;
            }
```

Process the request from this socket, call `AbstractProtocol.process()` -> [Processor.process()](/docs/CS/Framework/Tomcat/Connector.md?id=processor)

```java
            if (handshake == 0) {
                SocketState state;
                // Process the request from this socket
                state = getHandler().process(socketWrapper,
                        Objects.requireNonNullElse(event, SocketEvent.OPEN_READ));
                if (state == SocketState.CLOSED) {
                    socketWrapper.close();
                }
            } else if (handshake == -1) {
                getHandler().process(socketWrapper, SocketEvent.CONNECT_FAIL);
                socketWrapper.close();
            } else if (handshake == SelectionKey.OP_READ) {
                socketWrapper.registerReadInterest();
            } else if (handshake == SelectionKey.OP_WRITE) {
                socketWrapper.registerWriteInterest();
            }
        } catch (CancelledKeyException cx) {
            socketWrapper.close();
        } catch (VirtualMachineError vme) {
            ExceptionUtils.handleThrowable(vme);
        } catch (Throwable t) {
            log.error(sm.getString("endpoint.processing.fail"), t);
            socketWrapper.close();
        } finally {
            socketWrapper = null;
            event = null;
            // return to cache
            if (running && processorCache != null) {
                processorCache.push(this);
            }
        }
    }
}
```

四处变化：

1. **TLS 握手日志有了专属 logger**：`logHandshake = LogFactory.getLog(NioEndpoint.class.getName() + ".handshake")`。这意味着可以只把握手失败调成 debug 而不动全局级别——排 handshake 问题时单独开这个 logger 即可。
2. `IOException` 与 `CancelledKeyException` 的 catch **拆开了**（9.x 合并成一行），因为前者现在要打印远端地址与端口。
3. `event == null` 的分支被 `Objects.requireNonNullElse(event, SocketEvent.OPEN_READ)` 取代。
4. 所有 `poller.cancelledKey(getSelectionKey(), socketWrapper)` 变成 `socketWrapper.close()`；`finally` 的归还条件同样去掉了 `!paused`。

顶部的注释解释了为什么 `socketWrapper.getSocket()` 不能被缓存复用：socket 关闭后该值会被换成 `CLOSED_NIO_CHANNEL` 常量，而旧值可能被下一个连接复用，缓存会导致误关活跃连接。

## Processing

从 `Poller` 把 socket 交出来，到 servlet 的 `service()` 被调用，中间要过三段：Processor 解析协议、Adapter 建立容器语义、Pipeline 把请求按容器层级递下去。这一节按这个顺序走；走完再回头看一眼两条协议共用的基类，然后进响应方向。

### Processor

**Processor 的活是把字节翻译成 Tomcat 的 request / response，再用 `SocketState` 告诉 endpoint 下一步怎么办。**

继承关系在 11 保持两段：`AbstractProcessorLight`（只负责状态与 `SocketState` 推进）→ `AbstractProcessor`（加上 request/response、action 分派、异步与升级状态）→ `Http11Processor` / `AjpProcessor`。拆开的动机是升级后的连接（WebSocket、HTTP/2）不需要完整的 request/response 语义，却也要能被 endpoint 以同一个 `Handler.process()` 接口驱动。

`AbstractProcessorLight.process()`
-> [Http11Processor.service()](/docs/CS/Framework/Tomcat/Connector.md?id=http11processor)
-> [CoyoteAdapter.service()](/docs/CS/Framework/Tomcat/Connector.md?id=adapter)
-> [StandardWrapperValve.invoke()](/docs/CS/Framework/Tomcat/Connector.md?id=invoke)

返回值 `SocketState` 定义在 `AbstractEndpoint.Handler` 接口内部（`AbstractEndpoint.java`），它是 endpoint 与 processor 之间唯一的协议：`OPEN` 表示连接可继续处理下一个请求、`LONG` 表示长处理（异步或请求体未读完）、`CLOSED` 表示关闭、`UPGRADING` 表示交给升级处理器、`SENDFILE` 表示还有 sendfile 未完。endpoint 侧只按这个枚举决定要不要 `socketWrapper.close()`，不理解 HTTP 语义。

#### Http11Processor

下面这段按 11.0.26 复核过，与源码逐行对应（`coyote/http11/Http11Processor.java`）。它是整个 connector 里最稳定的一块——keep-alive 循环、升级判定、异步让出、sendfile 收尾的结构多年未变：

```java
public class Http11Processor extends AbstractProcessor {
    @Override
    public SocketState service(SocketWrapperBase<?> socketWrapper)
            throws IOException {
        RequestInfo rp = request.getRequestProcessor();
        rp.setStage(org.apache.coyote.Constants.STAGE_PARSE);

        // Setting up the I/O
        setSocketWrapper(socketWrapper);

        // Flags
        keepAlive = true;
        openSocket = false;
        readComplete = true;
        boolean keptAlive = false;
        SendfileState sendfileState = SendfileState.DONE;

        while (!getErrorState().isError() && keepAlive && !isAsync() && upgradeToken == null &&
                sendfileState == SendfileState.DONE && !protocol.isPaused()) {

            // Parsing the request header
            try {
                if (!inputBuffer.parseRequestLine(keptAlive, protocol.getConnectionTimeout(),
                        protocol.getKeepAliveTimeout())) {
                    if (inputBuffer.getParsingRequestLinePhase() == -1) {
                        return SocketState.UPGRADING;
                    } else if (handleIncompleteRequestLineRead()) {
                        break;
                    }
                }

                // Process the Protocol component of the request line
                // Need to know if this is an HTTP 0.9 request before trying to
                // parse headers.
                prepareRequestProtocol();

                if (protocol.isPaused()) {
                    // 503 - Service unavailable
                    response.setStatus(503);
                    setErrorState(ErrorState.CLOSE_CLEAN, null);
                } else {
                    keptAlive = true;
                    // Set this every time in case limit has been changed via JMX
                    request.getMimeHeaders().setLimit(protocol.getMaxHeaderCount());
                    // Don't parse headers for HTTP/0.9
                    if (!http09 && !inputBuffer.parseHeaders()) {
                        // We've read part of the request, don't recycle it
                        // instead associate it with the socket
                        openSocket = true;
                        readComplete = false;
                        break;
                    }
                    if (!protocol.getDisableUploadTimeout()) {
                        socketWrapper.setReadTimeout(protocol.getConnectionUploadTimeout());
                    }
                }
            } catch (IOException e) {
                setErrorState(ErrorState.CLOSE_CONNECTION_NOW, e);
                break;
            } catch (Throwable t) {
                ExceptionUtils.handleThrowable(t);
                UserDataHelper.Mode logMode = userDataHelper.getNextMode();
                if (logMode != null) {
                    String message = sm.getString("http11processor.header.parse");
                    switch (logMode) {
                        case INFO_THEN_DEBUG:
                            message += sm.getString("http11processor.fallToDebug");
                            //$FALL-THROUGH$
                        case INFO:
                            log.info(message, t);
                            break;
                        case DEBUG:
                            log.debug(message, t);
                    }
                }
                // 400 - Bad Request
                response.setStatus(400);
                setErrorState(ErrorState.CLOSE_CLEAN, t);
            }
```

`while` 条件里的六个判据就是「这个线程还能继续吃下一个请求」的完整定义：没出错、keep-alive 未断、不是异步、没有待升级、sendfile 已排空、connector 未暂停。任何一个不满足就跳出循环去算返回值。

`UserDataHelper` 是解析异常刷屏的限流器：恶意/畸形请求会连续触发 400，第一档打 INFO，之后降到 DEBUG，一段时间后（`fallToDebug`）再回到 INFO。所以「日志里偶尔出现 header parse 异常」是设计行为，不是丢日志。

`request.getMimeHeaders().setLimit(protocol.getMaxHeaderCount())` 那行注释「Set this every time in case limit has been changed via JMX」值得留意：头部数量上限是**每请求重设**的，因为可以通过 JMX 热改，见 [Metrics 与 JMX](/docs/CS/Framework/Tomcat/Tomcat.md?id=jmx)。

Has an upgrade been requested?

```java
            // Has an upgrade been requested?
            if (isConnectionToken(request.getMimeHeaders(), "upgrade")) {
                // Check the protocol
                String requestedProtocol = request.getHeader("Upgrade");

                UpgradeProtocol upgradeProtocol = protocol.getUpgradeProtocol(requestedProtocol);
                if (upgradeProtocol != null) {
                    if (upgradeProtocol.accept(request)) {
                        // Create clone of request for upgraded protocol
                        Request upgradeRequest = null;
                        try {
                            upgradeRequest = cloneRequest(request);
                        } catch (ByteChunk.BufferOverflowException ioe) {
                            response.setStatus(HttpServletResponse.SC_REQUEST_ENTITY_TOO_LARGE);
                            setErrorState(ErrorState.CLOSE_CLEAN, null);
                        } catch (IOException ioe) {
                            response.setStatus(HttpServletResponse.SC_INTERNAL_SERVER_ERROR);
                            setErrorState(ErrorState.CLOSE_CLEAN, ioe);
                        }

                        if (upgradeRequest != null) {
                            // Complete the HTTP/1.1 upgrade process
                            response.setStatus(HttpServletResponse.SC_SWITCHING_PROTOCOLS);
                            response.setHeader("Connection", "Upgrade");
                            response.setHeader("Upgrade", requestedProtocol);
                            action(ActionCode.CLOSE, null);
                            getAdapter().log(request, response, 0);

                            // Continue processing using new protocol
                            InternalHttpUpgradeHandler upgradeHandler =
                                    upgradeProtocol.getInternalUpgradeHandler(socketWrapper, getAdapter(), upgradeRequest);
                            UpgradeToken upgradeToken = new UpgradeToken(upgradeHandler, null, null, requestedProtocol);
                            action(ActionCode.UPGRADE, upgradeToken);
                            return SocketState.UPGRADING;
                        }
                    }
                }
            }
```

这段是 WebSocket 与 HTTP/2 共用的升级入口。三个要点：

1. 判据是 `Connection` 头含 `upgrade` token **且** `Upgrade` 头的值能在 `protocol.getUpgradeProtocol(name)` 的注册表里查到——查不到就按普通 HTTP/1.1 请求继续处理，而不是报错。
2. `cloneRequest(request)` 必须克隆：升级后的协议要拿到一份独立的 request 副本，因为原 request 马上要被 recycle 回池子。
3. `action(ActionCode.UPGRADE, upgradeToken)` 之后立刻 `return SocketState.UPGRADING`，把这条连接的 processor 换成 `UpgradeProcessorInternal`，见 [WebSocket](/docs/CS/Framework/Tomcat/WebSocket.md)。

```java
            if (getErrorState().isIoAllowed()) {
                // Setting up filters, and parse some request headers
                rp.setStage(org.apache.coyote.Constants.STAGE_PREPARE);
                try {
                    prepareRequest();
                } catch (Throwable t) {
                    ExceptionUtils.handleThrowable(t);
                    // 500 - Internal Server Error
                    response.setStatus(500);
                    setErrorState(ErrorState.CLOSE_CLEAN, t);
                }
            }

            int maxKeepAliveRequests = protocol.getMaxKeepAliveRequests();
            if (maxKeepAliveRequests == 1) {
                keepAlive = false;
            } else if (maxKeepAliveRequests > 0 &&
                    socketWrapper.decrementKeepAlive() <= 0) {
                keepAlive = false;
            }
```

`prepareRequest()` 是「解析请求头但**不读请求体**」的地方：Host、Content-Length、Transfer-Encoding、Expect、Cookie、Range 等都在这里落到 `request`/`response` 上。`maxKeepAliveRequests == 1` 被特判成直接关连接，而不是等 `decrementKeepAlive()` 归零——这是为了兼容「一条连接只服务一个请求」的配置语义。

Process the request in the [adapter](/docs/CS/Framework/Tomcat/Connector.md?id=adapter)

```java
            if (getErrorState().isIoAllowed()) {
                try {
                    rp.setStage(org.apache.coyote.Constants.STAGE_SERVICE);
                    getAdapter().service(request, response);
                    // Handle when the response was committed before a serious
                    // error occurred.  Throwing a ServletException should both
                    // set the status to 500 and set the errorException.
                    // If we fail here, then the response is likely already
                    // committed, so we can't try and set headers.
                    if (keepAlive && !getErrorState().isError() && !isAsync() &&
                            statusDropsConnection(response.getStatus())) {
                        setErrorState(ErrorState.CLOSE_CLEAN, null);
                    }
                } catch (InterruptedIOException e) {
                    setErrorState(ErrorState.CLOSE_CONNECTION_NOW, e);
                } catch (HeadersTooLargeException e) {
                    log.error(sm.getString("http11processor.request.process"), e);
                    // The response should not have been committed but check it
                    // anyway to be safe
                    if (response.isCommitted()) {
                        setErrorState(ErrorState.CLOSE_NOW, e);
                    } else {
                        response.reset();
                        response.setStatus(500);
                        setErrorState(ErrorState.CLOSE_CLEAN, e);
                        response.setHeader("Connection", "close"); // TODO: Remove
                    }
                } catch (Throwable t) {
                    ExceptionUtils.handleThrowable(t);
                    log.error(sm.getString("http11processor.request.process"), t);
                    // 500 - Internal Server Error
                    response.setStatus(500);
                    setErrorState(ErrorState.CLOSE_CLEAN, t);
                    getAdapter().log(request, response, 0);
                }
            }

            // Finish the handling of the request
            rp.setStage(org.apache.coyote.Constants.STAGE_ENDINPUT);
            if (!isAsync()) {
                // If this is an async request then the request ends when it has
                // been completed. The AsyncContext is responsible for calling
                // endRequest() in that case.
                endRequest();
            }
            rp.setStage(org.apache.coyote.Constants.STAGE_ENDOUTPUT);

            // If there was an error, make sure the request is counted as
            // and error, and update the statistics counter
            if (getErrorState().isError()) {
                response.setStatus(500);
            }

            if (!isAsync() || getErrorState().isError()) {
                request.updateCounters();
                if (getErrorState().isIoAllowed()) {
                    inputBuffer.nextRequest();
                    outputBuffer.nextRequest();
                }
            }

            if (!protocol.getDisableUploadTimeout()) {
                int connectionTimeout = protocol.getConnectionTimeout();
                if (connectionTimeout > 0) {
                    socketWrapper.setReadTimeout(connectionTimeout);
                } else {
                    socketWrapper.setReadTimeout(0);
                }
            }

            rp.setStage(org.apache.coyote.Constants.STAGE_KEEPALIVE);

            sendfileState = processSendfile(socketWrapper);
        }

        rp.setStage(org.apache.coyote.Constants.STAGE_ENDED);

        if (getErrorState().isError() || (protocol.isPaused() && !isAsync())) {
            return SocketState.CLOSED;
        } else if (isAsync()) {
            return SocketState.LONG;
        } else if (isUpgrade()) {
            return SocketState.UPGRADING;
        } else {
            if (sendfileState == SendfileState.PENDING) {
                return SocketState.SENDFILE;
            } else {
                if (openSocket) {
                    if (readComplete) {
                        return SocketState.OPEN;
                    } else {
                        return SocketState.LONG;
                    }
                } else {
                    return SocketState.CLOSED;
                }
            }
        }
    }
}
```

`STAGE_*` 这一串不只是埋点，它是**判断请求处于哪一阶段的唯一依据**，有三个真实消费方：

```java
public boolean isProcessing() {
    return reqProcessorMX.getStage() == Constants.STAGE_SERVICE;
}
```

`isProcessing()` 用 `STAGE_SERVICE` 表达「正在被容器处理」；`RequestInfo` 本身作为 `type=RequestProcessor` 的 JMX MBean 注册（`AbstractProtocol.java`），所以 stage 是可监控属性，能直接查——这是「线程池看着全忙但吞吐为 0」时该看的指标：全部停在 `STAGE_PARSE`/`STAGE_KEEPALIVE` 说明在等客户端，停在 `STAGE_SERVICE` 说明卡在应用里。第三个消费方是异步链路：`AsyncContextImpl.java` 会把 `rp.getStage()` 转成字符串放进错误信息，所以异步超时的日志里那个数字就是 stage。

常量定义在 `coyote/Constants.java`（`STAGE_PARSE = 1`、`STAGE_SERVICE = 3`、`STAGE_KEEPALIVE = 6`），字段与读写在 `RequestInfo.java`。

`upload timeout` 的切换逻辑常被误解：解析完请求头后把读超时改成 `connectionUploadTimeout`（等请求体），请求处理完再改回 `connectionTimeout`（等下一个请求）。所以「客户端发完 header 就慢慢发 body」占用连接的时间由前者控制，而不是 `connectionTimeout`。

返回值的判定顺序也值得记：错误优先于异步，异步优先于升级，`openSocket && !readComplete` 才返回 `LONG`。这解释了为什么半包请求（header 读了一半）不会被 recycle——它带着 request 一起挂在 socket 上，下次可读时继续。错误响应本身的呈现策略（应用 `<error-page>` → Context 错误页 → 默认报告阀）见 [ErrorPage](/docs/CS/Framework/Tomcat/ErrorPage.md)。

### When keep-alive ends

keep-alive 不是「配了就一直连着」，`Http11Processor` 里有五处会把它关掉：

| 触发 | 位置 | 结果 |
| :-- | :-- | :-- |
| HTTP/1.0 且没带 `Connection: keep-alive` | `prepareRequestProtocol()` | `keepAlive = false`，响应带 `Connection: close` |
| `Expect: 100-continue` 却拿到非 2xx 的最终响应 | `checkExpectationAndResponseStatus()` | 客户端可能仍会发 body，只能关连接来对齐下一次请求 |
| 剩余待吞的 body 超过 `maxSwallowSize` | `checkMaxSwallowSize()` | 关连接——不值得为复用一条连接去读掉 10 MB 无用 body |
| 响应码命中 `statusDropsConnection()` | `endRequest()` | 400 / 408 / 411 / 413 / 414 / 500 / 501 / 503 一律断 |
| 达到 `maxKeepAliveRequests` | `socketWrapper.decrementKeepAlive()` | 默认 100 次后断开 |

<div style="text-align: center;">

![三个计时器与五个断点](./img/connector-keepalive-timeline.svg)

</div>

<p style="text-align: center;">图 5. 一条 keep-alive 连接上的三个计时器与五个断点：计时器管「多久」，断点管「何时不再复用」，两类原因最后都体现为响应头上的 Connection: close。</p>

```java
private void checkMaxSwallowSize() {
    long contentLength = -1;
    try {
        contentLength = request.getContentLengthLong();
    } catch (Exception ignore) {
        // Ignore, an error here is already processed in prepareRequest
    }
    if (contentLength > 0 && protocol.getMaxSwallowSize() > -1 &&
            (contentLength - request.getBytesRead() > protocol.getMaxSwallowSize())) {
        keepAlive = false;
    }
}
```

再叠加一条时间维度：连接空闲超过 `keepAliveTimeout`（未单独设置时取 `connectionTimeout`）也会被 poller 的读超时关掉。所以「长连接被莫名断开」的排查顺序是：先看响应头有没有 `Connection: close`，再对照上面五行，最后才怀疑网络。

### Adapter

**Adapter 是两半之间唯一的缝合点**：把 Tomcat 的 `Request` 变成 `HttpServletRequest`，交给 `Engine`，再由 `Engine` 的 Pipeline 从 `getFirst()` 开始一路 `invoke` 下去。

`Adapter` 接口有两个入口，对应同步与异步两条路：`service()` 处理首次请求，`asyncDispatch()` 处理 `AsyncContext` 的重新派发。后者在 9.x 的笔记里几乎没被提过，而它是异步链路真正容易出错的地方。先看 `service()`（`catalina/connector/CoyoteAdapter.java`）：

```java
public class CoyoteAdapter implements Adapter {
    @Override
    public void service(org.apache.coyote.Request req, org.apache.coyote.Response res)
            throws Exception {

        Request request = (Request) req.getNote(ADAPTER_NOTES);
        Response response = (Response) res.getNote(ADAPTER_NOTES);

        if (request == null) {
            // Create objects
            request = connector.createRequest(req);
            response = connector.createResponse(res);

            // Link objects
            request.setResponse(response);
            response.setRequest(request);

            // Set as notes
            req.setNote(ADAPTER_NOTES, request);
            res.setNote(ADAPTER_NOTES, response);
        }
        /*
         * Set query string encoding on every request in case the previous request changed it. It cannot be reset in
         * Parameters.recyle() as Parameters does not have access to the Connector to obtain the default.
         */
        req.getParameters().setQueryStringCharset(connector.getURICharset());

        if (connector.getXpoweredBy()) {
            response.addHeader("X-Powered-By", POWERED_BY);
        }

        boolean async = false;
        boolean postParseSuccess = false;

        req.setRequestThread();
```

这一层的核心职责是 **note 机制**：`org.apache.coyote.Request`（协议层）与 `org.apache.catalina.connector.Request`（容器层）是**两个对象**，靠 `req.getNote(ADAPTER_NOTES)` 互相引用，而不是继承或包装字段。好处是协议层完全不需要知道 Catalina 的存在——这也是 AJP/HTTP/2/升级处理器能共用同一套容器代码的原因。

> [!WARNING]
> 下面 `service()` 片段里异步读回调处的 `request.getContext().bind(null)` / `unbind(oldCL)` 是 11 的**单参**签名。旧稿的 `bind(false, null)` / `unbind(false, oldCL)`（9.0/10.1 双参）在 11 已不存在，照抄会编译不过——与 [memory](/docs/CS/Framework/Tomcat/memory.md) 里 `ContainerBase` 的 `bind`/`unbind` 是同一处 API 变更。

`setRequestThread()` 在 11 取代了旧版的 `req.getRequestProcessor().setWorkerThreadName(THREAD_NAME.get())`：

```java
public void clearRequestThread() {
    threadId = 0;
}

public void setRequestThread() {
    Thread t = Thread.currentThread();
    threadId = t.getId();
    getRequestProcessor().setWorkerThreadName(t.getName());
}
```

变化不只是封装：**新增的是 `threadId`（long）而不是线程名（String）**。线程名继续保留只为排障可读，但「这个请求当前是不是被它的归属线程在处理」这种检查改用 id 比较，避免字符串比较与 ThreadLocal 读取。异步 dispatch 换线程时，这对方法成对出现在进入与退出点。

`X-Powered-By` 在 11 仍然存在，值里的规范版本可作版本自证：

```java
private static final String POWERED_BY = "Servlet/6.1 JSP/4.0 " + "(" + ServerInfo.getServerInfo() + " Java/" +
```

Call the [first Valve.invoke()](/docs/CS/Framework/Tomcat/Connector.md?id=pipeline) of Pipeline

```java
        try {
            // Parse and set Catalina and configuration specific
            // request parameters
            postParseSuccess = postParseRequest(req, request, res, response);
            if (postParseSuccess) {
                // check valves if we support async
                request.setAsyncSupported(connector.getService().getContainer().getPipeline().isAsyncSupported());
                // Calling the container
                connector.getService().getContainer().getPipeline().getFirst().invoke(request, response);
            }
            if (request.isAsync()) {
                async = true;
                ReadListener readListener = req.getReadListener();
                if (readListener != null && request.isFinished()) {
                    // Possible the all data may have been read during service()
                    // method so this needs to be checked here
                    ClassLoader oldCL = null;
                    try {
                        oldCL = request.getContext().bind(null);
                        if (req.sendAllDataReadEvent()) {
                            req.getReadListener().onAllDataRead();
                        }
                    } finally {
                        request.getContext().unbind(oldCL);
                    }
                }

                Throwable throwable =
                        (Throwable) request.getAttribute(RequestDispatcher.ERROR_EXCEPTION);

                // If an async request was started, is not going to end once
                // this container thread finishes and an error occurred, trigger
                // the async error process
                if (!request.isAsyncCompleting() && throwable != null) {
                    request.getAsyncContextInternal().setErrorState(throwable, true);
                }
            } else {
                request.finishRequest();
                response.finishResponse();
            }

        } catch (IOException e) {
            // Ignore
        } finally {
            AtomicBoolean error = new AtomicBoolean(false);
            res.action(ActionCode.IS_ERROR, error);

            if (request.isAsyncCompleting() && error.get()) {
                // Connection will be forcibly closed which will prevent
                // completion happening at the usual point. Need to trigger
                // call to onComplete() here.
                res.action(ActionCode.ASYNC_POST_PROCESS, null);
                async = false;
            }

            // Access log
            if (!async && postParseSuccess) {
                // Log only if processing was invoked.
                // If postParseRequest() failed, it has already logged it.
                Context context = request.getContext();
                Host host = request.getHost();
                // ... context 为 null 时降级到 host / engine 记录
                long time = System.nanoTime() - req.getStartTimeNanos();
                if (context != null) {
                    context.logAccess(request, response, time, false);
                } else if (response.isError()) {
                    if (host != null) {
                        host.logAccess(request, response, time, false);
                    } else {
                        connector.getService().getContainer().logAccess(
                                request, response, time, false);
                    }
                }
            }

            req.getRequestProcessor().setWorkerThreadName(null);
            req.clearRequestThread();

            // Recycle the wrapper request and response
            if (!async) {
                updateWrapperErrorCount(request, response);
                request.recycle();
                response.recycle();
            }
        }
    }
}
```

三个必须记住的行为：

1. **访问日志按容器层级降级**。`context` 为 null（映射失败或连接已被别的线程回收）时落到 host，再落到 engine。所以「某个 app 的 access log 少了几条 404」通常是它们记到了 `localhost_access_log` 之外的那份日志里。
2. **异步请求不 recycle**。`if (!async)` 这个条件是整个对象池语义的关键：异步请求的 request/response 还活着，回收由 `asyncDispatch()` 完成路径负责。
3. `catch (IOException e) { // Ignore }` 是真实的源码——客户端在响应写完前断开属于常态，这里刻意不记日志。真正的断开异常在更内层被包成 `ClientAbortException` 处理，见下面 invoke 的 catch 分支。

`asyncDispatch()`与 `service()` 结构对称，差异在于它多了一段「异步错误上报」的处理（`response.isErrorReportRequired()` 时走 `getPipeline().getFirst().invoke()`，/），并且它要求 `request != null` 否则直接抛 `IllegalStateException`。

### URI decoding and mapping

`postParseRequest()` 是 Adapter 里最密的一段：从 `requestURI()` 的原始字节走到 `request.getMappingData()` 填好，中间六道处理，每道都能把请求挡回去。

<div style="text-align: center;">

![URI 从字节到 mapping 的六道闸](./img/connector-uri-gates.svg)

</div>

<p style="text-align: center;">图 6. URI 从字节到 mapping 的六道闸：剥路径参数 → %xx 解码 → normalize → 字符解码 → Mapper.map → Pipeline；右侧是每一道的出口（400 / 302 / 405）。</p>

核心那几行连起来看，顺序不能换：

```java
// Copy the raw URI to the decodedURI
decodedURI.duplicate(undecodedURI);

// Parse (and strip out) the path parameters
parsePathParameters(req, request);

// URI decoding
// %xx decoding of the URL
try {
    req.getURLDecoder().convert(decodedURI.getByteChunk(),
            connector.getEncodedSolidusHandlingInternal(),
            connector.getEncodedReverseSolidusHandlingInternal());
} catch (IOException ioe) {
    response.sendError(400, sm.getString("coyoteAdapter.invalidURIWithMessage", ioe.getMessage()));
}
// Normalization
if (normalize(req.decodedURI(), connector.getAllowBackslash())) {
    // Character decoding
    convertURI(decodedURI, request);
} else {
    response.sendError(400, sm.getString("coyoteAdapter.invalidURI"));
}
```

四个细节：

- **先剥路径参数，再解码**。`parsePathParameters()` 在解码之前把 `;name=value` 从路径上摘下来，`;jsessionid` 就是靠它进的 `request.getPathParameter()`——所以在解码后的路径里找不到分号参数，它不是丢了，是被提前收走了；
- **`%xx` 解码的两种斜杠各有开关**。`%2F` 默认 `REJECT`（直接 400），`%5C` 默认 `DECODE`——这个默认值就是防「编码斜杠绕过 `normalize` 做路径穿越」的那道锁；
- **`normalize()` 在字符解码之前**。它只处理字节层面的 `.` / `..` / 空段，越出根目录立即返回 false → 400；
- **`convertURI()` 之后不再 normalize**。源码注释给了理由：`URIEncoding` 只允许 US-ASCII 超集，字符解码不可能再造出 `.` 或 `/`。

映射阶段还有三个容易忽略的行为：

| 行为 | 代码位置 | 后果 |
| :-- | :-- | :-- |
| 没有匹配到 Context 也继续 | `if (request.getContext() == null) return true;` | 让 rewrite Valve 或 `ErrorReportValve` 有机会改写，404 不是在这里判的 |
| 多版本 webapp 二次映射 | 遍历 `mappingData.contexts` 用 session 定位版本，命中不同 context 就 `recycle` 后重映射 | 同路径多版本部署时，请求会按「会话属于哪个版本」落到对应版本 |
| Context 处于 paused | `Thread.sleep(1000)` 后清空 mapping 再来一遍 | 热部署窗口里会看到整 1 秒的额外延迟，这不是卡死 |

补斜杠的重定向也在这里，且会保留 query 与 URL 里的 session id：

```java
MessageBytes redirectPathMB = request.getMappingData().redirectPath;
if (!redirectPathMB.isNull()) {
    String redirectPath = URLEncoder.DEFAULT.encode(redirectPathMB.toString(), StandardCharsets.UTF_8);
    String query = request.getQueryString();
    if (request.isRequestedSessionIdFromURL()) {
        redirectPath = redirectPath + ";" + SessionConfig.getSessionUriParamName(request.getContext()) + "=" +
                request.getRequestedSessionId();
    }
    if (query != null) {
        redirectPath = redirectPath + "?" + query;
    }
    response.sendRedirect(redirectPath);
    request.getContext().logAccess(request, response, 0, true);
    return false;
}
```

所以 `/app` 跳 `/app/` 是一个 302，而不是内部改写——这也是为什么反向代理后面配错 `proxyName`/`proxyPort` 时会看到重定向指到内网地址：302 的 `Location` 由 `req.serverName()`/`serverPort()` 拼出来，而它们已经被 connector 上那两个属性覆盖过。

最后一道是方法过滤：`!allowTrace && TRACE` 时先把 wrapper 里允许的方法拼成 `Allow` 头，再回 405；`CONNECT` 更早，直接 501。这两处都发生在进容器之前，所以应用的 Filter 看不到这些请求。

### Pipeline

`Valve` 与 `Pipeline` 的契约、`setBasic()` 为什么要求「basic 永远最后执行」、`StandardPipeline` 的装配顺序，都在 [Valve](/docs/CS/Framework/Tomcat/Valve.md) 里，这里只看它对 Connector 的那一面：**Adapter 只能通过 `getPipeline().getFirst().invoke()` 进入容器，而每层 basic valve 负责把请求交给下一层的 `getFirst()`**。

每层 pipeline 在 tail 都会调用下层 Container 的 pipeline 第一个 valve，四层就这么编织起来：

```java
final class StandardEngineValve extends ValveBase {
    @Override
    public void invoke(Request request, Response response) throws IOException, ServletException {

        // Select the Host to be used for this Request
        Host host = request.getHost();
        // ...
        // Ask this Host to process this request
        host.getPipeline().getFirst().invoke(request, response);
    }
}
```

<div style="text-align: center;">

![Pipeline 的跨层编织](./img/connector-pipeline.svg)

</div>

<p style="text-align: center;">图 7. Pipeline 的跨层编织：一个请求依次穿过 Engine / Host / Context / Wrapper 四条管道。图读法：左列是容器层级，右列是那层的 basic valve；横箭头是「左调右」，竖箭头是「basic 里再往下钻」。</p>

> [!TIP]
> 这不是一条长链——四层各有各的 pipeline，调用关系是嵌套而不是串联。

请求最终落到 `StandardWrapperValve`：它取 servlet 实例、建 filter chain、把请求交给 `service()`，并把耗时记进 `RequestProcessor` 的 MBean。容器四件套与 `getPipeline()` 的归属见 [Container](/docs/CS/Framework/Tomcat/Container.md)。

#### invoke

Below StandardWrapperValve does:

1. Create the [filter chain](/docs/CS/Framework/Tomcat/Connector.md?id=createfilterchain) for this request
2. Invoke the servlet we are managing in [doFilter](/docs/CS/Framework/Tomcat/Connector.md?id=dofilter), respecting the rules regarding servlet lifecycle

（旧版这里还写着「以及 SingleThreadModel 支持」——该接口在 11 全源码零命中，已彻底移除。）

```java
final class StandardWrapperValve extends ValveBase {
    public final void invoke(Request request, Response response)
            throws IOException, ServletException {

        boolean unavailable = false;
        Throwable throwable = null;
        // This should be a Request attribute...
        long t1 = System.currentTimeMillis();
        requestCount.incrementAndGet();
        StandardWrapper wrapper = (StandardWrapper) getContainer();
        Servlet servlet = null;
        Context context = (Context) wrapper.getParent();

        // Check for the application being marked unavailable
        if (!context.getState().isAvailable()) {
            response.sendError(HttpServletResponse.SC_SERVICE_UNAVAILABLE,
                    sm.getString("standardContext.isUnavailable"));
            unavailable = true;
        }

        // Check for the servlet being marked unavailable
        if (!unavailable && wrapper.isUnavailable()) {
            // ... Retry-After 与 503 / 404 的三态判定，与下面 allocate 的 catch 分支同构
            unavailable = true;
        }

        // Allocate a servlet instance to process this request
        try {
            if (!unavailable) {
                servlet = wrapper.allocate();
            }
        } catch (UnavailableException e) {
            // ...
        } catch (ServletException e) {
            // ...
        } catch (Throwable e) {
            ExceptionUtils.handleThrowable(e);
            // ...
            servlet = null;
        }

        MessageBytes requestPathMB = request.getRequestPathMB();
        DispatcherType dispatcherType = DispatcherType.REQUEST;
        if (request.getDispatcherType() == DispatcherType.ASYNC) {
            dispatcherType = DispatcherType.ASYNC;
        }
        request.setAttribute(Globals.DISPATCHER_TYPE_ATTR, dispatcherType);
        request.setAttribute(Globals.DISPATCHER_REQUEST_PATH_ATTR, requestPathMB);
        // Create the filter chain for this request
        ApplicationFilterChain filterChain =
                ApplicationFilterFactory.createFilterChain(request, wrapper, servlet);

        // Call the filter chain for this request
        // NOTE: This also calls the servlet's service() method
        Container container = this.container;
        try {
            if ((servlet != null) && (filterChain != null)) {
                if (request.isAsyncDispatching()) {
                    request.getAsyncContextInternal().doInternalDispatch();
                } else {
                    filterChain.doFilter(request.getRequest(), response.getResponse());
                }
            }
        } catch (ClientAbortException | CloseNowException e) {
            if (container.getLogger().isDebugEnabled()) {
                container.getLogger().debug(sm.getString(
                        "standardWrapper.serviceException", wrapper.getName(),
                        context.getName()), e);
            }
            throwable = e;
            exception(request, response, e);
        } catch (IOException e) {
            // ... 记 error 并 exception()
        } catch (UnavailableException e) {
            // ... wrapper.unavailable(e)，刻意不存入 throwable
        } catch (ServletException e) {
            // ... rootCause 非 ClientAbortException 才记 error
        } catch (Throwable e) {
            // ...
        } finally {
            // Release the filter chain (if any) for this request
            if (filterChain != null) {
                filterChain.release();
            }

            // Deallocate the allocated servlet instance
            try {
                if (servlet != null) {
                    wrapper.deallocate(servlet);
                }
            } catch (Throwable e) { /* ... */ }

            // If this servlet has been marked permanently unloaded
            try {
                if ((servlet != null) && (wrapper.getAvailable() == Long.MAX_VALUE)) {
                    wrapper.unload();
                }
            } catch (Throwable e) { /* ... */ }
            long t2 = System.currentTimeMillis();

            long time = t2 - t1;
            processingTime += time;
            if (time > maxTime) maxTime = time;
            if (time < minTime) minTime = time;
        }
    }
}
```

四处值得单独解释：

**`context.getSwallowOutput()` 为 true 时，这段外面会再包一层 `SystemLogHandler.startCapture()`**（上面按常规路径展示，省略了那个分支）：servlet 里 `System.out`/`printStackTrace` 的输出被收进日志，而不是混进响应体——它是 `Context` 的属性，不是 connector 的。

**`ClientAbortException | CloseNowException` 只打 debug**。这两类是「客户端提前断开」，生产环境量很大；把它们按 error 记日志是最常见的日志噪音来源。而 `IOException` 仍然记 error——区分点是「能不能归因于客户端行为」。

**`Globals.DISPATCHER_TYPE_ATTR` 是 Filter 匹配的前置条件**。`createFilterChain` 要靠这个 attribute 决定哪些 filter 参与本次派发（`REQUEST`/`FORWARD`/`INCLUDE`/`ASYNC`/`ERROR`），所以它必须在建链之前设好。常量定义在 `org.apache.catalina.Globals`。

**`filterChain.release()` 在 finally 里**。这是 FilterChain 能被复用（见下一节）的前提：不 release 就等于把链对象泄漏给这个请求。

#### createFilterChain

Construct a FilterChain implementation that will wrap the execution of the specified servlet instance.

```java
public static ApplicationFilterChain createFilterChain(ServletRequest request,
                                                       Wrapper wrapper, Servlet servlet) {

    // If there is no servlet to execute, return null
    if (servlet == null) {
        return null;
    }

    // Create and initialize a filter chain object
    ApplicationFilterChain filterChain;
    if (request instanceof Request req) {
        filterChain = (ApplicationFilterChain) req.getFilterChain();
        if (filterChain == null) {
            filterChain = new ApplicationFilterChain();
            req.setFilterChain(filterChain);
        }
    } else {
        // Request dispatcher in use
        filterChain = new ApplicationFilterChain();
    }

    filterChain.setServlet(servlet);
    filterChain.setServletSupportsAsync(wrapper.isAsyncSupported());

    // Acquire the filter mappings for this Context
    StandardContext context = (StandardContext) wrapper.getParent();
    filterChain.setDispatcherWrapsSameObject(context.getDispatcherWrapsSameObject());
    FilterMap[] filterMaps = context.findFilterMaps();

    // ... 先按 URL 匹配加 filter，再按 servlet-name 匹配加 filter
    return filterChain;
}
```

与 9.x 的三处差异，都是 SecurityManager 移除的连带结果：

1. `if (Globals.IS_SECURITY_ENABLED) { /* 不复用 */ } else { /* 复用 */ }` 这层分支**整体消失**，复用变成无条件行为。旧版「开了 SecurityManager 就不回收 filterChain」的说明现在没有对应代码。
2. `if (request instanceof Request)` 改成了 **`instanceof` 模式匹配**（`request instanceof Request req`），Java 16+ 语法。
3. 新增 `filterChain.setDispatcherWrapsSameObject(context.getDispatcherWrapsSameObject())`——这个开关决定了下一节 `doFilter` 里那段 ThreadLocal 逻辑是否生效。

FilterChain 是每个请求会生成一个（准确说：是**每个请求向 `Request` 上挂的那一个复用**，所以同一连接上的 keep-alive 后续请求会重置它而不是新建）。两个 `for` 循环的次序（URL 匹配优先于 servlet-name 匹配）是 Servlet 规范要求的 filter 顺序语义，实现细节见 [Servlet 规范页](/docs/CS/Java/JDK/Servlet.md)。

#### doFilter

Invoke the next filter in this chain, passing the specified request and response.
If there are no more filters in this chain, invoke the [service()](/docs/CS/Framework/Tomcat/Connector.md) method of the servlet itself.

11 里 `doFilter` 是**一个扁平方法**，`internalDoFilter` 与 `doPrivileged` 包装都不存在了：

```java
@Override
public void doFilter(ServletRequest request, ServletResponse response)
        throws IOException, ServletException {
    // Call the next filter if there is one
    if (pos < n) {
        ApplicationFilterConfig filterConfig = filters[pos++];
        try {
            Filter filter = filterConfig.getFilter();

            if (request.isAsyncSupported() && !(filterConfig.getFilterDef().getAsyncSupportedBoolean())) {
                request.setAttribute(Globals.ASYNC_SUPPORTED_ATTR, Boolean.FALSE);
            }
            filter.doFilter(request, response, this);
        } catch (IOException | ServletException | RuntimeException e) {
            throw e;
        } catch (Throwable t) {
            ExceptionUtils.handleThrowable(t);
            throw new ServletException(sm.getString("filterChain.filter"), t);
        }
        return;
    }

    // We fell off the end of the chain -- call the servlet instance
    try {
        if (dispatcherWrapsSameObject) {
            lastServicedRequest.set(request);
            lastServicedResponse.set(response);
        }

        if (request.isAsyncSupported() && !servletSupportsAsync) {
            request.setAttribute(Globals.ASYNC_SUPPORTED_ATTR, Boolean.FALSE);
        }
        // Use potentially wrapped request from this point
        servlet.service(request, response);
    } catch (IOException | ServletException | RuntimeException e) {
        throw e;
    } catch (Throwable t) {
        ExceptionUtils.handleThrowable(t);
        throw new ServletException(sm.getString("filterChain.servlet"), t);
    } finally {
        if (dispatcherWrapsSameObject) {
            lastServicedRequest.set(null);
            lastServicedResponse.set(null);
        }
    }
}
```

责任链的实现方式值得注意：**不是装饰器嵌套，而是数组下标推进**（`filters[pos++]`）。filter 调 `chain.doFilter()` 就是递归进入下一格，返回后自然回溯——这也是为什么 filter 的 finally 顺序天然是后进先出。

`ASYNC_SUPPORTED_ATTR` 的**逐层降级**是规范要求的语义：只要链上任何 filter 或 servlet 没声明 `asyncSupported`，请求上的这个属性就被置为 false，后续若尝试 `startAsync()` 就会拿到 `IllegalStateException`。这是「加了个第三方 filter 之后异步突然报错」的根因，且报错点离原因很远。

`lastServicedRequest` / `lastServicedResponse` 是 `private static final ThreadLocal<>`，只在 `dispatcherWrapsSameObject` 为真时读写。它们存在的理由很具体：`RequestDispatcher.forward()/include()` 需要判断「传进来的还是不是同一个 request 对象」，而 Servlet 包装链会让对象身份不可靠——`Globals.DISPATCHER_TYPE_ATTR` 那套 attribute 加这两个 ThreadLocal 一起构成判定依据。代价是**静态 ThreadLocal 会跨请求残留**，所以 finally 里必须显式 set(null)。

We fell off the end of the chain -- call the [servlet.service()](/docs/CS/Java/JDK/Servlet.md?id=request-handling) instance

## What the base class holds

请求方向到这里走完了。转到响应方向之前，先回头看两条协议共用的父类：`AbstractProtocol` 是四个具体 handler（`Http11NioProtocol`、`Http11Nio2Protocol`、`AjpNioProtocol`、`AjpNio2Protocol`）的共同父类，读到这里再回看它替两条协议统一管了哪几个字段最省力——字段面比想象中小，需要记的只有四组：

| 字段 | 默认 | 作用与坑 |
| :-- | --: | :-- |
| `processorCache` | 200 | 协议层 Processor 对象池上限，`-1` 表示不限 |
| `maxHeaderCount` | 100 | 单请求的 header **条数**上限（不是字节数），超了 400；膨胀的 Cookie 通常先撞这条 |
| `clientCertProvider` | null | 只对 AJP 有意义：httpd 传过来的客户端证书交给哪个 JSSE Provider 解析 |
| `getUtilityExecutor()` | 由 Service 注入 | 异步超时扫描、`Connector.stop()` 之后的后台任务都挂在这里 |

`processorCache` 是全页最容易搞混的名字，因为 endpoint 上还有一个同名的：

| 属性 | 所属 | 默认 | 池里装什么 |
| :-- | :-- | --: | :-- |
| `processorCache` | `AbstractProtocol` | 200 | 协议 Processor（`Http11Processor` / `AjpProcessor`） |
| `socket.processorCache` | `SocketProperties` | 0（关） | `SocketProcessorBase`，即「一个 socket 事件要不要 new 一个 Runnable」 |

前者的上限在 `RecycledProcessors.push()` 里判断，超了不是简单丢弃，而是顺手把 MBean 注册摘掉：

```java
public boolean push(Processor processor) {
    int cacheSize = handler.getProtocol().getProcessorCache();
    boolean offer = cacheSize == -1 || size.get() < cacheSize;
    // avoid over growing our cache or add after we have stopped
    boolean result = false;
    if (offer) {
        result = super.push(processor);
        if (result) {
            size.incrementAndGet();
        }
    }
    if (!result) {
        handler.unregister(processor);
    }
    return result;
}
```

所以 `jconsole` 里 `RequestProcessor` 的实例数约等于「活跃连接 + 池里剩下的」，而池的上限由这个 200 决定。后者默认关闭，说明 11 的判断是「`SocketProcessor` 对象分配比池化更便宜」。

第三组是 upgrade 协议，它有一个时序陷阱：

```java
public void addUpgradeProtocol(UpgradeProtocol upgradeProtocol) {
    upgradeProtocols.add(upgradeProtocol);
}
```

`addUpgradeProtocol()` 只往 `List` 里塞一个对象，真正建索引是在 `init()` 的 `configureUpgradeProtocol()` 里——把 `Http2Protocol` 的 `getHttpUpgradeName()` 与 `getAlpnName()` 分别放进 `httpUpgradeProtocols`、`negotiatedProtocols` 两张 map。**运行期再调 `addUpgradeProtocol()` 不会生效**，因为没有人重跑 `configureUpgradeProtocol()`；`<UpgradeProtocol>` 必须写在 server.xml 里、在 connector 初始化之前。这也解释了「换个协议」的两条路为什么不同：AJP 是换 handler（`ProtocolHandler.create()`），HTTP/2 与 WebSocket 是挂 upgrade（`protocol` 属性一个字都不用改）。


## Request Body

请求体是 connector 里最容易被忽略的一段：同一条 socket 上的字节，可能被当成 urlencoded 参数、multipart 分段，或者根本没人读。三条路的入口、上限与失败语义都不同，排障时先确定请求落在哪条路上。

### urlencoded

只有 `application/x-www-form-urlencoded` 且方法是「允许带 body」的那几个（POST / PUT / DELETE 等，由 `Connector.isParseBodyMethod()` 判定）才会走这条路，并且是**懒解析**——第一次 `getParameter()` 才真正读 body。

```java
// java/org/apache/catalina/connector/Request.java
int maxPostSize = connector.getMaxPostSize();
if ((maxPostSize >= 0) && (len > maxPostSize)) {
    String message = sm.getString("coyoteRequest.postTooLarge");
    ...
    checkSwallowInput();
    parametersParseException =
            new InvalidParameterException(message, HttpServletResponse.SC_REQUEST_ENTITY_TOO_LARGE);
```

`maxPostSize` 默认 **2 MB**，超过直接给 413，且先调 `checkSwallowInput()`——这个顺序很关键：**拒绝之前先把 body 吞掉**，否则连接只能关掉。参数总量另有 `maxParameterCount`（默认 1000）兜底，到顶后新参数被丢弃。

### multipart

multipart 不是「有 `Content-Type` 就解析」，而是**必须先声明**。`parseParts()` 的第一段就是这个判断：

```java
// java/org/apache/catalina/connector/Request.java
MultipartConfigElement mce = getWrapper().getMultipartConfigElement();
if (mce == null) {
    if (context.getAllowCasualMultipartParsing()) {
        mce = new MultipartConfigElement(null, connector.getMaxPostSize(), connector.getMaxPostSize(),
                connector.getMaxPostSize());
    } else {
        if (explicit) {
            partsParseException = new IllegalStateException(sm.getString("coyoteRequest.noMultipartConfig"));
        } else {
            parts = Collections.emptyList();
        }
        return;
    }
}
```

四层限额，来自三个不同的地方：

| 限额 | 来源 | 默认 | 作用 |
| :-- | :-- | :-- | :-- |
| `maxFileSize` | `@MultipartConfig` / `<multipart-config>` | `-1` | 单个文件上限 |
| `maxRequestSize` | 同上 | `-1` | 整个 multipart 请求上限 |
| `fileSizeThreshold` | 同上 | `0` | 超过就落盘，0 表示全落盘 |
| `maxPostSize` | Connector | 2 MB | 非文件 part 的「name=value」总字节 |
| `maxPartCount` | Connector | **50** | 分段数量上限 |
| `maxPartHeaderSize` | Connector | **512** | 单个 part 的头部字节上限 |

part 数量的实际上限取的是**两个限制的较小值**：

```java
// java/org/apache/catalina/connector/Request.java
int partLimit = maxParameterCount;
if (partLimit > -1) {
    partLimit = partLimit - parameters.size();
}
int maxPartCount = this.maxPartCount;
if (maxPartCount > -1) {
    if (partLimit < 0 || partLimit > maxPartCount) {
        partLimit = maxPartCount;
    }
}
upload.setFileCountMax(partLimit);
```

还有一个不太直观的副作用：文件 part 不进参数表，但会 `maxParameterCount--`——所以一个表单带 3 个文件，剩余可用的普通字段配额就少 3 个；而 `getParameter()` 与 `getParts()` 的调用顺序，决定了「配额先给谁」。源码在 `parseParts()` 上方专门写了一段注释解释这件事，说明它是刻意设计而不是 bug。

临时文件落在 `MultipartConfigElement.location`，为空时落 `ServletContext.TEMPDIR`；`createUploadTargets` 为真时目录不存在会自动建。失败语义分三档：分段超限/请求体超限 → `InvalidParameterException` 带 413 并 swallow；`Content-Type` 不合法或文件名非法 → 500 的 `ServletException`；其余 IO 异常原样抛出。**失败时已经落盘的临时文件会被逐个删掉**，不会留垃圾。

### The Body Nobody Reads

第三种情况最常见也最容易被忽略：响应已经写完（401、403、413、重定向），请求体却还没读完。为了保住 keep-alive，容器会「吞掉」剩余 body，但只吞到 `maxSwallowSize` 为止：

- `maxSwallowSize` 默认 **2 MB**（`AbstractHttp11Protocol`）；
- 超过上限时，`checkMaxSwallowSize()` 直接把 `keepAlive` 置假，响应补 `Connection: close`；
- 客户端看到的现象是「服务端先返回了 413，然后连接被重置」。

这解释了为什么「大文件上传被网关拒绝后，浏览器报 `ERR_CONNECTION_RESET` 而不是显示那个 413」——响应本身是对的，坏在 body 没吞完、连接被关。

还有一条相关但独立的限额：`maxSavePostSize` 默认 **4 KB**，只服务于 FORM 认证——未认证的 POST 会被缓存下来，登录成功后重放；超过 4 KB 就不缓存，登录后只能回到 GET 目标页。它的存在说明「登录后原请求丢了」不一定是 session 问题。

## Response path

前面从 `### NioEndpoint` 到 `### Pipeline` 讲的都是请求方向。响应方向是另一条链，而且它有两次攒批：应用侧的 8KB 缓冲，和协议层把「头」压成一个 buffer 再一次性写出。

<div style="text-align: center;">

![响应方向的两次攒批与 sendfile 旁路](./img/connector-response-path.svg)

</div>

<p style="text-align: center;">图 8. 响应方向的两次攒批与 sendfile 旁路：左边是普通写经过的缓冲与过滤链，右边是 sendfile 把搬字节的活从 worker 转给 Poller。</p>

### From write() to the socket

一次 `response.getWriter().write("...")` 到字节落进内核，中间是四层：

| 层 | 类 | 干什么 |
| :-- | :-- | :-- |
| 字符 → 字节 | `catalina.connector.OutputBuffer`（`C2BConverter`） | 按响应的字符编码转码；滚不下的部分溢出到字节缓冲 |
| 字节缓冲 | `catalina.connector.OutputBuffer`（`ByteBuffer`） | 默认 `DEFAULT_BUFFER_SIZE = 8 * 1024`，攒够了才往下走 |
| 协议输出 | `Http11OutputBuffer` | 首次真正写字节时触发提交，状态行与响应头拼进固定大小的 `headerBuffer` |
| 输出过滤链 | `VOID` / `CHUNKED` / `GZIP` / `IDENTITY` | 套在 socket 上，分别负责丢弃、切块、压缩、直通 |

提交是懒的，卡在第一次真正写字节的地方：

```java
public int doWrite(ByteBuffer chunk) throws IOException {

    if (!response.isCommitted()) {
        // Send the connector a request for commit. The connector should
        // then validate the headers, send them (using sendHeaders) and
        // set the filters accordingly.
        response.action(ActionCode.COMMIT, null);
    }

    if (lastActiveFilter == -1) {
        return outputStreamOutputBuffer.doWrite(chunk);
    } else {
        return activeFilters[lastActiveFilter].doWrite(chunk);
    }
}
```

四个容易踩的点：

- **`setBufferSize` 只能调大**。`if (size > bb.capacity())` 才重新分配，写一个更小的值静默无效——想「减小缓冲、更早发出去」只能靠 flush，调小不管用；
- **过滤链后进先出**。`prepareResponse()` 先按定界方式挂 `IDENTITY` 或 `CHUNKED`，有压缩再挂 `GZIP`，于是 GZIP 在外、CHUNKED 在内：先压缩、再切块；
- **状态行不带 reason phrase**。`sendStatus()` 只写 `HTTP/1.1 200 ` 就换行，注释的理由是 reason phrase 可选且「just wastes bytes」——抓包里看到状态行空格后直接 CRLF 是正常的；
- **响应头写不下抛 `HeadersTooLargeException`**。`checkLengthBeforeWrite()` 在容量检查里额外留 4 字节给 CRLF 与冒号；这个异常是 `IllegalStateException` 的子类，被 `Http11Processor` 接住：响应未提交就 `response.reset()` + 500 + `Connection: close`，已提交就直接断连。

响应头的上限**默认**跟着请求头走（`maxHttpResponseHeaderSize = -1` 时回落到 `maxHttpHeaderSize`，默认 8KB），但它是可以单独覆盖的属性——`getMaxHttpResponseHeaderSize()` 才决定了 `Http11OutputBuffer` 那个 `headerBuffer` 的大小。所以「只想放大响应头、不动请求头」是能做到的，把两者当同一个开关是常见的记错。

### Who decides Content-Length

定界方式由 `Http11Processor.prepareResponse()` 一次性决定，四种结局：

| 情形 | 结果 |
| :-- | :-- |
| 应用 `setContentLength(n)` | `Content-Length: n` + `IDENTITY` |
| 应用设了 trailer 字段 | 强制 `Transfer-Encoding: chunked`，即使已有 CL |
| 没设 CL，body 装得进 8KB | `close()` 时自动补 CL，**不做 chunked** |
| 没设 CL，且超过 8KB | HTTP/1.1 且无 `Connection: close` → chunked；否则 `IDENTITY` 且 `keepAlive = false` |

第三条最反直觉：短响应默认是 CL 定界的，因为总长度在 `close()` 时才被算出来：

```java
// Content length can be calculated if:
// - the response has not been committed
// AND
// - the content length has not been explicitly set
// AND
// - some content has been written OR this is NOT a HEAD request
if (!coyoteResponse.isCommitted() && coyoteResponse.getContentLengthLong() == -1 &&
        (bb.remaining() > 0 || !Method.HEAD.equals(coyoteResponse.getRequest().getMethod()))) {
    coyoteResponse.setContentLength(bb.remaining());
}
```

所以「Tomcat 会给小响应自动算 CL」不是优化技巧，是缓冲区的副作用：只要应用不在写之前 flush，一遍写完的短响应天然带 CL。反过来，**一次显式 `flush()` 就把这个机会用掉了**——提交之后补不了 CL，只能 chunked 或断连。

`prepareResponse()` 开头还有三条早退分支，都在定界判断之前：

- `statusCode < 200 || 204 || 205 || 304` → 挂 `VOID_FILTER`，`entityBody = false`；205 还要显式 `setContentLength(0)`（RFC 7231 要求「明确告知没有内容」）；
- `HEAD` → 同样挂 `VOID_FILTER`，但**故意不发 `Transfer-Encoding: chunked`**，避免与等价 GET 的响应头对不上；
- `http09` → 只挂 `IDENTITY`，连状态行和响应头都不写。

`VOID_FILTER` 的语义是「逻辑照走，字节一个不放行」——`HEAD`、304、sendfile 三处复用的都是它。

### Sendfile: the only bypass

静态大文件走完全不同的路：**应用一个字节都不写**，只留三个 request attribute 给协议层。

`DefaultServlet.checkSendfile()` 的条件必须同时成立：

```java
if (sendfileSize > 0 && length > sendfileSize &&
        (Boolean.TRUE.equals(request.getAttribute(Globals.SENDFILE_SUPPORTED_ATTR))) &&
        (request.getClass().getName().equals("org.apache.catalina.connector.RequestFacade")) &&
        (response.getClass().getName().equals("org.apache.catalina.connector.ResponseFacade")) &&
        resource.isFile() && ((canonicalPath = resource.getCanonicalPath()) != null)) {
    request.setAttribute(Globals.SENDFILE_FILENAME_ATTR, canonicalPath);
```

- `sendfileSize` 是 `DefaultServlet` 的 init-param，**默认 48KB，且单位是 KB**（`Integer.parseInt(...) * 1024`），配 `sendfileSize=1024` 表示 1MB；
- `SENDFILE_SUPPORTED_ATTR` 不是常量，是 `Request` 的 special attribute，取值时现场问 `protocolHandler.isSendfileSupported()`，最终落到 `endpoint.getUseSendfile()`；
- 两个 facade 判断要求请求/响应**没被包装过**——只要链路上有 `HttpServletRequestWrapper`，类名就不是 `RequestFacade`，sendfile 静默失效、退回普通写。这是「静态文件为什么没走 sendfile」最常见的原因。

协议侧接手后，worker 就不再管这条连接了：

1. `prepareSendfile()` 读到文件名就挂 `VOID_FILTER` 把 body 通道关掉，并 `socketWrapper.createSendfileData(fileName, pos, end - pos)`；
2. `processSendfile()` 把数据交给 `socketWrapper.processSendfile()`，返回 `PENDING` 时 `service()` 最终返回 `SocketState.SENDFILE`，`while` 循环也因为 `sendfileState != DONE` 而不再处理后续 pipeline 请求；
3. 真正搬字节的是 Poller：`NioEndpoint` 的 `processSendfile()` 里 `sd.fchannel.transferTo(sd.pos, sd.length, wc)` 循环推进 `pos` 与 `length`，搬完按 `keepAliveState` 决定 `OPEN`（继续 keep-alive）、`PIPELINED`（后面还排着请求）、`NONE`（关连接）——这个状态在 Processor 里用 `available(false) == 0` 判出来。

两个坑：

- **TLS 下不是零拷贝**。`WritableByteChannel wc = ((sc instanceof SecureNioChannel) ? sc : sc.getIOChannel())`，加密连接走 `SecureNioChannel`，`transferTo` 进的是 SSL 引擎，仍要一次加密拷贝，只省掉用户态缓冲；
- **AJP 关掉了 sendfile**。`AbstractAjpProtocol` 构造时直接 `getEndpoint().setUseSendfile(false)`，因为 AJP 的 body 是分包发的，没有 sendfile 这种原语。

## Compression

Tomcat 的响应压缩不是 filter，而是 `Http11Processor` 在提交响应时做的一次判定，真正的压缩器是 `GzipOutputFilter`。

开关只有一个 `compression` 属性，但它有四种取值，语义差别很大：

```java
// java/org/apache/coyote/CompressionConfig.java
public void setCompression(String compression) {
    switch (compression) {
        case "on" -> this.compressionLevel = 1;
        case "force" -> this.compressionLevel = 2;
        case "off" -> this.compressionLevel = 0;
        default -> {
            try {
                setCompressionMinSize(Integer.parseInt(compression));
                this.compressionLevel = 1;
            } catch (Exception e) {
                this.compressionLevel = 0;
            }
        }
    }
}
```

- `off`：关闭（默认）；
- `on`：按规则压；
- `force`：跳过长度、MIME、浏览器能力检查，只保留「响应还没有 `Content-Encoding`」这一条；
- 数字：等价于「`on` + 把 `compressionMinSize` 设成这个值」，写错成别的字符串会**静默变成 `off`**。

`on` 之下的判定链固定，顺序不能换：

<div style="text-align: center;">

![响应压缩的判定链](./img/compression-chain.svg)

</div>

<p style="text-align: center;">图 9. 压缩只在 prepareResponse 时问一次：先看是否已经有 Content-Encoding，再看长度与 MIME，最后才看 TE / ETag / Accept-Encoding；任何一步不过就原样发。</p>

几个默认值先记住：`compressionMinSize` 是 **2048** 字节，`compressibleMimeType` 默认覆盖 `text/html`、`text/xml`、`text/plain`、`text/css`、`text/javascript`、`application/javascript`、`application/json`、`application/xml`，`noCompressionUserAgents` 默认空（不排除任何 UA）。

MIME 判断是**前缀匹配**（`startsWithStringArray`），所以列表里写 `text/html` 能匹配 `text/html;charset=UTF-8`，写 `text/` 能匹配所有文本类型；也意味着写成 `text/html,` 之外的任何多余字符都会让这一项失效。

判定过程中的五个「不压」理由，每一条都对应一类现场问题：

| 条件 | 源码判断 | 现场症状 |
| :-- | :-- | :-- |
| 已经有 `Content-Encoding` | 解析后若含 `gzip`/`br` 等直接放弃 | 前面挂了 filter 先压过，再压会双重压缩 |
| `Content-Length` 小于 `compressionMinSize` | `contentLength != -1 && contentLength < minSize` | 小响应不压，正常 |
| MIME 不在列表 | 前缀匹配失败 | 自定义 MIME（`application/problem+json`）默认不压 |
| 响应带**强** ETag | `eTag != null && !eTag.startsWith("W/")` | 压缩会改字节，强校验必然失配，所以宁可不压 |
| `Accept-Encoding` 不含 gzip | 逐项解析后没找到 | 老旧客户端或中间层剥掉了头 |

`TE: gzip` 是另一条路：请求头里带 `TE: gzip` 时走 `Transfer-Encoding`，并且**跳过强 ETag 检查**（因为是逐跳压缩）。

真正压缩时做三件事：装 `GzipOutputFilter`、把 `Content-Encoding` 设成 `gzip`、给响应加 `Vary: accept-encoding`。源码里有一段注释解释为什么用 `Content-Encoding` 而不是最初设想的 `Transfer-Encoding`——端到端压缩更可靠、更高效。压缩后长度不可知，所以响应退回 chunked（HTTP/1.1）或靠关连接定界（HTTP/1.0）。

**最值得记住的一条**：`useCompression()` 只在 `entityBody && sendfileData == null` 时被调用。

```java
// java/org/apache/coyote/http11/Http11Processor.java
boolean useCompression = false;
if (entityBody && sendfileData == null) {
    useCompression = protocol.useCompression(request, response);
}
```

而 `DefaultServlet` 在文件大于 `sendfileSize`（默认 **48 KB**）时优先走 sendfile（`checkSendfile()`）。两者相遇的结果是：**大于 48 KB 的静态文件走 sendfile，压缩配置对它完全不生效；小于 48 KB 的走普通写出，才有机会被压**。这就是「`compression="on"` 开了但大 JS/CSS 依然没压」的根因。要压大文件，要么把 `sendfileSize` 调成 0（放弃零拷贝），要么把压缩前置到 nginx。


## AJP

AJP 是另一条接入路径：把 HTTP 的文本解析交给前置的 httpd / IIS，Tomcat 只收二进制定长包。三层抽象在这里几乎不用改——换的只是 `ProtocolHandler` 与 `Processor`，Endpoint、Poller、Adapter、Pipeline 全部复用。

它在 11 上有四个与 HTTP connector 不同的默认：只绑 loopback、`secretRequired=true`（不配 secret 直接起不来）、构造时 `setUseSendfile(false)`、`connectionTimeout=-1` 且 `keepAliveTimeout` 继承它（空闲连接不过期）；并且**不支持协议升级**——`getUpgradeProtocol()` 恒为 `null`、`addUpgradeProtocol()` 只打一条 warning，所以 WebSocket 与 h2c 只能走 HTTP connector。

包格式、拉取式请求体、`END_RESPONSE` 的 reuse 字节、认证归属怎么在 httpd 与 Tomcat 之间切，都在分册里：[AJP](/docs/CS/Framework/Tomcat/AJP.md)。

## Native layer

**这一节是勘误：11 不需要任何 native 库也能跑，但旧资料里成段讲的 APR 必须知道它去哪了。**

APR 曾经是「堆外内存 + C 程序库 + sendfile 少一次拷贝」的那条路线。**APR native connector 在 Tomcat 11 已被整体移除**，`Http11AprProtocol`、`AprEndpoint` 在 coyote 源码里都查不到，`sendfile` 的 APR 实现也随之消失。

现在的 native 能力只剩两处：

- `catalina/core/AprLifecycleListener` 仍然存在，但作用变了——不再切换 connector 后端，只用于 FIPS 模式与 OpenSSL 相关配置。
- TLS 侧多了一条 **OpenSSL provider** 路线（`util/net/openssl/`），通过 connector 的 `sslImplementationName` 选择，与默认 JSSE 实现并列。能力差异（ALPN、FIPS、TLS 1.3、OCSP、会话缓存）见 [TLS](/docs/CS/Framework/Tomcat/TLS.md)。

`sendfile` 现在走 JDK 的 `FileChannel.transferTo`，实现细节与两个坑在 [Sendfile: the only bypass](#sendfile-the-only-bypass)；HTTP/2 下 `useSendfile` 还需要异步 IO 才生效，见 [HTTP2](/docs/CS/Framework/Tomcat/HTTP2.md)。

## Why this shape

把从 socket 到 servlet 的整条路放在一起，三层抽象的分工就清楚了：**Endpoint 管连接与字节，Processor 管协议与状态，Adapter 管容器语义**。

- **为什么 Endpoint 与 Processor 要分开？** 因为 I/O 模型（NIO / NIO2）与协议（HTTP/1.1 / AJP / HTTP/2 升级）是两个正交的维度。分开之后，换 I/O 模型只换 Endpoint 实现（`Http11NioProtocol` 构造时传不同的 endpoint），换协议只换 Processor——两者可以自由组合，而不是 `I/O × 协议` 的笛卡尔积个类。Poller 只认 `SocketEvent` 和 `SocketState`，完全不懂 HTTP；`Http11Processor` 只认 `SocketWrapper` 的读写接口，完全不懂 selector。
- **为什么 Poller 不直接干活的活要分三种路径？** `processKey` 里 `readOperation` / `readBlocking` / `processSocket` 三层优先级，对应三种「这个 socket 现在怎么处置」：异步读就绪就 Poller 自己执行回调、工作线程正阻塞等资源就只 `notify`、普通情况才丢进线程池。把轻量操作留在 Poller 线程、把重操作交给 worker，是事件循环的经典取舍。
- **为什么 `SocketState` 是 Endpoint 与 Processor 之间唯一的协议？** 它是一个枚举，让 endpoint 无需理解 HTTP 语义就能决定「关闭 / 继续 / 交给升级处理器 / 还有 sendfile」。`UPGRADING` 这个值尤其关键——WebSocket 和 HTTP/2 正是靠它把连接从 HTTP 处理器上摘下来，交给 `UpgradeProcessor`，而 endpoint 一行都不用改。
- **为什么响应的字节搬运能绕开 worker？** 因为搬文件不需要容器语义，只需要「socket 可写了就再说一声」。`SocketState.SENDFILE` 让 worker 把连接连同 `SendfileData` 一起交给 Poller，Poller 在 `OP_WRITE` 触发时继续 `transferTo`——这条路径上没有任何一层需要知道「这是哪个 servlet 返回的文件」。同一个机制也解释了为什么 `useAsyncIO=false` 时 HTTP/2 必须用另一种 Handler：它需要一条常驻线程去跑帧循环，而 sendfile 恰好是「不需要线程」的那一侧。
- **为什么 Adapter 用 note 而不是包装或继承？** `org.apache.coyote.Request` 与 `org.apache.catalina.connector.Request` 是两个对象，靠 `getNote(ADAPTER_NOTES)` 互相引用。这样协议层完全不需要 import Catalina 的类——AJP、HTTP/2、升级处理器才能共用同一套容器代码。这是「依赖方向」的刻意设计，不是权宜之计。
- **为什么 FilterChain 是数组下标推进而不是装饰器嵌套？** filter 调 `chain.doFilter()` 就是递归进入下一格，返回后自然回溯，finally 顺序天然是后进先出。配合 `filterChain.release()` 在 finally 里归还、以及 keep-alive 下一条请求重置复用，把「每请求建链」的开销压到最低——这是 SecurityManager 移除后复用变得无条件的原因。

## Common Pitfalls

- **`maxSwallowSize` 默认 2MB**：服务端提前拒绝请求（如上传超限）后要「吞掉」剩余请求体才能复用连接，超限就断开——客户端表现为写到一半连接被 RST
- **`connectionTimeout` 一个属性管两件事**：TLS 握手与 keep-alive 空闲；`keepAliveTimeout` 不配时继承它，想区分开必须显式写
- **`maxHttpHeaderSize` 是「请求行 + 全部头」的总量上限（默认 8KB），不是单行上限**：Cookie 膨胀或几个超长 `Authorization` 一起就会撞线，判定是 `position() > headerBufferSize`，撞线抛 `IllegalArgumentException` 后被兜成 400 并干净关闭连接
- **`maxParameterCount` 超限是抛异常，不是静默丢参**：11 的默认值是 **1000**（网文里的 10000 是更早的默认值），超了 `Parameters.addParameter` 抛 `InvalidParameterException`（`IllegalStateException` 子类），业务侧会看到 500。`maxPostSize` 超限同样抛异常，不是「参数为空」
- **路径里的 `%2F` 默认直接 400**：`encodedSolidusHandling` 默认 `REJECT`，`%5C` 则默认 `DECODE`。想允许编码斜杠得显式改，光看 `normalize()` 找不到这个行为
- **`/app` 跳 `/app/` 是 302，地址由 connector 的 `proxyName`/`proxyPort` 拼**：反代后配错这两个属性，重定向会把内网地址暴露给客户端
- **响应头超限不是 400 而是 500 + 断连**：上限默认继承 `maxHttpHeaderSize`（8KB），但有自己的属性 `maxHttpResponseHeaderSize`（默认 -1 表示跟随）；超了抛 `HeadersTooLargeException`，未提交时被改写成 500 并加 `Connection: close`，已提交就直接断连，客户端拿到半个响应
- **对 8KB 以内的响应喊 `flush()` 会失去自动 CL**：`close()` 才补 `Content-Length`，提前 flush 就只能退化成 chunked；`setBufferSize` 调小同样无效，它只在变大时重新分配
- **sendfile 遇到 Wrapper 就静默失效**：`checkSendfile()` 要求 `request`/`response` 的类名正好是 `RequestFacade`/`ResponseFacade`，任何 `HttpServletRequestWrapper` 都会让它退回普通写；`sendfileSize` 默认 48KB 且单位是 KB
- **两个 `processorCache` 不是一回事**：`<Connector processorCache>`（默认 200）管协议 Processor 池，`socket.processorCache`（默认 0）管 `SocketProcessor` 对象池；调整前者才影响 `RequestProcessor` 的 MBean 数量
- **`<UpgradeProtocol>` 只能写在 server.xml**：`addUpgradeProtocol()` 只往 list 里塞对象，真正建名字索引发生在 `init()` 的 `configureUpgradeProtocol()`，运行期加进去不会生效
- **`pause()` 不关端口**：它只置 `paused` 标志并停掉 accept 循环，端口仍在 listen（新连接堆 backlog），已建连接上的新请求回 503；要「关监听 + 排空」得走停机流程
- **压缩和大文件天生互斥**：`useCompression()` 只在 `sendfileData == null` 时被问，而默认 48KB 以上的静态文件优先走 sendfile——`compression="on"` 对它们完全不生效
- **`compression` 写错字符串等于关掉**：只认 `on` / `force` / `off` 和纯数字，其余值静默落成 `off`，日志里不会有一句警告
- **multipart 不是「有 Content-Type 就解析」**：wrapper 上没有 `MultipartConfigElement`、且 `allowCasualMultipartParsing` 保持默认 false 时，`getParts()` 抛 `IllegalStateException`，`getParameter()` 拿到的是空列表


## Links

- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)
- [Container](/docs/CS/Framework/Tomcat/Container.md)
- [Valve](/docs/CS/Framework/Tomcat/Valve.md)
- [threads](/docs/CS/Framework/Tomcat/threads.md)
- [memory](/docs/CS/Framework/Tomcat/memory.md)
- [Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md)

## References

1. [Tomcat 11.0 HTTP Connector Configuration](https://tomcat.apache.org/tomcat-11.0-doc/config/http.html)
2. [Tomcat 11.0 API: NioEndpoint](https://tomcat.apache.org/tomcat-11.0-doc/api/org/apache/tomcat/util/net/NioEndpoint.html)
3. [Tomcat 中的 NIO 源码分析](https://www.javadoop.com/post/tomcat-nio)
