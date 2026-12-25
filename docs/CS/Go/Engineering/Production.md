## Introduction

Go 服务上线后最常见的问题不是语法错误，而是运行环境与语言运行时假设不一致：容器 CPU 限额与 `GOMAXPROCS`、内存上限与 `GOMEMLIMIT`/OOM、优雅退出与在途请求、镜像构建（静态链接 vs cgo）、观测端口暴露与排障取证。本文把这些生产口径集中到一处，给出默认值、版本行为与排障顺序；原理细节分别指向 [GMM](/docs/CS/Go/Runtime/GMM.md)、[memory](/docs/CS/Go/Runtime/memory.md)、[GC](/docs/CS/Go/Runtime/GC.md)、[netpoller](/docs/CS/Go/Runtime/netpoller.md)、[Testing](/docs/CS/Go/Engineering/Testing.md) 与 [pprof](/docs/CS/Go/Engineering/pprof.md)。

## Container CPU and GOMAXPROCS

从 Go 1.25 起，运行时默认读取 cgroup CPU 限制并对齐到 `GOMAXPROCS`：

- 取值顺序为逻辑 CPU 数、CPU 亲和性掩码、cgroup CPU quota/period 三者的最小值，向上取整，最小为 2；cgroup v1/v2 均支持；当 `go.mod` 的语言版本 ≤ 1.24 时该自动行为默认关闭以保持兼容，≥ 1.25 默认开启（`GODEBUG=containermaxprocs=0` 可关闭）。
- 运行中 cgroup quota 变化时，`sysmon` 每秒检查一次并调用 `sysmonUpdateGOMAXPROCS` 动态调整（内部通过 STW + `updateMaxProcsGoroutine` 完成）；因此不必再依赖第三方 automaxprocs。
- 手动调用 `runtime.GOMAXPROCS(n)` 会把 `customGOMAXPROCS` 置为 true，从此关闭自动更新；需要恢复自动更新时调用 `runtime.SetDefaultGOMAXPROCS()`（1.25）。
- 容器里仍要显式设置 CPU requests/limits，并确认 Go 版本与 `go.mod` 的 `go` 行：旧 `go` 行会导致自动行为不生效；排查时用 `GODEBUG=updatemaxprocs=1` 观察变更日志，或读 `runtime/metrics` 的 `/sched/gomaxprocs:threads`。

经验值：CPU 密集型服务让 `GOMAXPROCS` 接近实际可用核数；大量网络 I/O 的服务可略高，但不要让 `GOMAXPROCS` 远超配额导致线程/GC 争用。不要把它设得低于 2，除非有明确测试依据。

## Memory, GC, and OOM

### 可调项与默认行为

| 变量/接口 | 作用 | 生产建议 |
| :--- | :--- | :--- |
| `GOMEMLIMIT` / `debug.SetMemoryLimit` | 软上限：GC 在堆接近该值时更积极，但 Go 仍可能超出并 OOM | 设为容器内存限制的 ~80–90%，留出栈、cgo、非 Go 内存与内核页缓存余量；它不是硬限制 |
| `GOGC` | 默认 100，堆增长到上次存活堆的 2 倍触发 GC | 与 `GOMEMLIMIT` 配合；延迟敏感服务可调低 GOGC（如 50）换 CPU，吞吐型可调高并观察延迟 |
| `GOMAXPROCS` | P 数量，影响 GC 并发标记与分配的并行度 | 跟随容器 CPU，见上节；避免手动写死与配额脱节 |
| `GODEBUG=madvdontneed=1` | 控制 `madvise(MADV_DONTNEED)` 归还物理内存的时机 | 依赖具体内核行为，升级前在测试环境验证 RSS 曲线，不要作为默认调参 |
| `GOTRACEBACK` | panic/fatal 时的栈输出级别 | 默认 `single`；需要 core dump 用 `crash`，但注意内存中的敏感数据 |
| `GOTMPDIR`/`TMPDIR` | 编译与临时目录 | 容器只读根文件系统时要挂载可写临时目录，并给足空间 |

Go 1.26 起 Green Tea GC 默认启用（小对象标记更缓存友好），1.27 继续沿用；这通常降低 GC CPU，但内存回收节奏可能变化，升级大版本后应重跑负载测试看 RSS 与延迟曲线，不要只凭旧容量规划。

### 常见内存问题

