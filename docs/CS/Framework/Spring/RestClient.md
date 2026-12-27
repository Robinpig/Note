## Introduction

`RestClient` 是 Spring Framework 6.1 引入的**同步** HTTP 客户端，位于 `spring-web` 的 `org.springframework.web.client` 包。它的 API 形态与 `WebClient` 同源——同样是 `uri` / `header` / `retrieve` / `exchange` 的 fluent 链式风格，但底层是阻塞式调用，返回值直接是响应体或 `ResponseEntity`，不需要 `Mono` / `Flux`。

Spring 7.1 起，`RestTemplate` 被正式标记为弃用、计划在 8.0 移除：

```java
@Deprecated(since = "7.1", forRemoval = true)
@SuppressWarnings("removal")
public class RestTemplate extends InterceptingHttpAccessor implements RestOperations {
```

因此新代码应统一使用 `RestClient`；存量 `RestTemplate` 可以逐步迁移，`RestClient` 也提供了从 `RestTemplate` 复用配置的构造入口。

> 源码基线：`spring-web` **7.1.1** 官方源码。正文片段均取自该版本，不引用源码行号；为便于阅读，代码块省略了 Javadoc 注释，方法体保持原样。

<div style="text-align: center;">

![RestClient 架构与同步请求管线](img/restclient-architecture.svg)

</div>

<p style="text-align: center;">图 1. RestClient 架构与同步请求管线：从 Builder 配置、请求工厂与消息转换器，到 fluent API 的 retrieve / exchange，再到 RestClientResponseException 与 HTTP Interface 代理两条上层用法。</p>

## Modes

`RestClient` 同时具备 `RestTemplate` 的阻塞语义与 `WebClient` 的链式 API；底层 HTTP 引擎、消息转换器、拦截器、可观测性都沿用 `spring-web` 现有抽象。

| 组件 | 定位 | 方式 | 响应模型 |
| :--- | :--- | :--- | :--- |
| `RestClient` | 同步 HTTP 客户端，7.x 的默认推荐 | Fluent API | 直接返回响应体 / `ResponseEntity` / `ResponseSpec` |
| `RestTemplate` | 传统同步客户端，7.1 起弃用、8.0 移除 | 方法模板（`getForObject` 等） | 直接返回响应体 / `ResponseEntity` |
| `WebClient` | 响应式 HTTP 客户端，位于 `spring-webflux` | Fluent API | `Mono` / `Flux` |

## RestClient

### Create RestClient

最简用法是静态工厂 `RestClient.create()`；生产环境通常通过 `RestClient.Builder` 注入并集中配置：

```java
RestClient client = RestClient.builder()
        .baseUrl("https://api.example.com")
        .defaultHeader("X-App", "order-service")
        .defaultHeader(HttpHeaders.ACCEPT, MediaType.APPLICATION_JSON_VALUE)
        .requestInterceptor((request, body, execution) -> {
            request.getHeaders().add("X-Trace-Id", traceId());
            return execution.execute(request, body);
        })
        .build();
```

`RestClient.Builder` 常用配置项：

- `baseUrl`：统一前缀，结合 `uri` 中的相对路径使用；
- `defaultHeader` / `defaultCookie` / `defaultRequest` / `defaultUriVariables`：每次请求默认携带的内容；
- `requestFactory(ClientHttpRequestFactory)`：指定底层 HTTP 引擎；
- `configureMessageConverters(Consumer<HttpMessageConverters.ClientBuilder>)`：7.0 起的推荐入口，在默认转换器基础上调整请求体 / 响应体编解码器（旧的 `messageConverters(...)` 重载已标记弃用）；
- `defaultStatusHandler` / `defaultStatusHandler(Predicate, ErrorHandler)`：把特定状态码转成业务异常（`ResponseErrorHandler` 重载在 7.1 已弃用）；
- `requestInterceptor` / `requestInterceptors`：请求前后织入逻辑；
- `observationRegistry` / `observationConvention`：接入可观测性；
- `uriBuilderFactory` / `defaultUriVariables` / `defaultApiVersion`：统一 URI 模板展开与 API 版本插入；`baseUrl` 与 `uriBuilderFactory` 同时存在时以后者为准。

