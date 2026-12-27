# Pika

> [!IMPORTANT]
> 本文以 PikiwiDB(Pika) **v3.5.7**（2026-06-18，3.5 长期维护分支）为基线，涉及引擎结构差异时对照 **v4.0.0**（Floyd 引擎）。

## Introduction

Pika 是 360 开源的、用 C++ 写的 Redis 协议兼容数据库：对外说 RESP、对内把数据落到 RocksDB。它要解决的问题很朴素——Redis 的数据必须全在内存里，而很多业务的键值数据量远超内存预算，且多数访问是冷数据。于是 Pika 把"内存数据库"换成了"磁盘数据库 + 缓存"，用一层 RocksDB 承担容量，用一层缓存承担延迟。

这个替换带来三处必须理解的结构差异，它们决定了 Pika 能不能直接顶替 Redis：

1. **集合类型不再原生存在**。RocksDB 只有单值键值对，Redis 的 hash/list/set/zset 必须先编码成多行 KV，这层编码由 Nemo 模块承担。
2. **单线程模型换成了多线程**。Redis 靠单线程保证同 key 串行，Pika 必须自己把同 key 命令钉在同一个线程上。
3. **复制从"内存快照 + 命令流"换成了"文件同步 + binlog"**。全量靠文件搬运，增量靠写命令日志重放。

记住这三条，后面所有"为什么 Pika 上和 Redis 上表现不一样"的问题都能归到其中一条。

## Mental Model

Pika 的工程取舍可以用一张四层表概括，每层都对应一次"拿什么换什么"：

| 层 | 承担什么 | 换掉了什么 | 代价落在哪 |
|---|---|---|---|
| 协议层 | RESP 兼容，客户端零改动 | Redis 原生命令语义的完整性 | 少数命令近似实现或代价更高（scan、大 key 操作） |
| 线程层 | 多核并行处理命令 | 单线程天然的同 key 串行 | 需要按 key 分派到固定 worker |
| 编码层 | 把集合类型映射成多行 KV | 原生集合结构与原子范围操作 | 范围读变成前缀扫描 |
| 存储层 | RocksDB 落盘 + 缓存加速 | 纯内存的稳定低延迟 | 延迟受 compaction 与磁盘 IO 影响 |

![图 1. Pika 的线程账本：读法——先问这个请求走缓存还是走 RocksDB，再问它落在哪个 worker 上](./img/pika-architecture.svg)

图中值得先记住的是两条读路径：点查缓存与 RTC 让一部分读根本不进 RocksDB，而一旦没命中，代价立刻从"内存访问"跳到"可能触发磁盘读"。缓存在这里不是优化项，而是 Pika 能把 P99 压到可接受区间的必要结构。

## Architecture

线程分工是 Pika 与 Redis 差异最直观的地方。Redis 只有一个事件循环，所有命令串行执行；Pika 有网络线程收包、有 worker 线程执行命令、有线程池承担后台任务，而命令必须按 key 归到固定 worker，否则两个客户端并发改同一个 hash 会写出互相覆盖的结果。

这也解释了 Pika 排障里最常见的一次误判：看到延迟升高就去看 CPU，结果 CPU 不满——因为瓶颈在磁盘（compaction、全量同步）或者被某条管理命令卡住了主线程。3.5 起管理命令被移出主线程，正是为了避免一条耗时的 `info` 或 `compact` 卡住全局。

细节见 [Architecture](/docs/CS/DB/Pika/Architecture.md)。

## Storage Model

Nemo 的编码是 Pika 兼容性的核心，也是它性能特征的来源。元数据 key 记类型与元素个数，成员 key 记实际内容：`hlen` 读元数据即可，不必数成员；`LRANGE` 则要按编码好的下标前缀做一次迭代。

由此产生三个"看起来兼容、实际不同"的地方：`SCAN` 需要跨越前缀与类型做全量遍历；TTL 过期不是到点删除，而是等后台 compaction 过滤，所以空间不会立刻释放；单个大 key 无法拆分，读它就是一次长迭代。3.5.7 引入的 BigKey Analyzer 直接分析 RocksDB 数据文件，就是为第三点准备的离线工具。

