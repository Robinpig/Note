> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

Merge 是 RocksDB 里唯一「写时不计算、读时才计算」的写入原语。`Merge(key, operand)` 只把 operand 当作一条 `kTypeMerge`（0x2）记录追加进去，真正的语义由用户提供的 `MergeOperator` 决定：可以是数值累加、列表追加、计数器、甚至 CRDT。

它解决的问题很具体：**读-改-写**在 LSM 上代价极高（要先把大 value 读出来、在应用层改、再整条写回，写放大一次就是整条记录）。Merge 把「改」变成「追加一个小操作」，把重写推迟到读或压实时合并。

代价也很清楚：**同一个 key 下会堆起一条 operand 链**，读放大变成「链长」。所以 Merge 的性能问题几乎总是「链太长」，而不是「合并太慢」。

## Write Side: Append Only

`Merge()` 走的是和 `Put()` 同一条写路径（见 [Write_Path](/docs/CS/DB/RocksDB/Write_Path.md)），差别只有两点：

- memtable 里存的类型是 `kTypeMerge`，而不是 `kTypeValue`；
- 值可以很小（一个 delta、一个元素），不需要先读旧值。

因此 Merge 的写入成本 ≈ Put 一个小值，且**完全无锁**——不需要「先 Get 再加锁」的悲观流程。

![图 1. Merge 的读写分工：读法——左边写入只追加 operand，中间收集时把「新→旧」反转成「旧→新」，右边以 base 为起点从左往右折叠](./img/rocksdb-merge.svg)

## Read Side: Fold the Chain

读一个 key 时，查找顺序本身不变（mem → imm → L0 → Ln，见 [Read_Path](/docs/CS/DB/RocksDB/Read_Path.md)），变的是「一路扫到 base 为止」：

1. 自新向旧扫描，遇到 `kTypeMerge` 就把 operand 收进 `MergeContext`。
2. 继续往下找，直到遇到 `kTypeValue`（base）或 `kTypeDeletion`（截断）。
3. 把收集到的 operand 交给 `MergeOperator`，从 base 折叠出结果。

这里有一个**顺序陷阱**，也是本页最值钱的一条：`MergeContext` 内部以「最新在前」存储（`operands_reversed_ = true`），而 `GetOperands()` 会先反转，**`FullMergeV2` 拿到的 `operand_list.front()` 是最旧的**。也就是说，库保证你按「写入发生的顺序」从左往右折叠，用户实现不需要自己倒序。头文件对 `operand_list` 的注释写的就是「front() first」。

`existing`（base）为 `nullptr` 表示**这个 key 之前不存在**，此时要从「空」开始折叠全部 operand；实现里必须处理这种情况，否则会出现「第一次 Merge 就崩」。

## MergeOperator Contract

两套接口，按复杂度选：

| 接口 | 需要实现 | 适用 |
| :--- | :--- | :--- |
| `AssociativeMergeOperator` | `Merge(key, existing, operand, new_value)`：永远只合并两个值 | 累加、字符串拼接等简单语义 |
| `MergeOperator` | `FullMergeV2/V3`（base + 全部 operand）+ `PartialMerge`/`PartialMergeMulti`（只合并 operand） | 结构复杂、需要「先压链再算」的场景 |

**结合律必须成立**，交换律**不要求**：库可能把 operand 分成几批先做半合并，最后再与 base 做全合并；如果操作不满足结合律，结果会依赖「合并发生在哪一层」。这是 Merge 用错时最隐蔽的 bug 来源。

`PartialMergeMulti` 是把多个 operand 先合成一个的机会，它直接决定「链能压多短」。默认实现会退化成逐个 `PartialMerge`。

三个边界语义：

- **Put 是硬边界**：它作为 base，比它更旧的 operand 全部作废（不会再被读到）。
- **Delete 是截断**：整条链在删除处终止，更旧的 operand 与 base 都不再参与计算。
- **SingleDelete** 同理，但它要求「一个 Put 只配一次 SingleDelete」，用错会丢数据。

