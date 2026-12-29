## Introduction

kTLS（Kernel TLS）只做一件大事：**把 TLS 记录层的加解密从用户态库搬进内核**。TLS 握手、证书校验、会话密钥协商仍由 OpenSSL/BoringSSL/GnuTLS 在用户态完成；握手完成后，应用把协商好的密钥、IV、salt、record 序列号通过 `setsockopt(SOL_TLS)` 交给内核，之后 `sendfile()`/`splice()`/`sendmsg()`/`recvmsg()` 直接走内核的 TLS 记录处理：

```
应用 write()/sendfile()
   │  （传统：用户态加密 -> 密文 write -> TCP 拷贝）
   ▼
socket 写队列（kTLS 在 TCP 上方插入一个 ULP 层）
   │  tls_sw_sendmsg / tls_device_tx
   ▼
TCP 分段/重传（看到的是密文）
```

这带来两类收益：

1. **少一次拷贝与上下文切换**：`sendfile()` 可以从 page cache 直接进 TCP，无需先读到用户态再加密再写回内核；`splice`/零拷贝发送也能与 kTLS 配合；
2. **可卸载到网卡**：支持 `NETIF_F_HW_TLS_TX/RX` 的网卡能在硬件里做 AES-GCM/ChaCha20 等记录加解密，CPU 只搬明文页。

代价也很明确：**内核只处理 record 层，不理解握手/证书；加解密本身仍消耗 CPU（软件模式）；内核/抓包工具看不到明文**。

<figure>

![kTLS 记录层管线](../../img/linux-net-ktls-pipeline.svg)

</figure>

<p style="text-align: center;">图 1. kTLS 在 TCP 之上、应用之下的位置：握手在用户态完成并注入密钥；发送方向由 ULP 把字节流切成 TLS record、加密后交给 TCP，接收方向从 `strp` 重组 record 再解密；硬件路径把记录加解密下放到支持 `NETIF_F_HW_TLS_*` 的网卡。</p>

## Setup: Handshake in Userspace, Keys in Kernel

典型使用顺序（以 OpenSSL 为例）：

1. 普通 TCP 建连，完成 TLS 握手；
2. 对 `fd` 调用 `setsockopt(fd, IPPROTO_TCP, TCP_ULP, "tls", sizeof("tls"))`，把 socket 的 ULP（Upper Layer Protocol）设为 `tls`；这一步把 `sk->sk_prot` 从 `tcp_prot` 切到 `tls_prots[...]` 组合中的一个；
3. 从用户态 SSL 对象提取密钥材料（`EVP_CIPHER_CTX`/`SSL_CTX` 的 traffic secret、IV、record sequence），按 `struct tls12_crypto_info_aes_gcm_128` 等结构调用 `setsockopt(fd, SOL_TLS, TLS_TX/TLS_RX, &crypto_info, len)`；
4. 发送/接收自动使用 kTLS 路径；不再需要用户态 `SSL_write/SSL_read` 的加解密封装（但应用仍要按 TLS record 边界管理 `SSL` 状态，或者直接用裸 socket 写入）。

v7.2.7 的 `struct tls_context` 是每个 kTLS socket 的核心状态，挂在 `tcp_sock->ulp_data`：

```c
struct tls_context {
	/* read-only cache line */
	struct tls_prot_info prot_info;

	u8 tx_conf:3;
	u8 rx_conf:3;
	u8 zerocopy_sendfile:1;
	u8 rx_no_pad:1;
	u16 tx_max_payload_len;

	int (*push_pending_record)(struct sock *sk, int flags);
	void (*sk_write_space)(struct sock *sk);

	void *priv_ctx_tx;
	void *priv_ctx_rx;

	struct net_device __rcu *netdev;

	/* rw cache line */
	struct cipher_context tx;
	struct cipher_context rx;

	struct scatterlist *partially_sent_record;
	u16 partially_sent_offset;

	bool splicing_pages;
	bool pending_open_record_frags;

	struct mutex tx_lock; /* protects partially_sent_* fields and
			       * per-type TX fields
			       */
	unsigned long flags;

	/* cache cold stuff */
	struct proto *sk_proto;
	struct sock *sk;

	void (*sk_destruct)(struct sock *sk);

	union tls_crypto_context crypto_send;
	union tls_crypto_context crypto_recv;

	struct list_head list;
```

