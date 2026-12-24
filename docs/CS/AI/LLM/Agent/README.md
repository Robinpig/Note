## Introduction

`Agent/` 装的是**包裹模型的那层东西**——让只会输出 token 的模型能在真实环境里执行、持久记住、并且会自我纠错。LLM 的四个局限（只会说不会做、没有记忆、知识截止、不会规划）都指向同一个结论：缺的不是更多参数，而是这层架构。

这个目录按**「机制 → 产品 → 演进」**三层组织。这个划分不是按篇幅或时间，而是按**读者要回答的问题**：想搞懂原理看 Theory，想选一个工具干活看 Product，想知道这层架构往哪走看 Practice。

| 分层 | 装什么 | 
| :--- | :--- |  
| Theory | 机制与概念：Agent 四组件、经典范式、Harness 工程、权限与沙箱、Skill 规范、上下文压缩、可观测性、云端托管 |  
| Product | 具体的 Agent 产品与框架实现 |  
| Practice | 演进方向与开发方式的自变化 | 

## How the Eight Theory Articles Divide Responsibilities

这几篇的关系是**从抽象到具体**，不是并列：

**[Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md)** 是总纲。它给出最核心的那个定义——**AI Agent 是一个能调用工具的循环系统**，以及四组件（Loop / Tools / Memory / Harness）。它的 ReAct 循环四步（Reason / Act / Observe / 回环）是所有 Agent 表面不同、底层一致的那层机制。常见的 Agent 模式（ReAct、Plan-and-Execute、Multi-Agent、SubAgent）也在这篇。

**Paradigm** 回答循环内部的组织方式问题：同样的 Reason-Act-Observe 四步，ReAct 每步重新决策（走一步看一步）、Plan-and-Solve 先一次性产出完整计划再严格执行（三思而后行）、Reflection 在任务完成后追加"执行-反思-优化"的自我批判迭代。三种范式各自的机制、提示词设计、代价与选型都在这篇。它的落点是一个 **TypeScript 最小 Agent Loop**——单文件、零第三方依赖，把提示词协议、正则解析、history 回灌、Finish 收敛、maxSteps 安全阀全部写进一个十几行的循环里；框架做的事，就是在这十几行上加重试、观测、权限与压缩，所以想看懂框架的抽象层究竟加在哪，先读这十几行。

**Harness** 是四组件里最容易被误解的一个，也是真正决定成败的一个。它的定义反直觉：**Harness 不是「越多越好」，而是对模型能力缺口的补偿面**。模型每强一分，曾经必需的组件就该抽掉一层——照抄别人的组件清单不会让 Agent 变强，反而可能在长任务里拖后腿。所以那篇值得读的不是「有哪些组件」，而是「现在该补哪一块、该拆哪一块」的判断方法。它还厘清了一个高频混淆：Runtime / Framework / Harness 三层分别解决「能稳定运行」「能方便开发」「能直接完成复杂任务」。

**Permission** 讲 Agent 能不能动、动了要不要问。这篇的核心结论是**沙箱与权限是两层不同的东西**：沙箱管「能不能」（OS 强制，Seatbelt / bubblewrap / Landlock+seccomp），权限管「该不该」（进程判定，deny → ask → allow）。它最反直觉的地方是**默认值差异大到危险**——Claude Code 沙箱默认关闭、OpenCode 权限默认全放行、Cline `--auto-approve` 默认 true，而 Codex 与 DSH 默认保守。另外记录了两个跨产品迁移最容易踩的坑：OpenCode「最后匹配者胜」与 Claude Code「deny 优先」是**相反的优先级模型**；以及本地 Agent 里**防线构建者和绕过者是同一个人**，所以企业管控必须是 managed settings 这类强制层而非默认配置。那篇还逐条核实并修正了本库此前关于 Claude Code 企业策略路径、DSH 插件计数与 `fs-local`、Linux 沙箱主流做法的三处过时结论。

