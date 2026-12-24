## Introduction

PostgreSQL 的事务子系统要回答四个问题：**同一行为什么能被多个事务同时看见**（快照）、**同一条语句里改两次为什么还分得清先后**（命令号）、**子事务为什么也占一个 xid**（子事务）、**串行化为什么不用两阶段锁而用"事后判环"**（SSI）。

原先把 `SERIALIZABLE` 写成"基于 SSI"四个字，等于没说——线上的 `40001` 到底谁被判死、为什么报在 `COMMIT` 上、`pg_locks` 里那些 `SIReadLock` 是什么，都得从这里推。本篇按"快照 → 命令号 → 子事务 → SSI → 提交路径 → CLOG"的顺序展开，前四节是原理，后两节是落盘。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（实测镜像 `postgres:18`，18.6） |
| 实测环境 | Docker 单容器，单表 `t(id primary key, value int)`，默认隔离级别 Read Committed |
| 核实日期 | 2026-12-22 |

## Isolation Levels in Practice

| 隔离级别 | PG 的实现 | 你实际会看到 |
| :--- | :--- | :--- |
| Read Uncommitted | 不支持，内部按 Read Committed 处理 | 永远不会读到未提交数据 |
| Read Committed | **语句级**快照，每条语句重新取 | 同一事务里两次 `SELECT` 可能看到不同值 |
| Repeatable Read | **事务级**快照，首次取快照后固定 | 两次读到同一个值；若期间别人改了同一行，自己再改会 `40001` |
| Serializable | 事务级快照 + **SSI 谓词锁** | 不阻塞读，只在提交/写入时判定危险结构并中止一方 |

实测 Read Committed：事务内先读 `10`，另一个事务改成 `999` 并提交，同一事务再读：

```text
 rc first read |    10
 rc second read |   999
```

实测 Repeatable Read，同样动作：

```text
 rr first read  |    10
 rr second read |    10
ERROR:  could not serialize access due to concurrent update
```

注意第二行：**Repeatable Read 不阻塞、也不刷新快照，而是让后续写入直接失败**。这条报错没有 `DETAIL`/`HINT`，和 SSI 的报错长得不一样，很容易被混淆成同一类问题。

## What a Snapshot Really Is

快照不是"一份数据副本"，而是**一组可见性规则**。`SnapshotData`（`src/include/utils/snapshot.h`）：

```c
typedef struct SnapshotData
{
	SnapshotType snapshot_type; /* type of snapshot */

	/*
	 * An MVCC snapshot can never see the effects of XIDs >= xmax. It can see
	 * the effects of all older XIDs except those listed in the snapshot. xmin
	 * is stored as an optimization to avoid needing to search the XID arrays
	 * for most tuples.
	 */
	TransactionId xmin;			/* all XID < xmin are visible to me */
	TransactionId xmax;			/* all XID >= xmax are invisible to me */

	/*
	 * For normal MVCC snapshot this contains the all xact IDs that are in
	 * progress, unless the snapshot was taken during recovery in which case
	 * it's empty.
	 */
	TransactionId *xip;
	uint32		xcnt;			/* # of xact ids in xip[] */
```

判定一个 tuple 是否可见，只需三步：`xmin` 之前的已提交事务可见、`xmax` 之后的事务不可见、中间那段查 `xip` 数组。这不是"读的时候加锁"，而是**用一个 xid 区间 + 在途列表描述"世界的哪一部分属于我"**。

由此派生出三个运维事实：

- **长事务不持锁也能挡住 vacuum**：`xmin` 卡住不动，所有比它新的死元组都不能回收。`pg_stat_activity.backend_xmin` 就是这条边界。
- **快照越旧，可见性判断越慢**：`xip` 数组越长，比较越久；极端情况（几千个并发事务）下 `GetSnapshotData` 自身成为瓶颈。
- **`REPEATABLE READ` 的快照只在第一条非事务控制语句时取**，不是 `BEGIN` 时取。所以 `BEGIN` 之后先 `pg_sleep` 再查，看到的仍是睡醒时的世界。

