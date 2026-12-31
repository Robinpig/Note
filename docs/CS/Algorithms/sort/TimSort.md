## Introduction

Timsort 由 Python 核心开发者 Tim Peters 于 2002 年设计，并应用于 Python 语言的 `list.sort` / `sorted`；后来 Java（对象数组排序）等也采用了 Timsort 或它的变体。它结合了插入排序和归并排序的优点，针对数据中已有的有序性做了精确优化，尤其适合包含大量部分有序子序列的数据集。

整体流程分三步：

1. **识别 Run**：从左到右扫描数组，识别出有序连续子序列（Run）；
2. **扩展 Run**：若 Run 长度小于 `MIN_RUN`，用二分插入排序把它扩展到 `MIN_RUN`；
3. **归并 Run**：用栈维护已识别的 Run，按不平衡约束合并成更大的有序段。

## Runs

Timsort 会从左向右扫描数组：

- **升序 Run**：如果后一个元素大于等于前一个元素，继续扩展；
- **降序 Run**：如果后一个元素小于前一个元素，继续扩展，随后把该 Run 反转为升序。

为了提高小规模数据的排序效率，引入最小 Run 长度 `MIN_RUN`，其值根据数组长度动态计算，通常在 32 到 64 之间（常见做法是取 `n` 的二进制最高位附近值，并保证不超过剩余长度）：

- Run 长度大于等于 `MIN_RUN`：直接压栈；
- Run 长度小于 `MIN_RUN`：使用二分插入排序把后续元素插入到该 Run，直到长度达到 `MIN_RUN`（或到达数组末尾），再压栈。

## Run Stack and Merging

Timsort 用**栈**管理已经识别出的有序 Run，并通过两条约束控制合并，目标是在合并时保持栈中 Run 长度的平衡：

设栈顶三个 Run 从顶到底为 $X, Y, Z$（长度分别为 $|X|, |Y|, |Z|$），需要满足：

- $|Z| > |Y| + |X|$；
- $|Y| > |X|$。

若不满足，就把 $Y$ 与 $X$ 或 $Z$ 中较短者合并，然后再次检查，直到满足约束（或栈中只剩两个 Run）再继续扫描新 Run。这样做避免了「长 Run 与极长 Run 反复合并」导致的退化。

Timsort 是**稳定**排序：合并时只会合并相邻的连续 Run，且相等元素优先取左侧 Run 的元素，因此相同元素的相对顺序保持不变；不会直接合并非相邻 Run（那可能打乱相等元素顺序）。

## Merge Optimization

归并两个长度悬殊的 Run 时，不必搬动全部元素：

1. **确定插入点**：用二分查找找到第二个 Run 的第一个元素在第一个 Run 中的插入位置，以及第一个 Run 的最后一个元素在第二个 Run 中的插入位置，只归并真正重叠的区间；
2. **临时缓冲区**：把较短的一个 Run 复制到临时缓冲区，再从后往前（或从前往后）合并回原数组，减少内存移动次数；
3. **加速模式（Galloping Mode）**：当一侧 Run 中连续有大量元素小于另一侧当前元素时，逐元素比较浪费；于是用**指数查找**（步长 $1,2,4,8,\dots$）定位目标元素所在区间，再在区间内二分查找，把整段连续元素一次性搬到结果中。

加速模式维护阈值 `Min_Gallop`（常用默认 7）：

- 当连续多次从同一 Run 取元素时，`Min_Gallop` 减 1，鼓励继续加速；
- 当频繁在两个 Run 之间切换时，`Min_Gallop` 加 1，退回普通归并。

这样在部分有序或高度有序的数据上，加速模式让性能接近 $O(n)$；在随机数据上则逐渐回到普通归并，保持 $O(n\log n)$ 的最坏复杂度。

## Complexity and Properties

- 最优情况：$O(n)$。当数据已经有序或近似有序时，识别出的 Run 长度接近 $n$，几乎无需归并。
- 最坏情况：$O(n\log n)$。数据完全无序时每个 Run 很短，需要 $O(\log n)$ 层归并，每层 $O(n)$。
- 空间：$O(n)$（临时缓冲区与 Run 栈；栈长度至多 $O(\log n)$）。
- 稳定：是。
- 自适应：是，对已有有序段敏感。

Timsort 的工程意义在于：真实业务数据往往由多段局部有序数据拼接而成（日志按时间分块、数据库按分片合并等），识别 Run 比单纯做一次快排更贴合这种分布。

## Links

- [sort](/docs/CS/Algorithms/sort/sort.md)
- [Comparison-Sort](/docs/CS/Algorithms/sort/Comparison-Sort.md)
- [Merge Sort](/docs/CS/Algorithms/paradigm/Divide-and-Conquer.md)
- [External-Sort](/docs/CS/Algorithms/sort/External-Sort.md)

## References

1. Peters, T. *Timsort* (Python source implementation, 2002).
2. [Timsort - Wikipedia](https://en.wikipedia.org/wiki/Timsort)
3. Sedgewick, R. & Wayne, K. *Algorithms* (4th ed.), Ch. 2.