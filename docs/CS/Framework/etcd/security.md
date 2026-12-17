# etcd Security: TLS, Authentication and RBAC

## Introduction

etcd 的"安全"不是一块开关，而是**四层彼此独立的机制**，混为一谈是排障时最常见的起点：

| 层 | 回答的问题 | etcd 的实现 | 默认状态 |
| :--- | :--- | :--- | :--- |
| 传输安全 | 数据在网上传输时会不会被窃听 / 篡改 | TLS / mTLS | **关闭** |
| 认证（authn） | 你是谁 | 密码 + Token，或客户端证书 CN | **关闭** |
| 授权（authz） | 你能碰哪些 key | RBAC（用户 / 角色 / 区间权限） | 随认证一起开启 |
| 静态加密 | 磁盘上的数据有没有加密 | **etcd 不提供** | — |

四层要分开看的原因很实际：`auth enable` 之后 `etcdctl get` 需要 `--user`，但 `curl http://127.0.0.1:2379/metrics` 依然畅通——`/metrics` 与 `/health` 走独立的 HTTP handler，**不受 v3 RBAC 保护**。反过来，打开 TLS 也不代表有认证（`--auto-tls` 只加密不验身份）。

> 版本基线：etcd 3.7.4（commit `2e8a5c99`，Go 1.26）。以下片段均取自该 tag。授权路径使用 `rangePermCache`（见下文），feature gate 里还留着一条“注释说要删却没删”的配置。

> [!WARNING]
> etcd 的 TLS 只保护**传输中的**数据，**不加密磁盘上的 key/value**。静态加密要靠客户端自己加解密，或用底层存储的加密能力（如 dm-crypt / LUKS）。以为"用了 TLS 就安全了"是选型时最常见的边界误判。

还有一个反直觉点：**鉴权（auth）本身是走 Raft 共识的写操作**。用户、角色、权限必须全集群一致，否则同一请求在不同节点会得到不同裁决。因此 `user add` / `role grant-permission` 都是提案，要等多数派确认；鉴权配置本身依赖 quorum，集群失去多数派时连改权限都做不到。

## Control Plane and Data Plane

鉴权体系由**控制面**和**数据面**组成。

**控制面**负责鉴权元数据的一致性：AuthServer 收到请求后，通过 [Raft](/docs/CS/Framework/etcd/raft.md) 同步，日志条目被半数以上节点确认后，apply 模块经 AuthStore 把规则写入 [boltdb](/docs/CS/Framework/etcd/boltdb.md) 的 `auth` / `authUsers` / `authRoles` bucket。

**数据面**由认证（authn）与授权（authz）组成：认证检查 client 身份是否合法、防止匿名访问；授权检查该身份是否有权操作请求的数据路径。

## Authentication

认证检查 client 身份、防止匿名用户访问。etcd 实现了两种机制：**密码认证**和**证书认证**。认证通过后为提升密码认证性能会分配一个 Token（类似门票），client 后续请求携带它，server 无需每次跑一遍 bcrypt。

### Password Storage: bcrypt + salt + cost

密码认证有两大难点——**保障密码安全性**与**提升认证性能**天然冲突（安全性靠慢哈希，性能要求快）。etcd 的做法是融合三者：底层用 **bcrypt**（基于 Blowfish 的慢哈希，刻意耗 CPU）、每个用户独立的随机 **salt**、可配置的迭代 **cost**，连同算法版本拼成一个字符串存储。`UserAdd` 与 `UserPasswd` 共用同一段哈希逻辑：

```go
// server/etcdserver/v3_server.go
		hashedPassword, err := bcrypt.GenerateFromPassword([]byte(r.Password), s.authStore.BcryptCost())
```

cost 由 `--bcrypt-cost` 指定，默认 `bcrypt.DefaultCost`，有效范围受 `bcrypt.MinCost` / `bcrypt.MaxCost` 约束。bcrypt 的工作量随 cost **指数增长**（每加 1 约翻倍），不是线性增长；调高它会显著拉长每次 `user add` / `user passwd` 与登录校验的耗时。

开启鉴权前必须先创建 `root` 账号（拥有最高读写权限，`root` 角色可授予任意用户）：

```shell
$ etcdctl user add root:root
User root created
$ etcdctl --user root:root auth enable
Authentication Enabled
```

