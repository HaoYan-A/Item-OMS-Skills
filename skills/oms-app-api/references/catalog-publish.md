# 商品渠道发布与仓库推送

> 涵盖：多渠道商品发布草稿/预览/提交/任务监控、仓库商品推送设置与执行。共 **28** 个端点、**54** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **Catalog 商品推送**（20）
  - `GET /app-api/v1/catalog/channel-publish` — 商品推送批次分页查询
  - `POST /app-api/v1/catalog/channel-publish` — 推送 OMS 商品到销售渠道
  - `GET /app-api/v1/catalog/channel-publish/{batchId}` — 商品推送批次详情
  - `POST /app-api/v1/catalog/channel-publish/context-form` — 查询授权目标的上下文发布表单
  - `POST /app-api/v1/catalog/channel-publish/drafts` — 创建或复用商品店铺发布草稿
  - `GET /app-api/v1/catalog/channel-publish/drafts/{jobId}` — 查询发布草稿或冻结发布内容
  - `PUT /app-api/v1/catalog/channel-publish/drafts/{jobId}` — 保存发布草稿，不执行插件
  - `POST /app-api/v1/catalog/channel-publish/drafts/{jobId}/cancel` — 取消未提交草稿并保留记录
  - `POST /app-api/v1/catalog/channel-publish/drafts/{jobId}/preview` — 预览当前草稿版本
  - `POST /app-api/v1/catalog/channel-publish/drafts/{jobId}/submit` — 确认预览并提交发布草稿
  - `POST /app-api/v1/catalog/channel-publish/drafts/batch` — 创建或复用商品店铺发布草稿
  - `GET /app-api/v1/catalog/channel-publish/field-schema` — 查询当前店铺商品发布规格与属性定义
  - `GET /app-api/v1/catalog/channel-publish/forms` — 查询商品发布动态表单定义
  - `POST /app-api/v1/catalog/channel-publish/preview` — 预览 OMS 商品发布 payload
  - `GET /app-api/v1/catalog/channel-publish/product-summaries` — 批量查询商品的店铺发布摘要
  - `POST /app-api/v1/catalog/channel-publish/readiness` — 检查 OMS 商品发布就绪状态
  - `GET /app-api/v1/catalog/channel-publish/summary` — 日志中心汇总：时间窗内的发布批次量、结局构成与最近记录
  - `GET /app-api/v1/catalog/channel-publish/workbench-records` — 原发布 Job 的工作台分页
  - `GET /app-api/v1/catalog/channel-publish/workbench-stores` — 含停用店铺的历史筛选项
  - `GET /app-api/v1/catalog/channel-publish/workbench-summary` — 工作台发布统计，忽略状态与分页
- **Catalog 商品推送到仓库**（8）
  - `GET /app-api/v1/catalog/warehouse-push/installations/{installationCode}` — 一条仓库连接的推送设置与各状态 SKU 数
  - `PUT /app-api/v1/catalog/warehouse-push/installations/{installationCode}` — 开关一条仓库连接的商品推送
  - `GET /app-api/v1/catalog/warehouse-push/installations/{installationCode}/preview` — 全量推送预览：会推多少个 SKU，其中仓库已有的与要新建的各多少
  - `POST /app-api/v1/catalog/warehouse-push/installations/{installationCode}/push-all` — 全量推送：全部在售实物 SKU 排进推送队列
  - `GET /app-api/v1/catalog/warehouse-push/installations/{installationCode}/records` — 一条仓库连接的推送记录，可按状态筛（PENDING / SYNCED / FAILED）
  - `POST /app-api/v1/catalog/warehouse-push/installations/{installationCode}/retry-failed` — 推送失败的 SKU 全部重推，返回重推的数量
  - `POST /app-api/v1/catalog/warehouse-push/installations/{installationCode}/variants/{variantId}/push` — 重推一个 SKU：跳过内容比对，强制写一次
  - `GET /app-api/v1/catalog/warehouse-push/products/{productId}` — 商品详情：该商品各 SKU 在各仓库连接上的推送状态

## 接口详情

### Catalog 商品推送

#### `GET /app-api/v1/catalog/channel-publish` — 商品推送批次分页查询
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `masterProductId` (`string (int64)`): OMS master_product.id
  - `status` (`string`): 枚举: `DRAFT | CANCELLED | SUBMITTED | PROCESSING | IN_REVIEW | SUCCESS | PARTIAL_SUCCESS | FAILED`；批次状态：SUBMITTED / PROCESSING / IN_REVIEW / SUCCESS / PARTIAL_SUCCESS / FAILED
  - `operationType` (`string`): 枚举: `CREATE_PRODUCT | UPDATE_PRODUCT | PUBLISH_PRODUCT`；操作类型：CREATE_PRODUCT / UPDATE_PRODUCT / PUBLISH_PRODUCT
  - `sourceChannel` (`string`): 长度: [0, 64]；目标渠道大类，例：SHOPIFY
  - `sourceChannelCode` (`string`): 长度: [0, 128]；目标渠道具体编码
  - `pluginInstallationCode` (`string`): 长度: [0, 64]；插件安装实例 code
  - `submittedAtFrom` (`string (date-time)`): 提交时间起（含），ISO-8601 带时区
  - `submittedAtTo` (`string (date-time)`): 提交时间止（含），ISO-8601 带时区
