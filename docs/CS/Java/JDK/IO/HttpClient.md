## Introduction

[HttpClient](/docs/CS/Java/JDK/Basic/HttpClient.md) 那一页讲的是 `java.net.http` 的 API 契约：构建器、请求/响应对象、超时与重定向策略、BodyHandler 的取舍。本页往下钻一层，看 `jdk.internal.net.http` 里的实现——一次 `send` / `sendAsync` 从门面出发，怎么被 `MultiExchange` → `Exchange` → `ExchangeImpl` 逐层拆开，连接如何复用、多条 HTTP/2 流如何共享同一条 TCP、流控窗口何时放行 `WINDOW_UPDATE`、哪些异常会被自动重试、哪些不会。

读这一页前先记住三句话：

1. **每个 `HttpClient` 只有一条 selector 线程**。所有 socket 读写都是非阻塞的，由 `SelectorManager` 的 `select()` 驱动；没有「一连接一线程」，也没有「一连接一读线程」。
2. **协议差异被 `ExchangeImpl` 隔离**。`Http1Exchange`（HTTP/1.1）与 `Stream`（HTTP/2 的一条流）实现同一组异步方法，`Exchange` 和 `MultiExchange` 只面向这组接口。
3. **重试、重定向、鉴权重发是同一条循环**。三者都发生在 `MultiExchange.responseAsyncImpl()` 里，由过滤器返回「新请求」驱动，靠 `attempts`（总尝试次数）与 `retriedOnce`（异常重试只一次）两道上限收敛。

> [!NOTE]
> 基线 `jdk-25.0.5-ga`，源码位于 `src/java.net.http/share/classes/jdk/internal/net/http/`。源码引文只标文件名与函数名，不引行号。

图 1 把类分层与线程归属叠在一起：

<div style="text-align: center;">

![HttpClient 实现层：类分层与线程归属](./img/httpclient-implementation-stack-sketch.svg)

<p style="text-align: center;">图 1. HttpClient 实现层：类分层与线程归属：左列自上而下是一次请求的调用栈，右列是每一步实际运行的线程。</p>

</div>

## Module Map

`java.net.http` 的公开类型只是门面：`HttpClient.newHttpClient()` 返回的是 `HttpClientFacade`，所有方法都转发给内部的 `HttpClientImpl`；`HttpRequest.Builder` 落到 `HttpRequestBuilderImpl`，构建出的 `HttpRequest` 在进入 `sendAsync` 时还会被再克隆一份 `HttpRequestImpl`（实现层不信任调用方传入的对象，详见「Request Pipeline」）。

| 层 | 主要类 | 职责 |
| :-- | :-- | :-- |
| 门面 | `HttpClientFacade`、`HttpClientBuilderImpl`、`HttpRequestBuilderImpl` | 对外 API 校验与转换，委托给 `HttpClientImpl` |
| 客户端核心 | `HttpClientImpl` | 持有 `SelectorManager`、`ConnectionPool`、`Http2ClientImpl`、`FilterFactory`、`timeouts`、`pendingRequests` 与引用计数 |
| 交换编排 | `MultiExchange` | 过滤链、重试 / 重定向循环、总超时计时器、取消传播 |
| 单次交换 | `Exchange` | 一次请求/响应：100、101、其它 1xx 的处理，h2c 升级，取消与建连竞态 |
| 协议实现 | `ExchangeImpl` 的子树：`Http1Exchange`、`Stream`（含 `PushedStream`） | 各自实现 `sendHeadersAsync` / `sendBodyAsync` / `getResponseAsync` / `readBodyAsync` / `ignoreBody` / `cancel` |
| 连接 | `HttpConnection` 的子树：`PlainHttpConnection`、`PlainProxyConnection`、`PlainTunnelingConnection`、`AsyncSSLConnection`、`AsyncSSLTunnelConnection` | 建连、连接缓存键、隧道与 TLS 包装、连接级 header 过滤 |
| 传输管道 | `SocketTube`、`SSLTube`、`HttpPublisher` | 基于 Selector 事件驱动的非阻塞读/写管道，以及请求字节的背压 |

两个容易看错的地方：

- **JDK 25 的 TLS 连接只有异步一种**。`HttpConnection.getSSLConnection` 只构造 `AsyncSSLConnection`（直连）或 `AsyncSSLTunnelConnection`（经 CONNECT 隧道）；它们把 `PlainHttpConnection` 的通道交给 `SSLTube` 做 `SSLEngine` 加解密。源码里已经没有阻塞读写的 `SSLConnection`（类注释只留一句「Asynchronous version of SSLConnection」）。
- **`SocketTube` 不持有线程**。它的读、写都由 `AsyncEvent` 子类（`ReadEvent` / `WriteEvent`）注册到 `SelectorManager` 上，`select()` 报出就绪后才在 selector 线程上调用 `handle()`。

## Threading Model

整个实现只有一种阻塞点：selector 线程上的 `selector.select(…)`。其余所有「等 IO」的地方都返回 `CompletableFuture`，或者在队列里挂起。

### SelectorManager

`SelectorManager` 是 `HttpClientImpl` 的私有静态内部类（不是独立文件），继承 `Thread`，线程名 `HttpClient-<id>-SelectorManager`，daemon。构造时 `Selector.open()`，之后在 `run()` 里循环：

```java
while (!Thread.currentThread().isInterrupted() && !closed) {
    // 1. 把 registrations 里的 AsyncEvent 注册（或挂到已有 key 的 SelectorAttachment 上）
    // 2. 执行 deregistrations 里的 AsyncTriggerEvent
    // 3. owner.finished() → 退出条件
    long nextTimeout = owner.purgeTimeoutsAndReturnNextDeadline();
    long nextExpiry = pool.purgeExpiredConnectionsAndReturnNextDeadline();
    // ...
    long millis = Math.min(nextExpiry, nextTimeout);
    int n = selector.select(millis == 0 ? NODEADLINE : millis);
    if (n == 0) {
        if (owner.finished()) { return; }
        owner.purgeTimeoutsAndReturnNextDeadline();
        continue;
    }
    // 4. 遍历 selectedKeys：sa.events(readyOps) 收集就绪事件，resetInterestOps 稍后执行
    // 5. readyList.forEach(e -> handleEvent(e, ioe))；errorList 同样处理
    // 6. resetList.forEach(r -> r.run())
}
```

这段循环撑起三件事，都不需要额外线程：

| 机制 | 实现方式 | 源码位置 |
| :-- | :-- | :-- |
| 请求/连接超时 | `registerTimer(TimeoutEvent)` 把事件放进 `timeouts` 红黑树并 `wakeupSelector()`；每次循环用最近的 deadline 作为 `select` 超时，醒来后 `purgeTimeoutsAndReturnNextDeadline()` 触发到期事件。没有独立定时器线程 | `HttpClientImpl.registerTimer` / `purgeTimeoutsAndReturnNextDeadline` |
| 空闲连接回收 | HTTP/1.1 连接池的 `expiryList` 同样返回下一个到期毫秒，计入 `nextExpiry` | `ConnectionPool.purgeExpiredConnectionsAndReturnNextDeadline` |
| 无事件时的唤醒周期 | `NODEADLINE` 默认 **3000 ms**，属性 `jdk.internal.httpclient.selectorTimeout`，被夹在 `[1000, 1200000]` | `SelectorManager` 的静态初始化块 |

