## Introduction

**Spring Cloud Config** 是 Spring Cloud 的集中配置中心：服务端把 Git、文件系统、Vault 等后端暴露为统一 HTTP API，客户端在启动的 **ConfigData** 阶段按 `application / profile / label` 拉取配置，注入 Spring `Environment`。它是 **拉模型 + 显式刷新**，不是注册中心，也不主动推送配置内容。

> **源码基线：Spring Cloud 2026.0.1（Paddington）→ `spring-cloud-config-server`、`spring-cloud-config-client`、`spring-cloud-config-monitor` 5.1.1，对应 Spring Boot 4.2.1、Spring Framework 7.1.1。** 本页默认值、配置前缀与类名按该版本源码核对；JSON 序列化已切到 **Jackson 3（`tools.jackson`）**。

三个组件分工：

| 模块 | 作用 |
| :-- | :-- |
| `spring-cloud-config-server` | 配置服务端：暴露 `EnvironmentController`、资源端点、加解密端点与可选 `/monitor` webhook |
| `spring-cloud-config-client` | 配置客户端：把 `spring.config.import=configserver:` 解析成远程 `PropertySource` |
| `spring-cloud-config-monitor` | 可选：接收 Git webhook，解析改动路径并按服务名通知刷新 |

> [!NOTE]
> **Bootstrap 上下文自 Spring Cloud 2020.0 起默认禁用**。新项目使用 `spring.config.import=configserver:`，不要再按旧资料引入 `spring-cloud-starter-bootstrap` 或写 `bootstrap.yml`。如果在 classpath 上引入客户端却没写 `spring.config.import`，`ConfigServerConfigDataMissingEnvironmentPostProcessor` 默认会直接让启动失败（见下文排障）。

## How It Works

一次配置拉取发生在 BeanFactory 刷新之前，因此远程配置能影响几乎一切自动配置；也正因为早于单例创建，运行中改配置不会自动作用于已实例化的 Bean。

<div style="text-align: center;">

![Spring Cloud Config 5.1.1 配置拉取请求链路](img/cloud-config-request-flow.svg)

</div>

<p style="text-align: center;">图 1. Spring Cloud Config 5.1.1 配置拉取请求链路：客户端 ConfigData 解析、Config Server 仓库选择、PropertySource 合并与失败处理。</p>

客户端解析链路的要点：

1. `ConfigServerConfigDataLocationResolver` 识别 `configserver:` 前缀，解析 `profile`、`label`、`optional:` 与 `spring.cloud.config.*`，并注册 `ConfigServerInstanceMonitor`（服务发现场景）。
2. `ConfigServerConfigDataLoader` 通过 `ConfigServerInstanceProvider` 找实例、发起 HTTP 请求，把返回的 `PropertySource` 交给 ConfigData 环境。
3. 远程 `PropertySource` 默认 **优先级高于本地 application.yml**，但低于命令行参数、系统属性等更高优先级来源。多个 Config Server 实例或 `uri[0]` 列表都按客户端策略合并。

请求 URL 与 Config Server 控制器（`EnvironmentController`）对应关系：

| 客户端请求 | 说明 |
| :-- | :-- |
| `GET /{application}/{profile}` | 返回 `Environment` JSON，label 取服务端默认分支 |
| `GET /{application}/{profile}/{label}` | 指定分支 / 标签 / commit |
| `GET /{application}-{profile}.yml` 或 `.properties` | 按文件格式返回，注意 `label` 需放在最前：`/{label}/{application}-{profile}.yml` |
| `POST /encrypt`、`POST /decrypt` | 服务端加解密（需配置密钥） |
| `POST /monitor` | webhook 入口（引入 monitor 模块后） |

## Config Server

### Enable and Configure

```java
@SpringBootApplication
@EnableConfigServer
public class ConfigServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(ConfigServerApplication.class, args);
    }
}
```

`@EnableConfigServer` 只引入 `ConfigServerConfiguration` 并打上 `Marker`；真正装配由 `ConfigServerAutoConfiguration` 完成，它受 `spring.cloud.config.server.enabled=true`（缺省开启）与 `Marker` 存在两个条件约束，然后按需导入仓库、加密与 MVC 配置。

