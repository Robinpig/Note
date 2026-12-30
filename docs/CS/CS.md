## Introduction

本页是 `docs/CS/` 的**总纲**，回答两件事：计算机科学的各门学科分别研究什么，以及该按什么顺序往下读。

<div class="kb-home">

内容分三层：**Learning Paths** 给三条贯穿式主线；**Topic Map** 是各分支枢纽的入口卡片速查；其后的正文按「理论基础 → 系统与底层 → 语言与运行时 → 网络与数据 → 分布式与云原生 → 工程与框架 → 智能与应用」自底向上展开，逐门说明研究对象、核心问题与枢纽页；最后的 **Directory** 展开全部主题目录与速查页。站点首页只做七大领域的总入口，CS 的主题清单**只在本页维护一份**。

## Learning Paths

<div class="kb-grid">

<div class="kb-card">

### Kernel Track

<div class="kb-route">

[Operating System](/docs/CS/OS/OS.md) → [Linux](/docs/CS/OS/Linux/Linux.md) → [Process](/docs/CS/OS/Linux/proc/process.md) → [Scheduler](/docs/CS/OS/Linux/proc/fair.md) → [Locks](/docs/CS/OS/Linux/Lock/README.md) → [Memory Management](/docs/CS/OS/Linux/mm/README.md)

</div>

从 `task_struct` 一路读到调度器、同步原语与内存管理，全程对照内核源码。

</div>

<div class="kb-card">

### Backend Track

<div class="kb-route">

[Computer Network](/docs/CS/CN/CN.md) → [Database](/docs/CS/DB/DB.md) → [Distributed Systems](/docs/CS/Distributed/Distributed.md) → [Message Queue](/docs/CS/MQ/MQ.md) → [Cloud Native](/docs/CS/Container/Container.md)

</div>

服务端工程师的主干路径，覆盖协议、存储、一致性到部署。

</div>

<div class="kb-card">

### AI Track

<div class="kb-route">

[Artificial Intelligence](/docs/CS/AI/AI.md) → [LLM](/docs/CS/AI/LLM/LLM.md) → [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) → [MCP](/docs/CS/AI/LLM/Protocol/MCP.md) → [LangGraph](/docs/CS/AI/LLM/LangTool/LangGraph.md)

</div>

从机器学习基础到 LLM 应用与 Agent 工程实践。

</div>

</div>

## Topic Map

<div class="kb-grid kb-grid-sm">

<div class="kb-card">

<div class="kb-card-title">

[Algorithms](/docs/CS/Algorithms/Algorithms.md)

</div>

数据结构、复杂度分析与算法范式

</div>

<div class="kb-card">

<div class="kb-card-title">

[Operating System](/docs/CS/OS/OS.md)

</div>

进程调度、内存、文件系统、I/O 与同步原语

</div>

<div class="kb-card">

<div class="kb-card-title">

[Computer Network](/docs/CS/CN/CN.md)

</div>

TCP/IP、HTTP、DNS、Socket 与高性能 I/O

</div>

<div class="kb-card">

<div class="kb-card-title">

[Database](/docs/CS/DB/DB.md)

</div>

索引与存储引擎、事务隔离、复制与分片

</div>

<div class="kb-card">

<div class="kb-card-title">

[Big Data](/docs/CS/BigData/BigData.md)

</div>

批流计算、存储格式、表格式与湖仓

</div>

<div class="kb-card">

<div class="kb-card-title">

[Message Queue](/docs/CS/MQ/MQ.md)

</div>

投递语义、顺序与事务消息，Kafka / RocketMQ / Pulsar

</div>

<div class="kb-card">

<div class="kb-card-title">

[Distributed Systems](/docs/CS/Distributed/Distributed.md)

</div>

一致性、共识、容错与可观测性

</div>

<div class="kb-card">

<div class="kb-card-title">

[Cloud Native](/docs/CS/Container/Container.md)

</div>

容器、Kubernetes、服务网格与 GitOps

</div>

<div class="kb-card">

<div class="kb-card-title">

[Software Engineering](/docs/CS/SE/Engineering.md)

</div>

架构、并发、缓存、限流与系统设计

</div>

<div class="kb-card">

<div class="kb-card-title">

