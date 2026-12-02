# Features

## Introduction

本篇讲 [etcd](/docs/CS/Framework/etcd/etcd.md) 的两个高层特性：基于 etcd 实现**服务发现**的原理与 APISIX 实战，以及 v3 迷你事务（Txn）的 API、ACID 实现与隔离级别。服务发现的 gRPC resolver 实现细节见 [naming](/docs/CS/Framework/etcd/naming.md)；分布式锁 / 选举 / STM 见 [concurrency](/docs/CS/Framework/etcd/concurrency.md)。

> 版本基线：etcd 3.7.4（commit 2e8a5c99，Go 1.26）。以下片段均取自该 tag。

从源码核实的点：

- Txn 的客户端接口是 `If(cs...Cmp).Then(ops...Op).Else(ops...Op).Commit()`，`If` / `Then` / `Else` 内部用 `sync.Mutex` 防重复调用（如调两次 `If` 会 panic）。
- 原生 `Txn` 是单次 RPC 内的原子比较与写入，不提供交互式事务；跨多次读写的隔离由 [STM](/docs/CS/Framework/etcd/concurrency.md) 基于 [MVCC](/docs/CS/Framework/etcd/MVCC.md) revision 和乐观冲突重试实现。
- 服务发现最容易犯的错是不处理 Watch 返回的 `ErrCompacted`（revision 已被 [compact](/docs/CS/Framework/etcd/compact.md)），APISIX 从 v2 切到 v3 早期也踩过。

## Service Discovery

基于 etcd 的服务发现通用架构分四层：client 层、proxy 层（可选）、业务 server、etcd 存储层。引入 proxy 是为了让 client 更轻、逻辑更简单，无需直接访问存储层，同时可通过 proxy 支持各种协议。

- client 通过负载均衡访问 proxy；proxy 启动时用 `Range` RPC 读初始服务配置，随后用 Watch 持续监听后端扩缩容，实时改路由。
- proxy 收到请求后，按路由配置 + 负载均衡算法（如 Round-robin）转发到业务 server。
- 业务 server 启动用 `Txn`/`Put` 把地址、协议注册到 etcd；缩容/故障时 key 要能自动删除，因此 key 关联 Lease、设合理 TTL，定时 keepalive 续租。

Apache APISIX 就是这个架构里的 proxy，由控制面（Admin API 下发服务/路由/安全配置，默认存储是 etcd）和数据面（转发 + 限速、鉴权、安全、日志）组成。它在 etcd 下约定不同 key 前缀：

| 前缀 | 内容 |
| :--- | :--- |
| `/apisix/routes` | 路由配置（匹配规则、上游、插件） |
| `/apisix/services` | 服务配置（负载均衡算法、后端节点、协议） |
| `/apisix/ssl` | SSL 证书与密钥 |
| `/apisix/upstreams` | 上游节点定义 |
| `/apisix/consumers` | 消费者与认证信息 |

路由和服务配置的 value 是 JSON 对象，服务对象含 id、负载均衡算法、后端节点、协议等信息。APISIX 启动先 `Range` 拿全量配置/路由，随后用 Watch 拿增量变化。

> [!WARNING]
> 使用 Watch 最容易犯错的是**不处理返回的错误信息**，比如 `ErrCompacted`。一旦客户端持有 revision 超过压缩周期，Watch 会被服务端以 `mvcc: required revision has been compacted` 拒绝——必须捕获该错误、重新 LIST 拿最新 revision 再重建 Watch（见 [troubleshooting](/docs/CS/Framework/etcd/troubleshooting.md)）。

服务注册的 gRPC resolver 实现（如何把 watch 事件转换为 `resolver.UpdateState`）见 [naming](/docs/CS/Framework/etcd/naming.md)。

## Transaction

etcd v3 为解决多 key 原子操作提供迷你事务 API。客户端把比较和操作一次性提交给服务端；接口定义在 `client/v3/txn.go`：

```go
// Txn is the interface that wraps mini-transactions.
//
//	Txn(context.TODO()).If(
//	 Compare(Value(k1), ">", v1),
//	 Compare(Version(k1), "=", 2)
//	).Then(
//	 OpPut(k2,v2), OpPut(k3,v3)
//	).Else(
//	 OpPut(k4,v4), OpPut(k5,v5)
//	).Commit()
type Txn interface {
	// If takes a list of comparison. If all comparisons passed in succeed,
	// the operations passed into Then() will be executed. Or the operations
	// passed into Else() will be executed.
	If(cs ...Cmp) Txn
	// Then takes a list of operations. The Ops list will be executed, if the
	// comparisons passed in If() succeed.
	Then(ops ...Op) Txn
	// Else takes a list of operations. The Ops list will be executed, if the
	// comparisons passed in If() fail.
	Else(ops ...Op) Txn
	// Commit tries to commit the transaction.
	Commit() (*TxnResponse, error)
}
```