```java
@Configuration(proxyBeanMethods = false)
@ConditionalOnBean(ConfigServerConfiguration.Marker.class)
@ConditionalOnProperty(name = ConfigServerProperties.PREFIX + ".enabled", matchIfMissing = true)
@EnableConfigurationProperties(ConfigServerProperties.class)
@Import({ EnvironmentRepositoryConfiguration.class, CompositeConfiguration.class, ResourceRepositoryConfiguration.class,
        ConfigServerEncryptionConfiguration.class, ConfigServerMvcConfiguration.class,
        ResourceEncryptorConfiguration.class })
public class ConfigServerAutoConfiguration {
}
```

`ConfigServerProperties` 前缀为 `spring.cloud.config.server`，常用项与默认值（5.1.1）：

| 属性 | 默认值 | 说明 |
| :-- | :-- | :-- |
| `spring.cloud.config.server.bootstrap` | `false` | 让 Config Server 自己也从远程仓库初始化 Environment，会拖慢启动，嵌入其他应用时才用 |
| `prefix` | 空 | 配置资源路径前缀；嵌入应用不想改 context-path 时使用 |
| `default-label` | 仓库默认值 | Git 缺省分支；JGit 默认先试 `main`，`try-master-branch=true` 时再回退 `master` |
| `default-application-name` / `default-profile` | `application` / `default` | 请求缺省时的名称与 profile |
| `overrides` | 空 | 无条件覆盖所有客户端的键值，优先级最高，慎用 |
| `accept-empty` | `true` | 找不到配置时返回空环境（200）；设为 `false` 才返回 404 |
| `fail-on-composite-error` | `true` | 复合仓库任一子仓库报错就整体失败；Vault 可选仓库场景可关 |
| `ignore-unresolvable-nested-placeholders` | `false` | 允许 YAML/JSON 响应中保留无法解析的嵌套占位符 |
| `encrypt.enabled` | `true` | 返回给客户端前解密 `{cipher}` 内容 |
| `encrypt.plain-text-encrypt` | `false` | 是否对纯文本资源端点也解密 |

### EnvironmentRepository Selection

服务端核心接口只有一个方法，所有后端（Git、Native、Vault、JDBC、对象存储等）都实现它：

```java
public interface EnvironmentRepository {
    Environment findOne(String application, String profile, String label);
}
```

`EnvironmentRepositoryConfiguration` 通过 `@ConditionalOnMissingBean` 与 `@Order` 选择生效的实现；存在多个时由 `CompositeEnvironmentRepository` 按 `order` 合并（同 key 时 order 靠前的优先）。常见仓库：

| 仓库 | 前缀 | 适用与注意 |
| :-- | :-- | :-- |
| Git（默认） | `spring.cloud.config.server.git` | 最常用。`clone-on-start=false` 首次请求才克隆；`refresh-rate=0` 每次请求都尝试拉取；`timeout=5` 秒；`force-pull=false` |
| Native | `spring.cloud.config.server.native` | 直接读本地文件目录，适合容器镜像内烘焙配置；`search-locations` 默认空，`default-label=master` |
| Vault | `spring.cloud.config.server.vault` | 密钥、动态凭证；后端以 KV/数据库等方式暴露，注意 `fail-on-composite-error` |
| JDBC | `spring.cloud.config.server.jdbc` | 配置存表，适合已有关系库；需 `JdbcTemplate` |
| Redis / MongoDB | `spring.cloud.config.server.redis` / `.mongodb` | 配置放 KV / 文档库，注意运维与备份 |
| AWS S3 / Parameter Store / Secrets Manager | `spring.cloud.config.server.aws-*` | 云上密钥与参数托管 |
| GCS / Google Secret Manager / Parameter Manager | `spring.cloud.config.server.gcs` / `.google-*` | GCP 托管 |
| CredHub | `spring.cloud.config.server.credhub` | Cloud Foundry 体系密钥管理 |

Git 仓库的搜索路径默认是根目录 `/`，即 `spring.cloud.config.server.git.search-paths` 缺省并不指向 `application` 子目录。多仓库可用 `git.repos.*.pattern` 按应用名匹配，每个仓库有独立 `search-paths` 与 `order`。配置文件的典型目录结构：

```text
config-repo/
├── application.yml            # 所有应用共享
├── order-service.yml          # 应用级默认
├── order-service-dev.yml      # 应用 + profile
└── native/
    └── prod/
        └── application.yml    # Native 后端示例
```

