## Introduction

Spring Boot 站在 [Spring Framework](/docs/CS/Framework/Spring/Spring.md) 之上，把「一个 `java -jar` 就能跑、按 classpath 自动装配好的应用」当作产品本身。它要解的约束很明确：**把框架繁杂的装配收敛成一套默认值，同时让每一个默认值都能被显式配置取代或关闭**。于是有了下面这几根支柱。

| 设计 | 带来的直接后果 |
| :-- | :-- |
| `@SpringBootApplication` 三注解合一 | 一个 main 类就是入口；自动配置由 `@EnableAutoConfiguration` 里的 `AutoConfigurationImportSelector` 驱动，与组件扫描无关 |
| 自动配置按技术拆成独立模块 + `AutoConfiguration.imports` | 用哪个 starter 拉哪几块；`@ConditionalOnClass` / `@ConditionalOnMissingBean` 不满足就安静退让，classpath 决定装配 |
| `Environment` 多 `PropertySource` + 宽松绑定 | 同一份配置可在命令行、环境变量、yml 中任意来源覆盖；`@ConfigurationProperties` 走同一套绑定规则 |
| `SpringApplication` 的 listener / event 生命线 | 启动前后每个阶段都可插拔；失败分析、延迟初始化、优雅停机、就绪探针都挂在这条线上 |
| Actuator + Micrometer Observation | 健康、指标、追踪、环境、映射等生产信息走标准端点，不侵入业务代码 |
| Starter 依赖描述符 + `spring-boot-dependencies` BOM | 版本对齐一站式管理；starter 本身不含代码 |

