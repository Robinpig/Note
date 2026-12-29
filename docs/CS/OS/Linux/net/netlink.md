## Introduction

Netlink 是 Linux 内核与用户态之间的一条**基于 socket 的消息总线**。用户态工具（`ip`、`ss`、`udev`、NetworkManager）通过 `AF_NETLINK` socket 发请求或订阅通知；内核为每个协议号注册一个内核 socket，消息进入它的 `netlink_rcv` 回调后，由 `rtnetlink`、`generic netlink`、`sock_diag` 等子系统分发到具体处理函数。

它容易和“普通 socket”混在一起，但核心差别是：

- **没有 TCP 流概念**，收发单位是带 `nlmsghdr` 的消息，一次 `sendmsg` 可以装多条消息；
- **地址是 `portid + group`**，不是 IP/端口；`portid` 默认由进程 PID 自动绑定；
- **内核 socket 与用户 socket 共用同一套队列与内存记账**，但内核侧收到后直接调回调，不排进普通进程的接收队列；
- **批量查询用 dump 回调分片**，不是一次性把所有对象塞进一个 skb。

版本基线：**Linux v7.2.7**。本页以 `NETLINK_ROUTE` 与 `generic netlink` 为主线，覆盖消息格式、收发队列、dump 续传、多播背压与权限模型。

![Netlink 收发、dump 与分发流程](../img/linux-net-netlink-flow.svg)

图 1. Netlink 的三条路径：请求/ACK、dump 分片导出、内核主动多播；最终都落到目标 socket 的 `sk_receive_queue` 或内核注册的 `netlink_rcv` 回调。

## Socket and Protocol Families

`AF_NETLINK` 的协议号不是 IP 协议号，而是“总线编号”：

| 协议号 | 用途 | 典型消费者 |
| --- | --- | --- |
| `NETLINK_ROUTE`（0） | 路由、地址、链路、邻居、qdisc、bridge | `ip`、`ss`、NetworkManager、systemd-networkd |
| `NETLINK_SOCK_DIAG`（4） | 查询内核 socket 表 | `ss`、`ss -tunlp` |
| `NETLINK_NETFILTER`（12） | nftables/conntrack 配置与事件 | `nft`、`conntrack` |
| `NETLINK_KOBJECT_UEVENT`（15） | 内核设备事件多播 | `udev` |
| `NETLINK_GENERIC`（16） | 通用 netlink：按 family 名/ID 注册子系统 | `ethtool`、`devlink`、`nl80211`、`teamd` |

创建路径 `netlink_create()` 只接受 `SOCK_RAW` 或 `SOCK_DGRAM`，检查 `protocol` 是否已注册（未注册时尝试 `request_module("net-pf-16-proto-%d")`），然后分配 `struct netlink_sock` 并挂上该协议表的 `bind/unbind/release` 回调。用户态 socket 默认未绑定；第一次发送或显式 `bind()` 时通过 `netlink_autobind()` 取一个 `portid`（通常等于进程 PID，冲突时选空闲值）。

`socket()` 的第一个参数是 `AF_NETLINK`，第二个参数可用 `SOCK_RAW` 或 `SOCK_DGRAM`，第三个参数就是上表的协议号，例如 `socket(AF_NETLINK, SOCK_RAW, NETLINK_ROUTE)`。两种类型都进入同一套收发实现，用户态工具通常用 `SOCK_RAW` 显式控制 `sockaddr_nl` 与多播组。

内核协议表 `nl_table[protocol]` 保存：

```c
// net/netlink/af_netlink.h（Linux v7.2.7，节选）
struct netlink_table {
	struct rhashtable	hash;
	struct hlist_head	mc_list;
	struct listeners __rcu	*listeners;
	unsigned int		flags;
	unsigned int		groups;
	struct mutex		*cb_mutex;
	struct module		*module;
	int			(*bind)(struct net *net, int group);
	void			(*unbind)(struct net *net, int group);
	void			(*release)(struct sock *sk, unsigned long *groups);
	int			registered;
};
```

- `hash`：按 `portid` 找 socket（每个 netns 独立命名空间下的 netlink socket 仍通过 `sock_net` 隔离）。
- `listeners`：协议支持的多播组位图；`groups` 是组数量。
- `bind/unbind/release`：协议自定义的组成员校验与释放钩子（例如 `NETLINK_ROUTE` 某些组要求 `CAP_NET_ADMIN`）。
- `cb_mutex`：dump 回调串行化锁；同一 socket 同时只能有一个 dump 在进行（`cb_running` / `-EBUSY`）。

