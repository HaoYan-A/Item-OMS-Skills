# CMS 内容创作、视频渲染与社媒发布

> 涵盖：CMS 图文/视频内容与修订、社媒发布/日历/重试/对账、社交账号与数据分析、视频渲染任务。共 **26** 个端点、**26** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

> **迁移与只读提示**：在启用 `OMS_CMS_LEGACY_READ_ONLY=true` 切换至独立 GTM 服务的环境中，原 `/app-api/v1/cms/**` 的写操作（非 `GET`/`HEAD`/`OPTIONS`）将被拦截并返回业务码 `405`，此时请改走同域 `/gtm-api/v1/cms/**`。

## 接口目录

- **CMS 内容管理**（7）
  - `GET /app-api/v1/cms/contents` — 分页查询 CMS 内容列表
  - `POST /app-api/v1/cms/contents` — 创建 CMS 内容
  - `GET /app-api/v1/cms/contents/{id}` — 获取 CMS 内容详情
  - `PUT /app-api/v1/cms/contents/{id}` — 更新 CMS 内容
  - `GET /app-api/v1/cms/contents/{id}/revisions` — 查询 CMS 内容历史修订记录
  - `POST /app-api/v1/cms/contents/media/videos` — 上传 CMS 视频媒体文件
  - `GET /app-api/v1/cms/contents/media/videos/{fileId}/playback` — 获取 CMS 视频播放信息
- **CMS 社交账号**（1）
  - `GET /app-api/v1/cms/social-accounts` — 查询已接入的社交账号列表
- **CMS 社媒发布**（9）
  - `GET /app-api/v1/cms/publications` — 分页查询 CMS 发布任务列表
  - `POST /app-api/v1/cms/publications` — 提交 CMS 社媒发布任务
  - `GET /app-api/v1/cms/publications/{id}` — 获取 CMS 发布任务详情
  - `POST /app-api/v1/cms/publications/{id}/cancel` — 取消 CMS 发布任务
  - `POST /app-api/v1/cms/publications/{id}/reconcile` — 对账刷新 CMS 发布任务结果
  - `POST /app-api/v1/cms/publications/{id}/retry` — 重试失败的 CMS 发布任务
  - `GET /app-api/v1/cms/publications/access` — CMS 发布入口连通性探测（兼容端点，通过认证即恒返回 true，不代表实际社媒接入或权限状态）
  - `GET /app-api/v1/cms/publications/by-request-key` — 按幂等 requestKey 查询已创建的发布任务 ID 列表
  - `GET /app-api/v1/cms/publications/calendar` — 按日期范围查询 CMS 发布日历
- **CMS 社媒分析**（1）
  - `GET /app-api/v1/cms/social-analytics/overview` — 查询社交账号数据分析概览
- **CMS 视频渲染任务**（8）
  - `GET /app-api/v1/cms/video-render-jobs` — 查询视频渲染任务列表
  - `POST /app-api/v1/cms/video-render-jobs` — 创建视频渲染任务
  - `GET /app-api/v1/cms/video-render-jobs/{id}` — 获取视频渲染任务详情
  - `POST /app-api/v1/cms/video-render-jobs/{id}/apply` — 将渲染完成的视频应用到内容草稿
  - `GET /app-api/v1/cms/video-render-jobs/{id}/download` — 下载渲染完成的视频文件
  - `POST /app-api/v1/cms/video-render-jobs/{id}/retry` — 重试失败的视频渲染任务
  - `GET /app-api/v1/cms/video-render-jobs/by-request-key` — 按 requestKey 查询视频渲染任务
  - `GET /app-api/v1/cms/video-render-jobs/capabilities` — 查询视频渲染引擎支持的能力配置

## 接口详情

### CMS 内容管理

#### `GET /app-api/v1/cms/contents` — 分页查询 CMS 内容列表
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`)
- **Response** (`RespData.data`): `RespPage<CmsModels.Content>`

#### `POST /app-api/v1/cms/contents` — 创建 CMS 内容
- **Body** (`application/json`, 必填): `CmsModels.SaveContent`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/cms/contents/{id}` — 获取 CMS 内容详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CmsModels.Content`

#### `PUT /app-api/v1/cms/contents/{id}` — 更新 CMS 内容
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CmsModels.SaveContent`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/cms/contents/{id}/revisions` — 查询 CMS 内容历史修订记录
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CmsModels.Revision[]`

#### `POST /app-api/v1/cms/contents/media/videos` — 上传 CMS 视频媒体文件
- **Body** (`multipart/form-data`, 必填):
  - `file*` (`file (binary)`)
- **Response** (`RespData.data`): `CmsModels.VideoUpload`

#### `GET /app-api/v1/cms/contents/media/videos/{fileId}/playback` — 获取 CMS 视频播放信息
- **Path 参数**: `fileId*` (`string (int64)`)
- **Response** (`RespData.data`): `CmsModels.VideoPlayback`

### CMS 社交账号

#### `GET /app-api/v1/cms/social-accounts` — 查询已接入的社交账号列表
- **Response** (`RespData.data`): `CmsModels.Account[]`

### CMS 社媒发布

