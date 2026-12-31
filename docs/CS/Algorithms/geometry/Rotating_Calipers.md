## Introduction

旋转卡壳（Rotating Calipers，也称旋转卡尺）是一类利用**对踵点 / 支撑线**的单调旋转，把凸多边形上的许多「最坏情况」枚举从 $O(n^2)$ 降到 $O(n)$（或 $O(n\log n)$ 含排序）的几何技巧。名字源于用一对平行卡尺夹住凸多边形并旋转：当一个卡尺臂与多边形某条边重合时，另一个卡尺臂必经过对踵点；随着臂沿边方向单调转动，另一个臂的接触点也只沿顶点单调前进。

它最经典的应用是求凸包的直径（最远点对）、最小面积 / 周长外接矩形、凸多边形间最大距离、判断线段相交等。凸包与向量基础见 [Computational_Geometry](/docs/CS/Algorithms/Computational_Geometry.md)。

## Convex Hull Diameter

问题：给定点集，求最远的两个点的距离（直径）。最远点对一定在**凸包**上，且是一对对踵点。

**对踵点对**：过凸包上两点作两条平行支撑线，若多边形夹在两线之间且两线分别接触这两点，则称这两点为一对对踵点。

**算法**（凸包按逆时针存为 $P[0..n-1]$）：

1. 先求凸包（Andrew 单调链，$O(n\log n)$）；
2. 若凸包退化（点数 ≤ 2）直接返回；
3. 用双指针：对每条边 $P_i P_{i+1}$，维护使三角形面积 $|cross(P_i, P_{i+1}, P_j)|$ 最大的顶点 $j$（对踵点）；
4. 随着 $i$ 前进，$j$ 单调前进（不回头），当 `area(i, i+1, j+1) > area(i, i+1, j)` 时 `j++`；
5. 对每个 $i$，用 $P_i$、$P_{i+1}$ 与 $P_j$、$P_{j+1}$ 更新最大距离。**注意边长也可能构成直径**（当对踵点落在整条边上时，要检查 4 个端点组合）。

```java
long diameter(Point[] p) {            // 凸包逆时针，n >= 3
    int n = p.length, j = 1;
    long ans = 0;
    for (int i = 0; i < n; i++) {
        int ni = (i + 1) % n;
        while (area2(p[i], p[ni], p[(j + 1) % n]) > area2(p[i], p[ni], p[j])) {
            j = (j + 1) % n;
        }
        ans = Math.max(ans, dist2(p[i], p[j]));
        ans = Math.max(ans, dist2(p[ni], p[j]));
        ans = Math.max(ans, dist2(p[i], p[(j + 1) % n]));
        ans = Math.max(ans, dist2(p[ni], p[(j + 1) % n]));
    }
    return ans;
}
```

- 时间 $O(n)$（凸包排序后）；
- 用 `long` / `__int128` 存叉积与距离平方，避免浮点误差；比较面积用叉积绝对值，注意逆时针凸包中叉积符号一致；
- 对踵点数量可能多于 $n$（如平行边），比较 `>` 而非 `>=` 并把 $j+1$ 一并纳入候选可覆盖边界情况。

## Minimum-Area Enclosing Rectangle

**最小面积外接矩形**的边必与凸包某条边共线（否则可旋转减小面积）。于是枚举凸包的每条边作为矩形的一边方向，用旋转卡壳维护该方向下的：

- 最远顶点（决定高）；
- 在边方向上的最前 / 最后投影点（决定宽）。

随着方向沿凸包边旋转，三个接触点都单调移动，因此总时间 $O(n)$。计算公式可用叉积 / 点积，注意矩形面积 = 宽 × 高；最小周长外接矩形同理（但最优矩形未必与凸包边共线？经典结论：最小面积矩形有边与凸包边共线；最小周长矩形同样如此，但需确认「退化」情况并比较所有边）。

## Other Applications

- **凸多边形间最大距离**：对两个凸包分别用旋转卡壳，转化为对踵点对枚举，$O(n+m)$。
- **两凸多边形交 / 距离**：配合闵可夫斯基和（Minkowski sum）与旋转卡壳，$O(n+m)$。
- **判断点是否在凸包内**：不直接用卡壳，但凸包二分 $O(\log n)$ 更常用。
- **线段相交 / 凸包宽度**：凸包宽度（最小距离的两条平行支撑线）也可由卡壳求，是直径的对偶。
- **半平面交**：见 [Half_Plane_Intersection](/docs/CS/Algorithms/geometry/Half_Plane_Intersection.md)，其边界维护与旋转卡壳共享「单调双指针」思想。

## Correctness Intuition

固定边方向 $\vec{d} = P_{i+1}-P_i$，叉积 $cross(\vec{d}, P_j - P_i)$ 度量点 $P_j$ 到直线 $P_iP_{i+1}$ 的有向距离。凸多边形沿边界走时，该距离先增后减（单峰），因此使面积最大的顶点就是该方向的对踵点；当方向从边 $i$ 转到边 $i+1$（逆时针旋转）时，使面积最大的点不会后退，双指针总步数 $O(n)$。所有可能的对踵点对都在这一过程中被覆盖，而凸多边形直径必由对踵点对取得，故算法正确。

## Pitfalls

- **凸包退化**：所有点共线或点数不足 3，需单独处理（直径为首尾点距离）。
- **平行边与多对踵点**：只比较 `j` 可能漏掉边另一端的最远点；用 `j` 与 `j+1` 一并检查。
- **浮点精度**：几何比较尽量用整数叉积 / 点积；必须用浮点时加 `eps` 并避免直接比较平方根。
- **重复点与共线点**：求凸包时使用 `<= 0` 弹栈去掉共线点，减少退化；若需要保留边界点则用 `< 0` 并额外处理。
- **旋转方向与下标取模**：双指针 `j` 只增不减，但需防止绕圈死循环（用 `while` 配合前进次数或严格比较）。

## Links

- [Computational_Geometry](/docs/CS/Algorithms/Computational_Geometry.md)
- [Half Plane Intersection](/docs/CS/Algorithms/geometry/Half_Plane_Intersection.md)
- [Algorithms](/docs/CS/Algorithms/Algorithms.md)

## References

1. Toussaint, G. T. *Rotating Calipers*, 1983.
2. Preparata, F. P. & Shamos, M. I. *Computational Geometry: An Introduction*.
3. [Rotating calipers - CP-Algorithms](https://cp-algorithms.com/geometry/rotating_calipers.html)
4. [凸包 - OI Wiki](https://oi-wiki.org/geometry/convex-hull/)