## Introduction

算法（algorithm）是为完成特定任务而遵循的有限指令集：它把一个问题实例映射为一个**正确**的解，并消耗可度量的**代价**（时间、空间、通信、I/O 等）。它既是数学对象——可证明正确并给出资源界；也是工程对象——受内存层次、输入分布与实现常数约束。「算法」一词源自 9 世纪波斯数学家花拉子米（al-Khwārizmī，约 780–850）；约公元前 300 年《几何原本》中的辗转相除法（欧几里得算法）被视作史上第一个算法；1936 年图灵在《论数学计算在决断难题中之应用》中提出图灵机，把「算法」精确形式化，为整个学科奠定根基。此后算法全面转向计算机科学，覆盖排序、搜索、图论、最优化、字符串、压缩等方向；而在今天，机器学习正在把「从数据中找规则」变成算法的新主场（见 [AI](/docs/CS/AI/AI.md)）。

本页是算法领域的**入口与总纲**：先用一条主线和三根轴把全领域串起来，再按轴分派到各子笔记；每根轴的深入展开由对应子目录或专题笔记承担。读之前先校准几处最容易混的直觉：

- **算法 ≠ 数据结构**：数据结构是「拿什么解」的支撑结构轴（见 [Data Structures](#data-structures)），同一算法换一种支撑结构，复杂度往往就变了。
- **复杂度不是「跑得快」**：它是资源模型下的渐近账本，最坏、期望、均摊是三种不同口径（见 [Algorithm Analysis](#algorithm-analysis)）。
- **正确性先于效率**：先证明算法给出的是对的解，再谈花多少代价；近似算法放宽「解的最优性」，随机算法放宽「确定性」，两者都是可控的显式取舍。
- **同一问题常有多种解法**：三根轴的交叉处才是具体的算法，而不是按目录名孤立地背一个算法。
- **三根轴不是互斥分类**：同一算法在三个坐标上各占一格；数论、计算几何、压缩是按领域归纳的问题族，按主问题归位即可，不必强求单一的「问题形态」。

## Mental Model

![算法的骨架：一条主线、三根轴与两道判据](./img/algorithms-mental-model.svg)

<p style="text-align: center;">图 1. 算法的骨架：一条主线、三根轴与两道判据。主线把问题实例映射为正确解并度量代价；问题形态、构造方式、支撑结构三轴在交叉处落成具体算法；正确性与复杂度是横贯三轴的两道判据。</p>

**主线**：把一个问题实例映射到一个**正确**的解，并度量这个映射的**代价**。因此任何算法都可拆成三部分：问题（要解什么）、方法（怎么解）、代价（花多少）。

**三根轴**回答「要解什么、怎么解、拿什么解」；三轴交叉处即具体算法：

| 轴 | 回答什么 | 取值 | 展开位置 |
| :-- | :-- | :-- | :-- |
| **问题形态** | 要解什么 | 判定与构造 / 搜索 / 字符串 / 排序与选择 / 图论 / 最优化 / 计数与估计 / 数论 / 计算几何 / 博弈搜索 / 在线 / 压缩 | [Classic Algorithm Topics](#classic-algorithm-topics) |
| **构造方式** | 怎么解 | 枚举 / 回溯 / 贪心 / 动态规划 / 分治 / 递归 / 随机化，外加双指针、位运算、前缀和 / 差分等技巧 | [Algorithm Design Paradigms](#algorithm-design-paradigms) |
| **支撑结构** | 拿什么解 | 线性表 / 堆 / 哈希 / 树 / 图 / 概率型结构 | [Data Structures](#data-structures) |

举几个例子说明这张网怎么用：

- **最短路** = 最优化问题 + 按累计权值扩展的贪心式构造 + 图结构
- **最小生成树** = 最优化问题 + 贪心 + 图结构
- **KMP 字符串匹配** = 字符串匹配问题 + 复用已知前缀信息的构造 + 线性表
- **PageRank** = 计数与估计问题 + 迭代求不动点 + 有向图结构
- **LRU 缓存** = 在线竞争比 + 「最近最少用」规则 + 哈希表与双向链表

**拿到一个问题，按四步用这张网**：

1. **认问题形态**：输入输出是什么，要判定、构造、最优化还是计数，规模上界多大；
2. **选构造方式**：子问题是否重叠、能否分解、每步是否局部最优，对照 [Choosing a Paradigm](#choosing-a-paradigm)；
3. **配支撑结构**：需要优先队列、并查集、哈希、树还是图，对照 [Structure and Algorithm Pairing](#structure-and-algorithm-pairing)；
4. **过两道判据**：给出正确性证明（见 [Proof of Correctness](#proof-of-correctness)）与复杂度界（见 [Asymptotic Complexity](#asymptotic-complexity)）。

**复杂度**（见 [Algorithm Analysis](#algorithm-analysis)）与**正确性**（见 [Proof of Correctness](#proof-of-correctness)）是横贯三轴的两道判据：不论走哪根轴，最终都要用渐进记号回答「花多少」，并用证明手法回答「为什么对」。

## Algorithm Analysis

算法是为完成特定任务而遵循的有限指令集，必须满足五条性质：**输入**（零个或多个外部输入）、**输出**（至少一个产出）、**确定性**（每条指令清晰无歧义）、**有限性**（对任何情况都在有限步后终止）、**有效性**（每条指令都基本到原则上可用纸笔完成）。

对一个算法有两方面诉求：**正确性**与**效率**。对部分问题可以显式放宽某条要求：近似算法（[Approximate](/docs/CS/Algorithms/Approximate.md)）放弃「解的精确性」换多项式时间；随机算法（[Randomized](/docs/CS/Algorithms/paradigm/Randomized.md)）放弃「确定性」换期望时间或更简单的逻辑，分 Monte Carlo（可能出错、错误可重复放大）与 Las Vegas（总正确、运行时间随机）两类。对绝大多数情形，仍是先证正确性、再谈效率。

### Proof of Correctness

不同形状的算法对应不同的证明手法：

- **归纳法**：分治、递归类算法——对规模归纳，并证明递归分解与合并步骤正确。
- **交换论证**：贪心、排序类算法——证明「任何解都不优于贪心解」，常通过交换相邻元素把最优解改造成贪心解。
- **反证法**：图论结论、下界证明——假设结论不成立则推出矛盾。
- **循环不变式**：循环类算法——证明每轮结束时某性质成立且被保持，并说明它如何导出最终结果。

 除了上面四种手法，**终止性**本身也要单独论证：循环不变式只能说明「每轮是对的」，还要证明循环会结束（如每轮把待搜索区间严格缩小）。近似算法和随机算法的「正确性」是分级的——分别对应近似比与错误概率 / 期望复杂度。

### Asymptotic Complexity

衡量效率的首要指标是**时间**，其次是**空间**（内存占用），此外还可能关心网络通信、随机比特、磁盘 I/O 等资源。

对规模为 $n$ 的输入，算法耗时（或耗空间）随 $n$ 增长的行为称为**时间复杂度 / 空间复杂度**，其极限行为称为**渐进复杂度**。通常以最坏情况（worst-case）为主——它最易分析且普适；平均情况（expected）更贴近实际，但依赖输入分布假设，往往难以求得。理论分析常用大 O、大 Ω、大 Θ 记号刻画渐进上界 / 下界 / 紧界（Ω 与 Θ 由 Knuth 倡导，以纠正只用 O 同时表示上下界的草率做法）。

> 一个算法的运行时间是多项式级的，则称它是**高效的**。

**均摊复杂度**（见 [Amortized](/docs/CS/Algorithms/paradigm/Amortized.md)）是第三种视角：它不看单次操作的极端耗时，而把一系列操作的总代价摊到每个操作上，从而描述「偶发一次昂贵、但长期平均便宜」的结构（如动态数组扩容、并查集按秩合并）。它与平均复杂度不是一回事——后者依赖输入分布，前者是对任意操作序列成立的确定性保证。

分析也不止于「给上界」：**下界**告诉我们某类算法不可能更快（例如基于比较的排序需要 $\Omega(n \log n)$ 次比较，可用决策树或对手论证证明），与上界相遇时算法在渐近意义下最优。此外还有三个常见的分析维度：

- **时空权衡**：预处理换查询（前缀和、线段树）、缓存换重复计算（记忆化）、空间换概率（布隆过滤器、HyperLogLog）。
- **输入模型**：随机访问机、图灵机、字 RAM；以及 cache/外部存储模型（见 [The_Five_Minute_Rule](/docs/CS/Algorithms/systems/The_Five_Minute_Rule.md)）。
- **常数与并行度**：渐近最优不等于工程最快，常数因子、缓存局部性与并行粒度往往决定真实性能。

### Complexity Classes

多项式时间是「可解」与「难解」的分界线。对判定问题：

- **P**：可在多项式时间内确定性求解的问题；排序、最短路、最小生成树、二分图匹配、线性规划都在 P。
- **NP**：解可在多项式时间内验证的问题；所有 P 问题都在 NP 中。
- **co-NP**：补问题在 NP 中的问题（如 UNSAT）。
- **NP-hard**：至少和 NP 中最难的问题一样难，不一定属于 NP（甚至不一定是判定问题）。
- **NP-complete**：既在 NP 中又 NP-hard；其中任何一个有多项式算法，整个 NP 就塌进 P。

归约、Cook–Levin 定理与 $P \neq NP$ 的讨论见 [NP](/docs/CS/Algorithms/NP.md)；哪些问题原则上不可判定（停机问题）见 [Computability](/docs/CS/Algorithms/Computability.md)。这条边界不是终点，遇到 NP-hard 问题时怎么选路见 [Beyond Exact Algorithms](#beyond-exact-algorithms)。

### Computation Model and Computability

精确的（非渐进的）效率度量通常需要假定一个**计算模型**（如随机访问机 RAM、图灵机，或规定某些操作为单位时间）。模型有弱点：它假设所有操作耗时相同、内存无限，因而忽略磁盘分页、cache 等现实因素。关于「哪些问题原则上不可判定」的形式化讨论见 [Computability](/docs/CS/Algorithms/Computability.md)；资源度量的前提正是计算模型，否则「一条指令耗多少」无从谈起。

### Recursion and Divide and Conquer

递归（recursion）在定义中调用自身，把原问题化为同构但规模更小的子问题；程序上靠栈帧实现，层数过深会栈溢出，可改写为显式栈或尾递归。分治（divide-and-conquer）是递归的典型套路：分解 → 递归求解子问题 → 合并。其运行时间常写成递归式，用递归树、代入法或 Master 定理求解，详见 [Divide and Conquer](/docs/CS/Algorithms/paradigm/Divide-and-Conquer.md) 与 [Recursion](/docs/CS/Algorithms/paradigm/Recursion.md)；斐波那契数列的递推式求解（定义式、记忆化、矩阵幂、快倍增）也是这一思路的经典示例。

## Data Structures

数据结构是计算机中**存储与组织数据的特定方式**，目的是高效使用数据。它是「支撑结构」轴的展开——同一算法换一种支撑结构，复杂度往往就变了。总论 [Structure](/docs/CS/Algorithms/struct/Structure.md) 把所有结构还原为数组与链表这两种基本存储的组合，并给出按主导操作选型的对照表。

### Structure and Algorithm Pairing

「先问操作，再选结构，最后才挑算法」是数据结构选型的主线：

| 主导操作 | 首选结构 | 典型搭配的算法 |
| :-- | :-- | :-- |
| 下标随机访问、前缀聚合 | 数组、前缀和 | 二分查找、前缀和 / 差分 |
| 头尾增删、后进先出 | 链表、栈、双端队列 | 回溯、单调栈、滑动窗口 |
| 动态取最值 | 堆 / 优先队列 | Dijkstra、Prim、Huffman 编码、Top-K |
| 键值查找 | 哈希表 | 符号表、LRU 缓存、计数统计 |
| 集合存在性（允许假阳性） | 布隆过滤器 | 缓存穿透防护、去重 |
| 有序查找、区间查询 | 平衡树、跳表、线段树、树状数组 | 排名检索、区间和 / 区间最值 |
| 动态连通性 | 并查集 | Kruskal、连通分量 |
| 前缀匹配与文本检索 | Trie、后缀树 / 后缀数组 | 自动补全、字符串匹配 |
| 关系与路径 | 邻接表、邻接矩阵 | BFS / DFS、拓扑排序、最短路 |

### Linear Structures

列表（线性表）是按线性顺序排列的数据项有限序列，具有顺序且长度可变。常见线性结构包括：

- 数组与链表：数组是列表的一种实现，兼具列表特征与自身特性；链表像手拉手的人，只记住前后节点。见 [array](/docs/CS/Algorithms/struct/array.md)、[linked-list](/docs/CS/Algorithms/struct/linked-list.md)、[list](/docs/CS/Algorithms/struct/list.md)。
- 栈与队列：栈像一叠盘子只能顶端取放；队列像排队买票先来先服务。见 [stack](/docs/CS/Algorithms/struct/stack.md)、[queue](/docs/CS/Algorithms/struct/queue.md)。

### Heaps and Priority Queues

堆（heap）是完全二叉树、用数组实现，支撑优先队列：取最值 $O(1)$，插入 / 删除 $O(\log n)$。堆是「用数组存完全二叉树」的典型，也是 Dijkstra、Prim、Huffman 与堆排序共用的底座。见 [heap](/docs/CS/Algorithms/struct/heap.md)。

### Hashing and Probabilistic Structures

哈希表（hash table）支持字典操作 INSERT / DELETE / SEARCH，最坏情况 $\Theta(n)$，期望 $O(1)$。冲突处理（拉链法、开放寻址）依赖链表与数组特性；扩容策略与一致性哈希是分布式场景的关键补充。见 [hash](/docs/CS/Algorithms/struct/hash.md)。

概率型结构用确定性换空间，三者常被混用：

| 结构 | 回答的问题 | 误差特征 |
| :-- | :-- | :-- |
| [BloomFilter](/docs/CS/Algorithms/struct/BloomFilter.md) | 元素见过吗 | 有假阳性、无假阴性 |
| [HyperLogLog](/docs/CS/Algorithms/HyperLogLog.md) | 有多少种不同元素（基数） | 相对误差约 $1.04/\sqrt{m}$ |
| [Count-Min Sketch](/docs/CS/Algorithms/Count_Min_Sketch.md) | 某元素出现多少次 | 单侧高估（只多不少） |

### Trees

树是支撑结构里分支最密的一支：

- 总论与基础：[tree](/docs/CS/Algorithms/tree/tree.md)、[Binary-Tree](/docs/CS/Algorithms/tree/Binary-Tree.md)。
- 平衡与检索：红黑树 [Red-Black-Tree](/docs/CS/Algorithms/tree/Red-Black-Tree.md)、B 树 [B-tree](/docs/CS/Algorithms/tree/B-tree.md) 与 B⁺ 树 [B_Link_Tree](/docs/CS/Algorithms/tree/B_Link_Tree.md)。
- 前缀与区间：Trie [Trie](/docs/CS/Algorithms/tree/Trie.md)、线段树 [Segment-Tree](/docs/CS/Algorithms/tree/Segment-Tree.md)、基数树 [Radix](/docs/CS/Algorithms/tree/Radix.md)、哈夫曼树 [Huffman-Tree](/docs/CS/Algorithms/tree/Huffman-Tree.md)。
- 集合与存储：并查集 [Disjoint_Set](/docs/CS/Algorithms/tree/Disjoint_Set.md)、LSM 树 [LSM](/docs/CS/Algorithms/tree/LSM.md)、后缀树 [Suffix_Tree](/docs/CS/Algorithms/tree/Suffix_Tree.md)。

### Graphs

图（graph）由顶点与边构成：邻接矩阵（数组）适合判连通与矩阵运算但稀疏时费空间，邻接表（链表）省空间但部分操作慢。图论是支撑结构与问题形态的**交汇点**——图既是存储结构，也自带一族问题（连通性、路径、生成树、匹配、流、中心性）；统一由子枢纽 [graph](/docs/CS/Algorithms/graph/graph.md) 组织，具体算法入口列在 [Classic Algorithm Topics](#classic-algorithm-topics) 的「图论」一条。

### Variant Structures

再往外是几种常用变体：[skiplist](/docs/CS/Algorithms/struct/skiplist.md)（有序链表 + 多级索引，用概率平衡替代旋转）、[Fenwick-Tree](/docs/CS/Algorithms/struct/Fenwick-Tree.md)（树状数组，前缀和 / 单点修改 $O(\log n)$）、[MonotonicStack](/docs/CS/Algorithms/struct/MonotonicStack.md)（单调栈，求下一个更大 / 更小元素与滑动窗口最值）。

## Algorithm Design Paradigms

这是「构造方式」轴的展开——同一问题常有多种解法，按**设计思想**归为若干族：

- 枚举（Enumeration）：暴力遍历所有可能，常与剪枝配合。见 [Enumeration](/docs/CS/Algorithms/paradigm/Enumeration.md)。
- 回溯（Backtracking）：在枚举基础上按约束回退搜索。见 [Backtracking](/docs/CS/Algorithms/paradigm/Backtracking.md)。
- 贪心（Greedy）：每步取局部最优，依赖最优子结构与交换论证。见 [Greedy](/docs/CS/Algorithms/paradigm/Greedy.md)。
- 动态规划（Dynamic Programming）：子问题重叠时，每个子问题只算一次并存入表格，避免分治的重复计算。见 [DP](/docs/CS/Algorithms/DP/DP.md) 总纲与分册：[Linear-DP](/docs/CS/Algorithms/DP/Linear-DP.md)（线性与状态机）、[Sequence-DP](/docs/CS/Algorithms/DP/Sequence-DP.md)（LCS / 编辑距离 / LIS）、[Knapsack](/docs/CS/Algorithms/DP/Knapsack.md)（背包四型）、[Tree-DP](/docs/CS/Algorithms/DP/Tree-DP.md)、[Interval-DP](/docs/CS/Algorithms/DP/Interval-DP.md)、[Bitmask-DP](/docs/CS/Algorithms/DP/Bitmask-DP.md)、[Game-DP](/docs/CS/Algorithms/DP/Game-DP.md)、[Probability-DP](/docs/CS/Algorithms/DP/Probability-DP.md)、[Optimization](/docs/CS/Algorithms/DP/Optimization.md)。
- 分治（Divide and Conquer）：分解 → 递归求解 → 合并，常配 Master 定理分析递归式。见 [Divide and Conquer](/docs/CS/Algorithms/paradigm/Divide-and-Conquer.md)。
- 递归（Recursion）：在定义中调用自身，把原问题化为同构但规模更小的子问题。见 [Recursion](/docs/CS/Algorithms/paradigm/Recursion.md)。
- 随机化（Randomized）：引入随机性以简化或加速，以可控错误概率或期望复杂度换最坏情形的确定性。见 [Randomized](/docs/CS/Algorithms/paradigm/Randomized.md)。

### Choosing a Paradigm

拿到题目后，先看这几个信号，再决定往哪族靠：

| 范式 | 什么时候想到它 | 典型代价 | 正确性凭据 |
| :-- | :-- | :-- | :-- |
| 枚举 / 回溯 | 候选空间小，或约束强、能大量剪枝 | 指数 / 阶乘，剪枝后常可接受 | 穷举覆盖完整 + 剪枝不丢解 |
| 贪心 | 每步局部最优，且能证明交换后不更差 | 排序 + 线性扫描 | 交换论证、割性质 / 环性质 |
| 动态规划 | 子问题重叠 + 最优子结构（或计数） | 状态数 × 转移数 | 状态定义、无后效性、归纳 |
| 分治 | 子问题互不相交且可合并 | 依递归式（Master 定理） | 归纳法 + 递归式求解 |
| 随机化 | 最坏输入难对付，或可用概率验证 | 期望时间，或 $(1-\varepsilon)$ 正确 | 概率分析、错误放大 |

几条容易踩的边界：

- **贪心不是「看起来最优」**：必须能证明贪心选择性质；不能证明时，通常退回 DP 或搜索。
- **分治与 DP 的差别在子问题是否重叠**：重叠而不记忆化会指数爆炸（如朴素递归求斐波那契）。
- **随机化要显式管理错误概率**：Monte Carlo 算法必须按需要独立重复，才能把错误率压到目标值（见 [Randomized](/docs/CS/Algorithms/paradigm/Randomized.md)）。

下面几篇不单独构成范式，而是横跨各范式的**分析与编码技巧**：

- 均摊分析（Amortized Analysis）：把偶发的昂贵操作摊到一系列廉价操作上。见 [Amortized](/docs/CS/Algorithms/paradigm/Amortized.md)。
- 双指针（Two Pointers）：用两个游标收缩区间或同向滑动，常配合有序性。见 [Two-Pointers](/docs/CS/Algorithms/paradigm/Two-Pointers.md)。
- 位运算（Bits）：用二进制位直接操作提升效率。见 [Bits](/docs/CS/Algorithms/paradigm/Bits.md)。
- 前缀和 / 差分：区间求和与区间修改的预处理技巧；文本差分（Myers 等）的写法见 [diff](/docs/CS/Algorithms/paradigm/diff.md)。

## Classic Algorithm Topics

按**问题形态**归类的具体算法（与 [Mental Model](#mental-model) 中「问题形态」轴的取值对应）：

- **判定与构造**：[Computability](/docs/CS/Algorithms/Computability.md)（图灵机、可判定性与停机问题）、[NP](/docs/CS/Algorithms/NP.md)（P / NP / NP-complete、归约与 Cook–Levin 定理，$P \neq NP$ 自 1971 年起是理论计算机科学最深的开问题之一）。
- **搜索**：[search](/docs/CS/Algorithms/search.md)（二分、图的 DFS / BFS）。
- **字符串**：[string](/docs/CS/Algorithms/string/string.md)（基础、哈希与 Manacher）、[string-search](/docs/CS/Algorithms/string/string-search.md)（匹配总览与朴素算法），下分 [KMP](/docs/CS/Algorithms/string/KMP.md)、[Rabin-Karp](/docs/CS/Algorithms/string/Rabin-Karp.md)、[Boyer-Moore](/docs/CS/Algorithms/string/Boyer-Moore.md)、[Suffix-Array](/docs/CS/Algorithms/string/Suffix-Array.md)、[Suffix-Automaton](/docs/CS/Algorithms/string/Suffix-Automaton.md)、[Aho-Corasick](/docs/CS/Algorithms/string/Aho-Corasick.md)（多模式匹配）、[Eertree](/docs/CS/Algorithms/string/Eertree.md)（回文树）、[FM-Index](/docs/CS/Algorithms/string/FM-Index.md)（压缩全文索引）；结构侧见 [Trie](/docs/CS/Algorithms/tree/Trie.md)（前缀树）与 [Suffix_Tree](/docs/CS/Algorithms/tree/Suffix_Tree.md)（后缀树）。
- **排序与选择**：[sort](/docs/CS/Algorithms/sort/sort.md)（分类、稳定性、复杂度总表与选型），下分 [Comparison-Sort](/docs/CS/Algorithms/sort/Comparison-Sort.md)（比较排序）、[TimSort](/docs/CS/Algorithms/sort/TimSort.md)（自适应归并）、[Non-Comparison-Sort](/docs/CS/Algorithms/sort/Non-Comparison-Sort.md)（计数 / 基数 / 桶）与 [External-Sort](/docs/CS/Algorithms/sort/External-Sort.md)（外部排序）；选择问题见 [Quick_Select](/docs/CS/Algorithms/sort/Quick_Select.md)（第 $k$ 小与中位数，平均线性时间，BFPRT 给出最坏线性保证）。
- **图论**：子枢纽 [graph](/docs/CS/Algorithms/graph/graph.md)（分类、表示、BFS / DFS 与中心性）之下有 [Topological_Sort](/docs/CS/Algorithms/graph/Topological_Sort.md)（DAG 拓扑排序、AOE 关键路径）、[Tarjan](/docs/CS/Algorithms/graph/Tarjan.md)（一次 DFS 解 SCC、割点、桥与离线 LCA）、[Eulerian_Graph](/docs/CS/Algorithms/graph/Eulerian_Graph.md)（欧拉路判定与 Hierholzer）、[Minimum_Spanning_Tree](/docs/CS/Algorithms/graph/Minimum_Spanning_Tree.md)（Kruskal / Prim 与割、环性质）、[Matching](/docs/CS/Algorithms/graph/Matching.md)（增广路、Hopcroft–Karp、König 定理）、[Network_Flow](/docs/CS/Algorithms/graph/Network_Flow.md)（Ford–Fulkerson、Dinic、最大流最小割、最小费用最大流）；最短路原理见 [Shortest_Path](/docs/CS/Algorithms/graph/Shortest_Path.md)，题解见 [question/Shortest-Path](/docs/CS/Algorithms/question/Shortest-Path.md)；最小树形图见 [Edmonds](/docs/CS/Algorithms/graph/Edmonds.md)，一般图最大匹配见 [Blossom](/docs/CS/Algorithms/graph/Blossom.md)。约束与树查询见 [2-SAT](/docs/CS/Algorithms/graph/2-SAT.md)（二元约束的 SCC 判定）、[Difference_Constraints](/docs/CS/Algorithms/graph/Difference_Constraints.md)（差分约束转最短路判负环）、[LCA](/docs/CS/Algorithms/graph/LCA.md)（倍增 / RMQ / Tarjan 离线）。
- **最优化**：[Linear_Programming](/docs/CS/Algorithms/Linear_Programming.md)（单纯形、对偶、内点法、整数规划松弛）与 [Approximate](/docs/CS/Algorithms/Approximate.md)（近似比、PTAS / FPTAS）；图上的组合最优化（最短路、MST、匹配、流）见上条「图论」。
- **计数与估计**：[PageRank](/docs/CS/Algorithms/PageRank.md)（随机游走平稳分布）、[HyperLogLog](/docs/CS/Algorithms/HyperLogLog.md)（基数估计）、[Count-Min Sketch](/docs/CS/Algorithms/Count_Min_Sketch.md)（数据流频次估计，与基数估计互补）。
- **数论**：[Number_Theory](/docs/CS/Algorithms/Number_Theory.md)（欧几里得算法、筛法、快速幂、模逆元、组合数、CRT、Pollard–Rho）。
- **计算几何**：[Computational_Geometry](/docs/CS/Algorithms/Computational_Geometry.md)（向量、凸包、扫描线、浮点与鲁棒性），进阶算法见 [Rotating_Calipers](/docs/CS/Algorithms/geometry/Rotating_Calipers.md)（凸包直径 / 最小外接矩形）、[Half_Plane_Intersection](/docs/CS/Algorithms/geometry/Half_Plane_Intersection.md)（半平面交与二维线性规划）、[3D_Geometry](/docs/CS/Algorithms/geometry/3D_Geometry.md)（三维凸包、多面体体积、空间划分与鲁棒性）、[Delaunay_Voronoi](/docs/CS/Algorithms/geometry/Delaunay_Voronoi.md)（Delaunay 三角剖分与 Voronoi 图）与 [Robust_Predicates](/docs/CS/Algorithms/geometry/Robust_Predicates.md)（精确 / 自适应谓词、符号扰动与退化处理）。
- **密码学算法**：[Miller-Rabin](/docs/CS/Algorithms/crypto/Miller-Rabin.md)（概率素性测试）、[RSA](/docs/CS/Algorithms/crypto/RSA.md)（大整数分解与公钥加密 / 签名）、[ECC](/docs/CS/Algorithms/crypto/ECC.md)（椭圆曲线离散对数、ECDH / ECDSA / EdDSA）、[Post_Quantum](/docs/CS/Algorithms/crypto/Post_Quantum.md)（格密码、ML-KEM / ML-DSA / SLH-DSA 与迁移）、[Zero_Knowledge](/docs/CS/Algorithms/crypto/Zero_Knowledge.md)（交互式证明、Schnorr、SNARK / STARK 与多项式承诺）。
- **并行与存储模型**：[Parallel_Algorithms](/docs/CS/Algorithms/parallel/Parallel_Algorithms.md)（PRAM、work-span、并行前缀和、并行排序 / 图算法、缓存与 I/O 模型）、[GPU_Algorithms](/docs/CS/Algorithms/parallel/GPU_Algorithms.md)（SIMT、访存合并、占用率、归约 / 扫描 / 排序与稠密 / 稀疏计算）。
- **博弈搜索**：[Algorithmic_Game_Theory](/docs/CS/Algorithms/Algorithmic_Game_Theory.md)（Minimax、α-β 剪枝、PVS、MCTS / UCT）。
- **在线算法**：[Online](/docs/CS/Algorithms/Online.md)（竞争比分析，paging、k-server、负载均衡）。
- **压缩**：[JPEG](/docs/CS/Algorithms/JPEG.md)（色彩空间转换、DCT、量化、游程 / 哈夫曼编码）。

## Beyond Exact Algorithms

[NP](/docs/CS/Algorithms/NP.md) 说明了很多重要问题没有已知多项式精确算法；遇到这种问题，工程上不是只有「放弃」一条路，而是按对精确性、时间和输入可知性的要求分叉：

| 处境 | 常见出路 | 入口 |
| :-- | :-- | :-- |
| 要精确最优，实例规模可控 | 回溯 + 强剪枝、分支限界、SAT / ILP 求解器 | [NP](/docs/CS/Algorithms/NP.md) 的 What to Do With NP-hard Problems、[Backtracking](/docs/CS/Algorithms/paradigm/Backtracking.md) |
| 有一个很小的关键参数 k | 参数化算法：复杂度 $f(k)\cdot n^{O(1)}$ | [NP](/docs/CS/Algorithms/NP.md) |
| 可接受有证明的质量损失 | 近似算法：近似比、PTAS / FPTAS | [Approximate](/docs/CS/Algorithms/Approximate.md) |
| 约束是线性、变量可为连续 | 单纯形、对偶、内点法；松弛后取整 | [Linear_Programming](/docs/CS/Algorithms/Linear_Programming.md) |
| 输入逐步到达、无法预知未来 | 在线算法与竞争比 | [Online](/docs/CS/Algorithms/Online.md) |
| 对弈或搜索树随深度指数爆炸 | Minimax、α-β 剪枝、MCTS / UCT | [Algorithmic_Game_Theory](/docs/CS/Algorithms/Algorithmic_Game_Theory.md) |
| 随机性可以换来效率或验证能力 | Monte Carlo / Las Vegas、错误放大 | [Randomized](/docs/CS/Algorithms/paradigm/Randomized.md) |

这几条路线互相配合：LP 松弛常用于设计近似算法，随机化常用于素性测试与验证，在线算法的竞争比分析则直接对应缓存淘汰等系统策略。

## Algorithms in Systems and Engineering

算法不止于教科书：现实系统中的性能、存储、时延问题都靠专门算法支撑，且常需要在前沿理论之外做工程取舍。`systems/` 收了三类工程向笔记：

- 缓存淘汰：[LRU](/docs/CS/Algorithms/systems/LRU.md) 及其 $O(1)$ 实现（哈希表 + 双向链表）。
- 定时器管理：[TimingWheel](/docs/CS/Algorithms/systems/TimingWheel.md) 以空间换时间，把海量定时器的扫描降到接近 $O(1)$。
- 存储权衡：[The_Five_Minute_Rule](/docs/CS/Algorithms/systems/The_Five_Minute_Rule.md) 给出内存与磁盘 I/O 的经典经验律。

工程选择与理论最优常常不是一回事：**内存层次**让缓存友好的数组遍历击败「渐近更优」的指针结构；**输入在线**让未知未来的请求只能用竞争比评估（见 [Online](/docs/CS/Algorithms/Online.md)）；**近似与概率**用可接受的误差换数量级的内存和延迟（见 [Hashing and Probabilistic Structures](#hashing-and-probabilistic-structures)）。共识算法（Paxos / Raft）属于分布式系统范畴，本域不展开，见 [Distributed](/docs/CS/Distributed/Distributed.md)。

### Page Replacement Algorithms

页面置换决定内存满了之后淘汰哪一页，是操作系统与各级缓存的共同基础（CPU cache、Redis、Buffer Pool、业务缓存），也是「最优化」轴上一个取材于真实系统的完整案例。

| 算法规则                | 优缺点                                                                                                                                |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| OPT                     | 优先淘汰最长时间内不会被访问的页面；缺页率最小、性能最好，但无法实现                                                              |
| FIFO                    | 优先淘汰最先进入内存的页面；实现简单，但性能很差，可能出现 Belady 异常                                                          |
| LRU                     | 优先淘汰最近最久没访问的页面；性能很好，但需要硬件支持、算法开销大。详见 [LRU](/docs/CS/Algorithms/systems/LRU.md)                    |
| CLOCK (NRU)             | 循环扫描，第一轮淘汰访问位=0 的页面并把扫过的访问位置 1；若没选中则第二轮再扫。实现简单、开销小，但未考虑页面是否被修改过          |
| 改进型 CLOCK (改进型 NRU) | 以（访问位，修改位）表述：第一轮淘汰 (0,0)，第二轮淘汰 (0,1) 并把扫过的访问位置 0，第三轮淘汰 (0,0)，第四轮淘汰 (0,1)。开销较小、性能也不错 |

## Problems and Practice

把算法落到题目里才能内化。`question/` 目录收录典型题解，按范式配套阅读效果最好：

| 范式 | 对应题解 |
| :-- | :-- |
| 递归 / 分治 | 汉诺塔 [Hanoi](/docs/CS/Algorithms/question/Hanoi.md) |
| 回溯 | N 皇后 [N-Queens](/docs/CS/Algorithms/question/N-Queens.md) |
| 动态规划 | 动态规划题集 [Dynamic-Programming](/docs/CS/Algorithms/question/Dynamic-Programming.md) |
| 图与最短路 | 最短路 [Shortest-Path](/docs/CS/Algorithms/question/Shortest-Path.md) |

常用在线评测：

- [洛谷](https://luogu.com.cn)
- [LibreOJ](https://loj.ac)
- [Codeforces](https://codeforces.com)
- [POJ](https://poj.org)
- [HDU](https://acm.hdu.edu.cn)
- [ZOJ](https://acm.zju.edu.cn)

## How to Read This Subtree

这棵树不要求顺序读完，按来路选一条线：

| 来路 | 路线 | 读完能回答 |
| :-- | :-- | :-- |
| 系统补基础 | [Algorithm Analysis](#algorithm-analysis) → [Data Structures](#data-structures) → [Algorithm Design Paradigms](#algorithm-design-paradigms) → [Classic Algorithm Topics](#classic-algorithm-topics) | 一个算法怎么分析、怎么设计、归到哪类问题 |
| 刷题 / 面试 | [Enumeration](/docs/CS/Algorithms/paradigm/Enumeration.md) → [Backtracking](/docs/CS/Algorithms/paradigm/Backtracking.md) → [Two-Pointers](/docs/CS/Algorithms/paradigm/Two-Pointers.md) → [DP](/docs/CS/Algorithms/DP/DP.md) → [search](/docs/CS/Algorithms/search.md) → [sort](/docs/CS/Algorithms/sort/sort.md) → [graph](/docs/CS/Algorithms/graph/graph.md) → [question/Dynamic-Programming](/docs/CS/Algorithms/question/Dynamic-Programming.md) | 常见题型的模板与套路 |
| 后端 / 系统 | [LRU](/docs/CS/Algorithms/systems/LRU.md) → [TimingWheel](/docs/CS/Algorithms/systems/TimingWheel.md) → [The_Five_Minute_Rule](/docs/CS/Algorithms/systems/The_Five_Minute_Rule.md) → [Count-Min Sketch](/docs/CS/Algorithms/Count_Min_Sketch.md) → [HyperLogLog](/docs/CS/Algorithms/HyperLogLog.md) → [Online](/docs/CS/Algorithms/Online.md) | 系统里那些「近似最优决策」的算法底子 |
| 理论 / 研究 | [Computability](/docs/CS/Algorithms/Computability.md) → [NP](/docs/CS/Algorithms/NP.md) → [Approximate](/docs/CS/Algorithms/Approximate.md) → [Linear_Programming](/docs/CS/Algorithms/Linear_Programming.md) → [Online](/docs/CS/Algorithms/Online.md) → [Algorithmic_Game_Theory](/docs/CS/Algorithms/Algorithmic_Game_Theory.md) | 可计算与难解性的边界，以及 NP-hard 之后怎么办 |
| 字符串 / 压缩 | [string](/docs/CS/Algorithms/string/string.md) → [string-search](/docs/CS/Algorithms/string/string-search.md) → [Trie](/docs/CS/Algorithms/tree/Trie.md) / [Suffix_Tree](/docs/CS/Algorithms/tree/Suffix_Tree.md) → [Huffman-Tree](/docs/CS/Algorithms/tree/Huffman-Tree.md) → [JPEG](/docs/CS/Algorithms/JPEG.md) | 文本匹配与熵编码的算法链路 |

每篇笔记末尾的 `## Links` 是回链与横向对照，读完任一篇都可以顺着走。

## Subtree Organization

几条维护约定，改这棵树之前先看：

- **`docs/CS/Algorithms/Algorithms.md` 是本子树唯一枢纽**：根目录专题与各子目录的新笔记，必须回本页挂入口；子目录的细节由子枢纽 [graph](/docs/CS/Algorithms/graph/graph.md)（图论）承接。
- 目录分工：`struct/`（数据结构及其变体）、`tree/`、`graph/`、`paradigm/`（设计范式与技巧）、`DP/`、`sort/`、`string/`、`systems/`（工程向专题）、`question/`（题解）；`_archive/` 只留存历史，不作阅读入口。
- 同一结论只在归属分册展开；本页引用结论时只给一句 + 链接，避免改一处要同步多处。
- 本域是理论与工程并重的算法知识，不绑定某一版本的源码基线；参考教材列在文末 References。

## Open Gaps

本子树还没有独立成页、或仅有零散提及的方向：

- **字符串进阶结构**：Aho–Corasick、后缀自动机、回文树与 FM-index 已分别成页 [Aho-Corasick](/docs/CS/Algorithms/string/Aho-Corasick.md)、[Suffix-Automaton](/docs/CS/Algorithms/string/Suffix-Automaton.md)、[Eertree](/docs/CS/Algorithms/string/Eertree.md)、[FM-Index](/docs/CS/Algorithms/string/FM-Index.md)；r-index 与压缩后缀结构的最新工程变体尚无独立页。
- **图论进阶**：2-SAT、差分约束、LCA、最小树形图与一般图最大匹配已分别成页 [2-SAT](/docs/CS/Algorithms/graph/2-SAT.md)、[Difference_Constraints](/docs/CS/Algorithms/graph/Difference_Constraints.md)、[LCA](/docs/CS/Algorithms/graph/LCA.md)、[Edmonds](/docs/CS/Algorithms/graph/Edmonds.md)、[Blossom](/docs/CS/Algorithms/graph/Blossom.md)；带权 blossom 与动态图算法尚无独立页。
- **计算几何**：旋转卡壳、半平面交、三维几何、Delaunay / Voronoi 与鲁棒几何谓词已分别成页 [Rotating_Calipers](/docs/CS/Algorithms/geometry/Rotating_Calipers.md)、[Half_Plane_Intersection](/docs/CS/Algorithms/geometry/Half_Plane_Intersection.md)、[3D_Geometry](/docs/CS/Algorithms/geometry/3D_Geometry.md)、[Delaunay_Voronoi](/docs/CS/Algorithms/geometry/Delaunay_Voronoi.md)、[Robust_Predicates](/docs/CS/Algorithms/geometry/Robust_Predicates.md)；约束 Delaunay 网格生成与动态几何结构仍可继续深入。
- **密码学与数论**：Miller–Rabin、RSA、ECC、后量子密码与零知识证明已见 [crypto](/docs/CS/Algorithms/crypto/Miller-Rabin.md) 子树（含 [Zero_Knowledge](/docs/CS/Algorithms/crypto/Zero_Knowledge.md)）；更多承诺方案与 zkVM 工程细节可继续补充。
- **最优化三页的案例深度**：[Linear_Programming](/docs/CS/Algorithms/Linear_Programming.md)、[Approximate](/docs/CS/Algorithms/Approximate.md)、[Online](/docs/CS/Algorithms/Online.md) 已补足原理与经典结论，后续可继续补真实求解器建模案例与竞赛题单。
- **并行算法与资源模型**：[Parallel_Algorithms](/docs/CS/Algorithms/parallel/Parallel_Algorithms.md) 已补 PRAM、work-span、并行前缀和与缓存 / I/O 模型，[GPU_Algorithms](/docs/CS/Algorithms/parallel/GPU_Algorithms.md) 已补 SIMT、访存、原语、稠密与稀疏计算；分布式图计算框架的工程案例仍可继续扩展。

## Links

- [Computer Organization](/docs/CS/CO/CO.md)
- [Operating Systems](/docs/CS/OS/OS.md)
- [Compiler](/docs/CS/Compiler/Compiler.md)
- [Mathematics](/docs/Mathematics/Mathematics.md)
- [Security](/docs/CS/Security/Security.md)

## References

1. Wirth, N. *Algorithms + Data Structures = Programs*.
2. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.).
3. Anany, L. *Introduction to The Design and Analysis of Algorithms* (3rd ed.).
4. Sedgewick, R. & Wayne, K. *Algorithms* (4th ed.).
5. Weiss, M. A. *Data Structures and Algorithm Analysis in C*.
6. Aho, A. V. et al. *The Design and Analysis of Computer Algorithms*.