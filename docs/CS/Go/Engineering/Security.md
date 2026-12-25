## Introduction

Go 的内存安全与类型安全覆盖了大部分业务代码，但安全事件往往发生在"语言安全边界之外"：`unsafe`、cgo、`//go:linkname`、把不可信输入当成可信路径、密码学配置错误、供应链与构建环境被篡改、以及把调试端点暴露到公网。本文把 Go 服务的安全边界拆成五块：内存安全边界、密码学与 TLS、路径/解析/输入边界、供应链与构建完整性、运行时加固，并给出可执行的检查清单。

运行时内部如何隔离 goroutine/内存见 [GMM](/docs/CS/Go/Runtime/GMM.md) 与 [memory](/docs/CS/Go/Runtime/memory.md)；cgo 指针规则见 [CGO](/docs/CS/Go/Toolchain/CGO.md)；标准库用法见 [StandardLibrary](/docs/CS/Go/Engineering/StandardLibrary.md)。

## Memory Safety Boundaries

下列口子会把内存安全责任交回开发者：

| 边界 | 风险 | 现有检查与限制 |
| :--- | :--- | :--- |
| `unsafe`（`unsafe.Pointer`、`unsafe.String`、`SliceData`） | 越界读写、悬垂指针、修改不可变字符串、破坏 GC 指针图 | 编译器只检查转换形式；`checkptr`（`-race` 默认启用）抓部分非法指针运算；`go vet` 覆盖少量模式；无法证明生命周期 |
| cgo 指针传递 | Go 指针被 C 长期持有、Go 栈移动后地址失效、C 侧越界/释放后使用 | `cgocheck=1` 默认检查 Go 指针规则；`GOEXPERIMENT=cgocheck2` 更严格；`runtime.Pinner` 固定地址；C 侧内存错误需 ASan/Valgrind，Go 运行时不可见 |
| `//go:linkname` 与汇编 | 绕过包封装、调用未导出/内部函数、ABI 不匹配导致内存破坏 | 链接器默认 `-checklinkname=1` 只允许白名单；`-checklinkname=0` 完全放开，禁止在生产默认使用；汇编需 `NOSPLIT`/栈帧自检 |
| 反射 + 未导出字段修改 | 绕过封装、破坏不变量、竞态 | `reflect` 本身受类型系统约束，但 `unsafe.Pointer` 反射可绕过 `CanSet`；不要对不可信输入做通用反射赋值 |
| finalizer/cleanup | 对象复活、释放时机不确定 | `runtime.SetFinalizer` 语义弱，优先用 `runtime.AddCleanup`（1.24）并避免在 finalizer 里访问全局状态 |

结论：常规业务代码不应出现 `unsafe` 与 cgo；确需使用时必须隔离在极小包内、写清不变量、加不变量测试与 fuzz，并接受"Go 工具链无法证明其安全"的事实。

## Cryptography and TLS

### TLS defaults

- `crypto/tls` 在 `Config.MinVersion` 未设置时默认最低 TLS 1.2；新服务建议 `MinVersion: tls.VersionTLS13`，至少不要降级到 1.1 以下。
- 生产禁止 `InsecureSkipVerify: true`；测试代码如必须使用，应在构建标签/环境上隔离并确保不会进生产配置。
- 服务端证书链要完整（中间证书随包发送）；客户端校验要配置 `RootCAs` 或使用系统根，不要关闭主机名校验后手工比较。
- 设置 `ReadHeaderTimeout`/`WriteTimeout`/`IdleTimeout` 与 `TLSHandshakeTimeout`（客户端 `Transport`），防止慢速握手/慢请求耗尽连接。
- `crypto/tls` 支持 TLS 1.3 的会话恢复、0-RTT 需显式开启且要评估重放风险；不要把 0-RTT 用于非幂等请求。

### FIPS 140-3 mode

从 Go 1.24 起标准库提供 FIPS 140-3 Go Cryptographic Module：

