## Introduction

> 版本基线：v2026.12.20（commit `23b5b23`）。路径相对 `E:/Projects/openclaw-2026.12.20`。

OpenClaw 的对外互操作有**两个方向、四张脸**：

| 方向 | 协议 | OpenClaw 的角色 | 谁在驱动 |
| :--- | :--- | :--- | :--- |
| 被驱动（inbound） | ACP | **server（bridge）** | IDE / 编辑器（Zed、Cursor 等） |
| 驱动别人（outbound） | ACP | **client（harness）** | OpenClaw 自己，去拉起 Claude Code / Codex |
| 被驱动（inbound） | MCP | **server**（tools / channel 两种 surface） | 外部 MCP client（含 IDE、其他 agent） |
| 驱动别人（outbound） | MCP | **client** | `src/agents` 里的 MCP 运行时，连外部 MCP server |

旧版这一页只写了 ACP，把 MCP 留给「工具级互补」一句话——**实际上 core 里 MCP 的份量不比 ACP 轻**：`src/mcp/` 27 个 `.ts`（12 个非测试）全在服务侧，而客户端运行时在 `src/agents`（123 个带 `mcp` 的文件）与 `src/gateway`（37 个）。所以这一册按「协议面」重写：先讲两个协议各自管什么层，再讲四条实现路径，最后讲它们之间那条**互斥线**。

<div style="text-align: center;">

![](./img/openclaw-integrations.svg)

</div>

<p style="text-align: center;">图 1. Integrations 全景：上层是 ACP 的 bridge / harness 双角色与协议面四分，下层是 MCP 的两种 surface 与消费侧，右侧是审批八桶、重放账本与三条硬防线，底部是那条「bridge 与 per-session mcpServers 互斥」的边界。</p>

## Two Protocols, Two Different Layers

| 维度 | MCP | ACP |
| :--- | :--- | :--- |
| 抽象层级 | **tool 级**：`tools/list` / `tools/call` | **session / turn 级**：`initialize` / `newSession` / `loadSession` / `prompt` / `cancel` / `resumeSession` / `closeSession` / `setSessionMode` |
| 解决的问题 | 把「能力」暴露成可调用单元 | 把「一次对话」托管给另一端 |
| Transport | stdio / SSE / Streamable HTTP | ndjson JSON-RPC over stdio；Gateway 侧转 WS |
| 会话是否由它拥有 | 否（无会话概念，只有调用） | 是（session 的创建、恢复、关闭都在协议内） |

一句话记住差别：**MCP 给你工具，ACP 给你一个 agent**。所以两者不是替代关系，也不能互相模拟——用 MCP 假装会话，会丢掉 turn 边界与中断语义；用 ACP 去暴露单个工具，得先造一个会话，成本完全不成比例。

## ACP: One Directory, Two Roles

`src/acp/` 共 **184 个 `.ts`（94 个非测试）**，其中 `control-plane/` 61（27 非测试）、`runtime/` 52（33 非测试），其余是根级 translator 家族：

| 文件 | 大小 | 职责 |
| :--- | :--- | :--- |
| `translator.prompt-stream.ts` | 45 KB | prompt 流的核心翻译（最大的一块） |
| `translator.ts` | 21 KB | 总装 |
| `event-ledger.worker.ts` | 18 KB | 重放账本（worker 上跑） |
| `server.ts` / `client.ts` | 17 / 16 KB | bridge 与 harness 两侧 |
| `translator.agent-events.ts` | 16 KB | Gateway 事件 → ACP `tool_call` / `session/request_permission` |
| `translator.replay.ts` / `translator.session-updates.ts` / `translator.disconnects.ts` | 9 / 8 / 8 KB | 重放、更新、断连 |

**同一个 `src/acp/` 承载两种角色**，靠不同入口区分：`openclaw acp` 起 bridge（被别人驱动），`runtime: "acp"` 起 harness（去驱动别人，backend 由 `acpx` 插件在 runtime registry 注册）。

### Bridge Side: Four Protocol Surfaces

11 个 ACP 方法没有写成一个巨大 switch，而是拆给四个协作类：

