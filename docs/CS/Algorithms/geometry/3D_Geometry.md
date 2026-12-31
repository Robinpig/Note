## Introduction

三维计算几何处理三维空间中的点、向量、直线、平面、多面体与球等对象，核心问题包括：点 / 线 / 面的位置关系、距离与交点、三维凸包、多面体体积与表面积、碰撞检测、空间划分。与二维相比，三维的叉积仍可用但需要更谨慎地处理**方向、退化与精度**；许多二维算法（凸包、半平面交、旋转卡壳）在三维中推广为增量算法、半空间交与支撑平面。

基础向量与二维算法见 [Computational_Geometry](/docs/CS/Algorithms/Computational_Geometry.md)。

## Basic Primitives

使用三维向量 $a=(a_x,a_y,a_z)$、$b=(b_x,b_y,b_z)$：

- **点积**：$a\cdot b = a_xb_x+a_yb_y+a_zb_z$，衡量投影与夹角；
- **叉积**：$a\times b=(a_yb_z-a_zb_y,\ a_zb_x-a_xb_z,\ a_xb_y-a_yb_x)$，方向垂直于 $a,b$（右手定则），长度等于平行四边形面积；
- **混合积**：$a\cdot(b\times c)$ 的绝对值是以 $a,b,c$ 为棱的平行六面体体积；符号表示 $c$ 在 $a,b$ 张成平面的哪一侧。

**平面**用点 $P_0$ 与法向量 $n$ 表示：

$$
n \cdot (X - P_0) = 0.
$$

点 $X$ 到平面的有向距离为 $\frac{n\cdot(X-P_0)}{\|n\|}$，符号判断在平面哪一侧。给定不共线三点 $A,B,C$，法向量 $n=(B-A)\times(C-A)$，四点共面当且仅当 $(D-A)\cdot n=0$。

**直线**用点 $P_0$ 与方向 $d$ 表示 $X=P_0+td$。两直线距离 / 交点、直线与平面交点可用向量方程求解：直线与平面交于 $t=\frac{n\cdot(P_0-Q)}{n\cdot d}$（要求 $n\cdot d \ne 0$，否则平行或在平面内）。

## Distances and Intersections

- **点到直线距离**：$\frac{\|(X-P_0)\times d\|}{\|d\|}$；
- **点到平面距离**：$\frac{|n\cdot(X-P_0)|}{\|n\|}$；
- **两异面直线距离**：$\frac{|(P_1-P_2)\cdot(d_1\times d_2)|}{\|d_1\times d_2\|}$，公垂线方向为 $d_1\times d_2$；
- **线段与三角形相交**（Möller–Trumbore）：解 $P_0+td = (1-u-v)A+uB+vC$，通过混合积 / 行列式判断 $t,u,v$ 是否在范围内，广泛用于光线追踪与碰撞检测；
- **球与平面 / 球与球**：球心到平面距离与半径比较；两球相交条件为 $|r_1-r_2| \le \|c_1-c_2\| \le r_1+r_2$。

## 3D Convex Hull

三维凸包的输入是三维点集，输出是凸多面体的顶点、边与三角面片。常用**增量法**（incremental / beneath-beyond）：

1. 先找到 4 个不共面的点构成初始四面体（需处理所有点共面 / 共线 / 重合的退化情况）；
2. 维护当前凸包的面集合（每个面有外法向，保证所有已加入点在面内侧或面上）；
3. 依次加入新点 $P$：若 $P$ 在当前凸包内（对所有面都有 $n_f\cdot(P-P_f)\le 0$），跳过；
4. 否则找出所有从 $P$ 可见的面（$n_f\cdot(P-P_f)>0$），删掉它们；可见面与不可见面之间的边构成**地平线（horizon）**，用 $P$ 与地平线每条边连接生成新面；
5. 最后清理共面 / 退化面，得到三角剖分的凸多面体。

