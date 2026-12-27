## Introduction

HBase 的安全是三层叠加：Kerberos 认证、ACL 授权、cell 级可见性标签，外层再加配额与命名空间做多租户。最容易出错的地方不在配置本身，而在**默认值**：2.x 起授权是关闭的，只配了 Kerberos 却不打开授权，等于所有登录用户都是 superuser。

> [!IMPORTANT]
> 基线：HBase 3.0.0 与 2.6.x 双线对照。

![图 1. 三层安全：认证回答"你是谁"、授权回答"能不能读这一列"、可见性回答"这个 cell 该不该看见"，配额与命名空间在更外层。](./img/hbase-security-layers.svg)

## Authentication

- 集群侧启用 `hbase.security.authentication=kerberos`，Master / RegionServer 各用自己的 principal 与 keytab；客户端走 SPNEGO。
- 认证只覆盖 RPC 建连。**长时间运行的作业**不要一直握 keytab：走 delegation token，否则凭据过期会让任务在中途失败，而失败点往往在几十小时的扫描之后。
- 三层里只有认证与"外部身份系统"耦合，另外两层都是 HBase 自己的元数据——所以 Kerberos 通了不代表权限配好了。

## Authorization

授权由 `AccessController` 协处理器实现，权限位是 **R / W / X / C / A**：

| 权限 | 含义 | 常见误判 |
| :--- | :--- | :--- |
| R | 读（get / scan） | 有 R 不代表能看明文，标签仍会过滤 |
| W | 写（put / delete / increment） | `checkAndPut` 需要 R + W，只有 R 一定失败 |
| X | 执行协处理器端点 | 端点调不通时先查 X，R/W 齐全也不会自动获得 |
| C | 建表 / 删表 / 改列族 | 与 DDL 相关，业务角色通常不该持有 |
| A | 管理：改 ACL、split / merge / compact / flush | 权限放大器，能改 ACL 就能给自己授权 |

ACL 元数据存放在 **`hbase:acl`** 表里。它和 `hbase:meta` 一样是"基础设施表"：不可用时授权判定整体退化，可用性等级应当同级对待。授权开关是 `hbase.security.authorization`，**默认 `false`**——这是 2.x 最反直觉的一条默认值。

## Visibility Labels

标签把授权粒度从"表 / 列族 / 列"下沉到"单个 Cell"：写入时给 Cell 打标签（如 `top-secret`），读取时只有持有对应标签授权的用户能看到。三个实现前提：

1. Cell 的标签存进 HFile 的 **per-cell Tags**，因此依赖 v3 格式（见 [HFile](/docs/CS/DB/HBase/HFile.md)）；
2. 需要 `VisibilityController` 协处理器参与读路径过滤，标签表达式在归并阶段求值；
3. 标签只控制"看得见"，不控制"读得到字节"——能直接读 HDFS 文件的人绕过了整个过滤层。

这也是"用标签做脱敏"必须在**写入侧**成立的原因：事后补标签要重写 HFile。

## Quotas and Multi-Tenancy

- 配额默认关闭，开启后按 user / table / namespace 配置 `THROTTLE`，区分 READ 与 WRITE，窗口粒度到 sec / min / hour / day。
- **空间配额**按 namespace / table 限制总量，超限是**拒绝写入**而不是降速——与流量配额的行为不同，排障时要分开看。
- namespace 只是表的分组，本身不提供隔离；真正的租户边界是 ACL + 配额 + （必要时）RS Group 一起配出来的。

## Links

- [HBase](/docs/CS/DB/HBase/HBase.md)
- [HFile](/docs/CS/DB/HBase/HFile.md)
- [Operations](/docs/CS/DB/HBase/Operations.md)

## References

1. [Apache HBase Reference Guide](https://hbase.apache.org/book.html)
2. [Apache HBase Source (branch-3.0)](https://github.com/apache/hbase/tree/branch-3.0)
