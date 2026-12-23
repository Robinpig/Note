## Introduction

WAL（Write-Ahead Log）是 PG 的预写日志，核心契约只有一句：**先在日志里顺序写清"哪个页被改成了什么"，才允许改动后的数据页落盘**。这条顺序保证换来三件事——崩溃后能重放、备库能追、能按时间点恢复。本文按"一条记录怎么产生、怎么落盘、怎么被重放"的顺序展开，重点在 LSN 的三个位置、XLogRecord 的物理布局、Full Page Writes 为什么吃掉大部分 WAL 体积，以及提交路径上的组提交。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（实测镜像 18.6） |
| WAL 段大小 | 16 MB（默认 `wal_segment_size`） |
| `full_page_writes` | `on`（默认，且不应关闭） |
| `wal_buffers` | 4 MB（本机 `shared_buffers=128MB`，默认值 `-1` 解析为 1/32） |
| 核实日期 | 2026-12-22 |

## LSN

LSN（Log Sequence Number）是 64 位单调递增偏移，唯一标识 WAL 里的一个字节位置，`pg_lsn` 类型显示为 `X/Y`。它同时是"日志进度"和"页的新旧标记"：数据页头部 `pd_lsn` 记录该页最后一次修改对应的 WAL 位置，重放时靠它判断哪些改动已经落进页里。

```sql
SELECT pg_current_wal_lsn();                        -- 0/181D920
SELECT pg_walfile_name(pg_current_wal_lsn());       -- 000000010000000000000001
SELECT pg_wal_lsn_diff('0/181D920', '0/17B9740');   -- 两条 LSN 之间的字节数
```

### Three Positions, Only Two Visible from SQL

WAL 内部维护三个位置：

| 位置 | 含义 | 谁推进 | SQL 接口 |
| :--- | :--- | :--- | :--- |
| insert | 已写进 WAL buffer 的末尾 | 每个做修改的 backend | `pg_current_wal_lsn()`（等价 insert 位置） |
| write | 已 `write()` 到内核页缓存的末尾 | 拿 `WALWriteLock` 的那个 backend / walwriter | 无 |
| flush | 已 `fsync()` 到稳定存储的末尾 | 同上，`XLogFlush` 之后 | `pg_current_wal_flush_lsn()` |

write 位置没有 SQL 函数（`pg_current_wal_write_lsn()` 在 18.6 上直接报 `function ... does not exist`），因为它只在 `XLogWrite` 内部有意义——真正决定事务是否"已承诺"的是 flush 位置。

### Recovery Starts at redo_lsn

```sql
SELECT checkpoint_lsn, redo_lsn, redo_wal_file, full_page_writes FROM pg_control_checkpoint();
-- checkpoint_lsn | 0/17B4EA8
-- redo_lsn       | 0/17B4E50   ← 比 checkpoint_lsn 早 88 字节
```

`redo_lsn` 指向 checkpoint 记录**之前**的位置，崩溃恢复从 `redo_lsn` 开始重放，而不是从 `checkpoint_lsn`。差值就是 checkpoint 记录本身的长度加对齐填充。

## The Write Path

一条 DML 的 WAL 生命周期分三段，跨三个函数：

1. **构造**（`XLogInsert`，`xloginsert.c`）：把 rmgr 给的 payload、块引用、必要时整页镜像拼成一条连续 record，先放本地栈上/临时 buffer，拿不到锁之前不做任何共享内存操作。
2. **入池**（`XLogInsertRecord`，`xlog.c`）：在 WAL buffer 里预留 `xl_tot_len` 空间，memcpy 进去，推进 insert/write 位置。**这一步不碰磁盘**。
3. **落盘**（`XLogFlush`，`xlog.c`）：提交时按需把到 `XactLastRecEnd` 为止的 WAL `write()` + `fsync()`。

`XLogFlush` 的核心设计是"一次 fsync 尽量多带别人的数据"：

```c
	/*
	 * Since fsync is usually a horribly expensive operation, we try to
	 * piggyback as much data as we can on each fsync: if we see any more data
	 * entered into the xlog buffer, we'll write and fsync that too, so that
	 * the final value of LogwrtResult.Flush is as large as possible. This
	 * gives us some chance of avoiding another fsync immediately after.
	 */
```

