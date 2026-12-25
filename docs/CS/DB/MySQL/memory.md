## Introduction

这一页讲 InnoDB 的内存：表和索引的页在内存里怎么组织、什么时候被淘汰、脏页什么时候落盘，以及寄生在 buffer pool 上的三个辅助结构（Change Buffer、Adaptive Hash Index、Log Buffer）各自在抵消哪种随机 I/O。

主线是一条状态机而不是一张内存图：一个页进池之后，它在 **LRU / Free / Flush 三条链表**之间迁移——LRU 决定谁被淘汰，Free 决定谁可以被立刻复用，Flush 决定 checkpoint 能推进到哪里。Read-Ahead 决定要不要提前把页拉进来，Checkpoints 决定脏页以什么节奏落盘，Page 结构决定一次 I/O 的粒度。

这些机制的默认水位在版本之间反复变动：脏页上限由 75 上调到 90、Adaptive Hash Index 由 ON 翻转为 OFF、change buffer 上限由 25% 降到 5%、log buffer 由 16MB 涨到 64MB。凭 5.7/8.0 时代的资料写必然过时，所以每处默认值都给出 9.7.2 源码位置，汇总见「Verified Defaults In MySQL 9.7」一节。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 源码核实基线 | tag `mysql-9.7.2` |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10） |
| 核实日期 | 2026-10-07 |

## Mental Model

### 从实例到页的三层划分

内存不是一个整块，而是三层嵌套：`innodb_buffer_pool_size` 是总预算，被均分成若干 **chunk**（`innodb_buffer_pool_chunk_size`，默认 128MB），每个 chunk 再切成 16KB 的 **page**。chunk 是「在线扩容的最小步长」——调大池子时按 chunk 粒度增删，所以池大小必须是 `chunk_size × instances` 的整数倍。

再往下是两级控制结构，这两级容易被混为一谈：

- `buf_page_t`：页的**控制块**，只放元信息——页号、状态标志、在链表里的前后指针、最老修改 LSN。
- `buf_block_t`：控制块 + 真正存放页内容的**数据帧**（frame）。

非压缩页两者一一对应；压缩表里同一条记录会同时在内存里存在压缩页与解压后的 16KB 页，于是出现「一个 block 对应两份页数据」的情况。

### 一个页的三种身份

判断 buffer pool 状态，本质上只看每个页此刻挂在哪条链表上：

| 链表 | 页的状态 | 谁往里放 | 谁从里取 |
| :--- | :--- | :--- | :--- |
| LRU | 已被读入内存、可被访问 | 读入新页时插到 midpoint | 需要空间时从 tail 淘汰 |
| Free | 空闲帧，未承载任何页 | 初始化时全部在此；页被淘汰后归还 | 读新页时摘一个出来用 |
| Flush | 脏页（内存与磁盘不一致） | 页第一次被修改时 | 刷盘完成后移出，页回 LRU |

三条链表不是三个独立集合，而是**同一批页的不同视图**：一个脏页同时挂在 LRU 与 Flush 上。三者的关系由 `buf_page_t` 的三个布尔标志位记录，读这段源码比读任何架构图都直接：

```c
// storage/innobase/include/buf0buf.h  class buf_page_t
  /** TRUE if in buf_pool->flush_list; when buf_pool->flush_list_mutex
  is free, the following should hold:
    in_flush_list == (state == BUF_BLOCK_FILE_PAGE ||
                      state == BUF_BLOCK_ZIP_DIRTY)
  Writes to this field must be covered by both buf_pool->flush_list_mutex
  and block->mutex. Hence reads can happen while holding any one of the
  two mutexes */
  bool in_flush_list;

  /** true if in buf_pool->free; when buf_pool->free_list_mutex is free, the
  following should hold: in_free_list == (state == BUF_BLOCK_NOT_USED) */
  bool in_free_list;

  /** true if the page is in the LRU list; used in debugging */
  bool in_LRU_list;
```

两个不变量从这里直接读出来：`in_flush_list` 为真意味着状态是「文件页」或「压缩脏页」，而这类页必然也在 LRU 上（脏页照样会被淘汰，只是淘汰前必须先刷）；`in_free_list` 为真意味着状态是 `BUF_BLOCK_NOT_USED`，此时它不在 LRU 也不在 Flush——Free 与另外两条互斥。

![图 1. buffer pool 的页从哪来、归谁管：上半是配置层的三级切分（size → chunk → 16KB page → 控制块），中间是三条链表各自管什么，下半用 page_hash 把逻辑页号对上控制块，并给出三个链表标志位的不变量。](img/mysql-buffer-pool-structure.svg)

## Buffer Pool

buffer pool 是 InnoDB 在内存里缓存表与索引页的区域。专用服务器上常把物理内存的 60%~80% 分给它，剩下的留给连接线程栈、sort buffer、join buffer 等会话级内存。

它按页而不是按行缓存，所以一次 I/O 天然带回一整页的多行；它按链表而不是按数组管理，所以「谁该被淘汰」不需要全局排序，只需要在链表上做局部移动。

```sql
SHOW VARIABLES LIKE 'innodb_buffer_pool%';
-- innodb_buffer_pool_chunk_size,134217728
-- innodb_buffer_pool_dump_at_shutdown,ON
-- innodb_buffer_pool_dump_pct,25
-- innodb_buffer_pool_filename,ib_buffer_pool
-- innodb_buffer_pool_in_core_file,ON
-- innodb_buffer_pool_instances,1
-- innodb_buffer_pool_load_at_startup,ON
-- innodb_buffer_pool_size,134217728
```

