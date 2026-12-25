# Spring Cloud OpenFeign: Registration, Contexts and Load Balancing

## Introduction

Spring Cloud OpenFeign 把核心 Feign 嵌进 Spring Boot：扫描 `@FeignClient` 接口注册成 Bean、为每个 client 建独立的子 ApplicationContext、装配编解码器/Contract/Retryer、再接上服务发现与负载均衡。核心是 `FeignClientsRegistrar`（扫描注册）→ `FeignClientFactoryBean`（建代理）→ `FeignClientFactory`（NamedContextFactory 子上下文）三件套。

> 版本基线：spring-cloud-openfeign 5.1.1（commit `1f9d350`），依赖 feign 13.17。片段取自 `org/springframework/cloud/openfeign/` 下相关类。

四个反直觉点（相对旧版的主要纠偏）：

- **`HystrixTargeter` 已不存在**：熔断走 `FeignCircuitBreakerTargeter` + `FeignCircuitBreaker.Builder`，且只有 `spring.cloud.openfeign.circuitbreaker.enabled=true` 且 classpath 有 `CircuitBreaker` 时才装配。
- **注册分 eager / lazy 两条路径**：`spring.cloud.openfeign.lazy-attributes-resolution` 默认 false → eager（`genericBeanDefinition(FeignClientFactoryBean.class)` + `addPropertyValue`），true → lazy（supplier + `setLazyInit(true)`）。旧笔记只展示了 lazy 分支。
- **`Client`  bean 建议单例且会告警**：5.1.1 新增 `warnIfAlreadyResolved`，同一 `contextId` 被初始化多次会 WARN，防止连接池/线程耗尽。
- **有 URL 时也会「拆包」负载均衡 Client**：若 classpath 有 LoadBalancer 但 `@FeignClient` 配了 url，会 `getDelegate()` 把 `FeignBlockingLoadBalancerClient` 拆掉，避免对固定 URL 仍做负载均衡。

<div style="text-align: center;">

![Spring Cloud OpenFeign 5.1.1 注册与子上下文](img/feign-springcloud-integration.svg)

</div>

<p style="text-align: center;">图 1. Spring Cloud OpenFeign 的装配链：Registrar 注册 FactoryBean，FeignClientFactory 为每个 client 建独立子上下文，Targeter 再按是否开启熔断选择代理包装方式。</p>

## Registering Clients: FeignClientsRegistrar

`@EnableFeignClients` 通过 `ImportBeanDefinitionRegistrar` 导入 `FeignClientsRegistrar`。入口 `registerBeanDefinitions` 先注册默认配置，再扫描 client：

```java
@Override
public void registerBeanDefinitions(AnnotationMetadata metadata, BeanDefinitionRegistry registry) {
  registerDefaultConfiguration(metadata, registry);
  registerFeignClients(metadata, registry);
}

public void registerFeignClients(AnnotationMetadata metadata, BeanDefinitionRegistry registry) {
  LinkedHashSet<BeanDefinition> candidateComponents = new LinkedHashSet<>();
  Map<String, Object> attrs = metadata.getAnnotationAttributes(EnableFeignClients.class.getName());
  final Class<?>[] clients = attrs == null ? null : (Class<?>[]) attrs.get("clients");
  if (clients == null || clients.length == 0) {
    ClassPathScanningCandidateComponentProvider scanner = getScanner();
    scanner.setResourceLoader(this.resourceLoader);
    scanner.addIncludeFilter(new AnnotationTypeFilter(FeignClient.class));
    Set<String> basePackages = getBasePackages(metadata);
    for (String basePackage : basePackages) {
      candidateComponents.addAll(scanner.findCandidateComponents(basePackage));
    }
  } else {
    for (Class<?> clazz : clients) {
      candidateComponents.add(new AnnotatedGenericBeanDefinition(clazz));
    }
  }

  for (BeanDefinition candidateComponent : candidateComponents) {
    if (candidateComponent instanceof AnnotatedBeanDefinition beanDefinition) {
      AnnotationMetadata annotationMetadata = beanDefinition.getMetadata();
      Assert.isTrue(annotationMetadata.isInterface(), "@FeignClient can only be specified on an interface");
      Map<String, Object> attributes =
          annotationMetadata.getAnnotationAttributes(FeignClient.class.getCanonicalName());
      String name = getClientName(attributes);
      registerClientConfiguration(registry, name, annotationMetadata.getClassName(),
          attributes.get("configuration"));
      registerFeignClient(registry, annotationMetadata, attributes);
    }
  }
}
```

`registerFeignClient` 按开关选 eager/lazy：

