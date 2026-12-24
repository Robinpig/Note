## Introduction

PG 是"一个连接一个后端进程"的模型，但一条连接的建立次序常被记错：不是"认证通过后才 fork 出后端"，而是 postmaster 先 `accept()` 再 `fork()`，子进程自己去读启动包、协商 TLS、按 `pg_hba.conf` 选认证方式、跑认证，全部通过之后才在共享内存里登记一个 `PGPROC` 槽位。

次序记错，排障就会跑偏：密码错、HBA 拒绝、库被 `CONNECTION LIMIT` 挡住，这些连接在"登记槽位"之前就退出了，`pg_stat_activity` 里一行记录都不会留下，证据只在日志里。

一条连接的代价也没那么便宜。4 并发、8 秒 select-only 实测：

| 场景 | 单次代价 | 吞吐 |
| :--- | :--- | :--- |
| 长连接复用 | 0.12–0.17 ms/语句 | 23k–32k tps |
| 每次事务重连（明文，loopback） | 2.1–2.5 ms/连接 | 771–899 tps |
| 每次事务重连（`sslmode=require`） | 6.2–8.0 ms/连接 | 248–320 tps |

也就是说，一次建连约等于 13–17 条普通查询；套上 TLS 再乘 3 倍。这个比例决定了"该不该上连接池"不是风格问题，而是数量级问题。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18.7（`REL_18_STABLE`） |
| 实测环境 | `postgres:18` 容器（18.6，aarch64），4 vCPU，loopback TCP |
| 核实日期 | 2026-12-23 |

本文按连接进入集群的真实顺序走：socket → 启动包 → TLS 协商 → HBA 匹配 → 认证 → 槽位登记，然后是连接数上限、会话状态与池化边界。执行阶段的开销见 [Query](/docs/CS/DB/PostgreSQL/Query.md)，会话钉住快照的后果见 [MVCC](/docs/CS/DB/PostgreSQL/MVCC.md) 与 [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)。

## From Socket to Backend Process

```text
client ──TCP──▶ postmaster (listen)
                  │  accept()
                  ├─ fork() 子进程 → BackendMain()
                  │      ├─ BackendInitialize()   直连 TLS 检测 / 读启动包 / HBA / 认证
                  │      ├─ InitProcess()         在共享内存里登记 PGPROC
                  │      └─ PostgresMain()        InitPostgres() 打开库 → 命令循环
                  └─ 启动阶段失败：子进程发 ErrorResponse 后 exit，postmaster 不受影响
```

源码里这条链只有三行：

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

`fork()` 出来的子进程一开始还带着 postmaster 的地址空间副本，认证阶段的解析结果（HBA 行、GUC）都放在 `PostmasterContext` 里，`BackendInitialize()` 返回前才切到 `TopMemoryContext`，因为 `InitPostgres()` 之后还要用那份 HBA 结论。

启动失败时子进程只是一个"死端"：发完 `ErrorResponse` 就退出，不碰共享内存，postmaster 继续 `accept()`。所以反复输错密码不会拖垮主进程，只会刷日志。

## Authentication Happens Before the Slot

把顺序拆开看，`BackendInitialize()` 内部是"先认证，后登记"：

- 读启动包、做 TLS 协商，落在 `Port` 结构里；
- `hba_getauthmethod()` 定认证方法，`CheckUserAuth()` 跑认证；
- 认证过了才返回 `STATUS_OK`，回到 `BackendMain()` 才调 `InitProcess()`。

证据是失败的后端在 `pg_stat_activity` 里查不到。用错误密码连一个 SCRAM 账号：

```text
$ psql "host=127.0.0.1 dbname=postgres user=blocked2"
psql: error: connection to server at "127.0.0.1", port 5432 failed:
      FATAL:  password authentication failed for user "blocked2"

$ docker logs pgc | grep "password authentication failed"
2026-12-23 05:40:42.934 UTC [304] FATAL:  password authentication failed for user "blocked2"

$ psql -U postgres -c "SELECT count(*) FROM pg_stat_activity WHERE pid = 304"
 count
-------
     0
```

日志里有 pid 304，视图里没有这一行——因为这个进程从来没被登记进 `procArray`。这也意味着"按 `pg_stat_activity` 统计连接数"天然漏掉所有正在认证、以及所有认证失败的连接。

库级配额则晚一步。`InitPostgres()` 里检查 `datconnlimit`，报错文案是独立的：

