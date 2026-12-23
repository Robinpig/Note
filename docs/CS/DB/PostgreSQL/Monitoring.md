## Introduction

`pg_stat_*` 一族最容易被当成"实时读数"，但它们是**三种完全不同的东西**：`pg_stat_activity` 是每连接一行的实时数组，累计视图是"每 backend 先攒着、提交时才交上去"的账本，进度视图则借了前者的存储。口径不同，读数的时间点就不同——搞不清这一点，采集脚本会拿到"永远不变"或"永远慢一秒"的数字。

本篇只讲**口径**：数字怎么产生、什么时候变、什么时候会骗你。指标清单、`pg_stat_io` 的页/操作两套账、异步 I/O 的账归 [Performance](/docs/CS/DB/PostgreSQL/Performance.md)，本篇不重述。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（实测镜像 `postgres:18`，18.6，aarch64） |
| 实测环境 | Docker 单容器，`shared_buffers = 128MB`、`max_connections = 100`；`shared_preload_libraries = pg_stat_statements`；为测淘汰临时把 `pg_stat_statements.max` 降到 100 |
| 测试数据 | 1,000 行小表（`stat_t` / `vis_t`）、100 万行 / 65 MB 表（`big`，用于并发建索引进度） |
| 核实日期 | 2026-12-23 |

## Three Clocks Behind the Views

| 视图族 | 数据存放 | 谁写 | 你读到的是 |
| :--- | :--- | :--- | :--- |
| `pg_stat_activity`、`pg_stat_progress_*` | 共享内存里的 `PgBackendStatus` 数组，每 backend 一格 | **执行者自己**写自己的格（seqlock 保护） | 采样那一刻的状态，无 flush、无累计 |
| `pg_stat_database`、`pg_stat_user_tables`、`pg_stat_statements` 等累计视图 | 每 backend 私有 pending → 共享内存哈希表 | 执行者先攒，`pgstat_report_stat()` 时上交 | 上一次成功上交之后的账 |
| `pg_stat_wal`、`pg_stat_checkpointer`、`pg_stat_io` | 共享内存里的固定条目（全局一份） | 各自的后台进程/backend | 同上，且没有"按 pid"的维度 |

三层各有各的时间线，所以同一个瞬间读三个视图，数字对不上是正常的。真正要小心的是第一层和第二层的差别：**第一层不存在"过期"，第二层可以过期最多 1 秒（极端情况 60 秒）**。

## Pending, Flushed, Shared

累计统计不是"边执行边加"。一个 backend 先在自己的 pending 区累加，然后在**不在事务中**的时候调用 `pgstat_report_stat()` 上交；这个函数自己带节流：

```c
		if (pending_since > 0 &&
			TimestampDifferenceExceeds(pending_since, now, PGSTAT_MAX_INTERVAL))
		{
			/* don't keep pending updates longer than PGSTAT_MAX_INTERVAL */
			force = true;
		}
		else if (last_flush > 0 &&
				 !TimestampDifferenceExceeds(last_flush, now, PGSTAT_MIN_INTERVAL))
		{
			/* don't flush too frequently */
			if (pending_since == 0)
				pending_since = now;

			return PGSTAT_IDLE_INTERVAL;
		}
```

`PGSTAT_MIN_INTERVAL` 是 1000 毫秒，`PGSTAT_MAX_INTERVAL` 是 60000 毫秒。两个阈值给出两种最坏情况：**每 backend 每秒最多上交一次**，而攒了 60 秒还没交的会被强制交出。测试脚本里想立刻看到变化，用 `pg_stat_force_next_flush()`。

最容易被误解的一条推论是：**别的事务正在改的行，你一点都看不到**。实测一张 `vis_t`（1,000 行，此前整表更新过一次，基线 `n_tup_upd = 1000`），B 会话开事务更新 3 行并停住 4 秒，A 会话每 0.5 秒读一次：

```text
1 n_tup_upd=1000
2 n_tup_upd=1000
...
7 n_tup_upd=1000
after=1003
```

七次采样恒定 1,000，B 提交那一刻才跳到 1,003。原因叠了两层：pending 还没上交，且那个事务本身也没提交。所以"监控显示没写入"和"真的没写入"是两件事——排查写入量时必须以提交后的读数为准，或者干脆去看 WAL 生成量。

## stats_fetch_consistency: Three Readings

读共享内存这一侧还有第二道口径：一个 backend 在一次事务里反复读同一个视图，拿到的是不是同一份快照。`stats_fetch_consistency` 三档，源码里就是一次按档分流：

