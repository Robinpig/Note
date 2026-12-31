## Introduction

写出状态转移方程往往只是第一步：朴素的转移可能是 $O(n^2)$、$O(n^3)$ 甚至指数级。DP 优化研究的是**在不改变状态语义的前提下压缩转移或压缩空间**。常见手段分三类：

1. **压缩转移**：单调队列 / 凸包 / 决策单调性，把「枚举前驱」降为「均摊 $O(1)$ 或 $O(\log n)$ 查询」；
2. **压缩状态或空间**：滚动数组、状态压缩、只保留必要维度；
3. **利用代数结构**：矩阵快速幂、生成函数 / 多项式。

DP 总论与各状态类型见 [DP](/docs/CS/Algorithms/DP/DP.md)；应用这些优化的具体模型见 [Knapsack](/docs/CS/Algorithms/DP/Knapsack.md)、[Interval-DP](/docs/CS/Algorithms/DP/Interval-DP.md)、[Linear-DP](/docs/CS/Algorithms/DP/Linear-DP.md)。

## Matrix Exponentiation

如果 DP 的转移方程可以写作一个自治的形式 $f(i)=F(f(i-1))$，也就是说，当前状态 $f(i)$ 只取决于前一个状态 $f(i-1)$，而不依赖于其他输入，那么可以直接通过快速幂加速计算 $f(n)=F^n(f(0))$ 获得最终答案。由于单次操作 $F$ 经常可以写作矩阵的形式，所以这一优化方法常称为**矩阵快速幂优化 DP**。实际上，任何满足**结合律**的变换都可以应用该方法加速。

以斐波那契为例，转移 $[f_i,f_{i-1}]^\top = \begin{pmatrix}1&1\\1&0\end{pmatrix}[f_{i-1},f_{i-2}]^\top$，矩阵快速幂把 $O(n)$ 降到 $O(k^3\log n)$（$k$ 为矩阵阶数，通常很小）。若转移是带常数项的非齐次形式，可增广一个恒为 1 的维度。

## Convex Hull Trick

当转移形如

$$
f[i] = \min_{j<i}\big\{ f[j] + a_i\cdot(g_i-g_j) \big\}
= a_i g_i + \min_{j<i}\big\{ f[j] - a_i g_j \big\}
$$

且 $g_j$ 单调递增时，可把每个决策 $j$ 看成一条直线 $y = -g_j x + f[j]$，查询在 $x=a_i$ 处的最小值。因为 $g_j$ 递增，直线斜率单调，交点也单调，因此可用单调队列维护下凸壳：队头弹出「已被下一交点覆盖」的直线，队尾弹出「加入新直线后变冗余」的直线，每步均摊 $O(1)$。

若 $x=a_i$ 不单调，可在凸壳上二分查询 $O(\log n)$；若斜率或查询值任意，可用 Li Chao 树做到 $O(\log n)$ 动态插入 / 查询（适合直线不单调或需要在线处理的情形）。实现时注意整数斜率比较用交叉相乘避免浮点误差。

## Divide and Conquer Optimization

当转移代价 $w(l,r)$ 满足**四边形不等式**（Monge 性质，等价于交叉代价不大于嵌套代价）时，最优决策点随 $i$ 单调不减：设 $\mathrm{opt}[i]$ 为 $f[i]$ 的最优决策，则

$$
\mathrm{opt}[i] \le \mathrm{opt}[i+1].
$$

此时可用**分治**计算一层转移：先求出区间中点 `mid` 的最优决策 $\mathrm{opt}[mid]$，再递归计算左右两半，并把左半的决策搜索范围限制在 $[\mathrm{opt}[l], \mathrm{opt}[mid]]$、右半限制在 $[\mathrm{opt}[mid], \mathrm{opt}[r]]$。虽然每层仍扫描候选区间，但每层总代价为 $O(n)$，加上递归深度得到 $O(n\log n)$（若有 $k$ 层 DP 则再乘 $k$）。