内核侧通过 `__netlink_kernel_create()` 创建内核 socket，并把 `netlink_kernel_cfg.input` 设为接收回调。对 `NETLINK_ROUTE`，这个回调就是 `rtnetlink_rcv()`；对 `NETLINK_GENERIC`，就是 `genl_rcv()`。内核 socket 的 `portid` 固定为 0（`NETLINK_CB(skb).portid = 0`），用户态发给内核时写 `nl_pid = 0`。

## Message Format and Attributes

Netlink 消息是“固定 16 字节头 + 可变 payload”，整体按 4 字节对齐：

```c
// include/uapi/linux/netlink.h（Linux v7.2.7）
struct nlmsghdr {
	__u32		nlmsg_len;
	__u16		nlmsg_type;
	__u16		nlmsg_flags;
	__u32		nlmsg_seq;
	__u32		nlmsg_pid;
};

struct nlattr {
	__u16           nla_len;
	__u16           nla_type;
};
```

- **`nlmsg_len`** 包含头本身，不含尾部 padding；下一条消息从 `NLMSG_ALIGN(nlmsg_len)` 开始。
- **`nlmsg_type`** 对 `rtnetlink` 是 `RTM_*`（如 `RTM_NEWLINK`、`RTM_GETROUTE`）；对 generic netlink 是 family ID；`< NLMSG_MIN_TYPE`（0x10）保留给控制消息（`NLMSG_ERROR`、`NLMSG_DONE`、`NLMSG_NOOP`、`NLMSG_OVERRUN`）。
- **`nlmsg_flags`**：`NLM_F_REQUEST` 表示这是请求；`NLM_F_ACK` 要求返回确认；`NLM_F_DUMP = NLM_F_ROOT | NLM_F_MATCH` 表示批量导出；`NLM_F_ECHO` 要求把结果也回显给发送者。创建/删除类还有 `NLM_F_CREATE`、`NLM_F_EXCL`、`NLM_F_REPLACE`、`NLM_F_APPEND`。
- **`nlmsg_seq`** 由用户态生成，内核在 ACK/错误消息中原样返回，用来把响应配对到请求；**不保证严格递增**，只是回显。
- **`nlmsg_pid`** 是发送者的 portid；内核发给用户时填目标/来源 portid。
- **属性 TLV**：payload 内部用 `nlattr` 串联，`nla_len` 包含 4 字节头，`nla_type` 低 14 位是类型，高两位是 `NLA_F_NESTED`（内部再嵌属性）和 `NLA_F_NET_BYTEORDER`（网络字节序）。嵌套属性必须以 `nla_nest_start()` / `nla_nest_end()` 成对构造。

```text
nlmsghdr(16B) | payload (rtgenmsg / genlmsghdr / ifinfomsg ...)
              | nlattr(4B) + value + pad ... | nlattr ...
```

内核解析属性有两种风格：

- **宽松解析**：`nlmsg_parse()` / `nla_parse()` 只检查长度与对齐，未知属性忽略；老接口多用这种。
- **严格校验**：`nlmsg_parse_deprecated()` 配合 `nla_policy`（类型、长度、范围、嵌套）逐项验证；generic netlink 的 `genl_ops.policy` 与 `validate` 会在调用 `doit` 前做策略检查。字段 `NL_VALIDATE_STRICT` / `NLA_POLICY_*` 决定了越界、缺失、重复属性如何处理。用户可用 `setsockopt(NETLINK_GET_STRICT_CHK)` 让内核按严格模式检查 GET 请求（`netlink_strict_get_check()`）。

错误反馈尽量用 **extack**：处理函数设置 `netlink_ext_ack`（`NL_SET_ERR_MSG`、`NL_SET_BAD_ATTR`、`NL_SET_ERR_ATTR_MISS`），内核在 `NLMSG_ERROR` 后追加 `NLMSGERR_ATTR_MSG`、`NLMSGERR_ATTR_OFFS`、`NLMSGERR_ATTR_POLICY` 等 TLV。用户态设置 `NETLINK_EXT_ACK` 才会收到这些扩展信息；`NETLINK_CAP_ACK` 则让错误消息不再附带原请求（避免大请求把错误回复撑大）。

`NLMSG_ERROR` 的 payload 是 `struct nlmsgerr`：`error` 为 0 表示 ACK 成功，负值为 `-errno`；后面可选地跟原请求头与 payload（除非设置了 `NETLINK_CAP_ACK`）。因此用户态解析时不能假设错误消息只有 4 字节。

## Send Path and Socket Queues

用户态发送从 `netlink_sendmsg()` 开始：