`select` 返回 0 时也会顺手再看一次 `owner.finished()`，因此「客户端被 GC 或 shutdown 之后，selector 线程最迟一个 `NODEADLINE` 周期就自行退出」。`handleEvent` 对单个事件做 `event.handle()`，抛出的 `IOException` 走 `abort` 路径；注册新事件可以在任意线程调用 `register(e)`（加锁进 `registrations` 再 `wakeup()`），而在 selector 线程内部改 interestOps 走 `eventUpdated(e)` 快路径。

### DelegatingExecutor

`HttpClientImpl` 构造时创建 `DelegatingExecutor(isInSelectorThread, delegate, errorHandler)`，它的语义只有两行：

```java
@Override
public void execute(Runnable command) {
    if (isInSelectorThread.getAsBoolean()) {
        ensureExecutedAsync(command);
    } else {
        command.run();
    }
}

public void ensureExecutedAsync(Runnable command) {
    try {
        delegate.execute(command);
    } catch (RejectedExecutionException t) {
        errorHandler.accept(command, t);
        ASYNC_POOL.execute(command);
    }
}
```

这样设计的目的写在 `HttpClientImpl.sendAsync` 的注释里：**selector 线程不能跑用户代码**（否则一个慢回调就卡住所有连接的事件分发），但如果调用方本来就在普通线程上，就没必要为每一段后续逻辑再切一次线程——那会把 `send()` 的同步调用拆成几十次线程切换。

### send vs sendAsync Branch

`send` 就是 `sendAsync(req, handler, null, null)` 再 `cf.get()`；两者只差最后一个参数 `exchangeExecutor`：

- `send(...)` 传 `null` → 用 `delegatingExecutor` → 调用线程上内联推进整个 exchange，直到某个 `AsyncEvent` 需要注册给 selector 才让出；
- `sendAsync(req, handler)` 传 `delegatingExecutor.delegate` → 直接落在 delegate 执行器上异步跑。

```java
Executor executor = exchangeExecutor == null
        ? this.delegatingExecutor : exchangeExecutor;
```

`sendAsync` 的返回值也做了区分：`exchangeExecutor != null` 时套一层 `res.whenCompleteAsync((r, t) -> { }, ASYNC_POOL)`，保证调用方的后续回调总在 `CompletableFuture` 默认执行器上；`send` 路径则返回 `res.copy()`，让调用方对副本 `cancel` 而不影响内部共享的那个 future。

### Default Executor

未设置 `executor(...)` 时，`HttpClientImpl` 用 `Executors.newCachedThreadPool(new DefaultThreadFactory(id))`：daemon 线程，名字是 `HttpClient-<id>-Worker-<n>`，并标记 `isDefaultExecutor = true`（只有它会随客户端关闭而 `shutdown()`；用户传入的执行器不会替用户关）。`ASYNC_POOL` 是 `new CompletableFuture<Void>().defaultExecutor()`，只在 delegate 拒绝任务、以及 selector 线程异常退出时兜底。

### Lifecycle and Reference Counting

客户端没有「租约」，靠引用计数 + 弱引用判断何时退出：

- 入口 `sendAsync` 做 `requestReference()`；每个在途操作用 `reference() / unreference()`；`Http1Response` 在读 body 前后用 `ClientRefCountTracker` 增减 `pendingOperationCount`；HTTP/2 的流计数与 WebSocket 打开/关闭也各占一份计数。
- 终态判断在 `finished()`：

```java
boolean finished() {
    if (referenceCount() > 0) return false;
    if (shutdownRequested) {
        synchronized (this) {
            // avoid race with sendAsync
            if (referenceCount() == 0) return true;
        }
    }
    return !isReferenced();
}
```

  即「已经 `shutdown()` 且没有在途操作」或「facade 已被 GC 回收（`facadeRef.refersTo(null)`）且无在途操作」。所以忘掉 `close()` 的客户端并非永久泄漏线程，但 selector 线程与已闲置连接要等到下一次 `NODEADLINE` 轮询才退出。
- `shutdown()` 置 `shutdownRequested = true` 并 `selmgr.wakeupSelector()`，此后新的 `send` / `sendAsync` 直接返回 `failedFuture(new IOException("closed"))`；`shutdownNow()` 再调 `selmgr.abort(new IOException("shutdownNow"))`；`close()` 等价于 `shutdown()` 后再等 `awaitTermination()`（selector 线程 `join`）；`isTerminated()` 为已启动且线程已不存活。
- selector 线程异常退出时，`abortPendingRequests(owner, reason)` 把 `pendingRequests`（按请求 id 排序的 `ConcurrentSkipListSet`）里每个请求的 future 以 `selectorClosedException()`（`IOException("selector manager closed")`）完成异常，并逐个 `mex.cancel(...)`。
- 退出前 `shutdown()` 调用 `owner.stop()`：`connections.stop()`、`client2.stop()`、`closeSubscribers()`、关闭 `openedConnections` 里的每条连接、默认执行器才 `delegatingExecutor.shutdown()`。

## Request Pipeline

`MultiExchange` 是「一次 API 调用」的对象，里面那个 `Exchange` 只是「当前这一次尝试」。`responseAsync(executor)` 返回的是 `start.thenCompose(v -> responseAsyncImpl())` 的链；真正的工作在 `responseAsyncImpl()`（图 2 的 ①）。

<div style="text-align: center;">

![MultiExchange 的循环与 Exchange 的阶段](./img/httpclient-request-pipeline-sketch.svg)

<p style="text-align: center;">图 2. MultiExchange 的循环与 Exchange 的阶段：上半是循环层，下半是单次尝试的五个阶段。</p>

</div>

### Five Steps of the Loop

```java
// 1. apply request filters
if (currentreq != previousreq) {
    requestFilters(currentreq);
}
Exchange<T> exch = getExchange();
// 2. get response
cf = exch.responseAsync()
         .thenCompose((Response response) -> {
            // 3. apply response filters
            HttpRequestImpl newrequest = responseFilters(response);
            // 4. check filter result and repeat or continue
            if (newrequest == null) {
                return completedFuture(response);
            } else {
                cancelTimer();
                this.response = new HttpResponseImpl<>(currentreq, response, this.response, null, exch);
                if (currentreq.isWebSocket()) {
                    // need to close the connection and open a new one.
                    exch.exchImpl.connection().close();
                }
                return exch.ignoreBody().handle((r,t) -> {
                    previousreq = currentreq;
                    currentreq = newrequest;
                    retriedOnce = false;
                    setExchange(new Exchange<>(currentreq, this));
                    return responseAsyncImpl();
                }).thenCompose(Function.identity());
            } })
         .handle((response, ex) -> {
            // 5. handle errors and cancel any timer set
            cancelTimer();
            if (ex == null) return completedFuture(response);
            CompletableFuture<Response> errorCF = getExceptionalCF(ex, exch.exchImpl);
            if (errorCF == null) return responseAsyncImpl();
            else return errorCF;
         })
         .thenCompose(Function.identity());
```

几个细节：

- **每次循环开头先 `attempts.incrementAndGet()`**，超过 `max_attempts` 直接以 `IOException("Too many retries", retryCause)` 失败。`max_attempts` 与重定向上限共用一个属性 `jdk.httpclient.redirects.retrylimit`，默认 5。
- **请求超时计在 `MultiExchange` 上**：`currentreq.timeout().isPresent()` 时创建 `ResponseTimerEvent` 注册到客户端定时器，循环每次重来前 `cancelTimer()` 再重新挂。也就是说 `HttpRequest.timeout` 是整次调用（含重试）的总预算，不是单次尝试的预算；只有 `connectTimeout` 被做成 `ConnectTimeoutTracker`，在 `ConnectException` 重试时保留剩余时间。
- **不给同一个请求做两遍过滤器**：重试时 `previousreq = currentreq`，下一步的 `currentreq != previousreq` 为假，跳过 `requestFilters`——注释点名的后果是「同一个 Cookie 可能被加两次」。
- **换请求前先丢弃旧 body**：`exch.ignoreBody()`。HTTP/1.1 下如果响应是定长 body，最多读掉 `MAX_IGNORE = 1024` 字节就直接还池，超过则关闭连接（见「HTTP/1.1 Exchange」）；HTTP/2 下发 `RST_STREAM`。
- **WebSocket 遇到重定向/鉴权要重来**：先 `connection().close()` 再进下一轮循环，因为 101 升级已经拿走了这条连接的字节流。

