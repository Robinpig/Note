# Hadoop

> **NOTE:** 版本基线为 Apache Hadoop **3.5.0**，tag `rel/release-3.5.0`，peeled commit `dbcc7cd797100e6b32cd84f85b53a5193a5f9af0`，发布日期 **2026-04-02**。本目录后续源码笔记均以该版本的真实源码为准。

## Introduction

Hadoop 3.5.0 的源码体系可以沿三条主线理解：

- **Common**：RPC、UGI、权限、文件系统抽象、重试和序列化，是 HDFS、YARN、MapReduce 共同使用的地基。
- **HDFS**：NameNode 元数据与一致性、BlockManager 与 DataNode 数据面、HA/QJM、Erasure Coding、Router Federation。
- **YARN / MapReduce**：ResourceManager 控制面、Capacity Scheduler、NodeManager 容器生命周期，以及 MapReduce 作业、Shuffle、Commit 和失败恢复。

本页只负责导航与学习顺序，不重复具体机制分析。

## Architecture

Hadoop Common 为上层模块提供统一的 RPC、身份认证、权限检查、重试和文件系统抽象。HDFS 在其上建立 namespace、元数据与块数据体系；YARN 将集群资源管理与作业执行拆开；MapReduce 则通过 YARN 获得 Container，并在 HDFS 上完成输入、Shuffle 与输出。

因此，理解 Hadoop 不能把四个模块当成四套互不相干的技术栈：一次 HDFS 写操作会同时经过 Common RPC、NameNode 元数据路径、EditLog 持久化和 DataNode 数据面；一次 MapReduce 作业则同时依赖 YARN 调度、容器生命周期、HDFS 可靠存储和 Common 的失败恢复语义。

## 3.5.0 Highlights

这一版最值得优先对照旧笔记的变化包括：

- NameNode 锁模型：HDFS-17384 完成 Stage 1（FSLock/BMLock 拆分），默认 provider 仍为全局锁。
- Router Federation 异步 RPC 与多子集群 leader/follower：HDFS-17531、HDFS-17534。
- 原生 GCS FileSystem：HADOOP-19343；WASB 移除：HADOOP-19778。
- Capacity Scheduler UI、动态配置与 dispatcher 崩溃恢复：YARN-11885、YARN-11886、YARN-11888、YARN-10058。
- S3A 条件写入、ABFS Apache HttpClient 选项与 vectored I/O 回退修复：HADOOP-19256、HADOOP-19120、HADOOP-19101。

## Directory Index

### P0: Core Mechanisms

首先深入 [Common RPC](/docs/CS/Framework/Hadoop/RPC.md)，建立调用、连接、身份、失败与重试的共同语言；该专题已完成，覆盖代理创建、Protobuf 分发、连接复用、RetryCache、异步与延迟响应、调用队列和 SASL/UGI。

随后进入 [HDFS](/docs/CS/Framework/Hadoop/HDFS.md) 的 **NameNode Metadata and Fine-Grained Locking**：该专题已完成，从 FSDirectory、INode、快照、EditLog 写入与锁边界解释一次元数据变更如何同时保证内存状态、持久化顺序和并发正确性。需要特别区分：HDFS-17384 在 3.5.0 只完成 `FSLock`/`BMLock` 的 Stage 1 拆分，默认 provider 仍是全局锁，全路径锁尚未落地。

下一步是 **NameNode HA, QJM, Epoch, and Fencing**：解释 Active/Standby 切换、epoch 单调性、JournalNode 多数派与旧主隔离，再进入 **HDFS Data Plane and Block Management**，把 NameNode 的决策与 DataNode pipeline、packet、ack、恢复、副本放置和修复连接起来。

YARN 侧先分析 **ResourceManager Control Plane and HA Recovery**，重点追踪 RMStateStore、应用/节点恢复与 leader 切换；接着分析 **Capacity Scheduler and Dynamic Configuration**，解释资源计算、队列状态机、调度事件与动态配置生效路径。资源分配明确后，再深入 **NodeManager Container Lifecycle**，追踪 ContainerManager、资源本地化、容器启动与清理。

MapReduce 最后分成两条相互衔接的主线：**MapReduce Job and Task Lifecycle** 解释 JobMaster/TaskAttempt、状态机、Commit 与推测执行；**MapReduce Spill, Merge, Fetch, and Shuffle** 解释内存/磁盘边界、排序、combiner、reduce fetch 与 Shuffle 失败恢复。

安全方向还需要独立补齐 **UGI, Kerberos, SASL, Delegation Tokens, and ACL**。RPC 笔记先覆盖连接认证和调用身份，这一专题继续解释 token 生命周期与权限判定，避免把认证、授权和委托凭据管理混为一谈。

### P1: Advanced Mechanisms

P0 主线稳定后，再处理跨模块和云原生扩展：

- **Router Federation**：异步 RPC、leader/follower 子集群、State Store 与跨集群失败语义。
- **Erasure Coding and Heterogeneous Storage Policies**：条带编码、重建、存储类型与放置策略。
- **FileSystem Abstraction and Object Stores**：vectored I/O、S3A、ABFS、GCS，以及对象存储一致性边界。
- **Advanced YARN Scheduling**：多集群调度、资源预测、排队与抢占。

Maven 构建细节、JUnit 迁移、依赖升级清单、CLI 语法、UI 布局和完整 API 目录更适合作为参考资料，不建议单独拆成源码长文。

## Learning Order

建议按依赖关系推进：

1. **Common RPC + UGI**：先建立调用、身份、失败与重试的共同语言。
2. **NameNode Metadata + Stage-1 Lock Splitting**：理解写路径和一致性边界，并区分已实现能力与后续细粒度锁路线图。
3. **HDFS Data Plane + BlockManager**：从控制面进入数据面。
4. **ResourceManager + Capacity Scheduler**：理解集群资源控制面。
5. **NodeManager Container Lifecycle**：理解资源如何真正落到节点。
6. **MapReduce Job + Shuffle**：串起作业生命周期和数据移动。
7. **Router Federation + Cloud Filesystems**：最后处理跨集群与对象存储语义。

## Links

- [Spark](/docs/CS/Framework/Spark/Spark.md)
- [Flink](/docs/CS/Framework/Flink/Flink.md)
- [HBase](/docs/CS/DB/HBase/HBase.md)
- [分布式 MapReduce 概念](/docs/CS/Distributed/MapReduce.md)

## References

- [Hadoop 3.5.0 source tree](https://github.com/apache/hadoop/tree/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0)
- [Hadoop 3.5.0 Release Notes](https://hadoop.apache.org/release/3.5.0.html)
- [Hadoop 3.5.0 Documentation](https://hadoop.apache.org/docs/r3.5.0/index.html)
- [Hadoop 3.5.0 Common release notes](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html)
- [HDFS Design](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html)
- [YARN Architecture](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-yarn/hadoop-yarn-site/YARN.html)
