# Redis Configuration System

## Introduction

Redis 的配置不是「一堆散落在 `redisServer` 里的字段」，而是**一张运行时可查、可改、可写回的表**：每个配置项登记成一条 `standardConfig`，带名字、别名、位图 flags、值类型、以及一组函数指针（`init` / `set` / `apply` / `get` / `rewrite`）。`CONFIG GET` / `CONFIG SET` / `CONFIG REWRITE` 与启动时的 `redis.conf` 解析，最终都走到这张表上。

理解这张表能一次性解释很多「奇怪的行为」：

- 为什么 `CONFIG SET dir /tmp` 默认被拒（`PROTECTED_CONFIG`），而 `CONFIG SET maxmemory` 随时可改；
- 为什么 `CONFIG SET a 1 b bogus` 之后 `a` 并没有变成 1（两阶段 + 整批回滚）；
- 为什么配置文件里写了一个不认识的指令，Redis 启动时才炸（未知指令先入队，等 `loadmodule` 后校验，**没人认领就 `exit(1)`**）；
- 为什么模块配置有的叫 `bf.initial_size`、有的叫 `vset-force-single-threaded-execution`（模块声明 `REDISMODULE_CONFIG_UNPREFIXED` 与否）。

![配置系统的三条入口、两阶段与写回路径](img/config-pipeline.svg)

图读法：上半是读路径——三条入口都收敛到 `standardConfig` 的同一组函数指针，`CONFIG SET` 分「改内存值」和「真正生效」两步；下半左是各种 flags 在 set 之前就完成的拦截，下半右是写回文件与模块配置队列两条旁路。

## The Table

表项的结构本身就是这套系统的说明书：`typeInterface` 五个函数指针负责「按类型做同一件事」，`typeData` 是个 union，装不同类型的私有数据。

```c
/* src/config.c */
typedef int (*apply_fn)(const char **err);
typedef struct typeInterface {
    /* Called on server start, to init the server with default value */
    void (*init)(standardConfig *config);
    /* Called on server startup and CONFIG SET, returns 1 on success,
     * 2 meaning no actual change done, 0 on error and can set a verbose err
     * string */
    int (*set)(standardConfig *config, sds *argv, int argc, const char **err);
    /* Optional: called after `set()` to apply the config change. Used only in
     * the context of CONFIG SET. Returns 1 on success, 0 on failure.
     * Optionally set err to a static error string. */
    apply_fn apply;
    /* Called on CONFIG GET, returns sds to be used in reply */
    sds (*get)(standardConfig *config);
    /* Called on CONFIG REWRITE, required to rewrite the config state */
    void (*rewrite)(standardConfig *config, const char *name, struct rewriteConfigState *state);
} typeInterface;

struct standardConfig {
    const char *name; /* The user visible name of this config */
    const char *alias; /* An alias that can also be used for this config */
    unsigned int flags; /* Flags for this specific config */
    configSource source; /* Origin recorded when this config was loaded. */
    typeInterface interface; /* The function pointers that define the type interface */
    typeData data; /* The type specific data exposed used by the interface */
    configType type; /* The type of config this is. */
    void *privdata; /* privdata for this config, for module configs this is a ModuleConfig struct */
};
```

几个值得记住的细节：

- `set` 的**三种返回**（1 成功 / 2 没实际变化 / 0 失败）决定了 apply 是否需要跑。值没变就不会触发「重启监听」这类重活；`VOLATILE_CONFIG` 是例外（文件路径类配置，同名也要重新加载）。
- `source` 字段记录「这个值从哪来」（命令行、主文件、include、默认），8.12 的写回逻辑要靠它决定这一行归谁。
- `privdata` 是给模块配置用的：模块配置项在表里也是一条 `standardConfig`，只是 `flags` 带 `MODULE_CONFIG`、`privdata` 指向 `ModuleConfig`。

具体类型不是手写表项，而是靠一族构造宏展开。布尔项就是「公共字段 + 接口族 + 按类型的数据」：

