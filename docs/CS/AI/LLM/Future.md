## Introduction

这一页回答「LLM 接下来往哪走」，但先说清读法：这里写的是**按当前瓶颈归类的主线、代表工作与争议**，不是确定预测，也不把厂商发布节奏当成技术结论。读完后应能判断：哪些方向已经被工程验证、哪些还在实验室、哪些只是营销叙事。模型当下怎么选型见 [Model Overview](/docs/CS/AI/LLM/Model/Overview.md)；Agent 怎样把模型变成可执行系统见 [Agent](/docs/CS/AI/LLM/Agent/README.md)。

<div style="text-align: center;">

![LLM 未来路线图](./img/future-map.svg)

</div>

<p style="text-align: center;">图 1. LLM 的未来主线：从更大模型到更会思考的系统：六条主线按推理、记忆、多模态、Agent、效率、安全分组；底部是两个读图提醒。</p>

## From Pre-Training Scaling to Test-Time Scaling

预训练 scaling 的收益仍在，但边际成本越来越高；2024 年之后最重要的范式变化，是把算力从「训得更大」部分转向「**推理时想更久**」：

- **测试时计算（test-time compute）**：同一模型在推理时生成更长的思维链（CoT）、并行采样多个候选、做树搜索或用验证器挑答案，可以在数学、代码等任务上换到更高准确率；关键在于验证器或奖励信号是否可靠（见 *Scaling LLM Test-Time Compute Optimally*、*Let's Verify Step by Step*）。
- **推理模型**：OpenAI o 系列之后，DeepSeek-R1、Gemini 2.5 / 3 系列、Qwen3、Claude 等相继把「长思考 + 可验证奖励强化学习」做成产品能力；数学、代码、形式化证明等可自动判分的任务进步最快。
- **RLVR（Reinforcement Learning with Verifiable Rewards）**：用确定性的答案校验器给奖励，替代易被 reward hacking 的神经网络奖励模型；GRPO 等算法降低了训练门槛。DeepSeek-R1 展示了纯 RL 也能激发推理，但纯 RL 在通用写作等开放任务上仍有局限。
- **争议**：推理时计算是不是「用钱买准确率」、能否泛化到开放域、长思考的 token 成本如何控制；此外业界在讨论是否已经撞上高质量公开文本的数据墙，以及数据配比与合成数据的收益是否可持续。

## Long Context and Memory

模型上下文从 4K–8K 扩到 128K–1M+，但「能塞进去」不等于「能用好」：

- **架构与训练**：RoPE 频率缩放（YaRN 等）+ 长文本继续预训练 + FlashAttention；稀疏 / 线性注意力与状态空间模型（Mamba、RWKV 等混合架构）试图把长序列成本降到近线性，但纯线性模型在检索密集型任务上仍常落后于全注意力。
- **服务成本**：KV cache 随上下文线性增长，长上下文推理需要缓存分层、压缩或稀疏化；prefill 成本与首 token 延迟成为新的产品约束。
- **有效长度 vs 标称长度**：很多模型宣称 1M 上下文，但「大海捞针」通过不代表多跳推理、跨文档聚合也能用；评测要看长文任务而不只是针尖检索。
- **Agent 记忆**：上下文窗口再长也不能替代持久记忆。Agent 需要把历史对话、工具结果、用户偏好沉淀成可检索的长期记忆，并处理抽取、更新、遗忘与隐私；理论与工程拆解见 [Agent Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md)。

## Multimodality and World Models

- **原生多模态**：从「LLM 外挂视觉编码器」转向文本、图像、音频、视频统一 token / 统一 Transformer；Gemini 系列、GPT-4o 之后的路线强调端到端实时语音与视觉交互。
- **视觉语言模型（VLM）**：图文问答、文档理解、GUI 理解已经大量用于 OCR、界面自动化与多模态 RAG；难点在细粒度空间定位、长视频与多图推理。
- **VLA 与世界模型**：机器人操作把视觉-语言-动作联合建模（RT-2 之后大量 VLA 工作）；Genie 等世界模型尝试从视频学习可交互环境。它们和 LLM 共享 Transformer 与 scaling 思路，但数据来自真实世界，闭环验证比文本难得多。
- **争议**：多模态融合应该多早？视觉是否必须离散成 token？世界模型的「可交互」能否直接用于训练决策？目前多数演示距离稳定生产仍有差距。

## Agentic RL and Environments

Agent 是 LLM 落地最活跃的方向之一，也是未来几年训练范式的核心变量：

- **工具与环境**：ReAct、Toolformer 确立了「推理—调用—观察」循环；MCP 统一模型与工具 / 数据源的连接协议，A2A 等探索多 Agent 协作。协议见 [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)。
- **Agentic RL**：不再只奖励最终答案，而是在可执行环境里对多步轨迹给奖励——代码沙箱、网页浏览、软件工程（SWE-bench）、操作系统操作（OSWorld）、企业工作流。难点是奖励稀疏、环境可复现、防 reward hacking 与沙箱安全。
- **评测走向真实任务**：从单轮问答转向长时程、多工具、可验证的任务；AgentBench、SWE-bench、τ-bench 等试图衡量完整任务完成率，而不仅是某一步回答质量。
- **工程化**：harness（工具编排、权限、重试、可观测）与模型同样重要；安全上要防提示注入、越权工具调用与数据外泄。平台与框架见 [Agent 平台](/docs/CS/AI/LLM/Platform/Platform.md)。

## Efficiency: MoE, Small Models, and Systems

