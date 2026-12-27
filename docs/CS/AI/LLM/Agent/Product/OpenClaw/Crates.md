## Introduction

`crates/` 在 v2026.12.20 只有 **4 个 crate**，但它不是一个包：根 `Cargo.toml` 的 `members` 只有 `openclaw-gateway-client` 与 `openclaw-node-host` 两个，另外两个 iroh crate 各自写了空的 `[workspace]` 表，**自己是自己的根**。

| crate | 文件 | 体积 | edition / MSRV | 产物 | 在哪个工作区 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `openclaw-gateway-client` | 6 | 128.2 KB | 2021 / 1.93 | rlib | `crates/` 成员 |
| `openclaw-node-host` | 16 | 428.8 KB | 2021 / 1.93 | rlib + bin `openclaw-node` | `crates/` 成员 |
| `openclaw-iroh-node` | 7 | 18.4 KB | **2024** / 1.93 | `cdylib`（napi-rs v3） | 独立，自锁工具链 1.99.0 |
| `openclaw-iroh-ffi` | 9 | 31.4 KB | **2024** / 1.93 | `rlib` + `cdylib` + `staticlib`（uniffi 0.31.2） | 独立 |

文件数与体积含 `Cargo.toml`、`build.rs` 与 `tests/`。**注意检出口径**：本地是 sparse 检出，`.github/` 不在树里，所以「两个 iroh crate 由各自的 workflow 单独构建」这句只能读到 `Cargo.toml` 注释（`iroh adds ~260 crates and a cdylib needs a Node host to link tests`），CI 实际配置未实测。

一句话定位：**Rust 这一侧不做业务，只做三件事**——把 Gateway 契约实现成可复用传输、把 node 的命令运行时做成有界执行器、把 iroh 的 QUIC 面剥到只剩字节进出。协议语义、配对权威、能力判定全在 TypeScript 侧；Rust 只保证「按契约跑、按预算停、按证明签」。

七个最容易误解的问题，对应的落点：

| 问题 | 答案落在 |
| :--- | :--- |
| 协议版本号在 Rust 里手写还是跟着 TS 走 | 构建期从 `packages/gateway-protocol/src/version.ts` 生成，见「生成而不是抄写」 |
| 证书 pin 到底替代了什么 | 只有 CA 与主机名校验；签名校验仍然必须做 |
| 客户端能不能一直挂请求 | 有界：`max_in_flight` + 一条带 cancel 槽的命令流 |
| 出问题该重连还是该停下 | `ReconnectAction` 四态分类，其中 `Pause` 有五类 |
| 设备身份私钥谁保管 | 库里可以完全不保管，交给宿主系统凭据库签 |
| sidecar 那套二进制帧管什么 | 只给「本机 supervisor ↔ 子进程」用，管顺序、方向、代数与认证 |
| 两个 iroh crate 为什么不在工作区 | 依赖图体量与链接测试要求不同，各自独立构建 |

## Mental Model

三个维度彼此正交，混起来就会得出错误结论：

1. **进程角色**：谁在跑。`gateway-client` 是库，跑在谁的进程里都行；`node-host` 既是库也是可执行文件（`openclaw-node --config <path>`）；两个 iroh crate 是**原生绑定**，跑在 Node 宿主或 Swift/Kotlin 应用里。
2. **规则来源**：谁定契约。协议版本、语句类型、命令名、能力表都在 TypeScript 包里；Rust 侧的做法是**构建期生成**或**运行期交给调用方**，绝不复制一份常量。
3. **密钥归属**：谁持有私钥。库可以自己生成（`NodeIdentity::generate()`），也可以完全不管——`DeviceSigningRequest` 把待签的规范载荷交出去，宿主在 Keychain / TPM 里签完再交回。

图 1. Crates 全景：一个工作区、两个孤岛、三条出口：上层读法是从左到右——TS 契约是唯一真相，Rust 只做实现与边界。

<div style="text-align: center;">

![](./img/openclaw-crates.svg)

</div>

## One Workspace, Two Islands

根 `Cargo.toml` 只有三行有效内容：`members`、`resolver = "2"`。没有 `[workspace.dependencies]`，没有 `[profile.*]`——每个成员自己声明版本，两处都写着 `publish = false`，`rust-version = "1.93"`。

