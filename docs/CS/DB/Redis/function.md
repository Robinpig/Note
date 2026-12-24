## Introduction

> [!IMPORTANT]
> 版本基线 **Redis 8.12.2**（`functions.c` / `function_lua.c` / `script.c`）。本页讲**服务端函数**（7.0 起）：库的元数据格式、`FUNCTION` 子命令、`FCALL` 的执行约束，以及它与 `EVAL` 的关系。
> `EVAL` / `EVAL_RO` 的脚本执行细节见 [Lua.md](/docs/CS/DB/Redis/Lua.md)；命令定义与 `key_specs` 见 [command.md](/docs/CS/DB/Redis/command.md)。

`EVAL` 的问题不是语言，而是**部署形态**：脚本内容随每次调用传上来，客户端知道、服务端不记得，于是"版本管理、权限边界、可观测性"全落在应用侧。`FUNCTION` 把脚本变成**一等公民**：

| 维度 | `EVAL` | `FUNCTION` + `FCALL` |
| :-- | :-- | :-- |
| 存放 | 每次请求内联 | 加载进服务端，按库名索引 |
| 生命周期 | 调用即执行，可被 `SCRIPT FLUSH` 清缓存 | 持久化到 RDB / AOF，重启还在 |
| 复用 | 靠 `EVALSHA` + 客户端缓存脚本 | 按函数名调用，与客户端无关 |
| 版本 | 脚本摘要（SHA1） | 库名 + 函数名，可 `REPLACE` |
| 复制 | 复制效果（effects replication） | 同样按效果复制 |

一句话：**`EVAL` 是"发一段代码给我跑"，`FUNCTION` 是"装一个库，以后按名字调"**。

## Library Shape

一个"库"就是一段带 shebang 的 Lua 代码：

```
#!lua name=mylib
redis.register_function('myfunc', function(keys, args) return 1 end)
```

解析在 `functions.c`，只认 `#!` 开头、只认 `name=`：

```c
int functionExtractLibMetaData(sds payload, functionsLibMetaData *md, sds *err) {
    sds name = NULL;
    sds engine = NULL;
    if (strncmp(payload, "#!", 2) != 0) {
        *err = sdsnew("Missing library metadata");
        return C_ERR;
    }
    char *shebang_end = strchr(payload, '\n');
    if (shebang_end == NULL) {
        *err = sdsnew("Invalid library metadata");
        return C_ERR;
    }
```

现代码里有一段防御，值得单独看：

```c
    /* sdssplitargs decodes escapes in quoted arguments. Reject CR/LF before
     * metadata, including the engine name, can be included in an error reply. */
    for (int i = 0; i < numparts; i++) {
        if (memchr(parts[i], '\r', sdslen(parts[i])) ||
            memchr(parts[i], '\n', sdslen(parts[i]))) {
            *err = sdsnew("Invalid symbols in library metadata");
            goto error;
        }
    }
```

原因是 `sdssplitargs()` 会解转义，`name="a\r\nb"` 能塞进换行；而 engine 名会原样出现在错误回复里，不拦就能在协议回复里注入 CRLF。这类"看起来只是解析"的地方，实际是注入面。

库名还有字符集约束，报错文案把规则写全了：

```c
    if (functionsVerifyName(name) != C_OK) {
        *err = sdsnew("Library names can only contain letters, numbers, or underscores(_) and must be at least one character long");
        return C_ERR;
    }
```

加载后的库上下文只有四个字典：

```c
struct functionsLibCtx {
    dict *libraries;     /* Library name -> Library object */
    dict *functions;     /* Function name -> Function object that can be used to run the function */
    size_t cache_memory; /* Overhead memory (structs, dictionaries, ..) used by all the functions */
    dict *engines_stats; /* Per engine statistics */
};
```

`libraries` 与 `functions` 是**两级索引**：库名用于 `FUNCTION DELETE`/`LIST`，函数名用于 `FCALL`。函数名全局唯一（跨库不能重名），否则 `FCALL` 无法只靠名字定位。

## Registration and Flags

