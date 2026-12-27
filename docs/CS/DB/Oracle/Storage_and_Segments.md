> [!IMPORTANT]
> 基线：Oracle AI Database 26ai（文档 Release 26，2026-10 更新）。

## 逻辑结构与物理结构的四层映射

Oracle 的存储是「逻辑四层 + 物理两类」的双轨模型，迁移时最常踩的坑就是把 MySQL 的 schema/database 直接对到 Oracle 的 schema 上。

| 逻辑层 | 物理对应 | 一句话解释 |
|--------|----------|------------|
| 表空间（tablespace） | 一个或多个数据文件 | 逻辑容器，决定「数据放在哪个文件组」 |
| 段（segment） | 不连续的一堆区 | 一个表 / 一个索引就是一个段 |
| 区（extent） | 连续的数据块 | 段按区扩张，区大小可自动（uniform / autoallocate） |
| 块（block） | 数据文件上的固定大小的 I/O 单位 | 默认 8K，建库时定死 |

而 **schema ≈ user**，不是 database。MySQL 的 `db.table` 在 Oracle 里应理解为 `schema.table`，且没有「跨库查询」这回事——同实例内跨 schema 只要权限够就能直接查，跨库（跨 PDB 或跨实例）必须走 database link。

## Block 内部：为什么更新同一行会争用

一个数据块里除了行数据，还有两块管理结构最关键：

- **块头（block header）**：块地址、事务槽（ITL）目录、行目录、表目录、空闲空间信息。
- **ITL（Interested Transaction List）**：记录「哪些事务正在改这个块」。初始槽位由 `INITRANS` 决定，不够时动态追加（受块内空闲空间限制，`MAXTRANS` 在 10g 后已废弃）。
- **行目录**：每行的偏移与长度。行更新变长时，块内空间不够就会**行迁移**（整行搬到新块，原位置留指针）；如果目标块还有空间放得下则叫**行链接**（主要出现在大行、行超长跨块时）。

两个高频生产问题都能落在这张图里：

1. **`buffer busy waits` / `enq: TX - allocate ITL entry`**：热块上并发事务数超过了 ITL 槽位能容纳的数量，后来者只能排队等槽。解法是调 `INITRANS`（或降低块内并发度，比如用序列打散热点）。
2. **行迁移导致读放大**：一次逻辑读要多跳一个块才拿到完整行，`table fetch continued row` 统计会涨。用 `DBMS_STATS` + `ANALYZE ... LIST CHAINED ROWS` 定位，再用 `ALTER TABLE ... MOVE` 重整。

![图 5. 逻辑到物理的四层映射与块内结构：读法——左侧表空间→段→区→块落到数据文件，右侧块内按块头、ITL、行目录、行依次排布](./img/oracle-storage.svg)

## 块空间管理与 ASSM

早期靠 `PCTFREE` / `PCTUSED` 两个百分比加空闲列表（freelist）管理；现在默认是 **ASSM（Automatic Segment Space Management）**：

- 段头下挂三级位图块（L1/L2/L3），逐级汇总哪些块有空闲、空闲比例落在哪个区间。
- 插入时按「需要的空闲比例」定位到对应级别的位图，不再扫描 freelist。
- `PCTFREE` 仍然保留：它决定「块里留多少空间给后续更新」，不是给插入用的。把 `PCTFREE` 设成 0 能让插入更紧凑，代价是任何变长更新都会触发行迁移——这是典型的「省空间换来读放大」。

## 表空间与数据文件

| 类型 | 特点 | 使用场景 |
|------|------|----------|
| 小文件表空间 | 可含多个数据文件，单个文件上限约 32K 个块 | 传统布局，按 IO 分散到不同盘 |
| 大文件表空间（bigfile） | 只能有一个数据文件，上限极大 | 现代大库默认；26ai 新建库的 SYSTEM / SYSAUX / USER 默认就是 bigfile |

26ai 起新库默认把三个系统表空间建成 bigfile，从旧版本升级上来的库保留原类型——这是一处「同版本不同表现」的差异，做容量脚本时不能假设一致。

几个必须记住的表空间：