[Frameworks and Middleware](/docs/CS/Framework/README.md)

</div>

Spring、Netty、Tomcat、Dubbo、etcd 等按技术栈导航

</div>

<div class="kb-card">

<div class="kb-card-title">

[Artificial Intelligence](/docs/CS/AI/AI.md)

</div>

机器学习、深度学习、LLM、Agent 与 RAG

</div>

<div class="kb-card">

<div class="kb-card-title">

[Recommender Systems](/docs/CS/RecommenderSystem/RecommenderSystem.md)

</div>

召回、排序、去偏与在线架构

</div>

</div>

## Theory and Foundations

### Algorithms and Data Structures

算法研究**如何把问题变成可执行的步骤、这些步骤要花多少资源**；数据结构研究**如何组织数据，才能让这些步骤花得少**。两者共用同一套度量语言——渐进复杂度。

入口 [Algorithms](/docs/CS/Algorithms/Algorithms.md)：以 Data Structures（线性表、树、堆、图、页置换）与 Algorithm Analysis 为主干，按动态规划、贪心、分治、回溯、随机化与摊还分析等范式展开，另有排序、哈希与工程向专题（LRU、PageRank、HyperLogLog、Timing Wheel）。

### Computability and Complexity

先问**能不能算**，再问**算得快不快**。图灵机把「算法」形式化，Church-Turing 论题给出「有效可计算」的判据，停机问题则证明存在**判定不了的性质**——这就是为什么编译器和静态分析只能做保守近似。可判定问题内部再按资源分层为 P、NP 与 NP-complete。

见 [Computability](/docs/CS/Algorithms/Computability.md) 与 [NP](/docs/CS/Algorithms/NP.md)；离散与数理逻辑基础（集合、关系、一阶逻辑、可计算性）在 [Mathematics](/docs/Mathematics/Mathematics.md)。

## Systems and Low Level

### Computer Organization

组成原理讲**程序为什么在硬件上跑出这个速度**：逻辑门与指令集、寻址方式、流水线与分支预测、异常与中断，以及由寄存器到外存的**存储层次**——缓存一致性与局部性决定了上层所有性能优化的上限。入口 [CO](/docs/CS/CO/CO.md)，系统视角的入门读法见 [CSAPP](/docs/CS/OS/Teaching/CSAPP.md)；动手跑指令与启动实验可用 Bochs 与 QEMU。

### Operating System

操作系统是硬件之上、应用之下的**资源管理者**，主线只有五条：进程与调度、内存管理、文件系统、I/O、同步原语，再加从固件到 `init` 的启动链。通用理论入口 [OS](/docs/CS/OS/OS.md)，覆盖进程、调度、内存、文件、I/O、死锁、虚拟化与并行。

本库以 Linux 内核为主线对照源码，[Linux](/docs/CS/OS/Linux/Linux.md) 是该子树**唯一枢纽**：各子系统（proc、mm、fs、net、IO、Lock、boot、dev、struct、module、cgroup、PM、Distribution）有独立地图，中断、系统调用、定时器、workqueue、namespace、Swap、零拷贝、KVM 等横切机制留在枢纽下；其余血统（Unix、Windows、macOS、Android、Fuchsia）与教学内核（xv6、rCore、osask）各有入口，早期 0.11 是现代内核的直系祖先。

### Compiler and Toolchain

编译器把源码逐层降到 IR、机器码与可执行文件，链接与加载再把它们变成进程。整体骨架见 [Compiler](/docs/CS/Compiler/Compiler.md)，按词法分析、语法分析、语义分析、中间表示、优化、代码生成、运行环境与指令级并行展开；工具链侧覆盖 GCC 与 ELF，最低层的表达是 [assembly](/docs/CS/assembly/assembly.md)（调用约定、内联汇编、汇编器与工具链）。

程序运行时的真实内存由分配器决定，见 [memory](/docs/CS/memory/memory.md)（GC、jemalloc）与 glibc，工具与许可证背景见 GNU。这条链与 Computability 相接：语义等价性不可判定，所以优化必须保守。

## Languages and Runtimes

语言研究**如何把计算表达得既被人读懂、又被机器执行**：类型系统、内存模型、并发原语、运行时与工具链。判断两门语言是否等价只看图灵完备性，真正的差异在表达力与运行特性——横向对比统一见 [Languages](/docs/CS/Languages.md)。

