## Introduction

Go 的性能分析分两条线：**pprof** 回答"CPU/内存/锁/阻塞花在哪个调用栈上"（采样、按栈聚合），**execution trace** 回答"一个时间窗口内调度器、GC、goroutine、网络轮询发生了什么"（全事件记录）。两者都由标准库内置：`runtime/pprof` 用于工具/离线程序，`net/http/pprof` 把同一批 profile 暴露为 HTTP 端点；`runtime/trace` + `go tool trace` 负责执行追踪，1.25 起新增 `FlightRecorder` 做"只保留最近 N 秒/字节"的环形追踪。

本文以 go1.27.5 的 `runtime/pprof/pprof.go`、`net/http/pprof/pprof.go`、`runtime/trace/flightrecorder.go` 为基线。

## Profiles

`runtime/pprof.Profile` 是一组按调用栈聚合的采样数据。预定义 profile 见 `pprof.go` 注释：

```go
//	goroutine      - stack traces of all current goroutines
//	goroutineleak  - stack traces of all leaked goroutines
//	allocs         - a sampling of all past memory allocations
//	heap           - a sampling of memory allocations of live objects
//	threadcreate   - stack traces that led to the creation of new OS threads
//	block          - stack traces that led to blocking on synchronization primitives
//	mutex          - stack traces of holders of contended mutexes
```

| Profile | 采样/触发方式 | 默认视图 | 关键边界 |
| :--- | :--- | :--- | :--- |
| `cpu` | `StartCPUProfile`，约 100Hz 信号采样 | samples | 不是 `Profile`，必须用 `StartCPUProfile`/`StopCPUProfile` 流式写入；单次只能开一个 CPU profile |
| `heap` | 按分配字节采样，`MemProfileRate` 默认 512 KiB | `inuse_space` | 反映最近一次 GC 的存活对象；`?gc=1` 可先触发 GC；`-inuse_objects`/`-alloc_space` 切换视图 |
| `allocs` | 同 heap 数据，但默认展示 `alloc_space` | `alloc_space` | 包含已回收对象，用于找分配热点而非泄漏 |
| `goroutine` | 全量当前 goroutine 栈 | 按栈聚合 | `debug=1` 文本、`debug=2` 原始栈；数量大时开销明显 |
| `goroutineleak` | 1.27 预定义 profile | leaked goroutines | 抓取会触发一次辅助 GC 判定"只被自己引用、永久阻塞"的 goroutine；比全量 goroutine 噪声小；并发抓取有互斥锁 |
| `block` | 需 `runtime.SetBlockProfileRate(n)` | 阻塞时间 | 默认关闭；只在显式设置后采集，覆盖 mutex/rwmutex/WaitGroup/Cond/channel |
| `mutex` | 需 `runtime.SetMutexProfileFraction(n)` | 锁竞争时间 | 默认关闭；记录持锁者解锁位置的竞争累计时间 |
| `threadcreate` | OS 线程创建栈 | 线程数 | 排查 cgo/系统调用导致的线程暴涨；不是 goroutine 泄漏 |

补充：

- **alloc 采样**：每次分配按指数分布采样，`MemProfileRate=512*1024` 表示平均每 512KB 采一次；设 `MemProfileRate=1` 精确统计但开销极大，设 0 关闭。样本值需要按采样概率还原，`go tool pprof` 已做处理，不要手工把样本数当真实次数。
- **block/mutex 采样**：`SetBlockProfileRate(1)` 等于记录每次阻塞事件（开销大），生产一般用较大值（如 1000）或按需临时打开；`SetMutexProfileFraction(1)` 同理，`0` 关闭，`<0` 不做采样但保留计数。
- **goroutineleak**：检测逻辑在 GC 标记阶段（`runtime/mgc.go` 的 `findGoroutineLeaks`）执行：把所有 goroutine 作为根，能标记到"可能运行"的保留；剩下不可达且处于等待状态的 goroutine 标为 `_Gleaked` 并记入 profile。它会强制一次 GC 周期，且并发抓取有互斥保护（`goroutineLeakProfileLock`），不要高频轮询。
- **profile 不是只读操作**：抓 `heap` 读取最近的标记状态、抓 `goroutine` 会暂停/遍历所有 G、抓 `goroutineleak` 触发 GC；生产排障要低频、短时。

## HTTP Endpoints and Collection

`import _ "net/http/pprof"` 会在 `http.DefaultServeMux` 注册 `/debug/pprof/` 前缀的 handler；若应用使用自定义 mux，需要手工挂载 `pprof.Handler`/`pprof.Index`/`pprof.Profile`/`pprof.Symbol`/`pprof.Trace`。1.22 起所有端点只接受 GET 请求。

