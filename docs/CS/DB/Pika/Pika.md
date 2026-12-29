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

### Thread Model

Pika 的线程结构要回答一个问题：Redis 靠单线程天然保证「同 key 命令串行」，多线程之后这个保证从哪来？答案是 **key 亲和分派**——网络线程收到命令后按 key 算出一个目标 worker，同 key 的命令永远落到同一个 worker 上顺序执行；跨 key 命令（`mget`、`mset`、事务）则按规则拆开或串行化，代价是会失去部分原子语义。

| 角色 | 干什么 | 出问题时的表象 |
|---|---|---|
| 网络线程 | 监听、收包、解析 RESP、回包 | 连接数高但 CPU 不满，延迟在排队 |
| worker 线程 | 执行命令、访问 Nemo 与 RocksDB | 某些 key 延迟高、CPU 单核打满 |
| 线程池 | 后台任务：落盘、compaction 相关、全量同步 | 磁盘 util 冲高、延迟抖动周期性出现 |

判据很实用：**单核打满看 worker 分派是否倾斜；全局延迟抬升但 CPU 不满看磁盘；只有某类管理命令后才卡顿，看主线程是否被占用**。3.5 起管理命令被移出主线程，正是为最后一条准备的——一条耗时的 `info` 或 `compact` 不再卡住全局。

### Read Path

读请求在 Pika 上有三条落点，延迟量级依次上升：

1. **点查缓存命中**：直接返回，不进 RocksDB。3.5.2 起支持 `get` / `hget` 这类点查的热数据缓存。
2. **RTC 命中**：3.5.5 引入的 RTC 模型允许网络线程直接处理读请求（命中缓存即回包），省掉「交给 worker」这一步；官方给出的数据是高并发下 `get` QPS 提升约 50%、P99 压到 2.4ms 以内。
3. **未命中**：交给 worker 读 RocksDB，可能触发 Bloom 过滤、block cache、乃至磁盘读。

代价在一致性边界：缓存失效、TTL 过期与主从切换之间存在窗口，命中缓存读到的是「略旧的值」。这也是 Pika 与 Redis 的根本取舍——Redis 数据全在内存、天然一致；Pika 用磁盘换容量，就必须用缓存换延迟。批量查询是另一条线：3.5.3/3.5.4 修完点查缓存的问题后，v4.0 补上了 `mget` 的批量缓存，记录未命中的 key 再回 DB 查，避免批量请求整体退化为全磁盘读。

### Write Path

写路径的骨架是 **先落 RocksDB，再写 binlog**：worker 执行命令把变更写进 RocksDB（memtable + WAL），随后变更以命令形式追加到 binlog 文件并更新索引。binlog 是主从同步的唯一输入，所以「写成功但 binlog 没写」这个顺序不能出现。

由此有两个运维含义：binlog 写不动会反压写请求（磁盘满、IO 打满时表现为写延迟飙升）；binlog 被清理得太快会让从库只能走全量同步。

### Storage Engines

3.x 的结构是**一个 DB 对应一个 RocksDB 实例**，容量与 QPS 都压在单实例上。v4.0 的第三代存储引擎 Floyd 允许一个 DB 挂多个 RocksDB 实例，按 key 的哈希值分配——目的很直接：缩小单实例的空间放大与读放大，并把 compaction 抖动分散到多个实例。

代价同样直接：跨实例的操作变复杂。`SCAN` 要在多实例间合并，多 key 事务与范围查询的边界更窄。这也解释了为什么 3.5 仍是长期维护分支：多数生产负载的点查特性用不上 Floyd，而更在意稳定与兼容。

### Memory and Buffers

Pika 的内存账本主要有三块，和 Redis 完全不同：

| 内存块 | 作用 | 超配后果 |
|---|---|---|
| RocksDB block cache | 缓存数据块，命中则免磁盘读 | 挤占 write buffer，写放大变严重 |
| write buffer / memtable | 承接写入，满了落 L0 | 落盘频繁、L0 文件堆积 |
| 连接与命令缓冲 | 每个连接一份 | 连接数暴涨时内存与 FD 同时吃紧 |

三者此消彼长，所以调 `write-buffer-size` 这类参数时不能只看单项指标。v3.5.7 修掉了一个 `write-buffer-size` 数值溢出问题——它属于「参数被配成极端值后行为不可预期」的一类，升级时值得核对配置。

### Failure Modes

| 表象 | 更可能的层 | 先看什么 |
|---|---|---|
| 整体延迟抬升、CPU 不满 | 磁盘 | 磁盘 util、compaction 是否在进行、全量同步是否在跑 |
| 部分 key 慢、单核打满 | 分派倾斜或大 key | 慢日志里的 key 分布、大 key 分析结果 |
| 写延迟突增 | binlog 阻塞 | 磁盘剩余空间、binlog 写入耗时 |
| 命令整体卡住一段时间 | 主线程被管理命令占用 | 是否刚执行过 `info` / `compact` 等 |
| 从库延迟持续增长 | 复制链路 | binlog 偏移差、从库 IO 是否被限速机制拖住 |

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
| 同 key 串行是怎么保证的、延迟为什么先看磁盘 | [Architecture](#architecture) |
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
