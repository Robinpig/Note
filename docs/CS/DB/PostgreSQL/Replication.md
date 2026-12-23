## Introduction

复制分两条完全不同的路：**物理流复制**搬 WAL 字节，备库是一个只读的整库镜像；**逻辑复制**先把 WAL 解码成"行级变更"，再按表发到订阅端。前者决定"能不能顶上"，后者决定"能不能挑表、跨版本、双向"。

本篇重点放在逻辑复制那条链路上，因为它有三个只有实测才说得清的环节：**大事务在内存里怎么被挤出**（流式还是落盘）、**两阶段事务何时才可见**、**槽失效之后状态是什么样**。物理复制只保留配置要点，切主细节见 [HA](/docs/CS/DB/PostgreSQL/HA.md)。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（`REL_18_STABLE`，实测镜像 18.6） |
| 实测环境 | 两个容器同网络：`pgpub`（`wal_level=logical`、`logical_decoding_work_mem=64kB`、`max_prepared_transactions=10`）与 `pgsub`；容器与网络已删 |
| 核实日期 | 2026-12-22 |

## Physical Streaming Replication

主库的 walsender 把 WAL 推给备库的 walreceiver，备库持续 apply 并保持 `hot_standby` 可读：

```ini
# standby postgresql.conf
primary_conninfo = 'host=primary port=5432 user=repl'
primary_slot_name = 'standby1'
hot_standby = on
```

```bash
# 基础备份：-R 自动生成 standby.signal 与 primary_conninfo，-Xs 走流式
pg_basebackup -h primary -D /var/lib/pgsql/data -U repl -P -Xs -R
```

五个 LSN 的语义决定了"复制到底到了哪一步"：

| 列（`pg_stat_replication`） | 含义 | 对应的 `synchronous_commit` |
| :--- | :--- | :--- |
| `write_lsn` | 备库已写入内核缓冲 | `remote_write` |
| `flush_lsn` | 备库已 fsync 落盘 | `on`（默认） |
| `replay_lsn` | 备库已 apply 到数据页 | 无（同步复制不等这个） |
| `apply_lsn` | 备库已 apply 且反馈"可读一致" | `remote_apply` |

`synchronous_standby_names` 决定等几个备：`FIRST n` 是"名单里前 n 个"，`ANY n` 才是 quorum。`FIRST 1 (s1)` 在 s1 挂掉时会**让主库写入挂死**，这个差异与实测（`remote_apply` 挂 188 秒、`remote_write` 0.13 秒）都在 [HA](/docs/CS/DB/PostgreSQL/HA.md)。

<div style="text-align: center;">

![四个进度与四档等待](./img/replication-lsn-ladder.svg)

</div>

<p style="text-align: center;">图 1. 四个进度与四档等待：同一份 WAL 在备库上依次经过 write、flush、replay、apply，同步提交按 synchronous_commit 决定停在哪一格等；等得越深，主库写入越容易被远端抖动放大。</p>

## Logical Decoding Pipeline

```text
WAL 段 → XLogReadRecord → 各 RMGR 的 decode 回调 → ReorderBuffer（按 xid/LSN 重排）
        → 输出插件（pgoutput）→ walsender → apply worker → 订阅端执行
```

三个角色容易混：

| 角色 | 在哪 | 干什么 |
| :--- | :--- | :--- |
| walsender（逻辑） | 发布端 | 读 WAL、驱动解码、把变更按协议发出 |
| apply worker | 订阅端 | 接收变更、在一个事务里执行、定期回报 LSN |
| tablesync worker | 订阅端 | 只负责**初始同步**某一张表（`copy_data`） |

初始同步的状态落在 `pg_subscription_rel.srsubstate`，实测订阅建好后为 `r`（ready）。取值含义：`i`（init，等待同步）→ `d`（data copy，正在拷）→ `f`（finished，拷完等 apply 追上）→ `s`（sync done）→ `r`（ready，正式由 apply worker 接管）。

配置前提（发布端）：

```ini
wal_level = logical          # 必须是 logical，replica 不够
max_replication_slots = 10   # 每个订阅占一个槽
max_wal_senders = 10
```

订阅端只是普通库，但**表结构要自己先建**——逻辑复制不复制 DDL。

## Large Transactions: Streaming or Spill

这是逻辑复制最反直觉的一处。事务未提交前，解码出的变更必须先攒在 `ReorderBuffer` 里（因为可能要回滚）。攒超了 `logical_decoding_work_mem`（**默认 64 MB**）就要"腾地方"，方式有两种：

- **流式（streaming）**：把变更分片提前发给订阅端，订阅端在本地暂存。
- **落盘（spill）**：序列化到 `pg_replslot/<slot>/xid-*.spill` 文件。

选哪种由消费者能力决定（`src/backend/replication/logical/reorderbuffer.c`）：

