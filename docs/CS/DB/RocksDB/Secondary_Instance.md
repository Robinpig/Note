> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

二级实例（secondary instance）不是「复制」，而是**共享同一份文件、各自维护一份视图**：

- 主库（primary）照常写、flush、压实；
- 二级实例以 `DB::OpenAsSecondary(options, primary_name, secondary_path, &db)` 打开，**只读**；
- 它按 `TryCatchUpWithPrimary()` 追主库已发布的 `Version`，追到哪就看到哪。

正因为共享文件、不共享生命周期，**所有坑都来自「主库可以删掉二级还在用的文件」**。

![图 1. 二级实例的跟随模型：读法——左边主库发布 New Version，中间是二级的追赶循环，右边是读侧可见性，下面是三类坑与适用边界](./img/rocksdb-secondary.svg)

## Opening It

```text
Status DB::OpenAsSecondary(const Options& options,
                          const std::string& name,           // 主库路径
                          const std::string& secondary_path, // 二级自己的日志目录
                          std::unique_ptr<DB>* dbptr);
```

三条硬要求：

- **`options.max_open_files` 应设为 -1**：让二级在打开时**立刻把当前 SST 全部打开**。这样即使主库随后把文件从目录里删掉，二级手里仍有打开的 fd，读还能继续。
- 所有会修改数据的接口（`Put` / `Delete` / `Merge` / `Write`）一律返回错误；自动 flush、自动压实全部关闭，手动的 `Flush` / `CompactRange` 也返回错误。
- **多个二级实例可以同时存在**，都指向同一主库。

还有一个多列族版本：可以只打开部分列族，但**必须包含 default**，且指定的列族必须存在，否则打开失败。

## Catching Up

`TryCatchUpWithPrimary()` 是唯一让二级「看到新数据」的入口。它做两件事：

1. 读主库 MANIFEST 的增量，得到新的 `Version`（哪些文件新增、哪些被删）。
2. 按新 `Version` 打开需要的 SST / blob，更新自己的视图。

由此推出三个必须接受的事实：

- **可见性以主库已发布的 Version 为准**。还没 flush 的 memtable 数据不在 MANIFEST 里，因此**不保证在二级可见**——想让二级尽快看到，就得让主库 flush。
- **追赶是有成本的**：重放 MANIFEST 增量 + 打开新文件，成本与「距上次追赶的变更量」正相关。追得太稀，单次追赶会明显变慢（要打开一堆文件）；追得太勤，MANIFEST 读取与锁竞争上来了。
- **追赶可以修复「瞬态缺失」**：如果某次读因为文件被主库删掉而失败，但新 Version 已不再引用该文件，追赶后错误会消失。**被 latch 住的异步打开错误则必须关掉重开二级**。

## The Three Hazards

### 1. 主库删了二级还在用的文件

头文件的措辞很直接：主库**可以**删掉二级仍在引用的 obsolete 文件。两种协调方式：

- 应用自己协调：主库在「二级需要这些文件」的窗口里调 `DisableFileDeletions()`，用完 `EnableFileDeletions()`。
- 换一个**延迟物理删除**的 `Env`/`FileSystem`：文件从命名空间消失但 inode 还在，直到所有引用释放。

`max_open_files = -1` 是**只针对 SST 的权宜之计**，且只在 `open_files_async = false` 时成立——异步打开模式下，`OpenAsSecondary` 会在「SST 还没全打开」时就返回，这层保护就失效了，缺失文件可能表现为后台错误或读错误。

### 2. 被截断的 SST 读不了

如果主库用 `SstFileManager` 的 `bytes_max_delete_chunk > 0`（默认 64 MB），删除是**分块 `ftruncate`** 的，盘上会短暂存在「只剩前半段」的文件。二级若在这个窗口打开它，就会读到截断数据。

对策只有一条：**有二级实例时，主库不要开分块删除**（`bytes_max_delete_chunk = 0`），并且 `rate_bytes_per_sec` 也别开——注释把这两个都列为「可能导致截断」的配置。

### 3. 列族语义有延迟

- 主库**新建**的列族，二级**直接忽略**（不会自动出现）。
- 主库 **drop** 的列族，二级要到**下一次追赶**才 drop；但只要它还持有该列族的 handle，就**仍能读旧数据**（handle 不销毁，视图就在）。

