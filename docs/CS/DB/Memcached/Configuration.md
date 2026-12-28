## Introduction

Memcached 的配置分为**启动参数**（启动时一次性）和**运行时调优**（通过 `stats` 或 `lru` 命令在线改）。绝大多数场景下，默认参数已经够用，但在极端负载或特殊部署模式下，了解参数含义有助于压测和调优。

配置的第一性问题不是「参数怎么填」，而是 **`-m` 给出的那笔内存账要分给谁**：item 数据、连接缓冲、哈希表、proxy 缓冲全部从同一个上限里出。先把账算清，剩下的参数才有意义。

![图 1. 内存预算怎么分——读法：总条是 `-m`，四段分别被 item、连接、哈希表与预留吃掉；下方三个杠杆对应 `-I`、`-c`、`-t` 的调法，两条边界说明为什么不能把 `-m` 全部给数据。](./img/mc-memory-budget.svg)

## Startup Parameters

所有参数以 `-flag value` 的形式传给 `memcached` 进程。常用的：

### 核心资源

| 参数 | 默认 | 含义 |
| :-- | :-- | :-- |
| `-m N` | 64 | 总内存上限（MB），包含本地缓存 + proxy 开销 |
| `-t N` | 4 | worker 线程数，建议等于 CPU 核心数 |
| `-c N` | 1024 | 最大同时连接数 |
| `-P path` | 无 | PID 文件路径 |

### 网络

| 参数 | 默认 | 含义 |
| :-- | :-- | :-- |
| `-p N` | 11211 | 监听端口 |
| `-l addr` | 0.0.0.0 | 监听地址（只绑 localhost 可以降低安全风险） |
| `-U N` | 11211 | UDP 端口（0 = 关闭） |

### Slab Allocation

| 参数 | 默认 | 含义 |
| :-- | :-- | :-- |
| `-f factor` | 1.25 | 增长因子，相邻 slabclass 的 chunk size 比率 |
| `-n bytes` | 48 | 最小 chunk 大小（8 字节对齐后是 96 字节） |
| `-I bytes` | 1MB | 单个 value 的最大尺寸 |
| `-M` | 无 | 内存耗尽时**不做淘汰**，返回错误（默认会淘汰） |

### 高级 / Modern LRU

| 参数 | 默认 | 含义 |
| :-- | :-- | :-- |
| `-o hot_lru_pct=N` | 20 | HOT 可占该 class 内存的百分比 |
| `-o warm_lru_pct=N` | 40 | WARM 可占该 class 内存的百分比 |
| `-o hot_max_factor=F` | 0.2 | HOT 尾部年龄相对 COLD 尾部年龄的倍数 |
| `-o warm_max_factor=F` | 2.0 | WARM 尾部年龄相对 COLD 尾部年龄的倍数 |
| `-o temp_lru` | 关闭 | 启用 TEMP LRU（配合 `temporary_ttl`） |
| `-o temporary_ttl=N` | 61 | TTL 不超过 N 秒的 item 进 TEMP，仅在 `temp_lru` 开启后生效 |
| `-o lru_crawler` | 关闭 | 打开周期性自动爬行（crawler 线程本身默认已起） |
| `-o lru_crawler_sleep=U` | 100 | 每扫若干项后的休眠微秒数 |
| `-o slab_automove=N` | 1 | slab 自动搬运开关与模式（1 为默认策略；`no_slab_automove` 关闭） |
| `-o slab_automove_ratio=F` | 0.8 | 判定「富余 class」的空闲比例阈值 |
| `-o hashpower=N` | 16 | 哈希表初始规模（桶数 = `1<<N`，运行期仍会自动翻倍） |
| `-o tail_repair_time=N` | 0 | 尾部引用修复等待秒数，0 表示不等待直接跳到下一个 |
| `-o no_modern` | — | 回退 1.4 默认行为（`modern` 在现代版本已是默认，无需显式开启） |

### Proxy

| 参数 | 默认 | 含义 |
| :-- | :-- | :-- |
| `-e file` | 无 | Lua 配置文件路径，启用内建 proxy |

### 安全

| 参数 | 默认 | 含义 |
| :-- | :-- | :-- |
| `-S` | 无 | Unix socket 路径（更安全，仅限本机访问） |
| `-U 0` | — | 关闭 UDP（某些旧版本 Memcached 有 UDP 放大攻击风险） |

