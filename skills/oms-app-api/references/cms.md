# CMS 内容创作、视频渲染与社媒发布

> 涵盖：CMS 图文/视频内容与修订、社媒发布/日历/重试/对账、社交账号与数据分析、视频渲染任务。共 **26** 个端点、**26** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

> **服务入口**　所有 CMS 请求使用同站 GTM 网关。CMS 文件上传走 `POST /gtm-api/v1/files/upload`，下载走 `GET /gtm-api/v1/files/{id}/download`。复用 OMS 身份和商户请求头。文件 ID 不能与普通 OMS 附件混用。

## 接口目录

- **CMS 内容管理**（7）
  - `GET /gtm-api/v1/cms/contents` — 分页查询 CMS 内容列表
  - `POST /gtm-api/v1/cms/contents` — 创建 CMS 内容
  - `GET /gtm-api/v1/cms/contents/{id}` — 获取 CMS 内容详情
  - `PUT /gtm-api/v1/cms/contents/{id}` — 更新 CMS 内容
  - `GET /gtm-api/v1/cms/contents/{id}/revisions` — 查询 CMS 内容历史修订记录
  - `POST /gtm-api/v1/cms/contents/media/videos` — 上传 CMS 视频媒体文件
  - `GET /gtm-api/v1/cms/contents/media/videos/{fileId}/playback` — 获取 CMS 视频播放信息
- **CMS 社交账号**（1）
  - `GET /gtm-api/v1/cms/social-accounts` — 查询已接入的社交账号列表
- **CMS 社媒发布**（9）
  - `GET /gtm-api/v1/cms/publications` — 分页查询 CMS 发布任务列表
  - `POST /gtm-api/v1/cms/publications` — 提交 CMS 社媒发布任务
  - `GET /gtm-api/v1/cms/publications/{id}` — 获取 CMS 发布任务详情
  - `POST /gtm-api/v1/cms/publications/{id}/cancel` — 取消 CMS 发布任务
  - `POST /gtm-api/v1/cms/publications/{id}/reconcile` — 对账刷新 CMS 发布任务结果
  - `POST /gtm-api/v1/cms/publications/{id}/retry` — 重试失败的 CMS 发布任务
  - `GET /gtm-api/v1/cms/publications/access` — CMS 发布入口连通性探测（兼容端点，通过认证即恒返回 true，不代表实际社媒接入或权限状态）
  - `GET /gtm-api/v1/cms/publications/by-request-key` — 按幂等 requestKey 查询已创建的发布任务 ID 列表
  - `GET /gtm-api/v1/cms/publications/calendar` — 按日期范围查询 CMS 发布日历
- **CMS 社媒分析**（1）
  - `GET /gtm-api/v1/cms/social-analytics/overview` — 查询社交账号数据分析概览
- **CMS 视频渲染任务**（8）
  - `GET /gtm-api/v1/cms/video-render-jobs` — 查询视频渲染任务列表
  - `POST /gtm-api/v1/cms/video-render-jobs` — 创建视频渲染任务
  - `GET /gtm-api/v1/cms/video-render-jobs/{id}` — 获取视频渲染任务详情
  - `POST /gtm-api/v1/cms/video-render-jobs/{id}/apply` — 将渲染完成的视频应用到内容草稿
  - `GET /gtm-api/v1/cms/video-render-jobs/{id}/download` — 下载渲染完成的视频文件
  - `POST /gtm-api/v1/cms/video-render-jobs/{id}/retry` — 重试失败的视频渲染任务
  - `GET /gtm-api/v1/cms/video-render-jobs/by-request-key` — 按 requestKey 查询视频渲染任务
  - `GET /gtm-api/v1/cms/video-render-jobs/capabilities` — 查询视频渲染引擎支持的能力配置

## 接口详情

### CMS 内容管理

