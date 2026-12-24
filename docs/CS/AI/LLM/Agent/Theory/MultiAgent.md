## Introduction

[Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) 的模式地图里已经出现过 Multi-Agent 与 SubAgent，但只停在一句话：负责分工与隔离，且**不要过早引入**。这一篇把它拆开：多 Agent 到底解决什么问题、有哪几种形状、状态与权限放在哪、产品各自怎么取舍，以及什么时候不该上。

五个反直觉的结论先行给出：

1. **SubAgent 的第一价值是上下文隔离，不是「更聪明的多个模型」**。把一个会往主对话灌搜索结果的旁支任务丢给独立上下文，只让摘要回来，往往比让多个 Agent 讨论更有效。
2. **团队不是「更复杂的 SubAgent」，而是另一种形状**。SubAgent 是树，父天然知道一切；团队是图，成员是平级独立会话，谁也不知道别人做到哪，所以必须把状态外置成看板、把事件外置成邮箱。
3. **子 Agent 不是天然拥有父的权限**。Codex 的子 Agent 走自己的 `child_config`，父会话授权不自动继承；Claude Code 的 subagent 又与父会话同一进程体系、复用同一沙箱配置。隔离强度要按产品实现判断。
4. **没有 harness 级编排循环也是一种合法设计**。DSH 把「怎么跑」交给 `SubagentProvider`「谁干什么」交给共享任务板，结果经 inbox 开新 turn 回到父 Agent；不是每个产品都需要一个中央调度器。
5. **多 Agent 不是免费并行**。深度、并发、重试、扇出都会放大 token 与失败面；没有预算、准入与可观测之前，多 Agent 只是把混乱并行化。

<div style="text-align: center;">

![多 Agent 的三种形状](./img/multiagent-shapes.svg)

</div>

<p style="text-align: center;">图 1. 多 Agent 的三种形状：树（主从委派、摘要回传）、看板加邮箱（团队共享任务板与 CAS 状态迁移）、交接与协议（跨进程或跨组织）；底部是产品里反复出现的四种共同约束：准入、权限、输入信任与成本。</p>

## Why Multi-Agent

先把动机说清，才能判断该不该拆。工程上站得住的理由通常只有三类：

| 动机 | 具体收益 | 适合的形状 | 主要代价 |
| :--- | :--- | :--- | :--- |
| 上下文隔离 | 探索、日志、网页等噪声留在子上下文里，主会话只收摘要；避免关键任务被无关信息淹没 | 树（SubAgent） | 摘要会丢信息；子任务结果需要复核 |
| 并行吞吐 | 多个独立子任务同时推进：多文件检索、多方案实现、批量评审 | 树 / 团队 | 并发与扇出成本；共享资源冲突 |
| 专项分工与模型路由 | 只读探索用便宜模型，编码或评审用强模型；每个 Agent 带不同的工具与系统提示 | 树 / 团队 | 配置与权限面变大；工具与提示漂移 |

反过来的动机通常不成立：「让多个 Agent 辩论就能得到正确答案」「Agent 越多越像组织」。辩论可以作为一种采样或评审技巧，但它不是架构理由；没有上下文隔离与并行收益时，一个强单 Agent 往往更稳定、更省钱、也更容易评测。

Anthropic 公开的多 Agent 研究系统经验把这个代价量化了：多 Agent 的 token 消耗约为普通聊天的 15 倍、单 Agent 的约 4 倍，而 token 用量本身解释了评测中约 80% 的性能方差；它在「广度优先、可并行探索」的研究任务上大幅领先单 Agent，但大多数编码任务没有那么多可并行的子问题。结论不是「多 Agent 更强」，而是**它用更高的 token 预算换上下文容量与并行度，只有任务价值与可并行性撑得住才划算**。

还有一条来自生产的经验：**别让所有结果都穿过 Lead 传话**。Anthropic 让子 Agent 把完整产物写到文件系统或外部系统，只把轻量引用交回协调者，避免多级摘要的「传话游戏」与 token 复制开销；对代码、报告、数据可视化这类结构化产物尤其有效。

## Topologies

产品里的多 Agent 大致收敛为三种形状，名字不同但机制可以对齐：

