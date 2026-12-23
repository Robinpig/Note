## Introduction

PostgreSQL 的锁之所以难，不是因为模式多，而是因为**同一个"锁"字涵盖了五种寿命完全不同的东西**：行锁的寿命等于事务、并且**记在数据页里而不是锁表里**；表锁记在共享内存的锁表里；LWLock 是内存结构的短临界区；spinlock 是几个字的自旋；advisory lock 完全由应用定义。混着理解就会产生"我 UPDATE 了一行，为什么 `pg_locks` 里看不到那条行锁"这种困惑。

本篇按"从粗到细"重排：八种表锁模式与冲突矩阵（附源码矩阵 + 逐格实测）、锁管理器内部结构（`LOCK`/`PROCLOCK`、哈希分区、Fast Path）、**行锁到底存在哪**（tuple header 的 `xmax` + 等 `transactionid`）、等待队列的公平性、死锁检测、诊断查询，最后是 `SKIP LOCKED` 这类实战用法。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（实测镜像 `postgres:18`，18.6） |
| 实测环境 | Docker 单容器，5 行表 + 主键索引，`deadlock_timeout = 1s`（默认）；锁表容量实验里临时把 `max_locks_per_transaction` 调到 10 并建 1,300 张空表 |
| 核实日期 | 2026-12-22 |

## Lock Layers

| 层 | 谁在用 | 存在哪 | 寿命 | `pg_locks` 里可见性 |
| :--- | :--- | :--- | :--- | :--- |
| 表级锁（8 种模式） | 所有 SQL | 共享内存主锁表 / Fast Path | 事务或语句 | 能（`locktype = 'relation'`） |
| 行级锁 | `UPDATE`/`DELETE`/`SELECT FOR ...` | **tuple header 的 `xmax`**；弱引用锁在锁表 | 事务 | 部分（`locktype = 'tuple'`，且只在需要排队时出现） |
| 页级锁 | 扩展代码（`heap_page_prune` 等） | 锁表 | 语句 | 能（`locktype = 'page'`） |
| LWLock | 内存结构（buffer、WAL、锁表分区） | 共享内存 | 极短 | 只能通过 `wait_event` 看到在等哪个 |
| Spinlock | 几个字的临界区 | 共享内存 | 微秒级 | 不可见（自旋不睡眠） |

这张表解释第一个常见疑问：`UPDATE` 一行之后，`pg_locks` 里通常**只有**一条 `relation` 上的 `RowExclusiveLock` 和一条自己的 `transactionid`，看不到"某一行被锁住了"——行锁的信息在数据页里，锁表里只有排队用的弱锁。

## Table Lock Modes

| 模式 | 缩写 | 谁拿它 | 阻断强度 |
| :--- | :--- | :--- | :--- |
| `ACCESS SHARE` | AS | `SELECT` | 只和 `ACCESS EXCLUSIVE` 冲突 |
| `ROW SHARE` | RS | `SELECT FOR UPDATE/SHARE` | 和 `EXCLUSIVE`、`ACCESS EXCLUSIVE` 冲突 |
| `ROW EXCLUSIVE` | RE | `INSERT`/`UPDATE`/`DELETE` | 和 `SHARE` 及以上冲突 |
| `SHARE UPDATE EXCLUSIVE` | SUE | `VACUUM`、`ANALYZE`、`CREATE INDEX CONCURRENTLY`、部分 `ALTER TABLE` | 与自身及以上冲突 |
| `SHARE` | S | `CREATE INDEX`（非并发）、`TRUNCATE`（同时还要 AE） | 和 `ROW EXCLUSIVE` 及以上冲突 |
| `SHARE ROW EXCLUSIVE` | SRE | `CREATE TRIGGER`、部分 `ALTER TABLE` | 除 AS/RS 外全冲突 |
| `EXCLUSIVE` | E | 少见（显式 `LOCK TABLE`） | 除 AS 外全冲突 |
| `ACCESS EXCLUSIVE` | AE | `ALTER TABLE`（多数形态）、`DROP`、`TRUNCATE`、`REINDEX`、`CLUSTER`、`VACUUM FULL` | 和所有模式冲突 |

实测语句与模式的对应（在事务里执行后查 `pg_locks`）：

```text
ALTER TABLE t ADD COLUMN c int   → AccessExclusiveLock
CREATE INDEX i ON t(v)           → ShareLock
SELECT count(*) FROM t           → AccessShareLock
SELECT id FROM t FOR UPDATE      → RowShareLock
```

