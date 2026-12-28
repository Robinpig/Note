> [!IMPORTANT]
> 本篇的工具分工与机制以 **TiDB v26.9.0 / v8.5 LTS** 的官方工具链口径为准；涉及内部实现的描述标注了对应的组件。

## Introduction

TiDB 的工具链按「集群生命周期」分四段：**部署运维**（TiUP / TiDB Operator）、**导入迁移**（Dumpling / Lightning / DM）、**持续同步**（TiCDC）、**备份恢复与校验**（BR / sync-diff-inspector / Dashboard）。记住一条分界线就不会混：**凡是需要绕开 SQL 层批量写数据的，都用「生成 SST + ingest」这条路**（BR 恢复、Lightning 导入），凡是需要「读全量数据」的，都尽量复用快照读而不是逐行扫（BR 备份、checksum）。

## TiUP and Operator

| 工具 | 形态 | 职责 |
| :--- | :--- | :--- |
| **TiUP** | 命令行组件管理器 + `cluster` 子命令 | 多机部署、扩缩容、滚动升级、参数变更、监控栈 |
| **TiDB Operator** | Kubernetes Operator（CRD `TidbCluster`） | 同样的生命周期，但在 K8s 上以控制器方式实现 |

两者是**二选一**关系，不是叠加。要点：

- `tiup playground` 单机起最小集群（开发用，不代表生产参数）；
- `tiup cluster upgrade` 是滚动升级：逐台停服 → 换二进制 → 拉起，期间集群继续服务；
- `tiup cluster scale-in` 下线 TiKV 节点时，PD 会先把该 store 上的副本迁走（`evict-leader` + region 迁移），所以在缩容完成前不要强杀进程；
- Operator 的 `TidbCluster` CRD 把「拓扑 + 版本 + 存储类 + 配置」声明化，控制器负责把实际状态推向声明状态——它同时是 TiDB Cloud 的底座。

## BR: Physical Backup

BR（Backup & Restore）做的是**物理备份**：直接读 TiKV 的 SST 与元信息，把「某个时间点的数据文件」整体搬到对象存储。

| 能力 | 机制 |
| :--- | :--- |
| 全量备份 `br backup full` | 取一个快照 ts，按 Region 并发导出 SST + 写 `backupmeta`（含 ts、schema、checksum） |
| 日志备份 + PITR | 持续备份增量 KV 变化（日志备份），恢复时「全量 + 重放日志到目标 ts」 |
| 恢复 `br restore` | 把 SST 通过 **ingest** 接口写回 TiKV，**不经 SQL 层、不走 Raft 日志复制** |

三个必须知道的前提：

1. **恢复目标是空集群/空库**：因为 ingest 直接把文件塞进 RocksDB，如果目标已有数据会冲突；
2. **备份的 ts 与 GC safepoint 耦合**：备份的时间点必须晚于 safepoint，否则旧版本已被清掉；PITR 场景下 `tikv_gc_life_time` 必须覆盖整个日志备份窗口；
3. **BR 与逻辑备份的取舍**：BR 快、保一致性，但只能恢复到「同构集群」；逻辑备份（Dumpling）慢、可挑选库表、可跨引擎。

## Lightning: Bulk Load

Lightning 解决「把大量外部数据快速灌进 TiDB」，v8.5 的主流是 **local 模式**：

1. 在 Lightning 本地把源数据（CSV/SQL/Parquet）排序、编码、生成 SST；
2. 通过 TiKV 的 ingest 接口把 SST 直接落地到对应 Region；
3. 绕开 SQL 层与 Raft 日志复制，所以单机能做到 TiB/小时级。

代价与限制同样明确：

- **目标表必须为空**（ingest 的语义要求，与 BR 恢复同源）；
- **唯一键冲突要自己定策略**：`conflict.strategy` 取 `error` / `replace` / `ignore`；
- 导入完成后要做一次 `ADMIN CHECKSUM TABLE` 或 `CHECK TABLE` 对账，确认没有丢行；
- 老的 `backend` 模式（走 SQL 层 `LOAD DATA`）速度慢、对在线集群冲击大，已不推荐。

## DM: One-Time Migration

DM（Data Migration）负责「存量 MySQL/MariaDB 迁到 TiDB」的全链路：

