## Introduction

**并行算法**（parallel algorithms）研究在多个处理器 / 执行单元上同时完成计算时，如何设计算法使**总工作量**（work）与**关键路径长度 / 跨度**（span / depth）同时可控。评价并行算法不能只看总时间：在 $P$ 个处理器上，时间下界是 $\max(W/P, S)$，其中 $W$ 为总工作量、$S$ 为关键路径长度；当 $W/P$ 大于 $S$ 时是**工作量受限**，反之是**跨度受限**。并行算法追求的是 $W = O(T_{\text{串行}})$ 且 $S$ 尽可能小（如 polylog）。

并行算法还受**通信、同步、缓存一致性**与 **I/O 模型**影响：理论上的 PRAM 模型忽略了这些成本，实际系统（多核 CPU、GPU、分布式 MapReduce）需要结合内存层次与网络模型分析。

## PRAM Model

**PRAM（Parallel Random Access Machine）** 是最常用的理论并行模型：$P$ 个处理器共享一块全局内存，每个时间步可并行读写，允许的冲突分辨率决定变体：

- **EREW**（Exclusive Read Exclusive Write）：同一地址不能同时被多个处理器读写；
- **CREW**（Concurrent Read Exclusive Write）：允许多个处理器同时读同一地址，写互斥；
- **CRCW**（Concurrent Read Concurrent Write）：允许多个处理器同时写同一地址，按子类型（Common / Arbitrary / Priority / Combining）决定谁写成功；CRCW 最强。

PRAM 计算代价用「工作量 $W$（所有处理器步数之和）」与「时间 $T$（最大处理器步数）」衡量；模拟时 $P$ 个处理器上时间约 $O(W/P + T)$。EREW PRAM 上的并行前缀和、排序、图连通分量等都有经典算法；但 PRAM 忽略通信与缓存，实际实现需要映射到机器模型。

## Work-Span and Brent's Theorem

把一个并行算法看成一棵计算 DAG：$W$ 是节点总数（总工作量），$S$ 是 DAG 的关键路径长度（span）。**Brent 定理**：若算法有 $W$ 工作量与 $S$ 跨度，则可在 $P$ 个处理器上以

$$
O\!\left(\frac{W}{P} + S\right)
$$

时间执行（贪心调度：每一步调度就绪任务）。因此：

- 当 $P \le W/S$ 时，时间约 $W/P$（工作量受限，线性加速）；
- 当 $P > W/S$ 时，时间约 $S$（跨度受限，再加处理器也没用）。

设计并行算法的目标通常是「$W$ 与最优串行算法同阶，且 $S$ 为 polylog」，即 **work-efficient**（工作量高效）。

## Parallel Prefix Sum (Scan)

**前缀和**是最基础的并行原语：给定 $a_0,\dots,a_{n-1}$，计算 $y_i = \sum_{j \le i} a_j$。串行 $O(n)$ 工作、$O(n)$ 跨度；并行 **Blelloch 扫描**在假设 $n$ 为 2 的幂时用二叉树两趟：

1. **上扫（up-sweep / reduce）**：成对求和，把每个节点变成其子树和，工作量 $O(n)$，跨度 $O(\log n)$；
2. **下扫（down-sweep）**：把前缀信息从根向下传递，左孩子保持原值，右孩子加上左兄弟的和；同样 $O(n)$ 工作、$O(\log n)$ 跨度；
3. 最终每个位置得到前缀和。

总工作 $O(n)$、跨度 $O(\log n)$，达到 work-efficient。GPU 的 CUB / Thrust 扫描、分布式框架的 prefix scan、并行基数排序都以此为基础。**注意**：未加优化的朴素「反复加前一项」是 $O(n\log n)$ 工作或 $O(n\log n)$ 跨度，不是工作量高效。

```text
up-sweep:
  for d = 0 .. log n - 1:
    parallel for i = 0 .. n/2^(d+1)-1:
      x[2^(d+1)(i+1)-1] += x[2^(d+1)(i+1)-1 - 2^d]
down-sweep:
  x[n-1] = 0
  for d = log n - 2 .. 0:
    parallel for i = 0 .. n/2^(d+1)-1:
      t = x[2^(d+1)(i+1)-1 - 2^d]
      x[2^(d+1)(i+1)-1 - 2^d] = x[2^(d+1)(i+1)-1]
      x[2^(d+1)(i+1)-1] += t
```

（以上为原地版本；若允许额外数组，下扫更易写成显式树形版本。）

## Parallel Sorting and Searching

