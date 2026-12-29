## Introduction

`Agent/` 装的是**包裹模型的那层东西**——让只会输出 token 的模型能在真实环境里执行、持久记住、并且会自我纠错。LLM 的局限（只会说不会做、没有记忆、知识截止、不会规划）都指向同一个结论：缺的不是更多参数，而是这层架构。

这个目录按**「机制 → 产品 → 演进」**组织，按读者要回答的问题划分：**Theory** 回答一个 Agent 靠哪些机制转起来、又在哪些地方失效；**Product** 看真实产品在具体约束下怎么取舍；**Practice** 看这层架构往哪走、开发方式怎么变。三层的稳定性不同——Theory 的概念与边界最耐时间，Product 会随版本迭代，Practice 探索方向——所以先把不易变的机制读明白，再拿产品当约束下的实现样本。

读这个目录最容易犯的错，是把它当成「哪个产品更强」的排行榜。这里关心的不是榜单，而是**同一套循环在不同约束下被做成了什么形状**：谁被权限与沙箱卡住、谁被上下文窗口卡住、谁被组织管控卡住，由此长出来的架构差异才是笔记的主体。

## What Is Durable

AI 工具和框架的迭代速度非常快：模型代际、产品名称、框架 API、协议扩展与版本默认值，几个月就会换一轮。如果枢纽页按「当前有哪些产品 / 框架」来组织，读者很快就会读到一张过期的快照。因此这里不画 landscape 地图，而是先把**不随工具名字变化的问题**立起来：

| 不易变的根问题 | 为什么长期成立 | 先读哪里 |
| :--- | :--- | :--- |
| 循环怎样闭合 | 模型只负责下一步意图；执行、观察、停止、重试与恢复必须由外层系统负责 | [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) / [Paradigm](/docs/CS/AI/LLM/Agent/Theory/Paradigm.md) / [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) |
| 上下文怎样装下长任务 | 窗口再大也有限；信息会过期、会冲突、需要压缩与隔离 | [Compaction](/docs/CS/AI/LLM/Agent/Theory/Compaction.md) / [Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) |
| 行动怎样受控 | 能调用工具就产生副作用；权限、沙箱、失败关闭与审计不可省 | [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md) / [Security](/docs/CS/AI/LLM/Agent/Theory/Security.md) / [Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md) |
| 能力怎样接入与协作 | 工具调用从函数调用演化出 MCP / A2A 等协议，但发现、描述、调用、授权与隔离的问题不变 | 兄弟目录 [Protocol](/docs/CS/AI/LLM/Protocol/Tools.md)；本目录只保留设计原则 |
| 怎样证明系统变好 | 非确定性系统不能靠单条输出判断；要看轨迹、环境终态与可复现的回归 | [Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md) / [Self-Evolving](/docs/CS/AI/LLM/Agent/Practice/Self-Evolving.md) |
| 执行面放在哪里 | 本地、托管与自托管只改变边界和部件，不改变控制面 / 推理面 / 执行面的分工 | [Cloud](/docs/CS/AI/LLM/Agent/Theory/Cloud.md) |

产品与框架只是这些不变问题在特定约束下的**实现样本**：闭源还是开源、单机还是客户端 / 服务器、面向个人还是企业，决定了同一套循环被做成什么形状。所以读这个目录可以始终问三个问题：

- 它在解决上面哪一个根问题，边界条件是什么？
- 它的设计是被什么约束逼出来的：模型能力、权限、成本、部署形态，还是组织管控？
- 新出现的工具或框架，是旧机制的新实现，还是真的改变了某个边界？

一句话：**Theory 记录不易变的问题与边界，Product 记录约束下的取舍，Practice 记录架构往哪走**；产品版本清单会过时，这三类判断不会。

## What Is an Agent

LLM 本身只是「输入文本、输出文本」的对话模型；要让它去办事，缺的是五样东西：**行动能力**（Loop + Tools）、**任务组织**（Paradigm）、**记忆**（Compaction + Memory）、**外部事实**（RAG，不在本目录）以及**可控性**（Permission / Security / Evaluation / Observability / Cloud）。这五样收敛成四个核心组件，外加 Harness 侧的能力封装机制 Skill：