两个 iroh crate 的空 `[workspace]` 表是刻意的：一旦被父工作区吸收，`openclaw-iroh-node` 的 `iroh = "=1.7.0"` 会把约 260 个 crate 拉进共享依赖图，而 `crates/` 的 workspace job 只该编译「纯 Rust、能被 `cargo test` 直接链接」的那两个成员。`openclaw-iroh-node` 还额外钉了 `rust-toolchain.toml`（`channel = "1.99.0"`、`profile = "minimal"`），比声明的 MSRV 1.93 更严——因为它依赖的 napi 宏对编译器版本敏感。

两个 crate 的 `[profile.release]` 完全一样：`lto = true`、`codegen-units = 1`、`strip = "symbols"`。这是 cdylib 交付的常规配置，但值得记住后果：**发布构建慢、调试符号全丢**，所以任何一个「线上崩在 Rust 里」的问题都必须先在 debug 或 `lto=false` 的构建上复现。

`openclaw-node-host` 还带两条 lint 纪律：`[lints.rust] unsafe_code = "forbid"`，`[lints.clippy] all` 与 `pedantic` 都只到 `warn`，唯独把 `too_many_lines` 放开。这条豁免是必要的——`runtime.rs` 一个文件 69.5 KB，`sidecar_runtime.rs` 81.7 KB，按 pedantic 的行数阈值必然报警。

## gateway-client: Generated, Not Transcribed

`build.rs` 干一件很小但很关键的事：读 `../../packages/gateway-protocol/src/version.ts`，按 `export const <NAME> = ` 前缀逐行找四个常量，剥掉 ` as const;` 后缀，解析成 `u32`，写成 `$OUT_DIR/protocol_versions.rs`；`lib.rs` 里用一个 `include!` 的 `mod protocol` 把它挂上去。

```rust
//! Gateway compatibility levels generated from the canonical protocol owner.
pub mod protocol {
    include!(concat!(env!("OUT_DIR"), "/protocol_versions.rs"));
}
```

生成的是四个数：`PROTOCOL_VERSION`、`MIN_CLIENT_PROTOCOL_VERSION`、`MIN_NODE_PROTOCOL_VERSION`、`MIN_PROBE_PROTOCOL_VERSION`。三处细节决定了这套做法的价值：

- **找不到就编译失败**。`unwrap_or_else(|| panic!("missing canonical protocol constant {name}"))`——TS 侧改名，Rust 侧编译期就炸，而不是运行时拿着过期的数字连不上。
- **有 `rerun-if-changed`**。只盯那一个文件，不因为整个 `packages/` 变动而全量重编。
- **只生成数字，不生成语义**。能力表、错误码、帧结构都不进 Rust；Rust 侧只用这四个数做兼容判断。

## Three Trust Modes, One verifier

`TlsTrust` 只有两支：`SystemRoots` 与 `Pinned([u8; 32])`。`tls_trust(Option<&str>)` 把这个选择变成一次解析：`None` → 系统根，`Some(hex)` → 必须是 **64 个十六进制字符**，否则报 `Gateway TLS fingerprint must be 64 hexadecimal characters.`。

真正做判断的是 `GatewayTlsVerifier`，它实现 rustls 的 `ServerCertVerifier`，内部状态是三支：`Pinned`、`Deferred`，以及被 `Option` 包住的「用系统根」——后者压根不装自定义 verifier。两条通路的行为完全不同：

| 通路 | 证书怎么判 | 谁最后拍板 |
| :--- | :--- | :--- |
| `pinned_tls_config` | `Sha256::digest(leaf)` 与 pin 做 `ct_eq` 常量时间比较 | 库自己 |
| `deferred_tls_config` | 只把 leaf + 中间证书 + OCSP **抄**进 `CapturedTlsCertificate`，证书链总字节超 **64 KiB** 直接拒 | 调用方实现的 `TlsCertificatePolicy` |

pinned 分支的注释把边界写得很清楚：**pin 替代的是 CA 与主机名校验，签名校验仍然走下面两个方法**（`verify_tls12_signature` / `verify_tls13_signature` 仍然调用 `verify_*_signature(..., &self.supported_algorithms)`）。也就是说，pin 证明的是「我连的是那张证书」，签名证明的是「对端确实持有它的私钥」，两件事缺一不可。

