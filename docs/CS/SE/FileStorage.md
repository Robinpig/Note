## Introduction

文件存储与图床要同时解决四段链路：**上传**（大文件、分片、断点续传、秒传）、**存储**（去重、成本、生命周期）、**分发**（CDN、鉴权、防盗链）、**处理**（压缩、缩略图、转码、审核、隐私清理）。它看起来像“接一个对象存储就完了”，真正容易出事故的是上传会话、权限与审核。

读这一页前先校准三处直觉：

- **文件字节不要过业务服务器**：应用只负责签票（鉴权、配额、类型限制）和记元数据，客户端拿预签名 URL 直接读写对象存储；否则大文件上传会把应用带宽和连接打满。
- **内容寻址一举三得**：对象 key 用内容哈希（sha256）→ 天然去重（秒传）+ 文件名不可变（CDN 可以永久缓存）+ 校验完整性。
- **直传绕过了网关**：审核、病毒扫描、转码和权限必须在“签票时”与“消费时”两端设卡，不能假设请求都经过业务入口。

## Requirement Checklist

| 需求项 | 要问的问题 | 本案例取值（假设） |
| :-- | :-- | :-- |
| 业务对象 | 图片、短视频还是通用文件？大小限制 | 图床 + 通用附件；单文件 ≤ 100 MB，支持视频 |
| 上传量 | 日上传数量、平均大小、峰值 | 日上传 200 万张，平均 300 KB；峰值 200 QPS |
| 下载与分发 | 日下载量、是否公开、CDN 比例 | 日下载 20 亿次；公共图可匿名访问，私有文件要签名 |
| 功能 | 分片、断点续传、秒传、缩略图、审核 | 全部需要；视频转码与首帧图；先审后发（未审不可公开） |
| 安全与隐私 | EXIF、违规内容、山寨站盗链、越权访问 | 去除 EXIF 位置信息；内容审核；私有文件签名 URL + 防盗链 |
| 生命周期 | 保留多久、如何降本、删除要求 | 公开文件长期保留；未完成分片 7 天清理；删除可彻底回收 |

## Capacity Estimate

按假设值用 [Capacity](/docs/CS/SE/Capacity.md) 的骨架算一遍：

| 指标 | 计算 | 结果 |
| :-- | :-- | :-- |
| 平均上传 QPS | 200 万 ÷ 86,400 | 约 23，峰值约 200 |
| 日新增存储 | 200 万 × 300 KB | 约 600 GB/天 |
| 5 年原始存储 | 600 GB × 365 × 5 | 约 1.1 PB；三副本约 3.3 PB（去重后更低） |
| 元数据量 | 200 万条/天 × 约 1 KB | 约 2 GB/天，热数据放关系库 / KV |
| 平均下载 QPS | 20 亿 ÷ 86,400 | 约 2.3 万，峰值约 10 万 |
| CDN 回源 QPS | 回源率 2% | 峰值约 2,000 |
| CDN 出口带宽 | 10 万 QPS × 300 KB × 8 | 约 240 Gbps（靠 CDN 吸收） |
| 上传峰值带宽 | 200 × 300 KB | 约 60 MB/s（直传不占应用带宽） |

结论：**上传 QPS 很小但字节量大**（必须直传对象存储），**下载流量巨大**（必须靠 CDN 边缘缓存），应用侧真正的压力在元数据与上传会话，而不是文件字节。

## API Shape

| 接口 | 语义 | 说明 |
| :-- | :-- | :-- |
| `initUpload(fileName, size, sha256, partSize?)` | 申请上传会话 | 返回 `uploadId`、`exists`（秒传命中）、已上传分片列表、预签名 URL |
| `PUT <presigned-url>` | 直传分片 / 整个文件 | 客户端直连对象存储；URL 短时效并绑定大小与类型 |
| `completeUpload(uploadId, parts)` | 合并并完成上传 | 服务端校验分片 ETag/大小与哈希，置为待审 |
| `GET /f/{hash}.{ext}` | 公共文件访问 | CDN 边缘缓存，文件名不可变 |
| `GET /file/{id}/signed-url` | 私有文件签名地址 | 短时效、绑定用户与 IP（可选），防盗链 |
| `DELETE /file/{id}` | 删除文件 | 元数据先下线，引用计数归零后异步回收对象 |

## Architecture

![文件上传直传、合并、审核与分发链路](/docs/CS/SE/img/filestorage-upload.svg)