**AI Agent 是一个能调用工具的循环系统**。ReAct 循环四步——Reason（推理）→ Act（行动）→ Observe（观察）→ 回到下一轮 Reason——是所有 Agent 表面不同、底层一致的那层机制；循环强依赖两个条件：执行结果要作为 Context 喂回下一轮，循环与工具调用要有统一指挥官协调，由此引出 Memory 与 Harness 两个模块。

| 组件 | 是什么 | 最常见的误解 | 展开 |
| :--- | :--- | :--- | :--- |
| Loop | 调用模型 → 执行工具 → 观察结果，循环到任务完成 | 把「会调用工具」当成模型的能力 | [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md)（循环与模式地图）、[Paradigm](/docs/CS/AI/LLM/Agent/Theory/Paradigm.md)（三种组织方式与最小 loop） |
| Tools | 模型可调用的具体能力：读文件、搜索、执行命令、调 MCP | 以为 Tool 承担「怎么做」 | [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) 的 Tool 一节；协议面在兄弟目录 Protocol |
| Memory | 管理每轮 Context 的读写：短期压缩、长期记忆、共享与隔离 | 以为必须用向量数据库 | [Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) 专页 |
| Harness | 基础设施：执行调度、错误处理、权限、上下文管理、恢复 | 以为组件越多越好 | [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) |
| Skill（Harness 侧） | 可复用的方法打包成目录，按需加载；组织 Tools 与 Memory 怎么用 | 以为是一次性提示词，或第五个组件 | [Skill](/docs/CS/AI/LLM/Agent/Theory/Skill.md) |

两个常被当成第五、第六组件的东西——**上下文压缩**与**权限与沙箱**——其实是 Harness 内部的两块专项机制：前者管「认知」层，后者管「行动」层。最容易放错位置的是 **Skill**：它不在四组件里，而是 Harness 侧的能力封装机制，属于「Tools 与 Memory 怎么被组织起来」，不是第五个组件。判断一个 Agent 产品的成熟度，看的也不是「有没有规划功能」，而是**压缩策略、权限粒度、恢复语义**这三项做得对不对。

## Theory: Mechanisms and Boundaries

Theory 的各篇不是并列清单，而是沿着「一个循环怎么转 → 怎么协作 → 怎么不跑偏 → 怎么在约束里行动 → 上下文怎么活得更久 → 怎么证明它有效 → 怎么在系统里运行」层层展开。每篇都指向一个可操作的判断，而不是名词解释。各页的核实记录、与既有材料的纠错项和未确认项集中在 [Verification Notes](/docs/CS/AI/LLM/Agent/Theory/Verification.md)。

### The Loop and Its Organization

**[Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md)** 是总纲。它给出定义（能调用工具的循环系统）与四构成，并从控制回路角度解释循环为什么有效、上下文成本为什么随步数呈 $O(N^2)$ 增长、会在哪些地方失效，以及读一个真实 Agent 系统该问的五个问题；最后把常见组织模式收成一张地图：ReAct、Plan-and-Execute、Reflection、Multi-Agent、Human-in-the-Loop、SubAgent。两条提醒最值钱：不要过早引入 Multi-Agent——一个强大的单 Agent 往往比多个简单 Agent 协作更稳定、更省钱；Reflection 不是第四个循环，而是套在循环外的一层迭代。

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

Product 层只提供**约束下的实现样本**，不是功能排行榜：同样是 agentic loop，闭源还是开源、单进程还是客户端 / 服务器、编码专用还是通用框架、面向个人还是企业，会把它逼成不同形状。本目录保留 10 个产品家族（每个家族 = 枢纽 + 机制分册），Codex 因源码体量大独立在 [AI/Codex](/docs/CS/AI/Codex/Codex.md) 维护；版本基线与核实口径写在各枢纽顶部，产品版本会过期，值得看的是架构取舍。