`If` 的实现用 `sync.Mutex` 保证调用顺序，重复或乱序调用直接 panic（`cannot call If twice!` / `cannot call If after Then!`）：

```go
func (txn *txn) If(cs ...Cmp) Txn {
	txn.mu.Lock()
	defer txn.mu.Unlock()

	if txn.cif {
		panic("cannot call If twice!")
	}
	if txn.cthen {
		panic("cannot call If after Then!")
	}
	if txn.celse {
		panic("cannot call If after Else!")
	}

	txn.cif = true
	for i := range cs {
		cmp := cs[i].Clone()
		txn.cmps = append(txn.cmps, cmp.GetCompare())
	}
	return txn
}
```

### Comparison Items

`If` 支持四类检查项，都由 `client/v3/compare.go` 的构造函数生成 `Cmp`：

| 检查项 | 构造 | 用途 |
| :--- | :--- | :--- |
| `mod_revision` | `ModRevision(key)` | key 最近一次修改版本；`mod("Alice")="v1"` 保障转账时余额未被挪用 |
| `create_revision` | `CreateRevision(key)` | 创建版本；`create("lock")="0"` 判断 key 不存在（分布式锁创建） |
| `version` | `Version(key)` | 修改次数；`version("key")<"3"` 按修改次数控制 |
| `value` | `Value(key)` | key 的 value；`value("Alice")="200"` 按内容判断 |

配合等于/大于/小于/不等于等运算符，实现灵活的条件判断。服务端在 apply 阶段对同一读视图执行全部比较，再选择 `Success` 或 `Failure` 分支：

```go
func applyCompares(rv mvcc.ReadView, cmps []*pb.Compare) bool {
	for _, c := range cmps {
		if !applyCompare(rv, c) {
			return false
		}
	}
	return true
}
```

写事务在 Raft apply 循环中串行执行，因此比较与随后写入之间不会插入另一个已提交写事务。若业务需要“先读、再计算、再写”跨多个 RPC 保持隔离，应使用 STM，而不是假设原生 `Txn` 会持有客户端读快照。

### ACID

- **原子性**：一个事务要么全成功要么全失败，基于 WAL 日志、consistent index、bbolt 事务能力支持。
- **一致性**：比较条件与写入在同一 apply 中生效；余额恒等式等业务约束仍需应用设计。
- **持久性**：事务提交后按 WAL 与 backend 的 fsync 策略落盘。
- **隔离性**：单个 `Txn` 的写在 apply 中串行执行，读只暴露已提交 revision；跨 RPC 的读改写隔离由 STM 的冲突检查提供。

### STM Isolation Levels

原生 `Txn` 不暴露 SQL 式隔离等级。`client/v3/concurrency/stm.go` 用普通 `Get` 收集 read-set、用 `Put` / `Del` 收集 write-set，并在提交时生成 `If(...).Then(...)`：

| STM 选项 | 读行为 | 提交冲突检查 |
| :--- | :--- | :--- |
| `SerializableSnapshot`（默认） | 后续读固定到首个读 revision | read-set 各 key 的 `ModRevision`，以及 write-set 在首个读 revision 之后是否变化 |
| `Serializable` | 后续读固定到首个读 revision | 只检查 read-set |
| `RepeatableReads` | 缓存已读 key；不同 key 可在不同读取中看到不同已提交 revision | 检查 read-set |
| `ReadCommitted` | 使用 serializable `Get`，不固定整个事务快照 | 不生成冲突比较 |

冲突时 `runSTM` 清空 read-set / write-set 并重新执行 `apply`，没有固定重试上限，只能由 abort context 终止。完整链路见 [concurrency](/docs/CS/Framework/etcd/concurrency.md)。

## Links

- [compare](/docs/CS/Framework/etcd/compare.md)
- [watch](/docs/CS/Framework/etcd/watch.md)

## References

1. [etcd v3.7.4 源码（client/v3/txn.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/client/v3/txn.go)
2. [etcd v3.7.4 源码（client/v3/compare.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/client/v3/compare.go)
3. [etcd v3.7.4 源码（server/etcdserver/txn/txn.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/txn/txn.go)
4. [Apache APISIX - Service Discovery](https://apisix.apache.org/docs/apisix/discovery/)
