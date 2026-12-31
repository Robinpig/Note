## Introduction

排序（sorting）是将一个对象序列重新排列成某种逻辑顺序的过程。计算机系统与用户程序都大量依赖排序：数据库的 `ORDER BY`、日志归并、任务调度、Top-K 统计乃至编译器符号表，都以排序或其变体为底层操作。

排序算法粗略分为两类：**比较排序**（只通过元素间比较确定顺序，最坏需要 $\Omega(n\log n)$ 次比较）与**非比较排序**（利用键值结构，如整数范围、位数或分布，可达到线性时间）。另一条重要分界线是**内部排序**与**外部排序**：前者数据全部在主存中完成排序，后者数据量超过内存，需要在磁盘 / 磁带上分块排序再归并。

本页是排序子树的入口：先给分类维度、统一复杂度表与选型建议，细节分别展开在比较排序、非比较排序、TimSort 与外部排序子册中。

## Classification

排序算法通常按以下维度分类：

- **按是否基于比较**：比较排序（冒泡、选择、插入、希尔、堆、归并、快速）与非比较排序（计数、基数、桶）。比较排序不依赖键的类型，具有通用性；非比较排序需要前提条件，但可突破 $\Omega(n\log n)$ 比较下界。
- **按比较次数 / 交换次数**：比较次数决定比较排序的理论下界；交换（或移动）次数影响对象很大、移动昂贵的场景（选择排序交换次数最少）。
- **按内存使用**：**原地（in-place）** 排序只需 $O(1)$ 或 $O(\log n)$ 的辅助空间（如堆排序、希尔排序、快速排序的递归栈）；归并排序、计数排序等需要与 $n$ 相关的额外空间。
- **按递归方式**：递归（快速、归并）、非递归（选择、插入、冒泡）或两者皆可（归并可写成自底向上、快排可显式栈）。
- **按稳定性**：**稳定排序**保持相等键值元素的相对顺序；不稳定算法包括选择、堆、快速、希尔等。按多个键排序、数据库分页去重等场景对稳定性敏感。
- **按自适应性**：自适应排序在输入已部分有序时更快（插入排序、Timsort、归并排序的某些实现），非自适应算法（选择排序、堆排序）对输入预排序不敏感。
- **按存储介质**：内部排序 vs 外部排序（见 [External-Sort](/docs/CS/Algorithms/sort/External-Sort.md)）。

## Complexity Overview

| 算法 | 平均时间 | 最坏时间 | 最好时间 | 空间 | 稳定 | 备注 |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| 冒泡排序 | $O(n^2)$ | $O(n^2)$ | $O(n)$ | $O(1)$ | 是 | 可提前终止检测有序 |
| 选择排序 | $O(n^2)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | 否 | 交换次数最少，输入不敏感 |
| 插入排序 | $O(n^2)$ | $O(n^2)$ | $O(n)$ | $O(1)$ | 是 | 近乎有序时接近线性 |
| 希尔排序 | 取决于 gap 序列 | 取决于 gap 序列 | 取决于 gap 序列 | $O(1)$ | 否 | 最低可达 $O(n^{3/2})$ 等 |
| 堆排序 | $O(n\log n)$ | $O(n\log n)$ | $O(n\log n)$ | $O(1)$ | 否 | 最坏保证 + 原地 |
| 归并排序 | $O(n\log n)$ | $O(n\log n)$ | $O(n\log n)$ | $O(n)$ | 是 | 稳定，适合链表 / 外部排序 |
| 快速排序 | $O(n\log n)$ | $O(n^2)$ | $O(n\log n)$ | $O(\log n)$ 栈 | 否 | 平均最快，需处理枢轴与重复元素 |
| TimSort | $O(n\log n)$ | $O(n\log n)$ | $O(n)$ | $O(n)$ | 是 | 识别有序 Run，工业实现 |
| 计数排序 | $O(n+k)$ | $O(n+k)$ | $O(n+k)$ | $O(n+k)$ | 是 | 整数键，$k$ 为值域大小 |
| 基数排序 | $O(d(n+b))$ | $O(d(n+b))$ | $O(d(n+b))$ | $O(n+b)$ | 是 | 按位稳定排序，$d$ 为位数、$b$ 为进制 |
| 桶排序 | 期望 $O(n)$ | $O(n^2)$ | $O(n)$ | $O(n+k)$ | 取决于桶内排序 | 依赖均匀分布假设 |

