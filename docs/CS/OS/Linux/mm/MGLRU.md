## Introduction

版本基线 **v7.2.7**。

传统 [内存回收](/docs/CS/OS/Linux/mm/Reclaim.md) 建立在 active / inactive 两条 LRU 之上。这套模型在大内存机器上有两个越来越明显的问题：

- **判定冷热靠链表移动，代价高且粗糙**。一个页被访问后，要在 LRU lock 下从 inactive 搬到 active；为了决定谁该被回收，内核还得反复扫描大批页。TB 级内存上，链表本身和扫描开销都很可观。
- **"最近是否用过"信息利用不充分**。传统 LRU 主要靠页的 accessed / referenced 位做有限的二次机会判断，对"通过页表被访问"与"文件描述符/映射路径的反复访问"两种热度区分不足，容易把还在工作集里的页换出去，随后又 **refault**（刚回收又被读回）。

多代 LRU（Multi-Gen LRU，简称 MGLRU，内核 6.1 合入，6.12 起默认启用）针对这两点重造：把可回收页按"**代（generation）**"组织，越年轻的代越热，回收时优先扫描最老的代；判断一页在某代内有没有被用过，则直接批量**走查页表、读 accessed 位**，而不是频繁移动链表。本篇讲清它的结构、老化与驱逐两条主线。

<div style="text-align: center;">

![MGLRU：代 + 层的滑动窗口、页表老化与最老代驱逐](../img/linux-mglru.svg)

</div>

<p style="text-align: center;">图 1. MGLRU：代 + 层的滑动窗口、页表老化与最老代驱逐：左列是 lru_gen_folio 的 max_seq/min_seq 窗口与最少两代的二次机会，中列是 aging 的页表走查与 folio_inc_gen，右列是 evict_folios 最老代驱逐与 refault 反馈；底部是 tier、sysfs 接口、与传统 LRU 及 DAMON 的取舍。</p>

## Generation and Sliding Window

MGLRU 的核心数据结构是挂在 lruvec 上的 `struct lru_gen_folio`（定义见 `include/linux/mmzone.h`）。它用两个单调递增的序号划定一个**滑动窗口**：

```c
#define MIN_NR_GENS		2U
#define MAX_NR_GENS		4U

struct lru_gen_folio {
	/* the aging increments the youngest generation number */
	unsigned long max_seq;
	/* the eviction increments the oldest generation numbers */
	unsigned long min_seq[ANON_AND_FILE];
	/* the birth time of each generation in jiffies */
	unsigned long timestamps[MAX_NR_GENS];
	/* the multi-gen LRU lists, lazily sorted on eviction */
	struct list_head folios[MAX_NR_GENS][ANON_AND_FILE][MAX_NR_ZONES];
	/* the multi-gen LRU sizes, eventually consistent */
	long nr_pages[MAX_NR_GENS][ANON_AND_FILE][MAX_NR_ZONES];
	...
	bool enabled;
};
```

- `max_seq` 是**最年轻代**的编号，新页（fault 进来的页）进这一代；
- `min_seq[]` 是**最老代**的编号，驱逐从这一代开始，每驱逐完一代就把它 +1；
- 二者之间最多保留 `MAX_NR_GENS`（4）代、最少 `MIN_NR_GENS`（2）代。`seq % MAX_NR_GENS` 得到的 `gen` 才是真正索引链表的下标。

为什么最少两代？因为要给页**二次机会**：第一次看到 accessed 位可能只是初始 fault 时设置的，必须清掉后再观察一轮，确认它此后没被用过才能驱逐（内核注释里明确要求 aging 至少检查两次 accessed 位）。这与传统 active/inactive 的二次机会语义一脉相承——事实上为了兼容 `/proc/vmstat`，最年轻的两代被算作 "active"，其余算 "inactive"。

> `min_seq` 对匿名和文件分开记录（`min_seq[ANON_AND_FILE]`），因为干净文件页不受 swap 限制、总能驱逐；当 swap 空间不足时，允许文件页的 `min_seq` 单独前进、把匿名页甩在后面。

每个代还有 `timestamps[gen]` 记录该代"出生"时的 jiffies，这是 `min_ttl_ms` 保护机制的依据：若最老代的年龄（`jiffies - timestamps[min_seq % MAX_NR_GENS]`）还不足 `min_ttl_ms`，就暂不驱逐，等它变老再说——用一个最小存活时间挡住突发性扫描把刚建立的工作集立刻换出去。

## Tier: Access Frequency within a Generation

除了按"代"区分新旧，MGLRU 还在每代内部按 **tier（层级）** 区分代内的访问热度：

```c
#define MAX_NR_TIERS		4U
```

