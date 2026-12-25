## Introduction

`unsafe` 与 FFI 常被当成两个话题，其实是同一条边界的内外两面，分开谈必然两头落空。**向内看**，`unsafe` 是"编译器证明不了、但语义合法的操作由人担保"——它解锁的只有五种能力，其余检查照旧，变的只是责任落在谁身上。**向外看**，FFI 把这份担保**用 C ABI 重述给另一个语言**：Rust 的不变式出不了进程内存图，对端只认字节布局、调用约定与释放责任，所以契约必须翻译成"谁分配、谁释放、谁能穿过、panic 谁接"四句可审计的话。

拆成两篇之后，分工是这样：

- [Unsafe](/docs/CS/Rust/Unsafe.md) 讲语言内部：`unsafe` 块到底开放什么、Rust 的 UB 清单与 C/C++ 的逐条对照、指针 provenance 与两种别名模型（Stacked / Tree Borrows）、`MaybeUninit` 的"绕过不变式"契约、`static mut` 的退场、edition 2024 对 unsafe 生态的一次性收紧，以及写 unsafe 的六条纪律与十类失败模式。
- [FFI](/docs/CS/Rust/FFI.md) 讲语言之间：ABI 谱系（`"C"` / `"system"` / `"C-unwind"` 与平台具名 ABI）、哪些类型能跨边界、C 变参声明与定义的分次稳定、不透明句柄的布局契约、三种所有权契约（借用 / 移交 / 回调归还）、bindgen 与 cxx 各自翻译什么，以及 Python / Node / Java / 浏览器各宿主的封装差异。

两条主线在几个点上是同一件事：**provenance 既是别名模型的输入，也是 FFI 里"地址能不能带出国界"的判据**；**`Box::into_raw` / `from_raw` 既是 unsafe 的指针运算，也是跨边界所有权移交的标准形状**；**panic 穿越边界的 abort 语义既定义在 `extern "C"` 的 ABI 里，也决定回调里能写什么**。所以本文不再重复任何一面的细节，只留三个跨两篇才能看清的判断：

**第一，`unsafe` 的正确性只能由契约承载。** 编译器能报的那部分（借用冲突、尺寸不符、`static_mut_refs`）在 [Unsafe](/docs/CS/Rust/Unsafe.md) 全部列出；报不了的那部分（"这块内存必须由配套的 `_free` 释放""这个 `&mut` 区间与另一个区间不重叠"）只能写进文档与测试。miri 能机器验证别名与未初始化，但它 nightly-only、只跑 Rust 代码、且检查的是提案级模型——是最便宜的一层网，不是地板。

**第二，FFI 的安全不取决于用了哪个工具。** bindgen 忠实转录 C 的头文件并生成布局测试，cxx 把双向翻译收敛到一套类型词汇表，但它们都翻译不了契约：错误码到 `Result` 的映射、空指针的集中处理、生命周期边界，永远手写。工具让边界变窄，不让人变轻松。

**第三，版本轴必须三问同时回答。** 本文的版本归属与诊断文本以 rustc 1.98.1（2026-09-01）实测为准；标"自 1.99.0 起"的条目来自 release notes 史页（如 C 变参定义、`Box::leak` 的推荐用法反转），并同时给出 1.98.1 上的 E0658 互证。判断某段 unsafe 代码能不能编，编译器版本、edition、MSRV 三轴见 [Edition_MSRV](/docs/CS/Rust/Edition_MSRV.md)。

顺带一个口径提醒：未定义行为的概念本身不在这里重述，本库已有 [C 的未定义行为](/docs/CS/C/UB.md) 与 [C++ 的未定义行为](/docs/CS/C++/UB.md) 两篇，本文只做对照。

<div style="text-align: center;">

![图 1. 跨语言边界的声明与承诺](./img/unsafe-ffi-boundary.svg)

</div>

<p style="text-align: center;">图 1. 跨语言边界的声明与承诺：读法——上面三格是让编译器接受的声明，左下是它替你查不了的四项承诺，右下是双向工具与验收手段，底部是可逐条核对的交接清单。</p>

## What the Declarations Look Like

Rust 2024 起 `extern` 块本身要求 `unsafe`（`unsafe extern`），这个语法变化是好事：它把"这里有一组我看不见实现、也校验不了签名的函数"写在类型系统里，而不是塞在注释里。

