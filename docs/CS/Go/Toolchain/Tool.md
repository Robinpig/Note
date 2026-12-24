## Introduction

`go` 命令是 Go 工具链的统一入口：它既是构建/测试/运行驱动，也是模块管理、代码生成、静态检查、性能分析工具的分发器。Go 1.24 引入 `tool` 指令与 `go get -tool` 把项目级工具版本写进 `go.mod`；Go 1.27 把 `modernize` 分析器并入 `go fix` 默认套件，使升级工具链后的机械改写可以一条命令完成，同时 `go test` 默认跑 `stdversion` vet。

本文按"命令地图 → 构建与缓存 → 工具链管理 → 模块/工作区 → vet/fix → 诊断与版本"梳理，源码依据 go1.27.5 的 `cmd/go/alldocs.go`、`cmd/fix/main.go`、`cmd/vendor/golang.org/x/tools/go/analysis/suite/fix/fix.go`。编译与链接细节见 [compile](/docs/CS/Go/Toolchain/compile.md)、[Linker](/docs/CS/Go/Toolchain/Linker.md)，模块语义见 [Module](/docs/CS/Go/Toolchain/Module.md)。

## Command Map

| 命令 | 用途 | 必知边界 |
| :--- | :--- | :--- |
| `go build` | 编译包/命令，默认丢弃结果除非是 main 包 | `-o` 指定输出；`-trimpath` 去本地路径；`-buildvcs` 默认 auto 写入 VCS 信息；`-ldflags` 传链接器参数 |
| `go run` | 编译并运行、删除临时二进制 | 适合脚本与实验，不用于生产发布；退出码透传，`go run` 会额外返回构建失败码 |
| `go test` | 编译并运行测试/基准/fuzz | 默认 vet（1.27 含 `stdversion`）；缓存、`-race`、`-coverprofile`、`-fuzz`、`-bench`；细节见 [Testing](/docs/CS/Go/Engineering/Testing.md) |
| `go install` | 安装命令到 `GOBIN`/`GOPATH/bin` | 带 `@version` 时忽略当前 `go.mod`，在模块感知模式安装指定版本；无版本号时用当前模块/工作区解析 |
| `go get` | 调整 `go.mod` 依赖版本 | 不再用于构建安装包；`@none` 删除依赖；`-tool` 声明工具依赖；`go get go@latest` 升级最低 Go 版本；`go get toolchain@patch` 升级工具链行 |
| `go mod` | `download`/`edit`/`graph`/`tidy`/`vendor`/`verify`/`why` | 依赖治理主入口；`go mod tidy` 会改 go.mod/go.sum，CI 用 `go mod tidy -diff` 或 `git diff --exit-code` 检查 |
| `go work` | 多模块工作区 `init`/`use`/`edit`/`sync` | `go.work` 本地开发拼接模块；不要把 `go.work` 提交到下游产品仓库（库作者），`go.work.sum` 协作时注意 |
| `go tool` | 运行内置工具或模块声明的工具 | 无参数列出工具；`go tool fix`/`go tool pprof`/`go tool compile`/`go tool nm`/`go tool objdump` 等；`-n` 只打印不执行 |
| `go vet` | 运行内置静态分析 | 默认集覆盖 printf、lostcancel、copylocks、loopclosure、stdversion 等；误报用 `-printf` 等开关局部调整，不要整体关闭 |
| `go fix` | 自动应用安全改写与现代化建议 | 1.27 默认套件 = `buildtag` + `hostport` + `inline` + `modernize`；有副作用的改写需人工复核 |
| `go fmt` | `gofmt -l -w` 包源码 | 与 `gofmt` 的区别是只处理包路径，不处理单文件；格式问题应交给编辑器/CI |
| `go generate` | 执行 `//go:generate` 指令 | 不跟踪依赖关系、不并发、不保证可复现；生成结果要入库，CI 用 `go generate ./... && git diff --exit-code` 验证 |
| `go env` | 查看/设置 go 环境 | `-json` 输出 JSON，`-changed` 只看被改过的项；`-w` 写入 `GOENV` 配置文件（长期生效，慎用） |
| `go version` | 版本信息 | `go version -m binary` 读二进制内嵌的模块/工具链/构建设置（调试线上版本神器） |
| `go doc` | 查包/符号文档 | `go doc cmd/link` 看工具文档；`go doc -all` 输出全部 |
| `go telemetry` | 本地遥测数据管理 | 默认关闭/按需上传；企业可 `go telemetry off` |