- **Response** (`RespData.data`): `RespPage<CatalogChannelPublishBatchResponse>`

#### `POST /app-api/v1/catalog/channel-publish` — 推送 OMS 商品到销售渠道
- **Body** (`application/json`, 必填): `CatalogChannelPublishRequest`
- **Response** (`RespData.data`): `CatalogChannelPublishResponse`

#### `GET /app-api/v1/catalog/channel-publish/{batchId}` — 商品推送批次详情
- **Path 参数**: `batchId*` (`string (int64)`)
- **Response** (`RespData.data`): `CatalogChannelPublishBatchResponse`

#### `POST /app-api/v1/catalog/channel-publish/context-form` — 查询授权目标的上下文发布表单
- **Body** (`application/json`, 必填): `CatalogPublishContextFormRequest`
- **Response** (`RespData.data`): `CatalogProductPublishFormCapability.Output`

#### `POST /app-api/v1/catalog/channel-publish/drafts` — 创建或复用商品店铺发布草稿
- **Body** (`application/json`, 必填): `CatalogPublishDraftRequest.Create`
- **Response** (`RespData.data`): `CatalogPublishDraftResult.Created[]`

#### `GET /app-api/v1/catalog/channel-publish/drafts/{jobId}` — 查询发布草稿或冻结发布内容
- **Path 参数**: `jobId*` (`string (int64)`)
- **Response** (`RespData.data`): `CatalogPublishDraftResult.Detail`

#### `PUT /app-api/v1/catalog/channel-publish/drafts/{jobId}` — 保存发布草稿，不执行插件
- **Path 参数**: `jobId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CatalogPublishDraftRequest.Update`
- **Response** (`RespData.data`): `CatalogPublishDraftResult.Detail`

#### `POST /app-api/v1/catalog/channel-publish/drafts/{jobId}/cancel` — 取消未提交草稿并保留记录
- **Path 参数**: `jobId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CatalogPublishDraftRequest.Version`
- **Response** (`RespData.data`): `CatalogPublishDraftResult.Detail`

#### `POST /app-api/v1/catalog/channel-publish/drafts/{jobId}/preview` — 预览当前草稿版本
- **Path 参数**: `jobId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CatalogPublishDraftRequest.Version`
- **Response** (`RespData.data`): `CatalogPublishDraftResult.Preview`

#### `POST /app-api/v1/catalog/channel-publish/drafts/{jobId}/submit` — 确认预览并提交发布草稿
- **Path 参数**: `jobId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CatalogPublishDraftRequest.Submit`
- **Response** (`RespData.data`): `CatalogPublishDraftResult.Detail`

#### `POST /app-api/v1/catalog/channel-publish/drafts/batch` — 创建或复用商品店铺发布草稿
- **Body** (`application/json`, 必填): `CatalogPublishDraftRequest.Create`
- **Response** (`RespData.data`): `CatalogPublishDraftResult.Created[]`

#### `GET /app-api/v1/catalog/channel-publish/field-schema` — 查询当前店铺商品发布规格与属性定义
- **Query 参数**:
  - `installationCode*` (`string`)
  - `operationType*` (`string`): 枚举: `CREATE_PRODUCT | UPDATE_PRODUCT | PUBLISH_PRODUCT`
  - `channelCategoryId` (`string`)
- **Response** (`RespData.data`): `CatalogProductSchemaCapability.Output`

#### `GET /app-api/v1/catalog/channel-publish/forms` — 查询商品发布动态表单定义
- **Query 参数**: `installationCodes*` (`string[]`, repeat-key)；`operationType*` (`string`, 枚举: `CREATE_PRODUCT | UPDATE_PRODUCT | PUBLISH_PRODUCT`)
- **Response** (`RespData.data`): `CatalogChannelPublishFormResponse[]`

#### `POST /app-api/v1/catalog/channel-publish/preview` — 预览 OMS 商品发布 payload
- **Body** (`application/json`, 必填): `CatalogChannelPublishRequest`
- **Response** (`RespData.data`): `CatalogChannelPublishPreviewResponse`

#### `GET /app-api/v1/catalog/channel-publish/product-summaries` — 批量查询商品的店铺发布摘要
- **Query 参数**: `masterProductIds*` (`string (int64)[]`, repeat-key)
- **Response** (`RespData.data`): `CatalogPublishWorkbenchResult.ProductSummary[]`

