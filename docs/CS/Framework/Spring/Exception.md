## Introduction

Spring 应用的异常处理要分两层看：

1. **Framework 层**：异常类型体系、原因链判断能力，以及 MVC 的 `HandlerExceptionResolver` 链如何把控制器抛出的异常变成响应。
2. **Boot / 容器层**：请求没有进入 `DispatcherServlet` 或所有 Resolver 都返回 `null` 时，异常如何交给 Servlet 容器错误页，再由 Boot 的 `/error` 端点兜底。

统一异常处理的价值不只是少写 `try-catch`：错误响应结构一致、便于前端与调用方解析、不泄露堆栈与实现细节、日志与错误码集中可控。理解源码后还要知道边界：`@ControllerAdvice` 不是“全局万能兜底”，它只处理已经进入 `DispatcherServlet` 的异常。

> 源码基线：`spring-core`、`spring-beans`、`spring-web`、`spring-webmvc`、`spring-tx` **7.1.1** 官方源码；Boot 行为按 **4.2.1** 口径说明，涉及包名处标注 Boot 4.0+ 的变化。正文片段均取自 Framework 7.1.1，不引用源码行号；为便于阅读，代码块省略了 Javadoc 注释，方法体保持原样。

<div style="text-align: center;">

![Spring MVC 异常处理完整路径](img/exception-handling-flow.svg)

</div>

<p style="text-align: center;">图 1. Spring MVC 异常处理完整路径：上方是 NestedRuntimeException 继承体系与常见分支；中部是 DispatcherServlet 按顺序询问 HandlerExceptionResolver 的解析链；下方是 ProblemDetail / ErrorResponse / 校验异常的响应落点。</p>

## Framework Exception Hierarchy

Spring 的运行时异常体系以 `org.springframework.core.NestedRuntimeException` 为根之一，它继承 `RuntimeException` 并补上原因链判断能力。对应地还有 checked 版本 `NestedCheckedException`。框架各层的异常都挂在这条线上：

| 异常 | 所属模块 / 包 | 含义 |
| :-- | :-- | :-- |
| `NestedRuntimeException` | `spring-core` | 带嵌套原因链的运行时异常基类 |
| `NestedCheckedException` | `spring-core` | checked 版本，供需要受检异常的 API 使用 |
| `BeansException` | `spring-beans` | Bean 定义、创建、依赖注入、后处理失败的总基类；子类包括 `NoSuchBeanDefinitionException`、`BeanCreationException`、`BeanDefinitionStoreException` 等 |
| `DataAccessException` | `spring-tx` / `spring-dao` | 数据访问异常翻译体系的基类；持久层技术异常被转换到这一体系 |
| `ErrorResponseException` | `spring-web` | 实现 `ErrorResponse` 的运行时异常，携带 `HttpStatusCode`、`HttpHeaders` 与 `ProblemDetail` body；`ResponseStatusException` 是它的子类 |
| MVC 内建异常 | `spring-webmvc` / `spring-web` | 如 `HttpRequestMethodNotSupportedException`、`NoResourceFoundException` 等，多实现 `ErrorResponse` 或继承 `ErrorResponseException`，由默认 Resolver 或 `ResponseEntityExceptionHandler` 处理 |

`NestedRuntimeException` 的三个排障方法在不同版本保持稳定：

```java
	public @Nullable Throwable getRootCause() {
		return NestedExceptionUtils.getRootCause(this);
	}

	public Throwable getMostSpecificCause() {
		Throwable rootCause = getRootCause();
		return (rootCause != null ? rootCause : this);
	}

	public boolean contains(@Nullable Class<?> exType) {
		if (exType == null) {
			return false;
		}
		if (exType.isInstance(this)) {
			return true;
		}
		Throwable cause = getCause();
		if (cause == this) {
			return false;
		}
		if (cause instanceof NestedRuntimeException exception) {
			return exception.contains(exType);
		}
		else {
			while (cause != null) {
				if (exType.isInstance(cause)) {
					return true;
				}
				if (cause.getCause() == cause) {
					break;
				}
				cause = cause.getCause();
			}
			return false;
		}
	}
```

用法区别：

- `getRootCause()` 只取最底层原因，没有原因链时返回 `null`；
- `getMostSpecificCause()` 没有原因链时回退为当前异常自身，永远不会返回 `null`；
- `contains(Class)` 会沿 cause 链找指定类型，适合兜底分支判断（如 `ex.contains(SQLException.class)`），不要用 `ex.getMessage().contains("SQL")` 这种字符串匹配。

