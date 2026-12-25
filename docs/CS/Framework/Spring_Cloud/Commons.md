## Introduction

Spring Cloud 的各个子项目（Eureka、Consul、Nacos、Config、Gateway、OpenFeign、Resilience4j…）看起来各做各的，但它们面向业务代码暴露的接口大多来自同一个底座——**Spring Cloud Commons**。Commons 把「服务发现 / 服务注册 / 客户端负载均衡 / 配置刷新 / 容错工厂」这些横切能力收敛成接口与生命周期，再把具体实现留给注册中心、配置中心和容错库。

理解 Commons 的意义在于：业务代码依赖的是 `DiscoveryClient`、`ServiceRegistry`、`ReactiveLoadBalancer`、`CircuitBreakerFactory` 这些接口，换中间件时改的是依赖与自动配置，而不是业务里的调用方式。

> [!NOTE]
> **版本基线（2026-12-25 按 Maven Central 与源码核对）：Spring Cloud 2026.0.1（Paddington）→ `spring-cloud-commons` / `spring-cloud-context` / `spring-cloud-loadbalancer` 5.1.1**，对应 Spring Boot 4.2.1、Spring Framework 7.1.1。本页的接口、默认值、属性前缀与类名均按 5.1.1 源码核对。

<div style="text-align: center;">

![Spring Cloud Commons 5.1.1 共享抽象与生命周期](img/cloud-commons-abstractions.svg)

</div>

<p style="text-align: center;">图 1. Spring Cloud Commons 的共享抽象：上半部是读侧发现与写侧自动注册，下半部是命名子上下文、配置刷新与容错工厂。</p>

## Module Map

Commons 并不是一个单独的 jar，而是几个职责不同的模块：

| 模块 | 主要内容 | 典型使用方 |
| :-- | :-- | :-- |
| `spring-cloud-commons` | `DiscoveryClient` / `ReactiveDiscoveryClient`、`ServiceInstance`、`ServiceRegistry`、`Registration`、`AbstractAutoServiceRegistration`、`CircuitBreakerFactory`、`SimpleDiscoveryClient` | Eureka / Consul / Nacos 客户端、OpenFeign、LoadBalancer |
| `spring-cloud-context` | `PropertySourceLocator`、`RefreshScope`、`ContextRefresher`、`NamedContextFactory`、`ConfigurationPropertiesRebinder` | Config Client、Spring Cloud Bus、LoadBalancer、OpenFeign |
| `spring-cloud-loadbalancer` | `ReactiveLoadBalancer`、`ServiceInstanceListSupplier`、`LoadBalancerClientFactory`、`RoundRobinLoadBalancer` | OpenFeign、`@LoadBalanced` RestClient / WebClient |
| `spring-cloud-starter-*` | 只做依赖装配的 starter，通常把对应实现模块与自动配置一起拉进来 | 业务应用 |

先记住一条边界：**Commons 定义契约，不替你做重试、熔断或缓存**。重试策略属于 LoadBalancer / Feign / Resilience4j，实例缓存属于各 `ServiceInstanceListSupplier`，Commons 只保证这些能力能通过统一的接口串起来。

## Service Discovery

### Read Side: DiscoveryClient

`DiscoveryClient` 是服务发现读侧的最小契约。它只关心「某个服务名下当前有哪些实例」和「集群里有哪些服务名」，不关心这些实例是通过 HTTP 轮询、长连接还是本地缓存拿到的：

```java
public interface DiscoveryClient extends Ordered {

	int DEFAULT_ORDER = 0;

	String description();

	List<ServiceInstance> getInstances(String serviceId);

	List<String> getServices();

	default void probe() {
		getServices();
	}

	@Override
	default int getOrder() {
		return DEFAULT_ORDER;
	}
}
```

`ReactiveDiscoveryClient` 是同一契约的响应式版本，返回 `Flux<ServiceInstance>` / `Flux<String>`，供 WebFlux 与响应式 LoadBalancer 使用。两个接口都不带缓存语义——**每次调用都可能是一次远程查询或缓存读取**，是否缓存、缓存多久由实现决定。

