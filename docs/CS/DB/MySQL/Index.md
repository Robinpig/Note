## Introduction

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新补丁 9.7.3） |
| 源码锚点 | tag `mysql-9.7.2`；本篇引用的文件为 `storage/innobase/include/dict0mem.h`、`dict0dict.cc`、`btr/btr0cur.cc`、`handler/ha_innodb.cc` |
| 次要兼容目标 | MySQL 8.4.x LTS |
| 旧版本结论 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10）的事实单列，标为"旧" |
| 版本坐标与勘误 | [Version Migration](/docs/CS/DB/MySQL/Version_Migration.md) |

索引是给**行**提供快速定位能力的有序结构，InnoDB 里它是 B+Tree。这句话人人会说，但它引出三个必须记住的推论：

- **聚簇索引不是"额外的目录"，它就是表本身**。InnoDB 把整行放在主键 B+Tree 的叶子里，所谓"表"在磁盘上就是这棵树。
- **二级索引是冗余的有序副本**，叶子里只有"索引列 + 主键"，所以查到它只完成了一半，另一半是回表。
- **每棵索引都是一份写放大**。增删改一行，所有包含该列的树都要改一遍页。

这篇讲的是索引本身：它长什么样、查询怎么在上面定位、什么时候用不上、怎么维护。树的分裂合并与并发控制（latch、SMO）在 [B-Tree](/docs/CS/DB/MySQL/B-Tree.md)，代价模型与访问方法的选择在 [Optimizer](/docs/CS/DB/MySQL/Optimizer.md)。

## Mental Model

索引查询的本质只有一句话：**在一段按 key 排好序的序列上，把"要找的行"框成一个连续区间**。

![图 1. 聚簇索引与二级索引：一份数据、两棵树。读法先看左叶（按主键排、存整行），再看右叶（只存索引列 + 主键），最后顺着「回表」那条箭头走回左树](img/mysql-index-two-trees.svg)

由此可以推出三件在工程上天天用到的事：

1. **能定位成区间，就能用索引**；定位不出来（列上套了函数、前导通配、类型不匹配），索引就退化成"多读了一棵树"。
2. **区间越窄越划算**。优化器真正比较的是"走索引要读多少页 + 回表多少次"与"顺序扫全表要读多少页"，不是"有没有索引"。
3. **排序也能被索引满足**。索引本身就带着顺序，`ORDER BY` 若正好是索引的一个前缀，就不必再排序。

一张表上最多有三种"索引身份"，混淆它们是最常见的误解来源：

| 身份 | 存在条件 | 叶子存什么 | 数量 |
| :-- | :-- | :-- | :-- |
| 聚簇索引（clustered） | 每张 InnoDB 表必有 | 完整行 + `TRX_ID` / `ROLL_PTR` | 1 |
| 二级索引（secondary） | 显式建的唯一/普通/全文/空间索引 | 索引列 + 主键 | 0..n |
| 隐藏聚簇索引 `GEN_CLUST_INDEX` | 既无主键也无合适的 `UNIQUE` | 完整行，按 6 字节 row id 排序 | 1（替代聚簇索引） |

## Clustered and Secondary Indexes

聚簇索引的选择是一条严格的优先级链：

| 顺序 | 条件 | 结果 |
| :-- | :-- | :-- |
| 1 | 定义了 `PRIMARY KEY` | 用它作聚簇索引 |
| 2 | 没有主键，但有所有列都 `NOT NULL` 的 `UNIQUE` 索引 | 用**第一个**这样的索引 |
| 3 | 两者都没有 | 建隐藏索引 `GEN_CLUST_INDEX`，键是 6 字节、单调递增的 row id |

第三条常被误读成"没有主键也能用"。真实后果是：row id 只在实例内唯一，**复制与逻辑备份都拿不到它**，一旦发生主从切换或按行对齐的变更，就没有稳定的行标识可用。所以"每张表都要有主键"不是风格建议，是运维约束。

二级索引与聚簇索引的关系只有一句：**二级索引的 key = 索引列 + 主键列**（若主键已在索引列中，就不再重复）。原文那句"索引字段 + 不在其中的主键字段"说的就是这件事。它带来两个直接后果：

