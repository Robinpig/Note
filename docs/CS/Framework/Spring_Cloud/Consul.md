## Introduction

Consul 是 HashiCorp 的服务网络方案，提供**服务发现、健康检查、KV 存储、多数据中心**与可选的服务网格能力（mTLS、意图授权）。Spring Cloud Consul 把这些能力包装成 Spring 风格的自动装配：注册发现走 `DiscoveryClient`，配置走 `ConsulConfigDataLoader` 与 KV 阻塞查询。

一句话定位：**Consul 是带 Raft 强一致目录与健康检查的控制面**。每个业务节点跑一个本机 **client agent**，注册、健康检查、查询都先落到 agent，再由 agent 转发给 server 集群，这一模型决定了 Spring Cloud Consul 的许多行为细节。

> **源码基线：Spring Cloud 2026.0.1（Paddington）→ `spring-cloud-consul-core`、`spring-cloud-consul-discovery`、`spring-cloud-consul-config` 5.1.1，对应 Spring Boot 4.2.1、Spring Framework 7.1.1。** 本页默认值、配置前缀与类名按该版本源码核对；Boot 4 的健康检查基类已迁到 `org.springframework.boot.health.contributor`。

```shell
consul agent -dev
```

## Architecture

Consul 分控制面与数据面：

- **Server 集群**：保存服务目录与健康状态，用 **Raft** 保证一致性，建议 3 或 5 个节点；所有写请求经 leader。
- **Client agent**：部署在**每个业务节点**上，本身不持久化目录数据；它把注册/查询转发给 server，并**在本机执行健康检查**。检查由离服务最近的 agent 执行，而不是 server 远程探测。
- **数据面（可选）**：sidecar proxy 组成服务网格，透明处理 mTLS 与流量治理；Spring Cloud Consul 的接入通常不依赖这一层。

Spring Cloud Consul 的三条主链路：

1. **注册**：`WebServerInitializedEvent` → `ConsulAutoServiceRegistration` → 本机 agent。
2. **发现**：`ConsulDiscoveryClient` / `ConsulReactiveDiscoveryClient` → 本机 agent `Health` API → 交给 LoadBalancer。
3. **配置**：`spring.config.import=consul:...` → `ConsulPropertySources` 展开 KV 路径 → `ConfigWatch` 阻塞查询触发刷新。

## Service Discovery

### Registration

引入 starter 后，`ConsulAutoServiceRegistration` 监听 `WebServerInitializedEvent`，在端口确定后向本机 agent 注册服务实例：

```yaml
spring:
  application:
    name: order-service
  cloud:
    consul:
      host: localhost
      port: 8500
      discovery:
        register: true
        instance-id: ${spring.application.name}:${random.value}
        service-name: ${spring.application.name}
        prefer-ip-address: true
        health-check-path: /actuator/health
        health-check-interval: 10s
        tags:
          - version=2.0
          - zone=cn-north
```

`ConsulDiscoveryProperties`（前缀 `spring.cloud.consul.discovery`）中与注册相关的默认值（5.1.1）：

| 属性 | 默认值 | 说明 |
| :-- | :-- | :-- |
| `register` | `true` | 是否自动注册；只做消费者时设 false |
| `deregister` | `true` | 关闭容器时是否注销 |
| `register-health-check` | `true` | 是否同时注册健康检查 |
| `health-check-path` | `/actuator/health` | HTTP 检查路径 |
| `health-check-interval` | `10s` | HTTP 检查周期 |
| `prefer-ip-address` | `false` | 默认用 hostname；容器/多网卡环境建议改为 true |
| `fail-fast` | `true` | 注册失败是否让应用启动失败；设为 false 只记警告 |
| `query-passing` | `false` | 发现时是否只返回 passing 实例（重要：默认查全部健康状态） |
| `management-tags` / `management-suffix` | 空 / `management` | 管理端口作为独立服务注册时使用 |
| `tags` / `metadata` | 空 | 透传给 Consul，可被 LoadBalancer 元数据路由与 Gateway 消费 |

要点：

- **`instance-id` 必须唯一**。同服务多实例 id 冲突会互相覆盖，表现为“服务列表里时有时无”；`include-hostname-in-instance-id` 默认 false，可用 `${spring.application.name}:${spring.cloud.client.ip-address}:${server.port}` 这类稳定值。
- **注册失败是否重试**：`ConsulServiceRegistry` 在 `fail-fast=true`（默认）时抛异常让启动失败，`false` 时只记 warning；`ConsulAutoServiceRegistration` 的 `start()` 标了 `@Retryable`，但需要 classpath 上有 Spring Retry 才生效，否则要靠容器平台重启兜底。
- **多端口（管理端点独立端口）**：开启 `management.server.port` 时会把管理服务也注册成单独实例，配合 `management-tags` 与 `management-suffix` 区分，避免把 actuator 端点当成业务实例打流量。

### Health Check

| 模式 | 配置 | 适用 |
| :-- | :-- | :-- |
| **HTTP check**（默认） | `health-check-path` + `health-check-interval` | agent 周期性 GET `/actuator/health`，要求 actuator 可用 |
| **TTL check** | `heartbeat.enabled: true` | 服务主动续约，适合 NAT 后 agent 无法回连服务的场景 |
| **Script / TCP** | Consul 侧配置 | 非 HTTP 服务 |

