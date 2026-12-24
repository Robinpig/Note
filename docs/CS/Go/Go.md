## Introduction

> [!IMPORTANT]
> 基线：**Go 1.27**（源码树 `go1.27.5`，1.27.5）。

Go 常被概括成「语法很简单的语言 + 一个 `go` 关键字」。这只说对了最上面的一小层：Go 真正困难的部分不在语法，而在**随每个二进制一起编译进去的运行时**（调度器、分配器、GC、netpoller、定时器）、把源码变成产物的**工具链**，以及建立在它们之上的**工程生态**。本页是 Go 子树的枢纽：先用一张**五层抽象阶梯**给整棵子树定位，再用一条**横切关注点**侧栏（错误处理、安全、可观测性、性能）把跨层问题串起来；具体机制展开在各分册，本页只做地图、跨层因果和排障分流。

开始之前，先校准八处最容易过时的直觉；每一条都能在 go1.27.5 源码或分册里找到出处：

- **Go 不是「没有运行时」**：每个 Go 二进制都静态链接了 `runtime`。没有外部虚拟机，不等于没有调度器、分配器和垃圾回收器；`go build` 的产物里用户代码与 runtime 是同一种机器码。
- **goroutine 便宜，但不是免费的**：初始栈 `stackMin = 2048` 字节（64 位还要算上系统保留区），栈可增长到 1GB（32 位 250MB）；能同时真正执行的 goroutine 上限由 `GOMAXPROCS`（P 的数量）决定，而不是 goroutine 总数。
- **1.25 起 `GOMAXPROCS` 不再恒等于 `runtime.NumCPU()`**：Linux 上默认在「可用逻辑 CPU」与「进程所在 cgroup 的 CPU 带宽限额」之间取较小值，并周期性感知限额变化自动更新；一旦手工设置 `GOMAXPROCS` 环境变量或调用 `runtime.GOMAXPROCS`，自动逻辑就关闭。
- **map 已经是 Swiss table**：1.24 起内置 map 的后端换成开放寻址的 Swiss table（`internal/runtime/maps`），不再是 `hmap + bucket` 溢出链；并发写触发的是 runtime 致命错误 `fatal error: concurrent map writes`，不是可以 `recover` 的 panic。
- **GC 的默认旋钮只有两个**：`GOGC=100`（堆增长到上次存活量约 2 倍触发，最小堆 4MB），`GOMEMLIMIT` 默认不限（`math.MaxInt64`）。1.26 起默认启用 Green Tea 标记算法；收集器仍然是并发三色标记 + 混合写屏障，不压缩、不分代。
- **错误是值，panic 不是异常**：error 通过返回值传递，用 `%w` 包装后在错误树里用 `errors.Is`/`As`/`AsType` 匹配；`recover` 只能拦住同一 goroutine 中由 defer 直接调用的 panic，fatal error（并发写 map、栈溢出、OOM）不可恢复。
- **GC 的安全边界很窄**：Go 只保证常规 Go 代码的内存安全；`unsafe`、cgo、`//go:linkname` 把边界交回开发者，标准库 crypto、`os.Root`、`encoding/json/v2` 的严格默认值与 FIPS 140-3 模式共同构成安全基线。
- **1.27 需要更新认知的四处**：语言新增泛型方法；`encoding/json/v2` 与 `jsontext` 转正，且 `encoding/json` 改由 v2 实现支撑；`goroutineleak` profile 转正；小于 80B 的分配走 size-specialized 例程（二进制约增加 60KB）。另外 `asynctimerchan` GODEBUG 已被永久移除，timer channel 始终是无缓冲的。

## Mental Model

把 Go 拆成几个并列话题（语法、并发、GC、工程）看起来清爽，但一遇到线上问题就不够用：**goroutine 泄漏表面是并发问题，根因可能在 channel 语义、netpoller 的唤醒路径，或者观测口径本身缺了一块**。五层不是五堆并列的知识点，而是依赖关系——每一层都假设下一层成立：

- 语言与类型决定了每个值在内存里长什么样、类型系统保证什么、赋值/比较/接口装箱时复制了什么，以及失败通过 error 还是 panic 表达；
- 并发与同步拿这些值搭出 goroutine 之间的协议，正确性底线由内存模型的 happens-before 定义；
- 运行时负责兑现这些协议：把 G 调度到 M、从 mcache/mspan 分配内存、用 GC 找出不可达对象并把空闲页还给 OS、用 netpoller 和 timer 唤醒阻塞者；
- 工具链把语言与运行时编译、链接成产物：编译期决策（内联、逃逸、PGO）、cgo/ABI、模块定版与构建约束都在这里；
- 工程与生态把上面一切组合成可交付的系统：标准库骨架、Web 与微服务框架、测试方法论、性能剖析与生产运行。

![Go 五层抽象阶梯](./img/go-five-layers-ladder.svg)

<p style="text-align: center;">图 1. Go 五层抽象阶梯：自下而上是依赖，自上而下是排障；右侧是贯穿各层的横切关注点，每层第三行是失效时的典型症状。</p>

读图时把三层关系分开：**箭头向上是依赖**——上层所有并发原语最终都要落到运行时的调度、内存与唤醒上，工程生态又建立在工具链产物之上；**箭头向下是排障**——用户报来的现象总在最上层，但根因经常在下层；**每张卡片的第三行是伪装**——下层失效时，表现出来往往像上层用错了 API。比如切片共享底层数组看起来像「并发写坏了数据」，其实根因在值语义；goroutine 数持续上涨看起来像「channel 没关」，也可能是被某个没有人引用的锁永久阻塞，而这正是 1.27 `goroutineleak` profile 用 GC 可达性去判定的场景。

右侧四个横切关注点不单独构成一层，而是每一层都要回答的问题：**错误处理**决定失败如何跨层传播；**安全**决定内存安全边界、密码学与供应链是否可信；**可观测性**决定运行时与业务状态能否被看见；**性能**决定编译期决策与运行时调度是否兑现成吞吐和延迟。

五层的分工可以压成一张表：

| 层 | 回答的问题 | 代表机制 | 失效时看到什么 | 展开分册 |
| :--- | :--- | :--- | :--- | :--- |
| 语言与类型 | 这个值是什么？类型保证什么？失败怎么表达？ | 值语义、string/slice/interface 头、类型系统、map（Swiss table）、泛型/迭代器、error/panic | 改子切片影响原切片；nil 接口判空失败；map 并发写崩溃；循环变量误捕获；panic 跨 goroutine 杀死进程 | [struct](/docs/CS/Go/Language/struct/struct.md)、[array](/docs/CS/Go/Language/struct/array.md)、[map](/docs/CS/Go/Language/struct/map.md)、[interface](/docs/CS/Go/Language/struct/interface.md)、[Errors](/docs/CS/Go/Language/Errors.md)、[Panic](/docs/CS/Go/Language/Panic.md)、[Pointer](/docs/CS/Go/Language/Pointer.md) |
| 并发与同步 | 谁先谁后？怎么通信？怎么取消？什么算 data race？ | goroutine、channel、select、sync/atomic、context、happens-before、失效谱系 | 死锁、竞态、取消不传播、goroutine 泄漏、饥饿 | [Concurrency](/docs/CS/Go/Concurrency/Concurrency.md)、[Goroutine](/docs/CS/Go/Concurrency/Goroutine.md)、[Channel](/docs/CS/Go/Concurrency/Channel.md)、[Lock](/docs/CS/Go/Concurrency/Lock.md)、[Sync](/docs/CS/Go/Concurrency/Sync.md)、[atomic](/docs/CS/Go/Concurrency/atomic.md)、[Context](/docs/CS/Go/Concurrency/Context.md)、[MemoryModel](/docs/CS/Go/Concurrency/MemoryModel.md) |
| 运行时 | goroutine 在哪跑？内存从哪来？垃圾怎么回收？阻塞如何唤醒？ | GMP 调度器、sysmon、timer heap、mcache/mcentral/mheap、三色标记 GC（Green Tea）、scavenger、netpoller | 延迟毛刺、CPU 打不满、RSS 不降、goroutine 堆积、OOM | [GMM](/docs/CS/Go/Runtime/GMM.md)、[sysmon](/docs/CS/Go/Runtime/sysmon.md)、[timer](/docs/CS/Go/Runtime/timer.md)、[memory](/docs/CS/Go/Runtime/memory.md)、[GC](/docs/CS/Go/Runtime/GC.md)、[netpoller](/docs/CS/Go/Runtime/netpoller.md) |
| 工具链 | 源码怎么变二进制？依赖怎么定版？C 代码怎么接进来？ | compile/SSA、cmd/link、cgo/unsafe/ABI、go mod/MVS、构建约束、generate/vet/fix | 编译慢或体积大、依赖漂移、交叉编译失败、链接错误 | [compile](/docs/CS/Go/Toolchain/compile.md)、[Module](/docs/CS/Go/Toolchain/Module.md)、[Pointer](/docs/CS/Go/Language/Pointer.md) |
| 工程与生态 | 怎么组合成服务？怎么验证、观测、调优？ | 标准库骨架、Web 与微服务框架、测试方法论、pprof/trace/metrics、PGO、生产运行 | 框架选型错位、测试失真、观测盲区、OOMKilled、超时缺失 | [Testing](/docs/CS/Go/Engineering/Testing.md)、[Tool](/docs/CS/Go/Toolchain/Tool.md)、[pprof](/docs/CS/Go/Engineering/pprof.md)、[Gin](/docs/CS/Go/Engineering/Framework/Gin.md)、[Kratos](/docs/CS/Go/Engineering/Framework/Kratos.md) 等框架 |
| 横切：错误、安全、观测、性能 | 每一层都要回答：失败怎么传播？边界在哪？看得见吗？够快吗？ | error 树/panic 边界、unsafe/cgo/TLS/供应链、pprof/metrics/trace、基准/逃逸/PGO | panic 打崩进程、漏洞与合规失败、盲区、性能回退 | [Errors](/docs/CS/Go/Language/Errors.md)、[RaceDetector](/docs/CS/Go/Concurrency/RaceDetector.md)、[pprof](/docs/CS/Go/Toolchain/Tool.md)、[Issues](/docs/CS/Go/Engineering/Issues.md) |

有了正向的分工表，再看反向对照：用户报来一个症状时，先落到哪一层、第一站翻哪里。这张表比从上往下读更能省时间：

| 手上的症状 | 先落到哪一层 | 第一站 |
| :--- | :--- | :--- |
| 两个 goroutine 偶发读到旧值、计数偶尔少 1 | 并发与同步 | [MemoryModel](/docs/CS/Go/Concurrency/MemoryModel.md) → [RaceDetector](/docs/CS/Go/Concurrency/RaceDetector.md) |
| 改了子切片，原切片内容跟着变 | 语言与类型 | [array](/docs/CS/Go/Language/struct/array.md) |
| `err != nil`，但打印出来的值像 nil | 语言与类型 | [interface](/docs/CS/Go/Language/struct/interface.md) → [Errors](/docs/CS/Go/Language/Errors.md) |
| panic 打印栈后整个进程退出，`recover` 没拦住 | 语言与类型 → 并发 | [Panic](/docs/CS/Go/Language/Panic.md) → [Goroutine](/docs/CS/Go/Concurrency/Goroutine.md) |
| `fatal error: concurrent map writes` | 语言与类型 → 并发 | [map](/docs/CS/Go/Language/struct/map.md) → [Lock](/docs/CS/Go/Concurrency/Lock.md) |
| goroutine 数持续上涨，pprof 里几万个 | 并发与同步 → 运行时 | [Goroutine](/docs/CS/Go/Concurrency/Goroutine.md) → 1.27 `goroutineleak` profile |
| CPU 利用率上不去，延迟却越排越长 | 运行时 | [GMM](/docs/CS/Go/Runtime/GMM.md) → [sysmon](/docs/CS/Go/Runtime/sysmon.md) |
| RSS 涨上去不降、GC CPU 占比偏高 | 运行时 | [memory](/docs/CS/Go/Runtime/memory.md) → [GC](/docs/CS/Go/Runtime/GC.md) → [pprof](/docs/CS/Go/Engineering/pprof.md) |
| 容器里进程被 OOMKilled，退出码 137 | 运行时 → 工程 | 本页 Production and Containers → [memory](/docs/CS/Go/Runtime/memory.md) |
| 编译或启动慢、依赖版本对不上 | 工具链 | [compile](/docs/CS/Go/Toolchain/compile.md) → [Module](/docs/CS/Go/Toolchain/Module.md) |
| 升级后 JSON 解析报错或结果变了 | 工程与生态 → 横切 | 本页 Standard Library Backbone → Version Changes |
| TLS 握手失败或 FIPS 合规检查不过 | 横切：安全 | 本页 Security |

## Quick Start

最短的一条跑通路径；所有命令在 Go 1.27 下可用：

```shell
go version                       # go version go1.27.5 <os>/<arch>
go mod init example.com/demo     # 生成 go.mod；其中 go 行决定语言语义版本
go run .                         # 编译 + 链接 + 运行
go build -trimpath -o demo .     # 只构建，产物自带 runtime
CGO_ENABLED=0 go build -o demo-static .   # 纯 Go 静态二进制，不依赖 libc
go test ./... -race              # 测试；加 -race 开竞态检测，-bench . 跑基准
go vet ./...                     # 静态检查
go fix ./...                     # 1.27 起带 modernizers，可自动改写旧写法
go env GOMAXPROCS GOGC GOMEMLIMIT GOEXPERIMENT GOPROXY GOSUMDB GOTOOLCHAIN CGO_ENABLED
go version -m ./demo             # 查看产物内嵌的构建信息（工具链、依赖、VCS、GOOS/GOARCH）
go tool pprof -http=:8080 http://localhost:6060/debug/pprof/profile
```

三点容易忽略：`go.mod` 里的 `go 1.27` 不只给工具链看，它还决定一批语言语义与 `GODEBUG` 默认值（例如 1.22 的循环变量新语义、1.27 的 traceback goroutine labels 都只对 `go 1.22+` / `go 1.27+` 的模块生效）；`GOTOOLCHAIN=auto` 时，如果模块要求更高版本，`go` 命令会自动切换到对应工具链，而不是报错退出；`go version -m` 能直接打出工具链版本、依赖模块版本和 `-trimpath`/VCS 等构建设置，是线上核对「这个二进制到底怎么编出来的」最快的手段。

## Program Lifecycle

在逐层展开之前，先看五层在同一条时间线上怎么交接。一次 `go run main.go` 可以切成五段：**编译 → 链接 → 启动 → 运行 → 退出**；前两段由工具链完成，后三段由运行时接管。

![一次 Go 程序的旅程](./img/go-program-lifecycle.svg)

<p style="text-align: center;">图 2. 一次 Go 程序的旅程：左两段是编译期（表现为构建/依赖问题），右三段是启动与运行期（表现为进程行为问题）。</p>

每一段都能在源码树里找到对应入口：

