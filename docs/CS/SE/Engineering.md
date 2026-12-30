## Introduction

软件工程（Software Engineering）研究的是如何在**规模、时间和不确定性**下持续交付可靠软件：1968 年 NATO 会议创造这个词，正是为了应对"软件危机"——个人写程序的手艺无法直接扩展到多人、多年、数十万行代码的系统。它覆盖从需求、设计、编码、测试、发布到运维的全生命周期，核心矛盾是：需求会变、人会流动、系统会腐化，而代码必须在这些变化中持续可演进。

软件工程不等于编程。编程是把一个明确的问题翻译成可运行的指令；软件工程还要回答：这个问题值不值得做、边界画在哪、怎么证明它是对的、上线后坏了怎么办、半年后接手的人改不改得动。过程、方法、工具是它的三根支柱，而三者都服务于同一件朴素的事——**让正确的事持续、可重复地发生**。

读这一页前，先校准三处直觉：

- **复杂度不会消失，只会转移**。业务本身的本质复杂度无法靠语言和框架消除，工程手段能做的是压缩偶然复杂度（[Basic](/docs/CS/SE/Basic.md)、[Complexity](/docs/CS/SE/Complexity.md)）。
- **过程是为不确定性准备的**。需求、团队、环境都在变，过程的价值是让变化被看见、被吸收、可回溯，而不是画一张完美的计划表。
- **度量是反馈，不是目标**。指标一旦被当作考核目标就会被博弈（Goodhart's Law）：用代码行数考核，只会得到更多代码。

这一页是这个领域的入口：先给出软件工程的骨架与阅读地图，再按生命周期串起各主题的核心结论与边界，具体机制留给各自的笔记展开。

## Mental Model

![软件工程的骨架](./img/engineering-skeleton.svg)

<p>图 1. 软件工程的骨架：交付线从左到右把需求变成运行中的系统，反馈线把度量、复盘与债务带回下一轮；下方是过程、方法、工具三条基座，以及组织、安全、发布、演进四条横切。</p>

一条交付线、一条反馈线，加三条基座与四条横切，就是软件工程的全部骨架：**交付线**回答"东西怎么从想法变成线上服务"，**反馈线**回答"怎么知道做得好不好、下一轮改什么"——只关心交付线会变成"写完就扔"，只关心反馈线会变成原地打转。读者可以把任何工程实践往这张图上挂，看它到底补的是哪一段：

| 层 | 回答的问题 | 代表实践 | 失效症状 | 去哪读 |
| :-- | :-- | :-- | :-- | :-- |
| 过程与协作 | 需求如何流动、谁拍板、多久交付一次 | 瀑布 / 迭代 / 敏捷 / DevOps、看板与 WIP 限制、复盘 | 排期失真、反复返工、靠加班救火 | 本页 Process Models、[Estimation](/docs/CS/SE/Estimation.md) |
| 需求与设计 | 做什么、不做什么、边界与结构 | 需求规格与验收标准、模块化、DDD、架构视图、ADR | 做错方向；改一处动全身 | [Requirements](/docs/CS/SE/Requirements.md)、[DDD](/docs/CS/SE/DDD.md)、[Architecture](/docs/CS/SE/Architecture.md) |
| 构建与代码 | 代码怎么写清楚、改起来不塌 | 编码规范、代码评审、静态分析、整洁代码、重构 | 没人敢改的"祖传代码"，改动成本随时间上升 | [Clean Code](/docs/CS/SE/Clean_Code.md)、[Refactoring](/docs/CS/SE/Refactoring.md) |
| 验证与质量 | 怎么知道它是对的、错在哪 | 测试金字塔、测试替身、契约测试、静态分析、缺陷管理 | 上线才发现、回归频繁、缺陷定位靠猜 | [Test](/docs/CS/SE/Test.md)、[Quality](/docs/CS/SE/Quality.md)、[Bug](/docs/CS/SE/Bug.md) |
| 交付与运行 | 怎么安全发布、出事怎么恢复 | CI/CD、灰度与回滚、特性开关、可观测性、SLO | 发布恐惧、故障恢复慢、告警失灵 | [Release](/docs/CS/SE/Release.md)、[APM](/docs/CS/SE/APM.md)、[Incident](/docs/CS/SE/Incident.md) |
| 度量与改进 | 怎么知道在变好、下一步改什么 | DORA 指标、系统指标、事后复盘 | 指标好看但交付变慢，或数据被博弈 | 本页 Metrics |
| 组织与人员（基座） | 团队怎么组织、知识怎么流动、如何激励 | 康威定律、团队拓扑、代码评审、文档与交接 | 知识单点、沟通爆炸、事故没人敢报 | 本页 Organization and People、[Platform Engineering](/docs/CS/SE/Platform_Engineering.md) |

