## Introduction

Jetty 是 Eclipse 基金会下的轻量级 HTTP 服务器与 Servlet 容器，最常见的两种身份是**嵌入式服务器**（作为库跑在应用进程里）和**独立服务器发行版**（`jetty-home` + `start.jar`）。它与 Tomcat 的根本分歧不在性能，而在**架构次序**：Tomcat 是「Servlet 容器 + 一个可换的连接器」，Jetty 12 是「一个与 Servlet 无关的 HTTP 服务器 + 若干可选的 Jakarta EE 层」。

| 设计 | 带来的直接后果 |
| :-- | :-- |
| 核心模块不依赖 `jakarta.servlet` | EE10 与 EE11 两套模块在同一版本内并存；不挂 EE 层时，Jetty 就是一个纯异步 HTTP 库 |
| `Server extends Handler.Wrapper` | `Server` 自己就是 Handler 链的头，而不只是「创建并协调组件」的容器 |
| 每个事件方法返回 `Runnable` | 状态机不持有线程；在哪个线程跑，由调用方与 `AdaptiveExecutionStrategy` 决定 |
| `Handler.handle(...)` 返回 `boolean` | `true` 表示认领，`false` 交给下一跳；没有任何 handler 认领时兜底 404 |
| 连接与处理共用 `Server` 的 Executor | 各 Connector 通过 `ThreadPoolBudget` 向线程池「租」额度，而不是各自持有一个池 |
| HTTP/2 与 WebSocket 都是接入现有管线的扩展 | 不是第二台服务器：HTTP/2 复用同一个 `HttpChannel`，WebSocket 只是在 Handler 树中做协议升级 |

读之前先校准几处直觉，每条在正文或专篇里都有出处：

- **`new Server(8080)` 会自动建一个 `ServerConnector`**，并挂上默认的 `HttpConnectionFactory`；`new Server()` 才是空容器
- **acceptor 默认恒为 1 个**，而且只是提交给 Executor 的任务；唯一还按 CPU 推导的是 selector 数量
- **selector 数量与请求并发度无关**，公式是 `max(1, min(cpus/2, threads/16))`，线程池小于 16 时会被压到 1
- **`EatWhatYouKill` 已改名 `AdaptiveExecutionStrategy`**；虚拟线程走 `VirtualThreadPool`，不存在 `VirtualThreadExecutor`
- **Jetty 12 没有 `org.eclipse.jetty.servlet.ServletContextHandler`**，Servlet 相关类在 `org.eclipse.jetty.ee10.servlet.*` 或 `ee11.*` 包里
- **`http2-server` 旧坐标停在 11.0.26**，12.1 的 artifact 名是 `jetty-http2-server`；拉错坐标会在运行期报 `NoSuchMethodError`
- **`Module` / `.ini` / `start.d` 属于发行版启动器** `jetty-start` / `jetty-home`，不是这些库模块的一部分

## Version Baseline

版本事实以 Maven Central 的 metadata、POM 与实际 jar 字节码复核（2026-12-23）：

| 项 | 结论 |
| :-- | :-- |
| 特性线最新 | `org.eclipse.jetty:jetty-server` **12.1.16**（Maven Central 2026-12-04） |
| 安全维护线 | `12.0.x` 最新 **12.0.42**；新功能进 12.1，12.0 只收安全与必要修复 |
| 旧代版本 | `11.0.x` 停在 **11.0.26**；`10.0.x` 停在 **10.0.26** |
| 字节码基线 | Java 17（`jetty-server-12.1.16.jar` 的 `Server.class` major 61） |
| EE10 层 | `org.eclipse.jetty.ee10:jetty-ee10-servlet:12.1.16`，对应 Servlet 6.0 / Jakarta EE 10 |
| EE11 层 | `org.eclipse.jetty.ee11:jetty-ee11-servlet:12.1.16`，对应 Servlet 6.1 / Jakarta EE 11 |
| HTTP/2 坐标 | `org.eclipse.jetty.http2:jetty-http2-server:12.1.16`；旧名 `org.eclipse.jetty.http2:http2-server` 最新停在 **11.0.26** |
| Servlet 旧坐标 | `org.eclipse.jetty:jetty-servlet` 最新停在 **11.0.26**；12 线改用 `ee10` / `ee11` 坐标 |
| 源码引证基线 | 本子树各篇按 **12.1.16** 源码复核；12.1.14 → 12.1.16 只做了补丁级修正，没有推翻既有结构结论 |

