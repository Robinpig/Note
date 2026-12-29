## Introduction

Higress 的控制面不直接拼 Envoy 的 bootstrap 或静态 YAML，而是把大量细节写成 Istio `EnvoyFilter`——也就是给 pilot 生成的 xDS 配置再打一层补丁。读不懂 EnvoyFilter，就会在几个问题上反复绕圈：某个开关改完"没反应"、某个插件被插到了别的过滤器前面、一条路由的转码配置为什么挂在另一条路由的 EF 上、`List(EnvoyFilter)` 时为什么看不到刚改的 Ingress。

v2.2.5 里生成 EnvoyFilter 的代码分布在三族：

1. **`higress-config` ConfigMap 族**（`pkg/ingress/kube/configmap/`）：`global-option`、gzip、tracing、mcp-server，由 `ConfigmapMgr.ConstructEnvoyFilters` 按固定顺序收集，**每次 `List(EnvoyFilter)` 都会重新构造**。
2. **Ingress 注解族**（`pkg/ingress/config/ingress_config.go` 的 `convertEnvoyFilter`）：http2rpc、MCP-SSE 会话保持、basic-auth，在 `convertVirtualService` 末尾生成并写入 `cachedEnvoyFilters` 缓存。
3. **ProxyConfig 族**（`registry/proxy/factory.go` 与 `constructProxyEnvoyFilters`）：代理 CRD 自己生成的 EF，以及把所有被代理服务的 cluster 改指向 `127.0.0.1` 的 `service-proxy` EF。

此外还有一类不在 Go 代码里：Helm 模板 `helm/core/templates/fallback-envoyfilter.yaml` 会无条件渲染 `EnvoyFilter/<gateway.name>-global-custom-response`，在 Gateway listener 的 HCM 首部 `INSERT_FIRST` 插入 `envoy.filters.http.custom_response`。它排在 controller 生成的所有 EF 之外，分析过滤器链顺序时不要漏掉，模板细节见 [Helm Chart](/docs/CS/Framework/Higress/Helm_Chart.md)。

网关 API、Knative 等其它入口也会产生 EnvoyFilter，但本页只核对上述三族在仓库内的构造代码。插件加载链路中的 `WasmPlugin` 见 [Plugin Loading](/docs/CS/Framework/Higress/Plugin_Loading.md)，全局配置字段的语义见 [Higress Config](/docs/CS/Framework/Higress/Higress_Config.md)。

<div style="text-align: center;">

![EnvoyFilter 补丁地图：三类来源与 Envoy 配置节点](./img/higress-envoyfilter-patch-map.svg)

</div>

<p style="text-align: center;">图 1. EnvoyFilter 补丁地图：三类来源与 Envoy 配置节点：中列是 Envoy 配置树从 Listener 到 Cluster / EXTENSION_CONFIG 的层级，左右是三类构造器主要落点的补丁与锚点。</p>

## 一、先看 EnvoyFilter 的收集顺序

`IngressConfig.listFromIngressControllers` 对 `EnvoyFilter` 有一个**提前返回的分支**：

```go
if typ == gvk.EnvoyFilter {
    m.mutex.RLock()
    defer m.mutex.RUnlock()
    configmapEnvoyFilters, err := m.configmapMgr.ConstructEnvoyFilters()
    // ...
    envoyFilters = append(envoyFilters, m.cachedEnvoyFilters...)
    return envoyFilters
}
```

这里有两个容易忽略的事实：

- **Ingress 注解族不在这里重算**。`convertEnvoyFilter(&convertOptions)` 只在 `convertVirtualService` 的末尾被调用，它把生成的 EF 写入 `m.cachedEnvoyFilters`；`List(EnvoyFilter)` 只是把 configmap 派生件和这份缓存拼起来。所以如果只触发/调用 EnvoyFilter 的列举而没有先经过 VirtualService 的重算，读到的就是上一次的缓存；排障"Ingress 改了但 EF 没变"时要先确认是哪条链路触发的重算（整体链路见 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)）。
- **ConfigMap 族的顺序固定**：`ConfigmapMgr` 初始化时按 `tracing → gzip → global-option → mcp-server` 注册 `ItemControllers`，`ConstructEnvoyFilters` 按这个切片顺序拼接，每个 controller 的构造只读自己那一段 `higress-config`，互不依赖。