不匹配时的错误文案是**稳定字符串** `TLS_PIN_MISMATCH_ERROR = "Gateway TLS certificate fingerprint mismatch"`，不是给人看的提示——它要被上层 `reconnect.rs` 的 `is_tls_configuration_error` 匹配出来，归类成「配置问题，别重连」。

deferred 通路多了两道保险，写得很克制但都很关键：

```rust
// A resumed session can omit fresh certificate verification. Every native-policy attempt
// must provide fresh evidence, and no early application data may precede its decision.
config.resumption = rustls::client::Resumption::disabled();
config.enable_early_data = false;
```

会话恢复会让「这次没重新验证书」变成合法行为，0-RTT 早数据会在策略拍板前就发出去。两者都必须关掉，否则「先验证书再发凭据」这条纪律就被绕过了。连接顺序也是同一个纪律的体现：手写 TCP connect → rustls 握手 → **取证据 → 调 policy → 通过后**才 `client_async_with_config` 做 WebSocket 升级。注释原话是 `This is the first application write on this exact TLS stream`；policy 拒绝、超时或取消时，drop 掉整个 connect future 就会关掉连接。

还有两道前置检查：`Pinned` 或 `tls_certificate_policy` 存在时，URL 必须是 `wss://`，否则直接 `Tls("Gateway TLS fingerprint requires a wss:// URL")` / `InvalidUrl`。

## Handshake: Three Timeouts, One Bounded Fallback

`connect_once` 是一条直线，四段各有自己的时钟：

| 阶段 | 预算 | 常量 |
| :--- | :--- | :--- |
| TCP + TLS + WS 升级 | 10 s | `DEFAULT_CONNECT_TIMEOUT` |
| 等 Gateway 发 challenge（nonce + 签发时间） | 15 s | `DEFAULT_CHALLENGE_TIMEOUT` |
| 调用方的 `make_params` 造参数 | 无超时（同步回调延迟） | — |
| 发 `connect` 请求并等 `hello` | 30 s | `DEFAULT_REQUEST_TIMEOUT` |

`request_id` 是写死的 `"rust-gateway-connect-1"`——每条连接只发一次 connect，不需要区分。

`connect_with_protocol_fallback` 是唯一允许的例外：只重连**一次**，且必须同时满足四个条件才重连——`method == "connect"`、`details.expectedProtocol == expected_protocol`、`details.code == "PROTOCOL_MISMATCH"` 或消息小写后含 `protocol mismatch`、以及错误确实是 `ClientError::Gateway`。回退连接会**重新取一次 challenge**，并把 `ConnectAttempt::ProtocolFallback { expected_protocol }` 传给回调，让调用方据此重建参数——因为 `connect` 的参数里带着协议版本与签名，换版本就必须换签名。

## A Bounded Command Stream

会话建立后，所有 RPC 走同一条 `mpsc` 命令流，容量是 `max_in_flight.max(1).saturating_add(1)`。这个 `+1` 不是随手加的，注释写明：**给取消留一格**，否则所有 RPC 槽位都被调用方的请求占满时，超时的请求连「取消自己」都发不出去。

配套的四道约束：

1. **permit 随命令穿过 session task**。信号量在调用方获取，所有权跟着 `SessionCommand::Request` 进通道，直到响应回来才释放。调用方 drop 掉自己的 future 也不会让在途请求超发。
2. **取消是独立的命令**。`RequestCancellation` 在 `Drop` 里发 `SessionCommand::CancelRequest { id }`，并用一个 `Arc<AtomicBool>` 标记——正常完成时先 `disarm()`，避免「结果已经回来了还去发取消」。
3. **事件缓冲有两道闸**。`event_capacity = 256` 与 `max_event_buffer_bytes = 64 MiB`；消费者落后时不是静默丢，而是退回 `ClientError::EventLagged(lag)`，`lag` 是真实落后条数（`frame.index - cursor`）。
4. **控制通道与数据通道分开**。`ping` 走容量为 1 的 control 通道与独立信号量 `control_in_flight`，注释是 `never consumes a Gateway RPC slot`。

三个请求 API 的区别只在「谁拥有生命周期」：

