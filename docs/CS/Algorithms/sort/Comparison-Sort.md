## Introduction

**比较排序**（comparison sort）只通过比较元素之间的键值来决定顺序。它的统一模型是**决策树**：叶子对应一种排列，$n$ 个元素有 $n!$ 种可能顺序，高度为 $h$ 的二叉树至多有 $2^h$ 个叶子，因此

$$
2^h \ge n! \;\Longrightarrow\; h \ge \log_2(n!) = \Omega(n\log n).
$$

也就是说，任何基于比较的排序在最坏情况下都需要 $\Omega(n\log n)$ 次比较；归并排序与堆排序在最坏情况下达到这个下界，因而在渐近意义下最优。快速排序平均达到 $O(n\log n)$，但最坏情况会退化。

比较排序的常见区分维度：**时间复杂度**（最好 / 平均 / 最坏）、**空间**（是否原地）、**稳定性**（相等键值是否保持相对顺序）、**自适应性**（输入接近有序时是否更快）。定义与整体分类见 [sort](/docs/CS/Algorithms/sort/sort.md)。

## Bubble Sort

冒泡排序反复比较相邻元素，若顺序错误就交换，每一轮把当前未排序部分的最大元素「冒泡」到末尾。加入 `swapped` 标记后，若某一轮没有发生交换即可提前结束：

```java
void bubbleSort(int[] a) {
    for (int i = 0; i < a.length - 1; i++) {
        boolean swapped = false;
        for (int j = 0; j < a.length - 1 - i; j++) {
            if (a[j] > a[j + 1]) {
                int t = a[j]; a[j] = a[j + 1]; a[j + 1] = t;
                swapped = true;
            }
        }
        if (!swapped) break;
    }
}
```

- 最好情况（已有序）：$O(n)$ 次比较；平均 / 最坏 $O(n^2)$，原地 $O(1)$。
- 稳定：相等时不交换。
- 实际价值主要是教学与「检测输入是否已排序」；工程上通常用插入排序替代。

## Selection Sort

选择排序每轮从未排序部分选出最小元素，与未排序部分的首位交换：

- 第 $i$ 轮找到剩余最小项，与第 $i$ 个位置交换；
- 共约 $N^2/2$ 次比较、$N-1$ 次交换。

特点：

- 时间恒为 $O(n^2)$，**对输入不敏感**（已有序也要比较同样多次）。
- 交换次数最少（线性级），适合元素很大、移动代价高而键值比较便宜的场合。
- **不稳定**：交换可能跨越相等元素；例如 `[2a, 2b, 1]` 第一轮把 1 与 2a 交换，2a 跑到了 2b 后面。

## Insertion Sort

插入排序维护一个已排序的前缀，每轮取下一个元素，在已排序部分中找到插入位置并后移元素：

```java
void insertionSort(int[] a) {
    for (int i = 1; i < a.length; i++) {
        int x = a[i], j = i - 1;
        for (; j >= 0 && a[j] > x; j--) a[j + 1] = a[j];
        a[j + 1] = x;
    }
}
```

- 最好情况（已有序）：$N-1$ 次比较、0 次交换，$O(n)$；平均约 $N^2/4$ 次比较与移动；最坏 $O(n^2)$。
- 稳定（只在严格大于时后移）；原地 $O(1)$。
- 交换 / 移动次数等于逆序对数量，因此**具有自适应性**，也常作为快速排序、TimSort 在小数组上的收尾算法。

## Shell Sort

希尔排序（diminishing increment sort）是插入排序的推广：先按较大间隔（gap）对子序列做插入排序，逐步缩小 gap，最后一步 gap=1 退化为普通插入排序。

- 大 gap 让元素可以跨越较远距离移动，提前消除大量逆序对；
- 最后一轮 gap=1 时数组已经「几乎有序」，插入排序接近线性。
- 时间复杂度依赖 gap 序列：朴素取 $n/2, n/4,\dots$ 最坏可到 $O(n^2)$；Knuth 的 $3h+1$ 序列最坏 $O(n^{3/2})$，Hibbard 序列 $O(n^{3/2})$ 等，尚无统一的 $O(n\log n)$ 证明。
- 原地 $O(1)$，**不稳定**（相同元素可能在不同 gap 的子序列中交换）。

## Heap Sort

堆排序把数组看作完全二叉树（大根堆 / 小根堆），利用堆的「堆顶为最值」性质反复取最值：

1. **建堆**：从最后一个非叶节点向前做下沉（sift-down），时间 $O(n)$；
2. **排序**：重复把堆顶与当前末尾交换、堆大小减一、对新堆顶下沉，共 $n-1$ 轮，每轮 $O(\log n)$。

总时间 $O(n\log n)$（最好、平均、最坏均相同），原地 $O(1)$，**不稳定**。堆维护与 `PriorityQueue` 的细节见 [heap](/docs/CS/Algorithms/struct/heap.md)。

## Merge Sort

归并排序是分治的典型应用：把数组分成两半，递归排序，再线性合并两个有序段。

