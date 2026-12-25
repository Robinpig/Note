## Introduction

MVCC（Multi-Version Concurrency Control）让 InnoDB 的读写互不阻塞：读者用自己开始时刻的快照读旧版本，写者改新版本，两边都不等对方。它是 `READ COMMITTED` 与 `REPEATABLE READ` 的实现基础，也解释了为什么「长事务」会从一个语义问题变成性能与空间问题——旧版本要靠 undo log 一直留着，留得越久回滚段越大、purge 越落后。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 源码核实基线 | tag `mysql-9.7.2` |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10） |
| 核实日期 | 2026-10-07 |

本页回答三件事：一个事务凭什么判定某一行哪个版本对自己可见（ReadView）、这条判定在聚簇索引与二级索引上分别怎么走（一致性读）、以及什么时候必须放弃 MVCC 改用锁读（locking reads）。事务生命周期与两阶段提交见 [Transaction](/docs/CS/DB/MySQL/Transaction.md)，版本链的载体 undo log 与 purge 见 [Undo Log](/docs/CS/DB/MySQL/undolog.md)。

## Mental Model

### 两条路线：用锁挡住冲突，还是用版本绕开冲突

并发控制只有两条路：**避免冲突**或**允许冲突再检测**。

- 悲观路线用锁：读加共享锁、写加排他锁，2PL 保证可串行化。代价是争用——共享锁互相兼容但挡写，排他锁读写全挡；争用一旦上来，可扩展性被 Amdahl 定律和 USL 这类模型按着头压下去。
- 乐观路线用版本：每次修改产生一个新版本，读者按自己的时间点挑版本读。冲突只可能发生在两个事务改同一行——因为一行一旦被改，就锁到那个事务结束为止。

MVCC 属于后者，目标是两条：读者不挡写者、写者不挡读者。这也解释了为什么它必须「多版本」：要让读者不看新版本，新版本就不能覆盖旧版本。

各家的实现并不统一：PostgreSQL 把旧版本直接留在表数据里，Oracle 与 MySQL 则把未提交的改动记进 undo log，需要时用 undo 把行**重建**成之前的样子。本页只讲后者。

### 每行多出来三个隐藏字段

InnoDB 在每一行上附加三个不在 `DESCRIBE` 里显示的字段，MVCC 的全部机制都建立在这三个字段上：

| 字段 | 长度 | 含义 |
| :--- | ---: | :--- |
| `DB_TRX_ID` | 6B | 最后一个插入或更新这行的事务 ID；删除在内部也记成一次更新（打删除标记） |
| `DB_ROLL_PTR` | 7B | 回滚指针，指向 rollback segment 里为本行写的那条 undo 记录 |
| `DB_ROW_ID` | 6B | 单调递增的行 ID；仅在 InnoDB 自动生成聚簇索引时存在，否则不出现在任何索引里 |

`DB_TRX_ID` 与 `DB_ROLL_PTR` 才是关键：前者回答「这个版本是谁写的」，后者回答「上一个版本在哪」。于是在磁盘上，一行数据天然构成一条**沿 `DB_ROLL_PTR` 向前的单向链**，链上每个节点是一个更老的版本。

### 判定只做一个减法：这个 trx_id 我能不能看

把可见性判定还原到最简，它只比较一个数字：记录上的 `DB_TRX_ID` 落在我 ReadView 的哪个区间。

- 比我「创建 ReadView 时还活跃的最小事务 ID」更小 → 那个事务在我建快照之前就已经提交了 → 可见。
- 比我「即将分配的下一个事务 ID」更大或相等 → 它在我建快照之后才开始 → 一定不可见。
- 落在中间的灰区 → 逐个查活跃事务集合，在集合里就不可见，不在就可见。

「不可见」不是错误，而是一个指令：顺着 `DB_ROLL_PTR` 把值换成上一个版本，重新判一次。一直走到 insert undo 仍不可见，说明这行在快照时刻还不存在，查询就该当它不存在。

![图 1. 一条记录的版本链与可见性回溯：上面三个方块是同一条记录在 undo 里的三个版本及其 trx_id，中间的色带是 ReadView 用两个边界把 trx_id 空间切成的三段（一定可见 / 查活跃集合 / 一定不可见），下面区分聚簇索引直接判与二级索引需要回表的两条路径。](img/mysql-version-chain.svg)

