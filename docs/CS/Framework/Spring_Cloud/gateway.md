## Introduction

Spring Cloud Gateway 是 Spring Cloud 的 API 网关，用来承接南北向流量：路由匹配、路径改写、鉴权、限流、重试、熔断与指标。它是 [Zuul 1](/docs/CS/Framework/Spring_Cloud/Zuul.md) 的后续方案，但 5.x 已经分成两个独立实现，**一个应用只能选一个 flavor**。

> **源码基线：Spring Cloud 2026.0.1（Paddington）→ `spring-cloud-gateway-server-webflux`、`spring-cloud-gateway-server-webmvc` 5.1.1，对应 Spring Boot 4.2.1、Spring Framework 7.1.1。** 本页的包名、配置前缀、过滤器顺序与默认值均按该版本源码核对。

| flavor | 运行时 | 路由模型 | starter |
| :-- | :-- | :-- | :-- |
| **WebFlux（响应式）** | Reactor Netty，事件循环 | YAML `routes:` 或 `RouteLocator` DSL | `spring-cloud-starter-gateway-server-webflux` |
| **WebMVC（Servlet）** | Tomcat，阻塞模型 | YAML `routes:` 或 `GatewayRouterFunctions` / `ProxyExchange` | `spring-cloud-starter-gateway-server-webmvc` |

> [!WARNING]
> **5.x 的 artifact 与配置前缀都变了，照抄旧教程会静默失效**：
>
> | 旧（3.x / 4.x） | 新（5.x） |
> | :-- | :-- |
> | `spring-cloud-starter-gateway` | `spring-cloud-starter-gateway-server-webflux` |
> | `spring-cloud-starter-gateway-mvc` | `spring-cloud-starter-gateway-server-webmvc` |
> | `spring.cloud.gateway.routes` | `spring.cloud.gateway.server.webflux.routes` |
> | `spring.cloud.gateway.mvc.routes` | `spring.cloud.gateway.server.webmvc.routes` |
> | `spring.cloud.gateway.enabled` | `spring.cloud.gateway.server.webflux.enabled` / `.webmvc.enabled` |

## How It Works

WebFlux flavor 的核心模型由三部分组成：

- **Route**：`id` + 目标 `uri` + 一组 `Predicate` + 一组 `GatewayFilter`；
- **RoutePredicateHandlerMapping**：在 `DispatcherHandler` 链路里按顺序遍历 `RouteLocator`，第一个 predicate 命中的 Route 胜出，并写入 exchange 属性 `GATEWAY_ROUTE_ATTR`；
- **FilteringWebHandler**：把全局 `GlobalFilter` 与当前 Route 的 `GatewayFilter` 合并、按 order 排序后组成过滤器链，链尾的 `NettyRoutingFilter` 才真正发起下游请求。

<div style="text-align: center;">

![Spring Cloud Gateway 5.1.1 WebFlux 请求处理链路](img/cloud-gateway-request-flow.svg)

</div>

<p style="text-align: center;">图 1. Spring Cloud Gateway 5.1.1 WebFlux 请求处理链路：路由匹配、全局/路由过滤器合并、负载均衡与 Netty 转发顺序。</p>

WebFlux 的过滤器骨架（order 越小越先执行）：

| 阶段 | 过滤器 / 处理器 | order | 作用 |
| :-- | :-- | ---: | :-- |
| 路由匹配 | `RoutePredicateHandlerMapping` | — | 管理端口请求不进入网关路由；选 Route 并放入 exchange |
| 过滤器链组装 | `FilteringWebHandler` | — | 合并 GlobalFilter 与路由 Filter，`AnnotationAwareOrderComparator.sort` |
| 请求准备 | `RouteToRequestUrlFilter` | 10000 | 把 `Route.uri` 与请求路径拼成目标 URI，处理 `lb://` |
| 负载均衡 | `ReactiveLoadBalancerClientFilter` | 10150 | 通过 Reactive LoadBalancer 选实例，替换 URI 的 host/port |
| 真正转发 | `NettyRoutingFilter` | `LOWEST_PRECEDENCE` | 用 Reactor Netty `HttpClient` 发请求并回写响应 |
| 响应写回 | `NettyWriteResponseFilter` | -1 | 把下游响应写回客户端；`GatewayMetricsFilter` 紧随其后取 order 0 |
| WebSocket | `WebsocketRoutingFilter` | `LOWEST_PRECEDENCE - 1` | `ws://` / `wss://` 升级代理 |

