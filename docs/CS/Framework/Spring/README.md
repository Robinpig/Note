## Introduction

本目录是 **Spring Framework 7.x / Boot 4** 的专题索引。Spring 的主线是 [Spring](/docs/CS/Framework/Spring/Spring.md)（IoC 容器、AOP、事务），并向外延伸到配置与环境（Environment）、数据访问（JDBC / Data / JPA）、Web（MVC / WebFlux / RestClient / WebClient）、消息与集成（JMS / AMQP / Kafka / Integration）、安全（Security / OAuth）、以及测试与 AOT 等横切关注点。相关组件见 [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md) 与 [Spring Cloud](/docs/CS/Framework/Spring_Cloud/README.md)。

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

- [JDBC](/docs/CS/Framework/Spring/JDBC.md)：`JdbcTemplate` / `JdbcClient`、`NamedParameterJdbcTemplate`、连接获取与事务绑定、`SQLExceptionTranslator` 异常翻译、`DataSource` 代理与 Boot 4 JDBC 自动配置。
- [Data](/docs/CS/Framework/Spring/Data.md)：Spring Data Repository 抽象、派生查询、投影与 R2DBC；各存储模块的仓库模型。
- [JPA](/docs/CS/Framework/Spring/JPA.md)：JPA 与 Hibernate 集成、实体映射、懒加载与会话语义。
- [Transaction](/docs/CS/Framework/Spring/Transaction.md)：声明式与编程式事务、传播行为、`@Transactional` 失效场景。
- [Cache](/docs/CS/Framework/Spring/Cache.md)：缓存抽象（`@Cacheable`）、CacheManager、自定义缓存接入。

## Web and Reactive

- [MVC](/docs/CS/Framework/Spring/MVC.md)：Spring MVC 请求处理链路、DispatcherServlet、参数解析。
- [webflux](/docs/CS/Framework/Spring/webflux.md)：WebFlux 响应式 Web 栈，与虚拟线程（`spring.threads.virtual.enabled`）取舍。
- [Reactive](/docs/CS/Framework/Spring/Reactive.md)：Project Reactor 基础与操作符、响应式上下文（用 Reactor `Context` 而非 ThreadLocal）。
- [RestClient](/docs/CS/Framework/Spring/RestClient.md)：同步 HTTP 客户端（`RestTemplate` 的现代替代）。
- [WebClient](/docs/CS/Framework/Spring/WebClient.md)：响应式 HTTP 客户端，请求交换管线、过滤器链、`retrieve()` / `exchangeTo*`、流式背压与 Boot 4 自动配置。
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

- [Security](/docs/CS/Framework/Spring/Security.md)：Spring Security 7.2.1 枢纽（过滤器链、认证、授权、Web 防护、响应式、测试；SAS 已并入 7.0）。子册： [Architecture](/docs/CS/Framework/Spring/Security/Architecture.md)、[Authentication](/docs/CS/Framework/Spring/Security/Authentication.md)、[Authorization](/docs/CS/Framework/Spring/Security/Authorization.md)、[WebSecurity](/docs/CS/Framework/Spring/Security/WebSecurity.md)、[Reactive](/docs/CS/Framework/Spring/Security/Reactive.md)、[Testing](/docs/CS/Framework/Spring/Security/Testing.md)。
- [OAuth](/docs/CS/Framework/Spring/OAuth.md)：OAuth 2.0 / OIDC 总览（`spring.security.oauth2.*`）。子册： [OAuth2 Client](/docs/CS/Framework/Spring/OAuth/Client.md)、[Resource Server](/docs/CS/Framework/Spring/OAuth/ResourceServer.md)、[Authorization Server](/docs/CS/Framework/Spring/OAuth/AuthorizationServer.md)、[OIDC](/docs/CS/Framework/Spring/OAuth/Oidc.md)。
- [Session](/docs/CS/Framework/Spring/Session.md)：会话管理（4.2.0：Filter/RequestWrapper 请求生命周期、Redis 分钟桶过期与事件、JDBC Session、`SpringSessionBackedSessionRegistry` 并发控制）。
- [Validation](/docs/CS/Framework/Spring/Validation.md)：Bean Validation。

## Testing and Advanced Topics