### Filter Chain

`FilterFactory` 在客户端构造时装配过滤器，顺序固定：

```java
private void initFilters() {
    addFilter(RedirectFilter.class);
    addFilter(AuthenticationFilter.class);
    if (this.cookieHandler != null) {
        addFilter(CookieFilter.class);
    }
}
```

请求方向正序调用 `filter.request(r, this)`，响应方向**倒序**调用 `filter.response(response)`，第一个返回非 null 的结果即视为「需要换请求重来」。三个内置过滤器各有边界：

| 过滤器 | 触发 | 行为边界 |
| :-- | :-- | :-- |
| `RedirectFilter` | 301 / 302 / 303 / 307 / 308，且策略不是 `NEVER` | 300 / 304 / 305 / 306 不跟随；`NORMAL` 只跟同 scheme 或升到 `https`；301/302 把 POST 改 GET，303 一律 GET，307/308 保持方法与 body；需要 `++exchange.numberOfRedirects < max_redirects` |
| `AuthenticationFilter` | 401 / 407 挑战 | 只实现 **Basic**（类注释 "Implementation of Http Basic authentication"，解析时只认 `scheme.equalsIgnoreCase("Basic")`）；没有 `Authenticator` 时把 401/407 原样交还调用方 |
| `CookieFilter` | 仅在设置了 `CookieHandler` 时装配 | 请求前补 Cookie 头、响应后回存 |

重定向新建请求走 `HttpRequestImpl.newInstanceForRedirection(redir, newMethod, request, rcode != 303)`（303 时不带 body），并按 `Authorization`、`Cookie`、`Origin`、`Referer`、`Host` 这些头在新请求上剔除（`Utils.getDisallowedRedirectHeaders`）。

### Exception and Retry Decision

`getExceptionalCF(t, exchImpl)` 是「异常 → 再试一轮 / 直接失败」的唯一裁决点。它先剥掉 `CompletionException` / `ExecutionException` 外壳，然后分三条路：

**其一，请求已取消。** `cancelled && !requestCancelled()` 且是 `IOException` 时，包装成超时异常：已连上给 `HttpTimeoutException("request timed out")`，没连上给 `HttpConnectTimeoutException("HTTP connect timed out")`。注意 `requestCancelled()` 判的是 `interrupted.get() != null`，即 `cancel(true)`；对 future 直接 `cancel(false)` 只会走到 `cancelled` 分支并得到超时形状的异常。源码注释把原因写得很清楚：用户主动取消的请求不该被重试，也不该伪装成超时以外的东西。

**其二，可重试条件命中。** 两个来源之一：

```java
final boolean retryAsUnprocessed = exchImpl != null && exchImpl.isUnprocessedByPeer();
...
} else if (retryAsUnprocessed || retryOnFailure(t)) {
...
private boolean retryOnFailure(Throwable t) {
    if (requestCancelled()) return false;
    return t instanceof ConnectionExpiredException
            || (RETRY_CONNECT && (t instanceof ConnectException));
}
```

- `retryAsUnprocessed`：对端明确没处理过请求体（`ExchangeImpl.isUnprocessedByPeer()`，HTTP/1.1 在写 body 失败、HTTP/2 在发送前失败时置位），此时不看方法是否幂等，重试不会造成重复副作用。
- `ConnectionExpiredException`：池中取出的连接在真正使用前已经失效，换条连接重发。
- `ConnectException`：`RETRY_CONNECT = !disableRetryConnect()`，属性 `jdk.httpclient.disableRetryConnect` 默认 `false`，即**默认开启**；而且这一支不重置 `connectTimeout`，重试吃的是同一份连接预算。

命中之后还有两道闸。若它不是 `ConnectException`，先检查方法是否允许重试：

```java
private static boolean isIdempotentRequest(HttpRequest request) {
    String method = request.method();
    return switch (method) {
        case "GET", "HEAD" -> true;
        default -> false;
    };
}

private static boolean canRetryRequest(HttpRequest request) {
    if (RETRY_ALWAYS) return true;
    if (isIdempotentRequest(request)) return true;
    return false;
}
```

**幂等只认 GET 和 HEAD**——PUT、DELETE 不在名单里；要让它们也自动重试用 `-Djdk.httpclient.enableAllMethodRetry=true`（`RETRY_ALWAYS`）。然后是次数闸：只有 `!retriedOnce` 才返回 `null` 表示重来，并置 `retriedOnce = true`；每个 `Exchange` 迭代里异常重试至多一次。注意「重试」与「重定向」是两笔账：`retriedOnce` 只拦异常重试，而 `attempts` 把两者都算进去，重定向另有 `numberOfRedirects < max_redirects` 单独限流；三者默认值都是 5。

**其三，其余异常**原样失败。连接阶段超时由 `ConnectTimeoutTracker` / `ConnectTimer` 产生，请求阶段超时由 `ResponseTimerEvent` 产生，最终形态都是 `HttpTimeoutException`（未连上则为其子类 `HttpConnectTimeoutException`）。

同步 `send()` 把 `ExecutionException` 的 cause 重新按类型抛出：`IllegalArgumentException`、`SecurityException`、`HttpConnectTimeoutException`、`HttpTimeoutException`、`ConnectException`、`SSLHandshakeException`、其它 `SSLException`、`ProtocolException` 各保留原类型并 `initCause`，剩下的统一包成 `IOException`。

### Exchange: Phases of One Attempt

`Exchange` 持有 `request`、`client`、`multi`、`volatile exchImpl`、`exchangeCF`、`failed`（`AtomicReference<IOException>`）、`connectionAborter`、`pushGroup`、`nonFinalResponses` 等字段。对外只暴露几个动作：

1. **`establishExchange(connection)`**：先 `checkCancelled()`，再 `ExchangeImpl.get(this, connection)` 决定协议实现（下一节），完成时把结果写进 `exchImpl`，写完再查一次取消。
2. **`sendHeadersAsync()`**：`exchImpl.sendHeadersAsync().handle((r, t) -> checkFor407(r, t))`。`checkFor407` 把 `ProxyAuthenticationRequired` 这种「代理要求先认证、连请求都没发出去」的内部信号翻译成一个合成的 407 `Response`，交给 `AuthenticationFilter` 去决定重发。
3. **expectContinue 或直接发 body**：请求设了 `expectContinue` 且不是 WebSocket 时先 `setSystemHeader("Expect", "100-Continue")`，挂一个 `expectContinue` future 等响应头：收到 100 → 发 body；收到别的状态码 → `expectContinueFailed(rcode)` 直接把该响应当最终响应返回；超时 → `setExpectTimeoutRaised()` 后照发 body。等待上限是 `min(5000ms, request.timeout)`（源码常量，`completeOnTimeout(null, …)`）。
4. **`getResponseAsync` 后立刻过 `ignore1xxResponse`**：见下。
5. **`readBodyAsync(handler)`**：`exchImpl.readBodyAsync(handler, !request.isWebSocket(), parentExecutor).whenComplete((r, t) -> exchImpl.completed())`。WebSocket 因此不把连接归还连接池。