<div style="text-align: center;">

![txn-snapshot-window](./img/txn-snapshot-window.svg)

</div>

<p style="text-align: center;">图 1. txn-snapshot-window：快照的三段区间。xmin 左边全部可见、xmax 右边全部不可见、中间逐个查 xip 名单；实心点已提交、空心点在途。下方三张卡对应三个运维事实：长事务挡 vacuum、名单越长判定越慢、RR 的快照在首条语句而非 BEGIN 时取。</p>

## Command IDs: cmin and cmax

同一个事务里"插入一行、再改这一行"很常见，可见性必须能分清**哪个命令产生、哪个命令作废**。这就是 `cmin`/`cmax`。

先看一个真实的 tuple header（表 `c(id int)` 单行，同一事务内 `INSERT` 后 `UPDATE`）：

```text
 lp | t_xmin | t_xmax | t_ctid | t_infomask | t_infomask2
----+--------+--------+--------+------------+-------------
  1 |    762 |    762 | (0,2)  |         32 |       16385
  2 |    762 |      0 | (0,2)  |      10240 |       32769
```

`lp=1` 是旧版本：`xmin = xmax = 762`（同一个事务既插入又更新），`t_infomask = 32 = 0x0020`，正是 **`HEAP_COMBOCID`**。`lp=2` 是新版本：`t_infomask = 10240 = 0x0800 | 0x2000`，即 `HEAP_XMAX_INVALID | HEAP_UPDATED`。

原因是 tuple header 里**只有一个 32 位命令号槽位**（`src/include/access/htup_details.h`）：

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

注释里的 "or both" 就是关键：没有删除者时，`cmin` 与 `cmax` 读的是**同一个字**，所以 `SELECT cmin, cmax FROM c` 会返回两个相同的数字——这不是 bug，而是共用槽位的直接后果：

```text
 after insert            | cmin=0 | cmax=0
 after 1st update (new)  | cmin=1 | cmax=1
 after 2nd update (new)  | cmin=2 | cmax=2
```

当"既要记住插入命令号、又要记住删除命令号"时，必须引入 combo CID。`src/backend/utils/time/combocid.c` 开头把来龙去脉写得很清楚：

```c
 * Before version 8.3, HeapTupleHeaderData had separate fields for cmin
 * and cmax.  To reduce the header size, cmin and cmax are now overlaid
 * in the same field in the header.  That usually works because you rarely
 * insert and delete a tuple in the same transaction, and we don't need
 * either field to remain valid after the originating transaction exits.
 * To make it work when the inserting transaction does delete the tuple,
 * we create a "combo" command ID and store that in the tuple header
 * instead of cmin and cmax. The combo command ID can be mapped to the
 * real cmin and cmax using a backend-private array, which is managed by
 * this module.
```

写路径都在 `htup_details.h` 的内联函数里：

```c
/* SetCmin is reasonably simple since we never need a combo CID */
static inline void
HeapTupleHeaderSetCmin(HeapTupleHeaderData *tup, CommandId cid)
{
	Assert(!(tup->t_infomask & HEAP_MOVED));
	tup->t_choice.t_heap.t_field3.t_cid = cid;
	tup->t_infomask &= ~HEAP_COMBOCID;
}

/* SetCmax must be used after HeapTupleHeaderAdjustCmax; see combocid.c */
static inline void
HeapTupleHeaderSetCmax(HeapTupleHeaderData *tup, CommandId cid, bool iscombo)
{
	tup->t_choice.t_heap.t_field3.t_cid = cid;
	if (iscombo)
		tup->t_infomask |= HEAP_COMBOCID;
	else
		tup->t_infomask &= ~HEAP_COMBOCID;
}
```

三条实务结论：