- [Test](/docs/CS/Framework/Spring/Test.md)：测试支持（`@MockitoBean` 取代 `@MockBean`；测试依赖按技术拆分，如 `spring-boot-starter-webmvc-test` / `spring-boot-starter-webflux-test`）。
- [AOT](/docs/CS/Framework/Spring/AOT.md)：Ahead-of-Time 编译（Boot 4.2.1 `SpringApplicationAotProcessor` 捕获上下文、生成初始化器与注册类、`reachability-metadata.json` 归并规则、运行期加载分支）。
- [Modulith](/docs/CS/Framework/Spring/Modulith.md)：模块化单体（Modulith 2.2.0）——包级模块与命名接口、依赖校验、Event Publication Registry 状态机 / 完成原子性 / 重投与放弃策略、事件外发、测试与文档。
- [OpenAPI](/docs/CS/Framework/Spring/OpenAPI.md)：springdoc-openapi 3.x。
- [Migration](/docs/CS/Framework/Spring/Migration.md)：数据库 Schema 迁移（Flyway / Liquibase）与 Boot 4 集成。
- [AI](/docs/CS/Framework/Spring/AI.md)：Spring AI 集成（1.x 时代概览）；2.1 源码级机制见 [Spring AI 深挖](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md)。

## Baseline Audit

> 盘点日期 2026-12-25；版本口径沿用 [Spring](/docs/CS/Framework/Spring/Spring.md) 顶部版本表（2026-12-25 按 Maven Central 与 BOM 核对）。本篇只说明核对范围与遗留项，不记录文件总数或各目录篇数。

### Audit Scope

