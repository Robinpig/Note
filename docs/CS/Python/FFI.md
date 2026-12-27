## Introduction

Python 调 C 有三条路，选择依据不是"哪个更快"，而是**你愿不愿意为它引入编译器**：

| 路径 | 需要编译 | 声明方式 | 典型用途 |
| :-- | :-- | :-- | :-- |
| `ctypes` | 不需要 | 运行时 `CDLL` + 手写 `argtypes` | 调现成动态库、调系统 API、写一次性脚本 |
| `cffi` | ABI 模式不需要，API 模式需要 | `ffi.cdef` 声明 C 原型 | 需要大量指针/结构体交互、想少写胶水 |
| C 扩展 | 需要 | CPython C API | 热点内核、需要与解释器深度集成、发布轮子 |

三条路的共同难点不在"怎么调"，而在**边界上的四件事**：类型声明是否准确、内存归谁释放、GIL 放不放、错误怎么传回 Python。任何一件做错，症状都是段错误或静默错误值，而不是异常。

先校准几处直觉：

- `ctypes` 每次跨界的固定开销约 **300 ns**（本机实测：调 `msvcrt.abs` 297 ns，而内置 `abs` 是 81 ns），比"快"更该记住的是"这个量级只适合粗粒度调用"
- `ctypes` 函数的 `restype` 默认是 `c_int`——64 位系统上返回指针的函数不设 `restype`，高位会被截断，这是最经典的崩溃来源
- 零拷贝读二进制时，`memoryview.cast` 比 `struct.unpack_from` 循环快一个数量级（本机实测读 10 万个 int32：0.82 ms vs 11.28 ms），而 `ctypes` 数组逐元素求和并不快（11.18 ms），因为它每个元素都要建 Python 整数
- 扩展里用 `Py_BEGIN_ALLOW_THREADS` 包住纯 C 计算，是 Python 侧多线程能真正并行的少数入口之一，见 [GIL](/docs/CS/Python/GIL.md)

## ctypes: The Zero-Build Path

`ctypes` 在运行时用 `dlopen` 加载动态库，不需要任何编译步骤：

```python
import ctypes

libc = ctypes.CDLL("libc.so.6")        # Windows 上换成 ctypes.CDLL("msvcrt")
libc.strlen.argtypes = [ctypes.c_char_p]
libc.strlen.restype = ctypes.c_size_t
libc.strlen(b"hello")
```

**必须显式设 `argtypes` 与 `restype`**。不设时，Python 会把参数按默认 C 规则转成 `int`，返回值按 `c_int` 解释：指针被截成 32 位、`size_t` 变成负数、`float` 参数按 double 传但函数期待 float——这些都不会报错，只会给出错误结果或崩溃。

常用的四类配套：

- `Structure` / `Union`：用 `_fields_` 声明布局，`byref(obj)` 传指针，`ctypes.sizeof` 校验与 C 侧一致
- `POINTER(T)` 与 `cast`：处理二级指针与 `void *`
- `create_string_buffer` / `from_buffer`：前者分配可写缓冲，后者**共享**已有对象的内部内存（生命周期要自己保证）
- `ctypes.pythonapi`：直接调 CPython 自己的 C API，例如 `Py_IncRef` / `Py_DecRef`，用于手工管理引用计数

回调有独立的坑：`CFUNCTYPE` 生成的函数对象必须被 Python 侧持有一份引用，否则垃圾回收后 C 再回调就是野指针。标准做法是把它挂在模块级变量或对象属性上。

## cffi: Declarative Bindings

`cffi` 把"声明"和"实现"分开：你用接近 C 的语法写 `cdef`，剩下的转换由它生成。

```python
from cffi import FFI

ffi = FFI()
ffi.cdef("""
    size_t strlen(const char *s);
    typedef struct { int x, y; } point_t;
""")
lib = ffi.dlopen("libc.so.6")          # ABI 模式：运行时加载
n = lib.strlen(b"hello")               # 按 cdef 声明的原型调用，返回 int
```

