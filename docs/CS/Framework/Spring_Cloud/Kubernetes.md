## Introduction

Spring Cloud Kubernetes 让 Spring Boot 应用在 Kubernetes 里使用**平台原生**的能力：用 Service / Endpoints 做服务发现，用 ConfigMap / Secret 做外部化配置，用 ConfigMap 做选主，用 Service 名称或 Pod IP 做客户端负载均衡。它不引入新的注册中心或配置中心——Kubernetes API Server 就是注册中心与配置中心。

这条线有两个明显不同于 Eureka / Nacos 的前提：

1. **应用假设自己跑在 Kubernetes 里**：平台探测依赖 `KUBERNETES_SERVICE_HOST` + `KUBERNETES_SERVICE_PORT`（或任意 `<X>_SERVICE_HOST` / `<X>_SERVICE_PORT` 对），也可以用 `spring.main.cloud-platform=kubernetes` 强制指定；`KubernetesConfigDataLocationResolver` 只有在 `CloudPlatform.KUBERNETES` 被检测到或被显式启用时，才会解析 `kubernetes:` 配置位置；discovery 的自动配置也以检测到 K8s 为条件。
2. **资源模型就是契约**：服务发现读的是 `Service` 与 `Endpoints`（或 `EndpointSlice`），配置读的是 `ConfigMap` 与 `Secret`，选主写的是 `ConfigMap`。权限模型、命名空间、标签选择器会直接决定功能是否生效。

> [!NOTE]
> **版本基线（2026-12-25 按 Maven Central 与源码核对）：Spring Cloud Kubernetes 5.1.1**（随 Spring Cloud 2026.0.1 / Paddington 列车；`spring-cloud-kubernetes-*` 5.1.1），对应 Spring Boot 4.2.1、Spring Framework 7.1.1。5.1.x 已统一到 Spring Boot 的 Config Data 体系，`bootstrap.yml` 不再是默认路径。

<div style="text-align: center;">

![Spring Cloud Kubernetes 5.1.1 在 Pod 里接入集群](img/cloud-kubernetes-runtime.svg)

</div>

<p style="text-align: center;">图 1. Spring Cloud Kubernetes 的运行时视图：服务发现读 Service / Endpoints，配置线通过 Config Data 读 ConfigMap / Secret，底部是平台探测、ConfigMap 选主与 Pod/Service 两种负载均衡模式。</p>

## Client Choices and Starters

Spring Cloud Kubernetes 同时支持两套 Kubernetes Java 客户端，**同一个应用只能选一套**：

| 客户端 | 模块前缀 | 一站式 starter | 说明 |
| :-- | :-- | :-- | :-- |
| 官方 Kubernetes Java Client | `spring-cloud-kubernetes-client-*` | `spring-cloud-starter-kubernetes-client-all` | 依赖 `client-java`，使用官方 SDK 的 watch / informer |
| Fabric8 Kubernetes Client | `spring-cloud-kubernetes-fabric8-*` | `spring-cloud-starter-kubernetes-fabric8-all` | 依赖 `fabric8`，API 更偏 fluent DSL |

只关心里面的某一块时，可以只引对应模块的 starter（5.1.1 提供 `spring-cloud-starter-kubernetes-client-config`、`spring-cloud-starter-kubernetes-fabric8-config`、`spring-cloud-starter-kubernetes-client-loadbalancer`、`spring-cloud-starter-kubernetes-fabric8-loadbalancer` 等）。两套客户端的自动配置类都以「对应客户端在 classpath 且没有被用户自定义 Bean 覆盖」为条件；同时引入 fabric8 与 client-java 会让条件互相冲突，启动时可能一个都不装配。

官方 Boot 场景中的典型选择是 Fabric8 一站式 starter，再加 `spring-cloud-starter-kubernetes-fabric8-config`（或直接使用 `-all`，它已经包含 config、discovery、loadbalancer）。

## Discovery

### Properties and Defaults

