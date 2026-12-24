## Introduction

PostgreSQL 的默认存储引擎是 **Heap（堆表）**：数据以 8 KB 页为单位，行版本追加写入、从不原地覆盖，旧版本由 VACUUM 回收。但"存一行"这件事在物理上要跨四层：**页内的 tuple** → **行外的 TOAST 链** → **旁路的 `_fsm`/`_vm` fork** → **切段的主文件**。

本篇按这个层次讲：页头与行指针怎么定位一行、`fillfactor` 留的白到底留在哪、TOAST 什么时候触发以及链长什么样、FSM/VM 两个 fork 各记什么、为什么 `pageinspect` 看到的 checksum 常常是 0。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（`REL_18_STABLE`，实测镜像 18.6） |
| 页大小 | 8192 字节（编译期 `--with-blocksize`，默认 8 KB） |
| 段大小 | 1 GB（编译期 `--with-segsize`，默认 1 GB，需 initdb 前确定） |
| 核实日期 | 2026-12-22 |

## Page Anatomy

一页 8 KB，开头是定长页头，结尾是 special space（heap 页为空，索引页放元数据），中间是 `pd_lower` 与 `pd_upper` 之间的空闲区：

```text
+--------------------+ 0
| PageHeaderData     |  24 byte：pd_lsn / pd_checksum / pd_flags / lower / upper / special
+--------------------+ <- pd_lower
| ItemIdData[]       |  每个 4 字节：lp_off(15bit) + lp_flags(2bit) + lp_len(15bit)
+--------------------+
|     free space     |
+--------------------+ <- pd_upper
| tuple data (从后往前长) |
+--------------------+
| special space      | <- pd_special（heap 页 = 8192）
+--------------------+ 8192
```

结构体原文（`src/include/storage/bufpage.h`）：

```c
typedef struct PageHeaderData
{
	/* XXX LSN is member of *any* block, not only page-organized ones */
	PageXLogRecPtr pd_lsn;		/* LSN: next byte after last byte of xlog
								 * record for last change to this page */
	uint16		pd_checksum;	/* checksum */
	uint16		pd_flags;		/* flag bits, see below */
	LocationIndex pd_lower;		/* offset to start of free space */
	LocationIndex pd_upper;		/* offset to end of free space */
	LocationIndex pd_special;	/* offset to start of special space */
	uint16		pd_pagesize_version;
	TransactionId pd_prune_xid; /* oldest prunable XID, or zero if none */
	ItemIdData	pd_linp[FLEXIBLE_ARRAY_MEMBER]; /* line pointer array */
} PageHeaderData;
```

实测一页（表 `f`，VACUUM 之后整页空出）：

```text
    lsn    | checksum | flags | lower | upper | special | pagesize | version | prune_xid
-----------+----------+-------+-------+-------+---------+----------+---------+-----------
 0/18B25C0 |        0 |     4 |    24 |  8192 |    8192 |     8192 |       4 |         0
```

读法：`lower = 24` 表示除页头外没有行指针（这一页已空），`upper = 8192` 与 `special` 重合表示没有任何 tuple 数据，`flags = 4` 是 `PD_ALL_VISIBLE`（这一页所有 tuple 对所有事务可见），`version = 4` 对应 8 KB 页。

两个容易踩的细节：

- **`ctid` 就是 `(block, lp_off)` 的序号**，不是 tuple 的实际字节偏移。tuple 在页内可以移动（`VACUUM FULL` 之外，页内整理也会搬动它们），但 line pointer 的序号不变——这是旧版 PG 里 `ctid` 不稳定的物理原因。
- **tuple 从页尾向页头方向生长**，所以新插入的行拿到的是更小的 `lp_off`，与"序号递增"方向相反。

<div style="text-align: center;">

![storage-page-anatomy](./img/storage-page-anatomy.svg)

</div>

<p style="text-align: center;">图 1. storage-page-anatomy：一页 8 KB 的内部布局与双向生长。页头固定 24 字节，行指针从页头往下排，行数据从页尾往上堆，中间 free space 随插入收窄；右侧给插入前后的 lower 与 upper 数值，并说明 ctid 是行指针序号而非字节偏移。</p>