所有构造器都把 EF 的 `Namespace` 设为控制面系统命名空间（`m.namespace` / controller 的 namespace，通常是 `higress-system`），且**本页涉及的构造器都没有设置 `WorkloadSelector`**。它们依赖命名空间作用域和 EnvoyFilter 的 `match.context: GATEWAY` 来限定只作用于网关流量。

## 二、补丁原语与锚点

EnvoyFilter 的每个 patch 由三部分组成：`applyTo`（打到哪类对象）、`match`（匹配哪个对象）和 `patch`（怎么改）：

| 字段 | 本页出现的位置 |
| :-- | :-- |
| `applyTo` | `LISTENER` / `FILTER_CHAIN` 相关由 `Listener` match 描述；`NETWORK_FILTER`（HCM）、`HTTP_FILTER`、`ROUTE_CONFIGURATION`、`HTTP_ROUTE`、`CLUSTER`、`EXTENSION_CONFIG` |
| `operation` | `MERGE`（合并字段）、`REPLACE`（整段替换）、`ADD`（新增）、`REMOVE`（删除）、`INSERT_BEFORE` / `INSERT_AFTER`（按锚点过滤器前后插入） |
| 常见锚点 | HTTP_FILTER 链上的 `envoy.filters.http.cors`、`envoy.filters.http.router`；HCM 的 `envoy.filters.network.http_connection_manager` |
| 常见对象名 | HTTP_ROUTE 用 `route.Name` 或 `action: ROUTE`；CLUSTER 用 `name: outbound\|<port>\|\|<host>`、`service: <host>` 或直接按名称；EF 本体名在控制面内必须唯一 |

Higress 的写法里有一个反复出现的模式：**全局只插一次 HTTP_FILTER，其余路由只写 per-route 的 `typed_per_filter_config`**（http2rpc、MCP-SSE 都是），以及**通过插入到既有过滤器前后来确定执行顺序**（gzip 在 cors 前、basic-auth 和 mcp-session 在 cors 后、mcp-server/http2rpc/mcp-sse 在 router 前）。

## 三、ConfigMap 族：四个 controller、六个 EF

### 1. `global-option`：一个 EF 承载六类全局补丁

`GlobalOptionController.ConstructEnvoyFilters` 把 `higress-config.global` 里按需开启的七类 patch 全部塞进**一个**名为 `global-option` 的 EnvoyFilter；若一条 patch 都没生成则返回空切片：

| 配置项 | `applyTo` | 操作 | 关键匹配与内容 |
| :-- | :-- | :-- | :-- |
| `addXRealIpHeader` | `ROUTE_CONFIGURATION` | `MERGE` | 所有网关；`request_headers_to_add` 加 `x-real-ip: %REQ(X-ENVOY-EXTERNAL-ADDRESS)%`，`append: false` |
| `disableXEnvoyHeaders` | `HTTP_FILTER` | **`REPLACE`** | 匹配 HCM 下 `envoy.filters.http.router`；整个替换成带 `suppress_envoy_headers: true` 的 Router |
| `downstream`（超时/头大小/HTTP2） | `NETWORK_FILTER` | `MERGE` | 匹配 HCM；写入 `common_http_protocol_options.idleTimeout`、`streamIdleTimeout`、`maxRequestHeadersKb`，`http2 != nil` 时再带 `http2_protocol_options` 三项 |
| `downstream.connectionBufferLimits` | `LISTENER` | `MERGE` | `per_connection_buffer_limit_bytes` |
| `downstream.routeTimeout` | `HTTP_ROUTE` | `MERGE` | 匹配所有 `action: ROUTE` 的路由；仅当 `routeTimeout != 0` 才生成，写入 `route.timeout` |
| `upstream` | `CLUSTER` | `MERGE` | 所有集群；`common_http_protocol_options.idleTimeout` |
| `upstream.connectionBufferLimits` | `CLUSTER` | `MERGE` | `per_connection_buffer_limit_bytes` |

两个值得注意的实现细节：

- `disableXEnvoyHeaders` 用的是 `REPLACE` 而不是 `MERGE`：目标是被匹配到的 router 过滤器实例，输出对象是一个完整的 Router 配置（只有 `suppress_envoy_headers`）。若 fork 里 router 还带有其它自定义字段，这种写法会直接替换掉整段配置。
- `addXRealIpHeader` 用 Envoy 格式化指令 `%REQ(X-ENVOY-EXTERNAL-ADDRESS)%` 从外部地址头取值，并以 `append: false` 覆盖已有同名请求头——这与请求头上游是否需要保留客户端自带的 `x-real-ip` 直接相关。

