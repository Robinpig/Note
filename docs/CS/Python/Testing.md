## Introduction

测试在 Python 里有一个与其他语言不同的现实：**标准库自带一套测试框架，而事实标准是第三方的 pytest**。`unittest` 提供了 `TestCase` 与断言方法，pytest 提供了函数式写法、fixture 依赖注入与参数化。两者都能跑对方的测试，所以真正的选择不是"用哪个框架"，而是"要不要接受 fixture 这套依赖注入模型"。

四条硬事实决定了这一层的形状：

| 事实 | 后果 |
| :-- | :-- |
| 测试是普通代码，会被导入和执行 | 测试里的顶层代码、可变模块状态、导入顺序都会互相影响 |
| 真实依赖（网络、数据库、时钟、随机）不可控 | 必须找"接缝"把它们换掉，而换在哪一层决定了测试是稳定还是脆弱 |
| 断言失败的信息量取决于断言写法 | pytest 改写 `assert` 语句，能打印中间值；`assertTrue(a == b)` 只给一个布尔 |
| 覆盖率衡量"执行过"，不衡量"验证过" | 100% 行覆盖仍可能一句断言都没有 |

先校准几处直觉：

- `unittest.mock.Mock` 的每次调用成本约 **9.3 µs**（本机实测），比真实方法（24 ns）慢近 400 倍——它适合当接缝，绝不能出现在被测代码的循环里
- `assertRaises` 上下文管理器比手写 `try/except` 慢约 19 倍（2 万次 24.5 ms vs 1.3 ms），但这点开销在测试里无所谓，写法更清楚
- fixture 的作用域不是"性能开关"，而是**生命周期契约**：`session` 级的数据库连接被多少测试共享，就决定了它们之间会不会互相污染
- 覆盖率跑在 `pytest` 上要用 `coverage run -m pytest`，直接 `coverage run test_x.py` 拿不到 pytest 的导入路径

## The unittest Model

`unittest` 的模型是 xUnit 家族的老三样：`TestCase` 子类、以 `test` 开头的方法、`setUp` / `tearDown` 钩子。

```python
import unittest

class TestParse(unittest.TestCase):
    def setUp(self):
        self.parser = Parser()

    def test_number(self):
        self.assertEqual(self.parser("42"), 42)

    def test_bad_input(self):
        with self.assertRaises(ValueError):
            self.parser("x")
```

它的价值在于**零依赖**与**断言方法齐全**（`assertEqual`、`assertRaises`、`assertAlmostEqual`、`assertCountEqual`），以及 `subTest` 能把一组参数的失败合并成一条报告而不中断整轮。发现规则是 `python -m unittest discover`，默认匹配 `test*.py`。

局限也很明确：依赖注入只能靠 `setUp` 与类属性，参数化要自己写循环或用 `subTest`，断言失败信息取决于你选了哪个断言方法。

## pytest as the De Facto Standard

pytest 的三件事让它成为默认选择：**普通函数 + 裸 `assert`**、**fixture 依赖注入**、**参数化**。

```python
import pytest

@pytest.mark.parametrize("text,expected", [("42", 42), ("-7", -7)])
def test_number(text, expected):
    assert parse(text) == expected
```

`assert` 之所以能用，是因为 pytest 在导入测试模块时重写了断言字节码，失败时能把两侧的值、甚至容器差异打出来。这也是为什么它要求测试文件被 pytest 自己导入——用 `python test_x.py` 直接跑不会得到详细信息。

常用的运行开关值得记住：`-x` 首个失败即停、`-k` 按名字过滤、`--lf` 只跑上次失败的、`-q` 减少噪音、`--maxfail=N`。CI 上通常配 `-x -q` 加超时。

## Fixtures as Dependency Injection

fixture 是"测试需要的资源"，由 pytest 按参数名解析并管理生命周期：

```python
@pytest.fixture(scope="session")
def db():
    conn = connect()
    yield conn
    conn.close()

@pytest.fixture
def client(db, tmp_path):
    return Client(db, root=tmp_path)
```

四个作用域的生命周期分别是：`function`（每个测试一份，默认）、`class`、`module`、`session`（整个进程一份）。`yield` 之前的代码是准备，之后是清理，即使测试失败也会执行。`conftest.py` 按目录层级生效，越靠近测试的文件优先级越高，这是把公共 fixture 上提、把特殊 fixture 下沉的标准手段。

三个容易忽略的点：

- **作用域提升会带来共享污染**：`session` 级的 `db` 被所有测试复用，任何一个测试写入的数据都会影响后面的测试。要么每个测试自己清理，要么退回 `function` 级
- `autouse=True` 的 fixture 是隐式全局钩子，用来做"每个测试都需要的副作用"（比如重置单例），滥用会让依赖关系不可见
- `tmp_path`、`monkeypatch`、`capsys` 是内置的：文件系统用 `tmp_path`（自动清理）、环境变量与属性用 `monkeypatch`（自动还原）、标准输出用 `capsys`。能不用 mock 就不用 mock，这三个更贴近真实行为

<div style="text-align: center;">

![测试的五道接缝与各自的替身选择](./img/testing-seams.svg)

</div>

<p style="text-align: center;">图 1. 测试的五道接缝：读法——中间是被测代码，周围五个方向是它必然接触的外部世界；每个接缝上标出首选替身（fake 优先、mock 兜底），右下角是 fixture 作用域与"共享即污染"的对应关系。</p>

