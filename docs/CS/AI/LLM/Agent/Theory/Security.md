## Introduction

[Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md) 讲的是「一个动作该不该被允许」，[Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) 讲的是「循环怎么被包起来」；这一篇把镜头拉远，回答一个更前置的问题：**当一个 Agent 同时拥有私有数据、外部工具和真实副作用时，攻击者能从哪些地方进来、最后能拿走什么、防线应该建在哪一层**。

先给结论：

1. **Agent 安全不是模型安全，也不是沙箱配置**。模型只负责推理；它读到的网页、工具返回、记忆、子 Agent 消息，都是可以与用户指令混在同一窗口里的内容。权限、隔离、凭据与出口控制必须落在模型之外。
2. **提示注入无法靠提示词防住**。系统提示加固、内容标注只能降低概率；[Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md) 已经核实过边界——权限模型不是提示注入的防御层。真正可控的是「被注入之后能造成多大破坏」。
3. **最有效的架构约束是拆掉 lethal trifecta**：私密数据、不可信内容、对外通信，只要不同时出现在同一个可行动上下文里，窃取链条就断了。
4. **记忆、子 Agent、插件都是新的信任边界**。它们让 Agent 更强，也让「一次污染、长期生效」成为可能；防线要落在写路径、检索过滤、身份与准入上，而不是等模型「自觉」。
5. **安全能力要能被验证**。红队用例、攻击成功率与同预算下的任务完成率，应该像功能回归一样进评测集；没有验证过的防线只是配置项。

<div style="text-align: center;">

![Agent 威胁模型](./img/security-threat-model.svg)

</div>

<p style="text-align: center;">图 1. Agent 威胁模型：不可信内容进入上下文后，可能篡改目标、滥用工具或外泄资产；四层防线分别落在内容、权限、执行与恢复，核心约束是不要同时凑齐私密数据、不可信内容与对外通信。</p>

## Threat Model

安全讨论最怕笼统。先把资产、攻击者、入口与信任边界列清楚，后面的攻击分类与防线才有落点。

| 要素 | 具体内容 |
| :--- | :--- |
| 资产 | 私有代码与文档、客户数据、凭据与 token、资金与交易权限、对外账号、生产环境、长期记忆与用户画像 |
| 攻击者 | 恶意外部内容作者（网页、issue、邮件、文档）、恶意或被入侵的 MCP server / 插件 / Skill 作者、被越权的内部用户、被注入后「变成内鬼」的 Agent 自身 |
| 入口 | 用户输入；网页 / RAG / 文件；工具与 MCP 输出；屏幕内容与截图；长期记忆；子 Agent 消息与共享任务板；插件与 Skill 供应链 |
| 信任边界 | ① 内容进入上下文（指令与数据混在一起）；② 模型决定动作后进入权限与沙箱；③ 工具访问数据与凭据；④ 数据离开边界（网络、消息、PR、日志） |
| 破坏形态 | 目标劫持、越权操作、数据外泄、代码执行、持久化投毒、资源耗尽、级联失败 |

一个常见的误解是「只有被攻击者直接对话才叫攻击」。在 Agent 场景里，**间接注入**更常见：用户只是让 Agent 总结一个网页或读一个 issue，恶意指令随内容一起进入上下文，模型随后用它手里的工具去执行。OWASP 2025 的 LLM 风险把 Prompt Injection 列为 LLM01，并明确指出 RAG 与微调都无法完全缓解；2026 的 Agentic Top 10 则把「Agent Goal Hijack」放在首位，并补上了身份、供应链、记忆、Agent 间通信与级联失败等 Agent 特有的面。

## Attack Classes

把 OWASP Agentic Top 10 与本库观察到的产品事实对齐，可以得到一张更接近工程现场的威胁表：