## MVCC

### 版本链是怎么长出来的

事务启动时并不会立刻拿到事务 ID，而是在**第一次读数据**时才分配。事务内每修改一条记录，就把「如何撤销这次修改」写成一条 undo 记录，并把该记录的 `DB_ROLL_PTR` 指向它——这就是事务回滚时的退路，也是读取旧版本时的入口。

删除同样不例外：删除只是把记录头 `info flags` 里的删除位（`deleted_flag`）置 1，undo log 里对应记一条「remove delete mark」来支持撤销。行本身要等 purge 才真正消失，见 [Undo Log](/docs/CS/DB/MySQL/undolog.md)。

有一条容易忽略的性质：**undo 的写入本身也要记 redo**。因为 undo 是崩溃恢复过程的一部分，本身必须是事务性的——服务器必须能在恢复时把 undo 也恢复到一致状态。所以写多改多的并发负载，压力同时体现在 redo 与 undo 两侧的体量上。

### undo 的两类，生命周期完全不同

rollback segment 里的 undo 分两类，能不能丢的时机差得很远：

| 类型 | 记录什么 | 何时可丢弃 |
| :--- | :--- | :--- |
| insert undo | 插入操作，撤销它等于「删掉这行」 | 事务一提交就能丢——没有任何快照需要看见「这行不存在之前」的样子 |
| update undo | 更新（含删除标记），撤销它要把值换回旧值 | 必须等所有「可能需要它重建旧版本」的快照全部结束后才能丢 |

这条区别直接推出运维结论：**只读事务也要及时提交**。一个开了快照却长时间不提交的会话，会让 update undo 无法回收，回滚段不断长大，最终撑满 undo 表空间。

`history list length`（`SHOW ENGINE INNODB STATUS` 里的 History list length，或 `Innodb_history_list_length`）就是「还没被 purge 掉的 update undo 条数」，它是长事务最直接的指标。

### 只有两个隔离级别真用 MVCC

| 隔离级别 | 与 MVCC 的关系 |
| :--- | :--- |
| `READ UNCOMMITTED` | 不兼容：它直接读最新版本，不按快照挑版本 |
| `READ COMMITTED` | 兼容：每条语句建立一个新的 ReadView |
| `REPEATABLE READ` | 兼容，且是默认级别：整个事务共用第一个 SELECT 建立的 ReadView |
| `SERIALIZABLE` | 不兼容：读会对返回的每一行加锁 |

9.7 里设置隔离级别用 `transaction_isolation`（8.0 起取代 `tx_isolation`）。

### 代价

多版本的账要算清楚，否则会误以为它是免费午餐：

- **存储变胖**：每行多出 13 字节隐藏字段，加上每行一条链，回归测试里不要用「表大小 ≈ 行数 × 行长」来估。
- **检查变贵**：读一行要先判可见性，可能还要沿链回溯多跳。
- **运维变重**：purge 跟不上时，删除的行仍然占着空间，表只增不减。

第三条最容易被误诊成「表碎片」。如果插入与删除大约同速且都是小批量，purge 线程会持续落后，表里堆满 dead row，整个实例被拖成 IO 瓶颈。此时的正解是**节流新行写入**并给 purge 更多资源（`innodb_max_purge_lag` 与 `innodb_max_purge_lag_delay` 就是为此存在的限流阀），而不是去 `OPTIMIZE TABLE`。

## ReadView

ReadView 是判定可见性的数据结构。它把「我建快照那一刻，哪些事务还没提交」冻结下来，于是后续所有判定都是纯粹的数值比较，不需要再加锁。

### 四个字段

| 字段 | 含义 |
| :--- | :--- |
| `m_creator_trx_id` | 创建这个视图的事务 ID，自己改的行对自己永远可见 |
| `m_ids` | 建立视图时**所有活跃（未提交）**的读写事务 ID，升序 |
| `m_up_limit_id` | 活跃事务集合里的最小值；没有活跃事务时等于 `m_low_limit_id` |
| `m_low_limit_id` | 下一个将要分配的事务 ID，也就是「视图建立之后才开始的事务」的下界 |