这两条对「按租户动态建 CF」的业务很危险：二级的列族集合可能长期与主库不一致。

## What It Is Good For

| 场景 | 适配度 | 原因 |
| :--- | :--- | :--- |
| 读扩展（报表、搜索回填） | 好 | 只读、可多实例、追赶延迟可接受 |
| 离线分析 / 训练样本导出 | 好 | 不干扰主库前台，可拿稳定快照 |
| 备份源（配合 checkpoint） | 好 | 从二级做 checkpoint 不占主库 IO |
| 跨机房只读副本 | 一般 | 追赶延迟 + 文件共享需要同一文件系统（或可靠的共享存储） |
| 强一致读最新写 | 不适合 | 未 flush 的写不可见 |
| 写入 / 独立压实策略 | 不适合 | 所有写接口报错，压实关闭 |

一个常见架构：**主库 → 二级 → checkpoint → 对象存储**。这样备份的 IO 与 CPU 都落在二级，主库只承担写入。

## 与「只读打开」的区别

容易混淆：`Options::read_only = true` 打开的是**同一份 DB 元数据的只读句柄**（会拿锁、会影响主库），`OpenAsSecondary` 打开的是**另一套视图**（自己的 MANIFEST 副本、自己的 `secondary_path`、可以和主库并存）。

| 维度 | `read_only = true` | `OpenAsSecondary` |
| :--- | :--- | :--- |
| 能否与主库同时打开 | 不能（同一目录只能一个写者，只读也受限） | 能，多实例并存 |
| 是否跟随新数据 | 否（打开时那一刻） | 是，靠 `TryCatchUpWithPrimary()` |
| 写接口 | 报错 | 报错 |
| 适用 | 离线检查、修复前取证 | 在线只读副本 |

## 11.x 的变化

- **11.10**：修复二级的两类读问题——① **陈旧读**：从主库**已 flush** 的 WAL 回放的条目会无限期遮蔽已 flush 文件里的更新值；② 主库持有该 key 的文件暂时不可读时，二级可能**完全不再返回**这个 key。
- **11.13**：`max_bgerror_resume_count <= 0`（关闭自动恢复）时，压实/flush 期间的可重试 IO 错误升级为**硬后台错误**，写被停住直到 `DB::Resume()`——二级的「出错 → 追赶自愈」路径因此变窄。
- **11.14**：`SplitDB`/`MergeDB` 让主库可以拆/并，二级必须重新打开；`use_separate_remote_compaction_pool` 让远端压实走独立线程池（只影响主库调度）。

## Pitfalls

- 主库开了 `bytes_max_delete_chunk` 还挂二级：读到截断文件，报 `Corruption`。
- 依赖 `max_open_files = -1` 却在 `open_files_async = true` 下打开：保护不成立。
- 期望「写完立刻在二级可见」：未 flush 的写不在 MANIFEST 里。
- 主库新建 CF 后期望二级自动出现：不会，必须重开二级。
- 追赶间隔过长：单次追赶要打开大量文件，延迟飙升。
- 二级上做写操作：所有写接口报错，不要试图「顺手回填」。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Versioning and Manifest](/docs/CS/DB/RocksDB/Versioning_And_Manifest.md)
- [RateLimiter and SstFileManager](/docs/CS/DB/RocksDB/RateLimiter_And_SstFileManager.md)
- [Ingest and Checkpoint](/docs/CS/DB/RocksDB/Ingest_And_Checkpoint.md)
- [Operations](/docs/CS/DB/RocksDB/Operations.md)

## References

1. [Wiki: Read-only and Secondary Instances](https://github.com/facebook/rocksdb/wiki/Read-only-and-Secondary-instances)
2. [Wiki: Checkpoints](https://github.com/facebook/rocksdb/wiki/Checkpoints)
3. [Source: include/rocksdb/db.h（OpenAsSecondary / TryCatchUpWithPrimary）@ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/db.h)
4. [Source: include/rocksdb/sst_file_manager.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/sst_file_manager.h)
5. [Source: db/db_impl/db_impl_secondary.cc @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/db_impl/db_impl_secondary.cc)
