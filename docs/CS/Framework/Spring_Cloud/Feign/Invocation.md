# Feign Invocation: From Method Call to HTTP Response

## Introduction

这是 Feign 的**运行期心脏**：代理方法被调用后，`MethodHandler` 如何构建请求模板、走责任链、执行重试、调用 `Client`、再把响应解码成返回类型。13.x 在这条链路上做了较大重构：新增 `MethodInterceptor` 责任链（可短路）、用 `MethodHandlerConfiguration` 聚合依赖、把响应处理从 `SynchronousMethodHandler` 抽到 `ResponseHandler` + `InvocationContext`。

> 版本基线：feign 13.17。片段取自 `SynchronousMethodHandler.java`、`RequestTemplateFactoryResolver.java`、`ResponseHandler.java`、`InvocationContext.java`、`DefaultRetryer.java`、`DefaultClient.java`。

三个易错点：

- **重试包在责任链最内层**：`invoke` 先过 `MethodInterceptor` 链，链的末端才是 `runWithRetry`——所以方法拦截器在每次重试时**不会**重跑，重试只重复 `executeAndDecode`。
- **`RequestInterceptor` 与 `MethodInterceptor` 是两个不同扩展点**：前者只能改 `RequestTemplate`（在 `targetRequest` 里按序 apply，源码明确「不保证顺序」），后者能拿到原始参数、模板和响应，且能短路整个 HTTP 交换。
- **404 能否被解码有前提**：只有 `dismiss404 == true` 且返回类型非 void，404 才进入正常解码；错误响应默认走 `ErrorDecoder`，`decodeErrorResponses` 开关才允许用 Decoder 解 4xx/5xx body。

<div style="text-align: center;">

![OpenFeign 13.17 一次调用的责任链](img/feign-invocation-chain.svg)

</div>

<p style="text-align: center;">图 1. 一次 Feign 调用的主链与重试边界：MethodInterceptor 链在重试循环之外，重试只重复最内层的 HTTP 交换与解码。</p>

## invoke: Entry and Interceptor Chain

`SynchronousMethodHandler.invoke` 先把实参展开成 `RequestTemplate`，包成 `Invocation` 上下文，再构造责任链：

```java
@Override
public Object invoke(Object[] argv) throws Throwable {
  RequestTemplate template = methodHandlerConfiguration.getBuildTemplateFromArgs().create(argv);
  Options options = findOptions(argv);
  Invocation invocation =
      new Invocation(
          methodHandlerConfiguration.getTarget(),
          methodHandlerConfiguration.getMetadata(),
          template,
          argv);

  MethodInterceptor.Chain endOfChain = inv -> runWithRetry(inv, options);
  MethodInterceptor.Chain chain =
      methodHandlerConfiguration.getMethodInterceptors().stream()
          .reduce(MethodInterceptor::andThen)
          .map(interceptor -> interceptor.apply(endOfChain))
          .orElse(endOfChain);
  return chain.next(invocation);
}
```

责任链用 `reduce(MethodInterceptor::andThen)` 组装，`andThen` 的实现保证前一个拦截器先执行、再调下一个；任何一个拦截器**不调用 `chain.next`** 就等于短路，直接返回自定义值（可用于校验失败快速返回，不发 HTTP）。

## runWithRetry: Retry Loop

链的末端 `runWithRetry` 才进入重试循环。注意 `Retryer` 每次 `clone()`，所以拦截器/Handler 可复用、重试状态不共享：

```java
private Object runWithRetry(Invocation invocation, Options options) throws Throwable {
  Retryer retryer = this.methodHandlerConfiguration.getRetryer().clone();
  while (true) {
    try {
      return executeAndDecode(invocation, options);
    } catch (RetryableException e) {
      try {
        retryer.continueOrPropagate(e);
      } catch (RetryableException th) {
        Throwable cause = th.getCause();
        if (methodHandlerConfiguration.getPropagationPolicy() == UNWRAP && cause != null) {
          if (cause instanceof RuntimeException || cause instanceof Error) {
            throw cause;
          }
          for (Class<?> exceptionType :
              methodHandlerConfiguration.getMetadata().method().getExceptionTypes()) {
            if (exceptionType.isAssignableFrom(cause.getClass())) {
              throw cause;
            }
          }
        }
        throw th;
      }
      if (methodHandlerConfiguration.getLogLevel() != Logger.Level.NONE) {
        methodHandlerConfiguration.getLogger().logRetry(
            methodHandlerConfiguration.getMetadata().configKey(),
            methodHandlerConfiguration.getLogLevel());
      }
      continue;
    }
  }
}
```

`UNWRAP` 传播策略下，若 cause 是运行时异常或方法签名声明的异常类型，就把原始 cause 抛给调用方，否则抛包装后的 `RetryableException`。