1xx 的处理值得单看，因为它是「响应头」与「最终响应头」之间的循环：

```java
static final int MAX_NON_FINAL_RESPONSES =
        Utils.getIntegerNetProperty("jdk.httpclient.maxNonFinalResponses", 8);
...
if ((statusCode >= 102 && statusCode <= 199)
        || (statusCode == 100 && !request.expectContinue)) {
    int count = nonFinalResponses.incrementAndGet();
    if (MAX_NON_FINAL_RESPONSES > 0 && (count < 0 || count > MAX_NON_FINAL_RESPONSES)) {
        return MinimalFuture.failedFuture(
                new ProtocolException(String.format(
                        "Too many interim responses received: %s > %s",
                        count, MAX_NON_FINAL_RESPONSES)));
    } else {
        final CompletableFuture<Response> cf = exchImpl.getResponseAsync(parentExecutor);
        // ...然后再串回 ignore1xxResponse，直到拿到最终响应
    }
}
```

102–199 任何 interim 响应都被丢弃重等；100 只有在设了 `expectContinue` 时才由第 3 步单独处理，否则同样忽略。上限默认 8（`jdk.httpclient.maxNonFinalResponses`），防的是服务端无限发 1xx 拖死请求。101 不走这个循环：`wrapForUpgrade` 里若 `upgrading` 为真且收到 101，转去升级；否则 `ProtocolException("Unexpected 101 response, when not upgrading")`。

取消路径有一个经典竞态：`cancel(IOException cause)` 时 `exchImpl` 可能还是 `null`（正在建连或等 ALPN）。这时把 cause 记进 `failed`（`compareAndSet(null, cause)`）并让 `connectionAborter.closeConnection(...)` 关掉正在建立的连接；`establishExchange` 写完 `exchImpl` 后会 `checkCancelled()` 把记账补上。`ExchangeImpl.cancel` 在 HTTP/1.1 关连接、在 HTTP/2 发 `RST_STREAM` 并关闭流。

## Connection Selection

`ExchangeImpl.get(exchange, connection)` 的第一层判断只看请求版本：`HTTP_1_1` → `new Http1Exchange<>(ex, connection)`；否则交给 `client.client2().getConnectionFor(request, exchange)` 找 HTTP/2 连接。拿到结果后用 `createExchangeImpl` 收尾，四条分支决定「走 HTTP/2 还是降级 HTTP/1.1」：

```java
if (t != null) {
    t = Utils.getCompletionCause(t);
    if (t instanceof Http2Connection.ALPNException) {
        Http2Connection.ALPNException ee = (Http2Connection.ALPNException)t;
        AbstractAsyncSSLConnection as = ee.getConnection();
        CompletableFuture<? extends ExchangeImpl<U>> ex = createHttp1Exchange(exchange, as);
        return ex;
    } else { ... failedFuture(t) ... }
}
if (secure && c == null) {
    CompletableFuture<? extends ExchangeImpl<U>> ex = createHttp1Exchange(exchange, null);
    return ex;
}
if (c == null) {
    // no existing connection. Send request with HTTP 1 and then
    // upgrade if successful
    return createHttp1Exchange(exchange, connection)
            .thenApply((e) -> {
                exchange.h2Upgrade();
                return e;
            });
} else {
    Stream<U> s = c.createStream(exchange);
    CompletableFuture<? extends ExchangeImpl<U>> ex = MinimalFuture.completedFuture(s);
    return ex;
}
```

| 场景 | 结果 | 关键点 |
| :-- | :-- | :-- |
| TLS 握手后 ALPN 没协商出 `h2` | `ALPNException` 带出那条已经连好的 `AbstractAsyncSSLConnection`，降级 HTTP/1.1 复用它 | 这条连接不浪费；`Http2ClientImpl.failures` 记下 `scheme:host:port`，本次客户端后续对该目标直接走 HTTP/1.1 |
| 安全请求且没有可用 HTTP/2 连接 | `createHttp1Exchange(exchange, null)` | `Http2ClientImpl` 对不可重试的失败返回 `null` 连接，HTTP/1.1 路径自己再选连接 |
| 明文且无 HTTP/2 连接 | 先 HTTP/1.1 发出去，再 `exchange.h2Upgrade()` | h2c 升级：请求带 `Upgrade: h2c` / `HTTP2-Settings`，收到 101 后 `Http2Connection.createAsync(connection, client2, exchange, e::drainLeftOverBytes)` 把连接接管为 HTTP/2，原 stream 1 复用为第一条流，`exchImpl` 换成 `initialStream` |
| 命中 HTTP/2 连接 | `c.createStream(exchange)` 返回 `Stream` | 同一条 TCP 上开新流，不新建连接 |

底层连接来自 `HttpConnection.getConnection(addr, client, request, version)`：

```java
if (!secure) {
    c = pool.getConnection(false, addr, proxy);
    if (c != null && c.checkOpen() /* may have been eof/closed when in the pool */) {
        return c;
    } else {
        return getPlainConnection(addr, proxy, request, client);
    }
} else {  // secure
    if (version != HTTP_2) { // only HTTP/1.1 connections are in the pool
        c = pool.getConnection(true, addr, proxy);
    }
    if (c != null && c.isOpen()) {
        return c;
    } else {
        String[] alpn = null;
        if (version == HTTP_2 && hasRequiredHTTP2TLSVersion(client)) {
            alpn = new String[] { Alpns.H2, Alpns.HTTP_1_1 };
        }
        return getSSLConnection(addr, proxy, alpn, request, client);
    }
}
```

两个要点：**`ConnectionPool` 只存 HTTP/1.1 连接**（注释原文 "only HTTP/1.1 connections are in the pool"），HTTP/2 连接在自己那张表里；TLS 连接只有在客户端协议版本不是 `HTTP_2` 时才去池里找，否则每次都要先经 `Http2ClientImpl` 按 `scheme:host:port` 找 HTTP/2 连接，找不到再新建——新建时 ALPN 列表是 `[h2, http/1.1]`，但前提是 `SSLContext` 启用的协议里含 TLS 1.2 或 1.3（`hasRequiredHTTP2TLSVersion`），否则 ALPN 为空，等于放弃 h2。

`PlainHttpConnection` 建连本身也是非阻塞的：`SocketChannel.open()` 后 `configureBlocking(false)`、`TCP_NODELAY = true`，只有当 `jdk.httpclient.receiveBufferSize` / `sendBufferSize` > 0 时才设置 `SO_RCVBUF` / `SO_SNDBUF`；`connectAsync` 调 `chan.connect(...)`，没立即完成就注册 `ConnectEvent`（interestOps = `OP_CONNECT`），在 selector 线程 `finishConnect()`，成功或失败都通过 `completeAsync(..., client().theExecutor())` 交回执行器——源码注释直说「complete async since the event runs on the SelectorManager thread」。连接阶段还有独立的 `ConnectTimer`，由 `ConnectTimeoutTracker` 在重试间保留剩余时长。

## Connection Pool

`ConnectionPool` 只管 HTTP/1.1 的空闲连接，两张表 `plainPool` 与 `sslPool`，都是 `HashMap<CacheKey, LinkedList<HttpConnection>>`，外加一个按到期时间排序的 `ExpiryList` 和一个 `ReentrantLock`。

**缓存键。** `CacheKey(secure, destination, proxy)` 四种组合在类注释里列得很清楚：

| 场景 | 键的内容 |
| :-- | :-- |
| 明文直连 | 仅目标 IP（`destination`） |
| 明文经代理 | 仅代理地址（`destination` 置 null） |
| TLS 直连 | 目标 IP + 主机名（大小写不敏感比较）+ `secure` |
| TLS 经 CONNECT 隧道 | 目标 IP + 主机名 + 代理地址 + `secure` |