```java
private void registerFeignClient(BeanDefinitionRegistry registry,
    AnnotationMetadata annotationMetadata, Map<String, Object> attributes) {
  String className = annotationMetadata.getClassName();
  if (String.valueOf(false).equals(environment.getProperty(
      "spring.cloud.openfeign.lazy-attributes-resolution", String.valueOf(false)))) {
    eagerlyRegisterFeignClientBeanDefinition(className, attributes, registry);
  } else {
    lazilyRegisterFeignClientBeanDefinition(className, attributes, registry);
  }
}
```

eager 分支直接把 BeanDefinition 的类型设为 `FeignClientFactoryBean`，把注解属性逐个 `addPropertyValue`；lazy 分支用 supplier + `setLazyInit(true)`，在 supplier 里才解析 url/path/fallback 并调 `factoryBean.getObject()`。两者都注册 `FeignClientSpecification`（承载该 client 的自定义 configuration）和一个可刷新的 `Request.Options` / `RefreshableUrl` BeanDefinition（仅 `refresh-enabled=true` 时）。

`registerClientConfiguration` 为每个 client 建一个 `FeignClientSpecification`：

```java
private void registerClientConfiguration(BeanDefinitionRegistry registry, Object name,
    Object className, Object configuration) {
  BeanDefinitionBuilder builder =
      BeanDefinitionBuilder.genericBeanDefinition(FeignClientSpecification.class);
  builder.addConstructorArgValue(name);
  builder.addConstructorArgValue(className);
  builder.addConstructorArgValue(configuration);
  registry.registerBeanDefinition(
      name + "." + FeignClientSpecification.class.getSimpleName(), builder.getBeanDefinition());
}
```

## FeignClientFactoryBean: Building the Target

`FeignClientFactoryBean implements FactoryBean<Object>, InitializingBean, ApplicationContextAware`；`getObject()` 直接调 `getTarget()`。`getTarget` 是装配总入口：

```java
<T> T getTarget() {
  FeignClientFactory feignClientFactory =
      beanFactory != null ? beanFactory.getBean(FeignClientFactory.class)
          : applicationContext.getBean(FeignClientFactory.class);
  Feign.Builder builder = feign(feignClientFactory);
  if (!StringUtils.hasText(url) && !isUrlAvailableInConfig(contextId)) {
    // 没有 url → 走负载均衡
    if (!name.startsWith("http://") && !name.startsWith("https://")) {
      url = "http://" + name;
    } else {
      url = name;
    }
    url += cleanPath();
    return (T) loadBalance(builder, feignClientFactory, new HardCodedTarget<>(type, name, url));
  }
  if (StringUtils.hasText(url) && !url.startsWith("http://") && !url.startsWith("https://")) {
    url = "http://" + url;
  }
  Client client = getOptional(feignClientFactory, Client.class);
  if (client != null) {
    warnIfAlreadyResolved();
    if (client instanceof FeignBlockingLoadBalancerClient) {
      client = ((FeignBlockingLoadBalancerClient) client).getDelegate();
    }
    if (client instanceof RetryableFeignBlockingLoadBalancerClient) {
      client = ((RetryableFeignBlockingLoadBalancerClient) client).getDelegate();
    }
    builder.client(client);
  }
  applyBuildCustomizers(feignClientFactory, builder);
  Targeter targeter = get(feignClientFactory, Targeter.class);
  return targeter.target(this, builder, feignClientFactory,
      resolveTarget(feignClientFactory, contextId, url));
}
```

`feign(context)` 从子上下文取出必需的三个组件（logger / encoder / decoder / contract）：

```java
protected Feign.Builder feign(FeignClientFactory context) {
  FeignLoggerFactory loggerFactory = get(context, FeignLoggerFactory.class);
  Logger logger = loggerFactory.create(type);

  Feign.Builder builder = get(context, Feign.Builder.class)
      .logger(logger)
      .encoder(get(context, Encoder.class))
      .decoder(get(context, Decoder.class))
      .contract(get(context, Contract.class));
  configureFeign(context, builder);
  return builder;
}
```

`configureFeign` 处理**配置优先级**：`default-to-properties`（默认 true）决定 properties 覆盖 @Configuration，还是反过来：

```java
protected void configureFeign(FeignClientFactory context, Feign.Builder builder) {
  FeignClientProperties properties = /* ... */;
  FeignClientConfigurer feignClientConfigurer = getOptional(context, FeignClientConfigurer.class);
  setInheritParentContext(feignClientConfigurer.inheritParentConfiguration());

  if (properties != null && inheritParentContext) {
    if (properties.isDefaultToProperties()) {
      configureUsingConfiguration(context, builder);
      configureUsingProperties(
          properties.getConfig().get(properties.getDefaultConfig()),
          properties.getConfig().get(contextId), builder);
    } else {
      configureUsingProperties(
          properties.getConfig().get(properties.getDefaultConfig()),
          properties.getConfig().get(contextId), builder);
      configureUsingConfiguration(context, builder);
    }
    configureDefaultRequestElements(/* ... */, builder);
  } else {
    configureUsingConfiguration(context, builder);
  }
}
```

