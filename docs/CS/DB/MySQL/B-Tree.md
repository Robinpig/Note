## Introduction

这一页讲的是 InnoDB B-tree 的**并发控制**，不是 B+Tree 的数据结构本身（那部分在 [Index](/docs/CS/DB/MySQL/Index.md)）。问题只有一个：多个线程同时读写同一棵树时，用什么样的 latch 才能既保证结构正确、又不把并发压死。

InnoDB 的答案在十年里改过三次：5.6 用「整棵 index 一把 X」，5.7 引入 SX latch 与 non-leaf page latch 做 latch coupling + SMO 子树锁，8.0 之后把读路径彻底改成逐层下交。理解这条演进线，才能看懂今天那些看起来别扭的常量与断言。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 源码核实基线 | tag `mysql-9.7.2`（`storage/innobase/include/dict0mem.h`、`include/btr0btr.h`、`btr/btr0cur.cc`） |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10） |

## Mental Model

![图 1. 一次点查与一次 SMO：读法自上而下——左列点查靠 latch coupling 逐层把手上的 S 交给下一层，右列 SMO 要整棵索引的 X/SX，两列对照才能看出「读为什么便宜、改为什么贵」](img/mysql-btree-latch.svg)

图 1. 点查与 SMO 的 latch 路径：左边读路径逐层下交、右边结构修改仍要整棵 index 的 X 或 SX。

先说清两组容易混的概念：

| 概念 | 生命周期 | 在 B-tree 里的角色 |
| :--- | :--- | :--- |
| lock（事务锁） | 到事务提交才释放 | 行级读写互斥，属于事务系统，见 [lock](/docs/CS/DB/MySQL/lock.md) |
| latch（物理锁） | 只在访问共享结构期间持有，用完立刻放 | 保护页内容与树结构，不参与事务语义 |

latch 有两种载体、三种模式：

| 载体 | 保护范围 | 代码位置 |
| :--- | :--- | :--- |
| index latch | 整棵树的上层（root 附近几层） | `dict_index_t::lock` |
| page latch | 单个 page 的内容 | `buf_block_t` 里的 `rw_lock` |

| 模式 | 与 S 冲突 | 与 X 冲突 | 与 SX 冲突 | 语义 |
| :--- | :--- | :--- | :--- | :--- |
| S | 否 | 是 | 否 | 只读 |
| X | 是 | 是 | 是 | 读并改 |
| SX | 否 | 是 | 是 | **有意改，但还没开始改** |

SX 是 InnoDB 的关键发明：它让「我准备修改这棵树的结构」和「我正在修改」分开，前者仍允许别人读，后者才独占。

## The 5.6 Implementation

5.6 的规则可以压成两条：

| 请求 | 加锁过程 |
| :--- | :--- |
| 查询 | 先在 index 上加 S，沿树找到 leaf，再给 leaf page 加 S，然后放开 index |
| 修改 leaf | 先在 index 上加 S，找到 leaf 后给 leaf page 加 X，放开 index |
| 修改会引发结构变化 | 升级为悲观插入：重新遍历，给 **index 加 X**，从头走到目标页再改 |

第三种情况就是性能悬崖的所在。走悲观路径时，整个 index 被 X 锁住，期间：

- 所有读请求都进不来，不只是要改的那条路径；
- 改一个页可能牵动父页，父页不在 buffer pool 里就要读盘，X 锁的持有时间被 IO 延迟放大；
- 树越深、表越大、buffer pool 越装不下，这段窗口越长。

于是有了那条流传很广的经验——「MySQL 大表越用越慢，要分区」。它的机制根源就是这个 index X latch：单表上的写并发无法线性扩展。还有一个被忽略的细节：5.6 只有 leaf page 有 page latch，non-leaf page 没有，所以上层的并发只能靠 index latch 兜住。

## The 5.7 Additions

5.7 只做了两件事，但都是结构性的：

