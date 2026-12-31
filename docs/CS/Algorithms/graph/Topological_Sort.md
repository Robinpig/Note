## Introduction

拓扑排序（Topological Sorting）要解决的问题是：给一个有向无环图（DAG）的所有节点排序，使得对每条有向边 $u \to v$，$u$ 都排在 $v$ 前面（前面的节点不依赖于后面的节点）。若图中存在环，则不存在拓扑序；因此拓扑排序也常用来**判环**。

拓扑序一般**不唯一**：当多个节点同时入度为 0 时，它们的相对顺序可以任意。若要求字典序最小的拓扑序，把 Kahn 算法中的栈 / 队列换成**最小堆**即可。

## AOV Networks

一个 AOV 网（Activity On Vertex Network）必定是 DAG：活动表示在顶点上，有向边表示活动之间的先后依赖关系。拓扑排序的过程：

- 在网络中选择一个入度为 0 的顶点输出；
- 删除该顶点及所有以它为起点的边；
- 重复上述过程，直至所有顶点都被输出；若仍有顶点但不存在入度为 0 的点，说明图中有环，拓扑排序无法完成。

使用邻接表存储，每个顶点维护入度。删去某顶点的出边等价于把其所有邻居入度减 1，用栈或队列暂存入度为 0 的顶点。

### Kahn Algorithm

```java
List<Integer> topologicalSort(int n, List<List<Integer>> adj) {
    int[] indeg = new int[n];
    for (int u = 0; u < n; u++)
        for (int v : adj.get(u)) indeg[v]++;

    Queue<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < n; i++) if (indeg[i] == 0) q.add(i);

    List<Integer> order = new ArrayList<>();
    while (!q.isEmpty()) {
        int u = q.poll();
        order.add(u);
        for (int v : adj.get(u)) {
            if (--indeg[v] == 0) q.add(v);
        }
    }
    return order.size() == n ? order : List.of();   // 空列表表示有环
}
```

- 时间 $O(V+E)$，空间 $O(V+E)$。
- 每个顶点至多入队一次、每条边被检查一次；无需显式删除节点。
- 若 `order.size() < n`，剩余顶点构成环或依赖环，原图不是 DAG。

### DFS-Based Topological Sort

另一种写法是对图做 DFS，在**后序位置**（所有邻居访问完后）把节点加入结果末尾，最后反转结果：

```java
void dfs(int u) {
    visited[u] = true;
    for (int v : adj.get(u)) if (!visited[v]) dfs(v);
    order.add(u);          // 后序
}
// 对每个未访问节点 dfs；最终 reverse(order)
```

DFS 版本同样 $O(V+E)$，且可在递归中检测后向边（遇到当前递归栈中的节点即为环）。缺点是对超大图可能递归栈溢出，需显式栈或增大栈空间；Kahn 算法没有递归问题，且能直接判断环。

## AOE Networks

AOE 网（Activity On Edge Network）是带权有向图：顶点表示**事件**，有向边表示**活动**，边权表示活动持续时间。AOE 网无环，且通常有唯一入度为 0 的源点与唯一出度为 0 的汇点。AOV 网的活动在顶点上，AOE 网的活动在边上，这是二者核心区别。

相关概念（设边 $(u,v)$ 权值为 $w(u,v)$）：

- **事件最早发生时间 $ve(v)$**：从源点到 $v$ 的最长路径长度。拓扑序上递推：
  $$ve(v) = \max_{u \to v}\{ve(u) + w(u,v)\}, \quad ve(\text{源}) = 0.$$
- **事件最迟发生时间 $vl(v)$**：在不推迟总工期的前提下，事件 $v$ 最晚可发生的时间。按逆拓扑序递推：
  $$vl(v) = \min_{v \to w}\{vl(w) - w(v,w)\}, \quad vl(\text{汇}) = ve(\text{汇}).$$
- **活动最早开始时间 $e(u,v) = ve(u)$**：活动从事件 $u$ 发生后即可开始。
- **活动最迟开始时间 $l(u,v) = vl(v) - w(u,v)$**：不推迟汇点完成时间的最晚开始时刻。
- **关键活动**：$e(u,v) = l(u,v)$ 的活动，即没有机动时间（松弛量 $l-e=0$）。
- **关键路径**：从源点到汇点的最长路径；其上活动均为关键活动，路径长度即完成整个工程的最短工期。

## Critical Path

AOE 网中的活动可并行执行，因此完成整个工程的最短时间不是所有活动时间之和，而是**源点到汇点的最长路径长度**（因为所有前驱活动必须全部完成才能触发后继事件）。这条最长路径称为关键路径，决定工程总工期。

求关键路径的步骤：

1. 对 AOE 网做拓扑排序（若不能完成则存在环，输入非法）；
2. 按拓扑序正推 $ve$；
3. 按逆拓扑序反推 $vl$（汇点 $vl = ve$）；
4. 枚举每条边计算 $e = ve(u)$、$l = vl(v) - w(u,v)$；$e=l$ 的边为关键活动，串起来即关键路径。

**注意**：关键路径可能不唯一；缩短某个关键活动不一定能缩短总工期（可能使另一条路径成为新的关键路径）；缩短非关键活动超过其松弛量也会使它变成关键活动。

## Applications

- 判断有向图是否有环（Kahn 输出不足 $n$ 个即含环；DFS 检查后向边）。
- 依赖解析与任务调度：包管理器、构建系统（Make / Bazel）、课程先修关系、数据库迁移顺序。
- 编译器的指令调度与循环优化中的依赖排序。
- AOE 关键路径用于项目工期估算、资源调配与关键活动识别。
- 判断图是否是一条链（拓扑序唯一 + 相邻节点有边）。

## Links

- [graph](/docs/CS/Algorithms/graph/graph.md)
- [Shortest Path](/docs/CS/Algorithms/graph/Shortest_Path.md)
- [Tarjan](/docs/CS/Algorithms/graph/Tarjan.md)

## References

1. [拓扑排序 - OI Wiki](https://oi-wiki.org/graph/topo/)
2. [Topological Sort - CP-Algorithms](https://cp-algorithms.com/graph/topological-sort.html)
3. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 22.