服务发现属性前缀是 `spring.cloud.kubernetes.discovery`。5.1.1 的记录类构造器给出的默认值如下：

```java
@ConfigurationProperties(KubernetesDiscoveryProperties.PREFIX)
public record KubernetesDiscoveryProperties(
		@DefaultValue("true") boolean enabled, boolean allNamespaces,
		@DefaultValue Set<String> namespaces,
		@DefaultValue("true") boolean waitCacheReady,
		@DefaultValue("60") long cacheLoadingTimeoutSeconds,
		boolean includeNotReadyAddresses, String filter,
		@DefaultValue({"443", "8443"}) Set<Integer> knownSecurePorts,
		@DefaultValue Map<String, String> serviceLabels, String primaryPortName,
		@DefaultValue Metadata metadata,
		@DefaultValue("" + DEFAULT_ORDER) int order,
		boolean useEndpointSlices,
		boolean includeExternalNameServices,
		String discoveryServerUrl) {
}
```

几个字段的含义与影响：

- `enabled` 默认 `true`，所以只要检测到 K8s 且引入 discovery 模块，就会自动启用；本地或非 K8s 环境要显式关掉；
- `allNamespaces` 默认 `false`，只查当前 Pod 所在命名空间；设为 `true` 时会跨所有命名空间查询，RBAC 需要 cluster 级 `list/watch`；
- `namespaces` 非空且 `allNamespaces=false` 时，只查这些命名空间；
- `waitCacheReady` 默认 `true`，等待 Service / Endpoints informer 首次同步完成；`cacheLoadingTimeoutSeconds` 默认 60 秒，超时会中止启动（fail-fast 语义）；
- `includeNotReadyAddresses` 默认 `false`，只把 Kubernetes 标记为 ready 的地址返回给调用方；
- `serviceLabels` 是标签选择器；`filter` 是 SpEL 表达式，可以按 Service 元数据再过滤；
- `knownSecurePorts` 默认 `443,8443`，这些端口上的实例会被标记为 `secure=true`；
- `primaryPortName` 为空时，多端口 Service 的端口选择由 `DiscoveryClientUtils` 的规则决定（优先 `http`，否则第一个端口）；配置后会按端口名选主端口；
- `useEndpointSlices` 默认 `false`，使用传统 `Endpoints`；
- `includeExternalNameServices` 默认 `false`，不把 `type: ExternalName` 的 Service 当实例来源；
- `metadata` 默认 `addLabels=true`、`addAnnotations=true`、`addPorts=true`、`portsPrefix="port."`，会把 Service 的 labels / annotations / 端口信息放进 `ServiceInstance.metadata`。

### Instance Resolution

`Fabric8AbstractBlockingDiscoveryClient.getInstances(serviceId)` 的路径可以概括为：

1. 从 Service lister 中筛出 `metadata.name == serviceId` 的 Service；
2. 用 `predicate` 应用 `serviceLabels` / `filter` 等条件；
3. 对每个 Service 找到它的 Endpoints / EndpointSlice，展开 `subsets[].addresses`（或对应 EndpointSlice 的 endpoints）；
4. 把每个地址转换为 `ServiceInstance`：`host` 取 Pod IP 或节点名，`port` 取主端口 / `primaryPortName`，`secure` 根据 `knownSecurePorts` 判断，`metadata` 填 Service 与 Pod 的标签、注解、端口；
5. 若 `includeExternalNameServices=true`，再把 `ExternalName` Service 的 `spec.externalName` 作为实例加进来。

EndpointSlice 与 Endpoints 的取舍：

- `Endpoints` 是每个 Service 一个对象，承载该 Service 的全部地址，结构经典但大 Service 容易触及对象大小上限；
- `EndpointSlice` 把地址切成多个切片，是大规模集群的趋势；开启 `useEndpointSlices=true` 后，discovery 会读 `discovery.k8s.io/v1` 的 EndpointSlice；
- 两种模式的 RBAC 资源名不同：读 Endpoints 需要 `endpoints`，读 EndpointSlice 需要 `endpointslices`。