几个成组出现的参数值得连起来看，它们是一套「预热」机制：

| 参数 | 9.7 默认 | 作用 |
| :--- | :--- | :--- |
| `innodb_buffer_pool_dump_at_shutdown` | ON | 关机时把热页清单写到磁盘 |
| `innodb_buffer_pool_dump_pct` | 25 | 只导出每个 chunk 里最热的 25% 页号 |
| `innodb_buffer_pool_filename` | `ib_buffer_pool` | 清单落在 datadir 下的文件名 |
| `innodb_buffer_pool_load_at_startup` | ON | 启动后异步按清单把页读回来 |
| `innodb_buffer_pool_in_core_file` | ON | core dump 里包含池内容（便于事后分析，但文件会很大） |

清单里只有页号没有页内容，所以恢复的是「知道该读哪些页」，而不是「页已经在内存里」——重启后仍要把这些页从磁盘读一遍，只是读的顺序变成了热页优先。

`innodb_buffer_pool_instances` 默认 1，把池切成多份是为了降低「分配空闲页」时的全局锁争用；手册口径是池总大小达到 1GiB 以上才见得着收益，小于 1GiB 时多实例反而增加管理开销。在线改 `innodb_buffer_pool_size` 时，InnoDB 按 chunk 粒度增减，不需要重启。

### LRU Algorithm

淘汰算法是 LRU 的变体，关键差别只有一个：**新页不插到链表头，而是插到中点（midpoint）**。链表因此被分成两段：

- 靠近 head 的 **young** 子表：最近被访问过的热页。
- 靠近 tail 的 **old** 子表：访问不频繁的页，是淘汰候选。

默认行为可以拆成五步：

1. old 子表占整个池的 **3/8**（`innodb_old_blocks_pct` 默认 37）。
2. 中点就是 young 的尾与 old 的头相接的位置。
3. 读入新页时，页先插到中点，也就是 old 子表的头部。
4. 访问 old 子表里的页会让它「变年轻」，移到 young 的头部；用户查询触发的读，这一次访问立刻发生，所以页马上变 young；预读带进来的页则可能直到被淘汰都没被访问过。
5. 随着新页不断插入中点、young 区不断有新页进入，没被访问的页一路向 tail 老化，最终被淘汰。

这套设计要解决的是**扫表污染缓存**：`mysqldump` 或没有 `WHERE` 的 `SELECT` 会把大量数据灌进池子，如果新页直接进 young 区，热页会被瞬间挤到 old 区进而淘汰。中点插入让新页先待在「易淘汰区」，只有真正被再次访问才升级。

配套的第二个旋钮是 `innodb_old_blocks_time`（默认 **1000** 毫秒）：页第一次被访问后的这个时间窗内，即使再被访问也不升级到 young 区。它挡住的是「同一页在极短时间内被连读几次」的伪热——全表扫时一页里的多条记录会被连续访问，若每次都升级，扫表就会把整页提到最前面。

**源码口径**（MySQL 9.7.2）：`innodb_old_blocks_pct` 的默认值在源码里写作 `100 * 3 / 8`（等于 37），范围 5–95（`storage/innobase/handler/ha_innodb.cc`）；`innodb_old_blocks_time` 默认 1000，范围 0–`UINT32_MAX`，取 0 表示禁用该时间窗。

内部实现并不用百分比：`include/buf0lru.h` 定义 `BUF_LRU_OLD_RATIO_DIV = 1024`，`LRU_old_ratio` 存的是这个分母的**分子**，`innodb_old_blocks_pct` 只是对外的换算入口；另有 `BUF_LRU_OLD_TOLERANCE = 20`（`buf/buf0lru.cc`）允许 old 子表长度偏离目标值，避免每次插入都重算中点边界。

![图 2. buffer pool 的 LRU：读法是先看那条两段式链表（head 端 young、tail 端 old、3/8 分界），再看四个步骤——新页插中点、访问才升 young、时间窗内的重复访问不升级、不访问就老化到 tail 被淘汰。](img/mysql-buffer-pool-lru.svg)

### Free List

Free 链表存的是「没承载任何页的空闲帧」。读一个新页进池必须先从 Free 摘一个帧；Free 见底时，只能在 LRU 上找 victim：先在 tail 附近扫一遍，遇到干净页直接回收，遇到脏页先刷再回收。

这条路径也解释了 `Innodb_buffer_pool_wait_free` 这个计数器的含义：它不是「等 IO」，而是「等有人腾出空闲帧」。这个值持续增长，说明刷脏速度跟不上读入速度——要么池太小，要么 `innodb_io_capacity` 定得低于设备实际能力。

### Flush List

Flush 链表存脏页，按 `oldest_modification`（页第一次被修改时记下的 LSN）**升序**排列：链表尾是最早被修改、也是最应该被刷的页。

一个页可能被反复修改多次，但它只记**第一次**修改的 LSN，因为 checkpoint 的安全性只取决于「这一页从哪个 LSN 之后就和磁盘不一致了」。插入与删除都必须在持有 `flush_list_mutex` 时进行，链表的顺序才不会被破坏。

