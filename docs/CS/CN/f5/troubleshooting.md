## Introduction

排障的核心不是记命令，而是**建立一条固定的排查顺序**。BIG-IP 的对象模型是引用图，任一环节断裂都会表现为「502 / 连接超时 / 503」这类模糊症状——本页给出一条自上而下、每步都有明确判据的路径。

## Triage Order

```
1. 虚拟服务器活着吗？      → 端口 / VIP / ARP
2. 配置生效了吗？          → show running-config
3. 池里有可用成员吗？      → show ltm stat pool
4. 持久化指向哪？          → show ltm persistence
5. monitor 判定对吗？      → show ltm monitor
6. iRule 改写了吗？        → show ltm rule
7. 源地址对吗？            → SNAT / XFF
8. 上层模块挡了吗？        → ASM / APM / AFM
```

**顺序不能乱**。最常见的错误是直接跳到第 8 步——看到「有 ASM 策略」就去查 WAF，而实际原因可能是第 3 步的池里一个成员都没有。

## Step 1: Network Reachability

```shell
# VIP 是否有 ARP 响应
tcpdump -eni any 'arp and host 10.10.10.100'

# 端口是否可达
nc -zv 10.10.10.100 443
```

**ARP 不通**先查：

- VIP 是不是绑在**浮动 self IP** 上，而该 self IP 在当前设备上不属于 active traffic group；
- 交换机 / 网关的 ARP 表是否还指向旧设备（切过之后没清）；
- 端口 lock-down：self IP 上的 `allow-service` 若不含所需端口，该 IP 上的服务不可达——**云上 BIG-IP 常见**，AWS 文档明确提到 Port Lockdown 必须设为 Allow All。

## Step 2: Configuration

```shell
tmsh show running-config
```

对照对象逐个确认。注意 `tmsh list` **默认只显示非默认值**——要确认某个字段必须用：

```shell
tmsh list ltm pool pool_app all-properties
tmsh list ltm profile ssl profile_client_ssl all-properties
```

**「配置存了但没生效」的三个常见原因**：

1. 对象创建了但**没挂到 virtual server** 上（profile / iRule / policy）；
2. virtual server 的 `destination` 指向的地址**不在本机的 self IP 列表里**；
3. **对象在错误的 partition**（TMOS 的 partition 机制：Common 与自定义 tenant partition 之间不可互见）。

## Step 3: Pool and Members

```shell
tmsh show ltm stat pool pool_app
```

看四件事：

| 检查项 | 异常值 | 含义 |
| :-- | :-- | :-- |
| Members | 0 | 池是空的——配置没保存，或成员加到了别的池 |
| 各 member 的 `State` | `down` | monitor 判定故障 |
| 各 member 的 `Curr Sessions` | 全 0 而流量确实到了 | 流量没进这个池（iRule 改写了去向，或 virtual server 的默认池不是它） |
| `Total Requests` | 长期 0 | virtual server 没指向它 |

> [!NOTE]
> **`down` 与 `forced down` 要分清**：`down` 是 monitor 的判定结论（去查 monitor 日志），`forced down` 是人为干预（去查变更记录）。把人为干预误当成 monitor 误判，是很常见的时间浪费。

## Step 4: Persistence

```shell
tmsh show ltm persistence
tmsh show ltm persistence source_addr
```

**「成员都是 up，但用户报 502」的标准解释**：持久化表里记录指向一个已经 down 的成员。持久化记录**不会因为成员 down 而自动清除**，所以客户端继续被定向到死节点。

处置：

```shell
tmsh delete ltm persistence source_addr 10.1.1.1
```

或等 timeout 到期。根治手段是开启 persistence profile 的 `mirror`（让记录同步到备机）与调整 monitor 阈值。

**另一个经典现象**：持久化 timeout（默认 180s）短于应用会话超时（常见 20–30 分钟），用户「莫名其妙掉登录态」——把 timeout 调到略大于应用超时即可。

## Step 5: Monitor

```shell
tmsh show ltm monitor http monitor_http
```

| 字段 | 检查 |
| :-- | :-- |
| `interval` / `timeout` | 默认 5s / 16s |
| `rise` / `fall` | 默认 3 / 3 → 感知延迟约 15s 起 |
| `Status` | `Ok` / `No Data` / `Down` |

**`No Data` 与 `Down` 含义不同**：`No Data` 通常指监视器配置的目标地址本身不可达（monitor 自己到不了目标），`Down` 指目标可达但响应不满足条件。

**HTTP monitor 的 `send`/`recv` 配错是常见误判源**：配置的 URI 返回 302 而 monitor 期望 200，就会被判 down，尽管应用完全正常。

## Step 6: iRules

```shell
tmsh show ltm rule my_rule
```

iRule 会把流量导向别处。典型误配：

- `HTTP_REQUEST` 里的 `pool` 命令指向了一个**没挂 monitor 的池**；
- `return` 写在了错误位置，中断了本该继续的事件；
- `HTTP::respond` 命中条件太宽，把正常流量劫持了。

**iRule 改写的生效不需要 Save**——这是与其它对象最大的不同，改完立即生效，所以也最容易在生产上误伤。

