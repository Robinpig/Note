## Introduction

版本基线 **v7.2.7**。

CMA（Contiguous Memory Allocator，连续内存分配器）解决的是一类特殊需求：**大块、物理连续**的内存。很多硬件（显示控制器、视频编解码器、部分 DMA 设备）的 DMA 不支持 scatter-gather 或只支持有限段，必须拿到一段地址连续的物理页才能工作。[pm](/docs/CS/OS/Linux/mm/pm.md) 里 `MIGRATE_CMA` 这个 migratetype 就是 CMA 在 buddy 里的"身份标签"。

CMA 的核心设计是**预约但不独占**：启动时为设备预留一段区域，但平时这片页以 `MIGRATE_CMA` 身份**借给可移动分配**（page cache、用户匿名页等）当普通内存用；只有当设备真正 `cma_alloc()` 时，才把这段区间隔离出来、把落在里面的已分配页全部迁移走、交给设备。它和 [zswap](/docs/CS/OS/Linux/mm/zswap.md)/zram 不同（那是 swap 压缩），也和 [THP](/docs/CS/OS/Linux/mm/THP.md) 不同（那是恰好 2MB 的连续块、靠 buddy 直接分配）。

<div style="text-align: center;">

![CMA：启动预留、平时借给 buddy、cma_alloc 时隔离并迁移](../img/linux-cma.svg)

</div>

<p style="text-align: center;">图 1. CMA：启动预留、平时借给 buddy、cma_alloc 时隔离并迁移：左列是启动期 MIGRATE_CMA 归还 buddy，中列是 cma_alloc 的先占位/隔离/迁移/释出流程，右列是迁移失败原因与 sysfs/debugfs 观测接口；底部是与 buddy、Compaction、GUP、DMA 的耦合。</p>

## Core Structure

`struct cma`（`mm/cma.h`）v7.2.7 已是**多段（multi-range）**结构——因为预留总量可能大于单个物理连续段（中间有内存空洞），所以一个 CMA area 可挂多个 `ranges[]`：

- `count` / `available_count`、`order_per_bit`：每个 bitmap 位覆盖的页阶。`order_per_bit = 0` 时 1 bit = 1 页，设成 N 则 1 bit = `2^N` 页，用于大块分配时缩小位图。
- `lock` / `alloc_mutex`、`name[CMA_MAX_NAME]`（`CMA_MAX_NAME=64`）。
- `nranges` + `ranges[CMA_MAX_RANGES]`（`CMA_MAX_RANGES=8`）：**真正的 `base_pfn` / `bitmap` 下沉到 `struct cma_memrange`**（`cma.h`），没有顶层 `bitmap_size` 字段，bitmap 由 `bitmap_zalloc` 动态分配（`cma.c`）。
- `flags` / `nid`；`CONFIG_CMA_SYSFS` 下还有统计字段 `nr_pages_succeeded/failed/released` + `cma_kobj`。

`MIGRATE_CMA` 定义在 `include/linux/mmzone.h`，位于 `enum migratetype` 内、受 `#ifdef CONFIG_CMA` 保护，**值 = 4**（UNMOVABLE=0, MOVABLE=1, RECLAIMABLE=2, CMA=4, ISOLATE=5）。配套 `is_migrate_cma()` / `is_migrate_cma_page()`。全局 `struct cma cma_areas[MAX_CMA_AREAS]` + `cma_area_count` 由 `CONFIG_CMA_AREAS` 决定容量（UMA 默认 8 / NUMA 默认 20）。

> 为什么 CMA 区在 `/proc/pagetypeinfo` 里显示为 CMA 而不是 MOVABLE？因为它是**独立的 migratetype**：buddy 的 fallback 规则不允许把 `MIGRATE_CMA` 页块当作其他类型（UNMOVABLE/RECLAIMABLE）的溢出备选；反过来，MOVABLE 分配用尽自身页块时可以落到 CMA 页块——前提是页块仍是 CMA 类型且分配的是可移动页。

## Reservation at Boot

