> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

删除在 LSM 里是最贵的一类写：写一条墓碑要走 WAL、进 memtable、被压实一路搬下去。于是 RocksDB 给了两条「不打墓碑的删除」通道：

- **`CompactionFilter`**：在**生成表文件**的那一刻，逐条裁决「留、改、删」，删掉的东西根本不落盘；
- **`DBWithTTL`**：写值时在值尾埋一个创建时间戳，压实判定「出生时间 + ttl < 现在」就顺手丢掉。

前者换来灵活，代价是应用要自己承担语义风险；后者换来写入零成本，代价是删除被推迟到下一次压实。两者共同的边界是：**读路径都不保证看不见「已决定删除、但还没被清掉」的数据**。

![图 1. 两种无墓碑删除：读法——上半是压实过滤器的裁决面与两种合并顺序，下半是 TTL 的值布局与它的三个前提](./img/rocksdb-compaction-filter-ttl.svg)

## Where the Filter Runs

`CompactionFilter` 不是「压实钩子」，而是**建表钩子**。每个参与建表的工作线程会按 `CompactionFilterFactory` 新建一个过滤器实例，所以：

- 过滤器对象**不需要线程安全**（一个线程一个）；
- 工厂必须线程安全，因为多线程同时来取。

是否调用由 `ShouldFilterTableFileCreation(reason)` 决定，默认实现**只对 `reason == kCompaction` 返回 true**——这是向后兼容的默认值，flush、恢复等建表默认不过滤。

工厂拿到的 `Context` 是唯一能区分场景的信息：

| 字段 | 用途 |
| :--- | :--- |
| `is_full_compaction` | 是否全量压实（含全部表文件） |
| `is_manual_compaction` | 是否用户触发的压实 |
| `input_start_level` | 输入文件里最浅的层；未知为 `kUnknownStartLevel`（-1） |
| `column_family_id` | 目标列族 |
| `reason` | 建表原因 |
| `input_table_properties` | 输入文件的表属性；加载失败时是空 map |

这解释了一个常见写法：按 `input_start_level` 决定激进程度（底层可以更狠地丢），按 `reason` 决定要不要在 flush 阶段动手。

## Decision Surface

| 决策 | 对普通值 / 宽列实体 | 对合并算子 |
| :--- | :--- | :--- |
| `kKeep` | 原样保留 | 原样保留 |
| `kRemove` | 转成 `Delete` 墓碑（更早版本一起失效） | **直接丢弃** |
| `kChangeValue` | 改值；宽列会被降级成普通键值 | 只改值，类型不变 |
| `kRemoveAndSkipUntil` | 丢弃 `[key, skip_until)`，**不转墓碑** | 同左，一律丢 |
| `kChangeWideColumnEntity` | 改列；普通值会被升级成宽列 | 不支持 |
| `kPurge` | 转成 `SingleDelete` 型墓碑 | 不支持 |

四个必须记住的边角：

- `*skip_until <= key` 等价于 `kKeep`（区间为空）；
- `kRemoveAndSkipUntil` 会**连快照里的键一起丢**（它绕过墓碑语义），用 `TransactionDB` 或 `DB::GetSnapshot()` 时要格外小心；
- 同一个键被覆盖或合并过时，用它可能只删掉新值、把本该被覆盖的旧值露出来；
- 它不适用于 `PlainTableFactory` 的前缀模式，且用它时建议同步调小 `compaction_readahead_size`（跳过一大段键意味着预读白做）。

在 `TransactionDB` 下过滤合并算子还有个隐蔽后果：算子被丢掉后，写冲突检测可能认为没冲突，于是一个本该失败的提交成功了。官方建议：合并相关的过滤放进 `MergeOperator` 里做。

## Value Types and the Filter Chain

`ValueType` 决定回调看到的是什么：

| 值 | 含义 |
| :--- | :--- |
| `kValue` | 普通键值；**集成式 BlobDB 的 blob 也会以 `kValue` 出现** |
| `kMergeOperand` | 合并算子 |
| `kWideColumnEntity` | 宽列实体 |
| `kBlobIndex` | 旧 stacked BlobDB 内部用，**不会传进应用代码** |

回调的演化是一条「不断收窄」的链：