> [!NOTE]
> **基线（2026-12-23 按 Maven Central 与 BOM 核对）：Spring Boot 4.2.1**，基于 Spring Framework 7.1.1；同为 4.2.1 托管的是 Security 7.2.1、Data 2026.1.1、Batch 6.1.1、Integration 7.2.1、AMQP 4.2.1、Kafka 4.2.1、Session 4.2.0、Hibernate ORM 7.4.18.Final、Jackson 3.1.9、JUnit 6.1.3、Kotlin 2.4.21、Jakarta EE 11（Servlet 6.1），JDK 17 最低、支持到 27。五篇专题页已于 2026-12-24 按 4.2.1 源码重新核对，4.0 → 4.2 的增量仍集中记在 [Version Changes](#version-changes)。

| 版本线 | 状态 | 依赖代际 | 备注 |
| :-- | :-- | :-- | :-- |
| **4.2.x**（4.2.1） | 当前 | Framework 7.1.x | 4.2 弃用 `RestTemplate` / `TestRestTemplate`，AMQP 新模型上线，支持 Java 27 |
| 4.1.x（4.1.4） | 维护 | Framework 7.0.x | 上个功能版本 |
| 4.0.x（4.0.11） | 维护 | Framework 7.0.x | 自动配置模块化、starter 改名、Jackson 3、JUnit 6 的起点 |
| 3.5.x | OSS 支持已结束 | Framework 6.2.x | 上一代，升级先读 [Migration](/docs/CS/Framework/Spring/Migration.md) |
| 对应 Spring Cloud | — | — | Cloud 2026.0 Paddington（2026.0.1）对应 Boot 4.2.x；Cloud 2025.1 Oakwood（2025.1.6）对应 Boot 4.0.x |

动手前先校准几条直觉：

- **自动配置不在 `spring.factories` 里**：自 Boot 3.0 起自动配置走 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`；`spring.factories` 仍用于 `ApplicationContextInitializer`、`ApplicationListener`、`EnvironmentPostProcessor`、`FailureAnalyzer` 等扩展点（见 [SPI](/docs/CS/Framework/Spring/SPI.md)）。
- **用户配置优先**：`AutoConfigurationImportSelector` 是 `DeferredImportSelector`，用户自己的 `@Configuration` / `@Bean` 先注册，自动配置后到，靠 `@ConditionalOnMissingBean` 退让。
- **starter 只是 POM 依赖清单**，不含自动配置代码；Boot 4 里 `spring-boot-starter-web` 的 POM 描述已写明「deprecated in favor of `spring-boot-starter-webmvc`」。
- **`@ConditionalOnBean` 依赖处理顺序**：它只看得见已经处理到的 `BeanDefinition`，所以带它的自动配置类必须用 `@AutoConfigureAfter` / `@AutoConfigureBefore` 声明相对顺序。
- **端点「可用」= access（是否在容器里）× exposure（是否挂到 HTTP / JMX）**：两个维度独立；默认 HTTP 与 JMX 都只暴露 `health`，而 access 默认除 `shutdown`、`heapdump` 外是 `unrestricted`。
- **内嵌 Web 容器是在 `refresh()` 的 `onRefresh` 里创建并启动的**：refresh 完成前端口就已经在监听了；启动失败时框架要负责把已起的容器关掉。
- **外部配置优先级（高 → 低）**：命令行参数 > `SPRING_APPLICATION_JSON` > ServletContext / ServletConfig 参数 > JNDI > Java 系统属性 > 操作系统环境变量 > `application-{profile}`（jar 外 > jar 内）> `application`（jar 外 > jar 内）> `@PropertySource` > `SpringApplication.setDefaultProperties`。
- **`@SpringBootTest` 在 Boot 4 里不再自动配置** `MockMvc` / `WebClient` / `TestRestTemplate`，要显式加 `@AutoConfigureMockMvc` 等；`@MockBean` 已移除，改用 `@MockitoBean`。
- **测试 starter 按技术拆分**：Web 层用 `spring-boot-starter-webmvc-test`，REST 客户端用 `spring-boot-starter-restclient-test`，迁移期可先用 `spring-boot-starter-test-classic` 兜底。
- **`management.endpoint.<id>.enabled` 已弃用但仍兼容**：4.2.1 仍读取它（与 `access` 互斥），新配置统一用 `management.endpoint.<id>.access=none|read-only|unrestricted`；`management.endpoints.access.max-permitted` 是全局上限，生产环境设成 `read-only` 性价比最高。
- **优雅停机不是默认开**：`server.shutdown=graceful` 才启用，等待上限由 `spring.lifecycle.timeout-per-shutdown-phase` 控制（默认 30s）。
- **`spring.threads.virtual.enabled=true`** 让 Web 容器、`@Async` 与调度统一跑虚拟线程（需 Java 21+），不是「用了就是异步」。

## Source Baseline

- **本页不做逐行源码引证**；版本号、对应关系与托管版本取自 Maven Central 的 `maven-metadata.xml`、`spring-boot-dependencies` 4.2.1 / 4.1.4 的 POM，以及 2026-12 的 Spring 官方发布公告。Start / Test / actuator / cache / tracing 五篇的源码片段取自 `spring-boot*` 4.2.1 官方 sources jar。
- 本机 Maven 缓存里有 **Boot 4.0.6** 的发布 jar，用来核对模块拆分与包名迁移（下表数据都是 4.0.6 实测）：`spring-boot-autoconfigure` 的 `*AutoConfiguration` 类从 3.5.0 的 161 个（1470 个类）缩到 15 个（256 个类）；`spring-boot-webmvc` 107 个类、`spring-boot-tomcat` 63 个、`spring-boot-jackson` 43 个、`spring-boot-servlet` 39 个。
- 4.0.6 的自动配置包名已随模块迁移：`org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration` → `org.springframework.boot.webmvc.autoconfigure.WebMvcAutoConfiguration`，`DispatcherServletAutoConfiguration`、`JacksonAutoConfiguration` 同理。**`spring.autoconfigure.exclude` 里写旧类名会静默失效**，升级时以编译报错和 `/actuator/conditions` 为准。
- 启动流程、测试切片、Actuator 端点、缓存与追踪等细节以 [Start](/docs/CS/Framework/Spring_Boot/Start.md)、[Test](/docs/CS/Framework/Spring_Boot/Test.md)、[actuator](/docs/CS/Framework/Spring_Boot/actuator.md)、[cache](/docs/CS/Framework/Spring_Boot/cache.md)、[tracing](/docs/CS/Framework/Spring_Boot/tracing.md) 各页为准；这五篇已于 2026-12-24 按 Boot 4.2.1 源码重新核对并补齐手绘 SVG。

## Quick Start

Boot 4 的最小工程（Maven，示意）：

```xml
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>4.2.1</version>
  <relativePath/>
</parent>

<dependencies>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
  </dependency>
</dependencies>
```

```java
@SpringBootApplication
public class OrderApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }
}
```

```yaml
server:
  port: 8080
  shutdown: graceful
spring:
  application:
    name: order-service
