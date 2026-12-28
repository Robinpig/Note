> [!IMPORTANT]
> 本篇符号与默认值取 LevelDB **1.23**（tag `1.23`，commit `99b3c03`）。

## Introduction

一次 `Put("k","v")` 在 LevelDB 里不是「写文件」，而是**五段串行动作**：拼批、排队等锁、组批、追加 WAL、插 memtable；只有当这些都完成后，序号才对外可见。这五段里只有第四、五段真正碰数据，前三段决定了吞吐，后两段决定了崩溃后能不能恢复。

理解这条路径只需要抓住两个轴：

- **纵向是「唯一写者」**：所有写者排在一个 `writers_` 队列里，只有队首拿到 `mutex_` 的人有资格代表全队去写——组批就是把队列里的邻居合并进它的批里。
- **横向是「先日志后内存」**：WAL 先落盘、memtable 后插入；这一步顺序不可交换，否则崩溃恢复会丢掉已经返回成功的写。

![图 1. 一次写的五段与三级闸门：读法——批先拼好再排队；组批在队首完成，WAL 与 memtable 在同一临界区内联写；memtable 满后换表，`MakeRoomForWrite` 的三级闸门决定是延迟、等待还是直接阻塞](./img/leveldb-write-path.svg)

## WriteBatch Layout

`WriteBatch` 是唯一被序列化成「一段字节」的对象，所以它的布局就是 WAL 记录的载荷、也是恢复时的解析对象：

```text
+----------------+----------------+------------------------------+
| sequence (8B)  | count (4B)     | record 1 | record 2 | ...   |
+----------------+----------------+------------------------------+
record := type(1B) key(varint32 len + bytes) [value(varint32 len + bytes)]
```

三条不可动摇的约定：

| 约定 | 含义 |
| :--- | :--- |
| 头 12 字节 | 前 8 字节是**批内第一条记录的序号**，后 4 字节是记录数 |
| 类型只有两种 | `kTypeDeletion = 0x0`、`kTypeValue = 0x1`；没有 merge、没有范围删除 |
| 序号是隐含的 | 记录本身不存序号，第 i 条记录的序号 = 头里的序号 + i |

把序号放在头里而不是每条记录里，换来的是**批的序号必须连续**：一旦要拆批、插入别的写，序号就得重算。`WriteBatchInternal::SetSequence` 在条数为 0 时会直接断言失败，这不是防御式编程，而是「空批没有序号」这个语义的直接后果。

`Append` 是逐条重放而不是拼接字节：它按 `Iterate` 读出源批的每条记录再写进目标批，顺带跳过源批的头。这样的实现让「组批」不依赖源批的序号是否连续，只需在合并后重设一个起始序号。

## Group Commit

组批是 LevelDB 唯一提升写吞吐的手段，做法是**把并发的多个 Writer 合并成一次 WAL 追加 + 一次 memtable 批量插入**。

| 规则 | 值 | 为什么 |
| :--- | :--- | :--- |
| 首批很小（≤ 128 KiB）时，组批上限 | `首批 + 128 KiB` | 不让一个小写被大组拖慢 |
| 首批较大时，组批上限 | 1 MiB | 上限本身要防止单次持锁过久 |
| `sync` 写不并入非 sync 组 | 遇到即 `break` | 否则一次组提交会把别人的 fsync 成本算到自己头上，且语义上把非持久写升级成了持久写 |
| 合并结果放在 `tmp_batch_` | 不污染调用者的批 | 调用者可能复用同一个 `WriteBatch` 对象再写一次 |

还有一条隐含的并发约定：`Write()` 在**追加 WAL 与插 memtable 期间释放 `mutex_`**，安全性靠「队首独占」保证——此刻只有 `&w` 这个 Writer 有权写日志与 memtable，其他写者还在队列里等。释放锁的意义是让 fsync 与 arena 分配不阻塞其他路径（例如读路径拿快照、后台压实登记元数据）。

