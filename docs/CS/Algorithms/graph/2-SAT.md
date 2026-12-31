## Introduction

**2-SAT**（2-CNF Satisfiability）是判定「每个子句至多含两个文字（literal）的合取范式」是否可满足的问题。一般 SAT 是 NP-complete（见 [NP](/docs/CS/Algorithms/NP.md)），但 2-SAT 可以在 $O(n+m)$ 时间内求解——关键在于每个二元子句可以写成两条**蕴含**，整个问题转化为有向图的强连通分量判定。

2-SAT 在工程中对应「成对的二选一约束」：如任务分配（A 做或 B 做）、开关状态、排班冲突、依赖选择等。它也是理解「问题结构决定复杂度」的典型案例：限制子句长度为 2 就把 NP-complete 降到线性可解。

## Reduction to Implication Graph

对每个布尔变量 $x_i$ 建立两个节点：$x_i$（真）与 $\neg x_i$（假）。对子句 $(a \lor b)$，等价于两条蕴含：

$$
\neg a \Rightarrow b, \qquad \neg b \Rightarrow a.
$$

常用子句的转换：

- $(x_i)$（单元子句）：$\neg x_i \Rightarrow x_i$；
- $(\neg x_i \lor x_j)$（$x_i \Rightarrow x_j$）：$x_i \Rightarrow x_j$ 且 $\neg x_j \Rightarrow \neg x_i$；
- $(x_i \oplus x_j)$（异或）：拆成 $(x_i \lor x_j) \land (\neg x_i \lor \neg x_j)$；
- $(x_i = x_j)$（等价）：$(x_i \lor \neg x_j) \land (\neg x_i \lor x_j)$。

构造有向图 $G$，节点数为 $2n$，边数为 $2m$。问题变为：是否存在一组赋值，使每个变量恰有一个文字为真且所有蕴含边的真值关系满足？

## SCC Criterion

**判定定理**：2-SAT 可满足，当且仅当对每个变量 $x_i$，$x_i$ 与 $\neg x_i$ **不在同一个强连通分量（SCC）中**。

- 若 $x_i$ 与 $\neg x_i$ 在同一 SCC，则 $x_i \Rightarrow \neg x_i$ 且 $\neg x_i \Rightarrow x_i$，无论取真取假都会推出矛盾；
- 反之，可按 SCC 的拓扑序反向赋值得到一组可行解（见下）。

用 Tarjan 或 Kosaraju 求 SCC，时间 $O(n+m)$，空间 $O(n+m)$。SCC 细节见 [Tarjan](/docs/CS/Algorithms/graph/Tarjan.md)。

## Constructing an Assignment

Tarjan 算法求出的 SCC 编号满足**逆拓扑序**（先弹出的是拓扑序更靠后的、即没有出边指向未弹部分的分量）。标准赋值方式：

- 令 `comp[x]` 为 $x$ 所在 SCC 的编号；
- 对每个变量，若 `comp[true] > comp[false]` 则取 `true`，否则取 `false`（具体方向取决于 SCC 编号顺序；只要保证取拓扑序更靠后的分量即可）。

也可显式对 SCC 缩点建反图做拓扑排序，按「从后往前」依次把未赋值分量设为 true、其反分量设为 false。Kosaraju 的 SCC 编号顺序与 Tarjan 相反，赋值时需相应调整；实现时应固定一种编号约定并验证。

## Code Sketch (Tarjan)

```java
int[] dfn, low, comp, stack;
boolean[] inStack;
int timer = 0, sccCnt = 0;

void tarjan(int u) {
    dfn[u] = low[u] = ++timer;
    stack[top++] = u; inStack[u] = true;
    for (int v : adj[u]) {
        if (dfn[v] == 0) {
            tarjan(v);
            low[u] = Math.min(low[u], low[v]);
        } else if (inStack[v]) {
            low[u] = Math.min(low[u], dfn[v]);
        }
    }
    if (low[u] == dfn[u]) {
        while (true) {
            int v = stack[--top];
            inStack[v] = false;
            comp[v] = sccCnt;
            if (v == u) break;
        }
        sccCnt++;
    }
}

boolean satisfiable(int n) {
    for (int i = 0; i < n; i++) {
        if (comp[i] == comp[i + n]) return false;   // x_i 与 ¬x_i 同 SCC
    }
    return true;
}
```

> 节点编号约定：`i` 表示 $x_i$，`i + n` 表示 $\neg x_i$。加边时注意 `neg(a) = a + n`（当 `a < n`）或 `a - n`。

## Modeling Examples

- **开关 / 排班**：变量 $x_i$ 表示「第 $i$ 个开关打开 / 第 $i$ 个任务分配给 A」；冲突「$i$ 与 $j$ 不能同时打开」写成 $(\neg x_i \lor \neg x_j)$；「至少一个打开」写成 $(x_i \lor x_j)$。
- **图染色 / 二选一**：每个变量只有两个候选时，冲突对用 2-SAT；三个候选则退化为 3-SAT 或图染色（NP-hard）。
- **依赖关系**：若选择 A 必须选择 B，写 $(A \Rightarrow B)$ 即 $(\neg A \lor B)$；反之不可同时选 A、B 写 $(\neg A \lor \neg B)$。
- **带权 2-SAT / 最小代价**：若每个变量取真 / 假有代价，求最小代价可满足赋值，可用最小割（将 2-SAT 转化为最小割 / 最大闭包）或枚举，不再只是线性 SCC 判定。

## Complexity

- 建图：$O(n+m)$；
- SCC：Tarjan / Kosaraju $O(n+m)$；
- 判定与赋值：$O(n+m)$；
- 空间：$O(n+m)$。

与一般 SAT 的对比：2-SAT 是 **P** 问题（线性时间）；3-SAT 是 NP-complete，即使每个变量出现至多 3 次等受限形式也可能 NP-complete；但若约束结构是 Horn 子句或 2-CNF，则可多项式求解。

## Links

- [graph](/docs/CS/Algorithms/graph/graph.md)
- [Tarjan](/docs/CS/Algorithms/graph/Tarjan.md)
- [NP](/docs/CS/Algorithms/NP.md)
- [Difference Constraints](/docs/CS/Algorithms/graph/Difference_Constraints.md)

## References

1. Aspvall, B., Plass, M. F. & Tarjan, R. E. *A Linear-Time Algorithm for Testing the Truth of Certain Quantified Boolean Formulas*, IPL 1979.
2. [2-SAT - OI Wiki](https://oi-wiki.org/graph/2-sat/)
3. [2-SAT - CP-Algorithms](https://cp-algorithms.com/graph/2SAT.html)