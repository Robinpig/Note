> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

列族（column family，CF）是 RocksDB 对「同一个库里的多张独立表」的抽象：**每个 CF 有自己的 memtable、自己的 SST 集合、自己的选项（压缩、压实风格、前缀提取器）**，但它们共享同一个进程、同一份块缓存、同一个后台线程池，以及**同一份 WAL**。默认 CF 的名字是字面量 `default`。

很多人把 CF 当成「轻量级的表」来用，结果在压测里翻车——原因就在这个「共享」上。CF 不是数据库，它是**隔离写入与读取的手段**，不是隔离故障与资源的手段。

## What Is Shared

| 资源 | 粒度 | 后果 |
| :--- | :--- | :--- |
| WAL | **全 DB 一份** | 任一 CF 的 memtable 未 flush，整份 WAL 就不能删 |
| MemTable | 每 CF | 各 CF 独立积压，但**停写判定按 CF、限速全实例** |
| SST / Version | 每 CF 一套 | 各 CF 独立压实，互不影响 |
| Block Cache | 全 DB 共享 | 一个 CF 的扫描会挤掉另一个 CF 的热块 |
| 后台线程 | 全 DB 共享 | 一个 CF 的大压实会占住 `max_background_jobs` |
| `WriteController` | 全 DB 共享 | 一个 CF 触发的 delay 会拖慢所有 CF |

![图 1. 列族与共享 WAL：读法——上方每个 CF 各有自己的 memtable 与 SST，下方那一条 WAL 是全部 CF 共用的，只有所有 CF 都落盘它才能回收](./img/rocksdb-cf-wal.svg)

一句话记住这张图：**上面是「各管各的」，下面那条线是「一起还债」**。

## WAL Sharing and Log Reclaim

一个 DB 只有一份 WAL，里面混着所有 CF 的写。日志能删的条件是「这份日志覆盖的所有写，都已经在各自 CF 的 SST 里落定」。于是出现一个经典问题：

> 热 CF 一直在写、不断 flush；冷 CF 几个月没写、memtable 连一半都没满。冷 CF 那份 WAL 永远删不掉，磁盘被日志拖爆。

对策是两道闸：

- **`max_total_wal_size`**（默认 0 = 动态）：动态值 = `Σ(write_buffer_size × max_write_buffer_number) × 4`，且**只在 CF 数量 > 1 时生效**。超过它就强制 flush「memtable 被最老存活 WAL 覆盖」的那些 CF，把日志放掉。
- **TTL / 周期压实**：对冷 CF 用 `ttl`、`periodic_compaction_seconds` 让它的文件到期被重写，间接推进「无旧数据可引用」的状态。

如果冷 CF 是「只读历史数据」，另一个选择是把它变成**只读外部表**（外部 SST 摄入），彻底不占 WAL。

## atomic_flush

默认 `atomic_flush = false`：多个 CF 的 flush 各自独立提交到 MANIFEST，崩溃后可能出现「CF A 的新数据在、CF B 的同时期数据不在」的撕裂视图。

打开后语义是：

- **自动触发的 flush**（memtable 满、WAL 超限等）会**一次性 flush 所有 CF**，并把结果作为一个原子批次写进 MANIFEST。
- **手动 flush** 需要在 `DB::FlushOptions` 里明确指定要一起原子提交的 CF 子集。
- **有 WAL 时它不是必需品**：WAL 已能保证恢复到「最后一次持久状态」；`atomic_flush` 真正的价值场景是「有 CF 的写不走 WAL」（`disableWAL`），此时只能靠原子 flush 保证跨 CF 一致。

代价也要认：atomic flush 会把「一个 CF 该 flush」放大成「所有 CF 一起 flush」，冷 CF 被迫跟着产出小 SST，L0 文件数随之上升。

## Column Family Lifecycle

CF 的生命周期有四个动作，每一步都有坑：

1. **`CreateColumnFamily`**：在 MANIFEST 里记一条新 CF，并在目录下建 `<db>/<cf_name>/`。
2. **`Open`**：必须显式传入要打开的 CF 列表（`ColumnFamilyDescriptor`），**不传就只有 default CF**；`DB::ListColumnFamilies` 可以先枚举。
3. **`DropColumnFamily`**：从 MANIFEST 移除记录、标记目录待删；**handle 仍然有效直到 `DestroyColumnFamilyHandle`**，期间对该 CF 的读写会返回 `ShutdownInProgress` 一类错误。
4. **`DestroyColumnFamilyHandle`**：释放 handle。之后该 `ColumnFamilyHandle*` 不可再用。

