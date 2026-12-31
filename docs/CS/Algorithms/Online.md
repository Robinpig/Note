## Introduction

在线算法（Online Algorithm）面对**逐步到达**的输入：每到一个请求必须即时决策，且无法预知未来。这与离线算法（已知全部输入）和随机化算法（已知分布）都不同——在线算法工作在最严苛的*对抗*模型下：输入序列可能由知道算法策略的对手构造。

本页是「最优化」问题形态下「在线算法」一支的子册，承接 [Algorithms in Systems](/docs/CS/Algorithms/Algorithms.md) 中缓存与定时器主题（[LRU](/docs/CS/Algorithms/systems/LRU.md)、[The_Five_Minute_Rule](/docs/CS/Algorithms/systems/The_Five_Minute_Rule.md)、[TimingWheel](/docs/CS/Algorithms/systems/TimingWheel.md)），把「系统里的近似最优决策」上升到统一的竞争分析框架。在线算法与 [Randomized](/docs/CS/Algorithms/paradigm/Randomized.md) 的区别在于：随机化只是可能使用的工具之一，确定性在线算法同样可以分析竞争比。

## Competitive Analysis

在线算法的黄金标准是**竞争比（competitive ratio）**。设算法 $\mathcal{A}$ 在输入序列 $\sigma$ 上的代价为 $\mathcal{A}(\sigma)$，最优离线算法为 $\mathrm{OPT}(\sigma)$（已知全部未来），则 $\mathcal{A}$ 是 **$c$-竞争**（$c\ge 1$）若存在常数 $b$ 使：

```tex
∀σ:  A(σ) ≤ c · OPT(σ) + b      （确定性，最小化问题）
```

对最大化问题不等号反向；对随机化算法，左边换成 $\mathbb{E}[A(\sigma)]$，且 $c$ 的定义取决于对手模型：

- **oblivious adversary（无知对手）**：输入序列在算法随机种子之前固定，不知道随机结果；随机化通常能得到比确定性更好的竞争比。
- **adaptive adversary（自适应对手）**：对手可观察算法的随机结果再决定下一步输入；随机化往往失去优势（可被「去随机化」成确定性最坏情况）。

$c$ 越小越好，$c=1$ 即离线最优。竞争分析用「最坏情况对抗」替代分布假设，给出与输入分布无关的可证明界；付出的代价是它可能过于悲观，而且忽略了常数因子与 $b$ 项，实际系统表现可能远好于最坏界。

## Paging and Caching

**Paging（缓存替换）** 是在线算法最经典的模型：内存有 $k$ 个页框，请求序列逐个到达；若请求页不在内存中（缺页），必须淘汰一页，再把请求页装入，目标是缺页次数最少。离线最优是 **Belady 的 OPT 算法**（淘汰未来最久不被访问的页），但需要预知未来。

经典的确定性算法：

- **LRU（最近最少使用）**：淘汰最久未被访问的页。
- **FIFO（先进先出）**：淘汰最早进入内存的页。
- **LFU（最少使用）**：淘汰访问频率最低的页。

**结论（精确口径）**：对任意确定性在线 paging 算法，最坏竞争比恰好是 $k$（缓存槽数），且存在达到 $k$ 的对抗序列；**LRU 与 FIFO 都是 $k$-竞争**（Sleator & Tarjan, 1985），并非 $k/(k-1)$。$k$ 是缓存槽数，不是页面总数；例如缓存为 2 页时最坏竞争比为 2。

为什么确定性下界是 $k$：对手可以在 $k+1$ 个页面间循环，每次请求的恰是当前缓存中唯一不在缓存中的那个页面，使确定性算法的每次请求都缺页；而离线最优持有 $k$ 页，在这 $k+1$ 个页面的循环中每 $k$ 次才需要缺页一次，因此竞争比不可能低于 $k$。LRU 达到 $k$ 的经典证明用「分阶段（phase）」论证：把访问序列划分为若干阶段，每阶段包含 $k$ 个不同页面；LRU 每阶段至多缺页 $k$ 次，标准 charging 论证把 LRU 的每次缺页对应到 OPT 在该阶段或相邻阶段的缺页，从而 LRU 的缺页数不超过 $k\cdot\mathrm{OPT}$。

**随机化 paging**：若对手不知道随机种子（oblivious），随机化可以突破确定性下界 $k$。随机化的 **Marking 算法**把页面划分为标记 / 未标记两类：缺页时淘汰一个未标记页面，若所有页面都已标记则清空所有标记，再重新开始一轮；随机选择未标记页面淘汰，其竞争比为

$$
H_k=1+\frac12+\cdots+\frac1k=O(\log k).
$$

Fiat 等人证明 $H_k$ 是 oblivious adversary 下随机化 paging 的最优下界。这说明「随机化能严格改进在线算法」并非空话，但依赖对手不能看到随机结果这一前提。

**工程对应**：Linux 页回收、CPU cache 替换、Redis 的 LRU / LFU、数据库 Buffer Pool 都采用近似 LRU 或其变体；[LRU](/docs/CS/Algorithms/systems/LRU.md) 给出了哈希表 + 双向链表的 $O(1)$ 实现。

## k-Server Problem

k-server 是 paging 的度量空间推广：$k$ 个服务器在度量空间 $(M,d)$ 中移动，请求序列依次给出一个点，必须让某个服务器移动到请求点，代价是移动距离总和。