### 2. `higress-config-gzip`：插入到 cors 之前

仅当 `gzip != nil && gzip.Enable` 且 `constructGzipStruct` 结果非空时生成，EF 名 `higress-config-gzip`。只有一条 patch：`HTTP_FILTER` + `INSERT_BEFORE`，锚点是 `envoy.filters.http.cors`，插入 `envoy.filters.http.compressor` 的 `Compressor` typed_config（包含响应方向的内容类型、最小长度、`disable_on_etag_header`，以及请求方向默认关闭的开关）。因此**压缩过滤器排在 cors 之前执行**；如果网关的 HTTP 过滤器链里没有 cors 这个锚点，这条 patch 就不会生效。

### 3. `higress-config-tracing`：HCM、router 与 tracing 集群

条件为 `tracing != nil && tracing.Enable`；解析期 `validTracing` 要求 timeout > 0、sampling 在 0–100，且 Skywalking / Zipkin / OpenTelemetry **恰好配置一个**。生成的单个 EF 名 `higress-config-tracing`，至少三条 patch，外加按需的集群补丁：

1. `NETWORK_FILTER` + `MERGE`，匹配 HCM：在 `typed_config` 中写 `tracing.provider`（按所选 tracer 生成 `envoy.tracers.skywalking` / `zipkin` / `opentelemetry` 的配置）与 `random_sampling.value`；采样值直接来自 `tracing.Sampling`，timeout 以毫秒除以 1000 转成秒。
2. `HTTP_FILTER` + `MERGE`，匹配 HCM 下的 `envoy.filters.http.router`：写 `start_child_span: true`。
3. **仅对 Skywalking 与 OpenTelemetry** 额外生成一条 `CLUSTER` + `MERGE`，匹配名为 `outbound|<port>||<service>` 的集群：用 `typed_extension_protocol_options` 显式指定 `HttpProtocolOptions.explicit_http_config.http2_protocol_options: {}`，让这两个 gRPC tracer 走 HTTP/2。Zipkin 没有这条（它的 collector 走 HTTP_JSON，见 tracer 配置中的 `collector_endpoint_version: HTTP_JSON`）。
4. Zipkin 的 `collector_cluster` 同样来自 `outbound|<port>||<service>`；若 service/port 在集群里对不上，tracer 的 gRPC/HTTP 客户端会找不到集群——这是 `higress-config.tracing` 的 service/port 必须与已注册服务一致的原因。

### 4. `higress-config-mcp-server` 与 `-server`：两个 EF 用 ECDS 挂 Go filter

条件为 `mcpServer != nil && mcpServer.Enable`。根据 `constructMcpSessionStruct` / `constructMcpServerStruct` 是否非空，最多产出**两个** EnvoyFilter：

| EF 名 | HTTP_FILTER 插入 | 内容 |
| :-- | :-- | :-- |
| `higress-config-mcp-server` | `INSERT_AFTER` `envoy.filters.http.cors` | 名为 `golang-filter-mcp-session` 的过滤器，`config_discovery` 指向 ADS，`type_urls` 为 `envoy.extensions.filters.http.golang.v3alpha.Config` |
| `higress-config-mcp-server-server` | `INSERT_BEFORE` `envoy.filters.http.router` | 名为 `golang-filter-mcp-server` 的同类过滤器 |

每个 EF 还额外带一条 `EXTENSION_CONFIG` + `ADD` patch：`name` 与 HTTP filter 同名，`typed_config` 是由 `higress-config.mcpServer` 拼接出的真实 Go filter 配置。也就是说，`HTTP_FILTER` 里放的是"通过 ECDS 拉配置的引用"，真正的参数在同 EF 的 `EXTENSION_CONFIG` 里；两者必须成对出现，否则 Envoy 侧的 Go filter 拿不到配置。Go filter 的参数字段与运行时行为见 [Golang Filters](/docs/CS/Framework/Higress/Golang_Filters.md)。

## 四、Ingress 注解族：按路由生成，部分全局只插一次

`convertEnvoyFilter` 在 `convertVirtualService` 末尾被调用，遍历 `convertOptions.HTTPRoutes`（按 host 的 map）。它会跳过路由名以 `app-root` 结尾的合成路由，然后按每条路由检查三类注解；最后再合并 basic-auth 与 ProxyConfig 族。

