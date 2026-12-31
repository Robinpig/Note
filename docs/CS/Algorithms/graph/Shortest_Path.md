## Introduction

最短路径问题是图论中最基础、工程中应用最广的问题之一：给定带权图 $G=(V,E)$ 与起点 $s$，求 $s$ 到其余顶点（或到指定终点 $t$）的最小路径权值和。它直接对应地图导航、网络路由、任务调度和游戏寻路等场景。

按需求可分为：

- **单源最短路（SSSP）**：固定一个源点，求它到所有顶点的最短路；只需到一个终点时也属于此类。
- **全源最短路（APSP）**：求任意两对顶点之间的最短路，可视为对每个顶点跑一次 SSSP。
- **单源单目标**：只关心 $s\to t$；若允许启发式，可用 A* 加速。

按图的特征又可分为 **无权图 / 带权图**、**非负权 / 含负权**、**有向 / 无向**、**有无负环**、**是否为 DAG**。不同算法的差异本质上是对这些条件的不同利用；题解与练习见 [question/Shortest-Path](/docs/CS/Algorithms/question/Shortest-Path.md)，图论总览见 [graph](/docs/CS/Algorithms/graph/graph.md)。

## Notation and Relaxation

记 $d(u,v)$ 为 $u$ 到 $v$ 的最短路权值，$w(u,v)$ 为边权，$\delta(s,v)$ 表示真实最短距离。核心操作是**松弛（relaxation）**：

$$
\text{if } d[v] > d[u] + w(u,v) \text{ then } d[v] \leftarrow d[u] + w(u,v)
$$

所有单源最短路算法都可以看成「按某种顺序做松弛」：Dijkstra 按当前距离最小的未确定点扩展，Bellman-Ford 按边数上限做多轮全域松弛，DAG 上按拓扑序一次扫描，Floyd 则按「允许经过的中转点集合」分层松弛。

**路径性质**：

- 最短路的最优子结构：若 $s\to v$ 的最短路经过 $u$，则其 $s\to u$ 段和 $u\to v$ 段也分别是最短路。
- 若图中存在从 $s$ 可达的**负环**，$s$ 到环上及环后可达顶点的最短路无下界（不存在有限最短路）。
- 无负环时，最短路可以取为简单路径（至多 $V-1$ 条边）。

## Dijkstra's Algorithm

Dijkstra 算法解决**非负边权图**的单源最短路。基本思想是维护两个顶点集合：$S$ 中存放已确定最短路的顶点，$T$ 中存放待确定的顶点；初始时 $S$ 只含起点。

流程：

1. 初始化 `dist[s]=0`，其余顶点 `dist=∞`；
2. 从未确定集合中取出 `dist` 最小的顶点 $x$，标记为已确定；
3. 遍历 $x$ 的所有出边 $(x,y,w)$，若 `dist[y] > dist[x] + w`，则更新 `dist[y]`；
4. 重复 2、3 直到所有顶点确定（或用堆时堆空）。

朴素实现每轮线性找最小点，时间 $O(V^2)$；用二叉堆维护 `dist`，每次取最小值与插入/更新均 $O(\log V)$，总时间 $O((V+E)\log V)$，稀疏图上更优。

```java
// Dijkstra：邻接表 + 小根堆，适用于非负权图
int[] dijkstra(int n, List<int[]>[] graph, int s) {
    int INF = Integer.MAX_VALUE / 2;
    int[] dist = new int[n];
    Arrays.fill(dist, INF);
    dist[s] = 0;
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);
    pq.offer(new int[]{0, s});
    while (!pq.isEmpty()) {
        int[] cur = pq.poll();
        int d = cur[0], u = cur[1];
        if (d != dist[u]) continue;            // 过期记录，跳过
        for (int[] e : graph[u]) {
            int v = e[0], w = e[1];
            if (dist[v] > d + w) {
                dist[v] = d + w;
                pq.offer(new int[]{dist[v], v});
            }
        }
    }
    return dist;
}
```

**正确性（贪心）**：每次从 $T$ 中取出的最小 `dist` 顶点 $u$，其 `dist[u]` 已经等于真实最短距离。若存在更短路径，路径上必先经过某个仍在 $T$ 中的顶点 $x$，而由非负边权可知 $d(s,x) \le d(s,u)$，与 $u$ 是当前最小值矛盾（若相等也已在扩展 $x$ 时覆盖）。因此每个顶点被确定后距离不会再改变。