`ROW EXCLUSIVE` 之间互不冲突，是"多个事务同时写同一张表的不同行"能并行的前提；它们之间的行级冲突交给行锁处理。

## The Conflict Matrix

冲突关系在源码里就是一张位掩码表——`src/backend/storage/lmgr/lock.c` 的 `LockConflicts[]`，每个模式占一位：

```c
static const LOCKMASK LockConflicts[] = {
	0,

	/* AccessShareLock */
	LOCKBIT_ON(AccessExclusiveLock),

	/* RowShareLock */
	LOCKBIT_ON(ExclusiveLock) | LOCKBIT_ON(AccessExclusiveLock),

	/* RowExclusiveLock */
	LOCKBIT_ON(ShareLock) | LOCKBIT_ON(ShareRowExclusiveLock) |
	LOCKBIT_ON(ExclusiveLock) | LOCKBIT_ON(AccessExclusiveLock),

	/* ShareUpdateExclusiveLock */
	LOCKBIT_ON(ShareUpdateExclusiveLock) |
	LOCKBIT_ON(ShareLock) | LOCKBIT_ON(ShareRowExclusiveLock) |
	LOCKBIT_ON(ExclusiveLock) | LOCKBIT_ON(AccessExclusiveLock),
```

展开成 8×8（行 = 已持有，列 = 新请求，`✗` 冲突、`○` 兼容）：

| 已持有 \ 请求 | AS | RS | RE | SUE | S | SRE | E | AE |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **AS** | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ✗ |
| **RS** | ○ | ○ | ○ | ○ | ○ | ○ | ✗ | ✗ |
| **RE** | ○ | ○ | ○ | ○ | ✗ | ✗ | ✗ | ✗ |
| **SUE** | ○ | ○ | ○ | ✗ | ✗ | ✗ | ✗ | ✗ |
| **S** | ○ | ○ | ✗ | ✗ | ○ | ✗ | ✗ | ✗ |
| **SRE** | ○ | ○ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| **E** | ○ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| **AE** | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |

三个读法，对应三类线上事故：

1. **最后一行全 ✗**：任何 `ALTER TABLE` 都会被最轻的 `SELECT` 挡住，反之亦然。所以"顺手跑个 DDL"必须先等所有长查询结束，`lock_timeout` 是唯一能救它的东西。
2. **`S` 与 `RE` 互相冲突**：`CREATE INDEX` 会让写事务排队，写事务也会挡住 `CREATE INDEX`——这就是 `CREATE INDEX CONCURRENTLY`（只拿 `SUE`）存在的理由。
3. **`S` 与 `S` 兼容**：两个 `CREATE INDEX` 可以同时跑，且都不影响 `SELECT`。

矩阵正确性用 `LOCK TABLE ... NOWAIT` 逐格验证，六个采样点全部吻合：

| 持有 | 请求 | 结果 |
| :--- | :--- | :--- |
| AS | AE | 冲突 |
| AS | RE | 兼容 |
| RE | S | 冲突 |
| S | S | 兼容 |
| SUE | SUE | 冲突 |
| RE | SRE | 冲突 |

## Lock Manager Internals

锁表由两个结构撑着：`LOCK` 代表"被锁的对象"，`PROCLOCK` 代表"某个进程对这个对象持有的锁"。

```c
typedef struct LOCK
{
	/* hash key */
	LOCKTAG		tag;			/* unique identifier of lockable object */

	/* data */
	LOCKMASK	grantMask;		/* bitmask for lock types already granted */
	LOCKMASK	waitMask;		/* bitmask for lock types awaited */
	dlist_head	procLocks;		/* list of PROCLOCK objects assoc. with lock */
	dclist_head waitProcs;		/* list of PGPROC objects waiting on lock */
	int			requested[MAX_LOCKMODES];	/* counts of requested locks */
	int			nRequested;		/* total of requested[] array */
	int			granted[MAX_LOCKMODES]; /* counts of granted locks */
	int			nGranted;		/* total of granted[] array */
} LOCK;
```

