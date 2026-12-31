## Introduction

字符串匹配（string matching）问题：给定长度为 $n$ 的文本 $T$ 和长度为 $m$ 的模式串 $P$，找出 $P$ 在 $T$ 中的所有出现位置。它是文本编辑器、搜索引擎、DNA 序列分析、日志过滤、入侵检测的基础问题。形式化地，若 $0 \le s \le n-m$ 且 $T[s..s+m-1]=P[0..m-1]$，则称 $s$ 是一个有效位移（valid shift）。

![String Matching](../img/String-Matching.png)

本页是字符串匹配子树的入口：先给出朴素算法与算法总表，各线性 / 亚线性算法的原理见子页，字符串基础与哈希见 [string](/docs/CS/Algorithms/string/string.md)。

## Naive Algorithm

朴素（暴力）算法枚举每个可能的起始位置 $s$，逐字符比较 $P$ 与 $T[s..s+m-1]$，失配则右移一位：

```java
List<Integer> naiveSearch(String text, String pattern) {
    List<Integer> res = new ArrayList<>();
    int n = text.length(), m = pattern.length();
    for (int s = 0; s + m <= n; s++) {
        int j = 0;
        while (j < m && text.charAt(s + j) == pattern.charAt(j)) j++;
        if (j == m) res.add(s);
    }
    return res;
}
```

![Naive String Matcher](../img/Naive-String-Matcher.png)

最坏时间复杂度为 $O((n-m+1)m)$，例如 $T=\text{aaaaa...a}$、$P=\text{aaab}$ 时每个位置都比较到接近末尾才失配；最好情况为 $O(n)$（首字符就失配或立即匹配）。朴素算法没有利用已比较信息，因此在对抗输入下很慢，但实现简单、常数小，短模式或随机文本中常被直接使用。

## Algorithm Overview

| 算法 | 预处理时间 | 匹配时间 | 空间 | 特点 |
| :-- | :-- | :-- | :-- | :-- |
| Naive | 0 | 最坏 $O((n-m+1)m)$ | $O(1)$ | 最简单，利用已匹配信息最少 |
| Rabin–Karp | $O(m)$ | 平均 $O(n+m)$，最坏 $O((n-m+1)m)$ | $O(1)$ | 滚动哈希，易扩展多模式 / 二维 |
| KMP | $O(m)$ | $O(n+m)$ | $O(m)$ | 前缀函数，主串不回退，最坏线性 |
| 有限自动机 | $O(m|\Sigma|)$ | $O(n)$ | $O(m|\Sigma|)$ | 状态转移表，适合固定字母表 |
| Boyer–Moore | $O(m+|\Sigma|)$ | 最坏 $O(nm)$，平均亚线性 | $O(m+|\Sigma|)$ | 从后向前比，坏字符 + 好后缀 |
| BMH / Sunday | $O(m+|\Sigma|)$ | 平均 $O(n)$，最坏 $O(nm)$ | $O(|\Sigma|)$ | 简化版 BM，工程常用 |
| Z 函数 | $O(n+m)$ | $O(n+m)$ | $O(n+m)$ | 拼接后统一处理，代码简洁 |
| 后缀数组 + LCP | $O(n\log n)$ | $O(m\log n + k m)$ | $O(n)$ | 支持多模式、最长重复子串等 |
| Aho–Corasick | $O(\sum \lvert P_i \rvert \cdot \lvert \Sigma \rvert)$ | $O(n + \text{匹配数})$ | $O(\sum \lvert P_i \rvert \cdot \lvert \Sigma \rvert)$ | 多模式匹配，见 [Aho-Corasick](/docs/CS/Algorithms/string/Aho-Corasick.md) |

> 表中 $k$ 为模式出现次数，$|\Sigma|$ 为字符集大小。BM 系列最坏仍为 $O(nm)$，但平均性能是亚线性；对最坏时间有严格要求时选 KMP、Z 或自动机。

## Reading Map

- **KMP**：前缀函数定义、失配回退证明与实现 —— [KMP](/docs/CS/Algorithms/string/KMP.md)
- **Rabin–Karp**：滚动哈希、碰撞验证、多模式与二维匹配 —— [Rabin-Karp](/docs/CS/Algorithms/string/Rabin-Karp.md)
- **Boyer–Moore**：坏字符、好后缀、BMH / Sunday 与复杂度 —— [Boyer-Moore](/docs/CS/Algorithms/string/Boyer-Moore.md)
- **后缀数组**：倍增构造、Kasai LCP、模式匹配与常见应用 —— [Suffix-Array](/docs/CS/Algorithms/string/Suffix-Array.md)
- **后缀自动机**：endpos 等价类、在线构造、出现次数 / 最长公共子串 / 字典序子串 —— [Suffix-Automaton](/docs/CS/Algorithms/string/Suffix-Automaton.md)
- **相关结构与基础**：[string](/docs/CS/Algorithms/string/string.md)（字符串哈希、Manacher）、[Trie](/docs/CS/Algorithms/tree/Trie.md)（前缀树）、[Suffix_Tree](/docs/CS/Algorithms/tree/Suffix_Tree.md)（后缀树）
- **多模式匹配**：[Aho-Corasick](/docs/CS/Algorithms/string/Aho-Corasick.md)（Trie + 失配指针，一次扫描文本匹配整个模式集合）
- **文本索引**：[FM-Index](/docs/CS/Algorithms/string/FM-Index.md)（BWT + LF 映射，在压缩空间内做后向搜索与定位）

## Links

- [string](/docs/CS/Algorithms/string/string.md)
- [KMP](/docs/CS/Algorithms/string/KMP.md)
- [Rabin-Karp](/docs/CS/Algorithms/string/Rabin-Karp.md)
- [Boyer-Moore](/docs/CS/Algorithms/string/Boyer-Moore.md)
- [Suffix-Array](/docs/CS/Algorithms/string/Suffix-Array.md)
- [Trie](/docs/CS/Algorithms/tree/Trie.md)

## References

1. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 32: String Matching.
2. Knuth, D. E., Morris, J. H. & Pratt, V. R. *Fast Pattern Matching in Strings*, 1977.
3. Boyer, R. S. & Moore, J. S. *A Fast String Searching Algorithm*, 1977.
4. [String-searching algorithm - Wikipedia](https://en.wikipedia.org/wiki/String-searching_algorithm)