#### `POST /app-api/v1/catalog/channel-publish/readiness` — 检查 OMS 商品发布就绪状态
- **Body** (`application/json`, 必填): `CatalogChannelPublishRequest`
- **Response** (`RespData.data`): `CatalogChannelPublishPreviewResponse`

#### `GET /app-api/v1/catalog/channel-publish/summary` — 日志中心汇总：时间窗内的发布批次量、结局构成与最近记录
- **Query 参数**: `window` (`string`, 默认: `"7d"`)；`tz` (`string`)
- **Response** (`RespData.data`): `LogSummary`（见 `common-schemas.md`）

#### `GET /app-api/v1/catalog/channel-publish/workbench-records` — 原发布 Job 的工作台分页
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`)
  - `pluginInstallationCode` (`string`)
  - `status` (`string`)
- **Response** (`RespData.data`): `RespPage<CatalogPublishWorkbenchResult.Record>`

#### `GET /app-api/v1/catalog/channel-publish/workbench-stores` — 含停用店铺的历史筛选项
- **Response** (`RespData.data`): `CatalogPublishWorkbenchResult.Store[]`

#### `GET /app-api/v1/catalog/channel-publish/workbench-summary` — 工作台发布统计，忽略状态与分页
- **Query 参数**: `keyword` (`string`)；`pluginInstallationCode` (`string`)
- **Response** (`RespData.data`): `CatalogPublishWorkbenchResult.Summary`

### Catalog 商品推送到仓库

#### `GET /app-api/v1/catalog/warehouse-push/installations/{installationCode}` — 一条仓库连接的推送设置与各状态 SKU 数
- **Path 参数**: `installationCode*` (`string`)
- **Response** (`RespData.data`): `CatalogWarehousePushSettingResponse`

#### `PUT /app-api/v1/catalog/warehouse-push/installations/{installationCode}` — 开关一条仓库连接的商品推送
- **Path 参数**: `installationCode*` (`string`)
- **Body** (`application/json`, 必填): `CatalogWarehousePushSettingUpdateRequest`
- **Response** (`RespData.data`): `CatalogWarehousePushSettingResponse`

#### `GET /app-api/v1/catalog/warehouse-push/installations/{installationCode}/preview` — 全量推送预览：会推多少个 SKU，其中仓库已有的与要新建的各多少
- **Path 参数**: `installationCode*` (`string`)
- **Response** (`RespData.data`): `CatalogWarehousePushPreviewResponse`

#### `POST /app-api/v1/catalog/warehouse-push/installations/{installationCode}/push-all` — 全量推送：全部在售实物 SKU 排进推送队列
- **Path 参数**: `installationCode*` (`string`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/catalog/warehouse-push/installations/{installationCode}/records` — 一条仓库连接的推送记录，可按状态筛（PENDING / SYNCED / FAILED）
- **Path 参数**: `installationCode*` (`string`)
- **Query 参数**:
  - `status` (`string`)
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
- **Response** (`RespData.data`): `RespPage<CatalogWarehousePushRecordResponse>`

#### `POST /app-api/v1/catalog/warehouse-push/installations/{installationCode}/retry-failed` — 推送失败的 SKU 全部重推，返回重推的数量
- **Path 参数**: `installationCode*` (`string`)
- **Response** (`RespData.data`): `int32`

#### `POST /app-api/v1/catalog/warehouse-push/installations/{installationCode}/variants/{variantId}/push` — 重推一个 SKU：跳过内容比对，强制写一次
- **Path 参数**: `installationCode*` (`string`)；`variantId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/catalog/warehouse-push/products/{productId}` — 商品详情：该商品各 SKU 在各仓库连接上的推送状态
- **Path 参数**: `productId*` (`string (int64)`)
- **Response** (`RespData.data`): `CatalogWarehousePushProductStatusResponse[]`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `CatalogChannelPublishBatchResponse`
- `id` (`string`): 批次 id（雪花 ID，字符串传输）
- `masterProductId` (`string`): 被推送的 OMS 主商品 id（雪花 ID，字符串传输）
- `masterProductCode` (`string`): 主商品编码
- `masterProductName` (`string`): 主商品名称
- `operationType` (`string`): 操作类型：CREATE_PRODUCT 建商品 / UPDATE_PRODUCT 改商品 / PUBLISH_PRODUCT 上架
- `status` (`string`): 批次状态：SUBMITTED / PROCESSING / IN_REVIEW / SUCCESS / FAILED
- `requestedChannels` (`map<string, object>[]`): 本次请求的目标渠道快照
- `totalJobCount` (`int32`): 任务总数
- `successJobCount` (`int32`): 成功任务数
- `failedJobCount` (`int32`): 失败任务数
- `processingJobCount` (`int32`): 仍在处理中的任务数
- `idempotencyKey` (`string`): 批次幂等键
- `submittedAt` (`string (date-time)`): 提交时间
- `completedAt` (`string (date-time)`): 完成时间
- `version` (`int32`): 乐观锁版本号
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 最后更新时间
- `jobs` (`CatalogChannelPublishJobResponse[]`): 批次下按目标渠道实例拆分出的推送任务

