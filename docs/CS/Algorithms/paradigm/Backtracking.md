## Introduction

回溯算法（Backtracking）是一种通过**深度优先搜索决策树**来求解组合问题的系统方法：从初始状态出发，每一步做一个选择，递归进入下一层；当发现当前路径不满足约束或已经到达终点时，撤销本步选择并尝试其它分支。

回溯本质上是**带剪枝的穷举**：它不保证多项式时间，但通过「做选择 → 递归 → 撤销选择」的框架，避免手动写多层嵌套循环，也能在搜索过程中提前淘汰不可能的分支。它常用于排列、组合、子集、棋盘放置、图着色、数独、分割回文串等问题。

## Decision Tree Model

把求解过程画成一棵决策树：

- **节点**：当前的部分解（路径）；
- **分支**：当前步骤可选的所有动作；
- **叶子 / 终止节点**：到达目标长度或无法继续；
- **剪枝**：若某个分支已违反约束，或从当前状态不可能得到更优解，则不再深入。

回溯的三个关键要素：

1. **明确所有选择**：每一步有哪些可选项，如何避免重复（排序后跳过相同值、用 `used` 数组）。
2. **明确终止条件**：递归深度到达 `n`、剩余目标为 0、或不能再选。
3. **撤销选择**：路径、访问标记、累加和在递归返回后恢复原状，保证兄弟分支看到干净状态。

## Template

```python
def backtrack(path, start):
    if 终止条件:
        results.append(path[:])       # 保存当前解的副本
        return
    for 选择 in 可选列表(start):
        if not 合法(选择): continue
        做选择(path, 选择)
        backtrack(path, 下一层参数)
        撤销选择(path, 选择)
```

常见参数传递方式：

- **combination / subset**：传 `start`，每次从 `start` 向后选，保证组合不重复且顺序固定；
- **permutation**：用 `used[]` 标记已选元素；
- **grid / 图**：用 `visited[][]` 标记当前位置；
- **剪枝条件**：排序后若 `candidates[i] > target` 直接 `break`；剩余元素不足时提前返回。

**复杂度**：通常与解空间大小同阶。子集为 $O(2^n)$，排列为 $O(n!)$，组合为 $O(\binom{n}{k}\cdot k)$（每个解长度 $k$）。若只计节点数，递归树节点数就是实际搜索量，剪枝能显著减少常数甚至数量级。

## Classic Problems

### Permutations

给定不含重复元素的数组，返回所有排列：

```python
def permute(nums):
    res, used, path = [], [False] * len(nums), []
    def dfs():
        if len(path) == len(nums):
            res.append(path[:]); return
        for i, x in enumerate(nums):
            if used[i]: continue
            used[i] = True; path.append(x)
            dfs()
            path.pop(); used[i] = False
    dfs()
    return res
```

若数组含重复元素，先排序，并在同一层跳过 `i > 0 and nums[i] == nums[i-1] and not used[i-1]` 的分支，避免重复排列。

### Combinations and Subsets

- **组合总和**：从 `start` 开始选，剩余目标 `target` 递减；元素可重复使用时递归传 `i`，不可重复时传 `i+1`。
- **子集**：每个位置选或不选，或按 `start` 枚举所有 `i` 作为下一个加入的元素；两种写法分别对应二叉决策树和多叉决策树，需注意结果不重复。
- **分割回文串**：在当前位置枚举所有回文后缀，选一个作为下一段；`start` 到达末尾时记录一种分割。

### N-Queens

在 $n \times n$ 棋盘放 $n$ 个皇后，同行、同列、同对角线不能互攻。逐行放置：每行选一个列 `col`，用 `cols`、`diag1`（`row - col`）、`diag2`（`row + col`）三个集合 $O(1)$ 判冲突；放满 $n$ 行即得到一个解。时间为 $O(n!)$ 量级，$n=8$ 时解有 92 个，剪枝后搜索量远小于 $n^n$。

```python
def solveNQueens(n):
    res, cols, d1, d2 = [], set(), set(), set()
    board = [['.'] * n for _ in range(n)]
    def dfs(r):
        if r == n:
            res.append([''.join(row) for row in board]); return
        for c in range(n):
            if c in cols or r - c in d1 or r + c in d2: continue
            cols.add(c); d1.add(r - c); d2.add(r + c); board[r][c] = 'Q'
            dfs(r + 1)
            cols.remove(c); d1.remove(r - c); d2.remove(r + c); board[r][c] = '.'
    dfs(0)
    return res
```

## Pruning Techniques

- **可行性剪枝**：剩余目标小于最小可选值之和，或大于最大可选值之和，直接返回。
- **最优性剪枝**：当前代价已不优于已知最优解，停止搜索。
- **排序去重**：排序后相同元素只在本层第一个位置尝试，避免重复组合。
- **记忆化**：某些状态会被重复到达（如「分割回文串」的起点），可缓存结果；若状态只依赖少量参数，也可转成 [DP](/docs/CS/Algorithms/DP/DP.md)。
- **对称性剪枝**：棋盘、排列问题中利用对称性固定首个选择，减少等价搜索。

## Backtracking vs DFS / DP

- **普通 DFS**：目标是遍历图 / 树的可达节点，通常每个节点访问一次；回溯是决策树上的 DFS，路径可撤销且节点可被不同路径重复到达。
- **回溯 vs DP**：DP 要求最优子结构 + 重叠子问题，适合最优值 / 计数；回溯适合**要求输出全部方案**或状态难以压缩的问题。能转 DP 时优先 DP，因为回溯的指数复杂度难以避免。
- **回溯 vs 分支限界**：分支限界通常用 BFS / 优先队列搜索，维护上下界寻找最优解；回溯更侧重深度优先枚举可行解。

## Links

- [递归](/docs/CS/Algorithms/paradigm/Recursion.md)
- [Enumeration](/docs/CS/Algorithms/paradigm/Enumeration.md)
- [DP](/docs/CS/Algorithms/DP/DP.md)
- [N-Queens](/docs/CS/Algorithms/question/N-Queens.md)
- [复杂度分析](/docs/CS/Algorithms/Algorithms.md?id=algorithm-analysis)

## References

1. [回溯法 - OI Wiki](https://oi-wiki.org/search/backtracking/)
2. [深度优先搜索 - OI Wiki](https://oi-wiki.org/search/dfs/)
3. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 34 (NP-completeness) 的背景。