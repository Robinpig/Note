> [!IMPORTANT]
> 本篇符号、字段与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

单个列族的内存上限很好算：`write_buffer_size × max_write_buffer_number`（默认 64 MB × 2）。但真实进程里这个乘法会失控：

| 场景 | 不受管时的实际内存 |
| :--- | :--- |
| 20 个列族，各 64 MB × 2 | 2.5 GB，且随列族数线性增长 |
| 一个进程开 5 个 DB 共用一块机器 | 各自算各自的，总账没人管 |
| 同一份数据被 3 个 `Secondary` 实例打开 | 三份 MemTable 各自按上限吃内存 |

`WriteBufferManager` 就是把这笔账**收归一个对象**：谁 `ReserveMem` 都要记账，全局超过预算就触发刷盘，超得更多就停写。它管的是**MemTable 的内存**，不管 block cache、不管 SST 读缓冲——那些在一个统一的 Cache 里自己算。

![图 1. 共享内存预算的三个动作：读法——左半是「记账（Reserve/ScheduleFree/Free）」的两层计数器，右半是「超限后的三档反应（多刷一块、跨库挑最大、全局停写）」](./img/rocksdb-wbm.svg)

## Two Buckets

账本里有两个计数器，差值就是「正在被 flush 的那部分」：

| 计数器 | 含义 | 增 | 减 |
| :--- | :--- | :--- | :--- |
| `memory_used_` | 所有 MemTable 占用的总字节（含 immutable） | `ReserveMem` | `FreeMem`（flush 完成、数据落盘后） |
| `memory_active_` | **尚未安排释放**的字节（active + 已排入 flush 队列） | `ReserveMem` | `ScheduleFreeMem`（决定要 flush 时提前扣） |

三段语义的用意各不相同：

- `ReserveMem(mem)`：写线程分配 MemTable 内存前先记账，返回记账前的总量，供调用方判断「这次分配是否跨过了某个阈值」。
- `ScheduleFreeMem(mem)`：MemTable 被封存、flush 已排队，但字节还没真释放。此时它从「活跃」里扣掉，但仍计入总量——**避免同一块内存被算两次而触发多余的 flush**。
- `FreeMem(mem)`：flush 真正完成，总量与活跃同时回落到真实值，并顺手检查停写是否可以解除。

### ShouldFlush 的两个条件

```text
if (active > buffer_size * 7/8)                                   → flush
if (used >= buffer_size && active >= buffer_size / 2)             → flush
```

第二个条件带一个反直觉的兜底：**当已经有超过一半的内存正在被 flush 时，不再追加触发**。理由写在注释里——继续加压只会让后台队列更长，不会让内存更快回落，不如停住等。

`SetBufferSize(new_size)` 会同时把 `mutable_limit_` 重算成 `new_size * 7/8`，然后检查停写能否解除、并让跨库调度的缓存失效。`buffer_size = 0` 表示**不设上限**：此时 `ShouldFlush()` 恒为 true（只按列族自己的 `write_buffer_size` 走），`memory_usage()` 也不再是有效读数。

### ShouldStall

停写只在 `allow_stall = true` 且 `memory_used_ >= buffer_size` 时发生。触发后**所有共享这个 manager 的 DB 的所有写线程一起停**，因为预算本来就是共享的；释放到预算以下才一起放行。

历史上有一次重要变更值得记住：早期版本里 `allow_stall = false` 的 manager 仍会通过「把 MemTable 数顶到上限」间接造成停写；现在不是了——**不开 `allow_stall` 就真的不会停写，代价是内存可能超出预算**。这是一个明确的取舍：延迟可控 vs 内存可控。

## Costing to a Cache

如果构造时传了 `cache`，`WriteBufferManager` 不再只用原子变量记账，而是把 MemTable 占用**折算成 block cache 里的 dummy entry**（`CacheReservationManager`）：

