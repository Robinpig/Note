## Introduction

> 版本基线：Redis 8.12.2。以下片段均取自该 tag 的 `src/module.c`。

Redis 从 4.0 起提供扩展模块（Module）：模块编译成动态链接库（`.so`），在运行时加载进 Redis 进程，通过 `RedisModule_*` API 注册新命令、数据类型、配置与事件监听。8.0 起 Redis 把 Query Engine、JSON、Time Series、Bloom 等能力以内建模块形态随主仓库一起发布（见枢纽 [Version Baseline](/docs/CS/DB/Redis/Redis.md) 的 8.0 条目），但动态加载机制本身仍是 Redis 的核心扩展点——[RediSearch](/docs/CS/DB/Redis/RediSearch.md)、[VectorSet](/docs/CS/DB/Redis/struct/VectorSet.md) 都是这条路上的产物。

模块要解决的是一组 Lua 脚本解决不了的问题：**新数据类型**（能持久化、能被 `OBJECT ENCODING` 认出来）、**跨命令的索引**、**在别的线程里做重活**。代价是模块代码与 Redis 进程同生共死——它能拖慢主线程、能写坏内存、能让 RDB 变成只有它自己读得懂的文件。

![模块的生命周期：加载、注册、运行期约束与卸载闸门](img/module-lifecycle.svg)

## Framework Initialization

入口 `main()` 初始化运行时与配置后，先调 `moduleInitModulesSystem()` 搭起模块框架，再调 `moduleLoadFromQueue()` 加载配置里 `loadmodule` 指令排队的模块。

```c
void moduleInitModulesSystem(void) {
    moduleUnblockedClients = listCreate();
    server.loadmodule_queue = listCreate();
    server.module_configs_queue = dictCreate(&sdsKeyValueHashDictType);
    server.module_gil_acquring = 0;
    modules = dictCreate(&modulesDictType);
    moduleAuthCallbacks = listCreate();

    /* Set up the keyspace notification subscriber list and static client */
    moduleKeyspaceSubscribers = listCreate();

    modulePostExecUnitJobs = listCreate();

    /* Set up filter list */
    moduleCommandFilters = listCreate();

    moduleRegisterCoreAPI();
```

要点：

- `modules` 是全局模块表（模块名 → `RedisModule`），`loadmodule_queue` 暂存待加载项。
- `moduleRegisterCoreAPI()` 把所有 `RedisModule_*` API 填进函数表供模块调用。
- 一条非阻塞 pipe（`server.module_pipe`）让模块线程能唤醒主线程。
- `moduleGIL` 是线程安全上下文的全局锁，初始化时**先锁住**，只在确认安全的时机放开。
- `moduleCommandFilters` 与 `moduleKeyspaceSubscribers` 各自维护"模块插进命令路径"的两条旁路。

## Loading from Queue

配置解析阶段遇到的 `loadmodule` 指令**不会当场加载**，而是先塞进 `server.loadmodule_queue`——此时 server 尚未完全初始化。等初始化完成后 `moduleLoadFromQueue()` 遍历队列，逐项调用 `moduleLoad()`。它是 fail-fast 的：任一模块加载失败就 abort 整个 server，而不是带病启动——客户端可能依赖模块提供的命令，AOF 加载可能需要模块存在，从节点也必须理解主节点发来的模块命令。

## The OnLoad Contract

函数签名为 `int moduleLoad(const char *path, void **module_argv, int module_argc, int is_loadex)`，核心是按路径打开 `.so` 并查找约定符号：

```c
    handle = dlopen(path,RTLD_NOW|RTLD_LOCAL);
    if (handle == NULL) {
        serverLog(LL_WARNING, "Module %s failed to load: %s", path, dlerror());
        return C_ERR;
    }
    onload = (int (*)(void *, void **, int))(unsigned long) dlsym(handle,"RedisModule_OnLoad");
    if (onload == NULL) {
        dlclose(handle);
        serverLog(LL_WARNING,
            "Module %s does not export RedisModule_OnLoad() "
            "symbol. Module not loaded.",path);
        return C_ERR;
    }

    return moduleOnLoad(onload, path, handle, module_argv, module_argc, is_loadex);
```

