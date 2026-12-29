## Introduction

TCP 首部里最容易被当成“附带字段”的，是紧跟 20 字节固定首部之后的那段可选区域。它只有 **40 字节**（`doff` 最大 15 个 32 位字，减去固定首部 5 个字），却决定了连接的最底层契约：

- 对端最大能发多大的段（MSS）；
- 接收窗口要左移多少位（Window Scale）；
- 丢包后能不能用选择确认（SACK Permitted / SACK）；
- RTT 怎么测、旧包怎么挡（Timestamp / PAWS）；
- 握手能不能带数据、少一个 RTT（Fast Open Cookie）；
- 报文身份是否经过校验（TCP-MD5 / TCP-AO）；
- 每 4 个确认里至少报多少次 CE 标记（AccECN）。

这些能力并非“发一个选项就生效”。一条选项要经过三段生命周期：**用户在 socket 上设置能力 → 握手 SYN/SYNACK 协商并固化进 `tcp_sock.rx_opt` / `request_sock` → 数据期在每个报文上按预算重新拼装**。本页按这三段讲清 Linux v7.2.7 的实现：为什么选项是 TLV、解析器对坏选项为何直接停、`tcp_fast_parse_options()` 怎样用 `doff` 做常数比较绕过泛型解析、发送端如何在 40 字节里排队冲突，以及各选项怎样反过来影响 MSS、窗口、重传和内存账本。

<figure>

![TCP 选项的报文布局与解析入口](../../img/linux-net-tcp-option-layout.svg)

</figure>

<p style="text-align: center;">图 1. TCP 选项的报文布局与解析入口：固定首部后的 TLV 字节流先被 `doff` 快速分流，常规帧走 `tcp_fast_parse_options()`，不匹配再回退完整解析。</p>

## Wire Format: 40 Bytes and Three Parser Rules

TCP 头部长度以 32 位字为单位编码在 `th->doff` 里，因此选项区的字节数不是任意值，而是 `doff * 4 - 20`，范围 0～40，并且必须是 4 的倍数。每一个选项都是 `type(1) + length(1) + value(length-2)` 的 TLV 结构，但有两个只需要 1 字节的“单字节选项”：

- `TCPOPT_EOL`（0）：选项列表结束，后面剩余字节全部视为填充；
- `TCPOPT_NOP`（1）：1 字节对齐填充，解析时直接跳过，长度不推进。

于是 `tcp_parse_options()` 的循环看起来很简单，实际有三条硬规则：

1. **遇到 EOL 立即停**：不再看后面任何字节，也不检查填充内容。
2. **长度字段小于 2 直接停**：源码注释称之为 “silly options”。长度为 0 或 1 会造成解析器原地打转或越界，所以整个选项区剩余部分都放弃。
3. **长度超过剩余空间直接停**：不允许解析半个选项（“don't parse partial options”），避免把后续数据误解释成选项值。

这解释了为什么畸形选项不是“跳过这一项继续解析”，而是**整段选项到此为止**：TCP 选项没有独立校验和，解析器只能依赖单调前进的 `ptr += opsize - 2; length -= opsize`。一旦步长不可信，继续读下去的风险大于少解析几个选项。

```c
void tcp_parse_options(const struct net *net,
		       const struct sk_buff *skb,
		       struct tcp_options_received *opt_rx, int estab,
		       struct tcp_fastopen_cookie *foc)
{
	const unsigned char *ptr;
	const struct tcphdr *th = tcp_hdr(skb);
	int length = (th->doff * 4) - sizeof(struct tcphdr);

	ptr = (const unsigned char *)(th + 1);
	opt_rx->saw_tstamp = 0;
	opt_rx->accecn = 0;
	opt_rx->saw_unknown = 0;

	while (length > 0) {
		int opcode = *ptr++;
		int opsize;

		switch (opcode) {
		case TCPOPT_EOL:
			return;
		case TCPOPT_NOP:	/* Ref: RFC 793 section 3.1 */
			length--;
			continue;
		default:
			if (length < 2)
				return;
			opsize = *ptr++;
			if (opsize < 2) /* "silly options" */
				return;
			if (opsize > length)
				return;	/* don't parse partial options */
			switch (opcode) {
			case TCPOPT_MSS:
				if (opsize == TCPOLEN_MSS && th->syn && !estab) {
					u16 in_mss = get_unaligned_be16(ptr);
					if (in_mss) {
						if (opt_rx->user_mss &&
						    opt_rx->user_mss < in_mss)
							in_mss = opt_rx->user_mss;
						opt_rx->mss_clamp = in_mss;
```

注意：`tcp_parse_options()` 并不负责“执行选项”，它只把线上的字节翻译进 `struct tcp_options_received`，或者记录 SACK 块在首部中的位置。真正决定是否启用某项能力、是否接受 PAWS、是否把接收窗口左移，都在解析之后的连接状态机与数据路径里。

## State: Negotiated vs Per-Packet

理解选项相关字段，先要区分两层：

- **协商态（连接级）**：只在握手阶段确定一次，之后不再改变。例如 `tstamp_ok`、`wscale_ok`、`sack_ok`、`snd_wscale`、`rcv_wscale`、`mss_clamp`。它们决定了这条连接“允许使用什么”。
- **观测态（报文级）**：每收到一个包都会被覆盖。例如 `saw_tstamp`、`rcv_tsval`、`rcv_tsecr`、`num_sacks`、`dsack`、`accecn`。它们只描述“这个包带了什么”。

`struct tcp_options_received` 把两层字段放在同一个结构里，但更新规则完全不同：

```c
struct tcp_options_received {
/*	PAWS/RTTM data	*/
	int	ts_recent_stamp;/* Time we stored ts_recent (for aging) */
	u32	ts_recent;	/* Time stamp to echo next		*/
	u32	rcv_tsval;	/* Time stamp value             	*/
	u32	rcv_tsecr;	/* Time stamp echo reply        	*/
	u16 	saw_tstamp : 1,	/* Saw TIMESTAMP on last packet		*/
		tstamp_ok : 1,	/* TIMESTAMP seen on SYN packet		*/
		dsack : 1,	/* D-SACK is scheduled			*/
		wscale_ok : 1,	/* Wscale seen on SYN packet		*/
		sack_ok : 3,	/* SACK seen on SYN packet		*/
		smc_ok : 1,	/* SMC seen on SYN packet		*/
		snd_wscale : 4,	/* Window scaling received from sender	*/
		rcv_wscale : 4;	/* Window scaling to send to receiver	*/
	u8	accecn:6,	/* AccECN index in header, 0=no options	*/
		saw_unknown:1,	/* Received unknown option		*/
		unused:1;
	u8	num_sacks;	/* Number of SACK blocks		*/
	u16	user_mss;	/* mss requested by user in ioctl	*/
	u16	mss_clamp;	/* Maximal mss, negotiated at connection setup */
};

static inline void tcp_clear_options(struct tcp_options_received *rx_opt)
{
	rx_opt->tstamp_ok = rx_opt->sack_ok = 0;
	rx_opt->wscale_ok = rx_opt->snd_wscale = 0;
#if IS_ENABLED(CONFIG_SMC)
	rx_opt->smc_ok = 0;
#endif
```

