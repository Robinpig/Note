# SSDB

> [!IMPORTANT]
> 本文以 SSDB **1.9.9** 为基线。

## Version Baseline

| 版本 | 关键变化 |
| :-- | :-- |
| 1.9.5 | `setbit` / `getbit` 位序改为与 Redis 一致（LSB 为 0） |
| 1.9.6 | 内置 LevelDB 升到 1.20；`SSDB_KEY_LEN_MAX` 同时约束 KV；慢查询按 WARN 级别落日志 |
| 1.9.7 | 运行期 `slaveof` 命令、`hfix` 修复命令；修队列复制丢数据 |
| 1.9.8 | 支持多组 auth 密码、IPv6；新增 `add_slave` / `del_slave`；`hclear` 性能优化 |
| **1.9.9** | 修 binlog 资源泄漏（2020-09-25），此后仅零星文档提交 |

仓库最后一个 tag 是 1.9.9，主干最后一次提交停在 2021-07。有个容易误判的细节：`src/version.h` 里的宏还写着 `1.9.8`，所以 `info` 返回的 `version` 也是 1.9.8 —— 判断线上版本要看 tag 或构建产物，不要只看 `info`。

## Introduction

SSDB 是国人开发、BSD 许可的 NoSQL 服务，定位一句话就能说完：**把 Redis 的协议和常用数据结构，架在 LevelDB 之上**。客户端照旧用 Redis SDK 或 `redis-cli` 连上来，数据却落在磁盘，于是单机容量不再受内存预算约束。

这个"换引擎"的决定，拆开看只有三个动作，但它们决定了后面所有行为差异：

1. **集合类型靠编码合成**。LevelDB 只有单值 KV，hash、zset、queue 都要先摊成多行键值（`h` / `s` / `q` 前缀），再由 SSDB 的编码规则重新拼回集合语义。
2. **写操作被钉在单线程上**。服务端读线程默认 10 个，写线程只有 1 个，源码注释写得很直白——必须为 1，因为部分写操作依赖单线程。Redis 靠单线程天然串行的保证，在这里被显式保留了下来。
3. **复制靠 binlog 重放**。全量阶段按 key 顺序拷贝，增量阶段按自增序号追 binlog，两者拼成一条"永不断流的复制带"。

记住这三条，"为什么 SSDB 上和 Redis 上表现不一样"基本都能落到其中一条。

## Mental Model

| 层 | 承担什么 | 换掉了什么 | 代价落在哪 |
|---|---|---|---|
| 协议层 | 同端口同时说 RESP 与 SSDB 私有协议 | 协议只做"够用"的子集 | 命令语义有近似实现，新特性不跟进 |
| 命令层 | 读多线程、写单线程 | 多核并行写 | 写吞吐上限锁在单核，重写命令会排队 |
| 编码层 | 把集合摊成多行 KV | 原生集合结构 | 范围操作退化为前缀扫描，跨行写入需要事务 |
| 引擎与复制层 | LevelDB 落盘 + binlog 复制 | 内存级稳定延迟 | 延迟受 compaction 与磁盘 IO 影响，从库追不上会 OUT_OF_SYNC |

![图 1. SSDB 的四层账本：读法——先定位这次异常属于哪一层，再决定翻哪一册](./img/ssdb-mental-model.svg)

一句话记法：**协议不对是协议层，写入排队是命令层，范围慢、计数不准是编码层，延迟抖动与复制断流是引擎层**。

## Architecture

`ssdb-server` 是单进程：一个事件循环收包，链接对象按首字节判断是 RESP（`*` 开头）还是私有协议，再把请求投进读池或写池。写池只有一个线程，所以 `incr`、`qpush` 这类"读-改-写"不需要额外加锁；读池十个线程直接读 LevelDB，天然并发。

除主循环外还有三类后台线程：binlog 清理线程、TTL 过期线程、复制线程（往下游推是 BackendSync，往上上游拉是 Slave）。

细节见 [Architecture](/docs/CS/DB/SSDB/Architecture.md)。

