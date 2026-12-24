## Introduction

触发器不是"业务逻辑层"，它是**执行器的一条边**：语句在处理每一行（或整条语句）时，按固定顺序把控制权交给你写的函数。理解它只需要回答三个问题——**什么时候烧（时机与粒度）、烧几次（行还是语句、要不要迁移表）、看到的是哪一版行（并发下的 EPQ）**。这三个问题的答案全部写在 `CREATE TRIGGER` 的子句里，也全部能在 `pg_trigger` 里查回来。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18.6（`postgres:18` 容器，aarch64） |
| 实测内容 | 触发顺序、`WHEN` 闸门、`BEFORE` 改 `NEW`、迁移表、延迟约束触发器、事件触发器、异常块开销 |
| 核实日期 | 2026-12-23 |

本页讲"触发时机与代价"。行版本与 `EvalPlanQual` 的底层见 [Lock](/docs/CS/DB/PostgreSQL/Lock.md)；子事务与提交路径见 [Transaction](/docs/CS/DB/PostgreSQL/Transaction.md)；DDL 重写与 `table_rewrite` 事件的交集见 [DDL](/docs/CS/DB/PostgreSQL/DDL.md)。

## The Firing Model

时机与粒度组成一张 3 × 2 的表，能写的组合只有五种：

| 时机 | `FOR EACH ROW` | `FOR EACH STATEMENT` |
| :--- | :--- | :--- |
| `BEFORE` | 能改 `NEW`；返回 `NULL` 跳过该行 | 语句开始前一次；改不了任何行 |
| `AFTER` | 行已落盘后入队；返回值被忽略 | 语句全部行处理完后一次 |
| `INSTEAD OF` | 只用于视图，替代原操作 | 不可用 |

同一事件挂多个触发器时，**按触发器名字的字典序**执行，不是创建顺序：

```sql
CREATE TRIGGER z_row BEFORE INSERT ON tg FOR EACH ROW EXECUTE FUNCTION f_row();
CREATE TRIGGER a_row BEFORE INSERT ON tg FOR EACH ROW EXECUTE FUNCTION f_row();
CREATE TRIGGER m_row AFTER  INSERT ON tg FOR EACH ROW EXECUTE FUNCTION f_row();
INSERT INTO tg VALUES (1, 10);
```

```text
 a_row → z_row → m_row
```

`z_row` 先建却后跑，因为 `a_row` 字典序在前。想让某个触发器先跑，改名字加前缀（`00_`、`10_`）是唯一手段——这是运维脚本里最常见的"隐式依赖"。

三类触发器的相对位置也是固定的：**所有 `BEFORE ROW` → 行操作 → 所有 `AFTER ROW`（排队，语句末统一执行）→ 所有 `AFTER STATEMENT`**。用一条影响三行的 `UPDATE` 验证：

```text
 s_row [ROW] | s_row [ROW] | s_row [ROW] | s_stmt [STATEMENT] | s_tt [STATEMENT, rows=3]
```

行级跑了三次、语句级各一次，带迁移表的那条能看到本次影响的全部 3 行。

`WHEN` 子句是一道**函数调用之前**的闸门，条件不成立时函数根本不会被调用：

| 条件 | 函数调用次数 |
| :--- | :--- |
| `WHEN (NEW.v > 100)`，插入 `v = 5` | 0 |
| 同上，插入 `v = 500` | 1 |

这与"函数里写 `IF ... THEN RETURN NULL`"有本质区别：后者已经付出了函数调用与 PL/pgSQL 解释器启动的成本。高频写入的表上，把过滤条件写进 `WHEN` 是唯一免费的做法。

![一条 UPDATE 里触发器的固定顺序](./img/trg-firing-order.svg)

<p style="text-align: center;">图 1. trg-firing-order：一条影响多行的 UPDATE 从左到右经过 BEFORE ROW、行写入、AFTER ROW 队列、AFTER STATEMENT；WHEN 是函数调用前的闸门，名字字典序决定同层内的先后。</p>

## What a BEFORE Trigger Can Change

`BEFORE ROW` 拿到的是**尚未写入的 `NEW` 元组**，改它就是改将要落盘的值：

```sql
CREATE FUNCTION f_before_mod() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN NEW.v := NEW.v * 10; RETURN NEW; END $$;
-- 插入 v = 7，表里存的是 70
```

三个必须知道的边界：

