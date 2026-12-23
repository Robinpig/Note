## Introduction

DDL 在 PostgreSQL 里有两种完全不同的代价，而语法长得几乎一样：**改 catalog 的一行**，和**重写整个关系文件**。前者毫秒级、只写几百字节 WAL；后者是 O(n) 的数据搬运，全程握着 `ACCESS EXCLUSIVE` 锁，WAL 量与表大小同阶，还要额外一份磁盘空间放新文件。线上"加个字段把库锁死十分钟"的事故，全部属于后一类。

判断落在哪一类只需要一个入口：**`pg_class.relfilenode` 变没变**。它不变就是 catalog 操作；它变了就是新建了一个文件、把数据逐行搬过去，commit 之后旧文件才被删掉。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18.6（`postgres:18` 容器，aarch64） |
| 实测规模 | 20 万行 / 13 MB 表、10 万行表、100 万行表、30 万行表各一组 |
| 核实日期 | 2026-12-23 |

本页只讲"语句对表和类型的物理影响"。锁模式的完整冲突矩阵见 [Lock](/docs/CS/DB/PostgreSQL/Lock.md)；页与文件的物理结构见 [Storage](/docs/CS/DB/PostgreSQL/Storage.md)；重写之外的回收手段见 [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)。

## Two Kinds of ALTER: Catalog Edit and Rewrite

同一实例上把常见操作跑一遍，结论非常干净：

| 操作 | `relfilenode` | WAL 量 | 耗时 | 规模 |
| :--- | :--- | :--- | :--- | :--- |
| `ADD COLUMN b int DEFAULT 0` | 不变（16398） | 0 | 2.3 ms | 20 万行 |
| `ADD COLUMN c timestamptz DEFAULT clock_timestamp()` | 换（16398 → 16408） | 25 MB | 306 ms | 20 万行 |
| `ALTER COLUMN v TYPE varchar(64)`（原 `varchar(10)`） | 不变（16414） | 296 B | 2.3 ms | 10 万行 |
| `ALTER COLUMN id TYPE bigint`（原 `int`） | 换（16414 → 16422） | 7.1 MB | 74 ms | 10 万行 |
| `RENAME COLUMN` | 不变 | 440 B | 亚毫秒 | — |
| `ALTER COLUMN ... SET DEFAULT` | 不变 | 1.2 kB | 亚毫秒 | — |
| `ADD CONSTRAINT ... CHECK (...) NOT VALID` | 不变 | 极小 | 3.8 ms | 100 万行 |
| `SET LOGGED` / `SET UNLOGGED` | 换 | 全量 | O(n) | 文档明确要重写 |
| `SET TABLESPACE` | 换 | 全量 | O(n) | 复制到新位置 |

"重写"在文件层面的动作是四步，缺一步就会漏算代价：

1. 按新的行布局建一个**新 relfilenode** 文件（同一个表 OID、不同文件名），数据逐行读旧写新。
2. **TOAST 表跟着换**。实测主表 `16505 → 16510`，它挂的 TOAST 关系 OID 没变（还叫 `pg_toast_16505`），但 `relfilenode` 从 `16508` 变成 `16513`——只盯主表文件名会以为 TOAST 没动。
3. **所有索引重建**，不是就地改。索引项里存的是实际值，行布局一变全部作废。
4. commit 之后旧文件才 `unlink`。所以重写期间**新旧两份数据同时占盘**，磁盘要预留接近一倍空间。

这条链路也解释了为什么 `VACUUM FULL` 与 `CLUSTER` 看起来"只是整理"，实际却是全表重写：它们同样分配新 relfilenode（见 [Storage](/docs/CS/DB/PostgreSQL/Storage.md) 的 relfilenode 一节）。想在不停写的前提下做同样的整理，只能走逻辑复制式重建（`pg_repack` 一类工具），代价从"锁"换成"双写与触发器"。

![DDL 的两条路径：改 catalog 还是重写文件](./img/ddl-catalog-vs-rewrite.svg)

