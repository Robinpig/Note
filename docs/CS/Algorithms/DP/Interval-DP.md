## Introduction

区间类动态规划是线性动态规划的扩展：它在分阶段地划分问题时，与阶段中元素出现的顺序和由前一阶段的哪些元素合并而来有很大的关系。区间 DP 以**区间** $[l,r]$ 为状态：大区间的最优解由若干更短的子区间合并而来，通常写成两维状态 $dp[l][r]$，时间复杂度 $O(n^3)$（枚举长度、左端点、分割点各一层）。

区间 DP 的核心是「最后一步如何把区间分成两段」；它与分治有相似的分割形式，但区间 DP 会保存并复用所有子区间的结果，分治则通常只在每层把独立子问题各算一次。总论见 [DP](/docs/CS/Algorithms/DP/DP.md)。

## Filling Order

填充顺序有讲究：必须**先按区间长度从小到大**枚举，再枚举左端点，最后枚举分割点，这样任何 $dp[l][r]$ 所依赖的更短区间都已计算完毕。

```java
for (int len = 1; len <= n; len++) {          // 区间长度
    for (int l = 0; l + len - 1 < n; l++) {   // 左端点
        int r = l + len - 1;
        dp[l][r] = INF;
        for (int k = l; k < r; k++) {         // 分割点
            dp[l][r] = Math.min(dp[l][r],
                dp[l][k] + dp[k + 1][r] + cost(l, r));
        }
    }
}
```

边界通常是 `dp[i][i]`（长度为 1 的区间）以及非法区间的 $+\infty$ 或 $-\infty$。循环顺序写错会让 `dp[l][k]` 尚未计算，得到错误答案却不报错——这是区间 DP 最常见的调试问题。

## Stone Merging

以石子合并为例（$n$ 堆石子，每次合并相邻两堆，代价为两堆重量之和，求全部合并的最小总代价）：

$$
dp[l][r] = \min_{l \le k < r}\big(dp[l][k] + dp[k+1][r]\big) + \text{sum}(l,r)
$$

其中 $\text{sum}(l,r)$ 是区间内石子总重（用前缀和 $O(1)$ 求得）。

**环形变体**（首尾也视为相邻）的做法是把序列复制一倍破环成链，在长度为 $2n$ 的数组上枚举长度不超过 $n$ 的区间，答案为 $\min_{0\le l < n} dp[l][l+n-1]$。

## Matrix Chain Multiplication

**矩阵链乘**（CLRS 经典）：给定矩阵链 $A_1A_2\cdots A_n$，$dp[i][j]$ 为子链 $A_i..A_j$ 的最少数乘次数，分割点 $k$ 处附加代价 $p_{i-1}p_kp_j$：

$$
dp[i][j] = \min_{i \le k < j}\big(dp[i][k] + dp[k+1][j] + p_{i-1}p_kp_j\big)
$$

该转移满足四边形不等式（Monge 性质），可用 Knuth 优化把 $O(n^3)$ 降到 $O(n^2)$，见 [Optimization](/docs/CS/Algorithms/DP/Optimization.md)。

## Palindrome Subsequence

**最长回文子序列**：$dp[l][r]$ 表示区间 $[l,r]$ 内的最长回文子序列长度。两端字符相等时 $dp[l][r]=dp[l+1][r-1]+2$，否则取 $dp[l+1][r]$ 与 $dp[l][r-1]$ 的较大值。注意当两端相等但区间很小时（如 $l=r$ 或 $r=l+1$）不要越界取 $dp[l+1][r-1]$。

若要判断**最长回文子串**（连续），状态含义变为「以 $l$、$r$ 为两端的子串是否回文」，转移为 `s[l] == s[r] && dp[l+1][r-1]`，同样按长度递增填充；也可用 Manacher 算法在 $O(n)$ 时间内求解，见 [string](/docs/CS/Algorithms/string/string.md)。

## Other Typical Models

- **括号匹配 / 表达式划分**：以匹配括号对或运算符位置作为分割点，把区间拆成若干合法段。
- **棋盘 / 消去类**：如移除盒子、戳气球，状态常需附加「区间外还剩多少同类元素」的第三维。
- **区间最值与合法性**：也可用区间 DP 预处理「任意区间是否回文 / 是否合法」，再与外部转移组合。

设计区间 DP 的一般步骤：

1. 定义状态 $dp[l][r]$（必要时加第三维表示附加状态）；
2. 找「最后一次操作 / 最后一个分割点」，写出由更短区间到当前区间的转移；
3. 确定初始化与非法区间；
4. 按长度递增枚举，检查复杂度是否需要四边形不等式优化。

## Common Pitfalls

- **长度循环写反**：从大到小枚举会让子区间尚未求解，结果不可复现。
- **分割点范围错误**：`k` 通常取 $l \le k < r$，若允许空区间或合并任意多段，需要引入虚拟起点或调整转移。
- **边界未特殊处理**：长度为 1、2 的区间通常要单独初始化，尤其是回文类问题。
- **环形问题忘记取最大长度限制**：双倍数组上若枚举长度超过 $n$，会重复绕圈使用同一元素。

## Links

- [DP](/docs/CS/Algorithms/DP/DP.md)
- [Tree-DP](/docs/CS/Algorithms/DP/Tree-DP.md)
- [Optimization](/docs/CS/Algorithms/DP/Optimization.md)
- [Divide and Conquer](/docs/CS/Algorithms/paradigm/Divide-and-Conquer.md)

## References

1. [区间 DP - OI Wiki](https://oi-wiki.org/dp/interval/)
2. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 15.
3. [Introduction to Dynamic Programming - CP-Algorithms](https://cp-algorithms.com/dynamic_programming/intro-to-dp.html)