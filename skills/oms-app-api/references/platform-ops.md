# 通知、任务中心、文件、变更日志与平台工具

> 涵盖：站内通知/SSE/订阅/邮件收件人/推送设备、异步任务中心、审计变更记录、文件上传与下载、地区字典、映射概览、全局搜索、AI 只读 SQL。共 **35** 个端点、**33** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **AiQuery AI 只读 SQL 查询（商户端）**（1）
  - `POST /app-api/ai-query/sql` — 执行只读 SQL 查询（白名单表，当前商户数据，最多 500 行，30 秒超时）
- **Changelog 变更记录（商户端）**（3）
  - `GET /app-api/changelogs` — 分页查询变更记录（当前商户，按发生时刻倒序）
  - `GET /app-api/changelogs/actions` — 动作码去重列表（当前商户，可按聚合类型限定）
  - `GET /app-api/changelogs/summary` — 日志中心汇总：时间窗内的变更条数、趋势与改动最多的单据类型
- **File - 文件流式访问**（2）
  - `GET /app-api/v1/files/{id}/download` — 按文件 ID 下载（带商户归属校验）
  - `GET /app-api/v1/files/stream` — 预览/下载文件
- **File - 文件上传**（1）
  - `POST /app-api/v1/files/upload` — 上传文件（支持图片/文档）
- **Geo 公共地区字典**（4）
  - `GET /app-api/v1/geo/regions` — 查询国家列表
  - `GET /app-api/v1/geo/regions/cities` — 按国家和省州查询城市列表
  - `GET /app-api/v1/geo/regions/provinces` — 按国家查询省州列表
  - `GET /app-api/v1/geo/regions/tree` — 查询公共地区字典树
- **GlobalSearch 全局搜索**（1）
  - `GET /app-api/v1/search` — 跨业务全局搜索（关键词联想）
- **Mapping 映射中心**（1）
  - `GET /app-api/v1/mappings/overview` — 映射中心总览（各类映射的缺口与已配数，一次全量，不分页）
- **Notification 个人通知开关**（3）
  - `GET /app-api/notification-subscriptions` — 我的通知开关（生效值）
  - `DELETE /app-api/notification-subscriptions` — 恢复推荐设置：删掉我的全部显式设置
  - `PUT /app-api/notification-subscriptions/batch` — 批量修改我的通知开关
- **Notification 客户邮件收件人（商户端）**（4）
  - `GET /app-api/notification-email-recipients` — 本人在当前商户添加的收件人
  - `POST /app-api/notification-email-recipients` — 新增收件人
  - `PUT /app-api/notification-email-recipients/{id}` — 修改收件人的显示名、语言与类别
  - `DELETE /app-api/notification-email-recipients/{id}` — 删除本人添加的收件人
- **Notification 手机推送设备**（2）
  - `POST /app-api/notification-push-devices` — 登记当前用户的推送设备（同一令牌重复登记会刷新，换号登录会改挂到当前用户）
  - `DELETE /app-api/notification-push-devices/{deviceToken}` — 注销当前用户名下的某台推送设备
- **Notification 通知实时推送（商户端）**（1）
  - `GET /app-api/notification-messages/sse/connect` — 建立 SSE 长连接（实时接收新通知）
- **Notification 通知事件（商户端）**（1）
  - `GET /app-api/notification-events` — 增量拉取通知事件（sinceId 之后，最多 200 条）
- **Notification 通知事件类型（商户端）**（1）
  - `GET /app-api/notification-event-types` — 事件类型按分类分组列表
- **Notification 站内通知消息（商户端）**（4）
  - `GET /app-api/notification-messages` — 分页查询通知消息（可只看未读）
  - `PUT /app-api/notification-messages/{id}/read` — 单条消息标记已读
  - `PUT /app-api/notification-messages/read-all` — 全部消息标记已读
  - `GET /app-api/notification-messages/unread-count` — 当前用户未读消息数
- **Task 任务中心**（6）
  - `GET /app-api/v1/tasks` — 分页查询本商户的任务
  - `POST /app-api/v1/tasks` — 提交任务，只落一行排队记录，展开与执行都在后台
  - `GET /app-api/v1/tasks/{id}` — 查单个任务的进度，供弹窗轮询
  - `POST /app-api/v1/tasks/{id}/cancel` — 取消任务，仅排队中的可取消
  - `GET /app-api/v1/tasks/{id}/items` — 分页查询任务明细，支持按状态筛选与按顺序号增量拉取
  - `POST /app-api/v1/tasks/{id}/retry` — 对失败项与未处理项重试，建一条新任务

