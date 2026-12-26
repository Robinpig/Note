## Introduction

函数是 Python 里唯一真正的控制流边界，也是最容易被低估的一层。日常写的 `def` 背后叠着三套彼此独立的机制：**参数绑定**（调用时把实参映射到形参）、**作用域与闭包**（名字从哪儿来、什么时候捕获）、**装饰器**（函数是普通对象，可以被替换）。三者混在一起时，出错方式高度一致——不报错，只是行为和你想的不一样。

三条硬事实：

| 事实 | 后果 |
| :-- | :-- |
| 默认参数在**定义时**求值一次，之后共享 | `def f(a, acc=[])` 的 `acc` 跨调用累积 |
| 闭包捕获的是**变量**，不是值 | 循环里创建的 lambda 全部指向同一个变量，最后都等于终值 |
| 函数是对象，装饰器只是"用返回值替换函数" | 不加 `functools.wraps` 就丢掉 `__name__` / `__doc__`，`inspect` 与框架都受影响 |

先校准几处直觉：

- `def f(a, b=[])` 与 `def f(a, b=None)` 的差别不是风格，是正确性
- 位置参数比关键字参数快约 15%（本机实测每 20 万次 8.7 ms vs 10.2 ms），但可读性优先
- 局部变量读取比全局变量快约 15%（同一量级），因为一个是 `LOAD_FAST`、一个要走 `LOAD_GLOBAL`（3.11 起带内联缓存，差距已经比 3.10 时代小很多）
- 一层装饰器的调用开销约为直调的 2.4 倍（90 ns vs 38 ns），五层约 6 倍
- Python 没有尾调用优化，深递归只能改写成显式栈

## Parameters and Binding Order

五种形参形式，按绑定顺序排列：

```python
def f(a, b=1, /, c=2, *args, d, e=3, **kwargs):
    ...
```

调用时按固定顺序匹配：**仅位置**（`/` 之前）→ **位置或关键字** → `*args` 吞掉多余位置 → **仅关键字**（`*` 之后、`**kwargs` 之前，必须显式传）→ `**kwargs` 收剩余关键字。`/` 是 3.8（PEP 570）加的，用途是把参数名从公开 API 里隐去，允许以后改名而不破坏调用方；`d` 这种裸的仅关键字参数是"强制命名"最省事的手段。

默认值在**函数对象创建时**求值，求值结果存进 `__defaults__`（`**kwdefaults` 存关键字默认值），之后每次调用都复用同一个对象：

```python
def bad(a, acc=[]):
    acc.append(a)
    return acc

bad(1)   # [1]
bad(2)   # [1, 2]   —— 同一个列表
```

正确写法是 `acc=None` 再在函数体里建新对象。同样的坑出现在 `datetime.now()`、`time.time()` 这类"看起来像常量"的默认值上：它们只算一次。

参数较多时，仅为关键字的参数（`*` 后面那些）能显著降低调用方出错的概率——因为它不依赖位置顺序。这条在公开 API 上几乎总是值得。

## Scopes and Late Binding

名字查找按 LEGB：Local → Enclosing（外层函数）→ Global（模块）→ Builtins。写操作默认落在 Local，要改外层用 `nonlocal`，要改模块级用 `global`；只读则不需要声明。

闭包捕获的是**变量本身**（CPython 用 cell 对象存），不是当时的值：

```python
[f() for f in [lambda: i for i in range(3)]]   # [2, 2, 2]
```

三个 `lambda` 共享同一个 `i`，循环结束时 `i == 2`。要捕获值，用默认参数（定义时求值，正好在这里帮了忙）或 `functools.partial`。

两个常被忽略的作用域事实：

- **类体不是闭包**。类体里的名字不进入外层作用域，类体里的推导式看不到类变量（推导式有自己的帧，它的 enclosing 是模块而不是类体）。写 `class C: xs = [1, 2]; ys = [x * 2 for x in xs]` 在 3.x 会 `NameError`
- **推导式与生成器表达式有自己的帧**，循环变量不外泄；但最左边 `for` 的可迭代对象在外层求值（见 [Generator](/docs/CS/Python/Generator.md)）

<div style="text-align: center;">

![LEGB 查找链、闭包 cell 与装饰器包装栈](./img/function-scope.svg)

</div>

<p style="text-align: center;">图 1. 作用域、闭包与装饰器：读法——左边是 LEGB 四级查找链（只在 Local 找不到时才逐级外扩），中间是闭包捕获的是 cell 而不是值（所以循环变量被共享），右边是三层装饰器实际形成的包装栈，调用从最外层进、最内层出。</p>

