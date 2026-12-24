## Introduction

cgo 是 Go 调用 C 代码（以及被 C 代码回调）的编译与运行时桥接层。它不是"语言内建 FFI"，而是一套由 `cgo` 命令生成 C/Go 胶水代码、再由 `runtime/cgocall.go`、汇编 `asmcgocall`、`cgocallback` 与调度器/GC 协同完成调用切换的机制。

理解 cgo 的两个视角：

- **调用视角**：Go 函数如何切换到 C 栈、C 如何回调 Go、为什么 cgo 调用期间调度器还能继续跑其他 goroutine；
- **安全视角**：Go 指针与 C 指针的边界规则（`cgocheck`、`runtime.Pinner`）、C 侧内存错误的不可见性、构建模式与链接方式的选择。

本文以 `go1.27.5` 的 `runtime/cgocall.go`、`runtime/cgo` 与 `cmd/link` 为准；`unsafe.Pointer` 自身规则见 [Pointer](/docs/CS/Go/Language/Pointer.md)，构建产物与链接见 [Linker](/docs/CS/Go/Toolchain/Linker.md)。

## Build Model

`go build` 看到 `import "C"` 时会调用 `cmd/cgo`：

1. 解析 `import "C"` 前的注释块（C 声明、宏、编译选项），生成 `_cgo_gotypes.go`、`_cgo_export.h`、`_cgo_export.c` 等胶水文件；
2. 对每个 Go 侧调用 `C.f(x)` 生成对 `_cgo_Cfunc_f`（由 C 编译器编译的包装函数）的调用，最终进入 `runtime.cgocall`；
3. 把 C 文件与生成的 Go 文件一起编译，再交给链接器；根据是否包含 cgo 对象，链接器可能选择内部链接或外部链接（通常需要系统 `gcc`/`clang`）。

环境开关与边界：

- `CGO_ENABLED=0`：禁用 cgo，`import "C"` 会编译失败或走纯 Go 构建路径；标准库的 DNS 解析、`os/user` 等会切换到纯 Go 实现，二进制通常是完全静态的。
- `CGO_ENABLED=1`：默认在有 C 工具链的平台上启用；交叉编译时需要设置对应的 `CC`/`CXX` 交叉工具链，否则只能 `CGO_ENABLED=0`。
- 构建标签 `cgo` 可用于区分 cgo 与纯 Go 实现；注意 `net` 包的解析器选择会随 `CGO_ENABLED` 与运行环境变化，行为可能不同（文件 `/etc/nsswitch.conf`、systemd 等）。
- 1.27 起 `go test` 默认执行 `stdversion` vet 检查；升级依赖时若 cgo 代码引用了较新标准库 API，需确认 `go.mod` 声明的最低 Go 版本。

## The Go → C Call Path

`runtime/cgocall.go` 顶部的注释完整概括了调用链：

```go
// To call into the C function f from Go, the cgo-generated code calls
// runtime.cgocall(_cgo_Cfunc_f, frame), where _cgo_Cfunc_f is a
// gcc-compiled function written by cgo.
//
// runtime.cgocall (below) calls entersyscall so as not to block
// other goroutines or the garbage collector, and then calls
// runtime.asmcgocall(_cgo_Cfunc_f, frame).
//
// runtime.asmcgocall (in asm_$GOARCH.s) switches to the m->g0 stack
// (assumed to be an operating system-allocated stack, so safe to run
// gcc-compiled code on) and calls _cgo_Cfunc_f(frame).
//
// _cgo_Cfunc_f invokes the actual C function f with arguments
// taken from the frame structure, records the results in the frame,
// and returns to runtime.asmcgocall.
//
// After it regains control, runtime.asmcgocall switches back to the
// original g (m->curg)'s stack and returns to runtime.cgocall.
//
// After it regains control, runtime.cgocall calls exitsyscall, which blocks
// until this m can run Go code without violating the $GOMAXPROCS limit,
// and then unlocks g from m.
```

`cgocall` 的实际实现（连续片段）：

