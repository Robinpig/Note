## Introduction

`WebClient` 是 Spring 的响应式 HTTP 客户端，位于 `spring-webflux` 的 `org.springframework.web.reactive.function.client` 包。它以 `Mono` / `Flux` 表达请求与响应，支持非阻塞连接、流式收发和背压；同时它并不要求服务端是 WebFlux——Servlet MVC 应用也可以直接使用 `WebClient`。

Spring 7.x 的两个客户端分工很明确：同步代码用 [RestClient](/docs/CS/Framework/Spring/RestClient.md)，响应式或需要流式处理的场景用 `WebClient`。两者共享 `ClientHttpConnector`、HTTP 编解码器、Observation 等底层抽象，但执行模型完全不同：`RestClient` 在调用线程上同步等待响应，`WebClient` 在订阅时组装一条 Reactor 操作符链，响应按需发射。

> 源码基线：Spring Framework **7.1.1**（`spring-webflux`、`spring-web`）与 Spring Boot **4.2.1**（`spring-boot-webclient`、`spring-boot-http-client`）官方源码。代码片段用于说明机制，省略了 Javadoc 与部分防御性检查。

<div style="text-align: center;">

![WebClient 请求交换管线](img/webclient-exchange-pipeline.svg)

</div>

<p style="text-align: center;">图 1. WebClient 请求交换管线：fluent DSL 只负责组装请求，订阅时才进入过滤器链与 ExchangeFunction；上半部分是请求侧与观察范围，下半部分是 retrieve 和 exchangeTo* 在响应状态处理与响应体释放上的差异。</p>

## Modes

`WebClient` 的核心对象只有几层，理解它们的边界比记 API 更重要：

| 组件 | 职责 | 生命周期 |
| :--- | :--- | :--- |
| `WebClient.Builder` | 收集 `baseUrl`、默认头、过滤器、编解码器、连接器等配置 | 可变，构建后不要跨线程继续修改 |
| `WebClient` | 持有构建完成后的配置，创建请求规范 | 不可变、线程安全，可单例复用 |
| `RequestHeadersSpec` / `RequestBodySpec` | 组装单次请求的 URI、头、Cookie、请求体 | 每次请求新建，可反复订阅 |
| `ExchangeFilterFunction` | 包住 `ExchangeFunction`，做鉴权、重试、日志、限流 | 按注册顺序组成链 |
| `ClientHttpConnector` | 真正对接 Reactor Netty、Jetty、HttpComponents 或 JDK HttpClient | 由 Builder 或 Boot 自动配置提供 |
| `ResponseSpec` | `retrieve()` 返回的响应消费入口 | 每次 `retrieve()` 新建 |
| `ClientResponse` | 已收到的响应状态、头与响应体流 | 只能消费一次，必须读取或释放响应体 |

## Builder and Lifecycle

### Create a Client

最简形式是 `WebClient.create()`；需要统一配置时使用 Builder：

```java
WebClient client = WebClient.builder()
        .baseUrl("https://api.example.com")
        .defaultHeader(HttpHeaders.ACCEPT, MediaType.APPLICATION_JSON_VALUE)
        .defaultHeader("X-Client", "order-service")
        .build();
```

`WebClient` 本身是不可变且线程安全的。Builder 则是可变的：`build()` 把当前配置复制进 `DefaultWebClient`；之后修改 Builder 不会影响已经构建出来的客户端。需要从现有客户端派生一个新客户端时用 `mutate()`：

```java
WebClient internalClient = client.mutate()
        .defaultHeader("X-Internal-Call", "true")
        .build();
```

`mutate()` 基于原客户端的 Builder 配置复制一份新的 Builder；两个客户端共享不可变的底层策略对象，但后续配置互不影响。注意 Builder 不是线程安全的，不要在多线程里并发修改同一个 Builder。

### Connector Selection

`WebClient` 自己不实现网络 I/O，默认连接器由 `DefaultWebClientBuilder.initConnector()` 按 classpath 探测：

```java
private ClientHttpConnector initConnector() {
    if (REACTOR_NETTY_CLIENT_PRESENT) {
        return new ReactorClientHttpConnector();
    }
    else if (JETTY_CLIENT_PRESENT) {
        return new JettyClientHttpConnector();
    }
    else if (HTTP_COMPONENTS_CLIENT_PRESENT) {
        return new HttpComponentsClientHttpConnector();
    }
    else {
        return new JdkClientHttpConnector();
    }
}
```

