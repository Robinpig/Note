## Introduction

GUC（Grand Unified Configuration）这套参数系统的难点不是"有哪些参数"，而是三个更实际的问题：**这个值到底从哪来、改完要不要重启、改的那个东西是不是 GUC**。线上"明明改了配置却没生效"的现场，九成落在这三问里，而且每一问都有明确的、可查询的答案——`pg_settings` 一行就能把 `source`、`sourcefile`、`sourceline`、`pending_restart` 全部摊开。

这一页按"来源 → 代价 → 旁路 → 作用域 → 读取"的顺序组织。调什么值、给什么推荐值见 [Performance](/docs/CS/DB/PostgreSQL/Performance.md)；参数如何影响计划选择见 [Query](/docs/CS/DB/PostgreSQL/Query.md)；连接级参数（`options`、`pg_hba`、`ALTER ROLE`）与认证的交叉见 [Connections](/docs/CS/DB/PostgreSQL/Connections.md)。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18.6（`postgres:18` 容器，aarch64） |
| 参数总数 | 399（`SELECT count(*) FROM pg_settings`） |
| 核实日期 | 2026-12-23 |

## Where a Value Comes From

同一个参数可以有八个来源同时给出值，后读的覆盖先读的。顺序从低到高：

| 层 | 来源 | 写在哪 | `pg_settings.source` |
| :--- | :--- | :--- | :--- |
| 1 | 内置默认 | 二进制里 | `default` |
| 2 | 主配置文件 | `postgresql.conf`（含 `include` / `include_dir` 引入的文件） | `configuration file` |
| 3 | `ALTER SYSTEM` | `postgresql.auto.conf` | `configuration file` |
| 4 | 启动命令行 | `postgres -c name=value` | `command line` |
| 5 | 数据库级 | `ALTER DATABASE ... SET`，存 `pg_db_role_setting` | `database` |
| 6 | 角色级 | `ALTER ROLE ... SET` | `user` |
| 7 | 连接启动包 | 连接串 `options='-c name=value'` | `client` |
| 8 | 会话内 | `SET` / `set_config()` | `session` |
| 9 | 事务内 | `SET LOCAL` | `session`（`reset_val` 不变） |

两个容易记错的点：**`auto.conf` 在 `postgresql.conf` 之后读**，所以 `ALTER SYSTEM` 的结果会盖住手改主配置文件的同一项；**角色级盖数据库级**，不是反过来。

同一条 `work_mem` 走完这五层，实测值逐层抬升：

```sql
-- postgresql.conf 末尾写 work_mem = '2MB'
-- 再执行 ALTER SYSTEM SET work_mem = '8MB'
SELECT setting, source, sourcefile FROM pg_settings WHERE name = 'work_mem';
```

```text
 8192 | configuration file | /var/lib/postgresql/18/docker/postgresql.auto.conf
```

继续叠加其余三层（同一实例）：

| 叠加的动作 | `show work_mem` | `source` |
| :--- | :--- | :--- |
| 只在 `postgresql.conf` 写 `2MB` | `2MB` | `configuration file` |
| `ALTER SYSTEM SET work_mem='8MB'` + reload | `8MB` | `configuration file`（`sourcefile` 指向 auto.conf） |
| `ALTER SYSTEM RESET work_mem` + reload | `16MB` | `database`（`ALTER DATABASE postgres SET work_mem='16MB'`） |
| 以 `u1` 连接（`ALTER ROLE u1 SET work_mem='32MB'`） | `32MB` | `user` |
| 同一会话再 `SET work_mem='64MB'` | `64MB` | `session` |
| 连接串带 `options='-c work_mem=1MB'` | `1MB` | `client` |

`sourcefile` 与 `sourceline` 是定位"到底是哪个文件哪一行在起作用"的唯一可靠手段，`include_dir` 场景尤其明显：

```sql
-- postgresql.conf 里：include_dir = 'conf.d'
-- conf.d/10-x.conf 第 1 行：log_min_duration_statement = 1234
SELECT sourcefile, sourceline FROM pg_settings WHERE name = 'log_min_duration_statement';
```

```text
 /var/lib/postgresql/18/docker/conf.d/10-x.conf | 1
```

相对路径的 `include` / `include_dir` 是相对**主配置文件所在目录**解析的，与 `pwd` 无关。目录里的文件按文件名字典序读，所以 `10-`、`20-` 这种前缀决定覆盖顺序——这也是把配置拆成 `conf.d/10-tuning.conf`、`conf.d/20-logging.conf` 时唯一要守的约定。

![配置值的来源阶梯：后读的覆盖先读的](./img/config-precedence-ladder.svg)

