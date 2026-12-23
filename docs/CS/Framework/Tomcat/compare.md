## Introduction

Java 三大 Web 容器 Tomcat、Jetty、Undertow 的对比资料，绝大多数停在两个问题上：「谁快」和「谁省内存」。这两个问题都没有稳定答案：它们既依赖版本与负载形态，也容易被同一代 benchmark 的配置带偏。更有信息量的做法，是拆开它们在架构上的四种固定选择——这些选择能从发布元数据和源码里读出确定答案。

1. **Servlet 层在架构里的位置**：Servlet 是内核的一部分，还是叠在 HTTP 核心上的可选模块。这决定你能否把它当纯 HTTP 库用，也决定 Jakarta EE 代次升级时你要动多少东西。
2. **请求在哪条线程上跑，谁拥有切换时机**：接连接、IO 就绪、业务处理分别落在哪类线程；阻塞代码的后果由谁承担。
3. **版本线与规范代次怎么切**：升级是换整组大版本、换模块坐标，还是两条独立发布线分别升级。
4. **扩展、部署与运维接口**：处理链怎么插、配置写在哪、怎么停机和观测。

> [!NOTE]
> 真正的第一性问题不是「谁的性能数字高」，而是：**你的应用里阻塞调用有多普遍**。全是 JDBC、远程 RPC、文件 IO，就先比较谁把阻塞成本压得更低；真能做到端到端非阻塞，才轮到比较单位连接的内存与事件调度开销。

> 本页版本基准在 2026-12-23 从 Maven Central metadata 与主构件字节码实测，源码片段取自同版本 sources jar。各子树专题页的基线标注可能早于本页，读具体机制时以各自页首为准；横向结论只对下列版本负责。

## Version baseline

先把版本说清楚。三家当前基线、并行维护线与模块发布节奏并不一样，只看「最新版本号」会直接踩坑。

| 维度 | Tomcat | Jetty | Undertow |
| :-- | :-- | :-- | :-- |
| 本页基线 | **11.0.30** | **12.1.16** | core **2.4.4.Final** / servlet **2.3.27.Final** |
| 其它维护版本线 | 10.1.63、9.0.125 | 12.0.42（维护）、11.0.26、10.0.26 | core 2.3.27、2.2.41 等；**不存在 3.x** |
| 模块发布节奏 | 整组模块同版本 | 核心与 ee10 / ee11 模块同版本 | core 与 servlet、websockets-jsr 分开发版 |
| 字节码基线 | Java 17（class major 61） | Java 17（class major 61） | core Java 17（61）；servlet **Java 11（55）** |
| Servlet 代次 | Servlet 6.1 | ee10 = Servlet 6.0；ee11 = Servlet 6.1 | Servlet 6.0 |
| 规范切换方式 | 主版本线：10.1 对应 EE 10，11 对应 EE 11 | 同一核心版本并行 ee10 / ee11 模块 | Servlet 支持随 `undertow-servlet` 单独发布 |
| 依赖坐标注意点 | `tomcat-embed-*` 与服务器同版本 | 12 线使用 `ee10` / `ee11` 模块坐标与 `jetty-http2-server` | `undertow-servlet` 从未发布 2.4.x，不要把 core 版本号套到 servlet |

<div style="text-align: center;">

![三家版本基线与升级动作](./img/compare-version-lines.svg)

</div>

<p style="text-align: center;">图 1. 三家版本基线：三条发布轨道并列，框内写主版本、字节码与 Servlet 代次；底部三句话是升级动作。</p>

这张表里最容易被忽略的是「发布节奏」这一行。**Tomcat 的版本号是整组模块的共同版本**，升级 11.0.30 就是整组 `tomcat-embed-*` 一起换；**Jetty 12 的核心版本号与 eeNN 层版本号一致**，但同一个核心上并行提供两套 EE 代次；**Undertow 则把 core 与 servlet 拆成两条节奏**，`undertow-core` 已到 2.4.4.Final，而 `undertow-servlet` 与 `undertow-websockets-jsr` 仍在 2.3.27.Final，并且 servlet 模块仍以 Java 11 字节码发布。

依赖坐标里还有两类硬坑：

- **Jetty 12 的旧坐标会静默掉回 11**：`org.eclipse.jetty:jetty-servlet` 与 `org.eclipse.jetty.http2:http2-server` 的最新版本停在 11.0.26；12 线应使用 `org.eclipse.jetty.ee10:jetty-ee10-servlet`、`org.eclipse.jetty.ee11:jetty-ee11-servlet` 以及 `org.eclipse.jetty.http2:jetty-http2-server`。ee10 / ee11、HTTP/2、apache-jsp 在 12.1.16 都是同一版本。
- **Undertow 的 core 与 servlet 版本号脱节是常态**：core 2.4.4.Final 搭配 servlet 2.3.27.Final 是正常组合，但 core 升级可能引入 servlet 模块还没用上的 API；升级前要把它当成两个依赖来验证，而不是一个 BOM 版本号包打天下。

## Architecture and dependency direction

三家都在解决同一个基础问题：用少量线程接大量连接，把 HTTP 字节变成请求对象，再交给一条可插拔的处理链。真正的分歧在依赖方向：**Servlet 层离 HTTP 核心有多远，由编译期还是运行期决定它能不能被拿掉**。

<div style="text-align: center;">

![Servlet 层离核心有多远](./img/compare-architecture-sketch.svg)

</div>