```c
		/*
		 * Pick the largest non-aborted transaction and evict it from memory
		 * by streaming, if possible.  Otherwise, spill to disk.
		 */
		if (ReorderBufferCanStartStreaming(rb) &&
			(txn = ReorderBufferLargestStreamableTopTXN(rb)) != NULL)
		{
			...
			ReorderBufferStreamTXN(rb, txn);
		}
		else
		{
			/*
			 * Pick the largest transaction (or subtransaction) and evict it
			 * from memory by serializing it to disk.
			 */
			txn = ReorderBufferLargestTXN(rb);
```

而 `ReorderBufferCanStartStreaming()` 还要满足"已到一致点、不是重启续解"等条件，所以**同一份 WAL，不同消费者会走出完全不同的路径**。实测两组（`logical_decoding_work_mem` 都设成 64 kB，单事务约 700 kB 变更）：

| 消费者 | `spill_txns` | `spill_count` | `spill_bytes` | `stream_txns` | `total_bytes` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `pgoutput`（订阅端，支持流式） | 0 | 0 | 0 | **1** | 64 kB |
| `pg_recvlogical` + `test_decoding`（不支持流式） | **1** | **5** | **322 kB** | 0 | 0 |

读法：

- 订阅端**不会落盘**，它在内存到 64 kB 就把事务切片流出去了；`total_bytes` 是流出前的累计量。
- `test_decoding` 走不了流式，只能落盘，`spill_count = 5` 表示这个事务被切成 5 段写到磁盘。
- 所以"大事务会落盘拖慢解码"这句话**只对不支持流式的消费者成立**；`pgoutput` 场景下真正的问题是订阅端积压，不是发布端磁盘。

观测入口就是发布端的 `pg_stat_replication_slots`：

| 列 | 含义 |
| :--- | :--- |
| `spill_txns` / `spill_count` / `spill_bytes` | 落盘的事务数 / 分段数 / 字节数 |
| `stream_txns` / `stream_count` / `stream_bytes` | 流式发送的事务数 / 次数 / 字节数 |
| `total_txns` / `total_bytes` | 解码出的总事务数与总字节数 |

`spill_bytes` 持续增长说明"某个消费者不支持流式，且落后很多"；`stream_bytes` 增长而 `spill` 不动是正常态。

<div style="text-align: center;">

![ReorderBuffer 的两条出路](./img/replication-reorderbuffer.svg)

</div>

<p style="text-align: center;">图 2. ReorderBuffer 的两条出路：攒不下时先问能否流式，能就切片发走、不能才落盘；同一份 WAL 只因消费者不同就走成两条路径。</p>

## Two-Phase Decoding

默认情况下逻辑复制**看不到** `PREPARE TRANSACTION` 的中间态：一个 2PC 事务在 `COMMIT PREPARED` 之前对订阅端完全不存在。要复制 2PC 必须显式开启，且两端都支持 prepared 事务。

前置条件（两侧都要）：

```ini
max_prepared_transactions = 10   # 默认 0，必须先改成非 0 并重启
```

```sql
-- 订阅端，只能在建订阅时指定；建好之后从 off 改 on 需要重建槽
CREATE SUBSCRIPTION sub2 ... WITH (two_phase = true);
```

实测时序（发布端 `BEGIN; INSERT; PREPARE TRANSACTION 'tx1'`）：

```text
-- PREPARE 之后
pg_prepared_xacts: 1 row (gid = tx1)      -- 发布端能看到"已准备"
订阅端 t2: count = 0                       -- 订阅端完全看不到

-- COMMIT PREPARED 'tx1' 之后
订阅端 t2: 1 row (id=1, 'prepared')        -- 数据出现
订阅端 pg_prepared_xacts: 0                -- 订阅端不残留 prepared 事务
```

状态在 `pg_subscription.subtwophasestate`：

| 值 | 含义 | 何时出现 |
| :--- | :--- | :--- |
| `d` | disabled | 建订阅时没开 `two_phase`（实测默认订阅就是 `d`） |
| `p` | pending | 刚开启，等所有表同步完成 |
| `e` | enabled | 两张表都 ready，2PC 解码已生效（实测 `two_phase=true` 的订阅为 `e`） |

解码侧的处理在 `ReorderBufferPrepare()`：收到 PREPARE 记录时把变更"发出去但不清空"，真正的清理留到 COMMIT/ROLLBACK PREPARED：

```c
		/*
		 * This is a PREPARED transaction, part of a two-phase commit. The
		 * full cleanup will happen as part of the COMMIT PREPAREDs, so now
		 * just truncate txn by removing changes and tuplecids.
		 */
		ReorderBufferTruncateTXN(rb, txn, true);
```

