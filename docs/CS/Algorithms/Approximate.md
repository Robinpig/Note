## Introduction

许多最优化问题（如 TSP、顶点覆盖、集合覆盖、背包、最大独立集）是 NP-hard，在 P $\neq$ NP 假设下不存在多项式时间的精确算法。当精确解不可得，退而求其次追求**近似算法（approximation algorithm）**：在多项式时间内给出一个有*可证明质量保证*的解，而不是盲目启发式。

本页是「最优化」问题形态下「近似」这一支的枢纽；它与 [Greedy](/docs/CS/Algorithms/paradigm/Greedy.md)、[DP](/docs/CS/Algorithms/DP/DP.md)、[Linear_Programming](/docs/CS/Algorithms/Linear_Programming.md) 关系密切——大量近似方案来自贪心、DP 或 LP 取整。遇到 NP-hard 问题时如何在这些路线之间选择，见 [Beyond Exact Algorithms](/docs/CS/Algorithms/Algorithms.md?id=beyond-exact-algorithms)。

## Approximation Ratio

对最小化问题，算法 $\mathcal{A}$ 是 **$\alpha$-近似**（$\alpha\ge 1$）若对所有实例 $\sigma$ 有：

```tex
ALG(σ) ≤ α · OPT(σ)
```

最大化问题则要求 $\mathrm{ALG}(\sigma)\ge \alpha\cdot\mathrm{OPT}(\sigma)$（$0<\alpha\le 1$）。$\alpha$ 叫**近似比（approximation ratio）**，衡量最坏情况下与最优解的最大差距；$\alpha=1$ 即精确算法。

三种等价的常见写法要能互相转换：

- **乘法界**：$\mathrm{ALG}\le \alpha\mathrm{OPT}$（最小化）或 $\mathrm{ALG}\ge \alpha\mathrm{OPT}$（最大化）。
- **相对误差**：$\frac{\mathrm{ALG}-\mathrm{OPT}}{\mathrm{OPT}}\le \varepsilon$（最小化）等价于 $(1+\varepsilon)$-近似。
- **加法界**：$\mathrm{ALG}\le \mathrm{OPT}+c$，适用于目标值可能为 0 或需要绝对误差控制的场景。

## PTAS and FPTAS

- **PTAS（Polynomial-Time Approximation Scheme）**：对每个固定 $\varepsilon>0$，存在 $(1+\varepsilon)$-近似算法，其时间对 $n$ 是多项式，但 $\varepsilon$ 出现在指数位（如 $O(n^{1/\varepsilon})$），因此 $\varepsilon$ 越小时多项式次数越大。
- **FPTAS（Fully Polynomial-Time Approximation Scheme）**：时间同时是 $n$ 与 $1/\varepsilon$ 的多项式，如 $O(n^2/\varepsilon)$。这是近似里最强的保证之一；若问题存在 FPTAS，则它通常是弱 NP-hard（伪多项式可解）的。
- **APX / APX-hard**：存在常数近似算法的问题类；若某问题是 APX-hard，则在 P $\neq$ NP 下不存在 PTAS。
- **不可近似性**：部分问题连常数近似都不存在（除非 P = NP），需要借助 PCP 定理与 gap 归约证明。

## Classic Examples

| 问题 | 近似比 | 思路 |
| :-- | :-- | :-- |
| 顶点覆盖（Vertex Cover） | $2$ | 贪心取一条未覆盖边，把两端都加入覆盖；所得解不超过最大匹配的 2 倍，故 $\le 2\mathrm{OPT}$ |
| 集合覆盖（Set Cover） | $H_n\le \ln n+1$ | 每轮选「覆盖最多未覆盖元素」的集合；用 LP 对偶 / 计数可证 $H_n$ 近似比 |
| 度量 TSP（Metric TSP） | $2$（双树法）；$3/2$（Christofides） | 求 MST → 前序遍历翻倍 → shortcut；Christofides 用最小权完美匹配把奇点配对后再欧拉回路 |
| 背包（Knapsack） | $1+\varepsilon$（FPTAS） | 对价值做缩放（或舍入）后用伪多项式 DP；缩放误差控制在 $\varepsilon$ 内 |
| 最大割（Max Cut） | $1/2$（随机 / 贪心） | 随机给顶点二染色，期望每条边有一半概率被割；条件期望去随机化得到确定性 $1/2$ |
| 最大可满足性（MAX-SAT） | $3/4$（MAX-3SAT） | 随机赋值期望每条子句满足 $(1-2^{-k})$ 比例；结合 LP 舍入可进一步改进 |