```text
FATAL:  too many connections for database "appdb"
```

<div style="text-align: center;">

![认证在登记之前](./img/conn-handshake-ladder.svg)

</div>

<p style="text-align: center;">图 1. 认证在登记之前：accept、fork 之后先在 BackendInitialize 里跑完启动包与认证，通过才 InitProcess 登记 PGPROC；分界线左边失败的后端从未进 procArray，pg_stat_activity 里查不到，日志里却有 pid。</p>

## The Startup Packet

连接的第一个包永远是**明文**的，因为服务端此刻还不知道对面要什么，必须先读它才能决定要不要升级加密。这个包叫 `StartupMessage`，长度上限写死：

```c
/* src/include/libpq/pqcomm.h（节选） */
#define MAX_STARTUP_PACKET_LENGTH 10000

/*
 * A client can also start by sending a SSL or GSSAPI negotiation request to
 * get a secure channel.
 */
#define NEGOTIATE_SSL_CODE PG_PROTOCOL(1234,5679)
#define NEGOTIATE_GSS_CODE PG_PROTOCOL(1234,5680)
```

首字段不是版本号就是特殊请求码，三条支路在三处：

| 首字段 | 含义 | 后续 |
| :--- | :--- | :--- |
| `PG_PROTOCOL(3,0)` | 协议 3.0 启动包 | 键值对：`user`、`database`、`application_name`、`options`、`replication`、`client_encoding` |
| `CANCEL_REQUEST_CODE`（`1234,5678`） | 取消请求 | 带目标 pid + secret，服务端只做 `kill()`，不建后端 |
| `NEGOTIATE_SSL_CODE`（`1234,5679`） | 要 TLS | 回单字节 `'S'` 或 `'N'` |
| `NEGOTIATE_GSS_CODE`（`1234,5680`） | 要 GSS 加密 | 同上，与 SSL 可任意顺序协商 |

`user` 必填，`database` 缺省时取 `user`。两类常见现象都能由此解释：

- `psql -U app` 报 `database "app" does not exist`——库名默认等于用户名，不是 `postgres`。
- 复制连接必须显式 `replication=true`，否则被当成普通连接，`START_REPLICATION` 直接拒绝。

带了自己不认识的可选参数时，服务端回 `NegotiateProtocolVersion` 把这些参数名列出来，而不是直接断连——这让"新客户端连老服务端"还能降级工作。

## Three Ways to Start TLS

同一个"要加密"的意图，PG 支持三条入口，代价差一个往返：

```text
① 明文启动包 → SSLRequest('S') → TLS 握手 → 启动包       （默认，sslnegotiation=postgres）
② 明文启动包 → GSSENCRequest → GSS 封装 → 启动包          （企业 Kerberos）
③ TLS 握手直接打头（首字节 0x16）→ 启动包                 （PG 17+，sslnegotiation=direct）
```

直连 TLS 靠"嗅探首字节"识别，注释把为什么能这么判说清楚了：

```c
/* src/backend/tcop/backend_startup.c（节选） */
	if (firstbyte != 0x16)
	{
		/* Not an SSL handshake message */
		return STATUS_OK;
	}

	/*
	 * First byte indicates standard SSL handshake message
	 *
	 * (It can't be a Postgres startup length because in network byte order
	 * that would be a startup packet hundreds of megabytes long)
	 */
```

`0x16` 是 TLS 的 `Handshake` 记录类型；而启动包首字段是长度（网络序），首字节为 `0x16` 意味着"长度约 369 MB"，超过 `MAX_STARTUP_PACKET_LENGTH`，不可能是合法启动包，所以这个判别没有歧义。

直连 TLS 还强制要求 ALPN 协商，服务端协议名固定：

```c
/* src/include/libpq/pqcomm.h（节选） */
#define PG_ALPN_PROTOCOL "postgresql"
#define PG_ALPN_PROTOCOL_VECTOR { 10, 'p','o','s','t','g','r','e','s','q','l' }
```

没走 ALPN 就直接拒：

```text
COMMERROR:  received direct SSL connection request without ALPN protocol negotiation extension
```

`SSLRequest` 那条老路有个防中间人的硬检查：回完 `'S'` 并完成握手后，如果缓冲区里还有握手之前就到达的字节，说明有人在握手前插了明文数据，直接 `FATAL`：