四条横切贯穿交付线全程，任何一条缺失都会在某个阶段集中爆雷：**安全与合规**（[Security Engineering](/docs/CS/SE/Security_Engineering.md)）、**配置与发布**（[Release](/docs/CS/SE/Release.md)）、**维护与演进**（[Evolution](/docs/CS/SE/Evolution.md)）、**文档与知识**（[Documentation](/docs/CS/SE/Documentation.md)）。

反向自查更快：手上有症状时，先判断它属于骨架上的哪一段，而不是从"加个流程"或"换个工具"开始试：

| 手上的症状 | 先回哪一格 |
| :-- | :-- |
| 需求总在开发后期才澄清 | 过程与协作 + 需求工程：迭代拆分与需求澄清节奏 |
| 改一行代码要读十个文件 | 需求与设计 + 构建与代码：边界与耦合 |
| 每次上线都像拆炸弹 | 验证与交付：自动化测试、灰度与回滚 |
| 故障多，但说不清问题出在哪 | 交付与运行：可观测性与 SLO |
| 加班越来越多、交付越来越慢 | 度量与改进：技术债与指标是否被博弈 |
| 老人一走没人能改核心系统 | 组织与人员 + 文档：知识单点与决策记录 |

## Map of This Section

这一节的笔记可以按"一个人做工程时依次会遇到的问题"来读，而不是按主题字母序。

**先建立判断框架，再谈手段。** [Basic](/docs/CS/SE/Basic.md) 记的是那些非技术性的认知——本质复杂度与偶然复杂度、抽象的反噬、测试只能证伪——它们决定后面每一个手段什么时候该用；这些认知在真实业务系统里如何表现为"改不动"，由 [Complexity](/docs/CS/SE/Complexity.md) 展开（隐性耦合的长尾、架构短视是开发方式的产物）。[Programming](/docs/CS/SE/Programming.md) 与 [reactive](/docs/CS/SE/reactive.md) 是范式层的选择，写出来的代码是否整洁看 [Clean Code](/docs/CS/SE/Clean_Code.md)、腐化之后怎么收拾看 [Refactoring](/docs/CS/SE/Refactoring.md) 与 [Code](/docs/CS/SE/Code.md)；出错之后，缺陷的分类与定位思路在 [Bug](/docs/CS/SE/Bug.md) 与 [Debug](/docs/CS/SE/Debug.md)。

**动手之前，把要解决的问题说清楚。** [Requirements](/docs/CS/SE/Requirements.md) 讲需求获取、规格化、优先级与变更管理，把"要什么"变成可验收的标准；项目要多久、范围怎么定、风险怎么防，见 [Estimation](/docs/CS/SE/Estimation.md)。