<p style="text-align: center;">图 1. ddl-catalog-vs-rewrite：左边一条只动 pg_class / pg_attribute 的元数据路径，relfilenode 不变、WAL 几百字节；右边一条新建 relfilenode、逐行搬运、TOAST 与索引一起重建、commit 后才删旧文件的路径。中间的判据是 relfilenode 有没有变，入口通常是默认值表达式或类型是否二进制兼容。</p>

## When a Default Forces a Rewrite

PG 11 之后，"加列带默认值"不再必然重写，判据是**默认值表达式的易变性**（`pg_proc.provolatile`）：

| 表达式 | `provolatile` | 加列行为 |
| :--- | :--- | :--- |
| `0`、`'x'`、`now()` | `i` / `s` | 只记进 `pg_attribute.atthasmissing` + `attmissingval`，读的时候补上 |
| `clock_timestamp()`、`random()`、`nextval()` | `v` | 必须逐行求值，整表重写 |

实测三个函数：`now` 是 `s`（stable）、`clock_timestamp` 与 `random` 是 `v`（volatile）。所以"用 `now()` 做默认值不重写、用 `clock_timestamp()` 会重写"不是实现巧合，而是同一套规则的两个结果。

```sql
ALTER TABLE d1 ADD COLUMN b int DEFAULT 0;                       -- relfilenode 不变，WAL 0
ALTER TABLE d1 ADD COLUMN c timestamptz DEFAULT clock_timestamp(); -- relfilenode 变，WAL 25 MB
```

`attmissingval` 是"整表所有旧行共用同一个值"的存储位，一行只占一个 datum，不是每行补一个字段。这带来两个可观察后果：

- 表文件大小不变（实测 `13,656,064` 字节前后一致），新列只在新写入的行里占空间。
- 一旦有行被更新，该行的新版本就会真的写上这个值；`VACUUM` 之后 `attmissingval` 仍然有效，只有当所有行都被重写过，它才失去意义（但不会自动被清掉）。

`ADD COLUMN ... NOT NULL DEFAULT 常量` 同样走元数据路径：缺失值满足 `NOT NULL`，不需要校验。反过来，`ADD COLUMN ... NOT NULL` **不带**默认值会直接失败——旧行没有值可填。

## Lock Levels You Cannot Avoid

DDL 的锁几乎都是 `ACCESS EXCLUSIVE`，但"持有时间"差别是数量级的。在事务里执行后直接查 `pg_locks`：

| 语句 | 实测锁模式 | 持有时长 |
| :--- | :--- | :--- |
| `ADD COLUMN`（常量默认） | `AccessExclusiveLock` | catalog 提交即放，毫秒 |
| `ALTER COLUMN ... SET NOT NULL` | `AccessExclusiveLock` | 取决于是否要扫表 |
| `ADD CONSTRAINT ... NOT VALID` | `AccessExclusiveLock` | 只改 catalog，毫秒 |
| `VALIDATE CONSTRAINT` | `ShareUpdateExclusiveLock` | 全程扫表，但**不挡读写** |
| `CREATE INDEX`（非并发） | `ShareLock` | 全程建索引，挡写不挡读 |
| `TRUNCATE` | `ShareLock` + `AccessExclusiveLock` | 瞬时，但要等所有读者退出 |

关键区别不是"拿了什么锁"，而是**锁在等谁**。`ADD COLUMN` 拿的是最强锁，但只要没人在长事务里持有该表的任何锁，它立刻拿到、立刻放掉；重写型 `ALTER` 拿同一把锁却要握几百毫秒到几十分钟，后面排队的 `SELECT` 全部堵住——`ACCESS EXCLUSIVE` 与所有模式冲突，包括 `ACCESS SHARE`。

所以线上迁移脚本的第一行永远是超时护栏，而不是语句本身：