### 1. `http2rpc`：按路由的转码 + 按 host 的集群连接池

注解是 `higress.io/rpc-destination-name`（`http2rpc.go` 中的 `http2rpcKey = "http2rpc-name"` 常量存在但未使用，真正触发解析的是 `rpc-destination-name`）。`Http2RpcConfig.Name` 必须在 `m.http2rpcs` 缓存（来自 `Http2Rpc` CRD watch）里存在，且 CRD 的 `dubbo` 字段非空、路由 `Route` 非空，否则本次构造失败并打日志，不会产出 EF。

每个成功的路由产出**一个** EnvoyFilter，名 `istio-ingressgateway-http2rpc-<rpc-name>-route-<dns(routeName)>`，包含三条 patch（第三条仅首个成功路由有）：

1. `HTTP_ROUTE` + `MERGE`，按 `route.Name` 精确匹配网关路由：合并进
   - `route.upgrade_configs`: 允许 `CONNECT` 升级（`allow_post: true`）；
   - `typed_per_filter_config["envoy.filters.http.http_dubbo_transcoder"]`: `request_validation_options` 开启 `reject_unknown_method` 与 `reject_unknown_query_parameters`，`url_unescape_spec: ALL_CHARACTERS_EXCEPT_RESERVED`，`services_mapping` 由 `Http2Rpc.Spec.Dubbo` 的方法列表逐个转出（`name`、`parameter_mapping`、`path_matcher.match_pattern` 与 `match_http_method_spec`、`passthrough_setting`）。一个方法没有 `HttpMethods` 时会在 `constructHttp2RpcMethods` 里记录错误日志并 `continue`，**该服务方法直接不进入映射**（不是保留但缺少 path_matcher）。
2. `CLUSTER` + `MERGE`，匹配 `service: <Route[0].Destination.Host>`：设置 `upstream_config.name: envoy.upstreams.http.dubbo_tcp`，typed_config 指向 `DubboTcpConnectionPoolProto`。注意它**只取第一个 destination 的 host**，且 match 条件是按 host（`Service`）而不是按 `outbound|port||host` 集群名，所以同一 host 的多个端口集群都会被合并该配置；多 destination 路由的其余 host 不会被打补丁。
3. `HTTP_FILTER` + `INSERT_BEFORE` `envoy.filters.http.router`：插入 `envoy.filters.http.http_dubbo_transcoder`。这条只会在 `initHttp2RpcGlobalConfig == true` 时加到**第一个成功构造的 EF** 上，随后标志置 false——因为全局只需一个转码器实例，具体方法映射由每条路由的 per-filter config 决定。

失败重试语义：如果某条带 `rpc-destination-name` 的路由因 CRD 缺失、无 dubbo、无 destination 构造失败，EF 不 append，`initHttp2RpcGlobalConfig` 不会被置 false，下一个成功的路由仍会携带全局 HTTP_FILTER patch。

### 2. `MCP-SSE` 会话保持：Route per-filter + 首个全局 filter

触发源是 `loadBalance.McpSseStateful`（`higress.io/load-balance: MCP-SSE`，见 [Backend and Traffic Policy](/docs/CS/Framework/Higress/Backend_and_TrafficPolicy.md) 的 loadBalance 解析）。每个匹配路由产出 EF，名 `istio-ingressgateway-mcp-lb-route-<dns(routeName)>`，两条 patch（第二条仅首个成功路由有）：

1. `HTTP_ROUTE` + `MERGE`，按 `route.Name` 匹配：在 `typed_per_filter_config["envoy.filters.http.mcp_sse_stateful_session"]` 写 `McpSseStatefulSessionPerRoute`：`strict: true`，`session_state` 用 `EnvelopeSessionState`，`param_name` 取 `mcp-sse-stateful-param-name`（缺省 `sessionId`），`chunk_end_patterns` 固定为 `["\r\n\r\n", "\n\n", "\r\r"]`。
2. `HTTP_FILTER` + `INSERT_BEFORE` `envoy.filters.http.router`：插入 `envoy.filters.http.mcp_sse_stateful_session`，只由首个成功构造的 EF 携带（`initMcpSseGlobalFilter` 标志）。