约定很直接：每个模块**必须导出名为 `RedisModule_OnLoad` 的符号**，签名为 `int RedisModule_OnLoad(RedisModuleCtx *ctx, RedisModuleString **argv, int argc)`；`dlsym` 按这个字符串查找，找不到即报 `does not export RedisModule_OnLoad()` 并拒绝加载。库以 `RTLD_NOW|RTLD_LOCAL` 打开：`RTLD_NOW` 让符号缺失当场暴露，`RTLD_LOCAL` 避免模块间符号互相污染。

## Registration

`moduleOnLoad()` 造一个临时 `RedisModuleCtx` 回调 `OnLoad`，再根据返回值决定登记还是回滚：

```c
int moduleOnLoad(int (*onload)(void *, void **, int), const char *path, void *handle, void **module_argv, int module_argc, int is_loadex) {
    RedisModuleCtx ctx;
    moduleCreateContext(&ctx, NULL, REDISMODULE_CTX_TEMP_CLIENT); /* We pass NULL since we don't have a module yet. */
    if (onload((void*)&ctx,module_argv,module_argc) == REDISMODULE_ERR) {
        serverLog(LL_WARNING,
            "Module %s initialization failed. Module not loaded", path ? path : "(null)");
        if (ctx.module) {
            moduleUnregisterCleanup(ctx.module);
            moduleRemoveCateogires(ctx.module);
            moduleFreeModuleStructure(ctx.module);
        }
        moduleFreeContext(&ctx);
        if (handle) dlclose(handle);
        return C_ERR;
    }

    /* Redis module loaded! Register it. */
    dictAdd(modules,ctx.module->name,ctx.module);
```

`OnLoad` 里通过 `RM_CreateCommand`、`RM_CreateDataType` 等注册的东西都挂在 `ctx.module` 上；`dictAdd(modules, ...)` 一旦把模块写进全局表，这些命令与类型就一并生效。返回 `REDISMODULE_ERR` 则清理 cleanup 回调、ACL 分类、模块结构，`dlclose` 并拒绝加载。成功路径最后触发 `REDISMODULE_EVENT_MODULE_CHANGE` 的 `MODULE_LOADED` 子事件，让已加载的模块知道有新同伴。

## Command Registration

模块命令与原生命令共用一张命令表（细节见 [command.md](/docs/CS/DB/Redis/command.md)），注册入口有三个：

| API | 用途 |
|---|---|
| `RM_CreateCommand(name, fn, flags, firstkey, lastkey, step)` | 主命令，老式三参数声明 key 范围 |
| `RM_CreateSubcommand(parent, name, fn, flags, firstkey, lastkey, step)` | 给已有容器命令挂子命令 |
| `RM_SetCommandInfo(cmd, info)` | 用 `RedisModuleCommandInfo` 完整声明 `key_specs`、`acl_categories`、`since`、`args` |

`CreateCommand` 的 `firstkey/lastkey/step` 会被翻译成**一条** `KSPEC_BS_INDEX + KSPEC_FK_RANGE` 的 spec，flag 固定 `CMD_KEY_FULL_ACCESS`；想表达多段 key、关键字型 key、或 `NOT_KEY` 语义，只能走 `SetCommandInfo`。

`flags` 字符串支持 `write`、`readonly`、`deny-oom`、`admin`、`pubsub`、`no-script`、`blocking`、`getkeys-api`、`no-cluster`、`allow-busy` 等，与 `CMD_*` 位一一对应。其中 `getkeys-api` 要求模块自己提供取 key 的回调——一旦声明，集群路由与 ACL 都会走你的代码，写错就是把安全边界写错。

## Data Types

新数据类型是模块最有价值的部分，也是唯一会**永久改变磁盘格式**的部分。注册入口：

```c
moduleType *RM_CreateDataType(RedisModuleCtx *ctx, const char *name, int encver, void *typemethods_ptr) {
    if (!ctx->module->onload)
        return NULL;
    uint64_t id = moduleTypeEncodeId(name,encver);
    if (id == 0) return NULL;
```

类型 ID 的编码规则很硬（`moduleTypeEncodeId()`）：名字**必须恰好 9 个字符**、每个字符来自 64 符号字符集，`encver` 取值 0..1023，拼成 64 位整数（9×6 + 10 位）写进 RDB。这就是模块类型名总是 9 字符短名的原因——不是风格，是编码位宽决定的。