**Skill** 是能力封装的最小单元，解决的是「这段流程说明我在三个项目里各贴了一遍给 AI」。它最反直觉的地方在成本侧：**skill 正文一旦加载就跨轮持续占用上下文**，不是一次性步骤；而且每个 skill 的 description 都会进每轮上下文，装 50 个就是每轮都为 50 条 description 付费。这篇的字段规范部分有几个必踩的坑——`allowed-tools` 写错成下划线**静默失效不报错**、个人 skill 会覆盖项目 skill、Codex 超过上下文 2% 会静默省略部分 skill。

**Compaction** 讲长会话怎么在窗口耗尽前活下来。它最反直觉的地方在**代价结构**上：压缩不是免费的，而是拿「模型对原始上下文的可见性」换「更长的会话时长」——厂商承认能力会下降（Codex 每次压缩后向用户发警告，说长线程与多次压缩会让模型变得不够准确）。这篇的骨架是六件事：阈值怎么定（**几乎全是 token 预算，不是「最近 N 轮」**）、保留什么、摘要由谁生成（**基本都要额外调一次 LLM**）、能否恢复（**原文通常还在盘上，但模型几乎都取不回**）、失败怎么处理、以及和 KV 缓存的交互（**各家在压缩过程中刻意在保缓存**：DSH 把指令放在回放前缀之后以复用热前缀，Claude Code 复用 system prompt 层，Pi 干脆禁掉摘要请求的 cache 写入）。附一张五家对比表与「陷阱」清单——其中「压缩会不会丢 skill 正文」的精确答案在 Claude Code 官方表里：**会重新注入，但每 skill 上限 5K、总计 25K token，超限时最老的先被丢弃**，这比直接消失更隐蔽。

**Observability** 讲怎么观测一个会自己决策的循环。它最反直觉的地方在**主数据结构的选择**上：观测的基础不是 trace 而是回放记录——既然模型决策不可复现，就必须完整记录 I/O，而这份记录恰好就是崩溃恢复需要的那份，所以观测应该建立在持久化之上而非另建一套。它与传统服务可观测性有四点根本差异（非确定性主体、遥测自激、观测数据即用户代码、观测面不能绕过权限），核心框架提炼自 Codex 的 OTel 实现：四种失效模式各自对应一组必须可见的信号，外加一张八条的设计检查单。

## Product: Ten Implementations

编程 Agent 是这一层最成熟的产品形态，几家的差异比想象中大，**不在「谁更强」而在架构选择**：

