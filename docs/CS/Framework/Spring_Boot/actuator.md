## Introduction

`spring-boot-actuator` 提供 Spring Boot 的**生产就绪能力**：健康检查、指标、配置与 Bean 诊断、日志级别调整、线程 / 堆转储、缓存与定时任务查看。引入 `spring-boot-starter-actuator` 后，端点会被自动发现并按访问级别与暴露配置挂到 HTTP 或 JMX 上。

> **源码基线：`spring-boot-actuator`、`spring-boot-actuator-autoconfigure`、`spring-boot-health`、`spring-boot-security` 4.2.1 官方源码。** 正文片段、默认值与包名均按该版本核对，不引用源码行号；Boot 当前生态基线为 4.2.1。

> [!NOTE]
> Boot 4 把原来单体式的 actuator 拆成更细的模块，**若干常用类型换了包**：
>
> | 类型 | Boot 3 / 3.5 | Boot 4.2.1 |
> | :-- | :-- | :-- |
> | `Health` / `HealthIndicator` / `Status` / `AbstractHealthIndicator` | `org.springframework.boot.actuate.health` | `org.springframework.boot.health.contributor` |
> | `HealthEndpoint` | `org.springframework.boot.actuate.health` | `org.springframework.boot.health.actuate.endpoint` |
> | `EndpointRequest`（端点鉴权匹配器） | `org.springframework.boot.actuate.autoconfigure.security.servlet` | `org.springframework.boot.security.autoconfigure.actuate.web.servlet` |
> | `MeterRegistryCustomizer` | `org.springframework.boot.actuate.autoconfigure.metrics` | `org.springframework.boot.micrometer.metrics.autoconfigure` |
>
> 端点注解（`@Endpoint` / `@ReadOperation` / `@Selector`）、`InfoContributor`、`httpexchanges` 相关类型未搬家；starter 名 `spring-boot-starter-actuator` 也没变。

## Endpoint Access Model

Boot 4 用**访问级别（access）**表达端点能不能访问，这是升级后最容易踩错的地方。但要注意：**4.2.1 仍兼容旧的 `enabled` 属性**，并不是“4.0 起彻底移除”。源码中的解析顺序是：

```java
private Access resolveAccess(String endpointId, Access defaultAccess) {
    String accessKey = "management.endpoint.%s.access".formatted(endpointId);
    String enabledKey = "management.endpoint.%s.enabled".formatted(endpointId);
    Access access = this.properties.getProperty(accessKey, Access.class);
    Boolean enabled = this.properties.getProperty(enabledKey, Boolean.class);
    MutuallyExclusiveConfigurationPropertiesException.throwIfMultipleNonNullValuesIn((entries) -> {
        entries.put(accessKey, access);
        entries.put(enabledKey, enabled);
    });
    if (access != null) {
        return access;
    }
    if (enabled != null) {
        return (enabled) ? Access.UNRESTRICTED : Access.NONE;
    }
    return (this.endpointsDefaultAccess != null) ? this.endpointsDefaultAccess : defaultAccess;
}
```

关键结论：

- **`access` 与 `enabled` 互斥**：同时设置会直接抛 `MutuallyExclusiveConfigurationPropertiesException`，不是“后者覆盖前者”。
- **`enabled` 仍可用但已弃用**：`true` 等价 `UNRESTRICTED`，`false` 等价 `NONE`；新配置一律用 `access`。
- **默认值**：`management.endpoints.access.default` 未设置时使用端点自带的 `@Endpoint(defaultAccess = ...)`；目前只有 `shutdown` 与 `heapdump` 显式声明 `defaultAccess = Access.NONE`，其余端点默认 `UNRESTRICTED`。
- **全局封顶**：`management.endpoints.access.max-permitted` 默认 `UNRESTRICTED`，解析完单个端点与默认值后再用 `Access.cap(maxPermitted)` 封顶。

```java
public enum Access {
    NONE,
    READ_ONLY,
    UNRESTRICTED;

    public Access cap(Access maxPermitted) {
        Assert.notNull(maxPermitted, "'maxPermitted' must not be null");
        return (ordinal() <= maxPermitted.ordinal()) ? this : maxPermitted;
    }
}
```

| 级别 | 含义 |
| :-- | :-- |
| `none` | 完全不可访问，端点 Bean 不会注册 |
| `read-only` | 只允许 `@ReadOperation`（GET / HEAD），写与删除返回 405 |
| `unrestricted` | 读写删除全放行 |

```properties
# 想改成“默认拒绝、逐个放行”的 opt-in 模式
management.endpoints.access.default=none
management.endpoint.loggers.access=read-only

# 全局封顶：即使单端点配了 unrestricted，也会被压回 read-only
management.endpoints.access.max-permitted=read-only
```

### Available = Access + Exposure

