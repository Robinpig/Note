> 本文对应 `src/skills/` 的 250 个 `.ts`（非测试 164）：`loading` 59 / `runtime` 55 / `lifecycle` 52 / `library` 34 / `discovery` 21 / `security` 7 / `workshop-changes` 4，以及协议层 `packages/gateway-protocol/src/skill-library-limits.ts` 与 `schema/skill-library-schemas.ts`。阈值以 v2026.12.20 源码为准。

## Introduction

Skill 不是插件，也不是工具。三者的边界要先划清：

| 概念 | 是什么 | 谁执行 | 落在哪 |
| :--- | :--- | :--- | :--- |
| Tool | 一个可调用的函数（有 schema） | 模型发起、运行时执行 | `src/agents/tools/` |
| Plugin | 一段带生命周期与权限声明的代码 | 宿主进程按激活策略加载 | `src/plugins/` |
| **Skill** | **一份给模型看的指令包（SKILL.md + 支持文件）** | 模型自己「读懂并照做」 | `src/skills/` |

所以 Skill 的本质是**上下文注入**：它不提供新能力，只提供「怎么用现有能力」的知识。这也决定了它的全部工程难点都在**加载可信度、体积预算与是否进入 prompt**，而不在运行时。

## Mental Model: Four Stages

```
发现（哪里有） → 加载（能不能读、格不合法） → 进 prompt（format v8） → 被调用（slash 命令 / 显式引用）
```

四个阶段各自有一组闸门，且**失败都是「跳过这个 skill」而不是「整体报错」**——一条坏 skill 不能把整台 Gateway 弄挂。

<div style="text-align: center;">

![](./img/openclaw-skills.svg)

</div>

<p style="text-align: center;">图 1. Skill 的四个阶段与六种来源：左侧来源按优先级合并、同名冲突只报一次；中间加载闸门（体积、frontmatter、symlink、hardlink）；右上进入 prompt 的 format v8 与命令长度上限；右下是 managed library 的三档 bundle 预算与 ClawHub 安装路径。</p>

## Six Sources and Precedence

`SkillSource` 的取值不止「内置 / 工作区」两种，实际有六类（`openclaw-custodian` 与 `openclaw-bundled` 同属「随包分发」，在状态与配置里被当成一类处理）：

| source | 位置 | 可写 | 典型用途 |
| :--- | :--- | :--- | :--- |
| `openclaw-bundled` | 随发行包分发 | 否 | 官方基础技能 |
| `openclaw-custodian` | 托管分发（与 bundled 同类处理） | 否 | 平台代管的随包技能 |
| `plugin` | 插件自带（`plugin-skill-root`） | 否 | 插件附带的用法说明 |
| `openclaw-managed` | 托管库（SQLite 持久化） | 是（走 library 事务） | 用户从 ClawHub 装的 |
| `openclaw-workspace` | `<workspace>/skills/` | 是 | 项目内自写 |
| `agents-skills-project` | `<workspace>/.agents/skills/` | 是 | 跨 agent 共享的项目技能 |
| `openclaw-workshop` | skill-workshop 插件产物 | 是（workshop 通道） | 在会话里「边用边改」 |

优先级规则只有一条值得背下来：**工作区来源（`openclaw-workspace` / `agents-skills-project`）压过 `openclaw-bundled` 与 `openclaw-custodian`**，即「本地改过的版本赢」。冲突不会静默：`reportSkillPrecedenceCollisions` 会记录「谁赢了谁」，并按 `[winnerRoot, loserRoot, winnerSource, loserSource]` 去重，**同一次发现只报一次**——否则热重载会刷屏。

`workspaceOnly` 模式下只扫 `<workspace>/skills/`，不扫 `.agents/skills`。这条开关用于「只信任当前项目」的场景。

## Load Gates: Five Numbers

| 闸门 | 限制 | 依据 |
| :--- | :--- | :--- |
| SKILL.md 本体 | ≤ 1 MiB（`DEFAULT_MAX_SKILL_BYTES`） | `skill-authoring.ts` |
| frontmatter 的 `description` | 1 – 1,024 字节（`MAX_SKILL_DESCRIPTION_BYTES`） | 同上；文案要求「先写触发场景」 |
| 支持文件（非 SKILL.md） | ≤ 256 KiB（`MAX_SKILL_SUPPORT_FILE_BYTES`） | 超了要求「拆小」 |
| 符号链接 | 只允许命中白名单真实路径（`resolveAllowedSkillSymlinkTargetRealPaths`） | `skill-root-loader.ts` |
| 插件文件硬链接 | 一律拒绝（`shouldRejectHardlinkedPluginFiles`） | 防「插件 skill 指向包外文件」 |

两个容易被误读的行为：

