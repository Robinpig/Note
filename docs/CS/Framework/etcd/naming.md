# Naming

## Introduction

[client.md](/docs/CS/Framework/etcd/client.md) 里的 `EtcdManualResolver` 是**手工**模式：端点写在 `clientv3.Config.Endpoints`，手动更新靠 `SetEndpoints`，周期同步则靠 `AutoSyncInterval` 拉 etcd `MemberList`。etcd 另有一套基于 **Watch** 的服务发现原语 `go.etcd.io/etcd/client/v3/naming`：服务端把实例地址写进某个 key 前缀，客户端用 gRPC `resolver.Builder` **Watch 这个前缀**，端点一变就 `cc.UpdateState`，对上层 RPC 完全无感。

> 版本基线：etcd v3.7.4（commit `2e8a5c99e4982c8d4c521be15364ea4c5c68a489`，Go 1.26.0）。以下源码片段均取自该 tag。

这套机制的本质是"把 endpoints 当普通 KV 存，再用 Watch 感知变化"：`Update` 把注册/注销翻译成 `clientv3.OpPut` / `OpDelete`，`NewWatchChannel` 先做一次 serializable prefix snapshot，再从 `snapshot.Revision + 1` 开始 watch，避免"先 Get、后 Watch"之间漏掉变更。全文统一使用规范化 prefix **`services/foo`**（不带前导 `/`），endpoint key 为 **`services/foo/<instance>`**。反直觉点：

- **scheme 固定是 `"etcd"`，不能改**，也没有 `dns:///` 那样的多地址 fallback。
- **target path 会被 `TrimPrefix(..., "/")`**。`"etcd:///services/foo"` 的 path 是 `/services/foo`，规范化后为 `services/foo`；`"etcd://services/foo"` 的 host 是 `services`、path 是 `/foo`，规范化后却是 `foo`，两者并不等价。
- **resolver 只复制 `Endpoint.Addr`，忽略 `Metadata`**；多实例也不会自动均衡，默认 `pick_first` 之外通常要显式选择 `round_robin` 等策略。
- **etcd 整体挂掉时 resolver 不主动清空地址**——watch channel 关闭后 `watch()` 直接返回，gRPC 可保留最后一次 `UpdateState`；这不等于已失效的连接永远可用。

## Two-Phase API

naming 拆成两个子包，职责分离：

- **`naming/endpoints`**：服务注册方（provider）用的 `Manager`，往 etcd 写/删/列 endpoint。
- **`naming/resolver`**：服务消费方（client）用的 `Builder`，把 endpoint 变化喂给 gRPC。

一个 prefix（如 `services/foo`）对应一个"服务"，其下所有 key 是该服务的可用实例。`NewManager` 不会自行补斜杠或做 URL 规范化，注册方与消费方必须使用同一形式。

### endpoints.Manager

`Manager` 提供 `Update`、`AddEndpoint`、`DeleteEndpoint`、`List` 和 `NewWatchChannel`。`Endpoint` 包含地址与元数据；`NewManager` 只检查 client 非 nil、target 非空，原样保存 target：

```go
// client/v3/naming/endpoints/endpoints.go
type Endpoint struct {
	// Addr is the server address on which a connection will be established.
	// Since etcd 3.1
	Addr string

	// Metadata is the information associated with Addr.
	// Since etcd 3.1
	Metadata any
}
```

```go
// client/v3/naming/endpoints/endpoints_impl.go
func NewManager(client *clientv3.Client, target string) (Manager, error) {
	if client == nil {
		return nil, errors.New("invalid etcd client")
	}

	if target == "" {
		return nil, errors.New("invalid target")
	}

	em := &endpointManager{
		client: client,
		target: target,
	}
	return em, nil
}
```

底层 `Update` 先要求每个 key 都以 `m.target + "/"` 开头，再把 Add / Delete 翻译成 etcd 事务操作；`Addr` 与 `Metadata` 都会 JSON 序列化进 value。`opts` 原样透传，因此可带 `clientv3.WithLease(leaseID)`：