引进来的一侧，最小形状是这样：

```rust
unsafe extern "C" {
    fn c_compress(
        src: *const u8, src_len: usize,
        dst: *mut u8, dst_cap: usize,
        out_len: *mut usize,      // 出参：C 侧写回实际产出长度
    ) -> i32;                     // 0 成功，-1 输入非法，-2 缓冲不足
}
```

注意三件事：`out_len` 用 `*mut usize` 而不是返回值（C 的返回码空间不够，只能看出参）；`src_len` / `dst_cap` 是**两个独立参数**，C 侧并不知道 Rust 切片的边界；`#[repr(C)]` 在这里没有出现，因为参数全是标量与指针——一旦要传结构体，就必须补上布局承诺（[FFI](/docs/CS/Rust/FFI.md) 的布局一节）。

送出去的一侧同理，但多一个符号名：

```rust
#[unsafe(no_mangle)]
pub extern "C" fn rs_checksum(data: *const u8, len: usize) -> u32 {
    if data.is_null() { return 0; }
    let bytes = unsafe { std::slice::from_raw_parts(data, len) };
    bytes.iter().fold(0u32, |acc, b| acc.wrapping_add(*b as u32))
}
```

`no_mangle` 关掉符号 mangling，否则 C 侧看到的是 `_ZN...` 一串（[compile](/docs/CS/Rust/compile.md) 的链接一节）。`is_null` 检查必须在这里做——`from_raw_parts` 对空指针是 UB，不是返回空切片。

真正值得学的是**中间那层安全包装**，也就是把"四项承诺"逐条变成代码的地方：

```rust
pub enum CompressError {
    InvalidInput,
    BufferTooSmall(usize),   // 带上需要多大，调用方才能扩容重试
    Unknown(i32),
}

pub fn compress(src: &[u8], dst: &mut [u8]) -> Result<usize, CompressError> {
    let mut out_len = 0usize;
    let rc = unsafe {
        c_compress(src.as_ptr(), src.len(), dst.as_mut_ptr(), dst.len(), &mut out_len)
    };
    match rc {
        0 if out_len <= dst.len() => Ok(out_len),
        0 => Err(CompressError::BufferTooSmall(out_len)),  // C 侧谎报长度也拦得住
        -1 => Err(CompressError::InvalidInput),
        other => Err(CompressError::Unknown(other)),
    }
}
```

这十几行里有四个决定，每一个都对应上表里"无工具"的那几行：

1. **出参用 `&mut usize` 而不是 `MaybeUninit`**：`0usize` 是合法初值，C 侧覆盖它，读它时不需要额外的 unsafe。
2. **对 `out_len` 做上界校验**：C 侧可能返回一个超过 `dst.len()` 的数——不校验就是越界读。信任外部库的长度字段是 FFI 里最常见的漏洞来源。
3. **把返回码翻译成枚举，而不是 `i32`**：调用方从此不需要记住 `-1` 与 `-2` 的差别，`?` 也能自然接上错误链（[Error_Handling](/docs/CS/Rust/Error_Handling.md)）。
4. **`as_ptr()` / `as_mut_ptr()` 的 provenance 只覆盖 `len` 范围内**：所以 C 侧越界写不仅是逻辑错误，在 Tree Borrows 下也不成立——这正是"契约必须靠形状消除"的具体含义。

这层包装就是前面说的"薄翻译层"：`unsafe` 只出现在这十几行里，业务代码拿到的是 `&[u8] -> Result<usize>`，看不到裸指针。

工具能替你做到哪一步，一张表说清：

| 做法 | 谁写声明 | 布局测试 | 契约层（错误码、空指针、生命周期） | 适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| bindgen | 从头文件自动生成 | 生成 `const _: () = assert!(size_of::<T>() == N)` 一类断言 | 完全不碰，仍要手写包装 | 头文件稳定、函数多、C 库为主 |
| cxx | 两侧共用一份 `#[cxx::bridge]` 声明 | 由桥接层保证 | 类型词汇受限，但 `Result`、`&str`、`UniquePtr` 有原生映射 | C++ 侧已有成熟类、想双向调用 |
| 手写 `extern "C"` | 自己抄 | 自己写断言 | 自己写 | 函数少、ABI 特殊、或需要精确控制符号 |

