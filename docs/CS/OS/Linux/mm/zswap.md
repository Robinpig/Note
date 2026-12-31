## Introduction

版本基线 **v7.2.7**。

zswap 位于内存与 swap 设备之间的**压缩写回缓存**（compressed write-back cache）。匿名页被回收时，若开启 zswap，页先被压缩存进内存里的一个池子，而不是直接写盘；池子满或压缩失败才真正落到 swap 设备。它和 zram（压缩**块设备**）是不同机制：zram 本身就是 swap 后端，zswap 是真实 swap 设备的**前端缓存**——store 成功时无 swap IO，load 在 `swap_read_folio` 中先于设备读被拦截。它正是 [内存回收 Reclaim](/docs/CS/OS/Linux/mm/Reclaim.md?id=shrink_folio_list-decision-tree-for-keeping-or-evicting-a-single-page) 里那句"匿名页必须先写 swap（或 zswap 压缩）"的完整展开。

<div style="text-align: center;">

![zswap：swap 前的压缩写回缓存](../img/linux-zswap.svg)

</div>

<p style="text-align: center;">图 1. zswap：swap 前的压缩写回缓存：左列是回收路径上 swap_writeout → zswap_store 的决策，中列是 xarray + zsmalloc 的寻址与 zswap_load，右列是池上限、shrinker 二次机会回写与 memcg 限额；底部是参数、debugfs 指标与常见坑。</p>

## Data Structures and the xarray Index

v7.2 的 zswap 已经过一轮重构，几个常见旧认知在此**不成立**：

- **没有 `struct zswap_tree` rbtree**。旧的 per-swap-device rbtree 已移除，现用 `static struct xarray *zswap_trees[MAX_SWAPFILES]`（`mm/zswap.c`），按 swap type 分桶、每 64 MiB 再细分为一个 xarray（`ZSWAP_ADDRESS_SPACE_SHIFT = 14`）。`swap_zswap_tree(swp)` 用 `swp_type` / `swp_offset >> 14` 选桶。
- **没有 zpool 抽象层、没有 zbud 后端**。旧的 `include/linux/zpool.h` / `mm/zpool.c` / `mm/zbud.c` 已移除，zsmalloc 被直接内嵌：`struct zswap_pool`（`mm/zswap.c`）内含 `struct zs_pool *zs_pool`（**注意是 `zs_pool`，不是旧资料里的 `zspool`**，`include/linux/zsmalloc.h`）。
- `struct zswap_entry`（`mm/zswap.c`）：字段 `swpentry`、`length`、`referenced`、`pool`、`handle`（zsmalloc 对象句柄）、`objcg`、`lru`——**无 rbtree 节点字段**，索引改由 xarray 直接存指针。

一个换出页的寻址链：`swp_entry_t` → `swp_type` + `swp_offset` → `swap_zswap_tree()` 选 xarray → `xa_load/xa_store/xa_erase(offset)` 得到 `struct zswap_entry *` → `entry->handle` 是 zsmalloc 对象句柄 → `zs_obj_read/zs_obj_write`（`zsmalloc.h`）读写压缩字节。压缩本身走 `crypto_acomp`（`zswap_compress`，`zswap.c`）；`zswap_pool` 还持有一个 `acomp_ctx` 缓冲池（per-CPU 的压缩/解压请求）以避免每页分配。

## store and load Paths

回收路径：`shrink_folio_list()`（`mm/vmscan.c` 的 `pageout()` 分支）→ `pageout()`（`vmscan.c`）→ `swap_writeout()`（`vmscan.c` 调用；定义于 `mm/page_io.c`）→ **`zswap_store()`**（`mm/page_io.c`）。

> ⚠️ 旧资料里的 `swap_writepage` 在 v7.2.7 已重命名为 `swap_writeout`；真正落盘的是 `__swap_writepage`（`page_io.c`）。store 成功即直接返回，**不落盘**；仅当 store 失败 / 禁用才 `__swap_writepage`（`page_io.c`）。

`zswap_store(struct folio *folio)`（`mm/zswap.c`）：**确认参数为 `struct folio *`（folio 化 refactor 已完成）**。流程：检查 `zswap_enabled` → `obj_cgroup_may_zswap` 超限则 `shrink_memcg` → `zswap_check_limits()` → `zswap_pool_current_get` → 按 `folio_nr_pages` 循环调 `zswap_store_page` → 成功 `ret = true`；失败且池已满则 `queue_work(&zswap_shrink_work)`。`zswap_store_page()` 依次：`zswap_entry_cache_alloc`（失败 → `zswap_reject_kmemcache_fail++`）→ `zswap_compress`（压不动/压后不省空间按 `compress_poor` 拒绝）→ `xa_store` → `obj_cgroup_charge_zswap` → `zswap_lru_add`。循环中任一页 store 失败，`zswap_store()` 即放弃本次压缩缓存路径并返回 false，由上层回退到普通 swap 写盘。

