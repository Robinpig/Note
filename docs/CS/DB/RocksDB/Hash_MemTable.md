> [!IMPORTANT]
> 本篇结构与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

默认 memtable 是一棵全局跳表，键全序、任何前缀都能查。代价是每次查找都要从最高层往下做 `O(log N)` 次比较，而比较本身是字节级的 `memcmp`——在「键很长、前缀重复」的场景里，这部分 CPU 能占到写路径的相当比例。

哈希 memtable 换掉的正是这一步：把「前缀」当哈希键，先定位桶，桶内再有序。代价也明确——**只有前缀内有序，跨前缀无序**，于是全量迭代、范围扫描、跨前缀的前缀查询都要额外付出。这一篇讲三种非默认 rep 的结构与它们的硬约束：

| rep | 桶内结构 | 适用 |
| :--- | :--- | :--- |
| `HashSkipListRep` | 每桶一棵跳表 | 前缀多、桶内条目中等 |
| `HashLinkListRep` | 单节点 / 链表 / 跳表**四态** | 前缀多、桶内条目少且偏斜 |
| `VectorRep` | 追加数组，读时排序 | 几乎只写、极少读 |

三者共同前提：必须配 `prefix_extractor`。没有前缀定义，哈希无从下手。

![图 1. HashLinkList 的四态桶与跃迁：读法——空桶、单节点、链表加计数头、跳表加计数头；阈值一到就从链表升为跳表，旧节点只挂不改，靠 release store 换桶指针](./img/rocksdb-hash-memtable.svg)

## HashSkipListRep

结构极简：一个 `bucket_count` 长的 `std::atomic<Bucket*>` 数组，每个槽初始为空指针，插入时**惰性建桶**。

| 参数 | 默认 | 说明 |
| :--- | :--- | :--- |
| `bucket_count` | 1,000,000 | 桶数，昵称 `prefix_hash` |
| `skiplist_height` | 4 | 桶内跳表最大高度（全局跳表默认 12） |
| `branching_factor` | 4 | 相邻层概率比 |

桶数 100 万意味着**空表就要 8 MB**（每个 `atomic<Bucket*>` 一个指针）：这是拿固定内存换「几乎不冲突」。桶内跳表高度只有 4，是因为单桶条目数远小于全局键数，`O(log₄ n)` 已经够用，多出来的层只是浪费指针。

哈希是 `MurmurHash(prefix, 0) % bucket_count`，取模而非掩码，所以桶数不必是 2 的幂——但这也意味着每次查找多一次整数除法。

建桶流程是「读-空-分配-release store」：先 `acquire` 读槽，为空就 `AllocateAligned` 建 `Bucket` 再 `release` 存回。这套写法依赖「同一 memtable 的插入串行」，而恰恰这一点是它的硬约束（见下文）。

全量迭代的代价藏在 `GetIterator()` 里，而且比想象的重：它**新建一个 Arena、新建一棵跳表，把所有桶里的键逐个重插一遍**，再把这棵新跳表当迭代结果返回。也就是说，哈希 memtable 做一次全量遍历是 `O(N log N)` 的写入 + 一份近似全量的额外内存；这不是「顺手遍历」，而是「临时重建一个有序副本」。

## HashLinkListRep

同样是桶数组，但桶内不用跳表起步——因为绝大多数桶只有一两个条目，直接建跳表会浪费。源码把桶分成四态：

```text
Case 1  空桶          Pointer == nullptr
Case 2  单节点        Pointer 直接指向唯一节点
Case 3  链表 + 计数头  头节点内含 count 与 next，next 指向首节点
Case 4  跳表 + 计数头  头节点内含 count 与 skip list，头节点 next 指向自身
```

两个设计细节值得讲：

- **Case 4 的头节点把 `next` 指向自己**，正是为了区分 Case 3 与 Case 4。读侧只要看头节点的 `next` 是不是自己，就能判定该按链表走还是按跳表走，且这个判断在任意「新旧指针混合可见」的情况下都成立。
- **单节点态省 12 字节**：如果单条目也用「计数头 + 链表」，每条就要多一个头的开销。桶利用率低时这笔浪费会显著拉低内存利用率，所以单节点直接由桶指针指向节点本身。

状态跃迁靠 release store 完成，且**旧节点永不变更**：

| 跃迁 | 做法 | 为什么安全 |
| :--- | :--- | :--- |
| 空 → 单节点 | 直接 release store 节点指针 | 读到旧值仍是空桶 |
| 单节点 → 链表 | 新建计数头，先挂好那个既有节点，再 release store 换桶指针 | 旧指针读者仍能读到原节点 |
| 链表 → 跳表 | 新建头 + 跳表指向既有数据，再 acquire store 换桶指针 | 旧头与旧节点不被修改 |
| 链表中插入 | 头节点 `next` 变化，但**永不等于自身** | 无论读到新旧值，都能正确判定 case |

