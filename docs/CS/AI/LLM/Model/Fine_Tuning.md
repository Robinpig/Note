## Introduction

[Pre-Training](/docs/CS/AI/LLM/Model/Pretraining.md) 产出的是只会续写的 base model；要让它在你的业务里稳定输出、调用工具、按格式回答，通常有两条路：**不改权重的上下文工程**（Prompt、[RAG](/docs/CS/AI/RAG.md)）和**改权重的训练**（继续预训练、SFT、偏好优化、RLVR）。本页从工程视角回答：什么时候值得微调、全量与参数高效方法怎么选、数据与训练配方怎样配、上线前怎么评测与防回归。算法推导与各算法族的对比放在 [Post-Training](/docs/CS/AI/LLM/Model/Post_Training.md)，这里不重复。

<div style="text-align: center;">

![模型微调决策](../img/fine-tuning-decision.svg)

</div>

<p style="text-align: center;">图 1. 模型微调：先问瓶颈再选方法：上方按瓶颈分流到 Prompt / RAG / 微调 / 偏好与推理；下方是全量微调、PEFT 与后训练算法族。</p>

## First Decide: Prompt, RAG, or Fine-Tuning

微调不是默认选项。先定位失败类型，再决定动哪里：

| 失败表现 | 优先手段 | 原因 |
| :-- | :-- | :-- |
| 漏字段、格式不稳、不遵循指令 | 先改 Prompt / 结构化输出；仍不稳再 SFT | 改输入最快、可回滚；SFT 适合把格式固化进行为 |
| 缺少私域知识或时效事实 | RAG / 工具检索；知识量很大且需要内化时再继续预训练 | RAG 改知识不需重训，可引用来源 |
| 领域语气、分类标签、工具调用习惯不匹配 | SFT / LoRA | 属于行为与决策分布，适合用小样本示范改 |
| 同样输入下偏好某种风格 / 更严谨的回答 | DPO 等偏好优化 | 偏好信号比标准答案更容易构造 |
| 数学、代码等可验证任务推理不足 | RLVR / GRPO 等后训练 | 需要可判定对错的环境与奖励 |
| 想用小模型替代大模型降本 | 蒸馏 + 轻量微调 | 先把大模型输出与推理链蒸馏到小模型 |

一个常被忽略的顺序：**先建评测集再谈微调**。如果没有能稳定复现的失败样本集，微调后只能凭感觉判断「好像变好了」，上线风险很高。

## Full Fine-Tuning vs PEFT

### Full Fine-Tuning

更新模型全部参数，容量最大，也最贵：

- 需要存下权重、梯度与优化器状态，7B 级模型全量微调通常就是多卡工程；显存不够时用 ZeRO / FSDP 分片。
- 数据量足够、且任务与底座分布差异较大（新语言、强领域风格、需要新增大量知识）时更有价值。
- 容易**灾难性遗忘**：领域能力上去了，通用对话与指令遵循可能退化；需要混入通用数据或做模型 soup / 正则约束。
- 产出是完整权重，上线与普通模型相同。

### Parameter-Efficient Fine-Tuning（PEFT）

冻结底座，只训练少量新增或选定参数。最常用的是 **LoRA / QLoRA**：

- **LoRA**：把权重更新写成低秩分解 $\Delta W = BA$，其中 $B$ 为 $d\times r$、$A$ 为 $r\times k$，$r$ 远小于原维度。冻结 $W$，只训练 $A、B$；推理时可以把 $BA$ 合并回原权重，不增加推理延迟。
- **QLoRA**：底座以 4-bit 量化加载，LoRA 适配器以较高精度训练，显著降低显存门槛，适合单卡或少卡场景。
- **其他 PEFT**：Adapter 层、Prefix / Prompt Tuning 等；生产中最常见的仍是 LoRA 系，因为工具链成熟、适配器可插拔。
- **优点**：训练显存小、checkpoint 小、一个底座可服务多个租户 / 任务的适配器；**局限**：低秩容量有限，适合行为与风格适配，不适合硬塞大量新知识；rank、target modules、学习率都需要小规模消融。

| 维度 | 全量微调 | LoRA / QLoRA |
| :-- | :-- | :-- |
| 可训练参数 | 全部 | 约 0.1%–1% 量级（随 rank 与目标层变化） |
| 显存门槛 | 高，需并行或分片 | 低，7B 级常可单卡 / 少卡 |
| 适合场景 | 领域偏移大、数据充足 | 格式、风格、工具调用、小模型下沉 |
| 灾难性遗忘 | 风险较高 | 风险较低，但仍需通用回归评测 |
| 产物与部署 | 完整权重 | 小体积适配器，可合并或动态加载 |

## The Post-Training Toolbox

后训练不是单个算法，而是按目标组合的流水线。这里只给工程定位，数学与变体细节见 [Post-Training](/docs/CS/AI/LLM/Model/Post_Training.md)：