## Tuple Header

每行的 `HeapTupleHeaderData` 是 MVCC 的物理载体：

| 字段 | 字节 | 含义 |
| :--- | :--- | :--- |
| `t_xmin` | 4 | 插入此行版本的事务 ID；tuple 的"出生证" |
| `t_xmax` | 4 | 删除/锁定此行版本的事务 ID |
| `t_field3` | 4 | union：`t_cid`（命令号）或老式 `t_xvac` |
| `t_ctid` | 6 | 指向新版本的 TID；版本链靠它串起来 |
| `t_infomask2` | 2 | 高位：列数；低位：`HEAP_HOT_UPDATED`/`HEAP_ONLY_TUPLE` 等 |
| `t_infomask` | 2 | 可见性/锁/状态位：`HEAP_XMIN_COMMITTED`/`HEAP_XMAX_INVALID`/`HEAP_COMBOCID` 等 |
| `t_hoff` | 1 | 头部总长（含 NULL 位图与对齐填充），用户数据从这里开始 |

> [!NOTE]
>
> NULL 列不占数据宽度，只在 `t_hoff` 之前的位图里占一位。所以"表有 100 列、只有 2 列非空"的行，物理长度接近"2 列 + 位图"，这也是宽表不一定胖的原因。

## Fillfactor and Free Space

`fillfactor` 控制一页最多填到多少，剩下的是**给同页更新（HOT）留的空间**。实测同一份数据（400 行、每行约 136 字节）两种设置：

| 设置 | 第 0 页 tuple 数 | `pd_upper` | 全表页数 |
| :--- | :--- | :--- | :--- |
| 默认（100） | 58 | 304 | 7 |
| `fillfactor = 50` | 29 | 4248 | 14 |

`upper = 4248` 正好是 8192 的一半，说明"50% 是页内字节比例，不是行数比例"。代价很直接：页数翻倍、扫描要多读一倍页；收益是更新能留在原页（HOT），不必更新索引。

判断该不该调，看 `pg_stat_user_tables.n_tup_upd` 与 `n_tup_hot_upd` 的比值——HOT 比例低且频繁更新非索引列时，降低 `fillfactor` 才划算。

## TOAST

一个 tuple 必须能放进一页，所以大字段要被"搬出去"。触发顺序是三层，不是一步到位：

1. **短值优化**：≤ 126 字节的变长值用 1 字节头（short varlena），不压缩不搬移。
2. **压缩**：超过阈值先按列的存储策略压缩（默认 `pglz`，可设 `lz4`），压缩后能塞进页内就到此为止。
3. **行外**：压缩后仍超过 `toast_tuple_target`（默认 2048 字节）就切块存进该表的 TOAST 表，行内只留 **18 字节指针**。

实测两种极端值（表 `s(id int, v text)`）：

| 行 | 原始长度 | `pg_column_size(v)` | 堆上 tuple 长度 | 结果 |
| :--- | :--- | :--- | :--- | :--- |
| `repeat('a', 100000)` | 100000 | 1156 | 1184 | 压缩后塞进页内，**未行外** |
| 300×md5 拼接（随机十六进制） | 9600 | 9600 | **46** | 压缩无收益，切成 5 块行外存储 |

第二行是关键：堆上只剩 46 字节 = 24（tuple 头）+ 4（`id`）+ 18（TOAST 指针）。

TOAST 表里的分块（`pg_toast.pg_toast_16439`，即 `s` 的 toast 表）：

```text
 chunk_id | chunk_seq | chunk_bytes
----------+-----------+-------------
    16444 |         0 |        1996
    16444 |         1 |        1996
    16444 |         2 |        1996
    16444 |         3 |        1996
    16444 |         4 |        1616
```

`chunk_id` 是**值级** ID（同一个字段的多个块共用），`chunk_seq` 是块序号，链尾长度不足说明到这里结束。单块 1996 字节不是随便取的，它由"一页放 4 个最大 toast 元组"反推（`src/include/access/heaptoast.h`）：