| API | 截止 | 用途 |
| :--- | :--- | :--- |
| `request` | 固定 `request_timeout`（30 s） | 普通 RPC |
| `request_with_deadline` | 调用方给 `Instant` + 一个准入守卫 | 需要在写入前最后判断一次授权 |
| `request_until_cancelled` | 无截止 | 长任务，由调用方 drop 决定结束 |

两个守卫 API 的差别很微妙：`request_with_deadline` 的守卫拿到的是 `&mut DispatchContext`，只能调一次 `enqueue()`；`request_with_dispatch_deadline` 允许守卫**把授权锁一直持到 WebSocket 入队那一刻**，代价是 `enqueue()` 之后不能再拒绝——文档原话是 `Rejecting after enqueue retires the session because the frame can no longer be withdrawn from the WebSocket sink.`。

错误枚举 16 支，其中三支是「连接层的时间」：`ConnectTimeout`、`ChallengeTimeout`、`WriteTimeout`；`Gateway { method, code, message, details, retryable, retry_after_ms }` 是唯一带服务端结构的。

## node-host: A Bounded Command Runtime

`openclaw-node-host` 的公开面按职责切开：`host`（headless 宿主与配置）、`node`（node 侧客户端与握手）、`identity`（Ed25519 与 v3 载荷）、`lifecycle`（状态机与设备令牌）、`reconnect`（重连分类）、`runtime`（命令运行时）、`duplex`（双向流）、`sidecar_*`（子进程协议、握手、桥接）。

命令运行时的预算是六个常量叠出来的：

| 约束 | 默认 | 上限/说明 |
| :--- | :--- | :--- |
| 并发命令 | 8 | `DEFAULT_MAX_CONCURRENCY` |
| 单次输入 | 256 KiB | `DEFAULT_MAX_INPUT_BYTES` |
| 单次输出 | 256 KiB | `DEFAULT_MAX_OUTPUT_BYTES` |
| 默认超时 | 30 s | `DEFAULT_HANDLER_TIMEOUT` |
| 超时上限 | 5 min | `DEFAULT_MAX_HANDLER_TIMEOUT` |
| 结果宽限 | 100 ms | `DEFAULT_RESULT_GRACE` |
| 双工心跳 | 5 s | `DUPLEX_HEARTBEAT_INTERVAL` |
| 双工待处理输入 | 64 KiB | `duplex::DEFAULT_PENDING_INPUT_BYTES` |
| 进度分片 | 16 KiB | `duplex::PROGRESS_CHUNK_BYTES` |

「准入策略」是个刻意留出来的洞：`CommandRuntimeBuilder::admission_policy` 接受一个异步回调，在**任何 handler 跑之前**拿到 `InvocationAdmissionContext { invocation, cancellation }`。文档把权威归属写得没有余地——`The Gateway remains authoritative for node pairing and approved command surfaces.` 这个回调只是让原生宿主把**本机**的审批状态叠上去，而不是把策略搬进 Rust。

双工 handler 拿到的是 `InvocationIo`：有序输入、UTF-8 进度输出、心跳、协作式取消。取消用的是 `CancellationToken`（`watch::Sender<bool>` 包一层），`is_cancelled()` 给同步检查，`cancelled()` 给异步等待；`InvocationContext` 对普通命令也带这个 token，所以「超时」和「断连清理」都只有一条取消路径。

## v3 Device Proof: 11 Fields, One Pipe

`identity.rs` 里最重要的一段不是签名，而是**载荷怎么拼**：

```rust
let payload = [
    "v3", &device_id, "node-host", "node", "node", "",
    &signed_at_text, signature_token.unwrap_or_default(),
    nonce, &platform, &device_family,
].join("|");
```

十一段用 `|` 连接。其中前三段是客户端类型与角色位（`node-host`、`node`、`node`），**第六段恒为空串**——源码里就是字面量 `""`，注释未说明用途，按保留位处理即可，改动前先与 Gateway 侧的验签实现对齐。两个字符串字段先过 `normalize_metadata`：`trim()` 再 `to_ascii_lowercase()`。设备 ID 不是随机数，而是 `sha256(public_key)` 的**小写 hex**（64 字符）。