| 块 | 管什么 | 落到 Gateway 哪 |
| :--- | :--- | :--- |
| session 生命周期 | `newSession` / `loadSession` / `resumeSession` / `closeSession` / `setSessionMode` | session store |
| prompt stream | `prompt` / `cancel` | Gateway `chat.send` / `chat.abort` |
| agent events | 工具调用与审批 | ACP `tool_call` / `session/request_permission` |
| session updates | 增量把变化推给客户端 | 客户端 emit + ledger **双写** |

拆开的直接好处是四块可以各自测：prompt stream 的正确性靠对 `chat.send` 的调用序列断言，agent events 靠事件映射表断言，不需要起一个真 IDE。

### Three Engineering Details to Remember

1. **启动防死锁**：`serveAcpGateway` 先把 stdin 缓存进 `MAX_STARTUP_ACP_BUFFER_BYTES = 1 MiB`，等 Gateway hello 再放行。不这么做，客户端在握手前发来的第一批 `session/update` 会被静默丢掉，表现为「IDE 里工具调用永远不出现」。
2. **`session/new` 保序**：SDK 只在 handler 返回后才序列化响应，所以 `loadSession` / `resumeSession` 期间产生的 `session/update` 要先经一层独立 TransformStream 排队（**上限 256 条 / 会话**），等 response 落地再放行。上限的存在是防「resume 卡住 → 更新无限堆积 → 内存爆」。
3. **两条硬防线**：session 创建限流 **120 req / 10s**；`MAX_PROMPT_BYTES = 2 MiB`，且**逐 block 累加 UTF-8 字节**而不是事后测拼接字符串长度（对应 CWE-400 / GHSA-cxpw-2g23-2vgw）。事后测长度会给攻击者留一个「先撑爆内存再被拒」的窗口。

两个字节闸分别住在各自的职责文件里，名字也说明了它们守的是不同阶段：

```ts
// src/acp/server.ts
const MAX_STARTUP_ACP_BUFFER_BYTES = 1024 * 1024;

// src/acp/translator.prompt-input.ts
const MAX_PROMPT_BYTES = 2 * 1024 * 1024;
```

**1 MiB 守握手、2 MiB 守单次请求**。启动缓冲只需要装下「hello 之前客户端抢发的那几帧 session/update」，1 MiB 已远超实际；而 prompt 上限要装下一轮对话里所有 block（图、文件片段、长文本），所以给到 2 MiB——但仍是一个**可以被逐 block 累加提前打断**的硬上限，而不是等拼完再量。

### Presentation-Layer Config ids

ACP 客户端看到的那些「旋钮」是固定 id，不是自由字段：`thought_level`、`fast_mode`、`verbose_level`、`trace_level`、`reasoning_level`、`response_usage`、`elevated_level`、`timeout` / `timeout_seconds`。它们由 `translator.presentation.ts` 统一声明——**新增一个旋钮要改这里，而不是在各处硬编码字符串**。

### Tool Approval for External Agents: Eight Buckets

外部 ACP agent 请求执行工具时，OpenClaw 要决定批不批。判据是**八桶风险分类**：`readonly_scoped` / `readonly_search` / `mutating` / `exec_capable` / `control_plane` / `interactive` / `other` / `unknown`，**只有前两桶自动批准**。

三处反直觉设计：

- **反伪造身份**：`_meta.toolName`、title 前缀、`rawInput.tool` **三源必须一致**，任一不一致直接归 `unknown` 拒批。协议里的 `toolCall.kind` 被明确当作**不可信元数据**——它由对端填写，不能作为授权依据。
- **cwd 作用域**：`read` 只有在路径**全部落在 cwd 内**时才算 `readonly_scoped`；`file:` URL 逃逸与 `~` 展开都被显式处理。一个 `read ../../.ssh/id_rsa` 不能因为工具名叫 read 就放行。
- **非 TTY 自动拒绝**：stdin 交互 30 秒超时默认拒，防 CI 环境静默批准。

ACP 侧只是把待批**投影**给客户端，权威仍在 [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md) 的 Gateway approval store；断线重连会重放未决审批，不会因为断了就默默批准。