```c
// net/netlink/af_netlink.c（Linux v7.2.7，netlink_sendmsg 节选）
	/* Paired with WRITE_ONCE() in netlink_connect() */
	if (msg->msg_namelen) {
		err = -EINVAL;
		if (msg->msg_namelen < sizeof(struct sockaddr_nl))
			goto out;
		if (addr->nl_family != AF_NETLINK)
			goto out;
		dst_portid = addr->nl_pid;
		dst_group = ffs(addr->nl_groups);
		err =  -EPERM;
		if ((dst_group || dst_portid) &&
		    !netlink_allowed(sock, NL_CFG_F_NONROOT_SEND))
			goto out;
		netlink_skb_flags |= NETLINK_SKB_DST;
	} else {
		dst_portid = READ_ONCE(nlk->dst_portid);
		dst_group = READ_ONCE(nlk->dst_group);
	}

	if (!READ_ONCE(nlk->bound)) {
		err = netlink_autobind(sock);
		if (err)
			goto out;
	}

	err = -EMSGSIZE;
	if (len > sk->sk_sndbuf - 32)
		goto out;
	err = -ENOBUFS;
	skb = netlink_alloc_large_skb(len, dst_group);
	if (skb == NULL)
		goto out;

	NETLINK_CB(skb).portid	= nlk->portid;
	NETLINK_CB(skb).dst_group = dst_group;
	NETLINK_CB(skb).creds	= scm.creds;
	NETLINK_CB(skb).flags	= netlink_skb_flags;

	err = -EFAULT;
	if (memcpy_from_msg(skb_put(skb, len), msg, len)) {
		kfree_skb(skb);
		goto out;
	}

	err = security_netlink_send(sk, skb);
	if (err) {
		kfree_skb(skb);
		goto out;
	}

	if (dst_group) {
		refcount_inc(&skb->users);
		netlink_broadcast(sk, skb, dst_portid, dst_group, GFP_KERNEL);
	}
	err = netlink_unicast(sk, skb, dst_portid, msg->msg_flags & MSG_DONTWAIT);
```

几个关键点：

- **长度上限**：`len > sk_sndbuf - 32` 直接 `-EMSGSIZE`；单条消息大小受发送缓冲区限制，不是无限大。
- **端口与组**：`msg_name` 里的 `nl_pid` 是目标 portid，`nl_groups` 是组掩码位图（`ffs()` 转成组的 1-based 编号）；发给非 0 portid 或组需要 `NL_CFG_F_NONROOT_SEND`（通常需 `CAP_NET_ADMIN` 或协议配置允许）。
- **自动绑定**：未绑定先 `netlink_autobind()`，因此第一次发送会自动获得 portid；如果多线程并发首次发送，注意它内部的锁。
- **内核凭据**：`NETLINK_CB(skb).creds = scm.creds` 把发送进程的 uid/gid/pid 带给内核，`netlink_net_capable(skb, CAP_NET_ADMIN)` 就是基于这份凭据与当前 netns 判断权限，而不是用“当前进程”的 `capable()`。
- **组播 + 单播**：`dst_group` 非零时先 `refcount_inc(&skb->users)` 复制一份引用给 broadcast，然后剩余引用继续走 unicast；这样同一份数据可以既多播又单播，而不必两次拷贝 payload。
- **内存分配**：`netlink_alloc_large_skb(len, dst_group)` 对大于页的消息可能使用 `vmalloc`，小消息走普通 `alloc_skb`；`dst_group` 影响是否预留多播所需 headroom/metadata。

### Unicast: Kernel Socket vs User Socket

`netlink_unicast()` 先 `netlink_trim()` 裁掉多余 tailroom（减少内存占用），再按 `portid` 找目标 socket：

```c
// net/netlink/af_netlink.c（Linux v7.2.7，netlink_unicast 节选）
	skb = netlink_trim(skb, gfp_any());

	timeo = sock_sndtimeo(ssk, nonblock);
retry:
	sk = netlink_getsockbyportid(ssk, portid);
	if (IS_ERR(sk)) {
		kfree_skb(skb);
		return PTR_ERR(sk);
	}
	if (netlink_is_kernel(sk))
		return netlink_unicast_kernel(sk, skb, ssk);

	if (sk_filter(sk, skb)) {
		err = skb->len;
		kfree_skb(skb);
		sock_put(sk);
		return err;
	}

	err = netlink_attachskb(sk, skb, &timeo, ssk);
	if (err == 1)
		goto retry;
	if (err)
		return err;

	return netlink_sendskb(sk, skb);
```

目标分为两类：

1. **内核 socket**（`netlink_is_kernel(sk)`）：不排进程接收队列，直接 `netlink_unicast_kernel()`：

```c
// net/netlink/af_netlink.c（Linux v7.2.7）
static int netlink_unicast_kernel(struct sock *sk, struct sk_buff *skb,
				  struct sock *ssk)
{
	int ret;
	struct netlink_sock *nlk = nlk_sk(sk);

	ret = -ECONNREFUSED;
	if (nlk->netlink_rcv != NULL) {
		ret = skb->len;
		atomic_add(skb->truesize, &sk->sk_rmem_alloc);
		netlink_skb_set_owner_r(skb, sk);
		NETLINK_CB(skb).sk = ssk;
		netlink_deliver_tap_kernel(sk, ssk, skb);
		nlk->netlink_rcv(skb);
		consume_skb(skb);
	} else {
		kfree_skb(skb);
	}
	sock_put(sk);
	return ret;
}
```