本库展开最深的几门：

- **Java**：语言入口与目录地图是 [Java](/docs/CS/Java/Java.md)（OOP、连接池、诊断工具，以及 Guava、Jackson、Disruptor、JUnit 等生态库）；JDK 与 JVM 机制从 [JDK](/docs/CS/Java/JDK/JDK.md) 读起，覆盖 Loom、Valhalla、sche、ASM、Agent 与版本升级。
- **Go**：从 [Go](/docs/CS/Go/Go.md) 进入，重点是运行时——runtime、GC、sysmon、netpoller、timer、内存分配、反射与 pprof。
- **Python**：从 [Python](/docs/CS/Python/Python.md) 进入，同样以运行时为骨架——GIL（含 3.13/3.14 的 free-threading）、引用计数与分代回收、字节码与特化解释器、Import、数据模型、Asyncio 与并发；工程层覆盖 Typing、Packaging、Exceptions、Performance、生态与 NumPy，版本基线到 3.15。
- **Rust**：从 [Rust](/docs/CS/Rust/Rust.md) 进入，按三套机制组织——所有权与生命周期（Ownership、Lifetime、Drop、智能指针）、零成本抽象（Trait、泛型、迭代器、模式匹配、宏）、并发的两个世界（原子内存序、`Pin`、异步运行时）；边界与工程侧覆盖 Unsafe/FFI、No_Std、WASM、Cargo、模块系统、测试与工具链。
- **TypeScript**：从 [TypeScript](/docs/CS/TypeScript/TypeScript.md) 进入，分七册展开——类型系统、编译器（Strada 到 Corsa 的 Go 原生移植）、tsconfig、模块、声明文件、工具链与装饰器。
- **Scala**：从 [Scala](/docs/CS/Scala/Scala.md) 进入，按三条主线组织——类型层（类型系统、上下文抽象、模式匹配、语法骨架、集合库）、JVM 落地（互操作、编译流水线、平台）、副作用组织（并发、效应系统），工程侧是工具链、生态与版本迁移。
- **C / C++ / Dart / Flutter**：[C](/docs/CS/C/C.md)、[C++](/docs/CS/C++/C++.md)、[Dart](/docs/CS/Dart/Dart.md) 各有一页，跨端见 [Flutter](/docs/CS/Flutter.md)。

## Networks and Data

### Computer Network

计算机网络是**共享位于网络节点上的资源**的一组计算机，工程上表现为一个分层协议栈：链路与 IP 层（IP、ARP、ICMP、DHCP）、传输层（UDP、SCTP、可靠传输与拥塞控制）、应用层（DNS、WebSocket、TLS、SMTP、FTP、MIME）。入口 [CN](/docs/CS/CN/CN.md)。

编程侧是 [Socket](/docs/CS/CN/Socket.md) 与高性能 IO：C10k、多路复用、VPN；工程实现见 Pingora 与 Caddy，对抗面见 Attack 与 Security，网络安全学科框架（密码学、PKI、防火墙、IDS/IPS、恶意软件、认证、无线安全七个分册）见 [CyberSecurity](/docs/CS/CN/CyberSecurity/CyberSecurity.md)；内核侧协议栈实现见 [net](/docs/CS/OS/Linux/net/README.md)。

### Database

数据库研究**存得下、找得快、改得安全**：存储引擎与索引决定读写路径，事务与隔离级别决定并发下的正确性，复制与分片决定规模上限。不同用途差别极大——热数据、冷存储、分析查询、键值访问、时序与大对象各有各的答案，选型方法与全景见 [DB](/docs/CS/DB/DB.md)。

核心机制覆盖索引、B+ 树、WAL 与分片。家族按模型展开：关系型（MySQL、PostgreSQL、Oracle，以及 TiDB、OceanBase、PolarDB 等国产分布式数据库）、键值与缓存（Redis、Memcached、RocksDB、LevelDB）、文档与宽表（MongoDB、HBase、Cassandra）、OLAP（ClickHouse、Doris、Druid、Presto、DuckDB）；向量与图是 AI 与关系建模的新战场（vector、graph）；中间件层覆盖 ShardingSphere、MyCat、TDDL、canal。

