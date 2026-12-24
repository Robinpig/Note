# Dubbo REST: HTTP Mapping on the Triple Runtime

## Introduction

Dubbo 3.3.6 里的 REST 不是一套独立协议栈。它挂在 triple 的服务端口上，把 HTTP 请求映射到一个 `Invoker`，映射完成之后就回到普通 Dubbo 调用链。
这件事在源码里有两个名字：`Protocol` 的 SPI 注册名是 **`rest2`**，请求处理器的类型值是 **`rest`**。

<div style="text-align: center;">

![REST 请求的七站](./img/dubbo-rest-pipeline.svg)

</div>

<p style="text-align: center;">图 1. REST 请求的七站：前四站找到方法，后三站决定怎么调、怎么回。</p>

读图要点：

- 与 `tri`、`grpc` 共用同一个 server，不是另起端口；三个 `RequestHandlerMapping` 并存，谁先匹配谁接管。
- `RestProtocol` 只是 `TripleProtocol` 的子类，没有任何覆写——差异全在「注册了哪些映射、用哪个 handler mapping」。
- `HandlerMeta` 是分界线：它之前是「找方法」，它之后是「调 Invoker + 编码响应」。

子类本身的全部内容如下，用来确认「没有魔法」：

```java
public class RestProtocol extends TripleProtocol {

    public RestProtocol(FrameworkModel frameworkModel) {
        super(frameworkModel);
    }
}
```

## Source Baseline

| 位置 | 规模 | 作用 |
| :--- | :--- | :--- |
| `dubbo-rpc-triple` 的 `tri.rest` 包 | 101 个类 | 唯一的运行时：注册表、路径树、参数绑定、编解码、过滤器链 |
| `dubbo-plugin/dubbo-rest-spring` | 29 个类 | Spring MVC 方言：注解解析器 + 12 个参数解析器 |
| `dubbo-plugin/dubbo-rest-jaxrs` | 55 个类 | JAX-RS 方言：注解解析器 + 11 个参数解析器 + 5 种过滤器适配 |
| `dubbo-plugin/dubbo-triple-servlet` | Servlet 语义桥 | `ServletArgumentResolver`、`FilterAdapter` |
| `dubbo-plugin/dubbo-rest-openapi` | 57 个类 | OpenAPI 文档生成与 SwaggerUI / Redoc 页面 |

核心与方言的分工在 SPI 文件里看得最清楚：方言模块只往 `ArgumentResolver`、`RequestMappingResolver`、`RestExtensionAdapter` 这些扩展点里加条目，不改主流程。

<div style="text-align: center;">

![REST 的模块分工](./img/dubbo-rest-modules.svg)

</div>

<p style="text-align: center;">图 2. REST 模块分工：核心一个运行时，方言与文档各自只加扩展点。</p>

## Three Dialects

方言不是靠配置切换，而是靠**类路径条件激活**：

- `BasicRequestMappingResolver`：`@Activate` 无条件生效，认 Dubbo 自己的 `@Mapping`（`org.apache.dubbo.remoting.http12.rest.Mapping`）。
- `SpringMvcRequestMappingResolver`：`@Activate(onClass = "org.springframework.web.bind.annotation.RequestMapping")`，类路径里有 Spring Web 才激活。
- `JaxrsRequestMappingResolver`：`@Activate(onClass = {"javax.ws.rs.Path", "javax.ws.rs.container.ContainerRequestContext"})`。

`RestConstants` 里的三个 dialect 常量只是「解析出来的语义标签」，不是运行期开关：

```java
public static final String REST_FILTER_KEY = "rest.filter";
public static final String EXTENSION_KEY = "extension";

public static final int DIALECT_BASIC = 0;
public static final int DIALECT_SPRING_MVC = 1;
public static final int DIALECT_JAXRS = 2;

public static final String HEADER_SERVICE_VERSION = "rest-service-version";
public static final String HEADER_SERVICE_GROUP = "rest-service-group";

public static final String SLASH = "/";

/* Request Attribute */
public static final String BODY_ATTRIBUTE = HttpRequest.class.getName() + ".body";
public static final String BODY_DECODER_ATTRIBUTE = HttpMessageDecoder.class.getName() + ".body";
public static final String SIG_ATTRIBUTE = RequestMapping.class.getName() + ".sig";
public static final String MAPPING_ATTRIBUTE = RequestMapping.class.getName();
public static final String HANDLER_ATTRIBUTE = HandlerMeta.class.getName();
public static final String PATH_ATTRIBUTE = "org.springframework.web.util.UrlPathHelper.PATH";
public static final String URI_TEMPLATE_VARIABLES_ATTRIBUTE =
        "org.springframework.web.servlet.HandlerMapping.uriTemplateVariables";
public static final String PRODUCIBLE_MEDIA_TYPES_ATTRIBUTE =
        "org.springframework.web.servlet.HandlerMapping.producibleMediaTypes";

/* Configuration Key */
public static final String CONFIG_PREFIX = "dubbo.protocol.triple.rest.";
```

