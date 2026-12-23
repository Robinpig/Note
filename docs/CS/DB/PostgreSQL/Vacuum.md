## Introduction

PG 的 MVCC 把 DELETE 和 UPDATE 都变成"给旧行打个标记、新行另写一份"，于是**没有任何一条路径会主动把旧行还回去**——回收只能靠 VACUUM。这让 VACUUM 不是"性能优化"，而是与 WAL 同级的正确性组件：它同时负责**回收空间**、**推进 `relfrozenxid` 防 XID 回绕**、**给规划器喂表级统计**。

本文按"谁能被回收 → 分几趟回收 → 空间去哪了 → 什么时候没人回收 → 怎么量化"展开，重点在两处容易被讲错的地方：VACUUM 只把空间还给 FSM 而不是操作系统，以及"冻结"并不是把 `t_xmin` 改写成 2。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（实测镜像 18.6） |
| 测试数据 | 150 万行 / 451 MB 堆 + 4 个索引（`big`）、30 万行小表（`mid`，用于 WAL 归因）、`x` 表（用于烧 XID） |
| 临时改动 | `autovacuum_freeze_max_age = 100000`（为在几十秒内看到 anti-wraparound）、`autovacuum_naptime = 1s`、`log_autovacuum_min_duration = 0` |
| `autovacuum_vacuum_threshold` / `_scale_factor` | 50 / 0.2 |
| `autovacuum_freeze_max_age` | 2 亿 |
| `vacuum_freeze_min_age` / `vacuum_failsafe_age` | 5000 万 / 16 亿 |
| 核实日期 | 2026-12-22 |

## Two Schools, Two Costs

| 流派 | 实现 | 代表 |
| :--- | :--- | :--- |
| Undo 派 | 数据页原地修改，旧版本存到专用 Undo 区 | Oracle / SQL Server / MySQL / DB2 |
| Append-only 派 | 行永不原地改写；UPDATE = 新行 + 旧行打 `xmax` | PostgreSQL / CockroachDB / YugabyteDB |

Append-only 换来两件事：回滚不需要 Undo、崩溃恢复只依赖 WAL；代价也正好两条：

1. **空间单调增长**：只要表里有"被更新过的热行"，文件就只会变大，直到有人把死行回收掉。
2. **XID 是 32 位**：约 42 亿个事务之后回绕。老行的 `xmin` 如果还在正常区间，回绕后就会被误判成"来自未来"，数据直接消失。唯一解法是把老行的 `xmin` 冻掉。

> [!NOTE]
>
> PG 的崩溃恢复与前映像无关，完全依赖 WAL；Undo 派用 Undo 同时承担 MVCC、回滚和崩溃恢复。这是两大流派最根本的差异，也解释了为什么 PG 必须有一个"专职回收者"。

## Who Can Be Collected: OldestXmin

VACUUM 判死用的不是"现在"，而是**全局最老的那个还活着的快照**（`GetOldestNonRemovableTransactionId`）。一行只有在"所有可能还在读它的事务都已经结束"之后才算死。

`HeapTupleSatisfiesVacuum` 的判定可以压成两句：`xmax` 已提交且早于 `OldestXmin` → `HEAPTUPLE_DEAD`（可回收）；`xmax` 已提交但晚于 `OldestXmin` → `HEAPTUPLE_RECENTLY_DEAD`（留着，下轮再说）。

`OldestXmin` 会被四类东西钉住：

| 钉子 | 观测位置 |
| :--- | :--- |
| 长事务 / 长查询 | `pg_stat_activity.backend_xmin` |
| 两阶段提交 | `pg_prepared_xacts` |
| 逻辑复制槽 | `pg_replication_slots.xmin` / `catalog_xmin` |
| 备库反馈 | `pg_stat_replication.backend_xmin` |

### One Idle Transaction Holds Collection Back

会话 A 开事务取一次快照后 `pg_sleep`，会话 B 删 1000 行再 VACUUM：

```
pg_stat_activity: backend_xmin = 772
VACUUM VERBOSE bv2:
  tuples: 0 removed, 500000 remain, 1000 are dead but not yet removable
  removable cutoff: 772, which was 1 XIDs old when operation ended
  index scan needed: 6250 pages from table (39.21% of total) had 137500 dead item identifiers removed
```

