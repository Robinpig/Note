## Introduction

`higress-config` 是 Higress 控制面的**全局配置单一入口**。它不是给插件用的配置，而是直接生成 Envoy 全局行为的 `EnvoyFilter`：下游连接参数、上游连接缓冲、gzip 压缩、tracing、MCP Server Filter。理解这一页的关键是先分清三条边界：

- ConfigMap 只有一份、由控制器自身命名空间 Watch；**数据 key 是 `higress`**，不是整个 ConfigMap 的所有键。
- Helm 把 `values.yaml` 的 `upstream` / `downstream` / `gzip` / `tracing` 合并进 `higress` 键；ConfigMap 的 `mesh` / `meshNetworks` 等键属于另外的用途，不由 `ConfigmapMgr` 消费。
- 配置不是写进 xDS 的普通路由，而是由各 item controller 各自拼一个具名 `EnvoyFilter`（`global-option`、`higress-config-gzip`、`higress-config-tracing`）。

这些具名 EnvoyFilter 的 `ApplyTo` / `Match` / 操作类型与 HTTP 过滤器锚点顺序，统一整理在 [EnvoyFilter](/docs/CS/Framework/Higress/EnvoyFilter.md)。

<div style="text-align: center;">

![higress-config 生效链路](./img/higress-config-pipeline.svg)

</div>

<p style="text-align: center;">图 1. higress-config 从 ConfigMap 到四类具名 EnvoyFilter 的解析、校验与分发链。</p>

## ConfigMap Shape and Management

ConfigMap 固定名为 `higress-config`，数据键 `HigressConfigMapKey` 为 `higress`。JSON/YAML 结构由 `HigressConfig` 定义：

```yaml
# 非真实示例：列出顶层字段
tracing: { ... }
gzip: { ... }
downstream: { ... }
upstream: { ... }
disableXEnvoyHeaders: false
addXRealIpHeader: false
mcpServer: { ... }
```

`NewDefaultHigressConfig()` 返回每个字段都有默认值的完整对象；解析时先构造默认值，再用 ConfigMap 内容反序列化，**未写的字段保留默认而非零值**。

`ConfigmapMgr` 在 `NewConfigmapMgr` 中注册四个 item controller：`tracing`、`gzip`、`globalOption`、`mcpServer`。每个 item controller 实现 `ItemController` 接口：`AddOrUpdateHigressConfig`、`ValidHigressConfig`、`ConstructEnvoyFilters`、`RegisterItemEventHandler`。

处理流程：

1. 只处理 `name.Namespace == c.Namespace && name.Name == "higress-config"` 的事件；
2. 从 lister 取 ConfigMap，**取不到直接 return**；
3. 没有 `higress` 数据键直接 return；
4. 先以默认配置为底反序列化，解析失败直接 return；
5. 依次调用每个 item controller 的 `ValidHigressConfig`，任一项失败整次更新中止；
6. `CompareHigressConfig` 用 `reflect.DeepEqual` 比较新旧配置，相同则 return；
7. 变化时分发给每个 item controller 的 `AddOrUpdateHigressConfig`，最后更新内存 Config。

`CompareHigressConfig` 只返回 `ResultNothing` 或 `ResultReplace`：`ResultDelete` 只在 item controller 自己的比较逻辑中用于"字段被清空时回默认"（如 `compareGlobal` 全空则 Delete），管理器层不会自动判断删除。

## Validation and Failure Semantics

全局失败策略可以用三句话概括：

- **ConfigMap 缺失**：日志报 `higress-config configmap is not found` 后 return，**内存里的旧配置不会被清空，也不会回默认**。
- **缺 `higress` 键**：静默 return，旧配置继续生效。
- **YAML/校验失败**：打 error 后 return，旧配置继续生效。

每个 item controller 自己还会再校验一次；`AddOrUpdateHigressConfig` 中若校验失败也只打 error 并返回 nil（不向上返回错误），所以一次错误更新不会中断其他 controller，但**整体校验循环已经提前 return**，不会把新配置发给任何 controller。

事件处理：`initEventHandlers` 给每个 item controller 注册同一个回调，回调构造 `PushRequest{Full: true, ConfigsUpdated: [EnvoyFilter/<name>]}` 调 `XDSUpdater.ConfigUpdate`。注意这是**全量推送**且只带一个合成 ConfigKey，原因在 Config Pipeline 里解释过：这类元数据变更不做细粒度比较。

## Global Option EnvoyFilter

`global.go` 生成名为 `global-option` 的 EnvoyFilter。默认值与校验上限集中在文件头部常量：

