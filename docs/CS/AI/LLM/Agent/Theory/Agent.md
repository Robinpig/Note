## Introduction

Agent（智能体）不是某个模型名，也不等于聊天框：它是**让模型在一个受控循环里持续观察、决策、调用工具并推进任务的外层系统**。模型只负责每一步的决策，真正把单次文本生成变成「多步行动」的，是循环、工具、上下文管理与执行基础设施这四样东西。

本页给整个 Theory 子树定坐标：先回答 Agent 是什么（Definition）与循环怎样转（Agent Loop），再解释这个循环为什么有效、代价为什么随步数增长、会在哪些地方失效，然后把四组件拆开（Loop / Tools / Memory / Harness），最后用模式地图把 ReAct、Plan-and-Execute、Reflection、Multi-Agent 等常见组织方式放回同一张图；各机制的深挖入口在文末 Links。

## Definition

在人工智能领域，智能体被定义为任何能够通过**传感器**感知其所处环境，并自主地通过**执行器**采取行动以达成特定目标的实体。

真正赋予智能体"智能"的，是其**自主性**——并非被动响应外部刺激或严格执行预设指令的程序，而是基于感知和内部状态进行独立决策。这种从感知到行动的闭环，构成了所有智能体行为的基础。

传统智能体的能力源于工程师的显式编程与知识构建，行为模式确定且有边界；而 **LLM Agent** 则通过预训练获得隐式的世界模型与涌现能力，能以更灵活、更通用的方式应对复杂任务。

我们正从开发专用自动化工具转向构建能自主解决问题的系统。核心不再是编写代码，而是引导一个通用的"大脑"去规划、行动和学习。

## Agent Loop

**AI Agent 是一个能够调用工具的循环系统**。这个定义抓住两个本质特征：

1. **核心工作机制**：`Loop` 循环（ReAct 模式）
2. **行动能力**：对 `Tools` 工具的调用

Agent 与 LLM 的区别：给 LLM 输入文本、输出文本（Chatbot）；而 Agent 输出的是**一次具体行动**（执行 Tool），行动结果继续输入给 LLM，LLM 据此判断下一步——循环往复直到目标达成。

ReAct 循环四步：

1. **Reason（推理）**：LLM 调研规划，明确做什么、怎么做
2. **Act（行动）**：模型调用 Tools 干活
3. **Observe（观察）**：评估结果是否满足预期
4. 回到下一轮 Reason……前面的行动结果作为输入，直到 Agent 判断得出目标答案

这个 Loop 循环是**对人类实际工作过程的模拟抽象**，类似 PDCA 戴明环。所有 Agent（coding、研究、做 PPT、客服……）表面不同，底层机制都是这个循环。LLM 本身仍在思考推理生成文本，只是 Agent 里生成的文本可以是"运行某个 Tool"这样的执行指令。

> 一个最小可行性 Agent（MVP）必须具备一个完整的"感知-思考-行动-观察"闭环。

循环强依赖两个条件：①执行结果要被保留并作为 Context 输入后续执行（否则每轮都是全新过程）；②需要指挥官统一协调循环与工具调用——由此引出 **Memory** 和 **Harness** 两个模块。**Agent 由四个核心构成：Loop、Tools、Memory、Harness。**

一个最小循环用伪代码表示不到十行，后面的所有机制都是在这几行上加约束：

```text
context = system_prompt + user_goal + initial_memory
for step in range(max_steps):
    action = llm(context)                       # Reason：模型决定下一步
    if action.is_final: return action           # 终止条件之一：模型给出最终答案
    observation = tools.execute(action, policy) # Act：在外层权限约束下执行
    context = memory.update(context, action, observation)  # Observe：观测回灌并记账
    if budget_exceeded or cancelled: break
```

## Why the Loop Works

LLM 单次生成是**开环**的：模型一次输出完整答案，中间没有外部世界校正；任务越长、步骤越多，早期错误越难在后续被纠正。循环把它变成**闭环控制**，带来三件事：