**然后决定系统的形状。** 先把约束换算成数字：[Capacity](/docs/CS/SE/Capacity.md) 讲需求拆解与容量估算；[Architecture](/docs/CS/SE/Architecture.md) 给出风格谱系与微服务的真实代价，[DDD](/docs/CS/SE/DDD.md) 解决"边界画在哪"，[registry](/docs/CS/SE/registry.md) 是服务化的第一块基础设施，[中台](/docs/CS/SE/中台.md) 讲组织与复用的张力，[Serverless](/docs/CS/SE/Serverless.md) 与 [Mini Program](/docs/CS/SE/MiniProgram/Mini_Program.md) 是两种交付/端形态；形状定了还要扛得住：高可用与韧性防线见 [Reliability](/docs/CS/SE/Reliability.md)；综合演练见 [SystemDesign](/docs/CS/SE/SystemDesign.md) 枢纽页（下挂 Architecture、Capacity、Reliability 三册）。

**形状定了之后是正确性。** 并发让"看起来对"的代码出错：基础模型见 [Concurrency](/docs/CS/SE/Concurrency.md)，互斥与分布式锁见 [Lock](/docs/CS/SE/Lock.md)，跨服务的一致性见 [Transaction](/docs/CS/SE/Transaction.md)，多步骤业务的过程保证见 [Workflow](/docs/CS/SE/Workflow.md)。

**再往后是规模与韧性。** 流量上来后第一道防线是缓存：[Cache](/docs/CS/SE/Cache.md) 讲体系与一致性，[Caffeine](/docs/CS/SE/Caffeine.md) 与 [JetCache](/docs/CS/SE/JetCache.md) 是两种落地；保护自己的手段是 [RateLimiter](/docs/CS/SE/RateLimiter.md) 与 [CircuitBreaker](/docs/CS/SE/CircuitBreaker.md)；异步与兜底靠 [Scheduled Task](/docs/CS/SE/Scheduled_Task.md)，支付这类"不能少一次"的场景看 [掉单机制](/docs/CS/SE/掉单机制.md)。

**然后验证它、把它安全地发布出去。** 质量模型与度量看 [Quality](/docs/CS/SE/Quality.md)，测试策略与进阶方法看 [Test](/docs/CS/SE/Test.md)，性能压测看 [Stress testing](/docs/CS/SE/Stress_testing.md)；发布流水线、分支策略、灰度与回滚见 [Release](/docs/CS/SE/Release.md)；线上可观测性与 SLO 看 [APM](/docs/CS/SE/APM.md)，事故响应与复盘看 [Incident](/docs/CS/SE/Incident.md)，主动注入故障验证韧性看 [Chaos Engineering](/docs/CS/SE/Chaos_Engineering.md)。

**上线不是终点。** 遗留系统改造、绞杀者迁移与兼容性演进见 [Evolution](/docs/CS/SE/Evolution.md)；安全要贯穿全生命周期，见 [Security Engineering](/docs/CS/SE/Security_Engineering.md)；团队规模化后的自助交付能力见 [Platform Engineering](/docs/CS/SE/Platform_Engineering.md)；决策记录、runbook 与文档治理见 [Documentation](/docs/CS/SE/Documentation.md)；大模型与代码智能体进入研发流程后的新瓶颈与实践见 [AI Assisted Engineering](/docs/CS/SE/AI_Assisted_Engineering.md)。

**反馈回路让下一轮更好。** 快慢要先度量：[Performance](/docs/CS/SE/Performance.md) 定指标，[Optimize](/docs/CS/SE/Optimize.md) 是定位到热点之后的机器级改写，线上真相对照 [APM](/docs/CS/SE/APM.md)；度量与复盘的结果回到下一轮需求与设计。

**场景类笔记是上述所有手段的合流处**：[Feed](/docs/CS/SE/Feed.md)、[秒杀](/docs/CS/SE/秒杀.md)、[Live](/docs/CS/SE/Live.md)、[Counting](/docs/CS/SE/Counting.md)、[ShortLink](/docs/CS/SE/ShortLink.md)、[Ranking](/docs/CS/SE/Ranking.md)、[Notification](/docs/CS/SE/Notification.md)、[DelayQueue](/docs/CS/SE/DelayQueue.md)、[Inventory](/docs/CS/SE/Inventory.md)、[LBS](/docs/CS/SE/LBS.md)、[MultiTenant](/docs/CS/SE/MultiTenant.md)、[FileStorage](/docs/CS/SE/FileStorage.md)，以及自成体系的 [IM](/docs/CS/SE/IM/IM.md)（[Client](/docs/CS/SE/IM/Client.md)、[DTIM](/docs/CS/SE/IM/DTIM.md)、[MQTT](/docs/CS/SE/IM/MQTT.md)、[闲鱼 IM](/docs/CS/SE/IM/闲鱼IM.md)）。