## 接口详情

### AiQuery AI 只读 SQL 查询（商户端）

#### `POST /app-api/ai-query/sql` — 执行只读 SQL 查询（白名单表，当前商户数据，最多 500 行，30 秒超时）
- **Body** (`application/json`, 必填): `SqlQueryRequest`
- **Response** (`RespData.data`): `SqlQueryResponse`

### Changelog 变更记录（商户端）

#### `GET /app-api/changelogs` — 分页查询变更记录（当前商户，按发生时刻倒序）
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`): 长度: [0, 128]；关键字模糊匹配，命中摘要 / 变更字段（detail JSONB 文本）/ 单据 id 任意子串，忽略大小写
  - `aggregateTypes` (`string[]`): repeat-key；聚合类型多选，如 SalesOrder / Customer；取值为各领域注册的类型名
  - `actions` (`string[]`): repeat-key；动作码多选（各领域自定义，如 CREATED）
  - `occurredFrom` (`string (date-time)`): 发生时刻起（含）。 接受任意带时区的 ISO-8601 串，由 controller 按服务器时区转为 LocalDateTime 进 SQL。
  - `occurredTo` (`string (date-time)`): 发生时刻止（含）。同上。
- **Response** (`RespData.data`): `RespPage<ChangelogResponse>`

#### `GET /app-api/changelogs/actions` — 动作码去重列表（当前商户，可按聚合类型限定）
- **Query 参数**: `aggregateTypes` (`string[]`, repeat-key)
- **Response** (`RespData.data`): `string[]`

#### `GET /app-api/changelogs/summary` — 日志中心汇总：时间窗内的变更条数、趋势与改动最多的单据类型
- **Query 参数**: `window` (`string`, 默认: `"7d"`)；`tz` (`string`)
- **Response** (`RespData.data`): `ChangelogSummaryView`

### File - 文件流式访问

#### `GET /app-api/v1/files/{id}/download` — 按文件 ID 下载（带商户归属校验）
> 按文件 id 下载。 与 `/stream` 那条路不同，这里**不**加 `@TenantIgnore`：文件记录的查询走 租户 / 商户上下文过滤，别的商户的文件在这里查不到，所以业务数据（如订单导出结果）只能走这条路 下载。响应用 `attachment`，浏览器直接落盘。
- **请求说明**: 文件不存在或跨商户归属不匹配返回 `HTTP 404`（空体）；流式读取异常返回 `HTTP 500` + `text/plain`（非 `RespData`）
- **Path 参数**: `id*` (`string (int64)`)
- **Response**: 二进制流 / 文件下载（非 `RespData` 信封）

#### `GET /app-api/v1/files/stream` — 预览/下载文件
- **请求说明**: 免 `x-tenant-id` 与 `x-merchant-id`（需 `Authorization: Bearer`；不查库直出对象存储流）；异常时返回 `HTTP 500` + `text/plain`（非 `RespData`）
- **Query 参数**: `path*` (`string`)
- **Response**: 二进制流 / 文件下载（非 `RespData` 信封）

### File - 文件上传

#### `POST /app-api/v1/files/upload` — 上传文件（支持图片/文档）
- **Query 参数**: `isNonExpire` (`boolean`, 默认: `false`)
- **Body** (`multipart/form-data`, 必填):
  - `file*` (`file (binary)`)
- **Response** (`RespData.data`): `FileUploadResponse`

### Geo 公共地区字典

#### `GET /app-api/v1/geo/regions` — 查询国家列表
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `GeoRegionSummaryView[]`

#### `GET /app-api/v1/geo/regions/cities` — 按国家和省州查询城市列表
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Query 参数**: `countryCode*` (`string`, 国家编码)；`regionCode*` (`string`, 省州编码)
- **Response** (`RespData.data`): `GeoCityView[]`

#### `GET /app-api/v1/geo/regions/provinces` — 按国家查询省州列表
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Query 参数**: `countryCode*` (`string`, 国家编码)
- **Response** (`RespData.data`): `GeoProvinceSummaryView[]`

#### `GET /app-api/v1/geo/regions/tree` — 查询公共地区字典树
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `GeoRegionView[]`

### GlobalSearch 全局搜索

#### `GET /app-api/v1/search` — 跨业务全局搜索（关键词联想）
> 携带 x-merchant-id 时搜索该商户，省略时按当前登录用户在当前租户的商户授权搜索。
- **请求说明**: `x-merchant-id` 可选（传则只搜该商户，省略则跨当前用户在当前租户下获授权的全部商户搜索）
- **Query 参数**:
  - `keyword*` (`string`)
  - `docTypes` (`string[]`): repeat-key
  - `size` (`int32`)
- **Response** (`RespData.data`): `SearchResult`

### Mapping 映射中心

#### `GET /app-api/v1/mappings/overview` — 映射中心总览（各类映射的缺口与已配数，一次全量，不分页）
- **Response** (`RespData.data`): `MappingOverviewResult`

### Notification 个人通知开关

#### `GET /app-api/notification-subscriptions` — 我的通知开关（生效值）
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `SubscriptionResult[]`

#### `DELETE /app-api/notification-subscriptions` — 恢复推荐设置：删掉我的全部显式设置
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `null`（无业务载荷）

#### `PUT /app-api/notification-subscriptions/batch` — 批量修改我的通知开关
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Body** (`application/json`, 必填): `SubscriptionBatchUpdateRequest`
- **Response** (`RespData.data`): `null`（无业务载荷）

### Notification 客户邮件收件人（商户端）

#### `GET /app-api/notification-email-recipients` — 本人在当前商户添加的收件人
- **Response** (`RespData.data`): `EmailRecipientResult[]`

#### `POST /app-api/notification-email-recipients` — 新增收件人
- **Body** (`application/json`, 必填): `EmailRecipientCreateRequest`
- **Response** (`RespData.data`): `null`（无业务载荷）

#### `PUT /app-api/notification-email-recipients/{id}` — 修改收件人的显示名、语言与类别
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `EmailRecipientUpdateRequest`
- **Response** (`RespData.data`): `null`（无业务载荷）

#### `DELETE /app-api/notification-email-recipients/{id}` — 删除本人添加的收件人
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `null`（无业务载荷）

### Notification 手机推送设备

#### `POST /app-api/notification-push-devices` — 登记当前用户的推送设备（同一令牌重复登记会刷新，换号登录会改挂到当前用户）
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Body** (`application/json`, 必填): `PushDeviceRegisterRequest`
- **Response** (`RespData.data`): `null`（无业务载荷）

#### `DELETE /app-api/notification-push-devices/{deviceToken}` — 注销当前用户名下的某台推送设备
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Path 参数**: `deviceToken*` (`string`)
- **Response** (`RespData.data`): `null`（无业务载荷）

### Notification 通知实时推送（商户端）

#### `GET /app-api/notification-messages/sse/connect` — 建立 SSE 长连接（实时接收新通知）
- **请求说明**: 必须携带 `Authorization`、`x-tenant-id`、`x-merchant-id`（需使用支持自定义请求头的流式客户端，而非浏览器原生 `EventSource`）；建连首帧 `event: connected` / `data: ok`，通知帧 `event: notification` / `data: {"eventId","eventType","severity","titleZh","titleEn"}`，每 30 秒发送 `:heartbeat` 注释保活；单连接超时 5 分钟，单用户单商户最多 5 条并发连接
- **Response**: SSE 事件流（`text/event-stream`，非 `RespData` 信封）

### Notification 通知事件（商户端）

#### `GET /app-api/notification-events` — 增量拉取通知事件（sinceId 之后，最多 200 条）
- **Query 参数**: `sinceId` (`string (int64)`)；`limit` (`int32`, 默认: `50`，范围: [1, 200])
- **Response** (`RespData.data`): `NotificationEventResult[]`

### Notification 通知事件类型（商户端）

#### `GET /app-api/notification-event-types` — 事件类型按分类分组列表
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `EventTypeGroupResult.CategoryGroup[]`

### Notification 站内通知消息（商户端）

#### `GET /app-api/notification-messages` — 分页查询通知消息（可只看未读）
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `unreadOnly` (`boolean`)
- **Response** (`RespData.data`): `RespPage<NotificationMessageResult>`

#### `PUT /app-api/notification-messages/{id}/read` — 单条消息标记已读
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `null`（无业务载荷）

#### `PUT /app-api/notification-messages/read-all` — 全部消息标记已读
- **Response** (`RespData.data`): `null`（无业务载荷）

#### `GET /app-api/notification-messages/unread-count` — 当前用户未读消息数
- **Response** (`RespData.data`): `int32`

### Task 任务中心

#### `GET /app-api/v1/tasks` — 分页查询本商户的任务
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `taskType` (`string`)
  - `status` (`string`)
  - `creator` (`string`)
  - `createdFrom` (`string (date-time)`)
  - `createdTo` (`string (date-time)`)
- **Response** (`RespData.data`): `RespPage<TaskResponse>`

#### `POST /app-api/v1/tasks` — 提交任务，只落一行排队记录，展开与执行都在后台
- **Body** (`application/json`, 必填): `TaskSubmitRequest`
- **Response** (`RespData.data`): `TaskSubmitResponse`

#### `GET /app-api/v1/tasks/{id}` — 查单个任务的进度，供弹窗轮询
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `TaskResponse`

#### `POST /app-api/v1/tasks/{id}/cancel` — 取消任务，仅排队中的可取消
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/tasks/{id}/items` — 分页查询任务明细，支持按状态筛选与按顺序号增量拉取
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `status` (`string`)
  - `seqNoAfter` (`int32`): 只返回顺序号大于它的明细，供前端增量拉取新处理完的行