```c
	/* if we need to build a full snapshot, do so */
	if (pgstat_fetch_consistency == PGSTAT_FETCH_CONSISTENCY_SNAPSHOT)
		pgstat_build_snapshot();

	/* if caching is desired, look up in cache */
	if (pgstat_fetch_consistency > PGSTAT_FETCH_CONSISTENCY_NONE)
	{
		PgStat_SnapshotEntry *entry = NULL;

		entry = pgstat_snapshot_lookup(pgStatLocal.snapshot.stats, key);

		if (entry)
			return entry->data;
```

默认值是 `cache`。实测：会话 A 在一个事务里读 `pg_stat_database.xact_commit`、睡 3 秒、再读一次；期间会话 B 跑 400 个独立事务：

| `stats_fetch_consistency` | 第一次 | 第二次 | 说明 |
| :--- | ---: | ---: | :--- |
| `none` | 24 | **425** | 每次访问都重新拷共享内存 |
| `cache` | 428 | **428** | 事务内第一次读后被缓存 |
| `snapshot` | 832 | **832** | 事务开始时建全量快照，之后只读快照 |

这三行直接决定了采集脚本该怎么写：

- **一个事务里循环采样 → 必须 `none`**。默认 `cache` 下，循环一百次拿到的都是第一份数字，看起来像"负载没变化"。
- **一条 SQL 抓一堆视图 → 保持默认**。`snapshot` 额外的好处是同一次采集里各视图口径一致（都来自同一时刻），代价是要建全量快照、耗内存。
- **长期驻留的采集进程（连接池探针、扩展）要显式设**，因为 GUC 是会话级的，池化之后"上一次设过"不成立。

<div style="text-align: center;">

![三层视图三条时钟](./img/monitoring-three-clocks.svg)

</div>

<p style="text-align: center;">图 1. 三层视图三条时钟：实时数组由 backend 自己写自己那格，累计值先攒在 pending、按每秒一次的节流上交共享内存，全局条目没有 pid 维度；读者还要再叠一层 stats_fetch_consistency 口径。</p>

## What pg_stat_statements Calls a Statement

`pg_stat_statements` 的统计单位不是 SQL 文本，是 **queryid**——解析树经过 jumble 得到的 64 位哈希，所以它可以是负数。文本只是给人看的，入库前已经把常量换成了 `$n`：

| 实际执行 | 归入的同一条 | `calls` |
| :--- | :--- | ---: |
| `SELECT * FROM stat_t WHERE id IN (1,2,3)` 与 `IN (7,8,9)` | `SELECT * FROM stat_t WHERE id IN ($1 /*, ... */)` | 2 |
| `select  *  from stat_t where id = 5` 与 `SELECT * FROM stat_t WHERE id = 6` | `select * from stat_t where id = $1` | 2 |

两件值得注意的事：

- **`IN` 列表被折叠成一个 `$1`**，并用注释 `/*, ... */` 标出"原来这里有多个常量"。所以列表长度不同（`IN (1,2,3)` 与 `IN (1,2,3,4,5)`）也是同一条——不要指望从榜单里看出 `IN` 的规模。
- **大小写与空白不影响归属**，因为 queryid 只看解析树；反过来，**表名/列名不同一定是两条**。榜单的粒度是"语句形状"，不是"字面"。

由此产生一个常用技巧和一个常犯错误。技巧：想知道某个形状的真实参数分布，`query` 列帮不了你，要去 `pg_stat_activity.query` 或日志里看原文。错误：把 `queryid` 当稳定的语句指纹长期存档——它随解析树变化，跨大版本升级（甚至改了 `search_path` 解析出的对象）都可能变。

## Eviction: Usage-Weighted, Batched, Lossy

`pg_stat_statements.max` 默认 5,000，范围 100–10,000。表满之后不是"拒绝新语句"，而是按用量淘汰一批：

```c
	/* Now zap an appropriate fraction of lowest-usage entries */
	nvictims = Max(10, i * USAGE_DEALLOC_PERCENT / 100);
	nvictims = Min(nvictims, i);

	for (i = 0; i < nvictims; i++)
	{
		hash_search(pgss_hash, &entries[i]->key, HASH_REMOVE, NULL);
	}
	...
	/* Increment the number of times entries are deallocated */
	pgss->stats.dealloc += 1;
```

`USAGE_DEALLOC_PERCENT` 是 5，且下限 `Max(10, ...)`：**每轮至少砍 10 条**，同时所有条目的 `usage` 乘 `USAGE_DECREASE_FACTOR`（0.99）衰减，所以"老热点"会慢慢失去保护。注意最后那行——`dealloc` 数的是**轮数**，不是条数，很多面板把它当"被淘汰的语句数"展示，会少一个数量级。

实测把 `max` 降到 100，然后跑 150 条**解析树互不相同**的语句（`WHERE id=1` 后接不同数量的 `AND id>0`）：

```text
 entries | calls        dealloc
---------+------
      93 |    93             6
```

