## Introduction

> [!IMPORTANT]
> 版本基线 **Redis 8.12.2**（`acl.c`）。本页讲 ACL 的**模型**（user / selector 两层）、**规则语法**、**校验路径**，以及它与 `requirepass`、复制、Sentinel 的交叉点。
> 认证失败的行为、`AUTH` 命令本身的回复格式见 [server.md](/docs/CS/DB/Redis/server.md)；ACL 规则的持久化与 `CONFIG REWRITE` 的关系见 [persist.md](/docs/CS/DB/Redis/persist.md)（配置改写部分）。

Redis 6.0 引入 ACL 之前，"权限"只有一层：`requirepass` 一个全局密码，谁能连上谁就有全部权限。ACL 把这层拆成了**三个正交维度**——能不能跑这条命令、能不能碰这个 key、能不能订阅这个 channel——并允许把它们打包成多个具名用户。

一个容易忽略的点：ACL 的**规则集合不是一层**。`user` 里挂的是 `selectors` 列表，每条规则实际落在某个 selector 上；命令只有"命中任意一个 selector"才算放行。理解这一点，才能解释 `(…)` 语法、`clearselectors`，以及为什么 `ACL GETUSER` 的输出里有嵌套。

## Users and Selectors

`server.h` 里 `user` 结构把"账号"和"权限"分开了：

```c
typedef struct {
    sds name;       /* The username as an SDS string. */
    redisAtomic uint32_t flags; /* See USER_FLAG_* */
    list *passwords; /* A list of SDS valid passwords for this user. */
    list *selectors; /* A list of selectors this user validates commands
                        against. This list will always contain at least
                        one selector for backwards compatibility. */
    robj *acl_string; /* cached string represent of ACLs */
    configSource source; /* Startup source of this user's configuration. */
} user;
```

四个字段各管一段：

| 字段 | 作用 | 备注 |
| :-- | :-- | :-- |
| `passwords` | 该用户的全部合法口令（可多个） | 存的是 SHA-256 十六进制串，不是明文 |
| `flags` | `USER_FLAG_ENABLED` / `DISABLED` / `NOPASS` / `SANITIZE_PAYLOAD(_SKIP)` | 用 `redisAtomic`，因为 IO 线程会读 |
| `selectors` | 权限规则集合 | 至少一条（root），`reset` 会重建 |
| `acl_string` | `ACL GETUSER` / `LIST` 的输出缓存 | 规则一改就 `decrRefCount` 置空 |

`flags` 的四个位在 `server.h` 里注释得很直白：

```c
#define USER_FLAG_ENABLED (1<<0)        /* The user is active. */
#define USER_FLAG_DISABLED (1<<1)       /* The user is disabled. */
#define USER_FLAG_NOPASS (1<<2)         /* The user requires no password, any
                                           provided password will work. For the
                                           default user, this also means that
                                           no AUTH is needed, and every
                                           connection is immediately
                                           authenticated. */
#define USER_FLAG_SANITIZE_PAYLOAD (1<<3)       /* The user require a deep RESTORE
                                                 * payload sanitization. */
```

`NOPASS` 那段注释是 `default` 用户"不登录也能用"的全部解释——不是特殊逻辑，只是同一个位。

单个 selector 的位图与列表（`acl.c`，selector 结构是文件私有的，不出 `acl.c`）：

```c
typedef struct {
    uint32_t flags; /* See SELECTOR_FLAG_* */
    uint64_t allowed_commands[USER_COMMAND_BITS_COUNT/64];
    sds **allowed_firstargs;
    list *patterns;  /* A list of allowed key patterns. If this field is NULL
                        the user cannot mention any key in a command, unless
                        the flag ALLKEYS is set in the user. */
    list *channels;  /* A list of allowed Pub/Sub channel patterns. ... */
    sds command_rules; /* A string representation of the ordered categories and commands ... */
} aclSelector;
```

命令位图是**定长 1024 位**（`USER_COMMAND_BITS_COUNT 1024`），按 `commandId` 打点，不是按命令名。8.12 的命令表已有 500 多条，仍在 1024 以内；这条上限是 `ACLSetSelector` 里 `if (id >= USER_COMMAND_BITS_COUNT) return C_ERR;` 的硬边界，将来命令数破千需要改结构。