- **Response** (`RespData.data`): `RespPage<TaskItemResponse>`

#### `POST /app-api/v1/tasks/{id}/retry` — 对失败项与未处理项重试，建一条新任务
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `TaskSubmitResponse`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `ChangelogResponse`
- `id` (`string (int64)`): 变更记录主键
- `aggregateType` (`string`): 聚合类型，如 SalesOrder / Customer
- `aggregateId` (`string (int64)`): 聚合 id（雪花 ID，框架序列化为字符串）
- `action` (`string`): 动作码（各领域自定义，如 CREATED / CONFIRMED）
- `actorType` (`string`): 操作者类型：SYSTEM / USER / PLUGIN
- `actor` (`string`): 操作者标识（用户 id / plugin:xxx / system）
- `actorName` (`string`): 操作人姓名：actor 是真人用户 id 时反查 IAM 得到，反查不到为 null（运维页回落展示原始 id）
- `actorEmail` (`string`): 操作人邮箱：与 actorName 同源，前端挂 hover 提示区分重名；反查不到为 null
- `summary` (`string`): 一句话摘要（各领域生成，可空）
- `detail` (`map<string, object>`): 事件领域字段（fromStatus / toStatus / changedFields 等，按领域约定）
- `occurredAt` (`string (date-time)`): 发生时刻

