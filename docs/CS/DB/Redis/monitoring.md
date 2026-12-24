## Introduction

> [!IMPORTANT]
> 版本基线 **Redis 8.12.2**。本页讲**可观测与排障面**：`INFO` 各段怎么读、`LATENCY` / `SLOWLOG` 怎么定位长尾、`MEMORY` / `CLIENT` 怎么做现场诊断，以及 8.12 新增的 `off-cpu-tracking`、`stream-stats`、`io-threads-client-types`。
> 内存上限与淘汰策略见 [memory.md](/docs/CS/DB/Redis/memory.md)；IO 线程模型见 [io.md](/docs/CS/DB/Redis/io.md)；持久化状态字段见 [persist.md](/docs/CS/DB/Redis/persist.md)。

Redis 的监控面可以分三层，混用就会得出错误结论：

| 层 | 工具 | 回答的问题 | 代价 |
| :-- | :-- | :-- | :-- |
| 快照 | `INFO <section>` | 现在的状态是什么 | 极低，但全量有成本 |
| 时序 | `SLOWLOG` / `LATENCY` | 慢在哪、多久一次 | 低（有界环形缓冲） |
| 现场 | `MEMORY DOCTOR` / `CLIENT LIST` / `DEBUG` | 为什么慢、谁在拖 | 中到高，`DEBUG` 会阻塞 |

监控的第一原则是**别把快照当趋势**：`INFO` 里的 `used_memory`、`connected_clients` 都是瞬时值，采样间隔一粗就看不出拐点；要趋势得自己按固定间隔采集并落库。

## INFO

`INFO` 不带参数时只返回一组**默认段**，不是全部：

```c
    char *default_sections[] = {
        "server", "clients", "memory", "persistence", "stats", "replication", "threads",
        "cpu", "hotkeys", "module_list", "errorstats", "cluster", "keyspace", "keysizes", NULL};
```

需要额外段就显式点名：`INFO commandstats`、`INFO latencystats`、`INFO modules`、`INFO streams`。`INFO all` 包含大部分，`INFO everything` 连模块内部字段一起给（体积最大，别在生产定时拉）。

| 段 | 关键字段 | 读法 |
| :-- | :-- | :-- |
| `server` | `redis_version`、`uptime_in_days`、`config_file` | 确认版本与配置文件路径 |
| `clients` | `connected_clients`、`blocked_clients`、`tracking_clients` | 客户端缓存开启数看最后一项 |
| `memory` | `used_memory`、`used_memory_rss`、`mem_fragmentation_ratio` | 两者长期背离就是碎片或 allocator 问题 |
| `persistence` | `rdb_last_bgsave_status`、`aof_last_write_status`、`aof_rewrite_in_progress` | 落盘失败会直接拒写（`MISCONF`） |
| `stats` | `instantaneous_ops_per_sec`、`keyspace_hits/misses`、`expired_keys` | 命中率与过期回收都在这 |
| `replication` | `role`、`master_link_status`、`slave_repl_offset` | 延迟看 offset 差 |
| `threads` | `io_thread_N:clients=...,reads=...,writes=...` | 判断 IO 线程是否真的分担了负载 |
| `cpu` | `used_cpu_sys`、`used_cpu_user` | 与 `INFO stats` 的 QPS 对照看单核饱和 |
| `errorstats` | `errorstat_XXX:count=N` | 按错误前缀聚合，比翻日志快 |
| `keyspace` | `db0:keys=...,expires=...,avg_ttl=...,subexpiry=...` | `subexpiry` 是成员级 TTL 的键数 |
| `keysizes` | `db0_distrib_strings_sizes:0=1,64=2,...` | 按类型的尺寸直方图 |
| `commandstats` | `cmdstat_get:calls=...,usec_per_call=...` | 单命令耗时，找"哪个命令变慢" |
| `latencystats` | `latency_percentiles_usec_get:p50=...,p99=...` | 百分位，比平均值更能抓长尾 |
| `streams` | `db0_stream_distrib_streams_cgroups:...` | 仅 `stream-stats` 打开时才有行，且**不在默认段** |
| `debug` | `eventloop_duration_max`、`allocator_allocated_lua` 等 | 事件循环与 Lua allocator 的内部量，需显式 `INFO debug` |

