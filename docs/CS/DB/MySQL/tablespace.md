## Introduction

表空间（tablespace）是 InnoDB 逻辑存储结构的最高一层：一页一页的数据装在区（extent）里，区属于段（segment），段落在表空间中。这一页先分清 9.7 有哪几类表空间、各自落在哪个文件上，再讲页 / 区 / 段的分配规则与行格式。

最容易误解的是系统表空间——今天它已经不再装数据字典，也不再装 doublewrite，只剩 change buffer 与「被显式放进来的表」。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 源码核实基线 | tag `mysql-9.7.2` |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10） |

## Mental Model

![图 1. 表空间的四级包含关系与六类表空间的落点：读法自上而下是表空间 → 段 → 区 → 页，再对照下排「每类表空间落在哪个文件」](img/mysql-tablespace-layers.svg)

| 单位 | 大小 | 关键事实 |
| :--- | :--- | :--- |
| page | `innodb_page_size`，默认 16KB | 一次 IO 与 buffer pool 一帧的单位；整实例固定，初始化后不可改 |
| extent | 1MB（页 ≤16KB）/ 2MB（32KB）/ 4MB（64KB） | 段的分配单位；「一个区 64 页」只在 16KB 页时成立 |
| segment | 无固定大小 | 每个索引占两条：非叶节点段与叶节点段 |
| tablespace | 无固定大小 | 一到多个文件；同一实例内所有表空间页大小相同 |

三条推论：

- **页大小决定了整条链上的所有常数**：extent 大小、一个区能装多少页、压缩是否可用（32KB / 64KB 页不支持 `COMPRESSED`）。改页大小等于重建实例。
- **段之所以分成两条**，是为了让叶节点在磁盘上尽量连续：叶节点装的是真实数据，顺序扫描靠它；非叶节点只占很小比例，单独成段不会打断叶的连续性。
- **行格式决定「一行装不装得下」**，装不下就溢出到溢出页；这一步只影响单行读取的 IO 次数，不影响表空间类型。

## Tablespace Types

物理上「一张表的字节到底落在哪个文件」由表空间类型决定。9.7 的表空间家族如下（`innodb_data_file_path` 默认 `ibdata1:12M:autoextend`，`innodb_temp_data_file_path` 默认 `ibtmp1:12M:autoextend`，均取自 9.7 手册）：

| 类型 | 装什么 | 物理文件 | 怎么建 / 开关 |
| :--- | :--- | :--- | :--- |
| system tablespace | change buffer；显式建在其中的表与索引（旧版本里还有数据字典与 doublewrite） | `ibdata1`（可多文件） | `innodb_data_file_path` |
| file-per-table | 单表的数据与索引 | 每个数据库目录下的 `表名.ibd` | `innodb_file_per_table`，9.7 默认 **ON** |
| general tablespace | 多张表共享的表空间 | 用户指定的 `xxx.ibd` | `CREATE TABLESPACE ... ADD DATAFILE` |
| undo tablespace | undo 日志与回滚段 | `undo_001` / `undo_002`，或自定义 `.ibu` | 见 [Undo Log](/docs/CS/DB/MySQL/undolog.md) |
| temporary tablespace | 会话级内部临时表 | `ibtmp1` + `#innodb_temp/` 目录 | `innodb_temp_data_file_path` / `innodb_temp_tablespaces_dir` |
| dictionary tablespace | MySQL 数据字典表自身 | `mysql.ibd` | 不直接操作 |

两处与旧版本的断裂值得单独记住：

- **`.frm` 自 8.0 起不再是 InnoDB 表的一部分**。表定义搬进事务型数据字典（落在 `mysql.ibd`），同时每个持久表空间文件内部保存一份 SDI（serialized dictionary information）。9.7 手册的 `ibd2sdi` 一节明确：SDI 存在于 file-per-table 与 general tablespace 的 `.ibd`、系统表空间的 `ibdata*` 以及 `mysql.ibd` 中，**临时表空间与 undo 表空间没有 SDI**，`ibd2sdi` 也不支持它们。
- **doublewrite buffer 自 8.0.20 起不再占用系统表空间**，改用独立的 doublewrite 文件（默认 2 个）。细节见 [Double-Buffer](/docs/CS/DB/MySQL/Double-Buffer.md)。

## Pages, Extents, Segments

段在表空间里生长的规则是「先零后整」：

| 阶段 | 分配方式 | 为什么 |
| :--- | :--- | :--- |
| 段刚创建 | 前 32 页一页一页给 | 小表不该为几行数据占掉一个 1MB 的区 |
| 超过 32 页 | 整区分配，一次最多给 4 个区 | 保证大段在磁盘上连续，顺序 IO 才有效 |
| 段的两种 | 每个索引两条段：非叶 + 叶 | 叶节点装真实数据，连续才快 |