其他诊断工具：`go tool pprof`（见 [pprof](/docs/CS/Go/Engineering/pprof.md)）、`go tool trace`（调度/GC/网络事件时间线）、`go tool cover`、`go tool nm`、`go tool objdump`、`go tool compile -S`（看汇编）、`go tool buildid`、`go tool dist`（工具链自检）、`go tool cgo`（一般由 `go build` 自动调用）、`go tool asm`、`go tool link`。

## Build Flags and Caching

常用构建开关：

- `-trimpath`：去掉编译产物中的本地文件路径，利于复现构建与隐藏构建机路径。
- `-race`/`-msan`/`-asan`：检测器构建；改变内存布局与分配路径（如禁用 tiny、禁用 size-specialized malloc），测试与生产行为有差异。
- `-gcflags`/`-ldflags`：传编译器/链接器参数，`all=...` 作用到所有包；`-ldflags "-s -w"` 去符号与 DWARF（增大排障难度），生产按需不是无脑加。
- `-tags`：构建标签；`-mod=readonly`/`-mod=vendor`/`-mod=mod` 控制 go.mod 修改与 vendor 使用；`-modfile` 使用替代 go.mod。
- `-p`/`-parallel`：并行包构建/测试数；容器内存小的时候 `-p=2` 可避免 OOM。
- `-buildvcs`：VCS 信息写入（默认 auto，需要 `git` 且仓库干净可读）；构建环境无 git 时设 `false`。
- `-work`：保留工作临时目录并打印路径，排障 `go build` 中间产物时用。
- `-x`：打印执行的命令；`go build -n` 只打印不执行。

**构建与测试缓存**：`GOCACHE` 默认位于用户缓存目录；缓存 key 包含源文件内容、编译参数、工具链版本、环境变量（对测试还包含环境变量与外部文件？仅部分）。修改环境变量或生成文件后缓存可能仍命中，需要 `-count=1` / `go clean -cache` / `GODEBUG=gocachehash=1` 排查。`GOMODCACHE` 是模块缓存（默认 `GOPATH/pkg/mod`），可用 `GOPROXY`/`GOFLAGS` 调整；`GOCACHEPROG`（1.24）支持外置缓存程序做远程/共享构建缓存。

## Tool Directives and go tool

Go 1.24 起 `go.mod` 支持 `tool` 指令，把项目使用的开发工具作为依赖固定版本：

```shell
go get -tool golang.org/x/tools/cmd/goimports@latest
go tool goimports -w ./...
```

规则（来自 `go help tool`）：

- `go get -tool` 把工具包加入 go.mod 的 `tool` 指令并写入 require；工具版本随模块依赖一起被 `go mod tidy`/`go mod vendor` 管理，团队成员用同版本工具；
- `go tool <pkg>` 用完整包路径调用，或在该工具名在声明的工具中唯一时用末段二进制名（去除主版本后缀）；无参数列出已知工具；`go tool -n` 打印将执行的命令但不执行；
- 工具执行环境中 `$GOROOT/bin` 被放到 `PATH` 最前，确保子进程调用的是同一个 `go`；
- 适合 `stringer`、`mockgen`、`goimports`、`golangci-lint`（若支持 tool 模式）等可复现工具；`gopls` 不要用 `go get -tool` 加进模块依赖（其文档明确要求按 release 分支单独安装）；
- 仍然可以 `go install pkg@version` 安装到全局 `GOBIN`，但不可复现；团队项目优先 tool 指令。

## Modules and Workspaces

- **依赖固定**：`go.mod` 记录直接/间接 require、`go` 版本行、`toolchain` 行、`replace` 与 `retract`；`go.sum` 记录内容哈希。`go mod tidy` 清理未使用依赖并补全缺失依赖；`go mod verify` 校验本地模块缓存未被篡改；`go mod why -m` 解释某模块为何被引入。
- **最小版本选择（MVS）**：构建使用依赖图中所有模块要求的最高版本；想降级需在 go.mod 显式 require 低版本或用 `replace`，不能通过删除间接 require 来降级（`go mod tidy` 会加回来）。
- **vendor**：`go mod vendor` 生成 `vendor/`；存在 vendor 目录且 go 版本 ≥ 1.14 时默认 `-mod=vendor`；`vendor/modules.txt` 必须与 go.mod 一致，否则构建报错。
- **私有模块**：`GOPRIVATE`/`GONOSUMDB`/`GONOPROXY` 控制哪些路径不走公共代理和校验库；`GOPROXY` 支持逗号分隔 fallback（`proxy1,proxy2,direct`）或逗号后 `|` 容错；`GOAUTH` 配置私有库认证。
- **go.work**：`go work init ./a ./b` 后用 `go work use`/`edit` 管理；工作区让多个本地模块互相引用而不必 `replace`；`go.work` 不应进入库的发布标签，CI 可设 `GOWORK=off` 验证纯模块构建。
- **工具链切换**：`GOTOOLCHAIN=auto`（默认）在 `go.mod` 的 `go`/`toolchain` 要求高于本地时自动下载；`local` 禁用切换；`path` 只用 PATH 中工具链。受控构建环境建议固定 `GOTOOLCHAIN` 并把 `go version -m` 记录进产物清单。

