## Introduction

命令行程序在 Rust 里有三层可选的写法：`std::env::args()` 自己扫一遍、`clap` 的 builder API、`clap` 的 derive 宏。三者的**能力**差别不大，**代价**差别很大，而代价的量级往往被估错——真正贵的是进程启动，不是解析。

本篇按"选哪一层 → derive 到底做了什么 → 错误与退出码 → 取值校验 → 环境变量 → 子命令陷阱 → 补全与体积"的顺序走，所有数字都是在 `clap 4.6.10`、`rustc 1.98.1`、`aarch64-apple-darwin` 上跑出来的。

> [!NOTE]
> 实测环境：`rustc 1.98.1`，宿主 `aarch64-apple-darwin`，`clap 4.6.10`（`clap_derive 4.6.9`）。凡标"实测"的数字都是 release 构建、`strip -x` 之后的产物。

## Three Layers, Three Price Tags

同一份功能（`-p/--port`、`--host`、`-v` 计数、位置参数、一个子命令）分别用手写解析和 derive 各写一遍，实测三笔账：

| 维度 | 手写 `env::args()` | clap derive（默认特性 + `env`） | clap derive（`default-features = false`） |
| :--- | :--- | :--- | :--- |
| 单次解析（进程内，10 万次平均） | `122 ns` | `5.65 µs` | 同左（解析逻辑与特性无关） |
| 单次进程总耗时（200 次平均，含启动） | `6.0–6.9 ms` | `6.0–6.9 ms` | `6.0 ms` |
| 冷构建 release（空工程对照 `0.4 s`） | `0.4 s` | `9.8 s` | `9.8 s` |
| `strip -x` 后体积 | `393 KB` | `827 KB` | `758 KB` |

四行读下来只有一个结论值得记住：**解析成本比进程启动低三个数量级**（5.65 µs vs 6 ms，约千分之一）。所以"用 clap 会不会让工具变慢"这个问题在 CLI 场景里基本不成立；真正会痛的是体积（多出约 430 KB）和首次冷构建（多出约 9 秒）。反过来，如果一个程序**常驻**且要反复解析参数（比如把解析写进了循环、或者库内部按调用解析一次），那 5.65 µs 就不再是噪声——`parse` 该在 `main` 里只发生一次。

手写解析的成本也不是零：`vec!`/`String` 的分配、错误消息与 `--help` 文本全得自己养，`--` 终止符、`-vvv` 合写、`--port=9000` 等号形式这些细节漏一个就是一个 bug。下面的篇幅讲的都是"这套细节 clap 已经替你处理了"，要不要为它付 430 KB，是工程判断而不是性能判断。

## What derive Actually Does

derive 不是编译期就把参数表算成常量——它生成的是一段**每次调用都重建 `Command` 树**的代码。`Parser` 的默认实现把这条路径写得很直白：

```rust
    fn try_parse_from<I, T>(itr: I) -> Result<Self, Error>
    where
        I: IntoIterator<Item = T>,
        T: Into<OsString> + Clone,
    {
        let mut matches = ok!(<Self as CommandFactory>::command().try_get_matches_from(itr));
        <Self as FromArgMatches>::from_arg_matches_mut(&mut matches).map_err(format_error::<Self>)
    }
```

三步：`CommandFactory::command()` 现搭 `Command` 树 → `try_get_matches_from` 按 argv 走一遍状态机得到 `ArgMatches` → `from_arg_matches_mut` 把匹配结果搬进你的结构体。`#[derive(Parser)]` 生成的 `command()` 近似长这样：

```rust
impl CommandFactory for Cli {
    fn command() -> Command {
        Command::new("tool")
            .version(env!("CARGO_PKG_VERSION"))
            .arg(Arg::new("port").short('p').long("port")
                .value_parser(value_parser!(u16)).default_value("8080"))
            .arg(Arg::new("host").long("host").default_value("127.0.0.1"))
            .subcommand(Command::new("run").arg(Arg::new("dry_run").long("dry-run").action(ArgAction::SetTrue)))
    }
}
```

这解释了三件事：

- 5.65 µs 里**主要成本是建树和分配**，而不是"解析 6 个字符串"；用 builder 手写虽然省掉 derive 宏，但同样每调一次建一次树。
- `Cli::command()` 可以直接拿出来复用（拼父命令、生成帮助、做测试），不需要真的解析。
- `Parser::parse()` 只是 `try_parse_from(env::args_os())` 加一句"出错就 `err.exit()`"。想自己控制错误展示（比如输出 JSON 给上层调）就用 `try_parse`。

