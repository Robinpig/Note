## Introduction

性能问题几乎都不是"参数没调对"，而是**某个层在等**：等锁、等 I/O、等 CPU、等客户端网络。PG 的价值在于它把"等在哪"做成了可观测的——`pg_stat_*` 一族视图按不同粒度记录同一件事，**关键在于知道该看哪一层、以及那一层的数字到底数的是"页"还是"操作"**。

本篇的组织顺序就是排查顺序：先给参数模板（配置基线），再按"会话 → 语句 → 块 → I/O → 进程"五层给观测口径，然后回答三个"数字对不上"的问题——`pg_stat_io` 为什么找不到自己的读、大表扫两遍为什么不热、PG 18 的异步 I/O 把读记到了谁头上，最后用一次真实压测把 `pg_stat_io`、`pg_stat_checkpointer`、`pg_stat_bgwriter` 三者的分工对一遍。PG 17 把 `pg_stat_bgwriter` 拆成三个视图，是这批口径里最容易踩错的地方；PG 18 又因为异步 I/O 新增了 `io worker` 这一行账，是第二个坑。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（实测镜像 `postgres:18`，18.6，aarch64） |
| 实测环境 | Docker 单容器，`shared_buffers = 128MB`、`io_method = worker`、`io_workers = 3`、`io_combine_limit = 128kB`、`effective_io_concurrency = 16`、`io_max_concurrency = 64`；`track_io_timing` 分两组（默认 `off` / 全局 `on`） |
| 测试数据 | 200 万行 / 270 MB 大表（`big`，超出 `shared_buffers`）、40 万行 / 54 MB 小表（`small`）、一次索引构建、一次 vacuum、一次手动 checkpoint |
| 核实日期 | 2026-12-23 |

## Key Parameters

下面的值是"调到多少"，不是"怎么让它生效"——哪个参数改完要重启、改完为什么没生效、`auto.conf` 与主配置谁盖谁，见 [Configuration](/docs/CS/DB/PostgreSQL/Configuration.md)。

```ini
# 连接
max_connections = 200
listen_addresses = '0.0.0.0'

# 内存
shared_buffers = 8GB                  # 物理内存的 ~25%
work_mem = 64MB                       # 每个查询每操作符的临时内存
maintenance_work_mem = 1GB            # VACUUM / CREATE INDEX
effective_cache_size = 24GB           # 给规划器的"OS 缓存可用量"，不是分配
huge_pages = try

# WAL / Checkpoint
wal_level = replica
wal_compression = zstd
max_wal_size = 4GB
checkpoint_timeout = 15min
checkpoint_completion_target = 0.9

# Vacuum / Autovacuum
autovacuum = on
autovacuum_vacuum_scale_factor = 0.05
autovacuum_analyze_scale_factor = 0.025

# 观测
track_io_timing = on                  # 默认 off，开了才有 read_time / write_time
log_min_duration_statement = 1s
log_lock_waits = on
log_temp_files = 0
log_checkpoints = on
```

> [!NOTE]
>
> `work_mem` 是"每操作符每查询"的内存，复杂查询（多 hash/sort 节点）可放大数倍——设过大在高并发下会撑爆内存，嵌套循环里每个 inner 节点都独立分配。`effective_cache_size` 则完全不占内存，只是告诉规划器"索引扫描大概率命中 OS 缓存"，调大它会让规划器更愿意走索引。

## Observation Layers

同一个"慢"，五层视图给出五种答案。先确定看哪层，比记住列名重要：

| 层 | 视图 | 回答的问题 | 粒度 |
| :--- | :--- | :--- | :--- |
| 会话 | `pg_stat_activity` | 现在谁在等什么 | 每连接一行，实时 |
| 语句 | `pg_stat_statements` | 哪类 SQL 最耗时间 / 最耗块 | 归一化后的语句 |
| 表 | `pg_stat_user_tables` / `pg_statio_user_tables` | 哪张表在扫、命中率如何 | 每表一行 |
| 库 | `pg_stat_database` | 整个库的提交率、块读写、临时文件 | 每库一行 |
| I/O | `pg_stat_io` | 谁在读、读了多少次、每次多大、命中还是穿透 | backend × object × context |
| 进程 | `pg_stat_bgwriter` / `pg_stat_checkpointer` / `pg_stat_wal` | 后台写、检查点、WAL 生成的压力 | 每进程一行（全局） |

一句经验：**`pg_stat_activity` 找"现在"，`pg_stat_statements` 找"哪些"，`pg_stat_io` 找"为什么慢在这一层"**。三者都指向同一条 SQL 时，才动参数。

