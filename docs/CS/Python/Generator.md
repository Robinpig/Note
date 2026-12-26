## Introduction

生成器是 Python 里唯一一种**能把执行到一半的函数挂起来、之后接着往下跑**的语言内建机制。把它当成"省内存的列表"是常见误解：列表推导与生成器表达式解决的是两个不同问题——前者把结果物化出来，后者把"计算过程"变成一个可以逐步索取的对象。真正决定行为的是那个被挂起的**帧**：它保存了执行到哪条指令、局部变量是什么、值栈里有什么。

这条机制上有四个年代叠在一起，读旧资料时最容易被绕晕：

| 年代 | PEP | 带来了什么 |
| :-- | :-- | :-- |
| 2001（2.2） | PEP 255 | `yield`，函数变成"可暂停的函数" |
| 2005（2.5） | PEP 342 | `yield` 成为**表达式**，加 `send` / `throw` / `close`，生成器第一次能当协程用 |
| 2009（3.3） | PEP 380 | `yield from`，把委托、异常转发、返回值透传一次说清 |
| 2015–2016（3.5/3.6） | PEP 492 / 525 / 530 | `async def` 与原生协程、异步生成器、异步推导式，协程从生成器里独立出去 |

先校准几处直觉：

- 生成器函数**调用时不执行任何一行函数体**，只返回一个 generator 对象；函数体在第一次 `next()` 才跑到第一个 `yield`
- 生成器只能消费一次。`list(g)` 之后再 `list(g)` 得到空列表，这不是 bug
- `return x` 在生成器里不返回值，而是制造 `StopIteration(x)`；`yield from` 会把这个 `x` 当作表达式的值
- 生成器表达式最左边的那个可迭代对象**立即求值**，其余部分才惰性——`sum(x for x in open(p))` 里的 `open(p)` 在构造表达式时就执行了
- `yield from` 不是免费的语法糖，它比手写 `for` 转发略慢（本机实测每元素多约 3 ns），换来的是异常与返回值的正确透传

## The Iterator Protocol

`for` 循环只认两个方法：`iter(obj)` 得到迭代器，然后反复 `next(it)` 直到 `StopIteration`。协议的全部内容是：

```python
class Countdown:
    def __init__(self, n): self.n = n
    def __iter__(self): return self          # 迭代器返回自己
    def __next__(self):
        if self.n <= 0: raise StopIteration
        self.n -= 1
        return self.n + 1
```

两条容易忽略的细节：`__iter__` 必须返回**迭代器**（有 `__next__` 的对象），容器与迭代器是两个角色，同一个类可以兼任但语义上要分清；`iter()` 对没有 `__iter__` 的对象会退回**序列协议**，用 `__getitem__(0)`、`__getitem__(1)`……一直取到 `IndexError`，这是为兼容 2.x 时代的老类留下的路径，现代代码不要依赖它。

`reversed()` 也类似：优先 `__reversed__`，否则要求对象同时有 `__len__` 与 `__getitem__`。凡"能 for 却不能 reversed"的类，原因基本都在这。

## Generator Functions and Frames

任何函数体里出现 `yield`，这个函数就变成生成器函数。`dis` 能看到差别：普通函数以 `RETURN_VALUE` 结束，生成器函数在 `yield` 处出现 `YIELD_VALUE`，并在入口处多一条 `RETURN_GENERATOR`。

暂停时保存下来的就是帧：指令位置（`f_lasti`）、局部变量表、值栈、以及正在求值的表达式上下文。恢复时从 `RESUME` 继续，而不是从头再来。这一点决定了三件事：

- 生成器帧**一直在堆上**，暂停多久都不影响（普通函数的帧在 3.11 起也可以被分配到堆上，用于异常回溯与内联调用，但常规调用仍走栈）
- 暂停的生成器持有它引用的一切，包括打开的文件、锁、大对象。一个"忘了关"的生成器就是一次资源泄漏
- 帧有大小。本机 3.13.16 实测：`sys.getsizeof(generator)` 176 B、其 `gi_frame` 184 B、生成器表达式对象 192 B——每个活跃生成器都是几百字节起步，开一百万个照样会 OOM

`inspect.getgeneratorstate()` 给出四态之一：`GEN_CREATED`（还没开始）、`GEN_RUNNING`（正在执行）、`GEN_SUSPENDED`（停在 `yield`）、`GEN_CLOSED`（结束或关闭）。排查"这个生成器到底跑没跑"比读代码快。

<div style="text-align: center;">

