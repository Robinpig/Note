## Introduction

序列 DP 处理「两个序列（或一个序列上的子序列）」问题，状态通常是双下标 $dp[i][j]$ 或单下标 $dp[i]$。这一族包括最长公共子序列（LCS）、编辑距离、最长上升子序列（LIS）等经典问题；它们的转移都围绕「当前字符是否匹配 / 当前元素接在哪个前驱之后」展开，是字符串算法与生物信息学比对的基础。DP 的总论与状态设计方法见 [DP](/docs/CS/Algorithms/DP/DP.md)。

## Longest Common Subsequence

最长公共子序列（*Longest Common Subsequence, LCS*）求两个序列最长的公共子序列（**不要求连续**）。

它的解法是典型的二维动态规划，大部分比较困难的字符串问题都和这个问题一个套路，比如编辑距离；而且这个算法稍加改造就可以用于解决其他问题。因为子序列类型的问题穷举所有可能的结果都不容易，而动态规划算法做的就是穷举 + 剪枝，所以可以说只要涉及子序列问题，十有八九都需要动态规划来解决。

规定用 $s[-1]$ 表示序列 $s$ 的最后一个元素，用 $s[:-1]$ 表示 $s$ 去掉最后一个元素后的子序列，$\mathrm{LCS}(s_1,s_2)$ 表示 $s_1$ 和 $s_2$ 的 LCS 长度。以 `abcde` 和 `ace` 为例，构造 DP 表（行是 $s_1$ 的前缀，列是 $s_2$ 的前缀）：

| | "" | a | c | e |
| :-- | :-- | :-- | :-- | :-- |
| "" | 0 | 0 | 0 | 0 |
| a | 0 | 1 | 1 | 1 |
| b | 0 | 1 | 1 | 1 |
| c | 0 | 1 | 2 | 2 |
| d | 0 | 1 | 2 | 2 |
| e | 0 | 1 | 2 | 3 |

暂以 1 为下标起点，$dp[i][j]$ 表示 $s_1[1..i]$ 与 $s_2[1..j]$ 的 LCS 长度。例如上表中 $dp[3][2]$ 表示「abc」和「ac」的 LCS 长度为 2；最终答案 $dp[5][3]=3$（一个最长公共子序列是「ace」）。

用两个指针 $i$、$j$ 从后往前看：如果 $s_1[i]=s_2[j]$，那么这个字符一定在 LCS 中；否则 $s_1[i]$ 和 $s_2[j]$ 至少有一个不在 LCS 中，需要丢弃一个：

$$
dp[i][j] =
\begin{cases}
dp[i-1][j-1] + 1, & s_1[i] = s_2[j],\\
\max\big(dp[i-1][j],\ dp[i][j-1]\big), & s_1[i] \ne s_2[j].
\end{cases}
$$

```java
class Solution {
    public int longestCommonSubsequence(String text1, String text2) {
        int M = text1.length();
        int N = text2.length();
        int[][] dp = new int[M + 1][N + 1];
        for (int i = 1; i <= M; ++i) {
            for (int j = 1; j <= N; ++j) {
                if (text1.charAt(i - 1) == text2.charAt(j - 1)) {
                    dp[i][j] = dp[i - 1][j - 1] + 1;
                } else {
                    dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
                }
            }
        }
        return dp[M][N];
    }
}
```

时间 $O(mn)$，空间 $O(mn)$；只求长度时可用两行滚动把空间降到 $O(\min(m,n))$。若还要构造一个具体 LCS，则保留决策来源或完整表回溯：每个 $c[i,j]$ 只依赖 $c[i-1,j]$、$c[i,j-1]$、$c[i-1,j-1]$，给定 $c[i,j]$ 的值可在 $O(1)$ 时间判断计算它时用了哪一项，从而回溯时不必保存整张选择表。

**子串与子序列**：子串（substring）要求连续，子序列（subsequence）不要求。最长公共子串的转移更简单——$dp[i][j]$ 表示以 $s_1[i]$ 与 $s_2[j]$ 结尾的公共子串长度，字符相等时 $dp[i][j]=dp[i-1][j-1]+1$，否则为 0，答案是全表最大值。它与 LCS 同阶 $O(mn)$，但状态含义不同，不可混用。

**相关变体**：

- **最短公共超序列（SCS）**：长度等于 $m+n-\mathrm{LCS}(s_1,s_2)$，因为公共子序列中的字符只需出现一次。
- **删除操作**：只允许删除时，把 $s_1$ 变成 $s_2$ 的最少删除次数同样由 $m+n-2\cdot\mathrm{LCS}$ 给出。
- **位并行加速**：把 DP 表每列压成位向量，用位运算同时更新多个格子，可将 LCS 计算加速约一个字长（64 位）倍，即 $O(\lceil m/w\rceil \cdot n)$，双串很长时收益明显。

## Edit Distance

编辑距离（*edit distance*，Levenshtein distance）度量把一个字符串变成另一个所需的最少单字符编辑次数，允许插入、删除、替换三种操作。它与 LCS 共享「双串二维 DP」的骨架，是 Wagner–Fischer 算法的经典应用，也是拼写纠错、模糊检索、实体对齐的底层度量。

设 $dp[i][j]$ 表示 $s_1$ 的前 $i$ 个字符变为 $s_2$ 的前 $j$ 个字符的最小操作数。边界是把一个串删空：$dp[i][0]=i$、$dp[0][j]=j$。转移分两种情形：