```sql
-- 当前池里有多少脏页
SELECT COUNT(*) FROM information_schema.INNODB_BUFFER_PAGE_LRU WHERE OLDEST_MODIFICATION > 0;
```

```text
-- SHOW ENGINE INNODB STATUS 里的同一件事
Modified db pages  128
```

`InnoDB_BUFFER_PAGE_LRU` 表列出每个页在 LRU 中的位置与 `OLDEST_MODIFICATION`，是诊断「谁在占着脏页」最直接的入口；但它是扫描整池的实现，在生产上对大池要谨慎调用。

### 命中率怎么读

| 计数器 | 含义 | 判读 |
| :--- | :--- | :--- |
| `Innodb_buffer_pool_read_requests` | 逻辑读次数 | 分母 |
| `Innodb_buffer_pool_reads` | 未能命中、必须从磁盘读的次数 | 命中率 = 1 − reads / read_requests |
| `Innodb_buffer_pool_pages_free` / `_dirty` / `_data` | 空闲 / 脏 / 已用页数 | free 长期贴近 0 说明池不富余 |
| `Innodb_buffer_pool_wait_free` | 等待空闲帧的次数 | 大于 0 且持续增长 = 刷脏跟不上 |
| `Innodb_buffer_pool_read_ahead_evicted` | 预读进来却没被用过就被淘汰的页数 | 占预读总量比例高 = 预读过激 |

命中率不是越高越好，而是要看它随负载变化的形状：全表扫为主的报表库里命中率天然偏低，OLTP 库里命中率掉到 99% 以下通常意味着池不够或者某条 SQL 在扫大表。

## Read-Ahead

预读是一次异步 I/O 请求，提前把「马上要用」的一批页读进池。InnoDB 一次预读就是一整个 **extent**，不是一页。

**线性预读（linear）**：按顺序访问的模式预测。当一个 extent 内被顺序访问的页数达到 `innodb_read_ahead_threshold`，就异步预读下一个 extent。该参数范围 0–64、默认 **56**，值越大判定越严格，取 0 表示关闭。历史上没有这个参数时，InnoDB 只能在读到当前 extent 最后一页时才会去判断要不要预读下一个 extent——那已经是「事后」而不是「提前」了。

**随机预读（random）**：不看到访问顺序，只看池里已有的页。同一个 extent 里如果已有 13 个页在池中，就异步把该 extent 剩下的页拉进来。由 `innodb_random_read_ahead` 开启，默认 **OFF**——它容易把顺序性不强的负载误判成「这个 extent 快要用完了」。

效果用三个全局状态量评估：

- `Innodb_buffer_pool_read_ahead`：预读进来的页数。
- `Innodb_buffer_pool_read_ahead_evicted`：预读进来但没被访问就被淘汰的页数。
- `Innodb_buffer_pool_read_ahead_rnd`：随机预读触发的次数。

第二个除以第一个，就是「白读率」。白读率高说明阈值定得过于激进（或随机预读被误开），此时把 `innodb_read_ahead_threshold` 调大比直接关掉更好。

### Extent

预读与表空间管理的最小单位是 extent：默认 16KB 页下，一个 extent 是 64 个页、共 1MB。页大小改变时 extent 的页数与字节数如何折算（4K/8K/16K 都是 1MB；32K 是 2MB、64K 是 4MB），以及 segment 如何向 extent 要空间，见 [Tablespace](/docs/CS/DB/MySQL/tablespace.md) 一页——这里只需要记住「预读、doublewrite、段分配都以 extent 为 I/O 单位」。

## Checkpoints

checkpoint 的作用是给崩溃恢复划一条起点：这条线之前的修改一定已经在磁盘上，不需要重放 redo。InnoDB 用的是**模糊检查点（fuzzy checkpoint）**——不要求某一瞬间所有脏页都落盘，而是小批量持续刷，把「刷盘」摊平到日常运行里。

如果反过来要求「checkpoint 时一次性刷干净」，用户在检查点期间会看到明显的抖动，这就是模糊检查点存在的理由。

### Fuzzy Checkpoint

推动刷脏的有四个来源，各自的触发条件不同：

| 触发源 | 什么时候发生 | 后果 |
| :--- | :--- | :--- |
| page cleaner 周期任务 | 每秒一轮 | 按 `innodb_lru_scan_depth` 扫 LRU，回收空闲帧 |
| LRU 空闲页不足 | Free 链表见底 | 同步刷脏，用户线程被拖慢 |
| 脏页比例过高 | 越过 `innodb_max_dirty_pages_pct` | 强制刷脏，新请求可能被阻塞 |
| redo 空间将满 | checkpoint 落后太多 | 必须推进 checkpoint 才能继续写 redo |

`innodb_lru_scan_depth` 默认 **1024**、最小 100（`ha_innodb.cc`）：它是 page cleaner 每轮为**每条** LRU 链表清理出的空闲页目标深度，所以实际每秒工作量大约是 `innodb_lru_scan_depth × innodb_buffer_pool_instances`。

⚠️ **默认值已漂移**：`innodb_max_dirty_pages_pct` 在 MySQL 8.0.13 起由 75 改为 **90**，9.7 源码沿用（`ha_innodb.cc`，`MYSQL_SYSVAR_DOUBLE(max_dirty_pages_pct, srv_max_buf_pool_modified_pct, ..., 90.0, 0, 99.999, 0)`）。旧资料里写 75 的随处可见，照抄会得到错误的水位判断。

