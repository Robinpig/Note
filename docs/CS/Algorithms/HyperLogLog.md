## Introduction

HyperLogLog（HLL）是**基数估计**（count-distinct）算法：在远小于精确集合的内存下，近似估计多重集合中不同元素的个数（distinct count）。精确统计需要为每个不同元素保存一条记录，内存与基数成正比；HLL 用固定大小的寄存器数组把空间压到 $O(m)$（常为几 KB），以可控制的相对误差换取海量数据的可统计性。

### Cardinality Estimation

HLL 的基础观察是：对一个均匀分布的随机数集合，集合基数可以用「二进制表示中最多有多少个前导零」来估计。若观察到的最大前导零个数为 $z$，则基数估计约为 $2^{z+1}$（在 $1..2^z$ 范围内等待首次出现 $z$ 个前导零的均匀随机试验，期望试验次数约 $2^{z+1}$）。

HLL 对原集合每个元素先应用哈希函数，得到均匀分布的随机数集合；哈希值相同则元素相同（允许极小碰撞），不同元素近似独立均匀。单个估计的方差很大，HLL 把哈希值按前若干位分成 $m$ 个子集（寄存器），每个子集独立维护最大前导零数（或 rank），最后用**调和平均数**合并这些估计，显著降低方差。

HLL 有三个主要操作：`add` 加入元素、`count` 获取基数估计、`merge` 合并两个 sketch（逐寄存器取最大值）。派生操作可以估计交集、差集等（但包含误差与近似，需谨慎）。

## Algorithm Sketch

数据存放在长度为 $m$（通常 $m = 2^b$）的寄存器数组 $M$ 中，初值为 0。

1. 用哈希函数把元素 $x$ 映射到 $h$ 的 $b$ 位前缀决定寄存器下标 $j$，剩余位用于计算前导零 / rank $\rho(h)$；
2. 更新 $M[j] = \max(M[j], \rho(h))$；
3. 估计基数用原始 HLL 公式：

$$
E = \alpha_m m^2 \left(\sum_{j=1}^{m} 2^{-M[j]}\right)^{-1},
$$

其中 $\alpha_m$ 是与 $m$ 相关的修正常数（$m$ 较大时约 0.7213）。当 $E$ 较小时用线性计数（Linear Counting）修正小基数偏差；当哈希值可能耗尽时用大基数修正（64 位哈希下几乎不会触发）。

```text
add x:
    h = hash(x)
    j = h >> (L - b)          // 前 b 位选寄存器
    w = h & ((1 << (L - b)) - 1)
    rho = leading_zeros(w) + 1
    M[j] = max(M[j], rho)

count:
    Z = sum(2^(-M[j])) for j in 0..m-1
    E = alpha_m * m^2 / Z
    return small/large range corrections(E)
```

## Accuracy and Complexity

在数据流 $(\varepsilon, \delta)$ 模型下，HLL 以至少 $1-\delta$ 的概率给出 $1\pm\varepsilon$ 相对误差估计；标准误差约为：

$$
\text{relative error} \approx \frac{1.04}{\sqrt{m}}.
$$

例如 $m=2^{14}$ 个 6-bit 寄存器（约 12 KB）可做到约 0.81% 标准误差；Redis 实现固定使用 16384 个 6-bit 寄存器（约 12 KB），标准误差约 0.81%。

复杂度：

- `add`：$O(1)$（哈希输出长度固定）；
- `count`：$O(m)$（遍历所有寄存器）；
- `merge`：$O(m)$（逐寄存器取 max）；
- 空间：$O(m \log\log n)$ 位（寄存器值通常用 5~6 bit 存储，因为最大前导零数只有 $\log_2 n$ 量级）。

一些实现（如 Redis）把 $m$ 固定，因此文档中把 `count` 视为 $O(1)$；但在算法层面仍与寄存器数量线性相关。HLL++（Google，2017）进一步用更精细的 rank 编码、偏置校正与稀疏表示提升了小基数精度和内存效率。

## Use Cases

- **海量去重计数**：网站 UV、独立用户数、独立 IP 数、独立搜索词数。
- **数据库与数据仓库**：`APPROX_COUNT_DISTINCT`（Oracle、Presto/Trino、Spark、ClickHouse 的 `uniq` / `uniqHLL12` 等）。
- **网络与安全**：流量基数、DDoS 源地址统计、扫描行为分析。
- **分布式合并**：各节点本地维护 HLL，汇总时逐寄存器取最大即可合并，适合 MapReduce / 流处理。
- **Redis**：`PFADD` / `PFCOUNT` / `PFMERGE`，固定 12 KB、约 0.81% 误差，见 [Redis HyperLogLog](/docs/CS/DB/Redis/struct/HyperLogLog.md)。

## Trade-offs

| 维度 | HyperLogLog | 精确 HashSet |
| :-- | :-- | :-- |
| 空间 | $O(m)$，与基数无关（KB 级） | 与基数成正比，GB/TB 级 |
| 精度 | 近似，相对误差约 $1.04/\sqrt{m}$ | 精确 |
| 合并 | 逐寄存器 max，天然可合并 | 需合并集合，代价高 |
| 删除 | 标准版不支持删除（可用 Sliding Window HLL 近似） | 支持 |
| 适用 | 大规模去重计数、分布式聚合 | 小集合、需精确结果或枚举元素 |

> HLL 只回答「有多少种不同元素」，不能回答「某元素是否存在」（用 [Bloom Filter](/docs/CS/Algorithms/struct/BloomFilter.md)）、也不能回答「某元素出现多少次」（用 [Count-Min Sketch](/docs/CS/Algorithms/Count_Min_Sketch.md)）。

## Links

- [Bloom Filter](/docs/CS/Algorithms/struct/BloomFilter.md)
- [Count-Min Sketch](/docs/CS/Algorithms/Count_Min_Sketch.md)
- [Hash](/docs/CS/Algorithms/struct/hash.md)
- [Randomized](/docs/CS/Algorithms/paradigm/Randomized.md)
- [Algorithms](/docs/CS/Algorithms/Algorithms.md?id=classic-algorithm-topics)

## References

1. [HyperLogLog: the analysis of a near-optimal cardinality estimation algorithm (Flajolet et al., ICDT 2007)](https://algo.inria.fr/flajolet/Publications/FlFuGaMe07.pdf)
2. [New cardinality estimation algorithms for HyperLogLog sketches (Google, HLL++)](https://arxiv.org/abs/1702.01284)
3. Heule, N. et al. *HyperLogLog in Practice: Algorithmic Engineering of a State of the Art Cardinality Estimation Algorithm*, EDBT 2013.