同样，`HTTP_ROUTE` 里的 per-route config 引用了这个全局过滤器；全局 HTTP_FILTER patch 与 per-route patch 是分开生成的，排障时两者要成对检查。也因为 `HTTPRoutes` 是 Go map，**哪个 route 的 EF 携带全局 HTTP_FILTER patch 并不固定**，排查时不能只 dump 某一条路由对应的 EF。

### 3. basic-auth：合并成一个全局 EF 与一份规则表

`convertEnvoyFilter` 遍历路由时把有 `Auth` 配置的路由按 `auth.AuthSecret.String() + "/" + auth.AuthRealm` 分组，生成一组规则：`realm`、`_match_route_`（组内所有路由名）、`credentials`、以及构造时固定写的 `encrypted: true`。随后只构造**一个** EF，名 `istio-ingressgateway-basic-auth`：

- 唯一 patch 是 `HTTP_FILTER` + `INSERT_AFTER` `envoy.filters.http.cors`；
- 插入的 `HttpFilter` 名叫 `basic-auth`，`typed_config` 是一个 `wasm.Wasm` 配置，`PluginConfig.Name = "basic-auth"`、`FailOpen = true`、`VmConfig.Runtime = "envoy.wasm.runtime.null"`（Envoy 原生内置 wasm 运行时，不是解释器）且 `Code.InlineString = "envoy.wasm.basic_auth"`；
- `PluginConfig.Configuration` 是 `BasicAuthRules` 序列化后的 JSON（结构体字段名 `_rules_`、`realm`、`_match_route_`、`credentials`、`encrypted`）。

这里没有 per-route 的 `typed_per_filter_config`：过滤器的"只对哪些路由生效"靠配置里的 `_match_route_` 名单完成。它和 gzip 一样依赖 `envoy.filters.http.cors` 这个插入锚点；同一个 Ingress 的多个 Auth 参数如果只有 secret 或 realm 不同，会按上面的 key 拆成多条规则。

### 4. ProxyConfig 族：一个代理 EF + 一个 `service-proxy` EF

这一族的输入不是 Ingress 路由，而是 `convertOptions.ProxyWrappers` 与 `ServiceWrappers`（均来自 `RegistryReconciler`，对应 `ProxyConfig` CRD 与被代理的 `ServiceEntry`）：

- 每个 `ProxyWrapper` 原样转成 EF，名 `istio-ingressgateway-proxy-<ProxyName>`；其 `Spec` 由 `registry/proxy/factory.go` 构造。当前 `configPatchesBuilders` 只注册了 HTTP 一种 `ProxyType`，未注册类型直接跳过。代理 EF 做两件事：`CLUSTER ADD` 一个代理服务器集群（集群名为 `outbound|<ServerPort>||<ProxyName>.proxy`；地址是 IPv4 用 `STATIC`、否则用 `STRICT_DNS`；`ConnectTimeout <= 0` 时默认 1200ms，模板以 `{{connect_timeout}}ms` 写出，`dns_lookup_family: V4_ONLY`），`LISTENER ADD` 一个绑在 `127.0.0.1:<ListenerPort>` 的监听器（挂 `tls_inspector`，用 `tcp_proxy` 转发到上述代理集群，并设 `tunneling_config.hostname: %REQUESTED_SERVER_NAME%:443`）。
- 所有被代理的服务合并成一个 EF，名 `istio-ingressgateway-service-proxy`。遍历 `serviceWrappers`，逐项过滤：必须有 `ProxyConfig` 且 `ProxyName` 非空、`validateServiceWrapperForProxy` 通过（**只支持 DNS 注册类型且最多一个 endpoint**）、对应 `ProxyWrapper` 存在且有 EF、上游协议受该 proxy 支持、`ServiceEntry.Hosts` 与 `Ports` 非空。对每个 host、每个 `port.Number > 0` 生成 `clusterName = outbound|<port>||<host>` 的两条 patch：
  1. `CLUSTER` + `REMOVE`，按 `name: clusterName` 删除原集群；
  2. `CLUSTER` + `ADD`，用同一个 `clusterName` 新建 `STATIC` 集群，唯一 endpoint 是 `127.0.0.1:<proxyWrapper.ListenerPort>`，`connect_timeout: 10s`；若上游协议是 HTTPS，再附一个 `UpstreamTlsContext` transport_socket，`sni` 取 `proxyConfig.UpstreamSni`。

也就是说 service-proxy 的作用是把真实服务集群替换成指向本机代理监听器的集群，而代理监听器再由 ProxyConfig 自己生成的 EF 转发到真正的代理服务器。