因此 7.1.1 的默认优先级是 **Reactor Netty → Jetty Reactive Client → Apache HttpComponents 5 → JDK HttpClient**，并不是“只能配 Reactor Netty”。Spring Boot 4 则把连接器选择提升为显式配置项 `spring.http.clients.reactive.connector`（`reactor` / `jetty` / `http-components` / `jdk`），并发超时、重定向、SSL 也收口到统一的 `spring.http.clients.*`。

### Default Request

`defaultRequest` 在每次选择 HTTP 方法、创建请求规范时立刻执行，早于后续的单次请求设置：

```java
WebClient client = WebClient.builder()
        .defaultRequest(spec -> spec
                .header("X-Tenant", "default")
                .attribute("traceOrigin", "webclient"))
        .build();
```

默认头、默认 Cookie 在最终构建 `ClientRequest` 时写入，随后再被单次请求的同名值覆盖。因此“默认值兜底、单次请求覆盖”的直觉是成立的，但不要在 `defaultRequest` 里调用终结操作（`retrieve()` / `exchange()`），它只负责修改请求规范。

### API Version

7.0 起 `WebClient` 支持与 MVC/WebFlux 服务端一致的 API 版本化。`defaultApiVersion` 提供客户端级默认值，单次请求可用 `apiVersion(...)` 覆盖；`apiVersionInserter` 决定版本放在请求头、查询参数还是媒体类型中：

```java
WebClient client = WebClient.builder()
        .baseUrl("https://api.example.com")
        .defaultApiVersion("1.2")
        .apiVersionInserter(ApiVersionInserter.useHeader("X-API-Version"))
        .build();

client.get().uri("/orders").apiVersion("2.0").retrieve().bodyToMono(Order.class);
```

没有配置 `ApiVersionInserter` 却在请求上设置了版本时，构建请求会直接抛 `IllegalStateException`，而不是静默忽略。

## Request Specification

`WebClient` 的方法是终结操作之前的一串构造步骤，常用入口如下：

```java
Mono<Order> order = client.get()
        .uri("/orders/{id}", 42)
        .header(HttpHeaders.ACCEPT_LANGUAGE, "zh-CN")
        .cookie("session", sessionId)
        .attribute("tenant", tenantId)
        .retrieve()
        .bodyToMono(Order.class);
```

### URI

`uri(...)` 有几种重载，语义不同：

| 写法 | 语义 |
| :--- | :--- |
| `uri(String, Object...)` | 用 `UriBuilderFactory` 展开模板变量，变量按顺序或 `{name}` 匹配 |
| `uri(String, Map<String, ?>)` | 用命名变量展开模板 |
| `uri(Function<UriBuilder, URI>)` | 先拿到 `UriBuilder` 再自定义路径、查询参数与编码 |
| `uri(URI)` | 直接使用已经构造好的 URI；绝对 URI 会覆盖 `baseUrl` |

默认的 URI 模板由 `DefaultUriBuilderFactory` 处理。设置 `baseUrl` 后，相对路径会拼接在基地址后面；如果传入的已经是绝对 URI，则以绝对 URI 为准。模板变量本身不会自动做业务层校验，需要在进入客户端前保证 `id` 等变量已经过校验。

### Headers, Cookies and Attributes

`header` / `headers` 修改 HTTP 头，`cookie` / `cookies` 修改 Cookie，`attribute` / `attributes` 写入**请求级属性**。属性与 HTTP 头是两回事：属性只留在当前 `ClientRequest` 上，过滤器可以读取它做路由或审计，但不会自动发给服务端。`WebClientAdapter` 与 HTTP Interface 会把接口方法上的参数、上下文信息放到这些属性里。

`httpRequest(Consumer<ClientHttpRequest>)` 可以拿到连接器层的原始请求对象，用来设置某些框架未暴露的原生选项；它属于兜底口子，普通业务优先使用 `header` / `body` 等跨连接器 API。

### Body

请求体有值、发布者与自定义 `BodyInserter` 三类写法：

