## Introduction

`plugins/golang-filter` 是 Higress 用 Go 写的 Envoy HTTP filter：源码编译成 `golang-filter.so`，放在网关 Pod 的 `/var/lib/istio/envoy/golang-filter.so`，由 Envoy 的 `envoy.filters.http.golang` 扩展加载。同一个 `.so` 里用 `plugin_name` 区分多个插件，Higress v2.2.5 注册了两个：

- **`mcp-session`**：把 MCP（Model Context Protocol）会话层挂到网关上——按 `match_list` 匹配请求、处理 SSE 会话与消息回传、用户级配置（`/config`）、按用户限流、把上游响应从 REST/SSE 形态改写。
- **`mcp-server`**：在网关进程内直接实现 MCP server（JSON-RPC 的 `initialize` / `tools/list` / `tools/call` 等），按 `servers[].type` 从注册表里装配 `higress-api`、`higress-ops`、`rag`、`tool-search`、`database` 等内置工具集。

和 Wasm 插件不同，这两个插件**不在 `WasmPlugin` CRD 里**，而是由控制面 `pkg/ingress/kube/configmap/mcp_server.go` 读取 `higress-config` ConfigMap 的 `mcpServer` 段，生成两个带 ECDS 引用的 `EnvoyFilter` 注入 filter 链。这一页讲的都是这条真实装载链，而不是插件 README 的抽象描述。

## Build and Loading

`plugins/golang-filter/main.go`：

```go
func init() {
	envoyHttp.RegisterHttpFilterFactoryAndConfigParser(mcp_session.Name, mcp_session.FilterFactory, &mcp_session.Parser{})
	envoyHttp.RegisterHttpFilterFactoryAndConfigParser(mcp_server.Name, mcp_server.FilterFactory, &mcp_server.Parser{})
	go api.LogError(http.ListenAndServe("localhost:6060", nil))
}

func main() {}
```

- 依赖的是 `github.com/envoyproxy/envoy/contrib/golang/...` 的 Go API（`api.StreamFilter`、`api.FilterCallbackHandler`、`api.PassThroughStreamFilter`），`main` 为空，`.so` 以 Go plugin 形态被 Envoy 加载。
- 自带 `pprof` 监听 `localhost:6060`；过滤器的调试日志通过 `api.LogDebugf` / `api.LogWarnf` 输出。
- README 给出的构建面：Higress ≥ 2.1.0；`make build`（支持 `GOARCH=arm64`）；根仓库 `make build-gateway-local` 会自动构建并把 `golang-filter.so` 拷进镜像。
- Envoy 侧配置类型是 `envoy.extensions.filters.http.golang.v3alpha.Config`，字段为 `library_id` / `library_path` / `plugin_name` / `plugin_config`。

## Control Plane Wiring

### higress-config 的 mcpServer 段

配置模型（`pkg/ingress/kube/configmap/mcp_server.go`）与 filter 的解析器一一对应：

| 字段 | 含义 | validator / 约束 |
| --- | --- | --- |
| `enable` | 总开关 | false 时 `ConstructEnvoyFilters` 返回空，不生成任何 EnvoyFilter |
| `redis` | `address` / `username` / `password` / `passwordSecret` / `db` | `passwordSecret` 要求 `name` 与 `key` 非空；`enable_user_level_server` 为真时必须配 redis |
| `sse_path_suffix` | SSE 路径后缀 | filter 端**必填且非空**，否则 Parse 报错 `sse path suffix is not set or empty` |
| `servers[]` | 内置 MCP server：`name` / `path` / `type` / `config` / `domain_list` | 交给 `mcp-server` 插件按 `type` 装配 |
| `match_list[]` | `match_rule_domain` / `match_rule_path` / `match_rule_type` / `upstream_type` / `enable_path_rewrite` / `path_rewrite_prefix` | `match_rule_type` 必填，取值 `exact` / `prefix` / `suffix` / `contains` / `regex`；`upstream_type` 取值 `rest` / `sse` / `streamable`；路径重写只允许 `sse` |
| `enable_user_level_server` | 用户级配置 + 限流 | 要求 redis 非空 |
| `rate_limit` | `limit` / `window` / `white_list` | 控制器侧结构体**没有 `error_text` 字段**（filter 解析器认它，但 ConfigMap 生成的 JSON 不会带出来） |

