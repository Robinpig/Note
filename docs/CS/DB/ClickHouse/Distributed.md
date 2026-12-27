## Introduction

ClickHouse 的分布式不是"一个集群一个系统"，而是**本地表 + 路由表**的人为组合：每台机器各自建本地表存自己那份数据，再用一张 `Distributed` 逻辑表把它们拼成"看起来是一张表"。理解这个组合，才能理解它的分布式聚合为什么便宜、join 为什么危险。

> [!IMPORTANT]
> 基线：ClickHouse 26.8 LTS。

![图 1. 分布式查询两阶段：分片内先做局部聚合，只有部分结果过网络，发起节点再归并一层。](./img/ch-distributed.svg)

## The Two-Layer Table

```sql
-- 每台分片上：本地表存数据
CREATE TABLE events_local ON CLUSTER main
ENGINE = ReplicatedMergeTree('/clickhouse/tables/{shard}/events', '{replica}')
ORDER BY (tenant_id, event_time);

-- 任一节点上：逻辑表只做路由
CREATE TABLE events ON CLUSTER main AS events_local
ENGINE = Distributed(main, default, events_local, rand());
```

四条纪律：

1. **本地表用 `ON CLUSTER` 建**，保证所有节点结构一致；
2. **`Distributed` 表指向本地表名**，分片键的表达式决定数据落到哪个分片；
3. **查询走逻辑表，DDL 走 `ON CLUSTER`**——直接对逻辑表 `ALTER` 不会改本地表结构；
4. **`DROP` 逻辑表不删数据**，只删路由定义。

## Sharding Key

分片键决定"数据散得匀不匀"，也决定"查询能否只打一个分片"：

| 分片键 | 均匀性 | 单分片查询 | 适用 |
| :--- | :--- | :--- | :--- |
| `rand()` | 最好 | 不可能 | 纯聚合分析，随机散最省心 |
| `cityHash64(user_id)` | 好 | 按 user_id 过滤时可定位 | 常见选择 |
| `tenant_id` | 差（大租户倾斜） | 可按租户定位 | 多租户且租户体量相近 |
| `toYYYYMM(ts)` | 差（时间倾斜） | 按时间定位 | 很少用：会让最新月份全压一个分片 |

倾斜的判定方法是看 `system.clusters` 与实际各分片的 `system.parts` 行数分布，而不是凭设计意图猜。

## Distributed Aggregation

`GROUP BY` 在分布式下的执行是两阶段：

1. 各分片**本地扫描并做局部聚合**，产出"部分聚合结果"；
2. 发起节点把部分结果再聚合一次，得到最终值。

所以过网络的是中间结果，不是原始行——这是它在大表聚合上仍然便宜的根本原因。但两种情况下这个前提会破：

- **分组基数极高**（如按 `trace_id` 分组）：中间结果接近原始行数，网络成为瓶颈；
- **`SELECT *` 或 `ORDER BY` 全量排序**：无法下推，等于把数据搬到发起节点。

此时要么改查询（减少分组基数、加 `LIMIT` 前先聚合），要么接受"分布式不划算"。

## Joins in a Distributed Cluster

这是最容易出事的一块：

| 方式 | 行为 | 什么时候用 |
| :--- | :--- | :--- |
| 普通 `JOIN` | 右表在**每个分片**各重建一次 | 右表很小 |
| `GLOBAL JOIN` | 右表只拉取一次，再分发 | 右表中等、查询频繁 |
| 字典 `dictGet` | 完全避开 join，按下标取 | 维表稳定、key 可枚举 |

维表放在 ClickHouse 里做 join 是逆着设计走：它的 join 是内存哈希为主，大表 join 大表很容易触发内存上限。正确做法是把维表做成字典、或在写入侧就把宽表打平。

## Distributed DDL

`ON CLUSTER` 的 DDL 由发起节点写进 Keeper 队列，各节点依次执行：

- 它是**异步**的，返回成功不代表所有节点都改完了；
- 某节点执行失败会留在 `system.distributed_ddl_queue`，需要人工介入；
- 因此变更后要核对各节点的 `system.tables` 与 `SHOW CREATE TABLE`，不能只看"命令返回 OK"。

## Scaling

- **加分片**：新分片建好后，`Distributed` 表要重新加载集群配置；历史数据不会自动重分布，需要 `INSERT INTO ... SELECT` 或重导。
- **加副本**：在 Keeper 路径下加一个新副本名即可，数据从已有副本拉取，磁盘会先涨（拉全量）再稳定。
- **缩容**：先停写该分片、迁走数据，再摘除——直接摘会留下"路由里有、节点已无"的空洞。

## Links

- [ClickHouse](/docs/CS/DB/ClickHouse/ClickHouse.md)
- [Replication](/docs/CS/DB/ClickHouse/Replication.md)
- [Table Engines](/docs/CS/DB/ClickHouse/TableEngines.md)

## References

- [ClickHouse Distributed Engine](https://clickhouse.com/docs/engines/table-engines/special/distributed)
- [ClickHouse Cluster Setup](https://clickhouse.com/docs/architecture/cluster-deployment)