- 运行时开关：`GODEBUG=fips140=on` 启用批准算法路径；`GODEBUG=fips140=only` 让非批准算法直接报错或 panic。开关在程序启动后不能更改。
- 构建时冻结版本：`GOFIPS140=latest` 或具体版本；冻结模块保证同一二进制内算法实现可审计且不被依赖升级悄悄替换；`GOFIPS140` 记录在 `debug.BuildInfo.Settings` 中。
- 程序内查询：`crypto/fips140.Enabled()` 与 `crypto/fips140.Version()`；Version 来自构建冻结模块，不是运行时 GODEBUG。
- 边界：FIPS 模式不把非密码学代码自动变安全；自实现的算法不会被纳入 FIPS 模块；`fips140=only` 可能导致依赖旧算法的库启动失败，应先在测试环境验证。

### Post-quantum: ML-DSA and ML-KEM

Go 1.27 新增 `crypto/mldsa`（FIPS 204 ML-DSA 签名），`crypto/x509` 支持 ML-DSA 密钥与签名，`crypto/tls` 支持 TLS 1.3 的 ML-DSA 签名（`MLDSA44`/`MLDSA65`/`MLDSA87`）与 `MLKEM1024` 密钥交换。工程上：

- 后量子迁移是"混合/分阶段"过程：先盘点证书链、签名算法与对端能力，再逐步启用混合密钥交换与 ML-DSA 证书；
- 1.27 的 `crypto/mldsa` 是新增包，仍应通过标准库 API 使用，不要自己拼参数；
- 兼容性：老客户端/中间设备可能不支持新算法，需要灰度与回退策略；证书签发链路（CA、HSM、OCSP/CRL）要同步评估。

### Randomness and secrets

- 密钥、token、nonce、密码学盐必须用 `crypto/rand`；`math/rand/v2` 是统计随机源，不是密码学安全随机。
- 密码哈希用 `golang.org/x/crypto/argon2`/`bcrypt`/`scrypt`（按 OWASP 推荐参数），不要用 SHA-256 直接存密码；比较 MAC/哈希用 `subtle.ConstantTimeCompare` 避免时序侧信道。
- 日志、错误信息、pprof/trace 标签、panic 栈不要包含密钥、完整 token、Cookie、身份证号/手机号等敏感信息；`slog` 需配合脱敏 Handler。

## Path, Parsing, and Input Boundaries

### File paths

- `filepath.Clean` 只做词法清理，不阻止符号链接逃逸、Windows 盘符/UNC、大小写与保留名问题，不能作为安全校验。
- 1.24 起 `os.OpenRoot(dir)` 返回的 `*os.Root` 把文件操作限制在目录树内：路径中试图逃出根的 `..`、指向根外的符号链接都会报错；方法可并发使用。它适合下载/解压/模板/静态资源读取。
- `os.Root` 的边界仍要看清：不阻止 bind mount、跨文件系统、`/proc` 特殊文件与设备文件；Unix 上 `Chmod`/`Chown`/`Chtimes` 存在 TOCTOU；`GOOS=js`/`wasip1` 支持有限；它不是进程沙箱。解压场景还要限制单文件大小、总大小、条目数与压缩比（zip bomb），并拒绝绝对路径/`..`。

### Parsers and encodings

- 1.27 的 `encoding/json/v2` 默认拒绝非法 UTF-8 与对象内重复键，比 v1 更严格；v1 兼容层底层使用 v2，错误文案可能变化。对外接口要显式限制请求体大小（`http.MaxBytesReader`/`io.LimitReader`）、JSON 深度/字段数，并对未知字段做 `DisallowUnknownFields`（v1）或 v2 对应选项，避免 mass assignment。
- XML 防 XXE：标准库 `encoding/xml` 不解析外部实体，但仍要限制输入大小与嵌套深度；不要用正则解析 HTML/XML/JSON。
- 二进制协议要校验长度字段与剩余字节，防止整数溢出导致提前分配巨大缓冲区；使用 `encoding/binary` 的固定宽度类型并检查 `int` 转换。
- 模板：输出 HTML 用 `html/template`（自动上下文转义）；`text/template` 不转义，只能用于非 HTML 文本。模板内容来自不可信用户时等同于代码注入。
- 命令执行：用 `exec.CommandContext(ctx, name, args...)` 传参数列表，不要拼 `sh -c` 字符串；文件名/参数做白名单；限制子进程超时与输出大小。

