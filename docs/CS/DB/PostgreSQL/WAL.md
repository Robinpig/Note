## Introduction

WAL（Write-Ahead Log）是 PG 的预写日志，核心契约只有一句：**先在日志里顺序写清"哪个页被改成了什么"，才允许改动后的数据页落盘**。这条顺序保证换来三件事——崩溃后能重放、备库能追、能按时间点恢复。本文按"一条记录怎么产生、怎么落盘、怎么被重放"的顺序展开，重点在 LSN 的三个位置、XLogRecord 的物理布局、Full Page Writes 为什么吃掉大部分 WAL 体积，以及提交路径上的组提交。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（实测镜像 18.6，aarch64，Docker Desktop 本地盘） |
| WAL 段大小 | 16 MB（默认 `wal_segment_size`） |
| `full_page_writes` | `on`（默认，且不应关闭） |
| `wal_buffers` | 4 MB（`shared_buffers=128MB`，默认值 `-1` 解析为 1/32）；另测 64 kB 下限 |
| `wal_level` | `replica`（另测 `minimal` 的省法与代价） |
| 核实日期 | 2026-12-23 |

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

<div style="text-align: center;">

![WAL 三个 LSN](./img/wal-lsn-chain.svg)

</div>

<p style="text-align: center;">图 1. WAL 三个 LSN：一条记录沿 XLogInsert、WAL buffer、write、fsync 四站前进，insert LSN 永远不小于 write LSN，write LSN 永远不小于 flush LSN；提交只等最后一站。</p>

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

### The WAL Buffer Is a Ring of Pages

`wal_buffers` 不是字节意义上的"缓存池"，而是 **8 KB 页组成的环**：每个 WAL 页在写入前要先在共享内存里占一个环槽，占槽的同时把该槽的 24 字节页头填好。环被用满时，推进者必须先保证被覆盖的那一页已经 `write()` 出去，否则自己动手写：

```c
		OldPageRqstPtr = pg_atomic_read_u64(&XLogCtl->xlblocks[nextidx]);
		if (LogwrtResult.Write < OldPageRqstPtr)
		{
			...
				WriteRqst.Write = OldPageRqstPtr;
				WriteRqst.Flush = 0;
				XLogWrite(WriteRqst, tli, false);
			...
				pgWalUsage.wal_buffers_full++;
```

这段代码有两个后果：

- **插入者会做 IO**。WAL 写盘不是后台进程的专属工作，环满时插入 WAL 的前台进程自己调 `XLogWrite`，这就是"写 WAL 时 backend 处于 `WALWrite` 等待"的来源。
- **`wal_buffers` 决定一次 `write()` 的批量**。环越大，一次 `XLogWrite` 能连续吐出越多页，系统调用与设备队列压力越小。

实测：单会话单事务插入 10 万行（每行 1 KB 载荷，约 106 MB WAL）：

| `wal_buffers` | 耗时 | `wal_buffers_full` 增量 | 生成 WAL |
| :--- | ---: | ---: | ---: |
| 64 kB（下限，8 页） | 991 ms | 13,012 | 106,333,052 字节 |
| 4 MB（默认，512 页） | 589 ms | 12,024 | 106,332,998 字节 |

同样的字节数，**小缓冲慢 68%**；但两个值下 `wal_buffers_full` 都涨了约 1.2 万次——因为整个 106 MB 只有这一个会话在写，环上每一页都是它自己推出去、自己写出去的。也就是说这个计数器量的不是"缓冲不足"，而是"有多少页是插入者亲手写的"。

反过来，16 个会话各插入 1000 字节的小行（8 秒 56,012 个事务）时，`wal_buffers=64kB` 下 `wal_buffers_full` 增量是 **0**：多个写者互相把对方刚写好的页推出去，谁都不必自己写。**小 `wal_buffers` 的代价由"单个大写入者"承担，与并发无关**。

### Where the ~800 tps Ceiling Comes From

`pg_test_fsync` 在这块盘上的原始数字：

| 操作 | 吞吐 | 单次耗时 |
| :--- | ---: | ---: |
| `write, fsync, close` | 854 ops/s | 1,170 µs |
| `write, close, fsync` | 1,008 ops/s | 992 µs |
| `open_sync`（带 O_SYNC 的 16 kB 写） | 366 ops/s | 2,728 µs |
| 非同步 8 kB `write` | 752,631 ops/s | 1 µs |