一个容易忽视的细节：`#[command(name = "tool")]` 只影响版本行与帮助头部，**Usage 行用的是 argv[0] 的基名**。实测同一份代码，二进制被命名为 `c` 时 `--help` 显示 `Usage: c [OPTIONS] [FILES]... [COMMAND]`，而 `--version` 打的是 `tool 0.1.0`。改名发布时两者会不一致，需要显式 `#[command(bin_name = "...")]`。

## Errors, Streams, and Exit Codes

CLI 的错误分两类，退出码必须分开：**用法错误**（用户写错了命令）是 2，**运行期错误**（命令对但事情失败）是 1。clap 只管前一类，实测行为如下：

| 输入 | 退出码 | 输出 | 首行 |
| :--- | :--- | :--- | :--- |
| `--help` / `-h` | 0 | stdout | `clap 实测用 CLI` |
| `-V` / `--version` | 0 | stdout | `tool 0.1.0` |
| `--nope` | 2 | stderr | `error: unexpected argument '--nope' found` |
| `--prot 80`（近似拼错） | 2 | stderr | `error: unexpected argument '--prot' found` + `tip: a similar argument exists: '--port'` |
| `--port abc` | 2 | stderr | `error: invalid value 'abc' for '--port <PORT>': invalid digit found in string` |
| `--port 0` | 2 | stderr | `error: invalid value '0' for '--port <PORT>': 0 is not in 1..=65535` |
| `--port`（缺值） | 2 | stderr | `error: a value is required for '--port <PORT>' but none was supplied` |
| `--mode staging`（不在候选里） | 2 | stderr | `error: invalid value 'staging' for '--mode <MODE>'` + `[possible values: dev, prod]` |

三个可以直接照抄的结论：

- **帮助走 stdout、错误走 stderr**，并且帮助的退出码是 0。这条决定了管道行为：`tool --help | less` 能看，`tool --help > file` 得到的是完整帮助。
- "近似拼错"的提示来自 `suggestions` 特性（默认开），它按字符串相似度（借助 `strsim`）在已知长选项里找最近邻，而不是简单的编辑距离阈值。关掉默认特性后这条 tip 消失，用户只能自己猜。
- 退出码由 `clap::Error::exit()` 决定：`DisplayHelp` / `DisplayVersion` 这两类走 0，其余走 2。想改就要用 `try_parse` 自己处理 `ErrorKind`。

`--` 是唯一能强制"后面全是值"的语法，实测 `-- --not-a-flag` 会让 `files` 收到 `["--not-a-flag"]`。这条在包装 `git`、`ssh` 这类转发型 CLI 时是刚需：少了 `--`，用户传的 `-x` 会被当成你自己的参数。

## Value Parsing: Let clap Do the Parsing

`--port abc` 之所以能报出 `invalid digit found in string`，是因为 `value_parser!(u16)` 走的是 `u16::from_str`，错误文本原样透出。这条链上有四个常用档位：

```rust
#[arg(short, long, default_value_t = 8080)]                       // 数字按类型解析
port: u16,
#[arg(long, value_parser = clap::value_parser!(u16).range(1..))]  // 再加范围
port2: u16,
#[arg(long, value_parser = ["dev", "prod"])]                      // 枚举候选，错误里列出 possible values
mode: Option<String>,
```

不要写成 `port: String` 再手工 `parse().unwrap()`：那样错误信息会退化成 panic 或一句自定义文案，退出码也变成 101/1，用户看到的就不再是"参数错了"而是"程序崩了"。自定义类型实现 `FromStr` + `value_parser` 同样能接进这套错误链，错误类型只要实现 `Display`。

## Env Vars, Defaults, and Precedence

`env = "TOOL_PORT"` 打开的是 `env` 特性（不在默认特性里，要显式加）。实测 `TOOL_PORT=9999 TOOL_HOST=0.0.0.0 tool` 得到 `port=9999 host=0.0.0.0`，优先级是**命令行 > 环境变量 > `default_value`**，三者都缺且字段非 `Option` 才是"缺少必需参数"。

两条实践约束：