```java
Mono<Void> created = client.post()
        .uri("/orders")
        .contentType(MediaType.APPLICATION_JSON)
        .bodyValue(new CreateOrderRequest("book", 2))
        .retrieve()
        .toBodilessEntity()
        .then();

Flux<Order> streamed = client.post()
        .uri("/orders/batch")
        .contentType(MediaType.APPLICATION_NDJSON)
        .body(orderStream, Order.class)
        .retrieve()
        .bodyToFlux(Order.class);
```

`bodyValue` 适合单个对象；`body(Publisher, Class)` 适合流式上传，元素类型用于选择 `HttpMessageWriter`；表单与 multipart 使用 `BodyInserters.fromFormData(...)` / `fromMultipartData(...)`。请求体不会在组装阶段被提前写出，只有订阅后才会随着连接器写入。

### Request Execution Is Deferred

整条 fluent 链是惰性的：调用 `retrieve()` 只是创建 `ResponseSpec`，还没有发出请求；真正发起网络调用发生在 `Mono` / `Flux` 被订阅时。因此：

```java
Mono<Order> mono = client.get().uri("/orders/{id}", id).retrieve().bodyToMono(Order.class);

// 此时没有发请求；下面每次订阅都会重新执行一次请求
Order first = mono.block();
Order second = mono.block();
```

要把请求结果缓存给多个消费者，使用 `cache()`、`share()` 或在业务层只订阅一次；不要误以为 `Mono` 像普通值一样“拿到就固定了”。

## Exchange Pipeline

### Subscription and Filter Chain

`DefaultWebClient` 把一次请求的装配与执行拆成两步：先在非订阅阶段构建 `ClientRequest`，再在 `Mono.deferContextual` 里开启 Observation、组合过滤器并在订阅时执行：

```java
return Mono.deferContextual(contextView -> {
    Observation observation = ClientHttpObservationDocumentation.HTTP_REACTIVE_CLIENT_EXCHANGES
            .observation(observationConvention, DEFAULT_OBSERVATION_CONVENTION,
                    () -> new ClientRequestObservationContext(requestBuilder), observationRegistry);
    observation.parentObservation(contextView.getOrDefault(ObservationThreadLocalAccessor.KEY, null)).start();

    ExchangeFilterFunction filterFunction = new ObservationFilterFunction(observation.getContext());
    if (filterFunctions != null) {
        filterFunction = filterFunctions.andThen(filterFunction);
    }

    ClientRequest request = requestBuilder.build();
    Mono<ClientResponse> responseMono = Mono.defer(
            () -> filterFunction.apply(exchangeFunction).exchange(request));
    // ...
});
```

这段源码说明三件事：

1. **观察范围包住整个交换过程**。Observation 在订阅时启动，父 Observation 从 Reactor Context 读取；响应返回前取消会把上下文标记为 aborted，最终在 `doFinally` 停止 Observation。
2. **用户过滤器在外层，Observation 过滤器在最内层**。`filterFunctions.andThen(observationFilter)` 使请求先经过用户注册的过滤器，再进入观察过滤器，最后才到达 `ExchangeFunction`。因此鉴权、签名等过滤器看到的是原始请求；`doOnNext` 观察响应时能看到最终返回的 `ClientHttpResponse`。
3. **请求构建是延迟的**。`requestBuilder.build()` 在订阅时才执行，意味着 URI、请求头、API 版本等在订阅时定型；请求规范本身不要跨线程共享后并发修改。

`ExchangeFunction` 由 `ExchangeFunctions.create(connector, strategies)` 创建，负责调用 `ClientHttpConnector.connect(...)`、写入请求体并读取响应。连接失败、请求写入失败会在这一层被包装为 `WebClientRequestException`；响应状态与解码错误则交给上层处理。

### ExchangeFilterFunction

过滤器是一个“包住下一次交换”的函数：

```java
@FunctionalInterface
public interface ExchangeFilterFunction {
    Mono<ClientResponse> filter(ClientRequest request, ExchangeFunction next);

    default ExchangeFilterFunction andThen(ExchangeFilterFunction after) { ... }
}
```

常见写法：

```java
WebClient client = WebClient.builder()
        .filter((request, next) -> {
            ClientRequest signed = ClientRequest.from(request)
                    .header("X-Request-Id", requestId())
                    .build();
            return next.exchange(signed);
        })
        .filter(ExchangeFilterFunctions.limitResponseSize(1024 * 1024))
        .build();
```