- **[Claude Code](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/ClaudeCode.md)** 与 **[Codex](/docs/CS/AI/LLM/Agent/Product/Codex/Codex.md)** 绑定单一模型厂商（Anthropic / OpenAI），但把各自厂商的 Harness 特性用得最透。Claude Code 已按 **`@anthropic-ai/claude-code` 2.1.326 本地源码快照**做 Codex 式重构：枢纽含 `## Architecture`（发布层→前端→闭源核心→开源治理边缘→运行面的分层图 + 真实片段 + 成因），原独立 `Architecture.md` 已删除、正文并入枢纽；另有 13 个专题分册（Permission / Hooks / Mods / ModInternals / Security / PluginSpec / PluginPatterns / HookPatterns / Memory / Subagents / Extensions / Observability / Headless）。它有个独特的前提——**核心 agentic loop 闭源（Bun 编译二进制），真正能源码级挖的是「开源治理边缘」**：824KB 的 `claude-code.d.ts` 类型契约 + 5 个官方 mod（diff/sec-default/agents-md/telemetry/privacy）真实源码 + CHANGELOG；由此坐实 tier 五层权限序、`Next` 洋葱链（to/origin/trace/budget）、noun 声明合并、deny 双跑守房等机制。分册覆盖六权限模式与 auto 服务端 `defaultMode`（2.1.326 起）、33 个 classic 事件、压缩阈值 2.1.323 起未知模型按 1M、MCP 客户端 v1 移除、OTel 事件表与 Code Mode 等，并逐条标注 2.1.302→2.1.326 的版本纠偏。Codex 那篇则是**全源码级剖析**（Rust 实现，从 `start_or_steer` 到 `run_turn` 的主循环、事件汇合、审批的异步实现），想理解「一个 Harness 内部长什么样、闭源核心缺的那一块怎么补」看它。已拆分为枢纽主文件 + 专题页（Turn / Tools / Approval / Sandbox / AppServer / Extensions / MultiAgent），Architecture 已并入枢纽 `## Architecture`，以 commit `6b991972c5b5` 为基线覆盖 crate 地图、`run_turn` 主循环与采样前压缩、`ToolCallRuntime` 的 RwLock 并发闸门、审批 fail closed 与 `Granular` 五类开关、三平台沙箱后端、app-server v1/v2 协议、MCP/Skills/Plugins/Hooks/Connectors 五套扩展与多 Agent V2 / Memories / Code Mode。
- **[cc-haha](/docs/CS/AI/LLM/Agent/Product/CcHaha/CcHaha.md)** 是 **Claude Code 的开源复刻 + Electron 桌面工作台**（引擎 `claude-haha` 源自修复的 Claude Code 源码）：在同源 harness 之上叠加 GUI 多会话工作台、内置浏览器预览、可视化 MCP / SubAgent 管理器、Skill 市场、Agent Teams 画布与 Dynamic Workflow、Computer Use、BYO 多模型，以及 H5 远控、IM 接入与计划任务。**全家族分册按 v0.7.7 本地源码快照重核，枢纽页另按 v0.9.6 复核并列出 8 个版本的漂移**：枢纽的 `Architecture` 章节点明桌面主链路是「Electron 主进程 spawn 合并 `claude-sidecar server` → `src/server/index.ts` 本地 HTTP + WebSocket 服务 → `conversationService` 按会话 spawn CLI 子进程」，而不是 UI 与引擎之间的 NDJSON 管道；`src/bridge/sessionRunner.ts` 的 NDJSON spawn 属于独立的 remote code sessions 桥。源码级机制分册覆盖进程拓扑（[RuntimeTopology](/docs/CS/AI/LLM/Agent/Product/CcHaha/RuntimeTopology.md)）、本地服务入口与鉴权门（[SidecarServer](/docs/CS/AI/LLM/Agent/Product/CcHaha/SidecarServer.md)）、线协议、会话循环、上下文压缩、工具契约、权限判定、多 Agent 任务模型、持久化与遥测，并逐条标出 `@generated stub` 与 `feature()` 门控占位；产品能力分册仍覆盖模型、GUI 权限、Computer Use、IM / 远控、定时任务等。底层 loop / hooks / memory / subagents / skills / MCP 机制与 Claude Code 同源，统一交叉链到 [ClaudeCode 家族](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/ClaudeCode.md) 不重写。