`ListenPort` 的分配在 `registry/proxy/factory.go` 的 `FillProxyListenerPorts`：ProxyConfig 未填 `ListenerPort` 时，在 `50001`（含）到 `51000`（不含）之间找未被占用的端口；`ProxyConfig.ServerAddress` 为空或 `ServerPort` / `ListenerPort` 越界时 `BuildProxyWrapper` 返回 nil，不会注册。

## 五、逐个 EF 的速查表

| EF 名（`higress-system`） | 触发 | 主要 patch | 备注 |
| :-- | :-- | :-- | :-- |
| `global-option` | `higress-config.global` 任一开关 | ROUTE_CONFIGURATION / LISTENER / NETWORK_FILTER / HTTP_FILTER / HTTP_ROUTE / CLUSTER（MERGE，其中 router 为 REPLACE） | 单 EF 聚合；无内容则不生成 |
| `higress-config-gzip` | `higress-config.gzip.enable` | HTTP_FILTER INSERT_BEFORE cors | 插 compressor |
| `higress-config-tracing` | `higress-config.tracing.enable` | HCM MERGE + router MERGE +（Skywalking/OTel）CLUSTER MERGE | 只允许一个 tracer；Zipkin 无 HTTP2 cluster patch |
| `higress-config-mcp-server` | `mcpServer.enable` 且有 session 配置 | HTTP_FILTER INSERT_AFTER cors + EXTENSION_CONFIG ADD | ECDS 引用 `golang-filter-mcp-session` |
| `higress-config-mcp-server-server` | `mcpServer.enable` 且有 servers | HTTP_FILTER INSERT_BEFORE router + EXTENSION_CONFIG ADD | ECDS 引用 `golang-filter-mcp-server` |
| `istio-ingressgateway-http2rpc-<name>-route-<route>` | `rpc-destination-name` 且 `Http2Rpc` Dubbo 有效 | HTTP_ROUTE MERGE + CLUSTER MERGE +（首个）HTTP_FILTER INSERT_BEFORE router | 集群按 Destination.Host 匹配；只取 Route[0] |
| `istio-ingressgateway-mcp-lb-route-<route>` | `load-balance: MCP-SSE` | HTTP_ROUTE MERGE +（首个）HTTP_FILTER INSERT_BEFORE router | per-route 引用全局 filter |
| `istio-ingressgateway-basic-auth` | 任一路由有 `Auth` | HTTP_FILTER INSERT_AFTER cors | 单个 EF 合并全部规则；wasm null + 内联代码 |
| `istio-ingressgateway-proxy-<name>` | 任一有效 ProxyConfig | CLUSTER ADD + LISTENER ADD | 当前只有 HTTP ProxyType 有 builder |
| `istio-ingressgateway-service-proxy` | 有被代理的 DNS 单端点服务 | CLUSTER REMOVE + CLUSTER ADD（每 host/port） | 集群改指向 `127.0.0.1:<ListenerPort>` |

## 六、排障对照表