> 上表按常见教材与工程实现口径整理；快速排序最坏空间可通过先递归短区间控制在 $O(\log n)$，归并排序也有原地变体但常数较大。希尔排序的最坏复杂度取决于增量序列，不能笼统写成 $O(n\log n)$。

## Comparison vs Non-Comparison

**比较排序的下界**：任何只通过比较决定顺序的算法，其决策树至少有 $n!$ 个叶子，因此最坏比较次数至少为 $\Omega(n\log n)$。归并排序与堆排序在最坏情况下达到该下界，是渐近最优的比较排序。

**非比较排序的前提**：

- 计数排序需要整数键且值域 $k$ 较小，时间为 $O(n+k)$；
- 基数排序按键的位逐轮稳定排序，时间为 $O(d(n+b))$；
- 桶排序假设键值近似均匀分布，平均 $O(n)$，最坏 $O(n^2)$。

它们不是「违背了 $\Omega(n\log n)$ 下界」，而是使用了比较之外的信息（键的数值、位、分布），因此下界定理不适用。

## Selection Problem

排序的一个直接应用是**选择问题**：给定 $n$ 个元素，求第 $k$ 大（或第 $k$ 小）。可以先排序再取第 $k$ 个，时间 $O(n\log n)$；但更优的做法是快速选择（平均 $O(n)$）或 BFPRT（最坏 $O(n)$），见 [Quick_Select](/docs/CS/Algorithms/sort/Quick_Select.md)。

## Reading Map

- **比较排序详细展开**（冒泡 / 选择 / 插入 / 希尔 / 堆 / 归并 / 快速）：[Comparison-Sort](/docs/CS/Algorithms/sort/Comparison-Sort.md)
- **Timsort**（Run、归并栈约束、galloping mode）：[TimSort](/docs/CS/Algorithms/sort/TimSort.md)
- **非比较排序**（计数 / 基数 / 桶）：[Non-Comparison-Sort](/docs/CS/Algorithms/sort/Non-Comparison-Sort.md)
- **外部排序**（run 生成、多路归并、败者树、I/O 复杂度）：[External-Sort](/docs/CS/Algorithms/sort/External-Sort.md)
- **选择算法**：[Quick_Select](/docs/CS/Algorithms/sort/Quick_Select.md)

## Practical Selection

- 小数组（$n \lesssim 16$）或近乎有序：插入排序。
- 需要稳定、或对对象数组只搬移引用：归并排序 / TimSort。
- 需要原地且最坏 $O(n\log n)$ 有保证：堆排序。
- 一般内存数组追求平均性能：快速排序（随机枢轴、三数取中、三路划分、小区间插入排序）。
- 键为小范围整数：计数排序；固定宽度整数：基数排序；均匀分布实数：桶排序。
- 数据超过内存：外部排序，优先增大初始 run 与归并路数，减少 I/O 趟数。

## Others

**煎饼排序（Pancake Flipping）**：每次只能翻转前缀的排序问题，求将序列排好所需的最少翻转次数是 NP-hard 的，见 [Pancake Flipping is Hard](https://arxiv.org/pdf/1111.0434v1.pdf)。它是「操作受限排序」的代表，说明改变操作模型后排序问题的复杂度会完全不同。

## Links

- [数据结构](/docs/CS/Algorithms/Algorithms.md?id=data-structures)
- [复杂度分析](/docs/CS/Algorithms/Algorithms.md?id=algorithm-analysis)
- [Quick_Select](/docs/CS/Algorithms/sort/Quick_Select.md)
- [Comparison-Sort](/docs/CS/Algorithms/sort/Comparison-Sort.md)
- [Non-Comparison-Sort](/docs/CS/Algorithms/sort/Non-Comparison-Sort.md)
- [External-Sort](/docs/CS/Algorithms/sort/External-Sort.md)

## References

1. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 7–8.
2. Sedgewick, R. & Wayne, K. *Algorithms* (4th ed.), Ch. 2.
3. Knuth, D. E. *The Art of Computer Programming, Vol. 3: Sorting and Searching*.
4. [AlphaSort: A RISC Machine Sort](https://courses.cs.washington.edu/courses/cse590q/05wi/paper/p233-nyberg.pdf)