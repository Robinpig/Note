# MCP Server

> `mcp-server` 让网关自己成为一个 MCP Server：客户端用 JSON-RPC 调 `tools/list` / `tools/call`，Higress 在 Mesh 内把工具调用翻译成对后端 REST API 的 HTTP 请求（`server.type: rest`，默认），或原样代理到已有的上游 MCP Server（`mcp-proxy`）。它的实现不在 `extensions/mcp-server` 那 32 行入口里，而在可复用的框架包 `plugins/wasm-go/pkg/mcp/`。

## Introduction

`plugins/wasm-go/extensions/mcp-server/main.go` 只做了一件事：把两个预注册的 Go 工具集 `quark-search`、`amap-tools` 注册进 MCP 框架并启动。真正被 `mcp-server` 插件、`mcp-router` 插件、以及 golang-filter 内置 MCP Server 共用的是 `pkg/mcp`：配置解析、协议识别、方法路由、工具权限、模板渲染、REST 调用、凭证抽取与注入、参数 schema 校验都在这一层。

本页按“请求头闸门 → legacy/modern 协议分代 → 方法路由与权限 → REST 工具执行 → 凭证两段流 → schema 校验与结果整形”的顺序展开，重点纠正常见误解：MCP 端点不接受 GET/DELETE、不支持在这个端点建立 SSE 会话；`allowTools` 动态头读完即删；`applySecurity` 失败不阻断调用；REST 工具不是简单转发，而是一套带位置参数与 Go 模板的小型编排器。

## 一、配置模型：一个插件实例对应一个 Server

`parseConfigCore` 用 `server` 或 `toolSet` 二选一决定实例形态：

| 配置形态 | 实例 | 说明 |
|---|---|---|
| `server` + `type: rest`（默认） | `RestMCPServer` | 需要 `tools` 数组；最典型的 REST-to-MCP |
| `server` + `type: mcp-proxy` | `McpProxyServer` | 反向代理已有 MCP Server，`tools` 可选（可不写 tools 代理全部工具） |
| `server` 无 `tools` 且名称已预注册 | Go 内置 Server 的克隆 | 如 `quark-search`、`amap-tools`，仅注册名称与 `config` 即可 |
| `toolSet` | `ComposedMCPServer` | 组合多个已注册 Server 的部分工具，只对外暴露聚合 `tools/list` |

几个默认值与校验：

- `server.name` 必填；`server.version` 缺省为 `1.0.0`；`toolSet.name` 直接作为实例的 server name。
- `type` 缺省为 `rest`。
- 单个 Server 实例会 `Clone()` 一份注册模板再 `SetConfig`，因此同一进程里不同路由的同名 Server 互不污染。
- 配置发布阶段会编译“direct tool 快照”，schema 推导失败**不会**拒绝配置发布，而是把该工具标记为 `legacy-only` 或 `validation-unavailable` 状态（见第八节）。
- 单插件模式下还注册了 `server/discover`、`initialize`、`ping`、`notifications/initialized`、`notifications/cancelled`、`tools/list`、`tools/call` 七个方法处理器。

## 二、请求头闸门：只收 POST JSON

`onHttpRequestHeaders` 一进来就设置请求/响应体缓冲上限，然后做一连串拒绝式检查：

1. 调用 `ctx.DisableReroute()`，避免后续重路由让 MCP 请求落到别的上游。
2. 移除 `accept-encoding`，防止后端压缩响应导致插件读不到明文 body。
3. 从方法、authority、请求头构造 `protocol.Transport`，并**立即移除**三个镜像协议头：`MCP-Protocol-Version`、`Mcp-Method`、`Mcp-Name`——它们只给插件判定协议代际用，不传给上游。
4. `protocol.ValidateOrigin` 校验 `Origin` 与 authority 的信任关系；不通过直接返回协议错误并 `HeaderStopAllIterationAndWatermark`，请求不会进 body 阶段。
5. 若携带现代协议身份头，请求体上限从 legacy 的 `100 MiB` 收紧到 `1 MiB`；同时对 `MCP-Protocol-Version` 做版本检查，既不是 legacy 三个版本也不是 modern 版本就拒绝；`ValidateModernTransport` 不通过、缺少 `Mcp-Method`、或请求没有 body 也都拒绝。
6. `GET` 一律返回 405（`not_support_sse_on_this_endpoint`），即这个端点不提供旧式 SSE 会话通道；`DELETE` 同样返回 405（`session_termination_not_supported`），不支持客户端显式终止会话；没有请求体返回 400。
7. 全部通过后返回 `HeaderStopIteration`，暂停后续 filter，等 body 到齐再处理。