<p>图 1. 文件上传与分发链路：客户端向业务服务申请上传会话，元数据服务记录文件与分片并签发预签名 URL；客户端分片直传对象存储，完成后合并校验并进入异步审核、压缩与转码，状态变为可用后经 CDN 分发。</p>

**申请与签票**：客户端先算文件 sha256（大文件按分片或抽样 + 最终全量校验），调 `initUpload` → 业务服务校验登录态、上传配额、文件类型与大小 → 查是否可秒传 → 新建上传会话与分片表，返回预签名 URL（有效期通常 15 分钟，绑定 content-type 与大小范围）。

**直传与断点续传**：客户端并发 `PUT` 分片到对象存储；网络中断后再次调 `initUpload`，服务端返回已完成分片列表，客户端只补传缺少的分片。对象存储侧有分片上传会话与分片清单，服务端 `completeUpload` 时做 list parts 与拼装。

**合并与校验**：`completeUpload` 校验分片数量、大小与 ETag，必要时做全量或抽样校验（sha256 / CRC）；幂等处理同一 `uploadId` 的重复完成请求；通过后置文件状态为 `PENDING_REVIEW`，写入对象存储事件或发消息触发后续处理。

**异步处理与状态机**：审核（图片 / 视频内容安全）→ 图片压缩、生成缩略图、视频转码与首帧图 → 去除 EXIF 位置等隐私信息 → 状态 `ACTIVE`（可用）或 `REJECTED`（拒绝并通知）；未审核通过的文件不可公开分享。之后经 CDN 分发：公共文件走不可变 URL 长缓存；私有文件走签名 URL 与 CDN 鉴权。

## Data and Consistency

**对象 key 设计**：用内容寻址 `/{sha256前2位}/{sha256前4位}/{sha256}.{ext}`，同一个 blob 只有一份；key 不可变，CDN 可设置长期 `Cache-Control: immutable`，删除只需元数据下线 + CDN purge + 对象 GC。小文件可直接单次 PUT，大文件走分片上传（如 5–16 MB 一片）。

**秒传与去重**：用户文件记录与 blob 分离——文件记录保存文件名、归属、权限、业务标签；blob 保存实际对象与引用计数。秒传前必须校验权限：只在“同一租户内”或“已授权可访问”的范围去重，避免通过“是否秒传成功”探测别人是否存在某文件；引用计数用原子更新（或 DB 事务），最后一个引用删除才回收对象。内容级去重可进一步按相似图片做（可选，成本更高）。

**上传会话与状态机**：`uploadId` 对应一条上传记录与若干分片记录，状态 `UPLOADING → MERGING → PENDING_REVIEW → ACTIVE / REJECTED`，删除为 `DELETED`。所有流转用 `WHERE status = 旧状态` 的 CAS；未完成的上传会话与残留分片用对象存储生命周期规则（如 7 天）自动清理，也要有定时任务清理过期元数据。

**一致性**：先写对象（或先完成分片）再写元数据，元数据可能短暂落后 → 用对象存储事件 / 完成回调推进状态；孤儿对象用清单对账（存储清单 vs 元数据表）定期清理，元数据缺对象则标记异常。合并失败可重试且幂等；同一 `uploadId` 并发 complete 只允许一次成功。

**审核与安全**：签票时校验扩展名与 MIME 白名单、大小上限、每用户上传配额；直传后由对象存储事件触发病毒扫描与内容审核，审核结果回写状态；图片重新编码以去除 EXIF（含 GPS 定位）、防止多格式拼接绕过；公开与私有严格区分，私有文件不放在可猜测的公共路径；防盗链用签名 URL、Referer 白名单与 CDN 鉴权；预签名 URL 泄露风险用短有效期 + 绑定请求条件 + 一次性使用控制。

**成本与生命周期**：热数据标准存储 → 低频/温存储 → 冷归档，按访问频次分层；缩略图由图片处理服务或 CDN 边缘按需生成并缓存；大视频先转码再分发；按“存储量 + 流量 + 处理次数”分账；删除按“元数据下线 → CDN purge → 对象异步 GC → 备份到期”推进。

## Multipart Upload Protocol

**分片大小**：对象存储普通分片上限通常为 10,000 片、单片 5 MB–5 GB。动态选片：`partSize = max(5 MB, ceil(fileSize / 10000))`，再向上取整到 1 MB。100 MB 文件 → 5 MB × 20 片；5 GB 文件 → 约 5.4 MB × 1000 片；大文件实际常用 8–16 MB 一片并发上传，在“失败重传成本”和“请求数”之间取平衡。