## Process Models

| 模型 | 特点 | 适用 |
| :-- | :-- | :-- |
| 瀑布（Waterfall） | 需求→设计→实现→测试串行，文档驱动，变更代价随阶段上升 | 需求稳定、文档与合规要求高（航天、军工、医疗设备） |
| V 模型 | 瀑布的变体：每个开发阶段对应一个测试阶段（需求↔验收、设计↔集成、编码↔单元） | 质量与可追溯性要求高的项目 |
| 迭代 / 增量 | 分版本交付，逐步精化需求与设计 | 大多数商业软件 |
| 螺旋（Spiral） | 每圈依次做目标、风险分析、原型、评审，风险驱动 | 大型、高风险、技术探索型项目 |
| 敏捷（Scrum / Kanban / XP） | 短周期反馈、持续集成、拥抱变化 | 需求不确定的互联网产品 |
| DevOps | 开发运维一体化，CI/CD + 监控形成闭环 | 高频发布的在线服务 |

选择模型看三个变量：**需求确定性**（一次能不能说清）、**变更成本**（改错的代价有多大）、**交付频率**（多久必须上线一次）。多数真实团队是混合体：对外里程碑用瀑布式文档对齐，对内用短迭代开发；规模化时再叠加平台工程提供自助交付能力（见 [Platform Engineering](/docs/CS/SE/Platform_Engineering.md)）。

敏捷不是"没有设计"，而是把大设计拆成连续的小决策，用反馈代替预测。工程实践支撑（CI 自动化测试、主干开发、特性开关）缺失时，"敏捷"只会退化为混乱的排期会。

两条与排期有关的常识：

- **估算不是承诺**。故事点只用于团队内部的相对估算，对外承诺用时间范围（乐观 / 最可能 / 悲观）表达；把估算当承诺，团队就会用膨胀数字自保。估算方法与风险登记见 [Estimation](/docs/CS/SE/Estimation.md)。
- **在制品越多，交付越慢**。按 Little's Law，交付时间 = 在制品 ÷ 吞吐率——限制同时开工的需求条数，往往比催进度更有效（推导见 [Capacity](/docs/CS/SE/Capacity.md)）。

## Requirements Engineering

需求工程把"要解决的问题"说清楚、量化并管住变化，覆盖获取、规格化、验证、优先级与变更追踪。只写功能需求的文档是残缺的：性能、可用性、安全这些质量属性往往才是架构的决定因素，而且必须量化到可以验收（[Architecture](/docs/CS/SE/Architecture.md)）。详细方法——干系人分析、访谈与原型、用户故事与用例、验收标准、MoSCoW / Kano、变更管理与追踪矩阵——见 [Requirements](/docs/CS/SE/Requirements.md)。

## Design Practice

设计是把约束变成决定，并把决定写下来：

- **记录决策，不只留结果**。ADR（Architecture Decision Record）记三段：背景（Context）、决定（Decision）、后果（Consequences，包括放弃了什么）。半年后有人问"为什么不用 X"时，答案在记录里，而不在某个人脑子里（见 [Documentation](/docs/CS/SE/Documentation.md)）。
- **模块化的两条经典准则**：高内聚、低耦合；信息隐藏——Parnas 的原则是每个模块隐藏一个"最可能改变的设计决定"。
- **SOLID 是指南，不是教条**：单一职责、开闭、里氏替换、接口隔离、依赖倒置——目的是让改动局部化；脱离变化点滥用抽象，只会增加一层间接。
- **设计模式是词汇，不是目标**：先识别变化点，再谈模式（[DesignPatterns](/docs/CS/DesignPatterns/DesignPatterns.md)）；与架构风格的关系见 [Architecture](/docs/CS/SE/Architecture.md)；领域边界怎么切，交给 [DDD](/docs/CS/SE/DDD.md)。
- **设计不是一次性的**：小步演进、保持可重构，比开工前画一张大而全的图更可靠（[Refactoring](/docs/CS/SE/Refactoring.md)）；系统规模变大后的迁移策略见 [Evolution](/docs/CS/SE/Evolution.md)。