#### `ChangelogSummaryView`
日志中心「业务变更记录」卡的汇总结果。 变更记录是纯留痕，没有成败之分——所以在通用的 `LogSummary` 之外， 额外给一份「哪些单据改得最多」的排名，代替另外六张卡的失败清单。
- `summary` (`LogSummary`): 时间窗内的条数与趋势（结局分类恒为「已处理」，失败数恒 0）
- `ranking` (`ChangelogSummaryView.TypeCount[]`): 按单据类型的变更条数排名，多到少

#### `ChangelogSummaryView.TypeCount`
单个单据类型的变更条数。
- `aggregateType` (`string`): 单据类型，如 SalesOrder / Customer（前端按此翻译成中文名并做筛选跳转）
- `count` (`int64 (number | string)`): 该类型在窗口内的变更条数

#### `EmailRecipientCreateRequest`
- `email*` (`string`): 收件人邮箱，必填且需符合邮箱格式
- `displayName` (`string`): 收件人显示名称（可选）
- `locale` (`string`): 格式: `^(en|zh-CN)$`；收件人语言偏好；空表示跟随商户默认语言
- `eventTypes` (`string[]`): 接收的事件大类，至少一项；只能选可订阅、且不是只发给本人的大类

#### `EmailRecipientResult`
本人添加的客户邮件收件人。
- `id` (`string (int64)`): 收件人 ID
- `email` (`string`): 收件邮箱，已转小写
- `displayName` (`string`): 显示名称；没填为 null
- `locale` (`string`): 邮件语言 en / zh-CN；null 表示跟随商户默认语言
- `eventTypes` (`string[]`): 接收的事件大类，例 ["OrderException","ShipmentFailed"]

