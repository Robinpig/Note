## Introduction

InnoDB 是 MySQL 的默认存储引擎，也是唯一提供完整事务能力的引擎：DML 遵循 ACID、行级锁、一致性非锁定读、聚簇索引组织表、外键约束，崩溃后可恢复。这一页是**枢纽**：讲清它由哪几块组成、每块归谁管，细节分到各子册。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 源码核实基线 | tag `mysql-9.7.2` |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10） |

## Mental Model

![图 1. InnoDB 的三块：上块 buffer pool 装页，中间四条后台线程是唯一的搬运工，下块磁盘结构是页的最终归宿；读法是盯住「谁在搬、搬到哪」](img/mysql-innodb-arch.svg)

图 1. InnoDB 的三块与它们之间的搬运关系：读法是先看左右两边（内存 / 磁盘各有什么），再看中间的线程在搬什么。

三个由此固定下来的判断：

| 判断 | 依据 | 用在哪 |
| :--- | :--- | :--- |
| 「提交成功」等于 redo 落盘，不等于数据页落盘 | 事务提交只保证 `innodb_flush_log_at_trx_commit` 指定的 redo 同步 | 崩溃恢复、复制位点、备份一致性都以此为基准 |
| 所有写都是「改内存里的页」 | 数据页的修改发生在 buffer pool，脏页由 page cleaner 异步刷 | 为什么 buffer pool 大小决定了写性能与恢复时间 |
| 线程数不是越多越好 | master 只做调度，真正干活的是 io / page cleaner / purge 三类 | 调参要调对线程，别只调 `innodb_thread_concurrency` |

## Architecture

### Features

| 能力 | 支持 | 备注 |
| :--- | :--- | :--- |
| B-tree 索引 / 聚簇索引 | 是 | 数据即主键索引的叶子 |
| 事务 / MVCC / 行级锁 | 是 | 四种隔离级别全支持，默认 `REPEATABLE READ` |
| 外键约束 | 是 | 跨表一致性由引擎检查 |
| 全文索引 | 是 | 5.6 起 |
| 空间数据类型与索引 | 是 | 5.7 起 |
| 压缩数据 | 是 | `ROW_FORMAT=COMPRESSED` 的页内压缩 |
| 数据加密 | 是 | 由 Server 层的加密能力实现，不是引擎自建 |
| 备份 / PITR | 是 | 由 Server 层的 binlog 提供，引擎不参与 |
| Hash 索引 | 否 | 内部有自适应 Hash Index（AHI），但不可手动建 |
| 集群（多节点共享存储） | 否 | 需要 MySQL NDB Cluster 或外部方案 |
| 单表上限 | 64TiB | 实际受文件系统单文件上限约束 |

```sql
SHOW VARIABLES LIKE 'innodb_version';
SHOW ENGINE INNODB STATUS;
```

`SHOW ENGINE INNODB STATUS` 是唯一一个把「内存、线程、锁、IO、purge、死锁最近一次」全部摊开的入口，排查时先看它，再决定深入哪个子册。

### InnoDB In-Memory Structures

四块内存各有明确职责，逐项默认值与源码核对见 [Memory](/docs/CS/DB/MySQL/memory.md)：

| 结构 | 装什么 | 关键点 |
| :--- | :--- | :--- |
| buffer pool | 数据页与索引页 | 默认 128MB 起；LRU 分 young / old，`innodb_old_blocks_pct` 默认 37 |
| change buffer | 尚未落盘的二级索引页变更 | 上限 5%，只对非唯一二级索引有效 |
| adaptive hash index | 热点索引前缀的内存哈希 | 8.4 起默认 **OFF**，8 个分区只读 |
| log buffer | 待刷盘的 redo | 默认 64MB，提交时按 `innodb_flush_log_at_trx_commit` 决定同步时机 |

### InnoDB On-Disk Structures

| 结构 | 子册 |
| :--- | :--- |
| 表空间（系统 / file-per-table / general / undo / 临时） | [Tablespace](/docs/CS/DB/MySQL/tablespace.md) |
| 索引与 B-tree 页 | [Index](/docs/CS/DB/MySQL/Index.md)、[B-Tree](/docs/CS/DB/MySQL/B-Tree.md) |
| redo log | [Redo Log](/docs/CS/DB/MySQL/redolog.md) |
| undo log | [Undo Log](/docs/CS/DB/MySQL/undolog.md) |
| doublewrite buffer | [Double-Buffer](/docs/CS/DB/MySQL/Double-Buffer.md) |
| 磁盘上的文件清单与删除边界 | [File](/docs/CS/DB/MySQL/file.md) |

