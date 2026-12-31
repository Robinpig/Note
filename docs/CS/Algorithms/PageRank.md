## Introduction

PageRank 是 Google 早期用来衡量网页重要性的图算法（Page & Brin, 1998）。核心思想是：**一个网页的权重不只取决于有多少网页链接到它，还取决于这些来源网页自身有多重要**——被重要页面链接的页面也更重要。它把整个 Web 抽象为一张有向图（页面是节点、超链接是边），在图上定义一个随机游走模型并迭代求出每个节点的稳定概率。

PageRank 属于图上随机游走 / 线性代数计算的代表，与最短路径、最小生成树等组合型图算法思路不同；它的数学结构（马尔可夫链平稳分布）在社交网络中心性、推荐、图嵌入中反复出现。

## Random Surfer Model

设想一个「随机冲浪者」：

- 以概率 $d$（damping factor，通常 $d=0.85$）从当前页面沿出链均匀随机地跳到某个页面；
- 以概率 $1-d=0.15$ 随机跳到任意页面（不沿链接，模拟用户输入新网址或重置）。

设 $PR(p_i)$ 为页面 $i$ 的 PageRank，$M(i)$ 为所有链接到 $i$ 的页面集合，$L(j)$ 为页面 $j$ 的出链数，$N$ 为总页面数，则：

$$
PR(p_i) = \frac{1-d}{N} + d \sum_{j \in M(i)} \frac{PR(p_j)}{L(j)}.
$$

含义：$i$ 的得分 = 随机跳转贡献的基础分 + 所有链入页面把自己的权重**按出链数均分**后传给 $i$ 的部分。一个页面出链越多，每条链分到的权重越少。

写成矩阵形式：令 $A$ 为按出度归一化的邻接矩阵（列随机，$A_{ij}=1/L(j)$ 若 $j \to i$），$R$ 为 PageRank 向量：

$$
R = \frac{1-d}{N}\mathbf{1} + d A^{\top} R.
$$

这是马尔可夫链的平稳分布方程，$R$ 即该随机过程的平稳分布（随机冲浪者长期停留在各页面的概率）。

## Why Damping

纯沿链接走（$d=1$）会有两个问题：

- **出度为 0 的页面（sink / dangling node）** 会吞掉所有权重，随机游走卡死，转移矩阵不满足列和为 1；
- 页面可能形成封闭子图（入度为 0 的强连通分量之外无法到达），分布可能不唯一或无法收敛。

加入随机跳转项（$1-d$）后，转移矩阵每个位置都为正、不可约且非周期，由 Perron–Frobenius 定理保证平稳分布**唯一存在**且与初值无关。

**Dangling node 处理**：常见两种等价做法：

1. 把出度为 0 节点的权重均匀分摊给所有 $N$ 个页面（修改转移矩阵）；
2. 在幂迭代中把 dangling 节点的 PR 总和 $S$ 单独统计，每个节点新值额外加 $d \cdot S / N$。

工程上常用第二种，无需显式构建完整矩阵。

## Computation

直接解线性方程或求主特征向量代价高；实践用**幂迭代（power iteration）**：

```text
初始化每个页面 PR = 1/N
重复:
    对每个页面 i，用上一轮的 PR 按公式计算新值
    处理 dangling 节点贡献（均分给所有页面）
    归一化（使总和为 1）
直到所有页面变化量之和 < ε 收敛
```

- 每次迭代 $O(E)$（$E$ 为边数），通常几十轮即可收敛，可用 [MapReduce](/docs/CS/Distributed/MapReduce.md) / 分布式矩阵计算处理数十亿页面。
- 收敛速度与 $d$ 有关：$d$ 越接近 1 收敛越慢；$d=0.85$ 在典型 Web 图上约 50~100 轮达到高精度。
- 实现可采用稀疏矩阵 CSR 存储，边遍历顺序影响缓存局部性；大规模图可用分块 / 异步迭代（异步更新可加速但需分析收敛性）。
- 除幂迭代外，还有 Arnoldi / Lanczos 等 Krylov 方法加速大型稀疏特征问题，但 PageRank 场景因实现简单仍以幂迭代为主。

## Applications and Variants

- **搜索引擎排序**：作为众多信号之一，已非唯一依据；Topic-Specific PageRank、TrustRank 用于抑制链接农场与垃圾页面。
- **社交网络影响力、论文引用网络、推荐系统中的节点重要性**：被重要节点关注/引用者获得更高权重。
- **Personalized PageRank（PPR）**：随机跳转向量不为均匀分布，而是偏向某个用户 / 种子集合；用于个性化推荐、图上的局部社区发现与相似度计算。
- **TrustRank**：从可信种子页面出发做随机游走，按离种子距离衰减，用于反作弊与网页可信度评估。
- **HITS**：hub / authority 双分数，与 PageRank 同属链接分析算法，但 HITS 依赖主题子图，PageRank 全局定义更稳定。
- **图嵌入 / 标签传播**：随机游走概率、重启随机游走（RWR）与 PPR 本质相同，是 DeepWalk / Node2Vec 等方法的动机来源。

## Links

- [graph](/docs/CS/Algorithms/graph/graph.md)
- [复杂度分析](/docs/CS/Algorithms/Algorithms.md?id=algorithm-analysis)
- [Randomized](/docs/CS/Algorithms/paradigm/Randomized.md)
- [Linear Programming](/docs/CS/Algorithms/Linear_Programming.md)

## References

1. [The PageRank Citation Ranking: Bringing Order to the Web](http://ilpubs.stanford.edu:8090/422/)
2. Page, L. et al. *The PageRank Citation Ranking: Bringing Order to the Web*, Stanford Technical Report, 1998.
3. Langville, A. N. & Meyer, C. D. *Google's PageRank and Beyond: The Science of Search Engine Rankings*.
4. Haveliwala, T. H. *Topic-Sensitive PageRank*, WWW 2002.