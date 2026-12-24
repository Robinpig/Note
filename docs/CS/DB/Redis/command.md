## Introduction

> 版本基线：Redis 8.12.2。

All the Redis commands are defined in the following way:

```c
void foobarCommand(client *c) {
    printf("%s",c->argv[1]->ptr); /* Do something with the argument. */
    addReply(c,shared.ok); /* Reply something to the client. */
}
```

After the command operates in some way, it returns a reply to the client, usually using `addReply()` or a similar function defined inside `networking.c`.

但真正决定一条命令"是什么"的，不是这个函数体，而是它在命令表里的那条元数据：参数个数、读写属性、ACL 分类，以及——最关键的——**哪些参数是 key**。后者同时被集群路由、ACL 鉴权、热 key 统计三处消费，所以本篇的重点是命令表与 key 声明，而不是命令实现。

![命令表、key specs 与三个消费者](img/command-keyspec.svg)

## Command Table

Redis 命令不是手写进 C 代码的，而是**声明式定义 + 构建期生成命令表**：

1. 每个命令（以及每个子命令）一个 JSON 文件放在 `src/commands/`，含命令名、参数规格、实现函数名、复杂度、`since` 版本、`command_flags`、`acl_categories`、`key_specs` 等。
2. `utils/generate-command-code.py` 在构建期把全部 JSON 编译成 `commands.c` 里的命令表。
3. `struct redisCommand` 承载生成结果，多数字段直接来自 JSON 声明（`summary`、`complexity`、`since`、`doc_flags`、`replaced_by`、`deprecated_since`、`tips`）。

**这个机制的实际价值**：官方文档站与命令元数据同源于这些 JSON，所以「某命令自哪个版本引入」「是否已废弃」「替代命令是什么」都能直接在 JSON 里查到，而不依赖可能滞后的文档页面。查版本兼容性时优先看 `src/commands/<cmd>.json` 的 `since` 字段。

### Field Layout

`struct redisCommand` 的字段分两段——声明段由生成代码填写，运行段在启动后累积（`src/server.h`）：

```c
struct redisCommand {
    /* Declarative data */
    const char *declared_name; /* A string representing the command declared_name. */
    const char *summary; /* Summary of the command (optional). */
    const char *complexity; /* Complexity description (optional). */
    const char *since; /* Debut version of the command (optional). */
    int doc_flags; /* Flags for documentation (see CMD_DOC_*). */
    const char *replaced_by; /* In case the command is deprecated, this is the successor command. */
    const char *deprecated_since; /* In case the command is deprecated, when did it happen? */
    redisCommandGroup group; /* Command group */
    commandHistory *history; /* History of the command */
    int num_history;
    const char **tips; /* An array of strings that are meant to be tips for clients/proxies regarding this command */
    int num_tips;
    redisCommandProc *proc; /* Command implementation */
    int arity; /* Number of arguments, it is possible to use -N to say >= N */
    uint64_t flags; /* Command flags, see CMD_*. */
    uint64_t acl_categories; /* ACl categories, see ACL_CATEGORY_*. */
    keySpec *key_specs;
    int key_specs_num;
```

