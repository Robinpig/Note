> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

RocksDB 的观测面分三层，代价从「几乎免费」到「贵到不能常开」：

| 层 | 粒度 | 默认状态 | 能回答的问题 |
| :--- | :--- | :--- | :--- |
| Ticker | 进程级累计计数 | `statistics` 非空即在记 | 趋势对不对、有没有异常增量 |
| Histogram | DB 级分桶分布 | 同上，受 `StatsLevel` 约束 | 长尾有多长 |
| PerfContext / IOStatsContext | 线程级、单次调用 | **默认不采**（`kUninitialized`） | 这一次慢请求到底慢在哪 |

顺序不能反：先看 Ticker 找可疑，再看 Histogram 定长尾，最后开 PerfContext 拆单次请求。反过来做等于给每个请求加计时器，量级上就不可接受。

![图 1. 三层观测与两个档位：读法——上一行是三层各自能答什么，中间是两个档位枚举，最后是落盘导出](./img/rocksdb-stats.svg)

## Ticker: Cumulative Counters

`Ticker` 是 `uint64_t` 累加器，`options.statistics` 不为空时几乎全部免费。几个必须先记住的：

| Ticker | 含义 |
| :--- | :--- |
| `BLOCK_CACHE_HIT` / `BLOCK_CACHE_MISS` | 块缓存命中/未命中，头文件声明了恒等式：HIT = index + filter + data 三类之和 |
| `BLOCK_CACHE_INDEX_HIT` / `BLOCK_CACHE_FILTER_HIT` / `BLOCK_CACHE_DATA_HIT` | 上面那个恒等式的三个分量 |
| `SIM_BLOCK_CACHE_HIT` / `SIM_BLOCK_CACHE_MISS` | **模拟**缓存（用于「换容量会怎样」的评估） |
| `STALL_MICROS` | 写停顿累计微秒，判断「写慢是不是停顿」的第一指标 |
| `BYTES_WRITTEN` / `NUMBER_KEYS_WRITTEN` | 写入量，用于反推写放大 |
| `COMPACT_READ_BYTES` / `COMPACT_WRITE_BYTES` | 压实的读写字节，写放大的分子分母 |
| `BLOB_DB_*` | blob 侧的读写、GC 计数（见 [BlobDB](/docs/CS/DB/RocksDB/BlobDB.md)） |

`BLOCK_CACHE_HIT == INDEX_HIT + FILTER_HIT + DATA_HIT` 这条恒等式是官方在头文件里标注的约束，拿来校验采集是否漏项很有效。

一个容易忽略的事实：`statistics` 默认是 **`nullptr`**——不显式 `CreateDBStatistics()`，这些计数一个都不记。很多「为什么指标全是 0」的问题都出在这里。

## Histogram: Distributions

Histogram 记录「一次操作耗时」的桶分布，`histogramData()` 给出 `average / median / percentile95 / percentile99 / max / min / stddev / count / sum`。

| Histogram | 含义 |
| :--- | :--- |
| `DB_GET` / `DB_WRITE` | 单次读/写耗时（含排队） |
| `COMPACTION_TIME` | 单次压实耗时 |
| `BLOB_DB_WRITE_MICROS` | blob 写入耗时 |

用法口径：

- **P99 才是信号，均值是噪声**。LSM 的读延迟天然双峰（命中缓存 vs 回表），均值会把两峰抹平。
- 判断「压实是否拖慢前台」看 `COMPACTION_TIME` 的 P99 与 `STALL_MICROS` 的增量是否同步上涨。
- Histogram 受 `StatsLevel` 控制：档位低到 `kExceptHistogramOrTimers` 时它整个不采。

## PerfContext: Per-Request Detail

PerfContext 是**线程本地**结构，开关是 `SetPerfLevel()`，对 `PerfContext` 与 `IOStatsContext` 同时生效：

| 档位 | 增量采集 |
| :--- | :--- |
| `kUninitialized`（默认） | 什么都不采 |
| `kDisable` | 显式关闭 |
| `kEnableCount` | 计数类（`*_count`、`*_byte`） |
| `kEnableWait` | 等待类（`*_wait_*` / `*_delay_*`） |
| `kEnableTimeExceptForMutex` | 端到端耗时，不含锁内 |
| `kEnableTimeAndCPUTimeExceptForMutex` | 再加 CPU 时间（`*_cpu_*`） |
| `kEnableTime` | 再加锁内耗时（最贵） |

档位是**增量**的：升到 `kEnableTime` 会包含下面所有档位的指标。默认 `kUninitialized` 意味着「什么都不记」——所以在压测脚本里必须显式 `SetPerfLevel(PerfLevel::kEnableTime)`，结束时`SetPerfLevel(kDisable)`，否则同一线程后续请求会持续付费。

典型用法是「慢请求采样」：正常流量下不开，一旦某次读超过阈值，就在同一线程打开 PerfContext、重放这次读、`Reset()` 后打印。能直接看到：

- `block_cache_hit_count` / `block_read_count` / `block_read_byte`：这次读了几块、命中几次；
- `user_key_comparison_count`：比较了多少次 user key（Bloom 没起作用的信号）；
- `get_from_table_nanos`：花在 SST 上的时间；
- `PerfContextByLevel`：按 level 拆开的 `bloom_filter_useful`、`block_cache_hit_count` 等，定位「哪一层最贵」。