<p style="text-align: center;">图 1. config-precedence-ladder：九个来源自下而上覆盖，右侧是每一层在 pg_settings.source 里的取值；底部两个探针（sourcefile 与 sourceline）能把"哪个文件哪一行生效"直接指出来，混合了 include_dir 时也不用猜。</p>

## Context Decides What a Change Costs

`pg_settings.context` 一共七档，它回答的正是"改这个值要付什么代价"。399 个参数的分布很偏：

| `context` | 数量 | 改动的生效方式 | 代表参数 |
| :--- | :--- | :--- | :--- |
| `internal` | 20 | 改不了，由编译选项或 `initdb` 决定 | `block_size`、`data_checksums`、`data_directory_mode` |
| `postmaster` | 69 | **必须重启**；reload 只把 `pending_restart` 置真 | `shared_buffers`、`max_connections`、`wal_level` |
| `sighup` | 104 | `pg_reload_conf()` 即生效 | `max_wal_size`、多数 `log_*` |
| `superuser` | 49 | 会话内可 `SET`，但需超级用户；改文件仍要 reload | `log_min_duration_statement`、`track_io_timing` |
| `user` | 151 | 任何用户会话内可 `SET` | `work_mem`、`statement_timeout`、`search_path`、`TimeZone`、`temp_buffers` |
| `superuser-backend` | 4 | 只在连接建立时求值，会话内改不了 | `session_preload_libraries` |
| `backend` | 2 | 同上，且只对特定用途开放 | `ignore_system_indexes` |

`postmaster` 这一档是"改了没生效"的最大来源，因为 `pg_reload_conf()` 会**成功地返回 `t`**，日志里也会写"configuration file reloaded"，但值根本没变：

```sql
ALTER SYSTEM SET shared_buffers = '256MB';
SELECT pg_reload_conf();                       -- t，看起来成功了
SELECT setting, pending_restart FROM pg_settings WHERE name = 'shared_buffers';
```

```text
 16384 | t
```

`16384` 是块数（单位 8kB，即 128MB，仍是旧值），`pending_restart = t` 才是"已写入、待重启"的判据。重启之后：

```text
 32768 | f
```

`32768` 块即 256MB，`sourcefile` 也从 `postgresql.conf` 换成了 `postgresql.auto.conf`。**判断要不要重启只看 `pending_restart`，不看 `pg_reload_conf()` 的返回值，也不看 `SHOW` 出来的值**——后者在重启前一直是旧值，看不出任何异常。

![七档 context 与各自的生效动作](./img/config-context-restart.svg)

<p style="text-align: center;">图 2. config-context-restart：七档 context 按"改完要做什么"分成三列（改不了 / 要重启 / reload 或会话内即可），中间是 pending_restart 这道闸门，右侧是 reloptions 旁路——表级参数走 catalog，不经过 GUC，也不进这张表。</p>

## What Reload Actually Does

`pg_reload_conf()` 做的事只有一件：给 postmaster 发一个 SIGHUP。postmaster 收到后重读配置文件，再把同一个信号转发给所有 backend；每个 backend 在自己的主循环里重读一遍配置。所以 reload 影响的是"配置层"的值，不影响会话层：

| 场景 | reload 前 | reload 后 |
| :--- | :--- | :--- |
| 会话里没 `SET` 过该参数 | `16MB` | `32MB`（立刻跟着变） |
| 会话里 `SET work_mem='64MB'` | `64MB` | `64MB`（会话层优先，不回落） |

第二个读数是连接池与长连接场景的关键：**reload 不会把你的会话级调参冲掉**，同样也不会替你修掉一个设置错的会话值——`RESET` 才回落。

同一个 SIGHUP 里还会重读 `pg_hba.conf` 与 `pg_ident.conf`。这也是"改了 HBA 却整份不生效"的原因：HBA 的重载是原子的，文件里有一行语法错，整份新文件被拒绝，旧规则继续用（见 [Connections](/docs/CS/DB/PostgreSQL/Connections.md)）。

对 `postmaster` 档参数，reload 只更新 `postgresql.auto.conf` 里的文本并置 `pending_restart`，值本身要等下一次启动才读。所以"reload 成功"与"参数生效"是两件独立的事。

## Table Options Are Not GUC

`fillfactor`、`autovacuum_*`、`toast.*` 这些名字看起来像参数，但它们不是 GUC，`SHOW` 一个都查不到：

```sql
CREATE TABLE tr (id int) WITH (fillfactor = 70, autovacuum_enabled = false);
SELECT reloptions FROM pg_class WHERE relname = 'tr';
```

```text
 {fillfactor=70,autovacuum_enabled=false}
```

```sql
SHOW fillfactor;
-- ERROR:  unrecognized configuration parameter "fillfactor"
```

两类东西的三处差别：