- **返回 `NULL` 会静默跳过这一行**，既不报错也不写入。审计、脱敏这类"条件性拦截"用它，但排查"数据为什么少了"时要先想到它。
- **改主键会牵连 `AFTER` 触发器**。`AFTER ROW` 的 `OLD` 是修改前的值、`NEW` 是修改后的值，外键或下游同步逻辑按 `OLD` 找原行就会找错。
- **`BEFORE` 里的 `SELECT` 看不到本语句已经处理过的行**。同一条 `INSERT ... SELECT` 或 `UPDATE` 的多个行在同一个命令 ID 下，彼此不可见；要做"逐行累加"必须用迁移表或 `AFTER STATEMENT`，否则结果依赖于行的处理顺序，而那个顺序是不保证的。

`AFTER ROW` 的返回值没有意义（返回什么都忽略），它拿到的 `NEW` 是**已经写进堆里**的元组。

## Transition Tables: One Snapshot Per Statement

迁移表把"本次语句改动的所有行"打包成两个临时关系，交给语句级触发器：

```sql
CREATE TRIGGER s_tt AFTER UPDATE ON st
  REFERENCING OLD TABLE AS oldtab NEW TABLE AS newtab
  FOR EACH STATEMENT EXECUTE FUNCTION stmt_trg();
```

函数里可以直接 `SELECT ... FROM newtab`（实测 `rows=3`）。它解决的是"逐行触发器做批量判断"的性能问题：一次 `UPDATE` 影响 10 万行时，行级触发器要被调用 10 万次，而迁移表只调用一次、扫一遍临时关系。

限制集中在"只允许 AFTER"这一条上：

| 写法 | 结果 |
| :--- | :--- |
| `BEFORE ... REFERENCING NEW TABLE` | `ERROR: transition table name can only be specified for an AFTER trigger` |
| 视图上的 `INSTEAD OF` + 迁移表 | 不支持 |
| 同一事件挂多个带迁移表的触发器 | 允许，各自拿一份快照 |

迁移表是**语句级快照**，不是"实时视图"：函数里再往同一张表写数据，不会出现在 `newtab` 里。另外它占内存/临时文件，批量 `UPDATE` 上千万行时这份快照本身就是一笔开销，`EXPLAIN` 看不到它。

## AFTER Triggers and the Version They See

`AFTER ROW` 不是"行写入后立刻执行"，而是**把事件塞进队列，等整条语句的行处理完再逐条出队执行**。这带来两个反直觉的后果：

- **`AFTER` 里读表可能看到比自己新的数据**。队列执行时其他事务可能已经提交，`READ COMMITTED` 下每条语句拿新快照，于是"触发器里的 `SELECT` 与触发它的那条语句看到的不是同一个世界"。
- **并发更新会触发 EPQ 重检**。排队时记下的是元组标识；出队时如果该行已被其他事务更新，执行器会取**最新版本**、用它重新求值 `WHEN`，条件不再成立就跳过这次触发。这套机制与 `SELECT FOR UPDATE` 的 `EvalPlanQual` 是同一套（见 [Lock](/docs/CS/DB/PostgreSQL/Lock.md)）。

因此 `AFTER` 触发器里绝不能假设"`NEW` 就是表里当前的值"。要判断"这行是否还是我处理时的样子"，只能自己带版本列（`xmin`、`updated_at`）比对。

失败语义也在这里：`AFTER` 触发器抛错会回滚**整条语句**（包括该语句已经改过的所有行），而不是只回滚触发它的那一行。

![AFTER 队列、EPQ 与延迟约束触发器](./img/trg-after-epq.svg)

<p style="text-align: center;">图 2. trg-after-epq：AFTER ROW 事件入队，语句结束才逐条出队；出队时元组被并发改过就走 EPQ 取最新版本、重算 WHEN，条件不成立则跳过；延迟约束触发器则把出队点推到 COMMIT。</p>

## Constraint Triggers: The Deferred Variant

`CREATE CONSTRAINT TRIGGER` 只比普通 `AFTER` 多一个能力：**可以延迟到提交时执行**。

```sql
CREATE CONSTRAINT TRIGGER ct2_def AFTER INSERT ON ct2
  DEFERRABLE INITIALLY DEFERRED
  FOR EACH ROW EXECUTE FUNCTION ok_trg();
```

| 时刻 | 日志表条数 |
| :--- | :--- |
| 事务内 `INSERT` 之后、`COMMIT` 之前 | 0 |
| `COMMIT` 之后 | 1 |