1. `Filter(level, key, existing_value, new_value, value_changed)`：最早的两态接口；
2. `FilterMergeOperand(...)`：合并算子的专用入口；
3. `FilterV2(level, key, value_type, existing_value, new_value, skip_until)`：默认实现就是把上面的老接口适配成 `Decision`；
4. `FilterV3` / `FilterV4`：宽列入口；`FilterV4` 默认把列值全部解析好再转给 `FilterV3`，除非覆写 `SupportsFilterV4()` 返回 true 并接受 `WideColumnBlobResolver` 做懒加载。

另外还有 `FilterBlobByKey`：集成式 BlobDB 允许「只看键就裁决」，返回非 `kUndetermined` 即为终局，省掉一次 blob 读；返回 `kUndetermined` 则继续走正常的读值路径。

一条硬规则写在头文件里：**异常绝不能穿出这些回调**。RocksDB 不是异常安全的，穿出去可能表现为数据丢失、未上报的损坏或死锁。

## Merge Order

v11.14.0 新增 `CompactionFilter::GetMergeOrder()` 与工厂上的同名方法，让应用选择「过滤器和合并算子谁先跑」：

| 取值 | 语义 |
| :--- | :--- |
| `kFilterBeforeMerge`（默认） | 算子逐条过过滤器，合并结果**不再**送检；行为与旧版完全一致 |
| `kMergeBeforeFilter` | 先合并再看结果；过滤器能看到合并后的值 |

`kMergeBeforeFilter` 的语义比名字复杂，值得逐条记：

- 只有**本次压实输入**里的条目参与合并，跨快照边界、输入之外的文件都看不到；
- 输入里若包含这个键的基底（Put 或墓碑），或本次已到底层且没有更老条目，合并结果就以 `kValue` / `kWideColumnEntity` 送检；否则算子以 `kMergeOperand` 送检，能用 `PartialMergeMulti` 合的就合成一条；
- 过滤器改过的结果**不会在同一次压实里再次合并**；
- 只作用于压实，不作用于 flush 与恢复；
- 合并结果只有在「它的任何一个算子对所有快照都不可见」时才会送检；普通值不受此限。

限制也是硬的，`DB::Open` 与建列族时会直接拒绝：

- 与用户定义时间戳不兼容；
- 与 `WritePrepared` / `WriteUnprepared` 事务（`SnapshotChecker`）不兼容；
- 与 stacked BlobDB 不兼容；
- 在 `kMergeBeforeFilter` 下，`ShouldFilterTableFileCreation()` 必须只对 `kCompaction` 返回 true；
- 工厂与它创建的每个非空过滤器必须返回**同一个** `MergeOrder`，否则压实以 `InvalidArgument` 失败；`GetMergeOrder()` 会被并发、无锁地调用，必须廉价、不能阻塞、不能回调 DB。

还有两条容易忽略的作用域规则：`kPurge` 在 `kMergeBeforeFilter` 下被当作 `kRemove`（因为 `SingleDelete` 与合并历史不兼容），`kPurge` / `kChangeWideColumnEntity` 用在 `kMergeOperand` 上会**直接让压实失败**。

## Snapshots Are Ignored

`IgnoreSnapshots()` 已经废弃，且语义被反转：**过滤器一律忽略快照**。官方的说法是，当初「不忽略快照」并没有带来以为的那种保证，可重复读本来就保不住。保留这个虚函数只为兼容——如果你覆写它并返回 false，建表会直接失败。

这带来一个必须自己承担的后果：过滤器删掉一条数据，持旧快照的读就再也读不到了。要「按快照保历史」，只能用用户定义时间戳 + `full_history_ts_low`，而不是指望过滤器。

## DBWithTTL

`DBWithTTL` 是叠在 DB 上的一层（`StackableDB`），它的全部魔法只有一个后缀：

```text
Put(key, value)  →  实际写入 value | int32(created_ts)
```

压实判定很简单：`created_ts + ttl < now` 就丢。由此推出的行为都能对上：

| 行为 | 原因 |
| :--- | :--- |
| `Get` / 迭代可能读到已过期数据 | 删除只发生在压实 |
| `read_only = true` 打开则永不清理 | 只读打开不跑压实 |
| ttl 传非正数等于永不过期 | 约定如此 |
| 不同次打开可以用不同 ttl | 判定用的是「值里的出生时间 + 本次 ttl」 |

接口很窄：

