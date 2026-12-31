## Introduction

**二分图匹配**（bipartite matching）是二分图上最经典的问题：把左右两侧的顶点两两配对，边表示「可以配对」，求最多能配出多少对。它是 [graph](/docs/CS/Algorithms/graph/graph.md) 中「二分图」性质最直接的体现——图能二染色、两侧内部无边，问题才有结构化的多项式解法。

现实建模极其常见：用户↔商品（推荐）、学生↔课程（选课）、账户↔交易（撮合）、任务↔机器（调度）。共性是「双方各自内部无约束，只有配对关系有限制」，因此天然是二分图。

## Augmenting Paths and Maximum Matching

**匹配（matching）** 是一组两两不共享端点的边。**最大匹配**是边数最多的匹配；**完美匹配**覆盖所有顶点（要求两侧顶点数相等）；**最大权匹配**是在匹配中最大化边权之和。

核心概念是**增广路**（augmenting path）：当前匹配为 $M$，一条从左侧未匹配顶点出发、交替经过「非匹配边 → 匹配边 → 非匹配边 …」、最终到达右侧未匹配顶点的路径。

**沿增广路翻转匹配状态**（路径上的匹配边与非匹配边互换），匹配数恰好 +1。原因是路径起点与终点都是未匹配顶点，翻转后它们变为匹配，内部顶点仍然匹配一次；路径边数为奇数，非匹配边比匹配边多 1，故匹配数 +1。

**Berge 定理**：$M$ 是最大匹配，当且仅当图中不存在 $M$-增广路。于是问题变成「不断找增广路，找不到即最大」，而「找不到」等价于从所有未匹配左顶点做交替 BFS/DFS 无法到达任何未匹配右顶点。

注意是「翻转」而非「直接添加」：简单添加会与已有匹配边冲突；翻转保证交替路径上每个顶点仍然至多匹配一次。

## Hungarian Algorithm (Kuhn's Algorithm)

竞赛语境里的「匈牙利算法」常指逐左顶点 DFS 增广的 $O(VE)$ 版本（严格说是 Kuhn 算法）：

```java
boolean[] vis;                 // 本轮 DFS 中访问过的右顶点
int[] matchR;                  // 右顶点匹配的左顶点，-1 表示未匹配

boolean dfs(int u) {
    for (int v : adj[u]) {
        if (vis[v]) continue;
        vis[v] = true;
        if (matchR[v] == -1 || dfs(matchR[v])) {
            matchR[v] = u;
            return true;
        }
    }
    return false;
}

int maxMatching(int nL, int nR) {
    matchR = new int[nR];
    Arrays.fill(matchR, -1);
    int res = 0;
    for (int u = 0; u < nL; u++) {
        vis = new boolean[nR];     // 每个左顶点单独清空访问标记
        if (dfs(u)) res++;
    }
    return res;
}
```

- 对每个左顶点尝试找增广路；DFS 沿非匹配边到右顶点，若该右顶点已匹配则递归尝试为它的原配左顶点「让位」。
- 时间 $O(VE)$，空间 $O(V+E)$。实现简单，适合小规模或只需一次求解。
- 注意这里 `matchR` 只记录右侧匹配；若需要输出方案，同时维护 `matchL[u] = v` 并同步更新。

## Hopcroft-Karp Algorithm

Hopcroft–Karp 是二分图最大匹配的更优算法，核心是**用 BFS 分层 + DFS 批量增广**：

1. **BFS 分层**：从所有未匹配左顶点出发，沿「非匹配边 → 匹配边」交替扩展，记录每个左顶点到未匹配右顶点（或到某个终止层）的最短距离；若无法到达任何未匹配右顶点，算法结束。
2. **DFS 沿层次增广**：只允许沿 `dist[u] + 1 == dist[next]` 的层次边推进，一次 DFS 可以找到多条**顶点不相交**的最短增广路，同时翻转；用当前弧 / `dist = INF` 剪枝，避免同一轮重复探索失败节点。
3. 每轮增广后重复 BFS，直到不存在增广路。

**复杂度 $O(E\sqrt{V})$**：每轮 BFS 找出所有最短增广路并一次增广，最多 $O(\sqrt{V})$ 轮（每轮后最短增广路长度严格增加，且当长度超过 $\sqrt{V}$ 时剩余增广路数量有限）。比 $O(VE)$ 快一个数量级以上。

