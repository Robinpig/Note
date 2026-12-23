## Introduction

PostgreSQL 的权限不是一层，而是**三层门**：先能连上某个库（`CONNECT`），再能进某个 schema（`USAGE`），最后才能碰某张表上的某个动作（`SELECT`/`INSERT`/…）。三层里任何一层没给，后面的全白搭——这也是"我明明 GRANT 了表权限却还是 permission denied"的最常见原因。

三层之上还有两个行为层面的机制，决定了"给了权限之后到底能看到什么、以谁的身份做事"：行级安全（RLS）把权限细到行，`SECURITY DEFINER` 把执行身份换成函数定义者。两者都是**提权事故发生的地方**，所以本篇把它们和审计放在一起讲：权限模型负责"能不能"，RLS 与 definer 负责"以谁的身份、看到哪些行"，审计负责"事后能不能查到"。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（实测镜像 `postgres:18`，18.6） |
| 实测环境 | Docker 单容器，`postgres` 超级用户 + 三个测试角色（`app_user` / `app_owner` / `mallory`） |
| 核实日期 | 2026-12-22 |

## The Three Gates

| 门 | 权限 | 默认授予谁 | 检查时机 |
| :--- | :--- | :--- | :--- |
| 数据库 | `CONNECT` / `TEMP` / `CREATE` | `CONNECT`、`TEMP` 给 PUBLIC；`CREATE` 只给 owner | 建连时（`CONNECT`）、建临时表时（`TEMP`） |
| schema | `USAGE` / `CREATE` | `public` 给 PUBLIC `USAGE`，**不给 `CREATE`**（PG 15 起） | 解析对象名时（`USAGE`）、建对象时（`CREATE`） |
| 对象 | 表 `SELECT/INSERT/UPDATE/DELETE/TRUNCATE/REFERENCES/TRIGGER/MAINTAIN` 等 | 只给 owner | 解析/计划时算所需权限，执行前校验 |

实测三层的默认值（`postgres` 库里 `datacl` 为 NULL，即走默认；`public` schema 的 ACL 是 initdb 显式写入的）：

```sql
SELECT datacl, acldefault('d', (SELECT oid FROM pg_roles WHERE rolname = 'postgres'))
FROM pg_database WHERE datname = 'postgres';
-- datacl 为空（走默认） | {=Tc/postgres,postgres=CTc/postgres}
--                    ↑ PUBLIC 有 T(EMPORARY)、c(ONNECT)

SELECT nspacl, acldefault('n', (SELECT oid FROM pg_roles WHERE rolname = 'pg_database_owner'))
FROM pg_namespace WHERE nspname = 'public';
-- {pg_database_owner=UC/pg_database_owner,=U/pg_database_owner} | {pg_database_owner=UC/pg_database_owner}
--                                       ↑ PUBLIC 的 U 是 initdb 写进去的，默认值里并没有
```

最后一行值得停一下：`acldefault('n', ...)`（"schema 的出厂默认"）里**没有 PUBLIC**，而 `public` schema 实际带着 `=U`。这说明 `USAGE` 是 initdb 特意写进去的，`CREATE` 则是 PG 15 明确撤销的。

对一个新建的普通角色，三层的实际表现：

```sql
-- app_user 会话
CREATE TABLE public.t1(id int);        -- ERROR: permission denied for schema public
CREATE TEMP TABLE t2(id int);          -- CREATE TABLE（库级 TEMP 对 PUBLIC 开放）
CREATE SCHEMA app AUTHORIZATION app_user;
                                       -- ERROR: permission denied for database postgres（库级 CREATE 只给 owner）
```

ACL 的字母表（`relacl` 里那一串 `arwdDxtm` 就是它）：