- **堆与 RSS 差距大**：堆已回收但 RSS 没降，可能是 `MADV_FREE`/延迟归还、cgo 分配、`sync.Pool` 缓存、或大量 goroutine 栈；用 `runtime/metrics` 的 `/memory/classes/*` 拆分（heap、stacks、other、os/kernel 等），不要只看 `HeapAlloc`。
- **OOMKilled（exit 137）**：先看容器 limit 与 `GOMEMLIMIT` 是否匹配；再看突发大分配（大切片/大 map/字符串拼接/JSON 解码整包）、goroutine 泄漏、未关闭的 `http.Response.Body`、`time.After` 循环；pprof heap 与 `runtime/metrics` 的 `/gc/heap/live:bytes` 对比。
- **泄漏排查**：1.27 起 `goroutineleak` profile 转正，可直接通过 `pprof.Lookup("goroutineleak")` 或 `/debug/pprof/goroutineleak` 查看被运行时判定为永久阻塞的 goroutine（1.26 为实验特性 `GOEXPERIMENT=goroutineleakprofile`）；它比全量 goroutine profile 噪声小，适合常驻抓取。
- **GOGC 调参**：用 `debug.SetGCPercent` 动态调整前先确认不是内存泄漏；`GOMEMLIMIT` 生效时 GC 会更激进，CPU 上升是预期代价，需同时监控 GC CPU 占比。

## Build, Image, and Runtime Environment

- **静态二进制**：`CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o app .` 生成无 libc 依赖的静态可执行文件，适合 `scratch`/`distroless/static` 极小镜像；但会失去 cgo、部分 DNS 解析（纯 Go 解析器行为与 libc 不同）与 `user.Current` 等依赖 libc 的功能。
- **需要 cgo 时**：使用 alpine/glibc 兼容基础镜像，注意 musl 与 glibc 差异；交叉编译要配好 C 工具链；`-ldflags "-linkmode=external"` 与外部链接条件见 [Linker](/docs/CS/Go/Toolchain/Linker.md)。动态链接时镜像里要带对应 `libc` 与 CA 证书。
- **镜像内容**：只拷贝二进制与必要配置/证书（`ca-certificates`），不要 `COPY . .`；多阶段构建在 builder 阶段下载依赖，`go mod download` 单独一层利用缓存；镜像里不带源码、测试、`.git` 与编译器。
- **非 root 运行**：镜像设 `USER`、只读根文件系统（需要写入的目录挂空卷或 `emptyDir`）、去掉 `CAP_SYS_ADMIN` 等能力；Go 二进制本身不需要特权。
- **时区与证书**：`scratch` 镜像没有 `/usr/share/zoneinfo` 与 CA 证书，需要 `/etc/ssl/certs/ca-certificates.crt`（或 `GODEBUG=x509usefallbackroots=1` 使用内嵌回退根）；时间日志统一 UTC 或挂载 tzdata。
- **信号与入口**：PID 1 要正确处理 `SIGTERM`；Go 运行时默认对 `SIGTERM` 终止进程，业务要 `signal.NotifyContext(context.Background(), syscall.SIGTERM, syscall.SIGINT)` 触发优雅退出，退出码 0/1 明确，便于 K8s 重启策略判断。

## Graceful Shutdown

典型关闭顺序（HTTP 服务）：

1. 收到 `SIGTERM`/`SIGINT` → 取消根 context，停止接受新请求（`Server.Shutdown(ctx)` 关闭 listener、空闲连接，等待活动请求完成；`Shutdown` 不等待 hijack 的 WebSocket/SSE 长连接，需要业务自己关闭并等待）。
2. 给 `Shutdown` 一个略小于 K8s `terminationGracePeriodSeconds` 的超时；超时后 `Close()` 强关，记日志与指标。
3. 关闭依赖资源：数据库连接、消息队列消费者先停止拉取并处理完在途消息、flush 日志/指标/追踪 exporter；后台 goroutine 通过 `sync.WaitGroup` 等待退出，避免进程退出截断数据。
4. K8s 中配合 `preStop` sleep 与 readiness 探针：先让 Service 摘流量，再发 `Shutdown`，避免新请求打到正在关闭的 Pod。

注意：`Server.Shutdown` 只等"活动连接变空闲"；如果 handler 卡在无超时的下游调用上，`Shutdown` 会等到超时。因此 handler 内所有 I/O 都要受请求 context 约束（`r.Context()` 或派生 deadline），下游客户端要设置超时。

## Health Checks, Timeouts, and Limits

- **探针**：`/livez` 只回答"进程是否活着且未死锁"，不检查下游依赖；`/readyz` 检查关键依赖与是否在关闭中。探针端点不要做重操作，设短超时，避免探针本身拖垮服务。
- **超时分层**：客户端超时 < 服务端处理超时 < 网关/负载均衡超时；每一层都显式设置，避免默认 0（永不超时）。`http.Server` 的 `ReadHeaderTimeout`、`ReadTimeout`、`WriteTimeout`、`IdleTimeout` 与下游 `http.Client.Timeout`、`context.WithTimeout` 要一起看。
- **并发与队列**：用带缓冲的 semaphore/worker pool 限制同时处理数，配合 `http.MaxBytesReader` 限制请求体；队列满时快速失败（429/503）而不是无限堆积 goroutine。
- **资源上限**：容器 CPU/memory limit、文件描述符 `ulimit -n`、`net.core.somaxconn` 与 Go 监听队列、`GOMAXPROCS`/`GOMEMLIMIT` 要一致；容器内 `nproc` 可能显示宿主机核数，需以 cgroup 为准（1.25+ 运行时已自动感知）。