这是两个独立维度，端点只有在**两者都满足**时才可用：

- **访问（access）** —— 决定端点 Bean 是否存在、操作级别是否允许；
- **暴露（exposure）** —— 决定它是否挂到 HTTP / JMX 上对外可见。

```properties
management.endpoints.web.exposure.include=health,info,prometheus,metrics
management.endpoints.web.exposure.exclude=env,beans,configprops,heapdump,threaddump
```

- Web 与 JMX 默认都只暴露 `health`；`include` 为空时不是“全暴露”，而是走 `EndpointExposure` 的默认集合。
- `exclude` 优先级高于 `include`；YAML 里 `*` 有特殊含义，必须加引号。
- 默认基础路径 `/actuator`（`management.endpoints.web.base-path` 可改），`/actuator` 本身是发现页，列出所有已暴露端点链接；`management.endpoints.web.discovery.enabled=false` 可关闭。

<div style="text-align: center;">

![Spring Boot 4.2.1 Actuator 端点访问模型](img/boot-actuator-access.svg)

</div>

<p style="text-align: center;">图 1. Spring Boot 4.2.1 Actuator 端点访问模型：单端点配置 → 全局默认 → 端点 defaultAccess 解析出 Access，再经 max-permitted 封顶，最后与 exposure 取交集才 Available。</p>

## Built-in Endpoints

| ID | 用途 | 前置条件 |
| :-- | :-- | :-- |
| `health` | 健康状态与健康组 | — |
| `info` | 应用自定义信息 | — |
| `beans` | 容器内全部 Bean 清单 | — |
| `conditions` | 自动配置匹配 / 不匹配判定及原因 | — |
| `configprops` | 全部 `@ConfigurationProperties`（脱敏） | — |
| `env` | `Environment` 属性（脱敏） | — |
| `mappings` | 请求映射路径 | Web 应用 |
| `metrics` | Micrometer 指标 | — |
| `loggers` | 查看并运行时修改日志级别 | — |
| `caches` | 缓存实例 | 有 `CacheManager` |
| `scheduledtasks` | 定时任务清单 | — |
| `startup` | 启动步骤耗时 | 配置 `BufferingApplicationStartup` |
| `threaddump` | 线程转储 | — |
| `httpexchanges` | 最近 HTTP 请求-响应交换 | 需 `HttpExchangeRepository` Bean |
| `sbom` | 软件物料清单 | CycloneDX / SPDX 生成器 |
| `shutdown` | 优雅关闭 | 默认 `Access.NONE`，仅 jar 部署 |
| `heapdump` | 堆转储 | Web 端点，默认 `Access.NONE` |
| `logfile` | 日志文件内容，支持 Range | 配 `logging.file.name` |
| `prometheus` | Prometheus 抓取格式 | `micrometer-registry-prometheus` |

<div style="text-align: center;">

![Spring Boot 4.2.1 Actuator 端点地图与健康分组](img/boot-actuator-endpoints.svg)

</div>

<p style="text-align: center;">图 2. Spring Boot 4.2.1 Actuator 端点地图与健康分组：端点经 EndpointDiscoverer 发现，再按 access、exposure 暴露到 Web / JMX；健康端点聚合 HealthIndicator 并按 group 输出。</p>

把管理流量与业务流量隔开：

```properties
management.server.port=8081
management.server.address=127.0.0.1
```

独立管理端口会启动独立的连接器与线程池；该端口不受业务端口的自定义 `SecurityFilterChain` 保护，需要单独加安全配置或网络层限制。

## Health Check

### HealthContributor Model

Boot 4.2.1 的健康模型是源模型（`spring-boot-health` 模块）：

```java
public sealed interface HealthContributor permits HealthIndicator, CompositeHealthContributor {
}
```

- `HealthIndicator` 返回单个 `Health`；
- `CompositeHealthContributor` 把若干 Contributor 聚合成树；
- `HealthContributorRegistry` 收集容器里的 `HealthContributor`，`HealthEndpoint` 再按 group 过滤输出。

内置指示器按 classpath 自动装配：`DataSourceHealthIndicator`、`RedisHealthIndicator`、`RabbitHealthIndicator`、`KafkaHealthIndicator`、`DiskSpaceHealthIndicator`、`PingHealthIndicator`，以及 `LivenessStateHealthIndicator` / `ReadinessStateHealthIndicator`。多数只验证**连通性**：例如 AMQP 指示器只是连上 broker 读一个服务端属性就返回 UP，不检查队列积压与消费者数量。“broker 可达 + 零消费者 + 队列积压两小时”依然显示 UP，业务可用性要自己写指示器。

### Custom Indicators

类名去掉 `HealthIndicator` 后缀即健康项 id（`OrdersQueueHealthIndicator` → `ordersQueue`）：

