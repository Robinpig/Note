## Introduction

F5 的自动化接口分三代，工具选型**完全取决于目标设备的代际**——这是最容易选错的地方：拿 Ansible 的 `f5networks.f5_modules` 去驱动 BIG-IP Next，会发现大量模块不适用；用 AS3 去驱动老 TMOS 又要额外确认版本支持。

| 接口 | 形态 | 定位 | 适用设备 |
| :-- | :-- | :-- | :-- |
| **TMSH** | 命令行 | 原生底座，所有接口的共同实现层 | 所有 TMOS |
| **iControl REST** | REST | TMOS 的传统外部 API | TMOS 13.x–17.x |
| **AS3** | 声明式 JSON schema | **BIG-IP Next 的官方外部 API** | TMOS 与 Next 都支持 |
| **FAST** | GUI 模板 | 生成 AS3 声明的可视化途径 | 随 Next CM 部署 |

> [!WARNING]
> **iControl REST 在 BIG-IP Next 上不再是主要外部接口，AS3 取而代之**。AS3 随 Central Manager 一起部署，无需下载安装。常见的运维脚本在 Next 上大面积失效，原因就在这里。

## TMSH

`tmsh` 是 TMOS 的命令行 Shell，语法是 `tmsh <module> <object> <verb> [name] [options]`：

```shell
tmsh list ltm virtual
tmsh list ltm pool all-properties
tmsh create ltm pool pool_app members add { 10.0.0.11:80 }
tmsh modify ltm profile http profile_http rules add { xff proxy-header-insert }
tmsh show running-config
tmsh save sys config
```

模块与常用对象：

| 模块 | 内容 |
| :-- | :-- |
| `ltm` | virtual / pool / node / monitor / profile / rule / persistence / snat / policy |
| `net` | vlan / self / trunk / route |
| `sys` | device-group / traffic-group / file / ucs / software |
| `net` + `sys` 组合 | `tmsh modify net self ... traffic-group ...` |
| `security` | ASM 策略 |
| `apm` | APM 策略 |

**批量与脚本化**：

```shell
# 从文件执行
tmsh -f /var/tmp/change.tmsh

# 只校验不提交
tmsh validate ltm pool pool_app

# 输出为 UCI 风格的完整配置
tmsh list ltm all-properties
```

> [!TIP]
> `tmsh list <module> all-properties` 是**导出全部字段**的唯一可靠方式——`tmsh list` 默认只显示非默认值。排查「某个配置到底设了没」时，必须加 `all-properties`。

## iControl REST

TMOS 上的 REST API，路径形如 `/mgmt/tm/...`：

```bash
# 认证
curl -k -u admin:password \
  https://bigip.example.com/mgmt/tm/sys/version

# 列出 pool
curl -k -u admin:password \
  https://bigip.example.com/mgmt/tm/ltm/pool

# 修改
curl -k -u admin:password -X POST \
  -H 'Content-Type: application/json' \
  -d '{"name":"pool_new","members":[{"name":"10.0.0.13:80"}]}' \
  https://bigip.example.com/mgmt/tm/ltm/pool
```

认证方式：Basic Auth（每次请求）、Token（`POST /mgmt/shared/authn/login` 换取 `X-F5-Auth-Token`，后续请求带 header）。

**iControl REST 的已知问题**：Token 认证在某些版本上有 401 问题（17.0.0.1 修复记录里就有「iControl REST call with token fails with 401 Unauthorized」）。遇到 401 先确认版本与补丁级别，再怀疑网络。

## AS3

**Application Services 3 Extension** 是声明式 JSON schema，是 BIG-IP Next 的官方外部 API。

```json
{
  "class": "Application",
  "action": "deploy",
  "persist": true,
  "declaration": {
    "class": "Application",
    "id": "app_1",
    "definitions": {
      "class": "Pool",
      "id": "pool_app",
      "members": [
        { "servicePort": 80, "serverAddresses": { "addresses": ["10.0.0.11"] } }
      ],
      "monitor": { "class": "HTTP", "interval": 5, "timeout": 16 }
    },
    "defaultPool": "pool_app"
  }
}
```

### Key Traits

| 特性 | 说明 |
| :-- | :-- |
| **声明式** | 描述「要什么」而不是「怎么改」，`action` 取 `deploy` / `undeploy` / `patch` |
| **`persist: true`** | 声明持久化到设备，设备重启后仍在 |
| **幂等** | 重复 deploy 同一份声明结果一致，适合 GitOps |
| **对象引用** | 通过 `id` 互相引用，形成有向无环图 |

**`action` 的三种语义**很关键：`deploy` 是全量替换（声明里没写的对象会被删除），`patch` 是局部更新，`undeploy` 是删除。做 CI/CD 时选错 action 会意外删对象。