### File Header Pages

一个 `.ibd` 的前四页各有固定用途，它们是「谁属于谁」的索引表，数据从第五页之后才开始：

![图 2. 上半是 `.ibd` 文件头四页的分工（page 0 的 FSP_HDR 与 XDES 数组、page 1 的 change buffer 位图、page 2 的段 inode、page 3 的 SDI），中间是段的生长阶梯（前 32 页一页一页给 → 整区分配、一次最多 4 个区），下半解释「页回到段内空闲链、文件不会自己变小」。](img/mysql-tablespace-pages.svg)

| 页号 | 结构 | 记什么 |
| :-- | :-- | :-- |
| 0 | FSP_HDR | 表空间大小、已初始化到哪（free limit）、标志位，以及前 256 个区的 XDES 数组 |
| 1 | IBUF_BITMAP | change buffer 的位图：哪些页缓了二级索引改动 |
| 2 | INODE | 每个段一条 192 字节的 inode：fragment 数组 + 三条链（FREE / NOT_FULL / FULL）的头 |
| 3 | SDI | 8.0 起的序列化字典信息；临时表空间与 undo 表空间没有它 |

XDES（extent descriptor）是「区的状态表」：记录这个区属于哪个段、区内哪些页空闲、以及挂在哪条链上。16KB 页时一页 XDES 覆盖 256 个区（约 256MB），超出的部分在后续固定页号处再出现一页。**这四页都落在第一个区里**，所以「第一个区不能整块分给某个段」——这就是「表空间里总有一小段空间无法用于数据」的来源。

### How a Segment Grows

| 阶段 | 分配方式 | 理由 |
| :--- | :-- | :-- |
| 段刚创建 | 前 32 页按页分配（fragment） | 几十行的表不该占掉 1MB |
| 超过 32 页 | 整区分配，一次最多给 4 个区 | 按增长速度预留余量，避免频繁扩文件 |
| 持续增长 | 新区分给叶段或非叶段 | 叶段连续才让范围扫描接近顺序 IO |

`fragment` 阶段用的正是 inode 里那 32 个槽位：小段的页可能散布在不同区里，这些区被标成「碎片区」，不能再整块分给别的段。这也是小表很多的实例里 `Data_free` 看起来「不多但空间用不满」的原因之一。

### Reclaiming Space

`DELETE` 不会让文件变小：记录被标删、由 purge 清理，页释放后挂回**该段的 FREE 链**，随时可被同一个段复用——空间在表空间内部循环，不出文件。

| 想要的效果 | 手段 | 前提 |
| :-- | :-- | :-- |
| 复用空间给同表新数据 | 什么都不用做 | 页已在 FREE 链上 |
| 让文件真的变小 | `OPTIMIZE TABLE` / `ALTER TABLE ... FORCE`（重建） | 必须是 file-per-table 的 `.ibd` |
| 立刻把整个表空间还给 OS | `DROP TABLE` / `TRUNCATE TABLE` | 同上 |
| 扩容更快 | `innodb_extend_and_initialize`（8.0.22 起） | Linux 上用 `posix_fallocate` 预占，不写零 |

`SHOW TABLE STATUS` 的 `Data_free` 只报「确定空闲的区」，引擎为清理与内部用途预留的区不算在内；所以 `Data_free=0` 不等于「一点空间没浪费」，`DELETE` 之后空间没变小也不等于「空间没被释放」。

### Page Size and Extent Size

页大小对整个实例是**一次定死**的：`innodb_page_size` 默认 16384（16KB），可选 4096 / 8192 / 16384 / 32768 / 65536，只能在初始化实例前指定、之后不可更改。extent 按 1MB 为基准折算（32KB 页 → 2MB，64KB 页 → 4MB）：

| 页大小 | 一个 extent 的页数 | extent 大小 |
| :--- | :--- | :--- |
| 4KB | 256 | 1MB |
| 8KB | 128 | 1MB |
| 16KB | 64 | 1MB |
| 32KB | 64 | 2MB |
| 64KB | 64 | 4MB |

## Row Format

| 行格式 | 长列的存放方式 | 备注 |
| :--- | :--- | :--- |
| `REDUNDANT` | 前 768 字节前缀留在页内，其余进溢出页 | 最老的格式，行头低效 |
| `COMPACT` | 同上：768 字节前缀 + 20 字节指针 | 引入变长字段列表与 NULL 位图 |
| `DYNAMIC` | 长列**整列**溢出，行内只留 20 字节指针 | 9.7 的 `innodb_default_row_format` 默认值 |
| `COMPRESSED` | 页内 zlib 压缩 + 溢出页 | 32KB / 64KB 页不支持 |

