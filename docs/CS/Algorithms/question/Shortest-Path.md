## Introduction

最短路径问题是图论中最直观的问题之一：给定两个点 A 和 B，它们之间的最短路径是什么？在计算机科学中，最短路径问题有多种形式，需要不同算法处理。为简化与通用，问题通常定义在某个输入图 $G=(V,E)$ 上：边可以有权重（加权图），可以双向（无向图），也可以存在环。下面是一个无向加权图的示例：

<div style="text-align: center;">

![](./img/Shortest-Path-P1.png)

</div>

<p style="text-align: center;">图 1. 一个无向加权图：顶点表示地点，边权表示距离或代价。</p>

按需求可分为**单源最短路**（求源点到所有点，或只到某一个终点）与**全源最短路**（任意两点之间）；按图的性质可分为无权图、非负权图、含负权图与有向无环图（DAG）。原理推导与算法对比见 [Shortest Path](/docs/CS/Algorithms/graph/Shortest_Path.md)，本页保留题解与刷题入口。

## Problem Types

- **单源最短路（SSSP）**：固定起点 $s$，求 $s$ 到其余顶点（或指定终点 $t$）的最短路。
- **全源最短路（APSP）**：求任意两点间最短路，可视为对每个顶点跑一次 SSSP。
- 常见算法：Dijkstra、Bellman-Ford、SPFA、Floyd-Warshall、Johnson、A*；若图是 DAG，还可按拓扑序一次扫描。

应用包括地图导航、道路网络与物流规划、计算机网络路由（如链路状态路由协议在每台路由器上运行 Dijkstra 构建最短路径树）等。

## Dijkstra: Network Delay Time

Dijkstra 用于**非负边权图**的单源最短路。基本流程：初始化起点距离为 0；每次从未确定顶点中取距离最小者，标记确定并用它松弛所有出边；重复直到所有顶点确定。朴素实现 $O(n^2)$，堆优化后 $O((n+m)\log n)$。若存在负权边，Dijkstra 可能得到错误结果，应改用 Bellman-Ford 或 Johnson。

下面用堆优化 Dijkstra 解 LeetCode 743（Network Delay Time）：从节点 `k` 出发，求所有节点收到信号的时间；若存在不可达节点返回 `-1`，否则返回所有最短路中的最大值。

```java
class Solution {
    public int networkDelayTime(int[][] times, int n, int k) {
        int INF = Integer.MAX_VALUE / 2;
        List<List<int[]>> graph = new ArrayList<>();
        for (int i = 0; i < n; i++) graph.add(new ArrayList<>());
        for (int[] t : times) {
            graph.get(t[0] - 1).add(new int[]{t[1] - 1, t[2]});
        }

        int[] dist = new int[n];
        Arrays.fill(dist, INF);
        dist[k - 1] = 0;

        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);
        pq.offer(new int[]{0, k - 1});

        while (!pq.isEmpty()) {
            int[] cur = pq.poll();
            int d = cur[0], u = cur[1];
            if (d != dist[u]) continue;          // 跳过过期堆元素
            for (int[] e : graph.get(u)) {
                int v = e[0], w = e[1];
                if (dist[v] > d + w) {
                    dist[v] = d + w;
                    pq.offer(new int[]{dist[v], v});
                }
            }
        }

        int ans = 0;
        for (int d : dist) {
            if (d == INF) return -1;
            ans = Math.max(ans, d);
        }
        return ans;
    }
}
```

正确性要点：已确定集合中的顶点距离不会再被更短路径更新，因为所有边权非负，未确定顶点到起点的距离不小于当前取出的最小值。负权边会破坏这一单调性。

## Floyd-Warshall

Floyd-Warshall 一次性求所有顶点对之间的最短路径，核心是动态规划：求 $i$ 到 $j$ 的最短路时，分「经过中转点 $k$」与「不经过 $k$」两种情况取较小值。用邻接矩阵存储，$k$ 必须放在最外层循环：

```java
// d[i][j] 初始化为边权；d[i][i]=0，不存在的边为 INF
for (int k = 0; k < n; k++)
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            if (d[i][k] < INF && d[k][j] < INF)
                d[i][j] = Math.min(d[i][j], d[i][k] + d[k][j]);
```

