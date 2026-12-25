## Introduction

Spring Cloud 不是「给 Spring Boot 加一个 jar」，而是把分布式系统的一组通用原语——**配置、注册发现、负载均衡、熔断限流、网关、声明式调用、消息、契约测试**——各自做成独立的子项目，再用一层 Commons 抽象把「业务写法」和「中间件实现」隔开。它的形状由这个约束推出来：业务代码只依赖接口，换注册中心、换成配置中心、换容错库时改动尽量收敛到依赖与配置。

| 设计 | 带来的直接后果 |
| :-- | :-- |
| Commons 抽象：`DiscoveryClient` / `ServiceInstance` / `ServiceRegistry` | 注册中心可换（Eureka / Consul / Nacos / ZooKeeper），业务只依赖接口；自动注册与 `/actuator/serviceregistry` 也挂在这层 |
| `ReactiveLoadBalancer` + `ServiceInstanceListSupplier` | 「选哪个实例」与「实例列表从哪来、怎么缓存」正交；每个服务名有独立子上下文 |
| 建在 Boot `Environment` 之上的 Config Data / `PropertySourceLocator` | 配置中心只是往 `Environment` 加节点，与 Boot 的绑定、`@ConfigurationProperties`、刷新机制共用一套规则 |
| 网关 = 路由断言 + 过滤器链（WebFlux 或 WebMVC 两套 flavor） | 鉴权、限流、改写等入口横切沉到网关；5.x 把两套实现拆成独立 starter 与配置根 |
| `CircuitBreakerFactory` / 装饰器 | 容错实现可插拔（Resilience4j / Sentinel / Framework 7 内建 retry），业务方法签名不变 |
| OpenFeign 接口代理 | 接口就是 HTTP 契约，运行期是 JDK 动态代理 + 拦截器责任链，编译期无感 |