#### `EmailRecipientUpdateRequest`
修改客户邮件收件人：整体替换显示名、语言与类别，邮箱不能改。 空值语义：displayName、locale 传 null 或不传都表示清空（语言清空即跟随商户默认语言）， 不是「不动」；eventTypes 至少一项。
- `displayName` (`string`): 收件人显示名称；null 表示清空
- `locale` (`string`): 格式: `^(en|zh-CN)$`；收件人语言偏好 en / zh-CN；null 表示清空，跟随商户默认语言
- `eventTypes` (`string[]`): 接收的事件大类，至少一项；只能选可订阅、且不是只发给本人的大类

#### `EventTypeGroupResult.CategoryGroup`
按分类聚合的事件类型分组。
- `category` (`string`): 分类：ORDER / FULFILLMENT / LOGISTICS / EXCEPTION / INVENTORY
- `eventTypes` (`EventTypeGroupResult.EventTypeGroup[]`): 该分类下的事件大类列表

#### `EventTypeGroupResult.EventTypeGroup`
事件大类及其子类。
- `eventType` (`string`): 事件大类编码，如 Exception / Created / Hold
- `nameZh` (`string`): 事件大类中文名称
- `nameEn` (`string`): 事件大类英文名称
- `sortOrder` (`int32`): 排序权重
- `mandatory` (`boolean`): 是否不可退订：true 时站内 BELL 强制发送，订阅页开关置灰不可关闭
- `directed` (`boolean`): 是否定向：true 时只发给相关的那个人（如任务中心只发提交人）、只走站内信，没有邮件开关
- `subTypes` (`EventTypeGroupResult.SubTypeItem[]`): 该大类下的事件子类列表

#### `EventTypeGroupResult.SubTypeItem`
事件子类。
- `subType` (`string`): 事件子类编码，如 AllocationFailed / APIImport
- `nameZh` (`string`): 事件子类中文名称
- `nameEn` (`string`): 事件子类英文名称
- `severity` (`string`): 严重程度：INFO / WARN / ERROR
- `implemented` (`boolean`): 是否已接入 DomainEvent + adapter

#### `FileUploadResponse`
File upload response
- `id` (`string (int64)`): File upload response
- `originalName` (`string`): Original file name
- `storagePath` (`string`): Storage path (S3 relative key)
- `accessUrl` (`string`): Access URL for frontend direct use
- `fileSize` (`int64 (number | string)`): File size in bytes
- `mimeType` (`string`): MIME type

#### `GeoCityView`
城市字典项跨上下文只读视图。
- `code` (`string`): 城市编码
- `name` (`string`): 城市名称

#### `GeoProvinceSummaryView`
省州字典项跨上下文只读视图。
- `code` (`string`): 省州编码
- `name` (`string`): 省州名称
- `localName` (`string`): 本地官方语言自称（非翻译），仅中国省份恰好是中文，其余国家不适合直接展示

#### `GeoProvinceView`
省州字典树节点跨上下文只读视图。
- `code` (`string`): 省州编码
- `name` (`string`): 省州名称
- `cities` (`GeoCityView[]`): 该省州下已启用的城市列表

#### `GeoRegionSummaryView`
国家字典项跨上下文只读视图。
- `code` (`string`): 国家编码，如 US / CN
- `name` (`string`): 国家名称；库中缺失时按国家编码回退取 JDK 显示名
- `iso3Code` (`string`): 三字母国家码，前端与后端国家反查共用
- `localName` (`string`): 国家本地名，前端与后端国家反查共用

#### `GeoRegionView`
地区字典树顶层节点（国家）跨上下文只读视图。
- `code` (`string`): 国家编码，如 US / CN
- `name` (`string`): 国家名称
- `provinces` (`GeoProvinceView[]`): 该国家下已启用的省州列表（含各省城市）