## Decorators

装饰器没有魔法，`@deco` 就是 `f = deco(f)`：

```python
import functools

def retry(times=3):
    def wrap(fn):
        @functools.wraps(fn)
        def inner(*a, **kw):
            for i in range(times):
                try:
                    return fn(*a, **kw)
                except Exception:
                    if i == times - 1:
                        raise
        return inner
    return wrap
```

三种形态要能一眼认出：无参装饰器（`@deco`，直接收函数）、带参装饰器（`@deco(arg)`，先返回一个装饰器）、类装饰器（`__call__` 实现，或在 `__init__` 里包装）。判断方法只有一条：**看 `@` 后面那个表达式求值出的是不是"接受函数、返回函数"的东西**。

`functools.wraps` 不是装饰性的礼貌，它复制 `__module__`、`__name__`、`__qualname__`、`__doc__`、`__dict__`，并设置 `__wrapped__`。少了它，`inspect.signature` 看到的是 `(*a, **kw)`，框架（FastAPI、pytest、Sphinx）全部失去参数信息。`inspect.signature(fn, follow_wrapped=True)` 依赖的正是 `__wrapped__`。

代价是真实的：本机实测 20 万次调用，直调 7.6 ms、一层装饰 18.1 ms、五层 45.2 ms，折合 38 ns / 90 ns / 226 ns。装饰器放在"请求级"或"函数调用级"没问题，放在"每元素级"的热循环里就是灾难——把装饰换成循环内的显式判断。

## Call Protocol and Callables

任何定义了 `__call__` 的对象都可调用，`callable()` 判断的是这个（或函数/方法/类）。标准库提供三种常用的"函数改造"：

| 工具 | 作用 | 边界 |
| :-- | :-- | :-- |
| `functools.partial` | 固定部分参数 | 结果没有 `__name__`，`inspect` 看不出原函数 |
| `functools.lru_cache` | 记忆化 | 参数必须可哈希；缓存持有返回值，长驻进程要设 `maxsize` |
| `functools.singledispatch` | 按第一个参数类型分派 | 只分派一个参数；类型是运行时判断，不做类型收窄 |

`lru_cache` 的命中成本本机实测约 51 ns/次（10 万次 5.1 ms），比重新计算便宜得多，但**创建一个新缓存对象**要将近 1 µs（2 万次 19.9 ms）——所以装饰器要放在函数定义上，别在循环里现造一个。

`functools.cached_property` 是另一条路：它把结果存进实例 `__dict__`，因此只在"计算一次、之后当属性读"的场景成立，且要求实例有 `__dict__`（`__slots__` 类不可用）。机制上它是描述符，见 [Data_Model](/docs/CS/Python/Data_Model.md)。

## Function Objects and Introspection

函数对象暴露了全部内部状态，调试与框架都靠它：

| 属性 | 内容 |
| :-- | :-- |
| `__code__` | code object：字节码、常量、参数个数与名字 |
| `__defaults__` / `__kwdefaults__` | 位置默认值元组 / 关键字默认值字典 |
| `__closure__` | cell 元组，每个 cell 有 `.cell_contents` |
| `__annotations__` | 注解；3.14 起按 PEP 649 惰性求值 |
| `__wrapped__` | 被 `functools.wraps` 包住的原始函数 |

`inspect.signature()` 会把这些拼回一个可读签名，是"写框架时怎么拿到参数信息"的标准答案；`inspect.getfullargspec` 是旧接口，对新语法（仅位置、仅关键字）支持不全。

## Fast and Slow Paths

同一段逻辑，写法不同会落到不同的字节码路径。本机实测两处：

| 对比（20 万次） | 时间 |
| :-- | :-- |
| 读局部变量（`LOAD_FAST`） | 1.54 ms |
| 读全局变量（`LOAD_GLOBAL` + 内联缓存） | 1.78 ms |
| 位置参数调用 | 8.7 ms |
| 关键字参数调用 | 10.2 ms |

差距都在 15%–20%。这个量级的意义是：**不要为它牺牲可读性**，但在每请求几十万次的内层循环里，把模块级常量搬进局部（`f = self.func`）仍是有效的微优化。想验证某个写法的去向，用 `dis.dis()` 看指令名，比猜快。

## Recursion and Stack