- 常用路径：`/debug/pprof/`（索引页）、`/debug/pprof/profile?seconds=30`（CPU）、`/debug/pprof/heap`、`/debug/pprof/allocs`、`/debug/pprof/goroutine`、`/debug/pprof/goroutineleak`、`/debug/pprof/block`、`/debug/pprof/mutex`、`/debug/pprof/threadcreate`、`/debug/pprof/cmdline`、`/debug/pprof/symbol`、`/debug/pprof/trace?seconds=5`。
- 查询参数：`debug=N` 控制文本/二进制输出；`gc=1` 让 heap 先 GC；`seconds=N` 对 allocs/block/goroutine/heap/mutex/threadcreate 返回 N 秒 delta，对 cpu/trace 表示采样时长。
- **采集方式**：

```shell
go tool pprof http://127.0.0.1:6060/debug/pprof/heap
go tool pprof -http=:8081 http://127.0.0.1:6060/debug/pprof/profile?seconds=30
go tool pprof -alloc_space http://127.0.0.1:6060/debug/pprof/allocs
go tool trace http://127.0.0.1:6060/debug/pprof/trace?seconds=5  # 直接用标准库 trace UI
```

- **安全**：pprof 端点暴露函数名、调用栈、goroutine 标签、内存分布，可能含敏感数据；生产必须绑管理端口/内网、加鉴权，不要挂到公网 `DefaultServeMux`；标签值也不要写用户标识/令牌。
- **离线程序**：用 `runtime/pprof.StartCPUProfile(f)`/`StopCPUProfile()`、`pprof.Lookup("heap").WriteTo(f, 0)`；`go test -cpuprofile cpu.prof -memprofile mem.prof -bench .` 是基准测试标准做法。

## Reading Profiles with go tool pprof

常用子命令与参数：

| 命令/参数 | 用途 |
| :--- | :--- |
| `top` / `top -cum` | 按 flat（函数自身）或 cum（含被调）排序热点 |
| `list Func` | 显示函数源码级每行开销（需要源码路径可读，构建用 `-trimpath` 时可在本地对应路径打开） |
| `web` | 生成调用图并用浏览器打开（需要 graphviz） |
| `peek Func` | 查看调用 Func 的上游与下游 |
| `traces` | 列出具体采样点/调用链 |
| `-http=:8081` | 启动带火焰图/调用图/源码视图的 Web UI |
| `-diff_base base.prof` | 与基线的差分，定位回归/优化效果 |
| `-focus=`/`-ignore=`/`-hide=` | 按包/函数正则过滤 |
| `-sample_index=alloc_objects` | 切换采样维度（space/objects/inuse_space/inuse_objects） |

解读要点：

- **CPU profile 看 `flat` 与调用栈**：热点函数自身耗 CPU 高先优化算法/序列化/锁；`cum` 高但 `flat` 低说明它在调用很重的下游。Goroutine 被阻塞、sleep、等待 I/O 的时间不计入 CPU profile，要用 trace/block/mutex。
- **heap 看 `inuse_space` 找泄漏、`alloc_space` 找分配率**：泄漏关注存活对象随时间的增量（抓两个时间点的 heap 做 diff），分配热点关注 `alloc_space`/`alloc_objects`；注意 `sync.Pool` 缓存的对象会显示在 `inuse_space`，但会被 GC 回收，不是泄漏。
- **goroutine profile 看数量与等待原因**：按栈聚合后同一栈大量 goroutine 通常是泄漏点（如全部卡在某 channel 接收）；结合 `goroutineleak` 过滤掉正常常驻 goroutine 更直接。
- **block/mutex 看累计时间**：只能说明竞争存在，不能直接等于业务延迟；与 CPU profile 和 trace 联合看。
- **标签（labels）**：`pprof.WithLabels(ctx, pprof.Labels("route", "/x"))` 把标签绑到 ctx，`pprof.Do(ctx, labels, fn)` 在 fn 执行期间给当前 goroutine 打标签，profile 可按标签聚合；`pprof.SetGoroutineLabels(ctx)` 绑定到整个 goroutine。标签值不要放高基数/敏感信息（每个标签组合会生成独立 profile 条目，导致 OOM）。
- **性能分析精度**：CPU 采样频率约 100Hz，短函数可能采不到；benchmark 用 `-benchtime=2s -count=5` 增强统计；线上短时抓 30s 起步。

## Execution Trace and FlightRecorder

`runtime/trace` 记录事件级别的时间线，`go tool trace trace.out` 打开浏览器 UI（查看 goroutine 分析、调度延迟、GC 阶段、syscall、block、mutex、网络轮询）。与 pprof 的分工：

| 问题 | 用 pprof | 用 trace |
| :--- | :--- | :--- |
| 哪个函数 CPU 占比高 | 是 | 辅助 |
| 为什么延迟高但没有 CPU 热点 | 不够 | 是（看 goroutine 等待/调度/GC assist） |
| GC 何时开始结束、是否 assist 拖慢 | 指标够看趋势 | 是（精确时间线） |
| 内存泄漏 | heap profile | 否 |
| 单请求跨 goroutine 的因果 | 标签可辅助 | `trace.WithRegion`/task 可串起来 |

