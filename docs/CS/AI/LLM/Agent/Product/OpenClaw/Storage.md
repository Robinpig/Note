> 版本基线：v2026.12.20（commit `23b5b23`）。事实源：`src/infra/database-engine/`（契约、适配器、准入）、`src/state/`（DDL 与迁移）、`src/state/postgres-schema.generated/`（生成物）、`package.json` 的 `openclaw` 块。路径相对仓库根。

## Introduction

存储层最容易读错的地方，是三个目录各管什么。先把边界划清：

- **`src/storage/` 不是数据库层**。它只有 7 个非测试文件（`locations.ts`、`filesystem.ts`、`encryption.ts`、`keys.ts`、`marker.ts`、`provider.ts`、`types.ts`），管的是本地状态目录的**布局、密钥与加密**——文件放哪、怎么加密，而不是表怎么建。
- **`src/infra/database-engine/` 是引擎层**：契约（`contract.ts`）、适配器注册表（`adapters.ts`）、引擎选择（`registry.ts`）、超时策略（`policy.ts`）、准入与打开（`open.ts`），以及 `sqlite-*` / `postgres-*` 两条实现线。约 110 个非测试文件。
- **`src/state/` 是状态库本体**：权威 DDL（两个 `.sql`）、迁移、以及五个"端口描述符"（`state-port-descriptor.ts`、`agent-port-descriptor.ts`、`workboard-*`、`logbook-*`、`team-reports-*`，各带一份 `*.generated.json`）。

一句话概括设计：**八个 store、一份版本化契约、两个引擎适配器**。SQLite 是现在的运行时；Postgres 已能把结构与查询跑通，但**没有做数据迁移**，官方在生成物里自己写明「readiness tooling only」。

## Architecture Map

<div style="text-align: center;">

![](./img/openclaw-storage.svg)

</div>

<p style="text-align: center;">图 1. Storage 四段结构：按 family 选引擎 → 版本化契约 → 迁移与准入 → 两个适配器共用一套接口。</p>

留意箭头方向：配置只影响「选哪个引擎」，不碰契约；契约同时喂给两个适配器；迁移信息属于契约而非适配器。**引擎可换，契约不可分叉**——后面所有细节都由这条推出。

## Eight Stores, and Why Only Five Can Be Postgres

`registry.ts` 是一张 8 行静态表，却决定了整个持久层的形状：

| store | 含义 | 可 Postgres |
| :--- | :--- | :--- |
| `state` | 共享状态 | 是 |
| `agent` | agent 数据（每 agent 一库） | 是 |
| `workboard` | 看板 | 是 |
| `logbook` | 日志簿 | 是 |
| `team-reports` | 团队报表 | 是 |
| `quarantine` | 数据库隔离区 | **否** |
| `managed-update` | 更新交接 | **否** |
| `package-activation` | 包激活日志 | **否** |

选择逻辑只有五行，但三条纪律都在里面：

```ts
const override = isFixed ? undefined : config.database?.families?.[store.id]?.engine;
if (override === "postgres" && !store.postgres) {
  throw new Error(`database.families.${store.id}.engine does not support postgres.`);
}
return override ?? (config.database?.engine === "postgres" && store.postgres ? "postgres" : "sqlite");
```

- **family 覆盖优先于全局**：`database.engine: "postgres"` 只抬升那五个 `postgres: true` 的 store，另外三个永远留在 SQLite；同一个进程里两种引擎可以并存。
- **错配直接抛错，不静默降级**：给仅 SQLite 的 store 配 Postgres 是启动期异常，不是"忽略并回退"。
- **三个固定 store 连覆盖入口都没有**：`quarantine` / `managed-update` / `package-activation` 在 `selectDatabaseEngine` 里被显式排除。理由很实在——隔离区和更新交接要在"主库已经坏了"的时候还能用，它们不能依赖外部数据库。

`resolveDatabaseFamilyEngines()` 返回**完整记录**（八个 key 全有值，默认 sqlite），下游永远不必处理 `undefined`。这种"默认值提前固化"的写法在本仓很常见，目的是让调用点没有分支。