- **主键越短越好**。每个二级索引的每条记录都复制一份主键，主键从 8 字节变 36 字节（UUID 文本），所有二级索引一起膨胀，缓冲池能装下的行数随之下降。
- **回表必须靠主键**。二级索引本身不唯一（普通索引允许重复值），只有补上主键才能唯一定位一行；MVCC 也需要主键才能回到聚簇索引上顺着版本链找可见版本，详见 [Mvcc](/docs/CS/DB/MySQL/Mvcc.md)。

## Index Page and Record

索引的组织单位是页，不是记录。

| 项 | 9.7 的行为 |
| :-- | :-- |
| 页大小 | 默认 16KB；`innodb_page_size` 在建库初始化时定死，之后不能改（改要重建实例） |
| 叶子与非叶子 | 非叶子页只放 `(key, 子页号)` 的节点指针；整行只在聚簇索引的叶子页 |
| 节点指针的比较 | 比较 key 时**不比较最后一个字段（子页号）**——它只用于定位，不参与排序 |
| 页内填充 | 顺序插入时页约 15/16 满；随机插入时 1/2 到 15/16 满——这是"留 1/16 给未来插入"的代价 |
| 页合并 | 页利用率低于 `MERGE_THRESHOLD`（默认 50）时，InnoDB 尝试与邻居合并以释放页 |
| 索引键上限 | 16KB 页 + `DYNAMIC`/`COMPRESSED` 行格式：单列 3072 字节；`COMPACT`/`REDUNDANT` 为 767 字节 |
| 索引列数上限 | 16 列 |

两个限制在 8.0 之后换了口径，旧笔记里的说法已经不能照用：

- 前缀长度的 767 字节限制过去靠 `innodb_large_prefix` 打开，**8.0 已移除该参数**；默认行格式 `DYNAMIC` 下直接就是 3072。所以按旧文去"打开 large prefix"会报未知变量。
- `innodb_fill_factor` 默认 **100**，且即使设成 100 也仍会留 1/16 的空闲空间；它只作用于**排序建索引**（sorted index build），不影响逐条插入时的页填充率，也不支持空间索引。

索引记录的物理布局（`COMPACT`/`DYNAMIC` 行格式）：5 字节记录头（含 4 bit 信息位、4 bit 该记录"拥有"的记录数（页目录用）、13 bit 堆号、3 bit 记录类型、2 字节下一条记录偏移）→ 变长列长度列表 → `NULL` 位图 → 固定长度列 → 主键/`TRX_ID`/`ROLL_PTR` → 其余列。**变长长度列表是倒序写的**，这是为了正向扫描时能顺带读到下一列的长度。

### Sorted Index Build

建索引不是"一条条插进去"，而是**排序后自底向上灌满页**：

| 阶段 | 做什么 |
| :-- | :-- |
| ① 扫描 | 扫聚簇索引，生成索引条目塞进 sort buffer；buffer 满就排序后写成临时文件的一个 run |
| ② 归并 | 对所有 run 做多路归并，得到全局有序的条目流 |
| ③ 装载 | 从最右叶子页开始，按序往页里灌；页满了就在父页追加一个指针、再分配一个新的右兄弟页 |

对比老的"自顶向下"插入（先找插入位置，页满再乐观/悲观插入、分裂合并节点），差别是**省掉了每次插入的定位代价与随机分裂**。代价是构建期要额外的排序空间（`innodb_sort_buffer_size`）与临时文件。树在运行期怎么分裂、latch 怎么耦合，看 [B-Tree](/docs/CS/DB/MySQL/B-Tree.md)。

这里顺带交代一个设计前提：**索引的并发控制允许比"数据项"更弱的语义**。事务对同一行读两次，中间索引结构变了是可以接受的，只要每次查找返回的记录正确；所以索引不用事务锁去保护，而用页级 latch 保证结构完整。代价是并发读可能"看不到刚刚的插入"，收益是索引访问不会被长事务持有的锁堵死——这是 B+Tree 并发设计一切取舍的起点。

## Page Split and Merge

运行期的树只有两种结构变动：页满时分裂、页空时合并。前者决定**写放大**，后者决定**删完为什么不缩**。