## go fix and Modernizers

`go fix` 的默认分析器来自 `cmd/fix`（`unitchecker.Main(fix.Suite...)`）。`fix.Suite` 的源码说明其组成：

```go
// Suite is the suite of analyzers run by cmd/fix.
//
// The fix suite analyzers produce fixes are unambiguously safe to apply,
// even if the diagnostics might not describe actual problems.
var Suite = slices.Concat(
	[]*analysis.Analyzer{
		buildtag.Analyzer,
		hostport.Analyzer,
		inline.Analyzer,
	},
	modernize.Suite,
)
```

- **buildtag**：修正旧式 `// +build` 与 `//go:build` 不一致的构建标签；
- **hostport**：检查传给 `net.Dial` 等地址字符串是否用 `fmt.Sprintf("%s:%d", ...)` 拼出（只适用于 IPv4），建议改用 `net.JoinHostPort`；
- **inline**：应用源码中带 `//go:fix inline` 指令的函数/常量，把调用方内联为函数体或替代表达式（常用于废弃 API/包的迁移）；
- **modernize**：`x/tools` 的现代化分析器套件，覆盖 `any` 替换 `interface{}`、`atomictypes`（旧 `sync/atomic` 函数 → 类型化 `atomic.Int32` 等）、`bloop`（`for i := 0; i < b.N` → `b.Loop`，但在 `go fix` 套件中默认禁用，因为可能影响纳秒级基准性能）、`appendclipped`（`slices.Concat`/`Clone`，默认禁用）、`maps`/`slices` 迭代器与 `slices.SortFunc` 等改写、`reflect` 新 API、`embed` 字面量、`unsafe` 新函数等。可用 `go tool fix help` 查看全部分析器与开关。
- **使用方式**：

```shell
go fix ./...                 # 应用修复
go fix -diff ./...           # 只输出 unified diff，有差异时非零退出（适合 CI 检查）
go tool fix help             # 查看 fixer 列表
go tool fix help any         # 查看单个 analyzer 的说明与 flag
go fix -fixtool=myfix ./...  # 换用自定义 analysis 工具
```

- **边界**：套件只应用"无歧义安全"的修复，但个别改写可能留下未使用 import/变量或丢弃循环内注释（`modernize` 文档已声明），应用后必须跑 `go build ./...` 与 `go test ./...`，并人工 review diff；`-diff` 模式在 CI 中可作为"代码已现代化"门禁，但建议先全量跑一遍再启用，避免阻塞历史代码。

## go vet

`go vet` 运行编译器自带的静态分析器，默认包含（随版本增减）：

- `asmdecl`、`assign`、`atomic`、`bools`、`buildtag`、`cgocall`、`composite`（未导出字段字面量）、`copylocks`（复制锁/WaitGroup）、`defers`、`directive`、`errorsas`、`framepointer`、`httpresponse`、`loopclosure`、`lostcancel`、`nilfunc`、`printf`（含 `%w` 参数类型）、`shift`、`sigchanyzer`、`slog`（键值对不匹配）、`stdmethods`、`stdversion`（1.27 起默认）、`structtag`、`testinggoroutine`、`tests`、`timeformat`、`unmarshal`、`unreachable`、`unsafeptr`、`unusedresult` 等。
- `go test` 默认对测试包运行 `go vet` 的一个子集；`go vet ./...` 是独立门禁。`stdversion` 检查"代码使用的标准库符号要求的最低 Go 版本高于 go.mod 的 `go` 行"，升级到 1.27 后若模块仍声明 `go 1.22` 却用了 `encoding/json/v2`，会在 `go test` 直接报错。
- 自定义分析器：`go vet -vettool=$(which mytool) ./...`；可以与 `go fix -fixtool` 共用 `analysis` 框架工具。
- 误报处理：用 `-<analyzer>=false` 关闭单个分析器，或在代码中加 `//lint:ignore`（需第三方 lint）——`go vet` 本身没有通用的 inline ignore 注释；`printf` 有 `-printf.funcs` 配置自定义格式化函数。不要把 `go vet` 全关，至少在 CI 跑 `go vet ./...`。

