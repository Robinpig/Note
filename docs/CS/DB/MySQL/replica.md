## Introduction

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3） |
| 源码锚点 | tag `mysql-9.7.2`（`sql/rpl_replica.cc`、`sql/rpl_applier_reader.cc`、`sql/rpl_source.cc`） |
| 次要兼容目标 | 8.4.x LTS |
| 旧版本结论 | 8.0.22 及更早的 `slave` / `master` 术语、`Seconds_Behind_Master` 标为"旧" |

复制让一个 server（source，旧称 master）把自己写入 binlog 的数据变更传给一个或多个 server（replica，旧称 slave），由 replica 回放这些变更。它是"单点写 + 多副本读"的模型，所以**它解决的是可用性与读扩展，不解决写扩展**。

这项工作有三个容易混为一谈的东西：**传输**（binlog 有没有送到）、**回放**（送到的事务有没有执行完）、**可见性**（执行完的变更在 replica 上什么时候能被读到）。延迟、切换、读到旧数据这三类问题，分别落在它们身上。

## Mental Model

![图 1. 复制链路与三个位点：source 只写 binlog，replica 侧的接收（relay log）与执行（apply）是两条独立进度；读法是按段找差值，而不是只看一个延迟秒数](img/mysql-replication.svg)

记住这条链路的分工，比记住任何参数都重要：

| 角色 | 它只做一件事 | 它卡住时你看到什么 |
| :-- | :-- | :-- |
| dump thread（source 侧） | 读 binlog 并推送 | 源端 `SHOW PROCESSLIST` 里多一条 `Binlog Dump`；源端 binlog 堆积 |
| receiver（旧称 I/O thread） | 拉取事件并写 relay log | `Read_Source_Log_Pos` 不动；relay log 不再增长 |
| coordinator | 从 relay log 取事务，分发给 worker | relay log 增长但 `Exec_Source_Log_Pos` 不动 |
| worker × N | 并行回放事务 | 执行位点推进缓慢，`Seconds_Behind_Source` 持续上升 |

## Replication Workflow

事务在 source 上提交并写入 binlog；dump 线程把 binlog 事件推给 replica；receiver 写入本地 relay log；coordinator 读取 relay log、按依赖关系分发；worker 并行执行后提交。**relay log 是接收与执行之间的缓冲**，正是这个缓冲让"传输正常但回放很慢"成为一种常见状态。

几处 8.0 之后改过的默认值，旧笔记里往往是反的：

| 项 | 旧 | 8.0 起 / 9.7 |
| :-- | :-- | :-- |
| `log_replica_updates`（旧名 `log_slave_updates`） | OFF | **ON**，replica 回放的事务默认也写自己的 binlog（级联复制、切换的前提） |
| `replica_parallel_workers`（旧名 `slave_parallel_workers`） | 0（单线程回放） | **4**（8.0.27 起） |
| `replica_preserve_commit_order` | OFF | **ON**（8.0.27 起），保证 replica 上的提交顺序与 source 一致 |
| 术语 | master / slave | source / replica（8.0.26 起全面改名，旧名为弃用别名） |

### Terminology Migration

复制相关的文件名、命令、状态列与系统变量在 9.7 已全面改名，旧写法是弃用别名但仍可执行。旧系统变量以 `static Sys_var_deprecated_alias` 形式保留在 `sql/sys_vars.cc` 中，例如 `Sys_init_slave("init_slave", Sys_init_replica)`、`Sys_rpl_stop_slave_timeout`、`Sys_log_slow_slave_statements`、`Sys_slave_max_allowed_packet`、`Sys_slave_compressed_protocol`、`Sys_slave_exec_mode`、`Sys_slave_type_conversions`、`Sys_slave_sql_verify_checksum`。

| 旧写法 | 9.7 实际 |
| :--- | :--- |
| `rpl_slave.cc` | `sql/rpl_replica.cc` |
| `SHOW SLAVE STATUS` | `SHOW REPLICA STATUS` |
| `Seconds_Behind_Master` | `Seconds_Behind_Source` |
| `CHANGE MASTER TO` | `CHANGE REPLICATION SOURCE TO` |
| `master_*` / `slave_*` 系统变量 | `source_*` / `replica_*` |
| `REPLICATION SLAVE` 权限 | `REPLICATION REPLICA`（8.0.26 起） |

## Parallel Apply

并行回放的瓶颈从来不是"线程数"，而是"能不能判断两个事务互不冲突"。