要点：

- **过滤器按注册顺序执行**，最后注册的过滤器最靠近 `ExchangeFunction`；`limitResponseSize` 会读取并限制响应体，发现超限时放弃后续读取并返回错误。
- **短路**：过滤器可以直接返回 `Mono.error(...)` 而不调用 `next.exchange(...)`，请求不会发出。鉴权失败、租户校验适合这种短路。
- **不要提前消费响应体**：请求阶段过滤器不应读取响应；需要检查响应时使用响应装饰或 `exchangeToMono`，并确保响应体最终被读取或释放。
- **`ExchangeFilterFunctions` 自带工厂** 包括 `basicAuthentication`、`limitResponseSize`、`statusError` 等；它们比手写字符串拼接更安全，优先复用。
- 过滤器只处理 `ClientRequest` / `ClientResponse`，不会自动重试。需要重试时可以把重试逻辑放在下游操作符上，按异常类型与幂等性做过滤。

## Response Handling

### retrieve vs exchangeTo*

| 入口 | 行为 | 适用场景 |
| :--- | :--- | :--- |
| `retrieve()` | 返回 `ResponseSpec`，先执行状态处理，再按类型读取响应体 | 大多数请求；状态码错误默认转 `WebClientResponseException` |
| `exchangeToMono(...)` | 拿到原始 `ClientResponse`，由回调返回一个 `Mono` | 需要按状态码精确分支，或需要读取错误响应体 |
| `exchangeToFlux(...)` | 拿到原始 `ClientResponse`，由回调返回 `Flux` | 需要同时判断状态码并流式消费响应 |
| `exchange()` | 返回 `Mono<ClientResponse>`，完全手动管理资源 | 已弃用，不再使用 |

`retrieve()` 的常用终结方法：

```java
Mono<Order> body = client.get().uri("/orders/{id}", id)
        .retrieve()
        .bodyToMono(Order.class);

Mono<ResponseEntity<Order>> entity = client.get().uri("/orders/{id}", id)
        .retrieve()
        .toEntity(Order.class);

Mono<ResponseEntity<Flux<Order>>> stream = client.get().uri("/orders")
        .retrieve()
        .toEntityFlux(Order.class);
```

`toBodilessEntity()` 会读取并丢弃响应体，适用于只关心状态和响应头的请求；不要只调用 `retrieve()` 而不接任何响应消费方法，否则响应体不会被订阅，连接可能无法归还。

### Status Handler Ordering

`retrieve()` 的状态处理顺序由 `DefaultResponseSpec` 精确控制：

```java
public ResponseSpec onStatus(Predicate<HttpStatusCode> statusCodePredicate,
        Function<ClientResponse, Mono<? extends Throwable>> exceptionFunction) {
    int index = this.statusHandlers.size() - this.defaultStatusHandlerCount;
    this.statusHandlers.add(index, new StatusHandler(statusCodePredicate, exceptionFunction));
    return this;
}
```

构造 `DefaultResponseSpec` 时，客户端级 `defaultStatusHandler` 先放入列表，最后追加一个兜底 `status >= 400` 的 `DEFAULT_STATUS_HANDLER`。单次请求的 `onStatus` 插在客户端默认处理器之前，所以匹配顺序是：

1. 单次请求上声明的 `onStatus`（按声明顺序）；
2. Builder 上注册的 `defaultStatusHandler`（按注册顺序）；
3. 兜底：所有 `4xx` / `5xx` 转成 `WebClientResponseException`（未知状态码转 `UnknownHttpStatusCodeException`）。

```java
Mono<Order> order = client.get().uri("/orders/{id}", id)
        .retrieve()
        .onStatus(HttpStatusCode::is4xxClientError,
                response -> response.bodyToMono(ProblemDetail.class)
                        .map(problem -> new DownstreamException(problem.getDetail())))
        .onStatus(HttpStatusCode::is5xxServerError,
                response -> Mono.error(new DownstreamUnavailableException()))
        .bodyToMono(Order.class);
```

