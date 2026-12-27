> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

每张 SST 都自带一份**自描述头**：`TableProperties`。它在建表时由写入线程攒出来，跟数据块一起落盘，之后三处都会用到它：

- **读路径**：决定「这张表值不值得打开」——`ReadOptions::table_filter` 就是拿它做判断；
- **压实**：条目数、墓碑数、区间墓碑数、压缩估算值，都是挑文件与选策略的输入；
- **观测与运维**：`OnTableFileCreated` 直接把整份属性交出来，`sst_dump` / `GetPropertiesOfAllTables` 读的也是它。

它由三类来源拼成：库内直接填、属性收集器填、配置与身份回填。理解这三类的分工，比记住字段名更重要。

![图 1. TableProperties 的三类来源与四组字段：读法——上半是「谁往这份头里写字」，中间是字段按用途分组，下半是收集器链与读侧的两种用法](./img/rocksdb-table-props.svg)

## Three Sources

| 来源 | 典型字段 | 谁来写 |
| :--- | :--- | :--- |
| 库内直接填 | 尺寸、块数、条目数、`oldest_key_time` / `newest_key_time`、`file_creation_time` | 建表器的 `Add()` 与 `Finish()` |
| 属性收集器填 | `user_collected_properties`（自定义键值）、`num_deletions` 这类派生统计 | 收集器链，每个建表线程一套 |
| 配置与身份回填 | `db_id`、`db_session_id`、`db_host_id`、`column_family_id/name`、`comparator_name`、`merge_operator_name`、`prefix_extractor_name`、`compression_name` / `compression_options` | 建表时按当前 `Options` 拷贝 |

身份这一组有两个特殊字段：

- `orig_file_number`：0 表示未知；**与 `db_session_id` 组合起来才能唯一确定一个文件**。跨库搬文件时，这两个字段是判断「是不是同一个文件」的唯一依据；
- `db_session_id` 每次打开库都会变，所以「同一路径的同一文件号」在不同 session 下不是同一份历史。

## Fields by Purpose

| 组 | 字段（节选） | 用来看什么 |
| :--- | :--- | :--- |
| 规模与结构 | `data_size`、`uncompressed_data_size`、`index_size`、`index_partitions`、`top_level_index_size`、`filter_size`、`num_data_blocks`、`num_uniform_blocks`、`num_entries`、`num_filter_entries` | 一张表有多大、索引分几级、过滤器花了多少空间 |
| 内容成分 | `num_deletions`、`num_merge_operands`、`num_range_deletions` | 这张表「有多少是垃圾」——压实挑文件的核心输入 |
| 时间轴 | `oldest_key_time`、`newest_key_time`、`file_creation_time` | TTL、周期性压实、摄入拒收（`reject_too_old_file`）都看这些 |
| 版本与压缩决策 | `key_largest_seqno` / `key_smallest_seqno`、`lsm_info_at_creation`、`slow_compression_estimated_data_size` / `fast_compression_estimated_data_size`、`tail_start_offset` | 能不能跳过、值不值得换压缩 |

几个必须知道「有哨兵值」的字段：

- `key_largest_seqno` 与 `key_smallest_seqno` 的哨兵是 `UINT64_MAX`，配 `HasKeyLargestSeqno()` / `HasKeySmallestSeqno()` 判断是否真的有值；
- `user_defined_timestamps_persisted` 默认 1（true）：这张表里的时间戳是否被保留，读取方据此决定怎么解释 key；
- `format_version`、`data_block_restart_interval`、`index_block_restart_interval`、`separate_key_value_in_data_block`、`index_key_is_user_key`、`index_value_is_delta_encoded`、`udi_is_primary_index`、`standard_index_is_stub`：这些是**读取方的兼容开关**，决定按哪种布局解析索引与数据块。

### lsm_info_at_creation

这是一个压进 `uint64` 的小结构，用 `LsmInfoAtCreation` 解码，三种状态：

| 状态 | 含义 |
| :--- | :--- |
| `kUnknown` | 什么都没记（例如老版本 RocksDB 写的文件） |
| `kApplicable` | 建表时有明确的 LSM 位置：`level_at_creation` 与 `is_bottommost` 有效 |
| `kNotApplicable` | 文件没有 LSM 位置（`SstFileWriter` 产物、外部文件等） |

`level_at_creation` 用 `kUnknownLevel = -1` 表示「位置适用但层未知」（典型是 repair 出来的文件）。编码留了保留位，解码时会忽略不认识的位置，所以将来可以扩展。

这个字段解决了一个长期含糊的问题：**「这张表是不是底层」在读取时只能靠当前 `Version` 推断，而文件被搬来搬去后这个推断会失真**。建表时记下来，之后就不会变。

## Collector Chain