几个容易看错的地方：

- `tstamp_ok` 和 `saw_tstamp` 只差一个字母，含义完全不同：前者是 SYN/SYNACK 协商结果，后者是“最近这个包是否带了时间戳”。`tcp_fast_parse_options()` 每次进包先清 `saw_tstamp`，但不会动 `tstamp_ok`。
- `wscale_ok` 是“双方同意启用窗口缩放”，`snd_wscale` 是“对端在 SYN 里告诉我的移位值”，`rcv_wscale` 是“我在 SYN 里告诉对端的移位值”。接收窗口和发送窗口分别用不同的移位值。
- `mss_clamp` 不是最终发送 MSS，而是握手时协商出的**对端最大接收段**上限；最终 `mss_cache` 还要与路径 MTU、用户 `TCP_MAXSEG`、时间戳选项占用一起算。
- `num_sacks` / `dsack` 是发送侧“下次 ACK 要带几个 SACK 块、是否带 D-SACK”的待发送状态；收到 SACK 时解析器只记录偏移，真正解析块并写入记分板是后续 `tcp_sacktag_write_queue()` 的事。

## Receive Path: Fast Parse Then Full Parse

数据期的绝大多数报文只有时间戳选项（如果启用），没有 SACK，也没有其他扩展。为了不让每个包都跑完整 TLV 循环，Linux 在 `tcp_fast_parse_options()` 里做了两级短路：

1. **`doff == 5`**：完全没有选项。清 `saw_tstamp` / `accecn` 后直接返回 `false`，调用方据此跳过时间戳处理。
2. **`doff` 恰好等于“20 字节固定头 + 12 字节对齐时间戳”**：也就是 8 个 32 位字，并且连接已协商 `tstamp_ok`。它用一次 32 位比较检查前 4 字节是否恰好是 `NOP NOP TIMESTAMP 10`，通过就直接从固定偏移读 TSval / TSecr，不再走循环。
3. 其他情况（带 SACK、AccECN、MD5/AO、Fast Open 或畸形长度）回退到完整的 `tcp_parse_options()`。

```c
static bool tcp_fast_parse_options(const struct net *net,
				   const struct sk_buff *skb,
				   const struct tcphdr *th, struct tcp_sock *tp)
{
	/* In the spirit of fast parsing, compare doff directly to constant
	 * values.  Because equality is used, short doff can be ignored here.
	 */
	if (th->doff == (sizeof(*th) / 4)) {
		tp->rx_opt.saw_tstamp = 0;
		tp->rx_opt.accecn = 0;
		return false;
	} else if (tp->rx_opt.tstamp_ok &&
		   th->doff == ((sizeof(*th) + TCPOLEN_TSTAMP_ALIGNED) / 4)) {
		if (tcp_parse_aligned_timestamp(tp, th)) {
			tp->rx_opt.accecn = 0;
			return true;
		}
	}

	tcp_parse_options(net, skb, &tp->rx_opt, 1, NULL);
	if (tp->rx_opt.saw_tstamp && tp->rx_opt.rcv_tsecr)
		tp->rx_opt.rcv_tsecr -= tp->tsoffset;

	return true;
}

/* Sorry, PAWS as specified is broken wrt. pure-ACKs -DaveM
 *
 * It is not fatal. If this ACK does _not_ change critical state (seqs, window)
```

这里还有一个只做时间戳快速路径才有的细节：`rcv_tsecr` 要减去 `tp->tsoffset`。`tsoffset` 是每条连接私有的时间戳偏移，保证每个连接的 TSval 起点不直接暴露主机单调时钟，同时仍能在同一主机内比较先后。完整解析路径在函数末尾补做同样的减法。

### Fast Open Cookie and MSS-Only SYN Parsing

握手阶段还有两个专用解析器，不走完整 `tcp_options_received`：

- `tcp_parse_fastopen_option()` 只认 SYN/SYNACK、偶数长度、4～16 字节；长度不合法时把 `len` 置为 -1（失效），而不是报错断连接。普通格式用 `TCPOPT_FASTOPEN`，实验格式用 `TCPOPT_EXP` + 16 位 magic 复用同一个解析函数。
- `tcp_parse_mss_option()` 给 syncookie / SYN 快速路径用：只扫 MSS，遇到非法长度提前返回已解析到的值；因为 syncookie 要在不分配 `request_sock` 的前提下尽量利用 SYN 里的 MSS。

```c
static void tcp_parse_fastopen_option(int len, const unsigned char *cookie,
				      bool syn, struct tcp_fastopen_cookie *foc,
				      bool exp_opt)
{
	/* Valid only in SYN or SYN-ACK with an even length.  */
	if (!foc || !syn || len < 0 || (len & 1))
		return;

	if (len >= TCP_FASTOPEN_COOKIE_MIN &&
	    len <= TCP_FASTOPEN_COOKIE_MAX)
		memcpy(foc->val, cookie, len);
	else if (len != 0)
		len = -1;
	foc->len = len;
	foc->exp = exp_opt;
}
```

### Where Parsed Fields Go Next

解析完成之后，字段沿三条支路被消费：

- `rcv_tsval` / `ts_recent` 进入 PAWS 判定 `tcp_paws_check()`、`tcp_paws_reject()` 与 `tcp_replace_ts_recent()`；后面的 [State](/docs/CS/OS/Linux/net/TCP/State.md) 与 [Retransmission](/docs/CS/OS/Linux/net/TCP/Retransmission.md) 分别从入包校验和 RTT 测量角度展开。
- 时间戳回显 `rcv_tsecr` 被换算成本次 RTT 样本 `ca_rtt_us`，用于 `tcp_rtt_estimator()`。
- SACK 偏移传给 `tcp_sacktag_write_queue()`，更新重传队列的 SACK 记分板；`num_sacks` 与 `dsack` 则留在 `rx_opt` 里，供发送 ACK 时打包 SACK 块。

PAWS 的检查本身只有几行，但它解释了“为什么时间戳能挡住旧包”：