> [!IMPORTANT]
> **`refresh-rate` 是 Config Server 拉 Git 的节流参数，不是客户端刷新频率。** 默认 `0` 表示每次请求都拉；生产环境设成几十秒可以减轻 Git 压力，但配合 `/monitor` webhook 时 Monitor 会调用 `expireRefreshRate` 让命中仓库立即拉取，否则就要等节流窗口过完。

### Health and Encryption

- **健康检查**：`ConfigServerHealthIndicator` 通过 `EnvironmentRepository` 探测仓库；`spring.cloud.config.server.health.enabled` 缺省 true，可纳入 `/actuator/health`。客户端侧 `ConfigServerHealthIndicator` 使用 Boot 4 的 `org.springframework.boot.health.contributor.AbstractHealthIndicator`，结果缓存 `health.config.time-to-live=5m`，不要拿它做过细的可用性探测。
- **加密**：配置里写 `{cipher}<base64>`，服务端返回前解密成明文。密钥来自对称 `encrypt.key`（或旧式 `ENCRYPT_KEY` 环境变量）或 `encrypt.keystore.*`（RSA 密钥库，`location` / `password` / `alias` / `secret`）。`/encrypt` 与 `/decrypt` 端点是管理接口，**必须只在内网可达，且不要在日志里打印明文**。
- **覆盖优先级**：`spring.cloud.config.server.overrides.*` > 仓库返回的 `PropertySource`；仓库内则是 `application` → 应用名 → profile 的逐层覆盖，label 目录在 `Native` 中有自己的匹配规则。

## Config Client

### Import and Properties

```yaml
spring:
  application:
    name: order-service
  config:
    import: configserver:http://config-server:8888
    # 可选写法：optional:configserver: 连不上时继续启动
```

也可以把 URI 放在客户端属性里，`spring.config.import=configserver:` 不带地址时使用 `spring.cloud.config.uri`：

```yaml
spring:
  cloud:
    config:
      uri: http://config-server:8888
      name: order-service
      profile: prod
      label: main
      fail-fast: true
```

`ConfigClientProperties` 前缀 `spring.cloud.config`，关键默认值：

| 属性 | 默认值 | 说明 |
| :-- | :-- | :-- |
| `enabled` | `true` | 关掉客户端配置加载 |
| `uri` | `http://localhost:8888` | 可配置多个；`multiple-uri-strategy` 默认 `ALWAYS`（任何错误都试下一个），可改 `CONNECTION_TIMEOUT_ONLY` |
| `name` | 取 `spring.application.name`，再缺省 `application` | 发送给服务端的应用名 |
| `profile` | `default` | 可用逗号组合，如 `prod,db` |
| `label` | `null` | 为空时用服务端 `default-label` |
| `fail-fast` | `false` | 拉取失败是否直接启动失败；与 `optional:` 语义相反 |
| `import-check` | `true` | classpath 有客户端却没声明 `spring.config.import` 时启动失败 |
| `request-connect-timeout` / `request-read-timeout` | 10s / 185s | HTTP 超时，读超时默认 3 分 5 秒 |
| `send-state` | `true` | 请求带 `X-Config-State`，服务端返回状态用于客户端判断配置是否变化 |
| `media-type` | `application/vnd.spring-cloud.config-server.v2+json` | 响应媒体类型，v2 是当前默认 |
| `headers` | 空 | 自定义请求头，如内部服务鉴权 |
| `discovery.enabled` | `false` | 通过注册中心找 Config Server；`service-id` 默认 `configserver` |
| `watch` | 无默认类 | 可选轮询：`initialDelay=180s`、`delay=500ms`，仅当 state 变化才刷新 |

> [!WARNING]
> **`spring.cloud.config.retry.enabled` 默认 `false`，且只在 `fail-fast=true` 时生效**；开启后默认 `initial-interval=1000ms`、`multiplier=1.1`、`max-interval=2000ms`、`max-attempts=6`。5.1.0 起 `use-random-policy` 已弃用并计划移除，改为确定式指数退避，新配置不要依赖随机退避。

### Client Startup and Failure