<p style="text-align: center;">图 2. Servlet 层离核心有多远：每列从下往上读，虚线是隔离边界；Tomcat 的 Servlet 与容器同层，Jetty 靠模块与 JPMS 隔离，Undertow 靠运行期部署器叠加上去。</p>

| 维度 | Tomcat 11 | Jetty 12 | Undertow 2.4 |
| :-- | :-- | :-- | :-- |
| 核心是否认识 Servlet | 是，Catalina 直接实现 | 否，核心模块在编译期不依赖 Servlet | 否，`io.undertow` 核心包没有 Servlet 类型 |
| Servlet 的形态 | 与容器同时进内核 | `ee10` / `ee11` 可选模块 | `undertow-servlet` 部署器 |
| 挂载点 | `CoyoteAdapter` 把 Coyote 请求/响应适配成 Servlet 请求 | `ServletContextHandler` 覆写核心 `ContextHandler` 的请求包装 | `ServletInitialHandler implements HttpHandler`，部署器最终返回一个根 handler |
| 不用 Servlet 时 | 仍带整个 Catalina | 只用 `jetty-server` 等核心模块 | 只用 `undertow-core` |
| 换来的好处 | 一个包什么都有，部署与 JSP 路径最短 | 同一核心服务两套 EE 代次，核心可做纯 HTTP 服务器 | HTTP 库与 Servlet 容器可拆开，嵌入成本低 |
| 付出的代价 | 规范升级要整组重编 | 必须选对 eeNN 模块与坐标 | 两条发布线，规范代次跟进更慢 |

Jetty 12 的隔离不是靠目录约定，而是 JPMS 模块声明里的硬约束。`jetty-server` 的 `module-info.java` 只声明了 HTTP、日志与可选的 JMX 依赖：

```java
module org.eclipse.jetty.server
{
    requires transitive org.eclipse.jetty.http;
    requires transitive org.slf4j;

    // Only required if using JMX.
    requires static org.eclipse.jetty.jmx;

    // ...
}
```

没有 `requires jakarta.servlet`，意味着在 `jetty-server` 里写一行 Servlet 类型就会编译失败。于是核心可以完全不装 Servlet，Servlet 支持通过 `ee10` 或 `ee11` 的 `ServletContextHandler` 挂到同一棵 Handler 树上。这种「同一个核心版本、两套 EE 代次并行」的形态，是另外两家没有的。

Undertow 的隔离更朴素：核心只提供 `HttpServerExchange` 与 `HttpHandler`，Servlet 支持是一个返回根 `HttpHandler` 的部署器 `DeploymentManager`。所以同一个进程可以只用 `Undertow.builder()` 跑裸 HTTP handler，也可以再叠上 `ServletContainer` 与 `DeploymentInfo`；代价是 Servlet 与 core 分属两条发布线，核心升级不会自动把 servlet 侧也带上去。

Tomcat 的紧耦合也不是设计懒惰。它的硬约束是「在同一个 JVM 里托管多个可以独立部署、热替换的应用」，于是才有 `Server → Service → Engine → Host → Context → Wrapper` 的容器树、每层一条 `Pipeline`、每个 webapp 一个类加载器。代价是 Servlet 规范代次直接绑在主版本上：10.1 是 EE 10，11 是 EE 11，升级意味着整组替换而不是换个可选模块。具体容器层次与装配方式见 [Tomcat Container](/docs/CS/Framework/Tomcat/Container.md)，Jetty 的 EE 挂载细节见 [Jetty EeLayer](/docs/CS/Framework/Jetty/EeLayer.md)，Undertow 的部署器见 [Undertow Servlet](/docs/CS/Framework/Undertow/Servlet.md)。

## Protocol and specification coverage

架构位置决定能力边界。三家都能跑 Servlet、WebSocket 与 HTTP/2，但协议的实现形态、规范代次，以及 JSP、AJP、HTTP/3 这类外围能力差别很大。

| 能力 | Tomcat 11.0.30 | Jetty 12.1.16 | Undertow core 2.4.4 / servlet 2.3.27 |
| :-- | :-- | :-- | :-- |
| Servlet | 6.1 | ee10 = 6.0；ee11 = 6.1 | 6.0 |
| JSP | 内置 Jasper（Jakarta Pages 4.0） | ee10 / ee11 的 `apache-jsp` 模块 | 无内置；独立 `jastow` 仍停在 1.0.0.Beta27 |
| WebSocket | 内建 `tomcat-websocket` | 核心 WebSocket + ee10 / ee11 适配模块 | core WebSocket + `undertow-websockets-jsr` 2.3.27 |
| HTTP/2 | 挂在 Connector 上的 `UpgradeProtocol`，支持 h2 ALPN 与 h2c Upgrade | 同一 Connector 上的 `ConnectionFactory`，支持 h2 ALPN 与 h2c | core 内置 HTTP/2，支持 ALPN 与 h2c，没有独立 artifact |
| HTTP/3 | 无内置模块，生产上靠前置代理终止 QUIC | 官方 `jetty-http3-server` 12.1.16 | 无内置模块，靠前置代理 |
| AJP | `AjpNioProtocol` / `AjpNio2Protocol` | 12 线无 AJP；`jetty-ajp` 最后停在 8.2 | core 有完整 AJP 协议栈 |
| TLS | JSSE 或 OpenSSL provider | JSSE；HTTP/3 走 QUIC 模块 | JSSE 或 WildFly OpenSSL（`UndertowXnioSsl`） |
| 会话与集群 | Session Manager + `catalina-ha` 集群内建 | `jetty-session` + 可插拔存储/集群模块 | servlet 层 SessionManager；集群通常交给 WildFly 或外部组件 |