这张表只说"看哪个视图"。**这些视图的数字什么时候变、一个事务里反复读会不会冻结、榜单位什么会被悄悄淘汰**，属于计数器口径，见 [Monitoring](/docs/CS/DB/PostgreSQL/Monitoring.md)；本节与下文只讲指标怎么读。

### Reading Wait Events

`wait_event` 只是一个名字，语义要靠 `pg_wait_events` 目录视图（PG 14 起）翻译——它把源码里的等待点连同注释一起暴露成表，PG 18 实测 **274 行 / 9 个 type**：

```sql
SELECT a.pid, a.state, a.wait_event_type, a.wait_event, w.description
  FROM pg_stat_activity a
  LEFT JOIN pg_wait_events w
    ON w.type = a.wait_event_type AND w.name = a.wait_event
 WHERE a.backend_type = 'client backend' AND a.wait_event IS NOT NULL;
```

同一个实例上实测到的四类等待，`description` 直接给出了判读方向：

```text
 pid | state  | wait_event_type | wait_event | description
-----+--------+-----------------+------------+-----------------------------------------------------
 295 | active | Lock            | relation   | Waiting to acquire a lock on a relation
 289 | active | Timeout         | PgSleep    | Waiting due to a call to pg_sleep or a sibling ...
 321 | idle   | Client          | ClientRead | Waiting for a read from a client connection
 359 | active | IO              | DataFileRead | Waiting for a read from a relation data file
```

`wait_event_type` 只有十来个取值，判读方式却差别很大：

| `wait_event_type` | 含义 | 第一反应 |
| :--- | :--- | :--- |
| `Lock` | 等表锁 / 行锁 / 扩展锁 | 查阻塞链：`pg_blocking_pids()`（见 [Lock](/docs/CS/DB/PostgreSQL/Lock.md)） |
| `LWLock` | 等内部轻量锁（`WALWrite`、`BufferContent`） | 热点页竞争或 WAL 写入饱和 |
| `IO` | 等实际 I/O（`DataFileRead`、`WALWrite`、`DataFileWrite`） | 看 `pg_stat_io` 对应 context；PG 18 还有 `AioIoCompletion` 等异步项 |
| `BufferPin` | 等别人释放 buffer pin | 长事务 + vacuum 冲突 |
| `Client` | 等客户端（`ClientRead`、`ClientWrite`） | 应用没读结果或网络慢，不是数据库慢 |
| `IPC` | 等并行 worker / 其他进程 | 并行度不够或 worker 被占满 |
| `Timeout` | `PgSleep` / `VacuumDelay` 等主动等待 | 一般正常 |
| `CPU`（`active` 且 `wait_event` 为空） | 在算 | 才轮到优化 SQL 本身 |

`Client` 类等待最容易被误判成"数据库慢"：`state='active'` + `wait_event='ClientRead'` 表示 PG 已经把结果发出去了、正在等客户端收——问题在应用侧。

等待事件目录里真正"常见"的只是极少数，先按 type 看规模能避免在冷门名字上耗时间。PG 18 实测的分布：

| type | 条数 | 典型名字 |
| :--- | :--- | :--- |
| `LWLock` | 84 | `WALWrite`、`BufferContent`、`WALInsert`、`AioWorkerSubmissionQueue` |
| `IO` | 81 | `DataFileRead`、`DataFileWrite`、`DataFilePrefetch`、`AioIoCompletion` |
| `IPC` | 58 | `ParallelCreateIndexScan`、`ExecuteGather` |
| `Activity` | 18 | `IoWorkerMain`、`CheckpointerMain`、`WalWriterMain` |
| `Lock` | 12 | `relation`、`transactionid`、`tuple`、`virtualxid` |
| `Timeout` | 10 | `PgSleep`、`VacuumDelay`、`CheckpointWriteDelay` |
| `Client` | 9 | `ClientRead`、`ClientWrite` |
| `BufferPin` | 1 | `BufferPin` |
| `Extension` | 1 | `Extension` |

三点采样纪律，不知道就会误判：

1. **`wait_event` 是瞬时快照**，不是累计值。`pg_stat_activity` 自己每秒采一次，短于 1 秒的等待大概率抓不到；抓短等待要靠 `log_lock_waits`、`log_min_duration_sample` 或外部高频采样（实测 20 ms 一轮才能抓到扫描期间的 `IO:DataFileRead`）。
2. **`state='idle'` 且有 `Client:ClientRead` 才是"连接空着"**；`state='active'` + `ClientRead` 是"结果发完了在等客户端"，两者待遇完全不同。
3. **`IO` 类要落到 `context` 才有信息量**：同样是 `DataFileRead`，`bulkread` 是全表扫描、`vacuum` 是清理在读旧页；只看 `wait_event` 只能知道"在读"，不知道"为什么读"（见下节）。

