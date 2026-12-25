## Introduction

undo log 是「如何撤销某次修改」的记录集合，按**单个读写事务**组织。它服务两件事，缺一不可：

- **原子性**：事务回滚时，按 undo 记录把改过的行改回去。
- **MVCC**：别的会话需要看旧版本时，沿 `DB_ROLL_PTR` 找到 undo，把行重建出来。

三级包含关系是理解它的骨架：undo 表空间 → rollback segment → undo log segment → undo record。一个事务最多占四条 undo log（普通表/临时表 × 插入/更新删除），回滚段里的槽位因此成为「并发读写事务数」的实际上限之一。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 源码核实基线 | tag `mysql-9.7.2` |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10） |
| 核实日期 | 2026-10-07 |

可见性判定本身在 [MVCC](/docs/CS/DB/MySQL/Mvcc.md?id=mvcc)，事务生命周期与两阶段提交在 [Transaction](/docs/CS/DB/MySQL/Transaction.md) 与 [Transaction_Flow](/docs/CS/DB/MySQL/Transaction_Flow.md)。

## Mental Model

### 一个事务最多四条 undo log

undo log 不是「一个事务一条」，而是按「表类型 × 操作类型」拆成四类，用一个分配一个：

| 操作 | 需要哪条 undo log |
| :--- | :--- |
| 对普通表 `INSERT` | 普通表 insert undo |
| 对普通表 `UPDATE` / `DELETE` | 普通表 update undo |
| 对临时表 `INSERT` | 临时表 insert undo |
| 对临时表 `UPDATE` / `DELETE` | 临时表 update undo |

只往普通表插数据的轻事务只占一条；四种操作都碰的事务要占满四条。普通表的 undo 来自 undo 表空间的回滚段，临时表的 undo 来自全局临时表空间的回滚段；分配之后，这条 undo log 在整个事务期间都跟着该事务。

> [!NOTE]
>
> 有一类报错容易被误读：**在远未达到 InnoDB 支持的并发读写事务数之前，就可能撞上「并发事务数上限」**。真实原因是分配给该事务的回滚段把 undo 槽位用光了——这是资源耗尽，重跑事务往往就能过去。
>
> 涉及临时表的事务，其并发上限受全局临时表空间的回滚段数量约束（默认 128 个），与 undo 表空间的数量无关。

![图 1. undo 的三级包含、四条槽位与它为什么要写 redo：上半是表空间 → 回滚段 → undo log segment → 记录的四级定位，中间是一个事务最多占的四条 undo log，下半解释 undo 本身也要 redo 保护（临时表 undo 除外）。](img/mysql-undo-structure.svg)

### 为什么 undo 也要写 redo

undo 记录住在 undo 表空间的页里，和普通数据页一样必须在崩溃后被恢复到一致状态——所以写 undo 也会产生 redo，并且和这次修改处在同一个 Mtr 里一起提交。

唯一的例外是**临时表的 undo**：临时表不跨崩溃存活，恢复了也没有意义，这部分写入不做 redo。把「临时表 undo 不写 redo」记成「所有 undo 都不写 redo」，就会得出「undo 表空间不需要参与恢复」这种错误结论。

### 一条 undo log 在内存里长什么样

每个 undo 表空间、以及全局临时表空间，各自最多支持 **128** 个 rollback segment。一个回滚段能同时服务多少事务，取决于它的 undo 槽位数与每个事务需要的 undo log 条数——所以「并发事务数上限」既受槽位数约束，也受事务自身的操作组合约束。

内存里一条 undo log 就是 `trx_undo_t`，它记的是「这条 undo log 属于谁、是什么类型、要不要 purge」：

```c
struct trx_undo_t {
  ulint id;        /*!< undo log slot number within the
                   rollback segment */
  ulint type;      /*!< TRX_UNDO_INSERT or
                   TRX_UNDO_UPDATE */
  ulint state;     /*!< state of the corresponding undo log
                   segment */
  bool del_marks;  /*!< relevant only in an update undo
                    log: this is true if the transaction may
                    have delete marked records, because of
                    a delete of a row or an update of an
                    indexed field; purge is then
                    necessary; also true if the transaction
                    has updated an externally stored
                    field */
  trx_id_t trx_id; /*!< id of the trx assigned to the undo
                   log */
  XID xid;         /*!< X/Open XA transaction
                   identification */
  ulint flag;      /*!< flag for current transaction XID and GTID.
                   Persisted in TRX_UNDO_FLAGS flag of undo header. */
};
```

三个字段值得单独点出：

