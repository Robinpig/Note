## Introduction

Tomcat 的 WebSocket **不是一种 Servlet**：握手阶段它还是一次普通的 HTTP 请求，走完 `Http11Processor` 之后，这条连接的处理器被整体换掉，后续帧不再经过 Servlet 容器。触发这次「换 processor」的是 Servlet 规范里的 `HttpUpgradeHandler` 契约，Tomcat 侧的实现类是 `WsHttpUpgradeHandler`。本篇按 **Tomcat 11.0.26** 核对端点发现、握手链与帧处理三段的真实实现。

> 源码基准：`E:\Projects\apache-tomcat-11.0.26`（11.0.26 源码树；文中路径相对其 `java/` 根，不标行号）。

```java
public interface HttpUpgradeHandler {

    /**
     * This method is called once the request/response pair where
     * HttpServletRequest#upgrade(Class) is called has completed
     * processing and is the point where control of the connection passes from
     * the container to the HttpUpgradeHandler.
     */
    void init(WebConnection connection);

    /** This method is called after the upgraded connection has been closed. */
    void destroy();
}
```

所以理解 Tomcat WebSocket 只需要回答三个问题：端点怎么被发现的、连接怎么从 HTTP 切到 WebSocket、切换之后字节由谁读谁写。协议本身的握手字段、帧格式与掩码规则见 [WebSocket](/docs/CS/CN/WebSocket.md)，本文只讲 Tomcat 的实现。

> [!NOTE]
> 版本坐标：本文按 **Tomcat 11.0.x 分支源码**核实，与 [Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md) 的基线一致。几处和旧资料不同的地方（尤其 `UpgradeToken` 已是 record、SCI 多了 JPMS 过滤）在文末「Version corrections」集中说明。

## Endpoint discovery at deployment

端点发布发生在**部署期**，不是首次请求时。入口是 `WsSci implements ServletContainerInitializer`，由 `@HandlesTypes` 声明它关心三类字节码：`@ServerEndpoint`、`ServerApplicationConfig`、`Endpoint` 子类。

```java
@HandlesTypes({ ServerEndpoint.class, ServerApplicationConfig.class, Endpoint.class })
public class WsSci implements ServletContainerInitializer {

    @Override
    public void onStartup(Set<Class<?>> clazzes, ServletContext ctx) throws ServletException {

        WsServerContainer sc = init(ctx, true);

        if (clazzes == null || clazzes.isEmpty()) {
            return;
        }
        // ...按类型分组：ServerApplicationConfig / Endpoint 子类 / @ServerEndpoint POJO
        // ...过滤后 sc.addEndpoint(config) 与 sc.addEndpoint(clazz, true)
    }
}
```

分组之后有两组过滤，都由 11 的源码明确要求：

```java
String wsPackage = ContainerProvider.class.getName();
wsPackage = wsPackage.substring(0, wsPackage.lastIndexOf('.') + 1);
for (Class<?> clazz : clazzes) {
    int modifiers = clazz.getModifiers();
    if (!Modifier.isPublic(modifiers) || Modifier.isAbstract(modifiers) ||
            Modifier.isInterface(modifiers) || !isExported(clazz)) {
        // Non-public, abstract, interface or not in an exported
        // package - skip it.
        continue;
    }
    // Protect against scanning the WebSocket API JARs
    if (clazz.getName().startsWith(wsPackage)) {
        continue;
    }
```

两组过滤各有原因：`isExported(clazz)` 走的是 JPMS 的 `module.isExported(packageName)`，模块系统下未导出的包里的端点不可发布；`startsWith(wsPackage)` 则是防止把 `jakarta.websocket.*` API jar 自身的类当成用户端点扫进来。

发布策略有个容易踩空的语义：**只要应用提供了 `ServerApplicationConfig`，扫描到的 POJO 就必须经它的 `getAnnotatedEndpointClasses()` 过滤；一个 config 都没有时，所有带 `@ServerEndpoint` 的 POJO 才会被直接发布**——而编程式 `Endpoint` 子类在没有 config 时是不发布的。