处理器返回的 `Mono` 如果发射异常，框架会在传播异常前释放尚未消费的响应体；如果处理器返回 `Mono.empty()`，`handleBodyMono` 中的 `switchIfEmpty(body)` 会继续读取正常响应体。需要“吞掉某个状态码并返回空结果”时，用 `exchangeToMono` 更直观：

```java
Mono<Order> order = client.get().uri("/orders/{id}", id)
        .exchangeToMono(response -> {
            if (response.statusCode().is2xxSuccessful()) {
                return response.bodyToMono(Order.class);
            }
            if (response.statusCode().value() == 404) {
                return Mono.empty();
            }
            return response.createException().flatMap(Mono::error);
        });
```

`exchangeToMono` 在回调正常返回、返回空或报错时，都会自动调用 `releaseIfNotConsumed(response)`；如果回调已经读取完响应体，释放是幂等的无操作；如果回调只返回了状态判断而没有读取响应体，框架会负责排空并释放连接。`exchangeToFlux` 同样在流结束或取消时清理，但流式场景要格外注意：先在回调里检查状态，再决定是否订阅响应体。

### Response Body Consumption

`ClientResponse` 的响应体是一次性流，重复消费会失败。`retrieve().bodyToMono(...)` 只适合“确定只有单个对象”的响应；集合响应使用 `bodyToFlux(...).collectList()` 或 `toEntityList(...)`，不要对多值响应调用 `bodyToMono`。`toEntityFlux(...)` 返回的 `ResponseEntity<Flux<T>>` 把状态、头与流式响应体一起交出来：先检查状态，再决定是否订阅内部 `Flux`；如果不准备消费内部流，仍要释放响应。

## Errors, Timeouts, Cancellation and Retries

### Exception Types

`WebClient` 的异常分为几层：

| 异常 | 触发点 | 说明 |
| :--- | :--- | :--- |
| `WebClientRequestException` | 连接建立、DNS、请求写入阶段 | 由 `ExchangeFunctions.exchange` 包装底层 I/O 异常 |
| `WebClientResponseException` | `retrieve()` 状态处理或手动 `createException()` | 携带状态码、响应头与响应体字节 |
| `UnknownHttpStatusCodeException` | 服务端返回非标准状态码 | `WebClientResponseException` 的子类 |
| `DecodingException` 等 `CodecException` | 响应体解码失败 | 属于编解码层异常，不会被再包成响应异常 |
| `IllegalStateException` / `IllegalArgumentException` | 配置缺失、请求构造错误 | 调用前就应暴露的编程错误 |

状态处理器或 `createException()` 生成的异常带有响应体解码函数，可以优先用强类型读取：

```java
try {
    Order order = client.get().uri("/orders/{id}", id)
            .retrieve()
            .bodyToMono(Order.class)
            .block();
}
catch (WebClientResponseException ex) {
    ProblemDetail detail = ex.getResponseBodyAs(ProblemDetail.class);
    log.warn("downstream status={} problem={}", ex.getStatusCode(), detail);
}
```

`createException()` 读取响应体时带有内存上限；如果错误响应体读取失败或超出 codec 上限，它会退化为空字节数组，此时 `getResponseBodyAsString()` 可能为空。不要把“异常里一定有完整错误体”当成契约。

### Timeouts

`Mono.timeout(Duration)` 是 Reactor 的订阅超时，不是连接超时、读取超时或响应头超时。它触发时会向上游发出 cancel，但不会改变底层连接器的超时设置：

```java
Mono<Order> order = client.get().uri("/orders/{id}", id)
        .retrieve()
        .bodyToMono(Order.class)
        .timeout(Duration.ofSeconds(2));   // 业务级总时限，取消上游订阅
```

连接超时、读取超时、连接池、TLS 与响应超时应在 `ClientHttpConnector` / HTTP 引擎层配置。Reactor Netty 的常见配置如下：

```java
HttpClient httpClient = HttpClient.create()
        .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 1_000)
        .responseTimeout(Duration.ofSeconds(2));

WebClient client = WebClient.builder()
        .clientConnector(new ReactorClientHttpConnector(httpClient))
        .build();
```

在 Spring Boot 4.2.1 中优先用统一配置：

```yaml
spring:
  http:
    clients:
      connect-timeout: 1s
      read-timeout: 2s
      redirects: follow
      reactive:
        connector: reactor
```