#### `CatalogChannelPublishFormResponse`
商品发布动态表单定义响应。
- `installationCode` (`string`): 提供该表单的插件安装实例编码
- `pluginCode` (`string`): 插件编码，例：shopify
- `formCode` (`string`): 表单编码，插件内唯一标识一张表单
- `operationType` (`string`): 适用的操作类型：CREATE_PRODUCT / UPDATE_PRODUCT / PUBLISH_PRODUCT
- `scope` (`string`): 表单作用域，标明表单填的是商品级还是变体级字段
- `schemaVersion` (`string`): 表单 schema 版本
- `outputKey` (`string`): 表单填写结果在推送 payload 中的挂载键
- `schema` (`map<string, object>`): JSON Schema 定义
- `uiSchema` (`map<string, object>`): RJSF uiSchema 定义

#### `CatalogChannelPublishJobEventResponse`
OMS 商品推送任务事件响应。
- `id` (`string`): 事件记录 id（雪花 ID，字符串传输）
- `publishJobId` (`string`): 所属推送任务 id（雪花 ID，字符串传输）
- `eventType` (`string`): 事件类型，例：SUBMITTED / APP_ACCEPTED / PLATFORM_SUCCESS
- `fromStatus` (`string`): 流转前的任务状态
- `toStatus` (`string`): 流转后的任务状态
- `callbackEventId` (`string`): 插件回调事件幂等 id
- `message` (`string`): 人读事件消息
- `rawPayload` (`map<string, object>`): 事件原始 payload
- `occurredAt` (`string (date-time)`): 事件发生时间
- `createTime` (`string (date-time)`): 记录创建时间

#### `CatalogChannelPublishJobResponse`
OMS 商品推送任务响应。
- `id` (`string`): 推送任务 id（雪花 ID，字符串传输）
- `batchId` (`string`): 所属批次 id（雪花 ID，字符串传输）
- `masterProductId` (`string`): 被推送的 OMS 主商品 id（雪花 ID，字符串传输）
- `targetMasterVariantIds` (`string[]`): 本次推送覆盖的主商品规格 id 列表（雪花 ID，字符串传输）
- `pluginId` (`string`): 插件编码，例：shopify
- `pluginInstallationId` (`string`): 插件安装实例 id（雪花 ID，字符串传输）
- `pluginInstallationCode` (`string`): 插件安装实例编码
- `sourceChannel` (`string`): 来源渠道大类，例：SHOPIFY
- `sourceChannelCode` (`string`): 来源渠道具体编码，例：Shopify 店铺域名
- `operationType` (`string`): 操作类型：CREATE_PRODUCT 建商品 / UPDATE_PRODUCT 改商品 / PUBLISH_PRODUCT 上架
- `status` (`string`): 任务状态：SUBMITTED / PROCESSING / IN_REVIEW / SUCCESS / FAILED
- `channelVersion` (`string`): 渠道版本号或平台版本信息
- `omsPayloadHash` (`string`): OMS 统一 publish payload 的哈希
- `platformPayloadHash` (`string`): 插件转平台协议后最终 payload 的哈希
- `idempotencyKey` (`string`): 任务幂等键
- `appDraftId` (`string`): 插件侧草稿 id
- `appPublishJobId` (`string`): 插件侧发布任务 id
- `appStatus` (`string`): 插件侧状态
- `appResponse` (`map<string, object>`): 插件受理请求时的响应
- `externalProductId` (`string`): 平台侧商品 id
- `externalGroupIds` (`map<string, object>`): 平台侧分组 id 映射
- `externalVariantIds` (`map<string, object>`): 平台侧规格（变体）id 映射
- `requestPayload` (`map<string, object>`): 发给插件的统一请求 payload
- `platformResponse` (`map<string, object>`): 平台响应原文摘要
- `errorCode` (`string`): 失败错误码
- `errorMessage` (`string`): 失败错误信息
- `submittedAt` (`string (date-time)`): 提交时间
- `completedAt` (`string (date-time)`): 完成时间
- `version` (`int32`): 乐观锁版本号
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 最后更新时间
- `events` (`CatalogChannelPublishJobEventResponse[]`): 该任务的状态流转事件流水

#### `CatalogChannelPublishPreviewResponse`
OMS 商品发布前检查与预览响应。
- `status` (`string`): 整体状态：READY / WARNING / BLOCKED
- `targets` (`CatalogChannelPublishPreviewResponse.Target[]`): 目标渠道维度检查与预览

