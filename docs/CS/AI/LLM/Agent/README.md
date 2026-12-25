## Introduction

`Agent/` 装的是**包裹模型的那层东西**——让只会输出 token 的模型能在真实环境里执行、持久记住、并且会自我纠错。LLM 的四个局限（只会说不会做、没有记忆、知识截止、不会规划）都指向同一个结论：缺的不是更多参数，而是这层架构。

这个目录按**「机制 → 产品 → 演进」**组织。这个划分不是按篇幅或时间，而是按**读者要回答的问题**：

| 层 | 回答的问题 | 装什么 |
| :--- | :--- | :--- |
| Theory | 一个 Agent 靠哪些机制转起来、又在哪些地方会失效 | 机制与概念：Agent 四组件、经典范式、多 Agent 协作、Harness 工程、权限与沙箱、威胁模型、Skill 规范、上下文压缩、记忆分层与隔离、评测与基准、可观测性、云端托管、多模态与交互 |
| Product | 真实产品各自怎么选、取舍在哪 | 编码 Agent、通用框架、个人助手的源码级产品家族（每个家族 = 枢纽 + 机制分册） |
| Practice | 这层架构往哪走、开发方式怎么变 | 自进化、落地标本、Vibe Coding 与 SDD |

读这个目录最容易犯的错，是把它当成「哪个产品更强」的排行榜。这里关心的不是榜单，而是**同一套循环在不同约束下被做成了什么形状**：谁被权限与沙箱卡住、谁被上下文窗口卡住、谁被组织管控卡住，由此长出来的架构差异才是笔记的主体。

## Why Agent Exists

LLM 本身只是「输入文本、输出文本」的对话模型；要让它去办事，四个缺口要一个个补上：

| LLM 的局限 | 谁来补 | 在哪篇展开 |
| :--- | :--- | :--- |
| 只会说不会做 | Loop 加工具调用：模型输出结构化行动意图，外层执行并把观测回灌 | [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) 与 [Paradigm](/docs/CS/AI/LLM/Agent/Theory/Paradigm.md)；工具调用协议在兄弟目录 Protocol |
| 不会规划 | 循环内部的组织方式：ReAct 走一步看一步、Plan-and-Execute 先出计划再执行、Reflection 事后自评审；多 Agent 与 SubAgent 负责分工与隔离 | [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) 的模式地图、[Paradigm](/docs/CS/AI/LLM/Agent/Theory/Paradigm.md) 与 [MultiAgent](/docs/CS/AI/LLM/Agent/Theory/MultiAgent.md) |
| 没有记忆 | 会话内靠压缩挤出空间，跨会话靠长期记忆沉淀与隔离 | [Compaction](/docs/CS/AI/LLM/Agent/Theory/Compaction.md) 与 [Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) |
| 知识截止 | 不改参数、从外部补事实，属于 RAG 的领域 | 不在本目录，见 [RAG](/docs/CS/AI/RAG.md) |
| 能干活但不放心 | 沙箱与权限判定、威胁模型、评测回归、可观测、云端执行面 | [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md) / [Security](/docs/CS/AI/LLM/Agent/Theory/Security.md) / [Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md) / [Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md) / [Cloud](/docs/CS/AI/LLM/Agent/Theory/Cloud.md) |

最后一行是产品竞争的主战场：模型能力之外，**敢不敢把任务真正交出去**取决于权限粒度、失败恢复与审计能力。

## Four Components

**AI Agent 是一个能调用工具的循环系统**。ReAct 循环四步——Reason（推理）→ Act（行动）→ Observe（观察）→ 回到下一轮 Reason——是所有 Agent 表面不同、底层一致的那层机制；循环强依赖两个条件：执行结果要作为 Context 喂回下一轮，循环与工具调用要有指挥官统一协调，由此引出 Memory 与 Harness 两个模块。

| 组件 | 是什么 | 最常见的误解 | 展开 |
| :--- | :--- | :--- | :--- |
| Loop | 调用模型 → 执行工具 → 观察结果，循环到任务完成 | 把「会调用工具」当成模型的能力 | [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md)（循环与模式地图）、[Paradigm](/docs/CS/AI/LLM/Agent/Theory/Paradigm.md)（三种组织方式与最小 loop） |
| Tools | 模型可调用的具体能力：读文件、搜索、执行命令、调 MCP | 以为 Tool 承担「怎么做」 | [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) 的 Tool 一节；协议面在兄弟目录 Protocol |
| Memory | 管理每轮 Context 的读写：短期压缩、长期记忆、共享与隔离 | 以为必须用向量数据库 | [Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) 专页 |
| Harness | 基础设施：执行调度、错误处理、权限、上下文管理、恢复 | 以为组件越多越好 | [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) |
| Skill（Harness 侧） | 可复用的方法打包成目录，按需加载；组织 Tools 与 Memory 怎么用 | 以为是一次性提示词，或第五个组件 | [Skill](/docs/CS/AI/LLM/Agent/Theory/Skill.md) |

两个常被当成第五、第六组件的东西——**上下文压缩**与**权限与沙箱**——其实是 Harness 内部的两块专项机制：前者管「认知」层，后者管「行动」层。最容易放错位置的是 **Skill**：它不在四组件里，而是 Harness 侧的能力封装机制，属于「Tools 与 Memory 怎么被组织起来」，不是第五个组件。判断一个 Agent 产品的成熟度，看的也不是「有没有规划功能」，而是**压缩策略、权限粒度、恢复语义**这三项做得对不对。

