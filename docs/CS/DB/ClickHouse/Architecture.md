## Introduction

ClickHouse 是**一个进程内的多线程计算引擎**，不是一个"每查询一个线程"的服务。理解这句话，才能理解它的全部行为：单查询吃满核、并发高了要排队、`max_threads` 与 `max_memory_usage` 是每查询的预算而不是全局配额。

> [!IMPORTANT]
> 基线：ClickHouse 26.8 LTS。

![图 1. 查询生命周期：解析与分析几乎不耗时，规划决定"读多少"，执行决定"读多快"，两个阶段对应两类慢查询。](./img/ch-query-lifecycle.svg)

## Process Model

- **单进程、无状态、多线程**：`clickhouse-server` 一个进程里跑所有表的读写与查询，没有 Java 那样的 GC，也没有独立的工作节点角色（多分片时每台都是对等的 server）。
- **端口分工**：HTTP 接口 `8123`（`/play` 可交互）、native TCP `9000`、TLS 变体 `8443` / `9440`、Keeper 客户端 `9181`（旧 Raft 实现为 `9234`）。运维排查先确认走的是哪个协议，超时行为与默认值并不一致。
- **线程池而非协程**：查询会被切成一串 processor，每个 processor 由线程池里的线程驱动，`max_threads`（默认等于核数）限制一个查询能同时占用多少线程。
- **内存是硬上限**：`max_memory_usage` 限制单查询，`max_server_memory_usage` 限制整机；超限直接抛错终止查询，而不是降速。这是"宁失败不拖慢"的风格，也是它不被大查询拖死的原因。

## Query Lifecycle

| 阶段 | 做什么 | 慢在这里说明什么 |
| :--- | :--- | :--- |
| Parser | SQL → AST | 几乎不会慢 |
| Interpreter / Analyzer | AST → QueryTree，解析表、函数、类型 | 视图嵌套过深、表数量过多（元数据锁） |
| Planner | 选 part / granule、选 join 算法、下推谓词 | 读得太多：分区键或排序键没被用上 |
| Pipeline 执行 | block 在 processor 间流动，多线程并行 | 线程没跑满、内存 spill、单核瓶颈 |

排查顺序是**从后往前**：先看 `system.query_log` 的 `read_rows` / `read_bytes`，判断是"读多了"还是"算慢了"。读多了去查索引与分区裁剪；算慢了去看线程数、内存、聚合与 join 的实现选择。

## Vectorized Execution

执行的基本单位是 **block**：一组列向量，行数与字节数双重约束（`max_block_size` 与块字节阈值）。一个 block 内的每一列都是连续数组，函数按整列做 SIMD 运算，而不是逐行解释——这是"向量化"的实际含义。

由此产生几条工程约束：

- **块太小**：调度与函数调用开销占比上升，CPU 花在框架上而不是数据上；
- **块太大**：单线程处理时间长，并行度下降，峰值内存上升；
- **结果流式返回**：`SELECT` 是边算边吐，客户端读得慢会反压服务端，长查询的"慢"有时在客户端。

## Storage Side of the Architecture

架构上必须分清两件事：**表引擎决定数据怎么存**，**架构决定数据放在哪几台机器**。

- 单机：`MergeTree` 系列把数据按 part 落在本地盘（或对象存储），查询直接扫本地文件。
- 多分片：`Distributed` 表本身不存数据，只持有"分片 → 集群节点"的映射，查询被下发到各分片做局部聚合，再由发起节点合并。见 [Distributed](/docs/CS/DB/ClickHouse/Distributed.md)。
- 副本：`ReplicatedMergeTree` 通过 Keeper 协调副本之间的一致性，读可以落在任一健康副本。见 [Replication](/docs/CS/DB/ClickHouse/Replication.md)。

这三层是叠加的：一个查询可能"跨分片 → 每分片内选副本 → 在副本内并行读多个 part"。任何一级配置失衡，都会表现成"整体慢"，所以排障必须先确定瓶颈在哪一级。

## Concurrency

高并发不是它的强项，原因是资源模型：一个查询默认吃满核，第二个查询只能等线程。可用的手段有优先级之分：

1. **加副本**（最直接）：多个副本分摊读，副本间通过 Keeper 同步，读放大由副本个数吸收；
2. **限制单查询资源**：`max_threads` 调小、配资源配额（`CREATE QUOTA` / settings profile），把"一个查询吃满"变成"多个查询并行"；
3. **前置缓存层**：把高频聚合结果落到小表或物化视图，避免重复扫描；
4. **加线程**（最差）：线程数超过核数只会增加上下文切换。

## Links

- [ClickHouse](/docs/CS/DB/ClickHouse/ClickHouse.md)
- [Storage Engine](/docs/CS/DB/ClickHouse/StorageEngine.md)
- [Distributed](/docs/CS/DB/ClickHouse/Distributed.md)
- [Replication](/docs/CS/DB/ClickHouse/Replication.md)

## References

- [ClickHouse Architecture](https://clickhouse.com/docs/development/architecture)
- [ClickHouse Settings](https://clickhouse.com/docs/operations/settings)
