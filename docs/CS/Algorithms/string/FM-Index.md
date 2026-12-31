## Introduction

**FM-index**（Full-text Index in Minute space，Ferragina & Manzini，2000）是基于 **Burrows–Wheeler Transform（BWT）** 的高压缩全文索引结构。它把文本的后缀数组与 BWT 结合，用极小的空间支持：

- **count(P)**：模式 $P$ 在文本中出现的次数；
- **locate(P)**：所有出现位置（借助采样后缀数组）；
- **extract(l, r)**：随机访问原文本片段（借助采样 BWT 与 LF 映射）。

在基因组比对工具 BWA、Bowtie 等中，FM-index 是核心索引；它与 [Suffix-Array](/docs/CS/Algorithms/string/Suffix-Array.md)、[Suffix-Automaton](/docs/CS/Algorithms/string/Suffix-Automaton.md) 同属全文索引家族，但空间可压缩到接近信息论下界。

## Burrows-Wheeler Transform

对文本 $T$（末尾加唯一哨兵 `$`，且 `$` 字典序最小）做所有循环移位并按字典序排序，取排序后矩阵的**最后一列**即 BWT $L$；第一列 $F$ 是排序后的首字符列（也就是 $T$ 的字符按字典序排序）。

例子：`banana$` 的排序循环移位与最后一列略；关键性质：

- BWT 可逆：由 $L$ 与 `$` 位置可恢复原串；
- BWT 与后缀数组的关系：排序循环移位（带哨兵）等价于按后缀排序，因此 $L[i]$ 是后缀数组中第 $i$ 个后缀的**前一个字符**；$L$ 的每一行与 $F$ 的对应行通过 **LF 映射** 关联；
- BWT 把相同字符聚集，利于游程编码 / 熵编码压缩；基于 BWT 的压缩索引可在 $O(n)$ 甚至 $o(n)$ 位（压缩后）空间支持搜索。

## LF Mapping and Rank/Select

定义：

- $C[c]$：文本中字典序小于 $c$ 的字符总数（即字符 $c$ 在 $F$ 中第一次出现的位置）；
- $Occ(c, i)$：$L[0..i-1]$ 中字符 $c$ 的出现次数（前缀计数）。

则 $L$ 中位置 $i$ 的字符 $c = L[i]$ 在 $F$ 中对应的位置（LF 映射）为：

$$
LF(i) = C[c] + Occ(c, i).
$$

即「$L$ 中第 $k$ 个 $c$ 对应 $F$ 中第 $k$ 个 $c$」。反复应用 $LF$ 可把位置在文本中向左移动一位，从而可以按原文本逆序重建 / 提取字符。

**Rank 查询**（$Occ(c,i)$）是 FM-index 的核心操作：用**小波树（wavelet tree）**或分块位向量（checkpoints + popcount）可在 $O(\log|\Sigma|)$ 或 $O(1)$（位向量 rank 的 succinct 实现）时间内完成，空间为 $n\log|\Sigma|$ 位（压缩后更小）。

## Backward Search

FM-index 的搜索从模式的**末尾向前**进行，维护后缀数组区间 $[l, r)$，表示当前已匹配后缀的前缀范围。初始 $[l,r) = [0,n)$。加入模式字符 $c$（从右向左）时：

1. 计算 $l' = C[c] + Occ(c, l)$；
2. 计算 $r' = C[c] + Occ(c, r)$；
3. 若 $l' = r'$，模式不出现，返回空；
4. 否则新区间 $[l', r')$ 即匹配 $cP$ 的后缀范围。

模式所有字符处理完后，区间大小 $r-l$ 即出现次数；若需要所有出现位置，区间中每个后缀在文本中的位置可通过后缀数组（或采样 + LF 映射）求出。

```text
count(P):
    l = 0, r = n
    for c in reverse(P):
        l = C[c] + Occ(c, l)
        r = C[c] + Occ(c, r)
        if l >= r: return 0
    return r - l
```

- 搜索时间：$O(|P|\log|\Sigma|)$（小波树 rank）或 $O(|P|)$（常数时间 rank 的位向量实现）；
- 空间：文本长度的 $O(n\log|\Sigma|)$ 位（原始 BWT + rank 结构），经过压缩可接近 $O(n)$ 位甚至更小；
- 支持**双向扩展**（bidirectional FM-index）：同时维护正反向后缀区间，可做模式两侧字符的扩展，是基因组比对中「种子扩展」的基础。

## Locate and Extract

- **Locate**：仅存 BWT 与 rank 结构时无法直接得到位置；通常存储一部分后缀数组采样值（如每隔 $B$ 个位置存一个），查询时通过 $LF$ 映射从采样位置回退到目标后缀，时间 $O(B)$，空间 $O(n/B)$ 个整数。取 $B=\log n$ 可在空间与速度间平衡。
- **Extract(l, r)**：用 LF 映射从位置 $r$ 向前恢复字符，或使用采样的 BWT / 反向 BWT，可在 $O(\text{长度} + B)$ 时间随机访问原文本。

## Applications and Variants

- **基因组比对**：BWA、Bowtie、Bowtie2 等基于 FM-index 做短读段（read）比对，利用后向搜索与双向扩展；FM-index 的低内存使大基因组索引可以常驻内存。
- **压缩全文检索**：在压缩空间上做 count / locate / extract，适合日志、文档归档与移动端全文搜索。
- **BWT 压缩**：bzip2 使用 BWT + MTF + RLE + Huffman；FM-index 可视为「可搜索的 BWT 压缩」。
- **r-index**：基于 BWT 游程（runs）的索引，空间与 BWT 游程数 $r$ 线性（通常远小于 $n$），支持 count / locate，是重复性高的基因组数据上的新一代索引。
- **To-FM / 后缀树结合**：FM-index 可看作后缀树的压缩表示，与 [Suffix Tree](/docs/CS/Algorithms/tree/Suffix_Tree.md)、后缀数组共享后缀排序核心。

## Comparison

| 结构 | 空间 | count 查询 | 特点 |
| :-- | :-- | :-- | :-- |
| 后缀数组 + 二分 | $O(n)$ 个整数（$O(n\log n)$ 位） | $O(m\log n)$ | 简单直观，空间较大 |
| 后缀自动机 | $O(n)$ 状态 | $O(m)$ | 支持子串统计、LCS，不擅长 locate |
| FM-index | $O(n)$ 位（可压缩） | $O(m\log|\Sigma|)$ 或 $O(m)$ | 压缩空间、支持 locate / extract、双向扩展 |
| r-index | $O(r)$（$r$ 为 BWT 游程数） | $O(m\log\log n)$ 等 | 重复性高文本上极省空间 |

## Links

- [string](/docs/CS/Algorithms/string/string.md)
- [Suffix-Array](/docs/CS/Algorithms/string/Suffix-Array.md)
- [Suffix-Automaton](/docs/CS/Algorithms/string/Suffix-Automaton.md)
- [Suffix Tree](/docs/CS/Algorithms/tree/Suffix_Tree.md)
- [Compress](/docs/CS/compress/Compress.md)

## References

1. Ferragina, P. & Manzini, G. *Opportunistic Data Structures with Applications*, FOCS 2000.
2. [FM-index - Wikipedia](https://en.wikipedia.org/wiki/FM-index)
3. Gagie, T., Navarro, G. & Prezza, N. *Optimal-Time and Space-Efficient Indexes for Highly Repetitive Collections*, 2018.
4. [BWA documentation](https://bio-bwa.sourceforge.net/)