- 朴素实现每加一个点扫描所有面，最坏 $O(n^2)$；
- 随机化点顺序 + 拓扑结构（半边 / 邻接表）可达到期望 $O(n\log n)$（QuickHull 思想：选最远点、递归划分）；
- 工程库（CGAL、Qhull）使用更精细的随机增量与鲁棒谓词。

## Polyhedron Volume and Surface Area

对三角网格表示的闭合多面体，任选原点 $O$，把每个三角形 $(A,B,C)$ 与原点构成有向四面体，其有符号体积为：

$$
V_{OABC} = \frac{1}{6}\,(A \times B)\cdot C.
$$

若网格面片按**外法向**一致定向，则总体积为

$$
V = \frac{1}{6}\sum_{\triangle (A,B,C)} (A \times B)\cdot C,
$$

原点在多面体外 / 内都不影响结果（只要闭合、定向一致；结果取绝对值）。表面积是所有三角形面积之和：$\frac{1}{2}\|(B-A)\times(C-A)\|$。

**注意**：网格必须闭合且流形（每条边共享两个相反方向的三角形）；非闭合或法向不一致会导致体积错误。

## Half-Space Intersection and Linear Programming

三维半空间由线性不等式 $a_ix+b_iy+c_iz \le d_i$ 定义，交集是凸多面体（可能有界或无界）。求解方法：

- **三维线性规划**：随机增量（Seidel 算法）期望 $O(n)$（固定维度），用于判断可行性与求最优值；
- **半空间交**：对偶转化为三维凸包，或增量维护多面体面片；
- **多面体求交**：两凸多面体交集可通过平面裁剪 / 半空间交实现；非凸网格则需布尔运算库。

## Spatial Data Structures

- **kd-tree**：递归按坐标轴中位数划分，支持最近邻、范围查询、光线求交；三维点云与路径追踪常用。
- **BVH（Bounding Volume Hierarchy）**：按层次包围盒组织三角形，加速光线与三角形求交（图形学标准结构）。
- **八叉树（Octree）**：递归八分空间，适合体素、碰撞检测与稀疏点云。
- **网格（Grid / Hash）**：均匀网格按格子存放对象，邻域查询快，适合粒子模拟。

## Robustness and Numerics

三维几何对精度更敏感：

- 浮点叉积接近 0 时方向判断会翻转；竞赛中常用 `long double` / `__int128` 完整坐标叉积，或使用**自适应精度谓词**（Shewchuk）；
- 共面、共线、退化四面体、零面积三角形必须显式处理，避免除零；
- 点是否在多面体内可用「对所有面判断同侧」，但要求凸多面体；一般闭合网格用射线法 / 广义绕数；
- 坐标范围大时应先平移 / 缩放，减少浮点误差；比较距离用平方避免开方。

## Applications

- **计算机图形学**：光线追踪、碰撞检测、视锥裁剪、网格简化。
- **CAD / 3D 打印**：模型求交、体积 / 表面积计算、凸包与支撑结构。
- **机器人 / GIS**：三维点云配准、空间索引、视线分析。
- **物理与科学计算**：凸包、Delaunay 四面体剖分、有限元网格生成。

## Links

- [Computational_Geometry](/docs/CS/Algorithms/Computational_Geometry.md)
- [Rotating Calipers](/docs/CS/Algorithms/geometry/Rotating_Calipers.md)
- [Half Plane Intersection](/docs/CS/Algorithms/geometry/Half_Plane_Intersection.md)
- [Linear Programming](/docs/CS/Algorithms/Linear_Programming.md)

## References

1. de Berg, M. et al. *Computational Geometry: Algorithms and Applications*.
2. O'Rourke, J. *Computational Geometry in C*.
3. [三维凸包 - OI Wiki](https://oi-wiki.org/geometry/3d/)
4. Möller, T. & Trumbore, B. *Fast, Minimum Storage Ray/Triangle Intersection*, 1997.