这就是**组提交**：并发事务的提交记录被合并进同一次 fsync。实测谁在真正 fsync（`pg_stat_io`，`object='wal'`）：

| backend_type | writes | fsyncs |
| :--- | ---: | ---: |
| client backend | 14243 | 13782 |
| walwriter | 44 | 41 |
| checkpointer | 2 | 2 |

普通同步提交的 fsync 由**第一个抢到 `WALWriteLock` 的 backend 自己完成**，walwriter 只在异步提交（`synchronous_commit=off`）或定时刷盘时兜底。所以"提交延迟 = 一次 fsync"，压力全在客户端进程上。

### Commit Latency Measured

`pgbench -c1 -T5`（单客户端、每事务一次提交、Docker Desktop 上的本地盘）：

| `synchronous_commit` | 平均延迟 | tps |
| :--- | ---: | ---: |
| `on`（默认） | 1.465 ms | 683 |
| `off` | 0.157 ms | 6374 |

单客户端下 fsync 占掉 89% 的提交时间。作为对比，16 客户端并发时默认配置已有 753 tps——组提交已经把 fsync 摊薄了，这也是下面这条反直觉结论的实验依据：

| 配置（`-c16`） | tps |
| :--- | ---: |
| `commit_delay=0`（默认） | 753.5 |
| `commit_delay=200`（微秒） | 631.1 / 679.5（两次） |

`commit_delay` 是"睡一小会儿等更多事务一起提交"，只在 fsync 稀缺、并发足够时才可能提升吞吐。并发已经能把 fsync 合并时，纯粹的 sleep 只增加延迟——实测吞吐反而降了 10%~16%。

## Checkpoint

checkpointer 后台进程周期性做四件事：

1. 把当前 insert 位置之前的所有 WAL 刷盘（确保 redo 起点的日志本身已在盘上）；
2. 把所有脏页刷盘；
3. 把新的 redo 起点写进 `pg_control`；
4. 记录本次 checkpoint 的元信息（`pg_control_checkpoint()` 可查）。

```sql
SELECT num_timed, num_requested, write_time, sync_time, buffers_written FROM pg_stat_checkpointer;
-- num_requested=2（手工 CHECKPOINT 两次）, write_time=6ms, sync_time=55ms, buffers_written=47
```

刷脏不是"一次性全刷"：`checkpoint_completion_target=0.9` 让刷写摊到 `0.9 × checkpoint_timeout` 的窗口里，并且分两轮扫描——第一轮按批次刷，第二轮补刷扫描期间又被弄脏的页。这样避免 checkpoint 造成一次 IO 尖峰。

触发条件两个：`checkpoint_timeout`（默认 5min）到期，或 WAL 生成量逼近 `max_wal_size`（默认 1GB）。

> [!WARNING]
>
> checkpoint 刷的是**数据页**，不是 WAL。WAL 由 `XLogFlush` 和 walwriter 负责。把两者混为一谈，会得出"提高 checkpoint 频率能减少 WAL"的错误结论——事实恰好相反，见下一节。

## WAL File Naming

WAL 文件在 `pg_wal/`（PG 10 之前是 `pg_xlog/`），默认每段 16 MB，文件名 24 个十六进制字符，由三个字段拼接：

```
00000001 00000000 00000001
└─ timeline ┘ └─ logId ─┘ └─ logSegNo ┘
```

- timeline：TimeLineID，从 1 起，一次 promote（或 PITR 切新时间线）加 1
- logId：逻辑日志号，16 MB 段下要跨越 4GB 才会 +1，实际几乎恒为 0
- logSegNo：段号，每 16 MB 加 1

```sql
SELECT pg_walfile_name(pg_current_wal_lsn());   -- 000000010000000000000001
SELECT pg_switch_wal();                          -- 强制切段（归档场景常用）
```

## XLogRecord Structure

record 的固定头（`src/include/access/xlogrecord.h`，字节序与原结构一致）：

