## Introduction

[LLM](/docs/CS/AI/LLM/LLM.md) 的起点不是对话框，而是一个在海量无标注文本上训练出来的 **base model**：给定前文，预测下一个 token 的概率分布。本页讲这个底座是怎么造出来的——数据、tokenizer、训练目标、Scaling Law、并行训练与长上下文 / MoE 扩展；拿到 base model 之后怎样变成能对话、能调工具的模型，见 [Post-Training](/docs/CS/AI/LLM/Model/Post_Training.md)，怎样在业务数据上继续训练见 [Fine-Tuning](/docs/CS/AI/LLM/Model/Fine_Tuning.md)。

<div style="text-align: center;">

![预训练管线](../img/pretraining-pipeline.svg)

</div>

<p style="text-align: center;">图 1. 预训练管线：从原始语料到 base model：数据清洗与去重 → tokenizer → CLM 目标 → 并行训练与 Scaling Law；右侧是长上下文与 MoE 两类扩展。</p>

## The Pretraining Objective

现代 LLM 的预训练几乎统一为 **decoder-only 因果语言模型（Causal Language Model, CLM）**。设文本切成 token 序列 $x_1,\dots,x_T$，模型只允许看见当前位置之前的 token：

$$
P(x_1,\dots,x_T)=\prod_{t=1}^{T} P(x_t \mid x_{<t})
$$

训练目标是最小化下一 token 的交叉熵：

$$
\mathcal{L}=-\frac{1}{T}\sum_{t=1}^{T}\log P_\theta(x_t \mid x_{<t})
$$

这个目标有三个工程含义：

- **不需要人工标注**：监督信号就是文本里的下一个 token，数据规模可以推到万亿 token 级。
- **teacher forcing + 因果掩码**：训练时整段文本并行送入，靠掩码禁止每个位置看未来；推理时则逐 token 自回归生成，两者是对齐的。
- **能力来自压缩**：为了降低下一 token 的预测误差，模型被迫从语料里学语法、事实关联、推理模式和世界知识。它学的是分布，不是数据库——所以事实性仍然需要 [RAG](/docs/CS/AI/RAG.md) 与评测来兜底。

不同预训练目标的取向差异（CLM、MLM、T5、ELECTRA）见 [LanguageModeling](/docs/CS/AI/NLP/LanguageModeling.md)。今天的对话与推理模型都沿着 CLM 继续演化，差别主要在后训练阶段。

## Data Pipeline

预训练的第一瓶颈通常不是模型代码，而是**数据配方**。一条典型的数据流水线包含：

| 阶段 | 典型操作 | 主要防的问题 |
| :-- | :-- | :-- |
| 采集 | 网页、书籍、代码、论文、多语言语料；记录来源与时间 | 来源单一、版权与合规不清 |
| 抽取与清洗 | 正文抽取、语言识别、字符集修复、模板去噪 | 导航栏 / 广告 / 乱码污染分布 |
| 质量过滤 | 规则启发式（长度、符号比例、重复行）+ 质量分类器 | 低质文本、机器翻译串 |
| 去重 | 精确 URL / 哈希去重 + MinHash / LSH 模糊去重 | 记忆化、浪费训练算力 |
| 去污染 | 对评测集做 n-gram 匹配并剔除 | 榜单虚高、无法判断泛化 |
| 配比与课程 | 网页 / 代码 / 数学 / 多语言按比例混合；阶段式退火 | 能力偏科、长尾能力退化 |

实践中还有两条常被忽略的约束：

- **领域知识要靠继续预训练（CPT）或中训注入**：SFT 更擅长教格式与行为，不适合把大量新事实压进模型权重；需要领域知识时，先在领域无标注语料上继续做 CLM，再做 SFT。
- **合成数据不是免费的**：用强模型改写、生成教科书或代码数据可以缓解数据墙，但需要去重、过滤与保留人类种子数据，否则模型可能放大自身偏差、陷入分布退化。

