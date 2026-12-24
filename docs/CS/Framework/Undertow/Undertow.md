## Introduction

Undertow 是 JBoss / Red Hat 出的非阻塞 Web 服务器。它在 Java Web 容器里的位置很特殊：**Tomcat 和 Jetty 是「先有 Servlet 容器，再往外长出 HTTP 服务器」，Undertow 是「先有一个通用的 exchange-over-conduit 服务器，再把 Servlet 支持作为一个部署器叠上去」**。这个次序差异解释了它后面大部分设计取舍：核心没有 Servlet 类型，handler 只有一个方法签名，请求上下文是一个 final 对象，Servlet 层可以整块替换。

| 设计 | 带来的直接后果 |
| :-- | :-- |
| 网络层整体外包给 XNIO | Undertow core 不写 NIO：accept、selector、IO 线程与 worker 线程都由 XNIO 建，换成 `xnio-aio` 只需换 provider |
| 一条连接 = 一个 `HttpServerConnection`，只负责装配 conduit 链 | 协议语义落在 `Conduit` 包装层；keep-alive、pipelining、编码、超时、限流都是「链上多一个环」，不散落在 Endpoint / Processor 里 |
| 一次请求只有一个 `final HttpServerExchange` | request 与 response 是同一个对象的两个方向；生命周期状态压进一个 `volatile int` 位域，靠 CAS 推进 |
| `HttpHandler` 只有一个方法，没有链对象 | 链的推进靠每个 handler 自持 `next` 字段；链的变形靠 `HandlerWrapper.wrap()`，顺序在组装期确定、运行期只读 |
| `dispatch()` 是两段式提交 | 栈内调用只置 `FLAG_DISPATCHED`、存下任务；真正的线程切换推迟到 handler 栈返回时由 `Connectors.executeRootHandler` 统一裁决 |
| Servlet 是叠在 core 之上的部署器 | `undertow-servlet` 把应用编译成一棵 `HttpHandler` 树；`DeploymentManager.start()` 的返回值就是交给 `Undertow.builder()` 的根 handler |

读之前先校准几处直觉，每条在正文或专篇里都有出处：

- **裸用 core 时，handler 默认跑在 IO 线程上**，不是 worker 线程；worker 池只有显式 `dispatch()` 才会用到
- **套上 Servlet 层后，请求默认不在 IO 线程上跑**：`ServletInitialHandler` 只要发现当前还在 IO 线程就 `exchange.dispatch(executor, ...)`，这是与裸 core 最大的行为差别
- `ioThreads` 默认 `max(cpus, 2)`，`workerThreads` 默认 `ioThreads × 8`；改 `ioThreads` **不会联动**改 `workerThreads`
- 没有 `NextHandler`，也没有叫 `Handler` 的接口；`HandlerWrapper` 是函数式包装接口，不是 handler 基类
- HTTP 服务器端解析器是手写的 `RequestParser`，不是 `undertow-parser-generator` 生成的；`io.undertow.protocols.http.HttpRequestParser` 已不存在
- 超时住在 conduit 层与 `ParseTimeoutUpdater` 上，不在 handler 层；Undertow 没有 `ReadTimeoutHandler`
- 不存在 3.x 版本线；`undertow-core` 已走到 2.4.x，而 `undertow-servlet` 停在 2.3.x，两条线不同步
- 没有 `DeploymentManager.create()`；入口只有 `ServletContainer.addDeployment(info)` → `deploy()` → `start()`

## Version Baseline

版本事实以 Maven Central 的 metadata、POM 与实际 jar 字节码复核（2026-12-23）：

| 事实 | 结论 |
| :-- | :-- |
| `io.undertow:undertow-core` 最新 | **2.4.4.Final**（2026-10-03），字节码 Java 17（class major 61） |
| `undertow-servlet` / `undertow-websockets-jsr` 最新 | **2.3.27.Final**（2026-10-21）；两者**从未发布过 2.4.x**，servlet 字节码 Java 11（major 55），编译依赖 Jakarta Servlet API 6.0.0 |
| 2.3.x 维护线 | core / servlet / websockets-jsr 同为 **2.3.27.Final**，core 2.3.x 字节码 Java 11 |
| 是否存在 3.x 版本线 | **不存在**，`undertow-core` 的 maven-metadata 没有任何 3.x 条目 |
| 命名空间 | `jakarta.*`；旧的 `undertow-servlet-jakarta` 平行构件线停在 **2.2.20.Final** |
| 本子树源码引证基线 | core **2.4.4.Final** + servlet **2.3.27.Final**——各篇源码路径与结论已按这两份源码复核 |
| 网络层 | Undertow 的 parent POM 固定 **XNIO 3.8.16.Final**（`xnio-api` + `xnio-nio`）；XNIO 独立最新版本是 3.8.17.Final |
| worker 任务池 | core 2.4.4 的 parent POM 固定 **jboss-threads 3.9.2**；2.3.x 线固定 **3.7.0.Final** |