| 形状 | 控制流 | 状态在哪 | 结果怎么回来 | 典型代表 |
| :--- | :--- | :--- | :--- | :--- |
| 树：主从委派 | 父 → 子单向，父等结果或收通知 | 父的会话上下文 + 子自己的上下文 | 同步返回一条结果，或后台完成后汇报摘要 | Claude Code Subagents、Codex ThreadSpawn、OpenClaw SubAgent、Hermes delegation |
| 看板 + 邮箱：团队 | Lead 与 Worker 平级协作，靠任务板与通知推进 | 外置到共享任务板 / 邮箱 / store；上下文只放摘要 | 成员 `completeTask` 后唤醒 Lead 读板；最终答案由 Lead 综合 | AgentScopeJava Team、DSH Team、Claude Code agent teams |
| 交接 / 协议：对等 | 控制权在 Agent 之间转移，或经消息协议通信 | 各自维护；消息信封携带任务与引用 | 消息回复、任务移交或远端结果 | A2A、跨进程 / 跨厂商协作 |

还有一种叠加形态：**脚本化编排**。cc-haha 的 `WorkflowTool` 让模型现场写编排脚本，在 Node `vm` 沙箱里运行，脚本调用 `agent()` / `parallel()` / `pipeline()` / `phase()` 派生 subagent。它不是第四种形状，而是用代码把树或并行编排固定下来，适合流程明确、需要确定性恢复的场景；代价是给模型脚本执行权，需要权限检查、启用门控与规模限制。

## Coordination Mechanisms

### Task Board and Mailbox

团队的难点不在「发任务」，而在**并发下的状态一致性**。AgentScopeJava Team 的做法是标准答案：一块共享任务板加一个邮箱，任务状态机 `pending → in_progress → completed / failed`，终态不可变；依赖用 `blockedBy` 加已完成集合实时判定，不维护独立依赖图；每次状态迁移用 `putIfVersion` 做乐观锁，冲突抛 `TeamConflictException` 让调用方重读重试。上下文里只放摘要（看板摘要每条结果截断到 600 字符），全量在 store 里按需查询。

这套取舍被概括为「用一块带乐观锁的看板换掉共享内存」：容量、并发、恢复三个问题分别由摘要注入、CAS、恢复上下文解决——`RecoveryContext` 携带上一次会话 ID、重启次数、崩溃前完成与中断的任务、近期团队消息，重开的成员不必从零猜。代价是**所有进度都得显式落板**，没人能靠「我记得」推进工作。

Claude Code 的 agent teams 走的是 mailbox 架构；DSH 则把任务板寄生在子代理树上；Codex 有 `agent-message-board-client`、`agent-graph-store` 与 `agent-identity`，把消息板、关系图与身份拆成独立 crate。名字不同，核心问题一致：**状态要外置、并发要有版本、恢复要有锚点、最终答案要有人负责**。

### Context Inheritance

子 Agent 启动时看到什么，直接决定它是帮手还是负担。DSH 把执行路径拆成 fork / spawn / external 三条：是否继承父上下文、是否需要可续跑（`prepareContinuable`）、是否走外部 provider，由 `SubagentProvider` 的能力声明决定。Claude Code 的内置 `Explore` 与 `Plan` 启动时不带 `CLAUDE.md` 与 git status 快照，以保持研究快而便宜；其他 subagent 默认继承，也可以用字段关掉。

常见的选择原则：

- **探索/检索类**：干净上下文 + 只读工具 + 便宜模型，避免污染主会话。
- **实现类**：需要项目约定与父上下文时 fork 或注入必要摘要，不要整段复制主对话。
- **长任务类**：外部或可续跑 provider，结果落到可查询的存储，而不是只靠一次返回。

### Permissions and Admission

多 Agent 把权限问题放大：每个子 Agent 都可能持有一组工具与凭据，而且可能继续派生。产品层普遍设了四道闸：

| 闸门 | 作用 | 产品实例 |
| :--- | :--- | :--- |
| 深度限制 | 防止无限递归与层级爆炸 | OpenClaw `maxSpawnDepth` 与 child 元数据 depth / role / controlScope；Codex 子 Agent 不再被鼓励继续派生；Hermes 默认深度 1 |
| 并发与扇出 | 控制同时在跑的子任务数量与总扇出 | Codex `max_concurrent_threads_per_session`；OpenClaw `maxChildrenPerAgent` 与 swarm 的 `maxChildrenPerGroup` / `maxTotalPerGroup`；Hermes delegation 默认并发 10 |
| 目标白名单 | 只允许派生已声明的 Agent / 角色 | OpenClaw `allowAgents` / `requireAgentId`；Codex 的 `agent-roles` |
| 权限独立性 | 子 Agent 的审批、沙箱与配置不隐式继承父会话 | Codex 的 `child_config`（父授权不会自动带过去）；Claude Code 的 subagent 可配独立权限但同进程同沙箱 |