### The Replay Ledger: Why Not transcript

`loadSession` 要把历史重放给客户端，但**不能直接抽 per-agent transcript**：transcript 是给模型看的，条目形态与 ACP 事件不同，而且裁剪/压缩会破坏可重放性。所以 ACP 有自己的一张双表账本：`acp_replay_sessions` + `acp_replay_events`（共享 state DB）。

| 项 | 值 / 做法 |
| :--- | :--- |
| 每 row 固定开销 | 32 字节（记账用，不是数据） |
| 字节计量 | **列级分别测 UTF-8**，防孤立代理项跨列拼成合法字符导致少算 |
| 预算检查 | 每 session 维护运行字节聚合，O(events) → O(sessions) |
| 三档预算 | 200 sessions / 5,000 events / 16 MiB |
| trim 策略 | 按事件批 64、最老更新优先，三级递进 |
| 降级 | 账本被判不完整 → 回退到 Gateway transcript 抽取回放块 |

`ACP sessionId ↔ Gateway sessionKey` 的映射是**唯一单点**，默认 fallback 形如 `acp-bridge:<uuid>`——合成且可弃，不写进长期账本。

## MCP: Core Only Serves

`src/mcp/` 28 个文件，全部是「把 OpenClaw 的东西暴露出去」：

| 文件 | 大小 | Surface |
| :--- | :--- | :--- |
| `channel-bridge.ts` | 20 KB | 把 channel 会话桥成 MCP 资源 / 工具 |
| `channel-server.ts` | 10 KB | channel surface 的 server 侧 |
| `tools-stdio-server.ts` + `openclaw-tools-serve.ts` | 7 + 6 KB | tools surface 的 stdio server |
| `plugin-tools-serve.ts` | 4 KB | 只暴露插件工具的子集 |
| `codex-supervision-tools-serve.ts` | 4 KB | 给 Codex 监管场景的工具集 |
| `loopback-stdio-bridge.ts` | 3 KB | 本机回环桥，供同机 client 直连 |

也就是说，`openclaw mcp serve` 有两种 surface：**tools**（暴露工具）与 **channel**（暴露对话）。这个区分对应上面那句「MCP 给你工具，ACP 给你一个 agent」——channel surface 是把 session 硬塞进 MCP 的形态，所以它只能做「资源 + 有限的工具调用」，做不到 ACP 那种 turn 级控制。

**消费外部 MCP server 的能力不在 `src/mcp`**：MCP 客户端运行时在 `src/agents`（123 个 `mcp` 相关文件，含 `agent-bundle-mcp-manager` 等），生命周期挂在 Gateway 的 `disposeMcpRuntimes` / `retireSessionMcpRuntime` 上（见 [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md) 的 reload policy：`mcp` 与 `mcp.apps` 变更分别触发 `disposeMcpRuntimes` 与 restart）。

## The Mutual Exclusion Line

**ACP bridge 与 per-session `mcpServers` 互斥**：一旦走 ACP bridge，session 级 `mcpServers` 配置**一律被拒**。原因是两个协议都想拥有工具目录——ACP 客户端会带自己的工具集，per-session MCP 也要注入工具，两边同时生效会让工具名冲突无解。

要让外部 MCP client 直连 channel，走 `openclaw mcp serve`；要在 ACP 里给 agent 加工具，走 Gateway 侧的工具注册（见 [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md) 的 register 契约）。**两条路不允许叠加**。

## Architecture Guards

有一条架构守卫测试逐个源文件断言：ACP 路径**不得出现 Discord 专用 legacy thread binding**——ACP 一律走通用 session binding service。这类守卫的价值在于「新写代码时不知道有这条规矩」：它不测行为，测的是 import 与符号，所以能在 PR 阶段拦住复制粘贴。

## Corrections

本轮（2026-12-25）按 v2026.12.20 回核：