150 条语句 + 3 条监控自身的查询，最终只剩 93 条、`calls` 合计也是 93。账能对上：6 轮 × 每轮 10 条 = 60 条被逐出，93 + 60 = 153。**被逐出条目的 `calls`、耗时、块数一并消失**，所以：

- 榜单回答的是"**当前存活条目**里谁最贵"，不是"历史总量里谁最贵"。
- 实例上如果有大量即席 SQL（BI 工具、ORM 生成的动态条件），`max` 很快被吃满，`total_exec_time` 会系统性偏小——越老的语句越可能被悄悄丢掉。
- 判断要不要调大：看 `pg_stat_statements_info.dealloc` 是否持续增长，以及业务高峰期新增形状的速度。

## Progress Views Read Your Own Backend Entry

`pg_stat_progress_*` 看起来像"另一套统计"，其实是 `pg_stat_activity` 那张表的扩展：执行的 backend 把阶段与进度写进**自己那一格**，读的人去拷。

```c
void
pgstat_progress_update_param(int index, int64 val)
{
	volatile PgBackendStatus *beentry = MyBEEntry;

	Assert(index >= 0 && index < PGSTAT_NUM_PROGRESS_PARAM);

	if (!beentry || !pgstat_track_activities)
		return;

	PGSTAT_BEGIN_WRITE_ACTIVITY(beentry);
	beentry->st_progress_param[index] = val;
	PGSTAT_END_WRITE_ACTIVITY(beentry);
}
```

三个直接后果：进度上报**几乎免费**（无锁、无 IPC、就是写自己那格）；`track_activities = off` 会连进度一起关掉；进度**没有历史**，命令一结束行就消失。

参数是"按索引"存的，每个命令自己约定每个下标是什么，所以并不是所有阶段都填了块数。实测一次 `CREATE INDEX CONCURRENTLY`（100 万行 / 8,384 块）逐次采样，只抓到三个阶段：

```text
 18.715  building index: scanning table        7771/8384
 19.864  building index: loading tuples in tree    0/0
 20.329  index validation: sorting tuples          0/0
```

`blocks_done/blocks_total` 只在扫描阶段有意义，进入建树阶段后归零——看到 `0/0` 不是"进度丢了"，而是这个阶段不数块。同理，`pg_stat_progress_vacuum` 的各阶段填的参数也不一样，靠列名猜不如先查文档里每阶段"哪些列有效"。

## PG 18 Moved the Counters Around

PG 18 把一批计数器重新分配了归属，按旧版列名写的采集 SQL 会直接报错。实测的三个变化：

```text
-- pg_stat_wal：只剩 4 个计数列
 wal_records | wal_fpi | wal_bytes | wal_buffers_full
-------------+---------+-----------+------------------
       41230 |    1039 | 10029 kB  |                0

-- 写盘与 fsync 搬到了 pg_stat_io 的 object='wal'
 object | context | writes | write_bytes | fsyncs | fsync_time
--------+---------+--------+-------------+--------+------------
 wal    | normal  |   1220 |    11812864 |   1220 |          0

-- pg_stat_checkpointer：多了 num_done / restartpoints_done / slru_written
 num_timed | num_requested | num_done | restartpoints_timed | ... | buffers_written | slru_written
-----------+---------------+----------+---------------------+-----+-----------------+--------------
         0 |             4 |        1 |                   0 | ... |             292 |           12
```

判读要点：

- **`pg_stat_wal` 不再回答"WAL 写盘花了多久"**。这个问题现在属于 `pg_stat_io`，且要按 `backend_type` 分行——实测客户端 backend 那行是 `writes = fsyncs = 1220`，即每次提交一段 WAL 就 fsync 一次（与 [WAL](/docs/CS/DB/PostgreSQL/WAL.md) 里 fsync/提交 ≈ 1.00 的结论一致）。
- **`pg_stat_io` 在 PG 18 里多了字节口径与 fsync 口径**：`read_bytes`、`write_bytes`、`extend_bytes`、`writebacks`、`fsyncs`、`fsync_time`，另把 `evict`/`reuse` 改名为 `evictions`/`reuses`。字节与"操作次数"是两套账，怎么对账见 [Performance](/docs/CS/DB/PostgreSQL/Performance.md)。
- **`num_requested` 与 `num_done` 不再相等**：前者是"被请求了几次"，后者是"真正跑完了几次"，一次请求可能因为崩溃恢复或合并而没落地。旧版只有一个 `num_timed`/`num_requested`，容易把请求数当完成数。

跨版本面板的稳妥做法是启动时探测列是否存在（`information_schema.columns` 或 `SELECT ... LIMIT 0` 试列），而不是按大版本号硬编码。

## What These Counters Cannot Answer

把口径理清之后，剩下的空白也就明确了：

