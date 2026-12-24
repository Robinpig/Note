## Introduction

PG 支持六类索引访问方法，但线上绝大多数问题只出在 B-Tree 上：**页填多满**（`fillfactor`）、**重复键怎么存**（去重 posting list）、**建索引为什么留下一张废索引**（CIC 的三阶段与 `indisvalid`）、**膨胀了怎么修**（`REINDEX CONCURRENTLY`）。

本文按"结构 → 填充 → 去重 → 在线建 → 膨胀度量"讲 B-Tree，再给 GIN / GiST / BRIN 的组织与写入路径。只记"哪种索引适合哪种查询"会漏掉一半——决定并发、膨胀与查询代价的是**插入时的行为**。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（`REL_18_STABLE`，实测镜像 18.6） |
| 实测环境 | 50000 行表 `big(id, low)`，`low` 只有 10 个不同值；`pageinspect` + `pgstattuple` |
| 核实日期 | 2026-12-22 |

## Index Types

| 索引 | 默认 | 适合场景 |
| :--- | :--- | :--- |
| B-Tree | ✅ 默认 | 范围查询、排序、等值匹配；几乎所有 OLTP 场景 |
| Hash | 否 | 仅等值；PG 10 起写 WAL，但仍极少使用 |
| GiST | 否 | 几何、IP、范围、全文、hstore |
| SP-GiST | 否 | 大稀疏空间、电话号码、带前缀的字符串 |
| GIN | 否 | JSONB、数组、tsvector（倒排索引） |
| BRIN | 否 | 时序、地理大表（块级摘要） |

> [!NOTE]
>
> Hash 索引在 PG 10 前不写 WAL（崩溃后必须 `REINDEX`），10 起补上，但除"纯等值"外仍不如 B-Tree 通用，几乎不推荐新建。

## B-Tree Access Method

`src/backend/access/nbtree/`：`nbtinsert.c`（插入与分裂）、`nbtsplitloc.c`（选分裂点）、`nbtpage.c`（页管理）、`nbtsearch.c`（查找）、`nbtutils.c`（比较与去重）。

页分三种：**meta page**（第 0 页，记 root、level、`allequalimage`）、**internal page**（pivot 元组 + 下探指针）、**leaf page**（键 + heap TID）。它是 Lehman & Yao 的 B-Link 变体：读不加锁、分裂只锁相邻页，右兄弟指针让并发扫描不必回溯父节点（见 [B-Link Tree](/docs/CS/Algorithms/tree/B_Link_Tree.md)）。

B-Tree 的膨胀与别的索引不同——**页数变多，而不是密度变小**。因为分裂总是把页一分为二，单个页仍然保持较高填充率，多出来的空间体现在"页多了"：

```text
-- 5 万行表反复 DELETE/INSERT 制造版本churn 后
 phase  |  size   | leaf_pages | avg_leaf_density
--------+---------+------------+------------------
 before | 1768 kB |        219 |            89.87
 after  | 1408 kB |        174 |            89.54   ← REINDEX CONCURRENTLY 之后
```

密度几乎没变（89.87% → 89.54%），但叶页从 219 降到 174，文件从 1768 kB 降到 1408 kB。所以**用"平均密度"判断索引是否膨胀会误判**，要看 `leaf_pages` 与表行数的比例是否合理。

<div style="text-align: center;">

![index-btree-split](./img/index-btree-split.svg)

</div>

<p style="text-align: center;">图 1. index-btree-split：B-Tree 的三种页与一次分裂。meta 页记 root 与 level，internal 页存 pivot 与下探指针，leaf 页存键加 heap TID 并用右兄弟指针串起来；分裂把一页劈成两页（各留约一半空位，父页多一个 pivot），所以膨胀体现为叶页变多而密度几乎不变。</p>

## Fillfactor on Index Pages

索引页默认 `fillfactor = 90`（heap 是 100），留 10% 给新键插入，避免插入即分裂。把它调到 50 的实测对比（5 万行、唯一递增键）：

| 设置 | 叶页数 | `avg_leaf_density` | 索引大小 |
| :--- | :--- | :--- | :--- |
| `fillfactor = 100` | 137 | 89.78% | 1112 kB |
| `fillfactor = 50` | 248 | 49.71% | 2000 kB |

`fillfactor = 100` 时密度也只有 89.78%，不是 100%——因为 B-Tree 分裂是"一分为二"，天然留下约 10% 的空隙，且最后一个叶页总是不满的。

