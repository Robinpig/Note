> [!IMPORTANT]
> 本篇的 Region 阈值、resolved-ts 与线程模型取 **TiKV v8.5.8** 源码，行为对照官方文档 **v8.5 LTS**。

## Introduction

TiKV 是 TiDB 的行存引擎，对外是一个分布式事务型 KV 存储，对内是「RocksDB 单机引擎 + multi-raft 复制 + MVCC 编码 + Coprocessor」四层叠起来的东西。

理解它要先拆掉两个常见误解：

- **TiKV 不是「每个 Region 一个 RocksDB」**。同一个 TiKV 实例上的所有 Region 共享两个 RocksDB 实例（raftdb 与 kvdb），Region 只是 key 区间加上一组 Raft 状态，落在共享的 LSM 里；
- **TiKV 不是「只存用户数据」**。表结构元信息（`m_` 前缀）、统计信息（`mysql.stats_*` 的 KV 形态）都在这里；PD 只管协调状态，不管数据本体。

本页按「分片 → 复制 → 落盘 → 对外接口」四层往下走：Region 怎么切、Raft 怎么保证多数派、RocksDB 怎么承接写入、以及 TiKV 对外提供的三张面孔（KV、Coprocessor、resolved-ts）。

## Region

Region 是「一段左闭右开的 key 区间 `[start, end)` + 一组 Raft 副本」。它是分片、复制、调度的共同单位——一个 Region 的所有副本数据完全相同，一个 Region 的读写只由一个 leader 承接。

v8.5.8 的阈值全部在 `components/raftstore/src/coprocessor/config.rs` 里，注意它们是**推导关系**而不是四个独立配置：

| 项 | 取值 | 推导规则 |
| :--- | :--- | :--- |
| 分裂大小 `SPLIT_SIZE` | **256 MiB** | v8.3.0 起从 96 MiB 上调；注释明确写了「< 8.3.0 是 96MB」 |
| 最大大小 `region_max_size` | **384 MiB** | `split_size × 3/2`，超过就强制分裂 |
| 分裂 key 数 `region_split_keys` | **2 560 000** | `split_size(MB) × 10000`（按平均每 key 100 B 估算） |
| 最大 key 数 `region_max_keys` | **3 840 000** | `split_keys × 3/2` |
| 批量分裂上限 `BATCH_SPLIT_LIMIT` | **10** | 一次分裂请求最多产出 10 个新 Region |
| Bucket 大小 `DEFAULT_BUCKET_SIZE` | **50 MiB** | 桶大于 2 倍该值时触发分裂 |
| Raftstore V2 分裂 | **10 GiB** | 多 RocksDB 架构（partitioned raftstore）下的取值 |

![图 1. Region 的切分与桶：读法——上方是一段连续 key 空间被切成若干 Region，每个 Region 标注 256 MiB 的分裂水位与 384 MiB 的强制分裂水位；下方是 Region 内部按 bucket 再切 50 MiB 的读并行单位](./img/tidb-region-split.svg)

三个由这些数字直接推出的结论：

- **Region 大小是可调的性能杠杆**：调小 → 扫描并行度上升、调度粒度更细；代价是 Raft 心跳、PD 元信息与 cop 请求数量同时上升。百万 Region 场景需要专门的调优（官方有独立最佳实践页）；
- **256 MiB 不是硬上限**：写入超过 384 MiB 或 384 万 key 才强制分裂，中间这段是「可以更大但我建议你分裂」的缓冲；
- **bucket 是读并行不是分片**：`enable_region_bucket` 默认**关闭**，开启后一个 Region 内部按 50 MiB 桶再切，让 cop 请求能在一个 Region 内并行——它不改变 Raft 副本的边界。

## Multi-Raft

每个 Region 独立跑一组 Raft，这就是 multi-raft-group：整个集群同时存在几十万组 Raft，但每组只需要自己的日志、自己的选举、自己的 quorum。

写入路径的固定顺序：

1. 请求必须落到 **leader**（follower 会返回 `NotLeader` 并带上新 leader 地址，客户端/Region Cache 就地更新）；
2. leader 把写请求（proposal）追加到本地 Raft log，**同时**发 `append` 给 followers；
3. **多数派持久化后**才 apply 到状态机（即写入 kvdb 的列族），再返回客户端；
4. 3 副本时至少 2 个落盘，因此单节点故障不丢已确认的写。