$$
dp[i][j] =
\begin{cases}
dp[i-1][j-1], & s_1[i]=s_2[j],\\
1+\min\big(dp[i-1][j-1],\ dp[i-1][j],\ dp[i][j-1]\big), & s_1[i]\ne s_2[j].
\end{cases}
$$

三个候选分别对应替换、删除 $s_1[i]$、插入 $s_2[j]$。时间 $O(mn)$，滚动数组可把空间降到 $O(\min(m,n))$。

```java
public int minDistance(String word1, String word2) {
    int m = word1.length(), n = word2.length();
    int[][] dp = new int[m + 1][n + 1];
    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++)
            dp[i][j] = word1.charAt(i - 1) == word2.charAt(j - 1)
                ? dp[i - 1][j - 1]
                : 1 + Math.min(dp[i - 1][j - 1],
                        Math.min(dp[i - 1][j], dp[i][j - 1]));
    return dp[m][n];
}
```

**与 LCS 的关系**：若只允许插入与删除（不允许替换），最小操作数为 $m+n-2\cdot\mathrm{LCS}(s_1,s_2)$——每次插入或删除抵消一个「不在公共子序列中」的字符，LeetCode「两个字符串的删除操作」就是这一变体。

**常见变体与加速**：

- **带权编辑距离**：三种操作代价不同（如 DNA 比对中错配与缺口罚分不同），转移中的 $1+$ 换成各操作代价。
- **Damerau–Levenshtein 距离**：额外允许相邻字符交换，需增加对「前两个字符交叉匹配」的判断。
- **带状 DP**：只关心距离是否不超过 $k$ 时，只需计算主对角线附近宽度 $k$ 的条带，$O(k\min(m,n))$。
- **Ukkonen 算法**：复杂度降到 $O(s\cdot\min(m,n))$（$s$ 为真实距离），距离小时近似线性。

## Longest Increasing Subsequence

LIS（最长严格上升子序列）是 DP 最经典的模型之一，也是「二维状态如何降维成一维」的教科书案例。

朴素定义 $dp[i]$ 表示「以 $i$ 结尾的最长上升子序列长度」，转移为

$$
dp[i] = 1 + \max_{j<i,\ a_j<a_i} dp[j]
$$

复杂度 $O(n^2)$。看似需要二维信息，但注意决定转移的只有两个量：$a_i$ 本身与当前最优的 $dp$ 值。

于是可以按 $a_i$ 的值建立「最长上升子序列结尾」的**贪心 + 二分**结构：维护数组 `tails`，`tails[k]` 表示长度为 $k+1$ 的上升子序列的最小结尾值。遍历每个 $x$，用 `lower_bound` 找到 `tails` 中第一个 $\ge x$ 的位置替换（或追加到末尾）。`tails` 严格递增，故可二分。

- 替换的位置若为末尾，则长度加一；
- 否则用 $x$ 替换该位置，因为它更小、给后续元素留出更大空间。

最终 $L=|\text{tails}|$，复杂度 $O(n\log n)$，空间 $O(n)$。若要求「最长非降」，把 `lower_bound` 换成 `upper_bound`。

**注意 `tails` 只表示每个长度的最小结尾，不直接是某个合法 LIS**：要输出方案，需要为每个位置记录前驱下标（`parent[i]`），在更新 `tails[pos]` 时同步记录 `tailsIdx[pos]=i`，最后从末尾回溯；或使用树状数组维护前缀最大值及其下标。

这个「维护每个长度的最小结尾」的技巧在很多 DP 里复用：它的本质是用一个单调结构把「在所有前驱中取最优」的 $O(n)$ 扫描压缩成 $O(\log n)$ 定位。另外，若把一个序列与另一个序列的下标排列结合，LCS 也可归约为 LIS（如两个序列都是 $1..n$ 的排列时，按第一个序列顺序重排第二个序列，答案即其 LIS 长度）；但一般 LCS 不能直接用 LIS 加速，因为两个维度都要保留，这体现了这种降维的适用边界。

## Common Pitfalls

- **子串和子序列混淆**：前者连续、后者不连续，状态定义与答案位置都不同。
- **空串边界**：LCS / 编辑距离的 $dp$ 表必须留出第 0 行、第 0 列。
- **LIS 的严格 / 非严格**：`lower_bound` 与 `upper_bound` 用反会得到非降或错误的重复计数结果。
- **滚动数组丢失方案**：只求长度时能滚动，但若题目要求输出具体 LCS / LIS，必须保留前驱信息。
- **编辑距离操作代价不对称**：增删改代价不同时，转移式要逐项代入对应代价，不能统一写 $1+$。

## Links

- [DP](/docs/CS/Algorithms/DP/DP.md)
- [Linear-DP](/docs/CS/Algorithms/DP/Linear-DP.md)
- [Optimization](/docs/CS/Algorithms/DP/Optimization.md)
- [string](/docs/CS/Algorithms/string/string.md)

## References

1. [Introduction to Dynamic Programming - CP-Algorithms](https://cp-algorithms.com/dynamic_programming/intro-to-dp.html)
2. [动态规划基础 - OI Wiki](https://oi-wiki.org/dp/basic/)
3. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 15.
4. [Edit Distance - GeeksforGeeks](https://www.geeksforgeeks.org/edit-distance-dp-5/)