## Landscape at a Glance

先看地图再进正文：左边是机制，中间是这些机制在产品里的落地，右边是从产品里长出的演进方向。

<div style="text-align: center;">

![Agent 子树地图](./img/agent-hub-map.svg)

</div>

<p style="text-align: center;">图 1. Agent 子树地图：Theory 沿循环层层展开为「Loop 与组织（含多 Agent 与多模态）/ Harness 与安全边界 / 上下文与记忆 / 评测与系统运行」，Product 收拢为五类实现，Practice 记录从产品里长出的自进化与开发方式；底部是一条由机制到产品的推荐阅读顺序。</p>

## Theory: Mechanisms and Boundaries

Theory 的各篇不是并列清单，而是沿着「一个循环怎么转 → 怎么协作 → 怎么不跑偏 → 怎么在约束里行动 → 上下文怎么活得更久 → 怎么证明它有效 → 怎么在系统里运行」层层展开。每篇都指向一个可操作的判断，而不是名词解释。

### The Loop and Its Organization

**[Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md)** 是总纲。它给出定义（能调用工具的循环系统）与四构成，并把常见组织模式收成一张地图：ReAct、Plan-and-Execute、Reflection、Multi-Agent、Human-in-the-Loop、SubAgent。两条提醒最值钱：不要过早引入 Multi-Agent——一个强大的单 Agent 往往比多个简单 Agent 协作更稳定、更省钱；Reflection 不是第四个循环，而是套在循环外的一层迭代。

**[Paradigm](/docs/CS/AI/LLM/Agent/Theory/Paradigm.md)** 把循环内部拆开讲：同一组 Reason-Act-Observe，ReAct 每步重新决策（走一步看一步）、Plan-and-Execute（文中也称 Plan-and-Solve）先一次性产出完整计划再执行、Reflection 在任务后追加「执行-反思-优化」。三种范式的提示词协议、文本解析的漏洞、循环安全阀（步数上限、重复检测、收敛判断）、代价与选型都在那篇；它的落点是一个零依赖的 TypeScript 最小 Agent Loop——看清楚框架只是在十几行循环上加重试、观测、权限与压缩。

### Multi-Agent and Delegation

**[MultiAgent](/docs/CS/AI/LLM/Agent/Theory/MultiAgent.md)** 把「不要过早引入 Multi-Agent」展开成一套可判断的工程语言。它区分三种形状：**树**（主从委派、独立上下文、摘要回传）、**看板加邮箱**（成员独立会话，状态外置到共享任务板，靠乐观锁与 `blockedBy` 推进）、**交接 / 协议**（跨进程、跨厂商与 A2A）。为什么拆通常只有三个正当理由：上下文隔离、并行吞吐、专项分工与模型路由；拆开后的难点在状态一致性、权限不天然继承、深度与并发准入、孤儿回收与同预算评测。产品对照覆盖 Claude Code、Codex、DSH、AgentScopeJava、cc-haha、OpenClaw、MiniMax Code 与 Hermes 的不同取舍。

### Harness and Guardrails

**[Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md)** 是四组件里最容易被误解的一个：**Harness 不是「越多越好」，而是对模型能力缺口的补偿面**。模型每强一分，曾经必需的组件就该抽掉一层——照抄别人的组件清单不会让 Agent 变强，反而可能在长任务里拖后腿。文章从 Agent 的四种失效模式出发，讲 Harness 做什么（三层职责、八项共性）、何时该加与何时该拆、Runtime / Framework / Harness 三层分工，以及 Prompt Engineering → Context Engineering → Harness Engineering 三个工程层次的递进；最后以 Codex 作为生产级标本。

**[Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md)** 讲「能不能动、动了要不要问」。核心结论是**沙箱与权限是两层不同的东西**：沙箱管「能不能」（OS 强制，Seatbelt / bubblewrap / Landlock+seccomp），权限管「该不该」（进程判定，deny → ask → allow），失败必须 fail-closed。跨产品迁移最容易踩三个坑：各家默认值差异大到危险（Claude Code 沙箱默认关闭、OpenCode 默认更开放、Cline `--auto-approve` 命令行默认 true，而 Codex 与 DSH 默认保守）；OpenCode 是「最后匹配者胜」而 Claude Code 是固定顺序判定，规则优先级模型正好相反；本地 Agent 的防线构建者和绕过者是同一个人，企业管控必须落在 managed settings 这类强制层，而不能指望默认配置。

**[Skill](/docs/CS/AI/LLM/Agent/Theory/Skill.md)** 解决「一段流程在三个项目里各贴一遍给 AI」。要点在成本与协议：skill 正文一旦加载就跨轮持续占用上下文，每个 skill 的 description 还会进每轮上下文，装太多等于持续付费；规范字段只有 6 个而 Claude Code 本地额外接受一批字段；`allowed-tools` 写成下划线静默失效不报错，个人 skill 会覆盖项目 skill（Enterprise > Personal > Project），Codex 在 skill 描述超过上下文窗口 2% 时会静默省略部分 skill——表现就是「装了却不触发」。

### Security and Trust