```c
typedef struct XLogRecord
{
	uint32		xl_tot_len;		/* total len of entire record */
	TransactionId xl_xid;		/* xact id */
	XLogRecPtr	xl_prev;		/* ptr to previous record in log */
	uint8		xl_info;		/* flag bits, see below */
	RmgrId		xl_rmid;		/* resource manager for this record */
	/* 2 bytes of padding here, initialize to zero */
	pg_crc32c	xl_crc;			/* CRC for this record */

	/* XLogRecordBlockHeaders and XLogRecordDataHeader follow, no padding */

} XLogRecord;

#define SizeOfXLogRecord	(offsetof(XLogRecord, xl_crc) + sizeof(pg_crc32c))
```

同文件的整体布局说明：

```
 * The overall layout of an XLOG record is:
 *		Fixed-size header (XLogRecord struct)
 *		XLogRecordBlockHeader struct
 *		XLogRecordBlockHeader struct
 *		...
 *		XLogRecordDataHeader[Short|Long] struct
 *		block data
 *		block data
 *		...
 *		main data
```

即"定长头 + 若干块头 + 主数据头 + 块数据 + 主数据"。每个块头以单字节 `id` 开头，用来区分块引用与主数据：块引用 `id` 取 0~`XLR_MAX_BLOCK_ID`（32），`255/254/253/252` 四个保留值分别是 `XLR_BLOCK_ID_DATA_SHORT`、`DATA_LONG`、`ORIGIN`、`TOPLEVEL_XID`。

块头本体：

```c
typedef struct XLogRecordBlockHeader
{
	uint8		id;				/* block reference ID */
	uint8		fork_flags;		/* fork within the relation, and flags */
	uint16		data_length;	/* number of payload bytes (not including page
								 * image) */
```

`fork_flags` 低 4 位是 fork 号（main/fsm/vm），高位是标志：`BKPBLOCK_HAS_IMAGE`（块数据是整页镜像）、`BKPBLOCK_HAS_DATA`（有块级 payload）、`BKPBLOCK_WILL_INIT`（redo 会重建该页）、`BKPBLOCK_SAME_REL`（与上一块同表，省略 RelFileLocator）。带镜像时后面紧跟 `XLogRecordBlockImageHeader`。

几个容易读错的字段：

| 字段 | 含义 |
| :--- | :--- |
| `xl_tot_len` | 整条 record 含镜像的总长，是预留 WAL buffer 空间的依据 |
| `xl_len`（在块/数据头里体现为 `data_length`） | 只算 rmgr payload，不含整页镜像 |
| `xl_prev` | 上一条 record 的 LSN，构成反向链，`pg_waldump` 输出里的 `prev` 就是它 |
| `xl_info` | 低 4 位 `XLR_INFO_MASK` 是通用标志，高 4 位 `XLR_RMGR_INFO_MASK` 由 rmgr 自定义（如 `XLOG_HEAP_INSERT`） |
| `xl_rmid` | 资源管理器 ID，决定 redo 时调哪个 `rmgr_redo` |

`pg_waldump` 输出里的 `len (rec/tot)` 就是这两级长度，两者差异直接暴露整页镜像：

```
rmgr: Heap  len (rec/tot):   1525/  1525, tx: 762, lsn: 0/017C19F0, prev 0/017C19B8,
  desc: UPDATE old_xmax: 762, old_off: 2, new_xmax: 0, new_off: 10,
  blkref #0: rel 1663/1/2619 blk 18, blkref #1: rel 1663/1/2619 blk 0
rmgr: Btree len (rec/tot):     53/  5473, tx: 760, lsn: 0/017B9978, prev 0/017B9938,
  desc: INSERT_LEAF off: 269, blkref #0: rel 1663/1/16390 blk 4 FPW
```

第二条 `rec=53` 而 `tot=5473`，多出来的 5420 字节就是该 btree 页的整页镜像（`FPW` 标记）。

## Full Page Writes

这是 WAL 里最容易被低估的机制：**它决定了 WAL 体积的大头，而不是你写的数据量**。

### Why a Full Page Image

操作系统写一个 8 KB 页不是原子的。掉电时磁盘上可能是"半新半旧"的页（torn page）。redo 是在这些页上做增量重放的，一旦页本身已经坏了，增量重放只会把错误固化。所以 PG 在"无法确认页在磁盘上是完好的"时候，干脆连同整页内容一起写进 WAL，重放时先整页覆盖、再应用增量。

判定条件只有一行（`xloginsert.c`，全局开启 FPI 的强制标志与普通判定合一）：

