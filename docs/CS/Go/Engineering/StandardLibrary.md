## Introduction

Go 的"标准库骨架"决定了大多数服务不需要第三方框架就能写出来：`net/http` 做服务端与客户端，`context` 管取消与超时，`encoding/json` 做序列化，`log/slog` 做结构化日志，`database/sql` 管连接池，`crypto/*` 提供密码学原语。同时，标准库在 1.21–1.27 经历了几次会改变默认语义的升级（`slog`、`slices`/`maps`/`iter`、`json/v2` 转正、`os.Root`、`synctest`、`crypto/mldsa`）。

本文按"稳定接口面 + 容易踩坑的边界"梳理标准库，不重复各专题分册的源码细节；并发原语见 [Concurrency](/docs/CS/Go/Concurrency/Concurrency.md)，测试与剖析见 [Testing](/docs/CS/Go/Engineering/Testing.md)、[pprof](/docs/CS/Go/Engineering/pprof.md)，安全口径见 [Security](/docs/CS/Go/Engineering/Security.md)，工具链见 [compile](/docs/CS/Go/Toolchain/compile.md) 与 [Module](/docs/CS/Go/Toolchain/Module.md)。

## Package Map

| 领域 | 核心包 | 机制与边界 |
| :--- | :--- | :--- |
| 字节与文本 | `bytes`、`strings`、`strconv`、`unicode/utf8`、`bufio`、`text/template` | 字符串不可变、切片共享底层数组；`strings.Builder` 避免反复拼接；`bufio.Scanner` 默认 token 上限 64KB；模板输出 HTML 必须用 `html/template` |
| I/O 抽象 | `io`、`io/fs`、`os`、`path/filepath` | `io.Reader`/`Writer` 是组合边界；`io.Copy` 有 `WriterTo`/`ReaderFrom` 快路径；`os.Root`（1.24）限制文件访问在目录树内；`filepath.Clean` 不是安全边界 |
| 网络 | `net`、`net/netip`、`net/http`、`net/url`、`net/http/httputil` | `netip.Addr` 值类型、可比较、无分配；`http.Server` 必须设超时；`http.Client` 默认无超时；`http.Server.Shutdown` 不等待 hijack 连接 |
| 序列化 | `encoding/json/v2`（1.27 转正）、`encoding/json/jsontext`、`encoding/json`（v1 兼容层）、`encoding/xml`、`encoding/gob` | 1.27 起 v1 底层用 v2 实现；v2 默认拒绝非法 UTF-8 与重复键；对外输入要限制大小与深度，不信任解析器兜底 |
| 日志 | `log`、`log/slog`（1.21） | `slog` 支持结构化 key-value、`Handler` 分级与 `With` 派生；生产用 JSON/Text handler，避免把敏感字段写入日志 |
| 时间与取消 | `time`、`context` | `time.Timer`/`Ticker` 走 runtime 每 P 堆（见 [timer](/docs/CS/Go/Runtime/timer.md)）；`context` 只传递取消/截止时间/少量请求域值，不传业务参数 |
| 并发与同步 | `sync`、`sync/atomic`、`context`、`testing/synctest` | `sync.Map` 读多写少专用；`atomic` 建议用 1.19 类型化 API；`synctest` 用虚拟时间测并发超时 |
| 泛型集合 | `slices`、`maps`、`cmp`、`iter`（1.23） | `slices.SortFunc` 要求严格弱序；`maps.Keys` 返回迭代器；`iter.Seq`/`Seq2` 是范围循环协议 |
| 数据库 | `database/sql` + 驱动 | `sql.DB` 是连接池不是连接；`Rows` 必须关闭；`context` 传给 `QueryContext`/`ExecContext`；事务要显式 `Commit`/`Rollback` |
| 错误与格式化 | `errors`、`fmt`、`runtime` | `errors.Is`/`As` 走包装树；1.26 起 `errors.AsType` 泛型版本；`fmt.Errorf` 多 `%w` 构造错误树；panic 只在真正坏状态使用 |
| 密码学 | `crypto/tls`、`crypto/x509`、`crypto/rand`、`crypto/fips140`、`crypto/mldsa`（1.27） | 不自行实现算法；TLS 默认最低 1.2；FIPS 140-3 由 `GODEBUG=fips140` 与 `GOFIPS140` 控制；`crypto/rand` 才是密码学安全随机源 |
| 运行时接口 | `runtime`、`runtime/debug`、`runtime/metrics`、`runtime/pprof`、`runtime/trace` | `debug.ReadBuildInfo` 读构建信息；`runtime/metrics` 取精确命名指标；pprof/trace 端点不要直接暴露公网 |
| 反射与底层 | `reflect`、`unsafe`、`syscall` | `reflect` 动态调用有分配/间接开销；`unsafe` 规则见 [Pointer](/docs/CS/Go/Language/Pointer.md)；`syscall` 优先用 `golang.org/x/sys/unix` |