![生成器帧的四个状态与暂停期间保存的东西](./img/generator-frames.svg)

</div>

<p style="text-align: center;">图 1. 生成器帧的四个状态：读法——左边是状态机（CREATED → RUNNING → SUSPENDED ⇄ RUNNING → CLOSED），右边是暂停那一刻帧里到底存了什么；`close()` 与垃圾回收走的是右下那条虚线，抛 `GeneratorExit` 而不是 `StopIteration`。</p>

## Delegation with yield from

`yield from sub` 的完整语义由 PEP 380 定义，比自己写循环多做了四件事：

```python
def accumulate(sources):
    total = 0
    for src in sources:
        total += yield from src      # 子生成器的 return 值成为这里的值
    return total
```

- 把 `send()` 转给子生成器，`None` 则调 `__next__`
- 把 `throw()` 转给子生成器；子生成器不处理就继续往上抛
- 把 `close()` 转给子生成器
- 子生成器 `return value` 时，`yield from` 表达式的值就是 `value`；若子对象只是普通迭代器，则 `StopIteration` 被吞掉，表达式值为 `None`

代价是真实的。本机实测 100 万元素求和：两层 `yield from` 30.4 ms，手写 `for` 转发 27.1 ms，折合每元素多约 3 ns。这个量级只在超热路径上才值得计较，正确性优先。

`yield from` 还能一次展开嵌套结构（树的遍历、扁平化），但注意它对**字符串和 bytes 是逐元素**展开的——`yield from "abc"` 得到三个字符，这是把"扁平化"写成 bug 的最短路径。

## Generators as Coroutines

`yield` 是表达式之后，生成器就能接收值：

```python
def echo():
    received = None
    while True:
        received = yield received
```

`send(v)` 把 `v` 送到暂停点，成为 `yield` 表达式的值；`next(g)` 等价于 `send(None)`。第一次必须先 `next()` 或 `send(None)`，因为此时还没有暂停点可以接收值，否则 `TypeError`。

`throw(exc)` 在暂停点抛出异常，`close()` 在暂停点抛 `GeneratorExit`。后者有个硬约束：生成器捕获 `GeneratorExit` 后**不允许再 yield**，否则抛 `RuntimeError: generator ignored GeneratorExit`——`close()` 的语义是"保证不再产出"，只允许做清理。

垃圾回收也会调 `close()`：一个被丢弃的生成器在回收时收到 `GeneratorExit`，`finally` 里的清理代码因此会执行。这也是 `with` 块在生成器里"看起来没执行完却清理了"的原因。

`asyncio` 早期的 `@asyncio.coroutine` 与 `yield from` 就是这条路径的产物；PEP 492 之后协程独立成 `async def`，`await` 只能接 awaitable，普通生成器不再是协程。两者如今的交界只有一个地方：**异步生成器**（`async def` 里带 `yield`），它实现 `__aiter__` / `__anext__`，用 `async for` 消费，`aclose()` 代替 `close()`。机制细节见 [Asyncio](/docs/CS/Python/Asyncio.md)。

## Lazy Pipelines and itertools

生成器的价值在于把"数据流"做成可组合的管道，每一段只管一件事：

```python
def read_rows(path):
    with open(path, encoding="utf-8") as f:
        for line in f:
            yield line.rstrip("\n")

def pick(rows, prefix):
    return (r for r in rows if r.startswith(prefix))
```

`itertools` 是这类管道的标准零件，但有三个必须记住的语义：

| 零件 | 语义 | 陷阱 |
| :-- | :-- | :-- |
| `islice(it, n)` | 取前 n 个 | 消耗掉原迭代器，取完即弃 |
| `chain(a, b)` | 顺序拼接 | 惰性，不会先物化 |
| `groupby(it, key)` | 相邻同 key 分组 | **必须先按 key 排序**，否则同一 key 出现多组 |
| `tee(it, n)` | 复制出 n 路 | 内部缓存未消费部分，慢消费者会让内存涨 |
| `cycle` / `repeat` | 无限序列 | 必须配 `islice` 或 break，否则永远不结束 |

`groupby` 那条是最高频的错：它只合并**相邻**元素，不是 SQL 的 `GROUP BY`。

## Generator Expressions and Scope

生成器表达式与列表推导长得像，求值时机完全不同：

```python
rows = (parse(line) for line in open("a.txt"))   # open 在这里就执行了
```

最左边的 `for` 后面的可迭代对象在外层作用域**立即**求值（文件被打开、列表被创建），后面的条件与表达式才惰性。这条规则解释了"为什么我的文件句柄泄漏了"——表达式还没消费，文件已经开着。