一个 folio 在代内被反复访问，其引用计数/`PG_referenced` 与 `LRU_REFS_*` 位（folio flags 上的 `refs` 字段，2 bit 可表示 4 层）会递增，落在第 `order_base_2(N)` 层——即访问 1 次在第 0 层，2 次在第 1 层，3~4 次在第 2 层，5 次以上在第 3 层。关键好处是**跨 tier 只改 `folio->flags` 上的位、不用拿 LRU lock**，所以访问热路径上几乎零成本；驱逐时再用 `avg_refaulted` / `avg_total` 的指数移动平均，统计反复 refault 的页是不是真热点、值不值得保护。代（时间维度）+ 层（代内访问频次维度）共同刻画一页的冷热。

> 注意 tier 统计的是"这一代内被访问的频次"，不是某个特定 fd 的打开次数；`mark_page_accessed` 与页表走查发现的访问都会推动 refs 位增长。

## Aging: Walking the Page Table and Advancing the Young Generation

回收要解决的第一个问题是"哪些页其实还在被用"。MGLRU 的 **aging（老化）** 不搬链表，而是批量**走查各进程的页表**：对页表项读 accessed（young）位——

- accessed 位被置过，说明这一轮里页被访问过，把它**提升到更年轻的代**（`folio_inc_gen()`）；随后清掉 accessed 位，等下一轮再观察；
- accessed 位没被置，说明页确实冷，留在老代，等驱逐。

走查由 `lru_gen_mm_walk` 结构记录进度（下一个待扫描地址、批量提升的页数等），并用快速过滤机制跳过"这一轮根本没出现在页表里"的地址范围（设计文档里提到 Bloom filter 思路，避免重复走查不相关 VMA）。需要时既清叶子 PTE 的 accessed 位、也清非叶子 PMD/PUD 的 accessed 位（对应开关里的两个独立位）。`folio_inc_gen()` 用 cmpxchg 无锁地改 `folio->flags` 上的代编号：

```c
do {
    new_gen = ((old_flags & LRU_GEN_MASK) >> LRU_GEN_PGOFF) - 1;
    if (new_gen >= 0 && new_gen != old_gen)
        return new_gen;                 /* 已被提升 */
    new_gen = (old_gen + 1) % MAX_NR_GENS;
    new_flags = old_flags & ~(LRU_GEN_MASK | LRU_REFS_MASK | LRU_REFS_FLAGS);
    new_flags |= (new_gen + 1UL) << LRU_GEN_PGOFF;
} while (!try_cmpxchg(&folio->flags, &old_flags, new_flags));
```

读法：循环里先看是否已被别的 CPU 提升过（`new_gen != old_gen` 直接返回），否则把代编号 +1（环形回绕到 `MAX_NR_GENS`），顺便清掉旧代的 refs/tier 位；用 `try_cmpxchg` 保证并发提升只成功一次。aging 被刻意做得**懒惰**：`should_run_aging()` 检查代的数量与各代页的分布，理想状态是保持 `MIN_NR_GENS+1` 代、每页均匀分布，没到需要老化的程度就不扫，以此把页表走查的开销降到最低。

## Eviction: Evicting from the Oldest Generation

第二个问题是"真正要回收时回收谁"。**eviction（驱逐）** 经 `lru_gen_shrink_lruvec()` → `try_to_shrink_lruvec()` → `evict_folios()`，从 `min_seq` 指向的最老代开始取页。代内的链表是**懒排序**的（注释 "lazily sorted on eviction"）——平时不维护顺序，只在要驱逐时才对这一批页整理，省掉了传统 LRU 持续的链表维护。

驱逐对页的最终处置，仍复用传统回收的判定：干净文件页直接释放、脏页先回写、匿名页换出到 [Swap](/docs/CS/OS/Linux/Swap.md)（或 [zswap](/docs/CS/OS/Linux/mm/zswap.md) 压缩缓存）。驱逐完一整代后把 `min_seq` 推进，下一轮再从更年轻的代取。这与 NUMA hinting / 内存压缩的页迁移也有协作：页被隔离迁移时会从代链表上摘下（见 `lru_gen_add_folio` / `lru_gen_del_folio`），迁移完成再按当前代挂回。

`evict_folios()` 的返回与统计会驱动 **refault 反馈**：`avg_refaulted`（被回收后又读回的次数）与 `avg_total` 做指数移动平均，`evict_folios` 据此判断当前代是否值得更多保护——如果一族页刚被驱逐就频繁 refault，说明驱逐过于激进，后续会更保守地推进 `min_seq`。这也是 MGLRU 在 `/proc/vmstat` 里提供 `workingset_refault_anon/file` 等口径的原因。

## Comparison with the Traditional LRU

