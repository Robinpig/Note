## Introduction

OpenAI Codex 是一个 AI 编程代理（AI Coding Agent），目标不是帮你补全代码，而是直接参与并完成整个开发任务——写代码、修 Bug、跑测试、提 Pull Request。它有多种形态：本地 CLI、IDE 扩展（VS Code / Cursor / Windsurf）、桌面应用（`codex app`）与云端 Codex Web，但**它们共享同一个 Rust 实现的内核**——协议不变，前端可以任意增加。

Harness 的通用概念（三层边界 Host/Harness/Model、Thread/Turn/Step/Item 四级粒度、四层安全、业务系统接入要点）已提炼到 [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) 笔记的「工程实例：Codex」一节。本篇是 Codex 的**总入口**：安装、仓库结构、专题页导览；架构地图直接写在下面的 `## Architecture` 一节，源码级实现细节在 `Codex/` 子目录的各分册。

开源仓库不含模型权重，只公开 CLI、核心运行时、app-server、SDK 等集成面。

## Installation

```shell
# 官方安装脚本（默认从 releases.openai.com/codex 下载，失败回退 GitHub Releases）
curl -fsSL https://chatgpt.com/codex/install.sh | sh

# 包管理器
npm install -g @openai/codex
brew install --cask codex
```

- 推荐 **Sign in with ChatGPT** 登录（Plus / Pro / Business / Edu / Enterprise 套餐内含额度）；API key 需要额外配置
- 认证凭据落在 `~/.codex/`（`CODEX_HOME`）下，默认 `auth.json`，也可配置系统 keyring 后端
- 强制走 GitHub Releases：`CODEX_INSTALLER_USE_RELEASES_OPENAI_COM=false curl -fsSL https://chatgpt.com/codex/install.sh | sh`

## Architecture

理解这个仓库的入口不是某一个 `main.rs`，而是两张地图：**crate 分工图**（哪个 crate 负责什么）与 **Session-Turn-Item 数据模型**（一次任务在协议层由哪些对象构成）。一次任务的主链路一句话：**`start_or_steer` 接单 → `run_turn` 反复采样 → `ToolCallRuntime` 并发执行工具 → 审批按需挂起（fail closed）→ Item 事件流推给 UI → Rollout 落盘可恢复**。

### Repository Layout

```
codex/
├── codex-cli/          # Node.js 包装层（npm 分发入口）
├── codex-rs/           # Rust 工作区（Harness 主体，111 个 crate）
└── sdk/                # Python / TypeScript SDK
```

分发形态有三条互不依赖的安装路径（curl 安装脚本 / npm / Homebrew），加上 IDE 扩展、桌面应用（`codex app`）与云端 Codex Web——**它们共享同一个 Rust 内核**，差异只在 Host 层，协议不变。

### Crate Map

`codex-rs/` 下的 crate 按职责可以分成十一组。记住分组比记住单个 crate 名字更重要——新增能力几乎总是以「新组」而非「改旧 crate」的形式出现：

