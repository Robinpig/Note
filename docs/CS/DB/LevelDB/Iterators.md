> [!IMPORTANT]
> 本篇常数与默认值取 LevelDB **1.23**（tag `1.23`，commit `99b3c03`）。

## Introduction

`Get` 找的是「一个键」，迭代器要交的是「一段有序的流」。这个差别带来三个额外问题：**多个来源怎么合并**、**同一个键的多版本怎么折叠成一个**、**反向走为什么比正向贵**。

LevelDB 用四层结构回答它们，每层只解决一件事：

| 层 | 职责 | 对谁可见 |
| :--- | :--- | :--- |
| `DBIter` | 折叠多版本、跳过墓碑、维护快照可见性 | 用户 |
| `MergingIterator` | 把 mem/imm/各层文件的内部键流归并成一条有序流 | `DBIter` |
| `TwoLevelIterator` | 索引块 → 数据块的两级定位，跳过空块 | `MergingIterator` |
| `Block::Iter` | 块内按 restart 数组二分、区间内线性前进 | `TwoLevelIterator` |

![图 1. 迭代器的四层结构与方向代价：读法——用户看到的每个键都经过「归并内部键 → 折叠版本 → 跳过墓碑」三道处理，而 Prev 在每一层都要多付一笔回溯成本](./img/leveldb-iterators.svg)

## Builder of the Stack

`NewInternalIterator` 决定「一次迭代要看几份数据」：

| 来源 | 迭代器 | 顺序 |
| :--- | :--- | :--- |
| `mem_` | 跳表迭代器 | 内部键升序 |
| `imm_` | 跳表迭代器（若存在） | 同上 |
| `Version::current()` | 每个文件一个两级迭代器 | 内部键升序 |

顺序上的关键：L0 文件按**文件号从新到旧**加入列表，L1..L6 按层内键范围加入。因为内部键的比较是「user key 升序，同 key 序号**降序**」，所以归并结果天然把「同键的最新版本」排在前面——这正是 `DBIter` 折叠版本时依赖的前提。

归并本身是所有子迭代器组成的一个数组，每次 `Next` 线性扫一遍取最小（源码注释写明「子迭代器很少，暂不用堆」）：子迭代器数约等于 `1 + 1 + L0 文件数 + 6`，通常在 10 个以内，线性扫描比维护堆更划算。

## Direction Switching

反向遍历的真正代价不在块内，而在**归并层的准备动作**：

| 状态 | `Prev` 的行为 |
| :--- | :--- |
| 当前方向已是 `kReverse` | 只需 `current_->Prev()` + `FindLargest()` |
| 当前方向是 `kForward` | 对**每个非 current 子迭代器**执行 `Seek(key())`，有效则再 `Prev()`，无效则 `SeekToLast()`；然后 `direction_ = kReverse` |

也就是说，第一次反向移动要付出「所有子迭代器各一次 seek」的代价。而每换一次方向，这笔账就要重付一遍——所以「正反混合遍历」是 LevelDB 最差的访问模式，源码里 `MergingIterator::Prev` 的注释直言这是为了正确性而做的重定位。

## Block Seek and Prev

块内定位的起点是 restart 数组：每 16 条记录一个 restart，restart 处的记录完整存储键（`shared = 0`）。

| 操作 | 算法 |
| :--- | :--- |
| `Seek(target)` | 在 restart 数组上二分（`mid = (left + right + 1) / 2`），找到「最后一个 restart 键 < target」，然后在该区间内线性前进，最多 16 条 |
| 优化 | 若当前已有效，用当前位置收缩二分区间：当前键更小就抬高 `left`，更大就压低 `right`，相等直接返回 |
| `Next()` | 区间内前进；跨过 restart 边界时不需要解码 `shared` 前缀（restart 处完整） |
| `Prev()` | **必须回到当前 restart 点，再线性前进到目标前一条**——因为前缀压缩让「上一条」无法直接定位 |

`Prev` 的这一条是 LevelDB 反向遍历比正向慢一个常数的根本原因，与合并层无关，纯属块格式的副作用。

## Version Folding

`DBIter` 的核心是 `FindNextUserEntry(skipping, skip)`，它用一个状态机把内部键流折叠成用户可见流：

| 遇到的记录 | 条件 | 处理 |
| :--- | :--- | :--- |
| 任意 | 序号 > 迭代器固定的 `sequence_` | 视为不可见，跳过 |
| `kTypeDeletion` | — | 记下 user key 到 `skip`，置 `skipping = true`（后续同键全隐藏） |
| `kTypeValue` | 未在跳过状态 | 立即返回，清空 `saved_key_` |
| `kTypeValue` | 在跳过状态且 `user_key <= skip` | 被墓碑或更新版本覆盖，跳过 |
| `kTypeValue` | 在跳过状态且 `user_key > skip` | 新键，返回 |

