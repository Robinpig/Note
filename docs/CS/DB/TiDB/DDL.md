> [!IMPORTANT]
> 本篇的任务表、调度组件与默认值取 **TiDB v26.9.0** 源码，行为对照官方文档 **v8.5 LTS**。

## Introduction

TiDB 的 DDL 只支持**在线异步变更**：不阻塞并发 DML，也没有「锁表 DDL」这个选项。这个约束不是产品取舍，而是分布式架构的必然——表结构散落在成千上万个 TiKV 节点上（元信息存在 KV 里，索引数据在各 Region），任何一处没改完都不能算完成。

v26.9.0 的 DDL 子系统相对 8.5 做过一次结构性重构，最直观的变化是：**任务不再放在内存队列里，而是放进一张真正的表 `mysql.tidb_ddl_job`**，并由「scheduler + worker」两个角色推进。理解这一点，才能理解为什么 `ADMIN SHOW DDL JOBS` 出来的任务在 owner 崩溃后不会丢。

## Actors

| 角色 | 职责 | 源码位置 |
| :--- | :--- | :--- |
| **Owner** | 全集群唯一的决策者，竞选产生，带租约 | `dist_owner.go`、`owner_mgr.go` |
| **JobSubmitter** | 接收 SQL 层的 DDL 请求，转成 job 写入任务表 | `job_submitter.go` |
| **JobScheduler** | 从表里取任务、判断能否并行、分派给 worker | `job_scheduler.go` |
| **JobWorker** | 真正把一个 job 推进状态机（含 reorg/backfill） | `job_worker.go`（44 KB） |
| **SchemaVersionManager** | 维护全局 schema 版本 +1 与 SchemaDiff | `schema_version.go` |
| **MinJobIDRefresher** | 维护「已被 GC 的最老 job id」下界 | `systable/min_job_id.go` |
| **DelRangeManager** | 把删除/truncate 产生的区间交给 GC | `table_lock.go` 等 |

owner 当选时（`ownerListener.OnBecomeOwner`）会把这些组件装配成一个 `jobScheduler`：`sysTblMgr`（任务表管理器）、`schemaLoader`、`minJobIDRefresher`、`unSyncedTracker`（未同步任务追踪）、`schemaVerMgr` / `schemaVerSyncer`、`delRangeMgr`。这套装配关系解释了为什么「owner 切换」在 v26.9.0 是**平滑交接**而不是「重启队列」——状态全在表里，新 owner 只要接上即可。

## The Job Table

任务表就是一张普通表，靠 SQL 读写，因此可以被外部观察、可以被 owner 原子更新：

```sql
-- 取任务：按 job_id 递增，只取 general 或 reorg 一类
select reorg, job_meta from mysql.tidb_ddl_job where job_id >= ? ... order by job_id;

-- 推进状态：整条 job_meta 用 protobuf 序列化后写回
update mysql.tidb_ddl_job set job_meta = ? where job_id = ?;
```

两个设计要点：

- **`reorg` 列把任务分成 `jobTypeGeneral` 与 `jobTypeReorg` 两类**。前者是「改元信息」的轻任务（`CREATE TABLE`、`RENAME`、`DROP`），后者是「要扫数据」的重任务（`ADD INDEX`、有损列类型变更、`MODIFY COLUMN`）。分开的直接好处是**两类任务可以并行**：加索引不必等另一个库的 `RENAME`；
- **job 本身是 protobuf 结构（`model.Job`）**，状态机字段（`State`）与类型字段（`Type`）都在里面。所以「任务进行到哪一步」不是内存变量，而是表里的一行数据——这就是 owner 挂了任务还能续的原因。

![图 1. DDL 任务流：读法——左侧 SQL 层提交 job，写入 `mysql.tidb_ddl_job`；中间 owner 的 scheduler 按 `general` / `reorg` 分流给 worker；右侧是 schema version +1 与 SchemaDiff 广播、以及 reorg 阶段的 backfill 与 MDL 保护](./img/tidb-ddl.svg)

## Schema Version: The Synchronization Trick

表结构变更的「生效」不是靠广播消息，而是靠**一个全局单调递增的版本号**（`/tidb/ddl/global_schema_version`，存在 PD）。机制是：

1. owner 完成一个 job 的元信息变更，调用 `updateSchemaVersion()`：**版本号 +1**，并把这次变更的 `SchemaDiff`（哪些表/索引变了、怎么变）写到该版本对应的记录里；
2. 所有 TiDB 节点各自轮询这个版本号（`schemaVerSyncer`，默认几秒一次，`schema_lease` 控制），发现版本变了就按 `SchemaDiff` 更新本地缓存的表结构；
3. 某节点的本地 schema 版本落后太多时，它会拒绝服务该表（报 `Information schema is outdated`），强制刷新——这是「宁可错杀不能读错」的保护。

`SchemaDiff` 的构造是一整套 `SetSchemaDiffFor*`（`schema_version.go`）：`CreateTables`、`TruncateTable`、`CreateView`、`RenameTable(s)`、`ExchangeTablePartition`、`TruncateTablePartition`、`DropTable(Partition)`、`RecoverTable`、`ReorganizePartition`、`PartitionModify`、`FlashbackCluster`……每个 DDL 类型都有自己的 diff 形状，这也是这棵树最大的复杂度所在。

## Online DDL States

`ADD INDEX` 是理解在线变更最好的例子。它按 F1 论文那套「多阶段可见性」推进，索引在 `public` 之前对优化器不可见：