一次 fsync 约 1.0–1.2 ms，理论上限就是 850 次/秒左右。实测提交侧：

| 并发 | 8 秒事务数 | WAL fsync 次数 | fsync/提交 | tps |
| :--- | ---: | ---: | ---: | ---: |
| `-c1` | 5,251 | 5,237 | 1.00 | 655 |
| `-c16` | 6,438 | 6,410 | 1.00 | 801 |
| `-c64` | 6,138 | 6,065 | 0.99 | 751 |

三档并发的 **fsync/提交 都约等于 1**，吞吐卡在 750–800 之间，正好是 `1/1.17 ms` 的九成。这组数字纠正一个常见推断：并发上来后吞吐只从 655 涨到 801（+22%），并不是因为组提交把多次 fsync 合并成一次（那样 fsync/提交会明显小于 1），而是因为等待期间 CPU 侧的开销被重叠掉了，**fsync 本身始终一次一个**。

组提交的代码路径确实存在（上面 `XLogFlush` 的注释就是它），只是要在"一次 fsync 期间有多个提交排到队尾"时才生效。当 fsync 已经慢到把提交节奏拉成每 1.2 ms 一发，队列里同时待刷的提交往往只有一两个，合并窗口就形不成。想让组提交真正起作用，要么盘更慢、要么真并发更高（且注意 `max_connections` 默认 100，`-c128` 会直接把连接打满，实测只跑出 114 个事务、fsync 3 次——那是失败的实验，不是吞吐数据）。

### Commit Latency Measured

`pgbench -c1 -T5`（单客户端、每事务一次提交、Docker Desktop 上的本地盘）：

| `synchronous_commit` | 平均延迟 | tps |
| :--- | ---: | ---: |
| `on`（默认） | 1.465 ms | 683 |
| `off` | 0.157 ms | 6374 |

单客户端下 fsync 占掉 89% 的提交时间。16 客户端并发时默认配置能到 750–800 tps（上一节已说明这个数就是 fsync 的上限），这也是下面这条反直觉结论的实验依据：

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

`pg_switch_wal()` 返回的是被切段里**最后一条记录之后**的位置。实测一次切段：返回值 `0/17E3128`，下一个位置直接变成 `0/2000000`——即 logId 从 0 进位到 1、段号从 1 进位到 2，中间那段空隙是切段记录与对齐填充。

## Page Headers Inside the Log

段文件不是"纯记录流"，每 8 KB 就是一个日志页，页头占掉开头一段：

```c
typedef struct XLogPageHeaderData
{
	uint16		xlp_magic;		/* magic value for correctness checks */
	uint16		xlp_info;		/* flag bits, see below */
	TimeLineID	xlp_tli;		/* TimeLineID of first record on page */
	XLogRecPtr	xlp_pageaddr;	/* XLOG address of this page */

	/*
	 * When there is not enough space on current page for whole record, we
	 * continue on the next page.  xlp_rem_len is the number of bytes
	 * remaining from a previous page; it tracks xl_tot_len in the initial
	 * header.  Note that the continuation data isn't necessarily aligned.
	 */
	uint32		xlp_rem_len;	/* total len of remaining data for record */
} XLogPageHeaderData;

#define SizeOfXLogShortPHD	MAXALIGN(sizeof(XLogPageHeaderData))
```

- 普通页：`SizeOfXLogShortPHD` = **24 字节**；
- 段的第一页额外带 `xlp_sysid` / `xlp_seg_size` / `xlp_xlog_blcksz` 三个校验字段，`SizeOfXLogLongPHD` = **40 字节**，并用 `XLP_LONG_HEADER` 标志标出来。

实测对得上：切段后新段的第一条记录 LSN 是 `0/02000028`，偏移正好 40；而段内其它页上"页首第一条记录"的偏移是 24（上一页刚好写满）或 24 + `xlp_rem_len`（上一页有记录被切断）。

一条记录长度超过本页剩余空间时会**跨页续写**，续写部分不带对齐：