它适合表达"跨多行/多表的不变量"——比如"订单明细总额必须等于订单头金额"，插入过程中间态本来就不满足，只能等全部写完再校验。代价是**错误在 `COMMIT` 才报**：应用必须能处理"提交失败"，而此时业务代码早已认为成功，重试逻辑要重新设计。这是它比普通 `AFTER` 少见的根本原因。

`SET CONSTRAINTS ALL IMMEDIATE` 可以临时把延迟约束提前到语句末，是调试这类触发器的常用手段。

## Event Triggers Watch DDL, Not Rows

事件触发器捕获的是**数据库对象的变更**，不是数据变更。四个事件点覆盖了 DDL 的一生：

| 事件 | 触发时机 | 典型用途 |
| :--- | :--- | :--- |
| `ddl_command_start` | 命令解析后、执行前 | 拦截（`RAISE EXCEPTION` 即拒绝该 DDL）、审计意图 |
| `ddl_command_end` | 命令执行成功后 | 记录改了什么、自动补授权 |
| `sql_drop` | 对象被删除时 | 清理关联资源、记录删除了哪些对象 |
| `table_rewrite` | 表即将被重写前 | 监控"哪条 ALTER 正在锁表重写"（见 [DDL](/docs/CS/DB/PostgreSQL/DDL.md)） |

`ddl_command_end` 里用 `pg_event_trigger_ddl_commands()` 能拿到结构化信息，实测三条 `NOTICE`：

```text
DDL 事件: CREATE TABLE | table | public.evtest
DDL 事件: ALTER TABLE  | table | public.evtest
DDL 事件: CREATE TRIGGER | trigger | s_tt2 on public.st
```

三个限制决定了它的适用面：**只有超级用户能创建**、**只覆盖 DDL 不覆盖 DML**、**函数只能返回 `event_trigger`**。它是"DDL 审计与合规"的正确落点——不需要在每个应用里埋点，也不可能被应用绕过。

## PL/pgSQL Exception Blocks Are Subtransactions

`BEGIN ... EXCEPTION ... END` 不是语法糖，它进来就开一个**子事务**，退出时提交或回滚这个子事务。这决定了它的能力与代价：

```sql
DO $$ DECLARE n int; BEGIN
  CREATE TEMP TABLE ex (i int);
  BEGIN
    INSERT INTO ex VALUES (1), (2);
    RAISE EXCEPTION 'boom';
  EXCEPTION WHEN others THEN NULL;   -- 只回滚这个块
  END;
  SELECT count(*) INTO n FROM ex;
  RAISE NOTICE '块内写入被回滚，外层还在：count=%', n;   -- count=0
END $$;
```

块内已做的写全部消失，块外的表还在——这正是"部分失败可恢复"的实现方式，也是它不能当 `try/catch` 逐行使用的理由。两万次循环的实测：

| 写法 | 耗时 |
| :--- | :--- |
| 每轮一个异常块，捕获除零 | 62.2 ms |
| 每轮一次普通加法 | 1.7 ms |

单次进入/退出子事务约 3 µs，是普通循环体的三十多倍。批量导入时给每行套一个异常块，吞吐会掉一个量级；正确做法是把异常处理提到"批"这一层。

另外三条边界：

- `GET STACKED DIAGNOSTICS` 只能在 `EXCEPTION` 块内读 `SQLSTATE`、`MESSAGE_TEXT`、`PG_EXCEPTION_CONTEXT`；`SQLERRM` 在外层拿到的是空。
- **事务已被标记为中止的错误救不回来**：死锁、序列化失败、`statement_timeout` 这类会终止整个事务，异常块拦不住，只能重试整个事务。
- 异常块里的 `RAISE` 会沿着块链向上找匹配的 `WHEN`，没有匹配就继续抛——所以"捕获所有"用 `WHEN others`，但滥用它会吞掉真正的 bug。

## Volatility Decides Where a Function May Appear

`VOLATILE` / `STABLE` / `IMMUTABLE` 不是注释，它决定优化器敢对这个函数做什么：

| 标记 | 语义 | 可否进索引 / 生成列 |
| :--- | :--- | :--- |
| `VOLATILE` | 每次调用都可能不同（`random()`、`clock_timestamp()`、触发器函数） | 不可以 |
| `STABLE` | 同一条语句内结果不变（`now()`、`current_user`） | 不可以 |
| `IMMUTABLE` | 参数相同则结果永远相同（`upper()`、`md5()`） | 可以 |

实测把两个"看起来没问题"的函数写进索引表达式，都被拒绝：

```text
CREATE INDEX ON it ((now()));      -- ERROR: functions in index expression must be marked IMMUTABLE
CREATE INDEX ON it ((random()));   -- 同上
```