副本的增减不会直接「加一个 voter」，而是走 **Learner 过渡**：先 `AddLearner`（复制数据但不计票）→ 追上后 `PromoteLearner` → 移除旧副本；迁 leader 则多一步 `TransferLeader` 让目标 follower 主动竞选。PD 侧 `enable-joint-consensus` 默认开启，用 joint consensus 处理「换副本过程中 quorum 怎么算」这个经典难题，避免换副本期间失去多数派保护。

raftstore 的节拍参数（v8.5 默认）：

| 参数 | 默认 | 含义 |
| :--- | :--- | :--- |
| `raft-base-tick-interval` | 1 s | 内部时钟节拍 |
| `raft-heartbeat-ticks` | 2 | 心跳周期 ≈ 2 s |
| `raft-election-timeout-ticks` | 10 | 选举超时 ≈ 10 s |
| `prevote` | 开 | 预投票，避免网络抖动引发无谓选举 |
| `hibernate-regions` | 开 | 空闲 Region 进入休眠，减少心跳 |
| `store-io-pool-size` | 1 | 独立 IO 线程组，控制 raft log 写盘并发 |
| `consistency_check_method` | `mvcc` | 一致性校验按 MVCC 语义做（Raw 模式仅 RawKV 用） |

## RocksDB Inside TiKV

一个 TiKV 实例起**两个** RocksDB：

| 实例 | 存什么 | 列族 |
| :--- | :--- | :--- |
| **raftdb** | Raft 日志与 Raft 元信息 | `default` |
| **kvdb** | 用户数据、MVCC、Region 元信息 | `raft`（极少）、`lock`、`write`、`default` |

拆分两个实例的动机很直接：**Raft 日志是「写完就该丢」的流式数据，用户数据是长期资产**，两者的 compaction 策略、TTL、写放大特性完全不同，混在一个 LSM 里会互相拖累。

kvdb 的内存侧默认值（v8.5）：

- BlockCache 取系统内存的 **45%**（分 CF 口径 25% + 15% + 2% + 2% ≈ 44%，官方不建议超过 60%）；
- 每个 CF 单个 MemTable **128 MiB**、最多 **5 个**，写满且不能 flush 时**阻塞前台写入**（这是写延迟尖刺的典型来源）；
- 后台 compaction / flush 线程默认 **8**；CPU ≤ 8 时取「核数 − 1」。

![图 2. TiKV 内部结构：读法——左侧是请求入口（KV / Coprocessor / resolved-ts 三个接口），中间是 raftstore（propose → append → commit → apply）与 apply 线程池，右侧是共享的两个 RocksDB 实例及其列族](./img/tidb-tikv-internals.svg)

## Titan and IME

**Titan** 从 **v7.6.0** 起就是 TiDB 的默认存储引擎（不是「要不要开」的问题）：大 value 从 LSM 拆到 BlobFile，小 value 仍留在 RocksDB。真正要调的是阈值 `min-blob-size`：

- 写与点查为主 → 1 KB 更省写放大；
- 有大量范围扫描 → 至少 16 KB，因为 BlobFile 内的顺序性差，范围查询会退化成随机读（官方实测回退 40% 到数倍，属于性能回退而非不可用）；
- 空间要按 RocksDB 占用的 **2 倍**预留；v7.6.0 起默认压缩从 lz4 换成 zstd。

**IME（MVCC 内存引擎）** 是 v8.5.0 引入的存储侧变化：把最新版本的 MVCC 数据缓存在内存中，点查不必每次穿透到 LSM，同时显著改善「大量小事务」场景下的写放大。它解释了一个现象——同一条点查 SQL，在 8.5 上的 P99 往往比 8.1 低一截，而 SQL 层计划是一样的。

## Resolved TS

resolved-ts 是 TiKV 对外的一个「时间线承诺」服务：**对某个 Region，它保证「小于这个 ts 的所有事务都已经有结论」**（要么提交、要么回滚，不会再有新的锁出现）。有了它，读请求才能安全地推进自己的可见性水位——尤其是异步提交与 TiFlash 的读。