- 时间稳定 $O(n\log n)$；自顶向下约 $\frac12 N\lg N$ 到 $N\lg N$ 次比较。
- 空间需要 $O(n)$ 辅助数组（原地归并可以做到 $O(1)$ 额外空间但实现复杂、常数大）。
- **稳定**：合并时相等元素优先取左半段。
- 自底向上版先归并长度 1 的段，再 2、4、8……，无需递归，适合链表排序与外部排序。

```java
void mergeSort(int[] a, int[] aux, int lo, int hi) {
    if (lo >= hi) return;
    int mid = lo + (hi - lo) / 2;
    mergeSort(a, aux, lo, mid);
    mergeSort(a, aux, mid + 1, hi);
    int i = lo, j = mid + 1;
    for (int k = lo; k <= hi; k++) aux[k] = a[k];
    for (int k = lo; k <= hi; k++) {
        if (i > mid) a[k] = aux[j++];
        else if (j > hi) a[k] = aux[i++];
        else if (aux[j] < aux[i]) a[k] = aux[j++];
        else a[k] = aux[i++];
    }
}
```

## Quick Sort

快速排序同样是分治：选一个枢轴（pivot），把数组划分为「小于等于枢轴」与「大于枢轴」两部分，再递归处理两侧。与归并不同，快排的划分是原地进行的，递归前不需要合并。

**划分（partition）**：以最后一个元素为枢轴（Lomuto 划分），维护 `i` 指向已确认小于枢轴区的末尾：

```java
int partition(int[] a, int lo, int hi) {
    int pivot = a[hi];
    int i = lo - 1;
    for (int j = lo; j < hi; j++) {
        if (a[j] <= pivot) {
            i++;
            int t = a[i]; a[i] = a[j]; a[j] = t;
        }
    }
    int t = a[i + 1]; a[i + 1] = a[hi]; a[hi] = t;
    return i + 1;
}

void quickSort(int[] a, int lo, int hi) {
    if (lo >= hi) return;
    int p = partition(a, lo, hi);
    quickSort(a, lo, p - 1);
    quickSort(a, p + 1, hi);
}
```

**性能与优化**：

- 平均 $O(n\log n)$；最坏 $O(n^2)$（已有序且每次取端点作枢轴，或大量重复元素）。
- 原地划分，额外空间为递归栈 $O(\log n)$（最坏 $O(n)$，可先递归较短一侧把栈控制在 $O(\log n)$）；**不稳定**。
- **枢轴选择**：随机枢轴使期望时间 $O(n\log n)$ 且不依赖输入分布；`median-of-three` 取首、中、尾三者的中位数，能缓解已排序输入；三数取中配合小区间切换插入排序是工程常用组合。
- **重复元素**：Lomuto 划分对全相等数组会退化为 $O(n^2)$；改用 **三路划分**（`< pivot`、`= pivot`、`> pivot`，Dutch national flag）可把相等段一次跳过。
- **小区间优化**：当子数组长度小于阈值（如 16）时改用插入排序，减少递归与函数调用开销。

## Comparison Summary

| 算法 | 最好 | 平均 | 最坏 | 空间 | 稳定 | 自适应 | 备注 |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| 冒泡 | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | 是 | 是（提前终止） | 教学 / 检测有序 |
| 选择 | $O(n^2)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | 否 | 否 | 交换次数最少 |
| 插入 | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | 是 | 是 | 小数组 / 近乎有序 |
| 希尔 | $O(n\log n)$ 依序列 | 依 gap 序列 | $O(n^{3/2})$ 等 | $O(1)$ | 否 | 是 | 性能取决于增量序列 |
| 堆 | $O(n\log n)$ | $O(n\log n)$ | $O(n\log n)$ | $O(1)$ | 否 | 否 | 最坏保证 + 原地 |
| 归并 | $O(n\log n)$ | $O(n\log n)$ | $O(n\log n)$ | $O(n)$ | 是 | 否 | 稳定、外部排序基础 |
| 快速 | $O(n\log n)$ | $O(n\log n)$ | $O(n^2)$ | $O(\log n)$ 栈 | 否 | 弱 | 工程最快之一，需随机化 / 三路划分 |
| TimSort | $O(n)$ | $O(n\log n)$ | $O(n\log n)$ | $O(n)$ | 是 | 是 | 工业实现，见 [TimSort](/docs/CS/Algorithms/sort/TimSort.md) |

实际工程选择：

- 小数组或几乎有序：插入排序；
- 需要稳定、或对象较大需要搬移指针：归并排序 / TimSort；
- 需要原地且最坏有保证：堆排序；
- 一般内存数组追求平均性能、且能接受最坏退化或做好随机化：快速排序。

## Links

- [sort](/docs/CS/Algorithms/sort/sort.md)
- [TimSort](/docs/CS/Algorithms/sort/TimSort.md)
- [Non-Comparison-Sort](/docs/CS/Algorithms/sort/Non-Comparison-Sort.md)
- [Quick_Select](/docs/CS/Algorithms/sort/Quick_Select.md)
- [Divide and Conquer](/docs/CS/Algorithms/paradigm/Divide-and-Conquer.md)
- [heap](/docs/CS/Algorithms/struct/heap.md)

## References

1. Sedgewick, R. & Wayne, K. *Algorithms* (4th ed.), Ch. 2.
2. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 7–8.
3. Knuth, D. E. *The Art of Computer Programming, Vol. 3: Sorting and Searching*.