| 分类 | 家族 | 架构主线与读法 | 枢纽先读 |
| :--- | :--- | :--- | :--- |
| 绑定厂商 | [Claude Code](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/ClaudeCode.md) | 闭源核心 + 开源治理边缘（类型契约、mod、hook 洋葱链、五层 tier）；TUI / 桌面 / IDE / Web / SDK 共享同一 harness；JSONL 会话支撑 rewind / resume / fork | Architecture、The Hook Onion、Tiers Are An Authority Order |
| 绑定厂商 | [Codex](/docs/CS/AI/Codex/Codex.md) | 全源码可读的 Rust harness（v0.167.0，133 个 crate）；Shell → 单二进制 → codex-core 引擎 → TUI / app-server 双前端；Thread-Turn-Item 与 Rollout 可恢复 | Architecture、Why This Shape、Subsystem Deep Dives |
| Coding Harness | [OpenCode](/docs/CS/AI/LLM/Agent/Product/OpenCode/OpenCode.md) | 客户端 / 服务器：本地 HTTP 服务 + 每目录 Instance + 两套运行时并存；TUI 默认走 in-process RPC | Architecture、Two Runtimes、Comparison with Claude Code |
| Coding Harness | [Pi](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md) | 极简 + 可扩展：默认只启用 4 个工具；TypeScript monorepo、会话树、Agent Skills、project trust 分级 | Architecture、Subsystem Notes |
| Coding Harness | [MiniMax Code](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/MiniMaxCode.md) | TUI / exec / ACP 共享单进程 runtime；Turn 租约栅栏 + 能力版本租约 + canonical history durable commit | Architecture、The Turn Is the Unit of Work |
| Coding Harness | [DSH](/docs/CS/AI/LLM/Agent/Product/DSH/DSH.md) | 一切皆插件：Cordis 元内核 + profile / bundle / patch 装配；append-only Session 日志是唯一上下文来源 | Architecture、The Kernel: Cordis、The Session Log |
| Desktop Workbench | [cc-haha](/docs/CS/AI/LLM/Agent/Product/CcHaha/CcHaha.md) | Claude Code 开源复刻 + Electron 工作台；sidecar 本地 HTTP/WS 服务、一服务多客户端；仅作技术架构记录，不适合生产 | Architecture、The Local Server |
| 通用框架 | [AgentScope](/docs/CS/AI/LLM/Agent/Product/AgentScope/AgentScope.md) | Python；单一 Agent 类合并 Framework 与 Harness：ReAct + 中间件 + 权限 + 压缩 + workspace 沙箱 + Agent Service | Architecture Overview、How to Read the Subsystem Notes |
| 通用框架 | [AgentScopeJava](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md) | Java / Reactor 独立框架：ReActAgent + HarnessAgent 两层，core / harness / service，面向分布式与长运行 | Architecture Overview、Two Agent Classes One Loop |
| 个人助手网关 | [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md) | 本地 Gateway 控制平面 + 渠道 / 账户 / 群组路由到隔离工作区；主线是 run authority / live authority | Architecture Map、How to Read the Subsystem Notes |
| 个人助手网关 | [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md) | Nous Research 开源的自进化个人 agent：跨会话沉淀记忆与 Skill，background_review 复盘 + curator | Architecture、Positioning and Boundary |

### How to Read the Product Samples

把表里的产品名换掉，剩下的仍是几条稳定对照轴：

- **约束轴**：闭源核心 + 治理边缘 vs 全源码可读；单进程 runtime vs 客户端 / 服务器；极简内核 vs 一切皆插件；编码专用 vs 通用框架 / 个人助手网关。
- **横向对照**：[OpenCode 与 Claude Code](/docs/CS/AI/LLM/Agent/Product/OpenCode/OpenCode.md?id=comparison-with-claude-code) 逐项比较客户端架构、模型绑定、规则兼容性与扩展方式；[cc-haha 三向对照](/docs/CS/AI/LLM/Agent/Product/CcHaha/Comparison.md) 比较 Claude Code / OpenCode / cc-haha 的开源路线、权限模型、多 Agent 与远控。
- **回看根问题**：读每个产品时都回到 `What Is Durable` 里的问题：它为什么把边界放在这里、被迫妥协了什么、哪些设计是模型能力的临时补丁。

## Cross-Product Themes

把各家族并排读，会看到几条收敛的共识和仍然分歧的取舍。它们比单个产品的功能清单更耐时间：

