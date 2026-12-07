## Introduction

nginx 的 HTTP 请求解析是**手写的逐字节状态机**（`ngx_http_parse.c`，一个 HTTP 头解析函数都不用库），它有三个硬约束，也解释了所有实现选择：

- **可中断可恢复**：一个请求行可能分散在多个 TCP 包里。每次解析中断时把当前状态存进 `r->state`，下个包到达后从中断处继续——状态机函数返回 `NGX_AGAIN` 是常态而非异常。
- **零回溯、单遍扫描**：字节只被看一次，方法名靠"按长度 + 一次字比较"识别，不扫描两遍。
- **零拷贝解析**：解析结果不是新建字符串，而是一组**指向请求缓冲区的指针**（`r->uri_start` / `r->header_name_start` / `r->header_end` …）。缓冲区扩容时这组指针要整体平移（见下文 large header buffer）。

> 版本基线：nginx **1.31.6**，片段取自官方 tarball `src/http/ngx_http_parse.c`、`src/http/ngx_http_request.c`。默认值：`client_header_buffer_size 1k`、`large_client_header_buffers 4 8k`、`client_header_timeout 60s`、`max_headers 1000`（1.31.2 新增）。

## Request Line State Machine

完整状态集（`sw_*` 枚举即状态转移图）：

```c
// src/http/ngx_http_parse.c
ngx_int_t
ngx_http_parse_request_line(ngx_http_request_t *r, ngx_buf_t *b)
{
    u_char  c, ch, *p, *m;
    enum {
        sw_start = 0,
        sw_method,
        sw_spaces_before_uri,
        sw_schema,
        sw_schema_slash,
        sw_schema_slash_slash,
        sw_spaces_before_host,
        sw_host_start,
        sw_host,
        sw_host_end,
        sw_host_ip_literal,
        sw_port_start,
        sw_port,
        sw_after_slash_in_uri,
        sw_check_uri,
        sw_uri,
        sw_http_09,
        sw_http_H,
        sw_http_HT,
        sw_http_HTT,
        sw_http_HTTP,
        sw_first_major_digit,
        sw_major_digit,
        sw_first_minor_digit,
        sw_minor_digit,
        sw_spaces_after_digit,
        sw_almost_done
    } state;

    state = r->state;

    for (p = b->pos; p < b->last; p++) {
        ch = *p;

        switch (state) {
        ...
        }
    }

    b->pos = p;
    r->state = state;

    return NGX_AGAIN;
}
```

恢复协议就藏在最后一行：**缓冲推进到哪（`b->pos`）、状态机停在哪（`r->state`），两者一起构成断点**。`sw_check_uri` 分支处理绝对 URI（`GET http://host/path` 形式），`sw_schema*` 三个状态就是为它准备的——相对 URI 直接跳过。

方法识别是"先量长度再比较"的典型写法，长度相同的多个方法在**同一个 switch 分支里一次字比较**完成（`ngx_str3Ocmp` 这类宏在小端平台上把 4 字节强转 `uint32_t` 一次比完）：

```c
// src/http/ngx_http_parse.c
        case sw_method:
            if (ch == ' ') {
                r->method_end = p - 1;
                m = r->request_start;
                state = sw_spaces_before_uri;

                switch (p - m) {

                case 3:
                    if (ngx_str3_cmp(m, 'G', 'E', 'T', ' ')) {
                        r->method = NGX_HTTP_GET;
                        break;
                    }

                    if (ngx_str3_cmp(m, 'P', 'U', 'T', ' ')) {
                        r->method = NGX_HTTP_PUT;
                        break;
                    }

                    break;

                case 4:
                    if (m[1] == 'O') {

                        if (ngx_str3Ocmp(m, 'P', 'O', 'S', 'T')) {
                            r->method = NGX_HTTP_POST;
                            break;
                        }
                        ...
                    } else {

                        if (ngx_str4cmp(m, 'H', 'E', 'A', 'D')) {
                            r->method = NGX_HTTP_HEAD;
                            break;
                        }
                    }

                    break;
                ...
```