```java
if (serverApplicationConfigs.isEmpty()) {
    filteredPojoEndpoints.addAll(scannedPojoEndpoints);
} else {
    for (ServerApplicationConfig config : serverApplicationConfigs) {
        Set<ServerEndpointConfig> configFilteredEndpoints = config.getEndpointConfigs(scannedEndpointClazzes);
        if (configFilteredEndpoints != null) {
            filteredEndpointConfigs.addAll(configFilteredEndpoints);
        }
        Set<Class<?>> configFilteredPojos = config.getAnnotatedEndpointClasses(scannedPojoEndpoints);
        if (configFilteredPojos != null) {
            filteredPojoEndpoints.addAll(configFilteredPojos);
        }
    }
}
```

`init()` 除了把 `WsServerContainer` 挂到 `ServletContext` 属性上，还做了两件事：由 SCI 机制触发时注册 `WsContextListener`；而 `WsServerContainer` 的构造函数里**动态注册了那个 `WsFilter`**，映射到 `/*` 且 `asyncSupported=true`。

```java
FilterRegistration.Dynamic fr = servletContext.addFilter("Tomcat WebSocket (JSR356) Filter", new WsFilter());
if (fr != null) {
    fr.setAsyncSupported(true);
    EnumSet<DispatcherType> types = EnumSet.of(DispatcherType.REQUEST, DispatcherType.FORWARD);
    fr.addMappingForUrlPatterns(types, true, "/*");
}
```

这解释了为什么应用 `web.xml` 里没有配任何过滤器，WebSocket 握手却能被接管。

## The handshake chain

### WsFilter: the gate

`WsFilter` 是握手的第一道闸门。它先做两次快速放行——容器没有注册端点、或请求根本不是 WebSocket 升级请求，都直接 `chain.doFilter()`：

```java
@Override
public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
        throws IOException, ServletException {

    // This filter only needs to handle WebSocket upgrade requests
    if (!sc.areEndpointsRegistered() || !UpgradeUtil.isWebSocketUpgradeRequest(request, response)) {
        chain.doFilter(request, response);
        return;
    }
    // ...拼出 path = servletPath + pathInfo，再 sc.findMapping(path)
```

拼出路径后 `findMapping()` 查端点映射；查不到同样放行——**让应用自己处理（比如 redirect / forward），而不是直接 404**：

```java
WsMappingResult mappingResult = sc.findMapping(path);

if (mappingResult == null) {
    // No endpoint registered for the requested path. Let the
    // application handle it (it might redirect or forward for example)
    chain.doFilter(request, response);
    return;
}

UpgradeUtil.doUpgrade(sc, req, resp, mappingResult.config(), mappingResult.pathParams());
```

### UpgradeUtil: validate then upgrade

`UpgradeUtil.doUpgrade()` 完成握手响应：校验 `Sec-WebSocket-Key`、处理 `Origin` 与扩展协商、让 `Configurator.modifyHandshake()` 最后一次改响应头，然后才调用 `req.upgrade(...)`：

```java
WsHandshakeResponse wsResponse = new WsHandshakeResponse();
sec.getConfigurator().modifyHandshake(perSessionServerEndpointConfig, wsRequest, wsResponse);
wsRequest.finished();

// Add any additional headers
for (Entry<String,List<String>> entry : wsResponse.getHeaders().entrySet()) {
    for (String headerValue : entry.getValue()) {
        resp.addHeader(entry.getKey(), headerValue);
    }
}

WsHttpUpgradeHandler wsHandler = req.upgrade(WsHttpUpgradeHandler.class);
wsHandler.preInit(perSessionServerEndpointConfig, sc, wsRequest, negotiatedExtensionsPhase2, subProtocol,
        transformation, pathParams, req.isSecure());
```

调用顺序很关键：`upgrade()` 在前、`preInit()` 在后。因为 `upgrade()` 会立刻把 `UpgradeToken` 交给协议层，但 handler 此时还没拿到端点配置；`preInit()` 把握手结果填进去，真正的初始化要等到协议层回调 `init(WebConnection)`。

### Request.upgrade: where the token is born

