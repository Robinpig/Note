## Introduction

AI（人工智能）研究如何让机器表现出**感知、推理、学习与决策**的能力。它一半是学科——模型凭什么能从数据里学到规律；一半是工程——怎么让训练好的模型在真实任务里可靠地干活。本页是 `docs/CS/AI/` 的枢纽：给出一张贯穿全领域的因果地图，并把每一层挂到它的分支枢纽上；各分支的细节只在各自的枢纽页展开，这里不重述。

整棵树沿着「**特征由谁来做**」这一条主线由浅入深：人工设计特征（传统机器学习）→ 网络端到端学表示（深度学习）→ 自注意力与大规模预训练（Transformer 与大模型）→ 给模型补上执行、记忆与边界（Agent 工程）。每换一次，瓶颈就下一层：

| 阶段 | 换掉的瓶颈 | 留下的新问题 |
| :-- | :-- | :-- |
| 传统机器学习 | 规则写不尽 | 特征仍靠人，假设空间有限 |
| 深度学习 | 人工特征 | 要数据、要算力，训练与调参成了新工种 |
| Transformer | RNN 不能并行、长程依赖逐级衰减 | self-attention 的 O(n²) → 上下文窗口、KV cache、长文成本 |
| 大语言模型 | 每个任务单独训一个模型 | 幻觉、知识截止、只会说不会做 → Prompt / RAG / Agent |
| Agent 工程 | 模型不会执行、不会规划 | 权限、沙箱、上下文压缩、可观测与评测成为主战场 |

读之前先校准几处最容易混的直觉（每条都在下文或子树里有出处）：