#### Default Request Factory

不显式指定 `requestFactory` 时，7.1.1 的 `DefaultRestClientBuilder` 按 classpath 依赖优先级选择：

```java
	private ClientHttpRequestFactory initRequestFactory() {
		if (this.requestFactory != null) {
			return this.requestFactory;
		}
		else if (HTTP_COMPONENTS_CLIENT_PRESENT) {
			return new HttpComponentsClientHttpRequestFactory();
		}
		else if (JETTY_CLIENT_PRESENT) {
			return new JettyClientHttpRequestFactory();
		}
		else if (REACTOR_NETTY_CLIENT_PRESENT) {
			return new ReactorClientHttpRequestFactory();
		}
		else if (JDK_CLIENT_PRESENT) {
			// java.net.http module might not be loaded, so we can't default to the JDK HttpClient
			return new JdkClientHttpRequestFactory();
		}
		else {
			return new SimpleClientHttpRequestFactory();
		}
	}
```

注意这与 `RestTemplate` 的默认值不同：`RestTemplate` 默认使用 `SimpleClientHttpRequestFactory`（基于 `HttpURLConnection`）；`RestClient` 会优先选用 classpath 上存在的 Apache HttpClient、Jetty Client、Reactor Netty，最后才退回 JDK `HttpClient` 或 `HttpURLConnection`。依赖变化可能悄悄改变连接池与超时语义，生产环境建议显式指定 `requestFactory`。

7.1.1 中几个内置实现的超时口径也不一致：`SimpleClientHttpRequestFactory`、`HttpComponentsClientHttpRequestFactory` 默认不带读超时，`JdkClientHttpRequestFactory` 的读超时为 `null`，`ReactorClientHttpRequestFactory` 默认同样不设超时；而 `JettyClientHttpRequestFactory` 的内部字段默认 `readTimeout = 10_000`（10 秒）。因此“没配置超时”并不等于“各引擎行为一致”，至少要显式设置连接超时和读超时。

### Retrieve

`retrieve()` 是大多数场景的入口：自动把响应体反序列化为目标类型，并把 4xx / 5xx 转成 `RestClientResponseException`。

```java
// 1. 简单对象
Order order = client.get()
        .uri("/orders/{id}", 42)
        .retrieve()
        .body(Order.class);

// 2. 需要状态码 / 响应头时
ResponseEntity<Order> entity = client.get()
        .uri("/orders/{id}", 42)
        .retrieve()
        .toEntity(Order.class);

// 3. 必须非空：响应体为 null 时抛 IllegalStateException
Order required = client.get()
        .uri("/orders/{id}", 42)
        .retrieve()
        .requiredBody(Order.class);

// 4. 泛型响应
List<Order> orders = client.get()
        .uri("/orders")
        .retrieve()
        .body(new ParameterizedTypeReference<List<Order>>() {});

// 5. 无响应体（DELETE / HEAD）
ResponseEntity<Void> deleted = client.delete()
        .uri("/orders/{id}", 42)
        .retrieve()
        .toBodilessEntity();

// 6. 自定义状态处理
Order fallback = client.get()
        .uri("/orders/{id}", 42)
        .retrieve()
        .onStatus(HttpStatusCode::is4xxClientError, (req, res) -> {
            throw new OrderNotFoundException(req.getURI());
        })
        .body(Order.class);
```

`ResponseSpec` 提供的方法可归纳为：

| 方法 | 说明 |
| :--- | :--- |
| `body(Class<T>)` / `body(ParameterizedTypeReference<T>)` | 反序列化响应体，可为 null |
| `requiredBody(...)` | 响应体为 null 时抛 `IllegalStateException` |
| `toEntity(...)` | 返回 `ResponseEntity<T>`，携带状态码、响应头 |
| `toBodilessEntity()` | 忽略响应体，返回 `ResponseEntity<Void>` |
| `onStatus(Predicate, ErrorHandler)` | 对匹配的状态码调用自定义处理器 |
| `hint(String, Object)` | 向底层请求工厂传递提示（如响应体缓冲策略） |

