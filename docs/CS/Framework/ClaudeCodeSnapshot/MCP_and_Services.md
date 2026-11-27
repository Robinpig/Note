## Introduction

Claude Code 的 MCP 集成覆盖三件事：**配置发现**（多来源 config 合并 + scope 标注）、**连接管理**（五种 transport + OAuth 自动流程 + Channel 权限中继）、**工具注入**（每个 server 的 tools/prompts/resources 动态转成 Engine 可识别的 Tool 对象）。全部实现在 `services/mcp/`（22 个文件），调用链入口是 SDK 的 `@modelcontextprotocol/sdk/client`。

MCP 工具与内置工具地位平等——Engine 调 `runTools()` 时 MCP 工具与 Bash/FileRead/Grep 一起走相同的 `Tool` 接口、相同的权限检查、相同的 ToolResult 处理链。差异只在工具内部实现：内置工具自己执行，MCP 工具转发 JSON-RPC 请求到外部 server。

## 配置来源与 Scope

MCP server 配置有 **7 个 scope**（`ConfigScope` schema 枚举），按优先级从低到高：

| Scope | 来源 | 说明 |
| :--- | :--- | :--- |
| `local` | 会话内动态添加 | 运行时通过 `/mcp add` 注册，session 结束即丢 |
| `user` | `~/.claude/mcp.json` | 用户全局 |
| `project` | `./.claude/mcp.json` + `./.mcp.json` | 项目级（`.mcp.json` 原子写入 + 保留权限） |
| `dynamic` | IDE Bridge 推送（`sdk` transport） | IDE 扩展声明的 server |
| `enterprise` | `managed-mcp.json` | MDM 托管，强制生效 |
| `claudeai` | Claude.ai 账号关联 | 从 claude.ai 同步（`claudeai.ts`） |
| `managed` | 插件 + GrowthBook 下发 | 插件声明 + 市场认证 |

`getAllMcpConfigs()` 合并多源配置时**同名 server 后者覆盖前者**，同时保留 scope 标注在 `ScopedMcpServerConfig.scope` 字段。Enterprise/managed scope 的 server 不允许用户禁用——`isMcpServerDisabled()` 对 `enterprise` 返回 false。

## Transport 类型

`Transport` schema 枚举 7 种（MCP SDK 原生 4 种 + Claude Code 内部扩展 3 种）：

| Transport | Config 类型 | SDK Transport | 典型场景 |
| :--- | :--- | :--- | :--- |
| `stdio` | `McpStdioServerConfig` | `StdioClientTransport` | 本地进程，最常见 |
| `sse` | `McpSSEServerConfig` | `SSEClientTransport` | 远程 HTTP + SSE |
| `http` | `McpHTTPServerConfig` | `StreamableHTTPClientTransport` | MCP 2025-03 streamable HTTP（同时支持 JSON POST + SSE） |
| `ws` | `McpWebSocketServerConfig` | 自定义 `WebSocketTransport` | WebSocket 远程 server |
| `sse-ide` | `McpSSEIDEServerConfig` | IDE 内部 SSE | VS Code / JetBrains 扩展 |
| `ws-ide` | `McpWebSocketIDEServerConfig` | IDE 内部 WS | 同上，备用通道 |
| `sdk` | `McpSdkServerConfig` | `SdkControlClientTransport`（**Claude Code 自定义**） | IDE Bridge 推送的 server |

每个 transport 有各自的配置字段：`stdio` 要 `command + args + env`；HTTP/SSE 要 `url + headers + headersHelper + oauth`；`ws-ide` 还要 `ideName` 和可选 `ideRunningInWindows`（影响路径转换）。

`headersHelper` 是 Claude Code 的扩展——允许 server 声明一个辅助脚本动态生成请求头（比如每次请求前生成签名），区别于静态 `headers`。

## 连接管理

### ensureConnectedClient：带 session 过期检测的重连

工具调用前通过 `ensureConnectedClient(ConnectedMCPServer)` 获取活 client：

1. 如果 `ConnectedMCPServer.client` 已存在且处于 ready → 直接返回
2. 否则根据 `transport` 类型创建 transport 对象，调 `new Client(transport, { name: 'claude-code', version })` + `client.connect()`
3. 连接成功后注册三个 handler：
   - `registerElicitationHandler()` → 处理 server 发来的 `ElicitRequest`（用户授权流）
   - `registerNotificationHandlers()` → 处理 server 的 `notifications/claude/*`（channel 消息、进度更新）
   - OAuth token refresh hook → token 过期时自动走 refresh 流程