| 字母 | 权限 | 作用对象 |
| :--- | :--- | :--- |
| `r` / `w` / `a` / `d` | `SELECT` / `UPDATE` / `INSERT` / `DELETE` | 表、视图 |
| `D` | `TRUNCATE` | 表 |
| `x` / `t` | `REFERENCES` / `TRIGGER` | 表 |
| `m` | `MAINTAIN`（PG 17+，`VACUUM`/`ANALYZE`/`REINDEX`/`CLUSTER` 等维护动作） | 表 |
| `U` / `C` | `USAGE` / `CREATE` | schema、序列（`U`） |
| `c` / `T` / `C` | `CONNECT` / `TEMPORARY` / `CREATE` | 数据库 |
| `X` / `U` | `EXECUTE` / `USAGE` | 函数（`X`）、类型与语言（`U`） |
| `s` / `A` | `SET` / `ALTER SYSTEM` | 参数（`pg_parameter_acl`，PG 15+） |

`/` 后面是授权者，`=` 前面为空表示 PUBLIC。例如 `{postgres=arwdDxtm/postgres,app_user=r/postgres}`：owner 全权，`app_user` 只读。

<div style="text-align: center;">

![三道门与默认值](./img/security-three-gates.svg)

</div>

<p style="text-align: center;">图 1. 三道门与默认值：库、schema、对象三层的默认授予各不相同，误判几乎都出在“以为它默认给了”；同一角色建临时表能过、建正式表不能过，差别就在 schema 那道门。</p>

## Roles Are Not Users

PG 里没有"用户"这个独立概念，只有一个东西——角色，能登录的角色才叫账号：

| 属性 | 作用 | 常被误解的点 |
| :--- | :--- | :--- |
| `LOGIN` | 能建连 | 没有 `LOGIN` 的角色只能被 `SET ROLE` 借用 |
| `INHERIT`（默认开） | 自动获得成员角色的权限 | **关掉它**之后必须显式 `SET ROLE`，权限才生效 |
| `SUPERUSER` | 绕过所有权限检查（包括 RLS） | 生产上除了运维账号不该有 |
| `CREATEDB` / `CREATEROLE` | 建库 / 建角色 | `CREATEROLE` 不等于"能管所有角色"，PG 16 起还要有 `ADMIN` 选项 |
| `BYPASSRLS` | 绕过行级安全 | 与 `SUPERUSER` 分开，可单独授予备份/报表账号 |
| `REPLICATION` | 建复制连接 | 还需要 `pg_hba` 里有 `replication` 条目 |

```sql
-- 组角色只装权限，不登录；业务角色登录后继承
CREATE ROLE readonly NOLOGIN;
GRANT USAGE ON SCHEMA app TO readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA app TO readonly;

CREATE ROLE report LOGIN PASSWORD '...' IN ROLE readonly;
SELECT pg_has_role('report', 'readonly', 'USAGE');   -- t：成员关系成立
```

预定义角色省掉大量逐表授权，且**动态生效**（新建的表也包含在内）：

| 角色 | 能力 | 用途 |
| :--- | :--- | :--- |
| `pg_read_all_data` / `pg_write_all_data` | 读 / 写所有表、视图、序列 | 备份、迁移、只读报表账号 |
| `pg_monitor` | 读全部统计视图与参数（含 `pg_stat_activity` 全量） | 监控采集 |
| `pg_read_all_settings` / `pg_read_all_stats` | 分别对应设置项 / 统计信息 | 细粒度监控 |
| `pg_signal_backend` | 取消/终止其他会话（非超级用户） | 运维救火 |
| `pg_checkpoint`（PG 15+） | 手动 `CHECKPOINT` | 备份前触发 |
| `pg_maintain`（PG 17+） | 对全库执行 `VACUUM`/`ANALYZE`/`REINDEX` | 维护脚本 |

## Default Privileges

`GRANT` 只对**已存在的对象**生效，这是最常被踩的一次：新建的表不会自动获得权限。`ALTER DEFAULT PRIVILEGES` 补的是这个缺口，但它有三个限定条件——**按创建者、按 schema、按对象类型**。