| 阶段 | 谁在做 | 关键动作 | 源码入口 | 展开分册 |
| :--- | :--- | :--- | :--- | :--- |
| 编译 | `cmd/compile` | 解析 → 类型检查 → Unified IR → 内联/去虚化/逃逸 → walk → SSA → 目标文件与 export data（七阶段详见 Toolchain） | `cmd/compile/internal/` 各子包 | [compile](/docs/CS/Go/Toolchain/compile.md) |
| 链接 | `cmd/link` | 合并主包与依赖的目标文件，链入 runtime，生成可执行文件、符号与调试信息 | `cmd/link/` | [compile](/docs/CS/Go/Toolchain/compile.md)、[Module](/docs/CS/Go/Toolchain/Module.md) |
| 启动 | runtime | `rt0_go` → `mstart` → `schedinit`（P 数量、mallocinit、gcinit）→ 启动 sysmon → 创建 main goroutine | `runtime/proc.go` | [runtime](/docs/CS/Go/Runtime/runtime.md)、[GMM](/docs/CS/Go/Runtime/GMM.md) |
| 运行 | runtime + 用户代码 | `main.main` 在 main goroutine 上执行；其它 G 的调度、内存分配、GC、netpoller 并发运行 | `runtime/*.go` | [Goroutine](/docs/CS/Go/Concurrency/Goroutine.md)、[memory](/docs/CS/Go/Runtime/memory.md)、[GC](/docs/CS/Go/Runtime/GC.md)、[netpoller](/docs/CS/Go/Runtime/netpoller.md) |
| 退出 | runtime | `main` 返回 `exit(0)`；未恢复的 panic 打印栈并以退出码 2 结束；`os.Exit` 跳过 defer | `runtime/proc.go` | [Panic](/docs/CS/Go/Language/Panic.md)、[Defer](/docs/CS/Go/Language/Defer.md) |

这张图解决的是后面章节的「时间定位」问题：编译期的决定（逃逸、内联、PGO）会改变运行期的分配与调用路径；启动阶段确定的 `GOMAXPROCS` 和 `maxmcount` 会给整场运行定下上限；而运行期的任何阻塞最终都要落到调度器、内存或唤醒机制上。具体每个编译阶段做什么不在本轮重复，统一放在 Toolchain 的 Compile Pipeline。下面按五层阶梯自下而上展开。

## Language and Types

语言层是整座阶梯的底座：它决定了每个值在内存里的布局，也决定了赋值、传参、接口装箱时到底复制了什么，以及类型系统能提供哪些保证。Go 只有值传递——所有「引用语义」都是通过头里的指针实现的。理解这一点，大部分「改了副本却影响原值」的困惑就消失了。

### Value Semantics and Headers

| 类型 | 运行时表示（64 位） | 大小 | 复制时的语义 | 常见坑 |
| :--- | :--- | :--- | :--- | :--- |
| `string` | `{ptr *byte; len int}` | 16B | 只复制字符串头；底层字节共享且不可变 | `s[a:b]` 与原串共享底层数组，长串切出小片段会拖住整块内存 |
| `slice` | `{array unsafe.Pointer; len, cap int}` | 24B | 只复制头；底层数组共享 | `append` 未超过 `cap` 时直接改原数组；扩容后才与原切片分家 |
| 非空接口（iface） | `{tab *itab; data unsafe.Pointer}` | 16B | 复制动态类型表指针 + 数据指针 | 值为 nil 的指针装进接口后，接口本身不为 nil |
| 空接口（eface，即 `any`） | `{_type *_type; data unsafe.Pointer}` | 16B | 任意值的装箱；需要拆箱断言 | 类型断言用 `v, ok := x.(T)`；失败时 `v` 是零值 |
| `map` | `*internal/runtime/maps.Map`（指针） | 8B | 复制的是同一个 map 的指针 | nil map 可读（返回零值）不可写；并发读写触发 fatal |
| `chan` | `*hchan`（指针） | 8B | 复制的是同一个 channel | nil channel 收发永久阻塞；close 后再发会 panic |
| `func` | 函数地址 + 闭包环境指针 | 视实现 | 闭包共享捕获变量 | 循环里起 goroutine 捕获循环变量（1.22 起按轮新建，但取决于模块的 `go` 行） |
| `array` / `struct` | 连续的值布局 | 元素/字段总和（含对齐） | 整体值拷贝 | 大数组/大结构体按值传参会整体拷贝，通常传指针或用切片 |

`runtime/slice.go` 与 `runtime/runtime2.go` 对 slice 和接口身的定义只有这几个字段：

```go
type slice struct {
	array unsafe.Pointer
	len   int
	cap   int
}
```

```go
type iface struct {
	tab  *itab
	data unsafe.Pointer
}

type eface struct {
	_type *_type
	data  unsafe.Pointer
}
```

这两个结构解释了最常见的两类 bug。第一类：`s2 := s1[2:4]` 之后 `s2[0] = x` 会改到 `s1[2]`，因为两者共享 `array` 指向的底层数组；真正独立的副本只有 `copy`、`append` 到新切片或 `slices.Clone`。第二类：`var p *MyErr = nil; var err error = p` 之后 `err != nil`，因为 `iface.data` 是 nil，但 `iface.tab` 已经指向 `*MyErr` 的方法表；判断「接口里的值是否为空」要看动态类型，而不是只看数据指针。

### Type System Backbone

值语义之下还有一层是类型系统：Go 没有继承、没有重载、接口是隐式实现的，这些选择直接决定了 API 怎么写、方法集怎么算、对象怎么布局。

| 主题 | 规则 | 工程含义 | 展开分册 |
| :--- | :--- | :--- | :--- |
| 定义类型与别名 | `type MyInt int` 是新类型，不继承底层类型的方法；`type Alias = T` 是别名，与 `T` 完全同一；1.24 起支持带类型参数的别名 | 想给已有类型加方法用定义类型；想平滑迁移或写泛型别名用 `=` | [struct](/docs/CS/Go/Language/struct/struct.md) |
| 方法集与接收者 | 值接收者方法属于 `T` 和 `*T` 的方法集；指针接收者方法只属于 `*T`；接口满足看方法集 | 同一类型的方法接收者风格要统一；`*T` 能调用值接收者方法，反过来不行（不可寻址的值） | [Function](/docs/CS/Go/Language/Function.md) |
| 嵌入与组合 | 结构体嵌入把字段和方法提升到外层，不构成继承；同名字段/方法按深度投票，同深度歧义编译报错 | 用组合复用实现；嵌入接口可做部分实现；注意提升方法会暴露外层类型的接口满足性 | [struct](/docs/CS/Go/Language/struct/struct.md) |
| 隐式接口实现 | 不需要 `implements` 声明，方法集匹配即实现；接口定义「使用方需要什么」，不是「实现方有什么」 | 接口保持小而内聚；返回具体类型、入参用接口；警惕 nil 接口与 typed nil | [interface](/docs/CS/Go/Language/struct/interface.md) |
| 可比较性与比较 | `==` 对 struct 按字段顺序比较、对 array 按索引顺序比较（1.20 起规范明确）；接口比较在动态类型不可比较时 panic；map 键必须可比较 | 把含 map/slice/func 的结构体放进 map 键或做 `==` 会编译失败；`comparable` 约束不保证运行期不 panic | [map](/docs/CS/Go/Language/struct/map.md)、[interface](/docs/CS/Go/Language/struct/interface.md) |
| 对齐与内存布局 | 字段按自身对齐取整，编译器可在字段间插入 padding；`unsafe.Sizeof`/`Alignof`/`Offsetof` 可测实际布局 | 大结构体把大字段放前面可减少 padding；依赖布局的代码要配 `unsafe` 与跨平台测试；1.19 起 `atomic.Int64`/`Uint64` 在 32 位平台也会自动 64 位对齐 | [Pointer](/docs/CS/Go/Language/Pointer.md)、[struct](/docs/CS/Go/Language/struct/struct.md) |
| string、[]byte 与 rune | string 是不可变的 UTF-8 字节序列；`[]byte(s)`、`string(b)` 会复制；`for range` 字符串按 UTF-8 解码给出字节下标与 rune | 频繁拼接用 `strings.Builder`；按字符操作转 `[]rune`；零拷贝转换用 `unsafe.String`/`SliceData`（1.20 起），但生命周期必须自己兜住 | [struct](/docs/CS/Go/Language/struct/struct.md)、[Pointer](/docs/CS/Go/Language/Pointer.md) |
| 常量、iota 与初始化 | 无类型常量按上下文取类型；`iota` 在每个 ConstSpec 递增；包级变量初始化按依赖排序，`init()` 在变量之后执行，1.21 起规范明确了按导入路径排序的初始化顺序 | 避免在 `init()` 里做重副作用或依赖跨包顺序；可测试的初始化优先用显式构造函数 | [Function](/docs/CS/Go/Language/Function.md) |

### Map

1.24 起内置 map 的后端实现位于 `internal/runtime/maps`，`table.go` 的开头就写明了结构：

```go
// table is a Swiss table hash table structure.
//
// Each table is a complete hash table implementation.
//
// Map uses one or more tables to store entries. Extendible hashing (hash
// prefix) is used to select the table to use for a specific key. Using
// multiple tables enables incremental growth by growing only one table at a
// time.
```

几个和旧资料不同的要点：每个 group 有 8 个 slot（`abi.MapGroupSlots = 8`）；表用 extendible hashing 按哈希前缀选表，扩容时只搬一张表，从而把停顿摊平；小 map（不超过一个 group，即 8 个元素）走内联优化，不额外分配目录。语义层面没变：遍历顺序随机、`len` 是键值对数量、对不存在键取值返回零值、nil map 只读、并发写直接触发 runtime fatal。

### Generics and Iterators

Go 1.18 引入类型参数，用约束（constraint，本质是接口类型集）限制可实例化的类型；1.24 支持带类型参数的泛型别名；**1.27 新增泛型方法**，方法可以带自己的类型参数，不必再为了一个类型专属的泛型函数另起包级函数：

```go
type Set[T comparable] map[T]struct{}

func (s Set[T]) Add(v T) { s[v] = struct{}{} }

// Go 1.27：方法也可以带独立的类型参数
func (s Set[T]) Map[U any](f func(T) U) []U {
	out := make([]U, 0, len(s))
	for v := range s {
		out = append(out, f(v))
	}
	return out
}
```

两条边界要记住：接口方法不能声明类型参数，泛型方法也不能用来实现接口方法；另外泛型方法的类型实参按调用点推断，无法推断时必须显式写出。编译器不会给每个具体类型整套复制一份代码：实现上按 GC shape（指针形状）做 stenciling，形状不同再通过字典参数传类型元数据，所以泛型代码的性能通常接近手写接口/指针版本，而不会像 C++ 模板那样产生代码膨胀。

1.23 起语言支持 range-over-func，标准库 `iter` 把迭代器约定压成了两个函数类型：

```go
type Seq[V any] func(yield func(V) bool)

type Seq2[K, V any] func(yield func(K, V) bool)
```

`yield` 返回 `false` 表示提前停止；对同一个迭代器重复 yield 或调用已退出的迭代器是错误。1.21 起 `slices`、`maps`、`cmp` 进入标准库，配合 1.23 的 `iter` 可以把集合操作写成链式迭代：`slices.All`、`slices.Values`、`maps.Keys`、`slices.Collect`、`maps.Collect`，需要拉取式消费时用 `iter.Pull`；1.22 的 `for i := range n` 则省掉了 `for i := 0; i < n; i++` 的样板。这些属于「现代 Go 写法」的默认工具箱，旧式的三段循环和手写 `sort.Slice` 不必再作为首选。

### Errors and Panics

Go 用两个机制表达失败，边界很清楚：**可预期的失败是 error 值，程序坏了才 panic**。

error 是一个普通接口，`error` 的树由 `Unwrap() error` 或 `Unwrap() []error` 串起来。1.20 起 `fmt.Errorf` 支持多个 `%w`，`errors.Join` 可以把多个独立错误合成一棵树；`errors.Is` 和 `errors.As` 会深度优先遍历整棵树（1.26 起还有泛型版本 `errors.AsType` 返回 `(E, bool)`，不必再传指针）。`errors/wrap.go` 的遍历逻辑很直白：

```go
func is(err, target error, targetComparable bool) bool {
	for {
		if targetComparable && err == target {
			return true
		}
		if x, ok := err.(interface{ Is(error) bool }); ok && x.Is(target) {
			return true
		}
		switch x := err.(type) {
		case interface{ Unwrap() error }:
			err = x.Unwrap()
			if err == nil {
				return false
			}
		case interface{ Unwrap() []error }:
			for _, err := range x.Unwrap() {
				if is(err, target, targetComparable) {
					return true
				}
			}
			return false
		default:
			return false
		}
	}
}
```

实践口径：向外返回错误时用 `%w` 包装上下文，让上层能 `errors.Is` 判哨兵、`errors.As`/`AsType` 取具体类型；不要用字符串比较判断错误类型（错误文案不是 API）；哨兵错误（`var ErrNotFound = errors.New(...)`）适合调用方需要分支处理的少量情况，其余用自定义错误类型携带字段。1.27 的 `go vet` printf 分析器会报告 `%w` 包装了「指向实现了 error 的类型 `E` 的指针 `*E`」这种写法：它常导致 `errors.Is`/类型断言匹配不上，而且 `*E(nil)` 包进 error 会变成非 nil 接口。多个独立失败用 `errors.Join` 保留整棵树，不要只留下最后一个。

panic 是给「不变量被破坏、继续跑没有意义」的场合用的：越界、nil 解引用、并发写 map 等由 runtime 抛出；业务错误不要用 panic 控制流程。几条硬规则：

- `recover` 只有在**同一 goroutine** 中、由 **defer 直接调用**时才有效；在辅助函数里调用 `recover` 返回 nil；在子 goroutine 里 panic 而该 goroutine 没有自己的 defer recover，整个进程会退出。
- `panic(nil)` 从 1.21 起会被 recover 成 `*runtime.PanicNilError`，避免「recover 返回 nil 到底算不算拦住」的歧义；`GODEBUG=panicnil=1` 可临时恢复旧行为。
- runtime 的 fatal error 不是 panic，**不能 recover**：`fatal error: concurrent map writes`、解锁未加锁的 mutex、所有 goroutine 休眠的死锁、栈溢出、内存耗尽等会直接终止进程。
- 只在边界处 recover：HTTP 请求处理入口（`net/http` 默认会 recover handler panic，但 `http.ErrAbortHandler` 例外）、goroutine 顶层、插件/回调边界；recover 之后应记录堆栈并转成错误或明确终止，而不是吞掉继续跑。
- 未恢复的 panic 以退出码 2 结束；`GOTRACEBACK` 控制栈的详细程度（`none`/`single`/`all`/`system`/`crash`），排障时用 `all`，要 core dump 用 `crash`。

细节与源码流程见 [Errors](/docs/CS/Go/Language/Errors.md)、[Panic](/docs/CS/Go/Language/Panic.md) 与 [Defer](/docs/CS/Go/Language/Defer.md)。

### Language Mechanisms

语言层还有几组经常被单独问到的机制，各有归属分册：函数作为一等公民的形态（多返回值、可变参数、闭包、方法接收者）见 [Function](/docs/CS/Go/Language/Function.md)；defer 的 open-coded 实现与执行顺序见 [Defer](/docs/CS/Go/Language/Defer.md)；panic/recover 的展开流程见 [Panic](/docs/CS/Go/Language/Panic.md)；错误的包装与比较（`%w`、`errors.Is/As/AsType/Join`）见 [Errors](/docs/CS/Go/Language/Errors.md)；反射依赖的类型元数据见 [Reflection](/docs/CS/Go/Language/Reflection.md)；指针与 `unsafe` 的边界见 [Pointer](/docs/CS/Go/Language/Pointer.md)。

## Concurrency

如果语言层回答「值是什么」，并发层就回答「多个执行流怎么协作」。Go 的选择是：goroutine 做执行单元，channel 做通信与所有权移交，`sync`/`atomic` 做共享状态保护，`context` 做生命周期与取消传播；正确性底线由 Go 内存模型的 happens-before 定义，而不是「代码看起来先写后读」。

![并发原语选型](./img/go-concurrency-choice.svg)

<p style="text-align: center;">图 3. 并发原语选型：先回答要传递的是值、共享状态还是取消信号，再看组合件补齐生命周期与上限。</p>

### Goroutines

goroutine 是 runtime 调度的基本单位，初始栈只有 2KB，`runtime/stack.go` 中的常量写得非常直接：