> [!NOTE]
> 这与官方文档“另一个传输方式是 `sse`”并不矛盾：`sse` 是 `mcp-proxy` **上游侧**代理已有的 SSE MCP Server 用的；`mcp-server` 自己作为对客户端的 Server 端只暴露 Streamable HTTP 的 POST JSON-RPC 端点。

## 三、协议分代：legacy 与 modern

`protocol/version.go` 把 MCP 版本划成两个互斥族：

- **legacy**：`2024-11-05`、`2025-03-26`、`2025-06-18`，由 `initialize` 协商；
- **modern**：`2026-07-28`，要求请求头必须同时带 `MCP-Protocol-Version`、`Mcp-Method`、`Mcp-Name`，且是单消息交换。

`onHttpRequestBody` 用 `protocol.PrepareRequestWithPolicy` 解析请求体，并由 `modernMethodPolicy` 决定哪些方法在 modern 下可用：

- `server/discover`：只有注册了对应 handler 才可用；
- `composed`（`toolSet`）实例的 `tools/call`：显式不可用（应为 `mcp-router` 路由到具体 server）；
- 其余方法按 `methodHandlers` 是否存在判定。

legacy 请求体直接交 `utils.HandleJsonRpcMethod`，走传统 JSON-RPC 分发；modern 请求体写入 `consts.CtxProtocolRequest`，走 `utils.HandleModernJsonRpcMethod`，并支持 `RequestScopedCancellableTool.Cancel`——客户端断开时取消异步工具；流结束时 `onHttpStreamingResponseBody` / `onHttpStreamDone` 也会调用 `request.Cancel()`。

`initialize` 的协商语义是：请求必须带 `protocolVersion`；若客户端请求的版本在支持列表里原样回；否则回落到服务端支持的最新 legacy 版本并在响应中告知，而不是直接报错。modern 版本**不参与** legacy `initialize` 协商。

## 四、方法路由与工具权限

### 4.1 内置方法

- `ping`：直接返回空对象结果。
- `notifications/initialized`、`notifications/cancelled`：直接返回 HTTP 202。
- `initialize`：返回 `protocolVersion`、`capabilities.tools`（空对象）与 `serverInfo{name, version}`。
- `server/discover`：仅 modern 有效，根据 `tools/list` 与 `tools/call` 是否都可用决定能力描述，再经 `ShapeResult` 整形。
- `tools/list`：非 proxy 的默认实现先算 `effectiveAllowTools`，再按协议代际取列表——legacy 用 `buildToolList`（可带 `outputSchema`），modern 用 `directTools.buildModernToolList`（刻意省略未通过校验的 `outputSchema`）。
- `tools/call`：非 proxy 的默认实现见下；proxy 实例的 `tools/list` / `tools/call` 在配置解析阶段被替换成支持 `ActionPause` 的代理专用处理器。

### 4.2 双闸门 `allowTools`

权限是**配置白名单与请求头白名单的交集**：

- 配置里 `allowTools` 不存在 = `nil`（不限制）；`allowTools: []` = 空集合（拒绝全部）。
- 插件每次计算有效集合时读取请求头 `x-envoy-allow-mcp-tools`，**读完立即从请求里删除**，避免把控制头透传给上游。
- 请求头判定规则很细：头缺失或值是**空字符串**时，视为 `headerExists=false`（不构成限制）；值非空但只含空白/逗号（如 `" , "`）时，解析出空集合，与配置取交集后拒绝全部工具。
- 配置与头都没限制时返回 `nil` 表示允许全部；只有一方限制时用该方；两方都有则取交集并**保留空交集指针**而不是退回 `nil`。

`tools/call` 命中有效集合之外的工具名时，直接返回 JSON-RPC `InvalidParams` 错误 `Tool not allowed: <name>`，不会进入工具执行。

### 4.3 调用流程

默认 `tools/call` 的步骤：