> [!WARNING]
> `auth enable` 的子命令不接受位置参数，但 `--user` 是**持久化 Cobra flag**，写成 `etcdctl auth enable --user root:root` 合法。`--user` 接受 `user:password`、只给 `user`（交互式提示）、配合独立 `--password` 三种形态，另有隐藏的 `--auth-jwt-token` 直接携带 JWT。

鉴权模块用 bcrypt 基于明文密码、随机 salt、cost 迭代算出 hash，把**算法版本 + salt + cost + hash** 拼成字符串，以用户名为 key 存入 boltdb 的 `authUsers` bucket。访问时先调 `Authenticate` 接口：按用户名取出加密密码，hash 里含算法版本 / salt / cost，据此用请求明文算出最终 hash，一致则通过。

### Token Lifecycle

Token 生成由 `TokenProvider` 负责，`--auth-token` 选择实现（默认 `simple`）。两种实现的失效语义不同，不能都概括成“到期后删除”：

| 维度 | Simple Token | JWT |
| :--- | :--- | :--- |
| 是否有状态 | **有**：内存 map 存 token → username，TTL keeper 另存到期时间 | **无**：验证签名与 claim，不保存逐 token 状态 |
| 默认 TTL | 300 秒（`--auth-token-ttl`） | 5 分钟（options 的 `DefaultTTL`） |
| 可描述性 | 字符串不含用户名、签发时间或到期时间 | 含 `username` / `revision` / `exp` claim |
| 抗伪造 | 随机 token，但不像 JWT 那样由服务端签名 | 由配置的签名算法与密钥验证 |
| 续期 | 每次成功使用都会重置该 token 的到期时间 | `exp` 固定，不因使用而延长 |
| 显式失效 | 改密码、删除用户调用 `invalidateUser`；`disable()` 清空全部 | provider 的 `invalidateUser` 是 no-op；依靠签名 revision 与 `exp` |
| 官方定位 | 开发 / 测试环境 | 对安全要求高的环境 |

Simple Token 是**滑动续期**，不是从签发起固定存活 TTL：

```go
// server/auth/simple_token.go
func (t *tokenSimple) info(ctx context.Context, token string, revision uint64) (*AuthInfo, bool) {
	if !t.isValidSimpleToken(ctx, token) {
		return nil, false
	}
	t.simpleTokensMu.Lock()
	username, ok := t.simpleTokens[token]
	if ok && t.simpleTokenKeeper != nil {
		t.simpleTokenKeeper.resetSimpleToken(token)
	}
	t.simpleTokensMu.Unlock()
	return &AuthInfo{Username: username, Revision: revision}, ok
}
```

`simpleTokens` 只保存 token → username；auth revision 是校验时从 AuthStore 读取并传入的，不是 token map 里的字段。TTL keeper 每秒扫描一次，所以过期 entry 的物理删除可能滞后；在删除前成功使用还会续期。

JWT 签出的 token 携带三个 claim，其中 `revision` 是**兜底的旧授权判据**：

```go
// server/auth/jwt.go
	tk := jwt.NewWithClaims(t.signMethod,
		jwt.MapClaims{
			"username": username,
			"revision": revision,
			"exp":      time.Now().Add(t.ttl).Unix(),
		})
```

`tokenJWT.info` 从签名中取回 revision；`isOpPermitted` 随后拒绝 `authInfo.Revision` 小于本节点 auth revision 的请求（返回 `ErrAuthOldRevision`）。因此改变 auth revision 的管理操作会使旧 JWT 在权限检查时失效，不必等 `exp`；但这不是 JWT provider 的逐用户吊销机制，`invalidateUser` 本身是空实现。

`--auth-token-ttl` 只作用于 simple token；JWT 走自己的 `ttl` 选项：

```shell
--auth-token="jwt,priv-key=/path/to/key.pem,sign-method=RS256,ttl=10m"
```

可识别的选项只有四个：`sign-method`、`pub-key`、`priv-key`、`ttl`：

```go
// server/auth/options.go
	optSignMethod = "sign-method"
	optPublicKey  = "pub-key"
	optPrivateKey = "priv-key"
	optTTL        = "ttl"
```