## Generated Code, Tooling Files, and Reproducibility

- **`//go:generate`**：指令在包目录下执行，支持环境变量展开（`$GOARCH` 等）与参数；`go generate` 不会自动安装生成器，生成器应通过 `go get -tool` 固定版本并写成 `//go:generate go tool stringer ...`（1.24+）。生成文件带 `// Code generated ... DO NOT EDIT.` 头，`go vet` 等工具会按规则处理。
- **`go.mod`/`go.sum` 卫生**：CI 检查 `go mod tidy` 后无 diff、`go mod verify` 通过、`GOWORK=off` 可构建；依赖升级用 `go get pkg@version` + `go mod tidy` 并跑全量测试与 `govulncheck`。
- **构建可复现**：固定工具链版本（`GOTOOLCHAIN`、`toolchain` 行）、`-trimpath`、禁用 VCS 自动探测或确保 VCS 干净、避免依赖当前时间/随机数生成代码（用 `SOURCE_DATE_EPOCH` 等约定）；产物用 `go version -m` 记录依赖与构建参数。
- **go env -w 的副作用**：写入用户级 GOENV 会持久影响后续所有项目；CI 中用环境变量而非 `go env -w`；排查异常时先 `go env -changed` 看被谁改过。

## Version Notes

| 版本 | go 命令相关变化 |
| :--- | :--- |
| Go 1.21 | `GOTOOLCHAIN` 自动切换工具链；`go get go@x.y` 调整最低版本；`slices`/`maps`/`cmp`/`slog` |
| Go 1.22 | `go work` 稳定；`go test -skip`；`ServeMux` 路由增强；循环变量语义按 go.mod 版本生效 |
| Go 1.23 | `go telemetry` 本地遥测；`go get go@1.23`；`iter` 与 range-over-func |
| Go 1.24 | `tool` 指令与 `go get -tool`；`go build -cover`；`GOCACHEPROG`；`B.Loop`；`os.Root` |
| Go 1.25 | `go get toolchain@...` 语义完善；`synctest` 转正；`go test -fuzz` 改进 |
| Go 1.26 | `new(expr)` 等语言特性需要更高 `go` 行；`go fix` 集成现代化分析器的前置版本 |
| Go 1.27 | `go fix` 默认套件包含 `buildtag`、`hostport`、`inline`、`modernize`；`go test` 默认运行 `stdversion` vet；`go tool` 文档明确工具指令调用规则；新增 `go fix -diff` |

## Links

- [Go 语言总览](/docs/CS/Go/Go.md)
- [compile](/docs/CS/Go/Toolchain/compile.md)
- [Linker](/docs/CS/Go/Toolchain/Linker.md)
- [Module](/docs/CS/Go/Toolchain/Module.md)
- [Testing](/docs/CS/Go/Engineering/Testing.md)
- [pprof](/docs/CS/Go/Engineering/pprof.md)

## References

1. [Go 1.27.5 源码：cmd/go/alldocs.go](https://github.com/golang/go/blob/go1.27.5/src/cmd/go/alldocs.go)
2. [Go 1.27.5 源码：cmd/fix/main.go](https://github.com/golang/go/blob/go1.27.5/src/cmd/fix/main.go)
3. [Go 1.27.5 源码：x/tools/go/analysis/suite/fix](https://github.com/golang/go/blob/go1.27.5/src/cmd/vendor/golang.org/x/tools/go/analysis/suite/fix/fix.go)
4. [Go 1.27.5 源码：modernize/doc.go](https://github.com/golang/go/blob/go1.27.5/src/cmd/vendor/golang.org/x/tools/go/analysis/passes/modernize/doc.go)
5. [Go Modules Reference](https://go.dev/ref/mod)
6. [Go 1.24 Release Notes: tool directive](https://go.dev/doc/go1.24)
7. [Go 1.27 Release Notes](https://go.dev/doc/go1.27)