- **`cmin`/`cmax` 只在"源事务还活着"时有意义**。跨事务读到的 `cmin` 没有业务含义，别拿它排序。
- **combo CID 表放在 `TopTransactionContext`，事务结束即销毁**，因此它不会漂移成持久状态；但也意味着一个事务里反复"插入又删除"会持续消耗 backend 内存。
- **32 位 combo CID 的上限是 2^32 种 (cmin,cmax) 组合**，作者按最坏情况算过约 9 万个命令才会耗尽，实际会先撞 OOM。

<div style="text-align: center;">

![txn-combocid-slot](./img/txn-combocid-slot.svg)

</div>

<p style="text-align: center;">图 2. txn-combocid-slot：一个槽位两种用法。只有插入者时 cmin 与 cmax 读同一个字（0/0、1/1）；同一事务既插入又删除时改存一个 combo CID 并置 HEAP_COMBOCID 位，真值放在 backend 私有数组里反查。右侧是实测的两个 tuple header 与 32 / 10240 的位含义。</p>

## Subtransactions

`SAVEPOINT` 不是"打个标记"，它**真的分配一个新 xid**。实测：

```text
 top_xid      = 775          -- BEGIN 后 pg_current_xact_id()
 top_xid_still= 775          -- SAVEPOINT 之后仍然是 775
 id | tag              | xmin
----+------------------+------
  1 | before savepoint |  775
  2 | after savepoint  |  776     ← 子事务的 xid 写进了 tuple header
```

也就是说：**数据页里存的是子事务 xid，不是顶层 xid**。可见性判定碰到一个陌生 xid 时，要能回答"这个 xid 属于哪个顶层事务、那个顶层事务提交了吗"，这就是 `pg_subtrans`（子事务 → 父事务映射，SLRU）存在的原因。

子事务的三条代价链：

1. **每个子事务占一个 xid**，消耗 xid 空间；一个长事务里循环 `EXCEPTION` 处理错误会把 xid 打满。
2. **每个 backend 的 `PGPROC` 里只缓存 64 个子 xid**，超出后走 `pg_subtrans` 慢路径，可见性判断变慢——这是"嵌套层级深、子事务多"的真实代价。
3. **子事务提交状态要额外记一位** `SUB_COMMITTED`（见 CLOG 一节），提交顶层事务时 `TransactionIdSetTreeStatus` 逐个刷子事务状态。

> [!WARNING]
>
> JDBC 的 `autosave` 会在每条语句前后插 `SAVEPOINT`/`RELEASE`，等于把每条语句都变成子事务，密集写入时 xid 消耗与 `pg_subtrans` 落盘都会上升。要么关掉 `autosave`，要么配置 `cleanup_savepoints` 让它成批清理。

## Serializable: SSI

PG 的 `SERIALIZABLE` 不是两阶段锁，而是**SSI（Serializable Snapshot Isolation）**：读永不阻塞、写永不阻塞，只在检测到"危险的依赖结构"时中止一方。这解释了为什么串行化事务在线上表现为"平时很快、偶尔 40001"。

### Predicate Locks

要保证可串行化，必须在**读**的时候记下"我读过什么范围"，否则无法判断后来者是否让我的读失效。这些记录就是谓词锁，在 `pg_locks` 里以 `mode = SIReadLock` 出现。实测两个串行化事务各读一次 `t`：

```text
 locktype | relation |    mode    | page | tuple | granted
----------+----------+------------+------+-------+---------
 relation | t        | SIReadLock |      |       | t
 page     | t_pkey   | SIReadLock |    1 |       | t
```

两点值得注意：

- 谓词锁**按需从粗到细**：全表扫描直接在 relation 上记一把，索引等值查询先记在**索引页**上（上面第二条），只有需要更精确时才落到 tuple 级。
- 粒度会被**自动提升**以免内存爆掉：`max_pred_locks_per_page`（默认 2）、`max_pred_locks_per_relation`（默认 -2，表示按 `max_pred_locks_per_transaction / 2` 折算）、`max_pred_locks_per_transaction`（默认 64）。超过阈值就把 tuple 锁合并成页锁、页锁合并成 relation 锁——**粒度变粗意味着更容易误判冲突、更多 40001**。

