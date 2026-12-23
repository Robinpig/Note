## Introduction

PG 的 MVCC 只有一条规则：**每个行版本记录"谁插入了我（`t_xmin`）、谁删除/更新了我（`t_xmax`）"，读者拿自己那份快照去比对这两个 xid**。写者从不覆盖旧行，读者从不加锁，冲突被推到 VACUUM 那侧。

本文按"行头五个字段 → 快照结构 → 可见性判定代码 → index-only scan 与可见性映射 → 命令级可见性与 combo CID → 快照从哪来"的顺序展开。隔离级别本身的取舍见 [Transaction](/docs/CS/DB/PostgreSQL/Transaction.md)，回收侧见 [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)，本文只讲**判定这一件事**。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（实测镜像 18.6） |
| 源码基线 | `REL_18_STABLE` |
| 核实日期 | 2026-12-22 |

## Tuple Header: The Five Fields

行头的 xid 部分是一个定长 12 字节的结构（`src/include/access/htup_details.h`）：

```c
typedef struct HeapTupleFields
{
	TransactionId t_xmin;		/* inserting xact ID */
	TransactionId t_xmax;		/* deleting or locking xact ID */

	union
	{
		CommandId	t_cid;		/* inserting or deleting command ID, or both */
		TransactionId t_xvac;	/* old-style VACUUM FULL xact ID */
	}			t_field3;
} HeapTupleFields;
```

五个字段各管一件事：

| 字段 | 含义 | 易错点 |
| :--- | :--- | :--- |
| `t_xmin` | 插入该版本的事务 | 冻结后是"置了 hint 位"，不是把它改成 2 |
| `t_xmax` | 删除/锁定该版本的事务 | **非零不等于被删除**：可能只是行锁，也可能是多事务 ID |
| `t_cid` | 插入或删除该版本的命令号（`cmin`/`cmax`） | 同一事务内多次改动时会被换成 combo 索引 |
| `t_ctid` | 若本行被更新，指向新版本的位置（`(页号, 行号)`） | 这是 HOT 链/版本链的指针 |
| `t_infomask` / `t_infomask2` | 提示位与标志位 | 低 11 位是列数（`HEAP_NATTS_MASK`） |

对应的位定义（同文件）：

```c
#define HEAP_COMBOCID			0x0020	/* t_cid is a combo CID */
#define HEAP_XMAX_LOCK_ONLY		0x0080	/* xmax, if valid, is only a locker */
#define HEAP_XMIN_COMMITTED		0x0100	/* t_xmin committed */
#define HEAP_XMIN_INVALID		0x0200	/* t_xmin invalid/aborted */
#define HEAP_XMIN_FROZEN		(HEAP_XMIN_COMMITTED|HEAP_XMIN_INVALID)
#define HEAP_XMAX_COMMITTED		0x0400	/* t_xmax committed */
#define HEAP_XMAX_INVALID		0x0800	/* t_xmax invalid/aborted */
#define HEAP_XMAX_IS_MULTI		0x1000	/* t_xmax is a MultiXactId */
#define HEAP_UPDATED			0x2000	/* this is UPDATEd version of row */
```

### What Two UPDATEs Leave on the Page

表 `mv(id int primary key, v text)` 插 3 行，然后在同一事务里对 `id=2` 连做两次 UPDATE，再用 `pageinspect` 直接读页：

```sql
SELECT lp, t_xmin, t_xmax, t_field3, t_ctid, t_infomask, t_infomask2
FROM heap_page_items(get_raw_page('mv', 0)) WHERE t_xmin <> 0 ORDER BY lp;
```

| lp | `t_xmin` | `t_xmax` | `t_field3` | `t_ctid` | `t_infomask` | `t_infomask2` |
| ---: | ---: | ---: | ---: | :--- | ---: | ---: |
| 1 | 755 | 0 | 0 | (0,1) | 2306 | 2 |
| 2 | 755 | 756 | 0 | **(0,4)** | 258 | 16386 |
| 3 | 755 | 0 | 0 | (0,3) | 2306 | 2 |
| 4 | 756 | 756 | 0 | **(0,5)** | 8226 | 49154 |
| 5 | 756 | 0 | 1 | (0,5) | 10242 | 32770 |

逐行读：