**为什么不能有负权**：负权边会破坏上面的单调性——一个已加入 $S$ 的顶点，其最短路径可能经由尚未确定的负权边再次变短，贪心假设失效。例如 $s\to a=2$、$s\to b=5$、$b\to a=-10$，Dijkstra 会先确定 $a$，却错过经 $b$ 的更短路径。

**工程细节**：

- 邻接矩阵版 Dijkstra 的循环写成 `for (int y = 0; y < n; ++y) dist[y] = min(dist[y], dist[x] + g[x][y])`，对稠密图 $O(V^2)$ 反而比堆更稳；
- 无法到达的顶点保持 `INF`，不要参与加法导致溢出；
- 链路状态路由协议（如 OSPF）在每台路由器上运行 Dijkstra 计算最短路径树，这是 Dijkstra 在网络工程中的直接应用。

## Bellman-Ford Algorithm

Bellman-Ford 采用**动态规划**思想处理**含负权边**的单源最短路。设 `dist[v]` 为从源点到 $v$、边数不超过 $i$ 的最短路，则第 $i+1$ 轮对所有边做一次松弛，相当于「多允许一条边」：

$$
d_{i+1}[v] = \min\Big(d_i[v],\ \min_{(u,v)\in E}\big(d_i[u] + w(u,v)\big)\Big)
$$

由于无负环时最短路至多 $V-1$ 条边，做 $V-1$ 轮即可收敛，时间 $O(VE)$：

```java
// Bellman-Ford：适用于含负权边的图，可顺带检测负环
boolean bellmanFord(int n, List<int[]> edges, int s, int[] dist) {
    int INF = Integer.MAX_VALUE / 2;
    Arrays.fill(dist, INF);
    dist[s] = 0;
    for (int i = 1; i < n; i++) {
        boolean changed = false;
        for (int[] e : edges) {
            int u = e[0], v = e[1], w = e[2];
            if (dist[u] != INF && dist[v] > dist[u] + w) {
                dist[v] = dist[u] + w;
                changed = true;
            }
        }
        if (!changed) break;                    // 提前收敛
    }
    // 第 n 轮仍能松弛 ⇒ 存在可达负环
    for (int[] e : edges) {
        if (dist[e[0]] != INF && dist[e[1]] > dist[e[0]] + e[2]) return false;
    }
    return true;
}
```

**SPFA（Shortest Path Faster Algorithm）** 是 Bellman-Ford 的队列优化：只把「距离被更新过」的顶点入队，平均性能较好，但最坏复杂度仍是 $O(VE)$，构造性数据可以卡到与 BF 同阶，不能当作无条件的线性算法。若需要判断负环，可记录每个顶点入队次数，某个点入队次数达到 $V$ 即存在可达负环（该判据是充分条件，工程上更稳妥的是额外做一轮边扫描）。

Bellman-Ford 的优点是实现简单、能处理负权并检测负环；缺点是 $O(VE)$，稀疏图也可能很慢。竞赛与工程中的折中是 SPFA，但必须接受它的最坏复杂度。

## Floyd-Warshall Algorithm

Floyd-Warshall 求**任意两点间最短路**，用动态规划思想：定义 $dp[k][i][j]$ 为「只允许经过编号 $1..k$ 的顶点作为中转点时，$i$ 到 $j$ 的最短路」。分两种情况：不经过 $k$，或经过 $k$：

$$
d_k[i][j] = \min\Big(d_{k-1}[i][j],\ d_{k-1}[i][k] + d_{k-1}[k][j]\Big)
$$

第一维可以原地滚动，得到经典三重循环：

```java
// Floyd-Warshall：d[i][j] 初始化为边权，d[i][i]=0
for (int k = 0; k < n; k++)
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            if (d[i][k] < INF && d[k][j] < INF)
                d[i][j] = Math.min(d[i][j], d[i][k] + d[k][j]);
```

- **复杂度**：$O(V^3)$ 时间、$O(V^2)$ 空间，适合稠密图或顶点数较小的图（如 $V\le 500$）。
- **负环判定**：跑完后若存在 $d[i][i] < 0$，则存在负环（包括通过负权边形成的环）。
- **路径还原**：维护 `next[i][j]`，初始化 `next[i][j]=j`，当 $d[i][k]+d[k][j]<d[i][j]$ 时同步更新；沿 `next` 走即可输出路径。
- **传递闭包**：把边权视为布尔值（可达 / 不可达），同样的三重循环可求任意两点可达性，常用 bitset 加速到 $O(V^3/64)$。