不认识的方法不影响解析（`r->method` 不会被赋值，框架按 unknown method 处理），只有**非法字符**（非大写字母/`_`/`-`）才直接返回 `NGX_HTTP_PARSE_INVALID_METHOD`。解析错误通过 `ngx_http_client_errors[]` 映射成日志文案（`client sent invalid method`、`client sent invalid request` 等），HTTP 层统一回 400。

## Header Line State Machine

每行头是第二个状态机，只有 8 个状态。关键设计是**解析的同时算哈希、同时缓存小写名**：

```c
// src/http/ngx_http_parse.c
ngx_int_t
ngx_http_parse_header_line(ngx_http_request_t *r, ngx_buf_t *b,
    ngx_uint_t allow_underscores)
{
    ...
    /* the last '\0' is not needed because string is zero terminated */

    static u_char  lowcase[] =
        "\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0"
        "\0\0\0\0\0\0\0\0\0\0\0\0-\0\0" "0123456789\0\0\0\0\0\0"
        "\0abcdefghijklmnopqrstuvwxyz\0\0\0\0\0"
        "\0abcdefghijklmnopqrstuvwxyz\0\0\0\0\0"
        ...
        ;

    state = r->state;
    hash = r->header_hash;
    i = r->lowcase_index;

    for (p = b->pos; p < b->last; p++) {
        ch = *p;

        switch (state) {

        /* first char */
        case sw_start:
            r->header_name_start = p;
            r->invalid_header = 0;

            switch (ch) {
            case CR:
                r->header_end = p;
                state = sw_header_almost_done;
                break;
            case LF:
                r->header_end = p;
                goto header_done;
            default:
                state = sw_name;

                c = lowcase[ch];

                if (c) {
                    hash = ngx_hash(0, c);
                    r->lowcase_header[0] = c;
                    i = 1;
                    break;
                }

                if (ch == '_') {
                    if (allow_underscores) {
                        ...
                    } else {
                        hash = 0;
                        i = 0;
                        r->invalid_header = 1;
                    }

                    break;
                }
                ...
            }
            break;
        ...
```

三个机制值得单独说：

- **`lowcase[]` 查表**：256 字节的静态表把字母映成小写、其它映成 0。头名只接受表内字符 + `_`，其余（包括空格、控制字符）要么标记 `invalid_header` 要么直接判 `NGX_HTTP_PARSE_INVALID_HEADER`。
- **增量哈希**：每认识一个字符就 `hash = ngx_hash(hash, c)`，行结束拿到现成 hash——后续 `ngx_hash_find` 查 `headers_in_hash` 不需要再算。这也解释了 `underscores_in_headers` 为什么必须在 `listen` 所在 server 块配置：**开关影响的是 hash 计算本身**，不在哈希表里的头永远查不到。
- **`lowcase_header[32]` 截断缓存**（`NGX_HTTP_LC_HEADER_LEN = 32`）：头名前 32 字节的小写被缓存在 `r` 里。头名超长时 `lowcase_index != key.len`，HTTP 层放弃缓存改用 `ngx_strlow` 全量小写：

```c
// src/http/ngx_http_parse.c
        /* header name */
        case sw_name:
            c = lowcase[ch];

            if (c) {
                hash = ngx_hash(hash, c);
                r->lowcase_header[i++] = c;
                i &= (NGX_HTTP_LC_HEADER_LEN - 1);
                break;
            }
            ...
            if (ch == ':') {
                r->header_name_end = p;
                state = sw_space_before_value;
                break;
            }
            ...
```

`i &= 31` 这一行就是截断：第 33 个字符起 hash 继续累积，但缓存回卷。另外注意 **`sw_value` 状态遇到 `\0` 直接报错**——头值里出现 NUL 字节是拒绝的，这是为数不多的"值内容校验"。

行结束的三种返回：`NGX_OK`（一行解析完，`b->pos` 指到行尾下一个字节）、`NGX_HTTP_PARSE_HEADER_DONE`（遇到单独的 CRLF，整个头块结束）、`NGX_AGAIN`（这行还没完，等下个包）。

## Driver: Read-Parse Loop

状态机是"纯函数"，驱动它的循环在 `ngx_http_request.c`。请求行的驱动是一个 `read → parse` 循环，所有分支都清楚：