两个易踩的细节：

- 目录 `<db>/<cf_name>/` 存在但 MANIFEST 里没有对应记录，代表「上次 drop 没做完」，`Open` 时会报错或被忽略——不要手工删目录来「清理」。
- 打开时 CF 与 MANIFEST 不匹配（多传、少传）都会失败；「少传」是最常见的运维事故。

## Memory Budget

CF 多了以后内存预算要显式管：

| 手段 | 粒度 | 说明 |
| :--- | :--- | :--- |
| `write_buffer_size` × `max_write_buffer_number` | 每 CF | 单 CF 的 memtable 上限 |
| `db_write_buffer_size` | 全 DB | 所有 CF 的 memtable 总量，超出触发 flush |
| `write_buffer_manager` | 可跨 DB | 与上一项二选一，优先；`allow_stall` 决定超限时停写还是只标记 |
| `max_total_wal_size` | 全 DB | 间接控制「被迫 flush」的频率 |

11.12 新增的 `WriteBufferFlushPolicy` 让 `WriteBufferManager` 可以按「刷最旧 CF」或「刷最大 CF」抉择，甚至跨 DB 批量刷最大者——这是多租户单实例场景下第一次能控制「谁先让出内存」。

## Design Guidance

- **CF 适合隔离「访问模式差异大」的数据**：热表/冷表、不同压缩策略、不同 TTL。
- **CF 不适合隔离「故障」**：停写判定按 CF，但限速由全实例的 `WriteController` 执行，也共享后台线程。
- **别用 CF 做逻辑分区/分库**：CF 数量上百会让 MANIFEST 膨胀、flush 波次变密，11.14 的 `SplitDB`/`MergeDB` 才是「按 key 区间切库」的正解。
- **多 CF 时务必显式设 `max_total_wal_size` 与 `db_write_buffer_size`**，否则「冷 CF 拖死日志」几乎必然发生。
- 只读历史数据考虑外部表或独立 DB，别留在主库里陪跑。

## 11.9–11.14 的 CF 相关变化

- **11.9**：按 CF 的 `AbortCompactions()` / `ResumeCompactions()`；`CoroDB` 把异步读线程池纳入配置。
- **11.12**：`WriteBufferFlushPolicy` 支持「最旧/最大」策略与跨 DB 批量刷。
- **11.13**：`track_options_file_number_in_manifest` 把 CF 级 OPTIONS 快照与 CF 创建/删除放进同一次 MANIFEST 提交，崩溃后未 commit 的 OPTIONS 更新被忽略。
- **11.14**：`SplitDB`/`DeleteSplitRanges`/`MergeDB` 支持按 key 区间拆分与合并数据库；`use_separate_remote_compaction_pool` 让远端压实不占本地后台线程。

## Pitfalls

- 「每个租户一个 CF」在租户数上千时会退化成 MANIFEST 与 flush 的风暴。
- 只打开 default CF 却以为「所有 CF 都在」：`Open` 不带 CF 列表就只拿到 default。
- `DropColumnFamily` 后直接 `delete handle`：必须先 `DestroyColumnFamilyHandle`。
- 开了 `atomic_flush` 又指望「只 flush 热 CF」：自动触发路径会把所有 CF 一起刷。
- 冷 CF 长期不写时忽略 `max_total_wal_size`：日志目录会持续增长，直到磁盘告警。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Write Path](/docs/CS/DB/RocksDB/Write_Path.md)
- [Recovery](/docs/CS/DB/RocksDB/Recovery.md)
- [Transactions](/docs/CS/DB/RocksDB/Transactions.md)
- [WAL](/docs/CS/DB/Concept/WAL.md)

## References

1. [Wiki: Column Families](https://github.com/facebook/rocksdb/wiki/Column-Families)
2. [Wiki: Atomic Flush](https://github.com/facebook/rocksdb/wiki/Atomic-flush)
3. [Wiki: Write Buffer Manager](https://github.com/facebook/rocksdb/wiki/Write-Buffer-Manager)
4. [Source: db/column_family.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/column_family.h)
5. [Source: include/rocksdb/options.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/options.h)