| 主题 | 收敛的做法 | 仍分歧的判断 |
| :--- | :--- | :--- |
| 循环与内核 | 都是 agentic loop：模型决定下一步，外层执行工具并把观测回灌 | 单进程 / 客户端服务器 / 闭源治理边缘；内核是否可源码验证 |
| 会话与恢复 | 会话写入可回放记录（JSONL / rollout / append-only / 会话树），支撑 resume / rewind / fork | 记录粒度（消息 / Turn / Item）、日志与文件系统 checkpoint 谁做真相、压缩后是否可恢复 |
| 权限与沙箱 | 两层分开：OS 强制沙箱 + 应用层权限判定；失败默认拒绝 | 默认档位差异、规则优先级模型、企业管控能否被用户配置覆盖 |
| 上下文与记忆 | 阈值以 token 预算计，摘要通常额外调一次模型；长期记忆按写 / 读 / 隔离策略设计 | 保留与回滚策略、召回机制、隔离粒度、压缩后能力损失 |
| 扩展面 | 命名收敛到 MCP / Skills / Plugins / Hooks / Subagents / Commands | 插件能否改核心对象、hook 拦截粒度、扩展的权限边界 |
| 多 Agent 与评测 | SubAgent 用于上下文隔离与并行；评测看轨迹 + 环境终态 + 回归 | 是否值得上 Multi-Agent；隔离靠上下文 / 进程 / VM；评测没有统一 harness |

## Practice: Where the Architecture Evolves

**[Self-Evolving](/docs/CS/AI/LLM/Agent/Practice/Self-Evolving.md)** 问的是「一次会话里的经历，能不能沉淀成下次可用的能力」。它把进化分成三条路径（上下文 / 记忆进化、结构进化、参数进化），配上一套评测体系（没有评测就没有进化）、Agent CI/CD 与人的校准位置；结论很诚实：自进化不是自动改代码，而是一条要过评测、门控、灰度、监控、回滚的 CI/CD 流水线，而且闭环存在不等于每次循环都会变好，并列出五类不能永久交给 Agent 的决策。

**[Hermes](/docs/CS/AI/LLM/Agent/Practice/Hermes.md)** 是这条路的完整落地标本：三层记忆、Periodic Nudges 后台复盘、Autonomous Skill Creation 让 Agent 自建 Skill，同时是理解 Harness 工程的具体实例。它和 [Product/Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md) 是同一对象的两面——Practice 这篇讲机制与自进化，产品家族那篇讲源码级实现（且基线更新，配置数字以产品家族为准）。

**[Vibe](/docs/CS/AI/LLM/Agent/Practice/Vibe.md)** 记录这层工具对开发方式本身的反向影响：从 Karpathy 2025-02 提出的「氛围编程」，到 2026-02 他本人判定它 passé 并改推 agentic engineering，再到 SDD（规范驱动开发）成为严肃工程的答案。它订正了一个常见误解——原教旨版 vibe coding 是「不读 diff、只适合扔掉级项目」，把这种纪律用到生产系统上才是风险来源；真正要讨论的是：代码产出变便宜之后，人的注意力该放在意图、约束与验收上，并把这些固定成 spec。

## Reading Paths

按目的选路线，不必从第一行顺读到最后一篇：