```go
	// The minimum size of stack used by Go code
	stackMin = 2048
```

栈不是固定大小：超过阈值会触发 `morestack` 扩容，函数返回时可能收缩。`go f()` 被编译成 `newproc → newproc1`，新 G 优先放进当前 P 的 `runnext`/本地队列；goroutine 没有 join 句柄，等待它结束要么用 `sync.WaitGroup`、`errgroup`，要么通过 channel 回报结果。goroutine 也不能像线程那样被外部杀死：唯一的退出方式是函数返回或 `runtime.Goexit`（后者会执行 defer）。

### Channels and Select

channel 的运行时表示是 `runtime/chan.go` 里的 `hchan`：

```go
type hchan struct {
	qcount   uint           // total data in the queue
	dataqsiz uint           // size of the circular queue
	buf      unsafe.Pointer // points to an array of dataqsiz elements
	elemsize uint16
	closed   uint32
	timer    *timer // timer feeding this chan
	elemtype *_type // element type
	sendx    uint   // send index
	recvx    uint   // receive index
	recvq    waitq  // list of recv waiters
	sendq    waitq  // list of send waiters
	bubble   *synctestBubble

	// lock protects all fields in hchan, as well as several
	// fields in sudogs blocked on this channel.
	//
	// Do not change another G's status while holding this lock
	// (in particular, do not ready a G), as this can deadlock
	// with stack shrinking.
	lock mutex
}
```

从字段就能推出语义：缓冲区是 `buf` 指向的环形队列，`sendq`/`recvq` 挂着因无缓冲或队列满/空而阻塞的 G（通过 `sudog` 记录），`closed` 一旦置位就不能再发；`bubble` 字段是给 `testing/synctest` 的虚拟时间和 bubble 用的。

| 形态 | 行为 | 典型用途 |
| :--- | :--- | :--- |
| 无缓冲 `make(chan T)` | 发送与接收必须同步对上，天然背压 | 握手、交接所有权、同步信号 |
| 有缓冲 `make(chan T, n)` | 队列未满可发、未空可收；容量就是解耦上限 | 生产者/消费者削峰、worker 池任务队列 |
| nil channel | 收发永久阻塞；`close(nil)` panic | 在 `select` 里动态禁用某个分支 |
| 已关闭 channel | 接收立即返回零值与 `ok=false`；再发或再关 panic | `close` 广播给所有接收者（退出信号） |
| 单向类型 `chan<- T` / `<-chan T` | 编译期限定方向 | 接口收窄、避免误用 |

`select` 在所有就绪分支里均匀随机选一个，避免饿死；`default` 让它在无就绪分支时不阻塞；对 channel 做 `for range` 会一直收到关闭为止。注意 `time.Timer`/`Ticker` 的 channel 在 1.23 之后无缓冲，且未被引用的 timer 可被 GC。

### Synchronization Primitives

共享状态的原语各有边界，别只看 API 名字：

| 原语 | 保护/协调什么 | 关键语义 | 代价与边界 |
| :--- | :--- | :--- | :--- |
| `sync.Mutex` | 多变量之间的不变量 | 零值可用；正常模式与饥饿模式自动切换；不可重入 | 临界区要短；锁内不要做 I/O 或调用未知回调；不要复制已使用的锁 |
| `sync.RWMutex` | 读多写少的共享数据 | 读锁可并发；有写者等待时新读者会阻塞，避免写饥饿 | 写少且读临界区不短时才划算；读锁不是免费的 |
| `sync/atomic`（含 1.19 类型化原子） | 单个标量/指针 | 顺序一致（Go 不提供 relaxed 原子）；`atomic.Int64`、`atomic.Pointer[T]` 等把值包起来强制用原子 API | 只保证单个变量原子；多变量一致性仍需锁或合并进一个结构；32 位平台上 64 位原子类型自动对齐 |
| `sync.Map` | 读多写少、键集合较稳定或不冲突的映射 | 1.24 起换 hash-trie 实现；提供 `Load`/`Store`/`LoadOrStore`/`Swap`/`CompareAndSwap`/`CompareAndDelete` | 普通 `Mutex + map` 往往不慢，只有特定访问模式才占优 |
| `sync.Once` / `OnceFunc` / `OnceValue` / `OnceValues` | 一次性初始化 | 并发第一次调用只执行一次；函数版（1.21）省掉手写 `once.Do` 闭包 | 初始化函数 panic 会被视为未完成，后续调用会再次执行 |
| `sync.Cond` | 条件等待队列 | `Wait` 原子解锁并挂起，被唤醒后重新加锁；必须配 `Locker` | 没有超时与取消，必须自己加谓词循环；多数场景 channel 更简单 |
| `sync.WaitGroup` | 等待一组 goroutine 完成 | 1.25 起可用 `Go(f)` 一次完成 Add + 启动 + Done | `Add` 必须在 `Wait` 之前；不要复制已使用的 WaitGroup |
| `sync.Pool` | 临时对象复用 | 每 P 私有槽 + 共享链；victim cache 最多保留一轮 GC；`Get`/`Put` 之间建立 happens-before | 对象随时可能被 GC 丢弃，不能当缓存/连接池/状态存储；不可复制；适合复用临时 buffer |

`runtime/internal/sync` 对 Mutex 公平性的注释解释了「正常模式 vs 饥饿模式」的取舍：

```go
	// Mutex can be in 2 modes of operations: normal and starvation.
	// In normal mode waiters are queued in FIFO order, but a woken up waiter
	// does not own the mutex and competes with new arriving goroutines over
	// the ownership. New arriving goroutines have an advantage -- they are
	// already running on CPU and there can be lots of them, so a woken up
	// waiter has good chances of losing. In such case it is queued at front
	// of the wait queue. If a waiter fails to acquire the mutex for more than 1ms,
	// it switches mutex to starvation mode.
```

`sync.Pool` 的字段结构也能看出它的两层缓存：

```go
type Pool struct {
	noCopy noCopy

	local     unsafe.Pointer // local fixed-size per-P pool, actual type is [P]poolLocal
	localSize uintptr        // size of the local array

	victim     unsafe.Pointer // local from previous cycle
	victimSize uintptr        // size of victims array

	New func() any
}
```

所以 `Pool` 不是「一定命中」：一次 GC 会清空当前轮 local，上一轮 local 降级为 victim，再下一轮 GC 才彻底丢弃。它适合 `fmt` 缓冲这类「有就用、没有就新建」的临时对象；用 `Pool` 存数据库连接、长生命周期状态或需要 `Close` 的资源，都是错的。

### Context and Composition

`context.Context` 管的是**生命周期**而不是并发度：取消、超时、截止时间沿着调用树向下传播，父 context 取消后所有子 context 立即取消；`Value` 只应该放请求域的只读数据，不要塞进结构体字段，也不要用来做依赖注入。1.21 起还提供 `context.WithoutCancel`（保留值但脱离取消）、`WithCancelCause`/`WithDeadlineCause` 和 `AfterFunc`。

配套的组合件包括 [errgroup](/docs/CS/Go/Concurrency/errgroup.md)（一组任务 + 首个错误 + 自动取消）、[singleflight](/docs/CS/Go/Concurrency/singleflight.md)（合并同一 key 的并发请求）、[semaphore](/docs/CS/Go/Concurrency/semaphore.md)（并发上限）和 [Patterns](/docs/CS/Go/Concurrency/Patterns.md) 里的常见编排模板。

### Memory Model and Races

Go 内存模型用 happens-before 定义「一个 goroutine 对某变量的写，何时对另一个 goroutine 可见」。建立 happens-before 的来源主要有：goroutine 启动时创建方在 `go` 语句之前的操作先于新 goroutine；channel 的发送先于对应接收完成、关闭先于收到零值；`Mutex`/`RWMutex` 解锁先于下一次加锁；`sync.Once` 的 `Do` 返回先于任意 `Do` 的返回；`WaitGroup` 的 `Done` 先于 `Wait` 返回；原子操作表现为顺序一致（1.19 起内存模型与 C/C++/Java 等对齐，但只提供顺序一致原子，没有 relaxed 形式）。两个 goroutine 并发访问同一变量且至少一个是写、又没有 happens-before 关系，就是 data race。

`go test -race` 基于 ThreadSanitizer 动态检测**实际执行到**的竞态，能给出准确的读写栈，但没报不等于没有竞态（没跑到的交错不会报）；race 构建也会明显变慢、占用更多内存。细节与典型误判见 [MemoryModel](/docs/CS/Go/Concurrency/MemoryModel.md) 与 [RaceDetector](/docs/CS/Go/Concurrency/RaceDetector.md)。

### Concurrency Failure Taxonomy

「并发出问题了」通常被笼统说成死锁或竞态，但不同类型的现场、检测手段和修复方向完全不同：

| 类型 | 定义 | 典型成因 | 怎么发现 | 修复方向 |
| :--- | :--- | :--- | :--- | :--- |
| data race | 两个 goroutine 并发访问同一内存且至少一个写，没有 happens-before | 共享 map/slice 未加锁、闭包捕获循环变量、读写指针未同步 | `go test -race`；运行时 `fatal error: concurrent map writes` | 建立 happens-before：锁、channel、atomic 或把状态收进单一 owner |
| race condition | 逻辑结果依赖未受控的时序，即使每次访问都加了锁 | 先检查后执行、两个锁的获取顺序不一致、状态机竞态 | race 检测器不会报；靠复现、压力测试、`synctest`、状态机审查 | 把检查与修改合并到同一临界区或同一 owner goroutine |
| deadlock | 一组 goroutine 互相等待对方持有的资源，永远无法推进 | 锁顺序不一致、无缓冲 channel 双向等待、WaitGroup 计数错、`select` 漏退出分支 | 向进程发 `SIGQUIT` 或 `GOTRACEBACK=all` 拿全量栈；runtime 会在全部休眠时打印死锁 | 统一锁顺序；超时/取消；避免在持锁时阻塞 |
| livelock | goroutine 一直在运行/重试，但没有进展 | CAS 竞争反复失败、无退避重试风暴、两个 goroutine 互相礼让 | CPU 高但吞吐为零；trace 看到大量重试循环 | 随机退避、合并请求、排队或改用锁 |
| starvation | 某个 goroutine 长期拿不到 CPU、锁或调度机会 | 高频短任务抢占、锁正常模式下新来者插队、`runnext` 偏置 | 尾延迟毛刺；trace 看单 G 等待；pprof 看锁竞争 | 缩短临界区、分片、限制并发、依赖 Mutex 饥饿模式/调度公平性 |
| goroutine leak | goroutine 永久阻塞，且再也没有唤醒源 | 无接收者发送、结果 channel 无人读、父 ctx 取消后子任务仍阻塞 | `goroutine` profile 持续增长；1.27 `goroutineleak` profile | 每个阻塞点配对退出路径；用 `context` 贯穿；`errgroup` 收口 |

注意边界：data race 是内存模型层面的未定义行为，可能表现为「计数少 1」也可能看起来正常；race condition 是业务语义层面的时序错误，可能完全没有 data race（锁都在，但锁的范围不对）；goroutine leak 的 G 往往就阻塞在某把没人 unlock 的锁或被遗忘的 channel 上。先把现象归到正确类型，再选工具。

### Goroutine Leaks

goroutine 泄漏只有一种本质：G 永久阻塞在某个并发原语上（channel 收发、`Mutex`、`Cond`、`WaitGroup`、timer 等），且再也没有人会把它唤醒。常见来源是无接收者的发送、只返回不给缓冲的结果 channel、以及父 ctx 取消后子任务仍在向无缓冲 channel 写结果。1.27 转正的 `goroutineleak` profile 用 GC 可达性来判定：如果 G 阻塞在并发原语 P 上，而 P 从任何可运行 goroutine（或它们能唤醒的 goroutine）都不可达，那么 P 不可能被解锁，G 也就永远醒不过来；缺点是挂在全局变量上的原语仍然可能漏报。排查套路与典型泄漏模式见 [Goroutine](/docs/CS/Go/Concurrency/Goroutine.md)。

## Runtime

运行时是进程内部的「小操作系统」：它把语言层和并发层的承诺兑现成真实的线程、内存和事件循环。这一节先讲调度、定时器、网络轮询与监控线程；内存分配器和 GC 因为体量与权重单列为下一节。

### Scheduler and GMP

调度器要回答的是：用多少个内核线程（M）、以什么队列策略，把成千上万个就绪的 goroutine（G）分配给有限的逻辑处理器（P）执行，同时让阻塞的系统调用和网络 I/O 不拖垮 CPU 利用率。

![GMP 调度器全景](./img/go-gmp-scheduler.svg)

<p style="text-align: center;">图 4. GMP 调度器全景：中间 P 决定并行度，M 通过绑定/解绑执行，sysmon 与 netpoller 负责从外部把 G 叫醒。</p>

P 是调度的资源上下文，持有本地运行队列、`runnext` 槽、mcache 和 GC 标记缓存。`runtime/runtime2.go` 的 `p` 结构体里能看到它的队列容量：

```go
	// Queue of runnable goroutines. Accessed without lock.
	runqhead uint32
	runqtail uint32
	runq     [256]guintptr
	// runnext, if non-nil, is a runnable G that was ready'd by
	// the current G and should run next instead of what's in
	// runq if there's time remaining in the running G's time
	// slice.
```

调度循环是 `schedule → execute → gogo → 用户代码 → goexit → goexit0 → schedule`。`findRunnable` 按固定优先级找工作：本地队列 → 每 61 个调度 tick 看一眼全局队列 → 非阻塞 netpoll → 从别的 P 尾部偷一半（work stealing）→ 空闲标记 worker。找不到就休眠，等 `wakep`、netpoll 或 sysmon 把它叫醒。

**GOMAXPROCS 的默认值在 1.25 之后变了**。`schedinit` 里决定 P 数量的逻辑先看环境变量，否则走 `defaultGOMAXPROCS`：

```go
	var procs int32
	if n, err := strconv.ParseInt(gogetenv("GOMAXPROCS"), 10, 32); err == nil && n > 0 {
		procs = int32(n)
		sched.customGOMAXPROCS = true
	} else {
		// Use numCPUStartup for initial GOMAXPROCS for two reasons:
		//
		// 1. We just computed it in osinit, recomputing is (minorly) wasteful.
		//
		// 2. More importantly, if debug.containermaxprocs == 0 &&
		//    debug.updatemaxprocs == 0, we want to guarantee that
		//    runtime.GOMAXPROCS(0) always equals runtime.NumCPU (which is
		//    just numCPUStartup).
		procs = defaultGOMAXPROCS(numCPUStartup)
	}
	if procresize(procs) != nil {
		throw("unknown runnable goroutine during bootstrap")
	}
```

`defaultGOMAXPROCS` 在 Linux 上会把进程所在 cgroup 的 CPU 带宽限额也考虑进来：限额比逻辑 CPU 少时，取限额向上取整（至少 2）；且 sysmon 会在运行期周期性地重新计算并更新。`GOMAXPROCS` 环境变量或 `runtime.GOMAXPROCS` 一旦显式设置，`sched.customGOMAXPROCS` 置位，自动更新就不再覆盖它；`GODEBUG=containermaxprocs=0` 与 `updatemaxprocs=0` 分别关闭「容器感知」和「动态更新」。

几个基线默认值放在一张表里：

| 项 | Go 1.27 默认 | 说明 |
| :--- | :--- | :--- |
| P 数量 | `defaultGOMAXPROCS` | Linux 上取逻辑 CPU 与 cgroup CPU 限额的较小值；显式设置 GOMAXPROCS 后固定 |
| M 上限 | 10000 | `sched.maxmcount = 10000`，可用 `debug.SetMaxThreads` 调整 |
| G 初始栈 | 2KB | `stackMin = 2048`；Windows/Plan 9/iOS 另加系统保留区并向上取整，栈按需扩容，64 位上限 1GB |
| 本地 runq | 256 | 满 256 后批量迁出一半到全局队列 |
| 抢占时间片 | 10ms | `forcePreemptNS = 10ms`，由 sysmon 检查并发送抢占信号 |
| sysmon 休眠 | 20μs → 10ms | 空闲越久休眠越长，上限 10ms |