**HTTP/2 是三家里最能看出架构差异的一项**。Tomcat 的 HTTP/2 不是第二个 connector，也不是独立 `ProtocolHandler`，而是挂在 HTTP/1.1 `ProtocolHandler` 下的协议插件 `Http2Protocol implements UpgradeProtocol`：TLS 握手后按 ALPN 选中 h2，或者明文连接上先收一个带 `Upgrade: h2c` 的 HTTP/1.1 请求再切协议。代价是 HTTP/2 处理器里要有一套自己的请求适配层，好处是用户仍然只配一个 Connector。细节见 [Tomcat HTTP/2](/docs/CS/Framework/Tomcat/HTTP2.md)。

Jetty 12 的 HTTP/2 更像「同一个 Connector 多一个 `ConnectionFactory`、每个请求多一个 `HttpStream` 实现」：连接工厂决定协议，`HttpStream` 把帧事件映射回 `HttpChannel`，复用同一套 `Request` / `Response` / `Callback` 契约，所以适配层比 Tomcat 薄得多。细节见 [Jetty Http2](/docs/CS/Framework/Jetty/Http2.md)。

Undertow 把 HTTP/2 放进 core 的协议处理链里，没有独立的 `Http2` 监听器类型：HTTPS 上通过 ALPN 协商，HTTP 上通过 h2c 升级或 prior-knowledge 进入，`Http2ServerConnection` 与 HTTP/1 的连接是并列的协议实现。细节与 AJP、限额一起见 [Undertow HttpProtocol](/docs/CS/Framework/Undertow/HttpProtocol.md)。

其余能力按同样思路读：

- **JSP**：Tomcat 把 Jasper 作为运行期编译器内建在发行版里，JSP 路径最短；Jetty 把 JSP 支持做成 ee10 / ee11 的 `apache-jsp` 模块；Undertow 没有内建 JSP，只有长期停在 Beta 的 `jastow`。JSP 重的遗留应用首先会在 Tomcat 与「能接受额外模块」的 Jetty 之间选。
- **WebSocket**：三家都已经把它实现为 HTTP 升级之后的协议切换，Tomcat 的 `HttpUpgradeHandler`、Jetty 的 `WebSocketUpgradeHandler` 与 Undertow 的 `WebSocketProtocolHandshakeHandler` 只是挂载位置不同，见 [Tomcat WebSocket](/docs/CS/Framework/Tomcat/WebSocket.md)。
- **AJP**：Tomcat 与 Undertow 仍保留 AJP 协议栈，适合前置 Apache httpd 且要复用 `mod_jk` / `mod_rewrite` / `mod_security` 的既有链路；Jetty 已经不再提供 AJP，nginx 本身也不支持 AJP，所以新系统不应把 AJP 当作选型理由。Tomcat 侧细节见 [Tomcat AJP](/docs/CS/Framework/Tomcat/AJP.md)。
- **HTTP/3**：只有 Jetty 12.1 提供了同版本的 `jetty-http3-server` 模块；Tomcat 与 Undertow 目前都需要在前面放代理或网关来终止 QUIC。

## Request lifecycle and thread ownership

把一次请求拆成四段：接连接、IO 就绪与解析、调用业务处理链、回写与释放。三家的线程数量与池子名字不同，但真正拉开差距的是：**谁来决定「这段业务代码在哪条线程上跑」**。这一个决定，直接决定阻塞调用会卡住谁。

<div style="text-align: center;">

![请求在哪条线程上跑](./img/compare-thread-switch-sketch.svg)

</div>

<p style="text-align: center;">图 3. 请求在哪条线程上跑：三条横向泳道分别对应三家的一次请求路径，粗框是决定线程切换的位置。</p>

### Accept and IO threads

| 阶段 | Tomcat 11.0.30 | Jetty 12.1.16 | Undertow 2.4.4 |
| :-- | :-- | :-- | :-- |
| 接连接 | Acceptor 线程 + `LimitLatch`（`maxConnections` 默认 8192） | acceptor **默认 1 个**，且是提交给 Executor 的任务 | XNIO 独立 Accept 线程 |
| IO 事件 | `NioEndpoint` 的 Poller 线程；就绪后把 `SocketProcessor` 交给 Executor | `ManagedSelector`，数量由 `max(1, min(cpus / 2, threads / 16))` 推导 | XNIO IO 线程数 `max(cpus, 2)` |
| 工作线程池 | `ThreadPoolExecutor`；`maxThreads` 默认 200、`acceptCount` 默认 100，队列由 `TaskQueue` 控制 | `QueuedThreadPool` 默认 200；各 Connector 通过 `ThreadPoolBudget` 向它租线程 | worker 线程数 `ioThreads * 8`，由 XNIO 的 `EnhancedQueueExecutor` 承载 |
| 业务由谁调度 | Poller 提交到 Executor；异步走 `AsyncContext` 或非阻塞 `ReadListener` | 事件方法返回 `Runnable`，由调用方与 `AdaptiveExecutionStrategy` 决定就地执行还是提交 | handler 只置 `FLAG_DISPATCHED`，栈返回时由 `Connectors.executeRootHandler` 统一提交 |
| 阻塞代码的后果 | 占住一个 worker，池满后排队 | 占住 QTP 线程；策略负责把生产任务交回 selector，避免把事件循环长期占死 | 裸 core 会占住 IO 线程；Servlet 层默认 dispatch 到 worker |
| 虚拟线程 | 有：`useVirtualThreads`（默认 false）→ `VirtualThreadExecutor` | 有：`VirtualThreadPool` + `VirtualThreads.Configurable` | **无**：core 2.4.4 中没有虚拟线程集成 |

