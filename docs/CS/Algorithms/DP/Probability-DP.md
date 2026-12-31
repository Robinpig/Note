## Introduction

概率 DP 的状态值是**期望**（或概率），转移是概率加权求和，常见于「随机过程走到某状态的期望步数 / 概率」。它与最值型 DP 的差别只在状态值的代数：把 $\max/\min$ 换成加权和，边界条件换成终止状态的值。

概率 DP 有两种常见方向：**正推**（从初始状态出发，把概率 / 期望贡献推向后继）与**逆推**（设 $E[s]$ 为从状态 $s$ 到终止的期望剩余代价，从终止状态倒推）。当转移图有环时，逆推会得到线性方程组，需要使用代入消元或高斯消元求解。DP 总论见 [DP](/docs/CS/Algorithms/DP/DP.md)。

## Expected Value DP

例：抛一枚均匀硬币，直到出现连续两个正面为止，求期望抛掷次数。设 $E_s$ 为「当前已连续 $s$ 个正面」时的期望剩余次数（$s=0,1,2$，$s=2$ 即已达成）：

$$
E_2 = 0,\qquad
E_1 = 1 + \tfrac{1}{2}E_0 + \tfrac{1}{2}\cdot 0,\qquad
E_0 = 1 + \tfrac{1}{2}E_0 + \tfrac{1}{2}E_1
$$

解得 $E_1=1+\tfrac{1}{2}E_0$，代入得 $E_0=6$，即平均需要 6 次。

注意 $E_0$ 的方程两边都含 $E_0$：从状态 0 抛一次若反面仍回到状态 0，这是**自环转移**。解方程时把含未知数的项移到一边：

$$
E_0 = 1 + \tfrac{1}{2}E_0 + \tfrac{1}{2}E_1
\;\Longrightarrow\;
\tfrac{1}{2}E_0 = 1 + \tfrac{1}{2}E_1.
$$

更一般地，若从状态 $s$ 以概率 $p$ 留在原状态、其余转移代价已知，则 $E_s = \frac{1 + \sum_{t\ne s} p_{s,t}E_t}{1-p}$，前提是 $p<1$ 且最终能吸收。

## Techniques and Pitfalls

- **期望的线性性**：$E[X+Y]=E[X]+E[Y]$ 恒成立，不要求事件独立，可把复杂随机变量拆成多个示性函数之和分别求期望。很多题用线性性可以把「求所有元素贡献之和」拆成独立子问题，避免记录全局状态。
- **设「还差多少」而非「已经多少」**：把终止条件放到边界上，转移自然无环；若状态图有环，需解线性方程组（按拓扑序或高斯消元），且要求转移概率严格小于 1 以保证唯一解。
- **概率与方案数的混淆**：计数 DP 求「有多少条路」，概率 DP 求「按概率加权后的期望值」，二者转移相似但语义不同。
- **正推 vs 逆推的选择**：正推适合求「到达每个状态的概率」或「已经走了多少」；逆推适合求「从某状态到结束的期望剩余步数」，两者不要混在同一个状态定义里。
- **无穷期望**：若存在概率大于 0 的永不终止循环，期望可能发散；建模时要检查吸收概率是否为 1。

## Example Patterns

- **随机游走期望步数**：在图上每次等概率走向邻居，求从 $s$ 到 $t$ 的期望步数；设 $E_u = 1 + \frac{1}{\deg(u)}\sum_{v\sim u}E_v$，解线性方程组（通常把 $t$ 设边界 $E_t=0$）。
- **概率型选最优**：如抽卡 / 收集问题，状态记录已拥有的种类集合或已连续成功次数；转移为概率加权和，常与状态压缩结合。
- **条件概率与贝叶斯**：若状态转移依赖未知参数，先求联合概率再归一化；注意分母不能为 0。
- **期望的最值混合**：如决策类 MDP，转移写成「$\max$ 动作 + 概率加权后继」，此时是概率 DP 与最优化 DP 的结合，不再只是线性方程。

## Links

- [DP](/docs/CS/Algorithms/DP/DP.md)
- [Game-DP](/docs/CS/Algorithms/DP/Game-DP.md)
- [Linear-DP](/docs/CS/Algorithms/DP/Linear-DP.md)
- [Randomized](/docs/CS/Algorithms/paradigm/Randomized.md)

## References

1. [概率 DP - OI Wiki](https://oi-wiki.org/dp/probability/)
2. [Introduction to Dynamic Programming - CP-Algorithms](https://cp-algorithms.com/dynamic_programming/intro-to-dp.html)
3. Ross, S. M. *Introduction to Probability Models*.