`spring.http.clients.read-timeout` 与 Reactor Netty 的 `responseTimeout` 不是同一个维度的配置，具体映射由 Boot 的连接器构建器负责；无论用哪一层，都要在业务超时之外给连接与读取设置确定的上限，否则慢下游会长期占用连接与事件循环资源。

### Cancellation

`WebClient` 对取消是协作式的：订阅被取消后，Reactor 信号沿操作符链向上游传播，连接器释放当前请求对应的资源。Observation 在“响应尚未返回就取消”时把 `ClientRequestObservationContext` 标记为 aborted。业务上若使用 `timeout`、`takeUntil`、`switchIfEmpty` 等会取消上游的操作符，要确认取消后的副作用（例如写请求已经发出但未收到响应）是否可接受。

### Retries

重试必须同时满足“异常可重试”和“请求幂等”两个条件。连接失败、部分 5xx 可能值得重试；4xx、解码错误与业务校验失败不应重试：

```java
Mono<Order> order = client.get().uri("/orders/{id}", id)
        .retrieve()
        .bodyToMono(Order.class)
        .timeout(Duration.ofSeconds(2))
        .retryWhen(Retry.backoff(3, Duration.ofMillis(200))
                .filter(ex -> ex instanceof WebClientRequestException
                        || (ex instanceof WebClientResponseException w
                                && w.getStatusCode().is5xxServerError())));
```

POST 创建订单、支付等非幂等请求不要直接套通用重试；确实要重试时使用幂等键，并在服务端保证重复请求可去重。Spring Cloud Gateway / LoadBalancer 层的重试属于网关与负载均衡策略，不等同于客户端这里的 Reactor 重试。

## Streaming and Backpressure

`WebClient` 的流式能力来自响应体解码器与 Reactor 背压。常见流式场景：

```java
Flux<ServerSentEvent<OrderEvent>> events = client.get()
        .uri("/orders/events")
        .accept(MediaType.TEXT_EVENT_STREAM)
        .retrieve()
        .bodyToFlux(new ParameterizedTypeReference<ServerSentEvent<OrderEvent>>() {});

Flux<Order> ndjson = client.get()
        .uri("/orders/export")
        .accept(MediaType.APPLICATION_NDJSON)
        .retrieve()
        .bodyToFlux(Order.class);
```

- **SSE / NDJSON**：`bodyToFlux` 会按行或按事件逐步解码，消费者通过 `request(n)` 施加背压；不要在流上调用 `collectList()` 后再处理，否则等于把整个无限流缓存在内存里。
- **原始字节流**：`bodyToFlux(DataBuffer.class)` 拿到的是池化缓冲区，每个 `DataBuffer` 必须被释放。把字节转交给下游写出时使用 `writeWith` / `DataBufferUtils`，不要只读取不释放。
- **`toEntityFlux` 与 `exchangeToFlux`**：需要先看状态码再决定是否消费流时使用。`toEntityFlux` 返回 `ResponseEntity<Flux<T>>`；`exchangeToFlux` 的回调可以按状态码返回 `Flux`，并在未消费时由框架释放响应体。
- **限流保护**：对下游响应不设上限时，恶意或异常的大响应体可能占满内存；`ExchangeFilterFunctions.limitResponseSize(...)` 适合给非流式响应加保护。

## Codecs and Memory

请求体写出与响应体读入由 `ClientCodecConfigurer` 管理的 reader / writer 完成；默认集与 `RestClient` 同源，JSON、文本、表单、multipart、SSE、NDJSON 等都有对应编解码器。需要调整缓冲上限或注册自定义 codec 时：

```java
WebClient client = WebClient.builder()
        .codecs(configurer -> {
            configurer.defaultCodecs().maxInMemorySize(2 * 1024 * 1024);
            configurer.customCodecs().register(new CustomCodec());
        })
        .build();
```

默认 `maxInMemorySize` 为 **256 KB**（按 codec 的单个聚合缓冲计算）。它影响 `bodyToMono(byte[].class)`、`createException()` 读取错误体、`DataBufferUtils.join` 等聚合路径；流式 `bodyToFlux(String.class)` / `DataBuffer` 不会把整条流一次性聚合。不要把 `maxInMemorySize` 无脑调到非常大：错误体、慢下游和流式响应的内存风险会一起放大，应该按接口粒度设置上限。

