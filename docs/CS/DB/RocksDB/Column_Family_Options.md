> [!IMPORTANT]
> 本篇符号、字段与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

「我改了参数，为什么没生效」在 RocksDB 上有四种完全不同的答案：

| 现象 | 根因 |
| :--- | :--- |
| 调用 `SetOptions` 返回 OK，但正在跑的压实还是旧参数 | 新值只写进了 `MutableCFOptions`，作业用的是自己启动时的快照 |
| 调用 `SetOptions` 直接报 `Invalid argument` | 这个选项不在可变集合里，它属于 `ImmutableCFOptions` |
| 参数写了，重启后又变回去 | 只改了内存，没有落 OPTIONS 文件；`fail_if_options_file_error` 默认 true，但外部工具改了文件也会覆盖 |
| 参数对**新写入的 SST** 生效，对老文件无效 | `compression`、`block_size` 一类是「产物属性」，改的是以后造出来的块 |

这四条对应同一个结构：RocksDB 的选项不是一个 struct，而是**四层作用域 × 两个可变性等级**的矩阵。看懂这张矩阵，上面四种现象都能自己解释。

![图 1. 选项的四层作用域与可变性：读法——上面是调用方每次调用传的 ReadOptions/WriteOptions，中间是每列族与每库的两类结构体，下面虚线是「可变项如何被安装」——先写进 MutableCFOptions，再等下一次 SuperVersion 安装才对外可见](./img/rocksdb-options-layers.svg)

## The Four Layers

| 层 | 类型 | 作用域 | 生命周期 | 怎么改 |
| :--- | :--- | :--- | :--- | :--- |
| 调用选项 | `ReadOptions` / `WriteOptions` / `FlushOptions` / `CompactRangeOptions` | 单次调用 | 栈上，随调用消失 | 每次传新对象；不动全局状态 |
| 库选项 | `DBOptions` | 一个 `DB` 实例（多列族共享） | Open 到 Close | `SetDBOptions(map)`，或 Open 时给 |
| 列族选项 | `ColumnFamilyOptions` | 一个列族 | `CreateColumnFamily` 到 `DropColumnFamily` | `SetOptions(map)` / `SetOptions(map<handle,map>)` |
| 嵌套可配置对象 | `TableFactory`、`MemTableRepFactory`、`PrefixExtractor`、`CompactionFilterFactory`、`SstPartitionerFactory`、`RateLimiter`、`Statistics` | 挂在库或列族上 | 与宿主同寿命，可整体替换 | 名字带点号写进 map，如 `block_based_table_factory.block_size` |

分层的关键不在字段多少，而在**谁能看见**：`ReadOptions` 只有当前这次 `Get` 看得见，改了不影响任何人；`DBOptions` 改一处所有列族都受影响；`ColumnFamilyOptions` 一个列族一份，因此同一个 DB 里冷热列族可以有不同的压实策略。

`CompactRangeOptions` 是个特例：它能在**单次手工压实**里覆盖列族上的若干设置（`max_subcompactions`、`change_level`/`target_level`、`bottommost_level_compaction`、`full_history_ts_low`、`blob_garbage_collection_policy` 与 `blob_garbage_collection_age_cutoff`）。这是「临时实验」最安全的位置——不动全局、不留痕。

## Static vs Dynamic

每个作用域都拆成两个结构体，一个不可变、一个可变。

| 结构 | 来源 | 规模 | 语义 |
| :--- | :--- | :--- | :--- |
| `ImmutableCFOptions` | 从 `ColumnFamilyOptions` 拷贝一次 | 比较器、合并器、压实过滤器、MemTable 工厂、`num_levels`、`compaction_style`、`cf_paths` 等 | 决定了「这个列族的身份」，改它等于重建列族 |
| `MutableCFOptions` | 每次 `SetOptions` 成功后整体重建 | **67 个字段**（MemTable/压实/层级/blob/压缩/杂项六组） | 后台作业每次调度重新读它 |
| `ImmutableDBOptions` | 从 `DBOptions` 拷贝一次 | Env、文件系统、WAL 目录、线程池规模等 | 进程级骨架 |
| `MutableDBOptions` | 每次 `SetDBOptions` 成功后重建 | **28 个字段**：`max_background_jobs`、`max_open_files`、`stats_dump_period_sec`、`bytes_per_sync`、`max_total_wal_size`、`delete_obsolete_files_period_micros` 等 | 全局节流与统计节奏 |

`ImmutableOptions` 多重继承自 `ImmutableDBOptions` 与 `ImmutableCFOptions`，是「打开时就定死的一切」的合集。

判断一个选项能不能动态改，最靠谱的办法不是查文档，而是**在 `MutableCFOptions` 的字段表里找它**：这个结构体本身就是权威清单，头文件的构造列表逐项从 `ColumnFamilyOptions` 拷贝，多一项少一项都会被编译器抓住。