#### `MappingCoverageBar`
覆盖度图上的一根条。 七类映射共用这一个形状：一行是一个「对接点」（销售渠道或仓库），条长表示这个对接点 配了多少。商品映射画成完整的多行图，其余六类在紧凑卡里折叠成一根汇总条，前端两种形态 走同一套数据。 **`total` 为 null 是有意义的信号**，不是漏填。给不给分母的判据是一句话： **这个分母里的每一条，是不是理应都要配**。 是，才给分母：活跃变体理应都上架、都备货，「配了 120 / 一共 233」回答的正是「还差多少」。 不是，就给 null：承运商三十多家、配送服务档位六个，两张表都没有 merchant_id 列，是**平台 全局字典**——商户压根没建过这些行，只会用其中两三家，矩阵天生稀疏。拿全集当分母会算出 1.4% 这种数字，诚实但会被误读成出了问题。给 null 时前端按组内最大值画长度、不显示百分比。 **「谁建的主数据」只是这条判据的代理指标，不要当成判据本身**：商户自建的主数据*通常* 理应都要配，所以目前货主 / 零售商 / 供应商都给了分母。但代理指标会失灵——供应商真上到几千家时， 多数供应商根本不往那个仓库发货，「配了 3 / 一共 4000」就退化成和承运商同样的误导。真遇到了， 改法是这一类的 `total` 传 null，不需要动数据模型；判据本身不变。
- `scopeId` (`string (int64)`): 对接点 id（salesChannelId 或 locationId），供前端做 key，也便于排错时回查
- `label` (`string`): 对接点名字，直接取自渠道 / 仓库主数据
- `scope` (`string`): `CHANNEL` 或 `WAREHOUSE`；`OVERALL` 表示这一根不分对接点， 是该类映射的整体构成（目前只有平台字段映射用）
- `configured` (`string (int64)`): 已配数
- `total` (`int64 (number | string)`): 分母；null 表示没有诚实分母，见上

#### `MappingOverviewResult`
映射中心总览。 `attentionCount` 是**需要处理的分区个数**，不是缺口数字之和——各分区的计数 单位不同（变体 / 映射边 / 翻译格 / 订单原文），求和没有意义。
- `sections` (`MappingSectionResult[]`): 各分区，顺序即展示顺序（见 `MappingSectionKey` 的声明序）
- `attentionCount` (`int32`): 处于 ATTENTION 的分区个数

#### `MappingSampleResult`
缺口的一条具体样例，让用户不点进去也知道缺的是什么。 目前只有配送服务映射会给（未认领的渠道原文 + 近期出现次数）。其余分区的缺口是 「多少个变体 / 多少个格子」这种计数，没有可以列举的自然键，样例为空。
- `label` (`string`): 展示值。**原样透传外部系统给的原文**（如渠道传来的 "Next Day"）， 不做归一——归一后的大写形态是拿来比对的，不是拿给人看的
- `count` (`int64 (number | string)`): 该样例在近期扫描窗口内的出现次数，用于排序与体现轻重

#### `MappingSectionResult`
映射中心总览的一个分区。 `metrics` 刻意用命名 Map 而不是固定字段：各类映射的计数口径天然不齐——商品映射数 的是变体、承运商数的是映射边、货主 / 供应商数的是翻译格、配送服务数的是订单原文。固定字段 会立刻不够用，也会诱使消费方把不同量纲的数字加在一起。 **不同分区的 metrics 不能相加**，前端只能逐个展示并各自标注单位。 同一分区内也未必能加——商品映射的 pendingVariants 是去重后的变体数， 四个分轴计数之和会大于它（一个变体两个轴都缺时各计一次）。
- `key` (`string`): 分区标识（`MappingSectionKey` 的名字）
- `status` (`string`): 三态（`MappingSectionStatus` 的名字）
- `metrics` (`map<string, string (int64)>`): 命名计数，无数字时为空 Map
- `samples` (`MappingSampleResult[]`): 缺口的具体样例（按出现次数降序，已截断到展示条数），无可列举样例时为空列表
- `bars` (`MappingCoverageBar[]`): 覆盖度图的数据，按「先渠道后仓库」排列。**一个都没配的对接点也会出现** （configured = 0），画不出空条的话用户就看不出「这个渠道还没开始铺」

#### `NotificationEventResult`
通知事件流水结果。
- `id` (`string (int64)`): 事件主键，雪花 ID
- `eventType` (`string`): 事件大类编码，如 Exception / Created / Hold
- `subType` (`string`): 事件子类编码，如 AllocationFailed / APIImport
- `severity` (`string`): 严重程度：INFO / WARN / ERROR
- `titleZh` (`string`): 事件标题（中文）
- `titleEn` (`string`): 事件标题（英文）
- `summaryZh` (`string`): 事件摘要（中文）
- `summaryEn` (`string`): 事件摘要（英文）
- `suggestionZh` (`string`): 建议操作（中文）
- `suggestionEn` (`string`): 建议操作（英文）
- `sourceType` (`string`): 来源聚合类型，如 SALES_ORDER
- `sourceId` (`string`): 来源业务 ID，如订单号
- `targetPath` (`string`): 前端跳转路径
- `deduplicationKey` (`string`): 去重键，同键的旧事件会被标记为已替代
- `payload` (`map<string, object>`): 完整业务数据
- `occurredAt` (`string (date-time)`): 事件发生时间