1. 对 `toolSet` 实例直接返回 method not found 并在日志中提示应由 `mcp-router` 路由。
2. 安装结果适配器；取 `params.name` 与 `params.arguments`；计算有效 allowTools 并做白名单检查。
3. modern 请求额外走 schema 校验分支（见第八节）；legacy 请求按 `config.server.GetMCPTools()` 取工具。
4. 找不到工具返回 `unknown tool: <name>`。
5. 写两个 filter state 属性 `mcp_server_name`、`mcp_tool_name` 供可观测/审计使用。
6. 用 `tool.Create(argumentsRaw)` 创建**请求级实例**（参数解析、类型转换、默认值都在这里完成），绑定 modern 取消回调，然后调用 `toolInstance.Call(ctx, config.server)`。
7. 工具没有把 `CtxNeedPause` 置真时解绑取消回调（同步完成的工具不需要后续取消）；工具返回错误则 包成工具执行错误。

## 五、REST-to-MCP 工具：模板化的小型编排器

### 5.1 模板数据与函数

工具调用时模板的数据根是 `{"config": <server.config>, "args": <规范化后的参数>}`。`RestTool.parseTemplates` 在配置解析阶段一次性完成所有模板编译（URL、每个 header、body、response、errorResponse），失败即配置报错。

模板函数只有两个：

- `getSocketIP`：从 Proxy-Wasm `source.address` 取对端地址并剥端口（兼容 IPv4/IPv6 方括号形式）；
- `getRealIP`：优先取 `x-forwarded-for` 的第一段，没有才回退 socket 地址。

模板用 Go `text/template` 语法（README 示例里的 `{{.args.x}}`、`{{gjson ...}}` 等由框架支持）。响应模板里 `errorResponseTemplate` 的数据另外被 `sjson` 注入 `_headers` 映射，所以能写 `{{gjson "_headers.\\:status"}}` 或 `{{.data.value}}` 同时读状态、响应头与响应体。

### 5.2 直接响应工具

如果 `requestTemplate.url` 为空，该工具被判定为**直接响应工具**（`isDirectResponseTool=true`）：

- 必须配置 `responseTemplate.body`，否则解析报错；
- 调用时不发任何 HTTP 请求，只用 `config + args` 渲染响应模板并返回文本；
- 配了 `outputSchema` 且渲染结果是合法 JSON 时，同时作为 `structuredContent` 返回。

### 5.3 参数规范化与位置

`RestMCPTool.Create` 按 `args[].type` 做类型转换：

- `boolean`：`"true"` / `"false"` 字符串转布尔；
- `integer`：`float64` 截断为 int，或数字字符串转 int64 再转 int；
- `number`：数字字符串转 `float64`；
- 其他类型原样；参数缺失且有 `default` 时写入默认值；解析不了的值保持原样而不是报错。

参数按 `args[].position` 分类，位置名统一转小写：

| position | 去向 |
|---|---|
| `path` | 在 URL 模板渲染结果里做 `{name}` 字符串替换 |
| `query` | 写入 `url.Query()` 后 `Encode()` |
| `header` | 追加到请求头列表 |
| `cookie` | 追加到 `Cookie` 头（已有则用 `; ` 拼接） |
| `body` | 写入 body（按 body 组装策略） |
| 未配 position | 默认参数，按 `argsToUrlParam` 进 query，或按 body 策略进 body |

### 5.4 Body 组装优先级

配置解析期先校验：`argsToJsonBody`、`argsToUrlParam`、`argsToFormBody` **最多只能有一个**为 true，同时设两个直接配置报错。调用时优先级：

1. **显式 `requestTemplate.body` 模板**：渲染结果作为 body；若渲染结果首尾是 `{}` 或 `[]` 且 `json.Unmarshal` 通过，自动补 `Content-Type: application/json; charset=utf-8`（已有 JSON 类型头则不补）。
2. **`argsToJsonBody`**：把 `body` 位置参数与默认参数合并后 `json.Marshal`，补 JSON 类型头。
3. **`argsToFormBody`**：把 `body` 参数与默认参数编码成 `application/x-www-form-urlencoded`，补表单类型头。
4. **只有 `body` 参数、没有任何开关**：已有表单类型头就按表单编码，否则默认按 JSON 编码并补 JSON 头。

若最终没有 `Accept` 头，会补 `Accept: */*`。原始客户端请求的 `Accept` 头一定会被移除；`Authorization` 的移除规则取决于安全配置（见下节）。

### 5.5 响应处理与错误