- 确定性下界是 $k$：即使只考虑 $k+1$ 个等距点，任意确定性算法都有竞争比至少 $k$。
- 一般度量空间上已知 **$(2k-1)$-竞争**算法（work function algorithm，工作函数算法）。
- **k-server conjecture**：是否存在 $k$-竞争的确定性算法对所有度量空间成立，仍是著名开放问题；在线（直线）、树等特殊度量上已证存在 $k$-competitive 算法。

paging 实际上是 k-server 在「等距度量」上的特例（每个页面是一个点，所有点两两距离为 1）。

## Load Balancing

**列表调度（List Scheduling）**：$m$ 台相同机器，任务按到达顺序逐个分配给当前负载最轻的机器，目标是最小化最大完工时间（makespan）。记总任务负载为 $W$、最优完工时间为 $\mathrm{OPT}$，则列表调度满足：

$$
\mathrm{makespan} \le \left(2-\frac{1}{m}\right)\mathrm{OPT}
$$

直觉是：最后完工的那台机器，其最后一个任务 $p$ 开始前该机器是当时最轻的，因此其开工时间不超过其余机器的平均负载；于是最大负载不超过 $W/m + p$，再结合 $p\le \mathrm{OPT}$ 与 $W\le m\cdot\mathrm{OPT}$ 得界。

若允许离线先排序，用 **LPT（Longest Processing Time first）** 把任务按降序排列后再列表调度，竞争比可改进为：

$$
\frac{4}{3}-\frac{1}{3m}.
$$

这是「一点点额外信息（排序）就能显著改善在线决策」的典型例子，也常用于讲解近似算法与在线算法的交叉。

## Ski Rental

**滑雪租赁（Ski Rental）**：每天滑雪，可以每天租（费用 1），也可以一次买下（费用 $B$，之后免费）；事先不知道会滑多少天，只能逐天决策。

最直接的确定性策略是「先租，到第 $B$ 天若还没结束就买」：总花费最多为 $(B-1)+B=2B-1$，而离线最优花费为 $\min(T,B)$（$T$ 为实际天数），因此竞争比为

$$
\frac{2B-1}{B}=2-\frac{1}{B},
$$

随 $B$ 增大趋近 2；这也是确定性算法的最优竞争比。技巧是：**租的天数上限设成买价的临界值**，超过临界点说明「继续租会超过买价」，此时买断是理性的。

若允许随机化，最优竞争比可以做到 $\frac{e}{e-1}\approx 1.58$（随机选择在第 $i$ 天买的概率分布，使期望花费与离线最优的比值最小），这是随机化在线算法的经典范例。

## Secretary Problem

**秘书问题**是另一个经典在线决策模型：$n$ 个候选人逐个出现，必须在看到候选人时立刻决定是否录用，目标是以最大概率选中最好的那个。

最优停止策略是：先拒绝前 $n/e$ 个候选人（只观察不录用），之后遇到第一个比之前所有人都好的候选人就录用。当 $n\to\infty$ 时，选中最优者的概率为 $1/e\approx 0.368$，且这是所有策略的最优上界。

它不同于竞争比框架：衡量的是**成功概率**而非代价比值，但同样体现了「必须在线决策」带来的信息约束。

## Adversarial vs Stochastic

纯对抗模型有时过于悲观：现实请求通常不按最坏情况构造。因此还有几种补充分析视角：

- **随机化竞争分析**：在 oblivious adversary 下分析期望竞争比，如 paging 的 $H_k$ 算法。
- **平均 / 平滑分析（Smoothed Analysis）**：假设输入带有少量随机扰动，解释为什么某些在线算法在实际数据上远好于理论最坏界。
- **资源增配（Resource Augmentation）**：比较在线算法与离线最优在新旧资源不同（如多给常数倍缓存 / 机器）时的表现，允许在线算法用略多资源换取更好保证。
- **学习增强在线算法（Learning-Augmented Online Algorithms）**：让算法接收机器学习预测，在预测准确时接近离线最优、预测糟糕时仍保持竞争比，是近年 Online 与 ML 交叉的方向。

这与 [Randomized](/docs/CS/Algorithms/paradigm/Randomized.md) 的视角互补：随机化研究「算法内部的随机性如何换效率」，在线算法研究「信息缺失如何改变最优决策质量」。

## Links

- [Algorithms](/docs/CS/Algorithms/Algorithms.md)
- [LRU](/docs/CS/Algorithms/systems/LRU.md)
- [Randomized](/docs/CS/Algorithms/paradigm/Randomized.md)
- [Approximate](/docs/CS/Algorithms/Approximate.md)
- [Greedy](/docs/CS/Algorithms/paradigm/Greedy.md)

## References

1. Borodin, A. & El-Yaniv, R. *Online Computation and Competitive Analysis*.
2. Sleator, D. D. & Tarjan, R. E. *Amortized Efficiency of List Update and Paging Rules*, CACM 1985.
3. Fiat, A. et al. *Competitive Paging Algorithms*, Journal of Algorithms, 1991.
4. Albers, S. *Online Algorithms: A Survey*, MFCS 2003.
5. [Online Algorithms - Wikipedia](https://en.wikipedia.org/wiki/Online_algorithm)