#### `NotificationMessageResult`
- `id` (`string (int64)`): 关联的通知事件主键，雪花 ID
- `eventType` (`string`): 事件大类编码，如 Exception / Created / Hold
- `subType` (`string`): 事件子类编码，如 AllocationFailed / APIImport
- `severity` (`string`): 严重程度：INFO / WARN / ERROR
- `titleZh` (`string`): 事件标题（中文）
- `titleEn` (`string`): 事件标题（英文）
- `summaryZh` (`string`): 事件摘要（中文）
- `summaryEn` (`string`): 事件摘要（英文）
- `suggestionZh` (`string`): 建议操作（中文）
- `suggestionEn` (`string`): 建议操作（英文）
- `targetPath` (`string`): 前端跳转路径
- `createdAt` (`int64 (number | string)`): 事件发生时间，UTC epoch 毫秒
- `isRead` (`boolean`): 当前用户是否已读

#### `PushDeviceRegisterRequest`
iOS App 登记当前登录用户的手机推送设备。
- `deviceToken*` (`string`): 格式: `^[0-9a-fA-F]{32,200}$`；APNs 设备令牌，十六进制串（目前 64 位，Apple 未承诺长度不变）
- `apnsEnvironment*` (`string`): 格式: `SANDBOX|PRODUCTION`；APNs 环境：SANDBOX 开发构建（Xcode 直装） / PRODUCTION TestFlight 与 App Store 安装
- `locale` (`string`): 长度: [0, 32]；设备界面语言（如 zh-Hans-CN、en-US），决定推送文案语言；可空，空按英文

#### `SearchHit`
全局搜索单条命中结果（对外契约）。 单据的展示字段（title / subtitle / detailUrl）在文档写入 ES 时 由各业务 BC 的 `SearchDocumentProvider` 拼好，商户名称由查询应用层补齐。
- `docType` (`string`): 文档类型；与 `DocType#name()` 对应
- `id` (`string`): 业务主键（雪花 ID 转字符串；ES doc _id = "{docType}:{id}"）
- `title` (`string`): 展示主标题（如订单号 SO-20260413-00001）；可能含 `<mark>` 高亮
- `subtitle` (`string`): 展示副标题（如客户名 / 外部单号）；可能含 `<mark>` 高亮
- `status` (`string`): 状态码；前端按 docType 自行映射为徽章
- `detailUrl` (`string`): 前端详情页路径（含 merchantSlug 前缀，provider 装配时已拼好），如 "/acme/sales-orders/123"
- `payload` (`map<string, object>`): 前端展示用的原始字段，按 docType 各异（如 currency / totalAmount）
- `merchantId` (`string`): 命中单据所属的商户 ID
- `merchantName` (`string`): 命中单据所属的商户名称；单商户搜索命中已删除商户的旧索引时为 null

#### `SearchResult`
全局搜索结果聚合（对外契约）。 响应天然按 `DocType` 分组，MVP 阶段只会有 SALES_ORDER 一组； 未来加 FO/OB/SPU 时无需修改本 record，前端按 `#groupCounts` 渲染分组。
- `hits` (`SearchHit[]`): 命中条目列表（已按 ES 打分降序）
- `total` (`int64 (number | string)`): 所有命中数（用于「最多显示 N 条，还有 M 条未展示」提示）
- `groupCounts` (`map<string, int64 (number | string)>`): 各 docType 命中条数，供前端分组渲染（key = DocType.name()）

#### `SqlQueryRequest`
Request for running a read-only SQL query
- `sql*` (`string`): 长度: [0, 20000]；One read-only SELECT statement over the allow-listed business tables. Tenant and merchant conditions are added automatically, so do not write them; filter soft-deleted rows yourself with deleted = 0 on every table. WITH (CTE), schema-qualified table names and subqueries outside WHERE / FROM / JOIN are rejected. The top-level LIMIT is clamped to 500.

