## Introduction

Go 的构建流程里，`cmd/compile` 把每个包编译成目标文件（`.a` 归档中的 Go object），`cmd/link` 负责把它们与 runtime、汇编、cgo 生成对象以及可选的 C 库合成为最终产物。链接器是 Go 工具链里最容易被忽视的一环：很多"二进制为什么这么大/为什么依赖 libc/为什么找不到符号/为什么 `go:linkname` 升级后炸了"的问题都在这一层。

本文以 `go1.27.5` 的 `cmd/link` 源码与文档为准；编译阶段见 [compile](/docs/CS/Go/Toolchain/compile.md)，cgo 侧链接见 [CGO](/docs/CS/Go/Toolchain/CGO.md)，构建信息与模块依赖见 [Module](/docs/CS/Go/Toolchain/Module.md)。

## Inputs and Outputs

`cmd/link` 的输入不是 `.o` 的简单拼接，而是：

- 编译好的包归档（`importcfg` 中的 `packagefile`）；
- runtime 与汇编生成的目标文件（含 `runtime·` 符号、`go:embed`/`//go:linkname` 引用）；
- 可选的 cgo 对象与 C 静态/动态库（外部链接时还要交给系统链接器）；
- 链接配置：`-buildmode`、`-linkmode`、`-importcfg`、`-extldflags`、`-ldflags` 等。

输出是一个可执行文件、共享库、C 归档、插件或 Go 共享库（`-buildmode=shared`）。Go 链接器负责：

1. 符号解析与重定位，构造 `moduledata`（类型信息、itab、GC 元数据、pclntab、funcdata）；
2. 生成 `runtime.firstmoduledata` 与包初始化表 `inittasks`；
3. 写入构建信息（`debug.BuildInfo`，可用 `go version -m` 或 `runtime/debug.ReadBuildInfo` 读取）；
4. 生成 DWARF 调试信息、符号表、`.gopclntab` 等；
5. 在外部链接模式下调用 `gcc`/`clang` 完成最终布局与动态库依赖处理。

## Link Modes: Internal vs External

`cmd/link` 有两种链接模式，由 `-linkmode` 控制（默认 `auto`，由 `determineLinkMode` 决定）：

| 模式 | 工作方式 | 何时启用 |
| :--- | :--- | :--- |
| `internal` | Go 链接器自己完成所有符号布局、重定位与文件写出 | 纯 Go 程序、不依赖外部符号的普通可执行文件 |
| `external` | 生成中间目标文件，调用系统链接器（`-extld`，默认 `gcc`/`clang`）完成最终链接 | cgo 需要外部库、`-buildmode=c-archive/c-shared/plugin/shared`、部分平台的 `pie`、启用 `-race`/`-msan`/`-asan`、输入对象格式不可识别等 |

`mustLinkExternal` 明确列出了强制外部链接的原因（`cmd/link/internal/ld/config.go` 连续片段）：

```go
func mustLinkExternal(ctxt *Link) (res bool, reason string) {
	if ctxt.Debugvlog > 1 {
		defer func() {
			if res {
				ctxt.Logf("external linking is forced by: %s\n", reason)
			}
		}()
	}

	if platform.MustLinkExternal(buildcfg.GOOS, buildcfg.GOARCH, false) {
		return true, fmt.Sprintf("%s/%s requires external linking", buildcfg.GOOS, buildcfg.GOARCH)
	}

	if *flagMsan {
		return true, "msan"
	}

	if *flagAsan {
		return true, "asan"
	}

	if iscgo && platform.MustLinkExternal(buildcfg.GOOS, buildcfg.GOARCH, true) {
		return true, buildcfg.GOARCH + " does not support internal cgo"
	}

	// Some build modes require work the internal linker cannot do (yet).
	switch ctxt.BuildMode {
	case BuildModeCArchive:
		return true, "buildmode=c-archive"
	case BuildModeCShared:
		if buildcfg.GOARCH == "wasm" {
			break
		}
		return true, "buildmode=c-shared"
	case BuildModePIE:
		if !platform.InternalLinkPIESupported(buildcfg.GOOS, buildcfg.GOARCH) {
			// Internal linking does not support TLS_IE.
			return true, "buildmode=pie"
		}
	case BuildModePlugin:
		return true, "buildmode=plugin"
	case BuildModeShared:
		return true, "buildmode=shared"
	}
	if ctxt.linkShared {
		return true, "dynamically linking with a shared library"
	}
```

`determineLinkMode` 还会读取 `GO_EXTLINK_ENABLED` 与 `-linkmode`：显式 `-linkmode=external` 时即使不需要也走外部链接；`-linkmode=internal` 若遇到 `mustLinkExternal` 为真会报错而不是悄悄切换。

## Build Modes

`-buildmode` 默认为 `exe`，`cmd/link/internal/ld/config.go` 支持的取值包括：

