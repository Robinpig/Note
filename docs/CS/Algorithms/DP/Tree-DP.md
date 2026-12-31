## Introduction

树形 DP 是在树上进行的动态规划。由于树固有的递归结构，树形 DP 一般都是递归进行的；它把状态挂在节点上：$dp[u][s]$ 表示「以 $u$ 为根的子树内、$u$ 处于状态 $s$ 时」的最优值，答案由根节点的各状态汇总而来。

树天然满足递归结构，因此一般按**后序**（先子节点、后自身）自底向上填充，不像有向无环图上的 DP 需要先做拓扑排序。树形 DP 的难点在于**状态如何描述父子之间的约束**，以及**子树合并时的复杂度控制**。DP 总论见 [DP](/docs/CS/Algorithms/DP/DP.md)，树的表示与遍历见 [tree](/docs/CS/Algorithms/tree/tree.md)。

## State Design on Trees

设计树形 DP 时先回答三件事：

1. **树根怎么定**：选任意点作根后，父子关系唯一确定；若答案与根的选择有关，用换根 DP。
2. **节点需要向上报告什么**：父节点只关心子树的总贡献与当前节点的状态，因此状态数通常很小（选 / 不选、颜色、是否在匹配中等）。
3. **合并子节点时的顺序**：各子树彼此独立时按乘法原理或加法合并；有容量 / 数量限制时做树上背包。

## Maximum Weight Independent Set

以二叉树的最大权独立集（House Robber III，每个节点有权重、父子不能同时选）为例，这是树形 DP 最常用的「选 / 不选」二元状态范式：

$$
dp[u][0] = \sum_{c \in \text{children}(u)} \max\big(dp[c][0],\ dp[c][1]\big),\qquad
dp[u][1] = w_u + \sum_{c \in \text{children}(u)} dp[c][0]
$$

$dp[u][0]$ 表示不选 $u$（子节点可选可不选），$dp[u][1]$ 表示选 $u$（子节点必须不选）。后序遍历即可，时间 $O(n)$：

```java
void dfs(int u, int parent) {
    dp[u][1] = weight[u];
    for (int v : graph[u]) {
        if (v == parent) continue;
        dfs(v, u);
        dp[u][0] += Math.max(dp[v][0], dp[v][1]);
        dp[u][1] += dp[v][0];
    }
}
// 答案：Math.max(dp[root][0], dp[root][1])
```

正确性来自对子树归纳：固定 $u$ 的状态后，各棵子树之间没有边相连，因此最优值可以独立相加；`dp[u][0]` 中每个子节点取自己的最优状态，`dp[u][1]` 中强制子节点不选。

## Diameter and Longest Chain

**树的直径 / 最长链**：后序维护每个节点向下的最长链与次长链，经过该节点的直径候选为两者之和。

设 `down[u]` 为从 $u$ 向下出发能得到的最长路径长度（边数），合并子节点时：

- 用当前 `best` 更新经过 $u$ 的最长路径；
- 将 `down[v] + 1` 与当前 `down[u]` 取较大者，并把旧值作为次长链候选。

等价做法是对无根树做两次 BFS/DFS：从任一点 $s$ 找最远点 $a$，再从 $a$ 找最远点 $b$，路径 $a\to b$ 即一条直径（适用于边权非负的树）。树形 DP 的写法优势是可以同时统计「每个节点作为最高点时的最长路径」，便于处理带权或带约束的变体。

## Rerooting DP

**换根 DP（二次扫描）**：先自底向上算出「只依赖子树」的答案，再自顶向下把「父节点方向与兄弟子树」的信息并入，从而在 $O(n)$ 内求出**每个节点作为根**时的答案（典型题：最远两点距离、每个节点的子树距离和）。

做法分两遍：

1. **自底向上**：计算 `dp[u]`，只合并 $u$ 的子树信息（如子树大小、子树距离和、子树内最大深度）。
2. **自顶向下**：对每个儿子 $v$，用 `dp[u]` 去掉 $v$ 子树的贡献，再加上 $u$ 的贡献，得到「以 $v$ 为根时来自父亲一侧的信息」，与 $v$ 的原子树信息合并。

若合并操作可逆且满足结合律，可用「前缀 / 后缀合并」避免求逆；否则维护「最大值 + 次大值」等可撤销信息。换根 DP 的关键是把状态写成「全树答案 = 子树信息 + 外部信息」，再逐边转移。

## Tree Knapsack

**树上背包（依赖背包）**：选子节点前必须先选父节点。把依赖关系组织成树后，设 $dp[u][j]$ 表示在 $u$ 的子树中选择 $j$ 个节点（或总重量为 $j$）能获得的最大价值，合并儿子 $v$ 时做卷积：

$$
dp[u][j] = \max_{0 \le k \le j}\big(dp[u][j-k] + dp[v][k]\big)
$$

若朴素枚举 $u$ 的容量上限、$v$ 的贡献与剩余容量，三段循环看似 $O(n^3)$；利用「循环上限为当前已合并子树的节点数」这一经典界，总复杂度可降到 $O(n^2)$（每对节点只在它们的 LCA 处被配对一次）。代码框架：

```java
void dfs(int u, int parent) {
    size[u] = 1;
    dp[u][1] = weight[u];          // 选 u，初始容量 1
    for (int v : graph[u]) {
        if (v == parent) continue;
        dfs(v, u);
        for (int j = size[u]; j >= 1; j--)
            for (int k = 1; k <= size[v]; k++)
                dp[u][j + k] = Math.max(dp[u][j + k], dp[u][j] + dp[v][k]);
        size[u] += size[v];
    }
}
```

如果题目允许「不选父节点而选子节点」，把 `dp[u][0]=0` 并调整循环起点即可；若依赖关系是 DAG 而非树，则要先缩点 / 转成树或改用一般图上的背包建模。

## Links

- [DP](/docs/CS/Algorithms/DP/DP.md)
- [Knapsack](/docs/CS/Algorithms/DP/Knapsack.md)
- [Interval-DP](/docs/CS/Algorithms/DP/Interval-DP.md)
- [tree](/docs/CS/Algorithms/tree/tree.md)

## References

1. [树形 DP - OI Wiki](https://oi-wiki.org/dp/tree/)
2. [Knapsack Problem - CP-Algorithms](https://cp-algorithms.com/dynamic_programming/knapsack.html)
3. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 15.