- **`optional:configserver:`**：连不上、404 或返回空环境时继续启动，用本地配置兜底；适合不希望配置中心成为启动强依赖的场景。
- **`spring.cloud.config.fail-fast=true`**：任何配置拉取异常都快速失败；可叠加 `retry.enabled=true` 做启动重试。
- **缺 `spring.config.import`**：`ConfigServerConfigDataMissingEnvironmentPostProcessor` 抛 `ImportException`，提示加 `configserver:`、改 `optional:configserver:`，或显式关闭 `spring.cloud.config.enabled=false` / `import-check.enabled=false`。
- **NotFound / 空环境**：服务端 `accept-empty=true` 时返回 200 + 空 `propertySources`；客户端不会报错，要确认路径与 `name/profile/label` 是否匹配。

### Health, Metrics and Security

客户端健康指标由 `ConfigServerHealthIndicator` 提供，底层同样走当前 `EnvironmentRepository` 或 Config Client 拉取；`health.config.time-to-live` 默认 5 分钟，避免每次健康检查都打 Config Server。服务端响应与客户端请求都已融入 Boot 的 Observation 体系（`DocumentedConfigObservation`、`ObservationEnvironmentRepositoryWrapper`），可在 Actuator 指标与 trace 中看到配置仓库调用。

鉴权常用两种方式：Config Server 前挂 Spring Security / 网关，客户端用 `spring.cloud.config.username/password` 或 `headers.Authorization`；客户端 token 可用 `spring.cloud.config.token` 发到服务端 `X-Config-Token` 头（配合 Vault 等后端）。生产环境务必走 HTTPS，密钥不要写进 Git 明文。

## Refresh and Push

Config Server 不主动修改客户端内存，刷新分为“客户端主动拉”和“服务端通知客户端拉”两条路径：

```text
客户端主动：POST /actuator/refresh → ContextRefresher.refresh() → 重新拉 PropertySource → EnvironmentChangeEvent → 清除 RefreshScope 缓存
服务端推送：Git webhook → Config Server /monitor → 解析改动服务名 → Bus RefreshRemoteApplicationEvent 或 HTTP POST /actuator/refresh
```

<div style="text-align: center;">

![Spring Cloud Config 5.1.1 配置刷新与推送链路](img/cloud-config-refresh-flow.svg)

</div>

<p style="text-align: center;">图 2. Spring Cloud Config 5.1.1 配置刷新与推送链路：/monitor 解析 webhook、Bus/HTTP 通知目标实例、ContextRefresher 清除 @RefreshScope。</p>

- **`@RefreshScope`**：Bean 变成 ScopedProxy，方法调用时才从缓存取实例；refresh 后缓存清空，下一次调用重建。普通单例已经把旧值注入到字段里，**不会自动改变**；`@ConfigurationProperties` Bean 会重新绑定，但依赖它的普通单例仍持有旧引用。
- **`/actuator/refresh`**：由 `spring-cloud-context` 的 `RefreshEndpoint` 提供，只在引入 Actuator 且端点暴露时可用。默认无认证时**绝对不要暴露到公网**。
- **Spring Cloud Bus**：引入 Bus 后，Monitor 的 `BusPropertyPathNotifier` 发布 `RefreshRemoteApplicationEvent`，目标实例按 destination 匹配并刷新；没有 Bus 时 Monitor 用 `HttpPropertyPathNotifier` 逐个实例 `POST /actuator/refresh`（需服务发现能枚举实例，端点是 `/actuator/refresh` 或实例元数据 `refresh-endpoint`）。
- **Git 仓库节流**：Monitor 的 `PropertyPathEndpoint` 会先 `expireRefreshRate` 命中仓库，再通知服务；如果绕过 Monitor 直接调客户端 refresh，服务端仍受 `refresh-rate` 节流，可能返回旧配置。
- **回滚原则**：先在单实例灰度 refresh，观察 `/actuator/env` 与业务指标，再推向全量；数据库地址、序列化契约、线程池大小这类不适合热更新的配置不要加 `@RefreshScope`。

## High Availability and Operations

