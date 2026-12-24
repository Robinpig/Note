## Introduction

本页是 **Framework（框架与中间件）** 子树的枢纽页，按「应用代码 → 网络接入 → 服务调用 → 治理与协调 → 计算与数据 → AI 工具」的层次，收录后端与基础设施层的技术栈笔记。

- 正文只保留各产品的**枢纽页**入口；产品内部的专题分册写在各自子树里，不在这里重复挂链接。
- 分布式存储（HDFS / Ceph / MinIO / TiKV 等）按学科视角归在 [Distributed](/docs/CS/Distributed/Distributed.md)，本目录按「产品 / 中间件」视角只保留 [Hadoop](/docs/CS/Framework/Hadoop/Hadoop.md)（含 HDFS）入口。
- LLM 应用开发框架（LangChain / LangGraph / Langflow / Pydantic AI 等）已迁至 [AI/LLM/LangTool](/docs/CS/AI/LLM/LangTool/LangChain.md)，本页只保留指针。

阅读顺序：**应用框架 → 响应式编程 → 容器与网络 → RPC 与服务网格 → 治理与可靠性 → 协调与配置 → 调度与工作流 → 计算、检索与存储 → AI 与 Agent 工具**。后面各节按这个顺序展开。

<div class="kb-home">

<div style="text-align: center;">

![Framework 分层地图](./img/framework-layers.svg)

</div>

<p style="text-align: center;">
图 1. Framework 分层地图：自上而下依次是应用框架到 AI 工具九层，既是阅读顺序，也是产品归类。
</p>

## Reading Paths

<div class="kb-grid">

<div class="kb-card">

<div class="kb-card-title">

Java 后端主线

</div>

<div class="kb-route">

[Spring](/docs/CS/Framework/Spring/Spring.md) → [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md) → [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md) → [Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md) → [Sentinel](/docs/CS/Framework/Sentinel/Sentinel.md)

</div>

从业务服务写法到容器承载、RPC 调用与流量治理，适合按这条线自上而下补齐后端栈。

</div>

<div class="kb-card">

<div class="kb-card-title">

基础设施与云原生线

</div>

<div class="kb-route">

[Netty](/docs/CS/Framework/Netty/Netty.md) → [gRPC](/docs/CS/Framework/gRPC/gRPC.md) → [Istio](/docs/CS/Framework/Istio/Istio.md) → [Higress](/docs/CS/Framework/Higress/Higress.md) → [etcd](/docs/CS/Framework/etcd/README.md)

</div>

先看网络层再进 RPC 与网格，最后落到注册配置与网关入口，偏重底层机制与云原生部署。

</div>

<div class="kb-card">

<div class="kb-card-title">

数据与 AI 线

</div>

<div class="kb-route">

[Hadoop](/docs/CS/Framework/Hadoop/Hadoop.md) → [Flink](/docs/CS/Framework/Flink/Flink.md) → [ES](/docs/CS/Framework/ES/ES.md) → [LangTool](/docs/CS/AI/LLM/LangTool/LangChain.md) → [Claude Code Snapshot](/docs/CS/Framework/ClaudeCodeSnapshot/ClaudeCodeSnapshot.md)

</div>

从分布式计算与检索进入数据平台，再接到 LLM 应用框架与 Agent 工具。

</div>

</div>

## Application Frameworks

应用框架把业务代码组织成可运行的应用：依赖注入、Web 路由、事务、数据访问、配置与测试。Java 体系是本库展开最深的一块，Python 与 Go 的 Web / ORM 框架在同一层对照。

**Java 体系**

- [Spring](/docs/CS/Framework/Spring/Spring.md)：Spring Framework 7.x 枢纽——IoC/AOP、事务、数据访问、Web 与测试，是本库最核心的 Java 笔记。
- [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)：Boot 4.x 自动装配、内嵌服务器、starter 与生产特性。
- [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md)：Gateway / OpenFeign / LoadBalancer / Config / Bus / Stream 等微服务组件，常与 Nacos 搭配。
- [MyBatis](/docs/CS/Framework/MyBatis/MyBatis.md)：持久层框架，源码级解析 mapper、插件、动态 SQL 与一级/二级缓存。
- [MyBatis-Plus](/docs/CS/Framework/MyBatis-Plus/MyBatis-Plus.md)：MyBatis 增强（baomidou），单表 CRUD、分页、逻辑删除、多租户与代码生成；基线 3.5.18。
- [Hibernate](/docs/CS/Framework/Hibernate/Hibernate.md)：JPA 实现，实体映射与会话语义。

**Python / Go**

