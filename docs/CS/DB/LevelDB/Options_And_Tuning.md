> [!IMPORTANT]
> 本篇默认值与钳制区间取 LevelDB **1.23**（tag `1.23`，commit `99b3c03`）。

## Introduction

LevelDB 的可调性可以一句话概括：**`Options` 里有 14 个字段，其中 4 个会被静默钳制，几何与限速一个都不能改。**

所以「调 LevelDB」不是调性能曲线，而是确认自己的负载能不能被这套固定几何接受。本篇把三件事分清楚：**能改什么**、**改了会被改成什么**、**改不动的在哪里**。

![图 1. 可调与不可调的分界：读法——14 个字段里真正影响行为的只有 8 个，4 个会被构造函数静默改写到钳制区间；层数、层预算、限速阈值与块格式常数全部编译期固定](./img/leveldb-options.svg)

## The Fourteen Fields

`Options`（`include/leveldb/options.h`）的全部字段与默认值：

| 字段 | 默认 | 作用 | 改它的实际效果 |
| :--- | :--- | :--- | :--- |
| `create_if_missing` | `false` | 库不存在时是否新建 | 生产环境一般保持 false，避免拼错路径静默建库 |
| `error_if_exists` | `false` | 库已存在时报错 | 测试用，防止复用脏目录 |
| `paranoid_checks` | `false` | 后台错误是否升级为拒绝打开 | 打开时仍校验 CRC，只是不因此中止 |
| `env` | `Env::Default()` | 文件与线程抽象 | 换实现即换 IO（内存文件系统、限速包装） |
| `info_log` | `nullptr` | 人读日志 | 空则自动在库目录建 `LOG` |
| `write_buffer_size` | 4 MB | memtable 冻结阈值 | 直接决定内存峰值（×2）与 L0 文件粒度 |
| `max_open_files` | 1000 | 表缓存容量（减 10） | 只影响句柄缓存，不影响块缓存 |
| `block_cache` | `nullptr` → 8 MB LRU | 数据块缓存 | 空则自动建 8 MB、16 分片 |
| `block_size` | 4 KiB | 数据块目标大小 | 影响索引体积与块内扫描长度 |
| `block_restart_interval` | 16 | 前缀压缩的 restart 间隔 | 越大压缩率越高、块内 seek 越贵 |
| `max_file_size` | 2 MB | 输出文件目标大小 | 影响压实粒度与写放大 |
| `compression` | `kSnappyCompression` | 块压缩算法 | 未链接 snappy 时静默退化为不压缩 |
| `reuse_logs` | `false`（EXPERIMENTAL） | 恢复时复用最后一个日志 | 省一次 flush，但语义未完全验证 |
| `filter_policy` | `nullptr` | 布隆过滤器策略 | 默认**不建过滤器**，深层读放大最高 |

另有一个 `comparator` 字段：它由 `DBImpl` 用 `InternalKeyComparator` 包装后替换，用户改了也会被覆盖（只保留 user comparator 语义）。

## Silently Clipped

`SanitizeOptions` 会**静默**改写四个字段——不报错、不告警，只在 `LOG` 里看不出来：

| 字段 | 钳制区间 | 越界后果 |
| :--- | :--- | :--- |
| `max_open_files` | `[64 + 10, 50000]` = `[74, 50000]` | 设 50 会被抬到 74；设 100000 会压到 50000 |
| `write_buffer_size` | `[64 KiB, 1 GiB]` | 设 16 KB 会被抬到 64 KiB |
| `max_file_size` | `[1 MiB, 1 GiB]` | 设 512 KB 会被抬到 1 MiB |
| `block_size` | `[1 KiB, 4 MiB]` | 设 8 MB 会压到 4 MiB |

「静默」是最容易误导人的地方：你以为设了 512 KB 的小文件，实际是 1 MB——而 `MaxGrandParentOverlapBytes = 10 × max_file_size`、`ExpandedCompactionByteSizeLimit = 25 × max_file_size` 都跟着这个**被改写后**的值走。

`filter_policy` 还有一层包装：构造时被换成 `InternalFilterPolicy`，把内部键的 8 字节尾剥掉再交给用户策略——所以自定义策略只看得到 user key，不需要理解内部键。

## Not Tunable

下面这些是硬编码的，改不了，只能接受：

| 项 | 值 | 影响 |
| :--- | :--- | :--- |
| 层数 | 7（L0..L6） | 读放大上界、写放大系数 |
| 层预算 | L1 10 MB，每层 ×10 至 L6 1 TB | 单层容量与磁盘规模的匹配 |
| L0 触发/减速/停写 | 4 / 8 / 12 个文件 | 写限速与写放大的平衡点 |
| flush 下沉上限 | `kMaxMemCompactLevel = 2` | flush 最多直接落到 L2 |
| 跳表高度与分支 | `kMaxHeight = 12`、`kBranching = 4` | memtable 查找复杂度 |
| WAL 块大小 | 32 KiB | 日志碎片与读放大 |
| 过滤块粒度 | 2 KiB（`kFilterBaseLg = 11`） | 过滤器内存与假阳性的折中 |
| 块缓存分片 | 16（`kNumShardBits = 4`） | 每片容量与并发 |
| 表缓存保留名额 | 10 | `max_open_files` 的实际可用量 |
| 读采样周期 | 1 MiB（`kReadBytesPeriod`） | seek 压实的敏感度 |