- **Spring**：枢纽与各专题页按 Framework 7.1.1 增量核对；2026-12-24 完成 `AI`、`AMQP`、`Batch`、`Data`、`Integration`、`Kafka`、`Migration`、`Modulith`、`Session` 的当前版本增量核对；2026-12-25 按 `spring-web` 7.1.1 与 Reactor Core 3.9.1 深化 `RestClient`（HTTP Interface 代理链路、消息转换器顺序、`StatusHandler` 优先级、Observation）与 `Reactive`（订阅时机、操作符、背压、调度器与 Context 方向），并按 `spring-tx` / `spring-jdbc` 7.1.1 深化 `Transaction`（事务生命周期、同步回调顺序、回滚规则优先级、响应式事务纠偏）；2026-12-25 按 Spring Session 4.2.0 深化 `Session`（`SessionRepositoryFilter` 包装与 `commitSession` 提交时机、`HttpSessionIdResolver` 默认 `SESSION` cookie、Redis 分钟桶过期/keyspace notification 边界、`SpringSessionBackedSessionRegistry` 集群并发控制）；2026-12-25 按 Framework 7.1.1 + Boot 4.2.1 深化 `AOT`（`SpringApplicationAotProcessor` 的 main/hook 捕获上下文、`refreshForAotProcessing` 与常规 refresh 差异、贡献层与生成类命名、`RuntimeHintsWriter` 三组归并、`AotDetector` 运行期加载与 `process-test-aot`）；2026-12-25 新增 `JDBC` 并深化 `spring-jdbc`（`JdbcTemplate` 执行管线与资源归属、`JdbcClient` 参数风格与结果语义、`SQLExceptionSubclassTranslator` 默认翻译链、`DataSource` 代理顺序、`DataSourceTransactionManager` / `JdbcTransactionManager` 与 Boot 4.2.1 自动配置，配 3 张手绘 SVG）；2026-12-25 新增 `WebClient` 并深化 `spring-webflux` 客户端机制（订阅时交换与 Observation 范围、过滤器链顺序、`retrieve()` 状态处理器优先级与响应体释放、`exchangeToMono` / `exchangeToFlux` 资源责任、编解码内存上限、`WebClientAdapter` 与 Boot 4.2.1 连接器 / HTTP Service Group 自动配置，配 2 张手绘 SVG）；2026-12-25 按 Spring Modulith 2.2.0 源码重写 `Modulith`（包级模块探测与 `@NamedInterface` 暴露面、`allowedDependencies` 白名单与违规校验、`ApplicationModulesBootstrap` 异步扫描与条件启动校验、初始化器依赖拓扑排序与按模块 Flyway、`@ApplicationModuleListener` 与 `PersistentApplicationEventMulticaster`、Event Publication Registry 的 V2 表结构 / 状态机 / `IN_LISTENER` 完成原子性 / staleness / 条件抢占重投 / `AbandonPolicy`、`@Externalized` 路由与 SpEL、`@ApplicationModuleTest` 三种 BootstrapMode 与 Scenario，配 4 张手绘 SVG）；Security / OAuth 子树按 Spring Security 7.2.1 源码整体重写，并拆出 `Security/` 与 `OAuth/` 子册（各册均配手绘 SVG），旧页中已移除的 `AntPathRequestMatcher`、`.with(new OAuth2AuthorizationServerConfigurer(), ...)` 等 6.x 写法全部清理。
- **Spring Boot**：枢纽与 `Start`、`Test`、`actuator`、`cache`、`tracing` 已按 Boot 4.2.1 源码复核；默认 `SecurityFilterChain` 按 `spring-boot-security` 4.2.1 核对（`anyRequest().authenticated()` + `formLogin` + `httpBasic`，用户声明任意 `SecurityFilterChain` 时整体退让）。
- **Spring Cloud**：枢纽、`Feign.md`、Feign 四册（5.1.1 + Feign 13.17）、2026-12-24 按 5.1.1 重写的 `Config`、`Consul`、`gateway`、`LoadBalancer`、`Stream` 与按 CircuitBreaker 5.1.0 / Resilience4j 2.4.0 重写的 `Resilience4j`，以及 2026-12-25 完成归档/独立线核对并配图的 `Hystrix`、`Ribbon`、`Sleuth`、`Zuul` 与 `Alibaba` 均已核对；2026-12-25 新增 `Commons`、`Function`、`Kubernetes` 三篇，按 5.1.1 源码核对并配手绘 SVG。
- **统一基线声明**：7.x 页面已补齐页头声明（`OpenAPI` 标注为第三方 `springdoc-openapi 3.x`，其余为 Framework 7.1.1 / Boot 4.2.1 / Security 7.2.1）。
- **归档/独立线**：`Hystrix`（1.5.18）、`Ribbon`（2.3.0 / Spring Cloud Netflix 2.2.x）、`Sleuth`（3.1.x）、`Zuul`（Zuul 1.x / Spring Cloud Netflix 2.2.x）是已退出或停止维护的遗留栈，按各自参考基线核对，不是 2026.0.1 的依赖实现；`Alibaba` 按最新 SCA 2025.1.0.0 核对，并标明其与 Cloud 2026.0.1 / Boot 4.2.1 的版本错位。
- **待重核**：无已知待重核页；后续基线升级时按页内 Source Baseline 回源码复核。

### Pending Pages

- 无。Spring Cloud 遗留页面已在 2026-12-25 完成归档/独立线核对并补充手绘 SVG；其中 `Hystrix`、`Ribbon`、`Sleuth`、`Zuul` 明确标注为归档参考，`Alibaba` 明确标注 SCA 版本滞后。

### Replaced Diagrams