```sql
SET lock_timeout = '3s';
ALTER TABLE big ADD COLUMN c int;
-- 失败就重试，不要在拿不到锁时无限等待，
-- 否则一个 DDL 会把后面所有查询排在自己身后
```

`lock_timeout` 只限制"等锁"，不限制"持锁"。重写型操作真正需要的是"缩短持锁时间"，这只能靠换实现方式：加列改元数据、约束分两段、索引用 `CONCURRENTLY`。

![一把强锁的两种寿命](./img/ddl-lock-window.svg)

<p style="text-align: center;">图 2. ddl-lock-window：同一条 ACCESS EXCLUSIVE，上面是 catalog 操作的毫秒窗口，下面是重写型操作的长窗口及其排队者；最下方是两段式约束把长窗口拆成"瞬时 AE + 长时间的 SUE 扫描"，扫描期间读写照常。</p>

## NOT VALID: Splitting One Lock Into Two

约束是唯一能把"扫全表"和"拿强锁"拆开的机制。两段式走法：

```sql
-- 第一段：只登记定义，不校验存量行（AE，毫秒）
ALTER TABLE nn2 ADD CONSTRAINT nn2_v_notnull CHECK (v IS NOT NULL) NOT VALID;
-- 第二段：扫表校验，失败则该约束永远停在未验证状态（SUE，可并发读写）
ALTER TABLE nn2 VALIDATE CONSTRAINT nn2_v_notnull;
```

判据是 `pg_constraint.convalidated`：

| 阶段 | `convalidated` | 实测耗时（100 万行） |
| :--- | :--- | :--- |
| `ADD ... NOT VALID` 之后 | `f` | 3.8 ms |
| `VALIDATE CONSTRAINT` 之后 | `t` | 58.3 ms |

`NOT VALID` 的语义是"新写入必须满足，存量行先信你"。校验期间新插入的行由约束本身把关，所以 `VALIDATE` 只需要面对历史数据，不会与并发写冲突——这也是它敢只用 `ShareUpdateExclusiveLock` 的原因。

真正省下来的是那条更贵的路：`SET NOT NULL` 本来要扫全表，但**只要存在一条已验证的、能证明该列非空的 `CHECK`，它就跳过扫描**：

| 做法 | 实测耗时（100 万行） |
| :--- | :--- |
| 直接 `ALTER COLUMN v SET NOT NULL` | 46.4 ms（全表扫描） |
| 先 `NOT VALID` + `VALIDATE`，再 `SET NOT NULL` | 1.8 ms（读 catalog 就够） |

这个优化要求 `CHECK` 的表达式能被规划器识别成"蕴含非空"（`v IS NOT NULL` 这种直接形式）。写成 `coalesce(v,'') <> ''` 就认不出来，`SET NOT NULL` 照样扫表——三段式白做。

两个边界要说清：

- `NOT VALID` 只对 `CHECK` 与 `FOREIGN KEY` 有效。`UNIQUE` / `PRIMARY KEY` 建约束时必须校验全表，只能靠 `CREATE INDEX CONCURRENTLY` + `ADD CONSTRAINT ... USING INDEX` 绕。
- `VALIDATE` 失败不会把约束删掉，只把错误抛给你，`convalidated` 仍是 `f`。重试前要先修数据，或者 `DROP CONSTRAINT` 重来。

## UNLOGGED, TEMP, and What They Skip

三种持久性由 `pg_class.relpersistence` 标记：`p`（普通）、`u`（unlogged）、`t`（临时）。差别全在"写不写 WAL"和"崩溃后还在不在"：

| 维度 | `p` 普通表 | `u` unlogged | `t` 临时表 |
| :--- | :--- | :--- | :--- |
| WAL | 全量 | **几乎不写**（只有 catalog） | 不写 |
| 崩溃恢复后 | 完好 | **被清空**（重启时重置） | 消失 |
| 流复制 | 同步到备库 | 不同步（备库上同样为空） | 不同步 |
| 存在位置 | 数据库目录 | 数据库目录 | 会话私有 schema |
| 典型用途 | 业务表 | 可重建的中间结果、批量导入暂存 | 会话内临时计算 |