```sql
ALTER DEFAULT PRIVILEGES IN SCHEMA app GRANT SELECT ON TABLES TO app_user;
CREATE TABLE app.orders(id int, tenant text, amt numeric);
```

实测结果：默认权限落在 `pg_default_acl`（每个 schema 一条），新表建出来就带上了 `app_user=r`：

```sql
SELECT defaclrole::regrole, defaclnamespace::regnamespace, defaclobjtype, defaclacl
FROM pg_default_acl;
--  postgres | app | r | {app_user=r/postgres}

SELECT relname, relacl FROM pg_class WHERE relname = 'orders';
--  orders | {postgres=arwdDxtm/postgres,app_user=r/postgres}
```

三条边界，实测都成立：

| 边界 | 现象 | 对策 |
| :--- | :--- | :--- |
| 只管"这个创建者"建的对象 | 换个角色建表，默认权限不生效 | `ALTER DEFAULT PRIVILEGES FOR ROLE <creator> ...` |
| 只管"这个 schema" | 另一个 schema 里的同名表没有 `app_user=r` | 每个 schema 各配一条，或省掉 `IN SCHEMA` 全局配 |
| 只管"这个对象类型" | `TABLES` 不覆盖 `SEQUENCES` / `FUNCTIONS` | 三类各写一条；序列漏了会导致 `nextval` 失败 |

> [!NOTE]
>
> 迁移脚本里常见 `GRANT ... ON ALL TABLES IN SCHEMA` + `ALTER DEFAULT PRIVILEGES` 成对出现，缺一不可：前者补历史对象，后者管未来对象。两者都以**对象 owner 的身份**执行，否则默认权限挂在不相关的角色上，静默失效。

## Row-Level Security

RLS 解决的是"同一张表，不同租户/不同角色只能看到自己的行"。开启只需一句 `ENABLE ROW LEVEL SECURITY`，但真正决定行为的是**策略（policy）**与**表 owner 的身份**。

```sql
ALTER TABLE app.orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY p_tenant ON app.orders TO app_user
  USING      (tenant = current_setting('app.tenant', true))
  WITH CHECK (tenant = current_setting('app.tenant', true));
```

`USING` 与 `WITH CHECK` 的分工是唯一的理解难点：

| 子句 | 管哪一步 | 作用于 | 省略时 |
| :--- | :--- | :--- | :--- |
| `USING` | 这一行**能不能被看到/被选中** | `SELECT`、`UPDATE`/`DELETE` 的定位阶段 | `SELECT` 无策略即全拒 |
| `WITH CHECK` | 写进去的新行**合不合法** | `INSERT`、`UPDATE` 的新版本 | `UPDATE` 省略时**沿用 `USING`**；`INSERT` 省略时只受表级权限约束 |

实测四种行为（策略见上，表里有 `t1`/`t1`/`t2` 三行）：

```sql
-- 以 app_user 身份，SET app.tenant = 't1'
SELECT count(*) FROM app.orders;                 -- 2（只看到 t1）
RESET app.tenant;
SELECT count(*) FROM app.orders;                 -- 0（current_setting(...,true) 返回 NULL，策略恒假）
SET app.tenant = 't1';
INSERT INTO app.orders VALUES (4,'t2',40);       -- ERROR: new row violates row-level security policy
UPDATE app.orders SET tenant = 't2' WHERE id = 1;-- ERROR: 同上（USING 找得到行，WITH CHECK 不放行）
UPDATE app.orders SET amt = 99 WHERE id = 1;     -- UPDATE 1
```

`current_setting('app.tenant', true)` 的第二个参数很关键：带 `true` 时变量不存在返回 `NULL`（策略恒假、静默零行），不带则直接报 `unrecognized configuration parameter`。**生产上宁可报错也别静默零行**——静默零行会让"忘了设租户"的 bug 变成"数据丢了"的错觉。