```c
typedef struct PROCLOCK
{
	/* tag */
	PROCLOCKTAG tag;			/* unique identifier of proclock object */

	/* data */
	PGPROC	   *groupLeader;	/* proc's lock group leader, or proc itself */
	LOCKMASK	holdMask;		/* bitmask for lock types currently held */
	LOCKMASK	releaseMask;	/* bitmask for lock types to be released */
	dlist_node	lockLink;		/* list link in LOCK's list of proclocks */
	dlist_node	procLink;		/* list link in PGPROC's list of proclocks */
} PROCLOCK;
```

两个细节值得注意：`PROCLOCK.tag` 直接存 `LOCK*` 与 `PGPROC*` 指针，省掉 ID 映射；`groupLeader` 是并行查询的锁组——同一条并行查询的 N 个 worker 只算一份锁持有者，否则大表并行扫描会把锁表撑爆。`grantMask`/`waitMask` 是位图，能不能共存就是一次按位与（对照上一节的 `LockConflicts`）。

主锁表按 hash **分成 16 个分区**，每个分区一把 LWLock：

- 普通加锁/解锁只锁目标锁所在分区，所以不同表的锁几乎不互相争用。
- **死锁检测要按分区编号从小到大锁住全部 16 个分区**，这是全库唯一需要"多地锁定"的路径，也是 `deadlock_timeout` 不能设太小的原因。
- `LOCALLOCK` 是每 backend 的本地哈希表（不分区，自带 spinlock），先查本地再进主锁表。

Fast Path 是另一层优化：单事务内对同一批对象反复加锁、且几乎不冲突时（典型是 `SELECT` 的 `ACCESS SHARE` 和弱行锁），锁记在 backend 私有的定长数组里，不进主锁表。超过槽位或发生冲突才"升级"到主锁表。这就是为什么高并发读在 `pg_locks` 里看不到大量条目——它们压根没进锁表。

### Fast Path: 16 Slots, and the Cost of Promotion

槽位数是编译期常量，按"锁组"分配（并行查询的同组 worker 共用一组）：

```c
#define		FP_LOCK_SLOTS_PER_GROUP		16	/* don't change */
```

快路径锁在 `pg_locks` 里也能看到，靠 `fastpath` 列区分。实测八个会话各开一个事务做 `SELECT count(*) FROM t`（都只持 `ACCESS SHARE`）：

```text
 pid |       mode       | fastpath
-----+------------------+----------
  95 | AccessShareLock  | t
 ...
 143 | AccessShareLock  | t
```

八条全是 `fastpath = t`。随后让第九个会话请求 `LOCK TABLE t IN ACCESS EXCLUSIVE MODE`（必然排队），同样的八条立刻变成：

```text
 pid |       mode       | fastpath
-----+------------------+----------
  95 | AccessShareLock  | f
 ...
 168 | AccessExclusiveLock | f
```

**一次强锁请求会把所有持锁者的快路径锁搬进主锁表**。搬运逻辑没有捷径，就是遍历全部 backend：

```c
	for (i = 0; i < ProcGlobal->allProcCount; i++)
	{
		PGPROC	   *proc = &ProcGlobal->allProcs[i];
		uint32		j;

		LWLockAcquire(&proc->fpInfoLock, LW_EXCLUSIVE);
		...
		for (j = 0; j < FP_LOCK_SLOTS_PER_GROUP; j++)
```

所以快路径的账要这样算：**平时省掉每次加锁的共享内存操作，代价是发生冲突时一次性按 backend 数扫描**（每个 backend 还要拿一把 `fpInfoLock`）。这解释了为什么"突然来个 DDL"会在几千连接的实例上抖一下——不只是等锁，还有这次全量搬运。

## Row Locks Live in the Tuple

全书最容易被误解的一处：**行锁不是一个"锁对象"，而是数据页里那个 tuple header 的 `xmax` 字段**。事务改一行时把自己的 xid 写进旧版本的 `xmax`；后来者看到 `xmax` 被设置，就去等那个 xid 的事务结束。

实测：会话 A `UPDATE t SET v = v + 1 WHERE id = 1`（xid 754）后挂住，会话 B `SELECT ... FOR UPDATE` 同一行，两者各自的 `pg_locks` 条目：

```text
--- A（持有者）
 relation      | t        | RowExclusiveLock    | granted=t
 transactionid |          | ExclusiveLock       | granted=t   (754)
--- B（等待者）
 relation      | t        | RowShareLock        | granted=t
 tuple         | t        | AccessExclusiveLock | granted=t   (page=0, tuple=1)
 transactionid |          | ShareLock           | granted=f   (754)   ← 真正在等这个
```