```sql
CREATE TABLE t1 (id INT PRIMARY KEY, doc LONGTEXT) ROW_FORMAT=DYNAMIC;
```

`innodb_default_row_format` 只接受 `REDUNDANT` / `COMPACT` / `DYNAMIC` 三个值，默认 `DYNAMIC`；`COMPRESSED` 必须通过 `ROW_FORMAT=COMPRESSED` 或 `KEY_BLOCK_SIZE` 显式指定。`DYNAMIC` 相比 `COMPACT` 的收益出现在「长列很多、单行很长」的表上：`COMPACT` 每列都要在页内留 768 字节前缀，几十个长列就把一页占满，`DYNAMIC` 把整列推出去，页内能放更多行。

## File-per-table and General Tablespaces

`innodb_file_per_table` 默认 ON，每张表一个 `.ibd`。它的权衡很具体：

| 维度 | ON（默认） | OFF（表进系统表空间） |
| :--- | :--- | :--- |
| 空间回收 | `DROP` / `TRUNCATE` 把文件还给文件系统 | 只进 `ibdata1`，永不缩小 |
| 单表迁移 | 支持 transportable tablespace（`FLUSH TABLES ... FOR EXPORT`） | 只能整体备份 |
| 文件与句柄数 | 每表一个文件，几千张表就是几千个句柄 | 集中 |
| 元数据 | 每个文件内含一份 SDI | 无独立 SDI |

表数量很大、又不想承担几千个文件时，用 general tablespace 把一批小表收进同一个文件：

```sql
CREATE TABLESPACE ts_small
  ADD DATAFILE 'ts_small.ibd' FILE_SIZE 100M AUTOEXTEND_SIZE 10M;

CREATE TABLE t_small (id INT PRIMARY KEY, v VARCHAR(64)) TABLESPACE ts_small;
```

三条使用约束：表空间名在实例内唯一；文件建在 `datadir` 下；`DROP TABLESPACE` 前必须先清空里面的表，否则报错。`ALTER TABLE ... TABLESPACE ts_small` 能把已有表搬进来，但这是一次重建——大表要按重建的代价预估。

## Temporary Tablespace

临时表空间保存会话级的内部临时表，重启后不保留：`ibtmp1`（由 `innodb_temp_data_file_path` 定义，默认 `ibtmp1:12M:autoextend`）加上 `#innodb_temp/` 目录下的会话临时表空间文件（位置由 `innodb_temp_tablespaces_dir` 定义，默认 `#innodb_temp`）。它没有 SDI，`ibd2sdi` 也不支持它。

`ibtmp1` 有个常被当成故障的现象：跑完大查询后它不会缩小。这是设计如此——文件长度只在重启时按初始值重建，要立刻回收只能重启实例。

## Undo Tablespace

见 [Undo Tablespace](/docs/CS/DB/MySQL/undolog.md?id=undo-tablespaces)。这里只记住一条边界：实例初始化时就带两个 undo 表空间，8.0 起不再靠 `innodb_undo_tablespaces` 配置数量，要增加只能 `CREATE UNDO TABLESPACE`。

## Links

- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [InnoDB Storage Engine](/docs/CS/DB/MySQL/InnoDB.md)
- [File](/docs/CS/DB/MySQL/file.md)
- [Buffer Pool](/docs/CS/DB/MySQL/memory.md)
- [B-Tree Index](/docs/CS/DB/MySQL/B-Tree.md)
- [Double-Buffer](/docs/CS/DB/MySQL/Double-Buffer.md)

## References

- [MySQL 9.7 Reference Manual: Tablespaces](https://dev.mysql.com/doc/refman/9.7/en/innodb-tablespace.html)
- [MySQL 9.7 Reference Manual: System Tablespace](https://dev.mysql.com/doc/refman/9.7/en/innodb-system-tablespace.html)
- [MySQL 9.7 Reference Manual: General Tablespaces](https://dev.mysql.com/doc/refman/9.7/en/general-tablespaces.html)
- [MySQL 9.7 Reference Manual: Temporary Tablespaces](https://dev.mysql.com/doc/refman/9.7/en/innodb-temporary-tablespace.html)
- [MySQL 9.7 Reference Manual: ibd2sdi — InnoDB Tablespace SDI Extraction Utility](https://dev.mysql.com/doc/refman/9.7/en/ibd2sdi.html)