```

启动后 `curl localhost:8080/actuator/health` 应返回 `{"status":"UP"}`。三件事值得注意：

1. `spring-boot-starter-webmvc` 会拉来 `spring-boot-webmvc` + `spring-boot-tomcat` + `spring-boot-jackson` 等模块，自动配置就住在这些模块各自的 `AutoConfiguration.imports` 里；`spring-boot-starter-web` 仍可用但已弃用。
2. 没有写任何 `@Bean`，`DispatcherServlet`、内嵌 Tomcat、`ObjectMapper` 都由条件自动配置提供；想看哪条生效，加 `--debug` 或访问 `/actuator/conditions`。
3. 换端口、改停机方式都只改 yml——这正是「默认值可被覆盖」的约束在起作用。

## Architecture

Boot 4 最大的结构变化是**把 `spring-boot-autoconfigure` 这座单体拆成了按技术划分的几十个模块**。对使用者最直接的影响有三点：starter 要按技术选、自动配置类换了包、条件与顺序从「一个巨型类表」变成「各模块自带的清单」。

<div style="text-align: center;">

![Spring Boot 4 的模块地图](img/boot-module-map.svg)

</div>

<p style="text-align: center;">图 1. Spring Boot 4 的模块地图：自上而下是应用 → starter → 技术模块 → 内核；starter 只是依赖清单，自动配置住在各技术模块的 AutoConfiguration.imports 里。</p>

| 模块 | 职责 |
| :-- | :-- |
| `spring-boot`（工程核心） | `SpringApplication`、`Environment`、事件与监听器、配置绑定、`FailureAnalyzer`、`@ConfigurationProperties` 支持 |
| `spring-boot-autoconfigure`（残余核心） | 与具体技术无关的自动配置：`ConfigurationPropertiesAutoConfiguration`、`LifecycleAutoConfiguration`、`AopAutoConfiguration`、`TaskExecutionAutoConfiguration`、JMX / SSL / Admin 等（4.0.6 只剩 15 个 `*AutoConfiguration`） |
| `spring-boot-webmvc` / `spring-boot-tomcat` / `spring-boot-jackson` / `spring-boot-servlet` | Web MVC 与错误页、Tomcat 容器、Jackson 3、Servlet 通用能力（multipart、编码、映射）；各自带 `AutoConfiguration.imports` 与 actuator 扩展 |
| `spring-boot-<tech>`（其余数十个） | data-jpa、jdbc、security、actuator、cache、validation、restclient、webclient、kafka、amqp……按「一个技术一个模块」拆分 |
| starters / test starters | 只写 POM：`spring-boot-starter-webmvc`、`spring-boot-starter-data-jpa`、`spring-boot-starter-webmvc-test` 等 |
| `spring-boot-devtools` / `spring-boot-docker-compose` / `spring-boot-testcontainers` | 开发期热重启、docker compose 生命周期、Testcontainers 集成等工程化模块 |

> [!TIP]
> 升级排查时记住一个原则：**编译报错（包名换了）看 import，运行时静默失效（配置没生效）看 `/actuator/conditions` 与 `--debug`**。前者是模块拆分带来的改名，后者大多是旧类名没跟着换或条件不满足。

## Auto-Configuration Pipeline

自动配置是 Boot 最小的核心闭环：从 `@EnableAutoConfiguration` 出发，收集候选、去重排除、条件预筛、排序，最后作为配置类注册 `BeanDefinition` 并在解析期再判一次条件。

<div style="text-align: center;">

![自动配置的筛选管线](img/boot-autoconfig-pipeline.svg)

</div>

<p style="text-align: center;">图 2. 自动配置的筛选管线：左列是启动时对候选自动配置做的六步处理，右列是两个常被混淆的清单与排障入口。</p>

- **候选怎么来**：`AutoConfigurationImportSelector.getCandidateConfigurations()` 用 `ImportCandidates.load(AutoConfiguration.class, classLoader)` 扫描所有 jar 的 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`（Boot 3.0+ 的新清单，替代 `spring.factories`）。
- **条件预筛**：`AutoConfigurationImportFilter` 读取各模块自带的 `spring-autoconfigure-metadata.properties`，对 `@ConditionalOnClass` 之类的条件先做一遍不加载类的预筛，不匹配的直接丢弃。
- **排序与先后**：`@AutoConfigureOrder` / `@AutoConfigureBefore` / `@AutoConfigureAfter` 决定自动配置类之间的顺序；同名 Bean 的冲突主要靠「用户 `@Bean` 先注册 + `@ConditionalOnMissingBean` 退让」解决，而不是靠顺序抢。
- **两个阶段判条件**：预筛（导入候选阶段）看能否安全加载；BeanDefinition 注册与解析阶段还会再判一次，此时 `@ConditionalOnMissingBean` 看的是**已注册到当前为止**的 BeanDefinition。
- **排障入口**：`--debug` 打印 `Positive matches` / `Negative matches`；`/actuator/conditions` 需要暴露并允许 `details` 才能看到完整原因；排除用 `spring.autoconfigure.exclude` 或 `@EnableAutoConfiguration(exclude = …)`，Boot 4 记得写新包名。
- **自己写 starter**：自动配置类写在自己的 `spring-boot-<name>` 模块里，配 `AutoConfiguration.imports` + 条件注解 + `@ConfigurationProperties`；starter 模块做空壳只写 POM。扩展点注册与清单格式见 [SPI](/docs/CS/Framework/Spring/SPI.md)。