线程与缓冲相关的默认值，9.7 的口径如下：

| 参数 | 9.7 默认 | 管什么 |
| :--- | :--- | :--- |
| `innodb_read_io_threads` | 4 | 异步预读与读页 |
| `innodb_write_io_threads` | 4 | 异步写脏页 |
| `innodb_purge_threads` | 4 | 1 个 coordinator + 3 个 worker |
| `innodb_page_cleaners` | 4 | 刷脏页的线程数，通常等于 buffer pool instance 数 |
| `innodb_adaptive_hash_index` | OFF（8.4 起） | AHI 总开关 |
| `innodb_adaptive_hash_index_parts` | 8 | AHI 分区数，只读 |
| `innodb_old_blocks_pct` | 37（源码写作 `3/8`） | LRU 中 old 子表的比例 |
| `innodb_old_blocks_time` | 1000 | 进入 old 区后的保护时间（ms） |

> [!WARNING]
> 旧抓包里常见三种「看起来像默认值、其实不是」的条目：`innodb_undo_logs 128`（该变量 8.0 已移除）、`thread_pool_idle_timeout` / `thread_pool_max_threads`（企业版线程池插件）、`innodb_adaptive_hash_index ON`（8.4 起默认 OFF）。拿 5.7 的 `SHOW VARIABLES` 快照当现状，会把这三处一起抄错。

## Thread Model

InnoDB 的后台线程只有四类，各自职责边界很清楚：

| 线程 | 数量 | 干什么 | 阻塞了会怎样 |
| :--- | :--- | :--- | :--- |
| master | 1 | 按秒 / 按 10 秒做调度：刷 log buffer、合并 change buffer、唤醒 purge、清理 dict 缓存 | 用户请求照常，但后台任务停摆 |
| io threads | read + write 各 4，另 1 个 ibuf | 异步读页、异步写脏页、合并 change buffer | 读写变同步，延迟飙升 |
| page cleaner | 4 | 按脏页比例刷 LRU 与 flush list | 脏页堆积，checkpoint 追不上，写性能抖 |
| purge | 1 coordinator + 3 worker | 回收 undo、清理已删除记录与历史版本 | history list 变长，undo 膨胀，见 [Undo Log](/docs/CS/DB/MySQL/undolog.md) |

### Master Thread

master 的骨架就是「睡一下、看有没有活动、分别跑 active 或 idle 任务」，源码在 `srv/srv0srv.cc`：

```cpp
// srv0srv.cc
/** The master thread controlling the server. */
void srv_master_thread() {

  srv_slot_t *slot;

  THD *thd = create_thd(false, true, true, 0);

  ut_ad(!srv_read_only_mode);

  srv_main_thread_process_no = os_proc_get_number();
  srv_main_thread_id = std::this_thread::get_id();

  slot = srv_reserve_slot(SRV_MASTER);
  ut_a(slot == srv_sys->sys_threads);

  srv_master_main_loop(slot);

  srv_master_pre_dd_shutdown_loop();

  os_event_set(srv_threads.m_master_ready_for_dd_shutdown);

  /* This is just for test scenarios. */
  srv_thread_delay_cleanup_if_needed(true);

  while (srv_shutdown_state.load() < SRV_SHUTDOWN_MASTER_STOP) {
    srv_master_wait(slot);
  }

  srv_master_shutdown_loop();

  srv_main_thread_op_info = "exiting";
  destroy_thd(thd);
}
```

主循环在每次睡眠后被唤醒，先检查 redo 剩余空间，再根据「自上次以来有没有活动」二选一：

```cpp
/** Executes the main loop of the master thread.
@param[in]   slot     slot reserved as SRV_MASTER */
static void srv_master_main_loop(srv_slot_t *slot) {
  if (srv_force_recovery >= SRV_FORCE_NO_BACKGROUND) {
    /* When innodb_force_recovery is at least SRV_FORCE_NO_BACKGROUND,
    we avoid performing active/idle master's tasks. However, we still
    need to ensure that:
      srv_shutdown_state >= SRV_SHUTDOWN_PRE_DD_AND_SYSTEM_TRANSACTIONS,
    after we exited srv_master_main_loop(). Keep waiting until that
    is satisfied and then exit. */
    while (srv_shutdown_state.load() <
           SRV_SHUTDOWN_PRE_DD_AND_SYSTEM_TRANSACTIONS) {
      srv_master_wait(slot);
    }
    return;
  }

  ulint old_activity_count = srv_get_activity_count();

  while (srv_shutdown_state.load() <
         SRV_SHUTDOWN_PRE_DD_AND_SYSTEM_TRANSACTIONS) {
    srv_master_sleep();

    MONITOR_INC(MONITOR_MASTER_THREAD_SLEEP);

    /* Just in case - if there is not much free space in redo,
    try to avoid asking for troubles because of extra work
    performed in such background thread. */
    srv_main_thread_op_info = "checking free log space";
    log_free_check();

    if (srv_check_activity(old_activity_count)) {
      old_activity_count = srv_get_activity_count();
      srv_master_do_active_tasks();
    } else {
      srv_master_do_idle_tasks();
    }

    /* Let clone wait when redo/undo log encryption is set. If clone is already
    in progress we skip the check and come back later. */
    if (!clone_mark_wait()) {
      continue;
    }

    /* Allow any blocking clone to progress. */
    clone_mark_free();

    /* Purge any deleted tablespace pages. */
    fil_purge();
  }
}
```