调用通过 `ctx.RouteCall(method, url, headers, body, callback)` 发出。回调里：

- **状态码非 2xx**：若配置了 `errorResponseTemplate`，用“响应体 + `_headers`”渲染模板；模板结果非空则把它作为工具错误文本返回，否则回退默认文案 `call failed, status: <code>, response: <body>`。出错通过 `utils.OnMCPToolCallError` 包装。
- **2xx 且 `Content-Type` 以 `image/` 开头**：直接走 `SendMCPToolImageResult`，把二进制按 `image` 内容块返回。
- **2xx 文本**：有 `responseTemplate.body` 就用模板渲染；否则按 `prependBody + 原始 body + appendBody` 拼接；三者都没有就返回原始 body。最终结果为空串时补 `"success"`。
- 配了 `outputSchema` 且原始响应是合法 JSON 时，额外附带 `structuredContent`。
- `RouteCall` 本身返回错误时统一报 `route failed` 并记日志。

`responseTemplate.body` 与 `prependBody` / `appendBody` 互斥，同时配置在解析期报错。

## 六、凭证两段流：downstream 与 upstream

MCP 的安全配置把“客户端 → 网关”和“网关 → 上游 REST”拆成两段，每段都可以工具级覆盖服务器级：

| 阶段 | 工具级字段 | 服务器级回退 | 作用 |
|---|---|---|---|
| downstream | `tools[].security` | `server.defaultDownstreamSecurity` | 从进站请求中**提取并移除**客户端凭证，仅 `passthrough=true` 时保留给上游复用 |
| upstream | `tools[].requestTemplate.security` | `server.defaultUpstreamSecurity` | 把凭证按 scheme 注入发往上游的请求 |

安全方案（`securitySchemes`）支持两种 type：

- `http`：`scheme` 为 `bearer` 或 `basic`。注入时若值没有 `Bearer ` 前缀则补；basic 配置若是 `user:pass` 形式会自动 base64，若已是 token 则直接补 `Basic ` 前缀。提取时严格匹配前缀，不匹配返回错误。
- `apiKey`：`in` 为 `header` 或 `query`，需要 `name`。header 模式移除进站同名头；query 模式从 `:path` 解析出参数值（“移除”体现在网关重建上游 URL 而不带它）。

凭证选择顺序是：上游透传凭证（仅当下游 `passthrough` 为真且成功提取到）优先；否则用 `securityRequirement.credential`，再回退 `securityScheme.defaultCredential`；都没有则报错。

最容易踩的两个源码行为：

- **`passthroughAuthHeader` 默认 false**：当工具没有配置任何工具级 `security.id` 且没有开启该开关时，通用兜底逻辑会移除原始 `Authorization` 头。要保留客户端凭证必须显式配置。
- **`applySecurity` 失败只记日志不中断**：找不到 scheme、缺凭证等错误发生在 `RouteCall` 之前，源码注释明确“continue, rather than failing the entire call”，随后请求仍会带着**可能不完整的认证信息**发出去。安全敏感场景不能依赖它把请求拦住。

## 七、mcp-proxy 与 toolSet 的边界

- `server.type: mcp-proxy`：`setupMcpProxyServer` 校验 URL 与配置，创建代理 Server。可以额外配置 `tools[]` 只暴露部分工具；不写 tools 就是代理上游全部工具。上游传输在 `server.mcpServerURL` / `server.transport` 指定，支持 `http`（StreamableHTTP）与 `sse`。`tools/list`、`tools/call` 用代理专用处理器，支持暂停等待上游响应的异步模式；SSE 响应由 `onHttpResponseHeaders` 标记 `CtxSSEProxyState` 并 `NeedPauseStreamingResponse`，在 `onHttpStreamingResponseBody` 里逐块处理。
- `toolSet`：`ComposedMCPServer` 按 `serverTools[].serverName + tools[]` 组合多个 Server 的工具，用于对外只暴露受控子集；它只负责聚合 `tools/list`，`tools/call` 在自身端点被明确禁用，需要 `mcp-router` 按工具名前缀路由到实际 Server（`mcp-router` 的 `___` 分隔符与重写细节见 [Plugin](/docs/CS/Framework/Higress/Plugin.md) 的 MCP Router 段）。

## 八、modern 协议下的参数 schema 校验