**[Security](/docs/CS/AI/LLM/Agent/Theory/Security.md)** 是 Agent 的威胁模型专页：先列清资产、攻击者、入口与信任边界，再对齐 OWASP Agentic Top 10 的十类风险，最后把防线落到内容、权限、执行、数据与凭据、记忆、供应链与观测恢复七层。核心判断有三条：提示注入不可能靠提示词防住，权限与沙箱只能限制爆炸半径；最有效的架构约束是拆掉 lethal trifecta（私密数据、不可信内容、对外通信不要同时出现在同一个可行动上下文里）；记忆、子 Agent 与扩展供应链都是新的信任边界，安全能力必须用攻击用例与任务效用一起回归。产品机制与 [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md)、[Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) 的 Attack Surface、[Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md) 的回放记录互相咬合。

### Context and Memory

**[Compaction](/docs/CS/AI/LLM/Agent/Theory/Compaction.md)** 讲长会话怎么在窗口耗尽前活下来。最反直觉的地方在代价结构：压缩不是免费的，而是拿「模型对原始上下文的可见性」换「更长的会话时长」。骨架是六件事：触发阈值（几乎全是 token 预算，而不是「最近 N 轮」）、保留什么、摘要由谁生成（基本都要额外调一次 LLM）、能否恢复（原文通常还在盘上，但模型几乎取不回）、失败怎么处理、以及与 KV / prefix cache 的交互（各家在压缩过程中刻意保缓存）。文末附各厂商实现对比与陷阱清单，其中包括官方承认的压缩后能力下降。

**[Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md)** 与 Compaction 是一对：Compaction 管短期记忆怎么挤出窗口，Memory 管跨会话的长期记忆怎么写进去、读出来、分得清归属。最反直觉的是问题定义——**记忆不是数据库，而是「写什么、何时写、记在谁名下、读之前按什么过滤」一组策略**；短期 / 长期 / 共享是三种生命周期与隔离维度。页面覆盖了架构谱系（OS 式分页、分层、抽取式事实、时序知识图谱、链接笔记、文件式）、写路径（写决策、提炼、合并、冲突消解与时间有效性、归属）、读路径（注入 vs 召回、检索机制、先过滤再排序）、三层隔离（工作空间 → 记忆空间 → Scope × Metadata）、多 Agent 共享记忆、遗忘与评测、攻击面与成本。两条硬规则：过滤必须发生在检索阶段；删会话不等于删记忆。

### Evaluation and Regression

**[Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md)** 回答「怎么证明这个 Agent 真的更好」。评测单元是轨迹加环境终态，而不是最终回复；能力用 `pass@k` 看上限，可靠性用 `pass^k` 看同一任务重复 k 次全成的比例；判分优先用测试与执行结果，LLM-as-Judge 与 Agent-as-Judge 要有 rubric 与人工校准；公开基准（SWE-bench、Terminal-Bench、GAIA、WebArena、OSWorld、τ-bench、AgentDojo 等）只当参照系，因为分数是模型 × harness × 环境 × 预算的乘积。页面还给出评测集三分、同预算比较、失败归因与 CI 闭环，并把 [Self-Evolving](/docs/CS/AI/LLM/Agent/Practice/Self-Evolving.md) 的评测体系接回通用方法。

### Production Runtime

**[Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md)** 讲怎么观测一个会自己决策的循环。最反直觉的是主数据结构的选择：观测的基础不是 trace 而是**回放记录**——模型决策不可复现，就必须完整记录 I/O，而这份记录恰好就是崩溃恢复需要的那份。它与传统服务可观测性有四点根本差异（非确定性主体、遥测自激、观测数据即用户代码、观测面不能绕过权限），并从 Codex 的 OTel 实现提炼出「四种失效模式 → 必须可见的信号」与设计检查单。

**[Cloud](/docs/CS/AI/LLM/Agent/Theory/Cloud.md)** 讲代码不在本机执行之后多出来的那一层：控制面、推理面、执行面三平面怎么分工，执行环境怎么当版本化产物管理，为什么网络策略就是权限模型、凭据要由 broker 发放而不是发到执行环境里，以及「产物是 Pull Request 而不是文件系统」这条接口约定。后半篇拆托管模式的实现难题：一次会话的八个阶段、执行面是进程服务器、重连是序列问题、存活与僵尸会话、冷启动靠快照、能力协商代替版本钉死，以及哪些部分仍然闭源、什么场景该选自托管。

### Multimodal and Interaction

**[Multimodal](/docs/CS/AI/LLM/Agent/Theory/Multimodal.md)** 补上屏幕、图像与语音进入循环后的变化：观测从文本 token 变成截图、UI 树与音频流，动作从文本变成坐标点击、键盘输入、说话与打断。两条主线是 Computer Use（三层运行时、接地与每步验证、屏幕内容按不可信输入处理）与 Realtime Voice（管线式 vs 端到端全双工、turn-taking 状态机、打断与重连、端到端延迟预算）；同时讨论截图与录音的隐私分级、媒体处理沙箱，以及 OSWorld / WebArena / ScreenSpot-Pro 等评测面。产品侧对应 cc-haha 的 Computer Use、OpenClaw 的 Media、AgentScope 的 Realtime / VoiceStack、Pi 的 AuthAndImages 与 Hermes 的视觉/语音 toolset。

## Product: Implementations

编程 Agent 是这层最成熟的产品形态；把通用框架、桌面工作台与个人助手并排看，差异比想象中大——**不在「谁更强」而在架构选择**：内核用什么语言、循环与权限放在哪、上下文与恢复怎么实现、扩展面朝谁开放。每个家族都是「枢纽主文件（架构与取舍）+ 机制分册（按子系统深挖）」的结构，版本基线与核实口径写在各自枢纽顶部。