策略在计划里是独立的一层过滤，和用户写的 `WHERE` 分开：

```sql
EXPLAIN (COSTS OFF) SELECT * FROM app2.orders WHERE amt > 0;
--  Seq Scan on orders
--    Filter: ((tenant = current_setting('app.tenant'::text, true)) AND (amt > '0'::numeric))
```

这正是 [Query](/docs/CS/DB/PostgreSQL/Query.md) 里 `securityQuals` 的落地形态：`USING` 表达式被追加到 `securityQuals`，`WITH CHECK` 变成 `withCheckOptions`，两者在 `src/backend/rewrite/rowsecurity.c` 里分头挂载：

```c
	/*
	 * For SELECT, UPDATE and DELETE, add security quals to enforce the USING
	 * policies.  These security quals control access to existing table rows.
	 * Restrictive policies are combined together using AND, and permissive
	 * policies are combined together using OR.
	 */

	get_policies_for_relation(rel, commandType, user_id, &permissive_policies,
							  &restrictive_policies);

	if (commandType == CMD_SELECT ||
		commandType == CMD_UPDATE ||
		commandType == CMD_DELETE)
		add_security_quals(rt_index,
						   permissive_policies,
						   restrictive_policies,
						   securityQuals,
						   hasSubLinks);
```

```c
		add_with_check_options(rel, rt_index,
							   commandType == CMD_INSERT ?
							   WCO_RLS_INSERT_CHECK : WCO_RLS_UPDATE_CHECK,
							   permissive_policies,
							   restrictive_policies,
							   withCheckOptions,
							   hasSubLinks,
							   false);
```

多个策略的组合规则就藏在那段注释里：**PERMISSIVE 之间用 `OR`，RESTRICTIVE 之间用 `AND`**，最终是"至少满足一个 PERMISSIVE"并且"满足全部 RESTRICTIVE"。默认建出来的策略都是 PERMISSIVE，需要"额外加一道闸"时用 `AS RESTRICTIVE`。

### Who Bypasses the Policy

| 主体 | 是否受策略约束 | 说明 |
| :--- | :--- | :--- |
| 普通角色（被策略覆盖） | 是 | 只看到策略允许的行 |
| 表 owner | **否**（默认） | 这是 RLS 最大的坑 |
| 表 owner + `FORCE ROW LEVEL SECURITY` | 是 | 但**没有 `TO owner` 的策略时等于全拒** |
| `SUPERUSER` / `BYPASSRLS` | 否 | `FORCE` 也管不住 |

实测（owner 特意用非超级用户 `app_owner`，因为超级用户永远绕过，`FORCE` 对它无效）：

```text
SET ROLE app_owner; SELECT count(*) FROM app2.orders;   -- 3   owner 默认绕过
ALTER TABLE app2.orders FORCE ROW LEVEL SECURITY;
SET ROLE app_owner; SELECT count(*) FROM app2.orders;   -- 0   没有 TO app_owner 的策略 = 全拒
```

所以 `FORCE` 不是"给 owner 也开一道门"，而是"把 owner 拉进策略体系"——要么给 owner 补一条策略，要么别指望它还能读全表。备份账号用 `BYPASSRLS` 比用 owner 更安全，因为前者的意图是显式的。

另外三个容易翻车的点：

- **默认拒绝**：开了 RLS 却没有任何策略，普通角色看到 0 行，不报错。
- **`row_security = off`**：不会绕过策略，而是在"策略会过滤行"时**直接报错**。`pg_dump` 默认这么干，所以带 RLS 的库导出要加 `--enable-row-security`，否则导出中断。
- **视图默认以 owner 权限执行**：`CREATE VIEW` 出来的视图绕过调用者的 RLS，等于开了个后门。PG 15+ 用 `WITH (security_invoker = on)` 让视图按调用者身份执行，这也是列级脱敏视图必须加的参数。