## Coding and Review

**规范**。代码行长度应该不超过 80 个字符——这条惯例常被追溯到 Fortran 时代的穿孔卡片（80 列），后来被终端 80×24 字符界面固化。现代宽屏下 Google Java Style 取 100、Python PEP 8 取 79，本质目的不变：便于并排 diff、控制单行复杂度、让眼睛扫视不换行。

规范真正的价值不是美学，而是**降低协作的认知税**：命名、格式化、目录结构一旦统一，读者就能把注意力放在逻辑差异上。因此规范应当工具化（Checkstyle / Spotless、ESLint、Prettier、gofmt），靠 code review 争论格式是最低效的执行方式。代码整洁的具体准则见 [Clean Code](/docs/CS/SE/Clean_Code.md)，坏味道与重构手法见 [Refactoring](/docs/CS/SE/Refactoring.md)。

**评审**。代码评审（Code Review）的主要目的不是抓语法 bug（那是 linter 的工作），而是设计把关、知识共享与一致性。让它有效的几条经验：

- 小批量：改动控制在一次能读完的范围（常见经验值 200–400 行），大 PR 往往只换来一句"看起来没问题"；
- 先看接口与测试，再看实现细节；区分"必须改"（blocking）与"建议"（nit）；
- 明确响应时限（如 24 小时内），用 code owners 让责任落到具体的人；
- 反模式是橡皮图章（秒回 LGTM）与挑刺炫技——前者放过缺陷，后者让人不敢提交。

**自动化门禁**。格式化与风格交给工具，空指针与资源泄漏交给静态分析（SpotBugs、SonarQube），依赖漏洞交给软件成分分析（SCA）扫描；门禁只拦红线，不用来争论偏好。

**可读性**。代码首先是写给下一个修改它的人看的：命名表达意图、函数保持短小、注释解释"为什么"而不是复述"做什么"、错误要么恢复要么快速失败而不要被吞掉。具体准则见 [Clean Code](/docs/CS/SE/Clean_Code.md) 与 [Code](/docs/CS/SE/Code.md)。

**版本控制与协作**。主干开发（Trunk-Based）配短特性分支适合高频发布；GitFlow 一类长期分支适合多版本并行维护的产品；Monorepo 利于原子提交与跨项目重构，Polyrepo 利于边界清晰与团队自治——更完整的分支模式与仓库形态对比见 [Release](/docs/CS/SE/Release.md)，Git 模型与命令速查见 [VCS](/docs/CS/VCS/VCS.md) 与 [Git](/docs/CS/VCS/Git.md)。

**依赖、密钥与供应链**。锁定依赖版本、及时清理不必要依赖、每次构建生成 SBOM 并做 SCA 扫描；密钥、口令、令牌绝不能写进代码或配置仓库，走密钥托管与环境注入；构建工具链见 [BuildTools](/docs/CS/BuildTool/BuildTools.md)，完整安全实践见 [Security Engineering](/docs/CS/SE/Security_Engineering.md)。

## Verification and Testing

验证回答两个问题：**我们是否在正确地构造系统（Verification）**，以及**我们是否构造了正确的系统（Validation）**。质量是内建的（quality in）：缺陷越晚发现，修复成本越高——需求阶段约 1、编码阶段约 10、生产环境约 100（相对代价的经验量级）。