`allowed_firstargs` 是"只放行某个子命令"的实现：命令位没打上时，再比对 `argv[1]` 是否在允许名单里，所以 `+config|get` 这种写法能生效，而 `+config` 会连 `CONFIG SET` 一起放行。

![ACL 的两层模型：user 与 selector](img/acl-selectors.svg)

图读法：左边一个 user 挂多条 selector；每条 selector 自带「命令位图 + key 模式 + channel 模式 + 首参白名单」。判定一条命令时，只要**任意一条** selector 三个维度都通过就放行，所以规则是"并集"，不是"交集"。

## Rule Syntax

`ACL SETUSER` 的每条规则字符串，最终落到 `ACLSetUser()` 的一串分支上。函数前半段处理**账号级**规则，后半段把不认识的规则转交 root selector：

```c
int ACLSetUser(user *u, const char *op, ssize_t oplen) {
    ...
    } else if (!strcasecmp(op,"nopass")) {
        atomicSet(u->flags, u->flags | USER_FLAG_NOPASS);
        listEmpty(u->passwords);
    } else if (!strcasecmp(op,"resetpass")) {
        atomicSet(u->flags, u->flags & ~USER_FLAG_NOPASS);
        listEmpty(u->passwords);
    } else if (op[0] == '>' || op[0] == '#') {
        sds newpass;
        if (op[0] == '>') {
            newpass = ACLHashPassword((unsigned char*)op+1,oplen-1);
        } else {
            if (ACLCheckPasswordHash((unsigned char*)op+1,oplen-1) == C_ERR) {
                errno = EBADMSG;
                return C_ERR;
            }
            newpass = sdsnewlen(op+1,oplen-1);
        }
        ...
    } else if (op[0] == '(' && op[oplen - 1] == ')') {
        aclSelector *selector = aclCreateSelectorFromOpSet(op, oplen);
        if (!selector) {
            /* No errorno set, propagate it from interior error. */
            return C_ERR;
        }
        listAddNodeTail(u->selectors, selector);
        return C_OK;
    } else if (!strcasecmp(op,"clearselectors")) {
        ...
    } else if (!strcasecmp(op,"reset")) {
        serverAssert(ACLSetUser(u,"resetpass",-1) == C_OK);
        serverAssert(ACLSetUser(u,"resetkeys",-1) == C_OK);
        serverAssert(ACLSetUser(u,"resetchannels",-1) == C_OK);
        if (server.acl_pubsub_default & SELECTOR_FLAG_ALLCHANNELS)
            serverAssert(ACLSetUser(u,"allchannels",-1) == C_OK);
        serverAssert(ACLSetUser(u,"off",-1) == C_OK);
        serverAssert(ACLSetUser(u,"sanitize-payload",-1) == C_OK);
        serverAssert(ACLSetUser(u,"clearselectors",-1) == C_OK);
        serverAssert(ACLSetUser(u,"-@all",-1) == C_OK);
    } else {
        aclSelector *selector = ACLUserGetRootSelector(u);
        if (ACLSetSelector(selector, op, oplen) == C_ERR) {
            return C_ERR;
        }
    }
```

从这段能读出四条实操结论：

1. `>` 后跟明文、`#` 后跟 64 位 SHA-256 十六进制；`#` 会先 `ACLCheckPasswordHash` 校验长度与字符集，写错直接 `EBADMSG`。
2. `reset` 不是"把所有位清零"，而是**依次调用** `resetpass` / `resetkeys` / `resetchannels` / `off` / `sanitize-payload` / `clearselectors` / `-@all`；所以 `reset` 后用户是**关闭**状态，必须再写 `on`。
3. `(…)` 是一条**新增 selector**，不是修改现有 selector；`clearselectors` 会保留 root 那条（`serverAssert(listNext(&li))` 先跳过它）。
4. 除了上面这些关键字，其余一律进 root selector，包括 `+cmd`、`-@cat`、`~pattern`、`&channel`、`%R~`、`%W~`、`%RW~`。

key 模式的三个前缀值得单独记：

