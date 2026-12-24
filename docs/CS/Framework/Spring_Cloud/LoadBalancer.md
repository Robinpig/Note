## Introduction

**客户端负载均衡**：每个调用方自己持有服务实例列表，并在本地完成选实例——与集中式网关 / 服务端 LB 相对。好处是少一跳网络、无单点；代价是策略库要被每个客户端依赖引入。

Spring Cloud LoadBalancer（SCL）是 [Ribbon](/docs/CS/Framework/Spring_Cloud/Ribbon.md) 的替代品，从 Spring Cloud 2020.0 起成为官方默认。它建立在 Reactor 之上，契约接口是 `ReactiveLoadBalancer`，面向 `ServiceInstance` 的实现接口是 `ReactorServiceInstanceLoadBalancer`：

```java
public interface ReactiveLoadBalancer<T> {

    @SuppressWarnings("rawtypes")
    Publisher<Response<T>> choose(Request request);

    default Publisher<Response<T>> choose() {
        return choose(REQUEST);
    }
}
```

> **源码基线：Spring Cloud 2026.0.1（Paddington）→ `spring-cloud-loadbalancer` 5.1.1 + `spring-cloud-commons` 5.1.1，对应 Spring Boot 4.2.1、Spring Framework 7.1.1。** 本页默认值、属性前缀与类名按该版本源码核对。5.x 继续保留 API 版本感知的 `ReactiveApiVersionServiceInstanceListSupplier` / `BlockingApiVersionServiceInstanceListSupplier`，并为 Spring HTTP Interface Client 的 `RestClient` / `WebClient` 服务组提供 `LoadBalancerRestClientHttpServiceGroupConfigurer`、`LoadBalancerWebClientHttpServiceGroupConfigurer` 自动配置。

<div style="text-align: center;">

![Spring Cloud LoadBalancer 5.1.1 实例供应器与选择器](img/cloud-loadbalancer-chain.svg)

</div>

<p style="text-align: center;">图 1. Spring Cloud LoadBalancer 5.1.1 实例供应器与选择器：Discovery → Caching → 过滤/偏好 Supplier 链，以及默认 RoundRobin 与自定义 LoadBalancer。</p>

## Built-in Algorithms

| 实现 | 行为 |
| :-- | :-- |
| `RoundRobinLoadBalancer` | **默认**。内部保存 `AtomicInteger position`，按次序取模；实例只有一个时不递增位置 |
| `RandomLoadBalancer` | 在实例列表里随机挑一台；实例数多时分布与轮询接近 |
| `WeightedServiceInstanceListSupplier` | 严格说是前置筛选而非算法：按元数据 `weight` 加权生成实例分布（预设 `weighted`） |

默认 LoadBalancer Bean 由 `LoadBalancerClientConfiguration` 注册，`@ConditionalOnMissingBean`——在服务专属子上下文里放一个自己的 `ReactorLoadBalancer<ServiceInstance>` 就会覆盖它：

```java
// 这个类不要被主应用的组件扫描扫到，只在 @LoadBalancerClient(configuration=...) 中引用
public class CustomLoadBalancerConfiguration {

    @Bean
    ReactorLoadBalancer<ServiceInstance> randomLoadBalancer(Environment env,
            LoadBalancerClientFactory factory) {
        String name = env.getProperty(LoadBalancerClientFactory.PROPERTY_NAME);
        return new RandomLoadBalancer(
                factory.getLazyProvider(name, ServiceInstanceListSupplier.class), name);
    }
}
```

> [!WARNING]
> **“不要被组件扫描”不是风格而是机制**：`LoadBalancerClientFactory` 为每个 serviceId 建独立子上下文。配置类若被主上下文扫到，里面的 `@Bean` 就会变成全局 Bean，所有服务串用同一策略，典型症状是“只配了 A 服务，B 服务的策略也变了”。

## ServiceInstanceListSupplier

**实例从哪里来**（supplier）与**怎么选**（load balancer）是两个正交关注点。SCL 用装饰器链表达前者，`ServiceInstanceListSupplierBuilder` 负责按顺序组装：