### Cacheable Discovery

5.1.1 提供两种额外实现，由属性显式开启（默认关闭）：

- `spring.cloud.kubernetes.discovery.cacheable.blocking.enabled=true`：阻塞版 `CacheableDiscoveryClient`；
- `spring.cloud.kubernetes.discovery.cacheable.reactive.enabled=true`：响应式版 `CacheableReactiveDiscoveryClient`。

开启后不是每次 `getInstances` 都去 List API Server，而是依赖 Informer 的本地缓存。代价是引入了「缓存未同步就返回空」的时间窗，需要与 `waitCacheReady` / readiness probe 配合；如果应用启动时缓存还没同步完成，健康检查应报告未就绪，而不是让流量打到空实例列表。

## Client-Side Load Balancing

`spring.cloud.kubernetes.loadbalancer` 控制 Kubernetes 专用的 LoadBalancer：

| 属性 | 默认值 | 说明 |
| :-- | :-- | :-- |
| `enabled` | `true` | 是否启用 Kubernetes LoadBalancer 自动配置 |
| `mode` | `POD` | `POD`：实例地址是 Endpoints 里的 Pod IP；`SERVICE`：实例地址是 `service-name.namespace.svc.clusterDomain` |
| `clusterDomain` | `cluster.local` | `SERVICE` 模式下拼 Cluster DNS 用 |
| `portName` | `http` | 多端口 Service 中优先选哪个端口名 |

两种模式的区别很关键：

- **`POD` 模式**是真正的客户端负载均衡：从 Endpoints 拿到多个 Pod IP，由 `ReactiveLoadBalancer` 选一个，绕过 Service ClusterIP 的 kube-proxy 转发；
- **`SERVICE` 模式**只是把实例列表收缩成一个 Service DNS 名，实际流量仍然经过 kube-proxy / Ingress，负载均衡主要由 Kubernetes 完成；它更适合需要保持 Service 语义（如会话亲和、NetworkPolicy 按 Service 生效）的场景；
- Pod 重启后 IP 会变，informer 缓存会更新，但任何本地缓存（Feign 连接池、自定义实例缓存）都可能持有旧 IP，缓存 TTL 不应设得过长。

## Configuration via Config Data

### spring.config.import

5.1.x 的配置加载走 Spring Boot Config Data。入口是在 `application.yml` 里写：

```yaml
spring:
  application:
    name: order-service
  config:
    import: optional:kubernetes:
```

`KubernetesConfigDataLocationResolver` 的识别规则（源码）是：

- 前缀固定为 `kubernetes:`；
- `optional:` 由 Boot 的 Config Data 基础设施处理，表示找不到资源时不阻断启动；
- `isResolvable` 要求 `CloudPlatform.KUBERNETES.isEnforced(...)` 或 `isDetected(new StandardEnvironment())`；
- order 为 `-1`，让它在普通配置文件之后、但仍在环境准备阶段被解析；
- 解析发生在 `prepareEnvironment` 阶段，早于 `ApplicationContext` 刷新，所以在 `@ConfigurationProperties` 绑定与 Bean 创建前，ConfigMap 的值已经进入 `Environment`。

解析器会按 `ConfigMap` 与 `Secret` 两组 `PropertySourceLocator` 读取数据：

| 属性前缀 | 默认启用 | 默认读取行为 |
| :-- | :-- | :-- |
| `spring.cloud.kubernetes.config` | `true` | 读 ConfigMap；`readType=BATCH`；`include-profile-specific-sources=true`；`fail-fast=false` |
| `spring.cloud.kubernetes.secrets` | `false` | 默认不读 Secret，需要显式 `secrets.enabled=true` |