**模块版本脱节是常态而不是异常。** Maven Central 上 core 最新为 2.4.4.Final，而 servlet / websockets-jsr 最新仍是 2.3.27.Final；并且 `undertow-servlet` 2.3.27 的 POM 对齐的是 `undertow-core` 2.3.27.Final。2.3.26 到 2.3.27 的源码差异只有 `ServletInputStreamImpl`（读取竞态处理）与生成的 logger/messages，本页与 Servlet 子页的结构性结论不受影响。把 2.4.4 core 与 2.3.x servlet 混用属于跨线组合：某个新 API 可能只在较新的 core 里有，而 servlet 部署链看不到它。会话与安全接口在 core、实现两侧都有，跨模块找符号时要先确认读的是哪个 jar。凡是镜像里没有源码的模块（`undertow-karaf`、`jastow` / JSP、examples）本页不写实现细节；引用这些模块前需要另行核实。

## Quick Start

### Bare core

只把 Undertow 当一个嵌入式 HTTP 库用，最简单的形态是 `Undertow.builder()` 加一个 `HttpHandler`：

```java
Undertow server = Undertow.builder()
        .addHttpListener(8080, "0.0.0.0")
        .setIoThreads(4)
        .setWorkerThreads(32)
        .setHandler(exchange -> exchange.getResponseSender().send("hello"))
        .build();
server.start();
```

这里的 lambda 运行在 **IO 线程**上，只适合非阻塞、能快速返回的逻辑。如果 handler 里要跑 JDBC、远程 RPC 或文件 IO，要么显式调用 `exchange.dispatch(...)` 切到 worker，要么换成 `BlockingHandler` 一类的包装器；否则一条慢请求会把它所在 IO 线程上的其他连接一起冻住。`setIoThreads` 与 `setWorkerThreads` 是两个独立字段，按需同时设置，别只改前者。

### Servlet deployment

Servlet 模式要把「部署」和「启动」分成两步：`container.addDeployment(info)` 得到 `DeploymentManager`，`deploy()` 构建对象树与 handler 树，`start()` 触发 listener 与 init 并**返回根 `HttpHandler`**：

```java
DeploymentInfo info = Servlets.deployment()
        .setClassLoader(App.class.getClassLoader())
        .setContextPath("/")
        .setDeploymentName("root");
info.addServlet(Servlets.servlet("hello", HelloServlet.class).addMapping("/hello"));

ServletContainer container = Servlets.newContainer();
DeploymentManager manager = container.addDeployment(info);
manager.deploy();
HttpHandler root = manager.start();

Undertow server = Undertow.builder()
        .addHttpListener(8080, "0.0.0.0")
        .setHandler(root)
        .build();
server.start();
```

`start()` 返回 `null` 意味着部署失败，直接把它塞进 `Undertow.builder()` 会在启动时变成 NPE。Servlet 模式默认会把请求 dispatch 到 worker，因此 `ServletInitialHandler`、`ServletBlockingHttpExchange` 和三层 `HandlerWrapper` 的位置关系，比上面这段样板代码更值得先读一遍。

## Architecture

Undertow 的请求视角可以拆成五站：XNIO 提供网络运行时 → HTTP 协议层把字节解析成 exchange → Exchange 承载单次请求的状态与完成会合 → Handler 链负责路由与扩展 → Servlet 层是一个产出 `HttpHandler` 的部署器。

<div style="text-align: center;">

![一次请求的五层](./img/undertow-layers-sketch.svg)

</div>

<p style="text-align: center;">
图 1. 一次请求的五层：左列自上而下是请求穿越顺序，右列按高度标明这一站由哪个 jar 提供；最下面的回程卡说明默认不换线程。
</p>

### Modules

| 模块 / 依赖 | 负责什么 | 边界 |
| :-- | :-- | :-- |
| `xnio-api` / `xnio-nio` 3.8.16 | socket、selector、accept、IO 线程、worker 任务池、`Conduit` 基类 | `Undertow.start()` 调 `xnio.createWorker()` 与 `createStreamConnectionServer()`；Undertow 自己不写 NIO |
| `undertow-core` 2.4.4 | HTTP/1.1、HTTP/2、AJP、连接装配、`HttpServerExchange`、handler 链、路径匹配、Predicate、连接选项 | **零 Servlet 类型**；可单独当轻量 HTTP 库用 |
| `undertow-servlet` 2.3.27 | Servlet 规范部署器、mapping、filter、session、security、async | 对 core 的唯一依赖是 `HttpHandler`；出口是 `ServletInitialHandler` |
| `jboss-threads` 3.9.2（2.3.x 线 3.7.0.Final） | XNIO worker 的 `EnhancedQueueExecutor` 任务池 | Undertow 不直接 import 它；要换池只能换 `XnioWorker` |

### The five layers