#### `CatalogChannelPublishPreviewResponse.Issue`
检查问题列表
- `severity` (`string`): 严重级别：BLOCKER / WARNING
- `source` (`string`): 问题来源：PRODUCT / VARIANT / FAMILY / CATEGORY / DICTIONARY_MAPPING / DYNAMIC_FORM / ASSET
- `code` (`string`): 问题编码
- `field` (`string`): 字段路径
- `message` (`string`): 问题描述
- `fixHint` (`string`): 修复提示

#### `CatalogChannelPublishPreviewResponse.Target`
目标渠道维度检查与预览
- `salesChannelId` (`string`): 目标销售渠道 ID
- `salesChannelCode` (`string`): 目标销售渠道编码
- `salesChannelName` (`string`): 目标销售渠道名称
- `installationCode` (`string`): 插件安装实例编码
- `pluginCode` (`string`): 插件编码
- `sourceChannel` (`string`): 来源渠道
- `sourceChannelCode` (`string`): 来源渠道编码
- `status` (`string`): 目标状态：READY / WARNING / BLOCKED
- `effectiveOperationType` (`string`): 本目标实际发布动作：CREATE_PRODUCT / UPDATE_PRODUCT / PUBLISH_PRODUCT
- `actionDescription` (`string`): 本目标发布动作的人读说明
- `externalProductId` (`string`): 已关联的渠道 product ID
- `externalVariantIds` (`map<string, string>`): 已关联的 OMS SKU 与渠道 variant ID 映射
- `forceDraftPublishAllowed` (`boolean`): 是否允许强制推送到插件草稿
- `issues` (`CatalogChannelPublishPreviewResponse.Issue[]`): 检查问题列表
- `omsPayloadHash` (`string`): OMS payload hash
- `idempotencyKey` (`string`): 幂等键
- `payloadSummary` (`map<string, object>`): payload 摘要
- `dynamicFields` (`map<string, object>`): 合并后的动态字段
- `capabilityInput` (`map<string, object>`): 完整 capability input 预览

#### `CatalogChannelPublishPreviewResult`
OMS 商品发布前检查与预览结果。
- `status` (`string`)
- `targets` (`CatalogChannelPublishPreviewResult.TargetResult[]`)

#### `CatalogChannelPublishPreviewResult.Issue`
Readiness issues
- `severity` (`string`)
- `source` (`string`)
- `code` (`string`)
- `field` (`string`)
- `message` (`string`)
- `fixHint` (`string`)

#### `CatalogChannelPublishPreviewResult.TargetResult`
- `salesChannelId` (`string (int64)`)
- `salesChannelCode` (`string`)
- `salesChannelName` (`string`)
- `installationCode` (`string`)
- `pluginCode` (`string`)
- `sourceChannel` (`string`)
- `sourceChannelCode` (`string`)
- `status` (`string`)
- `effectiveOperationType` (`string`)
- `actionDescription` (`string`)
- `externalProductId` (`string`)
- `externalVariantIds` (`map<string, string>`)
- `forceDraftPublishAllowed` (`boolean`)
- `issues` (`CatalogChannelPublishPreviewResult.Issue[]`)
- `omsPayloadHash` (`string`)
- `idempotencyKey` (`string`)
- `payloadSummary` (`map<string, object>`)
- `dynamicFields` (`map<string, object>`)
- `capabilityInput` (`map<string, object>`)

#### `CatalogChannelPublishRequest`
OMS 商品推送到销售渠道请求。
- `masterProductId*` (`string (int64)`): OMS master_product.id
- `operationType*` (`string`): 枚举: `CREATE_PRODUCT | UPDATE_PRODUCT | PUBLISH_PRODUCT`；操作类型：CREATE_PRODUCT / UPDATE_PRODUCT / PUBLISH_PRODUCT
- `targets*` (`CatalogChannelPublishRequest.Target[]`): 目标销售渠道列表
- `dynamicFields` (`map<string, object>`): 本次推送顶层动态字段，只保存通用结构之外的平台特殊要求
- `dynamicFormSnapshot` (`map<string, object>`): 本次推送动态表单输入快照，按 installationCode 组织
- `forceDraftPublish` (`boolean`): 校验存在可强制问题时，仍推送到插件草稿中继续完善

#### `CatalogChannelPublishRequest.Target`
目标销售渠道列表
- `salesChannelId*` (`string (int64)`): 目标销售渠道 ID
- `dynamicFields` (`map<string, object>`): 目标级动态字段

#### `CatalogChannelPublishResponse`
OMS 商品推送提交响应。
- `batchId` (`string`): 本次推送创建的批次 id（雪花 ID，字符串传输）
- `status` (`string`): 批次状态：SUBMITTED / PROCESSING / IN_REVIEW / SUCCESS / FAILED
- `jobs` (`CatalogChannelPublishJobResponse[]`): 批次下按目标渠道实例拆分出的推送任务

