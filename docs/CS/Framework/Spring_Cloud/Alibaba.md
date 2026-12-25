## Introduction

[Spring Cloud Alibaba](https://sca.aliyun.com/) 是阿里巴巴开源的微服务组件与 Spring Cloud 之间的**适配层**。它本身不重复造轮子，而是把 Nacos、Sentinel、Seata、RocketMQ、SchedulerX 这些组件包装成 Spring Boot starter + 自动配置，让它们用起来和 Spring Cloud 原生组件一样——加依赖、写配置、`@Autowired` 就能用。

理解它的定位要抓住一点：**Spring Cloud 定义了一套微服务能力的接口契约**（服务发现 `DiscoveryClient`、配置 `ConfigData`、熔断 `CircuitBreaker`、负载均衡 `LoadBalancer`、消息 `Stream Binder`），至于底层用 Eureka 还是 Nacos、用 Hystrix 还是 Sentinel，是可以替换的。Spring Cloud Alibaba 提供的正是“另一种实现”。

```text
业务代码
   ↓  依赖 Spring Cloud 的抽象
DiscoveryClient / LoadBalancer / CircuitBreaker / ConfigDataResource
   ↓  由谁实现？
Nacos · Sentinel · Seata · RocketMQ      ← Spring Cloud Alibaba
Eureka · Consul · Resilience4j · Kafka   ← Spring Cloud 原生 / 其它厂商
```

> [!NOTE]
> **版本基线提示**：Spring Cloud Alibaba 最新发布为 **2025.1.0.0**（Maven Central `lastUpdated` 2026-02），绑定 **Spring Cloud 2025.1 / Boot 4.0** 线，尚未发布对应 Spring Cloud 2026.0.1 / Boot 4.2.1 的版本。本页按 SCA 2025.1.0.0 源码核对，并标明与当前基线的错位。
>
> **分工**：本文讲 Spring Cloud Alibaba 这层的版本、装配选型、配置默认值与迁移；各组件本身的原理见各自的笔记——[Nacos](/docs/CS/Framework/nacos/Nacos.md)、[Sentinel](/docs/CS/Framework/Sentinel/Sentinel.md)、[Seata](/docs/CS/Framework/Seata/Seata.md)、[RocketMQ](/docs/CS/MQ/RocketMQ/RocketMQ.md)。

## Version Matrix

Spring Cloud Alibaba 的版本号与 Spring Cloud 的发布列车严格绑定，**务必按官方对照表选**，混搭会在自动配置阶段各种奇怪地失效。

官方给定的是：

| Spring Cloud Alibaba | Spring Cloud | Spring Boot |
| ---- | ---- | ---- |
| （无） | 2026.0.x | 4.2.x |
| **2025.1.0.0** | 2025.1.0 | **4.0.0** |
| 2025.0.0.0 | 2025.0.0 | 3.5.0 |

> [!WARNING]
> **版本错位**：当前仓库基线是 Spring Cloud **2026.0.1** / Boot **4.2.1**，而 Maven Central 上 SCA 最新仍是 **2025.1.0.0**（适配 Cloud 2025.1 / Boot 4.0）。把 SCA 2025.1.0.0 放进 Boot 4.2.1 工程属于跨发布列车组合：Boot 4 的模块化自动配置（如 `spring-boot-*` 拆分）与 Bean 定义变更可能让 SCA 的自动配置不生效或启动失败，必须实测后再上生产。

对应的内部组件版本：

| Spring Cloud Alibaba | Sentinel | Nacos | RocketMQ | SchedulerX | Seata |
| ---- | ---- | ---- | ---- | ---- | ---- |
| 2025.1.0.0 | 1.8.9 | 3.1.1 | 5.3.1 | 1.13.3 | 2.5.0 |
| 2025.0.0.0 | 1.8.9 | 3.0.3 | 5.3.1 | 1.13.1 | 2.5.0 |

> [!NOTE]
> **Boot 版本**：SCA 2025.1.0.0 的 BOM parent 是 `spring-cloud-dependencies-parent:5.0.0`，各 starter POM 编译依赖为 Boot `4.0.0`、Spring Cloud `5.0.0`；它并未追平 Boot 4.2.x。若必须使用 Boot 4.2.1 + Cloud 2026.0.1，应把 Nacos / Sentinel / Seata 当作独立组件按需引入官方客户端，不要假设 SCA starter 一定兼容。

> [!TIP]
> 命名规律：**2025.1.x 分支适配 Boot 4.0 + Cloud 2025.1**，2025.0.x 适配 Boot 3.5 + Cloud 2025.0。SCA 的版本号不跟当前 Spring Cloud 2026.0 同步，选型时先确认目标 Cloud 列车是否有对应 SCA 发布。

<div style="text-align: center;">

![Spring Cloud Alibaba 适配层与版本错位](img/cloud-alibaba-component-map.svg)

</div>

<p style="text-align: center;">图 1. Spring Cloud Alibaba 2025.1.0.0 适配层与版本错位：业务面向 Spring Cloud 契约，SCA 提供 Nacos / Sentinel / Seata / RocketMQ 实现，但最新版仍停留在 Cloud 2025.1 / Boot 4.0 线；Sentinel 的 Feign / Gateway 需另配，Seata 数据源代理在依赖的 Seata starter 中。</p>

## How to Introduce

Spring Cloud Alibaba 以 BOM 形式统一管理各组件版本，不要手工指定子组件版本。下面这组坐标是 **SCA 2025.1.0.0 的配套组合**（Cloud 2025.1 / Boot 4.0），不是本项目 2026.0.1 / Boot 4.2.1 的基线：

```xml
<properties>
    <spring-cloud.version>2025.1.0</spring-cloud.version>
    <spring-cloud-alibaba.version>2025.1.0.0</spring-cloud-alibaba.version>
</properties>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        <dependency>
            <groupId>com.alibaba.cloud</groupId>
            <artifactId>spring-cloud-alibaba-dependencies</artifactId>
            <version>${spring-cloud-alibaba.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

SCA 2025.1.0.0 BOM 内包含的 starter 有：`nacos-config`、`nacos-discovery`、`schedulerx`、`seata`、`sentinel`、`sidecar`、`spring-cloud-starter-bus-rocketmq`、`spring-cloud-starter-stream-rocketmq`。它**不包含** `spring-cloud-starter-dubbo`，也不包含早已停更的阿里云商业 SDK starter（详见后文）。

## Components and Responsibilities

| 组件 | 解决什么 | 常用 starter / 模块 | 对应 Spring Cloud 原生替代 |
| ---- | ---- | ---- | ---- |
| **Nacos Discovery** | 服务注册与发现 | `spring-cloud-starter-alibaba-nacos-discovery` | Eureka / Consul / Zookeeper |
| **Nacos Config** | 集中配置、动态刷新 | `spring-cloud-starter-alibaba-nacos-config` | Spring Cloud Config |
| **Sentinel** | 流量控制、熔断降级、系统自适应保护 | `spring-cloud-starter-alibaba-sentinel`；Gateway 另加 `spring-cloud-alibaba-sentinel-gateway` | Resilience4j |
| **Seata** | 分布式事务（AT / TCC / Saga / XA） | `spring-cloud-starter-alibaba-seata`（数据源代理在依赖的 `seata-spring-boot-starter`） | 无直接对应（自己做 Saga） |
| **RocketMQ** | 消息中间件（含 Stream binder） | `spring-cloud-starter-stream-rocketmq` | Kafka / RabbitMQ binder |
| **SchedulerX** | 分布式任务调度 | `spring-cloud-starter-alibaba-schedulerx` | 无（自建 Quartz 集群） |

## Starter Assembly

同一个“加了 starter”动作，在 2025.1.0.0 里其实有**三条装配入口**：Boot 4 的 `AutoConfiguration.imports`、老式的 `spring.factories`，以及 Spring Cloud Stream 自己的 `META-INF/spring.binders`。排查“依赖加了但 Bean 没生效”时，先看它走的是哪一条。

<div style="text-align: center;">

![SCA starter 装配入口](img/cloud-alibaba-starter-assembly.svg)

</div>

<p style="text-align: center;">图 2. Spring Cloud Alibaba 2025.1.0.0 Starter 装配入口：各组件分别通过 AutoConfiguration.imports、spring.factories 或 Stream spring.binders 注册，注册后还要过容器类型、属性开关与 classpath 条件。</p>

| Starter / 模块 | 注册入口 | 自动配置或关键类 | 装配要点 |
| ---- | ---- | ---- | ---- |
| Nacos Discovery | `AutoConfiguration.imports` | `NacosDiscoveryAutoConfiguration`、`NacosServiceRegistryAutoConfiguration`、`NacosDiscoveryClientConfiguration`、`NacosDiscoveryHeartBeatConfiguration`、`NacosReactiveDiscoveryClientConfiguration`、`NacosConfigServerAutoConfiguration`、`LoadBalancerNacosAutoConfiguration`、`NacosServiceAutoConfiguration`、`NacosDiscoveryEndpointAutoConfiguration`、`UtilIPv6AutoConfiguration` | 共 10 项；自动注册服务、提供阻塞/响应式 `DiscoveryClient`，并接入 Spring Cloud LoadBalancer |
| Nacos Config | `AutoConfiguration.imports` + `spring.factories` | `NacosConfigAutoConfiguration`、`NacosConfigSpringCloudAutoConfiguration`、`NacosConfigEndpointAutoConfiguration`；`NacosConfigDataLocationResolver` / `NacosConfigDataLoader`、`NacosConfigDataMissingEnvironmentPostProcessor` 走 `spring.factories` | 启动期由 ConfigData API 加载；运行期由 `NacosContextRefresher` 注册配置监听 |
| Sentinel | `AutoConfiguration.imports` + `spring.factories` | `SentinelAutoConfiguration`、`SentinelWebAutoConfiguration`、`SentinelWebFluxAutoConfiguration`、`SentinelFeignAutoConfiguration`、`SentinelEndpointAutoConfiguration`；`SentinelApplicationContextInitializer` 走 `spring.factories` | 每个入口各有 `@ConditionalOnClass` / 容器类型 / 属性条件，不是全部无条件装配 |
| Seata | `AutoConfiguration.imports` + `spring.factories` | `SeataRestTemplateAutoConfiguration`、`SeataHandlerInterceptorConfiguration`、`SeataFeignClientAutoConfiguration`、`SeataWebClientAutoConfiguration`、`SeataWebfluxAutoConfiguration`、`ScaSeataSpringFenceAutoConfiguration` | 全部是 XID 透传与入口适配；数据源代理由 `seata-spring-boot-starter:2.5.0` 完成 |
| RocketMQ Stream Binder | `META-INF/spring.binders` | `rocketmq:...RocketMQBinderAutoConfiguration`；`AutoConfiguration.imports` 里只有 `ExtendedBindingHandlerMappingsProviderConfiguration` | 由 Spring Cloud Stream 的 `BinderFactory` 读取 `spring.binders` 后装配 |
| SchedulerX | `AutoConfiguration.imports` 与 `spring.factories` 双写 | `SchedulerxAutoConfigure`、`ShedLockAutoConfigure` | `SchedulerxAutoConfigure` 还要求 `spring.cloud.scheduling.distributed-mode=schedulerx` |

## Nacos Discovery

Nacos Discovery 负责把服务实例注册到 Nacos，并让 Spring Cloud LoadBalancer / `DiscoveryClient` 能读到实例列表。配置前缀是 `spring.cloud.nacos.discovery`，`NacosDiscoveryAutoConfiguration` 与 `NacosServiceRegistryAutoConfiguration` 默认随 starter 生效（`spring.cloud.nacos.discovery.enabled` 缺省为 true）。

关键默认值（来自 `NacosDiscoveryProperties`）：

| 配置项 | 默认值 | 行为说明 |
| ---- | ---- | ---- |
| `watch-delay` | `30000`（毫秒） | `NacosDiscoveryHeartBeatPublisher` 发布 Spring `HeartbeatEvent` 的间隔；只有 Gateway 发现定位器、Spring Boot Admin 或 `spring.cloud.nacos.discovery.heart-beat.enabled=true` 时才创建发布器 |
| `weight` | `1` | 注册实例权重 |
| `group` | `DEFAULT_GROUP` | 注册与发现所在分组 |
| `register-enabled` | `true` | 是否把当前应用注册到 Nacos |
| `instance-enabled` | `true` | 当前实例是否接收流量 |
| `ephemeral` | `true` | 临时实例；进程退出后由 Nacos 心跳过期剔除 |
| `fail-fast` | `true` | 启动期注册失败时是否直接让应用启动失败 |
| `naming-load-cache-at-start` | `"false"` | 启动时是否加载本地 naming 缓存 |
| `failure-tolerance-enabled` | `false` | 注册中心故障时的容错开关，默认关闭 |
| `graceful-shutdown-wait-time` | `10000`（毫秒） | 关闭时先注销实例，再等待这么久才继续销毁容器 |
| `heart-beat-interval` / `heart-beat-timeout` / `ip-delete-timeout` | `null` | 未显式配置时交给 Nacos 客户端默认值 |

优雅下线在 `NacosGracefulShutdownDelegate`：它监听 `ContextClosedEvent`，先调用 `autoServiceRegistration.stop()` 注销实例，再按 `gracefulShutdownWaitTime` 休眠；`supportsAsyncExecution()` 返回 false，所以这段等待是同步的。默认多等 10 秒，压测或滚动发布对关闭耗时有要求时可显式调小，设为 0 则只注销不等待。

服务发现链路中的关键类还有 `NacosWatch`（监听实例变化）、`ServiceCache`（本地服务缓存）、`NacosLoadBalancer` / `NacosLoadBalancerClientConfiguration`（接入 Spring Cloud LoadBalancer）、`NacosDiscoveryHealthIndicator` 与 `NacosDiscoveryEndpoint`（健康检查与 Actuator 端点）。注册中心的原理与一致性模型见 [registry](/docs/CS/Framework/nacos/registry.md)。

## Nacos Config

Nacos Config 在 2025.1 的默认接入方式是 Boot 4 的 `spring.config.import`，不再依赖 `bootstrap.yml` 提前加载。配置前缀为 `spring.cloud.nacos.config`，常用默认值：

| 配置项 | 默认值 | 行为说明 |
| ---- | ---- | ---- |
| `enabled` | `true` | 关闭后 ConfigData 解析与相关自动配置都不生效 |
| `group` | `DEFAULT_GROUP` | 导入语句未写 `group` 时使用 |
| `file-extension` | `properties` | 导入的 dataId 没有扩展名时决定解析器 |
| `timeout` | `3000`（毫秒） | `ConfigService.getConfig()` 拉取超时 |
| `refresh-enabled` | `true` | 该配置源是否参与运行时刷新 |
| `import-check.enabled` | `true` | 未使用 bootstrap 且没有 `spring.config.import=nacos:` 时启动报错 |
| `refresh-behavior` | `ALL_BEANS` | 配置变更后的 `@ConfigurationProperties` 重绑定策略 |

一个最小可用的 `application.yml`：

```yaml
spring:
  application:
    name: my-service
  config:
    import: nacos:my-service.yml?refreshEnabled=true
  cloud:
    nacos:
      config:
        server-addr: 127.0.0.1:8848
        group: DEFAULT_GROUP
```

注意 `nacos:` 后面的 **dataId 必须显式写出**：`NacosConfigDataLocationResolver` 在 dataId 为空时直接抛 `IllegalArgumentException("dataId must be specified")`，并不会自动用 `spring.application.name` 拼一个出来。可选参数包括 `group`、`refreshEnabled`、`preference`（`local` / `remote`，默认 `local`；remote 会把该配置标记为 profile-specific 以获得更高优先级）。如果配置中心暂时不可用又不想阻断启动，用 `optional:nacos:...`。

启动阶段的 `import-check` 逻辑来自 `NacosConfigDataMissingEnvironmentPostProcessor#shouldProcessEnvironment`：

```java
@Override
protected boolean shouldProcessEnvironment(Environment environment) {
    // don't run if using bootstrap or legacy processing
    if (PropertyUtils.bootstrapEnabled(environment) || PropertyUtils.useLegacyProcessing(environment)) {
        return false;
    }
    String prefix = NacosPropertiesPrefixer.getPrefix(environment);
    String configPrefix = prefix + ".config";

    boolean configEnabled = environment.getProperty(
            configPrefix + ".enabled", Boolean.class, true);
    boolean importCheckEnabled = environment.getProperty(
            configPrefix + ".import-check.enabled", Boolean.class,
            true);
    return configEnabled && importCheckEnabled;
}
```

这段代码说明两件事：第一，`bootstrap.yml` 并没有被物理删除——只要启用 bootstrap 或旧式处理，检查就跳过；第二，默认路径下如果 ConfigData 没有 `nacos:` 导入，且 `import-check.enabled` 仍为 true，就会抛 `ImportException` 并提示补 `spring.config.import=nacos:` 或改写 `optional:nacos:`。

配置变更后的刷新链路见下图：

<div style="text-align: center;">

![Nacos Config 加载与刷新流程](img/cloud-alibaba-nacos-config-flow.svg)

</div>

<p style="text-align: center;">图 3. Nacos Config 2025.1 加载与刷新流程：启动期由 ConfigData API 拉取配置，应用就绪后为可刷新的 PropertySource 注册监听；变更事件最终转为 RefreshEvent，按 RefreshBehavior 重绑定配置属性。</p>

几个容易混淆的细节：

- **只有可刷新的配置源会被监听**。`NacosContextRefresher` 在 `ApplicationReadyEvent` 后才注册监听，并跳过 `isRefreshable()` 为 false 的条目；全局 `refresh-enabled=false` 时整条刷新链都不注册。
- **刷新行为有两个枚举值**。`RefreshBehavior.ALL_BEANS` 是默认值，走 Spring Cloud 默认的 `ConfigurationPropertiesRebinder`；设为 `SPECIFIC_BEAN` 时 `NacosConfigSpringCloudAutoConfiguration` 才注册 `SmartConfigurationPropertiesRebinder`，只重绑定受变更 key 影响的 Bean。
- **刷新事件不是直接改 Bean**。Nacos 监听回调先发 `NacosConfigRefreshEvent`，`NacosConfigRefreshEventListener` 再转成 Spring 的 `RefreshEvent`；`@RefreshScope` Bean 的销毁重建仍由 Spring Cloud 上下文刷新机制完成。

配置中心本身的推送机制与长轮询见 [config](/docs/CS/Framework/nacos/config.md) 与 [ConfigServer](/docs/CS/Framework/nacos/ConfigServer.md)。

## Sentinel

`spring-cloud-starter-alibaba-sentinel` 只负责把 Sentinel 的 Servlet / WebFlux / Feign / RestTemplate 适配器和注解切面带给应用，**不是所有客户端都开箱埋点**。配置前缀是 `spring.cloud.sentinel`，自动装配路径随调用入口不同：

| 入口 | 生效条件 | 实际注册的组件 |
| ---- | ---- | ---- |
| Servlet MVC | `@ConditionalOnWebApplication(SERVLET)` + `spring.cloud.sentinel.enabled`（缺省 true）+ `SentinelWebInterceptor` 在 classpath | `SentinelWebAutoConfiguration` 注册 `SentinelWebInterceptor`（通过 `WebMvcConfigurer` 添加拦截器），默认拦截 `/**`，order 为 `Ordered.HIGHEST_PRECEDENCE` |
| Reactive WebFlux | `@ConditionalOnWebApplication(REACTIVE)` + `SentinelReactorTransformer` 在 classpath | `SentinelBlockExceptionHandler`（`@Order(-2)`）与 `SentinelWebFluxFilter`（`@Order(-1)`） |
| OpenFeign | `@ConditionalOnClass({ SphU.class, Feign.class })` + **`feign.sentinel.enabled`** | `SentinelFeignAutoConfiguration` 提供 `SentinelFeign.Builder`；属性缺失时不会替换默认 Feign Builder，调用不会被埋点 |
| RestTemplate | Bean 上标注 `@SentinelRestTemplate` | `SentinelBeanPostProcessor` 扫描注解后给该 Bean 加 `SentinelProtectInterceptor`；未标注的 `RestTemplate` 不会被自动代理 |
| Spring Cloud Gateway | 额外引入 `com.alibaba.cloud:spring-cloud-alibaba-sentinel-gateway`，`spring.cloud.sentinel.scg.enabled` 缺省 true | `SentinelSCGAutoConfiguration` 注册 `SentinelGatewayFilter` 与阻塞处理器；主 Sentinel starter 不包含这套 Gateway 适配 |

也就是说，Feign 需要在配置里显式打开：

```yaml
feign:
  sentinel:
    enabled: true
```

Gateway 则需要额外依赖（版本由 SCA BOM 管理）：

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-alibaba-sentinel-gateway</artifactId>
</dependency>
```

常用默认值：

| 配置项 | 默认值 | 说明 |
| ---- | ---- | ---- |
| `enabled` | `true` | Sentinel 总开关 |
| `eager` | `false` | 是否启动时立即初始化 Sentinel |
| `httpMethodSpecify` | `false` | 资源名是否带 HTTP 方法前缀 |
| `webContextUnify` | `true` | 是否统一 Web 上下文资源名 |
| `port` | `8719` | 本地 Sentinel 控制台通信端口，冲突时自动递增 |
| `dashboard` | 空字符串 | 控制台地址；不配则只在本机生效 |
| `coldFactor` | `"3"` | 冷启动流控的冷却因子 |
| `filter.enabled` | `true` | 是否注册 MVC / WebFlux 入口拦截组件 |
| `filter.order` | `Ordered.HIGHEST_PRECEDENCE` | MVC 拦截器顺序 |
| `filter.urlPatterns` | `/**` | MVC 拦截路径 |
| `charset` | `UTF-8` | 响应字符集 |
| `scg.fallback.responseStatus` | `429` | Gateway 限流回退默认状态码；`fallback.mode` 支持 `response` / `redirect` |

Sentinel 在 2025.1.0.0 中也已切到 Boot 4 默认的 Jackson 3：`SentinelAutoConfiguration` 直接 import `tools.jackson.databind.ObjectMapper`、`tools.jackson.databind.json.JsonMapper` 与 `tools.jackson.dataformat.xml.XmlMapper`。如果项目里还自定义了基于 `com.fasterxml.jackson` 的 Sentinel 序列化器或转换器，升级时会编译失败，需要一起迁移。限流算法与熔断状态机本身见 [流量控制 FlowControl](/docs/CS/Framework/Sentinel/FlowControl.md) 与 [熔断降级 CircuitBreaker](/docs/CS/Framework/Sentinel/CircuitBreaker.md)。

<div style="text-align: center;">

![Sentinel 五条埋点路径](img/cloud-alibaba-sentinel-instrumentation.svg)

</div>

<p style="text-align: center;">图 4. Sentinel starter 2025.1 五条埋点路径与生效条件：MVC / WebFlux 随容器自动装配，Feign 要 feign.sentinel.enabled，RestTemplate 要 @SentinelRestTemplate，Gateway 要额外引入适配模块。</p>

## Seata

Seata 这层最容易被误解：`spring-cloud-starter-alibaba-seata` **不是 Seata 本体**，而是 Spring Cloud 风格的 XID 透传适配层。它的 `AutoConfiguration.imports` 只有 6 项：

- `SeataRestTemplateAutoConfiguration`：给 `RestTemplate` 注入 `SeataRestTemplateInterceptor`；
- `SeataHandlerInterceptorConfiguration`：注册 MVC 的 `SeataHandlerInterceptor`，从请求头读取 `TX_XID` 并绑定到 `RootContext`；
- `SeataFeignClientAutoConfiguration`：替换 Feign 的 `RequestInterceptor`，出站时把 XID 写进请求头；
- `SeataWebClientAutoConfiguration`：注册 `SeataWebClientFilter`，给 `WebClient` 出站请求补 XID 头；
- `SeataWebfluxAutoConfiguration`：注册 `SeataWebFilter`，在 WebFlux 入口绑定与解绑 XID；
- `ScaSeataSpringFenceAutoConfiguration`：SpringFence 的适配配置。

starter POM 的必需依赖是 `seata-spring-boot-starter:2.5.0`、`spring-boot-webclient`、`spring-boot-starter-aspectj` 等；`spring-cloud-starter-openfeign:5.0.0`、`spring-cloud-starter-alibaba-sentinel`、Web / WebFlux starter 都是 `optional`，只有项目自己引入了对应客户端，Feign / MVC / WebFlux 适配配置才会在 classpath 齐全时生效。**`DataSourceProxy`、`undo_log`、分支注册这些 AT 模式核心机制都在依赖的 `seata-spring-boot-starter` 里**，SCA 这一层的源码中没有 `DataSourceProxy` 类，也不会自己去替换应用的 `DataSource` Bean。因此：

- 普通单数据源应用由 `seata-spring-boot-starter` 自动代理数据源并接入全局事务；
- 项目里有多数据源、自定义 `DataSource` 或动态数据源时，要确认每个数据源是否都被 Seata 代理到，否则没被代理的数据源操作不会进入全局事务；
- 响应式场景下 SCA 提供了 `SeataWebFilter` / `SeataWebClientFilter`，但它们仍是在 `filter()` 调用时读写 `RootContext`（ThreadLocal）；Reactor 线程切换后的 XID 传播不能只依赖这两个过滤器，完整响应式事务能力要看 Seata 2.5 自身支持情况。

<div style="text-align: center;">

![Seata XID 透传链路](img/cloud-alibaba-seata-xid-flow.svg)

</div>

<p style="text-align: center;">图 5. Seata starter 2025.1 的 XID 透传与职责边界：SCA 负责入口绑定和出口写头，真正的数据源代理与 undo_log 在 seata-spring-boot-starter 2.5.0 中。</p>

分布式事务的模式差异、TC 协调流程与回滚日志格式见 [Seata](/docs/CS/Framework/Seata/Seata.md)。

## RocketMQ

`spring-cloud-starter-stream-rocketmq` 是 Spring Cloud Stream 的 RocketMQ Binder，不是独立的“RocketMQ 客户端 starter”。它的 POM 依赖 `spring-cloud-stream:5.0.0`、`rocketmq-client:5.3.1`、`rocketmq-acl:5.3.1`、`fastjson2:2.0.58`，在 Boot 4 / Stream 5.0 线里编译。

装配方式比较特殊：`AutoConfiguration.imports` 里只登记了 `ExtendedBindingHandlerMappingsProviderConfiguration`，真正的 Binder 配置 `RocketMQBinderAutoConfiguration` 是通过 `META-INF/spring.binders` 注册的：

```text
rocketmq:com.alibaba.cloud.stream.binder.rocketmq.autoconfigurate.RocketMQBinderAutoConfiguration
```

Spring Cloud Stream 的 `BinderFactory` 读取这份映射后才会加载 `RocketMQBinderAutoConfiguration`，后者注册 `RocketMQMessageChannelBinder` 与 `RocketMQTopicProvisioner`。配置绑定分两层：

- `spring.cloud.stream.rocketmq.binder.*` 对应 `RocketMQBinderConfigurationProperties`，是 Binder 级连接与客户端配置；
- `spring.cloud.stream.rocketmq.*` 对应 `RocketMQExtendedBindingProperties`，下面再分 `bindings.<name>.consumer.*` / `producer.*`，对应 `RocketMQConsumerProperties` / `RocketMQProducerProperties`。

健康检查 `RocketMQBinderHealthIndicator` 受 Boot 的 `management.health.rocketmq.enabled` 控制（缺省开启）。Stream 5.0 的绑定生命周期与消息确认语义见 [Stream](/docs/CS/Framework/Spring_Cloud/Stream.md)。

## SchedulerX

`spring-cloud-starter-alibaba-schedulerx` 把阿里云 SchedulerX 2.0 的 worker 接进 Spring 调度体系，POM 依赖 `schedulerx2-worker:1.13.3`、阿里云 SDK、`shedlock-spring:5.10.0` 与 `shedlock-provider-jdbc-template:5.10.0`。配置前缀是 `spring.cloud.scheduling.schedulerx`。

装配入口同时写在 `AutoConfiguration.imports` 和 `spring.factories` 中，包含 `SchedulerxAutoConfigure` 与 `ShedLockAutoConfigure`。但 `SchedulerxAutoConfigure` 上还有一个**必须显式满足的条件**：

```java
@ConditionalOnProperty(name = SchedulingConstants.SCHEDULING_CONFIG_DISTRIBUTED_MODE_KEY, havingValue = "schedulerx")
```

该条件没有 `matchIfMissing`，所以不配 `spring.cloud.scheduling.distributed-mode=schedulerx` 时，SchedulerX 的 Worker 配置与 Spring 调度适配都不会装配——这是“加了依赖但任务没注册上”的最常见原因。

常用默认值：

| 配置项 | 默认值 | 说明 |
| ---- | ---- | ---- |
| `enabled` | `true` | SchedulerX 开关 |
| `block-app-start` | `true` | 应用启动时是否阻塞等待 Worker 就绪 |
| `sls-collector-enable` | `true` | 是否开启 SLS 日志采集 |
| `share-container-pool` | `false` | 是否复用共享容器线程池 |
| `page-size` | `1000` | 任务拉取分页大小 |
| `enable-heartbeat-log` | `true` | 是否打印心跳日志 |
| `enable-cgroup-metrics` | `false` | 是否采集 cgroup 指标 |
| `port` | `0` | Worker 端口，0 表示由客户端选择 |

## Ecosystem: Gateway and RPC

Spring Cloud Alibaba 主解决“注册 / 配置 / 流控 / 事务 / 消息”这一层；落到南北向流量入口与 RPC 协议，还有两个常被一起提及的阿里系项目。

### Higress (Cloud-Native Gateway)

Higress 是阿里巴巴开源、基于 Envoy 的云原生 API 网关（CNCF 沙箱项目），与 Nacos 服务发现、Dubbo、Kubernetes 深度集成。在 K8s 环境里它常作为**融合网关**——一个网关同时承担流量网关（替代 Nginx Ingress）与微服务网关（对接 Nacos 服务名做路由、限流、灰度），并可与 Spring Cloud Gateway 互为替代：传统虚拟机 + Spring Cloud 技术栈用 [gateway](/docs/CS/Framework/Spring_Cloud/gateway.md)，K8s 原生环境优先 Higress。

### Dubbo (RPC Framework)

Dubbo 是阿里的高性能 Java RPC 框架，2025.1 的 SCA BOM 中**已不再包含** `spring-cloud-starter-dubbo`（`com.alibaba.cloud` 下该坐标停留在 2021.1）；Dubbo 侧现在使用 `org.apache.dubbo:dubbo-spring-boot-starter`，通过 `dubbo-registry-nacos` 等注册中心适配接入 Nacos（见 [Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md)），不再由 SCA BOM 统一管理。选型上它与 OpenFeign / RestTemplate 是不同风格的 RPC（Dubbo 用 Triple / gRPC 私有协议、强调服务治理），二者一般不同时作为主调用方式。

> [!WARNING]
> **商业云 SDK 已不在主 BOM**。早期（2.2.x 及以前）的 `spring-cloud-starter-alicloud-oss` / `-sms` 等阿里云商业 SDK starter 已停止维护，Maven Central 停留在 `2.2.0.RELEASE`（6 年以上），**不在 2025.x 的 `spring-cloud-alibaba-dependencies` 里**，直接引用会因找不到版本而解析失败。需要 OSS / SMS 等能力时，直接引入阿里云官方 SDK（`com.aliyun` / `alibabacloud` 坐标），不要通过 Spring Cloud Alibaba 的 BOM 管理。

## Upgrading to 2025.1.0.0

这一代同步拥抱了 Boot 4 + Cloud 2025.1。下面只列能从 2025.1.0.0 源码直接核对到的变化与迁移点：

### 1. ConfigData Becomes the Default Loading Path

`bootstrap.yml` 不是被物理删除，而是默认路径切到了 `spring.config.import`。`NacosConfigDataMissingEnvironmentPostProcessor` 在启用 bootstrap 或 legacy processing 时会跳过检查；默认路径下 `import-check.enabled=true`，缺 `spring.config.import=nacos:` 会启动失败。迁移时把引导配置搬进 `application.yml`，并从 POM 移除 `spring-cloud-starter-bootstrap`，或者显式写 `optional:nacos:` / 关闭检查作为过渡。

### 2. Sentinel Moves to Jackson 3

`SentinelAutoConfiguration` 改为 import `tools.jackson.databind.*` 与 `tools.jackson.dataformat.xml.*`。直接引用 `com.fasterxml.jackson` 内部类或自定义 `Converter` / `Serializer` 的代码需要一起改到 Jackson 3 包名。

### 3. Nacos Config Refresh Behavior

`RefreshBehavior` 提供 `ALL_BEANS`（默认）与 `SPECIFIC_BEAN` 两种策略；后者才注册 `SmartConfigurationPropertiesRebinder`，按变更 key 精确重绑定。配置源本身通过 `refresh-enabled`（导入参数或全局配置）决定是否注册监听。

### 4. Seata Adds WebFlux / WebClient Adapters

SCA Seata starter 新增了 `SeataWebfluxAutoConfiguration` 与 `SeataWebClientAutoConfiguration`，为 WebFlux 入口和 WebClient 出口补 XID 透传。但 `RootContext` 仍是 ThreadLocal，数据源代理也仍由 `seata-spring-boot-starter:2.5.0` 提供；不要把“多了响应式过滤器”等同于“响应式事务已经完整可用”。

### 5. Auto-Configuration Aligns with Boot 4

各 starter 改为按 Boot 4 的模块化自动配置与健康检查 API 编译（例如 RocketMQ Binder 使用 `org.springframework.boot.health.autoconfigure.contributor.ConditionalOnEnabledHealthIndicator`），并依赖 Spring Cloud Stream `5.0.0`。这也意味着它们与 Cloud 2026.0.x / Boot 4.2.x 没有官方对应关系。

## Common Pitfalls

| 现象 | 根因 | 处理 |
| ---- | ---- | ---- |
| 启动报 `ImportException`，提示缺 `nacos:` 条目 | 默认 ConfigData 路径下 `import-check.enabled=true`，但没写 `spring.config.import` | 补 `spring.config.import=nacos:<dataId>`；不强依赖配置中心时用 `optional:nacos:`；过渡期可设 `import-check.enabled=false` |
| 引入 Sentinel starter 后 Feign 调用没有流控/降级 | `SentinelFeignAutoConfiguration` 受 `feign.sentinel.enabled` 条件控制 | 配置 `feign.sentinel.enabled=true` |
| RestTemplate 没有 Sentinel 资源 | 只对标注 `@SentinelRestTemplate` 的 Bean 注入拦截器 | 在 `@Bean` 方法上加 `@SentinelRestTemplate` |
| Gateway 路由没有 Sentinel 过滤链 | 主 Sentinel starter 不含 Gateway 适配 | 额外引入 `spring-cloud-alibaba-sentinel-gateway` |
| 全局事务回滚不生效、看不到 undo_log | SCA starter 本身不代理数据源；多数据源 / 自定义数据源可能没被 Seata 代理 | 确认 `seata-spring-boot-starter` 已代理每个数据源，多数据源逐一手工代理 |
| SchedulerX 任务没有初始化 | 没配 `spring.cloud.scheduling.distributed-mode=schedulerx`，自动配置条件不匹配 | 显式配置该属性并核对 Worker 启动日志 |
| 应用关闭多花约 10 秒 | Nacos 优雅下线默认先注销再等待 10 秒 | 按需调小 `spring.cloud.nacos.discovery.graceful-shutdown-wait-time` |
| 在 Boot 4.2.1 + Cloud 2026.0.1 上启动失败或自动配置不生效 | SCA 2025.1.0.0 仅适配 Cloud 2025.1 / Boot 4.0 | 对齐版本列车，或改用各组件独立客户端并自行装配 |

## Selection Recommendations

| 场景 | 建议 |
| ---- | ---- |
| 已经深度使用 K8s | 服务发现可以直接用 K8s Service + Ingress，不必再上 Nacos discovery；配置则仍可用 Nacos Config 或 ConfigMap |
| 需要“注册 + 配置 + 动态规则”一体化控制台 | Nacos + Sentinel 的组合体验最好：规则可托管到 Nacos 持久化，控制台可视化 |
| 只要熔断限流、不想引中间件 | 直接用 [Resilience4j](/docs/CS/Framework/Spring_Cloud/Resilience4j.md)，无中心化依赖 |
| 强一致跨服务事务 | 优先考虑**能不能用事件 + 幂等 + 补偿规避**；确实绕不开才上 Seata（AT 模式对数据库有侵入） |
| RPC 而非 REST | 另有一条线：[Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md)，服务治理模型与 Spring Cloud 不同，二者一般不同时作为主 RPC |
| 已在 Spring 原生生态 | 不必为了“国产化”替换：Eureka/Consul/Config/Resilience4j 与这套组件在这层是等价可替代关系 |

最后一点值得强调：**这一层的技术选型是低风险可替换的**。它只影响接入方式，不侵入业务代码——只要业务依赖的是 Spring Cloud 的抽象而非具体实现，换是哪一套组件都不需要改业务代码。反过来，如果换组件要改一堆业务代码，说明抽象被打破了，那才是真正的技术债。

## Links

- [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md)
- [Nacos](/docs/CS/Framework/nacos/Nacos.md)
- [Sentinel](/docs/CS/Framework/Sentinel/Sentinel.md)
- [Seata](/docs/CS/Framework/Seata/Seata.md)
- [RocketMQ](/docs/CS/MQ/RocketMQ/RocketMQ.md)
- [Higress](/docs/CS/Framework/Higress/Higress.md)

## References

1. [Spring Cloud Alibaba 版本发布说明（官方）](https://sca.aliyun.com/en/docs/2025.x/overview/version-explain)
2. [Spring Cloud Alibaba 项目主页](https://sca.aliyun.com/)
3. [Spring Cloud Alibaba GitHub 源码](https://github.com/alibaba/spring-cloud-alibaba)
4. [Spring Boot Externalized Configuration / Config Data](https://docs.spring.io/spring-boot/reference/features/external-config.html)
5. [Spring Boot 4.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)