- **lp1 / lp3**：`t_xmax=0`，`t_infomask=0x902` = `HEAP_XMAX_INVALID` + `HEAP_XMIN_COMMITTED` + `HEAP_HASVARWIDTH`，干净版本。
- **lp2**：`t_xmax=756` 且 `t_ctid=(0,4)`——被更新，指针指向新版本；`t_infomask2=0x4002` 的高位是 `HEAP_HOT_UPDATED`。
- **lp4**：`t_xmin = t_xmax = 756`（同一事务里又被改了一次），`t_infomask=0x2022` 带 `HEAP_UPDATED` + **`HEAP_COMBOCID`**——`t_field3` 已经不是命令号，而是 combo 索引。
- **lp5**：最终版本，`t_infomask2=0x8002` 带 `HEAP_ONLY_TUPLE`（只在 HOT 链里可见，索引不指向它），`t_field3=1` 是 `cmin=1`——本事务第 2 条命令插入。

还有一个细节值得记：lp2 的 `t_infomask` 只有 `HEAP_XMIN_COMMITTED`（0x0100），**没有** `HEAP_XMAX_COMMITTED`（0x0400），尽管 756 已经提交。提示位是"第一个需要判定的读者"顺手设置的，没人读过就是没设置——它永远是缓存，不是真相。

### Four Meanings of xmax

同一个字段被复用来表达四种语义，靠 `t_infomask` 区分：

| 语义 | 标志 | 实测 |
| :--- | :--- | :--- |
| 删除 | 无特殊位 | `DELETE` 后 `t_xmax` = 删除者 xid |
| 更新 | `HEAP_UPDATED` | 见上表 lp2/lp4 |
| 行锁 | `HEAP_XMAX_LOCK_ONLY` | `SELECT ... FOR UPDATE` |
| 多事务 | `HEAP_XMAX_IS_MULTI`，此时 `t_xmax` 是 MultiXactId | 两个会话 `FOR SHARE` |

多事务这一格值得单独看一眼。两个会话同时对 `id=1` 加共享锁时：

```sql
-- 另一个会话里，两者都还开着
SELECT lp, t_xmax, (t_infomask & 4096) <> 0 AS is_multi
FROM heap_page_items(get_raw_page('mv',0)) WHERE lp = 1;
--  lp | t_xmax | is_multi
--   1 |      1 | t

SELECT m.* FROM (SELECT t_xmax::text::xid AS mx FROM heap_page_items(get_raw_page('mv',0)) WHERE lp = 1) s,
     LATERAL pg_get_multixact_members(s.mx) m;
--  xid | mode
--  768 | sh
--  769 | sh
```

`t_xmax = 1` 不是"事务 1 删了它"，而是**多事务 ID 1**；展开后是两条 `sh`（共享锁）成员。这说明"读 `t_xmax` 就当成删除者"是错的——必须先看 `HEAP_XMAX_IS_MULTI` 与 `HEAP_XMAX_LOCK_ONLY`。

## SnapshotData

快照就是"我认同哪个时间点"。真实结构（`src/include/utils/snapshot.h`，去掉 bookkeeping 后）：

```c
	TransactionId xmin;			/* all XID < xmin are visible to me */
	TransactionId xmax;			/* all XID >= xmax are invisible to me */

	TransactionId *xip;
	uint32		xcnt;			/* # of xact ids in xip[] */

	TransactionId *subxip;
	int32		subxcnt;		/* # of xact ids in subxip[] */
	bool		suboverflowed;	/* has the subxip array overflowed? */

	bool		takenDuringRecovery;	/* recovery-shaped snapshot? */
	bool		copied;			/* false if it's a static snapshot */

	CommandId	curcid;			/* in my xact, CID < curcid are visible */
```

四个字段决定全部判定：

| 字段 | 语义 | 边界 |
| :--- | :--- | :--- |
| `xmin` | 比它小的 xid 一律可见 | **严格小于**才可见（等于不可见） |
| `xmax` | 大于等于它的一律不可见 | 快照创建时的"下一个 xid" |
| `xip` / `xcnt` | 介于两者之间、仍在进行的事务 | 命中即不可见 |
| `curcid` | 本事务内的命令号上限 | `cmin >= curcid` 的本事务行不可见 |

`pg_current_snapshot()` 把前三个字段打成 `xmin:xmax:xip` 文本（`pg_snapshot` 类型），空 `xip` 时形如 `756:756:`：