30 万行同一份数据的实测：

| 表 | WAL 量 | 表大小 |
| :--- | :--- | :--- |
| 普通表 `lg` | 28 MB | 20 MB |
| `UNLOGGED` 表 `ul` | 11 kB | 20 MB |

数据量一样、大小一样，WAL 差三个数量级——`UNLOGGED` 的写入几乎只产生提交记录。代价是**崩溃即清空**：不是"可能丢最后几条"，而是整表被重置为空，靠的是启动时对 `relpersistence = 'u'` 的关系做一次 `ResetUnloggedRelations`。它的索引也自动是 unlogged，不需要单独声明。

临时表还多一层隔离：每个会话有自己的临时 schema（`pg_my_temp_schema()`，实测 `16450`），同名临时表在不同会话里互不可见；`search_path` 里 `pg_temp` 的位置决定了它会不会遮蔽同名普通表。`ON COMMIT DROP` 有一个容易踩的点——在自动提交模式下，`CREATE TEMP TABLE ... ON COMMIT DROP` 自己就是一个事务，建完立刻提交、立刻删除：

```text
CREATE TABLE
ERROR:  relation "tt2" does not exist     -- 下一条语句已经找不到它
```

要在多语句脚本里用它，必须包在显式事务里。

## Sequences and Identity

序列不是事务性对象，这是所有"ID 空洞"的根源：

```sql
CREATE TABLE idn (id bigint GENERATED ALWAYS AS IDENTITY, v int);
INSERT INTO idn(v) VALUES (1), (2);
BEGIN; INSERT INTO idn(v) VALUES (3); ROLLBACK;   -- 3 已经消耗掉
INSERT INTO idn(v) VALUES (4);
```

```text
 id  | 1, 2, 4        -- 空洞
 last_value | 4       -- 序列不跟着回滚
```

`GENERATED ALWAYS` 与 `BY DEFAULT` 的差别只在"能不能显式写"：

| 写法 | 显式插入 | 报错 |
| :--- | :--- | :--- |
| `GENERATED ALWAYS` | 拒绝 | `cannot insert a non-DEFAULT value into column "id"`，HINT 指向 `OVERRIDING SYSTEM VALUE` |
| `GENERATED ALWAYS` + `OVERRIDING SYSTEM VALUE` | 允许 | 序列值不推进 |
| `GENERATED BY DEFAULT` | 允许 | — |

`OVERRIDING SYSTEM VALUE` 是数据迁移、逻辑复制回放的必需品：备端表也是 `ALWAYS`，不带这个子句的 `INSERT` 会被拒绝。

与 `serial` 相比，`identity` 的优势不在功能而在归属：序列由列拥有（`ALTER TABLE ... DROP COLUMN` 时一起删），权限跟着表走，不需要单独 `GRANT USAGE ON SEQUENCE`；`serial` 则是"默认值 + 一个独立序列对象"，忘了给序列授权就会出现"表有 `INSERT` 权限但 `nextval` 报 `permission denied`"（见 [Security](/docs/CS/DB/PostgreSQL/Security.md)）。

`CACHE` 是性能与空洞的交换：每个会话一次预取 `cache` 个值，缓存值在会话结束或实例崩溃时丢弃，于是空洞变成"一次一段"。高并发短连接场景下 `CACHE 1` 会让序列成为热点页（每次 `nextval` 都要写 WAL，序列每 32 个值记一次日志，`SEQ_LOG_VALS`），而 `CACHE 100` 把写放大摊薄 100 倍——代价是崩溃后最多丢 100 个 ID。

## Enum, Domain, and Range

三种用户自定义类型，规则密度完全不同。

**enum** 的值有固定顺序，顺序就是定义顺序，加值只能插在指定位置：