与之配套的三个参数经常被一起误读：

| 参数 | 9.7 默认 | 真实语义 |
| :--- | :--- | :--- |
| `innodb_max_dirty_pages_pct` | 90 | 脏页比例的**目标上限**，不是速率控制 |
| `innodb_max_dirty_pages_pct_lwm` | 0 | 低水位线，默认 0 表示**不提前起刷**；设了才会在上限以下开始主动刷 |
| `innodb_adaptive_flushing` | ON | 按 redo 生成速率动态调整刷脏量，避免 checkpoint 落后 |
| `innodb_adaptive_flushing_lwm` | 10 | 相对 **redo 容量** 的低水位，越过它自适应刷脏开始提前介入 |
| `innodb_flush_neighbors` | 0 | 只刷自己这一个页；机械盘上设 1/2 可合并相邻页减少寻道，SSD 上保持 0 |

最后一行是 8.0 起的重要翻转：SSD 没有寻道成本，「顺手刷邻居」纯属浪费带宽，所以默认从 1 改成了 0。

![图 3. 脏页水位与 checkpoint 推进：上半条是脏页比例（0 到 90% 是允许区间，撞到 90% 新请求被阻塞），下半条是 LSN 轴（checkpoint 只能推进到最老脏页之后，它到 current LSN 之间那段 redo 必须保留），底部列出四个推动刷脏的来源与一句判读方法。](img/mysql-checkpoint-lsn.svg)

判断「刷脏是否跟得上」的公式很朴素：用 `SHOW ENGINE INNODB STATUS` 里的 `Log sequence number` 减去 `Last checkpoint at`，得到尚未落盘覆盖的 redo 量；它长期贴着 `innodb_redo_log_capacity` 上限，就是检查点推进不动了。

### Sharp Checkpoint

崩溃恢复走的是另一条路：InnoDB 在 redo 里找到最近一次 checkpoint 的标记，确认标记之前的所有修改都已经在数据文件里，然后**从标记处向前扫描 redo**，把所有修改重放一遍。

这也是 redo 容量不能太小的原因：checkpoint 之后产生的 redo 都必须还在盘上，否则恢复就断了。redo 的循环写与推进逻辑见 [Redo Log](/docs/CS/DB/MySQL/redolog.md)。

## Change Buffer

change buffer 缓存的是**二级索引页不在 buffer pool 时**的变更：`INSERT`、`UPDATE`、`DELETE` 产生的索引修改先记在 change buffer 里，等这些页因为别的原因被读进池时再合并（merge）。整组特性叫 change buffering，包含 insert buffering、delete buffering、purge buffering 三类。

它要解决的是二级索引写入的随机性：二级索引通常非唯一，插入位置在索引树里是散开的，如果每次都去磁盘把目标页读进来再改，一次插入就是一次随机读。把这些修改攒起来，等页因为查询被读进来时一次合并，随机 I/O 就被摊薄了。

> [!NOTE]
>
> **9.7 现状**：change buffer 既没有废弃也没有移除——`storage/innobase/include/ibuf0ibuf.h`、`ibuf0types.h` 与 `innodb_change_buffering` 的取值表（`handler/ha_innodb.cc`）在 9.7.2 源码中齐备，全树 grep `deprecat` 在该模块无命中，`innodb_change_buffering` 的 sysvar 默认参数是 `IBUF_USE_ALL`，即**默认仍启用**；9.7 手册仍写「On disk, the change buffer is part of the system tablespace」。
>
> 两个坑：① 该 sysvar 的**注释文本**仍是 `"Buffer changes to reduce random access: OFF (default), ON, inserting, deleting, changing, or purging."`，取值名与实际枚举名（`none/inserts/deletes/changes/purges/all`）完全对不上，是陈旧文案；② 9.7 手册在同一个条目里既写 `Default Value all` 又写「Before MySQL 8.4, the default value was all」，8.4 手册的 `Default Value` 又标为 `none`——三处互相矛盾，**结论以 9.7.2 源码的 sysvar 默认参数为准**。

适用边界有四条硬约束，都是「能不能在写之前判定」决定的：

- **只支持二级索引**。聚簇索引、全文索引、空间索引都不支持；全文索引有自己的缓存机制。
- **唯一二级索引不做 insert buffering**。新值是否重复必须在写入前确认，而页不在内存就无法确认。delete/update 这类 buffering 对唯一索引仍然有效。
- **索引里含降序列时不支持**（包括主键含降序列的情形）。
- **页已在池中时不经过 change buffer**，直接改页。

合并发生在四个时机：

1. 页被读进 buffer pool 时，读完立刻合并，然后才让页对用户可见。
2. 后台任务按 `innodb_io_capacity` 的上限做合并，这条限流决定了合并不会把设备的 IO 打满。
3. 崩溃恢复期间，边读取索引页边把 change buffer 里的修改应用上去。
4. `--innodb-fast-shutdown=0` 的慢关机会强制做一次完整合并。

change buffer 自身是持久的：它在磁盘上属于系统表空间，所以重启后未合并的修改还在；只有真正合并过的页才需要通过常规刷脏流程落盘。

![图 4. change buffer：读法是看三步——页不在内存时只记下「页 X 要插什么」，等页因为别的原因被读进池时才合并，最后跟着常规刷脏一起落盘。](img/mysql-change-buffer.svg)

上限与容量：