`org.apache.catalina.connector.Request` 实现 `HttpServletRequest.upgrade()`，这里生成 `UpgradeToken` 并发出 `ActionCode.UPGRADE`：

```java
@SuppressWarnings("unchecked")
@Override
public <T extends HttpUpgradeHandler> T upgrade(Class<T> httpUpgradeHandlerClass)
        throws IOException, ServletException {
    if (upgradeRequested) {
        throw new IllegalStateException(sm.getString("coyoteRequest.upgradeAfterUpgrade"));
    }
    // ...异步 completing / dispatching / error、响应已提交时一律拒绝

    T handler;
    InstanceManager instanceManager = null;
    try {
        // Do not go through the instance manager for internal Tomcat classes since they don't
        // need injection
        if (InternalHttpUpgradeHandler.class.isAssignableFrom(httpUpgradeHandlerClass)) {
            handler = httpUpgradeHandlerClass.getConstructor().newInstance();
        } else {
            instanceManager = getContext().getInstanceManager();
            handler = (T) instanceManager.newInstance(httpUpgradeHandlerClass);
        }
    } catch (ReflectiveOperationException | NamingException | IllegalArgumentException | SecurityException e) {
        throw new ServletException(e);
    }
    try {
        UpgradeToken upgradeToken = new UpgradeToken(handler, getContext(), instanceManager,
                getUpgradeProtocolName(httpUpgradeHandlerClass));
        // This will fail if the protocol does not support HTTP upgrade
        coyoteRequest.action(ActionCode.UPGRADE, upgradeToken);
    } catch (Throwable t) {
        ExceptionUtils.handleThrowable(t);
        destroyUpgradeHandler(instanceManager, handler);
        throw t;
    }
    upgradeRequested = true;

    // Output required by RFC2616. Protocol specific headers should have
    // already been set.
    response.setStatus(HttpServletResponse.SC_SWITCHING_PROTOCOLS);

    return handler;
}
```

注意 `InternalHttpUpgradeHandler` 的分支：这类 Tomcat 内部 handler 绕过 `InstanceManager`，不做依赖注入——WebSocket 走的正是这条。另两个约束也值得记：**一次请求只能 upgrade 一次**；**异步 `complete()`/`dispatch()` 之后不能再 upgrade**（注释明确说 upgrade 会终结异步处理）。

`UpgradeToken` 在 11 里是 record，四个分量分别是 handler、绑定 webapp classloader 的 `ContextBind`、实例管理器、以及协议名：

```java
public record UpgradeToken(HttpUpgradeHandler httpUpgradeHandler, ContextBind contextBind,
        InstanceManager instanceManager, String protocol) {
```

## Replacing the processor

握手动作传到 `Http11Processor` 后只是「记账」：把 token 存下来、禁掉后续 HTTP 输出；真正的替换发生在 `AbstractProtocol` 里。

```java
@Override
protected final void doHttpUpgrade(UpgradeToken upgradeToken) {
    this.upgradeToken = upgradeToken;
    // Stop further HTTP output
    outputBuffer.responseFinished = true;
}
```

`Http11Processor.service()` 的收尾看到 `isUpgrade()` 就返回 `SocketState.UPGRADING`，于是 `AbstractProcessorLight.process()` 之后不再走 `service()`，改走 `dispatch(status)`。而 `AbstractProtocol$ConnectionHandler` 收到 `UPGRADING` 后做四件事：把未读字节退还给 wrapper（升级后的 processor 要接着处理）、释放并置空旧的 Http11 processor、创建升级 processor、回调 `handler.init(WebConnection)`。