还有一个容易漏的点：**子 Agent 的输出也是不可信输入**。它读过的网页、工具返回、外部消息可能被注入后通过摘要传回父会话或写进任务板。父 Agent 与 Lead 在综合结果时要保留来源与验证，不要把子 Agent 摘要直接当系统指令执行。

### Lifecycle and Recovery

多 Agent 的运行态比单 Agent 更容易出现孤儿与半成品。OpenClaw 的 `runSpawnPipeline` 把派发拆成 `initialize → dispatchTurn → register` 三阶段，注册表内存与持久化双写；注册失败但远端已接受时，主动终止那个「已接受但没 owner」的 run；sweeper 扫超时与孤儿。AgentScopeJava 在成员轮次结束后自动 `failTask`，由 Lead 决定重试、转派还是放弃；Codex 提供 `wait_agent_enabled` 与 `InterAgentCommunication` 作为等待与跨 Agent 消息入口。

共同的检查点：**失败要有人接管、孤儿要能被回收、结果要能幂等确认**。比如 MiniMax Code 专门区分「任务完成」「通知送达」「结果被主任务真正消费」三个时刻——自动完成通知不标记已消费，`deliveredAt` 只在 `task_output` 读取提交或前台同步交付时写入，避免「通知到了但主任务读完就失败」导致结果丢失。

## Failure Modes

| 症状 | 根因 | 对策 |
| :--- | :--- | :--- |
| 层级爆炸 / 失控扇出 | 子 Agent 继续派生、没有深度与并发上限 | 深度与并发门控；子 Agent 默认不再派生；扇出预算 |
| 汇总失真 / 传话游戏 | 多层摘要丢失关键信息，子 Agent 误读任务 | 关键事实带原文引用；要求子 Agent 返回可验证产物；父 Agent 复核 |
| 权限外溢 | 子 Agent 复用父凭据、审批被当作一类授权 | 子 Agent 独立配置与授权；最小权限；不可逆动作重新人批 |
| 重复劳动 / 并发冲突 | 多个 Worker 抢同一任务或写同一文件 | 任务板 claim / 乐观锁；单写者；文件锁或分片 |
| 死锁 / 长期阻塞 | 依赖未满足、成员崩溃未置 failed | `blockedBy` 实时判定；轮次结束自动 failTask；超时与 sweeper；Lead 接管 |
| 结果没人负责 | 团队只转发消息、没有最终综合者 | 明确 Lead 必须自己综合最终答案，而不是复制最后一条 Worker 输出 |
| 成本失控 | 重试、扇出、模型升级叠加，token 与工时超预算 | 预算随任务下传；每层限额；同预算评测；熔断 |
| 无法定位失败 | 只记录主会话 trace，看不到子 Agent 树 | 以 Agent 树记录回放：身份、父子关系、工具调用、用时与花费 |

## Evaluation

多 Agent 系统的评测不能只报一个「团队成功率」。至少要和单 Agent 基线并排看四项：任务成功率与可靠性（重复 k 次全成的比例）、总 token / 时延 / 人工接管、失败归因落在哪个节点、以及协作开销（消息数、空转、重复工作）。评测方法、pass^k 与公开基准见 [Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md)；运行态观测与回放见 [Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md)。如果多 Agent 版本不能在「同预算 + 同任务集」下稳定赢过单 Agent，就不该上线。

## Product Implementations

