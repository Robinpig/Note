## Introduction

B-Link-Tree 的设计来源于 1981 年 ACM 论文 *Efficient Locking for Concurrent Operations on B-Trees*，即著名的 **L&Y 论文**（Lehman & Yao）。纯 B+ 树结构无法高效解决并发操作问题：并发的查找与插入可能读到正在被分裂修改的页面，导致查找走错页面或漏掉刚搬移的键。

考虑这样的场景：search(15) 与 insert(12) 并发执行。两者先后准备读取页面 y；在此期间 insert(12) 先完成，并触发节点分裂与层级提升（level up），把键 15 搬到了新页面 y'。于是 search(15) 随后从磁盘读取的仍是旧页面 y，找不到本应存在的 15。

## Key Ideas

B-Link-Tree 在 B+ 树基础上增加两个性质：

1. **右向兄弟指针**：为每个节点（内部节点与叶子节点）增加一个指向右兄弟的指针；
2. **High-Key**：为每个节点引入一个额外的高键 `high-key`，表示该节点及其所有子树中键的上界。

这两个约束带来「安全节点」判定与**螃蟹锁（crabbing / latch coupling）**协议：

- 查找时先读当前节点的 `high-key`：若目标键超过 `high-key`，说明该节点已分裂、目标在右兄弟，于是沿右指针移动到兄弟节点再继续，而不必回退父节点；
- 插入 / 删除时，只有在确认「操作不会导致分裂 / 合并」后才释放父节点的闩锁；否则按「先加子锁再释放父锁」的螃蟹式顺序向下传递，保证同时持有父子路径上的锁时结构不会被其他线程改变。

结果是：**读操作通常无需加锁**（读节点、读 high-key、必要时读右兄弟），写操作只需少量写锁（通常只锁住受影响的节点及其父节点），极大提升了 B+ 树的并发访问性能。在 L&Y 论文的框架下，每次操作最多持有常数个闩锁；后续优化（如 ARIES 风格的 latch coupling、乐观加锁）进一步降低竞争。

```text
search(key):
    node = root
    loop:
        read node without lock
        if key > node.high_key:
            node = node.right_sibling    // 已分裂，向右追踪
            continue
        if node is leaf:
            return lookup(key)
        child = choose_child(node, key)
        node = child
```

## Correctness Intuition

- **分裂不会「丢」节点**：新节点总是出现在旧节点右侧，且旧节点的 `high-key` 被更新；任何读到旧节点的查找若发现键超出 `high-key`，会沿右指针找到新节点，因此不会因为父节点尚未更新而永久错过数据。
- **锁方向固定**：只有在持有父节点闩锁时才获取子节点锁，然后释放父锁，避免死锁；读路径不加写锁，依赖 `high-key + 右指针` 保证结构变化可被观察。
- **节点分裂 / 合并的原子性**：通过「先写新节点、再更新旧节点指针与 high-key、最后更新父节点」的顺序，配合内存屏障与闩锁，保证读者看到的中间状态是可恢复的。

## PostgreSQL and Real Implementations

PostgreSQL 的 BTree 索引实现就是 L&Y 方案的变体，并加入了自己的优化：

- 使用 **buffer manager 页锁**（content lock / page lock）而非全局闩锁；读路径使用共享锁或无锁读配合 `high-key` 风格的 page hint；
- 引入 **LP_DEAD** 等页面内标记与清理机制，处理 MVCC 下的死元组；
- 对 **right-sibling link** 与 `high-key` 的使用经过调整，支持并发插入、分裂、vacuum 与 WAL 回放；
- 相比学术界描述，PostgreSQL 在读路径与分裂协议上做了许多工程化裁剪，以适配其缓冲区管理与崩溃恢复子系统。

数据库实现视角的更多细节见 [BLink-Tree（数据库实现视角）](/docs/CS/DB/Concept/BLink-Tree.md)。

## Trade-offs

- **优点**：读几乎无锁，写锁粒度小，分裂时查找不需要回退父节点；适合高并发 B+ 树索引。
- **代价**：每个节点多一个右指针与高键（空间开销小）；分裂、合并协议复杂，需要严格的内存序与闩锁顺序；读路径可能沿右指针多跳一次，但均摊仍在树高量级。
- **与普通 B+ 树的区别**：B+ 树是数据结构，B-Link-Tree 是**并发访问协议 + 结构扩展**；单线程下二者查询 / 更新复杂度相同。

## Links

- [B Tree](/docs/CS/Algorithms/tree/B-tree.md)
- [BLink-Tree（数据库实现视角）](/docs/CS/DB/Concept/BLink-Tree.md)
- [Tree](/docs/CS/Algorithms/tree/tree.md)

## References

1. Lehman, P. L. & Yao, S. B. *Efficient Locking for Concurrent Operations on B-Trees*, ACM TODS 1981.
2. [PostgreSQL BTree(B-Link-Tree变种) 索引基本实现原理](https://zhuanlan.zhihu.com/p/639226810)
3. [PostgreSQL blink-tree 实现](https://zhuanlan.zhihu.com/p/715415896)