| 状态 | 索引的可见性 | 允许的写 | 说明 |
| :--- | :--- | :--- | :--- |
| `absent` | 不存在 | 任意 DML | 任务刚建立 |
| `delete only` | 不可读 | INSERT 不写、DELETE 维护 | 只保证删得掉，不保证读得到 |
| `write only` | 不可读 | INSERT/UPDATE/DELETE 都维护 | 开始双写，读仍走旧索引集 |
| `write reorg` | 不可读 | 双写 + 回填历史数据 | **最耗时阶段**，backfill 在这里跑 |
| `public` | 可读可用 | 正常 | 对优化器可见，完成 |

`write reorg` 阶段就是 backfill：按主键区间扫全表、生成索引 KV 写入 TiKV。v26.9.0 的相关默认值：

| 变量 | 默认 | 含义 |
| :--- | :--- | :--- |
| `tidb_ddl_reorg_worker_cnt` | **4** | backfill 并发 worker 数 |
| `tidb_ddl_reorg_batch_size` | **256** | 单批处理行数 |
| `tidb_ddl_reorg_max_write_speed` | **0**（不限） | backfill 写入限速，用于保护在线业务 |
| `tidb_enable_dist_task` | **true** | 是否用分布式框架跑 backfill |

**Fast Online DDL**（v8.5.0 起）与**分布式 backfill**（`backfilling_dist_scheduler.go` / `backfilling_dist_executor.go`）是最近两代优化：前者复用了「表校验（checksum）」时已有的扫描结果来加速改名/加索引的元信息切换，后者把 backfill 拆成多个子任务分给不同 TiDB 节点并行执行，突破单节点 reorg worker 的吞吐天花板。

## MDL: Metadata Lock

`tidb_enable_mdl` 默认**开启**。它解决的是一类非常具体的竞态：一个长事务正在读表，另一个 session 要 `DROP` 该表或改列，如果直接改元信息，长事务后续的语句会读到「表结构已经变了但数据还是旧的」这种矛盾状态。

MDL 的语义比 MySQL 弱但够用：

- 它是**表级**的，粒度到表不到行；
- 它由 owner 统一裁决（`table_lock.go`），通过租约与心跳避免「owner 挂了锁不释放」；
- 它会让 DDL 在「有长事务持有该表」时等待，等待超时后 DDL 失败而不是强杀事务——所以「DDL 卡住」的第一嫌疑人是长事务，不是 DDL 本身。

一个实践细节：**MDL 与 `information_schema` 查询、`SHOW CREATE TABLE` 这类读也会互锁**。排查 DDL 卡顿时，先看 `ADMIN SHOW DDL JOBS` 的任务状态，再看 `INFORMATION_SCHEMA.DDL_JOB*` 与 `TIDB_TRX` 里谁持有该表。

## Parallelism Rules

「哪些 DDL 能并行」不是拍脑袋，是 owner 侧的相关性判断：

| 可并行 | 不可并行 |
| :--- | :--- |
| 不同表的 `ADD INDEX` / 有损列变更 | 同一张表上的任意两个 DDL |
| 不同表的逻辑 DDL（v8.2.0 起） | `DROP DATABASE` 与库内对象的 DDL |
| `general` 与 `reorg` 两类之间 | 同一 `reorg` 队列内的强相关任务 |

这套规则在源码里体现为「把 job 分到不同队列 + 队列内串行、队列间并行」。运维含义很直接：**批量给 100 张表加索引会排队，但不会互相阻塞到「全库停摆」**；而给一张大表连加 3 个索引，是最慢的用法——能合并的列应尽量一次 `ADD INDEX (a, b, c)`。

## Symptom to Cause

| 现象 | 机制原因 | 排查 |
| :--- | :--- | :--- |
| DDL 卡在 `write reorg` 很久 | backfill 吞吐受 `reorg_worker_cnt` / `batch_size` 限制 | 调大并发（注意对在线业务的影响）、开分布式任务 |
| DDL 一直 `queueing` | 前面有同表任务，或 owner 侧队列满 | `ADMIN SHOW DDL JOBS` 看 `job_id` 顺序 |
| owner 频繁切换 | PD/etcd 抖动、或 owner 节点资源不足 | `ADMIN SHOW DDL` 看 owner 变更历史 |
| 客户端报 `Information schema is changed` | schema 版本在事务期间变化 | 重试事务；长事务场景减少 DDL 频率 |
| `DROP TABLE` 后空间没释放 | Delete Range 未推进（GC 负责） | 见 [MVCC_And_GC](/docs/CS/DB/TiDB/MVCC_And_GC.md) 的 `mysql.gc_delete_range` |
| 加索引把 TiKV 打满 | backfill 无限速 | `tidb_ddl_reorg_max_write_speed` 设上限 |

## Links

- [TiDB](/docs/CS/DB/TiDB/TiDB.md)
- [TiDB_Server](/docs/CS/DB/TiDB/TiDB_Server.md)
- [MVCC_And_GC](/docs/CS/DB/TiDB/MVCC_And_GC.md)
- [Statistics_And_Optimizer](/docs/CS/DB/TiDB/Statistics_And_Optimizer.md)
- [Memory_And_Resource_Control](/docs/CS/DB/TiDB/Memory_And_Resource_Control.md)

## References

- [DDL 简介](https://docs.pingcap.com/zh/tidb/v8.5/ddl-introduction/)
- [Online DDL 与 MDL](https://docs.pingcap.com/zh/tidb/v8.5/metadata-lock)
- [DDL 执行原理（源码阅读）](https://pingcap.com/blog-cn/tidb-source-code-reading-17)
- [Fast Online DDL](https://docs.pingcap.com/zh/tidb/v8.5/tidb-global-sort)
- https://github.com/pingcap/tidb/tree/v26.9.0/pkg/ddl