> [!WARNING]
> 未知 JWT 选项只打 `unknown JWT options` warn；但缺失或拼错**必需**的 key 不会静默降级成无签名 token，`opts.Key()` 会返回 `ErrMissingKey` 等错误。键名必须是 `priv-key`，不是 `private-key`。

### Certificate Identity (CN Authentication)

除密码外，还有一条**不依赖密码**的认证路径：从客户端证书的 Common Name 取用户名。

```go
// server/etcdserver/v3_server.go
func (s *EtcdServer) AuthInfoFromCtx(ctx context.Context) (*auth.AuthInfo, error) {
	authInfo, err := s.AuthStore().AuthInfoFromCtx(ctx)
	if authInfo != nil || err != nil {
		return authInfo, err
	}
	if !s.Cfg.ClientCertAuthEnabled {
		return nil, nil
	}
	authInfo = s.AuthStore().AuthInfoFromTLS(ctx)
	return authInfo, nil
}
```

身份解析顺序是 **token 优先，TLS-CN 兜底**：请求带 token 时不会退回 CN；只有没有有效 token 且服务端开启 `--client-cert-auth` 时才读取证书 CN。`VerifiedChains` 由 `crypto/tls` 在证书链验证通过后填写，因此 CN 认证依附于可信 CA 与 mTLS。

```go
// server/auth/store.go
func (as *authStore) AuthInfoFromTLS(ctx context.Context) (ai *AuthInfo) {
	peer, ok := peer.FromContext(ctx)
	if !ok || peer == nil || peer.AuthInfo == nil {
		return nil
	}

	tlsInfo := peer.AuthInfo.(credentials.TLSInfo)
	for _, chains := range tlsInfo.State.VerifiedChains {
		if len(chains) < 1 {
			continue
		}
		ai = &AuthInfo{
			Username: chains[0].Subject.CommonName,
			Revision: as.Revision(),
		}
		md, ok := metadata.FromIncomingContext(ctx)
		if !ok {
			return nil
		}

		// gRPC-gateway proxy request to etcd server includes Grpcgateway-Accept
		// header. The proxy uses etcd client server certificate. If the certificate
		// has a CommonName we should never use this for authentication.
		if gw := md["grpcgateway-accept"]; len(gw) > 0 {
			as.lg.Warn(
				"ignoring common name in gRPC-gateway proxy request",
				zap.String("common-name", ai.Username),
				zap.String("user-name", ai.Username),
				zap.Uint64("revision", ai.Revision),
			)
			return nil
		}
		as.lg.Debug(
			"found command name",
			zap.String("common-name", ai.Username),
			zap.String("user-name", ai.Username),
			zap.Uint64("revision", ai.Revision),
		)
		break
	}
	return ai
}
```

> [!WARNING]
> gRPC-gateway 请求带 `grpcgateway-accept` 时，CN 会被显式丢弃，避免把 proxy 的证书身份当成下游用户。gRPC-proxy 终结客户端 TLS 后，etcd server 看到的也是 proxy 的证书；不能用“所有下游共用 proxy CN”的方式表达最终用户身份。

## Authorization

开启鉴权后，put 请求应用到状态机前还会对发出请求的用户做权限检查。etcd 实现的是 **RBAC**：为每个用户分配角色，为每个角色授予最小化权限。

```shell
$ etcdctl role add app
$ etcdctl role grant-permission app read /foo/          # 前缀读
$ etcdctl role grant-permission app --prefix=true readwrite /pub/
$ etcdctl role grant-permission app readwrite key1 key5  # 区间 [key1, key5)
$ etcdctl user grant-role alice app
```

### Interval Tree

一个用户可能有成百上千条权限。etcd 为提升检查性能引入**区间树**：把角色所有 key 权限合并成两棵区间树（读一棵、写一棵），检查时只需判断请求的 key 落在哪个已授权区间内。`getMergedPerms` 遍历用户的每个角色、每条 `KeyPermission`，按 `PermType` 插入对应的树：