- **Grounding（接地）**：工具返回的真实观测——文件内容、测试结果、命令退出码、检索片段——进入下一轮 Context，模型不必只靠参数里的记忆猜。
- **Decomposition（分解）**：把「修好这个 bug」拆成定位文件 → 读代码 → 改代码 → 跑测试 → 根据失败调整，每一步只需在当前信息下做较小的决策。
- **Error Correction（纠错）**：失败、报错与空结果都是反馈，模型可以换工具、改参数或推翻假设；这也是为什么 Agent 的可靠性依赖于「观测是否真实、及时地回到模型」。

但循环**不创造能力**：如果模型反复选错工具或参数，循环只会放大错误；如果环境反馈有噪声或延迟，闭环也可能在错误假设上越跑越偏。所以后面的 Harness 才要加步数上限、重试、权限与观测，而不是无限循环。

## A Control-Loop View

把 Agent 写成一个离散时间系统，可以更清楚各组件的位置：

- **Context** $c_t$：模型第 $t$ 步能看到的全部输入（系统提示、任务、历史消息、工具结果、压缩摘要）。
- **Policy** $\pi_\theta$：模型根据 $c_t$ 采样一个行动 $a_t$（回答、调用某个工具、或宣布完成）。LLM 只负责这一步。
- **Environment / Tools** $E$：执行 $a_t$，返回观测 $o_{t+1}$，并可能改变外部状态（文件、数据库、网络）。
- **Context Update** $U$：把 $a_t$ 与 $o_{t+1}$ 写回上下文，必要时压缩、截断或替换为摘要：$c_{t+1}=U(c_t,a_t,o_{t+1})$。
- **Controller / Harness**：决定循环何时开始、何时停止、何时中断，约束 $\pi_\theta$ 能采取哪些行动以及失败后如何恢复。

这与强化学习里的 POMDP 直觉相通——状态不可完全观测，只能通过观测更新信念——但工程上的 Agent 通常**不训练策略**，而是用通用 LLM 当策略、用 Context 当工作记忆、用 Harness 当控制器。理解这一点，就不会把「换个更强模型」当成所有问题的答案：策略只是一环，观测质量、上下文更新和行动边界同样决定结果。

## Why Context Grows Faster Than You Think

Agent 的成本不是按「最终回答长度」算，而是按**每一轮送进模型的上下文**累计。假设初始上下文为 $c_0$，之后每步新增约 $k$ 个 token，第 $t$ 步上下文约为 $c_0+tk$；跑 $N$ 步，累计处理的 token 量约为

$$N c_0 + k\frac{N(N+1)}{2}=O(N^2)$$

也就是说，**步数翻倍，token 账单接近翻四倍**；即使有 prefix cache 减少重复 prefill 的计算，窗口占用和显存仍然随 $N$ 线性增长，最终会撞上上下文上限。这解释了 Theory 后文的大部分设计：

- 为什么需要 [Compaction](/docs/CS/AI/LLM/Agent/Theory/Compaction.md)：用可见性换步数；
- 为什么需要 [MultiAgent](/docs/CS/AI/LLM/Agent/Theory/MultiAgent.md) 的 SubAgent：把噪声隔离在子上下文，只回传摘要；
- 为什么需要 [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md)：控制步数、预算、重试与压缩时机。

## Failure Modes

循环能放大能力，也会放大错误。看懂一个 Agent 系统，重点看它怎么处理这几类失效：

| 失效模式 | 典型表现 | 主要应对机制 |
| :--- | :--- | :--- |
| 不终止 / 重复循环 | 反复调用同一工具、同一步骤打转 | 步数 / 预算上限、重复检测、停止条件与人工中断（[Paradigm](/docs/CS/AI/LLM/Agent/Theory/Paradigm.md)） |
| 目标漂移 | 子任务完成后忘了原目标，或被途中内容带偏 | 目标与计划外置、任务板 / TODO、按轮校验（[MultiAgent](/docs/CS/AI/LLM/Agent/Theory/MultiAgent.md)） |
| 上下文溢出 | 长会话撞窗口，早期约束丢失 | 压缩、摘要、检索与分层记忆（[Compaction](/docs/CS/AI/LLM/Agent/Theory/Compaction.md) / [Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md)） |
| 工具错误级联 | 一次失败后在错误假设上继续重试 | 结构化错误、重试上限、回滚与 checkpoint（[Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md)） |
| 越界 / 不可逆副作用 | 删文件、推主干、外发数据 | 沙箱、权限判定、人批与 fail-closed（[Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md) / [Security](/docs/CS/AI/LLM/Agent/Theory/Security.md)） |
| 错误观测 / 污染记忆 | 工具返回被注入、旧事实被当真 | 来源标注、过滤先于排序、回放与审计（[Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) / [Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md)） |