注意这里虽然直接调用了 `nlk->netlink_rcv(skb)`，仍然把 `skb->truesize` 记到了内核 socket 的 `sk_rmem_alloc`，并设置 owner 与 tap 投递；这样 `/proc/net/netlink`、内存统计、eBPF/tcpdump 抓包都能看到请求。回调返回后立即 `consume_skb(skb)`，所以**内核处理函数不能把传入的 skb 长期保存**，除非自己 `skb_get()` 或克隆。

2. **用户 socket**：先查 `sk_filter`（BPF socket filter 可丢弃消息），再 `netlink_attachskb()` 做接收队列限额检查：

```c
// net/netlink/af_netlink.c（Linux v7.2.7，netlink_attachskb 节选）
	rmem = atomic_add_return(skb->truesize, &sk->sk_rmem_alloc);

	if ((rmem == skb->truesize || rmem <= READ_ONCE(sk->sk_rcvbuf)) &&
	    !test_bit(NETLINK_S_CONGESTED, &nlk->state)) {
		netlink_skb_set_owner_r(skb, sk);
		return 0;
	}

	atomic_sub(skb->truesize, &sk->sk_rmem_alloc);

	if (!*timeo) {
		if (!ssk || netlink_is_kernel(ssk))
			netlink_overrun(sk);
		sock_put(sk);
		kfree_skb(skb);
		return -EAGAIN;
	}
```

- 接收队列的记账单位是 `skb->truesize`，不是 payload 长度；因此大消息可能在 payload 还没装满前就把 `sk_rcvbuf` 打满。
- 若 `rmem` 已满且 socket 未标记 `NETLINK_S_CONGESTED`，可以阻塞在 `nlk->wait` 等待；非阻塞或超时后丢包。
- 若发送者是内核（`!ssk || netlink_is_kernel(ssk)`）且无法等待，`netlink_overrun(sk)` 会给接收 socket 设置 `ENOBUFS` 错误并 `sk_drops_inc()`，这就是用户态 `recvmsg()` 看到 `ENOBUFS` / netlink 丢事件通知的来源。
- `netlink_sendskb()` 最后把 skb 挂到 `sk_receive_queue` 并调用 `sk_data_ready()` 唤醒 `recvmsg()`/epoll。
- `netlink_sendskb()` 成功后返回 `skb->len`，所以 `sendmsg()` 返回值是“消息字节数”，不是“已送达对端”的确认；需要确认要设 `NLM_F_ACK`。

## Receive, Dispatch and Dump

### Kernel Inbound Dispatch

内核 socket 的接收回调通常是 `netlink_rcv_skb()`：它把一个 skb 里可能打包的多条 netlink 消息逐条拆出，对每条调用子系统回调，并统一处理 ACK 与错误回复。

```c
// net/netlink/af_netlink.c（Linux v7.2.7）
int netlink_rcv_skb(struct sk_buff *skb, int (*cb)(struct sk_buff *,
						   struct nlmsghdr *,
						   struct netlink_ext_ack *))
{
	struct netlink_ext_ack extack;
	struct nlmsghdr *nlh;
	int err;

	while (skb->len >= nlmsg_total_size(0)) {
		int msglen;

		memset(&extack, 0, sizeof(extack));
		nlh = nlmsg_hdr(skb);
		err = 0;

		if (nlh->nlmsg_len < NLMSG_HDRLEN || skb->len < nlh->nlmsg_len)
			return 0;

		/* Only requests are handled by the kernel */
		if (!(nlh->nlmsg_flags & NLM_F_REQUEST))
			goto ack;

		/* Skip control messages */
		if (nlh->nlmsg_type < NLMSG_MIN_TYPE)
			goto ack;

		err = cb(skb, nlh, &extack);
		if (err == -EINTR)
			goto skip;

ack:
		if (nlh->nlmsg_flags & NLM_F_ACK || err)
			netlink_ack(skb, nlh, err, &extack);

skip:
		msglen = NLMSG_ALIGN(nlh->nlmsg_len);
		if (msglen > skb->len)
			msglen = skb->len;
		skb_pull(skb, msglen);
	}

	return 0;
}
```

几个控制流细节：