| 分组 | 代表 crate | 职责 |
| :--- | :--- | :--- |
| 内核 | `core`、`core-api`、`protocol`、`config`、`state` | 会话、Turn、Agent loop、工具、协议类型、配置解析 |
| 执行 | `exec`、`exec-server`、`shell-command`、`apply-patch`、`process-hardening` | 非交互模式、执行服务（可代理到远端）、补丁应用 |
| 沙箱 | `sandboxing`、`linux-sandbox`、`bwrap`、`windows-sandbox-rs`、`windows-sandbox-service`、`mxc-sandbox`、`network-proxy` | 三平台沙箱后端与网络策略执行 |
| 工具 | `tools`、`codex-mcp`、`rmcp-client`、`file-search` | 工具名与定义、MCP 客户端、文件检索 |
| 控制面 | `app-server`、`app-server-protocol`、`app-server-client`、`app-server-daemon`、`app-server-transport`、`uds`、`stdio-to-uds` | JSON-RPC 服务、协议定义、守护进程与传输 |
| Agent 协作 | `agent-graph-store`、`agent-identity`、`agent-message-board-client`、`agent-roles` | 多 Agent 的角色、消息板、图存储与身份 |
| 扩展 | `plugin`、`core-plugins`、`core-plugin-common`、`skills`、`hooks`、`connectors`、`ext` | 插件清单、Skill 加载、Hooks、连接器 |
| 记忆 | `memories`（read / write 两个子 crate）、`history` | 跨会话记忆的读写两侧与历史条目类型（含 `RolloutItem`） |
| 持久化 | `rollout`、`thread-store`、`attachment-store` | 会话文件的落盘与发现、Thread 存储、附件 |
| 云与远程 | `cloud-tasks`、`cloud-client`、`cloud-config`、`code-mode`、`code-mode-host`、`code-mode-protocol`、`code-mode-runtime`、`realtime-webrtc`、`voice-host` | 云端任务、Code Mode 远程会话、实时语音 |
| 界面与可观测 | `tui`、`cli`、`arg0`、`otel`、`analytics`、`diagnostics` | 终端 UI、入口包装、遥测与诊断 |

注意三个容易混淆的点：

- **`core` 既是 crate 又是模块森林**：`core/src/session/`、`core/src/tools/`、`core/src/agent/` 等目录本身就是最大的源码体量所在，独立 crate 往往只是把其中的某类能力抽出来共享（如 `protocol` 抽出协议类型、`config` 抽出配置层）。
- **`tools/` crate 与 `core/src/tools/` 模块并存**：前者拥有 `ToolName` 这类跨 crate 共享的工具标识，后者是路由器与并发执行的具体实现。
- **`RolloutItem` 定义在 `history` crate 而非 `rollout`**：`rollout` 负责会话文件的落盘、压缩与发现，并 `pub use codex_history::CompactedItem` 等类型——类型定义与持久层不在一个 crate。

### Session, Turn, Item

协议层的数据模型散落在 `protocol` crate（`SessionSource`、`ResponseItem`、`TurnContextItem` 一族）与 `app-server-protocol`（v1/v2 两套 JSON-RPC 消息）里。四粒度的职责划分：

| 粒度 | 协议对象 | 持久化落点 |
| :--- | :--- | :--- |
| Thread | `SessionSource` 标注来源（`Cli` / `VSCode` / `Exec` / `Mcp` / `Internal` / `SubAgent` / `Custom` / `Unknown`） | `thread-store` + Rollout 文件 |
| Turn | `TurnContextItem` | Rollout 文件内一条 Turn 记录 |
| Step | `StepContext`（一次采样前的不可变设置快照） | 不单独持久化，随 Item 事件重建 |
| Item | `ResponseItem`（一次输入、一条消息、一次工具结果） | Rollout JSONL 的 `RolloutLine` |

`SessionSource` 的 `VSCode` 带 `#[default]`，未标注来源时走它；`SubAgent` 再带一个 `SubAgentSource` 区分派生上下文。

**UI 订阅的是 Item 事件流，而不是自己保存一份状态**——这是同一个内核能驱动 CLI、TUI、IDE 与 app-server 的前提，细节见 [Turn](/docs/CS/AI/LLM/Agent/Product/Codex/Turn.md)。

### Core Symbols

读源码前先记八个符号，它们分别对应「一个任务怎么跑起来」这条链上的关键节点：

| 符号 | 回答的问题 |
| :--- | :--- |
| `run_turn` | 采样主循环长什么样 |
| `StepContext` | 决策与执行如何看到同一套设置 |
| `ToolRouter` | 模型可见名如何映射到真实执行器 |
| `ToolCallRuntime` | 并发执行与取消如何被闸门控制 |
| `request_command_approval` | 人工审批如何卡住真实执行 |
| `CancellationToken` | 停止信号如何沿调用链传播 |
| `RolloutItem` | 恢复与审计的事实从哪来 |
| `app-server` | 外部如何驱动这个内核 |

主循环的入口签名（`codex-rs/core/src/session/turn.rs`）：