| 写法 | 含义 | 影响 |
| :-- | :-- | :-- |
| `~pat` | 读写都允许 | 等价 `%RW~pat` |
| `%R~pat` | 只读命令可访问 | `GET`/`EXISTS` 放行，`SET` 拒绝 |
| `%W~pat` | 只写命令可访问 | `SET`/`DEL` 放行，`GET` 拒绝 |

读写判定不是看命令名，而是看命令 JSON 里的 `key_specs` 是否标了 `RO`/`RW`/`OW`，所以自定义 module 命令（例如 `JSON.SET`）必须自己声明 key spec 才能被 `%R~`/`%W~` 正确区分。

## Permission Check

真正的入口在 `processCommand` 调用链里，落到 `ACLCheckAllPerm()`：

```c
int ACLCheckAllPerm(client *c, pendingCommand *pcmd, int *idxptr) {
    /* The cached key result holds key positions within pcmd->argv, so it is only
     * usable for the command we are actually about to check. */
    serverAssert(!pcmd || (pcmd->cmd == c->cmd));
    return ACLCheckAllUserCommandPerm(c->user, c->cmd, c->argv, c->argc,
                getClientCachedKeyResult(pcmd), idxptr);
}
```

函数体只有一行，但那个 `pendingCommand` 参数是 8.x 的性能细节：**key 位置在解析阶段就算过一次**，ACL 校验直接复用这份缓存（`getClientCachedKeyResult`），不再重新走 `key_specs` 推导。所以同样一条 `MSET`，ACL 的开销是"查缓存 + 比模式"，与 key 数量近似线性，而不是"每条 key 再解析一遍命令"。

`idxptr` 是出错时的定位（第几个参数越权），`ACL DRYRUN` 与错误信息里的参数下标都靠它。

校验失败会被写进 ACL 日志，条目结构如下（`acl.c`）：

```c
typedef struct ACLLogEntry {
    uint64_t count;     /* Number of times this happened recently. */
    int reason;         /* Reason for denying the command. ACL_DENIED_*. */
    int context;        /* Toplevel, Lua or MULTI/EXEC? ACL_LOG_CTX_*. */
    sds object;         /* The key name or command name. */
    sds username;       /* User the client is authenticated with. */
    mstime_t ctime;     /* Milliseconds time of last update to this entry. */
    sds cinfo;          /* Client info (last client if updated). */
    long long entry_id;         /* The pair (entry_id, timestamp_created) is a unique identifier ... */
    mstime_t timestamp_created; /* UNIX time in milliseconds at the time of this entry's creation. */
} ACLLogEntry;
```

`count` 说明日志是**聚合**的：同样的 (user, 命令/key, 原因, 上下文) 只累加计数，不会把 10 万次越权刷成 10 万条。`context` 区分顶层命令、Lua 内、`MULTI/EXEC` 内三种来源——排查"脚本里偷偷调了没权限的命令"要靠这个字段。

## Configuration

| 配置 | 默认值 | 说明 |
| :-- | :-- | :-- |
| `aclfile` | 空 | 非空时启动从文件加载用户；**IMMUTABLE**，运行期不可改 |
| `requirepass` | 空 | 老式单密码；设置它等价于给 `default` 用户设密码并去掉 `NOPASS` |
| `masterauth` / `masteruser` | 空 | 作为副本连主库时用的凭据 |
| `acl-pubsub-default` | `resetchannels` | 新建用户的 channel 默认策略；可选 `allchannels` |

`aclfile` 是 `IMMUTABLE_CONFIG`（`createStringConfig("aclfile", NULL, IMMUTABLE_CONFIG, ...)`），想换路径只能改配置文件重启；而**内容**可以热加载：

- `ACL LOAD`：重读文件，失败则整份保留旧规则（不做半更新）。
- `ACL SAVE`：把内存里的用户写回文件。
- `ACL LIST` / `ACL USERS` / `ACL GETUSER` / `ACL CAT` / `ACL WHOAMI`：查询面。
- `ACL DRYRUN <user> <cmd> [args...]`：不改状态地预演一次校验，返回 OK 或具体拒绝原因。
- `ACL GENPASS [bits]`：生成随机口令；默认 256 位。
- `ACL LOG [count|RESET]`：读/清 ACL 日志。