## The Contract: One StoreSchema, Two Adapters

`contract.ts` 定义了一切，两个类型看懂就够了：

```ts
export type StoreSchema = {
  id: string; version: number; minReader?: number;
  sqlite: string;                 // 规范 DDL，权威
  postgres?: string;              // 生成 DDL
  postgresMigrations?: readonly { version: number; minReader?: number; sql: string;
    fromSchema: PostgresSchemaDefinition; schema: PostgresSchemaDefinition; backup?: PortDescriptor }[];
  postgresFragments?: readonly PostgresSchemaFragment[];   // activation: first-use | version-additive
  postgresWithoutOptionalColumn?: { table: string; column: string; sql: string };
  search?: SearchSchema;
};

export interface DatabaseEngineAdapter<Connection extends SqlConnection = SqlConnection> {
  id: DatabaseEngineId;
  openConnection(store: AdmittedStore): Connection;
  kysely(connection: Connection): Kysely<unknown>;
  transactions: { write<T>(...): T; read<T>(...): T };
  capabilities: { fullText: "fts5" | "tsvector" | null; vector: "sqlite-vec" | "pgvector" | null };
  search?: (store: SearchStore, schema: SearchSchema) => StoreSearchCapabilities;
  schema: { bootstrap(store, connection): void; migrate(store, from: number, connection): void };
  classifyError(error: unknown): "constraint" | "busy" | "connection-lost" | "outcome-unknown" | "other";
}
```

四个要点值得单独说：

1. **`sqlite` 是权威、`postgres` 是生成物。** 两段 DDL 并列，但生成链是 SQLite 结构 → Postgres 结构。冲突时改 SQLite，然后重新生成；直接编辑生成的 SQL 会在下一次生成时被覆盖。
2. **迁移是"契约里的数据"，不是"适配器里的代码"。** 每条 `postgresMigrations[]` 自带 `fromSchema` 与 `schema`，把"从哪个结构迁到哪个结构"显式记录；`backup?: PortDescriptor` 让"迁移前先备份"也变成声明，而不是散落在脚本里。
3. **`transactions` 显式区分读写。** 不是 Postgres 需要，而是 SQLite 需要：读可并发、写必须串行。把差异上提到接口，调用方就不必知道自己在哪个引擎上。
4. **`classifyError` 的五种错误里 `outcome-unknown` 最关键。** 连接断开时"事务到底提交没有"无法判定；这个分类让上层把它当作"要核对"而不是"可重试"——盲目重试会造成重复写入。

## The Authoritative DDL: Two Files, Two Version Ladders

权威 DDL 是两份 `.sql`，由 `.ts` 用 `readFileSync` 读入（生产构建会替换该模块，打包后无需附带资产文件）：

| 文件 | 规模 | 最终版本 |
| :--- | :--- | ---: |
| `src/state/openclaw-agent-schema.sql` | 976 行 / 36,754 B | agent **48** |
| `src/state/openclaw-state-schema.sql` | 2,739 行 / 97,567 B | state **42** |

版本不是单一常量，而是**一列"能力地板"**。`openclaw-agent-db-contract.ts` 里 16 个常量记录每项能力从哪个版本开始可用：

| 版本 | 能力 |
| ---: | :--- |
| 17 | media |
| 21 | canonical session validation |
| 22 | transcript FTS 行 |
| 23 | agent storage |
| 25 | canonical session writer 校验 |
| 26 | JSON 谓词 |
| 27 | outbox 序列 |
| 28 | write layout |
| 29 | index retirement |
| 30 | trajectory 存储 |
| 31 | memory 修订 |
| 32 | 向量解码器 |
| 33 | 向量检索 |
| 37 | 冷归档分块 |
| 38 | 文本检索 |
| 39 | 冷导航 |

state 侧只有三个：`OPENCLAW_STATE_STRICT_SCHEMA_VERSION = 3`、`MEETING_TRANSCRIPT_START_TIME_SCHEMA_VERSION = 23`、`CLIENT_CREDENTIAL_CUTOVER_SCHEMA_VERSION = 29`。