| 模式 | 产物 | 说明 |
| :--- | :--- | :--- |
| `exe` | 可执行文件（默认） | 普通 `go build` |
| `pie` | 位置无关可执行文件 | 需要平台支持；部分平台强制外部链接（TLS_IE 限制） |
| `c-archive` | C 静态库 `.a` + 头文件 | 给 C 程序链接，强制外部链接 |
| `c-shared` | C 共享库 `.so`/`.dylib`/`.dll` + 头文件 | 需要 `-extld` 与外部链接；Windows 下 `-aslr` 只允许此模式 |
| `shared` | Go 共享库（`-linkshared` 配合） | 实验性，跨多个二进制共享 Go 包 |
| `plugin` | Go 插件 `.so` | 强制外部链接；要求主程序与插件使用完全一致的 Go 版本与依赖 |

常见组合：

- `go build -buildmode=pie`：容器/系统要求 PIE 时使用；产物仍是单一可执行文件。
- `go build -buildmode=c-shared -o libfoo.so`：Go 作为 C 动态库；C 侧需 `dlopen`/链接，Go 侧 `//export` 的函数按 cgo ABI 暴露。
- `go build -buildmode=c-archive -o libfoo.a`：Go 作为 C 静态库；需要包含生成的 `.h` 并链接运行时依赖（pthread、dl、m 等，按平台而定）。

## Representative Linker Flags

`go build` 的 `-ldflags` 会透传给 `cmd/link`；常用项（来自 `cmd/link/doc.go`）：

| 标志 | 作用 |
| :--- | :--- |
| `-s` | 省略符号表与调试信息（隐含 `-w`，可用 `-w=0` 取消） |
| `-w` | 只省略 DWARF 符号表 |
| `-checklinkname=0/1` | `0` 允许任意 `go:linkname`；`1`（默认）只允许已知白名单 |
| `-linkmode=auto/internal/external` | 链接模式 |
| `-buildmode=mode` | 构建模式，默认 `exe` |
| `-extld linker` / `-extldflags flags` | 外部链接器与透传参数，仅在外部链接模式有效 |
| `-tmpdir dir` | 外部链接模式的临时目录 |
| `-compressdwarf` | 压缩 DWARF（默认 true） |
| `-trimpath` | （由 `go` 命令处理/传入）去掉构建路径，减少路径泄露 |
| `-race` / `-msan` / `-asan` | 链接竞态检测/C 侧消毒器运行库；均会强制外部链接 |
| `-X importpath.name=value` | 设置字符串变量的初始值（常用于注入版本号，见 `go` 命令的 `-ldflags` 封装） |

`-s -w` 的取舍：去掉符号表/DWARF 能减小二进制体积，但 panic 栈、pprof、`addr2line` 与部分崩溃转储仍依赖 `pclntab`（`.gopclntab` 不会被 `-s` 去掉），所以"去掉调试信息后完全无法符号化"并不准确；不过 C 侧符号（cgo 外部库）会受影响。

## linkname, ABI, and Symbol Visibility

### //go:linkname

`//go:linkname localname importpath.name` 让当前包引用另一个包（甚至 runtime 内部）的未导出符号。它跨过了 Go 的包封装，故链接器默认开启检查：

```go
		-checklinkname=value
			If value is 0, all go:linkname directives are permitted.
			If value is 1 (the default), only a known set of widely-used
			linknames are permitted.
```

- 默认 `-checklinkname=1`：只允许 Go 团队维护的白名单（runtime、`reflect`、`sync` 等少量被广泛使用的符号），其他 linkname 在链接期直接 `invalid reference to <pkg>.<name>` 失败。
- `-checklinkname=0` 完全放开，仅用于自建 runtime/实验性代码；标准库与第三方库依赖未导出符号时不要指望升级兼容。
- 1.23 起 `//go:linkname` 只对 `import unsafe` 的包生效（编译器层收紧）；1.27 的链接器仍默认执行白名单检查。

### ABI and Assembly

- Go 内部调用约定是 `ABIInternal`（寄存器传参），外部可见/汇编调用常用 `ABI0`（栈传参）；`cmd/compile/abi-internal.md` 描述了寄存器分配、spill 与栈帧布局。
- 手写汇编（`.s`）调用 Go 函数时需注意 `ABI0`/`ABIInternal` 的包装函数（`·Func(SB)` 与 `·Func·f(SB)`）、`NOSPLIT`、`TEXT` 标志与 `go:uintptrescapes` 等；Go 1.17+ 的寄存器 ABI 使得"汇编里手工摆栈参数"的旧写法容易出错。
- 链接器生成的 `runtime.moduledata` 持有 `types`、`etypes`、`itabs`、`pclntab`、`text` 段边界；GC 与反射都依赖这些段，因此裁剪/篡改产物（如手工 `strip`、第三方混淆器）可能破坏 reflector 或 GC 元数据。

## Build Info and Reproducibility