订阅端对应的语义：**先在本地 `PREPARE TRANSACTION`，收到 COMMIT PREPARED 才提交**。所以开了 `two_phase` 之后，订阅端也会出现 `pg_prepared_xacts` 里的长期条目——如果发布端的 prepared 事务一直不结束，订阅端会一直挂着它，并挡住 vacuum。

## Slots: Status, Invalidation, Failover

复制槽是"消费进度"的持久化记录，代价是**它会钉住 WAL**。`wal_status` 三态（实测）：

| `wal_status` | 含义 | 处置 |
| :--- | :--- | :--- |
| `reserved` | 需要的 WAL 还在，且在 `max_slot_wal_keep_size` 之内 | 正常 |
| `unreserved` | 已超过上限，WAL 还侥幸没被删 | 立刻告警，随时会失效 |
| `lost` | 需要的 WAL 已被删，槽**永久失效** | 只能重建订阅 + 重新全量同步 |

从 `unreserved` 掉到 `lost` 需要一次 checkpoint 真的把旧段删掉。实测（`max_slot_wal_keep_size = 64MB`，一个不消费的逻辑槽）：

```text
 slot_name  | active | wal_status | invalidation_reason | retain
------------+--------+------------+---------------------+---------
 spill_slot | f      | lost       | wal_removed         | 102 MB
 sub        | t      | reserved   |                     | 176 bytes
```

`invalidation_reason` 是 PG 17 新增的列，取值有 `wal_removed`（缺 WAL）、`too_many_conflicts`（`hot_standby_feedback` 不够导致的备库查询冲突）、`rows_removed`（缺行）。**它比 `wal_status` 更有用**：`lost` 只说"坏了"，`invalidation_reason` 说"为什么坏"。

另一个容易踩的细节：**物理槽刚建、还没被使用时 `restart_lsn` 是 NULL，因此不保留任何 WAL**（实测 `no_restart_lsn = t`、`wal_status` 为空）。所以"我建了槽怎么没起到保护作用"——槽要等第一次被 walreceiver 连上才真正开始钉 WAL。

### Failover Slots

从 PG 17 起，逻辑槽可以在物理备库上"镜像"一份，切主之后订阅不用重建。实现在 `src/backend/replication/logical/slotsync.c`：

```text
 * This file contains the code for slot synchronization on a physical standby
 * to fetch logical failover slots information from the primary server, create
 * the slots on the standby and synchronize them periodically.
 *
 * Slot synchronization can be performed either automatically by enabling slot
 * sync worker or manually by calling SQL function pg_sync_replication_slots().
```

要让它工作，条件缺一不可：

| 条件 | 位置 | 说明 |
| :--- | :--- | :--- |
| 槽带 `failover = true` | 发布端 | `CREATE SUBSCRIPTION ... WITH (failover = true)` 或 `ALTER SUBSCRIPTION` |
| 备库是**同步**备 | 备库 | `sync_replication_slots = on` 只在同步备上生效 |
| `hot_standby_feedback = on` | 备库 | 否则备库查询冲突会让槽以 `too_many_conflicts` 失效 |
| `primary_slot_name` 或 `primary_conninfo` 带 `dbname` | 备库 | 同步 worker 需要一个已命名的物理槽作上游 |
| `max_replication_slots` 够用 | 两端 | 备库要额外容纳镜像槽 |

同步过来的槽在 `pg_replication_slots` 里 `synced = true`。注意 `slotsync.c` 注释里那段陷阱：如果备库上缺对应 WAL（`restart_lsn` 之后的段已回收），镜像槽会先被标成 **`RS_TEMPORARY`**，等备库追上才转为持久——临时槽**不会**在切主后救你，所以"备库刚加进来就切主"这条路是不通的。

## Subscription Conflicts

订阅端 apply 时可能撞上本地已有数据，PG 16 起 `pg_stat_subscription_stats` 按冲突类型分别计数：

| 列 | 触发场景 |
| :--- | :--- |
| `confl_insert_exists` | 插入的键在订阅端已存在（最常见） |
| `confl_update_exists` | 更新后的键与另一行冲突 |
| `confl_update_origin_differs` | 行的 replication origin 不是本次订阅（多订阅写同一张表） |
| `confl_update_missing` | 要更新的行在订阅端不存在 |
| `confl_delete_missing` | 要删除的行不存在 |
| `confl_delete_origin_differs` | 同上，origin 不符 |
| `confl_multiple_unique_conflicts` | 一次插入撞多个唯一约束 |

实测一次冲突插入（订阅端先有一条同主键不同内容的行，发布端再插同主键），然后每 8 秒观察一次：

```text
 subname | apply_error_count | confl_insert_exists
---------+-------------------+---------------------
 sub     |                 4 |                   4
 sub     |                 6 |                   6
 sub     |                 8 |                   8
```