```c
/* src/config.c */
#define createBoolConfig(name, alias, flags, config_addr, default, is_valid, apply) { \
    embedCommonConfig(name, alias, flags) \
    embedConfigInterface(boolConfigInit, boolConfigSet, boolConfigGet, boolConfigRewrite, apply) \
    .type = BOOL_CONFIG, \
    .data.yesno = { \
        .config = &(config_addr), \
        .default_value = (default), \
        .is_valid_fn = (is_valid), \
    } \
}
```

于是 `static_configs[]` 里全是这种一行一条的声明，`rdbchecksum` / `daemonize` / `protected-mode` 都一样长——**区别只在 flags**：

```c
/* src/config.c, standardConfig static_configs[] */
    createBoolConfig("rdbchecksum", NULL, IMMUTABLE_CONFIG, server.rdb_checksum, 1, NULL, NULL),
    createBoolConfig("daemonize", NULL, IMMUTABLE_CONFIG, server.daemonize, 0, NULL, NULL),
    createBoolConfig("always-show-logo", NULL, IMMUTABLE_CONFIG, server.always_show_logo, 1, NULL, NULL),
    createBoolConfig("protected-mode", NULL, MODIFIABLE_CONFIG, server.protected_mode, 1, NULL, NULL),
```

数值族更多：`createInt/UInt/Long/ULong/LongLong/ULongLong/SizeT/SSizeT/TimeT/OffT`，带 `lower` / `upper` 与 `num_conf_flags`（`MEMORY_CONFIG` 允许 `100mb`、`PERCENT_CONFIG` 允许 `50%`、`OCTAL_CONFIG` 用八进制）。这就是「`maxmemory` 能写 `100mb`、`timeout` 只能写整数」的原因——解析规则挂在类型上，不在命令行上。

## Flags

flags 是位图，语义集中在 `server.h` 一段宏里；**这里是配置系统的行为总闸**：

```c
/* src/server.h */
#define MODIFIABLE_CONFIG 0 /* This is the implied default for a standard
                             * config, which is mutable. */
#define IMMUTABLE_CONFIG (1ULL<<0) /* Can this value only be set at startup? */
#define SENSITIVE_CONFIG (1ULL<<1) /* Does this value contain sensitive information */
#define DEBUG_CONFIG (1ULL<<2) /* Values that are useful for debugging. */
#define MULTI_ARG_CONFIG (1ULL<<3) /* This config receives multiple arguments. */
#define HIDDEN_CONFIG (1ULL<<4) /* This config is hidden in `config get <pattern>` (used for tests/debugging) */
#define PROTECTED_CONFIG (1ULL<<5) /* Becomes immutable if enable-protected-configs is enabled. */
#define DENY_LOADING_CONFIG (1ULL<<6) /* This config is forbidden during loading. */
#define ALIAS_CONFIG (1ULL<<7) /* For configs with multiple names, this flag is set on the alias. */
#define MODULE_CONFIG (1ULL<<8) /* This config is a module config */
#define VOLATILE_CONFIG (1ULL<<9) /* The config is a reference to the config data and not the config data itself (ex.
                                   * a file name containing more configuration like a tls key). In this case we want
                                   * to apply the configuration change even if the new config value is the same as
                                   * the old. */
```

| flag | 作用 | 典型项 |
| :--- | :--- | :--- |
| `IMMUTABLE_CONFIG` | 只能启动时给，`CONFIG SET` 直接拒 | `daemonize`、`rdbchecksum`、`enable-*` 三个开关 |
| `PROTECTED_CONFIG` | 默认拒改，`enable-protected-configs` 放行 | `dir`、`dbfilename` |
| `SENSITIVE_CONFIG` | 值在日志 / slowlog / monitor 中打码 | ACL 口令类 |
| `DENY_LOADING_CONFIG` | 加载 RDB 期间不许改 | `dir` 等 |
| `MULTI_ARG_CONFIG` | 一个字符串参数按空格拆成多参数 | `save`、`client-output-buffer-limit` |
| `HIDDEN_CONFIG` | `CONFIG GET` 通配不列出，只能精确查 | `config-rewrite-source-aware` |
| `VOLATILE_CONFIG` | 值相同也要重新 apply | `tls-key-file` 这类文件引用 |
| `MODULE_CONFIG` | 模块注册的配置项 | `vset-force-single-threaded-execution` |