- 原 `README` 的 dot 索引图已替换为 `img/spring-index-map.svg`。
- 原 `Security` 的旧默认过滤链 dot 图已替换为 `img/security-filter-chain.svg`，并同步为 7.x 的 `SecurityContextHolderFilter` / `AuthorizationFilter` 口径。
- 原 `Feign` 的 dot 架构图已替换为 `Feign/img/feign-architecture.svg`。
- `AI` 页由 1.x 旧稿重写为 Spring AI 2.1 枢纽，移除外部 1.x 图示，改为 `img/ai-2x-request-pipeline.svg`。
- Security / OAuth 子树新增讲解图：`security-filter-order`、`security-authentication-flow`、`security-authorization-chain`、`security-web-defenses`、`security-reactive-chain`、`security-testing`、`oauth-client-flow`、`oauth-resource-server`、`oauth-authorization-server`、`oauth-oidc-flow`，均为 `img/` 下的手绘风 SVG。
- Spring Cloud 遗留/独立线页面均配齐手绘 SVG：`Hystrix`、`Ribbon`、`Sleuth`、`Zuul` 分别使用 `cloud-hystrix-pipeline`、`cloud-ribbon-architecture`、`cloud-sleuth-instrumentation`、`cloud-zuul-filter-chain`，`Alibaba` 使用 `cloud-alibaba-component-map`、`cloud-alibaba-starter-assembly`、`cloud-alibaba-nacos-config-flow`、`cloud-alibaba-sentinel-instrumentation`、`cloud-alibaba-seata-xid-flow`；`Ribbon` 旧的 `ILoadBalancer.png` / `IRule.png` 已删除，改由 `cloud-ribbon-architecture.svg` 承载。
- Spring Cloud 专题补齐手绘 SVG：`cloud-config-request-flow`、`cloud-config-refresh-flow`、`cloud-consul-registration`、`cloud-consul-config-flow`、`cloud-gateway-request-flow`、`cloud-gateway-route-model`、`cloud-loadbalancer-chain`、`cloud-loadbalancer-decision`、`cloud-resilience4j-state`、`cloud-resilience4j-order`、`cloud-stream-binding-flow`、`cloud-stream-reliability`。
- 2026-12-25 新增专题配图：`cloud-commons-abstractions.svg`、`cloud-function-catalog.svg`、`cloud-kubernetes-runtime.svg`；Feign 四册分别补 `feign-contract-pipeline.svg`、`feign-proxy-generation.svg`、`feign-invocation-chain.svg`、`feign-springcloud-integration.svg`。
- 2026-12-25 深化 `RestClient` 与 `Reactive` 时新增讲解图：`restclient-http-interface-pipeline.svg`（HTTP Interface 代理链路）、`reactive-context-scheduler.svg`（Context 传播方向与 Scheduler 切换）。
- 2026-12-25 深化 `Transaction` 时新增 `tx-lifecycle-synchronization.svg`（传播判定、提交/回滚同步回调顺序与线程绑定）。
- 2026-12-25 深化 `Session` 时新增 `session-request-lifecycle.svg`（Filter 包装与提交时机、`getSession` 解析分支、集群并发会话控制），并修正旧图 `session-cluster-flow.svg` 中默认 Cookie 名（应为 `SESSION` 而非 `JSESSIONID`）。
- 2026-12-25 深化 `AOT` 时新增 `aot-generated-artifacts-runtime.svg`（Boot 4.2.1 捕获上下文、贡献层生成的初始化器/注册类、`AotDetector` 运行期加载路径）；同时修正 `aot-build-flow.svg` 中 `Serialization`/`Proxy` 的 7.1.1 口径（序列化 hint 已废弃并归并进 `reflection`，代理只有 `registerJdkProxy`）与测试 AOT 目标名（`process-test-aot`）。
- 2026-12-25 新增 `JDBC` 时配 3 张手绘 SVG：`jdbc-template-execution.svg`（连接来源与资源归属、PreparedStatement 执行与结果语义、update / batch / generated keys）、`jdbc-exception-translation.svg`（默认翻译器选择、子类与 SQL State 映射、DataAccessException 体系与提交阶段翻译）、`jdbc-datasource-proxy.svg`（代理顺序、延迟取连接、Boot 4.2.1 自动配置关系）。
- 2026-12-25 新增 `WebClient` 时配 2 张手绘 SVG：`webclient-exchange-pipeline.svg`（构建与订阅、过滤器链与错误边界、`retrieve()` / `exchangeTo*` 响应消费与释放）、`webclient-boot-autoconfig.svg`（prototype Builder 与 customizer、连接器与全局设置、HTTP Service Group 属性与代理注册）。
- 2026-12-25 重写 `Modulith` 时配 4 张手绘 SVG：`modulith-module-flow.svg`（模块模型 / 事件注册表 / 状态机 / 运行时全景）、`modulith-visibility.svg`（基础包默认暴露、命名接口、非法依赖与 `allowedDependencies` 语法）、`modulith-event-lifecycle.svg`（publication 落库、监听器事务完成、staleness、条件抢占重投、放弃策略与 JDBC V2 表）、`modulith-runtime-testing.svg`（异步扫描与启动校验、初始化器拓扑顺序、按模块 Flyway、`@ApplicationModuleTest` 切片）。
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