## MVC Exception Resolution Chain

Spring MVC 的异常处理发生在 `DispatcherServlet.processDispatchResult`：它捕获 `doDispatch` 抛出的异常，交给 `processHandlerException`。7.1.1 的实现如下：

```java
	protected @Nullable ModelAndView processHandlerException(HttpServletRequest request, HttpServletResponse response,
			@Nullable Object handler, Exception ex) throws Exception {

		// Success and error responses may use different content types
		request.removeAttribute(HandlerMapping.PRODUCIBLE_MEDIA_TYPES_ATTRIBUTE);
		// Reset the response content-type header and body buffer if the response is not committed already,
		// leaving the other response headers in place.
		try {
			response.setHeader(HttpHeaders.CONTENT_TYPE, null);
			response.setHeader(HttpHeaders.CONTENT_DISPOSITION, null);
			response.resetBuffer();
		}
		catch (IllegalStateException illegalStateException) {
			// the response is already committed, leave it to exception handlers anyway
		}

		// Check registered HandlerExceptionResolvers...
		ModelAndView exMv = null;
		if (this.handlerExceptionResolvers != null) {
			for (HandlerExceptionResolver resolver : this.handlerExceptionResolvers) {
				exMv = resolver.resolveException(request, response, handler, ex);
				if (exMv != null) {
					break;
				}
			}
		}
		if (exMv != null) {
			if (exMv.isEmpty()) {
				request.setAttribute(EXCEPTION_ATTRIBUTE, ex);
				return null;
			}
			// We might still need view name translation for a plain error model...
			if (!exMv.hasView()) {
				String defaultViewName = getDefaultViewName(request);
				if (defaultViewName != null) {
					exMv.setViewName(defaultViewName);
				}
			}
			if (logger.isTraceEnabled()) {
				logger.trace("Using resolved error view: " + exMv, ex);
			}
			else if (logger.isDebugEnabled()) {
				logger.debug("Using resolved error view: " + exMv);
			}
			WebUtils.exposeErrorRequestAttributes(request, ex, getServletName());
			return exMv;
		}

		throw ex;
	}
```

关键语义：

- **先清理再解析**：如果响应未提交，会清掉 `Content-Type`、`Content-Disposition` 并 `resetBuffer()`，因为成功响应与错误响应的内容类型可能不同；已经提交的响应无法重置，仍然尽量交给 handler 处理。
- **Resolver 链短路**：`HandlerExceptionResolver` 按顺序调用，第一个返回非 `null` 的 `ModelAndView` 生效；全部返回 `null` 时原样 `throw ex`。
- **空 ModelAndView 表示“响应已直接写完”**：`exMv.isEmpty()` 时把异常放进 request 属性并返回 `null`，不再走视图渲染（`@ExceptionHandler` 直接写 body 或 `ResponseEntity` 通常走这条路径）。
- **非空 ModelAndView**：暴露错误请求属性后交给视图渲染。

### Default Resolver Order

`WebMvcConfigurationSupport` 在没有自定义 `HandlerExceptionResolver` 时注册三个默认解析器，顺序如下：

| 顺序 | 解析器 | 处理对象 | 说明 |
| :-- | :-- | :-- | :-- |
| 1 | `ExceptionHandlerExceptionResolver` | `@ExceptionHandler`、`@ControllerAdvice` | 匹配控制器内或 advice 中的 handler 方法，最常用 |
| 2 | `ResponseStatusExceptionResolver` | `@ResponseStatus`、`ResponseStatusException` | 把注解或异常携带的状态码、reason 应用到响应 |
| 3 | `DefaultHandlerExceptionResolver` | 标准 Spring MVC 异常 | 如 `HttpRequestMethodNotSupportedException` → 405、`HttpMediaTypeNotSupportedException` → 415、`MissingServletRequestParameterException` → 400、`HttpMessageNotReadableException` → 400 等 |

如果要自定义这组 Resolver，可以覆写 `configureHandlerExceptionResolvers`（会关闭默认列表）或 `extendHandlerExceptionResolvers`（保留默认再追加）。

## @ControllerAdvice and @ExceptionHandler