### Threads

`INFO threads` 的每行形如：

```
io_thread_0:clients=12,reads=10233,writes=20488
io_thread_1:clients=9,reads=8811,writes=19002
```

第 0 行是**主线程**，后面才是真正的 IO 线程。判读方式：

- 所有 `reads/writes` 都集中在 `io_thread_0` → IO 线程没生效（`io-threads` 为 1，或客户端类型没被纳入）。
- `clients` 分布严重倾斜 → 某个线程成了热点，通常是连接建立时的分配不均。

8.12 新增的 `io-threads-client-types`（默认 `all`，IMMUTABLE）决定**哪些客户端类型**走 IO 线程：`normal` / `replica` / `master`，以及各自的 `-compressed` 变体。取值是位或：

```c
#define IO_THREADS_CLIENT_TYPE_ALL \
    (IO_THREADS_CLIENT_TYPE_NORMAL | IO_THREADS_CLIENT_TYPE_REPLICATION | IO_THREADS_CLIENT_TYPE_REPLICATION_COMPRESSED)
```

限制在启动校验里：只选 `*-compressed` 而不选对应的非压缩类型时，要求 `repl-compression > 0`，否则直接启动失败（`compression-only selectors require compression support and repl-compression > 0`）。

### Keysizes

`keysizes` 是"按类型 × 尺寸"的直方图，行格式固定为 `db<N>_<指标>:<标签>=<个数>,...`：

```c
/* Append a single base-2 histogram row as "db<N>_<field>:<label>=<count>,...".
 * Only non-empty bins are listed; the line is omitted when the row is empty. */
static sds sdscatHistogramRow(sds info, int dbnum, const char *field, const int64_t *row) {
```

标签是 2 的幂序列（`0,1,2,4,8,...` 到 `1K/2K/...`、`1M/...`、`1G/...`），字符串只报**值长度**（`distrib_strings_sizes`），容器类型报**元素个数**（`distrib_lists_items`、`distrib_hashes_items` 等）与**内存尺寸**两套。判读要点：

- 某类型在 `512` 以上还有大量样本 → listpack / intset 阈值形同虚设，考虑拆分或改结构。
- `distrib_strings_sizes` 里 `1M` 以上有计数 → 大 value 存在，注意网络与 `proto-max-bulk-len`。

## Slowlog and Latency

`SLOWLOG` 记的是**单条命令的执行耗时**，`LATENCY` 记的是**事件级别的延迟尖峰**。二者互补：

| 维度 | `SLOWLOG` | `LATENCY` |
| :-- | :-- | :-- |
| 记录对象 | 命令执行（不含网络） | 内部事件（命令、fork、AOF 刷盘、过期等） |
| 阈值 | `slowlog-log-slower-than`（默认 10000 μs） | 每个事件自带阈值 |
| 容量 | `slowlog-max-len`（默认 128） | 每个事件保留最近 160 条 |
| 用途 | 找"哪条命令慢" | 找"什么时候抖了一下、为什么" |

`SLOWLOG` 的四个子命令是 `GET [n]` / `LEN` / `RESET` / `HELP`；条目包含 `id`、时间戳、耗时（μs）、参数列表与客户端信息。参数超过 `slowlog-entry-max-argc`（默认 `32`，范围 2–INT_MAX）时只保留前若干项，末尾补一条占位：

```c
        /* Logging too many arguments is a useless memory waste, so we stop
         * at server.slowlog_max_argc, but use the last argument to specify
         * how many remaining arguments there were in the original command. */
        if (slargc != argc && j == slargc-1) {
            se->argv[j] = createObject(OBJ_STRING,
                sdscatprintf(sdsempty(),"... (%d more arguments)",
                argc-slargc+1));
```

所以看到 `"... (N more arguments)"` 不要以为是客户端发错了，那是被截断了；原始参数个数在同一行的 `cmd_argc` 里。

`LATENCY` 的子命令更细：`LATEST`（各事件最近一次尖峰）、`HISTORY <event>`（该事件的时间线）、`RESET [event...]`、`DOCTOR`（给出文字建议）、`GRAPH`（终端 ASCII 图）、`HISTOGRAM [event...]`（按桶统计）。排障顺序通常是 `LATENCY LATEST` → `LATENCY HISTORY <event>` → `LATENCY DOCTOR`。