## Statement Level

```sql
SELECT query, calls, total_exec_time, mean_exec_time,
       shared_blks_read, shared_blks_hit, temp_blks_written
  FROM pg_stat_statements
 ORDER BY total_exec_time DESC LIMIT 10;
```

三个容易看错的地方：`total_exec_time` 是**累计**，高频小语句会排在低频大语句前面；`shared_blks_read` 是"穿过 buffer cache 的读"，它高才说明这条 SQL 在打磁盘；`temp_blks_written` 高说明 `work_mem` 不够、排序/哈希落盘了（配合 `log_temp_files` 定位）。

## Block and I/O Level

### Two Accounting Units: Pages vs Operations

`pg_stat_database` 记的是**页**，`pg_stat_io` 记的是**操作与字节**，这是两套账，不能混用：

| 口径 | 列 | 单位 | 实测 |
| :--- | :--- | :--- | :--- |
| 库级 | `blks_read` / `blks_hit` | 8 KB 页 | `blks_read = 16928`、`blks_hit = 21230`、命中率 55.64% |
| 库级 | `blk_read_time` / `blk_write_time` | 毫秒（依赖 `track_io_timing`） | `blk_read_time = 73.244` |
| I/O 级 | `reads` / `writes` / `extends` | **操作次数** | 同一次扫描：`reads = 383` |
| I/O 级 | `read_bytes` / `write_bytes` / `extend_bytes`（PG 18 新增） | 字节 | `read_bytes = 23756800`（≈ 23.7 MB） |

`reads` 是操作次数这件事非常反直觉：一次扫描 4224 页的表，`reads` 只有 383，而 `read_bytes` 是 23.7 MB——因为 `bulkread` 上下文下一次读调用可以连续读多页（受 `io_combine_limit` 限制，默认 128 kB）。**想算"读了多少页"就除以 8192，别看 `reads`。**

### The Three Axes of pg_stat_io

| 维度 | 取值 | 用途 |
| :--- | :--- | :--- |
| `backend_type` | `client backend`、`background worker`、`checkpointer`、`background writer`、`autovacuum worker`、`walsender`、`walreceiver`、`startup`、`io worker`…… | 谁在 I/O |
| `object` | `relation`、`temp relation`、`wal` | 读的是什么 |
| `context` | `normal`、`vacuum`、`bulkread`、`bulkwrite`、`init` | 为什么读——正常访问 / vacuum / 大批量 / 初始化 |

`context` 是这套视图最有价值的设计：同样是"读了 20 MB"，`normal` 说明是普通查询的 cache miss（该加索引或加缓存），`bulkread` 说明是全表扫描或并行扫描（该考虑分区或改用其他访问路径），`vacuum` 说明是清理动作在读旧页（该调 autovacuum 节奏）。

列语义（`NULL` 表示该组合不适用，不是 0）：

| 列 | 含义 | 什么时候看 |
| :--- | :--- | :--- |
| `reads` / `read_bytes` / `read_time` | 穿透 buffer cache 的读 | 缓存命中率、磁盘带宽 |
| `writes` / `write_bytes` / `write_time` | 写 | 脏页刷盘量 |
| `extends` / `extend_bytes` | 扩展文件的次数（文件末尾追加块） | 突增说明批量写或表膨胀 |
| `hits` | 命中 buffer cache | 与 `reads` 一起算命中率 |
| `evictions` | 页被换出：`normal` 是缓冲池淘汰，`bulk*` / `vacuum` 是把页挪进独立的环形缓冲 | 只有 `normal` 上持续增高才说明 `shared_buffers` 不够 |
| `reuses` | 环形缓冲（在 `shared_buffers` 之外）里已有 buffer 被复用 | `bulk*` / `vacuum` 下必然很高，不是抖动指标 |
| `fsyncs` / `fsync_time` | fsync 次数与耗时 | 提交延迟尖刺 |

### Measured: track_io_timing Off vs On

`track_io_timing` 的开关差别只能用同一份数据前后对比才看得出。这里另取一组 50 万行数据集（与上文 270 MB 大表无关）：`CREATE TABLE ... AS SELECT` 建表时写落在 `bulkwrite`：

```text
 client backend | relation | bulkwrite | writes=2176 | extends=72 | hits=4095
```

重启实例清空 buffer cache，再 `SELECT count(*)`（`track_io_timing = off`，即默认）：

```text
 background worker | relation | bulkread | reads=384 | read_bytes=21962752 | read_time=0
 client backend    | relation | bulkread | reads=201 | read_bytes=12640256 | read_time=0
```

两个现象值得记住：