## How to Read an Agent System

面对任何一个真实 Agent，先别从功能清单看起，按五个问题拆：

1. **状态与上下文**：每一轮模型看到什么？历史怎么记录、怎么压缩、怎么跨会话沉淀？
2. **行动空间与工具契约**：模型能做哪些动作？工具如何描述、参数如何校验、执行结果如何回灌？
3. **控制与终止**：谁决定继续或停止？步数、预算、重试与中断怎么设？
4. **边界与安全**：哪些动作要审批或隔离？权限、沙箱与凭据放在哪一层？
5. **观测、恢复与评测**：执行轨迹能否回放？失败后能否恢复？怎样证明系统变好？

这五个问题分别对应后文的族谱：Paradigm / Harness / Memory / Permission / Observability / Evaluation；产品章节则是看不同团队在真实约束下如何回答它们。

## Four Components

一个成熟的 Agent 系统，都由以下四个核心模块组成：

![Agent 的四构成](img/agent-four-components.svg)

<p style="text-align: center;">图 1. Agent 的四构成：Loop 驱动，Tools 行动，Memory 记忆，Harness 托底：先看 Loop 与 Tools 的最短闭环，再看 Memory 管跨轮上下文，最后看 Harness 如何托底。</p>

### Loop

调用模型 → 执行工具 → 观察结果，循环往复直到任务完成。前文的循环、成本与失效分析已经展开机制，这里只说明它在四组件中的角色。

### Tool

**Tool 是可供 LLM 调用的一项具体能力**（打开浏览器、搜索网页、查询数据库……），像给大脑提供手脚。

- 需要明确的名称和描述（description）——LLM 和人一样，需要知道"按钮的功能说明"才能判断什么时候按哪个
- **最佳实践**：一个 tool 对应一项简单具体的任务，简单到 description 一两句话能说清——LLM 判断更准，执行效果越好
- 来源三类：系统预置、外部接入（MCP 开放标准协议）、自制
- **Tool 是能力，不是知识**：Tool 负责"能做什么、做了什么"，不承担"怎么做"——后者属于 Memory / 知识库的范畴

### Memory

为什么需要 Memory？Loop 要求上一次循环的执行结果和历史资料作为 Context 输入下一次循环——必须有地方把每次的 Context 存下来供读取。

当前 Memory 的工作方式实质是**每次执行过程中对 Context 文件的读取和增删改写**——这也是 Agent「越用越懂你」的原因：文件与文件夹结构比相似度更容易判断相关性，文件可改写，内容能随时更新。载体（向量库 → Markdown 知识库）只是表象，真正的设计问题在于**写什么、何时写、记在谁名下、读之前按什么过滤**——记忆的分类与读写路径、多用户多租户下的归属与隔离、生命周期与清理，见 [Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md)。

### Harness

Agent 作为系统不是魔法，需要处理一堆执行细节：

- 谁来发起并控制 Loop 循环？谁执行 Tools？谁管理 Context（尤其过长时）？
- 执行出错如何处理？工具调用的权限管控？何时让用户提供更多信息、确认是否往下进行？

**Harness 是 Agent 的底层架构、基础设施、操作系统**（可译作框架 / 编排 / 运行环境）。Codex、Claude Code、DeepSeek Harness 这类 Agent 产品，从工程角度看主要构成就是 Harness——像 Windows / macOS / Linux 之于应用程序。

在这些产品出现之前，搭一个 Agent 要自己用 Python 手搓：条件循环实现 Loop 调度、任务中止 / 重试、Context 间的注意力跳转……如今这些编排调度工作都被 Harness 接管。

四组件合起来的完整图景：