什么时候该降：**索引键随机插入**（UUID、随机字符串）时，默认填充率会导致频繁分裂与页内碎片；降到 70–80 可以显著减少分裂。什么时候不该降：**递增键**（自增 ID、时间戳）只会往最右页追加，降 fillfactor 纯属浪费一倍空间。

## Deduplication

PG 13 起，非唯一 B-Tree 会把**重复键合并成 posting list**：一个物理索引元组里放一个键 + 一串 heap TID。这不是可选项，而是默认行为（`deduplicate_items = on`）。

同一份数据（5 万行、`low` 只有 10 个不同值）建两个索引：

| 索引 | 大小 | 第 1 页条目数 | 条目形态 |
| :--- | :--- | :--- | :--- |
| 默认（去重开） | **360 kB** | 10 条 | 9 条 posting list，`itemlen = 808` |
| `deduplicate_items = off` | 1112 kB | 367 条 | 全部普通元组，`itemlen = 16` |

用 `pageinspect` 能直接看到 posting list：

```text
 itemoffset | itemlen |   htid   | dead | posting
------------+---------+----------+------+---------
          1 |      24 | (52,128) |      | f        ← 高键（high key）
          2 |     808 | (0,10)   | f    | t        ← 一个键 + 上百个 TID
          3 |     808 | (5,200)  | f    | t
```

`tids` 列非空即为 posting list。体积差 3 倍，原因就是 367 个 16 字节的小元组被压成 9 个大元组——省下的是每个元组的固定头与对齐填充。

去重是**惰性**的（`src/backend/access/nbtree/README`）：

```text
Deduplication alters the physical representation of
tuples without changing the logical contents of the index, and without
adding overhead to read queries.  Non-pivot tuples are merged together
into a single physical tuple with a posting list (a simple array of heap
TIDs with the standard item pointer format).  Deduplication is always
applied lazily, at the point where it would otherwise be necessary to
perform a page split.  It occurs only when LP_DEAD items have been
removed, as our last line of defense against splitting a leaf page
(bottom-up index deletion may be attempted first, as our second last line
of defense).
```

三个实践含义：

- **去重不增加读开销**：posting list 在扫描时展开成 TID，查询计划不变。
- **去重只在"要分裂"时才发生**：所以刚建好的索引和跑了很久的索引，物理布局可能完全不同；`REINDEX` 会重新走一遍分裂，密度可能反而下降。
- **唯一索引的去重目的不同**：不是省空间（唯一索引本来就不该有重复），而是"把 UPDATE 产生的临时重复版本压住，避免为了一瞬间的重复而分裂页"。所以唯一索引只在"插入时恰好看到页内已有重复"才尝试去重。

<div style="text-align: center;">

![index-dedup-posting](./img/index-dedup-posting.svg)

</div>

<p style="text-align: center;">图 2. index-dedup-posting：去重前后同一页的布局。关闭时 367 个 16 字节元组、实测 1112 kB；开启后 9 个 posting list、每条约 808 字节、实测 360 kB。去重是惰性的——只在“页要分裂且已清 LP_DEAD”时才发生，它只改页内布局，不改对外语义。</p>

## Index-Only Scan

Index-Only Scan 成立需两个条件同时满足：查询列都在索引中（含 `INCLUDE`），且目标页在 **VM** 里被标为 all-visible——否则仍要回表确认可见性。

因此"索引明明覆盖了查询，`EXPLAIN` 却还是 `Heap Fetches: N`"几乎总是 VM 的问题：autovacuum 落后、或表刚被大量更新。规划器看到的正是 `pg_class.relallvisible / relpages`（`allvisfrac`），它直接进入代价估算，衔接见 [Query](/docs/CS/DB/PostgreSQL/Query.md)。

## Building Indexes Without Blocking

普通 `CREATE INDEX` 拿 `SHARE` 锁，阻塞所有写；`CREATE INDEX CONCURRENTLY` 只拿 `SHARE UPDATE EXCLUSIVE`，不阻塞读写，代价是**跑三遍**（`src/backend/commands/indexcmds.c`）：

```text
 * For a concurrent build, it's important to make the catalog entries
 * visible to other transactions before we start to build the index. That
 * will prevent them from making incompatible HOT updates.  The new index
 * will be marked not indisready and not indisvalid, so that no one else
 * tries to either insert into it or use it for queries.
 *
 * We must commit our current transaction so that the index becomes
 * visible; then start another.  Note that all the data structures we just
 * built are lost in the commit.  The only data we keep past here are the
 * relation IDs.
```

三阶段与对应的目录状态：