```c
 * containing at most TOAST_MAX_CHUNK_SIZE data bytes.  This number *must*
 * be small enough that the completed toast-table tuple (including the
 * ID and sequence fields and all overhead) will fit on a page.
 * The coding here sets the size on the theory that we want to fit
 * EXTERN_TUPLES_PER_PAGE tuples of maximum size onto a page.
 *
 * NB: Changing TOAST_MAX_CHUNK_SIZE requires an initdb.
 */
#define EXTERN_TUPLES_PER_PAGE	4	/* tweak only this */
```

那 18 字节指针的内容（`src/include/varatt.h`）：

```c
typedef struct varatt_external
{
	int32		va_rawsize;		/* Original data size (includes header) */
	uint32		va_extinfo;		/* External saved size (without header) and
								 * compression method */
	Oid			va_valueid;		/* Unique ID of value within TOAST table */
	Oid			va_toastrelid;	/* RelID of TOAST table containing it */
}			varatt_external;
```

`4+4+4+4 = 16` 字节加 2 字节外部变长头，正好 18。`va_extinfo` 低 30 位存"外部实际字节数"，高 2 位存压缩方法——所以即使行外存储，也能知道原来多大、是否被压缩。

存储策略（`ALTER TABLE ... ALTER COLUMN ... SET STORAGE`）：

| 策略 | 行为 | 适用 |
| :--- | :--- | :--- |
| `PLAIN` | 禁止压缩与行外 | 定长类型（`int`/`timestamp`），设了也不能生效 |
| `EXTENDED` | 先压缩，仍超限再行外 | 默认，最省空间 |
| `MAIN` | 先尝试不压缩；压缩只是行外的最后手段 | 已压缩过的数据（图片、gzip） |
| `EXTERNAL` | 不压缩，直接行外 | 需要快速整体读取的大文本（避免每次解压） |

> [!WARNING]
>
> `pg_column_size()` 对行外值返回的是**解压/解链后的逻辑尺寸**（上表第二行仍是 9600），不是磁盘占用。想知道真实占用，看 `pageinspect` 的 `lp_len`，或比较 `pg_relation_size(reltoastrelid)`。

<div style="text-align: center;">

![storage-toast-ladder](./img/storage-toast-ladder.svg)

</div>

<p style="text-align: center;">图 2. storage-toast-ladder：TOAST 的三层筛选。短值（不超过 126 字节）内联，超过则按列策略压缩，压缩后仍超 toast_tuple_target 才切块行外，行内只留 18 字节指针；下面给出 TOAST 表的分块条带、18 字节的字段拆解，以及两个极端实测值。</p>

## FSM

FSM（Free Space Map）回答"哪一页还塞得下一行"，避免每次 INSERT 都去扫页。它存在独立的 `_fsm` fork 里，粒度是**每页 1 字节**，值 = 空闲字节 / (BLCKSZ/256)，向下取整：

```text
It is important to keep the map small so that it can be searched rapidly.
Therefore, we don't attempt to record the exact free space on a page.
We allocate one map byte to each page, allowing us to record free space
at a granularity of 1/256th of a page.  Another way to say it is that
the stored value is the free space divided by BLCKSZ/256 (rounding down).
We assume that the free space must always be less than BLCKSZ, since
all pages have some overhead; so the maximum map value is 255.
```

`8192/256 = 32` 字节一档，所以实测值全是 32 的倍数，而"整页全空"恰好是 `255 × 32 = 8160`：

```text
-- 刚插满 500 行
 blkno | avail
-------+-------
     0 |   128
-- DELETE 100 行 + VACUUM
 blkno | avail
-------+-------
     0 |  8160
```

页内还有一棵二叉树，非叶节点存子树最大值，搜索时只看 `n >= 需求` 的分支，所以定位是 `O(log)` 而不是全扫。FSM 自己不精确：`128` 不代表精确 128 字节，只代表"落在 [128, 160)"这一档。

实测 `pg_relation_size('f','fsm')` 在 15 个 heap 页时为 24576 字节——FSM 按页扩展、并不与 heap 页数严格 1:1。

## VM

VM（Visibility Map）每页两个位（`src/backend/access/heap/visibilitymap.c`）：

