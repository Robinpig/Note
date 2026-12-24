## Introduction

> [!IMPORTANT]
> 版本基线 **Redis 8.12.2**（`config.c` / `acl.c` / `networking.c`）。本页讲**暴露面**：默认形态下 Redis 监听在哪、谁能连上、连上之后能做什么、以及 8.12 在集群 bus 上新增的那道默认拦截。
> ACL 的用户模型、规则语法、selector 语义见 [acl.md](/docs/CS/DB/Redis/acl.md)；配置项全量与 `CONFIG SET` 机制见 [config.md](/docs/CS/DB/Redis/config.md)。本页不重复这两块，只讲它们如何组成一条防线。

Redis 的默认姿态很特殊：**单进程、无认证、无加密、所有命令都可执行**。它的安全边界从来不在"默认安全"，而在"部署者显式收口"。很多人把它当成一个只在内网、只被自己应用访问的缓存，于是四层收口只做了半层——这正是绝大多数 Redis 被入侵事件的成因。

一个必须尽早建立的概念：Redis 的安全不是**一个开关**，而是**四层依次收口**，每层的默认值和失败模式都不同。

## Attack Surface

| 层 | 控制手段 | 默认状态 | 缺失时的后果 |
| :-- | :-- | :-- | :-- |
| 网络 | `bind`、`protected-mode`、安全组 | 配置文件 bind 回环、`protected-mode yes` | 端口直接暴露在公网 |
| 传输 | `tls-port`、`tls-cert-file`、`tls-ca-cert-file` | 无 TLS | 口令与数据明文过网 |
| 认证 | `requirepass`、ACL user | 无口令（`default` 用户 `NOPASS`） | 任何人连上即全权限 |
| 能力 | `enable-protected-configs`、`enable-debug-command`、`enable-module-command`、`rename-command` | 前三个 `no`，无命令改名 | 可改 `dir` 写文件、可 `DEBUG` 崩溃、可加载任意 `.so` |

![安全四层](img/security-layers.svg)

图读法：从外到内四层，箭头表示攻击者推进方向。任一层被绕过，后面几层就要独立承担全部压力——这也是为什么"内网所以不设密码"是最常见的错误前提：一旦有一台机器被拿下，Redis 的端口在内网里是**完全开放**的。

## Network Exposure

`bind` 的默认值有两套，必须分清，这是最容易误判的一处：

| 场景 | 实际监听 |
| :-- | :-- |
| 不写 `bind`，直接 `redis-server` | `CONFIG_DEFAULT_BINDADDR` 即 `*` 与 `-::*`，**监听所有接口** |
| 用发行版 `redis.conf` 启动 | 文件里写着 `bind 127.0.0.1 -::1`，**只监听回环** |

也就是说，"Redis 默认只监听本机"这个说法只对**带配置文件启动**成立。裸跑二进制（容器里 `command: redis-server` 而不挂配置、或 `redis-server --port 6379`）时监听的是全部接口，此时唯一的兜底就是 `protected-mode`。

`protected-mode` 的判定不是"有没有 bind"，而是两个条件的合取（`networking.c` 的 `acceptTcpHandler`）：

```c
if (server.protected_mode && DefaultUser->flags & USER_FLAG_NOPASS) {
    if (connIsLocal(conn) != 1) { /* 回 -DENIED 并 freeClientAsync */ }
}
```

三个细节值得记住：

- 看的是 **`default` 用户有没有密码**，不是看 `bind` 有没有配。所以 `CONFIG SET requirepass xxx` 之后，`protected-mode` 立刻不再拦截——因为 `USER_FLAG_NOPASS` 位被清掉了。
- `connIsLocal` 对 unix socket 也返回 1，所以本地 socket 永远放行。
- 拒绝方式不是静默断开，而是先写一段以 `-DENIED` 开头的说明（列出四种解决办法），再关闭连接并 `stat_rejected_conn++`。这个计数在 `INFO stats` 里可见，是排查"为什么连不上"的第一手线索。

它的定位是**防误配**而不是安全边界：文案本身就教你可以从回环执行 `CONFIG SET protected-mode no` 再 `CONFIG REWRITE` 关掉它。一个有本地 shell 权限的人随时能关，所以别把它当成访问控制。