- **[OpenCode](/docs/CS/AI/LLM/Agent/Product/OpenCode/OpenCode.md)** 与 **[Pi](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)** 的卖点是**模型无关**——同一套 Agent loop 驱动 Anthropic / OpenAI / 任意 OpenAI 兼容端点。OpenCode 是客户端/服务器架构（内核是本地 HTTP 服务，TUI/Web/IDE 都是客户端，可远程 attach），已按 **v1.19.5 本地源码快照**做 Codex 式源码级重写：枢纽含 `## Architecture`（发布壳 → yargs CLI → Effect HTTP server → core 引擎 → 多客户端分层图 + 真实片段 + 成因），另有 15 篇机制分册覆盖 V2 Session Core（durable admission / wake / drain / steer-queue / coordinator）、SystemContext 代数与 Compaction、工具契约与 apply_patch 四轮匹配、15 键权限与 last-match-wins、Provider 双 runtime、EventV2 投影持久化、C/S 事件链、Plugin/MCP、Commands/TUI/CLI。核出多个反直觉点：`bin/opencode` 只是平台二进制选择器、TUI 默认不开 TCP 端口走 in-process RPC、V1/V2 两套实现并存、`@opencode-ai/openai-compatible` 包不存在（真实为 `@ai-sdk/*`）、`.env` 源码默认 ask 而非文档说的 deny。原独立 `Architecture.md` 已删除、正文并入枢纽；2.0 为独立主版本线、1.x 永不被动推到 2.x；Pi 则把能力藏进基础操作里（会话树、`@` 引用、Shell 集成），并把 Skill 与 Extension 的分工划得很清。Pi 已拆分为枢纽主文件 + 12 个专题页（AgentLoop / Session / Interaction / Context / Extensions / Security / CodeMode / Tools / Providers / Events / Env / Durable，架构正文并入枢纽 `## Architecture`），以 v1.5.2（commit `b4afdddf`）为基线逐文件源码级重写：枢纽含 12 包分层与两层协作循环，源码级分册覆盖 agent 主循环与队列语义、JSONL 会话树与三分支操作、每命令独立 shell 进程的 Shell 集成、压缩阈值公式与投影式 checkpoint、Agent Skills 两阶段加载与工具 exposure 五态、project trust 七级决策链与四种隔离环境、QuickJS 沙箱 codemode、43 个 Provider 与订阅 OAuth。原独立 `Architecture.md` 已删除、正文并入枢纽 `## Architecture`。
- **[MiniMax Code](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/MiniMaxCode.md)** 是 MiniMax 以 MIT 开源的**终端编码 Agent**（TypeScript pnpm 单仓，16 个一方包），已按 **v0.7.2 本地源码快照**做 Codex 式源码级深挖：枢纽含 `## Architecture`（三入口 → 嵌入式 runtime → 横切机制的分层图 + 真实片段 + 成因），另有 10 个专题分册覆盖入口与运行时、Session/Turn 租约栅栏、能力装配的版本租约、上下文预算与压缩、工具控制链与交付缝、canonical history 提交、沙箱、后台任务消费确认、插件系统与三种前端形态。核出多个反直觉点：三个入口共用同一个进程内 runtime（直调 Application，无 HTTP/RPC 信封）、能力视图按 revision 租约钉住（新版本只给后续 Turn）、沙箱 v2 只注册 macOS `srt-macos` 一个后端、`deliveredAt` 只有在主任务 Turn 成功 commit 后才确认消费。
- **[DSH](/docs/CS/AI/LLM/Agent/Product/DSH/DSH.md)** 是**架构哲学最激进的一个**：「一切皆插件」，连驱动 Agent 运转的主循环都只是默认插件实现之一，没有特权内核。已按 **v0.2.2-rc.3 本地源码快照**做 Codex 式源码级重写：枢纽含 `## Architecture`（发布启动 → Cordis 元内核 → 核心脊柱 → 能力接缝分层图 + 真实片段 + 成因），另有机制分册覆盖 [Cordis](/docs/CS/AI/LLM/Agent/Product/DSH/Cordis.md)（Fiber 状态机 / effect 逆序回滚 / 事件五模式 / isolate realm）、[Agent Loop](/docs/CS/AI/LLM/Agent/Product/DSH/AgentLoop.md)（turn/step 状态机 / pre-step 门禁 / 取消传播 / 工具收口）、[Session & Persistence](/docs/CS/AI/LLM/Agent/Product/DSH/SessionPersistence.md)（append-only 日志 / surface 折叠 / 投影 seam / JSONL 代际与迁移链）、[Tools & Capability Seams](/docs/CS/AI/LLM/Agent/Product/DSH/Tools.md)（四段 waterfall / allowed-once 审批 / 有序提交 / 三角色 seam）、[LLM Adapter & Context](/docs/CS/AI/LLM/Agent/Product/DSH/LlmAdapter.md)（两段式 prepareCall / 前缀缓存）、[Boot & Frontends](/docs/CS/AI/LLM/Agent/Product/DSH/BootAndFrontends.md)（profile/bundle/patch / SDK/ACP/Desktop）、[Subagent & Team](/docs/CS/AI/LLM/Agent/Product/DSH/SubagentTeam.md)（provider seam / 共享任务板）、[Permission & Sandbox](/docs/CS/AI/LLM/Agent/Product/DSH/Permission.md)（allowed-once / 两层沙箱边界）与 [Subprocess](/docs/CS/AI/LLM/Agent/Product/DSH/Subprocess.md)（进程树收割六类死法 / 负 pid 组信号）。核出的纠偏包括：一切皆插件不递归到元层、sdk-minimal 不叠 base、Python SDK 走同一 dsh CLI、context 快照走 user 消息而非 system。
- **[OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)** 走的是另一条路：**本地优先的个人助手网关**，核心是接管 20 多种通讯软件 + 多 agent 路由，不服务于「写代码」这件事。已拆分为枢纽主文件 + 15 个专题页（Gateway / Lifecycle / Clients / Deployment / Runtime / Memory / SubAgent / Process / Channels / Storage / Plugins / Integrations / Media / Security / Observability），源码级覆盖 18789 单端口协议面、worker placement 的 turn claim 权威链、SQLite-only 存储与 context engine 插件化压缩。
- **[Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md)** 是 **Nous Research 开源、MIT 许可的自进化个人 AI agent**：同一套 agent core 跑在 CLI / TUI / 消息网关（约 27 个平台）/ Electron 桌面端，跨会话持续沉淀记忆与 Skill，用 40+ 个 model-provider、在本地硬件或云端 24/7 运行。已拆分为枢纽主文件 + 8 个专题页（Architecture / AgentLoop / Tools / Skills / Memory / Gateway / Evolve / Extensions / Infrastructure），源码级覆盖 facade/siblings 三层骨架、34 段 turn 循环、registry 自发现 28 toolset、curator 自进化 Skill 生命周期与 background review 复盘、FTS5+CJK 会话检索、双消息守卫网关、「插件不碰 core」铁律，以及 fts5_cjk / pm / docker / acp_adapter 差异化基建。与 OpenClaw 同源本地优先个人助手路线，并显式提供 `hermes claw migrate` 一键迁移。
- **[AgentScope](/docs/CS/AI/LLM/Agent/Product/AgentScope/AgentScope.md)** 是这层里**唯一的通用 Python Agent 框架**（非编程 Agent 产品），阿里巴巴开源，v2.0 起把 Framework 和 Harness 两层合并：单一 `Agent` 类内置 ReAct 循环、七 hook 中间件、五模式权限引擎、结构化上下文压缩与运行时状态注入，往下有 formatter / workspace 沙箱 / RAG / Skill 四套基础设施，再往上附带 FastAPI Agent Service（多租户、频道接入、Hub、调度）。已拆为枢纽主文件 + 13 个专题页（Tool / Model / Middleware / RAG / Realtime / Pipeline / App / AgentLoop / SOP / Classifier / VoiceStack / TUI / Memory），**全部以 v2.0.11（2026-10-27，当前最新正式版）为基线逐文件重核**：枢纽含一张 v2.0.8 旧基线的 Corrections 反例表与逐 tag 的 Version Evolution，覆盖 `_reply_impl` 三动作状态机、外部执行契约、SOP 存储过程式流程约束、概率分类与逐 reply 选模、ASR/TTS/Realtime 语音三栈、WebRTC transport 与 Textual TUI；[Memory 分册](/docs/CS/AI/LLM/Agent/Product/AgentScope/Memory.md) 则按「短期压缩 / 三套长期记忆中间件 / SessionRecord 持久化 / workspace 只写归档」四层互不连通的地图重讲记忆实现，并纠掉 `file://` → `workspace://`、`bypass_immune=True` 无出处等旧结论。
- **[AgentScopeJava](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md)** 与上面的 AgentScope 是**同族不同语言的两个独立框架**（`agentscope-java` 仓库，JDK 17+ / Reactor 响应式），不是后者的移植版——Event/Message 模型、会话持久化、沙箱后端选型都是独立设计。它把会话持久化（`AgentStateStore` 的版本 CAS + harness 的 append-only JSONL transcript）做成一等模块，往下扩出 Workspace（文件系统模式 × 沙箱后端 × IsolationScope 三维）、Skill（四层合成 + 市场后端 + 自学习闭环）与 SubAgent（同步/后台/远程三态）。已按专题拆成枢纽主文件加分册，入口与阅读顺序见主笔记的 How to Read 一节。