```go
// server/auth/range_perm_cache.go
func getMergedPerms(tx UnsafeAuthReader, userName string) *unifiedRangePermissions {
	user := tx.UnsafeGetUser(userName)
	if user == nil {
		return nil
	}

	readPerms := adt.NewIntervalTree()
	writePerms := adt.NewIntervalTree()

	for _, roleName := range user.Roles {
		role := tx.UnsafeGetRole(roleName)
		if role == nil {
			continue
		}

		for _, perm := range role.KeyPermission {
			var ivl adt.Interval
			var rangeEnd []byte

			if len(perm.RangeEnd) != 1 || perm.RangeEnd[0] != 0 {
				rangeEnd = perm.RangeEnd
			}

			if len(perm.RangeEnd) != 0 {
				ivl = adt.NewBytesAffineInterval(perm.Key, rangeEnd)
			} else {
				ivl = adt.NewBytesAffinePoint(perm.Key)
			}

			switch perm.PermType {
			case authpb.Permission_READWRITE:
				readPerms.Insert(ivl, struct{}{})
				writePerms.Insert(ivl, struct{}{})

			case authpb.Permission_READ:
				readPerms.Insert(ivl, struct{}{})

			case authpb.Permission_WRITE:
				writePerms.Insert(ivl, struct{}{})
			}
		}
	}

	return &unifiedRangePermissions{
		readPerms:  readPerms,
		writePerms: writePerms,
	}
}
```

查询侧按请求形态分两路：`rangeEnd` 为空走 `checkKeyPoint`（点查询，`Intersects`），否则走 `checkKeyInterval`（区间查询，`Contains`）。两者都是 O(logN)——**这就是引入区间树的全部理由**。

权限区间的边界有一套不变量约束（源码注释里的 rule a1~b3），最反直觉的一条是：**开区间用 `rangeEnd = []byte{0x00}` 表示**，而不是留空。

```go
// server/auth/range_perm_cache.go
func isOpenEnded(rangeEnd []byte) bool { // check rule b3
	return len(rangeEnd) == 1 && rangeEnd[0] == 0
}
```

因为 `BytesAffineComparable` 用 `[]byte{}`（空串）当最大元素，`(X, []byte{})` 在语义上是"非法区间"而非"到顶区间"，所以必须用 `0x00` 表达"一直到最大 key"。`--prefix=true` 生成的就是这种开区间权限。

### rangePermCache: per-user Interval Tree Cache

仅有区间树还不够。`isOpPermitted` 是**每个请求**都走的热路径，要先拿用户对象、遍历角色列表、再查树——源码里留着 TODO 承认它很贵。当前基线使用 `rangePermCache`：**在鉴权配置变更时，为每个用户预先合并好区间树**（读 + 写各一棵），查询时只查缓存、不遍历角色。

```go
// server/auth/range_perm_cache.go
func (as *authStore) isRangeOpPermitted(userName string, key, rangeEnd []byte, permtyp authpb.Permission_Type) bool {
	// assumption: tx is Lock()ed
	as.rangePermCacheMu.RLock()
	defer as.rangePermCacheMu.RUnlock()

	rangePerm, ok := as.rangePermCache[userName]
	if !ok {
		as.lg.Error(
			"user doesn't exist",
			zap.String("user-name", userName),
		)
		return false
	}
	if len(rangeEnd) == 0 {
		return checkKeyPoint(as.lg, rangePerm, key, permtyp)
	}
	return checkKeyInterval(as.lg, rangePerm, key, rangeEnd, permtyp)
}
```

注意锁的粒度：区间查询只拿 `rangePermCacheMu.RLock`，但外层 `isOpPermitted` 仍会打开 backend read transaction 并读取 user、检查 root role。缓存省掉的是“每次请求重新遍历角色并构造 interval tree”，不是整个 boltdb 读取链路。

代价写在源码注释里，非常直白：

```go
// server/auth/range_perm_cache.go
func (as *authStore) refreshRangePermCache(tx UnsafeAuthReader) {
	// Note that every authentication configuration update calls this method and it invalidates the entire
	// rangePermCache and reconstruct it based on information of users and roles stored in the backend.
	// This can be a costly operation.
	as.rangePermCacheMu.Lock()
	defer as.rangePermCacheMu.Unlock()

	as.lg.Debug("Refreshing rangePermCache")

	as.rangePermCache = make(map[string]*unifiedRangePermissions)

	users := tx.UnsafeGetAllUsers()
	for _, user := range users {
		userName := string(user.Name)
		perms := getMergedPerms(tx, userName)
		if perms == nil {
			as.lg.Error(
				"failed to create a merged permission",
				zap.String("user-name", userName),
			)
			continue
		}
		as.rangePermCache[userName] = perms
	}
}
```

