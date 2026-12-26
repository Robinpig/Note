## Introduction

Python 的数值模型有一个不常见的组合：**整数无界、浮点严格遵循 IEEE 754、十进制与有理数各有一个标准库类型，而它们之间可以互相比较、互相 `==`**。这带来极强的表达力，也带来一类最难查的 bug——不报错，只是结果差一点点。

四条硬事实决定了形状：

| 事实 | 后果 |
| :-- | :-- |
| `int` 任意精度，内部按 30 位一组存 | 没有溢出，但大数运算退化成多字操作，代价随位数增长 |
| `float` 是 binary64（53 位有效位） | `0.1` 无法精确表示；`2**53+1` 转成 float 会丢 1；比较要用容差 |
| `Decimal` 是十进制浮点，受上下文精度约束 | 金额计算可预期，但性能差一个数量级，且 `Decimal(0.1)` 会把二进制误差带进来 |
| `bool` 是 `int` 子类 | `True + True == 2`；用它当标志位混进数值运算不会报错 |

先校准几处直觉：

- `0.1 + 0.2 != 0.3`，`repr` 是 `0.30000000000000004`
- 但 `sum([0.1] * 10)` 在 3.12 之后等于 **1.0**，而自己写循环 `t += 0.1` 十次得到 `0.9999999999999999`——`sum()` 对 float 用了补偿求和
- `round()` 是**银行家舍入**：`round(0.5) == 0`、`round(1.5) == 2`、`round(2.5) == 2`
- `round(2.675, 2) == 2.67`，因为 `2.675` 存下来比 2.675 略小；这不是 `round` 的 bug
- `-7 // 2 == -4`、`-7 % 2 == 1`：Python 用 floor 语义，与 C 的截断语义相反
- `1 == 1.0 == Decimal('1') == Fraction(1)` 全为真，且四者 `hash` 相同

## The Numeric Tower

标准库用 `numbers` 模块把数值能力做成一棵抽象塔：`Complex` → `Real` → `Rational` → `Integral`。`int`、`float`、`Decimal`、`Fraction` 分别注册在合适的位置，`bool` 也注册成 `Integral`（所以 `isinstance(True, numbers.Integral)` 为真）。

这棵塔的实际用途只有一个：写"接受任意实数"的接口时用 `numbers.Real` 做判断，而不是枚举具体类型。别指望它统一行为——`Decimal` 不是 `Real` 的子类（它不满足与 float 混算的封闭性），`float` 与 `Fraction` 混算时结果退回 `float`。

跨类型相等是刻意的设计：`1 == 1.0 == Decimal('1') == Fraction(1, 1)`，且 `hash` 一致，因此它们在 `set` / `dict` 里是同一个键。这条规则让"数值当字典键"的代码能工作，但也意味着 `{1: 'a'}[1.0]` 拿得到 `'a'`。

## Integers Are Unbounded

`int` 内部是符号 + 若干 30 位的 digit（`PyLong_SHIFT = 30`，64 位平台上）。所以：位宽不设上限，内存随之增长。

```python
n = 2 ** 10000
n.bit_length()   # 10001
sys.getsizeof(n) # 1360 字节（本机实测）
```

代价有两处。一是运算复杂度：小整数是一条机器指令，上千位就退化成多字乘除，`n * n` 的开销随位数平方级上升（大数乘法有 Karatsuba 之类的优化，但量级仍在）。二是**字符串转换**：十进制 ↔ `int` 的转换是平方级的，因此 3.11 起加了硬限制——默认超过 4300 位数字就抛 `ValueError`，可用 `sys.set_int_max_str_digits()` 调整。本机实测：`int('1' * 4400)` 直接报 `Exceeds the limit (4300 digits) for integer string conversion`。这是为 CVE-2020-10735 加的护栏，不是 bug。

实践含义：哈希、计数、索引尽管用 `int`；一旦涉及上千位的幂、阶乘、大素数，先估一下耗时，别在请求路径上做。

## Floating Point Is IEEE 754

`float` 就是 C 的 `double`：1 位符号 + 11 位指数 + 52 位尾数，有效精度 53 位（约 15–17 位十进制）。三个必须记住的边界：

```python
2 ** 53 + 1 == 2 ** 53            # False：int 精确
float(2 ** 53 + 1)                # 9007199254740992.0：舍掉了那个 1
1e308 * 10                        # inf
float('nan') == float('nan')      # False
```

`repr(float)` 用的是"最短可往返"表示（Naoki Shibata / David Gay 那套算法，CPython 用 `_Py_dg_dtoa`），所以 `repr(0.1)` 是 `'0.1'` 而不是一长串 0.1000000000000000055…——**打印好看不代表存得精确**。要看到真实值，用 `Decimal(0.1)`：

```python
Decimal(0.1)
# Decimal('0.1000000000000000055511151231257827021181583404541015625')
```

