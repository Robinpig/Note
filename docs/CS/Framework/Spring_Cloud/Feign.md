# Feign: Declarative HTTP Client

## Introduction

Feign 是一个**声明式 HTTP 客户端绑定器**：把带注解的 Java 接口在运行时编织成一个能发起真实 HTTP 请求并返回解码结果的代理对象。Spring Cloud OpenFeign 在此之上补齐了 Spring MVC 注解语义、Bean 装配、服务发现与负载均衡。

> 版本基线：核心库 `OpenFeign/feign` **13.17**（commit `1292c246`）；整合层 `spring-cloud-openfeign` **5.1.1**（commit `1f9d350`，对应 Spring Cloud 2026.0 Paddington 列车）。整合层的 `spring-cloud-openfeign-dependencies/pom.xml` 锁定 `feign.version=13.17`，两者版本严格对齐。

三个反直觉的点（也是本次深挖相对旧笔记的主要纠偏）：

- **代理不是一次 `newInstance` 能看清的**：13.x 的 `ReflectiveFeign<C>` 带了请求上下文泛型，且 `newInstance` 显式处理 `equals/hashCode/toString`、default 方法与**桥接方法**（旧版把这些散落在循环里）。
- **调用链不再是「模板 → 重试 → 执行」三步直筒**：13.x 在重试之外套了一层 [`MethodInterceptor`](/docs/CS/Framework/Spring_Cloud/Feign/Invocation.md) 责任链，`Invocation` 对象同时承载方法参数、`RequestTemplate` 和响应，甚至允许**短路**（不调用 `chain.next` 直接返回值）。
- **熔断 Targeter 换人了**：旧笔记里的 `HystrixTargeter` 在 5.1.1 已彻底不存在，取而代之的是 [`FeignCircuitBreakerTargeter`](/docs/CS/Framework/Spring_Cloud/Feign/SpringCloudIntegration.md) + `FeignCircuitBreaker.Builder`；`@Deprecated` 的 `Contract.Default` 也降级为继承 `DefaultContract` 的空壳。

## Architecture

Feign 的全链路可以拆成**两条时间线**：启动时「注册 + 建代理」（上半部），运行期「一次方法调用」（下半部）。前者把 `@FeignClient` 接口变成一个 JDK 动态代理，后者让代理方法真正跑完一次 HTTP 往返。

```dot
digraph feign_arch {
  rankdir=TB;
  node [shape=box, style="rounded,filled", fillcolor="#eef3fb", fontname="Helvetica"];
  edge [color="#555", fontsize=10];

  subgraph cluster_startup {
    label="启动期：注册与建代理";
    enable [label="@EnableFeignClients", fillcolor="#fdeccb"];
    registrar [label="FeignClientsRegistrar\n扫描 @FeignClient", fillcolor="#fdeccb"];
    fb [label="FeignClientFactoryBean\n(FactoryBean)", fillcolor="#fdeccb"];
    factory [label="FeignClientFactory\n(NamedContextFactory)\n每 client 一个子上下文", fillcolor="#fdeccb"];
    targeter [label="Targeter.target()", fillcolor="#fdeccb"];
    builder [label="Feign.Builder\ninternalBuild()", fillcolor="#fdeccb"];
    proxy [label="ReflectiveFeign.newInstance()\nJDK 动态代理", fillcolor="#f9d6c8"];
    enable -> registrar -> fb -> factory -> targeter -> builder -> proxy;
  }

  subgraph cluster_runtime {
    label="运行期：一次方法调用";
    handler [label="FeignInvocationHandler.invoke()", fillcolor="#e7f4e4"];
    dispatch [label="MethodHandler\n(SynchronousMethodHandler)", fillcolor="#e7f4e4"];
    chain [label="MethodInterceptor 责任链\n(可短路)", fillcolor="#e7f4e4"];
    template [label="RequestTemplate\n参数展开 / 拦截", fillcolor="#e7f4e4"];
    client [label="Client.execute()\n(HC5 / Http2 / Default)", fillcolor="#e7f4e4"];
    lb [label="FeignBlocking\nLoadBalancerClient", fillcolor="#e7f4e4"];
    response [label="ResponseHandler\nInvocationContext.proceed()", fillcolor="#e7f4e4"];
    handler -> dispatch -> chain -> template -> lb -> client -> response;
  }

  contract [label="Contract.parseAndValidateMetadata()\nSpringMvcContract", fillcolor="#e4eef7"];

  proxy -> handler;
  contract -> proxy [label="MethodMetadata"];
  proxy -> dispatch [label="Method→Handler 映射"];
}
```