- 环境变量里的值同样过 `value_parser`，所以 `TOOL_PORT=abc` 会在启动时就报 `invalid value 'abc'`，不会带着脏值跑到业务逻辑里。
- 环境变量常被用来塞密钥（`API_KEY`、`TOKEN`），而 `--help` 默认会显示"可由环境变量 `X` 提供"这一句。用 `hide_env_values(true)` 藏值、用 `hide_env(true)` 连变量名一起藏；只藏了值的话，变量名仍然会出现在帮助里。

`default_value` 与 `default_value_t` 的差别只在前者写字符串、后者走 `Display`；两者都会让字段"永远有值"，因此**不要再配 `required = true`**（clap 会直接拒绝这种组合）。

## Subcommands and the Variadic Positional Trap

子命令本身没什么坑，和变长位置参数撞在一起才有。实测这个结构：

```rust
    files: Vec<String>,
    #[command(subcommand)]
    cmd: Option<Cmd>,
```

输入 `tool rn`（本意是 `run` 拼错）时，clap **没有**报"未知子命令"，而是把 `rn` 当成第一个位置参数，`files = ["rn"]`，退出码 0。原因是变长位置参数会吞掉所有不匹配的东西，子命令的候选匹配排在它后面。

三条修法，按侵入性从小到大：

- `#[command(subcommand_required = true)]`：让子命令成为必需项，`tool rn` 就变成"缺少子命令"报错；代价是不能再"纯位置参数"模式调用。
- `#[command(args_conflicts_with_subcommands = true)]`：位置参数和子命令二选一，混用直接报错。
- `#[arg(last = true)]` 或 `#[arg(num_args = 1..)]` 收窄位置参数的吞并范围：`last = true` 只吃 `--` 之后的，`num_args` 限定个数。

反过来，如果确实想保留"文件名可以叫 `run`"这种自由度，就必须接受这个歧义——那就把子命令设计成不以文件名可能出现的词开头。

## Completions, Help Text, and Man Pages

`--help` 的正文是运行时拼出来的字符串，实测这份示例是 `563` 字节。它有两档：`-h` 短帮助（每个参数一行），`--help` 长帮助（带 `long_about`/`long_help` 的段落）。想要"参数多时让 `--help` 别刷屏"，就用 `long_about` 承载详细说明、`about` 只留一句。

三件配套产物都靠独立 crate：

| 产物 | crate | 用法要点 |
| :--- | :--- | :--- |
| shell 补全 | `clap_complete` | `generate(shell, &mut Cli::command(), "tool", &mut io::stdout())`，需要在构建期或安装脚本里跑一次 |
| man 手册 | `clap_mangen` | 输入同样是 `Command`，输出 troff；打包进 deb/rpm 时用 |
| 帮助快照测试 | `trycmd` 或 `assert_cmd` | 把 `--help` 输出当快照比对，防止改参数时文档漂移 |

`Command` 是这些工具的统一输入口——这也是为什么 `CommandFactory` 值得单独记住：帮助、补全、man、测试快照都是它的下游消费者，而不是 derive 的副作用。

## Startup Cost and Binary Size

把两类成本画在一起，量级差就一目了然：

<div style="text-align: center;">

![图 1. 一次命令行调用的成本分层](./img/cli-layers.svg)

</div>

<p style="text-align: center;">图 1. 一次命令行调用的成本分层：上半是时间（进程启动 6 ms 主导，解析只占千分之一），下半是 strip 后的体积对比；最下面那条是 derive 的真实执行路径，Command 树每次解析都重建。</p>

体积这一侧能做的事，按收益排序：

1. **关掉默认特性**：`default-features = false, features = ["std", "derive", "help", "usage"]`（同时不加 `env`）实测从 `827 KB` 降到 `758 KB`（省约 69 KB）。代价是失去颜色、拼写建议、错误上下文——三者都直接减少用户可读性，所以这是"确定要多小"时才做的取舍，不是默认动作。
2. **`strip = true` 与 `panic = "abort"`**：前者去符号（上面的数字已经 strip 过），后者省掉 unwind 表；两者都改变崩溃时能否拿到 backtrace，发布版里权衡着用。
3. **`opt-level = "z"` 与 LTO**：收益与项目规模相关，配合 `cargo bloat` 看真实占用，见 [Performance](/docs/CS/Rust/Performance.md)。
4. **不用 clap**：真正追求"毫秒级启动 + 几十 KB"的场景（被 shell 高频调用的工具、容器内单次调用），手写解析或 `lexopt` / `pico-args` 这类零依赖小库是合理选择。