`zswap_load(struct folio *folio)`（`zswap.c`）：`xa_load` → `zswap_decompress` → `folio_mark_uptodate` → `xa_erase` + `zswap_entry_free`。**大 folio 在 load 时被拒绝**（`folio_test_large` 直接 `WARN + return -EINVAL`）——当前 zswap 不支撑大 folio 一次性换入；store 侧则是对 folio 内各页逐页循环，每页各有独立 swpentry 与 entry。读源码时以 `folio_test_large` 的拒绝分支为准，不要假设 zswap 内部按 folio 粒度存取压缩对象。

## writeback to the Real Swap Device

池满检测：`zswap_check_limits()` 达到 `zswap_max_pages()`（= `totalram_pages() * max_pool_percent / 100`）时置 `zswap_pool_reached_full`；store 失败时若满则触发 shrink work。

回写完全由 **memcg-aware 的 shrinker** 驱动（不再有旧 `zpool` 的 `evict` 回调）：前端 LRU 是 `static struct list_lru zswap_list_lru`。`zswap_shrinker_scan` → `shrink_memcg_cb`（二次机会算法看 `referenced` 位）→ **`zswap_writeback_entry()`**：分配 swap cache folio → `zswap_decompress` 解压 → `xa_erase` → `__swap_writepage(folio, NULL)` **真正落盘**。计数 `zswap_written_back_pages++`，失败 `zswap_reject_reclaim_fail++`。

为什么需要"二次机会"：压缩页被换入后往往很快再次被换出，若刚存入就被回写，等于白压一次；`referenced` 位在 load 时被置位，shrinker 第一轮遇到 referenced 的 entry 清位放回并继续扫描，第二轮仍未访问才选它回写，尽量保留真正热的压缩页。

### memcg 限制

`struct mem_cgroup` 里两个字段真实存在且语义明确：

- `unsigned long zswap_max;`（`include/linux/memcontrol.h`）：该 memcg 的 zswap 压缩内存上限（字节）。`0` = 拒绝一切新 store；`PAGE_COUNTER_MAX` = 不限。
- `bool zswap_writeback;`（`include/linux/memcontrol.h`）：是否允许该 memcg 的压缩页回写 swap 设备（关掉后不可压缩页会被直接拒）。

对应的 cgroup v2 接口 **`memory.zswap.max` / `memory.zswap.current` / `memory.zswap.writeback` 在 v7.2.7 全部实现**（`memcontrol.c`），仅 cgroup v2 生效（`obj_cgroup_charge_zswap` 内 `cgroup_subsys_on_dfl` 判断）。这与 [cgroup 内存控制 memcg](/docs/CS/OS/Linux/mm/memcg.md?id=limit-interface-cgroup-v2) 的 `zswap` 统计口径一致。

## User ABI and Observability

`/sys/module/zswap/parameters/`（v7.2.7 实测）：

| 参数 | 默认 | 含义 |
| :--- | :--- | :--- |
| `enabled` | **OFF**（`IS_ENABLED(CONFIG_ZSWAP_DEFAULT_ON)`，而该 Kconfig 无 `default y`） | 总开关 |
| `compressor` | **`lzo`**（`ZSWAP_COMPRESSOR_DEFAULT_LZO`） | 压缩算法，可用 `zswap.compressor=` 覆盖 |
| `max_pool_percent` | `20` | 压缩池占物理内存的最大百分比 |
| `accept_threshold_percent` | `90` | 池满后恢复接收新页的阈值：低于该比例才重新接收 |
| `shrinker_enabled` | OFF（`CONFIG_ZSWAP_SHRINKER_DEFAULT_ON` 默认 n） | 是否启用基于压力的 shrinker |

> ⚠️ v7.2 **没有** `non_same_filled_pages_enabled` 参数——旧资料里"same-filled page 直接存"的机制已迁出 zswap，零页由 `is_folio_zero_filled` + `swap_zeromap_folio_set` 在 `swap_writeout` 中先于 zswap 处理（`page_io.c`）。也**没有** `zswap_zpool` 参数：zsmalloc 是唯一且硬编码的后端。

`/sys/kernel/debug/zswap/`（`zswap_debugfs_init`，`zswap.c`）暴露：`pool_limit_hit`、`reject_reclaim_fail`、`reject_alloc_fail`、`reject_kmemcache_fail`、`reject_compress_fail`、`reject_compress_poor`（于 `-ENOSPC` 自增）、`decompress_fail`、`written_back_pages`、`pool_total_size`、`stored_pages`、`stored_incompressible_pages`。

| 指标 | 含义 | 怎么读 |
| :-- | :-- | :-- |
| `stored_pages` / `pool_total_size` | 当前缓存页数与占用字节 | 比值即平均压缩后大小 |
| `pool_limit_hit` | 触达 `max_pool_percent` 的次数 | 持续增长 = 池太小或负载太重 |
| `written_back_pages` | shrinker 解压回写 swap 的页数 | 高 = 缓存击穿、回写频繁，需权衡池大小 |
| `reject_compress_poor` | 压缩后没省多少被拒 | 高 = 页面多为不可压缩数据，换算法/降低池期望 |
| `reject_alloc_fail` / `reject_kmemcache_fail` | zsmalloc 或 entry 缓存分配失败 | 高 = 内存压力大，zswap 自身也在抢内存 |
| `decompress_fail` | 解压失败 | 非零需警惕，通常伴随内存/硬件异常 |

