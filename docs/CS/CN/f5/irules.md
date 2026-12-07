## Introduction

iRules 是 BIG-IP 相对 nginx 最锋利的能力：在数据路径上嵌入一个**完整的 Tcl 解释器**，事件驱动地把流量直接导向某个池、某台成员、某个端口，甚至改写报文内容。它不是一个「可选插件」，而是 BIG-IP 的核心特性，也是 F5 在「复杂企业流量场景」里最不可替代的部分。

nginx 的对应能力是 `map` / `split_clients`（声明式映射）与 njs / OpenResty Lua（脚本），但 nginx 的脚本能力需要**额外模块或第三方运行时**；iRules 是 TMOS 内置的，跨版本一直存在。

## Language

iRules 用 **Tcl（Tool Command Language）**，标准 Tcl 语法加上 LTM 扩展命令。Tcl 的特点：

- 一切皆字符串，命令用空格分隔；
- 变量用 `$` 前缀，数组用 `a(b)` 形式；
- 花括号 `{...}` 是**字面量**（不做变量替换），方括号 `[...]` 是**命令替换**；
- `if` / `elseif` / `else` / `for` / `foreach` / `switch` / `proc` 都有。

```tcl
when HTTP_REQUEST {
    set uri [HTTP::uri]
    if { [string match "/api/*" $uri] } {
        pool pool_api
    } elseif { [string match "/static/*" $uri] } {
        pool pool_static
    } else {
        pool pool_default
    }
}
```

## Event Driven

iRules 的执行由**事件**触发，每个事件可以挂一个或多个脚本块。

### Common Events

| 事件 | 触发时机 |
| :-- | :-- |
| `CLIENT_ACCEPTED` | 客户端连接被接受（TCP 已建立，未收到请求） |
| `CLIENT_CLOSED` | 客户端连接关闭 |
| `SERVER_CONNECTED` | 到后端的连接建立成功 |
| `SERVER_CLOSED` | 到后端的连接关闭 |
| `LB_SELECTED` | 负载均衡已选定某个池成员 |
| `LB_FAILED` | 负载均衡失败（无可用成员或连接失败） |
| `HTTP_REQUEST` | 收到 HTTP 请求 |
| `HTTP_RESPONSE` | 收到 HTTP 响应 |
| `HTTP_ERROR` | HTTP 处理出错 |
| `TCP_DATA` / `TCP_CLOSED` | 原始 TCP 模式 |
| `SMTP_*`、`RADIUS_*`、`SIP_*` | 各协议专用事件 |

### Lifecycle Events

| 事件 | 触发时机 |
| :-- | :-- |
| `CLIENT_ACCEPTED` → `SERVER_SELECTED` → `HTTP_REQUEST` → `HTTP_RESPONSE` | 一次完整请求的顺序 |

### Rule Attachment

iRule 可以挂在两处：

- **virtual server 上**——影响该 VS 的全部流量；
- **profile 上**（更常用）——影响所有引用该 profile 的对象，实现「一处修改全局生效」。

```shell
tmsh create ltm rule route_by_path \
    definition { when HTTP_REQUEST { if { [HTTP::uri] starts_with "/api" } { pool pool_api } } }

tmsh create ltm profile http profile_http rules add { route_by_path }
```

> [!NOTE]
> 挂在 profile 上是推荐做法——profile 被多个 virtual server 共享，规则自动覆盖全部。挂在 virtual server 上则容易在新增 VS 时漏挂。

## Command Categories

iRule 命令分三类：

**Statement（改变行为）**

| 命令 | 作用 |
| :-- | :-- |
| `pool <name>` | 把连接导向指定池 |
| `node <addr> [port]` | 导向指定成员（可绕过池） |
| `snat` / `snatpool` | 指定源地址转换 |
| `persist <type> ...` | 设置会话持久化类型 |
| `return` | 中断当前事件处理 |
| `table` / `class` / `datagroup` | 数据表操作 |

**Query and Manipulation（查询与改写）**

| 命令 | 作用 |
| :-- | :-- |
| `IP::client_addr` / `IP::local_addr` | 查询地址 |
| `IP::idle_timeout` | 查询或设置空闲超时 |
| `HTTP::uri` / `HTTP::method` / `HTTP::host` / `HTTP::path` | 查询请求字段 |
| `HTTP::header <name>` | 查询请求/响应头 |
| `HTTP::header insert <name> <value>` | 插入请求头 |
| `HTTP::header replace <name> <value>` | 替换请求头 |
| `HTTP::header remove <name>` | 删除请求头 |
| `HTTP::respond` | 直接返回一个响应（不转发到后端） |
| `HTTP::redirect` | 重定向 |
| `HTTP::cookie` / `HTTP::cookie insert` | Cookie 操作 |
| `HTTP::payload` | 报文负载（需启用 `payload` 相关 HTTP profile 设置） |

**Utility（工具函数）**

| 命令 | 作用 |
| :-- | :-- |
| `decode_uri` / `encode_uri` | URL 编解码 |
| `crc32` / `sha1` / `md5` | 哈希 |
| `string match` / `starts_with` / `ends_with` | 字符串匹配 |
| `active_members` / `member_count` | 池状态查询 |

## Failover with Reselect

`LB::reselect` 是 iRules 最实用的能力之一——**在运行时换一台后端重试**：

```tcl
when CLIENT_ACCEPTED {
    set def_pool [LB::server pool]
    set lb_fails 0
}
when LB_FAILED {
    if { $lb_fails < [active_members $def_pool] } {
        LB::mode rr
        LB::reselect pool $def_pool
    } else {
        return
    }
    incr lb_fails
}
```