```sql
SELECT pg_current_snapshot();                    -- 756:756:
SELECT pg_snapshot_xmin('770:770:'::pg_snapshot); -- 770
SELECT pg_snapshot_xip('770:773:770,772'::pg_snapshot); -- 770, 772
```

### Checking the Boundaries with pg_visible_in_snapshot

```sql
SELECT x, pg_visible_in_snapshot(x::text::xid8, '770:770:'::pg_snapshot) AS visible
FROM (VALUES (769),(770),(771)) v(x);
--  769 | t
--  770 | f
--  771 | f
```

三个点把规则钉死了：**769 < xmin ⇒ 可见；770 = xmin ⇒ 不可见；771 ≥ xmax ⇒ 不可见**。再看 `xip` 的作用：

```sql
SELECT pg_visible_in_snapshot('772'::xid8, '770:773:770,772'::pg_snapshot);  -- f
```

772 落在 `[xmin, xmax)` 区间内、但在 `xip` 列表里（说明它当时还在跑），所以不可见。这就是"快照不是时间点，而是时间点 + 一张进行中事务的黑名单"。

### xip Is a Blacklist, and xmin May Equal xmax

`xip` 只装 **`xmin <= xid < xmax`** 的进行中事务，比 `xmax` 新的事务根本不用列进来——它们已经被"`>= xmax` 一律不可见"这条规则覆盖了。反过来推：如果最老的进行中事务恰好就是"下一个要分配的 xid"，那么 `xmin == xmax`，`xip` 必然为空。

实测（一个并发事务持有 xid 776，另开会话取快照）：

```sql
SELECT pg_current_snapshot()::text;   -- 776:776:
```

`776:776:` 不是坏数据：`xmin=776` 说明"比 776 旧的一律可见"，`xmax=776` 说明"776 及以后一律不可见"，夹在中间的事务一个都没有。所以判断快照不能只看 `xmin == xmax` 就以为空库。

判定函数 `XidInMVCCSnapshot` 的顺序也是照这个结构设计的：

```c
	/* Any xid < xmin is not in-progress */
	if (TransactionIdPrecedes(xid, snapshot->xmin))
		return false;
	/* Any xid >= xmax is in-progress */
	if (TransactionIdFollowsOrEquals(xid, snapshot->xmax))
		return true;
```

先用两次范围比较淘汰绝大多数 xid，只剩 `[xmin, xmax)` 这一段才需要查数组，而且查法是 `pg_lfind32`——向量化的线性扫描，不是二分查找：

```c
		if (!snapshot->suboverflowed)
		{
			/* we have full data, so search subxip */
			if (pg_lfind32(xid, snapshot->subxip, snapshot->subxcnt))
				return true;

			/* not there, fall through to search xip[] */
		}
		else
		{
			/*
			 * Snapshot overflowed, so convert xid to top-level.  This is safe
			 * because we eliminated too-old XIDs above.
			 */
			xid = SubTransGetTopmostTransaction(xid);
```

两个实现细节值得记：

- **为什么线性扫**：`xip` 是有序的但规模通常很小（几十个），SIMD 一次比 4~8 个，比走分支预测不友好的二分更快。
- **子事务溢出**：每个进行中的顶层事务还要把它的子事务 xid 塞进 `subxip`。塞不下时（`suboverflowed = true`）就退化成"把 xid 上溯到顶层事务"（`SubTransGetTopmostTransaction`，读 `pg_subtrans`），再只查 `xip`。代价是每次判定多一次 SLRU 读——这正是"子事务极多"会拖慢整个库可见性判定的原因。

<div style="text-align: center;">

![版本链与快照](./img/mvcc-version-chain.svg)

</div>

<p style="text-align: center;">图 1. 版本链与快照：UPDATE 只给旧行填上 t_xmax 再追写新行，两个版本靠 t_xmin、t_xmax 的提交状态与快照区间判可见，旧行要等再没有快照能看见它才允许 VACUUM 回收。</p>

## Visibility: The Full Decision Path

判定入口全部在 `src/backend/access/heap/heapam_visibility.c`（历史上在 `tqual.c`），按调用场景分九支：