```sql
CREATE TYPE mood AS ENUM ('sad', 'ok', 'happy');
ALTER TYPE mood ADD VALUE 'great' BEFORE 'happy';
-- enum_range → {sad,ok,great,happy}
```

两条硬限制：

| 限制 | 现象 |
| :--- | :--- |
| 新值在**同一个事务**里不能用 | `ERROR: unsafe use of new value "meh" of enum type mood`，HINT 提示先提交 |
| 值**删不掉**，只能改名或整个类型重建 | 没有 `DROP VALUE`，`ALTER TYPE ... RENAME VALUE` 可以改标签 |

所以"给枚举加一个状态"必须先提交加值语句，再用新值；迁移脚本把 `ADD VALUE` 和 `UPDATE ... SET status='新值'` 写在同一个事务里，一定失败。另一个反直觉点是比较走的是**定义顺序**而不是字典序，`ORDER BY status` 得到的是业务顺序（`sad < ok < great < happy`），这对状态机很合适，对"按字母排序"则是灾难。

**domain** 是带约束的类型，赋值即检查：

```sql
CREATE DOMAIN posint AS int CHECK (VALUE > 0);
INSERT INTO dt VALUES (0);
-- ERROR: value for domain posint violates check constraint "posint_check"
```

`pg_typeof()` 返回的是 `posint` 而不是 `int`，所以 `information_schema` 与驱动看到的类型名也是域。它的价值是"规则跟着类型走"：几十张表共用一个"正数"概念时，改一处域定义就改全部，不用逐表改 `CHECK`。代价是每行每列赋值都要跑一次约束表达式，`NOT NULL` 域还会让列级 `NOT NULL` 变得冗余。

**range** 类型（`int4range`、`tsrange`、`daterange`）自带 opclass，`&&`、`@>`、`-|-` 这些运算符能直接走 GiST 索引，是排班、房间预订、版本有效期这类"区间重叠"问题的标准解法；分区表用它做分区键时，边界判断直接复用同一套运算符（见 [Partition](/docs/CS/DB/PostgreSQL/Partition.md)）。

## Collation Is Part of the Column Definition

排序规则不是会话级装饰，它写在列上，并被索引继承：

```sql
CREATE COLLATION ci (provider = icu, locale = 'und-u-ks-level2', deterministic = false);
CREATE TABLE ct (v text COLLATE ci);
```

`deterministic = false` 意味着"比较时忽略大小写与重音差异"，于是等值判断的语义变了：

| 观察 | 结果 |
| :--- | :--- |
| `WHERE v = 'aLiCe'`（表里有 `Alice`/`alice`/`ALICE`） | 命中 **3 行** |
| 在其上建唯一索引 | `ERROR: could not create unique index "ct_v_uniq"`，`Key (v)=(Alice) is duplicated` |

第二条正是"大小写不敏感唯一约束"的实现方式：非确定性 collation + 唯一索引，数据库层面直接挡住 `Alice`/`alice` 共存，不需要应用层 `lower()` + 函数索引。

三个操作层面的后果：

- **改列 collation 要重建索引**。索引的物理顺序由 collation 决定，`ALTER TABLE ... ALTER COLUMN ... TYPE text COLLATE "C"` 会重写表并重建全部索引，与改类型的代价同级。
- **libc 与 ICU 不可互换**。`provider = libc` 依赖操作系统 locale 版本，跨机器、跨 glibc 升级就可能排序变化；ICU 把规则收进 `locale` 字符串里，可移植性好，但要求编译时开启 ICU。
- **`pg_upgrade` 不判断 collation 漂移**。它把定义原样搬过去，旧集簇用 glibc、新集簇用 ICU 这种不一致不会报错（见 [Upgrade](/docs/CS/DB/PostgreSQL/Upgrade.md)）。升级前后必须自己比对 `pg_collation` 与列的 collation 归属。

`COLLATE "C"` 仍是"最快且最稳定"的选择：按字节比较，不依赖任何 locale 库，适合纯 ASCII 的标识符、哈希键、日志字段；代价是中文按 UTF-8 字节序排，不是拼音序。