这就是为什么同一个 IP 上不同域名的 HTTPS 不会串连接，而同一代理上的明文连接可以共享。

**取用。** `findConnection` 对链表 `removeFirst()` 并同步移出 `expiryList`——池是 LIFO，先还入的最先被取。`HttpConnection.getConnection` 取到明文连接后还会 `checkOpen()`（可能在池里已经 EOF 或被对端关掉）。

**归还。** `returnToPool(conn, now, keepAlive)` 干四件事：

1. 先 `registerCleanupTrigger(conn)`：把连接的 `FlowTube` 接给 `CleanupTrigger`（同时是 `TubeSubscriber`、`TubePublisher`、`Subscription`），订阅时 `request(1)`，一旦在池中收到任何数据（`onNext`）、错误（`onError`）或对端关闭（`onComplete`），就触发清理把连接移出池并关闭。`onNext` 里给的原因固定是 `IOException("Data received while in pool")`——池里的连接不该再有任何字节，有就说明状态已脏。触发先于入池：若 `cleanup.isDone()` 直接放弃入池。
2. 客户端已 `stopped` → 直接关连接。
3. `MAX_POOL_SIZE > 0 && expiryList.size() >= MAX_POOL_SIZE` → 淘汰 `expiryList.removeOldest()` 并从对应池移除；锁外再关。`MAX_POOL_SIZE` 取 `jdk.httpclient.connectionPoolSize`，默认 0 = 无上限。
4. `PlainHttpConnection` 进 `plainPool`，其它（`isSecure()`）进 `sslPool`，并以 `keepAlive` 登记到 `expiryList`。

默认 `KEEP_ALIVE_TIMEOUT = 30` 秒（`jdk.httpclient.keepalive.timeout`），也就是空闲连接最多在池里躺 30 秒；到期回收不是后台线程做的，而是 `SelectorManager` 每轮 `select` 之前调 `purgeExpiredConnectionsAndReturnNextDeadline()` 顺手清掉（详见「Threading Model」）。池中的连接只有在 `Exchange` 认为可以复用时才会被送回：`Http1Response.readBody` 收到 `return2Cache = true`，读完时 `connection.closeOrReturnToCache(eof == null ? headers : null)`；若发生过 EOF 或 `closeWhenFinished`，则直接 `close()`。

## HTTP/1.1 Exchange

`Http1Exchange` 是一个 HTTP/1.1 交换的全部状态机，一条连接同一时刻只服务一个交换——源码里没有 pipelining 的痕迹（整个包无相关实现），并发全靠多条连接或升级到 HTTP/2。

主要字段：`requestAction = new Http1Request(...)`、`asyncReceiver = new Http1AsyncReceiver(...)`、`volatile Http1Response<T> response`、`outgoing`（`ConcurrentLinkedDeque<DataPair>`，装着待写出的头或 body 块）、`writePublisher = new Http1Publisher()`、`headersSentCF`、`bodySentCF`、`failedRef`、`operations`（取消时要一并完成的 future 队列），状态 `State { INITIAL, HEADERS, BODY, ERROR, COMPLETING, COMPLETED }`。

### Write Path

`sendHeadersAsync()` 让 `Http1Request` 把请求行与头序列化进 `outgoing`，由内部的 `Http1Publisher` 按下游（`SocketTube` 的写侧 / `SSLTube`）的 `request(n)` 逐块取出写入；`sendBodyAsync()` 订阅 `BodyPublisher`，用 `Http1RequestBodySubscriber` 的两个实现之一搬运：`Http1Request.FixedContentSubscriber`（已知 `Content-Length`）或 `StreamSubscriber`（chunked 编码）。背压完全沿 Flow 协议传：连接写入端没有 demand，请求体就停在 publisher 不产出。

### Read Path

读侧是另一套「单消费者队列 + 串行化」的组合，`Http1AsyncReceiver` 把上游（`SocketTube` / `SSLTube`）与下游（解析器）解耦：

- `SequentialScheduler scheduler = SequentialScheduler.lockingScheduler(this::flush)` 保证同一时刻只有一个线程在推下游；
- 下游是 `Http1AsyncDelegate`，`tryAsyncReceive(ByteBuffer)` 返回 `false` 表示 buffer 还没处理完、留在队列里；`onSubscribe(AbstractSubscription)` / `subscription()` 让 delegate 自己控制 demand；
- 典型的两个 delegate 依次上场：`Http1Response.HeadersReader`（解析响应头）→ `Http1Response.BodyReader`（解析并转发 body）。源码注释也说了还有第三个用途：请求体还在发送时先挂一个 delegate 专门接错误。

```java
headersReader = new HeadersReader(this::advance);
bodyReader = new BodyReader(this::advance);

hd = new Http1HeaderParser();
readProgress = State.READING_HEADERS;
headersReader.start(hd);
asyncReceiver.subscribe(headersReader);
```

头解析完，`Http1Response` 用 `Content-Length` / `Transfer-Encoding` 调 `ResponseContent.getBodyParser(...)` 得到 `BodyParser` 或 `UnknownLengthBodyParser`（定长 / chunked / 读到 EOF 为止），状态从 `READING_HEADERS` 切到 `READING_BODY`，`BodyReader` 订阅上去，把解析出的每一块 `onNext` 给 `BodySubscriber`，直到 `onComplete`。

### Completion and Return

body 读完（或 `nullBody` 路径）调 `onFinished()`：

```java
private void onFinished() {
    asyncReceiver.clear();
    if (closeWhenFinished) {
        connection.close();
    } else if (return2Cache) {
        // don't return the connection to the cache if EOF happened.
        connection.closeOrReturnToCache(eof == null ? headers : null);
    }
}
```

`closeWhenFinished` 由响应头里的 `Connection: close` 等不可复用信号置位，错误路径同样关闭连接。重定向/重试时 `ignoreBody()` 走另一条路：定长 body 且长度不超过 `MAX_IGNORE = 1024` 就读掉还池，否则（chunked、未知长度、超过 1024 字节）关闭连接——用一个连接换一次不做流控的丢弃，避免为一次重定向把大 body 读完。

## HTTP/2 Exchange

HTTP/2 的「连接」与「交换」被拆成两个对象：`Http2Connection` 管一条 TCP（整个客户端到一个 `scheme:host:port` 至多一条），`Stream` 管一条流（一次交换）。`Http2ClientImpl` 是连接的登记处：

- `connections`：`Map<String, Http2Connection>`，key 由 `Http2Connection.keyFor(request)` 生成，即 `scheme:host:port`（隧道场景含代理）；
- `failures`：`Set<String>`，ALPN 协商失败过的 key，之后直接走 HTTP/1.1；
- `getConnectionFor` 在锁下取连接：`tryReserveForPoolCheckout()`（取消空闲计时、确认还开着）且 `reserveStream(true, pushEnabled)` 成功则直接复用；`reserveStream` 抛出的 `IOException` 原样变成失败 future 返回给本次请求。缓存未命中时才 `Http2Connection.createAsync(request, this, exchange)`：建 TCP、TLS、ALPN、`checkSSLConfig`、`new Http2Connection(...)`，完成后 `reserveStream` 并 `offerConnection`。
- `offerConnection` 遵循「一目标一连接」：已有连接且对方支持推送而新连接不支持时替换；新连接 `serverPushEnabled() && !c1.serverPushEnabled()` 反之则把旧连接 `setFinalStream()` 等它自己结束。

### Client SETTINGS Defaults