4. `isMcpSessionExpiredError()` 检测 HTTP 404 + JSON-RPC `-32001`（"Session not found"）→ 丢弃旧 client 重连一次

Session 过期区分于 server 彻底挂掉——前者 transport 还活着但 server 端 session 已回收（WebSocket 重连、HTTP session 超时），后者 transport 本身不可达。

### 批量连接 + 并发

`connectMcpServers()` 用 `p-map` 批量连接，`concurrency` 参数控制并行度。连接过程中：
- OAuth server 先走 `discoverOAuthServerInfo()`（`/.well-known/oauth-authorization-server`）→ DCR（动态客户端注册）→ token 交换
- 401 错误触发 `handleOAuth401Error()` → 刷新 token 或降级为 `needs-auth` 状态
- **Auth cache**：`mcp-needs-auth-cache.json`（15 min TTL），记录哪些 server 最近 auth 失败过，避免每次 turn 都弹 OAuth

### 名称规范化

`normalizeNameForMCP()` 把 server name 转成 `^[a-zA-Z0-9_-]{1,64}$`（API 限制），非法字符全换成 `_`；`buildMcpToolName(serverName, toolName)` 用 `__` 拼接成 `serverName__toolName` 作为 Engine 里注册的 Tool name。

## OAuth 流程

`auth.ts` 实现了完整的 OAuth 2.1 + PKCE 流程，叠加 Claude Code 特有的几层：

**基础 OAuth 流程**：
1. `discoverOAuthServerMetadata()` → fetch `/.well-known/oauth-authorization-server`
2. `discoverOAuthServerInfo()` → client credentials / DCR
3. OAuth 2.1 Device Authorization（或 Authorization Code + PKCE）
4. `openBrowser()` 打开授权 URL，CLI 本地启 `oauthPort.ts` 回调 server（随机选端口 + `findAvailablePort()`）
5. Token 存 macOS keychain（`secureStorage/`），过期前自动 refresh

**Claude Code 扩展**：

| 扩展 | 用途 |
| :--- | :--- |
| `headersHelper` | server 声明辅助脚本，动态生成签名头 |
| **Cross-App Access (XAA)** | `xaa.ts` + `xaaIdpLogin.ts`——Claude Code 用 IdP OIDC token 换 MCP server 的 access token（`XaaTokenExchangeError`），适合企业 SSO |
| `wrapFetchWithStepUpDetection()` | 检测 OAuth step-up（server 要求额外 auth）并触发 |
| **Step-up detection** | server 可以声明 step-up 要求（MCP spec 2025-03），CLI 收到后重新走 OAuth 流程 |
| `redactSensitiveUrlParams()` | 日志里隐藏 state/code/code_verifier 等敏感参数 |
| **Non-standard grant handling** | Slack 等 server 用 `invalid_refresh_token` / `token_expired`（非 RFC 6749 的 `invalid_grant`），被 normalize 后统一触发 token invalidation |

## Elicitation：Server 主动请求用户输入

MCP spec 允许 server 在工具执行过程中发起 `ElicitRequest`——比如"请在浏览器里授权并确认"或"请填入 API Key"。Claude Code 的处理在 `elicitationHandler.ts`：

```text
  Server ── ElicitRequest (mode: 'form' | 'url') ──▶ client.setRequestHandler
                                                          │
                                                    1. runElicitationHooks()  ← hooks 可以程序化响应，跳过 UI
                                                          │
                                                    2. UI（CLI 终端 form，或 Bridge/IDE channel）
                                                          │
                                                    3. 等待用户 resolve()
                                                          │
                       ElicitationCompleteNotification ◀── Server 确认完成（mode:'url' 的 phase 2）
```

URL mode 有额外的 phase 2——用户在浏览器完成操作后，server 发 `ElicitationCompleteNotification`，CLI 收到后自动关闭 UI 等待态。`ElicitationWaitingState` 控制 UI 上显示什么按钮（Retry / Skip / Cancel）。

## Channel 权限中继

`channelPermissions.ts` + `channelAllowlist.ts` 实现了一个 Claude Code 独有的通道系统——CLI 在终端之外，额外通过已注册的 MCP server（Telegram、Discord、iMessage 等）把权限 prompt 推出去，终端和 channel **谁先收到有效回复谁赢**（race via `claim()`）。