| 产品 / 框架 | 形态 | 关键机制与取舍 |
| :--- | :--- | :--- |
| [Claude Code](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/Subagents.md) | SubAgent + agent teams | subagent 独立上下文、自定义系统提示/工具/权限，自行发请求并计入同一用量限额；description 决定委派且每轮占上下文，合计过大有启动告警；Explore / Plan 只读且不带项目记忆；可 deny `Agent` 工具禁止一切委派；hook 用 `agent_id` 区分 subagent 调用 |
| [Codex](/docs/CS/AI/LLM/Agent/Product/Codex/MultiAgent.md) | Multi-Agent V2 运行时 | `ThreadSpawn` 派生、角色配置、消息板与关系图；`MultiAgentMode` 默认 `ExplicitRequestOnly`，`Proactive` 绑定高推理档；子 Agent 不再被鼓励继续派生；权限不天然继承 |
| [DSH](/docs/CS/AI/LLM/Agent/Product/DSH/SubagentTeam.md) | provider seam + 共享任务板 | 没有 harness 级独立编排循环；`subagent` 负责「怎么跑」（fork / spawn / external），`team` 负责「谁干什么」，结果经 catalog / delivery / inbox 回父 Agent |
| [AgentScopeJava](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Team.md) | 团队（图） | 看板 + 邮箱；状态机与 `blockedBy`；`putIfVersion` 乐观锁；成员独立 session，可跨副本；恢复上下文；Lead 综合最终答案 |
| [cc-haha](/docs/CS/AI/LLM/Agent/Product/CcHaha/AgentTeams.md) | Agent Teams UI + Dynamic Workflow | 桌面 Teams 是引擎快照的派生可视化；`WorkflowTool` 让模型写编排脚本在 Node `vm` 中运行，含权限检查与启用门控 |
| [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/SubAgent.md) | 子代理编排 + swarm | 子代理复用 Gateway `agent` RPC 与 worker placement；准入限制深度、并发、目标白名单；注册表双写、sweeper、三阶段派发与失败回收 |
| [MiniMax Code](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SubAgents.md) | 后台子任务 | 子任务有自己的 session 与 execution；用消费闩锁区分「完成 / 通知 / 已被主任务消费」，终态提交后才确认 |
| [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Tools.md) | delegation 子代理 | 默认并发 10、深度 1，orchestrator 需显式开启；子 Agent 有自己的迭代预算，工具集不覆盖父级 |

跨边界协作（不同进程、不同厂商或不同组织）看 [A2A](/docs/CS/AI/LLM/Protocol/A2A.md)：协议解决身份、消息与任务信封，不替你做信任决策——对方返回的内容仍要按不可信输入处理。

## When Not to Use Multi-Agent

出现下面任一情况，先退回单 Agent 或脚本化流水线：

- 任务完全可以放在一个上下文里，且没有并行收益；拆分只会增加摘要损失与成本。
- 失败代价高、但验收标准说不清；多个 Agent 只会让「谁错了」更难定位。
- 没有可观测的 Agent 树、没有预算与准入控制，还没有评测基线。
- 真正缺的是工具或知识，而不是上下文隔离；加 Agent 不会补上缺失的能力。
- 只是想让模型「讨论一下」——先用单 Agent 的多方案采样或评审，成本更低。

## Design Checklist

1. **先写收益假设**：是上下文隔离、并行吞吐，还是专项分工？没有一条成立就不拆。
2. **选形状**：树解决隔离，看板解决协作状态，交接/协议解决跨边界；不要用团队去模拟树，也不要让树承担跨副本长跑。
3. **定状态与写者**：任务板字段、终态规则、乐观锁、谁有权迁移状态、最终答案谁写。
4. **定准入**：最大深度、每层并发、扇出上限、目标白名单、子 Agent 是否可继续派生。
5. **定权限**：子 Agent 的审批与沙箱配置独立；父授权不自动下传；不可逆动作重新人批；子 Agent 输出按不可信输入处理。
6. **定预算与超时**：token / 时延 / 重试都随任务下传；超时与孤儿回收；失败自动置终态并由 Lead 接管。
7. **可观测到树**：记录父子关系、身份、工具、花费与消息；能回答哪个节点失败。
8. **同预算评测**：多 Agent 版本与单 Agent 基线在同一评测集、同一预算下比较成功率、可靠性与成本，再决定是否保留。

## Links

- [Agent 目录](/docs/CS/AI/LLM/Agent/README.md)
- [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) / [Paradigm](/docs/CS/AI/LLM/Agent/Theory/Paradigm.md) / [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md)
- [Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) / [Security](/docs/CS/AI/LLM/Agent/Theory/Security.md) / [Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md)
- [DSH SubagentTeam](/docs/CS/AI/LLM/Agent/Product/DSH/SubagentTeam.md) / [AgentScopeJava Team](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Team.md)
- [ClaudeCode Subagents](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/Subagents.md) / [Codex MultiAgent](/docs/CS/AI/LLM/Agent/Product/Codex/MultiAgent.md)
- [A2A](/docs/CS/AI/LLM/Protocol/A2A.md) / [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)

## References

1. [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
2. [Building effective agents](https://www.anthropic.com/research/building-effective-agents)
3. [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155)
4. [MetaGPT: Meta Programming for Multi-Agent Collaborative Framework](https://arxiv.org/abs/2308.00352)
5. [AgentScope: A Flexible yet Robust Multi-Agent Platform](https://arxiv.org/abs/2402.14034)
6. [Cognitive Architectures for Language Agents](https://arxiv.org/abs/2309.02427)