#### `CatalogProductPublishCapability.ChannelAxis`
- `name` (`string`)
- `sourceOptionName` (`string`)

#### `CatalogProductPublishCapability.ChannelFields`
- `axes` (`CatalogProductPublishCapability.ChannelAxis[]`)
- `variants` (`CatalogProductPublishCapability.ChannelVariant[]`)
- `attributes` (`CatalogProductPublishCapability.ResolvedChannelAttribute[]`)

#### `CatalogProductPublishCapability.ChannelVariant`
- `masterVariantId` (`string`)
- `values` (`map<string, string>`)

#### `CatalogProductPublishCapability.PublishOverrides`
本次发布覆盖；null 表示继承主数据，空列表或空描述表示显式清空。
- `channelTitle` (`string`)
- `channelDescription` (`string`)
- `channelBulletPoints` (`string[]`)
- `channelKeywords` (`string[]`)
- `channelImageUrls` (`string[]`)
- `variantOverrides` (`CatalogProductPublishCapability.VariantOverride[]`)
- `channelCategoryId` (`string`)
- `channelFields` (`CatalogProductPublishCapability.ChannelFields`)

#### `CatalogProductPublishCapability.ResolvedChannelAttribute`
namespace/key/type 与约束仅取可信平台定义；冻结后重试不重新读取定义。
- `definitionId` (`string`)
- `value` (`string`)
- `sourceAttributeId` (`string`)
- `namespace` (`string`)
- `key` (`string`)
- `type` (`string`)
- `validations` (`CatalogProductSchemaCapability.Validation[]`)
- `choices` (`CatalogProductSchemaCapability.Choice[]`)

#### `CatalogProductPublishCapability.VariantOverride`
渠道 SKU 的发布价格与图片，不改变 OMS SKU 主数据。
- `masterVariantId` (`string`)
- `channelPrice` (`number`)
- `channelCurrency` (`string`)
- `channelImageUrl` (`string`)

#### `CatalogProductPublishFormCapability.FieldError`
- `path` (`string`)
- `message` (`string`)

#### `CatalogProductPublishFormCapability.Output`
- `productTypes` (`CatalogProductPublishFormCapability.ProductType[]`)
- `schema` (`map<string, object>`)
- `uiSchema` (`map<string, object>`)
- `schemaVersion` (`string`)
- `defaults` (`map<string, object>`)
- `errors` (`CatalogProductPublishFormCapability.FieldError[]`)

#### `CatalogProductPublishFormCapability.ProductType`
- `value` (`string`)
- `label` (`string`)

#### `CatalogProductSchemaCapability.Choice`
- `value` (`string`)
- `label` (`string`)

#### `CatalogProductSchemaCapability.Options`
- `editable` (`boolean`)
- `allowCustomName` (`boolean`)
- `allowCustomValue` (`boolean`)
- `maxAxes` (`int32`)
- `suggestions` (`CatalogProductSchemaCapability.OptionSuggestion[]`)

#### `CatalogProductSchemaCapability.OptionSuggestion`
- `axisCode` (`string`)
- `name` (`string`)
- `values` (`string[]`)

#### `CatalogProductSchemaCapability.Output`
- `schemaVersion` (`string`)
- `platformSchemaKey` (`string`)
- `operationType` (`string`): 枚举: `CREATE_PRODUCT | UPDATE_PRODUCT | PUBLISH_PRODUCT`
- `channelCategoryId` (`string`)
- `options` (`CatalogProductSchemaCapability.Options`)
- `productAttributes` (`CatalogProductSchemaCapability.ProductAttribute[]`)
- `truncated` (`boolean`)

#### `CatalogProductSchemaCapability.ProductAttribute`
- `definitionId` (`string`)
- `name` (`string`)
- `namespace` (`string`)
- `key` (`string`)
- `type` (`string`)
- `inputType` (`string`)
- `choices` (`CatalogProductSchemaCapability.Choice[]`)
- `validations` (`CatalogProductSchemaCapability.Validation[]`)

#### `CatalogProductSchemaCapability.Validation`
- `name` (`string`)
- `value` (`string`)

#### `CatalogPublishConfiguration`
店铺发布的可编辑配置；空覆盖值继承来源，显式空内容由平台校验。
- `priceRule` (`CatalogPublishConfiguration.PriceRule`)
- `variantPrices` (`map<string, CatalogPublishConfiguration.VariantPrice>`)
- `channelTitle` (`string`)
- `channelDescription` (`string`)
- `channelBulletPoints` (`string[]`)
- `channelKeywords` (`string[]`)
- `channelImageUrls` (`string[]`)
- `channelCategoryId` (`string`)
- `channelCategoryName` (`string`)
- `channelFields` (`CatalogPublishConfiguration.ChannelFields`)