- **采集**：`trace.Start(w)`/`trace.Stop()`（单次只能一个）；`net/http` 的 `/debug/pprof/trace?seconds=N`；`go test -trace trace.out`；开销显著（尤其高 goroutine 数/高分配率），生产按需短时抓，别常态打开。
- **FlightRecorder（1.25 转正）**：环形缓冲保留"最近"的 trace，适合线上偶发问题发生后回放。`trace.NewFlightRecorder(trace.FlightRecorderConfig{MaxBytes, MinAge})` 创建；默认 `MaxBytes=10 MiB`、`MinAge=10s`；`Start()` 启动、`SetSwitch(true)`/`Stop()` 控制、`WriteTo(w)` 导出当前窗口。同一程序同一时刻只允许一个 FlightRecorder 活跃，但可与普通 `trace.Start` 同时运行。
- **业务埋点**：`trace.WithRegion(ctx, "phase", fn)` 给执行追踪加命名区间；`trace.NewTask`/`task.End` 把跨 goroutine 的处理串成一个 task（1.21+）；`trace.Log` 写自定义事件（旧 API 在 1.22 后推荐用 `Logf`/`WithRegion`）。标签同样不要放敏感值。
- trace 文件是二进制格式，最终要 `go tool trace` 或 `go tool pprof -trace` 分析；`go tool trace -d=1` 有调试输出。

## Production Checklist

- [ ] 平时开启 `runtime/metrics` 周期采集，pprof 常关或只暴露受限端点；
- [ ] 排障按症状选 profile：CPU 高 → CPU profile；内存涨 → heap（inuse + alloc diff）；goroutine 涨 → goroutine/`goroutineleak`；延迟抖动 → trace/block/mutex；
- [ ] 生产 pprof 端点独立端口 + 鉴权/ACL，不进入公网 `DefaultServeMux`；trace/profile 抓取时长不超过 30s，避免高开销；
- [ ] `GODEBUG=gctrace=1`、`schedtrace`、`allocfreetrace` 仅临时使用；
- [ ] 标签低基数、无敏感信息；构建保留符号或用 `-ldflags` 时确认 pprof 符号可解析（`-s -w` 影响源码行与函数名）；
- [ ] 建立性能基线：benchmark 用 `B.Loop` + `-benchmem`，发布前后用 `pprof -diff_base` 对比；
- [ ] 线上保留可用 trace FlightRecorder 开关或按需触发点，便于偶发延迟取证。

## Version Notes

| 版本 | pprof/trace 相关变化 |
| :--- | :--- |
| Go 1.21 | `runtime/pprof` 标签/`Do` 成熟；trace task/region；`slog` 引入 |
| Go 1.22 | `net/http/pprof` 仅接受 GET；trace 事件格式更新、`Logf` 替代旧 API |
| Go 1.23 | `iter` 与 range-over-func 影响 profile 栈名；timer 重写影响 trace 中 timer 事件 |
| Go 1.24 | `B.Loop` 让 benchmark profile 更稳定；`weak`/`AddCleanup` 减少 finalizer 噪声 |
| Go 1.25 | `runtime/trace.FlightRecorder` 转正（默认 10MiB/10s 窗口）；`testing/synctest` 转正 |
| Go 1.26 | Green Tea GC 改变 GC trace 与 CPU/alloc 热点表现 |
| Go 1.27 | 标准 profile 列表含 `goroutineleak`（触发辅助 GC 判定，并发抓取有互斥保护）；`json/v2` 影响 CPU/alloc 热点分布 |

## Links

- [Go 语言总览](/docs/CS/Go/Go.md)
- [Testing](/docs/CS/Go/Engineering/Testing.md)
- [Production](/docs/CS/Go/Engineering/Production.md)
- [Security](/docs/CS/Go/Engineering/Security.md)
- [GMM](/docs/CS/Go/Runtime/GMM.md)
- [GC](/docs/CS/Go/Runtime/GC.md)

## References

1. [Go 1.27.5 源码：runtime/pprof/pprof.go](https://github.com/golang/go/blob/go1.27.5/src/runtime/pprof/pprof.go)
2. [Go 1.27.5 源码：net/http/pprof/pprof.go](https://github.com/golang/go/blob/go1.27.5/src/net/http/pprof/pprof.go)
3. [Go 1.27.5 源码：runtime/trace/flightrecorder.go](https://github.com/golang/go/blob/go1.27.5/src/runtime/trace/flightrecorder.go)
4. [Go Diagnostics](https://go.dev/doc/diagnostics)
5. [Profiling Go Programs](https://go.dev/blog/pprof)
6. [Go Execution Tracer](https://go.dev/doc/execution-tracer)
7. [Go 1.25 Release Notes](https://go.dev/doc/go1.25)
8. [Go 1.27 Release Notes](https://go.dev/doc/go1.27)