`validMcpServer` 在 ConfigMap 热更新入口做校验，不合法时记录错误并**直接返回 nil 不更新**（不是拒绝整个 ConfigMap）。

### 两个 EnvoyFilter 与 ECDS

`ConstructEnvoyFilters` 生成两份对象，名字分别是 `higress-config-mcp-server` 与 `higress-config-mcp-server-server`：

```go
sessionFilterRef := `{
	"name": "golang-filter-mcp-session",
	"config_discovery": {
		"config_source": { "ads": {} },
		"type_urls": ["type.googleapis.com/envoy.extensions.filters.http.golang.v3alpha.Config"]
	}
}`
```

- `mcp-session`：`ApplyTo: HTTP_FILTER`，`Match` 到 `envoy.filters.network.http_connection_manager` 下名为 `envoy.filters.http.cors` 的 `SubFilter`，操作为 `INSERT_AFTER`——**插在 CORS 之后**；同时追加一条 `EXTENSION_CONFIG` 的 `ADD`（名字同为 `golang-filter-mcp-session`）。
- `mcp-server`：同样的结构，但 `SubFilter` 是 `envoy.filters.http.router`，操作 `INSERT_BEFORE`——**插在 router 之前**；`EXTENSION_CONFIG` 的名字是 `golang-filter-mcp-server`。
- 两个 Filter 配置都通过 `config_discovery` 从 ADS 拉取（ECDS），而不是内联在 `typed_config` 里；真正的配置放在 `EXTENSION_CONFIG` 的 `typed_config` 中，`plugin_config` 用 `xds.type.v3.TypedStruct` 承载。
- `library_path` 固定写 `/var/lib/istio/envoy/golang-filter.so`；`library_id` 分别是 `mcp-session` / `mcp-server`，`plugin_name` 与之一致。

mcp-session 的 `match_list` 不是只来自 ConfigMap：`constructMcpSessionStruct` 会把 `mcp.MatchList` 和所有 `McpServerProvider` 提供的规则合并：

```go
matchList = append(matchList, mcp.MatchList...)
for provider := range m.mcpServerProviders {
	servers := provider.GetMcpServers()
	...
	for _, domain := range domains {
		matchList = append(matchList, &MatchRule{
			MatchRuleDomain:   domain,
			MatchRuleType:     server.PathMatchType,
			MatchRulePath:     server.PathMatchValue,
			UpstreamType:      server.UpstreamType,
			EnablePathRewrite: server.EnablePathRewrite,
			PathRewritePrefix: server.PathRewritePrefix,
		})
	}
}
```

`pkg/ingress/kube/mcpserver` 与 `pkg/ingress/kube/annotations` 的 `mcpServer` 注解会注册成 provider（`ingress_config.go` 里 `config.configmapMgr.RegisterMcpServerProvider(&config.mcpServerCache)`），所以常见用法是：**Ingress 注解声明某个 upstream 是 SSE/REST MCP 服务，session 插件自动把它当匹配规则翻译**，不必手写 `match_list`。

Redis 密码支持 Envoy 的密钥占位符：`passwordSecret` 存在时生成 `${secret.<ns>/<name>.<key>}` 或 `${secret.<name>.<key>}`，由 Envoy 侧替换，原文不会落进 EnvoyFilter。ConfigMap 更新触发的事件名就是 `higress-config-mcp-server`。

<div style="text-align: center;">

![golang-filter：两个 EnvoyFilter 与一条 Redis 往返](./img/higress-golang-filter-flow.svg)

</div>

<p style="text-align: center;">图 1. golang-filter：两个 EnvoyFilter 与一条 Redis 往返：控制面从 higress-config.mcpServer 生成两份 EnvoyFilter 与 ECDS 配置，请求先过 mcp-session 再过 mcp-server，共享状态全在 Redis。</p>