## Startup Lifecycle

`SpringApplication.run(args)` 是一条写死的顺序链；理解它，才知道 Runner、探针、早期事件监听器该往哪放。

<div style="text-align: center;">

![SpringApplication.run 的启动主线](img/boot-startup.svg)

</div>

<p style="text-align: center;">图 3. SpringApplication.run 的启动主线：上排是构造阶段，左列 1–5 是环境 → 上下文 → refresh，右列 6–10 是刷新后的广播与回调；失败路径单独收在底部。</p>

| 阶段 | 关键动作 | 发布的事件 |
| :-- | :-- | :-- |
| 构造 `SpringApplication` | `deduceFromClasspath` 推断 `WebApplicationType`（SERVLET / REACTIVE / NONE）；`spring.factories` 加载 `ApplicationContextInitializer` / `ApplicationListener`；`deduceMainApplicationClass` | 无 |
| `run()` 前半 | `getRunListeners` → `listeners.starting()`；`prepareEnvironment`；`printBanner`；`createApplicationContext`；`prepareContext` | `ApplicationStartingEvent`、`ApplicationEnvironmentPreparedEvent`、`ApplicationContextInitializedEvent`、`ApplicationPreparedEvent` |
| `refreshContext()` | 进入 Framework 的 `refresh()`：`onRefresh` 创建并启动内嵌 Web 容器，`finishBeanFactoryInitialization` 实例化单例，`finishRefresh` 启动 `Lifecycle` | `ContextRefreshedEvent` |
| `afterRefresh` + 广播 | 模板钩子；`listeners.started(context)` 后执行 `ApplicationRunner` / `CommandLineRunner`；最后 `listeners.running(context)` | `ApplicationStartedEvent`、`ApplicationReadyEvent` |
| 失败分支 | 任何一步抛异常 → `handleRunFailure` → `FailureAnalyzer` 生成报告 → 应用上下文关闭 | `ApplicationFailedEvent` |

- `WebApplicationType` 的推断只看 classpath：存在 WebFlux 且不存在 WebMVC / Jersey 时为 `REACTIVE`；Servlet 相关类齐全时为 `SERVLET`；否则为 `NONE`（不创建 Web 环境）。这一判断决定后面创建哪个 `ApplicationContext` 实现。
- **早期事件收不到是设计如此**：`@EventListener` 注册在容器刷新之后，只接得到 `ApplicationStartedEvent` / `ApplicationReadyEvent` 这类晚事件；监听 `ApplicationEnvironmentPreparedEvent` 等早期事件，要么实现 `ApplicationListener` 并在 `spring.factories` 注册，要么 `SpringApplication.addListeners()`。
- **Runner 的位置**：`ApplicationRunner` / `CommandLineRunner` 在 `ApplicationStartedEvent` 之后、`ApplicationReadyEvent`（readiness 接受流量）之前执行；耗时的初始化放这里会推迟就绪，长任务应改成异步。
- 源码级逐段拆解（构造器、`getRunListeners`、`prepareEnvironment`、`prepareContext`、`loadFactories`）见 [Start](/docs/CS/Framework/Spring_Boot/Start.md)。

## Externalized Configuration

外部化配置是 Boot「默认值可被覆盖」约束的主要实现，规则集中在三点：**配置从哪来（`PropertySource` 顺序）**、**怎么绑定（宽松绑定）**、**怎么按环境切换（profile 与 import）**。