**会话交互**：

| 接口 / 步骤 | 请求要点 | 响应 / 服务端动作 |
| :-- | :-- | :-- |
| `initUpload` | `fileName`、`size`、`sha256`、可选 `partSize`；鉴权 + 配额 + 类型校验 | 命中秒传返回 `{exists: true, fileId}`；否则创建 `uploadId`、返回预签名 URL 列表（或按需签发）与 `uploadedParts[]` |
| `PUT part` | 客户端直传对象存储，携带 `partNumber` | 对象存储返回 ETag；客户端记录 `(partNumber, etag, size)` |
| 重试 `initUpload` | 同一 `sha256` + `fileName` | 幂等返回同一 `uploadId` 与已上传分片列表，客户端只补缺片 |
| `completeUpload` | `uploadId` + `parts[]`；服务端校验 ETag、大小、片数 | 合并对象 → 校验哈希 → 写文件记录 → 状态 `PENDING_REVIEW` → 触发审核 / 转码 |
| `abortUpload` | `uploadId` | 取消分片上传并清理已上传分片；生命周期规则 7 天兜底清理未完成会话 |
| `queryUpload` | `uploadId` | 返回上传 / 审核状态与失败原因 |

`initUpload` 响应示例（未命中秒传时）：

```json
{
  "uploadId": "up_9f2c8a...",
  "partSize": 5242880,
  "uploadedParts": [],
  "presignedUrls": [
    {"partNumber": 1, "url": "https://oss.example.com/...&sig=...", "expiresIn": 900}
  ]
}
```

**预签名 URL 约束**：有效期 15 分钟（大文件可续签）；绑定 `Content-Type`、大小上限与对象 key；每个分片单独签发、只允许 PUT 对应分片；过期或失败后重新 `initUpload` 续签，不要发放长期有效 URL。**断点续传**：客户端本地保存 `uploadId`、`partSize` 与已完成分片；重启或断网后重新 `initUpload` 比对服务端已传列表，只补缺片；并发度 3–4，单片失败按指数退避重试。

## Metadata Schema and State Machine

| 表 | 关键字段 | 约束 / 索引 |
| :-- | :-- | :-- |
| `blob` | `sha256`(PK), `storage_key`, `size`, `mime`, `ref_count`, `created_at` | PK `sha256`；`ref_count >= 0` |
| `file` | `id`(PK), `tenant_id`, `owner_id`, `blob_sha256`, `file_name`, `status`, `visibility`, `review_result`, `created_at` | 索引(`tenant_id`, `created_at`)、(`blob_sha256`) |
| `upload_session` | `upload_id`(PK), `tenant_id`, `owner_id`, `sha256`, `size`, `part_size`, `status`, `file_id`, `created_at`, `updated_at` | 索引(`status`, `updated_at`) |
| `upload_part` | `upload_id`, `part_number`, `etag`, `size`, `status` | PK(`upload_id`, `part_number`) |

**文件状态机**：`UPLOADING → MERGING → PENDING_REVIEW → ACTIVE / REJECTED → DELETED`（`ACTIVE` 被举报后可转 `REJECTED`）。所有流转用 CAS：`UPDATE file SET status = ? WHERE id = ? AND status = ?`；`completeUpload` 幂等：对同一 `uploadId` 的并发完成请求只允许一个把状态从 `MERGING` 推进，其余直接返回当前状态。

**元数据与对象的一致性**：写顺序是“对象完成 → 元数据落库”，中间可能产生孤儿对象或孤儿记录，用清单对账兜底修复。对外 URL 只暴露不可枚举的 `fileId`（公共文件可用内容哈希），私有文件访问先查 `file` 权限再签临时 URL。

## Dedup, Reference Counting and GC

- **内容去重**：`blob` 以 `sha256` 唯一；上传完成时若 `blob` 已存在则不重复存储，只新建 `file` 记录并把引用计数 +1。
- **引用计数增减用原子 SQL**：

```sql
UPDATE blob SET ref_count = ref_count + 1 WHERE sha256 = ?;

UPDATE blob SET ref_count = ref_count - 1 WHERE sha256 = ? AND ref_count > 0;
-- 影响行数为 0 说明引用计数异常，告警且不删除对象
```