## mcp-session Plugin

### 配置解析

`mcp-session/config.go` 的 `Parser.Parse` 从 `TypedStruct` 取值：

- `match_list` → `common.ParseMatchList`；
- `redis` → `common.ParseRedisConfig` + `common.NewRedisClient`（失败只记日志，配置继续往下走，`redisClient` 为 nil）；
- `enable_user_level_server` 为真但 `redisClient == nil` → 直接返回错误；
- `rate_limit` → `limit` / `window` / `white_list` / `error_text`；
- `sse_path_suffix` 写进包级变量 `GlobalSSEPathSuffix`（**进程级全局，不是每配置实例**，同一 worker 内多份配置会互相覆盖，实际上只有一个 mcp-session 配置）；
- 配置解析时创建一个共享 `MCPServer`（`DefaultServerName = "higress-mcp-server"`，`Version = "1.0.0"`，带 `sync.RWMutex` 保证并发安全）。

`Parser.Merge` 对 `matchList`、`enableUserLevelServer`、`rateLimitConfig` 做子覆盖父，`redisClient` 与 `sharedMCPServer` 保留父配置的。`config.Destroy()` 负责关闭 Redis 连接。

### 匹配规则

`common/match.go` 的 `IsMatch` 有两个容易踩的行为：

```go
func IsMatch(rules []MatchRule, host, path string) (bool, MatchRule) {
	if len(rules) == 0 {
		return true, MatchRule{}
	}
	for _, rule := range rules {
		if matchDomainAndPath(host, path, rule) {
			return true, rule
		}
	}
	return false, MatchRule{}
}
```

1. **`match_list` 为空时匹配一切**，并且返回零值规则（`UpstreamType` 为空），此时 `processMcpRequestHeaders` 的 switch 落空，`needProcess=false` 直接放行——结果等价于不处理，但要注意"空列表 ≠ 无规则"的语义。
2. host 匹配用预解析的 `HostMatcher`：`*` 在前是后缀匹配（`*.foo.com`）、`*` 在后是前缀匹配（`api.*`）、否则精确匹配；比较前会按 Envoy 的规则剥掉端口（IPv6 的 `[]` 也处理了）。通配符只能放在开头或结尾，`a*b` 会被当成精确串。

路径匹配 `matchPattern` 支持 `exact` / `prefix` / `suffix` / `contains` / `regex`，规则顺序即优先级，命中第一条即返回。

### 请求与响应流程

`mcp-session/filter.go` 的 `filter` 内嵌 `api.PassThroughStreamFilter`，按需实现 `DecodeHeaders` / `DecodeData` / `EncodeHeaders` / `EncodeData`：

| 阶段 | 行为 |
| --- | --- |
| `DecodeHeaders` | `common.NewRequestURL(header)` 解析 URL 与是否内网；`IsMatch` 不匹配直接 `api.Continue`。匹配后设 `needProcess=true` |
| `/config` 路径 | 只在 `enableUserLevelServer` 为真时生效：非内网 → `SendLocalReply(403)`；GET → `mcpConfigHandler.HandleConfigRequest` 返回配置；其它方法（POST 存配置）→ `StopAndBuffer` 等 body |
| `RestUpstream` / `StreamableUpstream` | 非 SSE 路径时 `proxyURL = requestUrl`；用户级模式下从路径 `/serverName/uid/config` 拆出 `uid`，查 Redis 取编码后的配置，写到请求头 **`x-higress-mcpserver-config`**，并置 `ratelimit=true`；不需要限流时 `skipRequestBody=true` 直接流式透传 |
| `SSEUpstream` | `skipRequestBody=true`、删除 `Accept-Encoding`（响应体改写不支持 gzip） |
| 路径以 `GlobalSSEPathSuffix` 结尾且为 GET | 构造**每请求一个**的 `SSEServer`（共享 `MCPServer` + 当前 `messageEndpoint` + 可选 Redis），`SendLocalReply(200, "SSE connection create")`；非 GET 返回 405 |
| `DecodeData` | 只在 `needProcess && !skipRequestBody` 且上游是 rest/streamable 时处理：`userLevelConfig` 走配置写入；`ratelimit` 且 JSON-RPC method **不是 `tools/list`** 时取 `serverName`/`uid`、查编码配置，再做限流（配置非空才限） |
| `EncodeHeaders` / `EncodeData` | rest 上游：若 `proxyURL` 带 `sessionId`，把响应体发布到 Redis 频道；若是本地 SSE（`serverName != ""`）则 `buffer.Reset()` + `HandleSSE` 返回 `Running`；SSE 上游：缓冲到找到 `endpoint` 事件里的 URL，按规则改写后放行，并置 `needProcess=false` |