比较浮点只有两条正路：整数化（放大到最小单位用 `int`）或 `math.isclose(a, b, rel_tol=..., abs_tol=...)`。后者默认 `rel_tol=1e-09`，对"接近 0"的值必须同时给 `abs_tol`，否则永远为假。

## Rounding

`round()` 与 `format` 的 `:.Nf` 都遵守"舍入到最近、平局取偶"（round-half-to-even）。这不是 Python 的怪癖，而是 IEEE 754 的默认舍入模式：

```python
round(0.5), round(1.5), round(2.5)   # (0, 2, 2)
round(2.675, 2)                      # 2.67，因为 2.675 实际略小于 2.675
```

第二条是最经典的"看起来错了"：`2.675` 的二进制表示是 `2.674999999999999822…`，舍到两位自然是 `2.67`。要做"人类直觉"的四舍五入，用 `Decimal`：

```python
Decimal("2.675").quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)   # 2.68
```

注意 `round()` 传两个参数时返回的是同类型（`round(2.675, 2)` 返回 `float`），传一个参数返回 `int`；对 `Decimal` 用 `round()` 会走上下文舍入模式，但不要依赖它的默认值，显式 `quantize` 更清楚。

## Decimal

`Decimal` 是十进制浮点：精度、舍入模式、异常策略都由上下文控制，默认精度 28 位、舍入 `ROUND_HALF_EVEN`。它解决的问题是"十进制小数在十进制语义下精确"，代价是慢。

三条纪律：

- **构造必须用字符串**：`Decimal(0.1)` 会把二进制误差原样带进来，`Decimal("0.1")` 才是你要的
- 结果保留有效位数：`Decimal("1.10") * Decimal("1.10")` 得 `Decimal('1.2100')`，四个有效数字带两位尾零——金额场景这正好，科学计算场景要 `normalize()`
- 上下文是线程局部的全局状态：`getcontext().prec = 50` 会影响整个线程，库代码不要改全局上下文，用 `localcontext()` 包住

什么时候必须用它：金额、税率、任何"人类用十进制写下来、必须逐位对得上"的量。什么时候不该用：性能敏感的数值循环、与 `float` 混算（会抛 `TypeError`，需要显式转换）。

## Fraction

`Fraction` 是有理数，精确到分子分母，运算后自动约分：

```python
Fraction(1, 3) * 3          # Fraction(1, 1)，精确
Fraction("0.1") + Fraction("0.2")   # Fraction(3, 10)
```

它能消除误差，但分母会膨胀：连加 1000 个不同分母的分数，分子分母会变成上千位整数，运算退化成大数运算。适合做"精确比例、概率、单位换算"这类小规模计算，不适合当通用数值类型。

## Summation and Precision

浮点累加的误差随元素数增长，因为每一步都舍入一次。三条对策：

| 手段 | 说明 |
| :-- | :-- |
| `sum()`（3.12+） | 对 float 自动用 Neumaier 补偿求和，精度显著改善 |
| `math.fsum()` | 全精度求和，代价更高，任何时候都准 |
| 排序后相加 | 按绝对值从小到大累加，减少大数吃小数 |

本机实测最能说明问题的对照：

```python
sum([0.1] * 10)                 # 1.0        —— 补偿求和
t = 0.0
for _ in range(10): t += 0.1
t                               # 0.9999999999999999  —— 朴素累加
```

同一批数据、同一台机器，只因为累加方式不同就差了 1 ulp。这也解释了为什么"旧代码在 3.11 上算出来的和与 3.12 不同"——`sum()` 的行为变了（变准了）。

## Division and Modulo Signs

Python 的 `//` 与 `%` 是 floor 语义，与 C、Java、Go 的截断语义不同：

| 表达式 | Python | C 系语言 |
| :-- | :-- | :-- |
| `-7 // 2` | `-4` | `-3` |
| `-7 % 2` | `1` | `-1` |
| `divmod(-7, 2)` | `(-4, 1)` | `(-3, -1)` |

floor 语义保证 `a == (a // b) * b + a % b` 恒成立、且 `a % b` 的符号跟 `b` 一致，这对"按周期分组""环形缓冲区索引"更友好；但把 C/Go 的取模代码直译过来时，负数场景会静默出错。

真除法 `/` 永远返回 `float`（`-7 / 2 == -3.5`），要整数除法用 `//`；`int(a / b)` 是错的写法——大整数会先丢精度再截断。

## Performance

本机实测（CPython 3.13.16 / Windows）：

| 运算 | 单次成本 |
| :-- | :-- |
| `float` 加法（20 万次 1.6 ms） | 约 8 ns |
| `Decimal` 加法（20 万次 8.0 ms） | 约 40 ns |
| `Fraction` 加法（2 万次 8.1 ms） | 约 405 ns |
| `2 ** 10000` 的表示 | 1360 字节 |