## Tuning the Chain

| 选项 | 默认 | 作用 |
| :--- | :--- | :--- |
| `merge_operator` | `nullptr` | 不设就完全不能 Merge |
| `max_successive_merges` | **0** | 大于 0 时，写路径发现某 key 连续 Merge 超过该数就在**写入时**先合并一次，压短链长 |
| `strict_max_successive_merges` | false | 置 true 时，文件系统读也不能突破该上限（更严格但更慢） |

`max_successive_merges = 0` 的含义是「完全不在写时合并」：链长只靠读时的 `PartialMerge` 与压实收敛。热点 key 上这会造成「读一次要折叠几十上百个 operand」，因此**高并发计数类场景几乎一定要设它**（常见取值 2~10）。

另外两个观测/诊断入口：

- `Transaction`/`DB::GetMergeOperands` 可以在不折叠的情况下取出原始 operand 列表（带 `max_operands` 上限），用于「链到底有多长」的排查。
- 压实时的 operand 合并是「免费的压缩机会」：一次压实会把同 key 的多条 operand 压成一条，所以**定期压实热点区间**也是治理长链的手段。

## Merge with DeleteRange and Blob

三处容易踩的组合：

- **Merge + DeleteRange**：范围删除会覆盖区间内的 merge 记录，读侧遇到 `kTypeRangeDeletion` 时按「区间内一律视为删除」处理，链被整体丢弃。要保证语义，范围删除的区间不要与「仍在累积的 merge 链」重叠。
- **Merge + BlobDB**：base 可能是 blob 引用（`kTypeBlobIndex`），读路径会先把 blob 取出来再折叠，因此「大 value + Merge」会额外付一次 blob 读。
- **Merge + 宽列**：`FullMergeV3` 支持 base 为 wide-column entity，默认实现会把它降级给 `FullMergeV2` 处理整实体。

## 11.x 的变化

- **11.9**：惰性宽列写读（`GetEntityLazy` 一类）让宽列实体的 merge 不必整实体物化。
- **11.12**：`rollback_deletion_type_callback` 允许应用在事务回滚时决定删除语义，间接影响 merge 与删除的交互。
- **11.14**：`CompactionFilter::GetMergeOrder` 让压实过滤器参与决定 merge 的合并顺序；`CompactRangeOptions::skip_missing_blob_files` 让含 blob base 的链在 blob 缺失时可跳过而非直接报错。

## Pitfalls

- 不满足结合律：结果随「半合并发生在哪一层」漂移，测试环境往往不暴露。
- `existing == nullptr` 没处理：首次 Merge 直接崩或算出错误值。
- 不设 `max_successive_merges`：热点 key 的链无限增长，读延迟随链长线性上升。
- 认为 Merge 能替代事务：单个 key 的链是原子的，**跨 key 的原子性仍要靠 [Transactions](/docs/CS/DB/RocksDB/Transactions.md)**。
- 把 Delete 与 Merge 混用却不理解截断：Delete 之后更旧的 operand 不会再被读到，这与「删除后重新开始累加」语义一致，但常被误读成「删除会保留旧值」。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Write Path](/docs/CS/DB/RocksDB/Write_Path.md)
- [Read Path](/docs/CS/DB/RocksDB/Read_Path.md)
- [Compaction](/docs/CS/DB/RocksDB/Compaction.md)
- [Transactions](/docs/CS/DB/RocksDB/Transactions.md)
- [LSM Tree](/docs/CS/Algorithms/tree/LSM.md)

## References

1. [Wiki: Merge Operator](https://github.com/facebook/rocksdb/wiki/Merge-Operator)
2. [Wiki: Merge Operator Implementation](https://github.com/facebook/rocksdb/wiki/Merge-Operator-Implementation)
3. [Source: include/rocksdb/merge_operator.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/merge_operator.h)
4. [Source: db/merge_context.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/merge_context.h)
5. [Source: db/merge_helper.cc @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/merge_helper.cc)