关于 `skipRequestBody` 的那段注释是真实历史坑：

```go
// The request body only needs to be buffered when user-level rate
// limiting is enabled, since that path inspects the JSON-RPC method in
// the body (see DecodeData). For plain REST/streamable MCP proxying we
// never touch the body, so skip buffering it and stream it directly to
// the upstream. Buffering the full body would otherwise cause large
// requests to be rejected with a 413 once the body exceeds Envoy's
// buffer limit, which cannot be enlarged from the Go filter. See #3238.
```

以及 SSE 上游分片的一个修复（#4651）：`cachedResponseBody` 里缓存过的 chunk 已经被 drain，所有消费缓存的路径必须把拼好的数据写回 buffer，否则客户端只看到最后一片。对应代码在 `encodeDataFromSSEUpstream` 里用 `combinedData := string(f.cachedResponseBody) + bufferData`，找不到 endpoint 时 `buffer.Reset()` 暂存，找到并改写后 `buffer.SetString(...)` 写回。

### SSE 与 Redis pub/sub

`common/sse.go` 的 `SSEServer.HandleSSE` 把每个连接映射成一个 Redis 频道 `mcp-server-sse:<sessionId>`：

- 首帧是 `event: endpoint\ndata: <messageEndpoint>?sessionId=<uuid>\n\n`，通过 `cb.EncoderFilterCallbacks().InjectData` 注入；
- 之后 `redisClient.Subscribe(channel, stopChan, callback)`，收到消息就 `InjectData` 推给客户端；
- 每 5 秒向同一频道发布一条 `ping` JSON-RPC 作为健康检查，保活同时也提醒客户端；
- 上游 rest 响应带 `sessionId` 时，`encodeDataFromRestUpstream` 把结果 `Publish` 到同一频道，形成"POST 走一个请求、SSE 走另一个长连接"的桥接。

因此没有 Redis 时本地 SSE 被直接拒绝，响应体常量是：

```go
RedisNotEnabledResponseBody = "Redis is not enabled, SSE connection is not supported"
```

`HandleMessage` 负责 POST 的 JSON-RPC：解析 `sessionId` 查询参数，`server.WithContext(...)` 注入 `ClientID`/`SessionID`，还把 `Authorization` 头（给 Higress Console API）和 `X-Istiod-Token` 头（给 Istiod debug API）挂到 context 上；有响应且带 `sessionId` 时回 202（标准 SSE 语义，结果走 SSE 流），不带 `sessionId` 时回 200（兼容 streamable HTTP）；通知类消息一律 202 无 body。注释掉的 `// _, ok := s.sessions.Load(sessionID)` 说明 session 校验目前没启用。

### 用户级配置与限流

- 配置存储：`handler/config_store.go` 的 `RedisConfigStore`，key 由 `GetConfigStoreKey(serverName, uid)` 生成；`/config` 的 GET 返回 `{"success":true,"config":{...}}`，POST 接收 `{"config":{...}}` 写入；之后普通请求读到的是 `GetEncodedConfig` 返回的编码串，随 `x-higress-mcpserver-config` 头传给上游 MCP server 实现。
- 限流：`handler/rate_limit_handler.go` 默认 `limit=100`、`window=86400`（24 小时）、`errorText="API rate limit exceeded"`；key 形如 `mcp-server-limit:<serverName>:<uid>:<window>:<limit>`，用一段 Lua 做固定窗口计数：