## Registration: From export() to a Radix Tree

REST 映射在**每次 export 时**注册，在 unexport 时注销。挂载点是 `TripleProtocol#export`：

```java
pathResolver.register(invoker);

        // ...
if (REST_ENABLED) {
    mappingRegistry.register(invoker);
}

        // ...
setServiceStatus(url, true);

        // ...
ExecutorRepository.getInstance(url.getOrDefaultApplicationModel())
        .createExecutorIfAbsent(ExecutorUtil.setThreadName(url, SERVER_THREAD_POOL_NAME));

                // ...
bindServerPort(url);

        // ...
optimizeSerialization(url);
```

`mappingRegistry` 是 `FrameworkModel` 级别的单例 Bean，首次注册时才懒初始化：读 `RestConfig`、取激活的 `RequestMappingResolver` 列表、建 `RadixTree`。

```java
public void register(Invoker<?> invoker) {
    if (tree == null) {
        lock.writeLock().lock();
        try {
            if (initialized.compareAndSet(false, true)) {
                init(invoker);
            }
        } finally {
            lock.writeLock().unlock();
        }
    }

    URL url = invoker.getUrl();
    Object service = url.getServiceModel().getProxyObject();
    ServiceDescriptor sd = DescriptorUtils.getReflectionServiceDescriptor(url);
    if (sd == null) {
        return;
    }
    AtomicInteger counter = new AtomicInteger();
    long start = System.currentTimeMillis();
    new MethodWalker().walk(service.getClass(), (classes, consumer) -> {
        for (int i = 0, size = resolvers.size(); i < size; i++) {
            RequestMappingResolver resolver = resolvers.get(i);
```

三点值得记住：

1. **注册是「按方法走一遍」**：`MethodWalker` 遍历服务的所有方法，每个 resolver 依次尝试，谁产出 `RequestMapping` 就用谁。
2. **重载方法靠签名区分**：默认路径是「接口全名 / 方法名」，同名方法落在同一路径时由 `sig` 参与匹配。
3. **注销与注册对称**：`afterUnExport()` 里同时注销 grpc 的 `PathResolver` 与 rest 的 `mappingRegistry`，漏掉一个就会留下「已下线但仍可路由」的幽灵映射。

## Lookup: From HTTP Request to RequestHandler

`RestRequestHandlerMapping` 的 `getRequestHandler` 是整条 REST 链路的核心，它一次性完成「查表 → 协商 → 建编解码器 → 建 Handler」：

```java
public RequestHandler getRequestHandler(URL url, HttpRequest request, HttpResponse response) {
    LOGGER.debug("Received http request: {}", request);

    HandlerMeta meta = requestMappingRegistry.lookup(request);
    if (meta == null) {
        String path = request.attribute(RestConstants.PATH_ATTRIBUTE);
        if (RestConstants.SLASH.equals(path) && HttpMethods.OPTIONS.name().equals(request.method())) {
            handleOptionsRequest(request);
        }

        LOGGER.debug("No handler found for http request: {}", request);
        return null;
    }

    String method = request.method();
    if (HttpMethods.OPTIONS.name().equals(method)) {
        handleOptionsRequest(request);
    }

    String requestMediaType = request.mediaType();
    String responseMediaType = contentNegotiator.negotiate(request, meta);
    if (responseMediaType != null) {
        response.setContentType(responseMediaType);
    } else {
        if (requestMediaType != null && !RequestUtils.isFormOrMultiPart(request)) {
            responseMediaType = requestMediaType;
        } else {
            responseMediaType = MediaType.APPLICATION_JSON.getName();
        }
    }
    RestHttpMessageCodec codec = new RestHttpMessageCodec(
            request,
            response,
            meta.getParameters(),
            argumentResolver,
            typeConverter,
            codecUtils.determineHttpMessageEncoder(url, responseMediaType));

    if (HttpMethods.supportBody(method) && !RequestUtils.isFormOrMultiPart(request)) {
        if (StringUtils.isEmpty(requestMediaType)) {
            requestMediaType = responseMediaType;
        }
        request.setAttribute(
                RestConstants.BODY_DECODER_ATTRIBUTE,
                codecUtils.determineHttpMessageDecoder(url, requestMediaType));
    }

    LOGGER.debug("Content-type negotiate result: request='{}', response='{}'", requestMediaType, responseMediaType);

    RequestHandler handler = new RequestHandler(meta.getInvoker());
    handler.setHasStub(false);
    handler.setMethodDescriptor(meta.getMethodDescriptor());
    handler.setMethodMetadata(meta.getMethodMetadata());
    handler.setServiceDescriptor(meta.getServiceDescriptor());
    handler.setHttpMessageDecoder(codec);
    handler.setHttpMessageEncoder(codec);
    return handler;
```

