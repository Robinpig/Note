## Introduction

[Resilience4j](https://resilience4j.readme.io/) 是轻量级容错库，设计上受 [Netflix Hystrix](/docs/CS/Framework/Spring_Cloud/Hystrix.md) 启发，但面向函数式风格、无外部依赖、可组合。Hystrix 已停止开发且强依赖 Archaius 与继承式 `HystrixCommand`；Resilience4j 则是一组独立模块，用**高阶函数（装饰器）**包装任意函数式接口、lambda 或方法引用，按需叠加熔断、限流、重试、隔离、缓存、限时，也天然适配 Reactor。

> **源码基线：Spring Cloud 2026.0.1（Paddington）→ Spring Cloud CircuitBreaker 5.1.0（`spring-cloud-circuitbreaker-resilience4j`），内含 Resilience4j 2.4.0、`resilience4j-spring-boot4` 2.4.0；对应 Spring Boot 4.2.1、Spring Framework 7.1.1。** 本页默认值按该版本核对。

Spring Cloud 提供两类实现：

| 实现 | artifact | 说明 |
| :-- | :-- | :-- |
| Resilience4j | `spring-cloud-circuitbreaker-resilience4j` | 功能完整：熔断、限流、舱壁、重试、时限，推荐 |
| Framework Retry | `spring-cloud-circuitbreaker-framework-retry` | 直接基于 Spring Framework 7 内建 retry 的轻量 CircuitBreaker，不引入 Resilience4j 时可用 |
| Spring Retry（维护） | `spring-cloud-circuitbreaker-spring-retry` | 旧路径，随 Spring Retry 停止支持而逐步退出，新项目不选 |

## Modules

| 模块 | 作用 |
| :-- | :-- |
| `resilience4j-circuitbreaker` | 熔断器，失败率/慢调用超阈值时快速失败 |
| `resilience4j-ratelimiter` | 令牌桶限流，限制单位时间调用次数 |
| `resilience4j-retry` | 自动重试（退避、抖动、指定异常） |
| `resilience4j-bulkhead` | 舱壁隔离：信号量或固定线程池 |
| `resilience4j-timelimiter` | 超时控制 |
| `resilience4j-cache` | 结果缓存 |
| `resilience4j-reactor` / `-rxjava2` / `-rxjava3` | 装饰 `Mono` / `Flux` 等响应式类型 |
| `resilience4j-micrometer` | 指标发布 |
| `resilience4j-spring-boot4` | Spring Boot 4 自动配置、注解切面与 Actuator 端点 |

## CircuitBreaker

熔断器统计失败率与慢调用比例，在下游不健康时**快速失败**，避免请求堆积导致级联雪崩，并给下游恢复时间。三态：

- **CLOSED（关闭/正常）**：请求正常通过并持续统计。
- **OPEN（打开/熔断）**：失败率或慢调用率超阈值，直接抛 `CallNotPermittedException`，不再发请求。
- **HALF_OPEN（半开）**：OPEN 等待 `waitDurationInOpenState` 后进入，放行 `permittedNumberOfCallsInHalfOpenState` 次试探；成功回 CLOSED，仍失败则回 OPEN。

Resilience4j 2.4.0 的默认值（`CircuitBreakerConfig`）：

| 属性 | 默认值 |
| :-- | :-- |
| `slidingWindowType` | `COUNT_BASED` |
| `slidingWindowSize` | 100 |
| `minimumNumberOfCalls` | 100 |
| `failureRateThreshold` | 50% |
| `slowCallRateThreshold` | 100%（默认不因慢调用触发） |
| `slowCallDurationThreshold` | 60s |
| `waitDurationInOpenState` | 60s |
| `permittedNumberOfCallsInHalfOpenState` | 10 |
| `automaticTransitionFromOpenToHalfOpenEnabled` | `false` |

<div style="text-align: center;">

![Resilience4j 2.4.0 CircuitBreaker 状态机与统计窗口](img/cloud-resilience4j-state.svg)

</div>

<p style="text-align: center;">图 1. Resilience4j 2.4.0 CircuitBreaker 状态机与统计窗口：CLOSED / OPEN / HALF_OPEN 迁移、默认阈值与半开试探。</p>

两个容易混淆的参数：`slidingWindowSize` 是**采样空间**，`minimumNumberOfCalls` 是**开始判定所需的最小样本量**。在 COUNT_BASED 窗口下后者取两者较小值，因此**把 `minimumNumberOfCalls` 调到超过 `slidingWindowSize` 是无效的**——样本量不足前熔断器不动作，看起来像“配了不生效”。

`automaticTransitionFromOpenToHalfOpenEnabled` 默认 `false`：**要等下一个请求进来**才从 OPEN 切到 HALF_OPEN；设为 `true` 才由后台线程在计时结束后主动切换。默认 false 的表现是：下游已恢复，但没有新请求时才需要人工留意；有流量时下一个请求就会触发试探。

编程式用法（装饰一个 `Supplier`，示例用 Vavr `Try` 做降级）：

```java
CircuitBreakerRegistry registry = CircuitBreakerRegistry.ofDefaults();
CircuitBreaker cb = registry.circuitBreaker("userService");

Supplier<List<User>> supplier = CircuitBreaker
        .decorateSupplier(cb, userServiceClient::listUsers);

Supplier<List<User>> withRetry = Retry
        .decorateSupplier(Retry.ofDefaults("retry"), supplier);

Try.ofSupplier(withRetry)
   .recover(CallNotPermittedException.class, e -> List.of())
   .get();
```

### Decorators and Events

- 装饰方式：`decorateSupplier` / `decorateFunction` / `decorateCheckedRunnable`；响应式用 `transformDeferred(CircuitBreakerOperator.of(cb))`。
- 事件回调：`cb.getEventPublisher().onSuccess(...)`、`onError(...)`、`onStateTransition(...)`，可接指标与告警。
- 状态与指标经 [Micrometer](/docs/CS/log/Micrometer.md) 暴露，便于监控熔断状态与失败率。

## Annotations and Aspect Order

多个注解可以叠在同一方法上，但**叠加顺序由切面 order 决定，而不是注解书写顺序**。Spring AOP 里 **order 值越小、优先级越高、越在外层**。

Resilience4j 2.4.0 的默认值（`resilience4j-spring6`）：

| 切面 | 属性 | 默认 order |
| :-- | :-- | :-- |
| Retry | `resilience4j.retry.retryAspectOrder` | `LOWEST_PRECEDENCE - 5` |
| CircuitBreaker | `resilience4j.circuitbreaker.circuitBreakerAspectOrder` | `LOWEST_PRECEDENCE - 4` |
| RateLimiter | `resilience4j.ratelimiter.rateLimiterAspectOrder` | `LOWEST_PRECEDENCE - 3` |
| TimeLimiter | `resilience4j.timelimiter.timeLimiterAspectOrder` | `LOWEST_PRECEDENCE - 2` |
| Bulkhead | `resilience4j.bulkhead.bulkheadAspectOrder` | `LOWEST_PRECEDENCE - 1` |

于是默认嵌套关系是：

```text
Retry ( CircuitBreaker ( RateLimiter ( TimeLimiter ( Bulkhead ( method ) ) ) ) )
```

**Retry 默认在最外层，而这通常不是你想要的。** 熔断打开后 `CallNotPermittedException` 会被外层的 Retry 当普通失败来重试——每次重试都立刻被熔断拒绝，白耗完重试次数才抛异常，等于在下游已明确不可用时还对着它连打若干次。

想要的是**熔断在外、重试在内**：熔断一旦打开就直接快速失败，根本不进重试；熔断关闭时才由内层重试处理瞬时抖动。让 CircuitBreaker 的 order 值**小于** Retry：

```yaml
resilience4j:
  circuitbreaker:
    circuitBreakerAspectOrder: 1
  retry:
    retryAspectOrder: 2
```

<div style="text-align: center;">

![Resilience4j 2.4.0 注解切面默认顺序与推荐顺序](img/cloud-resilience4j-order.svg)

</div>

<p style="text-align: center;">图 2. Resilience4j 2.4.0 注解切面默认顺序与推荐顺序：默认 Retry 在外层，推荐把 CircuitBreaker 调到更小 order。</p>

> [!WARNING]
> 网上不少文章把这条写反了（“order 值越大优先级越高”），照抄会得到完全相反的嵌套。判断依据始终是 Spring 的规则：**小值优先、小值在外**。

### fallbackMethod Signature Rules

```java
@CircuitBreaker(name = "userService", fallbackMethod = "fallback")
public List<User> listUsers(String tenant) {
    return userServiceClient.listUsers(tenant);
}

// 降级方法：原参数照抄，再追加一个 Throwable 参数
private List<User> fallback(String tenant, CallNotPermittedException e) {
    return List.of();
}
```

- 返回类型必须与原方法**一致**，参数列表为原参数**追加一个异常参数**。
- 多个降级方法时按**最接近匹配**选择：抛 `NumberFormatException` 优先匹配写 `NumberFormatException` 的方法，而不是写 `Throwable` 的。
- 想给一批同返回类型方法配同一个兜底，才定义带 `Throwable` 参数的“全局”降级方法。
- **签名写错不会在启动时报错**，只在真正触发降级时抛 `NoSuchMethodException`——降级逻辑平时完全没被验证，等故障时才暴露。

### Programmatic and Factory Customization

Spring Cloud CircuitBreaker 提供 `CircuitBreakerFactory` 抽象（Resilience4j 实现为 `Resilience4JCircuitBreakerFactory`），可统一给实例加默认配置与事件监听：

```java
@Bean
Customizer<Resilience4JCircuitBreakerFactory> slowCalls() {
    return factory -> factory.configureDefault(id -> new Resilience4JConfigBuilder(id)
        .circuitBreakerConfig(CircuitBreakerConfig.custom()
            .slidingWindowType(SlidingWindowType.COUNT_BASED)
            .slidingWindowSize(20)
            .minimumNumberOfCalls(5)
            .failureRateThreshold(50)
            .slowCallRateThreshold(50)
            .slowCallDurationThreshold(Duration.ofSeconds(2))
            .build())
        .build());
}
```

`Resilience4JCircuitBreakerFactory` 的默认配置同时带 `CircuitBreakerConfig` 与 `TimeLimiterConfig`（Resilience4j 默认 1s 超时）；`spring.cloud.circuitbreaker.resilience4j.disable-time-limiter=true` 可关闭默认 TimeLimiter 包装，`disable-time-limiter-map.<id>=true` 按实例关闭。`spring.cloud.circuitbreaker.resilience4j.enabled` 与 `.blocking.enabled` 缺省均为 true；`spring.cloud.circuitbreaker.bulkhead.resilience4j.enabled` 也缺省 true，`enable-semaphore-default-bulkhead` 默认 `false`（默认用线程池舱壁）。

走 `CircuitBreakerFactory` 的好处是**换实现不改业务代码**（Resilience4j、Framework Retry 可切换），代价是 Resilience4j 特有能力用不上。已确定用 Resilience4j 且要细粒度调参时，直接用它的注解或注册表更直接。

## Other Resilience Patterns

### RateLimiter

令牌桶限流，限制某后端在刷新周期内的调用数（`limitForPeriod` / `limitRefreshPeriod` / `timeoutDuration`），超出立即拒绝或等待。Resilience4j 默认：`limitForPeriod=50`、`limitRefreshPeriod=500ns`、`timeoutDuration=5s`；不要用默认值上生产，按接口 QPS 显式配置。

### Bulkhead

把对不同下游的调用隔离，避免一个慢下游占满全部线程：

- `SemaphoreBulkhead`：信号量限制并发数，轻量、不额外开线程；`maxConcurrentCalls` 默认 25，`maxWaitDuration` 默认 0。
- `FixedThreadPoolBulkhead`：固定线程池加队列，线程级隔离；默认核心线程数为 CPU 核数，队列 100。
- `ThreadPoolBulkhead` 需要 `CompletableFuture` 或响应式适配；在启用[虚拟线程](/docs/CS/Framework/Spring/Task.md)的应用里，平台线程被慢下游耗尽的概率下降，但**限制并发本身仍有意义**——虚拟线程让“多”变廉价，不代表下游能承受无限并发。

### Retry / TimeLimiter

- `Retry`：配最大尝试次数、固定或指数退避、随机抖动，可指定重试异常；Resilience4j 默认最多 3 次尝试。
- `TimeLimiter`：配合 `CompletableFuture` 或响应式类型给下游调用设上限；默认 `timeoutDuration=1s`、`cancelRunningFuture=true`。
- 这些装饰器像洋葱一样层层包裹，组合出“限流 → 熔断 → 超时 → 重试 → 舱壁”的容错链；注意重试通常应在熔断之内，避免放大故障。

## Spring Boot Integration

Resilience4j 的 Spring Boot 4 自动配置（`resilience4j-spring-boot4`）按 `resilience4j.*` 前缀创建注册表：

```yaml
resilience4j:
  circuitbreaker:
    instances:
      userService:
        sliding-window-size: 20
        minimum-number-of-calls: 5
        failure-rate-threshold: 50
        wait-duration-in-open-state: 10s
        permitted-number-of-calls-in-half-open-state: 5
    configs:
      default:
        sliding-window-type: COUNT_BASED
```

指标与端点：

- CircuitBreaker、Retry、RateLimiter、Bulkhead、TimeLimiter 的指标自动发布，经 [Actuator](/docs/CS/Framework/Spring_Boot/actuator.md) 的 `/actuator/metrics` 查询（如 `resilience4j.circuitbreaker.state`、`resilience4j.circuitbreaker.calls`）。
- **健康端点默认不包含熔断器**：需显式 `management.health.circuitbreakers.enabled=true`（本次源码中该项没有 `matchIfMissing`）。
- 事件端点与状态查询：`/actuator/circuitbreakers`、`/actuator/circuitbreakerevents`、`/actuator/retries` 等，按需暴露并限制内网访问。

## Common Misconfigurations

| 现象 | 原因 |
| :-- | :-- |
| 熔断打开后还在不停重试 | Retry 在切面最外层（默认 order 更小），调小 CircuitBreaker 的 order |
| 熔断器迟迟不跳闸 | `minimumNumberOfCalls` 未达标，或超过窗口被截断 |
| 下游恢复后熔断器卡在 OPEN | `automaticTransitionFromOpenToHalfOpenEnabled=false`，没有新请求触发试探 |
| 降级没生效且报 `NoSuchMethodException` | `fallbackMethod` 签名不匹配，启动时无校验 |
| 注解配了但完全不生效 | 缺少 AOP 依赖，或同类内部调用未走代理 |
| 健康端点看不到熔断器 | 未设置 `management.health.circuitbreakers.enabled=true` |

最后一条是所有 Spring AOP 能力的通病：同类内方法互调绕过代理，熔断、重试、[事务](/docs/CS/Framework/Spring/Transaction.md) 都失效且无任何提示。

## Links

- [Netflix Hystrix](/docs/CS/Framework/Spring_Cloud/Hystrix.md)
- [Spring Boot Actuator](/docs/CS/Framework/Spring_Boot/actuator.md)
- [Spring Cloud Gateway](/docs/CS/Framework/Spring_Cloud/gateway.md)
- [Spring Cloud LoadBalancer](/docs/CS/Framework/Spring_Cloud/LoadBalancer.md)
- [Spring Task](/docs/CS/Framework/Spring/Task.md)
- [Spring AOP](/docs/CS/Framework/Spring/AOP.md)

## References

1. [Resilience4j Documentation](https://resilience4j.readme.io/docs/getting-started)
2. [Resilience4j CircuitBreaker](https://resilience4j.readme.io/docs/circuitbreaker)
3. [Spring Cloud Circuit Breaker](https://docs.spring.io/spring-cloud-commons/reference/spring-cloud-commons/circuitbreaker.html)
4. [Resilience4j Spring Boot 4](https://resilience4j.readme.io/docs/getting-started-2)