`PROTECTED_CONFIG` 的语义值得单独澄清，因为源码注释容易读反。真正生效的判定是 `allowProtectedAction()`：

```c
/* src/config.c */
int allowProtectedAction(int config, client *c) {
    return (config == PROTECTED_ACTION_ALLOWED_YES) ||
           (config == PROTECTED_ACTION_ALLOWED_LOCAL && (connIsLocal(c->conn) == 1));
}
```

也就是说 `enable-protected-configs` **取 `yes` 时是「放行」**，`local` 时只放行本机连接，默认 `no` 才是「拒绝」。实测（8.12.2，默认配置）：

```text
127.0.0.1:6394> CONFIG SET dir /tmp
ERR CONFIG SET failed (possibly related to argument 'dir') - can't set protected config
127.0.0.1:6394> CONFIG SET dbfilename x.rdb
ERR CONFIG SET failed (possibly related to argument 'dbfilename') - can't set protected config
```

而用 `--enable-protected-configs yes` 启动后，同样两条命令都返回 `OK`。这两个项之所以要保护，是因为它们决定「落盘到哪个目录的哪个文件」——一旦可改，等于把「写任意文件」的权限交给任何能执行 `CONFIG SET` 的客户端（`CONFIG REWRITE` 的写文件能力也建立在同一前提上）。而 `enable-protected-configs` 自己又是 `IMMUTABLE_CONFIG`，所以运行时改不了这道闸，只能启动时定。

## Startup Loading

配置文件、`--param` 命令行参数、以及 `include` 进来的子文件，都进同一个逐行解析器。每行先按 shell 规则切词（`sdssplitargs`），首词小写化后 `lookupConfig()`；命中就走该类型的 `set`，**与 `CONFIG SET` 走的是同一个函数**。

这也意味着配置文件里能用所有 `CONFIG SET` 的写法：`save "3600 1 300 100"` 会被 `MULTI_ARG_CONFIG` 拆成四条参数，`maxmemory 100mb` 会被 `MEMORY_CONFIG` 解析成字节数、启动与运行时行为一致。

不认识的指令**不当场报错**，而是入队等模块认领：

```c
/* src/config.c, loadServerConfigFromString() */
        } else {
            /* Collect all unknown configurations into `module_configs_queue`.
             * These may include valid module configurations or invalid ones.
             * They will be validated later by loadModuleConfigs() against the
             * configurations declared by the loaded module(s). */
            
            if (argc < 2) {
                err = "Bad directive or wrong number of arguments";
                goto loaderr;
            }
            sds name = sdsdup(argv[0]);
            sds val = sdsdup(argv[1]);
            for (int i = 2; i < argc; i++)
                val = sdscatfmt(val, " %S", argv[i]);
            queueModuleConfig(name, val, source);
        }
```

队列在 `loadmodule` 执行完之后结算：模块声明的每个配置项从队列里取走自己的值，取不到就用默认值；**所有模块加载完还剩东西在队列里，启动直接失败**：

```c
/* src/module.c, moduleLoadAll() 的收尾 */
    if (dictSize(server.module_configs_queue)) {
        serverLog(LL_WARNING, "Unresolved Configuration(s) Detected:");
        ...
        serverLog(LL_WARNING, "Module Configuration detected without loadmodule directive or no ApplyConfig call: aborting");
        exit(1);
    }
```

所以「配置文件里留了一行已经卸载的模块配置」不是警告，是**起不来**。`include` 的嵌套是同一个函数递归（`include` 行直接再调 `loadServerConfig`），只有最外层解析完成后才跑那批「装载后自检」（TLS、cluster bus 保护、io-threads 组合等），因为嵌套层结束时后面的指令还没解析。

## CONFIG SET

`CONFIG SET` 支持一次改多项（`k v` 成对），实现是**严格的两阶段**：先把所有值在内存里改掉（不生效），再统一 apply；任何一步失败就把已经改过的全部还原。

第一阶段（校验 + 改值）里所有的拒绝都在同一个循环中判定：