| 维度 | GUC | reloptions |
| :--- | :--- | :--- |
| 存放位置 | 配置文件、`pg_db_role_setting`、会话内存 | `pg_class.reloptions`（表和索引）、`pg_attribute.attoptions`（列） |
| 作用域 | 实例、数据库、角色、会话 | 单个对象 |
| 生效方式 | reload 或重启，或会话内 `SET` | 下一次访问该对象时，立即 |
| 查询方式 | `pg_settings`、`SHOW`、`current_setting()` | 直接读 catalog 的 `reloptions` 列 |

它们与全局参数是"对象级覆盖"的关系：`autovacuum_enabled = false` 只让这一张表退出 autovacuum，全局 `autovacuum = on` 不动；`fillfactor` 只改这一张表后续页的填充目标，与任何 GUC 无关（见 [Storage](/docs/CS/DB/PostgreSQL/Storage.md) 与 [Index](/docs/CS/DB/PostgreSQL/Index.md) 里对应的页布局）。

> [!NOTE]
>
> `ALTER TABLE ... SET (...)` 与 `ALTER TABLE ... SET TABLESPACE` / `SET SCHEMA` 是两条完全不同的路径：前者写 `reloptions`，后者动物理位置或命名空间。混在一起记，排查时会找错地方。

## Session and Transaction Scope

会话内的三个动作差别很大，而且 `SET LOCAL` 有一个静默失效的场景：

```sql
SET work_mem = '2MB';          -- 会话级，连接断开为止
BEGIN;
  SET LOCAL work_mem = '1MB';  -- 只在本事务内
COMMIT;                        -- 回落到会话值
RESET work_mem;                -- 回到该会话的"来源层"取值
```

事务外执行 `SET LOCAL` 不会报错，只给一条 WARNING，然后**什么都不做**：

```text
WARNING:  SET LOCAL can only be used in transaction blocks
SET
```

脚本里如果把 `SET LOCAL` 写在自动提交模式下（比如每句单独提交的迁移脚本），参数从未生效，而退出码是 0。这类问题只能靠"改完立刻 `current_setting()` 读一次"来发现。

`RESET` 回落到哪一层，取决于这个会话的来源链，`reset_val` 就是这个回落目标：

```sql
SET work_mem = '2MB';
SELECT setting, source, reset_val FROM pg_settings WHERE name = 'work_mem';
```

```text
 2048 | session | 16384
```

`reset_val = 16384`（16MB）说明这个会话的来源是数据库级设置，`RESET` 会回到 16MB 而不是编译默认的 4MB。以 `u1` 连接时同一个查询的 `reset_val` 是 32768（角色级 32MB），因为角色级盖住了数据库级。

连接池下这是真问题：`pgbouncer` 的 transaction 模式下，会话级 `SET` 会残留到下一个借用者（谁借到谁继承），而 `SET LOCAL` 出事务即回滚、不会泄漏。要"对某个应用统一调参"，正确做法是 `ALTER ROLE app_user SET ...` 或连接串 `options`，而不是在应用启动时 `SET` 一次。

## Reading Values From SQL

三个入口各有分工，混用会读错：

| 入口 | 返回 | 适用 |
| :--- | :--- | :--- |
| `SHOW name` | 当前值的文本 | 人看，交互式 |
| `current_setting('name')` | 当前值的文本，可用于表达式 | 函数、视图、监控 SQL |
| `current_setting('name', true)` | 参数不存在时返回 NULL 而不是报错 | 跨版本脚本、可选参数 |
| `pg_settings` | 值 + `source` + `sourcefile` + `sourceline` + `pending_restart` + `context` | 排查"为什么是这个值" |

```sql
SELECT name, setting, unit, context, source, pending_restart
  FROM pg_settings
 WHERE name IN ('work_mem', 'shared_buffers');
```

`setting` 是**不带单位前缀的原始数字**，单位在 `unit` 列里。这一点直接导致下面这个坑。

## Units and Bare Numbers

带单位的参数，裸数字按该参数自己的 `unit` 解释，不按字节：

```sql
ALTER SYSTEM SET work_mem = 4096;   -- work_mem 的 unit 是 kB
```

```text
 16384 | kB     -- 4096 kB = 4MB
```

`shared_buffers` 的单位是 **8kB 块**，所以读 `pg_settings.setting` 时看到的 `32768` 是 32768 × 8kB = 256MB，不是 32MB。把 `setting` 当 kB 读会差 8 倍，把 `unit` 忽略掉再乘一遍会差 64 倍——监控面板上"内存配置"类指标读数离谱，多半是这里。