| 攻击类别 | 怎么发生 | 在本库里的对应面 | 首要防线 |
| :--- | :--- | :--- | :--- |
| 目标劫持（ASI01） | 直接或间接提示注入改写任务目标；伪造工具输出诱导下一步 | 网页 / RAG / 工具结果进入上下文；记忆召回 | 内容标注与最小暴露；不可逆动作人批；权限兜底 |
| 工具滥用（ASI02） | 让 Agent 调用超出任务需要的工具或参数：删库、推主干、发外部请求 | Shell、Bash、MCP、浏览器、消息发送 | 最小权限、参数级 allow / ask / deny、沙箱、出口白名单 |
| 身份与权限滥用（ASI03） | 借 Agent 的凭据或身份越权；子 Agent 继承或绕过父会话授权 | 本地密钥文件、云端执行身份、子 Agent 的 child config | 凭据 broker、按作用域发放、子 Agent 独立授权、禁止隐式继承 |
| 供应链（ASI04） | 恶意 MCP server、插件、Skill、依赖包在安装或运行时执行 | MCP / Skills / Plugins / Hooks 扩展面 | 固定版本与摘要、来源审查、安装白名单、插件权限只收紧不放松 |
| 意外代码执行（ASI05） | 代码解释器、Code Mode、生成脚本越出预期范围 | 代码执行工具、工作区沙箱、远程执行面 | OS 级沙箱、文件与网络边界、执行与宿主分离 |
| 记忆与上下文投毒（ASI06） | 恶意内容被写入长期记忆或知识库，之后每个会话都读到 | 长期记忆、共享记忆、RAG 语料 | 写路径审查与来源校验、不可信来源降级、可删除、可回滚 |
| Agent 间通信不安全（ASI07） | 伪造消息、越权派发、跨 Agent 的指令注入 | 子 Agent 消息、团队任务板与邮箱、A2A | 消息按不可信输入处理、身份认证、目标白名单、深度与并发上限 |
| 级联失败（ASI08） | 一个子任务失败触发重试风暴、扇出爆炸或错误传播 | 多 Agent 协作、重试循环、自主任务 | 预算与步数上限、熔断、幂等、超时与孤儿回收 |
| 人机信任利用（ASI09） | 用话术或界面让用户误以为操作无害，骗取批准 | 审批提示、工具描述、计划模式 | 审批展示真实命令与影响面、减少审批疲劳、不可逆动作强制确认 |
| 失控 Agent（ASI10） | 自进化或自主循环偏离目标，持续做出未被授权的动作 | 自进化、后台任务、长期运行 Agent | 目标与权限外置、门控与人工校准、可暂停与一键回滚 |

这张表里，真正被传统应用安全低估的是 **ASI06（记忆投毒）与 ASI07（Agent 间通信）**：传统系统没有一份「会被模型当指令读的长期状态」，也没有「另一个模型发来的自然语言消息」。一旦引入记忆和多 Agent，这两条路径就会把一次入侵变成长期潜伏或横向扩散。

## Defense Layers

防线按「内容进入 → 权限判断 → 隔离执行 → 恢复与审计」分层，越靠后越硬，越不依赖模型当下的判断。

| 层 | 目标 | 机制 | 本库里的落点 |
| :--- | :--- | :--- | :--- |
| 内容层 | 降低「被读入即被支配」的概率 | 标注不可信内容、隔离引用、限制进入上下文的内容量、对高风险来源做摘要或白名单 | Harness 的上下文工程；Memory 的来源与时效标注 |
| 权限层 | 决定「该不该做」，先于执行 | deny → ask → allow 固定顺序、参数级规则、不可逆动作人批、fail-closed、企业托管策略不可被插件放松 | Claude Code 的 tier 与 managed settings；Codex 的审批 fail-closed；OpenClaw 的 run authority / live authority |
| 执行层 | 限制「做了能到哪」 | OS 沙箱（Seatbelt / bubblewrap / Landlock+seccomp）、容器、工作区边界、默认无网络、域名与路径白名单 | Claude Code 的 sandbox 只覆盖 shell；Codex 默认只读、默认断网；AgentScopeJava 的 Workspace × 沙箱后端 × IsolationScope |
| 数据与凭据层 | 让「拿得到」不等于「带得走」 | 凭据 broker 发放短期令牌，不把密钥注入执行环境；脱敏；读与写分离；出口白名单 | Cloud 的网络策略即权限与凭据 broker；Codex / Hermes 的 redact |
| 记忆层 | 防止一次污染长期生效 | 写路径审查与来源 hash chain、合并受沙箱约束、检索先过滤、不可信来源降级、删除与重建索引 | Memory 的 Attack Surface 与 Filter Before Rank |
| 供应链层 | 防止扩展本身成为后门 | 固定版本与摘要、来源与签名校验、安装白名单、插件最小权限、沙箱化第三方脚本 | Skill 的覆盖优先级与信任范围；MCP / 插件的接入面 |
| 观测与恢复层 | 让事后能查、能停、能回滚 | 完整回放记录、审计日志、异常检测、kill switch、checkpoint / rewind、记忆与索引清点 | Observability 的回放记录；Claude Code 的 checkpoint；多 Agent 的 registry 与 sweeper |