三行的共同点是最后一列之后都还有一件事：**把裸指针收进安全函数**。工具解决的是"声明从哪来"和"布局对不对"，只有人知道 `-2` 意味着缓冲不足、`out_len` 必须校验上界。这也是这张表的读法——按第一列选工具，按第四列决定工作量。

## Where Each Failure Gets Caught

两篇各自讲原理，这张表讲**谁来抓**。写跨语言代码时最浪费时间的不是不知道规则，而是不知道某个错误会不会被任何工具发现——按"能不能被机器抓到"排一遍，就知道哪些必须靠 review 与测试兜住。

| 失败模式 | 抓它的手段 | 归属 |
| :--- | :--- | :--- |
| 别名冲突（两个 `&mut` 指向同一块） | miri 的 Stacked / Tree Borrows 检查 | [Unsafe](/docs/CS/Rust/Unsafe.md) |
| 未初始化内存被读 | miri、`MaybeUninit` 的类型约束 | [Unsafe](/docs/CS/Rust/Unsafe.md) |
| 结构体布局与 C 不一致 | bindgen 生成的布局测试、编译期尺寸断言 | [FFI](/docs/CS/Rust/FFI.md) |
| 释放责任错配（谁分配谁释放） | 无工具；只能靠"成对函数 + 不透明句柄"的形状约束 | [FFI](/docs/CS/Rust/FFI.md) |
| 空指针被当成有效引用 | `Option<NonNull<T>>` 表达可空，检查收敛到一处 | [FFI](/docs/CS/Rust/FFI.md) |
| 错误码被当正常值 | `TryFrom` / 显式转换层，加 `#[must_use]` | [Type_Conversion](/docs/CS/Rust/Type_Conversion.md) |
| panic 跨过 `extern "C"` | 编译器不报；`extern "C"` 的 abort 语义是唯一防线 | [FFI](/docs/CS/Rust/FFI.md) |
| 回调在哪个线程执行 | 无工具；只能写进文档并用类型标记（`Send` / `!Send`） | 本文 |
| 符号名被 mangle 或缺失 | 链接器报 `undefined symbol` | [compile](/docs/CS/Rust/compile.md) |
| 生命周期被 `transmute` 拉长 | 无工具；审计时按"出现 `transmute` 即高危"清扫 | [Unsafe](/docs/CS/Rust/Unsafe.md) |

读法：**表里"无工具"的三行就是这条边界的真实成本**。它们不是"注意一下就好"，而是必须在设计阶段用形状消除的——成对的 `new` / `free`、类型级的线程标记、禁止 `transmute` 的 lint（clippy 的 `transmute_ptr_to_ref` 一族能挡一部分）。

一个由此得出的优先级：先用**类型**把能消掉的失败模式消掉（可空 → `Option`，线程约束 → `Send`/`!Send`，所有权 → 不透明句柄 + 成对函数），剩下的交给 miri 与布局断言，最后才留给 review。顺序反了，就会变成"靠注释保证安全"——那是最贵的一种写法。

## Links

- [Unsafe](/docs/CS/Rust/Unsafe.md)
- [FFI](/docs/CS/Rust/FFI.md)
- [内存布局](/docs/CS/Rust/Memory_Layout.md)
- [智能指针](/docs/CS/Rust/Smart_Pointers.md)
- [编译过程（rustc）](/docs/CS/Rust/compile.md)
- [Edition 与 MSRV](/docs/CS/Rust/Edition_MSRV.md)

## References

1. [Behavior Considered Undefined (Rust Reference)](https://doc.rust-lang.org/reference/behavior-considered-undefined.html)
2. [The Rustonomicon](https://doc.rust-lang.org/nomicon/)
3. [FFI chapter of the Rustonomicon](https://doc.rust-lang.org/nomicon/ffi.html)
4. [Unsafe Code Guidelines Working Group](https://github.com/rust-lang/unsafe-code-guidelines)
5. [bindgen User Guide](https://rust-lang.github.io/rust-bindgen/)
6. [Rust Release Notes](https://doc.rust-lang.org/stable/releases.html)