两档任务的分工：

| 档 | 触发 | 做的事 |
| :--- | :--- | :--- |
| active（每秒） | 上次以来有活动 | 后台删表、合并 change buffer、刷 log buffer、脏页数超阈值时唤醒 page cleaner、history list 非空时唤醒 purge、按 `SRV_MASTER_DICT_LRU_INTERVAL` 清理 dict 缓存 |
| idle（每 10 秒） | 上次以来无活动 | 刷 log buffer、最多合并 5 个 change buffer 页、必要时刷最多 100 个脏页、回收空闲 undo |

注意 master 在 8.0 之后**已经不是主要干活的人**：刷脏页交给 page cleaner，合并 change buffer 与 purge 都交给了专职线程，master 退化成调度器。所以「master 卡住 = 数据库卡住」这个 5.6 时代的经验，今天不成立。

### IO Threads

`SHOW ENGINE INNODB STATUS` 的 FILE I/O 段会逐条列出每个 io 线程当前在等什么：

| 线程编号约定 | 角色 |
| :--- | :--- |
| I/O thread 0 | 通用读写线程，状态里常显示 `(null)` |
| I/O thread 1 | insert buffer（change buffer）线程 |
| 中间若干 | read thread，数量 = `innodb_read_io_threads` |
| 末尾若干 | write thread，数量 = `innodb_write_io_threads` |

`state: waiting for i/o request` 是健康状态；长期停在其它状态说明该类 IO 被打满，通常要调的是 buffer pool 大小或磁盘带宽，而不是线程数。

### Purge Thread

purge 在 8.0 之后是三段结构，而不是一个线程：

| 角色 | 职责 |
| :--- | :--- |
| coordinator | 从 history list 里挑出可以回收的事务，分派给 worker |
| worker | 真正删除被标记删除的记录、清理旧版本 |
| truncate | 按 `innodb_purge_rseg_truncate_frequency` 的节奏截断 undo 表空间 |

三个参数决定它的吞吐：`innodb_purge_threads`（4）、`innodb_purge_batch_size`（300）、`innodb_purge_rseg_truncate_frequency`（128）。purge 跟不上时，从 `History list length`（`SHOW ENGINE INNODB STATUS` 的 TRANSACTIONS 段）就能看出来，而不是从 CPU 看出来。

## Storage

### Disk I/O

InnoDB 尽量用异步 IO：发一个读请求就回去干别的，等回调。具体能力取决于平台——Linux 与 Windows 用操作系统的原生异步接口（io_submit / IOCP），其它平台退化为「多线程模拟」，线程会真的阻塞在读写上。这就是同一套参数在不同平台上表现不同的原因之一。

### File Space Management

三种放表的方式，边界在 [Tablespace](/docs/CS/DB/MySQL/tablespace.md)，这里只记分配语义：

| 方式 | 空间如何增长 | 空间如何回收 |
| :--- | :--- | :--- |
| 系统表空间（`innodb_data_file_path`） | 按配置的多文件顺序拼接，无条带 | 几乎不回收，文件只增不减 |
| file-per-table（默认） | 每表一个 `.ibd`，按 extent 扩展 | `DROP` / `TRUNCATE` 把文件还给文件系统 |
| general tablespace | `CREATE TABLESPACE ... ADD DATAFILE` 指定文件与扩展步长 | `DROP TABLESPACE`（需先清空） |

系统表空间里「表会被放在哪」不可控：新表从第一个数据文件开始往后分配，没有条带、也没有按表隔离。所以除了 change buffer，现代部署基本不在系统表空间里放业务表。

### Compression

InnoDB 有两条互不冲突的压缩路线，一层在页格式里，一层在文件系统里。

