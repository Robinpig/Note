## Introduction

`testing` 包与 `go test` 命令共同构成 Go 的内建测试框架：单元测试、表驱动子测试、基准测试（1.24 起推荐 `B.Loop`）、模糊测试（1.18+，1.26 起支持 `new(expr)` 与自引用约束的语料写法）、并发虚拟时间测试（1.25 `testing/synctest` 转正）以及覆盖率、竞态检测。1.27 起 `go test` 默认会跑 `stdversion` vet 检查，旧 `go.mod` 使用新 API 会被直接指出。

本文以 go1.27.5 的 `testing`、`testing/synctest`、`runtime/pprof` 源码与 `go test` 行为为基线。性能剖析细节见 [pprof](/docs/CS/Go/Engineering/pprof.md)，命令与工具链见 [Tool](/docs/CS/Go/Toolchain/Tool.md)。

## Test Functions and Subtests

- 测试函数签名：`func TestXxx(t *testing.T)`、`func BenchmarkXxx(b *testing.B)`、`func FuzzXxx(f *testing.F)`、`func ExampleXxx()`；首字母大写，`Xxx` 不以小写字母开头。
- `t.Errorf`/`t.Fatalf`：记录失败；`Fatalf` 立即 `runtime.Goexit` 终止当前测试 goroutine（已注册的 `Cleanup` 会执行）。`t.Log` 仅在 `-v` 或失败时输出。
- `t.Run(name, fn)` 创建子测试：可单独用 `-run TestX/-run` 过滤；子测试默认按顺序执行，`t.Parallel()` 声明可并行且会等到父测试返回后再并发执行；并行子测试里共享循环变量必须每轮复制（Go 1.22 起 `go.mod` 的 `go` 行 ≥ 1.22 时循环变量每轮新建）。
- `t.Helper()`：把辅助函数标记为测试 helper，失败位置报告到调用方；封装断言库时每个 helper 都要调用。
- `t.Cleanup(fn)`：按 LIFO 执行，用于关闭资源；`t.TempDir()` 自动注册清理，测试结束删除临时目录（Windows 上若仍有打开文件会失败，需先关闭）。
- `t.Setenv(k, v)`：自动恢复环境变量，且该测试不能并行；`t.Chdir(dir)`（1.24）自动恢复工作目录并禁止并行；二者都适合构造隔离环境。
- `t.Context()`（1.24）：返回一个在测试清理函数执行前被取消的 `context.Context`；测试内启动的 goroutine/请求应使用它，以便 `Cleanup` 等待退出。
- `t.Attr(key, value)`：向测试日志输出属性（CI 系统可解析），key 不含空白、value 不含换行。
- `t.Skip`/`t.Skipf`：跳过当前测试；`testing.Short()` 配合 `go test -short` 跳过耗时集成测试。

表驱动测试模板：

```go
func TestParse(t *testing.T) {
	tests := []struct {
		name string
		in   string
		want int
	}{
		{"empty", "", 0},
		{"number", "42", 42},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			t.Parallel()
			if got := Parse(tt.in); got != tt.want {
				t.Fatalf("Parse(%q) = %d, want %d", tt.in, got, tt.want)
			}
		})
	}
}
```

`go.mod` 的 `go` 行低于 1.22 时，`tt` 在并行子测试中会被后续迭代覆盖，需要 `tt := tt`；升级模块的 `go` 行后可以去掉。

## TestMain and Integration Boundaries

`func TestMain(m *testing.M)` 接管测试生命周期：

```go
func TestMain(m *testing.M) {
	setup()
	code := m.Run()
	teardown()
	os.Exit(code)
}
```

- `TestMain` 里不要直接 `defer` 清理后 `os.Exit`（`os.Exit` 不执行 defer）；像上面一样显式调用 `teardown()`，或用 `defer` + 先保存 `code` 再返回，但 `os.Exit` 必须在最外层。
- 集成测试（数据库、外部服务）用构建标签 `//go:build integration` 隔离，默认 `go test ./...` 不编译；或检查环境变量后 `t.Skip`。构建标签在 Go 1.18 起是唯一支持的约束形式，`+build` 行已废弃。

## Benchmarks and B.Loop

Go 1.24 引入 `b.Loop()`，取代手写 `for i := 0; i < b.N; i++`。`testing/benchmark.go` 的注释：

