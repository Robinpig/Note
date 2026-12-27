> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

RocksDB 原生的多版本靠**序号**（sequence number）实现：每次写入递增一个 64 位序号，快照就是一个序号。应用看得见「哪个快照能看到什么」，但看不见「这条数据是哪一版」——版本的语义完全由库内定。

**用户定义时间戳（User-Defined Timestamps，下称 UDT）**换了一种分工：把「版本」的语义交给应用，应用自己把时间戳拼在 key 尾部，比较器负责让 `<key, timestamp>` 有序，RocksDB 只负责「物理上还留着哪些版本」以及「按你给的时间戳区间把可见版本挑出来」。

一句话概括这条分界线：**RocksDB 决定哪一版还在盘上，应用决定哪一版在语义上可见。**

![图 1. 用户定义时间戳的三层：读法——上半是 key 布局与比较契约，中间是两个 Slice 指针划出的可见区间，下半是持久化与 GC 三个开关](./img/rocksdb-udt.svg)

## Key Layout and Comparator

开启 UDT 后一个内部键长这样：

```text
user_key | timestamp | seqno | type
          ^^^^^^^^^ 固定长度，全库同格式
```

RocksDB 不解析时间戳内容，只要求两件事：

- **长度一致、格式一致**。`ReadOptions::timestamp` 的注释写得很直白：同一库内的所有时间戳必须等长同格式；
- **比较器能排 `<key, timestamp>`**。顺序由应用提供，库不猜。

`Comparator` 为此多了三个成员：

| 成员 | 语义 |
| :--- | :--- |
| `Comparator(size_t ts_sz)` | 构造时声明时间戳长度；`timestamp_size()` 读出 |
| `GetMaxTimestamp()` / `GetMinTimestamp()` | **默认实现只对 `timestamp_size() == 0` 有效**；开了 UDT 必须自己给 |
| `GetRootComparator()` | 返回真正做比较的那个比较器；包装器只转发 |

拷贝构造会把 `timestamp_size_` 一起带过去——这一点很容易被忽略：自写的包装比较器忘了转发，长度就变回 0，整条读路径会按「没有时间戳」来处理 key。

## Reading a Version Range

读侧只有两个指针，但它们决定了整个可见性模型：

| 字段 | 位置 | 语义 |
| :--- | :--- | :--- |
| `ReadOptions::timestamp` | 上界（较新） | 只看「对这一时刻可见」的版本 |
| `ReadOptions::iter_start_ts` | 下界（较旧） | 区间下界；**为空时只返回最新可见版本** |

对迭代器来说，落在 `[iter_start_ts, timestamp]` 区间内的同一键的多个版本**都会返回**；对点查来说，只有上界有意义。这带来一个使用上的硬约束：

- 想读「最新一版」：给 `timestamp`，不给 `iter_start_ts`；
- 想读「历史区间」：两个都给；
- 只想按序号可见性读（不用时间戳）：两个都不给。

两个细节必须对齐：

- `iterate_lower_bound` / `iterate_upper_bound` 传的是**不含时间戳的 key**（`ReadOptions` 的注释明确要求）；
- 时间戳与快照是两个维度：快照锁的是序号区间，时间戳过滤是另一把尺子，最终可见性是两者的交集。

官方在 `ReadOptions` 里保留了一句免责声明：用户时间戳特性仍在活跃开发中，API 可能变化。写进生产代码前先确认版本。

## Persisting Timestamps

`persist_user_defined_timestamps` 默认 **true**。设成 false 是一个「省空间」的激进选择：

| 层 | 是否还带时间戳 |
| :--- | :--- |
| memtable / WAL | **带**（即使设了 false） |
| flush 出来的 SST | 不带（时间戳被剥掉） |

保留 WAL 里的时间戳不是疏忽，而是给「降级/回滚」留后路：可以从 WAL 恢复出时间戳。代价是一串前提：

- 想靠 WAL 恢复时间戳，要同时设 `avoid_flush_during_shutdown` 与 `avoid_flush_during_recovery`；
- 与 `atomic_flush`、`allow_concurrent_memtable_write` **不兼容**；
- `max_write_buffer_number <= 2` 时，库干脆不做「保留时间戳」这件事，flush 照常进行；
- 低于截断点的读会**直接报错**（不是静默返回旧值）；
- 该选项**不能动态改**，改它要重启，且只允许兼容的改动。

这个标志会被记进 MANIFEST 与表属性（且只在为 false 时显式记录），建表读取时按记录值决定怎么解释 SST。`SstFileWriter` 同样遵守它：标志为 false 时写出的外部 SST 不落时间戳。