| 层次 | 验证什么 | 特点 | 去哪读 |
| :-- | :-- | :-- | :-- |
| 单元测试 | 单个函数 / 类的行为 | 快、隔离、数量最多 | [Test](/docs/CS/SE/Test.md) |
| 集成测试 | 组件与真实依赖（DB、MQ、HTTP）的协作 | 较慢，容易暴露契约与配置问题 | [Test](/docs/CS/SE/Test.md) |
| 契约测试 | 服务间接口约定与兼容性 | 快、定位准，可进各自流水线 | [Test](/docs/CS/SE/Test.md) |
| 端到端测试 | 用户路径 | 最真实，但慢、脆、维护贵，应少量 | [Test](/docs/CS/SE/Test.md) |
| 静态分析 | 结构、类型、空指针、依赖漏洞 | 不运行代码，覆盖全量 | 本页 Coding and Review |
| 生产验证 | 真实流量下的行为 | 灰度、影子流量、压测与故障演练 | [Release](/docs/CS/SE/Release.md)、[Reliability](/docs/CS/SE/Reliability.md) |

- **测试金字塔**：大量单元测试（快、隔离）→ 适量集成/契约测试（验证组件协作）→ 少量端到端测试（慢、脆弱但真实），见 [Test](/docs/CS/SE/Test.md)。
- **测试替身**：stub 提供固定返回、mock 验证交互、fake 提供轻量实现（如内存库）；过度 mock 会把测试写成"验证实现细节"，只在跨进程边界使用替身最稳。
- **好测试的标准 FIRST**：Fast、Independent、Repeatable、Self-validating、Timely。
- **进阶手段**：基于属性的测试与模糊测试用生成输入找反例，变异测试检验测试本身是否有效，契约测试防接口演进破坏调用方，详见 [Test](/docs/CS/SE/Test.md)。
- **测试环境与数据**：容器化依赖、按 PR 的临时环境、独立构造与清理测试数据、敏感数据脱敏；生产侧用灰度与合成监控兜底（[Release](/docs/CS/SE/Release.md)）。
- **缺陷有生命周期**：分类、定级、复现、最小化、根因分析，见 [Bug](/docs/CS/SE/Bug.md) 与 [Debug](/docs/CS/SE/Debug.md)。
- **覆盖率是观察口，不是目标**：高覆盖率不代表断言有效——只看行是否被执行，不看你是否真的验证了行为；必要时用变异测试检验测试本身。
- **可测性要设计**：把时间、随机数、IO 挡在边界之外，依赖注入、纯函数优先，否则代码只能靠端到端测试兜底。

## Delivery and Operations

开发完成不等于交付。**持续集成（CI）** 要求每次提交都触发构建、单测与静态检查，保持主干随时可发布；**持续交付 / 部署（CD）** 把通过流水线的制品自动或一键送到生产。发布从"项目"变成"日常动作"，才能做到小步快跑——流水线设计、分支策略与发布方案详见 [Release](/docs/CS/SE/Release.md)。

- **小批量与主干开发**：高频合并小改动比长期分支更容易定位问题，也避免合并地狱；特性开关（Feature Flag）让"部署"和"发布"解耦——代码先上线但默认关闭，按灰度放量，并治理开关债。
- **渐进式发布**：滚动、蓝绿、金丝雀灰度；每次发布都要能快速回滚，数据库变更与代码变更解耦（先兼容新旧两版，再清理旧结构）。
- **环境一致性与配置**：不可变基础设施、基础设施即代码（IaC）、配置外置（Twelve-Factor App）；"在我机器上是好的"多半是环境漂移。
- **可观测性**：日志、指标、链路追踪三件套，三者靠 traceId 串联；OpenTelemetry 做采集标准，SLI/SLO 与错误预算管理发布节奏，见 [APM](/docs/CS/SE/APM.md) 与 [SkyWalking](/docs/CS/SE/SkyWalking/SkyWalking.md)。
- **事故响应**：值班（on-call）、事故分级与指挥、止血优先于根因、对内对外沟通、无指责事后复盘，见 [Incident](/docs/CS/SE/Incident.md)；故障预案靠演练验证，主动注入故障见 [Chaos Engineering](/docs/CS/SE/Chaos_Engineering.md)。
- **告警要可执行**：每个告警对应一个动作或 runbook；没有动作的告警是噪音，只会训练团队忽略告警。