```c
		else
		{
			/*
			 * We assume page LSN is first data on *every* page that can be
			 * passed to XLogInsert, whether it has the standard page layout
			 * or not.
			 */
			XLogRecPtr	page_lsn = PageGetLSN(regbuf->page);

			needs_backup = (page_lsn <= RedoRecPtr);
```

`RedoRecPtr` 是本轮 checkpoint 的 redo 起点。页的 `pd_lsn` 比它旧（含等于），说明这页在"上一个能保证完好的时点"之后没被刷过，磁盘上可能是旧版本，于是写整页镜像。翻译成人话：**checkpoint 之后，每一页的第一次修改都要多写 8 KB**。

### The WAL Cost of One UPDATE

表 `w(id int primary key, v text)` 1000 行，`CHECKPOINT` 后用 `pg_wal_lsn_diff` 测量相邻 LSN：

| 操作 | 生成的 WAL 字节 |
| :--- | ---: |
| checkpoint 后第一条 `UPDATE`（表页 + 索引页，另带一条 hint 位整页写） | 18464 |
| 同一页紧接着的第二次 `UPDATE` | 112 |
| 同一页第三次 `UPDATE` | 112 |
| 插入 1 行（索引页首次修改，触发 FPW） | 5608 |
| 删除 1 行（页已热） | 96 |

同一个逻辑操作，差 **165 倍**。`pg_waldump` 把这 18464 字节拆得清清楚楚：

```
rmgr: XLOG  len (rec/tot): 49/8213, tx: 0,   lsn: 0/017B4F20, prev 0/017B4EA8,
  desc: FPI_FOR_HINT, blkref #0: rel 1663/5/16384 blk 0 FPW
rmgr: Heap  len (rec/tot): 54/  54, tx: 755, lsn: 0/017B6F50, prev 0/017B4F20,
  desc: LOCK xmax: 755, off: 1, infobits: [LOCK_ONLY, EXCL_LOCK],
  blkref #0: rel 1663/5/16384 blk 0
rmgr: Heap  len (rec/tot): 73/2641, tx: 755, lsn: 0/017B6F88, prev 0/017B6F50,
  desc: UPDATE old_xmax: 755, old_off: 1, new_off: 58,
  blkref #0: rel 1663/5/16384 blk 5 FPW, blkref #1: rel 1663/5/16384 blk 0
rmgr: Btree len (rec/tot): 53/7453, tx: 755, lsn: 0/017B79E0, prev 0/017B6F88,
  desc: INSERT_LEAF off: 3, blkref #0: rel 1663/5/16390 blk 1 FPW
rmgr: Transaction len (rec/tot): 34/34, tx: 755, lsn: 0/017B9718, prev 0/017B79E0,
  desc: COMMIT 2026-12-22 00:50:55.204624 UTC
```

| 记录 | 字节 | 说明 |
| :--- | ---: | :--- |
| `FPI_FOR_HINT` | 8213 | 提示位触发的整页写：8164 字节镜像（页内洞已剔掉）+ 49 字节头 |
| `Heap LOCK` | 54 | 行锁标记，纯增量 |
| `Heap UPDATE` | 2641 | 载荷 73 字节，另带堆页（blk 5）压缩镜像 |
| `Btree INSERT_LEAF` | 7453 | 载荷 53 字节，另带索引页（blk 1）压缩镜像 |
| `COMMIT` | 34 | 事务提交 |

真正的行数据只有 UPDATE 那 73 字节（还要含块头与新旧 line pointer），剩下 18300 多字节全是为了"让重放能在任意坏页上做"。热页上的 112 字节则是 69（HOT_UPDATE）+ 34（COMMIT）+ 对齐填充，一个镜像都没有。

`pg_waldump` 里能直接看到这两类记录的差别：

```
rmgr: Btree  len (rec/tot): 53/5473, tx: 760, desc: INSERT_LEAF off: 269,
  blkref #0: rel 1663/1/16390 blk 4 FPW
rmgr: Heap   len (rec/tot): 69/  69, tx: 757, desc: HOT_UPDATE old_xmax: 757,
  old_off: 59, new_off: 60, blkref #0: rel 1663/5/16384 blk 5
```

一条 record 可以带多个块的镜像，`tot` 会叠起来：

