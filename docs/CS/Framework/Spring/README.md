## Introduction

本目录是 **Spring Framework 7.x / Boot 4** 的专题索引。Spring 的主线是 [Spring](/docs/CS/Framework/Spring/Spring.md)（IoC 容器、AOP、事务），并向外延伸到配置与环境（Environment）、数据访问（Data / JPA）、Web（MVC / WebFlux / RestClient）、消息与集成（JMS / AMQP / Kafka / Integration）、安全（Security / OAuth）、以及测试与 AOT 等横切关注点。相关组件见 [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md) 与 [Spring Cloud](/docs/CS/Framework/Spring_Cloud/README.md)。

> [!NOTE]
> 版本基线以 [Spring](/docs/CS/Framework/Spring/Spring.md) 顶部的版本表为准（Framework 7.1.1 / Boot 4.2.1 / Security 7.2.1 / Data 2026.1.1，2026-12-23 核对）。starter 改名（`web`→`webmvc` 等）、`javax`→`jakarta`、配置根变化等破坏性变更均已在各篇标注。

<div style="text-align: center;">

![Spring 生态专题索引](img/spring-index-map.svg)

</div>

<p style="text-align: center;">图 1. Spring 生态专题索引：从 Core Container 出发，按数据、Web、集成、安全与进阶五条线查阅。</p>

## Core Container (Core)

Spring 的地基。围绕 Bean 的生命周期与容器扩展机制展开。

- [IoC](/docs/CS/Framework/Spring/IoC.md)：容器与 Bean 生命周期、`BeanFactory` / `ApplicationContext`、依赖注入与自动装配。
- [AOP](/docs/CS/Framework/Spring/AOP.md)：代理机制（`JDK` 动态代理 vs CGLIB）、切面表达式、拦截器链。
- [SPI](/docs/CS/Framework/Spring/SPI.md)：`Java SPI` 的 Spring 实现（`spring.factories` / `aot.factories`）、扩展点注册。
- [Environment](/docs/CS/Framework/Spring/Environment.md)：`Environment` / `PropertySource` / Profile、占位符与 `@Value`、`ConversionService` / `DataBinder`、`MessageSource` 国际化。
- [Resource](/docs/CS/Framework/Spring/Resource.md)：资源抽象与加载（`ResourceLoader`、`classpath*:`、`ResourceEditor`）。
- [SpEL](/docs/CS/Framework/Spring/SpEL.md)：表达式语言，配置绑定与运行时计算的基础。
- [Exception](/docs/CS/Framework/Spring/Exception.md)：异常体系与错误处理。
- [Retry](/docs/CS/Framework/Spring/Retry.md)：Framework 7.0 内建重试（`RetryTemplate`、`@Retryable`、`@ConcurrencyLimit`），替代 Spring Retry。

## Data Access

- [Data](/docs/CS/Framework/Spring/Data.md)：`JdbcTemplate` / JdbcClient、事务集成、R2DBC。
- [JPA](/docs/CS/Framework/Spring/JPA.md)：JPA 与 Hibernate 集成、实体映射、懒加载与会话语义。
- [Transaction](/docs/CS/Framework/Spring/Transaction.md)：声明式与编程式事务、传播行为、`@Transactional` 失效场景。
- [Cache](/docs/CS/Framework/Spring/Cache.md)：缓存抽象（`@Cacheable`）、CacheManager、自定义缓存接入。

## Web and Reactive

- [MVC](/docs/CS/Framework/Spring/MVC.md)：Spring MVC 请求处理链路、DispatcherServlet、参数解析。
- [webflux](/docs/CS/Framework/Spring/webflux.md)：WebFlux 响应式 Web 栈，与虚拟线程（`spring.threads.virtual.enabled`）取舍。
- [Reactive](/docs/CS/Framework/Spring/Reactive.md)：Project Reactor 基础与操作符、响应式上下文（用 Reactor `Context` 而非 ThreadLocal）。
- [RestClient](/docs/CS/Framework/Spring/RestClient.md)：同步 HTTP 客户端（`RestTemplate` 的现代替代）。
- [WebSocket](/docs/CS/Framework/Spring/WebSocket.md)：WebSocket 与消息通信。

## Integration and Messaging