这套"能力地板"解决了多版本共存的核心问题：**一个 33 版本的库能读出什么，取决于读它的进程能力上限**。`minReader` 就是它的表达——库可以比读者新，但不能新到读者不认识；反之，旧库缺 38 才有的检索能力，检索路径必须自己关掉，而不是查出错。

## SQLite: The Runtime Store

现在真正跑的是 SQLite，用 Node 内置 `node:sqlite`（`DatabaseSync`），同步 API。三点机制：

- **每 agent 一个库。** `listDefaultAgentDatabasePaths(stateDir)` 扫 `<stateDir>/agents/*/`，映射到 `agents/<agentId>/agent/openclaw-agent.sqlite`。源码注释那句 **"Directory names are hints only"** 是重点：目录名只是线索，真实身份由 `createOpenClawAgentDatabasePathMatcher()` 归一化判定；两条路径归一化后指向同一个库却属于不同 agent 时，直接抛 `SQLite path aliases multiple core database owners`——**别名冲突是致命错误**。
- **写事务用 `immediate`。** `runSqliteImmediateTransactionSync` 在事务一开始就抢写锁，避免"先读后升级为写锁"的 `SQLITE_BUSY` 竞态。
- **两个搜索扩展**：全文 FTS5（`sqlite-search-schema.ts`）、向量 `sqlite-vec`（经子进程，`sqlite-vector-subprocess.ts` / `sqlite-vector.child.ts`）。这两个能力**不在契约 DDL 里**，是运行时建的——这正是它们进不了 Postgres 可移植性账本的原因。

## Postgres: Readiness, With the Differences Written Down

四个超时在 `policy.ts`：

```ts
export const POSTGRES_CONNECT_TIMEOUT_MS = 60_000;
export const POSTGRES_LOCK_TIMEOUT_MS = 60_000;
export const POSTGRES_STATEMENT_TIMEOUT_MS = 90_000;
export const POSTGRES_MAINTENANCE_STATEMENT_TIMEOUT_MS = 60 * 60_000;
```

维护语句给到 1 小时，是因为重建索引、加列这类 DDL 不是普通请求。把两者塞进同一个超时，要么业务被 DDL 拖死，要么 DDL 被业务超时打断。

生成物都在 `src/state/postgres-schema.generated/`，各自角色如下：

| 生成物 | 作用 |
| :--- | :--- |
| `manifest.json` | 47 个 fragment 清单 + `minimumPostgresVersion: 16` + 三张例外表 |
| `fragment-*.postgres.sql` | 47 个表簇的 DDL，**30 个 `first-use`、17 个 `version-additive`** |
| `state.postgres.sql` / `agent.postgres.sql` | 两个主库的全量 DDL（68 KB / 49 KB） |
| `state-v23-v24` … `state-v34-v35` | **只有 4 个差异步**：`v23→24`、`v24→25`、`v28→29`、`v34→35` |
| `runtime.ts` / `agent-runtime.ts` | 编译进产物的运行时（615 KB / 198 KB） |
| `sqlite-*-catalogs.json` / `.ts` | SQLite 侧语句目录（state 543 KB、agent 273 KB） |
| `portability-report.md` | 可移植性报告，逐项列"译过去 / 没译过去" |

`first-use` 与 `version-additive` 的差别是**什么时候建**：前者在某功能第一次用到时建（省启动时间），后者随版本升级增量建。47 个表簇不可能都在启动期建完，这个区分就是取舍本身。

**为什么只有 4 个差异步？** 因为 Postgres 全量 DDL 按当前版本生成，历史读者只需要那 4 个"结构真的变了"的步；其余版本只动 SQLite 侧或只动代码。这是"生成物 + 少量差异迁移"的组合，而不是常见的"每版本一段迁移脚本"。

## The Portability Report: The Honest Part

`portability-report.md` 是这一层最有价值的文件，因为它记的是**没做到的事**。开篇三句就是结论：

> Readiness tooling only: SQLite remains the runtime store and canonical .sql files remain authoritative. No data migration or runtime SQL/concurrency conformance is proved.