| `replica_parallel_type` | 判定依据 | 特点 |
| :-- | :-- | :-- |
| `LOGICAL_CLOCK`（默认） | 事务在 source 上的提交组（同一组内可并行） | 组内并行、组间串行；组的大小取决于 source 的并发压力 |
| `DATABASE` | 按库划分，不同库的事务可并行 | 单库多表的热点业务几乎无收益 |

`LOGICAL_CLOCK` 的组大小又由 `binlog_transaction_dependency_tracking` 决定：

| 取值 | 含义 |
| :-- | :-- |
| `COMMIT_ORDER`（默认） | 依赖关系取"同一提交时刻"的事务，保守但普适 |
| `WRITESET` | 按事务写过的行集合判断冲突，冲突更少、组更大，需要 `binlog_format=ROW` |
| `WRITESET_SESSION` | 在 `WRITESET` 基础上再加"同一会话内必须有序" |

`replica_preserve_commit_order=ON` 是个重要取舍：它保证 replica 上的提交顺序与 source 一致（切换后不会出现"后提交的先落地"），代价是 worker 要排队提交，**并行度越高、这个约束越容易成为新瓶颈**。把它关掉能换来吞吐，但要接受 replica 上 binlog 顺序与 source 不一致。

还有一处与并行无关但同样致命的细节：**ROW 格式回放时，如果表没有主键或唯一键，每个行变更都要全表扫描定位**。这类表的更新在 replica 上的代价是 source 的几十倍，是"延迟查不出原因"的经典来源。

### How LOGICAL_CLOCK Works

并行回放靠两个数字，它们由 **source 在写 binlog 时打上去**，不是 replica 自己算的：

![图 3. 上半是五个事务的 `sequence_number` 与 `last_committed` 标记（T3/T4/T5 同组可并行），中间是 coordinator 按依赖图向 worker 分发、组为并行边界，下半是三种退化为串行的情形（大事务、依赖集中、顺序约束）。](img/mysql-parallel-apply.svg)

- `sequence_number`：事务在 source 上的全局序号，单调递增。
- `last_committed`：该事务依赖的最后一个事务的 `sequence_number`。**取值相同的一批事务属于同一提交组，组内可并行**。

所以并行度的上限不是 `replica_parallel_workers`，而是 **source 上真正并发提交的组有多大**。单线程写入的实例，`last_committed` 严格递增，组大小恒为 1——此时调大 worker 数没有任何收益。

`WRITESET` 把判定从「提交时刻」换成「写集合是否相交」：两个事务只要没碰同一行就能并行，即使它们的提交时刻相差很远。这会让组变大，代价是 source 上要维护行哈希（`transaction_write_set_extraction=XXHASH64`），且要求 `binlog_format=ROW`。

三种退化成串行的情况，按出现频率排序：

| 情形 | 证据 | 处置 |
| :-- | :-- | :-- |
| 大事务 | 单个 worker 长时间占住，其它 worker 空闲 | 拆批（分批提交），别指望调参 |
| 写集重叠（热点行） | 组大小长期为 1–2，worker 都闲着但延迟在涨 | 拆热点（分桶计数、队列化） |
| `replica_preserve_commit_order=ON` 且组很大 | 应用不慢、提交排队 | 权衡顺序保证与吞吐 |

MTS 的进度是按**组**记录的：`replica_checkpoint_group`（默认 512 个事件）与 `replica_checkpoint_period`（默认 300 毫秒）决定 checkpoint 粒度。粒度太细会带来额外开销，太粗则崩溃后要重放更多——这是「延迟正常但重启后恢复很慢」的一个隐藏原因。

## GTID

GTID 把"复制到哪个文件哪个位置"换成"哪些事务已经执行过"，是自动定位与切换的基础。

| 项 | 9.7 行为 |
| :-- | :-- |
| `gtid_mode` | 默认 **OFF**，需显式开启；切换要按 `OFF` → `OFF_PERMISSIVE` → `ON_PERMISSIVE` → `ON` 四步走 |
| `enforce_gtid_consistency` | 必须先于 `gtid_mode` 打开，否则某些语句（如事务内建临时表）无法保证 GTID 一致 |
| 自动定位 | `CHANGE REPLICATION SOURCE TO SOURCE_AUTO_POSITION = 1`，不再手写文件名与位点 |
| 已执行集合 | `gtid_executed`（全局）与 `gtid_purged`（已从 binlog 清掉的） |

两处实践要点：