```java
ServiceInstanceListSupplier.builder()
        .withDiscoveryClient()     // 从注册中心拉
        .withCaching()             // 加缓存
        .withZonePreference()      // 同 zone 优先
        .build(context);
```

| Supplier | 职责 | builder 方法 |
| :-- | :-- | :-- |
| `DiscoveryClientServiceInstanceListSupplier` | 从 `ReactiveDiscoveryClient` 拉实例 | `.withDiscoveryClient()` |
| `StaticServiceInstanceListSupplier` | 不经注册中心，用静态列表（`spring.cloud.discovery.client.simple.instances`） | — |
| `CachingServiceInstanceListSupplier` | 缓存上层结果；classpath 有 Caffeine 用 Caffeine，否则 `DefaultLoadBalancerCache` | `.withCaching()` |
| `HealthCheckServiceInstanceListSupplier` | 定时探活，只返回健康实例；**全部不健康时返回全部**；自身用 `Flux.replay()` 缓存 | `.withHealthChecks()` / `.withBlockingHealthChecks()` |
| `ZonePreferenceServiceInstanceListSupplier` | 优先同 zone；本 zone 无实例退回全部 | `.withZonePreference()` |
| `WeightedServiceInstanceListSupplier` | 按元数据 `weight` 加权 | `.withWeighted()` |
| `SubsetServiceInstanceListSupplier` | 每个客户端只看固定子集，降低大规模集群缓存压力；`subset.size` 默认 100 | `.withSubset()` |
| `HintBasedServiceInstanceListSupplier` | 按 `X-SC-LB-Hint` 头或 `spring.cloud.loadbalancer.hint.*` 选实例 | `.withHints()` |
| `SameInstancePreferenceServiceInstanceListSupplier` | 优先复用上次选中的实例 | `.withSameInstancePreference()` |
| `RequestBasedStickySessionServiceInstanceListSupplier` | 按 cookie `sc-lb-instance-id` 粘到固定实例 | `.withRequestBasedStickySession()` |
| `RetryAwareServiceInstanceListSupplier` | 重试时避开上一次失败的实例 | `.withRetryAwareness()` |
| `ReactiveApiVersionServiceInstanceListSupplier` | 按 API 版本筛选实例（Framework 7 API 版本化） | `.withReactiveApiVersioning()` |

### Order Matters

> [!WARNING]
> **`withCaching()` 必须紧跟在从网络取实例的那一层之后、任何过滤层之前**。写反的后果是缓存了已过滤后的结果：zone 变化、健康状态变化都无法反映到缓存里，要等 TTL 过期才恢复。

另外：`HealthCheckServiceInstanceListSupplier` 自身已基于 `Flux.replay()` 做缓存，套了它之后**不必再套 `withCaching()`**；默认 `health-check` 预设就是 `withDiscoveryClient().withHealthChecks()`。

不想写 Bean 时，用单客户端或全局属性选择预置组合（`spring.cloud.loadbalancer.configurations` / `spring.cloud.loadbalancer.clients.<id>.configurations`）：

| 值 | 组合 |
| :-- | :-- |
| `zone-preference` | discovery + caching + zone-preference |
| `health-check` | discovery + health-checks（默认探活间隔 25s、初始延迟 0） |
| `weighted` | discovery + caching + weighted |
| `subset` | discovery + caching + subset |
| `same-instance-preference` | discovery + caching + same-instance-preference |
| `request-based-sticky-session` | discovery + caching + request-based-sticky-session |
| `api-version` | discovery + caching + API 版本筛选 |

> [!NOTE]
> **一个客户端只匹配一个预设字符串**（源码里用 `equalsIgnoreCase` 比较），不是列表。需要同时叠加 zone + health-check 这类组合时，写自定义 `ServiceInstanceListSupplier` Bean 或配置类。

### Two Pitfalls of Zone Awareness