- **`description` 是触发器，不是摘要**。校验错误文案明确要求「Lead with the situations that should trigger the skill」——因为模型是靠这段文字决定要不要加载的。写「这是一个查询天气的技能」不如写「当用户问天气、温度、降雨时使用」。
- **root 的「容器语义」不同**。`openclaw-workshop` 与显式 `acceptDirectChild` 的 root 被当作**容器**（里面每个子目录是一个 skill）；其余 root 直接就是 skill 目录。混淆这两者会出现「把容器当成一个 skill 加载，结果 SKILL.md 找不到」。

这几个数字的确切出处值得记一下，因为它们分散在四个文件里：

```ts
// src/skills/loading/skill-authoring.ts
const DEFAULT_MAX_SKILL_BYTES = 1024 * 1024;
export const MAX_SKILL_DESCRIPTION_BYTES = 1024;
export const MAX_SKILL_SUPPORT_FILE_BYTES = MAX_WORKSPACE_SKILL_SUPPORT_FILE_BYTES;
// src/skills/runtime/workspace-skill-write.ts
export const MAX_WORKSPACE_SKILL_SUPPORT_FILE_BYTES = 256 * 1024;
```

注意支持文件那条是**别名而不是字面量**：`MAX_SKILL_SUPPORT_FILE_BYTES` 只是个转发名，真值住在 workspace 写入侧。这类「同义常量分散两处」在写文档时最容易抄错——grep 到第一个名字时看到的是转发，必须再跟一层才拿到数。

## Managed Library: Three Bundle Budgets

托管库（`library/`）是把 skill 存进数据库再同步成文件的形态，它的契约在 `gateway-protocol` 里：

| 常量 | 值 | 含义 |
| :--- | :--- | :--- |
| `SKILL_LIBRARY_MAX_FILES` | 256 | 一个 skill 最多 256 个文件 |
| `SKILL_LIBRARY_MAX_FILE_BYTES` | 1 MiB | 单文件上限 |
| `SKILL_LIBRARY_MAX_BUNDLE_BYTES` | 8 MiB | 整包上限 |
| `SKILL_LIBRARY_MAX_PATH_COMPONENTS` | 16 | 路径深度上限 |
| `SKILL_LIBRARY_MAX_TREE_ENTRIES` | `MAX_FILES * 2` = 512 | 目录树条目上限（文件 + 目录） |

```ts
// packages/gateway-protocol/src/skill-library-limits.ts（只有前三条）
export const SKILL_LIBRARY_MAX_FILES = 256;
export const SKILL_LIBRARY_MAX_FILE_BYTES = 1024 * 1024;
export const SKILL_LIBRARY_MAX_BUNDLE_BYTES = 8 * 1024 * 1024;
// src/skills/library/bundle.ts（后两条）
export const SKILL_LIBRARY_MAX_PATH_COMPONENTS = 16;
export const SKILL_LIBRARY_MAX_TREE_ENTRIES = SKILL_LIBRARY_MAX_FILES * 2;
```

这五个常量**不在同一个文件**：前三者是协议层（跨语言客户端也要认），后两者是打包器自己的约束（只有 `bundle.ts` 遍历目录树时才用得上）。`MAX_TREE_ENTRIES` 写成 `MAX_FILES * 2` 而不是字面量 512，是因为它表达的是「每个文件最多带一个同名目录」这个结构关系——一旦文件上限变了，树条目上限必须跟着变，写成乘法就不会漏改。

配套的传输预算：上传分块 4 MiB（`MAX_SKILL_UPLOAD_CHUNK_BYTES`，base64 长度按 4/3 折算）；导入分块 256 KiB、并发上传上限 32。

库的写入走**专用 worker + 事务**（`store.worker.ts` 的 `admit("transaction" | "commit")`），不是直接写文件；这样「库里改了但文件没同步」不会变成两个真相。

## Three Install Paths

1. **ClawHub**：`lifecycle/clawhub-*` 负责下载、状态与 store。单次下载上限 **256 MiB**（`MAX_SKILL_DOWNLOAD_BYTES`），声明的字节数超限在**下载前**就拒绝，而不是下完再报错。
2. **归档安装**：`archive-install.ts` 处理 zip/tar，解包后仍要过上面的体积闸门。
3. **本地路径**：`install.ts` 把来源标成 `local-path`，lockfile scope 为 `workspace`；而 ClawHub / 托管安装的 scope 是 `managed`。**这两个 scope 不能混**——混了会导致升级时把用户手写的 skill 一起覆盖。

依赖声明（`SkillInstallSpec.kind`）只有五种：`brew` / `uv` / `node` / `go` / `download`。`buildWorkspaceSkillStatus` 会按这个顺序挑一个「推荐安装方式」，并把全部候选列出来——因为同一台机器上 brew 与 uv 的可用性完全不同。

## Into the Model's View: Format v8 and Two Caps

