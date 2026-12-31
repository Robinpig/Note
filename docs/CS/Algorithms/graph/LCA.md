## Introduction

**最近公共祖先**（Lowest Common Ancestor，LCA）：在一棵有根树中，给定两个节点 $u,v$，求同时是 $u$ 与 $v$ 祖先且深度最大的节点（即离它们最近的公共祖先）。LCA 是树上的基础查询，广泛用于路径距离、树上差分、虚树、动态树与网络路由等场景。

设节点深度为 `depth[]`（根深度为 0），则树上两点距离为：

$$
dist(u,v) = depth[u] + depth[v] - 2 \cdot depth[LCA(u,v)].
$$

常见解法包括倍增、欧拉序 + RMQ、Tarjan 离线、树链剖分，各有预处理与查询的权衡。

## Binary Lifting

**倍增法**：预处理每个节点向上跳 $2^j$ 步的祖先 `up[j][u]`，查询时：

1. 先把较深的节点跳到与较深节点同一深度（按二进制拆位向上跳）；
2. 若已相同则返回；
3. 从高位到低位尝试同时跳 $2^j$ 步，若 `up[j][u] != up[j][v]` 就同时跳；
4. 最后 `up[0][u]` 即 LCA。

```java
void dfs(int u, int p) {
    up[0][u] = p;
    for (int j = 1; j < LOG; j++) up[j][u] = up[j - 1][up[j - 1][u]];
    for (int v : tree[u]) if (v != p) {
        depth[v] = depth[u] + 1;
        dfs(v, u);
    }
}

int lca(int u, int v) {
    if (depth[u] < depth[v]) { int t = u; u = v; v = t; }
    int diff = depth[u] - depth[v];
    for (int j = 0; j < LOG; j++) if ((diff >> j & 1) != 0) u = up[j][u];
    if (u == v) return u;
    for (int j = LOG - 1; j >= 0; j--) {
        if (up[j][u] != up[j][v]) { u = up[j][u]; v = up[j][v]; }
    }
    return up[0][u];
}
```

- 预处理：$O(n\log n)$（DFS 同时填表）；
- 单次查询：$O(\log n)$；
- 空间：$O(n\log n)$；`LOG` 取 $\lceil \log_2 n \rceil + 1$（如 $n=10^5$ 取 18）。
- **注意**：根节点的 `up` 指向自己（避免 0 越界），并保证 `up[j][u]` 始终合法；递归 DFS 在链上可能栈溢出，树很大时用迭代或 BFS 预处理。

**应用扩展**：求路径上第 $k$ 个节点、判断祖先关系（`tin/tout` 时间戳 + 倍增）、动态加叶子（在线倍增）。带权路径和可在 DFS 时维护根到节点距离 `distRoot[]`，则路径和 = `distRoot[u]+distRoot[v]-2*distRoot[lca]`。

## Euler Tour + RMQ

对树做 DFS，记录每次访问（包括回溯）的节点序列 `euler[]` 与每个节点首次出现位置 `first[]`。则 $u,v$ 的 LCA 是 `euler[first[u]..first[v]]` 中深度最小的节点。

用稀疏表（Sparse Table）预处理 RMQ：

- 预处理 $O(n\log n)$，单次查询 $O(1)$；
- 需要欧拉序列长度 $2n-1$，空间 $O(n\log n)$；
- 也可用 ±1 RMQ（相邻深度差为 ±1）做到 $O(n)$ 预处理、$O(1)$ 查询（Four Russians / 分块）。

## Tarjan Offline LCA

若所有查询已知，可用 Tarjan 离线算法（并查集）：

1. DFS 遍历树，访问完一个子树后把该子树的节点合并到父节点；
2. 对节点 $u$ 的每个查询 $(u,v)$，若 $v$ 已被访问，则 LCA 为 `find(v)`（当前并查集代表）；
3. 访问序和查询顺序无关，总复杂度 $O(n+q)\alpha(n)$。

适合查询量极大且可离线、或树结构复杂不便倍增的场合；需要额外保存查询邻接表。并查集细节见 [Disjoint_Set](/docs/CS/Algorithms/tree/Disjoint_Set.md)。

## Comparison

| 方法 | 预处理 | 查询 | 空间 | 特点 |
| :-- | :-- | :-- | :-- | :-- |
| 倍增 | $O(n\log n)$ | $O(\log n)$ | $O(n\log n)$ | 最通用、易扩展、可在线 |
| 欧拉序 + RMQ | $O(n\log n)$ | $O(1)$ | $O(n\log n)$ | 查询极快，预处理略重 |
| Tarjan 离线 | $O(n+q)\alpha(n)$ | 离线合并 | $O(n+q)$ | 大规模离线查询最优 |
| 树链剖分 | $O(n)$ | $O(\log n)$ | $O(n)$ | 同时支持路径修改 / 查询 |
| 暴力爬父节点 | 0 | $O(n)$ | $O(n)$ | 仅适合极小规模或教学 |

## Applications

- **树上路径问题**：路径长度、路径和、路径最值（配合线段树 / 树链剖分）。
- **树上差分**：路径 $u-v$ 加值，可转化为 `diff[u]++`, `diff[v]++`, `diff[lca]--`, `diff[parent(lca)]--`，最后自底向上求和。
- **虚树 / 动态规划**：把关键点按 DFS 序排序，用 LCA 建虚树，压缩无关节点。
- **强连通 / 割点 / 桥**：DFS 树中回边指向祖先，LCA 可用于判定与路径统计。
- **网络与文件系统**：目录树的最近公共路径、路由前缀树的公共前缀（LCP 与 LCA 对偶）。

## Links

- [graph](/docs/CS/Algorithms/graph/graph.md)
- [Tree](/docs/CS/Algorithms/tree/tree.md)
- [Disjoint Set](/docs/CS/Algorithms/tree/Disjoint_Set.md)
- [Tarjan](/docs/CS/Algorithms/graph/Tarjan.md)

## References

1. [最近公共祖先 - OI Wiki](https://oi-wiki.org/graph/lca/)
2. [LCA - CP-Algorithms](https://cp-algorithms.com/graph/lca.html)
3. Tarjan, R. E. *Off-line LCA*, 1979.