## Introduction

F5 的冗余模型由三个概念拼成：**device group（设备组）**管配置同步与角色、**traffic group（流量组）**管浮动地址归属、**failover network** 管心跳。三个概念配错任何一个，VIP 都不会漂，配置也不会同步。这页把它们的语义与配置顺序讲清楚，因为 BIG-IP 的冗余问题排查高度依赖「先看哪一层」。

## Three Concepts

| 概念 | 解决的问题 | 关键属性 |
| :-- | :-- | :-- |
| **Device Group** | 配置同步 + Active/Standby 角色 | 类型：`Sync-Failover` / `Sync-Only` |
| **Traffic Group** | 浮动 self IP / 浮动 virtual address 的归属 | 默认 `traffic-group-1` 跟随 Active 角色 |
| **Failover Network** | 心跳与状态同步的物理通道 | 独立 VLAN，独立 self IP |

## Device Group

**Sync-Failover** 是标准的高可用配置：

```shell
tmsh create sys device-group dg_ha \
    type sync-failover \
    network-failover enabled \
    devices add { bigip-a }
tmsh create sys device-group dg_ha \
    devices add { bigip-b }
```

参数含义：

| 参数 | 说明 |
| :-- | :-- |
| `type sync-failover` | 一主一备，主机故障时备机接管 |
| `network-failover` | 启用后，主机故障时**浮动 IP 随之漂移**（不启用则只同步配置，不漂 IP） |
| `devices` | 成员设备名 |

**Sync-Only** 只同步配置不做故障切换，适合「多台设备共用一份配置但各自独立服务流量」的场景。

### Sync Status

设备组状态是排障第一入口：

| 状态 | 含义 |
| :-- | :-- |
| `In Sync` | 配置一致 |
| `Changes Pending` | 本机有变更未同步到组内其它成员 |
| `Awaiting Initial Sync` | **初次同步未完成**——最常见的「配置不生效」根因 |
| `Awaiting Initial Sync from device X` | 等待指定设备 |
| `Override` | 手工强制接管（override device group config） |

> [!WARNING]
> **设备停在 `Awaiting Initial Sync` 时，主机能转发流量，但配置变更不会同步到备机**。现场表现是「主备配置慢慢分叉」，比直接宕机更危险——因为没有任何告警。常见根因：备机不可达、failover VLAN 不通、凭据不一致。

排障命令：

```shell
tmsh show sys device-group dg_ha
tmsh show sys sync-status
```

## Traffic Group and Floating IP

**浮动 self IP** 绑定在 traffic group 上，而 traffic group 的归属跟随 Active 角色：

```
device group dg_ha
├── bigip-a  (ACTIVE)
│   └── traffic-group-1  ← 持有所有浮动 self IP
└── bigip-b  (STANDBY)
    └── traffic-group-2
```

配置顺序**不能反**：先建 VLAN，再建 self IP，再建冗余关系并同步。反过来做会把半成品配置推到对端，然后两台一起错。

```shell
# 1) 心跳 VLAN（两端 tag 必须一致）
tmsh create net vlan ha-vlan interfaces add { 1.2 { tagged } } tag 4094

# 2) 心跳 self IP：绑定 traffic-group-local-only，永不漂移
tmsh create net self 10.10.99.11/24 \
    vlan /Common/ha-vlan \
    traffic-group /Common/traffic-group-local-only \
    allow-service default

# 3) 业务 VIP：绑定 traffic-group-1，跟着 Active 漂
tmsh create net self 192.168.10.100/24 \
    vlan /Common/external \
    traffic-group /Common/traffic-group-1 \
    allow-service default

# 4) 保存并确认
tmsh save sys config
tmsh list net self
```

> [!NOTE]
> **`traffic-group-local-only` 是整个配置的分水岭**：它表示「这个地址永远待在本机，不参与漂移」，用于心跳地址；而 `traffic-group-1` 表示「属于浮动组，谁 Active 谁持有」。

Failover Peer IP 填的就是对方那台**心跳地址**：对端填本机的 `10.10.99.11`，本机填对端的 `10.10.99.12`。

### How the Float Happens