三点值得注意：

- `removable cutoff: 772` 精确等于会话 A 的 `backend_xmin`——VACUUM 不是"没看见死行"，而是"看见了但没资格动"。
- **VACUUM 并非白跑**：堆上的 1000 行留着，但索引里 137500 个失效的 item pointer 照样被清掉了。索引膨胀和表膨胀是两条独立的线。
- 会话 A 提交后再跑一次：`tuples: 1000 removed`。

排查"为什么 VACUUM 清不动"，就按上表把四类钉子逐个排除，而不是盲目调 `autovacuum_vacuum_scale_factor`。

## Three Passes: Prune, Index Cleanup, Vacuum Heap

`VACUUM` 对一张表的处理分三趟，`pg_stat_progress_vacuum.phase` 把它们暴露出来（实测 3M 行、`heap_blks_total=37038` 的表）：

| 阶段 | 干什么 | 对应函数 |
| :--- | :--- | :--- |
| `scanning heap` | 逐页 `heap_page_prune`，剪掉 HOT 链中间版本，把可回收行标记成 `LP_DEAD` 并收集 item id | `lazy_scan_prune` |
| `vacuuming indexes` | 按收集到的 item id 删索引项（`ambulkdelete`） | `lazy_vacuum_index` |
| `vacuuming heap` | 把 `LP_DEAD` 改成 `LP_UNUSED`，更新 FSM | `lazy_vacuum_heap_rel` |
| `cleaning up indexes` | 二轮清理（首轮后又有新死项时） | `lazy_cleanup_index` |
| `truncating heap` | 尝试砍掉表尾的连续空页 | `lazy_truncate_heap` |

采样到的实际序列是 `scanning heap`（`heap_blks_scanned` 124 → 517 → 959 …）→ `vacuuming indexes` → `vacuuming heap`（此时 `index_vacuum_count=1`）。

这个顺序解释了一个常见疑问："为什么 VACUUM 期间表还在涨？"——因为第一趟只打标记（不释放空间），真正的空间释放发生在第三趟，而表尾截断还可能被推迟。

## Where the Space Goes: FSM Reuse and Tail Truncation

这是 VACUUM 最容易被误解的一点。**VACUUM 把空间还给 FSM（供后续 INSERT/UPDATE 复用），只有"表尾连续空页"才还给操作系统。**

三组实测（同一个容器，`pg_relation_size`）：

| 场景 | 操作 | 表大小 |
| :--- | :--- | :--- |
| UPDATE 半张表（`fillfactor=100`） | 50 万行表更新 25 万行 | 67 MB → **101 MB** |
| 同上之后 VACUUM | `VACUUM bv` | **101 MB**（不变，`n_dead_tup` 归零、`free_percent=33.61%`） |
| 再插 25 万行 | `INSERT` | **101 MB**（不变，全进 FSM 的空洞） |
| 删中间 5 万行 + VACUUM | `DELETE id BETWEEN 300001 AND 350000` | **101 MB**（`pages: 0 removed, 12932 remain`） |
| 删尾部 5 万行 + VACUUM | 27 MB 的表删最后 5 万行 | 27 MB → **20 MB**（`pages: 862 removed, 2587 remain`） |

结论很硬：死行腾出的空间只是"变成可复用"，文件长度由**物理上最后一个非空页**决定。中间的空洞再大，表也不会缩。

### Why Tail Truncation Is Conservative

`lazy_truncate_heap` 要用 `AccessExclusiveLock` 才能截断，但它不强求——拿不到就放弃：

```c
		lock_waiter_detected = false;
		lock_retry = 0;
		while (true)
		{
			if (ConditionalLockRelation(vacrel->rel, AccessExclusiveLock))
				break;
```

超时（`VACUUM_TRUNCATE_LOCK_TIMEOUT`）还没拿到就退出，并在注释里说明理由：不想阻塞别的 backend，也不想在已持低级别锁的情况下引入死锁。截断前还会重新量一次表长，若 VACUUM 期间表又长了（说明新页里可能有不可删的行），直接放弃。