`@ExceptionHandler` 可以写在控制器内部（只作用于该控制器），也可以集中写在 `@ControllerAdvice` / `@RestControllerAdvice` 中（全局生效）。后者优先，因为跨控制器复用：

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ApiError> handleBusiness(BusinessException ex) {
        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(new ApiError(ex.getCode(), ex.getMessage()));
    }

    @ExceptionHandler(IllegalArgumentException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ApiError handleIllegalArgument(IllegalArgumentException ex) {
        return new ApiError("INVALID_ARGUMENT", ex.getMessage());
    }
}
```

匹配与约束：

- **匹配就近优先**：控制器内部的 `@ExceptionHandler` 优先于全局 advice；同一作用域内，候选方法按异常类型的具体程度选择（子类优先于父类），而不是按方法声明顺序。
- **advice 生效范围可限定**：`@ControllerAdvice(basePackages = "com.foo.web")`、`assignableTypes`、`annotations`，避免全局兜底误伤基础设施控制器。
- **多个 advice 的优先级**用 `@Order` / `@Priority` 控制；数值小的先被检查。
- **方法参数**可注入 `HttpServletRequest`、`HttpServletResponse`、`Exception`、`HandlerMethod`、`WebRequest`、`Locale` 等；**返回值**可以是 `ResponseEntity`、`ProblemDetail`、`@ResponseStatus` 标注的对象，或直接写入响应。
- **只能拦截进入控制器的异常**：404 无处理器、部分容器级解析失败、过滤器抛出的异常不经过 `@ControllerAdvice`，走后面的兜底路径。

## HTTP Status and ErrorResponse

### Three Ways to Declare HTTP Status

| 方式 | 写法 | 适用场景 |
| :-- | :-- | :-- |
| `@ResponseStatus` | 标在异常类或 handler 方法上 | 状态固定、不关心响应体；由 `ResponseStatusExceptionResolver` 处理 |
| `ResponseStatusException` | `throw new ResponseStatusException(HttpStatus.NOT_FOUND, "订单不存在")` | 临时抛出，无需自定义异常类；`ResponseStatusExceptionResolver` 直接处理 |
| `ErrorResponseException` | 自定义异常继承它，或直接 `new ErrorResponseException(...)` | 需要同时携带状态、响应头与结构化 body；由 handler 或 `ResponseEntityExceptionHandler` 渲染 |

`ResponseStatusException` 在 7.1.1 中继承 `ErrorResponseException`，因此既有 `@ResponseStatus` 式的状态语义，也实现了 `ErrorResponse` 契约（可带 headers 与 body）。

### ProblemDetail（RFC 9457）

Spring 6 起正式支持“Problem Details for HTTP APIs”规范——现行版本是 **RFC 9457**（取代早期的 RFC 7807）。核心抽象：

| 抽象 | 职责 |
| :-- | :-- |
| `ProblemDetail` | 规范字段 + 自定义字段的容器：`type` / `title` / `status` / `detail` / `instance`，以及 `properties` Map |
| `ErrorResponse` | 契约接口：`getStatusCode()`、`getHeaders()`、`getBody()`，并提供通过 `MessageSource` 解析 `type/title/detail` 的消息码方法 |
| `ErrorResponseException` | `ErrorResponse` 的通用基础实现，继承 `NestedRuntimeException`，可作自定义异常父类 |
| `ResponseEntityExceptionHandler` | 抽象基类，提供一个 `@ExceptionHandler` 统一处理方法，把 Spring MVC 内建异常渲染成 `ResponseEntity` + ProblemDetail body；通常由带 `@ControllerAdvice` 的子类继承 |

```java
@ExceptionHandler(OrderNotFoundException.class)
public ProblemDetail handleOrderNotFound(OrderNotFoundException ex) {
    ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    problem.setTitle("订单不存在");
    problem.setType(URI.create("https://api.example.com/problems/order-not-found"));
    problem.setProperty("orderId", ex.getOrderId());   // 自定义字段
    return problem;
}
```

渲染规则：

- `status` 决定 HTTP 状态码；`ProblemDetail` 未设置 `instance` 时，从 `@ExceptionHandler` 返回时会用请求路径填充；
- Jackson 通过注册的 `ProblemDetailJacksonMixin` 把 `properties` 展开为顶层 JSON 字段，并以 `application/problem+json` 作为可产出媒体类型参与内容协商；
- 自定义字段也可以继承 `ProblemDetail` 增加专属属性；其拷贝构造与 `ErrorResponseException` 的构造器便于把已有实例转成子类。

### ResponseEntityExceptionHandler Internals

`ResponseEntityExceptionHandler` 的 `handleException` 按 `instanceof` 依次识别内建异常，再分派到 `handleHttpRequestMethodNotSupported`、`handleMethodArgumentNotValid`、`handleHandlerMethodValidationException`、`handleNoResourceFoundException`、`handleErrorResponseException`、`handleMaxUploadSizeExceededException` 等方法。公共收口是 `handleExceptionInternal`：

```java
	protected @Nullable ResponseEntity<Object> handleExceptionInternal(
			Exception ex, @Nullable Object body, HttpHeaders headers, HttpStatusCode statusCode, WebRequest request) {

		if (request instanceof ServletWebRequest servletWebRequest) {
			HttpServletResponse response = servletWebRequest.getResponse();
			if (response != null && response.isCommitted()) {
				if (logger.isWarnEnabled()) {
					logger.warn("Response already committed. Ignoring: " + ex);
				}
				return null;
			}
		}

		if (body == null && ex instanceof ErrorResponse errorResponse) {
			body = errorResponse.updateAndGetBody(this.messageSource, LocaleContextHolder.getLocale());
		}

		if (statusCode.equals(HttpStatus.INTERNAL_SERVER_ERROR) && body == null) {
			request.setAttribute(WebUtils.ERROR_EXCEPTION_ATTRIBUTE, ex, WebRequest.SCOPE_REQUEST);
		}

		if (statusCode.is5xxServerError()) {
			recordObservationError(ex, request);
		}

		return createResponseEntity(body, headers, statusCode, request);
	}
