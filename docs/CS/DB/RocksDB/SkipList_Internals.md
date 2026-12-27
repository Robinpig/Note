> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

[MemTable](/docs/CS/DB/RocksDB/MemTable.md) 只说了「默认 Rep 是跳表」。但在写路径上，跳表是**唯一每插入一条记录都要走一遍**的数据结构，它的内存布局直接决定了两件事：memtable 能装多少条记录，以及并发写能不能真正并行。

RocksDB 没有用教科书里那种「节点是独立 `new` 出来的 struct」的跳表，而是自己写了 `InlineSkipList`。它的设计目标很明确：

| 目标 | 手段 |
| :--- | :--- |
| 每条记录的内存开销尽量小 | 节点与 key 拼在同一块 arena 内存里，高层的 next 指针存在节点**之前**，省掉长度/指针字段 |
| 插入不重复比较 | 用 `Splice` 缓存上一次的搜索路径 |
| 多线程可并发插 | 每层 `CAS` 发布，失败就在本层重找 |
| 迭代不复制 | 迭代器只持指针，遍历的就是 arena 里的原字节 |

顺序写入（`hint`）、批量点查（finger search）、估条目数（Poisson 近似）都是在同一套结构上做的加法。

![图 1. InlineSkipList 的内存布局：读法——一个节点的高层 next 指针排在节点之前、key 字节排在节点之后，三者是一块连续分配；Splice 缓存 prev/next 数组，插入时先查 splice 再 CAS 发布](./img/rocksdb-skiplist-node.svg)

## Node Layout

节点不是普通结构体，而是「指向自定义内存的指针」。一次分配的长度是：

```text
8 字节 × (height - 1)   // 存在节点之前的高层指针 next_[-1]..next_[-(height-1)]
+ sizeof(Node)          // 只含 next_[0]
+ key_size              // 紧跟节点之后
```

三个后果：

- **`Key()` 就是 `&next_[1]`**：key 紧接在最低层指针后面，取 key 不需要额外字段。
- **第 `n` 层指针是 `&next_[0] - n`**：层号越大，地址越靠前。这样 `next_[0]` 永远在固定偏移，代码只需一个基址。
- **高度不需要存**：链接进链表后，遍历时「从第几层走进来」本身就证明了该节点有这个高度。只有 `AllocateKey → Insert` 之间需要传高度，实现里借用 `next_[0]` 这 8 字节暂存（`StashHeight` / `UnstashHeight`），插入时被真实指针覆盖。

节点一旦链接就**永不删除**，也永不变更 key 与高度，只有 next 指针会被替换。这条不变量是「无锁读」的基础：读者观察到某个指针时，被指向的节点一定已经完整初始化。

平均开销因此很低：默认分支因子 4，高度分布是 `P(h ≥ 2) = 1/4`、`P(h ≥ 3) = 1/16`……期望高度 `1 + 1/(4-1) ≈ 1.33`，即平均每条记录多付约 0.33 个指针（≈ 2.7 字节），其余全是 key 本身的字节。

## Height and Randomness

```text
kMaxHeight = 12（构造默认）；kMaxPossibleHeight = 32（硬上限，用于栈上临时数组）
kBranching = 4
kScaledInverseBranching = (Random::kMaxNext + 1) / kBranching
RandomHeight(): height = 1; while (height < kMaxHeight && rnd.Next() < kScaledInverseBranching) ++height;
```

把「以 1/4 的概率升高」写成「随机数与缩放后的阈值比较」，是为了避免浮点与取模。头节点按 `kMaxHeight` 分配，所以最高层始终有哨兵。

`max_height_` 是 `RelaxedAtomic<int>`，初始为 1，随插入到更高层的节点而增长。读路径用 `GetMaxHeight()` 取当前值，因此**并发插入一个更高节点时，读者无需加锁**，最坏只是暂时少走一层。

