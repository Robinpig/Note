## Introduction

**半平面交**（Half-Plane Intersection，HPI）是计算几何中的一类基础问题：给定若干个半平面，求它们的交集。半平面由一条有向直线及其左侧（或右侧）区域定义，可以写成线性约束：

$$
ax + by + c \ge 0 \quad (\text{或 } \le 0).
$$

半平面交的结果是一个凸多边形（也可能为空、无界或退化为点 / 线段）。它是线性规划（二维）、凸多边形求交、可行域可视化、机器学习中线性约束区域等问题的几何基础。二维线性规划与半平面交的随机增量算法可做到期望 $O(n)$，排序后的双端队列算法为 $O(n\log n)$。

向量、叉积与直线表示见 [Computational_Geometry](/docs/CS/Algorithms/Computational_Geometry.md)。

## Representation

用有向直线 $P \to Q$ 表示半平面：保留直线**左侧**区域，即点 $X$ 满足

$$
\operatorname{cross}(Q-P,\ X-P) \ge 0.
$$

$ax+by+c \ge 0$ 可转成方向向量 $(-b, a)$ 的直线，或直接用两点式构造。为了处理平行 / 重合边界与无界情况，工程实现通常：

- 在足够大的包围盒（如 $[-M, M]^2$）上先加入四条边界半平面，把无界区域截成有界多边形；
- 或加入一个「无穷远」框架，并在输出时处理无界。

## Sorted Deque Algorithm

核心思想：把半平面按边方向角排序，依次加入，维护一个**双端队列**存放当前交集多边形的边；新加入半平面时，从队尾 / 队首删除不再满足约束的旧边，最后收尾闭合。

**步骤**：

1. 把每个半平面转成有向直线，按方向角（`atan2` 或象限 + 叉积极角排序）从小到大排序；
2. 方向相同的平行半平面只保留约束更紧的那条（同向直线中更靠左的那条）；
3. 用双端队列 `dq` 存半平面，同时维护相邻半平面的交点；
4. 依次加入半平面 $h$：
   - 当 `dq` 尾部两条半平面的交点在 $h$ 的右侧（不满足 $h$）时，弹出队尾；
   - 当队首两条半平面的交点在 $h$ 的右侧时，弹出队首；
   - 加入 $h$；
5. 所有半平面加入后，用队首半平面淘汰队尾、队尾半平面淘汰队首，处理首尾闭合；
6. 若 `dq` 中剩下不足 3 条边，交集为空或退化；否则相邻直线求交得到多边形顶点。

```text
sort lines by angle, unique parallel (keep more restrictive)
for h in lines:
    while dq.size >= 2 and outside(inter(dq[-2], dq[-1]), h): dq.pop_back()
    while dq.size >= 2 and outside(inter(dq[0], dq[1]), h): dq.pop_front()
    dq.push_back(h)
while dq.size >= 3 and outside(inter(dq[-2], dq[-1]), dq[0]): dq.pop_back()
while dq.size >= 3 and outside(inter(dq[0], dq[1]), dq[-1]): dq.pop_front()
if dq.size < 3: empty
vertices = [inter(dq[i], dq[(i+1) % m]) for i in range(m)]
```

- 时间复杂度：排序 $O(n\log n)$，双端队列每个半平面最多入队 / 出队一次，$O(n)$；
- 空间 $O(n)$；
- 平行线需在排序后去重：方向相同（叉积为 0 且点积 > 0）时比较哪条更靠左，保留更严格的约束；方向相反的半平面可能形成空集或带状，需单独检查。

## Correctness and Edge Cases

- **为什么按角度排序**：凸多边形的边方向角沿边界单调变化；按角度加入半平面等价于逐个「切掉」角点，队列中始终维护当前交集的边界边。
- **交点在半平面外侧的判定**：`cross(dir, X - P) < 0`（允许 `eps`）；浮点实现需注意精度，整数坐标可全程用 __int128 叉积做精确比较，最后再转浮点求交点。
- **空集与退化**：所有半平面无公共区域时，队列会弹出到不足 3 条或出现矛盾平行线；最终多边形面积接近 0 视为退化。
- **无界**：不加大包围盒时交集可能是无界区域，此时队列可能无法闭合；竞赛与工程一般先加一个足够大的矩形框，把结果限制在框内，或输出无界标志。
- **多条直线共点**：交点重复或零长度边需去重，最后用凸包 / 去重清洗输出顶点。

## Applications

- **凸多边形求交**：把两个凸多边形的每条边看作半平面，求交即凸多边形交集，复杂度 $O((n+m)\log(n+m))$（若已按序可做到 $O(n+m)$）。
- **二维线性规划**：约束 $a_ix+b_iy \le c_i$ 的可行域就是半平面交；求目标函数最值时，最优解在可行域顶点（或边界）上，可扫描所有交点或配合随机增量法期望 $O(n)$。
- **可见性 / 视域计算**：观察者可见区域是若干半平面的交。
- **机器学习与优化**：线性分类器的决策区域、凸约束可行域、支持向量机的几何解释。
- **碰撞检测 / 裁剪**：凸多边形裁剪（Sutherland–Hodgman）本质是逐个半平面保留内侧顶点。

## Unbounded and Randomized Variants

- **随机增量二维 LP**（Seidel 算法）：随机打乱半平面，逐个加入；若当前最优点不满足新约束，则沿新边界一维求解，期望 $O(n)$，但实现比双端队列复杂。
- **对偶转化**：点线对偶可把「求半平面交」与「凸包 / 最小圆」等问题联系起来，是计算几何中常用技巧。
- **与旋转卡壳的关系**：两者都用凸性 + 单调双指针；半平面交维护的是边界线队列，旋转卡壳维护的是对踵点指针，见 [Rotating_Calipers](/docs/CS/Algorithms/geometry/Rotating_Calipers.md)。

## Links

- [Computational_Geometry](/docs/CS/Algorithms/Computational_Geometry.md)
- [Rotating Calipers](/docs/CS/Algorithms/geometry/Rotating_Calipers.md)
- [Linear Programming](/docs/CS/Algorithms/Linear_Programming.md)

## References

1. O'Rourke, J. *Computational Geometry in C*.
2. [半平面交 - OI Wiki](https://oi-wiki.org/geometry/half-plane/)
3. [Half-plane intersection - CP-Algorithms](https://cp-algorithms.com/geometry/half-plane-intersection.html)
4. Seidel, R. *Low-Dimensional Linear Programming and Convex Hulls Made Easy*, 1990.