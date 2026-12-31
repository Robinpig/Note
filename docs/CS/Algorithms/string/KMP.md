## Introduction

KMP（Knuth–Morris–Pratt）算法在 $O(n+m)$ 时间内找出模式串 $P$ 在文本 $T$ 中的所有出现位置。朴素匹配在失配时把模式串整体右移一位、从头再比，浪费了已经匹配成功的前缀信息；KMP 利用**前缀函数**（prefix function，也常记作 $\pi$ 或 `lps`）在失配时把模式串「回退」到仍然匹配的最长真前缀处，从而不回退主串指针，做到线性时间。

设文本 $T$ 长度为 $n$，模式串 $P$ 长度为 $m$（$m \le n$）。匹配过程维护主串下标 $i$ 与模式串下标 $j$：

- 若 $T[i]=P[j]$，两者同时前进；
- 若失配且 $j>0$，令 $j=\pi[j-1]$，即回退到最长公共前后缀；
- 若失配且 $j=0$，只前进 $i$。

总览与 Naive、Rabin-Karp、BM 的对比见 [string-search](/docs/CS/Algorithms/string/string-search.md)。

## Prefix Function

对模式串 $P[0..m-1]$，前缀函数定义为：

$$
\pi[i] = \max\{\,k \mid k < i+1,\ P[0..k-1] = P[i-k+1..i]\,\}
$$

即 $P[0..i]$ 的最长的、既是真前缀又是真后缀的子串长度。直观地说，$\pi[i]$ 告诉我们：如果在 $i$ 之后失配，模式串前缀已经匹配了多少字符可以直接复用。

计算 $\pi$ 的线性递推：

```java
int[] prefixFunction(String p) {
    int m = p.length();
    int[] pi = new int[m];
    for (int i = 1; i < m; i++) {
        int j = pi[i - 1];
        while (j > 0 && p.charAt(i) != p.charAt(j)) {
            j = pi[j - 1];                  // 失配时沿前缀链回退
        }
        if (p.charAt(i) == p.charAt(j)) j++;
        pi[i] = j;
    }
    return pi;
}
```

`while` 循环中 $j$ 每次严格减小，而 $i$ 单调递增，势能分析给出总时间 $O(m)$。也可以把 $\pi$ 理解为有限状态自动机在模式自身上的「跳转表」压缩：完整自动机有 $O(m|\Sigma|)$ 个状态，而 $\pi$ 只占 $O(m)$ 空间。

## Matching

```java
int kmp(String text, String pattern) {
    int[] pi = prefixFunction(pattern);
    int j = 0;
    for (int i = 0; i < text.length(); i++) {
        while (j > 0 && text.charAt(i) != pattern.charAt(j)) {
            j = pi[j - 1];
        }
        if (text.charAt(i) == pattern.charAt(j)) j++;
        if (j == pattern.length()) {
            return i - j + 1;              // 找到一次匹配（从 0 开始）
            // 若继续找全部出现：j = pi[j - 1];
        }
    }
    return -1;
}
```

- 时间 $O(n+m)$，空间 $O(m)$。
- 若要找所有出现位置，在匹配到 $j=m$ 后记录位置，令 $j=\pi[m-1]$ 继续，避免重复利用已匹配信息。
- 主串指针 $i$ 只前进不后退，这是 KMP 线性的根本原因。

## Why It Works

在位置 $i$ 失配时，我们已经知道 $P[0..j-1]=T[i-j..i-1]$。如果直接令 $j=0$，就会重复比较已知匹配的部分；前缀函数 $\pi[j-1]$ 给出 $P[0..j-1]$ 的最长真前缀等于其后缀的长度 $k$，于是存在

$$
P[0..k-1] = P[j-k..j-1] = T[i-k..i-1],
$$

右移 $j-k$ 位后前 $k$ 个字符必然仍匹配，下一次只需从 $P[k]$ 与 $T[i]$ 继续比较。由于 $k$ 是最大的可行值，跳过 $j-k$ 位不会漏掉匹配。

## Related Variants

- **Z 函数**：$z[i]$ 表示字符串 $s$ 与后缀 $s[i:]$ 的最长公共前缀长度；拼接 $P+\#+T$ 后求 Z 函数，在 $z[i]=m$ 处即出现一次匹配，复杂度同为 $O(n+m)$，代码更短但空间为 $O(n+m)$。
- **多模式匹配**：把多个模式串建成 Trie 后配合失配指针，得到 Aho–Corasick 自动机，见待补的 `Aho-Corasick.md`；KMP 可看作它在单模式上的特例。
- **与字符串哈希对比**：Rabin-Karp 更简单、易于处理多模式和二维匹配，但依赖哈希无碰撞或额外验证，见 [Rabin-Karp](/docs/CS/Algorithms/string/Rabin-Karp.md)。

## Links

- [string-search](/docs/CS/Algorithms/string/string-search.md)
- [string](/docs/CS/Algorithms/string/string.md)
- [Rabin-Karp](/docs/CS/Algorithms/string/Rabin-Karp.md)
- [Boyer-Moore](/docs/CS/Algorithms/string/Boyer-Moore.md)
- [Trie](/docs/CS/Algorithms/tree/Trie.md)

## References

1. Knuth, D. E., Morris, J. H. & Pratt, V. R. *Fast Pattern Matching in Strings*, SIAM J. Comput. 1977.
2. [KMP - OI Wiki](https://oi-wiki.org/string/kmp/)
3. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 32.