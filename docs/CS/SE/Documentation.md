## Introduction

文档工程（Documentation）研究的是**如何让知识在团队中以可维护、可发现、可验证的方式流动**。代码解释"系统现在怎么做"，文档解释"为什么这么做、怎么用、出问题怎么办、当初放弃了什么"——没有后一半，系统只能靠某个老员工的口头记忆运转。

读这一页前先校准四处直觉：

- **文档是协作接口**，不是流程负担。ADR、接口文档、runbook 本质上是把一次沟通的结论固化下来，降低下一次沟通成本。
- **为读者和场景写**。同一份知识，对新人是教程、对熟手是参考、对排障者是 runbook；不分类型的"大文档"往往谁都读不下去。
- **过期的文档比没有文档更糟**。错误文档会让人做出错误决策；文档必须像代码一样有所有者、随变更更新、定期清理。
- **写短、写准、写近**。好文档通常短小、与代码同仓、离被引用的位置近，而不是散落在网盘深处的几百页 Word。

![技术文档的四种类型](./img/docs-taxonomy.svg)

<p>图 1. 技术文档的四种类型：教程、操作指南、解释、参考按读者当下的问题划分，配套 ADR、runbook 与 Docs as Code。</p>

## Documentation Types

Diátaxis 把技术文档按"读者在做什么"分成四类，互相不要混写：

| 类型 | 回答的问题 | 读者状态 | 例子 |
| :-- | :-- | :-- | :-- |
| Tutorial（教程） | 我该怎么一步步学会？ | 学习 / 新手 | 30 分钟跑通第一个服务 |
| How-to（操作指南） | 怎么完成一个具体任务？ | 带着目标行动 | 如何回滚一次发布、如何接入监控 |
| Reference（参考） | 某个参数/接口/错误码是什么意思？ | 查阅 | API 文档、配置项清单、错误码表 |
| Explanation（解释） | 为什么这样设计？背后原理是什么？ | 理解 / 建立心智模型 | 架构决策说明、机制讲解（本库多数页面属于此类） |

判断写得好不好：读者能在**正确类型的文档**里，用最小阅读量解决当下的问题。

## ADR and RFC

- **ADR（Architecture Decision Record）**记录架构决策的来龙去脉，通常一页纸：**背景（Context）**——我们要解决什么问题与约束；**决定（Decision）**——选了什么；**后果（Consequences）**——得到什么、放弃什么、引入了哪些新约束；**状态（Status）**——提议/已采纳/已废弃/被取代。ADR 与代码同仓，评审时一起变更；
- **RFC（Request for Comments）**适合跨团队的大型变更提案：问题陈述、方案对比、影响面、迁移计划、评审结论与时间表；RFC 的价值在评审过程与公开档案；
- 判断标准：**决策将来被质疑时，是否有人需要重新推导一遍？** 如果会，就值得写 ADR；重大不可逆的方向（数据库选型、协议、组织边界）优先写。

## Docs as Code

把文档纳入与代码相同的工程流：

- **格式与位置**：纯文本 Markdown 放仓库（如 `docs/`），支持 diff、评审、分支与版本管理；与代码变更同一个 PR 提交文档更新；
- **自动校验**：CI 检查死链、错误锚点、拼写、代码块语法、图表渲染（本仓库的 `validate_links.py` 即属此类）；
- **发布**：由 CI 自动生成静态站点（如 docsify、VitePress），无需人肉维护目录（Obsidian 双链同时可用）；
- **评审**：文档变更同样走 PR 与 code review，而不是发给某人审核通过后手动上传；
- **可发现性**：统一入口与索引页面，让读者从枢纽页能找到；命名规范、目录结构一致，避免"文档在仓库里但没人找得到"。

## Runbooks and On-call Docs

runbook 是面向值班人员的操作手册，写清楚"症状 → 判断 → 动作 → 验证"：

- **触发条件**：看到哪个告警/指标/报错时应该打开它；
- **影响评估**：先确认影响面、是否在扩散、是否需要升级与拉群（见 [Incident](/docs/CS/SE/Incident.md)）；
- **操作步骤**：每条命令可复制执行、标出预期输出、标注风险与回滚方式；
- **降级与止血**：优先级最高的是恢复用户可用，其次才是定位根因；
- **验证与复盘**：操作后如何确认恢复；演练时更新 runbook（见 [Chaos Engineering](/docs/CS/SE/Chaos_Engineering.md)）。

runbook 要定期在故障演练中校对，不要等真出事才发现命令失效或步骤漏了。

## API Documentation

- **契约即文档**：OpenAPI / Protobuf / JSON Schema 等机器可读契约由代码生成文档，减少手工维护偏差；
- **示例优先**：每个接口给出请求、响应、错误码与常见场景示例；写清幂等性、超时、重试语义与限流限制；
- **版本与变更日志**：新增/弃用/破坏性变更写清楚，弃用附迁移指引与下线时间（见 [Evolution](/docs/CS/SE/Evolution.md)）；
- **访问控制说明**：认证方式、权限范围、错误时的行为。

## Knowledge Continuity

- **总线因子（Bus Factor）**：文档是降低"个人知识单点"的第一道保险；关键模块至少做到"另一名工程师能照着改"；
- **Onboarding 文档**：环境搭建、代码结构、本地运行、调试与提交流程；新人第一周照着做一遍，哪里卡住就改文档；
- **架构图与数据流**：图和正文一起维护，过期图比没图更容易误导人；
- **所有者与过期治理**：每份长期文档有 owner 与最近复核时间；失效文档删除或归档，不留在主路径上误导读者；
- **度量**：不只看文档数量，看被引用情况、搜索命中、新人上手时间与重复提问量。

## Common Pitfalls

| 坑 | 表现 | 正确做法 |
| :-- | :-- | :-- |
| 大而全的百科 | 几千字一页，新人找不到要读哪段 | 按 Diátaxis 拆成教程/指南/参考/解释 |
| 写完即过期 | 设计改了、接口改了，文档没动 | Docs as Code：文档随代码 PR 更新，CI 查链接 |
| 只有口头知识 | 关键流程只有某个人知道 | 关键流程写 runbook/ADR，轮岗与评审 |
| 文档当合规任务 | 为交差写文档，没人读也没人改 | 从读者问题出发，短文档、近代码、可检索 |
| 缺少决策记录 | 半年后重新争论"为什么不用 X" | ADR 记录背景、决定与后果 |
| runbook 不演练 | 真出事时命令失效、路径不对 | 演练中校对，runbook 与代码同版本维护 |

## Links

- [Engineering](/docs/CS/SE/Engineering.md)
- [Incident](/docs/CS/SE/Incident.md)
- [Release](/docs/CS/SE/Release.md)
- [Evolution](/docs/CS/SE/Evolution.md)
- [Architecture](/docs/CS/SE/Architecture.md)
- [Refactoring](/docs/CS/SE/Refactoring.md)

## References

1. [Diátaxis](https://diataxis.fr/)
2. [Architecture Decision Records](https://adr.github.io/)
3. [Write the Docs: Docs as Code](https://www.writethedocs.org/guide/docs-as-code/)
4. [Google Developer Documentation Style Guide](https://developers.google.com/style)