```go
// client/v3/naming/endpoints/endpoints_impl.go
func (m *endpointManager) Update(ctx context.Context, updates []*UpdateWithOpts) (err error) {
	ops := make([]clientv3.Op, 0, len(updates))
	for _, update := range updates {
		if !strings.HasPrefix(update.Key, m.target+"/") {
			return status.Errorf(codes.InvalidArgument, "endpoints: endpoint key should be prefixed with '%s/' got: '%s'", m.target, update.Key)
		}

		switch update.Op {
		case Add:
			internalUpdate := &internal.Update{
				Op:       internal.Add,
				Addr:     update.Endpoint.Addr,
				Metadata: update.Endpoint.Metadata,
			}

			var v []byte
			if v, err = json.Marshal(internalUpdate); err != nil {
				return status.Error(codes.InvalidArgument, err.Error())
			}
			ops = append(ops, clientv3.OpPut(update.Key, string(v), update.Opts...))
		case Delete:
			ops = append(ops, clientv3.OpDelete(update.Key, update.Opts...))
		default:
			return status.Error(codes.InvalidArgument, "endpoints: bad update op")
		}
	}
	_, err = m.client.KV.Txn(ctx).Then(ops...).Commit()
	return err
}
```

消费侧不能简单地"Get 一次再 Watch 当前 revision"。`NewWatchChannel` 先以 `WithPrefix()` + `WithSerializable()` 读取 `services/foo/` 的快照，把快照放入 buffered channel，然后**从快照 header 的 revision 加一开始 watch**。这样快照与增量之间没有缝隙；value 解析失败的条目会被跳过：

```go
// client/v3/naming/endpoints/endpoints_impl.go
func (m *endpointManager) NewWatchChannel(ctx context.Context) (WatchChannel, error) {
	key := m.target + "/"
	resp, err := m.client.Get(ctx, key, clientv3.WithPrefix(), clientv3.WithSerializable())
	if err != nil {
		return nil, err
	}

	lg := m.client.GetLogger()
	initUpdates := make([]*Update, 0, len(resp.Kvs))
	for _, kv := range resp.Kvs {
		var iup internal.Update
		if err := json.Unmarshal(kv.Value, &iup); err != nil {
			lg.Warn("unmarshal endpoint update failed", zap.String("key", string(kv.Key)), zap.Error(err))
			continue
		}
		up := &Update{
			Op:       Add,
			Key:      string(kv.Key),
			Endpoint: Endpoint{Addr: iup.Addr, Metadata: iup.Metadata},
		}
		initUpdates = append(initUpdates, up)
	}

	upch := make(chan []*Update, 1)
	if len(initUpdates) > 0 {
		upch <- initUpdates
	}
	go m.watch(ctx, resp.Header.Revision+1, upch)
	return upch, nil
}
```

> [!TIP]
> 把 endpoint 挂到 lease 上是优雅下线的标准做法：实例进程挂了 lease 不续期，endpoint 自动从 etcd 消失，消费方 Watch 到 Delete 后摘掉实例。但 **`WithLease` 只负责把 key 绑定到 lease，不做保活**；应用必须自己调用 `KeepAlive`，或使用会后台保活的 `concurrency.Session`。

### resolver.Builder

`resolver.NewBuilder` 的签名是 **`(gresolver.Builder, error)`**，不是单返回值。`Scheme` 固定返回 `"etcd"`：

```go
// client/v3/naming/resolver/resolver.go
func (b builder) Scheme() string {
	return "etcd"
}

// NewBuilder creates a resolver builder.
func NewBuilder(client *clientv3.Client) (gresolver.Builder, error) {
	return builder{c: client}, nil
}
```

`Build` 从 `target.URL.Path` 取 prefix；path 为空时取 `target.URL.Opaque`，然后只剥掉一个前导 `/`。随后创建使用该 target 的 `Manager`、取得 snapshot + watch channel，并启动 `watch()` goroutine：

```go
// client/v3/naming/resolver/resolver.go
func (b builder) Build(target gresolver.Target, cc gresolver.ClientConn, opts gresolver.BuildOptions) (gresolver.Resolver, error) {
	endpoint := target.URL.Path
	if endpoint == "" {
		endpoint = target.URL.Opaque
	}
	endpoint = strings.TrimPrefix(endpoint, "/")
	r := &resolver{
		c:      b.c,
		target: endpoint,
		cc:     cc,
	}
	r.ctx, r.cancel = context.WithCancel(context.Background())

	em, err := endpoints.NewManager(r.c, r.target)
	if err != nil {
		return nil, status.Errorf(codes.InvalidArgument, "resolver: failed to new endpoint manager: %s", err)
	}
	r.wch, err = em.NewWatchChannel(r.ctx)
	if err != nil {
		return nil, status.Errorf(codes.Internal, "resolver: failed to new watch channer: %s", err)
	}

	r.wg.Add(1)
	go r.watch()
	return r, nil
}
```

target 解析结果因此是：

| gRPC target | `URL.Path` | 最终 manager target |
| :--- | :--- | :--- |
| `etcd:///services/foo` | `/services/foo` | `services/foo` |
| `etcd://services/foo` | `/foo` | `foo` |