**循环顺序不能乱**：$k$ 必须是最外层。因为 $d_k$ 依赖的是 $d_{k-1}$ 的第 $k$ 行/列，原地滚动时若把 $k$ 放在内层，会提前使用尚未完成中转的中间值。这是 Floyd 最常见的实现错误。

## Johnson's Algorithm

Johnson 算法适用于**稀疏图的全源最短路**（允许负权边但不能有负环），思想是先用势函数把负权边重新标号成非负权，再对每个顶点跑 Dijkstra：

1. 给定图 $G=(V,E)$，增加一个新顶点 $s$，让 $s$ 与原图所有顶点相连，边权为 0，得到 $G'$；
2. 以 $s$ 为源点运行 Bellman-Ford，得到势函数 $h[v]=\delta(s,v)$（若无负环则有限）；
3. 对原图每条边 $(u,v)$ 重新赋权：$w'(u,v)=w(u,v)+h[u]-h[v]$，由三角不等式 $h[v]\le h[u]+w(u,v)$ 可知 $w'(u,v)\ge 0$；
4. 删去新增顶点 $s$，对每个原顶点运行 Dijkstra，得到 $d'(u,v)$ 后还原真实距离 $d(u,v)=d'(u,v)-h[u]+h[v]$。

时间 $O(V^2\log V + VE)$（$V$ 次 Dijkstra 加一次 Bellman-Ford），优于对稀疏图重复 Bellman-Ford 的 $O(V^2E)$。**负环检测**在第一步 Bellman-Ford 中完成：若 $s$ 可达负环则算法终止并报告。

## DAG Shortest Path

若图是**有向无环图**（DAG），可以按拓扑序做一次线性扫描：拓扑序保证当处理 $u$ 时，所有指向 $u$ 的边都已松弛完毕，因此从源点出发只需按拓扑序遍历每个顶点一次：

```text
dist[s] = 0
for u in topological_order:
    if dist[u] == INF: continue
    for (u, v, w) in adj[u]:
        dist[v] = min(dist[v], dist[u] + w)
```

时间 $O(V+E)$，可处理负权边，且无需 Bellman-Ford 的多轮迭代。它是「先排序、再线性 DP」的典型，也解释了为什么 DAG 上的最短路、最长路、计数问题都可以统一处理；拓扑排序细节见 [Topological_Sort](/docs/CS/Algorithms/graph/Topological_Sort.md)。

## A* Search

A* 算法面向**单源单目标**、常带几何启发信息的场景（地图导航、网格寻路、游戏 AI）。它为每个顶点 $n$ 维护：

$$
f(n)=g(n)+h(n)
$$

其中 $g(n)$ 是从起点到 $n$ 的已知代价，$h(n)$ 是 $n$ 到终点的**启发式估计**。算法每次扩展 $f$ 最小的顶点，相当于「Dijkstra 的优先级加上朝目标的估计」。

A* 最早可追溯到 1968 年 Hart、Nilsson、Raphael 的论文《A Formal Basis for the Heuristic Determination of Minimum Cost Paths》。它把启发式方法（类似 BFS / 贪心，朝目标方向扩展）与 Dijkstra 的代价保证结合起来：

- **可采纳性（admissible）**：若对所有 $n$ 有 $h(n)\le h^*(n)$（真实剩余代价），则 A* 一定找到最优解；
- **一致性 / 单调性（consistent）**：若 $h(u)\le w(u,v)+h(v)$ 且 $h(t)=0$，则每个顶点第一次被扩展时 $g$ 已最优，可配合 closed 集使用；一致必可采纳，反之不必然；
- $h\equiv 0$ 时退化为 Dijkstra；$h$ 越接近真实剩余代价，扩展的节点越少；
- 若 $h$ 不可采纳，A* 可能更快但不保证最优；若 $h$ 过大，会退化成贪心最佳优先搜索。

