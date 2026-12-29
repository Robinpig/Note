## Introduction

模型评测看一条回复，Agent 评测看**一条轨迹加上它留下的环境状态**。同样一句「修好这个 bug」，模型答得漂亮不算数：要真的改文件、跑测试、不破坏别的功能、在预算内结束，换一个 harness 或权限配置，结果就可能完全不同。所以 Agent 评测不是「给模型打分」的延伸，而是**给系统（模型 + harness + 工具 + 环境 + 预算）打分**。

六个反直觉的结论先行给出：

1. **评测单元是轨迹与环境终态，不是最终回复**。答案对但路径危险、或离开环境一团糟，都不能算成功。
2. **能力 ≠ 可靠性**。`pass@k` 看「k 次里至少成功一次」，`pass^k` 看「同一任务 k 次全部成功」；上线看后者，尤其是客服、运维与生产变更。
3. **能确定性判分的，不要先上 LLM-as-Judge**。执行测试、检查数据库终态、校验 schema 的成本更低、结论更硬；Judge 留给开放式质量与人工校准。
4. **公开 benchmark 只当参照系**。分数是「模型 × harness × 环境 × 预算」的乘积，还受数据污染与厂商自测影响；上线依据必须是你自己的任务集。
5. **评测集不是一次写死的考卷**。线上失败要能固化成新样本回灌；但诊断集、验证集、最终测试集要分开，防止对一套题过拟合。
6. **评测的终点是归因，不是分数**。一个「60 分」不告诉你改什么；要能回答是模型能力、工具缺陷、流程问题还是回归。

<div style="text-align: center;">

![Agent 评测闭环](./img/evaluation-loop.svg)

</div>

<p style="text-align: center;">图 1. Agent 评测闭环：生产轨迹固化成任务，在隔离环境重放并重复 k 次，用规则与执行结果优先判分、Judge 与人工校准兜底，产出成功率、可靠性、轨迹质量与成本等多维读数，再门控上线并把失败归因回灌评测集。</p>

## What to Measure

评测要先分层，否则会把「工具调错」和「任务太难」混成一个总分。四个层次各有自己的指标与取数方式：

| 层次 | 典型指标 | 怎么取 | 常见陷阱 |
| :--- | :--- | :--- | :--- |
| 组件层 | 工具选择正确率、参数合法率、检索召回、规划可行性 | 单步函数调用比对、结构化 schema 校验、召回标注集 | 组件全对但端到端仍失败；只测了模型没测 harness |
| 轨迹层 | 步数、工具错误率、无效调用、恢复次数、关键步骤是否执行、策略违规 | 回放记录 / trace 逐项规则检查 | 只看结果不看过程；把合理探索误判为冗余 |
| 端到端任务层 | 任务成功率、部分完成度、约束满足、最终环境状态 | 测试套件、数据库终态、文件与界面状态、人工评分 | 单次成败波动大；部分分掩盖没交付 |
| 线上系统层 | 人工接管率、升级率、成本 / 任务、时延、安全事件、留存 | 生产埋点与抽检 | 只看均值不看尾部；生产分布与评测集漂移 |

一个实用的优先级：**端到端结果先做粗筛，失败样本与关键链路再做轨迹级诊断**。每条都做细粒度判断成本会爆炸；只做端到端又无法定位根因。

## Capability and Reliability

单次成功率只说明能力上限，不说明「明天还敢不敢让它跑」。把**同一个任务重复跑 $k$ 次**，并用 $p$ 表示单次成功概率，两个指标会走向相反方向：

- **`pass@k`**：$k$ 次里**至少成功一次**，理论值为 $1-(1-p)^k$，随 $k$ 增大而升高——它衡量「多试几次能不能做出来」，适合探索型、可重试、有人兜底的任务。
- **`pass^k`**：$k$ 次**全部成功**，理论值为 $p^k$，随 $k$ 增大而指数下降——它衡量「能不能稳定交付」，适合客服、财务、运维、生产变更等要求一致性的场景。τ-bench 引入这个指标后揭示了一个普遍现象：很多 Agent 的 `pass@1` 看起来尚可，`pass^k` 会大幅下降。

工程上通常从每个任务采 $n$ 次（$n\ge k$）、其中 $c$ 次成功来估计：`pass@k` 用无偏估计

$$\widehat{\mathrm{pass@}k}=1-\frac{\binom{n-c}{k}}{\binom{n}{k}}$$