## Observability Endpoints

- 指标：`runtime/metrics` 是稳定的程序化接口，常用指标包括 `/sched/goroutines:goroutines`、`/sched/gomaxprocs:threads`、`/memory/classes/heap/objects:bytes`、`/memory/classes/heap/unused:bytes`、`/gc/cycles/total:gc-cycles`、`/gc/heap/live:bytes`；用 Prometheus exporter 周期性读取，不要每次请求现算。
- pprof 与 trace：`net/http/pprof` 与 `runtime/trace` 只在管理端口开启，加鉴权与网络隔离；CPU profile 默认采样 100Hz、持续期间有开销，trace 抓取会显著增加开销，生产按需短时开启；`GODEBUG=gctrace=1` 与 `schedtrace` 只用于临时排障，不要长期打开。
- 日志：结构化 `log/slog` + 请求 ID/trace ID；日志级别可动态调整（`slog.LevelVar`），避免为了排障重启；日志输出到 stdout 由平台采集，避免应用自己滚动文件。
- 就绪与启动：启动时不要立即接流量，完成依赖初始化与预热后再置 ready；滚动发布设置 `minReadySeconds`，容器 `startupProbe` 覆盖冷启动时间。

## Production Checklist

- [ ] `GOMAXPROCS` 与容器 CPU limit 匹配（1.25+ 自动，旧版本/自定义情况已验证）；未在代码里无条件写死 `runtime.GOMAXPROCS`
- [ ] 设置 `GOMEMLIMIT`（或确认无 OOM 风险），监控 GC 周期、堆存活字节、RSS 与容器内存使用率
- [ ] 所有 HTTP 服务端与客户端超时已设置；关闭时 `Shutdown` 等待在途请求，长连接/消费者自行退出
- [ ] 镜像最小化、非 root、只读根文件系统；`scratch` 镜像补齐 CA 证书与时区（如需）
- [ ] `livez`/`readyz` 语义正确，探针不依赖重操作；关闭期间 readiness 先失败
- [ ] 请求体/头部/并发/队列有上限；慢连接与慢下游不会耗尽 goroutine/连接池
- [ ] pprof/trace/metrics 端口与鉴权隔离；`GODEBUG`、`GOTRACEBACK` 等运行参数有记录
- [ ] 压测覆盖升级后的 Go 版本（尤其 GC 默认变化如 Green Tea）与真实 cgroup 限额
- [ ] 发布可回滚；`go version -m` 能核对线上二进制的工具链与依赖版本

## Version Notes

| 版本 | 生产相关变化 |
| :--- | :--- |
| Go 1.21 | `GOTOOLCHAIN` 自动工具链；`slog`；`GOMEMLIMIT` 已稳定 |
| Go 1.22 | 循环变量语义变化；`net/http` 路由增强 |
| Go 1.23 | timer 可被 GC 回收；`unique` 包降低字符串/对象重复内存 |
| Go 1.24 | `weak` 包、`runtime.AddCleanup`；`go get -tool` 固定工具版本 |
| Go 1.25 | 容器感知 `GOMAXPROCS` 自动设置与动态更新；`SetDefaultGOMAXPROCS`；`synctest` 转正；trace FlightRecorder |
| Go 1.26 | Green Tea GC 默认；64 位堆基址随机化；`goroutineleak` profile 实验 |
| Go 1.27 | `goroutineleak` profile 转正；`json/v2` 转正（注意 v1 底层变化对 CPU/内存与错误处理的影响）；`traceback` 带 goroutine labels |

## Links

- [Go 语言总览](/docs/CS/Go/Go.md)
- [GMM](/docs/CS/Go/Runtime/GMM.md)
- [memory](/docs/CS/Go/Runtime/memory.md)
- [GC](/docs/CS/Go/Runtime/GC.md)
- [Testing](/docs/CS/Go/Engineering/Testing.md)

## References

1. [Go 1.25 Release Notes: Container-aware GOMAXPROCS](https://go.dev/doc/go1.25)
2. [Go 1.27 Release Notes](https://go.dev/doc/go1.27)
3. [A Guide to the Go Garbage Collector](https://go.dev/doc/gc-guide)
4. [runtime/metrics documentation](https://pkg.go.dev/runtime/metrics)
5. [Diagnostics documentation](https://go.dev/doc/diagnostics)