| 接口 | 说明 |
| :--- | :--- |
| `DBWithTTL::Open(options, name, &db, ttl, read_only)` | 整库一个 ttl |
| `DBWithTTL::Open(db_options, name, cfs, &handles, &db, ttls, read_only)` | 每个列族一个 ttl |
| `CreateColumnFamilyWithTtl(options, name, &handle, ttl)` | 建列族时指定 |
| `SetTtl(ttl)` / `SetTtl(handle, ttl)` / `GetTtl(handle, &ttl)` | 运行期读改 |

两个警告直接来自头文件，值得原样记住：

- **必须始终用 `DBWithTTL::Open` 重开**。直接 `DB::Open` 一个由它创建的库，值尾的时间戳会被当成数据，读出来就是脏值，且 TTL 完全失效；
- ttl 设得很小要小心：整个库可能在很短时间里被压实删空。

### 与 FIFO 的 ttl 不是一回事

| 机制 | 判定对象 | 删除单位 |
| :--- | :--- | :--- |
| `DBWithTTL` | 每个值的出生时间 | 单条键值（压实中丢弃） |
| 列族的 `ttl` | **文件**里所有键的年龄 | FIFO 删整文件；分层则触发压实把过期键带走 |

`ttl` 的默认值是哨兵 `0xfffffffffffffffe`，含义是「让 RocksDB 选默认」——块表下解析成 **30 天**；设 `0` 才是关闭。它还有两个限制常被漏掉：

- FIFO 风格下 `ttl` 只在 `max_open_files = -1` 时受支持；
- 动态改它只对分层与 FIFO 生效，universal 风格要改 `periodic_compaction_seconds`。

所以同样是「按时间删」，三者的粒度完全不同：`DBWithTTL` 是「一条一条走」，FIFO 的 `ttl` 是「整段文件一起走」，分层下的 `ttl` 是「文件里的键都过期了才值得搬」。三者都依赖压实真的跑到。

## 11.x 的变化

- **11.14**：`CompactionFilter::GetMergeOrder()` / 工厂版出现，`kMergeBeforeFilter` 让过滤器第一次能看到合并结果；`IngestExternalFileOptions::reject_too_old_file` 用列族的 `periodic_compaction_seconds`（FIFO 用 `ttl`）拒收「一进来就该被 TTL 删掉」的外部文件；FIFO TTL 也可以删掉摄入文件。
- **11.9**：`ReadOptions::table_filter` 改成指针，读侧不再为每次读拷贝 `std::function`。
- **11.10**：修掉「并发写持续产生正常 flush 请求导致库长期卡在软错误恢复」的活性问题，过滤器在 flush 阶段被反复触发时要留意这条背景。
- **11.2**：`min_tombstones_for_range_conversion` 引入，它把连续点墓碑压成区间墓碑，与「用过滤器省墓碑」的思路正好相反，两者不要在同一列族上叠加使用。

## Pitfalls

- 在 `TransactionDB` 里过滤合并算子：写冲突可能漏判，本该失败的提交成功。
- 用 `kRemoveAndSkipUntil` 做「按区间清理」：快照里的数据会一起消失，且可能露出本应被覆盖的旧值。
- 以为 `kRemove` 一定留墓碑：对合并算子它是直接丢弃，不留任何痕迹。
- 覆写 `IgnoreSnapshots()` 返回 false：建表直接失败。
- 在 `kMergeBeforeFilter` 下同时开用户定义时间戳或 WritePrepared：`DB::Open` 就报错。
- 工厂与过滤器返回不同的 `MergeOrder`：压实以 `InvalidArgument` 失败。
- 用 `DB::Open` 打开一个 `DBWithTTL` 库：读到带时间戳后缀的脏值。
- 指望「没过期就一定读得到」或「过期就一定读不到」：两个方向都不保证，唯一保证是压实跑到之后会被清掉。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Compaction](/docs/CS/DB/RocksDB/Compaction.md)
- [Merge Operator](/docs/CS/DB/RocksDB/Merge_Operator.md)
- [User-Defined Timestamps](/docs/CS/DB/RocksDB/User_Defined_Timestamps.md)
- [Transactions](/docs/CS/DB/RocksDB/Transactions.md)

## References

1. [Source: include/rocksdb/compaction_filter.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/compaction_filter.h)
2. [Source: include/rocksdb/utilities/db_ttl.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/utilities/db_ttl.h)
3. [Source: include/rocksdb/advanced_options.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/advanced_options.h)
4. [Wiki: Compaction Filter](https://github.com/facebook/rocksdb/wiki/Compaction-Filter)
5. [Wiki: Time to Live](https://github.com/facebook/rocksdb/wiki/Time-to-Live)
