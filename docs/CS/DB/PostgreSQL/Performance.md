## Introduction

性能问题几乎都不是"参数没调对"，而是**某个层在等**：等锁、等 I/O、等 CPU、等客户端网络。PG 的价值在于它把"等在哪"做成了可观测的——`pg_stat_*` 一族视图按不同粒度记录同一件事，**关键在于知道该看哪一层、以及那一层的数字到底数的是"页"还是"操作"**。

本篇的组织顺序就是排查顺序：先给参数模板（配置基线），再按"会话 → 语句 → 块 → I/O → 进程"五层给观测口径，最后用一次真实压测把 `pg_stat_io`、`pg_stat_checkpointer`、`pg_stat_bgwriter` 三者的分工对一遍。PG 17 把 `pg_stat_bgwriter` 拆成三个视图，是这批口径里最容易踩错的地方。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（实测镜像 `postgres:18`，18.6） |
| 实测环境 | Docker 单容器，`shared_buffers = 128MB`、`track_io_timing = off`（默认），50 万行表 + 一次索引构建 + 一次 vacuum + 一次手动 checkpoint |
| 核实日期 | 2026-12-22 |

## Key Parameters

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

### 等待事件怎么读

`pg_stat_activity.wait_event_type` 只有十来个取值，判读方式却差别很大：

| `wait_event_type` | 含义 | 第一反应 |
| :--- | :--- | :--- |
| `Lock` | 等表锁 / 行锁 / 扩展锁 | 查阻塞链：`pg_blocking_pids()`（见 [Lock](/docs/CS/DB/PostgreSQL/Lock.md)） |
| `LWLock` | 等内部轻量锁（`WALWrite`、`BufferContent`） | 热点页竞争或 WAL 写入饱和 |
| `IO` | 等实际 I/O（`DataFileRead`、`WALWrite`、`DataFileWrite`） | 看 `pg_stat_io` 对应 context |
| `BufferPin` | 等别人释放 buffer pin | 长事务 + vacuum 冲突 |
| `Client` | 等客户端（`ClientRead`、`ClientWrite`） | 应用没读结果或网络慢，不是数据库慢 |
| `IPC` | 等并行 worker / 其他进程 | 并行度不够或 worker 被占满 |
| `Timeout` | `PgSleep` / `VacuumDelay` 等主动等待 | 一般正常 |
| `CPU`（`active` 且 `wait_event` 为空） | 在算 | 才轮到优化 SQL 本身 |

`Client` 类等待最容易被误判成"数据库慢"：`state='active'` + `wait_event='ClientRead'` 表示 PG 已经把结果发出去了、正在等客户端收——问题在应用侧。

## Statement Level

```sql
SELECT query, calls, total_exec_time, mean_exec_time,
       shared_blks_read, shared_blks_hit, temp_blks_written
  FROM pg_stat_statements
 ORDER BY total_exec_time DESC LIMIT 10;
```

三个容易看错的地方：`total_exec_time` 是**累计**，高频小语句会排在低频大语句前面；`shared_blks_read` 是"穿过 buffer cache 的读"，它高才说明这条 SQL 在打磁盘；`temp_blks_written` 高说明 `work_mem` 不够、排序/哈希落盘了（配合 `log_temp_files` 定位）。

## Block and I/O Level

### 两个口径：页 vs 操作

`pg_stat_database` 记的是**页**，`pg_stat_io` 记的是**操作与字节**，这是两套账，不能混用：

| 口径 | 列 | 单位 | 实测 |
| :--- | :--- | :--- | :--- |
| 库级 | `blks_read` / `blks_hit` | 8 KB 页 | `blks_read = 16928`、`blks_hit = 21230`、命中率 55.64% |
| 库级 | `blk_read_time` / `blk_write_time` | 毫秒（依赖 `track_io_timing`） | `blk_read_time = 73.244` |
| I/O 级 | `reads` / `writes` / `extends` | **操作次数** | 同一次扫描：`reads = 383` |
| I/O 级 | `read_bytes` / `write_bytes` / `extend_bytes`（PG 18 新增） | 字节 | `read_bytes = 23756800`（≈ 23.7 MB） |

