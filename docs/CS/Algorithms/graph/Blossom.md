## Introduction

**一般图最大匹配**（maximum matching in general graphs）不再要求图是二分图：顶点可任意连边，允许奇环（长度为奇数的环）。此时匈牙利 / Hopcroft–Karp 的「交替路 + 直接增广」会失效——奇环会让搜索树里出现「同一层的边」，破坏二分图的层级结构。Edmonds（1965）提出的**开花算法（Blossom Algorithm）**通过把奇环**缩成一朵花**解决这一问题，是一般图匹配的经典多项式算法。

二分图匹配见 [Matching](/docs/CS/Algorithms/graph/Matching.md)，图论总览见 [graph](/docs/CS/Algorithms/graph/graph.md)。

## Why Bipartite Algorithms Fail

在二分图中，从某个未匹配点出发做交替 BFS（未匹配边走一步、匹配边回一步）时，所有边都在左右两侧之间，因此不会出现「同一棵树里两个同层顶点相连」的情况；收缩边集与增广路结构清晰。

一般图中，交替搜索树可能出现一条连接**同一树、同奇偶层**的边，它与树上的路径一起构成一个**奇环**（blossom）。若直接忽略或错误处理这条边，会漏掉经过该奇环的增广路；若把环上所有点简单当作已访问，又可能与外部匹配冲突。Blossom 算法的关键就是把这个奇环视为一个整体（缩点）。

## Blossom Contraction

**花（blossom）**：在交替树中，由一条连接同层顶点的边与树上路径形成的奇环。例如：

```
      r (未匹配)
     / \
    a   b
    |   |
    x---y     ← x,y 同层，边 x-y 与路径 x-a-r-b-y 形成奇环
```

算法维护一个**交替森林**：根都是未匹配顶点，树中边交替为未匹配 / 匹配边，奇数层顶点（外点 / outer）通过未匹配边扩展，偶数层（内点 / inner）通过匹配边连接。

当发现一条连接两个外点的边 $(u,v)$：

1. 若它们在不同树中，则找到增广路，沿路径翻转匹配，匹配数 +1；
2. 若它们在同一棵树中，则 $(u,v)$ 与树上路径构成奇环（blossom）。

**缩花**：把整个奇环缩成一个「超级节点」，环上所有顶点视为等价：

- 环内顶点到环外的边都挂到超级节点上；
- 超级节点视为**外点**（奇数层），其内部匹配结构保留；
- 在后续搜索中，进入超级节点时记录是从哪个顶点进入、通过哪条环内路径展开，以便最终找到增广路并展开还原。

**为什么可以缩**：奇环中任意两个顶点之间都有两条奇偶性不同的路径；把环缩成一个外点后，从环外进入环再离开时，总能选择合适奇偶性的路径衔接，因此缩花不改变「是否存在增广路」以及最大匹配大小。展开时按记录的前驱信息恢复具体匹配边。

## Algorithm Outline

以朴素 $O(VE)$ / $O(V^3)$ 版本为例（每次从未匹配顶点找增广路）：

```text
for each unmatched vertex root:
    initialize alternating forest: root is outer
    queue = {root}
    while queue not empty:
        u = pop outer vertex
        for v in adj[u]:
            if match[u] == v: continue
            if v is unmatched:
                found augmenting path: flip along path, break
            else:
                w = match[v]                  // v 的匹配点
                if v not in forest:
                    add v (inner) and w (outer) to forest, push w
                else if v is outer and LCA(u, v) exists:
                    contract blossom (u, v)
    if no augmenting path: continue
```

实现细节：

- 需要 `LCA(u,v)` 找两外点的最近公共祖先（在交替树上暴力爬或预处理）；
- 缩花后用 `base[]` 并查集维护每个顶点当前所属的花 / 代表元，路径压缩；
- 记录每个点的前驱 `pre[]` 与匹配 `match[]`，增广时沿花展开并翻转；
- 时间复杂度：经典实现 $O(V^3)$（邻接矩阵）或 $O(VE)$（邻接表）；带花树 + 近似线性优化可到 $O(E\sqrt V)$（Gabow 等），但实现复杂。

**带权一般图匹配**：最大权匹配需要加权 blossom 算法（Edmonds 原论文即包含），实现难度高，工程中常用成熟库（NetworkX `max_weight_matching`、Blossom V、LEMON）；竞赛中若无特殊要求，先考虑问题是否能转成二分图或网络流。

## Related Results and Alternatives

- **Tutte 矩阵**：随机赋值反对称矩阵 $A$（$A_{ij}=x_{ij}$ 对边，$A_{ji}=-x_{ij}$，对角 0），则图有完美匹配当且仅当 $\det(A)$ 作为多项式不恒为 0；随机取值后以高概率由矩阵秩判定（随机化算法），也给出了匹配存在性的代数证明。
- **Gallai–Edmonds 分解**：描述一般图所有最大匹配结构的分解，把图分为因子临界分量、匹配饱和点等，用于分析匹配多面体与算法。
- **网络流建模**：一般图匹配不能直接转二分图最大流（奇环破坏流建模）；但带权匹配可转成一般图的最小权完美匹配 / 指派问题扩展，或整数规划求解。
- **实际应用**：一般图匹配用于「两两配对」类问题（如把物品两两配对使边权和最大、化学反应配对、社交关系配对）、以及 Tutte 矩阵与匹配多面体在组合优化中的理论研究。

## Links

- [graph](/docs/CS/Algorithms/graph/graph.md)
- [Matching](/docs/CS/Algorithms/graph/Matching.md)
- [Network Flow](/docs/CS/Algorithms/graph/Network_Flow.md)
- [Edmonds](/docs/CS/Algorithms/graph/Edmonds.md)

## References

1. Edmonds, J. *Paths, Trees, and Flowers*, Canadian Journal of Mathematics, 1965.
2. [一般图最大匹配（带花树） - OI Wiki](https://oi-wiki.org/graph/graph-matching/general-match/)
3. Lovász, L. & Plummer, M. D. *Matching Theory*.
4. Galil, Z. *Efficient Algorithms for Finding Maximum Matching in Graphs*, ACM Computing Surveys 1986.