`watch()` 把 `Add` / `Delete` 累积进以 etcd key 为键的 `allUps`，每批更新后统一转换并调用 `UpdateState`：

```go
// client/v3/naming/resolver/resolver.go
func (r *resolver) watch() {
	defer r.wg.Done()

	allUps := make(map[string]*endpoints.Update)
	for {
		select {
		case <-r.ctx.Done():
			return
		case ups, ok := <-r.wch:
			if !ok {
				return
			}

			for _, up := range ups {
				switch up.Op {
				case endpoints.Add:
					allUps[up.Key] = up
				case endpoints.Delete:
					delete(allUps, up.Key)
				}
			}

			eps := convertToGRPCEndpoint(allUps)
			r.cc.UpdateState(gresolver.State{Endpoints: eps})
		}
	}
}
```

转换函数暴露了两个容易忽略的限制：

```go
// client/v3/naming/resolver/resolver.go
func convertToGRPCEndpoint(ups map[string]*endpoints.Update) []gresolver.Endpoint {
	var eps []gresolver.Endpoint
	for _, up := range ups {
		ep := gresolver.Endpoint{
			Addresses: []gresolver.Address{
				{
					Addr: up.Endpoint.Addr,
				},
			},
		}
		eps = append(eps, ep)
	}
	return eps
}
```

- **只复制 `Endpoint.Addr`**。注册时写入的 `Metadata` 不会进入 gRPC endpoint / address，不能靠它做权重、标签或自定义路由。
- 每个 etcd key 变成一个 gRPC endpoint，其中只有一个 address；map 遍历顺序不保证稳定。
- resolver 只提供地址集合，**不负责把 RPC 分散到这些地址**。gRPC 默认 `pick_first` 会选择一个地址；要在多个 READY 实例间轮询，应配置 `round_robin` 或其他合适 balancer。

> [!WARNING]
> 这套 watch 式发现依赖 etcd 本身健康。etcd 不可用导致 watch channel 关闭时，`watch()` 直接返回，不会主动发布空状态；gRPC 可保留最后一次 `UpdateState`，仍健康的已建连接也可能继续工作，但拿不到新端点，失效连接也不会因此自动恢复。`clientv3.Config.AutoSyncInterval` 同步的是 **etcd member endpoints**，不是 naming 的 `services/foo/...`，不能作为业务实例发现的 fallback。

## Complete Example

下面把注册生命周期与消费端建连接放在同一组规范化 prefix 下。provider 用 `concurrency.Session` 同时完成 grant 与后台 keepalive，并一直持有 session 到服务退出：

```go
import (
	"context"
	"errors"

	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"

	clientv3 "go.etcd.io/etcd/client/v3"
	"go.etcd.io/etcd/client/v3/concurrency"
	"go.etcd.io/etcd/client/v3/naming/endpoints"
	"go.etcd.io/etcd/client/v3/naming/resolver"
)

const servicePrefix = "services/foo"

func runProvider(ctx context.Context, cli *clientv3.Client) error {
	session, err := concurrency.NewSession(cli, concurrency.WithTTL(10))
	if err != nil {
		return err
	}

	em, err := endpoints.NewManager(cli, servicePrefix)
	if err != nil {
		_ = session.Close()
		return err
	}

	err = em.AddEndpoint(
		ctx,
		servicePrefix+"/10.0.0.1:8080",
		endpoints.Endpoint{
			Addr:     "10.0.0.1:8080",
			Metadata: map[string]string{"zone": "a"},
		},
		clientv3.WithLease(session.Lease()),
	)
	if err != nil {
		_ = session.Close()
		return err
	}

	select {
	case <-ctx.Done():
		return session.Close()
	case <-session.Done():
		return errors.New("naming session lost")
	}
}

func newConsumerConn(cli *clientv3.Client) (*grpc.ClientConn, error) {
	builder, err := resolver.NewBuilder(cli)
	if err != nil {
		return nil, err
	}

	return grpc.NewClient(
		"etcd:///"+servicePrefix,
		grpc.WithResolvers(builder),
		grpc.WithTransportCredentials(insecure.NewCredentials()),
		grpc.WithDefaultServiceConfig(`{"loadBalancingPolicy":"round_robin"}`),
	)
}
```

`concurrency.NewSession` 内部调用 `Grant`（未复用现有 lease 时）和 `client.KeepAlive`，并后台消费 keepalive 响应；`Close` 会停止刷新并 revoke lease，所以正常退出会删除 endpoint，异常退出则等 lease 过期。若应用自己管理 lease，也可以在别处维持 `KeepAlive`，但仅传 `clientv3.WithLease(resp.ID)` 不会自动续期。