### Dangerous Structures

SSI 只在依赖图里出现下面这个结构时才可能出问题（`predicate.c` 注释原文）：

```text
		Tin ------> Tpivot ------> Tout
			  rw			 rw

Furthermore, Tout must commit first.
```

两个 `rw` 反依赖（读方 → 写方），且 `Tout` 先提交，就存在一个无法串行化的执行顺序。此时必须杀掉一个事务，选择原则写在 `PreCommit_CheckForSerializationFailure` 的注释里：

```c
 * If a dangerous structure is found, the pivot (the near conflict) is
 * marked for death, because rolling back another transaction might mean
 * that we fail without ever making progress.  This transaction is
 * committing writes, so letting it commit ensures progress.  If we
 * canceled the far conflict, it might immediately fail again on retry.
```

即：**杀 pivot，让正在提交的写事务过去**，因为杀它会导致"重试后再撞、永远不前进"。这也解释了为什么同一段代码在不同并发下报错的事务不固定。

### Two Abort Points

实测写偏斜（两个事务都读全表、各改一行，串行化级别）：

```text
-- 场景一：后写者在 UPDATE 语句上报错
ERROR:  could not serialize access due to read/write dependencies among transactions
DETAIL:  Reason code: Canceled on identification as a pivot, during write.
HINT:  The transaction might succeed if retried.

-- 场景二：后写者在 COMMIT 上报错
ERROR:  could not serialize access due to read/write dependencies among transactions
DETAIL:  Reason code: Canceled on identification as a pivot, during commit attempt.
HINT:  The transaction might succeed if retried.
```

差别在于"谁先提交"：如果先写者**已经提交**，后写者一写就会被判死（`during write`）；如果先写者还在途，后写者可以先把写做完，直到 `COMMIT` 时才被 `PreCommit_CheckForSerializationFailure` 拦住（`during commit attempt`）。

`Reason code` 是排查的唯一入口，常见取值对应源码里不同的 `errdetail_internal`：

| Reason code | 含义 | 谁死 |
| :--- | :--- | :--- |
| `... as a pivot, during write` | 自己写时发现已成 pivot（近端冲突 + 远端已提交） | 自己 |
| `... as a pivot, during commit attempt` | 提交时发现已被标记 `SXACT_FLAG_DOOMED` | 自己 |
| `... as a pivot, during conflict out checking` | 读时发现远端已提交的 pivot | 自己 |
| `... on conflict out to old pivot %u` | 冲突指向一个已提交的旧 pivot | 自己 |
| `... on conflict out to pivot %u, during read` | 自己是读者，写者已 prepare（2PC） | 自己（因为不能杀已 prepare 的） |

注意最后一条：**2PC 场景下被杀的是读者**，因为 `PREPARE TRANSACTION` 之后写者已经不能被中止，只能牺牲还在跑的那个。

### What SSI Does Not Do

- **不防锁等待**：串行化事务之间照样会因行锁互相等待，`40001` 和锁超时是两件不同的事，报错码也不同（`40001` vs `55P03`/`40P01`）。
- **不保证不出现幻读**——它保证的是"结果等价于某个串行顺序"，幻读在 SSI 里是被容许的（只是会在违反可串行化时中止）。
- **`READ ONLY DEFERRABLE`** 是个特例：它只挑"安全快照"（不存在任何并发写事务的快照），必要时等待，代价是延迟不可控，换来"一次也不会 40001"。

## Retrying 40001

`40001` 不是错误，是**并发控制正常工作**的产物。应用必须：