`ServiceInstance` 的字段很少：`serviceId`、`host`、`port`、`secure`、`instanceId`、`metadata`，以及由这些字段拼出的 `uri`。负载均衡、Feign、RestClient 都只依赖这个视图；注册中心私有的元数据（zone、权重、版本、namespace）统一塞进 `metadata`，由上层 Supplier 或过滤器解释。

### CompositeDiscoveryClient

一个应用里可能同时存在多个 `DiscoveryClient`（例如 Eureka + SimpleDiscoveryClient）：

- `CompositeDiscoveryClient` 把每个委托客户端的实例列表合并，按委托的 `getOrder()` 排序；
- `CompositeReactiveDiscoveryClient` 对响应式客户端做同样的事；
- 所以「先查谁、后查谁」不靠注册顺序，而靠 `Ordered` 的 order 值；
- `SimpleDiscoveryClient` 是属性驱动的实现，默认 `order = DiscoveryClient.DEFAULT_ORDER`（0），没有注册中心时可用于本地联调或测试。

`SimpleDiscoveryClient` 的配置前缀是：

```yaml
spring:
  cloud:
    discovery:
      client:
        simple:
          instances:
            inventory-service:
              - uri: http://localhost:8081
              - uri: http://localhost:8082
```

它由 `SimpleDiscoveryClientAutoConfiguration` 装配，并且 `@AutoConfigureBefore(CommonsClientAutoConfiguration.class)`；在引入真实注册中心客户端后，通常不需要再手工配置 simple instances。

### Discovery Health

Commons 提供 `DiscoveryClientHealthIndicator` 与 `DiscoveryCompositeHealthContributor`，把每个 `DiscoveryHealthIndicator` 的结果聚合到 `/actuator/health` 的 `discoveryComposite` 下。默认开启（受 `spring.cloud.discovery.client.health-indicator.enabled` 控制），复合指示器默认也开启（`spring.cloud.discovery.client.composite-indicator.enabled`）。

这层健康检查只能说明「客户端能连上注册中心或缓存可用」，**不代表实例承载的业务一定健康**；实例级可用性要靠 readiness 探针、主动健康检查 Supplier 或服务网格。

## Service Registration

### Write Side: ServiceRegistry

写侧抽象是 `ServiceRegistry<R extends Registration>`：

```java
public interface ServiceRegistry<R extends Registration> {

	void register(@Nullable R registration);

	void deregister(@Nullable R registration);

	void close();

	void setStatus(R registration, String status);

	<T> T getStatus(R registration);
}
```

`Registration` 只是 `ServiceInstance` 的标记子接口：注册中心需要知道实例的 host / port / metadata，才能把这个实例写进注册表。`setStatus` 的取值由各实现决定，常见约定是 `UP` / `OUT_OF_SERVICE` / `DOWN`。

### AbstractAutoServiceRegistration

自动注册的主流程在抽象类 `AbstractAutoServiceRegistration` 里，监听的是 Boot 的 `WebServerInitializedEvent`，而不是容器刷新完成事件：

- 收到事件后，如果事件来自 `serverNamespace = "management"` 的管理容器，直接忽略；
- 否则把真实端口写进 `port`，调用 `start()`；
- `start()` 幂等（`running` 原子变量），依次发布 `InstancePreRegisteredEvent` → `register()` → 发布 `InstanceRegisteredEvent`；
- 若管理端口与业务端口不同，且 `register-management=true`（默认），还会对管理实例单独执行一次 `registerManagement()`；
- 关闭时 `stop()` 先 `deregister()` 再 `close()`。

事件监听里对管理容器的判断是这段源码：

```java
@Override
public void onApplicationEvent(WebServerInitializedEvent event) {
	ApplicationContext context = event.getApplicationContext();
	if (context instanceof ConfigurableWebServerApplicationContext configurableWebServerApplicationContext) {
		if ("management".equals(configurableWebServerApplicationContext.getServerNamespace())) {
			return;
		}
	}
	this.port.compareAndSet(0, event.getWebServer().getPort());
	this.start();
}
```

5.1.1 还暴露了 `RegistrationLifecycle` / `RegistrationManagementLifecycle` 两个扩展点：可以在 `register()` / `deregister()` 前后插入预处理与后处理逻辑，而不必覆写整个 `start()`。自动注册相关属性：