（$n-c<k$ 时视为 1）；`pass^k` 在独立同分布假设下可用 $\hat p^k$ 报告（$\hat p=c/n$），但要注意小样本下方差很大、且真实任务各次尝试并不独立（共享环境状态、缓存、上下文污染会改变相关性）。所以还应报告**方差与最差一次**：同一配置重复跑，看均值、最差结果与置信区间；只看最好一次（cherry-pick）是最常见的自欺。比较两个系统时固定 $k$、$n$ 与采样参数，否则 `pass@k` 的差异可能只是多试了几次。

为什么这两个指标会分开：$p<1$ 时，$1-(1-p)^k$ 被 $k$ 放大，$p^k$ 被 $k$ 惩罚。一个 Agent 可以把最擅长的路径刷到很高（`pass@k` 好看），但在长尾与扰动上仍有大量失败（`pass^k` 很难看）。**上线门控应看 `pass^k`；`pass@k` 只用于判断有没有值得继续优化的潜力。**

此外要纳入**成本、时延与步数**：同一个任务用三倍 token、两倍重试换来的成功率提升，可能是负收益。比较两个版本必须在同一预算下，否则「分高」只是「喂得多」。

## Grading Methods

| 判分方式 | 适用 | 优点 | 代价与风险 |
| :--- | :--- | :--- | :--- |
| 执行结果 / 规则验证 | 代码测试、数据库终态、文件产物、schema、界面状态 | 确定、可复现、成本低 | 需要为每个任务写验收器；覆盖不到「过程好不好」 |
| 精确匹配 / 参考答案 | 有唯一答案的问答、分类、抽取 | 简单直接 | 开放式任务不适用；容易被表面格式卡住 |
| LLM-as-Judge | 开放式质量、写作、代码评审、多维度打分 | 可扩展、能评语义质量 | 偏爱长答案与特定表达；需要 rubric、成对比较与校准 |
| Agent-as-Judge | 多步产物、可执行检查、评审 Agent 的轨迹 | 能调用工具做验证 | 自身也会错，成本更高，仍需人工抽检 |
| 人工评审 | 高价值样本、Judge 校准、元评测集 | 最接近真实偏好；能发现自动评测漏掉的来源偏差与罕见失败 | 贵、慢、评审者间一致性要测 |
| 轨迹回放 / 生产 A/B | 排查回归、验证线上效果 | 真实分布、能看长期影响 | 需要可回放记录与灰度基础设施 |

降低 Judge 偏差的常见做法：拆分维度、固定结构化输出、优先成对比较（同批样本同配置）、定期用人工抽样与已知正确/错误/边界样本组成的元评测集校准。Anthropic 的研究 Agent 评测给出了一个可复用的维度样例：事实准确性（是否与来源一致）、引用准确性、完整性、来源质量、工具效率；他们发现单次 LLM 调用按 rubric 输出分数与通过/不通过，比拆成多个 Judge 更稳定。参考 [Self-Evolving](/docs/CS/AI/LLM/Agent/Practice/Self-Evolving.md) 里的三层评测体系（规则优先、Judge 与对照居中、人工校准兜底）与七类陷阱。

## Benchmark Landscape

公开 benchmark 的价值是提供共同参照系，而不是替你验收。按能力面选读：

| 领域 | 代表 benchmark | 测什么 | 判分与备注 |
| :--- | :--- | :--- | :--- |
| 软件工程 | SWE-bench、SWE-bench Verified、Terminal-Bench 2.0 | 真实 GitHub issue 修复（2,294 题、12 个 Python 仓库）；命令行长任务（Terminal-Bench 2.0 为 89 个任务） | SWE-bench 以测试是否通过判分；Terminal-Bench 每任务有独立环境、人工解与测试；2.0 发布时前沿模型与 Agent 低于 65% |
| 通用助理 | GAIA、AgentBench | 真实问题需要推理、多模态、浏览与工具使用；AgentBench 覆盖 8 类交互环境 | GAIA 为短答案精确匹配；发布时人类 92%、GPT-4 加插件 15%；AgentBench 暴露长程推理与指令遵循短板 |
| Web 与桌面 | WebArena、OSWorld | WebArena 四类网站（电商、论坛、协作开发、内容管理）长程任务；OSWorld 真实系统与桌面应用（369 项，Ubuntu / Windows / macOS） | 均以环境状态与执行脚本判分，比纯问答更接近真实操作 |
| 工具与对话 | τ-bench | 模拟用户 + 工具 + 数据库的客服场景（航空、零售） | 以数据库终态判分，同时看策略遵循；提出 `pass^k` 衡量一致性 |
| 安全与注入 | AgentDojo | 在工具返回等位置注入攻击，同时测任务效用与攻击成功率 | 适合验证「加防线后还能不能干活」；结果同时报告 utility 与 security |
| 记忆 | LongMemEval、LoCoMo、MemoryAgentBench | 长期记忆的存、找、用、忘 | 指标与陷阱见 [Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) 的 Memory Evaluation |