```
rmgr: Heap len (rec/tot): 72/16292, tx: 762, desc: LOCK xmax: 762, off: 1, infobits: [LOCK_ONLY, EXCL_LOCK],
  blkref #0: rel 1663/1/2619 blk 0 FPW, blkref #1: rel 1663/1/2619 fork vm blk 0 FPW
```

`rec=72`、`tot=16292`：两个 8 KB 页的镜像。这就是"改一行系统表却产生 16 KB WAL"的机制来源。

### Images Compress, and Pages Have Holes

页内部通常有一段全零的空洞（`pd_lower` 与 `pd_upper` 之间），写镜像时会被剔除；`wal_compression` 开启后再额外压一遍，算法可选 pglz / lz4 / zstd（`xlogrecord.h` 里是三个独立位）：

```c
#define BKPIMAGE_HAS_HOLE		0x01	/* page image has "hole" */
#define BKPIMAGE_APPLY			0x02	/* page image should be restored
										 * during replay */
/* compression methods supported */
#define BKPIMAGE_COMPRESS_PGLZ	0x04
#define BKPIMAGE_COMPRESS_LZ4	0x08
#define BKPIMAGE_COMPRESS_ZSTD	0x10
```

如果压缩省下的字节数还不够存"洞的位置"这个额外头部，PG 会直接存原始镜像——所以 `tot` 有时是 8241（8192 + 49 字节头，完全没压）、有时是 5473。

### Quantifying the Share

一次实验（1000 行表 + 若干次 checkpoint/更新 + 建索引）后用 `pg_waldump --stats=rmgr` 统计整段 WAL：

| 指标 | 值 |
| :--- | ---: |
| 记录数 | 569 |
| 总字节 | 407484 |
| 其中带整页镜像的字节 | 305836 |
| 镜像字节占比 | 75.05% |
| Heap 记录字节 / 占比 | 254403 / 62.43% |
| Btree 记录字节 / 占比 | 29448 / 7.23% |

`pg_stat_wal` 给出同一个结论的另一个视角（累计值）：

| 列 | 值 |
| :--- | ---: |
| `wal_records` | 351910 |
| `wal_fpi` | 2165 |
| `wal_fpi / wal_records` | 0.6% |
| `wal_bytes` | 44.7 MB |
| `wal_buffers_full` | 457 |

**0.6% 的记录吃掉 75% 的字节**。所以"WAL 生成速率异常"的第一排查项不是业务写入量，而是 checkpoint 频率、批量导入、以及是否有大表被反复"冷→热"。

> [!NOTE]
>
> 提示位（hint bit）的修改同样受保护。autovacuum 或普通查询给元组置 `HEAP_XMIN_COMMITTED` 时，如果该页在本轮 checkpoint 后还没写过 WAL，PG 会单独发一条 `XLOG FPI_FOR_HINT` 记录把整页带上（`pg_waldump` 里 `desc: FPI_FOR_HINT`）。这解释了"只读查询也能产生 WAL"的怪现象。

> [!WARNING]
>
> `full_page_writes=off` 只有在文件系统能保证 8 KB 原子写（如 ZFS、部分企业存储）时才安全。普通 ext4/XFS + 本地盘关掉它，一次掉电就可能让 redo 在坏页上重放出持续损坏。PG 18 默认 `on`，不要为了省 WAL 关它——正确的省法是调 `checkpoint_timeout` / `max_wal_size`，以及开 `wal_compression`。

## Resource Manager

`src/backend/access/transam/rmgr.c` 维护一张 `RmgrData` 数组，每个 rmgr 提供 `rm_redo`、`rm_desc`、`rm_identify` 等回调。redo 阶段靠 record 里的 `xl_rmid` 查表分派。

| RMGR | 模块 | 覆盖的记录 |
| :--- | :--- | :--- |
| `RM_XLOG_ID` | xlog.c | checkpoint、FPI_FOR_HINT、参数变更、restore point |
| `RM_XACT_ID` | xact.c | 提交/回滚/清理、子事务 |
| `RM_SMGR_ID` | smgr | 建文件、截断、落盘标记 |
| `RM_HEAP_ID` | heap | INSERT/UPDATE/DELETE/LOCK/INPLACE、可见性位清理 |
| `RM_HEAP2_ID` | heap2 | PRUNE、VACUUM 清理、freeze |
| `RM_BTREE_ID` | nbtree | 叶子插入、页分裂、删除、vacuum |
| `RM_STANDBY_ID` | standby | 运行中备库的 xid 快照、`RunningXacts` |
| `RM_LOGICALMSG_ID` | logical | 逻辑解码自定义消息 |