`reads` 是操作次数这件事非常反直觉：一次扫描 4224 页的表，`reads` 只有 383，而 `read_bytes` 是 23.7 MB——因为 `bulkread` 上下文下一次读调用可以连续读多页（受 `io_combine_limit` 限制，默认 128 kB）。**想算"读了多少页"就除以 8192，别看 `reads`。**

### `pg_stat_io` 的三个维度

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
| `evictions` | 被淘汰出 buffer cache 的页 | 持续增高 = `shared_buffers` 不够 |
| `reuses` | 同一页被重新读入（复用缓冲） | 抖动迹象 |
| `fsyncs` / `fsync_time` | fsync 次数与耗时 | 提交延迟尖刺 |

### 实测：一次冷缓存扫描的账

`CREATE TABLE ... AS SELECT` 建 50 万行（`context = bulkwrite`）：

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

### 实测：索引构建与 vacuum 分得清

```text
 client backend | vacuum | reads=240 | writes=3498 | hits=470
 client backend | normal | reads=34  | writes=0    | extends=3 | hits=4814
```

`CREATE INDEX` 的写落在 `normal`（`extends=3` 是新索引文件的扩展），`VACUUM` 的读写在 `vacuum` 上下文——**同一个会话、同一张表，两类动作在视图里是两行**。这正是 `context` 维度的意义：不分开的话，"到底是业务查询在打磁盘还是 vacuum 在打"永远说不清。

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

## Common Pitfalls

1. **拿 `pg_stat_io.reads` 当页数**：它是操作次数，`bulkread` 下一次能读 128 kB。页数看 `read_bytes / 8192`。
2. **`read_time` 一直是 0 就以为磁盘很快**：`track_io_timing` 默认 `off`，没开就是没测。
3. **PG 17+ 还在查旧的 `pg_stat_bgwriter` 检查点列**：列已搬到 `pg_stat_checkpointer`，SQL 会直接报错。
4. **只跑一条 SELECT 却查不到自己的读**：并行 worker 的 I/O 记在 `background worker` 行。
5. **`state='active'` 就认为在算 CPU**：`wait_event='ClientRead'` 的 active 是在等客户端，不是数据库忙。
6. **`total_exec_time` 排行当"最慢 SQL"**：它是累计值，高频小语句会冒充慢查询；要用 `mean_exec_time` 与 `shared_blks_read` 交叉判断。
7. **`buffers_clean = 0` 就以为 bgwriter 挂了**：检查点刷的脏页记在 checkpointer，bgwriter 只在缓存压力下才介入。
8. **`evictions` 高就只加 `shared_buffers`**：先确认是不是 `bulkread` 的大扫描在冲缓存，那种场景加索引或改查询比加缓冲更有效。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Index](/docs/CS/DB/PostgreSQL/Index.md)
- [MySQL Optimization](/docs/CS/DB/MySQL/Optimization.md)

## References

1. [PostgreSQL 官方文档: Monitoring Database Activity](https://www.postgresql.org/docs/18/monitoring-stats.html)
2. [PostgreSQL 官方文档: pg_stat_io](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-IO-VIEW)
3. [PostgreSQL 官方文档: pg_stat_checkpointer](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-CHECKPOINTER-VIEW)
4. [PostgreSQL 官方文档: pg_stat_statements](https://www.postgresql.org/docs/18/pgstatstatements.html)
5. [PostgreSQL 官方文档: Runtime Configuration](https://www.postgresql.org/docs/18/runtime-config.html)
6. [PostgreSQL 17 发布说明（统计视图拆分）](https://www.postgresql.org/docs/18/release-17.html)
