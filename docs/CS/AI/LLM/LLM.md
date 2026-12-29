## Introduction

大模型（LLM）狭义上指以 decoder-only [Transformer](/docs/CS/AI/Transformer.md) 为骨架、在海量无标注文本上做下一 token 预测、再经后训练适配对话与工具调用的语言模型，主要应用于自然语言理解和生成等领域；广义上还包括机器视觉（CV）大模型、多模态大模型和科学计算大模型等。它由大量参数（通常数十亿个权重或更多）组成，属于使用自监督或半监督学习从大规模未标注文本中训练出来的一类[人工神经网络](/docs/CS/AI/CNN.md)。

把定义拆成一条可实现的链条：**文本先经 tokenizer 切成 token，查 embedding 表得到向量并注入位置信息（RoPE），送入堆叠的 decoder-only Transformer 层，最后由 LM head 输出下一个 token 的概率分布；预训练用海量语料最小化 next-token 交叉熵，后训练再把它变成会对话、能调工具的模型。** 推理时 prefill 并行读入上下文、decode 逐 token 采样，KV cache 复用历史。这就是「LLM 是什么、怎样实现」的最短回答；预训练的数据、并行训练与 Scaling Law 见 [Pre-Training](/docs/CS/AI/LLM/Model/Pretraining.md)，微调的工程落地见 [Fine-Tuning](/docs/CS/AI/LLM/Model/Fine_Tuning.md)，未来方向见 [Future](/docs/CS/AI/LLM/Future.md)。

<div style="text-align: center;">

![LLM 的最小实现栈](./img/llm-stack.svg)

</div>

<p style="text-align: center;">图 1. LLM 的最小实现栈：token → 概率 → 系统：tokenizer 与 embedding 把文本变成向量，decoder-only Transformer 逐层计算，LM head 输出下一个 token 分布；预训练与后训练决定它最终是什么模型。</p>

## Limitations of LLMs

- **只会说不会做**——它能告诉你"你可以去天气 App 查一下"，但它自己不会去查
- **没有记忆**——上下文窗口一满就"失忆"，跨会话什么都没留下
- **知识截止**——训练数据有截止日期，昨天发生的事它不知道
- **不会规划**——你让它"做一份竞品分析"，它只会线性回答，不会自己拆解成"先搜集资料、再逐个分析、再对比价格"这样的步骤

驱动真实 LLM 的关键在于提示工程（Prompt Engineering）——同一模型，提示写法的差距往往大过换一个档位的模型，系统写法见 [Prompt](/docs/CS/AI/Prompt.md)

## Classification in This Repository

这个目录按**「模型 → 协议 → Agent → 平台」**四层组织，四层恰好是「一个 LLM 应用从选模型到上线」的真实顺序：

| 目录 | 装什么 | 入口 |
| :--- | :--- | :--- |
| `Model/` | 模型本体与厂商：型号、架构、定价、权重与许可 | [模型总览](/docs/CS/AI/LLM/Model/Overview.md) |
| `Protocol/` | 跨厂商的接入协议：工具调用、MCP、A2A | [Tools](/docs/CS/AI/LLM/Protocol/Tools.md) |
| `Agent/` | 包裹模型的运行框架与编程 Agent，按机制 / 产品 / 演进分三层 | [Agent 目录](/docs/CS/AI/LLM/Agent/README.md) |
| `Platform/` | 可视化把模型组装成服务的现成产品 | [LLM 应用开发平台](/docs/CS/AI/LLM/Platform/Platform.md) |

先说清这个目录最常见的混淆点：**「模型」和「模型上的东西」不是一回事**。DeepSeek 有模型，也开源了 agent 框架（dsh）；Anthropic 有 Claude 模型，也有 Claude Code 工具。两者在工程上完全不同——模型是 API 定价的消费者，Agent 是 API 的调用方。所以它们分处 `Model/` 与 `Agent/`，前者关心上下文长度与每百万 token 的价格，后者关心 loop、工具与记忆。搞混这一点，选型时会拿完全不同的指标去比。

## Model Basics

LLM 在结构上就是"把 [Transformer](/docs/CS/AI/Transformer.md) 的 decoder-only 变体堆到很大，再用海量语料做自监督预训练"。因此许多看起来像产品问题的现象，根因都在架构里（详见 [Transformer](/docs/CS/AI/Transformer.md)）：

| LLM 侧的现象/术语 | Transformer 侧的根因 |
| ---------------- | ------------------- |
| 上下文窗口有限、超长文本昂贵 | self-attention 时间/空间复杂度为 O(n²) |
| KV cache 吃显存、并发上不去 | 自回归 decode 需缓存历史 K/V，显存 ∝ 层数 × kv 头数 × d_head × 长度 |
| 首字延迟（TTFT） vs 生成速度 | prefill 算力密集、decode 带宽密集两个阶段 |
| 幻觉 | 建模目标是 token 分布而非事实，靠 [RAG](/docs/CS/AI/RAG.md) 从外部补事实 |
| 位置信息、长文本外推 | 位置编码：RoPE / ALiBi 及其插值扩展 |

## From Base Model to Chat Model

