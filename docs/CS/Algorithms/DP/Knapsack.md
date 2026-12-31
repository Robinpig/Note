## Introduction

背包问题是最经典的动态规划模型之一：在一个有容量（或重量）限制的背包中放入若干物品，每个物品有体积、重量、价值等属性，要求在不超过容量限制的前提下使价值之和最大。它同时展示了 DP 的三条核心线索——**状态定义、枚举顺序、时空权衡**：同一套转移方程，容量枚举方向不同，就会得到 0-1 背包与完全背包两种完全不同的语义。

按物品可选次数与选择约束，常见模型分为 0-1 背包、完全背包、多重背包、分组背包与混合背包。它们都可以从二维状态 $f_{i,j}$（只考虑前 $i$ 个物品、容量为 $j$）出发，再通过滚动数组降为一维；理解二维到一维的压缩过程，比背一维循环方向更重要。状态设计与分析框架见 [DP](/docs/CS/Algorithms/DP/DP.md)。

## Model and State

设 $n$ 个物品，背包容量为 $W$；第 $i$ 个物品重量为 $w_i$、价值为 $v_i$。二维状态定义为：

$$
f_{i,j} = \text{只从前 } i \text{ 个物品中选、总重量不超过 } j \text{ 时的最大价值}
$$

初始状态 $f_{0,j}=0$（没有物品可选时价值为 0）。若要求「恰好装满容量 $j$」，则改为 $f_{0,0}=0$、$f_{0,j}=-\infty\ (j>0)$，不可达状态不参与转移。

复杂的背包变体往往只是在这个状态上增加维度或约束，例如体积与重量同时受限时增加一维费用，依赖关系则变成树上背包（见 [Tree-DP](/docs/CS/Algorithms/DP/Tree-DP.md)）。

## 0-1 Knapsack

有 $n$ 个物品和一个容量为 $W$ 的背包，每个物品有重量 $w_i$ 和价值 $v_i$ 两种属性，要求选若干物品放入背包使总价值最大，且总重量不超过 $W$。由于每个物品只有取与不取两种状态，对应二进制中的 0 和 1，这类问题称为「0-1 背包问题」。

考虑第 $i$ 个物品：

- **不放入**：背包剩余容量不变，最大价值为 $f_{i-1,j}$；
- **放入**：背包剩余容量减小 $w_i$，总价值增加 $v_i$，最大价值为 $f_{i-1,j-w_i}+v_i$。

状态转移方程为：

$$
f_{i,j}=\max(f_{i-1,j},\ f_{i-1,j-w_i}+v_i)
$$

直接使用二维数组记录状态会出现 MLE，可以改用滚动数组。对 $f_i$ 有影响的只有 $f_{i-1}$，因此去掉第一维，用 $f_j$ 表示处理到当前物品时容量为 $j$ 的最大价值。注意**容量必须倒序枚举**，这样 $f_{j-w_i}$ 取到的仍是「上一层（尚未放入第 $i$ 个物品）」的值，保证每个物品只被选一次：

$$
f_j=\max(f_j,\ f_{j-w_i}+v_i) \qquad (j \text{ 从 } W \text{ 递减到 } w_i)
$$

```java
// 0-1 背包：容量倒序，保证每个物品只选一次
for (int i = 0; i < n; i++)
    for (int j = W; j >= w[i]; j--)
        f[j] = Math.max(f[j], f[j - w[i]] + v[i]);
```

边界细节：若 $w_i > W$ 则内层循环不执行；求最大价值时 $f$ 全初始化为 0 即可，表示「空背包」也是合法方案。

## Complete Knapsack

完全背包与 0-1 背包的区别仅在于一个物品可以选取无限次。沿用二维状态定义：设 $f_{i,j}$ 为只能选前 $i$ 个物品时容量为 $j$ 的最大价值。放入第 $i$ 个物品后仍允许继续放第 $i$ 个，因此「放入」分支要写 $f_{i,j-w_i}$ 而不是 $f_{i-1,j-w_i}$：

$$
f_{i,j}=\max\big(f_{i-1,j},\ f_{i,j-w_i}+v_i\big)
$$

化成一维后，差别只体现在**枚举方向**上：容量**正序**枚举时，$f_{j-w_i}$ 已经是「本层已经选过第 $i$ 种」的状态，同一种物品于是可以被不断累加：

$$
f_j=\max(f_j,\ f_{j-w_i}+v_i) \qquad (j \text{ 从 } w_i \text{ 递增到 } W)
$$

```java
// 完全背包：容量正序，f[j - w[i]] 已是「选过第 i 种」的状态
for (int i = 0; i < n; i++)
    for (int j = w[i]; j <= W; j++)
        f[j] = Math.max(f[j], f[j - w[i]] + v[i]);
```

0-1 与完全背包的一维代码只差循环方向，这就是「每个物品取几次」在实现层的全部差别。求**方案数**时还要注意顺序语义：外层枚举物品、内层枚举容量（正序）得到的是**组合数**（LeetCode 518）；外层枚举容量、内层枚举物品得到的是**排列数**（LeetCode 377）。本质区别在于「同一种物品是否只允许按物品编号顺序出现」。

### Why Direction Matters

把一维数组想象成按物品逐个覆盖的二维表：