- **Loop 机制**：调用模型、工具，执行、重复，直到任务完成
- **Tools 执行**：行动能力（读文件、Shell、MCP）
- **Memory 知识库**：管理循环中的 Context，决定哪些内容进 context window
- **Harness**：基础设施——错误处理、权限验证（哪些操作自行把控、哪些请求用户允许；授权频率是门艺术：太频繁觉得事儿多，一路干到底又心虚）

最终可总结为：**Agent = LLM + Harness**。

## Pattern Map

六种核心设计模式，决定了「循环里的思考与行动怎么组织」。同样的 Reason-Act-Observe 四步，可以走一步看一步，也可以先画蓝图再施工，还可以干完之后自我批判迭代。每种范式的机制、代价、提示词设计与最小 TypeScript 实现见 [Paradigm](/docs/CS/AI/LLM/Agent/Theory/Paradigm.md)，本节只保留模式地图。

| 模式 | 一句话 | 什么时候用 |
| :--- | :--- | :--- |
| **ReAct** | 推理与行动每步交错，走一步看一步，动态纠错 | 开放式任务、需要根据中间结果灵活调整方向 |
| **Plan-and-Execute** | 先一次性产出完整计划，再按顺序或并行执行 | 可拆解的复杂任务，边界清晰、执行路径可预判 |
| **Reflection** | 执行之后接一层"自我评审 → 修订"的事后迭代 | 对输出质量要求高的场景（代码、写作、方案） |
| **Multi-Agent** | 多个 Agent 通过消息通信动态协作，专业分工 | 任务明确需要并行处理或多领域专家协作 |
| **Human-in-the-Loop** | 在资金、权限、敏感数据等操作上加入人工确认 | 生产环境的安全阀，涉及不可逆操作 |
| **SubAgent** | 主 Agent 派生出来处理子任务的子循环 | 上下文隔离、注意力聚焦、成本控制 |

> **不要过早引入 Multi-Agent**。一个强大的单 Agent 往往比多个简单 Agent 协作更稳定、更省钱。只有任务明确需要并行处理或专业分工时，才引入多 Agent。

> Reflection 不是第四个循环，它是套在循环外面的一层迭代。它的"执行"阶段本身就可以是 ReAct 或 Plan-and-Execute。

在实际项目中，这六种模式往往不是孤立使用的，而是根据业务场景灵活组合：

- **智能客服** = ReAct + Tool Use（查订单、查库存）+ Reflection（提升回答质量）
- **数据分析平台** = Planning + Multi-Agent + Human-in-the-Loop（数据敏感需审批）
- **代码生成助手** = ReAct + Reflection + Tool Use（执行代码、运行测试）

## Links

- [Agent 目录](/docs/CS/AI/LLM/Agent/README.md)
- [Paradigm：ReAct / Plan-and-Solve / Reflection](/docs/CS/AI/LLM/Agent/Theory/Paradigm.md)
- [Harness：对模型能力缺口的补偿面](/docs/CS/AI/LLM/Agent/Theory/Harness.md)
- [Memory：记忆的分类、读写与隔离](/docs/CS/AI/LLM/Agent/Theory/Memory.md)
- [Permission：沙箱与权限控制](/docs/CS/AI/LLM/Agent/Theory/Permission.md)
- [Compaction：上下文压缩](/docs/CS/AI/LLM/Agent/Theory/Compaction.md)
- [Skill：能力封装的最小单元](/docs/CS/AI/LLM/Agent/Theory/Skill.md)
- [MultiAgent：树、看板与交接](/docs/CS/AI/LLM/Agent/Theory/MultiAgent.md)
- [Security](/docs/CS/AI/LLM/Agent/Theory/Security.md) / [Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md) / [Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md) / [Cloud](/docs/CS/AI/LLM/Agent/Theory/Cloud.md) / [Multimodal](/docs/CS/AI/LLM/Agent/Theory/Multimodal.md)
- [Verification Notes：核实记录与未确认项](/docs/CS/AI/LLM/Agent/Theory/Verification.md)

## References

1. [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
2. [Cognitive Architectures for Language Agents](https://arxiv.org/abs/2309.02427)
3. [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)
4. [Anthropic: Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
5. [深入拆解 Agent 的工作机制和构成](https://mp.weixin.qq.com/s/H7gAhzx2F432z_ewBanP8A)