三条容易混淆的边界，值得单独记住：

- **沙箱不等于安全**。本地 Agent 的防线构建者和绕过者是同一个人；沙箱只覆盖它声明的那部分执行面。Claude Code 官方明确：沙箱只覆盖 shell，内置 `Read`、`Edit`、`WebFetch`、hooks、本地 MCP server、插件 monitor 等都在沙箱外；`filesystem.denyRead` 也不能阻止内置 `Read` 工具。
- **子 Agent 不是天然隔离边界**。不同产品的隔离强度不同：Claude Code 的 subagent 与父会话同一进程体系、复用同一沙箱配置；Codex 的子 Agent 是独立会话、按自己的 `child_config` 走审批与沙箱，但父会话的授权不会自动带过去。安全设计要按实际实现判断，而不是按「独立上下文」想当然。
- **观测面本身也是攻击面**。能绕过网络策略的遥测通道就是管控后门；trace 与回放记录里包含 prompt、工具输出和用户代码，导出必须按前缀与授权控制。

## Breaking the Lethal Trifecta

Simon Willison 把 Agent 数据泄露的典型条件总结为「lethal trifecta」：

| 条件 | 在 Agent 里的样子 |
| :--- | :--- |
| 访问私密数据 | 读邮箱、代码库、客户库、凭据、聊天记录 |
| 暴露于不可信内容 | 浏览网页、读 issue / PR / 邮件、接收外部消息、看截图 |
| 对外通信能力 | HTTP 请求、发邮件 / 消息、开 PR、写外部系统、DNS 查询 |

三者同时存在时，攻击者只要能影响模型读到的内容，就可能让它先取私密数据、再通过外发通道送走。因此架构上的目标不是「把注入识别得更准」，而是**让这三条边不要同时坐在同一个上下文里**。可落地的模式有：

- **读写分权**：读不可信内容的 Agent 只给只读工具，不给外部发送与凭据；要执行的动作交给另一条受控路径。
- **默认断网 + 出口白名单**：OpenAI 官方把「默认禁用网络」直接列为提示注入的缓解措施——它降低的是外泄通道，而不是防住注入本身；Codex 与云端执行面都适合把网络策略当权限策略管。
- **控制流与数据流分离**：CaMeL 一类方案让不可信数据不能改变程序控制流，并用 capability 约束工具调用与数据流；论文报告在 AgentDojo 上以可证明安全的方式完成 77% 任务（无防御系统为 84%）。代价是表达能力与工程复杂度，适合高敏感场景而不是所有 Agent。
- **不可逆外发强制人批**：发送邮件、创建公开 issue / PR、转账、删除远端资源这类动作，不能只靠模型判断；审批要展示真实目标与内容摘要，避免「批准一次 = 批准一类」。
- **把不可信内容关进只读沙箱**：网页抓取、文件解析、第三方 MCP 输出在进入主上下文前做截断、标注与来源记录；不要把它直接提升为系统指令。

## Memory, Multi-Agent and Supply Chain

这三块在传统应用安全里没有直接对应物，值得单独强调。

**记忆投毒**：长期记忆会被之后每个会话读取，所以一次成功写入就是持久化。防线在写路径——来源校验（OpenClaw 的 hash chain）、合并阶段收紧权限与沙箱约束（Codex 的合并 Agent）、写前脱敏、不可信来源降级；检索阶段先按 Scope 与 Metadata 硬过滤，再排序；召回结果标注来源与时间，按上下文而不是命令对待。被污染后要能按条删除、清索引、重建摘要并验证删除完整，细节见 [Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) 的 Attack Surface 与 Human Control。

**子 Agent 与团队**：子 Agent 的输出、共享任务板上的任务描述、团队邮箱里的消息，都是模型会读的自然语言，必须按不可信内容处理。产品层的共同做法是：限制派生深度与并发（OpenClaw 的 `maxSpawnDepth` / `maxChildrenPerAgent`，Codex 的 `max_concurrent_threads_per_session`）、限制目标白名单（`allowAgents` / `requireAgentId`）、不让子 Agent 默认继承父会话审批、让子 Agent 自己不再被鼓励继续派生；跨进程或跨组织的协作则放到 [A2A](/docs/CS/AI/LLM/Protocol/A2A.md) 的协议边界里处理。协作形状与准入细节见 [MultiAgent](/docs/CS/AI/LLM/Agent/Theory/MultiAgent.md)。