两组的通用字段包括 `name`（指定资源名）、`namespace`、`labels`（按标签筛选）、`use-name-as-prefix`（是否用资源名作为属性前缀）、`retry`（重试策略）。`ConfigMapConfigProperties` 的默认重试参数是：`enabled=true`、`initial-interval=1s`、`multiplier=1.1`、`max-interval=2s`、`max-attempts=6`；`fail-fast=false` 时读取失败只记录日志，不会让应用启动失败。

`spring.cloud.kubernetes.config.name` 不设置时，读取的是与 `spring.application.name` 同名的 ConfigMap；profile 激活后，`include-profile-specific-sources=true` 会追加 profile 对应的源，但**不要假设资源名一定是 `<应用名>-<profile>`**——具体命名与源类型（具名 / 标签筛选）有关，应以 `ConfigUtils.sourceName` 生成的 PropertySource 名为准。

> [!WARNING]
> `spring.config.import=kubernetes:` 必须在**应用自己的 `application.yml` / `application.properties`** 里，不能只写在 ConfigMap 里；Config Data 解析时还没有读到 ConfigMap，写在里面会形成鸡生蛋问题。另外 `secrets.enabled` 默认是 `false`，不显式打开时 Secret 不会被读取，这不是权限问题。

### Legacy Bootstrap

在 2026.0.x 中，基于 `bootstrap.yml` 的旧加载方式只在应用引入 `spring-cloud-starter-bootstrap`（或显式开启 bootstrap）时保留。新项目应使用 `spring.config.import=kubernetes:`；迁移时注意：

- 旧配置在 bootstrap 阶段加载，优先级高于本地 `application.yml`；
- Config Data 加载的源是 `spring.config.import` 声明顺序的一部分，若同一 key 在本地与 ConfigMap 同时存在，需要按 Config Data 的优先级规则确认谁覆盖谁；
- `spring.cloud.kubernetes.config.enabled=false` 不会阻止 `spring.config.import=kubernetes:` 被解析，只是不创建对应的 ConfigMap 源；二者不是同一个开关。

## Configuration Reload

配置刷新默认关闭：`spring.cloud.kubernetes.reload.enabled` 默认 `false`。开启后，`ConfigReloadProperties` 的关键默认值是：

```java
@ConfigurationProperties(prefix = "spring.cloud.kubernetes.reload")
public record ConfigReloadProperties(boolean enabled, boolean monitoringConfigMaps,
		Map<String, String> configMapsLabels, boolean monitoringSecrets, Map<String, String> secretsLabels,
		ReloadStrategy strategy, ReloadDetectionMode mode, Duration period, Set<String> namespaces,
		boolean enableReloadFiltering, Duration maxWaitForRestart) {

	@ConstructorBinding
	public ConfigReloadProperties(boolean enabled, @DefaultValue("true") boolean monitoringConfigMaps,
			@DefaultValue Map<String, String> configMapsLabels, boolean monitoringSecrets,
			@DefaultValue Map<String, String> secretsLabels, @DefaultValue("REFRESH") ReloadStrategy strategy,
			@DefaultValue("EVENT") ReloadDetectionMode mode, @DefaultValue("15000ms") Duration period,
			@DefaultValue Set<String> namespaces, boolean enableReloadFiltering,
			@DefaultValue("2s") Duration maxWaitForRestart) {

		this.enabled = enabled;
		this.monitoringConfigMaps = monitoringConfigMaps;
		this.configMapsLabels = configMapsLabels;
		this.monitoringSecrets = monitoringSecrets;
		this.secretsLabels = secretsLabels;
		this.strategy = strategy;
		this.mode = mode;
		this.period = period;
		this.namespaces = namespaces;
		this.enableReloadFiltering = enableReloadFiltering;
		this.maxWaitForRestart = maxWaitForRestart;
	}

	// ... 省略一个 @Deprecated 构造器与 ReloadStrategy / ReloadDetectionMode 枚举定义
}
```

源码中 `@DefaultValue` 给出的默认值：