账本（节选）：

| 库 | 对象 | 总数 | 已翻译 | 报告为无法翻译 |
| :--- | :--- | ---: | ---: | ---: |
| state | 表 | 139 | 139 | 0 |
| state | 列 | 1,450 | 1,448 | 2 |
| state | 索引 | 297 | 297 | 0 |
| state | check | 302 | 302 | 0 |
| agent | 表 | 52 | 51 | 1 |
| agent | 列 | 468 | 425 | 43 |
| agent | 索引 | 115 | 109 | 6 |
| agent | 触发器 | 8 | 4 | 4 |
| agent | 虚拟表 | 2 | 0 | 2 |

差异落成三张显式清单，而不是悄悄丢掉：

- **`sqliteOnlyAllowList`（10 列）**：全部是 `node_worker_launches` / `node_worker_turns` 的 id 与 JSON 列，理由一致——**Postgres 的 text 存不了 NUL 字节，SQLite 能**。这些列留在 SQLite，由类型本身保证不含 NUL。
- **`pendingCapabilities`（60 项，全部 `pendingCapability: "search"`）**：`session_transcript_fts`、`standing_intents_fts` 两个 FTS5 虚拟表及其影子表（`_config`/`_content`/`_data`/`_docsize`/`_idx`）和 4 个同步触发器。它们在等 Postgres 侧的 `tsvector` 搜索能力落地。
- **`pendingPromotion`**：当前为空——没有"等着升级为正式支持"的项。

报告还点出三处**结构性不等价**，这些不是翻译问题而是语义差异：

1. **文本比较**：Postgres 用 C collation；`length(text)` 在 SQLite 遇 NUL 截断，Postgres 直接拒收；
2. **rowid 语义**：SQLite 的 `rowid` / `AUTOINCREMENT` / `sqlite_sequence` 回滚行为，Postgres 的 identity 序列复现不了；每个 rowid 别名在 Postgres 侧会多一个 PK 索引，SQLite 的 `index_list` 里没有它；
3. **未覆盖范围**：插件自有库（`extensions/workboard`、`extensions/logbook`、`extensions/team-reports` 各自的 `store-schema.ts`）、运行时建的 FTS5/vec0、`src/state/*-schema.ts` 里的增量修表 DDL。

这份报告的存在本身就是纪律：**"能跑"和"等价"是两件事**，等价性必须逐项签字，签不了的留在表里。

## Admission: How a Store Gets Opened

打开一个库不是 `new Database()`，而是走准入：

- `open.ts` 的 `EngineAdmission`：SQLite 是 `{ engine: "sqlite" }`；Postgres 是 `{ engine: "postgres", storeId, namespace, version }`。**准入键带 namespace 与 version**，所以"连上了但结构不对"在准入阶段就被拒。
- 准入结果挂在 `SqliteDatabaseFactKey`（`name: "database.engine"`）上；配置或结构变化时由 `invalidateLocalSqliteSchemaAdmissions()` 主动失效。
- Postgres 额外三道：`admitPostgresPhysicalFacts()`（版本、collation 等物理事实）、`admitPostgresCapabilities()`（全文/向量能力）、`admitPostgresSearch()`（搜索 schema）。
- `AdmittedStore` 同时持有 `anchor: DatabaseSync`（SQLite 锚点）与 `openSqlite: () => void`。**即使主引擎是 Postgres，SQLite 锚点依然存在**——投影、缓存、降级路径都靠它。

「一个 owner namespace 对应一个 admitted store UUID」这条来自报告原文：多 agent、多 namespace 时，同一个物理 Postgres 里有多少个逻辑库靠 namespace 区分，而不是靠 schema 名前缀。

## What This Page Does Not Cover

- 启动时定引擎那一步（`installGatewayDatabaseEngine`） → [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md)
- 会话的投影读 / 权威写分层 → [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)
- 记忆检索如何用 FTS5 / vec0 → [Memory](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Memory.md)
- 备份与恢复 → [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md)

## Corrections