三条容易被旧资料带偏的结论：

1. **Jetty 的 acceptor 不再按 CPU 推导**：12 里默认恒为 1 个，CPU 数量只用来在 acceptor 配置过大时打 WARN。真正按 CPU 与线程池大小推导的是 selector 数量，公式是 `max(1, min(cpus / 2, threads / 16))`。
2. **Undertow 的 `max(cpus, 2)` 说的是 IO 线程，不是 accept 线程**：accept 由 XNIO 的独立线程负责；IO 线程跑连接读写与根 handler 链；worker 是 IO 线程数的 8 倍。
3. **Tomcat 的线程数没到 `maxThreads` 却在排队是正常现象**：`TaskQueue.offer` 会先尝试扩线程，只有线程数到顶或已有空闲线程时才真正入队。下面这段就是它的判断顺序。

```java
// org/apache/tomcat/util/threads/TaskQueue.java
@Override
public boolean offer(Runnable o) {
    // we can't do any checks
    if (parent == null) {
        return super.offer(o);
    }
    // we are maxed out on threads, simply queue the object
    if (parent.getPoolSizeNoLock() == parent.getMaximumPoolSize()) {
        return super.offer(o);
    }
    // we have idle threads, just add it to the queue
    if (parent.getSubmittedCount() <= parent.getPoolSizeNoLock()) {
        return super.offer(o);
    }
    // if we have less threads than maximum force creation of a new thread
    if (parent.getPoolSizeNoLock() < parent.getMaximumPoolSize()) {
        return false;
    }
    // if we reached here, we need to add it to the queue
    return super.offer(o);
}
```

`offer` 返回 `false` 会促使 `ThreadPoolExecutor` 继续创建线程。因此 Tomcat 的 `maxThreads` 是业务并发的主闸门；`acceptCount` 管监听 backlog，`maxConnections` 管连接数上限（默认 8192，旧的 10000 是已删除的 APR connector 留下的数字）。线程模型与调参细节见 [Tomcat threads](/docs/CS/Framework/Tomcat/threads.md)，连接器侧见 [Tomcat Connector](/docs/CS/Framework/Tomcat/Connector.md)。

### Where the switch happens

**Tomcat：处理器状态机负责协议推进，业务默认留在 worker 线程。** Poller 检测到就绪后把 `SocketProcessor` 提交给 Executor，`Http11Processor` 在 worker 上解析并调用 `CoyoteAdapter`，再进入容器 Pipeline。Servlet 应用里的阻塞调用会一直占住这个 worker，直到请求返回；要提前让出线程，只能显式使用 Servlet 异步（`AsyncContext`）或非阻塞读写（`ReadListener` / `WriteListener`）。虚拟线程打开后，`VirtualThreadExecutor` 仍然挂在同一个 endpoint 上，只是把 worker 从平台线程换成虚拟线程，默认 `useVirtualThreads=false`。

**Jetty：事件方法返回一个 `Runnable`，把「在哪儿跑」交给调用方。** 这是三家最独特的写法。`HttpParser` 的 `headerComplete()` 返回 `Runnable`，`HttpConnection.onFillable()` 在当前线程执行它，然后用 `_handling` 的 CAS 判断请求是否仍在处理中：

```java
// org/eclipse/jetty/server/internal/HttpConnection.java
_handling.set(true);
Runnable onRequest = _onRequest;
_onRequest = null;
onRequest.run();

// If the CaS succeeds, then some thread is still handling the request.
// If the CaS fails, then stream is completed, we are no longer handling,
// so the caller can continue to fill and parse more connections.
if (_handling.compareAndSet(true, false)) {
    break;
}
```

CAS 成功说明还有别的线程持有处理权，当前线程 `break` 让出；CAS 失败说明请求已经处理完，当前线程可以继续读下一个请求或做下一轮 IO。`ManagedSelector` 里的 `AdaptiveExecutionStrategy`（旧名 `EatWhatYouKill`）再根据 `Handler.InvocationType` 决定是就地执行还是提交线程池：`Handler.Abstract` 默认是 `BLOCKING`，只有显式继承 `Handler.NonBlocking` 才声明为 `NON_BLOCKING`。所以 Jetty 的阻塞安全不是靠「默认不阻塞」，而是靠策略知道哪些 handler 允许占住事件线程。逐段拆解见 [Jetty RequestFlow](/docs/CS/Framework/Jetty/RequestFlow.md) 与 [Jetty Threading](/docs/CS/Framework/Jetty/Threading.md)。

**Undertow：把决策集中到 handler 栈返回的那一处。** `HttpServerExchange.dispatch(...)` 如果在处理调用中执行，只记录 `dispatchExecutor` 与 `dispatchTask`、置 `FLAG_DISPATCHED`，并不立刻换线程；真正提交推迟到 `Connectors.executeRootHandler` 在根 handler 返回之后统一完成：