`MutableCFOptions` 构造完还要调 `RefreshDerivedOptions(num_levels, compaction_style)`：把 `target_file_size_base`、`max_bytes_for_level_base`、`max_bytes_for_level_multiplier` 展开成逐层的 `max_file_size` 与 `max_bytes_for_level`。所以**改了基础量必须刷新派生量**，否则层级预算还是旧值——这也是「改了 `max_bytes_for_level_base` 但 L1 容量没变」的原因。

## SetOptions Path

一次列族级改动的完整路径，共五步：

1. **取基线**：`BuildColumnFamilyOptions(initial_cf_options_, mutable_cf_options_)` 用「打开时的不可变初值 + 当前可变值」重建一份完整的 `ColumnFamilyOptions`。这一步保证了「只改一个字段」不会把其他字段打回默认值。
2. **限定范围**：`ConfigOptions config_opts; config_opts.mutable_options_only = true;`。这个开关让解析器直接拒绝不可变项，错误在入口就暴露，而不是静默忽略。
3. **按名字解析**：`GetColumnFamilyOptionsFromMap(config_opts, cf_opts, options_map, &cf_opts)` 走 `Configurable` 的反射式配置：每个选项对象自己知道字段名与解析方式，所以嵌套对象的字段也能用点号直达。
4. **校验组合**：`ValidateOptions(db_opts, cf_opts)`。单个字段合法不代表组合合法（如 `level_compaction_dynamic_level_bytes` 与 `max_bytes_for_level_multiplier_additional` 有交互），必须在整体上验一次。
5. **标记待安装**：`mutable_cf_options_ = MutableCFOptions(cf_opts)`、`RefreshDerivedOptions`、`options_install_pending_ = true`。

第五步是最容易误解的一步。新值**确实已经写进了列族的内存结构**，但 `options_install_pending_` 这个标记说明「它还没被安装成对外可见的一版」：真正的安装与 `SuperVersion` 的更换同一时刻发生，此后新建的迭代器、新调度的后台作业才看得到新值。

由此推出三条实践结论：

- `SetOptions` 返回 OK ≠ 正在跑的压实换了参数。长跑的大压实会带着旧快照做完。
- 对「产物属性」（`compression`、`block_size`、`format_version`）而言，只有**之后写出的 SST** 带新值，老文件要等被重写。
- 想立刻看到空间/布局变化，得配一次 `CompactRange`，而不是只调参数。

### No-op 短路

11.14 起 `SetOptions` 多了一个前置判断 `SetOptionsIsNoOp`：列族未被 drop、没有待安装标记、`MutableCFOptionsUnchangedByMap` 认为这次 map 不会改变任何值、且当前选项仍能通过 `ValidateOptions` —— 四条同时成立就直接返回 OK，**不写 OPTIONS 文件、不装 SuperVersion**。

这条短路解决的是一个实际痛点：运维脚本按固定周期把同一份配置刷一遍，每次都写 OPTIONS 文件、每次都换 SuperVersion，缓存与统计被无谓冲掉。注意它的保守之处——设置对象型选项（如整体替换 `table_factory`）仍会完整走一遍，因为「等价」难以判定。

### 批量改多个列族

`DBImpl::SetOptions` 接受 `map<ColumnFamilyHandle*, map<string,string>>`：一次调用改多个列族。这个接口的意义是**只序列化一份 OPTIONS 文件**——按列族逐个调用会把同一个文件重写 N 次，在列族多的库上既慢又容易把中间态写进文件。

## What Cannot Change

| 不可变（改了要重建列族/重开库） | 可变（`SetOptions` 直接生效） |
| :--- | :--- |
| `comparator`、`compaction_style`、`num_levels`、`cf_paths` | `write_buffer_size`、`max_write_buffer_number`、`arena_block_size` |
| `memtable_factory`、`table_factory`（整体替换） | `level0_file_num_compaction_trigger` / `slowdown` / `stop` |
| `merge_operator`、`compaction_filter`、`compaction_filter_factory` | `target_file_size_base`、`max_bytes_for_level_base`、两个乘数 |
| `prefix_extractor`（对象本身可在允许的场景替换） | `compression`、`compression_per_level`、`bottommost_compression` |
| `blob_cache`、`sst_partitioner_factory`、`compaction_thread_limiter` | `enable_blob_files`、`min_blob_size`、`blob_file_size`、三个 GC 参数 |
| `persist_user_defined_timestamps`、`enable_blob_direct_write` 及其分区参数 | `ttl`、`periodic_compaction_seconds`、`disable_auto_compactions` |
| `disallow_memtable_writes`、`force_consistency_checks`、`inplace_update_support` | `max_successive_merges`、`soft/hard_pending_compaction_bytes_limit` |

