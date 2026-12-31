## Introduction

当待排序数据量超过主存容量时，无法一次性把整个数组读入内存，必须在磁盘或磁带上完成排序，这类排序称为**外部排序（external sort）**。外部排序的核心矛盾不再是 CPU 比较次数，而是**磁盘 I/O 次数**：一次顺序读写大块数据远比多次随机访问便宜，因此算法设计围绕「减少归并层数、顺序读写、提高每次 I/O 的有效数据量」展开。

外部排序通常分为两个阶段：

1. **生成初始归并段（run generation）**：按内存大小把文件切成若干块，每块用合适的内部排序（如快速排序 / 堆排序 / Timsort）排好后写回磁盘，得到若干有序的临时文件（run）。
2. **多路归并（multiway merge）**：把多个有序 run 归并成一个最终有序文件；若 run 数过多、内存不足以一次全部归并，则分多趟（multi-pass）归并。

总览见 [sort](/docs/CS/Algorithms/sort/sort.md)。

## Run Generation

设文件共有 $N$ 条记录，可用内存为 $M$ 条记录：

- 简单切分：每块 $M$ 条，内部排序后写出，得到 $R=\lceil N/M\rceil$ 个 run。
- **替换选择（replacement selection）**：用大小为 $M$ 的最小堆持续输出最小记录，并读入下一条记录；若新记录不小于刚输出的记录则放入堆中，否则留到下一个 run。对随机数据，它生成的 run 平均长度约为 $2M$，可把 run 数减半，从而减少归并趟数。
- 生成 run 时可以**双缓冲**：一块内存用于排序 / 输出，另一块异步读下一块或写上一块，让 I/O 与 CPU 重叠。

## Multiway Merge

$k$ 路归并每次从 $k$ 个有序 run 的当前首元素中取出最小者写出。朴素做法每次扫描 $k$ 个首元素需 $O(k)$，总代价 $O(kN)$；用数据结构维护当前最小值可降到 $O(N\log k)$：

- **最小堆**：把 $k$ 个 run 的当前首元素放入堆，取出堆顶写入输出，再从该 run 读下一个元素入堆，时间 $O(N\log k)$。
- **败者树（loser tree）**：$k$ 个叶子记录各 run 的当前元素，内部节点记录败者，调整一次只需沿着胜者路径向上比较 $O(\log k)$ 次，常数比堆小，是外部多路归并的经典实现。
- **缓冲**：每个 run 配一个输入缓冲区，输出配一个写缓冲区，成块读取；避免每条记录一次系统调用。

```text
initialize loser tree with first record of each run
while any run has remaining records:
    winner = tree.winner()
    output(winner)
    replace winner with next record from its run (or +INF)
    replay path in loser tree
```

## I/O Complexity

假设共有 $R$ 个初始 run、一次能同时归并 $k$ 路，则归并趟数为：

$$
P = \lceil \log_k R \rceil.
$$

每一趟都需要完整读入并写出全部 $N$ 条记录，因此总 I/O 量约为 $2NP$ 条记录（加上生成 run 时的 $2N$）。优化方向：

- **增大归并路数 $k$**：减少归并层数 $P$，但 $k$ 受内存缓冲区数量限制（$k$ 路至少需要 $k$ 个输入块缓冲区）。
- **先做局部归并**：把 $k$ 控制在内存允许范围内，先合并出更大的 run，再进入下一趟。
- **用替换选择增大初始 run 长度**：减少 $R$。
- **选择合适块大小**：块越大，顺序 I/O 吞吐越高，但内存占用越大；需与 $k$ 权衡。

例如 $N=10^9$ 条记录、$M=10^6$ 条内存、$k=100$ 路归并：初始 run 数约 $10^3$，归并趟数 $\lceil\log_{100}1000\rceil=2$，总 I/O 约 $6N$ 条记录；若 $k=10$，趟数为 3，I/O 增到约 $8N$。可见增加归并路数或增大初始 run 直接决定外部排序的耗时。

## External Sorting in Databases

数据库排序（`ORDER BY`、归并连接、去重、分组）和日志归并通常直接采用外部排序：

- 如果查询只需要前 $K$ 条（Top-K），可在归并阶段提前终止，只保留当前最小的 $K$ 条，避免写出全部结果。
- 去重可在归并时比较相邻等价记录完成；分组聚合可边归并边累加。
- 稳定排序在外部归并中通过「相等时优先取编号更小的 run」实现。

## Links

- [sort](/docs/CS/Algorithms/sort/sort.md)
- [Comparison-Sort](/docs/CS/Algorithms/sort/Comparison-Sort.md)
- [TimSort](/docs/CS/Algorithms/sort/TimSort.md)
- [The Five Minute Rule](/docs/CS/Algorithms/systems/The_Five_Minute_Rule.md)

## References

1. Knuth, D. E. *The Art of Computer Programming, Vol. 3: Sorting and Searching*.
2. Garcia-Molina, H., Ullman, J. D. & Widom, J. *Database Systems: The Complete Book*.
3. [External sorting - Wikipedia](https://en.wikipedia.org/wiki/External_sorting)