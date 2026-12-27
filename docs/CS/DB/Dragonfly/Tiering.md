# Tiering

> [!IMPORTANT]
> 本文以 Dragonfly **v2.2.1** 为基线。

## What It Solves

单机能装的内存有限，而 SSD 便宜得多且 NVMe 的读延迟只有几百微秒级。Tiering 的思路是：**热数据在内存，冷 value 在 SSD，key 与索引永远在内存**。

这样得到的容量曲线很陡：键的数量受内存限制（索引必须常驻），但**值的总量可以接近磁盘容量**。对"键多、值大"的负载（图片元数据、会话快照、文档片段），这是最划算的一档。

注意边界：tiering 不是持久化，也不是 AOF。它管的是"内存与 SSD 之间的数据搬迁"，不保证重启后还在（SSD 上的内容与快照是两回事）。

## Thresholds

| 参数 | 默认 | 作用 |
|---|---|---|
| `tiered_offload_threshold` | 0.5 | 空闲内存比低于此值开始 offload |
| `tiered_upload_threshold` | 0.1 | 空闲比低于此值停止 upload（只出不进） |
| `tiered_max_pending_bytes` | 256 KB | 在途读写总量上限（背压） |
| `tiered_max_file_size` | 0（自动） | 单个数据文件上限 |
| `tiered_prefix` | — | 数据文件路径前缀（建议 NVMe） |
| `tiered_repack_scan_budget_us` | 0（禁用） | 碎片整理扫描的 CPU 预算 |
| `tiered_repack_max_reads` | 10 | 单轮 repack 最多读几次 |
| `tiered_repack_acceptable_waste` | 2 | 可接受的浪费比例 |

两个阈值构成**滞回**：低于 50% 开始往盘上搬，低于 10% 时连 "把冷数据读回内存" 都不允许（`upload` 停止）——只剩 offload。没有这条滞回，内存会在阈值附近反复抖动（搬下去又读回来），把 SSD 打成随机读的靶子。

`tiered_max_pending_bytes=256KB` 是全局在途上限，它的角色是**背压**：在途 I/O 超过 256KB 时，新的 offload/read 请求被延后，同时还会节流快照序列化与 defrag。这条设计让 tiering 不会把内存带宽和 io_uring 队列吃干。

## Small Bins

小 value 直接按 4KB 页写盘是灾难：一个 20 字节的 value 占一页，浪费 99.5%。所以有一个小对象装箱层：

> accumulate small values into larger bins that fill up 4kb pages

小 value 先攒进 4KB 的 bin，bin 满了才落盘。这让"值很小但键极多"的负载也能用 tiering，代价是一个 bin 里混着不同 key 的 value，读一个要读一整页——即以**读放大**换**写放大与空间浪费**。

`tiered_max_pending_stash_bytes` 这个 flag 已弃用（被 `tiered_max_pending_bytes` 取代），老配置文件里出现时要清理。

## Disk Storage Interface

`src/server/tiering/disk_storage.h` 把 SSD 抽象成 4 个动作：

| 动作 | 语义 |
|---|---|
| `PrepareStash` | 预留一段空间，返回可写的 slice |
| `Stash` | 提交写入（异步完成） |
| `Read` | 异步读一段 |
| `MarkAsFree` | 标记一段可回收 |

三件事值得注意：

1. **写入是"预留 + 提交"两段式**。这是为了在一次 I/O 里连续写多个 value（合批），也是崩溃时能判断"哪些区域写了但没提交"的基础。
2. **空间管理用 extent tree**（`ExternalAllocator` + `extent_tree`），不是简单的空闲链表——因为要支持"任意大小区间的分配与合并"，避免大 value 把空间切碎到无法复用。
3. **`RegisteredSlice`** 表示"已登记但还没落盘"的 slice，它同时存在于内存视图与磁盘视图中。`Stats` 结构暴露的字段正好对应这几类状态：

```
allocated_bytes, capacity_bytes, pending_stash_bytes, pending_read_bytes,
segment_bytes, large_allocated_bytes, free_extent_bytes
```

排障时看 `pending_stash_bytes` / `pending_read_bytes` 是否长期贴着 `tiered_max_pending_bytes`——贴着就说明在打满背压，写放大已经到瓶颈。

## Interaction with Pipeline Squashing

官方文档明确提示：**`pipeline_squash` 与 tiering 配合不佳，建议把 `pipeline_squash` 设为 0**。

原因是两者的批处理目标冲突：压扁希望"一次调度执行一大批命令"，tiering 希望"一次 I/O 搬一大批数据"。压扁把命令打散到不同 shard 后，每个 shard 只拿到零散几条，凑不出足够大的 I/O，于是每次 offload 只有几百字节，SSD 的 IOPS 被浪费在小写上。

这是一个典型的"两个优化互相拆台"的例子：**开 tiering 就关压扁**，让 shard 上的命令流保持连续，攒批才攒得起来。

## List Tiering

list 有一对独立参数：

| 参数 | 默认 | 含义 |
|---|---|---|
| `list_tiering_threshold` | 0（关闭） | list 多大开始分块下沉 |
| `list_tiering_prefetch_depth` | 0（关闭） | 预读多深 |

list 的特殊性在于"两端活跃、中间冰冷"：`LPUSH`/`RPOP` 只碰头尾，中间几百万个元素可能永远不被访问。所以 list tiering 是**按段下沉**而不是按元素，`prefetch_depth` 则决定"读到某段时顺便把邻段也拉上来"，用预读换后续的命中。

## Defrag on Disk

SSD 上的空间也会碎片化：删掉的 value 留下空洞，新 value 塞不进去就只能在尾部追加。所以有一个可选的 repack 扫描：

- `tiered_repack_scan_budget_us=0` 默认禁用（因为它是纯 CPU 消耗）；
- 打开后每轮最多读 `tiered_repack_max_reads=10` 次；
- 当"浪费"超过 `tiered_repack_acceptable_waste=2` 倍时才真的搬。

这条路径的取舍很明确：**用后台 I/O 换空间利用率**，在磁盘快满时才值得开。

![图 10. 内存与 SSD 之间的搬迁与背压：读法——先看两个阈值形成的滞回带，再看 256KB 背压闸卡在哪里](./img/dragonfly-tiering.svg)

## Summary

- key 与索引常驻内存，冷 value 下沉 SSD，容量受"键数 × 索引大小"约束。
- 两个阈值（0.5 / 0.1）构成滞回，避免内存抖动与来回搬。
- 256KB 在途上限是全局背压，同时节流快照与 defrag。
- 小 value 装箱进 4KB bin，用读放大换空间利用率。
- 磁盘写入是"预留 + 提交"两段式，空间由 extent tree 管理。
- 开 tiering 就关 `pipeline_squash`，否则攒不出大 I/O。