- `type` 把 undo log 分成 insert / update 两类——它决定了提交后能不能立刻丢（insert 能，update 要等快照）。
- `state` 是这条 undo log 所在 undo log segment 的状态，决定它此刻可不可以被复用。
- `del_marks` 只对 update undo 有意义：事务删过行、或改过带索引的列时置真，purge 就是靠它判断「这段 undo 之后有没有死行要收」。改过外部存储字段（BLOB 落在溢出页）同样会置真。

## Undo Tablespaces

undo 表空间是 undo 记录真正落盘的地方。实例初始化时就会创建**两个**默认 undo 表空间——它们必须在能接受 SQL 之前就存在，因为回滚段得有地方放。

一个实例最多 **127** 个 undo 表空间（含这两个默认的）。这个上限不是运维偏好，而是编码进源码的常量，见下面几节的版本坐标与源码口径。

### Version Coordinates

undo 表空间「数量由谁决定」在四条版本线上都不一样，是最容易写错的一处：

| 版本线 | 数量由什么决定 |
| :--- | :--- |
| 5.6 / 5.7 | `innodb_undo_tablespaces`（5.6 起 rollback segment 才可放进独立 undo 表空间） |
| 8.0 | 初始化时固定创建 2 个默认 undo 表空间，追加改用 `CREATE UNDO TABLESPACE`；`innodb_undo_tablespaces` 已标记 Deprecated |
| 8.4 LTS | 同 8.0；`innodb_undo_tablespaces` 仍存在（默认 2、最小 2、最大 127）且仍标记 Deprecated |
| 9.7 LTS | **`innodb_undo_tablespaces` 不再是配置项**——9.7.2 源码 `handler/ha_innodb.cc` 里没有该 sysvar，只剩 `innodb_undo_tablespaces_total` / `_implicit` / `_explicit` 三个状态计数器；数量只能用 DDL 管理 |

上限与默认个数在 9.7 是编译期常量：`constexpr size_t FSP_MAX_UNDO_TABLESPACES = 127;`（`include/fsp0types.h`）、`constexpr size_t FSP_IMPLICIT_UNDO_TABLESPACES = 2;`（同一头文件，注释直接点名这 2 个是 `undo_001` 与 `undo_002`，并说明它们计入 127 的上限）。

9.7 的默认 undo 表空间数据文件名为 `undo_001` 与 `undo_002`，数据字典中的表空间名是 `innodb_undo_001` 与 `innodb_undo_002`；创建位置由 `innodb_undo_directory` 决定，未设置时落在 data directory。额外表空间在运行时用 `CREATE UNDO TABLESPACE tablespace_name ADD DATAFILE 'file_name.ibu'` 创建——**扩展名必须是 `.ibu`**，且不允许相对路径；不再需要时用 `DROP UNDO TABLESPACE` 删除。undo 表空间初始大小通常为 16MiB（自 8.0.23 起），由 truncate 生成的新表空间可能不同。

### Init Undo Tablespaces

srv_start() -> srv_undo_tablespaces_init() -> srv_undo_tablespaces_create() -> srv_undo_tablespace_create()

```c
// include/trx0purge.h
/** An undo::Tablespace object is used to easily convert between
undo_space_id and undo_space_num and to create the automatic file_name
and space name.  In addition, it is used in undo::Tablespaces to track
the trx_rseg_t objects in an Rsegs vector. So we do not allocate the
Rsegs vector for each object, only when requested by the constructor. */
struct Tablespace {
  ...
 private:
  /** Undo Tablespace ID. */
  space_id_t m_id;

  /** True if this undo tablespace was implicitly created when
  this instance started up. False if it pre-existed. */
  bool m_new;

  /** The tablespace name, auto-generated when needed from
  the space number. */
  char *m_space_name;

  /** The tablespace file name, auto-generated when needed
  from the space number. */
  char *m_file_name;

  /** The truncation log file name, auto-generated when needed
  from the space number and the srv_undo_dir. */
  char *m_log_file_name;

  /** The old truncation log file name, auto-generated when needed
  from the space number and the srv_log_group_home_dir. */
  char *m_log_file_name_old;

  /** List of rollback segments within this tablespace.
  This is not always used. Must call init_rsegs to use it. */
  Rsegs *m_rsegs;
};
```

与 8.0 时代摘录的两处差异：

- **`m_num` 成员已不存在**。表空间号（回滚段指针里那个 1–127 的 7-bit 数）改为按需计算：`space_id_t num() { const auto n = undo::id2num(m_id); ... }`（`include/trx0purge.h`），`undo::id2num()` 是同一头文件里的内联函数。space_id 与 space_num 的映射是「从 `0xFFFFFFEF` 起按每组 127 个倒序分配」，该头文件的注释给了换算表。
- 新增 `m_new`（区分启动时隐式创建与先前已存在）与 `m_log_file_name_old`（从旧的 `srv_log_group_home_dir` 找升级前的 truncate 日志文件），后者是就地升级路径的兼容痕迹。