B 的 `wait_event_type = Lock`、`wait_event = transactionid`，`pg_blocking_pids()` 指向 A。也就是说：**行冲突在锁表里表现为"等一个事务 ID"，不是"等某一行"**。`tuple` 那条锁是 B 为了排队拿的弱锁，key 是物理位置 `(page, tuple)`，与索引项无关。

数据页里能直接看到这个 `xmax`（`pageinspect`）：

```text
 lp | t_xmin | t_xmax | t_ctid
----+--------+--------+--------
  1 |    753 |    754 | (0,6)     ← 旧版本：xmax = 754（A 的 xid），t_ctid 指向新版本
  2 |    753 |      0 | (0,2)
  3 |    753 |      0 | (0,3)
  4 |    753 |      0 | (0,4)
  5 |    753 |      0 | (0,5)
  6 |    754 |      0 | (0,6)     ← 新版本：xmin = 754
```

`xmax` 在 `heapam.c` 的元组加锁路径里写入，核心只有一句：

```c
	tuple->t_data->t_infomask &= ~HEAP_XMAX_BITS;
	tuple->t_data->t_infomask2 &= ~HEAP_KEYS_UPDATED;
	tuple->t_data->t_infomask |= new_infomask;
	tuple->t_data->t_infomask2 |= new_infomask2;
	if (HEAP_XMAX_IS_LOCKED_ONLY(new_infomask))
		HeapTupleHeaderClearHotUpdated(tuple->t_data);
	HeapTupleHeaderSetXmax(tuple->t_data, xid);
```

由此推出三条常被问到的结论：

- **索引项上不加行锁**。索引只存键与 TID，锁信息在 heap tuple 里；HOT 更新链上一个索引项甚至同时指向多个版本。所以 PG 里不存在"给索引键加锁"，能做到的是 `FOR UPDATE` 时按 heap 位置加锁。
- **行锁的粒度是"一个事务"**。A 提交前 B 只能等；A 回滚，B 立刻放行，不需要刷新任何锁表条目。
- **`pg_locks` 里的 `tuple` 条目远少于被锁行数**，因为绝大多数行锁根本不需要进锁表——它们只是 `xmax` 上的一个数字。

## MultiXact: When xmax Is Not an XID

`xmax` 里放的不一定是单个事务号。当**多个事务同时以共享强度锁同一行**（典型是并发 `SELECT ... FOR SHARE`、或外键检查的 `FOR KEY SHARE`），一个 32 位的 `xid` 装不下这些成员，PG 就把它们记成一条 **MultiXact**，`xmax` 存的是 MultiXactId，同时在 `t_infomask` 上置 `HEAP_XMAX_IS_MULTI`。

实测：两个会话各自 `BEGIN; SELECT * FROM t WHERE id=2 FOR SHARE;` 并保持不提交，`pageinspect` 读页：

```text
 lp | t_xmax | is_multi | lock_only
----+--------+----------+-----------
  1 |      2 | t        | t
  2 |      1 | t        | t
```

`t_xmax` 是 1 和 2 —— **这不是事务号，是 MultiXactId**；`lock_only = t`（`HEAP_XMAX_LOCK_ONLY`）说明这条 `xmax` 只表示"被锁"，不表示"被删/改"。把成员解出来：

```sql
SELECT xid, mode FROM pg_get_multixact_members('1'::xid);
--  xid  | mode
-- ------+------
--  767  | sh
--  768  | sh
```

两个成员都是 `sh`（`FOR SHARE`）。注意这个函数的参数类型是 `xid`，直接写 `pg_get_multixact_members(1)` 会报 `function ... does not exist`，必须 `'1'::xid`。

三个直接后果：

- **"读 `xmax` 判断谁锁了这行"不能只看数字**。数字可能是 MultiXactId，得先看 `t_infomask & HEAP_XMAX_IS_MULTI`，再 `pg_get_multixact_members()` 展开。线上手工排查时要按这个顺序，否则会把 MultiXactId 当成某个进程的 xid。
- **MultiXact 有自己的编号空间与清理压力**。`pg_multixact/` 目录、`autovacuum_multixact_freeze_max_age`、`VACUUM` 的 mxid 截断都独立于普通 xid；`FOR SHARE` 密集的库会先在这里看到膨胀。
- **`FOR SHARE` 也不是"免费读"**。它会真实地改页（写 `xmax` + `infomask`），产生 WAL 与脏页，并让后续的 `UPDATE` 走更贵的"等 MultiXact 结束"路径。