所以"VACUUM 跑了但空间没还"通常不是 bug，而是这三个条件之一没满足：尾部不是连续空页、截断锁没拿到、表在扫描期间又长了。

> [!WARNING]
>
> 中间空洞只能靠 `VACUUM FULL`、`CLUSTER` 或 `pg_repack` 重写表来消除。`VACUUM FULL` 会持有 `AccessExclusiveLock` 并重写整表（实测 354 MB → 118 MB，`relfilenode` 从 16430 变成 16436，阶段是 `seq scanning heap` → `rebuilding index`），期间读写全阻塞、磁盘峰值接近"旧表 + 新表"两份。大表上应改用 `pg_repack`（短锁 + 触发器/逻辑同步）。

## HOT: Skipping the Index on Update

默认 `fillfactor=100` 时页是满的，UPDATE 的新版本放不进同一页，只能写到新页并给**每个索引**插一条新项——一次 UPDATE 的索引成本 = 索引个数。HOT（Heap-Only Tuples）用"页内留白"换来"索引不动"：

- 条件：新版本能放进**同一页**，且 UPDATE **没有修改任何被索引的列**（含表达式索引引用的列）。
- 标记：旧行 `t_infomask2` 置 `HEAP_HOT_UPDATED`、新行置 `HEAP_ONLY_TUPLE`，`t_ctid` 把同页版本串成链。
- 后续同页更新继续挂链；链上中间版本要等 prune 才能回收，这就是 VACUUM 第一趟干的事。

实测对照（都是 50 万行、`UPDATE` 非索引列）：

| `fillfactor` | 更新行数 | 堆 | 主键索引 | `n_tup_hot_upd` |
| :--- | ---: | :--- | :--- | ---: |
| 100（默认） | 25 万 | 67 → 101 MB | — | **0**（0%） |
| 100（默认） | 50 万（全表） | 67 → 135 MB（2 倍） | 11 → 21 MB（近 2 倍） | 0 |
| 70 | 25 万 | 125 MB | 16 MB | **112500 / 250000（45%）** |

`fillfactor=100` 下 HOT 比例是 0，不是统计没刷新——页满就是放不下，于是每次 UPDATE 都要给主键索引追加一条新项，索引随更新次数线性膨胀（11 → 21 MB），VACUUM 之后也**不会缩**（只把失效项标成可复用）。留白换来的是索引不膨胀，代价是表本身更占页（125 MB vs 101 MB），以及读一行要 follow HOT 链。

> [!NOTE]
>
> HOT 链过长会放大读成本（每次链式遍历直到找到可见版本）。链只在 prune 时才会被压平，所以"更新极频繁的热行 + 从不 VACUUM"是典型的读放大来源。

## Autovacuum: Who Decides, Who Runs

`autovacuum launcher` 每 `autovacuum_naptime`（默认 60s）醒来一次，决定"该做"然后把活派给 worker（每库一个）。`do_autovacuum` 扫描 `pg_class` 收集候选表，按"死行数 / 冻结紧迫度"排序后逐个处理。

触发条件（任一）：

- 死行数 > `autovacuum_vacuum_threshold + autovacuum_vacuum_scale_factor × n_live_tup`
- `age(relfrozenxid) > autovacuum_freeze_max_age`（2 亿）→ 强制 anti-wraparound VACUUM，优先级最高

公式本身是问题所在：**阈值随表行数线性增长**。实测（默认 50 + 0.2 × live）：

| 表 | `n_live_tup` | `n_dead_tup` | 触发线 |
| :--- | ---: | ---: | ---: |
| 150k 行 | 150000 | 0 | 30050 |
| 500k 行 | 499000 | 1000 | 99850 |
| 1000 万行 | 10000000 | — | **200 万** |

也就是说一张 1000 万行的表要攒到 200 万死行才会被 autovacuum 看上，此时表已经膨胀了 20%。这正是"大表必须按表覆盖参数"的原因：

```sql
ALTER TABLE orders SET (autovacuum_vacuum_scale_factor = 0.01,
                        autovacuum_vacuum_threshold  = 5000,
                        autovacuum_vacuum_cost_delay = 0);
```