- 好处是**一份内存只被一个预算管**：MemTable 涨，cache 的可用空间同步缩，不会出现「cache 按自己的容量算、MemTable 按自己的容量算、两者相加超物理内存」。
- 折算粒度很粗（历史实现从 1 MB 调到 256 KB），目的是减少 `UpdateCacheReservation` 的调用频率。
- 记账失败被显式吸收：`UpdateCacheReservation` 的错误被 `PermitUncheckedError()` 吞掉。代码注释承认这是缺陷——「理想情况应该拒绝这次分配」，但当前实现选择不让记账失败变成写入失败。

`dummy_entries_in_cache_usage()` 就是这部分虚拟占用的读数，它和 `memory_usage()` 应该大致同步；两者长期背离说明 cache 侧的清退压力过大。

## Stall Queue

停写不是自旋等待，而是一个队列：

1. `BeginWriteStall(&stall)`：持锁**再检查一次**停写条件，仍成立才把 `StallInterface` 挂到队尾并置 `stall_active_`。
2. 若入队后节点立刻被消费掉（说明条件已缓解），直接 `Signal()` 返回，不睡。
3. `MaybeEndWriteStall()`：在 `FreeMem`、`SetBufferSize`、`SetAllowStall` 三处调用。条件解除后置 `stall_active_ = false`，**唤醒队列里的全部节点**。
4. `RemoveDBFromQueue`：DB 关闭时把残留节点摘掉，避免唤醒已销毁对象。

`StallInterface` 只有 `Block()` 与 `Signal()` 两个方法，DB 实例持有它的具体实现——这是「manager 不认识 DB 类型」的解耦点。

## Flush Policies

11.12 起，manager 超预算时**刷哪一块**变成可选项（`WriteBufferFlushPolicy`）：

| 策略 | 选谁 | 适用 |
| :--- | :--- | :--- |
| `kFlushOldest` | 最老的 mutable MemTable（历史默认） | 单列族、写入均匀，语义最直观 |
| `kFlushLargest` | 当前 DB 中**最大**的 mutable MemTable | 多列族、写入倾斜：先回收大头 |
| `kFlushLargestAcrossDBs` | 所有共享 manager 的 DB 里**可回收内存最多**的那个 | 多租户/多 DB 共用预算，防止某个小 DB 反复被牺牲 |

策略属于 manager 本身，**不写进序列化的 `DBOptions`**——它是共享对象的属性，不是单个库的属性。`SetFlushPolicy` 会走 registry 的 `PolicyChanged`，切换策略时缓存的可选候选全部失效。

## Cross-DB Coordination

`kFlushLargestAcrossDBs` 是三者中唯一需要「跨库比较」的，因此需要每个 DB 一份可比较的记账——`FlushInitiator`：

| 字段 | 含义 |
| :--- | :--- |
| `total_mutable_mem` | 该 DB 全部 mutable MemTable 的字节数 |
| `largest_flushable_cf_mem` | 该 DB 内**最大且可刷**列族的字节数 |
| `waiting_immutable_mem` | 已封存但未完成的字节（只在持 DB mutex 时变化） |
| `flushable_mem_accurate` | 上面两个值是否可信；不可信时只能用粗口径 |
| `has_ineligible_cf` | 是否存在不可刷的列族（如被手动压缩占用） |
| `flushable` / `has_flushable_cf` | 该 DB 当前是否值得被选中 |

`GetFlushableMemUsage()` 的三档口径就是这张表的用途：

1. 不可刷（`flushable` 或 `has_flushable_cf` 为假）→ 返回 0，直接排除；
2. `atomic_flush = true` 或精度标记为假 → 退化成 `total_mutable_mem + waiting_immutable_mem`（大且保守）；
3. 精度可信 → 用 `largest_flushable_cf_mem`（真正能一次回收的量）。

### 为什么这一层这么复杂

跨库调度要同时满足三件互相冲突的事：**选得准**（按可回收量排序）、**不拖慢**（不能每次都全量扫所有 DB 的列族）、**不出错**（选中的 DB 可能刚好正在关闭或已在压缩中）。实现用四个手段顶住：