## Data Encoding

所有数据按首字节分族：`k` 是 KV，`h` 是 hash 字段、`H` 是 hash 长度，`s` 是 zset 的 score 索引、`z` 是成员索引、`Z` 是长度，`q` 是队列元素、`Q` 是队列计数。zset 的 score 不是浮点，而是带符号位的 8 字节大端整数——这样字典序就等于数值序，范围查可以直接用迭代器。

代价是 zset 每次写入要动两处索引和一处计数，所以源码把这三步裹在一个 `Transaction` 里提交，否则中途失败会留下"成员在、索引不在"的脏数据。

细节见 [Data_Encoding](/docs/CS/DB/SSDB/Data_Encoding.md)。

## Storage

数据目录下有两个 LevelDB 实例：`data/` 存业务数据，`meta/` 存服务自身的账本（比如 KV 允许的 key 区间）。binlog 不存在单独文件里，而是作为 `0x01` 前缀的键混在同一个 `data` 库中，序号大端编码，因此"按序号找下一条"就是一次 seek。

这带来一个运维事实：binlog 和业务数据共享 compaction 与磁盘，写放大是叠加的；也带来一个恢复事实：`ssdb-dump` 拿到的是一份自洽的快照，因为它复制的是同一个库。

细节见 [Storage_Engine](/docs/CS/DB/SSDB/Storage_Engine.md)。

## Replication

复制分两段：**copy 段**从 `h` 前缀扫到 `s` 前缀，把原始键值按逻辑命令（`KSET` / `HSET` / `ZSET` / `QPUSH_BACK`）发给从库，从库走正常写路径重放，于是索引与计数在从库上被重新算出来；**sync 段**按 `seq+1` 逐条追 binlog，缺失就报 `OUT_OF_SYNC` 要求人工重置。

copy 段有个容易忽略的规则：拷贝期间主库新产生的 binlog，若 key 大于当前拷贝游标就直接丢弃——因为游标之后的数据还没扫到，等扫描到时自然带上。源码在这里还留了一句提醒：迭代器只看得到创建之前的写入，所以一旦丢弃过日志，必须重建迭代器。

细节见 [Replication](/docs/CS/DB/SSDB/Replication.md)。

## TTL

TTL 不是引擎能力，而是一个隐藏 zset：`expire` 把"到期毫秒"写成 score，后台线程每 10 毫秒看一次最早到期项，到期就 `del` 业务键并 `zdel` 索引。为了少读盘，进程内还维护一个最多 1000 项的 `fast_keys` 环形缓存。

只有 KV 支持 TTL，hash / zset / queue 没有成员级过期——这是与 Redis 4.0 之后 `HEXPIRE` 一类能力的代际差。

细节见 [TTL](/docs/CS/DB/SSDB/TTL.md)。

## Redis Compatibility

同一个端口既能被 `redis-cli` 用，也能被 SSDB 自己的 SDK 用：首字节是 `*` 就按 RESP 解析，否则按私有文本协议。RESP 侧靠一张命令表做翻译，翻译策略分 `AUTO`（命令同名直通）与若干特化策略（`zadd` → `multi_zset`、`setex` → `setx`、`zrangebyscore` → `zscan`、`lpush` → `qpush_front`）。

兼容的边界要记清楚：只有 KV / hash / zset / queue 四类，没有 set、没有 stream、没有 Lua、没有多库 `SELECT`、没有 Cluster。拿 Redis 客户端连上来能跑，不等于 Redis 的语义都在。

细节见 [Redis_Compat](/docs/CS/DB/SSDB/Redis_Compat.md)。

## Comparison