- **稀疏架构**：MoE 通过路由 top-k 让总参数与激活参数解耦，DeepSeek 系列把细粒度专家 + 共享专家做成可服务化方案；混合注意力 + MoE 成为 2025–2026 年多家模型的共同选择。
- **推理系统**：vLLM / PagedAttention、FlashAttention、投机解码、前缀缓存、FP8 量化等持续压低每 token 成本；模型能力竞争越来越像「模型 × 系统」竞争，见 [Serving](/docs/CS/AI/LLM/Model/Serving.md)。
- **小模型与蒸馏**：强模型蒸馏 + 少量 RL / 微调让小模型在特定任务上接近大模型；端侧小模型负责低延迟与隐私场景，与云侧大模型形成分层。
- **争议**：小模型是否会在通用 Agent 任务上被大模型越拉越远？MoE 的显存成本与路由复杂度在中小规模部署时是否划算？这些需要按业务算总账。

## Safety, Alignment, and Evaluation

能力越强，安全与评测越不能靠「上线后再说」：

- **可扩展监督（Scalable Oversight）**：当任务复杂到人类难以直接评判时，用辩论、递归奖励建模、可解释性工具辅助监督；这是长期难题，不只是过滤敏感词。
- **可解释性**：mechanistic interpretability 试图在神经元 / 电路层面理解模型；进展可辅助安全审计，但距离覆盖前沿模型全部行为仍有距离。
- **Agent 安全**：提示注入、工具滥用、越权访问、记忆污染是 Agent 特有风险；需要最小权限、沙箱、输入输出护栏与审计日志，相关实践见 [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)。监管与风险框架可参考 [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) 与 [EU AI Act](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)。
- **评测危机**：静态基准容易被污染、饱和；动态评测、私有保留集、在线任务指标与人工抽检需要组合使用。大型语言模型综述（A Survey of Large Language Models）系统盘点了能力、训练与风险，可作为术语与文献入口。
- **AGI 叙事**：Sparks of AGI 等论文用早期 GPT-4 论证「通用智能火花」，但 AGI 定义、测量与时间表仍有大量争议；工程上更实用的是盯住可验证任务上的能力曲线，而不是追逐名词。

## Consensus and Open Questions

**相对有共识的方向**：

- 推理时计算与可验证奖励 RL 会继续提升数学、代码、工具使用等可验证任务；
- 长上下文、MoE、推理系统优化会继续压低单位 token 成本；
- Agent 需要记忆、工具协议、沙箱与评测，模型之外的系统工程价值上升；
- 安全从内容过滤扩展到 Agent 权限、可解释性与动态评测。

**仍有争议的问题**：

- 预训练 scaling 是否还有足够大的下一档收益？数据墙能否被合成数据与多模态数据突破？
- 长上下文的「有效长度」能追平标称长度吗？还是记忆与检索会在架构中占据固定位置？
- Agentic RL 的奖励如何设计才能不 reward hacking，并泛化到开放环境？
- 模型能力与推理成本的最优平衡点在哪里？小模型 + 强 harness 能否覆盖多数企业任务？
- AGI 时间表与定义：目前没有可被广泛接受的量化标准。

## How to Read the Future

面对任何「下一代模型」新闻，可以用四个问题过滤：

1. **证据是什么**：是同行评审 / 技术报告 / 可复现评测，还是演示视频与营销稿？
2. **在什么任务上**：可验证任务（数学、代码）的进步通常不能直接外推到开放域写作与长时程 Agent。
3. **成本多少**：每任务 token 数、延迟、失败重试与人审成本是否可承受？
4. **能进生产吗**：权限、可观测、回归评测、人工兜底是否齐备？

## Links

- [LLM：模型总纲](/docs/CS/AI/LLM/LLM.md)
- [Pre-Training：底座训练](/docs/CS/AI/LLM/Model/Pretraining.md)
- [Fine-Tuning：模型微调](/docs/CS/AI/LLM/Model/Fine_Tuning.md)
- [Post-Training：后训练算法族](/docs/CS/AI/LLM/Model/Post_Training.md)
- [Agent：Agent 枢纽页](/docs/CS/AI/LLM/Agent/README.md)
- [Agent Memory：记忆理论与工程](/docs/CS/AI/LLM/Agent/Theory/Memory.md)
- [MCP：模型上下文协议](/docs/CS/AI/LLM/Protocol/MCP.md)
- [Serving：推理服务](/docs/CS/AI/LLM/Model/Serving.md)

## References

1. [Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters](https://arxiv.org/abs/2408.03314)
2. [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning](https://arxiv.org/abs/2501.12948)
3. [s1: Simple test-time scaling](https://arxiv.org/abs/2501.19393)
4. [Let's Verify Step by Step](https://arxiv.org/abs/2305.20050)
5. [Mamba: Linear-Time Sequence Modeling with Selective State Spaces](https://arxiv.org/abs/2312.00752)
6. [Simple linear attention language models balance the recall-throughput tradeoff](https://arxiv.org/abs/2402.18668)
7. [Genie 3: A new frontier for world models](https://deepmind.google/discover/blog/genie-3-a-new-frontier-for-world-models/)
8. [RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control](https://arxiv.org/abs/2307.15818)
9. [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
10. [Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761)
11. [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770)
12. [OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments](https://arxiv.org/abs/2404.07972)
13. [τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045)
14. [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437)
15. [A Survey of Large Language Models](https://arxiv.org/abs/2303.18223)
16. [Sparks of Artificial General Intelligence: Early experiments with GPT-4](https://arxiv.org/abs/2303.12712)
17. [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
18. [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
19. [EU AI Act](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)
20. [Model Context Protocol 官方文档](https://modelcontextprotocol.io/)