```java
// io/undertow/server/Connectors.java
handler.handleRequest(exchange);
exchange.setInCall(false);
boolean resumed = exchange.isResumed();
if (exchange.isDispatched()) {
    final Runnable dispatchTask = exchange.getDispatchTask();
    Executor executor = exchange.getDispatchExecutor();
    exchange.setDispatchExecutor(null);
    exchange.unDispatch();
    if (dispatchTask != null) {
        executor = executor == null ? exchange.getConnection().getWorker() : executor;
        try {
            executor.execute(dispatchTask);
        } catch (RejectedExecutionException e) {
            UndertowLogger.REQUEST_LOGGER.debug("Failed to dispatch to worker", e);
            exchange.setStatusCode(StatusCodes.SERVICE_UNAVAILABLE);
            exchange.endExchange();
        }
    }
}
```

这段的威力在于：如果 handler 链在同一线程上能同步跑完，就根本不切线程；一旦某个 handler 调了 `dispatch`，栈返回时会统一提交到指定 Executor（没有指定就落到 worker）。代价是调用 `dispatch` 之后必须立刻返回，不能再继续写响应，否则会与 worker 上的任务并发写同一份响应。

Servlet 层正好利用了这个语义。`ServletInitialHandler.handleRequest` 里：

```java
// io/undertow/servlet/handlers/ServletInitialHandler.java
if (exchange.isInIoThread() || executor != null) {
    // either the exchange has not been dispatched yet, or we need to use a special executor
    exchange.dispatch(executor, dispatchHandler);
} else {
    dispatchRequest(exchange, servletRequestContext, info.getServletChain(), DispatcherType.REQUEST);
}
```

裸用 Undertow core 时，根 handler 默认在 IO 线程上执行；部署了 Servlet 之后，第一次进入时 `exchange.isInIoThread()` 为真，于是默认 `dispatch` 到 worker，再在 worker 上执行 Servlet 链。这就是「Undertow 的 Servlet 请求默认不在 IO 线程」的源码依据，也是它作为 WildFly 内层能承接阻塞式应用的原因。细节见 [Undertow Exchange](/docs/CS/Framework/Undertow/Exchange.md) 与 [Undertow XNIO](/docs/CS/Framework/Undertow/XNIO.md)。

### Blocking, virtual threads, and backpressure

三家的「非阻塞」不是同一个东西：

- **Tomcat** 的默认路径是线程池模型：阻塞调用占 worker，靠 `maxThreads` 与队列吸收并发；要显式让出线程，用 Servlet 异步或非阻塞 IO。虚拟线程是一个全局开关，适合阻塞 JDBC / RPC 很多、并发很高的场景，但它不能消除连接数上限、数据库连接池上限或 `synchronized` 造成的 pinning。
- **Jetty** 的默认 handler 是 `BLOCKING`，`InvocationType` 让调度策略把「允许阻塞」与「必须在 selector 线程快速返回」区分开；需要端到端非阻塞时，用 `Content.Source` 的 `read` / `demand` 与 `Content.Sink` 表达背压，而不是自己起线程池。虚拟线程通过 `VirtualThreadPool` 接入，类名与 Tomcat 的 `VirtualThreadExecutor` 不同，配置入口也不同。
- **Undertow** 的核心承诺是「handler 在 IO 线程上跑，除非你或 Servlet 部署器显式 `dispatch`」。所以裸 core 应用必须短小、非阻塞，或者自己 dispatch；Servlet 应用 default dispatch 到 worker，开箱就能承接阻塞代码，但 worker 数量是 `ioThreads * 8`，没有虚拟线程逃生口，阻塞并发高时要么把 worker 配足，要么把阻塞调用改造成非阻塞。

背压的表达方式也随架构不同：Tomcat 在 Servlet 层用 `ReadListener` / `WriteListener`，Jetty 用 `Content.Source` / `Content.Sink` 的 pull 语义，Undertow 用 conduit 链与 exchange 的读写状态位。它们都在解决同一件事：**消费者没准备好时不要继续读、缓冲区满时不要继续写**；只是接口放在哪一层不同。

## Extension and configuration model

| 维度 | Tomcat 11 | Jetty 12 | Undertow 2.4 |
| :-- | :-- | :-- | :-- |
| 扩展单位 | `Valve`，挂在四层容器的 `Pipeline` 上 | `Handler`，整棵树由 `Server` 向下组合 | `HttpHandler`，单方法接口 + `HandlerWrapper` |
| 顺序控制 | `StandardPipeline.addValve` 只能追加到 basic valve 之前，没有任意位置前插 API | `Handler.Sequence` / `Singleton` / `Wrapper`；`insertHandler` 可插到指定位置 | 自己用 `HandlerWrapper.wrap` 组链，没有注册表 |
| 声明式配置 | `server.xml` + Digester，`web.xml` 补充应用配置 | `XmlConfiguration`（DTD 仍停在 `configure_10_0`）+ 发行版 `jetty-start` 的 module / ini | 程序化 Builder + Predicate DSL |
| 生命周期 | `LifecycleBase` 状态机 + MBean | `ContainerLifeCycle` + managed / unmanaged / AUTO 三种 bean 归属 | `Undertow.start()` / `stop()`，没有统一容器树 |
| 调度类型声明 | 无显式声明，阻塞由线程池与异步 API 承担 | `Handler.InvocationType` 把「是否允许阻塞」编码成类型 | 无显式声明，位置决定线程 |
| 可观测扩展 | `AccessLogValve` 家族、`HealthCheckValve`、JMX | `StatisticsHandler`、`ConnectionStatistics`、`CustomRequestLog`、JMX | `ConnectorStatistics` / metrics（默认关闭） |