```go
// Loop resets the benchmark timer the first time it is called in a benchmark,
// so any setup performed prior to starting the benchmark loop does not count
// toward the benchmark measurement. Likewise, when it returns false, it stops
// the timer so cleanup code is not measured.
//
// Within the body of a "for b.Loop() { ... }" loop, arguments to and
// results from function calls and assigned variables within the loop are kept
// alive, preventing the compiler from fully optimizing away the loop body.
// ...
// Prior to the introduction of Loop, benchmarks were expected to contain an
// explicit loop from 0 to b.N. Benchmarks should either use Loop or contain a
// loop to b.N, but not both.
```

好处与注意：

- **自动计时**：循环体前 setup 不计时、循环结束后 cleanup 不计时；不需要手动 `b.ResetTimer`/`b.StopTimer`。
- **防优化消除**：编译器会为循环体内调用的参数/结果插入 `runtime.KeepAlive` 语义，避免"被测函数没有副作用被整个删掉"；仍要确保输入、输出被真实使用，否则可能测出假数据。
- **只运行一次 setup**：同一 benchmark 函数在一次测量中只调用一次，而不是像旧式 `for b.N` 那样反复跑 setup/cleanup；`-benchtime` 自动调整迭代数，调用次数写入 `b.N` 供计算平均值。
- **不能混用**：要么用 `for b.Loop()`，要么手写 `for i := 0; i < b.N; i++`，不能两者同时写。
- 其他工具：`b.ReportAllocs()`/`-benchmem` 看每次分配；`b.RunParallel(func(pb *testing.PB) {...})` 测并发；`b.SetBytes(n)` 报告 MB/s；`-benchtime=1s`、`-count=5` 取稳定样本；`go test -bench . -benchmem -run '^$'` 只跑基准。

## Fuzzing

```go
func FuzzParse(f *testing.F) {
	f.Add("42") // 种子语料
	f.Fuzz(func(t *testing.T, s string) {
		got, err := Parse(s)
		if err == nil && got < 0 {
			t.Fatalf("negative result for %q", s)
		}
	})
}
```

- 种子语料来自 `testdata/fuzz/FuzzXxx/` 与 `f.Add` 调用；命中崩溃的输入会自动写入 `testdata/fuzz`，回归时由普通 `go test` 重放。
- 运行：`go test -fuzz=FuzzParse -fuzztime=30s`；默认持续到发现崩溃或超时；`-fuzzminimizetime` 控制最小化时间。不得在 `f.Fuzz` 里调用 `t.Parallel`；fuzz 目标可在多个 worker 上并行。
- 输入类型支持 string、[]byte 与若干基础数值类型；只支持可比较的 seed 参数；`f.Fuzz` 的目标函数必须只有一个 `*testing.T` 参数加若干 fuzz 参数。
- 模糊测试不是替代边界测试：为解析器、编解码、路径处理编写 fuzz 目标，同时在 seed 中覆盖空输入、超长输入、UTF-8 非法字节、嵌套深度等。

## synctest: Virtual Time and Goroutine Isolation

`testing/synctest`（1.24 实验、1.25 转正）用"bubble"隔离并发测试。`synctest.go` 顶部注释的核心规则：

```go
// Package synctest provides support for testing concurrent code.
//
// The [Test] function runs a function in an isolated "bubble".
// Any goroutines started within the bubble are also part of the bubble.
// ...
// # Time
//
// Within a bubble, the [time] package uses a fake clock.
// Each bubble has its own clock.
// The initial time is midnight UTC 2000-01-01.
//
// Time in a bubble only advances when every goroutine in the
// bubble is durably blocked.
```

- **durably blocked**：只包括 bubble 内创建的 channel 上的阻塞收发/select、`sync.Cond.Wait`、在 bubble 内 Add 过的 `sync.WaitGroup.Wait`、`time.Sleep`。`sync.Mutex` 加锁、网络/文件 I/O、系统调用**不算** durably blocked（它们可能被外部事件唤醒），因此不要在 bubble 里测试真实网络；用 fake 实现替代。
- **推进规则**：bubble 内所有 goroutine 都 durably blocked 时，若调用了 `synctest.Wait()` 则它返回；否则时钟直接跳到下一个能唤醒某个 goroutine 的时间；若没有任何可唤醒事件且根 goroutine 未退出，测试 panic（deadlock）。
- **隔离**：bubble 内创建的 channel、`time.Timer`、`time.Ticker` 带 bubble 归属，跨 bubble 操作会 panic；`sync.WaitGroup` 首次 `Add`/`Go` 时绑定 bubble，之后从外部调用是 fatal；包级变量 `var wg sync.WaitGroup` 无法绑定 bubble（要用 `var wg = new(sync.WaitGroup)`）。`runtime.AddCleanup`/`SetFinalizer` 回调在 bubble 外运行。
- 典型用法：`synctest.Test(t, func(t *testing.T) { ... })` 包裹测试体，配合 `t.Context()`、`time.Sleep`、`synctest.Wait()` 断言"超时前未触发、超时后触发"，不再真的等几秒。
- 1.25 转正后 API 稳定；1.27 沿用。用它测 `time.After`、`context.WithTimeout`、重试退避、限流器、定时清理逻辑最合适。

