## Introduction

**最小树形图**（minimum spanning arborescence / minimum-cost branching）是 **Edmonds 算法**解决的问题：给定有向图与根节点 $r$，选择一组有向边，使每个非根节点恰有一条入边且从 $r$ 可到达所有节点，并最小化边权总和。它是无向图最小生成树在**有向图**上的对应物，也被称为 Chu–Liu / Edmonds 算法（Chu & Liu 1965，Edmonds 1967）。

与无向 MST 不同，有向图上的贪心「按权值排序、不成环就选」并不正确：每条边都有方向，且每个非根点只能有一个入边。Edmonds 算法通过**缩环**处理冲突，是组合优化中「先选最小入边、再修正环」的经典范式。

## Basic Idea

算法要求：

- 图无重边（有重边时保留每条入边中权值最小的那条，或按需保留）；
- 根节点 $r$ 没有入边（若有，先删除或忽略）；
- 若存在除根外入度为 0 的节点，则不存在树形图。

核心步骤：

1. **最小入边贪心**：对每个非根节点 $v$，选择所有指向 $v$ 的边中权值最小的一条，记入 `pre[v]`，累加权值到答案。
2. **判环**：若这些最小入边构成环（除根外每个点入度 1 的图中，环与树形图互斥），则必须打破环：环内不能全选这些最小入边，至少有一条要替换为进入环的其他边。
3. **缩环**：把每个环缩成一个新节点，重新赋权。对环外节点 $u$ 到环上节点 $v$ 的边 $(u,v)$（权 $w$），改为从 $u$ 到缩后环节点、权值：

$$
w' = w - w(pre[v]),
$$

其中 $w(pre[v])$ 是环上 $v$ 原最小入边的权值。对环上节点到环外的边，保留原权值（缩环只影响进入环的边）。同时记录边的来源节点，用于最后展开还原。
4. **递归 / 迭代**：缩环后得到规模更小的等价问题，继续步骤 1~3，直到无环；展开所有缩环，把答案调整回原图。

## Correctness Sketch

- 无环时，每个非根节点选最小入边、且根可达所有节点，显然是以根为根的最小树形图（任一树形图都必须为每个非根点选一条入边，贪心已经取到每条入边的最小可能）。
- 存在环 $C$ 时，任何树形图都不可能包含环中所有节点选出的最小入边（否则形成有向环，根无法进入该环且环内无法形成树）。因此树形图至少替换环上一条入边。缩环与权值调整 $w - w(pre[v])$ 把「替换某条入边」的额外代价记到新边上，缩环后问题与原问题最优值一一对应（相差已累加的环上最小入边之和）；归纳即可。
- 若缩环后无法选满入边或根不可达，则原图不存在树形图。

## Complexity and Implementation Notes

- 经典 Edmonds（Chu–Liu）逐次找环、缩点、重构，复杂度 $O(VE)$；
- 更优的 $O(E\log V)$ 实现（Tarjan 等）使用并查集与可并堆，适合大规模稀疏图；
- 竞赛中常见 $O(VE)$ 写法：每次 DFS 判环、用 `id[]` 标记环编号、`vis[]` 标记访问链，缩点后重建边集与编号，重复直到无环。

```text
ans = 0
loop:
    对每个非根点选最小入边 in[v], pre[v]
    若存在非根点 in[v] == INF: 无解
    ans += in[v]
    用 DFS 找环，给环编号 id[]
    if 没有环: break
    给非环节点分配新编号
    对每条边 (u, v, w):
        u' = id[u], v' = id[v]
        if u' != v': w' = w - in[v]       // 进入缩环的边
        加入新图边 (u', v', w')
    更新 n, root, 继续
```

**输出方案**：若只需要最小权值，上述流程足够；若需要具体边集，需在缩环时记录每条新边对应的原边，展开时替换环上入边，并注意最终答案等于每次累加的 `in[v]` 减去后续调整（或按展开后的边重新求和）。

## Applications

- **有向网络设计**：从中心广播站 / 根服务器到所有节点的最小成本有向广播树（每个节点只需一条入边）。
- **依赖与供应链**：每个任务选择一个前置依赖，最小化总成本，且避免循环依赖。
- **图论建模**：作为一般图匹配（blossom 缩花）之外另一个「缩环」范式；也用于研究有向图上的生成结构。
- **与无向 MST 对比**：无向 MST 可用 Kruskal / Prim 直接贪心；有向树形图必须处理「环」冲突，因此需要 Edmonds 缩环或更复杂的算法。

## Links

- [graph](/docs/CS/Algorithms/graph/graph.md)
- [Minimum Spanning Tree](/docs/CS/Algorithms/graph/Minimum_Spanning_Tree.md)
- [Tarjan](/docs/CS/Algorithms/graph/Tarjan.md)

## References

1. Edmonds, J. *Optimum Branchings*, Journal of Research of the National Bureau of Standards, 1967.
2. Chu, Y. J. & Liu, T. H. *On the Shortest Arborescence of a Directed Graph*, 1965.
3. [最小树形图 - OI Wiki](https://oi-wiki.org/graph/dmst/)
4. Tarjan, R. E. *Finding Optimum Branchings*, 1977.