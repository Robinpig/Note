## Introduction

**`java.net.http`** 是 JDK 11 正式引入的标准 HTTP 客户端（[JEP 321](https://openjdk.org/jeps/321)），模块名 `java.net.http`，核心类型是 `HttpClient`、`HttpRequest`、`HttpResponse` 与 `WebSocket`。它替代的是 JDK 8 时代老旧的 `HttpURLConnection`：原生支持 HTTP/2、异步请求、连接池、响应式 body 与 WebSocket，API 面向不可变构建器设计。

它刻意只做「现代 HTTP 客户端的最小充分集」：没有浏览器式缓存、cookie 持久化管理、拦截器链或自动重试编排；这些由上层框架（Spring `RestClient`/`WebClient`、OkHttp、Apache HttpClient、判断业务是否适合）补。标准库自带的价值是**零依赖、协议栈完整、与 JDK TLS/HTTP/2 实现一致**，适合基础设施代码、SDK、CLI 与轻量服务调用。

本页只讲 API 契约与使用边界；`jdk.internal.net.http` 的内部机制（`MultiExchange` 的重试/重定向循环、单 selector 线程模型、HTTP/1.1 连接池、HTTP/2 流准入与收发窗口）见 [HttpClient 实现层](/docs/CS/Java/JDK/IO/HttpClient.md)。

<div style="text-align: center;">

![HttpClient 结构：不可变请求/响应 + 可复用客户端 + 连接池与 HTTP/2 多路复用](./img/httpclient-flow-sketch.svg)

<p style="text-align: center;">图 1. HttpClient 结构：不可变请求/响应 + 可复用客户端 + 连接池与 HTTP/2 多路复用：一次 send/sendAsync 经过连接选择、请求发送、body handler 组装，最终回到响应。</p>

</div>

## Core Types

| 类型 | 角色 | 线程安全 / 可变性 |
| :-- | :-- | :-- |
| `HttpClient` | 连接池、TLS/代理/认证/执行器配置的持有者 | 线程安全、不可变（构建后配置不变）；JDK 21 起 `AutoCloseable` |
| `HttpRequest` | URI、方法、请求头、body publisher、超时 | 不可变、可复用；`HttpRequest.Builder` 非线程安全 |
| `HttpResponse<T>` | 状态码、版本、响应头、已处理的 body | 不可变；body 类型由 `BodyHandler<T>` 决定 |
| `HttpRequest.BodyPublisher` | 请求体的字节流抽象 | 消费一次；常用 `BodyPublishers.ofString/ofByteArray/ofFile/fromPublisher` |
| `HttpResponse.BodyHandler<T>` | 决定响应体如何聚合 | 每个请求传入；常用 `BodyHandlers.ofString/ofByteArray/ofFile/ofInputStream/discarding` |
| `WebSocket` | 双向 WebSocket 连接 | 不保证线程安全；`Listener` 回调在客户端内部线程 |

## Client Defaults and Lifecycle

`HttpClient.newHttpClient()` 等价于 `newBuilder().build()`，默认值（来自 `HttpClient` javadoc 与 `HttpClientImpl`）：

- **协议**：优先 `HTTP_2`，对不支持 HTTP/2 的服务端自动回落到 HTTP/1.1；可通过 `version(Version.HTTP_1_1)` 固定。
- **重定向**：默认 `Redirect.NEVER`，需要跟随就显式设置（`NORMAL` 跟随除「HTTPS → HTTP」降级外的重定向；`ALWAYS` 全部跟随）。
- **代理与 TLS**：`ProxySelector.getDefault()` 与 `SSLContext.getDefault()`；`ProxySelector.of(...)` 可指定 HTTP 代理，内置 `HttpClient.Builder.NO_PROXY` 表示直连。
- **超时**：客户端只设置 `connectTimeout(Duration)`（默认 `Optional.empty()`，即无限等待连接）；请求级超时用 `HttpRequest.Builder.timeout(Duration)`（默认无限）。**两个默认都是无超时**，生产代码必须显式设置。
- **执行器**：不设置时 `executor()` 返回 `Optional.empty()`，内部用 `Executors.newCachedThreadPool` 起 daemon 工作线程（名字 `HttpClient-<id>-Worker-<n>`），外加每个客户端一条 `HttpClient-<id>-SelectorManager` 线程做非阻塞 IO 多路复用；`send()` 在调用线程上内联推进交换，`sendAsync()` 才异步投递。传入自己的线程池时，客户端不会在 `close()` 里替你 shutdown 该线程池（调用方负责）。
- **Cookie / 认证**：默认无 CookieHandler、无 Authenticator；需要时通过 `cookieHandler(CookieHandler)`、`authenticator(Authenticator)` 配置。

`HttpClient` 创建成本不低：每个客户端自带连接池与选择器线程（JDK 21 之前没有公开 `close()`，泄漏客户端会泄漏线程）。**一个进程或一个下游服务复用一个客户端**，不要每次请求 `newHttpClient()`。JDK 21 起 `HttpClient` 实现 `AutoCloseable`：

```java
try (HttpClient client = HttpClient.newBuilder()
        .connectTimeout(Duration.ofSeconds(3))
        .followRedirects(HttpClient.Redirect.NORMAL)
        .version(HttpClient.Version.HTTP_2)
        .build()) {
    // 复用 client 发多个请求
}
```

`close()` 等价于 `shutdown()` 后等待所有已提交请求完成；`shutdownNow()` 会尝试强制取消在途请求，二者都自 JDK 21 起可用。

## Sending Requests

### Synchronous and Asynchronous

```java
HttpRequest req = HttpRequest.newBuilder(URI.create("https://example.com/api/items"))
        .timeout(Duration.ofSeconds(5))
        .header("Accept", "application/json")
        .header("Content-Type", "application/json")
        .POST(HttpRequest.BodyPublishers.ofString("{\"id\":42}", StandardCharsets.UTF_8))
        .build();

// 同步：抛 IOException / InterruptedException
HttpResponse<String> res = client.send(req, HttpResponse.BodyHandlers.ofString(StandardCharsets.UTF_8));
if (res.statusCode() == 200) {
    System.out.println(res.body());
}

// 异步：完成异常包装为 CompletionException；可指定 executor
CompletableFuture<HttpResponse<byte[]>> future =
        client.sendAsync(req, HttpResponse.BodyHandlers.ofByteArray());
```

`send` 在调用线程阻塞；`sendAsync` 立即返回 `CompletableFuture`，body 读取与聚合在客户端内部执行器/自定义执行器上进行。**不要在 `sendAsync` 的返回 Future 上无界阻塞**，也不要把慢回调塞进客户端内部线程（`thenApply` 默认执行在完成线程上，必要时用 `thenApplyAsync(..., myExecutor)`）。

### Methods、Headers and Body

- 默认方法是 `GET`；`POST` / `PUT` / `DELETE` / `HEAD` / `PATCH` 与自定义 `method(name, publisher)` 都有；带 body 的方法必须传 `BodyPublisher`。
- `header(name, value)` **追加**同名头，`setHeader(name, value)` **替换**；`headers(name, value...)` 批量追加；`Host`、`Connection`、`Content-Length`、`Expect`、`Upgrade` 属于受限头，`header` 会抛 `IllegalArgumentException`。确有需要时用 `-Djdk.httpclient.allowRestrictedHeaders=host,connection` 放开指定头（高风险，通常不应在业务代码里用）。
- `expectContinue(true)` 发送 `Expect: 100-continue`，适合发送大 body 前先让服务端确认；`timeout` 是**整个请求**（含连接、发送、响应与 body 读取）的超时，不是空闲超时。
- `BodyPublishers.ofString` 默认 UTF-8，可显式传 `Charset`；`ofFile` 流式读文件；`ofInputStream` 延迟提供流；`fromPublisher(Flow.Publisher<ByteBuffer>)` 接入响应式 body，`concat(...)` 拼接多个 publisher。

### Body Handlers

- `BodyHandlers.ofString(Charset)` / `ofByteArray()`：全量读入内存，只适合小响应；`ofString()` 无参版本按 `Content-Type` 的 charset 解析，缺省按 UTF-8 处理由实现决定，**明确传 `StandardCharsets.UTF_8` 最稳**。
- `BodyHandlers.ofFile(path)`：流式落盘（默认 `CREATE/WRITE`）；`ofFileDownload(dir, option...)` 按 `Content-Disposition` 生成文件名，适合下载。
- `BodyHandlers.ofInputStream()`：返回未消费的流，调用方**必须关闭**，并注意连接池：不读完/不关闭会占住连接；流应在同一线程或尽快消费。
- `BodyHandlers.discarding()`：丢弃 body，只取状态码/头，适合 `HEAD` 或不需要响应体的场景。
- `BodyHandlers.ofLines()`：按行流式读取（`Stream<String>`），需要及时关闭流以归还连接。
- JDK 25 新增 `BodyHandlers.limiting(handler, maxBytes)` / `BodySubscribers.limiting(...)`：给下游 body handler 加字节上限，超限时以 `IOException` 结束并取消上游，适合防御不可信响应把内存打满；`HttpResponse.connectionLabel()` 可取实现相关的连接标识，便于排障（不保证跨实现稳定）。

## HTTP/2, Pooling and Timeouts

- 同一客户端对同一目标（scheme + host + port）只维护一条 HTTP/2 连接，请求以流多路复用在其上；单连接并发流上限由**服务端** SETTINGS 的 `MAX_CONCURRENT_STREAMS` 决定，超过时 JDK 25 源码直接以 `IOException: too many concurrent streams` 让该请求失败，不会另开连接或排队（机制见 [HttpClient 实现层](/docs/CS/Java/JDK/IO/HttpClient.md)）；`jdk.httpclient.maxstreams`（默认 100）约定的是服务端 push 流的上限。
- HTTP/1.1 keep-alive 连接默认空闲超时 `jdk.httpclient.keepalive.timeout=30` 秒；HTTP/2 空闲超时默认跟随它，可用 `jdk.httpclient.keepalive.timeout.h2` 单独设。
- 连接池默认无上限（`jdk.httpclient.connectionPoolSize=0`）；高并发多目标调用要配 `connectionPoolSize`、`jdk.httpclient.windowsize`、`jdk.httpclient.connectionWindowSize` 等参数，避免单连接流控窗口成为瓶颈。
- 重定向由客户端内部处理，上限 `jdk.httpclient.redirects.retrylimit=5`；连接失败也有内置重试：只针对失效连接（`ConnectionExpiredException`）与 `ConnectException`（`jdk.httpclient.disableRetryConnect` 默认 false，即开启），且每个失败最多重试一次；幂等只认 **GET / HEAD**——POST / PUT / DELETE 默认不自动重试，需 `-Djdk.httpclient.enableAllMethodRetry=true` 放开。**这不能代替业务层幂等设计**。
- 请求超时触发 `HttpTimeoutException`；连接阶段专门超时是 `HttpConnectTimeoutException`（`HttpTimeoutException` 子类）；`IOException` 包装连接重置、DNS、TLS 等失败。

## Proxies, Authentication and TLS

- **代理**：默认使用 `ProxySelector.getDefault()`（会读 `http.proxyHost` / `https.proxyHost` 等系统属性）；显式传入 `ProxySelector.of(new InetSocketAddress("proxy", 8080))` 或 `HttpClient.Builder.NO_PROXY`。
- **认证**：`Authenticator` 处理 `401` / 代理 `407` 挑战，JDK 内置 `HttpClient` 的 `AuthenticationFilter` 实现的是 **HTTP Basic**（不实现 Digest/NTLM）；Bearer token 直接 `header("Authorization", "Bearer " + token)`，不要把 token 放进 URL。
- **TLS**：默认 `SSLContext.getDefault()`，走 [Security](/docs/CS/Java/JDK/Basic/Security.md) 的默认信任库与主机名校验。主机名验证默认开启；`jdk.internal.httpclient.disableHostnameVerification=true` 是内部调优开关，**生产禁用**。需要自定义信任库/客户端证书时自定义 `SSLContext` 传入 `sslContext(...)`。
- **重定向时的敏感头**：跨域重定向时客户端会剔除 `Authorization` / `Cookie` / `Origin` / `Referer` / `Host` 等头，避免凭据泄露到新域；依赖这个行为不等于可以放松同源校验。

## WebSocket

```java
WebSocket.Listener listener = new WebSocket.Listener() {
    @Override
    public void onOpen(WebSocket ws) {
        ws.request(1);                       // 初始请求 1 条
    }
    @Override
    public CompletionStage<?> onText(WebSocket ws, CharSequence data, boolean last) {
        // 处理文本片段；last=true 表示一条消息结束
        ws.request(1);                       // 消费后继续请求下一条，否则不再回调
        return null;
    }
    @Override
    public void onError(WebSocket ws, Throwable error) { }
};

CompletableFuture<WebSocket> wsFuture = client.newWebSocketBuilder()
        .buildAsync(URI.create("wss://example.com/ws"), listener);
```

- `Listener` 回调默认带有背压：每次 `request(1)` 才允许推送一条消息/片段；**忘记 `request` 会导致连接不再收到消息**，但也不要无界 `request(Long.MAX_VALUE)` 把内存打满。
- `sendText` / `sendBinary` / `sendPing` / `sendClose` 返回 `CompletableFuture`；发送前检查连接状态（`isInputClosed`/`isOutputClosed`），并发发送需串行化或排队。
- WebSocket 必须用 `wss://` 或 `ws://`；`HttpClient` 的代理/TLS/认证配置会自动用于 WebSocket 握手。

## Common Pitfalls

- **每次请求新建 `HttpClient`**：创建连接池与线程，高并发下线程与连接泄漏；复用单例，JDK 21+ 在应用关闭时 `close()`。
- **忘记设置超时**：默认 connect/request 都是无限等待，下游的不响应会拖挂业务线程；`connectTimeout` + 每请求 `timeout` 都要设。
- **不读/不关闭响应流**：`BodyHandlers.ofInputStream()` / `ofLines()` 不消费或不关闭会占住连接，连接池看似泄漏；优先用聚合 handler 或在 finally 关闭。
- **POST 被重定向成 GET**：301/302 对 POST 会改为 GET（RFC 7231），307/308 保持方法与 body；依赖 POST 的接口要么服务端用 307/308，要么关闭自动重定向并自己处理。
- **把异步回调写成阻塞**：`sendAsync` 的默认完成线程是客户端内部线程/公共池，回调里 `sleep`、同步 RPC 会拖慢同客户端所有请求；耗时操作切到自己的执行器。
- **依赖内部系统属性**：`jdk.httpclient.*` 参数与内部主机名校验开关不是稳定 API，升级或换实现可能失效；需要调优时在启动脚本记录版本与依据。
- **头名大小写 / 多值**：`HttpHeaders` 头名大小写不敏感、值保留多值；`header` 追加而 `setHeader` 替换，鉴权头重复发送常是误用 `header` 叠加导致。
- **关闭客户端时仍有请求**：`close()` 会等待在途请求完成，可能卡住；停止接受新请求用 `shutdown()`，必要时 `shutdownNow()`，并给业务层留超时。

## Version Baseline

| 版本 | 变化 |
| :-- | :-- |
| JDK 11 | `java.net.http` 正式进入 JDK（JEP 321），提供 HTTP/1.1、HTTP/2、WebSocket 与同步/异步 API |
| JDK 16 | `HttpRequest.newBuilder(HttpRequest, BiPredicate)` 支持按头过滤复制请求；`BodyPublishers.concat(...)` 拼接多个请求体 publisher |
| JDK 18 | `HttpRequest.Builder.HEAD()` 便利方法 |
| JDK 21 | `HttpClient` 实现 `AutoCloseable`，新增 `shutdown()` / `shutdownNow()` / `awaitTermination()` / `isTerminated()` / `close()`，客户端生命周期可显式管理 |
| JDK 25 | 新增 `HttpResponse.connectionLabel()` 与 `BodyHandlers.limiting` / `BodySubscribers.limiting`；默认仍为 `HTTP_2` 偏好、`Redirect.NEVER`、无默认超时，TLS 走 JDK 默认信任库与主机名校验 |

## Links

- [Security](/docs/CS/Java/JDK/Basic/Security.md) — TLS 默认值、信任库与主机名验证
- [Process](/docs/CS/Java/JDK/Basic/Process.md) — 子进程调用与超时/管道对照
- [HttpClient 实现层](/docs/CS/Java/JDK/IO/HttpClient.md) — MultiExchange 循环、SelectorManager 线程模型、连接池、HTTP/2 流控与调优属性
- [IO](/docs/CS/Java/JDK/IO/IO.md) — NIO Channel / Selector 与网络底层
- [New](/docs/CS/Java/JDK/New.md) — JDK 11 的 JEP 321 条目
- [JDK](/docs/CS/Java/JDK/JDK.md) — 模块总览与版本基线

## References

1. [JEP 321: HTTP Client](https://openjdk.org/jeps/321)
2. [Java SE 25 API: java.net.http](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/package-summary.html)
3. [Java SE 25 API: HttpClient](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/HttpClient.html)
4. [OpenJDK jdk25u: java/net/http](https://github.com/openjdk/jdk25u/tree/jdk-25.0.5-ga/src/java.net.http/share/classes/java/net/http)
5. [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)