- **配置文件发现**：默认从 `classpath:/`、`classpath:/config/`、`file:./`、`file:./config/`、`file:./config/*/` 加载 `application.properties` / `application.yml`；`spring.config.location` 会**替换**默认位置，`spring.config.additional-location` 是**追加**。
- **多文档与 profile**：一个 yml 里用 `---` 分隔文档，`spring.config.activate.on-profile` 按 profile 激活；`spring.profiles.group.<name>` 把多个 profile 成组激活。
- **导入外部配置**：`spring.config.import=configserver:`、`file:./secret.properties`、`optional:file:...`、`configtree:/etc/config/`（K8s Secret 挂载目录）都走同一套 Config Data 机制——Boot 2.4 起 `bootstrap.yml` 不再自动生效，需要旧行为得加 `spring-cloud-starter-bootstrap`（Spring Cloud 侧见 [Cloud Configuration](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md?id=cloud-configuration)）。
- **宽松绑定**：`@ConfigurationProperties(prefix = "order")` 可绑定 `order.max-size`、`order.maxSize`、`ORDER_MAXSIZE`、`ORDER_MAX_SIZE`；`@Value("${order.max-size}")` 只认精确 key。
- **绑定校验**：`@ConfigurationProperties` + `@Validated` + Jakarta Validation 在启动期失败（`BindValidationException`），比运行期 NPE 好排查；`@ConfigurationPropertiesScan` 可免去逐个 `@EnableConfigurationProperties`。
- **启动期冻结 vs 动态刷新**：普通单例 Bean 的属性在启动时绑定一次；要动态刷新需要 `@RefreshScope` 或 `@ConfigurationProperties` + 刷新机制（Cloud 配置中心场景）。

## Web and Embedded Server

Boot 的 Web 形态由 `WebApplicationType` 与引入的模块共同决定，Servlet 栈默认是 `AnnotationConfigServletWebServerApplicationContext` + Tomcat。

- **容器启动时点**：`ServletWebServerApplicationContext.onRefresh()` → `createWebServer()` → `ServletWebServerFactory.getWebServer(servletContextInitializer)` → `TomcatServletWebServerFactory` 创建并启动 `TomcatWebServer`。这也是「Web 容器在 refresh 第 9 步就起来了」的由来。
- **DispatcherServlet 的注册**：`DispatcherServletAutoConfiguration`（在 `spring-boot-webmvc` 里）注册 `DispatcherServletRegistrationBean`；`WebMvcAutoConfiguration` 配消息转换器、静态资源（`classpath:/static`、`/public`、`/resources`、`/META-INF/resources`）与欢迎页。
- **错误处理**：`ErrorMvcAutoConfiguration` 注册 `BasicErrorController`，映射 `/error`；业务异常交 `@ControllerAdvice` / `ProblemDetail`（见 [Spring MVC](/docs/CS/Framework/Spring/MVC.md)），容器级错误（404、Filter 异常）才会落到 `/error`。
- **定制入口**：优先用属性（`server.port`、`server.servlet.context-path`、`server.tomcat.*`、`spring.servlet.multipart.*`）；需要代码时用 `WebServerFactoryCustomizer<TomcatServletWebServerFactory>` / `TomcatConnectorCustomizer`；需要替换容器就排除 `spring-boot-starter-tomcat` 改装 Jetty / Undertow。
- **WebFlux 栈**：存在 WebFlux 时用 `AnnotationConfigReactiveWebServerApplicationContext`，默认 Netty；响应式与虚拟线程的取舍见 [Spring webflux](/docs/CS/Framework/Spring/webflux.md) 与 [Spring Reactive](/docs/CS/Framework/Spring/Reactive.md)。
- **优雅停机**：`server.shutdown=graceful` 开启后，`SmartLifecycle` 先停止接新请求、等待在途请求完成（上限 `spring.lifecycle.timeout-per-shutdown-phase`，默认 30s）；K8s 下配合 readiness 探针先摘流，再发 SIGTERM 才是完整链路。

## Production-Ready Features

生产特性由 `spring-boot-starter-actuator` 引入，核心是**端点（endpoints）+ 健康（health）+ 指标（metrics）+ 追踪（tracing）+ 观测（Observation）**。完整端点清单、访问模型与健康指示器见 [actuator](/docs/CS/Framework/Spring_Boot/actuator.md)。