- **SFT（Supervised Fine-Tuning）**：用「指令 → 优质回答」示范教模型对话格式、任务模式与工具调用。数据质量与多样性通常比数量更关键（LIMA 的小规模高质量路线）。训练时要把 system / user 部分的 loss mask 掉，只对 assistant 回答计算损失。
- **偏好优化**：RLHF（奖励模型 + PPO）管线重；DPO 用「chosen / rejected」成对数据直接优化策略；ORPO、SimPO、KTO 等变体继续降低数据与显存门槛。
- **可验证奖励强化学习（RLVR）**：数学、代码、格式约束等有确定判分器，用 GRPO 等算法在可验证环境中做 rollout 与更新，是 2025–2026 年推理模型后训练的主流路线之一。
- **蒸馏**：用强模型生成答案或推理轨迹训练小模型，是「小模型降本」最常用的手段；注意只使用被允许的数据与输出。
- **继续预训练（CPT）**：如果目标是注入大量领域知识而不是改行为，先在领域无标注语料上继续做 CLM，再做 SFT / 偏好优化；顺序反了往往效果差。

## Data Engineering

微调效果的上限主要由数据决定：

- **数据格式一致**：SFT 样本统一用目标模型的 chat template，system、工具定义、多轮顺序必须与线上一致；如果线上有工具调用，训练数据也要覆盖工具 schema 与失败重试。
- **Loss mask**：只在 assistant 生成段计算 loss；把用户输入或 padding 计入 loss 会让模型学会复述问题。
- **覆盖真实的失败分布**：从线上日志与评测集收集模型实际答错的样本，而不是只收集容易的例子；保留一部分通用数据防回归。
- **质量优先**：去重、剔除自相矛盾与低质答案；小规模高质量数据往往优于大量带噪数据。合成数据可以用强模型生成，但要过滤、去重并混入人类数据。
- **偏好数据**：chosen / rejected 要针对同一 prompt，差异集中在希望模型学到的维度（更准确、更守格式、更少幻觉），否则模型学不到清晰信号。
- **严格划分**：训练 / 验证 / 测试按任务或用户隔离，避免同一 prompt 变体跨集合造成泄漏。

## Recipe and Hyperparameters

一个可落地的默认流程：

1. **建基线**：固定评测集、评分方式与解码参数，记录底座模型与 Prompt 基线的分数。
2. **小规模试跑**：用 100–1000 条样本、1–3 个 epoch 验证数据格式、模板与 loss 是否正常；观察验证集而不是只看训练 loss。
3. **选配方**：LoRA 常用 rank 8–64、学习率 $1e-4$ 到 $2e-4$、对 attention 的 q/k/v/o 与 MLP 投影层加适配器；全量微调学习率通常低一个量级。具体值要按模型与数据规模做小网格搜索。
4. **训练与早停**：按验证集选 checkpoint；关注 loss 曲线、梯度范数、吞吐与显存是否异常。
5. **合并与部署**：LoRA 可合并成完整权重，或保留适配器由推理框架按请求加载；推理引擎与量化方案见 [Serving](/docs/CS/AI/LLM/Model/Serving.md)。
6. **回归与灰度**：对比通用能力、安全拒答、格式遵循与延迟成本，再灰度放量。

## Evaluation and Failure Modes

- **只看训练 loss**：训练 loss 很低但验证集不涨，通常是过拟合或数据模板单一；要看任务级指标。
- **灾难性遗忘**：微调后领域任务涨了、通用对话和指令遵循掉了；解决方式是混通用数据、降低学习率 / rank、做回归评测。
- **模板错位**：训练用了 A 模板、推理用了 B 模板，表现为输出乱码、角色混淆或不停续写用户输入。
- **LoRA 容量误判**：想用 LoRA 注入大量新知识却效果有限；这类需求应考虑 CPT 或 RAG。
- **评测污染与自评偏差**：测试集混进训练数据，或用同一个强模型当裁判且不抽检，都会高估效果；保留人工抽检与独立测试集。
- **线上分布漂移**：离线评测通过不代表线上稳定；需要监控拒答率、格式错误率、工具调用成功率与用户反馈。

## Links

- [LLM：模型总纲](/docs/CS/AI/LLM/LLM.md)
- [Pre-Training：底座是怎样训练的](/docs/CS/AI/LLM/Model/Pretraining.md)
- [Post-Training：SFT、偏好优化与 PEFT 算法细节](/docs/CS/AI/LLM/Model/Post_Training.md)
- [Model Overview：模型选型与家族](/docs/CS/AI/LLM/Model/Overview.md)
- [Serving：推理服务与部署](/docs/CS/AI/LLM/Model/Serving.md)
- [RAG：检索增强生成](/docs/CS/AI/RAG.md)

## References

1. [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)
2. [QLoRA: Efficient Finetuning of Quantized LLMs](https://arxiv.org/abs/2305.14314)
3. [Training language models to follow instructions with human feedback（InstructGPT）](https://arxiv.org/abs/2203.02155)
4. [Direct Preference Optimization: Your Language Model is Secretly a Reward Model](https://arxiv.org/abs/2305.18290)
5. [ORPO: Monolithic Preference Optimization without Reference Model](https://arxiv.org/abs/2403.07691)
6. [SimPO: Simple Preference Optimization with a Reference-Free Reward](https://arxiv.org/abs/2405.14734)
7. [KTO: Model Alignment as Prospect Theoretic Optimization](https://arxiv.org/abs/2402.01306)
8. [DeepSeekMath（GRPO）](https://arxiv.org/abs/2402.03300)
9. [LIMA: Less Is More for Alignment](https://arxiv.org/abs/2305.11206)
10. [Parameter-Efficient Transfer Learning for NLP（Adapter）](https://arxiv.org/abs/1902.00751)
11. [PEFT 官方文档](https://huggingface.co/docs/peft/index)
12. [TRL 官方文档](https://huggingface.co/docs/trl/index)