- **没有 `NLM_F_REQUEST` 的消息不处理**，但仍会按 ACK 逻辑回错误（`err=0` 时若带 ACK 会回成功 ACK）；内核只接受请求，不处理用户发来的事件。
- **控制类型 `< NLMSG_MIN_TYPE`**（`NLMSG_ERROR`、`NLMSG_DONE`、`NLMSG_NOOP` 等）跳过回调，直接走 ACK 分支。
- **`-EINTR` 是特殊返回**：表示回调已经自行启动了 dump 或完成了异步回复，不要再发 ACK；`__netlink_dump_start()` 就返回 `-EINTR`，`netlink_rcv_skb()` 看到后 `goto skip`。
- **错误一定触发 ACK**：`if (NLM_F_ACK || err)`，所以设置 `NLM_F_ACK` 后即使处理成功也会收到 `NLMSG_ERROR(error=0)`；不设置时只有失败才收到错误消息。
- **一条 skb 可装多条消息**：循环用 `NLMSG_ALIGN(nlh->nlmsg_len)` 推进，直到不足一个头；用户态可以一次 `sendmsg` 发多个独立请求，内核按顺序处理并逐条回复。

### rtnetlink

`rtnetlink_rcv()` 只是调用 `netlink_rcv_skb(skb, &rtnetlink_rcv_msg)`。真正的分发在 `rtnetlink_rcv_msg()`：

- 检查 `nlmsg_type` 是否在 `RTM_MAX` 内；
- 取 `rtgen_family` 并计算 `kind`（`RTNL_KIND_GET` / `NEW` / `DEL` 等）；
- **非 GET 请求检查 `CAP_NET_ADMIN`**（`netlink_net_capable(skb, CAP_NET_ADMIN)`，按发送者凭据与目标 netns 判断）；
- 如果是 `GET + NLM_F_DUMP`：查 `rtnl_link` 的 `dumpit`，构造 `netlink_dump_control` 并调用 `rtnetlink_dump_start()`；
- 否则查 `rtnl_link` 的 `doit`，按 flag 决定是否持锁：

```c
// net/core/rtnetlink.c（Linux v7.2.7，rtnetlink_rcv_msg 节选）
	if (flags & RTNL_FLAG_DOIT_UNLOCKED) {
		doit = link->doit;
		rcu_read_unlock();
		if (doit)
			err = doit(skb, nlh, extack);
		module_put(owner);
		return err;
	}
	rcu_read_unlock();

	rtnl_lock();
	link = rtnl_get_link(family, type);
	if (link && link->doit)
		err = link->doit(skb, nlh, extack);
	rtnl_unlock();

	module_put(owner);

	return err;
```

这里有两种锁语义：

- **默认持全局 `rtnl_lock`**：保证链接/地址/路由配置的串行化；代价是写操作之间会互相阻塞，因此大规模接口管理可能成为瓶颈。
- **`RTNL_FLAG_DOIT_UNLOCKED`**：处理函数声明自己内部处理并发（通常用 per-net/per-device 锁或 RCU），不拿 `rtnl_lock`；查询类与部分高性能路径逐步迁到这种模式。

`rtnl_link` 通过 `rtnl_register_module()` 注册在按 `(family, msgtype)` 索引的表里；模块引用计数在查找期间 `try_module_get()`，处理完 `module_put()`，防止模块被卸载时回调悬空。`rtnl_get_link()` 若按具体 family 查不到，会回落到 `PF_UNSPEC` 的通用实现（如 `RTM_NEWLINK` 的默认处理）。这也是为什么同一 `RTM_*` 类型可能同时有 IPv4 专属与通用两个 handler，具体 family 优先。

### Generic Netlink Dispatch

`NETLINK_GENERIC` 在 `NETLINK_ROUTE` 之上加了一层“按 family 名找到子系统”的机制：

- **family 注册**：子系统定义 `struct genl_family`（`name`、`version`、`hdrsize`、`maxattr`、`ops[]`、`mcgrps[]`），调用 `genl_register_family()`；内核分配一个动态 family ID（`GENL_MIN_ID` 到 `GENL_MAX_ID`，`GENL_ID_CTRL` 保留给 `nlctrl`）。
- **type 字段**：`nlmsg_type` 不再是 `RTM_*`，而是 `family->id`；payload 开头是 `struct genlmsghdr`（`cmd`、`version`、`reserved`），后面才是子系统自己的头与属性。
- **cmd 分发**：`genl_rcv_msg()` 先 `genl_family_find_byid(nlh->nlmsg_type)`，再 `genl_family_rcv_msg()`；根据 `NLM_F_DUMP` 是完整掩码决定走 `dumpit` 还是 `doit`，并检查 `GENL_ADMIN_PERM`（`CAP_NET_ADMIN`）与 `GENL_UNS_ADMIN_PERM`（当前 user namespace 的 `CAP_NET_ADMIN`）。
- **命名空间检查**：`family->netnsok` 为假且不在 `init_net` 时返回 `-ENOENT`；支持多 netns 的 family 才允许在容器网络命名空间中使用。
- **family 发现**：用户态先向 `genl_ctrl`（family `"nlctrl"`）发 `CTRL_CMD_GETFAMILY`，按名字查询 family ID 与多播组；也可以直接按已知 family 名解析。`ethtool`、`devlink`、`nl80211` 都遵循这套流程。