`prepare()` 就是把这四个字段一次填好：

```cpp
/**
Opens a read view where exactly the transactions serialized before this
point in time are seen in the view.
@param id		Creator transaction id */

void ReadView::prepare(trx_id_t id) {
  ut_ad(trx_sys_mutex_own());

  m_creator_trx_id = id;

  m_low_limit_no = trx_get_serialisation_min_trx_no();

  m_low_limit_id = trx_sys_get_next_trx_id_or_no();

  ut_a(m_low_limit_no <= m_low_limit_id);

  if (!trx_sys->rw_trx_ids.empty()) {
    copy_trx_ids(trx_sys->rw_trx_ids);
  } else {
    m_ids.clear();
  }

  /* The first active transaction has the smallest id. */
  m_up_limit_id = !m_ids.empty() ? m_ids.front() : m_low_limit_id;

  ut_a(m_up_limit_id <= m_low_limit_id);

  ut_d(m_view_low_limit_no = m_low_limit_no);
  m_closed = false;
}
```

`m_up_limit_id` 直接取活跃集合的**第一个**元素，因为 `rw_trx_ids` 本身有序；这个细节让「小于 up_limit 即可见」成为一个 O(1) 的前置判断，绝大多数判定只走这一步。

### 判定：四次短路

```cpp
  /** Check whether the changes by id are visible.
  @param[in]	id	transaction id to check against the view
  @param[in]	name	table name
  @return whether the view sees the modifications of id. */
  bool changes_visible(trx_id_t id, const table_name_t &name) const
      MY_ATTRIBUTE((warn_unused_result)) {
    ut_ad(id > 0);

    if (id < m_up_limit_id || id == m_creator_trx_id) {
      return (true);
    }

    check_trx_id_sanity(id, name);

    if (id >= m_low_limit_id) {
      return (false);

    } else if (m_ids.empty()) {
      return (true);
    }

    const ids_t::value_type *p = m_ids.data();

    return (!std::binary_search(p, p + m_ids.size(), id));
  }
```

按这个顺序读，五个分支就是五条结论：

1. `id < m_up_limit_id` → 可见。比我建立视图时最老的活跃事务还老，说明它早已提交。
2. `id == m_creator_trx_id` → 可见。自己改的东西自己一定看得见。
3. `id >= m_low_limit_id` → 不可见。它在我建立视图之后才拿到 ID。
4. `m_ids` 为空 → 可见。没有活跃事务，灰区里不可能有未提交者。
5. 二分查找 `m_ids`：找到 → 不可见（当时还没提交）；没找到 → 可见（当时已提交）。

`m_ids` 有序是二分的前提，`copy_trx_ids()` 负责保持这个不变量。`check_trx_id_sanity` 只是防御性检查，防止读到损坏的 `DB_TRX_ID` 后继续往下算。

![图 2. ReadView 的判定链：读法是自上而下走那五级梯形，每一级命中就短路返回，只有落到最后一级才需要二分查找 m_ids。](img/mysql-readview.svg)

图中省略了两个分支：只读模式与临时表在进入判定前就直接返回可见（对应 `lock_clust_rec_cons_read_sees` 开头那一段），以及 `check_trx_id_sanity` 的防御性检查。RR 整个事务共用一个 ReadView，RC 每条语句重建一个。

### 聚簇索引与二级索引：两条路径

聚簇索引记录自带 `DB_TRX_ID`，所以判定可以在持有搜索 latch 的情况下直接完成，不必回表、也不必等锁——这就是注释里那句「调用本函数时持有 search system latch」的含义：