阈值与日志参数：

| 参数 | 默认 | 说明 |
| :--- | :--- | :--- |
| `bucket_count` | 50,000 | 桶数，昵称 `hash_linkedlist` |
| `threshold_use_skiplist` | 256 | 桶内条目超过它就从链表升为跳表；内部夹到最小 3 |
| `huge_page_size` | 0 | 桶数组用大页分配，减少 TLB miss |
| `logging_threshold` | 4096 | 单桶条目超过它就打日志，用于发现哈希偏斜 |
| `log_when_flash` | true | flush 时打印桶分布直方图 |

桶数只有 5 万，是相对 HashSkipList 的另一个取舍：链表态每个条目指针开销小，桶少一点冲突多一点仍可接受；但桶数少意味着单个桶更容易变长，`threshold_use_skiplist` 就是那条防线。

## VectorRep

最朴素的一种：插入只是往数组尾部追加，读时（`MarkReadOnly`，第一个读操作触发）整段排序。并发插入靠**每批写的线程本地缓冲**，写批结束时再并进主数组——这也是它声明 `IsInsertConcurrentlySupported() == true` 的原因。

它适合「先灌数据、之后只读」的场景。一旦读写交错，每次从只读回到可写都要重新排序，成本会失控。

## Capability Matrix

三个工厂在头文件里的公开程度并不一样，这点影响可移植性：

| 能力 | SkipList | Vector | HashSkipList | HashLinkList |
| :--- | :--- | :--- | :--- | :--- |
| 头文件导出工厂类 | 是 | 是 | **否**（只有自由函数） | **否**（只有自由函数） |
| 声明支持并发插入 | 是 | 是 | **否**（基类默认 false） | **否** |
| 全序迭代 | 原生 | 排序后 | 重建跳表 | 重建跳表 |
| 需要 `prefix_extractor` | 否 | 否 | **是** | **是** |

「未声明支持并发插入」的实际含义：`allow_concurrent_memtable_write` 对它们是无效的，写入会被串行化到单一写线程。哈希 rep 的惰性建桶正是靠这一点才不需要 CAS 循环——省下的原子操作，代价是放弃了并发写扩展性。

## When to Use

| 场景 | 建议 |
| :--- | :--- |
| 键有稳定前缀、几乎不做全量扫描 | HashSkipList（桶内条目多）或 HashLinkList（桶内条目少而偏斜） |
| 需要范围扫描 / 全量 flush 频繁 | 默认跳表；哈希 rep 的重建开销会盖过收益 |
| 只灌数据、之后只读 | VectorRep |
| 依赖并发写吞吐 | 默认 `SkipListFactory` |

一个容易忽略的耦合：哈希 rep 的分片键就是 `prefix_extractor`，而这个提取器同时决定前缀过滤器与前缀 seek 的语义。换提取器不只是换哈希函数，而是**换整个前缀语义**——包括已有 SST 上的过滤器是否还成立。

## Pitfalls

- **桶数配得远大于实际前缀数**：空指针数组白占内存（100 万桶 8 MB 起），冲突率并不会低到值得。
- **忘了配 `prefix_extractor`**：哈希 rep 直接不可用，构造即失败。
- **开了 `allow_concurrent_memtable_write` 期望哈希 rep 也并发**：它没声明支持，写会退化为串行。
- **用哈希 rep 却频繁全量迭代**：每次 `GetIterator()` 都在重建有序副本，吞吐会断崖式下跌。
- **`threshold_use_skiplist` 设得极小**：内部会夹到 3，设 1 或 2 无效。
- **桶分布日志被当成错误日志**：`logging_threshold` 命中说明哈希偏斜，是**调参信号**，不是故障。

## Links

- [MemTable](/docs/CS/DB/RocksDB/MemTable.md)
- [SkipList_Internals](/docs/CS/DB/RocksDB/SkipList_Internals.md)
- [Filter_And_Prefix](/docs/CS/DB/RocksDB/Filter_And_Prefix.md)
- [Write_Path](/docs/CS/DB/RocksDB/Write_Path.md)
- [Iterators](/docs/CS/DB/RocksDB/Iterators.md)

## References

- 源码：`memtable/hash_skiplist_rep.cc`、`memtable/hash_linklist_rep.cc`、`memtable/vectorrep.cc`、`include/rocksdb/memtablerep.h`（v11.14.0）
- Wiki: RocksDB Wiki → https://github.com/facebook/rocksdb/wiki