## Transport

TLS 相关配置项按用途分三组，混用会踩坑：

| 组 | 配置 | 默认 |
| :-- | :-- | :-- |
| 客户端端口 | `tls-port`、`tls-cert-file`、`tls-key-file`、`tls-ca-cert-file`、`tls-ca-cert-dir` | `tls-port 0`（不开） |
| 客户端校验 | `tls-auth-clients` | **`yes`** |
| 复制 / 集群 | `tls-replication`、`tls-cluster` | 都是 `no` |

`tls-auth-clients` 默认是 `yes`（`TLS_CLIENT_AUTH_YES`），含义是**强制客户端出示证书**。这是"配完 TLS 反而连不上"的头号原因：只配了服务端证书和私钥、没配 `tls-ca-cert-file`，客户端又没带证书，握手直接被拒。三种取值的语义是：

- `yes`：必须客户端证书，且必须能由 CA 验证（mTLS）。
- `optional`：客户端证书可选，带了就验。
- `no`：不要求客户端证书，服务端单向 TLS。

另外三个易错点：

- `tls-protocols` 默认空字符串，表示用 OpenSSL 的默认协议集；要限制到 TLSv1.2+ 得显式写 `tls-protocols "TLSv1.2 TLSv1.3"`。
- 复制与集群的 TLS 是**独立开关**。只开 `tls-port` 不会让主从链路加密，得开 `tls-replication yes`；集群 bus 同理要 `tls-cluster yes`（见下节）。
- `tls-port` 是 `MODIFIABLE` 但需要编译期支持。未编译 TLS 的二进制上执行 `CONFIG SET tls-port` 会直接报 `TLS support is not compiled in, cannot set a TLS port.`——本次基线环境的编译就未开 `BUILD_TLS`，所以本节的运行时行为未做实测，配置项与默认值均取自 `config.c`。

## Cluster Bus

8.12 新增了一个默认开启的保护：`cluster-bus-port-protected-mode`，默认 `yes`。它的规则很短——**集群节点若没开 `tls-cluster`，就不允许 bus 端口处于未认证状态**：

```c
static int clusterBusPortProtectionUnmet(void) {
    return server.cluster_enabled && server.cluster_bus_port_protected_mode && !server.tls_cluster;
}
```

触发时启动直接失败，报错文案把因果关系讲得很清楚：bus 端口上任何能连上的主机都能说集群协议、都能加入集群，进而威胁整个集群。两条出路只有两个——开 `tls-cluster yes`（每个 bus 对端都必须出示能由 CA 验证的证书），或显式写 `cluster-bus-port-protected-mode no` 承认"这个端口只对可信主机可达（比如有防火墙）"。

为什么单独做这一层：客户端端口的认证与 bus 端口的认证是两套。`tls-auth-clients` 只管客户端端口，而集群 bus 走 `clusterAcceptHandler`，它**总是**要求对端证书——前提是 `tls-cluster` 开着。所以"我的客户端已经上 TLS 了"并不等于 bus 安全。

运行期改这个开关也受同样的约束，但报错文案不同（`CONFIG SET` 路径）：

```text
can't enable cluster-bus-port-protected-mode while tls-cluster is disabled, as that leaves
the cluster bus port unauthenticated; enable tls-cluster first, or in the same CONFIG SET command
```

反过来，把 `cluster-bus-port-protected-mode` 关掉会打一条 `WARNING`，说明 bus 端口未认证、只应被可信主机访问。这套"默认拒绝 + 关掉要显式承认"的设计，和 `protected-mode` 是同一个思路，只是对象从客户端换成了集群内部。

## Authentication

`requirepass` 在 ACL 引入后只剩一层语法糖的含义：它等价于**给 `default` 用户设密码并清掉 `NOPASS` 位**（`ACLUpdateDefaultUserPassword`）。所以不存在"两套密码体系"，只有一套用户模型加一个老式入口。

这里有一个必须知道的事实：**`CONFIG GET requirepass` 返回明文**。

```text
127.0.0.1:6398> CONFIG GET requirepass
requirepass
secret123
```