1. **XNIO**：Undertow 的 `start()` 没有 `ServerSocketChannel` 或 `Selector`，只有 `xnio.createWorker()` 和 `worker.createStreamConnectionServer()`。Accept 线程、IO 线程、worker 任务池、可插拔 `Conduit` 链都在这一层，见 [XNIO](/docs/CS/Framework/Undertow/XNIO.md)。
2. **HTTP 协议层**：一条连接对应一个 `HttpServerConnection`，构造函数就是 conduit 装配脚本；读请求由 `HttpReadListener` 驱动，头部解析交给手写的 `RequestParser`，协议语义通过 `HttpResponseConduit` 等包装层实现，见 [HttpProtocol](/docs/CS/Framework/Undertow/HttpProtocol.md)。
3. **Exchange**：每个请求一个 `HttpServerExchange`，同时持请求与响应两个方向；`volatile int` 位域装响应码与生命周期标志，`AtomicIntegerFieldUpdater` 做 CAS；完成条件是请求与响应两个 TERMINATED 位都齐，最后置位的一方触发完成回调，见 [Exchange](/docs/CS/Framework/Undertow/Exchange.md)。
4. **Handler 链**：`HttpHandler` 只有一个 `handleRequest(HttpServerExchange)` 方法，没有基类也没有 `NextHandler`；`HandlerWrapper.wrap()` 是唯一的链变形原语，`PathHandler` / `PathTemplateHandler` / `RoutingHandler` 负责路径，`Predicate` 引擎负责条件，见 [HandlerChain](/docs/CS/Framework/Undertow/HandlerChain.md)。
5. **Servlet 层**：`undertow-servlet` 把 `Servlets` → `DeploymentInfo` → `ServletContainer` → `DeploymentManager` 这条部署链的产物收束成一个 `HttpHandler`；`ServletInitialHandler` 同时实现 `HttpHandler` 与 `ServletDispatcher`，是 core 与 Servlet 的接缝，见 [Servlet](/docs/CS/Framework/Undertow/Servlet.md)。

## Request Lifecycle

一次请求在 Undertow 里的主路径是：

`accept` → `HttpOpenListener` 回调 → `HttpServerConnection` 装配 conduit → `HttpReadListener` + `RequestParser` 解析 → 创建 `HttpServerExchange` → `Connectors.executeRootHandler` 调 handler 链 → 响应经 sink conduit 写回 → 请求与响应都 terminated 后完成交换。

几个关键节点：

- **accept 不属于 Undertow**：`xnio-nio` 建 `Accept` 线程和 IO 线程；同一条连接终生绑定一条 IO 线程，所以 conduit 链、buffer、连接状态无需加锁，代价是慢连接会独占那条 IO 线程的时间片。
- **默认不换线程**：`HttpReadListener` 解析完请求头后直接调用 `Connectors.executeRootHandler(...)`，后者在当前线程同步执行 `handler.handleRequest(exchange)`；handler 同步跑完时，回程 flush 响应的还是同一条 IO 线程。
- **完成是一次无锁会合**：`terminateRequest()` 与 `terminateResponse()` 都幂等，各自置位后检查对方；只有最后完成的一方看到两个位都齐，才触发 `ExchangeCompletionListener`，且**后注册的 listener 先执行**。
- **`endExchange()` 是 handler 主动收尾的唯一入口**：它会跑默认响应监听器、关闭阻塞交换、在请求体未读完时排空请求通道，再 flush 响应。排空可能把控制权交给 IO 线程，所以调用之后不能继续修改 exchange。

### Threading model

| 线程组 | 谁创建 | 数量 | 职责 |
| :-- | :-- | :-- | :-- |
| Accept | `NioXnioWorker` | 恒 1 条（`XNIO-1 Accept`） | 只对 server channel 做 `accept()`，把新连接交给某条 IO 线程 |
| IO | `NioXnioWorker` | `ioThreads`，Undertow 默认 `max(cpus, 2)` | 每线程一个 Selector；读写事件循环，**默认直接跑 handler 链** |
| Worker 任务池 | `XnioWorker` | `workerThreads`，Undertow 默认 `ioThreads × 8` | `exchange.dispatch()` 的续体、异步 Servlet 的阻塞点；底层是 `EnhancedQueueExecutor` |

Undertow 在 `Builder` 私有构造里写下笔死的倍率：`ioThreads = Math.max(Runtime.getRuntime().availableProcessors(), 2)`，`workerThreads = ioThreads * 8`。XNIO 只是把这两个数搬进池子，它本身没有「按 CPU 推线程数」的逻辑。Undertow 还把 `workerThreads` 同时填给 core 与 max，得到一个固定大小的 worker 池；XNIO 原生的 4 / 16 弹性语义在 Undertow 场景下不生效。**`workerThreads` 不是并发上限**：不打 `dispatch()` 的请求根本不占它，压测时把 `setWorkerThreads(500)` 当成「支持 500 并发」是错的。

### Two-phase dispatch

<div style="text-align: center;">

![一次请求的线程路线](./img/undertow-thread-route-sketch.svg)

</div>

<p style="text-align: center;">
图 2. 一次请求的线程路线：默认路径在 IO 线程直接跑 handler；dispatch 只在栈返回时由 executeRootHandler 统一提交，Servlet 层默认切到 worker。
</p>

`dispatch()` 的关键是**它不立即换线程**：

1. 当 `isInCall()` 为真（正在 handler 调用栈内），`dispatch(executor, runnable)` 只记录 `dispatchExecutor`、置 `FLAG_DISPATCHED`、保存 `dispatchTask`，当前代码继续往下跑；如果已经调用过 `resumeReads()` / `resumeWrites()` 又想 dispatch，直接抛 `resumedAndDispatched()`，因为「栈返回后要做的事」是互斥的。
2. 当栈返回时，`Connectors.executeRootHandler` 统一裁决：没有 dispatch 且没有 resume，就 `endExchange()`；有 dispatch，就先 `unDispatch()` 清标志，再把任务交给指定 executor 或默认 XNIO worker；`RejectedExecutionException` 不会挂掉连接，而是直接回 **503**；有 resume 就 `runResumeReadWrite()` 让异步读写续跑。
3. 如果调用 `dispatch()` 时已经**不在调用栈内**（例如异步回调里），没有可等待的栈，就会立刻提交任务。