```rust
pub(crate) async fn run_turn(
    sess: Arc<Session>,
    turn_context: Arc<TurnContext>,
    mut input: Vec<TurnInput>,
    mcp_startup_requirements: &mut McpStartupRequirements,
    prewarmed_client_session: Option<ModelClientSession>,
    cancellation_token: CancellationToken,
) -> CodexResult<Option<String>> {
    let auto_compaction_enabled = sess
        .services
        .thread_extension_data
        .get::<AutoCompactionDisabled>()
        .is_none();
```

`StepContext` 是请求级状态，一次采样请求前冻结一份设置快照。结构体开头连续字段如下（`codex-rs/core/src/session/step_context.rs`）：

```rust
/// Request-scoped state that may change between model sampling requests.
pub(crate) struct StepContext {
    pub(crate) turn: Arc<TurnContext>,
    /// Preempts this request and yields its code-mode observations when user input arrives.
    pub(crate) preempt: Option<CancellationToken>,
    /// Realtime call activity and instructions captured for this sampling request.
    pub(crate) realtime: RealtimeConversationSnapshot,
    /// One immutable settings version captured before request preparation.
    pub(crate) settings: Arc<ResolvedStepSettings>,
    /// Frozen turn preferences resolved against this step's captured model.
    pub(crate) token_budget: Option<TokenBudgetConfig>,
```

同一结构体的后半段把这一步的工具计划与 MCP 连接也一起冻结：

```rust
    /// The exact MCP connections, configuration, and catalog captured for this step.
    pub(crate) mcp: Arc<McpBinding>,
    /// The finalized tool plan advertised and executed for this exact sampling request.
    pub(crate) tool_router: Arc<ToolRouter>,
    /// The canonical AGENTS.md value observed with this environment snapshot.
    pub(crate) loaded_agents_md: Option<Arc<LoadedAgentsMd>>,
}
```

`ToolCallRuntime` 用一把 `RwLock<()>` 单元锁做并发闸门（`codex-rs/core/src/tools/parallel.rs`）：

```rust
#[derive(Clone)]
pub(crate) struct ToolCallRuntime {
    session: Arc<Session>,
    // Tool calls may run later, so retain the step whose tool list advertised them.
    step_context: Arc<StepContext>,
    tracker: SharedTurnDiffTracker,
    parallel_execution: Arc<RwLock<()>>,
}
```

人工审批在发出请求前先登记 oneshot 发送端（`codex-rs/core/src/session/mod.rs`）：

```rust
    pub async fn request_command_approval(
        &self,
        turn_context: &TurnContext,
        kind: ExecApprovalKind,
        model_context: ModelInvocationContext,
        call_id: String,
        approval_id: Option<String>,
        environment_id: Option<String>,
        command: Vec<String>,
        cwd: PathUri,
        reason: Option<String>,
        network_approval_context: Option<NetworkApprovalContext>,
        proposed_execpolicy_amendment: Option<ExecPolicyAmendment>,
        additional_permissions: Option<AdditionalPermissionProfile>,
        available_decisions: Option<Vec<ReviewDecision>>,
        plugin_attribution_override: Option<PluginCommandAttribution>,
    ) -> ReviewDecision {
        let _elicitation = self.services.elicitations.register();
```

```rust
        // Add the tx_approve callback to the map before sending the request.
        let (tx_approve, rx_approve) = oneshot::channel();
```

审计事实的枚举定义在 `codex-rs/history/src/lib.rs`，注意它同时承载跨 Agent 通信、压缩、Token 账本与实时呈现等类型：

```rust
/// Persisted rollout item used by core history and rollout storage.
#[derive(Debug, Clone)]
pub enum RolloutItem {
    SessionMeta(SessionMetaLine),
    ResponseItem(ResponseItemEnvelope),
    InterAgentCommunication(InterAgentCommunication),
    InterAgentCommunicationMetadata {
        trigger_turn: bool,
    },
    Compacted(CompactedItem),
    TurnContext(TurnContextItem),
    TokenUsageRecord(TokenUsageRecord),
    WorldState(WorldStateItem),
    SecurityRiskScore(SecurityRiskScore),
    RetainedContext(RetainedContextEvent),
    EventMsg(EventMsg),
    /// Sparse, model-invisible facts used to reconstruct realtime presentation.
    RealtimeItem(RealtimeItem),
}
```