| 维度 | 传统 active/inactive LRU | MGLRU |
| --- | --- | --- |
| 冷热划分 | 两态（active / inactive） | 最多 4 代 × 4 层 |
| 热度依据 | referenced 位 + 链表移动 | 页表 accessed 位批量走查 + refs 位分层 |
| 链表维护 | 持续移动、需 LRU lock | 代内懒排序，跨代/跨层多用原子位 |
| 二次机会 | active 链表有限保护 | 至少两代 + aging 两轮检查 |
| 大内存适配 | 扫描与链表开销高 | 懒惰 aging + 过滤，扫描更省 |
| 可观测兼容 | native | 最年轻两代映射为 active 计数 |
| 默认启用 | 旧默认 | 6.12 起 `CONFIG_LRU_GEN_ENABLED` 默认开（本树 v7.2.7） |

## Interface and Tuning

通过 `/sys/kernel/mm/lru_gen/` 控制，`enabled` 是个位掩码：

| 位 | 含义 |
| --- | --- |
| `0x0001` | MGLRU 主开关 |
| `0x0002` | aging 时清叶子 PTE 的 accessed 位 |
| `0x0004` | aging 时清非叶子 PMD/PUD 的 accessed 位 |

全开时读出 `0x0007`。另有 `min_ttl_ms`：写入 N 可保护工作集 N 毫秒内不被驱逐，用于压住抖动型负载的过早回收；`debug`（若配置）输出每代/每层的页数分布。需要 `CONFIG_LRU_GEN` 编译支持，启用还需 `CONFIG_LRU_GEN_ENABLED`；未启用或不支持的位会被忽略。运行统计仍走 `/proc/vmstat`，refault 相关字段是评估"回收是否误伤工作集"的关键口径。

### 调参与排障

| 症状 | 观察点 | 处置 |
| :-- | :-- | :-- |
| 工作集被误回收、refault 高 | `workingset_refault_anon/file`、PSI `memory` | 调大 `min_ttl_ms`；检查 `enabled` 是否只开了 `0x1`（没清 accessed 位导致老化失效） |
| 扫描 CPU 开销大 | `perf top` 中 `walk_page_range`/`folio_inc_gen`、`/proc/vmstat` 的 `pgscan_*` | 确认 `should_run_aging` 懒惰路径生效；避免无谓的 `min_ttl_ms=0` 激进回收 |
| 与 DAMON 同时开效果变差 | 两者都读/清 accessed 位 | 择一为主，或调整 DAMON 采样间隔与 MGLRU 清位位 |
| 容器内存回收抖动 | 每 lruvec 独立 `lru_gen_folio` | 关注 memcg 的 `memory.pressure`，按容器设 `min_ttl_ms` 不现实时优先调 `memory.high` |

## Sibling Mechanism: DAMON

MGLRU 与 [DAMON](/docs/CS/OS/Linux/mm/DAMON.md) 追求同一个目标——更准的冷热判定，但手段不同：MGLRU 用"代"重新定义老化顺序，**只影响回收顺序、不主动回收**；DAMON 用采样 + 自适应区域独立观察访问热度，并可通过 `DAMOS` 直接施加动作。二者底层读的都是 PTE/PMD 的 accessed 位，因此 MGLRU 开启 `0x0002`/`0x0004` 清位时也会影响 DAMON 的采样结果。`damon_lru_sort`（`DAMOS_LRU_PRIO/DEPRIO`）则是在同一份 LRU 上直接挪位置，与 MGLRU 存在竞争关系，实践中通常择一为主。

## Links

- [内存管理知识地图](/docs/CS/OS/Linux/mm/README.md)
- [传统内存回收 Reclaim](/docs/CS/OS/Linux/mm/Reclaim.md) — active/inactive LRU 与 shrink_folio_list
- [虚拟内存](/docs/CS/OS/Linux/mm/vm.md)
- [DAMON 访问监控](/docs/CS/OS/Linux/mm/DAMON.md)
- [THP](/docs/CS/OS/Linux/mm/THP.md) — 大页在回收与拆分上的反作用
- [性能排查：Memory](/docs/CS/OS/Linux/Performance/Memory.md)

## References

1. [Multi-Gen LRU — kernel.org admin guide](https://www.kernel.org/doc/html/latest/admin-guide/mm/multigen_lru.html)
2. [Multi-Gen LRU design document](https://www.kernel.org/doc/html/latest/mm/multigen_lru.html)
3. [The multi-generational LRU — lwn.net](https://lwn.net/Articles/856931/)
4. Linux 7.2.7 源码：`mm/vmscan.c`（`lru_gen_*`）、`include/linux/mmzone.h`（`struct lru_gen_folio`）、`mm/Kconfig`（`LRU_GEN`）