- `go version -m binary` 读取 `runtime/debug.BuildInfo`：包含 Go 版本、路径、主模块与依赖版本/校验和、`-ldflags`、`GOOS/GOARCH`、`CGO_ENABLED`、VCS 提交与脏状态等；`runtime/debug.ReadBuildInfo()` 可在程序内读取。
- `-trimpath` 把源文件路径改写为模块相对路径（如 `example.com/m/pkg/file.go`），避免泄露构建机绝对路径；同时让构建结果更可复现。
- 构建可复现还要求：固定的 `GOTOOLCHAIN`、固定的依赖（`go.sum`）、`-buildvcs=false` 或干净的 VCS 状态（VCS 信息写入 BuildInfo 会改变产物）、固定的 `-ldflags`（避免注入时间戳）。
- `-buildid` 默认由 Go 命令生成（内容哈希），修改它会影响构建缓存与二进制同一性判断；一般不要手工设置。

## Cross Compilation and Build Constraints

- 纯 Go 交叉编译只需 `GOOS`/`GOARCH`（以及可选的 `GOARM`/`GOAMD64`/`GOMIPS` 等微架构变量）。Go 1.18+ 的构建约束统一用 `//go:build` 行；`// +build` 已不再是必需（旧行仍被忽略）。
- 启用 cgo 时交叉编译必须有对应平台的 C 交叉工具链，并设置 `CC`、`CGO_ENABLED=1`；否则应 `CGO_ENABLED=0`。这会影响 `net`、`os/user` 等包的实现选择。
- `-tags` 可以叠加自定义构建标签与架构特性标签；`go list -f '{{.GoFiles}}'` 可查看某平台实际参与编译的文件。
- 产物验证：`file binary`、`go version -m binary`、`ldd binary`（动态链接时）、`readelf -d`（Linux）确认目标架构、链接模式与依赖库。

## Failure Modes

| 现象 | 原因 | 处理 |
| :--- | :--- | :--- |
| `invalid reference to runtime.xxx` | `//go:linkname` 不在白名单 | 改用公开 API；确需使用时评估 `-checklinkname=0` 的兼容风险 |
| `cannot find -lxxx` / `exec: "gcc": executable file not found` | cgo 或外部链接模式找不到 C 工具链/库 | 安装工具链、设置 `CC`/`CGO_ENABLED`，或改纯 Go 构建 |
| `relocation target ... not defined` / TLS 相关链接错误 | 交叉编译/`-buildmode=pie` 下外部链接器与 libc 不匹配 | 使用匹配的交叉工具链与 sysroot；检查 `-extldflags` |
| 二进制依赖主机 glibc 版本 | cgo 动态链接了构建机的 libc | 使用静态链接（musl）或在目标同版本基础镜像中构建；`ldd` 验证 |
| 升级 Go 后二进制变大/变慢 | 链接器/编译器优化变化、DWARF 压缩策略、PGO 默认值 | 对比 `go version -m`、`-ldflags` 与 `GODEBUG`；用 `-ldflags '-w'` 或 `-trimpath` 控制产物 |
| 构建不可复现 | VCS 信息、时间戳、绝对路径、依赖缓存 | 固定 `GOTOOLCHAIN`/依赖、`-trimpath`、`-buildvcs=false`、统一 `-ldflags` |

## Version Notes

| 版本 | 链接器相关变化 |
| :--- | :--- |
| Go 1.18 | `//go:build` 成为唯一支持的构建约束语法 |
| Go 1.23 | `//go:linkname` 编译器/链接器收紧，`-checklinkname=1` 继续作为默认白名单检查 |
| Go 1.26 | 64 位平台堆基址随机化等产物级加固进入默认基线；链接器继续压缩 DWARF |
| Go 1.27 | 保留 `-checklinkname=1` 默认与 `cmd/link` buildmode 集合；`go version -m` 仍是核对构建属性的第一入口 |

## Links

- [Go 语言总览](/docs/CS/Go/Go.md)
- [compile](/docs/CS/Go/Toolchain/compile.md)
- [CGO](/docs/CS/Go/Toolchain/CGO.md)
- [Module](/docs/CS/Go/Toolchain/Module.md)
- [Tool](/docs/CS/Go/Toolchain/Tool.md)

## References

1. [Go 源码 cmd/link/doc.go（go1.27.5）](https://github.com/golang/go/blob/go1.27.5/src/cmd/link/doc.go)
2. [Go 源码 cmd/link/internal/ld/config.go（go1.27.5）](https://github.com/golang/go/blob/go1.27.5/src/cmd/link/internal/ld/config.go)
3. [Go 源码 cmd/compile/abi-internal.md（go1.27.5）](https://github.com/golang/go/blob/go1.27.5/src/cmd/compile/abi-internal.md)
4. [Go 1.23 Release Notes: linkname](https://go.dev/doc/go1.23)