上面预训练产出的 base model，出厂时只会续写文本——你问它问题，它可能接着提问。市面上那些会对话、守边界、能调工具的模型，都是在预训练之后又过了几道后训练：SFT 教交互格式，偏好优化（DPO 一系或 GRPO + 可验证奖励）教"什么算好"，PEFT（LoRA/QLoRA）决定这一切要花多少卡，蒸馏决定能不能便宜复刻。算法族与数据形状见 [Post-Training](/docs/CS/AI/LLM/Model/Post_Training.md)；什么时候该微调、全量还是 LoRA、数据与评测流水线怎么配，见 [Fine-Tuning](/docs/CS/AI/LLM/Model/Fine_Tuning.md)——选型时"开源 base 自己调"与"直接调 API"的账，本质上就是这条流水线的账。再往前看，推理时计算、长上下文与记忆、多模态、Agentic RL 等方向见 [Future](/docs/CS/AI/LLM/Future.md)。

## From 'Can Talk' to 'Can Do': Closing the Model's Four Gaps

前面列的四个局限，其实指向同一件事——**LLM 缺的不是更多参数，而是一个能在真实环境里执行、持久记住、并且会自我纠错的包裹层**。这个包裹层就是 Agent，它的四构成（Loop / Tools / Memory / Harness）在 [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) 里有完整拆解。这一层内部按**机制 / 产品 / 演进**再分三层，入口是 [Agent 目录](/docs/CS/AI/LLM/Agent/README.md)。循环内部的"思考与行动"到底有哪几种组织方式——ReAct / Plan-and-Solve / Reflection 三种经典范式与一个 TypeScript 最小实现——见 [Paradigm](/docs/CS/AI/LLM/Agent/Theory/Paradigm.md)。

其中真正决定成败的是 Harness，而它最反直觉的一点写在 [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) 里：**Harness 是对模型能力缺口的补偿面**。模型每强一分，曾经必需的组件就该抽掉一层；照抄别人的组件清单并不会让你的 Agent 变强，反而可能在长任务里拖后腿。所以那篇笔记值得读的不是"有哪些组件"，而是"现在该补哪一块、该拆哪一块"的判断方法。

工具这一环单独拎出来，因为这里最容易搞错归属：很多人以为「调用工具」是模型的能力，实际上模型只负责输出结构化的调用意图，真正执行动作、把结果回灌上下文的是外层框架——这一层的梳理见 [Tools](/docs/CS/AI/LLM/Protocol/Tools.md)。而工具如何做到"一次实现、处处接入"，目前的事实标准是 [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)（常被比作 AI 应用的 USB-C）。再往前一步，当协作发生在多个 Agent 之间而不是 Agent 与工具之间时，缺的是另一层协议，那便是与 MCP 互补的 [A2A](/docs/CS/AI/LLM/Protocol/A2A.md)。

一句话串起来：**模型负责决策，Harness 负责执行，MCP 解决工具和 N 个 Agent 的对接成本，A2A 解决 Agent 之间的对话成本。**

## Choosing a Model Itself

模型能力的问题最终会落成成本问题，而 2026 年的定价结构让这件事比想象复杂：同档位模型的输入价格正在收敛，但缓存倍率、长上下文是否加价、thinking token 按什么计价，这三项的差距远大于标价差距。比如同样把一个 900K token 的代码库一次性喂进去，按标价算一遍和按某家的无台阶结构算一遍，账单可以差三倍以上。

[模型总览](/docs/CS/AI/LLM/Model/Overview.md) 是这块的枢纽，横向汇总了闭源三家与中国模型的价格、上下文与协议，并单列了最容易记错的几处（比如「Llama 4 非商用」是误传、国产旗舰的协议正在集体收紧、OpenAI 的 272K 是整单重算的台阶而非斜坡）。各家的完整型号表与架构演进在专页：[DeepSeek](/docs/CS/AI/LLM/Model/DeepSeek.md) 的峰谷分时定价与 encoder–decoder MoE、[OpenAI](/docs/CS/AI/LLM/Model/OpenAI.md) 的 GPT-6 家族与长上下文台阶、[Claude](/docs/CS/AI/LLM/Model/Claude.md) 的四档命名与自适应 thinking、[StepFun](/docs/CS/AI/LLM/Model/StepFun.md) 的 92 层窄深架构与训进策略里的 Context Compaction、[Qwen](/docs/CS/AI/LLM/Model/Qwen.md) 与[开源模型全景](/docs/CS/AI/LLM/Model/Open_Model.md) 的协议陷阱。当负载稳定到一定程度，云端按 token 计费就该换成自建——这条路见[本地部署与推理引擎](/docs/CS/AI/LLM/Model/Inference.md)；自建之后"为什么快、慢在哪"是 serving 系统的共同内核，见 [Serving](/docs/CS/AI/LLM/Model/Serving.md)。