- **errant transaction（游离事务）**：在 replica 上直接写入、或从别的源灌入的事务，会出现在 `gtid_executed` 里却不在 source 上。切换时新主会拒绝这类事务，通常表现为 `The slave is connecting using CHANGE MASTER TO MASTER_AUTO_POSITION = 1, but the master has purged binary logs containing GTIDs that the slave requires` 这类报错。发现越早越好，不要等到切换当天。
- **`gtid_purged` 不可回退**：一旦 binlog 被清理，被清理部分的 GTID 就永久进了 `gtid_purged`，用这份备份重建从库时必须带上它。

## Channel and Multi-Source

9.7 的复制是「按通道」组织的：默认通道名是空串，所有 `CHANGE REPLICATION SOURCE TO`、`START REPLICA`、`SHOW REPLICA STATUS` 都可以带 `FOR CHANNEL '名字'` 指向某个通道。

一个 replica 挂多个 source（多源复制）就是开了多个通道，每个通道有自己的 receiver、relay log 与位点，也各自可以配 worker 数（8.0.27 起 `replica_parallel_workers` 可按通道单独设置）。

| 操作 | 写法 |
| :-- | :-- |
| 建通道并指向源 | `CHANGE REPLICATION SOURCE TO SOURCE_HOST=..., SOURCE_AUTO_POSITION=1 FOR CHANNEL 'c1'` |
| 只启动某个通道 | `START REPLICA FOR CHANNEL 'c1'` |
| 看某通道状态 | `SHOW REPLICA STATUS FOR CHANNEL 'c1'` |
| 全部通道的元数据 | `performance_schema.replication_connection_configuration`（每通道一行） |

多源复制最容易出问题的地方是**主键与唯一键冲突**：多个源各自独立生成主键，汇到一个实例上就会撞。要么在源侧按业务分段（自增步长、不同号段），要么在目标侧放弃唯一性假设。`replica_exec_mode` 可以设成 `IDEMPOTENT` 让重复键被跳过，但那是止血手段——它同时也会吞掉真正的数据错误。

## Observing The Applier

`SHOW REPLICA STATUS` 给的是「每个通道一行」的快照，够用来判断有没有断、差多少；要看**回放内部**发生了什么，得看 `performance_schema` 的三张表：

| 表 | 一行代表什么 | 用来回答什么 |
| :-- | :-- | :-- |
| `replication_connection_status` | 一个通道的接收侧 | receiver 在跑吗？最后收到的 GTID 到哪 |
| `replication_applier_status_by_coordinator` | 一个通道的协调线程 | 协调线程卡在分发还是取事务 |
| `replication_applier_status_by_worker` | 一个 worker | **哪个 worker 在回放哪个事务、卡了多久** |

第三张表是排查「慢回放」的主力：它同时给出正在回放的事务、它所属 GTID、以及该事务在源端的提交时间戳。把「当前时间 − 该事务在源端的提交时间」按 worker 排序，就能看出延迟是均匀分摊在所有 worker 上（并行度不足），还是全部压在同一个 worker 上（依赖链太长，或某个大事务没人能并行）。

```sql
SELECT CHANNEL_NAME, WORKER_ID, APPLYING_TRANSACTION,
       APPLYING_TRANSACTION_IMMEDIATE_COMMIT_TIMESTAMP,
       TIMESTAMPDIFF(SECOND, APPLYING_TRANSACTION_IMMEDIATE_COMMIT_TIMESTAMP, NOW()) AS lag_s
FROM performance_schema.replication_applier_status_by_worker
ORDER BY lag_s DESC;
```

注意这个方法有一个前提：**源端与 replica 的时钟要大致同步**。时钟不同步时它和 `Seconds_Behind_Source` 会一起失真，这时只能用位点差（GTID 集合差集）来判断进度。

## Filtering

复制过滤是最容易被误用的一块，因为它有两套语义完全不同的规则：

| 变量 | 作用对象 | 在 ROW 格式下的可靠性 |
| :-- | :-- | :-- |
| `binlog_do_db` / `binlog_ignore_db` | source 侧决定写不写 binlog | 看的是**当前默认库**，跨库语句会被漏掉或误记 |
| `replicate_do_db` / `replicate_ignore_db` | replica 侧按库过滤 | 同样按默认库判断，不可靠 |
| `replicate_wild_do_table` / `replicate_wild_ignore_table` | replica 侧按表名模式过滤 | 可靠：以事件里真实的表名为准 |

两条硬结论：

- **不要用按库过滤**。`USE a; UPDATE b.t ...` 这类语句的默认库与实际表不在同一个库上，按库过滤的结果与直觉相反。
- **开了 GTID 就不要用过滤**。被过滤掉的事务在 replica 上仍会被记进 `gtid_executed`（因为它确实「收到并处理」了），于是 GTID 集合与实际数据不一致——这类偏差在切换时才会暴露，且无法用 `SOURCE_AUTO_POSITION` 自动修复。