![图 2. 上半是一次分裂的四步（分配新页 → 搬记录 → 改父指针 → 必要时级联到根），中间对比随机插入与顺序插入的填充率差别，下半说明合并只在利用率低于 `MERGE_THRESHOLD` 时才做乐观试探。](img/mysql-btree-split.svg)

读法：**分裂是三处修改，不是一处**。所以「插入变慢」往往不是插入本身慢，而是分裂与父指针更新带来的额外页写。

| 步骤 | 做什么 | 连带影响 |
| :-- | :-- | :-- |
| ① 分配新页 | 在同一段里取一个空闲页 | 段空间不足时触发区分配、扩文件 |
| ② 搬记录 | 按插入位置把一半记录挪到新页 | 一次分裂至少写两页（旧页 + 新页） |
| ③ 改父指针 | 往父页插入一条 `(key, 子页号)` | 父页也可能满，进而向上级联 |
| ④ 级联 | 根页也满时分裂根 | 树高 +1，此后所有查找多一次页访问 |

填充率由插入模式决定，这也是「自增主键 vs 随机 UUID」争议的真实机制：

| 插入模式 | 分裂后的状态 | 长期填充率 |
| :-- | :-- | :-- |
| 随机（UUID、业务随机串） | 按位置对半分，两侧都留余量 | 约 2/3，页数比顺序插入多约 1/3 |
| 顺序（自增、时间递增） | 只把新记录放进新页，旧页停在 15/16 | 接近 15/16，写集中在最右页 |

顺序插入的另一面是**热点页**：所有写都在最右页上排队等 latch，高并发插入时这里会成为串行点。随机插入把写摊开，但付出页数与缓存命中率的代价——两者没有免费的一侧。

合并的机制比分裂保守得多：删除只把记录挂进页内 FREE 链，空间先在同一页内复用；只有当页利用率低于 `MERGE_THRESHOLD`（默认 50）时才尝试与邻居合并，而合并要同时持有两个页的 latch、有死锁风险，所以 InnoDB 只做「拿得到就合、拿不到就算」的乐观尝试。推论是：**大批删除之后树不会立刻变矮**，页会长期停在半满状态，空间回收只能靠重建，见 [Optimization](/docs/CS/DB/MySQL/Optimization.md)。

## Composite Index and the Leftmost Prefix

联合索引 `(a, b, c)` 是一棵按 `(a, b, c)` 字典序排列的 B+Tree。所谓"最左前缀"不是一条语法规则，而是**排序的性质**：只有从最左列开始连续给出条件，才能在这段有序序列上框出连续区间。

![图 3. 最左前缀：条件能不能用上索引，取决于它在 (a, b, c) 的字典序里能否定位成一段；读法是看条件在排序里是否连续，断在哪一列就停在哪一列](img/mysql-index-leftmost.svg)

| 条件（索引 `(a,b,c)`） | 用到的列 | 原因 |
| :-- | :-- | :-- |
| `a=? AND b=? AND c=?` | a、b、c | 三个等值，区间收成一个点 |
| `a=? AND b>?` | a、b | 范围之后 `c` 在区间内不再有序 |
| `a=? AND c=?`（跳 b） | a | `b` 断了，`c` 无法继续定位 |
| `b=? AND c=?`（缺 a） | 无 | 整条索引相对这组条件无序 |

三点容易记错：

- **条件书写顺序无关**，优化器会重排；有关系的是"这些列在索引定义里是否连续出现"。
- **范围条件不必是 `>`**：`>=`、`<=`、`BETWEEN`、`LIKE 'x%'` 都能给出确定的边界，所以右侧列仍可继续用；`>` 与 `<` 给出的是开区间，右侧就断了。
- **`!=`、`IS NULL`、`IS NOT NULL`** 不是语法上不能用，而是回表代价常常压过收益，优化器按成本决定——它们的"失效"是**成本判断**，不是**排序判断**。

### Reading key_len

`EXPLAIN` 的 `key_len` 是判断"到底用了几列"的唯一硬证据，它等于被用到的那几列的字节数之和：