`IOStatsContext` 是同一家族的第四层：把一次请求拆成「读 / 写 / 排队 / 加密」的 IO 时间。它和 PerfContext 一起看，才能区分「CPU 慢」与「IO 慢」。

## StatsLevel: The DB-Wide Dial

`StatsLevel` 控制 `Statistics` 对象记多少，档位从低到高：

| 档位 | 记什么 |
| :--- | :--- |
| `kDisableAll`（= `kExceptTickers`） | 全关 |
| `kExceptHistogramOrTimers` | 只记 ticker |
| `kExceptTimers` | 加 histogram，不记定时器 |
| `kExceptDetailedTimers`（**默认**） | 不记「锁内耗时」与「压缩耗时」 |
| `kExceptTimeForMutex` | 只跳过锁内耗时 |
| `kAll` | 全记；并启用 `mutex_hold_log_threshold_us` 超过阈值的 INFO 日志采样 |

默认是 `kExceptDetailedTimers`：日常足够，且避开了最贵的两处计时。要在生产开 `kAll` 前先评估——头文件明确提示「如果取时间本身很贵，会降低多线程写的扩展性」。

## Wiring and Export

```text
options.statistics = ROCKSDB_NAMESPACE::CreateDBStatistics();
options.stats_dump_period_sec  = 600;   // 每 10 分钟把 rocksdb.stats 写进 LOG
options.stats_persist_period_sec = 600; // 每 10 分钟写回 DB
options.persist_stats_to_disk = false;  // 真正落盘要显式打开，且按列族配置
```

三种读取方式：

- 进程内：`statistics->getTickerCount(...)`、`statistics->histogramData(...)`。
- 文本面：`db->GetProperty("rocksdb.stats")`、`"rocksdb.cfstats"`、`"rocksdb.dbstats"`。
- 落盘面：`persist_stats_to_disk = true` 后，指标写进内部列族，重启不丢。

注意「按列族」这一层：`persist_stats_to_disk` 是按 CF 配置的，多租户实例里很容易出现「主 CF 有历史、新 CF 只有当前值」的错位。

## What to Watch

| 症状 | 先看 | 再看 |
| :--- | :--- | :--- |
| 写延迟毛刺 | `STALL_MICROS` 增量、`rocksdb.num-running-flushes/compactions` | `COMPACTION_TIME` P99 |
| 点查变慢 | `BLOCK_CACHE_HIT` 比例、`SIM_BLOCK_CACHE_*` | PerfContext 的 `block_read_count`、`user_key_comparison_count` |
| 磁盘涨 | `COMPACT_WRITE_BYTES / BYTES_WRITTEN` | `rocksdb.estimate-live-data-size` |
| 迭代器慢 | `ITER_BYTES_READ`、`internal_key_skipped_count` | `DB_GET` 与迭代耗时对比 |
| 后台跑不完 | `rocksdb.num-running-compactions`、pending bytes | `COMPACTION_TIME` 与 `max_background_jobs` |

## 11.x 的变化

- **11.9**：`CoroDB` 与异步读路径引入 `SetAsyncReadCPUTimeEnabled()`，可单独给异步读记 CPU 时间（不打开完整 `kEnableTime`）。
- **11.10**：per-level 的 `PerfContextByLevel` 指标继续扩充（bloom 有效/误判、按层块缓存命中）。
- **11.13**：`mutex_hold_log_threshold_us` 与 `kAll` 档位联动，锁持有超阈值时采样打 INFO 日志。
- **11.14**：压实/flush 的 IO 错误在 `max_bgerror_resume_count <= 0` 时升级为硬错误，指标上表现为「重试计数不再增长、错误计数跳变」。

## Pitfalls

- 不设 `options.statistics`，却对着一堆 0 排查：默认什么都不记。
- 在请求路径里常开 `kEnableTime`：每个请求两次取时钟，线程扩展性下降。
- 只看 `DB_GET` 均值：双峰分布被抹平，误判为「还好」。
- 用 `kAll` 却不开 INFO logger：`mutex_hold_log_threshold_us` 的采样日志无处可写。
- 把 `SIM_BLOCK_CACHE_*` 当真实命中率：那是模拟缓存，只用于容量评估。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Cache](/docs/CS/DB/RocksDB/Cache.md)
- [Write Path](/docs/CS/DB/RocksDB/Write_Path.md)
- [Compaction](/docs/CS/DB/RocksDB/Compaction.md)
- [Operations](/docs/CS/DB/RocksDB/Operations.md)

## References

1. [Wiki: RocksDB Tuning Guide](https://github.com/facebook/rocksdb/wiki/RocksDB-Tuning-Guide)
2. [Wiki: Performance Benchmarking](https://github.com/facebook/rocksdb/wiki/Performance-Benchmarking)
3. [Source: include/rocksdb/statistics.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/statistics.h)
4. [Source: include/rocksdb/perf_context.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/perf_context.h)
5. [Source: include/rocksdb/perf_level.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/perf_level.h)