- **并行 worker 的 I/O 记在 `background worker` 行**（视图里没有单独的 `parallel worker` 类型），所以"客户端只跑了一条 SELECT，`client backend` 的 reads 却只有 201"是正常现象，剩下的记在 worker 头上。
- `track_io_timing = off` 时 `read_time` 恒为 0——不是"很快"，是**没测**。

同一动作打开计时（`SET track_io_timing = on`，并行 worker 会继承会话 GUC）：

```text
 background worker | bulkread | reads=383 | read_bytes=23756800 | read_time=46.154
```

23.7 MB 花了 46 ms，约 515 MB/s。`track_io_timing` 本身有开销（每次 I/O 取两次时钟），所以默认关；排查期临时开会话级、长期监控开全局，是常见折中。

### Measured: Telling Index Builds from Vacuum

```text
 client backend | vacuum | reads=240 | writes=3498 | hits=470
 client backend | normal | reads=34  | writes=0    | extends=3 | hits=4814
```

`CREATE INDEX` 的写落在 `normal`（`extends=3` 是新索引文件的扩展），`VACUUM` 的读写在 `vacuum` 上下文——**同一个会话、同一张表，两类动作在视图里是两行**。这正是 `context` 维度的意义：不分开的话，"到底是业务查询在打磁盘还是 vacuum 在打"永远说不清。

### Where pg_stat_io Stops

`pg_stat_io` 一共 21 列，**没有 `pid`**：

```text
backend_type, object, context, reads, read_bytes, read_time, writes, write_bytes,
write_time, writebacks, writeback_time, extends, extend_bytes, extend_time, hits,
evictions, reuses, fsyncs, fsync_time, stats_reset
```

所以"这条 SQL 到底读了多少盘"问它答不了，它只按 `backend_type × object × context` 汇总。实测一次 270 MB 并行扫描之后：

```text
 background worker | relation | bulkread | reads=1516 | read_bytes=189267968 | read_time=370.522 | reuses=22916
 client backend    | relation | bulkread | reads=742  | read_bytes=93216768  | read_time=213.283
```

客户端只发了一条 `SELECT count(*)`，账却分成两行（并行 worker 一行、leader 一行），PG 18 还可能多出第三行 `io worker`（异步 I/O 由 I/O 进程代读，见下节）。除此之外还有一个更隐蔽的限制：**统计上报被限流**。

源码里这个限流的常量写得很直白（`src/backend/utils/activity/pgstat.c`）：

```c
/* minimum interval non-forced stats flushes.*/
#define PGSTAT_MIN_INTERVAL			1000
/* how long until to block flushing pending stats updates */
#define PGSTAT_MAX_INTERVAL			60000
```

非强制的统计刷新最快每秒一次，所以"刚跑完立刻查"可能读到一半。实测同一次扫描，紧接着那次查询时 `client backend` 的 `bulkread` 还是 `reads=0 / read_bytes=0`，下一次会话再查才变成 `742 / 93216768`——不是没读，是还没入账。

要按会话归因，PG 16 起有 `pg_stat_get_backend_io(pid)`，按 object × context 返回该后端自己的一份：

```sql
SELECT context, reads, read_bytes, hits
  FROM pg_stat_get_backend_io(pg_backend_pid())
 WHERE object = 'relation' AND (reads > 0 OR hits > 0);
```

但它读的仍是"已上报"的记账，同样有上面那一拍的延迟（实测扫描后立刻调用返回 0 行）。**结论：结论性的 I/O 数字只用 `EXPLAIN (ANALYZE, BUFFERS)` 取，视图负责趋势、不负责对账。**

### Measured: One Scan, Two Accounting Units

同一个动作，`EXPLAIN` 数页、`pg_stat_io` 数字节。200 万行 / 270 MB 的 `big` 表，重启实例清空 `shared_buffers` 后跑 `SELECT count(*)`（并行 3 进程）：

```text
EXPLAIN (ANALYZE, BUFFERS):
  ->  Parallel Seq Scan on big  (actual time=0.313..256.359 rows=666666.67 loops=3)
        Buffers: shared read=34483
        I/O Timings: shared read=583.806
  Execution Time: 313.563 ms

pg_stat_io:
  background worker | bulkread | reads=1516 | read_bytes=189267968 | read_time=370.522
  client backend    | bulkread | reads=742  | read_bytes=93216768  | read_time=213.283
```

三处对账，正好说明两套账怎么换算：