**Tomcat 的 Valve 不做 URL 映射。** 请求进 Engine 之前，`CoyoteAdapter` 已经让 `Mapper` 一次算完 Host、Context、Wrapper 与 Servlet 映射；四层 `Pipeline` 上的 Valve 只做容器级横切逻辑——访问日志、认证、限流、错误页。这个边界很重要：想按路径做路由或改写，应该找 Mapper / RewriteValve，而不是往容器 Valve 里塞 URL 规则。Valve 的挂载顺序与限制见 [Tomcat Valve](/docs/CS/Framework/Tomcat/Valve.md)。

**Jetty 的整台服务器就是一棵 Handler 树。** `Server extends Handler.Wrapper`，`ServletContextHandler` 内部固定串 session → security → servlet 三段，但用户插入顺序需要小心：`setHandler` 会覆盖链头并触发重链，正确做法是 `insertHandler` 或 `setSessionHandler` / `setSecurityHandler`。同时 Jetty 12 把「这个 handler 是否允许阻塞」编码为 `InvocationType`，让调度策略能在不改业务代码的前提下选择线程，这是三家里唯一把调度契约类型化的实现。细节见 [Jetty EeLayer](/docs/CS/Framework/Jetty/EeLayer.md)。

**Undertow 把扩展压成一个单方法接口。** `HttpHandler { void handleRequest(HttpServerExchange exchange) throws Exception; }` 没有基类、没有 `NextHandler`，链的推进靠每个 handler 自持下一个 handler 引用；`HandlerWrapper.wrap` 负责把链变形，`DeploymentManager` 则把整棵 Servlet 树包装成一个根 `HttpHandler`。它还有三家里独一份的 Predicate DSL：把「条件 + 动作」写成字符串在运行时解析，灵活但脱离类型检查。细节见 [Undertow HandlerChain](/docs/CS/Framework/Undertow/HandlerChain.md)。

## Deployment, operations, and edge behavior

| 维度 | Tomcat 11 | Jetty 12 | Undertow 2.4 |
| :-- | :-- | :-- | :-- |
| 运行形态 | 独立服务器发行版 + 嵌入式 `Tomcat` 类 | `jetty-home` / `start.jar` 独立发行版 + 嵌入式 `Server` | 嵌入式库为主，也是 WildFly 内部 HTTP 监听器 |
| 部署单位 | war / 展开目录，Host → Context 树 | `WebAppContext` / `ServletContextHandler` | `ServletContainer` + `DeploymentInfo` |
| 配置入口 | `server.xml` + 应用 `web.xml`；改 `server.xml` 要重启 | 发行版用 `start.d/*.ini` 模块选择；嵌入式直接写 Java | 程序化 `Undertow.builder()`；没有外置 `server.xml` |
| 优雅停机 | `StandardService.gracefulStopAwaitMillis` 默认 0，停机默认不等在途请求 | `Server.setStopTimeout` + `GracefulHandler` | `GracefulShutdownHandler` |
| 静态文件 | `DefaultServlet` 的 `sendfileSize` 默认 48 KB；请求/响应被包装过会退化成普通 copy | DefaultServlet / ResourceHandler，连接器侧支持 sendfile | ResourceHandler；文件传输依赖底层 conduit 的零拷贝能力 |
| 会话与集群 | `StandardManager` / `PersistentManager` + `catalina-ha` / tribes 内建复制 | `jetty-session` + 可插拔存储/集群模块 | servlet 层 SessionManager；集群一般交给 WildFly 或外部存储 |
| 访问日志与指标 | `AccessLogValve`、JMX MBean | `CustomRequestLog`、`StatisticsHandler`、JMX | `ConnectorStatistics`、可选 metrics，通常默认关闭 |
| 配置热更新 | 改 `server.xml` 需重启；应用级可 `Context.reload()` | 发行版模块在启动期固定；嵌入式中重建 Server | 进程内重建 Undertow / Deployment，无统一热部署容器 |

这张表里最值得展开的是「运行形态」与「停机」两行：

- **Tomcat 是一个完整服务器**。`Server` 持有多个 `Service`，`Service` 把一个 `Engine` 和一组 `Connector` 绑在一起，所以同一个容器树可以同时对外提供 HTTP 与 HTTPS；`Host` 下面挂多个 `Context`，每个 Context 有独立类加载器与 Session Manager。它适合「一个包跑起来」的部署方式，也正因如此，`server.xml` 的改动通常要配合重启。应用部署与类加载器层次见 [Tomcat Deployment](/docs/CS/Framework/Tomcat/Deployment.md) 与 [Tomcat Start](/docs/CS/Framework/Tomcat/Start.md)。
- **Jetty 的 `start.d` 不属于库模块**。`Module` / `.ini` / `--add-modules` 这些机制属于发行版启动器 `jetty-start` 与 `jetty-home`；嵌入式用户拿到的只有 `Server`、`Connector`、`Handler` 与线程池。因此「Jetty 怎么配模块」和「嵌入式 Jetty 怎么配」是两个问题，不要拿发行版文档里的目录结构去推断库 API。
- **Undertow 的部署是程序化的**。`Undertow.builder()` 配监听器与根 handler，需要 Servlet 时再创建 `ServletContainer`、填 `DeploymentInfo`，最终得到一个可挂到任意位置的根 handler。Spring Boot 4 一侧需要先核对内嵌容器支持矩阵：按本库 [Spring WebFlux](/docs/CS/Framework/Spring/webflux.md) 的口径，Undertow 已不在受支持列表中；这不代表 Undertow 不能跑 Servlet，而是它不再作为 Boot 的内嵌选项被验证。
- **优雅停机默认都不“自动排空”**：Tomcat 的 `gracefulStopAwaitMillis` 默认是 0，停机时不等在途请求；Jetty 需要显式设置 `Server` 的 stop timeout 或挂 `GracefulHandler`；Undertow 提供 `GracefulShutdownHandler` 但要自己包在根 handler 外面。生产里如果依赖滚动发布排空，必须在这三家都显式配置并验证。