![图 2. 两条压缩路线：上半是页压缩（`ROW_FORMAT=COMPRESSED` + `KEY_BLOCK_SIZE`，内存需解压成 16KB 才能改一行、写回时重新压缩、压缩失败即分裂页），中间是透明页压缩（`COMPRESSION=zlib/lz4`，页大小不变，依赖文件系统 punch hole，可与前一条叠加），下半是「什么时候真的该压」的三条判断。](img/mysql-compression.svg)

| 路线 | 开关 | 作用层 | 内存代价 |
| :--- | :--- | :--- | :--- |
| 页压缩 | `ROW_FORMAT=COMPRESSED` + `KEY_BLOCK_SIZE` | 页格式（1/2/4/8/16KB 压缩页） | 需额外解压副本，buffer pool 可能双份占用 |
| 透明页压缩 | `COMPRESSION="zlib"` 或 `"lz4"` | 文件系统（punch hole） | 页大小不变，无解压副本 |
| 两者叠加 | 同时设置 | 先压页再压文件 | 同上，收益取决于数据冗余度 |

三处必须知道的边界：

1. **页压缩只支持 file-per-table 与 general tablespace**，系统表空间里的表不能压；且压缩表不支持 `ALGORITHM=INSTANT` 的 DDL，加列要走重建。
2. **压缩失败会分裂页**。`KEY_BLOCK_SIZE` 定得太小，一页数据压不进目标大小，InnoDB 就分裂成两页——结果是磁盘反而变大。`INNODB_CMP` 的 `compress_ops_ok / compress_ops` 低于一半就是明确信号。
3. **透明压缩依赖文件系统**。没有 hole punching 支持（部分 overlayfs、网络文件系统），压缩后文件不会缩小，`COMPRESSION=` 只是个昂贵的空转。

选型上一条经验：**只读或归档表压得最划算**（成本付一次、收益拿全程），高频更新的大表慎压（每次改一行都要解压、重压、必要时分裂）。数据本身已压缩（图片、zip、加密列）时两条路线都只会增加 CPU。

## Capacity and Limits

| 限制 | 值 |
| :--- | :--- |
| 单表列数 | 1017（含虚拟生成列） |
| 单表二级索引数 | 64 |
| 联合索引列数 | 16 |
| 索引键前缀（`DYNAMIC` / `COMPRESSED`） | 3072 字节 |
| 索引键前缀（`REDUNDANT` / `COMPACT`） | 767 字节 |
| 行长度（引擎内） | 上限约半页（4KB–32KB 页）；Server 层另有 65535 字节总和限制 |
| 单表 / 单表空间 | 64TiB，实际受文件系统单文件上限约束（如 ext4 为 16TiB） |
| redo 日志总量 | 512GB |
| 表空间最小值 | 略大于 10MB |
| 表空间文件路径 | 受 Windows `MAX_PATH` 限制 |

页大小会按比例压缩键长上限：8KB 页 → 1536 字节，4KB 页 → 768 字节。这是「把页调小省内存」最容易被忽略的代价。

关于「表大了 B-tree 会不会变高」，给一个可以自己算的量级：16KB 页、主键 8 字节、非叶节点一条记录约 20 字节（键 + 6 字节页号 + 头部），一页能放约 800 条。于是三层树（root + 一层内部 + 叶）覆盖约 \(800^2 = 6.4\times10^5\) 页 ≈ 10GB；四层树覆盖约 \(800^3 \approx 5\times10^8\) 页 ≈ 8TB。所以 10TB 以内的表通常停在 4 层——这来自每层扇出足够大，而不是来自某个硬限制。

## Links

- [Memory](/docs/CS/DB/MySQL/memory.md)
- [Index](/docs/CS/DB/MySQL/Index.md)
- [B-Tree](/docs/CS/DB/MySQL/B-Tree.md)
- [Redo Log](/docs/CS/DB/MySQL/redolog.md)
- [Tablespace](/docs/CS/DB/MySQL/tablespace.md)
- [MySQL Server](/docs/CS/DB/MySQL/MySQL.md)

## References

- [MySQL 9.7 Reference Manual: Introduction to InnoDB](https://dev.mysql.com/doc/refman/9.7/en/innodb-introduction.html)
- [MySQL 9.7 Reference Manual: InnoDB Limits](https://dev.mysql.com/doc/refman/9.7/en/innodb-limits.html)
- [MySQL 9.7 Reference Manual: InnoDB Architecture](https://dev.mysql.com/doc/refman/9.7/en/innodb-architecture.html)