| 起始 LSN | 偏移 | `tot` | 结束位置 | 下一条记录起始偏移 |
| :--- | ---: | ---: | :--- | ---: |
| `0/02001FC8` | 8136 | 64 | 下一页第 8 字节 | 32 = 24 + 8 |
| `0/02003FA0` | 8096 | 100 | 下一页第 4 字节 | 28 = 24 + 4 |
| `0/020046F0` | 1776 | 8241 | 跨两页，下一页续写 1825 字节 | 1856（`MAXALIGN64(24+1825)`） |

一个 16 MB 段里 4,008 条记录中有 **41 条跨页**。页头不是免费的：

\[
16\,777\,216 - 40 - 2047 \times 24 = 16\,728\,048
\]

即每段可放记录的空间比 16 MB 少 49,168 字节（**0.29%**）。这个损耗在 `pg_waldump --stats` 与 `pg_current_wal_lsn()` 的差额里能直接看到：某段统计窗口内记录总长 7,559,986 字节，物理跨度 7,582,872 字节，差 22,886 —— 约 926 个页头（926 × 24 = 22,224）加上对齐填充。

也正因为页头不计入"可用字节"，预留位置的代码把游标维护成**排除页头**的字节位置，加锁区里就只剩一次加法：

```c
	SpinLockAcquire(&Insert->insertpos_lck);

	startbytepos = Insert->CurrBytePos;
	endbytepos = startbytepos + size;
	prevbytepos = Insert->PrevBytePos;
	Insert->CurrBytePos = endbytepos;
	Insert->PrevBytePos = startbytepos;

	SpinLockRelease(&Insert->insertpos_lck);

	*StartPos = XLogBytePosToRecPtr(startbytepos);
	*EndPos = XLogBytePosToEndRecPtr(endbytepos);
	*PrevPtr = XLogBytePosToRecPtr(prevbytepos);
```

`XLogBytePosToRecPtr()` 负责把"可用字节位置"换算成物理 LSN（每跨 8 KB 加 24 字节页头）。这也解释了一个读日志时的困惑：**LSN 不是连续的**，两条相邻记录的 LSN 之差可能比上一条的 `tot` 大 24 或更多。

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

### Compression Measured

`wal_compression` 在 PG 18 是四选一的枚举（`off` / `pglz` / `lz4` / `zstd`），会话级可改。同一份 workload：2,000 行、每行 2 KB 纯重复字符、`fillfactor=100`，`CHECKPOINT` 后整表 `UPDATE`（每页首次修改都要写镜像）。

| `wal_compression` | 生成 WAL | 耗时 |
| :--- | ---: | ---: |
| `off` | 4,669,256 字节 | 32.1 ms |
| `pglz` | 649,544 字节（1/7.2） | 50.9 ms |
| `lz4` | 624,928 字节（1/7.5） | 18.9 ms |
| `zstd` | 595,528 字节（1/7.8） | 23.2 ms |

三点实测结论：

- **压缩比几乎只看"有没有压"**，三种算法差别不到 9%（pglz 649 kB / lz4 625 kB / zstd 596 kB）。因为整页镜像里大半是洞和重复填充，谁来压都差不多。
- **pglz 是唯一明显更慢的**（+59%），压得还最差。它的价值只在于内置、不依赖外部库。
- **lz4 比 off 还快**（18.9 ms vs 32.1 ms）。省下 4 MB 写入的 IO 时间，远大于压缩本身的开销——这也说明开启 `wal_compression` 的收益不只是省盘，也包括省 IO。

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
| `wal_buffers_full` | 457（含义见 The WAL Buffer Is a Ring of Pages） |

**0.6% 的记录吃掉 75% 的字节**。所以"WAL 生成速率异常"的第一排查项不是业务写入量，而是 checkpoint 频率、批量导入、以及是否有大表被反复"冷→热"。

> [!NOTE]
>
> 提示位（hint bit）的修改同样受保护。autovacuum 或普通查询给元组置 `HEAP_XMIN_COMMITTED` 时，如果该页在本轮 checkpoint 后还没写过 WAL，PG 会单独发一条 `XLOG FPI_FOR_HINT` 记录把整页带上（`pg_waldump` 里 `desc: FPI_FOR_HINT`）。这解释了"只读查询也能产生 WAL"的怪现象。

