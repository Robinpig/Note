## Introduction

**Delaunay 三角剖分**与 **Voronoi 图**是计算几何中一对互为对偶的结构，广泛用于网格生成、最近邻查询、地理信息系统、无线传感器覆盖与机器学习中的几何结构。给定平面点集 $P$：

- **Voronoi 图**：把平面划分为若干区域，每个区域包含离某个站点 $p_i$ 最近的所有点；
- **Delaunay 三角剖分**：连接 Voronoi 区域相邻的站点，得到点集的三角剖分；它是 Voronoi 图的对偶图（站点 ↔ 区域，Delaunay 边 ↔ Voronoi 边）。

二者在最近邻、空圆性质、网格质量上具有一系列优美性质。基础凸包与几何谓词见 [Computational_Geometry](/docs/CS/Algorithms/Computational_Geometry.md)，三维推广见 [3D_Geometry](/docs/CS/Algorithms/geometry/3D_Geometry.md)。

## Voronoi Diagram

给定平面上 $n$ 个互异站点 $P=\{p_1,\dots,p_n\}$，站点 $p_i$ 的 Voronoi 区域为：

$$
V(p_i) = \{x \in \mathbb{R}^2 : \|x-p_i\| \le \|x-p_j\|,\ \forall j\ne i\}.
$$

性质：

- 每个 $V(p_i)$ 是凸多边形（或退化：线 / 点），由站点对之间的垂直平分线半平面交得到；
- 若所有站点共线，Voronoi 图退化为平行带状；一般位置下是平面图，顶点数 $O(n)$、边数 $O(n)$；
- **最近邻查询**：给定查询点 $q$，找到包含 $q$ 的 Voronoi 区域即可得最近站点；配合点定位可 $O(\log n)$ 查询；
- **最大空圆**：Voronoi 顶点对应经过三个站点的空圆（圆内不含其它站点），是最大空圆问题的解。

## Delaunay Triangulation

**Delaunay 三角剖分** $DT(P)$ 是点集 $P$ 的三角剖分，满足每个三角形的**外接圆内部不含任何其它站点**（空圆性质，empty circumcircle property）。等价定义：一条边 $p_ip_j$ 属于 Delaunay 三角剖分当且仅当存在经过 $p_i,p_j$ 的圆内部不含其它站点（或 Voronoi 图中有对应边）。

关键性质：

- **平面图 / 三角剖分**：若 $P$ 无三点共线且无四点共圆（一般位置），$DT(P)$ 有 $2n-2-h$ 个三角形、$3n-3-h$ 条边（$h$ 为凸包顶点数），每个三角形外接圆为空；
- **最大化最小角**：在所有点集的三角剖分中，Delaunay 三角剖分最大化三角形的最小内角（Lawson 翻转算法），因此网格质量最好，常用于有限元网格生成；
- **唯一性**：一般位置下唯一；若存在四点共圆（退化），可任选对角线，或按字典序 / 符号扰动打破共圆；
- **与凸包的关系**：Delaunay 三角剖分的外边界就是点集的凸包；可通过**提升到三维抛物面** $z=x^2+y^2$ 后求三维凸包再投影得到（下凸包）。

## Algorithms

### Bowyer–Watson (Incremental)

1. 构造一个包含所有输入点的巨大「超级三角形」；
2. 依次插入每个点 $p_i$：
   - 找到所有外接圆包含 $p_i$ 的三角形（受影响的三角形）；
   - 这些三角形的并形成一个多边形空洞，删除它们，把 $p_i$ 与空洞边界连接生成新三角形；
3. 删除超级三角形的相关三角形，得到结果。

- 朴素查找受影响的三角形每步 $O(n)$，最坏 $O(n^2)$；配合 walk / 历史 DAG（Delaunay tree）可期望 $O(n\log n)$；
- 实现简单，适合小规模与教学；需处理点落在已有边上、共圆等退化情况。

### Divide and Conquer

把点按 $x$ 坐标排序，递归求左右两半的 Delaunay 三角剖分，再用「合并」步骤沿凸包切线合并（剪除跨中线的非法三角形并连接两侧）。合并可在 $O(n)$ 时间内完成，递推 $T(n)=2T(n/2)+O(n)=O(n\log n)$，是最坏 $O(n\log n)$ 的经典算法。实现较复杂，需要维护半边结构与凸包。

### Fortune's Sweep

Fortune 算法用一条从左向右扫描的直线，维护「海滩线」（已处理点的 Voronoi 图边界）与事件队列（站点事件 + 圆事件），时间 $O(n\log n)$、空间 $O(n)$。它是构造 Voronoi 图的最优扫描线算法，也是计算几何课程中的经典；实现需处理退化与事件排序，细节较多。

### Relation to 3D Convex Hull

把平面点 $(x,y)$ 提升为三维点 $(x,y,x^2+y^2)$，求其三维凸包的下表面（lower hull），把下表面三角形投影回二维即得 Delaunay 三角剖分。Voronoi 图则可由该凸包的上表面 / 对偶得到。因此可用任意鲁棒的三维凸包库（如 Qhull）构造 Delaunay，见 [3D_Geometry](/docs/CS/Algorithms/geometry/3D_Geometry.md)。

## Degeneracies and Robustness

- **共线 / 重合点**：先排序去重；共线点的 Delaunay 三角剖分退化为线段，需特殊处理或视为无三角形；
- **四点共圆**：空圆性质被破坏，存在多条合法对角线；用精确谓词（如 Shewchuk adaptive predicate）判断 `incircle`，避免浮点误差导致翻转振荡；
- **inCircle 谓词**：点 $d$ 是否在三角形 $(a,b,c)$ 外接圆内，用行列式判断，需高精度或自适应计算；整个算法稳定性高度依赖该谓词；
- **超级三角形**：取足够大但不过大（避免浮点溢出 / 精度损失）的包围点，最后删除含超级顶点的三角形。

## Applications

- **网格生成**：Delaunay 三角剖分最大化最小角，适合有限元 / 有限差分网格；Ruppert 算法通过插入 Steiner 点生成高质量约束 Delaunay 三角剖分。
- **最近邻与插值**：Voronoi 图支持最近站点查询；Delaunay 三角剖分支持自然邻点插值（Sibson 插值）。
- **地理信息与设施选址**：Voronoi 区域表示服务范围，最大空圆表示最佳新设施位置（离所有现有站点最远）。
- **无线网络覆盖**：Voronoi 图用于分析覆盖空洞、基站覆盖范围与干扰。
- **路径规划与避障**：Voronoi 图的中轴（骨架）可作为远离障碍物的安全路径。
- **三维推广**：三维 Delaunay 四面体剖分与 Voronoi 多面体用于三维网格、点云表面重建、分子结构分析。

## Links

- [Computational_Geometry](/docs/CS/Algorithms/Computational_Geometry.md)
- [3D_Geometry](/docs/CS/Algorithms/geometry/3D_Geometry.md)
- [Half Plane Intersection](/docs/CS/Algorithms/geometry/Half_Plane_Intersection.md)
- [Rotating Calipers](/docs/CS/Algorithms/geometry/Rotating_Calipers.md)

## References

1. Delaunay, B. *Sur la sphère vide*, 1934.
2. de Berg, M. et al. *Computational Geometry: Algorithms and Applications*, Ch. 7–9.
3. Fortune, S. *A Sweepline Algorithm for Voronoi Diagrams*, 1987.
4. [Delaunay triangulation - CP-Algorithms](https://cp-algorithms.com/geometry/delaunay.html)