## Organization and People

- **康威定律（Conway's Law）**：系统结构会映照组织的沟通结构。想改架构，往往先要改团队边界（逆康威操作）；限界上下文与团队边界常常要一起设计（[DDD](/docs/CS/SE/DDD.md)）。
- **团队拓扑（Team Topologies）**：把团队分成四类——stream-aligned（对齐业务流）、platform（提供内部平台）、enabling（赋能）、complicated-subsystem（复杂子系统），用清晰的交互模式（协作、X-as-a-Service、促成）减少不必要的沟通成本。平台团队的落地形态见 [Platform Engineering](/docs/CS/SE/Platform_Engineering.md)。
- **知识不能有单点**：总线因子（bus factor，也叫卡车数：几个人离职会让项目停摆）为 1，等价于组织层面的单点故障；用结对、轮岗、评审与仓库内文档降低交接成本（见 [Documentation](/docs/CS/SE/Documentation.md)）。
- **心理安全**：高效团队的第一特征是成员敢认错、敢提问、敢说"我不知道"；否则问题会被隐藏到最后一刻才爆。
- **激励决定行为**：考核什么就得到什么——奖励通宵救火而不奖励提前消除隐患，系统就会长出更多火情。

## Cost and Debt

- **技术债务**：为短期速度选择的次优方案相当于借债——不还也能跑，但每次修改都要付"利息"（理解成本、bug 率），复利累积最终拖慢一切。债务要显式登记并在迭代中偿还，不能假装不存在。扩张期借债像加杠杆，收益可能覆盖利息；问题从来不是"要不要欠债"，而是"何时还、还多少、怎么还"。债务的分类、显性化与偿还节奏见 [Complexity](/docs/CS/SE/Complexity.md)。
- **Brooks's Law**：向延期项目加人只会更延期——新成员需要老人培训，沟通路径按人数平方增长（n 个人有 n(n-1)/2 条沟通路径）。软件不是可以按人头线性堆出来的东西。
- **没有银弹（No Silver Bullet）**：Brooks 指出软件的本质复杂度（业务本身）无法靠语言/工具消除，工程管理只能压缩偶然复杂度。工具链提效解决的是偶然复杂度那一半，业务建模、隐性耦合与架构腐化属于另一半，见 [Complexity](/docs/CS/SE/Complexity.md)。
- **过早优化是万恶之源**（Knuth）：先[度量](/docs/CS/SE/Performance.md)再优化，针对瓶颈而非臆测。
- **估算、ROI 与 Build vs Buy**：除了人力时间，还要算总拥有成本（TCO）——自建系统要持续投入开发、运维、值班与演进，采购/SaaS 则要把订阅费、锁定风险与数据合规算进去；估算方法见 [Estimation](/docs/CS/SE/Estimation.md)。

## Metrics

- 生产力不能用代码行数衡量（"用代码行数衡量进度，就像用重量衡量飞机制造进度"）。
- DORA 四指标更能反映工程效能：部署频率、变更前置时间、变更失败率、故障恢复时间（MTTR）。
- SPACE 框架补充了人的维度：满意度与幸福感（Satisfaction）、绩效（Performance）、活动（Activity）、沟通与协作（Communication）、效率与流程（Efficiency and flow）——每个团队选三个维度持续观察，而不是凑一张 KPI 表。
- 系统侧指标：可用性（SLA / SLO）、延迟分位数（P99 而非平均值）、错误率、饱和度（USE 方法）。
- 质量侧指标：圈复杂度、认知复杂度、重复率、变更热点、缺陷密度与缺陷逃逸率——组合与趋势比单值可靠，完整质量模型与度量口径见 [Quality](/docs/CS/SE/Quality.md)。
- **警惕古德哈特定律**：指标一旦成为考核目标，就不再是好指标。度量用于提出问题与验证改进，不用于排名惩罚；虚荣指标（注册数、总请求量）要搭配结果指标一起看。