```c
static inline bool tcp_paws_check(const struct tcp_options_received *rx_opt,
				  int paws_win)
{
	if ((s32)(rx_opt->ts_recent - rx_opt->rcv_tsval) <= paws_win)
		return true;
	if (unlikely(!time_before32(ktime_get_seconds(),
				    rx_opt->ts_recent_stamp + TCP_PAWS_WRAP)))
		return true;
	/*
	 * Some OSes send SYN and SYNACK messages with tsval=0 tsecr=0,
	 * then following tcp messages have valid values. Ignore 0 value,
	 * or else 'negative' tsval might forbid us to accept their packets.
	 */
	if (!rx_opt->ts_recent)
		return true;
	return false;
```

核心判断是 `ts_recent - rcv_tsval <= paws_win`：若收到的 TSval 比记录的最新值还旧，就可能是旧路径绕回来的包。为了兼容对端时钟回绕与重启，函数又给了两个逃生口：超过 `TCP_PAWS_WRAP` 后放行，以及 `ts_recent == 0` 时放行（部分实现会用 0 作为初始时间戳）。

## Option Catalogue

下表先把线格式、协商时机和内核字段对齐，后面逐项展开：

| 选项 | 类型/长度 | 出现阶段 | 协商结果 | 主要消费者 |
| --- | --- | --- | --- | --- |
| MSS | 2 / 4 | SYN, SYNACK | `mss_clamp`、`mss_cache` | 分段、PMTU、有效载荷预算 |
| Window Scale | 3 / 3 | SYN, SYNACK | `wscale_ok`、`snd_wscale`、`rcv_wscale` | 窗口计算 `tcp_select_window()` |
| SACK Permitted | 4 / 2 | SYN, SYNACK | `sack_ok` | 允许对端在 ACK 里带 SACK |
| SACK | 5 / 2+8n | 数据期 | 每包偏移 + 记分板 | 重传、RACK、DSACK |
| Timestamp | 8 / 10（+2 NOP 对齐） | SYN，之后数据期 | `tstamp_ok` | PAWS、RTTM、`ts_recent` |
| Fast Open Cookie | 34 / 2+len 或 254 / 4+len | SYN, SYNACK | `fastopen_req` / `request_sock` | TFO 握手带数据 |
| TCP-MD5 | 19 / 18 | 全程 | `tcp_key` | 报文签名校验 |
| TCP-AO | 29 / 可变 | 全程 | AO key / keyid | 现代段认证 |
| AccECN0 / 1 | 172 / 174 | SYN 之后 | `accecn_ok`、`saw_accecn_opt` | 精确 ECN 计数 |

### MSS: The Only Option That Changes Segment Size

MSS 选项位数 16 位，只允许在 `th->syn && !estab` 时解析。`tcp_parse_options()` 读到非零值后先与 `opt_rx->user_mss`（用户通过 `TCP_MAXSEG` 设的 clamp）取小，再存进 `mss_clamp`。它**不是**“双方协商取较小值”的显式协议字段，而是双方向彼此通告各自能收多大，之后各自用对端的通告值作为发送上限。

这里最常见的误解是：MSS 选项只报“对端能收的 TCP 载荷”。实际发送时，Linux 还会减去 IP 头、TCP 头、TCP 选项（尤其时间戳）与路径 MTU 的限制，最终得到 `tp->mss_cache`。因此把 `TCP_MAXSEG` 当 ping MTU 用、或只看 `ss -ti` 的 `mss` 字段就推断“线上包有这么大”，通常会差一个选项长度。

### Window Scale: Negotiated Once, Shifted Forever

Window Scale 只在 SYN/SYNACK 中有效，且移位值最多 14（`TCP_MAX_WSCALE = 14`，RFC 7323；16 位窗口字段左移 14 位，最大约 1 GiB）。Linux 在 SYN 发送时由 `tcp_select_initial_window()` 根据“最大可能接收缓冲”算出 `rcv_wscale`：

```c
void tcp_select_initial_window(const struct sock *sk, int __space, __u32 mss,
			       __u32 *rcv_wnd, __u32 *__window_clamp,
			       int wscale_ok, __u8 *rcv_wscale,
			       __u32 init_rcv_wnd)
{
	unsigned int space = (__space < 0 ? 0 : __space);
	u32 window_clamp = READ_ONCE(*__window_clamp);

	/* If no clamp set the clamp to the max possible scaled window */
	if (window_clamp == 0)
		window_clamp = (U16_MAX << TCP_MAX_WSCALE);
	space = min(window_clamp, space);

	/* Quantize space offering to a multiple of mss if possible. */
	if (space > mss)
		space = rounddown(space, mss);

	/* NOTE: offering an initial window larger than 32767
	 * will break some buggy TCP stacks. If the admin tells us
	 * it is likely we could be speaking with such a buggy stack
	 * we will truncate our initial window offering to 32K-1
	 * unless the remote has sent us a window scaling option,
	 * which we interpret as a sign the remote TCP is not
	 * misinterpreting the window field as a signed quantity.
	 */
	if (READ_ONCE(sock_net(sk)->ipv4.sysctl_tcp_workaround_signed_windows))
		(*rcv_wnd) = min(space, MAX_TCP_WINDOW);
	else
		(*rcv_wnd) = space;

	if (init_rcv_wnd)
		*rcv_wnd = min(*rcv_wnd, init_rcv_wnd * mss);

	*rcv_wscale = 0;
	if (wscale_ok) {
		/* Set window scaling on max possible window */
		space = max_t(u32, space, READ_ONCE(sock_net(sk)->ipv4.sysctl_tcp_rmem[2]));
		space = max_t(u32, space, READ_ONCE(sysctl_rmem_max));
		space = min_t(u32, space, window_clamp);
		*rcv_wscale = clamp_t(int, ilog2(space) - 15,
				      0, TCP_MAX_WSCALE);
	}
	/* Set the clamp no higher than max representable value */
	WRITE_ONCE(*__window_clamp,
		   min_t(__u32, U16_MAX << (*rcv_wscale), window_clamp));
}
```

这段代码的直觉是：`space` 由调用方传入当前接收空间，再取 `sysctl_tcp_rmem[2]`、`sysctl_rmem_max` 中能代表未来扩容上限的值，减去 15 位窗口字段的基数，再取以 2 为底的对数，就是需要左移的位数；必须限制在 `[0, 14]` 并受 `window_clamp` 约束。若收到对端 SYN，则把对端的 `snd_wscale` 记录下来，之后每个 ACK 的 16 位窗口都要按它左移；自己发出的窗口则在 `tcp_select_window()` 里右移后写入首部：