注册靠 Lua 侧调 `redis.register_function`，两种写法等价：

```lua
-- 位置参数
redis.register_function('add', function(keys, args) return 1 end)

-- 命名参数（推荐，可带 flags）
redis.register_function{
    function_name = 'add',
    callback = function(keys, args) return 1 end,
    flags = { 'no-writes' },
    description = 'demo'
}
```

flag 集合定义在 `script.c` 的一张表里，`EVAL` 与 `FUNCTION` 共用：

```c
scriptFlag scripts_flags_def[] = {
    {.flag = SCRIPT_FLAG_NO_WRITES, .str = "no-writes"},
    {.flag = SCRIPT_FLAG_ALLOW_OOM, .str = "allow-oom"},
    {.flag = SCRIPT_FLAG_ALLOW_STALE, .str = "allow-stale"},
    {.flag = SCRIPT_FLAG_NO_CLUSTER, .str = "no-cluster"},
    {.flag = SCRIPT_FLAG_ALLOW_CROSS_SLOT, .str = "allow-cross-slot-keys"},
    {.flag = 0, .str = NULL}, /* flags array end */
};
```

| flag | 作用 | 不写会怎样 |
| :-- | :-- | :-- |
| `no-writes` | 声明只读，可在副本、OOM 时执行 | 只读实例上拒绝执行，报 `Writable scripts are blocked` |
| `allow-oom` | 内存超限也允许跑 | OOM 状态下报错（`no-writes` 隐含它） |
| `allow-stale` | 允许在"数据可能过期"的副本上跑 | 副本与主库断开时拒绝 |
| `no-cluster` | 禁止在 cluster 模式执行 | cluster 下照跑 |
| `allow-cross-slot-keys` | 允许访问跨槽的 key | cluster 下报 CROSSSLOT |

`no-writes` 不只是"声明"，它同时放宽了执行条件。`script.c` 里先查"能不能写"，再查 OOM：

```c
            /* Deny writes if we're unable to persist. */
            int deny_write_type = writeCommandsDeniedByDiskError();
            if (deny_write_type != DISK_ERROR_TYPE_NONE && !obey_client) {
                if (deny_write_type == DISK_ERROR_TYPE_RDB)
                    addReplyError(caller, "-MISCONF Redis is configured to save RDB snapshots, "
                                     "but it's currently unable to persist to disk. "
                                     "Writable scripts are blocked. Use 'no-writes' flag for read only scripts.");
```

```c
        /* Check OOM state. the no-writes flag imply allow-oom. we tested it
         * after the no-write error, so no need to mention it in the error reply. */
        if (!client_allow_oom && server.pre_command_oom_state && server.maxmemory &&
            !(script_flags & (SCRIPT_FLAG_ALLOW_OOM|SCRIPT_FLAG_NO_WRITES)))
        {
            addReplyError(caller, "-OOM allow-oom flag is not set on the script, "
                                  "can not run it when used memory > 'maxmemory'");
            return C_ERR;
        }
```

注释那句 `the no-writes flag imply allow-oom` 是关键：只读函数天然不增内存，所以不必再要 `allow-oom`。这也是 `FCALL_RO` 存在的前提——只有标了 `no-writes` 的函数才能被 `FCALL_RO` 调用，否则报 `Can not execute a script with write flag using *_ro command.`。

## Command Surface

| 命令 | 作用 | 关键点 |
| :-- | :-- | :-- |
| `FUNCTION LOAD [REPLACE] <code>` | 加载库 | 已存在同名库且没 `REPLACE` 会报错；加载有 **500 ms** 时间上限 |
| `FUNCTION LIST [LIBRARYNAME pat] [WITHCODE]` | 列出库与函数 | `WITHCODE` 会带上源码，输出很大 |
| `FUNCTION DELETE <lib>` | 删库 | 库下的函数一并消失 |
| `FUNCTION FLUSH [ASYNC\|SYNC]` | 清空所有库 | 默认 `SYNC` |
| `FUNCTION DUMP` / `FUNCTION RESTORE <payload> [FLUSH\|APPEND\|REPLACE]` | 导出/导入 | 默认策略 `APPEND` |
| `FUNCTION STATS` | 运行中函数的统计 | 含引擎、库数、函数数、当前执行中的调用 |
| `FUNCTION KILL` | 终止正在跑的函数 | 只能杀"还没写过数据"的调用 |
| `FCALL <func> <numkeys> [key ...] [arg ...]` | 调用 | `numkeys` 必填，key 必须显式声明 |