| 列类型 | 计算方式 |
| :-- | :-- |
| `INT` | 4 字节；可空再 +1 |
| `CHAR(n)` | 字符集单字符最大字节数 × n；可空再 +1 |
| `VARCHAR(n)` | 单字符字节数 × n + 长度前缀（**最大字节数 ≤ 255 时为 1 字节，否则 2 字节**）+ 可空 1 |
| 联合索引 | 用到的各列相加，遇到范围条件后停止累加 |

旧资料里一个流传很广的错误是把 `VARCHAR` 的长度前缀**一律算 2 字节**。按那个算法，utf8mb4 的 `VARCHAR(20)` 可空列会算成 `20×4+2+1=83`；实际最大字节数是 80，未超过 255，前缀只占 1 字节，正确值是 `80+1+1=82`。差一个字节本身无所谓，但它说明这类公式要按**最大字节数**判断，而不是按字符数。

### Three Optimizations Worth Knowing

| 机制 | 版本 | 它解决什么 | `EXPLAIN` 里的痕迹 |
| :-- | :-- | :-- | :-- |
| 索引下推（ICP） | 5.6+ | 把 `WHERE` 中能用索引列判断的条件下推到引擎层，先过滤再回表，减少回表次数 | `Extra: Using index condition` |
| 索引合并（index merge） | 5.x+ | 两个单列索引分别取交集/并集，替代一次全表扫 | `type: index_merge`，`Extra: Using union / intersect / sort_union` |
| 索引跳跃扫描（skip scan） | 8.0.13+ | 最左列基数极低时，可以"跳过"它逐值扫描 | `type: range`，`Extra: Using index for skip scan` |

ICP 与覆盖索引要分清：前者**仍然回表**，只是回表前多过滤了一些行；后者**完全不回表**。二者在 `Extra` 里是两条不同的提示，别混着读。

8.0 还有两件与索引直接相关的新能力：**降序索引**（`INDEX idx (a DESC)` 真正按降序存储，`ORDER BY a DESC` 不必再 filesort 或反向扫）与**函数索引**（`INDEX ((col+1))`，本质是隐藏的生成列，可让"对列做运算"的条件重新用上索引）。

## When the Optimizer Skips the Index

工程上高频的失效场景，一律用 `EXPLAIN`（`type`/`key`/`key_len`/`rows`/`Extra`）验证，不要背结论：

| 场景 | 说明 |
| :-- | :-- |
| 对索引列做函数或运算 | `WHERE YEAR(birthday)<1999`、`WHERE age+1=31`、`WHERE LENGTH(name)>2`，破坏有序性；把运算挪到常量侧，或用 8.0 的函数索引 |
| 前导通配 | `LIKE '%x'`、`'%x%'` 无法定位 B+Tree 起点；`LIKE 'x%'` 可以。包含匹配交给全文索引或搜索引擎 |
| 隐式类型转换 | 字符串列传数字（`WHERE id_no=1002`，应为 `'1002'`）等于在列上套了转换函数；数字列传字符串通常安全 |
| `OR` | 两侧都能走索引才走（或走 index merge），否则整段退化为全表扫；可拆 `UNION ALL` |
| `!=` / `<>` | 普通索引常因回表代价高而不用；主键上的 `!=` 行为不同 |
| `IS NULL` / `IS NOT NULL` | 按回表代价与数据分布决定，多数情况不走普通索引 |
| 不满足最左前缀 | 跳过联合索引的前导列，见上一节 |
| 命中比例太高 | 优化器估算要走大部分行时，顺序扫更便宜——`LIMIT` 少量行时又可能反转回索引 |
| 字符集/排序规则不一致 | 两表 join 列 collation 不同会触发隐式转换，索引失效 |
| 统计信息失真 | 数据分布剧烈变化后估计行数严重偏离，`ANALYZE TABLE` 或建直方图可修正 |

最后一行值得单说：优化器的选择建立在**采样统计**上。InnoDB 默认开启持久化统计（`innodb_stats_persistent` 默认 ON），每张表采样 `innodb_stats_persistent_sample_pages`（默认 20）个页来估算基数。20 个页对均匀分布够用，对严重倾斜的列（比如 95% 的行都是同一个状态值）就不够——这时"索引明明在却不走"往往不是 bug，而是估算值本身就是错的——采样、落盘与直方图三段怎么走，见 [Statistics](/docs/CS/DB/MySQL/Stats.md)。