### Rollback Segment

```text
srv_start() -> trx_rseg_adjust_rollback_segments() -> trx_rseg_create() 

                                                   -> trx_rseg_mem_create()
```

回滚段在内存里对应 `trx_rseg_t`，它是「undo 页的目录」：一半字段管 update undo，一半管 insert undo，再留四个字段记录 history list 的推进位置。

```c
/** The rollback segment memory object */
struct trx_rseg_t {
  /*--------------------------------------------------------*/
  /** rollback segment id == the index of its slot in the trx
  system file copy */
  ulint id;

  /** mutex protecting the fields in this struct except id,space,page_no
  which are constant */
  RsegMutex mutex;

  /** space ID where the rollback segment header is placed */
  space_id_t space_id;

  /** page number of the rollback segment header */
  page_no_t page_no;

  /** page size of the relevant tablespace */
  page_size_t page_size;

  /** maximum allowed size in pages */
  ulint max_size;

  /** current size in pages */
  ulint curr_size;

  /*--------------------------------------------------------*/
  /* Fields for update undo logs */
  /** List of update undo logs */
  UT_LIST_BASE_NODE_T(trx_undo_t) update_undo_list;

  /** List of update undo log segments cached for fast reuse */
  UT_LIST_BASE_NODE_T(trx_undo_t) update_undo_cached;

  /*--------------------------------------------------------*/
  /* Fields for insert undo logs */
  /** List of insert undo logs */
  UT_LIST_BASE_NODE_T(trx_undo_t) insert_undo_list;

  /** List of insert undo log segments cached for fast reuse */
  UT_LIST_BASE_NODE_T(trx_undo_t) insert_undo_cached;

  /*--------------------------------------------------------*/

  /** Page number of the last not yet purged log header in the history
  list; FIL_NULL if all list purged */
  page_no_t last_page_no;

  /** Byte offset of the last not yet purged log header */
  ulint last_offset;

  /** Transaction number of the last not yet purged log */
  trx_id_t last_trx_no;

  /** TRUE if the last not yet purged log needs purging */
  ibool last_del_marks;

  /** Reference counter to track rseg allocated transactions. */
  std::atomic<ulint> trx_ref_count;
};
```

四个 `last_*` 字段就是 history list 的水位：`last_page_no` / `last_offset` 指向「最老的、还没被 purge 的 undo 记录头」，`last_trx_no` 是它的事务号，`last_del_marks` 表示这段 undo 之后还有死行要收。purge 每次推进都把这几项往前挪——`History list length` 之所以能当长事务指标，就是因为这个水位被最老的 ReadView 钉住不动。

### Truncate

undo 表空间只增不减是早期版本的常态，8.0 之后由 truncate 机制回收：当某个 undo 表空间里的回滚段全部空闲，InnoDB 就把它的数据文件截断回初始大小（8.0.23 起通常是 16MiB）。

```text
trx_undo_truncate_tablespace() -> fil_truncate_tablespace()
```

触发有节流，不是每轮 purge 都做：`innodb_purge_rseg_truncate_frequency` 默认 **128**，即每推进 128 次 purge 才检查一次有没有可截断的 undo 表空间；`innodb_undo_log_truncate` 默认 **ON**。截断期间该表空间被标记为不可用，所以至少要有两个 undo 表空间才能在不中断业务的情况下回收——这也是「不要只有一个 undo 表空间」的现实理由。

## purge

purge 负责把不再被任何 ReadView 需要的 undo 记录真正清掉，并顺带回收 undo 表空间。9.7 的调用链：

```text
srv_start_purge_threads() -> srv_purge_coordinator_thread() -> srv_do_purge() -> trx_purge()
```

调用链只说明了「谁在跑」，更关键的是「为什么能跑」——一条 undo 记录要被清掉，得同时过三道门：

![图 2. purge 的三道门：上排是门 1（事务号够老）、门 2（行上不再需要更早版本）、门 3（二级索引 delete-mark 可清），中间说明门 1 的判定由 `trx_purge_update_oldest_needed()` 一次算定、门 3 是乐观尝试，下半是「谁把门 1 顶住」与 truncate 的两个额外前置。](img/mysql-undo-purge.svg)

`srv_purge_coordinator_thread()` 在 `srv/srv0srv.cc`，`srv_do_purge()` 是同文件里的静态函数，实际提交点是 `trx_purge(n_use_threads, srv_purge_batch_size, do_truncate)`。