| 属性 | 默认值 | 作用 |
| :-- | :-- | :-- |
| `spring.cloud.service-registry.auto-registration.enabled` | `true` | 是否启用自动注册；关闭后不会因 Web 容器启动而注册 |
| `spring.cloud.service-registry.auto-registration.register-management` | `true` | 管理端口独立时，是否把管理实例也注册进去 |
| `spring.cloud.service-registry.auto-registration.fail-fast` | `false` | 存在 `AutoServiceRegistration` 条件但找不到 Bean 时是否启动失败 |

### ServiceRegistryEndpoint

`ServiceRegistryEndpoint` 的端点 id 是 `serviceregistry`，通过 `@ReadOperation` 读取当前状态、`@WriteOperation` 修改状态。它只在存在 `ServiceRegistry` Bean 且端点可用时注册；当没有 `Registration` 时返回 404 和 `no registration found`。

这给了运维一个「先摘流再停进程」的入口：把状态改为 `OUT_OF_SERVICE` 或 `DOWN`，等调用方刷新实例列表并排空在途请求，再触发关闭；`stop()` 里的 `deregister()` 是最后一步兜底。

## Named Context and Per-Client Isolation

Commons 里的 `NamedContextFactory` 用来给「每个客户端名 / 每个服务名」建一个独立的子 `ApplicationContext`。LoadBalancer 的 `LoadBalancerClientFactory` 就是它的子类：

- `NAMESPACE = "loadbalancer"`，`PROPERTY_NAME = "loadbalancer.client.name"`；
- `getInstance(serviceId)` 按服务名取出子上下文中的 `ReactorServiceInstanceLoadBalancer`；
- 子上下文的父上下文是主 `ApplicationContext`，所以主容器里的公共 Bean 仍然可见；
- 每个服务可以有自己的配置类（`@LoadBalancerClient` / `@LoadBalancerClients`），互不影响。

```java
public class LoadBalancerClientFactory extends NamedContextFactory<LoadBalancerClientSpecification>
		implements ReactiveLoadBalancer.Factory<ServiceInstance> {

	public static final String NAMESPACE = "loadbalancer";

	public static final String PROPERTY_NAME = NAMESPACE + ".client.name";

	public LoadBalancerClientFactory(LoadBalancerClientsProperties properties) {
		super(LoadBalancerClientConfiguration.class, NAMESPACE, PROPERTY_NAME, new HashMap<>());
		this.properties = properties;
	}
}
```

这里最容易踩的坑是：**自定义配置类如果被主应用的 `@ComponentScan` 扫到，就会进入父上下文，从「某个服务的策略」变成「所有服务的默认策略」**。正确做法是把配置类放在扫描路径之外的包，或做成静态内部类，只通过 `configuration = ...` 引用。

## Configuration Refresh

配置刷新由 `spring-cloud-context` 提供，核心是 `RefreshScope` + `ContextRefresher` 两个对象。

### RefreshScope

`RefreshScope` 继承 `GenericScope`，把 `@RefreshScope` Bean 放进名为 `refresh` 的作用域。5.1.1 里它的几个关键行为：

- 默认 `eager = true`：在 `ContextRefreshedEvent` 时预实例化所有非 lazy 的 refresh scope Bean；
- `refreshAll()` 调用 `super.destroy()` 销毁缓存中的目标实例，并发布 `RefreshScopeRefreshedEvent`；
- 下一次通过代理访问该 Bean 时才重新创建；
- 所以「刷新后 Bean 不会立刻重建」是对的，但「启动时 refresh scope Bean 一定懒加载」不准确——默认会预实例化。

### ContextRefresher

`ContextRefresher.refresh()` 的顺序是固定的：

1. `refreshEnvironment()`：重新处理 Environment（`ConfigDataContextRefresher` 会重跑 `EnvironmentPostProcessor`，包括 Config Data 的导入）；
2. 算出变更的 key 集合，发布 `EnvironmentChangeEvent`；
3. `scope.refreshAll()` 销毁 refresh scope 实例。

`ConfigurationPropertiesRebinder` 监听 `EnvironmentChangeEvent`，对 `@ConfigurationProperties` Bean 重新执行绑定。注意它只能重绑属性，**不能重建 `DataSource`、线程池这类重对象**；这类 Bean 不应该放进 `@RefreshScope`，需要重建时应走重启或自定义刷新策略。