```text
FATAL:  received unencrypted data after SSL request
DETAIL:  This could be either a client-software bug or evidence of an attempted man-in-the-middle attack.
```

两条路实测都能跑通，协议与套件一致，只有日志能区分：

```text
LOG:  SSLRequest accepted
LOG:  direct SSL connection accepted
```

`trace_connection_negotiation = on` 才会打这两行，日常排"到底走没走 TLS"时很好用。

## Matching pg_hba.conf

HBA 只有一条匹配规则：**从上往下，第一条匹配的规则生效，后面的不再看**。源码就是一次带 `continue` 的遍历：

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

一条规则要同时命中四个维度：

| 字段 | 取值 | 易错点 |
| :--- | :--- | :--- |
| 连接类型 | `local` / `host` / `hostssl` / `hostnossl` / `hostgssenc` / `hostnogssenc` | `host` 同时匹配 SSL 与非 SSL；想让"外网必须加密"只能只写 `hostssl` |
| 数据库 | 库名 / `all` / `sameuser` / `samerole` / `replication` / 逗号列表 | `replication` 是伪库名，物理复制连接只能靠它命中 |
| 用户 | 角色名 / `all` / `+角色`（含成员）/ 逗号列表 | `+role` 才包含成员；裸角色名只匹配它自己 |
| 地址 | CIDR / IP+掩码 / `samehost` / `samenet` / 主机名 | 写主机名会触发反向 DNS，慢且可被伪造 |

### First Match Wins, Even When a Later Rule Would Allow

把两条同名规则叠在一起就能验证"后面的不再看"：

```text
host    appdb   blocked   127.0.0.1/32   reject
host    appdb   blocked   127.0.0.1/32   trust
```

reload 后连 `blocked`：

```text
FATAL:  pg_hba.conf rejects connection for host "127.0.0.1", user "blocked", database "appdb", SSL encryption
FATAL:  pg_hba.conf rejects connection for host "127.0.0.1", user "blocked", database "appdb", no encryption
```

第二条 `trust` 完全不起作用。顺便注意一次 `psql` 尝试产生了**两条** `FATAL`：libpq 先试 SSL、被拒后再回落明文，两次是不同的后端进程，所以 HBA 拒绝会把连接尝试数翻倍。

### A Syntax Error Rejects the Whole File, Not the Line

这条比顺序更容易踩：坏行并不会"跳过这一行"，而是**整份文件都不被采纳**，旧规则继续生效。

```text
host    all     all       127.0.0.1/32   scram-sha-256 broken-token
```

`SELECT pg_reload_conf()` 之后的日志：

```text
LOG:  authentication option not in name=value format: broken-token
CONTEXT:  line 3 of configuration file "/var/lib/postgresql/18/docker/pg_hba.conf"
LOG:  /var/lib/postgresql/18/docker/pg_hba.conf was not reloaded
```

此时 `pg_hba_file_rules` 已经把新文件解析出来，`error` 列写着 `authentication option not in name=value format: broken-token`，但**生效的仍是旧规则**——上面那条 `reject` 本该拒掉 `blocked`，实测它照样连上了。删掉坏行再 reload，同一条连接立刻变成 `pg_hba.conf rejects connection`。

结论：`pg_hba_file_rules` 反映的是**文件解析结果**，不等于**当前生效规则**；`error` 列非空时只看视图会得出相反结论，必须回日志确认 `was not reloaded` 有没有出现。

## Authentication

`hba_getauthmethod()` 从命中的规则里取出方法，`CheckUserAuth()` 分发：

| 方法 | 凭据 | 适用 |
| :--- | :--- | :--- |
| `trust` | 无 | 仅限本机/容器内部，等于没有认证 |
| `peer` | 操作系统用户 | 仅 `local` 连接；`pg_ctl` 默认靠它 |
| `scram-sha-256` | 密码（SASL 挑战应答） | 默认选择，`password_encryption` 默认即它 |
| `md5` | 密码（MD5 挑战） | 遗留兼容，新部署不要用 |
| `cert` | 客户端证书 | 只允许 `hostssl`，需 CA 与 `clientcert=verify-full` |
| `gss` / `sspi` | Kerberos / Windows 域 | 企业单点登录 |
| `ldap` / `radius` / `pam` / `bsd` | 外部服务 | 密码不落在 PG 里 |
| `oauth` | OAuth 令牌 | PG 18 新增 |

