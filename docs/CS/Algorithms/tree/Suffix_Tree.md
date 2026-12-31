## Introduction

后缀树（suffix tree）是一棵存储给定字符串**所有后缀**的压缩 Trie（radix tree），通常先在字符串末尾附加一个唯一的哨兵字符 `$`。它沿用了 [Trie](/docs/CS/Algorithms/tree/Trie.md) 的前缀共享思想，但把只有单个孩子的路径压缩成一条边，因此长度为 $n$ 的字符串只需 $O(n)$ 个节点，而不是 $O(n^2)$。

对 `S = banana$`，7 个后缀 `banana$`、`anana$`、`nana$`、`ana$`、`na$`、`a$`、`$` 都表示为从根到叶的路径，每个叶子标记该后缀的起始位置。由于哨兵唯一，没有后缀是另一个后缀的前缀，因此每个后缀都真正结束在叶子上。

## Structure

- **边带字符串标签**：边不存单个字符，而是存放源串的一个子串（实现上常用 `(start, end)` 偏移对），只有后缀分叉处才产生内部节点。
- **叶子**：每个叶子对应一个后缀，存储起始下标；子树叶子数即该前缀出现次数。
- **哨兵 `$`**：保证所有后缀互不为前缀，且任何模式匹配都能在叶子上结束。
- **节点数线性**：有 $n$ 个叶子的压缩 Trie 至多有 $2n-1$ 个节点（内部节点度数至少为 2）。
- **构造**：Ukkonen 在线算法可在 $O(n)$ 时间构造，历史上的 Weiner、McCreight 算法也为线性；实现复杂度与常数因子较高。

## What Makes It Fast

在 $O(n)$ 预处理后，许多字符串查询可在关于文本长度亚线性的时间内完成：

| 查询 | 朴素做法 | 后缀树 |
| :-- | :-- | :-- |
| 模式 $P$ 精确匹配 | $O(nm)$ | $O(m + \text{occ})$ |
| 最长重复子串 | $O(n^2)$ | $O(n)$（最深内部节点） |
| 两字符串最长公共子串 | — | $O(n_1+n_2)$（广义后缀树） |
| 最长回文子串 | $O(n^2)$ | 线性（广义后缀树 / 回文树） |
| 出现次数 / 全部出现位置 | $O(n)$ | $O(m + \text{occ})$ |
| 不同子串个数 | — | $O(n)$（各边长度之和） |

**匹配直觉**：从根出发沿模式 $P$ 的字符走边；若边标签比剩余模式长，只需比较模式部分。能完整拼出 $P$ 时，所有出现位置就是该位置子树中的叶子（遍历子树代价 $O(\text{occ})$）；若中途失配或走完边但还有剩余字符，则 $P$ 不出现。

**后缀链接（suffix link）**：内部节点 $v$ 对应子串 $x\alpha$ 时，其后缀链接指向对应 $\alpha$ 的节点。Ukkonen 算法用后缀链接在扩展新字符时快速跳过已匹配部分，从而把总时间压到线性。后缀链接也是许多字符串算法（如最长重复子串、匹配统计）的加速结构。

## Construction Sketch (Ukkonen)

Ukkonen 算法按字符从左到右增量构造后缀树，维护：

- **当前已识别的后缀**对应的活动点（active point：当前节点、边、边内偏移）；
- **剩余后缀数（remainder）**，表示还有多少待扩展的后缀；
- **全局末尾 end**（隐式叶子的边终点随文本增长自动延长）。

每加入一个字符，若不需要分裂则只扩展叶子；需要分裂时创建内部节点与后缀链接，并沿后缀链接跳转。算法采用「在线」方式，可在 $O(n)$ 时间内完成（假设字符集操作 $O(1)$）。由于实现涉及活动点、隐式树、分裂与后缀链接细节，工程上通常使用成熟库（如后缀数组或后缀自动机替代）。

## Trade-offs and Alternatives

- **优势**：一次 $O(n)$ 预处理可回答大量模式查询，广泛用于生物信息学（基因组比对）、重复子串分析、数据压缩研究。
- **劣势**：常数因子大、构造复杂；边存子串偏移与后缀链接使内存访问不连续、缓存不友好，实际内存占用可能很大。
- **替代方案**：
  - [Suffix-Array](/docs/CS/Algorithms/string/Suffix-Array.md)（后缀数组 + LCP）：用字典序排序的后缀起始位置数组实现，配合二分查找与 LCP 支持大部分查询，空间更小、实现更简单；
  - 后缀自动机（SAM）：$O(n)$ 状态、$O(n)$ 转移，适合子串计数、最长公共子串、字典序第 $k$ 小子串；
  - FM-index（基于 BWT）：压缩索引，被 BWA、bowtie 等基因比对工具采用。

## Links

- [Trie](/docs/CS/Algorithms/tree/Trie.md)
- [Radix Tree](/docs/CS/Algorithms/tree/Radix.md)
- [Tree](/docs/CS/Algorithms/tree/tree.md)
- [Suffix Array](/docs/CS/Algorithms/string/Suffix-Array.md)

## References

1. Ukkonen, E. *On-line Construction of Suffix Trees*, Algorithmica 1995.
2. McCreight, E. M. *A Space-Economical Suffix Tree Construction Algorithm*, JACM 1976.
3. [Ukkonen's online algorithm](https://www.cs.helsinki.fi/u/tpkarkka/opetus/2013s/seminar/ukkonen-on-line-construction.pdf)
4. Gusfield, D. *Algorithms on Strings, Trees, and Sequences*.