读法：

- `prot_info`：TLS 版本（1.2/1.3）、cipher type、record 大小限制等；`tx_conf`/`rx_conf` 3 bit 分别记录 none/`TLS_SW`/`TLS_HW`，**TX 和 RX 可以一个硬件一个软件**；
- `zerocopy_sendfile`：是否允许 `sendfile` 零拷贝路径；`tx_max_payload_len`：单 record 最大负载（受 cipher 与硬件限制，通常不超过 16KB）；
- `push_pending_record`/`sk_write_space`：发送侧函数指针随 SW/HW 模式变化；
- `priv_ctx_tx`/`priv_ctx_rx`：软件加密上下文（`tls_sw_context_tx/rx`）；`netdev`：硬件卸载目标设备；
- `tx`/`rx`：`cipher_context`，维护 IV、record 序列号与密钥；
- `partially_sent_record`/`partially_sent_offset`：发送未完成 record 的断点；
- `sk_proto`：保存原 TCP proto，用于回退/销毁；`sk`：反向指针。

`setsockopt` 设置方向时先尝试硬件，再回退软件：

```c
				      sizeof(*crypto_info),
				      optlen - sizeof(*crypto_info));
	if (rc) {
		rc = -EFAULT;
		goto err_crypto_info;
	}

	if (tx) {
		rc = tls_set_device_offload(sk);
		conf = TLS_HW;
		if (!rc) {
			TLS_INC_STATS(sock_net(sk), LINUX_MIB_TLSTXDEVICE);
			TLS_INC_STATS(sock_net(sk), LINUX_MIB_TLSCURRTXDEVICE);
		} else {
			rc = tls_set_sw_offload(sk, 1,
						update ? crypto_info : NULL);
			if (rc)
				goto err_crypto_info;

			if (update) {
				TLS_INC_STATS(sock_net(sk), LINUX_MIB_TLSTXREKEYOK);
			} else {
				TLS_INC_STATS(sock_net(sk), LINUX_MIB_TLSTXSW);
				TLS_INC_STATS(sock_net(sk), LINUX_MIB_TLSCURRTXSW);
			}
			conf = TLS_SW;
		}
	} else {
		rc = tls_set_device_offload_rx(sk, ctx);
		conf = TLS_HW;
		if (!rc) {
			TLS_INC_STATS(sock_net(sk), LINUX_MIB_TLSRXDEVICE);
			TLS_INC_STATS(sock_net(sk), LINUX_MIB_TLSCURRRXDEVICE);
		} else {
			rc = tls_set_sw_offload(sk, 0,
						update ? crypto_info : NULL);
			if (rc)
				goto err_crypto_info;

			if (update) {
				TLS_INC_STATS(sock_net(sk), LINUX_MIB_TLSRXREKEYOK);
			} else {
```

注意硬件路径的几个“门槛”在 `tls_set_device_offload()` 里直接返回错误：

```c
int tls_set_device_offload(struct sock *sk)
{
	struct tls_record_info *start_marker_record;
	struct tls_offload_context_tx *offload_ctx;
	const struct tls_cipher_desc *cipher_desc;
	struct tls_crypto_info *crypto_info;
	struct tls_prot_info *prot;
	struct net_device *netdev;
	struct tls_context *ctx;
	char *iv, *rec_seq;
	int rc;

	ctx = tls_get_ctx(sk);
	prot = &ctx->prot_info;

	if (ctx->priv_ctx_tx)
		return -EEXIST;

	netdev = get_netdev_for_sock(sk);
	if (!netdev) {
		pr_err_ratelimited("%s: netdev not found\n", __func__);
		return -EINVAL;
	}

	if (!(netdev->features & NETIF_F_HW_TLS_TX)) {
		rc = -EOPNOTSUPP;
		goto release_netdev;
	}

	crypto_info = &ctx->crypto_send.info;
	if (crypto_info->version != TLS_1_2_VERSION) {
		rc = -EOPNOTSUPP;
		goto release_netdev;
	}

	cipher_desc = get_cipher_desc(crypto_info->cipher_type);
	if (!cipher_desc || !cipher_desc->offloadable) {
		rc = -EINVAL;
		goto release_netdev;
	}

```

