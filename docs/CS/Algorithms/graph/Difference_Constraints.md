## Introduction

**差分约束系统**（system of difference constraints）是一组形如

$$
x_j - x_i \le c_{ij}
$$

的不等式，其中 $x_i$ 是变量，$c_{ij}$ 是常数。它广泛出现在调度、资源分配、时间先后关系、区间约束建模中。看似是一般线性规划，但差分约束的特殊结构使它可以转化为**图上的最短路 / 负环判定**，在 $O(VE)$（SPFA 平均更快）时间内求解。

最短路原理见 [Shortest_Path](/docs/CS/Algorithms/graph/Shortest_Path.md)，图论总览见 [graph](/docs/CS/Algorithms/graph/graph.md)。

## Graph Reduction

对每个不等式

$$
x_j - x_i \le c \quad \Longleftrightarrow \quad x_j \le x_i + c,
$$

建立一条从 $i$ 指向 $j$、权值为 $c$ 的有向边。这个形式恰好对应最短路中的**三角不等式**：

$$
dist[j] \le dist[i] + w(i,j).
$$

于是，如果把求出的最短路数组 `dist[]` 当作一组解 $x_i = dist[i]$，它自动满足所有差分约束（因为最短路满足松弛条件）。因此：

- **可行性**：系统有解（实数 / 整数变量均可，因为边权为整数时最短路为整数）当且仅当图中**没有负权环**；
- **求一组解**：添加一个虚拟源点 $S$，向所有节点连权值 0 的边，从 $S$ 出发跑 Bellman–Ford / SPFA；若不存在负环，则 `dist[i]` 即一组可行解；
- **求最大 / 最小解**：若要求某个变量 $x_k$ 的最大值或最小相对值，可固定某个变量为 0 后利用最短路 / 最长路性质求解；具体取决于不等式方向。

## Negative Cycle Detection

Bellman–Ford 在 $V-1$ 轮松弛后若还能松弛，则图中存在负环。使用 SPFA 时，可记录每个节点入队次数（超过 $V$ 次即存在负环）或路径边数。负环意味着存在一圈约束互相矛盾，例如：

$$
x_2 - x_1 \le 1,\quad x_1 - x_2 \le -2 \;\Rightarrow\; 0 \le -1,
$$

对应图上 $1 \to 2$ 权 1、$2 \to 1$ 权 -2，环权和为 -1，无解。

```java
// 以虚拟源点 0 初始化所有 dist = 0，所有节点入队
boolean feasible(int n, List<Edge> edges) {
    long[] dist = new long[n];
    boolean[] inq = new boolean[n];
    int[] cnt = new int[n];
    Queue<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < n; i++) { q.add(i); inq[i] = true; }
    while (!q.isEmpty()) {
        int u = q.poll(); inq[u] = false;
        for (Edge e : edgesFrom[u]) {
            if (dist[e.v] > dist[u] + e.w) {
                dist[e.v] = dist[u] + e.w;
                if (!inq[e.v]) {
                    if (++cnt[e.v] > n) return false;   // 负环
                    q.add(e.v); inq[e.v] = true;
                }
            }
        }
    }
    return true;
}
```

## Common Modeling Patterns

- **区间 / 前缀和约束**：设 $S_i = a_1 + \dots + a_i$，区间和 $L \le S_r - S_{l-1} \le R$ 写成
  $S_r - S_{l-1} \le R$ 与 $S_{l-1} - S_r \le -L$，分别连边 $(l-1 \to r, R)$、$(r \to l-1, -L)$。
- **先后关系**：事件 $j$ 至少在 $i$ 之后 $d$ 发生，即 $x_j \ge x_i + d$，改写为 $x_i - x_j \le -d$，连边 $j \to i$ 权 $-d$。
- **任务调度 / 最长路**：若约束都是 $x_j \ge x_i + w$，可转成最长路问题，或取负号变成最短路；DAG 上可直接按拓扑序 DP，见 [Topological_Sort](/docs/CS/Algorithms/graph/Topological_Sort.md)。
- **比值 / 乘积约束**：形如 $x_j / x_i \le c$ 的约束可先取对数，转成加法差分约束（浮点精度需注意）。
- **2-SAT 与差分约束**：2-SAT 处理布尔二选一，差分约束处理数值不等式；两者都用图论线性结构，但问题域不同，见 [2-SAT](/docs/CS/Algorithms/graph/2-SAT.md)。

## Comparison and Pitfalls

| 方法 | 适用 | 时间复杂度 | 说明 |
| :-- | :-- | :-- | :-- |
| Bellman–Ford | 一般差分约束 / 判负环 | $O(VE)$ | 实现简单，常数小；$V$ 大时可能慢 |
| SPFA | 稀疏图、随机数据平均快 | 最坏 $O(VE)$，可被构造卡 | 需处理负环计数，竞赛慎用 |
| DAG 拓扑 + DP | 约束图是有向无环图 | $O(V+E)$ | 无环时最快，需先拓扑排序 |
| Floyd–Warshall | 求全源最短路 / 传递闭包 | $O(V^3)$ | 小规模 $V \le 500$ 可用，可同时判负环 |

**常见坑**：

- 不等号方向写反会导致约束收紧或放松；统一化为 $x_j - x_i \le c$ 再连边最稳。
- 存在多个虚拟源点时，所有权值 0 的源边保证所有节点被松弛，避免遗漏孤立分量中的负环。
- 求「最大可行 $x_k$」时注意初始化与不等号方向：最短路得到的是「上界可行值」，若需下界或固定基准，需转换符号或增加 $x_k = 0$ 约束（两条边 $S \to k, k \to S$）。
- 整数变量：差分约束矩阵全幺模，若 $c$ 为整数，最短路给出的整数解就是合法整数解，无需额外取整。

## Links

- [graph](/docs/CS/Algorithms/graph/graph.md)
- [Shortest Path](/docs/CS/Algorithms/graph/Shortest_Path.md)
- [Topological Sort](/docs/CS/Algorithms/graph/Topological_Sort.md)
- [2-SAT](/docs/CS/Algorithms/graph/2-SAT.md)

## References

1. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 24.4: Difference constraints and shortest paths.
2. [差分约束 - OI Wiki](https://oi-wiki.org/graph/diff-constraints/)
3. [Difference Constraints - CP-Algorithms](https://cp-algorithms.com/graph/difference_constraints.html)