`cma_declare_contiguous_nid()` → 真正干活的是 `__cma_declare_contiguous_nid()`（`cma.c`）：

- 对齐：取 `max(alignment, CMA_MIN_ALIGNMENT_BYTES)`，`CMA_MIN_ALIGNMENT_PAGES = pageblock_nr_pages`，即至少对齐到一个 pageblock（x86 通常 2MB），保证后续按 pageblock 隔离/改 migratetype 时边界干净；
- 经 memblock 预留（`cma_fixed_reserve` / `cma_alloc_mem`），失败 `-ENOMEM`；
- 最后 `cma_init_reserved_mem()` 建 bitmap、填 `ranges[0]`、`nranges=1`。

**关键：预留的页如何"平时可复用"** —— `cma_activate_area()` 对每个 pageblock 调 `init_cma_reserved_pageblock()`（`mm/mm_init.c`），把页块标成 `MIGRATE_CMA` 后 `__free_pages()` 还给 buddy。启动期 `cma_init_reserved_areas()` 统一激活。此后 buddy 可正常从 `MIGRATE_CMA` 取页（`__rmqueue_smallest(zone, order, MIGRATE_CMA)`），即 CMA 区域作为 movable 内存被复用。

因此 CMA 预留的代价并非"这段内存永远不能用"，而是：**这段内存只能放可迁移页**。一旦有人往 CMA 区放了不可迁移对象（例如长期 `mlock`、某些 slab、GUP pin 住的页），后续 `cma_alloc` 迁移时就会卡在这些页上。

## Allocation and Release

`cma_alloc()` → `cma_alloc_frozen()` → `__cma_alloc_frozen()`，后者遍历 `nranges` 调 **`cma_range_alloc()`**：

1. 先在 bitmap `bitmap_set` 占坑，把候选区间标为已用（`cma_bitmap_maxno`/`cma_bitmap_aligned_*` 计算对齐后的起始位与位数，`count` 必须覆盖 `1 << order >> order_per_bit` 个 bit）；
2. 调 **`alloc_contig_frozen_range()`**（`page_alloc.c`）：
   - `start_isolate_page_range(start, end, PB_ISOLATE_MODE_CMA_ALLOC)` 把目标区间从 buddy 摘离（真身在 `mm/page_isolation.c`），逐个 pageblock 隔离，阻止隔离期间有新页分到区间里；
   - `__alloc_contig_migrate_range()` 逐页 `isolate_migratepages_range()`（真身 `compaction.c`）收集已分配的 LRU/可迁移页 → **`migrate_pages(&cc->migratepages, ..., MR_CONTIG_RANGE, ...)`** 把区间内所有已分配页搬走。
3. 迁移全部成功则区间成为空闲连续页，返回起始 PFN；期间若有页无法隔离或迁移失败，`cma_range_alloc` 清掉 bitmap 位并记录失败原因（busy / 迁移失败），调用方得到 `NULL`。

> 注意：`alloc_contig_range()`（`page_alloc.c`）仍然存在，是 `alloc_contig_frozen_range` 的薄封装；v7.2.7 走 frozen 变体是为了分配"已冻结、可被 compound 直接持有"的页。frozen 封装不影响"先 isolate + 迁移区间内页"的本质。

`cma_release()` → `__cma_release_frozen()` 调 `free_contig_frozen_range()` 并 `cma_clear_bitmap`，收尾阶段把 pageblock 改回 `MIGRATE_CMA`/`MIGRATE_MOVABLE`，重新归还 buddy。释放必须针对 `cma_alloc` 的同一 `struct cma *`、同一 PFN 与 order，否则 bitmap 计数会错乱。

**重试与排队语义**：分配失败可能是暂时性的（区间里有页正在迁移/回写），`cma_alloc` 不会无限 sleep 等待，而是返回 NULL 由驱动决定重试；tracepoint `cma_alloc_start` / `cma_alloc_finish` / `cma_alloc_busy_retry` / `cma_release` 能看到每次尝试的长度、对齐与结果。

## Failure Modes: Why Migration Fails