## After the Wait: EvalPlanQual

行锁等待结束后，PG 不会"接着改"，而是**把最新版本取出来重新跑一遍谓词**。这一步叫 EvalPlanQual（EPQ），也是"`UPDATE` 影响的行数比你以为的少"的唯一原因。

实测：表里 `id=3` 的 `v` 初始为 0。

1. 会话 A：`BEGIN; UPDATE t SET v = 1 WHERE id = 3;`（不提交，保持 6 秒）
2. 会话 B：`UPDATE t SET v = 99 WHERE id = 3 AND v = 0;` —— 阻塞，等 A 提交后返回

```text
UPDATE 0
```

A 提交后 `v` 变成 1，B 等到了锁，但重新检查 `v = 0` 已经不成立，于是这行被当作"不存在"，一行都没改。最终 `id=3` 的 `v` 仍是 1。

代码路径就在执行器的元组更新分支上：等锁回来不是直接写，而是先取最新版本、再 EPQ 重检，重检不通过就当这行消失：

```c
					EvalPlanQualBegin(context->epqstate);
					...
					result = table_tuple_lock(resultRelationDesc, tupleid,
											  estate->es_snapshot,
											  inputslot, estate->es_output_cid,
											  LockTupleExclusive, LockWaitBlock,
											  TUPLE_LOCK_FLAG_FIND_LAST_VERSION,
											  &context->tmfd);
					...
						case TM_Ok:
							Assert(context->tmfd.traversed);
							epqslot = EvalPlanQual(context->epqstate, ...);
							if (TupIsNull(epqslot))
								/* Tuple not passing quals anymore, exiting... */
								return NULL;
```

`tmfd.traversed` 的含义是"这行在你等待期间被改过、我沿更新链找到了新版本"，EPQ 就是为这个场景准备的。推论有三条：

- **`UPDATE 0` 不是异常**。并发越高越常见，应用逻辑必须区分"改了 0 行"与"出错了"。
- **先 `SELECT ... FOR UPDATE` 再 `UPDATE` 也不是原子保障**。中间仍可能被别人改掉；真正的原子性靠"把条件写进 `UPDATE` 的 `WHERE` 里"。
- **EPQ 只重检这一行**，不会重新扫全表。所以它保证的是"这行现在是否还满足条件"，不是"整条语句的语义在快照之外仍成立"。

## FOR UPDATE Family

| 子句 | 强度 | 冲突对象 | 典型用途 |
| :--- | :--- | :--- | :--- |
| `FOR KEY SHARE` | 最弱 | 只与 `FOR UPDATE` 冲突 | 外键检查自动使用，保证被引用行的键不变 |
| `FOR SHARE` | 弱 | 与 `FOR NO KEY UPDATE`、`FOR UPDATE` 冲突 | 读后要保证行不被删/改 |
| `FOR NO KEY UPDATE` | 中 | 与 `FOR SHARE` 及以上冲突 | `UPDATE` 非键列时内部使用 |
| `FOR UPDATE` | 强 | 与所有行级锁冲突 | 悲观锁、扣库存 |

`UPDATE` 改非键列时内部拿的是 `FOR NO KEY UPDATE`，这正是"改余额不会阻塞别人做外键校验"的来源；一旦改了主键或唯一键，强度升到 `FOR UPDATE`，外键校验立刻被牵连。

## Wait Queue and Fairness

锁等待是**按队列排队**的，不是每次醒来重新竞争。这带来一个反直觉行为：**新来的兼容请求也不能插队**。

实测：会话 A 持 `ACCESS SHARE`（一条普通 `SELECT`）；会话 B 请求 `ACCESS EXCLUSIVE`（`ALTER TABLE`）开始排队；此时会话 C 请求 `ACCESS SHARE`——它和 A 完全兼容，结果：

```text
ERROR:  could not obtain lock on relation "t"
```

C 被排在 B 后面了。因为 `ProcSleep` 把等待者插进 `waitProcs` 队列后，只有队首的请求被满足才会向后唤醒；否则 B 可能被源源不断的读请求饿死。

### Three Sessions, One Queue