这是 v2.2.5 最容易漏读的新增层。`onPluginStartOrReload` 为每个插件上下文创建 `GlobalToolRegistry` 和两个降级计数指标：

- `mcp_server_schema_validation_unavailable_published_total`
- `mcp_server_schema_validation_unavailable_call_blocked_total`

`compileDirectToolSnapshot` 在配置发布时把每个工具编成“直接工具快照”，包含工具实例、输入 schema 校验器与 schema 状态：

- `validated`：schema 可推导，modern 调用前用 `validateArguments(argumentsRaw)` 校验；失败返回 `isError` 工具结果（文本说明参数非法），并记细节 `mcp:<server>:tools/call:invalid_arguments`。
- `legacy-only`：输入 schema 无法按现代规则验证（如结构不合法）。该工具**不出现在 modern 的 `tools/list`**，modern 调用会被拒并返回 `legacy_only_schema` 错误文本；legacy 客户端仍可照常调用。
- `validation-unavailable`：校验器当前不可用。modern 调用被拦截、`modernCallBlocked` 指标加一，并返回校验不可用错误。

`tools/list` 在 modern 下也只从这份快照构建，未校验的 `outputSchema` 被省略。这套机制只作用于**直接工具**（REST 与预注册 Go Server）；代理 Server 的描述与调用保持透明，不由网关做 schema 校验。

## 九、可观测与失败边界

- 工具调用写 filter state 属性 `mcp_server_name`、`mcp_tool_name`，可被日志与追踪消费。
- schema 降级只在配置发布与 modern 调用两个时点计数，legacy 调用不受影响。
- `onHttpRequestHeaders` 中的协议错误都走 `utils.SendProtocolError` 并短路请求；`onHttpRequestBody` 的解析错误同样转成 JSON-RPC 协议错误响应。
- 响应阶段只有开启 SSE 代理状态时才暂停流式响应；普通响应原样流回客户端。
- `CtxNeedPause` 为真的异步工具会保留取消绑定，客户端断开或流结束时触发 `Cancel()`。

## Unverified

- `utils.HandleJsonRpcMethod` / `HandleModernJsonRpcMethod` 与 `HandleJsonRpcMethod` 内部对批量 JSON-RPC、通知消息无 `id`、错误码映射的完整规则未逐行展开，本文只覆盖方法处理器层面的行为。
- `protocol.ValidateOrigin` 的 `trustedOrigin` 具体信任规则（是否只比较 authority、是否放行无 Origin 请求）未逐项展开，只确认校验失败会返回协议错误并短路。
- `ShapeResult` 与 `DiscoveryResult` 对 modern 结果 envelope 的完整字段结构未逐字段抄录。
- `McpProxyServer` 的代理工具翻译与 SSE 代理状态机分布在 `proxy_server.go`、`proxy_tool.go`、`sse_proxy.go` 近 4000 行代码中，本文只按边界描述，未逐个方法展开；其与上游的协议版本协商细节待单独核对。
- `ctx.RouteCall` 的超时、重试与目标集群选择由 wrapper 实现，未在本仓库源码内核对。
- `template.FuncMap` 里是否还有由 wrapper 注入的额外函数（如 README 示例中的 `gjson`）需查外部 wasm-go 依赖，本地仅确认 `getSocketIP`、`getRealIP` 两个自定义函数。

## Links

- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [Plugin](/docs/CS/Framework/Higress/Plugin.md)
- [AI Gateway](/docs/CS/Framework/Higress/AI_Gateway.md)
- [Golang Filters](/docs/CS/Framework/Higress/Golang_Filters.md)
- [Service Discovery](/docs/CS/Framework/Higress/Service_Discovery.md)
- [Source Map](/docs/CS/Framework/Higress/Source_Map.md)

## References

- <higress-2.2.5>：plugins/wasm-go/extensions/mcp-server/main.go
- <higress-2.2.5>：plugins/wasm-go/pkg/mcp/mcp.go
- <higress-2.2.5>：plugins/wasm-go/pkg/mcp/server/plugin.go
- <higress-2.2.5>：plugins/wasm-go/pkg/mcp/server/rest_server.go
- <higress-2.2.5>：plugins/wasm-go/pkg/mcp/server/auth_utils.go
- <higress-2.2.5>：plugins/wasm-go/pkg/mcp/protocol/transport.go
- <higress-2.2.5>：plugins/wasm-go/pkg/mcp/protocol/version.go