`kMaxPossibleHeight = 32` 的存在是为了让并发插入能在栈上开 `Node* prev[32] / next[32]`，不必按 `kMaxHeight` 动态分配。

## Splice and Hints

`Splice` 是一组 `prev_[] / next_[]` 快照，不变量是：

```text
prev_[i+1].key <= prev_[i].key < next_[i].key <= next_[i+1].key
```

也就是说，如果键被第 `i` 层夹住，就被所有更高层夹住。但**并不要求** `prev_[i]->Next(i) == next_[i]`——中间可能已经被别人插了节点。这正是它的价值：可以复用旧路径，只在发现失效的层重算。

两条使用路径：

- `Insert(key)`：用列表自带的 `seq_splice_`，要求**无并发**，一次性走完所有层。
- `InsertWithHint(key, &hint)`：调用方自带 splice，`allow_partial_splice_fix = true` 时只修复到「真正需要」的层，插入成本从 `O(log N)` 摊薄成 `O(log D)`（D 是从 splice 到目标位置的节点数）。顺序写入时 D 很小，这就是 hint 的意义。

`MemTableRep::InsertWithHint` 与 `SkipListFactory(lookahead)` 是两件不同的事：前者是写侧 splice 复用，后者是**读侧**迭代器 seek 时从上一次位置起步、最多走 `lookahead` 步。两者都针对「局部性好的访问」，但作用在两端。

## Concurrent Insert

`InsertConcurrently` 先在栈上拿 `prev/next` 与 splice，然后按层做 CAS：

1. 第 0 层先检查**重复键**（相等即返回 false，因为 memtable 的内部键含 seqno，正常不会重复，重复意味着上层逻辑出错）；
2. 每层 `NoBarrier_SetNext(i, next_[i])` 后，对 `prev_[i]` 做 `CASNext(i, 期望的 next_[i], 新节点)`；
3. CAS 失败 → 说明有人抢先插了这个位置，用当前 `prev_[i]` 为起点 `FindSpliceForLevel` 重新夹逼，再试；
4. 若在第 `i>0` 层重找过，说明「第 i 层到第 i-1 层」的夹逼关系可能被破坏，标记 `splice_is_valid = false`，插入结束后不更新 splice。

`NoBarrier_SetNext` 先写、`SetNext`（release）后发布，保证读者看到新节点时它的所有字段已就绪。第 0 层的重复检查同时也是**顺序不变量**的守卫：只要第 0 层有序，更高层的有序性由「只在夹逼正确时链接」保证。

这套协议只允许**一个线程独占一个 splice**：`seq_splice_` 只在非并发路径用，并发路径的代价值是每层都可能重试。

## Insert End-to-End

一次插入在 memtable 里的完整路径，六个动作各有其不可省的理由：

| 步骤 | 动作 | 为什么必须在这里 |
| :--- | :--- | :--- |
| 1 | `AllocateKey(len)` → `AllocateNode(len, RandomHeight())` | 高度必须在分配时定，因为高层指针区的长度决定分配大小 |
| 2 | `StashHeight(height)` 写进 `next_[0]` | 高度传不到 `Insert`，只能借这 8 字节暂存 |
| 3 | 调用方把内部键写进 `Key()` 指向的字节 | key 与节点同块，写完即就绪，不需要二次拷贝 |
| 4 | `FindSpliceForLevel` 逐层夹逼（或复用 splice） | 得到每层的 `prev/next` |
| 5 | 逐层写 `next` 并发布（release / CAS） | 读者按 acquire 读到指针时，节点已完整 |
| 6 | 更新 splice（`prev_[i] = x`） | 为下一条插入省掉从顶层下滑 |

第 5、6 步的顺序是并发正确性的关键：**先让节点可见，再更新自己的 splice 缓存**。反过来会让下一条插入沿着一个尚未发布的节点继续找，读到未初始化内存。

## Accounting

内存账很容易算错，因为它有三层：