- `monitoringConfigMaps=true`、`monitoringSecrets=false`（即使开启 reload，secret 也默认不监控）；
- `strategy=REFRESH`；
- `mode=EVENT`；
- `period=15s`（仅 `POLLING` 模式使用）；
- `maxWaitForRestart=2s`；
- `namespaces` 为空，表示当前命名空间。

三种策略的语义：

| 策略 | 行为 | 适用场景 |
| :-- | :-- | :-- |
| `REFRESH` | 触发 `ContextRefresher.refresh()`：重跑 Environment、发布 `EnvironmentChangeEvent`、销毁 refresh scope Bean | 配置只影响 `@RefreshScope` 或 `@ConfigurationProperties` Bean，且没有重对象需要重建 |
| `RESTART_CONTEXT` | 关闭并重新创建 `ApplicationContext` | 需要在同一个 JVM 里重建大部分 Bean |
| `SHUTDOWN` | 关闭 `ApplicationContext`，依赖容器编排（Deployment / ReplicaSet）拉起新 Pod | 生产最稳妥；需要容器有重启策略，且非守护线程都绑定到 Context |

两种检测模式：

- `EVENT`：监听 ConfigMap / Secret 的 Kubernetes watch 事件，变化时触发 reload；延迟低，但依赖 watch 连接稳定与 RBAC 的 `watch` 权限；
- `POLLING`：每隔 `period` 拉取一次 ConfigMap / Secret 并比较内容，变化时触发 reload；实现简单，适合 watch 不可靠或事件丢失的环境。

注意 `REFRESH` 不会重建 `DataSource` 或线程池，也不会重新绑定 `@Value` 注入的字段；`@Value` 的值在 Bean 创建时已写入，想让配置变化生效必须让 Bean 处于 refresh scope，或改用 `@ConfigurationProperties`。

## Leader Election

Spring Cloud Kubernetes 的选主不是用 `Lease`，而是用 **ConfigMap** 抢占与续约。`LeaderProperties` 的前缀是 `spring.cloud.kubernetes.leader`，默认值包括：

- `enabled=true`、`autoStartup=true`；
- `role` 未设置时，通常以 `spring.application.name` 作为 role；
- `configMapName="leaders"`；
- `leaderIdPrefix="leader.id."`；
- `updatePeriod=60s`；
- `createConfigMap=true`（ConfigMap 不存在时自动创建）；
- `publishFailedEvents=false`。

Fabric8 的 `Fabric8LeadershipController` 读取名为 `leaders` 的 ConfigMap，把自己的 leaderId 写到 `leader.id.<role>` key 下；当自己不是 leader 但租约已过期时尝试抢占，已经成为 leader 时在 `updatePeriod` 内续约。应用通过 `LeaderInitiator` 发布 `OnGrantedEvent` / `OnRevokedEvent`，业务侧用 `@EventListener` 或 `LeaderAware` 判断自己是否 leader。

选主只保证「同一时刻最多一个 leader」，不保证「一定有 leader」；如果 ConfigMap 创建失败、RBAC 缺失或所有候选者都失联，业务需要自己处理没有 leader 时的降级逻辑。

## Deployment and Runbook

### Required RBAC

最小权限取决于启用了哪些能力：

| 能力 | 资源 | 动作 |
| :-- | :-- | :-- |
| Discovery（Endpoints） | `services`、`endpoints` | `get` / `list` / `watch` |
| Discovery（EndpointSlice） | `services`、`endpointslices` | `get` / `list` / `watch` |
| ConfigMap 配置 | `configmaps` | `get` / `list` / `watch` |
| Secret 配置 | `secrets` | `get` / `list` / `watch` |
| Reload | 同 ConfigMap / Secret | 额外需要 `watch`（EVENT 模式） |
| Leader Election | `configmaps` | `get` / `create` / `update` / `patch` / `watch` |

`allNamespaces=true` 时需要 ClusterRole；仅当前命名空间时 Role 即可。

