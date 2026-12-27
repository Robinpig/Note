> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

宽列（wide column）解决的是一个具体问题：**同一个 key 下有多个独立的子字段**，而传统 KV 只能让你把整条 value 读出来、改一个字段、再整条写回。

它把「列」放进 value 的字节布局里：一个 key 对应一个**有序的** `(列名, 列值)` 列表。类型标记是 `kTypeWideColumnEntity = 0x16`（WAL 里写作 `kTypeColumnFamilyWideColumnEntity = 0x17`）。

必须先分清它和列族（column family）的区别：

| 维度 | 列族 | 宽列 |
| :--- | :--- | :--- |
| 作用域 | 独立的 keyspace，各自有 memtable / SST / 压实 | 一个 key 的 value 内部结构 |
| 原子性 | 跨列族需要 `WriteBatch` / `atomic_flush` | 一个实体天然原子 |
| 读代价 | 与普通 KV 相同 | 取单列仍需读出整个实体的字节 |
| 适用 | 多租户、不同调优目标的数据 | 单 key 多属性、属性间更新频率差异大 |

**宽列不是列存**：数据仍然按行（key）落在 SST 里，读一列不等于只读那一列的字节。

![图 1. 宽列实体的语义与两代布局：读法——第一段是语义模型，中间两段是 V1/V2 序列化，后面是零拷贝读与上限约束](./img/rocksdb-wide-column.svg)

## The Model

一个实体就是 `WideColumns = std::vector<WideColumn>`，每个 `WideColumn` 是「列名 Slice + 列值 Slice」的**非拥有视图**。

三条语义必须先立住：

- **默认列的名字是空 Slice**（`kDefaultWideColumnName`）。因此「普通 `Put` 的 value」等价于「只有默认列一个元素的实体」，两种写法可以互读：`Get` 只返回默认列的值，`GetEntity` 返回整个列表。
- **列名按字节序严格递增**。写入时校验，重复或乱序直接报错（`Wide columns out of order`），不做自动排序——因为它要保持「用户给的顺序就是存储顺序」。
- **零列实体是合法的**（`kNoWideColumns`）：它表示「这个 key 存在，但没有任何列」，与「key 不存在」是两件事。

`WideColumn` 不拥有字节，构造时只转发 Slice。头文件的注释里给了反面例子：用临时 `std::string` 构造 `WideColumn` 再传给 `PutEntity` 是**悬垂引用**，因为临时对象在调用返回前就销毁了。

## Write and Read APIs

| 操作 | 入口 | 说明 |
| :--- | :--- | :--- |
| 整实体写 | `PutEntity(write_options, cf, key, columns)` | 一次写入全部列；覆盖旧实体 |
| 整实体读 | `GetEntity(write_options, cf, key, &result)` | 结果写入 `PinnableWideColumns` |
| 批量读 | `MultiGetEntity` | 一批 key 的实体 |
| 惰性批量读 | `MultiGetEntityLazy` | 批处理 + 惰性解析 blob 列 |
| 迭代器视图 | `Iterator::columns()` | 以实体形式看当前条目 |

读的返回类型是 `PinnableWideColumns` 而不是 `WideColumns`，这一点很关键：前者**自持有底层 buffer**，后者只是视图。区别在于

- `PinnableWideColumns` 是 move-only、移动便宜；
- `columns()` 返回的 Slice 指向其内部 `forward_list<PinnableSlice>` 节点，**节点单独分配、永不搬移**，所以 Slice 在移动/移动赋值后仍有效；
- 一个结果可能由**多个 buffer** 拼成（例如 blob 列各自解析后各有一块），对外仍呈现为一组按序列。

这就是「零拷贝」的实际含义：不是「没有拷贝」，而是**能不拷贝就不拷贝，且多块内存也能拼成一个逻辑列集**。

## V1 Layout

第一代格式简单直白：

```text
[ver=1][n]
(长度前缀的列名, varint 列值长度) × n
列值字节体 × n          ← 所有列值连续追加在末尾
```

- 优点：编码简单，写一次顺序输出。
- 缺点：想拿第 k 个列值，必须**扫过前面所有列名**才能算出偏移；列类型也没有位置可放（所以不支持 blob 列）。
- `serialized_size()` 至今按 V1 估算，头文件已标 **DEPRECATED**，改用 `payload_size()`（对所有列求 `name.size() + value.size()`，与底层布局无关）。

## V2 Layout

第二代是为「跳读」和「blob 列」设计的：

```text
[ver=2][n]
[name_sizes_bytes][value_sizes_bytes][names_bytes]   ← skip info（3 个 varint）
列类型字节 × n                                        ← 每列一个 ValueType
列名长度段 × n
列值长度段 × n
列名区
列值区
```

改动的收益：