- [FastAPI](/docs/CS/Framework/FastAPI.md)：Python 现代 Web 框架——类型即契约、依赖注入、OpenAPI 派生 SDK；异步、WebSocket 与分层架构的分册在 FastAPI 子树内（基线 0.146.0）。
- [Django](/docs/CS/Framework/Django.md)：Python 全栈 Web 框架，ORM / admin / auth / migration 一体化，MVT 架构；6.1 特性版 + 5.2 LTS。
- [gorm](/docs/CS/Framework/gorm.md)：Go ORM 框架。

## Reactive Programming

响应式编程把异步与背压抽象成数据流，是 JVM 侧并发编程的一层补充视角。

- [Reactor](/docs/CS/Framework/reactor/reactor.md)：Project Reactor 响应式数据流。
- [RxJava](/docs/CS/Framework/RxJava/RxJava.md)：JVM 响应式库，与 Reactor 对照。

## Web Containers and Networking

请求进入应用之前先经过容器与网络层：容器负责 Servlet 语义和请求分发，网络框架负责事件循环、编解码与连接管理。

- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)：Servlet/JSP 容器子树（基线 11.0.26）——连接器与线程、容器与 Pipeline、请求映射、认证与 TLS、HTTP/2、部署与内嵌 API。
- [Jetty](/docs/CS/Framework/Jetty/Jetty.md)：轻量容器与嵌入式服务器（12.1.x）——核心与 EE 层解耦、连接与线程模型、非阻塞 IO 抽象。
- [Undertow](/docs/CS/Framework/Undertow/Undertow.md)：基于 XNIO 的非阻塞容器（2.4.x）——exchange 与 dispatch、handler 链与 Servlet 部署层。
- 三者的线程模型、Servlet 依赖位置与版本线差异，以及缓冲区所有权（谁省内存）与默认限额/合规边界（413、431、请求走私）见 Tomcat 子树的 compare 页。
- [Netty](/docs/CS/Framework/Netty/Netty.md)：NIO 框架，内存池、编解码器、零拷贝与事件循环。
- [Netpoll](/docs/CS/Framework/Netpoll.md)（Go 高性能网络库）与 [evio](/docs/CS/Framework/evio.md)（Go 事件循环）：Go 生态的网络层实现。
- [Pandora](/docs/CS/Framework/Pandora.md)：容器内进程管理与网络接管，常与多进程后端服务配合。

## RPC and Service Mesh

服务拆开之后，调用与流量入口都落在这层：RPC 框架解决「怎么调」，服务网格与网关解决「流量怎么进、怎么管」。

<div style="text-align: center;">

![一次请求的穿越路径](./img/framework-request-journey.svg)

</div>

<p style="text-align: center;">
图 2. 一次请求的穿越路径：实线是请求、虚线是响应；从网关、容器、应用框架到 RPC、治理、协调与数据层，每一步都能对应前面的章节。
</p>

- [Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md)：RPC 框架，SPI 扩展、自定义协议、服务治理与注册发现。
- [HSF](/docs/CS/Framework/HSF/HSF.md)：阿里 Sofas 体系的 RPC 框架。
- [gRPC](/docs/CS/Framework/gRPC/gRPC.md)：跨语言 RPC 框架，配合 Protobuf——HTTP/2 帧映射、四种流模式、拦截器与 xDS 生态。
- [kitex](/docs/CS/Framework/kitex.md)：Go 生态的 RPC 框架。
- [Istio](/docs/CS/Framework/Istio/Istio.md)：K8s 原生服务网格，流量治理、安全、Ambient 与 Envoy 扩展。
- [Higress](/docs/CS/Framework/Higress/Higress.md)：基于 Istio + Envoy 的云原生 AI 网关。

## Governance and Reliability

服务跑起来之后，还要控制入口流量、保证分布式事务一致性、治理线程池等稀缺资源。

- [Sentinel](/docs/CS/Framework/Sentinel/Sentinel.md)：流量治理——限流、熔断、热点参数、系统自适应保护、集群流控与动态数据源。
- [Seata](/docs/CS/Framework/Seata/Seata.md)：分布式事务（AT / TCC / XA）。
- [Hippo4j](/docs/CS/Framework/Hippo4j.md)：JUC 线程池增强与治理（v1.5.0）——插件钩子、动态改参、Server 长轮询、监控告警与适配器。

## Coordination, Registry and Configuration

分布式系统需要三件共享事实：谁是活的（注册发现）、配置是什么（配置中心）、锁与选主归谁（协调）。前两者在 AP / CP 之间权衡，后者通常依托共识算法。