```c
// src/http/ngx_http_request.c
    rc = NGX_AGAIN;

    for ( ;; ) {

        if (rc == NGX_AGAIN) {
            n = ngx_http_read_request_header(r);

            if (n == NGX_AGAIN || n == NGX_ERROR) {
                break;
            }
        }

        rc = ngx_http_parse_request_line(r, r->header_in);

        if (rc == NGX_OK) {

            /* the request line has been parsed successfully */

            r->request_line.len = r->request_end - r->request_start;
            r->request_line.data = r->request_start;
            r->request_length = r->header_in->pos - r->request_start;
            ...
            if (ngx_http_process_request_uri(r) != NGX_OK) {
                break;
            }
            ...
            rev->handler = ngx_http_process_request_headers;
            ngx_http_process_request_headers(rev);

            break;
        }

        if (rc != NGX_AGAIN) {

            /* there was error while a request line parsing */

            ngx_log_error(NGX_LOG_INFO, c->log, 0,
                          ngx_http_client_errors[rc - NGX_HTTP_CLIENT_ERROR]);
            ...
            ngx_http_finalize_request(r, NGX_HTTP_BAD_REQUEST);

            break;
        }

        /* NGX_AGAIN: a request line parsing is still incomplete */

        if (r->header_in->pos == r->header_in->end) {

            rv = ngx_http_alloc_large_header_buffer(r, 1);
            ...
        }
    }
```

`ngx_http_read_request_header()` 只做一件事：缓冲区里有存货（`last > pos`）直接返回；没有就 `c->recv()` 读一次，读不到（EAGAIN）挂读事件 + `client_header_timeout` 定时器后返回 `NGX_AGAIN`，整个循环退出等事件。

## Large Header Buffer: Pointer Relocation

请求缓冲初始只有 1KB。**单行超过缓冲**时不是丢弃重读，而是分配一块 `large_client_header_buffers` 尺寸的新缓冲，把**未完成的那一行**拷过去，再把解析器手里所有指针按偏移平移——这是零拷贝设计的代价：

```c
// src/http/ngx_http_request.c
static ngx_int_t
ngx_http_alloc_large_header_buffer(ngx_http_request_t *r,
    ngx_uint_t request_line)
{
    ...
    if (request_line && r->state == 0) {

        /* the client fills up the buffer with "\r\n" */

        r->header_in->pos = r->header_in->start;
        r->header_in->last = r->header_in->start;

        return NGX_OK;
    }

    old = request_line ? r->request_start : r->header_name_start;
    ...
    if (r->state != 0
        && (size_t) (r->header_in->pos - old)
                                     >= cscf->large_client_header_buffers.size)
    {
        return NGX_DECLINED;
    }
    ...
    if (r->state == 0) {
        /*
         * r->state == 0 means that a header line was parsed successfully
         * and we do not need to copy incomplete header line and
         * to relocate the parser header pointers
         */

        r->header_in = b;

        return NGX_OK;
    }
    ...
    new = b->start;

    ngx_memcpy(new, old, r->header_in->pos - old);

    b->pos = new + (r->header_in->pos - old);
    b->last = new + (r->header_in->pos - old);

    if (request_line) {
        r->request_start = new;

        if (r->request_end) {
            r->request_end = new + (r->request_end - old);
        }

        if (r->method_end) {
            r->method_end = new + (r->method_end - old);
        }

        if (r->uri_start) {
            r->uri_start = new + (r->uri_start - old);
        }
        ...
```

要点：

- **`r->state == 0` 是免拷贝分支**：当前行刚解析完（状态机回到起点）时没有"半行"需要保留，指针也不用平移——直接切缓冲。
- **`NGX_DECLINED` 就是 414/431**：单行超过 `large_client_header_buffers.size`，请求行场景回 `414 Request-URI Too Large`，头行场景回 `431 Request Header Fields Too Large`（同时置 `r->lingering_close = 1` 走 linger）。
- 大缓冲是**按连接**分配的（挂在 `hc->free` / `hc->busy` 链），keepalive 的下一个请求复用，不是每次重新分配。

## Headers Driver and max_headers