1. **整个事务重试**，不能只重试那条语句（快照已经脏了）。
2. **带随机抖动退避**（几毫秒到几十毫秒），否则两个事务会同步重试、再次撞死。
3. **限制重试次数**并上报指标，`40001` 突增通常意味着某个热点写与大量范围读发生了结构性冲突，加索引或改访问顺序比调参数有用。

区分三类"看起来一样"的错误：

| SQLSTATE | 含义 | 重试 |
| :--- | :--- | :--- |
| `40001` | 序列化失败（Repeatable Read 并发更新 / SSI 判环） | 整事务重试 |
| `40P01` | 死锁（锁等待成环） | 整事务重试，通常也会自己好 |
| `55P03` | `lock_timeout` / `NOWAIT` 导致的取锁失败 | 视业务决定是否重试 |

## Dual State Machine

PG 用两个独立状态机分别管理"语法块"与"底层事务状态"，两者的转换点不在同一处：

| 层 | 结构 | 取值 | 谁在推 |
| :--- | :--- | :--- | :--- |
| 上层 | `TBlockState`（`tcopprot.h`） | `TBLOCK_DEFAULT`/`TBLOCK_BEGIN`/`TBLOCK_INPROGRESS`/`TBLOCK_SUBBEGIN`/`TBLOCK_ABORT`/`TBLOCK_SUBABORT` 等 | SQL 语句流：`BEGIN`/`SAVEPOINT`/`ROLLBACK` |
| 底层 | `TransState`（`xact.h`） | `TRANS_DEFAULT`/`TRANS_START`/`TRANS_INPROGRESS`/`TRANS_COMMIT`/`TRANS_ABORT`/`TRANS_PREPARE` | 事务管理器：提交、回滚、2PC |

意义在于：`SAVEPOINT` 只影响上层栈（`TBLOCK_SUBBEGIN`），**不切换底层状态**；而一次 `COMMIT` 要把整棵子事务树一起结算。这种"上层嵌套、底层平坦"的模型，是 PG 用"新 xid + pg_subtrans"代替 undo log 的直接后果。

## TransactionStateData

```c
typedef struct TransactionStateData {
    FullTransactionId fullTransactionId;  // 64bit: XID(32) + epoch(32)
    SubTransactionId  subTransactionId;
    TransState        state;
    TBlockState       blockState;
    int               nestingLevel;       // 嵌套深度（顶层=1）
    TransactionId    *childXids;          // 已提交子事务 XID 数组
    struct TransactionStateData *parent;
    ...
} TransactionStateData;
```

`fullTransactionId` 是 64 位，而 tuple header 里只存 32 位——这就是 **wraparound 的根源**：xid 回卷后必须靠"冻结"把老 tuple 的 `xmin` 抹成特殊值，否则会被误判成"未来的事务"。

> [!NOTE]
>
> 事务"真正"开始不是 `BEGIN`，而是第一条 DML：`heap_update` 写入前调用 `GetCurrentTransactionId()` → `AssignTransactionId()` 才分配 xid。**纯只读事务全程不占 xid**，这是只读副本不消耗 xid 空间的原因。

## Commit Path

调用链：`exec_simple_query → finish_xact_command → CommitTransactionCommand → CommitTransaction`。状态从 `TRANS_INPROGRESS` 切到 `TRANS_COMMIT`，关键步骤：

1. `RecordTransactionCommit` → 写 WAL（`XactLogCommitRecord`）→ `XLogFlush` 刷盘
2. `TransactionIdSetTreeStatus` → 在 CLOG 里把顶层与所有子事务刷成 `COMMITTED`
3. `ProcArrayEndTransaction` → 从共享 `ProcArray` 摘掉自己，快照从此看不见它"在途"
4. `AtEOXact_*` 系列收尾 → 释放锁、关闭文件、丢临时表
5. `CleanupTransaction` → 重置状态机

注意顺序：**WAL 刷盘先于 CLOG**。崩溃时若 WAL 有提交记录而 CLOG 落后，恢复阶段会按 WAL 重放并补齐 CLOG；反过来则会丢一个已提交的事务。