阻塞系统调用走 **handoff**：G 进入 `_Gsyscall` 时 P 变为 `_Psyscall`，sysmon 在超过时间片后用 `handoffp` 把 P 交给别的空闲 M；网络 I/O 则走 netpoller，G 直接挂起为 `_Gwaiting`，M 根本不会阻塞。抢占自 1.14 起改为基于信号的异步抢占，长循环或死循环里的 G 也会在 10ms 尺度被打断。调度细节与 `findRunnable` 源码分析见 [GMM](/docs/CS/Go/Runtime/GMM.md) 与 [Goroutine](/docs/CS/Go/Concurrency/Goroutine.md)。

### Scheduling Boundaries

调度器不是万能的，几条边界在排障时经常被忽略：

- **系统调用 vs 网络 I/O**：普通阻塞 syscall 会占住一个 M，sysmon 负责把 P 转交给别的 M；网络 fd 走 netpoller，G 挂起但不占 M。自己用 `syscall.Syscall` 直接阻塞（而不是 `net` 包）会把线程耗尽。
- **cgo 调用**：C 函数执行期间 M 留在 C 里，P 通过 `entersyscall` 释放；返回时 `exitsyscall` 需要等一个 P 名额，不能立刻拿到时会阻塞。高频 cgo 调用会放大切换成本，细节见 Toolchain 的 cgo 小节。
- **`runtime.LockOSThread`**：把当前 G 钉在 M 上，直到 `UnlockOSThread` 或 goroutine 退出；OpenGL、依赖线程局部存储的 C 库需要它。钉住后如果 G 阻塞或泄漏，对应的 M 也无法回收。
- **C 调用不可抢占**：Go 的异步抢占靠信号打断 Go 代码，正在执行的长 C 调用或部分汇编代码不会被 Go 调度器抢占；延迟敏感路径要限制单次 cgo 调用时长。
- **GOMAXPROCS 只是并行上限**：它限制能同时执行用户代码的 P 数，不限制 goroutine 数、channel 缓冲或并发连接数；限制并发要用 [semaphore](/docs/CS/Go/Concurrency/semaphore.md)、worker 池或 `SetMaxOpenConns`。
- **自旋 M 有上限**：`findRunnable` 会短暂自旋等待新 G；系统会限制正在自旋的 M 数量，避免空转烧 CPU，所以「多出来的线程」通常来自阻塞 syscall/cgo，而不是 P 的数量。

### Timers and Network Poller

**定时器**在 1.23 经历了一次重写：每个 P 维护自己的 timer 小根堆（`runtime/time.go` 的 `timers` 结构），不再有全局 `timerproc` goroutine；到点由 scheduler 或 netpoll 唤醒对应 G。`time.Timer`/`Ticker` 的 channel 是无缓冲的，`Reset`/`Stop` 之后不会再有陈旧的发送；未被引用的 timer 即使不 `Stop` 也能被 GC 回收。1.27 已永久移除 `GODEBUG=asynctimerchan`，新行为对所有模块生效。细节见 [timer](/docs/CS/Go/Runtime/timer.md)。

**网络轮询器（netpoller）** 把操作系统的多路复用封装成统一的 `netpoll`：Linux 用 epoll、BSD/macOS 用 kqueue、Windows 用 IOCP，接口约定写在 `runtime/netpoll.go` 的注释里（`netpollinit`、`netpollopen`、`netpoll(delta)`、`netpollBreak` 等）。`net.Conn` 的读写最终落到 `runtime_pollWait`：fd 未就绪时把当前 G 挂起为 `_Gwaiting`，M 去跑别的 G；fd 就绪后 netpoll 把 G 重新置为 `_Grunnable` 放回调度队列。因此「一万个阻塞在网络读上的 goroutine」只占 Goroutine 和内存，不占线程。细节见 [netpoller](/docs/CS/Go/Runtime/netpoller.md) 与 [net](/docs/CS/Go/Runtime/net.md)、[IO](/docs/CS/Go/Runtime/IO.md)。

### sysmon

**sysmon** 是启动时创建的独立 M，不绑定 P，休眠时间从 20μs 翻倍到 10ms。它负责：抢占运行超过 10ms 时间片的 G、把阻塞在 syscall 超过阈值的 P `retake`/`handoffp`、在没有 P 活跃时触发 netpoll、在 1.25+ 周期性触发 GOMAXPROCS 的自动更新，以及保证两分钟没有 GC 时强制触发一次。源码与流程见 [sysmon](/docs/CS/Go/Runtime/sysmon.md)。

## Memory and GC

内存分配器和垃圾回收器是运行时里最重的两块，也最容易把「GC 参数」和「RSS 现象」混为一谈。这一节按「分配 → 触发 → 标记清扫 → 归还 OS」一条链路排开。

![分配器与 GC 的一条链](./img/go-alloc-gc-path.svg)

<p style="text-align: center;">图 5. 从 new 到回收：按对象大小走三条分配路径，GC 并发三色标记，最后由 scavenger 把空闲页还给操作系统。</p>

### Memory Allocator

Go 的分配器借鉴 TCMalloc 的三级缓存，但按对象大小分档更细。分配入口是 `mallocgc`，路径可以按大小分成三条：

| 档位 | 大小 | 分配路径 | 备注 |
| :--- | :--- | :--- | :--- |
| tiny | `< 16B` | tiny allocator，把多个无指针小对象合并进一块 | 合并减少小对象数量 |
| small | `16B ~ 32KB` | mcache（每 P 私有）→ mcentral（每档一把锁）→ mheap | size class 从 8B 到 32768B，共 67 档 |
| large | `> 32KB` | mheap 直接按 8KB 页分配 | 页再组成 mspan |

堆内存以 arena 为单位管理：64 位非 Windows 平台每个 arena 64MB，Windows 为 4MB；`mspan` 是分配与 GC 的基本单位，记录起始页、页数、size class 和 mark/alloc 位图。对象落在栈上还是堆上由编译器的逃逸分析决定：返回局部变量的指针、接口装箱、闭包捕获、切片扩容、传参给无法内联的函数都可能让对象「逃逸」到堆上；`go build -gcflags=-m` 可以看到逃逸决策。

1.27 的分配器多了一条快路径：编译器为小于 80B 的分配按 size class 生成专用调用，绕开 `mallocgc` 里的一串分支。`runtime/malloc.go` 对启用条件写得很清楚：

```go
// sizeSpecializedMallocEnabled is the set of conditions where we enable the size-specialized
// mallocgc implementation: the experiment must be enabled, and none of the sanitizers should
// be enabled. The tables used to select the size-specialized malloc function do not compile
// properly on plan9, so size-specialized malloc is also disabled on plan9.
const sizeSpecializedMallocEnabled = goexperiment.SizeSpecializedMalloc && GOOS != "plan9" && !asanenabled && !raceenabled && !msanenabled && !valgrindenabled
```

按 1.27 发布说明，这条路径让部分小于 80B 的分配成本最多降低 30%，实际程序整体收益约 1%，代价是二进制增大约 60KB；开启 `-race` 或地址消毒器时自动退回通用 `mallocgc`；`GOEXPERIMENT=nosizespecializedmalloc` 可临时关闭。更多细节（mspan/mcentral 锁、逃逸分析案例）见 [memory](/docs/CS/Go/Runtime/memory.md)。

### Garbage Collection

Go 的 GC 是**并发三色标记 + 混合写屏障**：对象分白（未发现）、灰（已发现未扫描）、黑（已发现且已扫描），标记与用户 goroutine 并发执行，靠写屏障保证并发期间不漏标；只有标记开始（mark setup）与标记终止（mark termination）两处短暂 STW。它不移动对象（无压缩）、不分代，用分配器的 size class 消解碎片。

GC 何时启动由两件事共同决定。`GOGC` 决定堆增长目标，`runtime/mgcpacer.go` 里的默认值一目了然：

```go
func readGOGC() int32 {
	p := gogetenv("GOGC")
	if p == "off" {
		return -1
	}
	if n, err := strconv.ParseInt(p, 10, 32); err == nil {
		return int32(n)
	}
	return 100
}
```

`GOGC=100` 表示上次 GC 结束时存活堆为 H，则在存活堆增长到约 2H（并遵守最小堆 4MB）时触发下一轮；`GOGC=off` 关闭基于增长目标的触发。`GOMEMLIMIT` 是软内存上限（默认 `math.MaxInt64`，即不限），与 `GOGC` 可以同时设置：pacer 会按标记速度动态调节触发时机与辅助标记（mutator assist）强度，当用户 goroutine 分配太快时，分配路径会反过来帮忙做标记，避免堆失控。`runtime/mgcpacer.go` 的 `readGOMEMLIMIT` 只从环境变量或 `debug.SetMemoryLimit` 读取，**不会自动读取容器 cgroup 的内存限额**。官方调优指南见 [GC](/docs/CS/Go/Runtime/GC.md)。

1.26 起默认启用的 **Green Tea GC** 改的正是「标记扫描怎么扫」。`runtime/mgcmark_greenteagc.go` 开头的注释概括了它的核心思路：

```go
// Green Tea mark algorithm
//
// The core idea behind Green Tea is simple: achieve better locality during
// mark/scan by delaying scanning so that we can accumulate objects to scan
// within the same span, then scan the objects that have accumulated on the
// span all together.
//
// By batching objects this way, we increase the chance that adjacent objects
// will be accessed, amortize the cost of accessing object metadata, and create
// better opportunities for prefetching. We can take this even further and
// optimize the scan loop by size class (not yet completed) all the way to the
// point of applying SIMD techniques to really tear through the heap.
```

实现上用两套位图 marks/scans 与 FIFO 的 span 队列，把同一 span 上的待扫描对象攒批扫描，从而提升局部性与大堆下的扩展性；它仍是精确的三色标记，不改变收集语义。1.27 的 `internal/buildcfg/exp.go` 把 `GreenTeaGC` 写进了默认基线，无需再设 `GOEXPERIMENT=greenteagc`。

与 GC 配套的还有 1.27 转正的**goroutine 泄漏剖析**。`runtime/pprof/pprof.go` 注册了新的 profile 类型：

```go
var goroutineLeakProfile = &Profile{
	name:  "goroutineleak",
	count: runtime_goroutineleakcount,
	write: writeGoroutineLeak,
}
```

它通过 GC 的可达性判断「阻塞在并发原语上的 goroutine 是否还有机会被唤醒」，可通过 `/debug/pprof/goroutineleak` 或 `pprof.Lookup("goroutineleak")` 采集；适合定位无接收者发送、锁永久等待这类泄漏，对经由全局变量仍可达的阻塞原语可能漏报。GC 的完整阶段、写屏障与标记流程见 [GC](/docs/CS/Go/Runtime/GC.md)，分配器视角见 [memory](/docs/CS/Go/Runtime/memory.md)。

### Scavenger, RSS and Memory Metrics

清扫（sweep）只是把对象占的 span 还给分配器，**并没有把物理页还给操作系统**；真正让 RSS 下降的是 scavenger。`runtime/mgcscavenge.go` 的开头把两条路径讲得很清楚：

```go
// Scavenging in Go happens on two fronts: there's the background
// (asynchronous) scavenger and the allocation-time (synchronous) scavenger.
//
// The former happens on a goroutine much like the background sweeper which is
// soft-capped at using scavengePercent of the mutator's time, based on
// order-of-magnitude estimates of the costs of scavenging. The latter happens
// when allocating pages from the heap.
```

背景 scavenger 在后台 goroutine 里运行，受 `scavengePercent` 的 CPU 软上限约束；同步 scavenger 在分配页面时触发，例如接近内存上限或堆增长。它有两个目标：未设置 `GOMEMLIMIT` 时让 RSS 跟随堆目标；设置 `GOMEMLIMIT` 时让已提交内存（`mappedReady`）压到限额以下。为了不破坏局部性，背景与堆增长触发的归还只处理「至少一个完整 GC 周期内都不密集」的 chunk；而为了内存限额或 `debug.FreeOSMemory` 时会强制归还（忽略 dense 启发式）。

归还方式与平台有关：Linux 默认 `madvdontneed=1`，对应 `MADV_DONTNEED`，RSS 会立即反映；设 `GODEBUG=madvdontneed=0` 则改用更高效的 `MADV_FREE`，内核只在内存压力下才真正回收，RSS 看起来不会马上下降。BSD 与 Illumos/Solaris 默认 `MADV_FREE`，需要 `madvdontneed=1` 才用 `MADV_DONTNEED`。

RSS 涨上去不降，按概率排查这几类原因：

| 可能原因 | 怎么确认 | 处理 |
| :--- | :--- | :--- |
| 存活堆本身就大（泄漏或缓存无上限） | `heap` profile 看 `inuse_space` 是否持续上涨；检查全局 map/切片/slice 截断拖住大数组 | 修泄漏；给缓存加 LRU/上限；避免长串切小片段 |
| `GOGC=100` 保留约 2 倍存活堆的余量 | `gctrace=1` 或 runtime/metrics 看 `heap/objects` 与 `heap/released` 比例 | 调低 `GOGC`（换 CPU）或给 `GOMEMLIMIT` 设软上限 |
| scavenger 还没追上或受软上限限制 | `gctrace=1` 观察是否持续 scavenge；对比 `heap/released` 与 `heap/objects` | 给 `GOMEMLIMIT`；必要时 `debug.FreeOSMemory()` 强制归还（有 CPU 代价） |
| 归还方式是 `MADV_FREE` | 检查是否设置了 `GODEBUG=madvdontneed=0`，或平台默认 `MADV_FREE` | Linux 保持默认 `madvdontneed=1`；BSD 显式设为 1 |
| 堆外内存：cgo、线程栈、运行时元数据、内核记账 | `runtime/metrics` 的 `memory/classes` 与容器 `memory.current` 对比；看进程 `/proc/self/smaps` | 这部分不归 GC 管，限制 cgo/并发连接，给容器留余量 |

可直接接入监控的 `runtime/metrics` 名字包括：`/memory/classes/heap/objects:bytes`（堆对象字节）、`/memory/classes/heap/released:bytes`（已归还 OS 的字节）、`/gc/gogc:percent`、`/gc/gomemlimit:bytes`、`/sched/gomaxprocs:threads`、`/sched/latencies:seconds`（调度延迟直方图）、`/sync/mutex/wait/total:seconds`（互斥锁等待总时长）。Prometheus 的 Go collector 与 OpenTelemetry 的运行时指标多建立在同一组 `runtime/metrics` 数据上；不要把 `heap_alloc`（已分配）当作 RSS，也不要用 `debug.FreeOSMemory` 代替容量规划。

## Toolchain

工具链层决定「源码怎么变成产物、依赖怎么定版、C 代码怎么接进来、交叉编译怎么成立」。这一层的问题往往表现为构建变慢、二进制变大、依赖漂移或链接失败，但它们的根源经常能追到编译期决策（内联、逃逸、PGO）和 ABI 边界。

### Compile Pipeline

`cmd/compile/README.md` 把编译器分成七个阶段，每个阶段对应一个内部包：