相关自动配置前缀是 `spring.cloud.refresh`：

- `spring.cloud.refresh.enabled` 默认 `true`；
- `spring.cloud.refresh.additional-property-sources-to-retain` 控制刷新时保留哪些额外 PropertySource；
- `spring.cloud.refresh.on-restart.enabled` 默认 `true`，对应 `RefreshScopeLifecycle`；
- 旧版 bootstrap 上下文存在时使用 `LegacyContextRefresher`，否则使用 `ConfigDataContextRefresher`。

## Circuit Breaker Abstraction

Commons 还提供容错抽象：`CircuitBreakerFactory` 创建 `CircuitBreaker`，`ReactiveCircuitBreakerFactory` 创建 `ReactiveCircuitBreaker`。业务代码只依赖 `create(id)` 与 `run / supply / execute`，具体实现由 Resilience4j、Sentinel 等模块提供。

5.1.1 的 `CommonsClientAutoConfiguration` 会在这两个工厂存在时，为 Spring HTTP Interface 客户端自动注册装饰器：

- `CircuitBreakerRestClientHttpServiceGroupConfigurer`（对应 `RestClient`）；
- `CircuitBreakerWebClientHttpServiceGroupConfigurer`（对应 `WebClient`）。

它们分别受 `spring.cloud.circuitbreaker.http-services.enabled` 与 `spring.cloud.circuitbreaker.reactive-http-services.enabled` 控制，默认都是 `true`。这意味着使用 HTTP Interface + `@HttpExchange` 时，不必手写 `@CircuitBreaker` 注解也能把调用包进熔断器。

## Common Pitfalls

1. **以为 Commons 会缓存实例列表**：`DiscoveryClient` 本身不带缓存；缓存由 LoadBalancer 的 `ServiceInstanceListSupplier`（如 `CachingServiceInstanceListSupplier`）或注册中心客户端自己负责。
2. **把 `DiscoveryClient` 健康检查当业务健康**：它只验证客户端能否访问注册中心；实例是否可接流量要看 readiness、主动健康检查或业务指标。
3. **在容器刷新过早阶段读远程配置**：配置线在 `prepareEnvironment` 阶段导入，早于 `ApplicationContextInitializer` / Bean 初始化；在更早的自定义逻辑里读配置会拿到空值。
4. **自动注册在管理端口上重复注册**：`register-management=true` 时会把 management 容器注册成另一份实例；如果管理端口不对外提供服务，应显式关闭。
5. **自定义 LoadBalancer 配置类被组件扫描**：配置泄漏到父上下文，所有服务都变成同一策略；放到扫描路径外，或使用 `@LoadBalancerClients(defaultConfiguration = ...)`。
6. **刷新 `DataSource` / 线程池**：`@RefreshScope` 只是销毁并重建代理目标，重对象重建容易把连接池和正在执行的任务打乱；这类配置应走滚动重启。
7. **`@RefreshScope` 与 `@ConfigurationProperties` 混用**：动态配置推荐让 `@ConfigurationProperties` Bean 自己处于 refresh scope，不要把整个 `@Configuration` 类标成 refresh scope 后指望其内部 `@Bean` 全部刷新。

## Links

- [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md)
- [Spring Cloud LoadBalancer](/docs/CS/Framework/Spring_Cloud/LoadBalancer.md)
- [Spring Cloud OpenFeign](/docs/CS/Framework/Spring_Cloud/Feign.md)
- [Spring Cloud Config](/docs/CS/Framework/Spring_Cloud/Config.md)
- [Spring Boot 外部化配置](/docs/CS/Framework/Spring_Boot/Spring_Boot.md?id=externalized-configuration)
- [Spring Cloud 目录索引](/docs/CS/Framework/Spring_Cloud/README.md)

## References

1. [Spring Cloud Commons Reference](https://docs.spring.io/spring-cloud-commons/reference/)
2. [Spring Cloud Commons Source (5.1.1)](https://github.com/spring-cloud/spring-cloud-commons/tree/v5.1.1)
3. [Spring Cloud LoadBalancer Reference](https://docs.spring.io/spring-cloud-loadbalancer/reference/)
4. [Spring Cloud Context: Refresh Scope](https://docs.spring.io/spring-cloud-commons/reference/spring-cloud-commons/application-context-services.html)