### Big Data

大数据研究的是**当数据规模超出单机之后，如何把它存下、算完、管住**：计算侧分批处理、流处理、交互式与图计算四种模式；存储侧是文件格式（列存编码）与表格式（事务与快照）两层，两者叠上廉价对象存储与多引擎可读，就是当下主流的湖仓形态。全景与版本口径见 [BigData](/docs/CS/BigData/BigData.md)。

分册按层次排：Processing Model 讲四种计算模式、投递语义与时间窗口；Storage Format 讲列存编码、压缩与谓词下推；Table Format 对比 Iceberg / Delta Lake / Hudi；Lakehouse 讲湖仓演进与分层建模；再往后是 Lambda 与 Kappa 的两代架构取舍、Shuffle 与数据倾斜、YARN 与 Kubernetes 的资源调度、SQL 引擎、CDC 入湖与数据治理。引擎实现见 Hadoop、Spark、Flink。

### Message Queue

消息队列用**异步投递 + 缓冲**解耦生产与消费，代价是引入一套新的正确性问题：投递语义（最多一次 / 至少一次 / 恰好一次）、顺序保证、幂等与去重、积压与削峰、事务消息与延迟消息、以及元数据存储。横向对比与共性机制见 [MQ](/docs/CS/MQ/MQ.md)。

各 broker 包括 Kafka、RocketMQ、Pulsar、RabbitMQ、NATS、NSQ、ActiveMQ、ZeroMQ；Redis 当队列用的边界见 DB 子树，演进方向（对象存储、队列语义合流、会话级消费者、元数据内建）与一手证据在 MQ 子树内展开。

## Distributed and Cloud Native

### Distributed Systems

分布式系统是**组件位于不同机器、只能靠传递消息来协调**的系统。这个定义直接带来三个本质困难：组件并发、没有全局时钟、部件独立失效——所有共识、复制、一致性与容错设计都是对这三点的回应。入口 [Distributed](/docs/CS/Distributed/Distributed.md)。

理论主线覆盖 CAP、拜占庭容错、时间、副本、分区与 ID 生成；工程主线覆盖服务化、中间件、架构演进、调用追踪（Dapper）与集群调度；gossip 成员管理与高可用范式已并入枢纽页的对应章节。论文线以 Google 为主：GFS、MapReduce、Bigtable、Spanner、Dynamo；共识与协调的具体实现（ZooKeeper、etcd）归在框架一节。

### Cloud Native

云原生让组织在公有云、私有云、混合云环境中**以可编程、可重复的方式大规模开发、构建与部署工作负载**；其特征是松耦合、可互操作，并且安全、有韧性、可管理、可持续、可观测。技术组合是容器、服务网格、多租户、微服务、不可变基础设施、Serverless 与声明式 API。

入口 [Container](/docs/CS/Container/Container.md)：Docker 与容器网络；Kubernetes 从 Architecture、Pod、scheduler 读到 Service、Ingress、Storage，再到 Workloads、Extension、Observability、GitOps、Helm、client-go 与 containerd。隔离与限额的真实机制回到内核的 namespace、cgroup 与 LXC；服务网格与入口见 Istio 与 Higress（后者已展开为枢纽 + 一组分册，含 AI 网关、插件体系与源码地图）；云产品与事件规范见 Cloud 与 CloudEvent，安全与密码学基础见 [Security](/docs/CS/Security/Security.md)。

## Engineering and Frameworks

### Software Engineering

软件工程关心**如何让系统长期可演进**，而不是一次跑通。判断框架先于手段：复杂度、抽象的反噬与「没有银弹」是认知底座；在此基础上，编程范式、整洁代码、重构、调试与 Bug 处理构成日常工程方法。入口 [Engineering](/docs/CS/SE/Engineering.md)。