**版本选择先看这条线。** 12.1.x 是当前特性线，12.0.x 是安全维护线，11.0.x 与 10.0.x 已不再收到新特性。EE10 与 EE11 两套模块都跟着核心发同一个版本号，这一点和 Undertow 的 core / servlet 两条版本线不同步的情况正好相反。12.1.14 到 12.1.16 的源码差异集中在 cookie / SSL / 资源处理以及 EE servlet 的会话、输出细节，`jetty-io`、`jetty-security`、WebSocket core 等模块没有结构性变化；子页里依赖源码位置的引用已按 12.1.16 更新。

## Quick Start

### Bare core

只把 Jetty 当一个异步 HTTP 库用，入口是 `Server` 加一个 `Handler`：

```java
import org.eclipse.jetty.io.Content;
import org.eclipse.jetty.server.Handler;
import org.eclipse.jetty.server.Request;
import org.eclipse.jetty.server.Response;
import org.eclipse.jetty.server.Server;
import org.eclipse.jetty.util.Callback;

public class HelloJetty {
    public static void main(String[] args) throws Exception {
        Server server = new Server(8080);
        server.setHandler(new Handler.Abstract() {
            @Override
            public boolean handle(Request request, Response response, Callback callback) {
                Content.Sink.write(response, true, "hello", callback);
                return true;
            }
        });
        server.start();
        server.join();
    }
}
```

这段 handler 用 `Handler.Abstract`，它默认申报 `InvocationType.BLOCKING`，因此 `Server` 聚合出的执行类型也是 `BLOCKING`，执行策略会把任务交给线程池，不会让它在 selector 线程上跑。这正好适合可能阻塞的写法；如果 handler 确定纯非阻塞，可以继承 `Handler.NonBlocking` 以获得在 selector 线程原地执行的优化。反过来，**声明了 `NON_BLOCKING` 的 handler 里绝不能阻塞**，否则会占住 selector 线程；具体规则见 [Threading](/docs/CS/Framework/Jetty/Threading.md)。

### EE10 servlet

Servlet 模式从 `org.eclipse.jetty.ee10:jetty-ee10-servlet:12.1.16` 引入，写法是把 `ServletContextHandler` 当作 Handler 树的一层：

```java
import org.eclipse.jetty.ee10.servlet.ServletContextHandler;
import org.eclipse.jetty.ee10.servlet.ServletHolder;
import org.eclipse.jetty.server.Server;

Server server = new Server(8080);

ServletContextHandler context = new ServletContextHandler("/app");
context.addServlet(new ServletHolder("hello", HelloServlet.class), "/hello");

server.setHandler(context);
server.start();
server.join();
```

`ServletContextHandler(String contextPath)` 是 12.1 的常用构造方式，不需要再手工传 `Context` 或 `ServletContext`。换成 EE11 时，依赖坐标与 import 包名改为 `org.eclipse.jetty.ee11:jetty-ee11-servlet:12.1.16` 与 `org.eclipse.jetty.ee11.servlet.*`；两层代码**可以同 JVM 并存，但不能互相替代**，一个应用 context 只能选择其中一个 EE 层。更完整的挂载、WAR 部署与配置器机制见 [EeLayer](/docs/CS/Framework/Jetty/EeLayer.md)。

## Architecture

Jetty 12 可以从「编译期边界」看清：核心服务器只定义 `Request` / `Response` / `Callback` 契约和 Handler 树；Servlet 语义整层外推到 EE 模块，通过覆写一个挂载点接回来。

<div style="text-align: center;">

![Jetty 12 的分层：核心与 Servlet 不相识](./img/jetty-architecture-sketch.svg)

</div>

<p style="text-align: center;">
图 1. Jetty 12 的分层：核心与 Servlet 不相识：EE10 与 EE11 并排叠在 Handler 树上，核心库不依赖 jakarta.servlet；HTTP/2 与 WebSocket 也只在扩展点接入。
</p>

### Modules