这段代码里藏着四个容易误读的点：

- **`@Activate(order = -2000)`**：order 很靠前，意味着 REST 优先于其它 handler mapping 尝试；但返回 `null` 时会交回给下一个，所以「REST 优先」不等于「REST 独占」。
- **OPTIONS 单独处理**：路径存在但方法不允许时回 `204 + allow`；根路径上的 OPTIONS 也会走 `handleOptionsRequest`。
- **内容协商先定响应类型**：`ContentNegotiator` 决定 `responseMediaType`；请求侧只决定 `decoder`。两者不是一件事。
- **默认 JSON**：请求没给 content-type、且不是表单/多部分时，回落 `application/json`。

## Argument Binding

参数绑定是 REST 里最容易「看起来能用、实际不对」的一段。核心只有 4 个解析器（`misc`、`basic-param`、`basic-fallback`、`grpc-request`），方言模块各自补一组。

| 方言 | 解析器数量 | 典型注解 |
| :--- | :--- | :--- |
| BASIC | 4（核心） | 无注解时的位置参数、`@Mapping` 上的 params |
| SPRING_MVC | 12 | `@PathVariable` / `@RequestParam` / `@RequestBody` / `@RequestPart` / `@ModelAttribute` |
| JAXRS | 11 | `@PathParam` / `@QueryParam` / `@HeaderParam` / `@CookieParam` / `@FormParam` / `@BeanParam` |
| Servlet | 2 | `HttpServletRequest` / `HttpServletResponse` 注入 |

`CompositeArgumentResolver` 按扩展顺序依次尝试，第一个「认领」的解析器负责把 HTTP 值转成方法参数；类型转换交给 `TypeConverter`，JAX-RS 侧还有 `ParamConverterFactory` 处理自定义转换器。

默认映射（不写任何注解）由 `BasicRequestMappingResolver` 兜底：服务级路径是接口全名，方法级路径是方法名，`enableDefaultMapping` 不配就是开。

```java
public RequestMapping resolve(MethodMeta methodMeta) {
    Method method = methodMeta.getMethod();
    AnnotationMeta<Mapping> mapping = methodMeta.findAnnotation(Mapping.class);
    if (mapping != null) {
        if (!mapping.getAnnotation().enabled()) {
            return null;
        }
    } else {
        Boolean enabled = restConfig.getEnableDefaultMapping();
        if (enabled != null && !enabled) {
            return null;
        }
    }

    Builder builder = builder(mapping);

    String[] paths = resolvePaths(mapping);
    if (paths.length == 0) {
        builder.path('/' + method.getName()).sig(TypeUtils.buildSig(method));
    } else {
        builder.path(paths);
    }

    ServiceMeta serviceMeta = methodMeta.getServiceMeta();
    if (globalCorsMeta == null) {
        globalCorsMeta = CorsUtils.getGlobalCorsMeta(restConfig);
    }
    return builder.name(method.getName())
            .service(serviceMeta.getServiceGroup(), serviceMeta.getServiceVersion())
            .cors(globalCorsMeta)
            .build();
```

## Filters: RestFilter, Not Dubbo Filter

REST 有一层自己的过滤器，语义对齐 Servlet 的 `FilterChain`：`doFilter(request, response, chain)`，链尾才真正调 Invoker。

```java
public void doFilter(HttpRequest request, HttpResponse response) throws Exception {
    if (cursor < filters.length) {
        filters[cursor++].doFilter(request, response, this);
```

三点：

- **`RestFilter` 与 Dubbo 的 `Filter` 是两套东西**：前者看得到 `HttpRequest` / `HttpResponse`，后者只看 `Invocation`。
- **方言把各自的过滤器翻译过来**：JAX-RS 的 `ContainerRequestFilter` / `ContainerResponseFilter` / 读写拦截器 / `ExceptionMapper`，Spring 的 `HandlerInterceptor`，Servlet 的 `Filter`，都通过 `RestExtensionAdapter` 挂进同一条链。
- **CORS 是链上的一员**：`CorsHeaderFilter` + `CorsMeta`，全局配置来自 `RestConfig.cors`。

## Body Encoding and Content Type

`RestHttpMessageCodec` 同时实现解码与编码：它拿到参数元数据与 `ArgumentResolver`，把请求体解成方法参数，再把返回值按响应类型编码。