> [!NOTE]
> **基线（2026-12-23 按 Maven Central 与 BOM 核对）：Spring Cloud 2026.0.1（代号 Paddington），子项目统一 5.1.1，基于 Spring Boot 4.2.1 / Framework 7.1.1。** 上一代 2025.1.6（Oakwood，子项目 5.0.x）基于 Boot 4.0.11，仍在维护但只建议修 bug 用。本页的版本口径以此为准；各专题页写于 5.0.x 一代的源码细节不逐条改写，增量记在 [Version Changes](#version-changes)。

| Release Train | 代号 | 对应 Boot | 子项目版本 | 状态（2026-12） |
| :-- | :-- | :-- | :-- | :-- |
| **2026.0.x**（2026.0.1） | Paddington | **4.2.x**（2026.0.1 → 4.2.1） | **5.1.x**（commons / config / gateway / openfeign / circuitbreaker / stream … 均 5.1.1） | 当前 |
| 2025.1.x（2025.1.6） | Oakwood | 4.0.x（2025.1.6 → 4.0.11） | 5.0.x（commons 5.0.6、config 5.0.8、gateway 5.0.6、openfeign 5.0.4） | 维护 |
| 2025.0.x | Northfields | 3.5.x | 4.3.x | OSS 支持已结束 |
| 2024.0.x | Moorgate | 3.4.x | 4.2.x | OSS 支持已结束 |

> [!TIP]
> 配版本记住一句话：**看 release train，不看子项目号猜**。2026.0.1 的 `spring-cloud-dependencies` 把 `openfeign` 锁到 5.1.1，而它内部的 `spring-cloud-openfeign-dependencies` 又把 `feign.version` 锁到 13.17——「openfeign 5.1.1 对应 2025.1 列车」是常见笔误，它对应的是 2026.0（Paddington）。

读之前先校准几处最容易错位的直觉：

- **配置列车不能跨代**：2026.0 只配 Boot 4.2.x，2025.1 只配 Boot 4.0.x；把 Cloud 2026.0 装到 Boot 4.1 上，自动配置类与 API 会以各种「找不到方法」的方式炸在启动期。
- **`bootstrap.yml` 自 2020.0 起默认不再加载**：`spring.config.import=configserver:` / `optional:configserver:` 才是现行入口；要旧行为得显式加 `spring-cloud-starter-bootstrap`。
- **`spring.cloud.gateway.routes` 在 Gateway 5.x 静默失效**：WebFlux flavor 用 `spring.cloud.gateway.server.webflux.routes`，Servlet flavor 用 `spring.cloud.gateway.server.webmvc.routes`，starter 也换了名字。
- **LoadBalancer 是客户端负载均衡**：调用方拉实例列表、在本地选一个，不是网关的「转发」。自定义 LB 配置类不要放在 `@ComponentScan` 路径下，否则会变成全局配置，破坏按服务隔离的子上下文。
- **Eureka 心跳正常 ≠ 实例可用**：续约只证明客户端进程还活着；慢 SQL、线程池打满时心跳照发，实例在注册中心里依然是 UP。
- **`@RefreshScope` 刷新不是「立刻重建」**：刷新只清 Scope 缓存，Bean 在下一次被访问时才重建；没人调用就不会重建，也不能指望它刷新 `DataSource` 这类难以重建的 Bean。
- **`@LoadBalanced` 只对模板类生效**：`RestTemplate` / `RestClient.Builder` / `WebClient.Builder` 的拦截器注入；普通 `WebClient` 或手写 HTTP 调用不走 LB。
- **Netflix 遗留栈的替代关系**：Ribbon → Spring Cloud LoadBalancer；Hystrix → Resilience4j / Sentinel；Zuul 1 → Spring Cloud Gateway；Sleuth → Micrometer Tracing。**Eureka 不是遗留**，它仍是现行 `spring-cloud-netflix-eureka-client` 模块。
- **Feign 5.x 的熔断没有 `HystrixTargeter`**：5.1.1 里走 `FeignCircuitBreakerTargeter` + `FeignCircuitBreaker.Builder`，经 `CircuitBreakerFactory` 接入 Resilience4j / Sentinel / Framework 7 retry 实现。

## Source Baseline

- 本机没有 Spring Cloud 5.x 的源码树，**本页不做逐行源码引证**；版本与对应关系取自 Maven Central 的 `spring-cloud-dependencies` 2026.0.1 / 2025.1.6 与 `spring-cloud-openfeign-dependencies` 5.1.1 的 POM，以及 2026-12 的 Spring 官方发布公告。
- 专题页的源码引证原则上以 5.1.1 为基线，各页页头会声明自己的核对基线（少数页面仍按 5.0.x 复核，差异由本页「Version Changes」补充）；Feign 四册（[Contract](/docs/CS/Framework/Spring_Cloud/Feign/Contract.md)、[Proxy](/docs/CS/Framework/Spring_Cloud/Feign/Proxy.md)、[Invocation](/docs/CS/Framework/Spring_Cloud/Feign/Invocation.md)、[SpringCloudIntegration](/docs/CS/Framework/Spring_Cloud/Feign/SpringCloudIntegration.md)）基于 `spring-cloud-openfeign` 5.1.1 与 Feign 13.17，属于当前基线。
- 各专题页里出现的 `spring-cloud-starter-gateway`（旧名）、`spring.cloud.gateway.routes`（旧配置根）、`HystrixTargeter`（已删除）属于历史写法，以本页 [Version Changes](#version-changes) 与 [API Gateway](#api-gateway) 的现行写法为准。

## Quick Start

一个由「注册发现 + 声明式调用 + 熔断」组成的最小消费者（Maven 示意）：

```xml
<properties>
  <spring-cloud.version>2026.0.1</spring-cloud.version>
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
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
  </dependency>
</dependencies>
```

```java
@SpringBootApplication
@EnableFeignClients
public class OrderApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }
}

@FeignClient(name = "inventory-service")
public interface InventoryClient {

    @GetMapping("/stock/{sku}")
    Stock stock(@PathVariable("sku") String sku);
}
```

```yaml
spring:
  application:
    name: order-service
  cloud:
    openfeign:
      circuitbreaker:
        enabled: true
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

三件事值得注意：

1. `@FeignClient(name = "inventory-service")` 不带 `url` 时，调用会走「服务名 → 实例列表 → LoadBalancer → 选一个实例」；带 `url` 则绕过注册发现与负载均衡，两种模式不要混着排查。
2. `spring.cloud.openfeign.circuitbreaker.enabled=true` 打开后，Feign 代理外层包上 `FeignCircuitBreakerTargeter` 的 `InvocationHandler`；没开熔断时调用链里没有这一层。
3. 消费方的注册由 `spring-cloud-starter-netflix-eureka-client` 自动完成；如果 `eureka.client.register-with-eureka=false`，它只拉列表不注册。

## Architecture

Spring Cloud 的组件可以按「请求路径 / 控制面 / 运行时」三层来看。同一层里并列的卡片不是顺序调用，按列对齐才能看出谁替谁供数据。

<div style="text-align: center;">

![Spring Cloud 的组件地图](img/cloud-component-map.svg)

</div>

<p style="text-align: center;">图 1. Spring Cloud 的组件地图：琥珀与蓝是请求路径（边界网关、调用链装饰），绿是控制面（实例列表与配置从哪来），紫是可观测与运行时。</p>

| 能力 | Commons 抽象 | 默认 / 推荐实现 | 其它实现 |
| :-- | :-- | :-- | :-- |
| 服务发现 | `DiscoveryClient` / `ReactiveDiscoveryClient` / `ServiceRegistry` | Eureka Client | Consul、ZooKeeper、Nacos |
| 配置中心 | `PropertySourceLocator` / Config Data Loader | Config Server + Config Client | Consul KV、ZooKeeper、Nacos Config |
| 负载均衡 | `ReactiveLoadBalancer` / `ServiceInstanceListSupplier` | Spring Cloud LoadBalancer（默认轮询） | 曾 Ribbon（已移除） |
| 熔断限流 | `CircuitBreakerFactory` / `CircuitBreaker` | Resilience4j 2.4.x（或 Framework 7 内建 retry 实现） | Sentinel |
| API 网关 | Route / Predicate / Filter | Spring Cloud Gateway 5.1（WebFlux / WebMVC 两套 flavor） | Zuul 1（已移除） |
| 声明式 RPC | OpenFeign | OpenFeign 5.1.1 + Feign 13.17 | RestClient / RestClient.Builder + `@LoadBalanced`、WebClient |
| 消息 | `Binder` / `StreamBridge` | Spring Cloud Stream 5.1（Kafka / Rabbit Binder） | RocketMQ Binder（Alibaba） |
| 链路追踪 | Observation / Micrometer Tracing | Micrometer Tracing | Sleuth（Boot 2.x 遗留） |
| 契约测试 | Spring Cloud Contract | Contract 5.1.1 | — |

## Startup and Shutdown

注册与配置两条线都发生在 Boot 启动的后半段，但先后不同：**配置线更早**（`Environment` 准备阶段就导入远程配置），**注册线更晚**（Web 容器已经能接流量之后才宣布自己上线）。

<div style="text-align: center;">

![启动期的两条并行线](img/cloud-startup.svg)

</div>

<p style="text-align: center;">图 2. 启动期的两条并行线：左列是注册线（WebServerInitializedEvent → 注册 → 下线），右列是配置线（导入 → 绑定 → 刷新）。</p>

- **为什么要等 `WebServerInitializedEvent`**：容器没起来就注册，网关或调用方会把请求打到还没监听的端口；监听该事件是 `AbstractAutoServiceRegistration` 的默认做法。
- **下线要分两步**：先把实例状态置为 `OUT_OF_SERVICE` 或从注册中心摘除，让调用方先淘汰掉实例；等请求排空、在途调用结束后再停进程（配合 Boot 的优雅停机）。
- **顺序错了会丢配置**：在 `ApplicationContextInitializer` 或早于 Config Data 的自定义逻辑里读远程配置，会拿到空值；配置中心相关逻辑要等 `prepareEnvironment` 完成。

## Service Discovery

服务发现由「读侧接口、写侧接口、自动注册接线」三块组成，注册中心的选型只替换实现，不改变业务代码。这三块都落在 Commons 的共享抽象里，完整契约、`NamedContextFactory` 子上下文与刷新机制见 [Spring Cloud Commons](/docs/CS/Framework/Spring_Cloud/Commons.md)。

### DiscoveryClient

`DiscoveryClient` 是读侧抽象：`getInstances(serviceId)` 返回 `List<ServiceInstance>`，`getServices()` 列服务名，`description()` 供端点展示；响应式栈对应 `ReactiveDiscoveryClient`。`ServiceInstance` 只有 host、port、secure、instanceId、metadata 这几个字段——**实例列表是调用方本地的一份缓存**，LoadBalancer 的 `ServiceInstanceListSupplier` 再从它上面叠缓存与过滤。

### ServiceRegistry

`ServiceRegistry` 是写侧抽象：`register(Registration)`、`deregister(Registration)`；`Registration` 带 status（`UP` / `OUT_OF_SERVICE` / `DOWN`）。Eureka 的 `EurekaServiceRegistry`、Nacos 的 `NacosServiceRegistry`、Consul 的 `ConsulServiceRegistry` 都实现这个接口。当前状态由 `ServiceRegistryEndpoint`（`/actuator/serviceregistry`）暴露与修改，改状态后多数客户端的 `ServiceInstanceListSupplier` 会按 status 过滤掉不可用实例。

### AbstractAutoServiceRegistration

`AbstractAutoServiceRegistration` 把「Web 容器已启动」翻译成「向注册中心注册」：监听 `WebServerInitializedEvent` → `bind(WebServerInitializedEvent)` → `start()` → 发布 `InstancePreRegisteredEvent` → `ServiceRegistry.register(...)` → 发布 `InstanceRegisteredEvent`。`spring.cloud.service-registry.auto-registration.enabled=false` 可关闭，`autoStartup` 默认 `true`。

- Eureka 的子类是 `EurekaAutoServiceRegistration`，Nacos 是 `NacosAutoServiceRegistration`，Consul 是 `ConsulAutoServiceRegistration`；它们只覆写「往哪注册、带什么元数据」，主流程在抽象类里。
- 注册失败的处理：默认只打日志不阻断启动，但实例不会出现在注册中心；生产环境要盯 `InstanceRegisteredEvent` 之后的日志与 `/actuator/health`。
- 注册中心页：[Eureka](/docs/CS/Framework/eureka/README.md)、[Consul](/docs/CS/Framework/Spring_Cloud/Consul.md)；组件原理解析见 [Nacos](/docs/CS/Framework/nacos/Nacos.md)。

## Cloud Configuration

配置中心的核心动作只有一个：**在 `Environment` 准备好之后、容器刷新之前，把远程 `PropertySource` 插入属性链**。Config Client、Consul KV、Nacos Config 都是这一件事的不同实现。

- **接入方式**：`spring.config.import=configserver:`（允许缺失写 `optional:configserver:`）；`spring.cloud.config.uri` / `discovery.enabled=true` 定位配置服务器。Boot 2.4 起的 Config Data API 在 `prepareEnvironment` 阶段调用 `ConfigDataLoader`，比旧 bootstrap 上下文更早、更可控。
- **Config Server 侧**：`@EnableConfigServer` 暴露 `/{application}/{profile}/{label}` 的 Environment 表示（JSON / YAML / properties）；后端可以是 Git、JDBC、Vault、本地文件，`label` 对应分支或版本。Server 与 Client 的细节见 [Config](/docs/CS/Framework/Spring_Cloud/Config.md)。
- **绑定与刷新**：远程属性进 `Environment` 后，`@ConfigurationProperties` 与 `@Value` 照 Boot 规则绑定；运行期刷新由 `/actuator/refresh` 或配置中心推送触发 `ContextRefresher`——重建 `Environment`、清 `@RefreshScope` 缓存，Bean 在下次访问时重建（启动时 `RefreshScope` 默认 `eager=true` 会预实例化）。刷新细节见 [Spring Cloud Commons](/docs/CS/Framework/Spring_Cloud/Commons.md?id=configuration-refresh)。
- **刷新的边界**：`@RefreshScope` 不能刷新难以重建的 Bean（`DataSource`、`ExecutorService`）；把 `@Configuration` 标成 `@RefreshScope` 期望其内部 `@Bean` 全部刷新并不可靠，动态配置请放进 `@ConfigurationProperties` + `@RefreshScope` 的 Bean。
- **批量推送**：`ContextRefresher` 只影响当前实例；多实例广播由 Spring Cloud Bus 完成（`RefreshRemoteApplicationEvent`），**2026.0 起 Bus 已并入 Spring Cloud Stream**，不再作为独立集成链路。
- **三种实现怎么选**：[Config](/docs/CS/Framework/Spring_Cloud/Config.md)（自建 Git + 审核流程）、[Consul](/docs/CS/Framework/Spring_Cloud/Consul.md)（配置与服务目录同一套 Raft）、[Alibaba](/docs/CS/Framework/Spring_Cloud/Alibaba.md)（Nacos Config，namespace / group / 灰度发布能力最完整）。

## Kubernetes

Spring Cloud Kubernetes 不引入新的注册中心或配置中心，而是把 **Kubernetes API Server 当注册中心与配置中心**：discovery 读 `Service` + `Endpoints`（或 `EndpointSlice`），配置线通过 Config Data 的 `spring.config.import=kubernetes:` 读 `ConfigMap` / `Secret`，reload 监听变更后触发刷新或重启，选主用 `ConfigMap`（不是 `Lease`）。

- **两套客户端二选一**：官方 `spring-cloud-starter-kubernetes-client-all` 或 Fabric8 `spring-cloud-starter-kubernetes-fabric8-all`；同时引入会触发条件互斥。
- **平台检测是前提**：环境变量 `KUBERNETES_SERVICE_HOST` + `KUBERNETES_SERVICE_PORT` 成对出现才自动判定为 K8s，也可用 `spring.main.cloud-platform=kubernetes` 强制指定。
- **两个默认容易踩**：`spring.cloud.kubernetes.secrets.enabled` 默认 `false`（不读 Secret）；`spring.cloud.kubernetes.reload.enabled` 默认 `false`（配置变了不刷新）。
- **负载均衡两种模式**：`spring.cloud.kubernetes.loadbalancer.mode=POD`（默认，选 Pod IP）或 `SERVICE`（走 Service DNS，实际由 kube-proxy 负载均衡）。
- 机制、属性默认值、RBAC 与排错顺序见 [Spring Cloud Kubernetes](/docs/CS/Framework/Spring_Cloud/Kubernetes.md)。

## RPC

Spring Cloud 的声明式 RPC 默认是 OpenFeign；它把「一个带注解的 Java 接口」在启动期变成 JDK 动态代理，在运行期让每次方法调用走完一次串联了负载均衡与熔断的 HTTP 往返。

<div style="text-align: center;">

![一次 OpenFeign 调用的责任链](img/cloud-call-path.svg)

</div>

<p style="text-align: center;">图 3. 一次 OpenFeign 调用的责任链：左列是调用方进程内的顺序步骤，右列是每一步依赖的外部输入与常见坑。</p>

- **启动期**：`FeignClientsRegistrar` 扫描 `@EnableFeignClients` 指定的包，为每个 `@FeignClient` 注册 `FeignClientFactoryBean`；`FeignClientFactory`（基于 Commons 的 `NamedContextFactory`）按客户端名创建子上下文，`ReflectiveFeign` 生成代理对象并组装 `MethodInterceptor` 链。
- **运行期**：代理 → `MethodInterceptor` 链（可改写或短路）→ `SynchronousMethodHandler` 生成 `RequestTemplate` → `FeignBlockingLoadBalancerClient` 把服务名换成选中实例的 `host:port` → 熔断包装（`FeignCircuitBreakerTargeter`，开启时）→ `Client.execute` → `ResponseHandler` 解码 / `ErrorDecoder` 处理非 2xx。
- **契约与代理**：`Contract` 把 MVC 注解解析成 `MethodMetadata`，`ReflectiveFeign` 负责代理生成与桥接方法处理，`Invocation` 承载重试与拦截链，Spring Cloud 集成层负责扫描、子上下文、LB 与熔断。
- **版本基线**：5.1.1 里 `HystrixTargeter` 已不存在，熔断 Targeter 是 `FeignCircuitBreakerTargeter`；`Contract.Default` 已是空壳，默认走 `DefaultContract`。
- **替代方案**：非声明式场景用 `RestClient` / `RestClient.Builder`（Framework 7.1 已弃用 `RestTemplate`）；两者共享拦截器与消息转换器，LB 机制相同。Feign 子页见 [Contract](/docs/CS/Framework/Spring_Cloud/Feign/Contract.md)、[Proxy](/docs/CS/Framework/Spring_Cloud/Feign/Proxy.md)、[Invocation](/docs/CS/Framework/Spring_Cloud/Feign/Invocation.md)、[SpringCloudIntegration](/docs/CS/Framework/Spring_Cloud/Feign/SpringCloudIntegration.md)，总览见 [Feign](/docs/CS/Framework/Spring_Cloud/Feign.md)。

## Load Balancer

Spring Cloud LoadBalancer 是 Ribbon 的替代品（2020.0 起默认），建立在 Reactor 之上，契约接口是 `ReactiveLoadBalancer<ServiceInstance>`：`choose(request)` 返回 `Response<ServiceInstance>`，默认实现是 `RoundRobinLoadBalancer`，另有 `RandomLoadBalancer`。

- **实例列表从哪里来**：`ServiceInstanceListSupplier` 是一条可组合的链——`DiscoveryClientServiceInstanceListSupplier` 拉 `DiscoveryClient`，`CachingServiceInstanceListSupplier` 叠缓存（classpath 有 Caffeine 就用 Caffeine，默认 TTL 35s），再按需叠加 `ZonePreferenceServiceInstanceListSupplier`、`HealthCheckServiceInstanceListSupplier`（主动健康检查，不是默认开启）。
- **按服务名隔离**：每个服务名对应一个 `SpringClientFactory` 子上下文，配置互不影响；自定义 `@LoadBalancerClients` / `@LoadBalancerClient` 配置类**不能放在 `@ComponentScan` 覆盖的包里**，否则会变成所有服务的默认配置。
- **接入方式**：Feign 走 `FeignBlockingLoadBalancerClient`；`RestTemplate` 用 `@LoadBalanced` 注解的 Bean；`WebClient` 用 WebClient 侧的负载均衡过滤器；`/actuator/loadbalancer` 可查看实例供应者与缓存状态。
- **重试边界**：LB 层重试由 `RetryLoadBalancerInterceptor` 等控制，只对幂等的 GET 类请求开启；Feign 自己的 `Retryer`、Framework 7 `@Retryable` 与 LB 重试不要叠三层。
- **迁移对照**：Ribbon 的 `ILoadBalancer` / `IRule` 已随 2020.0 移除，见 [Ribbon](/docs/CS/Framework/Spring_Cloud/Ribbon.md) 的历史实现；现行机制见 [LoadBalancer](/docs/CS/Framework/Spring_Cloud/LoadBalancer.md)。

## Circuit Breaker

Spring Cloud CircuitBreaker 定义 `CircuitBreakerFactory` / `CircuitBreaker` 抽象，把「熔断、限流、重试、舱壁、超时」这些容错能力包装成可替换实现；业务侧用 `@CircuitBreaker(name = "xxx", fallbackMethod = "...")` 或 `CircuitBreakerFactory.create("xxx")`。

- **三个实现**：Resilience4j（`spring-cloud-starter-circuitbreaker-resilience4j`，2026.0 对应 Resilience4j 2.4.x、2025.1 对应 2.3.0）、Sentinel（经 [Spring Cloud Alibaba](/docs/CS/Framework/Spring_Cloud/Alibaba.md)）、以及 2025.1 起新增的「直接基于 Framework 7 内建 retry」的轻量实现。`spring-cloud-circuitbreaker-spring-retry` 已进入维护状态。
- **状态机**：CLOSED 正常放行并统计；OPEN 快速失败（抛 `CallNotPermittedException` 或走 fallback）不再打下游；`waitDurationInOpenState` 后进入 HALF_OPEN 放行少量试探，成功回 CLOSED，失败重新 OPEN。
- **代理顺序**：基于 Spring AOP 的 `@CircuitBreaker` 与 `@Retry`、`@Bulkhead`、`@RateLimiter` 共存时，`@Order` 值越小越靠外层——重试放在熔断外层会把每次重试都算成一次新调用，容易放大流量；常见顺序是 Retry 在内、CircuitBreaker 在外，或只用一层。
- **超时怎么配**：`TimeLimiter`（熔断侧）与 HTTP 的 connect / read 超时要明确大小关系。常见配法是 HTTP 超时略短于 TimeLimiter，让真实超时先被熔断器统计；反过来 TimeLimiter 更短时由熔断器先超时走 fallback，但被占住的线程不一定立刻释放。
- **熔断 ≠ 限流 ≠ 降级**：熔断保护调用方不被拖垮，限流保护自身或下游的容量，降级是 fallback 里返回的兜底值，三者经常同时配但要分别设阈值。实现细节见 [Resilience4j](/docs/CS/Framework/Spring_Cloud/Resilience4j.md)；遗留的 [Hystrix](/docs/CS/Framework/Spring_Cloud/Hystrix.md) 已停止开发；Sentinel 规则见 [Sentinel](/docs/CS/Framework/Sentinel/Sentinel.md)。

## API Gateway

Spring Cloud Gateway 是现行 API 网关实现；Gateway 5.x（2025.1 Oakwood 起）把网关拆成两套独立 flavor，一个应用只能选其一。

| flavor | 运行时 | starter | 路由配置根 |
| :-- | :-- | :-- | :-- |
| 响应式（WebFlux） | Reactor Netty，事件循环 | `spring-cloud-starter-gateway-server-webflux` | `spring.cloud.gateway.server.webflux.routes` |
| Servlet（WebMVC） | Tomcat，阻塞模型 | `spring-cloud-starter-gateway-server-webmvc` | `spring.cloud.gateway.server.webmvc.routes` |

- **请求怎么走**：`RoutePredicateHandlerMapping` 按 `RouteLocator` 里的断言（host / path / method / header / query / weight）匹配出 `Route` → `FilteringWebHandler` 把该路由的 `GatewayFilter` 与全局 `GlobalFilter` 按 `@Order` 合成一条链 → 由 `NettyRoutingFilter` / `WebClientHttpRoutingFilter` 转发；`lb://service-name` 由内置的负载均衡过滤器解析成选中实例。
- **过滤器的两个层级**：`GatewayFilter` 只作用于命中的路由（改写路径、加 header、限流、重试），`GlobalFilter` 对所有路由生效（鉴权、日志、追踪、CORS）；写自定义过滤器时不要在 `filter()` 里阻塞（WebFlux flavor）。
- **动态路由**：把 `routes` 放在配置中心并用 `@RefreshScope` / `RefreshRoutesEvent` 刷新 `RouteLocator`；或者用 `RouteDefinitionRepository` 自定义存储。
- **升级必改**：旧 artifact `spring-cloud-starter-gateway` / `spring-cloud-starter-gateway-mvc` 与旧配置根 `spring.cloud.gateway.routes` / `spring.cloud.gateway.mvc.routes` 在 5.x 已不生效，照抄旧教程会得到「路由一条都没匹配」的静默失败。机制细节见 [gateway](/docs/CS/Framework/Spring_Cloud/gateway.md)；Netflix 的 [Zuul](/docs/CS/Framework/Spring_Cloud/Zuul.md) 自 2020.0 起已移除。

## Tracing

链路追踪在 Boot 3 / Cloud 2023 之后统一走 **Micrometer Tracing + Observation API**：`ObservationRegistry` 在网关、Feign、Web 客户端、消息收发处自动埋点，`Tracer` 由桥接实现（Brave 或 OpenTelemetry）提供，traceId / spanId 通过 `traceparent`（W3C）或 B3 传播到下游。

- 采样由 `management.tracing.sampling.probability` 控制（默认 0.1）；导出由 OpenTelemetry / Zipkin / Brave 的 exporter 配置决定，Boot 侧用法见 [tracing](/docs/CS/Framework/Spring_Boot/tracing.md)。
- **Sleuth 是 Boot 2.x 的遗留**：与 Boot 4 的 Observation 体系不兼容，新项目不要再引；对照与迁移方式见 [Sleuth](/docs/CS/Framework/Spring_Cloud/Sleuth.md)。

## Messaging

Spring Cloud Stream 在应用与消息中间件之间加了一层 Binder，业务只写「绑定」（`bindings`）与函数式处理逻辑（`Supplier` / `Function` / `Consumer`），中间件由 Binder 决定。

- **Binder SPI**：Kafka Binder（destination → topic，consumer group → group）、RabbitMQ Binder（destination → exchange / queue）、RocketMQ Binder（由 Spring Cloud Alibaba 提供）；Binder 负责消费者组、分区、offset、重试与死信，业务代码保持中立。
- **函数式模型**：3.x 起 `@StreamListener` / `@EnableBinding` 已被函数式模型取代，用 `spring.cloud.function.definition` 指定绑定函数；命令式发送用 `StreamBridge`。`FunctionCatalog` 如何发现 Bean、做组合（`a|b`）与动态路由（`functionRouter`）见 [Spring Cloud Function](/docs/CS/Framework/Spring_Cloud/Function.md)。
- **版本变化**：5.0 起迁移 Jackson 3，移除了基于 Reactor Kafka 的 `spring-cloud-stream-binder-kafka-reactive`；**2026.0 起 Spring Cloud Bus 并入 Spring Cloud Stream**，广播刷新事件不再需要独立集成链路。
- 细节见 [Stream](/docs/CS/Framework/Spring_Cloud/Stream.md) 与 [Spring Cloud Function](/docs/CS/Framework/Spring_Cloud/Function.md)；中间件本身见 [Spring Kafka](/docs/CS/Framework/Spring/Kafka.md) 与 [Spring AMQP](/docs/CS/Framework/Spring/AMQP.md)。

## Contract Testing

Spring Cloud Contract 把「接口契约」做成可执行测试：提供方用 Groovy / Kotlin / YAML DSL 写契约，构建期由 `spring-cloud-contract-maven-plugin` 生成提供方的 `MockMvc` / `WebTestClient` 测试与 stub jar；消费方通过 `@AutoConfigureStubRunner` 拉起 WireMock 形式的 stub 验证自己的调用代码。契约版本与 release train 对齐（5.1.1），契约变更即接口变更，适合跨团队、跨仓库的 HTTP 接口校验。

## Spring Cloud Alibaba

Spring Cloud Alibaba 是阿里中间件与 Spring Cloud 抽象之间的适配层：Nacos（注册发现 + 配置）、Sentinel（流量治理）、Seata（分布式事务）、RocketMQ、SchedulerX 被包装成 starter + 自动配置，业务照 Spring Cloud 的接口写，底层换成另一组实现。

- 版本与 Cloud 列车严格绑定：**2025.1.0.0 对应 Spring Cloud 2025.1 与 Boot 4.0.x**；2025.0.0.0 对应 Boot 3.5 + Cloud 2025.0。**截至 2026-12-25，SCA 尚未发布对应 Cloud 2026.0（Paddington）/ Boot 4.2 的版本，Maven Central 最新仍为 2025.1.0.0**，不要直接把 SCA 2025.1.0.0 混入 2026.0.1 工程。
- Nacos 同时充当 `DiscoveryClient` / `ServiceRegistry` 与 Config Data 实现；Sentinel 通过 `CircuitBreakerFactory` 或自身的适配模块接入；Seata 负责跨服务的数据一致性。
- 装配选型、版本矩阵与迁移见 [Alibaba](/docs/CS/Framework/Spring_Cloud/Alibaba.md)；各组件原理见 [Nacos](/docs/CS/Framework/nacos/Nacos.md)、[Sentinel](/docs/CS/Framework/Sentinel/Sentinel.md)、[Seata](/docs/CS/Framework/Seata/Seata.md)。

## Legacy Netflix Stack

| 遗留组件 | 现状 | 现行替代 |
| :-- | :-- | :-- |
| Ribbon | 2020.0 起移除 | Spring Cloud LoadBalancer（见 [Ribbon](/docs/CS/Framework/Spring_Cloud/Ribbon.md) → [LoadBalancer](/docs/CS/Framework/Spring_Cloud/LoadBalancer.md)） |
| Hystrix | 已停止开发并从 2020.0 移除 | Resilience4j / Sentinel（见 [Hystrix](/docs/CS/Framework/Spring_Cloud/Hystrix.md)） |
| Zuul 1 | 2020.0 起从 Netflix 集成移除 | Spring Cloud Gateway（见 [Zuul](/docs/CS/Framework/Spring_Cloud/Zuul.md)） |
| Sleuth | 停留在 Boot 2.x | Micrometer Tracing（见 [Sleuth](/docs/CS/Framework/Spring_Cloud/Sleuth.md)） |
| Eureka Client | **仍在维护**（5.1.1） | — |

## Version Changes

- **2026.0 Paddington（子项目 5.1.x，配 Boot 4.2.x）**：Spring Cloud Bus 并入 Spring Cloud Stream；OpenFeign 升到 5.1.1（内部 Feign 13.17）；CircuitBreaker 升级 Resilience4j 2.4.x 并保留 Framework 7 内建 retry 实现；Gateway / Config / Stream 等随列车统一到 5.1.1。`RestTemplate` 随 Framework 7.1 正式弃用，新代码与文档示例统一用 `RestClient`。Spring Cloud Kubernetes 5.1.1 以 `spring.config.import=kubernetes:` 的 Config Data 路径为主，并新增 `cacheable.blocking/reactive.enabled` 缓存发现模式；Spring Cloud Function 5.1.1 保持 `FunctionCatalog` + `RoutingFunction` 模型。
- **2025.1 Oakwood（子项目 5.0.x，配 Boot 4.0.x）**：Gateway 拆成 WebFlux / WebMVC 两套 flavor（starter 与配置根改名）；Config 5.0 迁移 Jackson 3 并移除全部弃用 API；Consul 5.0 改用非阻塞 Interface Client；Stream 5.0 移除 Reactor Kafka Binder；CircuitBreaker 新增 Framework 7 内建 retry 实现，`spring-cloud-circuitbreaker-spring-retry` 进入维护。
- **更早的 2020.0（Ilford）**：Bootstrap 上下文默认禁用；Ribbon、Hystrix、Zuul 从 Netflix 集成中移除，LoadBalancer 成为默认；这些是升级到 4.x / 5.x 之前就该完成的历史迁移。

## Common Pitfalls

1. **Cloud 与 Boot 跨代混配**：2026.0 只能配 Boot 4.2.x；跨代会出现自动配置类找不到、Jackson 3 类型不匹配等启动失败。
2. **`bootstrap.yml` 里写配置中心地址不生效**：默认不再加载 bootstrap；改用 `application.yml` 里的 `spring.config.import=configserver:`。
3. **Gateway 5.x 路由静默失效**：沿用 `spring.cloud.gateway.routes` 或旧 starter，路由表为空还不报错。
4. **自定义 LoadBalancer 配置类被组件扫描**：变成全局默认，影响所有服务；要么挪出扫描路径，要么用 `@LoadBalancerClients(defaultConfiguration = …)` 显式声明。
5. **`@LoadBalanced` 用在普通 Bean 上**：它只对 `RestTemplate` / `RestClient.Builder` / `WebClient.Builder` 的注入生效；自己 `new` 出来的客户端不带 LB。
6. **把 Eureka 的 UP 当健康**：注册中心只看心跳与 status，业务可用性要靠自定义 `HealthIndicator` 与调用方探针。
7. **`@RefreshScope` 刷新不生效**：Bean 不在 Refresh Scope、配置属性没绑到该 Bean、或根本没有下一次调用触发重建。
8. **刷新后 `DataSource` / 线程池炸掉**：这类 Bean 不应该放进 `@RefreshScope`；配置中心里改连接池尺寸要重建实例而不是刷新代理。
9. **熔断超时与 HTTP 超时打架**：TimeLimiter 比 HTTP 超时短，熔断器先超时、线程仍占着；比 HTTP 超时长，熔断迟迟统计不到失败。
10. **Feign 重试叠加三层**：Feign `Retryer` + LB 重试 + Resilience4j Retry 全开，一次调用变成 N×M 次下游请求，只对幂等接口可接受。
11. **Feign 二次编码 / 序列化冲突**：`@RequestBody` 与 `@RequestParam` 在 Feign 契约下语义与 MVC 不完全一致（如 `@RequestParam` 默认走 query），`@SpringQueryMap` 与自定义 `Encoder` 要专测。
12. **Spring Cloud Alibaba 版本没对上**：Cloud 2025.1 / Boot 4.0 配 Alibaba 2025.1.0.0；换成 Cloud 2026.0 前先确认 Alibaba 是否已有对应发布。
13. **Stream 里用旧的注解式绑定**：`@StreamListener` / `@EnableBinding` 已被函数式模型取代；`Reactor Kafka Binder` 在 5.0 已移除。
14. **把 Bus 当独立组件升级**：2026.0 起 Bus 并入 Stream，依赖与配置都随 Stream 走，单独升 `spring-cloud-bus` 会卡在不存在的版本上。

## How to read this subtree

| 目的 | 阅读顺序 |
| :-- | :-- |
| 从零搭一套微服务 | 本页 [Quick Start](#quick-start) → [gateway](/docs/CS/Framework/Spring_Cloud/gateway.md) → [Feign](/docs/CS/Framework/Spring_Cloud/Feign.md) → [LoadBalancer](/docs/CS/Framework/Spring_Cloud/LoadBalancer.md) |
| 看底层共享抽象 | [Commons](/docs/CS/Framework/Spring_Cloud/Commons.md) → [LoadBalancer](/docs/CS/Framework/Spring_Cloud/LoadBalancer.md) → [Config](/docs/CS/Framework/Spring_Cloud/Config.md) |
| 写函数式消息 / Serverless | [Function](/docs/CS/Framework/Spring_Cloud/Function.md) → [Stream](/docs/CS/Framework/Spring_Cloud/Stream.md) → [Spring Kafka](/docs/CS/Framework/Spring/Kafka.md) |
| 部署到 Kubernetes | [Kubernetes](/docs/CS/Framework/Spring_Cloud/Kubernetes.md) → [Commons](/docs/CS/Framework/Spring_Cloud/Commons.md) → [LoadBalancer](/docs/CS/Framework/Spring_Cloud/LoadBalancer.md) |
| 把 Feign 挖到底 | [Feign](/docs/CS/Framework/Spring_Cloud/Feign.md) → [Contract](/docs/CS/Framework/Spring_Cloud/Feign/Contract.md) → [Proxy](/docs/CS/Framework/Spring_Cloud/Feign/Proxy.md) → [Invocation](/docs/CS/Framework/Spring_Cloud/Feign/Invocation.md) → [SpringCloudIntegration](/docs/CS/Framework/Spring_Cloud/Feign/SpringCloudIntegration.md) |
| 配置中心与刷新 | [Config](/docs/CS/Framework/Spring_Cloud/Config.md) → [Consul](/docs/CS/Framework/Spring_Cloud/Consul.md) → [Alibaba](/docs/CS/Framework/Spring_Cloud/Alibaba.md) |
| 容错与限流 | [Resilience4j](/docs/CS/Framework/Spring_Cloud/Resilience4j.md) → [Sentinel](/docs/CS/Framework/Sentinel/Sentinel.md) → [Hystrix](/docs/CS/Framework/Spring_Cloud/Hystrix.md)（了解历史） |
| 消息驱动 | [Stream](/docs/CS/Framework/Spring_Cloud/Stream.md) → [Spring Kafka](/docs/CS/Framework/Spring/Kafka.md) / [Spring AMQP](/docs/CS/Framework/Spring/AMQP.md) |
| 老项目迁移 | 本页 [Legacy Netflix Stack](#legacy-netflix-stack) → [Ribbon](/docs/CS/Framework/Spring_Cloud/Ribbon.md) / [Zuul](/docs/CS/Framework/Spring_Cloud/Zuul.md) / [Sleuth](/docs/CS/Framework/Spring_Cloud/Sleuth.md) → [Spring Boot Version Changes](/docs/CS/Framework/Spring_Boot/Spring_Boot.md?id=version-changes) |

按层导航的完整目录索引见 [Spring Cloud 目录索引](/docs/CS/Framework/Spring_Cloud/README.md)；依赖的容器与自动配置机制见 [Spring Framework](/docs/CS/Framework/Spring/Spring.md) 与 [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)。

## Links

- [Spring Framework](/docs/CS/Framework/Spring/Spring.md)
- [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [Spring Cloud 目录索引](/docs/CS/Framework/Spring_Cloud/README.md)
- [Commons](/docs/CS/Framework/Spring_Cloud/Commons.md)
- [Function](/docs/CS/Framework/Spring_Cloud/Function.md)
- [Kubernetes](/docs/CS/Framework/Spring_Cloud/Kubernetes.md)
- [gateway](/docs/CS/Framework/Spring_Cloud/gateway.md)
- [Feign](/docs/CS/Framework/Spring_Cloud/Feign.md)
- [LoadBalancer](/docs/CS/Framework/Spring_Cloud/LoadBalancer.md)

## References

1. [Spring Cloud Reference](https://docs.spring.io/spring-cloud/reference/)
2. [Spring Cloud Commons](https://docs.spring.io/spring-cloud-commons/reference/)
3. [Spring Cloud Gateway](https://docs.spring.io/spring-cloud-gateway/reference/)
4. [Spring Cloud (GitHub)](https://github.com/spring-cloud)
5. [Spring Cloud Alibaba](https://sca.aliyun.com/docs/)