一篇横向对照见 [OpenCode 与 Claude Code 的对照表](/docs/CS/AI/LLM/Agent/Product/OpenCode/OpenCode.md?id=comparison-with-claude-code)，它把客户端架构、模型绑定、规则文件兼容性与扩展方式逐项列出。另有 [cc-haha 的三向对照](/docs/CS/AI/LLM/Agent/Product/CcHaha/Comparison.md)，把 Claude Code / OpenCode / cc-haha 的开源路线、内核形态、权限模型、多 Agent 编排（含 cc-haha 的 Dynamic Workflow 真功能）、Computer Use、MCP/Skill、IM/远控逐项并列。

## Where Practice Is Heading

能完成任务只是及格线，这一层关心的是**这层架构本身怎么继续变化**。

**[Self-Evolving](/docs/CS/AI/LLM/Agent/Practice/Self-Evolving.md)** 问的是：一次会话里的经历，能不能沉淀成下次可用的能力。它把这件事拆成上下文/记忆进化与结构进化两条路径，并配上评测体系（没有评测就没有进化）、Agent CI/CD 与人的校准位置。它也诚实地写了对立面——**闭环存在 ≠ 每次循环都会变好**，并给出「五类不能永久交给 Agent 的决策」。

**[Hermes](/docs/CS/AI/LLM/Agent/Practice/Hermes.md)** 是这条路的完整落地标本：三层记忆、Periodic Nudges 后台复盘、Autonomous Skill Creation 让 Agent 自建 Skill。它同时是理解 Harness 工程的具体实例——三层的每一层都能在其他产品里找到对应物。其工程实现侧的源码级拆解见 [Hermes 产品家族](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md)（主笔记 + 8 个专题页）。