| 字段 | 默认值 | 校验/说明 |
| --- | --- | --- |
| `downstream.idleTimeout` | 180s | 下游 HCM `common_http_protocol_options.idleTimeout` |
| `downstream.streamIdleTimeout` | 同 idleTimeout | 拼进 HCM 时复用 idleTimeout 值 |
| `downstream.routeTimeout` | 0 | 0 表示不生成 route timeout patch |
| `downstream.maxRequestHeadersKb` | 60 | 上限 8192 |
| `downstream.connectionBufferLimits` | 32768 | Listener `per_connection_buffer_limit_bytes` |
| `downstream.http2.maxConcurrentStreams` | 100 | 上限 2147483647 |
| `downstream.http2.initialStreamWindowSize` | 65535 | 下限 65535 |
| `downstream.http2.initialConnectionWindowSize` | 1048576 | 下限 65535 |
| `upstream.idleTimeout` | 10s | Cluster `common_http_protocol_options.idleTimeout` |
| `upstream.connectionBufferLimits` | 10485760 | Cluster `per_connection_buffer_limit_bytes` |
| `addXRealIpHeader` | false | 为 true 时改 `ROUTE_CONFIGURATION` |
| `disableXEnvoyHeaders` | false | 为 true 时 REPLACE router filter |

生成的 patch 形态：

- **下游 HCM**：`NETWORK_FILTER` + `MERGE`，把 `idleTimeout`、`http2_protocol_options`、`maxRequestHeadersKb`、`streamIdleTimeout` 合并到 `envoy.filters.network.http_connection_manager`；只有配置了 `downstream.http2` 才写 `http2_protocol_options`。
- **下游 buffer**：`LISTENER` + `MERGE`，写 `per_connection_buffer_limit_bytes`。
- **路由超时**：`HTTP_ROUTE` + `MERGE`，匹配 `ROUTE` action，写 `route.timeout`。
- **上游 cluster**：`CLUSTER` + `MERGE`，合并 `common_http_protocol_options.idleTimeout` 与 `per_connection_buffer_limit_bytes`（两个独立 patch）。
- **x-real-ip**：`ROUTE_CONFIGURATION` + `MERGE`，在 `request_headers_to_add` 里以 `append: false` 加 `x-real-ip: %REQ(X-ENVOY-EXTERNAL-ADDRESS)%`。
- **关闭 envoy 头**：`HTTP_FILTER` + `REPLACE`，把 router filter 的 `typed_config` 写成 `suppress_envoy_headers: true`。

## Gzip EnvoyFilter

`gzip.go` 生成 `higress-config-gzip`，默认值：

| 字段 | 默认值 |
| --- | --- |
| `enable` | true |
| `minContentLength` | 1024 |
| `contentType` | `text/html`、`text/css`、`text/plain`、`text/xml`、`application/json`、`application/javascript`、`application/xhtml+xml`、`image/svg+xml` |
| `disableOnEtagHeader` | true |
| `memoryLevel` | 5（1~9） |
| `windowBits` | 12（9~15） |
| `chunkSize` | 4096 |
| `compressionLevel` | `BEST_COMPRESSION` |
| `compressionStrategy` | `DEFAULT_STRATEGY` |

校验约束：`minContentLength > 0`、`memoryLevel` 1~9、`windowBits` 9~15、`chunkSize > 0`，压缩级别与策略必须在枚举内。`enable: false` 时不生成 EnvoyFilter，也不代表显式关闭——它只是不下发，Envoy 侧没有 gzip filter。

生成形态是 `HTTP_FILTER` + `INSERT_BEFORE`，插在 `envoy.filters.http.cors` 之前，filter 名为 `envoy.filters.http.compressor`，实现类型为 `envoy.extensions.compression.gzip.compressor.v3.Gzip`。请求方向压缩默认关闭（`request_compressor_enabled` runtime key，默认 false），只压缩响应。

## Tracing EnvoyFilter

`tracing.go` 生成 `higress-config-tracing`，默认值：`enable: false`、`timeout: 500`（毫秒）、`sampling: 100.0`。支持三种 tracer，而且**启用时必须且只能配置一个**：

| tracer | 必填字段 | 额外要求 |
| --- | --- | --- |
| `zipkin` | `service`、`port` | 无 |
| `skywalking` | `service`、`port` | `access_token` 透传到 `backend_token` |
| `opentelemetry` | `service`、`port` | 无 |

校验规则：`timeout > 0`、`sampling` 在 0~100 之间；`enable: true` 时三者中恰好一个非空且 service/port 均非空。三者都空时不报错，但也不会生成有效 tracing 配置。

生成的 patch 有三类：

1. `NETWORK_FILTER` + `MERGE`：给 HCM 写 `tracing.provider` 与 `random_sampling.value`；cluster 名固定拼成 `outbound|<port>||<service>`。
2. `HTTP_FILTER` + `MERGE`：给 router filter 加 `start_child_span: true`。
3. 扩展 patch：SkyWalking 与 OpenTelemetry 走 gRPC，额外用 `CLUSTER` + `MERGE` 给 tracing cluster 打开 `http2_protocol_options`；Zipkin 不走这条。