#### `CatalogPublishConfiguration.ChannelAttribute`
- `definitionId` (`string`)
- `value` (`string`)
- `sourceAttributeId` (`string`)

#### `CatalogPublishConfiguration.ChannelAxis`
- `name` (`string`)
- `sourceOptionName` (`string`)

#### `CatalogPublishConfiguration.ChannelFields`
渠道专用规格与商品属性，不回写 OMS 主数据。
- `axes` (`CatalogPublishConfiguration.ChannelAxis[]`)
- `variants` (`CatalogPublishConfiguration.ChannelVariant[]`)
- `attributes` (`CatalogPublishConfiguration.ChannelAttribute[]`)

#### `CatalogPublishConfiguration.ChannelVariant`
- `masterVariantId` (`string`)
- `values` (`map<string, string>`)

#### `CatalogPublishConfiguration.PriceRule`
percentage 是乘数百分比，例如 110 表示乘以 1.10。
- `base` (`string`): 枚举: `BASE_PRICE | COST_PRICE`
- `percentage` (`number`)
- `fixedAdjustment` (`number`)

#### `CatalogPublishConfiguration.ResolvedPrice`
后端计算的价格事实，历史不再重新运行公式。
- `masterVariantId` (`string`)
- `sku` (`string`)
- `priceBase` (`string`): 枚举: `BASE_PRICE | COST_PRICE`
- `sourcePrice` (`number`)
- `sourceCurrency` (`string`)
- `calculatedPrice` (`number`)
- `manualPrice` (`number`)
- `channelPrice` (`number`)
- `channelCurrency` (`string`)
- `channelImageUrl` (`string`)

#### `CatalogPublishConfiguration.VariantPrice`
用户显式输入的目标币种价格；未提供则按规则计算。
- `channelPrice` (`number`)
- `channelCurrency` (`string`)
- `channelImageUrl` (`string`)

#### `CatalogPublishContextFormRequest`
查询当前商户授权渠道的发布表单；不接受客户端安装或外部目标身份。
- `salesChannelId*` (`string (int64)`)
- `operationType*` (`string`): 枚举: `CREATE_PRODUCT | UPDATE_PRODUCT | PUBLISH_PRODUCT`
- `productType` (`string`)
- `query` (`string`)
- `role` (`string`)
- `formData` (`map<string, object>`)

#### `CatalogPublishDraftRequest.Create`
- `masterProductIds*` (`string (int64)[]`)
- `salesChannelIds*` (`string (int64)[]`)
- `operationType*` (`string`): 枚举: `CREATE_PRODUCT | UPDATE_PRODUCT | PUBLISH_PRODUCT`

#### `CatalogPublishDraftRequest.Submit`
- `version*` (`int32`)
- `previewFingerprint*` (`string`)
- `forceDraftPublish` (`boolean`)

#### `CatalogPublishDraftRequest.Update`
- `version*` (`int32`)
- `publishDraft*` (`CatalogPublishConfiguration`)
- `dynamicFields` (`map<string, object>`)
- `dynamicFormSnapshotByInstallation` (`map<string, object>`)

#### `CatalogPublishDraftRequest.Version`
- `version*` (`int32`)
- `forceDraftPublish` (`boolean`)

#### `CatalogPublishDraftResult.Created`
- `jobId` (`string`)
- `batchId` (`string`)
- `masterProductId` (`string`)
- `salesChannelId` (`string`)
- `status` (`string`)
- `version` (`int32`)
- `reused` (`boolean`)

#### `CatalogPublishDraftResult.Detail`
- `jobId` (`string`)
- `batchId` (`string`)
- `masterProductId` (`string`)
- `masterProductCode` (`string`)
- `masterProductName` (`string`)
- `status` (`string`)
- `version` (`int32`)
- `target` (`CatalogPublishEnvelope.TargetSnapshot`)
- `publishDraft` (`CatalogPublishConfiguration`)
- `dynamicFields` (`map<string, object>`)
- `dynamicFormSnapshotByInstallation` (`map<string, object>`)
- `variantPrices` (`CatalogPublishConfiguration.ResolvedPrice[]`)
- `effectiveOperationType` (`string`)
- `errorCode` (`string`)
- `errorMessage` (`string`)
- `omsPublishAttemptId` (`string`)
- `createTime` (`string (date-time)`)
- `updateTime` (`string (date-time)`)
- `submittedAt` (`string (date-time)`)

#### `CatalogPublishDraftResult.Preview`
- `jobId` (`string`)
- `version` (`int32`)
- `previewFingerprint` (`string`)
- `status` (`string`)
- `readiness` (`CatalogChannelPublishPreviewResult`)
- `publishOverrides` (`CatalogProductPublishCapability.PublishOverrides`)
- `variantPrices` (`CatalogPublishConfiguration.ResolvedPrice[]`)