系统的形状由架构决定：需求工程与发布工程分别管住上游输入与下游交付，架构风格谱系、DDD 边界、服务注册与中台，以及 Serverless 与小程序两种交付形态；形状定了之后才是正确性（并发、锁、事务、工作流），再往后是规模与韧性（缓存、限流、熔断、定时任务、掉单机制）。交付之后还要跑得住：发布与灰度、可观测性与 SLO、事故响应与复盘、混沌实验、安全工程贯穿全周期，遗留系统的演进、估算、质量模型、平台工程、文档治理与 AI 辅助工程补全横向广度。反馈回路决定能否持续改进：性能指标、热点优化、压测、测试与 APM；场景笔记（Feed、秒杀、直播、IM、计数服务、短链、排行榜、通知推送、延迟队列、库存与优惠券、附近的人、多租户、文件存储，以及 AI 时代的 LLM 推理网关、知识库与向量检索、AI 会话、Token 配额计费、AIGC 内容审核、AI 安全围栏）是上述手段的合流处，综合演练见 [SystemDesign](/docs/CS/SE/SystemDesign.md) 枢纽页（下挂 [Architecture](/docs/CS/SE/Architecture.md)、[Capacity](/docs/CS/SE/Capacity.md)、[Reliability](/docs/CS/SE/Reliability.md) 三册）。跨语言视角集中在 Scheduled Task 这类总览页，Java 源码级细节留在 JDK/sche，两边不重复叙述。

### Frameworks and Middleware

框架替应用承担**横切关注点**（依赖注入、事务、序列化、连接与线程模型、服务治理），中间件则是可独立部署的共享能力。按技术栈分层导航见 [Framework](/docs/CS/Framework/README.md)。

- **Application Frameworks**：Spring（IoC、AOP、MVC、Reactive）、Spring Boot、Spring Cloud
- **Networking and Containers**：Netty（EventLoop、ByteBuf）、Tomcat、Jetty、Undertow
- **RPC and Data Access**：Dubbo、HSF、gRPC、MyBatis、MyBatis-Plus、Hibernate
- **Coordination and Registry**：ZooKeeper、etcd、Consul、Nacos、Apollo（配置中心）、Eureka、SOFARegistry
- **Stability Governance**：Sentinel、Seata、Hippo4j
- **Compute and Storage Engines**：Flink、Spark、Hadoop、ES、BookKeeper（Ledger / Write / Read / Storage / Cluster / Ops）
- **Job Scheduling**：Job 枢纽，以及 Quartz（集群）、xxl-job（执行器 / 调度中心 / 触发链路）、ElasticJob、PowerJob、DolphinScheduler
- **Go / Python**：gorm、kitex、evio、Netpoll、FastAPI
- **AI Agent CLI**：Claude Code Snapshot（源码快照深挖——查询引擎、工具系统、权限模式、Agent Swarm、Bridge 协议、系统提示词组装）

### Developer Tooling

工具不直接产生业务价值，但决定**反馈回路的长度**。

- **构建与依赖**：[BuildTools](/docs/CS/BuildTool/BuildTools.md)（Maven、Gradle、make/CMake）
- **版本控制**：[VCS](/docs/CS/VCS/VCS.md) 与 Git
- **日志、压缩与设计套路**：Log、[Compress](/docs/CS/compress/Compress.md)、[DesignPatterns](/docs/CS/DesignPatterns/DesignPatterns.md)（SOLID 原则与 GoF 23 模式）
- **编辑器与内核工具**：Vim，以及 Linux 子树的 Tools（调试与性能采样）
- **Web 底座**：[Nodejs](/docs/CS/front-end/Nodejs.md)、Webpack、Electron 与 Browser；UI 框架覆盖 React、Vue、Angular、Svelte 四条路线

## Intelligence and Applications

### Artificial Intelligence

人工智能研究让机器**表现出感知、推理、学习与决策能力**的程序。方法层级是 ML（从数据中学规律）→ DL（多层网络做表示学习）→ LLM（预训练 + 上下文），分界线是 2017 年的 Transformer：self-attention 取代顺序递推，使训练可大规模并行。学科地图与三范式对比见 [AI](/docs/CS/AI/AI.md)。

应用方向覆盖 NLP、CV、RAG，训练与推理框架见 PyTorch。视觉侧按「任务 → 方法 → 工程」展开为枢纽加分册：任务层分类、检测、分割、跟踪；方法层表示学习、传统 CV、指标；工程层数据预处理与部署。「机器能否思考」的可操作判据及其限度，见 The Turing Test。