组批之后，所有被合并的 Writer 按队列顺序被依次唤醒，共享同一个 `Status`。这解释了一个现场现象：一次 `sync` 失败会让**整组**写都失败，而不只是发起 sync 的那个。

## Log Append

WAL 是「块化 + 分片」的记录流，不是普通追加文件：

| 项 | 值 |
| :--- | :--- |
| 块大小 | 32 KiB（`kBlockSize`） |
| 记录头 | 7 字节 = CRC32C(4) + 长度(2) + 类型(1) |
| 类型 | `kZeroType`（预分配区填充）、`kFullType`、`kFirstType`、`kMiddleType`、`kLastType` |
| 分片阈值 | 单条记录放不进当前块剩余空间时切开，用 First/Middle/Last 串起来 |
| 校验范围 | **只校验类型字节 + 该分片的数据**，不含长度字段 |

三个容易被忽略的细节：

1. **块尾剩余不足 7 字节时直接填空**，因为「连头都放不下」的碎片无法承载任何记录。
2. `kZeroType` 用于预分配文件（`ReuseLogs` 之外的场景），读侧遇到零头直接跳过——这就是「尾部残缺不算损坏」的实现来源。
3. `sync=true` 时，`AddRecord` 之后立刻对文件 `Sync()`；如果 sync 失败，LevelDB 会把**整个 DB 置为后台错误**，而不是只让这一次写失败。理由是「这条记录可能已经进页缓存也可能没有，重试会造成同一批写出现两次」。

## MemTable Insert

memtable 的条目编码在 `MemTable::Add` 里一次成型，之后只被读：

```text
varint32(internal_key_size) | user_key | fixed64(seq<<8 | type) | varint32(value_size) | value
```

四个设计点：

- **8 字节尾是固定宽度**：7 字节序号 + 1 字节类型合成一个 `fixed64`，读侧可以直接按 64 位比较，不必解析变长整数。
- **键和值都带各自长度**：这让「同一个 arena 里混排不同长度的条目」可行，遍历只需跳过长度。
- **整个条目在 arena 里一次分配**，跳表节点随后在同一个 arena 里分配——这是「memtable 内存按 4 KiB 块增长、释放时整块还」的前提。
- **重复键不合并**：同一 user key 的多个版本按序号降序共存，读时取第一个「序号 ≤ 快照」的版本。

插入用的是内部键比较器：先比 user key，再**按序号降序**比尾部的 8 字节。这条比较规则决定了读路径「取第一个可见版本」的正确性，也决定了压实输出天然有序。

## MakeRoomForWrite

这个函数是全部写限速的唯一落点，判定顺序不可交换：

| 顺序 | 条件 | 动作 | 语义 |
| :--- | :--- | :--- | :--- |
| 1 | 已有后台错误 | 直接返回错误 | 不让新写掩盖旧错误 |
| 2 | `allow_delay` 且 L0 文件数 ≥ 8 | 睡 1 ms，并把 `allow_delay` 置 false | 每次写最多延迟一次，降低延迟方差，顺带给压实线程让 CPU |
| 3 | 非强制且 memtable 用量 ≤ `write_buffer_size` | 放行 | 正常路径 |
| 4 | `imm_ != nullptr` | 等后台完成信号 | 上一个 memtable 还没 flush 完，不能再冻结 |
| 5 | L0 文件数 ≥ 12 | 等后台完成信号 | 硬停写，直到压实把 L0 降下来 |
| 6 | 其余 | 换新 log 文件号、`imm_ = mem_`、新建 memtable、`MaybeScheduleCompaction` | 唯一真正推进状态的分支 |

三个要点：

- **`allow_delay` 初值等于 `!force`**：后台压实自己调用时（`force=true`）不会因为 L0 多而睡 1 ms，避免后台线程自罚。
- **延迟只发生一次**：睡完立刻把 `allow_delay` 置 false，再走后续分支；否则高 L0 场景下每次写都要多 1 ms，退化成固定开销。
- **第 4 条比第 5 条先判**：`imm_` 未清时即使 L0 只有 9 个文件，也必须等——因为问题不在 L0，而在「上一次冻结还没落地」。