没配 `aclfile` 时，`ACL SETUSER` 的改动**只在内存里**，重启即丢；这时通常配合 `CONFIG REWRITE` 把 `user` 行写进 `redis.conf`。

## Narrowing Kills Connections

改规则不只是"下次请求被拒"。当一个用户的权限被**收缩**，且该用户名下有已订阅的 Pub/Sub 连接落在被收回的 channel 上，Redis 会主动断开这些连接，因为订阅关系建立时已通过校验，之后的消息推送不再逐条鉴权：

```c
/* Return 1 if the client holds a subscription created under `owner` that is no
 * longer in `owner`'s upcoming channel list (i.e. it must be disconnected). */
static int ACLShouldKillPubsubClient(client *c, user *owner, list *upcoming) {
    return pubsubDictHasDeniedSubForOwner(c, c->pubsub_patterns, owner, upcoming, 1)
        || pubsubDictHasDeniedSubForOwner(c, c->pubsub_channels, owner, upcoming, 0)
        || pubsubDictHasDeniedSubForOwner(c, c->pubsubshard_channels, owner, upcoming, 0);
}
```

三类订阅（pattern、channel、shard channel）都查，pattern 那一支传 `1` 表示需要按模式匹配语义判断。对应的优化是先求"新用户的 channel 集合是否是旧集合的超集"，是超集就直接返回，不遍历连接——所以日常加权限不会引起断连风暴。

## Interactions

- **复制**：副本连主库用 `masteruser` + `masterauth`，主库侧把它当成一个普通用户校验；给复制账号开 `+@all ~* &*` 是最省事但也最危险的写法，至少应限制为 `+psync +replconf +ping`。
- **Sentinel**：`sentinel auth-user` / `sentinel auth-pass` 是 Sentinel 自己连实例时用的凭据，与被监控实例上的 ACL 用户是两套配置。
- **Cluster**：ACL 不参与 slot 路由，但 `CLUSTER` 相关命令与 `MIGRATE` 需要单独授权；用 `MIGRATE` 做槽迁移时，目标节点的 ACL 必须允许来自源节点的连接与 `RESTORE-ASKING`。
- **模块**：module 可以注册自己的 ACL 分类（`RedisModule_AddACLCategory`）。RedisJSON 就是这样做的——它在模块元信息里声明了 `acl_categories: [ACL::from("json")]`，于是 `+@json` 能一次放行整族 `JSON.*`。所以"命令分类"不等于"内置 19 个分组"，`ACL CAT` 的输出取决于当前加载了哪些模块。

## Common Pitfalls

| 写法 | 问题 |
| :-- | :-- |
| `user app on >pwd allkeys allcommands` | 等于超级用户，ACL 白配；生产至少按 `+@read +@write` 再排除危险命令 |
| `+config` | 连 `CONFIG SET` 一起放行，能改 `dir`/`appendonly`；应用账号不要给 |
| `~*` 配 `+@all` | key 维度失效，只剩"能连上"这一层保护 |
| 只写 `reset` 不写 `on` | 用户被置为 `off`，认证直接失败 |
| `ACL SETUSER` 后不 `ACL SAVE` | 重启丢规则；有 `aclfile` 时尤其容易漏 |

`+config` 这一行还有个加强版理由：`requirepass` 带 `SENSITIVE_CONFIG`，但那个标记只负责把**命令参数**从 `SLOWLOG` / `MONITOR` 里脱敏，`CONFIG GET requirepass` 依旧返回明文口令。拿到 `+config` 的账号可以直接读出实例密码再换个身份连。这条链路的完整拆解见 [security](/docs/CS/DB/Redis/security.md)。

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [server](/docs/CS/DB/Redis/server.md)
- [command](/docs/CS/DB/Redis/command.md)
- [PubSub](/docs/CS/DB/Redis/PubSub.md)
- [Replication](/docs/CS/DB/Redis/Replication.md)
- [sentinel](/docs/CS/DB/Redis/sentinel.md)

## References

1. [Redis ACL](https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/)
2. [redis/src/acl.c](https://github.com/redis/redis/blob/8.12.2/src/acl.c)