## Tomcat and nginx

三家的对比是「同类替换」，生产里更常见的是两层叠着用：nginx 在前面接连接、发静态文件、做 TLS 与限流，Tomcat 在后面跑 Servlet。两层职责有重叠，重叠处正是配置最容易写歪的地方。

| 职责 | nginx | Tomcat 11 |
| :-- | :-- | :-- |
| 连接模型 | master + N 个 worker，事件循环里一个线程管上千连接 | Acceptor + Poller + worker 池（`maxThreads` 默认 200）+ `LimitLatch`（默认 8192） |
| 一次阻塞调用的代价 | 卡住该 worker 的整个事件循环 | 只卡住一个 worker 线程，池满才排队 |
| 静态文件 | `sendfile on` 零拷贝，不经过应用代码 | `DefaultServlet` 的 `sendfileSize` 默认 48 KB；被 filter 包装过会退化成 `copy()` |
| 动态内容 | 只能反代：`proxy_pass` / `fastcgi_pass` | 自己执行 Servlet，对外用 HTTP 或 AJP |
| 会话粘滞 | `upstream` 的 `ip_hash` 或按 cookie 哈希 | `jvmRoute` 后缀 + `JvmRouteBinderValve`，或集群复制 |
| 限流 | `limit_req`（速率）/ `limit_conn`（并发） | `SemaphoreValve`、`maxConnections`、`maxThreads` |
| 请求体上限 | `client_max_body_size`，默认 1 MB，超了直接 413 | `maxPostSize`、`maxSwallowSize`（默认 2 MB，超了断连接） |
| 缓冲 | `proxy_buffering on` 先收后发 | 没有等价物，写慢就是慢在 worker 线程上 |
| 访问日志 | `log_format` + `access_log` | `AccessLogValve`，沿用 `mod_log_config` 风格语法 |
| 配置重载 | `nginx -s reload`，老 worker 排空后退出 | 应用级 `Context.reload()`；`server.xml` 改动要重启；优雅停机默认不等待 |

五条叠放判断：

1. **静态文件优先留在 nginx**。Tomcat 的 sendfile 路径要求请求与响应都没有被包装过，任何鉴权 Filter 或包装 Filter 都会让它静默退化（见 [Tomcat DefaultServlet](/docs/CS/Framework/Tomcat/Servlet.md?id=sendfile-and-large-files)）；nginx 的 sendfile 没有这个约束，还能省掉一次用户态拷贝与应用堆分配。
2. **`proxy_pass` 之后要配 `RemoteIpValve`**，并且排在 `AccessLogValve` 之前，否则访问日志里记录的全是代理 IP；机制见 [Tomcat Valve](/docs/CS/Framework/Tomcat/Valve.md)。
3. **超时要三层对齐**。nginx 的 `proxy_read_timeout` 默认 60 秒，如果应用里有更慢的同步接口，nginx 会先断开，Tomcat 侧表现为 `ClientAbortException` 刷日志（见 [Tomcat ErrorPage](/docs/CS/Framework/Tomcat/ErrorPage.md)）。要么把 nginx 侧放大，要么把慢接口改成异步。
4. **keep-alive 要两边一起配**。nginx 到 upstream 默认不复用连接；开启 upstream keepalive 后，Tomcat 侧的 `connectionTimeout` 与 `maxKeepAliveRequests`（默认 100）就成为实际复用上限。注意 Tomcat HTTP 协议实现里的 `connectionTimeout` 默认是 60 秒，而 `server.xml` 模板通常写成 20 秒——看配置时以实际生效值为准，不要只记模板数字。
5. **访问日志只在一侧记全量**。两边都记会得到两份时间口径不同的日志：nginx 的 `$request_time` 包含 Tomcat 处理时间，Tomcat 的 `%D` 只包含容器内耗时；排查时用 `$upstream_response_time` 对齐 `%D`，差值就是网络与排队。

两棵子树各自的入口见 [nginx](/docs/CS/CN/nginx/nginx.md) 与 [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)。

## Selection tendencies

<div style="text-align: center;">

![选型先问四个问题](./img/compare-selection-sketch.svg)

</div>

<p style="text-align: center;">图 4. 选型先问四个问题：左侧是约束，右侧是倾向；四个问题不是互斥选项，按顺序问完后再看底部两个前提。</p>