启动时间这一侧几乎没得优化：实测空 `main` 也要 `6.18 ms`，clap 版本 `6.0–6.9 ms`，全部落在 spawn 的噪声里。想真降启动，方向是静态链接与减小动态库加载，不在解析层。

## When Not to Use clap

- **库**：任何 `lib` crate 都不该依赖 clap。把 CLI 关在 `src/bin/` 或独立的 `-cli` crate 里，否则下游每次编译都要为你那 9.8 秒付账。
- **一次性脚本**：`env::args().nth(1)` 足够，加 clap 反而让脚本从 0.4 秒构建变成 10 秒。
- **要转发未知参数**：包装型工具（`docker run` 那种）需要 `#[arg(trailing_var_arg = true, allow_hyphen_values = true)]` 显式放行连字符值，否则用户传的 flag 会被当成自己的。
- **非 UTF-8 参数**：`std::env::args()` 遇到非法 UTF-8 会 panic，要用 `args_os()`；clap 侧对应 `OsString` / `PathBuf` 字段类型，`String` 字段会直接拒绝非 UTF-8 输入。

## Choosing the Right Shape

| 场景 | 建议 | 理由 |
| :--- | :--- | :--- |
| 发布给他人的命令行工具 | derive + 默认特性 | 体积 430 KB 换帮助、补全、错误提示，划算 |
| 容器内高频短命进程 | builder 或手写 + `opt-level="z"` | 体积与镜像层数优先 |
| 参数需要程序化拼装 / 动态生成 | builder API | derive 的字段是编译期固定的，动态参数只能 builder |
| 已有 `Command` 要复用（补全、man、测试） | 两种都行，统一走 `CommandFactory` | 下游消费者只认 `Command` |
| 想要自定义错误协议（JSON、i18n） | `try_parse` + 处理 `ErrorKind` | `parse()` 会直接 `exit()`，拿不到控制权 |

## Common Pitfalls

1. **在循环里 `Cli::parse()`**：每次都重建 `Command` 树，实测 5.65 µs/次；常驻程序里这是白烧的 CPU。
2. **`parse()` 之后又 `unwrap()` 一遍**：`parse()` 已经处理了错误并 `exit(2)`，后面的 `unwrap()` 只会掩盖真实分支。
3. **把用法错误也 `exit(1)`**：脚本无法区分"命令写错"和"命令跑失败"；用 2 / 1 分开是 POSIX 的既有约定。
4. **`files: Vec<String>` 配可选子命令**：拼错的子命令会静默变成文件名（实测 `tool rn` → `files=["rn"]`，退出码 0）。
5. **`--help` 写进 stdout 之外的地方**：`--help` 必须走 stdout，否则 `tool --help | grep` 什么都拿不到。
6. **`String` 字段接收路径**：非 UTF-8 路径在 Unix 上是合法的，`String` 会让工具在这类文件上直接报"参数非法"；用 `PathBuf`。
7. **`required = true` 配 `default_value`**：自相矛盾，clap 报错但不直观，读代码的人也会误判优先级。
8. **忘了 `--` 转发**：包装型 CLI 不处理 `--`，用户的 `-x` 会被自己吞掉。
9. **用 `env` 特性传密钥却不 hide**：`--help` 会把变量名（有时还有值）打给所有人看。
10. **`lib` 里 `use clap::Parser`**：会把整套依赖传染给每个下游，冷构建从 0.4 s 变 9.8 s 是实测值，不是夸张。

## Links

- [Cargo](/docs/CS/Rust/Cargo.md)
- [Module_System](/docs/CS/Rust/Module_System.md)
- [Error_Handling](/docs/CS/Rust/Error_Handling.md)
- [Text_Processing](/docs/CS/Rust/Text_Processing.md)
- [Testing](/docs/CS/Rust/Testing.md)

## References

1. [clap — Command Line Argument Parser for Rust](https://docs.rs/clap/latest/clap/)
2. [clap derive 教程](https://docs.rs/clap/latest/clap/_derive/index.html)
3. [clap_complete](https://docs.rs/clap_complete/latest/clap_complete/)
4. [clap_mangen](https://docs.rs/clap_mangen/latest/clap_mangen/)
5. [Command Line Interface Guidelines](https://clig.dev/)
6. [The Cargo Book — Cargo Targets](https://doc.rust-lang.org/cargo/reference/cargo-targets.html)