| 阶段 | 内部包 | 做什么 |
| :--- | :--- | :--- |
| 1. Parsing | `syntax` | 词法分析、语法分析，构造语法树（含位置信息，供报错与调试信息使用） |
| 2. Type checking | `types2` | 类型检查（编译器内置的 `go/types` 端口，使用 syntax 的 AST） |
| 3. IR construction | `noder` / `ir` / `types` | Unified IR：把 syntax 与 types2 表示转成编译器中端 IR，也用于导入导出与内联 |
| 4. Middle end | `inline` / `devirtualize` / `escape` | 死代码消除、提前去虚化、函数内联、逃逸分析 |
| 5. Walk | `walk` | 求值顺序、语法糖降级：`switch` 变跳转表，map/channel 操作替换为 runtime 调用 |
| 6. Generic SSA | `ssagen` / `ssa` | 转静态单赋值形式，应用函数 intrinsics 与机器无关优化（DCE、nil 检查消除、分支消除等） |
| 7. Machine code | `ssa` lower + `cmd/internal/obj` | 降级到目标架构、架构相关优化、寄存器分配、栈帧布局与指针活跃性分析，最终生成 obj |

编译产物除了目标文件，还有供下游包使用的 export data（包含导出声明、可内联函数 IR、可跨包实例化的泛型函数 IR，以及逃逸分析摘要）。1.22 起编译器把去虚化与内联交错进行；PGO（`-pgo=auto`，默认读取 `default.pgo`）会用真实 profile 的热点信息指导内联与去虚化，官方数据是典型程序有 2%~14% 的运行时收益。编译器与逃逸分析案例见 [compile](/docs/CS/Go/Toolchain/compile.md)。

### Linker and Artifacts

`cmd/link` 把主包与依赖的 `.a` 归档、runtime 合并成可执行文件。它有两种链接模式：**内部链接**完全由 Go 自己的链接器生成最终二进制；**外部链接**把目标文件交给系统链接器（gcc/clang），在需要 libc、C 库或特定平台 ABI 时使用。`cmd/cgo/doc.go` 的规则是：纯 Go 程序默认走内部链接；一旦引入 cgo 且依赖了 libc 之外的库等情况，通常选择外部链接；可以用 `-linkmode=internal|external` 强制覆盖。常见 `-buildmode` 包括 `exe`（默认）、`c-archive`、`c-shared`、`plugin`、`pie`、`shared`，把 Go 编译成 C 库给别的语言调用时就是前两者。

产物里值得关注的东西：

- **静态二进制**：`CGO_ENABLED=0` 时整个程序是纯 Go 静态二进制，不依赖 libc，适合放进 `scratch` 或 distroless 镜像；一旦开启 cgo，产物默认动态链接，镜像里要带对应的运行时库。
- **可复现与路径隐私**：`-trimpath` 去掉编译期绝对路径，利于复现构建，也避免把开发机目录泄露进二进制；构建 ID 与 VCS 信息会记录在产物里。
- **构建信息**：`go version -m ./demo` 会列出工具链版本、主模块、全部依赖版本以及 `GOOS`/`GOARCH`/`CGO_ENABLED`/`-trimpath`/`vcs.revision`/`vcs.modified` 等设置，运行时可以用 `runtime/debug.ReadBuildInfo()` 读取同一份数据；这是线上核对版本与依赖最快的方式。
- **裁剪符号**：`-ldflags="-s -w"` 去掉符号表与 DWARF，能明显缩小体积，但会让调试、部分符号化与堆栈可读性变差；生产是否使用要权衡，不要默认当成优化。
- **链接器开关**：`-checklinkname=1` 是默认值，只允许已知的白名单 `//go:linkname`；`-X importpath.name=value` 可在链接期注入字符串变量（只适用于未初始化或常量初始化的变量），不要把 `-X` 当作配置注入的常规手段。

### cgo and unsafe

cgo 让 Go 调用 C，但调用链比普通函数复杂得多。`runtime/cgocall.go` 开头的注释描述了完整路径：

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

要点：cgo 调用期间 G 进入 `_Gsyscall`，P 可以被 handoff 给别的 M，但执行 C 代码的那个 M 仍然被占住；调用返回时 `exitsyscall` 还要等一个 P 名额。回调走的 `cgocallback` 会切回原 G 的栈，并先 `exitsyscall` 再执行 Go 回调。因此 cgo 不是「零成本 FFI」：1.26 把 cgo 调用开销降低了约 30%，但高频小调用、深回调、`runtime.LockOSThread` 仍会放大延迟与线程数。

使用边界：

- **指针规则**：传给 C 的 Go 指针所指向的内存里不能再包含 Go 指针；C 代码不得在调用返回后继续持有 Go 指针（除非用 1.21 的 `runtime.Pinner` 固定，并在 C 不再使用后 `Unpin`）；违反规则会触发 `cgocheck`（默认级别 1）报错，`GOEXPERIMENT=cgocheck2` 提供更彻底的检查。
- **`CGO_ENABLED`**：本地有 C 工具链时默认开启；交叉编译通常显式设为 0；设为 0 后 `net` 包改用纯 Go DNS 解析器，`os/user` 等包的行为也会不同。
- **`unsafe` 的边界**：`unsafe.Pointer` 的合法转换规则（`*T` ↔ `unsafe.Pointer` ↔ `*U`、`uintptr` 只在同表达式内转回指针）必须遵守；`unsafe.String`、`unsafe.SliceData`、`unsafe.StringData`（1.20 起）可以零拷贝构造 string/切片，但底层内存的生命周期与可变性要自己保证。`go vet` 的 `unsafeptr` 检查与构建期的 `checkptr`（`-race` 自动开启，也可 `-gcflags=all=-d=checkptr`）能抓一部分错误，但不是证明。
- **消毒器**：`go build -race` 覆盖 Go 内存访问竞态；C 侧问题用 `-asan`、`-msan` 配合 C 编译器消毒器定位；`unsafe`/cgo 导致的越界、悬垂指针不会被常规 GC 发现。

### Modules and Dependency Management

Go 的模块系统用 **MVS（Minimal Version Selection）** 选定依赖版本：每个 `go.mod` 声明自己需要的最低版本，最终构建使用所有路径中要求的最高版本，而不是「最新版本」或「恰好版本」。`go.sum` 保存校验和（包括间接依赖），由工具链维护，不要手改。几个常用动作：

```shell
go mod tidy          # 补齐缺失依赖、移除未使用依赖，并更新 go.sum
go list -m all       # 列出最终选中的模块版本（验证 MVS 结果）
go mod graph         # 查看模块依赖图，定位版本被谁抬高
go mod verify        # 校验本地模块缓存与 go.sum 是否一致
go work init ./a ./b # 多模块工作区（go.work），本地联调不发布也能互相替换
go get pkg@v1.2.3    # 修改 go.mod 中的 require 版本
go get -tool pkg     # Go 1.24+：把工具作为 tool 依赖写进 go.mod
```

环境变量方面：`GOPROXY` 控制模块代理（可用逗号分隔多个源，`direct` 表示直连），`GOSUMDB`/`GONOSUMDB` 控制校验数据库，`GOPRIVATE`/`GONOPROXY` 控制私有模块的代理与校验路径，`GOVCS` 限制允许的版本控制工具，`GOMODCACHE` 是模块缓存；`GOTOOLCHAIN=auto`（默认）会在模块要求更高 Go 版本时自动切换工具链，也可写成 `go1.27.5` 固定版本，离线或受控 CI 可设 `local`。细节见 [Module](/docs/CS/Go/Toolchain/Module.md)，供应链安全视角见本页 Security。

### Cross Compilation and Build Constraints

交叉编译的关键是「纯 Go」与「构建约束」两件事：只要不引入 cgo，`GOOS`/`GOARCH` 可以在任意平台组合上直接产出目标平台二进制；引入 cgo 就需要对应的 C 交叉工具链。常用命令：

```shell
go tool dist list     # 列出支持的全部 GOOS/GOARCH 组合
GOOS=linux GOARCH=arm64 CGO_ENABLED=0 go build -trimpath -o demo-linux-arm64 .
GOOS=windows GOARCH=amd64 go build -o demo.exe .
```

构建约束有两种写法：文件名后缀（`foo_linux.go`、`foo_amd64.go`）和文件顶部的 `//go:build` 表达式。`//go:build linux && amd64` 只在目标平台匹配时编译该文件；1.19 起支持 `unix` 约束；1.20 起还有架构特性标签（如 `amd64.v2`）用于按 CPU 特性选择实现。自定义标签用 `go build -tags=...`，但不要把构建标签当作运行时配置——它改变的是编译期选中的文件集合，会直接影响构建缓存与产物。`go list -f` 可以在不构建的情况下查看某目标平台会使用哪些文件。

### Code Generation, Formatting and Static Checks

- **`go generate`**：扫描包里形如 `//go:generate` 的注释并执行命令，工作目录是包目录，环境里带好 `GOROOT` 等变量；它**不会**在 `go build` 时自动运行，生成产物应当提交或在 CI 里显式执行。1.24 起可用 `go get -tool` 把生成器固定为模块的 `tool` 依赖，再用 `go tool <name>` 调用，避免「全局装了个版本不确定的 stringer」。
- **格式化与文档**：`gofmt` 是唯一格式标准；`go doc package@version` 可以查指定模块版本，`go doc -ex` 列出可运行示例。
- **`go vet`**：内置一组分析器（copylocks、printf、atomic、nilfunc、lostcancel、structtag、unreachable、unsafeptr 等），能抓常见错误但不替代测试。1.27 起 `go test` 默认额外运行 `stdversion` 检查，报告使用了高于当前模块 `go` 版本标准的符号。
- **`go fix`**：1.27 的 modernizers 包括 `atomictypes`（旧式 `atomic` 函数改类型化原子）、`embedlit`、`slicesbackward`、`unsafefuncs`（旧式 unsafe 指针转换改新 API），另有 `waitgroupgo` 等；它只做语法级安全改写，改完仍要跑测试与 `go vet`。
- **第三方静态检查**：`staticcheck`/`golangci-lint` 补足 vet 不覆盖的规则；`govulncheck` 基于调用图做依赖漏洞扫描（见 Security）；`go vet` 和 `govulncheck` 都可以作为 `tool` 依赖固定版本。

### ABI, Assembly and linkname

Go 源码函数使用内部的 **ABIInternal**（寄存器传递参数/返回值，寄存器分配随版本变化），汇编与外部工具使用稳定的 **ABI0**（栈传递）。`cmd/compile/abi-internal.md` 开头写明了这个分界：

```
This document describes Go’s internal application binary interface
(ABI), known as ABIInternal.
Go's ABI defines the layout of data in memory and the conventions for
calling between Go functions.
This ABI is *unstable* and will change between Go versions.
If you’re writing assembly code, please instead refer to Go’s
assembly documentation (/doc/asm.html), which describes Go’s stable
ABI, known as ABI0.
```

1.27 的默认实验基线里 `RegabiWrappers` 与 `RegabiArgs` 在支持的平台上为 true，即默认启用寄存器 ABI；ABIInternal 与 ABI0 之间由透明 wrapper 互相调用。普通业务代码不需要关心 ABI，只有四类场景要：手写 Go 汇编、`//go:linkname`、依赖结构体内存布局的 `unsafe` 代码、以及用外部工具直接调用 Go 函数。

`//go:linkname` 用来把本地符号绑定到任意包符号，绕过正常的导出规则甚至类型安全。编译器的约束是：**只有导入过 `"unsafe"` 的文件里才会启用**；链接器的默认开关 `-checklinkname=1` 只放行已知的、被广泛使用的 linkname，1.23 起这是默认收紧状态；`-checklinkname=0` 会放开全部检查，不应进入生产构建。除标准库与极少数性能敏感库外，不要把 linkname 当作访问未导出符号的常规手段。汇编细节与 Go 调用约定见 [compile](/docs/CS/Go/Toolchain/compile.md)、[Pointer](/docs/CS/Go/Language/Pointer.md)。

## Engineering and Ecosystem

工程与生态层把前四层组合成可交付的系统：标准库先提供最小可用的骨架，框架在其上做路由、治理与传输优化，测试与剖析回答「对不对、快不快、为什么慢」，生产运行决定进程在容器里能不能稳定退出。

### Standard Library Backbone

标准库不是「框架的替补」，而是框架与业务代码共同依赖的语义地基。先把最常用的包放在一张图上：

| 包 | 提供什么 | 边界与常见误区 |
| :--- | :--- | :--- |
| `net/http` | HTTP 服务器/客户端、`ServeMux`（1.22 起支持方法与通配符路径段）、`Server.Shutdown` 优雅关闭 | 默认无超时，必须显式设置 `ReadHeaderTimeout`/`ReadTimeout`/`WriteTimeout`/`IdleTimeout` 与客户端 `Timeout`；`Shutdown` 不等待被 hijack 的连接（WebSocket 要自己通知）；`http.ErrAbortHandler` 的 panic 不会被 recover |
| `net`、`net/netip` | TCP/UDP/Unix socket、DNS 解析、`netip` 值类型地址 | 底层走 netpoller；`CGO_ENABLED=0` 走纯 Go 解析器；`net.Conn` 要设 deadline 或由 context 驱动关闭 |
| `io`、`bufio`、`bytes`、`strings` | `Reader`/`Writer` 组合、缓冲、`strings.Builder` | `bufio.Scanner` 默认单 token 上限 64KB，超长行会报 `token too long`，需 `Scanner.Buffer` 或换 `Reader`；`io.Copy` 可能走 `WriterTo`/`ReaderFrom` 快路径 |
| `encoding/json`、`encoding/json/v2`、`encoding/json/jsontext` | JSON 编解码；1.27 起 v1 由 v2 实现支撑，v2 与底层 token 流 `jsontext` 一并转正 | v2 默认更严格：拒绝非法 UTF-8 与对象内重复键；v1 保持旧行为但错误文案可能变化；需要旧语义时用 v2 的 `Options` 显式配置 |
| `database/sql` | 数据库连接池、事务、`Row`/`Rows` 扫描 | 不是 ORM；连接池要配 `SetMaxOpenConns`/`SetMaxIdleConns`/`SetConnMaxLifetime`；`Rows` 必须 `Close`；查询用 `QueryContext` 传取消 |
| `log/slog`（1.21+） | 结构化日志、等级、`Handler` 接口 | 标准库只提供 `TextHandler`/`JSONHandler`，生产处理器与采样由框架/第三方提供；库代码不要写死全局默认 logger |
| `time`、`context` | 单调时钟、定时器、取消与截止时间 | 循环里 `time.After` 会不断创建 timer；`context.Value` 只放请求域只读数据；`WithCancel` 的 `cancel` 一定要调用 |
| `crypto/*`、`crypto/tls`、`crypto/fips140` | 标准密码学实现、TLS 1.2/1.3 客户端与服务端、FIPS 140-3 模式 | 默认最低 TLS 1.2；1.27 新增 `crypto/mldsa`、TLS 1.3 的 ML-DSA 签名与 ML-KEM1024；不要用 `math/rand/v2` 生成密钥；安全细节见 Security |
| `os`、`os/exec`、`os/signal` | 文件/进程/信号；1.24 起 `os.Root` 限定目录树访问；`signal.NotifyContext` | `os.Exit`/`log.Fatal` 跳过 defer；`exec.Command` 不接受 shell，避免拼接命令字符串；`os.Root` 不是完整沙箱，见 Security |
| `reflect`、`runtime/*` | 运行时类型元数据、GC/调度指标、pprof、trace、`runtime/debug` | `reflect` 走动态路径且可能分配，热路径用代码生成或手写实现；`runtime/metrics` 是稳定指标接口；`debug.ReadBuildInfo` 读构建信息 |
| `slices`、`maps`、`cmp`、`iter`、`errors`、`sync`、`weak` | 泛型集合操作、迭代器、错误树、同步原语、弱引用与清理 | `slices`/`maps` 不能替代业务约束校验；`weak` 与 `runtime.AddCleanup`（1.24）用于对象回收通知，不要依赖 finalizer 式的时序 |