`Seek(target)` 的做法是「拼一个带 `sequence_` 与 `kValueTypeForSeek` 的内部键去 seek，然后找第一个可返回项」——与 `Get` 的查找键完全一致，这也是 `Get` 可以被看成「只取第一个结果的迭代器」的原因。

反向的 `FindPrevUserEntry` 需要额外保存 `saved_key_` 与 `saved_value_`：反向扫描时「当前看到的键」可能随后被更早版本覆盖，所以必须把候选值缓存下来，直到确认没有更早版本出现。

## Cost Model

把四层的开销叠起来，正反两个方向差别很明显：

| 操作 | 归并层 | 表内 | 块内 |
| :--- | :--- | :--- | :--- |
| `Seek` | n 次子 seek | 每文件一次索引 seek + 一次过滤判断 | restart 二分 + ≤16 条线性 |
| `Next`（同块） | O(n) 比较 | 0 | 1 条前进 |
| `Next`（跨块） | O(n) | 1 次块读（可能命中缓存） | 1 次 seek 到首条 |
| `Prev`（换方向） | n 次重定位 | 0 | — |
| `Prev`（同块） | O(n) | 0 | 回溯到 restart 再前扫 ≤16 条 |

所以「一次全表顺序扫描」的成本主要由**块读 + 每块一次 seek**决定，而「反复前后跳」的成本由**方向切换 + 块内回溯**决定。

## Read Sampling

迭代器也会触发压实，但用的是**按字节抽样**而不是逐次计数：

| 机制 | 数值/行为 |
| :--- | :--- |
| 采样周期 | `kReadBytesPeriod = 1 MiB`，实际周期取 `Uniform(0, 2 MiB)` 的随机值 |
| 触发方式 | 每次解析键时按「本键 + 值的字节数」推移计数器，越界即采样 |
| 采样内容 | 用当前内部键做一次 `ForEachOverlapping`，看它横跨几个文件 |
| 记账条件 | 必须命中 **≥2 个文件**才扣 `allowed_seeks`（只在一个文件里不算读放大） |
| 换算 | 源码注释：1 MB 的读约等于 1 次 seek |

「必须 ≥2 个文件」这个条件把「单文件内的多次覆盖」排除在外——那是压实内部的合并问题，不是读放大。

## Lifetime and Cleanup

迭代器的生命周期与版本解耦，靠三样东西：

| 对象 | 保持方式 |
| :--- | :--- |
| memtable / imm | `Ref()` 后登记清理回调，迭代器析构时 `Unref()` |
| `Version` | 同样 `Ref()`，保证迭代期间文件集合不被释放 |
| 文件句柄 | 表缓存句柄由每个子迭代器持有，压实删文件后句柄仍然有效（`unlink` 延迟到句柄关闭） |

这就是「迭代器不会因为后台压实而失效」的原因：它冻结的是**版本对象**，而不是文件名。代价是一个长期存活的迭代器会一直钉住旧文件，让 `RemoveObsoleteFiles` 无法真正释放磁盘。

## Pitfalls

- **以为迭代器看到的是「最新数据」**：它固定创建时刻的序号，之后所有写入都不可见；要看到新数据必须重建。
- **在迭代中间混用 `Next` 与 `Prev`**：每次换方向都会让所有子迭代器重新定位，性能骤降。
- **认为 `Prev` 是 O(1)**：块内要回到 restart 点再前扫，最坏 16 条；换方向时还要 n 次重定位。
- **用迭代器做「前缀扫描 + 大量 Seek」**：每次 `Seek` 都要付归并层的 n 次子 seek；连续前缀扫描应连续 `Next` 而不是反复 `Seek`。
- **长时间持有迭代器做后台任务**：会钉住整个版本与旧文件，导致空间无法回收。

## Links

- [LevelDB](/docs/CS/DB/LevelDB/LevelDB.md)
- [Read_Path](/docs/CS/DB/LevelDB/Read_Path.md)
- [Table_Format](/docs/CS/DB/LevelDB/Table_Format.md)
- [Cache_And_TableCache](/docs/CS/DB/LevelDB/Cache_And_TableCache.md)
- [Versions_and_Compaction](/docs/CS/DB/LevelDB/Versions_and_Compaction.md)

## References

- 源码：`db/db_iter.cc/.h`、`db/db_impl.cc`（`NewInternalIterator` / `RecordReadSample`）、`table/merger.cc`、`table/two_level_iterator.cc`、`table/block.cc`、`db/version_set.cc`（`RecordReadSample`）、`db/dbformat.h`（`kReadBytesPeriod`）（v1.23）
- 设计文档：`doc/impl.md`