### Source Reading Path

按「先协议、再循环、再边界」的顺序读，比按目录字母序读高效得多：

```
app-server-protocol/src/protocol/v2
  ↓ 先建立消息与事件的词汇表（initialize / thread / turn / item 各族）
core/src/session/turn_input.rs::start_or_steer
  ↓ 输入如何启动或转向一个 Turn
core/src/session/turn.rs::run_turn
  ↓ 主循环如何反复采样、何时继续、何时收口
core/src/tools/router.rs + parallel.rs + spec_plan.rs
  ↓ 工具计划、路由与并发闸门
core/src/session/mod.rs::request_command_approval
  ↓ 人工审批如何异步等待并 fail closed
sandboxing/src/lib.rs + linux-sandbox/src/lib.rs
  ↓ 沙箱策略如何落到具体平台机制
rollout/src/lib.rs
  ↓ 会话如何落盘、如何恢复
```

主循环周边已长出压缩前置、hooks 落账、MCP 启动需求等新阶段，见 [Turn](/docs/CS/AI/LLM/Agent/Product/Codex/Turn.md)。

## How to Read the Subsystem Notes

专题页按「**主循环 → 边界 → 控制面 → 扩展 → 协作**」组织。第一次接触建议从 [Turn](/docs/CS/AI/LLM/Agent/Product/Codex/Turn.md) 入手——它是所有其他页面的汇流点；只关心安全就看 [Sandbox](/docs/CS/AI/LLM/Agent/Product/Codex/Sandbox.md) 与 [Approval](/docs/CS/AI/LLM/Agent/Product/Codex/Approval.md) 两页。

**结构与主循环**。上面的 `## Architecture` 是地图页：crate 十一组分工、Session/Turn/Item 的协议落点、八个必记符号与一条源码阅读路径。[Turn](/docs/CS/AI/LLM/Agent/Product/Codex/Turn.md) 走完一个 Turn 的五问——输入怎么进来（`start_or_steer` 三模式）、循环怎么转（`run_turn` 与 `needs_follow_up`）、事件怎么出去（UI 订阅事实流而非自存状态）、中途怎么改（注入 / 挂起 / 取消传播）、结果怎么留（Rollout JSONL 与恢复语义）。这一页还覆盖 2026 年新长出的循环周边机制：**采样前主动压缩**（新输入落账前预估阈值）、**hooks 落账**（异步 hook 结果在下轮开始前清账）、**MCP 启动需求跨重启保留**。

**两条边界**。[Tools](/docs/CS/AI/LLM/Agent/Product/Codex/Tools.md) 讲工具系统：`ToolRouter` 的双表映射、`ToolCallRuntime` 用一把 `RwLock<()>` 单元锁做并发闸门（并行工具读锁、独占工具写锁）、四层调用形态、`executed_tool_calls` 调用记录与网络审批上下文。[Approval](/docs/CS/AI/LLM/Agent/Product/Codex/Approval.md) 讲人的层：`request_command_approval` 的 oneshot 异步等待与 `unwrap_or(Abort)` 的 fail closed、命令与补丁双通道、`ReviewDecision` 的会话级放行与规则修正案、`AskForApproval` 四态（注意 `untrusted` 已从用户配置移除、`on-failure` 是 `on-request` 的别名）、`Granular` 五类开关、可路由给子 agent 的 `auto_review` 与目录信任级 `TrustLevel`。[Sandbox](/docs/CS/AI/LLM/Agent/Product/Codex/Sandbox.md) 讲系统的层：三模式（默认 `read-only`）、三平台后端（Seatbelt / seccomp+bubblewrap / 受限令牌）、网络策略（托管 MITM CA、按 host 的审批修正案）与违规记录。