```text
open = { (f=0, g=0, s) }
while open not empty:
    u = pop min f
    if u == target: reconstruct path; return
    for (v, w) in adj[u]:
        tentative = g[u] + w
        if tentative < g[v]:
            g[v] = tentative
            h_v = heuristic(v, target)   // 需可采纳
            push (g[v] + h_v, g[v], v)
```

A* 的时间复杂度取决于启发式质量：最坏情况与 Dijkstra 同阶，但好的 $h$（如网格中的曼哈顿距离、欧氏距离）能把搜索限制在目标附近；它不要求边权非负吗？**如果要求最优保证，边权与启发式仍应满足非负/一致条件**，否则闭集剪枝可能丢掉更优路径。对于动态障碍、超大图或实时性优先的场景，可进一步使用加权 A*（允许次优）、D* 或双向搜索。

## Comparison and Selection

| 算法 | 适用图 | 问题 | 时间复杂度 | 负权 | 负环检测 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| BFS | 无权图 | 单源 | $O(V+E)$ | 不适用 | 不适用 |
| Dijkstra（堆） | 非负权 | 单源 | $O((V+E)\log V)$ | 否 | 否 |
| Bellman-Ford | 一般有向图 | 单源 | $O(VE)$ | 是 | 是 |
| SPFA | 一般有向图 | 单源 | 最坏 $O(VE)$ | 是 | 是（计数判据需谨慎） |
| Floyd-Warshall | 稠密图 / 小规模 | 全源 | $O(V^3)$ | 是（无负环时） | 是 |
| Johnson | 稀疏图 | 全源 | $O(V^2\log V+VE)$ | 是（借助 BF） | 是 |
| DAG 拓扑序 | DAG | 单源 | $O(V+E)$ | 是 | 不适用（无环） |
| A* | 带启发信息的图 | 单源单目标 | 取决于启发式，最坏同 Dijkstra | 需谨慎 | 否 |

选择顺序可以这样记：

1. 无权图先想 BFS；
2. 有负权边、需要检测负环，用 Bellman-Ford（或接受最坏复杂度的 SPFA）；
3. 非负权、单源，用堆优化 Dijkstra；
4. 是 DAG，用拓扑序一次扫描；
5. 全源且图小 / 稠密，用 Floyd；全源且稀疏且有负权，用 Johnson；
6. 只要一个终点且有可靠启发函数，用 A*。

## Pitfalls

- **Dijkstra 用于负权边**：典型错误是「看起来结果差不多」，但只要有负边就可能漏掉最优路径。
- **Floyd 的 $k$ 循环位置**：必须最外层，且 $i,j$ 都从 0 遍历，不能只遍历下三角导致不对称。
- **负环判定的可达性**：只能判定**从源点可达**的负环；全图任意负环需对所有点或加超源点处理。
- **距离溢出**：`INF` 选得过大再相加会溢出为负数，判断 `dist[u] != INF` 再加，或使用 `long`。
- **重边与自环**：邻接矩阵初始化为最小值，保留最小重边；自环若为负会直接构成负环。
- **A* 的 closed 集与不一致启发式**：启发式不一致时，第一次弹出目标不一定是最终最优，需要允许重开节点或采用可采纳 + 正确终止条件。

## Links

- [graph](/docs/CS/Algorithms/graph/graph.md)
- [Minimum Spanning Tree](/docs/CS/Algorithms/graph/Minimum_Spanning_Tree.md)
- [Topological Sort](/docs/CS/Algorithms/graph/Topological_Sort.md)
- [question/Shortest-Path](/docs/CS/Algorithms/question/Shortest-Path.md)
- [Greedy](/docs/CS/Algorithms/paradigm/Greedy.md)

## References

1. [最短路 - OI Wiki](https://oi-wiki.org/graph/shortest-path/)
2. [Dijkstra - CP-Algorithms](https://cp-algorithms.com/graph/dijkstra.html)
3. [Bellman-Ford - CP-Algorithms](https://cp-algorithms.com/graph/bellman_ford.html)
4. [Floyd-Warshall - CP-Algorithms](https://cp-algorithms.com/graph/all-pair-shortest-path-floyd-warshall.html)
5. [Johnson's Algorithm - CP-Algorithms](https://cp-algorithms.com/graph/all-pair-shortest-path.html)
6. Hart, P. E., Nilsson, N. J. & Raphael, B. *A Formal Basis for the Heuristic Determination of Minimum Cost Paths*, 1968.
7. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 24–25.