`migrate_pages(MR_CONTIG_RANGE)` 搬不走的页，是"外设拿不到连续内存"的根因：

| 类型 | 为什么不能迁移 | 常见来源 |
| :-- | :-- | :-- |
| GUP pinned 页 | 页被 `FOLL_PIN`/`FOLL_GET` 钉住，迁移会破坏设备/DMA 已持有的映射 | `O_DIRECT` 长时 AIO、`vmsplice`、RDMA `ibv_reg_mr`、VFIO、io_uring 固定 buffer |
| PageAnonExclusive 等特殊匿名页 | 迁移路径要求独占或非 pinned 才可复制 | 少数 KSM/COW 场景 |
| 非 LRU / 不可移动页 | 不在 LRU 上，compaction 扫描器直接跳过 | slab、页表、内核栈、vmalloc 后备页、`mlock` 部分场景 |
| `ZONE_MOVABLE` 之外放错位置的页 | zone 边界限制 | 内存热插拔/分区混杂 |
| CMA 区内部碎片 | 空闲页本来就零散，且迁移时缺空闲页做中转 | 池太紧、order 太大 |

排查思路：先看 `/sys/kernel/debug/cma/<name>/` 的 `available_pages`/`maxchunk` 是否还够大，再看失败是 `busy`（区间被隔离/正在迁移，重试可解）还是迁移失败（有页钉住）；必要时用 `trace-cmd`/`perf` 抓 `cma:*` tracepoints 与 `migrate_pages` 返回值（`-EBUSY`/`-EAGAIN`），并核对哪些进程 pin 了该区间的页。大块请求（如 16MB+）在碎片化时更容易失败，驱动侧应做重试+降级（比如改用分散 DMA 或降低单块大小）。

## Coupling with Existing Subsystems

- **与 [pm](/docs/CS/OS/Linux/mm/pm.md)**：`MIGRATE_CMA` 是 buddy 中受保护的独立 migratetype，注释明确"page allocator never implicitly change migration type of MIGRATE_CMA pageblock"（`mmzone.h`），fallback list 不会随意吞掉它——这正是 pm 讲的 migratetype 分类与 fallback 语义。
- **与 [Compaction](/docs/CS/OS/Linux/mm/Compaction.md)**：`__alloc_contig_migrate_range` 内逐页 `migrate_pages` 与 compaction 共用同一套迁移引擎（`compact_zone` 同源），`isolate_migratepages_block` 真身就是 compaction 的扫描器。
- **与 [Page Migration](/docs/CS/OS/Linux/mm/Page_Migration.md)**：`alloc_contig_range` → `__alloc_contig_migrate_range` → `migrate_pages(MR_CONTIG_RANGE)` 是迁移引擎的一大调用方。迁移细节见该篇。
- **与 [gup](/docs/CS/OS/Linux/mm/gup.md)**：被 GUP pin 的页无法迁移 → `migrate_pages` 失败 → `cma_range_alloc` 清 bitmap 重试/失败 → `cma_alloc` 返回 NULL → 设备报 allocation fail。这是"外设拿不到连续内存"的常见根因。
- **与 [DMA](/docs/CS/OS/Linux/dev/DMA.md)**：`dma_alloc_contiguous()` 在 `size > PAGE_SIZE` 时依次尝试 `dev->cma_area`、per-numa CMA、全局 CMA，再回退到 `alloc_pages` 或 DMA pools；这块是 CMA 在驱动层最直接的使用者。

## User Interface and Observability

⚠️ **sysfs 与 debugfs 是两个不同的东西**，旧资料常混为一谈：

- **sysfs**（`CONFIG_CMA_SYSFS`，`mm/Kconfig`）= `/sys/kernel/mm/cma/<name>/`，文件在 `mm/cma_sysfs.c`：`alloc_pages_success`、`alloc_pages_fail`、`release_pages_success`、`total_pages`、`available_pages`。**没有** `base_pfn`/`count`/`order_per_bit`/`free`/`alloc`。
- **debugfs**（`CONFIG_CMA_DEBUGFS`，`mm/Kconfig`）= `/sys/kernel/debug/cma/<name>/`，文件在 `mm/cma_debug.c`：`alloc`(WO)、`free`(WO)、`count`(RO)、`order_per_bit`(RO)、`used`(RO)、`maxchunk`(RO)、`ranges/N/base_pfn`、`ranges/N/bitmap`。你想要的 `base_pfn`/`count`/`order_per_bit` 在这里。