| 模块 | 负责什么 | 关键边界 |
| :-- | :-- | :-- |
| `jetty-http` | HTTP 报文语义：`HttpParser`、`HttpGenerator`、`MetaData`、`HttpFields`、URI 合规检查 | 不依赖 `jetty-server` 与 `jetty-io` |
| `jetty-io` | socket 读写端点、连接、`Conduit`、`Content.Source` / `Sink` / `Chunk`、缓冲区池、ALPN | 只做 IO 与内容抽象，不解析 HTTP 报文 |
| `jetty-util` | `ContainerLifeCycle`、`QueuedThreadPool`、`Scheduler`、装饰器、`SslContextFactory` | 所有模块的公共底座 |
| `jetty-server` | `Server`、Connector、`HttpConnection`、`HttpChannel`、Handler 树、`ThreadPoolBudget`、统计与限流 | **不依赖 `jakarta.servlet`**；可单独当异步 HTTP 库用 |
| `jetty-security` | 核心 `SecurityHandler`、`Constraint`、`Authenticator`、`LoginService` | 同样不依赖 Servlet，可挂在任何 Handler 树上 |
| `jetty-ee10-*` / `jetty-ee11-*` | Servlet 6.0 / 6.1 适配层、webapp 部署、注解扫描、会话与安全桥接 | 单向依赖核心；ee10 与 ee11 互不继承，同版本并存 |
| `jetty-http2-server` | HTTP/2 的 `ConnectionFactory` 与 `HttpStream` 实现 | 复用 `jetty-server` 的 `HttpChannel`，不是独立服务器 |
| `jetty-websocket-*` | WebSocket 帧引擎、升级握手、原生 API 与 jakarta.websocket 适配 | core 引擎之上搭两套编程模型 |

### Core and EE boundary

这条分层不是目录约定，而是 JPMS 层面的硬约束：`jetty-server` 的 `module-info` 只 `requires` `org.eclipse.jetty.http` 与 `org.slf4j`，没有 `jakarta.servlet`；`jetty-security` 也只依赖 `jetty-server` 与 `jetty-util`。核心侧对外只暴露三个类型：`Request extends Attributes, Content.Source`、`Response extends Content.Sink`、`Callback`。

EE 层的嫁接点只有一个：`ServletContextHandler` 继承核心的 `ContextHandler`，覆写 `wrapRequest` 把核心 `Request` 包装成 Servlet 请求对象，再由 `ServletChannel` 推进 Servlet 状态机。`ServletChannelState` 用四个互相独立的状态维度——线程执行状态 `State`、Servlet 生命周期 `RequestState`、输入 `InputState`、输出 `OutputState`——代替一个总枚举，`Action` 只是四者的派生结论；ee10 与 ee11 各有一份同样设计的实现。具体状态表与适配器链见 [EeLayer](/docs/CS/Framework/Jetty/EeLayer.md)。

## Request Lifecycle

一条连接的主路径按对象讲而不是按线程讲：

1. **接入**：`Acceptor` 任务从监听队列收连接，交给 `ManagedSelector`；`ManagedSelector` 把 channel 注册进 Selector，并让 `ConnectionFactory` 链决定协议（TLS 工厂在前、明文在后，链式查找协议）。
2. **建连**：工厂产出 `HttpConnection`，它同时是 `Runnable`：`run()` 只做一件事——调用 `onFillable()`。替换 EndPoint 类型或协议协商扩展点，都在 `SelectorManager` 与 `ConnectionFactory` 这一层。
3. **解析**：`HttpConnection` 持有 `HttpParser`、`HttpGenerator`、一个 `HttpChannel` 和一个 `AtomicReference<HttpStream>`；parser 的 `headerComplete()` 返回一个 `Runnable` 存进 `_onRequest`。
4. **推进状态机**：`onFillable()` 运行 `_onRequest`，随后用 `_handling` 的 CAS 判断处理链是否已经变异步。
5. **进入 Handler 树**：`HttpChannelState.onRequest()` 把协议事件翻译成上层动作，最终返回 `_handlerInvoker`——它同样是一个 `Runnable`，跑在哪里由调用方决定。
6. **处理与写回**：`HandlerInvoker` 走完 Customizer、URI 合规校验后调用 `server.handle(request, response, callback)`；返回 `false` 才写 404，返回 `true` 则等待应用通过 `Callback` 完成响应，响应经 `HttpGenerator` 刷到 EndPoint。

<div style="text-align: center;">

![一次请求的推进：事件方法返回 Runnable](./img/jetty-request-flow-sketch.svg)

</div>

<p style="text-align: center;">
图 2. 一次请求的推进：每个事件返回 Runnable：状态机不持有线程，同步链在 onFillable 的 CAS 后继续吃 pipeline，异步链 break 让出线程。
</p>

第 4 步的 CAS 是理解 Jetty 非阻塞语义的钥匙：**同一线程可以同步跑完整条链，并继续处理 HTTP pipeline 的下一个请求；一旦链变异步，CAS 失败就 `break` 让出线程**。因此 Jetty 不要求每个请求独占一个线程，也不要求 selector 线程只做 IO；线程归属始终由调用方与执行策略决定。逐行拆解与端到端时序见 [RequestFlow](/docs/CS/Framework/Jetty/RequestFlow.md)。

## Threading and Scheduling

Jetty 的线程模型要回答的不是「池子开多大」，而是**一个 IO 事件到来之后，这段代码应该在哪个线程上跑**。围绕这个问题，`Server` 默认装配三个组件：

