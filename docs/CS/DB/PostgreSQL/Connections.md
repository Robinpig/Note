## Introduction

PG 是"一个连接一个后端进程"的模型，但连接本身远比"开个 socket"复杂：客户端先发明文启动包，服务端按 `pg_hba.conf` 逐条匹配决定认证方式，认证通过后才 `fork` 出真正的后端进程去服务这条连接。链路里任何一环配错，表现都是同一个 `FATAL`，很容易被误当成密码问题。

本文按一条 TCP 连接进入集群的真实顺序走一遍：启动包 → HBA 匹配 → 认证 → 协议对话，然后讲连接数上限与池化的边界。执行阶段的开销从哪来见 [Query](/docs/CS/DB/PostgreSQL/Query.md)，锁与事务状态见 [Transaction](/docs/CS/DB/PostgreSQL/Transaction.md)。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18.7（`REL_18_STABLE`） |
| 核实日期 | 2026-12-20 |

## From Socket to Backend Process

```text
client ──TCP──▶ postmaster (listen)
                  │  accept()
                  ├─ fork/exec 子进程 → BackendMain()
                  │      ├─ BackendInitialize()   读启动包 / TLS 协商 / HBA / 认证
                  │      ├─ InitProcess()         在共享内存里登记 PGPROC
                  │      └─ PostgresMain()        进入命令循环
                  └─ 启动阶段失败：子进程发 ErrorResponse 后退出，postmaster 不受影响
```

源码里这条链是三行：

```c
/* src/backend/tcop/backend_startup.c（节选） */
    BackendInitialize(MyClientSocket, bsdata->canAcceptConnections);

    /*
     * Create a per-backend PGPROC struct in shared memory.  We must do this
     * before we can use LWLocks or access any shared memory.
     */
    InitProcess();

    /*
     * Make sure we aren't in PostmasterContext anymore.  (We can't delete it
     * just yet, though, because InitPostgres will need the HBA data.)
     */
    MemoryContextSwitchTo(TopMemoryContext);

    PostgresMain(MyProcPort->database_name, MyProcPort->user_name);
```

注意顺序：**认证发生在 `InitProcess()` 之前**。所以密码错误、HBA 拒绝这类失败不会占用共享内存里的连接槽，`pg_stat_activity` 里也看不到它们——它们只会出现在日志里。这套启动逻辑已从 `postgres.c` 拆到独立的 `backend_startup.c`，`BackendInitialize()` 收到的也不再是裸 `Port *`，而是 `ClientSocket *`。

## The Startup Packet

连接的第一个包永远是**明文**的 `StartupMessage`（或 `SSLRequest`、`CancelRequest`、`GSSENCRequest`），因为服务端还不知道客户端要什么，必须先读它才能决定要不要升级 TLS。包里带的是键值对：`user`、`database`、`application_name`、`options`、`replication`、`client_encoding` 等。

`user` 是必填的，`database` 缺省时取 `user`。这也解释了两类常见现象：

- 只想用 `psql -U app` 连上，却报 `database "app" does not exist`——因为库名默认等于用户名。
- 复制连接必须显式给 `replication=true`，否则会被当成普通连接，`START_REPLICATION` 直接拒绝。

协议版本不匹配时服务端回 `NegotiateProtocolVersion`，把不认识的可选参数列出来，而不是直接断。

## Matching pg_hba.conf

HBA 的匹配规则只有一条：**从上往下，第一条匹配的规则生效，后面的不再看**。源码就是一次带 `continue` 的遍历：

```c
/* src/backend/libpq/hba.c（节选） */
    foreach(line, parsed_hba_lines)
    {
        hba = (HbaLine *) lfirst(line);

        /* Check connection type */
        if (hba->conntype == ctLocal)
        {
            if (port->raddr.addr.ss_family != AF_UNIX)
                continue;
        }
        else
        {
            if (port->raddr.addr.ss_family == AF_UNIX)
                continue;

            /* Check SSL state */
            if (port->ssl_in_use)
            {
                /* Connection is SSL, match both "host" and "hostssl" */
                if (hba->conntype == ctHostNoSSL)
                    continue;
            }
            else
            {
                /* Connection is not SSL, match both "host" and "hostnossl" */
                if (hba->conntype == ctHostSSL)
                    continue;
            }
```

一条规则要同时匹配四个维度才算命中：