`latencystats` 段是另一件事：它是**按命令的百分位延迟**（`p50`/`p99`/`p999` 等），百分位集合由 `latency-tracking-info-percentiles` 配置，`latency-tracking`（默认 `yes`）控制开关。`commandstats` 给平均，`latencystats` 给分位——平均值正常而 p99 高，是典型的"少数请求被阻塞"。

`commandstats` 里还有一种条件字段：某命令**有慢日志记录**时，会额外附带三个字段：

```
cmdstat_hgetall:calls=120,usec=8800,usec_per_call=73.33,rejected_calls=0,failed_calls=0,slowlog_count=3,slowlog_time_ms_sum=42.50,slowlog_time_ms_max=20.10
```

`slowlog_count` / `slowlog_time_ms_sum` / `slowlog_time_ms_max` 让"慢日志"和"命令统计"能在同一行对齐，省一次 `SLOWLOG GET` 的关联。

## Memory and Client

| 命令 | 作用 | 注意 |
| :-- | :-- | :-- |
| `MEMORY USAGE key [SAMPLES n]` | 估算单键内存 | 默认抽样 5，`0` 表示全量（大容器会很慢） |
| `MEMORY STATS` | 内存分项 | 含 `dataset.bytes`、`overhead.total` 等 |
| `MEMORY DOCTOR` | 文字诊断 | 给的是启发式结论，不是精确归因 |
| `MEMORY PURGE` | 让 allocator 归还内存 | 只对 jemalloc 有效，且不保证立刻降 RSS |
| `MEMORY MALLOC-STATS` | allocator 内部统计 | 需要编译期支持 |
| `CLIENT LIST [TYPE t] [ID id...]` | 连接清单 | 关注 `age`、`idle`、`qbuf`、`obl`、`cmd` |
| `CLIENT INFO` | 当前连接 | 排查"我自己这条连接"的状态 |
| `CLIENT KILL` | 踢连接 | 先 `CLIENT LIST` 拿 `id`，别按 `ADDR` 批量误杀 |
| `CLIENT NO-EVICT on\|off` | 该连接的数据不被淘汰 | 与 `BLESS` 是两套：一个是连接级，一个是键级 |
| `CLIENT NO-TOUCH on\|off` | 访问不更新 LRU/LFU | 用 `SCAN`/`MONITOR` 类工具时必开，否则把热 key 挤出 |

`CLIENT LIST` 的两个字段最容易误读：`obl`（输出缓冲长度）持续增长说明消费端慢，会撞 `client-output-buffer-limit`；`qbuf` 增长说明客户端在灌命令，通常是 pipeline 过深。

## 8.12 Additions

| 项 | 默认 | 作用 |
| :-- | :-- | :-- |
| `off-cpu-tracking` | `yes` | 采样"进程等 CPU 之外的时间"，给慢日志补 CPU 时间字段，并对事件循环的空转/饥饿告警 |
| `stream-stats` | `no` | 打开 `INFO streams` 的三行分布直方图 |
| `io-threads-client-types` | `all` | 决定哪些客户端类型走 IO 线程 |

`off-cpu-tracking` 不是"多一个计数器"，它改了慢日志的**字段和判读方式**。`SLOWLOG GET` 的条目在 8.12 多出第 9 项：

```
id, timestamp, time in microseconds, arguments array, client IP and port,
client name, total argument count, upper-bound estimate of CPU time in
microseconds
(0 when not measured: blocked, shorter than 10 milliseconds, or
off-cpu-tracking is off)
```

也就是说 `duration`（墙钟）与 `cpu_duration`（CPU 上界）现在是两个数。两者差得越多，这条命令越是在**等**而不是在**算**——这正是 `usec_per_call` 正常但 p99 飙高的解释。

第二个作用是**事件循环级别的告警**：`beforeSleep` 结束时如果主线程 off-CPU 超过阈值，会写一条 WARNING（每秒最多一条，其余折成 `(N more suppressed)`）：