```c
	if (!tp->rx_opt.rcv_wscale &&
	    READ_ONCE(net->ipv4.sysctl_tcp_workaround_signed_windows))
		new_win = min(new_win, MAX_TCP_WINDOW);
	else
		new_win = min(new_win, (65535U << tp->rx_opt.rcv_wscale));

	/* RFC1323 scaling applied */
	new_win >>= tp->rx_opt.rcv_wscale;

	/* If we advertise zero window, disable fast path. */
	if (new_win == 0) {
		tp->pred_flags = 0;
		if (old_win)
			NET_INC_STATS(net, LINUX_MIB_TCPTOZEROWINDOWADV);
	} else if (old_win == 0) {
		NET_INC_STATS(net, LINUX_MIB_TCPFROMZEROWINDOWADV);
	}

	return new_win;
}
```

关键约束：**缩放只对 16 位窗口字段做移位，不对 SYN 中的窗口字段做移位**（SYN 本身的窗口不缩放，RFC 7323 规定）。如果接收窗口缩到 0，`tcp_select_window()` 会同时把 `pred_flags` 清零，迫使后面的包走慢路径，避免快路径假定窗口未变。

### SACK: Permitted Is a Signal, SACK Is a List

`TCPOPT_SACK_PERM` 只能在 SYN 中出现，长度必须为 2；解析成功后把 `sack_ok` 置为 `TCP_SACK_SEEN`，并把 `num_sacks` 等状态清零。没有这一步，后续即使收到带 SACK 块的包，解析器也不会认（代码里条件是 `opt_rx->sack_ok`）。

SACK 选项本身格式是 2 字节类型/长度 + 若干 8 字节块（起始序号、结束序号），因此长度必须满足 `2 + 8n`。Linux 不在 `tcp_parse_options()` 里逐块解析进数组，而是只记下 SACK 选项相对于 TCP 头的字节偏移：

```c
				}
				break;
#ifdef CONFIG_TCP_MD5SIG
			case TCPOPT_MD5SIG:
				/* The MD5 Hash has already been
				 * checked (see tcp_v{4,6}_rcv()).
				 */
				break;
#endif
#ifdef CONFIG_TCP_AO
			case TCPOPT_AO:
```

真正读取每个块、与重传队列比对、标记 SACK 状态，是 `tcp_sacktag_write_queue()` 在 ACK 处理中完成的。这样做的好处是解析器保持无状态、可快速跳过；代价是 SACK 选项在首部内必须保持完整，不能跨包，而且 `tcp_header_len` 也随之增长。接收端确认乱序时最多塞 4 个块（`TCP_NUM_SACKS` 为 4，因为标准 40 字节选项区最多容纳 4 组块加 2 字节头、外加对齐）。

### Timestamp: One Option, Three Jobs

时间戳选项长度 10 字节，但为了 32 位对齐，线上总是以 `NOP NOP TIMESTAMP 10 TSval TSecr` 的 12 字节形态出现（`TCPOLEN_TSTAMP_ALIGNED`）。它在连接中承担三件不同的事：

1. **RTTM（RFC 7323）**：TSecr 回显对端最近收到的 TSval，发送方用当前时间减 TSecr 得到 RTT 样本，抵消重传二义性。
2. **PAWS**：比较同一条连接上的 TSval 单调性，拒绝旧路径延迟包。`tcp_paws_check()` 用 `ts_recent` 与 `rcv_tsval` 的差值判断；PAWS 拒绝导致丢包计数器 `TCP_RFC7323_PAWS` 增加。
3. **时间戳偏移**：每条连接有 `tsoffset`，对外发送 `tsval + tsoffset`，接收时把 TSecr 减回去，避免跨连接推测主机时钟。

`ts_recent` 的更新有严格条件：只有 `saw_tstamp`，且当前段的序号没有越过 `rcv_wup` 时，才在 `tcp_paws_check()` 通过后替换；否则只更新每包字段，不污染连接级的“最近时间戳”。这就是为什么有些“看起来带了时间戳”的纯 ACK 不会推动 PAWS 窗口。

### Fast Open Cookie: First SYN Carries Data

Fast Open 选项长度可以是 6～18 字节的普通格式，也可以使用实验码 254 + magic；解析器要求长度为偶数且在 4～16 字节之间，`len == 0` 表示客户端请求 cookie（服务端在下一次 SYNACK 里发），`len > 0` 表示客户端带上已获得的 cookie。真正是否允许数据随 SYN 进入 receive queue，由 `tcp_rcv_state_process()` 的 SYN 分支与 `tcp_fastopen` 开关共同决定；本页只负责把 cookie 放进 `foc` 结构，供握手逻辑和 `request_sock` 使用。

### Authentication: MD5 and AO Are Parsed Elsewhere

TCP-MD5（类型 19）与 TCP-AO（类型 29）的摘要校验依赖四元组、序列号、密钥与选项区本身，必须在 `tcp_parse_options()` 之前完成。因此解析器遇到它们时只做 `break`：

- MD5 的校验在 `tcp_v4_rcv()` 的 `tcp_inbound_md5_hash()` 阶段完成；
- AO 的校验在 `tcp_inbound_ao_hash()` 中完成，并把结果写入 `tcp_key`；
- 解析阶段不重新验证，也不把签名块当作未知选项。

发送端则相反：MD5/AO 占用的长度在 `tcp_syn_options()`、`tcp_synack_options()`、`tcp_established_options()` 一开头就先从 40 字节预算里扣除，因为它们必须出现，其他选项只能使用剩余空间。MD5 还会关闭 SYN 时间戳（代码显式令 `timestamps = false`），这是因为 18 字节 MD5 加上 MSS、窗口缩放、SACK 等可能超出 40 字节；TCP-AO 的优先级也会挤掉时间戳或 SACK。

### AccECN and Unknown Options

AccECN 是 ECN 精确计数的扩展，选项类型为 `TCPOPT_ACCECN0` / `TCPOPT_ACCECN1`。解析器只记录它在首部中的偏移到 `opt_rx->accecn`（0 表示没有），因为有效字段个数和含义由协商状态决定；发送侧 `tcp_options_write()` 根据 `num_accecn_fields` 写入 0～3 个字段。其动机是传统 ECN 只有 1 个 CE 位，丢包时无法知道每个 ACK 应减少多少 cwnd；AccECN 把 ECT(0)、ECT(1)、CE 计数编码进选项，使拥塞算法能做精确减窗。

未知选项和 `TCPOPT_EXP` 中不认识的 magic 会被标记 `saw_unknown = 1`，但不会断连接。这一点很重要：TCP 的向前兼容靠“忽略不认识的选项”，而不是拒绝报文。BPF `sock_ops` 程序也能通过 `bpf_skops_hdr_opt_len()` / `bpf_skops_write_hdr_opt()` 写入自定义首部选项；它们同样占用 40 字节预算，并排在已有选项之后。

<figure>

![TCP 选项的 40 字节预算分配](../../img/linux-net-tcp-option-budget.svg)

</figure>