```lua
local ttl = redis.call('ttl', KEYS[1])
if ttl < 0 then
	redis.call('set', KEYS[1], ARGV[1] - 1, 'EX', ARGV[2])
	return {ARGV[1], ARGV[1] - 1, ARGV[2]}
end
return {ARGV[1], redis.call('incrby', KEYS[1], -1), ttl}
```

首次请求时写入 `limit-1` 并设 `EX window`，之后每次 `incrby -1`，**从第一次请求起一个固定窗口**（不是滑动窗口）；`white_list` 里的 uid 直接放行。只有 `tools/call` 会被限（`checkJSONRPCMethod(buffer.Bytes(), "tools/list")` 为真时跳过）。源码 TODO 自己写着：`// TODO: needs to be refactored, rate limit should be registered as a request hook in MCP server`。

## mcp-server Plugin

### 装配逻辑

`mcp-server/config.go` 解析 `servers` 数组，每个元素要求 `type`、`path`、`name`，`domain_list` 缺省为 `*`，`config` 交给对应类型的 `ParseConfig`：

```go
server := common.GlobalRegistry.NewServerConfig(serverType)
if server == nil {
	msg := fmt.Sprintf("server %s is not registered", serverType)
	parseErrors = append(parseErrors, msg)
	...
	continue
}
err := server.ParseConfig(innerCfg)
...
serverInstance, err := server.NewServer(serverName)
```

单个 server 失败只跳过该条目并汇总告警，不会让整个配置解析失败。装配出的 `SSEServerWrapper` 以 `path` 为消息端点（`WithMessageEndpoint(serverPath)`），SSE 端点是 `path + GlobalSSEPathSuffix`；若该类型实现 `common.BasicAuthProvider`，则把 `username/password` 交给 filter 做 Basic 校验。`config.Destroy` 逐个 `BaseServer.Close()`。

filter 侧（`mcp-server/filter.go`）只处理 POST：

- `DecodeHeaders`：按 host 与 `path` 前缀匹配到某个 server → 先做 Basic Auth（失败 401 + `WWW-Authenticate: Basic realm="MCP Server"`）→ 非 POST 返回 405 → 复制 header 组成 `http.Request`，`StopAndBuffer`。
- `DecodeData`：body 收齐后创建 `httptest.NewRecorder()`，调用 `server.BaseServer.HandleMessage(recorder, f.req, buffer.Bytes())`，再把 recorder 的状态码和 body 通过 `SendLocalReply` 返回，并维持 `Content-Type`。也就是说**网关进程直接完成了 JSON-RPC 处理，没有上游转发**。

### 已注册的 server 类型

`config.go` 的空白导入决定哪些类型会被编进 `.so`：

```go
_ "github.com/alibaba/higress/plugins/golang-filter/mcp-server/registry/nacos"
_ "github.com/alibaba/higress/plugins/golang-filter/mcp-server/servers/gorm"
_ "github.com/alibaba/higress/plugins/golang-filter/mcp-server/servers/higress/higress-api"
_ "github.com/alibaba/higress/plugins/golang-filter/mcp-server/servers/higress/higress-ops"
_ "github.com/alibaba/higress/plugins/golang-filter/mcp-server/servers/rag"
_ "github.com/alibaba/higress/plugins/golang-filter/mcp-server/servers/tool-search"
```