`genl_family_rcv_msg()` 的核心判断如下：

```c
// net/netlink/genetlink.c（Linux v7.2.7，节选）
	flags = (nlh->nlmsg_flags & NLM_F_DUMP) == NLM_F_DUMP ?
		GENL_CMD_CAP_DUMP : GENL_CMD_CAP_DO;
	if (genl_get_cmd(hdr->cmd, flags, family, &op))
		return -EOPNOTSUPP;

	if ((op.flags & GENL_ADMIN_PERM) &&
	    !netlink_capable(skb, CAP_NET_ADMIN))
		return -EPERM;

	if ((op.flags & GENL_UNS_ADMIN_PERM) &&
	    !netlink_ns_capable(skb, net->user_ns, CAP_NET_ADMIN))
		return -EPERM;

	if (flags & GENL_CMD_CAP_DUMP)
		return genl_family_rcv_msg_dumpit(family, skb, nlh, extack,
						  &op, hdrlen, net);
	else
		return genl_family_rcv_msg_doit(family, skb, nlh, extack,
						&op, hdrlen, net);
```

注意 `(nlh->nlmsg_flags & NLM_F_DUMP) == NLM_F_DUMP` 要求 `ROOT|MATCH` 同时置位；只置一个不会被当成 dump，而是走 `doit`。

### Dump: Chunked Export With Resume

dump 是 Netlink 最复杂也最值得理解的机制。用户发一个 `NLM_F_DUMP` 请求，内核不会一次返回所有对象，而是：

1. `__netlink_dump_start()` 把 `nlk->cb_running` 置真，把请求 skb 保存到 `cb->skb`，并把 `cb->dump` 指向子系统回调；然后立刻调一次 `netlink_dump()`。
2. `netlink_dump()` 分配一个 skb，调用 `cb->dump(skb, cb)`。回调每写入一个对象就检查 `skb_tailroom()`，装不下时返回 `-EMSGSIZE` 并保留当前位置（`cb->args[]` 或 `cb->seq`）。
3. 只要 skb 里有数据（即使回调返回 `-EMSGSIZE`），就把这个 skb 入接收队列；用户 `recvmsg()` 取走后，若 `cb_running` 且 `sk_rmem_alloc <= sk_rcvbuf/2`，**在 `recvmsg()` 路径里自动再调一次 `netlink_dump()` 续传下一批**。
4. 回调返回 0 或错误时，`netlink_dump_done()` 写入 `NLMSG_DONE`（或错误消息），清 `cb_running`，释放 `cb->skb`。

```c
// net/netlink/af_netlink.c（Linux v7.2.7，netlink_dump 节选）
	if (nlk->dump_done_errno > 0) {
		cb->extack = &extack;

		nlk->dump_done_errno = cb->dump(skb, cb);

		if (nlk->dump_done_errno == -EMSGSIZE && skb->len)
			nlk->dump_done_errno = skb->len;

		cb->extack = NULL;
	}

	if (nlk->dump_done_errno > 0 ||
	    skb_tailroom(skb) < nlmsg_total_size(sizeof(nlk->dump_done_errno))) {
		mutex_unlock(&nlk->nl_cb_mutex);

		if (sk_filter(sk, skb))
			kfree_skb(skb);
		else
			__netlink_sendskb(sk, skb);
		return 0;
	}

	if (netlink_dump_done(nlk, skb, cb, &extack))
		goto errout_skb;
```

这段代码解释了 dump 的三个“反直觉”行为：

- **回调返回 `-EMSGSIZE` 但 skb 有数据，不算失败**：`nlk->dump_done_errno` 被改写成 `skb->len`，先把这一批发出去，下次 `recvmsg()` 再续。只有回调在空 skb 上返回错误才是真错误。
- **dump 的内存也记在接收 socket 上**：`netlink_dump()` 分配 skb 后先 `atomic_add_return(skb->truesize, &sk->sk_rmem_alloc)` 检查，若 `rmem >= rcvbuf` 就放弃本次 dump（返回 `-ENOBUFS`），把压力交还给用户消费。因此**慢速消费 dump 会看到分批变慢甚至 ENOBUFS**，不是内核一次全塞。
- **`recvmsg()` 触发续传**：`netlink_recvmsg()` 在释放当前 skb 后判断 `cb_running && sk_rmem_alloc <= sk_rcvbuf / 2` 才调 `netlink_dump()`；如果用户一次读得慢，队列里还没降到一半，就不会急着塞下一批。这意味着 dump 的总耗时与用户读取节奏耦合，不是纯内核后台任务。
- **并发 dump**：同一 socket 同时只能有一个 dump（`cb_running` 为真时 `__netlink_dump_start()` 返回 `-EBUSY`）；`nl_cb_mutex` 保护 `cb` 与 `nlk->cb_running`。
- **一致性**：dump 期间配置可能变化，内核通过 `NLMSG_DONE` 附加 `NLM_F_DUMP_INTR` 标志（及 `cb->seq` 比较）提示“这次 dump 有并发修改，结果可能不一致”；用户态应重试或接受弱一致。`NLM_F_DUMP_FILTERED` 表示 kernel 按请求过滤过结果。
- **表项很多时**：dump 回调通常分多轮返回，每轮一个 skb；用户态必须循环 `recvmsg()` 直到 `NLMSG_DONE`，不能只读一次。常见错误是只读第一批就退出，或者把 `NLMSG_DONE` 当普通消息解析。