- **AI ⊃ ML ⊃ DL ⊃ LLM 是包含关系**，不是同义词。AI 还包括搜索、规划、知识表示等非学习路线；「生成式模型」也分 GAN / Diffusion（图像生成，见 [CV](/docs/CS/AI/CV/CV.md)）与自回归语言模型。
- **Transformer 是「只用注意力」的架构**，不是注意力的发明：注意力在 2014–2016 年就用于 Seq2Seq（见 [NeuralNLP](/docs/CS/AI/NLP/NeuralNLP.md)），2017 年那篇论文的主张是彻底去掉 RNN 与 CNN（见 [Transformer](/docs/CS/AI/Transformer.md)）。
- **模型与「模型上的东西」分属两处**：DeepSeek 有模型，也开源了 agent 框架 dsh；Anthropic 有 Claude，也有 Claude Code。模型归 `LLM/Model/`，Agent 归 `LLM/Agent/`——前者比上下文长度与每百万 token 的价格，后者比 loop、工具、权限与记忆。
- **Prompt、RAG、微调、Agent 补的不是同一个洞**：Prompt 管任务边界与输出格式；RAG 补知识截止与幻觉；微调改行为与风格；Agent 补「执行与记忆」。对照见 [Closing the LLM's Gaps](#closing-the-llms-gaps)。
- **Agent 的能力大半不在模型里**：模型只输出「调哪个工具、传什么参数」的意图，真正执行、回灌结果、限制权限的是外层 [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md)。

## Field Map

<div style="text-align: center;">

![AI 领域地图](./img/ai-field-map.svg)

</div>

<p style="text-align: center;">图 1. AI 领域地图：自下而上四层——方法底座回答「凭什么能学」，应用方向回答「问题怎么解」，大语言模型回答「通用模型怎么造、怎么用」，工程化回答「怎么接进系统」；虚线框是本库尚未展开的方向。</p>

自下而上读这张图：

- **方法底座**：机器学习给出「从数据学规律」的范式与评估口径，深度学习把它换成多层网络与表示学习，Transformer 是一次架构收敛——三者共同解释「模型为什么能学」。
- **应用方向**：NLP 与 CV 是深度学习最早攻克、也最先被大模型重写的两个方向；推荐系统在方法上同源，但作为独立子树 [RecommenderSystem](/docs/CS/RecommenderSystem/RecommenderSystem.md) 维护。
- **大语言模型**：把文本、视觉与多模态统一到「预训练 + 上下文」的一条路线。这里既有模型本体（选型、后训练、推理部署、决策模型），也有三个横切页——[Prompt](/docs/CS/AI/Prompt.md)、[RAG](/docs/CS/AI/RAG.md)、[LangTools](/docs/CS/AI/LangTools.md)。
- **工程化**：协议（工具调用、MCP、A2A）、Agent（Loop / Tools / Memory / Harness）、平台（Dify、Coze 等）与框架（LangChain、LangGraph、Spring AI 等），以及上线时的推理服务与 AI 网关。

图里用虚线框标了本库尚未展开的方向——符号主义的搜索与规划、语音与多模态——它们属于 AI 领域，缺口清单统一记在 [Open Gaps](#open-gaps)。

## The Method Ladder

AI 的方法史是几代范式的接力，每一代替上一代解决一个自己解不了的瓶颈：

| 年代 | 范式 | 怎么得到答案 | 留下的问题 |
| :-- | :-- | :-- | :-- |
| 1950s–1980s | 符号与专家系统 | 人写规则、人建知识库 | 可解释，但规则写不尽、改不动 |
| 1990s–2010 | 统计机器学习 | 人工特征 + 统计模型（SVM、CRF、树模型） | 能学了，但特征仍靠人（[ML](/docs/CS/AI/ML/ML.md)） |
| 2013–2017 | 深度学习 | 多层网络端到端学表示（CNN / RNN） | 表示自动了，但顺序递推卡住规模化（[DL](/docs/CS/AI/DL/DL.md)） |
| 2017 | Transformer | 自注意力一次算完全序列，可并行、短路径 | 大规模预训练第一次可行（[Transformer](/docs/CS/AI/Transformer.md)） |
| 2018 至今 | 预训练大模型 | 海量无标注语料自监督预训练 + 上下文适配 | 知识与格式都有，但幻觉、知识截止、不会行动（[LLM](/docs/CS/AI/LLM/LLM.md)） |
| 2023 至今 | Agent 化 | 模型放进「推理 → 行动 → 观察」的循环 | 工程重心转向 Harness：权限、压缩、观测、恢复 |

这个阶梯也能反过来当排错表：一个任务做不好，先看它卡在哪一级——特征不对回到 ML；数据不够回到 DL 的数据增强与正则化；上下文放不下是 Transformer 的 O(n²)；知识过期走 RAG；不会行动才需要 Agent。

## Three Paradigms Compared

三类方法不是替代关系，今天仍然同台：低资源、强约束、可解释要求高的场景里，树模型与 CRF 仍是可靠基线。差别集中在这几件事上：

| 维度 | 传统机器学习 | 深度学习 | 大模型（Foundation Model） |
| :-- | :-- | :-- | :-- |
| 特征 | 人工特征工程 | 自动表示学习（端到端） | 预训练知识 + 上下文 / 指令 |
| 数据规模 | 千～十万样本 | 十万～千万标注 | 万亿 token 无标注语料 |
| 硬件 | CPU 即可 | GPU | GPU / TPU 集群 |
| 适配方式 | 每个任务单独训练 | 预训练 + 微调 | prompt / 少样本 / LoRA 轻量微调 |
| 可解释性 | 强：模型小、特征可读 | 弱：表示是学出来的 | 很弱：只能靠引用溯源与评测兜底 |
| 代表算法 | [SVM](/docs/CS/AI/ML/SVM.md)、随机森林、GBDT | [CNN](/docs/CS/AI/CNN.md)、ResNet | GPT、BERT、扩散模型 |
| 工具 | [Scikit-Learn](/docs/CS/AI/Scikit-Learn.md)、XGBoost | [PyTorch](/docs/CS/AI/PyTorch.md)、[TensorFlow](/docs/CS/AI/TensorFlow.md) | Transformers、vLLM、推理框架 |

## Key Concept Thread

不管读到哪一层，都有同一组概念反复出现。先把它们串起来，后面每一页都会好读很多：

- **偏差–方差权衡**：误差 = 偏差（欠拟合）+ 方差（过拟合）+ 不可约噪声。正则化、交叉验证、集成学习都在管这对矛盾（[ML](/docs/CS/AI/ML/ML.md)）。
- **优化**：梯度下降及其变体（SGD + momentum、Adam / AdamW）、学习率调度、损失函数（交叉熵、Hinge、MSE）。训练就是「最小化损失」在不同现场的不同写法（[Training](/docs/CS/AI/DL/Training.md)）。
- **泛化**：训练 / 验证 / 测试划分、交叉验证、数据增强、early stopping、L1 / L2 与 Dropout（[Regularization](/docs/CS/AI/DL/Regularization.md)）。
- **表示学习**：从手工特征到嵌入（embedding）——文本、图像、用户最终都表示为可算相似度的向量，这是语义检索、RAG 与推荐的共同底座（[Representation](/docs/CS/AI/NLP/Representation.md)、[Representation Learning](/docs/CS/AI/CV/Representation_Learning.md)）。
- **注意力与上下文**：注意力的写法是 Softmax(QKᵀ/√d)·V；上下文窗口是一次能看的 token 上限，它同时决定了 RAG 的切片大小与 Agent 的压缩策略（[Transformer](/docs/CS/AI/Transformer.md)）。
- **规模定律（Scaling Law）**：能力随参数、数据、算力幂律提升，是 LLM 路线成立的经验依据；它也带来涌现与对齐问题（SFT、RLHF / DPO，见 [Post-Training](/docs/CS/AI/LLM/Model/Post_Training.md)）。
- **评估**：指标决定优化方向。分类看 Precision / Recall / F1，检测看 mAP，生成看 BLEU / ROUGE / LLM-as-judge——选错指标会把项目带偏（[Evaluation](/docs/CS/AI/NLP/Evaluation.md)、[Metrics](/docs/CS/AI/CV/Metrics.md)）。

## Machine Learning

[ML](/docs/CS/AI/ML/ML.md) 是整棵 AI 树的根。它给出「从数据学规律」的最小闭环：三大范式（监督 / 无监督 / 强化学习）与两种过渡（半监督、自监督）、损失函数与梯度下降、偏差-方差与评估指标，以及「划分 → 训练 → 验证 → 测试 → 部署」的工作流。

先读 [ML](/docs/CS/AI/ML/ML.md)，再按需要跳子页：监督学习有 [LinearModel](/docs/CS/AI/ML/LinearModel.md)、[DecisionTree](/docs/CS/AI/ML/DecisionTree.md)、[SVM](/docs/CS/AI/ML/SVM.md)、[KNN](/docs/CS/AI/ML/KNN.md)、[EnsembleLearning](/docs/CS/AI/ML/EnsembleLearning.md)；无监督有 [Clustering](/docs/CS/AI/ML/Clustering.md)、[PCA](/docs/CS/AI/ML/PCA.md)、[LDA](/docs/CS/AI/ML/LDA.md)；序列建模的经典一页是 [HMM](/docs/CS/AI/ML/HMM.md)；强化学习是 [ReinforcementLearning](/docs/CS/AI/ML/ReinforcementLearning.md)；工程入手处是 [FeatureEngineering](/docs/CS/AI/ML/FeatureEngineering.md) 与 [Scikit-Learn](/docs/CS/AI/Scikit-Learn.md)。

强化学习值得单独一提：它也是 LLM 后训练（RLHF、DPO、GRPO）的思想来源，只是奖励从环境反馈换成了人类偏好或可验证答案（见 [Post-Training](/docs/CS/AI/LLM/Model/Post_Training.md)）。

## Deep Learning

[DL](/docs/CS/AI/DL/DL.md) 用多层神经网络替代人工特征：同一套「张量 → 层 → 损失 → 反向传播 → 优化器」骨架，换连接方式就得到三类网络家族——CNN（网格数据，图像，见 [CNN](/docs/CS/AI/CNN.md)）、RNN / LSTM（序列，见 [NeuralNLP](/docs/CS/AI/NLP/NeuralNLP.md)）、Transformer（注意力，见 [Transformer](/docs/CS/AI/Transformer.md)）。

DL 目录只留最基础的四块：[Tensor](/docs/CS/AI/DL/Tensor.md)（张量）、[Training](/docs/CS/AI/DL/Training.md)（训练循环）、[Regularization](/docs/CS/AI/DL/Regularization.md)（正则化）、[Neurons](/docs/CS/AI/DL/Neurons.md)（网络结构全景）。动手入口是工具页：[PyTorch](/docs/CS/AI/PyTorch.md)（动态图，大模型生态的事实底座）与 [TensorFlow](/docs/CS/AI/TensorFlow.md)（2.x 默认 eager，工业管线与部署生态成熟）。

## Transformer

[Transformer](/docs/CS/AI/Transformer.md) 是本树唯一的分水岭。它用 self-attention 一次性算完整条序列，同时拿到三个工程性质：**可并行**（序列方向无递推，训练吞吐随 GPU 线性扩展）、**短路径**（任意两位置的传播路径 O(1)，RNN 是 O(n)）、**可扩展**（同一 block 可堆到上百层、千亿参数，配合 Scaling Law）。2017 年之后的所有现代模型——BERT、GPT、LLaMA、Qwen、DeepSeek、ViT、Diffusion Transformer——都是它的变体。

要分清「原始 Transformer」与「现代 LLM」：原论文是为机器翻译设计的 encoder-decoder，今天分化为三种流派——encoder-only（BERT 系，理解类任务）、decoder-only（GPT 系，生成，LLM 主流）、encoder-decoder（T5 系）。三派的对比见 [Transformer](/docs/CS/AI/Transformer.md) 的 Three Architectural Paradigms 一节。

更该记住的是它埋下的工程约束：self-attention 的 O(n²) 直接推出现代 LLM 的一堆现象——上下文窗口有限、KV cache 吃显存、prefill 算力密集而 decode 带宽密集。这张「现象 ↔ 根因」的对照表在 [LLM](/docs/CS/AI/LLM/LLM.md) 的 Model Basics 一节。

## Natural Language Processing

[NLP](/docs/CS/AI/NLP/NLP.md) 是深度学习最早突破的语言方向，也是 LLM 的母体。它按四条线组织：**文本怎么变成模型能算的东西**（[Tokenization](/docs/CS/AI/NLP/Tokenization.md) 与 [Representation](/docs/CS/AI/NLP/Representation.md)）→ **方法怎么演进**（四代范式：[ClassicalMethods](/docs/CS/AI/NLP/ClassicalMethods.md)、[LanguageModeling](/docs/CS/AI/NLP/LanguageModeling.md)、[NeuralNLP](/docs/CS/AI/NLP/NeuralNLP.md)）→ **任务家族怎么解**（词法 / 句子 / 结构 / 句对 / 生成 / 篇章六级，任务总表在枢纽页）→ **怎么评估、用什么工具**（[Evaluation](/docs/CS/AI/NLP/Evaluation.md)、[Tools](/docs/CS/AI/NLP/Tools.md)、[ChineseNLP](/docs/CS/AI/NLP/ChineseNLP.md)）。

读 NLP 的收益不只是任务清单：这条演进史解释了 LLM 为什么长成今天的样子——语言模型的目标设计（因果 LM vs 掩码 LM）决定了模型擅长什么，tokenizer 决定了计费口径与中文的上下文消耗。

## Computer Vision

[CV](/docs/CS/AI/CV/CV.md) 按「任务 → 方法 → 工程」三层组织，九个分册按输出粒度递进：分类（[Classification](/docs/CS/AI/CV/Classification.md)）→ 检测（[Detection](/docs/CS/AI/CV/Detection.md)）→ 分割（[Segmentation](/docs/CS/AI/CV/Segmentation.md)）→ 跟踪（[Tracking](/docs/CS/AI/CV/Tracking.md)）；方法层是 [Traditional_CV](/docs/CS/AI/CV/Traditional_CV.md)、[Representation_Learning](/docs/CS/AI/CV/Representation_Learning.md)、[Metrics](/docs/CS/AI/CV/Metrics.md)；工程层是 [Data_and_Preprocessing](/docs/CS/AI/CV/Data_and_Preprocessing.md)、[Deployment](/docs/CS/AI/CV/Deployment.md)。网络结构本身（卷积、残差、感受野）不在这里重复，归 [CNN](/docs/CS/AI/CNN.md)。

这一支的走向值得记住：从「一个任务一个模型」收敛到「可提示的视觉基础模型 + 轻量任务头」（SAM 3、CLIP、DINOv3），与 LLM 的「预训练底座 + 下游适配」是同一种范式。

## Large Language Models

[LLM](/docs/CS/AI/LLM/LLM.md) 是本树体量最大的一支，`LLM/` 目录按「**模型 → 协议 → Agent → 平台**」四层组织——这恰好也是一个 LLM 应用从选模型到上线的真实顺序：先定模型与部署，再调输入与知识，接着接工具，用 Agent 把模型包成能执行、有记忆、守边界的系统，最后落到现成平台。

这条主线上还穿插着三篇根目录横切页：[Prompt](/docs/CS/AI/Prompt.md) 与 [RAG](/docs/CS/AI/RAG.md) 接在模型之后，回答「推理时能改什么」；[LangTools](/docs/CS/AI/LangTools.md) 放在最后，是平台之外用代码自己组装模型、工具、检索与记忆的并行路线。下面按「模型 → Prompt 与 RAG → 协议 → Agent → 平台 → 框架与工具」六块展开，每块只说一句「解决什么、先读哪篇」，细节全部归各自的枢纽。

### Model Layer

`Model/` 关心模型本体。横向选型先看 [模型总览](/docs/CS/AI/LLM/Model/Overview.md)：闭源三家（[OpenAI](/docs/CS/AI/LLM/Model/OpenAI.md)、[Claude](/docs/CS/AI/LLM/Model/Claude.md)、[Gemini](/docs/CS/AI/LLM/Model/Gemini.md)）与国产的 [DeepSeek](/docs/CS/AI/LLM/Model/DeepSeek.md)、[Qwen](/docs/CS/AI/LLM/Model/Qwen.md)、[StepFun](/docs/CS/AI/LLM/Model/StepFun.md) 的价格、上下文与协议都在那里；[开源模型全景](/docs/CS/AI/LLM/Model/Open_Model.md) 讲清 open-weight 与 open-source 不是一回事。

模型的「怎么来、怎么用」按生命周期展开：预训练把海量语料变成只会续写的 base model，数据、tokenizer、CLM 目标、Scaling Law 与并行训练见 [Pre-Training](/docs/CS/AI/LLM/Model/Pretraining.md)；[Post-Training](/docs/CS/AI/LLM/Model/Post_Training.md) 讲 SFT、偏好优化（RLHF → DPO → GRPO）、PEFT 与蒸馏怎样把它变成能对话、能调工具的 chat model；[Fine-Tuning](/docs/CS/AI/LLM/Model/Fine_Tuning.md) 从工程视角回答何时该微调、全量还是 LoRA / QLoRA、数据配方与上线评测；[Inference](/docs/CS/AI/LLM/Model/Inference.md) 答「用哪个引擎、量化到什么精度」（Ollama、vLLM、SGLang、llama.cpp，按硬件分层）；[Serving](/docs/CS/AI/LLM/Model/Serving.md) 答「为什么快」——prefill 算力密集、decode 带宽密集，continuous batching、PagedAttention、prefix caching 与 speculative decoding 是当代推理引擎的共同内核。

把时间轴再拉长，[Future](/docs/CS/AI/LLM/Future.md) 按当前瓶颈归纳 LLM 的六条主线：从预训练 scaling 走向测试时计算与推理模型、长上下文与 Agent 记忆、原生多模态与世界模型、Agentic RL 与环境、MoE / 推理系统效率、安全对齐与动态评测，并单列仍在争议的问题。

还有一类不生成文本的模型值得单列：[Jev](/docs/CS/AI/LLM/Model/Jev.md)（输出类型化判断与校准过的概率）、[SemIf](/docs/CS/AI/LLM/Model/SemIf.md) 与 [Kev](/docs/CS/AI/LLM/Model/Kev.md) 这批决策模型。它们不属于对话主线，而是给 Harness 里「意图路由、风险门控、严重度打分」这类小而快的判断提供概率信号的窄模型——输出是可信的概率信号，而不是自信语气。

### Prompt and RAG

模型之外，最先该动的两个旋钮是 Prompt 与 RAG。

[Prompt](/docs/CS/AI/Prompt.md)：prompt 是推理时唯一能改的输入（权重、训练数据、上下文窗口都在调用前定死）。写法就四件事——说清任务与验收标准、给足上下文并标明边界、用示例锚定格式、分解任务。它的上界由架构决定：上下文窗口、知识截止、幻觉这三条它碰不到。

[RAG](/docs/CS/AI/RAG.md)：检索增强生成把「知识」放到模型之外——索引器（切片 + 向量化）、检索器（top-N）、生成器三段；改事实不用重训，回答还能引用溯源。检索端的向量与相似度基础在 [SemanticMatching](/docs/CS/AI/NLP/SemanticMatching.md) 与 [Representation](/docs/CS/AI/NLP/Representation.md)。

### Protocol Layer

[Protocol](/docs/CS/AI/LLM/Protocol/Tools.md) 这一层把「模型会说」变成「模型能做」。工具生态分三层：Function Calling（模型输出「调哪个函数、传什么参数」）、工具接入协议（[MCP](/docs/CS/AI/LLM/Protocol/MCP.md) 把 N × M 个适配降为 N + M：工具实现为 Server，任何支持 MCP 的 Agent 都能发现并调用）、现成的工具与技能资产（[Skill](/docs/CS/AI/LLM/Agent/Theory/Skill.md)）。当协作发生在 Agent 之间而不是 Agent 与工具之间时，另一层互补协议是 [A2A](/docs/CS/AI/LLM/Protocol/A2A.md)。

### Agent Layer

Agent 是「包裹模型的那层东西」：让它能在真实环境里执行、持久记住、并且守边界。它的四构成（Loop / Tools / Memory / Harness）、三层分法（机制 → 产品 → 演进）与一组产品实现都在 [Agent 目录](/docs/CS/AI/LLM/Agent/README.md) 里；这里先记住四组件，完整阅读路线放在后文 [Agent Engineering](#agent-engineering)，读完 Platform 与 Framework 两种落地方式后再回头对照。

### Platform Layer

[平台总览](/docs/CS/AI/LLM/Platform/Platform.md)：平台是**被产品化的 Harness**——Loop 对应工作流画布、Tools 对应插件与 MCP、Memory 对应会话变量与长期记忆、Harness 对应权限审计与观测。它用可控性与迁移成本换开发速度：五种出身的玩家各占一条选型走廊。具体产品的差异见 [Dify](/docs/CS/AI/LLM/Platform/Dify.md)（RAG 管线最可调、插件生态成熟）、[Coze](/docs/CS/AI/LLM/Platform/Coze.md)（开发 + 评测观测一体）、[HiAgent](/docs/CS/AI/LLM/Platform/HiAgent.md)（企业私有化、多 Agent 协同）、[RAGFlow](/docs/CS/AI/LLM/Platform/RAGFlow.md)（复杂文档的深度解析）。

### Framework / LangTools

[LangTools](/docs/CS/AI/LangTools.md) 是 LLM 应用开发框架的横向地图。LangChain 一家把自家产品切成四层：[DeepAgents](/docs/CS/AI/LLM/LangTool/DeepAgents.md)（Harness）、[LangChain](/docs/CS/AI/LLM/LangTool/LangChain.md)（Framework）、[LangGraph](/docs/CS/AI/LLM/LangTool/LangGraph.md)（Runtime）、[LangSmith](/docs/CS/AI/LLM/LangTool/LangSmith.md)（Platform）；同层的其他玩家有 [Pydantic AI](/docs/CS/AI/LLM/LangTool/PydanticAI.md)（类型优先）、[Langflow](/docs/CS/AI/LLM/LangTool/Langflow.md)（可视化编排，可导出 Python），以及 Java 侧的 [LangChain4j](/docs/CS/AI/LLM/LangTool/LangChain4j.md) 与 [Spring AI](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md)（advisor 链 + Boot 自动配置）。哪一层开箱即用、哪一层最可控，[LangTools](/docs/CS/AI/LangTools.md) 给了选型表。

## Closing the LLM's Gaps

[LLM](/docs/CS/AI/LLM/LLM.md) 的引言把模型的局限压成四句：只会说不会做、没有记忆、知识截止、不会规划。这四条不是四个 bug，而是同一个事实的四个侧面——**模型只是「下一个 token 的概率分布」**：它没有执行环境、没有持久存储、没有截止日期之后的事实、也不会主动拆解步骤。补法因此不在更大的模型里，而在模型外层的几层（图 2）：

<div style="text-align: center;">

![LLM 的缺口与补法](./img/ai-gaps.svg)

</div>

<p style="text-align: center;">图 2. LLM 的缺口与补法：上方是 Prompt 这条推理时唯一能改的入口，中间四行把四个局限各自对到补法，底部是它们共同的外壳 Harness；括号里是正文对应章节。</p>

- **输出不稳定、漏掉要求** → 先把 [Prompt](/docs/CS/AI/Prompt.md) 写对：任务、验收标准、上下文边界与示例。这是成本最低的一层，能靠它解决的不要先上架构。
- **只会说不会做** → [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) 的 Loop 加 [Tools](/docs/CS/AI/LLM/Protocol/Tools.md)，工具接入走 [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)。
- **没有记忆** → 短期上下文 + 长期记忆，窗口不够就 [Compaction](/docs/CS/AI/LLM/Agent/Theory/Compaction.md)。
- **知识截止且会幻觉** → [RAG](/docs/CS/AI/RAG.md) 把知识放到模型之外。
- **不会规划** → [Paradigm](/docs/CS/AI/LLM/Agent/Theory/Paradigm.md) 的三种组织方式，配 [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) 兜住目标漂移与失败级联。
- **要改的是「行为与风格」** → 微调（[Fine-Tuning](/docs/CS/AI/LLM/Model/Fine_Tuning.md) 讲工程取舍，[Post-Training](/docs/CS/AI/LLM/Model/Post_Training.md) 讲算法族），而不是 Prompt 与 RAG。

这些补法有共同的外壳：[Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) 负责权限与沙箱、压缩、观测与恢复。它最反直觉的一点是**对模型能力缺口的补偿面**——模型每强一分，该拆的组件就该拆一层；补法是按缺口选的，不是按组件数量堆的。

## Agent Engineering

当 LLM 从「对话」走向「在本地替你干活」，形态就不再是聊天框，而是一个**受沙箱约束、能闭环调用工具的编码 Agent**——这也是 Agent 这一层最成熟的产品形态。这个领域在本树里按「机制 → 产品 → 演进」三层组织，入口是 [Agent 目录](/docs/CS/AI/LLM/Agent/README.md)。

**机制（Theory）** 从抽象到具体：[Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) 给定义与四组件（Loop / Tools / Memory / Harness）；[Paradigm](/docs/CS/AI/LLM/Agent/Theory/Paradigm.md) 讲循环内部的三种组织方式（ReAct、Plan-and-Solve、Reflection）与一个 TypeScript 最小实现；[Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) 给出最反直觉的定义——「对模型能力缺口的补偿面」；[Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md) 分清沙箱（能不能）与权限（该不该）；[Compaction](/docs/CS/AI/LLM/Agent/Theory/Compaction.md) 讲长会话怎么在窗口耗尽前活下来；[Skill](/docs/CS/AI/LLM/Agent/Theory/Skill.md) 是能力封装的最小单元；[Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md) 讲怎么观测一个会自己决策的循环；[Cloud](/docs/CS/AI/LLM/Agent/Theory/Cloud.md) 讲执行面搬到云端之后，Agent 系统要重新长出哪些部件。

**产品（Product）** 的差异不在「谁更强」而在架构选择：绑定单厂商的 [Claude Code](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/ClaudeCode.md) 与 [Codex](/docs/CS/AI/LLM/Agent/Product/Codex/Codex.md)、[cc-haha](/docs/CS/AI/LLM/Agent/Product/CcHaha/CcHaha.md)（Claude Code 的开源复刻 + Electron 工作台）、模型无关的 [OpenCode](/docs/CS/AI/LLM/Agent/Product/OpenCode/OpenCode.md) 与 [Pi](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)、[MiniMax Code](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/MiniMaxCode.md)、「一切皆插件」的 [DSH](/docs/CS/AI/LLM/Agent/Product/DSH/DSH.md)、本地优先的个人助手网关 [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md) 与自进化的 [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md)，以及通用框架 [AgentScope](/docs/CS/AI/LLM/Agent/Product/AgentScope/AgentScope.md)（Python）与 [AgentScopeJava](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md)（Java）。

**演进（Practice）** 关心一次会话里的经历能不能沉淀成下次可用的能力：[Self-Evolving](/docs/CS/AI/LLM/Agent/Practice/Self-Evolving.md) 拆上下文 / 记忆进化与结构进化两条路径，[Hermes](/docs/CS/AI/LLM/Agent/Practice/Hermes.md) 是完整落地标本，[Vibe](/docs/CS/AI/LLM/Agent/Practice/Vibe.md) 记录 AI 参与写代码之后开发方式本身的变化。

Codex 另有一份按 v0.167.0 源码级重写的独立笔记：[Codex](/docs/CS/AI/Codex/Codex.md)，专题覆盖架构、会话循环、工具、沙箱、多 Agent、code-mode、记忆上下文、插件、可观测、持久化、认证与 TUI，是理解「一个真实 Harness 内部长什么样」的最佳标本。

## From Model to Production

把前面几层串成一条上线路径（图 3）：

<div style="text-align: center;">

![从模型到上线](./img/ai-model-to-production.svg)

</div>

<p style="text-align: center;">图 3. 从模型到上线：自上而下六个问题——选模型、定形态、调行为、补知识、接工具、上规模；每行右侧是这一步该翻的入口。</p>

1. **选模型**：别只看标价。账单由四件事决定——上下文台阶（有的厂商是「整单重算」的台阶而不是斜坡）、缓存读取倍率、thinking token 是否按输出价计、能不能错峰（见 [模型总览](/docs/CS/AI/LLM/Model/Overview.md)）。
2. **定形态**：云端按 token 计费，还是自建。自建不是选个引擎就完事：先确定硬件，再定量化格式，最后选引擎（[Inference](/docs/CS/AI/LLM/Model/Inference.md)）；快慢的根因在 prefill / decode 两阶段的瓶颈（[Serving](/docs/CS/AI/LLM/Model/Serving.md)）。
3. **调行为**：要改的是「行为与风格」→ 先读 [Fine-Tuning](/docs/CS/AI/LLM/Model/Fine_Tuning.md) 决定全量还是 LoRA、数据与评测怎么配，算法细节见 [Post-Training](/docs/CS/AI/LLM/Model/Post_Training.md)；只是「输出不稳定、漏掉要求」→ 先写对 [Prompt](/docs/CS/AI/Prompt.md)。能靠 prompt 解决的不要先上微调。
4. **补知识**：私域知识、时效事实走 [RAG](/docs/CS/AI/RAG.md)，而不是反复微调。
5. **接工具**：Function Calling → [MCP](/docs/CS/AI/LLM/Protocol/MCP.md) → [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) + [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md)。
6. **上规模**：不想自己搭 Harness 用[平台](/docs/CS/AI/LLM/Platform/Platform.md)，要可控性用[框架](/docs/CS/AI/LangTools.md)；上线前的流量与安全治理交给 AI 网关（如 Higress 的 AI Gateway）。

## The Turing Test

「机器能否思考」这个问题太模糊，1950 年 Alan Turing 把它换成一个可操作的实验：让询问者向**一个人和一台机器**同时提出同一批问题，只看文本回答、不看被试是什么。经过仔细审查后，如果询问者**无法确定**哪一份回答来自机器，就认为这台机器通过了图灵测试，表现出智能行为。

这个定义的价值与限度都来自同一处——它只比较**行为等效**，不追问内部机制：

- 优势是绕开了「理解究竟是什么」的争论，把智能变成可判定的实验。
- 弱点是模拟与拥有未必同一：符号操作全部正确，不等于掌握了语义（Searle 的「中文房间」即为此而设）。
- 工程实践因此早已转向**可验证的任务基准**——代码、数学、检索与工具调用的成功率，而不是「像不像人」，见 [LLM](/docs/CS/AI/LLM/LLM.md) 与 [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md)。

图灵对计算本身的形式化（图灵机、Church-Turing 论题、停机问题）见 [Computability](/docs/CS/Algorithms/Computability.md)。

## How to Read This Subtree

这棵树不要求顺序读完，按来路选一条线：

| 来路 | 路线 | 读完能回答 |
| :-- | :-- | :-- |
| 想懂原理 | [ML](/docs/CS/AI/ML/ML.md) → [DL](/docs/CS/AI/DL/DL.md) → [Transformer](/docs/CS/AI/Transformer.md) → [LLM](/docs/CS/AI/LLM/LLM.md) → [Pre-Training](/docs/CS/AI/LLM/Model/Pretraining.md) → [Post-Training](/docs/CS/AI/LLM/Model/Post_Training.md) / [Fine-Tuning](/docs/CS/AI/LLM/Model/Fine_Tuning.md) → [Future](/docs/CS/AI/LLM/Future.md) | 模型为什么能学、底座怎么造、怎样适配到业务、下一步往哪走 |
| 后端 / 应用开发 | [LLM](/docs/CS/AI/LLM/LLM.md) → [Prompt](/docs/CS/AI/Prompt.md) → [RAG](/docs/CS/AI/RAG.md) → [LangTools](/docs/CS/AI/LangTools.md) → [Spring AI](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md) | 怎么把一个模型接进现有服务 |
| Agent / 平台工程 | [Agent 目录](/docs/CS/AI/LLM/Agent/README.md) → [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) → [MCP](/docs/CS/AI/LLM/Protocol/MCP.md) → 挑一个产品源码级拆解（[Codex](/docs/CS/AI/Codex/Codex.md)） | Agent 的内部结构与各家取舍 |
| 视觉方向 | [CNN](/docs/CS/AI/CNN.md) → [CV](/docs/CS/AI/CV/CV.md) → 按任务选分册 | 视觉任务谱系与工程落地 |
| 语言方向 | [NLP](/docs/CS/AI/NLP/NLP.md) → [Tokenization](/docs/CS/AI/NLP/Tokenization.md) → [NeuralNLP](/docs/CS/AI/NLP/NeuralNLP.md) → 任务分册 | 语言任务的演进与评估 |
| 选型 / 架构评审 | [模型总览](/docs/CS/AI/LLM/Model/Overview.md) → [平台总览](/docs/CS/AI/LLM/Platform/Platform.md) → [LangTools](/docs/CS/AI/LangTools.md) → [From Model to Production](#from-model-to-production) | 钱花在哪、哪条路可控 |

每篇笔记末尾的 `## Links` 是回链与横向对照，读完任一篇都可以顺着走。

## Subtree Organization

几条维护约定，改这棵树之前先看：

- **`docs/CS/AI/AI.md` 是本子树的唯一枢纽**；新增顶层子目录或根目录笔记，必须回本页挂入口。
- `LLM/` 有自己的枢纽 [LLM.md](/docs/CS/AI/LLM/LLM.md)，`LLM/Agent/` 有 [README.md](/docs/CS/AI/LLM/Agent/README.md)；本页只做 AI 层级的纵向导览，不重复它们内部的导航。
- 同一结论只在归属分册展开；本页引用结论时只给一句 + 链接，避免改一处要同步多处。
- 根目录的 Prompt / RAG / LangTools 是横切三页（分别被 LLM、NLP、Agent 多处引用），不是某个子目录的附属。
- ⚠️ **Codex 有两份笔记，待合并**：`AI/Codex/`（v0.167.0）是当前版本，本页与多数回链指向它；`LLM/Agent/Product/Codex/`（commit `6b991972`）是旧版。合并前改 Codex 相关内容时两边都要看一眼。

## Open Gaps

本库还没有覆盖（或只有零散提及）的 AI 领域，按方向记在这里，方便后续补：

- **符号主义与规划**：搜索、约束满足、经典规划、知识图谱——只在方法阶梯里作为前史出现。
- **语音与音频**：ASR / TTS / 语音对话（AgentScope 的 VoiceStack 与 Realtime 有涉及，但没有独立页）。
- **多模态**：视觉语言模型（VLM）、文生视频、统一多模态架构；目前散在 [CV](/docs/CS/AI/CV/CV.md) 的生成一节与各模型页。
- **AI 安全、对齐与评测**：[Future](/docs/CS/AI/LLM/Future.md) 给了方向概览，对齐算法见 [Post-Training](/docs/CS/AI/LLM/Model/Post_Training.md)，但红队、越狱与系统级评测尚无独立页。
- **具身智能与机器人**：强化学习（[ReinforcementLearning](/docs/CS/AI/ML/ReinforcementLearning.md)）只有方法页，没有具身应用。
- **训练基础设施深挖**：预训练页已概览分布式并行（DP / TP / PP / ZeRO / FSDP），但集群调度、通信库、checkpoint 与故障恢复尚无独立深挖页。
- **AI 网关**：看框架子树的 [Higress AI Gateway](/docs/CS/Framework/Higress/AI_Gateway.md)，本子树暂无位置。

## Links

- [OS](/docs/CS/OS/OS.md)
- [NumPy](/docs/CS/Python/NumPy.md)
- [Python](/docs/CS/Python/Python.md)
- [Ecosystem](/docs/CS/Python/Ecosystem.md)
- [Probability and Statistics](/docs/Mathematics/Probability_Statistics.md)

## References

1. [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
2. [Computing Machinery and Intelligence](https://academic.oup.com/mind/article/LIX/236/433/986238)
3. [Deep Learning](https://www.deeplearningbook.org/)
4. [Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385)
5. [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165)
6. [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
7. [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903)
8. [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)