```c
/** Checks that a record is seen in a consistent read.
 @return true if sees, or false if an earlier version of the record
 should be retrieved */
bool lock_clust_rec_cons_read_sees(
    const rec_t *rec,     /*!< in: user record which should be read or
                          passed over by a read cursor */
    dict_index_t *index,  /*!< in: clustered index */
    const ulint *offsets, /*!< in: rec_get_offsets(rec, index) */
    ReadView *view)       /*!< in: consistent read view */
{
  ut_ad(index->is_clustered());
  ut_ad(page_rec_is_user_rec(rec));
  ut_ad(rec_offs_validate(rec, index, offsets));

  /* Temp-tables are not shared across connections and multiple
  transactions from different connections cannot simultaneously
  operate on same temp-table and so read of temp-table is
  always consistent read. */
  if (srv_read_only_mode || index->table->is_temporary()) {
    ut_ad(view == nullptr || index->table->is_temporary());
    return (true);
  }

  /* NOTE that we call this function while holding the search
  system latch. */

  trx_id_t trx_id = row_get_rec_trx_id(rec, index, offsets);

  return (view->changes_visible(trx_id, index->table->name));
}
```

两个例外值得记住：只读模式（`srv_read_only_mode`）与临时表都直接返回「可见」。临时表不跨连接共享，同一张临时表不可能被别的连接并发改，所以它天然是一致读。

调用链是从页级搜索一路下来的：`row_search_mvcc` 负责在 B+ 树上定位记录并逐条判定，需要建立视图时走 `trx_assign_read_view → MVCC::view_open → ReadView::prepare`，判定本身落到 `changes_visible`。

### RR 与 RC 的差别只在「什么时候建视图」

机制完全一样，差别只有一处：

| 隔离级别 | 建视图时机 | 后果 |
| :--- | :--- | :--- |
| `REPEATABLE READ` | 事务内**第一个**一致性读时建立，之后整个事务复用 | 同一事务内反复读同一行，结果不变 |
| `READ COMMITTED` | **每条**一致性读语句重建 | 每条语句看到最新已提交状态，语句之间可能变 |

`mysqldump --single-transaction` 用的就是一次性建好视图的写法：`START TRANSACTION WITH CONSISTENT SNAPSHOT`，这样备份期间不必锁表也能拿到一致的数据。

### 原地更新为什么不算破坏版本链

更新经常是「长度不变、不用换页」的原地更新，`btr_cur_update_in_place` 是这条路径的入口。它做完空间检查与锁/undo 记录之后，有一步专门改写两个系统字段：

```c
  /* Do lock checking and undo logging */
  err = btr_cur_upd_lock_and_undo(flags, cursor, offsets, update, cmpl_info,
                                  thr, mtr, &roll_ptr);

  if (!(flags & BTR_KEEP_SYS_FLAG) && !index->table->is_intrinsic()) {
    // update trx_id, roll_ptr
    row_upd_rec_sys_fields(rec, nullptr, index, offsets, thr_get_trx(thr),
                           roll_ptr);
  }
```

顺序是关键：**先**在 undo 里记下旧值并拿到 `roll_ptr`，**再**把记录上的 `DB_TRX_ID` / `DB_ROLL_PTR` 换成新的。这样任何时刻的记录都指向一个完整的旧版本，读者在并发下也不会看到「新 trx_id 配旧链」的错位。最后 `btr_cur_update_in_place_log()` 把这次修改写进 redo。

## Consistent Reads

一致性读指 InnoDB 用多版本给查询提供「某一时刻的数据库快照」：它看得见那个时刻之前已提交的修改，看不见之后提交的或未提交的。

只有一条例外：**同一个事务内，本事务自己之前的语句所做的修改是可见的**。这条例外会造出一个著名的异常——如果你先更新了几行再 `SELECT`，你会看到被更新行的最新版本，同时看到其他行的旧版本。若此时别的会话也在改同一张表，你就可能看到一个「数据库里从未存在过」的状态。

快照的建立规则：

- `REPEATABLE READ`（默认）：事务内所有一致性读共用第一个一致性读建立的快照。想要更新的画面，提交当前事务再开新事务。
- `READ COMMITTED`：每条一致性读都建立并读取自己的新快照。

一致性读**不加任何锁**，所以它读的时候别的会话可以自由修改这些表。

**快照只对 `SELECT` 生效，对 `DML` 不生效**。这条边界常被误解为 bug：一个 `REPEATABLE READ` 事务里 `SELECT` 明明查不到某行（因为它是别的事务在本事务建立快照之后插入的），但本事务的 `UPDATE` / `DELETE` 却能改到它——因为 DML 走的是「当前读」，先取最新版本再加锁。改完之后，这些改动对本事务反而变得可见。