| 想知道 | 现有视图给不了 | 替代手段 |
| :--- | :--- | :--- |
| 一次等待持续了多久 | 只有瞬时 `wait_event`，没有累计等待时间 | `log_lock_waits`、`log_min_duration_sample`、外部高频采样 |
| 某条 SQL 的时间里有几成在等 | `pg_stat_statements` 没有等待字段 | `pg_stat_statements` 的 `total_exec_time` 与墙钟对比，或采样 `wait_event` |
| 昨天 14:00 的指标 | 累计值只有当前值，`reset` 即归零 | 采集器自己存时间序列 |
| 哪个 pid 读了多少块 | `pg_stat_io` 没有 pid 维度 | 按 `backend_type` 粗分，或 `log_min_duration` 定位个体 |
| 单个事务改了多少行 | 没有事务级计数 | 应用侧埋点、`track_counts` 的表级差值 |

`pg_stat_statements` 的 `mean_exec_time` 尤其容易被当成"延迟"：它只含执行阶段，不含解析、排队、等锁、提交 fsync、网络回传。一条 `mean_exec_time = 0.2 ms` 的语句完全可能是用户看到的 30 ms。

## Counterintuitive Points

1. **未提交事务的改动在统计里完全不存在**。实测更新 3 行、7 次采样恒为 0 增量，提交那一瞬才 +3。
2. **默认 `cache` 会让"同一事务里的循环采样"永远读到第一份数字**。三档实测：`none` 24→425，`cache`/`snapshot` 都是首值不变。
3. **上交被限流到每 backend 每秒一次**，所以连续小事务的实例上，计数是"一跳一跳"的，不是平滑增长。
4. **`queryid` 可以是负数**，因为它是 jumble 哈希直接当 `int64` 用。
5. **`IN (1,2,3)` 与 `IN (4,5,6,7)` 是同一条**，文本里只剩 `IN ($1 /*, ... */)`。
6. **`pg_stat_statements_info.dealloc` 数的是淘汰轮数**，每轮至少 10 条，当"条数"读会差一个量级。
7. **被淘汰的语句连 `calls` 一起消失**，所以榜单的合计值会小于真实总量。
8. **进度视图的 `blocks_done = 0` 不代表没进度**，只代表这个阶段不数块。
9. **`pg_stat_wal` 在 PG 18 里不再有写盘/同步时间**，那部分搬进了 `pg_stat_io`。
10. **监控自己的 SQL 也会进 `pg_stat_statements`**，实测 150 条业务语句的测试里，监控查询也占了条目。

## Common Pitfalls

1. **采集器把所有视图塞进一个事务**：默认 `cache` 下要么全是同一份快照、要么全是陈旧值；要么显式 `SET stats_fetch_consistency = none`，要么干脆一个视图一条连接。
2. **拿 `queryid` 当长期主键做趋势对比**：解析树一变它就变，升级大版本后历史曲线会断。
3. **把 `pg_stat_activity` 当全量进程表**：默认只列客户端 backend 之外还漏了 autovacuum、io worker、逻辑复制 apply；要全量得按 `backend_type` 分别看。
4. **忘记累计值只有"当前值"**：`pg_stat_reset()` 之后同比环比全部失效，且没有内置的历史。
5. **用 `total_exec_time` 排行却不看 `calls`**：高频小语句会挤掉低频大语句，二者优化手段完全不同。
6. **`max` 被吃满却只看榜单**：先看 `dealloc` 是否在涨，再决定调大 `max` 还是收敛 SQL 形状数量。
7. **按 PG 16 的列名写 `pg_stat_io` / `pg_stat_wal` 查询**：PG 18 改名、拆列，采集端会直接报错而不是给错数——报错是好事，硬编码版本判断才是坑。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Performance](/docs/CS/DB/PostgreSQL/Performance.md)
- [WAL](/docs/CS/DB/PostgreSQL/WAL.md)
- [Lock](/docs/CS/DB/PostgreSQL/Lock.md)
- [Statistics](/docs/CS/DB/PostgreSQL/Statistics.md)
- [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)

## References

1. [PostgreSQL 官方文档: The Cumulative Statistics System](https://www.postgresql.org/docs/18/monitoring-stats.html)
2. [PostgreSQL 官方文档: pg_stat_statements](https://www.postgresql.org/docs/18/pgstatstatements.html)
3. [PostgreSQL 官方文档: Progress Reporting](https://www.postgresql.org/docs/18/progress-reporting.html)
4. [PostgreSQL 官方文档: Cumulative Statistics 配置](https://www.postgresql.org/docs/18/runtime-config-statistics.html)
5. [源码: `src/backend/utils/activity/pgstat.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/utils/activity/pgstat.c)
6. [源码: `contrib/pg_stat_statements/pg_stat_statements.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/contrib/pg_stat_statements/pg_stat_statements.c)
7. [源码: `src/backend/utils/activity/backend_progress.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/utils/activity/backend_progress.c)