## Common Pitfalls

- **`ADD COLUMN ... DEFAULT now()` 不重写，`DEFAULT clock_timestamp()` 重写**。判据是表达式的 `provolatile`，不是"有没有默认值"。
- **`ALTER COLUMN ... TYPE varchar(64)` 不重写，`int → bigint` 重写**。前者只是放宽 typmod（二进制兼容），后者每个值都要重新编码。
- **只盯主表 relfilenode，漏掉 TOAST**。重写时 TOAST 关系的 `relfilenode` 也会变，而它的 OID 名（`pg_toast_<oid>`）不变，很容易看漏。
- **`NOT VALID` 之后忘了 `VALIDATE`**。约束停在 `convalidated = f`，`pg_dump` 会把 `NOT VALID` 原样带到新库，`SET NOT NULL` 也享受不到跳过扫描的优化。
- **`UNLOGGED` 当"性能开关"用在业务表上**。崩溃后整表清空，而且它不进流复制——备库切主之后这张表是空的。
- **`CREATE TEMP TABLE ... ON COMMIT DROP` 在自动提交下立刻消失**，后续语句报 `relation does not exist`。
- **枚举加值与使用写在同一事务**：`unsafe use of new value`。加值单独提交，或者整个迁移拆两步。
- **`SET NOT NULL` 依赖的 `CHECK` 表达式要写成 `IS NOT NULL`**，复杂表达式规划器认不出"蕴含非空"，照样全表扫。
- **改 collation 等于重建索引**，`ALTER COLUMN ... TYPE ... COLLATE` 不要放在业务高峰。

## Counterintuitive Points

- 最贵的 DDL 与最便宜的 DDL 用同一把锁、同一条语法。区分它们的不是语句类型，而是 `relfilenode` 是否变化。
- `ACCESS EXCLUSIVE` 本身不慢，慢的是**持有时长**；`lock_timeout` 防的是排队，不防持锁。
- `VALIDATE CONSTRAINT` 扫全表却只用 `ShareUpdateExclusiveLock`，因为新数据由约束自己保证，它只需要处理历史。
- `SET NOT NULL` 可以完全不扫表——前提是你能先证明它非空，而这个证明必须是一条**已验证**的 `CHECK`。
- `UNLOGGED` 省掉的是 WAL 不是空间，表大小与普通表一模一样。
- 序列值一旦取出就不属于任何事务，回滚不会归还；ID 空洞是设计特性，不是 bug。
- 非确定性 collation 让 `=` 不再是字节相等，唯一索引因此能承担"忽略大小写"的业务语义。
- `pg_typeof()` 对域返回域名，所以同一个 `int` 在驱动里可能看到两种类型名。

## Links

- [Storage](/docs/CS/DB/PostgreSQL/Storage.md)
- [Lock](/docs/CS/DB/PostgreSQL/Lock.md)
- [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)
- [Index](/docs/CS/DB/PostgreSQL/Index.md)
- [Partition](/docs/CS/DB/PostgreSQL/Partition.md)
- [Upgrade](/docs/CS/DB/PostgreSQL/Upgrade.md)

## References

1. [PostgreSQL 官方文档: Data Definition](https://www.postgresql.org/docs/18/ddl.html)
2. [PostgreSQL 官方文档: ALTER TABLE](https://www.postgresql.org/docs/18/sql-altertable.html)
3. [PostgreSQL 官方文档: Modifying Tables](https://www.postgresql.org/docs/18/ddl-alter.html)
4. [PostgreSQL 官方文档: Enumerated Types](https://www.postgresql.org/docs/18/datatype-enum.html)
5. [PostgreSQL 官方文档: Collation](https://www.postgresql.org/docs/18/collation.html)
6. [PostgreSQL 官方文档: CREATE DOMAIN](https://www.postgresql.org/docs/18/sql-createdomain.html)