请求体通过 `body(...)` 发送，自动经 `HttpMessageConverter` 序列化：

```java
Order created = client.post()
        .uri("/orders")
        .contentType(MediaType.APPLICATION_JSON)
        .accept(MediaType.APPLICATION_JSON)
        .body(new CreateOrderRequest("SKU-1", 2))
        .retrieve()
        .body(Order.class);
```

路径变量与查询参数都走 URI 模板展开，默认会做必要的编码；`baseUrl` 与相对 `uri` 拼接，不要在 `uri` 中重复 `baseUrl` 主机。

### Message Converters

请求体序列化、响应体反序列化都交给 `HttpMessageConverter`。7.1.1 的 `DefaultRestClientBuilder` 在 `build()` 时调用 `initMessageConverters()`：先创建 `HttpMessageConverters.forClient()`，未显式传入自定义列表时执行 `registerDefaults()` 按 classpath 探测默认转换器，再依次应用通过 `configureMessageConverters(...)` 注册的配置器，最后 `build()` 出转换器列表。

默认转换器的排列顺序决定了内容协商的优先级：

1. **自定义转换器**：`addCustomConverter(...)` 添加的转换器排在最前；
2. **基础转换器**：`ByteArrayHttpMessageConverter`、`StringHttpMessageConverter`、表单转换器、`ResourceHttpMessageConverter` 与 `MultipartHttpMessageConverter`；
3. **核心转换器**：Kotlin Serialization JSON、JSON、Smile、CBOR、YAML、XML、Protobuf、Atom、RSS。JSON 默认优先选 **Jackson 3**（存在 `tools.jackson.databind.ObjectMapper` 时用 `JacksonJsonHttpMessageConverter`），其次才是 Jackson 2（`MappingJackson2HttpMessageConverter`）、Gson、JSON-B；XML、Smile、CBOR、YAML 的 Jackson 3 / Jackson 2 选择同理。

需要替换某个 JSON 转换器或前置自定义转换器时，用 7.0 起的配置器入口：

```java
RestClient client = RestClient.builder()
        .configureMessageConverters(converters -> converters
                .addCustomConverter(new MyProtobufConverter())
                .withJsonConverter(myJsonConverter))
        .build();
```

`addCustomConverter` 把转换器放到默认列表之前，适合优先处理自定义媒体类型；`withJsonConverter` / `withXmlConverter` 等则替换对应槽位的默认实现。写请求体时若没有任何转换器能处理该类型与 `Content-Type`，`writeWithMessageConverters` 抛 `RestClientException`；读响应体时若响应 `Content-Type` 不被任何转换器支持，`HttpMessageConverterExtractor` 抛 `UnknownContentTypeException`（同样继承 `RestClientException`）。`messageConverters(Iterable)` 与 `messageConverters(Consumer<List<...>>)` 在 7.0 已弃用，新代码不要再使用。

### Exchange

`exchange` 适用于需要完全控制请求构造与响应读取的场景，例如流式上传 / 下载、自定义错误映射、同时读写状态与响应体：

```java
String result = client.get()
        .uri("/orders/{id}/export", 42)
        .exchange((request, response) -> {
            if (response.getStatusCode().isError()) {
                throw new IllegalStateException("export failed: " + response.getStatusCode());
            }
            return new String(response.getBody().readAllBytes(), StandardCharsets.UTF_8);
        });
```

`exchange` 的回调参数是 `RestClient.RequestHeadersSpec.ConvertibleClientHttpResponse`，可以拿到状态码、响应头与原始 `InputStream`；回调内抛出的异常会原样传播，不会经过 `ResponseSpec` 的错误处理器。需要“先看状态码再决定反序列化成哪个类型”时，`exchange` 比 `retrieve` 更直接。

### Error Handling

`retrieve()` 默认对 4xx / 5xx 抛出 `RestClientResponseException` 的子类：