<p style="text-align: center;">图 2. TCP 选项的 40 字节预算分配：SYN 与 ESTABLISHED 的优先级不同，`tcp_options_write()` 用 NOP 残位把各选项拼成 4 字节对齐。</p>

## Send Path: The 40-Byte Budget Allocator

发送端不是“有选项就写”，而是先由 `tcp_syn_options()`、`tcp_synack_options()` 或 `tcp_established_options()` 算出本次 SKB 要带哪些选项、各占多少字节，再由 `tcp_options_write()` 按线格式落到 `th + 1`。三个函数共享同一个约束：`MAX_TCP_OPTION_SPACE = 40`。

### SYN / SYNACK: Negotiation Is Priority Order

SYN 的预算顺序是固定的：

1. MD5 或 AO（若配置）：先扣长度；MD5 分支直接关闭时间戳。
2. MSS：总是发送，占 4 字节。
3. Timestamp：若系统开关开启，占 12 字节。
4. Window Scale：若系统开关开启，占 4 字节。
5. SACK Permitted：若开启且**没有**时间戳，需要独立占 4 字节；若已带时间戳，它和时间戳共用同一个 32 位字（代码里 `OPTION_SACK_ADVERTISE` 与 `OPTION_TS` 合写为 `SACK_PERM | TS` 的紧凑形态）。
6. Fast Open Cookie、SMC、MPTCP 等：按剩余空间依次尝试，装不下就跳过。
7. AccECN、BPF 首部选项：最后尝试。

```c
static unsigned int tcp_syn_options(struct sock *sk, struct sk_buff *skb,
				struct tcp_out_options *opts,
				struct tcp_key *key)
{
	struct tcp_sock *tp = tcp_sk(sk);
	unsigned int remaining = MAX_TCP_OPTION_SPACE;
	struct tcp_fastopen_request *fastopen = tp->fastopen_req;
	bool timestamps;

	opts->options = 0;

	/* Better than switch (key.type) as it has static branches */
	if (tcp_key_is_md5(key)) {
		timestamps = false;
		opts->options |= OPTION_MD5;
		remaining -= TCPOLEN_MD5SIG_ALIGNED;
	} else {
		timestamps = READ_ONCE(sock_net(sk)->ipv4.sysctl_tcp_timestamps);
		if (tcp_key_is_ao(key)) {
			opts->options |= OPTION_AO;
			remaining -= tcp_ao_len_aligned(key->ao_key);
		}
	}

	/* We always get an MSS option.  The option bytes which will be seen in
	 * normal data packets should timestamps be used, must be in the MSS
	 * advertised.  But we subtract them from tp->mss_cache so that
	 * calculations in tcp_sendmsg are simpler etc.  So account for this
	 * fact here if necessary.  If we don't do this correctly, as a
	 * receiver we won't recognize data packets as being full sized when we
	 * should, and thus we won't abide by the delayed ACK rules correctly.
	 * SACKs don't matter, we never delay an ACK when we have any of those
	 * going out.  */
	opts->mss = tcp_advertise_mss(sk);
	remaining -= TCPOLEN_MSS_ALIGNED;

	if (likely(timestamps)) {
		opts->options |= OPTION_TS;
		opts->tsval = tcp_skb_timestamp_ts(tp->tcp_usec_ts, skb) + tp->tsoffset;
		opts->tsecr = tp->rx_opt.ts_recent;
		remaining -= TCPOLEN_TSTAMP_ALIGNED;
	}
	if (likely(READ_ONCE(sock_net(sk)->ipv4.sysctl_tcp_window_scaling))) {
		opts->ws = tp->rx_opt.rcv_wscale;
		opts->options |= OPTION_WSCALE;
		remaining -= TCPOLEN_WSCALE_ALIGNED;
	}
	if (likely(READ_ONCE(sock_net(sk)->ipv4.sysctl_tcp_sack))) {
		opts->options |= OPTION_SACK_ADVERTISE;
		if (unlikely(!(OPTION_TS & opts->options)))
			remaining -= TCPOLEN_SACKPERM_ALIGNED;
	}

	if (fastopen && fastopen->cookie.len >= 0) {
		u32 need = fastopen->cookie.len;

		need += fastopen->cookie.exp ? TCPOLEN_EXP_FASTOPEN_BASE :
					       TCPOLEN_FASTOPEN_BASE;
		need = (need + 3) & ~3U;  /* Align to 32 bits */
		if (remaining >= need) {
			opts->options |= OPTION_FAST_OPEN_COOKIE;
			opts->fastopen_cookie = &fastopen->cookie;
			remaining -= need;
			tp->syn_fastopen = 1;
			tp->syn_fastopen_exp = fastopen->cookie.exp ? 1 : 0;
		}
	}

	smc_set_option(tp, opts, &remaining);

	if (sk_is_mptcp(sk)) {
		unsigned int size;

		if (mptcp_syn_options(sk, skb, &size, &opts->mptcp)) {
			if (remaining >= size) {
				opts->options |= OPTION_MPTCP;
				remaining -= size;
			}
		}
	}

	/* Simultaneous open SYN/ACK needs AccECN option but not SYN.
	 * It is attempted to negotiate the use of AccECN also on the first
	 * retransmitted SYN, as mentioned in "3.1.4.1. Retransmitted SYNs"
	 * of AccECN draft.
	 */
	if (unlikely((TCP_SKB_CB(skb)->tcp_flags & TCPHDR_ACK) &&
		     tcp_ecn_mode_accecn(tp) &&
		     inet_csk(sk)->icsk_retransmits < 2 &&
		     READ_ONCE(sock_net(sk)->ipv4.sysctl_tcp_ecn_option) &&
		     remaining >= TCPOLEN_ACCECN_BASE)) {
		opts->use_synack_ecn_bytes = 1;
		remaining -= tcp_options_fit_accecn(opts, 0, remaining);
	}

	remaining = bpf_skops_hdr_opt_len(sk, skb, NULL, NULL, 0, opts,
					  remaining);

	return MAX_TCP_OPTION_SPACE - remaining;
}
```

这段代码里最值得记的是 `remaining` 的扣减：每个 `if` 只有 `remaining >= need` 才置位对应 OPTION 位。因此“系统开了时间戳和 SACK”不等于每个 SYN 都一定同时带两者——如果再加上 MD5/AO 或 Fast Open 导致空间不够，后面的选项会被静默丢弃。这也解释了为什么某些安全加固后抓包看不到时间戳：不是内核忘了发，而是 40 字节预算被认证选项吃掉了。

### Established: Timestamp First, SACK Eats the Rest

数据期的预算顺序与 SYN 不同，`tcp_established_options()` 先放“每条数据包都要带”的选项：