由此带来几条硬约束：

- **在 IO 线程里不要阻塞**：JDBC、`Thread.sleep`、同步 HTTP 调用、慢客户端读都会占住 IO 线程；8 核机器只有 8 条 IO 线程，8 个慢请求就能让吞吐塌方。先判断 `exchange.isInIoThread()`，需要阻塞就 `dispatch` 到 worker。
- **dispatch 之后立即 return**：栈内 dispatch 只是「登记意图」，你手上这段代码还在 IO 线程继续跑；再改 header / 写 body 会与 worker 上重跑的处理交错，产生两份写入。
- **不要在 `endExchange()` 之后碰 exchange**：排空请求体可能已经换过线程，后续访问没有意义且会产生竞态。
- **`startBlocking()` 不是逃生口**：它只是把 exchange 的流适配成阻塞式 `InputStream` / `Writer`，仍然占住当前线程；必须先 dispatch 到 worker 再 `startBlocking()`。
- **Servlet 默认路线不同**：`ServletInitialHandler.handleRequest` 里先挂 `ServletRequestContext` attachment，再 `exchange.startBlocking(new ServletBlockingHttpExchange(exchange))`；只要当前仍在 IO 线程，或者该 chain 配了专属 `Executor`，就调用 `exchange.dispatch(executor, dispatchHandler)`，所以在 Servlet 层每个请求至少多一次线程切换。包在 `ServletInitialHandler` 外面的 initial wrapper 仍在 IO 线程上，只能做极短的非阻塞工作。

## Handler Chain and Routing

Undertow 的扩展模型很薄：一个 `HttpHandler` 接口、一个 `HttpServerExchange`、一个 `HandlerWrapper` 函数式包装接口，其余能力由组合与 Predicate 拼出来。完整机制与内置 handler 清单见 [HandlerChain](/docs/CS/Framework/Undertow/HandlerChain.md)。

```java
public interface HttpHandler {
    void handleRequest(HttpServerExchange exchange) throws Exception;
}
```

- **没有 `NextHandler`，也没有 handler 基类**：链的推进靠每个 handler 自己持有 `HttpHandler next` 字段并显式调用；`HandlerWrapper.wrap(HttpHandler)` 接收已有子链、返回包好的新链，是唯一的变形原语，运行期不能重排。
- **三套路径匹配各管一段**：`PathHandler` 共享一张表做精确匹配与前缀匹配，`/foo` 不会匹配 `/foobar`（段边界校验）；`PathTemplateHandler` 解析 `{var}` 模板；`RoutingHandler` 是 HTTP method + 模板组合，适合 REST；`NameVirtualHostHandler` 按 Host 头选子树根，不匹配路径。
- **exchange 上有三个路径坐标**：`requestPath` 保持原始请求路径不变，`resolvedPath` 是已被上游消费掉的前缀（可累加），`relativePath` 是仍交给下游继续匹配的部分。嵌套路由靠改写后两者工作，日志、鉴权、签名校验时要取对字段。
- **Predicate 是一等公民**：`Predicate` 把条件从 handler 里剥出来，可组合成布尔表达式；`PredicatesHandler` 用 `DONE` / `RESTART` / `CURRENT_POSITION` 三个 attachment 实现可重入两遍扫描，rewrite 改写路径后允许从开头重扫，重扫上限由系统属性 `io.undertow.max_restarts` 控制（默认 1000）。谓词不是纯函数：`regex`、`path-template` 会写 `PREDICATE_CONTEXT`，同一谓词求值两遍可能覆盖上下文。
- **DSL 不是硬编码**：`PredicatedHandlersParser` 是手写词法 + 递归下降，关键字与 handler 工厂通过 `ServiceLoader` 加载 `HandlerBuilder` / `PredicateBuilder`，新增一个 DSL 关键字只需要实现五件套并注册到 `META-INF/services`。

超时和防护不放在 handler 层：conduit 层负责连接级读写/空闲超时，`ParseTimeoutUpdater` 负责解析期超时，handler 层的 `RequestLimitingHandler`、`ResponseRateLimitingHandler` 只做并发与限速，两者互补。

## Servlet Layer

Servlet 支持不是内嵌在 core 里的容器，而是一个**部署器**：把应用编译成一棵普通 `HttpHandler` 树，再交给 core 的 NIO 服务去跑。完整对象模型、wrapper 顺序与坑见 [Servlet](/docs/CS/Framework/Undertow/Servlet.md)。

### Deployment model

四个对象撑起全部嵌入用法，关系是包含而非继承：

- `Servlets`：静态工厂，创建容器、部署描述与 servlet / filter 元数据
- `DeploymentInfo`：一个部署的全部声明，纯数据对象，本身不会启动任何东西
- `ServletContainer`：部署注册表，入口是 `addDeployment(DeploymentInfo)`
- `DeploymentManager`：单个部署的控制器，只有 `deploy()` 与 `start()`

**`deploy()` 决定「长什么样」，`start()` 决定「活没活」**：`deploy()` 克隆 `DeploymentInfo`、建 session manager、反射出 `ManagedServlet` / `ManagedFilter` / `ManagedListener`、编译 mapping 表并组装 handler 树；`start()` 才启动 session manager、按规范顺序跑 `ServletContextListener`、filter init 与 eager servlet init，最后把根 handler 作为返回值交出来。没有 `DeploymentManager.create()` 这个静态工厂，`getInitialHandler()` 之类的旧写法也不存在。