## Semi-Sync and Group Replication

三种"比异步更强"的方案，边界完全不同：

| 方案 | 保证什么 | 代价 |
| :-- | :-- | :-- |
| 异步复制（默认） | 只保证"最终送到" | 切换可能丢最近的已提交事务 |
| 半同步（`rpl_semi_sync_source` / `rpl_semi_sync_replica` 插件） | 至少一个 replica 确认收到 binlog 才向客户端返回 | 每次提交多一个网络往返；超时后退化为异步 |
| 组复制（`group_replication`） | 多数派确认后提交，自带成员管理与选主 | 写延迟受最慢成员与网络影响，冲突检测有额外开销 |

### Semi-Sync Defaults

半同步的几个默认值值得记住：插件默认不启用（`rpl_semi_sync_source_enabled=OFF`），等待点是 **`AFTER_SYNC`**（先等 replica 确认、再在引擎层提交，避免"主库可见但从库没有"），超时 `rpl_semi_sync_source_timeout` 默认 10 秒，超时后自动退化为异步，直到 replica 追上再恢复。

它只解决"已提交事务是否至少在另一个节点上"，不解决成员管理与选主。失败模式很温和：超时即退化为异步，不会阻塞业务——这也是它常被当成"低成本增强"的原因。

### Group Replication

组复制默认是**单主模式**（`group_replication_single_primary_mode=ON`），一致性级别 `group_replication_consistency` 默认 `EVENTUAL`——即"最终一致"，读请求可能读到旧数据；要在组成员上读到最新数据，需要把它调成 `BEFORE` 或 `AFTER`，代价是每次读写都要等多数派。

![图 2. 上半是一次写入在组内的四段路径（本地事务 → 组通信广播 → 认证 → 多数派 ACK），中间是新成员的分布式恢复四步（选 donor → 传快照 → 追增量 → 入组），下半是两条硬限制与读法。](img/mysql-group-replication.svg)

#### Commit Path

写路径与异步复制的分界在最后一格：异步是"本地提交先返回，再往外发"；组复制是"广播给全组、认证通过、多数派确认，才向客户端返回"。因此**提交延迟 = 本地 fsync + 最慢的多数派成员 + 网络往返**，三个变量里只有第一个是单机能优化的。

#### Certification

认证（certification）是组复制唯一的冲突检测点：每个事务带着自己的写集合参与比对，与并发事务的写集合相交即判定冲突，后到的那个回滚。单主模式下几乎不会触发（只有主库写），**多主模式下这是主要失败来源**，也是多主不适合写热点表的原因。

#### Distributed Recovery

新成员加入不是"追 binlog 追到最后"，而是三件事：挑一个 donor、从它那里取一份快照补齐历史、再补上快照期间产生的增量。这个过程期间成员处于 `RECOVERING`，既不投票也不接业务读；数据量大时它比故障切换本身更耗时。donor 通常显式指定一个低负载成员，而不是让组随机挑。

#### Consistency Levels

| 值 | 语义 | 代价 |
| :-- | :-- | :-- |
| `EVENTUAL`（默认） | 事务提交即返回，读可能读到旧值 | 无额外等待 |
| `BEFORE_ON_PRIMARY_FAILOVER` | 新主接手时先追平再服务，避免读到回退 | 只在新主提升的瞬间等待 |
| `BEFORE` | 读之前等到本节点应用完所有已提交事务 | 每次读都等 |
| `AFTER` | 事务在本节点应用完才向客户端返回 | 每次写都等 |

`BEFORE` / `AFTER` 会把"读旧值"的窗口关掉，但把组内最慢成员的延迟摊到每一次读写上，所以只适合确实读后写的关键路径。

#### Limitations

- 只支持 **InnoDB**，其它引擎的表不能进组；
- 每张表**必须有主键**——认证阶段的写集合按主键比对，无主键表无法判定冲突；
- 必须开启 **GTID**，组内以 GTID 对齐进度；
- 成员数建议 **奇数**（3 或 5）并跨可用区，多数派语义要求"同时挂掉的少于一半"。

#### Failure Detection

被驱逐（`group_replication_member_expel_timeout` 默认 **5 秒**）与自动重加入（`group_replication_autorejoin_tries` 默认 **3 次**）是两套独立机制：前者由组通信层判定"这个成员失联了"，后者由本机自己尝试回到组里。被驱逐的成员默认转为只读（`group_replication_exit_state_action=READ_ONLY`），不再接受写。