- `HttpClientErrorException`：4xx；
- `HttpServerErrorException`：5xx；
- `UnknownHttpStatusCodeException`：非标准状态码。

这些异常继承 `RestClientException`（`RestClientException extends NestedRuntimeException`），并携带状态码、响应头、响应体：

```java
try {
    Order order = client.get()
            .uri("/orders/{id}", 42)
            .retrieve()
            .body(Order.class);
}
catch (RestClientResponseException ex) {
    HttpStatusCode status = ex.getStatusCode();
    String body = ex.getResponseBodyAsString();
    ErrorResponse error = ex.getResponseBodyAs(ErrorResponse.class);
    // 按 status / error 做业务降级
}
```

状态处理器的优先级需要在 7.1.1 的源码里确认，不能简单理解成“`onStatus` 覆盖默认处理器”：

- `DefaultResponseSpec` 构造时先加入 Builder 上的全部 `defaultStatusHandler`，最后一个位置再放入内置的默认处理器（把 4xx / 5xx 转成 `RestClientResponseException`）；
- 链式调用 `.onStatus(...)` 时，本次请求的处理器被插入到 `defaultStatusHandlers` **之前**，而不是替换它们；
- `applyStatusHandlers` 按列表顺序找到第一个匹配项后立即返回并停止遍历。

因此实际优先级是：**本次请求的 `onStatus` → Builder 的 `defaultStatusHandler` → 内置默认处理器**。如果某个 `defaultStatusHandler` 的谓词很宽（例如匹配所有 4xx），又期望在单个调用点改写其中一种状态码，就要意识到本次 `onStatus` 会先命中；相反，如果本次 `onStatus` 没匹配上，仍会落到 Builder 的处理器。另一个容易忽略的点是：`exchange(...)` 走的是原始 `exchangeInternal`，**不会**经过这套 `StatusHandler` 列表，需要自己在回调里判断状态码。

常用技巧：

- 用 `onStatus` 把 404 等状态码映射为业务异常，避免上层判断 HTTP 细节；
- 用 `defaultStatusHandler` 在 Builder 上统一处理通用错误（如 401 刷新令牌后重试需在拦截器层完成）；
- 7.1 中 `getRawStatusCode()` 已移除，统一用 `HttpStatusCode getStatusCode()`；
- 需要重试时，在 `RestClient` 外层结合 `spring-retry` 或 Resilience4j 使用，避免在拦截器里递归重发造成无限重试。

### Observation and Metrics

`DefaultRestClient` 在每次请求时将观测范围包在“写请求体 → 拦截器 → 引擎发送 → 状态处理 / 响应读取”之外。若配置了非 `NOOP` 的 `ObservationRegistry`：

- 创建名为 `HTTP_CLIENT_EXCHANGES` 的 observation（`ClientHttpObservationDocumentation.HTTP_CLIENT_EXCHANGES`），上下文是 `ClientRequestObservationContext`；
- 请求 URI 模板会保存在 request attributes 中并写入上下文，默认约定 `DefaultClientRequestObservationConvention` 用它生成低基数标签，而不是把完整 URI 当 tag；
- `IOException` 会被包装为 `ResourceAccessException` 并记录到 observation；其他异常同样通过 `observation.error(...)` 记录；
- observation scope 与 observation 在 `finally` 中关闭；只有非流式结果才会在结束时关闭响应，流式读取由调用方负责关闭。

配置入口：

```java
RestClient client = RestClient.builder()
        .observationRegistry(observationRegistry)
        .observationConvention(new DefaultClientRequestObservationConvention())
        .build();
```

Spring Boot 会自动提供 `ObservationRegistry` 并定制 `RestClient.Builder`；如果自己 `new` Builder，默认是 `ObservationRegistry.NOOP`，不会产生指标与链路数据。

### HTTP Interface

Spring 6 起支持用 `@HttpExchange` 声明式 HTTP 接口，`RestClient` 作为同步执行引擎：

<div style="text-align: center;">

![RestClient HTTP Interface 代理链路](img/restclient-http-interface-pipeline.svg)

