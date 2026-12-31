## Introduction

计算几何算法在理论上通常假设**精确实数运算**，但程序运行在有限精度浮点 / 有限位整数上：叉积或行列式接近 0 时，舍入误差会翻转符号，导致凸包弹出错误顶点、Delaunay 翻转振荡、线段相交误判，甚至让算法死循环或输出非法拓扑。**鲁棒几何**（robust computational geometry）研究如何在有限精度下让几何谓词与算法保持正确，或至少保持组合结构一致。

核心原则：**先保证谓词的符号正确，再谈算法**。把「接近 0」的几何判断交给精确谓词或自适应精度，而不是直接比较浮点数。

## Geometric Predicates

最基本的两个谓词：

- **orientation / orient2d**：三点 $a,b,c$ 的方向，符号由二阶行列式决定：

$$
\operatorname{orient2d}(a,b,c) = (b_x-a_x)(c_y-a_y) - (b_y-a_y)(c_x-a_x);
$$

符号 > 0 表示 $a\to b\to c$ 逆时针，< 0 顺时针，= 0 共线。它决定点在直线哪侧、凸包弹栈、线段相交判断。

- **incircle**：四点 $a,b,c,d$ 中 $d$ 是否在三角形 $abc$ 的外接圆内，由 $4\times 4$ 行列式（齐次坐标 $[x,y,x^2+y^2,1]$）符号决定；Delaunay 三角剖分与 Voronoi 构造依赖它。
- 三维中还有 **insphere**，以及点到平面、线段相交等谓词。

这些行列式的结果是整数坐标的多项式。坐标范围适中时可用整数精确计算；坐标大或需要浮点时，直接 `double` 计算可能在「临界值」附近出错。

## Floating-Point Pitfalls

- **舍入误差放大**：行列式由乘积相减构成，相近大数相减会损失有效数字（catastrophic cancellation）；即使每个坐标精度很高，符号仍可能翻转。
- **`eps` 比较的陷阱**：用 `abs(x) < 1e-9` 判零没有尺度不变性——坐标放大 $10^6$ 倍后误差也放大，坐标缩小后 eps 又过大；阈值选错会把非共线判成共线，或把共线判成非共线。
- **传递性破坏**：浮点比较可能不满足传递性（$a$ 在 $b$ 左、$b$ 在 $c$ 左但 $a$ 与 $c$ 判定矛盾），导致排序 / 扫描线算法行为异常。
- **退化情况**：共线、共圆、重合点、零面积三角形、平行线在理论中是零概率事件，在整数网格输入中却很常见。

## Exact Integer Arithmetic

最直接的鲁棒方案是用整数精确计算谓词：

- 坐标范围满足 64 位整数时，`orient2d` 的乘法可用 `__int128`（C/C++）或 Java `long`（坐标 ≤ 1e9 时乘积 ≤ 1e18 接近溢出，需评估）；`incircle` 涉及四次方量级，通常需要 `__int128` 或大整数。
- 坐标超出机器整数时用任意精度整数（Java `BigInteger`、Python `int`、GMP），代价是常数大但结果确定。
- 把浮点坐标转成有理数 / 定标整数（如乘以 $10^9$ 取整）后精确计算，前提是输入可精确表示；若输入本身是浮点，转换会引入新的舍入，需要记录误差界。
- `long double`（80 位扩展精度）能降低出错概率但不能根除，关键谓词仍建议整数精确或自适应。

## Adaptive Predicates

**Shewchuk 自适应谓词**（adaptive predicates）先用浮点快速计算并估计误差界：

1. 计算近似行列式与一个保守的浮点误差上界（基于机器 epsilon 与运算序列的误差分析）；
2. 若近似值绝对值大于误差上界，符号必然正确，直接返回；
3. 否则逐级提高精度（用展开求和 / 精确浮点算术重构），直到符号确定或使用精确整数。

这样大多数情况下只花一次浮点运算，只有极少数「临界」输入才付出高精度代价，平均性能接近浮点、正确性与精确一致。CGAL、Shewchuk 的 `predicates.c` 是经典实现；Delaunay / 凸包库通常内建此类谓词。

## Symbolic Perturbation

当输入存在大量退化（多点共线 / 共圆）时，除了精确判断，还可以使用**符号扰动（Simulation of Simplicity，SoS）**：

- 给每个点一个无穷小的「符号偏移」$p_i + \epsilon^{2^i}$（按点编号赋予不同阶无穷小），使任何退化配置在扰动后变为一般位置；
- 谓词在扰动后的符号可通过原行列式与低阶项的组合判定，结果与精确几何一致（在极限意义下），保证算法不会因退化进入未定义分支；
- 输出结果是扰动后点集的合法结构（如唯一 Delaunay 三角剖分），可通过后处理去除极端情况，适合对退化零容忍的库。

## Robust Algorithm Design

- **一致性优先**：若谓词判断与算法内部数据结构维护不一致，可能出现非法拓扑；尽量让所有判断使用同一套精确谓词，而不是混用浮点与整数。
- **避免直接比较斜率 / 角度**：用叉积与点积的符号判断方向与夹角，避免 `atan2` / 除法；必须排序方向时用半平面 + 叉积比较（极角排序需先按象限分组，再叉积比较）。
- **避免除法**：直线交点、面积尽量保留参数 / 整数表达式，最后一步再转浮点输出；求交用线段参数 $t$ 判定范围，避免构造大坐标交点。
- **退化分支显式化**：点重合、线段端点接触、平行、共线、共圆、零面积多边形都要有明确策略（忽略、合并、按索引打破平局）。
- **误差界与输入验证**：对输入做去重 / 排序 / 范围检查；如果允许浮点输入，使用裁剪与容差并文档化假设。
- **测试**：构造网格点、共线点、四点共圆、大坐标、小坐标、极端三角形等对抗用例；用随机扰动与精确参考实现对拍。

## Example: Segment Intersection

判断两条线段 $AB$、$CD$ 是否相交（含端点）：

1. 计算 `d1=orient(A,B,C)`、`d2=orient(A,B,D)`、`d3=orient(C,D,A)`、`d4=orient(C,D,B)`；
2. 一般情况：`d1` 与 `d2` 异号且 `d3` 与 `d4` 异号，则相交；
3. 退化情况：某行列式为 0，检查对应点是否落在线段包围盒内（点在线段上）；
4. 所有 `orient` 用精确谓词，避免共线 / 端点接触误判。

这与 [Computational_Geometry](/docs/CS/Algorithms/Computational_Geometry.md) 中的线段相交判定一致，也是凸包、半平面交、Delaunay 等算法共同的鲁棒性基础。

## Links

- [Computational_Geometry](/docs/CS/Algorithms/Computational_Geometry.md)
- [3D_Geometry](/docs/CS/Algorithms/geometry/3D_Geometry.md)
- [Delaunay_Voronoi](/docs/CS/Algorithms/geometry/Delaunay_Voronoi.md)
- [Half Plane Intersection](/docs/CS/Algorithms/geometry/Half_Plane_Intersection.md)

## References

1. Shewchuk, J. R. *Robust Adaptive Floating-Point Geometric Predicates*, 1996.
2. de Berg, M. et al. *Computational Geometry: Algorithms and Applications*, Ch. 1–2（Robustness）.
3. Edelsbrunner, H. & Mücke, E. P. *Simulation of Simplicity: A Technique to Cope with Degenerate Cases in Geometric Algorithms*, 1990.
4. [Robust Predicates - Shewchuk](https://www.cs.cmu.edu/~quake/robust.html)