SkyWalking / OpenTelemetry 的 `service_name` 写死为 `higress-gateway.<namespace>`，Zipkin 的 `collector_endpoint` 写死 `/api/v2/spans`、版本 `HTTP_JSON`。此外 Helm 侧还有一个旁路：`global.o11y.enabled` / SkyWalking 开启时会在 `higress-custom-bootstrap` 里配 `stats_sinks`，与 `higress-config` 的 tracing EnvoyFilter 是两条独立链路，见 [Observability](/docs/CS/Framework/Higress/Observability.md)。

## McpServer Section

`higress` 键里的 `mcpServer` 段由 `mcp_server.go` 对应的 controller 消费，供内置 golang-filter 的 `mcp-server` / `mcp-session` 使用。它和 ConfigMap 其它段一样走"默认值 → 校验 → item controller 更新"的路径；字段语义、`match_list` 匹配规则与 Redis 会话状态见 [Golang Filters](/docs/CS/Framework/Higress/Golang_Filters.md)。

## Helm Merge Behavior

`helm/core/templates/configmap.yaml` 生成 `higress-config` 时：

1. 用 `lookup` 读取集群里现有 ConfigMap 的 `higress` 数据；
2. 把 `.Values.upstream`、`.Values.downstream`、`.Values.gzip` 写入新数据；`.Values.tracing` 只有在 `tracing.enable` 为真时才写入；
3. 用 `merge $existingData $newData` 合并，`existingData` 在前。

因此 **Helm upgrade 不会清掉用户在集群 ConfigMap 里手改的字段**：existing 优先，values 只补 previously absent 的键。这也意味着升级后改 `values.yaml` 里的 `downstream` 默认值，对已有集群里的 ConfigMap 可能不生效，需要显式清理旧键或改 ConfigMap。`mesh` 与 `meshNetworks` 是模板单独管理的两个键，修改 `values.yaml` 的 `meshConfig` 只影响它们，不影响 `ConfigmapMgr` 消费的 `higress` 键。源码细节：`mesh` 由 `configmap.yaml` 的 `define "mesh"` 提供基线（`trustDomain: "cluster.local"`、`accessLogEncoding: TEXT`、`enableAutoMtls: false` 等），再以 `mergeOverwrite` 合并 `.Values.meshConfig`；`meshNetworks` 独立渲染，`.Values.global.meshNetworks` 为空时输出 `networks: {}`。这两个键属于 `higress-config` 的其余 data，随 ConfigMap 挂载给 controller 供 pilot bootstrap 消费（fork 侧，本仓只负责渲染），`ConfigmapMgr`（`pkg/ingress/kube/configmap`）只 watch 并读取 `higress` 键。

## Pitfalls

- **只有 `higress` 键被监听**：改 `mesh` 键不会触发 `ConfigmapMgr` 的全局选项更新。
- **删除 ConfigMap 不会回默认**：lister 取不到就直接 return，旧内存配置继续运行。
- **任一段校验失败会阻断整次更新**：`ValidHigressConfig` 循环 return，其它正常段也不会被更新。
- **`CompareHigressConfig` 不产生 Delete**：清空字段的效果由各 item controller 自己的 `compare*` 函数决定，管理器只做 Replace/Nothing 判定。
- **gzip `enable:false` 是不下发而非热关闭**：之前已下发的 EnvoyFilter 会在下一轮重建中被移除；但如果配置更新在校验层被整次阻断，旧 filter 仍在。
- **tracing 必须唯一 tracer**：同时配 zipkin 与 skywalking 会被校验拒绝，整次更新被阻断。
- **Helm merge 以已有数据优先**：升级 values 不会覆盖集群里已有 ConfigMap 字段。
- **`disableXEnvoyHeaders` 是 REPLACE 而非 MERGE**：它替换 router filter，若后续有别的逻辑想往 router filter 注入字段需要意识到这一点。

## Unverified

- `mcpServer` 段的完整字段与校验规则在 [Golang Filters](/docs/CS/Framework/Higress/Golang_Filters.md) 展开，本页未重复逐字段核对。
- Helm `merge` 在既有 key 为 null / 空 map 时的具体覆盖行为未做集群实测；结论基于模板源码与 Helm/Sprig merge 语义。

## Links

- [Golang Filters](/docs/CS/Framework/Higress/Golang_Filters.md)
- [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)
- [Observability](/docs/CS/Framework/Higress/Observability.md)
- [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md)
- [Higress](/docs/CS/Framework/Higress/Higress.md)

## References

- [全局配置说明](https://higress.ai/docs/latest/user/global-config/)
- [可观测配置](https://higress.ai/docs/latest/ops/observability/)