| 对账 | 算式 | 结果 |
| :--- | :--- | :--- |
| 页 ↔ 字节 | `(189267968 + 93216768) / 8192 = 34483` | 与 `Buffers: shared read` 精确相等（282,484,736 字节） |
| 计时 | `370.522 + 213.283 = 583.805` | 与 `I/O Timings: shared read=583.806` 相等（差 1 μs 是取整） |
| 单次读大小 | `282484736 / (1516 + 742) ≈ 125 kB` | 贴着 `io_combine_limit = 128kB`，即每次读调用合并了约 16 页 |

两个反直觉现象：

- **I/O 时间可以大于墙钟**：`583.8 ms` 的 I/O 时间配 `313.6 ms` 的执行时间，因为三个进程并行读、耗时相加。按 I/O 时间算单流约 484 MB/s，按墙钟算整体约 900 MB/s——报"磁盘只有 480 MB/s"之前先确认分母是哪种。
- **`reuses = 22916` 不是"抖动"**：官方定义是"环形缓冲里已有 buffer 被复用来完成 I/O"，`bulkread` 上下文下它必然很高（270 MB 的扫描就靠那 2 MB 环形空间循环）。同理 `evictions` 在 `bulkread` 里数的是"页从共享缓冲挪进环形缓冲"，别当成缓存不够。

<div style="text-align: center;">

![同一次扫描的四本账](./img/perf-two-ledgers.svg)

</div>

<p style="text-align: center;">图 1. 同一次扫描的四本账：语句级、库级、表级记的是页，pg_stat_io 记的是操作与字节；并行 worker 的 I/O 记在 background worker 名下，所以四者永远“看起来对不上”，要靠乘除对账而不是猜。</p>

### Why a Second Sequential Scan Is Not Warm

直觉是"扫一遍就进缓存了，第二遍应该全命中"。实测 270 MB 表第二遍仍然是 `read=34201 / hit=282`——表比 `shared_buffers = 128MB` 大，装不下；但换成 54 MB 的小表（装得下）也一样：

```text
小表 small（54 MB）连续两次 SELECT count(*)
第 1 次: Buffers: shared hit=2586 read=4312   I/O Timings: shared read=1.353
第 2 次: Buffers: shared hit=2868 read=4030   I/O Timings: shared read=2.377
```

第二遍照样读了 4030 页。原因是**顺序扫描不走普通缓冲池**：它申请 `BAS_BULKREAD` 环形缓冲区，用完即弃，刻意不污染 `shared_buffers`。源码（`src/backend/storage/buffer/freelist.c`）：

```c
		case BAS_BULKREAD:
			{
				ring_size_kb = 256;
				ring_max_kb = GetPinLimit() * (BLCKSZ / 1024);
				ring_max_kb = Max(ring_size_kb, ring_max_kb);
				ring_size_kb += (BLCKSZ / 1024) *
					io_combine_limit * effective_io_concurrency;
				if (ring_size_kb > ring_max_kb)
					ring_size_kb = ring_max_kb;
				break;
			}
		case BAS_BULKWRITE:
			ring_size_kb = 16 * 1024;
			break;
		case BAS_VACUUM:
			ring_size_kb = 2048;
			break;
```

基础 256 kB，PG 18 又加了一项 `BLCKSZ/1024 × io_combine_limit × effective_io_concurrency`——按默认 `io_combine_limit = 128kB`（16 块）× `effective_io_concurrency = 16` 算，多留 256 块 ≈ 2 MB 给"在途 I/O"，因为异步读没完成前那些页不能被复用。`BAS_BULKWRITE` 16 MB、`BAS_VACUUM` 2 MB 这两个没变。

对照实验用索引扫描（走 `BAS_NORMAL`，进普通缓冲池），同一区间扫两次：

```text
Index Only Scan ... WHERE id BETWEEN 1 AND 50000
第 1 次: Buffers: shared hit=4   read=136   actual time=0.040..4.325
第 2 次: Buffers: shared hit=140 read=0     actual time=0.016..3.416
```

这才叫"热"：第二次一页都不用读。所以：

- **大表顺序扫描永远不会"预热"** `shared_buffers`，第二次快只是 OS 页缓存在起作用——`read_time` 从 1.353 ms 涨到 2.377 ms 反而变慢，正说明两次都在读、且都很便宜，`hits` 不会告诉你 OS 缓存的事。
- 需要"扫两遍都便宜"的场景（报表反复全表聚合），该考虑的是物化视图、覆盖索引或分区裁剪，而不是加 `shared_buffers`。

<div style="text-align: center;">

![顺序扫描借环形缓冲](./img/perf-bulkread-ring.svg)

</div>

<p style="text-align: center;">图 2. 顺序扫描借环形缓冲：大扫描申请 BAS_BULKREAD 环、用完即弃，刻意不污染 shared_buffers，所以第二遍照样读盘；也解释了 bulkread 下 evictions 与 reuses 为什么不能当抖动指标。</p>