限速旋钮在另一侧：`autovacuum_vacuum_cost_delay=2ms` + `vacuum_cost_limit=200` 是默认节流，防止 VACUUM 把 IO 打满；SSD 上常直接调到 0 或很小。`autovacuum_vacuum_insert_threshold`（PG 13+）补上了"只插不改"的表也要及时 ANALYZE 的问题。

## Freeze Sets Bits, Not xmin = 2

老文档常说"把 `t_xmin` 改写为 `FrozenTransactionId`（2）"。现在的实现**不改写 xmin 值**，而是把 tuple 的 infomask 置成 frozen：

```c
	if (freeze_xmin)
	{
		Assert(!xmin_already_frozen);

		frz->t_infomask |= HEAP_XMIN_FROZEN;
	}
```

`HEAP_XMIN_FROZEN` 就是 `HEAP_XMIN_COMMITTED | HEAP_XMIN_INVALID` 两个位同时置上——语义是"这个 xmin 不需要再看"，而不是"它是 2"。页级还有一层优化：一页里所有 tuple 都可冻结时，该页被标成 all-frozen，`relfrozenxid` 一次推进，不必逐行处理。

三个 cutoff 的关系（`vacuum_get_cutoffs`）：

```c
	if (freeze_min_age < 0)
		freeze_min_age = vacuum_freeze_min_age;
	freeze_min_age = Min(freeze_min_age, autovacuum_freeze_max_age / 2);
	Assert(freeze_min_age >= 0);

	/* Compute FreezeLimit, being careful to generate a normal XID */
	cutoffs->FreezeLimit = nextXID - freeze_min_age;
	if (!TransactionIdIsNormal(cutoffs->FreezeLimit))
		cutoffs->FreezeLimit = FirstNormalTransactionId;
	/* FreezeLimit must always be <= OldestXmin */
	if (TransactionIdPrecedes(cutoffs->OldestXmin, cutoffs->FreezeLimit))
		cutoffs->FreezeLimit = cutoffs->OldestXmin;
```

读法：`FreezeLimit = nextXID - vacuum_freeze_min_age`，再被两道闸门夹住——不能超过 `OldestXmin`（否则会冻掉还有人看得见的行），且 `freeze_min_age` 不超过 `autovacuum_freeze_max_age / 2`（否则防回绕的 autovacuum 会来得太频繁）。

| 参数 | 默认 | 作用 |
| :--- | ---: | :--- |
| `vacuum_freeze_min_age` | 5000 万 | 多老的行才值得冻（越大越省 CPU，WAL 越少） |
| `vacuum_freeze_table_age` | 1.5 亿 | 超过就做全表 freeze 扫描（而非只扫脏页） |
| `autovacuum_freeze_max_age` | 2 亿 | 超过就强制 anti-wraparound autovacuum |
| `vacuum_failsafe_age` | 16 亿 | 超过就进 failsafe：跳过索引清理全速跑完，只求别回绕 |

实测 `VACUUM (FREEZE)` 前后的 `age(relfrozenxid)`：14 → 0，输出里的 `new relfrozenxid: 773, which is 14 XIDs ahead of previous value`。

监控口径：

```sql
SELECT relname, age(relfrozenxid) AS xid_age, age(relminmxid) AS mxid_age
FROM pg_class WHERE relkind = 'r' ORDER BY xid_age DESC LIMIT 10;
```

> [!WARNING]
>
> `age(relminmxid)` 对"从未使用过多事务"的表返回 `2147483647`——那是 `InvalidMultiXactId` 的 age，不是告警。只看 `xid_age` 不看这个数，是排查时常见的假阳性。

回绕的临界值：XID 上限 `2^31-1 ≈ 21.5 亿`。工程上把 `xid_age` 超过 **10 亿**当告警、**15 亿**当故障处理，因为此时只剩一次全表 freeze 的余量。VACUUM 自己会打 WARNING：`cutoff for removing and freezing tuples is far in the past`，hint 里点名了"长事务、prepared transaction、陈旧的复制槽"。

## Four Limits, One of Them Fatal

"XID 上限 21.5 亿"只是空间大小，真正决定行为的是**四个相对 `oldest datfrozenxid` 算出来的阈值**，`SetTransactionIdLimit()` 一次算好放进共享内存：