- [AMQP](/docs/CS/Framework/Spring/AMQP.md)：Spring AMQP（RabbitMQ）。
- [JMS](/docs/CS/Framework/Spring/JMS.md)：spring-jms（Jakarta Messaging），`JmsTemplate` / `JmsClient`、`@JmsListener`、监听容器与本地 / XA 事务。
- [Kafka](/docs/CS/Framework/Spring/Kafka.md)：Spring for Apache Kafka，消费语义与 `AckMode`（默认 `BATCH` 是 at-least-once，精准控须 `MANUAL_IMMEDIATE`）。
- [Integration](/docs/CS/Framework/Spring/Integration.md)：Spring Integration 消息编排。
- [Batch](/docs/CS/Framework/Spring/Batch.md)：批处理（Boot 4 默认改内存，谨慎）。
- [Task](/docs/CS/Framework/Spring/Task.md)：异步任务与调度、`@Async`。
- [Event](/docs/CS/Framework/Spring/Event.md)：应用事件（`@TransactionalEventListener` 的 `fallbackExecution` 默认 false 易丢事件）。

## Security and Cross-Cutting

- [Security](/docs/CS/Framework/Spring/Security.md)：Spring Security 7（过滤器链、方法安全、配置新范式；SAS 已并入 7.0）。
- [OAuth](/docs/CS/Framework/Spring/OAuth.md)：OAuth2 / OIDC 客户端与服务端（`spring.security.oauth2.*`）。
- [Session](/docs/CS/Framework/Spring/Session.md)：会话管理（Redis / JDBC Session）。
- [Validation](/docs/CS/Framework/Spring/Validation.md)：Bean Validation。

## Testing and Advanced Topics

- [Test](/docs/CS/Framework/Spring/Test.md)：测试支持（`@MockitoBean` 取代 `@MockBean`；测试依赖按技术拆分，如 `spring-boot-starter-webmvc-test` / `spring-boot-starter-webflux-test`）。
- [AOT](/docs/CS/Framework/Spring/AOT.md)：Ahead-of-Time 编译（经 `aot.factories`），配合 GraalVM native。
- [Modulith](/docs/CS/Framework/Spring/Modulith.md)：模块化单体（Modulith 2.0）。
- [OpenAPI](/docs/CS/Framework/Spring/OpenAPI.md)：springdoc-openapi 3.x。
- [Migration](/docs/CS/Framework/Spring/Migration.md)：框架迁移与版本升级注意事项。
- [AI](/docs/CS/Framework/Spring/AI.md)：Spring AI 集成（1.x 时代概览）；2.1 源码级机制见 [Spring AI 深挖](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md)。

## Baseline Audit

> 盘点日期 2026-12-25；版本口径沿用 [Spring](/docs/CS/Framework/Spring/Spring.md) 顶部版本表（2026-12-23 按 Maven Central 与 BOM 核对）。下面只区分「是否按当前基线重核」，不把补过 SVG 等同于重核过源码。

- **Spring**：枢纽与各专题页已按当前基线核对；2026-12-24 完成 `AI`、`AMQP`、`Batch`、`Data`、`Integration`、`Kafka`、`Migration`、`Modulith`、`Session` 的当前版本增量核对，并为 `AOP`、`Environment`、`JMS`、`MVC`、`OAuth`、`OpenAPI`、`Reactive`、`Retry`、`Security`、`Transaction`、`webflux` 补齐统一页头基线声明。
- **Spring Boot**：枢纽与 `Start`、`Test`、`actuator`、`cache`、`tracing` 已按 Boot 4.2.1 源码复核。
- **Spring Cloud**：枢纽、`Feign.md`、Feign 四册（5.1.1 + Feign 13.17）、2026-12-24 按 5.1.1 重写的 `Config`、`Consul`、`gateway`、`LoadBalancer`、`Stream` 与按 CircuitBreaker 5.1.0 / Resilience4j 2.4.0 重写的 `Resilience4j`，以及 2026-12-25 完成归档/独立线核对并配图的 `Hystrix`、`Ribbon`、`Sleuth`、`Zuul` 与 `Alibaba` 均已核对；2026-12-25 新增 `Commons`、`Function`、`Kubernetes` 三篇，按 5.1.1 源码核对并配手绘 SVG。
- **统一基线声明**：7.x 页面已补齐页头声明（`OpenAPI` 标注为第三方 `springdoc-openapi 3.x`，其余为 Framework 7.1.1 / Boot 4.2.1 / Security 7.2.1）。
- **归档/独立线**：`Hystrix`（1.5.18）、`Ribbon`（2.3.0 / Spring Cloud Netflix 2.2.x）、`Sleuth`（3.1.x）、`Zuul`（Zuul 1.x / Spring Cloud Netflix 2.2.x）是已退出或停止维护的遗留栈，按各自参考基线核对，不是 2026.0.1 的依赖实现；`Alibaba` 按最新 SCA 2025.1.0.0 核对，并标明其与 Cloud 2026.0.1 / Boot 4.2.1 的版本错位。
- **待重核**：无。