`Http2ClientImpl.getClientSettings(defaultServerPush)` 组装连接前言里的 SETTINGS 帧。JDK 的默认值有几处明显偏离 RFC 推荐：

| 参数 | JDK 默认 | 属性 | 说明 |
| :-- | :-- | :-- | :-- |
| `HEADER_TABLE_SIZE` | 16K | `jdk.httpclient.hpack.maxheadertablesize` | RFC 默认 4K，源码注释「我们使用 16K」；这是 HPACK 编码器引用表，传给对端的上限 |
| `ENABLE_PUSH` | 1（启用）/ 0（禁用） | `jdk.httpclient.enablepush` | 由客户端构建选项 `pushPromises` 决定默认是否启用 |
| `MAX_CONCURRENT_STREAMS` | 100（启用推送时）/ 0 | `jdk.httpclient.maxstreams` | **限制的是服务端发起的 push 流**，不是客户端自己的请求 |
| `INITIAL_WINDOW_SIZE` | 16M（16×1024×1024） | `jdk.httpclient.windowsize`（最小 16K） | RFC 默认 65535；源码注释「为了更好的性能用 16M」 |
| `MAX_FRAME_SIZE` | 16K | `jdk.httpclient.maxframesize` | RFC 允许 [16K, 16M−1] |
| `MAX_HEADER_LIST_SIZE` | 384K（`<= 0` 视为无限制） | `jdk.http.maxHeaderSize` | 解压后 name+value+每字段 32 字节的开销 |

连接级接收窗口另由 `getConnectionWindowSize(clientSettings)` 计算：默认值 `max(流窗口, 32M)`，下限 `max(INITIAL_CONNECTION_WINDOW_SIZE, 流窗口)`，属性 `jdk.httpclient.connectionWindowSize`。这就是为什么默认配置下单个连接能承受 16M × 多流的突发而不立即发 `WINDOW_UPDATE`。

### Connection Setup and Stream Admission

TLS 新建的 `Http2Connection.createAsync(request, h2client, exchange)` 依次做：`HttpConnection.getConnection(addr, ..., HTTP_2)` 拿 `AbstractAsyncSSLConnection` → 记到 `exchange.connectionAborter`（可被取消打断）→ `connectAsync` → `checkSSLConfig`（确认 ALPN 结果；不是 h2 就抛 `ALPNException` 触发降级）→ `new Http2Connection(request, h2client, connection, exchange.pushEnabled())`。构造时一次性建好：`hpackOut = new Encoder(server header table size)`、`hpackIn = new Decoder(client HEADER_TABLE_SIZE, client MAX_HEADER_LIST_SIZE, MAX_LITERAL_WITH_INDEXING)`、`framesDecoder = new FramesDecoder(this::processFrame, client MAX_FRAME_SIZE)`、`windowUpdater = new ConnectionWindowUpdateSender(this, client2.getConnectionWindowSize(clientSettings))`、`subscriber = new Http2TubeSubscriber(client)`、`idleConnectionTimeoutEvent`。`nextstreamid` 在 TLS 新建时从 1 开始，h2c 升级时从 3 开始（stream 1 已被升级前的请求占用）。

**流准入**由 `reserveStream(clientInitiated, pushEnabled)` → `reserveStream0` 完成（持 `stateLock`）：

```java
if (clientInitiated)
    lastReservedClientStreamid+=2;
else
    lastReservedServerStreamid+=2;

if (clientInitiated &&numReservedClientStreams >= maxConcurrentClientInitiatedStreams()) {
    throw new IOException("too many concurrent streams");
} else if (clientInitiated) {
    numReservedClientStreams++;
}
if (!clientInitiated && numReservedServerStreams >= maxConcurrentServerInitiatedStreams()) {
    return false;
} else if (!clientInitiated) {
    numReservedServerStreams++;
}
```

两个上限的取值方向要分清：

```java
final int maxConcurrentClientInitiatedStreams() {
    return serverSettings.getParameter(MAX_CONCURRENT_STREAMS);
}
final int maxConcurrentServerInitiatedStreams() {
    return clientSettings.getParameter(MAX_CONCURRENT_STREAMS);
}
```

**客户端发起请求的上限来自服务端的 SETTINGS**（`serverSettings`），而客户端自己 SETTINGS 里的 `jdk.httpclient.maxstreams` 约束的是服务端 push 回来的流数。达到服务端上限时，`reserveStream0` 直接抛 `IOException("too many concurrent streams")`，`getConnectionFor` 把它作为失败 future 返回；`MultiExchange` 的重试条件只认 `ConnectionExpiredException` / `ConnectException`（或 `isUnprocessedByPeer`），所以按 JDK 25 源码，**超限的请求不会另开连接、也不会排队，而是以 `IOException` 失败**。此外 `lastReservedClientStreamid` 逼近 `MAX_CLIENT_STREAM_ID - 2`，或请求要推送但连接不支持推送时，会 `setFinalStream()` 并 `client2.removeFromPool(this)` 把连接标为「最后一条流」，之后它不再接新流。

### Frame Reception and Dispatch

`Http2TubeSubscriber` 从连接读侧订阅字节，`onSubscribe` 里直接 `subscription.request(Long.MAX_VALUE)`（源码留了 TODO，意思是这里不做下游背压，流控交给 HTTP/2 流控窗口），`onNext` 把 buffer 入队后 `scheduler.runOrSchedule()`；若当前在 selector 线程上，会显式改投 `client.theExecutor()`，避免在 selector 线程里解码整批帧。`processQueue()` 逐个 `asyncReceive(buffer)` → `framesDecoder.decode` → `processFrame`：

- `streamid == 0` → `handleConnectionFrame(frame)`：SETTINGS、PING、GOAWAY、连接级 WINDOW_UPDATE 等；
- 普通帧（含 `MalformedFrame` 的处理）按 `getStream(streamid)` 找到 `Stream` 并投进它的 `inputQ`，由流自己的 `SequentialScheduler` 串行处理，保证同一流的帧有序；
- 收到 `PUSH_PROMISE` 但本地禁用了推送 → `PROTOCOL_ERROR`；
- 发往尚未分配的奇数流 id（`>= nextstreamid`）→ `PROTOCOL_ERROR`；孤儿 `HEADER` 帧允许在有限范围内到达（例如取消后对端仍在回响应），但 HPACK 解码状态必须照常更新。

发送方向，`Stream.sendHeadersAsync()` 里调用 `connection.sendFrame(headerFrame(requestContentLen))`——**发头这个动作本身触发 stream id 的分配**（源码注释 "sending the headers will cause the allocation of the stream id"）；对端 SETTINGS 变化、`WINDOW_UPDATE` 等响应由 `ProcessFrame` 交给流或 `WindowController`。控制帧（例如连接级与流级的 `WINDOW_UPDATE`）走 `sendUnorderedFrame`，绕过流发送锁，不与数据帧抢顺序。

### Stream: Lifecycle of a Stream

`Stream` 约 2000 行，是 HTTP/2 里最重的类。字段大致分五组：

| 组 | 字段（节选） | 作用 |
| :-- | :-- | :-- |
| 入站 | `inputQ`、`sched`（`SequentialScheduler.lockingScheduler(this::schedule)`）、`inputQLock` | 帧入队与串行消费 |
| 出站 | `requestPublisher`、`requestSubscriber`、`requestBodyCF`、`requestContentLen` | 发送请求体，完成后 `requestSent()` |
| 响应 | `responseHeadersBuilder`、`responseSubscriber`、`pendingResponseSubscriber`、`response_cfs`（`ArrayList<>(5)`）、`responseCode`、`finalResponseCodeReceived` | 响应头组装与多阶段完成 |
| 状态 | `streamState`（varhandle）、`closed`、`remotelyClosed`、`endStreamSent`、`trailerReceived`、`stopRequested`、`deRegistered`、`errorRef` | 半关、结束、取消 |
| 流控 | `windowController`、`streamWindowUpdater` | 发送窗口与接收窗口更新 |