```c
/* src/config.c, configSetCommand() */
        /* Note: it's important we run over ALL passed configs and check if we need to call `redactClientCommandArgument()`.
         * This is in order to avoid anyone using this command for a log/slowlog/monitor/etc. displaying sensitive info.
         * So even if we encounter an error we still continue running over the remaining arguments. */
        if (config->flags & SENSITIVE_CONFIG) {
            redactClientCommandArgument(c,2+i*2+1);
        }

        /* We continue to make sure we redact all the configs */ 
        if (invalid_args) continue;

        if (config->flags & IMMUTABLE_CONFIG ||
            (config->flags & PROTECTED_CONFIG && !allowProtectedAction(server.enable_protected_configs, c)))
        {
            /* Note: we don't abort the loop since we still want to handle redacting sensitive configs (above) */
            errstr = (config->flags & IMMUTABLE_CONFIG) ? "can't set immutable config" : "can't set protected config";
            err_arg_name = c->argv[2+i*2]->ptr;
            invalid_args = 1;
            continue;
        }

        if (server.loading && config->flags & DENY_LOADING_CONFIG) {
            /* Note: we don't abort the loop since we still want to handle redacting sensitive configs (above) */
            deny_loading_error = 1;
            invalid_args = 1;
            continue;
        }

        /* If this config appears twice then fail */
        for (j = 0; j < i; j++) {
            if (configIsSameConfig(set_configs[j], config)) {
                /* Note: we don't abort the loop since we still want to handle redacting sensitive configs (above) */
                errstr = "duplicate parameter";
                err_arg_name = c->argv[2+i*2]->ptr;
                invalid_args = 1;
                break;
            }
        }
```

注意两个设计意图：**即使已经判定失败，循环也要跑完**，这样才能把所有敏感参数都打上 redact 标记（否则「失败的 CONFIG SET」会通过 slowlog 泄露口令）；**同一个配置出现两次直接拒**（`duplicate parameter`），否则「最后一条赢」会让客户端误判。

第二阶段失败时的回滚路径：

```c
/* src/config.c, configSetCommand() */
    /* Apply all configs that need it */
    for (i = 0; i < config_count; i++) {
        if (!config_changed[i]) continue;

        /* A new value was set, if this config has an apply function try to apply
         * it and restore if apply fails. */
        if (!configNeedsApply(set_configs[i])) continue;

        int res = 0;
        if (set_configs[i]->flags & MODULE_CONFIG)
            res = moduleConfigApply(set_configs[i]->privdata, &errstr);
        else
            res = set_configs[i]->interface.apply(&errstr);
        
        if (!res) {
            restoreBackupConfig(set_configs, old_values, config_count);
            err_arg_name = set_configs[i]->name;
            goto err;
        }
    }
```

`restoreBackupConfig()` 会把旧值写回并**把 apply 再跑一遍**（因为监听器、淘汰策略这些东西已经按新值切换过了），全链路成功后才 `moduleFireServerEvent(REDISMODULE_EVENT_CONFIG, …)` 通知模块。

实测三段，把「全成功或全不变」验证得很清楚：

```text
127.0.0.1:6394> CONFIG SET maxmemory 100mb maxmemory-policy allkeys-lru
OK
127.0.0.1:6394> CONFIG SET maxmemory 1 maxmemory 2
ERR CONFIG SET failed (possibly related to argument 'maxmemory') - duplicate parameter
127.0.0.1:6394> CONFIG SET maxmemory 200mb maxmemory-policy bogus
ERR CONFIG SET failed (possibly related to argument 'maxmemory-policy') - argument(s) must be one of the following: volatile-lru, volatile-lfu, ...
127.0.0.1:6394> CONFIG GET maxmemory
maxmemory
104857600
```

第三条 `maxmemory` 明明在前、且已通过校验，但因为 `maxmemory-policy` 非法，整批回滚，最终仍是 100MB。

错误串只有三种形态，写告警规则时可以按前缀匹配：`Unknown option or number of arguments for CONFIG SET - '<name>'`、`CONFIG SET failed (possibly related to argument '<name>') - <原因>`、`CONFIG SET failed (possibly related to argument '<name>')`。

## CONFIG GET

`CONFIG GET` 支持多个模式、支持 glob；不含 `*` / `?` / `[` 的模式走字典精确查找，含通配则遍历全表匹配。返回用 `addReplyMapLen`，所以**RESP2 下是扁平数组、RESP3 下是真 map**，客户端别写死一种。