启动参数 `cma=size[@start]` 由 **`early_cma`**（`kernel/dma/contiguous.c`，`early_param("cma", early_cma)`）解析，不在 `mm/cma.c`。可用 `cma=0` 关闭。

tracepoint（`include/trace/events/cma.h`）：`cma_alloc_start` / `cma_alloc_finish` / `cma_alloc_busy_retry` / `cma_release`（**没有** `cma_trace_alloc/release`）。

`CONFIG_CMA`（bool，默认 n）`select MIGRATION` + `select MEMORY_ISOLATION`；`CONFIG_DMA_CMA`（`kernel/dma/Kconfig`）`depends on HAVE_DMA_CONTIGUOUS && CMA`，是 CMA 面向 DMA 的子选项。

## Usage Scenarios

- **DMA 缓冲**：`dma_alloc_contiguous()`（`kernel/dma/contiguous.c`）按 `dev->cma_area` → per-numa CMA → 默认全局 CMA 依次 `cma_alloc_aligned()`；`size<=PAGE_SIZE` 不走 CMA。`dma_alloc_coherent` 大块时回落 CMA。
- **GPU/DRM、V4L2/视频编解码**：通过 device-tree `memory-region` 或 `dev->cma_area` 预留私有 area。
- **为什么需要连续内存**：许多硬件 DMA 不支持 I/O map 也不支持 scatter-gather（`kernel/dma/Kconfig` 原文），必须用物理连续缓冲。
- **性能权衡**：CMA 区平时被 page cache/匿名页占用，等价于增加可用内存；代价是设备突发申请大块连续内存时需现场迁移，带来延迟抖动与失败风险。对延迟敏感的设备应预留更"干净"的私有 area（`shared-dma-pool` + `no-map` 或独立 CMA region）或提前预分配并在启动后尽早锁定。

## Links

- [物理内存 pm](/docs/CS/OS/Linux/mm/pm.md) — MIGRATE_CMA migratetype 与 buddy fallback
- [内存压缩 Compaction](/docs/CS/OS/Linux/mm/Compaction.md) — 共享 isolate_migratepages_block 扫描器
- [页迁移 Page_Migration](/docs/CS/OS/Linux/mm/Page_Migration.md) — alloc_contig_range 经 migrate_pages(MR_CONTIG_RANGE) 搬走区间内页
- [GUP 与 pin 页](/docs/CS/OS/Linux/mm/gup.md) — pin 住的页导致 cma_alloc 失败
- [DMA](/docs/CS/OS/Linux/dev/DMA.md) — dma_alloc_contiguous 与 CMA
- [zswap](/docs/CS/OS/Linux/mm/zswap.md)
- [THP](/docs/CS/OS/Linux/mm/THP.md)

## References

1. 本地源码即权威：`<linux-7.2.7>/mm/cma.c`、`mm/cma.h`、`mm/page_alloc.c`（`alloc_contig_range`）、`mm/page_isolation.c`（`start_isolate_page_range`）、`mm/compaction.c`（`isolate_migratepages_block`）、`kernel/dma/contiguous.c`（`early_cma`、`dma_alloc_contiguous`）。
2. 本地文档：`<linux-7.2.7>/Documentation/admin-guide/mm/cma_debugfs.rst`（已确认存在，含 base_pfn/count/order_per_bit/alloc/free 说明；注意 `cma.rst` 本树不存在）。
3. LWN — "A deep dive into CMA"（设计原理与演进）：https://lwn.net/Articles/486301/
4. LWN — "Contiguous memory allocation for DMA"（cma= 与 DMA_CMA）：https://lwn.net/Articles/396707/