# DashTable

> [!IMPORTANT]
> 本文以 Dragonfly **v2.2.1** 为基线。

## Why Not dict

Redis 的 `dict` 是链式哈希表：桶数组 + `dictEntry` 链表，扩容靠两个数组渐进 rehash。它在单线程下非常经济，但有两个前提在 Dragonfly 里都不成立：

| 前提 | Redis 成立的原因 | Dragonfly 不成立的原因 |
|---|---|---|
| 只有一个人改表 | 命令单线程 | 同一分片虽串行，但快照、tiering、defrag 会在"别人执行命令时"读写表结构 |
| 分裂可以停下来搬 | 一次只服务一个客户端 | 分裂期间不能阻塞整个分片（否则大表插入会抖到毫秒级） |

DashTable 来自论文 *Dash: Scalable Hashing on Persistent Memory*，是 extendible hashing 的并发演进：**全局目录 + 固定大小段**，段内开放寻址，段满就分裂，无需搬全表。

## Geometry

v2.2.1 的尺寸全在 `dash_internal.h` 里，可以直接算出来：

| 项 | 值 | 出处 |
|---|---|---|
| 每段常规桶 | 64 | `DefaultSegmentPolicy::kBucketNum` |
| 每段 stash 桶 | 4 | `Segment::kStashBucketNum` |
| 每桶槽位 | 12 | `DefaultSegmentPolicy::kSlotNum` |
| 每段槽位 | (64 + 4) × 12 = **816** | `Segment::kMaxSize` |
| 指纹位 | 8 bit | `kFingerBits` |
| 桶版本 | `VersionedBB<12>` | `kUseVersion = true` |

四个数字各有含义：

- **12 槽/桶**：桶是一次缓存行级别的探测单元，槽太多则桶内线性扫描变慢，太少则分裂频繁。12 是"一次 SSE 比较 + 少量标量"的折中。
- **4 个 stash 桶**：常规桶满时，溢出项进 stash；stash 也满才分裂。它把"负载因子 100% 时的分裂"推迟了一点，减少分裂次数。
- **8 bit 指纹**：桶内先比指纹再比 key，绝大多数不匹配在指纹阶段就被否掉，避免解引用 key。
- **桶版本号**：每个桶一个版本计数，读路径"读版本 → 读槽 → 再读版本"，两次一致才认为读到的数据有效。这是**无锁读**的实现方式——没有读锁，只有版本校验。

## Split and Merge

插入时的决策顺序（`dash.h` 的 `Insert`）值得按源码顺序复述，因为它决定了尾延迟：

1. 定位目标段与桶，探测槽位；
2. 找到空槽 → 写入，结束；
3. 段里有 duplicate → 返回"已存在"；
4. 段满 → **先尝试垃圾回收**（有过期键就删）；
5. 还不够 → **再尝试淘汰**（`EvictionPolicy::can_evict`，cache_mode 下才有）；
6. 仍不够 → **分裂段**：给段申请一个 buddy，按 hash 的新一位把槽位对半分，目录指针改成两个；
7. 分裂过程中如果申请内存失败，或 buddy 合并不成立 → **回滚**（把 buddy 的槽位搬回来，恢复单段）。

第 6、7 步是并发安全的关键：分裂只动"目录里一个指针 + 两个段"，不搬全表，所以不需要 stop-the-world；而回滚路径保证"分裂失败"不会留下半分裂状态。

段也会**合并**：删除导致邻位 buddy 都低于阈值时，把两段合成一段。合并同样带校验（`degraded` 检查）与回滚，因为并发插入可能让"合并前提"在判断与执行之间失效。

![图 4. 段内布局与分裂回滚：读法——先看一次插入走哪条分支，再看分裂失败时槽位怎么搬回来](./img/dragonfly-dashtable-split.svg)

## Versioning and Serialization

桶版本号不只服务读路径，还服务**序列化**：

- 快照开始时注册一个全局版本（`version_`），此后**段的物理地址在序列化期间保持稳定**——源码注释明确写着"mutations that could trigger segment splits are blocked while a snapshot version is registered"；
- 淘汰侧也要检查 `IsBucketSerialized(version)`：一个还没被快照读过的桶不能删，否则 point-in-time 快照会缺键；
- 迭代器自增 `live_iterators_`，段只有在没有活跃迭代器时才允许为 defrag 重新分配内存。

这三条合起来定义了 DashTable 的"快照可见性"：**快照看到的是一组版本一致的桶**，不是一份拷贝。这正是不 fork 也能做快照的底层依据。

## Iteration and SCAN

遍历用游标（`DashCursor`）而不是指针：游标记住"第几个段、段内第几桶、桶内第几槽"。带来两个性质：

- **游标可序列化**，所以 `SCAN` 的 cursor 可以做成不透明整数返回给客户端；
- **遍历不是快照**：遍历期间发生的插入/删除可能让某些键被看到两次或看不到，这与 Redis `SCAN` 的保证一致（"不保证不漏、保证不重"在 Dragonfly 里更弱，应以官方文档为准）。

`HSCAN`/`SSCAN`/`ZSCAN` 走的是容器内迭代器，与表的段遍历无关——两层迭代器要分清。

## The Tax

`Segment::kTaxSize` 是一个很有意思的常量：

```cpp
static constexpr double kTaxSize =
    (double(sizeof(Segment)) / kMaxSize) - sizeof(Key_t) - sizeof(Value_t);
```

它算的是**每个槽位除了 key/value 之外还要摊多少字节**——桶版本号、指纹数组、槽状态位、段头、目录指针全算进去。这是 DashTable 的"内存税"：开放寻址没有链指针，但每个槽要付固定开销。

判断一个负载是否适合 DashTable，看的就是这个税占记录大小的比例：key/value 越小，税占比越高；大 value（或 tiering 场景下只有 key + 指针）时税可以忽略。

## Summary

- 段 = 64 常规桶 + 4 stash 桶 × 12 槽 = 816 槽，桶带 8 bit 指纹与版本号。
- 插入满段时先 GC、再淘汰、最后分裂；分裂可回滚，无 stop-the-world。
- 无锁读靠"读版本 → 读槽 → 再读版本"的校验。
- 快照靠注册版本让段地址稳定，并阻止未序列化的桶被淘汰。
- 遍历用可序列化游标，语义弱于快照，与 Redis `SCAN` 同级。
- 每个槽有固定"税"，记录越小税占比越高。