**计数随重试线性增长，不是"几个冲突行"**。apply worker 失败后退出、按 `wal_retrieve_retry_interval` 重启、再撞同一个错误、再记一次。所以看到 `confl_insert_exists = 800` 不代表 800 行冲突，可能只是一行冲突被重试了 800 次——判断"有多少坏数据"必须去订阅端日志里数**不同的键**。

处置顺序：

1. 停订阅（`ALTER SUBSCRIPTION ... DISABLE`），避免继续重试堆积。
2. 按冲突类型修数据：`insert_exists` 一般是"两端都写过同一主键"，要么删订阅端本地行，要么用 `ALTER SUBSCRIPTION ... SKIP (lsn = ...)` 跳过该事务（PG 15+）。
3. 修完 `ENABLE`，检查 `pg_stat_subscription_stats` 是否还在涨。

## Limitations

> [!NOTE]
>
> 逻辑复制的边界（决定它能不能替代物理复制）：
> - **只复制表**，DDL 不复制；加列/改类型要在两端手动执行，且新增列默认不参与复制（需 `ALTER PUBLICATION ... ADD TABLE` 或重建发布）。
> - **序列不复制**，订阅端 `nextval` 不会推进；切换前必须手工对齐。
> - **需要复制标识**：主键或 `REPLICA IDENTITY`（`FULL` 代价是全行比对，`USING INDEX` 是折中）。
> - **大对象（`lo`）不复制**。
> - **`TRUNCATE` 会复制**（PG 11+），但需要表在 publication 里。
> - **唯一约束只在"复制标识列"上被强制**，其他唯一索引的冲突会以 apply 错误形式暴露。
> - **不在同一实例内自复制**（同一个库订阅自己会死锁）。

## Choosing Physical or Logical

| 维度 | 物理流复制 | 逻辑复制 |
| :--- | :--- | :--- |
| 粒度 | 整个实例 | 表级 |
| 版本 | 必须同大版本 | 可跨版本（升级主力） |
| DDL | 自动跟随 | 手动 |
| 只读备库 | 是（`hot_standby`） | 可读写（订阅端可写其他表） |
| 切换成本 | 低（promote 即用） | 中（要对齐序列、清理冲突） |
| 开销 | 低（字节级搬运） | 高（解码 + 逐行 apply） |

一句话选择：**要为"顶上"选物理，要为"挑表/跨版本/双写"选逻辑**。

## Cascading and External Tools

- 级联复制：standby 可以作为上游继续往下游推，减轻主库 walsender 压力；逻辑复制也支持级联（订阅端再发布）。
- `pglogical`：第三方扩展，提供多主、DDL 复制、冲突解决等增强，但版本跟进比核心慢，PG 大版本升级时经常是阻塞项。

## Common Pitfalls

1. **以为大事务一定落盘**：`pgoutput` + 支持流式的订阅端走的是流式，落盘只发生在不支持流式的消费者身上。
2. **用 `spill_bytes` 判断"解码慢"**：它只反映落盘量；订阅端积压要看 `pg_stat_subscription.received_lsn` 与 `latest_end_lsn` 的差。
3. **开了 `two_phase` 却把 `max_prepared_transactions` 留在 0**：订阅建不起来，或建起来也进不了 `e` 状态。
4. **以为建了槽就安全**：物理槽未被使用时 `restart_lsn` 是 NULL，一点 WAL 都不保留。
5. **只看 `wal_status` 不看 `invalidation_reason`**：`lost` 不告诉你是缺 WAL 还是备库冲突。
6. **把 `confl_*` 当"坏行数"**：它是重试次数累加，一行冲突能刷出几百。
7. **failover slot 建完就切主**：备库上的镜像槽可能还是 `RS_TEMPORARY`，切过去等于没有。
8. **逻辑复制当备份用**：它不复制 DDL、序列、大对象，恢复不出一个完整库。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [WAL](/docs/CS/DB/PostgreSQL/WAL.md)
- [HA](/docs/CS/DB/PostgreSQL/HA.md)
- [Backup](/docs/CS/DB/PostgreSQL/Backup.md)
- [Upgrade](/docs/CS/DB/PostgreSQL/Upgrade.md)
- [MySQL replica](/docs/CS/DB/MySQL/replica.md)

## References

1. [PostgreSQL 官方文档: Logical Replication](https://www.postgresql.org/docs/18/logical-replication.html)
2. [PostgreSQL 官方文档: Logical Decoding](https://www.postgresql.org/docs/18/logicaldecoding.html)
3. [PostgreSQL 官方文档: Failover Slots](https://www.postgresql.org/docs/18/logical-replication-failover.html)
4. [源码: `src/backend/replication/logical/reorderbuffer.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/replication/logical/reorderbuffer.c)
5. [源码: `src/backend/replication/logical/slotsync.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/replication/logical/slotsync.c)
6. [PostgreSQL 官方文档: pg_stat_subscription_stats](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-SUBSCRIPTION-STATS)
