## Introduction

有序数组可以通过二分实现 $O(\log n)$ 查找，但插入元素时为保持有序需要移动后续元素，代价 $O(n)$；[链表](/docs/CS/Algorithms/struct/linked-list.md)插入是 $O(1)$，但查找必须顺序遍历，代价 $O(n)$（即使链表有序，也不支持随机访问）。

**跳表（skip list）** 由 William Pugh 于 1989 年提出，是一种概率型有序数据结构：它在有序链表上增加多层「快速通道」，使搜索、插入、删除的**平均**时间复杂度均为 $O(\log n)$，同时保留链表插入方便的优点，且实现比平衡树简单得多。Redis 的有序集合（zset）、LevelDB / RocksDB 的 MemTable 都使用跳表变体。

## Structure

跳表按层构建。第 1 层是普通的有序链表；更高层是下层的「快速通道」——下层的一个元素以固定概率 $p$ 出现在它的上一层（常用 $p=1/2$ 或 $1/4$）。

![Fig.1. Skip list](../img/skip-list.png)

- 每层元素在上一层出现的概率独立为 $p$，平均每个元素出现在 $1/(1-p)$ 层中；
- 包含 $n$ 个元素的跳表期望层数为 $\log_{1/p} n + O(1)$；
- 表头（head）是特殊节点，出现在所有层中，层数取 `MaxLevel`。

| 指标 | 平均 | 最坏 |
| :-- | :-- | :-- |
| 空间 | $O(n)$ | $O(n\log n)$ |
| 查找 | $O(\log n)$ | $O(n)$ |
| 插入 | $O(\log n)$ | $O(n)$ |
| 删除 | $O(\log n)$ | $O(n)$ |

> 最坏情况发生在随机晋升极端不均匀时（概率极小）；实际工程接受这种概率性保证，或用确定性平衡结构（红黑树）提供最坏保证。

## Search / Insert / Delete

**查找**：从顶层表头出发，沿当前层向右走，直到下一个节点的 key ≥ 目标；若相等则命中，否则回退到当前节点并下降一层，重复直到第 1 层。回溯查找路径可以证明每层期望步数至多 $1/p$，总期望代价 $O(\frac{1}{p}\log_{1/p} n)$，$p$ 为常数时为 $O(\log n)$。

**插入**：先像查找一样找到每层最后一个 key 小于新 key 的节点，记录路径 `update[level]`；随机生成新节点的层数 `level`（例如不断抛硬币，首次反面即停止，上限 `MaxLevel`）；在第 1..level 层把新节点插入到 `update[i]` 之后。

**删除**：查找目标并记录每层前驱 `update[]`，若找到则在各层摘下该节点并释放。

```java
int randomLevel() {
    int level = 1;
    while (random.nextDouble() < P && level < MAX_LEVEL) level++;
    return level;
}

Node[] update = new Node[MAX_LEVEL];
Node cur = head;
for (int i = MAX_LEVEL - 1; i >= 0; i--) {
    while (cur.next[i] != null && cur.next[i].key < key) cur = cur.next[i];
    update[i] = cur;
}
Node found = (cur.next[0] != null && cur.next[0].key == key) ? cur.next[0] : null;
```

删除与插入对称：找到 `update[]` 后，对每一层判断 `update[i].next[i] == target` 再更新指针（因为目标节点可能没有出现在所有层）。

## MaxLevel

由于层数可以在 $L(n) = \log_{1/p} n$ 处安全截断，通常选 `MaxLevel = L(N)`，其中 $N$ 是元素数量上界。若 $p=1/2$，`MaxLevel = 16` 适合最多 $2^{16}$ 个元素；`MaxLevel = 32` 适合约 40 亿个元素。超过 `MaxLevel` 的随机层被截断到 `MaxLevel`，对查找期望代价影响可忽略。

## Why Skip List

相比平衡树：

- **实现简单**：查找 / 插入 / 删除都是「同一条下降路径 + 指针拼接」，没有旋转、分裂、颜色或平衡因子维护；
- **常数因子小**：算法短、分支少，实际速度常快于红黑树；并发场景可用更细粒度锁或无锁实现（如 Java `ConcurrentSkipListMap`）；
- **空间可调**：$p$ 越大，层数越多、指针开销越大但查找路径越短；$p=1/4$ 时平均每个元素约 $1/(1-p)=1.33$ 个指针，空间接近普通链表；
- **范围查询天然有序**：第 1 层就是完整有序链表，范围扫描直接顺序遍历。

代价是**概率性**而非最坏保证；对最坏延迟有严格要求的场景，红黑树 / B 树仍是首选。

## System Implementations

- **Redis zset**：元素较少时用 `listpack` / `ziplist`，超过阈值后转为「跳表 + 哈希表」——哈希表提供 $O(1)$ 的 score 查询，跳表提供按 score 排序的范围查询与排名；节点带 `backward` 指针支持逆序遍历，`span` 字段支持 $O(\log n)$ 排名查询。
- **LevelDB / RocksDB MemTable**：内存中的有序写缓冲（MemTable）使用跳表，支持并发单写多读（读者无锁跳过正在插入的节点），写入时不加全局锁。
- **Java**：`ConcurrentSkipListMap` / `ConcurrentSkipListSet` 提供线程安全的有序映射，基于无锁 CAS 跳表；`ConcurrentHashMap` 不保证顺序，需排序时二者常配合使用。

## Links

- [Linked List](/docs/CS/Algorithms/struct/linked-list.md)
- [Red-Black Tree](/docs/CS/Algorithms/tree/Red-Black-Tree.md)
- [Array](/docs/CS/Algorithms/struct/array.md)
- [Algorithms](/docs/CS/Algorithms/Algorithms.md?id=data-structures)

## References

1. Pugh, W. *Skip Lists: A Probabilistic Alternative to Balanced Trees*, CACM 1990.
2. [Skip Lists: A Probabilistic Alternative to Balanced Trees (PDF)](https://15721.courses.cs.cmu.edu/spring2018/papers/08-oltpindexes1/pugh-skiplists-cacm1990.pdf)
3. Redis source: `t_zset.c` / `zset.c`.