路由级 Filter（YAML `filters:`）如果没有显式指定 order，`RouteDefinitionRouteLocator` 会按声明顺序赋 order `1..n`，所以它们通常先于上述 `10000+` 的全局过滤器执行——这也是为什么 `StripPrefix`、`RewritePath`、`AddRequestHeader` 能改出正确的下游请求。

## AutoConfiguration

WebFlux 侧的入口是 `GatewayAutoConfiguration`：

```java
@Configuration(proxyBeanMethods = false)
@ConditionalOnProperty(name = "spring.cloud.gateway.server.webflux.enabled", matchIfMissing = true)
@EnableConfigurationProperties
@AutoConfigureBefore({ HttpHandlerAutoConfiguration.class, WebFluxAutoConfiguration.class })
@AutoConfigureAfter({ GatewayReactiveLoadBalancerClientAutoConfiguration.class,
        GatewayClassPathWarningAutoConfiguration.class })
@ConditionalOnClass(DispatcherHandler.class)
public class GatewayAutoConfiguration {
}
```

- `GatewayProperties` 前缀 **`spring.cloud.gateway.server.webflux`**：`routes`、`default-filters`、`streaming-media-types`（默认 `text/event-stream`、`application/x-ndjson`）、`fail-on-route-definition-error` 默认 `true`、`route-filter-cache-enabled` 默认 `false`。
- `GatewayReactiveLoadBalancerClientAutoConfiguration` 在 classpath 同时有 LoadBalancer 与 `DispatcherHandler` 时装配 `ReactiveLoadBalancerClientFilter`；没有 LoadBalancer 时由 `GatewayNoLoadBalancerClientAutoConfiguration` 兜底。
- `GatewayMetricsAutoConfiguration` 注册 `GatewayMetricsFilter`，指标前缀默认 `spring.cloud.gateway`，可用 `spring.cloud.gateway.server.webflux.metrics.prefix` 调整，并支持额外 tags。
- 路由定义来源：`PropertiesRouteDefinitionLocator`（YAML）、`DiscoveryClientRouteDefinitionLocator`（服务发现自动路由，`discovery.locator.enabled` 默认 `false`）、`InMemoryRouteDefinitionRepository`、`RedisRouteDefinitionRepository` 等，统一经 `CompositeRouteDefinitionLocator`、`CachingRouteLocator` 提供给 `RoutePredicateHandlerMapping`。
- **Actuator**：WebFlux 提供 `gateway` 端点，暴露 `/actuator/gateway/routes`、`/actuator/gateway/routes/{id}` 等，用于查看生效路由与谓词/过滤器链；不要在生产无认证暴露写操作。

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: order-route
              uri: lb://order-service
              predicates:
                - Path=/api/orders/**
              filters:
                - StripPrefix=1
                - AddRequestHeader=X-Gateway, order-gateway
          default-filters:
            - DedupeResponseHeader=Access-Control-Allow-Origin
```

WebMVC flavor 用 `GatewayServerMvcAutoConfiguration`，前缀 **`spring.cloud.gateway.server.webmvc`**，开关 `spring.cloud.gateway.server.webmvc.enabled`（缺省 true）。它基于 Servlet `RouterFunction`，典型 YAML 写法把谓词与过滤器写成 `name + args`：

```yaml
spring:
  cloud:
    gateway:
      server:
        webmvc:
          routes:
            - id: order-route
              uri: lb://order-service
              predicates:
                - name: Path
                  args:
                    pattern: /api/orders/**
              filters:
                - name: StripPrefix
                  args:
                    parts: 1
```

## Predicate

Predicate 由 `RoutePredicateFactory<C>` 生成，`ShortcutConfigurable` 支持 YAML 快捷写法（`- Path=/api/**`）与完全写法（`name + args`）。YAML 里的短名由工厂类名去掉 `RoutePredicateFactory` 后缀再按连字符规则得到。

内置常用谓词：

| 谓词 | 作用 | 备注 |
| :-- | :-- | :-- |
| `Path` | 按 Ant 风格路径匹配 | 支持 `{segment}` 模板变量，可被 `StripPrefix` 后使用 |
| `Method` | 按 HTTP 方法匹配 | 如 `GET`、`POST` |
| `Host` | 按 `Host` 头匹配 | 支持 Ant 风格，如 `*.example.com` |
| `Header` / `Cookie` | 按请求头 / Cookie 匹配 | 支持正则值 |
| `Query` | 按查询参数匹配 | 可取可选参数 |
| `RemoteAddr` | 按来源 IP 网段匹配 | 代理链场景注意信任边界与 X-Forwarded-For |
| `After` / `Before` / `Between` | 按时间窗口匹配 | 灰度、限时活动常用 |
| `Weight` | 同组路由按权重分流 | 配合 `weight` 断言做金丝雀，权重由 `WeightCalculatorWebFilter` 计算、可被 Actuator 调整 |

```java
@Bean
RouteLocator orderRoutes(RouteLocatorBuilder builder) {
    return builder.routes()
        .route("orders", r -> r.path("/api/orders/**")
            .and().method(HttpMethod.GET)
            .filters(f -> f.stripPrefix(1).addRequestHeader("X-Gateway", "order"))
            .uri("lb://order-service"))
        .build();
}
```

> [!TIP]
> **路由顺序很重要**：`RoutePredicateHandlerMapping.lookupRoute` 用 `RouteLocator.getRoutes()` 的顺序逐个匹配，第一个命中即返回。静态路由放前面、带通配 `/**` 的兜底路由放后面；`Weight` 权重路由同组内按路由定义加载顺序参与计算。

## Filter

`GatewayFilter` 只作用于单条路由，`GlobalFilter` 作用于全部路由；二者都实现 `Ordered` 时按 order 排序。常用内置工厂：

| 类别 | 过滤器 | 作用 |
| :-- | :-- | :-- |
| 路径 / URI | `StripPrefix`、`PrefixPath`、`RewritePath`、`SetPath`、`SetRequestUri` | 改写下游路径或 URI |
| 请求头 | `AddRequestHeader`、`SetRequestHeader`、`RemoveRequestHeader`、`MapRequestHeader` | 注入下游需要的头 |
| 响应头 | `AddResponseHeader`、`SetResponseHeader`、`RemoveResponseHeader`、`DedupeResponseHeader`、`SecureHeaders` | 处理响应头与跨域重复头 |
| 请求体 | `CacheRequestBody`、`RequestSize`、`RequestHeaderSize` | 缓存/限制请求体与请求头大小 |
| 弹性 | `Retry`、`CircuitBreaker`、`FallbackHeaders` | 重试、Resilience4j 熔断与降级 |
| 限流 | `RequestRateLimiter` | 基于 Redis + Lua 的令牌桶（默认实现） |
| 其他 | `RedirectTo`、`SetStatus`、`PreserveHostHeader`、`SaveSession` | 重定向、固定状态码、保留 Host、会话保持 |

自定义过滤器时：

```java
@Component
class TraceHeaderFilter implements GlobalFilter, Ordered {

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        ServerHttpRequest request = exchange.getRequest().mutate()
                .header("X-Request-Source", "gateway")
                .build();
        return chain.filter(exchange.mutate().request(request).build());
    }

    @Override
    public int getOrder() {
        return Ordered.HIGHEST_PRECEDENCE + 100;
    }
}
```

不要阻塞事件循环：过滤器里访问 Redis、数据库或发同步 HTTP 时必须走 Reactor / 异步客户端，或包到 `boundedElastic` 调度器；在 Netty 事件线程里 `sleep`、同步 JDBC 会拖垮整个网关。

<div style="text-align: center;">

![Spring Cloud Gateway 5.1.1 路由模型与过滤器分工](img/cloud-gateway-route-model.svg)

</div>

<p style="text-align: center;">图 2. Spring Cloud Gateway 5.1.1 路由模型与过滤器分工：谓词、路由级 Filter、GlobalFilter、URI 与三种路由来源。</p>

## RequestRateLimiter

`RequestRateLimiter` 是内置限流 GatewayFilter，默认实现是 `RedisRateLimiter`（Redis + Lua 令牌桶），需要 `spring-boot-starter-data-redis-reactive`：

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: rate_limited
              uri: http://downstream
              filters:
                - name: RequestRateLimiter
                  args:
                    redis-rate-limiter.replenishRate: 10
                    redis-rate-limiter.burstCapacity: 20
                    redis-rate-limiter.requestedTokens: 1
                    key-resolver: "#{@userKeyResolver}"
```

- `replenishRate`：每秒补充令牌数；`burstCapacity`：桶容量，即允许的瞬时突发；`requestedTokens` 默认 1。
- `key-resolver` 引用容器里的 `KeyResolver` bean，决定按用户、IP 还是 API 维度限流；**空 key 默认拒绝**（`deny-empty-key=true`，返回 403），需要先确认 resolver 不会返回空。
- 响应默认带 `X-RateLimit-Remaining`、`X-RateLimit-Replenish-Rate`、`X-RateLimit-Burst-Capacity`、`X-RateLimit-Requested-Tokens` 头；`include-headers=false` 可关闭。
- 超过令牌数默认返回 `429 TOO_MANY_REQUESTS`；`throw-on-limit=true` 改为抛异常交给后续处理。
- Redis 是限流状态存储，Redis 不可用时限流会失败；`burstCapacity` 设为 0 可用于紧急拒绝全部流量，但会波及同 key 的所有请求，应配合灰度开关。

## When to Use a Gateway

- **适合**：统一南北向入口、按路径/头/权重路由、集中鉴权、限流与灰度、需要动态路由（Nacos/Consul/Kubernetes 服务发现）的 Spring Cloud 体系。
- **不适合**：东西向服务网格治理（交给 Istio/Linkerd 或 RPC 治理）、超大规模七层流量（Envoy/Nginx/Higress 等专用网关更稳）、需要严格 L4 转发或非 HTTP 协议。
- **与 Higress/Nginx 的边界**：Spring Cloud Gateway 的理解成本低、与 Spring Security/Resilience4j 集成直接，适合业务应用自带的 API 网关；边缘入口、多租户与可观测统一通常交给 [Higress](/docs/CS/Framework/Higress/Higress.md) 或 Nginx，内部再按需路由。

## Common Pitfalls

1. **仍在用 `spring.cloud.gateway.routes`**：5.x 必须加 `server.webflux` 或 `server.webmvc`，写旧前缀不会报错，表现是“路由不生效、全部 404”。
2. **同时引入两个 flavor starter**：WebFlux 与 WebMVC 只能选一个；一个应用两种都引，自动配置条件与 Servlet 容器类型会冲突。
3. **`lb://` 没有实例**：`ReactiveLoadBalancerClientFilter` 找不到实例返回 503；检查服务发现是否注册、LoadBalancer 依赖与 `discovery.locator` 是否开启。
4. **在过滤器里阻塞**：Netty 事件循环线程被同步 IO 卡住，表现为全站延迟上升、健康检查超时；必须全程异步。
5. **通配路由顺序错误**：`/**` 路由排在前面会吞掉后面所有精确路由；按“精确 → 前缀 → 兜底”排序。
6. **限流 key 返回空**：`denyEmptyKey` 默认 true，直接 403 而不是放行；先修 `KeyResolver`。
7. **`Retry` 与幂等性**：对非幂等 POST 做重试可能重复下单；只对 GET 或业务幂等接口配重试，并限制 `retries` 与 `statuses`。
8. **把 `/actuator/gateway` 暴露公网**：可读取路由定义，部分端点可修改路由；只在内网访问。

## Links

- [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md)
- [Spring Cloud LoadBalancer](/docs/CS/Framework/Spring_Cloud/LoadBalancer.md)
- [Spring Cloud Resilience4j](/docs/CS/Framework/Spring_Cloud/Resilience4j.md)
- [Spring WebFlux](/docs/CS/Framework/Spring/webflux.md)
- [Spring MVC](/docs/CS/Framework/Spring/MVC.md)
- [Higress](/docs/CS/Framework/Higress/Higress.md)

## References

1. [Spring Cloud Gateway Reference](https://docs.spring.io/spring-cloud-gateway/reference/)
2. [Spring Cloud Gateway Server WebFlux](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux.html)
3. [Spring Cloud Gateway Server WebMVC](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webmvc.html)
4. [Spring Cloud Gateway（GitHub）](https://github.com/spring-cloud/spring-cloud-gateway)