v8.5.8 的相关默认值（`src/config/mod.rs`）：

| 参数 | 默认 | 含义 |
| :--- | :--- | :--- |
| `resolved-ts.advance-ts-interval` | **20 s** | 推进 resolved-ts 的周期 |
| `resolved-ts.scan-lock-pool-size` | **2** | 扫描锁的并发线程数 |

这套机制在三个场景里不可替代：**（1）异步提交事务的提交时间戳需要被读侧「看见」；（2）TiFlash 需要知道「自己已经应用到哪个版本」，才能保证列存读不落后；（3）GC safepoint 需要一个「所有锁都已定论」的下界**。所以 resolved-ts 停摆的表象往往是「读延迟上升 + TiFlash 报 `region not ready`」，而不是某个明确的错误码。

## Three Faces of TiKV

同一个进程对外提供三组接口，理解它们的差别就理解了 TiKV 的定位：

| 接口 | 谁在用 | 语义 |
| :--- | :--- | :--- |
| **KV（txn / raw）** | TiDB 的 PointGet、prewrite/commit、GC | 单 key 或小批量 key 的读写，带时间戳与锁语义 |
| **Coprocessor** | TiDB 的 cop task、TiFlash 的表扫描 | 在 Region 内执行 DAG，返回部分结果（见 [Coprocessor_And_MPP](/docs/CS/DB/TiDB/Coprocessor_And_MPP.md)） |
| **resolved-ts / CDC** | TiFlash、TiCDC | 时间线推进与变更流 |

RawKV 是「不带事务」的那条支线（`raw_api`），仅用于不要求事务语义的场景；它与 MVCC 共用 RocksDB，但 GC 语义完全不同，两者混用时一致性校验方式也要跟着换（这正是 `consistency_check_method` 有 `raw` 与 `mvcc` 两个取值的原因）。

## Symptom to Cause

| 现象 | 机制原因 | 排查 |
| :--- | :--- | :--- |
| 写延迟尖刺、`Server Is Busy` | MemTable 写满阻塞、或 scheduler 写队列积压 | 看 `rocksdb:write-stall`、`storage:scheduler` 队列深度 |
| 单 Region 热点 | 自增主键或单调时间戳造成写入集中在一个 Region | 热点调度器、`SHOW TABLE ... REGIONS`、考虑打散主键 |
| Region 数量暴涨 | Region 调小、或大量小表按表切分 | `PD` 的 Region 统计、考虑 bucket 与 `split-region-on-table` |
| TiFlash 读报「region not ready」 | resolved-ts 落后或 Region 正在切 | 看 `region_resolved_ts` 指标与 `advance-ts-interval` |
| 点查延迟高但 CPU 不高 | 版本链太长、或 BlockCache 命中率低 | [MVCC_And_GC](/docs/CS/DB/TiDB/MVCC_And_GC.md)、`rocksdb:block-cache` 命中率 |

## Links

- [TiDB](/docs/CS/DB/TiDB/TiDB.md)
- [Transaction](/docs/CS/DB/TiDB/Transaction.md)
- [MVCC_And_GC](/docs/CS/DB/TiDB/MVCC_And_GC.md)
- [PD](/docs/CS/DB/TiDB/PD.md)
- [TiFlash](/docs/CS/DB/TiDB/TiFlash.md)
- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [RocksDB Compaction](/docs/CS/DB/RocksDB/Compaction.md)

## References

- [TiKV 简介](https://docs.pingcap.com/zh/tidb/v8.5/tikv-overview/)
- [TiDB 数据库的存储](https://docs.pingcap.com/zh/tidb/v8.5/tidb-storage/)
- [TiKV 配置文件](https://docs.pingcap.com/zh/tidb/v8.5/tikv-configuration-file/)
- [Titan 简介](https://docs.pingcap.com/zh/tidb/v8.5/titan-overview/)
- [大规模 Region 集群调优最佳实践](https://docs.pingcap.com/zh/tidb/v8.5/massive-regions-best-practices)
- https://github.com/tikv/tikv/blob/v8.5.8/components/raftstore/src/coprocessor/config.rs
- https://github.com/tikv/tikv/blob/v8.5.8/src/config/mod.rs
