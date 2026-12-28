## Introduction

slab 的内存一旦按页分给某个 class，就不再属于别的 class。冷热分布变化时（比如昨天的小对象变成今天的大图片），唯一的自救手段是**把整页从冷 class 搬到热 class**。这套机制分两层：`slab_automove.c` 负责**决定搬哪一页**，`slabs_mover.c` 负责**真的搬**。

> [!IMPORTANT]
> 基线 Memcached 1.6.47（tag `1.6.47`，commit `0f8c174`），默认 `slab_reassign` 开、`slab_automove = 1`、`slab_automove_window = 10`、`slab_automove_ratio = 0.8`。

![图 1. automove 的判据与搬页三步——读法：先看窗口里怎么选出源和目标，再看搬页为什么可能反复失败，最后决定 window/ratio 往哪边调。](./img/mc-automove.svg)

## Why Pages Cannot Move Freely

一个 page 被切成 N 个等长 chunk（`perslab`），N 由 class 的 chunk 尺寸决定。这个「等长」是整个 slab 设计的基石，也是它的枷锁：

- 好处：分配/释放是 O(1)、无外部碎片、指针算术定位。
- 代价：**class 之间不能共享空闲 chunk**，一个 class 空了也只空自己那一份页。

于是有两种解法：`extstore`（把 value 挪到盘上，见 [Extstore](/docs/CS/DB/Memcached/Extstore.md)）和页搬迁（把整页挪给别的 class）。后者更通用，但必须处理「页上还有活数据」的问题——这就是 mover 的复杂度来源。

## Decision

`slab_automove_run()` 是纯函数式的判据：给定两个时刻的统计快照，输出 `(src, dst)` 或 `(-1, -1)`。它的输入是**滑动窗口**，每个 tick 往窗口里写一条 `window_data`：

| 字段 | 含义 |
| :-- | :-- |
| `age` | 该 class 最老 item 的年龄（来自 `stats items`） |
| `evicted_ratio` | 本 tick 该 class 的淘汰数占全局淘汰数的比例 |
| `evicted_seen` | 本 tick 是否发生过淘汰 |
| `dirty` | 本 tick 是否有「长页」「OOM」这类结构性变化 |

判据有两条，方向相反：

1. **搬给热的**：找 age 最大的 class 作为 `src`（且它至少有 2 页，`MIN_PAGES_FOR_SOURCE`），找 age 最小且**本窗口内确实在淘汰**的 class 作为 `dst`；仅当 `youngest_age < oldest_age × slab_automove_ratio` 才执行。`ratio = 0.8` 意味着「热 class 的年龄不到冷 class 的八成」才算值得搬——把 ratio 调小，搬页更保守。
2. **退回池子**：某 class 的空闲 chunk 超过 2.5 页（`MIN_PAGES_FOR_RECLAIM`），且窗口内没有 dirty 记录、且内存已到上限，就把整页退回 global page pool（`dst = 0`），让后来的 class 有机会拿。

两个必须记住的边界：窗口必须**填满一整轮**（`window_cur > window_size`）才开始决策，所以刚启动或刚重启后不会立刻搬页；窗口没填满前任何「它怎么不动」的疑问都是正常的。

### Algorithm Versions

| `slab_automove` | 含义 |
| :-- | :-- |
| 0 | 关闭自动搬页，只保留手工 `slabs reassign` |
| 1 | 默认版：上面的窗口 + 年龄比判据 |
| 2 | extstore 感知版：额外把 extstore 页计入全局池水位，用 `slab_automove_freeratio` 控制「全局池要留多少空闲页」 |

## Execution

`slabs_mover.c` 里的搬页是一个独立的 `slab_rebalance_thread`，一次只处理**一页**，分三步：

### 1. Prep

先申请一块 spare chunk（`slab_rebalance_alloc(..., MC_NO_NEWPAGE)`）。如果内存已满、拿不到，就 busy-loop 几轮等别人释放——源码注释直言这是为了「让已经腾出来的内存有机会被发现」。

### 2. Move

按 chunk 步长从页首走到页尾，每个位置调一次 `slabs_locked_callback()` 拿到「这个 item 现在什么状态」，然后分支处理：

