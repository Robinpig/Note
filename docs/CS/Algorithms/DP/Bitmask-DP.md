## Introduction

当状态由 $k$ 个布尔量组成（选了哪些物品、到过哪些点、棋盘上哪些位置被占）时，可以把集合压进一个整数的二进制位，用下标 $0\ldots 2^k-1$ 直接索引 DP 表，转移则用位运算完成，这就是**状态压缩 DP**（bitmask DP，OI Wiki 称状压 DP）。它用「指数级状态数」换「多项式级单次转移」，通常适用于 $k \le 20$ 左右的子集问题。

状态压缩 DP 与状态机 DP 的分工：状态机 DP 的状态数是常数级（由问题结构固定的几个离散状态），状态压缩 DP 则是把 $2^k$ 个子集显式枚举。位运算基础见 [Bits](/docs/CS/Algorithms/paradigm/Bits.md)，DP 总论见 [DP](/docs/CS/Algorithms/DP/DP.md)。

## Bit Operations

常用位运算：

| 操作 | 写法 | 含义 |
| :-- | :-- | :-- |
| 取最低位的 1 | `x & (-x)` | isolate lowest set bit |
| 去掉最低位的 1 | `x & (x - 1)` | 配合计数即 popcount |
| 判断第 i 位 | `(x >> i) & 1` | 第 $i$ 位是否为 1 |
| 设置第 i 位 | `x \| (1 << i)` | 把第 $i$ 位置 1 |
| 枚举非空子集 | `for (s = x; s; s = (s - 1) & x)` | 含 x 自身，共 $2^{\text{popcount}(x)}$ 个 |
| 全集 | `(1 << k) - 1` | $k$ 位全 1 |

枚举所有集合的子集总数为 $O(3^n)$（$\sum_k \binom{n}{k} 2^k = 3^n$），这是很多子集枚举题复杂度的来源。

## Held–Karp for TSP

代表问题是旅行商问题（TSP）的 Held–Karp 解法：$dp[S][j]$ 表示从起点出发、恰好经过集合 $S$ 中的点、当前停在 $j$ 的最短路径，则

$$
dp[S][j] = \min_{i \in S \setminus \{j\}} \Big(dp[S \setminus \{j\}][i] + w_{ij}\Big)
$$

初始化 $dp[\{j\}][j] = w_{start,j}$（或从固定起点出发时 $dp[\{start\}][start]=0$），答案为 $\min_j dp[V][j]$。时间 $O(2^n n^2)$、空间 $O(2^n n)$，是「指数状态 + 多项式转移」的典型。若只需判断是否存在哈密顿路径或统计方案数，把转移中的 $\min$ 换成布尔或加法即可。

实现时通常先枚举集合 $S$，再枚举 $S$ 中的终点 $j$，最后枚举上一个点 $i$；由于 $S\setminus\{j\}$ 一定更小，按集合大小或数值从小到大枚举都能保证依赖已计算。

## Other Applications

- **N 皇后**：按行 DFS，用「列、两条对角线的占用掩码」表示状态，逐行尝试并在位运算中剪枝；本质是把三维占用状态压进三个整数。
- **集合覆盖 / 划分**：$dp[S]$ 表示覆盖（或划分）集合 $S$ 的最小代价，枚举子集或单个元素所在块进行转移，常见 $O(3^n)$。
- **排列型状态压缩**：$dp[S][i]$ 表示选了集合 $S$ 且最后一个选的是 $i$，与 TSP 同构。
- **格点 / 轮廓线 DP**：把一行的占用情况压成掩码，逐格转移，适合插头 DP 的入门题。

## Complexity and Boundaries

状态压缩 DP 的时间通常是「状态数 × 每个状态的转移数」：$2^k$ 个状态，每个状态枚举 $k$ 个位置得到 $O(2^k k)$ 或 $O(2^k k^2)$；若还要枚举子集则升到 $O(3^k)$。因此：

- $k \le 20$ 时 $O(2^k k^2)$ 通常可接受（$2^{20}\times 400$ 偏大，需优化常数或剪枝）；
- $k$ 更大时应考虑折半搜索（Meet-in-the-Middle）、分支限界或利用问题特殊结构；
- 空间 $O(2^k)$ 常见用 `int` 数组；若内存吃紧，可按集合大小分层滚动，但 TSP 的 $dp[S][j]$ 通常需要完整保存。

**常见坑**：

- 起点重复计数：固定起点时只初始化起点状态，避免把起点又作为普通点扩展。
- 集合下标越界：$k$ 个元素的集合编号从 0 开始，`(1 << k) - 1` 是全集，数组大小应为 `1 << k`。
- 位运算优先级：`x & 1 << i` 实际是 `x & (1 << i)` 还是 `(x & 1) << i` 取决于语言优先级，务必加括号。
- 无解判定：最短路/覆盖类问题初始化 $+\infty$，转移时避免 `INF + w` 溢出。

## Links

- [DP](/docs/CS/Algorithms/DP/DP.md)
- [Linear-DP](/docs/CS/Algorithms/DP/Linear-DP.md)
- [Bits](/docs/CS/Algorithms/paradigm/Bits.md)
- [Backtracking](/docs/CS/Algorithms/paradigm/Backtracking.md)

## References

1. [状压 DP - OI Wiki](https://oi-wiki.org/dp/state/)
2. [Bit manipulation - CP-Algorithms](https://cp-algorithms.com/algebra/bit-manipulation.html)
3. Held, M. & Karp, R. M. *A Dynamic Programming Approach to Sequencing Problems*, 1962.