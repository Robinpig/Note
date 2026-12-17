## Introduction

Agent Swarm 是 Claude Code 的多 agent 协作层——它让主 agent 在需要时派生工作 agent（subagent），多个 agent 可以在不同 backend 里并行运行、通过 mailbox 交换消息、由 coordinator 管理生命周期。这套机制与其它 agent 框架（LangGraph Crew、AutoGen）的差异在于：**执行 backend 可选（tmux / iTerm2 / InProcess / Pane）、权限桥接在 leader 侧、ToolUseContext 可以选择共享 FileStateCache**。

## 派生与执行的三种模式

主 agent 派生子 agent 走 `AgentTool`，内部三个分支：

**Prompt agent**（`AgentTool/prompt.ts`）：最轻型，把子 agent prompt 追加到主 agent 的 system prompt 里，仍然是同一个 API session。适合子任务描述而非独立执行。

**Fork agent**（`AgentTool/forkSubagent.ts`）：真正派生——新的 `QueryEngine` 实例、独立 messages 数组、可选共享或 clone `FileStateCache`。`createSubagentContext()` 负责 clone `ToolUseContext`，把 `setAppState` 替换成 no-op（避免子 agent 直接污染父 AppStore），但 `setAppStateForTasks` 仍然指向根 store（子 agent 的 background task 注册/清理需要跨会话）。

**InProcess agent**（`utils/swarm/inProcessRunner.ts` + `utils/swarm/backends/InProcessBackend.ts`）：在同一个进程里并发运行，不启新 QueryEngine，而是给每个 agent 一个独立的 message slice 和权限上下文。性能最好，backend 默认选择。

## Team Backend 四种实现

`utils/swarm/backends/` 下四种 backend 决定了 agent 进程跑在哪里：

| Backend | 文件 | 机制 | 适用 |
| :--- | :--- | :--- | :--- |
| **InProcess** | `InProcessBackend.ts` | 同进程并发 generator 执行 | 默认选择，无外部依赖 |
| **TmuxBackend** | `TmuxBackend.ts` | 启 tmux session，每个 agent 一个 pane，通过 tmux 输出抓状态 | 多 agent 并行 + 用户可见 |
| **ITermBackend** | `ITermBackend.ts` | iTerm2 AppleScript API 开新 tab，输出通过 iTerm notification channel 回传 | macOS iTerm2 用户 |
| **PaneBackend** | `PaneBackend.ts` | 抽象层，实际由上面三种按需组合 | 协调不同 backend 的 agent |

Backend 注册用 registry 模式——`backends/registry.ts` 导出检测函数（`detection.ts` 判断 tmux 和 iTerm2 是否可用），主流程在 `spawnInProcess.ts` 根据检测结果选 backend。

## Coordinator 模式

`coordinator/coordinatorMode.ts` 在 `COORDINATOR_MODE` feature flag 保护下，提供了**协调器**角色：一个 agent 专门负责拆解任务、调度 worker、收集中间结果，自己不做代码修改。Coordinator 有独立的 system prompt（`getCoordinatorSystemPrompt()`），会被 `buildEffectiveSystemPrompt()` 在检测到协调模式且未指定主 agent 定义时优先使用。

Coordinator 的特点：
- `getCoordinatorUserContext()` 会往 API 请求的 user_context 里注入 scratchpad 路径（如果启用）
- Worker agent 的 `awaitAutomatedChecksBeforeDialog` 标志为 true——权限拦截先等 classifier/hooks 完成再弹 UI，避免 coordinator 被 worker 的权限 prompt 阻塞
- Worker 通过 `leaderPermissionBridge` 继承 coordinator 的权限规则集

## Mailbox 消息传递

跨 agent 通信走 mailbox（`utils/mailbox.ts` + `SendMessageTool`）：
- 每个 agent 有独立 mailbox（`createInbox(agentId)`）
- 发送方调 `SendMessageTool` 把消息 push 到目标 agent 的 inbox
- 接收方的 `useSwarmInitialization` hook 在 session 启动时拉取 inbox 消息作为附加 user messages
- 消息有类型：`direct`（agent-to-agent）、`channel`（Team 广播）、`notification`（系统通知）

## Agent 定义与类型

Agent 有三种来源（`isBuiltInAgent` / `isCustomAgent` / `isPluginAgent` 判定）：

| 类型 | 来源 | 说明 |
| :--- | :--- | :--- |
| Built-in | `tools/AgentTool/built-in/` 硬编码 | generalPurpose / plan / verification / explore / claudeCodeGuide / statuslineSetup |
| Custom | 用户定义的 `.md` frontmatter | `loadAgentsDir.ts` 从目录扫描 AgentDefinition（agentType、systemPrompt、memory、mcpServers） |
| Plugin | 插件目录 | `loadPluginAgents.ts` 从已安装插件加载 |

每个 AgentDefinition 可以声明：
- `getSystemPrompt()`：built-in 接收 `ToolUseContext.options`，custom 无参数
- `memory`：内置 memory 策略名，analytics 事件会记录 agent + scope
- `mcpServers`：agent 专属 MCP 服务器，启动时自动连接并在退出时清理（`initializeAgentMcpServers()`）
- `agentType`：类型标识，coordinator 用来区分 worker 角色

## 模型选择

子 agent 可以指定不同的模型——`getAgentModel()` 从 AgentDefinition 或 Team 配置解析，主循环 model 和子 agent model 独立。主循环默认用 `getMainLoopModel()`，`UserSpecifiedModel` 和 `FallbackModel` 配置只影响主线程。

## Sidechain Transcript

子 agent 的对话记录存在独立目录：`setAgentTranscriptSubdir(agentType, agentId)` 设置路径，`recordSidechainTranscript()` 写入，父 agent 通过 `resumeAgent` 可以读取并恢复上下文。sidechain transcript 也是 `SendMessageTool` 引用的 agent 历史来源。

## Links

- [Engine](/docs/CS/Framework/ClaudeCodeSnapshot/Engine.md)
- [Tool_System](/docs/CS/Framework/ClaudeCodeSnapshot/Tool_System.md)
- [Permission_System](/docs/CS/Framework/ClaudeCodeSnapshot/Permission_System.md)
- [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)

## References

- [AutoGen](https://www.microsoft.com/en-us/research/project/autogen-enabling-next-gen-llm-applications-via-multi-agent-conversation/)
- [CrewAI](https://docs.crewai.com/)
- [LangGraph Multi-Agent](https://langchain-ai.github.io/langgraph/concepts/multi_agent/)