### Readiness and Shutdown

- discovery 的 `waitCacheReady=true` 会在缓存同步前阻塞启动；如果关闭该开关，应把 informer 同步状态接入 readiness，避免实例列表为空时仍被 Service 转发流量；
- `SHUTDOWN` / `RESTART_CONTEXT` 策略会关闭 Context，应该同时开启 Boot 的优雅停机，让在途请求先排空；
- 使用 `POD` 模式时，Pod 处于 Terminating 但尚未从 Endpoints 摘除的时间窗内仍可能收到请求，需要 `preStop` sleep 或 readiness 先失败再停机；
- 不要把 Kubernetes API Server 当成低延迟配置中心：ConfigMap 更新到 Pod 看到之间有 watch 传播延迟，强一致配置变更应走滚动发布。

### Common Pitfalls

1. **本地或非 K8s 环境启动报错**：平台探测看 `KUBERNETES_SERVICE_HOST` + `KUBERNETES_SERVICE_PORT`（或任意 `<X>_SERVICE_HOST` / `<X>_SERVICE_PORT` 对，也可用 `spring.main.cloud-platform=kubernetes` 强制指定）；检测不到时 `spring.config.import=kubernetes:` 无法解析。本地开发用 `optional:` 或按 profile 隔离配置；强制走 K8s 平台分支时，仍需能访问 API Server，否则要同时关闭 discovery / config。
2. **`secrets.enabled` 默认关闭**：只配置了 `spring.config.import=kubernetes:` 却没有 Secret 值，先确认是否设置了 `spring.cloud.kubernetes.secrets.enabled=true`。
3. **Service 名与 `spring.application.name` 不一致**：ConfigMap 默认按 `spring.application.name` 取名；如果 ConfigMap 用了别的名字，要配 `spring.cloud.kubernetes.config.name`。
4. **`POD` 模式拿到的是 Pod IP**：跨命名空间调用需要对方 Service 在当前命名空间可见（或 `allNamespaces=true`），且 NetworkPolicy 允许直连 Pod IP；`SERVICE` 模式则走 ClusterIP 与 kube-proxy。
5. **`reload.enabled` 默认 false**：改了 ConfigMap 没反应不是 watch 坏了，先确认 reload 是否开启、`monitoringConfigMaps` 是否为 true、策略是否是 `REFRESH` 且目标 Bean 在 refresh scope 中。
6. **`REFRESH` 无法刷新 `@Value` 和重对象**：`DataSource`、线程池、`@Value` 字段不会自动重建；需要 `RESTART_CONTEXT` 或滚动发布。
7. **选主误以为用 Lease**：5.1.1 的实现写的是 ConfigMap（默认名 `leaders`），RBAC 只给 `leases` 权限不会生效。
8. **同时引入 fabric8 与 client-java**：自动配置条件互斥，可能出现 discovery/config Bean 都没注册；只保留一套客户端与对应 starter。

## Links

- [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md)
- [Spring Cloud Commons](/docs/CS/Framework/Spring_Cloud/Commons.md)
- [Spring Cloud LoadBalancer](/docs/CS/Framework/Spring_Cloud/LoadBalancer.md)
- [Spring Cloud Config](/docs/CS/Framework/Spring_Cloud/Config.md)
- [Spring Boot 外部化配置](/docs/CS/Framework/Spring_Boot/Spring_Boot.md?id=externalized-configuration)
- [Spring Cloud 目录索引](/docs/CS/Framework/Spring_Cloud/README.md)

## References

1. [Spring Cloud Kubernetes Reference](https://docs.spring.io/spring-cloud-kubernetes/reference/)
2. [Spring Cloud Kubernetes Source (5.1.1)](https://github.com/spring-cloud/spring-cloud-kubernetes/tree/v5.1.1)
3. [Spring Cloud Commons: Config Data](https://docs.spring.io/spring-cloud-commons/reference/)
4. [Kubernetes EndpointSlice API](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)