| 字段 | 用途 |
|---|---|
| `declared_name` / `fullname` | 前者是命令名（模块命令是 SDS），后者是含父级的全名（`config\|get`） |
| `arity` | 正数表示**必须精确等于**，负数表示**至少** `-N` 个参数（含命令名自身） |
| `flags` | 位图，见 [Flags](#flags) |
| `acl_categories` | 位图，对应 `@read` / `@write` 这类分类 |
| `key_specs` + `key_specs_num` | key 位置声明，见 [Key Specs](#key-specs) |
| `getkeys_proc` | 函数式取 key，只有声明式表达不了时才用（`EVAL`、`SORT` 一类） |
| `subcommands` + `subcommands_dict` | 子命令数组与按名查找的 dict |
| `parent` | 子命令指回父命令 |
| `id` | 运行期分配的递增 ID，ACL 的允许位图按它索引 |
| `module_cmd` | 模块命令的代理指针，原生命令为 NULL |
| `legacy_range_key_spec` | 从 `key_specs` 推导出的旧式 `(first,last,step)`，仅用于兼容 `COMMAND INFO` / `COMMAND GETKEYS` 的老返回格式 |

### Container Commands

`CONFIG`、`CLIENT`、`OBJECT`、`XGROUP` 这类命令自身没有实现（`->proc == NULL`），只有子命令。查找逻辑是两级（`src/server.c`）：

```c
struct redisCommand *lookupCommandLogic(dict *commands, robj **argv, int argc, int strict) {
    struct redisCommand *base_cmd = dictFetchValue(commands, argv[0]->ptr);
    int has_subcommands = base_cmd && base_cmd->subcommands_dict;
    if (argc == 1 || !has_subcommands) {
        if (strict && argc != 1)
            return NULL;
        /* Note: It is possible that base_cmd->proc==NULL (e.g. CONFIG) */
        return base_cmd;
    } else { /* argc > 1 && has_subcommands */
        if (strict && argc != 2)
            return NULL;
        /* Note: Currently we support just one level of subcommands */
        return lookupSubcommand(base_cmd, argv[1]->ptr);
    }
}
```

由此产生几个必须知道的后果：

- **只有一级子命令**。`CLUSTER SETSLOT NODE` 的 `SETSLOT` 是子命令，`NODE` 只是它的普通参数，不是第三级。
- 子命令在协议里用**竖线**拼接：`COMMAND INFO "config|get"`。
- 计数口径三套并存，别混用：

| 口径 | 8.12.2 实测 | 含义 |
|---|---|---|
| `COMMAND COUNT` | 316 | **顶层**命令数，容器命令只算一个 |
| `COMMAND LIST` | 468 | 顶层 + 全部子命令（子命令以 `config\|get` 形式出现） |
| `src/commands/*.json` | 每命令/子命令各一份 | 声明源文件，与上面两者都不等 |

## Flags

`flags` 是 64 位位图，决定这条命令能否在特定上下文执行、如何被复制与淘汰（`src/server.h`）：

| flag | 含义 | 典型后果 |
|---|---|---|
| `CMD_WRITE` | 会修改数据 | 只读副本上拒绝执行；触发 `dirty` 计数 |
| `CMD_READONLY` | 只读 | 只读副本可服务 |
| `CMD_DENYOOM` | 内存不足时拒绝 | `maxmemory` 打满返回 OOM 错误 |
| `CMD_ADMIN` | 管理命令 | 运维面暴露风险，ACL `@admin` |
| `CMD_PUBSUB` | 订阅态相关 | RESP2 订阅态只放行这一类命令 |
| `CMD_NOSCRIPT` | 禁止在脚本/函数中调用 | `EVAL` 里调用报错 |
| `CMD_BLOCKING` | 可能阻塞 | 脚本中调用受限；`CLIENT_DENY_BLOCKING` 连接拒绝 |
| `CMD_LOADING` / `CMD_STALE` | 加载中 / 数据过期时仍可执行 | 决定 `INFO`、`CONFIG` 这类命令在启动期可用 |
| `CMD_FAST` | O(1) 或近似 O(1) | `@fast` 分类，延迟敏感路径可白名单 |
| `CMD_NO_AUTH` | 免认证 | 仅 `AUTH`、`HELLO`、`QUIT`、`RESET` 等 |
| `CMD_MAY_REPLICATE` | 不一定产生复制流但可能 | 影响复制一致性判断 |
| `CMD_MODULE_GETKEYS` | 用模块的 getkeys 回调 | 见 [Module Commands](#module-commands) |
| `CMD_MODULE_NO_CLUSTER` | 集群模式下禁止 | 模块可声明"我不支持集群" |
| `CMD_MOVABLE_KEYS` | 旧式 range spec 覆盖不全 | 由 `populateCommandLegacyRangeSpec()` 自动标记 |
| `CMD_TOUCHES_ARBITRARY_KEYS` | 可能碰任意 key | cluster 无法预判，只能保守处理 |
| `CMD_SCRIPT_RUNNER` | 会执行脚本/函数 | `EVAL`、`FCALL` 一类 |
| `CMD_INTERNAL` | 内部命令 | 不出现在常规 `COMMAND LIST` 结果里 |

ACL 分类是另一套位图（`ACL_CATEGORY_*`），与 `flags` 正交：`SET` 是 `write` + `denyoom`，ACL 分类是 `@write @string @slow`。`COMMAND INFO` 的第 7 个元素就是这串 `@` 分类。

## Key Specs

旧的 `(firstkey, lastkey, step)` 三元组表达不了很多命令：`MIGRATE` 的 key 在 `KEYS` 关键字之后，`EVAL` 的 key 个数由参数给出，`XREAD` 的 key 在 `STREAMS` 之后。8.x 用 `keySpec` 取代它，把"key 在哪"拆成两个正交问题（`src/server.h` 的注释原文）：

```
 * 1. begin_search (BS): in which index should we start searching for keys?
 * 2. find_keys (FK): relative to the output of BS, how can we will which args are keys?
```

| 维度 | 取值 | 含义 |
|---|---|---|
| `begin_search_type` | `KSPEC_BS_INDEX` | 从固定下标开始（`set` 的 1） |
| | `KSPEC_BS_KEYWORD` | 从某个关键字之后开始（`MIGRATE ... KEYS`、`XREAD ... STREAMS`），`startfrom` 可负，表示从尾部倒着找 |
| `find_keys_type` | `KSPEC_FK_RANGE` | 到某个下标为止，`keystep` 控制间隔，`lastkey` 为负表示相对末尾，`limit` 为分数限制 |
| | `KSPEC_FK_KEYNUM` | 由某个参数给出 key 个数（`EVAL`、`BLMPOP`、`FCALL`） |

四种组合各举一例，都能用 `COMMAND GETKEYS` 直接验证：

| 命令 | BS | FK | 实测 |
|---|---|---|---|
| `GET k` | index 1 | range lastkey 0 step 1 | `COMMAND GETKEYS get k` → `k` |
| `MIGRATE h p "" 0 5000 KEYS k1 k2` | keyword `KEYS` | range 到末尾 | → `k1` `k2` |
| `BLMPOP 0 2 l1 l2 LEFT` | index 2（numkeys 位置） | keynum | → `l1` `l2` |
| `SET k v` | index 1 | range lastkey 0 | → `k` |

### Spec Flags

每条 spec 带一组 flag，分两族。第一族描述**对 key 做了什么**，每条 spec 恰好一个：`RO`（只读）、`RW`（读并改）、`OW`（覆盖写，不读旧值）、`RM`（直接删，不读值）。

第二族描述**对 key 内用户数据做了什么**，可叠加或为空：`ACCESS`（读取/返回）、`UPDATE`（基于旧值更新）、`INSERT`（只增不改）、`DELETE`（删除部分内容）。

特殊 flag：

| flag | 含义 |
|---|---|
| `CMD_KEY_NOT_KEY` | "假 key"：集群要按 key 路由，但其它检查要跳过（如 `PUBSUB` 的频道参数） |
| `CMD_KEY_INCOMPLETE` | 这条 spec 可能没覆盖全部 key |
| `CMD_KEY_VARIABLE_FLAGS` | 同一 spec 在不同参数下 flag 不同（`SET ... GET` 的 `RW` 与 `OW` 并存） |
| `CMD_KEY_PREFIX` | 该参数是一组 key 的前缀 |

`SET` 的 spec 就同时带 `RW`、`ACCESS`、`UPDATE`、`VARIABLE_FLAGS`，`COMMAND INFO set` 的 `notes` 字段把它写明了："RW and ACCESS due to the optional `GET` argument"。

实测 `COMMAND GETKEYSANDFLAGS`：

```
> COMMAND GETKEYSANDFLAGS get k
k
RO
access
> COMMAND GETKEYSANDFLAGS set k v
k
OW
update
```

注意同一个 `SET`，`GETKEYSANDFLAGS` 报的是 `OW`，而 `COMMAND INFO` 报的是 `RW`——因为前者按"没有 `GET` 参数"这一具体调用算，后者是静态声明。这正是 `VARIABLE_FLAGS` 存在的原因。

### Parsing the Specs

解析发生在 `getKeysUsingKeySpecs()`（`src/db.c`），要点：

- 关键字型起点支持**双向搜索**：`startfrom > 0` 从前往后，负值从后往前，找到关键字后 `first = i+1`；找不到就跳过这条 spec（不报错，留给调用方判断"没有 key"）。
- `lastkey` 为负时按 `argc + lastkey` 解释；带 `limit` 时按分数截断，且断言 `lastkey == -1`。
- `keynum` 型会做三重校验：numkeys 能否解析成非负整数、`step > 0`、以及 `numkeys - 1 > (argc - 1 - first) / step` 的溢出检查——防止一个伪造的巨大 numkeys 把 `last` 算到越界。
- 越界就 `goto invalid_spec`，整条命令的 key 提取失败，cluster 与 ACL 都不会把它当"无 key 命令"放行。

嵌套结构要特别注意：`SORT key BY weight_* GET obj_*` 里的 `weight_*`、`obj_*` 是 **pattern 不是 key**，所以不写进 spec；而 `GEORADIUS ... STORE dest` 的 `dest` 是真 key，用关键字型 spec 声明。

## Consumers

key specs 不是文档装饰，运行期有三个消费者直接依赖它：

| 消费者 | 调用 | 用 key 干什么 |
|---|---|---|
| 集群路由 | `cluster.c` 的 `getNodeByQuery()` → `getKeysFromCommand()` | 算 slot、判跨槽、决定是否 `MOVED`/`ASK` |
| ACL | `acl.c` 的 `getKeysFromCommandWithSpecs()` | 逐个 key 比对 `~pattern` 与 `%R~`/`%W~` |
| 热 key / 客户端缓存 | `hotkeys.c`、`tracking.c` | 统计与失效通知要精确知道碰了哪些 key |

集群侧还有一个优化值得知道：`pendingCommand` 里缓存了 `keys_result` 与 `slot`（`PENDING_CMD_KEYS_RESULT_VALID`），预处理阶段算过一次之后，路由阶段直接复用，不再重复跑一遍 spec 解析（`src/cluster.c`）：

```c
        /* If we have a cached keys result from preprocessCommand(), use it.
         * Otherwise, extract keys result. */
        int use_cache_keys_result = pcmd->flags & PENDING_CMD_KEYS_RESULT_VALID;
        getKeysResult result = GETKEYS_RESULT_INIT;
        if (use_cache_keys_result)
            result = pcmd->keys_result;
        else
            getKeysFromCommand(mcmd,margv,margc,&result);
        keyindex = result.keys;
```

这也解释了为什么"key 声明写错"的后果是**跨槽误判或静默路由错**，而不是一个明显的报错：错误声明会被一路当成事实使用。

## Command Introspection

`COMMAND` 是容器命令，子命令覆盖了命令表的全部对外视图：

| 子命令 | 作用 | 备注 |
|---|---|---|
| `COMMAND` | 不带参数返回全表 | 输出巨大，线上慎用 |
| `COMMAND COUNT` | 顶层命令数 | 8.12.2 实测 316 |
| `COMMAND INFO <cmd>...` | 单命令元数据 | 10 个元素：名、arity、flags、first/last/step、ACL 分类、tips、key specs、子命令 |
| `COMMAND DOCS [<cmd>...]` | 文档向元数据 | `summary`/`since`/`group`/`complexity`/`arguments`/`history`，参数里带 `key_spec_index` 指回 spec |
| `COMMAND GETKEYS <full command>` | 按具体调用取 key | 走的就是 `getKeysUsingKeySpecs()` |
| `COMMAND GETKEYSANDFLAGS <full command>` | 取 key 及其 flags | 按具体调用算，可能与静态声明不同 |
| `COMMAND LIST [FILTERBY MODULE <name>\|ACLCAT <cat>\|PATTERN <glob>]` | 过滤列名 | 结果含子命令 |
| `COMMAND HELP` | 帮助 | — |

`FILTERBY` 的三种过滤各有实际用途：

```
> COMMAND LIST FILTERBY ACLCAT read      # 审计"只读账号实际能碰哪些命令"
> COMMAND LIST FILTERBY MODULE vectorset # 确认某模块注册了哪些命令
> COMMAND LIST FILTERBY PATTERN 'x*'     # 按前缀找命令
```

## Module Commands

模块命令走同一个命令表，只是先包一层代理（`src/module.c`）：

```c
    cp->rediscmd->group = COMMAND_GROUP_MODULE;
    cp->rediscmd->proc = RedisModuleCommandDispatcher;
    cp->rediscmd->flags = flags | CMD_MODULE;
    cp->rediscmd->module_cmd = cp;
    if (firstkey != 0) {
        cp->rediscmd->key_specs_num = 1;
        cp->rediscmd->key_specs = zcalloc(sizeof(keySpec));
        cp->rediscmd->key_specs[0].flags = CMD_KEY_FULL_ACCESS;
        if (flags & CMD_MODULE_GETKEYS)
            cp->rediscmd->key_specs[0].flags |= CMD_KEY_VARIABLE_FLAGS;
        cp->rediscmd->key_specs[0].begin_search_type = KSPEC_BS_INDEX;
        cp->rediscmd->key_specs[0].bs.index.pos = firstkey;
        cp->rediscmd->key_specs[0].find_keys_type = KSPEC_FK_RANGE;
        cp->rediscmd->key_specs[0].fk.range.lastkey = lastkey < 0 ? lastkey : (lastkey-firstkey);
        cp->rediscmd->key_specs[0].fk.range.keystep = keystep;
        cp->rediscmd->key_specs[0].fk.range.limit = 0;
    } else {
        cp->rediscmd->key_specs_num = 0;
        cp->rediscmd->key_specs = NULL;
    }
```

要点：

- `RedisModule_CreateCommand(name, fn, "write deny-oom", firstkey, lastkey, step)` 的老式三参数被翻译成**一条** `KSPEC_BS_INDEX + KSPEC_FK_RANGE` 的 spec，flag 一律 `CMD_KEY_FULL_ACCESS`（`RW|ACCESS|UPDATE`）。
- 声明了 `getkeys-api` 时自动加 `CMD_KEY_VARIABLE_FLAGS`，表示"真实 key 由回调决定"。
- 想表达多段 key 或关键字型 key，只能用 `RM_SetCommandInfo()` 显式给 `key_specs`，否则 `EVAL` 这类形态在模块里表达不出来。
- `firstkey == 0` 表示"这条命令没有 key"，集群因此不做 slot 检查——模块若实际会碰 key 却没声明，集群与 ACL 都会漏检。

模块的命令实现、生命周期与类型注册机制见 [module.md](/docs/CS/DB/Redis/module.md)。

## Adding a Command

新增原生命令的完整动作：

1. 在 `src/commands/` 加 `<name>.json`：`arity`、`group`、`since`、`command_flags`、`acl_categories`、`arguments`、`key_specs` 全部填全。
2. 在对应源文件实现 `xxxCommand(client *c)`，用 `addReply*` 系列回复。
3. 重新构建：`generate-command-code.py` 会把 JSON 编进 `commands.c`，**不需要手改命令表**。
4. 用 `COMMAND INFO <name>`、`COMMAND GETKEYS <name> <args>`、`COMMAND GETKEYSANDFLAGS` 三件套自检声明的正确性。

几个容易踩的坑：

| 坑 | 后果 |
|---|---|
| `key_specs` 漏声明某段 key | 集群下跨槽检查漏判，命令落错节点；ACL 的 `~pattern` 约束被绕过 |
| 用 `NOT_KEY` 图省事 | 该参数被当作 key 参与路由，但跳过权限与通知，语义混乱 |
| 声明式表达不了却硬用 `getkeys-api` | 集群路由与 ACL 都走你的回调，出错面更大 |
| 忘记 `NOSCRIPT` | 命令可被 `EVAL` 调用，若它"不确定 + 有副作用"，复制会出现分歧 |
| `arity` 用正数写死 | 可变参数命令（`DEL k1 k2`）必须写负数，否则多参数直接报 arity 错误 |

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [server（命令分发与 processCommand）](/docs/CS/DB/Redis/server.md)
- [cluster（getNodeByQuery 与跨槽判定）](/docs/CS/DB/Redis/cluster.md)
- [ACL（key 与 channel 权限）](/docs/CS/DB/Redis/acl.md)
- [module（模块生命周期与类型注册）](/docs/CS/DB/Redis/module.md)
- [protocol（RESP 与 addReply 的线格式）](/docs/CS/DB/Redis/protocol.md)

## References

1. [Redis Commands](https://redis.io/commands/)
2. [COMMAND DOCS](https://redis.io/commands/command-docs/)
3. [Redis 命令 JSON 定义规范（utils/generate-command-code.py）](https://github.com/redis/redis/blob/unstable/utils/generate-command-code.py)
