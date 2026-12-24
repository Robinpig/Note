## Introduction

Spring Framework **7.0** 把通用韧性能力收进了核心：`spring-core` 提供编程式重试 API（`org.springframework.core.retry`），`spring-context` 提供声明式注解（`org.springframework.resilience.annotation` 下的 `@Retryable`、`@ConcurrencyLimit` 与 `@EnableResilientMethods`）。在此之前，Spring 栈里的重试大多依赖独立的 **Spring Retry** 项目；7.x 一代的 AMQP 4、Kafka 4、Integration 7 已统一迁移到这套 Core Retry（映射见下文 [Migration from Spring Retry](#migration-from-spring-retry)），Spring Retry 不再是默认依赖。

> [!NOTE]
> **版本基线：Spring Framework 7.1.1（`org.springframework.core.retry`）/ Boot 4.2.1**（2026-12-24 核对）。本页按 7.x Core Retry API 整理。


这套 API 只解决两件事：**在进程内对一次方法调用 / 代码块按策略重试**，以及**限制同一时刻进入某方法的并发数**。它不是分布式重试框架，也没有调度、持久化与跨节点去重能力；生产上的幂等、死信与补偿仍需业务自己兜底。

<div style="text-align: center;">

![Retry 重试决策流程](img/retry-flow.svg)

</div>

<p style="text-align: center;">图 1. 一次调用的重试决策：声明式 @Retryable 与编程式 RetryTemplate 共用 RetryPolicy，失败后经异常匹配、次数、超时与退避判定，满足则回到目标方法，否则抛出最终异常。</p>

## Core Building Blocks

| 类型 | 包 | 作用 |
| :-- | :-- | :-- |
| `RetryTemplate` | `org.springframework.core.retry` | 编程式重试入口：按 `RetryPolicy` 反复执行 `Retryable` 回调 |
| `Retryable<T>` | `org.springframework.core.retry` | 回调接口：`T execute() throws Exception`，另有 `getName()` 供日志/异常消息展示 |
| `RetryPolicy` / `DefaultRetryPolicy` | `org.springframework.core.retry` | 重试策略：可重试异常、最大重试次数、退避时间、抖动、超时 |
| `RetryPolicy.Builder` | `org.springframework.core.retry` | 链式构造策略：`includes` / `excludes` / `predicate` / `maxRetries` / `delay` / `jitter` / `multiplier` / `maxDelay` / `timeout` / `backOff` |
| `RetryState` | `org.springframework.core.retry` | 一次重试过程的状态（重试次数等），传给监听器 |
| `RetryListener` / `CompositeRetryListener` | `org.springframework.core.retry` / `.support` | 监听每次尝试、重试、耗尽、超时与中断 |
| `RetryException` | `org.springframework.core.retry` | `execute` 路径耗尽/中断时抛出的受检异常，暴露 `getExceptions()`、`getLastException()`、`getRetryCount()` |
| `@Retryable` | `org.springframework.resilience.annotation` | 方法级或类型级声明式重试，由 AOP 代理拦截 |
| `@ConcurrencyLimit` | `org.springframework.resilience.annotation` | 方法级或类型级并发上限；策略 `BLOCK`（默认）或 `REJECT` |
| `@EnableResilientMethods` | `org.springframework.resilience.annotation` | 在 `@Configuration` 上开启上述两个注解的后处理 |
| `MethodRetryEvent` | `org.springframework.resilience.retry` | 每次目标方法抛异常时发布的事件，可用于记录全部失败原因 |

退避实现已统一到 `org.springframework.util.backoff`：`BackOff` / `BackOffExecution`、`FixedBackOff`、`ExponentialBackOff`。自定义退避时实现 `BackOff` 并交给 `RetryPolicy.Builder#backOff`（或注解的 `delay`/`jitter`/`multiplier`/`maxDelay` 属性）。

## RetryPolicy Semantics

先记住默认值和语义，面试与排障都从这里出发：

- **默认策略** `RetryPolicy.withDefaults()`：对任意 `Throwable` 重试，`maxRetries = 3`，每次重试延迟 **1 秒**。
- **`maxRetries` 是「重试次数」不是「总尝试次数」**：`total attempts = 1 次初始调用 + maxRetries 次重试`。`maxRetries = 4` 最多执行 5 次。
- **异常匹配**：`includes` / `excludes` 会同时匹配抛出的异常及其嵌套 cause；`predicate` 在 `includes` / `excludes` 判定之后追加（例如根据异常消息过滤）。
- **退避参数**：`delay` 初始延迟、`jitter` 随机抖动、`multiplier` 指数倍数、`maxDelay` 单次延迟上限、`timeout` 整个重试过程的超时。按文档说明，`delay = 0` 且 `jitter > 0` 时延迟不会随 `multiplier` 增长，直接在 `[0, min(jitter, maxDelay)]` 内取随机值。

```java
RetryPolicy policy = RetryPolicy.builder()
        .includes(MessageDeliveryException.class)
        .excludes(InvalidDestinationException.class)
        .maxRetries(4)
        .delay(Duration.ofMillis(100))
        .jitter(Duration.ofMillis(10))
        .multiplier(2)
        .maxDelay(Duration.ofSeconds(1))
        .timeout(Duration.ofSeconds(5))
        .build();
```

只需要改重试次数时用工厂方法：`RetryPolicy.withMaxRetries(4)`。

## Programmatic Retry with RetryTemplate

`RetryTemplate` 非常轻量，可以按调用创建，也可以在配置里做成单例 Bean。它有两组入口，区别只在「重试耗尽后抛出什么」与「能不能拿到完整重试现场」：

| 入口 | 耗尽时的行为 | 适用场景 |
| :-- | :-- | :-- |
| `invoke(Retryable)` / `invoke(Supplier)` | 传播**最后一次原始异常**，与 `@Retryable` 的语义一致 | 业务代码只想感知原异常 |
| `execute(Retryable)` | 抛出受检的 `RetryException`，携带全部尝试的异常与重试次数 | 需要记录每次失败原因、统计重试次数 |

```java
var retryTemplate = new RetryTemplate(RetryPolicy.withMaxRetries(4));

// 1) invoke：失败时直接把最后一次 MessageDeliveryException 抛给调用方
try {
    retryTemplate.invoke(() -> jmsClient.destination("notifications").send(event));
} catch (MessageDeliveryException ex) {
    // 处理最终失败
}

// 2) execute：拿 RetryException 看完整现场
try {
    String result = retryTemplate.execute(() -> {
        jmsClient.destination("notifications").send(event);
        return "sent";
    });
} catch (RetryException ex) {
    log.warn("retry exhausted, retries={}, last={}",
            ex.getRetryCount(), ex.getLastException());
    ex.getExceptions().forEach(e -> log.debug("attempt failed", e));
}
```

需要观测每次重试时注册 `RetryListener`，可以覆盖 `beforeRetry`、`onRetryableExecution`、`onRetrySuccess`、`onRetryFailure`、`onRetryPolicyExhaustion`、`onRetryPolicyInterruption`、`onRetryPolicyTimeout`；多个监听器用 `CompositeRetryListener` 组合。

```java
retryTemplate.setRetryListener(new RetryListener() {
    @Override
    public void beforeRetry(RetryPolicy policy, Retryable<?> retryable, RetryState state) {
        log.info("retry {}, operation={}", state.getRetryCount(), retryable.getName());
    }
});
```

## Declarative Retry with @Retryable

在配置类上开启：

```java
@Configuration
@EnableResilientMethods
public class ResilienceConfig {
}
```

也可以单独注册 `RetryAnnotationBeanPostProcessor`（或 `ConcurrencyLimitBeanPostProcessor`）只启用其中一种注解。声明式重试依赖 Spring AOP 代理，规则与 `@Transactional` 一样：**同类自调用、`private` / `final` 方法拦不住**。

```java
@Service
public class NotificationService {

    @Retryable(
            includes = MessageDeliveryException.class,
            excludes = InvalidDestinationException.class,
            maxRetries = 4,
            delay = 100,
            jitter = 10,
            multiplier = 2,
            maxDelay = 1000)
    public void send(Notification notification) {
        jmsClient.destination("notifications").send(notification);
    }
}
```

`@Retryable` 的属性与 `RetryPolicy.Builder` 基本一一对应：

| 属性 | 说明 |
| :-- | :-- |
| `value` / `includes` / `excludes` | 可重试异常；`includes` 与 `excludes` 同时匹配异常及其嵌套 cause |
| `predicate` | `MethodRetryPredicate`，在 include/exclude 之后执行，可按 `Method` 与 `Throwable` 细化 |
| `maxRetries` / `maxRetriesString` | 最大重试次数（默认 3）；`*String` 变体支持属性占位符与 SpEL |
| `delay` / `delayString` | 初始延迟（默认 1000 ms），带 `*String` 变体 |
| `jitter` / `jitterString` | 随机抖动 |
| `multiplier` / `multiplierString` | 指数退避倍数 |
| `maxDelay` / `maxDelayString` | 单次延迟上限 |
| `timeout` / `timeoutString` / `timeUnit` | 整个重试过程的超时；`timeUnit` 默认 `MILLISECONDS` |

几个行为要点：

- **耗尽后抛最后一个原始异常**：调用方看到的仍是原异常，而不是包装异常；但每次异常都会发布 `MethodRetryEvent`，需要排查全部失败原因时可以监听它。
- **支持响应式返回类型**：方法返回 `Mono` / `Flux` 时，注解会把 Reactor 的 retry 能力装饰到流水线上，而不是阻塞式地重执行调用。
- **类型级声明**：`@Retryable` 也可以加在类上，作用于该类继承体系中被代理调用的所有方法；局部需要不同策略时在方法上覆盖。
- **排序**：声明式重试的拦截器顺序会与 `@Transactional`、`@Cacheable`、`@Async` 产生的代理叠加，见下文。

## @ConcurrencyLimit

`@ConcurrencyLimit` 与重试同批引入，用于限制目标方法同时执行的线程数，适合虚拟线程下没有线程池上限时保护连接池、下游资源或临界区：

```java
@ConcurrencyLimit(10)
public void send(Notification notification) { ... }

@ConcurrencyLimit(1)                 // 等价于对目标 Bean 实例加锁
public void switchActiveRegion() { ... }

@ConcurrencyLimit(limitString = "${order.max-concurrency:8}", policy = ThrottlePolicy.REJECT)
public Order loadOrder(String id) { ... }
```

- 默认 `policy = BLOCK`，超出的线程排队等待；`REJECT` 直接抛 `InvocationRejectedException`。
- 属性：`value` / `limit` / `limitString`（`limitString` 支持占位符与 SpEL）、`policy`。
- 同样是代理拦截，自调用不生效；它与 `@Retryable` 共用 `@EnableResilientMethods`。

## Combining with Other Proxy-Based Features

多个代理注解叠加时，谁在外、谁在内决定了事务边界与缓存行为：

| 组合 | 实际顺序（外 → 内） | 影响 |
| :-- | :-- | :-- |
| `@Retryable` + `@Transactional` | Retry → Transaction → 目标方法 | **每次重试都是一个新事务**；目标方法抛异常回滚后，由重试拦截器决定是否再来一次。适合死锁、瞬态锁冲突等 `TransientDataAccessException` |
| `@Retryable` + `@Cacheable` | Retry → Cache → 目标方法 | 每次重试都先查缓存；若期间缓存被其他线程填上，后续重试直接命中缓存，不再调用目标方法 |
| `@Retryable` + `@Async` | Async → Retry → 目标方法 | 提交到线程池一次，所有重试在同一异步线程执行；调用线程不会被重试延迟阻塞 |

两个特别注意：

- **`@Retryable` + `@Transactional` 不要无脑重试所有异常**：事务已提交但响应丢失时会抛 `TransactionSystemException`，若把它也纳入重试，已提交的操作可能被执行两次。建议把范围收窄到 `TransientDataAccessException` / `DataAccessException`，并排除 `TransactionException`（尤其是 `TransactionSystemException`）。
- **`@Async` 的顺序可以通过 `@EnableResilientMethods(order = ...)` 与 `@EnableAsync(order = ...)` 调整**，但事务与缓存的 Advisor 由 `InfrastructureAdvisorAutoProxyCreator` 统一注册，重试始终在它们外层，改 `order` 不会让重试跑进事务或缓存内部。

## Migration from Spring Retry

Spring 栈 7.x / Boot 4 相关的组件从 `spring-retry` 迁到 Core Retry 时，主要改 import 与少量模型：

| 迁移前（Spring Retry） | 迁移后（Spring Framework 7） |
| :-- | :-- |
| `org.springframework.retry.support.RetryTemplate` | `org.springframework.core.retry.RetryTemplate` |
| `org.springframework.retry.RetryPolicy` | `org.springframework.core.retry.RetryPolicy` |
| `org.springframework.retry.backoff.BackOffPolicy` | `org.springframework.util.backoff.BackOff` |
| `org.springframework.retry.RecoveryCallback` | Core 没有对应抽象：用 `try/catch` 包住 `RetryTemplate#execute` / `invoke` 的最终异常；Spring Integration 在自己的 DSL 里保留了 `RecoveryCallback` |
| `org.springframework.retry.annotation.Retryable` / `@EnableRetry` / `@Backoff` | `org.springframework.resilience.annotation.Retryable` / `@EnableResilientMethods`，退避参数直接写在 `@Retryable` 属性上 |
| `org.springframework.retry.RetryListener` | `org.springframework.core.retry.RetryListener`（回调方法签名不同，需重写） |

Spring AMQP 4、Spring Kafka 4、Spring Integration 7 等已经把内部重试与错误处理的退避实现切到 `org.springframework.util.backoff`；自定义拦截器、错误处理器时按上表改 import，不要混用两套 `RetryTemplate`。

## Common Pitfalls

| 陷阱 | 现象 | 处理 |
| :-- | :-- | :-- |
| **同类自调用** | 方法上明明有 `@Retryable`，却没重试 | 走代理调用：拆到另一个 Bean、注入自身代理，或用 `RetryTemplate` 编程式重试 |
| **忘记开启注解处理** | 只有 `@Retryable`，没有任何重试发生 | 配置类加 `@EnableResilientMethods`，或注册 `RetryAnnotationBeanPostProcessor` |
| **把 `maxRetries` 当总次数** | 以为 `maxRetries = 3` 只会调用 3 次，实际最多 4 次 | 记住 `1 + maxRetries`；需要严格调用次数时按总次数减一配置 |
| **默认策略重试所有异常** | 参数校验失败、业务规则拒绝也被反复重试，放大延迟 | 显式 `includes` 瞬态异常（超时、连接失败、死锁），`excludes` 不可恢复异常 |
| **重试非幂等写操作** | 下游其实已成功但响应超时，重试导致重复下单 / 重复扣款 | 业务键幂等：唯一约束、幂等表、去重 token；无法幂等就不要自动重试写请求 |
| **`@Retryable` 与 `@Transactional` 叠加后整笔重复提交** | 事务提交成功但返回异常，重试又执行一遍 | 只重试 `TransientDataAccessException` 等可安全重试的异常，排除 `TransactionSystemException` |
| **在事务方法里捕获异常后继续重试** | 事务已被标成 rollback-only，后续重试全在一笔坏事务里 | 让异常穿透事务代理，由外层的 `@Retryable` 开新事务；或编程式用独立事务模板 |
| **响应式方法里阻塞等待** | `Mono` / `Flux` 方法里用 `block()` 或 `Thread.sleep` 做重试 | 让 `@Retryable` 装饰 Reactor 流水线，或用 `Retry.backoff(...)` 操作符 |
| **自定义 `BackOff` 混用两套包** | 编译通过但策略不生效 / 类型不匹配 | 统一用 `org.springframework.util.backoff.BackOff`，不要引入 `spring-retry` 的 `BackOffPolicy` |
| **`@ConcurrencyLimit` 只保护单机** | 集群多实例下总并发仍是 N × 实例数，且没有分布式排队 | 单机限流用它；集群配额交给网关 / 分布式信号量或消息队列消费并发控制 |

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [AOP](/docs/CS/Framework/Spring/AOP.md)
- [Transaction](/docs/CS/Framework/Spring/Transaction.md)
- [AMQP](/docs/CS/Framework/Spring/AMQP.md)
- [Kafka](/docs/CS/Framework/Spring/Kafka.md)
- [Integration](/docs/CS/Framework/Spring/Integration.md)
- [Environment](/docs/CS/Framework/Spring/Environment.md)

## References

- [Spring Framework Reference - Resilience Features](https://docs.spring.io/spring-framework/reference/7.0/core/resilience.html)
- [Spring Blog - Core Spring Resilience Features: @ConcurrencyLimit, @Retryable, and RetryTemplate](https://spring.io/blog/2025/09/09/core-spring-resilience-features/)
- [Spring Framework 7.0 Javadoc - org.springframework.core.retry](https://docs.spring.io/spring-framework/docs/7.0.x/javadoc-api/org/springframework/core/retry/package-summary.html)
- [Spring Framework 7.0 Javadoc - org.springframework.resilience.annotation](https://docs.spring.io/spring-framework/docs/7.0.x/javadoc-api/org/springframework/resilience/annotation/package-summary.html)
- [Spring Framework 7.0 Release Notes](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.0-Release-Notes)