| 阶段 | 做什么 | `indisready` | `indisvalid` |
| :--- | :--- | :--- | :--- |
| 1. 建目录项并提交 | 让其他事务看见这张索引（此时不能写、不能用） | f | f |
| 2. 第一次全表扫描 | 建出索引内容，提交后置 `indisready` → 新事务开始维护它 | t | f |
| 3. 第二次扫描 + 校验 | 等所有持有旧快照的事务结束，补齐期间漏掉的行，置 `indisvalid` | t | t |

**失败时的三种状态就是排查入口**。实测在一个有重复值的表上建唯一索引：

```text
ERROR:  could not create unique index "dup_v"
DETAIL:  Key (v)=(1) is duplicated.

  idx  | indisvalid | indisready | indislive
-------+------------+------------+-----------
 dup_v | f          | f          | t
```

`indislive = t` 说明**索引对象还在、文件还在、占空间**；`indisvalid = f` 说明规划器不会用它；`indisready = f` 说明连写入都不维护它——它就是一张纯粹的废文件，只能 `DROP INDEX CONCURRENTLY` 清掉。

更要小心的是 `REINDEX CONCURRENTLY` 的失败残留。它在后台会另建一张 `原名_ccnew` 的索引（名字由 `ChooseRelationName(..., "ccnew", ...)` 生成）：

```text
-- 数据还有重复时执行 REINDEX INDEX CONCURRENTLY
ERROR:  could not create unique index "dup_v_ccnew"
DETAIL:  Key (v)=(1) is duplicated.

     idx     | indisvalid | indisready
-------------+------------+------------
 dup_v       | f          | f
 dup_v_ccnew | f          | f          ← 残留的垃圾索引

-- 修掉重复数据、再跑一次成功后
     idx     | indisvalid | indisready
-------------+------------+------------
 dup_v_ccnew | f          | f          ← 仍然残留
 dup_v       | t          | t
```

**成功的 `REINDEX CONCURRENTLY` 不会顺手清理上一次失败的 `_ccnew`**。所以线上做完并发重建，必须再查一遍 `pg_index`：

```sql
SELECT c.relname, i.indisvalid, i.indisready, pg_size_pretty(pg_relation_size(c.oid))
  FROM pg_index i JOIN pg_class c ON c.oid = i.indexrelid
 WHERE NOT i.indisvalid
 ORDER BY pg_relation_size(c.oid) DESC;
```

`indisvalid = false` 的索引还有一个副作用：**`pg_dump` 只导出 `indisvalid AND indisready` 都为真的索引**（分区表的父索引例外），所以恢复出来的库会静默少掉这张索引，等到上线才发现查询变慢。

## Measuring Bloat

`pgstattuple` 的 `pgstatindex()` 是唯一能直接给出叶页密度与碎片率的工具：

```sql
SELECT tree_level, leaf_pages, empty_pages, deleted_pages,
       avg_leaf_density, leaf_fragmentation
  FROM pgstatindex('big_id_100');
```

| 指标 | 含义 | 判读 |
| :--- | :--- | :--- |
| `leaf_pages` | 叶页数 | 与"行数 / 每页容纳数"比较，偏大即膨胀 |
| `empty_pages` | 完全空的页 | 大量空页是"删了没重建"的典型信号 |
| `deleted_pages` | 已回收待复用的页 | VACUUM 之后应回落 |
| `avg_leaf_density` | 平均填充率 | 单看它不够，B-Tree 膨胀表现为页多 |
| `leaf_fragmentation` | 逻辑顺序与物理顺序的偏离 | 大于 0 说明范围扫描要跳页 |

判断要不要重建，用"期望页数"对照：5 万行、每页约容纳 360 个 TID（`fillfactor = 100`）时约 137 页；实测 219 页即为约 60% 的膨胀。

## GIN Access Method

GIN 是倒排索引：键（元素）→ posting list（命中该元素的堆行 TID 列表）。`src/backend/access/gin/` 里两块结构分开存——entry tree 是一棵 B-Tree 存"键 → posting 位置"，posting 本身按 TID 有序（小到能塞进一个 page 时退化成 posting list）。

最特殊的是 **fastupdate**（默认 `ON`）：新条目先不改进 entry tree，而是追加到 metapage 指向的 **pending list**：