```cpp
// include/ibuf0ibuf.h
/** Default value for maximum on-disk size of change buffer in terms
of percentage of the buffer pool. */
constexpr uint32_t CHANGE_BUFFER_DEFAULT_SIZE = 5;

// srv/srv0srv.cc
uint srv_change_buffer_max_size = CHANGE_BUFFER_DEFAULT_SIZE;
```

默认值 `5` 是头文件里的 `constexpr uint32_t`，`srv_change_buffer_max_size` 只拿它做初值；对外生效的入口是 `ha_innodb.cc` 里的 `MYSQL_SYSVAR_UINT(change_buffer_max_size, ...)`，范围 0–50，变更走 `innodb_change_buffer_max_size_update()`。

⚠️ 默认上限从 25% 降到 **5%**：8.0/8.4 时代是 25%，9.7 手册与 9.7.2 源码（`CHANGE_BUFFER_DEFAULT_SIZE = 5`）一致都是 5。超过上限的变更不再进 change buffer，而是直接回退成读页改写。

当前的占用情况直接读 `SHOW ENGINE INNODB STATUS`：

```text
-------------------------------------
INSERT BUFFER AND ADAPTIVE HASH INDEX
-------------------------------------
Ibuf: size 1, free list len 0, seg size 2, 0 merges
merged operations:
insert 0, delete mark 0, delete 0
discarded operations:
insert 0, delete mark 0, delete 0
```

- `size` 是 change buffer 占用的页数，等于 `seg size - (1 + free list len)`，其中那个 `1` 是 change buffer 的头页。
- `seg size` 是它申请到的空间大小（页）。
- `merges` 与 `merged operations` 分别是合并次数与已合并的操作数；`discarded operations` 是被丢弃的（页已被其他路径改写，无需再合并）。

合并可能持续数小时：当影响行数多、涉及的二级索引多时，合并期间磁盘 I/O 明显上升，对 IO 敏感的查询会被拖慢；而且合并会在事务提交之后、甚至服务重启之后继续进行。所以「事务已提交」不等于「change buffer 已消化」。

## Adaptive Hash Index

AHI 是在内存里为 **B-tree 索引页**建的哈希索引，只加速 `=` 与 `IN` 这类等值查找。InnoDB 会观察索引查找的模式：如果某个页上的查找反复命中同一前缀，就为这个页建哈希，把「在页内二分」变成「一次哈希命中」。

三个特征决定了它的适用范围：

- 哈希总是建在已有的 B-tree 索引之上，是加速层而不是替代层。
- 哈希可以只覆盖 B-tree 索引的**前缀**，长度按实际查找模式定。
- 哈希可以是**部分的**——不需要整棵 B-tree 都在池里，只有被访问到的页可能带哈希。

### Default Value Reversal

`innodb_adaptive_hash_index` 的默认值在 **MySQL 8.4 由 ON 翻转为 OFF**，9.7 延续 OFF。9.7.2 源码同一处存在三条互相矛盾的线索，只有第一条是默认值：

| 线索 | 内容 | 能否当默认值 |
| :--- | :--- | :--- |
| sysvar 宏的默认参数 | `handler/ha_innodb.cc`，`MYSQL_SYSVAR_BOOL(adaptive_hash_index, srv_btr_search_enabled, ..., nullptr, innodb_adaptive_hash_index_update, false)` 末参 `false` | ✅ 这才是真相 |
| 同一处的注释文案 | `"Enable InnoDB adaptive hash index (enabled by default). Disable with --skip-innodb-adaptive-hash-index."` | ❌ 陈旧文案 |
| C++ 全局初值 | `bool srv_btr_search_enabled = true;`（`btr/btr0sea.cc`） | ❌ 只是 sysvar 覆盖前的进程初值 |

9.7 手册与 sysvar 参数一致：`Default Value OFF`，并注明 "Before MySQL 8.4, this option was enabled by default."

关闭时哈希表被立即清空，清空期间正常操作可继续，原本走哈希路径的查询回落成 B-tree 查找；重新开启后哈希会在正常负载中重新填充。该变量是动态的，`SET GLOBAL` 即可生效，无需重启。

> [!TIP]
>
> **教训比结论更值钱**：sysvar 存在 ≠ 注释还成立。判断默认值只认 `MYSQL_SYSVAR_*` 宏的默认参数（参数序 `name, var, flags, comment, check, update, default, min, max, blksize` 里的第 7 个）与手册的 `Default Value` 字段；**注释文案和 C++ 全局初值都会骗人**，本页的 Change Buffer 一节是同一个坑的第二例。

建哈希的阈值来自两处常量：

```cpp
// btr/btr0sea.cc
/** If the number of records on the page divided by this parameter
would have been successfully accessed using a hash index, the index
is then built on the page, assuming the global limit has been reached */
constexpr uint32_t BTR_SEARCH_PAGE_BUILD_LIMIT = 16;

/** The global limit for consecutive potentially successful hash searches,
before hash index building is started */
constexpr uint32_t BTR_SEARCH_BUILD_LIMIT = 100;

// include/btr0sea.h  The search info struct in an index
struct btr_search_t {
  /** Number of blocks in this index tree that have search index built i.e.
  block->ahi.index points to this index. */
  std::atomic<size_t> ref_count;
  /* ... */
  /** when this exceeds BTR_SEARCH_HASH_ANALYSIS, the hash analysis starts; this
  is reset if no success noticed. */
  std::atomic<uint64_t> hash_analysis;
  /** true if the last search would have succeeded, or did succeed, using the
  hash index; NOTE that the value here is not exact: it is not calculated for
  every search, and the calculation itself is not always accurate! */
  bool last_hash_succ;
  /** number of consecutive searches which would have succeeded, or did succeed,
  using the hash index; the range is 0 .. BTR_SEARCH_BUILD_LIMIT + 5. */
  std::atomic<uint64_t> n_hash_potential;
  /* ... */
};
```