`DeviceSigningRequest` 的存在理由是「私钥不一定在库里」：构造函数验证公钥可用（`VerifyingKey::from_bytes`），把载荷备好；宿主持有私钥、签完把 64 字节原始签名交回 `finish()`；`finish()` 用同一个公钥验证签名，**验不过就报 `InvalidSignature`**——也就是说库不只拼载荷，还替宿主做了一次自检。

`Debug` 实现是被专门写过的：`payload` 字段打印成 `<redacted>`，测试 `signing_request_debug_redacts_the_canonical_payload` 断言 debug 输出里既没有哨兵 nonce 也没有哨兵 bearer token。`SidecarSessionKey` 同样把 `Debug` 写成 `SidecarSessionKey([redacted])`，并在 `Drop` 里 `zeroize()`。

`NodeIdentity` 则完全不选持久化方案：`generate()` 用 `getrandom` 填 32 字节，`from_secret_bytes()` 恢复，`secret_bytes()` 交回给调用方存进系统凭据库。公钥编码统一是 `URL_SAFE_NO_PAD`。

## Reconnect: Four-State Classification, One Token Fallback

`ReconnectPolicy` 不睡眠、不持有应用状态，只做分类——`after_failure()` 返回四态之一：

| 动作 | 触发 | 细节 |
| :--- | :--- | :--- |
| `KeepSession` | 错误发生在会话内的请求上 | 不重连，只把错误交给调用方 |
| `RetryWithStoredDeviceTokenAfter(250 ms)` | Gateway 明确要求换令牌，且调用方声明「可信端点」 | **全局只用一次**，`connected()` 才重置 |
| `Pause(..)` | 五类不可自愈原因 | 见下表 |
| `RetryAfter(d)` | 其余 | `1 s` 起倍增、封顶 `30 s`；Gateway 给了 `retryAfter` 就用它，但仍 `min(maximum_delay)` |

`Pause` 的五类分得很细，因为「停下来等人」和「等一会儿重试」是两种完全不同的运维动作：

| 变体 | 典型来源 |
| :--- | :--- |
| `DevicePairing(DevicePairingRequest)` | 未配对 / 角色升级 / 范围升级 / 元数据升级 |
| `Authentication { detail_code }` | 凭据被撤或令牌不匹配 |
| `Protocol { detail_code }` | challenge 非法、帧非法 |
| `Configuration` | URL 非法、明文连远端、TLS 配置错误（含 pin 不匹配） |
| `LocalIdentity` | `ConnectParams` 或 `Identity` 失败——本机签名材料坏了 |

`DevicePairingRequest` 有 11 个字段，全部来自 Gateway 的 `details`，并且经过 `ConnectErrorDetails` 的**有界归一化**：`code` 截 80 字符、`deviceId` 128、`remediationHint` 240，空白折叠成单空格。「有界」在这里不是洁癖——这些字段最终会进日志与 UI。

## sidecar: Binary Frames to a Local Child

`sidecar_protocol.rs` 解决的是「supervisor 拉起子进程后，怎么在一个管道上安全地多路复用」。帧格式固定头 **31 字节**：

| 偏移 | 字段 | 说明 |
| :--- | :--- | :--- |
| 0 | `FRAME_MAGIC` = `OCSC` | 4 字节 |
| 4 | `protocol_major` | u16 BE，当前 `1` |
| 6 | `protocol_minor` | u16 BE，当前 `0` |
| 8 | `direction` | u8，`1` = supervisor→runtime，`2` = runtime→supervisor |
| 9 | `generation` | u64 BE，进程换代计数 |
| 17 | `sequence` | u64 BE，单向单调 |
| 25 | `session_len` | u16 BE |
| 27 | `payload_len` | u32 BE |
| 31 | `session_id` | 变长 |
| — | payload | JSON |
| 末尾 | HMAC-SHA256 | 32 字节，覆盖整帧（不含自身） |

`MIN_FRAME_BYTES = 65`（31 + 32 + 最小 2 字节会话 ID）。三个设计选择值得记住：