**全量失效 + 全量重建**，没有增量更新。因此读多写少的场景收益明显；频繁变更角色权限的管理面操作会触发 O(用户数 × 权限数) 重建，期间写锁阻塞区间权限查询。调用点包括 `AuthEnable`、`UserAdd`、`UserDelete`、`UserChangePassword`、角色授权/撤权、`RoleGrantPermission` 等；但不是所有 auth 变更都调用它，例如 `RoleAdd` 只提交 auth revision，`AuthDisable` 也不重建。

> [!NOTE]
> 排查"权限改了但不生效"或"改了权限后 etcd 卡住"时，第一反应应当是 `rangePermCache` 的重建，而不是怀疑 Raft 同步。开启 debug 日志后能看到 `Refreshing rangePermCache` 这条日志的出现频率。

缓存之外的短路只有一条：**`root` 角色直接放行**，不查任何树。反过来，缓存里查不到用户时打 `user doesn't exist` 并返回 `false`——**fail-closed**，鉴权出问题时 etcd 选择拒绝而不是放行。

### Auth-Related Flags and Revision

| flag | 默认值 | 说明 |
| :--- | :--- | :--- |
| `--auth-token` | `simple` | `simple` 或 `jwt`，JWT 可带逗号分隔选项 |
| `--auth-token-ttl` | `300`（秒） | **仅作用于 simple token** |
| `--bcrypt-cost` | `bcrypt.DefaultCost` | 密码哈希迭代成本 |

鉴权配置带一个独立的 **auth revision**，与 MVCC 数据 revision 不是一回事。JWT 把签发时的 revision 写入签名 claim；simple token 不保存 revision，而是在每次校验时取当前 AuthStore revision。若请求携带的 revision 落后于本节点，`isOpPermitted` 返回 `ErrAuthOldRevision`；因此旧 JWT 是否已失效取决于 auth revision 是否前进以及该节点是否 apply，而不是 JWT provider 的逐用户黑名单。

```go
// server/auth/store.go
	rev := as.Revision()
	if revision < rev {
		as.lg.Warn("request auth revision is less than current node auth revision",
			zap.Uint64("current node auth revision", rev),
			zap.Uint64("request auth revision", revision),
			zap.ByteString("request key", key),
			zap.Error(ErrAuthOldRevision))
		return ErrAuthOldRevision
	}
```

> [!NOTE]
> 这解释了一个常见困惑：**auth revision 前进后，旧 JWT 可能报 `revision of auth store is old` 而不是 `permission denied`**。这是 fail-closed 设计，但“前进”发生在各节点 apply 之后，不是全球同一时刻。客户端应重新 `Authenticate` 拿新 Token。simple token 由于校验时读取当前 revision，不会出现这种“token 自带旧 revision”的拒绝路径；改密码或删除用户仍会显式删除其 simple token。该 revision 也作为不稳定指标 `etcd_debugging_auth_revision` 暴露。

## 3.7 Impact of Feature Gate on Related Behavior

`server/features/etcd_features.go` 中的租约 gate 与鉴权周边的运维行为相关，阅读时必须区分“gate 默认值”和“集群版本触发的自动启用”：

| gate | 阶段 | 默认 | 影响 |
| :--- | :--- | :--- | :--- |
| `LeaseCheckpoint` | alpha | false | leader 定期向其他成员发 checkpoint，防止 leader 切换时 TTL 被重置 |
| `LeaseCheckpointPersist` | alpha | false | 持久化 remaining TTL，避免重启或故障切换后 TTL 被重置 |

`LeaseCheckpointPersist` 的 gate 默认值不代表实际持久化一定关闭：源码注释写着 "Always enabled in v3.6"，集群版本 ≥3.6 时会自动启用；gate 本身在 3.7.4 仍保留且默认 `false`，用于兼容旧集群升级路径：