- **prompt 格式版本**：`WORKSPACE_SKILLS_PROMPT_FORMAT_VERSION = 8`。这个数字是**契约**——它变了，意味着注入给模型的段落结构变了，任何缓存了旧 prompt 的地方都要失效。
- **skill 即命令**：`SKILL_COMMAND_MAX_LENGTH = 32`，所以 skill 名会被截断/规范化成合法命令名；bundle 命令的体积上限是 1 MiB。
- **显式引用**：一次消息里最多 `MAX_EXPLICIT_SKILL_REFERENCES = 8` 个引用，每个引用 ≤ 512 字符，附带指令 ≤ 1,000 字符。这三条是「用户手打 `@skill` 强行指定」的护栏，防一次塞进几十个 skill 把上下文打满。

## Workshop: Writable Skills

`openclaw-workshop` 是唯一「模型可以在会话里改自己 skill」的通道：`workshop-changes/`（4 文件）负责变更集，`skill-authoring.ts` 用 `reason: "workshop"` 标记来源。它的特殊之处不是权限更大，而是**变更要留痕**：谁在哪个会话改了什么，必须能追。

## Security Surface

- **symlink 白名单**：skill 目录里的符号链接必须指向允许的真实路径，否则跳过。这是防「用链接把 `/etc/passwd` 读进 prompt」。
- **hardlink 拒绝**：插件目录下的 skill 文件若为硬链接直接拒绝——硬链接绕过了路径检查，等于把包外内容伪装成包内。
- **scanner**：`security/scanner.ts`（20 KB）在加载期做风险扫描；它不是杀毒软件，而是「明显不对劲就别加载」的兜底。

## Corrections

| 旧口径 | v2026.12.20 | 依据 |
| :--- | :--- | :--- |
| 「skill 只有内置与工作区两种」 | 六种来源：bundled / plugin / managed / workspace / agents-skills-project / workshop | `loading/*` 的 source 取值 |
| 「同名 skill 后者覆盖前者，静默」 | 工作区压过 bundled/custodian，且冲突按四元组去重上报 | `skill-precedence.ts` |
| 「skill 大小无限制」 | SKILL.md ≤ 1 MiB、支持文件 ≤ 256 KiB、description ≤ 1,024 字节 | `skill-authoring.ts` |
| 「托管库直接把文件摊在工作区」 | 走 SQLite + worker 事务 + bundle 三档预算（256 / 1 MiB / 8 MiB） | `library/*`、`skill-library-limits.ts` |
| 「显式引用可以无限多」 | 最多 8 个、每个 512 字符、指令 1,000 字符 | `chat-command-invocation.ts` |
| 「五个 bundle 常量同住 `skill-library-limits.ts`」 | 实际只有**前三条**（files / file bytes / bundle bytes）在协议层；`MAX_PATH_COMPONENTS = 16` 与 `MAX_TREE_ENTRIES = MAX_FILES * 2` 在 `library/bundle.ts` | 两处文件 |
| 支持文件 256 KiB 的常量名 | `MAX_SKILL_SUPPORT_FILE_BYTES` 只是**别名**，真值 `MAX_WORKSPACE_SKILL_SUPPORT_FILE_BYTES = 256 * 1024` 在 `runtime/workspace-skill-write.ts` | 别名转发 |
| 「`src/skills` 250 个文件」 | 250 个 `.ts`，**非测试 164** | 目录实测 |

## 读这一册要记住的三件事

1. **Skill 是上下文，不是能力**。排查「skill 没生效」先看它有没有进 prompt（format v8 段落），而不是看工具注册表。
2. **优先级只认「工作区赢」**。改了没生效，先确认你改的是 `skills/` 还是 `.agents/skills/`，以及是否被同名 plugin skill 抢先。
3. **三个体积上限决定了 skill 的写法**：SKILL.md 要短（≤1 MiB 是硬顶，实际应远小于此），细节拆成支持文件（每个 ≤256 KiB），触发条件写在 description 前 1,024 字节里。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md) / [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md)
- [ContextEngine](/docs/CS/AI/LLM/Agent/Product/OpenClaw/ContextEngine.md)（skill 段落如何进入 prompt） / [Tools](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Tools.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)（symlink / hardlink / scanner） / [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)
- [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md) / [Observability](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Observability.md)

## References

- [Anthropic Agent Skills 官方说明（SKILL.md 形态的上游设计）](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
- [Agent Skills 规范（frontmatter 字段与渐进披露）](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/best-practices)
- [ClawHub 官方文档（skill 与 Template 的发布渠道）](https://docs.openclaw.ai/clawhub)
- [CommonMark 规范（SKILL.md 的渲染语义）](https://spec.commonmark.org/spec.html)
- [YAML 1.2 规范（frontmatter 的解析前提）](https://yaml.org/spec/1.2.2/)
- [OWASP: Path Traversal（symlink 白名单与 hardlink 拒绝防的是什么）](https://owasp.org/www-community/attacks/Path_Traversal)