```

可以看到几个边界：

- 响应已经 committed 时返回 `null`，不会二次写响应；
- 如果传入 body 为空且异常实现了 `ErrorResponse`，从 `getBody()` 取 ProblemDetail 并用当前 `MessageSource` 与请求 Locale 解析文案；
- 5xx 会把异常记录到 HTTP Server Observation，且当 500 没有 body 时写入 `jakarta.servlet.error.exception` 请求属性，供错误页使用；
- 自定义扩展时优先级是：覆写单个 `handleXxx` < 覆写 `handleExceptionInternal` < 覆写 `createResponseEntity` 或 `createProblemDetail`。

### Boot Wiring and Message Codes

Boot 中开启默认 Problem Details 渲染：

```properties
spring.mvc.problemdetails.enabled=true
```

该属性会注册一个继承 `ResponseEntityExceptionHandler` 的 `@ControllerAdvice`（Boot 4 的类为 `ProblemDetailsExceptionHandler`，位于 `spring-boot-webmvc` 模块的 `org.springframework.boot.webmvc.autoconfigure` 包），把内建 MVC 异常统一渲染成 Problem Details。要接管某个特定内建异常，应另建 `@ControllerAdvice` 并保证排在它前面（较小的 `@Order`），而不是继承它再逐个覆盖所有方法。

错误响应可国际化：`ErrorResponse` 暴露 `type` / `title` / `detail` 三类的默认消息码，由 [MessageSource](/docs/CS/Framework/Spring/IoC.md) 解析：

| 字段 | 默认消息码 |
| :-- | :-- |
| `type` | `problemDetail.type.<异常类全限定名>` |
| `title` | `problemDetail.title.<异常类全限定名>` |
| `detail` | `problemDetail.<异常类全限定名>[.<suffix>]` |

生产环境建议覆盖这些文案，避免把框架内部类名、SQL、堆栈等细节暴露给调用方。

## Validation Failures

校验异常来源不同，但都建议统一映射为 400 并回传字段级错误列表：

| 异常 | 触发时机 | 由谁抛出 |
| :-- | :-- | :-- |
| `MethodArgumentNotValidException` | `@Valid` / `@Validated` 校验 `@RequestBody`、`@ModelAttribute` 等单个命令对象失败 | Spring MVC 数据绑定 / 参数解析 |
| `BindException` | 数据绑定 + 校验失败（`@ModelAttribute` 且方法签名未收集 `Errors`） | Spring MVC 数据绑定 |
| `HandlerMethodValidationException` | 控制器方法参数/返回值上的约束校验失败（Spring 6.1+ 内建方法校验） | Spring MVC 方法校验 |
| `ConstraintViolationException` | 走 AOP 的 `@Validated` 方法校验（非 MVC 内建路径） | Bean Validation 实现 / 方法校验拦截器 |
| `MethodValidationException` | Spring 6.1+ 方法校验的统一抽象；`HandlerMethodValidationException` 是其 MVC 子类 | Spring 方法校验基础设施 |

`ResponseEntityExceptionHandler` 已经为 `MethodArgumentNotValidException` 与 `HandlerMethodValidationException` 准备了默认处理；自定义 handler 时可以这样统一字段错误：

```java
@ExceptionHandler(MethodArgumentNotValidException.class)
public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
    ProblemDetail problem = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);
    problem.setTitle("参数校验失败");
    problem.setProperty("errors", ex.getBindingResult().getFieldErrors().stream()
            .map(fe -> Map.of("field", fe.getField(), "message", fe.getDefaultMessage()))
            .toList());
    return problem;
}
```

`HandlerMethodValidationException` 提供 `visitResults(Visitor)` 回调，可按参数类型（`RequestParam` / `PathVariable` / `RequestHeader` / `ModelAttribute`）分别访问错误；比手写遍历 `getAllValidationResults()` 更清晰。校验细节与消息码推导见 [Validation](/docs/CS/Framework/Spring/Validation.md)。

## Fallback Path outside MVC

`@ControllerAdvice` 与 MVC Resolver 只处理进入 `DispatcherServlet` 之后的异常。以下两类错误会绕过它们：

1. **过滤器异常**：Servlet `Filter` 在 `DispatcherServlet` 之前或之后抛出的异常，Spring 的 `HandlerExceptionResolver` 看不到。
2. **ServletRequest 级解析/路由失败**：例如容器拒绝请求、映射前错误等，容器按 `error-page` 规则转发。

Servlet 容器会把错误转发到 Boot 配置的错误页路径 `server.error.path`（默认 `/error`），由 `BasicErrorController` 渲染，数据来自 `ErrorAttributes`（默认提供 `timestamp` / `status` / `error` / `path` 等字段）：

```properties
server.error.path=/error
server.error.include-message=always     # 默认 never，按需放开
server.error.include-stacktrace=never   # 生产环境不要放开
```

Boot 4 的包名变化注意：`BasicErrorController`、`ErrorMvcAutoConfiguration` 位于 `org.springframework.boot.webmvc.autoconfigure.error`（`spring-boot-webmvc` 模块），而 `ErrorController`、`ErrorAttributes`、`DefaultErrorAttributes` 位于 `org.springframework.boot.webmvc.error`；Boot 3 常见的 `org.springframework.boot.web.servlet.error.*` 旧包名在 4.0 已迁移。自定义行为应实现 `ErrorController` 或覆盖 `ErrorAttributes` Bean，而不是继承已废弃的 `AbstractErrorController`。

## Client-Side Parsing

调用方可以用同一套模型反序列化错误体，不必手拼 JSON：

```java
try {
    restClient.get().uri("/orders/{id}", id).retrieve().body(Order.class);
} catch (RestClientResponseException ex) {
    ProblemDetail problem = ex.getResponseBodyAs(ProblemDetail.class);
}
```

`WebClient` 侧对应 `WebClientResponseException`，同样提供 `getResponseBodyAs(ProblemDetail.class)`。客户端选型见 [RestClient](/docs/CS/Framework/Spring/RestClient.md)。

## Practice Recommendations

- 自定义业务异常继承 `ErrorResponseException`，让它自带 HTTP 状态、响应头与 ProblemDetail body，避免在 advice 里堆大量 `if-else` 映射。
- 区分“可预期业务错误”（4xx，body 给用户看）与“未预期系统错误”（5xx，body 只给追踪 ID，细节进日志与 Observation）。
- 生产环境关闭 `server.error.include-stacktrace`，ProblemDetail 的 `detail` 不要回传内部类名、SQL 片段或实现路径。
- 校验类 400 与业务类 400 使用不同的 `type` URI，便于前端按类别分流处理。
- 需要记录 5xx 时依赖 `Observation` / `ServerHttpObservationFilter` 的异常记录，不要在 advice 里重复打印整条堆栈。

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [Spring MVC](/docs/CS/Framework/Spring/MVC.md)
- [Validation](/docs/CS/Framework/Spring/Validation.md)
- [RestClient](/docs/CS/Framework/Spring/RestClient.md)

## References

1. [Spring Framework Reference - Error Responses](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html)
2. [Spring Framework Reference - Controller Advice](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-advice.html)
3. [Spring Framework 7.1 Javadoc - ResponseEntityExceptionHandler](https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/web/servlet/mvc/method/annotation/ResponseEntityExceptionHandler.html)
4. [RFC 9457 - Problem Details for HTTP APIs](https://datatracker.ietf.org/doc/html/rfc9457)
5. [Spring Boot Reference - Error Handling](https://docs.spring.io/spring-boot/reference/web/servlet.html#web.servlet.spring-mvc.error-handling)