## Flush to L0

`CompactMemTable` 是后台线程消费 `imm_` 的唯一入口，它的收尾顺序值得单独记：

1. `WriteLevel0Table(imm_, &edit, base)` 把 imm 写成 L0 文件（通常 2 MB 切一个），同时按 `kMaxMemCompactLevel=2` 计算「这个文件该放哪一层」；只有和下层已有文件**不重叠**时才允许直接下沉。
2. `edit.SetPrevLogNumber(0)`、`edit.SetLogNumber(logfile_number_)`——语义是「比当前日志更早的日志都不再需要」，恢复时据此决定从哪个 log 开始重放。
3. `LogAndApply` 追加 `VersionEdit` 并安装新 Version；只有这一步成功，新文件才「算数」。
4. `imm_->Unref()`、`imm_ = nullptr`、`RemoveObsoleteFiles()`——先卸引用再删文件，顺序反过来会删掉正在被读的文件。

## Cost Model

| 动作 | 成本来源 | 量级 |
| :--- | :--- | :--- |
| `mem_` 插入 | arena 分配 + 跳表指针改写 | 纳秒级，`O(log n)` 比较 |
| WAL 追加（非 sync） | 一次 `write()` 到页缓存 | 微秒级，组批后按组摊销 |
| WAL 追加（sync） | 一次 `fdatasync` | 毫秒级，组批把 N 个写摊成一次 fsync |
| 冻结 + flush | 2 MB 写入 + 一次 `LogAndApply` | 十毫秒级，后台完成 |
| L0 减速 / 停写 | 1 ms 睡眠 / 无限等待 | 直接体现为 `Put` 的 p99 毛刺 |

所以「LevelDB 写快」的真实含义是：**在 L0 未堆积时，每个写的成本约等于一次组批后的追加**；一旦 L0 到 8，延迟就被抬到固定的 1 ms 台阶；到 12 则完全取决于压实速度。

## Pitfalls

- **把 `write_buffer_size` 当成「内存上限」**：它只控制**单个** memtable 的冻结阈值，实际内存是「一个可变 + 一个不可变」两倍左右，再加 arena 的块内浪费。
- **以为组批会合并 fsync**：会，但只合并队列中**同属非 sync** 的写；把 `sync` 混进高频非 sync 负载里，每次 sync 都会切断组批。
- **`sync=true` 失败后继续重试**：LevelDB 已把 DB 置为后台错误，重试无效且可能造成重复写。
- **看到 `LOG` 里的 "Too many L0 files; waiting..." 就去调参数**：1.23 没有可调的 L0 阈值，只能加快压实或降低写入速率。
- **删掉 `.log` 文件「省空间」**：未 flush 的 memtable 数据只存在于该 log 里，删了即丢数据。

## Links

- [LevelDB](/docs/CS/DB/LevelDB/LevelDB.md)
- [Table_Format](/docs/CS/DB/LevelDB/Table_Format.md)
- [Versions_and_Compaction](/docs/CS/DB/LevelDB/Versions_and_Compaction.md)
- [WAL](/docs/CS/DB/Concept/WAL.md)
- [LSM Tree](/docs/CS/Algorithms/tree/LSM.md)
- [RocksDB Write_Path](/docs/CS/DB/RocksDB/Write_Path.md)

## References

- 源码：`db/db_impl.cc`（`Write` / `BuildBatchGroup` / `MakeRoomForWrite` / `CompactMemTable`）、`db/write_batch.cc`、`db/write_batch_internal.h`、`db/log_writer.cc`、`db/log_format.h`、`db/memtable.cc`（v1.23）
- 设计文档：`doc/impl.md`（随源码分发）
- Wiki: LevelDB Wiki → https://github.com/google/leveldb/wiki