| 状态 | 处理 |
| :-- | :-- |
| `MOVE_FROM_SLAB` | 本来就是空位，标记完成 |
| `MOVE_PASS` | 已被释放/解链，标记完成 |
| `MOVE_BUSY` / `MOVE_BUSY_UPLOADING` / `MOVE_LOCKED` | 计数 busy，跳过 |
| `MOVE_BUSY_ACTIVE` / `MOVE_FROM_LRU` 且已过期或已 flush | 直接 `do_item_unlink` 丢弃 |
| 同上但还活着，`refcount == 2` | `slab_rebalance_rescue()` 原地搬到 spare chunk |
| 同上但 `refcount > 2` | 说明有别的线程正在读写，登记为待救（`active_rescue`）并计 busy |

走完一页若还有 busy 项，**从头重扫**，并把退避时间翻倍（上限由 `backoff_max` 约束）。这就是为什么热页可能永远搬不动：每次扫到一半就有新的读写者进来。

### 3. Finish

页清空后 `slabs_finalize_page_move()` 把页从源 class 的页表摘掉、挂到目标 class，累计 `slabs_moved`，恢复被暂停的维护线程。

## Knobs and Observability

| 入口 | 作用 |
| :-- | :-- |
| `slabs reassign <src> <dst>` | 手工搬一页（`SLABS_REASSIGN_ALLOW_EVICTIONS`）；返回 `OK` / `BUSY` / `BADCLASS` / `NOSPARE` / `SAME` |
| `slabs automove <0\|1\|2>` | 切换算法版本 |
| `slabs automove ratio <f>` | 改年龄比阈值（默认 0.8） |
| `slabs automove window <n>` | 改窗口长度，允许 3~1800（默认 10） |
| `slabs automove freeratio <f>` | 仅 v2：全局池空闲页水位 |

| 指标 | 读法 |
| :-- | :-- |
| `slabs_moved` | 累计成功搬页数；长期为 0 说明判据从未触发或一直搬不动 |
| `slab_reassign_busy_items` | busy 项计数，高说明页太热 |
| `slab_reassign_busy_loops` | 整页重扫次数，高说明在「扫—失败—再扫」上空转 |
| `slab_reassign_rescues` / `chunk_rescues` | 成功救走的 item 数与分块救走数 |
| `slab_reassign_running` | 是否有搬页正在进行（并发请求会返回 BUSY） |

判断调参方向的顺序是：先看 `slabs_moved` 是否在涨；不涨再看 `busy_loops`；`busy_loops` 也高，说明瓶颈不是判据而是**页太热搬不动**——此时正确动作往往是加大 `window`（让判据更慢更稳）或直接给够内存，而不是把 ratio 调激进。

## Interaction with Other Subsystems

- **与 eviction**：搬页会驱逐页上的冷 item（手工 reassign 允许驱逐；自动搬页只搬 refcount==2 的、或丢弃已过期的）。因此搬页本身会推高 `evictions`，别把它误读成「内存不够」。
- **与 extstore**：extstore 也在从 COLD 尾部搬 item，两者都会触发 `lru_pull_tail`，存在竞争；这也是 `slab_automove = 2` 存在的原因——它把 extstore 页纳入水位计算。
- **与 LRU crawler**：crawler 遍历 LRU 时 item 处于锁状态，会短暂让 mover 看到 `MOVE_LOCKED`。crawler 与 mover 同时高频运行时，busy 计数会明显上升。

## Links

- [Memcached](/docs/CS/DB/Memcached.md)
- [Memory Allocation](/docs/CS/DB/Memcached/Memory_Allocation.md)
- [Eviction](/docs/CS/DB/Memcached/Eviction.md)
- [Extstore](/docs/CS/DB/Memcached/Extstore.md)
- [Configuration](/docs/CS/DB/Memcached/Configuration.md)

## References

1. [slab_automove.c](https://github.com/memcached/memcached/blob/master/slab_automove.c) — 窗口判据实现
2. [slabs_mover.c](https://github.com/memcached/memcached/blob/master/slabs_mover.c) — 页搬迁三步与 busy 处理
3. [protocol.txt — slabs](https://github.com/memcached/memcached/blob/master/doc/protocol.txt) — `slabs reassign` / `slabs automove` 的返回码