## Tuning and Troubleshooting

- **开启**：运行时 `echo Y > /sys/module/zswap/parameters/enabled`（需模块/内核支持 `CONFIG_ZSWAP=y/m`），或内核参数 `zswap.enabled=1 zswap.compressor=zstd zswap.max_pool_percent=30`；
- **算法选择**：`lzo` 快但压缩率一般；`zstd` 压缩率高但 CPU 开销更大；`lz4` 更快一些。CPU 富余、IO 紧的机器用 `zstd`，CPU 紧张的用 `lzo`/`lz4`；
- **池大小**：默认 20% 物理内存。设太大等于用内存换 IO，可能挤压工作集导致更多回收；设太小则频繁触顶回写。看 `pool_limit_hit`/`written_back_pages` 与整体内存压力决策；
- **与 zram 怎么选**：有真实 swap 盘（NVMe/SATA swap 分区）→ zswap 可作为前端缓存减少写盘与读盘；没有 swap 盘或希望纯内存换出 → zram 作为 swap 后端；两者也可以叠加（zswap 前端 + zram 后端），但会双重压缩、CPU×2，一般不推荐；
- **容器场景**：给容器设 `memory.zswap.max` 与 `memory.zswap.writeback`，防止某容器用压缩缓存挤占全机池；不开 writeback 时超限直接拒 store，匿名页仍走普通 swap 写盘；
- **常见故障**：`swapon` 后看不到收益 → 检查 `enabled` 是否仍为 N；`zswap_store` 失败率高 → 看 debugfs 的 reject 项定位是压缩失败、分配失败还是 kmemcache；回写风暴 → 池命中上限且 shrinker_enabled 触发，调大池或降低匿名页压力。

## Interaction with the MM Chain

- **vs [Reclaim](/docs/CS/OS/Linux/mm/Reclaim.md?id=shrink_folio_list-decision-tree-for-keeping-or-evicting-a-single-page)**：匿名页回收经 `shrink_folio_list → pageout → swap_writeout`，在 `swap_writeout` 内先 `zswap_store`；store 成功即不落盘。这正是"匿名页先压缩再换出"的完整路径——压缩池占用的是**内存**，所以 `max_pool_percent` 实质是在"省 swap IO"与"占内存"之间取平衡。
- **vs [memcg](/docs/CS/OS/Linux/mm/memcg.md?id=limit-interface-cgroup-v2)**：`memory.zswap.{max,current,writeback}` 三接口把压缩缓存纳入 cgroup 记账，容器场景可单独限某组的压缩占用。
- **vs [Swap](/docs/CS/OS/Linux/Swap.md)**：zswap 是 swap 设备的**前端**，不是 swap 本身；store 失败时最终仍走 `__swap_writepage` 落到真实设备。
- **zswap vs zram**：zram 在 `drivers/block/zram/` 是压缩块设备、自身即 swap 后端；zswap 不取代 swap 设备，只是它前面的一层压缩缓存，两者代码层无共用抽象。

## Versions and Changes

- 引入版本：3.11（2013）。**默认不启用**。
- v7.2 已确认的变化（与旧资料差异大）：
  1. **folio 化**：`zswap_store/load` 收 `struct folio *`；
  2. **multi-tree xarray**：`zswap_trees[]` 取代单一 rbtree；
  3. **zpool 抽象 + zbud 后端移除**：`struct zs_pool` 直接内嵌；
  4. **memcg-aware shrinker**：`zswap_shrinker` + `zswap_list_lru`（`list_lru_init_memcg`）取代旧自有 shrinker；
  5. **`swap_writepage` → `swap_writeout`** 重命名（`page_io.c`）；
  6. **same-filled → swap zeromap**：零页改走 `swap_zeromap_folio_set`；
  7. **大 folio**：store 逐页循环、load 拒绝大 folio。

## Links

- [内存管理知识地图（mm 枢纽）](/docs/CS/OS/Linux/mm/README.md)
- [内存回收 Reclaim](/docs/CS/OS/Linux/mm/Reclaim.md?id=shrink_folio_list-decision-tree-for-keeping-or-evicting-a-single-page) — 匿名页换出先经 zswap_store
- [cgroup 内存控制 memcg](/docs/CS/OS/Linux/mm/memcg.md?id=limit-interface-cgroup-v2) — memory.zswap.* 三接口
- [Swap 交换](/docs/CS/OS/Linux/Swap.md) — zswap 是 swap 设备的前端缓存
- [CMA](/docs/CS/OS/Linux/mm/CMA.md)

## References

1. [zswap (admin-guide)](https://www.kernel.org/doc/html/latest/admin-guide/mm/zswap.html)
2. [LWN — The compression ratio (zswap 压缩基准讨论)](https://lwn.net/Articles/751795/)
3. [zswap 补丁检索 (lore.kernel.org)](https://lore.kernel.org/linux-mm/?q=zswap)