> [!WARNING]
>
> `full_page_writes=off` 只有在文件系统能保证 8 KB 原子写（如 ZFS、部分企业存储）时才安全。普通 ext4/XFS + 本地盘关掉它，一次掉电就可能让 redo 在坏页上重放出持续损坏。PG 18 默认 `on`，不要为了省 WAL 关它——正确的省法是调 `checkpoint_timeout` / `max_wal_size`，以及开 `wal_compression`。

## Bulk Page Logging in PG 18

建索引、`CREATE TABLE AS`、`COPY` 这类"整批新页"的操作，在 PG 18 里走一条独立的写路径：**绕开共享缓冲、页先攒在本地批次里、每 32 页打一条 WAL 记录**。入口是 `smgr_bulk_start_rel`：

```c
BulkWriteState *
smgr_bulk_start_rel(Relation rel, ForkNumber forknum)
{
	return smgr_bulk_start_smgr(RelationGetSmgr(rel),
								forknum,
								RelationNeedsWAL(rel) || forknum == INIT_FORKNUM);
}
```

`use_wal` 在启动时就定下来，后面整批页不再逐页判断。攒够一批后交给 `log_newpages()`，它把页按 `XLR_MAX_BLOCK_ID` 分批，一批一条 `XLOG_FPI`：

```c
	/*
	 * Iterate over all the pages. They are collected into batches of
	 * XLR_MAX_BLOCK_ID pages, and a single WAL-record is written for each
	 * batch.
	 */
	XLogEnsureRecordSpace(XLR_MAX_BLOCK_ID - 1, 0);

	i = 0;
	while (i < num_pages)
	{
		int			batch_start = i;
		int			nbatch;

		XLogBeginInsert();

		nbatch = 0;
		while (nbatch < XLR_MAX_BLOCK_ID && i < num_pages)
		{
			XLogRegisterBlock(nbatch, rlocator, forknum, blknos[i], pages[i], flags);
			i++;
			nbatch++;
		}

		recptr = XLogInsert(RM_XLOG_ID, XLOG_FPI);
```

批次容量就是 `MAX_PENDING_WRITES = XLR_MAX_BLOCK_ID`，也就是 32。实测在一张 20 万行的表上建 11 MB 索引（1,408 页）：

| 指标 | 实测值 |
| :--- | ---: |
| `XLOG/FPI` 记录数 | 45（44 条带 32 块，1 条带 4 块） |
| 带走的页镜像总数 | 1,412 |
| 单条记录长度 | `rec=452`、`tot=236,356` |
| `pg_waldump --stats=rmgr` | XLOG 记录占 99.99% 字节，Btree 记录 0 条 |

这解释了两个容易误判的现象：

- **索引构建的 WAL 里几乎没有 btree 记录**。按老版本的直觉，建索引应该产生一堆 `INSERT_LEAF` / 页分裂记录；PG 18 里它是整页镜像的批量 `XLOG_FPI`。用 `--stats=rmgr` 看到"Btree 占 0%"不是统计漏了，是记录类别换了。
- **索引构建的 WAL 量约等于索引大小**。236,356 / 32 ≈ 7.2 KB/页，比裸 8 KB 略小（洞被剔掉、镜像未压缩）。所以"建一个大索引会瞬间灌出一段 WAL"是可预测的，不需要靠经验估。

批次收尾时还有一个与 checkpoint 的配合：如果这批写入期间有 checkpoint 开始过，checkpoint 并不知道这些页，进程就自己 `smgrimmedsync`；否则只 `smgrregistersync` 把待 fsync 的文件登记给 checkpointer，由它统一刷：

```c
		if (bulkstate->start_RedoRecPtr != GetRedoRecPtr())
		{
			/*
			 * A checkpoint occurred and it didn't know about our writes, so
			 * fsync() the relation ourselves.
			 */
			MyProc->delayChkptFlags &= ~DELAY_CHKPT_START;
			smgrimmedsync(bulkstate->smgr, bulkstate->forknum);
			elog(DEBUG1, "flushed relation because a checkpoint occurred concurrently");
		}
		else
		{
			smgrregistersync(bulkstate->smgr, bulkstate->forknum);
			MyProc->delayChkptFlags &= ~DELAY_CHKPT_START;
		}
```