另一种相关形态是「**单调队列维护候选决策区间，用二分找决策切换点**」，适用于$f[i]=\min_j\{f[j]+w(j,i)\}$ 的 1D1D 问题，决策点单调时也可做到 $O(n\log n)$。两者名字相近但实现不同：分治优化依赖「每层只求一个区间」，切换点法维护的是「每个候选决策在哪些 $i$ 上最优」。

区间 DP 中更常见的特例是 **Knuth 优化**：当 $w$ 满足区间包含单调性与四边形不等式时，有

$$
\mathrm{opt}[l][r-1] \le \mathrm{opt}[l][r] \le \mathrm{opt}[l+1][r],
$$

于是 $dp[l][r]$ 的枚举范围被夹在两个相邻子区间的决策点之间，总复杂度从 $O(n^3)$ 降到 $O(n^2)$（石子合并、矩阵链乘的经典优化）。

## Monotone Queue Optimization

当转移是在一个滑动窗口上取最值，例如

$$
f[i] = \min_{i-k \le j < i}\{f[j]\} + g[i]
$$

时，用单调队列维护窗口内的候选下标：队头过期的弹出，队尾被新元素支配的弹出，查询取队头，均摊 $O(1)$。多重背包中按 $j\bmod w_i$ 分组后的转移也是同一模型：

$$
f_{i,j}=\max_{k}\big(f_{i-1,j-kw_i}+kv_i\big)
$$

令 $t=(j-r)/w_i$ 可化为对 $t$ 的滑动窗口最值，复杂度从 $O(nW\sum c_i)$ 降到 $O(nW)$。单调队列、单调栈与凸包都属于「用单调性压缩候选集合」，区别在于候选比较的是单值、区间最值还是斜率。

## Other Common Optimizations

- **滚动数组**：当转移只依赖有限个相邻状态时，用一维 / 二维滚动替代完整 $dp$ 数组，把空间从 $O(n)$ 降到 $O(\text{窗口})$（如背包类问题的「一维滚动 + 倒序枚举」）。参见 [question/Dynamic-Programming](/docs/CS/Algorithms/question/Dynamic-Programming.md) 中 House Robber 的滚动写法。
- **状态压缩**：把 $k$ 个布尔量压进一个整数下标，配合位运算枚举转移，详见 [Bitmask-DP](/docs/CS/Algorithms/DP/Bitmask-DP.md)。
- **单调队列优化**：见上一节；多重背包、划分型 DP、带长度限制的最长上升子序列都可用。
- **数论优化**：当转移可写成乘积 / 取模形式时，用逆元替代除法、把大范围循环换成功率求和（如「求所有 $f[i]\bmod M$ 的和」时的整除分块）。
- **前缀和 / 累加优化**：若转移是「对所有 $j<i$ 求和」或「取所有前缀最优」，维护累加变量即可把每步 $O(n)$ 降到 $O(1)$。
- **WQS 二分 / 拉格朗日松弛**：当 DP 必须记录「选了恰好 $k$ 个」且答案关于 $k$ 有凸性时，把限制乘上惩罚参数转为无限制 DP，再二分参数，常用在优化维度上。

## Complexity Checklist

遇到超时先按以下顺序排查，而不是盲目改写：

1. 写出状态数与每个状态的转移数，确认主导项；
2. 检查转移是否只依赖固定个前驱（前缀和 / 滚动 / 单调栈可解）；
3. 检查决策是否具有单调性（能否用分治优化或单调队列 / 凸包）；
4. 检查是否存在无用维度（能否滚动或换状态定义）；
5. 若仍超时，考虑利用特殊性质（树、区间、模数）或换成贪心 / 搜索。

## Links

- [DP](/docs/CS/Algorithms/DP/DP.md)
- [Knapsack](/docs/CS/Algorithms/DP/Knapsack.md)
- [Linear-DP](/docs/CS/Algorithms/DP/Linear-DP.md)
- [Interval-DP](/docs/CS/Algorithms/DP/Interval-DP.md)

## References

1. [动态规划优化 - OI Wiki](https://oi-wiki.org/dp/opt/)
2. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 15.
3. Yao, A. C. *Efficient Dynamic Programming Using Quadrangle Inequalities*, STOC 1980.