### AS3 on TMOS

AS3 也能驱动 TMOS（通过 iControl LX 扩展安装），但**主流用法是 Next 侧统一**。安装 AS3 到 TMOS 需要从 F5 下载 iControl LX 扩展包。

## FAST

**FAST（F5 Automation Templates）** 用 GUI 表单生成 AS3 声明。定位是「让不写 JSON 的人也能做声明式部署」。

典型流程：

```
选模板（HTTP / TCP / 三层应用）
  → 填表（VS 地址、pool 成员、profile）
  → 预览生成的 AS3 JSON
  → 提交到 BIG-IP Next
```

FAST 与 AS3 是**同一套体系的两端**：FAST 产出 AS3，AS3 落地配置。所以 AS3 的 schema 约束（对象命名、引用关系）同样适用于 FAST 生成的模板。

## Ansible

`f5networks.f5_modules` 集合提供 BIG-IP 的 Ansible 模块（**注意它不在 `ansible-core` 里**，需单独安装）：

```bash
ansible-galaxy collection install f5networks.f5_modules
```

```yaml
- name: Configure pool
  f5networks.f5_modules.bigip_ltm_pool:
    name: pool_app
    state: present
    members:
      - name: 10.0.0.11:80
        state: present
    monitor: monitor_http
```

**模块数量庞大**（`bigip_ltm_*` / `bigip_asm_*` / `bigip_apm_*` / `bigip_sys_*` / `bigip_afm_*` …），覆盖了 TMOS 的绝大部分配置面。

> [!NOTE]
> **Ansible 对 BIG-IP TMOS 支持很好，对 BIG-IP Next 支持有限**。社区讨论中明确提到「Ansible 对 BigIP LTM 支持良好，但对 BigIP NEXT LTM 支持还不算到位」，Next 侧的正解是 **FAST / AS3**。这是选型时必须考虑的现实约束。

## Terraform

F5 官方提供 **F5 Terraform Provider**（registry 中的 `f5/f5`），支持 TMOS 与 F5 Distributed Cloud：

| Provider | 覆盖范围 |
| :-- | :-- |
| `f5/f5` (TMOS) | LTM、AFM、ASM、APM、DNS 等资源 |
| `f5/f5` (DCS) | F5 Distributed Cloud 的站点、策略、租户等 |

Terraform 的声明式模型与 AS3 天然契合，因此在 Next 侧也是常见选择。

## Migration Path

从 TMOS 迁到 Next 的自动化改造步骤：

```
1. tmsh save sys config ucs backup.ucs      # 导出 TMOS 配置
2. BIG-IP Next CM 迁移服务上传 UCS           # 解析
3. 转换为 AS3 声明 / FAST 模板               # 转换
4. 逐应用下发到 BIG-IP Next                  # 按应用迁移
5. 校验流量后切换                            # 灰度
```

迁移服务会**自动识别并修复常见迁移问题**（例如 nginx 式的配置残留、profile 引用缺失），并支持按单个应用迁移。TMOS 与 Next 可在同一台 rSeries / VELOS 上并行运行，这是官方推荐的平滑路径。

## Choosing an Interface

| 场景 | 推荐 |
| :-- | :-- |
| 手工排障、一次性修改 | `tmsh` + `show running-config` |
| TMOS 上的批量配置管理 | Ansible `f5networks.f5_modules` |
| TMOS + Next 混合环境 | AS3 / FAST（统一） |
| BIG-IP Next 专属 | AS3（官方 API） |
| 跨云（TMOS + DCS）统一管理 | Terraform `f5/f5` |
| 需要版本化与回滚 | BIG-IP Next（TMOS 无此能力） |

## Links

- [F5 目录枢纽](/docs/CS/CN/f5/f5.md)
- [Observability](/docs/CS/CN/f5/observability.md)
- [LTM](/docs/CS/CN/f5/ltm.md)

## References

1. [BIG-IP Next — Next-Generation Application Services (F5 PDF)](https://www.f5.com/content/dam/f5/corp/global/pdf/company/federal-symposium-2024-track5-f5-next-gen-application-services-with-big-ip-next.pdf)
2. [F5 BIG-IP 17.0.0.1 Release Information](https://techdocs.f5.com/kb/en-us/products/big-ip_ltm/releasenotes/related/relnote-supplement-bigip-17-0-0-1.html)
3. [f5networks.f5_modules — Ansible Documentation](https://docs.ansible.org/ansible/11/collections/f5networks/f5_modules/index.html)
4. [Future F5 versions & automation support — F5 DevCentral](https://devcentral.f5-prod-us.discourse.cloud/t/future-f5-versions-automation-support/75629/1)