读榜时的四个提醒：

- **同一模型不同 harness 分数不同**。工具 schema、系统提示、压缩策略、重试与预算都会改变结果，所以榜单比较的是系统而不是裸模型。
- **污染**。公开题与解答可能已进入训练数据；「高分」要先问是否在时间截点后仍成立、是否有私有留出集。
- **厂商自测**。很多数字来自厂商自测或特定配置，比较前先看评测脚本与预算是否一致。
- **任务分布不匹配**。SWE-bench 的 Python 仓库不等于你的私有 Java 单体；OSWorld 的桌面任务不等于你的内部后台。

## Harness and Reproducibility

Agent 评测最容易忽略的变量是环境。要让分数可比、回归可复现，至少固定这些：

| 变量 | 为什么要固定 | 做法 |
| :--- | :--- | :--- |
| 模型与采样参数 | 温度、推理档位、上下文窗口都会改结果 | 记录模型版本、参数与额度；需要时多次采样 |
| Harness 与工具 | 提示、工具 schema、压缩、重试策略都是分数的一部分 | 版本化 harness 配置；把工具与权限一起记入实验 |
| 环境状态 | 文件、数据库、浏览器与外部依赖的初始状态决定任务是否公平 | 每次任务从干净快照开始；容器或沙箱隔离；固定外部服务 mock |
| 判分器 | 规则版本、Judge 提示与模型都可能漂移 | 判分器版本化；Judge 跑元评测集；规则变更跑回归 |
| 预算 | token、步数、时间与并发上限 | 每个任务带预算，报告成功率同时报告平均花费与超预算率 |
| 重复次数 | 单次结果波动大 | 至少跑 k 次，报告均值、方差与 `pass^k` |

一个反面案例是记忆评测里出现过的现象：同一系统在改判分协议后分数从 94.4 掉到 56.0——**变的是尺子不是模型**。这正是为什么判分器本身也要版本化、校准与回归。

## Evaluation in the Lifecycle

把评测放回工程流程，它是一个闭环而不是一次考试：

1. **采集**：从生产回放、用户投诉、已知失败与需求评审里收集任务；每条任务写清种子状态、成功标准与预算上限。早期不必等几百条——Anthropic 的经验是先用约 20 条真实查询起步，在改动效果大的阶段小样本就能看出差异。
2. **分层**：诊断集（发现失败模式，可暴露给修复方）、验证集（比较候选与基线）、最终测试集（上线前独立检查，保持稳定）。比例可按 [Self-Evolving](/docs/CS/AI/LLM/Agent/Practice/Self-Evolving.md) 的 50–60 / 20–30 / 15–20 起步，再按团队规模调整。
3. **日常回归**：核心集进 CI，每次改 prompt、工具、权限、压缩或记忆策略都跑；失败样本与旧回归一起守住。
4. **候选验证与灰度**：候选版本先过验证集，再小流量灰度；线上看任务成功率、成本、接管率与安全事件。
5. **归因与回流**：失败分四类——系统性问题（改流程/提示）、偶发个例（进案例或记忆）、能力缺失（补工具/知识）、回归（回滚并加入核心集）。能稳定复现的失败固化成新样本回灌诊断集。
6. **定期校准**：人工抽检与 Judge 对齐；Judge 偏移时先暂停自动写入记忆或流程，再修评估器。

## Pitfalls