1. **第一次接触 Agent**：从 [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) 建立「循环 + 四构成」的骨架 → [Paradigm](/docs/CS/AI/LLM/Agent/Theory/Paradigm.md) 看三种范式并读一遍最小 TypeScript Agent Loop → 回到 [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) 理解「为什么会有框架」。读完能回答：Agent 与 Chatbot 的本质差别是什么，框架在十几行循环上到底加了什么。
2. **要自研或改造 Harness**：按 [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) → [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md) → [Security](/docs/CS/AI/LLM/Agent/Theory/Security.md) → [Compaction](/docs/CS/AI/LLM/Agent/Theory/Compaction.md) → [Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) → [Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md) → [Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md) → [Cloud](/docs/CS/AI/LLM/Agent/Theory/Cloud.md) 的顺序读，再挑两三个产品家族做架构对照（Codex 读全源码、Claude Code 读治理边缘、OpenCode 读客户端 / 服务器、DSH 读插件装配）；需要多 Agent 时补 [MultiAgent](/docs/CS/AI/LLM/Agent/Theory/MultiAgent.md)。读完能回答：哪些能力是必需的、哪些随模型变强该拆掉、权限与压缩该怎么落、怎么证明改完更好。
3. **做产品选型**：先看 [Product: Implementations](#product-implementations) 的对照表与 [Cross-Product Themes](#cross-product-themes) → 进入候选产品枢纽的 Introduction、Architecture 与 Comparison → 需要多端、远程或团队协作时补 [Cloud](/docs/CS/AI/LLM/Agent/Theory/Cloud.md) 与 OpenClaw / cc-haha 的 Gateway、多客户端设计。读完能回答：哪条路线的约束与你的部署形态一致。
4. **企业落地与安全**：先读 [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md) 与 [Security](/docs/CS/AI/LLM/Agent/Theory/Security.md) 的威胁模型，再读 [Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) 的隔离模型、[Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md) 的安全与回归、[Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md) 的审计，以及 [Cloud](/docs/CS/AI/LLM/Agent/Theory/Cloud.md) 的网络策略与凭据发放，最后看 OpenClaw / Claude Code 的安全分册。读完能回答：谁有权管 Agent、出了问题怎么回溯、用户数据放在哪、被注入后最多能造成多大破坏。
5. **要上多 Agent / 团队协作**：[MultiAgent](/docs/CS/AI/LLM/Agent/Theory/MultiAgent.md) → [DSH SubagentTeam](/docs/CS/AI/LLM/Agent/Product/DSH/SubagentTeam.md) / [AgentScopeJava Team](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Team.md) / [ClaudeCode Subagents](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/Subagents.md) / [Codex MultiAgent](/docs/CS/AI/Codex/MultiAgent.md) / [CcHaha AgentTeams](/docs/CS/AI/LLM/Agent/Product/CcHaha/AgentTeams.md) → 跨边界协作再读 [A2A](/docs/CS/AI/LLM/Protocol/A2A.md)。读完能回答：该用树、看板还是交接，状态与权限放哪，怎么防止失控扇出与成本爆炸。
6. **做 Computer Use / 语音 / 多模态**：[Multimodal](/docs/CS/AI/LLM/Agent/Theory/Multimodal.md) → [cc-haha ComputerUse](/docs/CS/AI/LLM/Agent/Product/CcHaha/ComputerUse.md) / [OpenClaw Media](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Media.md) / [AgentScope Realtime](/docs/CS/AI/LLM/Agent/Product/AgentScope/Realtime.md) 与 [VoiceStack](/docs/CS/AI/LLM/Agent/Product/AgentScope/VoiceStack.md) → [Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md) 里的 OSWorld / WebArena / grounding 评测。读完能回答：观测怎么表示、动作怎么验证、语音时延与打断怎么测、截图与录音怎么管。
7. **关心演进方向**：[Self-Evolving](/docs/CS/AI/LLM/Agent/Practice/Self-Evolving.md) → [Practice/Hermes](/docs/CS/AI/LLM/Agent/Practice/Hermes.md) → [Product/Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md) → [Vibe](/docs/CS/AI/LLM/Agent/Practice/Vibe.md)。读完能回答：自进化卡在哪几道闸门、人不可让渡的决策有哪些、规范驱动开发把什么留给了人。

## Boundaries with Neighbor Topics

这个目录只装「包裹模型的那层」。遇到下面这些主题，去对应的邻居页：

- **工具调用协议**（Tools / MCP / A2A）在兄弟目录 Protocol：这里讲怎么用工具，不讲协议规范本身。
- **模型与定价、上下文窗口、部署推理**归模型总览（`LLM/Model/`），Agent 各篇只引用它们的结论。
- **提示词工程**见 [Prompt](/docs/CS/AI/Prompt.md)；**检索增强生成**见 [RAG](/docs/CS/AI/RAG.md)——RAG 补的是外部知识，记忆沉淀的是交互经历。
- **可视化应用开发平台**（Dify、Coze 等）在 Platform；**代码框架**（LangChain / LangGraph 等）在 LangTool，它们与 Agent 产品的分工见 LLM 篇的目录分类。
- **Codex** 的源码级分册独立维护在 [AI/Codex](/docs/CS/AI/Codex/Codex.md)（v0.167.0）；本目录只保留其他产品家族与跨产品对照。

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