1. MD5 / AO（若启用）。
2. Timestamp（若协商开启），固定 12 字节。
3. MPTCP：注释明确 MPTCP 选项优先于 SACK，因为缺少必需的多路径选项会让连接退化回普通 TCP。
4. SACK blocks：按 `tp->rx_opt.num_sacks + dsack` 计算，能放几个放几个，公式是 `(remaining - 4) / 8`，上限受 `TCP_NUM_SACKS` 约束；空间不足时宁可一个 SACK 都不放。
5. AccECN 字段。
6. BPF header options。

```c
static unsigned int tcp_established_options(struct sock *sk, struct sk_buff *skb,
					struct tcp_out_options *opts,
					struct tcp_key *key)
{
	struct tcp_sock *tp = tcp_sk(sk);
	unsigned int size = 0;
	unsigned int eff_sacks;

	opts->options = 0;

	/* Better than switch (key.type) as it has static branches */
	if (tcp_key_is_md5(key)) {
		opts->options |= OPTION_MD5;
		size += TCPOLEN_MD5SIG_ALIGNED;
	} else if (tcp_key_is_ao(key)) {
		opts->options |= OPTION_AO;
		size += tcp_ao_len_aligned(key->ao_key);
	}

	if (likely(tp->rx_opt.tstamp_ok)) {
		opts->options |= OPTION_TS;
		opts->tsval = skb ? tcp_skb_timestamp_ts(tp->tcp_usec_ts, skb) +
				tp->tsoffset : 0;
		opts->tsecr = tp->rx_opt.ts_recent;
		size += TCPOLEN_TSTAMP_ALIGNED;
	}

#if IS_ENABLED(CONFIG_MPTCP)
	/* MPTCP options have precedence over SACK for the limited TCP
	 * option space because a MPTCP connection would be forced to
	 * fall back to regular TCP if a required multipath option is
	 * missing. SACK still gets a chance to use whatever space is
	 * left.
	 */
	if (sk_is_mptcp(sk)) {
		unsigned int remaining = MAX_TCP_OPTION_SPACE - size;
		bool has_ts = opts->options & OPTION_TS;
		int opt_size;

		opts->mptcp.drop_ts = 0;

		opt_size = mptcp_established_options(sk, skb, remaining, has_ts,
						     &opts->mptcp);
		if (opt_size >= 0) {
			opts->options |= OPTION_MPTCP;
			size += opt_size;

			if (opts->mptcp.drop_ts)
				opts->options &= ~OPTION_TS;
		}
	}
#endif

	eff_sacks = tp->rx_opt.num_sacks + tp->rx_opt.dsack;
	if (unlikely(eff_sacks)) {
		const unsigned int remaining = MAX_TCP_OPTION_SPACE - size;
		if (likely(remaining >= TCPOLEN_SACK_BASE_ALIGNED +
					TCPOLEN_SACK_PERBLOCK)) {
			opts->num_sack_blocks =
				min_t(unsigned int, eff_sacks,
				      (remaining - TCPOLEN_SACK_BASE_ALIGNED) /
				      TCPOLEN_SACK_PERBLOCK);

			size += TCPOLEN_SACK_BASE_ALIGNED +
				opts->num_sack_blocks * TCPOLEN_SACK_PERBLOCK;
		} else {
			opts->num_sack_blocks = 0;
		}
	} else {
		opts->num_sack_blocks = 0;
	}

	if (tcp_ecn_mode_accecn(tp)) {
		int ecn_opt = READ_ONCE(sock_net(sk)->ipv4.sysctl_tcp_ecn_option);

		if (ecn_opt && tp->saw_accecn_opt &&
		    (ecn_opt >= TCP_ACCECN_OPTION_PERSIST ||
		     !tcp_accecn_opt_fail_send(tp)) &&
		    (ecn_opt >= TCP_ACCECN_OPTION_FULL || tp->accecn_opt_demand ||
		     tcp_accecn_option_beacon_check(sk))) {
			opts->use_synack_ecn_bytes = 0;
			size += tcp_options_fit_accecn(opts, tp->accecn_minlen,
						       MAX_TCP_OPTION_SPACE - size);
		}
	}

	if (unlikely(BPF_SOCK_OPS_TEST_FLAG(tp,
					    BPF_SOCK_OPS_WRITE_HDR_OPT_CB_FLAG))) {
		unsigned int remaining = MAX_TCP_OPTION_SPACE - size;

		remaining = bpf_skops_hdr_opt_len(sk, skb, NULL, NULL, 0, opts,
						  remaining);

		size = MAX_TCP_OPTION_SPACE - remaining;
	}

	return size;
}


```

一个常被忽略的交互：数据期 SACK 块占用的是本已紧张的 40 字节，而 `tcp_header_len` 会随选项长度增加，反过来影响 MSS 与分段。发大量 SACK 的接收端，实际上让对端每个包的有效载荷空间变小；这也是为什么 `Buffer.md` 里强调“TCP 选项空间成本”是缓冲区账本的一部分。

### Writing the Wire: Packing NOPs Without Wasting Bytes

`tcp_options_write()` 的难点是 4 字节对齐：TCP 选项区长度必须是 4 的倍数，而不同选项长度不同（MSS 4、TS 12 含 2 个 NOP、WS 4、SACK 4+8n、AccECN 可变）。Linux 用两个“残留字节”变量 `leftover_highbyte` / `leftover_lowbyte` 复用对齐用的 NOP 位置：

- 写 TS 时，如果不需要先单独写 SACK Permitted，就先放两个 NOP 组成 4 字节头；
- AccECN 字段不足 4 字节时，把剩余字节放进 `leftover_highbyte/lowbyte`，后面写 SACK_PERM 或 WSCALE 时尝试合并进同一个 32 位字；
- 最终若仍有残留，再补一个含 NOP NOP 的字对齐。