```c
	xidWrapLimit = oldest_datfrozenxid + (MaxTransactionId >> 1);
	if (xidWrapLimit < FirstNormalTransactionId)
		xidWrapLimit += FirstNormalTransactionId;
	...
	xidStopLimit = xidWrapLimit - 3000000;
	...
	xidWarnLimit = xidWrapLimit - 40000000;
	...
	xidVacLimit = oldest_datfrozenxid + autovacuum_freeze_max_age;
```

| 阈值 | 相对 `oldest datfrozenxid` | 达到后发生什么 |
| :--- | :--- | :--- |
| `xidVacLimit` | + `autovacuum_freeze_max_age`（默认 2 亿） | 拉起 anti-wraparound autovacuum（每 64K 事务补发一次启动信号） |
| `xidWarnLimit` | + 2,107,483,647（`2^31-1` − 4,000 万） | WARNING：`database "..." must be vacuumed within N transactions` |
| `xidStopLimit` | + 2,147,483,647 − **300 万** | **ERROR 拒绝分配新 XID**，实例只能读、不能写 |
| `xidWrapLimit` | + 2,147,483,647 | 数据损坏（正常情况下永远到不了） |

所以"只剩 100 万个 XID"是民间说法：**停机点在剩 300 万**，警告点在剩 4,000 万。这段余量是留给 DBA 用单用户模式抢救的：

```c
						 errmsg("database is not accepting commands that assign new transaction IDs to avoid wraparound data loss in database \"%s\"",
								oldest_datname),
						 errhint("Execute a database-wide VACUUM in that database.\n"
								 "You might also need to commit or roll back old prepared transactions, or drop stale replication slots.")));
```

**实测这条链路真的会被走通**。把 `autovacuum_freeze_max_age` 调到 10 万、`autovacuum_naptime` 调到 1 秒，然后以 `synchronous_commit = off` 连发 12 万条独立 `INSERT`（3.4 秒烧掉 12 万个 XID），同时每 0.3 秒采一次库级 age：

```text
07.238 age=54957
07.649 age=74180
08.067 age=94293
08.450 age=59025   ← 上一轮 aggressive vacuum 把 datfrozenxid 推进了
08.862 age=79496
09.283 age=100825  ← 越过 10 万阈值
09.710 age=67554   ← 又被推回去
10.556 age=68245
...
```

锯齿形就是"涨到阈值 → 触发 → 被冻 → 回落"的循环，日志同时吐出原句：

```text
LOG:  automatic aggressive vacuum to prevent wraparound of table "postgres.public.x": index scans: 0
```

两个判读要点：

- **`age` 是"最老的那个库"，不是当前库**。多租户实例上某个不写的老库会把全局 `datfrozenxid` 钉住，让所有库一起报警——排查时必须按 `pg_database` 排序找那个最老的库。
- **`index scans: 0` 不代表没干活**，只代表这轮没有需要清理索引死条目的索引。

## Multixact Runs a Second Countdown

行锁也会消耗编号：`FOR SHARE` 并发时 `xmax` 里存的是 MultiXactId（见 [Lock](/docs/CS/DB/PostgreSQL/Lock.md)），它有自己的 32 位空间与自己的冻结阈值 `autovacuum_multixact_freeze_max_age`（默认 4 亿），`relminmxid` 与 `datminmxid` 分开推进。

实测：两个会话对同一行各取 `FOR SHARE`，`relminmxid` 立刻变成 1；放掉锁再 `VACUUM`，它推进到 2 而不是 0——**VACUUM 只会把 `relminmxid` 抬到"仍被引用的最老 MultiXact"，不会重置**。

这也解释了前面那条假阳性：`age(relminmxid)` 对从未用过多事务的表返回 `2147483647`，因为 0 号（`InvalidMultiXactId`）的 age 就是饱和值。判断要不要动手，看的是 `age(datminmxid)` 与 4 亿的距离，而不是这个数。

<div style="text-align: center;">

![XID 倒计时](./img/vacuum-xid-countdown.svg)

</div>