把"持有者 / 排队者 / 后来者"摆在一起，`pg_locks` 的 `granted` 与 `waitstart` 两列把整条队列说清（A 持 AS 并 sleep，B 请求 AE，C 随后做普通 `SELECT`）：

| 会话 | 请求模式 | `granted` | 已等待 | `pg_blocking_pids()` |
| :--- | :--- | :---: | ---: | :--- |
| A（先到，持锁） | `AccessShareLock` | t | — | `{}` |
| B（`LOCK TABLE ... ACCESS EXCLUSIVE`） | `AccessExclusiveLock` | f | 2.7 s | `{A}` |
| C（普通 `SELECT`） | `AccessShareLock` | f | 1.6 s | `{B}` |

三处可直接用于线上排查：

- **C 与 A 完全兼容，却在等**。它的 `granted` 是 `f`，这就是"软阻塞"：挡住它的是那个还没拿到锁的 B。
- **`pg_blocking_pids(C)` 只返回 B**。要追到真正的持有者，得再对 B 调一次 `pg_blocking_pids()`——所以诊断脚本要递归展开，不能只取一层。
- **`waitstart` 列（PG 14+）直接给等待起点**，`now() - waitstart` 就是已等待时长，不必再靠采样两次比较。

> [!NOTE]
>
> 这个设计解释了线上一个经典现象：一个 `ALTER TABLE` 挂起后，**所有**新查询都开始堆积，即使那些 `SELECT` 彼此完全不冲突。所以 DDL 上线前必须设 `lock_timeout`（配 `statement_timeout`），宁可失败重试，也不要让队列无限延长。

<div style="text-align: center;">

![软阻塞：队首决定队尾](./img/lock-softblock.svg)

</div>

<p style="text-align: center;">图 1. 软阻塞：队首决定队尾：C 与持锁的 A 模式完全兼容，仍被队首的 B 挡住；所以 pg_blocking_pids(C) 只返回 B，追真正的持有者必须逐层递归展开。</p>

## Deadlock

PG 不在加锁时实时维护等待图，而是**等超时了才检查**：任何锁等待超过 `deadlock_timeout`（默认 1s）就触发一次 `CheckDeadLock()`，遍历等待队列找环。正常路径几乎零开销，代价是死锁要晚 1 秒才被发现。

实测两事务交叉更新（A 改 id=1 再改 id=2，B 反着来）：

```text
ERROR:  deadlock detected
DETAIL:  Process 130 waits for ShareLock on transaction 768; blocked by process 136.
Process 136 waits for ShareLock on transaction 767; blocked by process 130.
HINT:  See server log for query details.
CONTEXT:  while updating tuple (0,2) in relation "t"
```

四行信息各有用途：`DETAIL` 是等待环（谁的 xid 在挡谁），`CONTEXT` 的 **`while updating tuple (0,2)`** 直接点明冲突落在元组上，`HINT` 提示去日志找完整语句（日志里会带 `Process 130: UPDATE t SET v = v + 1 WHERE id = 2;`）。

检测到环之后的处理在 `src/backend/storage/lmgr/proc.c`：

```c
	/* Run the deadlock check, and set deadlock_state for use by ProcSleep */
	deadlock_state = DeadLockCheck(MyProc);

	if (deadlock_state == DS_HARD_DEADLOCK)
	{
		/*
		 * Oops.  We have a deadlock.
		 *
		 * Get this process out of wait state. (Note: we could do this more
		 * efficiently by relying on lockAwaited, but use this coding to
		 * preserve the flexibility to kill some other transaction than the
		 * one detecting the deadlock.)
		 */
		Assert(MyProc->waitLock != NULL);
		RemoveFromWaitQueue(MyProc, LockTagHashCode(&(MyProc->waitLock->tag)));
```

`RemoveFromWaitQueue(MyProc, ...)` 说明 PG 牺牲的是**检测者自己**，而不是"代价最小的事务"。所以死锁报错出现在哪条语句上不可预测，应用必须把 `40P01` 当正常错误处理并整事务重试。

`deadlock_timeout` 调大会让真死锁更晚暴露；调小会让高并发下的检查变频繁（每次都要锁全部分区）。默认 1s 在绝大多数场景合适。

## Diagnosing Lock Waits

第一层永远是"谁在等、被谁挡"：