## Common Pitfalls

这些反模式在团队日常与评审里反复出现，共同点是**绕开了骨架上的某一段**：

| 反模式 | 表现 | 为什么会错 | 正确做法 |
| :-- | :-- | :-- | :-- |
| 伪敏捷 | 站会、迭代计划会开得整齐，但没有 CI 与自动化测试 | 每次迭代末尾都在集成地狱里赶工，短周期只剩形式 | 先补工程实践（CI、自动化测试、主干开发），再谈迭代节奏 |
| 文档两极化 | 要么靠口头传话，要么维护几百页没人读的文档 | 文档与代码脱节后没人再信，知识仍靠口口相传 | 短文档与代码同仓，随代码变更：ADR、README、设计说明、runbook |
| 过度设计 | 为"以后可能"上微服务、多活、消息队列 | 复杂度立即支付，收益可能永远不来 | 演进式设计：满足当前约束，同时保留扩容路径 |
| 覆盖率崇拜 | 追 100% 覆盖率，写没有断言的测试 | 覆盖率只说明代码被执行过，不说明被验证过 | 关注关键路径与断言质量，必要时用变异测试检验 |
| 评审走过场 | 秒回 LGTM，或一个 PR 挂一周没人看 | 缺陷后移，知识不流动 | 小 PR、明确响应时限、区分 blocking 与 nit |
| 救火英雄文化 | 奖励通宵修故障，不追问故障为何发生 | 系统性问题被个人英雄主义掩盖，火情还会再来 | 无指责复盘，改流程与自动化，不靠加班补 |
| 赶工砍质量 | 以进度为由跳过测试与评审 | 技术债利息滚进下个迭代，越赶越慢 | 可以砍范围，不要砍质量与可回滚能力 |
| 指标当考核 | 用提交数、代码行数、工时排名 | 数据会被博弈，团队学会刷指标 | DORA / 结果指标用于团队自评与改进 |
| 范围蔓延 | 需求不断"顺手加一下"，没有变更记录 | 进度与质量同时被侵蚀，责任不清 | 需求基线 + 变更评审 + 明确 Out of Scope（见 [Requirements](/docs/CS/SE/Requirements.md)） |
| 跨团队依赖失控 | 依赖方没有承诺排期，集成前才发现接口没对齐 | 关键路径被外部团队卡住，阻塞直到最后一刻 | 显式登记跨团队依赖、先定契约、定期对齐与升级机制 |
| 发布靠人肉协调 | 每次上线拉一堆人手工切流、核对配置 | 不可重复、不可审计，忙中出错 | 自动化流水线 + 发布清单 + 灰度与回滚预案（见 [Release](/docs/CS/SE/Release.md)） |

## Links

- [Architecture](/docs/CS/SE/Architecture.md)
- [Clean Code](/docs/CS/SE/Clean_Code.md)
- [Refactoring](/docs/CS/SE/Refactoring.md)
- [Test](/docs/CS/SE/Test.md)
- [SystemDesign](/docs/CS/SE/SystemDesign.md)
- [Programming](/docs/CS/SE/Programming.md)

## References

1. [Software Engineering Body of Knowledge (SWEBOK)](https://www.computer.org/education/bodies-of-knowledge/software-engineering)
2. [No Silver Bullet — Fred Brooks (UNC TR86-020)](https://www.cs.unc.edu/techreports/86-020.pdf)
3. [DORA DevOps Research and Assessment](https://dora.dev/research/)
4. [The Twelve-Factor App](https://12factor.net/)
5. [The SPACE of Developer Productivity — ACM Queue](https://queue.acm.org/detail.cfm?id=3454124)
6. [Team Topologies](https://teamtopologies.com/)
7. [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
8. [Continuous Delivery](https://continuousdelivery.com/)