`RedisModuleTypeMethods` 的字段（`src/redismodule.h`，当前 `REDISMODULE_TYPE_METHOD_VERSION 5`）：

| 回调 | 何时被调用 | 不实现的后果 |
|---|---|---|
| `rdb_save` / `rdb_load` | RDB 存/取该类型的 key | 该类型无法落盘，`SAVE` 时报错 |
| `aof_rewrite` | AOF 重写时把 key 写成命令 | AOF 重写失败或跳过该 key |
| `mem_usage` | `MEMORY USAGE`、`maxmemory` 统计 | 该 key 内存算作 0，淘汰判断失真 |
| `free` | 删除 key | 内存泄漏 |
| `digest` | `DEBUG DIGEST`、主从校验 | 一致性校验失效 |
| `aux_save` / `aux_load` | 需要存"全局辅助数据"（非 key） | 只能存 key 级数据 |
| `free_effort` | 判断 lazy free 是否值得（返回释放代价） | 大对象删除会阻塞主线程 |
| `unlink` | `UNLINK` 时把对象从主结构摘除 | 退化为同步删除 |
| `copy` | `COPY` 命令、`RESTORE` 内部复制 | `COPY` 该类型报错 |
| `defrag` | 主动碎片整理 | 该类型不参与 defrag |

带 `2` 后缀的 `mem_usage2` / `free_effort2` / `unlink2` / `copy2` / `aux_save2` 是新版签名（多传 key 与 flags），老回调仍可用，新模块应直接实现 2 版。

**最小可用集**是 `rdb_save` + `rdb_load` + `free` + `mem_usage`。缺 `free` 必泄漏；缺 `mem_usage` 会让 `maxmemory` 对你的类型视而不见——后者是线上"内存莫名超限"最常见的来源。

## Contexts and Threads

`RedisModuleCtx` 有三种形态，API 是否可用取决于它：

| 形态 | 来源 | 限制 |
|---|---|---|
| `REDISMODULE_CTX_TEMP_CLIENT` | `OnLoad` 期间 | 只有注册类 API 可用 |
| 普通命令上下文 | 命令回调 | 全量 API，跑在主线程 |
| `REDISMODULE_CTX_THREAD_SAFE` | `RM_GetThreadSafeContext()` | 必须显式加锁才能碰数据 |

线程安全上下文的锁就是全局 GIL：

```c
void RM_ThreadSafeContextLock(RedisModuleCtx *ctx) {
    serverAssert(!ctx || !(ctx->flags & REDISMODULE_CTX_REPLY_BUFFER));
    moduleAcquireGIL();
    moduleGILAfterLock();
}
```

`moduleAcquireGIL()` 拿 `moduleGIL`，`moduleGILAfterLock()` 负责在必要时让主线程把控制权交出来；解锁走 `moduleReleaseGIL()`（`threadHoldsGIL = 0` 后 `pthread_mutex_unlock`）。

实践规则：

- **在主线程里不要用线程安全上下文**，也不要在没加锁时调任何数据 API。
- 模块线程要做"算得久"的事就先算、算完加锁再写；长时间持锁等于把 Redis 变回单线程，后果与脚本跑飞一样。
- 模块线程想唤醒主线程用那条 `module_pipe`（`RM_SignalModifiedKey`、`RM_UnblockClient` 等都走它），不要自己 sleep 轮询。

`RM_GetContextFlags(ctx)` 是判断"我现在处在什么环境"的唯一正确方式，关键位：

| flag | 含义 |
|---|---|
| `REDISMODULE_CTX_FLAGS_MASTER` / `SLAVE` | 主/从角色 |
| `REDISMODULE_CTX_FLAGS_READONLY` | 当前是否只读 |
| `REDISMODULE_CTX_FLAGS_CLUSTER` | 集群模式 |
| `REDISMODULE_CTX_FLAGS_LUA` / `MULTI` | 在脚本/事务里执行 |
| `REDISMODULE_CTX_FLAGS_OOM` / `OOM_WARNING` | 内存状态 |
| `REDISMODULE_CTX_FLAGS_LOADING` / `ASYNC_LOADING` | 启动加载期 |
| `REDISMODULE_CTX_FLAGS_RESP3` | 客户端是 RESP3 |
| `REDISMODULE_CTX_FLAGS_DENY_BLOCKING` | 当前上下文禁止阻塞 |