| `type` | 关键配置 | 工具 / 能力 |
| --- | --- | --- |
| `higress-api` | `higressURL`、可选 `description` | 调 Higress Console API：路由、服务、AI 路由、AI Provider、MCP Server、插件（request-block / custom-response / 通用插件配置）的增删改查工具 |
| `higress-ops` | `istiodURL`、`envoyAdminURL`、`namespace`（默认 `higress-system`）、**必填** `username`/`password`、可选 `istiodToken` | Istiod 与 Envoy 调试接口工具；强制 HTTP Basic（`GetBasicAuthCredentials`）；`istiodToken` 缺失时日志警告跨 Pod 访问可能 401 |
| `rag` | 默认配置含 splitter（recursive，500/50）、threshold 0.5、topK 10、Embedding `openai`、LLM `gpt-4o`、VectorDB `milvus`；支持 `username`/`password` Basic 认证 | 文档切分、向量入库与检索问答工具 |
| `tool-search` | `vector`（`type` / `vectorWeight` / `tableName` 默认 `apig_mcp_tools` / `host` / `port` / `database` / `username` / `password`）与 `embedding`（`apiKey` / `baseURL` 默认 DashScope 兼容模式 / `model` 默认 `text-embedding-v4` / `dimensions` 默认 1024） | 用 Milvus 向量检索预置的 MCP 工具元数据；单测上限 1000 个工具 |
| `database` | `dsn`、`dbType`（`mysql` / `postgres` / `clickhouse` / `sqlite`）、可选 `description` | 四个工具：`query`（只读 SQL）、`execute`（insert/update/delete）、`list tables`、`describe table`；GORM 惰性重连 |
| `nacos-mcp-registry` | `serverAddr`、`serviceMatcher`（map）、`namespace` / `ak` / `sk` / `regionId` | 从 Nacos 发现远程 MCP 服务：`CreateNacosMcpRegistry` 同时建 config client（Nacos 8848）与 naming client；工具变更通过 `OnToolChanged` 刷回 `MCPServer`；`registry/remote.go` 把工具调用映射成 HTTP 请求（`invokeContext.method/path`、`parametersMapping` 参数位置映射、`fixed-query-token` 凭证） |
| `nginx-migration` | `gatewayName` / `gatewayNamespace` / `defaultNamespace` / `defaultHostname` / `ragConfigPath` | 不在 `config.go` 的默认导入里：`integration/server.go` 带 `//go:build higress_integration`，另有独立的 `standalone` 目录（`cmd/main.go`），需单独构建才可用 |

### MCPServer 核心

`mcp-session/common/server.go` 是自带的 MCP 实现，不依赖 Wasm：`MCPServer` 维护 tools / resources / prompts / notification handler，方法有 `AddTool` / `AddTools` / `SetTools` / `DeleteTools`、`HandleMessage`、`handleInitialize` / `handlePing` / `handleListTools` / `handleToolCall` 等；`WithContext` 把请求级 context（含 `sessionId`、认证头）传进工具 handler，`GetDestoryChannel()` 暴露关闭信号（拼写就是 `Destory`，调用方照抄）。V2.2.5 中 `MCPServer` 是配置级共享、`SSEServer` 是请求级新建，原因写在 filter 注释里：

```go
// Create SSE server instance for this filter (per-request, not shared)
// MCPServer is shared (thread-safe), but SSEServer must be per-request (contains request-specific messageEndpoint)
```

## Pitfalls

| 坑 | 原因 |
| --- | --- |
| 配了 `rate_limit.error_text` 不生效 | `pkg/ingress/kube/configmap` 的 `MCPRatelimitConfig` 没有 `ErrorText` 字段，`constructMcpSessionStruct` 也不输出；只有直接手写 filter 配置时才认 |
| `enable_user_level_server: true` 但没配 redis | 校验失败，ConfigMap 不更新（`redis config cannot be empty when user level server is enabled`） |
| 开了用户级配置但 `/config` 返回 403 | `/config` 只允许内网来源；外网调用必须经内网或改由其它入口 |
| SSE 路径不是 `/sse` | `sse_path_suffix` 为空会让 mcp-session 的 `Parser.Parse` 直接报错，整个插件配置加载失败 |
| match_list 为空 / 只写了一条 `upstream_type: rest` 规则但请求是 SSE | 空列表返回 `MatchRule{}`，switch 无分支直接放行；SSE 路径必须显式 `upstream_type: sse` |
| SSE 上游响应被 gzip 后改写失效 | `processMcpRequestHeadersForSSEUpstream` 主动删了 `Accept-Encoding`，绕过它（比如上游强制 gzip）就没有响应体处理 |
| 多副本 / 多 worker 下 SSE 收不到消息 | SSE 流和 POST 消息可能落在不同 worker 或不同 Pod，必须靠 Redis pub/sub 桥接；无 Redis 时 SSE 被拒是设计行为 |
| 大请求被 413 | 非限流路径不会缓冲 body（`skipRequestBody=true`），如果开了用户级限流，body 会被完整缓冲并受 Envoy buffer 限制，这是已知设计取舍（#3238） |
| `nginx-migration` 配了但解析时报 `server nginx-migration is not registered` | 该 server 带 `higress_integration` 构建标签，不在默认 `mcp-server` 包的导入列表里 |