1. **客户端侧 zone 来源**：由各 `DiscoveryClient` 决定，目前只有 Eureka 会自动把 zone 传给 LoadBalancer；[Consul](/docs/CS/Framework/Spring_Cloud/Consul.md)、[Nacos](/docs/CS/Framework/nacos/Nacos.md) 等需要手工设置 `spring.cloud.loadbalancer.zone`。不设时 zone 为 null，`ZonePreferenceServiceInstanceListSupplier` 直接返回全部实例——**配了 `zone-preference` 却毫无效果是常见现象**。
2. **实例侧 zone** 取 `ServiceInstance` 元数据 key 为 `zone` 的值（`default-zone-metadata-name=zone`），注册时要把 zone 写进 tags / metadata。

## Customize per Service

```java
@Configuration(proxyBeanMethods = false)
@LoadBalancerClient(value = "store-service", configuration = StoreLoadBalancerConfig.class)
public class LoadBalancerWiring {

    @Bean
    @LoadBalanced
    RestClient.Builder loadBalancedRestClientBuilder() {
        return RestClient.builder();
    }
}
```

`LoadBalancerClientFactory` 为每个 serviceId 创建**独立的 Spring 子上下文**（默认懒加载，首次请求时初始化）。可用 `spring.cloud.loadbalancer.eager-load.clients=store-service,order-service` 预加载，避免首请求慢。

属性层级从高到低：

1. `@LoadBalancerClient(configuration=...)` 向子上下文注册的 Bean；
2. `spring.cloud.loadbalancer.clients.<serviceId>.*` 单客户端属性；
3. `spring.cloud.loadbalancer.*` 全局属性。

以下四项**只能全局设置**，不提供客户端级反向覆盖：`enabled`、`retry.enabled`、`cache.enabled`、`stats.micrometer.enabled`。缓存本身默认 `ttl=35s`、`capacity=256`（`spring.cloud.loadbalancer.cache.*`）。

> [!TIP]
> AOT / GraalVM 原生镜像依赖 `LoadBalancerChildContextInitializer` 预先建立子上下文，**必须显式声明 serviceId**（`@LoadBalancerClient` 的 `value`/`name`，或 `eager-load.clients`），否则运行时会找不到 LoadBalancer client。

## Custom Strategy: Canary Routing

下面是一个按请求 Header 做金丝雀分流的自定义实现，重点在 `choose` 与 `getInstanceResponse`：

```java
public class CanaryLoadBalancer implements ReactorServiceInstanceLoadBalancer {

    private static final String TRAFFIC_VERSION = "X-Traffic-Version";
    private final ObjectProvider<ServiceInstanceListSupplier> suppliers;
    private final String serviceId;
    private final AtomicInteger position = new AtomicInteger(0);

    @Override
    public Mono<Response<ServiceInstance>> choose(Request request) {
        ServiceInstanceListSupplier supplier = suppliers
                .getIfAvailable(NoopServiceInstanceListSupplier::new);
        return supplier.get(request).next()
                .map(instances -> select(request, instances));
    }

    private Response<ServiceInstance> select(Request request, List<ServiceInstance> instances) {
        if (instances.isEmpty()) {
            return new EmptyResponse();
        }
        if (request.getContext() instanceof RequestDataContext context) {
            HttpHeaders headers = context.getClientRequest().getHeaders();
            String version = headers.getFirst(TRAFFIC_VERSION);
            List<ServiceInstance> candidates = instances.stream()
                    .filter(i -> version == null
                            ? !i.getMetadata().containsKey("version")
                            : version.equalsIgnoreCase(i.getMetadata().get("version")))
                    .toList();
            if (!candidates.isEmpty()) {
                instances = candidates;
            }
        }
        int pos = Math.abs(position.incrementAndGet());
        return new DefaultResponse(instances.get(pos % instances.size()));
    }
}
```

两点值得留意：

- **请求上下文类型因客户端而异**：`WebClient` 提供 `RequestDataContext`，`RestClient` / `RestTemplate` 走阻塞路径，`Request.getContext()` 可能是 `DefaultRequestContext` 或其他类型；拿不到 Header 时要有降级策略，否则表现为“WebClient 上调通了、别处不生效”。
- **空列表返回 `EmptyResponse` 而不是抛异常**：异常会被上层重试/熔断链路误判为调用失败；没有匹配的金丝雀节点时可以退回全量或返回空响应，按业务语义选。