- **排序快照 + 代数校验**：候选按可回收内存排序成快照，发布时比对 `registry_generation`；期间有 DB 注册/注销就让快照作废重来。
- **工作周期节流**：`kFlushWorkCycleMicros = 20 ms`。硬上限下，全局每个周期最多放行**一个**本地 flush（`TryAcquireLocalFlush` 用 CAS 抢占 `local_flush_deadline_micros_`），避免所有被停的 DB 同时自抢救、把磁盘打满。
- **租约与占位**：真正下发前把 `flush_job_outstanding` 置位，同时在 `outstanding_flush_handoffs_` 计数，上限 **4**（`kMaxOutstandingFlushHandoffs`）；某个 DB 卡住不返回时，`ExpireFlushHandoffLease` 让租约过期，后续可以跳过它继续选别人。
- **队首资格**：被停写的 DB 只有在停写队列**队首**时才有资格抢本地 flush，防止后排 DB 抢先自救、队首永远等不到。

还有一个细节：`GetFlushInitiatorReportBytes()` 把「每个 MemTable 上报多少字节才更新一次排名」定为 `buffer_size / 64`，并夹在 `[16 KiB, 4 MiB]` 之间。这是「摊销发布成本」的旋钮——报得太细，每次分配都要抢同一批原子量；报得太粗，排名失真。

## Sizing

一个够用的估算顺序：

1. 先定**总预算**：`buffer_size ≈ 进程可用内存 × (0.3 ~ 0.5)`，剩下的留给 block cache、索引过滤器、SST 读缓冲。
2. 再定**单族形状**：`write_buffer_size` 太小会让 L0 文件碎、压实次数暴涨；太大则 immutable 表占用时间变长，恢复也变慢。
3. 校验 **族数 × 2 × write_buffer_size ≤ buffer_size**（乘 2 是 active + immutable）。
4. 决定**是否开 `allow_stall`**：开则延迟有天花板、内存有保证；不开则相反。开了还要确认 `max_background_flushes ≥ 1`，否则停写解除得极慢。

一个常见错配：`buffer_size` 给得比「所有列族默认上限之和」还小，但没开 `allow_stall`——结果是预算形同虚设，`ShouldFlush` 频繁触发而写线程从不等待，flush 队列被反复加压。

## Observability

| 读数 | 含义 |
| :--- | :--- |
| `memory_usage()` | 总量；`buffer_size = 0` 时无意义 |
| `mutable_memtable_memory_usage()` | 活跃量；与总量的差值就是「在 flush 中的量」 |
| `dummy_entries_in_cache_usage()` | 折算进 cache 的虚拟占用 |
| `IsStallActive()` | 当前是否处于停写状态 |
| `rocksdb.cur-size-all-mem-tables` | 属性接口的等价读数（单库视角） |

排查「内存涨但没停写」时看第一步的差值：差值长期大于总预算的一半，说明后台 flush 跟不上，此时加大 `max_background_flushes` 或降 `write_buffer_size` 都比调 `buffer_size` 有效。

## Version Notes

| 版本 | 变化 |
| :--- | :--- |
| 11.12 | 新增 `WriteBufferFlushPolicy`（三种策略，含跨库批量挑最大），带 C/Java 绑定 |
| 11.1 | 新增 `enforce_write_buffer_manager_during_recovery`（默认 **true**）：WAL 回放期间的 MemTable 也计入预算 |
| 较早 | `SetBufferSize` 动态调整；`SetAllowStall` 运行时可切换；`allow_stall = false` 不再隐式停写 |

## References

1. [Source: `include/rocksdb/write_buffer_manager.h`](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/write_buffer_manager.h)
2. [Source: `memtable/write_buffer_manager.cc`](https://github.com/facebook/rocksdb/blob/v11.14.0/memtable/write_buffer_manager.cc)
3. [Source: `include/rocksdb/cache.h`](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/cache.h)
4. [Wiki: RocksDB Wiki](https://github.com/facebook/rocksdb/wiki)