`md5` 与 `scram-sha-256` 不是两个独立实现，而是一条带分支的路径：存的哈希决定实际走哪条。

```c
/* src/backend/libpq/auth.c（节选） */
	/*
	 * If 'md5' authentication is allowed, decide whether to perform 'md5' or
	 * 'scram-sha-256' authentication based on the type of password the user
	 * has.  If it's an MD5 hash, we must do MD5 authentication, and if it's a
	 * SCRAM secret, we must do SCRAM authentication.
	 *
	 * If MD5 authentication is not allowed, always use SCRAM.  If the user
	 * had an MD5 password, CheckSASLAuth() with the SCRAM mechanism will
	 * fail.
	 */
	if (port->hba->auth_method == uaMD5 && pwtype == PASSWORD_TYPE_MD5)
		auth_result = CheckMD5Auth(port, shadow_pass, logdetail);
	else
		auth_result = CheckSASLAuth(&pg_be_scram_mech, port, shadow_pass,
									logdetail);
```

这解释了两件事：把 HBA 从 `md5` 改成 `scram-sha-256`，老 MD5 账号会**直接登录失败**（不是回落到 MD5）；而 `password_encryption` 只影响**新设密码**的存储格式，改参数不会重算已有哈希，必须让用户重设一次密码才会升级成 SCRAM。

失败文案按方法区分，但**都不透露账号是否存在**：

```c
/* src/backend/libpq/auth.c（节选） */
		case uaPassword:
		case uaMD5:
		case uaSCRAM:
			errstr = gettext_noop("password authentication failed for user \"%s\"");
			/* We use it to indicate if a .pgpass password failed. */
			errcode_return = ERRCODE_INVALID_PASSWORD;
			break;
```

账号不存在时报的是 `role "nobody" does not exist`——这条**会**泄露存在性，是已知取舍：客户端要能区分"连错库/用户"与"密码错"。生产上想彻底防枚举，就把这类信息留在服务端日志里、只对外暴露泛化错误。

认证阶段还有一个总闸：`authentication_timeout`（默认 60 s），从 `BackendInitialize()` 开始计时，超时就断。它防的是"连上不说话"的半开连接占满 fork 出来的进程，跟 `idle_session_timeout` 不是一回事。调试期可以用 `pre_auth_delay` / `post_auth_delay` 人为拖慢两侧，观察连接卡在哪一步。

## TLS

`ssl = on` 之外至少要给 `ssl_cert_file` 与 `ssl_key_file`。协议下限由 `ssl_min_protocol_version` 控制，默认 `TLSv1.2`，属于 SIGHUP 级参数。

实测（自签证书，两条入口各连一次）：

```sql
SELECT ssl, version, cipher, bits FROM pg_stat_ssl WHERE pid = pg_backend_pid();
```

```text
 ssl | version |         cipher         | bits
-----+---------+------------------------+------
 t   | TLSv1.3 | TLS_AES_256_GCM_SHA384 |  256
```

`pg_stat_ssl` 的列很窄，够用：`ssl`、`version`、`cipher`、`bits`，外加双向认证时才有值的 `client_dn`、`client_serial`、`issuer_dn`。没有 ALPN 列，想知道走的是 `SSLRequest` 还是直连 TLS，只能看 `trace_connection_negotiation` 的日志。

几个常被忽略的点：

- `ssl = on` 不等于强制加密，客户端仍可明文连接；强制只能写在 HBA 里（只留 `hostssl`）。
- 换证书要 reload，但**已建立的连接不会重新协商**，旧连接继续用旧证书的会话密钥直到断开。
- TLS 的成本落在建连上，不落在每条语句上：长连接基线的 0.12–0.17 ms/语句与加密无关，而每次重连从 2.1–2.5 ms 涨到 6.2–8.0 ms（多一次 `SSLRequest` 往返 + 一次 TLS 1.3 握手 + 证书校验）。

## Connection Limits: Two Checkpoints

连接上限的判定分成两个地方，这是最容易误判的地方：一个在 `fork` 之前，一个在**已经占住槽位之后**。

postmaster 侧先按进程状态给结论，`CAC_*` 每个取值对应一条固定文案：