- 设备必须声明 `NETIF_F_HW_TLS_TX`（RX 同理 `NETIF_F_HW_TLS_RX`）；
- 当前代码的 TX 硬件卸载只接受 **TLS 1.2**（`TLS_1_2_VERSION`），TLS 1.3 通常走软件 kTLS；
- cipher 必须 `offloadable`；不支持则 `setsockopt` 回退 `tls_set_sw_offload()`，统计里计入 `TLS_TX_SW` 而非 `TLS_TX_DEVICE`。

## Software Path: sendmsg / recvmsg and Stream Parser

### TX: tls_sw_sendmsg and Record Framing

软件发送的骨架：

1. `tls_sw_sendmsg()` 拿到用户长度，按 `tx_max_payload_len`（通常 16KB）和当前 record 剩余空间切分；
2. 若已有未发完的 `partially_sent_record`，先续发；否则分配 `tls_record_info` 描述新 record；
3. 把用户数据（或 `sendfile`/`splice` 带来的 page）挂到 record 的 scatterlist；
4. 调 `crypto_aead_encrypt()` 批量加密整个 record：AAD 是 5 字节 TLS 头（type/version/length），密文尾部追加 tag；IV 由 `cipher_context` 的 salt/IV 与 record sequence 推导；
5. 把加密后的 skb 链挂到 TCP write queue，`tcp_push()` 交给 TCP；TCP 看到的只是普通字节流，重传/分段/offload 照旧；
6. record 未完整发完（TCP 窗口/内存受限）时保留 `partially_sent_record`，下次 `sendmsg` 或 `tls_sw_push_pending_record()` 续传。

关键点：**record 边界由 kTLS 维护，TCP 字节流没有边界**。对端 TCP 重组后交给 kTLS 接收层，接收层再按 record 头解析；所以 record 序列号必须严格按发送顺序递增，重传不会重新加密（TCP 重传的是同一段密文）。

### RX: Stream Parser and Decrypt

接收方向：

1. `tls_sw_recvmsg()` 从 socket 接收队列取字节；
2. `tls_strp`（stream parser）按 TLS 记录头（5 字节：type + version + length）把 TCP 字节流切出完整 record；数据不足时缓存等待；
3. 取完整 record 后调用 `crypto_aead_decrypt()` 验证 tag 并解密，校验 record sequence 与版本；
4. 把明文写入用户 buffer；若用户 buffer 不够，剩余明文留在 `tls_sw_context_rx` 的缓存里，下次 `recvmsg` 继续；
5. 出错（tag 不匹配、序列号 mismatch、长度非法）按 TLS 规范发 alert 并关闭连接。

`recvmsg` 一次可能返回多条 record 的明文（`tls_sw_recvmsg` 循环处理），也可能一条 record 分多次返回；应用不要假设 `recv()` 边界等于 record 边界。

## Hardware Offload and Mixed Modes

- **`TLS_HW` TX**：`tls_set_device_offload()` 把 `tls_context` 的密钥/IV/record 序列号下发给驱动（`tlsdev_ops->tls_dev_add`），驱动写入网卡上下文表；发送时 `tls_device()` 把明文 page 挂成 skb，带一个小标签描述 TLS 记录头/序列号，网卡在 DMA 发送前加密封装。TCP 重传需要网卡或驱动保留 record 上下文以重新加密同一段。
- **`TLS_HW` RX**：`tls_set_device_offload_rx()` 注册硬件解密；网卡根据五元组与 record 序列号解密后把明文交给内核，`tls_device_rx_resync` 在乱序/丢包后同步 record 序列号。
- **混合模式**：TX 硬件 + RX 软件、或 TX 软件 + RX 硬件都可能；`tls_context.tx_conf/rx_conf` 分开记录，统计里 `TlsTxDevice`/`TlsRxSw` 也分开计数。
- **零拷贝 sendfile 与硬件卸载不能简单叠加**：硬件卸载需要把明文 page 直接交给网卡，而 `sendfile` 涉及 page cache 页与 `skb` 引用；实践中要看驱动与内核版本支持，不要假设“kTLS + sendfile + HW offload”三者总是同时成立。