```sql
SELECT pid, usename, state, wait_event_type, wait_event,
       now() - xact_start AS xact_age,
       pg_blocking_pids(pid) AS blocked_by,
       left(query, 60) AS query
  FROM pg_stat_activity
 WHERE cardinality(pg_blocking_pids(pid)) > 0
 ORDER BY xact_age DESC;
```

`pg_blocking_pids()` 是唯一推荐的方式：`pg_locks` 自连接要自己处理"软阻塞"（排队在前的请求也算阻塞，即使它与持有者并不冲突），而这个函数已经考虑进去了。

第二层要区分"等锁"和"等事务"：

| 观察 | 含义 | 处理 |
| :--- | :--- | :--- |
| `wait_event = 'relation'` | 等表级锁 | 有 DDL 或 `LOCK TABLE`；看 `locktype='relation'` 的 `mode` 与矩阵 |
| `wait_event = 'transactionid'` | 等某事务提交/回滚 | 行冲突；顺 `pg_blocking_pids()` 看那个事务在干什么 |
| `wait_event = 'tuple'` | 等在元组弱锁队列上 | 同一行排队者多，热点行争用 |
| `wait_event = 'extension'` | 等 `CREATE EXTENSION` 的全局锁 | 只在装扩展时出现 |
| `wait_event = 'spectoken'` | 等 speculative insertion token | `INSERT ... ON CONFLICT` 并发插同一键 |

第三层是"这个事务为什么一直不结束"：

```sql
SELECT pid, state, xact_start, state_change, left(query, 60) AS last_query
  FROM pg_stat_activity
 WHERE xact_start IS NOT NULL AND state <> 'idle'
 ORDER BY xact_start
 LIMIT 10;
```

`state = 'idle in transaction'` 的长事务是最常见的元凶：不持锁也会挡住 vacuum 的 `xmin`，持了行锁则拖垮整条业务链路。

## SKIP LOCKED and NOWAIT

```sql
-- 队列消费：跳过已被别人锁住的行，直接拿下一行
SELECT id FROM jobs
 WHERE status = 'pending'
 ORDER BY id
 FOR UPDATE SKIP LOCKED
 LIMIT 1;

-- 抢不到立刻报错，不排队
SELECT id FROM t WHERE id = 1 FOR UPDATE NOWAIT;   -- ERROR: could not obtain lock on row in relation "t"
```

实测 `SKIP LOCKED`：会话 A 锁住 `id=1`，会话 B 对 `id IN (1,2,3)` 取 `SKIP LOCKED LIMIT 1`，返回 `id=2`——真正跳过了被锁的行而不是整体失败。这是"多消费者抢队列"最干净的实现，不需要外部队列，也不需要在应用层处理冲突。

两者区别：`NOWAIT` **整体失败**（适合"抢到就干、抢不到就走"），`SKIP LOCKED` **换一行**（适合"必须干、但可以换目标"）。

## Limits

| 限制 | 默认 | 触发后的现象 |
| :--- | :--- | :--- |
| `max_locks_per_transaction` | 64 | 锁表总量耗尽：`out of shared memory`，提示提高该值 |
| `max_pred_locks_per_transaction` | 64 | 可串行化事务的谓词锁超限，同样报共享内存不足 |
| 锁表分区数 | 16 | 不影响功能，只影响死锁检测要锁的分区数（编译期固定） |
| Fast Path 槽位 | 每组 16 | 超出后弱锁升级到主锁表，争用上升但功能不受影响 |

关于 `max_locks_per_transaction`，一个流传很广的误读要纠正：**64 不是"单个事务最多锁 64 个对象"**。官方措辞是"锁表按每个服务进程/预备事务 `max_locks_per_transaction` 个对象分配空间"，它限制的是**平均值**——只要总量没满，单个事务可以超过很多。

实测：把 `max_locks_per_transaction` 调到 10、`max_connections=100`（名义容量 1,000 个对象），然后在一个事务里对 1,300 张表各取一把 `ROW EXCLUSIVE`：

```text
 fast | slow
------+------
   17 | 1285
```

1,285 条主锁表条目 + 17 条快路径，**没有报错**。所以真实的耗尽条件是"几千个对象同时被锁"，落在分区表批量 DML 上（每个被触及的分区各一把锁，且分区数动辄上千）；仅仅"锁了 64 个对象"远远不够。

`lock_timeout` 是这类问题的止损开关，实测报文很短：

```text
SET lock_timeout='500ms';
LOCK TABLE t IN ACCESS EXCLUSIVE MODE;
ERROR:  canceling statement due to lock timeout
```