| 组件 / 规则 | 默认值与行为 |
| :-- | :-- |
| `QueuedThreadPool` | `new Server()` 无参构造默认 `maxThreads = 200`；连接器与业务处理共用这个池 |
| `ScheduledExecutorScheduler` | 默认单线程调度器，只承担超时与周期任务；**不要塞业务定时任务** |
| `ArrayByteBufferPool` | 默认缓冲池，按容量分桶缓存 |
| Acceptor | 默认 1 个，作为 Executor 任务运行；`acceptors = 0` 时由 selector 接管 accept |
| Selector | `max(1, min(cpus/2, threads/16))`；已建连接固定归属某一个 `ManagedSelector`，不会迁移 |
| `AdaptiveExecutionStrategy` | 每个 `ManagedSelector` 一个；原 `EatWhatYouKill`，按任务阻塞属性在 selector 自跑、线程池、预留线程之间切换 |
| `InvocationType` | 默认 handler 为 `BLOCKING`；`NON_BLOCKING` 才允许在 selector 线程直接执行，`BLOCKING` 必须交给线程池 |
| 虚拟线程 | `VirtualThreads` 通过反射探测，替换为 `VirtualThreadPool`（thread-per-task + 信号量），不是 `VirtualThreadExecutor` |

连接器通过 `ThreadPoolBudget.Lease` 向 `QueuedThreadPool` 租借 acceptor 与 selector 的线程额度，避免长期阻塞的网络任务把请求处理线程蚕食掉。**selector 数量决定的是同一时刻有多少条 `select()` 并行唤醒，不是请求并发度**；请求并发度由线程池与 Handler 的阻塞属性决定。生产里把 `maxThreads` 设得很小而不显式设 `selectors`，会让 `threads/16` 把 selector 数压到 1，表现为延迟抖动而非吞吐上限。

执行策略的细节、租线程与 `ReservedThreadExecutor`、串行化回调、虚拟线程与 Tomcat 的差异，见 [Threading](/docs/CS/Framework/Jetty/Threading.md)；连接器侧参数与 accept 模式见 [Connector](/docs/CS/Framework/Jetty/Connector.md)。

## Request and Response Content

Jetty 12 把「一条 HTTP 报文的 body 怎么流动」从 Servlet 的 `InputStream` / `OutputStream` 里剥离出来，下沉成 `Content` 命名空间下的三个接口：`Content.Source`、`Content.Sink`、`Content.Chunk`。注意这里**不存在顶层的 `ContentSource` / `ContentSink` 类**，`Content` 只是一个承载内嵌接口与静态工具方法的容器类。

- **读侧是非阻塞拉模型**：`Source.read()` 返回 `Chunk`，`demand(Runnable)` 注册需求回调；`Chunk` 带 last 与 failure 语义，失败要沿链传递而不是静默返回空。
- **写侧是回调链**：`Sink.write(...)` 接收 `Chunk` 或 `ByteBuffer` 加 `Callback`，背压通过「回调未完成就不要再写」表达；`Content.Sink.write` 提供常量字符串等便捷入口。
- **阻塞外壳**：`Blocker` 把异步 `Source` / `Sink` 桥接成同步读写；EE10 / EE11 的 `HttpOutput`、`BlockingContentProducer` 都建在它之上。
- **报文编解码**：`HttpParser.State` 加 `parseNext(ByteBuffer)` 替代了旧的 `ParseResult` / `ParseState`；`HttpGenerator` 用两套枚举驱动同一个写循环，产出 `MetaData` 与 `HttpFields`。
- **池化内存**：读写两侧用 `RetainableByteBuffer` 引用计数配合 `ArrayByteBufferPool` 分桶缓存，释放后才能重新入池。

字节层契约、HTTP/1.1 读策略、与 Tomcat 读缓冲的对比见 [ContentModel](/docs/CS/Framework/Jetty/ContentModel.md)。

## EE Layer

Jetty 12 把 Jakarta EE 支持整层拆成独立模块，动机不是打包整洁，而是一条硬需求：**同一个 JVM、同一个 `Server` 要能同时承载 Servlet 6.0（EE 10）与 Servlet 6.1（EE 11）的应用**，而这两套 API 的 Java 包名完全相同、类却互不兼容。于是核心不能 import 任何 `jakarta.servlet` 类型，EE 语义全部外推到 `jetty-ee10-*` 与 `jetty-ee11-*`。