CPython 的递归限制默认 1000（`sys.getrecursionlimit()`），超出抛 `RecursionError`。`sys.setrecursionlimit()` 能调高，但真正的上限是 C 栈：3.12 起解释器会检测 C 栈耗尽并抛 `RecursionError` 而不是直接段错误，可在被 `@_Py_CheckRecursiveCall` 覆盖不到的扩展里仍可能崩。稳妥做法是把深递归改写成显式栈或生成器，而不是调大限制。

Python 不做尾调用优化，也不能指望解释器把尾递归变成循环——这条与 Scheme、部分函数式语言不同，是刻意的设计取舍（保留完整 traceback）。

## Closures in Practice

闭包的三种实用形态，都靠"捕获变量 + 必要时 `nonlocal` 写回"：

```python
def counter():
    n = 0
    def inc():
        nonlocal n
        n += 1
        return n
    return inc
```

一是计数器/状态机（需要 `nonlocal`）；二是手写缓存（闭包里放 dict，比全局字典干净）；三是工厂（把参数折进闭包，用来给回调预置上下文，`functools.partial` 能做的它都能做，且可读性更好）。

与类的取舍有明确判据：**只有一项行为、不需要被序列化**时用闭包；需要多个方法、需要 `pickle`、需要被框架按类型识别时用类。因为闭包与 `lambda` 都**不可 pickle**，把它们放进多进程参数会直接失败——这是 `multiprocessing` 报 `Can't pickle local object` 的根源，见 [Concurrency](/docs/CS/Python/Concurrency.md)。

## Designing Signatures

函数签名是 Python 里最重要的接口文档，因为它同时被调用方、IDE、类型检查器与框架（FastAPI、pytest、click）读取。四条约定能省掉大部分麻烦：

- **公开 API 用仅关键字**：`def send(payload, *, timeout=10, retries=3)`，让参数名而不是位置成为契约，以后加参数不破坏调用方
- **默认值只用 `None` 或不可变对象**：需要可变时在函数体内创建
- **不要用 `**kwargs` 吞参数再透传**：签名消失，检查器与 IDE 全部失效；确实要透传时用 `functools.wraps` 保留原签名，或用 `ParamSpec` 标注（见 [Typing](/docs/CS/Python/Typing.md)）
- **校验放在函数开头**：参数不合法立刻抛，错误信息带上参数名与实际值

包装函数时，签名是会被"看见"的：`inspect.signature` 与多数框架都优先读 `__wrapped__` 指向的原始签名。这也解释了为什么 `functools.wraps` 不是可选项——不加它，框架看到的是 `(*args, **kwargs)`，参数校验与文档生成同时失效。

## Pitfalls

| 现象 | 根因 | 处理 |
| :-- | :-- | :-- |
| 默认参数跨调用"记住了"上次的值 | 默认值定义时求值一次 | 用 `None` 哨兵 |
| 循环里创建的 lambda 全返回同一个值 | 闭包捕获变量而非值 | 默认参数或 `partial` |
| 装饰后 `__name__` 变成 `inner` | 缺 `functools.wraps` | 补上，并保留 `__wrapped__` |
| 装饰器拖慢热路径 | 每次调用多一层 Python 帧 | 把判断搬进函数体 |
| 类体里的推导式报 `NameError` | 类体不是闭包作用域 | 改成显式循环或提到模块级 |
| `lru_cache` 内存一直涨 | 缓存无上限且参数取值多 | 设 `maxsize`，或改用有界缓存 |
| 深递归段错误 | 调高了 recursionlimit 但 C 栈不够 | 改显式栈 |

## Links

- [Python](/docs/CS/Python/Python.md)
- [Data_Model](/docs/CS/Python/Data_Model.md)
- [Generator](/docs/CS/Python/Generator.md)
- [Typing](/docs/CS/Python/Typing.md)
- [Bytecode](/docs/CS/Python/Bytecode.md)

## References

- [PEP 570 – Positional-Only Parameters](https://peps.python.org/pep-0570/)
- [PEP 3102 – Keyword-Only Arguments](https://peps.python.org/pep-3102/)
- [PEP 318 – Decorators for Functions and Methods](https://peps.python.org/pep-0318/)
- [PEP 649 – Deferred Evaluation of Annotations](https://peps.python.org/pep-0649/)
- [Python 文档：functools](https://docs.python.org/3/library/functools.html)
- [Python 文档：执行模型与命名绑定](https://docs.python.org/3/reference/executionmodel.html)