RLS 的代价在计划上也看得见：策略表达式是每行都要算的过滤条件，**索引能不能用上取决于策略表达式怎么写**——`tenant = current_setting(...)` 是稳定的可索引条件（配合 `(tenant, ...)` 前缀索引），而 `tenant = ANY (string_to_array(...))` 这类函数调用往往退化成全表扫。

## SECURITY DEFINER

默认函数以调用者身份执行（`SECURITY INVOKER`）；`SECURITY DEFINER` 改成以**函数 owner** 身份执行。实现方式就是执行期换一次身份：

```c
		SetUserIdAndSecContext(fcache->userid,
							   save_sec_context | SECURITY_LOCAL_USERID_CHANGE);
```

函数返回时再换回来——中间那句 `set_config_with_handle(..., GUC_ACTION_SAVE, ...)` 解释了为什么 `SET search_path` 只在函数体内有效：

```c
	if (fcache->configNames != NIL)
		AtEOXact_GUC(true, save_nestlevel);
	if (OidIsValid(fcache->userid))
		SetUserIdAndSecContext(save_userid, save_sec_context);
```

这段在 `src/backend/utils/fmgr/fmgr.c` 的 `fmgr_security_definer()`。

### How Privilege Escalation Happens

`SECURITY DEFINER` 本身没错，错在**函数体里的名字解析依赖调用者的 `search_path`**。构造函数如下（owner 是 `postgres`，调用者是 `mallory`）：

```sql
CREATE TABLE sec2.audit_log(msg text);
CREATE FUNCTION sec2.rotate_unsafe() RETURNS void
LANGUAGE plpgsql SECURITY DEFINER AS $$
BEGIN
  INSERT INTO audit_log(msg) VALUES ('rotated by ' || session_user);  -- 没有 schema 前缀
END $$;
```

`mallory` 在自己 schema 里放一张同名表，再把 `mallory` 排到 `search_path` 最前，然后调用：

```text
 definer  |  caller
----------+---------
 postgres | mallory
```

```sql
SELECT sec2.rotate_unsafe();
-- 落点：mallory.audit_log | rotated by mallory
```

`mallory` 对 `sec2.audit_log` 没有任何写权限，却让 `postgres` 把数据写进了自己的表——这就是经典的 `search_path` 劫持。同一条函数加上 `SET search_path` 就写不歪：

```sql
CREATE FUNCTION sec2.rotate_safe() RETURNS void
LANGUAGE plpgsql SECURITY DEFINER SET search_path = sec2, pg_temp AS $$
BEGIN
  INSERT INTO audit_log(msg) VALUES ('rotated by ' || session_user);
END $$;
```

还有一个值得记的差异：`LANGUAGE sql` 的函数体在**创建时**就解析，所以上面那个 `INSERT INTO audit_log` 在 `postgres` 的 `search_path` 下找不到表，`CREATE FUNCTION` 直接失败（`ERROR: relation "audit_log" does not exist`）；`plpgsql` 的函数体到**运行时**才解析，于是漏洞成立。**SQL 语言函数不等于安全**——它只是把劫持时机从"调用时"挪到了"定义时"，定义时的 `search_path` 同样可能是污染的。

<div style="text-align: center;">

![SECURITY DEFINER 与 search_path 劫持](./img/security-definer-hijack.svg)

</div>

<p style="text-align: center;">图 2. SECURITY DEFINER 与 search_path 劫持：身份换成了 owner，名字解析仍按调用者的 search_path，于是没带前缀的 audit_log 落进了攻击者的表；修法是把解析规则钉死，而 SQL 函数只是把劫持时机挪到定义时。</p>

### Rules for Writing SECURITY DEFINER