```c
/* src/config.c, configGetCommand() */
    dictInitIterator(&di, matches);
    addReplyMapLen(c, dictSize(matches));
    while ((de = dictNext(&di)) != NULL) {
        standardConfig *config = (standardConfig *) dictGetVal(de);
        addReplyBulkCString(c, dictGetKey(de));
        addReplyBulkSds(c, config->interface.get(config));
    }
```

匹配规则里有两条易错的：

- **`HIDDEN_CONFIG` 项只能精确查**，通配扫表时被跳过（`CONFIG GET *` 看不到，`CONFIG GET config-rewrite-source-aware` 看得到）。
- **别名也会被列出**：一项带 `alias` 时表里同时存在主名与别名两条记录，`CONFIG GET hash-max-*` 这类通配会同时命中两种拼法——所以「数一数返回了几项」不能当作「有几个配置项」。

`CONFIG GET save` 在没有任何保存规则时返回空串（而不是空数组），这是因为 `MULTI_ARG_CONFIG` 的 `get` 把多条规则拼成一个空格分隔的字符串：

```text
127.0.0.1:6394> CONFIG GET save
save
127.0.0.1:6394> CONFIG SET save "3600 1 300 100"
OK
127.0.0.1:6394> CONFIG GET save
save
3600 1 300 100
```

## CONFIG REWRITE

`CONFIG REWRITE` 不是「把当前值全量倾倒成新文件」，而是**在旧文件上就地改**：读旧文件进一个「选项 → 行号」的状态机，逐项替换有变化的行，删掉已经失效的孤儿行（比如被覆盖的重复 `save`），最后写临时文件、`fsync`、`rename` 覆盖。

```c
/* src/config.c, rewriteConfigOverwriteFile() */
    if (fsync(fd))
        serverLog(LL_WARNING, "Could not sync tmp config file to disk (%s)", strerror(errno));
    else if (fchmod(fd, 0644 & ~server.umask) == -1)
        serverLog(LL_WARNING, "Could not chmod config file (%s)", strerror(errno));
    else if (rename(tmp_conffile, configfile) == -1)
        serverLog(LL_WARNING, "Could not rename tmp config file (%s)", strerror(errno));
    else if (fsyncFileDir(configfile) == -1)
        serverLog(LL_WARNING, "Could not sync config file dir (%s)", strerror(errno));
```

这个「临时文件 + fsync + rename + fsync 目录」的顺序保证了**任何时刻崩溃，配置文件要么是旧的完整版、要么是新的完整版**，不会出现半截文件。前提是 `server.configfile` 非空——用 `--port` 这种方式起的实例没有配置文件，`CONFIG REWRITE` 直接报 `The server is running without a config file`。

8.12 给写回加了一个**默认关闭的新行为** `config-rewrite-source-aware`（`IMMUTABLE_CONFIG | HIDDEN_CONFIG`，默认 0）。打开后写回逻辑变成「源码感知」：

```c
/* src/config.c, rewriteConfig() */
 * With config-rewrite-source-aware enabled, skip CLI/stdin overrides and
 * unchanged file values, and append changed include values after includes.
 *
 * This source-aware behavior is experimental and is expected to become the
 * only behavior in a future major release. At that point, the
 * config-rewrite-source-aware option will be deprecated and its value ignored,
 * while remaining accepted for configuration compatibility.
```

具体差异是三条：**命令行给的值不写回**（重启时命令行还会再给一次，写进文件反而固化）、**与文件里相同的值不写**、**`include` 里的项追加在 `include` 行之后**（而不是被搬进主文件）。没打开时是旧行为：所有项都按当前值写一遍，于是 `redis.conf` 会越来越长、且 include 的边界被抹平。

模块配置的写回由 `rewriteConfig` 单独走 `rewriteConfigLoadmoduleOption(state)`，`loadmodule` 行本身也会被保留/补齐——这就是「文档里让你把模块配置写在 `loadmodule` 之后」的机制原因：解析顺序决定了队列能否被消费。

## Module Configs

模块在 `RedisModule_OnLoad` 里注册配置项，最终也变成 `standardConfig` 表里的一条，只是 `flags` 带 `MODULE_CONFIG`、`privdata` 指 `ModuleConfig`。命名规则在 `createModuleConfig()` 里：