### Graft point and wrappers

`ServletInitialHandler implements HttpHandler, ServletDispatcher` 是 core 与 Servlet 的接缝：

- 它从 `exchange.getRelativePath()` 取路径匹配结果（已经吃掉 `contextPath` 之后的部分）；不要再在 Servlet 根 handler 外面套一层 `PathHandler`，否则前缀会被剥两次，表现为所有映射 404。
- 匹配结果、`ServletRequestContext`、`DispatcherType` 打包成对象挂在 exchange 的 attachment 上，链条上的 handler 保持无状态。
- 默认 `exchange.dispatch(executor, dispatchHandler)` 切到 worker；`startBlocking(new ServletBlockingHttpExchange(exchange))` 接管阻塞流语义。
- 三种 wrapper 列表位置不同：**initial wrappers** 包在 `ServletInitialHandler` 外面，仍跑在 IO 线程；**outer wrappers** 只覆盖 `DispatcherType.REQUEST`，forward / include 会绕过；**inner wrappers** 覆盖所有 dispatch。要在所有路径上插桩只能用 inner。
- filter 链在 `deploy()` 时按 `(pattern × DispatcherType)` 组合预先焊进 handler 树，运行期零匹配、链上无锁；代价是部署期对象更多，`ServletContext.addFilter` 之后已生成的 chain 不会自动重排。
- URL 匹配分两段：构建期把 exact、`/*` 前缀、`*.ext` 扩展名归成三张表，没人映射时自动补 `/*` → `DefaultServlet`；运行期按「exact → 最长前缀 → 扩展名 → 该前缀下的 default」查找。

### Session, security and async

- **Session 跨两模块**：接口 `SessionManager` 与默认 `InMemorySessionManager` 在 core；servlet 侧提供 `SessionManagerFactory`、`HttpSessionImpl` facade 与 `SessionPersistenceManager` SPI。`SessionPersistenceManager` 仅用于开发模式重启续命，生产环境外置会话应实现 core 的 `SessionManager`。
- **安全分两段**：core 提供 `AuthenticationMechanism` 家族与 `SingleSignOn`，servlet 侧把它们套成 Servlet 规范的 constraint、role、FORM 登录与 SSO 语义；认证与授权有意拆开，且安全只在 `DispatcherType.REQUEST` 上生效，forward / include 不重复鉴权。
- **Async 复用 dispatch**：`AsyncContext.dispatch(...)` 通过 `ServletDispatcher` 把请求重新投回 worker；`startAsync` 期间 exchange 不会被回收、也不会写响应。超时靠 core 的 `IoTimeout` 挂 `timeoutKey`，超时线程是 IO 线程，监听器里做重活要自己再切线程。
- **静态资源**：`DefaultServlet` 是 core `ResourceHandler` 的 servlet 化包装，range、目录列表、welcome file 语义以 core 为准；在 Servlet 层里它同样会被 dispatch 到 worker，要真正留在 IO 线程应该在 Servlet 层外面用 core 的 `ResourceHandler` 拼 handler。

## Tuning and Limits

### Three OptionMaps

`Undertow.Builder` 维护三份互相独立的 `OptionMap`，作用域不同，**塞错桶会静默无效**：

| map | 何时生效 | 常见键 | 消费者 |
| :-- | :-- | :-- | :-- |
| `workerOptions` | `xnio.createWorker()` | `Options.WORKER_*`、`CONNECTION_*_WATER`、`TCP_NODELAY`、`CORK` | `XnioWorker` / `NioXnioWorker` |
| `socketOptions` | `createStreamConnectionServer()` | `BACKLOG`、`REUSE_ADDRESSES`、`READ_TIMEOUT`、`WRITE_TIMEOUT` | server channel 与每条 accepted 连接 |
| `serverOptions` | 构造 open listener 时 | `UndertowOptions.NO_REQUEST_TIMEOUT`、`ENABLE_HTTP2`、`ENABLE_STATISTICS`、`MAX_HEADERS` | Undertow 自己的协议层 |

覆盖顺序是「硬编码默认 → 用户 `addAll` → listener 覆盖」，后者赢。`Options.READ_TIMEOUT` 要 `setSocketOption`，`UndertowOptions.NO_REQUEST_TIMEOUT` / `MAX_HEADERS` 要 `setServerOption`；把后者塞进 socketOptions 不会报错，只是没人读。共享外部 `XnioWorker`（`setWorker(worker)`）时，worker 的生命周期由调用方持有，`workerOptions` 里的 IO / task 线程数全部失效，`Undertow.stop()` 也不会关掉它。

### Defaults worth remembering