`configureUsingConfiguration` 逐项取 `Logger.Level` / `Retryer` / `ErrorDecoder`（含 `FeignErrorDecoderFactory` 兜底）/ `Request.Options` / `RequestInterceptor`，按 `AnnotationAwareOrderComparator` 排序。

## FeignClientFactory: One Child Context per Client

`FeignClientFactory extends NamedContextFactory<FeignClientSpecification>`——每个 client name 一个独立 ApplicationContext，父上下文为 `FeignClientsConfiguration`：

```java
public class FeignClientFactory extends NamedContextFactory<FeignClientSpecification> {

  public FeignClientFactory() {
    this(new HashMap<>());
  }

  public FeignClientFactory(
      Map<String, ApplicationContextInitializer<GenericApplicationContext>> applicationContextInitializers) {
    super(FeignClientsConfiguration.class, "spring.cloud.openfeign",
        "spring.cloud.openfeign.client.name", applicationContextInitializers);
  }

  public <T> @Nullable T getInstanceWithoutAncestors(String name, Class<T> type) {
    try {
      return BeanFactoryUtils.beanOfType(getContext(name), type);
    } catch (BeansException ex) {
      return null;
    }
  }
}
```

`FeignAutoConfiguration.feignContext()` 把所有 `FeignClientSpecification` 注入这个 factory：

```java
@Bean
public FeignClientFactory feignContext() {
  FeignClientFactory context = new FeignClientFactory();
  context.setConfigurations(this.configurations);
  return context;
}
```

`FeignClientsConfiguration` 是子上下文的默认装配源：`feignDecoder` / `feignEncoder` / `feignQueryMapEncoder` / `feignContract`（`SpringMvcContract`）/ `feignRetryer`（`Retryer.NEVER_RETRY`）/ `Feign.Builder`（prototype）。Builder 分两档：

```java
@Bean
@Scope("prototype")
@ConditionalOnMissingBean
public Feign.Builder feignBuilder(Retryer retryer) {
  return Feign.builder().retryer(retryer);
}

// circuitbreaker.enabled=true 且 classpath 有 CircuitBreaker：
@Bean
@Scope("prototype")
@ConditionalOnMissingBean
@ConditionalOnBean(CircuitBreakerFactory.class)
public Feign.Builder circuitBreakerFeignBuilder(CircuitBreakerFactory circuitBreakerFactory,
    FeignCircuitBreakerProperties circuitBreakerProperties,
    ObjectProvider<CircuitBreakerNameResolver> circuitBreakerNameResolver) {
  return FeignCircuitBreaker.builder()
      .circuitBreakerFactory(circuitBreakerFactory)
      .circuitBreakerGroupEnabled(circuitBreakerProperties.getGroup().isEnabled())
      .circuitBreakerNameResolver(
          circuitBreakerNameResolver.getIfAvailable(
              () -> defaultCircuitBreakerNameResolver(circuitBreakerProperties)));
}
```

## Targeter: Default vs Circuit Breaker

`FeignAutoConfiguration` 按条件选 Targeter：熔断关闭时装配 `DefaultTargeter`（`return feign.target(target)`）；熔断开启且存在 `CircuitBreakerFactory` 时装配 `FeignCircuitBreakerTargeter`：

```java
class FeignCircuitBreakerTargeter implements Targeter {

  @Override
  public <T> T target(FeignClientFactoryBean factory, Feign.Builder feign,
      FeignClientFactory context, Target.HardCodedTarget<T> target) {
    if (!(feign instanceof FeignCircuitBreaker.Builder builder)) {
      return feign.target(target);
    }
    String name = !StringUtils.hasText(factory.getContextId())
        ? factory.getName() : factory.getContextId();
    Class<?> fallback = factory.getFallback();
    if (fallback != void.class) {
      return targetWithFallback(name, context, target, builder, fallback);
    }
    Class<?> fallbackFactory = factory.getFallbackFactory();
    if (fallbackFactory != void.class) {
      return targetWithFallbackFactory(name, context, target, builder, fallbackFactory);
    }
    return builder(name, builder).target(target);
  }
}
```