```c
/* src/backend/access/gin/ginfast.c（节选） */
    metabuffer = ReadBuffer(index, GIN_METAPAGE_BLKNO);
    metapage = BufferGetPage(metabuffer);

    /*
     * An insertion to the pending list could logically belong anywhere in the
     * tree, so it conflicts with all serializable scans.  All scans acquire a
     * predicate lock on the metabuffer to represent that.  Therefore we'll
     * check for conflicts in, but not until we have the page locked and are
     * ready to modify the page.
     */

    if (collector->sumsize + collector->ntuples * sizeof(ItemIdData) > GinListPageSize)
    {
        /*
         * Total size is greater than one page => make sublist
         */
        separateList = true;
    }
```

代价模型很直观：

| 状态 | 写 | 读 |
| :--- | :--- | :--- |
| 全在 pending list | 只追加，极快 | 要先顺序扫 pending list，再查树 |
| 已合并进 entry tree | 慢（要定位并改 posting） | 快，只走树 |

合并由 `ginInsertCleanup` 完成，触发条件是 pending list 超过 `gin_pending_list_limit`（默认 4 MB，可按索引覆盖）、VACUUM、或显式 `gin_clean_pending_list()`。所以"批量导入后第一次查询很慢"通常不是统计问题，而是几万个 pending 条目正等着被扫。关闭 `fastupdate` 把合并成本摊到每次插入，适合读多写少且要求延迟稳定的场景。

## GiST Access Method

GiST 是一棵平衡树，但节点上存的不是"键"，而是**能覆盖其子树的谓词**（bounding box、范围、前缀）。它把"比较"换成五个回调：`consistent`（谓词能否匹配查询）、`union`（子树谓词合并）、`penalty`（新条目插到哪棵子树代价最小）、`picksplit`（怎么分裂）、`same`（谓词是否等价）。

插入时逐层选"扩张代价最小"的孩子：

```c
/* src/backend/access/gist/gist.c（节选） */
        if (!GistPageIsLeaf(stack->page))
        {
            /*
             * This is an internal page so continue to walk down the tree.
             * Find the child node that has the minimum insertion penalty.
             */
            BlockNumber childblkno;
            IndexTuple  newtup;
            GISTInsertStack *item;
            OffsetNumber downlinkoffnum;

            downlinkoffnum = gistchoose(state.r, stack->page, itup, giststate);
```

与 B-Tree 的本质差别：子树谓词**允许重叠**，一次查询可能命中多个分支，扫描因此是"多路下探 + 对每个候选 Recheck"。KNN（`ORDER BY geom <-> point`）也靠这套机制：`<->` 提供距离函数，索引按距离有序返回，不需要全表排序。

## BRIN Access Method

BRIN 不存行，存**块范围的摘要**。默认每 128 个堆页（`pages_per_range = 128`）一条索引项，通常是该范围内的 `min`/`max`：

```c
/* src/backend/access/brin/brin.c（节选） */
    bool        autosummarize = BrinGetAutoSummarize(idxRel);

    /*
     * If first time through in this statement, initialize the insert state
     * that we keep for all the inserts in the command.
     */
    if (!bistate)
        bistate = initialize_brin_insertstate(idxRel, indexInfo);

    revmap = bistate->bis_rmAccess;
    bdesc = bistate->bis_desc;
    pagesPerRange = bistate->bis_pages_per_range;

    /*
     * origHeapBlk is the block number where the insertion occurred.  heapBlk
     * is the first block in the corresponding page range.
     */
    origHeapBlk = ItemPointerGetBlockNumber(heaptid);
    heapBlk = (origHeapBlk / pagesPerRange) * pagesPerRange;
```

一条 BRIN 索引项覆盖一个范围，靠 **revmap**（reverse map）把"堆块 → 摘要元组"的映射存下来，插入时先由 `heapBlk` 定位 revmap 项，再更新摘要。

| 参数 | 默认 | 含义 |
| :--- | :--- | :--- |
| `pages_per_range` | 128 | 范围越小越精确、索引越大；时序表常调到 32–64 |
| `autosummarize` | `off` | 打开后，插入落到下一个范围首块时自动触发上一范围摘要，避免新块长期无摘要 |

BRIN 的收益完全建立在**物理顺序与逻辑顺序强相关**上。`correlation` 接近 1 时，`WHERE created_at > now() - interval '1 day'` 只需读少数摘要；一旦表被反复更新打乱或按随机键写入，摘要范围互相重叠，扫描退化到接近全表。

## Choosing Between the Four