| 家族 | 定位与形态 | 内核与架构主线 | 枢纽里先读什么 |
| :--- | :--- | :--- | :--- |
| [Claude Code](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/ClaudeCode.md) | Anthropic 官方终端编码 agent；TUI / 桌面 / IDE / Web / SDK 共享同一 harness | Bun 编译的闭源核心 + 开源治理边缘（类型契约、官方 mod、hook 洋葱链、五层 tier）；本地 / 云 / 遥控只换执行位置 | Architecture、The Hook Onion、Tiers Are An Authority Order |
| [Codex](/docs/CS/AI/LLM/Agent/Product/Codex/Codex.md) | OpenAI 编码 agent；CLI / IDE / 桌面 / 云共用同一 Rust 内核 | Rust workspace；Session-Turn-Item 数据模型；接单 → 采样 → 并发工具 → 审批 fail closed → 事件流 → Rollout 落盘 | Architecture、Crate Map、Session / Turn / Item |
| [cc-haha](/docs/CS/AI/LLM/Agent/Product/CcHaha/CcHaha.md) | 本地优先桌面 AI Agent 工作台（开源复刻，学习用途） | Electron 主进程 spawn 合并 sidecar → 本地 HTTP + WebSocket 服务 → 每会话一个 CLI 子进程；一服务多客户端 | Architecture、The Launch Chain、The Local Server |
| [OpenCode](/docs/CS/AI/LLM/Agent/Product/OpenCode/OpenCode.md) | 开源、模型无关的编码 agent；TUI / Web / IDE / SDK 都是本地服务客户端 | Effect HTTP 服务 + 每目录 Instance + 两套运行时并存；TUI 默认走 in-process RPC | Architecture、Two Runtimes、Comparison with Claude Code |
| [Pi](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md) | 极简可扩展的终端编码 agent；默认 4 个工具 | TypeScript monorepo；两层协作循环 + 会话树 + Agent Skills + project trust 分级 | Architecture、Two-Layer Collaboration Loop、Subsystem Notes |
| [MiniMax Code](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/MiniMaxCode.md) | MiniMax 开源的终端编码 agent（MIT） | 三个入口共用一个进程内 runtime；Turn 租约栅栏 + 能力版本租约 + canonical history durable commit | Architecture、One Host Three Frontends、The Turn Is the Unit of Work |
| [DSH](/docs/CS/AI/LLM/Agent/Product/DSH/DSH.md) | DeepSeek 的「一切皆插件」AI 编程 Agent harness | Cordis 元内核 + profile / bundle / patch 装配 + append-only Session 日志作为唯一上下文来源 | Architecture、The Kernel: Cordis、The Session Log |
| [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md) | 本地优先的个人 / 团队 AI 助手网关（不面向写代码） | 单端口 Gateway 作控制平面 + 渠道 / 账户 / 群组路由到隔离工作区 + 多 agent；TypeScript、SQLite | Architecture Map、How to Read the Subsystem Notes |
| [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md) | Nous Research 开源（MIT）的自进化个人 AI agent | 同一 core 跑 CLI / TUI / 桌面 / 网关；跨会话沉淀记忆与 Skill；background_review 复盘 + curator | Architecture、Positioning and Boundary |
| [AgentScope](/docs/CS/AI/LLM/Agent/Product/AgentScope/AgentScope.md) | 阿里开源的通用 Python Agent 框架 | 单一 Agent 类合并 Framework 与 Harness；ReAct 循环 + 中间件 + 权限引擎 + 结构化压缩 + workspace 沙箱 + Agent Service | Architecture Overview、How to Read the Subsystem Notes |
| [AgentScopeJava](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md) | 同族不同语言的独立 Java 框架（非 Python 版移植） | ReActAgent + HarnessAgent 两层；core / harness / service 分层；Reactor 响应式；托管会话与多 Agent Team | Architecture Overview、Two Agent Classes One Loop |

### Vendor-Bound Coding Agents

**[Claude Code](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/ClaudeCode.md)** 与 **[Codex](/docs/CS/AI/LLM/Agent/Product/Codex/Codex.md)** 都绑定单一模型厂商（Anthropic / OpenAI），但做法几乎正相反：

- Claude Code 是「**闭源核心 + 开源治理边缘**」：核心 loop 是 Bun 编译的原生二进制，真正能源码级挖的是随包公开的类型契约 `claude-code.d.ts`、内置 mod 与 CHANGELOG；hook 不是附加功能而是中枢神经，tier 是权限顺序（prepend > user > append > builtin > core）而不是执行顺序，插件只能收紧不能放松。会话落 JSONL 支撑 rewind / resume / fork，改文件前有独立于 git 的 checkpoint。分册铺开权限、Hooks、Mods / ModInternals、Security、Memory、Subagents、Extensions、Observability、Headless。
- Codex 是**全源码可读的 Rust harness**：一张 crate 分工图加 Session-Turn-Item 数据模型，主链路是接单 → 反复采样 → 并发执行工具 → 审批按需挂起（fail closed）→ Item 事件流推给 UI → Rollout 落盘可恢复。注意本库有两套 Codex 笔记：本目录 `Product/Codex` 是按 Turn / Tools / Approval / Sandbox / AppServer / Extensions / MultiAgent 组织的家族分册（基于较早、111 个 crate 的快照）；[AI/Codex](/docs/CS/AI/Codex/Codex.md) 是按 v0.167.0（133 个 crate）沿会话循环、工具、沙箱、多 Agent、Code Mode、记忆、插件、可观测、持久化、认证、exec-server、TUI 重写的源码级分册，覆盖更全、基线更新——读 Codex 建议先读后者，前者保留作同层产品对照。