```text
The visibility map is a bitmap with two bits (all-visible and all-frozen)
per heap page. A set all-visible bit means that all tuples on the page are
known visible to all transactions, and therefore the page doesn't need to
be vacuumed. A set all-frozen bit means that all tuples on the page are
completely frozen, and therefore the page doesn't need to be vacuumed even
if whole table scanning vacuum is required (e.g. anti-wraparound vacuum).
The all-frozen bit must be set only when the page is already all-visible.
```

两个位各支撑一个关键优化：**all-visible** 让 index-only scan 跳过回表可见性检查，**all-frozen** 让 anti-wraparound vacuum 跳过整页。

实测生命周期：

```text
-- 插入后、VACUUM 前
 vm  = 0                        -- _vm fork 还没被创建
 all_visible = f, all_frozen = f
-- VACUUM 后
 vm  = 8192
 all_visible = t, all_frozen = t
-- DELETE 一部分再 VACUUM（页被改动过）
 all_visible = f               -- 位被清掉
```

注意 `vm = 0`：**fork 文件是按需创建的**，一张刚写入的表在磁盘上没有 `_vm` 文件，`pg_relation_size(oid, 'vm')` 返回 0 不代表功能异常。

## Forks and Segments

一个 relation 在磁盘上不是单个文件，而是最多三个 fork：

| fork | 文件名后缀 | 内容 | 谁写 |
| :--- | :--- | :--- | :--- |
| main（0） | 无 | 数据页 | 所有写入 |
| fsm（1） | `_fsm` | 每页 1 字节空闲档位 | `RecordFreeSpace`/VACUUM |
| vm（2） | `_vm` | 每页 2 位可见性 | VACUUM、`visibilitymap_set` |

主 fork 还按 `RELSEG_SIZE`（默认 1 GB）切段：第一个段是 `16384`，之后是 `16384.1`、`16384.2`……这样单文件不会无限增长，备份工具与文件系统都更友好。`pg_relation_filepath('f')` 给出的是**首段**路径（实测 `base/5/16445`），后续段要自己拼后缀。

`relfilenode` 是物理文件名，通常等于 `pg_class.relfilenode`；`TRUNCATE`/`VACUUM FULL`/`CLUSTER`/`REINDEX` 会分配新 relfilenode，旧文件被删——**这是"物理文件名会变、逻辑表名不变"的来源**，也是为什么不能按文件名做外部硬链接备份。

## Checksums

`data_checksums` 在 initdb 时确定（PG 18 的官方镜像默认开启，`pg_controldata` 显示 `Data page checksum version: 1`）。校验和存在页头的 `pd_checksum`，用来发现"静默损坏"。

但 `pageinspect` 读出来的 `checksum` 常常是 **0**，因为校验和是在**页从共享缓冲区刷到磁盘时**才计算的。实测同一页：

```text
-- 页还在 shared_buffers 里（刚写完脏页，CHECKPOINT 之后也一样）
    lsn    | checksum | flags | lower | upper
 0/18780B8 |        0 |     4 |    24 |  8192

-- 重启容器（缓冲全部刷盘）之后
    lsn    | checksum | flags | lower | upper
 0/18780B8 |    30540 |     4 |    24 |  8192
```

`lsn` 一模一样、`checksum` 从 0 变成 30540——页内容没变，变的是"是否已经过 `PageSetChecksumInplace`"。所以：

- **别用 `page_header().checksum = 0` 判断"校验和没开"**，要看 `pg_controldata` 或 `SHOW data_checksums`。
- 校验和是**离线校验工具**的事：`pg_checksums --check` 会读全库逐页验算，运行中数据库不能直接用它（它要求干净关闭）。

## Full Page Writes

`full_page_writes` 默认开启：每个 checkpoint 之后，某页**第一次**被修改时，把整页（8 KB）写进 WAL。原因是操作系统写页不是原子的，崩溃时可能留下"半新半旧"的撕裂页，而 WAL 里的增量记录无法在撕裂页上重放。

代价是 WAL 体积膨胀（一次 checkpoint 周期内，被改过的每一页都要多写 8 KB）。缓解手段：