- **挂载点**：`ServletContextHandler` 继承核心 `ContextHandler`，覆写 `wrapRequest` 把核心请求包装成 Servlet 请求；`ServletHandler` 再从这里恢复出 `ServletChannel`。
- **状态机**：`ServletChannel` 把状态拆进 `ServletChannelState` 的四个独立维度——`State`（线程是否在跑）、`RequestState`（Servlet 生命周期阶段）、`InputState`、`OutputState`——`Action` 只是四者的派生结论；ee10 与 ee11 各自实现同一套状态机设计。
- **会话与安全**：会话与安全都有独立于 Servlet 的实现（`jetty-session` / `jetty-security`），EE 层只做 Servlet 语义翻译，因此核心应用也能使用 session 与鉴权，只是没有 `HttpSession` 外观。
- **webapp 部署**：WAR 部署与注解扫描由 `ee10-webapp` / `ee11-webapp` 的配置器链完成；嵌入式用法则直接 `setHandler` + `addServlet`，不经过 `start.d` 或 XML 配置。

`wrapRequest` 的调用顺序、`ServletChannel` 状态表、WAR 配置器与嵌入式对比，见 [EeLayer](/docs/CS/Framework/Jetty/EeLayer.md)。

## Security and Limiting

### Security at the core

安全模型在 Jetty 12 里从 Servlet 层下放到了核心模块 `jetty-security`。它的 `module-info` 只依赖 `jetty-server`、`jetty-util` 与 `slf4j`，没有 `jakarta.servlet`：

- **约束模型**：核心 `Constraint` 不是 Servlet 的 `AuthConstraint`，而是「授权语义 + 角色集 + 传输约束」的组合代数；`SecurityHandler` 按路径与方法匹配约束。
- **认证 SPI**：`Authenticator` 负责把凭据换成 `AuthenticationState`，`LoginService` 家族负责用户与角色来源；认证流程不依赖 Servlet 请求对象。
- **默认放行陷阱**：核心 `SecurityHandler` 的默认语义与 Servlet 的 `web.xml` 不同，未匹配约束的路径可能被放行；需要显式配置默认拒绝或兜底约束。
- **EE 适配**：`ee10` / `ee11` 只把 Servlet 的 `security-constraint` 翻译成核心 `Constraint`，不重新实现认证授权。

约束匹配、认证器 SPI、会话恢复与嵌入式示例见 [Security](/docs/CS/Framework/Jetty/Security.md)。

### Limiting in layers

Jetty 12.1 的资源保护不是单点开关，而是从 accept 到业务处理的分层清单：

| 阶段 | 工具 | 保护对象 |
| :-- | :-- | :-- |
| accept 之前 | `AcceptRateLimit`、`ConnectionLimit`、`NetworkConnectionLimit` | 新建连接速率、并发连接总数 |
| 连接已建 | `LowResourceMonitor` | 空闲连接占用的文件描述符与内存 |
| 请求已解析 | `SizeLimitHandler`、`MinimumDataRateHandler` | 请求/响应体量与最低数据速率 |
| 处理中 | `DoSHandler`、`ThreadLimitHandler`、`QoSHandler` | 单客户端速率、并发线程、调度优先级 |
| 观测面 | `ConnectionStatistics`、`StatisticsHandler` | 连接层与请求层指标 |

accept 层的三个类共享 `SelectorManager.AcceptListener` 契约，挂在 `Server` 或 `Connector` 上；回调运行在 acceptor 或 selector 线程，**实现必须是非阻塞且快速的记账动作**。每一层的默认值、组合方式与常见误配见 [Limiting](/docs/CS/Framework/Jetty/Limiting.md)。

## HTTP/2 and WebSocket

### HTTP/2

Jetty 12 的 HTTP/2 **不是另一套服务器**，而是同一个 `Connector` 上多一个 `ConnectionFactory`、每个请求多一个 `HttpStream` 实现；它没有自己的 handler、session 池或请求对象，全部复用 `jetty-server` 的 `HttpChannel`。协议差异只允许出现在两个扩展点：`ConnectionFactory.newConnection()` 与 `HttpStream`。