> [!NOTE]
>
> XLog 与 WAL 是同一件事的两个名字：代码层至今保留 `XLog*` 前缀（`XLogInsert`、`XLogRecord`），SQL 层与文档统一叫 WAL。

## Crash Recovery

`StartupXLOG` 是恢复的唯一入口，顺序是：

1. 读 `pg_control`，取 `redo_lsn`、`timeline_id`、`full_page_writes` 等；
2. 从 `redo_lsn` 起逐条读 record，按 `xl_rmid` 分派到 `rmgr_redo`；
3. 遇到带镜像的块，**先用镜像整页覆盖，再应用本条 record 的增量**（这个顺序是 torn page 能被修复的原因）；
4. 追到 WAL 末尾，进入一致状态，做一次 end-of-recovery checkpoint（这次 checkpoint 之后，被重放过的 WAL 就可以被回收）；
5. 若是归档恢复，则先 apply 归档/流式 WAL 到 `recovery_target_*`，再切新时间线。

恢复期间数据库不接受写入连接；hot standby 模式下只读查询可以并行进行，但要等 `minRecoveryPoint` 对应的 WAL 落盘才可见。

WAL 记录里没有"页号 → 页内容"的索引，重放成本与 checkpoint 之后的 WAL 长度成正比，这也是 checkpoint 存在的意义：**它用一次全量刷脏，换掉未来恢复时的重放量**。

## WAL Archiving and PITR

```ini
wal_level = replica               # minimal / replica / logical
archive_mode = on                 # always = 备库也归档
archive_command = 'test ! -f /pgbackup/%f && cp %p /pgbackup/%f'
archive_timeout = 60              # 低写入量时强制切段，控制 RPO
```

归档实现细节：`archive_command` 只处理已完整的段；PG 会先把段重命名为 `.ready`，归档成功后建 `.done`，失败则每 `archive_retry_interval` 重试。进度看 `pg_stat_archiver` 的 `last_archived_wal` / `failed_count`。

```bash
pg_basebackup -D /backup/base -Ft -z -P
# 恢复：restore_command 拉回 WAL，再设 recovery_target_time / _xid / _lsn / _name
```

PITR 的完整演练（`recovery.signal`、恢复目标类型、时间线切换、`recovery_target_action`）见 [Backup](/docs/CS/DB/PostgreSQL/Backup.md)。

> [!NOTE]
>
> 复制槽（`pg_replication_slots`）解决的是"备库/逻辑订阅者来不及消费"，它不提供 PITR——槽的 `restart_lsn` 之前的数据一旦丢失，只能靠 base backup 重做。归档与槽是两套独立机制，前者能回放历史，后者只能追上现在。

## WAL Retention and Bloat

WAL 不是想删就能删：`min_wal_size`（80MB）到 `max_wal_size`（1GB）之间由 checkpoint 裁决回收；之外还有三类"钉子"：

| 钉子 | 作用范围 | 解除方式 |
| :--- | :--- | :--- |
| 复制槽 `restart_lsn` | 单槽 | 消费推进 / 删槽 |
| `wal_keep_size` | 全体备库兜底 | 备库追上后自动释放 |
| 归档未完成 `.ready` 段 | 归档队列 | 修 `archive_command` |

排查 WAL 目录膨胀，先看是谁钉住了最老的位置：

```sql
-- 每个槽落后多少字节
SELECT slot_name, active, restart_lsn,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS behind
FROM pg_replication_slots ORDER BY 4 DESC;

-- 归档是否卡住
SELECT last_archived_wal, last_failed_wal, failed_count, last_archived_time FROM pg_stat_archiver;

-- 当前 WAL 目录占用
SELECT count(*) AS segs, pg_size_pretty(count(*) * 16 * 1024 * 1024) AS total FROM pg_ls_waldir();
```

`max_slot_wal_keep_size`（默认 `-1` 即无限）是唯一的保护网：设成有限值后，超限的槽会被标记 `wal_status = 'lost'`，从"备库永久卡住"变成"备库必须重建"——多数生产环境应该显式设成 `max_wal_size` 的量级。