</div>

<p style="text-align: center;">图 2. RestClient HTTP Interface 代理链路：接口注解先经 HttpServiceProxyFactory 建成 JDK 代理，每次调用由 HttpServiceMethod 解析参数生成 HttpRequestValues，再经 RestClientAdapter 落到 RestClient 的同步请求管线。</p>

```java
@HttpExchange("/orders")
public interface OrderClient {

    @GetExchange("/{id}")
    Order getOrder(@PathVariable long id);

    @PostExchange
    Order create(@RequestBody CreateOrderRequest request);

    @GetExchange
    List<Order> list(@RequestParam(required = false) OrderStatus status);
}
```

手动创建代理：

```java
RestClient restClient = RestClient.builder().baseUrl("https://api.example.com").build();

HttpServiceProxyFactory factory = HttpServiceProxyFactory
        .builderFor(RestClientAdapter.create(restClient))
        .build();

OrderClient orderClient = factory.createClient(OrderClient.class);
```

在 Spring 上下文里也可以用 `@ImportHttpServices` 批量注册：

```java
@Configuration
@ImportHttpServices(group = "orders", types = OrderClient.class)
class HttpClientConfiguration {
}
```

`@ImportHttpServices` 支持 `value` / `types` 指定接口，`basePackageClasses` / `basePackages` 扫描接口，以及 `group` 区分不同客户端组的 `RestClient.Builder` 配置；它返回的代理由 `HttpServiceProxyRegistry` 创建，底层同样经 `RestClientAdapter` 走 `RestClient`。若多个接口共用一组配置，可以注册 `RestClientHttpServiceGroupConfigurer`（7.0+）：

```java
@Bean
RestClientHttpServiceGroupConfigurer ordersGroupConfigurer() {
    return groups -> groups.filterByName("orders")
            .forEachClient((group, builder) -> builder
                    .defaultHeader("X-App", "orders")
                    .requestFactory(myRequestFactory));
}
```

#### Proxy Pipeline in 7.1.1

`HttpServiceProxyFactory.createClient(Class<S>)` 会为接口生成一个 JDK 动态代理，并把接口方法映射成 `HttpServiceMethod`；代理的 `MethodInterceptor` 在调用时只做两件事：按 `Method` 找到对应的 `HttpServiceMethod`，把实参数组交给它。真正的转换发生在 `HttpServiceMethod.invoke`：

1. **参数解析**：`HttpServiceProxyFactory` 初始化一组 `HttpServiceArgumentResolver`，按“自定义解析器 → 内置解析器”的顺序尝试。内置解析器覆盖 `@RequestHeader`、`@RequestBody`、`@PathVariable`、`@RequestParam`、`@RequestPart`、`@CookieValue`、`@RequestAttribute`、`@Url`、`UriBuilderFactory` 与 `HttpMethod`，每个解析器只处理自己认识的参数；
2. **构造 `HttpRequestValues`**：`HttpServiceMethod` 的 `HttpRequestValuesInitializer` 从接口和方法的 `@HttpExchange` 元数据中取出 URL 模板、HTTP 方法、内建头等，再叠加解析器填入的实参，最终得到一个 `HttpRequestValues`；
3. **适配到 RestClient**：`RestClientAdapter` 实现 `HttpExchangeAdapter`，`RestClientAdapter.create(restClient)` 把它包进代理工厂。不同返回类型映射到不同的 `exchangeXxx` 方法——`void` 走 `exchange`、`HttpHeaders` 走 `exchangeForHeaders`、`ResponseEntity<T>` 走 `exchangeForEntity`、普通对象走 `exchangeForBody`；
4. **执行**：`RestClientAdapter.newRequest(HttpRequestValues)` 调 `restClient.method(method)`，按 `HttpRequestValues` 设置 URI、头、Cookie、`apiVersion`、attributes 与 body，然后 `retrieve()` 交给前面的 `RestClient` 同步管线（拦截器、请求工厂、状态处理器、消息转换器、observation）。

