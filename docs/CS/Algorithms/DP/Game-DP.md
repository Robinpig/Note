## Introduction

博弈类动态规划的状态是**局面**，值是「先手是否必胜」（或量化的 SG 值），转移枚举所有合法着法。它与 [Algorithmic Game Theory](/docs/CS/Algorithms/Algorithmic_Game_Theory.md) 中 minimax / α-β 搜索同源：后者面向带收益的双人零和博弈，需要评估函数与剪枝；前者处理**公平组合游戏**（impartial game，双方着法相同、无随机因素），可以完全用 DP 解出。

公平组合游戏一般建模为有向无环图：节点是局面，边是合法移动，无法移动者负。若局面图有环（双方可以循环走子），需要约定循环的处理规则（如重复局面判负），不能简单用 SG 递推。DP 总论见 [DP](/docs/CS/Algorithms/DP/DP.md)。

## Winning States and SG Function

最基础的博弈 DP 只关心「当前局面是先手必胜还是必败」：

$$
\text{win}(x) = \exists\, x \to y \text{ 使得 } \neg \text{win}(y)
$$

边界：无合法着法的局面为必败态。按局面图的逆拓扑序（或记忆化搜索）计算即可；若所有后继都是必胜态，当前就是必败态。

更一般地，定义 **SG 函数（Sprague–Grundy）**：

$$
\mathrm{SG}(x) = \mathrm{mex}\big\{\mathrm{SG}(y): x \to y\big\}
$$

其中 mex（minimum excluded）是不在集合中的最小非负整数；终止状态没有后继，SG 值为 0。由多个独立子游戏叠加而成的局面，其 SG 值为各分量 SG 值的**异或和**，非 0 则先手必胜、为 0 则先手必败（Sprague–Grundy 定理）。Nim 游戏中每堆可任取，$\mathrm{SG}(x)=x$，经典结论「异或和不为 0 先手胜」就是 SG 定理的直接推论。

## Computing SG Values

从 DP 角度看，SG 计算就是「局面 → mex(后继 SG 集合)」的记忆化搜索，每个局面只求一次值，与常规 DP 完全同构：

```java
int sg(int state) {
    if (memo[state] != -1) return memo[state];
    boolean[] seen = new boolean[MAX_SG + 1];
    for (int next : moves(state)) {
        seen[sg(next)] = true;
    }
    int g = 0;
    while (seen[g]) g++;
    return memo[state] = g;
}
```

若局面可以分解为互不影响的多个子游戏，不需要构造全部组合局面：分别求出每个子游戏的 SG 值再异或即可——这正是 Sprague–Grundy 定理把指数级状态空间拆成线性级子问题的威力。

**常见模型**：

- **取石子（Nim 及其变体）**：每次从一堆中取若干个，SG 值往往有闭式（如普通 Nim 的 SG 值等于该堆石子数）。
- **阶梯博弈（Staircase Nim）**：只看奇数级台阶上的石子数做 Nim 异或和。
- **删边 / 分硬币 / 移动棋子**：把每个独立棋子或区域看作子游戏，SG 值异或。
- **DAG 上的路径博弈**：状态是当前顶点，`SG(u)=mex{SG(v)}`，按拓扑逆序计算。

## Misère Play

SG 定理的「局面为 0 必败、非 0 必胜」结论对**正常规则**（无法行动者负）成立。若改成**反常规则**（misère play，无法行动者胜），异或结论一般不再直接适用，只有部分特例（如 Nim 的 misère 版本：所有堆均为 1 时按堆数奇偶判断，否则仍按普通 Nim 异或）可以单独分析。遇到 misère 题时不要直接套 SG 异或，先确认规则并单独推导。

## Links

- [DP](/docs/CS/Algorithms/DP/DP.md)
- [Bitmask-DP](/docs/CS/Algorithms/DP/Bitmask-DP.md)
- [Algorithmic Game Theory](/docs/CS/Algorithms/Algorithmic_Game_Theory.md)
- [Algorithm Analysis](/docs/CS/Algorithms/Algorithms.md?id=algorithm-analysis)

## References

1. [公平组合游戏 - OI Wiki](https://oi-wiki.org/math/game-theory/impartial-game/)
2. Sprague, R. *Über mathematische Kampfspiele*, 1935.
3. Grundy, P. M. *Mathematics and Games*, 1939.