- **Config Server 无状态**：多实例部署即可；Git 本地克隆目录放独立磁盘，多个实例不要共享同一个 `basedir`，避免 JGit 锁竞争。
- **客户端多 URI**：`spring.cloud.config.uri` 可写多个地址，`multiple-uri-strategy=ALWAYS` 时任意错误会尝试下一个；也可以前挂负载均衡器。
- **服务发现**：`spring.cloud.config.discovery.enabled=true` 后客户端通过 `DiscoveryClient` 找 `configserver`，适合实例地址动态变化；注意 `ConfigServerInstanceMonitor` 会在实例变化时刷新。
- **配置仓库隔离**：生产与测试配置分仓库或分 label/branch 管理；从分支做发布时给 label 传 tag/commit 可做到可审计的配置版本。
- **监控**：对 Config Server 的 `/actuator/health`、Git 拉取耗时、`/monitor` 调用失败率建告警；客户端快照配置应保留最近可用版本，避免配置中心故障放大启动失败。

## Other Backends and Alternatives

Config Server 可以挂多种后端，但“配置中心”本身不止 Spring Cloud Config 一种实现：

| 方案 | 特点 | 适用 |
| :-- | :-- | :-- |
| **Spring Cloud Config + Git** | 生态原生、版本审计强、拉模型 + 刷新 | 已有 Git 流程、Spring Cloud 体系 |
| **Nacos** | 配置 + 注册中心一体，支持长轮询推送、命名空间隔离 | 国内微服务常用，需要动态推送 |
| **Consul KV** | 与 Consul 服务发现同控制面 | 已经使用 Consul 的集群 |
| **Apollo** | 独立配置中心，灰度发布、权限与审计完善 | 中大型组织，多语言接入 |
| **Zookeeper** | 强一致树形节点 + Watch | 已有 ZooKeeper 体系，配置量不大 |

本仓库对 Consul 的配置与发现细节见 [Consul](/docs/CS/Framework/Spring_Cloud/Consul.md)，Apollo 见 [Apollo](/docs/CS/Framework/Apollo/Apollo.md)，Nacos 见 [Nacos](/docs/CS/Framework/nacos/Nacos.md)。只想用 Consul KV 做配置时不必再套 Config Server；反过来，需要 Git 版本审计和 Spring 原生 PropertySource 语义时 Config Server 仍是首选。

## Common Pitfalls

1. **还在用 `bootstrap.yml`**：Boot 4 / Cloud 5.1 默认不启用 bootstrap 上下文，必须 `spring.config.import=configserver:`。
2. **引入客户端但没写 import**：启动直接报 `No spring.config.import property has been defined`，加 `optional:configserver:` 或关掉 `import-check.enabled`。
3. **`refresh-rate` 与客户端刷新混淆**：前者是服务端 Git 拉取节流，后者是 `/actuator/refresh` / Bus；两者都要对，配置才会及时生效。
4. **改配置没生效**：先确认 Config Server 返回内容（`curl .../order-service/prod/main`），再确认客户端是否触发 refresh，最后确认 Bean 是否是 `@RefreshScope`。
5. **`accept-empty=true` 掩盖路径错误**：404 变成 200 空环境，客户端以为配置生效；排障时临时看服务端返回是否为空。
6. **多实例共享 Git `basedir`**：常见于共享 NFS 的部署，会出现锁冲突与“某实例拉到旧提交”；每个实例本地独立目录或改 Native/其他后端。
7. **把 `/monitor`、`/encrypt`、`/decrypt`、`/actuator/refresh` 暴露公网**：这些端点可以改写配置视图或泄露明文，必须限制在内网并做鉴权。

## Links

- [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md)
- [Consul](/docs/CS/Framework/Spring_Cloud/Consul.md)
- [Spring Boot 启动流程](/docs/CS/Framework/Spring_Boot/Start.md)
- [Spring Boot Actuator](/docs/CS/Framework/Spring_Boot/actuator.md)
- [Spring Environment](/docs/CS/Framework/Spring/Environment.md)
- [Apollo](/docs/CS/Framework/Apollo/Apollo.md)

## References

1. [Spring Cloud Config Reference](https://docs.spring.io/spring-cloud-config/reference/)
2. [Spring Cloud Config Server API](https://docs.spring.io/spring-cloud-config/docs/current/reference/html/#_environment_repository)
3. [Spring Cloud Commons：Config Data](https://docs.spring.io/spring-cloud-commons/reference/spring-cloud-commons/application-context-services.html)
4. [Spring Cloud Release Train 2026.0](https://spring.io/projects/spring-cloud)