## HTTP Server and Client

`net/http` 是 Go 服务最常直接使用的标准库组件，默认值偏"安全但保守"：

- **服务端超时**：`http.Server` 的 `ReadHeaderTimeout`、`ReadTimeout`、`WriteTimeout`、`IdleTimeout` 默认都是 0（不超时）；公网服务必须显式设置，防止慢连接占用 goroutine 与连接槽。
- **请求体与头部限制**：`MaxHeaderBytes` 限制请求头；默认没有请求体大小上限，使用 `http.MaxBytesReader(w, r.Body, n)` 或 `io.LimitReader`。
- **客户端超时**：`http.Client` 默认 `Timeout == 0`（不超时）；使用 `Client{Timeout: ...}` 或带 deadline 的 `context`。`DefaultTransport` 会复用连接，自定义 `Transport` 时要设置 `MaxIdleConns`/`IdleConnTimeout`/`TLSClientConfig`。
- **路由**：1.22 起 `ServeMux` 支持方法通配符与路径通配符（`GET /users/{id}`），不再必须依赖第三方路由；但中间件组合仍需自己包 `Handler`。
- **优雅退出**：`Server.Shutdown(ctx)` 关闭监听器、关闭空闲连接并等待活动连接变空闲；它**不等待**被 hijack 的连接（WebSocket 等），这些连接要自行关闭并等待；`Close()` 直接强关。
- **不要直接使用 `http.DefaultServeMux`**：默认 mux 会被所有 import 的包注册 handler，生产建议新建 `ServeMux` 并显式挂载。

## JSON: v1, v2, and jsontext

Go 1.27 是 JSON 生态的分水岭：

- `encoding/json/v2` 与 `encoding/json/jsontext` 正式转正；v2 默认更严格：拒绝非法 UTF-8、拒绝对象中的重复键、区分 `null` 与缺失字段的语义、支持流式 token 处理；可配置 `Options` 放宽部分行为。
- `encoding/json`（v1）保持原有 API 与宽松语义，但底层实现已切换为 v2；错误文案与部分边界行为可能变化，`GOEXPERIMENT=nojsonv2` 可临时回退用于 A/B 排查（不是长期方案）。
- 迁移建议：新代码优先使用 v2 的显式选项（`jsonv2.With...` 或 `jsontext` 流式 API）；存量 v1 代码先补测试覆盖重复键、非法 UTF-8、未知字段与 nil 切片行为，再逐步迁移；对外接口的限制（大小、深度、字段数）在解析前用 `io.LimitReader`/`http.MaxBytesReader` 处理。

## database/sql

`sql.DB` 是连接池，不是单个连接；它的行为由 `SetMaxOpenConns`、`SetMaxIdleConns`、`SetConnMaxLifetime`、`SetConnMaxIdleTime` 控制：

- `Query`/`QueryRow` 使用 `QueryContext`/`QueryRowContext` 把请求 deadline 传到驱动；`Rows` 必须 `defer rows.Close()`，否则连接不能归还；
- `BeginTx(ctx, opts)` 开启事务，失败路径必须 `Rollback`（`defer` 配合提交后置标志）；长事务会占住连接并阻塞 `SetMaxOpenConns` 限额下的其它请求；
- `Prepare`/`Stmt` 由驱动决定是否真正预编译，连接池下 `Stmt` 会绑定到连接，长期缓存要谨慎；
- 驱动实现差异大，`sql.Null*`、`sql.Scanner`、`driver.Valuer` 的类型映射要在集成测试里验证；
- 连接泄漏的典型原因是 `Rows` 未关闭、事务未提交/回滚、`Ping` 循环占满池；用 `DB.Stats()` 观察 `InUse`/`Idle`/`WaitCount`。

## log/slog and Structured Logging

`log/slog`（1.21）提供结构化日志的稳定 API：

```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelInfo}))
logger.Info("request finished", "method", r.Method, "path", r.URL.Path, "status", code, "cost_ms", ms)
```