## Asynchronous I/O in PG 18

PG 18 把"读盘"从"后端自己阻塞 `pread`"改成可交给 I/O 子系统执行。五个参数加一个视图，默认值实测如下：

| 参数 / 视图 | 默认（实测） | 作用 |
| :--- | :--- | :--- |
| `io_method` | `worker` | `sync`（PG 17 的老行为）/ `worker`（I/O 进程代读）/ `io_uring`（Linux，需编译支持） |
| `io_workers` | `3` | worker 模式下的 I/O 进程数，只能改配置文件 |
| `io_combine_limit` | `128kB` | 单次合并 I/O 的最大长度（默认 16 页） |
| `io_max_concurrency` | `-1` → 按 `shared_buffers` 与进程数推导，上限 64（实测 64） | 单进程同时能挂多少 I/O |
| `effective_io_concurrency` | `16` | 单会话期望并发发起的 I/O 数；`0` 直接关掉异步发请求 |
| `pg_aios` | 空闲时 0 行 | 当前在飞的 I/O 句柄，**带 `pid`** |

`pg_aios` 每行是一个 I/O 句柄，列包括 `pid`、`io_id`、`io_generation`、`state`、`operation`、`off`、`length`、`target`（`smgr` 表示关系文件）。`state` 的生命周期是 `HANDED_OUT → DEFINED → STAGED → SUBMITTED → COMPLETED_IO → COMPLETED_SHARED → COMPLETED_LOCAL`。扫描期间每 20 ms 采一次，实测在飞句柄数在 12–15 之间，`pg_aios` 计数与 `pg_stat_activity` 里 `backend_type='io worker'` 的 3 个进程对得上。

同一次采样里看到的等待事件分布（25 个样本）：

```text
 Activity:IoWorkerMain   70   空闲的 io worker（3 个进程 × 样本数）
 IO:DataFileRead          5   发起方在等读完成
 IO:AioIoCompletion       2   等别的进程完成 I/O
 pg_aios 在飞句柄        12 / 15
```

PG 18 为此新增了一批等待事件，名字直接指向实现（`pg_wait_events` 实测）：

| type | name | description |
| :--- | :--- | :--- |
| `IO` | `AioIoCompletion` | Waiting for another process to complete IO |
| `IO` | `AioIoUringExecution` | Waiting for IO execution via io_uring |
| `IO` | `AioIoUringSubmit` | Waiting for IO submission via io_uring |
| `IO` | `DataFilePrefetch` | Waiting for an asynchronous prefetch from a relation data file |
| `LWLock` | `AioWorkerSubmissionQueue` | Waiting to access AIO worker submission queue |
| `LWLock` | `AioUringCompletion` | Waiting for another process to complete IO via io_uring |

`AioWorkerSubmissionQueue` 这把 LWLock 在源码里能一一对应上（`src/backend/storage/aio/method_worker.c`）：

```c
int			io_workers = 3;

static int	io_worker_queue_size = 64;

static void
pgaio_worker_submit_internal(int num_staged_ios, PgAioHandle **staged_ios)
{
	...
	LWLockAcquire(AioWorkerSubmissionQueueLock, LW_EXCLUSIVE);
```

队列只有 64 个槽；抢不到锁或队列满时，`pgaio_worker_needs_synchronous_execution()` 会让这次 I/O 退化成同步执行——**高并发下 `LWLock:AioWorkerSubmissionQueue` 变多，说明 I/O 提交成了瓶颈，而不是磁盘慢**。

排查时的三条判断：

1. **异步到底生效了吗**：扫描期间 `pg_aios` 有行、且出现 `IO:AioIoCompletion`，说明走的是 worker 路径；只有 `IO:DataFileRead` 且 `pg_aios` 长期为空，则退化成同步读（`io_method=sync`、`effective_io_concurrency=0`，或该 I/O 无法 reopen）。
2. **读记在谁头上**：worker 代读的字节落在 `pg_stat_io` 的 `io worker` 行，`client backend` 行只记它自己做的读（含同步 fallback）——这是 PG 18 相比 17 新增的一层归因陷阱。
3. **调参顺序**：先 `io_workers`（受 CPU 与并发查询数约束，3 是默认不是最优），再 `effective_io_concurrency`（高 IOPS 设备才值得往上调），最后才考虑 `io_combine_limit`——调大它只让单次等待更久，不会更快。

## The PG 17 Split

PG 17 之前，`pg_stat_bgwriter` 一张表什么都记；PG 17 起按"谁干的"拆成三份：