| 阶段 | 做法 |
| :--- | :--- |
| 全量 | Dumpling 导出 + Lightning 导入（或 DM 内置的全量逻辑） |
| 增量 | 伪装成 MySQL slave 拉 binlog，解析成行事件应用到 TiDB |
| 分片合并 | 上游多分片表合成 TiDB 单表，处理分片间 DDL 的协调（悲观/乐观两种模式） |
| 断点续传 | relay log + checkpoint 持久化，重启从 checkpoint 继续 |

DM 的定位是**一次性割接**。长期双向或多向同步不要用它——那是 TiCDC 的场景。

## TiCDC: Change Data Capture

TiCDC 从 TiKV 的 CDC 接口拉增量 KV 变化（基于 Raft log 的 resolved-ts 之后的变更流），组成 **changefeed** 输出到下游：

| 环节 | 机制 |
| :--- | :--- |
| 拉取 | owner 节点按 Region 从 TiKV 拉 KV 事件，汇聚成按 commit_ts 排序的变更流 |
| 排序 | sorter 把乱序的 KV 事件按 ts 重排（落盘缓冲，避免内存爆） |
| 分发 | sink 按协议编码输出：TiDB / MySQL / Kafka（canal-json、open-protocol、Maxwell）/ 对象存储 / Webhook |

两个关键点：

- **一致性锚点是 resolved-ts**：TiCDC 只能推进到「所有事务都已定论」的时间戳，所以它的延迟下界由 [TiKV](/docs/CS/DB/TiDB/TiKV.md) 的 `advance-ts-interval`（默认 20 s）与事务时长共同决定；
- **它取代了 tidb-binlog**：pump + drainer 自 v4.0.2 起废弃、v5.x 不再推荐，新方案一律 TiCDC。

## Checksum and Diff

| 工具 | 用途 | 机制 |
| :--- | :--- | :--- |
| `ADMIN CHECKSUM TABLE` | 校验单表数据一致性 | 按快照 ts 扫全表算 CRC64，可与上游对比 |
| `sync-diff-inspector` | 跨库/跨集群对账 | 分块比对，输出差异行与修复 SQL |
| TiDB Dashboard | 可视化诊断 | 慢查询、热点、拓扑、SQL 语句分析 |

一个实践细节：`ADMIN CHECKSUM TABLE` 是**重操作**（全表扫），大表应分表分批做，或改用 BR 的 backupmeta 里的 checksum 做「备份即校验」。

## Deprecated Mapping

| 已废弃 | 替代者 |
| :--- | :--- |
| `mydumper` / `loader` | Dumpling + Lightning |
| `syncer` | DM（增量阶段） |
| `tidb-binlog`（pump + drainer） | TiCDC |

## Tool Selection

| 需求 | 选谁 | 关键约束 |
| :--- | :--- | :--- |
| 首次全量迁移 | Dumpling + Lightning（或 DM 全量） | 目标表为空 |
| 持续同步 / 多活 / 旁路数仓 | TiCDC | 下游需能消费有序变更流 |
| 容灾备份 + 任意时间点恢复 | BR 全量 + 日志备份（PITR） | 日志窗口需覆盖 GC 保留期 |
| 迁移后对账 | sync-diff-inspector / `ADMIN CHECKSUM` | 大表分批，避免压垮集群 |
| 自建部署与升级 | TiUP cluster | 缩容前等 Region 迁完 |
| K8s 上的生命周期管理 | TiDB Operator | 与 TiUP 二选一 |

## Links

- [TiDB](/docs/CS/DB/TiDB/TiDB.md)
- [TiKV](/docs/CS/DB/TiDB/TiKV.md)
- [MVCC_And_GC](/docs/CS/DB/TiDB/MVCC_And_GC.md)
- [PD](/docs/CS/DB/TiDB/PD.md)
- [Comparison](/docs/CS/DB/TiDB/Comparison.md)

## References

- [TiUP 简介](https://docs.pingcap.com/zh/tidb/v8.5/tiup-overview/)
- [备份与恢复概览](https://docs.pingcap.com/zh/tidb/v8.5/backup-and-restore-overview/)
- [TiDB Lightning 简介](https://docs.pingcap.com/zh/tidb/v8.5/tidb-lightning-overview/)
- [DM 简介](https://docs.pingcap.com/zh/tidb/v8.5/dm-overview/)
- [TiCDC 简介](https://docs.pingcap.com/zh/tidb/v8.5/ticdc-overview/)
