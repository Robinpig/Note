## Introduction

序列化在 Python 里从来不是"选个格式"的问题，而是三个问题的叠加：**给谁读**（人还是机器）、**能不能演化**（加字段、改类型、换语言）、**能不能信**（数据来自自己还是来自网络）。三个答案不同，格式就不同，而且没有一个格式能同时拿满分。

标准库给了两个答案，方向正好相反：

| 格式 | 承诺 | 代价 |
| :-- | :-- | :-- |
| `json` | 跨语言、人可读、格式稳定 | 类型贫乏：没有日期、没有二进制、没有元组；大整数交给 JS 会丢精度 |
| `pickle` | 能还原任意 Python 对象，快且紧凑 | 只属于 Python、绑定类路径、**反序列化等于执行代码** |

先校准几处直觉：

- `pickle` 的体积比 `json` 小得多：同一份 1000 条记录（含中文），`json` 83.2 KB，`pickle` 协议 5 只有 35.9 KB（本机实测）
- `json.dumps` 的 `ensure_ascii=True` 会把中文转成 `\uXXXX`，体积从 73.4 KB 涨到 83.2 KB——默认值是给"纯 ASCII 管道"准备的，不是给日志准备的
- `pickle` **不能**序列化 lambda、闭包、局部类、打开的文件、锁；能序列化模块级函数与类实例
- `pickle.loads` 面对不可信输入等价于 `eval`，这条没有"配置更安全的模式"可关，只有"不解"这一个解

## What JSON Actually Maps

`json` 的类型系统只有六种：object、array、string、number、boolean、null。Python 侧的映射规则是固定的，超出这个集合就得自己处理：

| Python | JSON | 回来的类型 |
| :-- | :-- | :-- |
| `dict`（键必须是 str/int/float/bool/None） | object | `dict`，键变 `str` |
| `list` / `tuple` | array | `list`（元组信息丢失） |
| `str` | string | `str` |
| `int` / `float` | number | `int` 或 `float`（`1` 回来是 `int`，`1.0` 回来是 `float`） |
| `True` / `False` / `None` | 字面量 | 原样 |
| `datetime`、`Decimal`、`bytes` | 不支持 | 需 `default=` 自定义 |

三个实际会咬人的点：

- **大整数**：`json` 会把 `2**60` 原样写成数字，但 JavaScript 的 `Number` 只有 53 位有效位，对方解析后值就变了。跨语言传大整数要写成字符串
- **NaN / Infinity**：`json.dumps` 默认 `allow_nan=True`，输出 `NaN`、`Infinity` 这些**非标准**文本，很多解析器会拒收。对外接口应设 `allow_nan=False`
- **键的类型**：`{1: "a"}` 序列化成 `{"1": "a"}`，回来是字符串键；依赖整数键的代码会在往返后失效

`object_hook` / `object_pairs_hook` 是反序列化侧的钩子，用来把 dict 直接变成 dataclass 或做键去重（`object_pairs_hook` 能拿到重复键）。

## JSON in Practice

```python
import json

payload = json.dumps(
    records,
    ensure_ascii=False,       # 中文直出，体积更小
    separators=(",", ":"),    # 去掉空格，日志与网络传输更省
    allow_nan=False,          # 对外接口别输出非标准字面量
    default=str,              # 兜底：datetime 等转字符串
)
```

`default=str` 是最省事的兜底，但它把"忘了处理某类型"变成静默的字符串化，读回来时类型已经变了。生产代码更该显式给一个 `default=` 函数，只处理已知类型，遇到未知类型直接抛错。

性能上，标准库 `json` 是纯 C 加速的（`_json`），1000 条记录 `dumps` 0.58 ms、`loads` 0.52 ms（本机实测）。需要更快时 `orjson`（Rust 实现）通常能快数倍，代价是参数面更窄、对 `str` 键有额外要求——这类替换应该是“测出来是瓶颈”之后再做的事，见 [Performance](/docs/CS/Python/Performance.md)。

## Pickle: Power and the Trust Boundary

`pickle` 的设计目标是"把 Python 对象图原样搬走"，因此它能表达的东西远超数据格式：类实例、循环引用、共享引用（同一对象被两处引用，还原后仍是同一个）。

协议版本决定能力与体积（本机实测，同一份 1000 条记录）：

| 协议 | 体积 | 说明 |
| :-- | :-- | :-- |
| 0 | 62.6 KB | ASCII，兼容极老版本 |
| 1 | 46.0 KB | 二进制，Python 1.x |
| 2 | 43.0 KB | 支持新式类（Python 2.3+） |
| 3 | 43.0 KB | 显式 bytes（Python 3.0+） |
| 4 | 35.9 KB | 大对象与更紧凑的编码（3.4+） |
| 5 | 35.9 KB | 支持 out-of-band 缓冲区（3.8+），Numpy 数组可零拷贝传递 |

默认协议随 Python 版本变化，跨版本交换数据时必须显式写 `protocol=`，否则"升级 Python 后旧文件读不了"迟早发生。