#### `GET /gtm-api/v1/cms/contents` — 分页查询 CMS 内容列表
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`)
- **Response** (`RespData.data`): `RespPage<CmsModels.Content>`

#### `POST /gtm-api/v1/cms/contents` — 创建 CMS 内容
- **Body** (`application/json`, 必填): `CmsModels.SaveContent`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /gtm-api/v1/cms/contents/{id}` — 获取 CMS 内容详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CmsModels.Content`

#### `PUT /gtm-api/v1/cms/contents/{id}` — 更新 CMS 内容
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CmsModels.SaveContent`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /gtm-api/v1/cms/contents/{id}/revisions` — 查询 CMS 内容历史修订记录
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CmsModels.Revision[]`

#### `POST /gtm-api/v1/cms/contents/media/videos` — 上传 CMS 视频媒体文件
- **Body** (`multipart/form-data`, 必填):
  - `file*` (`file (binary)`)
- **Response** (`RespData.data`): `CmsModels.VideoUpload`

#### `GET /gtm-api/v1/cms/contents/media/videos/{fileId}/playback` — 获取 CMS 视频播放信息
- **Path 参数**: `fileId*` (`string (int64)`)
- **Response** (`RespData.data`): `CmsModels.VideoPlayback`

### CMS 社交账号

#### `GET /gtm-api/v1/cms/social-accounts` — 查询已接入的社交账号列表
- **Response** (`RespData.data`): `CmsModels.Account[]`

### CMS 社媒发布

#### `GET /gtm-api/v1/cms/publications` — 分页查询 CMS 发布任务列表
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `from` (`string (date-time)`)
  - `to` (`string (date-time)`)
  - `contentId` (`string (int64)`)
  - `keyword` (`string`)
  - `platforms` (`string[]`): repeat-key
  - `accountIds` (`string (int64)[]`): repeat-key
  - `statuses` (`string[]`): repeat-key
- **Response** (`RespData.data`): `RespPage<CmsModels.Publication>`

#### `POST /gtm-api/v1/cms/publications` — 提交 CMS 社媒发布任务
- **Body** (`application/json`, 必填): `CmsModels.Publish`
- **Response** (`RespData.data`): `string[]`

#### `GET /gtm-api/v1/cms/publications/{id}` — 获取 CMS 发布任务详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CmsModels.Publication`

#### `POST /gtm-api/v1/cms/publications/{id}/cancel` — 取消 CMS 发布任务
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /gtm-api/v1/cms/publications/{id}/reconcile` — 对账刷新 CMS 发布任务结果
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /gtm-api/v1/cms/publications/{id}/retry` — 重试失败的 CMS 发布任务
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `string`

#### `GET /gtm-api/v1/cms/publications/access` — CMS 发布入口连通性探测（兼容端点，通过认证即恒返回 true，不代表实际社媒接入或权限状态）
- **Response** (`RespData.data`): `boolean`

#### `GET /gtm-api/v1/cms/publications/by-request-key` — 按幂等 requestKey 查询已创建的发布任务 ID 列表
- **Query 参数**: `requestKey*` (`string`)
- **Response** (`RespData.data`): `string[]`

#### `GET /gtm-api/v1/cms/publications/calendar` — 按日期范围查询 CMS 发布日历
- **Query 参数**:
  - `start*` (`string (date)`)
  - `end*` (`string (date)`)
  - `timeZone*` (`string`)
  - `keyword` (`string`)
  - `platforms` (`string[]`): repeat-key
  - `accountIds` (`string (int64)[]`): repeat-key
  - `statuses` (`string[]`): repeat-key
- **Response** (`RespData.data`): `CmsModels.CalendarDay[]`

### CMS 社媒分析

#### `GET /gtm-api/v1/cms/social-analytics/overview` — 查询社交账号数据分析概览
- **Query 参数**:
  - `dateFrom*` (`string`): 开始日期（`YYYY-MM-DD`）
  - `dateTo*` (`string`): 结束日期（`YYYY-MM-DD`）
  - `timeZone` (`string`)
  - `platforms` (`string[]`): repeat-key
  - `socialAccountIds` (`string[]`): repeat-key
- **Response** (`RespData.data`): `CmsModels.SocialAnalytics`

### CMS 视频渲染任务

