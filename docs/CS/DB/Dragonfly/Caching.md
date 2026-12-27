# Caching

> [!IMPORTANT]
> 本文以 Dragonfly **v2.2.1** 为基线。

## Two Postures

Dragonfly 有两种运行姿态，切换成本极低但语义差别很大：

| 姿态 | `cache_mode` | 满内存时的行为 |
|---|---|---|
| 数据库 | `false`（默认） | 插入失败，返回 `OOM` |
| 缓存 | `true` | 淘汰旧键，插入成功 |

这不是"一个开关对应一个策略"，而是改了三件事：插入路径是否允许淘汰、心跳是否做淘汰、心跳是否按 RSS 做紧急淘汰。所以默认姿态下**没有任何自动淘汰**——这跟 Redis 默认 `noeviction` 一致，但 Redis 里你能选 8 种 `maxmemory-policy`，Dragonfly 只给了"淘汰"与"不淘汰"两档。

## Eviction Is Not LRU

v2.2 的淘汰策略与 1.x 完全不同。定位到 `db_slice.cc` 的 `PrimeEvictionPolicy::Evict`，读到的顺序是：

1. 用 `key_hash % kNumStashBuckets` 选一个 stash 桶；
2. 从桶尾（`last_slot_it`）往前找候选；
3. 跳过 `IsSticky()` 的键；
4. 跳过**正被事务锁定**的键（`trans_locks.Find(LockTag(key))`）；
5. 跳过**尚未序列化**的桶（`CanDeleteWithoutBlocking` + `IsBucketSerialized(version)`）；
6. 找到就删，删除动作包在 `journal::DisableFlushGuard` 里，避免淘汰本身触发 journal 写入。

这条路径里**没有任何访问时间戳比较**——它不是 LRU，也不是 LFU，更不是 2Q（旧文档里的 2Q/LFRU 是历史口径，v2.2 已不存在）。它就是"在哈希桶尾找一个能删的"。

这样做的理由是延迟可控：LRU 需要维护双向链表并原子更新访问序，而 Dragonfly 在分片内无锁、在分片间并行，维护全局访问序会立刻变成瓶颈。代价是**命中率不如真 LRU**——对访问极度倾斜的负载，桶尾淘汰可能反复删掉即将被访问的键。

## Heartbeat Eviction

淘汰不由插入触发，而由**心跳**触发：

| 参数 | 默认 | 作用 |
|---|---|---|
| `enable_heartbeat_eviction` | true | 心跳时做淘汰 |
| `enable_heartbeat_rss_eviction` | true | 心跳时按 RSS 做紧急淘汰 |
| `max_eviction_per_heartbeat` | 100 | 每次心跳最多删多少键 |
| `max_segment_to_consider` | 4 | 每次最多看几个段 |
| `eviction_memory_budget_threshold` | 0.1 | 可回收预算低于 10% 才开始 |
| `background_heartbeat` | false | 心跳是否在后台线程跑 |

"预算"是这个设计的关键词：`eviction_memory_budget_threshold=0.1` 意思是**只有当剩余可回收空间低于 10% 时才动手**，而不是每轮都删满 100 个。这让淘汰成为"批量、稀疏、可预测"的动作，而不是插入路径上的同步开销。

`background_heartbeat=false` 意味着心跳跑在 shard 线程上，所以**淘汰的 CPU 开销仍然占分片的命令处理时间**——只是从"每条插入"摊到了"每次心跳"，且单次有 `max_eviction_per_heartbeat` 上限。

## RSS Guard

`maxmemory` 是引擎自己的账本，RSS 是操作系统的账本，两者会漂移（碎片、分配器缓存、tiering 缓冲都会让 RSS 高于账本）。所以另有一道守卫：

守卫由 flag `rss_oom_deny_ratio`（默认 1.25）控制，判定写在 `server_state.cc`：

```cpp
if (used_mem > limit || (rss_oom_deny_ratio > 0 && rss_mem > limit * rss_oom_deny_ratio)) {
```

当 RSS 超过 `maxmemory × 1.25`：

- 新写入返回 `OOM`（`DENYOOM`）；
- 主端口**拒绝新连接**（避免连接本身继续吃内存）。

这道守卫的意义在于：宁可拒绝服务，也不要被 OOM killer 杀掉整个进程——后者会丢掉所有数据并触发全量同步，代价高一个数量级。

## Sticky Keys

`IsSticky()` 是 `CompactObj` 上的一个 bit，带这个位的键不会被淘汰。用户侧入口是 `STICK key [key ...]` 命令，存量键由 `OpStick` 置位、`COPY`/`RESTORE` 会把这个位一起带过去（`serialized_value_->sticky`）。

它的用途是保住"结构性命中率"的键：一旦某个键被淘汰就会引发雪崩（例如集群槽映射、会话根键），把它设成 sticky 比调淘汰策略更有效——因为它把"不要动这些"从概率问题变成了确定问题。

## Table Growth and Defrag

淘汰只管"删多少"，不管"表结构占多少"。后者有两个旋钮：

| 参数 | 默认 | 含义 |
|---|---|---|
| `table_growth_margin` | 0.15 | 目录/表的预留增长余量 |
| `cluster_flush_decommit_memory` | false | `FLUSHALL` 后是否把内存还给 OS |

`table_growth_margin` 的作用是减少分裂频率：给表留 15% 的余量，插入时就不必每次都分裂。代价是闲置时多占 15%。

碎片整理与淘汰是两条独立路径：淘汰删键释放内存，defrag 把仍存活的键搬到新段以减少碎片。defrag 需要"段内无活跃迭代器"，所以它与 `SCAN`、快照天然互斥。

![图 7. 缓存姿态下的内存闭环：读法——从写入到 OOM 守卫，一共四道闸](./img/dragonfly-caching.svg)

## Summary

- `cache_mode=false` 是默认，没有任何自动淘汰；`true` 才启用淘汰。
- v2.2 的淘汰不是 LRU/LFU/2Q，而是"在哈希桶尾找一个可删的键"。
- 淘汰由心跳批量触发，有预算阈值（10%）与单次上限（100 键）。
- RSS 超过 `maxmemory × 1.25` 时拒绝写入并拒新连接，用"拒绝服务"换"不被 OOM kill"。
- sticky 键提供确定性的保护，比调策略更可靠。
- 淘汰与 defrag 是两条独立路径，defrag 与迭代/快照互斥。
