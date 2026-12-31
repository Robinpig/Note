## Introduction

**回文树**（Palindromic Tree，又称 **Eertree**）是管理一个字符串所有**回文子串**的树形数据结构：每个节点代表一个不同的回文子串，边表示在回文两侧同时添加同一个字符。它能在 $O(n\cdot|\Sigma|)$（或哈希转移 $O(n\log|\Sigma|)$）时间内在线构造，节点数不超过 $n+2$，因此能快速回答「不同回文串个数」「每个回文串出现次数」「最长回文子串」「按回文划分的最少段数」等问题。

回文树与 [Suffix-Automaton](/docs/CS/Algorithms/string/Suffix-Automaton.md) 思想相通：都是把「子串等价类」压缩成自动机状态并用后缀链接维护最长真后缀，但回文树只保留回文结构，构造更简单。字符串基础见 [string](/docs/CS/Algorithms/string/string.md)。

## Structure

回文树有两个特殊根：

- 根 0：长度 `len = -1` 的虚根（方便处理单个字符回文）；
- 根 1：长度 `len = 0` 的空回文根。

每个普通节点维护：

- `len`：该节点回文串的长度；
- `link`：**最长回文真后缀**对应的节点；
- `next[c]`：在两端加字符 $c$ 后形成的新回文节点；
- `occ`（可选）：该回文串在字符串中的出现次数。

两个根的 `link` 互指（或都指向长度 -1 的根）。因为每次往字符串末尾添加一个字符，**至多新增一个不同回文串**（最长的回文后缀），所以总节点数不超过 $n+2$。

## Construction

设当前已处理字符串 $S[0..i-1]$，当前最长回文后缀节点为 `last`。加入字符 $c = S[i]$：

1. 从 `cur = last` 出发，沿 `link` 回退，直到找到一个节点满足 `S[i - len[cur] - 1] == c`（下标不越界）——这个字符能与 `cur` 代表的回文构成更长的回文；
2. 若 `cur.next[c]` 已存在，则 `last = cur.next[c]`，该回文已出现过；
3. 否则新建节点 `now`，`len[now] = len[cur] + 2`：
   - 若 `len[now] == 1`，令 `link[now] = 空回文根`；
   - 否则从 `cur.link` 继续沿 `link` 找第一个可扩展的节点 `p`，令 `link[now] = p.next[c]`（该节点必然已存在，因为长度更短、出现更早）；
4. 把 `cur.next[c] = now`，`last = now`。

```java
int add(int pos) {                      // s[pos] 为当前字符
    int cur = last;
    while (true) {
        int curlen = len[cur];
        if (pos - 1 - curlen >= 0 && s[pos - 1 - curlen] == s[pos]) break;
        cur = link[cur];
    }
    if (next[cur].containsKey(s[pos])) {
        last = next[cur].get(s[pos]);
        occ[last]++;
        return last;
    }
    int now = newNode(len[cur] + 2);
    next[cur].put(s[pos], now);
    if (len[now] == 1) {
        link[now] = 1;                  // 空回文根
    } else {
        int p = link[cur];
        while (true) {
            int plen = len[p];
            if (pos - 1 - plen >= 0 && s[pos - 1 - plen] == s[pos]) break;
            p = link[p];
        }
        link[now] = next[p].get(s[pos]);
    }
    last = now;
    occ[now] = 1;
    return now;
}
```

- 均摊 / 总时间：$O(n|\Sigma|)$（数组转移）或 $O(n\log|\Sigma|)$（`HashMap` / `TreeMap` 转移）；回退沿 `link` 的复杂度可均摊分析；
- 空间：节点数至多 $n+2$，每个节点存转移与 `link`。

**为什么沿 link 回退总时间线性**：类似 KMP / AC，每次成功添加的字符会为后续提供更长的回文后缀，回退次数与字符串长度线性相关；严格证明可用势能（`last` 深度变化）分析，实际实现中摊还很快。

## Common Operations

### Occurrence Count

构造时每个新节点 `occ = 1`（或每次落到已有节点 `occ++`），然后按 `len` 从大到小、沿 `link` 累加：

$$
occ[link[v]] \mathrel{+}= occ[v].
$$

由于 `link[v]` 是 $v$ 的最长回文真后缀，每个回文串出现时其后缀也出现，累加后得到每个不同回文串的总出现次数；答案类问题（如出现次数最多的回文串）即可统计。

### Distinct Palindromes and Longest Palindrome

- **不同回文串个数** = 节点总数减去 2 个根；
- **最长回文子串** = 所有节点 `len` 的最大值（也可记录对应结束位置）；
- **所有回文串总出现次数** = 对每个节点 `occ` 求和（按出现位置计），或按「不同回文串」求 `occ` 之和。

### Palindromic Partition and DP

在回文树上做 DP 可求「把字符串划分成最少回文串段数」：

- 简单版本：设 `dp[i]` 为前缀 $S[0..i-1]$ 的最少回文划分数，枚举以 $i$ 结尾的回文串（沿 `last` 的 `link` 链可枚举所有回文后缀），转移 `dp[i] = min(dp[i-len[v]] + 1)`；最坏 $O(n^2)$，但随机串上很快；
- 优化版本（Series Links / 回文树 + 差分）：利用回文后缀的等差数列结构（`diff[v] = len[v] - len[link[v]]`，`seriesLink` 指向下一个不同 `diff` 的祖先），把每次转移压到 $O(\log n)$ 甚至 $O(n)$ 总时间，是 OI / 竞赛中经典的 palindromic factorization 优化。

### Other Uses

- **双端队列 / 双倍回文**：回文树支持在两端加字符（需要维护双端 `last` 与两端回文）；
- **回文自动机匹配**：在多个文本上扫描并统计模式回文出现次数；
- **回文子序列计数**：与 DP 结合，统计不同回文子序列；
- **Manacher 对比**：Manacher 求最长回文 / 所有中心半径是 $O(n)$ 且更简单，但不直接枚举「不同回文种类及出现次数」；回文树侧重去重与结构性统计。

## Comparison with Manacher and Suffix Automaton

| 结构 | 解决的问题 | 时间 | 空间 | 特点 |
| :-- | :-- | :-- | :-- | :-- |
| Manacher | 最长回文、所有中心回文半径 | $O(n)$ | $O(n)$ | 实现最简单，不擅长按回文种类聚合 |
| 回文树（Eertree） | 不同回文计数、出现次数、回文划分 DP | $O(n\log|\Sigma|)$ | $O(n)$ | 节点 = 不同回文，支持在线 |
| 后缀自动机 | 所有子串等价类、出现次数、LCS、字典序子串 | $O(n)$ | $O(n)$ | 面向任意子串，不专门利用回文对称 |

## Links

- [string](/docs/CS/Algorithms/string/string.md)
- [Suffix-Automaton](/docs/CS/Algorithms/string/Suffix-Automaton.md)
- [string-search](/docs/CS/Algorithms/string/string-search.md)
- [DP](/docs/CS/Algorithms/DP/DP.md)

## References

1. Rubinchik, M. & Shur, A. M. *Eertree: An Efficient Data Structure for Processing Palindromes in Strings*, 2015.
2. [回文树 - OI Wiki](https://oi-wiki.org/string/pam/)
3. [Palindromic tree - CP-Algorithms](https://cp-algorithms.com/string/manacher.html)（Manacher 对比）