#### `GET /gtm-api/v1/cms/video-render-jobs` — 查询视频渲染任务列表
- **Query 参数**: `pageNum` (`int32`, 默认: `1`)；`pageSize` (`int32`, 默认: `10`)
- **Response** (`RespData.data`): `RespPage<CmsVideoRenderModels.Job>`

#### `POST /gtm-api/v1/cms/video-render-jobs` — 创建视频渲染任务
- **Body** (`application/json`, 必填): `CmsVideoRenderModels.Create`
- **Response** (`RespData.data`): `CmsVideoRenderModels.Job`

#### `GET /gtm-api/v1/cms/video-render-jobs/{id}` — 获取视频渲染任务详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CmsVideoRenderModels.Job`

#### `POST /gtm-api/v1/cms/video-render-jobs/{id}/apply` — 将渲染完成的视频应用到内容草稿
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CmsVideoRenderModels.Apply`
- **Response** (`RespData.data`): `CmsVideoRenderModels.Job`

#### `GET /gtm-api/v1/cms/video-render-jobs/{id}/download` — 下载渲染完成的视频文件
- **Path 参数**: `id*` (`string (int64)`)
- **Response**: 视频二进制流（文件下载）（非 `RespData` 信封）

#### `POST /gtm-api/v1/cms/video-render-jobs/{id}/retry` — 重试失败的视频渲染任务
- `canRetry=true` 提交 `{}` 继续处理。仅当 `retryAction=REGENERATE` 且用户确认再次消耗额度时提交 `{"action":"REGENERATE","expectedGenerationNo":1}`，轮次取自原任务。
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CmsVideoRenderModels.Job`

#### `GET /gtm-api/v1/cms/video-render-jobs/by-request-key` — 按 requestKey 查询视频渲染任务
- **Query 参数**: `requestKey*` (`string`)
- **Response** (`RespData.data`): `CmsVideoRenderModels.Job`

#### `GET /gtm-api/v1/cms/video-render-jobs/capabilities` — 查询视频渲染引擎支持的能力配置
- 传入当前租户和商户上下文，按模式查询服务。
- **Response** (`RespData.data`): `CmsVideoRenderModels.Capabilities`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `CmsModels.Account`
- `id` (`string`)
- `installationCode` (`string`)
- `externalAccountId` (`string`)
- `platform` (`string`)
- `displayName` (`string`)
- `status` (`string`)
- `publishingProvider` (`string`)
- `publishingEnabled` (`boolean`)
- `analyticsProvider` (`string`)
- `analyticsStatus` (`string`)
- `scopeEligible` (`boolean`)
- `canPublishVideo` (`boolean`)

#### `CmsModels.AnalyticsAccount`
- `socialAccountId` (`string`)
- `platform` (`string`)
- `displayName` (`string`)
- `followersAtEnd` (`int64 (number | string)`)
- `netFollowerGrowth` (`string (int64)`)
- `impressions` (`int64 (number | string)`)
- `engagements` (`int64 (number | string)`)
- `engagementRate` (`number`)
- `dataStatus` (`string`)
- `coverage` (`CmsModels.Coverage`)

#### `CmsModels.AnalyticsPlatform`
- `platform` (`string`)
- `impressions` (`int64 (number | string)`)
- `engagements` (`int64 (number | string)`)
- `engagementRate` (`number`)

#### `CmsModels.AnalyticsSummary`
- `followersAtEnd` (`int64 (number | string)`)
- `netFollowerGrowth` (`string (int64)`)
- `impressions` (`int64 (number | string)`)
- `engagements` (`int64 (number | string)`)
- `engagementRate` (`number`)

#### `CmsModels.AnalyticsTimeseriesPoint`
- `date` (`string`)
- `platform` (`string`)
- `followers` (`string (int64)`)
- `netFollowerGrowth` (`string (int64)`)
- `impressions` (`int64 (number | string)`)
- `engagements` (`int64 (number | string)`)
- `engagementRate` (`number`)