| 状态 | 返回给客户端的 `FATAL` |
| :--- | :--- |
| `CAC_STARTUP` | `the database system is starting up` |
| `CAC_NOTHOTSTANDBY` | `the database system is not yet accepting connections`（带 `DETAIL` 说明缺什么） |
| `CAC_SHUTDOWN` | `the database system is shutting down` |
| `CAC_RECOVERY` | `the database system is in recovery mode` |
| `CAC_TOOMANY` | `sorry, too many clients already` |

`CAC_TOOMANY` 之后不会立刻放弃，而是分配一个"死端"子进程专门给客户端回这条消息——这样客户端拿到的是完整 `ErrorResponse`，而不是一个裸 TCP reset。

保留槽位的语义写在 postmaster 的注释里，很值得读原文：

```c
/* src/backend/postmaster/postmaster.c（节选） */
/*
 * SuperuserReservedConnections is the number of backends reserved for
 * superuser use, and ReservedConnections is the number of backends reserved
 * for use by roles with privileges of the pg_use_reserved_connections
 * predefined role.  These are taken out of the pool of MaxConnections backend
 * slots, so the number of backend slots available for roles that are neither
 * superuser nor have privileges of the pg_use_reserved_connections is
 * (MaxConnections - SuperuserReservedConnections - ReservedConnections).
 *
 * If the number of remaining slots is less than or equal to
 * SuperuserReservedConnections, only superusers can make new connections.  If
 * the number of remaining slots is greater than SuperuserReservedConnections
 * but less than or equal to
 * (SuperuserReservedConnections + ReservedConnections), only superusers and
 * roles with privileges of pg_use_reserved_connections can make new
 * connections.  Note that pre-existing superuser and
 * pg_use_reserved_connections connections don't count against the limits.
 */
```

真正的执行点在 `InitPostgres()`，注释把"已占槽"这件事说得很直白：

```c
/* src/backend/utils/init/postinit.c（节选） */
	/*
	 * The last few regular connection slots are reserved for superusers and
	 * roles with privileges of pg_use_reserved_connections.  We do not apply
	 * these limits to background processes, since they all have their own
	 * pools of PGPROC slots.
	 *
	 * Note: At this point, the new backend has already claimed a proc struct,
	 * so we must check whether the number of free slots is strictly less than
	 * the reserved connection limits.
	 */
	if (AmRegularBackendProcess() && !am_superuser &&
		(SuperuserReservedConnections + ReservedConnections) > 0 &&
		!HaveNFreeProcs(SuperuserReservedConnections + ReservedConnections, &nfree))
	{
		if (nfree < SuperuserReservedConnections)
			ereport(FATAL,
					(errcode(ERRCODE_TOO_MANY_CONNECTIONS),
					 errmsg("remaining connection slots are reserved for roles with the %s attribute",
							"SUPERUSER")));

		if (!has_privs_of_role(GetUserId(), ROLE_PG_USE_RESERVED_CONNECTIONS))
			ereport(FATAL,
					(errcode(ERRCODE_TOO_MANY_CONNECTIONS),
					 errmsg("remaining connection slots are reserved for roles with privileges of the \"%s\" role",
							"pg_use_reserved_connections")));
	}
```

"已经 claim 了一个 proc struct 才检查" → 判定必须用**严格小于**：自己的槽位已经算进去了。

### Three Tiers Measured

`max_connections = 12`、`superuser_reserved_connections = 3`、`reserved_connections = 2`，普通角色可用槽位 = 12 − 3 − 2 = 7。用 `app`（普通角色）占满 7 个，然后依次尝试：

```text
-- 第 8 个 app 连接
FATAL:  remaining connection slots are reserved for roles with privileges of the "pg_use_reserved_connections" role

-- 占满 2 个保留槽位后，再来一个 app
FATAL:  remaining connection slots are reserved for roles with the SUPERUSER attribute

-- 超级用户
$ psql "host=127.0.0.1 dbname=postgres user=postgres" -c "select current_user"
 postgres
```

三条文案对应三个池子，边界是"剩余槽位"而不是"总占用"。运维上因此有一条硬建议：**给超级用户和救火角色留够保留槽位**，否则池子打满后连 `pg_terminate_backend` 都发不出去。

<div style="text-align: center;">

![槽位三段划分](./img/conn-slot-pools.svg)

</div>

<p style="text-align: center;">图 2. 槽位三段划分：max_connections 先被切成正常、pg_use_reserved_connections、superuser 三段，两条报错文案分别落在两个边界上；因为检查时自己已占槽，边界用的是严格小于。</p>

## What One Connection Costs