| 场景 | 倾向 | 依据 |
| :-- | :-- | :-- |
| 传统 Servlet / JSP 单体、要「一个包跑起来」 | Tomcat | 规范完整度最高，JSP、Cluster、Realm 全内置 |
| Spring Boot 当前代次 | Tomcat 默认，Jetty 可选 | Boot 4 按本库 Spring 笔记口径已不再支持 Undertow |
| 阻塞式业务 + JDK 21+ + 高并发 | Tomcat 或 Jetty | 两家都有官方虚拟线程开关；Undertow 没有 |
| 需要同一进程并存两种 Jakarta EE 代次，或要 HTTP/3 | Jetty | ee10 / ee11 模块并行；12.1 有 `jetty-http3-server` |
| 只要一个嵌入式 HTTP 库、自己写 handler | Undertow | 核心没有 Servlet 概念，`Undertow.builder()` 即可用 |
| WildFly / 受管 Java EE 应用服务器内部 | Undertow | 它的实际部署形态是 WildFly 的 HTTP 监听器 |
| 端到端真非阻塞（流式、背压、大量下游） | Jetty 或 Undertow | `Content.Source` 的 read/demand 与 exchange conduit 更贴近该模型 |
| 既有 Apache httpd + AJP 链路要保留 | Tomcat 或 Undertow | 两家都保留 AJP；Jetty 12 已无 AJP |

再补一条经验判断：**如果团队没有精力维护一套自定义 handler / 异步模型，Tomcat 的「默认线程池 + Servlet 全家桶」通常是最省心的基线；如果团队明确知道自己在做什么阻塞边界，Jetty 的 Handler 树与 Undertow 的 exchange 抽象能换来更可控的调度与更少的固定开销。** 这三家的性能差异远小于「阻塞调用是否落在 IO 线程上」带来的差异。

## Common Pitfalls

这些是「凭旧印象写必错」的具体位置，均已在对应版本的源码上复核：

- **版本与坐标**
  - Jetty 12：`org.eclipse.jetty:jetty-servlet` 与 `org.eclipse.jetty.http2:http2-server` 停在 11.0.26；12 线用 `ee10` / `ee11` 模块和 `jetty-http2-server`。
  - Undertow：`undertow-servlet` 与 `undertow-websockets-jsr` 停在 2.3.27.Final，`undertow-core` 已到 2.4.4.Final；不存在 3.x，servlet 模块也没有 2.4.x。
  - Tomcat：`tomcat-embed-core` 等模块与服务器版本同号，不要混用 10.1 / 11.0 的 API；Tomcat 11 的 HTTP/2 server push 已移除。
- **Tomcat 旧 API**
  - APR connector 与 `AbstractJsseEndpoint` 已从 Tomcat 11 移除；`maxConnections` 默认是 8192，不是旧 APR 时代的 10000。
  - `prestartminSpareThreads` 属性已删除，预启动改为构造期行为；SecurityManager 分支整体不存在。
  - 虚拟线程配置是 `useVirtualThreads`，不是旧文章里常见的 `protocolHandlerVirtualThreadExecutorDefault`。
  - 完整迁移表见 [Tomcat Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md)。
- **Jetty 12 旧 API**
  - `EatWhatYouKill` 已改名 `AdaptiveExecutionStrategy`；`ParseResult` / `ParseState` 删除，改为 `HttpParser.State` 与 `parseNext(ByteBuffer)`。
  - `HandlerContainer` 退化成空标记接口；`selectKeepAlive` 不存在；`WebSocketServerFactory` / `WebSocketServer` 已换成 `Handshaker` + `WebSocketUpgradeHandler` + `ServerWebSocketContainer`。
  - `Server` 上不再有请求统计字段，统计搬到 `StatisticsHandler` 与 `ConnectionStatistics`。
- **Undertow 旧 API**
  - `NextHandler`、`exchange.complete()`、`CompleteState` 三个名字都不存在；`protocols/http/HttpRequestParser` 已被手写 `RequestParser` 取代。
  - `DeploymentManager.create()` 不再是正确入口；`DeploymentInfo.setStatisticsEnabled` 不存在，只剩 `setMetricsCollector`。
  - `org.xnio.Options.MAX_PARAMETERS` 在 XNIO 3.8 已无；ALPN 只剩 JDK 与 OpenSSL 两个提供方。

## Links

- [Tomcat TLS](/docs/CS/Framework/Tomcat/TLS.md)
- [Tomcat Session](/docs/CS/Framework/Tomcat/Session.md)
- [Tomcat Cluster](/docs/CS/Framework/Tomcat/Cluster.md)
- [Jetty Connector](/docs/CS/Framework/Jetty/Connector.md)
- [Jetty Security](/docs/CS/Framework/Jetty/Security.md)
- [Jetty Limiting](/docs/CS/Framework/Jetty/Limiting.md)

## References

- [Apache Tomcat 11 Documentation](https://tomcat.apache.org/tomcat-11.0-doc/)
- [Apache Tomcat: Which Version](https://tomcat.apache.org/whichversion.html)
- [Eclipse Jetty Documentation](https://jetty.org/docs/)
- [Undertow Official Site](https://undertow.io/)
- [Jakarta Servlet Specification](https://jakarta.ee/specifications/servlet/)
- [Maven Central: org.apache.tomcat.embed:tomcat-embed-core](https://central.sonatype.com/artifact/org.apache.tomcat.embed/tomcat-embed-core)
- [Maven Central: org.eclipse.jetty:jetty-server](https://central.sonatype.com/artifact/org.eclipse.jetty/jetty-server)
- [Maven Central: io.undertow:undertow-core](https://central.sonatype.com/artifact/io.undertow/undertow-core)
- [Maven Central: io.undertow:undertow-servlet](https://central.sonatype.com/artifact/io.undertow/undertow-servlet)