#### `CmsModels.CalendarDay`
- `date` (`string`)
- `total` (`int32`)
- `exceptionCount` (`int32`)
- `statusCounts` (`map<string, int32>`)
- `platformCounts` (`map<string, int32>`)
- `previews` (`CmsModels.PublicationPreview[]`)

#### `CmsModels.Content`
- `id` (`string`)
- `title` (`string`)
- `version` (`int32`)
- `revisionId` (`string`)
- `body` (`string`)
- `media` (`CmsModels.Media[]`)
- `updatedAt` (`string (date-time)`)

#### `CmsModels.Coverage`
- `expectedDays` (`int32`)
- `coveredDays` (`int32`)
- `missingDays` (`int32`)
- `completenessRate` (`number`)
- `missingDates` (`string[]`)

#### `CmsModels.Freshness`
- `dataThrough` (`string`)
- `lastFetchedAt` (`string`)
- `stale` (`boolean`)

#### `CmsModels.Media`
- `fileId` (`string`)
- `name` (`string`)
- `mimeType` (`string`)
- `size` (`int64 (number | string)`)
- `kind` (`string`)
- `durationMs` (`int64 (number | string)`)
- `width` (`int32`)
- `height` (`int32`)
- `posterFileId` (`string`)

#### `CmsModels.Publication`
- `id` (`string`)
- `publishBatchId` (`string`)
- `contentId` (`string`)
- `contentTitle` (`string`)
- `revisionNumber` (`int32`)
- `revisionId` (`string`)
- `accountId` (`string`)
- `accountDisplayName` (`string`)
- `platform` (`string`)
- `status` (`string`)
- `batchStatus` (`string`)
- `createdAt` (`string (date-time)`)
- `scheduledAt` (`string (date-time)`)
- `scheduleZone` (`string`)
- `executionId` (`string`)
- `externalPostId` (`string`)
- `externalPostUrl` (`string`)
- `error` (`string`)
- `previousPublicationId` (`string`)
- `body` (`string`)
- `media` (`CmsModels.Media[]`)

#### `CmsModels.PublicationPreview`
- `id` (`string`)
- `contentTitle` (`string`)
- `accountId` (`string`)
- `accountDisplayName` (`string`)
- `platform` (`string`)
- `status` (`string`)
- `scheduledAt` (`string (date-time)`)
- `mediaKind` (`string`)

#### `CmsModels.Publish`
- `revisionId*` (`string (int64)`)
- `accountIds*` (`string (int64)[]`)
- `scheduledAt` (`string (date-time)`)
- `scheduleZone*` (`string`)
- `requestKey` (`string`): 长度: [1, 64]

#### `CmsModels.Revision`
- `id` (`string`)
- `number` (`int32`)
- `body` (`string`)
- `media` (`CmsModels.Media[]`)
- `createdAt` (`string (date-time)`)

#### `CmsModels.SaveContent`
- `title*` (`string`): 长度: [0, 200]
- `body*` (`string`): 长度: [0, 10000]
- `fileIds*` (`string (int64)[]`)
- `version` (`int32`)

#### `CmsModels.SocialAnalytics`
- `configured` (`boolean`)
- `dataState` (`string`)
- `reportingTimeZone` (`string`)
- `coverage` (`CmsModels.Coverage`)
- `freshness` (`CmsModels.Freshness`)
- `summary` (`CmsModels.AnalyticsSummary`)
- `timeseries` (`CmsModels.AnalyticsTimeseriesPoint[]`)
- `accounts` (`CmsModels.AnalyticsAccount[]`)
- `platforms` (`CmsModels.AnalyticsPlatform[]`)

#### `CmsModels.VideoPlayback`
- `url` (`string`)
- `expiresAt` (`string`)

#### `CmsModels.VideoUpload`
- `fileId` (`string`)
- `name` (`string`)
- `mimeType` (`string`)
- `size` (`int64 (number | string)`)
- `durationMs` (`int64 (number | string)`)
- `width` (`int32`)
- `height` (`int32`)
- `posterFileId` (`string`)

#### `CmsVideoRenderModels.Apply`
- `targetContentId` (`string (int64)`)
- `expectedContentVersion` (`int32`)