#### `GET /app-api/v1/cms/publications` — 分页查询 CMS 发布任务列表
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

#### `POST /app-api/v1/cms/publications` — 提交 CMS 社媒发布任务
- **Body** (`application/json`, 必填): `CmsModels.Publish`
- **Response** (`RespData.data`): `string[]`

#### `GET /app-api/v1/cms/publications/{id}` — 获取 CMS 发布任务详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CmsModels.Publication`

#### `POST /app-api/v1/cms/publications/{id}/cancel` — 取消 CMS 发布任务
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/cms/publications/{id}/reconcile` — 对账刷新 CMS 发布任务结果
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/cms/publications/{id}/retry` — 重试失败的 CMS 发布任务
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `string`

#### `GET /app-api/v1/cms/publications/access` — CMS 发布入口连通性探测（兼容端点，通过认证即恒返回 true，不代表实际社媒接入或权限状态）
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/cms/publications/by-request-key` — 按幂等 requestKey 查询已创建的发布任务 ID 列表
- **Query 参数**: `requestKey*` (`string`)
- **Response** (`RespData.data`): `string[]`

#### `GET /app-api/v1/cms/publications/calendar` — 按日期范围查询 CMS 发布日历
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

#### `GET /app-api/v1/cms/social-analytics/overview` — 查询社交账号数据分析概览
- **Query 参数**:
  - `dateFrom*` (`string`): 开始日期（`YYYY-MM-DD`）
  - `dateTo*` (`string`): 结束日期（`YYYY-MM-DD`）
  - `timeZone` (`string`)
  - `platforms` (`string[]`): repeat-key
  - `socialAccountIds` (`string[]`): repeat-key
- **Response** (`RespData.data`): `CmsModels.SocialAnalytics`

### CMS 视频渲染任务

#### `GET /app-api/v1/cms/video-render-jobs` — 查询视频渲染任务列表
- **Query 参数**: `pageNum` (`int32`, 默认: `1`)；`pageSize` (`int32`, 默认: `10`)
- **Response** (`RespData.data`): `RespPage<CmsVideoRenderModels.Job>`

#### `POST /app-api/v1/cms/video-render-jobs` — 创建视频渲染任务
- **Body** (`application/json`, 必填): `CmsVideoRenderModels.Create`
- **Response** (`RespData.data`): `CmsVideoRenderModels.Job`

#### `GET /app-api/v1/cms/video-render-jobs/{id}` — 获取视频渲染任务详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CmsVideoRenderModels.Job`

#### `POST /app-api/v1/cms/video-render-jobs/{id}/apply` — 将渲染完成的视频应用到内容草稿
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CmsVideoRenderModels.Apply`
- **Response** (`RespData.data`): `CmsVideoRenderModels.Job`

#### `GET /app-api/v1/cms/video-render-jobs/{id}/download` — 下载渲染完成的视频文件
- **Path 参数**: `id*` (`string (int64)`)
- **Response**: 视频二进制流（文件下载）（非 `RespData` 信封）

#### `POST /app-api/v1/cms/video-render-jobs/{id}/retry` — 重试失败的视频渲染任务
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CmsVideoRenderModels.Job`

#### `GET /app-api/v1/cms/video-render-jobs/by-request-key` — 按 requestKey 查询视频渲染任务
- **Query 参数**: `requestKey*` (`string`)
- **Response** (`RespData.data`): `CmsVideoRenderModels.Job`

#### `GET /app-api/v1/cms/video-render-jobs/capabilities` — 查询视频渲染引擎支持的能力配置
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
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
- `ltxEnabled` (`boolean`)

#### `CmsVideoRenderModels.Create`
- `requestKey*` (`string`): 长度: [0, 64]
- `title*` (`string`): 长度: [0, 200]
- `body*` (`string`): 长度: [0, 10000]
- `targetContentId` (`string (int64)`)
- `expectedContentVersion` (`int32`)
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
- `videoFile` (`CmsVideoRenderModels.VideoFile`)

#### `CmsVideoRenderModels.Output`
- `width` (`int32`): 范围: [320, 1920]
- `height` (`int32`): 范围: [320, 1920]
- `fps` (`int32`): 范围: [24, 30]
- `bitrateKbps` (`int32`): 范围: [500, 8000]

#### `CmsVideoRenderModels.RenderSpec`
- `scenes*` (`CmsVideoRenderModels.Scene[]`)
- `audioFileId` (`string (int64)`)
- `output*` (`CmsVideoRenderModels.Output`)
- `creationMode` (`string`): 枚举: `TEXT | IMAGE | FRAMES | GALLERY_LOCAL | GALLERY_AI`
- `model` (`string`): 长度: [0, 64]
- `generateAudio` (`boolean`)
- `lastFrameFileId` (`string (int64)`)

#### `CmsVideoRenderModels.Scene`
- `fileId` (`string (int64)`)
- `durationSeconds` (`number`): 范围: [1, 30]
- `caption` (`string`): 长度: [0, 500]
- `motion` (`string`): 长度: [0, 5000]

#### `CmsVideoRenderModels.VideoFile`
- `name` (`string`)
- `size` (`int64 (number | string)`)