## Step 7: Source Address

回源时源地址不对会导致后端鉴权失败、白名单不匹配：

```shell
tmsh show ltm virtual vs_https
```

确认 SNAT 模式（`automap` / `snat` / `map` / `none`），以及客户端真实 IP 是否通过 `X-Forwarded-For` 传递。

> [!NOTE]
> **BIG-IP 的 `automap` 在多 VLAN 场景下会使用所有已配置的 self IP**，回源侧看到的源 IP 不唯一。后端若按 IP 做白名单或限流，必须显式配 SNAT pool 固定单个源地址。

## Step 8: Security Modules

| 症状 | 先查 |
| :-- | :-- |
| 403 + Support ID | ASM blocking 模式命中 violation（查 `/var/log/asm`） |
| 403 无 Support ID | APM access policy 拒绝（查 `/var/log/apm` 与 session record） |
| 连接被 reset | AFM 防火墙规则（查 `/var/log/afm`） |
| 只影响 HTTPS 的攻击没被挡 | ASM 没终结 TLS，看到的是密文 |

**ASM 专项检查**：

```shell
tmsh list security policy my_policy
```

看 `enforcement-mode` 是 `transparent` 还是 `blocking`——**transparent 就是不阻断**。

## Step 9: HA and Sync

```shell
tmsh show sys device-group dg_ha
tmsh show sys sync-status
```

| 状态 | 处置 |
| :-- | :-- |
| `Changes Pending` | 执行 `tmsh modify sys device-group dg_ha devices modify { name bigip-a } state sync` |
| `Awaiting Initial Sync` | 查 failover network 连通性与凭据；这是最需要动手的一档 |
| 两台配置不一致 | 检查 `show running-config` 差异，多半是某台有手工改动未被同步 |

## Support Data Collection

需要 F5 支持时，收集以下信息：

| 工具 | 用途 |
| :-- | :-- |
| **QKView** | F5 官方诊断包（`tmsh create sys support qkview`），包含配置、日志、状态 |
| **iHealth** | `tmsh create sys support qkview` 之外的快速体检，定位常见配置错误 |
| **UCS** | `tmsh save sys config ucs backup.ucs`，配置快照 |

```shell
# 生成诊断包
tmsh create sys support qkview

# 导出配置
tmsh save sys config ucs /var/tmp/backup.ucs

# 校验配置
tmsh validate ltm all
```

> [!TIP]
> **`tmsh validate ltm all` 是配置类问题的第一把尺**——它能在不重载的前提下指出对象引用断裂（引用了不存在的 pool / profile 之类）。配置「保存成功但行为异常」时，先跑这个。

## Common Failure Scenarios

### 502 but Pool Looks Healthy

```
1. show ltm stat pool          → 成员真的都 up？
2. show ltm persistence        → 持久化记录指向死成员？→ 删记录
3. show ltm monitor            → monitor 误判（URI 配错）？
4. show ltm rule               → iRule 把流量导去了别处？
```

### 503 No Healthy Upstream

BIG-IP 在池里没有可用成员时返回 **503**（不是 502）。先确认：

- 池是否为空；
- 是否所有成员都被 monitor 判 down；
- persistence 是否把流量全导到 down 成员。

### Login State Loss

```
1. 持久化 timeout 是否 < 应用会话超时？（默认 180s vs 常见 20-30min）
2. match-across-* 是否没开？（HTTP 与 HTTPS 两个 VS 指向同一后端时）
3. OneConnect 是否开着导致落点与 cookie 不一致？
4. 故障切换后持久化表是否为空？（mirror 是否开启）
```

### VIP Not Floating After Failover

```
1. 网关 ARP 表是否还指向旧 MAC？（清 ARP 或启用 MAC masquerade）
2. 云环境是否装了 CFE？云上没有 GARP
3. virtual server 的 destination 是否指向浮动 self IP？
4. traffic group 与 self IP 的绑定是否正确？
```

### Traffic Not Reaching the Expected Pool

```
1. show ltm rule → 有 iRule 改写去向？
2. virtual server 的默认 pool 是不是你以为的那个？
3. FastL4 profile 里配了独立 pool（会覆盖 virtual server 的默认池）？
```

## Links

- [F5 目录枢纽](/docs/CS/CN/f5/f5.md)
- [LTM](/docs/CS/CN/f5/ltm.md)
- [Persistence](/docs/CS/CN/f5/persistence.md)
- [HA](/docs/CS/CN/f5/ha.md)
- [Observability](/docs/CS/CN/f5/observability.md)

## References

1. [BIG-IP LTM Concepts — Local Traffic Manager](https://support.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/ltm-concepts-11-6-0/)
2. [TMSH Reference — ltm profile one-connect](https://clouddocs.f5.com/cli/tmsh-reference/v14/modules/ltm/ltm_profile_one-connect.html)
3. [BIG-IP VE High Availability on AWS](https://clouddocs.f5.com/cloud/public/v1/aws/aws_ha.html)
4. [F5 Cloud Docs — LB::reselect](https://clouddocs.f5.com/api/irules/LB__reselect.html)