| 项 | 默认值 | 说明 |
| :-- | :-- | :-- |
| IO 线程 | `max(cpus, 2)` | Undertow 在 Builder 里计算，不是 XNIO 的默认 |
| worker 线程 | `ioThreads × 8` | `setIoThreads` 不联动；池满时 dispatch 直接回 503 |
| Accept 线程 | 1 | `XNIO-1 Accept`，独占一个 selector 只做 accept |
| `BACKLOG` | 1000 | socket 选项 |
| `NO_REQUEST_TIMEOUT` | Builder 默认 60 s | 裸 option 默认是 -1，但 Builder 会无条件写入 60 s |
| `REQUEST_PARSE_TIMEOUT` | 未启用（-1） | slowloris 防护需显式 `setServerOption` 开启 |
| 阻塞读超时兜底 | 600 s | `READ_TIMEOUT` 与 `IDLE_TIMEOUT` 取更小者，都没配才用 600 s |
| `MAX_HEADER_SIZE` | 1 MiB | 只限请求头字节累加，不限 body |
| `MAX_HEADERS` | 200 | 头部条数上限 |
| `MAX_PARAMETERS` | 1000 | query + path 参数总数 |
| `MAX_COOKIES` | 200 | cookie 条数上限 |
| `MAX_ENTITY_SIZE` | 2 MiB | 超限抛 `RequestTooBigException`；multipart 默认同为 2 MiB |
| `ENABLE_STATISTICS` | false | 连接级统计默认关闭；开启后才会挂字节统计 conduit |
| `ENABLE_HTTP2` | false | HTTPS 走 ALPN 协商；h2c 走 `Http2UpgradeHandler` |

### Timeout layers

超时面分三层，互不重叠，这是 Undertow 最容易配错的地方：

1. **conduit 级读写 / 空闲**：`IdleTimeoutConduit` 同时挂 source 与 sink；`ReadTimeoutStreamSourceConduit` 挂读侧，`WriteTimeoutStreamSinkConduit` 挂写侧；这些 conduit 在连接建立时挂一次。
2. **解析期超时**：`ParseTimeoutUpdater` 同时消费 `REQUEST_PARSE_TIMEOUT`（请求头迟迟收不全）与 `NO_REQUEST_TIMEOUT`（连接建立后没有任何请求），覆盖还没有 exchange、还没有 handler 可跑的窗口。
3. **阻塞读超时**：阻塞模式下 `UndertowInputStream` 取 `READ_TIMEOUT` 与 `IDLE_TIMEOUT` 的较小值，都没配就用 600 s 兜底。

**Undertow 没有 `ReadTimeoutHandler`**（那是 Netty 的类名）；唯一带 handler 名字的是 `BlockingReadTimeoutHandler`，语义只是「阻塞模式下限制读耗时」，不是通用 idle 检测。请求体大小也不归 `MAX_HEADER_SIZE` 管：`MAX_ENTITY_SIZE` 限制 body，超限在连接层抛 `RequestTooBigException` 并映射为 413。

### Tuning notes

- **别只盯线程数**：吞吐首先受 `ioThreads` 与每条 IO 线程上 handler 的平均耗时限制；大量阻塞 handler 都靠 dispatch 逃生时，worker 池会成新瓶颈，池满直接 503。
- **恢复 accept 背压**：Builder 把 `CONNECTION_HIGH_WATER` 与 `CONNECTION_LOW_WATER` 都写成 1000000，等价于关闭「连接过多时暂停 accept」；要恢复必须用 `setWorkerOption` 显式改两个水位。
- **buffer 大小随堆上限分档**：`maxMemory` 小于 64 MB 用 512 B、小于 128 MB 用 1K，否则用 16K 减协议头预留；这是 Builder 构造时按堆上限算的，不是运行时动态调整。
- **HTTPS 的 TLS 委派任务**：`setSslEngineDelegatedTaskExecutor(Executor)` 可以把 CPU 密集的 `SSLEngine` delegated task 移出 IO 线程，是 HTTPS 场景最直接的 IO 线程减负手段。
- **统计打开了吗**：`ENABLE_STATISTICS` 默认 false；没开时部分耗时与字节统计永远是 0，排查前先确认 option 与统计 handler 都已挂上。
- **HTTP/2 头大小仍走系统属性**：`io.undertow.http2-max-header-size` 需要 `-D` 在 JVM 启动参数里，容器内的 YAML 配置对它无效；`MAX_CONCURRENT_REQUESTS_PER_CONNECTION`、`HTTP2_HUFFMAN_CACHE_SIZE` 定义了但核心未消费，设了不生效。

## Common Pitfalls

1. **在 IO 线程里阻塞**：裸 core 的 handler 默认与 selector 共用线程；一次 JDBC、`Thread.sleep`、同步 HTTP 调用或慢客户端读取，会冻住该 IO 线程上的所有连接。先 `isInIoThread()` 再决定是否 `dispatch`；已经不在 IO 线程上时 dispatch 只是多一次排队。
2. **把 dispatch 当 submit 用**：栈内 `dispatch(r)` 之后当前代码仍在执行；约定是 **dispatch 后立即 return**，不要在同一个调用栈里继续写 exchange，也不要在 dispatch 后再 `resumeReads()` / `resumeWrites()`。
3. **在 `endExchange()` 之后继续改 exchange**：排空请求体可能已经把控制权交给 IO 线程；`endExchange()` 后调用 `setStatusCode` 等写操作都是竞态。响应已开始后再改状态码会抛 `responseAlreadyStarted()`。
4. **不消费请求体**：既没读也没关就返回，`endExchange()` 会在 IO 线程上替你 drain 请求体；大 body 加不关心的接口会把 IO 线程拖住。真要丢弃就提前 `Connectors.terminateRequest(exchange)` 或直接关连接。
5. **attachment 泄漏池化缓冲**：`AttachmentKey` 存的对象活到 exchange 结束；往 attachment 塞 `PooledByteBuffer[]` 而不注册 `ExchangeCompletionListener` 归还，池会被吃空。core 自己的缓冲请求体清理就是用完成监听器逐个 close。
6. **handler 抛异常 = 这条链到此为止**：异常沿调用栈回到 `Connectors.executeRootHandler` 统一转 500，不会跳到下一个 handler；链内要恢复或按状态码分派，必须显式包 `Handlers.exceptionHandler(next)`。
7. **路径与谓词踩坑**：`PathHandler` 与 `PathTemplateHandler` 混用会让两边都改写 `relativePath`，模板里再写绝对路径永远不中；`/foo` 前缀不匹配 `/foobar`，但 `/` 作为 default handler 没有段边界；`regex`、`path-template` 谓词会写 `PREDICATE_CONTEXT`，求值两遍可能覆盖上下文；rewrite 环路最终触发 `io.undertow.max_restarts` 上限。
8. **Servlet wrapper 位置错**：initial wrapper 在 `ServletInitialHandler` 外面，仍在 IO 线程，不能阻塞；outer wrapper 只覆盖 REQUEST，forward / include 绕得过；`ServletPathMatches` 在 `deploy()` 时就固化了 filter 链，运行期新增 filter 不会自动重排；`SessionPersistenceManager` 只用于开发模式，生产共享会话要换 core `SessionManager`。