## Tokenizer

Token 是模型的计算与计费单位。常见做法是 **BPE / byte-level BPE / SentencePiece**：从字节或字符出发，反复合并高频相邻片段，得到一个固定词表；文本先切成 token id，再送入 embedding。

- **词表大小**通常在 3 万到 15 万量级。词表越大，单 token 覆盖的文本越长、序列越短，但 embedding 与输出层参数更多，稀有 token 训练更少。
- **tokenizer 与模型绑定**：词表在预训练开始前确定并冻结；换 tokenizer 等于换输入分布，不能直接把权重拿来做后训练。
- **中文与代码要单独评估 token 效率**：同一段中文或代码在不同 tokenizer 下的 token 数可能差出数倍，这直接体现在上下文占用与 API 账单上。
- **chat template 要对齐**：对话模型训练和推理必须使用同一套特殊 token（system / user / assistant / end-of-turn）；模板错位是微调后输出格式崩坏的高频原因。

## Scaling Laws

Scaling Law 让「把模型做大」从押注变成可以预算的工程问题：

- **Kaplan 等（2020）**：在很宽范围内，语言模型损失随参数量、数据量、训练算力分别呈幂律下降。
- **Chinchilla（2022）**：给定固定算力预算，参数量与训练 token 数应当同步放大；计算最优配比大致是 **每个参数约 20 个 token**，此前不少大模型属于「参数过大、训练数据不足」。
- **推理成本改写配方**：2024 年之后，大量模型选择在较小参数上多训 token（过训练），因为训练只花一次钱，推理要按调用量持续付费。此时 loss 与「每 token 推理成本」需要一起看。
- **规模带来涌现与上下文学习**：GPT-3 展示了不改权重、只靠提示里几个示例就能完成新任务（in-context learning）；「涌现能力」是否连续、如何测量仍有争议，不能把某一条曲线的拐点当成保证。

## Parallel Training

单卡放不下、单卡训太慢时，训练被拆到多卡 / 多机。主流手段不是单点，而是组合使用：

| 并行方式 | 切什么 | 适合放大的瓶颈 | 主要代价 |
| :-- | :-- | :-- | :-- |
| 数据并行（DP） | 切数据 batch，每卡保留完整模型 | 吞吐；模型能放进单卡时首选 | 梯度 all-reduce 通信 |
| ZeRO / FSDP | 把优化器状态、梯度、参数分片到各卡 | 显存不足；模型能按层切分 | 前向 / 反向临时聚合参数 |
| 张量并行（TP） | 切单层内的矩阵乘（头 / 隐藏维） | 单层激活或权重太大 | 层内高频 all-reduce，需高速互联 |
| 流水线并行（PP） | 按层切 stage | 层数多、跨机扩展 | 气泡与调度复杂度 |
| 序列并行 | 切序列长度维 | 长上下文训练 | 注意力实现需配合 |

工程上通常按 **3D 并行（DP × TP × PP）** 组合，再叠加：

- **混合精度**：BF16 是当前默认，H100 / 新一代加速卡上逐步引入 FP8 训练；需要对 loss scale、数值不稳定做监控。
- **激活重计算（gradient checkpointing）**：用计算换显存，允许更大的 batch 或更长序列。
- **梯度累积**：在显存受限时拼出更大的有效 batch。
- **容错与 checkpoint**：多机长跑必然遇到节点故障，要支持从最近 checkpoint 恢复，并尽量让 checkpoint 写入不阻塞训练。

常见实现是 Megatron-LM（TP / PP 与高效层实现）与 DeepSpeed / PyTorch FSDP（ZeRO 系显存分片）；具体选型取决于卡型、互联带宽与集群规模。

## Training Stability

大模型预训练最常见的事故不是架构错误，而是 **loss spike 与训练发散**。稳定的配方通常包含：