| 规矩 | 原因 |
| :--- | :--- |
| 必写 `SET search_path = <schema>, pg_temp` | 不给调用者劫持名字的机会；`pg_temp` 放最后，避免临时表遮蔽 |
| 函数体内所有对象**带 schema 前缀** | 双保险，`search_path` 设错也不至于写错地方 |
| `REVOKE EXECUTE ON FUNCTION ... FROM PUBLIC` | 函数默认对 PUBLIC 可执行，等于给所有人一个提权入口 |
| owner 用专用的低权限角色 | owner 是超级用户时，函数就是一把万能钥匙 |
| 只做一件事，不接收 SQL 片段 | `EXECUTE format(...)` 拼接等于把注入面交给调用者 |
| `RETURNS SETOF` 里过滤行 | definer 函数返回的行不受调用者 RLS 约束，必须自己加条件 |

## Column Privileges and Masking

列级权限是"不给人看某一列"最轻的手段，粒度落在 `pg_attribute.attacl`：

```sql
GRANT SELECT (id, tenant) ON app.orders TO app_user;
-- pg_class.relacl 不变，权限记在列上
SELECT attname, attacl FROM pg_attribute
WHERE attrelid = 'app.orders'::regclass AND attacl IS NOT NULL;
--  id     | {app_user=r/postgres}
--  tenant | {app_user=r/postgres}
```

它的边界要清楚：列级 `SELECT` 只挡住"直接查这一列"，`SELECT *` 会因为包含未授权列而报错（这是好事，比静默返回 NULL 安全）。但**没有**列级的 `WHERE` 权限概念——能查 `id` 就能用 `WHERE id = ...` 探数据分布，所以真正敏感的场景应该走视图 + `security_invoker`，或干脆把敏感列拆表。

## Auditing

审计的目标是回答四个问题：**谁、什么时候、对什么、做了什么（以及成没成功）**。PG 自带的手段只覆盖前三个，第四个要靠 `pgaudit` 或应用层。

| 手段 | 记录内容 | 能力边界 |
| :--- | :--- | :--- |
| `log_statement = all\|ddl\|mod` | 语句文本 | 只回答"发了什么"，参数默认不进日志；失败语句只在 `ERROR` 附带的 `STATEMENT:` 行里出现，不成体系 |
| `log_min_duration_statement` | 超过阈值的语句 + 耗时 | 用于性能，不适合审计（漏掉快的） |
| `log_connections` / `log_disconnections` | 建连、断连、会话时长 | 回答"谁从哪来" |
| `log_line_prefix` | 每行前缀，配 `%u %d %a %h %p` | 没有它就很难把日志对到人 |
| `pgaudit` 扩展 | 对象级/会话级审计，含失败语句 | 需要 `shared_preload_libraries`，官方镜像**不含** |
| 触发器写审计表 | 自定义字段、可查询 | 只覆盖 DML，且写入者自己能改 |

`log_statement` 实测（`ALTER SYSTEM SET log_statement='all'` + `pg_reload_conf()`，SIGHUP 生效不用重启）：

```text
LOG:  statement: SELECT count(*) FROM mallory.audit_log;
```

一个容易漏的点：**绑定参数默认不记录**。`log_parameter_max_length` 默认 `-1`（不记录），只有扩展协议 + 打开它，日志里才会出现 `parameters: $1 = '...'`。所以"开了 `log_statement=all` 就有完整审计"是错觉——预编译语句的参数值全丢。

`pgaudit` 在官方镜像里装不上，实测：

```text
ERROR:  extension "pgaudit" is not available
HINT:  The extension must first be installed on the system where PostgreSQL is running.
```

它要的是系统层的扩展文件（发行版包或自编译），所以生产上的常规做法是自建镜像或装 `postgresql-18-pgaudit` 包，然后 `shared_preload_libraries = 'pgaudit'` 重启。`pgaudit` 的价值在于能记**失败**的语句（`ERROR: permission denied` 这类），而 `log_statement` 只记成功的。