<p style="text-align: center;">图 1. XID 倒计时：四个刻度都相对最老那个库的 datfrozenxid 计算，2 亿拉起 anti-wraparound、剩 4,000 万告警、剩 300 万才拒绝分配新 XID；MultiXact 是居中那条独立的第二条尺子。</p>

## What VACUUM Costs in WAL

普通 `VACUUM` 不重写表，但**照样写大量 WAL**。用 `pg_waldump --stats=rmgr` 把一次 `VACUUM`（30 万行小表，UPDATE 后约 80 MB 物理）期间的 WAL 按资源管理器拆开：

```text
Type      N          Record size    FPI size       Combined size
XLOG      9563       468587         77800256       78268843 ( 95.4%)
Heap2    15331      1931898              8192       1940090 (  2.4%)
Btree      709        56096           1792796       1848892 (  2.3%)
Total    25604      2456631 [2.99%]  79601244 [97.01%]  82057875
```

**97% 是页镜像**：`XLOG` 那一栏 9,563 条记录带出 77.8 MB 的 `FPI`，而真正描述"删了哪些元组"的 `Heap2` 记录只有 1.9 MB。原因是 prune 每改一页就附一张 8 KB 的整页镜像——所以 VACUUM 的 WAL 量约等于"它扫过的页数 × 8 KB"，与它删了多少行几乎无关。

这条推论有两个反直觉结果，都在同一张表（451 MB 堆）上实测：

| 操作 | 耗时 | 写出的 WAL | 表大小变化 |
| :--- | ---: | ---: | :--- |
| `VACUUM`（更新后立刻跑） | 5.1 s | **527 MB** | 不变 |
| `VACUUM`（中间先 `CHECKPOINT`） | 5.1 s | **549 MB** | 不变 |
| `VACUUM FULL` | 5.1 s | **275 MB** | 654 → 268 MB |

- **`CHECKPOINT` 不能"省掉"这些页镜像**：先 checkpoint 再 vacuum，量没降（549 MB）。这些 FPI 不是"检查点后首次修改"那种，而是 prune 记录本身就带着整页。
- **`VACUUM FULL` 的 WAL 反而更少**：它只写新表的页（约 1× 目标大小），而普通 `VACUUM` 要给所有被 prune 的旧页各写一张镜像。所以"FULL 更费 WAL"只在体积翻倍的场景成立——真正贵的是它的 `AccessExclusiveLock` 与索引重建。

## Parallel Vacuum Only Parallelizes Index Cleanup

`VACUUM (PARALLEL n)` 的并行只发生在**索引清理**那一段：主堆扫描（prune）和 heap 阶段的 vacuum 永远单进程。`max_parallel_maintenance_workers` 默认 2，所以 `PARALLEL 4` 在 8 核、4 个索引的表上只拉起 3 个 worker：

```text
INFO:  launched 3 parallel vacuum workers for index vacuuming (planned: 3)
```

同一张表、同等积压（各更新 150 万行后立刻清理）两轮对比：

| 方式 | 耗时 | 说明 |
| :--- | ---: | :--- |
| `VACUUM (PARALLEL 0)` | 3,435 ms | 单进程串完 |
| `VACUUM (PARALLEL 4)` | 2,868 ms | 3 worker，**只快 16.5%** |

16.5% 就是"索引清理占总耗时"的上界。想再快只能减少索引数、降低更新量，而不是加大 `PARALLEL`——worker 再多，堆那一段也不会并行。

## Measuring and Fixing Bloat

两条口径必须分清：

| 口径 | 来源 | 性质 |
| :--- | :--- | :--- |
| `pg_stat_user_tables.n_dead_tup` | 累计器 | **估计值**，VACUUM 后归零只是统计被重置 |
| `pgstattuple()` | 逐页扫描 | 精确：`dead_tuple_percent`、`free_percent` |

```sql
-- 粗筛
SELECT relname, n_live_tup, n_dead_tup,
       pg_size_pretty(pg_relation_size(relid)) AS heap
FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 10;

-- 定量
SELECT table_len, tuple_count, dead_tuple_count,
       dead_tuple_percent::numeric(6,2) AS dead_pct,
       free_percent::numeric(6,2)      AS free_pct
FROM pgstattuple('bv');
```