| 参数 | `unit` | `setting=32768` 实际是多少 |
| :--- | :--- | :--- |
| `shared_buffers` | `8kB` | 256MB |
| `work_mem` | `kB` | 32MB |
| `max_wal_size` | `MB` | 32GB |
| `statement_timeout` | `ms` | 32.768 秒 |

配置里写带单位的值永远比裸数字安全：`'256MB'`、`'5min'`、`'2GB'` 都由解析器统一换算，换成裸数字就得自己记住每个参数的单位。

## Parameters That Steer Planning

有一批参数的唯一作用是改变规划器的判断，执行器根本不读它们。分两类，别混：

| 类别 | 参数 | 作用方式 |
| :--- | :--- | :--- |
| 开关 | `enable_seqscan`、`enable_hashjoin`、`enable_nestloop`、`enable_memoize`、`enable_partitionwise_join` 等 | 不是"禁用"，而是给该路径加上 `disable_cost`（1e10），除非别无选择仍会被选中 |
| 代价常量 | `seq_page_cost`、`random_page_cost`、`effective_cache_size`、`cpu_tuple_cost`、`cpu_index_tuple_cost` | 只进代价估算，不改变任何执行行为 |

`work_mem` 常被误归到这一类，其实它**不参与计划选择**：规划器不知道排序会不会落盘，`work_mem` 只在执行时决定 sort/hash 能否留在内存。所以"调大 `work_mem` 让计划变好"是错的因果——计划不变，变的是同一计划跑得多快、以及会不会 `temp read/written`。

要固定住计划形态，用 `plan_cache_mode`（`auto` / `force_generic_plan` / `force_custom_plan`）与预编译语句的配合，见 [Query](/docs/CS/DB/PostgreSQL/Query.md) 的计划缓存一节；要看某个开关到底影响了哪条路径，看 `EXPLAIN` 里该节点后面有没有 `Disabled: true`：有就说明这条路径是被开关逼出来的次优选择，不是规划器真的认为它便宜。

## Common Pitfalls

- **`pg_reload_conf()` 返回 `t` 不等于生效**。`postmaster` 档的参数只被标记为 `pending_restart`，值要到重启才变。
- **手改 `postgresql.conf` 却被 `auto.conf` 盖住**。`ALTER SYSTEM` 写的是 `postgresql.auto.conf`，它在主配置之后读；两处写同一项时以 `auto.conf` 为准。排查先看 `sourcefile`。
- **`ALTER SYSTEM` 不能进事务块**：`ERROR: ALTER SYSTEM cannot run inside a transaction block`。用 `psql -c` 一次传多条语句时会被包进单事务，于是这条命令必然失败——分条发。
- **`SET LOCAL` 在事务外静默无效**。只有 WARNING，退出码正常。
- **`SHOW fillfactor` 报 `unrecognized configuration parameter`**，因为它不是 GUC，要去读 `pg_class.reloptions`。
- **`work_mem` 不是"总内存"**，是每个查询每个操作符的额度；`max_connections × 并发操作符数 × work_mem` 才是上限，按总内存的比例设它一定会超。
- **`internal` 档改不动**：`data_checksums` 在 18 由 `initdb` 默认打开，想改只能重建实例（见 [Upgrade](/docs/CS/DB/PostgreSQL/Upgrade.md) 的校验和门）。

## Counterintuitive Points

- 判断"要不要重启"的唯一判据是 `pg_settings.pending_restart`，不是 `pg_reload_conf()` 的返回值，也不是日志里的 reloaded。
- 来源优先级里，**角色级盖数据库级**、**`auto.conf` 盖 `postgresql.conf`**、**启动包 `options` 盖角色级**——三条方向都不"直觉"，但都能用 `source` 一列验证。
- 同一个参数在不同层可以是不同 `context` 的有效值：`log_min_duration_statement` 是 `superuser` 档，会话内 `SET` 需要超级用户，但改配置文件依然只需 reload。
- `reset_val` 常常不是编译默认值，而是该会话来源层的值；把它当"出厂值"会误判。

## Links

- [Performance](/docs/CS/DB/PostgreSQL/Performance.md)
- [Query](/docs/CS/DB/PostgreSQL/Query.md)
- [Connections](/docs/CS/DB/PostgreSQL/Connections.md)
- [Storage](/docs/CS/DB/PostgreSQL/Storage.md)
- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)

## References

1. [PostgreSQL 官方文档: Setting Parameters](https://www.postgresql.org/docs/18/config-setting.html)
2. [PostgreSQL 官方文档: Viewing Parameters](https://www.postgresql.org/docs/18/runtime-config-preset.html)
3. [PostgreSQL 官方文档: ALTER SYSTEM](https://www.postgresql.org/docs/18/sql-altersystem.html)
4. [PostgreSQL 官方文档: SET](https://www.postgresql.org/docs/18/sql-set.html)
