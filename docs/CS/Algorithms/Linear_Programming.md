## Introduction

线性规划（Linear Programming, LP）研究在线性等式 / 不等式约束下极小化或极大化一个线性目标函数的问题。它是「最优化」问题形态里少有的、能在多项式时间内精确求解的大类，也是近似算法、网络流、博弈论等诸多算法的理论基座。

一个 LP 实例由 $m$ 个约束、$n$ 个决策变量组成：

```tex
maximize    cᵀx
subject to  Ax ≤ b,  x ≥ 0
```

其中 $A\in\mathbb{R}^{m\times n}$、$\mathbf{b}\in\mathbb{R}^m$、$\mathbf{c}\in\mathbb{R}^n$。可行域是 $n$ 维空间中的一个（可能为空、可能有界也可能无界）凸多面体；因为目标函数线性，**最优解若存在，必在某个极点（vertex）取到**——这是单纯形法可行性的根本依据。

LP 的三种结局必须分清：**不可行**（可行域为空）、**无界**（目标值可趋于 $\pm\infty$）、**有最优解**。对偶理论会把原问题与对偶问题的状态成对联系起来。

## Modeling

LP 建模分三步：定义**决策变量**（连续、可正可负、非负各有不同处理）、写出**目标函数**（线性）、列出**约束**（线性等式或不等式）。典型建模对象：

- **生产计划**：变量为各产品产量，约束为原材料 / 工时上限，目标为总利润最大。
- **运输与网络流**：变量为边上流量，约束为容量上限与中间节点流量守恒，目标为总费用最小；最大流最小费用流都是 LP。
- **最短路**：以「每条边是否在路径上」或对偶的「顶点势函数」写成的 LP，与 Bellman-Ford 的松弛条件同构。
- **投资组合 / 回归**：L1 / L∞ 范数最小化可写成 LP，如 $L_1$ 回归与 $L_\infty$ 回归。
- **整数规划的松弛**：顶点覆盖、集合覆盖等组合问题的 LP 松弛，是近似算法与分支定界的起点。

建模时最常见的错误不是算错，而是**漏约束、错符号、变量非负假设与题意不符**；写完 LP 后先用小规模实例手工代值验证可行域与目标方向。

## Standard Form and Simplex

任意 LP 都可规约为**标准形式**（全为等式约束、变量非负）：对 $x_j$ 无符号限制时拆成 $x_j^+-x_j^-$；对 $\le$ 约束引入松弛变量，对 $\ge$ 约束引入剩余变量加人工变量（两阶段法或大 M 法）。

单纯形法（Simplex）从多面体一个极点（基可行解）出发，沿使目标改善的边走到相邻极点，直到无改善方向：

- 用 **Bland 规则（总选下标最小的进 / 出基变量）** 可避免循环（cycling），保证有限步终止。
- 最坏时间复杂度是指数级（Klee–Minty 立方体构造），但实践中极快，是商业求解器（CPLEX、Gurobi、GLPK）的主力；LP 属于 P 是由椭球法与内点法保证的，不是由单纯形法最坏界保证的。
- 进基变量选择（Dantzig 最负 reduced cost 规则）决定实际效率；退化（degenerate）情况下可能多次访问同一极点。
- 当无可行解或目标无界时，单纯形表的检验数会出现相应特征（如某非基变量检验数为正但该列无正元素，表示无界），求解器需分别返回状态。

## Duality

每个 LP（原问题 P）都有唯一的**对偶问题（D）**。对标准形式 $\max\{c^\top x : Ax\le b,\ x\ge 0\}$，对偶为：

```tex
minimize    bᵀy
subject to  Aᵀy ≥ c,  y ≥ 0
```

二者系数互译：P 的约束对应 D 的变量，P 的目标系数变成 D 的右端。三条核心结论：

- **弱对偶定理**：任意可行解 $x,y$ 满足 $c^\top x\le y^\top A x\le b^\top y$，因此 P 的最大值 $\le$ D 的最小值。
- **强对偶定理**：若 P 有有界最优解，则 D 也有有界最优解，且二者最优值相等（LP 强对偶恒成立，不像某些整数规划）。若 P 无界则 D 不可行；若 P 不可行则 D 或不可行或无界。
- **互补松弛性（complementary slackness）**：最优解处，若 P 的某约束严格不等（$Ax<b$），则 D 中对应变量 $y_i=0$；若 D 某约束严格不等（$A^\top y>c$），则 P 中对应变量 $x_j=0$。它是构造性证明与算法设计的利器。