```java
import org.springframework.boot.health.contributor.Health;
import org.springframework.boot.health.contributor.HealthIndicator;

@Component
public class OrdersQueueHealthIndicator implements HealthIndicator {

    @Override
    public Health health() {
        int pending = queueDepth();
        return pending > 1_000
                ? Health.down().withDetail("pending", pending).build()
                : Health.up().withDetail("pending", pending).build();
    }
}
```

响应式栈实现 `ReactiveHealthIndicator`，返回 `Mono<Health>`——必须非阻塞，里面调阻塞客户端会拖垮事件循环。

### Detail Display and Status Mapping

```properties
management.endpoint.health.show-details=when-authorized   # always / never / when-authorized
management.endpoint.health.show-components=when-authorized
management.endpoint.health.roles=ENDPOINT_ADMIN
```

`show-details` 与 `show-components` 默认都是 `never`：只返回 `UP` / `DOWN` 等整体状态，不暴露组件细节。`always` 会把数据库地址、中间件版本、异常堆栈暴露给任何能访问端点的人，生产应使用 `when-authorized`。

整体状态与 HTTP 返回码的对应由 `HttpCodeStatusMapper` 决定：默认 `DOWN` / `OUT_OF_SERVICE` → 503，`UP` / `UNKNOWN` → 200。**不要用状态码判断细节**，看响应里的 `status` 字段。

## Health Groups and Kubernetes Probes

健康组把若干指示器打包成子路径：

```properties
management.endpoint.health.group.custom.include=db,redis,ordersQueue
```

访问 `/actuator/health/custom` 只看这几项。K8s 探针基于两个内置组，4.2.1 的 `AvailabilityProbesAutoConfiguration` 条件是：

```java
@ConditionalOnClass(name = "org.springframework.boot.actuate.endpoint.annotation.Endpoint")
@ConditionalOnBooleanProperty(name = "management.endpoint.health.probes.enabled", matchIfMissing = true)
@EnableConfigurationProperties(HealthEndpointProperties.class)
public final class AvailabilityProbesAutoConfiguration {
    // ...
}
```

也就是说，**在 4.2.1 中探针默认开启**（`matchIfMissing = true`），不再需要显式写 `management.endpoint.health.probes.enabled=true`；需要关闭时显式设 false。额外路径默认关闭：

```properties
management.endpoint.health.probes.add-additional-paths=true   # 额外暴露 /livez、/readyz
```

| 探针 | 路径 | 语义 | 失败后果 |
| :-- | :-- | :-- | :-- |
| Liveness | `/actuator/health/liveness`（或 `/livez`） | 进程是否卡死 | K8s **重启**容器 |
| Readiness | `/actuator/health/readiness`（或 `/readyz`） | 能否接收流量 | K8s **摘除**端点，不重启 |

> [!WARNING]
> **liveness 绝不应依赖外部系统**。若把数据库检查放进 liveness，数据库抖动会让 K8s 重启**所有**实例，把局部故障放大成全面雪崩。依赖关系应放进 readiness。

进入 graceful shutdown 时 readiness 先转为 `REFUSING_TRAFFIC`，K8s 摘流量，应用再处理完存量请求——配合 `server.shutdown=graceful` 才能无损发布。

## HTTP Exchange Records

旧的 `/actuator/httptrace` 与 `HttpTraceRepository` 在 Boot 3 已更名为 `httpexchanges` / `HttpExchangeRepository`：

```java
import org.springframework.boot.actuate.web.exchanges.HttpExchangeRepository;
import org.springframework.boot.actuate.web.exchanges.InMemoryHttpExchangeRepository;

@Configuration
class HttpExchangeConfig {

    @Bean
    HttpExchangeRepository httpExchangeRepository() {
        return new InMemoryHttpExchangeRepository();
    }
}
```

```properties
management.endpoints.web.exposure.include=health,httpexchanges
management.httpexchanges.recording.include=TIME_TAKEN,REQUEST_HEADERS
```

它记录时间戳、principal、session、请求 / 响应头与耗时；但内存环形缓冲有上限、多实例不聚合、重启即丢，只适合开发期排查。生产可观测性交给 Micrometer Tracing / OpenTelemetry，见 [tracing](/docs/CS/Framework/Spring_Boot/tracing.md)。

## Custom Endpoints

`@Endpoint` 是技术无关的端点声明，`@WebEndpoint` 限定 Web 暴露，`@JmxEndpoint` 限定 JMX：

```java
@Component
@Endpoint(id = "features")
class FeaturesEndpoint {

    @ReadOperation
    public Map<String, Boolean> features() {
        return Map.of("newCheckout", toggle.isEnabled("newCheckout"));
    }

    @WriteOperation
    public void toggle(@Selector String name, boolean enabled) {
        toggle.set(name, enabled);
    }
}
```

