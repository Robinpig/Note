## Introduction

后缀数组（suffix array）把一个长度为 $n$ 的文本的所有后缀按字典序排序，用一个下标数组 $SA[1..n]$ 表示排序结果：若 $SA[i]=j$，则按字典序第 $i$ 小的后缀是 $T[j..n]$。它占 $O(n)$ 空间，支持模式匹配、最长重复子串、最长公共子串、后缀 LCP 查询等大量字符串问题，是后缀树（见 [Suffix_Tree](/docs/CS/Algorithms/tree/Suffix_Tree.md)）的轻量替代。

配合最长公共前缀数组 $LCP$，后缀数组可以在 $O(n\log n)$ 预处理后以 $O(m\log n)$ 匹配单个模式；虽然单模式匹配不如 KMP 快，但它的**可扩展性**更强。总览见 [string-search](/docs/CS/Algorithms/string/string-search.md)。

## Definition

给定文本 $T[1..n]$，记 $T[i:]$ 为从 $i$ 开始的后缀。后缀数组 $SA[1..n]$ 是 $1..n$ 的排列，满足 $T[SA[1]:] < T[SA[2]:] < \cdots < T[SA[n]:]$。

$LCP$ 数组定义为：

$$
LCP[i] = \operatorname{lcp}\big(T[SA[i]:],\ T[SA[i-1]:]\big) \quad (i \ge 2),
$$

并约定 $LCP[1]=0$。即 $LCP[i]$ 是字典序相邻的两个后缀的最长公共前缀长度。

例如文本 `banana` 的后缀排序为：

| 排名 $i$ | $SA[i]$ | 后缀 |
| :-- | :-- | :-- |
| 1 | 6 | a |
| 2 | 4 | ana |
| 3 | 2 | anana |
| 4 | 1 | banana |
| 5 | 5 | na |
| 6 | 3 | nana |

## Doubling Construction

最常用的构造方法是**倍增 + 排序**：

1. 先按首字符给每个后缀排名 `rank[i]`；
2. 对长度 $2^k$ 的子串，每个位置 $i$ 的键是二元组 `(rank[i], rank[i + 2^{k-1}])`；
3. 对二元组排序并重新编号（rank 压缩），直到 $2^k \ge n$；
4. 最后一轮的排名顺序即 $SA$。

直接比较排序是 $O(n\log^2 n)$；把二元组排序换成**基数排序 / 计数排序**（两轮稳定计数排序，第二关键字先排、第一关键字后排）可做到 $O(n\log n)$。Python / Java 中也可用 `Arrays.sort` 配合比较器实现，复杂度 $O(n\log^2 n)$，小规模够用。

```text
rank[i] = code(T[i])
k = 1
while k < n:
    for i: key[i] = (rank[i], rank[i + k] or -1)
    sort indices 0..n-1 by key     // 计数/基数排序可得 O(n)
    assign new ranks by comparing consecutive keys
    if ranks are all distinct: break
    k *= 2
SA = sorted indices
```

注意：后缀数组构造中通常把越界部分的 rank 设为 -1（或加一个字典序最小的哨兵字符），保证短后缀排在前面。

## Kasai LCP Algorithm

给定 $SA$ 后，$LCP$ 数组可用 Kasai 算法在 $O(n)$ 内求出。核心观察：若从位置 $i$ 开始的后缀与某个后缀的最长公共前缀为 $h$，则从 $i+1$ 开始的后缀与对应后缀的公共前缀至少为 $h-1$。于是维护上一步的 $h$，从 $h-1$ 开始继续比较：

```java
int[] buildLCP(String s, int[] sa) {
    int n = s.length();
    int[] rank = new int[n];
    for (int i = 0; i < n; i++) rank[sa[i]] = i;
    int[] lcp = new int[n];
    int h = 0;
    for (int i = 0; i < n; i++) {
        int r = rank[i];
        if (r == 0) continue;
        int j = sa[r - 1];
        while (i + h < n && j + h < n && s.charAt(i + h) == s.charAt(j + h)) h++;
        lcp[r] = h;
        if (h > 0) h--;
    }
    return lcp;
}
```

总比较次数为 $O(n)$，因为 $h$ 最多增加 $O(n)$ 次、每次循环后减一。

## Applications

- **模式匹配**：模式 $P$ 的出现位置对应 $SA$ 中所有以 $P$ 开头的后缀；二分查找 $P$ 所在的区间即可，时间 $O(m\log n + k m)$（$k$ 为出现次数，每次验证需要 $O(m)$）。
- **最长重复子串**：$\max_i LCP[i]$ 即最长重复子串长度，对应后缀为 $T[SA[i]:SA[i]+LCP[i]-1]$（注意出现两次，若只允许不重叠需额外判断）。
- **最长公共子串**：把两个文本用不在字母表中的分隔符拼接，求 $LCP$ 中来自不同文本的相邻后缀最大值。
- **最长回文子串**：对原串与逆序串拼接求 $LCP$ 也可转化为字符串 LCP 查询。
- **不同子串个数**：所有后缀长度之和减去 $\sum LCP[i]$。

## Links

- [string-search](/docs/CS/Algorithms/string/string-search.md)
- [string](/docs/CS/Algorithms/string/string.md)
- [Suffix Tree](/docs/CS/Algorithms/tree/Suffix_Tree.md)
- [KMP](/docs/CS/Algorithms/string/KMP.md)
- [Hash](/docs/CS/Algorithms/struct/hash.md)

## References

1. Manber, U. & Myers, G. *Suffix Arrays: A New Method for On-Line String Searches*, SODA 1990.
2. Kasai, T. et al. *Linear-Time Longest-Common-Prefix Computation in Suffix Arrays*, 2001.
3. [后缀数组 - OI Wiki](https://oi-wiki.org/string/sa/)
4. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 32.