同样的 4 并发、8 秒 select-only，只改"是否复用连接"和"是否加密"，`pgbench` 的 `-C` 就是"每个事务重连一次"：

| 配置 | 建连耗时 | 吞吐 | 单语句延迟 |
| :--- | :--- | :--- | :--- |
| 复用连接，明文 | 5.0 ms（整个测试只付一次） | 23004 tps | 0.174 ms |
| 复用连接，`sslmode=require` | 41.5 ms（整个测试只付一次） | 31886 tps | 0.125 ms |
| 每事务重连，明文 | 2.1–2.5 ms | 771–899 tps | 即建连耗时本身 |
| 每事务重连，`sslmode=require` | 6.2–8.0 ms | 248–320 tps | 即建连耗时本身 |

两个必须说清楚的坑：

- 前两行的 23k vs 31k tps 是噪声（同一路径，握手只在开头一次），不要把差异当结论；结论是"复用连接时，语句延迟与加密无关"。
- 这些数字是 loopback + HBA `trust`，**不含** SCRAM 的四次往返，也不含网络 RTT。真实跨机房环境里，建连成本还要加上"客户端 RTT × 2 + 认证往返"，动不动就是几十毫秒。

内存侧：一个空闲客户端后端实测 RSS ≈ 11.3 MB（含共享内存映射，容器内）。`max_connections` 从 100 调到 1000，先撞的往往不是内存而是上下文切换——1000 个进程在同一批 CPU 上抢锁，`procArray` 的缓存行会互相打飞。

## Session State Does Not Survive a Reconnect

连接池、超时踢人、`pg_terminate_backend`，都会让"会话"消失。哪些东西跟着会话走，必须记清楚，因为它们在池化后会静默失效：

| 状态 | 存活范围 | 池化后表现 |
| :--- | :--- | :--- |
| 临时表 | 会话私有 | 换连接后 `relation does not exist` |
| `PREPARE` / 协议级 prepared statement | 会话私有 | 换连接后 `prepared statement does not exist` |
| `LISTEN` / `UNLISTEN` | 会话私有 | 换连接后收不到通知，且不报错 |
| `SET` / `SET LOCAL` | 会话 / 事务 | 事务池下 `SET` 会污染下一条借出的连接 |
| `WITH HOLD` 游标 | 会话私有 | 换连接后游标没了 |
| 会话级 advisory lock | **全局**，随会话结束释放 | 锁还在，但持有者不是你那条连接 |
| 会话级临时 schema、`search_path` | 会话私有 | 解析行为随连接漂移 |

实测切一刀看：会话 A 建临时表、`PREPARE`、`LISTEN`、拿 advisory lock，会话 B 逐项探查。

```text
-- A: CREATE TEMP TABLE t_state(id int); PREPARE p_state(int) AS SELECT $1;
--    LISTEN chan_state; SELECT pg_advisory_lock(4242);   -- pid = 176

-- B:
SELECT count(*) FROM pg_class WHERE relname = 't_state';      -- 1  ← 目录里看得见
SELECT * FROM t_state;                                        -- ERROR: relation "t_state" does not exist
EXECUTE p_state(1);                                           -- ERROR: prepared statement "p_state" does not exist
SELECT count(*) FROM pg_listening_channels();                 -- 0  ← 频道是本会话的
SELECT locktype, objid, pid FROM pg_locks WHERE locktype = 'advisory';
--  advisory | 4242 | 176                                    ← 锁是全局的，看得见别人的
```

四个观察正好覆盖四类语义：临时表在系统目录里全局可见但别的会话访问不了；`PREPARE` 与 `LISTEN` 完全不可见；advisory lock 全局可见、跨会话生效。A 退出后再查，`pg_locks` 里 4242 归零，`pg_class` 里 `t_state` 归零——**临时表与 advisory lock 都随进程消亡**（advisory lock 的释放是 `PGPROC` 回收的一部分）。

## Idle Is Not Free

`pg_stat_activity.state` 只有六个取值，排障时全靠它们区分"占着不干活"和"真在干活"：

| `state` | 含义 | 危险性 |
| :--- | :--- | :--- |
| `active` | 正在执行 | 正常 |
| `idle` | 事务外空闲，等客户端发下一条 | 占槽位，不占快照 |
| `idle in transaction` | 事务开着，等客户端 | **最危险**：钉住 `OldestXmin`，阻塞 vacuum 回收 |
| `idle in transaction (aborted)` | 事务已失败但没回滚 | 同上，且持锁 |
| `fastpath function call` | 走 fast-path 调函数 | 少见 |
| `disabled` | 统计被关 | 该查 `track_activities` |