- **跨租户边界**：去重只在同一租户内或平台内部静默进行；跨租户“秒传”会泄露“该文件是否存在”，默认关闭。确实要共享 blob 时，元数据不暴露来源：命中后照常创建自己的 `file` 记录，不告诉用户是从别人的文件秒传而来。
- **并发竞态**：两个请求同时上传同一 `sha256`，对象 key 相同、内容等价，`INSERT ... ON DUPLICATE KEY UPDATE ref_count = ref_count + 1` 处理 `blob` 记录；**校验完成之前**不要把对象暴露为可用 blob，避免半成品对象被引用。
- **GC**：删除文件 → `file.status = DELETED`（立即 404）→ `ref_count - 1` → 归零标记 `blob` 待删 → 异步删除对象；每日跑“孤儿对象清理”（对象存储清单 − `blob` 表）与“孤儿记录清理”（`file` 指向不存在的 `blob`）。若开启了对象存储多版本，所有历史版本要一并清理，否则删了主版本仍占空间且可被恢复。

## Security Pipeline and Signed Access

| 环节 | 风险 | 控制 |
| :-- | :-- | :-- |
| 签票 | 超大文件、恶意文件、配额盗刷 | 登录态 + 租户上传配额 + 类型 / 大小白名单 + 频率限制 |
| 直传 | 绕过网关与 WAF | 预签名 URL 绑定大小、类型与对象 key，短时效；桶策略禁止公开写、禁止列目录 |
| 上传后 | 病毒、违规图片 / 视频、EXIF 泄露位置 | 对象存储事件触发病毒扫描、内容审核、重编码去 EXIF、视频转码；审核通过前不可公开访问 |
| 访问 | 私有文件越权、盗链 | 私有文件由 API 鉴权后签发短时效 URL；公共资源加防盗链（Referer 白名单 / URL 鉴权） |
| 删除 | 缓存、CDN、备份残留 | 元数据先下线 → CDN purge → 对象删除；隐私投诉走加急通道 |

**签名 URL**：`https://cdn.example.com/f/{fileId}?expire=1790003600&sig=HMAC(path + expire + tenantId + secret)`；服务端校验 `expire` 与 HMAC，文件为私有类型时再校验当前用户权限（或在签发前校验）。有效期 5–15 分钟，前端在到期前刷新，不签发永久链接。

**内容审核策略**：公开图片 / 视频采用“先审后发”（`ACTIVE` 前不得公开分享）；社交类可“先发后审”（仅作者可见，审核通过后对他人可见）。审核失败 `REJECTED` 要通知作者并支持申诉复检，审核日志留痕。**其他防线**：图片重新编码去 EXIF 且防“图片马 / 多格式拼接”；视频先转码再对外；下载响应带 `Content-Disposition: attachment`、`X-Content-Type-Options: nosniff` 防 XSS；SVG 等可执行内容强制下载或直接拒绝。

## CDN, Lifecycle and Cost

缓存与失效策略：

| 资源 | 文件名 / URL | `Cache-Control` | 说明 |
| :-- | :-- | :-- | :-- |
| 公共图片 | `/{sha256}.{ext}` | `public, max-age=31536000, immutable` | 内容变了哈希就变，无需 purge |
| 缩略图 / 转码结果 | 原哈希 + 规格后缀 | 同上 | 规格作为 key 的一部分 |
| 私有文件 | 带过期签名的 URL | `private, max-age=0` 或短缓存 | 边缘校验签名或直接回源鉴权 |
| 删除 / 违规下架 | 同一 URL | — | 元数据先 404 → CDN purge（按 URL / 路径）→ 对象删除 |

**存储分层**：近 30 天热数据用标准存储；1–12 个月转低频；更早转归档。按访问频次（可从 CDN 日志统计）自动迁移，迁移不改对象 key。**成本估算**：日增 600 GB → 5 年 1.1 PB；按标准存储约 0.12 元/GB·月、低频约 0.08、归档约 0.03（示意价）估算，成本随冷热比例显著变化；租户内去重与缩略图可同时降低存储与带宽。

**带宽与回源**：CDN 峰值带宽 = 峰值 QPS × 平均对象大小 × 8；回源率控制在个位数百分比，大促活动可提前预热热门资源。**图片处理**：边缘缩放、转 WebP / AVIF，注意按处理次数计费与缓存命中率，热门缩略图可预生成。

## Walkthrough: 60 MB 视频上传、审核与分发