| 陷阱 | 表现 | 修正 |
| :--- | :--- | :--- |
| 只看一个总分 | 不知道是能力、工具还是流程问题 | 按层报告；失败做轨迹诊断与归因 |
| 用单次最好成绩 | 展示 cherry-pick 的一次成功 | 固定 k 次；报告 `pass^k`、均值与最差 |
| 忽略过程与安全 | 答案对但越权、乱删文件、泄露数据 | 轨迹规则检查 + 安全用例（见 [Security](/docs/CS/AI/LLM/Agent/Theory/Security.md)） |
| 只评结果不看恢复 | 失败后重试到死也计为失败或漏计成本 | 记录工具错误、恢复次数、超预算率 |
| Judge 未校准 | 偏爱长答案、格式或某类措辞，Agent 学会迎合 | 成对比较、rubric、人工元评测集、多评估器交叉 |
| 评测集泄漏 | 修复方看到了测试答案，分数虚高 | 诊断 / 验证 / 最终测试三集分离；严控最终集访问 |
| 环境不干净 | 上次运行残留文件或数据库状态 | 每任务干净快照与隔离沙箱 |
| 用公开榜代替验收 | 榜单很高，自己业务仍频繁失败 | 自建任务集，公开榜只作参照 |
| 每次改一个字就全量跑 | 评测成本高、周期长、最后没人跑 | 分层运行：日常核心回归 → 候选验证 → 上线最终检查 |

## Product Mechanisms

本库产品里已经能看到的评测与回归落点：

- **Pi 的 Evals**：把评测作为独立分册与子系统，说明即使是极简 harness，也把「怎么衡量」当作产品能力而不是附属脚本。
- **Self-Evolving 的评测体系**：三职责（方向指引、质量门控、经验筛选）、三观测面（结果 / 过程 / 资源）、三集分离与评估器校准；核心主张是「没有评测就没有进化」。
- **Memory Evaluation**：把记忆拆成存、找、用、忘四段量，防止一个总分掩盖某一段失效；同时验证删除是否真的删干净。
- **Observability 的回放记录**：评测需要的 I/O、工具调用、压缩与错误信号与崩溃恢复共用同一份记录；没有完整记录就无法重放与归因。
- **安全评测**：AgentDojo 一类环境把注入攻击与任务效用放在同一张表里，提醒团队不要用「什么都不让做」换低攻击率。

## Design Checklist

1. **写清判分对象**：是回复、轨迹，还是环境终态？每条任务有种子状态、成功标准与预算上限。
2. **优先确定性判分**：能用测试、终态检查、schema 验证的，不用 Judge；Judge 只评剩下的开放维度。
3. **同时看能力与可靠性**：报告 `pass@k`、`pass^k`、均值、方差与最差一次。
4. **同预算比较**：token、步数、重试、时延都进报表；禁止用更多预算换表面提升。
5. **评测集三分**：诊断、验证、最终测试各司其职；最终集小而稳、访问受控。
6. **环境可复现**：干净快照、隔离沙箱、固定模型 / harness / 工具 / 判分器版本。
7. **失败可归因**：失败样本能落到具体节点、工具或策略；系统性问题与偶发个例分开处理。
8. **闭环回流**：线上失败固化成新样本；核心回归进 CI；候选版本灰度与回滚。
9. **Judge 要校准**：人工抽样、元评测集、多评估器交叉；偏移时先停自动变更。
10. **安全与成本是一等指标**：与成功率并列报告，不用「平均分」盖住尾部风险。

## Links

- [Agent 目录](/docs/CS/AI/LLM/Agent/README.md)
- [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) / [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) / [Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md)
- [Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) / [Security](/docs/CS/AI/LLM/Agent/Theory/Security.md) / [MultiAgent](/docs/CS/AI/LLM/Agent/Theory/MultiAgent.md)
- [Self-Evolving](/docs/CS/AI/LLM/Agent/Practice/Self-Evolving.md) / [Vibe](/docs/CS/AI/LLM/Agent/Practice/Vibe.md)
- [Pi Evals](/docs/CS/AI/LLM/Agent/Product/Pi/Evals.md)
- [ClaudeCode Observability](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/Observability.md) / [Codex](/docs/CS/AI/Codex/Codex.md)

## References

1. [A Survey on Evaluation of LLM-based Agents](https://arxiv.org/abs/2503.16416)
2. [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770)
3. [Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces](https://arxiv.org/abs/2601.11868)
4. [GAIA: A Benchmark for General AI Assistants](https://arxiv.org/abs/2311.12983)
5. [AgentBench: Evaluating LLMs as Agents](https://arxiv.org/abs/2308.03688)
6. [WebArena: A Realistic Web Environment for Building Autonomous Agents](https://arxiv.org/abs/2307.13854)
7. [OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments](https://arxiv.org/abs/2404.07972)
8. [τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045)
9. [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://arxiv.org/abs/2406.13352)
10. [Agent-as-a-Judge: Evaluate Agents with Agents](https://arxiv.org/abs/2410.10934)