### 安全设计

| 层 | 机制 |
| :--- | :--- |
| **GrowthBook 开关** | `tengu_harbor`（总开关，默认 false）+ `tengu_harbor_permissions`（权限中继开关） |
| **插件级 allowlist** | `tengu_harbor_ledger` 存 `{ marketplace, plugin }` 列表，只有在 ledger 里的 channel plugin 才能注册 |
| **reply 格式约束** | `/^\s*(y\|yes\|n\|no)\s+([a-km-z]{5})\s*$/i`——5 位小写字母（排除 l，防视觉混淆），25⁵ ≈ 9.8M 空间 |
| **substring blocklist** | 避免生成的 ID 拼出脏话（fuck/shit 等 16 个词，命中就 re-hash） |
| **reply 走 server 解析** | channel server 负责 regex match 用户回复并 emit `notifications/claude/channel/permission`，CLI 从不直接看用户文本——服务器是信任边界 |
| **compromised-channel 威胁模型** | 已认定可接受：被攻破的 channel 服务器本来就有 unlimited conversation-injection turns，channel 权限不会让它获得额外能力 |

### 数据流

```text
  CLI 触发权限 prompt
       │
       ├── 本地 UI prompt（终端 / IDE Bridge）
       └── 向所有 active channel servers 发 structured permission request
             │
             ▼
       channel server 把 prompt 渲染到 Telegram/Discord
             │
             ▼
       用户回复 "yes tbxkq"
             │
             ▼
       channel server 正则匹配 → emit notifications/claude/channel/permission {request_id, behavior:'allow'}
             │
             ▼
       CLI resolve 对应 requestId → claim() 赢者通吃
```

## 工具注入

每个 MCP server 连接成功后，通过 SDK 的 `listTools()` / `listPrompts()` / `listResources()` 拉取 server 能力，转成 Engine 可识别的对象：

**MCPTool**（`tools/MCPTool/MCPTool.ts`）：一个工具对象包裹 server 的单个 tool。`execute()` 内部：
1. `ensureConnectedClient()` 拿活 client
2. 可选 URL elicitation retry（server 发 `-32042` error 时走 elicit 流程）
3. `client.callTool({ name, arguments })`
4. 结果走 `truncateMcpContentIfNeeded()`（超过 `MAX_MCP_DESCRIPTION_LENGTH = 2048` 的描述截断）+ `persistToolResult()`（二进制 blob 存文件、tool_result 里只放引用）
5. `classifyMcpToolForCollapse()`（feature-gated）标记是否适合 context collapse

**ListMcpResourcesTool / ReadMcpResourceTool**：Engine 内置的资源发现和读取工具——让模型能先列出 server 有哪些 resources，再按需读取。

**McpAuthTool**：触发 OAuth 重新认证。

### 延迟加载与 ToolSearch

**MCP 工具默认不注入完整 schema**——Engine 的 system prompt 只显示 MCP 工具的名字（不带 JSON schema 和详细描述），直到模型通过 `ToolSearchTool` 显式拉取。这是 **MCP 特有的 token 优化**：OpenAPI 生成的 server 一个 tool 就可能 15-60KB 描述，10 个 server × 20 个工具 = 数 MB ≈ 数十 K token 的前置成本。

`isDeferredTool(tool)` 的判定链（`tools/ToolSearchTool/prompt.ts`）：

| 条件 | 行为 |
| :--- | :--- |
| `tool.alwaysLoad === true` | **永不 defer**——MCP server 通过 `_meta['anthropic/alwaysLoad']` 显式 opt-out |
| `tool.isMcp === true` | **总是 defer**——MCP 工具默认延迟 |
| `tool.name === TOOL_SEARCH_TOOL_NAME` | **永不 defer**——模型需要它来加载其它工具 |
| `tool.shouldDefer === true` | defer——内置工具也可以声明延迟（未来扩展用） |
| Fork subagent + `feature('FORK_SUBAGENT')` + AgentTool | **永不 defer**——Agent 工具必须 turn 1 可用，不能绕 ToolSearch round-trip |

延迟工具怎么让模型知道有哪些：
- **Gate on**（`tengu_glacier_2xr` 或 `USER_TYPE=ant`）：延迟工具名出现在 `<system-reminder>` 消息里
- **Gate off**（pre-gate 行为）：延迟工具名被打包成 `<available-deferred-tools>` 消息块 prepend 给模型