时间复杂度 $O(n^3)$，适合稠密图或顶点数较小的场景。跑完后若存在 `d[i][i] < 0`，说明图中有负环；需要输出路径时可同步维护 `next[i][j]`。

## Bellman-Ford and Negative Cycle

Bellman-Ford 用动态规划思想处理含负权边的图：对所有边做 $V-1$ 轮松弛，若第 $V$ 轮仍能松弛则存在从源点可达的负环。总时间复杂度 $O(VE)$。SPFA 用队列只处理距离被更新的顶点，平均更快但最坏仍为 $O(VE)$，构造数据可以卡慢。

模板题：[洛谷 P3385 【模板】负环](https://www.luogu.com.cn/problem/P3385)。练习时注意：

- 负环判定只针对源点可达的负环；若全图任意负环都要检测，可建超级源点向所有点连 0 权边后再跑 Bellman-Ford。
- `dist[u] != INF` 时再做 `dist[u] + w`，避免溢出成负数被误判为可松弛。
- 多组数据要清空 `dist` 与边表。

## Johnson's Algorithm

Johnson 算法用于稀疏图的全源最短路，并允许负权边（无负环）：

1. 给定图 $G=(V,E)$，增加新顶点 $s$ 并向所有顶点连权值为 0 的边，得到 $G'$；
2. 以 $s$ 为源点运行 Bellman-Ford，得到势函数 $h[v]=\delta(s,v)$；
3. 对原图每条边 $(u,v)$ 重新赋权：$w'(u,v)=w(u,v)+h[u]-h[v]\ge 0$；
4. 删去 $s$，对每个原顶点运行 Dijkstra，最后还原 $d(u,v)=d'(u,v)-h[u]+h[v]$。

时间复杂度 $O(V^2\log V+VE)$，优于稀疏图上重复 Bellman-Ford 的 $O(V^2E)$；若第 2 步检测到负环，算法直接报告无解。

## A* Search

A* 算法由 Hart、Nilsson、Raphael 于 1968 年在《A Formal Basis for the Heuristic Determination of Minimum Cost Paths》中提出，面向**单源单目标**寻路。它给每个节点计算

$$
f(n)=g(n)+h(n)
$$

其中 $g(n)$ 是从起点到 $n$ 的已走代价，$h(n)$ 是 $n$ 到终点的启发式估计。算法每次扩展 $f$ 最小的节点，相当于把 Dijkstra 的最短代价优先与朝目标方向的贪心启发结合起来。

- 若 $h(n)$ 对所有节点满足 $h(n)\le h^*(n)$（可采纳），A* 保证找到最短路径；
- 若启发函数一致（$h(u)\le w(u,v)+h(v)$），节点第一次被扩展时距离已最优；
- $h\equiv 0$ 时 A* 退化为 Dijkstra；$h$ 越接近真实剩余代价，扩展节点越少；
- 启发式不可采纳时可能更快但不保证最优。

完整推导、复杂度对比与常见实现错误见 [Shortest Path](/docs/CS/Algorithms/graph/Shortest_Path.md)。

## Links

- [Shortest Path](/docs/CS/Algorithms/graph/Shortest_Path.md)
- [graph](/docs/CS/Algorithms/graph/graph.md)
- [Greedy](/docs/CS/Algorithms/paradigm/Greedy.md)
- [Dynamic Programming](/docs/CS/Algorithms/DP/DP.md)

## References

1. [最短路 - OI Wiki](https://oi-wiki.org/graph/shortest-path/)
2. [Dijkstra - CP-Algorithms](https://cp-algorithms.com/graph/dijkstra.html)
3. [Bellman-Ford - CP-Algorithms](https://cp-algorithms.com/graph/bellman_ford.html)
4. [Floyd-Warshall - CP-Algorithms](https://cp-algorithms.com/graph/all-pair-shortest-path-floyd-warshall.html)
5. [Johnson's Algorithm - CP-Algorithms](https://cp-algorithms.com/graph/all-pair-shortest-path.html)