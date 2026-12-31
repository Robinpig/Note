## Introduction

线性 DP 是最基本的形态：状态沿一维（或两维）下标递推，转移只依赖「更小下标」的状态，因此按自然顺序从小到大填充即可。它覆盖三类常见问题：**计数**（爬楼梯、网格路径）、**最值**（最大子数组和）与**有限状态转移**（股票买卖、带约束的爬楼梯）。

线性 DP 的难点通常不在转移式本身，而在两处：一是**状态定义是否包含足够信息**（让未来只依赖当前状态），二是**边界与初始化是否正确**。状态设计的通用框架见 [DP](/docs/CS/Algorithms/DP/DP.md)。

## Linear Recurrence

以爬楼梯为例：共有 $n$ 阶，每步可以上 1 阶或 2 阶，求方案数。设 $f_i$ 为到达第 $i$ 阶的方案数，则 $f_i=f_{i-1}+f_{i-2}$，边界 $f_1=1$、$f_2=2$。

完整表写法：

```java
public static long climbingStairsDP(int n) {
    if (n == 1 || n == 2) return n;
    long[] dp = new long[n + 1];
    dp[1] = 1;
    dp[2] = 2;
    for (int i = 3; i <= n; i++) {
        dp[i] = dp[i - 1] + dp[i - 2];
    }
    return dp[n];
}
```

转移只依赖前两项时，可以把表「滚起来」，空间从 $O(n)$ 降到 $O(1)$：

```java
static long climbingStairsDPComp(int n) {
    if (n == 1 || n == 2) return n;
    long a = 1, b = 2;
    for (int i = 3; i <= n; i++) {
        long tmp = b;
        b = a + b;
        a = tmp;
    }
    return b;
}
```

这类「只依赖固定个前面状态」的递推还可以写成矩阵乘法，用快速幂把 $O(n)$ 降到 $O(\log n)$，见 [Optimization](/docs/CS/Algorithms/DP/Optimization.md)。

## Maximum Subarray

最值型的代表是最大子数组和（Kadane 算法）：设 $f_i$ 为以第 $i$ 个元素结尾的最大子数组和，则

$$
f_i = \max(x_i,\ f_{i-1} + x_i), \qquad \text{ans} = \max_i f_i
$$

「要么从 $i$ 重新开始、要么接上 $i-1$」体现了线性 DP 的状态设计思路：状态必须包含足够信息以区分「以 $i$ 结尾」这一条件，否则无法转移。由于只依赖前一项，可用一个变量滚动，空间 $O(1)$。

Kadane 的正确性可由循环不变式说明：每轮结束时 $f_i$ 恰为「以 $i$ 结尾的最大子数组和」。即使数组全为负数，答案也是最大的那个负数，而不是 0——如果初始化成 0，会得到「允许空数组」的语义。

## Counting Paths

计数型线性 DP 把转移中的 $\max$ 换成加法。如网格不同路径数（每次只能向右或向下走）：

$$
f_{i,j} = f_{i-1,j} + f_{i,j-1}
$$

边界为第一行、第一列全为 1。其值恰为组合数 $\binom{m+n-2}{m-1}$，数据范围大时直接用公式加模运算，可避免 $O(mn)$ 填表与中间值溢出。

计数题的常见陷阱是**重复计数**——同一批对象被多种顺序枚举，需要规定固定的统计顺序（如完全背包「外层枚举物品」得组合数，见 [Knapsack](/docs/CS/Algorithms/DP/Knapsack.md)）。若路径上存在障碍，只需把障碍格子的状态置为 0；二维滚动时还要注意每行更新前把 `dp[0]` 复位。

## State Machine DP

状态机 DP 适用于「当前状态由有限个离散状态之一决定」的转移。典型形态是爬楼梯问题中「本次走了 1 步还是 2 步」、股票买卖问题中「当前是否持有股票」——把「处于哪个状态」显式加入状态定义，从而区分出看似同类但约束不同的转移分支。它与状态压缩的差别在于：状态机 DP 的状态数是**常数级**（由问题结构固定），而状态压缩是把 $2^k$ 个子集压进一个整数以便做位运算优化（见 [Bitmask-DP](/docs/CS/Algorithms/DP/Bitmask-DP.md)）。

例如「不能连续两轮跳 1 阶」的爬楼梯，需要把「上一次跳了几阶」并入状态。令 `dp[i][1]` 表示到达第 $i$ 阶且最后一步跳 1 阶的方案数，`dp[i][2]` 表示最后一步跳 2 阶的方案数：

```java
int climbingStairsConstraintDP(int n) {
    if (n == 1 || n == 2) return 1;
    // dp[i][1]：最后一步跳 1 阶；dp[i][2]：最后一步跳 2 阶
    int[][] dp = new int[n + 1][3];
    dp[1][1] = 1;
    dp[1][2] = 0;
    dp[2][1] = 0;
    dp[2][2] = 1;
    for (int i = 3; i <= n; i++) {
        dp[i][1] = dp[i - 1][2];                        // 跳 1 阶要求上一步是 2
        dp[i][2] = dp[i - 2][1] + dp[i - 2][2];         // 跳 2 阶无限制
    }
    return dp[n][1] + dp[n][2];
}
```

在上面的案例中，由于仅需多考虑前面一个状态，因此仍然可以通过扩展状态定义，使问题重新满足无后效性。股票买卖是另一个标准例子：状态为「第 $i$ 天结束时是否持股」，不持股可由「前一天不持股」或「前一天持股并卖出」转移而来，持股同理；若限制最多交易 $k$ 次，则在状态中再加一维交易次数。设计状态机 DP 的步骤是：列出所有离散状态 → 写出兼容的状态转移 → 确定合法初始状态与最终答案所在状态。

**有后效性的问题**则不能靠简单扩展状态解决。例如规定「爬到第 $i$ 阶时，系统自动在第 $2i$ 阶放置障碍」，下次跳跃依赖过去所有状态（每一次跳跃都在未来设置障碍）。旅行商问题也不满足无后效性，通常改用启发式搜索、遗传算法、强化学习或状态压缩 / 分支限界。区分这两类问题，是学 DP 时最值得培养的直觉之一。

## Common Pitfalls

- **边界漏写**：递推从 $i=1$ 或 $i=2$ 开始时，下标 0 的初始化与循环起点必须对齐。
- **滚动数组方向错误**：多状态压缩时先更新哪个维度、用旧值还是新值，必须和二维转移逐项对应。
- **溢出与取模**：计数型 DP 在方案数指数增长时极易溢出，需用 `long` 或按题意取模。
- **把「最优」与「方案数」混用**：求方案数时转移取和，且要保证每种方案被统计恰好一次。
- **状态不完整**：只记录「到第 $i$ 位」而不记录最后一步 / 是否持有 / 最后字符，常导致无法区分合法与非法转移。

## Links

- [DP](/docs/CS/Algorithms/DP/DP.md)
- [Sequence-DP](/docs/CS/Algorithms/DP/Sequence-DP.md)
- [Bitmask-DP](/docs/CS/Algorithms/DP/Bitmask-DP.md)
- [Optimization](/docs/CS/Algorithms/DP/Optimization.md)

## References

1. [Introduction to Dynamic Programming - CP-Algorithms](https://cp-algorithms.com/dynamic_programming/intro-to-dp.html)
2. [动态规划基础 - OI Wiki](https://oi-wiki.org/dp/basic/)
3. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 15.
4. Laaksonen, A. *Competitive Programmer's Handbook*, Ch. 7.