`requirepass` 带 `SENSITIVE_CONFIG` 标记，但这个标记的作用范围是**命令参数脱敏**——`CONFIG SET` 时把参数替换成 `(redacted)`，避免密码通过 `SLOWLOG`、`MONITOR`、`CLIENT LIST` 之类流出（`redactClientCommandArgument`）。它**不**影响 `CONFIG GET`。

推论很直接：任何拿到 `+config` 权限的账号都能读出实例口令，进而换一个身份连进来。这就是 [acl.md](/docs/CS/DB/Redis/acl.md) 里"不要给应用账号 `+config`"的硬理由——不是建议，是这条链路的必然结果。

同一组里带 `SENSITIVE_CONFIG` 的还有 `masterauth`、`masteruser`、`tls-key-file-pass`、`tls-client-key-file-pass`。

## Capability Lockdown

连上之后能干什么，由三个 `IMMUTABLE` 枚举控制，取值统一是 `no` / `yes` / `local`，默认全部 `no`：

| 配置 | 管什么 | 默认 | 放开方式 |
| :-- | :-- | :-- | :-- |
| `enable-protected-configs` | `CONFIG SET` 能否改 `PROTECTED_CONFIG` 标记的项 | `no` | 改配置文件重启 |
| `enable-debug-command` | 整个 `DEBUG` 命令 | `no` | 同上 |
| `enable-module-command` | `MODULE LOAD` / `LOADEX` / `UNLOAD` | `no` | 同上 |

三个都是 `IMMUTABLE_CONFIG`——不能热改，只能改文件重启。`local` 这一档的含义是"允许来自本机连接的调用"，给"必须在实例上手工排障"的场景留了个口子而不用彻底放开。

`PROTECTED_CONFIG` 标记的配置项只有两个：`dir` 与 `dbfilename`。这两个恰好是"写文件"攻击（把 RDB 写到 `~/.ssh/authorized_keys`、写 crontab）的必经之路，所以被单独拎出来。实测三类拒绝的文案各不相同，排障时要按文案区分原因：

```text
> CONFIG SET dir /tmp
(err) CONFIG SET failed (possibly related to argument 'dir') - can't set protected config
> CONFIG SET dbfilename x.rdb
(err) CONFIG SET failed (possibly related to argument 'dbfilename') - can't set protected config
> CONFIG SET enable-protected-configs yes
(err) CONFIG SET failed (possibly related to argument 'enable-protected-configs') - can't set immutable config
```

`can't set protected config` 是"有这个开关但没放开"，`can't set immutable config` 是"这个开关本身就不能热改"。注意 `enable-protected-configs` 是**放行**开关——把它设成 `yes` 是允许改 `dir`，不是禁止。

`MODULE` 的粒度是**子命令级**：`module-load` / `module-loadex` / `module-unload` 三个子命令带 `CMD_PROTECTED` 标记，`module-list` / `module-help` 不带。所以 `MODULE LIST` 照常可跑，`MODULE LOAD` 会被拒：

```text
> MODULE LIST
1) 1) "name"
   2) "vectorset"
   3) "ver"
   4) (integer) 1
> MODULE LOAD /tmp/nope.so
(err) MODULE command not allowed. If the enable-module-command option is set to "local",
you can run it from a local connection, otherwise you need to set this option in the
configuration file, and then restart the server.
```

所以"我禁了 MODULE 为什么还能看到模块列表"不是配置失效。

## Dangerous Commands

`ACL CAT dangerous` 给出的是 Redis 自己认定的危险集合，8.12 的内容比老版本长不少，几个方向：

- **摧毁数据**：`flushall`、`flushdb`、`swapdb`、`restore`。
- **改运行形态**：`config|set`、`config|rewrite`、`replicaof`、`slaveof`、`failover`、`shutdown`、`save`、`bgsave`、`bgrewriteaof`。
- **越权读写**：`keys`（全库扫描）、`migrate`、`restore-asking`、`sync`、`psync`。
- **引擎内部**：`debug`、`module|load`、`module|unload`、`pfdebug`、`pfselftest`。
- **近几个版本新进的几族**：`backup|start` / `backup|seal` / `backup|abort` / `backup|list` / `backup|status` / `backup|cleanup`（8.10，见 [Backup](/docs/CS/DB/Redis/Backup.md)）、`bless|set` / `bless|clear`（8.12）、`hotkeys|start` / `hotkeys|get` / `hotkeys|reset` / `hotkeys|stop`（8.6，见 [monitoring](/docs/CS/DB/Redis/monitoring.md)）、`trimslots`（8.4）。