#### `CmsVideoRenderModels.Capabilities`
- `ltxEnabled` (`boolean`)，兼容旧版 LTX 客户端
- `modes.TEXT`、`modes.IMAGE` 均包含 `enabled`、`model`、`audioMode`、`ratios`、`resolutions` 和 `durations`

#### `CmsVideoRenderModels.Create`
- `requestKey*` (`string`): 长度: [0, 64]
- `title*` (`string`): 长度: [0, 200]
- `body*` (`string`): 长度: [0, 10000]
- `renderSpec*` (`CmsVideoRenderModels.RenderSpec`)

#### `CmsVideoRenderModels.Job`
- `id` (`string`)
- `requestKey` (`string`)
- `status` (`string`): 枚举: `QUEUED | PREPARING | RENDERING | UPLOADING | READY_TO_APPLY | SUCCEEDED | FAILED`
- `attemptNo` (`int32`)
- `engineVersion` (`string`)
- `videoFileId` (`string`)
- `posterFileId` (`string`)
- `projectFileId` (`string`)
- `contentId` (`string`)
- `revisionId` (`string`)
- `errorCode` (`string`)
- `errorMessage` (`string`)
- `createdAt` (`string (date-time)`)
- `updatedAt` (`string (date-time)`)
- `finishedAt` (`string (date-time)`)
- `title` (`string`)
- `creationMode` (`string`): 枚举: `TEXT | IMAGE | FRAMES | GALLERY_LOCAL | GALLERY_AI`
- `model` (`string`)
- `generateAudio` (`boolean`)
- `width` (`int32`)
- `height` (`int32`)
- `totalDurationSeconds` (`number`)
- `completedShots` (`int32`)
- `totalShots` (`int32`)
- `failedShotIndex` (`int32`)
- `canRetry` (`boolean`)
- `retryAction`（`RESUME` 继续、`RETRY` 原模式重试、`REGENERATE` 需确认、`NONE` 暂停）与 `generationNo`（AIOP 生成轮次）
- `phase`、`currentSegment`、`totalSegments`（生成阶段与分段进度）
- `videoFile` (`CmsVideoRenderModels.VideoFile`)

#### `CmsVideoRenderModels.Output`
- AIOP 使用 `ratio`（auto、16:9、9:16、1:1、4:3、3:4）和 `resolution`（auto、480p、720p、1080p）。自动模式按首帧决定，处理前任务详情中的像素可能尚未确定。原片和成片最大 50 MiB。
- LTX 和旧请求使用 `width`、`height`，取 720×1280 或 1080×1920，可横竖互换。不要和档位参数混传。
- `fps` 固定 24
- `bitrateKbps` 为 500 至 8000 的整数

#### `CmsVideoRenderModels.RenderSpec`
- `scenes*` (`CmsVideoRenderModels.Scene[]`) 仅一项
- `output*` (`CmsVideoRenderModels.Output`)
- `creationMode*` 仅允许 `TEXT`、`IMAGE`，其他模式仅用于读取历史任务
- `model*` 取当前模式返回的 `model`。TEXT 和 IMAGE 新任务均使用 `aiop-local-video`。历史任务可能显示 `ltx-2-3-fast`。AIOP 的 `generateAudio` 表示保留成片声音。
- `generateAudio*` (`boolean`)

#### `CmsVideoRenderModels.Scene`
- 文生视频的 `fileId` 为 `null`，只用 `motion` 描述画面。AIOP 先生成首帧，进度为 `GENERATING_FIRST_FRAME`。图生视频须提供当前商户的一张图片 ID 字符串。
- `durationSeconds*` 在 AIOP 下为 1 至 60 的整数，推荐 15。LTX 取 6 至 20 之间的偶数。
- `caption` 可选，最多 500 字符
- `motion*` 必填，AIOP 最多 20000 字符，LTX 最多 5000 字符。

#### `CmsVideoRenderModels.VideoFile`
- `name` (`string`)
- `size` (`int64 (number | string)`)
