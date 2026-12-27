## Introduction

ClickHouse 的副本机制与"主从复制"直觉相反：副本之间**不互发数据**，而是各自按 Keeper 里的一张日志去拉取该有的 part。这个设计决定了它的所有行为特征——写入只落一个副本就能返回、副本滞后表现为队列积压、Keeper 不可用时集群退化为"读旧数据"。

> [!IMPORTANT]
> 基线：ClickHouse 26.8 LTS。

![图 1. 副本靠 Keeper 记账：写入方把 part 登记到 Keeper 日志，其它副本各自拉取，Keeper 只维护"谁该有哪个 part"。](./img/ch-replication.svg)

## ReplicatedMergeTree

副本表在引擎参数里多两个必填项：

```sql
ENGINE = ReplicatedMergeTree('/clickhouse/tables/{shard}/events', '{replica}')
```

- **第一个参数是 Keeper 路径**：同一张表的所有副本必须用**完全相同**的路径，路径里通常带 `{shard}` 宏；不同分片必须用不同路径，否则会把两个分片的数据混成"同一张表的副本"（经典事故）。
- **第二个参数是副本名**：同一分片内必须唯一，且**必须稳定**——重装时改名会被当成新副本，触发整个 part 集重新同步。

## Replication Flow

1. 客户端把数据写到一个副本，该副本落盘生成本地 part；
2. 该副本向 Keeper 的副本日志追加一条"新 part 已存在"的记录；
3. 其它副本轮询日志，看到新记录后**自己去拉取**（从写入副本的磁盘或通过复制队列）；
4. 拉取完成后各自把 part 挂到自己的表上，并对本地已存在的相同数据做去重。

关键推论：

- **任意副本可写**，没有主节点；写入成功后由该副本负责登记；
- **副本之间是对等拉取**，所以写入方磁盘成为临时热点，这也是大 part 复制慢的原因；
- **去重按 block 的哈希**：同一批数据重复插入（网络重试导致）会被识别并丢弃，这是它天然的幂等性来源。

## Consistency Knobs

| 设置 | 作用 | 代价 |
| :--- | :--- | :--- |
| 默认（不设 quorum） | 写一个副本即返回 | 其余副本异步追，可能读到旧数据 |
| `insert_quorum = N` | 等 N 个副本确认 | 延迟上升，可用性下降 |
| `insert_quorum_parallel` | 并发 quorum 写 | 旧实现是串行等待 |
| `select_sequential_consistency` | 读时要求数据已完整复制 | 读延迟上升，跨副本行为变化 |

需要"写完立刻读到"时，最省事的做法不是开 quorum，而是**读写都打同一个副本**（或同一组副本），把一致性成本压到应用层，而不是让整个集群为少数场景付代价。

## Monitoring Replication

`system.replicas` 是唯一的入口，重点看四列：

| 列 | 含义 | 异常意味着 |
| :--- | :--- | :--- |
| `queue_size` | 待拉取的日志条目数 | 网络或磁盘跟不上，副本在落后 |
| `absolute_delay` | 落后秒数 | 与 queue_size 一起判断是"卡住"还是"慢慢追" |
| `is_readonly` | 副本是否进入只读 | Keeper 失联或本地元数据损坏 |
| `parts_to_check` | 待校验的 part | 数据可疑，需要 `SYSTEM RESTART REPLICA` 或校验 |

排查顺序：先看 `is_readonly`（是就先把 Keeper 修好），再看 `queue_size` 是否持续增长，最后才怀疑数据不一致。

## Keeper

ClickHouse Keeper 是 ZooKeeper 协议的轻量实现，可用独立进程部署，也可以混布在 ClickHouse 节点上。要点：

- **必须奇数节点**，至少 3 个；单节点 Keeper 在多副本场景下等于单点；
- Keeper 存的是**元数据与协调状态**，不是数据本身——它丢了不会直接丢数据，但会让集群无法登记新 part、无法协调 DDL；
- Keeper 的监控指标（连接数、请求延迟、日志条目数）应当与数据节点同级；
- 迁移 Keeper 集群时，所有副本表要同步改路径配置，**不能只改一台**。

## Failure Scenarios

| 场景 | 表现 | 处置 |
| :--- | :--- | :--- |
| 某副本磁盘满 | 该副本 `is_readonly`，队列积压 | 清盘或扩容，`SYSTEM RESTART REPLICA` 恢复 |
| Keeper 少数节点挂 | 短时无感（多数派仍在） | 尽快补齐，别在此时做 DDL |
| Keeper 多数节点挂 | 新 part 无法登记，副本只读 | 恢复 Keeper 优先于一切 |
| 副本名被改 | 触发全量重新同步，磁盘暴涨 | 保持副本名稳定，改名等于换新副本 |
| 分片路径配错 | 两个分片被当成同一张表的副本 | 停写、清空错误副本、改正宏后重建 |

## Links

- [ClickHouse](/docs/CS/DB/ClickHouse/ClickHouse.md)
- [Distributed](/docs/CS/DB/ClickHouse/Distributed.md)
- [Operations](/docs/CS/DB/ClickHouse/Operations.md)
- [ZooKeeper](/docs/CS/Framework/ZooKeeper/ZooKeeper.md)

## References

- [ClickHouse Replication](https://clickhouse.com/docs/engines/table-engines/mergetree-family/replication)
- [ClickHouse Keeper](https://clickhouse.com/docs/guides/sre/keeper/clickhouse-keeper)