```java
boolean bfs() {
    Queue<Integer> q = new ArrayDeque<>();
    Arrays.fill(dist, INF);
    for (int u = 0; u < nL; u++) {
        if (matchL[u] == -1) { dist[u] = 0; q.add(u); }
    }
    int shortest = INF;
    while (!q.isEmpty()) {
        int u = q.poll();
        if (dist[u] >= shortest) continue;
        for (int v : adj[u]) {
            int u2 = matchR[v];
            if (u2 == -1) shortest = dist[u] + 1;
            else if (dist[u2] == INF) { dist[u2] = dist[u] + 1; q.add(u2); }
        }
    }
    return shortest != INF;
}
```

## Kőnig's Theorem

**Kőnig 定理**：二分图的最大匹配数 = 最小点覆盖数。**点覆盖**指一组顶点，使每条边至少有一个端点在其中；最小点覆盖即覆盖所有边所需的最少顶点数。

一般图中 $\max\text{匹配} \le \min\text{点覆盖}$（任一匹配边必须被覆盖，故点数 $\ge$ 匹配边数），但可以严格小于；二分图上两者恰好相等。

**由最大匹配构造最小点覆盖**（交错树法）：从所有未匹配左顶点出发，沿「非匹配边到右，匹配边回左」做交替 BFS，记可达左顶点集合 $Z_L$、可达右顶点集合 $Z_R$。则最小点覆盖为：

$$
(L \setminus Z_L) \cup Z_R.
$$

其大小等于最大匹配数，且每条边至少有一个端点在该集合中。这也说明二分图最小点覆盖是多项式可解的（一般图最小点覆盖是 NP-hard）。

## Modeling Patterns

「资源 ↔ 需求」类问题统一按下列步骤建模：

1. 拆出左、右两个顶点集合。**关键检查：是否存在同一侧的内部约束？** 若有（如「某用户不能与某用户同时被服务」），通常需要一般图匹配或网络流建模，不能硬塞进二分图。
2. 建边：满足配对条件才连边。
3. 求最大匹配；需要收益最大化时转带权匹配。

**两类常见误判**：

- **「能不能安排」≠「安排得最优」**：最大匹配只回答「可行 / 最大基数」，不保证权值最优。带收益的分配必须用**带权二分图匹配（KM / 匈牙利带权版，$O(V^3)$）**，或转成网络流的最小费用最大流。
- **贪心不适用于匹配**：逐个顶点「随手选一个未匹配邻居」通常得不到最大匹配。反例：左 $a,b$，右 $x,y$；$a$ 连 $x,y$，$b$ 只连 $x$。贪心先给 $a$ 配 $x$，则 $b$ 无解；最优是 $a$ 配 $y$、$b$ 配 $x$。必须允许「已匹配者的重新分配」，这正是增广路存在的理由。

## Variants

- **带权二分图匹配 / KM 算法**：求最大权匹配，$O(V^3)$；通过顶标与相等子图迭代调整，也支持最小权匹配（取负或转换）。
- **一般图匹配**：不含二分图性质时，最大匹配可用 Edmonds **开花算法（blossom）** $O(V^3)$，需处理奇环缩花，复杂度与实现难度显著上升。
- **最小费用最大流**：把匹配看作流量、收益看作费用，可统一处理带权、最优等多目标场景，见 [Network Flow](/docs/CS/Algorithms/graph/Network_Flow.md)。
- **稳定匹配 / 稳定婚姻**：不追求匹配数最多，而追求「没人愿意换搭档」的稳定性，由 Gale–Shapley 算法 $O(N^2)$ 求解。
- **Hall 定理**：二分图存在完美匹配当且仅当对每个左顶点子集 $S$，其邻居集合 $|N(S)| \ge |S|$；它是匹配存在性的判定条件，也常用于证明题。

## Links

- [graph](/docs/CS/Algorithms/graph/graph.md)
- [Network Flow](/docs/CS/Algorithms/graph/Network_Flow.md)
- [Search](/docs/CS/Algorithms/search.md)

## References

1. [二分图最大匹配 - OI Wiki](https://oi-wiki.org/graph/graph-matching/bigraph-match/)
2. [二分图匹配 - CP-Algorithms](https://cp-algorithms.com/graph/augmenting_digraph/)
3. Hopcroft, J. E. & Karp, R. M. *An n^{5/2} Algorithm for Maximum Matchings in Bipartite Graphs*, SIAM J. Comput. 1973.
4. Kőnig, D. *Graphen und Matrizen*, 1931.