`DefaultRetryer`（默认 `period=100ms`、`maxPeriod=1s`、`maxAttempts=5`）用**指数退避**，退避因子 1.5；`Retryer.NEVER_RETRY` 直接 `throw e`（Spring Cloud 默认注入的就是它，所以整合层默认**不重试**）：

```java
public void continueOrPropagate(RetryableException e) {
  if (attempt++ >= maxAttempts) {
    throw e;
  }
  long interval;
  if (e.retryAfter() != null) {
    interval = e.retryAfter() - currentTimeMillis();
    if (interval > maxPeriod) {
      interval = maxPeriod;
    }
    if (interval < 0) {
      return;
    }
  } else {
    interval = nextMaxInterval();
  }
  try {
    Thread.sleep(interval);
  } catch (InterruptedException ignored) {
    Thread.currentThread().interrupt();
    throw e;
  }
  sleptForMillis += interval;
}

long nextMaxInterval() {
  long interval = (long) (period * Math.pow(1.5, attempt - 1));
  return Math.min(interval, maxPeriod);
}
```

## executeAndDecode: Request Interceptors and Client Call

```java
Object executeAndDecode(Invocation invocation, Options options) throws Throwable {
  RequestTemplate template = invocation.requestTemplate();
  Request request = targetRequest(template);
  // ... logRequest
  Response response;
  long start = System.nanoTime();
  try {
    response = client.execute(request, options);
    // ensure the request is set. TODO: remove in Feign 12
    response = response.toBuilder().request(request).requestTemplate(template).build();
  } catch (IOException e) {
    // ... logIOException
    throw errorExecuting(request, e);
  }

  invocation.response(response);
  long elapsedTime = TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - start);
  return responseHandler.handleResponse(
      methodHandlerConfiguration.getMetadata().configKey(), response,
      methodHandlerConfiguration.getMetadata().returnType(), elapsedTime);
}

Request targetRequest(RequestTemplate template) {
  for (RequestInterceptor interceptor : methodHandlerConfiguration.getRequestInterceptors()) {
    interceptor.apply(template);
  }
  return methodHandlerConfiguration.getTarget().apply(template);
}
```

`targetRequest` 先按序 apply 所有 `RequestInterceptor`（加 header / 默认 query 等），再由 `Target.apply(template)` 固化成不可变 `Request`。`Client.execute` 抛出的 `IOException` 被包装成 `FeignException.errorExecuting`——注意这不是 `RetryableException`，Feign 核心默认重试的是 `ErrorDecoder` 抛出的 `RetryableException`（13.x 的 `DefaultClient` 路径下，网络 IO 异常默认不再自动重试，需自定义 ErrorDecoder 或 Retryer）。

`Client` 接口本身很薄，实现需线程安全：

```java
public interface Client {
  Response execute(Request request, Options options) throws IOException;
}
```

默认 `DefaultClient` 用 `HttpURLConnection`：

```java
@Override
public Response execute(Request request, Options options) throws IOException {
  HttpURLConnection connection = convertAndSend(request, options);
  return convertResponse(connection, request);
}
```

Spring Cloud 会用 `ApacheHttp5Client` / `Http2Client` / `FeignBlockingLoadBalancerClient` 替换它（见 [SpringCloudIntegration](/docs/CS/Framework/Spring_Cloud/Feign/SpringCloudIntegration.md)）。

## RequestTemplate Building: Argument Expansion

`RequestTemplateFactoryResolver.resolve` 按元数据选三种模板构建器（旧版这段逻辑在 `ReflectiveFeign.apply` 里）：

```java
public RequestTemplate.Factory resolve(Target<?> target, MethodMetadata md) {
  if (!md.formParams().isEmpty() && md.template().bodyTemplate() == null) {
    return new BuildFormEncodedTemplateFromArgs(md, encoder, queryMapEncoder, target);
  } else if (md.bodyIndex() != null || md.alwaysEncodeBody()) {
    return new BuildEncodedTemplateFromArgs(md, encoder, queryMapEncoder, target);
  } else {
    return new BuildTemplateByResolvingArgs(md, queryMapEncoder, target);
  }
}
```

`BuildTemplateByResolvingArgs.create` 从方法模板拷贝一份可变的 `RequestTemplate`，按 `indexToName` 把实参填进变量表（null 值跳过），支持 `Param.Expander`，再处理 URI 参数、QueryMap、HeaderMap：