- **`SIDECAR_MAX_FEATURE_BITS = (1 << 53) - 1`**。注释是「每个 JSON 实现都能精确表示的最大位掩码」——feature 走 JSON 数字，超过 2^53 就会被浮点吃掉。
- **协商只做交与最小**。`negotiate_sidecar_protocol` 校验两边角色不同、major 必须都是 1、本地 minor 不能超过实现版本（`UnsupportedLocalMinor`），然后 `feature_bits` 取 `&`、三个 limit 逐个取 `min`。谁都不能抬高对方的上限。
- **拒一帧就退役整条通道**。`open()` 只要 `open_active()` 出错就 `retire()`；文档补了一句关键语义：`A rejected frame never advances the receive high-water mark.` 序列号不被污染。

握手是**两帧**、且**启动固定用 minor 0**（`SIDECAR_BOOTSTRAP_MINOR`）——因为老对端必须能读懂第一帧里的 offer。状态机三层：supervisor 先 `start()` 发 offer，runtime `receive()` 出接受帧，runtime 自己 `complete_acceptance()` 之后才允许业务流量；在此之前它停在 `AcceptancePending`，注释写明「active traffic cannot race ahead of the final bootstrap frame」。

`sidecar_runtime.rs` 再叠一层：认证握手之后紧跟**一次性配置交换**（`SidecarConfigurationExchange`），supervisor 封一份 `SidecarRuntimeConfiguration`，runtime 校验后按下发清单自行推导 manifest 并回一个「确认的是这一份 manifest」的 ack。`SidecarRuntimeBridge` 只有构造器、没有变更 API——能力变化必须开新一代桥与进程。

## headless host: No Secrets Ever in Config

`openclaw-node --config <path>` 是唯一的启动方式（`--help` / `--version` 之外多一个参数都报 usage 错）。配置文件是 `deny_unknown_fields` 的 JSON，**上限 64 KiB**，字段十三个：

`gatewayUrl`、`displayName`、`instanceId`、`healthListen`、`statusCommand`、`authKind`、`authEnv`、`identitySecretEnv`、`maxConcurrency`、`maxInputBytes`、`maxOutputBytes`、`defaultTimeoutMs`、`maxTimeoutMs`。

校验里有六条硬规则，每一条都在防一类事故：

1. `gatewayUrl` 不能为空、不能有首尾空白（防手滑把空格签进 URL）。
2. `healthListen` 必须是 **loopback**——健康端点不能对外。
3. `statusCommand` 不能落在 `system` 保留命名空间（`system` 或 `system.*`）。
4. `authEnv` 与 `identitySecretEnv` 都非空，且**不能是同一个变量名**（认证令牌与身份种子混用一次就泄露一次）。
5. 并发、输入、输出、两个超时都必须为正，且 `defaultTimeoutMs <= maxTimeoutMs`。
6. 密钥本身**不进配置文件**：`HostConfig::load` 的文档明确 `Secret material is never accepted directly in this file.`，真正的值由 `HostCredentials::load(&config)` 从环境变量取。

`AuthKind` 四态：`Token`（默认）、`BootstrapToken`、`DeviceToken`、`Password`。关闭信号平台化：Windows 只认 `ctrl_c`，Unix 同时认 `interrupt` 与 `terminate`；信号流结束（`recv()` 返回 `None`）时退化成 `pending()`——不因为信号通道异常关闭就误判退出。

## The Two iroh Pieces: Bytes Only

两个 iroh crate 都钉 `iroh = "=1.7.0"`，注释说明理由：`Same iroh as the iroh-relay and the browser crate: the wire must match exactly.` 精确版本号在这里不是保守，而是协议要求。

`openclaw-iroh-node`（napi-rs v3）的自我约束写在 lib 文档第一行：`the smallest iroh surface the tunnel ingress needs`，并且 `Every byte payload crosses the boundary as a Buffer/Uint8Array (one memcpy), never as a JS number array.` 7 个文件分三块：`endpoint`、`conn`（`remote_id`、`open_bi` / `accept_bi`、`set_max_concurrent_bi_streams`、`close(code, reason)`、`closed()`、`path_kind`、`rtt_ms`）、`stream`（两个半部各自一把互斥锁）。

`stream` 的取消设计值得单独记：`stop` 与 `reset` **先抬本半部的 cancel 信号**，让挂起的读写放弃锁，然后才去等对端。注释原话是 `so they never wait on a peer that stays silent or withholds flow-control credit`——否则一个不说话的对端就能让关闭流程卡死。