- **坐标陷阱**：12.1 的 artifact 名是 `org.eclipse.jetty.http2:jetty-http2-server`；旧坐标 `http2-server` 最新停在 11.0.26，Maven 会静默解析到 Jetty 11，运行期报 `NoSuchMethodError` 而不是版本冲突。
- **三类工厂**：`HTTP2ServerConnectionFactory` 走明文 h2c 或 ALPN 协商后的 h2，`HTTP2CServerConnectionFactory` 支持 h2c 升级，`RawHTTP2ServerConnectionFactory` 用于只跑 HTTP/2 的端口；ALPN 通过 `SslConnectionFactory` 与 `ALPNProcessor` 完成。
- **流控与并发**：`maxConcurrentStreams` 默认 128；流控、HPACK、SETTINGS 映射由 `http2-common` 承担，服务端模块只做连接与流对接。
- **push 与 h3**：协议层仍实现 server push（是否启用取决于对端 SETTINGS），Servlet 规范侧 `PushBuilder` 的可用性另说；HTTP/3 不在 `jetty-http2-server` 里，h2 工厂白名单会拒绝 `h3`，要另引 QUIC / h3 模块。
- **WebSocket over HTTP/2**：走 RFC 8441 Extended CONNECT，默认开启；与 HTTP/1.1 的 101 升级不同，响应是 200 隧道。

手工装配工厂链、对象模型、流控、`executeImmediately` 与 h2c 两条路径见 [Http2](/docs/CS/Framework/Jetty/Http2.md)。

### WebSocket

WebSocket 被拆成三层：最底下是协议引擎（帧解析、扩展协商、会话状态机），上面分别搭 Jetty 原生 API 与 jakarta.websocket API；服务端与客户端复用同一个 core 引擎。对从 9/10/11 迁移过来的读者，最重要的结论是：**`WebSocketServerFactory`、`WebSocketServer`、`WebSocketSession`、`WebSocketAdapter` 这些旧类在 12 里全部不存在**。

- **升级链**：`WebSocketUpgradeHandler` 挂在 Handler 树中，由 `WebSocketMappings` 按路径匹配 `WebSocketNegotiator`，再交给 `Handshaker` 完成握手；`HandshakerSelector` 先试 RFC 6455（HTTP/1.1 101），失败且响应未提交时再试 RFC 8441（HTTP/2 Extended CONNECT）。
- **原生 API 入口**：`ServerWebSocketContainer` 本身实现 `Request.Handler`，既可直接塞进 Handler 树，也可由 `WebSocketUpgradeHandler` 包装；`ServerWebSocketContainer.get(context)` 取回容器。
- **jakarta 层**：`jetty-ee10-websocket-jakarta` / `jetty-ee11-websocket-jakarta` 复用同一升级链，只提供 `jakarta.websocket` 端点适配。

握手的两个协议分支、`WebSocketMappings` 路径语法与旧名映射表见 [WebSocket](/docs/CS/Framework/Jetty/WebSocket.md)。

## Configuration and Lifecycle

`ContainerLifeCycle` 在 12 仍是基类，带 managed / unmanaged / `AUTO` 三种 bean 归属规则；`addBean` 的归属决定子组件是否跟随父组件 `start()` / `stop()`，以及启停顺序。`AbstractLifeCycle` 里唯一的废弃项是其内部 `AbstractListener`。`XmlConfiguration` 的 DTD 谱系最新仍是 `configure_10_0.dtd`——12 没有再升版本号。

一个容易踩的边界：**`Module` / `.ini` / `start.d` 不属于这些库模块**，它们是发行版启动器 `jetty-start` / `jetty-home` 的机制（`java -jar start.jar` 的 module graph）。源码里能看到的只有 `HomeBaseWarning` 对 `jetty.home` 与 `jetty.base` 同目录的告警。把「Jetty 的配置系统」等同于 `start.d` 会误判嵌入式场景能用到什么：嵌入式用法显式 `setHandler`、`addServlet`、`addBean`，不存在自动扫描 `.ini` 的魔法。

### Buffer pool

`ByteBufferPool` 用不同桶（Bucket）管理不同长度的 `ByteBuffer`，桶内是 `ConcurrentLinkedDeque`；分配与释放是在桶里出队入队，而不是直接向堆申请。默认实现 `ArrayByteBufferPool` 在 `Server` 构造时装配为 managed bean，与 `RetainableByteBuffer` 的引用计数配合。读写两侧的池化如何贯穿到 `Content.Chunk`、什么时候必须 `release`，见 [ContentModel](/docs/CS/Framework/Jetty/ContentModel.md)。

## Common Pitfalls