#### `CatalogPublishEnvelope.TargetSnapshot`
- `salesChannelId` (`string`)
- `installationCode` (`string`)
- `pluginCode` (`string`)
- `salesChannelName` (`string`)
- `salesChannelCode` (`string`)
- `currency` (`string`)
- `timeZone` (`string`)
- `externalTargetKey` (`string`)

#### `CatalogPublishWorkbenchResult.ProductSummary`
- `masterProductId` (`string`)
- `channels` (`CatalogPublishWorkbenchResult.Record[]`)

#### `CatalogPublishWorkbenchResult.Record`
- `jobId` (`string`)
- `batchId` (`string`)
- `masterProductId` (`string`)
- `masterProductCode` (`string`)
- `masterProductName` (`string`)
- `pluginInstallationCode` (`string`)
- `pluginCode` (`string`)
- `salesChannelName` (`string`)
- `salesChannelCode` (`string`)
- `channelTitle` (`string`)
- `status` (`string`)
- `displayTime` (`string (date-time)`)
- `updateTime` (`string (date-time)`)
- `version` (`int32`)
- `errorCode` (`string`)
- `errorMessage` (`string`)
- `editableEnvelope` (`boolean`)

#### `CatalogPublishWorkbenchResult.Store`
- `installationCode` (`string`)
- `pluginCode` (`string`)
- `name` (`string`)
- `code` (`string`)

#### `CatalogPublishWorkbenchResult.Summary`
- `total` (`int64 (number | string)`)
- `success` (`string (int64)`)
- `draft` (`string (int64)`)
- `failed` (`int64 (number | string)`)

#### `CatalogWarehousePushPreviewResponse`
全量推送预览：按已同步进来的仓库商品估算，仓库侧商品同步落后时「已有」会偏少， 实际推送时仍按货号认出已有商品、更新并建立绑定。
- `totalCount` (`int64 (number | string)`): 会推送的 SKU 数（在售的单 SKU、规格子项）
- `existingCount` (`int64 (number | string)`): 其中仓库已有同货号商品的数量：推送时更新并建立绑定
- `newCount` (`int64 (number | string)`): 其中仓库还没有的数量：推送时新建

#### `CatalogWarehousePushProductStatusResponse`
商品详情「仓库推送」区块：一条仓库连接一组，组内是该商品各 SKU 的推送状态。
- `installationCode` (`string`): 仓库连接的插件安装编码
- `installationName` (`string`): 仓库连接名称
- `enabled` (`boolean`): 该连接是否开着推送；关着时只展示历史推送结果
- `variants` (`CatalogWarehousePushRecordResponse[]`): 各 SKU 的推送状态

#### `CatalogWarehousePushRecordResponse`
各 SKU 的推送状态
- `id` (`string (int64)`): 推送记录 ID
- `masterVariantId` (`string (int64)`): OMS SKU ID
- `productId` (`string (int64)`): 所属商品 ID
- `sku` (`string`): SKU
- `productName` (`string`): 商品名
- `variantName` (`string`): 规格名，单规格商品为空
- `status` (`string`): 推送状态：PENDING 待推送 / SYNCED 已推送 / FAILED 推送失败
- `externalItemId` (`string`): 仓库系统的商品档案 ID
- `lastOutcome` (`string`): 最近一次推送结果：CREATED / UPDATED / UNCHANGED / FAILED
- `lastPushedAt` (`string (date-time)`): 最近一次推送成功的时刻
- `lastAttemptAt` (`string (date-time)`): 最近一次尝试推送的时刻
- `attempts` (`int32`): 仓库暂时不可用时的连续重推次数
- `nextAttemptAt` (`string (date-time)`): 待推送记录最早可推送的时刻
- `errorCode` (`string`): 最近一次失败的错误码
- `errorMessage` (`string`): 最近一次失败的原因（已按当前语言翻译）
- `pushable` (`boolean`): 该 SKU 当前是否该推（实物且在售）；仅商品详情返回，推送记录列表为空

#### `CatalogWarehousePushSettingResponse`
一条仓库连接的商品推送设置与各状态 SKU 数。
- `installationCode` (`string`): 仓库连接的插件安装编码
- `supported` (`boolean`): 该连接的插件是否支持推送商品；不支持时不展示推送入口
- `enabled` (`boolean`): 是否开着推送
- `pendingCount` (`int64 (number | string)`): 待推送的 SKU 数（含等待重推的）
- `syncedCount` (`int64 (number | string)`): 已推送的 SKU 数
- `failedCount` (`int64 (number | string)`): 推送失败、等人处理的 SKU 数

#### `CatalogWarehousePushSettingUpdateRequest`
开关一条仓库连接的商品推送。
- `enabled*` (`boolean`): 是否推送：true 开 / false 关