| 字段 | 取值 | 易错点 |
| :--- | :--- | :--- |
| 连接类型 | `local` / `host` / `hostssl` / `hostnossl` / `hostgssenc` / `hostnogssenc` | `host` 同时匹配 SSL 与非 SSL；想让"外网必须加密"就得只写 `hostssl` |
| 数据库 | 库名 / `all` / `sameuser` / `samerole` / `replication` / 逗号列表 | `replication` 是伪库名，物理复制连接只能靠它匹配 |
| 用户 | 角色名 / `all` / `+角色`（含成员）/ 逗号列表 | `+role` 才会包含该角色的成员 |
| 地址 | CIDR / IP+掩码 / `samehost` / `samenet` / 主机名 | 写了主机名就会触发反向 DNS，慢且易被伪造 |

最常见的翻车是顺序：`host all all 0.0.0.0/0 scram-sha-256` 写在最前面，后面所有更细的规则（包括 `hostssl`、内网免密）全部失效。同理，`trust` 规则一旦被前面的宽规则"抢"不到，也只是白写。

改完不用重启，`pg_ctl reload` 即可：HBA 文件在 SIGHUP 时重新解析进 `parsed_hba_lines`。规则写错时用 `pg_hba_file_rules` 视图检查，它会直接给出每行的 `error` 字段。

## Authentication

`hba_getauthmethod()` 从命中的那条规则里取出认证方法，`CheckUserAuth()` 据此走具体实现：

| 方法 | 凭据 | 适用 |
| :--- | :--- | :--- |
| `trust` | 无 | 仅限本机/容器内部，等于没有认证 |
| `peer` | 操作系统用户 | 仅 `local` 连接；`pg_ctl` 默认就靠它 |
| `scram-sha-256` | 密码（挑战应答） | 默认选择；`password_encryption` 默认就是它 |
| `md5` | 密码（MD5 挑战） | 遗留兼容，新部署不要用 |
| `cert` | 客户端证书 | 只允许 `hostssl`，需要 CA 与 `clientcert=verify-full` |
| `gss` / `sspi` | Kerberos / Windows 域 | 企业单点登录 |
| `ldap` / `radius` / `pam` / `bsd` | 外部服务 | 密码不落在 PG 里 |
| `oauth` | OAuth 令牌 | PG 18 新增 |

`password_encryption` 只决定**新设密码时**存成什么格式，默认 `scram-sha-256`。老库里 `md5` 哈希的账号，在把 `password_encryption` 改回来之前，重设一次密码才会升级成 SCRAM——改参数不会自动重算已有哈希。

TLS 上 SCRAM 还能用通道绑定（`SCRAM-SHA-256-PLUS`），把认证和这条 TLS 连接绑死，防中间人转发。

## TLS

`ssl = on` 之外至少要给 `ssl_cert_file` 与 `ssl_key_file`。协议下限由 `ssl_min_protocol_version` 控制，默认 `TLSv1.2`（源码里是 `PG_TLS1_2_VERSION`，且明确不允许 `TLSv1`/`TLSv1.1`），属于 SIGHUP 级参数。

几个常被忽略的点：

- `ssl = on` 不等于强制加密，客户端仍可明文连接；强制要写在 HBA 里（只留 `hostssl`）。
- 证书换了必须 reload，但已建立的连接不会重新协商。
- `pg_stat_ssl` 能看到每条连接是否加密、用的协议版本与加密套件。

## Connection Limits and Pooling

| 参数 | 默认 | 含义 |
| :--- | :--- | :--- |
| `max_connections` | 100 | 普通连接上限 |
| `superuser_reserved_connections` | 3 | 预留给超级用户的槽位，防止被普通连接占满后无法登录救火 |
| `reserved_connections` | 0 | 预留给 `pg_use_reserved_connections` 角色组 |

每个连接是一个独立进程（进程与内存布局见 [架构章节](/docs/CS/DB/PostgreSQL/PostgreSQL.md?id=architecture)），除共享缓冲区外还要私有内存（catalog 缓存、计划缓存、`work_mem` 峰值）。所以 `max_connections` 不是"越大越好"：调到 1000 的常见结果是上下文切换和内存一起爆，而不是吞吐上升。正确做法是把连接数压到 CPU 核数量级，前面挂连接池。

| 方案 | 池化粒度 | 代价 |
| :--- | :--- | :--- |
| PgBouncer `session` | 客户端断开才归还 | 几乎无兼容性问题，但连接数仍等于客户端数 |
| PgBouncer `transaction` | 事务结束即归还 | 后端连接数 ≈ 并发事务数，收益最大；`SET`、`LISTEN`、`WITH HOLD` 游标不可用 |
| PgBouncer `statement` | 语句结束即归还 | 禁止跨语句事务，只适合 autocommit 场景 |
| 应用侧池 | 进程内复用 | 无额外组件，但每个应用实例各自持有连接 |

