## Introduction

非比较排序不通过元素之间的两两比较确定顺序，而是利用**键值的结构**（整数的范围、位数、桶划分等）来直接定位元素。它们绕开了比较排序的 $\Omega(n\log n)$ 下界，在满足前提时可以做到线性时间；代价是适用条件更窄，且通常需要 $O(n+k)$ 的额外空间。

本页覆盖三种经典非比较排序：计数排序、基数排序、桶排序；比较排序见 [Comparison-Sort](/docs/CS/Algorithms/sort/Comparison-Sort.md)，总览见 [sort](/docs/CS/Algorithms/sort/sort.md)。

## Counting Sort

计数排序要求待排序键是**范围较小的整数**（例如 $0 \le a_i \le k$）。做法：

1. 统计每个键值出现次数 `cnt[x]`；
2. 对 `cnt` 求前缀和，得到每个键值在结果数组中的结束位置；
3. **从后向前**扫描原数组，把元素放到结果数组的对应位置并递减计数，从而保证稳定性。

```java
int[] countingSort(int[] a, int k) {       // 假设 0 <= a[i] <= k
    int[] cnt = new int[k + 1];
    for (int x : a) cnt[x]++;
    for (int i = 1; i <= k; i++) cnt[i] += cnt[i - 1];
    int[] out = new int[a.length];
    for (int i = a.length - 1; i >= 0; i--) {
        out[--cnt[a[i]]] = a[i];           // 从后向前填充，保证稳定
    }
    return out;
}
```

- 时间 $O(n+k)$，空间 $O(n+k)$；当 $k=O(n)$ 时为线性时间。
- **稳定**（从后向前填充是关键；若从前往后，相等元素顺序会反转）。
- 键值可能为负数时先整体加上偏移量；键值范围过大（如 $k \gg n$）时空间浪费严重，应改用比较排序或基数排序。

## Radix Sort

基数排序按**位（digit）** 逐轮排序。以十进制为例：先按个位排序，再按十位、百位……直到最高位。由于每一轮都使用**稳定**排序，低位已经排好的顺序会在高位相同时被保留。

```text
// LSD Radix Sort，b 为进制（如 10 或 256）
for d = 0 to maxDigits - 1:
    stableCountingSort by digit d
```

- 若每一轮用计数排序，每轮 $O(n+b)$，共 $d$ 轮，时间 $O(d(n+b))$；固定进制下 $d \approx \log_b V$（$V$ 为最大键值），当 $d$ 较小时接近线性。
- 空间 $O(n+b)$，**稳定**。
- **LSD（最低位优先）** 适合等长定长编码的整数 / 字符串；变长字符串常用 MSD（最高位优先）配合递归分桶。
- 基数排序依赖具体数据类型与位提取方式，通用性不如比较排序；但固定宽度整数、IP 地址、大整数排序中性能很好。

## Bucket Sort

桶排序假设输入在某个区间上**近似均匀分布**：

1. 把键值域划分为 $k$ 个桶；
2. 把每个元素放入对应桶；
3. 对每个非空桶内部排序（可用插入排序或递归桶排序）；
4. 按桶顺序依次连接。

- 若元素均匀分布，每个桶平均 $O(1)$ 个元素，总期望时间 $O(n)$；最坏情况所有元素落入同一个桶，退化为 $O(n^2)$。
- 空间 $O(n+k)$；稳定与否取决于桶内使用的排序算法与合并顺序（常见实现用稳定排序且按原顺序入桶则稳定）。
- 关键在于桶函数与数据分布匹配：分布严重偏斜时应改用其他排序或自适应分桶。

## Comparison and Selection

| 算法 | 适用前提 | 时间 | 空间 | 稳定 | 结论 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| 计数排序 | 整数键，范围 $0..k$ 小 | $O(n+k)$ | $O(n+k)$ | 是 | $k=O(n)$ 时线性 |
| 基数排序 | 定长整数 / 字符串，可提取位 | $O(d(n+b))$ | $O(n+b)$ | 是 | 按位稳定排序 |
| 桶排序 | 键值近似均匀分布 | 期望 $O(n)$，最坏 $O(n^2)$ | $O(n+k)$ | 取决于桶内排序 | 分布敏感 |

选择建议：

- 键是小范围整数且需要稳定：计数排序；
- 键是固定宽度整数（如 32 位整数）且数据量大：基数排序；
- 浮点数 / 均匀分布的实数：桶排序；
- 键值范围未知、比较代价不高或要求最坏保证：回到比较排序。

## Links

- [sort](/docs/CS/Algorithms/sort/sort.md)
- [Comparison-Sort](/docs/CS/Algorithms/sort/Comparison-Sort.md)
- [hash](/docs/CS/Algorithms/struct/hash.md)
- [string](/docs/CS/Algorithms/string/string.md)

## References

1. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 8.
2. Sedgewick, R. & Wayne, K. *Algorithms* (4th ed.), Ch. 5.
3. Knuth, D. E. *The Art of Computer Programming, Vol. 3*.