```c
/* src/module.c, createModuleConfig() */
    /* Determine the configuration name:
     * - If the unprefixed flag is set, the "<MODULE-NAME>." prefix is omitted.
     * - An optional alias can be specified using "<NAME>|<ALIAS>".
     * 
     * Examples:
     *   - Unprefixed: "bf.initial_size" or "bf-initial-size|bf.initial_size".
     *   - Prefixed:   "initial_size" becomes "<MODULE-NAME>.initial_size".
     */    
    if (flags & REDISMODULE_CONFIG_UNPREFIXED) {
        const char *delim = strchr(name, '|');
        cname = sdsnew(name);
        if (delim) { /* Handle "<NAME>|<ALIAS>" format */
            sdssubstr(cname, 0, delim - name);
            alias = sdsnew(delim + 1);
        }
    } else {
        /* Add the module name prefix */
        cname = sdscatfmt(sdsempty(), "%s.%s", module->name, name);
    }
```

于是同一套 API 会出现两种画风：默认带模块名前缀（`<module>.<name>`，如 `bf.initial_size`），加 `REDISMODULE_CONFIG_UNPREFIXED` 才是裸名——[VectorSet](/docs/CS/DB/Redis/struct/VectorSet.md) 用的就是后者，所以它的唯一配置项叫 `vset-force-single-threaded-execution`，而 `CONFIG SET` 时不再需要前缀：

```text
127.0.0.1:6394> CONFIG GET *vset*
vset-force-single-threaded-execution
no
127.0.0.1:6394> CONFIG SET vset-force-single-threaded-execution yes
OK
```

模块配置的 `CONFIG SET` 与内建项走同一条两阶段流水线，区别只在 apply 阶段调 `moduleConfigApply(privdata)` 而不是 `interface.apply`；成功后同样触发 `REDISMODULE_EVENT_CONFIG`。`CONFIG GET` 也不区分内建与模块——它们都在同一张字典里。

## Operations

几个「改配置改出来的事故」，都可以从上面的机制推出来：

| 现象 | 机制原因 | 处置 |
| :--- | :--- | :--- |
| `CONFIG SET dir /tmp` 被拒 | `PROTECTED_CONFIG`，默认 `no` | 启动参数 `--enable-protected-configs local`，别用 `yes` |
| 多参数 `CONFIG SET` 部分没生效 | 任一参数非法，整批回滚 | 分开逐条 set，看第一条报错 |
| 配置里写了模块参数，启动失败 | 未知指令入队，无人认领 → `exit(1)` | 补 `loadmodule`，或删掉那行 |
| `CONFIG REWRITE` 后文件变长且注释错位 | 旧行为把所有项都写一遍 | 启动加 `--config-rewrite-source-aware yes`（8.12 实验特性） |
| `CONFIG SET` 成功但重启后丢失 | 只在内存里改了，没写回文件 | 跟一条 `CONFIG REWRITE`，且确认有 configfile |
| 改了 `maxmemory` 没触发淘汰 | 值改了但 apply 没跑（`set` 返回 2 表示无变化除外） | 用 `CONFIG GET` 确认最终值，再看 `INFO memory` |

一条实践建议：**把「谁能执行 CONFIG」当成和「谁能执行 DEBUG」同级的高危权限**。`dir` + `CONFIG REWRITE` 的组合可以写任意路径（受进程权限约束），`appendonly` 的开关会改变落盘行为，`maxmemory` + 策略能直接触发大批量淘汰。ACL 里应显式拒绝 `+config`，只给运维通道。

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [server](/docs/CS/DB/Redis/server.md)
- [start](/docs/CS/DB/Redis/start.md)
- [acl](/docs/CS/DB/Redis/acl.md)
- [VectorSet](/docs/CS/DB/Redis/struct/VectorSet.md)
- [monitoring](/docs/CS/DB/Redis/monitoring.md)

## References

- [Redis configuration](https://redis.io/docs/latest/operate/oss_and_stack/management/config/)
- [redis/redis 8.12.2 src/config.c](https://github.com/redis/redis/blob/8.12.2/src/config.c)