- 优化器用 AdamW，配合 warmup 与余弦 / 线性衰减；学习率与 batch size 联动调节。
- 梯度裁剪（常见阈值为 1.0）与梯度范数监控；异常时优先回滚到 spike 前的 checkpoint，再调整学习率或数据配比重跑。
- 定期在固定验证集上评估，而不是只看训练 loss；训练 loss 下降但验证 loss 变差，往往意味着过拟合或数据污染。
- 保留可复现的数据顺序与 checkpoint 元数据（token 数、step、学习率、数据配比），否则问题很难定位。

## Long Context and MoE

这两个方向是「预训练底座继续扩展」的主线：

**长上下文**：原始 self-attention 对序列长度是 $O(n^2)$。扩展上下文通常同时动三处：

- 位置编码：RoPE 插值、YaRN 等频率缩放，配合长文本继续预训练；
- 注意力实现：FlashAttention 降低显存与访存开销；稀疏 / 线性注意力降低复杂度；
- 服务侧：KV cache 随上下文线性增长，长上下文推理还要处理 prefill 成本与缓存分层。

**MoE（Mixture of Experts）**：把 FFN 换成多个专家加一个 router，每个 token 只激活 top-k 个专家。总参数量可以很大，但单 token 计算量接近小模型；难点在路由负载均衡（需要辅助损失或容量控制）、专家并行通信与显存占用。DeepSeekMoE 等路线进一步使用更细粒度专家 + 共享专家；混合注意力 + MoE 已成为 2026 年前后多家厂商的架构收敛方向（见 [模型总览](/docs/CS/AI/LLM/Model/Overview.md)）。

## Failure Modes Worth Knowing

- **数据污染与记忆化**：评测题混入预训练语料，会让榜单虚高、模型只会背答案；去重和去污染必须在上线前做。
- **Tokenizer 不匹配**：拿 A 模型的 tokenizer 去训 B 模型的权重，或微调 / 推理 chat template 不一致，表现为格式崩坏、特殊 token 失效。
- **数据配比失衡**：代码 / 数学加得太多会挤掉通用语言与多语言能力；需要在目标能力与通用回归之间做消融。
- **只扩参数不扩数据**：在 Chinchilla 视角下属于欠训练，loss 还没收敛就结束，推理成本也没有优势。
- **忽视推理成本**：训练配方要同时看「达到目标能力需要多少 token 训练」与「线上每 token 多少钱」，否则会把成本推给服务侧。

## Links

- [LLM：模型总纲](/docs/CS/AI/LLM/LLM.md)
- [Post-Training：从 base model 到 chat model](/docs/CS/AI/LLM/Model/Post_Training.md)
- [Fine-Tuning：模型微调的工程落地](/docs/CS/AI/LLM/Model/Fine_Tuning.md)
- [Transformer：架构与长上下文根因](/docs/CS/AI/Transformer.md)
- [LanguageModeling：语言模型谱系与预训练目标](/docs/CS/AI/NLP/LanguageModeling.md)

## References

1. [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
2. [Language Models are Few-Shot Learners（GPT-3）](https://arxiv.org/abs/2005.14165)
3. [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361)
4. [Training Compute-Optimal Large Language Models（Chinchilla）](https://arxiv.org/abs/2203.15556)
5. [The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783)
6. [ZeRO: Memory Optimizations Toward Training Trillion Parameter Models](https://arxiv.org/abs/1910.02054)
7. [Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism](https://arxiv.org/abs/1909.08053)
8. [FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness](https://arxiv.org/abs/2205.14135)
9. [RoFormer: Enhanced Transformer with Rotary Position Embedding](https://arxiv.org/abs/2104.09864)
10. [Mixtral of Experts](https://arxiv.org/abs/2401.04088)
11. [DeepSeekMoE: Towards Ultimate Expert Specialization in Mixture-of-Experts Language Models](https://arxiv.org/abs/2401.06066)
12. [YaRN: Efficient Context Window Extension of Large Language Models](https://arxiv.org/abs/2309.00071)