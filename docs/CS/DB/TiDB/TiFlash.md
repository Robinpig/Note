> [!IMPORTANT]
> 本篇的副本角色、DeltaTree 分层与 MPP 路径取 **TiFlash v26.9.0** 源码，行为对照官方文档 **v8.5 LTS**。

## Introduction

TiFlash 是 TiDB 的列存副本，用来承接 HTAP 里的分析负载。它既不是「另一个数据库」，也不是 TiKV 的分支，而是**同一份 Raft Group 里的一种特殊成员**：同一张表可以同时有 TiKV 行存副本与 TiFlash 列存副本，由优化器按代价选读哪边。

它的存在回答了一个具体问题：**怎么在不牺牲 OLTP 的前提下，让分析查询读到强一致的数据，且不需要 ETL 同步**。答案由两部分拼成——复制走 Raft（所以不需要同步工具），读走「已应用进度 + MVCC 过滤」（所以不会读到旧数据）。

## Learner Replica

TiFlash 副本在 Raft 组里的角色是 **Learner**：

| 特性 | Voter（TiKV） | Learner（TiFlash） |
| :--- | :--- | :--- |
| 参与选举与投票 | 是 | **否** |
| 计入 quorum | 是 | **否** |
| 接收 Raft log | 是 | 是（异步） |
| 影响写延迟 | 是 | **否** |

由此得到两条最重要的性质，也顺手纠正两处常见误解：

1. **TiFlash 不会拖慢写入**：TiKV 的写只要多数派 voter 落盘即可返回，不用等 TiFlash 追上。TiFlash 挂了、慢了，OLTP 写完全不受影响；
2. **TiFlash 不会读到脏数据**：复制是异步的，但**读路径上有显式的一致性检查**——TiDB 会把请求的 MVCC 快照时间戳带给 TiFlash，TiFlash 确认「本 Region 的 applied index 已经覆盖该时间戳所需的数据」才返回，否则报 `region not ready` 让 TiDB 重试或回退到 TiKV。「异步所以读到旧数据」是错的，异步的是复制进度，不是读的一致性。

建副本只需一句 `ALTER TABLE t SET TIFLASH REPLICA 1`，之后 PD 会按 Placement Rule 生成 learner 副本并复制历史数据（走快照 + 增量日志）。

![图 1. TiFlash 的复制与读路径：读法——左侧是 TiKV 三个 voter 的 Raft 组，右侧是 TiFlash learner 接收日志并 apply 到 DeltaTree；下方两条读路径分别是 cop（表扫描下推）与 MPP（跨节点 shuffle）](./img/tidb-tiflash.svg)

## DeltaTree

TiFlash 的存储引擎叫 **DeltaTree**，与 RocksDB 是两套完全不同的组织方式。它的名字就是它的结构：**Delta 层（行式、可变）+ Stable 层（列式、不可变）**。

| 层 | 形态 | 写入方式 | 读法 |
| :--- | :--- | :--- | :--- |
| Delta | 内存/小文件，按行 | 新数据直接插入，按 `(handle, ts)` 排序 | 小范围扫描 + 版本过滤 |
| Stable | 列式 DTFile，按段（segment）/包（pack）组织 | 由 Delta 合并而来，不可变 | 按列读 pack，靠索引裁剪 |
| 版本信息 | Delta 内的 MVCC 位图 / 版本列 | 随写入维护 | 按读的 `start_ts` 过滤可见行 |

与「Parquet 文件 + 外表查询」的本质区别有三点：

- **可写**：DeltaTree 支持持续写入与更新，不需要「先导入数仓」；
- **带 MVCC**：同一行可以有多版本，读时按时间戳过滤，因此能提供与 TiKV 一致的快照语义；
- **在线合并**：Delta → Stable 的合并（delta merge）在后台持续进行，可以在线调参（`delta-merge` 相关配置），不必停写。

Delta 层不断累积会让读变慢（要同时扫 Delta + Stable），所以 **delta merge 的触发时机是 TiFlash 的核心调优点**：合并太频繁 → 写放大与 CPU 抖动；太懒 → 读路径扫太多小文件、P99 上升。

列存上的索引是另一层加速：TiFlash 支持普通二级索引与 **倒排索引（`USING INVERTED`）**，后者用于字符串等值/全文类过滤，能在 Stable 层把不匹配的 pack 直接跳过。

## MPP

MPP（Massively Parallel Processing）是 TiFlash 上的**第二层并行**：第一层是「一个 cop 请求在一个 Region 内并行扫」，第二层是「多个 TiFlash 节点之间按 shuffle key 重分布数据后并行计算」。