```java
SocketState state;
do {
    state = processor.process(wrapper, status);

    if (state == SocketState.UPGRADING) {
        // Get the HTTP upgrade handler
        UpgradeToken upgradeToken = processor.getUpgradeToken();
        // Restore leftover input to the wrapper so the upgrade
        // processor can process it.
        ByteBuffer leftOverInput = processor.getLeftoverInput();
        wrapper.unRead(leftOverInput);
        if (upgradeToken == null) {
            // Assume direct HTTP/2 connection
            UpgradeProtocol upgradeProtocol = getProtocol().getUpgradeProtocol("h2c");
            if (upgradeProtocol != null) {
                // Release the Http11 processor to be re-used
                release(processor);
                // Make sure the released processor is not used or released again if the next step fails
                processor = null;
                // Create the upgrade processor
                processor = upgradeProtocol.getProcessor(wrapper, getProtocol().getAdapter());
            } else {
                // Exit loop and trigger appropriate clean-up
                state = SocketState.CLOSED;
            }
        } else {
            HttpUpgradeHandler httpUpgradeHandler = upgradeToken.httpUpgradeHandler();
            // Release the Http11 processor to be re-used
            release(processor);
            /*
             * The released processor no longer references the upgrade token. Make sure it is not used
             * or released again and that the handler is cleaned up if the next step fails.
             */
            processor = null;
            pendingUpgradeToken = upgradeToken;
            // Create the upgrade processor
            processor = getProtocol().createUpgradeProcessor(wrapper, upgradeToken);
            // The upgrade processor now owns the upgrade token
            pendingUpgradeToken = null;
            // Initialise the upgrade handler (which may trigger
            // some IO using the new protocol which is why the lines
            // above are necessary)
            if (upgradeToken.instanceManager() == null) {
                httpUpgradeHandler.init((WebConnection) processor);
            } else {
                ClassLoader oldCL = upgradeToken.contextBind().bind(null);
                try {
                    httpUpgradeHandler.init((WebConnection) processor);
                } finally {
                    upgradeToken.contextBind().unbind(oldCL);
                }
            }
            if (httpUpgradeHandler instanceof InternalHttpUpgradeHandler) {
                if (((InternalHttpUpgradeHandler) httpUpgradeHandler).hasAsyncIO()) {
                    // The handler will initiate all further I/O
                    state = SocketState.ASYNC_IO;
                }
            }
        }
    }
} while (state == SocketState.UPGRADING);
```

这一段顺带回答了「HTTP/2 在 Tomcat 里是什么」：`upgradeToken == null` 的分支就是 h2c——它拿的是 `UpgradeProtocol` 实现，而不是一个 `HttpUpgradeHandler`；两条路在 [HTTP2](/docs/CS/Framework/Tomcat/HTTP2.md) 里才分开讲。

<div style="text-align: center;">

![WebSocket 的握手与升级](./img/tomcat-websocket.svg)

</div>

<p style="text-align: center;">
图 1. WebSocket 的握手与升级：回 `101` 之后 processor 被换掉，后续帧不再经过容器。
</p>

图读法：四段是一条连接的时间顺序——①② 是握手，③ 是握手之后才创建的对象，④ 是之后的流量去向。

> [!TIP]
> 换的是 processor，不是连接：socket 还是那条，所以超时与断连语义由升级后的协议自己接管（`UpgradeProcessorInternal` 会把 wrapper 的读写超时设成 `INFINITE_TIMEOUT`）。

## The two processor routes

`createUpgradeProcessor()` 按 handler 类型二选一，判据只有一条：

```java
protected Processor createUpgradeProcessor(SocketWrapperBase<?> socket, UpgradeToken upgradeToken) {
    HttpUpgradeHandler httpUpgradeHandler = upgradeToken.httpUpgradeHandler();
    if (httpUpgradeHandler instanceof InternalHttpUpgradeHandler) {
        return new UpgradeProcessorInternal(socket, upgradeToken, getUpgradeGroupInfo(upgradeToken.protocol()));
    } else {
        return new UpgradeProcessorExternal(socket, upgradeToken, getUpgradeGroupInfo(upgradeToken.protocol()));
    }
}
```

| | `UpgradeProcessorInternal` | `UpgradeProcessorExternal` |
| :-- | :-- | :-- |
| 服务对象 | Tomcat 内置的 `InternalHttpUpgradeHandler` | 用户代码直接读写 socket 的 handler |
| 驱动方式 | `upgradeDispatch(SocketEvent)` 走事件状态机 | 应用通过 `ServletInputStream`/`OutputStream` 拉取 |
| I/O 层 | 直接拿 `SocketWrapperBase`，绕过 Servlet API | 只暴露 Servlet 流，不碰 coyote 内部 |
| 典型使用者 | WebSocket（`WsHttpUpgradeHandler`）、HTTP/2 | 自定义 upgrade 协议 |