### ACK, Error and extack

`netlink_ack()` 构造 `NLMSG_ERROR` 回复：

- `err == 0`：带 `NLM_F_CAPPED`，不附原请求，消息很小；
- `err != 0`：默认附原请求头与 payload（便于定位哪条请求失败），除非发送 socket 设置了 `NETLINK_CAP_ACK`；
- 设置了 `NETLINK_EXT_ACK`：追加 `NLMSGERR_ATTR_*` TLV，`ip` 等工具能打印更具体的错误（例如“属性 X 的值超出范围”“缺少必需属性”）；
- 错误消息 `nlmsg_seq` 与请求一致，`nlmsg_pid` 为发送者 portid；`nlmsgerr.msg` 保存原请求头（若未 cap）。

内核侧排错工具 `ip` 的详细错误输出通常来自 extack；如果用户看到只有 `RTNETLINK answers: Invalid argument`，可能没开 extack 或内核路径没有设置 `NL_SET_ERR_MSG`。

## Multicast and Notifications

内核主动通知（链接 up/down、路由变更、邻居变化、uevent）走多播：

- 用户通过 `setsockopt(SOL_NETLINK, NETLINK_ADD_MEMBERSHIP, &group)` 加入组；组号从 1 开始（`nl_groups` 位图第 `group-1` 位）。权限由协议表的 `bind()` 钩子检查，如 `rtnetlink_bind()` 对某些路由组要求 `CAP_NET_ADMIN`。
- 内核调用 `netlink_broadcast()`，遍历 `nl_table[protocol].listeners` 中订阅该组的 socket；对每个目标 socket 检查 `sk_filter`、接收队列余额、拥塞位，再决定克隆还是共享 skb 入队。
- 队列余额判断与单播类似，但多播侧是“尽力而为”：`netlink_broadcast_deliver()` 若 `rmem + truesize > rcvbuf` 或 `NETLINK_S_CONGESTED` 已置位，就不入队并返回失败；调用方据此统计/丢弃。
- 丢通知时**不会阻塞内核发送者**，而是给接收 socket 设置 `sk_err = ENOBUFS` 并通过 `sk_error_report()` 唤醒；`recvmsg()` 会返回 `-ENOBUFS`（若设了 `NETLINK_NO_ENOBUFS` 则跳过设置 `sk_err`，只计 drop）。
- 通知消息通常是 `NLM_F_MULTI`；多条通知可能放在同一个 skb 里，也可能分开。解析时要按 `nlmsg_len` 逐条走，不能假定一条 skb 只有一条消息。

多播的典型用途：`ip monitor link/route/neigh`、`udev` 设备事件、`nl80211` 无线事件、`devlink` 健康事件。**丢失一条通知可能造成用户态状态不同步**，因此高可靠场景应设置足够的 `SO_RCVBUF`、及时消费，并在启动时做一次全量 dump 校准（订阅后再 dump 可避免中间丢事件）。

## Backpressure, Limits and Observability