这张清单说明 `+@dangerous` 不能无脑给，但也说明**不能无脑收**：`backup|status`、`hotkeys|get` 这类只读子命令被一起圈进来了，运维账号需要的正是这一族。实际做法是按子命令授权，例如 `+backup|status +hotkeys|get`，而不是整个 `+@dangerous`。

另一条路是 `rename-command`，它和 ACL 是两种完全不同的收口方式：

| 维度 | ACL | `rename-command` |
| :-- | :-- | :-- |
| 生效时机 | 运行期随时 | 只在配置加载期 |
| 作用范围 | 按用户（谁能用） | 全局（把命令从命令表里抹掉） |
| 可否回滚 | `ACL SETUSER` 即可 | 必须重启 |
| 能否被 `CONFIG SET` 改 | 是 | 否，`CONFIG SET rename-command` 报 `Unknown option or number of arguments` |

`rename-command CONFIG ""` 会把命令从命令表里直接删除（空串即删除），`rename-command CONFIG b840fc02...` 则重新挂到一个不可猜的名字下。有三个坑：

- 集群里每个节点的配置必须一致，否则同一客户端连到不同节点会得到不同命令表。
- 改名会改变 `COMMAND` 输出与 ACL 规则里的名字，依赖命令名的监控/审计会失效。
- **AOF 里已有的旧命令名会导致重放失败**，复制流里已传输的旧名也会对端不认。所以它只能在"确认没有历史 AOF、且命令没在复制流里出现过"的前提下安全使用——这也是 8.x 里它逐渐被 ACL 取代的原因：ACL 能表达"某用户不能用某命令"，而不用碰全局命令表。

## Hardening Checklist

上线前按这张表逐项核，右列是可以直接跑的验证命令：

| 项 | 目标状态 | 验证 |
| :-- | :-- | :-- |
| 监听地址 | 只绑内网网卡或回环 | `CONFIG GET bind`、`ss -lntp \| grep 6379` |
| 未认证访问 | 已设口令或用 ACL 关掉 `default` | `redis-cli -h <ip> PING` 应回 `NOAUTH` |
| 危险命令 | 应用账号无 `+@dangerous`、无 `+config` | `ACL DRYRUN app CONFIG SET dir /tmp` |
| 配置改写 | `enable-protected-configs no`（默认） | `CONFIG GET enable-protected-configs` |
| 调试/模块 | 两个 `enable-*` 保持 `no` | `CONFIG GET enable-debug-command` |
| 集群 bus | `tls-cluster yes`，或显式关保护并加防火墙 | 启动日志无 `cluster bus port is not authenticated` |
| 传输 | 跨网段必须 TLS，`tls-auth-clients` 按需定 | `redis-cli --tls ... PING` |
| 文件权限 | `dir` 与 RDB/AOF 文件对 redis 用户之外不可读 | `ls -l <dir>` |

最后一条最容易被漏：Redis 的口令、RDB 快照、AOF 都是明文文件。`CONFIG GET requirepass` 能读出明文，`dump.rdb` 里也能直接 `strings` 出 value。所以"数据库加了密码"并不等于"数据受保护"，磁盘加密和目录权限是这条链路的最后一环。

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [acl](/docs/CS/DB/Redis/acl.md)
- [config](/docs/CS/DB/Redis/config.md)
- [server](/docs/CS/DB/Redis/server.md)
- [Backup](/docs/CS/DB/Redis/Backup.md)
- [monitoring](/docs/CS/DB/Redis/monitoring.md)

## References

1. [Redis Security](https://redis.io/docs/latest/operate/oss_and_stack/management/security/)
2. [Redis TLS Support](https://redis.io/docs/latest/operate/oss_and_stack/management/security/encryption/)