```c
    offCpuLog("Event loop cycle off-CPU%s: took %lldus, %lldus off-CPU, %lld commands, "
              "%ld involuntary / %ld voluntary context switches",
              offCpuLabel(nvcsw, nivcsw), (long long)took, (long long)off,
              cmds, nivcsw, nvcsw);
```

标签的含义由切换类型决定：

```c
static const char *offCpuLabel(long nvcsw, long nivcsw) {
    if (nivcsw && !nvcsw) return " (starvation)";
    if (nvcsw && !nivcsw) return " (blocked)";
    return "";
}
```

只有**非自愿**切换是 `starvation`（被调度器抢走 CPU，常见于容器 CPU 限额被邻居挤占）；只有**自愿**切换是 `blocked`（自己让出，常见于等待锁或 IO）。两者都有则不贴标签。

两个实现细节值得记住：

- **AOF 刷盘时间被显式扣掉**（`excluded_us` 当作 off-CPU 减掉），所以这条告警不会把磁盘慢误报成 CPU 饥饿。
- 阈值下限是 `CPU_STARVATION_MIN_OFFCPU_US`（`10000`，即 10 ms），比这更短的窗口不测量、字段直接留 `0`。
- 计数落在 `INFO stats`：`slow_command_off_cpu_events` 与 `eventloop_off_cpu_events`，适合做趋势图。

`stream-stats` 打开的是 `INFO streams` 段的三行按 db 直方图：`stream_distrib_streams_cgroups`（每个 Stream 的消费组数）、`stream_distrib_cgroups_pel`（每个组的 PEL 长度）、`stream_distrib_cgroups_consumers`（每个组的消费者数）。这三个量是**增量维护**的，不扫全库：

```c
 * commands, module APIs and key lifecycle paths that change one of these
 * properties move the object's sample to its new bin, so nothing is scanned.
 * Enabling at runtime does not rescan either: existing streams and groups are
 * entered when a group write command next touches them, so the rows
 * under-count until then and never over-count; streamUpdateStat() explains
```

所以运行中打开后**只会少算、不会多算**：老 Stream 要等下一次组写命令摸到才会进桶。PEL 那一行尤其有用——它直接暴露"积压的未确认消息有多少"，比逐 Stream `XINFO GROUPS` 快得多。

![监控三层：快照、时序、现场](img/info-sections.svg)

图读法：中间是 `INFO` 的段分类，左边是两层时间线（`SLOWLOG` 看单命令、`LATENCY` 看事件尖峰），右边是现场诊断命令；底部标出 8.12 新增的三个开关各自影响哪一段。

## Big Keys and Hot Keys

前面几节回答的是"整体怎么样"，这一节回答"哪个 key 有问题"。大 key 与热 key 是线上两类最高频的单点故障源，共同点是**`INFO` 的聚合指标看不出来**——它们藏在分布的尾部。

### Big Keys

大 key 指单个 key 的体积或元素数远超同类。它的危害不在读写本身，而在**所有需要"整体处理这个 key"的路径**：

| 路径 | 后果 |
|---|---|
| `DEL` / 过期删除 | 同步释放整块内存，主线程停顿（`UNLINK` + `lazyfree` 可缓解） |
| RDB 序列化 | 单个 key 写盘期间阻塞主线程，`BGSAVE` 的 fork 后写时复制放大 |
| 复制 | 一次 `HGETALL` 大 hash 撑爆 `client-output-buffer-limit`，从节点被踢 |
| 集群迁移 | slot 迁移按 key 搬，大 key 让迁移长时间卡住 |
| 客户端 | 一次拉回几 MB，序列化/反序列化成本打到业务侧 |

判定口径没有官方阈值，工程上按"是否能安全地一次处理完"来定：字符串看 value 字节数（超过几十 KB 就该警惕），集合类看元素数与单元素大小（几千到上万元素是常见警戒线）。真正的判断依据是**这条命令的最坏耗时**，而不是某个固定数字。

发现手段：