### Testing Methodology

测试不只是「写几个 `TestXxx`」，而是把可重复性、并发正确性和边界输入变成可持续运行的证据：

- **表格驱动 + 子测试**：用 `t.Run` 给每个用例命名，失败时能精确定位；并行用例在测试函数体里先 `t.Parallel()`，1.22 起循环变量每轮新建，不再需要手动复制。
- **隔离与清理**：`t.TempDir()`、`t.Setenv()`、`t.Cleanup()`、`t.Context()` 让清理按栈顺序自动执行；不要在测试间共享可变全局状态。
- **HTTP 与外部依赖**：`net/http/httptest` 起本地测试服务器或 `ResponseRecorder`；数据库/消息队列用接口抽象加可控 fake，外部服务不可达时用 `testing.Short()` 或构建标签跳过。
- **模糊测试**：`FuzzXxx(f *testing.F)` 写种子输入，`go test -fuzz=FuzzParse -fuzztime=30s` 自动变异；失败输入会写入 `testdata/fuzz` 语料并进入回归；模糊测试消耗 CPU 与磁盘（`$GOCACHE/fuzz`），CI 要限时限量。
- **并发测试**：`go test -race -count=1` 是并发改动的底线；`-shuffle=on` 暴露用例间顺序依赖；`-coverprofile` 加 `go tool cover -func` 看覆盖缺口；覆盖率不是正确性证明。
- **虚拟时间**：1.25 转正的 `testing/synctest` 让超时、定时器和 goroutine 生命周期在受控 bubble 里确定性执行，不需要真的等秒级时间：

```go
func TestTime(t *testing.T) {
	synctest.Test(t, func(t *testing.T) {
		start := time.Now() // 总是 2000-01-01 UTC 的午夜
		go func() {
			time.Sleep(1 * time.Second)
			t.Log(time.Since(start)) // 总是 1s
		}()
		time.Sleep(2 * time.Second) // 上面的 goroutine 会先于这次 Sleep 返回而运行
		t.Log(time.Since(start))    // 总是 2s
	})
}
```

`synctest` 的约束是「bubble 内自包含」：不要碰网络、外部进程和 bubble 外的 goroutine；时间只在 bubble 内所有 goroutine 都 durably blocked 时前进；全部阻塞且无人能唤醒时会以死锁 panic。它把「等 3 秒再断言」的慢测试变成微秒级确定性测试，也适合验证取消传播与泄漏。常用参数汇总：

```shell
go test ./... -race -count=1            # 开竞态检测，禁用缓存
go test ./... -run TestFoo -v           # 只跑匹配的测试
go test ./... -shuffle=on               # 随机化测试顺序
go test ./... -bench . -benchmem        # 跑基准并统计每次分配
go test -fuzz FuzzParse -fuzztime=30s   # 模糊测试 30 秒
go test ./... -coverprofile=cover.out   # 覆盖率
go tool cover -func=cover.out           # 按函数看覆盖率
```

### Performance and Profiling

性能工作的顺序是「先建立可复现的测量，再定位资源去向，最后改代码并用同一测量验证」，不是凭直觉调参数。

**基准测试**：1.24 起推荐 `for b.Loop()`；它在第一次调用时重置计时器、返回 false 时停止计时，并把循环内参数与返回值保持存活，防止编译器把循环体优化掉：

```go
func BenchmarkParse(b *testing.B) {
	for b.Loop() {
		Parse(input)
	}
}
```

基准陷阱与口径：每次运行至少 `-count=5` 并用 `benchstat`（`golang.org/x/perf/cmd/benchstat`）比较分布，不要拿单次 `ns/op` 下结论；需要看分配时加 `-benchmem` 或在测试里 `b.ReportAllocs()`；把 setup 与 cleanup 放在循环外，必要时用 `b.StopTimer`/`b.StartTimer`；避免在基准里混入日志、锁竞争或一次性初始化。`go test -bench` 默认执行一次，`-benchtime=1s` 控制采样时长。

**编译期性能观察**：`go build -gcflags=-m` 打印逃逸分析决策，`-m=2` 给出更详细原因（例如「moved to heap: x」）；同一组参数也能看到内联决策。看到热路径里本应留在栈上的对象逃逸到堆，再从代码上消除（减少接口装箱、避免把局部变量地址逃出、拆分大函数降低内联成本），通常比事后调 GOGC 更有效。

**PGO**：1.21 起 `-pgo=auto` 成为默认，只要主包目录下存在 `default.pgo` 就会自动用于构建。流程是：从生产采集 CPU profile（`/debug/pprof/profile`）→ 放到主包目录命名为 `default.pgo` → 正常 `go build`；编译器据此增强热点内联与去虚化，官方给出的典型收益是几个百分点到十几个百分点，因负载而异。用 `-pgo=off` 可关闭做对照；PGO 不会改变程序语义，但会改变二进制布局与内联后的堆栈。

**剖析工具**分成两类，见 [Tool](/docs/CS/Go/Toolchain/Tool.md)：**pprof 回答「资源花在哪个函数上」**，基于采样；**trace 回答「一段时间内调度器和 goroutine 发生了什么」**，记录事件流，1.25 起提供 `runtime/trace.FlightRecorder`，把 trace 持续写进内存环形缓冲，出事时再落盘。

| profile | 观测内容 | 入口 |
| :--- | :--- | :--- |
| `cpu` | CPU 采样（约 10ms 一次） | `/debug/pprof/profile?seconds=30` |
| `heap` / `allocs` | 当前堆内存 / 累计分配 | `/debug/pprof/heap` |
| `goroutine` | 所有 goroutine 的栈 | `/debug/pprof/goroutine?debug=2` |
| `goroutineleak` | 因 GC 不可达而永久阻塞的 goroutine（1.27 转正） | `/debug/pprof/goroutineleak` |
| `threadcreate` | 创建 OS 线程的栈 | `/debug/pprof/threadcreate` |
| `block` / `mutex` | 阻塞等待 / 锁竞争 | `runtime.SetBlockProfileRate` / `SetMutexProfileFraction` |
| `trace` | 调度、GC、syscall、网络事件时间线 | `/debug/pprof/trace?seconds=5` |

两个容易忽略的观测增强：一是 **pprof label**，用 `pprof.WithLabels`/`pprof.Do` 把租户、路由、任务类型挂到 goroutine 上，CPU/heap/goroutine profile 都能按 label 拆分，1.27 起 `go 1.27+` 模块的 traceback 头部行也会带 goroutine labels（`GODEBUG=tracebacklabels=0` 可关闭，避免敏感标签泄露到日志）；二是 **`runtime/metrics`**，它把 GC 周期、堆分类、调度延迟、锁等待等做成稳定名字的指标，可直接导出到 Prometheus/OpenTelemetry，比解析 `gctrace` 文本更适合长期监控。`go tool trace -http=:6060` 自 1.27 起只监听 localhost，要对外暴露必须显式写地址。

### Frameworks

框架都建在上面几层之上，选型前先问清楚项目要的是「薄 HTTP 封装」「高性能传输」还是「微服务治理」：

| 框架 | 定位 | 网络层 | 适合场景 |
| :--- | :--- | :--- | :--- |
| `net/http` | 标准库 HTTP 服务器/客户端，1.22 起路由支持方法与通配符段 | 标准 net | 依赖最小、接口简单的服务 |
| [Gin](/docs/CS/Go/Engineering/Framework/Gin.md)（v1.12.0） | 薄封装：radix 路由 + 中间件 + 绑定/校验/渲染 | `net/http` | REST API 快速开发 |
| [Echo](/docs/CS/Go/Engineering/Framework/Echo.md) | 与 Gin 同档的薄封装 Web 框架 | `net/http` | 偏好 Echo 风格的 API 服务 |
| [Hertz](/docs/CS/Go/Engineering/Framework/Hertz.md)（v0.10.6） | 字节 CloudWeGo 高性能 HTTP 框架，分层可插拔、IDL 驱动 | 默认自研 Netpoll，可切 `net` | 大流量微服务 |
| [Iris](/docs/CS/Go/Engineering/Framework/Iris.md)（v12.2.11） | 大而全：路由、MVC、DI、Session、视图、WebSocket 内置 | `net/http` | 想要一体化框架且能接受 v12 已冻结 |
| [Kratos](/docs/CS/Go/Engineering/Framework/Kratos.md)（v3.0.0） | 微服务治理：Protobuf 契约同时生成 HTTP/gRPC，注册发现、配置、治理组件可插拔 | `net/http` + gRPC | 微服务体系 |
| [gnet](/docs/CS/Go/Engineering/Framework/gnet.md) | 事件驱动传输层框架，直接使用 epoll/kqueue | 自管事件循环 | 自定义协议、海量连接 |

配套组件按问题域选：[gorm](/docs/CS/Go/Engineering/Framework/gorm.md) 负责 ORM 与数据库访问，[Zap](/docs/CS/Go/Engineering/Framework/Zap.md) 负责高性能结构化日志，[go-resty](/docs/CS/Go/Engineering/Framework/go-resty.md) 负责 HTTP 客户端调用；框架层面的路由、中间件、绑定、扩展细节见各框架枢纽页及其分册。选型时除了性能数字，还要看维护活跃度、与 `net/http` 生态的兼容性、可观测性钩子（指标/链路/日志）以及依赖体量。

## Security

安全是横切关注点：它既不是单一语言特性，也不是某个库的开关，而是「语言内存安全边界 + 标准库密码学 + 输入边界 + 供应链 + 运行时加固」的组合。

### Memory Safety Boundaries

常规 Go 代码有边界检查、类型安全与 GC 保底，但以下口子会把边界交回开发者：

- **`unsafe`**：指针转换与零拷贝构造（`unsafe.String`/`SliceData`）绕开类型系统与边界检查；越界、悬垂指针、可变字符串都可能导致内存破坏或数据竞争。`checkptr`（`-race` 默认开启）与 `go vet` 只能抓部分错误。
- **cgo**：Go 指针传给 C 后不能带 Go 指针，C 不能在调用后保留 Go 指针，违规会触发 `cgocheck`；C 代码自身的内存错误（缓冲区溢出、use-after-free）Go 运行时看不到，需要 ASan/Valgrind 等 C 侧工具。
- **`//go:linkname` 与汇编**：绕过封装甚至类型安全；链接器默认 `-checklinkname=1` 只允许白名单，但没有白名单之外的静态证明。
- **供应链与工具**：模块校验、构建工具与依赖漏洞属于另一条边界，见下文。

### Cryptography and TLS

标准库的 `crypto/*` 提供经验证的常规算法实现，业务代码不应自行实现密码学原语。TLS 侧的口径：

- `crypto/tls` 在 `Config.MinVersion` 未设置时默认最低 TLS 1.2；新服务优先只开 TLS 1.3，至少不要回退到 1.1 以下；生产不要设置 `InsecureSkipVerify: true`。
- 1.27 新增 `crypto/mldsa`（FIPS 204 的 ML-DSA 后量子签名），`crypto/x509` 支持 ML-DSA 密钥与签名，`crypto/tls` 支持 TLS 1.3 的 ML-DSA 签名（`MLDSA44`/`MLDSA65`/`MLDSA87`）与 `MLKEM1024` 密钥交换；需要后量子迁移评估时从这些入口开始。
- **FIPS 140-3 模式**：标准库从 1.24 起支持 FIPS 140-3 Go Cryptographic Module。运行时用 `GODEBUG=fips140=on` 启用（`only` 会让非批准算法直接报错或 panic），构建时可用 `GOFIPS140` 选择冻结模块版本；程序内用 `crypto/fips140.Enabled()` 与 `Version()` 查询，`Version()` 来自构建冻结模块，具体版本又能从 `debug.BuildInfo.Settings` 的 `GOFIPS140` 核对。注意该开关在程序启动后不能更改。
- 密钥、token、nonce 用 `crypto/rand`；`math/rand/v2` 不是密码学安全随机源；日志里不要打印密钥、完整 token 与个人敏感数据。

### Path, Parsing and Input Boundaries

很多漏洞不在密码学，而在「把不可信输入当成了可信路径或结构」：

- **`os.Root`（1.24 起）**：`os.OpenRoot(dir)` 返回的 `Root` 只能访问该目录树内的文件，路径中出现逃出根的 `..`、指向根外的符号链接、绝对符号链接都会被拒绝，方法可并发使用。它适合文件下载/解压/模板读取这类「只能碰某个目录」的场景。边界也要看清：它不阻止跨文件系统、Linux bind mount、`/proc` 特殊文件与设备文件；Unix 上 `Chmod`/`Chown`/`Chtimes` 仍有 TOCTOU；`GOOS=js` 与 `wasip1` 平台限制更多；它不是进程沙箱。
- **JSON 与解析器**：1.27 的 `encoding/json/v2` 默认拒绝非法 UTF-8 与对象内重复键，比 v1 更严格；v1 仍保持旧语义，但底层已换 v2，错误文案可能变化。对外接口要显式限制请求体大小（`http.MaxBytesReader`/`io.LimitReader`）与解析深度，不要依赖「解析器会兜底」。
- **HTTP 服务**：设置 `ReadHeaderTimeout`/`ReadTimeout`/`WriteTimeout`/`IdleTimeout` 防慢连接耗尽；`MaxHeaderBytes` 限制头部；请求体大小设上限；`http.Client` 没有默认超时，必须显式设置 `Timeout` 或用带截止时间的 context。
- **模板与命令**：`text/template` 不做 HTML 转义，输出到 HTML 用 `html/template`；执行外部命令用 `exec.CommandContext` 传参数列表，不要拼 shell 字符串；文件名清洗不能只靠 `filepath.Clean`，路径边界用 `os.Root` 或白名单校验。

### Supply Chain and Build Integrity

- **校验和**：`go.sum` 记录模块内容哈希；默认 `GOSUMDB=sum.golang.org` 用透明日志校验新下载模块，`GONOSUMDB`/`GOPRIVATE` 只应为私有模块配置。`go mod verify` 校验本地缓存是否被篡改，`go mod tidy` 清理不再使用的依赖并补齐缺失项。
- **漏洞扫描**：`govulncheck`（`golang.org/x/vuln/cmd/govulncheck`，也可通过 `go get -tool` 固定版本）基于调用图报告「当前代码实际可达」的已知漏洞，比只列依赖版本更少噪声；把它放进 CI，并保留 `go list -m all` 的依赖清单。
- **构建可追溯**：`go version -m binary` 与 `runtime/debug.ReadBuildInfo` 能还原工具链、依赖与 VCS 版本；`-trimpath` 避免泄露构建机路径；生产二进制记录构建哈希与来源。
- **工具链本身**：`GOTOOLCHAIN=auto` 可能按 `go.mod` 要求下载新工具链，受控环境用 `GOTOOLCHAIN=local` 或固定版本，避免「构建时悄悄换了编译器」；`GOFLAGS`、`GOPROXY` 等环境变量不要在共享 CI 里被不可信 PR 改写。

### Runtime Hardening

- 1.26 起 64 位平台的堆基址随机化（`RandomizedHeapBase64` 已进入默认基线），增加了利用内存地址的难度，但这不是内存安全的替代品。
- `/debug/pprof`、`/debug/vars`、trace 端点会暴露 goroutine 栈、函数名、内存与标签信息，生产必须通过鉴权网络或独立管理端口暴露，不要直接挂在公网 `DefaultServeMux` 上；1.27 起 traceback 会带 goroutine labels，敏感标签可用 `GODEBUG=tracebacklabels=0` 关闭。
- `GODEBUG` 中的兼容/调试开关（`panicnil`、`madvdontneed`、`cgocheck` 等）会改变运行时行为，只能在明确知道影响时使用；`GOTRACEBACK=crash` 用于拿 core dump，不建议作为常规配置。
- 依赖旧的 `GODEBUG` 行为不是长期方案：`asynctimerchan` 在 1.27 已被永久移除，旧值设置会让 `go` 命令直接失败。