- 倒序枚举 $j$ 时，$f_{j-w_i}$ 尚未被第 $i$ 个物品更新，仍然是 $f_{i-1,\cdot}$，所以第 $i 个物品最多进入一次；
- 正序枚举 $j$ 时，较小的容量已被第 $i 个物品更新，$f_{j-w_i}$ 已经是 $f_{i,\cdot}$，相当于在当前物品上继续叠加，于是可以取任意多次。

这个「枚举顺序决定用的是上一层还是本层」的现象在多重背包、分组背包和树形背包的循环中反复出现，是阅读滚动数组代码时最该先确认的一件事。

## Multiple Knapsack

多重背包是 0-1 背包的变式：每种物品有 $c_i$ 个，而非一个。朴素做法把每个副本当作独立物品，时间 $O\big(W\sum_i c_i\big)$。经典优化是**二进制拆分**：把 $c_i$ 个副本拆成 $1,2,4,\dots,2^k$ 与余数共 $O(\log c_i)$ 组，每组视为一个 0-1 物品（重量、价值按组内数量倍增），总复杂度降为 $O\big(W\sum_i \log c_i\big)$。例如 $c_i=10$ 拆成 $1,2,4,3$ 四组，$0\sim 10$ 中任一数量都可表示为其中若干组之和。

```java
// 多重背包二进制拆分：c 个同种物品 → O(log c) 个 0-1 物品
for (int k = 1, c = cnt[i]; c > 0; k <<= 1) {
    int take = Math.min(k, c);
    // 生成重量 w[i] * take、价值 v[i] * take 的 0-1 物品
    c -= take;
}
```

若 $c_i$ 很大而 $W$ 较小，还可用**单调队列优化**：转移 $f_{i,j}=\max_k(f_{i-1,j-kw_i}+kv_i)$ 按 $j \bmod w_i$ 分组，组内做滑动窗口最值，复杂度降为 $O(nW)$，与 $c_i$ 无关。单调队列的一般形式见 [Optimization](/docs/CS/Algorithms/DP/Optimization.md)。

## Group Knapsack

分组背包中物品被分成若干组，每组**至多选一件**（典型来源是一组互斥的候选方案）。设第 $i$ 组有物品集合 $G_i$：

$$
f_{i,j}=\max\Big(f_{i-1,j},\ \max_{(w,v)\in G_i}\big(f_{i-1,j-w}+v\big)\Big)
$$

组内互斥意味着组内枚举必须在「上一组的副本」上进行，不能直接正序滚动，实现上常用 `prev = f.clone()` 暂存上一层：

```java
// 分组背包：每组至多选一件
for (List<Item> group : groups) {
    int[] prev = f.clone();
    for (Item it : group)
        for (int j = W; j >= it.w; j--)
            f[j] = Math.max(f[j], prev[j - it.w] + it.v);
}
```

这里若把 `prev` 写回 `f` 而不是另存副本，同组内两个物品就可能被连续选中，退化成「每组至少选两件」的错误语义。

## Mixed Knapsack

如果在一个问题中有些物品只可以取一次（0-1 背包），有些物品可以取无限次（完全背包），有些物品可以取的次数有一个上限（多重背包），则该问题属于混合背包。做法是按类型分流后共用同一个一维数组：0-1 与多重（拆分后）用倒序，完全背包用正序。

## Variants

| 变体 | 关键改动 |
| :-- | :-- |
| 恰好装满 | $f_j$ 初始化为 $-\infty$（仅 $f_0=0$ 可行），不可达状态始终保持 $-\infty$ 不参与转移 |
| 二维费用 | 状态再加一维（如重量 + 体积），时间 $O(nWV)$ |
| 有依赖背包 | 依赖关系组织成树，选子物品必先选父物品，归入树上背包（见 [Tree-DP](/docs/CS/Algorithms/DP/Tree-DP.md)） |
| 泛化物品 | 有依赖背包的泛化，每个「物品」是一组属性向量 |
| 求方案数 | 转移把 $\max$ 换成求和；需固定枚举顺序避免重复计数 |
| 求具体方案 | 记录每个状态的决策来源或保留完整二维表回溯，空间通常回到 $O(nW)$ |

## Complexity and Limits

背包问题的时间复杂度都是 $O(nW)$ 量级，即关于数值 $W$ 为多项式、关于输入长度（$\log W$ 位）为指数——这正是**伪多项式**（pseudo-polynomial）的含义。子集和等问题把价值都设为重量时即化为背包判定问题，它在 $W$ 用二进制编码时是 NP-complete 的，见 [NP](/docs/CS/Algorithms/NP.md)。这也解释了为什么同一道背包题在 $W \le 10^4$ 时用 DP、在 $W$ 极大而 $n$ 很小时反而要改用折半搜索或近似算法。

## Links

- [DP](/docs/CS/Algorithms/DP/DP.md)
- [Linear-DP](/docs/CS/Algorithms/DP/Linear-DP.md)
- [Tree-DP](/docs/CS/Algorithms/DP/Tree-DP.md)
- [Optimization](/docs/CS/Algorithms/DP/Optimization.md)
- [NP](/docs/CS/Algorithms/NP.md)

## References

1. [Knapsack Problem - CP-Algorithms](https://cp-algorithms.com/dynamic_programming/knapsack.html)
2. [背包 DP - OI Wiki](https://oi-wiki.org/dp/knapsack/)
3. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 16.
4. Kleinberg, J. & Tardos, É. *Algorithm Design*, Ch. 6.