注意 `RestClientAdapter.supportsRequestAttributes()` 返回 `true`：接口方法上的 `@RequestAttribute` 以及 `HttpRequestValues` 的 attributes 会透传进 `ClientHttpRequest`，供请求工厂或日志等拦截器读取。`RestClientAdapter` 的 `exchangeForBody` 最终调用的是 `retrieve().body(...)`，所以 4xx / 5xx 仍按 `RestClient` 的 `StatusHandler` 规则抛出 `RestClientResponseException`；而 `void` / `HttpHeaders` 走 `toBodilessEntity()`，响应体不会被反序列化。

### Behind the Scenes

一次 `client.get().uri(...).retrieve().body(...)` 的同步执行链路大致如下：

1. `RestClient` 实现把 fluent 调用累积为 `ClientHttpRequest` 的构造参数（URI、方法、请求头、请求体）；
2. `ClientHttpRequestFactory` 创建底层请求：默认按依赖优先级选引擎，也可显式指定；
3. `ClientHttpRequestInterceptor` 链按序执行，再交给具体引擎发送；
4. 响应回到 `ResponseSpec`：先按“本次 `onStatus` → Builder `defaultStatusHandler` → 内置默认处理器”的顺序匹配，命中后不再继续；未命中自定义处理器时由内置默认处理器对 4xx / 5xx 抛 `RestClientResponseException`；
5. `HttpMessageConverter` 按 `Content-Type` 与目标类型选择转换器完成反序列化；
6. 若配置了 `ObservationRegistry`，`DefaultRestClient` 在发送前后记录 `HTTP_CLIENT_EXCHANGES` observation，并把 URI 模板、响应与异常写入 observation 上下文。

与 `RestTemplate` 的差异点包括：`RestClient` 的 fluent API 不可变复用（同一个 `RestClient` 线程安全），错误处理模型更接近 `WebClient`（`onStatus` 而非 `ResponseErrorHandler` 接口），并且请求 / 响应转换与观测上下文是从 `RestTemplate` 迁移过来的同一套抽象。

### Migration from RestTemplate

- `RestTemplate` 的 `getForObject` / `postForEntity` 改为 `get().uri(...).retrieve().body(...)` / `post().uri(...).body(...).retrieve().toEntity(...)`；
- `ErrorHandler` 改为 `defaultStatusHandler` 或 `onStatus`；默认错误抛出的异常体系由 `HttpStatusCodeException` 变为 `RestClientResponseException`；
- 旧 `RestTemplate` 的拦截器、消息转换器、请求工厂、观测配置可以通过 `RestClient.builder(restTemplate)` 一键继承，再逐步替换调用点；
- 需要阻塞调用的响应式代码、WebFlux 服务内仍用 `WebClient`；Servlet 栈同步调用优先 `RestClient`。

### RestClient vs RestTemplate vs WebClient

| 维度 | `RestClient` | `RestTemplate` | `WebClient` |
| :--- | :--- | :--- | :--- |
| 是否阻塞 | 阻塞 | 阻塞 | 非阻塞 |
| 状态 | 6.1 引入，7.x 主推 | 7.1 弃用、8.0 移除 | 主推的响应式客户端 |
| API 风格 | Fluent (`retrieve` / `exchange`) | 模板方法 | Fluent (`retrieve` / `exchangeToMono`) |
| 返值 | 响应体 / `ResponseEntity` | 响应体 / `ResponseEntity` | `Mono` / `Flux` |
| 默认错误异常 | `RestClientResponseException` | `HttpStatusCodeException` | `WebClientResponseException` |
| 所属模块 | `spring-web` | `spring-web` | `spring-webflux` |
| HTTP Interface 支持 | 是 | 否 | 是 |

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [Exception](/docs/CS/Framework/Spring/Exception.md)

## References

1. [Spring Framework Reference - RestClient](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)
2. [Spring Framework Javadoc - RestClient](https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/web/client/RestClient.html)
3. [Spring Framework Reference - HTTP Interface](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html#rest-http-interface)
4. [Spring Framework Javadoc - RestTemplate](https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/web/client/RestTemplate.html)