> [!WARNING]
> **13.0.x 及更早版本的 `LB::reselect` 没有内置重试上限**，会反复尝试同一个坏成员。上面这段 `lb_fails` 计数是必需的，不是可选的。F5 官方文档明确要求实现自己的限制机制（AskF5 SOL10386 / Bug 656898）。

另一处版本差异：**LTM 9.2–9.4 上 `LB::reselect` 会反复连接同一个不可用成员，而不是切换到下一个可用成员**（SOL8188 / CR84102）。这是老版本的行为，新版本已修。

## Common Patterns

### Header Injection

```tcl
when HTTP_REQUEST {
    HTTP::header insert "X-Forwarded-Proto" "https"
    HTTP::header insert "X-Env" "production"
}
```

### Path Routing

```tcl
when HTTP_REQUEST {
    switch -- [HTTP::path] {
        "/admin" { pool pool_admin }
        "/api"   { pool pool_api }
        default { pool pool_web }
    }
}
```

> [!NOTE]
> `switch -- [HTTP::path]` 里的 `--` 是 Tcl 的必需分隔符，漏掉会报语法错。`[HTTP::path]` 与 `[HTTP::uri]` 的区别是：`path` **不含** query string，`uri` 含。

### Direct Response

```tcl
when HTTP_REQUEST {
    if { [HTTP::uri] eq "/healthz" } {
        HTTP::respond 200 content-type "text/plain" content "ok"
        return
    }
}
```

`HTTP::respond` 让 BIG-IP 直接应答而不回源——但它**绕过了整个池**，所以要在 iRule 里显式判断，否则会劫持正常流量。

### Rate Limiting by Data Group

```tcl
when HTTP_REQUEST {
    set ip [IP::client_addr]
    if { [class match -- $ip equals rate_limit_whitelist] } {
        return
    }
    if { [table lookup -subnet $ip conn_count] >= 100 } {
        HTTP::respond 429 content-type "text/plain" content "too many requests"
        return
    }
    table incr -subnet $ip conn_count
}
```

### Persistence Selection by Content

```tcl
when HTTP_REQUEST {
    set key [crc32 [concat [domain [HTTP::host] 2] [HTTP::uri]]]
    set mbr [persist lookup hash $key node]
    if { $mbr ne "" } {
        persist hash $key
    }
}
```

### Logging

```tcl
when HTTP_REQUEST {
    log local0. "client=[IP::client_addr] uri=[HTTP::uri] host=[HTTP::host]"
}
```

`log` 的级别是 `syslog` 设施名 + 级别：`local0`–`local7`、`user`、`daemon`、`emerg`–`debug`。

## Performance

iRule 在数据路径上逐包执行，代价必须认真对待：

| 实践 | 说明 |
| :-- | :-- |
| **只在必要事件里写逻辑** | `HTTP_REQUEST` 每个请求都跑；`CLIENT_ACCEPTED` 每连接跑一次 |
| **避免 `HTTP::payload`** | 读取负载需要缓冲整个 body，是最贵的操作 |
| **用 Data Group 替代大 `switch`** | Data Group 是哈希查找，`switch` 是线性比较 |
| **避免在 iRule 里做 DNS 解析** | `DNS::lookup` 会阻塞 |
| **精简正则** | iRule 里的正则由内部引擎执行，复杂模式开销显著 |

官方有专门的 **iRules 性能与内存分析**（`tmsh show ltm rule ...`），能统计每个规则的执行次数与耗时。

## Attach and Manage

```shell
# 创建
tmsh create ltm rule my_rule definition { when HTTP_REQUEST { pool pool_a } }

# 查看
tmsh list ltm rule

# 修改（直接改 definition）
tmsh modify ltm rule my_rule definition { when HTTP_REQUEST { pool pool_b } }

# 删除
tmsh delete ltm rule my_rule
```

> [!WARNING]
> **改 iRule 的 `definition` 会立即生效，不需要 Save**——这与其它对象不同。生产环境改 iRule 前必须先 `tmsh save sys config` 备份，因为没有「草稿态」。

iRule 的管理在 BIG-IP Next 上有一个明确改进：**配置版本化支持 iRules**，可以回滚到已知良好版本。TMOS 上没有这个能力——只能靠 UCS 备份。

## Links

- [F5 目录枢纽](/docs/CS/CN/f5/f5.md)
- [LTM](/docs/CS/CN/f5/ltm.md)
- [Persistence](/docs/CS/CN/f5/persistence.md)
- [nginx njs](/docs/CS/CN/nginx/njs.md)
- [nginx OpenResty](/docs/CS/CN/nginx/OpenResty.md)

## References

1. [BIG-IP System: iRules Concepts](https://techdocs.f5.com/content/kb/en-us/products/big-ip_ltm/manuals/product/bigip-system-irules-concepts-11-6-0/_jcr_content/pdfAttach/download/file.res/BIG-IP_System__iRules_Concepts.pdf)
2. [F5 Cloud Docs — LB::reselect](https://clouddocs.f5.com/api/irules/LB__reselect.html)
3. [TMSH Reference — ltm rule command persist](https://clouddocs.f5.com/cli/tmsh-reference/v13/modules/ltm/ltm_rule_command_persist.html)
4. [BIG-IP LTM Concepts — Local Traffic Manager](https://support.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/ltm-concepts-11-6-0/)