## Tuning and Troubleshooting

### Production and Containers

容器里跑 Go 服务，最容易踩的是「把语言运行时当成自动适配容器的黑盒」。先把能自动和不能自动的分清楚：

| 维度 | Go 1.27 的行为 | 生产口径 |
| :--- | :--- | :--- |
| CPU 限额 | Linux 上 `GOMAXPROCS` 默认感知 cgroup CPU 带宽限额，运行期自动更新（最小 2） | 不需手动设 `GOMAXPROCS`，除非要覆盖；`GODEBUG=containermaxprocs=0`/`updatemaxprocs=0` 可关闭；手工设置会关闭自动逻辑 |
| 内存限额 | **不会**自动读取 cgroup 内存限额；`GOMEMLIMIT` 只来自环境变量或 `debug.SetMemoryLimit` | 显式设 `GOMEMLIMIT`，并给非 Go 内存留余量（见下） |
| OOM 处置 | 内核在进程总内存触限时发 SIGKILL，容器里通常表现为退出码 137 | `GOMEMLIMIT` 是 Go 运行时内存的软上限，不是容器硬限制的替代；cgo/native 内存、线程栈、运行时元数据、内核记账都可能把进程推到 OOM |
| 优雅退出 | `main` 返回即 `exit(0)`；未恢复 panic 退出码 2；`os.Exit` 跳过 defer | `signal.NotifyContext` 接 `SIGTERM`，`http.Server.Shutdown` 停止接收新连接并等活动连接变空闲；hijack 连接要单独通知 |
| 镜像 | 默认静态链接 runtime；`CGO_ENABLED=0` 得到纯 Go 静态二进制 | 无 distroless 问题时可用 `scratch`，但记得带 CA 证书与时区数据（或 `import _ "time/tzdata"`）；开 cgo 则镜像里要有 libc 与动态库 |

`GOMEMLIMIT` 的换算方式：先量出进程的 Go 堆峰值与堆外常驻（`runtime/metrics` 的 `memory/classes` 加 cgo/native 内存、线程栈），再把 `GOMEMLIMIT` 设成「容器内存限额 − 堆外余量」，常见余量是限额的 10%~20%，但要按真实观测校准。它只是软上限：Go 可以短暂超过，靠 GC 追赶；如果存活堆本身接近限额，GC 会进入高频回收（GC thrashing），表现为 CPU 飙升但内存降不下来，此时应该修内存占用而不是继续调低限额。`GOGC=off` 只在存活堆远低于 `GOMEMLIMIT` 时才是可用的峰值吞吐策略，否则会把进程直接推到 OOM。

优雅关闭的骨架（基于标准库）：

```go
ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGTERM, os.Interrupt)
defer stop()

srv := &http.Server{Addr: ":8080", Handler: mux}
go func() {
	if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
		log.Printf("listen: %v", err)
	}
}()

<-ctx.Done()
shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
if err := srv.Shutdown(shutdownCtx); err != nil {
	log.Printf("shutdown: %v", err)
}
```

`Shutdown` 会先关闭监听器、再关闭空闲连接、然后等待活动连接变为空闲；如果传入的 context 到期，它返回 context 错误，但不会强行关闭仍在处理的连接；被 hijack 的连接（例如 WebSocket）需要业务自己通知与等待。

### Knobs

| 旋钮 | Go 1.27 默认 | 作用 | 注意 |
| :--- | :--- | :--- | :--- |
| `GOMAXPROCS` | 自动（Linux 容器内感知 cgroup CPU 限额） | P 的数量与并行度 | 手工设置后自动更新失效；`runtime.SetDefaultGOMAXPROCS` 可恢复默认 |
| `GOGC` | 100 | 堆增长率目标 | `off` 关闭 GC；最小堆 4MB；配合 `GOMEMLIMIT` 使用 |
| `GOMEMLIMIT` | 不限（`math.MaxInt64`） | Go 运行时管理内存的软上限 | 不自动读容器限额；不是硬限制，超过时靠 GC 追赶；不含 cgo/native 内存 |
| `GODEBUG` | 无 | 诊断与兼容开关 | `gctrace=1`、`schedtrace=1000`、`containermaxprocs=0`、`updatemaxprocs=0`、`tracebacklabels=0`、`madvdontneed`、`cgocheck`、`panicnil` 等 |
| `GOEXPERIMENT` | 基线见 Version Changes | 编译期实验特性 | `greenteagc`、`jsonv2`、`sizespecializedmalloc` 已进默认基线；`nosizespecializedmalloc`、`nojsonv2`、`simd` 可显式切换 |
| `GOFLAGS` | 无 | 给所有 `go` 命令追加参数 | 团队统一构建参数时慎用，容易影响 IDE 与 CI 行为 |
| `GOTOOLCHAIN` | `auto` | 自动切换工具链 | 与 `go.mod` 的 `go` 行联动；离线环境或受控 CI 设 `local` 或固定版本 |
| `CGO_ENABLED` | 本地有 C 工具链时开启 | 是否允许 cgo | 设 0 得纯 Go 静态二进制；交叉编译通常设 0；DNS 解析器行为随之变化 |
| `GOPROXY` / `GOSUMDB` | 公开代理 / `sum.golang.org` | 模块下载与校验 | 私有模块用 `GOPRIVATE`/`GONOPROXY`/`GONOSUMDB`；不要全局关闭校验 |
| `GOCACHE` / `GOMODCACHE` | 用户缓存目录 | 构建缓存 / 模块缓存 | CI 复用可显著缩短构建时间；缓存要按工具链版本隔离 |

### Diagnostic Playbook

| 症状 | 第一步 | 深入 |
| :--- | :--- | :--- |
| CPU 高但不知道热点在哪 | `go tool pprof -top http://host:6060/debug/pprof/profile?seconds=30` | [pprof](/docs/CS/Go/Engineering/pprof.md)、[Tool](/docs/CS/Go/Toolchain/Tool.md) |
| 内存持续上涨、RSS 不降 | `GODEBUG=gctrace=1` 看每轮 GC 的堆大小与停顿；再采 `/debug/pprof/heap` 对比 `inuse` 与 `alloc`；看 `runtime/metrics` 的 `heap/released` | 本页 Scavenger, RSS and Memory Metrics、[memory](/docs/CS/Go/Runtime/memory.md)、[GC](/docs/CS/Go/Runtime/GC.md) |
| 容器 OOMKilled，退出码 137 | 对比容器 memory limit、`GOMEMLIMIT`、`runtime/metrics` 与 cgroup 用量；用 heap profile 找存活大头；确认 cgo/native 内存 | 本页 Production and Containers、[memory](/docs/CS/Go/Runtime/memory.md) |
| goroutine 数只增不减 | 看 `/debug/pprof/goroutine?debug=2` 的阻塞栈；1.27 直接看 `/debug/pprof/goroutineleak` | [Goroutine](/docs/CS/Go/Concurrency/Goroutine.md)、[Channel](/docs/CS/Go/Concurrency/Channel.md) |
| 延迟毛刺、任务排队 | `go tool trace` 看调度延迟；`GODEBUG=schedtrace=1000` 看 P 队列与 sysmon；看 `sched/latencies` 指标 | [sysmon](/docs/CS/Go/Runtime/sysmon.md)、[GMM](/docs/CS/Go/Runtime/GMM.md) |
| 程序卡死不退出 | `GOTRACEBACK=all` 或向进程发 `SIGQUIT` 拿到全量 goroutine 栈，找互相等待的锁/channel；先区分死锁、活锁与饥饿 | 本页 Concurrency Failure Taxonomy、[Lock](/docs/CS/Go/Concurrency/Lock.md)、[select](/docs/CS/Go/Concurrency/select.md) |
| 偶发数据错乱 | `go test -race`；生产可短期开 race 构建或缩小复现；注意 race detector 没报不等于没有逻辑竞态 | [RaceDetector](/docs/CS/Go/Concurrency/RaceDetector.md)、[MemoryModel](/docs/CS/Go/Concurrency/MemoryModel.md) |
| 编译慢/缓存不命中 | `go build -x` 看动作，`go env GOCACHE` 确认缓存目录；检查是否频繁改 go.mod、生成代码或构建标签 | [compile](/docs/CS/Go/Toolchain/compile.md)、[Module](/docs/CS/Go/Toolchain/Module.md) |
| 依赖版本与预期不符 | `go list -m all` 与 `go mod graph` 找谁抬高了版本；`go mod verify` 校验缓存 | [Module](/docs/CS/Go/Toolchain/Module.md) |
| 依赖漏洞告警 | `govulncheck ./...` 看可达漏洞路径；升级或替换依赖并用 `go version -m` 核对产物 | 本页 Supply Chain and Build Integrity、[Module](/docs/CS/Go/Toolchain/Module.md) |
| TLS 握手失败或 FIPS 不合规 | 检查 `tls.Config.MinVersion`、证书链与 `GODEBUG=fips140` 设置；确认是否用了非批准算法 | 本页 Cryptography and TLS |
| 升级后 JSON 行为变化 | 对照 `encoding/json/v2` 的严格默认（非法 UTF-8、重复键）与 `Options` 配置；必要时临时 `GOEXPERIMENT=nojsonv2` 做 A/B 定位 | 本页 Standard Library Backbone、Version Changes |

## Design Tradeoffs

Go 的很多「怎么用都对、一较真就出错」的边界，来自语言与运行时的有意取舍；记住取舍比背结论更有用：

| 取舍 | 选择了什么 | 换来了什么 | 代价与边界 |
| :--- | :--- | :--- | :--- |
| 静态链接 runtime、无虚拟机 | 每次 `go build` 产出独立二进制 | 部署简单、跨平台交叉编译容易、启动快 | 二进制体积包含 runtime；GC/调度器升级要重编所有服务；与 C 生态互操作需 cgo |
| GMP + work stealing + 每 P 缓存 | 用户态调度、P 本地 runq 与 mcache | 高并发 goroutine 便宜、分配快路径无全局锁、多核扩展好 | 调度器复杂（sysmon、handoff、异步抢占）；延迟尾部分析需要 trace；不是硬实时 |
| 连续可增长的 goroutine 栈 | 初始 2KB，不够时拷贝扩容 | 初始内存占用低、可按需增长 | 栈会移动，栈上指针需修正；不能把 Go 栈地址交给 C/unsafe 长期持有；深递归有 1GB 上限 |
| 非分代、非压缩、并发三色标记 | 混合写屏障 + 并发标记，不移动对象 | 停顿短、实现相对简单、与 cgo/unsafe 的裸指针兼容 | 分配密集负载 CPU 开销高；不压缩会有外部碎片；依赖 size class 与 scavenger 控制 RSS；不回收外部内存 |
| Green Tea 按 span 攒批扫描 | 同一 span 的待扫描对象一起扫 | 提升缓存局部性、大堆扩展性更好，语义不变 | 仍是标记-清扫范式；收益依赖 span 布局与堆规模；不是零成本 |
| channel 一等公民，同时保留 sync | 通信优先，共享状态用锁/atomic | 组合与取消传播自然、select 多路复用强 | 简单计数/保护场景比 mutex 慢；误用无缓冲 channel 容易死锁；方向与关闭规则要守 |
| error 作为返回值，panic 仅用于坏状态 | 显式控制流、错误可包装成树 | 可预期失败路径清晰、错误上下文可组合 | 样板代码多；`%w`/nil 接口/错误类型设计容易出错；panic 不能跨 goroutine recover |
| Swiss table map | 开放寻址、group 探测、extendible hashing | 小 map 内联、扩容平滑、局部性好 | 实现复杂；遍历随机顺序；并发写是 fatal；旧 bucket 资料全部过时 |
| 隐式接口 + 小接口 | 结构化类型、使用方定义接口 | 解耦、易测试、组合强 | 动态调用有 itab/去虚化成本；nil 接口陷阱；接口过大失去解耦意义 |
| 工具链内建工程能力 | go mod/test/pprof/vet/fix/PGO 一体 | 团队统一工作流、无需外部构建系统 | 自定义构建图（Bazel 等）需额外适配；`go` 命令行为随版本演进，需要跟进 release notes |

## Version Changes

Go 1 兼容性承诺保住了源码级兼容，但运行时内部、默认值与工具链行为每隔一个版本就会变一次。下面列出会推翻本子树旧结论的变更（1.18 起）：

| 版本 | 关键变化 | 对本页/分册结论的影响 |
| :--- | :--- | :--- |
| 1.18 | 泛型、模糊测试、`go work` 工作区、`any` 与 `comparable`；`//go:build` 成为唯一支持的构建约束；运行时更积极地把内存还给 OS | 泛型章节与 `iter`/`slices` 的前置历史；构建约束不再需要 `+build` 行 |
| 1.19 | 内存模型修订并与主流语言对齐（仅顺序一致原子）；`sync/atomic` 类型化原子（`Int64`/`Pointer[T]` 等）；`GOMEMLIMIT`/`SetMemoryLimit` 软内存上限；`unix` 构建约束；`go version -m` 构建信息 | 并发章节的 happens-before 与原子操作口径；内存调优必须知道 `GOMEMLIMIT` 是软上限；旧「原子操作是顺序一致但不是显式模型」说法过时 |
| 1.20 | PGO 预览（`-pgo`）；切片转数组、`unsafe.String`/`SliceData`/`StringData`；`errors.Join` 与多 `%w`；`comparable` 可由普通接口类型满足；`go generate -skip`、`go test -skip`、`go build -cover`、架构特性构建标签 | 错误树章节可按多错误模型讲；`unsafe` 零拷贝转换的工具链支持；PGO 成为默认优化路径的前身 |
| 1.21 | `min`/`max`/`clear` 内建；包初始化顺序按导入路径明确；`panic(nil)` 变为 `*runtime.PanicNilError`；PGO 转正且 `-pgo=auto` 默认；`log/slog`、`slices`、`maps`、`cmp` 进标准库；`GOTOOLCHAIN` 自动切换；`runtime.Pinner`；`cgocheck=2` 改为 `GOEXPERIMENT=cgocheck2` | 语言与新标准库章节的基线；错误/panic 章节需要提 `PanicNilError`；工具链必须解释 `GOTOOLCHAIN` 与 toolchain 行 |
| 1.22 | `for` 循环变量改为每轮新建；支持 `for i := range n`；类型 GC 元数据靠近堆对象存放，size class 边界有调整；`net/http.ServeMux` 支持方法与通配符；`math/rand/v2` | 循环变量捕获类问题只对 `go 1.21` 及更早模块成立；分配对齐变化可能影响依赖 16B 对齐的汇编代码 |
| 1.23 | range-over-func 与 `iter` 包；timer 重写为每 P 堆，timer channel 改无缓冲，未引用 timer 可被 GC；`//go:linkname` 收紧；`unique` 包；slices/maps 增加迭代器函数 | 旧 `timerproc`/有缓冲 timer channel 描述失效；迭代器成为语言特性；链接边界章节必须提默认 `-checklinkname=1` |
| 1.24 | 内置 map 换成 Swiss table；泛型类型别名；`testing.B.Loop`；`weak` 包与 `AddCleanup`；`sync.Map` 换 hash-trie 实现；`os.Root` 与 FIPS 140-3 模式；`go get -tool` 与 `tool` 指令；`testing/synctest` 实验 | `map.md` 的 bucket/hmap 溢出链描述已过时；旧的 `SetFinalizer` 写法有了更安全的替代；安全与工具章节需覆盖 `os.Root`、FIPS 与 tool 依赖 |
| 1.25 | Linux 上 `GOMAXPROCS` 默认感知 cgroup CPU 限额并在运行期动态更新；Green Tea GC 作为实验；`testing/synctest` 转正；trace FlightRecorder；`sync.WaitGroup.Go`；`runtime.SetDefaultGOMAXPROCS` | `GMM.md` 的「默认 = CPU 核数」需改；新增虚拟时间测试手段与 WaitGroup 便捷方法 |
| 1.26 | 语言支持 `new(expr)` 与自引用泛型约束；Green Tea GC 默认启用；64 位堆基址随机化；cgo 调用开销降低约 30%；`goroutineleak` profile 作为实验；SIMD 实验（`simd/archsimd`）；`errors.AsType` 等新标准库 API | `GC.md` 需补 Green Tea；`memory.md` 需补 1.27 的 size-specialized malloc；安全章节需提堆基址随机化；错误章节可用 `AsType` 替代 `As` |
| 1.27 | 泛型方法；`encoding/json/v2` 与 `jsontext` 转正，`encoding/json` 底层改由 v2 实现；`goroutineleak` profile 转正；<80B 分配走 size-specialized 例程；永久移除 `asynctimerchan`；新增 `crypto/mldsa`、`uuid` 包；traceback 带 goroutine labels；`go test` 默认跑 `stdversion` 检查；`go fix` 新增 modernizers | 本页按 1.27.5 口径重写；`timer.md` 中关于有缓冲 timer channel 的旧描述彻底失效；标准库/安全/工具链章节都需以 v2、ML-DSA、泛型方法与 vet 默认为基线 |