| 函数 | 用在哪 |
| :--- | :--- |
| `HeapTupleSatisfiesMVCC` | 普通查询（RC / RR 都走它，差别只在快照何时取） |
| `HeapTupleSatisfiesUpdate` | `UPDATE`/`DELETE` 找目标元组时 |
| `HeapTupleSatisfiesDirty` | 唯一性检查等待并发事务时（会看未提交数据） |
| `HeapTupleSatisfiesSelf` | 建系统缓存/catalog 扫描 |
| `HeapTupleSatisfiesAny` | 只要"存在"就返回可见 |
| `HeapTupleSatisfiesToast` | TOAST 表内部 |
| `HeapTupleSatisfiesVacuum` | VACUUM 判死（用 `OldestXmin`，不用快照） |
| `HeapTupleSatisfiesNonVacuumable` | 索引清理时判"是否已可回收" |
| `HeapTupleSatisfiesHistoricMVCC` | 逻辑解码重放历史快照 |

`HeapTupleSatisfiesMVCC` 的 xmin 分支是理解整件事的最好入口：

```c
		else if (TransactionIdIsCurrentTransactionId(HeapTupleHeaderGetRawXmin(tuple)))
		{
			if (HeapTupleHeaderGetCmin(tuple) >= snapshot->curcid)
				return false;	/* inserted after scan started */

			if (tuple->t_infomask & HEAP_XMAX_INVALID)	/* xid invalid */
				return true;
```

两行代码包含了两个层次：

1. **事务级**：`t_xmin` 是不是我自己、是不是在快照里、是否已提交——决定"这一版对我是否存在"。
2. **命令级**：即使是我自己插入的，若 `cmin >= curcid`（在本条命令开始之后才插入）也**不可见**。这就是"同一条 SQL 看不到自己中途插入的行"的机制来源。

完整的判定顺序可以压成一张表：

| 顺序 | 检查 | 结论 |
| :--- | :--- | :--- |
| 1 | `HEAP_XMIN_INVALID` | 插入者回滚 → 不可见 |
| 2 | `HEAP_XMIN_COMMITTED` 且 `t_xmin < xmin` | 直接可见（提示位命中，不查 CLOG） |
| 3 | `t_xmin` 属于当前事务 | 比 `cmin` 与 `curcid` → 可能可见 |
| 4 | `XidInMVCCSnapshot(t_xmin)` | 在 xip 里 → 不可见 |
| 5 | `TransactionIdDidCommit(t_xmin)` | 未提交/回滚 → 不可见 |
| 6 | 同上流程看 `t_xmax`（含 MULTI / LOCK_ONLY 分支） | 已提交删除 → 不可见 |
| 7 | `cmax` 与 `curcid` 比较 | 本事务内"命令之后才删" → 仍可见 |

### The xmax Branch

`xmin` 分支决定"这一版存不存在"，`xmax` 分支决定"它是否已经被后来的版本取代"。后者分支更多，因为 `xmax` 要同时表达删除、更新、行锁和多事务：

```c
	if (tuple->t_infomask & HEAP_XMAX_IS_MULTI)
	{
		TransactionId xmax;

		/* already checked above */
		Assert(!HEAP_XMAX_IS_LOCKED_ONLY(tuple->t_infomask));

		xmax = HeapTupleGetUpdateXid(tuple);

		/* not LOCKED_ONLY, so it has to have an xmax */
		Assert(TransactionIdIsValid(xmax));

		if (TransactionIdIsCurrentTransactionId(xmax))
		{
			if (HeapTupleHeaderGetCmax(tuple) >= snapshot->curcid)
				return true;	/* deleted after scan started */
			else
				return false;	/* deleted before scan started */
		}
		if (XidInMVCCSnapshot(xmax, snapshot))
			return true;
		if (TransactionIdDidCommit(xmax))
			return false;		/* updating transaction committed */
		/* it must have aborted or crashed */
		return true;
	}
```

四种结局对应四种物理情形：

| 判定 | 返回 | 含义 |
| :--- | :--- | :--- |
| 本事务删的，`cmax >= curcid` | `true`（可见） | 本事务里"更晚的命令"才删，当前语句仍该看见 |
| `xmax` 在快照的 `xip` 里 | `true`（可见） | 删除者当时还没提交，对我而言等于没删 |
| `xmax` 已提交 | `false`（不可见） | 正常的新版本取代旧版本 |
| `xmax` 回滚/崩溃 | `true`（可见） | 删除失败，旧版本仍然有效 |

`HEAP_XMAX_IS_LOCK_ONLY` 的分支在这一段之前就已经 `return true` 走掉了——行锁不改变版本可见性，这正是"`SELECT ... FOR UPDATE` 不会让别的事务看不到这行"的原因。