| 现象 | 根因 | 观测点 | 处理 |
| --- | --- | --- | --- |
| `recvmsg()` 返回 `ENOBUFS`（多播/通知） | 接收 socket 队列满或 `NETLINK_S_CONGESTED` 置位 | `sk_err`、`/proc/net/netlink` 的 `sk`/`rmem`、`sk_drops` | 增大 `SO_RCVBUF`、加快消费、减少订阅组、加 `NETLINK_NO_ENOBUFS` 只看 drop |
| `sendmsg()` 返回 `EAGAIN`/`ENOBUFS` | 目标 socket 的 `sk_rcvbuf` 满、非阻塞；或 `sk_sndbuf` 太小 | `ss -N -p`、`/proc/net/netlink` | 增大接收端 `SO_RCVBUF`；检查是否内核处理阻塞 |
| `sendmsg()` 返回 `EMSGSIZE` | 消息长度超过 `sk_sndbuf - 32` | `sk_sndbuf` | 拆分消息或增大发送缓冲 |
| `sendmsg()` 返回 `EPERM` | 非 root 发非 0 portid/组，或缺少 `CAP_NET_ADMIN` | `NL_CFG_F_NONROOT_SEND`、netns 权限 | 在目标 netns 授予 capability；检查用户命名空间 |
| dump 一直不结束/很慢 | 回调慢、用户读取慢、每次 `recvmsg` 触发续传 | `strace -e sendmsg,recvmsg`、回调内耗时 | 批量读到 `NLMSG_DONE`；优化回调；增大接收缓冲 |
| dump 中途 `NLM_F_DUMP_INTR` | dump 期间表被修改（并发配置） | `NLMSG_DONE` 的 flags | 重试 dump 或接受弱一致 |
| 用户态解析报“意外消息” | 把 `NLMSG_ERROR`/`NLMSG_DONE` 当业务消息；或未按 `NLMSG_ALIGN` 推进 | 消息 type/flags | 先做 `NLMSG_OK` / `nlmsg_type` 分发 |

几个工程细节：

- **`/proc/net/netlink`**：列出每个 netlink socket 的 `sk`、`Eth`、`Pid`、`Groups`、`Rmem`、`Wmem`、`Dump` 地址等。`Pid` 是 portid；`Rmem` 是接收队列记账；`Dump` 非 0 表示该 socket 正在 dump。
- **`ss -N -a -p`**：查看 netlink socket 状态、接收队列与进程；`ss -0 -a` 等价。
- **`strace -e sendmsg,recvmsg -s 256`**：定位工具发的 `nlmsg_type`、flags、目标 portid 与内核返回的 errno/extack；`strace -e setsockopt` 看是否加入多播组/开启 extack。
- **`NETLINK_EXT_ACK` + `NETLINK_CAP_ACK`**：生产工具建议开启；前者提升错误可读性，后者避免错误回复附带整个大请求。
- **`NETLINK_GET_STRICT_CHK`**：对 GET 请求严格校验属性；新代码应遵循，避免依赖宽松解析。
- **`NETLINK_RX_RING` / `NETLINK_TX_RING`**：`mmap` 环形队列，减少高消息速率（如 `NETLINK_NETFILTER` 事件、`sock_diag`）的 `recvmsg` 拷贝与系统调用；需要内核支持且使用 `nl_mmap_req` 配置，普通 `NETLINK_ROUTE` 配置场景一般不需要。
- **权限判断不是 `capable(CAP_NET_ADMIN)`**：`netlink_net_capable(skb, ...)` 看的是发送者 `NETLINK_CB(skb).creds` 在目标 netns 的 user namespace 中是否有权限；容器里把配置 socket 挂到不同 netns 时要确认 namespace 归属，否则常见“root 仍 EPERM”。
- **netns 隔离**：`NETLINK_ROUTE` socket 属于创建它的网络命名空间；`sock_net(sk)` 决定它能操作哪个 netns。内核 family 的 `netnsok` 决定 generic netlink family 是否允许多 netns 使用（`nlctrl` 本身允许）。
- **消息长度与对齐**：用户态缓冲区按 `NLMSG_ALIGN` 计算下一步；属性长度也要 `NLA_ALIGN`，否则嵌套解析会错位。`nla_len` 小于 `NLA_HDRLEN` 或大于剩余长度时必须拒绝，避免越界读。
- **`nlmsg_pid` 的来源**：内核回复中的 `nl_pid` 通常是请求发送者的 portid；但多播消息的 `nl_pid` 可能是 0 或发送内核 socket 的 portid，不能拿它当业务字段。
- **`NETLINK_BROADCAST_ERROR`**：开启后 broadcast 投递失败可向发送者返回错误；默认关闭，多播失败主要靠接收侧 `ENOBUFS` 感知。

## Links

- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [network 收发主线](/docs/CS/OS/Linux/net/network.md)
- [BringUp：接口注册与上线](/docs/CS/OS/Linux/net/BringUp.md)
- [Route：FIB、策略路由与 rtnetlink](/docs/CS/OS/Linux/net/Route.md)
- [netfilter：nftables 与 conntrack](/docs/CS/OS/Linux/net/netfilter.md)
- [socket 队列与唤醒](/docs/CS/OS/Linux/net/socket.md)

## References

1. [Linux v7.2.7 source — kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
2. [Linux kernel documentation — Netlink](https://docs.kernel.org/userspace-api/netlink/index.html)
3. [Linux kernel documentation — Generic Netlink](https://docs.kernel.org/userspace-api/genetlink.html)
4. [RFC 3549 — Linux Netlink as an IP Services Protocol](https://www.rfc-editor.org/rfc/rfc3549)