## Mocking and Its Boundary

`unittest.mock` 提供三个层次：`Mock`（万能替身，属性访问即生成新 Mock）、`MagicMock`（支持魔法方法）、`patch`（临时替换某个名字）。

```python
from unittest.mock import patch

def test_retry(monkeypatch):
    calls = []
    monkeypatch.setattr(client, "_post", lambda *a, **k: calls.append(a) or {"ok": True})
    send_with_retry(client, payload={})
    assert len(calls) == 1
```

三条纪律：

- **`patch` 的位置是"被使用处"，不是"定义处"**。`from mod import func` 之后，`mod.func` 与测试模块里的 `func` 是两个名字，patch 错一个就静默无效
- **永远给 `spec` 或 `autospec`**。没有 spec 的 Mock 会接受任何属性与参数，接口改名后测试仍然"通过"
- **不要把 Mock 放进被测代码的循环**。9.3 µs 一次意味着 10 万次循环会被拖成 1 秒，而且断言只在最后有意义

替代顺序应该是：真实对象（能跑就跑）→ fake（自己实现的小对象，如内存版仓库）→ `monkeypatch`（改单个函数）→ Mock（最后手段）。理由很直接：fake 会真的执行逻辑，Mock 只记录调用。

## Coverage and Its Limits

```shell
coverage run -m pytest -q
coverage report -m          # 每文件未覆盖的行
coverage html               # 带行级标注的 HTML
```

两种口径：语句覆盖（这行执行过吗）与分支覆盖（`if` 的两条都没走吗）。`--branch` 打开后者，通常能立刻暴露出"只测了 happy path"。

三种误读：覆盖率高但**没有断言**（代码执行了，结果没被验证）；`except` 分支靠异常触发，覆盖率显示已覆盖但其实只走了空路径；平台相关分支永远测不到（`if sys.platform == "win32"`），这时用 `# pragma: no cover` 显式标注，而不是把覆盖率目标调低。

## Property-Based Testing

示例式测试给你举的例子打勾，属性测试给你**性质**让机器找反例。hypothesis 的写法是把"输入"换成"策略"：

```python
from hypothesis import given, strategies as st

@given(st.lists(st.integers()))
def test_sort_is_idempotent(xs):
    assert sorted(sorted(xs)) == sorted(xs)
```

发现反例后它会**收缩**（shrink）到最小失败输入，这是它比随机测试有用的关键。值得上属性测试的场景有三个：解析器/序列化（往返性质）、数值与边界（单调性、交换律）、状态机（hypothesis 的 `RuleBasedStateMachine`）。

代价是 CI 时间与不稳定的失败复现（要用它的数据库把失败样例存下来）。对大多数业务代码，示例测试 + 少量属性测试是性价比最高的组合。

## Flaky Tests and Time

不稳定的测试几乎总来自五个来源，逐个有对策：

| 来源 | 症状 | 对策 |
| :-- | :-- | :-- |
| 真实时间 | 跨零点失败、超时断言 | 注入时钟或用 `time-machine` / `freezegun` |
| 随机 | 偶发失败、重跑就过 | 固定 `random.seed`，或断言性质而不是具体值 |
| 并发 | 只在 CI 慢机器上失败 | 用事件/`Barrier` 同步，别用 `sleep` |
| 网络 | 外部服务抖动 | 测试里禁网，用 fake 或本地 server |
| 执行顺序 | 单独跑过、全量跑挂 | 清理共享状态，或用 `pytest-randomly` 主动打乱暴露问题 |

判据很简单：**测试能不能在一台没有网络、时钟被冻结、顺序被随机打乱的机器上稳定通过**。做不到的测试，早晚会在 CI 上耗掉别人的时间。

## Pitfalls

| 现象 | 根因 | 处理 |
| :-- | :-- | :-- |
| patch 了却没生效 | patch 的是定义处，被测代码用的是导入后的名字 | patch 使用处，或用 `monkeypatch.setattr` |
| 测试单独跑过、一起跑挂 | 模块级可变状态或 session fixture 被污染 | 每个测试自建状态，或降作用域 |
| Mock 断言通过但线上炸 | 没有 `spec`，接口早已改名 | `autospec=True`，或用 `Protocol` 约束 fake |
| 覆盖率 90% 却漏了关键分支 | 只统计语句，没开 `--branch` | `coverage run --branch` |
| 测试跑得越来越慢 | fixture 里做了重活、mock 进了循环 | 用 `--durations=10` 找最慢的测试 |
| CI 上偶发失败 | 时间、随机、并发、网络 | 见上一节的对策表 |

## Links

- [Python](/docs/CS/Python/Python.md)
- [Exceptions](/docs/CS/Python/Exceptions.md)
- [Packaging](/docs/CS/Python/Packaging.md)
- [Typing](/docs/CS/Python/Typing.md)
- [Concurrency](/docs/CS/Python/Concurrency.md)

## References

- [pytest 文档](https://docs.pytest.org/en/stable/)
- [unittest 文档](https://docs.python.org/3/library/unittest.html)
- [unittest.mock 文档](https://docs.python.org/3/library/unittest.mock.html)
- [coverage.py 文档](https://coverage.readthedocs.io/)
- [Hypothesis 文档](https://hypothesis.readthedocs.io/)
- [测试替身：Mocks Aren't Stubs](https://martinfowler.com/articles/mocksArentStubs.html)