## Blocking Clients

模块可以把客户端挂起，等自己的异步结果回来再回复——这是阻塞命令的实现方式，也是模块做远程调用的基础：

```c
RedisModuleBlockedClient *RM_BlockClient(RedisModuleCtx *ctx, RedisModuleCmdFunc reply_callback,
                                         RedisModuleCmdFunc timeout_callback, void (*free_privdata)(RedisModuleCtx*,void*),
                                         long long timeout_ms) {
    return moduleBlockClient(ctx,reply_callback,NULL,timeout_callback,free_privdata,timeout_ms, NULL,0,NULL,0);
}
```

三个变体各有用途：

| API | 什么时候解阻塞 |
|---|---|
| `RM_BlockClient` | 模块自己调 `RM_UnblockClient()` |
| `RM_BlockClientOnKeys` | 被监听的 key 被写/删时自动解阻塞 |
| `RM_BlockClientOnAuth` | 模块认证回调里挂起，等异步认证结果 |

约束与坑：

- 阻塞期间客户端**不占主线程**，但会占一个连接，并计入 `INFO clients` 的 `blocked_clients`。
- 回复只能在 `reply_callback` 里写；`BlockClient` 之后继续 `RM_ReplyWith*` 是错的。
- 超时会调 `timeout_callback`，此时同样必须回复（通常是空回复），否则客户端挂死。
- `privdata` 必须配 `free_privdata`，否则阻塞结束即泄漏。

## Events and Filters

模块可以插进两类旁路：

**键空间事件**：`RM_SubscribeToKeyspaceEvents(ctx, types, callback)`，`types` 是 `NOTIFY_*` 位图（`NOTIFY_GENERIC`、`NOTIFY_STRING`、`NOTIFY_EXPIRED`…），回调拿到 `(ctx, type, event, key)`。8.x 另有 `SubscribeToKeyspaceEventsWithSubkeys` 能收子键级事件。频道格式与语义见 [KeyspaceNotify](/docs/CS/DB/Redis/KeyspaceNotify.md)。

**服务端事件**：`RM_SubscribeToServerEvent(ctx, event, callback)`，事件枚举覆盖：

| 事件 | 触发点 |
|---|---|
| `REDISMODULE_EVENT_REPLICATION_ROLE_CHANGED` | 主从角色切换 |
| `REDISMODULE_EVENT_PERSISTENCE` | RDB/AOF 开始、成功、失败 |
| `REDISMODULE_EVENT_FLUSHDB` | `FLUSHDB` / `FLUSHALL` |
| `REDISMODULE_EVENT_LOADING` / `LOADING_PROGRESS` | 启动加载进度 |
| `REDISMODULE_EVENT_CLIENT_CHANGE` | 连接建立/关闭/改名 |
| `REDISMODULE_EVENT_SHUTDOWN` | 关闭前 |
| `REDISMODULE_EVENT_MODULE_CHANGE` | 其它模块加载/卸载 |
| `REDISMODULE_EVENT_CRON_LOOP` | `serverCron` 每轮 |
| `REDISMODULE_EVENT_CONFIG` | 配置变更 |
| `REDISMODULE_EVENT_KEY` | key 级事件 |

**命令过滤器**：`RM_RegisterCommandFilter(ctx, filter, flags)` 能在命令执行前检查甚至改写命令。典型用途是审计与限流，但也意味着模块一旦出问题会波及**所有命令**——只在确实需要全局拦截时才用。

## Cluster

模块在集群里能拿到三类能力：

| API 组 | 作用 |
|---|---|
| `RM_SendClusterMessage` / `RM_RegisterClusterMessageReceiver` | 节点间发自定义消息（模块自己的 gossip） |
| `RM_GetClusterNodeInfo` / `RM_ClusterCanonicalKeyNameInSlot` | 查节点信息、按 slot 归一化 key 名 |
| `RM_ClusterCanAccessKeysInSlot` / `RM_ClusterPropagateForSlotMigration` | 判断本节点是否持有该 slot、迁移期转发命令 |

模块命令的**路由仍然靠 key_specs**：声明了 key 就走 slot 校验与 `MOVED`，没声明就只能在单节点成立。后两个 API 是给"数据搬迁期间也要正确服务"的模块准备的，普通模块不该碰。