实测输出（UPDATE 25 万行后、VACUUM 之后）：`table_len=105938944`、`tuple_count=500000`、`dead_tuple_count=0`、`free_percent=33.61`。也就是"表没缩，但三分之一是空的"——这既是后续 INSERT 的免费空间，也是下次膨胀的起点。

四种重组的取舍：

| 方案 | 锁 | 峰值空间 | `relfilenode` | 适用 |
| :--- | :--- | :--- | :--- | :--- |
| `VACUUM` | `ShareUpdateExclusive` | 无额外 | 不变 | 日常回收，不解决中间空洞 |
| `VACUUM FULL` | `AccessExclusive`（表 + 每个索引） | 约 2 倍（新旧共存） | 变 | 小表或可停写窗口 |
| `CLUSTER` | `AccessExclusive` | 约 2 倍 | 变 | 顺便按索引物理排序 |
| `pg_repack` | 短 `AccessExclusive` + 触发器同步 | 约 2 倍 | 变 | 大表在线重组 |

`VACUUM FULL` 实测：354 MB → 118 MB，锁探测到 `AccessExclusiveLock` 落在 `vb` 与 `vb_pkey` 上，`pg_stat_progress_cluster` 显示 `seq scanning heap` ×5 → `rebuilding index` ×2。

## Counterintuitive Points

- VACUUM 之后表大小通常**不变**：空间回的是 FSM，不是文件系统。
- VACUUM 也不一定白跑：堆上的死行被长事务钉住时，索引里的死 item id 仍会被清（实测 137500 个）。
- `fillfactor=100` 时 UPDATE 的 HOT 比例是 **0**，不是"大部分 HOT"——HOT 是留白换来的。
- autovacuum 的触发线随表行数线性上升，越大的表越晚才被清理。
- 冻结不是把 `xmin` 写成 2，而是置 infomask 位 + 页级 all-frozen 标记。
- `age(relminmxid)=2147483647` 是正常值（从未用过多事务），不是告警。
- `n_dead_tup` 归零可能只是统计被重置，判断真实膨胀要 `pgstattuple`。
- **停机点在剩 300 万 XID，不是 100 万**；警告点在剩 4,000 万，两个数都是相对 `oldest datfrozenxid` 算的。
- **普通 `VACUUM` 也会写出接近整表大小的 WAL**，且 97% 是页镜像；先 `CHECKPOINT` 并不能省掉它。
- **`VACUUM FULL` 的 WAL 可以比普通 `VACUUM` 少**（275 MB vs 527 MB，同一张表），贵的是锁。
- **并行 VACUUM 的收益上限就是索引清理那一段**，实测只有 16.5%，加大 `PARALLEL` 不会更快。
- `relminmxid` 不会归零：`VACUUM` 只把它抬到仍被引用的最老 MultiXact。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [MVCC](/docs/CS/DB/PostgreSQL/MVCC.md)
- [Storage](/docs/CS/DB/PostgreSQL/Storage.md)
- [Transaction](/docs/CS/DB/PostgreSQL/Transaction.md)
- [Index](/docs/CS/DB/PostgreSQL/Index.md)
- [Performance](/docs/CS/DB/PostgreSQL/Performance.md)

## References

1. [PostgreSQL 18 Docs: Routine Vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html)
2. [PostgreSQL 18 Docs: Vacuuming Configuration Parameters](https://www.postgresql.org/docs/18/runtime-config-vacuum.html)
3. [PostgreSQL 18 Docs: VACUUM](https://www.postgresql.org/docs/18/sql-vacuum.html)
4. [PostgreSQL 18 Docs: pgstattuple](https://www.postgresql.org/docs/18/pgstattuple.html)
5. [PostgreSQL 18 Docs: Progress Reporting](https://www.postgresql.org/docs/18/progress-reporting.html)
6. [源码: src/backend/access/heap/vacuumlazy.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/access/heap/vacuumlazy.c)
7. [源码: src/backend/commands/vacuum.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/commands/vacuum.c)
8. [源码: src/backend/access/heap/heapam.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/access/heap/heapam.c)
9. [源码: src/backend/access/transam/varsup.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/access/transam/varsup.c)