`FCALL` 的 `numkeys` 不是装饰：cluster 靠它判断 key 是否同槽，ACL 靠它区分 key 与普通参数。写成 `FCALL f 0 key1` 时 `key1` 会被当成**参数**，集群路由拿不到 key，跨槽检查也就失效了。

加载超时是硬编码的：

```c
#define LOAD_TIMEOUT_MS 500
```

500 ms 内跑不完的库加载会被中断。这解释了"为什么不能在库的顶层代码里做重活"——初始化应该只注册函数，计算放到函数体里。

`FUNCTION RESTORE` 的三种策略对应"导入时怎么与现有库合并"：

```c
typedef enum {
    restorePolicy_Flush, restorePolicy_Append, restorePolicy_Replace
} restorePolicy;
```

| 策略 | 行为 | 适用 |
| :-- | :-- | :-- |
| `APPEND`（默认） | 只加新库，遇到同名冲突报错 | 增量下发 |
| `REPLACE` | 同名库覆盖 | 升级 |
| `FLUSH` | 先清空再导入 | 环境对齐、灾难恢复 |

## Persistence and Replication

函数库不是"缓存"，它随数据一起落盘：

- RDB 用 `RDB_OPCODE_FUNCTION2` 存库内容（`FUNCTION DUMP` 用的是同一份序列化格式）。
- AOF 重写时同样写入，因此 `appendonly yes` 的实例重启后库仍在。
- 复制按**效果复制**：主库执行 `FCALL` 后向下游发的是它实际产生的写命令，而不是 `FCALL` 本身；但库本身的加载会作为独立命令传播，保证副本也有同名函数可调。

这意味着一个容易忽略的运维事实：**`FUNCTION FLUSH` 是一次写操作**，会被复制、会进 AOF。误删库不是"重启就好"，得重新 `FUNCTION LOAD`。

## Versus EVAL

| 场景 | 建议 |
| :-- | :-- |
| 一次性调试、临时计算 | `EVAL`，不必落库 |
| 业务里稳定复用的小逻辑 | `FUNCTION`，版本随发布走 |
| 需要只读执行（副本/只读连接） | `FUNCTION` + `no-writes` + `FCALL_RO` |
| 需要审计"谁改了什么逻辑" | `FUNCTION LIST WITHCODE` + 库名规范（`app_<domain>`） |
| 逻辑很长、要多次往返 | 两者都不适合，考虑 module 或改数据模型 |

最后一条常被忽略：Lua 在 Redis 里是**单线程阻塞执行**的，函数里跑 200 ms 的循环，整个实例就停 200 ms。`FUNCTION` 只解决"分发与版本"，不解决"算力"。

![函数库：加载、索引与调用](img/function-library.svg)

图读法：左边 `FUNCTION LOAD` 走 shebang 解析与库名校验，落进 `libraries` / `functions` 两级字典，并随 RDB/AOF 持久化；右边 `FCALL` 先按函数名取 Function 对象，再按 `numkeys` 切 key/arg，最后过 `script.c` 的 flag 与 OOM/只读/跨槽检查。

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [Lua](/docs/CS/DB/Redis/Lua.md)
- [command](/docs/CS/DB/Redis/command.md)
- [persist](/docs/CS/DB/Redis/persist.md)
- [acl](/docs/CS/DB/Redis/acl.md)

## References

1. [Redis functions](https://redis.io/docs/latest/develop/programmability/functions/)
2. [redis/src/functions.c](https://github.com/redis/redis/blob/8.12.2/src/functions.c)
3. [redis/src/script.c](https://github.com/redis/redis/blob/8.12.2/src/script.c)