```c
// srv/srv0srv.cc
/* the number of pages to purge in one batch */
ulong srv_purge_batch_size = 20;

// handler/ha_innodb.cc
static MYSQL_SYSVAR_ULONG(
    purge_batch_size, srv_purge_batch_size, PLUGIN_VAR_OPCMDARG,
    "Number of UNDO log pages to purge in one batch from the history list.",
    nullptr, nullptr, 300, /* Default setting */
    1,                     /* Minimum value */
    5000, 0);              /* Maximum value */
```

⚠️ 又一例「C++ 全局初值 ≠ 默认值」：`srv_purge_batch_size` 的进程初值是 20，而 `innodb_purge_batch_size` 的**生效默认值是 300**（范围 1–5000），取自 sysvar 宏的第 7 个参数。旧资料里「一次 purge 20 页」的说法已经过时。

```c
// trx/trx0purge.cc
/** This function runs a purge batch.
 @return number of undo log pages handled in the batch */
ulint trx_purge(ulint n_purge_threads, /*!< in: number of purge tasks
                                       to submit to the work queue */
                ulint batch_size,      /*!< in: the maximum number of records
                                       to purge in one batch */
                bool truncate)         /*!< in: truncate history if true */
```

旧版摘录把 `trx_sys->mvcc->clone_oldest_view(&purge_sys->view)` 直接写在 `trx_purge()` 体内，9.7 已把它收进 `trx_purge_update_oldest_needed()`（`trx/trx0purge.cc`）：purge view 的推进与「最低仍需保留的事务号」在同一个函数里一起更新，`trx_purge()` 只在取 undo 记录前调它一次，随后调 `trx_purge_attach_undo_recs(n_purge_threads, batch_size)`。

### The Three Gates

三道门对应三种完全不同的失败方式，混在一起就会把「长事务」误诊成「purge 太慢」：

| 门 | 判定 | 过不去的症状 |
| :-- | :-- | :-- |
| 门 1 | undo 记录的 `trx_no` 小于 purge view 的最老事务号 | `History list length` 只增不减，undo 表空间持续膨胀 |
| 门 2 | 该行的版本链上不再有更早版本被需要 | 单表单行的连续更新堆积，purge 一条记录要重算整条链 |
| 门 3 | 二级索引上的 delete-mark 记录可以安全移除 | 表里死行长期挂着，扫描成本与表大小不匹配 |

门 1 是唯一由「别人」决定的：任何一个活着的读视图都会把最老事务号钉在它开始时的位置。所以处置顺序是先找出最老的 `trx_started`（`information_schema.innodb_trx`），再谈线程数与批大小。读视图与 history list 的关系在 [MVCC](/docs/CS/DB/MySQL/Mvcc.md?id=mvcc) 里展开，页内参数含义见 [InnoDB](/docs/CS/DB/MySQL/InnoDB.md)。

门 3 之所以是「乐观尝试」：索引页可能正被别的线程改动或处于分裂中，此时 `row_purge_remove_sec_if_poss` 直接放弃、把记录留给下一批，而不是去等 latch。这解释了为什么大批删除之后表并不会立刻变小——清理是渐进的，缩表还得靠 [表空间回收](/docs/CS/DB/MySQL/tablespace.md)。

## Links

- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [InnoDB Storage Engine](/docs/CS/DB/MySQL/InnoDB.md?id=innodb-on-disk-structures)
- [Transaction](/docs/CS/DB/MySQL/Transaction.md)
- [Redo Log](/docs/CS/DB/MySQL/redolog.md)
- [Tablespace](/docs/CS/DB/MySQL/tablespace.md)
- [Buffer Pool](/docs/CS/DB/MySQL/memory.md)

## References

- [MySQL 9.7 Reference Manual: Undo Logs](https://dev.mysql.com/doc/refman/9.7/en/innodb-undo-logs.html)
- [MySQL 9.7 Reference Manual: Undo Tablespaces](https://dev.mysql.com/doc/refman/9.7/en/innodb-undo-tablespaces.html)
- [InnoDB 事务分析-Undo Log](https://www.leviathan.vip/2019-02-14/InnoDB%E7%9A%84%E4%BA%8B%E5%8A%A1%E5%88%86%E6%9E%90-Undo-Log/)
- [MySQL · 引擎特性 · InnoDB undo log 漫游](http://mysql.taobao.org/monthly/2015-04-01/)
- [MySQL · 引擎特性· InnoDB之UNDO LOG介绍](http://mysql.taobao.org/monthly/2021-12-02/)