- **端点暴露**：默认基础路径 `/actuator`；HTTP 与 JMX 默认都只暴露 `health`，需要显式 `management.endpoints.web.exposure.include=health,info,metrics,prometheus`；`exclude` 优先于 `include`，YAML 里 `*` 必须加引号。
- **访问级别（Boot 4 新模型）**：`management.endpoint.<id>.access=none|read-only|unrestricted` 是首选配置，`none` 会让端点 Bean 不注册；旧 `enabled` 仍兼容但与 `access` 互斥。`management.endpoints.access.max-permitted=read-only` 做全局上限，防止新端点意外带出写操作。
- **健康与探针**：`/actuator/health` 聚合内置指示器（`DataSource`、`Redis`、`Rabbit`、`Kafka`、`DiskSpace`、`Ping`）；K8s 探针用 `/actuator/health/liveness` 与 `/actuator/health/readiness`，4.2.1 中 `management.endpoint.health.probes.enabled` 缺省为 true（探针默认开启，按需显式关闭），状态分别由 `LivenessState` / `ReadinessState` 驱动。大多数内置指示器只验证**连通性**，不验证消费者堆积、线程池饱和这类**可用性**，业务健康检查要自己写。
- **指标与追踪**：Micrometer 提供指标门面，`spring-boot-starter-actuator` + `micrometer-registry-prometheus` 即可暴露 `/actuator/prometheus`；分布式追踪走 **Micrometer Tracing** + Observation API，由 `management.tracing.sampling.probability` 控制采样（Sleuth 是 Boot 2.x 的遗留），桥接与导出见 [tracing](/docs/CS/Framework/Spring_Boot/tracing.md)。
- **缓存观测**：`/actuator/caches`、`/actuator/scheduledtasks`、`/actuator/startup`（需 `BufferingApplicationStartup`）、`/actuator/httpexchanges`（需 `HttpExchangeRepository`）、`/actuator/sbom` 是排障时最常用的几个；缓存抽象与各 `CacheManager` 的自动配置见 [cache](/docs/CS/Framework/Spring_Boot/cache.md)。
- **安全**：暴露端点前先想清楚网络边界——管理端口隔离（`management.server.port=8081` 只对内网放通）通常比给 Actuator 配鉴权更省事；需要鉴权时交给 Spring Security 的 `SecurityFilterChain`。

## Testing

Boot 侧的测试能力 = Spring TestContext 框架 + 切片测试注解 + 测试期自动配置。通用部分（上下文缓存、事务回滚、MockMvc 用法）见 [Spring Test](/docs/CS/Framework/Spring/Test.md)，Boot 特有规则与切片清单见 [Test](/docs/CS/Framework/Spring_Boot/Test.md)。

- **依赖按技术拆分**：`spring-boot-starter-webmvc-test`（MockMvc、MockMvcTester、`@WebMvcTest`）、`spring-boot-starter-webflux-test`、`spring-boot-starter-restclient-test`、`spring-boot-starter-data-jpa-test`、`spring-boot-starter-jdbc-test`、`spring-boot-starter-security-test`；迁移期可用 `spring-boot-starter-test-classic` 一次带齐。
- **`@SpringBootTest` 不再自动装配测试客户端**：`MockMvc`、`WebTestClient`、`TestRestTemplate` 都要显式 `@AutoConfigureMockMvc` / `@AutoConfigureWebClient` / `@AutoConfigureTestRestTemplate`；4.2 起 `TestRestTemplate` 也进入弃用轨道，新测试用流式的 `RestTestClient` + `@AutoConfigureRestTestClient`。
- **替换 Bean**：`@MockitoBean` / `@MockitoSpyBean` 取代已移除的 `@MockBean` / `@SpyBean`，只能标在测试类字段上；新版本还支持按 bean 名与限定符精确替换。
- **切片与包名**：`@WebMvcTest` / `@AutoConfigureMockMvc` 在 `org.springframework.boot.webmvc.test.autoconfigure`，`@DataJpaTest` 在 `org.springframework.boot.data.jpa.test.autoconfigure`——升级后 import 报错是正常的。
- **上下文缓存**：测试类之间复用同一个 `ApplicationContext` 才能提速；`@MockitoBean` 字段、`@TestPropertySource`、自定义 `@AutoConfigure…` 不同都会导致新建上下文，切片测试比 `@SpringBootTest` 更容易命中缓存。

## Packaging and Deployment