头解析驱动循环在"缓冲不够 → 换大缓冲"和"逐行解析"之间交替，每成功一行就 push 进 `r->headers_in.headers` 并用 hash 查预置 handler（Host、Content-Length 这些头的特殊逻辑都在 handler 里）：

```c
// src/http/ngx_http_request.c
        rc = ngx_http_parse_header_line(r, r->header_in,
                                        cscf->underscores_in_headers);

        if (rc == NGX_OK) {

            r->request_length += r->header_in->pos - r->header_name_start;

            if (r->invalid_header && cscf->ignore_invalid_headers) {

                /* there was error while a header line parsing */

                ngx_log_error(NGX_LOG_INFO, c->log, 0,
                              "client sent invalid header line: \"%*s\"",
                              r->header_end - r->header_name_start,
                              r->header_name_start);
                continue;
            }

            /* a header line has been parsed successfully */

            if (r->headers_in.count++ >= cscf->max_headers) {
                r->lingering_close = 1;
                ngx_log_error(NGX_LOG_INFO, c->log, 0,
                              "client sent too many header lines");
                ngx_http_finalize_request(r,
                                          NGX_HTTP_REQUEST_HEADER_TOO_LARGE);
                break;
            }

            h = ngx_list_push(&r->headers_in.headers);
            ...
            hh = ngx_hash_find(&cmcf->headers_in_hash, h->hash,
                               h->lowcase_key, h->key.len);

            if (hh && hh->handler(r, h, hh->offset) != NGX_OK) {
                break;
            }

            continue;
        }

        if (rc == NGX_HTTP_PARSE_HEADER_DONE) {

            /* a whole header has been parsed successfully */
            ...
            rc = ngx_http_process_request_header(r);

            if (rc != NGX_OK) {
                break;
            }

            ngx_http_process_request(r);

            break;
        }
```

`ignore_invalid_headers on`（默认开）时，`invalid_header` 的行**跳过不转发**（只记日志），不是 400——这就是"某些请求头莫名消失"的来源（默认含 `_` 的头名属于此类）。头块解析完进入 `ngx_http_process_request()`，11 个阶段从此开始。

## Complex URI

请求行里 URI 分两类：纯字母数字的直接用指针（零拷贝）；含 `../`、`%xx`、`//`、空格转义等**复杂形态**的，由 `ngx_http_parse_complex_uri()` 在独立状态机里重写（解码 + 归一化），产出落到新分配的 `r->uri.data`。触发条件在 `ngx_http_process_request_uri()`：

```c
// src/http/ngx_http_request.c
    if (r->complex_uri || r->quoted_uri || r->empty_path_in_uri) {
        ...
        if (ngx_http_parse_complex_uri(r, cscf->merge_slashes) != NGX_OK) {
            r->uri.len = 0;

            ngx_log_error(NGX_LOG_INFO, r->connection->log, 0,
                          "client sent invalid request");
            ngx_http_finalize_request(r, NGX_HTTP_BAD_REQUEST);
            return NGX_ERROR;
        }

    } else {
        r->uri.data = r->uri_start;
    }

    r->unparsed_uri.len = r->uri_end - r->uri_start;
    r->unparsed_uri.data = r->uri_start;
```

复杂 URI 解析失败（如非法 `%` 序列、越界 `..`）是 400；`unparsed_uri` 始终保留原始形态——`$request_uri`（原始）与 `$uri`（归一化）的分野就建立在这里。

## Pipelining

上一个请求结束时若缓冲区里还有未消费字节，**不开新读取循环、直接在 posted 队列里处理下一个请求**；大缓冲按连接的 free/busy 链交接：