属性收集器是「建表线程里逐个喂键」的回调链，内部接口分两层：

| 层 | 接口 |
| :--- | :--- |
| 工厂 | `InternalTblPropCollFactory::CreateInternalTblPropColl(cf_id, level_at_creation, num_levels, threshold)`，**必须线程安全** |
| 收集器 | `InternalAdd(key, value, file_size)`、`BlockAdd(uncomp_bytes, compressed_fast, compressed_slow)`、`Finish(user_props)`、`NeedCompact()`、`GetReadableProperties()` |

用户面是同一套思路的另一层皮：`TablePropertiesCollectorFactory` 的 `Context` 带 `level_at_creation`（未知为 `kUnknownLevelAtCreation`），`TablePropertiesCollector` 实现 `AddUserKey` / `Finish` / `Name`，并通过 `NeedCompact()` 表达「这张表该压了」。

内置的两个收集器：

| 收集器 | 触发条件 |
| :--- | :--- |
| `CompactOnDeletionCollectorFactory(N, D, ratio, min_file_size)` | 任意 N 条连续条目里出现 D 条墓碑，或全文件墓碑占比 ≥ `ratio`，就标记需压实 |
| `CompactForTieringCollectorFactory` | 面向分层/分级存储的温度迁移标记 |

`N` 设为 0 等于关掉「按窗口触发」；`deletion_ratio <= 0` 或 `> 1` 等于关掉「按比例触发」；`min_file_size` 让太小的文件不被标记（文件大小本身是估算值，头文件对此有明确的不精确性说明）。

收集器的成本必须算清楚：它在**建表热路径**上逐键调用。任何「每键都做一次字符串拼接 / 查表 / 加锁」的收集器，都会把写放大变成 CPU 放大。

## Read-Side Uses

属性在读取侧只有两种用法，但都很关键：

| 用法 | 机制 |
| :--- | :--- |
| 跳表 | `ReadOptions::table_filter`：回调拿到每张表的属性，返回 false 就不扫。只影响迭代器，不影响点查 |
| 决定要不要建区间墓碑迭代器 | `num_range_deletions` 为 0 时，这张表不需要区间墓碑迭代器，整段逻辑可以跳过 |

还有一组「语义指纹」服务于兼容判断：`comparator_name`、`merge_operator_name`、`prefix_extractor_name`、`filter_policy_name`。迁移、导入、跨库拷贝文件时，这些名字对不上就意味着「不能用同一套语义解释这份数据」——这也是外部 SST 摄入会做兼容性检查的一部分依据。

## 11.x 的变化

- **11.9**：`ReadOptions::table_filter` 改为指向调用方 `std::function` 的指针，`ReadOptions` 变廉价可拷贝，按属性跳表的开销下降。
- **11.11**：`uncompressed_data_size` 真正写进文件（此前只在写时算出、读回是 0）；新增 `lsm_info_at_creation`；`compression_options` 记录完整压缩管理器配置而非只有一个名字。三者都是为了让「压缩基准测试与优化」在事后可复盘。
- **11.14**：FIFO 温度拷贝产生的文件在建表事件里带上**原文件**的表属性，`CompactionJobInfo::table_properties` 也能看到它。

## Pitfalls

- 把 `0` 当真实值：`uncompressed_data_size`、`key_largest_seqno`、`orig_file_number` 都有「未知」语义，老文件读出来就是 0 或哨兵。
- 用「路径 + 文件号」判断同一文件：必须加上 `db_session_id`。
- 在收集器里做重活：建表热路径逐键调用，CPU 会顶到写放大上。
- 以为 `NeedCompact()` 会立刻触发压实：它只是给挑文件加一个候选理由。
- 用 `CompactOnDeletionCollectorFactory` 却不设 `min_file_size`：小文件被反复标记，压实白跑。
- 把 `table_filter` 当成点查优化：它只作用于迭代器。
- 忽略 `user_defined_timestamps_persisted`：跨库搬文件后按错的假设解释 key。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Table Format](/docs/CS/DB/RocksDB/Table_Format.md)
- [Compaction](/docs/CS/DB/RocksDB/Compaction.md)
- [Listeners and Events](/docs/CS/DB/RocksDB/Listeners_And_Events.md)
- [Iterators](/docs/CS/DB/RocksDB/Iterators.md)
- [SstFileWriter and Checksums](/docs/CS/DB/RocksDB/SstFileWriter_And_Checksums.md)

## References

1. [Source: include/rocksdb/table_properties.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/table_properties.h)
2. [Source: db/table_properties_collector.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/table_properties_collector.h)
3. [Source: include/rocksdb/utilities/table_properties_collectors.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/utilities/table_properties_collectors.h)
4. [Wiki: RocksDB Wiki](https://github.com/facebook/rocksdb/wiki)