`@ReadOperation` 映射 GET、`@WriteOperation` 映射 POST、`@DeleteOperation` 映射 DELETE；`@Selector` 声明路径变量（`/actuator/features/{name}`）。

> [!NOTE]
> 在 `management.endpoints.access.max-permitted=read-only` 下，自定义端点上的 `@WriteOperation` 会**返回 405 而不是报错**，容易误以为代码没生效。需要写操作时显式放开：`management.endpoint.features.access=unrestricted`。

旧的 `@ControllerEndpoint` / `@ServletEndpoint` 已不再使用，新代码统一走 `@Endpoint` + `EndpointWebExtension` / `EndpointExtension`。

## Endpoint Security

Actuator 端点会泄露 Bean 结构、环境变量、配置属性，`heapdump` 更能直接导出内存中的密钥与用户数据。分三层防护：

1. **只暴露必要的**：用显式列表替代 `include=*`；`env`、`configprops`、`beans`、`heapdump`、`threaddump` 默认不暴露。
2. **独立管理端口并限制网络可达**：`management.server.port` + 内网 / 集群访问控制。
3. **接入 Spring Security**：存在自定义 `SecurityFilterChain` 时 Boot 的自动保护会退避，需自己配一条链：

```java
import org.springframework.boot.security.autoconfigure.actuate.web.servlet.EndpointRequest;

@Bean
@Order(1)
SecurityFilterChain actuatorSecurity(HttpSecurity http) throws Exception {
    http.securityMatcher(EndpointRequest.toAnyEndpoint())
        .authorizeHttpRequests(auth -> auth
                .requestMatchers(EndpointRequest.to("health", "info")).permitAll()
                .anyRequest().hasRole("ENDPOINT_ADMIN"))
        .httpBasic(Customizer.withDefaults());
    return http.build();
}
```

用 `EndpointRequest` 而非硬编码 `/actuator/**`，改基础路径时安全策略不会失效。详见 [Spring Security](/docs/CS/Framework/Spring/Security.md)。

## Metrics and Prometheus

`/actuator/metrics` 提供交互式查询，`/actuator/prometheus` 提供抓取端点：

```properties
management.endpoints.web.exposure.include=health,info,prometheus
management.metrics.tags.application=${spring.application.name}
```

> [!WARNING]
> 最危险的指标问题是**标签基数爆炸**：把用户 ID、订单号、原始 URL 当 tag，时间序列数量会随请求量线性增长，最终拖垮 Prometheus。用 `MeterFilter` 兜底，把 URI 归并为模板路径：
>
> ```java
> @Bean
> MeterFilter replaceUriTag() {
>     return MeterFilter.replaceTagValues("uri", uri -> uri.replaceAll("\\d+", "{id}"));
> }
> ```

## Common Pitfalls

1. **配了 `exposure.include=*` 仍 404**：端点 `access=none`、`max-permitted` 封顶、或自定义 `SecurityFilterChain` 返回 401/403 都不是 404；先看 `/actuator/conditions` 与 `EndpointDiscoverer` 日志。
2. **同时写 `enabled` 和 `access`**：启动期抛 `MutuallyExclusiveConfigurationPropertiesException`，删掉 `enabled`。
3. **以为探针默认关闭**：4.2.1 中 `probes.enabled` 缺省为 true，liveness/readiness 组已自动注册；要关闭显式设 false。
4. **把数据库检查塞进 liveness**：数据库故障触发 K8s 重启风暴，应放 readiness。
5. **`show-details=always` 暴露连接串**：生产用 `when-authorized` 并配 `management.endpoint.health.roles`。
6. **自定义端点写操作 405**：检查 `max-permitted` 与单端点 `access=unrestricted`。
7. **管理端口没有安全保护**：独立 `management.server.port` 不经过业务端口的安全链，必须单独配 Security 或只监听内网地址。

## Links

- [Spring Boot 枢纽页](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [Spring Boot 启动流程](/docs/CS/Framework/Spring_Boot/Start.md)
- [Spring Boot Test](/docs/CS/Framework/Spring_Boot/Test.md)
- [Spring Boot Cache](/docs/CS/Framework/Spring_Boot/cache.md)
- [Spring Security](/docs/CS/Framework/Spring/Security.md)
- [Spring Boot Tracing](/docs/CS/Framework/Spring_Boot/tracing.md)

## References

1. [Spring Boot Reference：Actuator Endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
2. [Spring Boot Reference：Health Information](https://docs.spring.io/spring-boot/reference/actuator/health.html)
3. [Spring Boot Reference：Recording HTTP Exchanges](https://docs.spring.io/spring-boot/reference/actuator/http-exchanges.html)
4. [Spring Boot Reference：Metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
5. [Spring Boot Reference：Kubernetes Probes](https://docs.spring.io/spring-boot/reference/actuator/kubernetes-probes.html)