### HTTP and network boundaries

- 服务端设置 `ReadHeaderTimeout`、`ReadTimeout`、`WriteTimeout`、`IdleTimeout`、`MaxHeaderBytes`；请求体设上限；上传/下载路径做鉴权与路径隔离。
- `http.Client` 默认无超时；必须设 `Timeout` 或使用带 deadline 的 `context`；重定向默认跟随最多 10 次，敏感请求要自定义 `CheckRedirect` 防止跨域泄漏 header。
- 反向代理场景不要信任客户端传入的 `X-Forwarded-For`/`X-Real-IP`，除非有可信代理白名单；`Request.Host`、`URL` 校验要覆盖 SSRF（限制目标网段/协议/端口，禁用内网元数据地址）。
- 长连接/流式接口（SSE/WebSocket）要设置读/写 deadline、心跳与连接数上限；`Server.Shutdown` 不会等待 hijack 连接，需业务自行关闭。

## Supply Chain and Build Integrity

| 控制点 | 做法 |
| :--- | :--- |
| 模块校验 | `go.sum` 记录内容哈希；保持 `GOSUMDB=sum.golang.org` 默认值，私有模块通过 `GOPRIVATE`/`GONOSUMDB` 精确配置；`go mod verify` 校验本地缓存 |
| 依赖最小化 | 定期 `go mod tidy`，`go list -m all` 审计直接/间接依赖；避免引入维护停滞或过大的依赖 |
| 漏洞扫描 | CI 跑 `govulncheck ./...`（基于调用图找可达漏洞，比只列版本噪声小）；可用 `go get -tool` 固定工具版本 |
| 工具链版本 | 受控环境用 `GOTOOLCHAIN=local` 或固定版本，避免 `GOTOOLCHAIN=auto` 按 `go.mod` 悄悄下载新工具链；升级 Go 版本前在 CI 复现构建并比对 `go version -m` |
| 构建可追溯 | `go version -m binary` / `runtime/debug.ReadBuildInfo` 记录工具链、依赖、VCS 提交与 `GOFIPS140`；`-trimpath` 去掉构建机路径；产物存哈希与来源 |
| CI 环境变量 | 不让不可信 PR 改写 `GOFLAGS`、`GOPROXY`、`GOSUMDB`、`CC`；构建脚本与依赖缓存目录做权限隔离 |
| 发布签名 | 发布二进制/镜像做签名与校验（cosign/Sigstore 等），部署侧验证签名；镜像基础层最小化，不带编译工具链 |

依赖漏洞处理流程：确认可达性（govulncheck）→ 评估可利用条件 → 升级/替换/缓解 → 回归测试 → 记录例外与到期时间；不要因为"扫描器没报"就认为没有风险。

## Runtime Hardening