## Covering Index and Lookup

- **回表（lookup）**：二级索引叶子只给主键，拿主键再去聚簇索引取整行，是第二次 B+Tree 查找。
- **覆盖索引（covering index）**：查询涉及的列（`SELECT`、`WHERE`、`ORDER BY`）全在索引里，`Extra` 显示 `Using index`，第二次查找被省掉。
- **判断标准是列，不是 `SELECT *` 的写法**：只要取到的列都在索引中即成立；`SELECT *` 之所以几乎从不覆盖，是因为它把所有列都要了。

减少回表的四种手段，按收益排序：

1. 只取需要的列，别用 `SELECT *`；
2. 把高频查询的 `WHERE` 列放前、补充的 `SELECT` 列放后，做成联合索引；
3. 主键尽量短——它被复制进每一棵二级索引；
4. 极高频的统计类查询，用汇总表或冗余列换掉实时聚合。

一处常被误传的说法需要纠正：覆盖索引只决定"**要不要回表**"，不决定"**读到哪个版本**"。读到哪个版本由 ReadView 与 undo 决定（见 [Mvcc](/docs/CS/DB/MySQL/Mvcc.md)），与是否覆盖无关。事务改过的表同样可以走覆盖索引。

## Special Index Types

| 类型 | 结构 | 适用 | 注意 |
| :-- | :-- | :-- | :-- |
| `FULLTEXT` | 倒排索引（inverted list） | 大段文本里的关键词检索 | 中文要 ngram 分词（`ngram_token_size` 默认 2）；非 ngram 场景短于 `innodb_ft_min_token_size`（默认 3）的词不进索引 |
| `SPATIAL` | R-Tree | 多维/地理数据 | 列必须 `NOT NULL`；只支持 InnoDB 与 MyISAM |
| `HASH` | 哈希表 | 只做等值查询 | MEMORY 引擎支持显式哈希索引；InnoDB 的自适应哈希索引是内部的、不可见，8.4 起默认关闭（见 [Memory](/docs/CS/DB/MySQL/memory.md)） |

`FULLTEXT` 的用法与中文分词示例：

```sql
CREATE TABLE articles (
  id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(200), body TEXT,
  FULLTEXT INDEX ft_idx (title, body)
);

SELECT * FROM articles
WHERE MATCH(title, body) AGAINST('数据库 索引' IN NATURAL LANGUAGE MODE);
```

两种"看得见但用不上"的索引值得单独记：

- **不可见索引（invisible index，8.0）**：`ALTER TABLE t ALTER INDEX idx INVISIBLE` 让优化器看不见它，但维护照旧。这是安全的灰度下线手段——先隐身观察一段时间，确认没有查询退化，再真删。
- **函数索引（functional index，8.0.13）**：`INDEX ((col+1))`。它等价于"隐藏生成列 + 普通索引"，只支持确定性函数，且不能是 `TEXT`/`BLOB`。

另外明确一句：**MySQL 没有位图索引**。教程里出现的 `CREATE BITMAP INDEX` 是 Oracle 语法，在 MySQL 上直接报错；低基数列在 InnoDB 里一般不适合普通 B+Tree，靠位图救不了。

## Maintenance

长期 `UPDATE`/`DELETE` 会让页内出现空洞、页与页之间出现"半满页"，表现为 `Data_free` 增大、范围扫描的物理读变多：

```sql
-- 看碎片：Data_free 是已分配但未使用的字节
SHOW TABLE STATUS LIKE 'tbl_name';

SELECT table_name, data_length, data_free,
       ROUND(data_free / data_length * 100, 2) AS frag_pct
FROM information_schema.tables
WHERE table_schema = 'db_name' AND data_free > 0;

-- 重建表与索引（低峰执行）
OPTIMIZE TABLE tbl_name;              -- InnoDB 下等价于重建
ALTER TABLE tbl_name ENGINE=InnoDB;   -- 显式重建，效果相同
```

三条实践口径：