- **skip info 让你直接跳到列值区**，不必先扫一遍长度；解码时按段定位，O(1) 找第 k 列。
- **列类型字节**使 blob 列成为可能：某一列的 value 区可以存 `BlobIndex`（`kTypeBlobIndex = 0x11`），指向 blob 文件里的实际字节。
- 版本号大于 2 会被当作 `Corruption` 拒绝（而不是「尽力解析」），这与 SST footer 的版本策略一致——**不认识的格式就是损坏**，避免误读。

一个实现细节值得记：V2 编码是**两趟**的。第一趟算各段字节数并校验总量，第二趟 `reserve` 后一次写完四个段。这样避免了「边写边扩容」导致的重复拷贝。

## Lazy Entity Read

V2 的 blob 列带来了「读一个实体要不要把 blob 全取出来」的问题。做法是**先记下标，后取字节**：

- `PinnableWideColumns` 内部维护 `unresolved_blob_column_indices_`，指向仍然是「序列化 BlobIndex」的那些列。
- 只有在真正访问这些列时（或调用方显式要求解析），才去 blob 文件取值并把结果挂到新的 buffer 节点上。
- `MultiGetEntityLazy` 把「解析」这一步批量化：多个 key 的 blob 读合并成一次批处理，减少每 key 的 SuperVersion pin 与 blob 往返。

这与 11.9 的「惰性宽列」是同一件事的两个侧面：**先拿到结构，再决定要不要付字节的代价**。

## Limits and Ordering

| 约束 | 违规结果 |
| :--- | :--- |
| 列数、单列名长、单列值长、元数据总量不得超过 `uint32` 上限 | `InvalidArgument` |
| 列名必须严格递增（字节序） | `Corruption`（编码）/ 写入前校验拦截 |
| 版本号 > 2 | `Corruption: Corrupt or unsupported wide column version` |
| 零列实体 | 合法，`value.clear()` 后直接返回 |

「列名严格递增」这条常被误解成「库会帮你排序」——不会。它要求调用方自己保证顺序，这既是性能考虑（省一次排序），也让编码结果可预测。

## Interaction with Other Features

- **Merge**：`FullMergeV3` 支持以实体为 base；没有 base 或普通 base 时回落到 V2 接口（见 [Merge_Operator](/docs/CS/DB/RocksDB/Merge_Operator.md)）。
- **BlobDB**：大列值可以落到 blob，实体里存 `BlobIndex`；此时读实体可能触发一次 blob 读（见 [BlobDB](/docs/CS/DB/RocksDB/BlobDB.md)）。
- **TTL / 时间戳**：实体与普通 value 走同一套过期与时间戳判定，只是解析时的类型分支多一个。
- **删除**：删除实体就是删除这个 key（`Delete` / `SingleDelete`），没有「删某一列」的原语——要删列就重写整个实体。

## 11.x 的变化

- **11.9**：惰性宽列读（`GetEntityLazy`、`MultiGetEntityLazy`）与 `kTypeWideColumnEntity` 的持久化稳定化。
- **11.10**：`format_version = 8` 的公共前缀优化对「同前缀的多列名」有额外收益。
- **11.14**：`IndexFactory` 统一索引模式，取代 `use_udi_as_primary_index` / `fail_if_no_udi_on_open`；实体上的用户自定义索引改由 `index_mode` 表达。`SstFileMetaData` 增加 `data_file_provenance`，记录文件来源（含拆分/合并产生的文件）。

## Pitfalls

- 用临时 `std::string` 构造 `WideColumn`：`PutEntity` 返回前就悬垂，表现为随机乱码。
- 把宽列当列存：读一列仍然是读出整个实体，列多且大时读放大严重。
- 依赖列名自动排序：库只校验，不重排。
- 用 `serialized_size()` 做容量估算：它是 V1 估算且已废弃，应使用 `payload_size()`。
- 忘记「零列实体」与「key 不存在」的区别：前者 `Get` 返回空值但状态是 `OK`（找不到默认列时行为要按实现确认），后者是 `NotFound`。
- 期望「删单列」API：不存在，只能整体重写。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Table Format](/docs/CS/DB/RocksDB/Table_Format.md)
- [Merge Operator](/docs/CS/DB/RocksDB/Merge_Operator.md)
- [BlobDB](/docs/CS/DB/RocksDB/BlobDB.md)
- [Column Families](/docs/CS/DB/RocksDB/Column_Families.md)

## References

1. [Wiki: Wide Columns](https://github.com/facebook/rocksdb/wiki/Wide-Columns)
2. [Wiki: BlobDB](https://github.com/facebook/rocksdb/wiki/BlobDB)
3. [Source: include/rocksdb/wide_columns.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/wide_columns.h)
4. [Source: db/wide/wide_column_serialization.cc @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/wide/wide_column_serialization.cc)
5. [Source: db/dbformat.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/dbformat.h)