```c
static void tcp_options_write(struct tcphdr *th, struct tcp_sock *tp,
			      const struct tcp_request_sock *tcprsk,
			      struct tcp_out_options *opts,
			      struct tcp_key *key)
{
	u8 leftover_highbyte = TCPOPT_NOP; /* replace 1st NOP if avail */
	u8 leftover_lowbyte = TCPOPT_NOP;  /* replace 2nd NOP in succession */
	__be32 *ptr = (__be32 *)(th + 1);
	u16 options = opts->options;	/* mungable copy */

	if (tcp_key_is_md5(key)) {
		*ptr++ = htonl((TCPOPT_NOP << 24) | (TCPOPT_NOP << 16) |
			       (TCPOPT_MD5SIG << 8) | TCPOLEN_MD5SIG);
		/* overload cookie hash location */
		opts->hash_location = (__u8 *)ptr;
		ptr += 4;
	} else if (tcp_key_is_ao(key)) {
		ptr = process_tcp_ao_options(tp, tcprsk, opts, key, ptr);
	}
	if (unlikely(opts->mss)) {
		*ptr++ = htonl((TCPOPT_MSS << 24) |
			       (TCPOLEN_MSS << 16) |
			       opts->mss);
	}

	if (likely(OPTION_TS & options)) {
		if (unlikely(OPTION_SACK_ADVERTISE & options)) {
			*ptr++ = htonl((TCPOPT_SACK_PERM << 24) |
				       (TCPOLEN_SACK_PERM << 16) |
				       (TCPOPT_TIMESTAMP << 8) |
				       TCPOLEN_TIMESTAMP);
			options &= ~OPTION_SACK_ADVERTISE;
		} else {
			*ptr++ = htonl((TCPOPT_NOP << 24) |
				       (TCPOPT_NOP << 16) |
				       (TCPOPT_TIMESTAMP << 8) |
				       TCPOLEN_TIMESTAMP);
		}
		*ptr++ = htonl(opts->tsval);
		*ptr++ = htonl(opts->tsecr);
	}

	if (OPTION_ACCECN & options) {
		const u32 *ecn_bytes = opts->use_synack_ecn_bytes ?
				       synack_ecn_bytes :
				       tp->received_ecn_bytes;
		const u8 ect0_idx = INET_ECN_ECT_0 - 1;
		const u8 ect1_idx = INET_ECN_ECT_1 - 1;
		const u8 ce_idx = INET_ECN_CE - 1;
		u32 e0b;
		u32 e1b;
		u32 ceb;
		u8 len;

		e0b = ecn_bytes[ect0_idx] + TCP_ACCECN_E0B_INIT_OFFSET;
		e1b = ecn_bytes[ect1_idx] + TCP_ACCECN_E1B_INIT_OFFSET;
		ceb = ecn_bytes[ce_idx] + TCP_ACCECN_CEB_INIT_OFFSET;
		len = TCPOLEN_ACCECN_BASE +
		      opts->num_accecn_fields * TCPOLEN_ACCECN_PERFIELD;

		if (opts->num_accecn_fields == 2) {
			*ptr++ = htonl((TCPOPT_ACCECN1 << 24) | (len << 16) |
				       ((e1b >> 8) & 0xffff));
			*ptr++ = htonl(((e1b & 0xff) << 24) |
				       (ceb & 0xffffff));
		} else if (opts->num_accecn_fields == 1) {
			*ptr++ = htonl((TCPOPT_ACCECN1 << 24) | (len << 16) |
				       ((e1b >> 8) & 0xffff));
			leftover_highbyte = e1b & 0xff;
			leftover_lowbyte = TCPOPT_NOP;
		} else if (opts->num_accecn_fields == 0) {
			leftover_highbyte = TCPOPT_ACCECN1;
			leftover_lowbyte = len;
		} else if (opts->num_accecn_fields == 3) {
			*ptr++ = htonl((TCPOPT_ACCECN1 << 24) | (len << 16) |
				       ((e1b >> 8) & 0xffff));
			*ptr++ = htonl(((e1b & 0xff) << 24) |
				       (ceb & 0xffffff));
			*ptr++ = htonl(((e0b & 0xffffff) << 8) |
				       TCPOPT_NOP);
		}
		if (tp) {
			tp->accecn_minlen = 0;
			tp->accecn_opt_tstamp = tp->tcp_mstamp;
			tp->accecn_opt_sent_w_dsack = tp->rx_opt.dsack;
			if (tp->accecn_opt_demand)
				tp->accecn_opt_demand--;
		}
	} else if (tp) {
		tp->accecn_opt_sent_w_dsack = 0;
	}

	if (unlikely(OPTION_SACK_ADVERTISE & options)) {
		*ptr++ = htonl((leftover_highbyte << 24) |
			       (leftover_lowbyte << 16) |
			       (TCPOPT_SACK_PERM << 8) |
			       TCPOLEN_SACK_PERM);
		leftover_highbyte = TCPOPT_NOP;
		leftover_lowbyte = TCPOPT_NOP;
	}

	if (unlikely(OPTION_WSCALE & options)) {
		u8 highbyte = TCPOPT_NOP;

		/* Do not split the leftover 2-byte to fit into a single
		 * NOP, i.e., replace this NOP only when 1 byte is leftover
		 * within leftover_highbyte.
		 */
		if (unlikely(leftover_highbyte != TCPOPT_NOP &&
			     leftover_lowbyte == TCPOPT_NOP)) {
			highbyte = leftover_highbyte;
			leftover_highbyte = TCPOPT_NOP;
		}
		*ptr++ = htonl((highbyte << 24) |
			       (TCPOPT_WINDOW << 16) |
			       (TCPOLEN_WINDOW << 8) |
			       opts->ws);
	}

	if (unlikely(opts->num_sack_blocks)) {
		struct tcp_sack_block *sp = tp->rx_opt.dsack ?
			tp->duplicate_sack : tp->selective_acks;
		int this_sack;

		*ptr++ = htonl((leftover_highbyte << 24) |
			       (leftover_lowbyte << 16) |
			       (TCPOPT_SACK <<  8) |
			       (TCPOLEN_SACK_BASE + (opts->num_sack_blocks *
						     TCPOLEN_SACK_PERBLOCK)));
		leftover_highbyte = TCPOPT_NOP;
		leftover_lowbyte = TCPOPT_NOP;

		for (this_sack = 0; this_sack < opts->num_sack_blocks;
		     ++this_sack) {
			*ptr++ = htonl(sp[this_sack].start_seq);
			*ptr++ = htonl(sp[this_sack].end_seq);
		}

		tp->rx_opt.dsack = 0;
	} else if (unlikely(leftover_highbyte != TCPOPT_NOP ||
			    leftover_lowbyte != TCPOPT_NOP)) {
		*ptr++ = htonl((leftover_highbyte << 24) |
			       (leftover_lowbyte << 16) |
			       (TCPOPT_NOP << 8) |
			       TCPOPT_NOP);
		leftover_highbyte = TCPOPT_NOP;
		leftover_lowbyte = TCPOPT_NOP;
	}

	if (unlikely(OPTION_FAST_OPEN_COOKIE & options)) {
		struct tcp_fastopen_cookie *foc = opts->fastopen_cookie;
		u8 *p = (u8 *)ptr;
		u32 len; /* Fast Open option length */

		if (foc->exp) {
			len = TCPOLEN_EXP_FASTOPEN_BASE + foc->len;
			*ptr = htonl((TCPOPT_EXP << 24) | (len << 16) |
				     TCPOPT_FASTOPEN_MAGIC);
			p += TCPOLEN_EXP_FASTOPEN_BASE;
		} else {
			len = TCPOLEN_FASTOPEN_BASE + foc->len;
			*p++ = TCPOPT_FASTOPEN;
			*p++ = len;
		}

		memcpy(p, foc->val, foc->len);
		if ((len & 3) == 2) {
			p[foc->len] = TCPOPT_NOP;
			p[foc->len + 1] = TCPOPT_NOP;
		}
		ptr += (len + 3) >> 2;
	}

	smc_options_write(ptr, &options);

	mptcp_options_write(th, ptr, tp, opts);
}
```