## Race, Coverage, and Quality Gates

- **竞态检测**：`go test -race ./...` 打开 race detector，发现数据竞争会在测试输出中报告并使测试失败；race 构建禁用 tiny allocator，内存开销与 CPU 开销显著上升，CI 单独跑一轮，不作为常规 `go test`。
- **覆盖率**：`go test -coverprofile=cover.out ./...` + `go tool cover -html=cover.out`；`-covermode=atomic` 用于 `-race` 下正确统计；覆盖率只说明语句被执行，不说明断言有效，门禁应结合关键路径评审。
- **1.27 默认 stdversion vet**：`go test` 默认运行 `stdversion` 分析，若模块声明的 `go` 版本过低却使用了新标准库 API 会报错；升级工具链时同步升级 `go.mod` 的 `go` 行，或显式调整 `-vet` 列表。
- **goroutineleak profile**：1.27 转正，测试/线上可通过 `pprof.Lookup("goroutineleak")` 或管理端口 `/debug/pprof/goroutineleak` 抓取"只被自己引用、处于永久阻塞"的 goroutine；它比 goroutine profile 噪声小。获取该 profile 会触发一次辅助 GC 来判定泄漏，不要在热路径频繁抓取。
- **测试缓存**：`go test` 缓存无副作用的包结果；改环境变量/外部文件不会自动失效，需要 `-count=1`、`-run` 变化或 `go clean -testcache`。`-shuffle=on` 打乱测试顺序可暴露隐式依赖。
- **`t.Parallel` 与全局状态**：并行测试不要改全局变量、`os.Chdir`、`t.Setenv`；共享资源用 `t.TempDir`/连接池隔离。
- **超时与 panics**：`go test -timeout=2m` 防止死锁挂死；测试里起 goroutine 要保证有退出路径，否则用 `goroutineleak` profile 或 `goleak` 类检查捕获。

## Version Notes

| 版本 | 测试相关变化 |
| :--- | :--- |
| Go 1.18 | 引入 fuzzing；`go test -fuzz`；`any`/泛型 |
| Go 1.20 | 覆盖率合并、`go test -skip`；`testing.B` 仍用 `b.N` |
| Go 1.24 | `B.Loop()`；`T.Context()`、`T.Chdir()`、`T.Attr()`；`testing/synctest` 实验；`runtime.AddCleanup` 便于测试清理 |
| Go 1.25 | `testing/synctest` 转正；`T.Output()` 等辅助完善；trace FlightRecorder |
| Go 1.26 | `new(expr)` 与自引用泛型约束可用于测试代码；`goroutineleak` profile 实验 |
| Go 1.27 | `goroutineleak` profile 转正；`go test` 默认跑 `stdversion` vet；`encoding/json/v2` 严格行为影响 JSON 测试基线 |

## Links

- [Go 语言总览](/docs/CS/Go/Go.md)
- [pprof](/docs/CS/Go/Engineering/pprof.md)
- [Tool](/docs/CS/Go/Toolchain/Tool.md)
- [RaceDetector](/docs/CS/Go/Concurrency/RaceDetector.md)
- [Production](/docs/CS/Go/Engineering/Production.md)

## References

1. [Go 1.27.5 源码：testing/synctest/synctest.go](https://github.com/golang/go/blob/go1.27.5/src/testing/synctest/synctest.go)
2. [Go 1.27.5 源码：testing/benchmark.go](https://github.com/golang/go/blob/go1.27.5/src/testing/benchmark.go)
3. [Go 1.27.5 源码：testing/testing.go](https://github.com/golang/go/blob/go1.27.5/src/testing/testing.go)
4. [Go 1.24 Release Notes](https://go.dev/doc/go1.24)
5. [Go 1.25 Release Notes](https://go.dev/doc/go1.25)
6. [Go 1.27 Release Notes](https://go.dev/doc/go1.27)
7. [Go Fuzzing](https://go.dev/doc/fuzz/)