- **堆基址随机化**：1.26 起 64 位平台默认启用 `RandomizedHeapBase64`，提高利用内存地址的难度；但它不是内存安全的替代品，也不影响逻辑漏洞。
- **调试端点**：`net/http/pprof`、`/debug/vars`、trace 端点会暴露 goroutine 栈、函数名、内存概况、标签与命令行；生产应挂在独立管理端口 + 鉴权/网络 ACL，不要注册到公网 `DefaultServeMux`，也不要暴露 `expvar` 全量变量。
- **traceback 与 labels**：1.27 起 traceback 会带 goroutine labels；如果你用 `pprof.Labels`/`trace.WithRegion` 放了敏感业务标识（用户 ID、token），可用 `GODEBUG=tracebacklabels=0` 关闭 traceback 中的标签输出，或在标签里只放非敏感 ID。
- **GODEBUG 开关**：`panicnil`、`madvdontneed`、`cgocheck`、`fips140` 等会改变运行时行为；生产只保留经过评审的项，不要用 `GODEBUG` 掩盖问题。旧开关会随版本移除：1.27 已永久移除 `asynctimerchan`，设置旧值会让 `go` 命令直接失败。
- **崩溃与转储**：`GOTRACEBACK=crash` 用于拿 core dump；生产注意 core dump 可能含内存中的密钥，需限制权限与加密存储；`GOTRACEBACK=none` 可避免栈信息外泄但会降低排障能力。
- **资源耗尽**：设置 goroutine/连接/请求并发上限与超时；对 CPU/内存设置容器限额（见 [Production](/docs/CS/Go/Engineering/Production.md)），防止单个请求打满运行时；注意 `runtime/pprof` 的 CPU profile 与 trace 会带来额外开销，不要长期开启。

## Security Checklist

- [ ] 代码中 `unsafe`/cgo/`//go:linkname` 有清单、有负责人、有测试与 fuzz；生产未使用 `-checklinkname=0`
- [ ] TLS `MinVersion >= 1.2`（新服务 1.3），无 `InsecureSkipVerify`；证书链完整、私钥权限受控
- [ ] FIPS 需求已确认：`GODEBUG=fips140`、`GOFIPS140` 与构建记录一致；后量子算法能力已评估
- [ ] 文件访问使用 `os.Root` + 大小/数量限制；压缩包防路径穿越与 zip bomb
- [ ] JSON/XML/表单等输入有大小与深度限制；JSON v2 重复键/非法 UTF-8 行为经测试验证
- [ ] HTTP 服务端与客户端均有超时；请求体/头部大小受限；SSRF 目标有白名单
- [ ] 密钥/随机数/密码哈希使用标准库或 `x/crypto` 审核过的实现；日志无敏感信息
- [ ] 依赖有 `go.sum`、`go mod verify`、`govulncheck`；CI 固定 `GOTOOLCHAIN` 与构建环境变量
- [ ] pprof/vars/trace 端点不暴露公网；traceback labels 已评估；`GODEBUG` 开关有评审记录
- [ ] 生产响应计划包含漏洞通告、Go 版本升级与后量子迁移窗口

## Version Notes

| 版本 | 安全相关变化 |
| :--- | :--- |
| Go 1.21 | `runtime.Pinner`；`GOEXPERIMENT=cgocheck2`；`GOTOOLCHAIN` 自动切换 |
| Go 1.23 | `//go:linkname` 收紧；timer channel 同步语义消除陈旧值；`unique` 包 |
| Go 1.24 | `os.Root`；FIPS 140-3 模式；`weak`/`AddCleanup` |
| Go 1.26 | 64 位堆基址随机化默认；Green Tea GC 默认；`errors.AsType` |
| Go 1.27 | `crypto/mldsa` 与 TLS 1.3 ML-DSA/MLKEM1024；`encoding/json/v2` 严格默认；traceback 带 goroutine labels（可用 `tracebacklabels=0` 关闭）；永久移除 `asynctimerchan` |

## Links

- [Go 语言总览](/docs/CS/Go/Go.md)
- [StandardLibrary](/docs/CS/Go/Engineering/StandardLibrary.md)
- [CGO](/docs/CS/Go/Toolchain/CGO.md)
- [Module](/docs/CS/Go/Toolchain/Module.md)
- [Production](/docs/CS/Go/Engineering/Production.md)

## References

1. [Go 1.27 Release Notes](https://go.dev/doc/go1.27)
2. [FIPS 140-3 in Go](https://go.dev/doc/security/fips140)
3. [Go 1.24 Release Notes: os.Root](https://go.dev/doc/go1.24)
4. [Go Module Reference](https://go.dev/ref/mod)
5. [OWASP Go Secure Coding Practices](https://owasp.org/www-project-go-secure-coding-practices-guide/)