```go
// server/features/etcd_features.go
var DefaultEtcdServerFeatureGates = map[featuregate.Feature]featuregate.FeatureSpec{
	StopGRPCServiceOnDefrag:      {Default: false, PreRelease: featuregate.Alpha},
	InitialCorruptCheck:          {Default: false, PreRelease: featuregate.Alpha},
	CompactHashCheck:             {Default: false, PreRelease: featuregate.Alpha},
	TxnModeWriteWithSharedBuffer: {Default: true, PreRelease: featuregate.Beta},
	LeaseCheckpoint:              {Default: false, PreRelease: featuregate.Alpha},
	LeaseCheckpointPersist:       {Default: false, PreRelease: featuregate.Alpha},
	SetMemberLocalAddr:           {Default: false, PreRelease: featuregate.Alpha},
	FastLeaseKeepAlive:           {Default: true, PreRelease: featuregate.Beta},
	PriorityRequest:              {Default: false, PreRelease: featuregate.Alpha},
}
```

因此不能只读 gate 的 `Default` 就推断运行行为；还要看集群版本与 lessor 的启用条件。租约细节见 [lease](/docs/CS/Framework/etcd/lease.md)。

## Pitfall List

> [!WARNING]
> 这套体系里有几处最容易配错的点：

1. **`auth enable` 不接受位置参数，但接受 `--user` flag** —— `etcdctl auth enable --user root:root` 合法；不要把 flag 与 positional argument 混为一谈。
2. **开了 auth 不等于 `/metrics` 也被保护** —— `/metrics`、`/health` 走独立 HTTP handler，不受 v3 RBAC 管辖。要保护它们得用 mTLS，或绑到 `--listen-metrics-urls` 指定的内部地址。
3. **JWT 未知选项只 warn，必需 key 缺失会报错** —— 键名必须是 `priv-key`（不是 `private-key`）；拼错未知键可能被忽略，但缺失密钥会返回 `ErrMissingKey`，不会签发无签名 token。
4. **JWT 没有逐用户黑名单** —— `invalidateUser` 是 no-op；旧 JWT 是否可用由签名 revision、当前 auth revision 与 `exp` 共同决定。simple token 则在改密码、删除用户时显式失效。
5. **`--auth-token-ttl` 对 JWT 无效** —— 它只改 simple token 的 TTL，JWT 走 `--auth-token` 里的 `ttl` 选项。
6. **频繁改权限会触发全量缓存重建** —— `rangePermCache` 是全量失效设计，但并非所有 auth 变更都调用它；`RoleAdd` 只推进 auth revision，`user passwd` 则会重建。
7. **token 身份优先于 CN** —— 只有没有 token 且开启 `--client-cert-auth` 时才尝试 CN；gateway 的 `grpcgateway-accept` 会显式禁用 CN 兜底。
8. **区分缺凭证、空密码与 CN-only 用户** —— 缺少身份会得到 `ErrUserEmpty`；普通用户以空密码做 bcrypt 校验会得到 `ErrAuthFailed`；`--no-password` 创建的是不能走密码认证、需配合证书 CN 的用户。
9. **etcd 不做静态加密** —— TLS 只保护传输过程，磁盘上的 key/value 是明文，这是 [boltdb](/docs/CS/Framework/etcd/boltdb.md) 文件被拷走后可直接读取的原因。
10. **etcd 不校验密码强度** —— API 与 `etcdctl` 都不强制长度或复杂度，这是管理员的责任。
11. **旧 JWT 报 `revision of auth store is old` 是正常行为** —— 客户端应重新认证；simple token 不走“token 携带旧 revision”的路径。

## Links

- [client](/docs/CS/Framework/etcd/client.md)
- [gateway](/docs/CS/Framework/etcd/gateway.md)
- [tuning](/docs/CS/Framework/etcd/tuning.md)

## References

1. [etcd Documentation - Authentication](https://etcd.io/docs/v3.7/op-guide/authentication/)
2. [etcd Documentation - Role-based access control](https://etcd.io/docs/v3.7/op-guide/authentication/rbac/)
3. [etcd Documentation - Transport security model](https://etcd.io/docs/v3.7/op-guide/security/)
4. [etcd v3.7.4 源码（server/auth/range_perm_cache.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/auth/range_perm_cache.go)
5. [etcd v3.7.4 源码（server/auth/store.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/auth/store.go)
6. [etcd v3.7.4 源码（server/auth/simple_token.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/auth/simple_token.go)
7. [etcd v3.7.4 源码（server/auth/jwt.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/auth/jwt.go)
8. [etcd v3.7.4 源码（server/auth/options.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/auth/options.go)
