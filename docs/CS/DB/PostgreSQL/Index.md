## Introduction

PG 在 Heap 之上支持六类索引访问方法，每种针对不同的数据分布与查询模式。本文覆盖索引类型对比、创建最佳实践，以及 B-Tree、GIN、GiST、BRIN 四种 AM 的物理组织与写入路径——插入时的行为决定了并发、膨胀与查询代价，只记"哪种索引适合哪种查询"会漏掉一半。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18.7（`REL_18_STABLE`） |
| 核实日期 | 2026-12-20 |

## Index Types

| 索引 | 默认 | 适合场景 |
| :--- | :--- | :--- |
| B-Tree | ✅ 默认 | 范围查询、排序、等值匹配；几乎所有 OLTP 场景 |
| Hash | 否 | 仅等值；PG 10 起 WAL 可记，但仍极少使用 |
| GiST | 否 | 几何、IP、范围、全文搜索、hstore |
| SP-GiST | 否 | 大稀疏空间、电话号码、IP |
| GIN | 否 | JSONB、数组、tsvector（倒排索引） |
| BRIN | 否 | 时序、地理大表（块级摘要） |

> [!NOTE]
>
> Hash 索引在 PG 10 前不写 WAL（崩溃后需 REINDEX），10 起补上，但除"纯等值"外仍不如 B-Tree 通用，几乎不推荐新建。

## Creation Best Practices

```sql
-- 复合索引：等值在前、范围在后
CREATE INDEX idx_orders_tenant_status_created
  ON orders (tenant_id, status, created_at DESC);

-- 部分索引：过滤活跃订单
CREATE INDEX idx_orders_open ON orders (created_at)
  WHERE status = 'OPEN';

-- 表达式索引
CREATE INDEX idx_users_lower_email ON users (lower(email));

-- 包含列（Index-Only Scan）
CREATE INDEX idx_orders_tenant_id ON orders (tenant_id) INCLUDE (status, created_at);

-- GIN 加速 JSONB 查询
CREATE INDEX idx_orders_attrs_gin ON orders USING GIN (attrs jsonb_path_ops);
```

### Index-Only Scan

Index-Only Scan 成立需满足：查询列都在索引中（含 `INCLUDE`），且目标页在 **VM（Visibility Map）** 中标记全部可见——否则仍需回表查堆可见性。因此落后 autovacuum（VM 不准）会直接让 index-only scan 退化为普通 index scan。

规划器看到的正是这个"全可见页占比"（`allvisfrac`），它直接进入 index-only 路径的代价估算；VM 与代价的衔接见 [Query](/docs/CS/DB/PostgreSQL/Query.md)。

## B-Tree Access Method

`src/backend/access/nbtree/`：

- `nbtinsert.c` / `nbtsplitloc.c` / `nbtpage.c` / `nbtsearch.c`
- 物理页结构：Meta Page / Internal Page / Leaf Page
- 高效删除：标记 `LP_DEAD`；空间在 VACUUM 时回收

B-Tree 是 Lehman & Yao 的 B-Link 变体（高并发下无锁读、分裂只锁相邻页），与经典的 B+Tree 略有差异（见 [B-Link Tree](/docs/CS/Algorithms/tree/B_Link_Tree.md)）。

## GIN Access Method

GIN 是倒排索引：键（元素）→ posting list（命中该元素的堆行 TID 列表）。`src/backend/access/gin/` 里两块结构分开存——entry tree 是一棵 B-Tree 存"键 → posting 位置"，posting 本身是一棵按 TID 有序的树（或小到能塞进一个 page 时退化成 posting list）。

它最特殊的地方是 **fastupdate**（默认 `ON`）：新条目先不改进 entry tree，而是追加到 metapage 指向的 **pending list**：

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

这条路径的代价模型很直观：

| 状态 | 写 | 读 |
| :--- | :--- | :--- |
| 全在 pending list | 只追加，极快 | 要先顺序扫 pending list，再查树 |
| 已合并进 entry tree | 慢（要定位并改 posting） | 快，只走树 |

合并由 `ginInsertCleanup` 完成，触发条件是 pending list 超过 `gin_pending_list_limit`（默认 4MB，可按索引覆盖）、VACUUM、或显式 `gin_clean_pending_list()`。所以"批量导入后第一次查询很慢"通常不是统计问题，而是几万个 pending 条目正等着被扫。关闭 `fastupdate` 会把合并成本摊到每次插入上，适合读多写少且要求延迟稳定的场景。