两个超时参数各管一段，实测（`idle_session_timeout = 3s`、`idle_in_transaction_session_timeout = 4s`）：

```text
-- 会话 A：连上就发呆
FATAL:  terminating connection due to idle-session timeout

-- 会话 B：BEGIN; SELECT 1; 然后发呆
FATAL:  terminating connection due to idle-in-transaction timeout
```

被踢之前从第三个连接能同时看到两种状态，`wait_event_type` 都是 `Client`（等服务端读不到数据，本质是等网络）：

```text
 pid |        state        | wait_event_type |    in_state
-----+---------------------+-----------------+-----------------
 162 | idle in transaction | Client          | 00:00:01.082354
 154 | idle                | Client          | 00:00:01.120732
```

`idle in transaction` 为什么危险，见 [MVCC](/docs/CS/DB/PostgreSQL/MVCC.md)：它的快照让 `OldestXmin` 停在那里，所有比它新的死元组都不能回收，[Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md) 只能干看着。所以 `idle_in_transaction_session_timeout` 应该在生产上默认开，而不是等出事再 `pg_terminate_backend`。

## Protocol: Simple vs Extended Query

认证完成后进入消息循环，前端消息都带一个类型字节：

| 消息 | 字节 | 用途 |
| :--- | :--- | :--- |
| Query | `Q` | 简单查询：一条 SQL 文本，解析、规划、执行一次完成 |
| Parse / Bind / Describe / Execute | `P` `B` `D` `E` | 扩展查询：分四步，中间产物可复用 |
| Sync / Flush | `S` `H` | 结束一个扩展查询回合 / 提前要结果 |
| CopyIn / CopyOut | `d` `c` `f` | `COPY` 的流式数据 |
| Terminate | `X` | 正常断开 |

扩展查询是预编译语句的基础：`Parse` 只解析分析并返回语句名，`Bind` 绑参数，`Execute` 才真正跑。后果有两个：同一个语句名可以多次 `Bind/Execute`；参数值在 `Parse` 阶段未知，PG 只能用通用计划（除非 `plan_cache_mode = force_custom_plan`）。很多"预编译后计划变差"的根因在这里，不在统计信息——细节见 [Query](/docs/CS/DB/PostgreSQL/Query.md)。

简单查询相反：文本里可以塞多条语句、可以带 `BEGIN`，代价是每次都要完整解析规划。`psql -c "a; b; c"` 会把三条包进一个隐式事务，就是这个机制的直接后果。

## Connection Pooling

把连接数压到 CPU 核数量级、前面挂池子，是唯一可扩展的做法。池化粒度决定兼容性代价：

| 方案 | 池化粒度 | 代价 |
| :--- | :--- | :--- |
| PgBouncer `session` | 客户端断开才归还 | 几乎无兼容性问题，但后端连接数仍等于客户端数 |
| PgBouncer `transaction` | 事务结束即归还 | 后端连接数 ≈ 并发事务数，收益最大；上表的会话状态全部不可用 |
| PgBouncer `statement` | 语句结束即归还 | 禁止跨语句事务，只适合 autocommit |
| 应用侧池 | 进程内复用 | 无额外组件，但每个应用实例各自持有连接 |

`transaction` 模式按官方兼容表判定：`SET`/`RESET`、`LISTEN` 标为 Never；协议级 prepared statement 在 PG 14 + PgBouncer 1.21 之后是支持的（服务端侧命名语句由 PgBouncer 跟踪）。这条决定了 ORM 能不能上事务池——很多框架默认在会话级 `SET` 参数（`search_path`、`timezone`、`statement_timeout`），迁移前必须先关掉或改成事务级。

文件描述符也要算：每个用户用自己账号登录时，峰值约 `max_client_conn + pool_size × 库数 × 用户数`；共用同一个库账号时是 `max_client_conn + pool_size × 库数`。容器里 `ulimit -n` 默认 1024，这个公式很容易被顶穿。

## Inspecting Live Connections