两个容易误判的例子：

- `prefix_extractor` 的替换是允许的，但**依赖它的索引格式**（`index_type = kHashSearch`）与已存在的 SST 不匹配时会读错，所以实际使用要么同时重建索引，要么等文件重写。
- `memtable_factory` 不可变，但 `memtable_prefix_bloom_size_ratio`、`memtable_whole_key_filtering` 可变——变的是 MemTable 内嵌过滤器的密度，不变的是 MemTable 的数据结构。

## Where a New Value Shows Up

新值落地分三个时间点，理解它们才能解释「生效了一半」：

| 时间点 | 谁看到新值 | 典型症状 |
| :--- | :--- | :--- |
| 调用返回后 | `GetOptions()` / `GetColumnFamilyOptionsFromString` 读到的内存态 | 以为已经生效 |
| 下一次 `SuperVersion` 安装 | 新建迭代器、新调度的 flush/compaction、`Get()` 的读路径 | 观测到指标立刻变化 |
| 下一次产出 SST / blob / OPTIONS 文件 | 磁盘上的产物 | 空间与格式变化滞后 |

OPTIONS 文件是这套机制的持久化侧：每次成功的 `SetOptions`/`SetDBOptions` 都会写一份新的 `OPTIONS-<number>`，并在 MANIFEST 里跟踪这个文件号（11.13 起显式记录，回收旧 OPTIONS 时按号段保护）。`fail_if_options_file_error` 默认为 **true**：内存已改、文件写失败时直接报错，避免「重启后配置回退」这种最难查的故障。

## Configurable and String Parsing

所有能从字符串配置的对象都实现 `Configurable`：`ConfigureFromMap`、`ConfigureFromString`、`GetOptionString`、`GetOptionNames`、`AreEquivalent`、`ValidateOptions`。这带来三个实用能力：

- **枚举全部选项**：`GetOptionNames()` 给出对象支持的名字，是生成配置模板而不是抄文档的正确来源。
- **等价比较**：`AreEquivalent` 判断两份配置是否语义相同，这正是 no-op 短路的基础。
- **嵌套名字**：`block_based_table_factory.block_size=8192` 这样的点号路径，靠的是外层对象把内层对象的配置委托下去。

字符串解析的坑在嵌套值：11.9 起 `StringToMap` 会**保留嵌套值的外层花括号**，使每个 map 条目自成一体，可以直接嵌进另一条 `key=value;` 串而不丢内层分号；对称的 `MapToString` 负责反向。旧版本上「把一整段配置拼起来再塞进 `SetOptions`」失败，多半就是这里被吃掉了一层括号。

## Live Tuning

11.14 引入的实验性 live tuning 把「调参」变成一次可回滚的闭环：测量基线 → 采样查询轨迹 → 让 `LiveTuneAdvisor` 提建议 → 校验后 `SetOptions` 应用 → 逐窗口观察、达标保留、破约束立即回滚。它只允许改可变选项，且最终仍走本篇的 `SetOptions` 路径，所以细节单列在 [Live_Tuning](/docs/CS/DB/RocksDB/Live_Tuning.md)。

## Common Traps

| 现象 | 检查点 |
| :--- | :--- |
| 改了 `write_buffer_size`，内存没降 | 它只影响**新** MemTable；已有 immutable 表按旧尺寸写完 |
| 改了 `max_bytes_for_level_base`，层级容量没变 | 派生量未刷新，或用了 `level_compaction_dynamic_level_bytes = true`（此时基础量只是上界参考） |
| `SetOptions` 报 `Invalid argument: ... is not mutable` | 目标字段属于 `ImmutableCFOptions`；或名字拼错（名字来自 `GetOptionNames()`） |
| 多列族改完只有一个生效 | 用了单列族接口却传了别的句柄；或中途某列族校验失败导致整体未提交 |
| 重启后配置变了 | OPTIONS 文件写失败但 `fail_if_options_file_error` 被关掉；或外部脚本覆盖了文件 |

## References

1. [Source: `include/rocksdb/options.h`](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/options.h)
2. [Source: `include/rocksdb/advanced_options.h`](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/advanced_options.h)
3. [Source: `options/cf_options.h`](https://github.com/facebook/rocksdb/blob/v11.14.0/options/cf_options.h)
4. [Source: `options/db_options.h`](https://github.com/facebook/rocksdb/blob/v11.14.0/options/db_options.h)
5. [Source: `db/column_family.cc`](https://github.com/facebook/rocksdb/blob/v11.14.0/db/column_family.cc)
6. [Source: `include/rocksdb/convenience.h`](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/convenience.h)
7. [Wiki: RocksDB Wiki](https://github.com/facebook/rocksdb/wiki)