fallback / fallbackFactory 实例从 client 子上下文按类型取（`getFromContext`），并做 `FactoryBean` 解包与类型兼容校验。熔断名解析有两档：`DefaultCircuitBreakerNameResolver` 返回 `Feign.configKey(target.type(), method)`；`AlphanumericCircuitBreakerNameResolver`（`alphanumeric-ids.enabled=true`，默认）把非字母数字字符剔掉。

## Load Balancing: FeignBlockingLoadBalancerClient

当 `@FeignClient` 没有 url（服务名调用）时走 `loadBalance()`：取 `Client` bean（通常是 `FeignBlockingLoadBalancerClient`），交给 `Targeter`。该 Client 把 URL 的 host 当 serviceId 交给 `LoadBalancerClient.choose` 选实例，再 `reconstructURI` 重建 URL：

```java
@Override
public Response execute(Request request, Request.Options options) throws IOException {
  final URI originalUri = URI.create(request.url());
  String serviceId = originalUri.getHost();
  Assert.state(serviceId != null, "Request URI does not contain a valid hostname: " + originalUri);
  String hint = getHint(serviceId);
  DefaultRequest<RequestDataContext> lbRequest =
      new DefaultRequest<>(new RequestDataContext(buildRequestData(request), hint));
  // ... supportedLifecycleProcessors.forEach(lifecycle -> lifecycle.onStart(lbRequest));
  ServiceInstance instance = loadBalancerClient.choose(serviceId, lbRequest);
  if (instance == null) {
    // ... lifecycle.onComplete(DISCARD)
    return Response.builder()
        .request(request).status(HttpStatus.SERVICE_UNAVAILABLE.value())
        .body(message, StandardCharsets.UTF_8).build();
  }
  String reconstructedUrl = loadBalancerClient.reconstructURI(instance, originalUri).toString();
  Request newRequest = buildRequest(request, reconstructedUrl, instance);
  return executeWithLoadBalancerLifecycleProcessing(
      delegate, options, newRequest, lbRequest, lbResponse, supportedLifecycleProcessors);
}
```

选不到实例时返回 **503**（不是抛异常），并经 `LoadBalancerLifecycle` 的 `onComplete(DISCARD)` 回调。`transformers`（`LoadBalancerFeignRequestTransformer`）可在转发前改写请求。`RetryableFeignBlockingLoadBalancerClient` 在其之上叠加重试。

Client  bean 的来源由 `FeignAutoConfiguration` 按 classpath 条件决定：`HttpClient5FeignConfiguration` 提供 `ApacheHttp5Client`、`Http2ClientFeignConfiguration` 提供 `Http2Client`；负载均衡场景下由 `FeignLoadBalancerAutoConfiguration` 包装成 `FeignBlockingLoadBalancerClient`。

## Links

- [Feign (枢纽)](/docs/CS/Framework/Spring_Cloud/Feign.md)
- [Contract](/docs/CS/Framework/Spring_Cloud/Feign/Contract.md)
- [Proxy](/docs/CS/Framework/Spring_Cloud/Feign/Proxy.md)
- [Invocation](/docs/CS/Framework/Spring_Cloud/Feign/Invocation.md)
- [LoadBalancer](/docs/CS/Framework/Spring_Cloud/LoadBalancer.md)
- [Resilience4j](/docs/CS/Framework/Spring_Cloud/Resilience4j.md)

## References

- [FeignClientsRegistrar.java @ v5.1.1](https://github.com/spring-cloud/spring-cloud-openfeign/blob/v5.1.1/spring-cloud-openfeign-core/src/main/java/org/springframework/cloud/openfeign/FeignClientsRegistrar.java)
- [FeignClientFactoryBean.java @ v5.1.1](https://github.com/spring-cloud/spring-cloud-openfeign/blob/v5.1.1/spring-cloud-openfeign-core/src/main/java/org/springframework/cloud/openfeign/FeignClientFactoryBean.java)
- [FeignClientFactory.java @ v5.1.1](https://github.com/spring-cloud/spring-cloud-openfeign/blob/v5.1.1/spring-cloud-openfeign-core/src/main/java/org/springframework/cloud/openfeign/FeignClientFactory.java)
- [FeignCircuitBreakerTargeter.java @ v5.1.1](https://github.com/spring-cloud/spring-cloud-openfeign/blob/v5.1.1/spring-cloud-openfeign-core/src/main/java/org/springframework/cloud/openfeign/FeignCircuitBreakerTargeter.java)
- [FeignBlockingLoadBalancerClient.java @ v5.1.1](https://github.com/spring-cloud/spring-cloud-openfeign/blob/v5.1.1/spring-cloud-openfeign-core/src/main/java/org/springframework/cloud/openfeign/loadbalancer/FeignBlockingLoadBalancerClient.java)