关键算子是 **Exchange**：

- `ExchangeSender`：把本节点某一步的结果按 hash/广播/单点方式发出去；
- `ExchangeReceiver`：接收其他节点的分片；
- 一个典型的 hash join 会被拆成「两侧各自本地 build/probe 的一部分 + 若干次 exchange + 最终聚合」，`EXPLAIN` 里出现这两个算子即代表走了 MPP。

触发条件（v8.5）：

1. 涉及的表有 TiFlash 副本；
2. `tidb_allow_mpp = ON`（v8.5 默认 ON）；
3. 代价模型认为 MPP 更优（数据量与 join 规模是主要变量）；
4. 计划里没有 MPP 不支持的算子（部分窗口函数、某些相关子查询不支持）。

不满足时仍可用 TiFlash，只是退化成「表扫描 + 谓词/聚合下推」的 cop 模式：省了列存扫描与网络，但 join 还得回 TiDB 层做。所以「建了 TiFlash 副本，join 一定快」不成立——**要看是否真的走了 MPP**。

## Reading: Engine Selection

| 手段 | 写法 | 用途 |
| :--- | :--- | :--- |
| 自动（默认） | — | 优化器按代价在 TiKV / TiFlash 之间选，甚至同查询混用 |
| Hint 强制 | `/*+ read_from_storage(tiflash[t]) */` | 排查「为什么没走列存」 |
| 引擎白名单 | `SET SESSION tidb_isolation_read_engines = "tidb,tiflash"` | 把 TiKV 从候选里去掉 |
| 副本读策略 | `tidb_replica_read` | 控制读 follower / learner / 混合，影响延迟与一致性取舍 |

一致性口径需要说清：**走 TiFlash 的读拿到的是「不晚于请求时间戳」的快照**，与 TiKV 读在语义上等价（同为 SI），差别只在物理路径。因此把同一查询在两边跑，结果应当一致；若不一致，问题在统计信息或计划，而不是「列存不准」。

## Disaggregated Mode

TiFlash 支持**存算分离**部署（disaggregated）：计算节点无本地盘，数据写进对象存储（S3 / GCS），本地只留缓存与 write-through 层。它解决的是「列存副本的扩容粒度太大」——加一个 TiFlash 节点要连带复制一份数据，存算分离后计算节点可以弹性增减，数据只有一份。

取舍也很明确：

- 收益：存储成本按对象存储计价、计算弹性、副本恢复不必重新全量复制；
- 代价：冷读要打对象存储（延迟与带宽都受限），本地缓存命中率成为关键指标；写入路径多一层「先写 S3 再写本地」的复杂度。

## Symptom to Cause

| 现象 | 机制原因 | 排查 |
| :--- | :--- | :--- |
| 分析查询没走 TiFlash | 无副本、MPP 条件不满足、代价判断偏向 TiKV | `EXPLAIN` 看 `cop[tiflash]` / `mpp[tiflash]`，检查 `tidb_allow_mpp` |
| 报 `region not ready` | applied index 落后于请求时间戳 | resolved-ts 推进（[TiKV](/docs/CS/DB/TiDB/TiKV.md)）、TiFlash 节点负载 |
| 读 P99 抖动 | Delta 层过厚、delta merge 太懒 | `delta-merge` 配置、`tiflash_raft_apply` 与 IO 指标 |
| TiFlash 磁盘暴涨 | 副本数多于需要、或合并碎片堆积 | `information_schema.tiflash_replica`、段文件统计 |
| 建副本很久不完 | 历史数据快照复制受带宽/IO 限制 | `tiflash_replica` 的 `progress`、TiKV 的 snapshot 限速 |

## Links

- [TiDB](/docs/CS/DB/TiDB/TiDB.md)
- [TiKV](/docs/CS/DB/TiDB/TiKV.md)
- [Coprocessor_And_MPP](/docs/CS/DB/TiDB/Coprocessor_And_MPP.md)
- [PD](/docs/CS/DB/TiDB/PD.md)
- [ClickHouse](/docs/CS/DB/ClickHouse/ClickHouse.md)

## References

- [TiFlash 简介](https://docs.pingcap.com/zh/tidb/v8.5/tiflash-overview/)
- [使用 TiFlash MPP 模式](https://docs.pingcap.com/zh/tidb/v8.5/use-tiflash-mpp-mode/)
- [TiFlash 存算分离架构](https://docs.pingcap.com/zh/tidb/v8.5/tiflash-disaggregated-and-s3/)
- https://github.com/pingcap/tiflash