### Coding Agent Harnesses

**[OpenCode](/docs/CS/AI/LLM/Agent/Product/OpenCode/OpenCode.md)** 与 **[Pi](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)** 是模型无关路线的两个代表，一个把内核做成客户端 / 服务器，一个把能力做减法：

- OpenCode 的内核是本地 HTTP 服务，TUI / Web / IDE / 桌面 / SDK 都只是客户端；TUI 默认不开 TCP 端口，而是走 in-process RPC；当前版本是「迁移中的架构」，V1 与 V2 两套实现并存；权限规则是 last-match-wins，与 Claude Code 的固定顺序相反；2.0 是独立主版本线（1.x 不会被常规更新推到 2.x）。枢纽里另有与 Claude Code 的逐项对照和选型建议。
- Pi 的口号是 minimal、extensible：默认只启用 read / bash / edit / write 四个工具，sub-agent、plan mode 等一律不带，需要就装包或写扩展；仓库是锁步发布的 TypeScript monorepo，会话是树（fork / 分支），技能走 Agent Skills 规范，project trust 分级决定能否加载项目级配置；支持 interactive / print / json / rpc 四种模式与数十个 provider。已按 **v1.10.0**（commit `23b38e60`）拆成枢纽 + 30 个专题页（共 31 册）：Chord 拆四册（概念 / Runtime / Store / Remote）、Durable 四层可替换架构、Env 内容寻址 daemon、Packages 装包生命周期、CodeMode 的 QuickJS 沙箱、Providers 的 44 条目录与订阅 OAuth，另有 SessionRuntime / Configuration / ModelResolution / ModesAndRpc 四册实现层与 StreamNormalization / AuthAndImages / Evals / ExperimentalApps 四册协议生态；`dot` 图全部换成手绘 SVG（12 张）。
- **[MiniMax Code](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/MiniMaxCode.md)** 把三个入口（TUI / exec / ACP）收进同一个进程内 runtime，不绕 HTTP/RPC；维护 Turn 租约栅栏、能力版本租约（模型这一轮看到的工具视图被钉住，新版本只给后续 Turn）与 canonical history 的 durable commit；agent 内核 vendored 自 Pi；v2 沙箱默认只注册 macOS 后端。
- **[DSH](/docs/CS/AI/LLM/Agent/Product/DSH/DSH.md)** 走「一切皆插件」：连驱动 Agent 的主循环都只是默认插件之一；Cordis 元内核按 profile / bundle / patch 叠出插件图；一份 append-only Session 日志是模型上下文、崩溃恢复、fork 与回放的唯一坐标；换 provider 走能力 seam 而不改 loop。注意 npm 上已有更新版本，而笔记的逐字片段都锚定 rc.3。

### Desktop Workbench

**[cc-haha](/docs/CS/AI/LLM/Agent/Product/CcHaha/CcHaha.md)** 是 Claude Code 的开源复刻加 Electron 桌面工作台：内核复用 Claude Code 的 harness，桌面外壳把多会话、项目、权限、Diff、Computer Use、IM 接入、H5 远控、计划任务与模型配置收进一个 GUI。架构上要记住它不是 UI 直连 CLI：Electron 主进程 spawn 合并的 sidecar → 本地 HTTP + WebSocket 服务 → 每个会话一个 CLI 子进程，是**一个本地服务多个客户端**——终端是单进程单会话，桌面是一服务多客户端。源码级机制分册按进程拓扑（[RuntimeTopology](/docs/CS/AI/LLM/Agent/Product/CcHaha/RuntimeTopology.md)）、本地服务与鉴权门（[SidecarServer](/docs/CS/AI/LLM/Agent/Product/CcHaha/SidecarServer.md)）、线协议、会话循环、上下文压缩、工具契约、权限判定、多 Agent 任务模型、持久化与遥测展开。⚠️ 它基于泄露的 Claude Code 源码修复而来，仅作技术架构记录，不适合生产环境或企业合规场景。

### General-Purpose Frameworks

**[AgentScope](/docs/CS/AI/LLM/Agent/Product/AgentScope/AgentScope.md)**（Python）是这一层里少见的通用 Agent 框架：从 v2.0 起把 Framework 与 Harness 合并进单一 `Agent` 类——内置 ReAct 循环、hook 中间件、权限引擎、结构化上下文压缩与运行时状态注入，往下有工具 / workspace 沙箱 / RAG / Skill，往上附带 FastAPI Agent Service（多租户、频道接入、Hub、调度）。分册覆盖 AgentLoop、Middleware、Tool、Context 与压缩、Workspace / Sandbox、RAG、Skill、Model、Realtime、Pipeline、App、TUI、Memory，均以 v2.0.11 重核，并附旧基线的 Corrections 表。

**[AgentScopeJava](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md)** 与它是同族不同语言的两个独立框架（JDK 17+ / Reactor 响应式），不是 Python 版的绑定或移植：API、消息模型、持久化与沙箱选型都是独立设计。Java 版拆成 `ReActAgent`（基础循环）与 `HarnessAgent`（工程能力装配），往上是 core / harness / service 三层与 Spring Boot starters，把**分布式与长运行**做成一等目标：托管会话状态存储（版本 CAS 加 append-only transcript）、Workspace（文件系统模式 × 沙箱后端 × IsolationScope 三维）、Skill 四层合成与市场、SubAgent 三态、Team 看板与邮箱；枢纽里另有与 Python 版的对照。