| 旧列（PG 16 及更早） | 现在在哪 | 说明 |
| :--- | :--- | :--- |
| `checkpoints_timed` | `pg_stat_checkpointer.num_timed` | 定时触发的检查点 |
| `checkpoints_req` | `pg_stat_checkpointer.num_requested` | 被 `max_wal_size` 或手动触发的检查点 |
| `checkpoint_write_time` | `pg_stat_checkpointer.write_time` | 写脏页耗时（毫秒） |
| `checkpoint_sync_time` | `pg_stat_checkpointer.sync_time` | fsync 耗时（毫秒） |
| `buffers_checkpoint` | `pg_stat_checkpointer.buffers_written` | 检查点写出的缓冲数 |
| `buffers_clean` | `pg_stat_bgwriter.buffers_clean`（仍在） | bgwriter 提前刷的脏页 |
| `buffers_backend` | `pg_stat_io`（`client backend` 的 `writes`） | 后端自己刷脏页 |
| `buffers_backend_fsync` | 移除，用 `pg_stat_io.fsyncs` | 后端自己做 fsync 的次数 |
| `maxwritten_clean` / `buffers_alloc` | `pg_stat_bgwriter`（仍在） | bgwriter 达到批量上限的次数 / 分配缓冲数 |

实测一次手动 `CHECKPOINT`，三份账互相对得上：

```text
pg_stat_io:           checkpointer | normal | writes=687 | write_time=0 | fsyncs=18 | fsync_time=0
pg_stat_checkpointer: num_timed=0, num_requested=1, num_done=1, buffers_written=687, write_time=29, sync_time=14
pg_stat_bgwriter:     buffers_clean=0, maxwritten_clean=0, buffers_alloc=484
```

三个可直接引用的结论：

1. `pg_stat_io` 的 `writes=687` 与 `pg_stat_checkpointer.buffers_written=687` 完全一致——两套账记的是同一批写。
2. **同一个检查点，`pg_stat_io.write_time = 0` 而 `pg_stat_checkpointer.write_time = 29`**：前者依赖 `track_io_timing`（默认关，所以是 0），后者是检查点自己独立计时。看到 0 先查 GUC，别当成"没有 I/O"。
3. `buffers_clean = 0` 说明这次脏页是 checkpointer 刷的、bgwriter 没参与——`buffers_alloc=484` 但没触发提前刷，也印证了 `shared_buffers` 当时不紧张。

> [!WARNING]
>
> 从 PG 16 及更早升级上来的监控面板，如果还在查 `pg_stat_bgwriter.checkpoints_req`、`buffers_checkpoint` 这些列，PG 17+ 会直接报列不存在。**升级前先改 SQL**，否则告警会静默失效——这属于升级清单里最容易被漏的一条（见 [Upgrade](/docs/CS/DB/PostgreSQL/Upgrade.md)）。

## Checkpoint Pressure

`pg_stat_checkpointer` 只有几个数，但判读顺序很固定：

| 观察 | 含义 | 动作 |
| :--- | :--- | :--- |
| `num_requested` 远大于 `num_timed` | 检查点是被 WAL 量"逼"出来的，不是时间到了 | 调大 `max_wal_size`；检查 `full_page_writes` 带来的写放大 |
| `num_timed` 占多数且 `write_time` 平稳 | 健康 | 不用动 |
| `write_time` / `sync_time` 出现尖刺 | 刷盘被存储拖住 | 换存储、调 `checkpoint_completion_target` |
| `restartpoints_req` 高 | 崩溃恢复后反复重启点 | 先查崩溃原因，别只调参 |

手动 `CHECKPOINT` 会记成 `num_requested`（实测 `num_timed=0, num_requested=1`），所以"手动刷过"会污染这组比率——排查期尽量别手动 checkpoint，或者把次数记下来。

## Vacuum and Bloat Signals

`n_dead_tup` 排行是入口，真正的判断在 [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)：`n_dead_tup` 高但 `last_autovacuum` 很近，说明清理跑得动、只是产生得快（写放大或长事务把 `xmin` 钉住）；`n_dead_tup` 高且 `last_autovacuum` 很久，才是 autovacuum 配置或锁冲突的问题。按 `context='vacuum'` 的 `pg_stat_io` 观察 vacuum 的实际 I/O 量，比看表大小更接近"它到底干了多少活"。

## Memory Budget per Connection

一个空闲的 `client backend` 实测：

```text
VmRSS:   15956 kB   (≈ 15.6 MB)
VmSize: 228324 kB   (≈ 223 MB)
```

这两个数**都不能直接乘 `max_connections`**：

- `VmRSS` 含 `shared_buffers`、`pg_stat_activity` 等共享内存的映射页，200 个进程各算一遍等于把 128 MB 的共享内存重复计 200 次。
- `VmSize` 是虚拟地址空间，含 mmap 的共享段与未触及的栈，本身就不是占用。