```c
// src/http/ngx_http_request.c
ngx_http_set_keepalive(ngx_http_request_t *r)
{
    ...
    hc = r->http_connection;
    b = r->header_in;

    if (b->pos < b->last) {

        /* the pipelined request */

        if (b != c->buffer) {
            ...
            for (cl = hc->busy; cl; /* void */) {
                ln = cl;
                cl = cl->next;

                if (ln->buf == b) {
                    ngx_free_chain(c->pool, ln);
                    continue;
                }

                f = ln->buf;
                f->pos = f->start;
                f->last = f->start;

                ln->next = hc->free;
                hc->free = ln;
            }
            ...
        }
    }
    ...
    if (b->pos < b->last) {

        ngx_log_debug0(NGX_LOG_DEBUG_HTTP, c->log, 0, "pipelined request");

        c->log->action = "reading client pipelined request line";

        r = ngx_http_create_request(c);
        ...
        r->pipeline = 1;
        ...
        rev->handler = ngx_http_process_request_line;
        ngx_post_event(rev, &ngx_posted_events);
        return;
    }
```

非流水线场景则反向优化：把 `c->buffer` 的内存 `ngx_pfree` 回内存池（大缓冲直接释放），把空闲 keepalive 连接的内存占用压到最小——这就是 idle keepalive 连接"几乎不占内存"的原因。

## Closed Loop

把一次"分三个 TCP 包到达的 GET"串起来：

1. 连接建立，`ngx_http_init_connection` 把读事件设为 `ngx_http_wait_request_handler`；第一个包到达 → `ngx_http_create_request` 分配 1KB 的 `c->buffer` 作为 `r->header_in`，读事件切到 `ngx_http_process_request_line`；
2. 驱动循环读包 → `ngx_http_parse_request_line` 逐字节吃，包尽时返回 `NGX_AGAIN`，`r->state` 记住断点（比如停在 `sw_check_uri`）；
3. 第二个包到达，循环重入，状态机从 `sw_check_uri` 继续；请求行完成 → 读事件切到 `ngx_http_process_request_headers`；
4. 头行循环：每行 `parse_header_line` 成功就 hash 查 `headers_in_hash` 调预置 handler；某行超 1KB → `alloc_large_header_buffer` 分配 8KB 缓冲、平移指针继续；
5. 单独 CRLF → `NGX_HTTP_PARSE_HEADER_DONE` → `ngx_http_process_request()` → 11 阶段开始。

## Pitfalls

- **头名 32 字节截断**：`lowcase_header` 只缓存前 32 字节，超长头名仍能正常匹配（HTTP 层会 fallback 到 `ngx_strlow`），但**自定义模块若直接读 `r->lowcase_header`** 就会拿到截断值。
- **`underscores_in_headers` 只对 hash 有效**：含 `_` 的头名默认 `invalid_header = 1`，`ignore_invalid_headers on`（默认）时**不转发给上游也不出现在 `$http_xxx` 变量里**——"header 丢失"排障先查这一对开关。
- **`$http_xxx` 变量与头名匹配也是走同一张 hash 表**：头名带 `_` 时变量取不到值，即使上游确实收到了（配置了 `underscores_in_headers on` 且 `ignore_invalid_headers off` 才会全链路可见）。
- **414 与 431 的分界**：请求行超限是 `client sent too long URI`（414），头行超限是 `client sent too long header line`（431）；`large_client_header_buffers 4 8k` 的 4 是**换缓冲次数上限**，不是头行数上限，头行数由 `max_headers`（默认 1000）控制。
- **`r->state == 0` 的含义**：它不是"请求行解析完"而是"状态机复位"。调试 `alloc_large_header_buffer` 相关问题（如指针平移后野指针崩溃）时，先确认断点状态。
- pipelined 请求**不并发**：nginx 永远逐个处理流水线里的请求（处理下一个前上一个必须 finalize），这与 HTTP/2 的多路复用是两回事。

## Links

- [HTTP](/docs/CS/CN/nginx/HTTP.md)
- [config（server/location 匹配）](/docs/CS/CN/nginx/config.md)
- [buffer（buf/chain I/O 模型）](/docs/CS/CN/nginx/buffer.md)
- [nginx](/docs/CS/CN/nginx/nginx.md)

## References

- [ngx_http_parse.c (1.31.6)](https://github.com/nginx/nginx/blob/branches/stable-1.28/src/http/ngx_http_parse.c)
- [ngx_http_request.c (1.31.6)](https://github.com/nginx/nginx/blob/branches/stable-1.28/src/http/ngx_http_request.c)
- [max_headers directive（nginx 1.31 changelog）](https://nginx.org/en/CHANGES)