### Personal Assistant Gateways

**[OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)** 与 **[Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md)** 不服务写代码，而是本地优先的个人 / 团队 AI 助手：

- OpenClaw 是 terminal-first 的助手平台：本地常驻的单端口 Gateway 做控制平面，把入站消息按渠道 / 账户 / 联系人 / 群组路由到互相隔离的 Agent 工作区，每个人设、记忆、文件与上下文完全隔离；支持个人安装与共享 Gateway 两种形态。贯穿全栈的主线是 run authority / live authority——执行前先认领权限、副作用前再校验；可选能力一律下沉到插件、skills、channels、apps。
- Hermes 是 Nous Research 开源（MIT）的自进化个人 agent：同一套 core 跑 CLI / TUI / 桌面 / Web / ACP 与数十个平台的消息网关，跨会话持续沉淀记忆与 Skill。三条设计铁律：每会话 prompt 缓存神圣不可侵犯（中途注入只走 user message 或 tool result）；核心窄腰、能力按 ladder 外移；表面能力属于会话而不属于进程。Evolve 三件套是 background_review 复盘、curator 管 Skill 生命周期、memory_provider 加 FTS5 召回。

### Cross-Product Comparisons

选型前值得先看两篇横向对照：[OpenCode 与 Claude Code 的对照表](/docs/CS/AI/LLM/Agent/Product/OpenCode/OpenCode.md?id=comparison-with-claude-code) 把客户端架构、模型绑定、规则文件兼容性与扩展方式逐项并列；[cc-haha 的三向对照](/docs/CS/AI/LLM/Agent/Product/CcHaha/Comparison.md) 把 Claude Code / OpenCode / cc-haha 的开源路线、内核形态、权限模型、多 Agent 编排、Computer Use、MCP / Skill 与 IM / 远控逐项对比。各产品枢纽里还有 AgentScope 与 LangChain / LangGraph、AgentScopeJava 与 Python AgentScope 等对照小节。

## Cross-Product Themes

把各家族并排读，会看到几条收敛的共识和仍然分歧的取舍。它们比单个产品的功能清单更能说明这一层在往哪走：

| 主题 | 各家的共同做法 | 仍然分歧的地方 |
| :--- | :--- | :--- |
| 内核 | 都是一个 agentic loop：模型决定下一步，外层执行工具并把观测回灌 | 循环闭源可拦截（Claude Code）还是全源码可读（Codex / DSH / Pi）；单进程还是客户端 / 服务器（OpenCode / cc-haha） |
| 会话与恢复 | 会话落盘为可回放记录：JSONL / rollout / append-only 日志 / 会话树，支撑 resume、rewind、fork | 记录粒度是消息、Turn 还是 Item；fs checkpoint 与日志谁做真相；压缩后的历史是否可恢复 |
| 权限与沙箱 | 两层分开：OS 强制沙箱加应用层权限判定；失败默认拒绝 | 默认档位差异大（保守 vs 自动放行）、规则优先级模型相反、企业管控是否可被用户配置覆盖 |
| 安全与信任（[Security](/docs/CS/AI/LLM/Agent/Theory/Security.md)） | 权限双层加失败默认拒绝；记忆召回带来源与时效、按不可信输入对待；云端用网络策略隔离执行面 | prompt injection 的防线落在权限、hook 还是模型层；审计默认开还是 consent 门控；记忆投毒怎么验签 |
| 上下文与压缩 | 阈值以 token 预算计，摘要通常额外调一次模型，压缩时尽量保 prefix cache | 保留策略、回收旧工具输出还是总结对话、压缩失败如何回滚 |
| 扩展面 | 命名收敛到 MCP / Skills / Plugins / Hooks / Subagents / Commands | 扩展的权限边界：插件能否改核心对象、hook 能拦截到多细 |
| 多 Agent（[MultiAgent](/docs/CS/AI/LLM/Agent/Theory/MultiAgent.md)） | SubAgent 用于上下文隔离与并行；团队形态配任务板 / 邮箱 / 消息 | 是否值得上 Multi-Agent（主流建议：不要过早引入）；隔离靠上下文、进程还是 VM |
| 记忆 | 文件优先与托管记忆库并存；写入从实时写转向离线提炼与合并 | 召回靠索引、关键词、向量还是 LLM 选文件；隔离做到目录还是租户加 Scope × Metadata |
| 模型绑定 | 绑定单一厂商或做 provider 抽象解绑，两条路线都活得很好 | 网关与鉴权复杂度、上下文缓存收益、切换成本 |
| 评测与回归（[Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md)） | 评测被视为上线前提（Self-Evolving 称「没有评测就没有进化」），部分产品已有独立评测分册（Pi 的 Evals） | 没有统一 harness：换判分器与配置能差几十点，公开榜单常为厂商自测；记忆、安全、成本各需自己的指标 |

## Practice: Where the Architecture Evolves