**① 引入 SX latch（[WL#6363](https://dev.mysql.com/worklog/task/?id=6363)）**

悲观插入不再必须拿 index X，而是拿 index SX：SX 与 S 不冲突，所以插入过程中其它线程照样能读；SX 与 X、SX 冲突，所以同一时刻仍然只有一个线程在改结构。这一改把「写结构时读全停」变成「写结构时读继续」。

**② 引入 non-leaf page latch，实现 latch coupling**

从 root 往下走时，拿到子节点的 page latch 之后就放开父节点的，于是持锁范围从「整条路径」缩到「相邻两层」。这一步的前提是 non-leaf page 也要有 page latch，5.6 缺的正是它。

两件事合起来就是后来的两个术语：**latch coupling**（逐层交接）与 **SMO latch sub-tree**（结构修改只锁一棵子树）。

## SMO Sub-tree and Its Leftovers

方向是对的，但 InnoDB 的实现留了三个尾巴，它们直接决定了今天还能观察到的现象：

| 遗留问题 | 具体表现 | 后果 |
| :--- | :--- | :--- |
| 子树范围估不准 | SMO 下降时无法精确判断最小范围，为正确性宁可多锁；3–4 层的树很容易锁到 root | 实际效果有时退化回「锁整棵树」 |
| latch coupling 没做到只持两把 | SMO 可能改到 uncle 节点（左右指针），所以下降路径上的节点要一直保持 S latch，直到拿到 leaf 才统一释放 | 读线程持锁范围比设计更大 |
| 不允许 SMO 并发 | SMO 线程持 index SX，同一时刻只能有一个 | 高并发插入时 index latch 仍是瓶颈；若放开，多线程各拿多把 page latch，死锁避免规则会复杂到不可维护 |

第三条是根本性的：InnoDB 选择了「结构修改串行」，换来一套可证明的死锁避免规则。这个取舍一直保持到 9.7。

## The 8.0 Read Path

读路径在 8.0 定型，也是今天的行为：

1. 在 index 上加 S；
2. 沿搜索路径下探，途中遇到的 non-leaf page 都加 S；
3. 找到 leaf，给 leaf page 加 S；
4. 放开 index 的 S。

配合 latch coupling，第 2 步里每拿到下一层的 latch 就放开上一层的，所以读线程在任一时刻只持有少量 latch，读者之间几乎不排队。

## Current Implementation in MySQL 9.7

9.7 一句话概括：**`index->lock` 没有被删，`RW_SX_LATCH` 仍是它的核心用法，变的是「申请 latch 时能把意图说得多细」。**

### index lock Is Still There

`dict_index_t::lock` 位于 `include/dict0mem.h`：

```c++
  /** read-write lock protecting the upper levels of the index tree */
  rw_lock_t lock;
```

注释 `read-write lock protecting the upper levels of the index tree` 就是它的职责边界：**只保护上层（非叶子）节点**，叶子层由 page latch 负责。这也解释了为什么 5.6 时代「一次 SMO 锁住整棵树」在后来变得可以接受——真正长期被保护的只剩 root 附近几层。

`RW_SX_LATCH` 也仍在使用，例如 `include/btr0btr.h` 里 `btr_node_ptr_get_child()` 的 latch 类型默认值：

```c++
buf_block_t *btr_node_ptr_get_child(const rec_t *node_ptr, dict_index_t *index,
                                    const ulint *offsets, mtr_t *mtr,
                                    rw_lock_type_t type = RW_SX_LATCH);
```

沿树下探取子节点时默认就是 SX：既允许读者继续 S latch 上层，又排除掉其它 SMO 与整树 X。**SX 是 InnoDB 特有的「共享但排斥 SX 和 X」的意图锁**，5.7 之后并发能力的提升全部建立在这一点上。

### Intention Flags That Narrow The Latch Range

9.7 里可以把「我到底要干什么」直接编码进 latch_mode 的 flag（`include/btr0btr.h`），让被调方少加一把 latch：

```c++
/** In the case of BTR_SEARCH_LEAF or BTR_MODIFY_LEAF, the caller is
already holding an S latch on the index tree */
constexpr size_t BTR_ALREADY_S_LATCHED = 16384;

/** In the case of BTR_MODIFY_TREE, the caller specifies the intention
to insert record only. It is used to optimize block->lock range.*/
constexpr size_t BTR_LATCH_FOR_INSERT = 32768;

/** In the case of BTR_MODIFY_TREE, the caller specifies the intention
to delete record only. It is used to optimize block->lock range.*/
constexpr size_t BTR_LATCH_FOR_DELETE = 65536;
```

- `BTR_LATCH_FOR_INSERT` / `BTR_LATCH_FOR_DELETE`：走 `BTR_MODIFY_TREE` 时告诉被调方「我只插入」或「我只删除」，据此缩小叶子层的 `block->lock` 加锁范围——不必像过去那样为了正确性把左右兄弟一起 X latch。这正是针对上文「latch sub-tree 加锁范围过大」问题的修补。
- `BTR_ALREADY_S_LATCHED`：调用方已经持有 index 的 S latch 时用它跳过重复加锁，避免同一把 `index->lock` 被重入。

真正执行叶子层加锁的是 `btr_cur_latch_leaves()`（`btr/btr0cur.cc`）：

```c++
/** Latches the leaf page or pages requested.
@param[in]      block           Leaf page where the search converged
@param[in]      page_id         Page id of the leaf
@param[in]      page_size       Page size
@param[in]      latch_mode      BTR_SEARCH_LEAF, ...
@param[in]      cursor          Cursor
@param[in]      mtr             Mini-transaction
@return blocks and savepoints which actually latched. */
btr_latch_leaves_t btr_cur_latch_leaves(buf_block_t *block,
                                        const page_id_t &page_id,
                                        const page_size_t &page_size,
                                        ulint latch_mode, btr_cur_t *cursor,
                                        mtr_t *mtr) {
```

`case BTR_MODIFY_TREE:` 分支开头那条断言，就是「同一时刻只有一个 SMO」这个约束在 9.7 仍然成立的证据：

```c++
    case BTR_MODIFY_TREE:
      /* It is exclusive for other operations which calls
      btr_page_set_prev() */
      ut_ad(mtr_memo_contains_flagged(mtr, dict_index_get_lock(cursor->index),
                                      MTR_MEMO_X_LOCK | MTR_MEMO_SX_LOCK) ||
            cursor->index->table->is_intrinsic());
      /* x-latch also siblings from left to right */
```

也就是说：进 `BTR_MODIFY_TREE` 必须已经持有 index 的 X 或 SX latch，兄弟页再按插入 / 删除的意图补 X latch。函数内部另有 `btr_intention_t`（`BTR_INTENTION_DELETE` / `BTR_INTENTION_BOTH` / `BTR_INTENTION_INSERT`）表达「要往哪边走」，与上面的 `BTR_LATCH_FOR_*` flag 配合决定实际 latch 的邻居范围。

### Why Concurrency Still Has a Ceiling

`btr/btr0cur.cc` 里留着一段很宝贵的注释，说明这次「index->lock 可扩展性改造」唯一观察到的性能回退来自 history list 变长——原来 index X latch 顺带起到了给 purge 预留 free block 与读 IO 带宽的作用，收窄之后这层隐式优先级没了：

```c++
/** For the index->lock scalability improvement, only possibility of clear
performance regression observed was caused by grown huge history list length.
That is because the exclusive use of index->lock also worked as reserving
free blocks and read IO bandwidth with priority. To avoid huge glowing history
list as same level with previous implementation, prioritizes pessimistic tree
operations by purge as the previous, when it seems to be growing huge.

 Experimentally, the history list length starts to affect to performance
throughput clearly from about 100000. */
constexpr uint32_t BTR_CUR_FINE_HISTORY_LENGTH = 100000;
```

所以 9.7 的做法是：当 history list 长度接近 `100000` 这个实测门槛时，显式让 purge 优先执行悲观树操作，把过去靠 index X latch「顺带」拿到的效果补回来。这也是读 B-tree 并发时必须和 undo / purge 一起看的原因——调大 `innodb_purge_threads` 只能加人力，真正决定上限的是「purge 能不能抢到树上的 latch」。

## Links

- [Lock](/docs/CS/DB/MySQL/lock.md)
- [Index](/docs/CS/DB/MySQL/Index.md)
- [InnoDB Storage Engine](/docs/CS/DB/MySQL/InnoDB.md)
- [Memory](/docs/CS/DB/MySQL/memory.md)
- [Undo Log](/docs/CS/DB/MySQL/undolog.md)
- [B Link Tree](/docs/CS/DB/Concept/BLink-Tree.md)

## References

- [A Survey of B-Tree Locking Techniques](https://15721.courses.cs.cmu.edu/spring2019/papers/06-indexes/a16-graefe.pdf)
- [MySQL Worklog WL#6363](https://dev.mysql.com/worklog/task/?id=6363)
- [MySQL 9.7 Reference Manual: InnoDB Locking](https://dev.mysql.com/doc/refman/9.7/en/innodb-locking.html)