### Pending Pages

- 无。Spring Cloud 遗留页面已在 2026-12-25 完成归档/独立线核对并补充手绘 SVG；其中 `Hystrix`、`Ribbon`、`Sleuth`、`Zuul` 明确标注为归档参考，`Alibaba` 明确标注 SCA 版本滞后。

### Replaced Diagrams

- 原 `README` 的 dot 索引图已替换为 `img/spring-index-map.svg`。
- 原 `Security` 的旧默认过滤链 dot 图已替换为 `img/security-filter-chain.svg`，并同步为 7.x 的 `SecurityContextHolderFilter` / `AuthorizationFilter` 口径。
- 原 `Feign` 的 dot 架构图已替换为 `Feign/img/feign-architecture.svg`。
- `AI` 页由 1.x 旧稿重写为 Spring AI 2.1 枢纽，移除外部 1.x 图示，改为 `img/ai-2x-request-pipeline.svg`。
- Spring Cloud 遗留/独立线页面均配齐手绘 SVG：`Hystrix`、`Ribbon`、`Sleuth`、`Zuul` 分别使用 `cloud-hystrix-pipeline`、`cloud-ribbon-architecture`、`cloud-sleuth-instrumentation`、`cloud-zuul-filter-chain`，`Alibaba` 使用 `cloud-alibaba-component-map`、`cloud-alibaba-starter-assembly`、`cloud-alibaba-nacos-config-flow`、`cloud-alibaba-sentinel-instrumentation`、`cloud-alibaba-seata-xid-flow`；`Ribbon` 旧的 `ILoadBalancer.png` / `IRule.png` 已删除，改由 `cloud-ribbon-architecture.svg` 承载。
- Spring Cloud 专题补齐手绘 SVG：`cloud-config-request-flow`、`cloud-config-refresh-flow`、`cloud-consul-registration`、`cloud-consul-config-flow`、`cloud-gateway-request-flow`、`cloud-gateway-route-model`、`cloud-loadbalancer-chain`、`cloud-loadbalancer-decision`、`cloud-resilience4j-state`、`cloud-resilience4j-order`、`cloud-stream-binding-flow`、`cloud-stream-reliability`。
- 2026-12-25 新增专题配图：`cloud-commons-abstractions.svg`、`cloud-function-catalog.svg`、`cloud-kubernetes-runtime.svg`；Feign 四册分别补 `feign-contract-pipeline.svg`、`feign-proxy-generation.svg`、`feign-invocation-chain.svg`、`feign-springcloud-integration.svg`。
- Spring Boot 专题补齐手绘 SVG：`boot-startup-flow`、`boot-startup-events`、`boot-test-slices`、`boot-test-context-cache`、`boot-actuator-access`、`boot-actuator-endpoints`、`boot-cache-autoconfig`、`boot-cache-provider-order`、`boot-tracing-pipeline`、`boot-tracing-config`。

## Links

- [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md)
- [MyBatis（常用持久层替代）](/docs/CS/Framework/MyBatis/README.md)
- [Hibernate（JPA 实现）](/docs/CS/Framework/Hibernate/Hibernate.md)
- [Framework 总索引](/docs/CS/Framework/README.md)

## References

1. [Spring Framework Reference](https://docs.spring.io/spring-framework/reference/)
2. [Spring Boot Reference](https://docs.spring.io/spring-boot/index.html)
3. [Spring for Apache Kafka](https://docs.spring.io/spring-kafka/reference/)