| 现象 | 先核对 |
| :-- | :-- |
| 改了 `higress-config.global` 的某个开关，Envoy 侧没变化 | 看 `global-option` EF 是否存在（全部关闭时根本不产出）、对应 patch 的目标类型是否匹配；`disableXEnvoyHeaders` 是 `REPLACE` router，是否与 fork 的 router 配置冲突 |
| 全局开了 gzip，但不生效或压缩顺序不对 | `higress-config-gzip` 是否存在、HTTP 过滤器链里是否有 `envoy.filters.http.cors` 锚点；gzip 是 `INSERT_BEFORE cors` |
| 配置了 tracing 但没数据 | `tracing.enable` 是否为 true、`validTracing` 是否只选了一个 tracer、service/port 拼出的 `outbound|<port>||<service>` 集群是否存在；Skywalking/OTel 还要求集群带 HTTP2 协议选项 |
| 某个 Ingress 的 http2rpc 没有转码 | `rpc-destination-name` 是否与 `Http2Rpc.metadata.name` 完全一致、CRD 的 dubbo 字段与方法是否非空、路由是否有 destination；是否只盯了非首个路由的 EF 而它没有全局 HTTP_FILTER patch |
| 灰度/多 destination 路由只有第一个后端走 Dubbo 连接池 | `CLUSTER` patch 的 match 来自 `Route[0].Destination.Host` 且按 `Service` 匹配，其余 host 没有打补丁 |
| 带 MCP-SSE 的路由 per-route 配置指向不存在的 filter | 看是否有任意一条 MCP-SSE 路由的 EF 带 `HTTP_FILTER INSERT_BEFORE router`；该 patch 只因 map 遍历顺序挂在某一条 EF 上 |
| basic-auth 返回 401 或规则不生效 | `istio-ingressgateway-basic-auth` EF 是否存在、HTTP filter 链里有没有 cors 锚点；规则按 `AuthSecret + "/" + realm` 分组，`_match_route_` 里是否含目标路由名 |
| 改了 Ingress 后 `List(EnvoyFilter)` 看不到新 EF | `cachedEnvoyFilters` 由 `convertVirtualService` 末尾的 `convertEnvoyFilter` 写入，EnvoyFilter 的 list 分支不重算 Ingress；确认本次推送是否先重算了 VirtualService |
| 被代理服务的请求没走本机代理 | service-proxy 只接受 DNS 类型 && 单 endpoint 的服务，且 ProxyConfig 要存在有效 ProxyWrapper；集群名必须是 `outbound|<port>||<host>` |
| 新建 ProxyConfig 没分配到端口 | `ProxyConfig.ListenerPort` 为空时由 `FillProxyListenerPorts` 在 50001–50999 分配；ServerAddress/ServerPort 非法时 `BuildProxyWrapper` 直接返回 nil |

## Unverified

- Pilot 如何合并同一命名空间内多个 EnvoyFilter、补丁之间的先后顺序（是否按 EF 名字排序、同目标多 patch 的冲突处理）以及 Envoy 对 `MERGE` / `REPLACE` 的具体执行语义，位于 fork 的 Istio / Envoy 侧，本仓 `istio/` 与 `envoy/` 子模块为空，未核对。
- `envoy.filters.http.cors` 与 `envoy.filters.http.router` 两个锚点在 Higress fork 的网关监听器中是否始终存在、是否可能被定制删除，未在 fork 源码中确认；本页只能确认构造器的 `INSERT_BEFORE/AFTER` 以它们为锚点。
- `registry/proxy` 的代理集群/监听器 patch 模板只核对了字段与类型、默认值，未在集群实际启动代理服务器验证 `ProxyConfig` 的端到端转发；`ProxyType` 当前只注册 HTTP 也是本仓当前状态。
- `mcp_server.go` 中 `constructMcpSessionStruct` / `constructMcpServerStruct` 拼接的 Go filter 配置字段只核对了外层 ECDS 引用方式，具体字段语义留给 [Golang Filters](/docs/CS/Framework/Higress/Golang_Filters.md)。
- Knative 与 Gateway API controller 是否在别处追加 EnvoyFilter、以及它们与本文三族 EF 的命名冲突未核对（`pkg/ingress/kube/gateway` 只看到对 `gvk.EnvoyFilter` 的事件分支，没有构造器）。

## Links

- [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)
- [Higress Config](/docs/CS/Framework/Higress/Higress_Config.md)
- [Golang Filters](/docs/CS/Framework/Higress/Golang_Filters.md)
- [Backend and Traffic Policy](/docs/CS/Framework/Higress/Backend_and_TrafficPolicy.md)
- [Security and Auth](/docs/CS/Framework/Higress/Security_and_Auth.md)
- [Service Registry](/docs/CS/Framework/Higress/Service_Registry.md)

## References

- <higress-2.2.5>：`pkg/ingress/config/ingress_config.go`（`listFromIngressControllers`、`convertEnvoyFilter`、`constructHttp2RpcEnvoyFilter`、`constructHttp2RpcMethods`、`constructBasicAuthEnvoyFilter`、`constructMcpSseStatefulSessionEnvoyFilter`、`constructProxyEnvoyFilters`）
- <higress-2.2.5>：`pkg/ingress/kube/configmap/controller.go`、`global.go`、`gzip.go`、`tracing.go`、`mcp_server.go`
- <higress-2.2.5>：`pkg/ingress/kube/annotations/http2rpc.go`、`pkg/ingress/kube/annotations/loadbalance.go`
- <higress-2.2.5>：`registry/proxy/factory.go`、`registry/reconcile/reconcile.go`
- <higress-2.2.5>：`pkg/ingress/kube/common/model.go`（`BasicAuthRules`）