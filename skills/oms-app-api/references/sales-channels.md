# 销售渠道、渠道同步与订单导入信封

> 涵盖：销售渠道管理、渠道订单/商品/库存同步控制、销售订单导入信封记录与重试。共 **37** 个端点、**54** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **ChannelSync 销售渠道同步控制**（10）
  - `GET /app-api/v1/sales-channels/{channelId}/sync` — 列出销售渠道的同步资源（融合定义 + 当前值 + 状态；按插件能力动态）
  - `PUT /app-api/v1/sales-channels/{channelId}/sync/{resourceType}` — 写某同步资源的开关 / 周期 / 专属字段
  - `POST /app-api/v1/sales-channels/{channelId}/sync/{resourceType}/import` — 导入选定的渠道订单（同步跑完返回逐条结果）
  - `GET /app-api/v1/sales-channels/{channelId}/sync/{resourceType}/options` — 拉某资源专属字段的动态候选集（如库存目标 Shopify location，实时查）
  - `POST /app-api/v1/sales-channels/{channelId}/sync/{resourceType}/reset-full` — 重置某资源全量游标（下次定时任务重新全量）
  - `POST /app-api/v1/sales-channels/{channelId}/sync/{resourceType}/run-now` — 立即执行某资源同步（复用插件 sync.{resourceType}.trigger.v1）
  - `GET /app-api/v1/sales-channels/{channelId}/sync/{resourceType}/runs` — 查某资源最近若干次同步汇总行
  - `GET /app-api/v1/sales-channels/{channelId}/sync/{resourceType}/runs/{runId}/items` — 查某次同步的逐条明细
  - `POST /app-api/v1/sales-channels/{channelId}/sync/{resourceType}/search` — 按条件搜索渠道订单（只查不导，结果标出已在 OMS 里的单）
  - `GET /app-api/v1/sales-channels/order-import-targets` — 列出可手动搜索导入订单的渠道（插件声明了 sync.orders.search.v1 才出现）
- **SalesChannel 销售渠道管理**（19）
  - `GET /app-api/v1/sales-channels` — 分页查询销售渠道
  - `POST /app-api/v1/sales-channels` — 创建销售渠道
  - `GET /app-api/v1/sales-channels/{id}` — 获取销售渠道详情
  - `PUT /app-api/v1/sales-channels/{id}` — 更新销售渠道
  - `GET /app-api/v1/sales-channels/{id}/buyer-data-retention` — 读取销售渠道「买家个人信息保留」设置
  - `PUT /app-api/v1/sales-channels/{id}/buyer-data-retention` — 更新销售渠道「买家个人信息保留」设置（保留天数为空即关闭）
  - `GET /app-api/v1/sales-channels/{id}/default-retailer` — 读取销售渠道「默认零售商」绑定
  - `PUT /app-api/v1/sales-channels/{id}/default-retailer` — 设置销售渠道「默认零售商」绑定
  - `GET /app-api/v1/sales-channels/{id}/default-uom` — 读取销售渠道「默认单位」配置
  - `PUT /app-api/v1/sales-channels/{id}/default-uom` — 更新销售渠道「默认单位」配置
  - `GET /app-api/v1/sales-channels/{id}/fulfillment-writeback` — 读取销售渠道「履约回写」开关
  - `PUT /app-api/v1/sales-channels/{id}/fulfillment-writeback` — 更新销售渠道「履约回写」开关
  - `GET /app-api/v1/sales-channels/{id}/notify-customer` — 读取销售渠道「仓库发货后通知买家」开关
  - `PUT /app-api/v1/sales-channels/{id}/notify-customer` — 更新销售渠道「仓库发货后通知买家」开关
  - `GET /app-api/v1/sales-channels/{id}/order-change-decision` — 读取客户订单变更请求的决定方式
  - `PUT /app-api/v1/sales-channels/{id}/order-change-decision` — 设置客户订单变更请求的决定方式
  - `GET /app-api/v1/sales-channels/by-installation/{providerAppInstallationId}` — 按插件安装实例精确查询已绑定销售渠道
  - `GET /app-api/v1/sales-channels/manual` — 列出可用于手动建单的销售渠道（无插件绑定）
  - `GET /app-api/v1/sales-channels/publish-targets` — 查询商品发布可选销售渠道
- **SalesOrderEnvelope 销售订单导入记录(商户)**（8）
  - `GET /app-api/sales-order-envelopes` — 分页查询导入 envelope
  - `GET /app-api/sales-order-envelopes/{id}` — 查询 envelope 详情(主信息, 不含 issues / revision / payload)
  - `GET /app-api/sales-order-envelopes/{id}/issues` — 查询 envelope 关联的字段级 issue 列表
  - `GET /app-api/sales-order-envelopes/{id}/raw-payload` — 拉取 envelope 原始 payload(5MB 硬截断)
  - `POST /app-api/sales-order-envelopes/{id}/retry` — 手动重试一次 envelope(仅 IMPORT_FAILED 可触发)
  - `POST /app-api/sales-order-envelopes/{id}/retry-with-payload` — 用编辑后的 payload 重新导入 envelope(REJECTED / VALIDATION_FAILED / IMPORT_FAILED 均可触发；RECEIVED 中间态、IMPORTED / UPDATE_DETECTED / 重复 / 乱序事件拒绝)
  - `GET /app-api/sales-order-envelopes/{id}/revision` — 查询 envelope 关联的 revision(UPDATE 路径才有, 否则返 null)
  - `GET /app-api/sales-order-envelopes/summary` — 日志中心汇总：时间窗内的导入量、结局构成与最近记录

## 接口详情

### ChannelSync 销售渠道同步控制

#### `GET /app-api/v1/sales-channels/{channelId}/sync` — 列出销售渠道的同步资源（融合定义 + 当前值 + 状态；按插件能力动态）
- **Path 参数**: `channelId*` (`string (int64)`)
- **Response** (`RespData.data`): `ChannelSyncResourceResponse[]`

#### `PUT /app-api/v1/sales-channels/{channelId}/sync/{resourceType}` — 写某同步资源的开关 / 周期 / 专属字段
- **Path 参数**: `channelId*` (`string (int64)`)；`resourceType*` (`string`)
- **Body** (`application/json`, 必填): `ChannelSyncSettingUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/sales-channels/{channelId}/sync/{resourceType}/import` — 导入选定的渠道订单（同步跑完返回逐条结果）
- **Path 参数**: `channelId*` (`string (int64)`)；`resourceType*` (`string`)
- **Body** (`application/json`, 必填): `ChannelOrderImportRequest`
- **Response** (`RespData.data`): `ChannelOrderImportResponse`

#### `GET /app-api/v1/sales-channels/{channelId}/sync/{resourceType}/options` — 拉某资源专属字段的动态候选集（如库存目标 Shopify location，实时查）
- **Path 参数**: `channelId*` (`string (int64)`)；`resourceType*` (`string`)
- **Query 参数**: `field` (`string`)
- **Response** (`RespData.data`): `ChannelSyncOptionResponse[]`