### Dispatch Costs One Switch

调用点上没有函数指针表，只有一次 `switch (snapshot->snapshot_type)`：

```c
bool
HeapTupleSatisfiesVisibility(HeapTuple htup, Snapshot snapshot, Buffer buffer)
{
	switch (snapshot->snapshot_type)
	{
		case SNAPSHOT_MVCC:
			return HeapTupleSatisfiesMVCC(htup, snapshot, buffer);
		case SNAPSHOT_SELF:
			return HeapTupleSatisfiesSelf(htup, snapshot, buffer);
		case SNAPSHOT_ANY:
			return HeapTupleSatisfiesAny(htup, snapshot, buffer);
		case SNAPSHOT_TOAST:
			return HeapTupleSatisfiesToast(htup, snapshot, buffer);
		case SNAPSHOT_DIRTY:
			return HeapTupleSatisfiesDirty(htup, snapshot, buffer);
		case SNAPSHOT_HISTORIC_MVCC:
			return HeapTupleSatisfiesHistoricMVCC(htup, snapshot, buffer);
		case SNAPSHOT_NON_VACUUMABLE:
			return HeapTupleSatisfiesNonVacuumable(htup, snapshot, buffer);
	}

	return false;				/* keep compiler quiet */
}
```

代价不在这次 switch，而在**它被调用多少次**：全表扫描时每个 tuple 一次。所以大表上的 `SELECT *` 即使"只读内存"，CPU 也是在逐行跑上面那张七步表。

> [!NOTE]
>
> 这套判定是**执行期逐行**做的：顺序扫描每取一个 tuple、索引扫描每取出一个 TID 后再回表，都要过一次 `HeapTupleSatisfiesVisibility`。所以"可见性"不是规划期的谓词，索引条件的过滤率与最终行数之间永远隔着这一层——链路见 [Query](/docs/CS/DB/PostgreSQL/Query.md)。

### Hint Bits Are Cache, and They Cost WAL

第 2 步能跳过 CLOG，全靠 `HEAP_XMIN_COMMITTED` 这类 hint bit。设置它只有一个入口：

```c
static inline void
SetHintBits(HeapTupleHeader tuple, Buffer buffer,
			uint16 infomask, TransactionId xid)
{
	if (TransactionIdIsValid(xid))
	{
		/* NB: xid must be known committed here! */
		XLogRecPtr	commitLSN = TransactionIdGetCommitLSN(xid);

		if (BufferIsPermanent(buffer) && XLogNeedsFlush(commitLSN) &&
			BufferGetLSNAtomic(buffer) < commitLSN)
		{
			/* not flushed and no LSN interlock, so don't set hint */
			return;
		}
	}

	tuple->t_infomask |= infomask;
	MarkBufferDirtyHint(buffer, true);
}
```

这里有一道容易忽略的闸门：如果提交记录还没 fsync 到盘（`XLogNeedsFlush(commitLSN)`），而页面的 LSN 又没越过那条提交记录（`BufferGetLSNAtomic(buffer) < commitLSN`），**提示位就不设**。理由是崩溃后 WAL 重放要到那条 commit 才能确认提交，此时页上的"已提交"位可能与重放结果矛盾。所以"事务已提交，但行上没有 `HEAP_XMIN_COMMITTED`"是正常现象，不是 bug。

代价是：设置提示位本身是一次页修改，**要写 WAL**（`XLOG FPI_FOR_HINT` 记录），而且在 checkpoint 之后第一次改这页时要连整页镜像一起写（单条记录 8213 字节）。这就是"纯只读查询也能产生 WAL"的机制来源，实测见 [WAL](/docs/CS/DB/PostgreSQL/WAL.md)。

## Index-Only Scan Needs the Visibility Map

可见性判定的成本还有一个绕开的办法：如果整页都"对所有事务可见"，索引扫描就不必回表。这一层状态不在 tuple 上，而在**页级**——`PD_ALL_VISIBLE` 位（同时反映在 VM fork `_vm` 里），由 VACUUM 设置、由任何一次页修改清除。

```sql
CREATE EXTENSION pg_visibility;
SELECT count(*) FILTER (WHERE all_visible) AS all_visible_pages, count(*) AS total_pages
FROM pg_visibility_map('vm1');

EXPLAIN (ANALYZE, COSTS OFF) SELECT count(*) FROM vm1 WHERE id <= 50000;
```

