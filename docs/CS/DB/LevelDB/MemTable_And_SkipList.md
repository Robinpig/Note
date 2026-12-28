> [!IMPORTANT]
> 本篇常数与默认值取 LevelDB **1.23**（tag `1.23`，commit `99b3c03`）。

## Introduction

MemTable 是 LevelDB 里唯一「可写、可读、无锁、有序」的内存结构。它由两个部件拼成：**Arena** 负责「一切分配都只前进、只在整体销毁时回收」，**SkipList** 负责「单写多读、不加锁地维持有序」。

理解它的门槛不在跳表，而在两个约束：**每个字节都要被计入 4 MB 预算**，以及**读侧看到的是可能过时但绝不会错的链表**。

![图 1. MemTable 的内存布局：读法——大块 4 KiB 顺序切分，超过 1 KiB 的请求单独开块；跳表节点按高度变长，高度 1 到 12 层由 1/4 概率决定，节点指针越多跳跃越快](./img/leveldb-memtable-skiplist.svg)

## Entry Encoding

每条记录在 memtable 内的字节布局（与 WAL 内的载荷只差一层 `WriteBatch` 头）：

| 字段 | 宽度 | 说明 |
| :--- | :--- | :--- |
| `internal_key_size` | varint32 | 后续「user key + 8 字节尾」的总长 |
| `user_key` | 长度如上 − 8 | 原样存储 |
| `tag` | fixed64 | `seq << 8 \| type`，`type` 只有 0（删除）/ 1（值） |
| `value_size` | varint32 | 值的长度 |
| `value` | 长度如上 | 原样存储 |

有三个设计点值得记住：

- **长度前缀 + 紧凑整数**：变长编码让短键不浪费字节，代价是解码必须顺序走。
- **尾 8 字节里塞序号和类型**：跳表比较靠这 8 字节定序，不需要额外的比较逻辑。
- **删除也是一条记录**：没有「就地抹掉」，只有「写一条墓碑」，这让 memtable 只追加。

## Arena

`Arena` 的规则短到一句话就能说完，但它决定了内存账怎么算：

| 规则 | 数值/行为 |
| :--- | :--- |
| 常规块大小 | 4 KiB（`kBlockSize`） |
| 大请求阈值 | `bytes > kBlockSize / 4`，即 > 1 KiB 就单独开块 |
| 大请求处理 | 不切分、单独 `new char[bytes]`，并把「当前块剩余」标记为不可用 |
| 内存统计 | `MemoryUsage()` = 所有块容量之和 + 当前块已用字节 |

「> 1 KiB 单独开块」这条规则的收益是**避免大对象被切碎**：一个 700 字节的值塞进 4 KiB 块里还能接受，一个 3 KiB 的值切两半就既浪费尾部又让解码跨越块边界。代价是浪费：一个 1.1 KiB 的请求会独占一个 4 KiB 块。

`MemTable::ApproximateMemoryUsage()` 就是 `arena_.MemoryUsage()`，**不包含**跳表的头节点与 `MemTable` 对象本身，也不包含 `imm_`——所以真实驻留内存通常是 `2 × write_buffer_size` 再加一块开销（正在写的 memtable + 正在 flush 的 imm）。

## SkipList Shape

跳表节点是变长的：一个 `Node` 里 `key` 之后跟着 `next_[1]`，实际分配 `sizeof(Node) + sizeof(Node*) × (height − 1)`。高度在节点创建时随机决定：

| 参数 | 值 | 含义 |
| :--- | :--- | :--- |
| `kMaxHeight` | 12 | 最高 12 层，可寻址节点量的上界约 $4^{11}$ |
| `kBranching` | 4 | 每升一层概率 1/4 |
| 期望高度 | 约 1.33 | 平均每个节点的指针开销约 1.33 |

12 层不是随手取的：跳表查找期望比较次数约 $O(\log_4 n)$，1/4 分支下 12 层足以支撑 $4^{11} \approx 4.2 \times 10^6$ 个不同键的最坏情形，而 4 MB 的 memtable 很难塞进更多不同键。

## Insert Path

插入的骨架是「找到每层前驱，再逐层挂链」：

```text
prev[0..11] ← FindGreaterOrEqual(key, prev)   // 每层记一个前驱
断言 x == nullptr 或 x->key != key             // 内部键必唯一（含序号），重复即 bug
新节点 x = NewNode(key, height)
for i in [0, height): x->next[i] = prev[i]->next[i]
for i in [0, height): prev[i]->next[i] = x    // 自底向上，release 语义逐个发布
```