**信任边界**是这一节的重点：`pickle.loads(b)` 会按字节流里的指令去 import 模块、调用可调用对象。攻击者构造一个 `__reduce__` 返回 `(os.system, ("rm -rf /",))` 的类，反序列化时就会执行。三条实践：

- 只解**自己写、自己存**的数据（缓存、进程间传递、模型权重）
- 跨机器或跨信任域传输一律用 `json` / `msgpack` / `protobuf` 这类纯数据格式
- 必须收外部 pickle 时，用独立进程 + 沙箱 + 资源限制，而不是指望"过滤类名"

跨版本脆弱性同样要考虑：`pickle` 存的是"模块名 + 类名 + 状态"，类改名、模块搬家、字段增删都会让旧数据读不回来。所以它适合**短期缓存**，不适合长期归档。

## Object Graphs and Schema Evolution

三件事经常被混在一起：把对象变成 dict、给 dict 定 schema、把 dict 编码成字节。分开做才可控。

```python
from dataclasses import dataclass, asdict

@dataclass
class User:
    id: int
    name: str
    tags: list[str]

payload = asdict(User(1, "张三", ["a"]))   # 递归转换，嵌套 dataclass 也展开
```

`asdict` 是深拷贝式递归，对深层结构有成本；需要"手写更快的序列化"时，显式写 `to_dict()` 反而更快也更清楚该序列化哪些字段。

schema 演化有四条经验规则：**新增字段必须可选**（读旧数据时给默认值）、**不删字段只标废弃**、**不改字段类型**（要改就加新字段名）、**枚举值只增不改语义**。这四条能覆盖绝大多数"上线后旧数据读不了"的事故。

## Choosing a Wire Format

| 场景 | 推荐 | 理由 |
| :-- | :-- | :-- |
| 对外 HTTP API | `json`（或 protobuf） | 跨语言、可读、工具链全 |
| 服务间高频 RPC | protobuf / msgpack | 体积与解析开销更低，有 schema |
| 进程内缓存 / 临时落盘 | `pickle` | 最快、能存任意对象，仅限可信数据 |
| 大数组与数值 | Arrow / `np.save` / `parquet` | 列式与零拷贝，见 [NumPy](/docs/CS/Python/NumPy.md) |
| 日志 | JSON Lines（每行一个对象） | 可流式追加、可 grep、可被采集器逐行解析 |
| 配置文件 | TOML（`tomllib` 只读）/ YAML | 人可写；YAML 要限定 `safe_load` 并警惕隐式类型 |

配置与数据不要共用格式：配置要"人能改、改动可评审"，数据要"机器快、可压缩"。拿 pickle 当配置文件、或拿 YAML 当数据传输格式，都是把两种需求压在一个格式上。

<div style="text-align: center;">

![三种序列化格式在六个维度上的取舍](./img/serialization-tradeoffs.svg)

</div>

<p style="text-align: center;">图 1. json、pickle 与带 schema 的二进制格式在六个维度上的取舍：读法——每行是一个维度，格子里是"谁更优"；右下角那句是全部结论：跨信任域只能用纯数据格式。</p>

## Pitfalls

| 现象 | 根因 | 处理 |
| :-- | :-- | :-- |
| 中文在日志里是 `\u4e2d\u6587` | `ensure_ascii` 默认 True | `ensure_ascii=False` |
| 对方解析后大整数变了 | JSON number 精度只有 53 位 | 大整数写成字符串 |
| 线上解析器拒收响应 | 输出了 `NaN` / `Infinity` | `allow_nan=False` |
| 升级 Python 后旧缓存读不了 | 默认 pickle 协议变了 | 显式 `protocol=` |
| 类改名后旧 pickle 报 `AttributeError` | pickle 存的是模块名与类名 | 长期数据改用纯数据格式 |
| 收外部 pickle 被 RCE | `pickle.loads` 等价执行代码 | 只解可信数据，或用沙箱进程 |
| `tuple` 回来变成 `list` | JSON 没有元组类型 | 反序列化后显式转换 |
| 日期变字符串后再也算不了 | `default=str` 静默吞掉类型 | 显式编解码（ISO 8601） |

## Links

- [Python](/docs/CS/Python/Python.md)
- [Typing](/docs/CS/Python/Typing.md)
- [Text](/docs/CS/Python/Text.md)
- [NumPy](/docs/CS/Python/NumPy.md)
- [Ecosystem](/docs/CS/Python/Ecosystem.md)

## References

- [json 模块文档](https://docs.python.org/3/library/json.html)
- [pickle 模块文档（含安全警告）](https://docs.python.org/3/library/pickle.html)
- [RFC 8259：JSON 数据交换格式](https://www.rfc-editor.org/rfc/rfc8259)
- [tomllib 文档](https://docs.python.org/3/library/tomllib.html)
- [Arrow 列式内存格式](https://arrow.apache.org/docs/format/Columnar.html)