这也就是 `REPEATABLE READ` 下仍然需要 next-key lock 的原因：MVCC 只挡住了「读」，挡不住「写读」——`UPDATE ... WHERE` 这种语句必须锁住它扫过的间隙，否则别的事务可以在间隙里插入新行，让同一事务的两次相同查询得到不同的行数（幻读）。锁与间隙的细节见 [Locks](/docs/CS/DB/MySQL/lock.md)。

## Multi-Versioning and Secondary Indexes

InnoDB 对二级索引的多版本处理和聚簇索引不一样，根因是二级索引没有隐藏系统列：

- 聚簇索引记录**原地更新**，隐藏列指向 undo 记录，旧版本由此重建。
- 二级索引记录**不含隐藏系统列**，也不做原地更新。索引列被改时，旧记录先被 delete-mark，再插入新记录，旧记录等 purge 收拾。

于是二级索引上不存在「自己判定可见性」这回事，它只有两条出路：

| 情况 | InnoDB 的动作 | 后果 |
| :--- | :--- | :--- |
| 二级索引记录被 delete-mark，或所在页被更新的事务改过 | 回聚簇索引查 `DB_TRX_ID`，必要时沿 undo 取旧版本 | **覆盖索引失效**，必须回表 |
| 页没被新事务碰过、记录也没被标记 | 直接用索引里的值返回 | 覆盖索引仍然有效 |

第二条判断依赖页头里的 `PAGE_MAX_TRX_ID`（本页上最大的事务 ID）：它比读事务的视图更新，说明这页可能被看不见的事务改过，必须回表确认。

ICP 打开时的分支更细：如果 `WHERE` 里有一部分条件只用索引列就能判，服务层会把它下推给引擎，引擎先用索引判断——

- 一条都不匹配 → 直接跳过，**不必回表**。
- 有匹配（哪怕匹配到的是 delete-mark 的记录）→ 仍要回聚簇索引确认可见性。

所以 ICP 在二级索引上省下的是「不匹配行」的回表，而不是全部回表。ICP 的适用边界见 [Optimization](/docs/CS/DB/MySQL/Optimization.md?id=index-condition-pushdown-optimization)。

## Locking Reads

锁读是「读的同时加锁」，属于当前读而不是快照读：`SELECT ... FOR UPDATE` 加排他锁，`SELECT ... FOR SHARE` 加共享锁（8.0.1 起取代 `LOCK IN SHARE MODE`，旧写法仍兼容）。

它和一致性读的区别不在语法而在可见性：锁读**总能看到最新已提交版本**，并且会锁住它读到的行（以及 `REPEATABLE READ` 下的间隙）。

三个使用边界：

- 只有在关闭自动提交（显式事务）时锁读才有意义——单语句隐式事务里锁立刻释放。
- 只读事务里不能对普通表做锁读。
- 锁读可能死锁，取决于隔离级别与加锁顺序；外层的锁读子句不会锁住子查询里的表。

## Links

- [Transaction](/docs/CS/DB/MySQL/Transaction.md)
- [Undo Log](/docs/CS/DB/MySQL/undolog.md)
- [Locks](/docs/CS/DB/MySQL/lock.md)
- [Index](/docs/CS/DB/MySQL/Index.md)
- [InnoDB](/docs/CS/DB/MySQL/InnoDB.md)
- [PostgreSQL MVCC](/docs/CS/DB/PostgreSQL/MVCC.md)

## References

1. [MySQL 9.7 Reference Manual: InnoDB Multi-Versioning](https://dev.mysql.com/doc/refman/9.7/en/innodb-multi-versioning.html)
2. [MySQL 9.7 Reference Manual: Consistent Nonlocking Reads](https://dev.mysql.com/doc/refman/9.7/en/innodb-consistent-read.html)
3. [MySQL 9.7 Reference Manual: Locking Reads](https://dev.mysql.com/doc/refman/9.7/en/innodb-locking-reads.html)
4. [MySQL 9.7 Reference Manual: Transaction Isolation Levels](https://dev.mysql.com/doc/refman/9.7/en/innodb-transaction-isolation-levels.html)