consumer 必须处理 `NewBuilder` 的第二个返回值，再用 `grpc.NewClient` 注册 builder。示例中的 `Metadata` 能随 endpoint 存入 etcd，也会被 `NewWatchChannel` 解析出来，但当前 naming resolver 转换时会丢弃它；`round_robin` 才让多个 READY 地址参与轮询。

## Relationship with Surrounding Mechanisms

- **vs `EtcdManualResolver`**：manual 面向 etcd 自身 member endpoint，地址在 `Config.Endpoints` 配置，`AutoSyncInterval` 通过 `MemberList` 同步成员地址；naming/resolver 面向业务服务实例，基于自选 prefix 的 snapshot + Watch。二者可以服务不同层次，不能把 member auto-sync 当成 naming endpoint fallback。
- **vs [gateway](/docs/CS/Framework/etcd/gateway.md)**：grpc-proxy 的 `--resolver-prefix` / `--resolver-ttl` 复用同源机制，但 provider 注册的是 proxy endpoint，consumer 发现的也是 proxy endpoint；这些投影不是 etcd Raft 成员。
- **vs [cluster](/docs/CS/Framework/etcd/cluster.md) 的 endpoints**：cluster 运维讲的是 Raft 层成员增删；naming 是**业务层**服务发现，存的是业务实例地址，二者不是一回事，但都利用 etcd 的 KV 与 Watch 能力。

## Pitfall List

> [!WARNING]
> 这套 API 看着简单，几个位置最容易写错。

1. **统一使用 `services/foo`，不要写 `/services/foo`。** `NewManager` 原样保存 target；`Update` 要求 key 以 `target + "/"` 开头。
2. **消费端 target 推荐 `etcd:///services/foo`。** 三斜杠形式才让 `/services/foo` 落在 URL path；`etcd://services/foo` 会把 `services` 解析成 host，最终只 watch `foo/`。
3. **`resolver.NewBuilder` 返回两个值。** 必须写成 `builder, err := resolver.NewBuilder(cli)` 并处理 error。
4. **`grpc.WithResolvers(builder)` 不能忘，建连接用 `grpc.NewClient`。** builder 只实现 scheme 解析，不注册进 gRPC 就不会生效。
5. **scheme 固定 `"etcd"`** —— 没有内置 fallback scheme。
6. **`Metadata` 不会进入 gRPC resolver state。** 当前 conversion 只复制 `Endpoint.Addr`，不要依赖 metadata 做路由或负载均衡。
7. **多地址不等于多活负载均衡。** 默认 `pick_first` 只选一个；跨实例分发请求需 `round_robin` 或其他合适 balancer。
8. **注册方必须自己维持 lease。** `WithLease` 只绑定 key；不调用 `KeepAlive` 就会过期。`concurrency.NewSession` 默认 TTL 为 60 秒，可用 `WithTTL` 调整并保持 session 生命周期。
9. **不要手写“Get 后从当前 revision Watch”。** 使用 `NewWatchChannel` 的 `snapshot.Revision + 1` 交接，否则两次请求之间可能丢注册或注销事件。
10. **etcd 不可用时 resolver 不主动清空最后状态。** 仍健康的连接可能继续，但无法发现新实例；`AutoSyncInterval` 只同步 etcd member endpoints，不解决这个问题。
11. **别用旧包名 `EndPoint` / `endpoints_manager`** —— 现行路径是 `client/v3/naming/endpoints` 与 `client/v3/naming/resolver`。

## Links

- [concurrency](/docs/CS/Framework/etcd/concurrency.md)
- [etcd](/docs/CS/Framework/etcd/etcd.md)
- [watch](/docs/CS/Framework/etcd/watch.md)

## References

1. [etcd Documentation - gRPC naming](https://etcd.io/docs/v3.7/dev-guide/grpc_naming/)
2. [etcd v3.7.4 - naming resolver](https://github.com/etcd-io/etcd/blob/v3.7.4/client/v3/naming/resolver/resolver.go)
3. [etcd v3.7.4 - endpoint manager](https://github.com/etcd-io/etcd/blob/v3.7.4/client/v3/naming/endpoints/endpoints_impl.go)
4. [etcd v3.7.4 - endpoint types](https://github.com/etcd-io/etcd/blob/v3.7.4/client/v3/naming/endpoints/endpoints.go)
5. [etcd v3.7.4 - concurrency session](https://github.com/etcd-io/etcd/blob/v3.7.4/client/v3/concurrency/session.go)
6. [etcd v3.7.4 - naming resolver integration test](https://github.com/etcd-io/etcd/blob/v3.7.4/tests/integration/clientv3/naming/resolver_test.go)