| 手段 | 效果 |
| :--- | :--- |
| `wal_compression = zstd` / `lz4` / `pglz` | 整页镜像压缩，通常能压到 1/3 以下 |
| 减少 checkpoint 频率（`max_wal_size`） | 周期变长，全页写的次数变少但单次更多 |
| 更小的 `shared_buffers` 无关 | 全页写与缓存大小无关，只与"页是否首次修改"有关 |

## Buffer Pool

`src/backend/storage/buffer/`：

- `bufmgr.c`：`ReadBuffer`/`MarkBufferDirty`/`ReleaseBuffer`/`FlushBuffer`
- `buf_table.c`：`BufferTag → BufferDescriptor` 哈希表
- `freelist.c`：clock-sweep 替换
- `localbuf.c`：临时表的本地 buffer

`BufferTag = { rnode, forkNum, blockNum }` 唯一确定一个磁盘页——三个 fork 共享同一个 buffer 池，因此 FSM/VM 页也要占 buffer。

**128 把分区锁**：`BufTable` 的哈希表被切成 128 个分片，各有一把 LWLock。同一分片内的逻辑读、物理读、脏页标记互相阻塞，不同分片之间并行；这也是"buffer 争用"表现为 `LWLock: BufferMapping` 的原因。

## Inspecting Pages

`pageinspect` + `pg_visibility` + `pg_freespacemap` 三个扩展基本覆盖了物理层观测：

```sql
CREATE EXTENSION pageinspect;
CREATE EXTENSION pg_visibility;
CREATE EXTENSION pg_freespacemap;

SELECT * FROM page_header(get_raw_page('f', 0));                 -- 页头
SELECT lp, lp_off, lp_len, t_xmin, t_infomask
  FROM heap_page_items(get_raw_page('f', 0));                    -- 行指针 + tuple 头
SELECT * FROM pg_visibility_map('f', 0);                         -- all_visible / all_frozen
SELECT * FROM pg_freespace('f') ORDER BY blkno;                  -- FSM 记录值
```

`pg_column_size` 量逻辑尺寸、`lp_len` 量物理长度、`pg_relation_size(oid, 'fsm')` 量 fork 大小——三个口径别混用。

## Common Pitfalls

1. **拿 `page_header().checksum = 0` 判定校验和没开**：内存页的该字段恒为 0，要看 `pg_controldata`。
2. **用 `pg_column_size` 估算磁盘占用**：行外值返回的是解链后的逻辑大小，真实占用要看 `lp_len` 或 toast 表。
3. **以为 `vm = 0` 是故障**：`_fsm`/`_vm` 按需创建，新表没有这个文件。
4. **以为 `fillfactor = 50` 是"每页存一半行"**：是字节比例，实测 29 vs 58 行已经接近但不等比。
5. **在 `PLAIN` 列上设压缩**：定长类型不支持，`SET STORAGE` 静默不生效。
6. **按文件名做备份/硬链接**：`VACUUM FULL` 会换 relfilenode，旧文件名消失。
7. **以为 TOAST 一定会压缩**：随机数据压缩率接近 0，纯粹是"切成 5 块搬走"，读的时候要多 5 次随机 I/O。
8. **`UPDATE` 全部列导致 HOT 失效**：HOT 要求"新版本能放进同一页且不改索引列"，`fillfactor` 留白正是为此。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [MVCC](/docs/CS/DB/PostgreSQL/MVCC.md)
- [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)
- [Index](/docs/CS/DB/PostgreSQL/Index.md)
- [WAL](/docs/CS/DB/PostgreSQL/WAL.md)

## References

1. [PostgreSQL 官方文档: Database Physical Storage](https://www.postgresql.org/docs/18/storage.html)
2. [PostgreSQL 官方文档: TOAST](https://www.postgresql.org/docs/18/storage-toast.html)
3. [PostgreSQL 官方文档: pageinspect](https://www.postgresql.org/docs/18/pageinspect.html)
4. [源码: `src/include/storage/bufpage.h`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/include/storage/bufpage.h)
5. [源码: `src/include/varatt.h`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/include/varatt.h)
6. [源码: `src/backend/storage/freespace/README`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/storage/freespace/README)
