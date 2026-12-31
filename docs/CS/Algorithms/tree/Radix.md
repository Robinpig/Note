## Introduction

基数树（radix tree，又称 radix trie、compact prefix tree、compressed trie）是对 [Trie](/docs/CS/Algorithms/tree/Trie.md) 的**空间优化**：Trie 中每个节点只存一个字符，一条只含独生节点的链会被基数树**压缩成一条边**——边的标签可以是一串字符（或一段子串的起止偏移），而不是单个字符。

压缩的效果：把 $m$ 个总长度为 $L$ 的字符串存进普通 Trie，最坏需要 $O(L)$ 个节点；若它们共享长前缀，基数树的节点数只取决于**分叉点**的数量，对「小集合 + 长字符串」或「大量共享前缀」的场景节省显著。更准确地说，含 $m$ 个键的压缩 Trie 至多有 $2m-1$ 个节点（每个内部节点至少有两个孩子），因此节点数与键的总长度无关。

## Structure and Operations

在基数树中：

- 每条边携带一段非空字符串（实现上常存为 `(start, end)` 区间或指向原键的切片）；
- 内部节点至少有两个孩子（否则会被压缩掉）；
- 叶子节点对应一个完整键，可附带值。

**查找**：从根开始，把查询串与当前边的标签逐字符比较；若边标签是查询串前缀，则沿边走到孩子继续；若在边中间失配或查询串已结束但未到叶子，则不存在；若恰好到达叶子且查询串耗尽，则命中。

**插入**：沿查找路径走，遇到分叉点时比较边标签：

- 查询串与边标签完全匹配：继续向下；
- 在边中间失配：在失配处分裂该边，新建内部节点，把原边后半段和查询串剩余部分分别作为两个孩子；
- 查询串在边中间结束：同样分裂边，把当前键标记为终点（若允许一个键是另一个键的前缀）。

**删除**：删除叶子后，若其父节点只剩一个孩子，把父节点与孩子合并成一条压缩边，维持「无独生节点」不变式。

复杂度（设键长为 $k$）：查找 / 插入 / 删除均为 $O(k)$，与集合大小 $n$ 无关。这是 Trie 家族相对比较树的优势：平衡树需要 $O(\log n)$ 次比较，每次比较可能还要付出字符比较代价；而基数树的路径长度由键长决定，适合键长较短或共享前缀多的场景。

## PATRICIA Trie

当基数 $R=2$（按位而非按字符分支）时，基数树称为 **PATRICIA trie**（Practical Algorithm To Retrieve Information Coded in Alphanumeric）。它的经典用途是**路由表查找**与**整数索引**：键是一串比特，每条边标注「从第几位开始比较、跳过多少位」，查找时直接跳过无关位，落到分叉处再比较。

- **压缩前缀**：二叉 Trie 中只有左孩子的链被跳过，节点只保留分叉位与叶子；
- **最长前缀匹配**：路由表（如 Linux 的 fib trie）利用它按前缀长度匹配转发规则，最长匹配优先；
- 操作与普通基数树一致，只是分裂与合并以位为粒度。

## Radix Tree in Systems

- **Linux 内核基数树 / XArray**：内核的 radix tree（`lib/radix-tree.c`）存的不是字符串，而是**无符号长整数 index**：页缓存（`address_space`）用它把页帧号映射到页描述符。实现按 6 位一层（每层 64 个槽）逐级间接寻址，树高随 index 范围动态增长；插入新 index 时按需扩展层数。现代内核已用 **XArray**（以及基于它的 IDR/IDA）替代旧 radix tree 实现，提供更简洁的 API 与更好的迭代器语义。
- **Go HTTP 路由**：gin（及其前身 httprouter）用基数树组织路由。静态前缀压缩共享，同时支持 `:param` 与 `*wildcard` 两类通配，且规定**静态路由优先于通配路由**。路由查找按段比较而非逐字符，段数远小于 URL 长度，是 radix tree 在 Web 框架中最知名的落地。
- **键值存储**：Redis 的 Stream、某些内存索引在键长且共享前缀多时也使用压缩前缀结构；反向看，哈希表更适合随机长键。

## Trade-offs

| 维度 | 基数树 | 哈希表 | 平衡树 |
| :-- | :-- | :-- | :-- |
| 查找 | $O(k)$，$k$ 为键长 | 期望 $O(1)$ | $O(\log n)$ |
| 前缀查询 | 天然支持（沿路径收集） | 不支持 | 需额外结构 |
| 有序遍历 | 支持（按字典序） | 无序 | 支持 |
| 空间 | 与分叉数相关，长共享前缀省空间 | 与负载因子相关 | 每节点额外存平衡信息 |
| 适用场景 | 长键、共享前缀、路由 / IP 查找 | 纯键值查找 | 需要全序或范围查询 |

> 基数树的关键权衡是**边标签拆分的实现复杂度**与**内存局部性**：压缩边省去了独生节点，但边标签可能指向不连续内存，随机查找时缓存不友好；实际系统常对节点大小、子节点存储方式（数组 / 链表 / 哈希）做针对性优化。

## Links

- [Trie](/docs/CS/Algorithms/tree/Trie.md)
- [Tree](/docs/CS/Algorithms/tree/tree.md)
- [Hash](/docs/CS/Algorithms/struct/hash.md)
- [Suffix Tree](/docs/CS/Algorithms/tree/Suffix_Tree.md)

## References

1. Morrison, D. R. *PATRICIA — Practical Algorithm To Retrieve Information Coded in Alphanumeric*, JACM 1968.
2. [字典树 - OI Wiki](https://oi-wiki.org/string/trie/)
3. Linux kernel documentation: XArray.
4. [httprouter radix tree 实现（tree.go）](https://cdn.jsdelivr.net/gh/julienschmidt/httprouter@master/tree.go)