`InternalHttpUpgradeHandler` 是 Tomcat 对规范接口的私有扩展，多出来的正是「能直接碰 I/O 层」的那几个方法：

```java
public interface InternalHttpUpgradeHandler extends HttpUpgradeHandler {

    SocketState upgradeDispatch(SocketEvent status);

    void timeoutAsync(long now);

    void setSocketWrapper(SocketWrapperBase<?> wrapper);

    void setSslSupport(SSLSupport sslSupport);

    void pause();

    default boolean hasAsyncIO() {
        return false;
    }

    default UpgradeInfo getUpgradeInfo() {
        return null;
    }
}
```

公共基类 `UpgradeProcessorBase extends AbstractProcessorLight implements WebConnection` 只剩「这是升级 processor」这一身份：`isUpgrade()` 恒 `true`、`getRequest()`/`service()`/`getLeftoverInput()` 全是 NO-OP、`recycle()` 也不回收对象——升级 processor 不进对象池，连接关闭时走 `close()` 清理。

```java
public abstract class UpgradeProcessorBase extends AbstractProcessorLight implements WebConnection {

    protected static final int INFINITE_TIMEOUT = -1;

    private final UpgradeToken upgradeToken;

    public UpgradeProcessorBase(UpgradeToken upgradeToken) {
        this.upgradeToken = upgradeToken;
    }

    @Override
    public final boolean isUpgrade() {
        return true;
    }

    @Override
    public UpgradeToken getUpgradeToken() {
        return upgradeToken;
    }
}
```

`UpgradeProcessorInternal` 的构造函数把超时决定权整个交给升级协议，并把 wrapper 注入 handler：

```java
public UpgradeProcessorInternal(SocketWrapperBase<?> wrapper, UpgradeToken upgradeToken,
        UpgradeGroupInfo upgradeGroupInfo) {
    super(upgradeToken);
    this.internalHttpUpgradeHandler = (InternalHttpUpgradeHandler) upgradeToken.httpUpgradeHandler();
    /*
     * Leave timeouts in the hands of the upgraded protocol.
     */
    wrapper.setReadTimeout(INFINITE_TIMEOUT);
    wrapper.setWriteTimeout(INFINITE_TIMEOUT);

    internalHttpUpgradeHandler.setSocketWrapper(wrapper);

    // HTTP/2 uses RequestInfo objects so does not provide upgradeInfo
    UpgradeInfo upgradeInfo = internalHttpUpgradeHandler.getUpgradeInfo();
    if (upgradeInfo != null && upgradeGroupInfo != null) {
        upgradeInfo.setGroupInfo(upgradeGroupInfo);
    }
}
```

它的 `dispatch()` 只有一行——把事件转交给 handler：`return internalHttpUpgradeHandler.upgradeDispatch(status);`。

## From WebConnection to Endpoint

`WsHttpUpgradeHandler.init(WebConnection)` 是 WebSocket 真正「活过来」的地方。方法开头先断言 `preInit()` 已经跑过，然后从握手请求里取出 HttpSession id：

```java
@Override
public void init(WebConnection connection) {
    this.connection = connection;
    if (serverEndpointConfig == null) {
        throw new IllegalStateException(sm.getString("wsHttpUpgradeHandler.noPreInit"));
    }

    String httpSessionId = null;
    Object session = handshakeRequest.getHttpSession();
    if (session != null) {
        httpSessionId = ((HttpSession) session).getId();
    }
```

接着切换 TCCL 到 webapp 的类加载器再创建对象——`WsSession`、`WsFrameServer`、`WsRemoteEndpointImplServer` 都必须用应用侧的 classloader，否则端点里自定义的 encoder/decoder 不会被找到：