#### `POST /app-api/v1/sales-channels/{channelId}/sync/{resourceType}/reset-full` — 重置某资源全量游标（下次定时任务重新全量）
- **Path 参数**: `channelId*` (`string (int64)`)；`resourceType*` (`string`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/sales-channels/{channelId}/sync/{resourceType}/run-now` — 立即执行某资源同步（复用插件 sync.{resourceType}.trigger.v1）
- **Path 参数**: `channelId*` (`string (int64)`)；`resourceType*` (`string`)
- **Response** (`RespData.data`): `ChannelSyncRunNowResponse`

#### `GET /app-api/v1/sales-channels/{channelId}/sync/{resourceType}/runs` — 查某资源最近若干次同步汇总行
- **Path 参数**: `channelId*` (`string (int64)`)；`resourceType*` (`string`)
- **Query 参数**: `limit` (`int32`, 默认: `20`，范围: [1, 100])
- **Response** (`RespData.data`): `ChannelSyncRunResponse[]`

#### `GET /app-api/v1/sales-channels/{channelId}/sync/{resourceType}/runs/{runId}/items` — 查某次同步的逐条明细
- **Path 参数**:
  - `channelId*` (`string (int64)`)
  - `resourceType*` (`string`)
  - `runId*` (`string`)
- **Query 参数**: `limit` (`int32`, 默认: `50`，范围: [1, 500])
- **Response** (`RespData.data`): `ChannelSyncRunItemResponse[]`

#### `POST /app-api/v1/sales-channels/{channelId}/sync/{resourceType}/search` — 按条件搜索渠道订单（只查不导，结果标出已在 OMS 里的单）
- **Path 参数**: `channelId*` (`string (int64)`)；`resourceType*` (`string`)
- **Body** (`application/json`, 必填): `ChannelOrderSearchRequest`
- **Response** (`RespData.data`): `ChannelOrderSearchResponse`

#### `GET /app-api/v1/sales-channels/order-import-targets` — 列出可手动搜索导入订单的渠道（插件声明了 sync.orders.search.v1 才出现）
- **Response** (`RespData.data`): `ChannelOrderImportTargetResponse[]`

### SalesChannel 销售渠道管理

#### `GET /app-api/v1/sales-channels` — 分页查询销售渠道
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `name` (`string`)
  - `status` (`string`)
  - `includeDetached` (`boolean`)
- **Response** (`RespData.data`): `RespPage<SalesChannelResponse>`

#### `POST /app-api/v1/sales-channels` — 创建销售渠道
- **Body** (`application/json`, 必填): `SalesChannelCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/sales-channels/{id}` — 获取销售渠道详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesChannelResponse`

#### `PUT /app-api/v1/sales-channels/{id}` — 更新销售渠道
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesChannelUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/sales-channels/{id}/buyer-data-retention` — 读取销售渠道「买家个人信息保留」设置
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesChannelBuyerDataRetentionResponse`

#### `PUT /app-api/v1/sales-channels/{id}/buyer-data-retention` — 更新销售渠道「买家个人信息保留」设置（保留天数为空即关闭）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesChannelBuyerDataRetentionRequest`
- **Response** (`RespData.data`): `SalesChannelBuyerDataRetentionResponse`

#### `GET /app-api/v1/sales-channels/{id}/default-retailer` — 读取销售渠道「默认零售商」绑定
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesChannelDefaultRetailerResponse`

#### `PUT /app-api/v1/sales-channels/{id}/default-retailer` — 设置销售渠道「默认零售商」绑定
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesChannelDefaultRetailerRequest`
- **Response** (`RespData.data`): `SalesChannelDefaultRetailerResponse`

#### `GET /app-api/v1/sales-channels/{id}/default-uom` — 读取销售渠道「默认单位」配置
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesChannelDefaultUomResponse`

#### `PUT /app-api/v1/sales-channels/{id}/default-uom` — 更新销售渠道「默认单位」配置
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesChannelDefaultUomRequest`
- **Response** (`RespData.data`): `SalesChannelDefaultUomResponse`

#### `GET /app-api/v1/sales-channels/{id}/fulfillment-writeback` — 读取销售渠道「履约回写」开关
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesChannelFulfillmentWritebackResponse`

#### `PUT /app-api/v1/sales-channels/{id}/fulfillment-writeback` — 更新销售渠道「履约回写」开关
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesChannelFulfillmentWritebackRequest`
- **Response** (`RespData.data`): `SalesChannelFulfillmentWritebackResponse`

#### `GET /app-api/v1/sales-channels/{id}/notify-customer` — 读取销售渠道「仓库发货后通知买家」开关
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesChannelNotifyCustomerResponse`

#### `PUT /app-api/v1/sales-channels/{id}/notify-customer` — 更新销售渠道「仓库发货后通知买家」开关
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesChannelNotifyCustomerRequest`
- **Response** (`RespData.data`): `SalesChannelNotifyCustomerResponse`

#### `GET /app-api/v1/sales-channels/{id}/order-change-decision` — 读取客户订单变更请求的决定方式
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesChannelOrderChangeDecisionResponse`

#### `PUT /app-api/v1/sales-channels/{id}/order-change-decision` — 设置客户订单变更请求的决定方式
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesChannelOrderChangeDecisionRequest`
- **Response** (`RespData.data`): `SalesChannelOrderChangeDecisionResponse`

#### `GET /app-api/v1/sales-channels/by-installation/{providerAppInstallationId}` — 按插件安装实例精确查询已绑定销售渠道
- **Path 参数**: `providerAppInstallationId*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesChannelResponse`

#### `GET /app-api/v1/sales-channels/manual` — 列出可用于手动建单的销售渠道（无插件绑定）
- **Response** (`RespData.data`): `SalesChannelResponse[]`

#### `GET /app-api/v1/sales-channels/publish-targets` — 查询商品发布可选销售渠道
- **Response** (`RespData.data`): `SalesChannelPublishTargetResponse[]`

### SalesOrderEnvelope 销售订单导入记录(商户)

#### `GET /app-api/sales-order-envelopes` — 分页查询导入 envelope
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `ingestStatuses` (`string[]`): repeat-key；处理终态多选过滤。 取值: IMPORTED / UPDATE_DETECTED / DUPLICATE_IGNORED / STALE_IGNORED / VALIDATION_FAILED / REJECTED / IMPORT_FAILED / RECEIVED
  - `salesChannelIds` (`string (int64)[]`): repeat-key；销售渠道 ID 多选过滤。直接对应 envelope.sales_channel_id 字段（写入即落地）， 不再通过 sales_order 反查；失败态 envelope 也能命中。
  - `eventTypes` (`string[]`): repeat-key；事件类型多选: ORDER_CREATED / ORDER_UPDATED / ORDER_CANCELLED / ...
  - `retryableOnly` (`boolean`): 仅看可重试的失败: 等价于 retryable=1 AND ingest_status=IMPORT_FAILED
  - `createTimeStart` (`string (date-time)`): 接收时间范围起(含)。 前端按展示时区把日历日换算成带时区 ISO(如 2026-07-03T07:00:00.000Z)传入, 应用层统一转 UTC 与 create_time(UTC 存储)按墙钟比较。契约：提交携带时区、 DB 存 UTC、返回 UTC 前端自转。
  - `createTimeEnd` (`string (date-time)`): 接收时间范围止(含); 格式同 createTimeStart
  - `keyword` (`string`): 长度: [0, 256]；统一搜索关键字。 对 externalOrderNo / salesOrderNo / externalOrderId 三字段做 ILIKE '%keyword%' OR 模糊匹配。
- **Response** (`RespData.data`): `RespPage<SalesOrderEnvelopeResponse>`

#### `GET /app-api/sales-order-envelopes/{id}` — 查询 envelope 详情(主信息, 不含 issues / revision / payload)
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesOrderEnvelopeResponse`

#### `GET /app-api/sales-order-envelopes/{id}/issues` — 查询 envelope 关联的字段级 issue 列表
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `EnvelopeIssueResponse[]`

#### `GET /app-api/sales-order-envelopes/{id}/raw-payload` — 拉取 envelope 原始 payload(5MB 硬截断)
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `RawPayloadResponse`

#### `POST /app-api/sales-order-envelopes/{id}/retry` — 手动重试一次 envelope(仅 IMPORT_FAILED 可触发)
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `EnvelopeRetryResponse`

#### `POST /app-api/sales-order-envelopes/{id}/retry-with-payload` — 用编辑后的 payload 重新导入 envelope(REJECTED / VALIDATION_FAILED / IMPORT_FAILED 均可触发；RECEIVED 中间态、IMPORTED / UPDATE_DETECTED / 重复 / 乱序事件拒绝)
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesOrderPluginImportRequest`
- **Response** (`RespData.data`): `EnvelopeRetryResponse`

#### `GET /app-api/sales-order-envelopes/{id}/revision` — 查询 envelope 关联的 revision(UPDATE 路径才有, 否则返 null)
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `EnvelopeRevisionResponse`

#### `GET /app-api/sales-order-envelopes/summary` — 日志中心汇总：时间窗内的导入量、结局构成与最近记录
- **Query 参数**: `window` (`string`, 默认: `"7d"`)；`tz` (`string`)
- **Response** (`RespData.data`): `LogSummary`（见 `common-schemas.md`）

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `ChannelOrderImportRequest`
渠道订单导入请求体（POST .../sync/{resourceType}/import）。 订单来自本渠道一次搜索结果中被勾选的行。上限 20 条：导入是同步的——插件跑完整批 （拉详情 → 映射 → 推 OMS）才返回，必须落在一次能力调用的超时窗口内。实测单条约 3 秒、 插件侧 5 条并发，20 条约 60 秒，与 ChannelSyncApplicationService 那边 120 秒的超时配套。 要导更多就分几次。
- `orders*` (`ChannelOrderImportRequest.OrderRef[]`): 待导入订单标识列表。 元素上的 `@Valid` 与 `@NotNull` 都不能省：不写 `@Valid`， `OrderRef` 里的 `@NotBlank` 根本不会被执行，空单号会一路穿到插件； 不写 `@NotNull`，`{"orders":[null]}` 会在 Controller 取字段时 NPE。

#### `ChannelOrderImportRequest.OrderRef`
订单标识对：单号必填（同时是结果回填的对齐键），内部主键可空（有则插件直拉详情省一次搜索）
- `externalOrderNo*` (`string`): 平台可见订单号
- `externalOrderId` (`string`): 平台内部订单主键，可空

#### `ChannelOrderImportResponse`
渠道订单导入响应——同步跑完的逐条结果，前端就地回填候选列表行。
- `results` (`ChannelOrderImportResponse.Item[]`): 逐条结果，按 `externalOrderNo` 与候选行对齐

#### `ChannelOrderImportResponse.Item`
- `externalOrderNo` (`string`): 平台订单号，回填对齐键
- `status` (`string`): `pushed` 已进 OMS / `duplicate` 已有该单 / `conflict` 版本冲突 / `failed` 本条失败
- `errorCode` (`string`): 失败码（插件自定义），成功为 null
- `errorMessage` (`string`): 失败说明，成功为 null

#### `ChannelOrderImportTargetResponse`
可手动搜索导入订单的渠道响应（GET /app-api/v1/sales-channels/order-import-targets）。
- `id` (`string (int64)`): 渠道 id（雪花，框架自动序列化为 String）
- `name` (`string`): 渠道名
- `code` (`string`): 渠道编码
- `pluginCode` (`string`): 所属插件代码，前端拼图标 URL 用
- `importFilterSchema` (`object`): 该渠道特有筛选条件 JSONSchema；无则 null（前端只渲染通用两轴）

#### `ChannelOrderSearchRequest`
渠道订单搜索请求体（POST .../sync/{resourceType}/search）。 全部条件是 AND 关系，各自为空即不参与过滤——都为空时等于「拉最近的一页」，由插件 按自己的缺省排序返回。`extraFilters` 的键由插件 manifest 的 `syncResources[].importFilterSchema` 定义，OMS 原样透传不解释内容。
- `externalOrderNos` (`string[]`): 平台订单号精确匹配；null / 空 = 不按单号过滤
- `updatedAtFrom` (`string (date-time)`): 订单更新时间下界（含）；null = 不限
- `updatedAtTo` (`string (date-time)`): 订单更新时间上界（含）；null = 不限
- `extraFilters` (`object`): 渠道特有筛选条件，按插件 importFilterSchema；null / 空 = 无
- `cursor` (`string`): 上一页返回的 nextCursor；null = 取第一页
- `limit` (`int32`): 范围: [1, 100]；单页条数上限；null 时由插件取缺省值

#### `ChannelOrderSearchResponse`
渠道订单搜索响应——候选订单 + 游标翻页信息。
- `orders` (`ChannelOrderSearchResponse.Candidate[]`): 本页候选订单
- `nextCursor` (`string`): 下一页游标；无更多时为 null
- `hasMore` (`boolean`): 是否还有下一页（前端据此显隐「加载更多」）

#### `ChannelOrderSearchResponse.Candidate`
- `externalOrderNo` (`string`): 平台可见订单号，行的唯一键
- `externalOrderId` (`string`): 平台内部订单主键，可空
- `placedAt` (`string (date-time)`): 下单时间，可空
- `updatedAt` (`string (date-time)`): 渠道侧最后更新时间，可空（搜索时间窗筛的就是这个轴）
- `customerName` (`string`): 买家名，可空
- `totalAmount` (`number`): 订单总金额，可空
- `currency` (`string`): 总金额币种（ISO 4217）；金额非空时必有
- `financialStatus` (`string`): 渠道侧支付状态原文，可空
- `fulfillmentStatus` (`string`): 渠道侧履约状态原文，可空
- `isTestOrder` (`boolean`): 是否渠道侧测试订单
- `cancelledAt` (`string (date-time)`): **渠道侧**取消时刻，非空即渠道那张单已取消。与 `omsOrder.status` 描述的 OMS 侧状态是两件独立的事
- `cancelReason` (`string`): 取消原因原文，可空
- `itemQuantity` (`int32`): 商品总件数，可空
- `shipToSummary` (`string`): 收货地摘要，可空
- `sourceName` (`string`): 建单来源名，可空
- `tags` (`string[]`): 渠道侧订单标签，无则 null
- `note` (`string`): 渠道侧订单备注，可空
- `omsOrder` (`ChannelOrderSearchResponse.OmsOrderRef`): 已在 OMS 里时的对应单，未导入为 null

#### `ChannelOrderSearchResponse.OmsOrderRef`
候选行对应的 OMS 单。
- `salesOrderId` (`string (int64)`): OMS 销售订单 id（下发为字符串，雪花 id 超出 JS 安全整数）
- `orderNo` (`string`): OMS 单号
- `status` (`string`): OMS 侧订单状态
- `recoverCandidate` (`boolean`): 仅在 OMS 取消、未归档且未清除买家信息的单才可能恢复。实际恢复时仍需校验履约状态。

#### `ChannelSyncOptionResponse`
同步资源专属字段动态候选集单项响应（前端下拉项）。
- `value` (`string`): 下拉项 value，写入资源专属字段
- `label` (`string`): 下拉项展示标签

#### `ChannelSyncResourceResponse`
销售渠道单个同步资源的融合视图响应（定义 + 当前值 + 状态）。
- `resourceType` (`string`): 资源类型（orders / products / inventory …）
- `displayName` (`map<string, object>`): 资源显示名（I18nValue Map）
- `description` (`map<string, object>`): 资源说明（I18nValue Map），可空
- `paramsSchema` (`map<string, object>`): 资源专属字段 JSONSchema，可空
- `optionsDictionary` (`string`): 专属字段动态候选集字典 type；无则 null（前端只判空决定是否渲染动态下拉）
- `enabled` (`boolean`): 是否启用定时同步
- `intervalSeconds` (`int32`): 同步周期（秒）
- `effectiveMode` (`string`): 当前实际同步模式，无则 null
- `lastSyncStatus` (`string`): 上次同步状态
- `lastSyncedAt` (`string`): 上次同步时间（ISO 字符串），无则 null
- `lastSyncMessage` (`string`): 上次同步附加说明，无则 null
- `fields` (`map<string, object>`): 资源专属字段当前值

#### `ChannelSyncRunItemResponse`
同步运行日志单条明细响应。字段镜像插件 sync_item。
- `id` (`string`): sync_item 雪花 id（String）
- `externalId` (`string`): 外部对象 id
- `externalRef` (`string`): 外部对象可读引用（订单号 / SKU），无则 null
- `status` (`string`): pushed / skipped / conflict / failed …
- `quantity` (`int32`): 写入值，无则 null
- `delta` (`int32`): 变化量，无则 null
- `trackingId` (`string`): 跨系统处理追踪 id（订单同步为 OMS inbound envelope id），无则 null
- `errorCode` (`string`): 错误码，无则 null
- `errorMessage` (`string`): 错误明细，无则 null
- `createdAt` (`string`): 明细产生时间（ISO 字符串）

#### `ChannelSyncRunNowResponse`
立即执行同步的响应。
- `started` (`boolean`): 本次是否真的发起了一轮同步（false=被跳过，前端弹提示而非成功）
- `reason` (`string`): 未发起原因：ALREADY_RUNNING=已在运行；DISABLED=未启用同步；started=true 时为 null
- `message` (`string`): 插件侧人类可读说明，可空

#### `ChannelSyncRunResponse`
同步运行日志汇总行响应。字段镜像插件 sync_run。
- `id` (`string`): sync_run 雪花 id（String，避免前端精度丢失）
- `resourceType` (`string`): 资源类型
- `startedAt` (`string`): 开始时间（ISO 字符串）
- `finishedAt` (`string`): 结束时间（ISO 字符串），未结束为 null
- `status` (`string`): running / success / partial / failed
- `mode` (`string`): backfill / incremental / realtime
- `fetchedCount` (`int32`): 本次拉取条数
- `pushedCount` (`int32`): 本次推送 / 入库条数
- `duplicateCount` (`int32`): 重复条数
- `conflictCount` (`int32`): 冲突条数
- `failedCount` (`int32`): 失败条数
- `deletedCount` (`int32`): 删除条数
- `skippedCount` (`int32`): 跳过条数
- `errorMessage` (`string`): 整次错误说明，无则 null

#### `ChannelSyncSettingUpdateRequest`
销售渠道同步设置写入请求体（PUT .../sync/{resourceType}）。 三态语义：`enabled` / `intervalSeconds` 为 null 表示本次不动该字段 （前端开关即时生效只传 enabled，周期 + 专属字段攒批保存一起传）。`fields` 里的 键为资源专属字段（如 `syncStartDate` / `shopifyLocationId`），值为 null 表示清空该字段。
- `enabled` (`boolean`): 启用开关；null = 不动
- `intervalSeconds` (`int32`): 同步周期（秒）；null = 不动
- `fields` (`map<string, object>`): 资源专属字段补丁（值为 null 表示清空）；null / 空 = 不动专属字段

#### `EnvelopeIssueResponse`
销售订单导入 envelope 关联的字段级 issue 响应。 一个 envelope 可挂多条 issue, 详情页 issues tab 一次性渲染。
- `id` (`string`): issue 主键(雪花 ID 字符串)
- `envelopeId` (`string`): 所属 envelope id(雪花 ID 字符串)
- `severity` (`string`): INFO / WARN / ERROR / FATAL
- `issueType` (`string`): PARSE / VALIDATION / IDENTITY / IDEMPOTENCY / SYSTEM / RULE
- `issueCode` (`string`): REQUIRED_FIELD_MISSING / STALE_SOURCE_EVENT / UNKNOWN_IMPORT_EXCEPTION / ...
- `issueMessage` (`string`): 人话描述
- `fieldPath` (`string`): 出问题的字段路径, 例如 shippingAddress / lines[2].sku
- `fieldValue` (`string`): 出问题的字段值字符串截断(脱敏后)
- `expectedType` (`string`): 期望类型描述, 例如 String / yyyy-MM-ddTHH:mm:ssZ
- `retryable` (`int32`): 该问题修复后是否可重试: 0 否 / 1 是
- `createTime` (`string (date-time)`): issue 记录创建时间

#### `EnvelopeRetryResponse`
envelope 手动重试响应。 重试会创建新 envelope 记录本次结果, 旧 envelope 标 retryable=0 + retryCount+1; 新 envelope 是否成功体现在 `#newIngestStatus`。
- `newEnvelopeId` (`string`): 新创建的 envelope id(雪花 ID 字符串), 拉取失败时可能为 null
- `newIngestStatus` (`string`): 新 envelope 终态: IMPORTED / UPDATE_DETECTED / IMPORT_FAILED / ...
- `salesOrderId` (`string`): 关联到的销售订单 id; IMPORTED / UPDATE_DETECTED 才有值, 否则 null
- `salesOrderNo` (`string`): 关联订单号(冗余)
- `triggered` (`boolean`): 是否触发成功; raw payload 缺失等场景下为 false 并填 errorMessage
- `errorMessage` (`string`): 失败时的错误描述

#### `EnvelopeRevisionResponse`
销售订单变更 revision 响应。 UPDATE 路径每个 envelope 落一条; 详情页「变更」tab 拉它拿 before/after 双栏对比。
- `id` (`string`): revision 主键(雪花 ID 字符串)
- `salesOrderId` (`string`): 被变更的销售订单 id(雪花 ID 字符串)
- `salesOrderNo` (`string`): 被变更的销售订单号
- `envelopeId` (`string`): 触发本次变更的 envelope id(雪花 ID 字符串)
- `beforeJson` (`map<string, object>`): 变更前订单聚合 JSON 快照
- `afterJson` (`map<string, object>`): 变更后订单聚合 JSON 快照
- `changedFields` (`string[]`): 顶层变更字段名列表, 例如 ["status","shippingAddress","items"]
- `createTime` (`string (date-time)`): revision 记录创建时间

#### `RawPayloadResponse`
envelope 原始 payload 响应。 后端从对象存储读 rawPayloadRef 拿到字节内容, 5MB 硬截断后以文本回传。 S3 故障或 ref 为空时返回 errorMessage 让前端显示降级提示。
- `contentType` (`string`): MIME Type, 通常 application/json
- `rawPayloadRef` (`string`): 对象存储 key, 可能为 null(S3 故障未上传时)
- `size` (`int64 (number | string)`): payload 实际大小(byte), 截断前的原始大小
- `body` (`string`): payload 文本内容; S3 故障或 ref=null 时为 null
- `truncated` (`boolean`): 是否截断: 超过 5MB 时为 true, body 仅含前 5MB
- `errorMessage` (`string`): 错误信息: ref=null / S3 下载失败时填值, 否则 null

#### `SalesChannelBuyerDataRetentionRequest`
销售渠道「买家个人信息保留」设置入参。 对应 `PUT /app-api/v1/sales-channels/{id}/buyer-data-retention`。
- `retainDays` (`int32`): 范围: [0, 3650]；保留天数：订单已完成或已取消满该天数后清除买家个人信息，开启期间不为该渠道的订单建客户档案。 null = 关闭（不清除、照常建档）。取值 0 到 3650，0 表示完结后即清除。例：30

#### `SalesChannelBuyerDataRetentionResponse`
销售渠道「买家个人信息保留」设置出参。 对应 `GET/PUT /app-api/v1/sales-channels/{id}/buyer-data-retention`。
- `retainDays` (`int32`): 保留天数：订单已完成或已取消满该天数后清除买家个人信息；null = 关闭。例：30

#### `SalesChannelCreateRequest`
手工创建销售渠道入参（前台 OMS UI 走这条）。 字段同 `PluginSalesChannelUpsertRequest`，但 `providerAppInstallationId` 允许手工绑定（一般为空）；所有店铺档案 / 工商地址字段都可空——业务人员按需填， 不强制。`status` / `sourceStatus` 不在本入参——前者由 DomainService 默认 ACTIVE，后者由系统按插件事件控制。
- `name*` (`string`): 渠道名称（用户输入），例：我的 Shopify 美国店
- `code*` (`string`): 渠道编码，同一商户下唯一，例：US-SHOPIFY
- `defaultRetailerId*` (`string (int64)`): 默认零售商 retailer.id（必填，须是当前商户启用中的零售商；订单规则按零售商取默认），例：8001
- `providerAppInstallationId` (`string (int64)`): 绑定的插件安装实例 id，可为空（创建后再绑定）
- `supportedCapabilities` (`string[]`): 该 channel 支持的 OMS→插件 能力码列表（可为空）
- `currency` (`string`): 渠道币种 ISO 4217 代码，例：USD
- `timeZone` (`string`): 渠道时区 IANA 名，例：America/Los_Angeles
- `defaultLocale` (`string`): 渠道默认语言 IETF BCP 47 标签，例：en-US
- `orderNoPrefix` (`string`): 订单号生成规则前缀，例：US-
- `externalId` (`string`): 渠道侧店铺主键 ID，例：shopify-store-12345
- `externalCode` (`string`): 渠道侧店铺人读 handle
- `externalDomain` (`string`): 渠道侧永久店铺域名/host
- `countryCode` (`string`): 店铺注册国家 ISO-3166 alpha-2（如 US）
- `shopOwner` (`string`): 店主姓名
- `contactEmail` (`string`): 店主邮箱（OMS 运营联系用）
- `customerEmail` (`string`): 客服邮箱（对消费者展示）
- `weightUnit` (`string`): 重量单位原文（lb/kg/g/oz）
- `taxesIncluded` (`boolean`): 价格是否含税；null=未知 / true=含税 / false=不含税
- `presentmentCurrencies` (`string[]`): 多币种结算白名单（OMS 侧统一去重+按字母序排序）
- `businessAddress1` (`string`): 店铺注册地址行 1
- `businessAddress2` (`string`): 店铺注册地址行 2
- `businessCity` (`string`): 城市
- `businessProvince` (`string`): 省/州全称
- `businessProvinceCode` (`string`): 省/州代码
- `businessZip` (`string`): 邮编
- `businessPhone` (`string`): 店铺客服电话
- `businessLatitude` (`number`): 注册地址纬度
- `businessLongitude` (`number`): 注册地址经度

#### `SalesChannelDefaultRetailerRequest`
销售渠道「默认零售商」绑定更新入参。 对应 `PUT /app-api/v1/sales-channels/{id}/default-retailer`。解绑走 `DELETE /app-api/v1/sales-channels/{id}/default-retailer` 独立端点，本入参不承载清空语义。
- `retailerId*` (`string (int64)`): 绑定的零售商 retailer.id，必填；须为当前商户下 ACTIVE 零售商

#### `SalesChannelDefaultRetailerResponse`
销售渠道「默认零售商」绑定出参。 对应 `GET/PUT /app-api/v1/sales-channels/{id}/default-retailer`。 未绑定时三字段皆空；绑定的零售商已删（悬挂）时仅 retailerId 有值。
- `retailerId` (`string (int64)`): 绑定的零售商 id；未绑定为空
- `retailerCode` (`string`): 零售商编码（回显用），如 WAYFAIR
- `retailerName` (`string`): 零售商名称（回显用），如 Wayfair

#### `SalesChannelDefaultUomRequest`
销售渠道「默认单位」配置更新入参。 对应 `PUT /app-api/v1/sales-channels/{id}/default-uom`。defaultUom 可空， 由应用层兜底为 EA 并归一化大写。
- `defaultUom` (`string`): 默认下单单位编码（如 EA / PCS）；为空时由后端兜底为 EA

#### `SalesChannelDefaultUomResponse`
销售渠道「默认单位」配置出参。 对应 `GET/PUT /app-api/v1/sales-channels/{id}/default-uom`。
- `defaultUom` (`string`): 默认下单单位编码（如 EA）

#### `SalesChannelFulfillmentWritebackRequest`
销售渠道「履约回写」开关更新入参。 对应 `PUT /app-api/v1/sales-channels/{id}/fulfillment-writeback`。
- `enabled*` (`boolean`): 是否开启履约回写（完成履约后向渠道回写发货 created / tracking / cancelled）

#### `SalesChannelFulfillmentWritebackResponse`
销售渠道「履约回写」开关出参。 对应 `GET/PUT /app-api/v1/sales-channels/{id}/fulfillment-writeback`。
- `enabled` (`boolean`): 是否开启履约回写（完成履约后向渠道回写发货 created / tracking / cancelled）

#### `SalesChannelNotifyCustomerRequest`
销售渠道「仓库发货后通知买家」开关更新入参。 对应 `PUT /app-api/v1/sales-channels/{id}/notify-customer`。
- `enabled*` (`boolean`): 是否开启：发货首次同步到渠道时要求渠道通知买家；只有插件支持的渠道能开启

#### `SalesChannelNotifyCustomerResponse`
销售渠道「仓库发货后通知买家」开关出参。 对应 `GET/PUT /app-api/v1/sales-channels/{id}/notify-customer`。
- `supported` (`boolean`): 渠道的应用是否能按单控制买家通知；false 时页面不提供该开关
- `enabled` (`boolean`): 是否开启：发货首次同步到渠道时要求渠道通知买家

#### `SalesChannelOrderChangeDecisionRequest`
设置客户变更请求的决定方式；必填，不允许通过 null 清空。
- `orderChangeDecisionMode*` (`string`): 枚举: `MANUAL | AUTOMATIC`

#### `SalesChannelOrderChangeDecisionResponse`
客户变更请求的渠道级决定配置。
- `orderChangeDecisionMode` (`string`): 枚举: `MANUAL | AUTOMATIC`

#### `SalesChannelPublishTargetResponse`
商品发布可选销售渠道响应。
- `id` (`string (int64)`)
- `name` (`string`): 渠道名称（用户输入）
- `code` (`string`): 渠道编码，同一商户下唯一
- `status` (`string`): 用户主动控制的运营状态：ACTIVE / INACTIVE / MAINTENANCE
- `sourceStatus` (`string`): 系统自动控制的来源状态：ACTIVE / DETACHED
- `providerAppInstallationId` (`string (int64)`)
- `installationCode` (`string`): 关联 installation code；手工渠道为 null
- `pluginCode` (`string`): 关联插件 code（如 shopify）；手工渠道为 null
- `externalCode` (`string`): 渠道侧店铺人读 handle
- `externalTargetKey` (`string`): 插件授权目标的不透明键，只用于展示与目标识别。
- `currency` (`string`): 渠道币种 ISO 4217 代码，例：USD
- `timeZone` (`string`): 渠道时区 IANA 名，例：America/Los_Angeles

#### `SalesChannelResponse`
- `id` (`string (int64)`)
- `name` (`string`): 渠道名称（用户输入）
- `code` (`string`): 渠道编码，同一商户下唯一
- `status` (`string`): 用户主动控制的运营状态：ACTIVE / INACTIVE / MAINTENANCE
- `sourceStatus` (`string`): 系统自动控制的来源状态：ACTIVE / DETACHED
- `providerAppInstallationId` (`string (int64)`)
- `installationCode` (`string`): 关联 installation code，前端按实例查询能力矩阵；手工渠道为 null
- `pluginCode` (`string`): 关联插件 code（如 shopify），前端用于查插件 Logo；手工渠道为 null
- `supportedCapabilities` (`string[]`): 该 channel 支持的 OMS→插件 能力码列表
- `currency` (`string`): 渠道币种 ISO 4217 代码，例：USD
- `timeZone` (`string`): 渠道时区 IANA 名，例：America/Los_Angeles
- `defaultLocale` (`string`): 渠道默认语言 IETF BCP 47 标签，例：en-US
- `orderNoPrefix` (`string`): 订单号生成规则前缀，例：US-
- `externalId` (`string`): 渠道侧店铺主键 ID，例：shopify-store-12345
- `externalCode` (`string`): 渠道侧店铺人读 handle
- `externalDomain` (`string`): 渠道侧永久店铺域名/host，例 ouai.myshopify.com
- `countryCode` (`string`): 店铺注册国家 ISO-3166 alpha-2，例 US
- `shopOwner` (`string`): 店主姓名
- `contactEmail` (`string`): 店主邮箱（OMS 运营联系用）
- `customerEmail` (`string`): 客服邮箱（对消费者展示）
- `weightUnit` (`string`): 重量单位，例 lb kg g oz
- `taxesIncluded` (`boolean`): 商品价格是否含税：null=未知 / true=含税 / false=不含税
- `presentmentCurrencies` (`string[]`): 多币种结算白名单，已去重并按字母序排序
- `businessAddress1` (`string`): 店铺注册地址行 1
- `businessAddress2` (`string`): 店铺注册地址行 2
- `businessCity` (`string`): 城市
- `businessProvince` (`string`): 省/州全称
- `businessProvinceCode` (`string`): 省/州代码
- `businessZip` (`string`): 邮编
- `businessPhone` (`string`): 店铺客服电话
- `businessLatitude` (`number`): 注册地址纬度
- `businessLongitude` (`number`): 注册地址经度
- `createTime` (`string (date-time)`): 渠道创建时间
- `updateTime` (`string (date-time)`): 渠道最后更新时间

#### `SalesChannelUpdateRequest`
销售渠道更新入参。 **更新语义**：所有字段都是可选项——传值即更新对应列，不传或传 null 则保留原值不变（MyBatis-Plus 默认 `FieldStrategy.NOT_NULL`）。 因此本对象**无法表达「显式清空」字段**（例如把 currency 从 USD 改回空）， 此类需求出现时再引入 Command 层的 Optional 模式区分「未传」与「传 null」。 **不更新**：`code` 与 `sourceStatus` 不在此入参中——前者由数据库 唯一约束守护、改名走另开渠道；后者由系统按插件卸载/重装事件控制。
- `name` (`string`): 渠道名称（用户输入）
- `status` (`string`): 用户主动控制的运营状态：ACTIVE / INACTIVE / MAINTENANCE
- `providerAppInstallationId` (`string (int64)`): 绑定的插件安装实例 id
- `supportedCapabilities` (`string[]`): 该 channel 支持的 OMS→插件 能力码列表
- `currency` (`string`): 渠道币种 ISO 4217 代码，例：USD
- `timeZone` (`string`): 渠道时区 IANA 名，例：America/Los_Angeles
- `defaultLocale` (`string`): 渠道默认语言 IETF BCP 47 标签，例：en-US
- `orderNoPrefix` (`string`): 订单号生成规则前缀，例：US-
- `externalId` (`string`): 渠道侧店铺主键 ID，例：shopify-store-12345
- `externalCode` (`string`): 渠道侧店铺人读 handle
- `externalDomain` (`string`): 渠道侧永久店铺域名/host
- `countryCode` (`string`): 店铺注册国家 ISO-3166 alpha-2，例：US
- `shopOwner` (`string`): 店主姓名
- `contactEmail` (`string`): 店主邮箱（OMS 运营联系用）
- `customerEmail` (`string`): 客服邮箱（对消费者展示）
- `weightUnit` (`string`): 重量单位原文（lb/kg/g/oz）
- `taxesIncluded` (`boolean`): 价格是否含税；null=不动 / true=含税 / false=不含税
- `presentmentCurrencies` (`string[]`): 多币种结算白名单；null=不动
- `businessAddress1` (`string`): 店铺注册地址行 1
- `businessAddress2` (`string`): 店铺注册地址行 2
- `businessCity` (`string`): 城市
- `businessProvince` (`string`): 省/州全称
- `businessProvinceCode` (`string`): 省/州代码
- `businessZip` (`string`): 邮编
- `businessPhone` (`string`): 店铺客服电话
- `businessLatitude` (`number`): 注册地址纬度
- `businessLongitude` (`number`): 注册地址经度

#### `SalesOrderEnvelopeResponse`
销售订单导入 envelope 响应(列表 + 详情通用)。 列表行 / 详情主信息共用同一份 schema 简化前端；issue / revision / raw payload 由独立子接口按需拉取(避免列表大字段拖累查询)。 tenantId / merchantId 仅 admin 路径填值；商户态接口固定返 null(运营自身上下文已知)。
- `id` (`string`): envelope 主键(雪花 ID 字符串)
- `tenantId` (`string`): 租户 ID(仅 admin 路径填值)
- `merchantId` (`string`): 商户 ID(仅 admin 路径填值)
- `salesChannelId` (`string`): 关联销售渠道 ID（雪花 ID 字符串，对应 sales_channel.id）
- `salesChannelName` (`string`): 关联销售渠道名称（运营 UI 展示用，应用层批量反查 SalesChannelQueryApplicationService.findByIds 回填）
- `salesChannelCode` (`string`): 渠道编码，用于区分内置兜底渠道和商户自建渠道。
- `sourceKind` (`string`): 来源展示类型：PLUGIN / MANUAL / UNKNOWN，不将无法解析的历史来源视为手工渠道
- `pluginCode` (`string`): 来源插件编码，用于加载 OMS 存储的插件图标
- `sourceAppInstallationId` (`string`): 插件安装实例 ID（plugin_installation.id），失败 envelope 重试入口必需
- `externalOrderId` (`string`): 外部系统内部订单主键（幂等键之一）
- `externalOrderNo` (`string`): 外部系统可见订单编号
- `sourceOrderVersion` (`string`): 平台自身订单版本号（平台不提供时为 null）
- `sourceEventId` (`string`): 平台事件 id（按事件粒度做幂等）
- `eventType` (`string`): ORDER_CREATED / ORDER_UPDATED / ORDER_CANCELLED / ...
- `eventTime` (`string (date-time)`): OMS 收到本次推送的时刻（UTC）
- `sourceCreatedAt` (`string (date-time)`): 平台订单创建时间(UTC)
- `sourceUpdatedAt` (`string (date-time)`): 平台订单更新时间(UTC)，用于识别乱序的过期事件
- `payloadDigest` (`string`): 归一化 payload 的 SHA-256 摘要（64 位十六进制小写）
- `rawPayloadRef` (`string`): 对象存储 key, null 表示 S3 故障时未上传成功
- `ingestStatus` (`string`): 处理状态：RECEIVED / PROCESSING / IMPORTED / UPDATE_DETECTED / DUPLICATE_IGNORED / STALE_IGNORED / TERMINAL_IGNORED / VALIDATION_FAILED / REJECTED / IMPORT_FAILED
- `ingestStage` (`string`): 当前处理阶段：RECEIVE / UPLOAD / NORMALIZE / IDENTITY_RESOLVE / VALIDATE / IDEMPOTENCY_CHECK / UPSERT / DONE
- `rejectReasonCode` (`string`): 拒绝 / 失败原因码
- `rejectReasonMsg` (`string`): 拒绝 / 失败原因人话描述
- `retryable` (`int32`): 是否还会被重试调度：0 否 / 1 是
- `retryCount` (`int32`): 已失败重试次数
- `maxRetryCount` (`int32`): 重试次数上限，达到后 retryable 置 0
- `nextRetryAt` (`string (date-time)`): 下次重试时间(UTC，指数退避)；不再重试时为 null
- `salesOrderId` (`string`): 关联销售订单主键(雪花 ID 字符串)
- `salesOrderNo` (`string`): 关联销售订单号；未建单时为 null
- `createTime` (`string (date-time)`): envelope 受理时间
- `updateTime` (`string (date-time)`): envelope 最后更新时间（状态推进时刷新）

#### `SalesOrderImportNewRetailer`
Initial notification settings of a retailer created by this import; ignored when no retailer is created. A setting left out takes the merchant's defaults for new retailers
- `shipmentConfirmationTiming` (`string`): 格式: `EACH_SHIPMENT|ORDER_COMPLETE|NONE`；When shipment confirmations are sent back to the system that pushed the order: EACH_SHIPMENT every shipment / ORDER_COMPLETE once the order is fully shipped / NONE never, even when the merchant's shipment confirmation setting is on. Left out (and not set in the merchant's defaults for new retailers), the retailer follows the merchant's shipment confirmation setting
- `shipmentConfirmationResendOnRevision` (`boolean`): Whether a shipment confirmation is pushed again when the shipment content is corrected after it was sent
- `advanceShipNoticeTiming` (`string`): 格式: `BY_LOAD|BY_PO|BY_DN|BY_PO_ACROSS_LOADS`；How advance ship notices are grouped for the retailer: BY_LOAD one per load / BY_PO one per load and purchase order / BY_DN one per outbound order / BY_PO_ACROSS_LOADS one per purchase order across loads
- `advanceShipNoticeWaitHours` (`int32`): 范围: [1, 72]；Hours to wait for a load's documents before an advance ship notice needs attention (1-72)