```text
单条记录 = 8 × (height - 1) + 8 + key_size      // 节点本体（含 next_[0]）
          期望 height = 1.33（分支 4） → 平均约 key_size + 10.7 字节
arena 块 = arena_block_size（默认 write_buffer_size/10，取 4 KiB 对齐，≤ 1 MB）
memtable 总量 ≈ arena 已分配 + range_del 表 + rep 自身
```

所以 `write_buffer_size = 64 MB` 并不意味着「64 MB 的键值数据」：里面还有每个节点的指针开销、arena 块尾部碎片（最后一块用不满就浪费）、以及区间墓碑表。经验值是**有效载荷约占配置的 70%–85%**，这也是 `ShouldFlushNow` 用 arena 分配量而不是「记录字节数」判断的原因。

## Iteration and Estimation

迭代器只持 `Node*`，`Next()` 就是 `Next(0)`，`Prev()` 走的是 `prev` 侧（`InlineSkipList` 通过节点前的指针数组支持双向遍历）。`Seek` 从当前 `max_height` 往下逐层收缩；`RandomSeek` 用随机层数制造均匀采样，用于 `UniqueRandomSample` 这类近似统计。

条目数估算是概率论的活：某层的条目数在「第 0 层条目数」上服从二项分布，而二项分布在均值较大时非常接近 Poisson，标准差 `√x`。所以做法是——**找一个在该范围内至少有几十条记录的层，用观测数乘以 `kBranching^level` 反推第 0 层**，几十条时 P99 相对误差已经落到 50% 量级；层太低（条目太少）反而噪声大。这解释了一个反直觉现象：**范围很窄的估算比范围宽的更不准**，因为窄范围内高层几乎为空。

## Why Not Other Structures

| 结构 | 在 memtable 场景的短板 |
| :--- | :--- |
| B+ 树 | 插入要分裂、要改页内布局，并发控制复杂，且 key 变长时空间利用率差 |
| 红黑树 | 每节点 3 个指针 + 颜色，开销比跳表期望值高；并发插入要旋转 |
| 静态排序数组 | 插入 O(n) 搬移，不可接受 |
| 哈希表 | 不支持有序遍历，flush 时还得整体排序（`VectorRep` / `HashLinkList` 的取舍见 [MemTable](/docs/CS/DB/RocksDB/MemTable.md)） |

跳表在这个场景赢在三处：插入只改局部指针、天然有序、无锁读 + CAS 写可行。

## Pitfalls

- **别把 `kMaxHeight` 当调优项**：改高会放大每条记录的指针开销，改低会让尾部变长；12 / 4 是长期验证过的平衡点。
- **`Insert` 返回 false 不是错误**：表示「已存在相等键」，正常路径不应发生，发生就查上层是否漏了 seqno。
- **hint 与并发不能混用**：同一 hint 不能被两个线程同时用；`InsertWithHintConcurrently` 会退化成堆分配 splice，代价更高。
- **`ApproximateNumEntries` 不是精确计数**：用它做容量决策会偏差，容量判断要走 `ApproximateMemoryUsage`。
- **节点永不回收**：memtable 的生命周期就是 arena 的生命周期，别指望单条记录被释放。

## Links

- [MemTable](/docs/CS/DB/RocksDB/MemTable.md)
- [Write_Path](/docs/CS/DB/RocksDB/Write_Path.md)
- [Concurrency](/docs/CS/DB/RocksDB/Concurrency.md)
- [Iterators](/docs/CS/DB/RocksDB/Iterators.md)
- [CompactionIterator](/docs/CS/DB/RocksDB/CompactionIterator.md)

## References

- 源码：`memtable/inlineskiplist.h`、`memtable/skiplistrep.cc`、`include/rocksdb/memtablerep.h`（v11.14.0）
- Wiki: RocksDB Wiki → https://github.com/facebook/rocksdb/wiki