实测（10 万行表，VACUUM 之后）：1429 / 1429 页 all-visible，执行计划里 `Heap Fetches: 0`。接着只更新一行：

| 步骤 | all-visible 页 | `Heap Fetches` |
| :--- | ---: | ---: |
| `VACUUM vm1` 之后 | 1429 / 1429 | **0** |
| `UPDATE vm1 SET pad='z' WHERE id=1` 之后 | 1428 / 1429 | **70** |

`UPDATE` 只碰了一页，却让该页失去 all-visible 位；再跑同一条 `Index Only Scan` 就必须回表确认那 70 行的可见性。这就是 index-only scan 的性能取决于 **VACUUM 新鲜度**的机制来源：`Heap Fetches` 是这项成本的直接读数，而不是估算。

> [!TIP]
>
> 只读报表库上，`VACUUM` 不只是为了回收空间，也是为了让 index-only scan 真正"只扫描索引"。`pg_visibility_map()` 的 all-visible 占比可以直接当"索引覆盖是否还有效"的监控指标。

## cmin/cmax and Combo CID

一个事务里可以有多条命令，每条命令拿一个递增的 `CommandId`。插入时 `t_cid` 存 `cmin`，删除时同一位要存 `cmax`——**同一个 32 位槽**。当一条元组的插入者和删除者是**同一个事务**时（本事务内更新自己刚插的行），两个值就打架了。

解法是 combo CID：把 `(cmin, cmax)` 这对值存进后端私有的 combo 数组，元组里只存数组下标，并置 `HEAP_COMBOCID`（0x0020）。上文表格里的 lp4 就是这种情况：

| 版本 | `t_xmin` | `t_xmax` | `t_field3` | `t_infomask` | 解读 |
| :--- | ---: | ---: | ---: | ---: | :--- |
| lp2 | 755 | 756 | 0 | 0x102 | 原始版本，`cmax=0` |
| lp4 | 756 | 756 | 0 | **0x2022** | 同事务内二次更新，`t_field3` 变成 combo 索引 |
| lp5 | 756 | 0 | **1** | 0x2802 | 最终版本，`cmin=1`（第 2 条命令） |

换个角度说：`t_field3` 平时是命令号，一旦 `t_xmin` 与 `t_xmax` 同属一个事务，它就变成"组合表下标"。这也解释了为什么 `CommandId` 之外还需要一套 combo 机制——一个槽存不下两个值。

## Where Snapshots Come From

| 入口 | 何时用 | 生命周期 |
| :--- | :--- | :--- |
| `GetTransactionSnapshot()` | 事务里第一次需要快照（RR 全事务复用，RC 每语句更新） | 事务结束 |
| `GetLatestSnapshot()` | RC 的后续语句、游标推进 | 语句结束 |
| `GetCatalogSnapshot()` | 读系统表 | 缓存，失效即弃 |
| `InitDirtySnapshot()` / `HistoricSnapshot` | 唯一性检查 / 逻辑解码 | 调用点局部 |

所有普通快照最终都来自 `GetSnapshotData()`。它读的是 `ProcGlobal->xids` 这个与 `PGPROC` 分离的连续数组（改善缓存局部性），并且**只拿 `ProcArrayLock` 的共享锁**：

```c
	/*
	 * It is sufficient to get shared lock on ProcArrayLock, even if we are
	 * going to set MyProc->xmin.
	 */
	LWLockAcquire(ProcArrayLock, LW_SHARED);

	if (GetSnapshotDataReuse(snapshot))
	{
		LWLockRelease(ProcArrayLock);
		return snapshot;
	}
```

两个现代优化值得知道：

- **快照复用**：`SnapshotData` 里有 `snapXactCompletionCount`，若自上次取快照以来没有任何事务完成，这份快照可以原样复用（`GetSnapshotDataReuse`），连 xip 数组都不用重建。
- **锁粒度**：事务注册/注销（`ProcArrayAdd`/`ProcArrayRemove`）、VACUUM 计算 `OldestXmin` 要独占锁；普通取快照只要共享锁，所以"取快照"与"提交"会互相排队，但与其它取快照不排。