## GiST Access Method

GiST 是一棵平衡树，但节点上存的不是"键"，而是一个**能覆盖其子树的谓词**（bounding box、范围、前缀）。它把"比较"换成了五个回调：`consistent`（这个谓词能匹配查询吗）、`union`（子树谓词合并）、`penalty`（新条目插到哪个子树代价最小）、`picksplit`（怎么分裂）、`same`（谓词是否等价）。

插入时逐层选择"扩张代价最小"的孩子：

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

与 B-Tree 的本质差别：GiST 的子树谓词**允许重叠**，一次查询可能命中多个分支，索引扫描因此是"多路下探 + 对每个候选做 Recheck"。KNN（`ORDER BY geom <-> point`）也是靠这套机制实现的：`<->` 提供一个距离函数，索引按距离有序返回，不需要全表排序。

## BRIN Access Method

BRIN 不存行，存**块范围的摘要**。默认每 128 个堆页（`pages_per_range = 128`）算一条索引项，通常是该范围内 `min`/`max`：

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

一条 BRIN 索引项要覆盖一个范围，靠的是 **revmap**（reverse map）把"堆块 → 摘要元组"的映射存下来，插入时先由 `heapBlk` 定位 revmap 项，再更新摘要元组。

两个参数决定它能不能用：

| 参数 | 默认 | 含义 |
| :--- | :--- | :--- |
| `pages_per_range` | 128 | 范围越小越精确、索引越大；时序表常调到 32–64 |
| `autosummarize` | `off` | 打开后，插入落到下一个范围的首块时自动触发上一范围的摘要（后台请求），避免新块一直无摘要 |

BRIN 的收益完全建立在**物理顺序与逻辑顺序强相关**上（写入即时间序）。`correlation` 接近 1 时，一条 `WHERE created_at > now() - interval '1 day'` 只需读少数几个摘要就能排除绝大部分块；一旦表被反复更新打乱或按随机键写入，摘要范围会互相重叠，扫描退化到接近全表。

## Choosing Between the Four

| 维度 | B-Tree | GIN | GiST | BRIN |
| :--- | :--- | :--- | :--- | :--- |
| 索引项粒度 | 行 | 元素（可多值） | 行（谓词） | 块范围 |
| 读放大 | 最低 | 中（pending list / 多值） | 中（分支重叠 + Recheck） | 取决于相关性 |
| 写放大 | 中 | 高（合并）或极低（fastupdate） | 中 | 极低 |
| 体积 | 中 | 大 | 中 | 极小（约为表的千分之一量级） |
| 典型场景 | 等值、范围、排序 | JSONB、数组、全文 | 几何、范围、KNN | 时序、追加写大表 |

## Maintenance

- `REINDEX CONCURRENTLY`：在线重建索引，不阻塞读写（普通 `REINDEX` 会拿 `ACCESS EXCLUSIVE`）
- `CREATE INDEX CONCURRENTLY`：建索引不阻塞写入
- BRIN 的摘要过期后不会自动修复，`brin_summarize_new_values()` 与 VACUUM 负责补摘要

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [PostgreSQL Internals](/docs/CS/DB/PostgreSQL/Internals.md)
- [Storage](/docs/CS/DB/PostgreSQL/Storage.md)
- [MVCC](/docs/CS/DB/PostgreSQL/MVCC.md)
- [MySQL Index](/docs/CS/DB/MySQL/Index.md)

## References

1. [PostgreSQL 官方文档: Indexes](https://www.postgresql.org/docs/current/indexes.html)
2. [PostgreSQL 官方文档: B-Tree](https://www.postgresql.org/docs/current/btree.html)
3. [PostgreSQL 官方文档: GIN](https://www.postgresql.org/docs/18/gin.html)
4. [PostgreSQL 官方文档: GiST](https://www.postgresql.org/docs/18/gist.html)
5. [PostgreSQL 官方文档: BRIN](https://www.postgresql.org/docs/18/brin.html)
6. [PostgreSQL 官方文档: CREATE INDEX](https://www.postgresql.org/docs/18/sql-createindex.html)