| 步骤 | 动作 | 结果 |
| :-- | :-- | :-- |
| 1 | 客户端选中 60 MB 视频，计算 sha256，调 `initUpload` | 返回 `uploadId`、`partSize = 5 MB`（共 12 片）与预签名 URL |
| 2 | 客户端并发上传 4 片，第 7 片网络失败重试 2 次 | 分片 ETag 逐片记录，失败只补传该片 |
| 3 | 全部传完调 `completeUpload(uploadId, parts)` | 服务端校验 12 片，合并对象，校验哈希，`file` 置 `PENDING_REVIEW` |
| 4 | 对象存储事件触发病毒扫描、内容审核、转码 | 通过 → 生成转码版本与封面 → `ACTIVE`；不通过 → `REJECTED` 并通知作者 |
| 5 | 作者分享链接 | 公共视频走 CDN 哈希 URL 长缓存；私有视频通过 API 获取 15 分钟签名 URL |
| 异常 | 客户端放弃上传 | 7 天后生命周期规则清理未完成分片，定时任务清理 `upload_session` |
| 删除 | 作者删除视频 | `file` 置 `DELETED` → `ref_count - 1` → 归零后对象异步删除 → CDN purge |

## Tuning and Trade-offs

| 决策点 | 可选项 | 建议 |
| :-- | :-- | :-- |
| 上传路径 | 应用中转 / 预签名直传 | 一律直传；小于 5 MB 的文件可单次直传免分片 |
| 分片大小 | 5 MB / 8–16 MB / 自适应 | 5 MB 起步，大文件 8–16 MB；按 `max(5 MB, size / 10000)` 校验上限 |
| 上传会话存储 | DB / Redis | DB 便于对账；热会话可缓存 Redis，状态变更以 DB 为准 |
| 去重范围 | 全局 / 租户内 / 不去重 | 默认租户内；跨租户默认关闭以防存在性泄露 |
| 审核模式 | 先审后发 / 先发后审 | 公开社区严格先审后发；私密场景可先发后审 |
| 存储类型 | 标准 / 低频 / 归档 / 自动分层 | 用生命周期规则自动下沉；删除时同步清理所有版本 |
| 公开访问 | 公开桶 / CDN 鉴权 | 公共资源公开只读 + 防盗链；私有资源专用桶 + 签名回源 |

## Failure Modes

| 症状 | 根因 | 防线 |
| :-- | :-- | :-- |
| 上传到一半失败无法续传 | 客户端未记录分片，或服务端不返回已传列表 | 分片级 ETag 记录，`initUpload` 返回已上传分片；对象存储生命周期清理残留 |
| 大文件合并失败或耗时过长 | 串行合片、分片大小不合理、网络抖动 | 服务端合并 + 幂等重试；合理分片大小；合并进度可查询 |
| 秒传泄露别人文件是否存在 | 跨租户去重且直接返回“已存在” | 只在本租户或已授权范围去重；跨租户不提示存在性 |
| 违规内容被公开访问 | 直传绕过审核，或审核未过就发 URL | 上传后审核前状态不可公开；公开访问只认 `ACTIVE`；举报下架与封禁 |
| 私有文件被越权访问 | URL 未带签名、签名长期有效、可枚举 | 签名 URL 短有效期 + 绑定资源与权限；随机 ID；服务端鉴权；防盗链 |
| 删除后文件仍能访问 | CDN 缓存、备份、引用计数未归零 | 元数据先下线返回 404 → CDN purge → 引用计数归零异步 GC |
| 存储费用失控 | 大文件不限大小、冷数据不迁、残留分片不清 | 上传配额与大小限制、生命周期分层、残留清理与成本告警 |
| 图片带 GPS 位置被泄露 | 原样保留 EXIF 直接分发 | 上传处理阶段重新编码去 EXIF，缩略图与原图一并处理 |

## Links

- [SystemDesign](/docs/CS/SE/SystemDesign.md)
- [Capacity](/docs/CS/SE/Capacity.md)
- [Cache](/docs/CS/SE/Cache.md)
- [Security Engineering](/docs/CS/SE/Security_Engineering.md)
- [Reliability](/docs/CS/SE/Reliability.md)
- [Evolution](/docs/CS/SE/Evolution.md)

## References

1. [Amazon S3: Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
2. [Amazon S3: Multipart Upload Overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
3. [MDN: Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control)
4. [MDN: Content-Disposition](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Disposition)
5. [MinIO Documentation](https://min.io/docs/minio/linux/index.html)