## Garbage Collecting History

时间戳让「保留多久历史」变成一个显式决策，落点是一个 Slice：

| 位置 | 默认 | 作用 |
| :--- | :--- | :--- |
| `CompactRangeOptions::full_history_ts_low` | `nullptr` | 比它更旧的历史**可以**被压实丢掉 |
| `DB::IncreaseFullHistoryTsLow(cf, ts)` | — | 按列族把下界往新里推 |
| `DB::GetFullHistoryTsLow(cf, &ts)` | — | 读当前下界 |

三条使用规则：

- 下界只能**往新里推**，不能回退；
- 它是**按列族**的，不同列族可以有不同的历史保留窗口；
- 「可以丢」不等于「一定丢」——真正决定丢不丢的还是压实有没有跑到那一层。

这里有个特别容易踩的默认值：`CompactRangeOptions::bottommost_level_compaction` 默认是 `kIfHaveCompactionFilter`——**只有存在压实过滤器时才会压实最底层**。靠 `full_history_ts_low` 回收历史时，如果要动最底层，得显式把它放开，否则历史会一直堆在底层文件里。

## What Else It Touches

UDT 不是一个孤立开关，它改变了几个相邻机制的语义：

| 机制 | 变化 |
| :--- | :--- |
| 压实过滤器 | 传给过滤器的 key **带时间戳尾**；`kMergeBeforeFilter` 与 UDT 互斥（Open 时拒绝） |
| 迭代边界 | `iterate_lower_bound` / `iterate_upper_bound` 必须传不含时间戳的 key |
| 墓碑转换 | `min_tombstones_for_range_conversion` 与 UDT 有额外限制，不要在同一列族上叠加 |
| 列族 | 下界与持久化标志都按列族生效；`persist` 标志库级 |

这也解释了为什么 UDT 相关文档里反复出现「限制」二字：它把 key 的构成改了，任何「假设 key 就是用户键」的组件都要重新确认一遍。

## 11.x 的变化

- **8.11**：`persist_user_defined_timestamps` 开始被写进 MANIFEST 与表属性（仅在为 false 时显式记录），建表读取按记录值解释。
- **9.0**：`SstFileWriter` 在该标志为 false 时不再把时间戳写进外部 SST。
- **11.2**：`min_tombstones_for_range_conversion` 引入，头文件同时声明它在表过滤、前缀过滤与 UDT 上的限制。
- **11.10**：修掉「最底层文件无限压实」的循环——触发条件是 `preserve_internal_time_seconds` / `preclude_last_level_data_seconds` 与分层压实的非法组合，以及 UDT 下 `full_history_ts_low` 未设置时的边角情形。
- **11.14**：`CompactionFilter::GetMergeOrder()` 明确把 UDT 列入 `kMergeBeforeFilter` 的不兼容清单。

## Pitfalls

- 自写比较器包装时忘了转发 `timestamp_size`：读路径会按「没有时间戳」处理，结果是版本全部可见或全部错位。
- 只给 `timestamp` 却期待读到历史区间：不给 `iter_start_ts` 就只返回最新一版。
- 把带时间戳的 key 传进 `iterate_lower_bound` / `iterate_upper_bound`：边界语义错位。
- 设了 `persist_user_defined_timestamps = false` 又去读截断点以下：直接报错，不是返回旧值。
- 同时设 `atomic_flush` 或开并发 memtable 写，再关持久化：不兼容，Open 或运行期就会出问题。
- 靠 `full_history_ts_low` 收历史却不放开 `bottommost_level_compaction`：历史一直堆在底层。
- 想用压实过滤器「按快照保历史」：过滤器一律忽略快照，能保历史的只有 `full_history_ts_low`。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Snapshots and MVCC](/docs/CS/DB/RocksDB/Snapshots_And_MVCC.md)
- [Compaction Filter and TTL](/docs/CS/DB/RocksDB/Compaction_Filter_And_TTL.md)
- [Iterators](/docs/CS/DB/RocksDB/Iterators.md)
- [Compaction](/docs/CS/DB/RocksDB/Compaction.md)

## References

1. [Source: include/rocksdb/comparator.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/comparator.h)
2. [Source: include/rocksdb/options.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/options.h)
3. [Source: include/rocksdb/advanced_options.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/advanced_options.h)
4. [Source: include/rocksdb/db.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/db.h)
5. [Wiki: User-Defined Timestamps](https://github.com/facebook/rocksdb/wiki/User-defined-Timestamps-A-Guide)