与 5.x/8.0 时代摘录的三处差异：`BTR_SEARCH_BUILD_LIMIT` 不再是头文件里的 `#define`，而是 `btr/btr0sea.cc` 的 `constexpr uint32_t`；`struct btr_search_t`（`include/btr0sea.h`）的计数字段已全部原子化，`n_hash_potential` 是 `std::atomic<uint64_t>` 而非 `ulint`；`BTR_SEARCH_HASH_ANALYSIS`（值为 17）同样是 `include/btr0sea.h` 里的 `constexpr uint32_t`。

判定逻辑就落在这两个数字上：连续 `BTR_SEARCH_BUILD_LIMIT` 次「本来可以走哈希」的查找之后开始建；页内记录数达到 `BTR_SEARCH_PAGE_BUILD_LIMIT` 的倍数关系时才认为建哈希划算。源码注释特意声明 `last_hash_succ` 是**估算**——它不是每次都算，算得也不总准，所以 AHI 的收益只能用 benchmark 验证，不能靠计数器断言。

分区数由 `innodb_adaptive_hash_index_parts` 控制，默认 **8**、范围 1–512、只读（`ha_innodb.cc`），每个分区用各自的 latch 保护，目的是降低 AHI 自身 latch 的争用。AHI 的内存直接从 buffer pool 里划走，所以开着它时「能缓存多少页」会变少——这也是 8.4 把它默认关掉的现实理由之一。

## Log Buffer

log buffer 是 redo 在内存里的暂存区：事务产生的 redo 先写这里，再按策略刷到日志文件。

它存在的意义是让大事务不必在提交前就碰磁盘：一次事务改了几万行，redo 可以先全部堆在 log buffer 里，提交时一次写出。所以「大事务多」的负载调大 `innodb_log_buffer_size` 是有效的。

```sql
SHOW VARIABLES LIKE 'innodb_log_buffer_size';        -- 67108864（64MB）
SHOW VARIABLES LIKE 'innodb_flush_log_at_trx_commit'; -- 1
SHOW VARIABLES LIKE 'innodb_flush_log_at_timeout';    -- 1（秒）
```

⚠️ 默认值已变大：8.0 手册是 **16MB**，8.4 与 9.7 均为 **64MB**（min 1MB）。9.7 源码里默认值不是字面量，而是常量 `INNODB_LOG_BUFFER_SIZE_DEFAULT`（`ha_innodb.cc`）；另外该值必须是 `OS_FILE_LOG_BLOCK_SIZE`（512 字节）的整数倍，32KB/64KB 页大小时手册还要求至少 16MB。

三个控制刷盘时机的变量分工不同：

| 变量 | 9.7 默认 | 控制什么 |
| :--- | :--- | :--- |
| `innodb_flush_log_at_trx_commit` | 1 | 提交时是否刷盘：1 每次提交 fsync、2 每次提交写 OS 但不 fsync、0 每秒刷一次 |
| `innodb_flush_log_at_timeout` | 1 秒 | 即使没有提交，也按这个周期刷一次；范围 1–2700 |
| `innodb_log_buffer_size` | 64MB | 缓冲区大小，决定一个事务最多能攒多少 redo 再被迫提前写 |

取值 0/1/2 的持久性差别与 redo 的循环写、`innodb_redo_log_capacity` 的关系见 [Redo Log](/docs/CS/DB/MySQL/redolog.md)，本页只强调一点：**log buffer 再大也不改变提交语义**，它只是把「什么时候被迫写盘」往后推。

## Data Page

页是 InnoDB 管理与 I/O 的最小单位，默认 16KB。它同时承担两件事：页内放用户记录，页头页尾放控制信息；读写的最小单位也是页，所以即使只查一行，读进来的也是一整页。

### 页内布局

| 区段 | 大小 | 内容 |
| :--- | ---: | :--- |
| File Header | 38B | 页号、前后页指针、页 LSN、页类型、所属表空间 |
| Page Header | 56B | 槽数、堆顶、记录数、最大事务 ID、页层级、索引 ID、段头 |
| Infimum + Supremum | 26B | 两条伪记录（各 5B 记录头 + 8B 固定部分） |
| User Records | 变长 | 真实行记录，按主键顺序用单向链表串起 |
| Free Space | 变长 | 尚未分配的连续空闲区 |
| Page Directory | 变长 | 槽数组，支持页内二分 |
| File Trailer | 8B | 校验和 + LSN 低 32 位 |

Infimum 与 Supremum 是 InnoDB 自动生成的两条伪记录，前者规定为本页最小记录、后者为本页最大记录，它们不占 User Records 区。两条记录都只有 5 字节记录头加 8 字节固定部分，固定部分分别是字面量 `Infimum` 与 `Supremum`；没有变长字段与可空字段，自然也就没有变长字段列表与 NULL 列表。