## Known Drift and Corrections

2.4.4 + 2.3.27 源码上复核过的高频旧写法：

| 常见写法 / 旧资料 | 实况 |
| :-- | :-- |
| `NextHandler`、`Handler` 接口、`HandlerWrapper` 抽象基类 | 都不存在；接口是 `HttpHandler`（单方法），`HandlerWrapper` 是函数式包装接口；`next` 是 handler 自己的字段 |
| `io.undertow.protocols.http.HttpRequestParser`，由注解处理器生成 | 包和类都不存在；服务器端是手写 `server/protocol/http/RequestParser`，逐字节游标在 `RequestState` |
| `DeploymentManager.create()` | 不存在；走 `ServletContainer.addDeployment(info)` → `deploy()` → `start()` |
| `exchange.complete()`、`CompleteState` 枚举、`dispatchStart()`、`DispatchUtils` | 都不存在；用 `endExchange()`、两个 TERMINATED 位、`dispatch()` / `unDispatch()` / `setDispatchExecutor()` |
| `ReadTimeoutHandler` | 是 Netty 的类；Undertow 的超时在 conduit 与 `ParseTimeoutUpdater`，只有 `BlockingReadTimeoutHandler` |
| `ConnectionCounter`、`org.xnio.Options.MAX_PARAMETERS`、`JettyAlpnProvider` | 都不存在；连接计数看 `ConnectorStatisticsImpl`，参数上限用 `UndertowOptions.MAX_PARAMETERS`，ALPN 是 JDK / OpenSSL provider |
| `MAX_CONCURRENT_REQUESTS_PER_CONNECTION`、`HTTP2_HUFFMAN_CACHE_SIZE`、`REQUIRE_HOST_HTTP11` | 前两者定义但核心未消费；后者传入只打 `configurationNotSupported` 日志，行为不变；h2 头大小用系统属性 `io.undertow.http2-max-header-size` |
| `DeploymentInfo.setStatisticsEnabled(true)`、`ManagedExecutorFactory`、`PathTemplateParser` | 都不存在；统计用 `setMetricsCollector`，执行器用 `DeploymentInfo` / `ServletInfo.setExecutor`，路径模板是 core 的 `PathTemplateHandler` / `PathTemplate` |
| `undertow-servlet` 2.4.x、3.x、`undertow-servlet-jakarta` classifier | 没有 3.x；servlet / websockets-jsr 最新是 2.3.27；旧 jakarta 平行线停在 2.2.20，2.3 后命名空间已是唯一版本 |

## Ecosystem and Selection

Undertow 在框架生态里的位置这些年变化明显：**Spring Boot 4 已不再把 Undertow 作为受支持的内嵌容器选项**（尚未兼容 Jakarta Servlet 6.1，口径见 [Spring WebFlux](/docs/CS/Framework/Spring/webflux.md)），因此「Boot 项目换 Undertow 省内存」这类旧建议需要重新验证。它仍然活跃的地方是 WildFly / Quarkus 系，以及需要「把 HTTP 服务器当库用、自己写 handler」的场景。

| 维度 | Tomcat 11 | Jetty 12 | Undertow 2.4 |
| :-- | :-- | :-- | :-- |
| Servlet 依赖在哪 | Catalina 直接实现，Servlet 与容器同时进内核 | `ee10` / `ee11` 独立模块，编译期禁止核心依赖 Servlet | core 完全不知道 Servlet；`undertow-servlet` 是独立部署器 |
| Servlet 挂载点 | `CoyoteAdapter` 适配 | `ServletContextHandler` 覆写 `ContextHandler.wrapRequest` | `ServletInitialHandler implements HttpHandler`，`start()` 返回 handler |
| 谁决定线程切换 | processor 状态机 + `AsyncContext` | 每个事件方法返回 `Runnable`，调用方决定在哪跑 | 集中一处：handler 栈返回时 `executeRootHandler` 看 `FLAG_DISPATCHED` |
| 版本线 | 11.0.26，全线统一 | 12.1.16，ee10 / ee11 双栈 | core 2.4.4 与 servlet 2.3.27 不同步；无 3.x |
| 虚拟线程 | 有 `useVirtualThreads` | 有 `VirtualThreadPool` | **没有**，官方取向是别在 IO 线程上阻塞 |