## CLOG

CLOG（`src/backend/access/transam/clog.c`，文件在 `pg_xact/`）记录每个 xid 的最终状态，每 xid 占 **2 bit**：

| 值 | 含义 |
| :--- | :--- |
| 0x00 | `IN_PROGRESS` |
| 0x01 | `COMMITTED` |
| 0x02 | `ABORTED` |
| 0x03 | `SUB_COMMITTED` |

`SUB_COMMITTED` 只用于子事务：它表示"子事务自己的工作是提交的，但父事务还没定"，最终由父事务的结果决定整体可见性。

两个性能相关事实：CLOG 是 SLRU（32 个 buffer 页一组），读写都要页级 SLRU 锁；高并发短事务时这部分会成为可见性判断的热点，`pg_stat_slru` 里 `Name = 'Xact'` 那一行就是它。

## Two-Phase Commit

`twophase.c` 实现 `PREPARE TRANSACTION`：提交前把事务状态（含 xid、GID、锁、子事务列表）写进 `pg_twophase/`，崩溃后可从 WAL 恢复并继续 `COMMIT PREPARED`/`ROLLBACK PREPARED`。

| 特性 | 说明 |
| :--- | :--- |
| 锁 | prepare 后锁继续持有，直到 prepared 事务结束 |
| 可见性 | 别人看不到它的改动，但它已经占住 xid |
| SSI | 已 prepare 的串行化事务不能被中止，冲突时杀的是对方 |
| 风险 | prepared 事务会阻塞 vacuum 的 `xmin`，必须有监控与超时清理 |

它只解决"协调者崩溃后如何一致"，**不解决脑裂与超时**——那部分要靠外部事务管理器。

## Common Pitfalls

1. **把 `40001` 当 bug 报给 DBA**：Repeatable Read 的并发更新与 SSI 判环都是正常行为，应用必须整事务重试。
2. **以为 Repeatable Read 会阻塞**：它不阻塞，直接在写的时候失败；这也意味着"先读后写"的乐观流程必须自己处理重试。
3. **以为快照在 `BEGIN` 时建立**：Repeatable Read 的快照在第一条非事务控制语句时建立。
4. **用 `cmin` 排序**：跨事务没有意义，且可能与 `cmax` 共用同一个槽位。
5. **滥用 `EXCEPTION`**：PL/pgSQL 的 `EXCEPTION` 块就是一个子事务，循环里用会快速消耗 xid 与 `pg_subtrans`。
6. **长事务不管**：`idle in transaction` 卡住 `backend_xmin`，vacuum 无法回收，表会持续膨胀。
7. **串行化下把读范围做得过大**：`SELECT count(*)` 会把谓词锁提到 relation 级，等于和所有写事务建立潜在冲突。
8. **忘了 `max_pred_locks_per_transaction`**：谓词锁粒度提升后冲突率上升，表现为"改了参数以后 40001 变多"。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [MVCC](/docs/CS/DB/PostgreSQL/MVCC.md)
- [Lock](/docs/CS/DB/PostgreSQL/Lock.md)
- [WAL](/docs/CS/DB/PostgreSQL/WAL.md)
- [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)
- [MySQL Transaction](/docs/CS/DB/MySQL/Transaction.md)

## References

1. [PostgreSQL 官方文档: Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html)
2. [PostgreSQL 官方文档: Serializable Isolation Level](https://www.postgresql.org/docs/18/transaction-iso.html#XACT-SERIALIZABLE)
3. [源码: `src/backend/storage/lmgr/predicate.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/storage/lmgr/predicate.c)
4. [源码: `src/backend/utils/time/combocid.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/utils/time/combocid.c)
5. [源码: `src/include/access/htup_details.h`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/include/access/htup_details.h)
6. [源码: `src/include/utils/snapshot.h`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/include/utils/snapshot.h)
