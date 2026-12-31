## Introduction

Rabin-Karp 算法用**滚动哈希**（rolling hash）在平均 $O(n+m)$ 时间内完成单模式串匹配，并易于扩展到多模式匹配与二维模式匹配。它把长度为 $m$ 的窗口看成某个进制下的整数，比较窗口与模式串的哈希值；哈希相等时再逐字符验证，以避免碰撞带来的误判。

总览见 [string-search](/docs/CS/Algorithms/string/string-search.md)；字符串哈希基础见 [string](/docs/CS/Algorithms/string/string.md)。

## Rolling Hash

取一个基数 $b$（如 131 或 256）和模数 $M$（如 $10^9+7$），把字符串 $s[0..m-1]$ 映射为：

$$
H(s) = \sum_{i=0}^{m-1} s[i]\cdot b^{m-1-i} \bmod M.
$$

当窗口从 $T[s..s+m-1]$ 右移到 $T[s+1..s+m]$ 时，可以 $O(1)$ 更新：

$$
H_{\text{next}} = \big(H - T[s]\cdot b^{m-1}\big)\cdot b + T[s+m] \pmod M.
$$

因此只需 $O(m)$ 预处理模式串与首个窗口，之后每个长度为 $m$ 的窗口在 $O(1)$ 时间得到哈希值。

```text
p = hash(P[0..m-1])
h = hash(T[0..m-1])
for s = 0 to n - m:
    if h == p:
        if verify(P, T[s..s+m-1]): report s
    if s < n - m:
        h = ((h - T[s] * b^(m-1)) * b + T[s+m]) mod M
```

## Collisions

哈希匹配不等于字符串相等：不同字符串可能得到相同哈希值（碰撞）。处理方式有两种：

- **验证**：哈希相等后用 $O(m)$ 比较字符，最坏情况 $\Theta((n-m+1)m)$，但随机数据 / 良好哈希下平均 $O(n+m)$。
- **双哈希**：同时用两组 $(b_1,M_1)$、$(b_2,M_2)$，碰撞概率降到极低；适用于只比较哈希值的场景（如子串去重、最长公共回文等）。

模数选择应避免常见攻击与特殊构造；若使用 $2^{64}$ 溢出作为自然取模，需要接受其碰撞模型或配合验证。更不能把哈希相等当作绝对相等用于安全敏感比较。

## Complexity

- 预处理：$O(m)$；
- 匹配：平均 $O(n+m)$；最坏 $O((n-m+1)m)$（所有窗口哈希都碰撞且需要验证，或朴素逐字符比较）。
- 空间：$O(1)$ 额外（不计模式 / 文本存储）。

## Extensions

- **多模式匹配**：把所有长度为 $L$ 的模式串哈希存入哈希集合，再对文本所有长度 $L$ 窗口滚动哈希，$O(n+\sum |P_i|)$ 期望时间筛出候选；碰撞时再验证。这是入侵检测、代码查重、DNA 序列比对的常见方案。
- **二维匹配**：先对每一行做滚动哈希，再对行哈希序列做纵向滚动哈希，把二维窗口匹配降为逐行一维匹配。
- **最长重复子串 / 最长公共子串**：二分长度 $L$ 并用滚动哈希求所有长度 $L$ 子串的哈希集合，判断是否有重复；时间 $O(n\log n)$，是 suffix array / suffix automaton 的低成本替代。

## Links

- [string-search](/docs/CS/Algorithms/string/string-search.md)
- [KMP](/docs/CS/Algorithms/string/KMP.md)
- [Boyer-Moore](/docs/CS/Algorithms/string/Boyer-Moore.md)
- [hash](/docs/CS/Algorithms/struct/hash.md)

## References

1. Karp, R. M. & Rabin, M. O. *Efficient Randomized Pattern-Matching Algorithms*, IBM J. Res. Dev. 1987.
2. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 32.
3. [Rabin-Karp - OI Wiki](https://oi-wiki.org/string/hash/)