## Retry and Observability

LoadBalancer 的重试默认值（`spring.cloud.loadbalancer.retry.*`，5.1.1）：

| 属性 | 默认值 | 说明 |
| :-- | :-- | :-- |
| `enabled` | `true` | 但 `retryOnAllOperations=false` 时只重试幂等操作（GET 等） |
| `max-retries-on-next-service-instance` | `1` | 换下一个实例重试次数 |
| `max-retries-on-same-service-instance` | `0` | 同实例重试次数；开启时由 `RetryAwareServiceInstanceListSupplier` 避开上次实例 |
| `retry-on-all-operations` | `false` | POST 等非幂等操作是否也重试；订单类接口不要开 |
| `retryable-status-codes` | 空 | 额外需要重试的 HTTP 状态码 |
| `backoff.enabled` | `false` | 退避开关；`min-backoff=5ms`、`jitter=0.5` |

```yaml
spring:
  cloud:
    loadbalancer:
      stats:
        micrometer:
          enabled: true    # 默认 false；暴露 loadbalancer.requests 等指标
```

指标由 `MicrometerStatsLoadBalancerLifecycle` 产生，可与 Micrometer Tracing 联动，在一次链路里看到“选了哪个实例、花了多久、是否走了重试”。

<div style="text-align: center;">

![Spring Cloud LoadBalancer 5.1.1 配置方式与调用入口](img/cloud-loadbalancer-decision.svg)

</div>

<p style="text-align: center;">图 2. Spring Cloud LoadBalancer 5.1.1 配置方式与调用入口：全局 → 单客户端 → 自定义配置类，预设组合与主要调用入口。</p>

## Common Pitfalls

1. **把配置类放在组件扫描路径下**：配置类里的 Bean 泄漏到根上下文，所有服务统一变策略；放到独立包或静态内部类，只用 `configuration=` 引用。
2. **`configurations` 写多个值**：只匹配一个预设字符串，写 `health-check,zone-preference` 不会组合生效；需要组合时自定义 Supplier。
3. **`withCaching` 顺序错误**：过滤层放在缓存之前，导致过滤结果被缓存；必须 discovery → caching → filter。
4. **zone 没效果**：`spring.cloud.loadbalancer.zone` 没配，或实例 metadata 没有 `zone`；两侧都设才会生效。
5. **`lb://` 与 serviceId 大小写不一致**：服务发现名大小写敏感时匹配不到，表现为 `No instances available`。
6. **重试放大**：`retry-on-all-operations=true` 后 POST 重复提交；LoadBalancer 重试与 Feign / RestClient 自身重试叠加，次数要按乘积评估。
7. **把 `LoadBalancer` 当全量健康治理**：默认只是选实例与简单重试；熔断、隔离、排队交给 [Resilience4j](/docs/CS/Framework/Spring_Cloud/Resilience4j.md) 或服务网格。

## Links

- [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md)
- [Ribbon](/docs/CS/Framework/Spring_Cloud/Ribbon.md)
- [Spring Cloud OpenFeign](/docs/CS/Framework/Spring_Cloud/Feign.md)
- [Spring Cloud Consul](/docs/CS/Framework/Spring_Cloud/Consul.md)
- [Spring Cloud Gateway](/docs/CS/Framework/Spring_Cloud/gateway.md)
- [Nacos](/docs/CS/Framework/nacos/Nacos.md)

## References

1. [Spring Cloud Commons - LoadBalancer Reference](https://docs.spring.io/spring-cloud-commons/reference/spring-cloud-commons/loadbalancer.html)
2. [Spring Cloud LoadBalancer Reference](https://docs.spring.io/spring-cloud-loadbalancer/reference/)
3. [Spring Cloud Commons（GitHub）](https://github.com/spring-cloud/spring-cloud-commons)