```go
func cgocall(fn, arg unsafe.Pointer) int32 {
	if !iscgo && GOOS != "solaris" && GOOS != "illumos" && GOOS != "windows" {
		throw("cgocall unavailable")
	}

	if fn == nil {
		throw("cgocall nil")
	}

	if raceenabled {
		racereleasemerge(unsafe.Pointer(&racecgosync))
	}

	mp := getg().m
	mp.ncgocall++

	// Reset traceback.
	mp.cgoCallers[0] = 0

	// Announce we are entering a system call
	// so that the scheduler knows to create another
	// M to run goroutines while we are in the
	// foreign code.
	//
	// The call to asmcgocall is guaranteed not to
	// grow the stack and does not allocate memory,
	// so it is safe to call while "in a system call", outside
	// the $GOMAXPROCS accounting.
	//
	// fn may call back into Go code, in which case we'll exit the
	// "system call", run the Go code (which may grow the stack),
	// and then re-enter the "system call" reusing the PC and SP
	// saved by entersyscall here.
	entersyscall()

	// Tell asynchronous preemption that we're entering external
	// code. We do this after entersyscall because this may block
	// and cause an async preemption to fail, but at this point a
	// sync preemption will succeed (though this is not a matter
	// of correctness).
	osPreemptExtEnter(mp)

	mp.incgo = true
	// We use ncgo as a check during execution tracing for whether there is
	// any C on the call stack, which there will be after this point. If
	// there isn't, we can use frame pointer unwinding to collect call
	// stacks efficiently. This will be the case for the first Go-to-C call
	// on a stack, so it's preferable to update it here, after we emit a
	// trace event in entersyscall above.
	mp.ncgo++

	errno := asmcgocall(fn, arg)
```

要点解释：

- **状态切换**：`entersyscall()` 把 G 状态从 `_Grunning` 改为 `_Gsyscall`，P 进入 `_Psyscall`。此时调度器如果发现 P 上还有 Go 工作，或 sysmon 发现阻塞过久，就会把 P 交给其他 M；这就是"cgo 阻塞不会卡住整个 P"的原因。
- **栈切换**：`asmcgocall` 从当前 G 的栈切到 `m.g0`（OS 分配的调度栈），再调用 C 函数。Go 的协作式/异步抢占要求不能在 C 栈上被 Go 调度器打断，因此 `m.incgo = true` 后 `schedule()` 会直接 `throw("schedule: in cgo")` 阻止在该 M 上调度 Go 代码；`osPreemptExtEnter/Exit` 告诉抢占逻辑当前处于外部代码区。
- **返回**：`asmcgocall` 返回后清 `mp.incgo`、`mp.ncgo--`，调 `exitsyscall()`：如果能拿回原来的 P 就直接恢复 G，否则找一个空闲 P，找不到就以 `_Gwaiting` 回到全局队列等待被唤醒。注意 `exitsyscall` 之后当前 M 可能已经换了 P，因此后面的 `winsyscall` 恢复和 `KeepAlive(fn/arg/mp)` 都按"可能被重新调度"处理。
- **GC 可见性**：注释里的 "time can move backwards" 解释了一个微妙问题：回调期间 GC 会把 `cgocall` 栈帧看成停在 `asmcgocall` 调用点，回到 C 后又回退到 `entersyscall`；`KeepAlive(fn/arg/mp)` 防止 GC 误判这些参数在两个时间点之间先死后活。
- **性能**：一次 cgo 调用至少涉及 `entersyscall` / `exitsyscall`、`asmcgocall` 栈切换、`cgocall` 入口检查与调度器记账；1.26 官方 release notes 提到 cgo 调用开销降低约 30%（具体数值以 release note 为准），但高频小调用仍应批量合并或改用纯 Go。

## C → Go Callback Path

C 回调 Go 函数（如把 Go 函数作为 C 回调、或在 C 代码里调用 `//export` 的 Go 函数）走另一条栈路径：

1. cgo 为每个 Go 回调生成一个 C 函数 `GoF`，它把参数装进 `frame`，通过 `crosscall2(_cgoexp_GoF, frame, framesize, ctxt)` 从 C 调用约定切到 Go 调用约定；
2. 此时仍在 `m.g0` 上，`runtime.cgocallback` 把栈从 `g0` 切回 `m.curg` 的 G 栈，并保存 `m.g0.sched.sp` 以便之后恢复；然后调用 `cgocallbackg`；
3. `cgocallbackg` 先 `exitsyscall()` 重新参与 `GOMAXPROCS` 记账（回调的 Go 代码需要 P），再分配/调用实际的 Go 函数；返回前 `entersyscall()` 回到 syscall 状态；
4. 最后 `cgocallback` 切回 `g0` 栈，返回 C。