怎么选：传统 Servlet / JSP 单体、要一个包跑起来选 Tomcat；阻塞业务加 JDK 21+ 高并发，Tomcat 或 Jetty 都有官方虚拟线程开关；需要同一个进程并存两种 Jakarta EE 代次选 Jetty；只要一个嵌入式 HTTP 库、自己写 handler 选 Undertow；WildFly / 受管应用服务器内部按部署形态走 Undertow。更完整的维度矩阵与源码出处见 [三容器横向对照](/docs/CS/Framework/Tomcat/compare.md)。

## How to Read This Subtree

本页讲的是「Undertow 为什么长成 exchange-over-conduit 的形状」，以及一次请求从 accept 到写回会经过哪些对象。下面五篇按因果顺序排列，而不是按重要性：

- **[XNIO](/docs/CS/Framework/Undertow/XNIO.md)**：先读它，因为网络运行时不在 Undertow 里。三件事必须搞清——worker / IO / accept 线程模型、三份 `OptionMap` 与覆盖规则、Conduit 链作为真正扩展点的含义。不理解 Accept 线程与 IO 线程的关系，后面所有「为什么默认在 IO 线程跑」都只能死记。
- **[HttpProtocol](/docs/CS/Framework/Undertow/HttpProtocol.md)**：连接对象如何把 conduit 一层层装配起来，`HttpReadListener` 与手写 `RequestParser` 如何推进解析，各类 header / body / cookie 上限的默认值与超限行为，超时为什么分三层，以及 HTTP/2 的 ALPN / h2c 两条入口与 AJP 的对称结构。
- **[Exchange](/docs/CS/Framework/Undertow/Exchange.md)**：一个 `final HttpServerExchange` 如何用 `volatile int` 位域同时表达响应码与生命周期标志，`dispatch()` 的两段式提交如何在栈返回时统一收口，请求与响应如何通过双 TERMINATED 位完成无锁会合，以及请求体限制、阻塞流适配与协议升级入口。
- **[HandlerChain](/docs/CS/Framework/Undertow/HandlerChain.md)**：`HttpHandler` 单方法接口、`HandlerWrapper` 函数式包装、三套路径匹配（`PathHandler` / `PathTemplateHandler` / `RoutingHandler`）、`relativePath` / `resolvedPath` 坐标，以及 Predicate 引擎的两遍扫描、rewrite 重入与 DSL 的 ServiceLoader 扩展方式。
- **[Servlet](/docs/CS/Framework/Undertow/Servlet.md)**：最后读它，因为 Servlet 只是叠在 core 上的部署器。四个部署对象、`deploy()` 与 `start()` 的分工、`ServletInitialHandler` 的默认 dispatch、三层 `HandlerWrapper` 的线程边界、URL 匹配、filter 链、session、security 与 async，都在这一篇收束。

带着具体目的进来时，可以直接走这张表：

| 目的 | 起点 |
| :-- | :-- |
| 第一次把裸 Undertow 跑起来 | 本文 Quick Start → [XNIO](/docs/CS/Framework/Undertow/XNIO.md) → [HttpProtocol](/docs/CS/Framework/Undertow/HttpProtocol.md) |
| 请求为什么卡在 IO 线程 / 压测上不去 | 本文 Request Lifecycle → [XNIO](/docs/CS/Framework/Undertow/XNIO.md) → [Exchange](/docs/CS/Framework/Undertow/Exchange.md) |
| 写自定义路由、改写或限流 | [HandlerChain](/docs/CS/Framework/Undertow/HandlerChain.md) → [Exchange](/docs/CS/Framework/Undertow/Exchange.md) |
| Servlet 映射 404、异步或安全排查 | [Servlet](/docs/CS/Framework/Undertow/Servlet.md) → [HandlerChain](/docs/CS/Framework/Undertow/HandlerChain.md) |
| 配超时、队列或连接上限 | 本文 Tuning and Limits → [HttpProtocol](/docs/CS/Framework/Undertow/HttpProtocol.md) → [XNIO](/docs/CS/Framework/Undertow/XNIO.md) |
| 旧教程里的类名找不到 | 本文 Known Drift and Corrections → 各专篇的 Correction / Pitfalls |
| 三容器选型与版本策略 | 本文 Ecosystem and Selection → [三容器横向对照](/docs/CS/Framework/Tomcat/compare.md) |

## Links

- [HTTP](/docs/CS/CN/HTTP/HTTP.md)
- [TCP](/docs/CS/CN/TCP/TCP.md)
- [Socket](/docs/CS/CN/Socket.md)
- [Servlet](/docs/CS/Java/JDK/Servlet.md)
- [Netty](/docs/CS/Framework/Netty/Netty.md)

## References

1. [Undertow 官方站点](https://undertow.io/)
2. [Undertow 官方文档 2.3](https://undertow.io/undertow-docs/undertow-docs-2.3.0/)
3. [undertow-io/undertow 源码仓库](https://github.com/undertow-io/undertow)
4. [XNIO 项目](https://github.com/xnio/xnio)
5. [Maven Central: io.undertow:undertow-core](https://central.sonatype.com/artifact/io.undertow/undertow-core)