故障切换时，新 Active 设备对新接管的浮动 IP 发送 **gratuitous ARP（GARP）**，让交换机刷新 ARP 表。

> [!WARNING]
> **GARP 被网络静默忽略是浮动 IP 漂了但业务不通的经典原因**。表现为 VIP 已经漂到备机（新设备上 ARP 正常响应），但客户端/网关的 ARP 表还指向旧 MAC，于是流量黑洞。两种应对：
> 1. 在网关/客户端侧清理 ARP 表；
> 2. **启用 MAC masquerade**——让浮动 IP 连同 MAC 地址一起漂移（Device Management → Traffic Groups 中配置），从根本上绕开 ARP 缓存问题。

## Active-Active

一台 BIG-IP 也可以同时持有多个 traffic group，配合上游 **ECMP** 路由实现多机并行服务：

- 每个设备配一个 active traffic group，各带**不同的浮动 external self IP** 和**不同的浮动 internal self IP**；
- 上游 ECMP 路由器把流量分发到各个浮动 external self IP；
- 某个 traffic group 故障切换到另一台设备时，**该浮动 IP 跟着同一个 traffic group 走**——所以流量仍然落到同一个 traffic group 语义上；
- **浮动 internal self IP 保证回程流量也经过某台 BIG-IP**，配合 SNAT Auto Map 使用。

关键约束：**一个 traffic group 在同一时刻只能在一个设备组成员上 active**。

## Cloud Failover

云环境里没有二层广播，**GARP 无效**。F5 的解法是 **Cloud Failover Extension（CFE）**——一个 iControl LX 扩展，通过云 API 接管次要 IP：

- 需要从 F5 的 GitHub 仓库下载 RPM、上传到 BIG-IP；
- 给云资源打 tag / label；
- POST 一份声明；
- 支持同可用区与跨可用区两种 AWS 场景。

> [!NOTE]
> **云上 BIG-IP 配 HA 失败，根因几乎都在这里**：不装 CFE，云环境里的浮动 IP 就漂不了。CFE 需要额外权限（AWS 上涉及 IAM 与 S3），且 Outposts 场景下即使选了「不将数据存储在 AWS 区域外」也需要区域级 S3 资源。

## Virtual Server Floating

virtual server 本身不漂，**漂的是它依赖的浮动 self IP**。一个 virtual server 绑定的地址里只要有浮动地址，VIP 就随该地址漂移。

配置时 virtual server 的 `destination` 要指向**浮动 self IP**，而不是设备的固定 self IP——这是配错导致「切了但没切」的常见原因。

## Failover Test

主动切换（Force to Standby）：

```shell
tmsh modify sys device-group dg_ha \
    devices modify { name bigip-a } \
    state force-standby
```

或在 GUI 的 Device Management → Traffic Groups 里对某个 traffic group 点 **Force to Standby**（需要点两次确认）。

**切换后必须验证三件事**：

1. VIP 的 ARP 解析是否指向新设备；
2. 持久化记录是否保留（取决于 `mirror` 配置，见 [Persistence](/docs/CS/CN/f5/persistence.md)）；
3. 会话是否中断（连接级状态必然中断，除非用了连接镜像）。

## Links

- [F5 目录枢纽](/docs/CS/CN/f5/f5.md)
- [Persistence](/docs/CS/CN/f5/persistence.md)
- [Troubleshooting](/docs/CS/CN/f5/troubleshooting.md)

## References

1. [BIG-IP System: Clustering with Mirroring using ECMP](https://techdocs.f5.com/content/kb/en-us/products/big-ip_ltm/manuals/product/bigip-system-ecmp-mirrored-clustering-12-1-0/_jcr_content/pdfAttach/download/file.res/BIG-IP_System__Clustering_with_Mirroring_using_ECMP.pdf)
2. [BIG-IP VE High Availability on AWS](https://clouddocs.f5.com/cloud/public/v1/aws/aws_ha.html)
3. [Floating IP the same on HA pair? — F5 DevCentral](https://community.f5.com/discussions/technicalforum/floating-ip-the-same-on-ha-pair/52952/replies/52953)
