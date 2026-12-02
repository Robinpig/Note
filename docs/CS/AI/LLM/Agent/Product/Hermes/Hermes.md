## Introduction

Hermes Agent（"The agent that grows with you"）是 **Nous Research 开源、MIT 许可的自进化个人 AI agent**：同一套 agent core 跑在 CLI、TUI、Electron 桌面端、Web dashboard、ACP 编辑器与消息网关（25+ 平台插件）上；它**跨会话持续沉淀记忆与 Skill**，用任意模型（Nous Portal / OpenRouter / OpenAI / Anthropic / 自托管 endpoint 等 provider 插件），并在本地或云端 24/7 运行。

> 版本基线：本文为 **main @ `7bdd2f4`（2026-11-29）** 的源码级剖析（仓库 `NousResearch/hermes-agent`，本地镜像 `E:/Projects/hermes-agent-src`，codegraph 索引 2171 文件 / 78183 节点）。`pyproject.toml` 的 `version` 是占位 `0.0.0`——版本由独立 config schema 管理。此前基线（2026-10-17）关于「34 个 turn_*.py 顺序阶段」的描述已过时，当前 turn 循环是 `_run_phase()` 驱动的**阶段裁决机**（见 [AgentLoop](/docs/CS/AI/LLM/Agent/Product/Hermes/AgentLoop.md)）。

源码里三条反直觉点贯穿全部设计，是理解任何子系统的透镜（来自仓库根 `AGENTS.md`）：

- **每会话 prompt 缓存神圣不可侵犯**——会话期间不改历史上下文、不换 toolset、不重载记忆、不重建系统提示；唯一例外是压缩。任何中途注入都走 **user message 或 tool result**，绝不碰 system prompt。
- **核心窄腰，能力在边缘**——每个模型工具随每次 API 调用下发，新增 core 工具门槛极高；能力应按 `footprint ladder` 逐层外移（extend → CLI+skill → service-gated tool → plugin → MCP catalog → 最后是 core tool）。
- **表面能力属于会话，不属于进程**——一个只在「对面是谁」才有意义的工具（桌面面板、应用内浏览器、消息反应）必须由 session 的 platform 决定加载，绝不能用 `HERMES_DESKTOP=1` 之类的 env 开关（client 与 backend 可能在不同机器）。

它和本库 [Practice/Hermes](/docs/CS/AI/LLM/Agent/Practice/Hermes.md) 是同一对象的两面：那篇把它当 **Self-Evolving 的落地标本**（三层记忆、后台复盘、自主建 Skill），本家族从**工程实现**角度做源码级拆解。

## Architecture

主链路是 [Architecture](/docs/CS/AI/LLM/Agent/Product/Hermes/Architecture.md)：三层骨架（入口层 / 核心层 / 后端层）+ facade-siblings 模式 + 三条不变式，四套表面共享同一 core。整体调用拓扑：

```dot
digraph HermesArch {
  rankdir=TB;
  node [shape=box, style=rounded];

  subgraph cluster_surface {
    label="入口层 / Surfaces";
    cli [label="CLI + TUI\ncli.py + ui-tui"];
    gw [label="Messaging Gateway\ngateway/ (25+ 平台)"];
    desk [label="Desktop / Web / ACP\nElectron + tui_gateway"];
  }

  subgraph cluster_core {
    label="核心层 / Narrow-Waist Core";
    agent [label="AIAgent facade\nrun_agent.py"];
    loop [label="turn 循环\nconversation_loop.py\n_run_phase 裁决机"];
    prompt [label="Prompt Builder\nsystem_prompt.py"];
    tools [label="Tool Dispatch\nmodel_tools.py + registry.py"];
    model [label="Provider Resolution\n18+ provider 插件"];
  }

  subgraph cluster_evolve {
    label="自进化闭环 / Evolve";
    review [label="background_review\n每轮后 fork 复盘"];
    curator [label="curator\nSkill active/stale/archived"];
    memory [label="memory_provider\n记忆 + FTS5 召回"];
  }

  subgraph cluster_backend {
    label="后端层 / Backends";
    persist [label="persistence/\nSessionDB + SQLite FTS5"];
    terminal [label="terminal backends\nlocal/docker/ssh/modal/daytona"];
    plugin [label="plugins/ + MCP\n能力在边缘"];
  }

  cli -> agent;
  gw -> agent;
  desk -> agent;
  agent -> loop;
  loop -> prompt;
  loop -> tools;
  tools -> model;
  loop -> review;
  review -> curator;
  loop -> memory;
  memory -> persist;
  tools -> terminal;
  tools -> plugin;
}
```

三条不变式与 footprint ladder 的原文（仓库根 `AGENTS.md`）：

```markdown
- **Per-conversation prompt caching is sacred.** Mutating past context, swapping toolsets,
  reloading memories or rebuilding the system prompt mid-conversation breaks the cached prefix and
  multiplies the user's cost; the ONE exception is context compression.
- **The core is a narrow waist; capability lives at the edges.** Every model tool is sent on
  every API call, so the bar for a new *core* tool is high.

**Footprint ladder** (take the highest rung that solves it): extend existing code → CLI command +
skill → service-gated tool (`check_fn` answers reachability/opt-in, never per-session surface) →
plugin → MCP server in the catalog → new core tool (fundamental, broadly useful, unreachable
otherwise).
```

## The Nine Companion Volumes

围绕主链路展开八个专题（均为源码级拆解）：