### 两个版本的总入口

核心库的门面是抽象类 `Feign`，`Feign.builder()` 返回 `Builder`，`target()` 是生成代理的终点：

```java
public abstract class Feign {

  public static Builder builder() {
    return new Builder();
  }

  public static String configKey(Class targetType, Method method) {
    StringBuilder builder = new StringBuilder();
    builder.append(targetType.getSimpleName());
    builder.append('#').append(method.getName()).append('(');
    for (Type param : method.getGenericParameterTypes()) {
      param = Types.resolve(targetType, targetType, param);
      builder.append(Types.getRawType(param).getSimpleName()).append(',');
    }
    if (method.getParameterTypes().length > 0) {
      builder.deleteCharAt(builder.length() - 1);
    }
    return builder.append(')').toString();
  }

  public abstract <T> T newInstance(Target<T> target);
}
```

`configKey`（形如 `Route53#listByNameAndType(String,String)`）是贯穿全库的**方法身份**：日志、重试、熔断命名、Handler 分发都用它索引。

`Builder.target()` 与 `internalBuild()` 揭示了「构造 Builder → 生成代理」的两段式：

```java
public <T> T target(Class<T> apiType, String url) {
  return target(new HardCodedTarget<>(apiType, url));
}

public <T> T target(Target<T> target) {
  return build().newInstance(target);
}

@Override
public Feign internalBuild() {
  final ResponseHandler responseHandler =
      new ResponseHandler(
          logLevel, logger, decoder, errorDecoder, dismiss404,
          closeAfterDecode, decodeVoid, decodeErrorResponses,
          responseInterceptorChain());
  MethodHandler.Factory<Object> methodHandlerFactory =
      new SynchronousMethodHandler.Factory(
          client, retryer, requestInterceptors, methodInterceptors,
          responseHandler, logger, logLevel, propagationPolicy,
          new RequestTemplateFactoryResolver(encoder, queryMapEncoder), options);
  return new ReflectiveFeign<>(
      contract, methodHandlerFactory, invocationHandlerFactory, () -> null);
}
```

注意 `Builder` 已经把 `methodInterceptors`、`decodeErrorResponses`、`exceptionPropagationPolicy` 等新成员纳入构造，这些都是旧版本没有的。

### 深入四个分册

机制细节按下表分册展开，本页只讲全貌与装配关系：

- **[Contract](/docs/CS/Framework/Spring_Cloud/Feign/Contract.md)**：注解如何变成 `MethodMetadata`（`SpringMvcContract` / `BaseContract` / 参数展开器）。
- **[Proxy](/docs/CS/Framework/Spring_Cloud/Feign/Proxy.md)**：`ReflectiveFeign.newInstance` 如何把接口变成 JDK 动态代理，Method 如何映射到 Handler。
- **[Invocation](/docs/CS/Framework/Spring_Cloud/Feign/Invocation.md)**：一次方法调用如何经过责任链、模板构建、重试、`Client.execute` 与响应解码。
- **[SpringCloudIntegration](/docs/CS/Framework/Spring_Cloud/Feign/SpringCloudIntegration.md)**：Spring Cloud 如何扫描注册、按 client 建子上下文、选 Client、接负载均衡与熔断。

## Links

- [Contract](/docs/CS/Framework/Spring_Cloud/Feign/Contract.md)
- [Proxy](/docs/CS/Framework/Spring_Cloud/Feign/Proxy.md)
- [Invocation](/docs/CS/Framework/Spring_Cloud/Feign/Invocation.md)
- [SpringCloudIntegration](/docs/CS/Framework/Spring_Cloud/Feign/SpringCloudIntegration.md)
- [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md?id=rpc)
- [Spring RestClient](/docs/CS/Framework/Spring/RestClient.md)

## References

- [OpenFeign/feign 13.17 source](https://github.com/OpenFeign/feign/tree/13.17)
- [spring-cloud-openfeign 5.1.1 source](https://github.com/spring-cloud/spring-cloud-openfeign/tree/v5.1.1)
- [Spring Cloud OpenFeign Reference](https://docs.spring.io/spring-cloud-openfeign/reference/)