LLM 应用与 Agent 工程是独立子树，入口 [LLM](/docs/CS/AI/LLM/LLM.md)：模型总览、Agent 理论、协议层 MCP 与 A2A、平台形态（Dify、Coze 等）、编排框架 LangTools（LangChain、LangGraph、Deep Agents、LangSmith）。

### Recommender Systems

推荐系统是**信息过滤系统**：在候选量远大于注意力的前提下预测用户偏好并给出排序，属于「搜索、推荐、广告」技术栈。它建立在机器学习之上，而不是 AI 的一个分支——工程上更关心链路与指标。入口 [RecommenderSystem](/docs/CS/RecommenderSystem/RecommenderSystem.md)。

链路：UserProfile → Recall（协同过滤、内容画像）→ Ranking → Debiasing → Evaluation；整体拓扑与在线架构见 Pipeline 与 Architecture；场景化问题与商业化见 Scenario 与 Advertising。

## Directory

<details>
<summary>Expand the full topic directory</summary>

**Overview and Quick Reference** —— [Glossary](/docs/CS/term.md) · [Languages](/docs/CS/Languages.md)

**Theory and Algorithms** —— [Algorithms](/docs/CS/Algorithms/Algorithms.md) · [Computability](/docs/CS/Algorithms/Computability.md) · [NP](/docs/CS/Algorithms/NP.md) · [DesignPatterns](/docs/CS/DesignPatterns/DesignPatterns.md) · [Mathematics](/docs/Mathematics/Mathematics.md)

**Systems and Low Level** —— [Operating System](/docs/CS/OS/OS.md) · [Linux](/docs/CS/OS/Linux/Linux.md) · [Computer Organization](/docs/CS/CO/CO.md) · [memory](/docs/CS/memory/memory.md) · [assembly](/docs/CS/assembly/assembly.md) · [Compiler](/docs/CS/Compiler/Compiler.md) · [GNU](/docs/CS/GNU/GNU.md)

**Programming Languages** —— [Java](/docs/CS/Java/Java.md) · [JDK](/docs/CS/Java/JDK/JDK.md) · [Go](/docs/CS/Go/Go.md) · [C](/docs/CS/C/C.md) · [C++](/docs/CS/C++/C++.md) · [Rust](/docs/CS/Rust/Rust.md) · [Python](/docs/CS/Python/Python.md) · [Scala](/docs/CS/Scala/Scala.md) · [TypeScript](/docs/CS/TypeScript/TypeScript.md) · [Dart](/docs/CS/Dart/Dart.md) · [Flutter](/docs/CS/Flutter.md)

**Networks and Distributed** —— [Computer Network](/docs/CS/CN/CN.md) · [Distributed Systems](/docs/CS/Distributed/Distributed.md) · [Message Queue](/docs/CS/MQ/MQ.md) · [Security](/docs/CS/Security/Security.md)

**Data and Storage** —— [Database](/docs/CS/DB/DB.md) · [BigData](/docs/CS/BigData/BigData.md) · [Blockchain](/docs/CS/Blockchain/Blockchain.md)

**Cloud Native and Deployment** —— [Cloud Native](/docs/CS/Container/Container.md) · [Cloud](/docs/CS/Cloud/Cloud.md)

**Engineering and Tooling** —— [Frameworks and Middleware](/docs/CS/Framework/README.md) · [Software Engineering](/docs/CS/SE/Engineering.md) · [BuildTools](/docs/CS/BuildTool/BuildTools.md) · [Vim](/docs/CS/Tool/Vim.md) · [Log](/docs/CS/log/Log.md) · [VCS](/docs/CS/VCS/VCS.md) · [Compress](/docs/CS/compress/Compress.md) · [Nodejs](/docs/CS/front-end/Nodejs.md) · [Browser](/docs/CS/Browser/Browser.md)

**Intelligence and Applications** —— [Artificial Intelligence](/docs/CS/AI/AI.md) · [LLM](/docs/CS/AI/LLM/LLM.md) · [Recommender System](/docs/CS/RecommenderSystem/RecommenderSystem.md)

</details>

</div>

## Links

- [Containers Map](/docs/CS/Container/README.md)
- [Set Theory and Logic](/docs/Mathematics/Set_Theory_Logic.md)

## References

1. [CS 自学指南](https://csdiy.wiki/)
2. Computer Science: An Overview
3. Foundations of Computer Science