#### `SqlQueryResponse`
Result of a read-only SQL query; failures come back with ok = false and the reason in error
- `ok` (`boolean`): Whether the query ran successfully
- `status` (`string`): 枚举: `SUCCESS | REJECTED | ERROR | TIMEOUT | RATE_LIMITED`；SUCCESS / REJECTED (failed validation, never reached the database) / ERROR (database error, such as an unknown column) / TIMEOUT (ran over 30 seconds) / RATE_LIMITED (open API only: over 60 queries per minute for this installation; the HTTP status is 429)
- `error` (`string`): Rejection reason or database error message; null when ok = true
- `rows` (`map<string, object>[]`): Result rows (column name to value); null when ok = false. When joined tables share a column name the later one wins, so use aliases. Snowflake IDs come back as strings and timestamps as UTC ISO strings
- `rowCount` (`int32`): Number of rows returned
- `limitReached` (`boolean`): Whether the 500-row cap was reached; results may be truncated, so add filters, aggregate, or page with LIMIT / OFFSET
- `durationMs` (`int64 (number | string)`)

#### `SubscriptionBatchUpdateRequest`
- `items*` (`SubscriptionBatchUpdateRequest.Item[]`): 待更新的开关列表，不可为空

#### `SubscriptionBatchUpdateRequest.Item`
单条开关。
- `eventType*` (`string`): 事件大类编码，如 OrderException / TaskCenter
- `channel*` (`string`): 通知通道：BELL 站内信 / EMAIL 邮件
- `enabled*` (`boolean`): 是否接收

#### `SubscriptionResult`
- `eventType` (`string`): 事件大类编码，如 Exception / Created / Hold
- `nameZh` (`string`): 事件大类中文名称
- `nameEn` (`string`): 事件大类英文名称
- `category` (`string`): 分类：ORDER / FULFILLMENT / LOGISTICS / EXCEPTION / INVENTORY
- `channels` (`map<string, boolean>`): 本人各通道的生效值：BELL 站内信 / EMAIL 邮件；定向大类没有 EMAIL

#### `TaskItemResponse`
- `id` (`string (int64)`): 明细 ID
- `seqNo` (`int32`): 任务内顺序号
- `targetType` (`string`): 处理对象类型
- `targetId` (`string (int64)`): 处理对象 ID
- `targetLabel` (`string`): 处理对象展示标签
- `status` (`string`): 明细状态：PENDING / SUCCEEDED / FAILED / SKIPPED
- `errorCode` (`string`): 失败错误码
- `errorReason` (`string`): 失败原因；跳过时是跳过原因

#### `TaskResponse`
- `id` (`string (int64)`): 任务 ID
- `taskNo` (`string`): 任务号，例：TSK-20260831-00001
- `taskType` (`string`): 任务类型码
- `status` (`string`): 任务状态：QUEUED / RUNNING / COMPLETED / FAILED / CANCELLED
- `total` (`int32`): 明细总条数，骨架建成前为空
- `processed` (`int32`): 已处理条数
- `succeeded` (`int32`): 处理成功条数
- `failed` (`int32`): 处理失败条数，大于 0 即部分失败
- `skipped` (`int32`): 跳过条数
- `startedAt` (`string (date-time)`): 开始执行时间
- `finishedAt` (`string (date-time)`): 进入终态的时间
- `retryOfTaskId` (`string (int64)`): 重试来源任务 ID
- `retryOfTaskNo` (`string`): 重试来源任务号，页面上点它切到源任务
- `errorReason` (`string`): 整体失败原因
- `resultFileId` (`string (int64)`): 结果文件 ID，仅导出任务跑成功后有值，前端据此拼下载链接
- `creator` (`string`): 提交人用户 ID（系统触发时是 system 之类的非数字标识）
- `operatorName` (`string`): 提交人姓名，为空时前端回落展示 creator 原值
- `operatorEmail` (`string`): 提交人邮箱
- `createTime` (`string (date-time)`): 提交时间

#### `TaskSubmitRequest`
提交任务请求。
- `taskType*` (`string`): 任务类型码，例：SALES_ORDER_BATCH_APPROVE
- `params` (`map<string, object>`): 业务入参，字段由该任务类型的处理器定义，提交时按其声明的类型校验

#### `TaskSubmitResponse`
提交 / 重试任务的响应。
- `id` (`string (int64)`): 任务 ID
- `taskNo` (`string`): 任务号，例：TSK-20260831-00001