```java
Thread currentThread = Thread.currentThread();
ClassLoader cl = currentThread.getContextClassLoader();
currentThread.setContextClassLoader(applicationClassLoader);
try {
    wsRemoteEndpointServer =
            new WsRemoteEndpointImplServer(socketWrapper, upgradeInfo, webSocketContainer, connection);
    wsSession = new WsSession(wsRemoteEndpointServer, webSocketContainer, handshakeRequest.getRequestURI(),
            handshakeRequest.getParameterMap(), handshakeRequest.getQueryString(),
            handshakeRequest.getUserPrincipal(), httpSessionId, negotiatedExtensions, subProtocol,
            pathParameters, secure, serverEndpointConfig);
    ep = wsSession.getLocal();
    wsFrame = new WsFrameServer(socketWrapper, upgradeInfo, wsSession, transformation, applicationClassLoader);
    // WsFrame adds the necessary final transformations. Copy the
    // completed transformation chain to the remote end point.
    wsRemoteEndpointServer.setTransformation(wsFrame.getTransformation());
    // Register before onOpen so that Session.getOpenSessions() includes this session
    webSocketContainer.registerSession(serverEndpointConfig.getPath(), wsSession);
    try {
        ep.onOpen(wsSession, serverEndpointConfig);
    } catch (Throwable t) {
        // ...onError + 以 CLOSED_ABNORMALLY 关闭会话
    }
    webSocketContainer.registerAuthenticatedSession(wsSession, session);
} finally {
    currentThread.setContextClassLoader(cl);
}
```

有一点容易被忽略：`applicationClassLoader` 是在**构造函数**里抓的 TCCL，而 handler 是在 `Request.upgrade()` 里通过 `getConstructor().newInstance()` 创建的——那时线程上下文正是 webapp classloader，所以这个值天然就是对的。

### Frame and I/O decoupling

升级之后，每个 `SocketEvent` 都由 `upgradeDispatch()` 翻译给 WebSocket 状态机。读事件进帧解析器，写事件推进发送缓冲，停机事件发 `GOING_AWAY` 关闭帧：

```java
@Override
public SocketState upgradeDispatch(SocketEvent status) {
    switch (status) {
        case OPEN_READ:
            try {
                return wsFrame.notifyDataAvailable();
            } catch (WsIOException ws) {
                close(ws.getCloseReason());
            } catch (IOException ioe) {
                onError(ioe);
                close(new CloseReason(CloseCodes.CLOSED_ABNORMALLY, ioe.getMessage()));
            }
            return SocketState.CLOSED;
        case OPEN_WRITE:
            wsRemoteEndpointServer.onWritePossible(false);
            break;
        case STOP:
            // ...关闭会话，关闭码 GOING_AWAY
            break;
        case ERROR:
            // Need to clear any in-progress writes before trying to send a close frame
            wsRemoteEndpointServer.clearHandler(socketWrapper.getError(), false);
            //$FALL-THROUGH$
        case DISCONNECT:
        case TIMEOUT:
        case CONNECT_FAIL:
            return SocketState.CLOSED;
    }

    /*
     * If a CLOSE frame has been received then wsFrame will be closed but need to keep the connection open until the
     * CLOSE frame has been sent. Hence, use the wsSession.isClosed() rather than wsFrame.isOpen() here.
     */
    if (wsSession.isClosed()) {
        return SocketState.CLOSED;
    } else {
        return SocketState.UPGRADED;
    }
}
```

这段注释解释了为什么关闭判定用的是 `wsSession.isClosed()` 而不是 `wsFrame.isOpen()`：收到 CLOSE 帧到发出 CLOSE 帧之间有一段时间窗口，帧解析器已经关了但连接还得留着。

三条 I/O 解耦的后果值得单独记：

1. **不再经过 Servlet 容器**。没有 Filter、没有 Servlet、没有 `FilterChain`——`WsFilter` 只在握手时出现一次，之后帧直接进 `WsFrameServer`。
2. **不关心底层 I/O 模型**。`WsHttpUpgradeHandler` 只持有 `SocketWrapperBase`，NIO / NIO2 的差异被 coyote 吃掉；它连 TLS 信息都不读——`setSslSupport()` 是空的 NO-OP，注释写明 "WebSocket has no requirement to access the TLS information associated with the underlying connection"。
3. **连接与 Endpoint 一一对应**。每个连接一个 `WsSession`、一个 `Endpoint` 实例（`ep = wsSession.getLocal()`）、一个 `WsFrameServer`，都在 `init()` 里创建，连接关闭时由 `destroy()` 收尾。