TTL 模式默认值（`HeartbeatProperties`，前缀 `spring.cloud.consul.discovery.heartbeat`）：

- `enabled` 默认 **`false`**，不显式打开始终走 HTTP check；
- `ttl=30s`，`interval-ratio=2/3`，`use-actuator-health=true`：续约间隔约 20 秒，续约时参考 Actuator 健康状态；
- 续约失败只记警告并在下一次心跳重试，**不是立即注销**。

> [!WARNING]
> **TTL 模式下心跳线程依赖 `TtlScheduler` 的单线程定时器**。业务把 JVM 或调度线程池打满时，心跳错过 TTL 会被 Consul 标为 `critical`；`query-passing=true` 时该实例会从健康列表消失，调用方表现为偶发 “No instances available”。

健康检查失败时实例被标 `critical`，但 Consul 会按 `DeregisterCriticalServiceAfter` 保留一段时间再注销；`query-passing=false`（默认）时消费方仍可能拿到 critical 实例，**生产发现消费方通常应显式打开 `query-passing=true`，或确保 LoadBalancer 过滤掉非健康实例**。

### Discovery

消费方通过 `ConsulDiscoveryClient`（阻塞）或 `ConsulReactiveDiscoveryClient`（响应式）获取实例，`ConsulDiscoveryClient.getInstances(serviceId)` 调 `client.getHealthServices(serviceId, properties.isQueryPassing(), ...)`，按 `tags`、`datacenter` 过滤后交给 [LoadBalancer](/docs/CS/Framework/Spring_Cloud/LoadBalancer.md)。

- 每次 `getInstances` 默认都会查一次本机 agent；`ConsulCatalogWatch` 每 `catalog-services-watch-delay=1000ms` 发一次阻塞查询（`catalog-services-watch-timeout=2` 秒），索引变化时发布 `HeartbeatEvent`，用于让 LoadBalancer 缓存 supplier 感知服务列表变化。
- 若使用缓存 supplier，一致性窗口会变大：刚下线或刚上线的实例可能延迟可见。默认查询 agent 本地缓存开销很小，不要盲目开缓存。

## Distributed Configuration

Consul KV 可直接作为配置中心。新接入使用 `spring.config.import`，不再依赖已禁用的 bootstrap 上下文：

```yaml
spring:
  application:
    name: order-service
  config:
    import: "optional:consul:config/order-service/"
  cloud:
    consul:
      config:
        format: KEY_VALUE       # KEY_VALUE（默认）/ YAML / PROPERTIES / FILES
        prefixes: config
        default-context: application
        profile-separator: ','
```

`spring.config.import` 的值以 `optional:` 开头时，Consul 不可用或 KV 不存在不会导致启动失败；去掉 `optional:` 则按 `fail-fast=true`（默认）让启动失败。一个 import 里要读多个路径时用分号分隔（解析器内部按 `;` 切路径）：`consul:config/application/;config/order-service/`；多个 location 之间才用逗号分隔。

<div style="text-align: center;">

![Spring Cloud Consul 5.1.1 KV 配置加载与 Watch 刷新](img/cloud-consul-config-flow.svg)

</div>

<p style="text-align: center;">图 1. Spring Cloud Consul 5.1.1 KV 配置加载与 Watch 刷新：consul: 前缀解析、KV 路径展开、ConfigWatch 阻塞查询与 RefreshEvent。</p>

`ConsulConfigProperties`（前缀 `spring.cloud.consul.config`）关键默认值：

| 属性 | 默认值 | 说明 |
| :-- | :-- | :-- |
| `enabled` | `true` | 关闭 Consul 配置加载 |
| `prefixes` | `config` | KV 根前缀 |
| `default-context` | `application` | 全局共享配置名 |
| `profile-separator` | `,` | 应用名与 profile 之间的分隔符；改成 `::` 时路径同步变化 |
| `format` | `KEY_VALUE` | KV 存储格式；YAML 需要把多个键聚合成一个 YAML 文档 |
| `fail-fast` | `true` | 配置读取失败（非 optional）是否让启动失败 |
| `watch.enabled` | `true` | 是否监听变更 |
| `watch.wait-time` | `55` 秒 | 阻塞查询的 wait 参数，应小于 Consul HTTP 超时 |
| `watch.delay` | `1000` 毫秒 | 每次 watch 结束后的固定延迟 |
| `watch.refresh-on-delete` | `false` | 删除 KV 默认不触发刷新；需要删除也刷新时显式打开 |

路径约定（默认 `prefix=config`、`separator=,`）：

```text
config/application/                 # 所有应用共享
config/application,prod/            # 共享 + prod profile
config/order-service/               # 应用级默认
config/order-service,prod/          # 应用 + prod profile
```