```java
@Override
public RequestTemplate create(Object[] argv) {
  RequestTemplate template = RequestTemplate.from(metadata.template());
  template.feignTarget(target);
  if (metadata.urlIndex() != null) {
    int urlIndex = metadata.urlIndex();
    checkArgument(argv[urlIndex] != null, "URI parameter %s was null", urlIndex);
    template.target(String.valueOf(argv[urlIndex]));
  }
  Map<String, Object> varBuilder = new LinkedHashMap<String, Object>();
  for (Map.Entry<Integer, Collection<String>> entry : metadata.indexToName().entrySet()) {
    int i = entry.getKey();
    Object value = argv[entry.getKey()];
    if (value != null) { // Null values are skipped.
      if (indexToExpander.containsKey(i)) {
        value = expandElements(indexToExpander.get(i), value);
      }
      for (String name : entry.getValue()) {
        varBuilder.put(name, value);
      }
    }
  }
  RequestTemplate resolved = resolve(argv, template, varBuilder);
  // ... QueryMap / HeaderMap 在 resolve 之后追加，以覆盖预定义值
  return resolved;
}
```

## ResponseHandler and InvocationContext: Decoding

`ResponseHandler.handleResponse` 先按日志级别 rebuffer 响应，然后把 `InvocationContext` 交给 `ResponseInterceptor` 链：

```java
public Object handleResponse(
    String configKey, Response response, Type returnType, long elapsedTime) throws Exception {
  try {
    response = logAndRebufferResponseIfNeeded(configKey, response, elapsedTime);
    return executionChain.next(
        new InvocationContext(
            configKey, decoder, errorDecoder, dismiss404,
            closeAfterDecode, decodeVoid, decodeErrorResponses,
            response, returnType));
  } catch (final IOException e) {
    // ... logIOException
    throw errorReading(response.request(), response, e);
  } catch (Exception e) {
    ensureClosed(response.body());
    throw e;
  }
}
```

链末端 `InvocationContext.proceed()` 才是真正的状态判定与解码逻辑；核心分支：

```java
public Object proceed() throws Exception {
  if (returnType == Response.class) {
    return disconnectResponseBodyIfNeeded(response);
  }
  Response response = this.response;
  try {
    final boolean shouldDecodeResponseBody =
        (response.status() >= 200 && response.status() < 300)
            || (response.status() == 404 && dismiss404 && !isVoidType(returnType));

    if (!shouldDecodeResponseBody) {
      if (!shouldDecodeErrorResponseBody(response)) {
        throw decodeError(configKey, response);
      }
      response = bufferBodyWithinLimit(response);
      if (!isBufferedAndNonEmpty(response.body())) {
        throw decodeError(configKey, response);
      }
      Exception error = errorDecoder.decode(configKey, response);
      if (error instanceof RetryableException) {
        ensureClosed(response.body());
        throw error;
      }
      return decodeErrorResponseBody(response, error);
    }

    if (isVoidType(returnType) && !decodeVoid) {
      ensureClosed(response.body());
      return kotlinUnitInstance(returnType);
    }
    // ... TypedResponse / decoder.decode(response, returnType)
  } finally {
    if (closeAfterDecode) {
      ensureClosed(response.body());
    }
  }
}
```

这段解释了几个常见困惑：

- 返回类型声明为 `Response` 时**完全跳过解码**，直接把响应体连接断掉后返回原始 `Response`。
- 2xx 正常解码；404 只有在 `dismiss404` 且非 void 时才当成功解码。
- 非成功状态码走 `ErrorDecoder.decode`；若它返回 `RetryableException`，会被上层 `runWithRetry` 捕获触发重试。
- `decodeErrorResponses` 为真且 Decoder 是/能处理 `PredicatedDecoder` 时，会用 Decoder 解 4xx/5xx body（最多缓冲 8192 字节）。

## Links

- [Feign (枢纽)](/docs/CS/Framework/Spring_Cloud/Feign.md)
- [Contract](/docs/CS/Framework/Spring_Cloud/Feign/Contract.md)
- [Proxy](/docs/CS/Framework/Spring_Cloud/Feign/Proxy.md)
- [SpringCloudIntegration](/docs/CS/Framework/Spring_Cloud/Feign/SpringCloudIntegration.md)
- [Spring Cloud OpenFeign](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md?id=rpc)

## References

- [SynchronousMethodHandler.java @ 13.17](https://github.com/OpenFeign/feign/blob/13.17/core/src/main/java/feign/SynchronousMethodHandler.java)
- [RequestTemplateFactoryResolver.java @ 13.17](https://github.com/OpenFeign/feign/blob/13.17/core/src/main/java/feign/RequestTemplateFactoryResolver.java)
- [ResponseHandler.java @ 13.17](https://github.com/OpenFeign/feign/blob/13.17/core/src/main/java/feign/ResponseHandler.java)
- [InvocationContext.java @ 13.17](https://github.com/OpenFeign/feign/blob/13.17/core/src/main/java/feign/InvocationContext.java)
- [DefaultRetryer.java @ 13.17](https://github.com/OpenFeign/feign/blob/13.17/core/src/main/java/feign/DefaultRetryer.java)