**ToolSearchTool 的 execute**：模型调 `tool_use` 带 `{ query: 'select:serverName__toolName' }` 或关键词搜索 → 在 deferred tools 列表里匹配 → 取匹配工具的完整 `prompt()` 内容（`{ name, description, JSON schema }`）→ 用 `<functions>` block 包装成 tool_result。**结果注入 `newMessages`**，Engine 下一轮把这些 schema 追加进 system prompt，之后 tool_use 就和内置工具一样可调用。

ToolSearch 本身的 tool prompt 内容动态变化——系统提示"Deferred tools appear by name in `<system-reminder>` messages"还是旧的 `<available-deferred-tools>`，由 `getToolLocationHint()` 根据 GrowthBook gate 决定。

## 工具结果截断与持久化

OpenAPI 生成的 MCP server 经常 dump 15-60KB 的 endpoint docs 进 tool description——Claude Code 做了多层防护：

| 防护层 | 位置 | 机制 |
| :--- | :--- | :--- |
| 描述截断 | `client.ts` → `MAX_MCP_DESCRIPTION_LENGTH = 2048` | 超长出错 |
| Content 大小估算 | `mcpValidation.ts` → `getContentSizeEstimate()` | 提前计算 token 成本 |
| 二进制持久化 | `mcpOutputStorage.ts` → `persistBinaryContent()` | 存文件 + tool_result 里放引用 |
| 结果持久化 | `toolResultStorage.ts` → `persistToolResult()` | 大 tool_result 存磁盘 |
| Collapse 分类 | `MCPTool/classifyForCollapse.ts` | 标记哪些 MCP tool 适合 collapse |

## SDKControlTransport：IDE Bridge 集成

`sdkControlTransport.ts` 实现了 Claude Code 自定义的 MCP transport——IDE Bridge 模式下，IDE 扩展把自己声明的 MCP server 能力通过 `sdk` transport 推给 CLI。这跟标准 `StdioClientTransport` / `SSEClientTransport` 的差异是：server 进程不由 CLI 起，而是 IDE 已有进程的 RPC 接入。

`InProcessTransport.ts` 是另一个轻量 transport——同进程内 MCP server/client 共享内存通信，用于 SDK 集成场景。

## Claude.ai Proxy Server

`claudeai.ts` 管理 `claude.ai` scope 的 server——从 claude.ai 账号同步 MCP server 配置，走专有 `claudeai-proxy` transport，server 名统一前缀 `claude.ai `。

## Official Registry

`officialRegistry.ts` 维护官方 MCP server 目录——/mcp install 和发现功能的数据来源，从 Anthropic 官方端点拉取。

## 连接生命周期事件

| 阶段 | 事件 | 失败处理 |
| :--- | :--- | :--- |
| Config load | `tengu_mcp_config_loaded` | - |
| Connect | `tengu_mcp_server_connected` | - |
| Auth 失败 | `tengu_mcp_server_needs_auth` → cache | 15 min TTL 内不重跑 OAuth |
| OAuth flow | `tengu_mcp_oauth_flow_error`（reason: cancelled/timeout/port_unavailable/...） | 具体 reason 上报 analytics |
| OAuth refresh | `tengu_mcp_oauth_refresh_failure`（reason: invalid_grant/transient_retries_exhausted/...） | invalid_grant → token invalidation |
| Session expired | `McpSessionExpiredError` → `ensureConnectedClient` 重试 | 最多重试 1 次 |

## Links

- [Engine](/docs/CS/Framework/ClaudeCodeSnapshot/Engine.md)
- [Tool_System](/docs/CS/Framework/ClaudeCodeSnapshot/Tool_System.md)
- [Permission_System](/docs/CS/Framework/ClaudeCodeSnapshot/Permission_System.md)
- [Bridge](/docs/CS/Framework/ClaudeCodeSnapshot/Bridge.md)
- [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)

## References

- [Model Context Protocol Specification](https://modelcontextprotocol.io/)
- [MCP SDK TypeScript](https://github.com/modelcontextprotocol/typescript-sdk)
- [OAuth 2.1](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)
- [Cross-App Access (XAA)](https://modelcontextprotocol.io/specification/2025-03-26/server/authentication)