旧 `Storage.md` 只写了一条线（「全部 SQLite」、`OPENCLAW_AGENT_SCHEMA_VERSION = 21`、`openclaw-agent-schema.sql` 933 行 46 张 STRICT 表），把 Postgres 当未来选项一句话带过。按 v2026.12.20 更正三处：

| 旧口径 | 本页结论 |
| :--- | :--- |
| 存储只有 SQLite | `databaseEngines: ["sqlite", "postgres"]`，五个 store 可切 |
| 引擎是全局开关 | 引擎是 **family 级**配置，同进程可混用 |
| agent schema 版本 21、933 行 | 最终版本 **48**、**976 行**；版本以"能力地板"形式分散在 16 个常量里 |
| Postgres 是"计划中" | DDL、迁移、能力、准入、可移植性报告都已生成入库，缺口以清单明示 |

## 读这一册要记住的三件事

1. **八个 store、一份契约、两个适配器**。引擎是 **family 级**配置而非全局开关，同进程可混用；`quarantine` / `managed-update` / `package-activation` 三个 store 永远只能 SQLite——隔离区与更新交接要在「主库已经坏了」时还能用。
2. **SQLite 的 DDL 是权威，Postgres 是生成物**。冲突时改 SQLite 再重新生成；迁移是「契约里的数据」（每条自带 `fromSchema` 与 `schema`），不是适配器里的脚本。
3. **「能跑」不等于「等价」**。可移植性报告逐项签了 139 张表 / 1,450 列，也把 `sqliteOnlyAllowList`（10 列，因 Postgres text 存不了 NUL）与 `pendingCapabilities`（60 项 FTS5）留成显式清单；三处结构性不等价（collation、rowid 语义、未覆盖范围）也在报告里写明。

## Links

- [OpenClaw 枢纽页](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) / [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)
- [Memory](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Memory.md) / [Process](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Process.md)

## Source Map

| 文件 | 内容 |
| :--- | :--- |
| `src/infra/database-engine/contract.ts` | `StoreSchema`、`DatabaseEngineAdapter`、`PostgresSchemaFragment` |
| `src/infra/database-engine/registry.ts` | 八个 store、`selectDatabaseEngine()`、`resolveDatabaseFamilyEngines()` |
| `src/infra/database-engine/policy.ts` | 四个 Postgres 超时 |
| `src/infra/database-engine/open.ts` | `EngineAdmission` 与准入 |
| `src/state/openclaw-agent-db-contract.ts` | 16 个能力地板常量 |
| `src/state/agent-database-path-discovery.ts` | 每 agent 一库与别名冲突 |
| `src/state/postgres-schema.generated/manifest.json` | 47 fragments、`minimumPostgresVersion: 16`、三张例外表 |
| `src/state/postgres-schema.generated/portability-report.md` | 账本与不等价清单 |
| `package.json` 的 `openclaw` 块 | `databaseEngines`、`postgresFamilies`、`schemaVersions` |

## References

- [OpenClaw 官方文档：Concepts（存储与 state 目录的对外说明）](https://github.com/openclaw/openclaw/tree/v2026.12.20/docs/concepts)
- [SQLite: STRICT Tables（权威 DDL 的声明方式）](https://sqlite.org/stricttables.html)
- [SQLite: WAL 与 `BEGIN IMMEDIATE`（写事务抢锁的策略依据）](https://sqlite.org/lang_transaction.html)
- [SQLite FTS5（全文检索扩展）](https://sqlite.org/fts5.html)
- [sqlite-vec（向量检索扩展）](https://github.com/asg017/sqlite-vec)
- [pgvector（Postgres 侧向量能力的对照实现）](https://github.com/pgvector/pgvector)
- [PostgreSQL: 全文检索与 `tsvector`（`pendingCapabilities` 在等的那个能力）](https://www.postgresql.org/docs/16/textsearch.html)
- [PostgreSQL: 字符集与 NUL 字节限制（`sqliteOnlyAllowList` 的根因）](https://www.postgresql.org/docs/16/sql-syntax-lexical.html)