这张表就是 LevelDB 与 RocksDB 的根本差异：后者把每一行都变成了字段，而这里它们只是 `namespace config` 里的常量。

## What Each Knob Costs

把 8 个真正有效的旋钮放在一起看，改动都是「一换一」，没有免费的：

| 旋钮 | 调大得到 | 同时付出 |
| :--- | :--- | :--- |
| `write_buffer_size` | 更少 flush、更大 L0 文件、更高顺序写吞吐 | 内存峰值翻倍、崩溃恢复要回放更多日志 |
| `max_file_size` | 压实粒度变大、写放大下降 | 单文件读放大上升、trivial move 更难触发 |
| `block_size` | 索引更小、块数更少 | 块内线性扫描更长、缓存以更大单位消耗 |
| `block_restart_interval` | 前缀压缩率更高、文件更小 | 块内 `Seek` 的线性段更长、`Prev` 更贵 |
| `max_open_files` | 更多句柄命中、少 open | 进程 fd 占用上升，收益在块缓存面前有限 |
| `block_cache` | 更多块命中 | 常驻内存；超过工作集后几乎无收益 |
| `filter_policy` | 深层未命中读放大骤降（10 bits/key ≈ 0.84%） | 每键约 1.25 字节内存、写时多算哈希 |
| `compression` | 磁盘占用与 IO 下降 | CPU 上升；关掉则磁盘与 IO 全涨 |

## Three Reference Setups

按负载给出三组保守配置，都是「先不改几何、只动这几个旋钮」：

| 场景 | 配置要点 | 理由 |
| :--- | :--- | :--- |
| 小内存嵌入式（< 64 MB） | `write_buffer_size = 1 MB`、`block_cache = 2 MB`、`max_open_files = 100`、开 `filter_policy` | 先把驻留内存压住；过滤器是最便宜的读放大补偿 |
| 读密集（点查为主） | `filter_policy` 必开（10 bits/key）、`block_cache = 64 MB`、`block_size = 4 KiB` 不动 | 读放大来自层数，过滤器直接削掉「读进去发现没有」的部分 |
| 写密集（批量导入） | `write_buffer_size = 16~32 MB`、`max_file_size = 4~8 MB`、`compression = kNoCompression` 可选 | 用更大的批与文件换吞吐；关压缩换 CPU，磁盘要够 |

三组共同点：**都没碰层数与限速**，因为碰不了。

## Observability Limits

LevelDB 没有 `Statistics`、没有 `GetProperty`、没有每层字节数查询：

| 想看什么 | 只能怎么得到 |
| :--- | :--- |
| 层内文件数 | 数库目录的 `.ldb` 文件名（不含层信息） |
| 压实进度 | 读 `LOG` 里的 `Compacting` / `Moved` / `Compaction error` 行 |
| 写限速是否发生 | `LOG` 没有直接记录，只能通过写延迟毛刺推断 |
| 缓存命中率 | 无接口；只能通过读延迟间接判断 |
| 空间放大 | 目录总大小 ÷ 逻辑数据量，靠外部估算 |

这也是「LevelDB 适合做底座、不适合做运维对象」的原因：它把可观测性一并省略了。

## Pitfalls

- **以为设了 `max_file_size = 512 KB` 就生效**：会被抬到 1 MiB，且 grandparent 阈值跟着变 10 MB。
- **以为 `block_cache = nullptr` 是不缓存**：会**自动创建** 8 MB LRU；要真的关缓存需显式传一个容量为 0 的缓存。
- **以为 `compression` 设了就一定压缩**：构建时未链接 snappy，压缩会静默退化为不压缩，磁盘悄悄变大。
- **把 `write_buffer_size` 调到 1 GiB 想「一次写完」**：会被钳到 1 GiB 上限，且恢复时要回放整段日志，崩溃后启动可能以分钟计。
- **以为 `reuse_logs` 是稳定特性**：头文件标注 EXPERIMENTAL，默认关闭，不建议生产开启。

## Links

- [LevelDB](/docs/CS/DB/LevelDB/LevelDB.md)
- [Write_Path](/docs/CS/DB/LevelDB/Write_Path.md)
- [Table_Format](/docs/CS/DB/LevelDB/Table_Format.md)
- [Cache_And_TableCache](/docs/CS/DB/LevelDB/Cache_And_TableCache.md)
- [Versions_and_Compaction](/docs/CS/DB/LevelDB/Versions_and_Compaction.md)
- [BloomFilter](/docs/CS/DB/LevelDB/BloomFilter.md)

## References

- 源码：`include/leveldb/options.h`、`db/db_impl.cc`（`SanitizeOptions`）、`db/dbformat.h`（`namespace config`）、`db/version_set.cc`（`MaxBytesForLevel` 等）（v1.23）
- 设计文档：`doc/impl.md`