以**顶点覆盖**为例：贪心每次取一条尚未被覆盖的边 $(u,v)$，把 $u,v$ 都加入覆盖并删除所有与它们关联的边。设算法选了 $k$ 条边（即 $2k$ 个顶点），这 $k$ 条边两两不共端点，构成一个匹配，因此 $\mathrm{OPT}\ge k$，算法解大小为 $2k\le 2\mathrm{OPT}$。该证明也说明「取最大匹配的两端」就是 2-近似。

以**背包 FPTAS**为例：设 $P_{\max}=\max_i v_i$，取缩放因子 $K=\varepsilon P_{\max}/n$，令 $v'_i=\lfloor v_i/K\rfloor$，用 $v'_i$ 做价值维度的 DP（或按重量做 DP）。缩放造成的总损失至多 $nK=\varepsilon P_{\max}\le \varepsilon\mathrm{OPT}$，从而 $(1+\varepsilon)$-近似；由于缩放后的总价值上界为 $O(n^2/\varepsilon)$，DP 表规模受控。

## LP Relaxation and Rounding

线性规划松弛是设计近似算法最系统的工具之一：

1. 把整数规划中的整数约束去掉，得到 LP 松弛，其最优值给出 $\mathrm{OPT}$ 的界；
2. 对 LP 最优解做**取整（rounding）** 得到整数可行解；
3. 证明取整解与 LP 界的比值即近似比。

例子：

- **顶点覆盖的 LP 松弛**：$\min\sum x_v$，约束 $x_u+x_v\ge 1$、$0\le x_v\le 1$。对分数解取阈值 $x_v\ge 1/2$ 得到覆盖，大小不超过 $2\sum x_v^*$，给出 2-近似；该 LP 的积分间隙为 2，说明单靠这个松弛无法做到优于 2。
- **集合覆盖的随机舍入**：以概率 $x_S^*$ 选择集合，重复或条件化处理未覆盖元素，可达到 $O(\log n)$；与贪心的 $H_n$ 界同阶。
- **原始-对偶（primal-dual）**：同时构造原问题可行解与对偶可行解，用互补松弛条件推导近似比，常能导出比直接取整更简洁的算法（如集合覆盖、设施选址）。

## Hardness of Approximation

近似也存在下界：不同问题能阻止到什么程度，取决于复杂性假设。

- **常数无法改进**：PCP 定理表明，存在常数 $\varepsilon>0$ 使 MAX-3SAT 在满足度 $(1-\varepsilon)$ 与 1 之间 Gap 判定仍 NP-hard，因此不存在 PTAS（除非 P = NP）。
- **对数下界**：集合覆盖在 P $\neq$ NP 下不能近似到 $(1-o(1))\ln n$；这与贪心的 $H_n$ 近似匹配（差一个低阶项）。
- **任意多项式下界**：最大团在 P $\neq$ NP 下不能近似到 $n^{1-\varepsilon}$；一般图 TSP 甚至无法用任何多项式时间近似到任意倍（因为可判定哈密顿回路）。
- **条件性下界**：Unique Games Conjecture（UGC）可推出顶点覆盖 $(2-\varepsilon)$-hard、许多 CSP 的最优近似比等；这些结论依赖 UGC 尚未被证明。

「NP-hard」只说明精确解难，不说明近似难；**近似难度**与**精确难度**是两个独立维度，设计算法前先查该问题已知的最佳近似比与下界。

## Practical Notes

- **保证 vs 启发式**：近似算法给出最坏情况证明；启发式（贪心、局部搜索、模拟退火）平均效果可能更好但没有保证。工程上常把两者结合：先用近似算法给出可行解与界，再用局部搜索改进。
- **常数与规模**：近似比相同不等于实现性能相同；大规模实例上线性或近线性算法往往优于理论最优但常数巨大的方案。
- **随机化算法**：随机取整 / 随机采样得到的期望保证，可通过独立重复取最好解或有条件期望去随机化；报告结果时同时说明成功概率或期望近似比。
- **输入假设**：度量 TSP 的 3/2 保证依赖三角不等式，一般图 TSP 不可近似；套用算法前先核对输入是否满足假设。

## Links

- [Randomized](/docs/CS/Algorithms/paradigm/Randomized.md)
- [Linear Programming](/docs/CS/Algorithms/Linear_Programming.md)
- [Online](/docs/CS/Algorithms/Online.md)
- [NP](/docs/CS/Algorithms/NP.md)

## References

1. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 35.
2. Williamson, D. P. & Shmoys, D. B. *The Design of Approximation Algorithms*.
3. Vazirani, V. V. *Approximation Algorithms*.
4. Papadimitriou, C. H. & Steiglitz, K. *Combinatorial Optimization: Algorithms and Complexity*.
5. Arora, S. & Barak, B. *Computational Complexity: A Modern Approach*, Ch. 22.