还有一类模型不在「会不会写文本」这条轴上：[Jev](/docs/CS/AI/LLM/Model/Jev.md) 是 TypeSafe 的 **System One model**，架构层面就不生成文本，只输出类型化判断与校准过的概率，用来承接 Harness 里那些「小而快」的决策调用（意图路由、风险门控、严重度打分）。它值得单列，是因为第一次让 `if confidence > 0.9` 这种阈值判断有了统计学意义——RLHF 之后的 LLM 概率是**自信语气**，校准之后的决策概率才是**可信信号**。选型时的判据、以及它替代不了生成模型的边界，都写在那一页。

## Make It Better the More You Use It

能完成任务只是及格线。[Self-Evolving](/docs/CS/AI/LLM/Agent/Practice/Self-Evolving.md) 关心的是另一件事：一次会话里的经历，能不能沉淀成下次可用的能力。它把这件事拆成上下文/记忆进化与结构进化两条路径，并配套了评测、CI/CD 和人在其中的位置。想知道这条路真跑起来长什么样，[Hermes](/docs/CS/AI/LLM/Agent/Practice/Hermes.md) 是个完整落地标本——三层记忆、定时唤醒、Skill 自创建都在里面。

## Not Building Your Own Harness: The Platform Path

如果你不想从零搭这套东西，另一条路是用现成的平台（可视化画布 + 内置 RAG + 现成运维）。这笔账的本质是**用可控性和迁移成本换开发速度**：画布是厂商的产品表面，风向一变最先被砍的往往就是它，真正能沉淀的是 SDK、协议和数据模型。选型时先问数据能不能出内网，候选名单会立刻缩短——[LLM 应用开发平台](/docs/CS/AI/LLM/Platform/Platform.md) 是这块的枢纽，把玩家分成五类并划了边界。

几个常被放在一起比的产品，差异其实比想象中大：[Coze](/docs/CS/AI/LLM/Platform/Coze.md) 的独特点是"开发 + 评测观测"原生一体（Studio 搭 agent、Loop 调效果）；[Dify](/docs/CS/AI/LLM/Platform/Dify.md) 强在 RAG 管线可调得深、插件生态成熟；[HiAgent](/docs/CS/AI/LLM/Platform/HiAgent.md) 是火山引擎面向企业私有化的那条线，核心命题是组织里的多个 Agent 如何协同分工。反过来，如果主要诉求是吃透复杂文档（表格、扫描件、带版式的 PDF），要看的不是通用平台，而是偏科生 [RAGFlow](/docs/CS/AI/LLM/Platform/RAGFlow.md)。

画布和代码也不必二选一：[Langflow](/docs/CS/AI/LLM/LangTool/Langflow.md) 允许一边可视化编排一边改组件源码、导出成 Python；而团队本就 Python 为主、希望类型系统直接约束 LLM 输出时，[Pydantic AI](/docs/CS/AI/LLM/LangTool/PydanticAI.md) 是从第一天就按生产标准设计的那一派。

以上都是"用别人的平台"。另一条路是自己攒：[LangChain](/docs/CS/AI/LLM/LangTool/LangChain.md) 给出模型与工具的跨厂商抽象，[LangGraph](/docs/CS/AI/LLM/LangTool/LangGraph.md) 在它下面给出有状态图运行时——循环重试、断点恢复、人工审批闸门都落在这一层。这条代码框架线与平台线各自适合谁、同层还有哪些玩家，[LLM 应用开发框架](/docs/CS/AI/LangTools.md) 画了一张横向地图。Java 侧对应的两条路线是 [LangChain4j](/docs/CS/AI/LLM/LangTool/LangChain4j.md) 的声明式接口与 [Spring AI](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md) 的 advisor 链；后者的工具循环、会话压缩与结构化输出都按源码级整理在那一簇笔记里。

框架再往下，真在终端直接跑起来的 coding agent 产品也在这个谱系里：[Pi](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md) 把"核心能力最小化、靠扩展叠加"做到极致，其内部运行时就是上面 Agent / Harness 抽象在 TypeScript 工程里的落地；其内部实现（包分层、两层协作循环、工具批次链路）整理在 [Pi 枢纽的架构章节](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md?id=architecture)，主循环原理另见 [AgentLoop](/docs/CS/AI/LLM/Agent/Product/Pi/AgentLoop.md)，对照本篇的 Loop / Tools / Memory / Harness 四构成看最清楚。

## Links

- [Pre-Training：模型底座是怎样训练的](/docs/CS/AI/LLM/Model/Pretraining.md)
- [Post-Training：SFT、偏好优化与 PEFT](/docs/CS/AI/LLM/Model/Post_Training.md)
- [Fine-Tuning：模型微调的工程落地](/docs/CS/AI/LLM/Model/Fine_Tuning.md)
- [Future：LLM 的未来方向](/docs/CS/AI/LLM/Future.md)
- [模型总览](/docs/CS/AI/LLM/Model/Overview.md)
- [Agent 目录](/docs/CS/AI/LLM/Agent/README.md)
- [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md)
- [Skill](/docs/CS/AI/LLM/Agent/Theory/Skill.md)
- [AI](/docs/CS/AI/AI.md)
- [NLP](/docs/CS/AI/NLP/NLP.md)
- [Higress AI Gateway](/docs/CS/Framework/Higress/AI_Gateway.md)