`Decimal` 约是 `float` 的 5 倍，`Fraction` 约 50 倍。这个比例说明选型顺序：默认 `float`，需要十进制语义用 `Decimal`，需要精确比值用 `Fraction`，并把这些类型挡在热循环之外。

<div style="text-align: center;">

![四种数值类型的表示域与误差来源](./img/numeric-domains.svg)

</div>

<p style="text-align: center;">图 1. 四种数值类型的表示域与误差：读法——从下往上是数值塔（Integral → Rational → Real → Complex），横向是"能否精确表示 0.1"与"能否精确表示 1/3"这两把尺子；右下角标出每种类型的误差来源，`Decimal` 的误差来自精度设置而不是二进制。</p>

## Converting Between Domains

四种类型之间的转换**几乎都不报错**，这是最危险的地方——错的是精度，不是类型：

| 转换 | 行为 |
| :-- | :-- |
| `int` → `float` | 超过 53 位就舍入；`float(2**53 + 1)` 得 `9007199254740992.0`；极大整数会 `OverflowError` |
| `float` → `int` | `int()` 向零截断，`math.floor` 向下，`math.ceil` 向上，`math.trunc` 向零 |
| `float` → `Decimal` | `Decimal.from_float(0.1)` 给出完整的二进制值 `0.1000000000000000055511151231257827021181583404541015625` |
| `float` → `Fraction` | `Fraction.from_float(0.1)` 得 `3602879701896397/36028797018963968`，精确还原那个二进制值 |
| `Decimal` → `float` | 能表示就舍入，超出范围抛 `OverflowError` |

`Fraction.from_float()` 的结果最能说明问题：它没有"修好" 0.1，而是把 `float` 里那个真实值原样搬了过来。要得到十进制的 1/10，必须从字符串构造：`Fraction("0.1")`。

`//` 对 `float` 同样走 floor：`7 // 2.0 == 3.0`、`-3.7 // 1 == -4.0`，而 `math.trunc(-3.7) == -3`。同一个"取整"在三种写法里有三种语义，跨语言移植时逐个核。

## Numbers as Dict Keys

数值当字典键依赖"相等且同 hash"这一条契约，数值塔保证它跨类型成立：

```python
{1: "a"}[1.0]                 # 'a'
{1: "a"}[Decimal("1.0")]      # 'a'
hash(-0.0) == hash(0.0)       # True，所以 -0.0 与 0.0 是同一个键
{True: "a"}[1]                # 'a' —— bool 是 int 子类
```

最后一条是实际会踩的：用 `True`/`False` 当键、又用 `1`/`0` 去查，行为"对"但语义错。要区分就用 `Enum` 或字符串键。

`nan` 是唯一的例外：它不等于自身，所以用另一个 `nan` 对象查不到（`KeyError`），但用**同一个对象**能查到——字典查找先比 identity 再比相等。这也是为什么 `nan` 出现在数据里时，去重与分组都需要显式处理。

## Pitfalls

| 现象 | 根因 | 处理 |
| :-- | :-- | :-- |
| `0.1 + 0.2 != 0.3` | 二进制浮点无法精确表示十进制小数 | 整数化或 `isclose` |
| 累加结果与旧版本不一致 | 3.12 起 `sum()` 改为补偿求和 | 需要逐位复现旧结果就自己写循环 |
| `round(2.675, 2)` 得 2.67 | 存储值略小于字面值 | 用 `Decimal` + `quantize` |
| 金额算出一堆尾数 | 用了 `float` | 全程 `Decimal`，构造用字符串 |
| `Decimal(0.1)` 精度莫名变长 | 从 float 构造带入了二进制误差 | 从字符串构造 |
| `-7 % 2` 结果与 Go 不一致 | floor 语义 vs 截断语义 | 跨语言移植时显式调整 |
| 大整数转字符串卡住 | 十进制转换平方级，4300 位限制 | 用十六进制/`int.to_bytes`，或调高限制 |
| `int(x / y)` 结果偏小 | 先转 float 丢精度 | 用 `//` 或 `math.floor` |

## Links

- [Python](/docs/CS/Python/Python.md)
- [Text](/docs/CS/Python/Text.md)
- [Data_Model](/docs/CS/Python/Data_Model.md)
- [NumPy](/docs/CS/Python/NumPy.md)
- [Bytecode](/docs/CS/Python/Bytecode.md)

## References

- [Python 文档：数值类型](https://docs.python.org/3/library/stdtypes.html#numeric-types-int-float-complex)
- [Python 文档：decimal 模块](https://docs.python.org/3/library/decimal.html)
- [Python 文档：fractions 模块](https://docs.python.org/3/library/fractions.html)
- [Python 文档：浮点运算的问题与限制](https://docs.python.org/3/tutorial/floatingpoint.html)
- [IEEE 754-2019 标准概览](https://standards.ieee.org/ieee/754/6210/)
- [CVE-2020-10735 与整数字符串转换限制](https://docs.python.org/3/library/sys.html#sys.set_int_max_str_digits)