三个细节：

- **前驱数组在栈上**，固定 12 个槽，不分配堆内存。
- **发布顺序自底向上**，每层用 release 语义写指针；读侧观察到某个节点时，它在低层的链一定已经可见。
- **`max_height_` 用 relaxed 原子**：读侧读到旧值只会导致少走几层，不会看到不存在的节点。

这是教科书式的「单写多读无锁跳表」：写者唯一，读者无序；写者不会让读者看到半成品，读者也不会让写者停下。

## Lookup Path

`MemTable::Get` 不是「找到就返回」，而是「seek 之后逐条扫描直到键变化」：

| 步骤 | 行为 |
| :--- | :--- |
| 1 | 用 `LookupKey` 的内部键做 `Seek` |
| 2 | 逐条解码记录，比较 user key |
| 3 | 第一条 user key 不同的记录出现即终止（`NotFound`） |
| 4 | 第一条序号 ≤ 快照的记录决定结果：值为 `kTypeValue` 返回值，为 `kTypeDeletion` 返回 `NotFound` |

之所以必须「扫描」而不是「精确匹配」：同一个 user key 有多条版本记录，要找的是**第一条可见**的那条，跳表的键是内部键，`Seek` 只能定位到「版本区间的开头」。

## In-Place Update

`MemTable` 还留了一个可选入口：`inplace_update_support` 为真时，`Update` 会**就地改写已存在的记录值**，而不是追加新版本。

| 条件 | 行为 |
| :--- | :--- |
| 未开启（默认 `false`） | 只有 `Add`，每次写都追加新记录 |
| 开启 | 键已存在且新值长度 ≤ 旧值长度时，直接覆盖旧值字节 |

这个模式只对「反复覆盖同一键」的场景有意义（例如元数据缓存），且要求调用方保证 `key` 与 `seq` 严格递增。默认关闭也说明一件事：**它破坏了「memtable 只追加」这条不变量**，会牵动并发读的假设。

## Memory Accounting

一个 memtable 到底占多少，可以用一张账看清：

| 组成 | 量级 |
| :--- | :--- |
| Arena 已分配块 | 4 KiB 对齐，末尾块可能只用了一部分 |
| 大对象块 | 每个 > 1 KiB 的请求独占一块，4 KiB 对齐 |
| 跳表指针 | 约每节点 1.33 × 8 字节 |
| 两次并存 | 触发 flush 后新旧 memtable 同时存在 |

所以「`write_buffer_size = 4 MB`」不等于「进程最多用 4 MB 内存」：峰值接近 8 MB 再加上对齐浪费。这也是为什么把 `write_buffer_size` 调到 64 MB 之前，要先算清「写入峰值 × 2」。

## Pitfalls

- **把 `write_buffer_size` 当硬上限**：判定发生在 `Add` 之后的下一次写（`MakeRoomForWrite`），实际可以超出一点；且 `imm_` 未 flush 完时新 memtable 已经在涨。
- **以为大值也走 4 KiB 块**：> 1 KiB 的请求单独开块，写入大值会明显抬高 `MemoryUsage`。
- **以为跳表高度越大越快**：层数由 1/4 概率决定，不是配置项；提高 `kMaxHeight` 只在超大规模下有意义，且会增加每个节点的指针开销。
- **在开启 `inplace_update_support` 后仍假设追加语义**：读到的旧值会被就地改写，快照读的语义不再成立。
- **忘了 memtable 里有墓碑**：扫描 `NotFound` 不代表「这个键从未存在」，只代表「当前快照下不可见」。

## Links

- [LevelDB](/docs/CS/DB/LevelDB/LevelDB.md)
- [Write_Path](/docs/CS/DB/LevelDB/Write_Path.md)
- [Read_Path](/docs/CS/DB/LevelDB/Read_Path.md)
- [Table_Format](/docs/CS/DB/LevelDB/Table_Format.md)
- [Versions_and_Compaction](/docs/CS/DB/LevelDB/Versions_and_Compaction.md)

## References

- 源码：`db/memtable.cc/.h`、`db/skiplist.h`、`util/arena.cc/.h`、`db/dbformat.h`（`LookupKey`、`ValueType`）（v1.23）
- 设计文档：`doc/impl.md`
- Pugh, *Skip Lists: A Probabilistic Alternative to Balanced Trees*（1990）—— 1/4 分支概率与 `kMaxHeight` 的来源