`transaction` 模式是按官方兼容表判定的：`SET`/`RESET`、`LISTEN` 在事务池下都标为 Never，协议级 prepared statement 则是支持的。这一条决定了 ORM 能不能上事务池——很多框架默认在会话级 `SET` 参数，迁移前必须先关掉。

PgBouncer 的 `max_client_conn` 与文件描述符的关系也要算清楚：每个用户用自己的用户名登录时，理论峰值是 `max_client_conn + (pool_size × 库数 × 用户数)`；所有用户共用同一个库账号时是 `max_client_conn + (pool_size × 库数)`。容器里 `ulimit -n` 默认 1024 时，这个公式很容易被顶穿。

## Protocol: Simple vs Extended Query

认证完成后进入消息循环，前端消息都带一个类型字节：

| 消息 | 字节 | 用途 |
| :--- | :--- | :--- |
| Query | `Q` | 简单查询：一条 SQL 文本，服务端解析、规划、执行一次性完成 |
| Parse / Bind / Describe / Execute | `P` `B` `D` `E` | 扩展查询：分四步，中间产物可复用 |
| Sync / Flush | `S` `H` | 结束一个扩展查询回合 / 提前要结果 |
| CopyIn / CopyOut | `d` `c` `f` | `COPY` 的流式数据 |
| Terminate | `X` | 正常断开 |

扩展查询是预编译语句的基础：`Parse` 只做解析与分析并返回语句名，`Bind` 把参数值绑进去，`Execute` 才真正跑。这带来两个后果：一是同一个语句名可以被多次 `Bind/Execute`，二是参数值在 `Parse` 阶段是未知的，PG 只能用通用计划（除非开 `plan_cache_mode = force_custom_plan`）。很多"预编译后计划变差"的问题根因在这里，而不是统计信息。

简单查询则相反：文本里可以塞多条语句、可以带 `BEGIN`，代价是每次都要完整解析规划。

## Inspecting Live Connections

```sql
-- 当前连接都在干什么（state 与 wait_event 是排障入口）
SELECT pid, usename, datname, application_name, state,
       wait_event_type, wait_event, now() - state_change AS in_state
FROM pg_stat_activity
WHERE backend_type = 'client backend'
ORDER BY in_state DESC;

-- 加密状态
SELECT pid, ssl, version, cipher FROM pg_stat_ssl WHERE pid = pg_backend_pid();

-- HBA 规则与其中的错误
SELECT line_number, type, database, user_name, address, auth_method, error
FROM pg_hba_file_rules;

-- 连接数与上限
SELECT count(*) AS total,
       count(*) FILTER (WHERE state = 'idle') AS idle,
       count(*) FILTER (WHERE state = 'idle in transaction') AS idle_in_xact
FROM pg_stat_activity;
```

`idle in transaction` 是最该被清掉的状态：它持着快照和锁不放手，直接卡住 VACUUM 的清理边界，还会让 DDL 排到它后面。设置 `idle_in_transaction_session_timeout` 是比事后 `pg_terminate_backend` 更省事的做法。

排障时按这个顺序看：连不上先看 `pg_hba_file_rules` 有无 `error`、再看日志里的 `FATAL` 原文；连上但慢先看 `state`/`wait_event`；连接数打满先分 `idle` 与 `idle in transaction`，再决定是扩容还是加池。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Performance](/docs/CS/DB/PostgreSQL/Performance.md)
- [Lock](/docs/CS/DB/PostgreSQL/Lock.md)
- [HA](/docs/CS/DB/PostgreSQL/HA.md)
- [Internals](/docs/CS/DB/PostgreSQL/Internals.md)

## References

1. [PostgreSQL 官方文档: Client Authentication](https://www.postgresql.org/docs/18/client-authentication.html)
2. [PostgreSQL 官方文档: pg_hba.conf](https://www.postgresql.org/docs/18/auth-pg-hba-conf.html)
3. [PostgreSQL 官方文档: Connection Settings](https://www.postgresql.org/docs/18/runtime-config-connection.html)
4. [PostgreSQL 官方文档: Frontend/Backend Protocol](https://www.postgresql.org/docs/18/protocol.html)
5. [PgBouncer 官方文档: Configuration](https://www.pgbouncer.org/config.html)
6. [PgBouncer 官方文档: Features](https://www.pgbouncer.org/features.html)