- **SYSTEM**：数据字典，绝不放用户数据。
- **SYSAUX**：AWR、OEM 仓库等辅助组件。它涨满会让 AWR 采集中断。
- **UNDO**：回滚段，自动管理（见 [事务与一致性](/docs/CS/DB/Oracle/Transactions_and_Consistency.md)）。
- **TEMP**：排序、哈希、全局临时表的落盘区。`TEMP` 满了报 ORA-01652，而不是磁盘满。
- 用户表空间建议按「读写分离 + 数据/索引分离」切，但别切到几十个——区管理与备份都会变复杂。

## 行格式与常用类型

- `VARCHAR2(n BYTE)` 与 `VARCHAR2(n CHAR)` 的差别在字符集为变长编码（AL32UTF8）时才致命：一个汉字 3 字节，`VARCHAR2(10 BYTE)` 只能存 3 个汉字。建表默认按字节，跨库迁移前必须显式改成 `CHAR` 语义或按字节重新估宽。
- Oracle 里 **空字符串等于 NULL**（`'' IS NULL` 为真），这与 MySQL / PG 都不同，是迁移中最容易产生语义偏差的一条。
- `NUMBER(p,s)`、`DATE`（含时分秒，无时区）、`TIMESTAMP [WITH TIME ZONE | WITH LOCAL TIME ZONE]`、`INTERVAL`、`RAW`、`BLOB/CLOB`、`JSON`（21c 起的原生二进制格式 OSON）、`VECTOR`（23ai 起）。
- `ROWID` 是行的物理地址（文件号 + 块号 + 行号 + 对象号），是 Oracle 最快的定位方式，但它会随 `MOVE` / 分区维护而变——**不要把它当主键持久化**。

## 分区：把大段切成小段

分区不是「另建一张表」，而是同一个逻辑表下多个物理段，对 SQL 透明：

| 类型 | 切分依据 | 适用 |
|------|----------|------|
| RANGE | 区间（多为时间） | 时序与历史归档的主力 |
| LIST | 枚举值 | 按地区 / 租户 / 状态切 |
| HASH | 哈希 | 打散热点，均衡 IO |
| COMPOSITE | RANGE + HASH/LIST | 先按时间切、再按业务打散 |
| INTERVAL | RANGE 的自动扩展 | 新时间片自动建分区，免维护脚本 |

关键的三条实践：

1. **分区键必须出现在高频谓词里**，否则分区裁剪失效，退化成全表扫——这和 DolphinDB 的 sortKey、ClickHouse 的分区键是同一条原理。
2. **本地索引（local index）** 与表同分区，分区维护（drop / truncate partition）不失效；**全局索引**维护方便但分区操作会让它整体不可用（除非 `UPDATE GLOBAL INDEXES`）。
3. **分区数不是越多越好**：每个分区一套段头与元数据，几千个分区就会让解析与统计信息收集明显变慢。

## 压缩与 LOB

- 表压缩分档：`BASIC`（批量导入用）、`OLTP`（行级 DML 友好）、`QUERY LOW/HIGH`（列式压缩，配合 IM 列存或直接扫描）。压缩省 IO 不省 CPU，且**更新压缩块会付出额外代价**。
- LOB 分 `SECUREFILE`（默认，支持去重、压缩、加密、按块访问）与旧的 `BASICFILE`。LOB 单独存段、单独占空间，`DBA_LOBS` 与 `USER_LOBS` 里能看到它的真实大小——「表只有几百万行却占了几个 T」多半是 LOB。

## ASM：把裸设备管成卷

ASM（Automatic Storage Management）是 Oracle 自带的卷管理器：磁盘先做成 ASM 磁盘组，数据文件以**条带 + 冗余（normal / high / external）**分布在组内。

- 好处：加盘即扩容、自动重平衡（`REBALANCE` 的 `POWER` 限速），无需文件系统。
- 与 RAC 的配合是它的原生场景：多实例共享同一磁盘组，不需要额外集群文件系统。
- 代价：文件不能直接被操作系统工具访问，备份要走 RMAN；跨平台迁移要先转成可传输表空间。