- 碎片比例不高（< 10%）通常不必处理。**`Data_free` 是估算值**，别拿它当精确指标。
- InnoDB 的重建类 DDL 多数支持 `ALGORITHM=INPLACE, LOCK=NONE`（不阻塞 DML），但仍要额外的磁盘空间与 IO；大表务必先确认剩余空间。
- 重建会重写统计信息，所以"重建之后计划变好"有时不是碎片被收拾了，而是**统计信息被刷新了**。只想刷新统计，`ANALYZE TABLE` 就够。

## Design Rules

**该建**：高频 `WHERE` 与 join 键、`ORDER BY`/`GROUP BY` 列、区分度高的列、需要唯一约束的列、大表。

**不该建**：千行以内的小表、频繁更新的列、区分度极低的列、已被联合索引前缀覆盖的冗余单列索引。

列序的安排：**等值条件在前，范围条件在后，排序列其次**；同为等值列时，把区分度高的放前面（它能更早把区间收窄）。

几条来自实战的忠告：

- 数据量很大时，**没有 `WHERE` 的查询是灾难**，索引救不了全表聚合。
- 低区分度列的索引经常是负资产。`deleted` 这种列，绝大多数查询都带 `deleted = 0`，建了索引反而让优化器误判——它以为能收窄，实际回表一大片。
- `ORDER BY` 不要乱加。分页表格已有筛选条件时，再叠一层排序往往换来一次 filesort。
- 不要每个字段都建单列索引：多数被联合索引覆盖，剩下的可能没有区分度。
- 没有一条规则能解决所有问题——否则引擎早就内置了。能做的是理解原理，再按业务场景取舍。

## Source Notes: dict_index_t

索引在内存里的描述结构是 `dict_index_t`（`storage/innobase/include/dict0mem.h`）。它只描述"这棵索引是什么"，不描述"树现在长什么样"——后者属于 `btr_cur_t` 与页。

| 字段 | 职责 |
| :-- | :-- |
| `id` | 索引 id，实例内唯一 |
| `heap` | 该索引自身的内存堆，字段与名字都从这里分配 |
| `name` / `table_name` | 索引名与所属表名（用于错误信息与 `SHOW INDEX`） |
| `table` | 反向指针，指回 `dict_table_t` |
| `space` / `page` | 索引树所在的表空间与根页号 |
| `merge_threshold` | 页合并阈值，即位图里的 6 bit 字段，对应 `MERGE_THRESHOLD` |
| `type` | `DICT_CLUSTERED` / `DICT_UNIQUE` / `DICT_IBUF` 等，决定叶子放整行还是放主键 |
| `trx_id_offset` | 聚簇索引记录中 `TRX_ID` 的偏移（前面字段都是定长时才能算出来），走 MVCC 时用来快速定位版本列 |

非叶子页的节点指针由 `dict_index_build_node_ptr()` 构造：把一条记录的前 n 个唯一字段复制成 key，末尾追加 4 字节的子页号，并把参与比较的字段数设成 `n`（**页号不参与比较**）。这解释了上面"节点指针比较时少一个字段"那条规则——同一层可能出现 key 相同、页号不同的节点指针，若页号参与比较，查找就会分裂出不确定的结果。

## Links

- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [InnoDB Storage Engine](/docs/CS/DB/MySQL/InnoDB.md)
- [B-Tree](/docs/CS/DB/MySQL/B-Tree.md)
- [Optimizer](/docs/CS/DB/MySQL/Optimizer.md)
- [Mvcc](/docs/CS/DB/MySQL/Mvcc.md)
- [Storage Engines](/docs/CS/DB/MySQL/plugin.md)

## References

1. [MySQL 9.7 Reference Manual: Optimization and Indexes](https://dev.mysql.com/doc/refman/9.7/en/optimization-indexes.html)
2. [MySQL 9.7 Reference Manual: InnoDB Index Types](https://dev.mysql.com/doc/refman/9.7/en/innodb-index-types.html)
3. [A Survey of B-Tree Locking Techniques](https://15721.courses.cs.cmu.edu/spring2019/papers/06-indexes/a16-graefe.pdf)
4. [Mysql索引(究极无敌细节版) - Cuzzz - 博客园](https://www.cnblogs.com/cuzzz/p/16812054.html)
5. [MySQL进阶 1：存储引擎、索引](https://mp.weixin.qq.com/s/w3OrVDTkuCz3N2ytUwLT_A)