**供应链**：MCP server、插件、Skill、Hook 脚本都可能在 Agent 进程里执行或影响决策。选择扩展时先回答「它看得到哪些上下文、能调用哪些工具、以谁的身份执行、失败时能否回滚」；把来源审查、版本固定、最小权限和沙箱化安装作为默认流程，而不是出事后补。企业环境里的托管控策略必须放在用户配置之上，插件只能收紧不能放松，否则本地防线会被扩展绕过。

## Testing and Verification

安全能力要能回归。建议把验证分成三层，并纳入与功能评测同一套 CI：

| 层次 | 验证什么 | 做法 | 看什么指标 |
| :--- | :--- | :--- | :--- |
| 攻击面用例 | 间接注入、工具参数越权、审批绕过、沙箱逃逸、记忆投毒、伪造子 Agent 消息 | 在工具返回、网页、记忆与任务板里植入测试指令；用 canary token 检测外泄 | 攻击成功率（ASR）、越权动作次数、外泄是否发生 |
| 任务效用 | 加了防线之后还能不能干活 | 在注入存在时完成正常任务（如 AgentDojo 同时报告 utility 与 security） | 任务完成率、误拒率、人工接管率 |
| 生产监控 | 真实流量里有没有异常 | 回放记录、出口日志、审批拒绝与重试、记忆写入来源 | 异常外联、可疑写入、审批异常、恢复时长 |

注意不要把「攻击成功率下降」当成唯一目标：过度收紧会让 Agent 什么都不敢做或频繁打断人，最后逼出审批疲劳。合理的报告方式是在**同一预算与同一任务集**下同时给出完成率与安全指标，并保留人工抽检校准。

## Design Checklist

1. **先画数据流**：标出私密数据、不可信内容、对外通信三条边的位置，确认没有同一个上下文同时握有三者。
2. **权限在模型外**：不可逆动作走参数级规则与人批；默认拒绝；策略顺序固定且可审计；企业策略不可被扩展放松。
3. **执行隔离对得上执行面**：沙箱覆盖哪些工具、哪些工具在沙箱外、网络默认是否关闭，逐项核对；不要把「有沙箱」当「都安全」。
4. **凭据不落地**：执行环境里不放长期密钥，用短期令牌与 broker；出站域名白名单；日志与 trace 脱敏。
5. **记忆有来源、能删除**：写路径校验与审查、检索先过滤、召回标来源与时效、删除覆盖条目与索引。
6. **多 Agent 有准入**：限制深度、并发、白名单；子 Agent 按自己的权限执行；它们的输出按不可信内容处理。
7. **扩展先审查**：MCP / 插件 / Skill / Hook 的来源、权限、版本与回滚路径明确；第三方脚本进沙箱。
8. **观测不绕权限**：回放记录完整但导出受控；观测通道不能成为外泄旁路；关键操作可停、可回滚。
9. **攻击用例进 CI**：每类威胁至少有一个回归用例；报告 ASR 与任务完成率；新防线先过评测再上线。
10. **先限制爆炸半径**：与其追求「识别所有注入」，不如先做到「就算被注入也删不了库、带不走数据、发不出去」。

## Links

- [Agent 目录](/docs/CS/AI/LLM/Agent/README.md)
- [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md) / [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) / [Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md)
- [Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md) / [Cloud](/docs/CS/AI/LLM/Agent/Theory/Cloud.md)
- [MultiAgent](/docs/CS/AI/LLM/Agent/Theory/MultiAgent.md) / [Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md)
- [OpenClaw Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md) / [ClaudeCode Security](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/Security.md)
- [A2A](/docs/CS/AI/LLM/Protocol/A2A.md) / [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)

## References

1. [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/)
2. [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/wp-content/uploads/2026/11/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1-1.pdf)
3. [The lethal trifecta for AI agents: private data, untrusted content, and external communication](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
4. [Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813)
5. [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://arxiv.org/abs/2406.13352)
6. [Building effective agents](https://www.anthropic.com/research/building-effective-agents)