默认实验基线在 `internal/buildcfg/exp.go` 里写得很明确（按 GOOS/GOARCH 计算后进入 `baseline`）：

```go
	baseline := goexperiment.Flags{
		RegabiWrappers:        regabiSupported,
		RegabiArgs:            regabiSupported,
		Dwarf5:                dwarf5Supported,
		RandomizedHeapBase64:  true,
		GreenTeaGC:            true,
		JSONv2:                true,
		SizeSpecializedMalloc: true,
	}
```

### Known Drift

本页与配图按 go1.27.5 重写。已按 1.27.5 回核并重写的分册：[GMM](/docs/CS/Go/Runtime/GMM.md)、[sysmon](/docs/CS/Go/Runtime/sysmon.md)、[timer](/docs/CS/Go/Runtime/timer.md)、[GC](/docs/CS/Go/Runtime/GC.md)、[memory](/docs/CS/Go/Runtime/memory.md)、[map](/docs/CS/Go/Language/struct/map.md)、[Testing](/docs/CS/Go/Engineering/Testing.md)、[Tool](/docs/CS/Go/Toolchain/Tool.md)、[pprof](/docs/CS/Go/Engineering/pprof.md)，以及从调度章节拆出指针的 [Goroutine](/docs/CS/Go/Concurrency/Goroutine.md)；新建分册 [CGO](/docs/CS/Go/Toolchain/CGO.md)、[Linker](/docs/CS/Go/Toolchain/Linker.md)、[TypeSystem](/docs/CS/Go/Language/TypeSystem.md)、[Generics](/docs/CS/Go/Language/Generics.md)、[StandardLibrary](/docs/CS/Go/Engineering/StandardLibrary.md)、[Security](/docs/CS/Go/Engineering/Security.md)、[Production](/docs/CS/Go/Engineering/Production.md)。下列分册的正文仍是旧口径或仅作入门概述，阅读时以本页基线为准，后续按优先级回核并补源码片段：

| 分册 | 已知漂移 |
| :--- | :--- |
| [runtime](/docs/CS/Go/Runtime/runtime.md)、[net](/docs/CS/Go/Runtime/net.md)、[Pointer](/docs/CS/Go/Language/Pointer.md)、[Reflection](/docs/CS/Go/Language/Reflection.md) | 篇幅偏薄，仅作入口占位，尚未做源码级机制展开 |
| 新建的 TypeSystem / Generics / StandardLibrary / Security / Production | 已按 1.27.5 口径建立框架与跨层结论，但尚未逐节补「连续源码原文片段 + 手绘 SVG」，后续与 runtime/pprof 等同批做深度回核 |

## Common Pitfalls

| 坑 | 现象 | 原因与正解 |
| :--- | :--- | :--- |
| nil 接口判空 | `err != nil` 却打印成 nil | 值为 nil 的指针装进接口后 `tab` 非空；先判具体指针，或用 `errors.Is` |
| `%w` 包装指针错误类型 | `errors.Is`/类型断言匹配不上，`vet` 报 printf | `%w` 的操作数是 `*E` 而 `E` 实现了 error，或包装了 typed nil；包装值、判空后再包，1.27 的 vet 会提示 |
| 切片共享底层数组 | 改子切片影响原切片 | 头复制但 `array` 共享；需要独立副本用 `slices.Clone` 或 `append([]T(nil), s...)` |
| `append` 后仍用旧切片 | 旧切片看不到新元素或尾部被覆盖 | `append` 可能原地写或扩容分家；始终接住返回值 `s = append(s, x)` |
| map 并发写 | `fatal error: concurrent map writes` | map 没有内部锁，fatal 无法 recover；用 `sync.Mutex` 保护或 `sync.Map`（读多写少） |
| goroutine 泄漏 | goroutine 数持续上涨 | 无接收者发送、结果 channel 无缓冲且无人读、父 ctx 取消后子任务仍阻塞；给每个阻塞点配对退出路径 |
| 循环里 `defer` | 资源直到函数返回才释放 | defer 属于函数作用域；把循环体拆成子函数，或显式 `Close` |
| 循环变量捕获 | 闭包里全是最后一个值 | `go.mod` 声明 `go 1.22+` 时每轮新变量；旧模块仍会捕获同一变量，进闭包前用局部变量复制 |
| 在 goroutine 里 `recover` | 主流程仍然崩溃 | `recover` 只能拦住同一 goroutine 内由 defer 直接调用的 panic；goroutine 顶层自己 defer recover |
| 试图 recover fatal error | 并发写 map、栈溢出、OOM 直接把进程打崩 | fatal error 不是 panic，不能 recover；从源头避免（锁、限流、内存上限） |
| 热路径里的 `time.After` | 内存上涨、GC 频繁 | 每次 `time.After` 都创建 timer，循环里用 `time.NewTimer` 并 `Stop`/`Reset` 复用 |
| 大结构体按值传参 | CPU 高、栈/堆拷贝多 | 值传递会整体复制；大结构体用指针，并注意指针逃逸到堆 |
| 把 `sync.Pool` 当缓存 | 对象偶尔「消失」、连接失效 | Pool 里的对象随时可能被 GC 丢弃；只用于可重建的临时对象，不要存连接或状态 |
| 复制已使用的锁/WaitGroup | 行为异常、`go vet copylocks` 告警 | `Mutex`/`Once`/`WaitGroup` 首次使用后不可复制；用指针传递，结构体提供 `noCopy` 语义时同理 |
| 依赖 `init()` 次序 | 初始化顺序隐晦、测试难隔离 | 包级 `init` 按依赖顺序执行（1.21 起顺序明确为按导入路径排序）；显式构造函数更好测 |
| 把 `sync.Map` 当通用 map | 写多读少时反而更慢 | 只有读多写少、键集合稳定或写不相交键时才有优势；默认用 `Mutex + map` |
| `http.Client`/`http.Server` 不设超时 | 慢请求挂死、连接耗尽 | 两者默认都没有端到端超时；服务端设 `ReadHeaderTimeout` 等，客户端设 `Timeout` 或用带截止时间的 context |
| `bufio.Scanner` 读大行 | 报 `bufio.Scanner: token too long` | 默认单 token 上限 64KB；`Scanner.Buffer` 扩大上限，或改用 `bufio.Reader`/`io.ReadAll` 加限制 |
| 容器内存 OOMKilled | 退出码 137、重启循环 | `GOMEMLIMIT` 不自动读 cgroup 内存限额；手动设置并给 cgo/native/运行时元数据留余量，结合 heap profile 查存活 |
| 升级后 JSON 行为变化 | 重复键被拒、非法 UTF-8 报错 | 1.27 起 v1 底层用 v2 实现，v2 默认更严格；用 `Options` 显式配置兼容语义，不要依赖旧错误文案 |
| `unsafe` 零拷贝转换悬垂 | 偶尔读到被复用的内存 | `unsafe.String`/`SliceData` 不持有底层生命周期；确保原切片/缓冲在 string 使用期间存活且不再被修改 |
| `os.Exit`/`log.Fatal` 在库里退出 | defer 没执行、连接没关、优雅退出失效 | 库返回 error，由 `main` 统一决定退出码；退出前走完 `Shutdown` 与清理 |

## How to Read This Subtree

第一次进入这棵子树，建议按「先立骨架，再按问题下沉」的顺序读，而不是从目录第一页翻到最后一页：

1. **先补齐语言与类型的地基（L1）**：先读 [TypeSystem](/docs/CS/Go/Language/TypeSystem.md) 建立类型规则总图，再从 [array](/docs/CS/Go/Language/struct/array.md)、[map](/docs/CS/Go/Language/struct/map.md)、[interface](/docs/CS/Go/Language/struct/interface.md)、[struct](/docs/CS/Go/Language/struct/struct.md) 理解值语义与运行时头；接着读 [Function](/docs/CS/Go/Language/Function.md)、[Defer](/docs/CS/Go/Language/Defer.md)、[Panic](/docs/CS/Go/Language/Panic.md)、[Errors](/docs/CS/Go/Language/Errors.md)、[Generics](/docs/CS/Go/Language/Generics.md)、[Pointer](/docs/CS/Go/Language/Pointer.md)、[Reflection](/docs/CS/Go/Language/Reflection.md)。这一层不扫清，后面所有并发 bug 都会被误判成「锁没加对」。
2. **再立并发规矩（L2）**：先读 [MemoryModel](/docs/CS/Go/Concurrency/MemoryModel.md) 建立 happens-before 视角，然后用 [Concurrency](/docs/CS/Go/Concurrency/Concurrency.md) 总览串起 [Goroutine](/docs/CS/Go/Concurrency/Goroutine.md)、[Channel](/docs/CS/Go/Concurrency/Channel.md)、[select](/docs/CS/Go/Concurrency/select.md)、[Lock](/docs/CS/Go/Concurrency/Lock.md)、[Sync](/docs/CS/Go/Concurrency/Sync.md)、[atomic](/docs/CS/Go/Concurrency/atomic.md)、[Context](/docs/CS/Go/Concurrency/Context.md)；最后用 [errgroup](/docs/CS/Go/Concurrency/errgroup.md)、[singleflight](/docs/CS/Go/Concurrency/singleflight.md)、[semaphore](/docs/CS/Go/Concurrency/semaphore.md)、[Patterns](/docs/CS/Go/Concurrency/Patterns.md)、[RaceDetector](/docs/CS/Go/Concurrency/RaceDetector.md) 进入实战。
3. **随后下沉运行时（L3）**：从 [Goroutine](/docs/CS/Go/Concurrency/Goroutine.md) 的 G/M/P 结构体与状态机开始，读 [GMM](/docs/CS/Go/Runtime/GMM.md) 的调度循环；再依次是 [sysmon](/docs/CS/Go/Runtime/sysmon.md)、[timer](/docs/CS/Go/Runtime/timer.md)、[memory](/docs/CS/Go/Runtime/memory.md)、[GC](/docs/CS/Go/Runtime/GC.md)、[netpoller](/docs/CS/Go/Runtime/netpoller.md)；[runtime](/docs/CS/Go/Runtime/runtime.md) 与 [IO](/docs/CS/Go/Runtime/IO.md)、[net](/docs/CS/Go/Runtime/net.md) 是这些机制的补充入口。
4. **工具链（L4）放在运行时之后**：用 [compile](/docs/CS/Go/Toolchain/compile.md)、[Linker](/docs/CS/Go/Toolchain/Linker.md)、[CGO](/docs/CS/Go/Toolchain/CGO.md) 和 [Module](/docs/CS/Go/Toolchain/Module.md) 理解编译、链接、cgo 与依赖；需要写汇编或 linkname 时再回看 ABI 小节。
5. **最后进入工程与排障（L5）**：用 [StandardLibrary](/docs/CS/Go/Engineering/StandardLibrary.md) 梳理标准库边界，用 [Testing](/docs/CS/Go/Engineering/Testing.md)、[Tool](/docs/CS/Go/Toolchain/Tool.md)、[pprof](/docs/CS/Go/Engineering/pprof.md) 建立验证与观测手段，再读 [Security](/docs/CS/Go/Engineering/Security.md) 与 [Production](/docs/CS/Go/Engineering/Production.md) 把安全与上线口径落到检查清单，读 [Issues](/docs/CS/Go/Engineering/Issues.md) 里的真实排错案例；需要落到具体 Web/微服务框架时，从 [Gin](/docs/CS/Go/Engineering/Framework/Gin.md)、[Hertz](/docs/CS/Go/Engineering/Framework/Hertz.md)、[Iris](/docs/CS/Go/Engineering/Framework/Iris.md)、[Kratos](/docs/CS/Go/Engineering/Framework/Kratos.md) 及各框架分册进入。

如果手上已经有明确症状，直接回到 Mental Model 末尾的反向对照表，先定位到层，再翻对应分册；本页只给出跨层因果，具体结论以分册和 go1.27.5 源码为准。

## Links

- [CS 总纲](/docs/CS/CS.md)
- [编程语言横向对比](/docs/CS/Languages.md)
- [C](/docs/CS/C/C.md)
- [C++](/docs/CS/C++/C++.md)
- [Docker](/docs/CS/Container/Docker/Docker.md)
- [Linux 内核](/docs/CS/OS/Linux/Linux.md)

## References

1. [The Go Programming Language Specification](https://go.dev/ref/spec)
2. [The Go Memory Model](https://go.dev/ref/mem)
3. [Go 1.27 Release Notes](https://go.dev/doc/go1.27)
4. [Go 1.26 Release Notes](https://go.dev/doc/go1.26)
5. [Go 1.25 Release Notes](https://go.dev/doc/go1.25)
6. [Go 1.24 Release Notes](https://go.dev/doc/go1.24)
7. [Go 1.23 Release Notes](https://go.dev/doc/go1.23)
8. [Go 1.22 Release Notes](https://go.dev/doc/go1.22)
9. [Go 1.21 Release Notes](https://go.dev/doc/go1.21)
10. [Go 1.20 Release Notes](https://go.dev/doc/go1.20)
11. [Go 1.19 Release Notes](https://go.dev/doc/go1.19)
12. [Go 1.18 Release Notes](https://go.dev/doc/go1.18)
13. [A Guide to the Go Garbage Collector](https://go.dev/doc/gc-guide)
14. [FIPS 140-3 in Go](https://go.dev/doc/security/fips140)
15. [Profile-guided optimization](https://go.dev/doc/pgo)
16. [Go Fuzzing](https://go.dev/security/fuzz)
17. [Go 1.27.5 源码：runtime](https://github.com/golang/go/tree/go1.27.5/src/runtime)
18. [Go 1.27.5 源码：cmd/compile](https://github.com/golang/go/tree/go1.27.5/src/cmd/compile)
19. [Go 1.27.5 源码：cmd/link](https://github.com/golang/go/tree/go1.27.5/src/cmd/link)
20. [Go internal ABI specification](https://github.com/golang/go/blob/go1.27.5/src/cmd/compile/abi-internal.md)
21. [Effective Go](https://go.dev/doc/effective_go)
22. [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments)
23. [Green Tea GC 设计 issue](https://go.dev/issue/73581)
24. [Goroutine leak profile 提案](https://go.dev/issue/74609)
25. [Generic methods 提案](https://go.dev/issue/77273)
26. [Swiss Tables Design Notes](https://abseil.io/about/design/swisstables)