两种模式差别很实在：**ABI 模式**（`dlopen`）写起来快、不用编译器，但每次调用有一层 `ffi` 包装解析，速度与 `ctypes` 同量级；**API 模式**（`ffi.set_source` + 编译）生成真正的 C 包装代码，调用开销接近原生，且能在编译期做类型检查。要发布的库、或调用非常频繁的接口，用 API 模式。

`ffi.gc(ptr, destructor)` 可以把 C 侧资源挂到 Python 的回收上，这是 `cffi` 比 `ctypes` 省心的地方之一；结构体、数组、指针的转换也更自然。

## Writing a C Extension

需要"与解释器深度集成"（新类型、缓冲区协议、子解释器友好）时，只能写扩展。最小骨架分四块：方法表、模块定义、方法实现、构建配置。

```c
#define PY_SSIZE_T_CLEAN
#include <Python.h>

static PyObject *
byte_sum(PyObject *self, PyObject *args)
{
    Py_buffer view;
    if (!PyArg_ParseTuple(args, "y*", &view))
        return NULL;

    long long total = 0;
    Py_BEGIN_ALLOW_THREADS
    for (Py_ssize_t i = 0; i < view.len; i++)
        total += ((const unsigned char *)view.buf)[i];
    Py_END_ALLOW_THREADS

    PyBuffer_Release(&view);
    return PyLong_FromLongLong(total);
}

static PyMethodDef methods[] = {
    {"byte_sum", byte_sum, METH_VARARGS, "sum of bytes"},
    {NULL, NULL, 0, NULL}
};

static struct PyModuleDef moddef = {
    PyModuleDef_HEAD_INIT, "fastmod", NULL, -1, methods
};

PyMODINIT_FUNC
PyInit_fastmod(void) { return PyModule_Create(&moddef); }
```