## Verification Protocol

### Sources and Verification Rules

- 源码基线：`E:\Projects\higress-2.2.5\plugins\golang-filter\`（`main.go`、`mcp-session/`、`mcp-server/`、`README.md`）与 `pkg/ingress/kube/configmap/mcp_server.go`、`pkg/ingress/config/ingress_config.go`、`helm/core/values.yaml`。
- 代码块均为原文摘录，路径保留但不写行号；表格中的"不支持 / 默认值"逐条对照源码常量与结构体字段。

### Disproved Claims

- ❌ "golang filter 是 WasmPlugin 的一种"——它由 `higress-config` 的 `mcpServer` 段生成 `EnvoyFilter` + `EXTENSION_CONFIG` 注入，走 `envoy.filters.http.golang`，与 `WasmPlugin` 无关。
- ❌ "mcp-session 可以没有 Redis 也能跑 SSE"——`RedisNotEnabledResponseBody` 与 `enableUserLevelServer && redisClient == nil` 的解析报错都是硬约束。
- ❌ "限流是滑动窗口"——Lua 脚本是首次写入 + `EX window` 的固定窗口倒计数。
- ❌ "`tools/list` 也受限流"——`DecodeData` 显式跳过 `tools/list`。
- ❌ "`error_text` 可以通过 ConfigMap 配"——控制器侧结构体没有该字段。
- ❌ "SSE endpoint 改写对所有 upstream 生效"——仅 SSE upstream 且规则 `enable_path_rewrite: true`、`match_rule_type: prefix` 时才改写，`ParseMatchList` 对不满足的会打警告。
- ❌ "mcp-server 会把请求转发给上游"——`DecodeData` 用 `httptest.NewRecorder` 调本地 `HandleMessage` 后 `SendLocalReply`，是进程内应答。

## Unverified

- `mcp-session/common/registry.go`、`auth.go`、`basicauth`、`crypto` 的具体实现未逐行读，只确认存在；`BasicAuthProvider` 的密码比较是否常量时间未核实。
- `mcp-session/common/redis.go` 的 `keepAlive` / `reconnect` 重试间隔与 `Subscribe` 断线重连细节未读。
- `mcp-session/filter.go` 末尾 100 余行（`checkJSONRPCMethod` 之后的辅助函数、`findEndpointUrl` 的完整解析）未逐行读；`endpoint` 事件解析只确认了 JSON-RPC `ping`/`endpoint` 结构。
- `mcp-server/servers/higress/higress-api` 下每个 tools 文件的具体工具名与入参 schema 未逐个列出（只确认 route/service/ai_provider/ai_route/mcp_server/plugins 六组注册入口）。
- `nginx-migration` 的 `standalone/` 与 `integration/` 两个入口的完整工具清单未读。
- `rag` / `tool-search` 内部 Milvus 与 embedding 的请求细节未逐行读。

## Links

- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [AI Gateway](/docs/CS/Framework/Higress/AI_Gateway.md)
- [Plugin System](/docs/CS/Framework/Higress/Plugin.md)
- [Plugin Loading Internals](/docs/CS/Framework/Higress/Plugin_Loading_Internals.md)
- [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)
- [Service Discovery](/docs/CS/Framework/Higress/Service_Discovery.md)

## References

- [MCP 协议规范](https://modelcontextprotocol.io/specification)
- [Envoy Golang Filter](https://github.com/envoyproxy/envoy/tree/main/contrib/golang)
- [Higress MCP Server 文档](https://higress.cn/docs/latest/user/mcp-server/)
- [mark3labs/mcp-go](https://github.com/mark3labs/mcp-go)