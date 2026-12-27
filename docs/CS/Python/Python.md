## Introduction

[Python](https://www.python.org/) 是一门**语言层几乎不藏机制、但行为全由解释器决定**的语言。它同时是三样东西：一份语言规范、一台 CPython 虚拟机、一个以 PyPI 为中心的生态。三者的节奏并不同步——语言规范由 PEP 推进，虚拟机按年度 minor + 六周 patch 发布，生态各自演化。谈"Python 的行为"时先分清说的是哪一样，是本子树反复要用的一条纪律。

这里的组织顺序不是"语法 → 标准库 → 框架"的教程顺序，而是**按解释器决定行为上限的程度**排列。原因是一条约束：**动态类型 + 字节码解释执行 + 默认构建带全局解释器锁**。下面每条设计选择，都是对这个约束的回答：

| 设计 | 带来的直接后果 |
| :-- | :-- |
| 源码编译成字节码，由求值循环解释 | 启动快、跨平台免费；单核上限由解释器而非硬件决定 |
| 每个对象带引用计数头 | 释放时机可预期；循环引用要靠分代 GC 兜底 |
| 默认构建持有 GIL | 线程解决 I/O 并发、不解决 CPU 并行；并行要么换进程，要么换 free-threaded 构建 |
| 属性访问一律经过类型上的描述符协议 | 语法糖几乎全是特殊方法调度：`a + b`、`for`、`with`、`a.b` 都能被类型改写 |
| 导入即执行，模块对象缓存在 `sys.modules` | "第一次 import 有副作用"是设计而非意外；循环导入与首导入并发都由此而来 |
| 打包以"环境 / 声明 / 解析"三分为前提 | 同一份代码在不同环境跑出不同结果，只有锁文件能划出可复现边界 |
| 解释器状态是进程内全局的 | 进程是隔离的最小单位；想在同一进程里隔离，只能上多解释器或 free-threaded 构建 |

读之前先校准几处直觉，每条在下文或专题页里都有出处：

- **当前稳定线是 3.15**（3.15.0 于 2026-10 发布，最新 patch 3.15.3）；3.14 与 3.13 仍在维护线上，而网上多数"最佳实践"仍按 3.12 之前的口径写——版本对不上时先怀疑资料，不要先怀疑现象
- 3.15 起 `open()` 的默认编码是 **UTF-8**（PEP 686），不再随 locale 变化——这一步让"Windows 上读中文文件报 `UnicodeDecodeError`"成为历史
- `del x` 不是"释放内存"，它只是解绑名字；对象在引用计数归零那一刻才释放，而释放的页不一定还给操作系统
- GIL 的切换粒度只决定**公平性**，不决定并行度；`sys.getswitchinterval()` 的默认值是 5 ms，调小只会让线程切换更频繁
- 线程数不等于核数，`ThreadPoolExecutor(max_workers=32)` 在 CPU 密集任务上不会变快
- `asyncio.sleep(0)` 会让出一次事件循环，`time.sleep(0)` 不会；两者都不是"休息一下"
- 注解在运行时**不改变行为**，`int` 写错也不会在调用时抛错——除非有人显式去读 `__annotations__`
- free-threaded 构建自 3.14 起是官方支持的对象（PEP 779），但它**不是默认构建**，装它要显式选 `t` 版本

## Source Baseline

本子树的结论按下面的口径取证，后文不再逐段重复：

- **语言与库行为**以官方文档 3.15 与 CPython 的 `3.15` 分支源码为准；机制性表述必须能落到具体 PEP、release notes 或源码文件上
- **本仓没有随仓携带 CPython 源码树**。这一点与 Tomcat、Netty 那类"本地源码树即唯一基线"的子树不同：Python 的引证粒度是"文档条目 + PEP 编号 + 源码文件路径"，正文不写行号，也不假装有本地树可断点
- **性能与行为数字**一律标注环境。本机 Windows 侧的解释器是 CPython **3.13.16**，Mac 侧的实测另在篇内注明版本；凡属 3.14 / 3.15 专属数字（JIT 提升幅度、增量 GC 回滚等），取自 release notes 并标明"未在本机复核"
- **子册的写入基线不统一**：多数篇以 3.13–3.14 为基线写成，3.15 的增量集中在 [Version Changes](#version-changes) 与本节的注记里。引用"最新版本行为"之前先核版本，遇到与旧文冲突以 release notes 为准

改这套笔记时，先改这里，再回头核每一篇里押在版本上的具体句子——尤其是 [Memory](/docs/CS/Python/Memory.md) 的增量 GC、[Typing](/docs/CS/Python/Typing.md) 的注解求值、[Bytecode](/docs/CS/Python/Bytecode.md) 的 JIT 与尾调用解释器，这三处是版本漂移最频繁的地方。

## Mental Model

理解 Python 的行为，只需要记住一条路径：**源码文本 → 字节码 → 求值循环 → 对象与堆 → 系统边界**。每一层都有一类"只能在这一层解释"的现象：语法糖的语义在第一层定死，导入与缓存发生在第二层，单核快慢由第三层决定，内存涨落由第四层决定，能不能并行由第五层决定。

| 层 | 里面是什么 | 谁决定它的行为 | 归属篇 |
| :-- | :-- | :-- | :-- |
| ① 语法与协议 | AST、特殊方法、描述符、MRO、参数绑定与闭包 | 类型上的 `__xxx__`，以及定义时与调用时的分界 | [Data_Model](/docs/CS/Python/Data_Model.md) / [Function](/docs/CS/Python/Function.md) |
| ② 字节码与导入 | code object、`.pyc`、`sys.path`、`sys.modules`、生成器帧 | 编译器、导入系统、缓存校验策略 | [Bytecode](/docs/CS/Python/Bytecode.md) / [Import](/docs/CS/Python/Import.md) / [Generator](/docs/CS/Python/Generator.md) |
| ③ 求值循环 | 字节码分发、特化指令、自适应、实验性 JIT | 解释器构建方式（编译器、是否开 JIT） | [Bytecode](/docs/CS/Python/Bytecode.md) / [Performance](/docs/CS/Python/Performance.md) |
| ④ 对象与堆 | 引用计数头、pymalloc 分层、分代 GC | 分配与释放的时机、循环检测 | [Memory](/docs/CS/Python/Memory.md) |
| ⑤ 系统边界 | GIL、线程、`epoll`/`kqueue`、信号 | 全局锁与内核就绪通知 | [GIL](/docs/CS/Python/GIL.md) / [Concurrency](/docs/CS/Python/Concurrency.md) / [Asyncio](/docs/CS/Python/Asyncio.md) |

<div style="text-align: center;">

![一台 CPython 解释器的五层与各层归属篇目](./img/python-hub-layers.svg)

</div>

<p style="text-align: center;">图 1. 一台 CPython 解释器的五层：读法——自上而下是源码走到内核的路径，右列是每层出问题时的归属篇目；谈"慢"先定位到 ③ 还是 ⑤，谈"内存不降"直接看 ④。</p>

这张图还有一个用法：**判断一个问题值不值得深挖**。现象落在 ①，答案通常在类型定义里，读源码不如读 PEP；落在 ⑤，答案往往与语言无关，跟操作系统和并发模型有关。真正需要读 CPython 源码的，集中在 ②③④ 三层。

## Quick Start

本机不装"系统 Python"是唯一的硬建议：发行版或安装包自带的解释器绑着包管理器和系统脚本，动它会连带毁掉系统工具。其余部分交给 [uv](/docs/CS/Python/uv.md)：

```shell
uv python install 3.13 3.14 3.15      # 多版本并存，互不覆盖
uv init demo && cd demo               # 生成 pyproject.toml 与 .venv
uv add requests numpy                 # 声明 + 解析 + 装进项目环境，一次完成
uv run python -X importtime -c "import numpy"   # 在项目环境里跑，顺带看导入耗时
uv sync --locked                      # 按 uv.lock 精确复现别人的环境
```

需要在国内网络下拉包时，给 uv 或 pip 指定镜像（pip 的写法在 [Packaging](/docs/CS/Python/Packaging.md) 里有对照）：

```shell
uv add numpy --default-index https://pypi.tuna.tsinghua.edu.cn/simple
pip3 install numpy -i https://pypi.tuna.tsinghua.edu.cn/simple
```

科学计算栈、需要连原生依赖（CUDA、MKL、非 Python 的二进制库）一起管时换 [conda](/docs/CS/Python/conda.md)；两套工具的分工与混用风险见 [Packaging](/docs/CS/Python/Packaging.md) 的"Which Tool for Which Job"。交互式开发用 [Jupyter](/docs/CS/Python/Jupyter.md)——注意 notebook 的内核必须是项目自己的 `.venv`，否则装包装到了别处是最高频的一次性困惑。

## The Language Surface

语言层最容易被误解成"语法规则"，实际上是**协议规则**。

`for x in obj` 调 `__iter__`，`with obj` 调 `__enter__` / `__exit__`，`a + b` 先试 `type(a).__add__` 再试 `type(b).__radd__`，`len(x)` 走 `__len__`，连 `obj.attr` 都是 `type(obj).__getattribute__` 加描述符协议的一次完整调度。这条事实解释了为什么"给实例挂一个 `__len__` 不起作用"——特殊方法在**类型**上找，不在实例字典里找。往下延伸就是描述符、`__set_name__`、`__init_subclass__`、metaclass，以及 `dataclass` / `NamedTuple` / `TypedDict` 这一族"数据容器"该选哪个，全在 [Data_Model](/docs/CS/Python/Data_Model.md)。

`for` 能被实现的另一半在迭代协议：`iter()` / `next()` 与 `StopIteration` 只是接口，真正让"函数执行到一半停住"成为可能的是生成器帧，以及 `yield` 从语句变成表达式之后的 `send` / `throw` / `close` 与 `yield from` 的委托规则。这条谱系一路延伸到 `async def` 与异步生成器，见 [Generator](/docs/CS/Python/Generator.md)。

函数层面的三件事——参数怎么绑定、闭包捕获的是变量还是值、装饰器到底包了几层——都不属于类型系统，但同样是"定义时发生而不是调用时发生"的一类机制，见 [Function](/docs/CS/Python/Function.md)。

数值与文本是两条最容易被当成"语法"而其实由表示决定的线：`int` 无界、`float` 是 53 位二进制、`Decimal` 与 `Fraction` 各有代价，误差从哪来见 [Numeric](/docs/CS/Python/Numeric.md)；`str` 是码点序列而 `bytes` 是字节序列，编解码的失败点、正规化与默认编码的版本变化见 [Text](/docs/CS/Python/Text.md)。

导入是语言层的第二块硬骨头。`import x` 不是"读一个文件"，而是走 `sys.meta_path` 上的一串 finder 与 loader：`sys.path` 的构造顺序决定同名模块谁赢，命名空间包让"没有 `__init__.py` 的目录"也能成为包，entry points 让插件发现成为标准机制，而"导入即执行、结果缓存在 `sys.modules`"决定了循环导入的所有表现形态与绕法。这一整套在 [Import](/docs/CS/Python/Import.md)，与 Go module 的对照也在那里。

异常是第三块：`BaseException` 与 `Exception` 的分界（为什么 `KeyboardInterrupt` 不该被 `except Exception` 吞掉）、`try` 四个子句的执行顺序、`raise ... from ...` 造出的因果链、3.11 的 `ExceptionGroup` / `except*` 与 `add_note()`、3.14 起无括号多异常的语法放宽，以及"线程和任务里抛出的异常为什么没人看见"。见 [Exceptions](/docs/CS/Python/Exceptions.md)。

## The Runtime Trio

语言层看不到、但决定行为与性能的三件事，各有专篇，且互相咬合：

**内存**。对象头里带引用计数，归零即释放；循环引用注定归不了零，靠分代 GC 周期性兜底；小对象走 pymalloc 的三层结构复用 arena，所以"逻辑释放"与"RSS 下降"是两件事。这条流水线还负责解释一个版本事故：3.14 曾上线增量式循环 GC，随后在 patch 里回滚——文档条目存在不等于它还生效。见 [Memory](/docs/CS/Python/Memory.md)。

**字节码**。源码先编译成 AST，再编译成 code object（栈机指令、常量表、名字表、行号表），落盘成 `.pyc`。执行时 3.11 起的特化自适应解释器会把通用指令就地换成专用指令（比如把 `BINARY_OP` 换成 `BINARY_OP_ADD_INT`），3.13 加了 Tier 2 micro-ops 与实验性 JIT，3.14 又把求值循环换成尾调用形式。不读这条管线，"哪种写法更快"就只能是抄来的规矩。见 [Bytecode](/docs/CS/Python/Bytecode.md)。

**GIL**。它保护的是解释器状态与引用计数，所以"释放 GIL"只会发生在明确的点上（阻塞 I/O、扩展里手写 `Py_BEGIN_ALLOW_THREADS`、`time.sleep`）。这解释了为什么线程能吃满 I/O 等待、却吃不满 CPU：CPU 密集任务上多线程只增加切换成本。绕开它的历史路径（多进程、C 扩展主动放锁、per-interpreter GIL）与 3.14 起官方支持的 free-threaded 构建（PEP 703 / 779）在 [GIL](/docs/CS/Python/GIL.md)。

## Concurrency and Async

GIL 划出边界之后，"怎么走"是选型问题，答案取决于瓶颈性质而不是个人偏好：

| 瓶颈 | 选择 | 代价 |
| :-- | :-- | :-- |
| 等 I/O（网络、磁盘、数据库） | 线程池，或 asyncio | 线程栈内存；asyncio 全链路要异步化 |
| 纯 CPU 计算 | 多进程（`multiprocessing` / `ProcessPoolExecutor`） | 进程启动成本、数据要序列化 |
| 同一进程内要隔离 | 多解释器（3.14 起 `concurrent.interpreters`） | 对象不共享，通信要走通道 |
| 想真并行又不想多进程 | free-threaded 构建 | 单线程略慢、C 扩展要兼容 |
| 长任务、重试、跨机 | 外部任务队列 | 引入中间件与运维面 |

细节分布在三篇：[Concurrency](/docs/CS/Python/Concurrency.md) 讲线程原语、进程启动方式（`fork` / `spawn` / `forkserver` 的语义差异与事故）、数据传递与多解释器；[Asyncio](/docs/CS/Python/Asyncio.md) 讲单线程事件循环的机制——为什么协程只在 `await` 处让出、`_run_once` 怎么把 fd 就绪与到期定时器合流进同一队列、`Task` 的取消为什么是协作式的、`TaskGroup` 与 `gather` 差在哪；[Exceptions](/docs/CS/Python/Exceptions.md) 收尾那些"在线程或任务里被吞掉"的错误。

## Engineering Practice

工程实践的四件事：说得清类型、量得准性能、管得住环境、看得见运行。

类型标注不是类型检查。[Typing](/docs/CS/Python/Typing.md) 讲注解求值语义的三段历史——3.0–3.13 的立即求值、PEP 563 的字符串化、3.14 起 PEP 649 / 749 的惰性求值——以及这份标注如何被检查器、IDE、运行时校验库三方共用而各自理解不同。选语法时要按下限版本定，而不是按本机版本定。

性能的第一步永远是测量。[Performance](/docs/CS/Python/Performance.md) 给的是度量口径（wall / user / system 分别在说什么）、工具谱（`timeit`、`cProfile`、采样剖析、`tracemalloc`）、有效手段与值得辟谣的迷信，并把"升级解释器本身能白拿多少"量化清楚。3.15 起标准库还多了一个高频采样剖析器（PEP 799 的 Tachyon）与配套的 profiling 包，见 [Version Changes](#version-changes)。

依赖与环境是 Python 生态最混乱的领域。[Packaging](/docs/CS/Python/Packaging.md) 先把"环境 / 声明 / 解析"三件事切开，再谈 `pyproject.toml`、wheel 与 sdist、版本 specifier、锁文件与项目布局；[uv](/docs/CS/Python/uv.md) 与 [conda](/docs/CS/Python/conda.md) 分别代表"一体化 + 快"与"连原生依赖一起管"两条路线。

还有两件"测试时才暴露"的事值得单列。一是**接缝在哪**：[Testing](/docs/CS/Python/Testing.md) 按"替身优先级"（真实对象 → fake → monkeypatch → Mock）给时钟、文件系统、数据库、网络、子进程五类依赖各配一种换法，并说明 fixture 作用域为什么等价于生命周期——测试变慢和互相污染往往同一个原因。二是**内存会不会被复制**：[Files](/docs/CS/Python/Files.md) 讲 `open()` 之下的三层缓冲（`TextIOWrapper` / `BufferedWriter` / `FileIO`）、`read()` 与 `readline()` 的选择判据，以及"写完就断电也不留半个文件"的四步原子写。

两处与外部世界交换数据的边界各有一篇：跨进程、跨语言时选格式，见 [Serialization](/docs/CS/Python/Serialization.md)——JSON 与 pickle 的差别不在快慢，而在"能不能读不可信输入"（pickle 反序列化等于执行代码）；要调 C 库时选接缝，见 [FFI](/docs/CS/Python/FFI.md)——ctypes / cffi / C 扩展三档的编译负担与调用开销此消彼长，而类型声明、内存所有权、GIL、错误传递这四条边界职责，三条路都得自己担。

## Ecosystem and Data Stack

[Ecosystem](/docs/CS/Python/Ecosystem.md) 是跨目录的选型地图：从并发模型出发，落到 Web 服务、任务队列、数据与分析、AI 胶水层、质量工具、分发与可观测性。它的用法是"先定瓶颈与部署形态，再挑库"，而不是背库名清单——这也是本页不再维护第三方库表格的原因，库的生死以那篇的判据为准。

数组计算单独成篇：[NumPy](/docs/CS/Python/NumPy.md) 讲 `ndarray` 的"连续内存 + strides + dtype"，为什么转置是免费的、view 与 copy 的边界在哪、广播何时静默放大内存、BLAS 线程与 GIL 如何造成过度订阅。这是 Python 能当数据与 AI 宿主语言的地基。

交互式环境见 [Jupyter](/docs/CS/Python/Jupyter.md)：内核与项目环境的绑定、ARM Mac 上的 GPU 相关坑、以及"notebook 即文档"这条用法本身的边界。

## Version Changes

三句话概括近三个 minor 的方向：**3.13 把解释器做成可特化、可实验 JIT 的形态；3.14 换了求值循环并放开 free-threading；3.15 收语言层的长期欠账（编码、惰性导入、新内建类型），并把 JIT 推到有意义的幅度**。

| 版本 | 关键变更 | 受影响的篇 |
| :-- | :-- | :-- |
| 3.13 | 实验性 JIT 与 Tier 2 micro-ops；free-threaded 构建首次可试（PEP 703）；错误信息改进 | [Bytecode](/docs/CS/Python/Bytecode.md) / [GIL](/docs/CS/Python/GIL.md) |
| 3.14 | 新尾调用求值循环；注解惰性求值（PEP 649 / 749）；`concurrent.interpreters`（PEP 734）；free-threading 转为官方支持（PEP 779）；`except` 多异常可省括号（PEP 758）；增量式循环 GC 上线后回滚 | [Bytecode](/docs/CS/Python/Bytecode.md) / [Typing](/docs/CS/Python/Typing.md) / [Memory](/docs/CS/Python/Memory.md) / [Exceptions](/docs/CS/Python/Exceptions.md) |
| 3.15 | 默认 UTF-8 编码（PEP 686）；显式惰性导入（PEP 810）；`frozendict`（PEP 814）；`sentinel`（PEP 661）；推导式内解包（PEP 798）；包启动配置文件（PEP 829）；`TypedDict` 支持额外键（PEP 728）；Tachyon 采样剖析器与 profiling 包（PEP 799） | [Import](/docs/CS/Python/Import.md) / [Data_Model](/docs/CS/Python/Data_Model.md) / [Typing](/docs/CS/Python/Typing.md) / [Performance](/docs/CS/Python/Performance.md) |

两个需要单独记住的数字（取自 3.15 release notes，**未在本机复核**）：实验性 JIT 在 x86-64 Linux 上相对标准解释器的几何平均提升为 7–8%，在 AArch64 macOS 上相对尾调用解释器为 11–12%；Windows 官方 64 位构建改用 MSVC 18 后拿到尾调用解释器，相对 switch-case 版本的几何平均提升为 15–20%。

3.15 还修了一个与导入相关的回归：并发地首次 `import package.submodule` 不再可能死锁或假报导入错误（该回归由 3.15.0 里针对 gh-83065 的修复引入）。这类"版本内引入又修掉"的条目只看文档条目的存在与否会判断错，验证时以具体 patch 版本的实测为准。

## Common Pitfalls

| 症状 | 通常的归因 | 先翻哪篇 |
| :-- | :-- | :-- |
| 进程 RSS 只涨不降 | 释放不等于归还 arena；也有可能是引用没断 | [Memory](/docs/CS/Python/Memory.md) |
| 多线程吃不满多核 | GIL 没有在计算路径上释放 | [GIL](/docs/CS/Python/GIL.md) |
| 多进程在 macOS 上莫名卡住或状态被继承 | `fork` 已不是默认启动方式，语义随版本变化 | [Concurrency](/docs/CS/Python/Concurrency.md) |
| 协程里调了一个同步库，整体吞吐塌了 | 阻塞调用占住了事件循环线程 | [Asyncio](/docs/CS/Python/Asyncio.md) |
| 类型标注写了但运行时毫无作用 | 注解本就不改变行为，校验是另一件事 | [Typing](/docs/CS/Python/Typing.md) |
| `import` 变慢、启动几百毫秒 | 模块顶层有重活，或导入链路太长 | [Import](/docs/CS/Python/Import.md) / [Performance](/docs/CS/Python/Performance.md) |
| 打出来的 wheel 在别人机器上装不上 | sdist / wheel、平台 tag、依赖 specifier 不一致 | [Packaging](/docs/CS/Python/Packaging.md) |
| 数组运算比 for 循环还慢、内存暴涨 | view 与 copy 混淆，或广播静默复制 | [NumPy](/docs/CS/Python/NumPy.md) |
| 线程里抛的异常彻底消失 | 线程与任务不会把异常传回主线程 | [Exceptions](/docs/CS/Python/Exceptions.md) |
| 同一个类，`len()` 能用而自定义 `__len__` 不生效 | 特殊方法在类型上找，不在实例上找 | [Data_Model](/docs/CS/Python/Data_Model.md) |
| Windows 上读文件报编码错误 | 3.15 之前默认编码随 locale，不是 UTF-8 | [Version Changes](#version-changes) |
| notebook 里装包装到了别的内核 | 内核与项目 `.venv` 没绑定 | [Jupyter](/docs/CS/Python/Jupyter.md) |

## How to Read This Subtree

一条推荐的路径是**从现象倒推层次**：先把问题按"五层图"定位，再进对应篇；不要在篇目清单里平铺阅读。

想建立整体感，从运行时三件套开始：[Bytecode](/docs/CS/Python/Bytecode.md) 给"代码怎么被执行"，[Memory](/docs/CS/Python/Memory.md) 给"对象怎么活怎么死"，[GIL](/docs/CS/Python/GIL.md) 给"为什么不能并行"。这三篇读通之后，并发与性能两块的结论都是推论，而不是需要记住的规则。

想直接解决线上问题，从 [Performance](/docs/CS/Python/Performance.md) 与 [Common Pitfalls](#common-pitfalls) 进：先拿到一个可复现的数字，再顺着症状表落到具体篇目。这类读法最容易踩的坑是跳过测量直接改写法。

想把工程做稳，读 [Packaging](/docs/CS/Python/Packaging.md) + [Typing](/docs/CS/Python/Typing.md) + [Testing](/docs/CS/Python/Testing.md) + [Exceptions](/docs/CS/Python/Exceptions.md) 四篇：它们分别对应"环境可复现"、"接口可检查"、"改动可验证"、"失败可解释"这四条工程底线。

每篇回答的问题与翻阅时机：

| 篇 | 它回答的问题 | 什么时候翻它 |
| :-- | :-- | :-- |
| [Data_Model](/docs/CS/Python/Data_Model.md) | 语法糖背后调度的是哪个特殊方法；属性查找走哪条链 | 写库、写框架、自定义容器或描述符时 |
| [Function](/docs/CS/Python/Function.md) | 参数怎么绑定、闭包捕获什么、装饰器实际包了几层 | 写公开 API、做装饰器、排查"值被改了"时 |
| [Generator](/docs/CS/Python/Generator.md) | 生成器帧怎么暂停恢复、`yield from` 到底做了什么 | 写流式管道、理解 asyncio 协程的来源时 |
| [Import](/docs/CS/Python/Import.md) | 模块从哪来、谁赢、为什么循环导入会炸 | 拆包、做插件、排查"导入到错的同名模块"时 |
| [Exceptions](/docs/CS/Python/Exceptions.md) | 异常怎么链、怎么分组、为什么有的异常没人看见 | 设计领域异常、排查静默失败时 |
| [Numeric](/docs/CS/Python/Numeric.md) | 四种数值类型各能精确表示什么、误差从哪来 | 算金额、查精度、跨语言移植取模时 |
| [Text](/docs/CS/Python/Text.md) | `str` 与 `bytes` 的边界、编码失败点、正规化 | 遇到乱码、`UnicodeDecodeError`、跨平台读写时 |
| [Typing](/docs/CS/Python/Typing.md) | 注解在哪个版本怎么求值，检查器看到的是什么 | 选语法下限版本、配置检查器、接运行时校验时 |
| [Testing](/docs/CS/Python/Testing.md) | 真实依赖从哪个接缝换掉，替身换到什么程度算够 | 给已有代码补测试、测试变慢或互相污染时 |
| [Serialization](/docs/CS/Python/Serialization.md) | 哪种格式能读不可信输入、哪种能长期演化 | 定接口格式、做缓存、跨语言交换数据时 |
| [FFI](/docs/CS/Python/FFI.md) | 三条调 C 的路各付什么代价，哪些职责必须自己担 | 接原生库、写性能热点扩展、发轮子时 |
| [Files](/docs/CS/Python/Files.md) | 一次 `write` 穿过几层缓冲，怎么做到写完即完整 | 大文件处理、原子写配置、排查"写了但没落盘"时 |
| [Concurrency](/docs/CS/Python/Concurrency.md) | 线程 / 进程 / 多解释器怎么选，数据怎么传 | 并发方案定稿前、进程启动方式出事故时 |
| [Asyncio](/docs/CS/Python/Asyncio.md) | 事件循环一拍做了什么，取消与超时怎么生效 | 写异步服务、排查"协程卡住"时 |
| [Memory](/docs/CS/Python/Memory.md) | 对象怎么布局、什么时候释放、RSS 为什么不降 | 内存持续增长、做长驻服务时 |
| [GIL](/docs/CS/Python/GIL.md) | 锁保护什么、什么时候释放、free-threading 代价 | 判断"能不能靠线程提速"时 |
| [Bytecode](/docs/CS/Python/Bytecode.md) | 源码到执行的完整路径与各级优化 | 想知道某种写法为什么快时 |
| [Performance](/docs/CS/Python/Performance.md) | 怎么量、量什么、哪些优化是真的 | 任何"优化一下"的任务开工前 |
| [Packaging](/docs/CS/Python/Packaging.md) | 环境、声明、解析怎么分工，锁文件管什么 | 建项目、发布包、复现环境时 |
| [Ecosystem](/docs/CS/Python/Ecosystem.md) | 某个场景该用哪一类库，判据是什么 | 技术选型、评估生态现状时 |
| [NumPy](/docs/CS/Python/NumPy.md) | 数组模型是什么，何时离开它 | 数据/AI 方向的内存与性能问题 |
| [uv](/docs/CS/Python/uv.md) / [conda](/docs/CS/Python/conda.md) | 两套环境工具各自的边界与混用风险 | 装环境、切 Python 版本时 |
| [Jupyter](/docs/CS/Python/Jupyter.md) | 内核、环境、GPU 怎么串起来 | 交互式开发、写可复现实验时 |

跨语言的同一问题在别处：内存回收见 [GC](/docs/CS/memory/GC.md) 与 [Go GC](/docs/CS/Go/Runtime/GC.md)，解释执行与编译见 [Compiler](/docs/CS/Compiler/Compiler.md) 与 [Go compile](/docs/CS/Go/Toolchain/compile.md)，并发原语见 [pthread](/docs/CS/OS/Linux/proc/pthread.md)、[VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)、[Goroutine](/docs/CS/Go/Concurrency/Goroutine.md)，依赖模型见 [Module](/docs/CS/Go/Toolchain/Module.md)，错误处理见 [Errors](/docs/CS/Go/Language/Errors.md)，横向速览在 [Languages](/docs/CS/Languages.md)。

## Links

- [Data_Model](/docs/CS/Python/Data_Model.md)
- [GIL](/docs/CS/Python/GIL.md)
- [Memory](/docs/CS/Python/Memory.md)
- [Bytecode](/docs/CS/Python/Bytecode.md)
- [Packaging](/docs/CS/Python/Packaging.md)
- [CS](/docs/CS/CS.md)

## References

- [Python 官方文档 3.15](https://docs.python.org/3.15/)
- [What's New in Python 3.15](https://docs.python.org/3/whatsnew/3.15.html)
- [What's New in Python 3.14](https://docs.python.org/3/whatsnew/3.14.html)
- [Python Developer's Guide](https://devguide.python.org/)
- [CPython 源码仓库](https://github.com/python/cpython)
- [PEP 703: Making the Global Interpreter Lock Optional](https://peps.python.org/pep-0703/)
- [PEP 810: Explicit lazy imports](https://peps.python.org/pep-0810/)
- [PEP 686: Make UTF-8 mode default](https://peps.python.org/pep-0686/)