构建用 `pyproject.toml` 声明即可，不需要手写 `setup.py`：

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[[tool.setuptools.ext-modules]]
name = "fastmod"
sources = ["src/fastmod.c"]
```

四条必须遵守的规则：

- **错误返回 `NULL` 并设异常**（`PyErr_SetString` / `PyErr_Format`），不要返回非法值让上层猜
- **引用计数分清"借来"与"偷走"**：`PyArg_ParseTuple` 借引用，`PyList_GetItem` 借引用，`PySequence_GetItem` 新建引用。多一次的后果是内存泄漏，少一次是崩溃
- **纯 C 计算期间放 GIL**：`Py_BEGIN_ALLOW_THREADS` 只允许在不碰任何 Python 对象时使用，退出前必须 `Py_END_ALLOW_THREADS`
- **要发轮子就开 `Py_LIMITED_API`（abi3）**：一次编译适配多个 3.x 版本，代价是用不了部分新 API

free-threaded 构建（3.13 起）多一条要求：扩展必须显式声明自己是否线程安全，否则解释器会在导入时重新启用 GIL。

```c
static PyModuleDef_Slot slots[] = {
    {Py_mod_gil, Py_MOD_GIL_NOT_USED},   /* 仅当确实线程安全时 */
    {0, NULL}
};
```

## The Buffer Protocol and Zero Copy

读二进制数据有三种写法，性能差一个数量级，原因是"每个元素是否要建 Python 对象"：

| 写法 | 10 万个 int32 求和（本机实测） | 为什么 |
| :-- | :-- | :-- |
| `struct.unpack_from` 循环 | 11.28 ms | 每次 unpack 建一个元组与一个 int |
| `ctypes` 数组逐元素访问 | 11.18 ms | 每个下标访问建一个 Python int |
| `memoryview.cast("i")` + `sum` | 0.82 ms | 视图直接按 C 布局读，sum 在 C 层迭代 |

结论不是"永远用 memoryview"，而是：**批量数值运算不要写成逐元素的 Python 循环**。要么交给 `memoryview` / `array` / NumPy 这类能整块处理的接口，要么放进 C 扩展一次算完。

`from_buffer` 与 `memoryview` 共享的是同一块内存，不是副本：源对象被回收、或被重新分配，视图就失效。这条约束在写"零拷贝流水线"时最容易忘。

<div style="text-align: center;">

![Python 调 C 的三条路径与边界职责](./img/ffi-three-paths.svg)

</div>

<p style="text-align: center;">图 1. Python 调 C 的三条路径：读法——从左到右是"编译负担增加、调用开销下降"；下方四栏是三条路都必须自己负责的边界职责（类型声明、内存所有权、GIL、错误传递），差别只在谁替你做了。</p>

## Costs and Safety

| 项 | 量级 / 事实 |
| :-- | :-- |
| ctypes 单次调用 | 约 300 ns（内置函数 81 ns） |
| cffi ABI 模式调用 | 与 ctypes 同量级 |
| cffi API 模式 / C 扩展调用 | 几十 ns，接近原生 |
| 段错误 | 不可被 `try/except` 捕获；只能用 `faulthandler` 看到出错时的 Python 栈 |
| 内存所有权 | C 分配的必须由 C 释放；`free` 要在同一运行时（同一 CRT/同一 libc）里调 |
| 字符串 | Python `str` 是码点，C 期待字节或宽字符；跨界一律显式 `encode` / `decode`，见 [Text](/docs/CS/Python/Text.md) |
| 线程 | 进了 C 之后，Python 的线程切换不再发生；长时间计算的 C 函数不放 GIL 会卡住整个解释器 |

安全性上的判断很简单：**C 扩展里的 bug 会让整个进程消失，而不是抛一个异常**。所以边界要薄——把 C 侧限制在"纯计算 + 明确的缓冲读写"，把业务逻辑留在 Python；每次跨界都当作一次系统调用来看待。

## Pitfalls

| 现象 | 根因 | 处理 |
| :-- | :-- | :-- |
| 64 位下指针值变成负数或崩溃 | `restype` 未设，默认 `c_int` | 显式 `restype = ctypes.c_void_p` 或 `c_size_t` |
| 回调偶尔崩溃 | `CFUNCTYPE` 对象被 GC | 在 Python 侧长期持有引用 |
| 修改 `from_buffer` 得到的数据影响了原对象 | 共享内存而非拷贝 | 需要副本就 `bytes(view)` |
| 扩展导入后 GIL 又被打开 | free-threaded 下未声明 `Py_mod_gil` | 确认线程安全后声明 `Py_MOD_GIL_NOT_USED` |
| 内存缓慢增长 | 引用计数多了一次 | 复核 `Py_DECREF` 配对，或用 `Py_XDECREF` |
| 多线程下 C 函数把解释器卡住 | 长计算没放 GIL | `Py_BEGIN_ALLOW_THREADS` 包住纯 C 段 |
| 跨平台编译失败 | 用了非 limited API 或平台头文件 | 需要轮子就开 `Py_LIMITED_API`，并按平台分构建 |

## Links

- [Python](/docs/CS/Python/Python.md)
- [GIL](/docs/CS/Python/GIL.md)
- [Memory](/docs/CS/Python/Memory.md)
- [Performance](/docs/CS/Python/Performance.md)
- [Text](/docs/CS/Python/Text.md)

## References

- [ctypes 文档](https://docs.python.org/3/library/ctypes.html)
- [cffi 文档](https://cffi.readthedocs.io/)
- [CPython C API 参考](https://docs.python.org/3/c-api/index.html)
- [用 setuptools 构建 C 扩展](https://setuptools.pypa.io/en/latest/userguide/ext_modules.html)
- [PEP 489：多阶段初始化](https://peps.python.org/pep-0489/)
- [Python 3.13 free-threading 与 C 扩展](https://docs.python.org/3/howto/free-threading-extensions.html)