## Where Lag Comes From

延迟不是一个原因，而是一组原因，每种的证据与处置都不同：

| 原因 | 证据 | 处置 |
| :-- | :-- | :-- |
| 大事务 | relay log 一次性涌入大量事件；回放期间 `Exec_Source_Log_Pos` 长时间不动 | 拆事务；控制批量 DML 的单次行数 |
| 并行度不足 | `replica_parallel_workers` 小，或 `LOGICAL_CLOCK` 组一直很小 | 提高 worker 数；用 `WRITESET` 让组变大 |
| 无主键表 | 回放某类 UPDATE 时 CPU/IO 飙升，延迟阶跃上升 | 补主键或唯一键——这是根治手段 |
| replica 机器弱于 source | 同一条语句在两侧耗时差异明显 | 对称部署：同规格、同参数、同索引 |
| replica 承担读流量 | 业务读高峰与延迟高峰重合 | 读写分离到不同实例，或用只读副本专门承接分析查询 |
| 从库落盘更严 | replica 上 `sync_binlog=1` + `innodb_flush_log_at_trx_commit=1`，source 上放宽 | 两侧口径一致；切换演练时按最严的一侧估算 |
| DDL 串行 | 大表 DDL 期间后续事务全部等待 | 用在线 DDL 或 gh-ost/pt-osc，避开高峰 |
| 网络 | `Read_Source_Log_Pos` 推进慢，relay log 不堆积 | 查链路带宽、RTT 与丢包 |

一个常被忽略的次序问题：**先看哪一段落后，再猜原因**。接收落后（②不动）与回放落后（③落后于②）是两类完全不同的病，混在一起猜只会浪费时间。

## Reading Seconds_Behind_Source

`Seconds_Behind_Source`（≤8.0.22 为 `Seconds_Behind_Master`）取自 `SHOW REPLICA STATUS`，是"最近被执行事件的原始时间戳"与 replica 当前时间之差。它有三个固有局限：

1. **依赖时钟**：源端时钟偏快，这个数就凭空变大；跨机房部署时它可能整体偏移。
2. **按事件记账**：大事务开始回放后，事件的原始时间戳是固定的，数值会"停"在那里不继续增长，看起来像卡住，实际仍在回放。
3. **不区分段**：它只反映执行侧，接收侧卡住时它可能显示 0（没有新事件可执行），因此**必须与三个位点一起看**。

判断"是否真的追平"，用 `Retrieved_Gtid_Set` 与 `Executed_Gtid_Set` 比对，比看秒数可靠。

## Failure and Failover

崩溃与切换时要守住几条：

| 环节 | 关键点 |
| :-- | :-- |
| relay log 完整性 | `relay_log_recovery` 默认 ON：启动时丢弃未执行的 relay log、重新从 source 拉取，避免回放半截事务 |
| 只读保护 | replica 上 `read_only=ON`、`super_read_only=ON`，防止误写产生 errant transaction |
| 切换前 | 确认候选主的 `gtid_executed` 覆盖所有副本，且没有游离事务；确认 `gtid_purged` 不会让旧副本无法接入 |
| 切换后 | 用 `SOURCE_AUTO_POSITION=1` 重建其余副本；核对 `Executed_Gtid_Set` 是否一致；抽样校验关键表行数 |
| 回切 | 原主重新加入前先确认它不持有额外的 GTID，否则要先抹掉这部分再接入 |

复制到这里讲的都是数据面（事件、并行、延迟）；「从哪个事务接着发」那半在控制面，见 [GTID](/docs/CS/DB/MySQL/GTID.md)。

## Links

- [binlog 二进制日志](/docs/CS/DB/MySQL/binlog.md)
- [redo log](/docs/CS/DB/MySQL/redolog.md)
- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [版本迁移](/docs/CS/DB/MySQL/Version_Migration.md)
- [Redis Replication](/docs/CS/DB/Redis/Replication.md)
- [TiDB](/docs/CS/DB/TiDB/TiDB.md)

## References

1. [MySQL 9.7 Reference Manual: Replication](https://dev.mysql.com/doc/refman/9.7/en/replication.html)
2. [MySQL 9.7 Reference Manual: Replication Optimization](https://dev.mysql.com/doc/refman/9.7/en/replication-optimization.html)
3. [MySQL 9.7 Reference Manual: Group Replication](https://dev.mysql.com/doc/refman/9.7/en/group-replication.html)
4. [MySQL 9.7 Reference Manual: Semisynchronous Replication](https://dev.mysql.com/doc/refman/9.7/en/replication-semisync.html)