**[Vibe](/docs/CS/AI/LLM/Agent/Practice/Vibe.md)** 记录的是这层工具对开发方式本身的反向影响：从 Karpathy 2025-02 提出的「氛围编程」，到他在 2026-02 亲手判定它 passé 并改推「agentic engineering」，再到 SDD（规范驱动开发）成为严肃工程的答案。它也订正了一个常见误解——原教旨版 vibe coding 是「不读 diff、只适合扔掉级项目」，把这个纪律用到生产系统上才是风险来源；后者（用 AI 写代码然后认真 review）其实是普通的软件开发。讨论「AI 参与写代码之后，人该把注意力放在哪」——答案是方向、判断与品味，以及把它们固定下来的 spec。

## A Sense of Orientation

四组件与 Skill 封装各自对应什么、谁最容易被搞错，一张表收尾：

| 组件 | 是什么 | 最常见的误解 | 详见 |
| :--- | :--- | :--- | :--- |
| **Loop** | 调用模型→执行工具→观察结果的循环 | 以为「调用工具」是模型的能力 | [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) |
| **Tools** | 模型可调用的具体能力 | 以为 Tool 承担「怎么做」 | [Tools](/docs/CS/AI/LLM/Protocol/Tools.md) / [MCP](/docs/CS/AI/LLM/Protocol/MCP.md) |
| **Memory** | 管理每轮 Context 的存读写 | 以为必须用向量数据库 | [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) / [AgentScope Memory](/docs/CS/AI/LLM/Agent/Product/AgentScope/Memory.md) |
| **Harness** | 基础设施：错误处理、权限、编排 | 以为组件越多越好 | [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) |
| **Skill** | 可复用的方法打包成目录 | 以为是一次性提示词 | [Skill](/docs/CS/AI/LLM/Agent/Theory/Skill.md) |

两个常被当成第五、第六组件的东西，其实不在四组件里——它们是 Harness 内部的两块专项机制：**上下文压缩**属于「认知」层，**权限与沙箱**属于「行动」层。判断一个 Agent 产品的成熟度，看的也不是「有没有规划功能」，而是**压缩策略、权限粒度、恢复语义**这三项做得对不对。

最后一行是最容易放错位置的：**Skill 不在四组件里，它是 Harness 侧的能力封装机制**——属于「Tools 与 Memory 怎么被组织起来」，而不是第五个组件。

## Links

- [LLM](/docs/CS/AI/LLM/LLM.md)
- [模型总览](/docs/CS/AI/LLM/Model/Overview.md)
- [Paradigm](/docs/CS/AI/LLM/Agent/Theory/Paradigm.md)
- [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md)
- [Compaction](/docs/CS/AI/LLM/Agent/Theory/Compaction.md)
- [Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md)
- [Cloud](/docs/CS/AI/LLM/Agent/Theory/Cloud.md)