因此，**回调的 Go 函数可能被重新调度到不同的 M，但它在逻辑上属于触发回调的那个 G**；这也解释了为什么 `runtime.LockOSThread` 的语义不能跨 cgo 回调可靠继承到底层 OS 线程。C 线程如果之前不是 Go 创建的（例如外部线程池回调），runtime 会通过 `needm`/`dropm` 为该线程临时挂一个 M（extra M），这会带来线程创建与 TLS 开销，高频跨 C 回调应尽量在 C 侧固定线程或批量处理。

## Pointer Rules and Checks

Go 与 C 的指针边界是 cgo 最常出问题的地方。规则可以记成三句话：

1. **C 可以读写 Go 内存，但 Go 指针指向的对象内部不能包含 Go 指针**（即不能把含指针的 Go 结构体整体交给 C 长期持有；把 `*T` 传给 C 时，`T` 的非指针字段/基本类型数组是安全的）。
2. **C 不能在调用返回后继续保存 Go 指针**：Go 的栈会增长移动、GC 会回收对象；需要跨调用持有 Go 内存时，用 Go 侧保持引用（`runtime.Pinner` 固定对象地址，或把数据复制到 C 分配的 `C.malloc` 内存）。
3. **C 指针不能反过来在 Go 堆里长期存活**：从 C 返回的指针（`*C.char`）只能按 C 生命周期使用，转成 `unsafe.Pointer` 后不受 Go GC 管理。

运行时检查：

- `cgocheck` 默认开启（值 1）：`cgocall` 与 `cgocheck` 检查路径会在传入 C 时扫描 Go 指针，发现 Go 指针内部再含 Go 指针、或 C 长期持有 Go 指针，会直接 fatal。
- `GOEXPERIMENT=cgocheck2`（1.21 起替代 `GODEBUG=cgocheck=2`）：更严格的运行时检查，逐指针验证，开销更大，适合调试/测试。
- `runtime.Pinner`（1.21 起）：`Pin(ptr)` 阻止 GC 移动/回收对象，`Unpin()` 释放；用于把 Go 内存地址短期交给 C 持有的场景，但对象内部仍不能含未固定/不允许的 Go 指针，且 pinned 对象本身会增加堆压力。
- `unsafe.Pointer` 与 `uintptr` 的转换规则同样适用于 cgo；`checkptr`（`-race` 默认开启，也可 `-gcflags=all=-d=checkptr=2`）能抓部分违规，但无法覆盖 C 侧越界。

C 侧自身的内存错误（缓冲区溢出、use-after-free、数据竞争）Go 运行时完全看不到；排查需要 C 侧工具链：

- `-asan`（AddressSanitizer）与 `-msan`（MemorySanitizer，仅 linux/amd64）需要对应平台与 C 编译器支持；`-race` 不会检测 C 代码中的竞争；
- `GODEBUG=cgocheck=1`、`runtime/cgo` 的 `-gccgoflags`、`-extldflags` 只在排查时使用，不要带到生产；
- 崩溃时 `GOTRACEBACK=crash`/core dump 与 `CGO_ENABLED=1` 下的符号表结合 `addr2line` 才能定位 C 栈帧。

## Linking and Build Modes

cgo 对象通常需要 C 运行时与系统库，链接器会按 `-linkmode` 决定：

| 模式 | 触发场景 | 特点 |
| :--- | :--- | :--- |
| 内部链接（internal） | 纯 Go 或 cgo 对象不依赖外部符号时 | Go 链接器独立完成，产物通常是静态二进制，不依赖系统 `ld` |
| 外部链接（external） | 使用 cgo、`-buildmode=pie/c-shared/c-archive`、使用 `//go:cgo_import_dynamic` 等 | 调用系统链接器（`gcc`/`clang`），依赖 libc 与动态库；可通过 `-extldflags` 传入 `-static`/`-Wl,...` |
| `-buildmode=c-shared` | 把 Go 编译成 C 可加载的 `.so` | 导出 `//export` 函数，需要 `-extld`，Windows 下受 `-aslr` 等参数约束 |
| `-buildmode=c-archive` | 生成 `.a` 静态库给 C 链接 | 与 `c-shared` 类似，运行时初始化由 Go 侧入口完成 |
| `-buildmode=pie` | 位置无关可执行文件 | 需要外部链接器与平台支持 |

与链接器交互的常见点：