真正会随负载膨胀的是 `work_mem × 并发操作符数`：`max_connections = 200`、`work_mem = 64MB` 的最坏情况是 200 × 64 MB × 每查询节点数，这才是 OOM 的来源。所以 `work_mem` 要按"最大并发度"反推（先估峰值活动连接数，再除以每查询的 sort/hash 节点数），而不是照着单条查询的体感调。想按进程确认现状，在 Linux 上用 `pg_stat_activity` 的 pid 读 `/proc/<pid>/status` 里的 `VmRSS`，配合 `pg_stat_get_backend_io(pid)` 看它是否在扫表——两者都不带历史，只能回答"现在"。

## Common Pitfalls

1. **拿 `pg_stat_io.reads` 当页数**：它是操作次数，`bulkread` 下一次能读 128 kB。页数看 `read_bytes / 8192`。
2. **`read_time` 一直是 0 就以为磁盘很快**：`track_io_timing` 默认 `off`，没开就是没测。
3. **PG 17+ 还在查旧的 `pg_stat_bgwriter` 检查点列**：列已搬到 `pg_stat_checkpointer`，SQL 会直接报错。
4. **只跑一条 SELECT 却查不到自己的读**：并行 worker 的 I/O 记在 `background worker` 行。
5. **`state='active'` 就认为在算 CPU**：`wait_event='ClientRead'` 的 active 是在等客户端，不是数据库忙。
6. **`total_exec_time` 排行当"最慢 SQL"**：它是累计值，高频小语句会冒充慢查询；要用 `mean_exec_time` 与 `shared_blks_read` 交叉判断。
7. **`buffers_clean = 0` 就以为 bgwriter 挂了**：检查点刷的脏页记在 checkpointer，bgwriter 只在缓存压力下才介入。
8. **`evictions` 高就只加 `shared_buffers`**：`context='normal'` 上才代表缓冲池淘汰；`bulkread` / `bulkwrite` / `vacuum` 下的 `evictions` 数的是"页被挪进环形缓冲"，加缓冲没用。
9. **在 `pg_stat_io` 里找自己的读**：它没有 `pid`，按 `backend_type` 汇总；并行 worker 记 `background worker`，PG 18 的异步读还多一行 `io worker`。
10. **刚跑完就查 `pg_stat_io` 对账**：非强制上报最快每秒一次（`PGSTAT_MIN_INTERVAL`），数字会落后一拍；结论性数字用 `EXPLAIN (ANALYZE, BUFFERS)`。
11. **以为顺序扫描能预热 `shared_buffers`**：`BAS_BULKREAD` 环形缓冲基础只有 256 kB，扫完即弃；第二遍变快是 OS 页缓存，`hits` 与命中率看不出来。
12. **`pg_aios` 为空就认为没走异步**：`state='idle'` 时句柄天然为 0 行；反过来，有句柄也不代表慢，要看是否长期停在 `SUBMITTED`。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Monitoring](/docs/CS/DB/PostgreSQL/Monitoring.md)
- [Index](/docs/CS/DB/PostgreSQL/Index.md)
- [Storage](/docs/CS/DB/PostgreSQL/Storage.md)
- [WAL](/docs/CS/DB/PostgreSQL/WAL.md)
- [MySQL Optimization](/docs/CS/DB/MySQL/Optimization.md)

## References

1. [PostgreSQL 官方文档: Monitoring Database Activity](https://www.postgresql.org/docs/18/monitoring-stats.html)
2. [PostgreSQL 官方文档: pg_stat_io](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-IO-VIEW)
3. [PostgreSQL 官方文档: pg_stat_checkpointer](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-CHECKPOINTER-VIEW)
4. [PostgreSQL 官方文档: pg_stat_statements](https://www.postgresql.org/docs/18/pgstatstatements.html)
5. [PostgreSQL 官方文档: Runtime Configuration](https://www.postgresql.org/docs/18/runtime-config.html)
6. [PostgreSQL 官方文档: Asynchronous I/O 配置（io_method / io_workers / io_combine_limit）](https://www.postgresql.org/docs/18/runtime-config-resource.html#RUNTIME-CONFIG-RESOURCE-IO)
7. [PostgreSQL 官方文档: pg_aios 视图](https://www.postgresql.org/docs/18/view-pg-aios.html)
8. [PostgreSQL 官方文档: pg_stat_activity](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW)
9. [PostgreSQL 官方文档: PostgreSQL 17 发布说明（统计视图拆分）](https://www.postgresql.org/docs/18/release-17.html)