`ConsulPropertySources.generateAutomaticContexts` 依次生成全局与应用级上下文，并在 `profile` 维度展开；更具体的配置覆盖通用配置。Watch 侧由 `ConfigWatch` 按 `delay` 发起阻塞查询，带 `X-Consul-Index`；响应索引变化且非首次、非删除（除非 `refresh-on-delete=true`）时发布 `org.springframework.cloud.endpoint.event.RefreshEvent`，再交给 `ContextRefresher` 刷新并清除 `@RefreshScope` 缓存（与 Spring Cloud Config 的刷新机制相同，见 [Config](/docs/CS/Framework/Spring_Cloud/Config.md)）。

> [!NOTE]
> **5.1.1 没有独立的 `spring-cloud-consul-bus` 模块**（Maven Central 已无该 artifact）。Consul 场景不靠 Control Bus 广播：每个实例自己的 `ConfigWatch` 监听同一批 KV 路径，变更后各自刷新；需要统一触发时直接调用各实例的 `/actuator/refresh`，或使用独立的 Spring Cloud Bus（基于消息代理）广播刷新，不要把 Consul Event 当配置总线。

## Multi-Datacenter

Consul 原生支持多数据中心：各 DC 各自一组 server，通过 WAN gossip 互联，**KV 与服务目录默认不跨 DC 复制**。跨 DC 查询要显式指定 datacenter；Spring Cloud Consul 通过 `spring.cloud.consul.discovery.datacenters.<serviceId>=<dc>` 为特定服务指定查询 DC，或用 `default-zone-metadata-name=zone` 的标签做同区优先路由。

实践中通常两种做法：一是 Gateway 层按 DC 隔离，各 DC 内部自己治理；二是注册时把 DC/AZ 写进 `tags` 或 `metadata`，由 LoadBalancer 元数据路由优先选同区域实例。

## Consul vs Eureka vs Nacos

| 维度 | Consul | Eureka | Nacos |
| :-- | :-- | :-- | :-- |
| 一致性 | **CP**，Raft 强一致 | **AP**，客户端缓存可继续服务 | 支持 AP / CP 切换（Distro / Raft） |
| 健康检查 | agent 本地检查，类型丰富 | 客户端心跳续约 | 心跳 + 主动探测 |
| 配置中心 | 内置 KV + 阻塞查询 | 无，需配合 Config Server | 内置，支持长轮询推送 |
| 服务体感 | 独立二进制，部署较重 | 纯 Java，轻量 | Java，中等 |
| 适合 | 多语言栈、已有 Consul 基建 | 纯 Java、追求部署简单 | 国产生态、配置发现一站式 |

> [!NOTE]
> CP 模型的实际含义：leader 选举期间 Consul **不可写**，服务注册请求会短暂失败。`fail-fast=true` 的应用会启动失败，`false` 的应用可能“启动时没注册上、之后也不再注册”；生产环境应有重试（Spring Retry + `@Retryable`）或容器重启策略兜底。

<div style="text-align: center;">

![Spring Cloud Consul 5.1.1 注册、健康检查与发现链路](img/cloud-consul-registration.svg)

</div>

<p style="text-align: center;">图 2. Spring Cloud Consul 5.1.1 注册、健康检查与发现链路：应用启动注册、HTTP/TTL 健康检查、ConsulDiscoveryClient 查询与 LoadBalancer 消费。</p>

## Common Pitfalls

1. **`query-passing` 默认 false**：发现结果可能包含 `critical` 实例，消费方需显式设为 true 或自行过滤；只调注册端不改消费端，会出现流量打到坏实例。
2. **`instance-id` 冲突**：同服务多实例生成相同 id 会互相覆盖，表现为实例列表波动与调用随机失败。
3. **`format` 默认 `KEY_VALUE`**：在 KV 里按 YAML 文档写入却未配 `format: YAML`，会读不到键；反过来按单键写入却设 YAML 也一样。
4. **`profile-separator` 两边不一致**：写入路径用 `,`，客户端改成 `::` 就找不到；排障先看 `config/<name><sep><profile>/` 实际 key。
5. **删除 KV 不触发刷新**：`refresh-on-delete=false` 是默认值；删配置后需手动 `/actuator/refresh` 或显式开启该开关。
6. **TTL 心跳线程被阻塞**：`heartbeat.enabled=true` 后没有监控 `TtlScheduler` 单线程与队列，业务高峰会导致 TTL 漏续约。
7. **把 agent 地址配置成 server 地址**：Spring Cloud Consul 直连的是本机 agent（HTTP 8500）；直连 server 的 8300 RPC 端口是错误配置。

## Links

- [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md)
- [Spring Cloud Config](/docs/CS/Framework/Spring_Cloud/Config.md)
- [Spring Cloud LoadBalancer](/docs/CS/Framework/Spring_Cloud/LoadBalancer.md)
- [Nacos](/docs/CS/Framework/nacos/Nacos.md)
- [Eureka](/docs/CS/Framework/eureka/Eureka.md)

## References

1. [Spring Cloud Consul Reference](https://docs.spring.io/spring-cloud-consul/reference/)
2. [HashiCorp Consul Documentation](https://developer.hashicorp.com/consul/docs)
3. [Consul - Consistency Protocol](https://developer.hashicorp.com/consul/docs/architecture/consensus)