- `-ldflags '-s -w'` 去掉符号表与 DWARF（`-s` 省略符号表与调试信息，`-w` 省略 DWARF），生产可减小体积但会丢失部分符号化能力；
- `-ldflags '-linkmode=external -extldflags "-static"'` 在 musl/glibc 环境生成静态链接的 cgo 二进制，需要系统有静态版 libc（`glibc-static`/`musl-dev`）；
- `-trimpath` 避免产物和 panic 栈泄露构建机路径；
- `go version -m binary` 可查看构建时的 `CGO_ENABLED`、`GOOS/GOARCH`、`-ldflags` 与依赖版本。

## Performance and Alternatives

cgo 的成本主要来自四块：

1. 每次调用 `entersyscall` / `exitsyscall` 的调度记账与可能的 M/P 解绑；
2. 调试/检查路径（`cgocheck`、race、ASan）下的指针扫描；
3. C 与 Go 栈切换及参数拷贝（cgo 生成代码通过 `frame` 传参）；
4. 回调场景的 `needm`/extra M 线程创建与 TLS 管理。

优化方向：

- **批量化**：把多次小调用合并成一次跨语言调用（传数组/句柄而非逐元素调用）；
- **减少回调**：尽量由 Go 侧主动拉取结果，避免 C → Go 高频回调；
- **复用 C 内存**：C 侧长期持有的数据用 `C.malloc`/C++ `new` 分配，Go 侧只传临时视图；
- **关闭不必要的检查**：生产可设 `GODEBUG=cgocheck=0` 降低校验成本，但会失去指针规则保护，仅在确认边界后使用；
- **考虑替代**：纯 Go 重写、syscall 直接调用（仅标准库/受控场景）、IPC/FFI 生成工具或 WASM；如果只是为了调用系统 libc 的少量函数，`golang.org/x/sys/unix` 往往比 cgo 更轻。

## Failure Modes

| 现象 | 原因 | 处理 |
| :--- | :--- | :--- |
| `cgo argument has Go pointer to unpinned Go pointer` | 传给 C 的 Go 对象内部含 Go 指针 | 拆分结构、只传基本类型数组，或改用 C 侧分配的内存 |
| `runtime: cgocall unavailable` | 构建时未启用 cgo，却调用到 cgo 入口 | 检查 `CGO_ENABLED`、构建标签与链接模式 |
| 进程线程数暴涨 | 大量阻塞 cgo 调用触发 `startm`，或 C 线程频繁回调导致 extra M | 限制并发 cgo 调用数，批处理调用，检查回调线程模型 |
| 回调后 Go 栈损坏/崩溃 | C 保存了 Go 指针跨调用使用，或栈切换时 `g0.sched.sp` 状态异常 | 遵守指针规则；不要把 Go 栈地址写入 C 全局变量；用 Pinner 或 C 内存 |
| 交叉编译失败 | 目标平台没有对应 C 交叉编译器 | 安装交叉工具链并设置 `CC`，或使用 `CGO_ENABLED=0` 的纯 Go 路径 |
| 生产镜像缺少动态库 | cgo 二进制外部链接依赖 libc/libpthread 等 | 使用与构建环境匹配的运行时基础镜像，或静态链接；`ldd binary` 检查依赖 |

## Version Notes

| 版本 | cgo 相关变化 |
| :--- | :--- |
| Go 1.21 | `runtime.Pinner` 加入；`cgocheck=2` 改为 `GOEXPERIMENT=cgocheck2` |
| Go 1.26 | cgo 调用路径性能优化，官方 release notes 给出约 30% 的调用开销降低 |
| Go 1.27 | 构建与测试默认行为继续收紧（`stdversion` vet 等）；cgo 自身调用链未改变 |

## Links

- [Go 语言总览](/docs/CS/Go/Go.md)
- [Pointer](/docs/CS/Go/Language/Pointer.md)
- [Linker](/docs/CS/Go/Toolchain/Linker.md)
- [GMM](/docs/CS/Go/Runtime/GMM.md)
- [MemoryModel](/docs/CS/Go/Concurrency/MemoryModel.md)

## References

1. [Go 源码 runtime/cgocall.go（go1.27.5）](https://github.com/golang/go/blob/go1.27.5/src/runtime/cgocall.go)
2. [Command cgo 文档](https://pkg.go.dev/cmd/cgo)
3. [Go 1.21 Release Notes: runtime.Pinner](https://go.dev/doc/go1.21)
4. [Go 1.26 Release Notes](https://go.dev/doc/go1.26)
5. [Go 源码 cmd/link/doc.go（go1.27.5）](https://github.com/golang/go/blob/go1.27.5/src/cmd/link/doc.go)