1. **把 `new Server(8080)` 当成空容器**：这个便捷构造器会自动创建一个 `ServerConnector` 并挂默认 `HttpConnectionFactory`；要多协议、TLS 或自定义工厂链时，应 `new Server()` 后手工 `addConnector`。
2. **把阻塞代码写进 `NON_BLOCKING` handler**：`Handler.Abstract` 默认是 `BLOCKING`，但继承 `Handler.NonBlocking` 或手工覆写 `getInvocationType()` 后，同步 handler 可能在 selector 线程上直接执行；JDBC、远程调用、文件 IO 这类工作不要放进非阻塞声明里，否则一条慢请求会拖住该 selector 上的其他连接。
3. **只调 `maxThreads` 不设 `selectors`**：selector 默认 `max(1, min(cpus/2, threads/16))`；线程池小于 16 或容器 CPU limit 很小时 selector 会被压到 1，表现为延迟抖动。两个参数要么一起显式设，要么都别乱设。
4. **按旧坐标拉 HTTP/2**：`org.eclipse.jetty.http2:http2-server` 最新是 11.0.26；12.1 必须用 `jetty-http2-server`，否则运行期抛 `NoSuchMethodError`。
5. **在核心模块里找 Servlet 类型**：`jetty-server` 只认 `Request` / `Response` / `Callback`，没有 `HttpServletRequest`；EE10 与 EE11 的类同名但包不同、没有共同父类，同 JVM 可并存，但一个应用 context 只能选一个 EE 层。
6. **把 `start.d` / `.ini` 当库配置**：那是 `jetty-home` / `jetty-start` 发行版的模块装配机制；嵌入式应用不会读取它们，所有组件都要在代码里显式注册。

## Known Drift and Corrections

写 Jetty 相关笔记或读旧资料时，以下写法仍以「现在时」出现，但在 12.1.16 已经不成立（全部在 12.1.16 源码上复核）：

| 旧资料里的写法 | 12.1.16 的现实 |
| :-- | :-- |
| `EatWhatYouKill` | 改名为 `AdaptiveExecutionStrategy` |
| `ParseResult` / `ParseState` | **已删除**，改为 `HttpParser.State` 枚举 + `boolean parseNext(ByteBuffer)` |
| `selectKeepAlive` | 不存在；keep-alive 判定内联进 `HttpGenerator` 与 `HttpConnection` |
| `HandlerContainer` 是容器基类 | 退化为空标记接口 |
| `WebSocketServerFactory` / `WebSocketServer` | 换成 `Handshaker` + `WebSocketUpgradeHandler` + `ServerWebSocketContainer` 三组角色 |
| `AbstractConnector._acceptors` 是线程数组即代表起了 N 个线程 | 仍是 `Thread[]`，但线程由 Executor 任务在运行时回填；acceptor 默认只有 1 个任务 |
| `Server` 上有请求统计字段 | 已无，统计搬到 `StatisticsHandler` 与 `ConnectionStatistics` |
| `http2-server` artifact | 12.1 改名 `jetty-http2-server` |
| `org.eclipse.jetty.servlet.ServletContextHandler` | 12 改为 `org.eclipse.jetty.ee10.servlet.ServletContextHandler` 或 `ee11` 包 |
| `new ServletContextHandler(ServletContext, String)` | 12.1 嵌入用法是 `new ServletContextHandler("/path")`，不再显式传 `Context` / `ServletContext` |
| `VirtualThreadExecutor` | 不存在；Jetty 的类是 `VirtualThreadPool`，Tomcat 才有 `VirtualThreadExecutor` |

## Differences from Tomcat

组件化、生命周期一键启停、责任链、模板方法——这些两家都有，比较它们没有信息量。有源码依据的分岔是这几条：

| 维度 | Jetty 12.1 | Tomcat 11 |
| :-- | :-- | :-- |
| 请求推进的所有权 | 每个事件方法返回 `Runnable`，调用方决定在哪跑 | processor 状态机（协程式 `action` 循环）驱动 |
| Selector 与处理是否同线程 | 默认同线程，`AdaptiveExecutionStrategy` 按阻塞属性决定是否切池 | 独立 Poller 线程选择，再把 socket 交给工作线程 |
| 线程池归属 | 连接与处理共用 `Server` Executor，Connector 通过 `ThreadPoolBudget` 租借额度 | 可为不同 Connector 配不同 `<Executor>` |
| 请求体解析 | 只解析请求头就进业务，读体时才真正解析 | 同样是延迟解析 |
| 规范代次 | `ee10` / `ee11` 模块在同一版本内并存 | 用版本线切换：10.1 = EE 10，11 = EE 11，不可混用 |
| 虚拟线程 | `VirtualThreads` 反射探测 + `VirtualThreadPool` | `useVirtualThreads` 执行器 |

至于「谁吞吐更高、谁更省内存」这类结论，随版本与负载形态翻转，本库不作为事实收录。三容器完整的维度对照见 [三容器横向对照](/docs/CS/Framework/Tomcat/compare.md)。

## How to Read This Subtree

本页回答「Jetty 12 为什么长成 Handler 树 + 无 Servlet 核心的形状」，以及一次请求从 accept 到写回经过哪些对象。其余各篇按因果顺序分四组，而不是按目录顺序：