> [!WARNING]
>
> 旧版笔记里的 `HttpProtocolHandler` 与 `UpgradeProtocolHandler` **在 11 源码里都不存在**（catalina / coyote / websocket 三个模块零命中）。真实的抽象是接口 `org.apache.coyote.UpgradeProtocol`（HTTP/2 就是它的一个实现，见 [HTTP2](/docs/CS/Framework/Tomcat/HTTP2.md)）与 `AbstractProtocol` 这一对，协议查找走 `getUpgradeProtocol(name)` 查表，不存在「替换 ProtocolHandler」这种动作。被替换的是 **Processor**，触发动作是 `ActionCode.UPGRADE`。

## Version corrections

按 11.0.x 源码，几处和 9.0/10.1 时代资料的差异（详情见 [Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md)）：

| 旧写法 | 11 的现实 |
| :-- | :-- |
| `upgradeToken.getHttpUpgradeHandler()` | `UpgradeToken` 改为 record，访问器是 `httpUpgradeHandler()`；`getHttpUpgradeHandler()` 等方法仍在，但 coyote 内部已改用 record 访问器 |
| SCI 只按 `@HandlesTypes` 扫描 | 增加 `isExported(clazz)`（JPMS）与 `jakarta.websocket.*` 包过滤 |
| `WsFilter` 由应用配置 | `WsServerContainer` 构造函数里动态注册，映射 `/*` |
| 「替换 ProtocolHandler」 | 替换 Processor；协议查找走 `UpgradeProtocol` 接口 |

## Common Pitfalls

- **注解端点要求 `metadata-complete="false"`**：`WsSci` 靠扫描注解发现端点，`web.xml` 声明了 `metadata-complete="true"` 时整片端点不会被注册
- **`maxTextMessageBufferSize` 默认 8192**：超长消息不会截断，而是以 `1009`（message too big）关闭连接，前端看到的是「莫名断开」
- **`jakarta.websocket.Session` 不是线程安全的**：`@OnMessage` 可能被多个线程并发调用，需要自己串行化（`getBasicRemote()` 的写操作也要同步）
- **反向代理必须转发 `Upgrade` / `Connection`**：nginx 要 `proxy_http_version 1.1` 加两个 `proxy_set_header`，否则握手停在 101 之前，表现为「连接一直 pending」
- **握手成功之后的超时归容器管**：`connectionTimeout` 不再适用于这条连接，读空闲由 `maxIdleTimeout`（端点/容器级）决定

## Links

- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)
- [Connector](/docs/CS/Framework/Tomcat/Connector.md)
- [HTTP2](/docs/CS/Framework/Tomcat/HTTP2.md)
- [Deployment](/docs/CS/Framework/Tomcat/Deployment.md)
- [Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md)
- [Jetty WebSocket](/docs/CS/Framework/Jetty/WebSocket.md)

## References

1. [Jakarta WebSocket 2.2 Specification](https://jakarta.ee/specifications/websocket/2.2/)
2. [Tomcat 11.0 WebSocket API Documentation](https://tomcat.apache.org/tomcat-11.0-doc/websocketapi/index.html)
3. [RFC 6455: The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455)
4. [Apache Tomcat 11.0.x source: WsSci](https://github.com/apache/tomcat/blob/11.0.x/java/org/apache/tomcat/websocket/server/WsSci.java)
5. [Apache Tomcat 11.0.x source: WsHttpUpgradeHandler](https://github.com/apache/tomcat/blob/11.0.x/java/org/apache/tomcat/websocket/server/WsHttpUpgradeHandler.java)
6. [Apache Tomcat 11.0.x source: UpgradeProcessorInternal](https://github.com/apache/tomcat/blob/11.0.x/java/org/apache/coyote/http11/upgrade/UpgradeProcessorInternal.java)