| 旧口径 | v2026.12.20 实际 |
| :--- | :--- |
| 本页只讲 ACP，MCP 一句带过 | MCP 在 core 里有两套 surface（`src/mcp` 27 个 `.ts`，12 非测试）+ 客户端运行时（agents 123 / gateway 37），份量不比 ACP 轻 |
| 「ACP 与 MCP 互补」——层级不同但没量化 | 量化成四张脸：ACP bridge / ACP harness / MCP server（tools · channel）/ MCP client |
| ACP 只写 bridge 侧细节 | harness 侧（`client.ts` 16 KB + `runtime/` 52 文件）同样是 main path，`runtime: "acp"` 是 SubAgent 的派发变体 |
| 未提展示层配置 id | 8 个固定 id（`thought_level` / `fast_mode` / …）由 `translator.presentation.ts` 声明 |
| `src/mcp/` 28 个文件 | **27 个 `.ts`**（12 个非测试） |
| `src/acp/` 184 个文件 | 184 是**全部 `.ts`**，非测试 94；`control-plane` 27、`runtime` 33 才是实现规模 |
| 只给上限数值 | 补两个字节闸的文件归属（`server.ts` / `translator.prompt-input.ts`）与「守握手 vs 守单请求」的分工 |

## 读这一册要记住的三件事

1. **MCP 给你工具，ACP 给你一个 agent。** 前者是 `tools/list` / `tools/call` 的调用面，后者拥有 session 的创建、恢复、关闭与 turn 边界；互相模拟都不划算。
2. **一条互斥线不能叠加。** 走 ACP bridge 后，per-session `mcpServers` 一律被拒——两个协议都想拥有工具目录，同时生效会让工具名冲突无解。
3. **不可信元数据不能当授权依据。** `toolCall.kind` 由对端填写，所以判批靠「`_meta.toolName` / title 前缀 / `rawInput.tool` 三源一致 + cwd 作用域」，任一不符归 `unknown` 拒批。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) / [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md)
- [SubAgent](/docs/CS/AI/LLM/Agent/Product/OpenClaw/SubAgent.md) / [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md) / [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md)
- [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)

## Source Map

| 文件 | 内容 |
| :--- | :--- |
| `src/acp/translator.prompt-stream.ts`（45 KB） | prompt 流的核心翻译 |
| `src/acp/translator.ts`（21 KB）/ `translator.agent-events.ts`（16 KB）/ `translator.replay.ts`（9 KB）/ `translator.presentation.ts` | 总装、事件映射、重放与展示层 8 个固定配置 id |
| `src/acp/server.ts`（17 KB） | `MAX_STARTUP_ACP_BUFFER_BYTES = 1024 * 1024` 与 `serveAcpGateway` 的握手前缓冲 |
| `src/acp/translator.prompt-input.ts` | `MAX_PROMPT_BYTES = 2 * 1024 * 1024` 与逐 block 累加校验 |
| `src/acp/client.ts`（16 KB）+ `src/acp/runtime/`（33 个非测试文件） | harness 侧，`runtime: "acp"` 的执行面 |
| `src/acp/event-ledger.worker.ts`（18 KB） | `acp_replay_sessions` / `acp_replay_events` 双表账本，200 sessions / 5,000 events / 16 MiB 三档预算 |
| `src/acp/control-plane/`（27 个非测试文件） | bridge 侧四块协作类的落点 |
| `src/mcp/`（12 个非测试文件） | `channel-bridge.ts`（20 KB）、`channel-server.ts`、`tools-stdio-server.ts`、`plugin-tools-serve.ts`、`loopback-stdio-bridge.ts` |
| `src/agents`（123 个带 `mcp` 的文件）/ `src/gateway`（37 个） | MCP 客户端运行时与 `disposeMcpRuntimes` / `retireSessionMcpRuntime` |

## References

- [Agent Client Protocol 官方站（ACP 的方法与事件面）](https://agentclientprotocol.com/)
- [Model Context Protocol（MCP 的 tools/resources 与传输层）](https://modelcontextprotocol.io/)
- [JSON-RPC 2.0 Specification（两种协议共用的消息信封）](https://www.jsonrpc.org/specification)
- [OpenClaw 官方文档：集成与 ACP](https://github.com/openclaw/openclaw/tree/v2026.12.20/docs/acp)