- [etcd](/docs/CS/Framework/etcd/README.md)：K8s 后端首选的强一致 KV；Raft、MVCC、Watch、启动生命周期与跨层主链分册在子树内。
- [ZooKeeper](/docs/CS/Framework/ZooKeeper/README.md)：经典协调底座，Zab 共识、znode 树、watch 与 session 配方。
- [Nacos](/docs/CS/Framework/nacos/README.md)：配置中心 + 注册中心，AP（Distro）与 CP（JRaft）双模式。
- [Apollo](/docs/CS/Framework/Apollo/Apollo.md)：携程分布式配置管理中心——app/env/cluster/namespace 四维坐标、灰度发布、权限与审计；服务端 3.0.0 基线。
- [Consul](/docs/CS/Framework/consul/Consul.md)：服务网络平台，服务发现 + 服务网格（Envoy mTLS）+ 多 DC 联邦；成员发现（Serf）、KV/Session 锁与安全专篇在子树内（v2.1.0）。
- [Eureka](/docs/CS/Framework/eureka/README.md)：Netflix 注册中心，AP 自注册 / 续约；注册表、缓存、自我保护、集群复制与排障分册在子树内。
- [SOFARegistry](/docs/CS/Framework/SOFARegistry.md)：阿里 Sofas 体系的注册中心。
- 上述组件的定位差异与完整维度矩阵见 etcd 子树的 compare 页。

## Scheduling and Workflow

定时任务与工作流都属于「异步、延后、按依赖执行」的问题，区别在于前者面向时间触发，后者面向流程状态机。

- [Job](/docs/CS/Framework/Job/Job.md)：分布式任务调度枢纽——调度中心 / 执行器 / 路由 / 分片 / 阻塞 / misfire 等概念对齐，以及 Quartz、xxl-job、ElasticJob、PowerJob、DolphinScheduler、ScheduleX 的演进与选型。
- [Workflow](/docs/CS/Framework/Workflow/Workflow.md)：BPMN 2.0 工作流引擎——Flowable、Camunda、Activiti 三者同源 Activiti 5、表前缀同为 `ACT_`，子树含对比与选型。
- 跨语言与跨层（内核定时器、时间轮、MQ 延时消息、DB 延迟队列）的定时任务总览见 SE 子树的 Scheduled Task。

## Computing, Search and Storage

数据规模超出单机之后，计算、检索与日志存储分别有各自的分布式实现，但共享同一组底座问题：分片、副本、一致性与故障恢复。

- [Hadoop](/docs/CS/Framework/Hadoop/Hadoop.md)：Hadoop 3.5.0 枢纽，覆盖 Common、HDFS、YARN 与 MapReduce；Common RPC 与 NameNode 元数据分册在子树内。
- [Flink](/docs/CS/Framework/Flink/Flink.md)：流批一体计算，DataStream / Table API / 状态与 Checkpoint；2.3.0 模块地图与 Checkpoint、State、Dataflow 等分册在子树内。
- [Spark](/docs/CS/Framework/Spark/Spark.md)：批处理与 Spark SQL。
- [ES](/docs/CS/Framework/ES/ES.md)：Elasticsearch 分布式检索与倒排索引（9.5.5 基线）；Replication、Search Internals、Cluster State、Mapping、Query DSL 等分册在子树内。
- [BookKeeper](/docs/CS/Framework/BookKeeper/BookKeeper.md)：append-only 分布式日志存储（WAL / 消息存储底座，Pulsar 的存储引擎）；Ledger、Write、Read、Storage、Cluster、Ops 分册在子树内。
- 分布式存储的学科视角（GFS → HDFS、Haystack → S3 / MinIO 等）见 Distributed 子树，本目录只保留 Hadoop（含 HDFS）入口。

## AI Frameworks and Agent Tooling

LLM 应用框架与 Agent 工具是 Framework 子树里增长最快的一块：前者以 Python / Java 编排生态为主，后者开始向 CLI 与源码快照深挖延伸。

- [LangTool](/docs/CS/AI/LLM/LangTool/LangChain.md)：LLM 应用与 Agent 框架已迁至 AI 子树，按 LangChain、LangGraph、Langflow、LangChain4j 等展开，本页只留入口指针。
- [PydanticAI](/docs/CS/AI/LLM/LangTool/PydanticAI.md)：Python 侧类型驱动的 AI Agent 框架。
- [Claude Code Snapshot](/docs/CS/Framework/ClaudeCodeSnapshot/ClaudeCodeSnapshot.md)：Claude Code CLI 源码快照深挖——查询引擎主循环、工具系统、权限模式、Agent Swarm、Bridge 协议与系统提示词组装；Engine、Tool System、Permission System 等分册在子树内。

</div>

## Links

- [CS 主目录](/docs/CS/CS.md)
- [AI/LLM 领域入口](/docs/CS/AI/LLM/LLM.md)

## References

1. [Spring Framework Reference](https://docs.spring.io/spring-framework/reference/)
2. [Consul Architecture](https://developer.hashicorp.com/consul/docs/architecture)
3. [etcd Documentation](https://etcd.io/docs/)
4. [Istio Documentation](https://istio.io/latest/docs/)
5. [LangChain Documentation](https://python.langchain.com/docs/)