出与入都经过同一套「每流一个 schedule」的模式：

- **发请求**：`sendHeadersAsync()` 组装伪头（`:method`、`:scheme`、`:authority`、`:path` 等，`createPseudoHeaders`）与普通头（经 `filterHeaders` 过受限头过滤），让 `connection.sendFrame(...)` 分配 id 并写出；随后 `sendBodyImpl()` 订阅 `requestPublisher`，内部 `RequestSubscriber` 在发送每块 `DataFrame` 前检查长度是否超过 `requestContentLen`、是否被取消，再向 `windowController` 申请发送窗口；拿不到额度就登记进 `WindowController.pending`，等到对端 `WINDOW_UPDATE` 或 SETTINGS 调大窗口时被唤醒。没有 body 时 `requestBodyCF.complete(null)`，`END_STREAM` 已随头发出。
- **收响应**：`incoming(Http2Frame)` 按帧类型分派——`incoming_data` / `pushData`（`receiveDataFrame`）、`incoming_reset`（`receiveResetFrame`）、`incoming_windowUpdate`、`incoming_pushPromise`、`incoming_priority`。`DataFrame` 消费完调用 `streamWindowUpdater.update(len)`（即 `consumed(DataFrame)` 通知窗口）；`ResetFrame` 让所有挂起的 future 异常并以 `IOException` 收尾；`endStreamReceived()` 且最终响应码收到后 `completeResponse(Response)` → `responseReceived()`，把 `response` 交给 `readBodyAsync` 的订阅者。
- **取消**：`cancelImpl(e, resetFrameErrCode)` 发 `RST_STREAM`（`sendResetStreamFrame`）并 `close()`；`close()` 里 `connection.closeStream(streamid)` 把流从连接表摘掉并递减流计数，同时确保还没完成的 `Http2StreamResponseSubscriber` 被 `complete(...)` 掉，避免调用方的 future 永远挂着。
- **推送**：`PushedStream` 子类是服务端推送的承接者，`pushCF` 提前分配（因为 `PushGroup` 要把 `HttpResponse` 直接回调给用户的 `pushPromiseHandler`），它的 `sendHeadersAsync` / `sendBodyAsync` / `readBodyAsync` 都把错误抄送给 `pushGroup.pushError(...)`。

### Send Window: WindowController

`WindowController` 按连接维护「对端允许我发多少」：`Map<Integer, Integer> streams`（流 id → 该流发送窗口，可为负——SETTINGS 把 `INITIAL_WINDOW_SIZE` 调小时允许出现负值）与 `Map<Integer, Map.Entry<Stream<?>, Integer>> pending`（`LinkedHashMap`，等待窗口的流与它想要的字节数）。`registerStream(id, initialWindowSize)` 在流创建时登记；`DEFAULT_INITIAL_WINDOW_SIZE = 64 * 1024 - 1`（RFC 默认值，指对端未发 SETTINGS 时我们的初始发送额度）。收到 `WINDOW_UPDATE` 或对端 SETTINGS 改动 `INITIAL_WINDOW_SIZE` 时，两者都会通知它：窗口更新加/减到对应流，并唤醒 `pending` 里等得最久的流。

### Receive Window: WindowUpdateSender

接收侧用启发式批量补窗口，而不是每收一帧就回一个 `WINDOW_UPDATE`。阈值在构造时算好：

```java
int v0 = Math.max(0, initWindowSize - maxFrameSize);
int v1 = (initWindowSize + (maxFrameSize - 1)) / maxFrameSize;
v1 = v1 * maxFrameSize / 2;
// send WindowUpdate heuristic:
// - we got data near half of window size
//   or
// - remaining window size reached max frame size.
limit = Math.min(v0, v1);
```

默认流窗口 16M、最大帧 16K：`v0 = 16M − 16K`，`v1 = (1024 × 16K) / 2 = 8M`，于是 `limit = 8M`——累计收到 8M 才补一次。补的时机在 `update(int delta)`：

```java
void update(int delta) {
    long rcv = received.addAndGet(delta);
    if (rcv > windowSize && windowSizeExceeded(rcv)) {
        return;
    }
    if (rcv > limit) {
        sendLock.lock();
        try {
            int tosend = (int)Math.min(received.get(), Integer.MAX_VALUE);
            if (tosend > limit) {
                received.addAndGet(-tosend);
                sendWindowUpdate(tosend);
            }
        } finally {
            sendLock.unlock();
        }
    }
}
```

`sendWindowUpdate` 发的是 `connection.sendUnorderedFrame(new WindowUpdateFrame(getStreamId(), delta))`。超出窗口（`rcv > windowSize`）时调 `windowSizeExceeded(rcv)`：默认按流控错误处理（重置/关闭连接），子类可覆写为 `false` 表示「流控已经在本端关闭，忽略」——例如 `Stream` 在已取消的流上不再报错。连接级窗口更新器是 `Http2Connection.ConnectionWindowUpdateSender`（`streamId == 0`），每条流各有一个 `streamWindowUpdater`；此外 `canBufferUnprocessedBytes(len)` 在真正缓冲一个 `DataFrame` 之前检查「未处理字节 + 本次」是否会超出窗口，是入站侧的守门员。

### Idle Connection Reclamation

HTTP/2 连接不经过 `ConnectionPool`，空闲回收交给每条连接自己的 `IdleConnectionTimeoutEvent`（`TimeoutEvent` 子类，登记在客户端定时器上）；连接被复用时 `tryReserveForPoolCheckout()` 会取消这次空闲计时，没有流的连接则一直等到它到期被关闭。超时值是 `IDLE_CONNECTION_TIMEOUT`，取 `jdk.httpclient.keepalive.timeout.h2`，未设置时**跟随** `jdk.httpclient.keepalive.timeout`（默认 30 秒）。

## Observability and Tuning

实现层没有给 `java.net.http` 定义 JFR 事件；排障靠两条日志开关加一组系统属性。

**日志开关。** `-Djdk.httpclient.HttpClient.log=errors,requests,headers,frames[:control:data:window:all],content,ssl,trace,channel`：`Log` 把每个关键字映射到一个 bit（`Log.logFrames` 管帧级日志，可按 control / data / window / all 细分），所有输出走名为 `jdk.httpclient.HttpClient` 的 `System.Logger`，级别 INFO。更啰嗦的内部调试用 `-Djdk.internal.httpclient.debug=true`（`Utils.DEBUG`，大量 `debug.log` 语句的开关）。两者都只建议在预发或本地定位问题时开，`content` 与 `frames:data:all` 会把正文字节与帧负载打进日志。

**系统属性速查。**