**[Self-Evolving](/docs/CS/AI/LLM/Agent/Practice/Self-Evolving.md)** 问的是「一次会话里的经历，能不能沉淀成下次可用的能力」。它把进化分成三条路径（上下文 / 记忆进化、结构进化、参数进化），配上一套评测体系（没有评测就没有进化）、Agent CI/CD 与人的校准位置；结论很诚实：自进化不是自动改代码，而是一条要过评测、门控、灰度、监控、回滚的 CI/CD 流水线，而且闭环存在不等于每次循环都会变好，并列出五类不能永久交给 Agent 的决策。

**[Hermes](/docs/CS/AI/LLM/Agent/Practice/Hermes.md)** 是这条路的完整落地标本：三层记忆、Periodic Nudges 后台复盘、Autonomous Skill Creation 让 Agent 自建 Skill，同时是理解 Harness 工程的具体实例。它和 [Product/Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md) 是同一对象的两面——Practice 这篇讲机制与自进化，产品家族那篇讲源码级实现（且基线更新，配置数字以产品家族为准）。

**[Vibe](/docs/CS/AI/LLM/Agent/Practice/Vibe.md)** 记录这层工具对开发方式本身的反向影响：从 Karpathy 2025-02 提出的「氛围编程」，到 2026-02 他本人判定它 passé 并改推 agentic engineering，再到 SDD（规范驱动开发）成为严肃工程的答案。它订正了一个常见误解——原教旨版 vibe coding 是「不读 diff、只适合扔掉级项目」，把这种纪律用到生产系统上才是风险来源；真正要讨论的是：代码产出变便宜之后，人的注意力该放在意图、约束与验收上，并把这些固定成 spec。

## Coverage Map

把整个子树的主题按维度过一遍，看清每个维度落在哪、由哪篇负责：

| 维度 | 主要覆盖位置 | 现状 |
| :--- | :--- | :--- |
| 循环、范式与四组件 | [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md)、[Paradigm](/docs/CS/AI/LLM/Agent/Theory/Paradigm.md) | 成体系：定义、六种模式、三种范式与最小实现 |
| Harness 工程 | [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) 加各产品枢纽的 Architecture | 成体系：抽象在 Theory，落地看 Product |
| 权限、沙箱与安全 | [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md)、[Security](/docs/CS/AI/LLM/Agent/Theory/Security.md)、[Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) 的 Attack Surface、[Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md) | 成体系：权限与沙箱机制在 Permission，威胁模型、攻击分类与防线在 Security，记忆与观测面各有专项 |
| 上下文与记忆 | [Compaction](/docs/CS/AI/LLM/Agent/Theory/Compaction.md)、[Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) | 最厚：写读路径、隔离、遗忘、评测、架构谱系都有 |
| 多 Agent 与协作 | [MultiAgent](/docs/CS/AI/LLM/Agent/Theory/MultiAgent.md)、各产品的 Subagent / Team 分册 | 成体系：三种形状、任务板与邮箱、准入与权限、失败模式、产品对照；A2A 协议在兄弟目录 Protocol |
| 评测与回归 | [Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md)、[Memory Evaluation](/docs/CS/AI/LLM/Agent/Theory/Memory.md?id=memory-evaluation)、[Self-Evolving](/docs/CS/AI/LLM/Agent/Practice/Self-Evolving.md) 的评测体系、Pi 的 Evals | 成体系：轨迹与环境终态、pass@k / pass^k、判分方法、公开基准、可复现与 CI 闭环 |
| 云端与执行面 | [Cloud](/docs/CS/AI/LLM/Agent/Theory/Cloud.md)，OpenClaw / cc-haha 的 Gateway 与部署页 | 成体系：控制 / 推理 / 执行三平面 |
| 多模态与交互面 | [Multimodal](/docs/CS/AI/LLM/Agent/Theory/Multimodal.md)、cc-haha 的 Computer Use、OpenClaw 的 Media、AgentScope 的 Realtime / VoiceStack | 成体系：感知与接地、全双工语音、隐私与信任、评测；产品侧面在各分册 |
| 产品实现 | Product 下各家族枢纽与机制分册 | 成体系：每个家族都有版本基线与源码级分册 |
| 演进与开发方式 | [Self-Evolving](/docs/CS/AI/LLM/Agent/Practice/Self-Evolving.md)、[Hermes](/docs/CS/AI/LLM/Agent/Practice/Hermes.md)、[Vibe](/docs/CS/AI/LLM/Agent/Practice/Vibe.md) | 成体系 |

四个专题缺口——威胁模型、多 Agent 理论、通用评测与 benchmark、多模态与交互面——现在分别落在 [Security](/docs/CS/AI/LLM/Agent/Theory/Security.md)、[MultiAgent](/docs/CS/AI/LLM/Agent/Theory/MultiAgent.md)、[Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md) 与 [Multimodal](/docs/CS/AI/LLM/Agent/Theory/Multimodal.md)。子树内剩下的边界主要是与邻居目录的分工：A2A 等协议规范在 Protocol，模型训练与推理在 Model，RAG 在 `AI/RAG.md`。

## Reading Paths

按目的选路线，不必从第一行顺读到最后一篇：