`ExchangeStrategies` 可以整体替换 codec 集合，`codecs(...)` 则是在默认策略上增量调整；自定义 `ExchangeStrategies` 时注意不要丢掉默认的流式 reader，除非明确要接管全部编解码行为。

## Observation and Context Propagation

`WebClient.Builder` 提供 `observationRegistry` 与 `observationConvention`。请求交换的 Observation 名为 `http.client.requests`（由 `ClientHttpObservationDocumentation.HTTP_REACTIVE_CLIENT_EXCHANGES` 定义），在订阅时创建，`parentObservation` 从 Reactor Context 中的 `ObservationThreadLocalAccessor.KEY` 读取：

```java
WebClient client = WebClient.builder()
        .observationRegistry(observationRegistry)
        .build();
```

Observation 上下文会记录请求方法、URI 模板、响应状态与异常；如果订阅在响应返回前被取消，会记录 aborted 标记。URI 模板来自 `uri(...)` 设置的 `URI_TEMPLATE_ATTRIBUTE`，所以优先用带模板变量的 `uri("/orders/{id}", id)`，而不是手工拼接完整 URL，否则监控里的 URI 基数会被高基数路径撑爆。

响应式链路中没有线程本地作用域，跨线程传播的载体是 Reactor `Context`：

```java
Mono<Order> result = client.get().uri("/orders/{id}", id)
        .retrieve()
        .bodyToMono(Order.class)
        .contextWrite(ctx -> ctx.put("tenant", tenantId));
```

如果业务依赖 `ThreadLocal`（MDC、SecurityContext 的旧式访问器），需要配合 Reactor 的上下文传播机制（如 `Hooks.enableAutomaticContextPropagation()`）或显式从 `Context` 取值；不要把 `ThreadLocal` 当作跨响应流稳定的存储。WebClient 与 WebFlux 服务端的 Context 方向相反：客户端 `contextWrite` 影响的是下游读取者，而不是上游生产者。

## HTTP Interface and Boot 4 Auto-Configuration

### HTTP Interface

声明式 HTTP Interface 的响应式适配器是 `WebClientAdapter`：

```java
interface OrderApi {
    @GetExchange("/orders/{id}")
    Mono<Order> findById(@PathVariable String id);
}

OrderApi api = HttpServiceProxyFactory
        .builderFor(WebClientAdapter.create(client))
        .build()
        .createClient(OrderApi.class);
```

`WebClientAdapter` 把 `HttpRequestValues` 转成 `WebClient` 请求规范：设置方法、URI 模板、头、Cookie、API 版本与请求体，并总是通过 `retrieve()` 读取响应，因此状态处理与异常映射沿用 `WebClient` 的规则。代理方法的返回类型决定响应消费方式（`Mono<T>`、`Flux<T>`、`ResponseEntity<T>` 等）。

### Boot 4 Builder and Connector

Spring Boot 4.2.1 的 `WebClientAutoConfiguration` 自动配置一个 **prototype 作用域**的 `WebClient.Builder`：

```java
@Bean
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
@ConditionalOnMissingBean
WebClient.Builder webClientBuilder(ObjectProvider<WebClientCustomizer> customizerProvider) {
    WebClient.Builder builder = WebClient.builder();
    customizerProvider.orderedStream().forEach((customizer) -> customizer.customize(builder));
    return builder;
}
```

注入 `WebClient.Builder` 时每次都会拿到新的 Builder 并已应用所有 `WebClientCustomizer`；如果自己定义 `WebClient.Builder` Bean，Boot 会退让。构建时通常是这样：

```java
@Service
class OrderGateway {
    private final WebClient client;

    OrderGateway(WebClient.Builder builder) {
        this.client = builder.baseUrl("https://api.example.com").build();
    }
}
```

不要把一个注入的 Builder 当作单例字段反复修改，也不要在多线程中共享它。全局配置通过 `WebClientCustomizer` / `WebClientCodecCustomizer` 注入，连接器由 `ReactiveHttpClientAutoConfiguration` 根据 `spring.http.clients.*` 与 `spring.http.clients.reactive.connector` 创建；如果 classpath 上存在 `ClientHttpConnector` Bean，Boot 会通过 `Order(0)` 的 customizer 将其装入 Builder。JDK 连接器在 `spring.threads.virtual.enabled=true` 时使用虚拟线程执行器。