| 属性 | 默认 | 作用与源码落点 |
| :-- | :-- | :-- |
| `jdk.httpclient.connectionPoolSize` | 0（无上限） | HTTP/1.1 空闲连接池上限，超了淘汰最老连接（`ConnectionPool.MAX_POOL_SIZE`） |
| `jdk.httpclient.keepalive.timeout` | 30（秒） | HTTP/1.1 空闲连接保留时间（`HttpClientImpl.KEEP_ALIVE_TIMEOUT`） |
| `jdk.httpclient.keepalive.timeout.h2` | 同 keepalive | HTTP/2 连接无流时多快关闭（`IDLE_CONNECTION_TIMEOUT`） |
| `jdk.httpclient.redirects.retrylimit` | 5 | `MultiExchange.max_attempts` 与 `RedirectFilter.max_redirects` 共用 |
| `jdk.httpclient.maxNonFinalResponses` | 8 | 单次交换允许忽略的 1xx 个数，超了 `ProtocolException` |
| `jdk.httpclient.enableAllMethodRetry` | false | 让 PUT / DELETE 等非幂等方法也自动重试一次 |
| `jdk.httpclient.disableRetryConnect` | false | 设为 true 关掉 `ConnectException` 自动重试 |
| `jdk.httpclient.allowRestrictedHeaders` | 空 | 放开 `connection`、`content-length`、`expect`、`host`、`upgrade` 五个受限头 |
| `jdk.httpclient.bufsize` | 16K | Tube 缓冲大小；源码注释「不得超过 16K」 |
| `jdk.httpclient.receiveBufferSize` / `sendBufferSize` | 0（不改） | 只有 > 0 才设置 `SO_RCVBUF` / `SO_SNDBUF` |
| `jdk.httpclient.windowsize` | 16M | HTTP/2 流接收初始窗口（本端 SETTINGS 的 `INITIAL_WINDOW_SIZE`） |
| `jdk.httpclient.connectionWindowSize` | max(流窗口, 32M) | HTTP/2 连接级接收窗口 |
| `jdk.httpclient.maxframesize` | 16K | 本端 SETTINGS 的 `MAX_FRAME_SIZE` |
| `jdk.httpclient.maxstreams` | 100（禁推送则 0） | 本端 SETTINGS 的 `MAX_CONCURRENT_STREAMS`，约束**服务端 push 流** |
| `jdk.httpclient.enablepush` | 1 | 本端 SETTINGS 的 `ENABLE_PUSH` |
| `jdk.httpclient.hpack.maxheadertablesize` | 16K | HPACK 编码器表上限 |
| `jdk.http.maxHeaderSize` | 384K（<= 0 不限） | 解密后的响应头列表上限（`MAX_HEADER_LIST_SIZE`） |
| `jdk.internal.httpclient.selectorTimeout` | 3000 ms（限 1000–1200000） | 无事件时 `select` 的最长等待（`NODEADLINE`） |
| `jdk.internal.httpclient.debug` | false | 内部 debug 日志 |
| `jdk.httpclient.HttpClient.log` | 空 | 上面那条分项日志开关 |
| `jdk.internal.httpclient.disableHostnameVerification` | false | 关闭 TLS 主机名校验，生产禁用 |

**症状对应到源码。**

| 现象 | 先看哪里 |
| :-- | :-- |
| 同一个 `HttpClient` 并发出很多请求，却只见到少量连接 / 收到 `IOException: too many concurrent streams` | 服务端 SETTINGS 的 `MAX_CONCURRENT_STREAMS` 到了；`reserveStream0` 直接抛错，不会另开连接。要更高并发得建多个客户端或让对端调大上限 |
| `POST` 收到 `Connection reset` / 半路 EOF 后挂了，没有第二次尝试 | `isIdempotentRequest` 只认 GET / HEAD；`getExceptionalCF` 里 `canRetryRequest` 为假直接 `failedFuture(cause)` |
| `HttpTimeoutException: request timed out` 出现后重试也没生效 | 超时属于 `cancelled` 路径；`getExceptionalCF` 第一步就把它当成终态，不走重试分支 |
| 连接池「漏连接」，并发上不去 | 响应体没读完、`ofInputStream` / `ofLines` 没关闭：`ClientRefCountTracker` 不释放，连接不还池（`onFinished` 不触发） |
| TLS 握手成功但所有请求都走 HTTP/1.1 | 看 `ALPN` 是否为 h2：`SSLContext` 必须启用 TLS 1.2 / 1.3，且 `hasRequiredHTTP2TLSVersion` 为真；协商失败会进 `Http2ClientImpl.failures`，此后该目标直接跳过 h2 |

## LTS Differences

四代 LTS 在实现层的关键差别。JDK 25 列按 `jdk-25.0.5-ga` 源码核对；11 / 17 / 21 三列没有检出 `java.net.http` 模块源码，按 JEP、release notes 与 API 文档口径描述，逐版本内部差异（例如某条 TLS 通道实现从哪一版起被移除）不在此下结论。

| LTS | 实现层变化 |
| :-- | :-- |
| 11 | JEP 321 首次 GA：同步/异步统一走 `sendAsync`、单 selector 线程 + `DelegatingExecutor`、`MultiExchange` → `Exchange` → `Http1Exchange` / HTTP/2 `Stream` 的分层由这一版定型；`HttpClient` 不可关闭（没有 `shutdown` / `close`），TLS 通道的早期实现细节本表未逐文件核对 |
| 17 | 相对 11 的累积主要是 API（16 新增 `HttpRequest.newBuilder(HttpRequest, BiPredicate)` 与 `BodyPublishers.concat`）；`HttpClient` 仍无 `shutdown` / `close`，线程与连接的回收仍只能靠 GC 回收 facade 触发 `finished()`；默认 `HTTP_2`、`Redirect.NEVER`、无默认超时不变 |
| 21 | `HttpClient` 实现 `AutoCloseable`：新增 `shutdown()` / `shutdownNow()` / `awaitTermination()` / `isTerminated()` / `close()`，实现层对应「`shutdownRequested` + 引用计数归零 → selector 线程退出」这条链路；在此之前只能靠 GC 回收 facade 触发 `finished()` |
| 25 | 相对 21 的新增集中在 API：`BodyHandlers.limiting` / `BodySubscribers.limiting`、`HttpResponse.connectionLabel()`；实现层的线程模型、连接池、HTTP/2 流控默认值（16M 流窗口、32M 连接窗口、384K 头列表上限、100 个 push 流）以本页核对过的 JDK 25 源码为准 |

写代码时可以据此做的判断：

- 目标运行环境是 11 / 17 时，不能依赖 `try (HttpClient client = ...)` 与 `shutdown`；长期运行的服务要自己持有单例客户端，避免反复创建 selector 线程与连接池。
- `BodyHandlers.limiting` 只在 25+ 可用；在 21 及更早版本要给不可信响应设上限，得自己写 `BodySubscriber` 包装或在 `ofInputStream` 读取时计数。
- 本页「Observability and Tuning」列出的 `jdk.httpclient.*` 系统属性是 JDK 25 源码里实际读取的开关，不是规范化的稳定 API；升级后要按目标版本的源码复核属性是否仍被读取、默认值是否改动。

## Links

- [IO](/docs/CS/Java/JDK/IO/IO.md)
- [NIO](/docs/CS/Java/JDK/IO/NIO.md)
- [Selector (epoll)](/docs/CS/Java/JDK/IO/Selector_Epoll.md)
- [HttpClient](/docs/CS/Java/JDK/Basic/HttpClient.md)
- [Security](/docs/CS/Java/JDK/Basic/Security.md)
- [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)

## References

1. [JEP 321: HTTP Client](https://openjdk.org/jeps/321)
2. [OpenJDK jdk25u: jdk/internal/net/http](https://github.com/openjdk/jdk25u/tree/jdk-25.0.5-ga/src/java.net.http/share/classes/jdk/internal/net/http)
3. [OpenJDK jdk25u: jdk/internal/net/http/common](https://github.com/openjdk/jdk25u/tree/jdk-25.0.5-ga/src/java.net.http/share/classes/jdk/internal/net/http/common)
4. [Java SE 25 API: java.net.http](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/package-summary.html)
5. [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113)
6. [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)