## Runtime Tuning

### `lru` Command

```
lru tune 20 40 0.2 2.0        # 顺序：hot% warm% hot_factor warm_factor，hot+warm ≤ 80
lru temp_ttl 30               # 开启 TEMP LRU，TTL ≤ 30s 的 item 进 TEMP
lru mode flat|segmented       # 切换 LRU 模式（要求 maintainer 线程在跑）
lru_crawler enable            # 打开周期性自动爬行
lru_crawler sleep 50          # 每扫若干项后休眠 50 微秒
lru_crawler metadump all      # 导出 item 元信息，排查过期与冷热结构
```

调优的典型场景：

- 发现 HOT 长期超过 20% 但命中率没变化 → 调小 `hot_lru_pct`，让一次性写入更快沉到 COLD。
- WARM 尾部堆着很久没被访问的 item → 调小 `warm_max_factor`，加速老化。
- 有大量 TTL < 30 秒的临时 item → 开启 TEMP LRU。

### Slab Management

```
slabs reassign 3 5                    # 手动把 slabclass 3 的页迁给 slabclass 5
slabs automove 1                      # 运行期改 slab automover 策略
slabs automove_ratio 1.5              # 运行期改富余判定阈值（注意是 ratio，不是 balance）
```

通常 Slab Automover（1.6.6+ 默认开启）已经够用，手动 reassignment 是给运维在极端情况下应急用的。

### `stats` 命令解读

调优的前提是看懂 `stats` 的输出。常用字段：

| 字段 | 含义 |
| :-- | :-- |
| `get_hits` / `get_misses` | 命中/未命中次数，计算命中率 |
| `evictions` | 主动淘汰次数（持续增长说明内存不够或数据量大） |
| `reclaimed` | LRU Crawler 主动回收的过期 item 数 |
| `bytes` | 当前缓存使用的内存（不包括未分配的 slab） |
| `bytes_total` | 总内存上限 `-m` |
| `curr_items` | 当前 item 总数 |
| `curr_connections` | 当前连接数 |
| `cmd_get` / `cmd_set` | GET/SET 命令次数 |
| `lru_hits` | LRU 子队列的命中分布（帮助判断分段是否合理） |

### `stats slabs`

查看各 slabclass 的分布，用于调 `-f` 增长因子：

```
stats slabs
STAT 1:chunk_size 96
STAT 1:chunks_per_page 10922
STAT 1:total_pages 1
STAT 1:total_chunks 10922
STAT 1:used_chunks 5123
STAT 1:free_chunks 5799
STAT 2:chunk_size 120
STAT 2:chunks_per_page 8738
...
```

如果某个 slabclass 的 `used_chunks` 长期接近 `total_chunks`，说明该 size 区间的 item 特别多，增长因子可能需要调大让相邻 slabclass 覆盖更宽的范围。

## Typical Tuning Scenarios

### Web Application Cache（默认够用）

通常 `-m 2048 -t 4` 就够了：2GB 内存、4 个 worker 线程。连接数 `-c 4096` 可以支撑几千个并发连接。

### High Concurrency（多核机器）

如果压测发现 worker 线程饱和（`stats` 里各线程的 `busy` 偏高），把 `-t` 调到 CPU 核心数。线程超过 8 个后，哈希桶锁与段锁的争用会开始显形，可先用 `-o hashpower=20` 把表扩大、降低同锁概率，再考虑用 `stats` 里的 `lru_hits` 判断分段是否失衡。

### Small TTL Items（TEMP LRU）

如果业务有大量 `expire < 60s` 的临时 item，用 `-o temp_lru -o temporary_ttl=30` 让它们直接进 TEMP，不去挤 HOT/WARM；再配 `lru_crawler enable` 加速回收。注意 TEMP 内的 item 不参与 bump，也不流向其它段。

## Links

- [Memcached](/docs/CS/DB/Memcached.md)
- [Eviction](/docs/CS/DB/Memcached/Eviction.md)
- [Commands](/docs/CS/DB/Memcached/Commands.md)
- [Proxy](/docs/CS/DB/Memcached/Proxy.md)

## References

1. `man memcached` — 每个参数的官方说明
2. [Memcached GitHub — doc/protocol.txt](https://github.com/memcached/memcached/blob/master/doc/protocol.txt) — `stats` / `lru` / `slabs` 管理命令的完整输出字段