### HTTP Service Groups

Boot 4 把 HTTP Interface 的“服务分组”也纳入自动配置：`@ImportHttpServices` 按组注册接口与代理，`spring.http.serviceclient.<group>.*` 配置该组的基地址、默认头、超时、重定向、SSL 与 API 版本；`WebClientHttpServiceGroupConfigurer` 用于进一步定制每个组的 `WebClient.Builder`：

```java
@Configuration
@ImportHttpServices(group = "billing", types = BillingApi.class)
class BillingClientConfiguration {
}
```

```yaml
spring:
  http:
    serviceclient:
      billing:
        base-url: https://billing.example.com
        connect-timeout: 1s
        read-timeout: 2s
        ssl:
          bundle: billing
        apiversion:
          default-version: "2.0"
```

分组配置器先为每组创建 Builder，再由 `WebClientCustomizer` 应用全局定制；Boot 只在该分组对应的 `HttpServiceProxyRegistry` 存在时启用 `ReactiveHttpServiceClientAutoConfiguration`。如果项目没有引入 HTTP Interface 或没有注册分组，这部分自动配置不会参与。

<div style="text-align: center;">

![WebClient 与 Boot 4.2.1 自动配置](img/webclient-boot-autoconfig.svg)

</div>

<p style="text-align: center;">图 2. WebClient 与 Boot 4.2.1 自动配置：左侧是 WebClient.Builder 的 prototype 装配与 customizer 顺序，中部是 ReactiveHttpClientAutoConfiguration 的连接器与全局设置，右侧是 HTTP Service Group 的属性与配置器如何汇入同一个 Builder。</p>

## Common Pitfalls

- **只组装不订阅**：fluent 链是冷的，没有订阅就不会发请求；反过来，同一个 `Mono` 订阅两次会发两次请求。
- **只调用 `retrieve()` 不消费响应**：`retrieve()` 只是返回 `ResponseSpec`，至少要接 `bodyToMono` / `bodyToFlux` / `toBodilessEntity` / `toEntity*` 之一，否则响应体不会被读取与释放。
- **`exchangeToMono` 回调不处理响应体**：框架会兜底释放，但不要在回调里只做状态判断又额外读取流的一半；流式读取要么完整消费，要么交给框架释放。
- **用 `Mono.timeout` 代替连接/读取超时**：业务超时与连接器超时是两层保护，缺少连接器超时时，慢连接或慢响应仍可能长期占用资源。
- **在事件循环里 `block()`**：WebFlux 事件循环线程不能被阻塞；非阻塞链路中不要在 `WebClient` 后直接 `block()`，让调用方继续组合 `Mono` / `Flux`。
- **把默认 `maxInMemorySize` 当作无限缓冲**：默认聚合上限 256 KB，大响应体要按场景使用流式读取或显式调整 codec 上限。
- **非幂等请求重试**：网络错误“没收到响应”不等于服务端没执行；POST 重试要配合幂等键。
- **共享可变 Builder**：`WebClient` 线程安全，Builder 不安全；Boot 注入的 prototype Builder 也不要缓存成可变单例。
- **把 `ThreadLocal` 当跨线程上下文**：响应式链上使用 Reactor `Context` 或显式上下文传播。

## Links

- [RestClient](/docs/CS/Framework/Spring/RestClient.md)
- [webflux](/docs/CS/Framework/Spring/webflux.md)
- [Reactive](/docs/CS/Framework/Spring/Reactive.md)
- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [JDBC](/docs/CS/Framework/Spring/JDBC.md)

## References

1. [Spring Framework Reference — WebClient](https://docs.spring.io/spring-framework/reference/web/webflux-webclient.html)
2. [Spring Framework Reference — HTTP Service Clients](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)
3. [Spring Boot Reference — Rest Clients](https://docs.spring.io/spring-boot/reference/io/rest-clients.html)
4. [Spring Framework 7.1.1 API — WebClient](https://docs.spring.io/spring-framework/docs/7.1.1/javadoc-api/org/springframework/web/reactive/function/client/WebClient.html)