自己用触发器做审计时，三条硬要求：审计表 `REVOKE UPDATE, DELETE, TRUNCATE ... FROM PUBLIC` 并只给专用角色 `INSERT`；触发器函数用 `SECURITY DEFINER`（否则写不进去）；审计表本身不能再被审计（否则递归）。写进去的字段至少要有 `session_user`、`current_user`、`inet_client_addr()`、`txid_current()`、`clock_timestamp()`、`TG_OP` 与新旧行。

## Connection-Level Controls

连进来的第一步其实是 `pg_hba.conf` 匹配——`local`/`host`/`hostssl`、`peer`/`scram-sha-256`/`cert`、`trust` 各自的语义与匹配顺序在 [Connections](/docs/CS/DB/PostgreSQL/Connections.md) 里讲透，这里只补安全视角的三条：

- `trust` 等于没有认证，容器镜像默认对本地 socket 用 `trust`，别把这个配置带到生产。
- `hostssl` 才能真正强制 TLS；只配 `host ... scram-sha-256` 时密码在明文链路上走。
- `pg_hba` 里每条规则的**第一条匹配**生效，`reject` 规则要写在放行规则**前面**。

## Common Pitfalls

1. **只 GRANT 表权限，忘了 schema `USAGE`**：报 `permission denied for schema ...`，而不是表。三层都要给。
2. **`GRANT ... ON ALL TABLES IN SCHEMA` 之后新建表没权限**：它只作用于已有对象，需要配套 `ALTER DEFAULT PRIVILEGES`。
3. **`ALTER DEFAULT PRIVILEGES` 挂了错误的创建者**：默认权限按"谁建对象"生效，`FOR ROLE` 写错就静默无效。
4. **序列忘了授权**：表有 `INSERT` 但 `nextval` 报 `permission denied for sequence`，`SERIAL`/`IDENTITY` 列都会踩。
5. **开了 RLS 却由 owner 跑查询**：owner 默认绕过策略，测试环境"看起来正常"、生产一上线全裸。
6. **`FORCE` 之后 owner 读到 0 行**：不是坏了，是没有 `TO owner` 的策略，等于全拒。
7. **视图绕过 RLS**：视图默认以 owner 权限执行，要 `WITH (security_invoker = on)`。
8. **`SECURITY DEFINER` 没设 `search_path`**：调用者可以把同名表/函数塞进自己的 schema 完成提权。
9. **函数默认对 PUBLIC 可执行**：`CREATE FUNCTION` 之后必须 `REVOKE EXECUTE ... FROM PUBLIC`。
10. **把 `log_statement=all` 当审计**：参数值默认不记、失败语句只作为 `ERROR` 的上下文出现、语句可被下一条 `ALTER SYSTEM` 关掉，也不防篡改。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [HA](/docs/CS/DB/PostgreSQL/HA.md)
- [Transaction](/docs/CS/DB/PostgreSQL/Transaction.md)
- [Lock](/docs/CS/DB/PostgreSQL/Lock.md)

## References

1. [PostgreSQL 官方文档: GRANT](https://www.postgresql.org/docs/18/sql-grant.html)
2. [PostgreSQL 官方文档: CREATE POLICY](https://www.postgresql.org/docs/18/sql-createpolicy.html)
3. [PostgreSQL 官方文档: Row Security Policies](https://www.postgresql.org/docs/18/ddl-rowsecurity.html)
4. [PostgreSQL 官方文档: CREATE FUNCTION（SECURITY DEFINER）](https://www.postgresql.org/docs/18/sql-createfunction.html)
5. [PostgreSQL 官方文档: Predefined Roles](https://www.postgresql.org/docs/18/predefined-roles.html)
6. [PostgreSQL 官方文档: Error Reporting and Logging](https://www.postgresql.org/docs/18/runtime-config-logging.html)
7. [pgaudit](https://www.pgaudit.org/)
8. [源码: `src/backend/rewrite/rowsecurity.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/rewrite/rowsecurity.c)
9. [源码: `src/backend/utils/fmgr/fmgr.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/utils/fmgr/fmgr.c)