作用域上，生成器表达式有自己的帧，循环变量不外泄（Python 3 起列表推导也一样）；但**类体里**的推导式看不到类作用域的名字，要写成显式循环或提到模块级。这与"类体不是闭包"是同一件事，见 [Function](/docs/CS/Python/Function.md)。

## A Worked Pipeline

把"读 → 过滤 → 分批 → 聚合"写成管道，是生成器最典型的用法：

```python
from itertools import islice, groupby

def read_rows(path):
    with open(path, encoding="utf-8") as f:
        for line in f:
            yield line.rstrip("\n")

def batched(it, n):
    while True:
        chunk = list(islice(it, n))
        if not chunk:
            return
        yield chunk

rows = read_rows("access.log")
codes = (r.rsplit(" ", 1)[-1] for r in rows)
for batch in batched(codes, 10_000):
    for code, grp in groupby(sorted(batch)):
        count = sum(1 for _ in grp)
```

三个坑全在这十几行里：`islice` 会**消耗**上游，不能在别处再遍历同一迭代器；分批的终止条件要判 `not chunk`，判 `len(chunk) < n` 会把最后一批丢掉；`groupby` 只合并**相邻**元素，不 `sorted` 就会得到重复的组。整段的内存上界由批大小决定，与文件多大无关——这正是"流式处理"要买的东西。

## Rewriting Recursion

生成器常被当成"递归的替代品"，这是误解：用 `yield from` 写递归，深度等于树高，`RecursionError` 一样会发生，因为每一层都真的压了一个帧。生成器改变的是**谁持有状态**，不是栈上限。

真要解除深度限制，得把递归改成显式栈：

```python
def walk(node):
    stack = [node]
    while stack:
        cur = stack.pop()
        yield cur
        stack.extend(reversed(cur.children))   # reversed 保前序
```

代价是自己管顺序：`pop()` 从尾部取，所以要 `reversed` 压栈才能保持前序；要后序或层序，就得换成双栈或队列。这条改写与"用迭代器代替递归"是两件事，别混。

## Costs and Pitfalls

| 现象 | 根因 | 处理 |
| :-- | :-- | :-- |
| 生成器消费一次就空了 | 生成器是有状态的一次性对象 | 需要多次遍历就物化成 list，或用 `tee` |
| 内存没省下来 | 上游把数据物化了（`sorted`、`list`） | 把物化点找出来，能流式就流式 |
| 文件句柄泄漏 | 生成器表达式里的 `open` 立即执行、生成器未被消费完 | 用 `with` 包住整个消费过程，或写成生成器函数 |
| `groupby` 分组结果重复 | 只合并相邻元素 | 先 `sorted(key=...)` |
| 调试时看不到进度 | 生成器中断点位置与预期不同 | `inspect.getgeneratorstate` 先看状态 |
| 递归生成器爆栈 | 每次递归都套一层 `yield from`，深度等于树高 | 改成显式栈 |

性能上的实测结论（本机 CPython 3.13.16 / Windows，100 万元素求 `x * 2` 之和）：

| 写法 | 时间 | 峰值内存 |
| :-- | :-- | :-- |
| 列表推导再 `sum` | 46.8 ms | 40.44 MB |
| 生成器表达式 + `sum` | 27.6 ms | 0.4 KB |
| `map(lambda)` + `sum` | 39.2 ms | 接近 0 |

生成器在这里既省内存又更快，原因是省掉了 100 万元素的列表分配与回收；但它不是普遍更快——需要随机访问、需要多次遍历、或下游本来就要 list 时，物化一次反而划算。

## Links

- [Python](/docs/CS/Python/Python.md)
- [Data_Model](/docs/CS/Python/Data_Model.md)
- [Asyncio](/docs/CS/Python/Asyncio.md)
- [Function](/docs/CS/Python/Function.md)
- [Bytecode](/docs/CS/Python/Bytecode.md)

## References

- [PEP 255 – Simple Generators](https://peps.python.org/pep-0255/)
- [PEP 342 – Coroutines via Enhanced Generators](https://peps.python.org/pep-0342/)
- [PEP 380 – Syntax for Delegating to a Subgenerator](https://peps.python.org/pep-0380/)
- [PEP 525 – Asynchronous Generators](https://peps.python.org/pep-0525/)
- [Python 文档：生成器与迭代器类型](https://docs.python.org/3/reference/expressions.html#yieldexpr)
- [itertools 文档](https://docs.python.org/3/library/itertools.html)