| 维度 | B-Tree | GIN | GiST | BRIN |
| :--- | :--- | :--- | :--- | :--- |
| 索引项粒度 | 行 | 元素（可多值） | 行（谓词） | 块范围 |
| 读放大 | 最低 | 中（pending list / 多值） | 中（分支重叠 + Recheck） | 取决于相关性 |
| 写放大 | 中 | 高（合并）或极低（fastupdate） | 中 | 极低 |
| 体积 | 中（去重后显著变小） | 大 | 中 | 极小（表的千分之一量级） |
| 典型场景 | 等值、范围、排序 | JSONB、数组、全文 | 几何、范围、KNN | 时序、追加写大表 |

## Unused and Duplicate Indexes

`pg_stat_user_indexes` 的 `idx_scan` 从实例启动累计，长期为 0 就是候选删除对象：

```sql
SELECT relname, indexrelid::regclass AS idx, idx_scan,
       pg_size_pretty(pg_relation_size(indexrelid)) AS size
  FROM pg_stat_user_indexes
 WHERE idx_scan = 0 AND NOT indisunique
 ORDER BY pg_relation_size(indexrelid) DESC;
```

两个注意点：**统计自上次 reset 起累计**（`pg_stat_reset()` 之后会归零，别在刚重启的实例上做判断）；**唯一索引与主键即便 `idx_scan = 0` 也不能删**，它们在承担约束。

前缀重复的索引（`(a)` 与 `(a,b)` 同时存在）也算冗余：`(a)` 能被 `(a,b)` 覆盖，但**顺序敏感的排序**仍可能需要前者，删前先看 `pg_stat_user_indexes` 的扫描次数。

## Maintenance

| 操作 | 锁 | 用途 |
| :--- | :--- | :--- |
| `REINDEX INDEX` | `ACCESS EXCLUSIVE` | 最快，但整表阻塞，仅维护窗口可用 |
| `REINDEX INDEX CONCURRENTLY` | `SHARE UPDATE EXCLUSIVE` | 在线重建，慢，可能留下 `_ccnew` |
| `CREATE INDEX CONCURRENTLY` | `SHARE UPDATE EXCLUSIVE` | 在线新建，失败留 `indisvalid = false` |
| `DROP INDEX CONCURRENTLY` | `SHARE UPDATE EXCLUSIVE` | 在线删除，避免锁表 |

`REINDEX CONCURRENTLY` 的边界（都实测过）：

- **不能跑在事务块里**，只能单条执行。
- **`EXCLUDE` 约束的索引会被跳过**：`WARNING: cannot reindex exclusion constraint index "public.ex_box_excl" concurrently, skipping`，随后 `NOTICE: table "ex" has no indexes that can be reindexed concurrently`——不报错，但也没做事，容易被忽略。
- **分区表整体重建是支持的**：`REINDEX TABLE CONCURRENTLY pt` 直接跑通，不需要逐分区手工执行。

## Common Pitfalls

1. **用 `avg_leaf_density` 判断膨胀**：B-Tree 膨胀表现为页数增加，密度往往仍接近 90%。
2. **CIC 失败后不管**：`indisvalid = false` 的索引占空间、被 `pg_dump` 跳过、恢复后静默缺失。
3. **`REINDEX CONCURRENTLY` 失败后不清理 `_ccnew`**：成功的重建不会删掉上次的残留。
4. **在递增键上把 `fillfactor` 调低**：只往最右页追加，纯浪费空间。
5. **给随机键用默认 `fillfactor`**：UUID 主键会频繁分裂，适当降到 70–80 更稳。
6. **以为索引覆盖查询就一定走 Index-Only Scan**：VM 不干净时仍回表，看 `Heap Fetches`。
7. **删 `idx_scan = 0` 的唯一索引**：它承担约束，不是可选项。
8. **在刚 `pg_stat_reset()` 的实例上清索引**：统计还没攒够，判断会错。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Storage](/docs/CS/DB/PostgreSQL/Storage.md)
- [Query](/docs/CS/DB/PostgreSQL/Query.md)
- [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)
- [MySQL Index](/docs/CS/DB/MySQL/Index.md)

## References

1. [PostgreSQL 官方文档: Indexes](https://www.postgresql.org/docs/18/indexes.html)
2. [PostgreSQL 官方文档: CREATE INDEX](https://www.postgresql.org/docs/18/sql-createindex.html)
3. [PostgreSQL 官方文档: GIN](https://www.postgresql.org/docs/18/gin.html)
4. [源码: `src/backend/access/nbtree/README`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/access/nbtree/README)
5. [源码: `src/backend/commands/indexcmds.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/commands/indexcmds.c)
6. [源码: `src/backend/access/gin/ginfast.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/access/gin/ginfast.c)