| 手段 | 原理 | 代价与限制 |
|---|---|---|
| `redis-cli --bigkeys` | `SCAN` 全库，按类型取"最大的那个" | 采样式，只报每类型 Top1；遍历全库，线上要配 `-i` 限速 |
| `redis-cli --memkeys` | `SCAN` + `MEMORY USAGE` 按内存排序 | 比 `--bigkeys` 准，但慢得多 |
| `MEMORY USAGE key [SAMPLES n]` | 抽样估算单 key 内存 | 集合类默认只抽 5 个元素，需调大 `SAMPLES` |
| `OBJECT ENCODING key` | 看是否已退出紧凑编码 | 只能定性：从 listpack 变成 hashtable/skiplist 就是规模信号 |
| `INFO keysizes` | 全库按 db、按类型的大小直方图 | 8.12 起；增量维护，不扫描全库 |
| 自建脚本 | `SCAN` + `STRLEN`/`HLEN`/`LLEN`/`SCARD`/`ZCARD` 分页筛 | 可控、可告警，但仍是全库遍历 |

`--bigkeys` 的输出按类型分组，8.12 已能识别新增类型：

```text
Biggest string found "str" has 1 bytes
1 vectorsets with 0 ? (25.00% of keys, avg size 0.00)
1 streams with 2 entries (25.00% of keys, avg size 2.00)
2 strings with 2 bytes (50.00% of keys, avg size 1.00)
```

注意它统计的是"每个 key 类型各占多少、平均多大"，`Biggest ... found` 只给每类型一个冠军，**其他大 key 不会被列出**。要完整清单必须自己写 `SCAN` 脚本。

`INFO keysizes` 更接近监控用途，它把每个 key 归到一个大小桶里：

```text
# Keysizes
db0_distrib_strings_sizes:1=2
db0_distrib_streams_items:2=1
```

格式是 `db<N>_distrib_<类型>_<维度>:<桶>=<key 数>`。它的价值是**趋势**：某个桶的计数持续上涨，说明大 key 在变多，不需要逐 key 检查。

治理顺序：**先拆，再异步删，最后考虑 TTL 打散**。

- 拆：大 hash 按字段前缀分桶（`h:{shard}`），大 set/zset 按 ID 哈希取模拆成 N 个 key；
- 异步删：`UNLINK`，并开 `lazyfree-lazy-user-del`、`lazyfree-lazy-expire`，把释放挪到后台线程（见 [io](/docs/CS/DB/Redis/io.md)）；
- TTL 打散：同一批 key 设同一秒过期，会让主动过期循环在一个时间点集中清理，加随机抖动；
- 读：改用 `HSCAN`/`SSCAN`/`ZSCAN` 增量读，不要 `HGETALL`。

### Hot Keys

热 key 指单个 key 的访问量占整体比例过高。它的特殊性在于**集群模式下无法靠加节点解决**——一个 key 只落在一个 slot、一个主节点、一颗 CPU 核上。

与 [cache](/docs/CS/DB/Redis/Cache.md) 里的击穿/穿透不同，热 key 不是"缓存失效"，而是"缓存太好"：所有请求都命中同一个 key，于是压力集中在一个核。

早期做法是 `redis-cli --hotkeys`，它依赖 LFU 计数器，因此**要求 `maxmemory-policy` 是 LFU 系列**：

```text
Error: ERR An LFU maxmemory policy is not selected, access frequency not tracked.
Please note that when switching between policies at runtime LRU and LFU data will take some time to adjust.
```

这条限制让它在"不用淘汰策略"的实例上直接失效。8.6 起 Redis 提供了独立的 `HOTKEYS` 命令族，不依赖淘汰策略：

```shell
HOTKEYS START METRICS 2 CPU NET COUNT 10 DURATION 20
# ... 业务运行 ...
HOTKEYS GET
```

| 参数 | 默认 | 含义 |
|---|---|---|
| `METRICS <1\|2> [CPU] [NET]` | 必填 | 跟踪几个指标；`CPU` 按命令 CPU 时间排序，`NET` 按网络字节排序 |
| `COUNT k` | 10 | Top-K 的 K |
| `DURATION sec` | 0 | 自动停止的时长；0 表示一直跟踪直到 `HOTKEYS STOP` |
| `SAMPLE ratio` | 1 | 采样比例；大于 1 时按 `1/ratio` 抽样，降低开销 |
| `SLOTS count slot...` | 全部 | 只跟踪指定 slot 上的命令，集群里缩小观测面 |