### Read-Only Transactions Take No XID but Take a Snapshot

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT pg_current_xact_id_if_assigned();   -- NULL（还没分配）
SELECT count(*) FROM mv;
SELECT pg_current_xact_id_if_assigned();   -- 仍是 NULL
COMMIT;
```

只读事务不写任何东西就不分配 xid，因此不会进 `xip` 列表——但它仍然要取快照，仍然出现在 `ProcArray` 里（只是没有 xid）。而只要它有快照，它的 `xmin` 就会参与 `OldestXmin` 的计算，从而**钉住 VACUUM 的回收边界**（这正是 [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md) 里那条实测的机制）。

## XID Wraparound and Visibility

可见性判定完全建立在"xid 是一个可比较的 32 位环"这个前提上。环转过 2^31 之后，老 xid 在数值上会"变大"，判定就会把旧行当成未来事务插入的版本。

防线只有一条：把足够老的 `t_xmin` 冻结成"永远已提交"。冻结的具体机制（置 infomask 位 + 页级 all-frozen、`FreezeLimit` 的两道闸门）见 [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)，这里只留两条与可见性直接相关的结论：

- `HEAP_XMIN_FROZEN` 就是 `HEAP_XMIN_COMMITTED | HEAP_XMIN_INVALID` 两个位同时置上；判定代码第一句是 `if (!HeapTupleHeaderXminCommitted(tuple))`，frozen 的元组因 `COMMITTED` 位已置而直接跳过后续所有 CLOG 查询，不会因为同时置了 `INVALID` 而误判。
- 回绕是**静默**的：没有报错，只有数据消失。所以 `age(relfrozenxid)` 必须进监控。（`old_snapshot_threshold` 这个老参数在 18.6 上已经不存在，`SHOW` 直接报 `unrecognized configuration parameter`。）

## Counterintuitive Points

- `t_xmax` 非零不代表被删除：可能只是一把行锁，也可能是一个多事务 ID（实测 `t_xmax=1` 展开成两条 `sh`）。
- 同一个字段 `t_cid` 要同时表达 `cmin` 与 `cmax`；同事务内更新自己插入的行时，它会被换成 combo 索引（`HEAP_COMBOCID`）。
- 快照的 `xmin` 是**严格小于**才可见：`x = xmin` 的那一行不可见（实测 770 落在边界上判 f）。
- 提示位是缓存不是真相，而且写它要写 WAL——纯 `SELECT` 也能产生 WAL。
- 事务提交了却没有 hint 位是正常的：提交记录还没 fsync 时 `SetHintBits` 会主动放弃。
- 快照的 `xmin` 可以等于 `xmax`（实测 `776:776:`），此时 `xip` 必然为空，不代表库是空的。
- index-only scan 的 `Heap Fetches` 取决于 VACUUM 新鲜度：改一行就让整页失去 all-visible，实测 0 → 70。
- 只读事务不占 xid，但仍然占快照、仍然钉住 VACUUM 的回收边界。
- 同一条 SQL 看不到"本事务里更晚命令"插入的行（`cmin >= curcid`），这不是隔离级别造成的，是命令级可见性。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)
- [Transaction](/docs/CS/DB/PostgreSQL/Transaction.md)
- [Storage](/docs/CS/DB/PostgreSQL/Storage.md)
- [WAL](/docs/CS/DB/PostgreSQL/WAL.md)
- [MySQL Mvcc](/docs/CS/DB/MySQL/Mvcc.md)

## References

1. [PostgreSQL 18 Docs: Concurrency Control (MVCC)](https://www.postgresql.org/docs/18/mvcc.html)
2. [PostgreSQL 18 Docs: Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html)
3. [PostgreSQL 18 Docs: System Information Functions (snapshot functions)](https://www.postgresql.org/docs/18/functions-info.html)
4. [PostgreSQL 18 Docs: pageinspect](https://www.postgresql.org/docs/18/pageinspect.html)
5. [PostgreSQL 18 Docs: pg_visibility](https://www.postgresql.org/docs/18/pgvisibility.html)
6. [源码: src/include/access/htup_details.h (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/include/access/htup_details.h)
7. [源码: src/include/utils/snapshot.h (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/include/utils/snapshot.h)
8. [源码: src/backend/access/heap/heapam_visibility.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/access/heap/heapam_visibility.c)
9. [源码: src/backend/storage/ipc/procarray.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/storage/ipc/procarray.c)
10. [源码: src/backend/utils/time/snapmgr.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/utils/time/snapmgr.c)