`STABLE` 的关键在于"一条语句一个快照"：`now()` 在长事务里反复调用都返回事务开始时间，这就是为什么"用 `now()` 做默认值加列不重写"与"用 `clock_timestamp()` 会重写"（见 [DDL](/docs/CS/DB/PostgreSQL/DDL.md)）。

反过来的风险更值得记：**把 `VOLATILE` 函数错标成 `IMMUTABLE` 不会报错**，但索引里会存下第一次计算的结果，之后所有走该索引的查询都返回过期值，而顺序扫描的结果是对的——"同一张表两种答案"，排查成本极高。时区相关的函数（`to_char(ts, ...)` 依赖 `TimeZone`）是最常见的误标对象。

触发器函数本身必须是 `VOLATILE`（返回 `trigger`），`CREATE TRIGGER` 不接受 `STABLE`/`IMMUTABLE` 的函数；生成列的表达式则相反，必须 `IMMUTABLE`。

## Common Pitfalls

- **以为触发器按创建顺序执行**。实际是名字字典序，改名即改顺序；`z_` 开头的触发器永远排在 `a_` 后面。
- **`BEFORE` 返回 `NULL` 静默丢行**。不报错、不进日志，只在数据里少一行。
- **用行级触发器做批量统计**。10 万行就调用 10 万次，应该用 `AFTER STATEMENT` + 迁移表。
- **在 `BEFORE` 里 `SELECT` 同一张表做累加**。同一命令内的行互相不可见，结果依赖不保证的处理顺序。
- **`AFTER` 触发器里假设 `NEW` 等于表里的当前值**。并发更新会让它拿到旧元组，EPQ 只保证 `WHEN` 重算，不保证你的逻辑看到最新数据。
- **延迟约束触发器报错落在 `COMMIT`**。应用代码在提交前就返回成功，错误处理路径往往没写。
- **给每行套 `BEGIN ... EXCEPTION`**。每次约 3 µs 的子事务开销，批量场景直接掉一个量级。
- **把 `to_char(now(), ...)` 之类的函数标成 `IMMUTABLE` 建索引**。时区一变，索引与表就不一致了，且没有任何警告。
- **指望事件触发器拦 DML**。它只看 DDL；数据级约束要用 `CHECK`、`RULE` 或行级触发器。

## Counterintuitive Points

- 触发器名字是执行顺序的一部分，`CREATE TRIGGER` 的先后完全不影响结果。
- `WHEN` 不成立时函数一次都不调用，这比在函数里判断便宜一个函数调用的量级。
- `AFTER ROW` 的返回值被忽略，返回 `NULL` 也不会丢行——丢行只有 `BEFORE` 能做到。
- `AFTER` 触发器看到的世界可能比触发它的语句更新，这是 `READ COMMITTED` 下每条语句取新快照的直接结果。
- 迁移表只给 `AFTER` 用，`BEFORE` 想批量看行只能自己攒。
- 延迟约束触发器把"校验失败"从语句级推迟到事务级，错误处理的位置完全变了。
- 异常块是子事务，能回滚块内、救不回已中止的事务。
- 事件触发器的 `table_rewrite` 是唯一能在 `ALTER TABLE` 真正开始重写前插手的地方。

## Links

- [Lock](/docs/CS/DB/PostgreSQL/Lock.md)
- [Transaction](/docs/CS/DB/PostgreSQL/Transaction.md)
- [DDL](/docs/CS/DB/PostgreSQL/DDL.md)
- [Query](/docs/CS/DB/PostgreSQL/Query.md)
- [Security](/docs/CS/DB/PostgreSQL/Security.md)
- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)

## References

1. [PostgreSQL 官方文档: CREATE TRIGGER](https://www.postgresql.org/docs/18/sql-createtrigger.html)
2. [PostgreSQL 官方文档: Trigger Functions](https://www.postgresql.org/docs/18/trigger-definition.html)
3. [PostgreSQL 官方文档: PL/pgSQL Trigger Functions](https://www.postgresql.org/docs/18/plpgsql-trigger.html)
4. [PostgreSQL 官方文档: Event Triggers](https://www.postgresql.org/docs/18/event-triggers.html)
5. [PostgreSQL 官方文档: Function Volatility Categories](https://www.postgresql.org/docs/18/xfunc-volatility.html)
6. [PostgreSQL 官方文档: Trapping Errors](https://www.postgresql.org/docs/18/plpgsql-control-structures.html)