```sql
-- 谁在占槽位：state 与 wait_event 是排障入口
SELECT pid, usename, datname, application_name, state,
       wait_event_type, wait_event, now() - state_change AS in_state,
       now() - xact_start AS in_xact
FROM pg_stat_activity
WHERE backend_type = 'client backend'
ORDER BY in_state DESC;

-- 按状态汇总，先看结构再抓个案
SELECT state, count(*) FROM pg_stat_activity
WHERE backend_type = 'client backend' GROUP BY 1 ORDER BY 2 DESC;

-- 最老的 idle in transaction：优先踢这些
SELECT pid, usename, datname, now() - state_change AS idle_for, query
FROM pg_stat_activity
WHERE state = 'idle in transaction'
ORDER BY idle_for DESC LIMIT 5;

-- 加密状态（只有当前连接，看别人要按 pid join）
SELECT pid, ssl, version, cipher, bits FROM pg_stat_ssl;

-- HBA 解析结果与错误：注意 error 非空时还要回日志确认是否真的 reload 了
SELECT line_number, type, database, user_name, address, auth_method, error
FROM pg_hba_file_rules WHERE error IS NOT NULL;
```

排障顺序建议固定成三步：连不上先看 `pg_hba_file_rules` 的 `error`、再看日志里最后一条 `FATAL` 原文（HBA 拒绝、密码错、`too many clients` 的文案完全不同）；连上但慢先看 `state` / `wait_event`；连接数打满先分 `idle` 与 `idle in transaction`，再决定是加池子还是调超时。

## Counterintuitive Points

1. **不是"认证通过才 fork"**：postmaster 先 fork，子进程再认证。认证失败的进程从未登记 `PGPROC`，`pg_stat_activity` 里查不到，日志里才有。
2. **一次 `psql` 连接失败可能打两条 `FATAL`**：libpq 先试 SSL 再回落明文，两个后端各报一次。
3. **HBA 里语法错不是"跳过这一行"**：整份文件不被采纳，旧规则继续生效，日志只说 `was not reloaded`。
4. **`pg_hba_file_rules` 不等于生效规则**：它显示的是文件解析结果，`error` 非空时视图与现状可能完全相反。
5. **保留槽位在"已占槽"之后才判**：所以判定用严格小于，文案也和 `sorry, too many clients already` 完全不同。
6. **TLS 的成本在建连，不在语句**：长连接下加密与明文单语句延迟同级（0.12–0.17 ms），重连才从 2 ms 涨到 6–8 ms。
7. **`ssl = on` 不强制加密**：客户端照样能明文连，只有 HBA 写 `hostssl` 才是真的强制。
8. **临时表在 `pg_class` 里全局可见，却访问不了**：目录是全局的，访问权限按会话隔离；拿 `pg_class` 判断"表在不在"会得出错误结论。
9. **advisory lock 是全局的，不是会话状态**：别的连接能在 `pg_locks` 里看到它，但只有持有者的会话结束时才释放。
10. **`idle in transaction` 比 `active` 更该被处理**：它不消耗 CPU，却钉住 `OldestXmin`，让整库的 vacuum 无法推进。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Query](/docs/CS/DB/PostgreSQL/Query.md)
- [MVCC](/docs/CS/DB/PostgreSQL/MVCC.md)
- [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)
- [Lock](/docs/CS/DB/PostgreSQL/Lock.md)
- [Performance](/docs/CS/DB/PostgreSQL/Performance.md)

## References

1. [PostgreSQL 官方文档: Client Authentication](https://www.postgresql.org/docs/18/client-authentication.html)
2. [PostgreSQL 官方文档: The pg_hba.conf File](https://www.postgresql.org/docs/18/auth-pg-hba-conf.html)
3. [PostgreSQL 官方文档: Connection Settings](https://www.postgresql.org/docs/18/runtime-config-connection.html)
4. [PostgreSQL 官方文档: Frontend/Backend Protocol](https://www.postgresql.org/docs/18/protocol.html)
5. [PostgreSQL 官方文档: Protocol Flow](https://www.postgresql.org/docs/18/protocol-flow.html)
6. [PostgreSQL 官方文档: SASL Authentication](https://www.postgresql.org/docs/18/sasl-authentication.html)
7. [PostgreSQL 官方文档: Monitoring Database Activity](https://www.postgresql.org/docs/18/monitoring-stats.html)
8. [PgBouncer 官方文档: Configuration](https://www.pgbouncer.org/config.html)
9. [PgBouncer 官方文档: Features](https://www.pgbouncer.org/features.html)