- **[AgentLoop](/docs/CS/AI/LLM/Agent/Product/Hermes/AgentLoop.md)**——`AIAgent` facade 与 `conversation_loop.run_conversation`；turn 由 `_run_phase()` 驱动阶段机（break/continue/return 裁决），`max_iterations=500`、OpenAI 消息格式、两条消息流不变式（字节稳定的 system prompt / 严格角色交替）、压缩双层级（网关 85% + agent 50%）、aux side-LLM 路由。
- **[Tools](/docs/CS/AI/LLM/Agent/Product/Hermes/Tools.md)**——`registry` 导入期自发现、`_HERMES_CORE_TOOLS` 窄腰、`check_fn` service-gate、toolset 按会话加载、终端五后端（local/docker/ssh/modal/daytona）、browser CDP、MCP、delegation 子代理（默认并发 10、深度 1；orchestrator 需显式开启）、approval。
- **[Skills](/docs/CS/AI/LLM/Agent/Product/Hermes/Skills.md)**——两套 surface（`skills/` 内置 + `optional-skills/` 不默认激活）；`SKILL.md` frontmatter 兼容 agentskills.io；HARDLINE authoring 标准；curator 的 active/stale/archived 状态机（只归档不删、pinned 豁免）。
- **[Memory](/docs/CS/AI/LLM/Agent/Product/Hermes/Memory.md)**——`memory_provider` ABC + orchestrator；持久化 SessionDB（SQLite + FTS5，自带 CJK bigram 扩展）；secret scope 与多 profile 隔离。
- **[Gateway](/docs/CS/AI/LLM/Agent/Product/Hermes/Gateway.md)**——单进程接 25+ 平台适配器 + API Server（OpenAI 兼容 `/v1`）+ webhook + A2A；两道消息守卫、stream-is-the-message 四条投递契约、`/login`、profile scope 与 multiplex。
- **[Evolve](/docs/CS/AI/LLM/Agent/Product/Hermes/Evolve.md)**——自进化闭环（Hermes 的灵魂）：每轮后的 `background_review` fork 复盘、curator 状态机、`/learn` 蒸馏 Skill、schedule/periodic、skill bundles。
- **[Extensions](/docs/CS/AI/LLM/Agent/Product/Hermes/Extensions.md)**——插件种类（general / memory / model-provider / context-engine / image-gen / platform）与「插件不碰 core」铁律；`plugin-catalog/`；`cron`（含 kanban 多 agent 队列）、context files、i18n。
- **[Infrastructure](/docs/CS/AI/LLM/Agent/Product/Hermes/Infrastructure.md)**——差异化硬基建：`pm`（uv 系包管理器 + 3 天 release-age 护栏）、SessionDB/FTS5 检索、`acp_adapter/`（IDE 驱动 + 审批桥接）、`hermes_platform`。（纠偏：旧说法的 `native/fts5_cjk` 与 docker s6+tini 结构在当前 main 源码树未发现，见该篇。）

## Positioning and Boundary

与同族产品对照，Hermes 的差异化是 **local-first、model-agnostic、跨会话持久进化**：

- 对比 **[OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)**：两者都走本地优先的个人助手网关，Hermes 在记忆/Skill 自进化与多模型广度上走得更远，并显式提供 `hermes claw migrate` 迁移路径。
- 对比 **[Claude Code](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/ClaudeCode.md) / [Codex](/docs/CS/AI/LLM/Agent/Product/Codex/Codex.md)**：后两者绑定单一模型厂商、重在工具闭环与执行安全；Hermes 不绑厂商，重在跨会话的记忆与 Skill 沉淀，且以「可靠设计」为卖点，让 30B 级本地模型也能开箱即用。
- 对比 **[DSH](/docs/CS/AI/LLM/Agent/Product/DSH/DSH.md)**：DSH 哲学最激进（一切皆插件、无特权内核）；Hermes 则是「窄腰核心 + 边缘插件」，core 刻意小、扩展走插件/Skill/MCP。

它属于 [Self-Evolving](/docs/CS/AI/LLM/Agent/Practice/Self-Evolving.md) 的「上下文 / 记忆进化 + Harness 级轻量结构进化」完整落地：Skill 创建与 patch 是 Harness 层轻量结构进化，**不更新权重，不属于参数进化**。可靠 Evolve Loop 仍需治理（成功率/成本/人工反馈/回归测试），见 Practice 篇。

## Links

- [Architecture](/docs/CS/AI/LLM/Agent/Product/Hermes/Architecture.md)
- [AgentLoop](/docs/CS/AI/LLM/Agent/Product/Hermes/AgentLoop.md)
- [Tools](/docs/CS/AI/LLM/Agent/Product/Hermes/Tools.md)
- [Evolve](/docs/CS/AI/LLM/Agent/Product/Hermes/Evolve.md)
- [Memory](/docs/CS/AI/LLM/Agent/Product/Hermes/Memory.md)
- [Infrastructure](/docs/CS/AI/LLM/Agent/Product/Hermes/Infrastructure.md)

## References

- [Hermes Agent 官方仓库（NousResearch/hermes-agent, main @ 7bdd2f4）](https://github.com/NousResearch/hermes-agent)
- [Hermes Agent 开发文档（developer-guide）](https://hermes-agent.nousresearch.com/docs/developer-guide/)
- [Hermes Agent 文档站](https://hermes-agent.nousresearch.com/)
- [agentskills.io（Skill 开放标准）](https://agentskills.io)
- [Honcho（辩证式用户建模）](https://github.com/plastic-labs/honcho)