## Synchronous Commit

`synchronous_commit` 的语义层次（由弱到强）：

| 值 | 提交返回前必须满足 |
| :--- | :--- |
| `off` | 不等待任何刷盘（异步提交，最多丢 `3 × wal_writer_delay`） |
| `local` | 本地 WAL 刷盘 |
| `remote_write` | 本地刷盘 + 同步备已 `write()` 到其内核缓存 |
| `on`（默认） | 本地刷盘 + 同步备已 `fsync()` 到其稳定存储 |
| `remote_apply` | 本地刷盘 + 同步备已回放，备库查询可见 |

关键前提：**这些差异只在 `synchronous_standby_names` 非空时才有意义**。官方文档的原话是「If synchronous_standby_names is empty, the only meaningful settings are on and off; remote_apply, remote_write and local all provide the same local synchronization level as on」——单机部署里把 `on` 改成 `local` 不产生任何行为差异。老文档常写成"`on` = 本地刷盘 + 同步备确认"，漏掉的正是这半句。

几个实用口径：

- 提交路径上的判定在 `RecordTransactionCommit`，条件不满足就完全跳过 fsync：

```c
	if ((wrote_xlog && markXidCommitted &&
		 synchronous_commit > SYNCHRONOUS_COMMIT_OFF) ||
		forceSyncCommit || nrels > 0)
	{
		XLogFlush(XactLastRecEnd);
```

- 事务级覆盖：`SET LOCAL synchronous_commit TO off`，用于"批量导入 + 可接受重做"的场景；注意它只管提交，不管 `COMMIT` 之后的可见性。
- `off` 不会造成数据库不一致，只会丢"已被报告成功"的尾部事务；恢复后这些事务表现得像被干净回滚。
- 同步备宕机会把主库提交**卡住**（不是降级），`synchronous_standby_names` 的 `FIRST 1 (...)` / `ANY 1 (...)` 语法决定候选集；`synchronous_commit=remote_write` 是"备库进程崩不丢、备库 OS 崩可能丢"的折中。

## Counterintuitive Points

- checkpoint 越频繁，WAL 越多：每次 checkpoint 都把 `RedoRecPtr` 推进，导致全库"下一次修改"重新产生整页镜像。
- 只读负载也会写 WAL：hint bit 置位触发 `FPI_FOR_HINT`。
- 改一行系统表可能产生 16 KB WAL：一条 record 带两个块的镜像（表页 + VM 页）。
- 单客户端提交延迟几乎全由 fsync 决定（实测 1.465 ms vs 0.157 ms）；而并发上去后调 `commit_delay` 反而更慢。
- `synchronous_commit=on` 在没配同步备时并不比 `local` 更安全，两者行为完全一致。
- 恢复从 `redo_lsn` 开始，不是从 `checkpoint_lsn`；两者相差恰好一条 checkpoint 记录。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Storage](/docs/CS/DB/PostgreSQL/Storage.md)
- [MVCC](/docs/CS/DB/PostgreSQL/MVCC.md)
- [Backup](/docs/CS/DB/PostgreSQL/Backup.md)
- [Replication](/docs/CS/DB/PostgreSQL/Replication.md)
- [MySQL binlog](/docs/CS/DB/MySQL/binlog.md)

## References

1. [PostgreSQL 18 Docs: Write-Ahead Logging (WAL)](https://www.postgresql.org/docs/18/wal.html)
2. [PostgreSQL 18 Docs: WAL Configuration](https://www.postgresql.org/docs/18/runtime-config-wal.html)
3. [PostgreSQL 18 Docs: Asynchronous Commit](https://www.postgresql.org/docs/18/wal-async-commit.html)
4. [PostgreSQL 18 Docs: Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/18/continuous-archiving.html)
5. [PostgreSQL 18 Docs: pg_waldump](https://www.postgresql.org/docs/18/pgwaldump.html)
6. [源码: src/include/access/xlogrecord.h (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/include/access/xlogrecord.h)
7. [源码: src/backend/access/transam/xloginsert.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/access/transam/xloginsert.c)
8. [源码: src/backend/access/transam/xact.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/access/transam/xact.c)