## Configuration

模块可以注册自己的配置项（`RM_RegisterBoolConfig` / `RM_RegisterNumericConfig` / `RM_RegisterStringConfig` / `RM_RegisterEnumConfig`），它们与原生命令一样进 `standardConfig` 表、受 `CONFIG SET/GET/REWRITE` 管辖。前缀与 `REDISMODULE_CONFIG_UNPREFIXED` 的规则见 [config.md](/docs/CS/DB/Redis/config.md)。

一个必须知道的行为：**模块配置在 `OnLoad` 里注册，但配置值在模块加载完成之后才下发**。模块不能在 `OnLoad` 里读自己的配置值，要用 `RM_LoadConfigs` 回调接收。启动时若配置文件里出现无人认领的模块配置项，服务端会 `exit(1)`——打错模块名前缀的代价是起不来，不是警告。

## Memory

模块分配内存必须用模块自己的分配器（`RM_Alloc` / `RM_Calloc` / `RM_Realloc` / `RM_Strdup`），理由不只是风格：

- `mem_usage` 统计的是"模块分配器分配出去的字节"，用 `malloc` 拿的内存不进 `maxmemory` 账本，于是淘汰判断失真、`MEMORY USAGE` 偏小。
- `RM_CreateStringFromLongLong` 之类返回的 `RedisModuleString` 必须用 `RM_FreeString` 释放，混用 `free()` 会破坏引用计数。
- 模块对象若挂在 key 上（`RM_ModuleTypeSetValue`），释放责任转移到类型的 `free` 回调——两套生命周期不要交叉。

## Unload

`MODULE UNLOAD <name>` 的拒绝条件都在 `moduleUnload()` 里，每一条都对应一种"现在卸载会出事"：

| 条件 | 报错 |
|---|---|
| 模块不存在 | `no such module with that name` |
| 编译进主程序的内建模块 | `the module can't be unloaded` |
| 还导出着数据类型 | `the module exports one or more module-side data types, can't unload` |
| 被别的模块依赖 | `the module exports APIs used by other modules` |
| 还有阻塞中的客户端 | `the module has blocked clients` |
| 还有未触发的定时器 | `the module holds timer that is not fired` |

第三条实际影响最大：一旦模块注册了数据类型，**它就不能被卸载**——因为内存里和 RDB 里都可能有只有它读得懂的对象。想在线上换模块版本，只能重启进程。

## When to Use a Module

| 需求 | 模块 | Lua / FUNCTION |
|---|---|---|
| 新数据类型（自有编码、参与持久化） | 必须 | 做不到 |
| 新命令但只是组合已有命令 | 过重 | 合适 |
| 需要跨线程 / 远程 IO | 支持（线程安全上下文 + 阻塞客户端） | 做不到 |
| 需要索引、二级结构 | 支持 | 做不到 |
| 部署成本 | 要编译、分发 `.so`、升级要重启 | 随 Redis 走 |
| 出错影响面 | 可拖死主线程、可写坏内存、可破坏 RDB 兼容 | 脚本级，只影响本次调用 |

一句话：模块是"扩展 Redis 本身"，脚本是"在 Redis 里算一次"。前者要按给内核打补丁的标准对待。

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [command（模块命令如何进命令表与 key specs）](/docs/CS/DB/Redis/command.md)
- [config（模块配置的前缀与下发时机）](/docs/CS/DB/Redis/config.md)
- [KeyspaceNotify（模块订阅的键空间事件）](/docs/CS/DB/Redis/KeyspaceNotify.md)
- [Lua（脚本这条路能做什么、不能做什么）](/docs/CS/DB/Redis/Lua.md)
- [RediSearch（以模块形态存在的搜索引擎）](/docs/CS/DB/Redis/RediSearch.md)
- [struct/VectorSet（模块实现的向量类型）](/docs/CS/DB/Redis/struct/VectorSet.md)

## References

1. [Redis Modules API](https://redis.io/docs/latest/develop/reference/modules/)
2. [RedisModule API Reference](https://redis.io/docs/latest/develop/reference/modules/modules-api-ref/)
3. [Module data types](https://redis.io/docs/latest/develop/reference/modules/modules-native-types/)