阅读这段代码时抓住两条线就够了：`ptr` 始终按 32 位 `__be32 *` 前进，所以每写一个 `*ptr++` 就是 4 字节；`options` 是可变副本，某个选项写完后即使清位也不影响调用方统计的 `tcp_header_size`。最后 `tcp_options_write()` 不修改 `th->doff`，头长是调用方在构造 SKB 时由选项长度和的返回值除以 4 得到的。

## Cross-Subsystem Coupling

选项不是独立模块，它几乎牵动每个 TCP 子系统：

| 选项 / 机制 | 牵动的子系统 | 典型现象 |
| --- | --- | --- |
| MSS | 分段、PMTU、TSO/GSO | `TCP_MAXSEG` 改小但抓包仍看到大包，因为 GRO/TSO 在网卡侧合并 |
| Window Scale | 接收缓冲、流控、零窗口 | `ss -ti` 的 `rcv_space` 与通告窗口对不上，先检查是否 SYN 没协商 wscale |
| Timestamp | RTT、PAWS、重传、`pred_flags` | 关闭时间戳后 RTT 测量改用重传二义性逻辑，PAWS 保护消失 |
| SACK | 重传队列、RACK、DSACK | 对端不回 SACK 时丢包恢复退化到重复 ACK / RTO |
| Fast Open | 握手队列、syncookie、请求队列 | TFO 开启后 SYN 带数据，半连接队列长度与普通握手不同 |
| MD5 / AO | 安全、选项预算、时间戳 | 启用后抓包没有 TS/WS，或 SACK 块数量下降 |
| AccECN | 拥塞控制、ECN、ACK 频率 | 开启后每个 ACK 携带计数，旧对端可能回退到经典 ECN |

### TCP Header Options and the Fast Path

`tcp_rcv_established()` 的快路径依赖 `pred_flags`，而 `pred_flags` 里编码了预期的 TCP 头长度。只要选项组合变化导致头长不等于预测值，快路径就不会命中，包会转入慢路径 `tcp_parse_options()`。因此：

- 正常开启时间戳时，数据包固定 12 字节选项、头长 32 字节，快路径可用；
- 一旦收到 SACK、AccECN、AO 或未知选项，头长变化触发慢路径；
- 关闭时间戳后头长回到 20 字节，快路径仍然可用，但 `pred_flags` 的构造与校验路径不同。

这也是为什么“关闭时间戳省 12 字节”不总是纯粹的性能收益：它同时改变了 RTT 采样、PAWS 和快路径预测的组合。

## Observation and Troubleshooting

排查选项问题，抓包和 `ss` 要配合看：

```bash
# 看已建立连接协商出的 mss、wscale、sack、ts、ecn 等
ss -tio '( dport = :443 or sport = :443 )'

# 只看 SYN / SYNACK 的选项协商
sudo tcpdump -i eth0 -nn -vvv -c 10 'tcp[tcpflags] & (tcp-syn|tcp-ack) != 0'

# 统计 PAWS、SACK、Fast Open 相关计数
nstat -az TcpExtTCPRFC7323PAWS TcpExtTCPDSACKRecv TcpExtTCPFastOpenActive TcpExtTCPFastOpenPassive
```

读 `ss -ti` 时的几个关键列：

- `mss`：当前路径实际使用的 `mss_cache`，不是 SYN 里的 MSS 字段；
- `wscale`：形如 `wscale:7,7`，分别是本端和对端的缩放值；
- `sack_ok` / `sack`：是否协商 SACK，以及发送队列里待发送的 SACK 情况；
- `ts`：是否启用时间戳；
- `ecn`：ECN 协商状态，AccECN 还会体现在 `ecn` 标志与 `getsockopt(TCP_CC_INFO)` 里。

抓包看到 SYN 选项缺失时，先按优先级检查：是不是启用了 MD5/AO 吃掉了空间？是不是系统开关 `net.ipv4.tcp_timestamps` / `tcp_sack` / `tcp_window_scaling` 关闭？是不是对端在 SYNACK 中拒绝了某项，导致已建立连接的实际状态与你预期不一致？记住：**SYN 里出现 ≠ 连接一定启用**，最终状态以 `tcp_sock.rx_opt` 与 `ss -ti` 为准。

## Relationship with Other Notes

- **[Connection_Setup](/docs/CS/OS/Linux/net/TCP/Connection_Setup.md)**：SYN/SYNACK 的构造与选项协商发生在三次握手的哪一步；`request_sock` 如何在 FINAL ACK 后把这些字段复制到 child `tcp_sock`。
- **[Retransmission](/docs/CS/OS/Linux/net/TCP/Retransmission.md)**：时间戳如何提供 RTTM 样本、SACK 记分板怎样参与 RACK/TLP 的丢包判定。
- **[State](/docs/CS/OS/Linux/net/TCP/State.md)**：PAWS、序号校验、RST challenge ACK 在入包状态机中的位置。
- **[Buffer](/docs/CS/OS/Linux/net/TCP/Buffer.md)**：窗口缩放、接收缓冲、选项空间成本对可用载荷与内存账本的影响。
- **[Lookup](/docs/CS/OS/Linux/net/TCP/Lookup.md)**：SO_REUSEPORT、源端口选择与 TIME_WAIT 复用；与选项协商无直接关系，但同属四元组路径的前置知识。

## Links

- [TCP](/docs/CS/OS/Linux/net/TCP/README.md)
- [Buffer](/docs/CS/OS/Linux/net/TCP/Buffer.md)
- [Retransmission](/docs/CS/OS/Linux/net/TCP/Retransmission.md)
- [State](/docs/CS/OS/Linux/net/TCP/State.md)
- [network](/docs/CS/OS/Linux/net/network.md)

## References

- RFC 793: Transmission Control Protocol
- RFC 7323: TCP Extensions for High Performance (Timestamps, Window Scaling, PAWS)
- RFC 2018: TCP Selective Acknowledgment Options
- RFC 7413: TCP Fast Open
- RFC 5925: The TCP Authentication Option
- RFC 9768: TCP Accelerated Exclusive Congestion Notification (AccECN)
- Linux v7.2.7: `net/ipv4/tcp_input.c`, `net/ipv4/tcp_output.c`, `include/net/tcp.h`, `include/linux/tcp.h`