`METRICS` 的数字是**指标个数**而不是 Top-K 数量，写成 `METRICS 5` 会报 `ERR METRICS count must be > 0 and <= 2`。

`HOTKEYS GET` 返回三段内容：

| 段 | 字段 | 用途 |
|---|---|---|
| 会话状态 | `tracking-active`、`sample-ratio`、`selected-slots` | 确认是否真的在跟踪、采样比例是多少 |
| 全局汇总 | `collection-start-time-unix-ms`、`collection-duration-ms`、`total-cpu-time-user-ms`/`sys-ms`、`total-net-bytes` | 分母：同期所有命令的总成本 |
| Top-K 列表 | `by-cpu-time-us`、`by-net-bytes` | 分子：每个热 key 的成本，与全局量对比得占比 |

判定热 key 的关键是**算占比**：某 key 的 `by-cpu-time-us` 除以 `all-commands-all-slots-us`，超过 10% 就足以让单核饱和。只看绝对耗时没有意义——流量小的实例上"最热的 key"可能只值几微秒。

`INFO hotkeys` 只给两个字段（`hotkeys-tracking-active`、`hotkeys-cmd-cpu-time`），适合做"追踪有没有在跑"的开关状态监控，不承载明细。

三种手段的分工：

| 手段 | 数据来源 | 依赖 | 适合 |
|---|---|---|---|
| `HOTKEYS`（8.6+） | 服务端按命令统计 CPU/网络 | 无需淘汰策略；有统计开销 | 主动排查、按 slot 定位 |
| `redis-cli --hotkeys` | LFU 计数器 | 必须是 LFU 策略 | 已开 LFU 的实例顺手看 |
| `OBJECT FREQ key` | 单 key 的 LFU 频次 | 必须是 LFU 策略 | 验证某个 key 是否真的热 |

治理手段按代价排序：

- **本地缓存**：进程内 LRU 挡住绝大部分读，热 key 变成"几乎不访问 Redis"；一致性靠短 TTL 或 Pub/Sub 失效（Redisson 的 `localCache` 就是这条路，见 [Redisson](/docs/CS/DB/Redis/Redisson.md)）；
- **key 打散**：`hotkey:{0..N}` 写 N 份，读时随机取一个——把读流量摊到多个 slot 上，代价是写放大 N 倍且要容忍副本不一致；
- **读写分离**：把热 key 的读打到多个只读副本，前提是能接受复制延迟；
- **限流兜底**：在接入层对单 key 的 QPS 设上限，防止单点拖垮整个实例。

最后一点常被忽略：**热 key 治理要先确认它是不是"业务本来就该热"**。如果是配置、首页榜单这类天然全局热点，正确做法是本地缓存或推送到客户端，而不是在 Redis 侧想办法分摊。

## Troubleshooting

| 症状 | 先看 | 再看 |
| :-- | :-- | :-- |
| 整体变慢 | `INFO stats` 的 `instantaneous_ops_per_sec` + `INFO cpu` | `INFO latencystats` 找 p99 高的命令 |
| 偶发卡顿 | `LATENCY LATEST` | `LATENCY HISTORY <event>` 对齐时间点 |
| 单条命令慢 | `SLOWLOG GET 20` | `cmdstat_*` 的 `usec_per_call` 趋势 |
| 内存涨但 keys 不涨 | `INFO memory` 的碎片率 | `MEMORY DOCTOR` + `MEMORY STATS` |
| 客户端超时 | `CLIENT LIST` 的 `obl`/`qbuf` | `client-output-buffer-limit` 配置 |
| 写被拒 | `INFO persistence` 的 `*_last_*_status` | 磁盘与 `stop-writes-on-bgsave-error` |

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [memory](/docs/CS/DB/Redis/memory.md)
- [io](/docs/CS/DB/Redis/io.md)
- [persist](/docs/CS/DB/Redis/persist.md)
- [server](/docs/CS/DB/Redis/server.md)

## References

1. [INFO command](https://redis.io/docs/latest/commands/info/)
2. [Diagnosing latency issues](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/)
3. [redis/src/server.c](https://github.com/redis/redis/blob/8.12.2/src/server.c)