1. **第一次接触 Agent**：从 [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) 建立「循环 + 四构成」的骨架 → [Paradigm](/docs/CS/AI/LLM/Agent/Theory/Paradigm.md) 看三种范式并读一遍最小 TypeScript Agent Loop → 回到 [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) 理解「为什么会有框架」。读完能回答：Agent 与 Chatbot 的本质差别是什么，框架在十几行循环上到底加了什么。
2. **要自研或改造 Harness**：按 [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) → [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md) → [Security](/docs/CS/AI/LLM/Agent/Theory/Security.md) → [Compaction](/docs/CS/AI/LLM/Agent/Theory/Compaction.md) → [Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) → [Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md) → [Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md) → [Cloud](/docs/CS/AI/LLM/Agent/Theory/Cloud.md) 的顺序读，再挑两三个产品家族做架构对照（Codex 读全源码、Claude Code 读治理边缘、OpenCode 读客户端 / 服务器、DSH 读插件装配）；需要多 Agent 时补 [MultiAgent](/docs/CS/AI/LLM/Agent/Theory/MultiAgent.md)。读完能回答：哪些能力是必需的、哪些随模型变强该拆掉、权限与压缩该怎么落、怎么证明改完更好。
3. **做产品选型**：先看 [Product: Implementations](#product-implementations) 的对照表与 [Cross-Product Themes](#cross-product-themes) → 进入候选产品枢纽的 Introduction、Architecture 与 Comparison → 需要多端、远程或团队协作时补 [Cloud](/docs/CS/AI/LLM/Agent/Theory/Cloud.md) 与 OpenClaw / cc-haha 的 Gateway、多客户端设计。读完能回答：哪条路线的约束与你的部署形态一致。
4. **企业落地与安全**：先读 [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md) 与 [Security](/docs/CS/AI/LLM/Agent/Theory/Security.md) 的威胁模型，再读 [Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) 的隔离模型、[Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md) 的安全与回归、[Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md) 的审计，以及 [Cloud](/docs/CS/AI/LLM/Agent/Theory/Cloud.md) 的网络策略与凭据发放，最后看 OpenClaw / Claude Code 的安全分册。读完能回答：谁有权管 Agent、出了问题怎么回溯、用户数据放在哪、被注入后最多能造成多大破坏。
5. **要上多 Agent / 团队协作**：[MultiAgent](/docs/CS/AI/LLM/Agent/Theory/MultiAgent.md) → [DSH SubagentTeam](/docs/CS/AI/LLM/Agent/Product/DSH/SubagentTeam.md) / [AgentScopeJava Team](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Team.md) / [ClaudeCode Subagents](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/Subagents.md) / [Codex MultiAgent](/docs/CS/AI/LLM/Agent/Product/Codex/MultiAgent.md) / [CcHaha AgentTeams](/docs/CS/AI/LLM/Agent/Product/CcHaha/AgentTeams.md) → 跨边界协作再读 [A2A](/docs/CS/AI/LLM/Protocol/A2A.md)。读完能回答：该用树、看板还是交接，状态与权限放哪，怎么防止失控扇出与成本爆炸。
6. **做 Computer Use / 语音 / 多模态**：[Multimodal](/docs/CS/AI/LLM/Agent/Theory/Multimodal.md) → [cc-haha ComputerUse](/docs/CS/AI/LLM/Agent/Product/CcHaha/ComputerUse.md) / [OpenClaw Media](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Media.md) / [AgentScope Realtime](/docs/CS/AI/LLM/Agent/Product/AgentScope/Realtime.md) 与 [VoiceStack](/docs/CS/AI/LLM/Agent/Product/AgentScope/VoiceStack.md) → [Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md) 里的 OSWorld / WebArena / grounding 评测。读完能回答：观测怎么表示、动作怎么验证、语音时延与打断怎么测、截图与录音怎么管。
7. **关心演进方向**：[Self-Evolving](/docs/CS/AI/LLM/Agent/Practice/Self-Evolving.md) → [Practice/Hermes](/docs/CS/AI/LLM/Agent/Practice/Hermes.md) → [Product/Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md) → [Vibe](/docs/CS/AI/LLM/Agent/Practice/Vibe.md)。读完能回答：自进化卡在哪几道闸门、人不可让渡的决策有哪些、规范驱动开发把什么留给了人。

## Boundaries with Neighbor Topics

这个目录只装「包裹模型的那层」。遇到下面这些主题，去对应的邻居页：

- **工具调用协议**（Tools / MCP / A2A）在兄弟目录 Protocol：这里讲怎么用工具，不讲协议规范本身。
- **模型与定价、上下文窗口、部署推理**归模型总览（`LLM/Model/`），Agent 各篇只引用它们的结论。
- **提示词工程**见 [Prompt](/docs/CS/AI/Prompt.md)；**检索增强生成**见 [RAG](/docs/CS/AI/RAG.md)——RAG 补的是外部知识，记忆沉淀的是交互经历。
- **可视化应用开发平台**（Dify、Coze 等）在 Platform；**代码框架**（LangChain / LangGraph 等）在 LangTool，它们与 Agent 产品的分工见 LLM 篇的目录分类。
- **Codex** 另有一套按 v0.167.0 重写的源码级分册在 `AI/Codex/`，与本目录 `Product/Codex` 并存，阅读时以较新的 v0.167.0 那套为主。

## Links

- [LLM](/docs/CS/AI/LLM/LLM.md)
- [AI](/docs/CS/AI/AI.md)
- [模型总览](/docs/CS/AI/LLM/Model/Overview.md)
- [Tools](/docs/CS/AI/LLM/Protocol/Tools.md)
- [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)
- [A2A](/docs/CS/AI/LLM/Protocol/A2A.md)

## References

1. [Building effective agents](https://www.anthropic.com/research/building-effective-agents)
2. [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
3. [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
4. [Cognitive Architectures for Language Agents](https://arxiv.org/abs/2309.02427)