对偶变量的经济解释是**影子价格（shadow price）**：$y_i$ 表示第 $i$ 个约束右端增加一个单位时最优目标的边际变化，用于灵敏度分析。一个常被忽视的事实：**最大流最小割定理是线性规划强对偶的特例**——把最大流写成 LP，其对偶正是最小割，见 [Network_Flow](/docs/CS/Algorithms/graph/Network_Flow.md)。

## Interior Point Methods

1979 年 Khachiyan 用椭球法证明 LP $\in$ P；1984 年 Karmarkar 提出**内点法**，在多项式时间 $O(n^{3.5}L)$（$L$ 为输入位数长）内求解，且大规模稀疏问题上常优于单纯形。内点法沿可行域*内部*朝最优面逼近，与单纯形沿边界走形成互补；现代求解器多采用「单纯形 + 内点」双引擎，并在最后用单纯形做基解清理。

内点法、椭球法与单纯形法的对比可概括为：

| 方法 | 路径 | 理论复杂度 | 实践特点 |
| :-- | :-- | :-- | :-- |
| 单纯形 | 沿可行域边界逐个极点移动 | 最坏指数，实践快 | 稠密 / 中等规模、需要基与灵敏度信息 |
| 椭球法 | 用椭球收缩包住可行域 | 多项式 | 理论意义大，数值实现效率低 |
| 内点法 | 从内部沿中心路径逼近最优面 | 多项式 | 大规模稀疏、数值稳定实现要求高 |

## Integer Programming and Relaxation

当变量被限定为整数（ILP / MILP），问题一般变为 NP-hard。常用手法：

- **LP 松弛（relaxation）**：放宽整数约束求 LP 上 / 下界，再分支定界（branch and bound）或割平面（cutting plane）。
- **分支定界**：对一个分数解选 $x_i$ 分支为 $x_i\le \lfloor x_i^*\rfloor$ 与 $x_i\ge \lceil x_i^*\rceil$，用 LP 松弛界剪枝；搜索策略（深度优先 / 最佳优先）影响实际速度。
- **割平面**：加入有效不等式切掉当前分数解但保留所有整数可行解，如 Gomory 割、旅行商问题的子回路消除割。
- **整合到近似算法**：许多 NP-hard 最小化问题的近似方案先解 LP 松弛，再*取整*得到可行解并证明近似比，见 [Approximate](/docs/CS/Algorithms/Approximate.md)。

**积分性（integrality）**：若约束矩阵 $A$ 是全幺模矩阵（total unimodular，任意子方阵行列式为 0 / ±1）且 $b$ 为整数，则 LP 的每个极点都是整数解，可直接用 LP 求解整数问题。网络流、二分图匹配的 LP 都具有这一性质，这正是它们能用组合算法高效求解的深层原因。

**松弛间隙**：记整数最优为 $\mathrm{OPT}$、LP 松弛最优为 $\mathrm{OPT}_{LP}$，最小化问题有 $\mathrm{OPT}_{LP}\le \mathrm{OPT}$，比值 $\mathrm{OPT}/\mathrm{OPT}_{LP}$ 称为整数间隙（integrality gap）。间隙越大，LP 松弛给出的界越弱，单纯靠取整的近似比也越差。

## Practical Notes

- **数值尺度**：约束系数差异过大会导致求解器数值不稳定，建模时尽量做变量缩放与单位统一，避免裸写 $10^{12}$ 与 $10^{-12}$ 混在同一矩阵。
- **Big-M 的代价**：用大 $M$ 约束表达逻辑条件会削弱 LP 松弛，分支定界变慢；能用指示变量或分解模型替代时优先替代。
- **对偶不是形式主义**：若原问题变量很多但约束很少，解对偶往往更快；若需要判断最优性、做灵敏度分析或证明近似比，对偶是主要工具。
- **求解器返回状态**：拿到结果先看状态（optimal / infeasible / unbounded / numerical），再读目标值和变量。

## Links

- [Algorithmic Game Theory](/docs/CS/Algorithms/Algorithmic_Game_Theory.md)
- [Approximate](/docs/CS/Algorithms/Approximate.md)
- [Network Flow](/docs/CS/Algorithms/graph/Network_Flow.md)
- [NP](/docs/CS/Algorithms/NP.md)

## References

1. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 29.
2. Bertsimas, D. & Tsitsiklis, J. N. *Introduction to Linear Optimization*.
3. Vanderbei, R. J. *Linear Programming: Foundations and Extensions*.
4. Schrijver, A. *Theory of Linear and Integer Programming*.