两条伪记录的 `record_type` 分别是 2 与 3（普通记录是 0，B+ 树目录项是 1），`heap_no` 分别是 0 与 1。Infimum 的 `next_record` 指向页内主键最小的记录，主键最大的记录的 `next_record` 指向 Supremum——于是整页记录构成一条从 Infimum 到 Supremum 的单向链表，两条伪记录就是这个链表的哨兵。

记录头固定 5 字节，字段划分如下：

| 字段 | 位数 | 含义 |
| :--- | ---: | :--- |
| 预留 | 1 | 未使用 |
| `deleted_flag` | 1 | 是否被删除（删除只是打标记，空间由 purge 回收） |
| `min_rec_flag` | 1 | 是否是 B+ 树非叶层的最小记录 |
| `n_owned` | 4 | 该记录作为槽内最大记录时，本槽拥有的记录数 |
| `heap_no` | 13 | 页内堆序号，决定物理位置 |
| `record_type` | 3 | 0 普通、1 目录项、2 Infimum、3 Supremum |
| `next_record` | 16 | 相对本记录起点的偏移（可为负），指向下一条记录 |

`next_record` 是**相对偏移**而不是绝对地址，这样页内记录的搬移（整理碎片）不必更新所有指针，只需要调整被搬动记录的相对偏移。

User Records 与 Free Space 是此消彼长的关系：页刚创建时没有 User Records，全是 Free Space；每插一条记录就从 Free Space 申请一段。Free Space 用完，页就满了，此时要么发生页分裂，要么记录放不下——这也是行太长会拖慢写入的直接原因。

### Page Directory

单向链表无法二分，所以页目录把记录分组，每组最多 8 条，槽里存「本组最大记录」的地址，形成指针数组用于二分。

规则有四条：

1. 最小槽固定只放 1 条记录（即 Infimum）。
2. 最大槽放 1~8 条记录（含 Supremum）。
3. 中间槽放 4~8 条记录。
4. 某槽记录数超过 8 时，分裂成两个槽，把中间那条记录的 `n_owned` 清零并在目录里新增一个槽指向它。

查找一条记录走两步：先在槽数组上二分，找到「主键不大于目标」的那个槽；再从该槽的最大记录沿 `next_record` 反向/顺序遍历（实现上从槽的前一条往前找，或从槽头往后走），因为槽内最多 8 条，这一步几乎常数时间。

页目录是「记录越多越省」的结构：记录少时二分收益不明显，记录多时它把页内查找从 O(n) 降到 O(log n) 再加最多 8 步。

### File Header and File Trailer

File Header 的 38 字节里，最需要认识的是这几个：

- **校验和**：与 File Trailer 里的校验和配对，用于检测页损坏。
- **页号（page offset）**：本页在表空间内的页号，是 `page_hash` 的键之一。
- **前后页指针（prev/next）**：同层页构成双向链表，范围扫描靠它顺序推进。
- **页 LSN**：本页最后一次修改对应的 LSN，刷盘时用于判断「这页是不是已经比 checkpoint 新」。
- **页类型**：索引页、undo 页、系统页、change buffer 页等，决定这页该由谁来解析。
- **flush LSN**：只对系统表空间有意义，记录最近一次刷盘的 LSN。
- **所属表空间 ID**：把页对回表空间。

File Trailer 只有 8 字节：前 4 字节是校验和（与 File Header 首字段比对），后 4 字节是页 LSN 的低 32 位。它存在的理由是**页写入不是原子的**：如果刷盘刷到一半掉电，File Header 与 File Trailer 的校验和对不上，恢复时就能识别出这是半写页，交给 doublewrite 恢复（见 [Doublewrite Buffer](/docs/CS/DB/MySQL/Double-Buffer.md)）。

页满时的分裂是「先建两页、原页变目录页」：申请两个新页，把原页记录按主键对半分到新页，原页只保留指向两个子页的目录项。这也是 B+ 树只在叶层存数据、非叶层只存键与页指针的原因——目录项很小，一页能装很多，分裂频率远低于叶层。

### 行格式与压缩页

四种行格式，默认是 `DYNAMIC`（5.7.9 起）：

| 行格式 | 特点 |
| :--- | :--- |
| `REDUNDANT` | 最老格式，保留完整字段偏移，空间开销大 |
| `COMPACT` | 引入变长字段长度列表与 NULL 位图，溢出列存 768 字节前缀 |
| `DYNAMIC` | 默认；溢出列整列搬到溢出页，页内只留 20 字节指针 |
| `COMPRESSED` | 在 `DYNAMIC` 基础上做页级压缩，需要 `KEY_BLOCK_SIZE` |

`COMPRESSED` 的 `KEY_BLOCK_SIZE` 可取 1K/2K/4K/8K/16K，决定「压缩后一页最多占多少」。压缩页在内存里会同时存在两份：压缩页与解压后的 16KB 页。空闲帧不足时淘汰策略按负载决定——如果瓶颈在 I/O，只淘汰解压页、保留压缩页（省内存又要重解压）；否则两份都淘汰。

即使 `KEY_BLOCK_SIZE` 设成 16K，BLOB/VARCHAR/TEXT 仍有收益，因为溢出列可以压得更小。代价在写入路径：如果一页数据压不进设定的块大小，就要做 B+ 树分裂，这是明显的写放大来源。压缩表的具体收益与坑见 [Tablespace](/docs/CS/DB/MySQL/tablespace.md)。

