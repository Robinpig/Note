## Introduction

1987 年，Jim Gray 与 Franco Putzolu 发表了著名的 **Five-Minute Rule**（五分钟规则），用于在内存与磁盘 I/O 之间做成本权衡。它比较「把一个记录（或页）常驻内存的成本」与「每次访问时从磁盘读取的成本」，两者相等时的访问间隔就是盈亏平衡点。

规则的核心结论：**如果一条记录（或页）被访问得比这个间隔更频繁，就应该常驻内存；否则留在磁盘上、需要时再读。**

> Pages referenced every five minutes should be memory resident.

## The Five-Minute Rule

规则的推导基于简单量纲分析：设内存中每页的成本为 $C_{\text{mem}}$ 元/页，一次随机磁盘 I/O 的成本为 $C_{\text{io}}$ 元/次，那么把页常驻内存、避免一次 I/O 的盈亏平衡访问间隔为：

$$
T_{\text{break-even}} = \frac{C_{\text{mem}}}{C_{\text{io}}}.
$$

在 1987 年的硬件价格下（内存约每 KB 若干美元、磁盘随机 I/O 以毫秒计且成本高昂），算出的间隔约为 **5 分钟**：每 5 分钟至少被访问一次的页值得常驻内存；更冷的页留在磁盘。1997 年与 2007 年的后续文章（*The Five-Minute Rule Ten Years Later*、*... 20 Years Later*）重新审视了硬件变化：内存与磁盘容量增长、随机 I/O 仍慢、Flash 改变了读延迟与写放大，但「按访问间隔决定驻留层级」的框架仍然成立，只是常数需按当时价格重算。

> A one-minute rule applies to pages used in two-pass sequential algorithms like sort.

对排序等**两遍扫描**算法，页的访问间隔更短（约一分钟），因此顺序扫描 / 外排的中间数据更值得保留在内存；这也解释了数据库 Buffer Pool 与外部排序中「增大内存减少 I/O 趟数」的收益。

## The Five-Byte Rule

> Spend 5 bytes of main memory to save 1 instruction per second.

与五分钟规则对应，**五字节规则**回答「用内存换 CPU 是否划算」：如果多花 5 字节内存。能每秒少执行 1 条指令（或等价地减少一次计算开销），在当时的 CPU / 内存价格比下就是划算的。它提醒设计者：时间与空间的权衡不是「越省内存越好」，而是要按目标硬件的价格与性能瓶颈折算。

## Modern Interpretation

相比 1987 年，最根本的变化是 CPU 与内存之间的速度差扩大：CPU 性能不再适合只用「每秒指令数」衡量，而要看**缓存行替换（cache line replacement）**与内存延迟。空间换时间的问题在多层存储体系（寄存器、L1/L2/L3、内存、SSD、HDD、网络存储）下变成「把数据放在哪一层、按什么粒度搬运」：

- **数据库 Buffer Pool**：热页常驻内存，冷页按 LRU / 分段 LRU 淘汰；预取与批量 I/O 降低单次访问成本。
- **外部排序**：用更大内存生成更长初始 run、提高归并路数，减少磁盘读写趟数，见 [External-Sort](/docs/CS/Algorithms/sort/External-Sort.md)。
- **SSD / 持久内存**：读延迟远低于 HDD 但写有寿命与写放大问题，盈亏平衡点从「分钟」量级缩短，且需要考虑写入成本。
- **缓存行友好**：数组顺序访问、SoA / AoS 布局选择、避免指针追逐，本质上是把「五字节规则」升级为「每字节内存 / 每缓存行能省多少周期」。

## Links

- [Algorithms](/docs/CS/Algorithms/Algorithms.md)
- [Amortized](/docs/CS/Algorithms/paradigm/Amortized.md)
- [External-Sort](/docs/CS/Algorithms/sort/External-Sort.md)
- [LRU](/docs/CS/Algorithms/systems/LRU.md)
- [TimingWheel](/docs/CS/Algorithms/systems/TimingWheel.md)

## References

1. [The 5 Minute Rule for Trading Memory for Disc Accesses and the 5 Byte Rule for Trading Memory for CPU Time](http://notes.stephenholiday.com/Five-Minute-Rule.pdf)
2. [The Five-Minute Rule Ten Years Later, and Other Computer Storage Rules of Thumb](http://notes.stephenholiday.com/Five-Minute-Rule-10-Years-Later.pdf)
3. [The Five-Minute Rule 20 Years Later (and How Flash Memory Changes the Rules)](http://notes.stephenholiday.com/Five-Minute-Rule-20-Years-Later.pdf)