顺带一个可观察的副作用：这条路径不经过 buffer cache。`nbtsort.c` 的注释写明它"用 bulk smgr 装载绕开缓冲池"，页来自 `smgr_bulk_get_buf()` 分配的本地缓冲。所以建完索引后共享缓冲里并没有它的页，"建完立刻查"与"跑热再查"的读放大不是 bug，而是这条路径的必然结果。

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

## wal_level: Three Levels, Three Costs

`wal_level` 决定"哪些东西必须进 WAL"，判定入口是一个宏：

```c
#define XLogIsNeeded() (wal_level >= WAL_LEVEL_REPLICA)
```

`minimal` 下它恒为假，于是所有"数据页本身已经落盘就别再记日志"的优化都被放行。实测同一台机器上的四组对照：

| 操作 | `replica` | `minimal` |
| :--- | ---: | ---: |
| 30 万行 `CREATE TABLE AS` + 建索引（同一事务） | 43 MB | 102 kB |
| 同样三件事拆成三个事务 | — | 28 MB |
| 对已存在的表建 17 MB 索引 | 10.2 MB（那次索引 11 MB） | 41 kB |

三行数据说明 `minimal` 的省法不是"少记细枝末节"，而是**整份数据根本不进 WAL**：

- 同一事务里建表+灌数+建索引，102 kB 只剩目录与元数据；
- 一旦拆成多个事务，前面那个"表是本事务新建"的前提失效，数据必须记日志，WAL 立刻回到 28 MB；
- 对已存在的表建索引只写 41 kB，说明 PG 18 的批量页装载在 `minimal` 下把整批页都跳过了——索引 17 MB，WAL 41 kB。

代价是硬性的、且启动时就校验：

```
FATAL:  WAL streaming ("max_wal_senders" > 0) requires "wal_level" to be "replica" or "logical"
```

设 `wal_level=minimal` 必须先 `max_wal_senders=0`。换句话说 **`minimal` 与"任何形式的复制/PITR"在设计上互斥**：那些没进 WAL 的页，备库永远看不到，归档也补不回来。所以它只适合"初始化装载 + 事后立刻做一次 base backup"的场景，不能长期挂着。

还有一条容易被忽略的前提：跳过的那些页**必须自己保证落盘**。批量写路径最后走 `smgrimmedsync` / `smgrregistersync`，正是为此；如果把这套机制关掉（例如并发 checkpoint 竞态处理出错），崩溃后这些页就是"没日志也没落盘"的空白，redo 无从修复。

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
- 并发提上来并不等于组提交生效：实测 `-c16` 与 `-c64` 下 fsync/提交 仍约等于 1.00，吞吐钉在 `1/1.17 ms` 附近。
- `wal_buffers` 调小不伤并发小事务（16 会话下 `wal_buffers_full` 增量为 0），只让"单个大写入者"变慢 68%。
- 建索引的 WAL 里没有 Btree 记录：PG 18 是每 32 页一条 `XLOG_FPI` 的整页镜像。
- `wal_compression=lz4` 可能比 `off` 更快——省下的 4 MB 写入 IO 超过压缩开销。
- `wal_level=minimal` 能把 43 MB 压成 102 kB，但它连"有人在听 WAL"都不允许：`max_wal_senders` 必须为 0。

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
6. [PostgreSQL 18 Docs: pg_test_fsync](https://www.postgresql.org/docs/18/pgtestfsync.html)
7. [源码: src/include/access/xlogrecord.h (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/include/access/xlogrecord.h)
8. [源码: src/include/access/xlog_internal.h (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/include/access/xlog_internal.h)
9. [源码: src/include/access/xlog.h (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/include/access/xlog.h)
10. [源码: src/backend/access/transam/xlog.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/access/transam/xlog.c)
11. [源码: src/backend/access/transam/xloginsert.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/access/transam/xloginsert.c)
12. [源码: src/backend/storage/smgr/bulk_write.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/storage/smgr/bulk_write.c)
13. [源码: src/backend/access/nbtree/nbtsort.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/access/nbtree/nbtsort.c)
14. [源码: src/backend/access/transam/xact.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/access/transam/xact.c)