## Verified Defaults In MySQL 9.7

下表逐项对照 9.7.2 源码与本页正文，`ha_innodb.cc` 指 `storage/innobase/handler/ha_innodb.cc`。sysvar 宏的参数序是 `name, var, flags, comment, check, update, default, min, max, blksize`——**默认值是第 7 个参数**，不要拿 C++ 全局初值当默认值。

| sysvar | 9.7 默认值 | 范围 | 源码位置 | 版本坐标 |
| :--- | :--- | :--- | :--- | :--- |
| `innodb_buffer_pool_size` | 134217728（128MB） | — | 9.7 手册 | 与 8.0 相同 |
| `innodb_buffer_pool_instances` | 1 | 1–64 | 9.7 手册（Default Value 标注为 see description） | 池 ≥ 1GiB 时才建议多实例 |
| `innodb_buffer_pool_chunk_size` | 134217728（128MB） | 1MB 起 | 9.7 手册 | 池大小必须是 `chunk_size × instances` 的整数倍 |
| `innodb_buffer_pool_dump_pct` | 25 | 1–100 | `ha_innodb.cc` | — |
| `innodb_old_blocks_pct` | 37（源码写作 `100 * 3 / 8`） | 5–95 | `ha_innodb.cc` | 内部按 `BUF_LRU_OLD_RATIO_DIV = 1024` 的分子存储 |
| `innodb_old_blocks_time` | 1000 | 0–`UINT32_MAX` | `ha_innodb.cc` | 0 表示禁用 |
| `innodb_lru_scan_depth` | 1024 | 100–`UINT32_MAX` | `ha_innodb.cc` | 实际每秒工作量 ≈ 值 × instances |
| `innodb_read_ahead_threshold` | 56 | 0–64 | `ha_innodb.cc` | 0 表示关闭线性预读 |
| `innodb_random_read_ahead` | OFF | bool | `ha_innodb.cc` | 随机预读，默认不开 |
| `innodb_max_dirty_pages_pct` | **90.0** | 0–99.999 | `ha_innodb.cc` | **8.0.13 起由 75 改为 90** |
| `innodb_max_dirty_pages_pct_lwm` | 0 | 0–99.999 | `ha_innodb.cc` | 0 表示不提前起刷 |
| `innodb_adaptive_flushing` | ON | bool | `ha_innodb.cc` | — |
| `innodb_adaptive_flushing_lwm` | 10 | 0–70 | `ha_innodb.cc` | 相对 redo 容量的低水位 |
| `innodb_flush_neighbors` | 0 | 0–2 | `ha_innodb.cc` | 8.0 起默认 0（SSD 友好） |
| `innodb_adaptive_hash_index` | **OFF** | bool | `ha_innodb.cc` | **8.4 起默认 OFF**（此前 ON） |
| `innodb_adaptive_hash_index_parts` | 8 | 1–512，只读 | `ha_innodb.cc` | — |
| `innodb_change_buffering` | `all` | none/inserts/deletes/changes/purges/all | `ha_innodb.cc` | 9.7 手册注释与 8.4 手册 `Default Value` 与之矛盾，见 Change Buffer 一节 |
| `innodb_change_buffer_max_size` | **5** | 0–50 | `ha_innodb.cc`，常量在 `include/ibuf0ibuf.h` | 8.0/8.4 为 25 |
| `innodb_log_buffer_size` | **64MB** | 1MB–`UINT32_MAX` | `ha_innodb.cc` | 8.0 为 16MB |
| `innodb_flush_log_at_trx_commit` | 1 | 0–2 | 9.7 手册（Enumeration） | — |
| `innodb_flush_log_at_timeout` | 1 秒 | 1–2700 | 9.7 手册 | — |
| `innodb_page_size` | 16384 | 4096/8192/16384/32768/65536，只读 | 9.7 手册 | 实例初始化后不可改 |

## Links

- [InnoDB Storage Engine](/docs/CS/DB/MySQL/InnoDB.md)
- [Redo Log](/docs/CS/DB/MySQL/redolog.md)
- [Undo Log](/docs/CS/DB/MySQL/undolog.md)
- [Tablespace](/docs/CS/DB/MySQL/tablespace.md)
- [Doublewrite Buffer](/docs/CS/DB/MySQL/Double-Buffer.md)
- [Optimization](/docs/CS/DB/MySQL/Optimization.md)

## References

- [MySQL 9.7 Reference Manual: Buffer Pool](https://dev.mysql.com/doc/refman/9.7/en/innodb-buffer-pool.html)
- [MySQL 9.7 Reference Manual: Adaptive Hash Index](https://dev.mysql.com/doc/refman/9.7/en/innodb-adaptive-hash.html)
- [MySQL 9.7 Reference Manual: Change Buffer](https://dev.mysql.com/doc/refman/9.7/en/innodb-change-buffer.html)
- [MySQL 9.7 Reference Manual: InnoDB Checkpoints](https://dev.mysql.com/doc/refman/9.7/en/innodb-checkpoints.html)
- [MySQL 9.7 Reference Manual: Configuring Buffer Pool Prefetching](https://dev.mysql.com/doc/refman/9.7/en/innodb-performance-read_ahead.html)
- [MySQL 9.7 Reference Manual: InnoDB System Variables](https://dev.mysql.com/doc/refman/9.7/en/innodb-parameters.html)