#### `SalesOrderImportOptions`
Import options (optional)
- `autoCreateProducts` (`boolean`): When a line's item cannot be matched to an OMS product, create the product and map it to this sales channel before the order is created: an enabled OMS product with the same SKU is only mapped; otherwise the product is created from the synced channel listing, then from a warehouse item with that code, then from the line itself (name from productName plus variantName, the SKU when both are empty). When the OMS product with that SKU is a draft, disabled or archived, nothing is created or mapped and the line is imported without a product. A line whose barcode equals the UPC or GTIN of another OMS product is not created. Requires the calling app to hold the catalog.masterdata.import.v1 permission. When omitted, the merchant's "auto-create products on order import" switch decides (off by default: unmatched lines wait for a product mapping)
- `autoCreateRetailer` (`boolean`): When extension.retailer matches no OMS retailer code, create the retailer (code and name both set to extension.retailer) before the order is created, and bind the order to it. Before creating, a retailer whose name equals extension.retailer exactly is used instead; when several retailers have that name, none is created. A value longer than 64 characters cannot be created. When extension.retailer is empty, the channel's default retailer applies as before. When omitted, the merchant's "auto-create retailers on order import" switch decides (off by default: an unmatched value falls back to the channel's default retailer, or is kept as-is); false never creates, even when the switch is on
- `newRetailer` (`SalesOrderImportNewRetailer`)

#### `SalesOrderPluginImportRequest`
Request for importing a sales order from a plugin. This is a stable public contract and deliberately does not reuse `SalesOrderCreateRequest`: its field definitions are maintained separately so that changes to the internal request cannot break the plugin protocol. **Time field type constraint**: `placedAt / paidAt / cancelledAt` use `OffsetDateTime`, which forces clients to send an explicit time zone offset. The application layer converts them to UTC `LocalDateTime` before persisting, and digest normalization likewise converts to UTC before formatting. **Source fields are derived by OMS — do not send them**: `tenantId / merchantId / sourceAppId / sourceAppInstallationId / sourceChannel / sourceChannelCode` are derived from the PluginPrincipal and the installation configuration. **Computed authoritatively by the backend — do not send them**: `subtotalAmount / totalAmount` (see spec section 5.6). The `current*` fields are the exception: they are upstream present-value facts (after refunds and order edits), stored verbatim and never derived by the backend — do send them when the channel exposes them.
- `externalOrderId*` (`string`): 长度: [0, 128]；Unique external order ID
- `externalOrderNo*` (`string`): 长度: [0, 128]；External order number shown to users
- `sourceEventId` (`string`): 长度: [0, 128]；Webhook / event id on the plugin side (optional)
- `referenceNo` (`string`): 长度: [0, 128]；External reference number, for example a customer reference or an EDI reference
- `purchaseOrderNo` (`string`): 长度: [0, 128]；Customer purchase order number (PO number)
- `customerCode` (`string`): 长度: [0, 64]；Customer code
- `customerExternalId` (`string`): 长度: [0, 256]；Unique upstream customer ID (for example a Shopify Customer GID). OMS looks up customer_external_mapping by (pluginCode, installationCode, customerExternalId) to resolve the OMS customer.id. The final name is externalCustomerId (aligned with the customer import contract); both names are read during the transition, and plugins should send the new one
- `orderType` (`string`): 长度: [0, 32]；Order type, for example STANDARD / RETAIL / WHOLESALE
- `priority` (`string`): 长度: [0, 16]；Order priority, for example NORMAL / HIGH / URGENT
- `businessType` (`string`): 长度: [0, 16]；Business type, for example B2B / B2C / D2C
- `placedAt*` (`string (date-time)`): Time the order was placed (with time zone offset)
- `paidAt` (`string (date-time)`): Payment time (with time zone offset, optional)
- `cancelledAt` (`string (date-time)`): Cancellation time (with time zone offset, optional)
- `closedAt` (`string (date-time)`): Close time (with time zone offset, optional)
- `sourceUpdatedAt` (`string (date-time)`): Time the order was last updated on the platform (with time zone offset, optional), used to detect STALE out-of-order events. When a plugin pulls orders incrementally by updateTime the same order may be pushed several times within a short window, and OMS uses this field to decide whether to overwrite the current state. Plugins that do not have this field may omit it, in which case OMS treats the order as updatable
- `financialStatus` (`string`): 长度: [0, 64]；Snapshot of the payment status on the channel
- `currency*` (`string`): 格式: `^[A-Z]{3}$`；Currency, 3-letter uppercase code. This is the merchant's settlement currency (the store's own currency). Every amount on this request is expressed in it EXCEPT buyerTotalAmount, which uses buyerCurrency
- `buyerCurrency` (`string`): 格式: `^[A-Z]{3}$`；Currency the buyer actually paid in, 3-letter uppercase code (optional). Only send it when the channel exposes a presentment currency that differs from the settlement currency; OMS records it alongside buyerTotalAmount for reference and never converts between the two
- `buyerTotalAmount` (`number`): 范围: >= 0；Order total in buyerCurrency (optional, required whenever buyerCurrency is present). It is the same money as the settlement-currency total, expressed in the buyer's currency
- `shippingAmount` (`number`): 范围: >= 0；Shipping amount (>= 0, defaults to 0 when omitted)
- `discountAmount` (`number`): 范围: >= 0；Order-level total discount: product, order-level and shipping discounts together (the channel's own definition, such as Shopify totalDiscounts). When present OMS treats it as authoritative for the total calculation; when absent it falls back to the sum of the line-level discounts plus orderDiscountAmount and shippingDiscountAmount
- `orderDiscountAmount` (`number`): 范围: >= 0；Order-level discount that applies to the whole order rather than specific products, kept on the order and not allocated to lines. Part of discountAmount. Send it only when the channel tells order-level and product-level discounts apart (0 means told apart and none); absent means not told apart. When present, items[].discountAmount must hold product-level discounts only
- `shippingDiscountAmount` (`number`): 范围: >= 0；Discount on shipping. Part of discountAmount; shippingAmount stays the pre-discount shipping. Send it only when the channel tells shipping discounts apart (0 means told apart and none)
- `discountLines` (`SalesOrderPluginImportRequest.DiscountLine[]`): Discount names (scope / title / code / amount), settlement currency. Pure upstream fact for display; does not take part in any amount calculation
- `taxAmount` (`number`): 范围: >= 0；Order-level total tax (the channel's own definition, including the part allocated to lines, such as Shopify totalTax). When present OMS treats it as authoritative for the total calculation; when absent it falls back to the sum of the line-level tax amounts
- `currentTotalAmount` (`number`): 范围: >= 0；Channel present-value order total (after refunds and order edits, such as Shopify currentTotalPrice), expressed in the settlement currency. A pure upstream fact: OMS stores it verbatim and never derives it; it is a different point-in-time view than the authoritative totalAmount
- `currentSubtotalAmount` (`number`): 范围: >= 0；Channel present-value subtotal (after refunds and order edits), settlement currency. Pure upstream fact
- `currentTaxAmount` (`number`): 范围: >= 0；Channel present-value total tax (after refunds and order edits), settlement currency. Pure upstream fact
- `currentDiscountAmount` (`number`): 范围: >= 0；Channel present-value total discount (after refunds and order edits), settlement currency. Pure upstream fact
- `dutyAmount` (`number`): 范围: >= 0；Order-level customs duty total reported by the channel, in the settlement currency. Participates in the OMS order total (total = subtotal - discount + tax + shipping + duty); when absent, OMS falls back to the sum of line-level duty amounts. Do not also fold duties into taxAmount or line prices, or they will be double-counted
- `taxesIncluded` (`boolean`): Order-level taxes-included flag: whether line prices and order amounts already include tax. A fact fixed at checkout time. When true, OMS keeps taxAmount for display only and does not add it to line totals or the order total; when false or absent, taxes are added. Distinct from the store-level setting kept on the sales channel profile
- `taxLines` (`SalesOrderPluginImportRequest.TaxLine[]`): Order-level tax lines (tax name / rate / amount), settlement currency. Pure upstream fact
- `note` (`string`): 长度: [0, 1000]；Order note
- `tags` (`string[]`): Tag list
- `buyer` (`SalesOrderPluginImportRequest.Buyer`): Buyer information (optional)
- `shippingAddress` (`SalesOrderPluginImportRequest.ShippingAddress`): Shipping address (may be empty for digital goods or pickup orders)
- `addresses` (`SalesOrderPluginImportRequest.Address[]`): Multi-address snapshot, supporting BILL_TO / SOLD_TO / STORE / REQUESTED_SHIP_FROM and others
- `shipping` (`SalesOrderPluginImportRequest.Shipping`): Snapshot of the shipping requirements and carrier
- `extension` (`SalesOrderPluginImportRequest.Extension`): Order header extension information
- `options` (`SalesOrderImportOptions`): Import options (optional)
- `instructions` (`SalesOrderPluginImportRequest.Instruction[]`): List of order instructions and notes
- `paymentTransactions` (`SalesOrderPluginImportRequest.PaymentTransaction[]`): Snapshot of the channel payment transactions (optional); only successful payment or refund transactions belong in this list
- `refunds` (`SalesOrderPluginImportRequest.Refund[]`): Snapshot of the channel refund documents (optional). A refund document is NOT proof that money moved: refund-without-money (goods returned, nothing charged back) and order-edit-driven refunds both carry a zero total. Money movement stays in paymentTransactions; the two are linked by externalId
- `sourceFulfillments` (`SalesOrderPluginImportRequest.SourceFulfillment[]`): Snapshot of the fulfillment facts on the external platform (optional); a successful fulfillment creates a platform-imported fulfillment order, and a cancelled fulfillment cancels the corresponding platform-imported fulfillment order
- `items` (`SalesOrderPluginImportRequest.Item[]`): Order lines (at least one line when creating an order; may be empty when syncing a cancellation)
- `extraAttributes` (`map<string, object>`): Snapshot of supplementary channel fields (optional)
- `sourceFacts` (`map<string, object>`): Order-level platform namespace facts (source. .order.<field> key-value pairs)
- `pluginHints` (`map<string, object>`): Order-level plugin hints (non-authoritative decision suggestions)

#### `SalesOrderPluginImportRequest.Address`
Multi-address snapshot, supporting BILL_TO / SOLD_TO / STORE / REQUESTED_SHIP_FROM and others
- `addressType*` (`string`): 长度: [0, 32]；Address type: SHIP_TO / BILL_TO / SOLD_TO / STORE / REQUESTED_SHIP_FROM
- `contactName` (`string`): 长度: [0, 128]；Contact name
- `phone` (`string`): 长度: [0, 64]；Contact phone
- `email` (`string`): 长度: [0, 128]；Email
- `company` (`string`): 长度: [0, 128]；Company
- `country` (`string`): 长度: [0, 64]；Country
- `countryCode` (`string`): 长度: [0, 16]；Country code (ISO 3166-1 alpha-2 expected, such as US; alpha-3 values or full names are normalized against the geo dictionary on write, and the code is left empty when normalization fails)
- `province` (`string`): 长度: [0, 64]；Province / state
- `provinceCode` (`string`): 长度: [0, 32]；Province / state code (ISO 3166-2 expected, such as US-CA, or a bare abbreviation such as CA; a bare abbreviation is normalized on write by prefixing the country code; when omitted, it is looked up by province, where CA, US-CA and California all match, and left empty when nothing matches)
- `city` (`string`): 长度: [0, 64]；City
- `district` (`string`): 长度: [0, 64]；District
- `street1` (`string`): 长度: [0, 256]；Address line 1
- `street2` (`string`): 长度: [0, 256]；Address line 2
- `postalCode` (`string`): 长度: [0, 32]；Postal code
- `storeNo` (`string`): 长度: [0, 64]；Store number
- `storeName` (`string`): 长度: [0, 128]；Store name
- `externalId` (`string`): 长度: [0, 128]；External address ID
- `externalCode` (`string`): 长度: [0, 128]；External address code
- `rawPayload` (`map<string, object>`): Raw address extension snapshot

#### `SalesOrderPluginImportRequest.Buyer`
Buyer information (optional)
- `name` (`string`): 长度: [0, 128]；Buyer name
- `email` (`string`): 长度: [0, 256]；Buyer email
- `phone` (`string`): 长度: [0, 64]；Buyer phone
- `matchByEmail` (`boolean`): Whether email-assisted matching is allowed; null / true keeps the existing matching semantics, false stores the email as profile data only
- `matchByPhone` (`boolean`): Whether phone-assisted matching is allowed; null / true keeps the existing matching semantics, false stores the phone as profile data only

#### `SalesOrderPluginImportRequest.DiscountLine`
Discount names (scope / title / code / amount), settlement currency. Pure upstream fact for display; does not take part in any amount calculation
- `scope*` (`string`): 格式: `^(PRODUCT|ORDER|SHIPPING)$`；What the discount applies to: PRODUCT / ORDER / SHIPPING
- `title` (`string`): 长度: [0, 256]；Discount name shown by the channel
- `code` (`string`): 长度: [0, 256]；Discount code entered by the buyer
- `amount*` (`number`): 范围: >= 0；Amount this discount took off, in the settlement currency

#### `SalesOrderPluginImportRequest.DutyLine`
Line-level duty details, including HS code and country of origin
- `externalDutyId` (`string`): 长度: [0, 128]；Channel duty identifier
- `harmonizedSystemCode` (`string`): 长度: [0, 32]；Harmonized System code
- `countryCodeOfOrigin` (`string`): 长度: [0, 8]；ISO 3166-1 country or region code of origin
- `amount*` (`number`): 范围: >= 0；Duty amount in the settlement currency
- `taxLines` (`SalesOrderPluginImportRequest.TaxLine[]`): Taxes charged on this duty

#### `SalesOrderPluginImportRequest.Extension`
Order header extension information
- `uniqueKey` (`string`): 长度: [0, 128]；External unique key or business unique key
- `automaticShipping` (`int32`): Whether shipping is automatic: 1 yes / 0 no
- `accountingCode` (`string`): 长度: [0, 64]；Accounting code
- `sourceChannelName` (`string`): 长度: [0, 128]；Display name of the source channel
- `channelOrderSource` (`string`): 长度: [0, 64]；Order source within the channel, human readable (e.g. Shopify sourceName: web / pos / shopify_draft_order; when the channel only gives an internal app id the plugin substitutes the app name)
- `titleId` (`string`): 长度: [0, 64]；Owner or title ID
- `titleName` (`string`): 长度: [0, 128]；Owner or title name
- `retailer` (`string`): 长度: [0, 128]；Retailer name or code
- `originalRetailer` (`string`): 长度: [0, 128]；Raw retailer field on the external platform
- `routedDate` (`string (date-time)`): Time routing completed (with time zone offset)
- `shipToStoreNo` (`string`): 长度: [0, 64]；Ship-to store number
- `shipToBatchCode` (`string`): 长度: [0, 64]；Ship-to batch code
- `shipToHome` (`int32`): Whether the shipment goes to a residential address: 1 yes / 0 no
- `storeNo` (`string`): 长度: [0, 64]；Store number
- `billToStoreNo` (`string`): 长度: [0, 64]；Bill-to store number
- `billToBatchCode` (`string`): 长度: [0, 64]；Bill-to batch code
- `billToHome` (`int32`): Whether the billing address is residential: 1 yes / 0 no
- `actionCode` (`string`): 长度: [0, 32]；EDI action code
- `supplierId` (`string`): 长度: [0, 64]；Supplier ID or supplier code
- `promoCode` (`string`): 长度: [0, 64]；Promotion code
- `dcCode` (`string`): 长度: [0, 64]；Distribution center code
- `typeCode` (`string`): 长度: [0, 64]；External order type code
- `deptCode` (`string`): 长度: [0, 64]；Department code
- `department` (`string`): 长度: [0, 128]；Department name or display value of the department code
- `giftMessage` (`string`): 长度: [0, 512]；Gift message
- `retailerAuthorizationNumber` (`string`): 长度: [0, 128]；Retailer authorization number
- `incoTerm` (`string`): 长度: [0, 32]；Incoterm
- `connectionType` (`string`): 长度: [0, 64]；Connection type
- `isInternational` (`int32`): Whether this is an international order: 1 yes / 0 no
- `ediOrderType` (`string`): 长度: [0, 64]；EDI order type
- `subOrderType` (`string`): 长度: [0, 64]；Sub order type
- `wmsSubOrderType` (`string`): 长度: [0, 64]；Snapshot of the WMS sub order type
- `requestedShipAt` (`string (date-time)`): Requested ship time (with time zone offset)
- `requestPickUpDate` (`string (date)`): Requested pick-up date
- `requestPickUpBeginTime` (`string (date-time)`): Start of the requested pick-up window (with time zone offset)
- `requestPickUpEndTime` (`string (date-time)`): End of the requested pick-up window (with time zone offset)
- `loadDate` (`string (date-time)`): Planned loading time on the order side (with time zone offset)
- `shipDate` (`string (date-time)`): Ship time on the order side, or the actual ship time supplied by the platform (with time zone offset)
- `shipNotBefore` (`string`): 格式: `^\d{4}-\d{2}-\d{2}(T\d{2}:\d{2}(:\d{2}(\.\d{1,9})?)?(Z|[+-]\d{2}:\d{2}))?$`；Do not ship before this date (EDI 850 DTM 037). Either a date-only value (`yyyy-MM-dd`), read as the start of that day in the retailer's time zone, or a full ISO-8601 time with offset
- `shipNoLater` (`string`): 格式: `^\d{4}-\d{2}-\d{2}(T\d{2}:\d{2}(:\d{2}(\.\d{1,9})?)?(Z|[+-]\d{2}:\d{2}))?$`；Do not ship later than this date (EDI 850 DTM 038). Either a date-only value (`yyyy-MM-dd`), read as the end of that day (23:59:59) in the retailer's time zone, or a full ISO-8601 time with offset
- `cancelAfter` (`string`): 格式: `^\d{4}-\d{2}-\d{2}(T\d{2}:\d{2}(:\d{2}(\.\d{1,9})?)?(Z|[+-]\d{2}:\d{2}))?$`；Cancel-after date (EDI 850 DTM 001): the retailer treats the order as dead once this passes. Either a date-only value (`yyyy-MM-dd`), read as the end of that day (23:59:59) in the retailer's time zone, or a full ISO-8601 time with offset
- `mabd` (`string (date-time)`): Must-arrive-by date requested by the customer (with time zone offset)
- `appointmentTime` (`string (date-time)`): Appointment time (with time zone offset)
- `scheduleDate` (`string (date-time)`): Schedule date or planned time (with time zone offset)
- `suggestedStartPickingDate` (`string (date-time)`): Suggested time to start picking (with time zone offset)
- `requirePrintPackingList` (`int32`): Whether a packing list must be printed: 1 yes / 0 no
- `containBattery` (`int32`): Whether the order contains batteries: 1 yes / 0 no
- `customerPalletQty` (`int32`): Pallet quantity requested by the customer
- `totalCbft` (`number`): Total order volume, in CBFT
- `totalWeight` (`number`): Total order weight
- `totalPallets` (`int32`): Total pallet count on the order side
- `orderCartonQty` (`int32`): Order carton quantity
- `labelCode` (`string`): 长度: [0, 128]；Label or shipping label code
- `shippingLabelChannel` (`string`): 长度: [0, 128]；Label printing channel or label source channel
- `customerSoNo` (`string`): 长度: [0, 128]；Customer sales order number
- `soldToReference` (`string`): 长度: [0, 128]；Sold-to reference number
- `referenceDate01` (`string`): 长度: [0, 64]；External reference date field
- `tmsId` (`string`): 长度: [0, 128]；TMS system ID
- `goodType` (`string`): 长度: [0, 64]；Goods type
- `isRush` (`int32`): Whether the order is rushed: 1 yes / 0 no
- `isOmsCalculated` (`int32`): Whether the order was produced by an OMS calculation: 1 yes / 0 no
- `risk` (`string`): Risk information snapshot, as JSON or text
- `fraudRecommendation` (`string`): 格式: `ACCEPT|CANCEL|INVESTIGATE|NONE`；Channel fraud check conclusion: ACCEPT / CANCEL / INVESTIGATE / NONE
- `fraudAssessments` (`map<string, object>[]`): Channel fraud assessment details (array); each element has riskLevel + provider + facts (description + sentiment)
- `fraudRiskDataAvailable` (`boolean`): Whether channel fraud risk data was read successfully; when false the order is still updated but the existing OMS fraud conclusion is kept
- `dynamicFields` (`string`): Dynamic fields as a JSON string
- `extraAttributes` (`map<string, object>`): Order header extension attributes passed through by the plugin
- `preferredLocationId` (`string`): 格式: `^[0-9]{1,20}$`；Preferred shipping location id (snowflake ID as a string): the sales order names the warehouse to ship from. The dispatch engine handles it as an implicitly designated location step with the highest priority and exempts it from the cut-off rule; an id that does not belong to the current merchant is ignored and raises a warning

#### `SalesOrderPluginImportRequest.Instruction`
List of order instructions and notes
- `instructionType*` (`string`): 长度: [0, 64]；Instruction type: GENERAL_NOTE / LABEL_NOTE / SHIPPING_INSTRUCTION / DELIVERY_INSTRUCTION / PICK_NOTE / PACK_NOTE / LOAD_NOTE / BOL_NOTE / GIFT_MESSAGE
- `content*` (`string`): 长度: [0, 2000]；Instruction content
- `sourceField` (`string`): 长度: [0, 64]；Source field

#### `SalesOrderPluginImportRequest.Item`
Order line
- `externalItemId` (`string`): 长度: [0, 128]；External order line ID (the stable identifier of the order line on the channel). Must be unique within the order; a repeated value rejects the whole order with DUPLICATE_LINE_EXTERNAL_ITEM_ID. The final name is externalOrderLineId (externalItemId clashes semantically with the WMS contract, where it means the external product key); both names are read during the transition, and plugins should send the new one
- `referenceNo` (`string`): 长度: [0, 128]；Line reference number
- `externalProductId` (`string`): 长度: [0, 256]；External SPU ID (optional; Shopify uses the numeric product id)
- `externalVariantId` (`string`): 长度: [0, 128]；External variant / SKU ID (optional; the exact key used for resolution; Shopify uses the numeric variant id)
- `shipToAddressExternalId` (`string`): 长度: [0, 128]；Line-level shipping address binding, pointing at the externalId of a SHIP_TO entry in addresses[]. Empty = not bound (single-address order), in which case the line belongs to the first shipping address. Required for multi-address channels such as BigCommerce consignments
- `sku` (`string`): 长度: [0, 128]；Merchant SKU (the seller's item number). Every line must carry at least one of sku, buyerItemId or barcode, otherwise the order is rejected with LINE_IDENTITY_MISSING. Channel plugins normally always send it (for the fallback rules see spec section 5.7, guaranteed by the plugin-side mapper); when it is empty OMS fills it from the matched master variant, then falls back to buyerItemId and finally to barcode. When the order belongs to a retailer with SKU mappings, OMS first looks up that retailer's mapping by sku, then by buyerItemId; a matched line is stored with our master SKU and the retailer's code is kept in originalSku
- `originalSku` (`string`): 长度: [0, 128]；Raw SKU on the external platform. When left empty and the line matched a retailer SKU mapping, OMS stores the retailer's item code here
- `buyerItemId` (`string`): 长度: [0, 128]；Buyer item number assigned by the buyer. Not stored on the order line; it serves as a line identity check, as a SKU fallback when the line carries no SKU, and as the second key for the retailer SKU mapping lookup when sku does not match
- `barcode` (`string`): 长度: [0, 64]；Barcode carried on the line (GTIN / UPC / EAN). Last SKU fallback when neither the matched master variant nor buyerItemId yields one
- `productName` (`string`): 长度: [0, 256]；Product name
- `variantName` (`string`): 长度: [0, 128]；Variant name
- `imageUrl` (`string`): 长度: [0, 512]；Product image URL
- `qty*` (`int32`): 范围: >= 1；Quantity, >= 1. The final name is quantity (aligned with sourceFulfillments.lines and the shipment event lines); both names are read during the transition, and plugins should send the new one
- `refundedQuantity` (`int32`): 范围: >= 0；Quantity refunded on this line so far, cumulative across all refunds (optional, defaults to 0). qty MUST stay the full ordered quantity: channels that only expose a post-deduction quantity (such as Shopify currentQuantity) must send the original quantity here as qty and put the refunded units in this field
- `cancelledQuantity` (`int32`): 范围: >= 0；Quantity cancelled on this line so far, cumulative (optional, defaults to 0). Covers units removed by order edits rather than refunds. Effective demand for fulfillment is qty - cancelledQuantity - refundedQuantity, so this trio must add up to what the channel treats as the live quantity
- `sourceFulfilledQuantity` (`int32`): 范围: >= 0；Quantity already fulfilled on the external platform
- `orderedUomCode` (`string`): 长度: [0, 32]；Normalized ordered UOM
- `originalUomCode` (`string`): 长度: [0, 32]；Raw UOM on the external platform
- `unitPrice*` (`number`): 范围: >= 0；Unit price, >= 0
- `unitPriceCurrency` (`string`): 格式: `^[A-Z]{3}$`；Unit price currency
- `discountAmount` (`number`): 范围: >= 0；Line discount (optional, defaults to 0). When the order carries orderDiscountAmount, this holds only the discounts that target this product; order-level discounts must not be allocated into it
- `taxAmount` (`number`): 范围: >= 0；Line tax amount (optional, defaults to 0)
- `shippingAmount` (`number`): 范围: >= 0；Shipping amount allocated to the line (optional, defaults to 0)
- `taxLines` (`SalesOrderPluginImportRequest.TaxLine[]`): Line-level tax lines (tax name / rate / amount), settlement currency. Pure upstream fact; taxAmount above stays the authoritative line total tax
- `dutyAmount` (`number`): 范围: >= 0；Line-level customs duty total in the settlement currency. Added to the order total, not the line total
- `dutyLines` (`SalesOrderPluginImportRequest.DutyLine[]`): Line-level duty details, including HS code and country of origin
- `extraAttributes` (`map<string, object>`): Line-level extension attributes
- `sourceFacts` (`map<string, object>`): Line-level platform namespace facts (source. .line.<field> key-value pairs)
- `pluginHints` (`map<string, object>`): Line-level plugin hints (non-authoritative decision suggestions)

#### `SalesOrderPluginImportRequest.PaymentTransaction`
Snapshot of the channel payment transactions (optional); only successful payment or refund transactions belong in this list
- `direction*` (`string`): 格式: `^(PAYMENT|REFUND)$`；Direction of funds: PAYMENT (money in) / REFUND (money out)
- `amount*` (`number`): 范围: >= 0.01；Amount (positive)
- `currency*` (`string`): 格式: `^[A-Z]{3}$`；Currency, 3-letter uppercase code
- `paymentMethod` (`string`): 长度: [0, 32]；Payment method: CASH / BANK_TRANSFER / CARD / THIRD_PARTY / OTHER; optional
- `externalTxnNo*` (`string`): 长度: [0, 128]；External transaction number / reference number
- `occurredAt*` (`string (date-time)`): Time the transaction occurred (with time zone offset)
- `remark` (`string`): 长度: [0, 512]；Remark / reason; optional
- `refundExternalId` (`string`): 长度: [0, 128]；externalId of the refund document this transaction belongs to; only meaningful for direction=REFUND. Lets OMS answer 'which refund was this money for'

#### `SalesOrderPluginImportRequest.Refund`
Snapshot of the channel refund documents (optional). A refund document is NOT proof that money moved: refund-without-money (goods returned, nothing charged back) and order-edit-driven refunds both carry a zero total. Money movement stays in paymentTransactions; the two are linked by externalId
- `externalId*` (`string`): 长度: [0, 128]；Channel refund document ID, used for idempotent dedupe
- `refundedAt*` (`string (date-time)`): Time the refund happened on the channel (with time zone offset)
- `reasonCode` (`string`): 长度: [0, 32]；Reason code: CUSTOMER / DAMAGED / OUT_OF_STOCK / ORDER_EDIT / OTHER; optional, unknown values are dropped
- `note` (`string`): 长度: [0, 1000]；Refund note, channel text
- `currency*` (`string`): 格式: `^[A-Z]{3}$`；Refund currency, 3-letter uppercase code. Must equal the order currency (settlement currency)
- `totalAmount*` (`number`): 范围: >= 0；Total amount actually refunded. MAY BE ZERO — goods can be returned without any money moving back
- `subtotalAmount` (`number`): 范围: >= 0；Goods portion of the refund (sum of the line subtotals)
- `shippingAmount` (`number`): 范围: >= 0；Shipping portion of the refund; kept out of the lines on purpose so it always has a home
- `taxAmount` (`number`): 范围: >= 0；Tax portion of the refund
- `adjustmentAmount` (`number`): Manual adjustment, absorbs whatever does not divide across lines; may be negative
- `buyerCurrency` (`string`): 格式: `^[A-Z]{3}$`；Currency the buyer was actually refunded in, when it differs from the settlement currency
- `buyerTotalAmount` (`number`): 范围: >= 0；Refund total in buyerCurrency; same money as totalAmount, expressed in the buyer's currency
- `lines` (`SalesOrderPluginImportRequest.RefundLine[]`): Refund lines: which order line was refunded and how many units. May be empty when the channel only exposes a total

#### `SalesOrderPluginImportRequest.RefundLine`
Refund lines: which order line was refunded and how many units. May be empty when the channel only exposes a total
- `externalOrderLineId*` (`string`): 长度: [0, 128]；Channel order line ID, matched against items[].externalOrderLineId
- `sku` (`string`): 长度: [0, 128]；SKU snapshot at refund time, used for manual reconciliation when the line cannot be matched
- `quantity*` (`int32`): 范围: >= 1；Units refunded on this line
- `subtotalAmount` (`number`): 范围: >= 0；Goods amount refunded for this line
- `taxAmount` (`number`): 范围: >= 0；Tax amount refunded for this line
- `restockType` (`string`): 长度: [0, 16]；Whether the goods went back to stock: NO_RESTOCK / RETURN / CANCEL / LEGACY_RESTOCK; optional. OMS records this as a fact only and drives no inventory or inbound action from it
- `externalRestockLocationId` (`string`): 长度: [0, 128]；Channel ID of the location the goods were restocked to
- `restockLocationName` (`string`): 长度: [0, 256]；Name snapshot of the restock location

#### `SalesOrderPluginImportRequest.Shipping`
Snapshot of the shipping requirements and carrier
- `carrierId` (`string`): 长度: [0, 64]；Carrier ID
- `carrierScac` (`string`): 长度: [0, 32]；Carrier SCAC code
- `carrierName` (`string`): 长度: [0, 128]；Raw carrier value from the channel (such as Shopify-UPS), recognized as an OMS carrier on import (unknown carriers are created automatically)
- `deliveryService` (`string`): 长度: [0, 128]；Raw delivery service value from the channel (such as Shopify shippingLine.code), normalized by OMS on import through the delivery service mapping
- `shipMethod` (`string`): 长度: [0, 128]；Ship method, for example parcel / ltl
- `freightTerm` (`string`): 长度: [0, 64]；Freight term, for example PREPAID / COLLECT / THIRD_PARTY
- `shipmentType` (`string`): 长度: [0, 64]；Shipment type
- `payAccount` (`string`): 长度: [0, 128]；Freight payment account
- `originalCarrier` (`string`): 长度: [0, 128]；Raw carrier on the external platform
- `originalDeliveryService` (`string`): 长度: [0, 128]；Raw delivery service on the external platform
- `originalShipMethod` (`string`): 长度: [0, 128]；Raw ship method on the external platform
- `originalFreightTerm` (`string`): 长度: [0, 64]；Raw freight term on the external platform
- `signatureType` (`string`): 长度: [0, 64]；Signature service type
- `labelCode` (`string`): 长度: [0, 128]；Label or shipping label code
- `shippingAccountNo` (`string`): 长度: [0, 128]；Shipping account or label printing account
- `shippingLabelChannel` (`string`): 长度: [0, 128]；Label printing channel or label source channel
- `extraAttributes` (`map<string, object>`): Extension attributes for the shipping requirements

#### `SalesOrderPluginImportRequest.ShippingAddress`
Shipping address (may be empty for digital goods or pickup orders)
- `name*` (`string`): 长度: [0, 128]；Recipient name
- `phone` (`string`): 长度: [0, 64]；Recipient phone (may be empty for orders from some channels)
- `country*` (`string`): 长度: [0, 64]；Destination country
- `countryCode` (`string`): 长度: [0, 16]；Country code (ISO 3166-1 alpha-2 expected, such as US; alpha-3 values or full names are normalized against the geo dictionary on write, and the code is left empty when normalization fails)
- `province` (`string`): 长度: [0, 64]；Province / state
- `provinceCode` (`string`): 长度: [0, 32]；Province / state code (ISO 3166-2 expected, such as US-CA, or a bare abbreviation such as CA; a bare abbreviation is normalized on write by prefixing the country code; when omitted, it is looked up by province, where CA, US-CA and California all match, and left empty when nothing matches)
- `city` (`string`): 长度: [0, 64]；City
- `district` (`string`): 长度: [0, 64]；District
- `street*` (`string`): 长度: [0, 256]；Street / detailed address
- `street2` (`string`): 长度: [0, 256]；Address line 2
- `postalCode` (`string`): 长度: [0, 32]；Postal code
- `email` (`string`): 长度: [0, 128]；Email
- `company` (`string`): 长度: [0, 128]；Company

#### `SalesOrderPluginImportRequest.SourceFulfillment`
Snapshot of the fulfillment facts on the external platform (optional); a successful fulfillment creates a platform-imported fulfillment order, and a cancelled fulfillment cancels the corresponding platform-imported fulfillment order
- `externalFulfillmentId*` (`string`): 长度: [0, 128]；Unique external fulfillment ID
- `externalFulfillmentNo` (`string`): 长度: [0, 128]；External fulfillment number shown to users
- `status*` (`string`): 格式: `^(SUCCESS|CANCELLED)$`；External fulfillment status: SUCCESS / CANCELLED
- `fulfilledAt` (`string (date-time)`): Time the external fulfillment occurred (with time zone offset)
- `carrier` (`string`): 长度: [0, 128]；Carrier
- `trackingNumber` (`string`): 长度: [0, 128]；Tracking number
- `trackingNumbers` (`string[]`): Every tracking number on this fulfillment when it carries more than one (for example one per carton); trackingNumber is the first of them. Omit when there is only one
- `trackingUrl` (`string`): 长度: [0, 512]；Tracking URL
- `rawPayload` (`map<string, object>`): Raw platform fulfillment snapshot
- `lines` (`SalesOrderPluginImportRequest.SourceFulfillmentLine[]`): External fulfillment lines

#### `SalesOrderPluginImportRequest.SourceFulfillmentLine`
External fulfillment lines
- `externalItemId*` (`string`): 长度: [0, 128]；External order line ID (the stable identifier of the order line on the channel). The final name is externalOrderLineId (externalItemId clashes semantically with the WMS contract, where it means the external product key); both names are read during the transition, and plugins should send the new one
- `quantity*` (`int32`): 范围: >= 1；Fulfilled quantity

#### `SalesOrderPluginImportRequest.TaxLine`
Taxes charged on this duty
- `title` (`string`): 长度: [0, 128]；Tax name shown by the channel
- `rate` (`number`): 范围: >= 0；Tax rate as a decimal fraction (0.0725 = 7.25%); optional when the channel only exposes an amount
- `amount*` (`number`): 范围: >= 0；Tax amount in the settlement currency