- **可执行 jar**：`spring-boot-maven-plugin` 打出 `BOOT-INF/classes` + `BOOT-INF/lib` + `org.springframework.boot.loader`（Boot 4 的 loader 类名/模块有调整）；支持分层 jar（`layers.idx` 把依赖、快照、应用类分层），容器镜像构建时前面的层可缓存。
- **`jarmode`**：`java -Djarmode=tools -jar app.jar list|extract|launch` 用于解包、分层与再打包；`jarmode=layertools` 的旧命令在 4.x 已并入 `tools`。
- **容器镜像**：`spring-boot-maven-plugin` 的 `build-image` 用 Buildpacks（Paketo）出 OCI 镜像；更常见的是 `Dockerfile` 分层复制 `dependencies` / `spring-boot-loader` / `snapshot-dependencies` / `application`，并配 `JAVA_TOOL_OPTIONS` 与 `-XX:MaxRAMPercentage`。
- **AOT 与 Native Image**：`native-maven-plugin` / `process-aot` 在构建期跑 AOT 引擎，生成 BeanDefinition 与 `RuntimeHints`；反射、资源、动态代理、序列化都要有对应 hint，否则运行时才炸。Spring 侧的机制与自定义 hint 见 [AOT](/docs/CS/Framework/Spring/AOT.md)。
- **Kubernetes 友好**：优雅停机 + liveness / readiness 探针 + `management.server.port` 隔离 + 合理配置 `spring.lifecycle.timeout-per-shutdown-phase` 与 `terminationGracePeriodSeconds` 的配合（Pod 宽限期要大于停机等待上限）。

## Version Changes

### Boot 4.0（升级的破坏性变更集中点）

| 变更 | 说明 |
| :-- | :-- |
| 自动配置模块化 | `spring-boot-autoconfigure` 拆成按技术划分的模块（4.0.6 残余 15 个 `*AutoConfiguration`）；classpath 依赖模块变化，自动配置类包名随之迁移 |
| Starter 改名 | `spring-boot-starter-web` → `spring-boot-starter-webmvc`；`aop` → `spring-boot-starter-aspectj`；新增按技术拆分的 test starter（`-test-classic` 过渡） |
| Jackson 3 | 包名 `tools.jackson`，`ObjectMapper` 首选入口换成 `JsonMapper`；Boot 4 默认 Jackson 3 |
| JUnit 6 / 测试注解迁移 | 默认 JUnit 6，JUnit 4 弃用；`@MockBean` / `@SpyBean` 移除，改 `@MockitoBean` / `@MockitoSpyBean`；`@SpringBootTest` 不再自动配测试客户端；切片注解换包 |
| Actuator 访问模型 | `access=none\|read-only\|unrestricted` 为首选，旧 `enabled` 弃用但仍兼容且与 `access` 互斥；`max-permitted` 全局上限；健康相关类型换包（`org.springframework.boot.health.*`） |
| Jakarta EE 11 基线 | Servlet 6.1，`javax.*` 彻底退场；未迁移的第三方依赖会直接 `NoClassDefFoundError` |

### Boot 4.1 到 4.2

- **4.2 弃用**：`RestTemplate`、`RestOperations`、`TestRestTemplate` 进入弃用轨道（随 Framework 7.1，8.0 移除），新代码用 `RestClient` / `RestTestClient` / `RestClientAdapter`。
- **4.2 移除**：4.0 起弃用的那批 API 到期删除；AMQP 切到新模型（`spring-boot-amqp` → `spring-boot-rabbitmq`）；`spring-boot-starter-amqp` 按新模块重组；OpenTelemetry 的 Zipkin exporter 自动配置（4.0.4 起弃用）已移除，OTel 侧统一走 OTLP。
- **4.2 工程化**：支持 Java 27；命令行工具 `spring`（init / shell / ai / mcp 子命令）；`jarmode` 的 `sbom` 子命令可生成 CycloneDX / SPDX SBOM；Pulsar 支持弃用。
- **4.1 过渡**：仍锁 Framework 7.0.x；4.2 的升级风险主要落在 HTTP 客户端弃用与 AMQP 模块改名上，其余以编译报错为准。

## Common Pitfalls