`openclaw-iroh-ffi`（uniffi 0.31.2）把同样的面交给 Swift/Kotlin，`lib.rs` 第一行划清边界：`Transport only: native apps own enrollment, verified destinations, and tunnel framing.` 关键补丁是 `CancelToken`：Swift 生成的 async 调用**无法取消** Rust future，所以调用方持一个 token、在自己的 task 取消回调里 `cancel()`，token 幂等且对拿到它的所有操作生效。错误枚举六支：`InvalidArgument`、`EndpointClosed`、`Cancelled`、`Transport`、`StreamReset{code}`、`StreamStopped{code}`；code 一律按 `code must be in 0..2^62` 转 VarInt。

Android 多一个 `jni = "=0.22.4"` 依赖，注释是 `Application/VM lifetime bridge for iroh's system DNS resolver`——DNS 解析要拿到 Android 的 `Application` 上下文，这是 JNI 桥唯一的存在理由。`zeroize = "=1.9.1"` 也被显式钉住，理由是 `required to erase our temporary native seed`。

绑定配置在 `uniffi.toml`：Swift 模块 `OpenClawIroh`、FFI 模块 `OpenClawIrohFFI`；Kotlin 包 `ai.openclaw.iroh`、cdylib 名 `openclaw_iroh_ffi`。

## Corrections

常见误解与真实情况对照：

| 常见说法 | 实际情况 |
| :--- | :--- |
| `crates/` 是一个工作区，四个成员 | 根工作区只有两个成员；两个 iroh crate 各自 `[workspace]` 独立构建 |
| Rust 侧手写一份协议版本号 | `build.rs` 从 TS 的 `version.ts` 生成，缺常量直接编译失败 |
| 配了证书 pin 就不用验签名了 | pin 只替代 CA 与主机名校验，`verify_tls12/13_signature` 仍然执行 |
| deferred 证书策略可以复用会话 | 恢复被禁用（`Resumption::disabled()`）、早数据关闭，每次都要新证据 |
| 请求没有并发上限 | `max_in_flight`（默认 64）+ 命令流容量 +1 专供取消 |
| 会话落后就静默丢事件 | 返回 `EventLagged(lag)`，带真实落后条数 |
| 设备私钥必须存在库里 | 可以不存：`DeviceSigningRequest` 只交载荷，宿主在 Keychain/TPM 签 |
| 重连总是指数退避 | 四态分类；令牌回退 250 ms 且只用一次，五类原因直接 `Pause` |
| sidecar 帧是文本协议 | 二进制固定头 31 B + JSON payload + 32 B HMAC-SHA256 |
| feature 位可以随便用高位 | 上限 `2^53 - 1`，因为要过 JSON 数字 |
| iroh 版本可以放宽到 `^1.7` | 精确 `=1.7.0`，与 relay、浏览器侧线格式必须一致 |

## 读这一册要记住的三件事
1. **Rust 侧不做决定，只做实现与边界**。协议版本生成、命令授权由 Gateway 定、身份私钥交给宿主——三处都是「把权威留在原处」的具体做法。
2. **每个「有界」都有对应的事故**。`+1` 的命令槽对应取消发不出去；64 KiB 证书链对应内存放大；2^53 的 feature 对应 JSON 精度；`stop` 先抬 cancel 对应不说话的对端。
3. **两个孤岛是依赖图的选择，不是疏忽**。260 个 crate 与 cdylib 链接测试要求，决定了它们不能和 `crates/` 的纯 Rust 成员共享一个 workspace。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [NodeHost](/docs/CS/AI/LLM/Agent/Product/OpenClaw/NodeHost.md)
- [Protocol](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Protocol.md)
- [GatewayClient](/docs/CS/AI/LLM/Agent/Product/OpenClaw/GatewayClient.md)
- [IdProtocol](/docs/CS/AI/LLM/Agent/Product/OpenClaw/IdProtocol.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)
- [Deployment](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Deployment.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [rustls](https://docs.rs/rustls)
- [tokio-tungstenite](https://docs.rs/tokio-tungstenite)
- [napi-rs](https://napi.rs/)
- [uniffi-rs](https://mozilla.github.io/uniffi-rs/)
- [iroh](https://www.iroh.computer/docs)
- [ed25519-dalek](https://docs.rs/ed25519-dalek)