注意它和 `statement_timeout` 一样是"语句级中断"：报错后当前事务进入 aborted，必须 `ROLLBACK`（或整事务重试）。所以 DDL 脚本的正确写法是"`SET lock_timeout` → 失败就整事务重试"，而不是指望在同一个事务里继续往下走。

## Advisory Locks

应用层锁，PG 只保证"同一个 key 互斥"，语义完全由应用定义：

| 函数 | 寿命 | 用途 |
| :--- | :--- | :--- |
| `pg_advisory_lock(k)` | 会话级，需显式解锁或断连 | 定时任务去重 |
| `pg_advisory_xact_lock(k)` | 事务级，提交自动释放 | 事务内互斥（推荐） |
| `pg_try_advisory_lock(k)` | 立即返回 bool | 抢不到就走 |

两参数版本 `(classid, objid)` 可以划分命名空间，避免不同业务撞 key。它和表锁共用同一套锁表，所以在 `pg_locks` 里同样可见（`locktype = 'advisory'`），诊断方法完全通用。

## Common Pitfalls

1. **以为 `UPDATE` 会在 `pg_locks` 留一条行锁**：行锁在 tuple header 的 `xmax`，锁表里看到的往往是 `transactionid`。
2. **以为行锁锁的是索引项**：索引项上没有锁，锁的是 heap tuple 的物理位置。
3. **`SELECT` 挡住 `ALTER TABLE` 就骂 DBA**：AS 与 AE 天然互斥，DDL 前先设 `lock_timeout` 并挑低峰。
4. **不知道新请求会被排队**：一个 `ACCESS EXCLUSIVE` 在队列里，连不冲突的 `SELECT` 也要排在它后面。
5. **死锁后不重试**：`40P01` 是正常现象，应用必须整事务重试；重试要带随机抖动，否则两个事务会再次撞上。
6. **把 `deadlock_timeout` 当性能参数调**：它只影响"多快发现死锁"，不影响锁本身开销。
7. **`SKIP LOCKED` 用在顺序敏感的场景**：它会让任务乱序执行，需要严格顺序时只能用单消费者。
8. **长事务 `idle in transaction`**：不持锁也会挡 vacuum，持锁则拖垮链路；`idle_in_transaction_session_timeout` 是保底。
9. **把 `xmax` 的数字当 xid 读**：并发 `FOR SHARE` 时它是 MultiXactId，得先看 `HEAP_XMAX_IS_MULTI` 再用 `pg_get_multixact_members()` 展开。
10. **以为拿到锁就一定改到了行**：EPQ 会重检谓词，`UPDATE 0` 是正常结果，不是失败。
11. **把 `max_locks_per_transaction=64` 当单事务上限**：它是平均值，实测单事务锁 1,300 个对象在名义容量 1,000 时仍能成功。
12. **只取一层 `pg_blocking_pids()`**：软阻塞下它返回的是"排队者"，真正的持有者要再展开一层。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Transaction](/docs/CS/DB/PostgreSQL/Transaction.md)
- [Performance](/docs/CS/DB/PostgreSQL/Performance.md)
- [MySQL lock](/docs/CS/DB/MySQL/lock.md)

## References

1. [PostgreSQL 官方文档: Explicit Locking](https://www.postgresql.org/docs/18/explicit-locking.html)
2. [PostgreSQL 官方文档: pg_locks](https://www.postgresql.org/docs/18/view-pg-locks.html)
3. [PostgreSQL 官方文档: Monitoring Locks](https://www.postgresql.org/docs/18/monitoring.html#MONITORING-LOCKS)
4. [源码: `src/backend/storage/lmgr/lock.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/storage/lmgr/lock.c)
5. [源码: `src/backend/storage/lmgr/proc.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/storage/lmgr/proc.c)
6. [源码: `src/backend/access/heap/heapam.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/access/heap/heapam.c)
7. [源码: `src/include/storage/proc.h`（快路径槽位）](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/include/storage/proc.h)
8. [源码: `src/backend/executor/nodeModifyTable.c`（EPQ 重检）](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/executor/nodeModifyTable.c)
9. [源码: `src/backend/executor/nodeLockRows.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/executor/nodeLockRows.c)
10. [PostgreSQL 官方文档: Lock Management 配置](https://www.postgresql.org/docs/18/runtime-config-locks.html)
