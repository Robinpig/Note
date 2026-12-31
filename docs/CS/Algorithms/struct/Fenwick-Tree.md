## Introduction

树状数组（Fenwick Tree / Binary Indexed Tree，BIT）是一种支持**单点修改**与**前缀和查询**的紧凑数据结构，代码量极小，两个核心操作都只需 $O(\log n)$。它用「下标的二进制低位」把数组划分成若干区间，使一次前缀和只需累加少数几个节点。

下标从 1 开始。关键操作是 `lowbit(i) = i & -i`，即 $i$ 的二进制中最低位的 1 所对应的值：

```
i       二进制   lowbit
1       0001     1
2       0010     2
3       0011     1
4       0100     4
6       0110     2
8       1000     8
```

## Update and Query

- `tree[i]` 维护的区间长度是 `lowbit(i)`，即覆盖原数组 `[i-lowbit(i)+1, i]` 的和。
- **单点加**（给 $i$ 位置加 delta）：沿 `i += lowbit(i)` 向上更新所有包含它的节点。
- **前缀和**（求 $1..i$ 的和）：沿 `i -= lowbit(i)` 向下，把经过的区间块相加。

```java
void add(int i, long delta) {
    for (; i <= n; i += i & -i) tree[i] += delta;
}

long prefixSum(int i) {
    long s = 0;
    for (; i > 0; i -= i & -i) s += tree[i];
    return s;
}
```

**正确性直觉**：`tree[i]` 的区间是 $(i-\text{lowbit}(i), i]$。查询 $i$ 时加上 `tree[i]` 后令 $i \leftarrow i-\text{lowbit}(i)$，恰好跳到该区间左端；更新 $i$ 后令 $i \leftarrow i+\text{lowbit}(i)$，恰好跳到下一个包含原位置 $i$ 的区间。每一步消去或产生一个二进制 1，循环次数不超过二进制位数，即 $O(\log n)$。

## Range Query and Range Update

树状数组原生只给前缀和，**区间和 $[l, r] = \text{prefixSum}(r) - \text{prefixSum}(l-1)$**。

**区间加、单点查**：维护差分数组 $D$，区间 $[l, r]$ 加 $v$ 等价于在 $D[l]$ 加 $v$、在 $D[r+1]$ 减 $v$；查询位置 $i$ 的值即 $D$ 的前缀和。这只需要两个 `add` 和一个 `prefixSum`。

**区间加、区间和**：用两个 BIT 维护差分 $D$ 及其加权 $i\cdot D[i]$：

$$
\sum_{i=1}^{x} a_i = (x+1)\sum_{i=1}^{x} D_i - \sum_{i=1}^{x} i D_i.
$$

区间 $[l,r]$ 加 $v$ 时更新 `B1` 在 $l$ 加 $v$、$r+1$ 减 $v$，`B2` 在 $l$ 加 $v(l-1)$、$r+1$ 减 $vr$；前缀和查询为 $(x)\cdot \text{sum}(B1,x) - \text{sum}(B2,x)$（具体下标偏移需统一为 1 基）。

**二维树状数组**：`add(x,y,v)` 与 `prefixSum(x,y)` 各嵌套一层循环，复杂度 $O(\log n \log m)$，支持二维点改与矩形前缀和（注意不能用容斥直接做二维区间加单点查而不额外处理差分）。

## Order Statistics via Binary Lifting

当树状数组维护的是频率（每个位置的值是出现次数，且非负）时，可以在 $O(\log n)$ 时间内找**第 $k$ 小**：从高位到低位尝试把 `pos` 加上 `lowbit` 步长，若 `pos + step <= n` 且累计和加 `tree[pos+step] < k` 就跳过去，否则保留当前位。最终 `pos+1` 即答案位置。

```java
int kth(long k) {                 // 找前缀和首次 >= k 的位置
    int pos = 0;
    for (int step = Integer.highestOneBit(n); step != 0; step >>= 1) {
        if (pos + step <= n && tree[pos + step] < k) {
            pos += step;
            k -= tree[pos];
        }
    }
    return pos + 1;
}
```

## Fenwick Tree vs Segment Tree

| 维度 | Fenwick Tree | [Segment Tree](/docs/CS/Algorithms/tree/Segment-Tree.md) |
| :-- | :-- | :-- |
| 适用运算 | 可逆的前缀聚合（和为主，也可前缀积 / 异或） | 任意可结合运算（min/max/gcd/区间最值 / 复杂合并） |
| 单点 / 区间 | 单点改 + 前缀 / 区间和；差分后可区间改 | 点改、区间改、区间查都直接支持 |
| 常数 / 代码 | 极小，约 10 行，数组 $n+1$ | 较大，通常 $4n$ 空间，递归 / 懒标记 |
| 扩展性 | 弱（强依赖「前缀差分」） | 强，可挂懒标记、持久化、线段树合并 |

选型：只需要点改 + 区间和（如计数、逆序对、动态排名）优先 Fenwick，简单且常数小；一旦查询是区间最值、需要复杂合并或懒更新，用 Segment Tree。

## Classic Applications

- **逆序对**：离散化后从右往左扫描，查询已出现元素中比当前小的数量（`prefixSum(rank-1)`），再 `add(rank,1)`；总数即逆序对数，时间 $O(n\log n)$。
- **动态排名 / 第 k 小**：维护频率 BIT，配合上面的 `kth` 二分提升；比平衡树代码短、常数小。
- **区间覆盖 / 差分**：会议安排、括号匹配深度、温度区间更新等转成差分 + 前缀和。
- **二维矩形计数**：离线排序 + 二维 BIT，或扫描线维护一维 BIT，处理矩形内点数统计。

## Links

- [Segment Tree](/docs/CS/Algorithms/tree/Segment-Tree.md)
- [array](/docs/CS/Algorithms/struct/array.md)
- [Structure](/docs/CS/Algorithms/struct/Structure.md)

## References

1. Fenwick, P. M. *A New Data Structure for Cumulative Frequency Tables*, Software: Practice and Experience 1994.
2. [Fenwick tree - OI Wiki](https://oi-wiki.org/ds/fenwick/)
3. [Fenwick Tree - CP-Algorithms](https://cp-algorithms.com/data_structures/fenwick.html)