- **并行归并排序**：分治排序两半后并行归并；若用并行归并（如二分划分 / 合并路径），总工作量 $O(n\log n)$、跨度 $O(\log^2 n)$；并行归并排序的跨度可降到 $O(\log n)$（Cole 的并行归并排序，但常数大）。
- **并行基数排序**：每一轮计数 / 前缀和 + scatter，可并行化；适合 GPU 与大规模数据。
- **并行二分查找**：多个查询独立并行，$O(\log n)$ 时间但总工作量 $O(q\log n)$；批量查询可用并行多路搜索树。
- **Bitonic 排序**：比较网络可并行，工作量 $O(n\log^2 n)$、跨度 $O(\log^2 n)$，适合硬件 / GPU 固定网络实现。
- **采样排序**：随机采样切分桶后并行排序，期望工作量接近 $O(n\log n)$。

## Parallel Graph Algorithms

- **并行 BFS**：每层用 frontier 集合，所有 frontier 节点并行扫描邻接表并标记未访问邻居；工作量 $O(V+E)$，跨度 $O(\text{直径})$（稀疏图常用 frontier 压缩 / 去重）。
- **并行最短路 / 最小生成树**：Dijkstra 的堆操作难以并行，可用 Bellman–Ford 式并行松弛（$O(VE)$ 工作在宽松模型）或 Borůvka 算法并行选最小边合并分量（$O(E\log V)$ 工作量、$O(\log V)$ 轮），后者是并行 MST 的经典方案。
- **连通分量 / 并查集**：并行并查集用 CAS 无锁更新 + 指针跳跃（path halving）可做到近似线性工作量，或使用 Shiloach–Vishkin 算法。
- **PageRank / 图迭代**：天然数据并行，每轮对所有边并行累加，是分布式图计算（Pregel / GraphX）的典型模式，见 [PageRank](/docs/CS/Algorithms/PageRank.md)。

## Parallel Models in Practice

| 模型 | 描述 | 典型系统 | 关注点 |
| :-- | :-- | :-- | :-- |
| PRAM | 共享内存、同步步 | 理论分析 | 工作量 / 跨度、冲突 |
| 共享内存多核 | 线程 + 锁 / 原子操作 | OpenMP、Java ForkJoin | 缓存一致性、伪共享、负载均衡 |
| GPU / SIMT | 大量线程、SIMT 执行 | CUDA、OpenCL | 合并访问、分支发散、占用率 |
| MapReduce / BSP | 批量同步、键值 shuffle | Hadoop、Spark | 网络 I/O、数据倾斜、同步轮次 |
| 外部存储 / 缓存模型 | 以 cache line / 磁盘页为代价单位 | 数据库、ML 训练 | I/O 复杂度、cache-oblivious 算法 |

**Cache 复杂度 / cache-oblivious**：在外部存储模型（Aggarwal–Vitter）中，算法代价按缓存未命中次数（I/O）计，理想为 $O(n/B \cdot \log_{M/B}(n/B))$；cache-oblivious 算法（如递归分块矩阵乘、van Emde Boas 布局）不依赖 $M,B$ 参数也能达到最优 I/O。工程上对应循环分块（loop tiling）、数组布局 SoA、避免跨步访问等优化。

## Pitfalls

- **只按处理器数除串行时间**：忽略跨度、同步与串行部分（Amdahl 定律）；实际加速受串行比例与负载不均限制。
- **过度并行**：任务粒度过小导致调度 / 原子操作 / 缓存一致性成本超过计算收益；需粗化任务、使用本地归约。
- **数据竞争与内存序**：无锁算法需正确使用 acquire/release 或内存屏障，避免伪共享（false sharing）。
- **确定性**：并行浮点归约顺序不同会导致结果不可复现；需固定归约树或使用确定性算法。
- **GPU 分支发散**：同一 warp 内分支不同会串行执行两条路径；数据结构与算法需按 SIMT 特点设计。

## Links

- [Algorithms](/docs/CS/Algorithms/Algorithms.md)
- [Divide and Conquer](/docs/CS/Algorithms/paradigm/Divide-and-Conquer.md)
- [Amortized Analysis](/docs/CS/Algorithms/paradigm/Amortized.md)
- [PageRank](/docs/CS/Algorithms/PageRank.md)
- [GPU_Algorithms](/docs/CS/Algorithms/parallel/GPU_Algorithms.md)
- [MapReduce](/docs/CS/Distributed/MapReduce.md)

## References

1. JaJa, J. *An Introduction to Parallel Algorithms*.
2. Blelloch, G. E. *Prefix Sums and Their Applications*, 1990.
3. Brent, R. P. *The Parallel Evaluation of General Arithmetic Expressions*, 1974.
4. Aggarwal, A. & Vitter, J. S. *The Input/Output Complexity of Sorting and Related Problems*, 1988.
5. [Parallel Algorithms - CMU 15-210 course notes](https://www.cs.cmu.edu/~15210/)