## Common Pitfalls and Diagnostics

- **“kTLS 做了握手/证书校验”**：没有。握手、证书、ALPN、会话恢复都在用户态库完成；内核只接收密钥材料。
- **“setsockopt 成功就一定是硬件卸载”**：`tls_device` 失败会静默回退 `tls_sw`；看 `/proc/net/tls_stat` 的 `TlsTxDevice` vs `TlsTxSw`、`TlsRxDevice` vs `TlsRxSw` 区分。
- **TLS 1.3 硬件卸载不生效**：v7.2.7 的 `tls_set_device_offload` 明确检查 `TLS_1_2_VERSION`；TLS 1.3 的应用通常走软件 kTLS（或等到驱动/内核版本支持）。
- **KeyUpdate 后连接报错**：TLS 1.3 KeyUpdate 会更换 traffic secret，应用需要重新 `setsockopt(SOL_TLS, TLS_TX/RX, ...)` 更新密钥；否则内核仍用旧密钥解密新 record，tag 校验失败。
- **中间件看不到明文**：抓包只能看到密文；XDP/tc eBPF 看到的是 TLS record 密文，无法做基于 HTTP 内容的过滤，除非在用户态解密或使用支持明文可见的代理终止 TLS。
- **将 `TCP_ULP` 设为 `tls` 后回退麻烦**：一旦 ULP 切换，socket 的 `sk_prot` 变成 `tls_prots`；若 `setsockopt(SOL_TLS)` 失败，应关闭连接重建，而不是继续用普通 `write()` 期待明文发送。
- **`recv()` 返回 0 或短读**：检查是否 TLS record 不完整（对端半包发送）、对端发 alert、或 `recv` buffer 小于 record 明文——应用应按字节流循环读，不要按 record 定长读。

观测命令：

```bash
# 全局 kTLS 统计：软/硬卸载成功、回退、失败
cat /proc/net/tls_stat
nstat -az | grep -i Tls

# 网卡 TLS 能力与硬件卸载计数
ethtool -k eth0 | grep -i tls
ethtool -S eth0 | grep -i tls

# socket 上是否启用了 TLS ULP（可用 bpftool/ss，ss 没有专门字段时看 /proc）
ss -t -a -i | head
```

`/proc/net/tls_stat` 里常见字段：

| 字段 | 含义 |
| :-- | :-- |
| `TlsTxSw` / `TlsRxSw` | 软件 kTLS 成功安装的 TX/RX socket 次数 |
| `TlsTxDevice` / `TlsRxDevice` | 硬件卸载成功次数 |
| `TlsTxRekeyOk` / `TlsRxRekeyOk` | KeyUpdate 重装密钥成功次数 |
| `TlsRxNoPad` / 各类 `Tls*Fail` | 接收异常与失败计数 |

## Relationship and Links

- 枢纽：[modern](/docs/CS/OS/Linux/net/modern.md)
- 同组：[XDP](/docs/CS/OS/Linux/net/modern/XDP.md)、[MPTCP](/docs/CS/OS/Linux/net/modern/MPTCP.md)、[SocketQueue](/docs/CS/OS/Linux/net/modern/SocketQueue.md)
- 传输层：[TCP](/docs/CS/OS/Linux/net/TCP/TCP.md)、[TCP/Buffer](/docs/CS/OS/Linux/net/TCP/Buffer.md)
- 卸载：[Offload](/docs/CS/OS/Linux/net/Offload.md)

## References

- Linux v7.2.7: `include/net/tls.h`, `net/tls/tls_main.c`, `net/tls/tls_sw.c`, `net/tls/tls_device.c`, `net/tls/tls_strp.c`
- [Linux kernel documentation: Kernel TLS](https://docs.kernel.org/networking/tls.html)
- [Linux kernel documentation: TLS offload](https://docs.kernel.org/networking/tls-offload.html)