**控制面**。[AppServer](/docs/CS/AI/LLM/Agent/Product/Codex/AppServer.md) 讲外部怎么驱动内核：v1/v2 双轨协议与代码生成（TS 类型与协议同源）、生命周期（initialize → thread → turn → item 事件）、三种部署（进程内 / 守护进程 / 客户端库）、配置热刷新与 RPC 准入闸门，以及 `codex exec` / SDK / app-server 三条接入路径的取舍。

**扩展与协作**。[Extensions](/docs/CS/AI/LLM/Agent/Product/Codex/Extensions.md) 覆盖五套扩展机制：MCP（客户端到工具暴露的全链）、Skills（目录 token 预算默认 2%、超限静默省略）、Plugins（清单可带 skills/MCP/apps/hooks 与市场元数据）、Hooks（三态结果与跨 Turn 异步语义）、Connectors。[MultiAgent](/docs/CS/AI/LLM/Agent/Product/Codex/MultiAgent.md) 覆盖多 Agent V2（角色指令按会话来源分流、三档触发模式、权限不天然继承）、Memories 两阶段固化（读/写两侧、14 天扩展保留）、Code Mode 远程会话与 Cloud Tasks 云端任务。

## Common Issues

| 问题 | 回答 |
| :--- | :--- | :--- |
| 这是不是 ReAct？ | 不是。ReAct 是模式，Harness 是完整生产运行时 |
| 会改变模型能力吗？ | 不改权重，但影响表现（尤其长任务的上下文正确性与恢复能力） |
| 开源仓库含模型吗？ | 不含，只有 CLI、运行时、app-server、SDK |
| 核心入口在哪？ | 理解运行看 `run_turn`，理解控制看 app-server，理解安全看 `ToolRouter` + `request_command_approval` |
| 和 Claude Code 比沙箱谁更保守？ | Codex 默认 `read-only` + 审批 fail closed；Claude Code 沙箱默认关闭。对照见 [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md) |
| 子 Agent 会继承父会话权限吗？ | 不。独立会话、独立 `child_config`，见 [MultiAgent](/docs/CS/AI/LLM/Agent/Product/Codex/MultiAgent.md) |
| skill 装多了会怎样？ | description 每轮都进上下文；可用目录默认按上下文 2% 设预算，超限静默省略，见 [Extensions](/docs/CS/AI/LLM/Agent/Product/Codex/Extensions.md) |

## Links

- [Turn](/docs/CS/AI/LLM/Agent/Product/Codex/Turn.md) / [Tools](/docs/CS/AI/LLM/Agent/Product/Codex/Tools.md) / [Approval](/docs/CS/AI/LLM/Agent/Product/Codex/Approval.md)
- [Sandbox](/docs/CS/AI/LLM/Agent/Product/Codex/Sandbox.md) / [AppServer](/docs/CS/AI/LLM/Agent/Product/Codex/AppServer.md) / [Extensions](/docs/CS/AI/LLM/Agent/Product/Codex/Extensions.md) / [MultiAgent](/docs/CS/AI/LLM/Agent/Product/Codex/MultiAgent.md)
- [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) — 通用 Harness 概念，含「工程实例：Codex」一节
- [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) — Agent 四构成（Loop/Tools/Memory/Harness）
- [ClaudeCode](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/ClaudeCode.md) / [OpenCode](/docs/CS/AI/LLM/Agent/Product/OpenCode/OpenCode.md) / [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md) / [DSH](/docs/CS/AI/LLM/Agent/Product/DSH/DSH.md) — 同层产品对照
- [MCP](/docs/CS/AI/LLM/Protocol/MCP.md) / [Skill](/docs/CS/AI/LLM/Agent/Theory/Skill.md) / [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md) / [Compaction](/docs/CS/AI/LLM/Agent/Theory/Compaction.md)

## References

- [openai/codex](https://github.com/openai/codex)
- [Codex Documentation](https://developers.openai.com/codex)
- [万字长文 | 深度解读 Codex Harness 源码](https://mp.weixin.qq.com/s/xa2xrK-LyM5Ktow2hq1vWQ)