边界：`slog` 本身不做采样/脱敏/异步写入，生产要自备 Handler 包装（脱敏、限流、trace id 注入）；日志中不要输出完整 token、密钥、Cookie 与个人敏感数据；`slog.Default()` 是全局 logger，库代码应接收 `*slog.Logger` 参数或使用 `slog.FromContext` 派生，不要直接依赖全局状态。

## os.Root and File Boundaries

Go 1.24 引入的 `os.Root` 把文件操作限制在某个目录树内：

- `root, err := os.OpenRoot(dir)` 后，所有 `root.Open`/`Create`/`Mkdir`/`Remove`/`Rename` 都以该目录为根，路径里出现逃出根目录的 `..`、指向根外的绝对/相对符号链接会被拒绝；
- 它适合下载/解压/模板读取等"只能碰指定目录"的场景，但不阻止挂载点、bind mount、`/proc` 特殊文件与设备文件；Unix 上 `Chmod`/`Chown`/`Chtimes` 仍存在 TOCTOU；`GOOS=js`/`wasip1` 支持有限；
- 文件名清洗不能只靠 `filepath.Clean` 或 `strings.ReplaceAll("..")`；先做白名单/字符校验，再用 `os.Root` 作为第二道边界，并限制文件大小与数量。

## Errors, Context, and Time

- `errors`：`errors.New`/`fmt.Errorf` 创建错误，`%w` 包装单个错误（1.20 起可多个 `%w` 生成 `Unwrap() []error`），`errors.Join` 合并多个错误；`errors.Is`/`As` 会递归遍历错误树；1.26 起提供泛型版本 `errors.AsType[E error]`，省去目标指针；`%w` 的操作数必须是实现了 error 的值且避免包装 typed nil。
- `context`：`context.WithCancel`/`WithTimeout`/`WithDeadline` 返回的 `cancel` 必须调用（`go vet` 的 lostcancel 会检查）；1.21 起 `context.WithoutCancel`/`WithCancelCause`/`AfterFunc` 可用于"保留值但脱离父级取消"；不要把 `context.Context` 存进结构体或当参数传递业务数据，值只放请求域元数据。
- `time`：`time.Now` 含单调时钟读数，`Sub`/`Since` 用单调部分；序列化/日志外传时用 `UTC()` 并明确格式；`time.After` 循环改用 `Timer.Reset`；`time.Tick` 在长期服务中应显式 `NewTicker` + `Stop`（1.23 起 timer 可被 GC 回收，但触发逻辑仍需停止）。

## Version Notes

| 版本 | 标准库相关变化 |
| :--- | :--- |
| Go 1.21 | `log/slog`、`slices`、`maps`、`cmp` 进入标准库；`min`/`max`/`clear`；`context.WithoutCancel`/`AfterFunc`；`runtime.Pinner` |
| Go 1.22 | `net/http.ServeMux` 方法/通配符路由；`math/rand/v2`；循环变量每轮新建 |
| Go 1.23 | `iter` 与 range-over-func；`unique` 包；timer 实现重写 |
| Go 1.24 | `os.Root`；`weak` 包；`testing.B.Loop`；`sync.Map` 新实现；FIPS 140-3 模式；`runtime.AddCleanup` |
| Go 1.25 | `testing/synctest` 转正；`sync.WaitGroup.Go`；`runtime/trace` FlightRecorder |
| Go 1.26 | `new(expr)`、自引用泛型约束；`errors.AsType`；Green Tea GC 默认；`goroutineleak` profile 实验 |
| Go 1.27 | `encoding/json/v2` 与 `jsontext` 转正，v1 底层使用 v2；`crypto/mldsa`；`uuid` 包；`goroutineleak` profile 转正；traceback 带 goroutine labels |

## Links

- [Go 语言总览](/docs/CS/Go/Go.md)
- [Security](/docs/CS/Go/Engineering/Security.md)
- [Testing](/docs/CS/Go/Engineering/Testing.md)
- [Module](/docs/CS/Go/Toolchain/Module.md)
- [Errors](/docs/CS/Go/Language/Errors.md)

## References

1. [Go Standard Library Documentation](https://pkg.go.dev/std)
2. [Go 1.27 Release Notes](https://go.dev/doc/go1.27)
3. [Go 1.24 Release Notes](https://go.dev/doc/go1.24)
4. [Go 1.21 Release Notes](https://go.dev/doc/go1.21)
5. [Go blog: Structured logging with slog](https://go.dev/blog/slog)