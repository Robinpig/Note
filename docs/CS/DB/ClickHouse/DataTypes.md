## Introduction

ClickHouse 的类型系统与"为了压缩和向量化"强绑定：类型不仅约束语义，还决定内存布局、字典编码、比较函数与压缩 codec。选错类型的代价不是"写起来别扭"，而是**查询变慢、内存变大、压缩失效**。

> [!IMPORTANT]
> 基线：ClickHouse 26.8 LTS。

## The Four Decisions

| 决策 | 选项 | 判断依据 |
| :--- | :--- | :--- |
| 要不要允许 NULL | `T` vs `Nullable(T)` | 只有真需要三值逻辑才用 `Nullable` |
| 要不要字典编码 | `String` vs `LowCardinality(String)` | 基数 < 万级、重复率高 |
| 精确还是近似 | `Decimal` vs `Float64` | 金额必须 `Decimal`；统计量可用 `Float64` |
| 时间精度 | `DateTime` vs `DateTime64` | 需要毫秒/微秒才用 64 |

## Nullable Is Expensive

`Nullable(T)` 不是一个标志位，而是额外一列"是否为 NULL"的掩码，并且**所有运算都要处理这个掩码**：

- 每个 `Nullable` 列多一份字节数组，压缩率下降；
- 聚合、比较函数都要走带 NULL 处理的分支，无法直接用最朴素的向量化路径；
- 索引（跳过索引）在 `Nullable` 列上的行为也更弱。

因此工程惯例是：**在写入侧把 NULL 变成默认值加一个 `is_deleted` 之类的标记列**，让主表保持非空。只有在"NULL 与 0 语义确实不同"时才用 `Nullable`。

## LowCardinality

`LowCardinality(String)` 在列内维护字典，实际存的是字典下标：

- 适合：国家、渠道、状态、设备类型这类基数几千以内、重复率极高的列；
- 不适合：`user_id`、`trace_id` 这类高基数列（字典本身会膨胀）；
- 效果：压缩比可提升数倍，过滤与分组因为比较的是整数而下标化，速度明显更快。

`LowCardinality` 也会影响聚合的内存占用：分组键是整数而非字符串，哈希表更小。

## Numbers and Money

- **`Decimal(P, S)`** 是定点数，`P` 为总位数、`S` 为小数位；金额用 `Decimal(18, 4)` 这类固定精度，禁止用 `Float`；
- **`Float32/Float64`** 只用于统计量（均值、分位数中间值），因为二进制浮点无法精确表示 0.1；
- **`Int` 宽度**按取值范围选：`Int8/16/32/64` 的内存与压缩差异在十亿行规模下很可观，不要一律 `Int64`。

## Time

- `Date`（天）、`Date32`（更宽范围）、`DateTime`（秒）、`DateTime64(3)`（毫秒）；
- **时区是列级属性**，`DateTime('Asia/Shanghai')` 与 `DateTime` 在比较与格式化上行为不同，跨时区集群要统一口径；
- 分区与排序键里尽量用**整数化的时间**（如 `toYYYYMM(ts)` 分区、`ts` 直接排序），避免在过滤条件里对列做函数运算导致裁剪失效。

## Composite Types

| 类型 | 用途 | 注意 |
| :--- | :--- | :--- |
| `Array(T)` | 标签、路径、指标列表 | 可以用 `arrayJoin` 展开，但会放大行数 |
| `Map(K, V)` | 稀疏属性 | 比 `Nested` 灵活，但过滤不如独立列快 |
| `Tuple(...)` | 固定结构 | 常用于 `argMax` 之外的组合返回 |
| `Nested` | 结构化的重复字段 | 实际是"多个数组"，长度必须一致 |
| `JSON` | 半结构化 | 新版本已支持真正的 JSON 类型与子列推断，但路径查询仍不如独立列快 |
| `Enum8/16` | 有限枚举 | 存成整数，比字符串省很多 |
| `FixedString(N)` | 定长字节 | 适合哈希值、定长编码，不用于变长文本 |

一条通用判据：**查询里频繁过滤或分组的字段，必须是独立列**；把关键字段塞进 `Map`/`JSON` 里，等于放弃该列的全部裁剪能力。

## Type Conversion Traps

| 陷阱 | 表现 | 处置 |
| :--- | :--- | :--- |
| 字符串时间与 `DateTime` 比较 | 隐式转换，索引失效 | 写入时就用 `DateTime`，别存字符串 |
| `Float` 存金额 | 求和出现 0.30000000000000004 | 改 `Decimal` |
| `Nullable` 参与 join | 内存与耗时上升 | 非空化 + 哨兵值 |
| `Array` 用 `arrayJoin` 再聚合 | 行数放大，结果与预期不符 | 先用 `arraySum` 等数组函数 |
| `JSON` 里过滤 | 无法裁剪，全扫 | 提取成独立列 + 物化列 |

## Links

- [ClickHouse](/docs/CS/DB/ClickHouse/ClickHouse.md)
- [Storage Engine](/docs/CS/DB/ClickHouse/StorageEngine.md)
- [Indexing](/docs/CS/DB/ClickHouse/Indexing.md)

## References

- [ClickHouse Data Types](https://clickhouse.com/docs/sql-reference/data-types)
- [ClickHouse LowCardinality](https://clickhouse.com/docs/sql-reference/data-types/lowcardinality)