1. **自动配置类名写错导致排除失效**：Boot 4 包名变了，`spring.autoconfigure.exclude` 写旧全限定名不会报错、也不会排除；用 `--debug` 或 `/actuator/conditions` 核对。
2. **在业务 `@Configuration` 上写 `@EnableAutoConfiguration` 又配 `exclude`**：排除了但还是被别的 `@Import` 拉回来；用 `spring.autoconfigure.exclude` 统一处理更稳。
3. **自写自动配置里用 `@ConditionalOnBean` 却没声明顺序**：它只看到已注册的 BeanDefinition，结果随加载顺序变化，必须配 `@AutoConfigureAfter`。
4. **配置写在 `bootstrap.yml` 里不生效**：Boot 2.4 起默认禁用 bootstrap 上下文，改放 `application.yml` 或用 `spring.config.import`。
5. **`spring.config.location` 覆盖掉了默认位置**：想追加用 `spring.config.additional-location`；`optional:` 前缀用于允许文件缺失。
6. **`@Value` 绑定不到环境变量**：只能写精确 key；换 `@ConfigurationProperties` 宽松绑定。
7. **`@ConfigurationProperties` 不在启动期校验**：忘了 `@Validated` 与约束注解，坏配置运行期才炸。
8. **`@SpringBootTest` 里 MockMvc 为 null**：Boot 4 不再自动装配，补 `@AutoConfigureMockMvc`，并确认引入了 `spring-boot-starter-webmvc-test`。
9. **切片测试变慢**：`@MockitoBean` 字段、`@TestPropertySource` 各不相同会让上下文缓存失效；保持测试配置一致，优先用切片而非整包 `@SpringBootTest`。
10. **Actuator 端点配了 `exposure.include=*` 却 404**：access 被设成 `none` 或 `max-permitted` 压住了；`Available = Allow Access + Expose` 两个条件都要满足。
11. **生产环境暴露 `env` / `heapdump` / `loggers`**：`loggers` 可改运行期日志级别，`heapdump` 可能带出内存里的敏感数据；用 `max-permitted=read-only` + 独立管理端口。
12. **健康检查全绿但服务不可用**：内置指示器多数只测连通性；消费者堆积、线程池满、下游超时都要自定义 `HealthIndicator`。
13. **优雅停机没生效**：只配了 `server.shutdown=graceful` 但 K8s 没配 readiness 探针，流量还在进来；或者 `terminationGracePeriodSeconds` 比停机等待上限还短。
14. **把 `@Async` 当默认异步**：容器里只有一个 `TaskExecutor` 时它接管所有 `@Async`；自调用不经过代理，异步不生效。
15. **`java -jar` 启动报找不到主类**：改成 `spring-boot-starter-webmvc` 后旧依赖里仍带着 `starter-web` 的传递依赖或自己打了 shaded jar；用 `mvn dependency:tree` 排查。

## How to read this subtree

这个子树有枢纽页加五篇专题，按「先跑起来、再看装配、最后看生产」的顺序：

| 目的 | 阅读顺序 |
| :-- | :-- |
| 搞清启动全流程 | [Start](/docs/CS/Framework/Spring_Boot/Start.md) → 本页 [Auto-Configuration Pipeline](#auto-configuration-pipeline) → [SPI](/docs/CS/Framework/Spring/SPI.md) |
| 写一个自定义 starter | [SPI](/docs/CS/Framework/Spring/SPI.md) → [Start](/docs/CS/Framework/Spring_Boot/Start.md) → 本页 [Version Changes](#version-changes) |
| 上线与排障 | [actuator](/docs/CS/Framework/Spring_Boot/actuator.md) → [tracing](/docs/CS/Framework/Spring_Boot/tracing.md) → [cache](/docs/CS/Framework/Spring_Boot/cache.md) |
| 补测试 | [Test](/docs/CS/Framework/Spring_Boot/Test.md) → [Spring Test](/docs/CS/Framework/Spring/Test.md) |
| 服务拆出去 | [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md) |

## Links

- [Spring Framework](/docs/CS/Framework/Spring/Spring.md)
- [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md)
- [Start](/docs/CS/Framework/Spring_Boot/Start.md)
- [actuator](/docs/CS/Framework/Spring_Boot/actuator.md)
- [Test](/docs/CS/Framework/Spring_Boot/Test.md)
- [tracing](/docs/CS/Framework/Spring_Boot/tracing.md)

## References

1. [Spring Boot Reference Documentation](https://docs.spring.io/spring-boot/index.html)
2. [Spring Boot API (Javadoc)](https://docs.spring.io/spring-boot/api/java/)
3. [Spring Boot (GitHub)](https://github.com/spring-projects/spring-boot)
4. [Spring Boot 4.2.0 available now](https://spring.io/blog/2026/11/19/spring-boot-4-2-0-available-now)
5. [Spring Boot 4.0 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Release-Notes)