- **请求主线**：[Connector](/docs/CS/Framework/Jetty/Connector.md) → [RequestFlow](/docs/CS/Framework/Jetty/RequestFlow.md) → [ContentModel](/docs/CS/Framework/Jetty/ContentModel.md) → [Threading](/docs/CS/Framework/Jetty/Threading.md)。先看连接怎么进来、acceptor 与 selector 怎么分工，再看 parser 事件如何变成 `Runnable` 并进入 Handler 树，接着看 body 的 `Content.Source` / `Sink` 契约，最后看线程归属与执行策略。
- **应用与安全**：[EeLayer](/docs/CS/Framework/Jetty/EeLayer.md) → [Security](/docs/CS/Framework/Jetty/Security.md)。Servlet 只是覆写 `wrapRequest` 的一层；安全约束则住在核心模块，EE 层只做翻译。
- **协议扩展**：[Http2](/docs/CS/Framework/Jetty/Http2.md) → [WebSocket](/docs/CS/Framework/Jetty/WebSocket.md)。HTTP/2 只新增 `ConnectionFactory` 与 `HttpStream`；WebSocket 通过 `WebSocketUpgradeHandler` 在 Handler 树中升级，HTTP/2 上的 WebSocket 走 RFC 8441。
- **稳定性**：[Limiting](/docs/CS/Framework/Jetty/Limiting.md)。从 accept 限速到请求级 DoS / QoS，按层排查过载保护。

带着具体目的进来时，可以直接走这张表：

| 目的 | 起点 |
| :-- | :-- |
| 第一次把 Jetty 12 嵌入式核心跑起来 | 本文 Quick Start → [Connector](/docs/CS/Framework/Jetty/Connector.md) → [RequestFlow](/docs/CS/Framework/Jetty/RequestFlow.md) |
| 查请求在哪条线程跑、为什么慢了 | [RequestFlow](/docs/CS/Framework/Jetty/RequestFlow.md) → [Threading](/docs/CS/Framework/Jetty/Threading.md) |
| 读/写 body、背压、缓冲池 | [ContentModel](/docs/CS/Framework/Jetty/ContentModel.md) → [Threading](/docs/CS/Framework/Jetty/Threading.md) |
| 调 acceptor / selector / 线程池 | [Connector](/docs/CS/Framework/Jetty/Connector.md) → [Threading](/docs/CS/Framework/Jetty/Threading.md) |
| Servlet 迁移、404、异步或会话 | [EeLayer](/docs/CS/Framework/Jetty/EeLayer.md) → [RequestFlow](/docs/CS/Framework/Jetty/RequestFlow.md) |
| 登录、角色与路径约束 | [Security](/docs/CS/Framework/Jetty/Security.md) → [EeLayer](/docs/CS/Framework/Jetty/EeLayer.md) |
| HTTP/2、h2c、ALPN、push 或 h3 | [Http2](/docs/CS/Framework/Jetty/Http2.md) → [Connector](/docs/CS/Framework/Jetty/Connector.md) |
| WebSocket 升级或 HTTP/2 上的 WebSocket | [WebSocket](/docs/CS/Framework/Jetty/WebSocket.md) → [Http2](/docs/CS/Framework/Jetty/Http2.md) |
| 限流、过载保护、防 DoS | [Limiting](/docs/CS/Framework/Jetty/Limiting.md) → [Connector](/docs/CS/Framework/Jetty/Connector.md) → [Threading](/docs/CS/Framework/Jetty/Threading.md) |
| 旧教程里的类名找不到 | 本文 Known Drift and Corrections → 各专篇的 Pitfalls |

## Links

- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)
- [Undertow](/docs/CS/Framework/Undertow/Undertow.md)
- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [HTTP](/docs/CS/CN/HTTP/HTTP.md)
- [TCP](/docs/CS/CN/TCP/TCP.md)
- [Servlet](/docs/CS/Java/JDK/Servlet.md)

## References

1. [Eclipse Jetty 12 编程指南](https://jetty.org/docs/jetty/12/programming-guide/)
2. [Jetty 12 架构说明](https://jetty.org/docs/jetty/12/architecture.html)
3. [jetty/jetty.project 源码（12.1.16 tag）](https://github.com/jetty/jetty.project/tree/jetty-12.1.16)
4. [Maven Central: org.eclipse.jetty:jetty-server](https://central.sonatype.com/artifact/org.eclipse.jetty/jetty-server)
5. [Jakarta EE 10 规范](https://jakarta.ee/specifications/platform/10/)
6. [Jakarta EE 11 规范](https://jakarta.ee/release/11/)