| 维度 | SSDB 1.9.9 | Pika 3.5.7 | Redis / Valkey | Dragonfly |
| :-- | :-- | :-- | :-- | :-- |
| 引擎 | LevelDB 1.20（内置改造版） | RocksDB | 内存 + RDB/AOF | 内存（share-nothing 多线程） |
| 容量 | 磁盘，可远超内存 | 磁盘，可远超内存 | 受内存约束 | 受内存约束 |
| 线程模型 | 读 10 / 写 1 | 网络线程 + 按 key 分派的 worker | 单线程命令（IO 多线程） | 多线程分片 |
| 数据结构 | KV / hash / zset / queue | 五类 + 部分新结构 | 全量 | 全量 |
| 复制 | binlog 重放 + 按 key 全量 | binlog + 全量同步 | 命令流 + 快照 | 主从 + 快照 |
| 集群 | 无，靠客户端分片 | 无官方 Cluster | Cluster / Sentinel | 无 Cluster |
| 活跃度 | 2021 年后基本停更 | 活跃 | 活跃 | 活跃 |

选型判断很短：要"用 Redis 的接口装下远超内存的数据"，且能接受停更与弱事务，SSDB 仍是最轻的一档；要长期维护、要 Cluster、要更多结构，去 Pika 或直接上 Redis 系。与纯内存路线的 [Dragonfly](/docs/CS/DB/Dragonfly/Dragonfly.md) 不是替代关系，是两条不同的取舍。

## Facts Worth Knowing

| 事实 | 影响 |
| :-- | :-- |
| 写线程固定为 1，源码注明"必须为 1" | 写吞吐上限是单核，`incr` / `qpush` 正确性正依赖这一点 |
| zset 的 score 是 int64，不是 double | 小数分数会被截断，Redis 的 `1.5` 在 SSDB 里存不下原值 |
| 一次 zset 写要动三处键（成员、score 索引、计数） | 必须靠 `Transaction` 保证打包提交，否则索引与数据会漂移 |
| binlog 与业务数据同库 | 备份、compaction、磁盘占用都绑在一起 |
| binlog 容量默认 2000 万条，但 debug 构建只有 1 万 | 从库落后超过容量会 `OUT_OF_SYNC`，只能重做全量 |
| `SSDB_KEY_LEN_MAX` 为 255 字节，KV 也受限 | 长 key 会被直接拒绝，返回的是 `ok 0` 而不是报错 |
| 只有 KV 有 TTL | 想给 hash / zset 做过期，得业务自己挂一张索引 |
| `info` 的 version 取自 `version.h` | 1.9.9 的包会自报 1.9.8，别拿它当版本判据 |

## Reading Path

| 你想搞清楚 | 翻这一册 |
| :-- | :-- |
| 一个请求从 socket 到磁盘经过了哪些线程 | [Architecture](/docs/CS/DB/SSDB/Architecture.md) |
| 为什么 `zrange` 能按分数扫、为什么 `zrank` 很慢 | [Data_Encoding](/docs/CS/DB/SSDB/Data_Encoding.md) |
| 数据目录里都是什么、怎么调 compaction | [Storage_Engine](/docs/CS/DB/SSDB/Storage_Engine.md) |
| 主从怎么全量、断流后为什么只能重建 | [Replication](/docs/CS/DB/SSDB/Replication.md) |
| `expire` 到底做了什么、为什么只支持 KV | [TTL](/docs/CS/DB/SSDB/TTL.md) |
| `redis-cli` 连上来哪些命令能用、语义差在哪 | [Redis_Compat](/docs/CS/DB/SSDB/Redis_Compat.md) |
| 怎么起、怎么备份、怎么排障 | [Operations](/docs/CS/DB/SSDB/Operations.md) |

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [Pika](/docs/CS/DB/Pika/Pika.md)
- [Valkey](/docs/CS/DB/Valkey/Valkey.md)
- [Dragonfly](/docs/CS/DB/Dragonfly/Dragonfly.md)
- [LevelDB](/docs/CS/DB/LevelDB/LevelDB.md)
- [LSM](/docs/CS/Algorithms/tree/LSM.md)
- [DataBases](/docs/CS/DB/DB.md)

## References

1. [SSDB 源码仓库](https://github.com/ideawu/ssdb)
2. [SSDB 官方文档](https://ssdb.io/docs/)