细节见 [Storage_Model](/docs/CS/DB/Pika/Storage_Model.md)。

## Replication

Pika 的复制是"binlog 是唯一真相"：主库先写 RocksDB 再追加 binlog，从库按偏移增量重放；落后太多或 binlog 已被清理，就只能走文件级全量同步。

与 Redis 一样默认异步，所以切换时"丢多少"取决于 binlog 落后多少。Sentinel 兼容解决的是"谁判活、谁改配置"，不解决"数据丢不丢"。跨版本迁移用官方热迁工具（3.2.2 / 3.3.6 / 3.5 / 4.0 互通），它像一个特殊从库，边同步边转发给目标。

细节见 [Replication](/docs/CS/DB/Pika/Replication.md)。

## Operations

Pika 的问题几乎都不在 CPU 上。四个高频场景：大 key（无法拆分）、空间放大（删除不立刻释放）、磁盘打满（全量同步与 compaction 冲高）、单实例上限（3.x 一个 DB 一个 RocksDB）。对应的手段是离线大 key 分析、限速（`rate-limiter-mode` 与 `throttle-bytes-per-second`）、监控接入（Pika-Exporter）、以及"加实例 + 客户端分片"的扩容路线。

细节见 [Operations](/docs/CS/DB/Pika/Operations.md)。

## Comparison

| 维度 | Redis | Pika（3.5.7） | Pika（4.0，Floyd） | SSDB |
|---|---|---|---|---|
| 数据位置 | 全内存 | 磁盘 + 缓存 | 磁盘 + 缓存 | 磁盘（LevelDB） |
| 单实例容量 | 受内存限制 | 受磁盘限制 | 受磁盘限制，多实例分摊 | 受磁盘限制 |
| 集合类型 | 原生结构 | Nemo 编码成多行 KV | 同左 | 有限（无原生 hash 之外的高级结构） |
| 复制 | 快照 + 命令流 | binlog + 文件全量 | 同左 | 主从复制 |
| 同 key 并发 | 单线程天然串行 | 按 key 分派 worker | 同左 | 单线程 |
| 典型场景 | 缓存、低延迟热数据 | 大容量冷热混合 KV | 大容量、需分摊单实例瓶颈 | 轻量嵌入式风格 KV 服务 |

选型时问三个问题就够了：数据量能否装进内存（能就别用 Pika）；读写是否以点查为主（大量范围 scan 与多 key 事务会撞上编码边界）；能否接受"延迟取决于磁盘"这一前提。

## Reading Path

| 想解决的问题 | 读哪一页 |
|---|---|
| Pika 为什么能兼容 Redis，兼容到什么程度 | 本页 Introduction 与 Storage_Model |
| 同 key 串行是怎么保证的、延迟为什么先看磁盘 | [Architecture](/docs/CS/DB/Pika/Architecture.md) |
| 集合类型怎么落盘、scan 与大 key 为什么慢 | [Storage_Model](/docs/CS/DB/Pika/Storage_Model.md) |
| 主从怎么同步、切换会丢多少 | [Replication](/docs/CS/DB/Pika/Replication.md) |
| 大 key、空间放大、限速、扩容怎么处理 | [Operations](/docs/CS/DB/Pika/Operations.md) |

## Links

- [DataBases](/docs/CS/DB/DB.md?id=mysql)
- [Redis](/docs/CS/DB/Redis/Redis.md)
- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [SSDB](/docs/CS/DB/SSDB/SSDB.md)

## References

1. [OpenAtomFoundation/pikiwidb](https://github.com/OpenAtomFoundation/pikiwidb)
2. [PikiwiDB 官方博客](https://pikiwidb.com/blog/)
3. [PikiwiDB(Pika) v3.5.7 发布说明](https://www.modb.pro/db/2123679612996784128)
4. [What's new in PikiwiDB(Pika) v4.0.0](https://segmentfault.com/a/1190000045045478)
5. [PikiwiDB(Pika) 全版本热迁工具](https://www.modb.pro/db/2044687542935711744)