- 编码器/解码器来自 `CodecUtils.determineHttpMessageEncoder / Decoder`，按 media type 选实现。
- `RestConfig.jsonFramework` 决定 JSON 用哪套库（依赖需自行引入）。
- `RestConfig.disallowedContentTypes` 是一份黑名单——某些 content-type 直接拒绝，不做协商。

## OpenAPI

`dubbo-rest-openapi` 单独一个开关：`dubbo.protocol.triple.rest.openapi.enabled`，**默认 false**。打开后：

- 三个定义解析器：`basic`、`swagger`、`javadoc`，按注解与注释生成 `OpenAPI` 文档。
- 两个页面处理器：`SwaggerUIRequestHandler`、`RedocRequestHandler`。
- QoS 的 `getOpenAPI` 命令可以在控制台直接拉取文档，不必再开一个 HTTP 端口。

## Configuration

`RestConfig` 的默认值都写在常量上，`getXxxOrDefault()` 才是真正生效的取值：

```java
public static final boolean DEFAULT_TRAILING_SLASH_MATCH = true;
public static final boolean DEFAULT_SUFFIX_PATTERN_MATCH = true;
public static final boolean DEFAULT_CASE_SENSITIVE_MATCH = true;
public static final String DEFAULT_FORMAT_PARAMETER_NAME = "format";
```

`RestConstants.CONFIG_PREFIX` 是 `dubbo.protocol.triple.rest.`，普通字段对应 `trailing-slash-match` 这类键名；两个全局开关是 `...rest.enabled` 与 `...rest.openapi.enabled`。

| 字段 | 默认 | 影响 |
| :--- | :--- | :--- |
| `enabled` | 不配即开（全局 `REST_ENABLED=true`） | 关掉后不注册 REST 映射，只留 grpc 路径 |
| `enableDefaultMapping` | 不配即开 | 关掉后必须写 `@Mapping`，否则方法不可达 |
| `trailingSlashMatch` | `true` | `/users` 也匹配 `/users/` |
| `suffixPatternMatch` | `true` | `/users` 也匹配 `/users.json`，并参与后缀内容协商 |
| `caseSensitiveMatch` | `true` | 关掉后大小写不敏感 |
| `formatParameterName` | `format` | 用查询参数指定响应格式时用的键名 |

## Where REST Stops

- **到 HTTP 语义为止**：状态码、header、content-type 由 REST 层决定；Invoker 之后不再关心 HTTP。
- **与 gRPC 共端口**：同一个 triple server 上，`grpc` 与 `rest` 两个 mapping 并存；一个请求只能被一个接管。
- **不做鉴权**：REST 不引入独立认证，鉴权仍靠 Dubbo 的 `TokenFilter` / TLS 那一套。

## Pitfall List

| 常见说法 | 3.3.6 的真实情况 | 后果 |
| :--- | :--- | :--- |
| 「REST 是独立协议」 | `Protocol` SPI 名是 `rest2`，类就是 `TripleProtocol` 子类 | 找不到叫 `rest` 的协议扩展 |
| 「引入 spring 模块就启一个 Spring MVC 容器」 | 只复用注解与语义，容器另有 `dubbo-triple-servlet` | 误以为能配 `DispatcherServlet` |
| 「`@RequestMapping` 一定生效」 | `onClass` 条件激活，类路径没有 Spring Web 就不激活 | 注解被忽略，落到默认映射 |
| 「不写注解也能访问」 | 默认映射是「接口全名 / 方法名」，`enableDefaultMapping=false` 时不可达 | 上线 404 |
| 「OPTIONS 会走到业务方法」 | 由 `handleOptionsRequest` 拦截，回 204 + allow | 误判跨域预检失败 |
| 「REST 与 gRPC 要两个端口」 | 同端口、同 server，靠 handler mapping 分流 | 多开端口、重复配置 |
| 「内容协商只由请求头决定」 | 响应类型由 `ContentNegotiator` 定，后缀与 `format` 参数也参与 | 响应类型与预期不一致 |

## Links

- [Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md)
- [Triple](/docs/CS/Framework/Dubbo/Triple.md)
- [Protocol](/docs/CS/Framework/Dubbo/Protocol.md)
- [Invocation](/docs/CS/Framework/Dubbo/Invocation.md)
- [Qos](/docs/CS/Framework/Dubbo/Qos.md)
- [SPI](/docs/CS/Framework/Dubbo/SPI.md)

## References

1. [Apache Dubbo 3 官方文档](https://cn.dubbo.apache.org/zh-cn/overview/what/)
2. [dubbo-rpc-triple 源码](https://github.com/apache/dubbo/tree/3.3/dubbo-rpc/dubbo-rpc-triple)
3. [Triple REST 手册](https://dubbo-next.staged.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/protocol/tripe-rest-manual/)
