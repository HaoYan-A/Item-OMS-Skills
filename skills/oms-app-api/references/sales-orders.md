# 销售订单（核心单据、选品、附件与看板）

> 涵盖：销售订单 CRUD、预检/确认/取消/恢复、支付与退款台账、选品、附件与面单、销售仪表盘。共 **37** 个端点、**69** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **销售订单选品**（4）
  - `GET /app-api/v1/sales-orders/item-candidates` — 搜索选品候选
  - `POST /app-api/v1/sales-orders/item-candidates/lookup` — 按编码精确查找选品候选
  - `POST /app-api/v1/sales-orders/item-candidates/promise-trial` — 选品按「现在确认」试算替代
  - `POST /app-api/v1/sales-orders/item-candidates/sellable` — 批量查选品可售量
- **SalesDashboard 销售仪表盘**（3）
  - `GET /app-api/v1/sales-dashboard/overview` — 销售概览（核心指标含环比 + 销售趋势 + 订单状态分布 + 渠道分布，按币种分组）
  - `GET /app-api/v1/sales-dashboard/top-customers` — 客户销售排行 TOP N，按币种分组
  - `GET /app-api/v1/sales-dashboard/top-products` — 热销商品 TOP N + 品类 / 品牌销售分布，按币种分组
- **SalesOrder 销售订单**（26）
  - `GET /app-api/v1/sales-orders` — 分页查询销售订单
  - `POST /app-api/v1/sales-orders` — 创建销售订单
  - `GET /app-api/v1/sales-orders/{id}` — 获取销售订单详情（含 items + events）
  - `PUT /app-api/v1/sales-orders/{id}` — 更新销售订单（仅 DRAFT）
  - `DELETE /app-api/v1/sales-orders/{id}` — 删除销售订单（仅 DRAFT）
  - `POST /app-api/v1/sales-orders/{id}/cancel` — 取消销售订单（DRAFT/CONFIRMED → CANCELLED）
  - `POST /app-api/v1/sales-orders/{id}/cancellation/retry` — 重试渠道取消（对未撤成、可再撤的下游出库单重新发起撤单）
  - `POST /app-api/v1/sales-orders/{id}/channel-cancellation/resolve-offline` — 标记渠道订单已在渠道后台处理（「渠道订单未取消」了结，留痕）
  - `POST /app-api/v1/sales-orders/{id}/channel-cancellation/retry` — 重试取消渠道订单（订单已取消、渠道订单没取消时）
  - `POST /app-api/v1/sales-orders/{id}/confirm` — 确认销售订单（DRAFT → CONFIRMED）
  - `POST /app-api/v1/sales-orders/{id}/confirm-preview` — 确认订单前的只读履约地址预检
  - `GET /app-api/v1/sales-orders/{id}/exception-details` — 查询名下未清异常子单明细（按置旗时间倒序，列表徽标悬浮展示）
  - `POST /app-api/v1/sales-orders/{id}/financial-status` — 手动设置支付状态（兜底，仅手动建单）
  - `POST /app-api/v1/sales-orders/{id}/fulfillment-orders/{fulfillmentOrderId}/cancel-remaining` — 取消剩余数量：这批货剩下没发的不再发，订单按已发数量完成（只作废 OMS 这边，不调渠道，不可撤回）
  - `POST /app-api/v1/sales-orders/{id}/local-overrides/release` — 解除本地主张，重新跟随渠道
  - `DELETE /app-api/v1/sales-orders/{id}/operations` — 运维删除已结束的销售单
  - `GET /app-api/v1/sales-orders/{id}/payments` — 查询支付流水台账（按发生时间倒序，含已作废行）
  - `POST /app-api/v1/sales-orders/{id}/payments` — 录入支付流水（收款/退款，仅手动建单）
  - `POST /app-api/v1/sales-orders/{id}/payments/{txnId}/void` — 作废支付流水（红冲，仅手动建单）
  - `POST /app-api/v1/sales-orders/{id}/recover` — 恢复「仅取消 OMS」的订单（按取消前状态回 CONFIRMED 或 PENDING_REVIEW）
  - `GET /app-api/v1/sales-orders/{id}/refunds` — 查询退款单台账（按发生时间倒序，含行明细）。退款单存在不代表钱已退回，零金额退款单是常态，钱是否到账看支付流水
  - `POST /app-api/v1/sales-orders/{id}/update-preview` — 正式改址前的只读履约地址预检
  - `GET /app-api/v1/sales-orders/{salesOrderId}/inbound-envelopes` — 查询本订单的全部导入 envelope 时间线（按 createTime DESC）
  - `GET /app-api/v1/sales-orders/pending-count` — 本商户待处理销售订单数（菜单徽标）
  - `POST /app-api/v1/sales-orders/preview` — 创建销售订单预检（不落库，恒 200，问题清单全收集）
  - `GET /app-api/v1/sales-orders/tab-counts` — 列表页签计数（一次返回全部页签）
- **SalesOrder 销售订单附件**（4）
  - `GET /app-api/v1/sales-orders/{id}/attachments` — 销售订单附件列表
  - `POST /app-api/v1/sales-orders/{id}/attachments` — 上传提单或装箱单
  - `DELETE /app-api/v1/sales-orders/{id}/attachments/{attachmentId}` — 删除销售订单附件
  - `POST /app-api/v1/sales-orders/{id}/attachments/labels` — 上传一套面单

## 接口详情

### 销售订单选品

#### `GET /app-api/v1/sales-orders/item-candidates` — 搜索选品候选
> 按商品名、规格、SKU、条码与当前渠道商品编码匹配，多个词须同时命中；只列启用的商品，最多 50 条
- **Query 参数**: `keyword` (`string`)；`salesChannelId` (`string (int64)`)
- **Response** (`RespData.data`): `SalesItemCandidatePageResult`

#### `POST /app-api/v1/sales-orders/item-candidates/lookup` — 按编码精确查找选品候选
> 扫码与批量粘贴用；一个编码命中多个商品时全部返回
- **Body** (`application/json`, 必填): `SalesItemLookupRequest`
- **Response** (`RespData.data`): `SalesItemLookupResult[]`

#### `POST /app-api/v1/sales-orders/item-candidates/promise-trial` — 选品按「现在确认」试算替代
> 表单上的行加上勾选的行一起算，口径同确认时的首次承诺；新建按选的零售商（停用或不存在返回 RETAILER_REQUIRED；没选按所选渠道的默认零售商，渠道也没选按不属于任何零售商算），改单按单上记的零售商、已保存的行只算加量部分；勾了只用原商品时各行都不用替代；只读、不持锁
- **Body** (`application/json`, 必填): `SalesItemPromiseTrialRequest`
- **Response** (`RespData.data`): `SalesItemPromiseTrialResult`

#### `POST /app-api/v1/sales-orders/item-candidates/sellable` — 批量查选品可售量
> 商户可售规则；组套按成分算套数；无法确定的商品 known=false；传 salesOrderId 时把该单已占的量加回
- **Body** (`application/json`, 必填): `SalesItemSellableRequest`
- **Response** (`RespData.data`): `SalesItemSellableResult[]`

### SalesDashboard 销售仪表盘

#### `GET /app-api/v1/sales-dashboard/overview` — 销售概览（核心指标含环比 + 销售趋势 + 订单状态分布 + 渠道分布，按币种分组）
- **Query 参数**:
  - `rangeType` (`string`)
  - `from` (`string`)
  - `to` (`string`)
  - `tz` (`string`)
- **Response** (`RespData.data`): `SalesDashboardOverviewResult`

#### `GET /app-api/v1/sales-dashboard/top-customers` — 客户销售排行 TOP N，按币种分组
- **Query 参数**:
  - `rangeType` (`string`)
  - `from` (`string`)
  - `to` (`string`)
  - `tz` (`string`)
- **Response** (`RespData.data`): `SalesDashboardTopCustomersResult`

#### `GET /app-api/v1/sales-dashboard/top-products` — 热销商品 TOP N + 品类 / 品牌销售分布，按币种分组
- **Query 参数**:
  - `rangeType` (`string`)
  - `from` (`string`)
  - `to` (`string`)
  - `tz` (`string`)
- **Response** (`RespData.data`): `SalesDashboardTopProductsResult`

### SalesOrder 销售订单

#### `GET /app-api/v1/sales-orders` — 分页查询销售订单
> keyword 模糊匹配订单号 / 渠道单号 / 客户姓名 / 客户电话 / SKU，多个词可重复传或用逗号分隔，任一命中即返回，最多 200 个；archiveScope 归档范围 ACTIVE 未归档（默认）/ ARCHIVED 已归档 / ALL 全部
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string[]`): repeat-key
  - `statusList` (`string[]`): repeat-key
  - `financialStatusList` (`string[]`): repeat-key
  - `salesChannelIds` (`string (int64)[]`): repeat-key
  - `customerIds` (`string (int64)[]`): repeat-key
  - `customerCode` (`string`)
  - `buyerEmail` (`string`)
  - `masterVariantId` (`string (int64)`)
  - `fulfillmentDecisionStatusList` (`string[]`): repeat-key
  - `hasException` (`boolean`)
  - `exceptionTypes` (`string[]`): repeat-key
  - `channelSyncStatusList` (`string[]`): repeat-key
  - `fulfillmentStatusList` (`string[]`): repeat-key
  - `cancelScopeList` (`string[]`): repeat-key
  - `reviewVerdictList` (`string[]`): repeat-key
  - `pendingActionTypes` (`string[]`): repeat-key
  - `placedAtFrom` (`string (date-time)`)
  - `placedAtTo` (`string (date-time)`)
  - `orderBy` (`string`)
  - `orderDir` (`string`)
  - `pendingSubstitute` (`boolean`): When true, return only orders that still have substitute shares not yet sent to a warehouse
  - `pendingSubstituteOriginalVariantId` (`string (int64)`)
  - `pendingSubstituteVariantId` (`string (int64)`)
  - `archiveScope` (`string`): 枚举: `ACTIVE | ARCHIVED | ALL`
  - `invoiceStatusList` (`string[]`): repeat-key；开票进度多选：NONE 未开票 / PARTIAL 部分开票 / FULL 已开完 / OVER 多开了
- **Response** (`RespData.data`): `RespPage<SalesOrderResponse>`

#### `POST /app-api/v1/sales-orders` — 创建销售订单
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Body** (`application/json`, 必填): `SalesOrderCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/sales-orders/{id}` — 获取销售订单详情（含 items + events）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesOrderResponse`

#### `PUT /app-api/v1/sales-orders/{id}` — 更新销售订单（仅 DRAFT）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesOrderUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/sales-orders/{id}` — 删除销售订单（仅 DRAFT）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/sales-orders/{id}/cancel` — 取消销售订单（DRAFT/CONFIRMED → CANCELLED）
> syncChannel=true 时先撤仓库出库单，全部撤成后再取消渠道订单（渠道未声明取消能力会被拒绝）；没全部撤成或渠道没取消成时 OMS 订单照样取消、渠道订单不动，原因见 channelNotCancelledReason。false / 不传时仅取消 OMS，渠道订单仍然有效、本单后续可恢复。cancelShippingOrders 是对名下出库单关联运单的选择，出库单实际取消后才处理
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `SalesOrderCancelRequest`
- **Response** (`RespData.data`): `SalesOrderCancelResponse`

#### `POST /app-api/v1/sales-orders/{id}/cancellation/retry` — 重试渠道取消（对未撤成、可再撤的下游出库单重新发起撤单）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `string`

#### `POST /app-api/v1/sales-orders/{id}/channel-cancellation/resolve-offline` — 标记渠道订单已在渠道后台处理（「渠道订单未取消」了结，留痕）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/sales-orders/{id}/channel-cancellation/retry` — 重试取消渠道订单（订单已取消、渠道订单没取消时）
> 仓库的货全部停住才调渠道取消；仍没停住或渠道没接受取消时渠道订单不动，原因见 channelNotCancelledReason
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesOrderCancelResponse`

#### `POST /app-api/v1/sales-orders/{id}/confirm` — 确认销售订单（DRAFT → CONFIRMED）
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/sales-orders/{id}/confirm-preview` — 确认订单前的只读履约地址预检
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesOrderPreviewResponse`

#### `GET /app-api/v1/sales-orders/{id}/exception-details` — 查询名下未清异常子单明细（按置旗时间倒序，列表徽标悬浮展示）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesOrderExceptionDetailResponse[]`

#### `POST /app-api/v1/sales-orders/{id}/financial-status` — 手动设置支付状态（兜底，仅手动建单）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesOrderFinancialStatusRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/sales-orders/{id}/fulfillment-orders/{fulfillmentOrderId}/cancel-remaining` — 取消剩余数量：这批货剩下没发的不再发，订单按已发数量完成（只作废 OMS 这边，不调渠道，不可撤回）
- **Path 参数**: `id*` (`string (int64)`)；`fulfillmentOrderId*` (`string (int64)`)
- **Body** (`application/json`, 可选): `SalesOrderCancelRemainingRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/sales-orders/{id}/local-overrides/release` — 解除本地主张，重新跟随渠道
> 清空订单级与行级的本地主张标记及渠道冲突标记；此后渠道推送恢复正常覆盖，下一次同步就会把渠道当前值写进来
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/sales-orders/{id}/operations` — 运维删除已结束的销售单
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**:
  - `version*` (`int32`)
  - `expectedMode*` (`string`): 枚举: `DELETE | ARCHIVE`（逻辑删除或归档，须与详情返回的 removalMode 一致）
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/sales-orders/{id}/payments` — 查询支付流水台账（按发生时间倒序，含已作废行）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `PaymentTransactionResponse[]`

#### `POST /app-api/v1/sales-orders/{id}/payments` — 录入支付流水（收款/退款，仅手动建单）
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `PaymentTransactionCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `POST /app-api/v1/sales-orders/{id}/payments/{txnId}/void` — 作废支付流水（红冲，仅手动建单）
- **Path 参数**: `id*` (`string (int64)`)；`txnId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/sales-orders/{id}/recover` — 恢复「仅取消 OMS」的订单（按取消前状态回 CONFIRMED 或 PENDING_REVIEW）
> 仅 cancelScope=OMS_ONLY 且名下履约单已全部取消、无任何发货的订单可恢复；回 CONFIRMED 时重新走履约决策并按缺口补建履约单，回 PENDING_REVIEW 时重走人工审核
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/sales-orders/{id}/refunds` — 查询退款单台账（按发生时间倒序，含行明细）。退款单存在不代表钱已退回，零金额退款单是常态，钱是否到账看支付流水
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesOrderRefundResponse[]`

#### `POST /app-api/v1/sales-orders/{id}/update-preview` — 正式改址前的只读履约地址预检
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesOrderUpdateRequest`
- **Response** (`RespData.data`): `SalesOrderPreviewResponse`

#### `GET /app-api/v1/sales-orders/{salesOrderId}/inbound-envelopes` — 查询本订单的全部导入 envelope 时间线（按 createTime DESC）
- **Path 参数**: `salesOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesOrderEnvelopeResponse[]`

#### `GET /app-api/v1/sales-orders/pending-count` — 本商户待处理销售订单数（菜单徽标）
- **Response** (`RespData.data`): `int32`

#### `POST /app-api/v1/sales-orders/preview` — 创建销售订单预检（不落库，恒 200，问题清单全收集）
> 字段级约束与 create 同款业务校验全量收集成 issues；BLOCKED 时 create 必然失败，READY/WARNING 不保证 create 成功（并发、外部单号撞键与库存类问题不在预检范围）
- **Body** (`application/json`, 必填): `SalesOrderCreateRequest`
- **Response** (`RespData.data`): `SalesOrderPreviewResponse`

#### `GET /app-api/v1/sales-orders/tab-counts` — 列表页签计数（一次返回全部页签）
- **Response** (`RespData.data`): `SalesOrderTabCountsResponse`

### SalesOrder 销售订单附件

#### `GET /app-api/v1/sales-orders/{id}/attachments` — 销售订单附件列表
> 附带能否增删与已生成的出库单单号
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesOrderAttachmentListResponse`

#### `POST /app-api/v1/sales-orders/{id}/attachments` — 上传提单或装箱单
> 文件先经 /app-api/v1/files/upload?isNonExpire=true 上传；已生成出库单时拒绝，改到出库单上传
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesOrderDocumentRequest`
- **Response** (`RespData.data`): `SalesOrderAttachmentResponse`

#### `DELETE /app-api/v1/sales-orders/{id}/attachments/{attachmentId}` — 删除销售订单附件
- **Path 参数**: `id*` (`string (int64)`)；`attachmentId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/sales-orders/{id}/attachments/labels` — 上传一套面单
> 面单文件先经 /app-api/v1/files/upload?isNonExpire=true 逐张上传；一张销售订单只有一套面单，多收货地址的订单不收
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesOrderLabelsRequest`
- **Response** (`RespData.data`): `SalesOrderAttachmentResponse[]`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `FulfillmentDecisionLineView`
履约决策聚合视图中内嵌的履约单行项。 供 sales 上下文把履约决策视图嵌入销售订单详情展示（行项明细）。只携带展示所需的 商品字段子集，执行进度（拣货/打包/发货数量）归出库单，不在此视图。 雪花 ID 用 `Long`，由框架全局 Jackson Long→String 序列化转给前端。
- `id` (`string (int64)`): 履约单行 ID
- `salesOrderLineId` (`string (int64)`): 来源销售订单行 ID
- `masterVariantId` (`string (int64)`): 主变体 ID
- `warehouseSku` (`string`): 仓库侧 SKU 编码（该仓对该主变体的翻译）
- `sku` (`string`): OMS SKU 编码
- `productName` (`string`): 商品名称
- `variantName` (`string`): 规格名称
- `quantity` (`int32`): 该行数量（销售单位口径）
- `uomCode` (`string`): 销售单位编码；quantity / requiredQty / committedQty / fulfilledQty 均为此口径
- `baseQty` (`number`): 该行下单量换算成基准 UOM 的总量；换算失败（缺 UOM 映射）时为 null
- `baseUomCode` (`string`): 库存基准单位编码，与 baseQty 配对；销售单位无法换算时为空
- `requiredQty` (`int32`): 总共要履约的数量（防超发上限，剩余可发 = requiredQty − fulfilledQty）
- `committedQty` (`int32`): 已安排出去的数量（出库单占用 + 手动履约累加）
- `fulfilledQty` (`int32`): 实际已发货数量
- `lineStatus` (`string`): 行级状态：ACTIVE 有效 / CANCELLED 已取消（保留供审计、不参与履约）
- `referenceNo` (`string`): 行项参考号
- `lotNo` (`string`): 批次号
- `remark` (`string`): 行备注

#### `FulfillmentDecisionOutboundView`
履约决策聚合视图中内嵌的出库单摘要。 履约单（决策聚合）拆单后派出的实际执行单是 OutboundOrder。销售订单详情的「履约决策」 视图据此展示每张 OB 的关键状态，让运营从订单视角直接看到派到哪些仓、走到哪一步。 时间戳字段供销售订单详情时间线读时聚合 OB 生命周期事件使用，OB 无独立取消时间戳列， 取消时刻以 `updateTime` 近似。 雪花 ID 用 `Long`，由框架全局 Jackson Long→String 序列化转给前端。
- `id` (`string (int64)`): 出库单 ID
- `orderNo` (`string`): 出库单号
- `locationId` (`string (int64)`): 发货仓 location id
- `status` (`string`): 出库单状态：PENDING 待下发 / DISPATCHED 已受理 / PARTIALLY_SHIPPED 部分发货 / SHIPPED 已发货 / COMPLETED 已完成 / ON_HOLD 挂起 / CANCEL_REQUESTED 取消请求已受理 / CANCELLED 已取消 / CLOSED_SHORT 短装关闭 / MERGED 已合并
- `carrierName` (`string`): 承运商名称
- `trackingNumber` (`string`): 运单号
- `createTime` (`string (date-time)`): 出库单建单时刻
- `updateTime` (`string (date-time)`): 最后更新时刻（取消等无独立时间戳的动作以此近似）
- `actualShipAt` (`string (date-time)`): 实际发货时刻（插件回写，未发货为 null）
- `deliveredAt` (`string (date-time)`): 签收时刻（插件回写，未签收为 null）
- `cancelReason` (`string`): 取消原因（status=CANCELLED 时留痕）
- `exceptionType` (`string`): 异常类型：REJECTED / FAILED / WMS_EXCEPTION；无未清异常为 null
- `exceptionReason` (`string`): 异常原因明文（有未清异常时留痕），供异常标记 tooltip 展示
- `pluginInstallationId` (`string (int64)`): 执行该出库的插件安装实例 ID；手工建单为 null
- `creator` (`string`): 建单人用户 id
- `externalCode` (`string`): 外部系统（WMS）的出库单号，如 DN-3663828；插件接单后回写，未下发 / 未受理为 null。 供销售订单详情按下游单号反查时不必跳到出库单详情
- `awaitingLabel` (`boolean`)
- `labelMethod` (`string`)
- `labelMethodRuleName` (`string`)
- `archived` (`boolean`): 已归档，详情只读
- `removed` (`boolean`): 已从归档删除，只显示单号、不能跳转

#### `FulfillmentDecisionView`
本订单名下履约单的履约决策聚合视图（聚合态/选仓决策/出库单/行项）；详情场景填充，列表为 null
- `id` (`string (int64)`): 履约单 ID
- `orderNo` (`string`): 履约单号
- `type` (`string`): 履约单类型（SALES / RETURN / TRANSFER / EXCHANGE）
- `status` (`string`): 履约单状态（PENDING / IN_FULFILLMENT / COMPLETED / CANCELLED；异常走正交 exceptionFlag 不占主状态）
- `salesOrderId` (`string (int64)`): 来源销售单 ID
- `salesOrderNo` (`string`): 来源销售单号
- `originType` (`string`): 履约单来源（OMS_SYSTEM / OMS_MANUAL / EXTERNAL_IMPORT）
- `originExternalNo` (`string`): 外部履约展示号，如 #1057-F1
- `version` (`int32`): 乐观锁版本，调整承诺批次时原样回传
- `commitmentKey` (`string`): 承诺批次幂等键
- `expectedShipDate` (`string (date-time)`): 面向客户的预计发货时刻
- `releaseAt` (`string (date-time)`): 允许进入仓库执行的时刻；空表示交期待定
- `aggregateStatus` (`string`): 聚合态（DECISION_PENDING / HELD / READY / IN_FULFILLMENT / PARTIAL_COMPLETED / COMPLETED / EXCEPTION / CANCELLED）
- `decisionStatus` (`string`): 来源 SO 决策标签（READY / HELD / SKIPPED / NOT_EVALUATED / TERMINATED）
- `exceptionFlag` (`int32`): 是否挂异常旁路旗（0/1），与主状态正交
- `exceptionType` (`string`): 异常码（exception_flag=1 时填，如 UNABLE_TO_ALLOCATE）
- `exceptionReason` (`string`): 异常原因（exception_flag=1 时填）
- `remark` (`string`): 备注
- `shipToName` (`string`): 收件人姓名（多收货地址按地址拆单时区分各张 FO 发往哪里）
- `shipToPhone` (`string`): 收件人电话（前端「缺收件人电话」非阻断警示据此派生，缺失即提醒）
- `shipToCity` (`string`): 收货城市（同 shipToName）
- `shipToAddressExternalId` (`string`): 本单收货地址在 SO 地址子表的 externalId 绑定（存量单地址 FO 为 null）
- `buyerDataPurgedAt` (`string (date-time)`): 买家与收件人个人信息按渠道声明清除的时刻（UTC）；未清除为 null。前端据此提示已清除， 不把清掉的收件人电话当成缺失
- `lines` (`FulfillmentDecisionLineView[]`): 行项列表
- `outboundOrders` (`FulfillmentDecisionOutboundView[]`): 下游出库单摘要列表
- `createTime` (`string (date-time)`): 履约单创建时刻
- `updateTime` (`string (date-time)`): 履约单最后更新时刻（取消等无独立时间戳的动作以此近似）
- `statusEvents` (`FulfillmentOrderStatusEventView[]`): 状态变更事件列表（按 createTime 升序，供前端渲染生命周期时间线）

#### `FulfillmentOrderStatusEventView`
履约单状态事件视图——供 sales 上下文跨边界嵌入销售订单详情的时间线。
- `id` (`string (int64)`): 事件 ID
- `orderId` (`string (int64)`): 所属履约单 ID
- `orderNo` (`string`): 所属履约单号
- `fromStatus` (`string`): 迁移前状态（首次创建为 null）
- `toStatus` (`string`): 迁移后状态
- `eventType` (`string`): 事件类型枚举码
- `reason` (`string`): 原因或备注
- `operator` (`string`): 操作人标识
- `operatorName` (`string`): 操作人姓名：operator 是真人用户 id 时反查 IAM 得到，反查不到为 null（前端回落「手工」）
- `operatorEmail` (`string`): 操作人邮箱：与 operatorName 同源，前端挂 hover 提示区分重名；反查不到为 null
- `createTime` (`string (date-time)`): 事件时刻

#### `FulfillmentShipmentView`
本订单名下全部履约台账的发货明细（各次发货 + 渠道同步结果）；详情场景填充，列表为 null
- `fulfillmentId` (`string (int64)`): 履约记录 ID
- `fulfillmentOrderId` (`string (int64)`): 所属履约单 ID
- `outboundOrderId` (`string (int64)`): 所属出库单 ID
- `locationId` (`string (int64)`): 发货仓 ID
- `providerAppInstallationId` (`string (int64)`): 回写来源 APP 安装实例 ID（可空）
- `status` (`string`): 履约记录状态（SUCCESS / CANCELLED）
- `sourceType` (`string`): 履约台账来源：OMS_OUTBOUND / OMS_MANUAL / EXTERNAL_IMPORT
- `externalOrderId` (`string`): 渠道订单 ID（来自来源 SO，如 Shopify Order GID；可空）
- `externalOrderNo` (`string`): 渠道订单号（来自来源 SO；可空）
- `sourceSalesChannelId` (`string (int64)`): 来源销售渠道 ID（来自来源 SO；手工单等无渠道来源时为 null）。 投递层按它过滤非归属渠道的订阅店，防止多店互扰
- `sourceChannelCode` (`string`): 来源销售渠道 code（随 webhook 载荷下发，插件侧据此校验归属；可空）
- `sourceInstallationCode` (`string`): 来源销售渠道绑定的插件实例编码（随 webhook 载荷下发；可空）。 插件拿它与自身实例编码直接比对即可认领事件，无需从店铺域名 推导渠道 code、也不必识别渠道订单 ID 的格式
- `carrierCode` (`string`): 仓库回报的承运商代码原码（可空）；归一结果见 omsCarrier*
- `carrierName` (`string`): 仓库回报的承运商名称原码（可空）；归一结果见 omsCarrier*
- `omsCarrierId` (`string (int64)`): 归一后的 OMS 主承运商 carrier.id（可空）；出站回报渠道时取它的英文名作 company
- `omsCarrierCode` (`string`): OMS 承运商编码（可空）；装配时反查填充，承运商被删时为 null
- `omsCarrierNameZh` (`string`): OMS 承运商中文名（可空）；装配时反查填充
- `omsCarrierNameEn` (`string`): OMS 承运商英文名（可空）；装配时反查填充
- `trackingNumber` (`string`): 运单号（可空）
- `trackingNumbers` (`string[]`): 全部运单号，主号排第一，无号时为空列表
- `trackingUrl` (`string`): 物流追踪 URL（可空）
- `externalFulfillmentId` (`string`): 仓库 APP 侧发货单外部 ID（可空）
- `channelFulfillmentId` (`string`): 渠道侧 fulfillment 标识（如 Shopify Fulfillment GID；未推渠道时为 null）
- `channelSyncStatus` (`string`): 渠道同步结果：NOT_SYNCED / SUCCESS / FAILED / CANCELLED_EXTERNAL（与 status 正交）
- `channelSyncError` (`string`): 渠道同步失败原因文本（FAILED 时有值；原始英文，可空）
- `channelSyncErrorCode` (`string`): 渠道同步失败结构化错误码（FAILED 时有值；前端按码查 i18n 中文，可空）
- `channelSyncedAt` (`string (date-time)`): 最近一次收到渠道同步回报的时间（可空）
- `channelSyncDeliveryStatus` (`string`): 当前生命周期 webhook 投递状态：PENDING / DELIVERED / DEAD（可空）。 DELIVERED 只在业务结果尚未回来时暴露——它是投递轴终态，结果落定后 再报就是与 channelSyncStatus 打架的陈旧信息，此时置空
- `channelSyncRetryable` (`boolean`): 当前台账是否允许用户重新同步
- `lines` (`FulfillmentShipmentView.Line[]`): 发货行级明细（OMS 口径，一条台账行一条，界面与时间线用）
- `shippedAt` (`string (date-time)`): 发货时间（来自台账 shipped_at；SO 详情时间线 / 出库信息 Tab 用，可空）
- `mergedChannelFulfillmentIds` (`string[]`): 按运单号并入本台账的渠道发货 ID（渠道上人工补建、不是 OMS 推送的）； 没有为空列表。并入时撤掉的镜像台账带着同一个渠道发货 ID， 销售订单详情据此标「已并入仓库发货」，不当成渠道撤销

#### `FulfillmentShipmentView.Line`
发货行。
- `sku` (`string`): SKU（无 SKU 商品在 OMS 侧为合成 SKU，渠道侧配平不可靠，仅作兜底）
- `quantity` (`int32`): 本次发货数量
- `externalOrderLineId` (`string`): 渠道侧订单行稳定标识（如 Shopify LineItem GID，来自 FO 行快照；可空）。 渠道插件优先按它配平 fulfillmentOrderLineItem，SKU 仅作兜底
- `omsFulfillmentLineId` (`string (int64)`): 履约台账行 ID（雪花主键），webhook 出站时转字符串
- `uomCode` (`string`): 数量单位（来自 FO 行的销售/下单单位；可空）

#### `OutboundSubstituteLineView`
替代发货（详情接口回填）：这一行改发了别的商品的（自动分仓用替代商品补，或仓库换了商品），按出库行列出，已取消的出库单不计；没有替代为空列表
- `salesOrderLineId` (`string (int64)`): 销售订单行 id
- `outboundOrderId` (`string (int64)`): 出库单 id
- `outboundOrderNo` (`string`): 出库单号
- `sku` (`string`): 替代商品 SKU
- `productName` (`string`): 替代商品名称
- `uomCode` (`string`): 替代商品的仓库单位，例 EA1.0
- `quantity` (`int32`): 替代商品数量（仓库单位）
- `shippedQuantity` (`int32`): 替代商品已发数量（仓库单位）
- `originalQty` (`int32`): 折合的原商品数量
- `ratio` (`int32`): 自动分仓用替代商品补时的倍率：1 个原商品单位 = N 个替代商品单位；仓库换商品是 1 换 1，为空
- `originalSku` (`string`): 被替代的原商品 SKU；销售订单行是组套时，它是组套里被替代的那个组件
- `omsUomCode` (`string`): 替代商品的 OMS 基础单位，例 EA；仓库单位在该仓查不到换算时为空，页面退回仓库单位
- `omsQuantity` (`number`): 替代商品数量折成 OMS 基础单位；omsUomCode 为空时为空
- `omsShippedQuantity` (`number`): 已发数量折成 OMS 基础单位；omsUomCode 为空时为空

#### `PaymentTransactionCreateRequest`
录入支付流水请求（收款 / 退款）。
- `direction*` (`string`): 资金方向：PAYMENT 收款 / REFUND 退款
- `amount*` (`number`): 范围: >= 0.01；金额（正数）
- `currency` (`string`): 币种；不传或与订单币种一致即可，落库强制取订单币种
- `paymentMethod` (`string`): 支付方式：CASH / BANK_TRANSFER / CARD / THIRD_PARTY / OTHER；可空
- `externalTxnNo` (`string`): 外部交易号 / 参考号；可空
- `occurredAt` (`string (date-time)`): 资金发生时间；不传则取当前时间
- `remark` (`string`): 备注 / 原因；可空

#### `PaymentTransactionResponse`
支付流水响应。
- `id` (`string (int64)`): 流水 id（雪花，序列化为字符串）
- `salesOrderId` (`string (int64)`): 所属销售订单 id
- `direction` (`string`): 资金方向：PAYMENT 收款 / REFUND 退款
- `amount` (`number`): 金额（正数）
- `currency` (`string`): 币种
- `paymentMethod` (`string`): 支付方式：CASH / BANK_TRANSFER / CARD / THIRD_PARTY / OTHER；可空
- `externalTxnNo` (`string`): 外部交易号 / 参考号；可空
- `occurredAt` (`string (date-time)`): 资金发生时间
- `remark` (`string`): 备注 / 原因；可空
- `voided` (`int32`): 是否作废红冲：0 有效 / 1 已作废
- `invoiceId` (`string (int64)`): 来源发票 id；非空表示发票结算时补记的收款，只能在发票上撤销结算来作废
- `creditNoteId` (`string (int64)`): 来源红冲单 id；非空表示红冲单退款、或红冲单抵别的订单的发票时记的已退，只能到红冲单上作废
- `creator` (`string`): 操作人
- `creatorName` (`string`): 操作人姓名；操作人不是真人或反查不到时为空
- `createTime` (`string (date-time)`): 创建时间

#### `SalesDashboardOverviewResult`
销售仪表盘 - 概览结果（application 层只读结果，由 controller 直接以 RespData 返回）。 按币种分组，每组含核心指标（含环比）、销售趋势、订单状态分布、渠道分布。 `#baseCurrencyTotal` 为本位币折算总览的预留位：汇率折算地基能力落地后填充， 第一版恒为 null（前端据此判断是否展示"全部币种折算总额"）。
- `byCurrency` (`SalesDashboardOverviewResult.CurrencyOverview[]`): 按币种分组的概览列表，每个币种一组
- `baseCurrencyTotal` (`SalesDashboardOverviewResult.BaseCurrencyTotal`): 本位币折算总览，预留位，第一版恒为 null

#### `SalesDashboardOverviewResult.AmountComposition`
销售额构成（同一币种内求和）：subtotal − discount + tax + shipping + duty = total。
- `subtotal` (`number`): 行项小计合计
- `discount` (`number`): 折扣合计
- `tax` (`number`): 另加在价格之外的税额合计（价格含税的订单，税已含在小计里，不计入）
- `shipping` (`number`): 运费合计
- `duty` (`number`): 关税合计
- `total` (`number`): 订单总额合计

#### `SalesDashboardOverviewResult.BaseCurrencyTotal`
本位币折算总览，预留位，第一版恒为 null。
- `baseCurrency` (`string`): 本位币 ISO 4217 代码
- `placedAmount` (`number`): 折算后下单金额合计
- `paidAmount` (`number`): 折算后已支付金额合计

#### `SalesDashboardOverviewResult.ChannelSlice`
销售渠道分布片。channelId 雪花 ID 经框架全局序列化为字符串下发。
- `channelId` (`string (int64)`): 销售渠道 ID；未关联渠道时为 null
- `channelName` (`string`): 销售渠道名称；渠道主数据查不到时为空串
- `amount` (`number`): 该渠道订单金额合计
- `orderCount` (`int64 (number | string)`): 该渠道订单数
- `channelCode` (`string`): 渠道编码，用于展示内置兜底渠道的本地化名称

#### `SalesDashboardOverviewResult.CurrencyOverview`
单一币种下的完整概览。
- `currency` (`string`): 币种 ISO 4217 代码，例：USD
- `placedAmount` (`SalesDashboardOverviewResult.Metric`): 下单金额（含环比）
- `paidAmount` (`SalesDashboardOverviewResult.Metric`): 已支付金额（含环比）
- `refundedAmount` (`SalesDashboardOverviewResult.Metric`): 退款金额（含环比）
- `orderCount` (`SalesDashboardOverviewResult.Metric`): 订单数（含环比）
- `avgOrderValue` (`SalesDashboardOverviewResult.Metric`): 客单价 = 下单金额 / 订单数（含环比）
- `netSalesAmount` (`number`): 净销售额 = 当期下单金额 − 当期退款金额
- `amountComposition` (`SalesDashboardOverviewResult.AmountComposition`): 销售额构成拆解
- `trend` (`SalesDashboardOverviewResult.TrendPoint[]`): 销售趋势序列，按时间桶排列，覆盖所选区间的每个桶（无订单补 0）
- `previousTrend` (`SalesDashboardOverviewResult.TrendPoint[]`): 上一周期的趋势序列，与 trend 按下标一一对应
- `statusDistribution` (`SalesDashboardOverviewResult.StatusSlice[]`): 订单状态分布
- `channelDistribution` (`SalesDashboardOverviewResult.ChannelSlice[]`): 销售渠道分布
- `businessTypeDistribution` (`SalesDashboardOverviewResult.StructureSlice[]`): 业务类型分布（B2B / B2C / D2C）
- `orderTypeDistribution` (`SalesDashboardOverviewResult.StructureSlice[]`): 订单类型分布（STANDARD / RETAIL / WHOLESALE）

#### `SalesDashboardOverviewResult.Metric`
单个指标：当前值 + 上期值 + 环比涨跌幅（比例，如 0.12 = +12%；上期为 0 时为 null 表示无可比基数）。
- `current` (`number`): 本期值
- `previous` (`number`): 上期值（同长度的前一个区间）
- `changeRate` (`number`): 环比涨跌幅比例，0.12 表示 +12%；上期为 0 时为 null

#### `SalesDashboardOverviewResult.StatusSlice`
订单状态分布片。
- `status` (`string`): 订单状态枚举原值（文案由前端 i18n 映射）
- `orderCount` (`int64 (number | string)`): 该状态订单数
- `amount` (`number`): 该状态订单金额合计

#### `SalesDashboardOverviewResult.StructureSlice`
订单结构分布片（key 为枚举原值如 B2C / STANDARD，文案由前端 i18n 映射）。
- `key` (`string`): 分布维度取值原文，例：B2C、STANDARD
- `orderCount` (`int64 (number | string)`): 该取值下订单数
- `amount` (`number`): 该取值下订单金额合计

#### `SalesDashboardOverviewResult.TrendPoint`
销售趋势上的一个时间桶。
- `bucket` (`string`): 时间桶标识（yyyy-MM-dd；跨度超过 92 天按周，取该周周一）
- `placedAmount` (`number`): 该桶内下单金额
- `orderCount` (`int64 (number | string)`): 该桶内订单数

#### `SalesDashboardTopCustomersResult`
销售仪表盘 - 客户销售排行结果（application 层只读结果，由 controller 直接返回）。 按币种分组，未关联客户主数据的订单汇总到 unlinked 档。
- `byCurrency` (`SalesDashboardTopCustomersResult.CurrencyTopCustomers[]`): 按币种分组的客户排行列表，每个币种一组

#### `SalesDashboardTopCustomersResult.CurrencyTopCustomers`
单一币种下的客户排行。
- `currency` (`string`): 币种 ISO 4217 代码，例：USD
- `topCustomers` (`SalesDashboardTopCustomersResult.CustomerRank[]`): 客户排行榜，按金额倒序
- `unlinkedAmount` (`number`): 未关联客户主数据的订单金额合计
- `unlinkedOrderCount` (`int64 (number | string)`): 未关联客户主数据的订单数

#### `SalesDashboardTopCustomersResult.CustomerRank`
客户排行条目。customerId 雪花 ID 经框架全局序列化为字符串下发。
- `customerId` (`string (int64)`): 客户主数据 ID
- `customerName` (`string`): 客户名称；客户主数据查不到时为空串
- `amount` (`number`): 该客户订单金额合计
- `orderCount` (`int64 (number | string)`): 该客户订单数

#### `SalesDashboardTopProductsResult`
销售仪表盘 - 热销商品 / 品类品牌分布结果（application 层只读结果，由 controller 直接返回）。按币种分组。 categoryName / brandName 为 null 表示该订单行未匹配到商品主数据，或主数据未填品类 / 品牌， 前端归入"未分类"档展示。
- `byCurrency` (`SalesDashboardTopProductsResult.CurrencyTopProducts[]`): 按币种分组的热销商品与品类品牌分布，每个币种一组

#### `SalesDashboardTopProductsResult.BrandSlice`
品牌销售分布片。
- `brandName` (`string`): 品牌名称；未匹配到商品主数据或主数据未填品牌时为 null
- `amount` (`number`): 该品牌销售金额合计
- `quantity` (`int64 (number | string)`): 该品牌销售数量合计

#### `SalesDashboardTopProductsResult.CategorySlice`
品类销售分布片。
- `categoryName` (`string`): 品类名称；未匹配到商品主数据或主数据未填品类时为 null
- `amount` (`number`): 该品类销售金额合计
- `quantity` (`int64 (number | string)`): 该品类销售数量合计

#### `SalesDashboardTopProductsResult.CurrencyTopProducts`
单一币种下的热销商品与结构分布。
- `currency` (`string`): 币种 ISO 4217 代码，例：USD
- `topProducts` (`SalesDashboardTopProductsResult.ProductRank[]`): 热销商品排行，按金额倒序
- `categoryDistribution` (`SalesDashboardTopProductsResult.CategorySlice[]`): 品类销售分布
- `brandDistribution` (`SalesDashboardTopProductsResult.BrandSlice[]`): 品牌销售分布

#### `SalesDashboardTopProductsResult.ProductRank`
热销商品排行条目。
- `sku` (`string`): 订单行 SKU 编码
- `productName` (`string`): 商品名称（订单行快照）
- `quantity` (`int64 (number | string)`): 销售数量合计
- `amount` (`number`): 销售金额合计

#### `SalesItemCandidatePageResult`
选品候选的一页。
- `list` (`SalesItemCandidateResult[]`): 候选，编码完全相等的命中在前
- `truncated` (`boolean`): 结果多于本页条数，只列了前面一部分

#### `SalesItemCandidateResult`
手工建 / 改销售单时选品弹窗的一条候选商品。 可售量不在这里：它单独查（`SalesItemSellableResult`），查失败时弹窗仍能列商品、 只把可售列标成「查询失败」。
- `masterVariantId` (`string (int64)`): 商品变体 id
- `productId` (`string (int64)`): 所属商品 id
- `sku` (`string`): 主数据 SKU
- `productName` (`string`): 商品名
- `variantName` (`string`): 变体名（常是规格组合）
- `optionValues` (`string[]`): 规格取值，例 [Black, 128GB]
- `imageUrl` (`string`): 商品图，没有为 null
- `barcode` (`string`): 条码，没有为 null
- `channelCode` (`string`): 当前销售渠道下的渠道商品编码；没选渠道或该渠道没绑定为 null
- `bundle` (`boolean`): 组套：派单时按成分拆开，只能按基础单位卖
- `basePrice` (`number`): 主数据默认售价（按基础单位计价），未设置为 null
- `priceCurrency` (`string`): 默认售价币种
- `baseUomCode` (`string`): 基础单位编码，例 EA；商品没配单位为 null
- `uoms` (`SalesItemCandidateResult.Uom[]`): 可选销售单位，基础单位在前；组套只有基础单位

#### `SalesItemCandidateResult.Uom`
一个可选销售单位。
- `uomCode` (`string`): OMS 单位编码，例 BOX
- `quantityInBase` (`number`): 1 个该单位等于多少基础单位，例 6
- `base` (`boolean`): 是否基础单位

#### `SalesItemLookupRequest`
选品时按编码精确查找（扫码回车、批量粘贴）。
- `codes*` (`string[]`): 编码列表，最多 200 个；每个按 SKU、条码、当前渠道商品编码完全相等（忽略大小写）匹配
- `salesChannelId` (`string (int64)`): 当前订单的销售渠道；空 = 不按渠道编码匹配

#### `SalesItemLookupResult`
按编码精确查找（扫码、批量粘贴）的一条结果。
- `code` (`string`): 用户给的编码（去掉首尾空白）
- `candidates` (`SalesItemCandidateResult[]`): 命中的商品；空 = 没找到，多于一个 = 需要人挑

#### `SalesItemPromiseTrialRequest`
选品时按「现在确认」试算替代（只读）：表单上的全部行加上弹窗里勾选的行。
- `retailerId` (`string (int64)`): 新建：表单里选的零售商；改单不传，按单上记的零售商
- `salesChannelId` (`string (int64)`): 新建：表单里选的渠道，没选零售商时按它的默认零售商试算；改单不传
- `salesOrderId` (`string (int64)`): 改单：销售单 id；新建不传
- `originalOnly` (`boolean`): Apply the form's original-items-only switch to all lines. Defaults to false.
- `lines*` (`SalesItemPromiseTrialRequest.Line[]`): 最多 200 行

#### `SalesItemPromiseTrialRequest.Line`
- `key*` (`string`): 长度: [0, 64]；Client line key used to correlate the result.
- `salesOrderItemId` (`string (int64)`): 已保存的行（改单时表单里原有的行）；新行不传
- `masterVariantId*` (`string (int64)`): 商品
- `uomCode` (`string`): 长度: [0, 32]；下单单位；选基础单位时传空串或不传
- `quantity*` (`int32`): Requested quantity in ordered units or bundle sets. Zero skips this line.

#### `SalesItemPromiseTrialResult`
选品试算结果（只读、不持锁，只是提醒）。
- `status` (`string`): OK, RETAILER_REQUIRED, or UNKNOWN. Only OK has reliable quantities.
- `lines` (`SalesItemPromiseTrialResult.Line[]`): 按请求行的临时键对回；没进计划的行（数量为 0、没有商品）不在里面。UNKNOWN 时规则查到了的照样列出、只有 applicable 有意义（数量都是 0）；连规则都没查到、或 RETAILER_REQUIRED 时为空

#### `SalesItemPromiseTrialResult.Line`
一行确认后的承诺。数量按这一行的下单单位个数，组套按套。
- `key` (`string`): 请求行的临时键
- `applicable` (`boolean`): 这一行有适用的替代规则（组套看组件）；false 时前端照旧按可售量提醒
- `bundle` (`boolean`): 组套行
- `suppliedQty` (`int32`): 原商品有供应（组套是凑得成的套，含用替代品补了组件的）
- `shortQty` (`int32`): 欠货
- `plainQty` (`int32`): 整份记未核供应（1 个下单单位折的基准量不是整数、组套凑不成完整套）
- `substitutes` (`SalesItemPromiseTrialResult.Substitute[]`): 各份替代品

#### `SalesItemPromiseTrialResult.Substitute`
coveredQty counts original units. qty counts substitute units after applying the ratio.
- `masterVariantId` (`string (int64)`): 替代商品
- `sku` (`string`): 替代商品 SKU
- `uomCode` (`string`): 规则单位
- `ratio` (`int32`): 1 个原商品下单单位 = 几个规则单位
- `coveredQty` (`int32`): 覆盖几个原商品下单单位（组套是组件的配方单位）
- `qty` (`int32`): 替代商品数量（规则单位）

#### `SalesItemSellableRequest`
选品时批量查可售量。
- `masterVariantIds*` (`string (int64)[]`): 商品变体 id，最多 200 个
- `salesOrderId` (`string (int64)`): 正在编辑的销售单；新建不传。传了时把这张单自己已占的量加回

#### `SalesItemSellableResult`
选品时一件商品的可售量（商户可售规则，OMS 基础单位）。 组套可售量以同仓可凑齐的基准套计，编辑时附上各销售行的冻结倍数和执行量。
- `masterVariantId` (`string (int64)`): 商品变体 id
- `known` (`boolean`): 普通商品在任何可售仓都没有绑定时为 false
- `sellableQty` (`number`): 可售量；known=false 时为 null
- `orderExecutedQty` (`number`): 改单时这张单在该商品上已派给仓库或已发出的量（基础单位，新建为 0）。
- `lines` (`SalesItemSellableResult.Line[]`): 已保存的组套销售行，普通商品为空列表

#### `SalesItemSellableResult.Line`
- `salesOrderItemId` (`string (int64)`)
- `setsPerSalesUnit` (`int32`)
- `executedSets` (`int32`)
- `legacyExecutedSalesUnits` (`int32`)

#### `SalesOrderAddressRequest`
地址列表（addressType=SHIP_TO 必含）
- `addressType*` (`string`): 地址类型
- `contactName` (`string`): 联系人姓名
- `phone` (`string`): 联系电话
- `email` (`string`): 邮箱
- `company` (`string`): 公司
- `country` (`string`): 国家（展示名，例：中国 / United States）
- `countryCode` (`string`): ISO 国家码
- `province` (`string`): 省 / 州
- `provinceCode` (`string`): ISO 省 / 州码，例：US-CA。不传时按 province 查，CA、US-CA、California 都认，查不到留空
- `city` (`string`): 城市
- `district` (`string`): 区县
- `street1` (`string`): 街道 / 详细地址
- `street2` (`string`): 门牌 / 单元
- `postalCode` (`string`): 邮编
- `storeNo` (`string`): 门店号（STORE 类型用）
- `storeName` (`string`): 门店名（STORE 类型用）
- `externalId` (`string`): 外部 ID
- `externalCode` (`string`): 外部编码
- `rawPayload` (`map<string, object>`): 原始 payload 快照（JSON）

#### `SalesOrderAddressResponse`
多地址快照
- `id` (`string (int64)`): 地址 ID
- `addressType` (`string`): 地址类型：SHIP_TO / BILL_TO / SOLD_TO / STORE / REQUESTED_SHIP_FROM
- `contactName` (`string`): 联系人姓名
- `phone` (`string`): 联系电话
- `email` (`string`): 邮箱
- `company` (`string`): 公司
- `country` (`string`): 国家
- `countryCode` (`string`): 国家编码
- `province` (`string`): 省/州
- `provinceCode` (`string`): 省/州编码
- `city` (`string`): 城市
- `district` (`string`): 区县
- `street1` (`string`): 地址第一行
- `street2` (`string`): 地址第二行
- `postalCode` (`string`): 邮编
- `storeNo` (`string`): 门店编号
- `storeName` (`string`): 门店名称
- `externalId` (`string`): 外部地址 ID
- `externalCode` (`string`): 外部地址编码
- `rawPayload` (`map<string, object>`): 原始地址扩展快照

#### `SalesOrderAttachmentListResponse`
销售订单附件列表
- `editable` (`boolean`): 能否在销售订单上增删附件
- `lockedReason` (`string`): 不能增删的原因：OUTBOUND_EXISTS 已生成出库单（改到出库单上维护）/ STATUS 订单已取消或已完成；能增删时为空
- `outboundOrderNos` (`string[]`): 已生成的出库单单号（未取消）
- `attachments` (`SalesOrderAttachmentResponse[]`): 附件，按上传顺序

#### `SalesOrderAttachmentResponse`
销售订单附件
- `id` (`string (int64)`): 销售订单附件
- `documentType` (`string`): 附件类型：SHIPPING_LABEL 面单 / BOL 提单 / PACKING_LIST 装箱单 / CHANNEL_LABEL 渠道面单（经 OMS 在销售渠道为出库单买到，只读）
- `fileId` (`string (int64)`): 文件 ID（oms_file.id）；获取中与已作废的渠道面单为空
- `fileName` (`string`): 文件名
- `trackingNo` (`string`): 面单运单号；提单与装箱单为空
- `labelFormat` (`string`): 面单尺寸：PDF_4X6 / PDF_4X8 / PDF；提单与装箱单为空
- `carrierId` (`string (int64)`): 面单承运商 ID；提单与装箱单或未选时为空
- `serviceName` (`string`): 面单运输服务名称；提单与装箱单或未填时为空
- `outboundOrderNo` (`string`): 渠道面单所属出库单号；其余类型为空
- `labelStatus` (`string`): 渠道面单状态：ACQUIRING 获取中（结果未定）/ ACQUIRED 已获取 / VOIDED 已在 OMS 作废；其余类型为空
- `channelShipmentId` (`string`): 渠道因买面单自动生成的那条发货的标识；其余类型或渠道没给时为空
- `creator` (`string`): 上传人（用户 ID）
- `creatorName` (`string`): 上传人姓名，反查不到为空
- `createTime` (`string (date-time)`): 上传时间

#### `SalesOrderCancelRemainingRequest`
取消剩余数量请求。请求体可省略。
- `partialBundleSettlement` (`string`): 枚举: `NOT_SHIPPED | SHIPPED`；组套只发出部分组件、凑不成整数个销售单位时怎么记：NOT_SHIPPED 按没发出算（只记凑满的、不回报渠道）/ SHIPPED 按发出算（一件没发的组件不计入、向渠道补报）。null = 没选；批次里有这种组套时会被拒绝，没有时不看

#### `SalesOrderCancelRequest`
取消销售订单请求。
- `reason` (`string`): 取消原因
- `syncChannel` (`boolean`): 是否同步取消渠道订单；不传或 false 表示仅取消 OMS
- `cancelShippingOrders` (`boolean`): 是否同步取消关联运单并处理面单；不传按默认处理（只自动作废经 OMS 物流买的面单）

#### `SalesOrderCancelResponse`
取消销售订单的响应。
- `channelCancelled` (`boolean`): 渠道订单已随本次取消一起取消
- `channelNotCancelledReason` (`string`): 要求同步取消、但渠道订单没取消时的原因（已本地化）， 例如仓库还有出库单没撤下来、渠道拒绝取消；OMS 订单此时已取消且可恢复。其余情况为 null

#### `SalesOrderCreateRequest`
创建销售订单请求。 R6：前端不传 subtotalAmount / totalAmount，由后端权威计算。 本 Request 不再带 sourceChannel / shipTo* / note 等字段： 来源渠道：手动建单走 MANUAL 虚拟渠道，由后端在商户创建时补种保证存在，前端无需传；收货地址：前端通过 `#addresses` 列表传入（addressType=SHIP_TO 行）；订单备注：前端通过 `#instructions` 列表传入（instructionType=GENERAL_NOTE 行）或 `#note` 字段（兼容性单文本，后端桥接为 instruction 行）
- `externalOrderNo` (`string`): 来源订单号
- `externalOrderId` (`string`): 来源系统内部 ID
- `financialStatus` (`string`): 支付状态：仅支持 pending（缺省）/ paid；paid 将自动生成等额收款流水
- `customerCode` (`string`): 客户编码（按 merchant+code 反查 customerId 强引用）
- `customerId` (`string (int64)`): 客户 ID（前端选了已有客户时直接传，优先级高于 customerCode 反查）
- `paymentTermId` (`string (int64)`): 账期 ID（payment_term.id）；不传按客户默认账期补，客户没设默认账期就不设；明确不设传 noPaymentTerm=true。订单保存账期快照，账期字典或客户档案以后改了不影响本单
- `noPaymentTerm` (`boolean`): When true, creates the order without a payment term instead of applying the customer's default; ignored when paymentTermId is supplied.
- `salesRep` (`string`): 长度: [0, 128]；Sales representative name snapshot; defaults to the customer's sales representative when omitted.
- `salesChannelId` (`string (int64)`): 销售渠道 ID（前端选了渠道时传；为 null 走 MANUAL 虚拟渠道兜底）
- `retailerId` (`string (int64)`): 零售商 ID（可选；传了须是当前商户启用中的零售商。不传时选了渠道用渠道的默认零售商，没选渠道则订单不属于任何零售商；运输方式、运费条款、装箱清单等订单规则按订单的零售商取默认，没有零售商用系统默认）
- `promiseOriginalOnly` (`boolean`): 只用原商品：true 时这张单的所有履约单确认、重新承诺、补欠量都不用替代商品；不传按 false
- `referenceNo` (`string`): 参考号（业务方自定义引用）
- `purchaseOrderNo` (`string`): 采购单号（B2B 场景）
- `orderType` (`string`): 订单类型（业务方自定义）
- `priority` (`string`): 优先级：NORMAL / HIGH / URGENT
- `businessType` (`string`): 业务类型：B2B / B2C / D2C
- `buyerName` (`string`): 买家姓名
- `buyerEmail` (`string`): 买家邮箱
- `buyerPhone` (`string`): 买家电话
- `shipToName` (`string`): 收货人
- `shipToPhone` (`string`): 收货电话
- `shipToCountry` (`string`): 收货国家
- `shipToProvince` (`string`): 收货省份
- `shipToCity` (`string`): 收货城市
- `shipToDistrict` (`string`): 收货区县
- `shipToStreet` (`string`): 收货街道 / 详细地址
- `shipToPostalCode` (`string`): 收货邮编
- `carrierName` (`string`): 长度: [0, 128]；承运商名称（写 sales_order_shipping.carrier_name，供 carrier 分仓条件匹配）
- `shipMethod` (`string`): 运输方式：SP 小包 / LTL 零担 / TL 整车 / WILL_CALL 客户自提；不传按渠道默认
- `currency` (`string`): 币种
- `shippingAmount` (`number`): 范围: >= 0；运费
- `orderDiscountAmount` (`number`): 范围: >= 0；订单优惠：作用于整单、不分摊到商品行的折扣，计入折扣合计。未填表示不区分
- `shippingDiscountAmount` (`number`): 范围: >= 0；运费优惠：作用于运费的折扣，计入折扣合计；运费仍填折前金额。未填表示不区分
- `placedAt` (`string (date-time)`): 下单时间
- `paidAt` (`string (date-time)`): 支付时间（仅 financialStatus=paid 时可传，缺省取下单时间）
- `note` (`string`): 订单备注（GENERAL_NOTE 简化入口，后端桥接为 sales_order_instruction 行）
- `tags` (`string`): 标签（逗号分隔）
- `extraAttributes` (`map<string, object>`): 扩展属性
- `addresses` (`SalesOrderAddressRequest[]`): 地址列表，至少包含一行 addressType=SHIP_TO
- `instructions` (`SalesOrderInstructionRequest[]`): 指令列表（订单备注 / 物流指令等）
- `items*` (`SalesOrderItemRequest[]`): 订单行项

#### `SalesOrderDocumentRequest`
销售订单提单或装箱单
- `documentType*` (`string`): 格式: `BOL|PACKING_LIST`；附件类型：BOL 提单 / PACKING_LIST 装箱单
- `fileId*` (`string (int64)`): 已上传的文件 ID（oms_file.id），只收 PDF、不超过 10MB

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

#### `SalesOrderExceptionDetailResponse`
销售订单名下异常子单明细响应（列表异常徽标悬浮展示）。
- `orderKind` (`string`): 子单种类：FULFILLMENT 履约单 / OUTBOUND 出库单
- `orderNo` (`string`): 子单单号（FO-... / OB-...）
- `exceptionType` (`string`): 异常类型码（FO 为原始细分码，OB 为桶值），前端 i18n 映射可读名
- `exceptionReason` (`string`): 异常原因明文；可空
- `exceptionAt` (`string (date-time)`): 置旗时间；可空

#### `SalesOrderExtensionResponse`
订单头扩展信息
- `id` (`string (int64)`): 扩展记录 ID
- `uniqueKey` (`string`): 外部唯一键或业务唯一键
- `automaticShipping` (`int32`): 是否自动发货：1 是 / 0 否
- `accountingCode` (`string`): 会计编码
- `titleId` (`string`): 货主或抬头 ID
- `titleName` (`string`): 货主或抬头名称
- `retailer` (`string`): 流转零售商编码：渠道有默认零售商绑定时为 OMS 零售商 code，无绑定时为渠道透传原文
- `retailerName` (`string`): OMS 零售商名称，仅详情接口反查填充；透传原文场景为 null
- `retailerTimeZone` (`string`): 零售商所在时区（IANA 名），仅详情接口反查填充；发货窗与取消截止按它显示当地日期，空按 UTC
- `originalRetailer` (`string`): 渠道零售商原文，绑定改写 retailer 后原文仍可追溯
- `routedDate` (`string (date-time)`): 路由完成时间
- `shipToStoreNo` (`string`): 收货门店编号
- `shipToBatchCode` (`string`): 收货批次编码
- `shipToHome` (`int32`): 是否宅配收货：1 是 / 0 否
- `storeNo` (`string`): 门店编号
- `billToStoreNo` (`string`): 账单门店编号
- `billToBatchCode` (`string`): 账单批次编码
- `billToHome` (`int32`): 是否宅配账单地址：1 是 / 0 否
- `actionCode` (`string`): EDI 动作代码
- `supplierId` (`string`): 供应商 ID 或供应商编码
- `promoCode` (`string`): 促销代码
- `dcCode` (`string`): 配送中心编码
- `typeCode` (`string`): 外部订单类型编码
- `deptCode` (`string`): 部门编码
- `department` (`string`): 部门名称或部门编码展示值
- `giftMessage` (`string`): 礼品留言
- `retailerAuthorizationNumber` (`string`): 零售商授权号
- `incoTerm` (`string`): 国际贸易条款
- `connectionType` (`string`): 连接类型
- `isInternational` (`int32`): 是否国际订单：1 是 / 0 否
- `ediOrderType` (`string`): EDI 订单类型
- `subOrderType` (`string`): 子订单类型
- `wmsSubOrderType` (`string`): WMS 子订单类型快照
- `requestedShipAt` (`string (date-time)`): 要求发货时间
- `requestPickUpDate` (`string (date)`): 要求提货日期
- `requestPickUpBeginTime` (`string (date-time)`): 要求提货开始时间
- `requestPickUpEndTime` (`string (date-time)`): 要求提货结束时间
- `loadDate` (`string (date-time)`): 订单侧计划装车时间
- `shipDate` (`string (date-time)`): 订单侧发货时间或平台传入实际发货时间
- `shipNotBefore` (`string (date-time)`): 不可早于发货时间
- `shipNoLater` (`string (date-time)`): 不可晚于发货时间
- `cancelAfter` (`string (date-time)`): 取消日：过了这个时间零售商不再接收本单货物
- `mabd` (`string (date-time)`): 客户要求到货日期
- `appointmentTime` (`string (date-time)`): 预约时间
- `scheduleDate` (`string (date-time)`): 排程日期或计划时间
- `suggestedStartPickingDate` (`string (date-time)`): 建议开始拣货时间
- `requirePrintPackingList` (`int32`): 是否要求打印装箱单：1 是 / 0 否
- `containBattery` (`int32`): 是否包含电池：1 是 / 0 否
- `customerPalletQty` (`int32`): 客户要求托盘数
- `totalCbft` (`number`): 订单总体积，单位 CBFT
- `totalWeight` (`number`): 订单总重量
- `totalPallets` (`int32`): 订单侧总托盘数
- `orderCartonQty` (`int32`): 订单箱数
- `customerSoNo` (`string`): 客户销售订单号
- `soldToReference` (`string`): 售达方参考号
- `referenceDate01` (`string`): 外部参考日期字段
- `tmsId` (`string`): TMS 系统 ID
- `goodType` (`string`): 货品类型
- `isRush` (`int32`): 是否加急：1 是 / 0 否
- `isOmsCalculated` (`int32`): 是否由 OMS 计算产生：1 是 / 0 否
- `risk` (`string`): 风险信息 JSON 或文本快照
- `fraudRecommendation` (`string`): 渠道风控结论：ACCEPT 通过 / CANCEL 建议取消 / INVESTIGATE 建议人工核查 / NONE 无结论
- `fraudAssessments` (`map<string, object>[]`): 渠道风控评估明细，元素结构：riskLevel（HIGH/MEDIUM/LOW/NONE/PENDING） + provider 评估方 + facts 证据列表（description + sentiment）。
- `dynamicFields` (`string`): 动态字段 JSON 字符串
- `pluginExtraAttributes` (`map<string, object>`): 插件透传的订单头扩展属性
- `preferredLocationId` (`string (int64)`): 指定发货仓 location id：SO 点名从哪个仓发货，分仓按最高优先级隐式指定仓步处理；空表示无指定

#### `SalesOrderFinancialStatusRequest`
手动设置支付状态请求（兜底）。
- `financialStatus*` (`string`): 支付状态：authorized / pending / partially_paid / paid / partially_refunded / refunded / voided

#### `SalesOrderInstructionRequest`
指令列表
- `instructionType*` (`string`): 指令类型
- `content*` (`string`): 指令内容
- `sourceField` (`string`): 来源字段名（标识上游原始位置，可空）

#### `SalesOrderInstructionResponse`
订单指令和备注列表
- `id` (`string (int64)`): 指令 ID
- `instructionType` (`string`): 指令类型：GENERAL_NOTE / LABEL_NOTE / SHIPPING_INSTRUCTION / DELIVERY_INSTRUCTION / PICK_NOTE / PACK_NOTE / LOAD_NOTE / BOL_NOTE / GIFT_MESSAGE
- `content` (`string`): 指令内容原文
- `sourceChannel` (`string`): 指令来源渠道
- `sourceField` (`string`): 来源字段名

#### `SalesOrderItemRequest`
订单行项
- `id` (`string (int64)`): 现有行项 ID —— update 路径透传, create 路径不传。 传入时仓储层按 ID 做"原地 update"匹配, 保证 sales_order_item.id 在编辑前后保持稳定, 让 fulfillment_order_line.salesOrderLineId 反向指针不失效, diff 能正确派出 UPDATE_LINE_QTY 而不是 SOURCE_LINE_REMOVED + SOURCE_LINE_ADDED 噪音。 三种取值含义: 非 null 且匹配现存行 → 原地 update 该行字段(行级 @Version 乐观锁回填校验)；非 null 但不在现存行中 → 视为请求伪造, 仓储层兜底当作新增(不抛错, 老前端误传过期 id 时不影响业务)；null → 新增行(分配新雪花 ID) CONFIRMED 状态下, DomainService 会按 (id, sku) 做守卫: 同 id 不允许换 SKU(必须取消行 + 新增行), 见 `ERR_CONFIRMED_SKU_IMMUTABLE`。
- `masterVariantId` (`string (int64)`): 商品主数据 SKU（master_variant）的内部 ID。 手动建单路径推荐由前端 picker 传入；插件导入路径不传，由后端按 channel_listing resolve 后自动填充。传入时应用层会校验该 ID 存在且属于当前 merchant，否则抛 `400_100_004`；新加的行、换了商品的行还要求商品已启用，否则抛 `400_100_152`。
- `sku*` (`string`): SKU 编码
- `productName` (`string`): 商品名称
- `variantName` (`string`): 规格名称
- `imageUrl` (`string`): 商品图片 URL
- `externalItemId` (`string`): 来源系统行项 ID
- `shipToAddressExternalId` (`string`): 长度: [0, 128]；行级收货地址绑定，指向订单地址子表某条 SHIP_TO 的 externalId；空 = 未绑定（单地址订单），归属首条收货地址。编辑多收货地址订单时原样回传以保留绑定
- `qty*` (`int32`): 范围: >= 1；数量
- `orderedUomCode` (`string`): 下单单位（OMS 单位编码，手动建单可选；为空按基准单位计）
- `unitPrice*` (`number`): 范围: >= 0；单价
- `discountAmount` (`number`): 范围: >= 0；行项折扣
- `taxAmount` (`number`): 范围: >= 0；行项税额
- `extraAttributes` (`map<string, object>`): 扩展属性键值对

#### `SalesOrderItemResponse`
订单行项
- `id` (`string (int64)`): 行项 ID
- `orderId` (`string (int64)`): 订单 ID
- `lineNo` (`int32`): 行号
- `sku` (`string`): SKU
- `productName` (`string`): 商品名称
- `variantName` (`string`): 规格名称
- `imageUrl` (`string`): 商品图片 URL
- `externalItemId` (`string`): 来源系统行项 ID
- `referenceNo` (`string`): 行项参考号
- `originalSku` (`string`): 外部平台原始 SKU
- `externalProductId` (`string`): 外部 SPU ID（可空）
- `externalVariantId` (`string`): 外部 variant / SKU ID（可空，resolve 精准键）
- `shipToAddressExternalId` (`string`): 行级收货地址绑定，指向 addresses 中某条 SHIP_TO 的 externalId；空 = 单地址订单，归属首条收货地址
- `masterVariantId` (`string (int64)`): OMS 主数据 master_variant.id（软引用；null=未合并或未命中）
- `masterProductId` (`string (int64)`): OMS 主数据 master_product.id（展示跳转用，Controller 层反查填充）
- `qty` (`int32`): 下单数量（订了几件，不随退款 / 取消变动）
- `refundedQuantity` (`int32`): 已退款数量；有效需求 = qty - cancelledQuantity - refundedQuantity
- `invoicedQuantity` (`int32`): 已开票数量：待结算与已结算发票里关联本行的数量之和
- `cancelledQuantity` (`int32`): 已取消数量（含渠道订单编辑减量）；有效需求 = qty - cancelledQuantity - refundedQuantity
- `demandCapQuantity` (`int32`): 需求上限：运营取消剩余数量后这一行最多还要发的数量，有效需求再取它的较小值；null 表示没有上限
- `bundleSetsPerSalesUnit` (`int32`): 组套每个销售单位的冻结套数
- `bundle` (`boolean`): 是否组套：组套没有自己的仓库商品，发货时按配方拆成组件，不看仓库货号
- `demandCappedAt` (`string (date-time)`): 最近一次取消剩余数量的时间（UTC）
- `demandCappedBy` (`string`): 最近一次取消剩余数量的操作人
- `orderedUomCode` (`string`): 归一化后的下单单位
- `originalUomCode` (`string`): 外部平台原始单位
- `unitPrice` (`number`): 单价
- `unitPriceCurrency` (`string`): 单价币种
- `discountAmount` (`number`): 行项折扣：只含商品折扣；订单 orderDiscountAmount 为空时渠道未区分，原样是渠道给的行折扣
- `taxAmount` (`number`): 行项税额
- `dutyAmount` (`number`): 行级关税总额（币种为订单 currency），参与行总额计算
- `dutyLines` (`map<string, object>[]`): 行级关税明细，包含关税号、HS 编码、原产国、金额及关税自身税明细
- `shippingAmount` (`number`): 行项分摊运费
- `subtotalAmount` (`number`): 行项小计
- `totalAmount` (`number`): 行项金额 = 行项小计 − 行项折扣；税与关税只在订单总额里相加
- `decisionStatus` (`string`): 行级履约准入决策状态：NOT_EVALUATED / READY / HELD / SKIPPED / TERMINATED
- `decisionReasonCodes` (`string[]`): 行级不通过的原因码数组(JSONB)；通过时为 null
- `decisionEvaluatedAt` (`string (date-time)`): 行级最近一次评估时间(UTC)
- `forceReleased` (`boolean`): 行级强制放行标记：TRUE 时履约准入评估对本行忽略行级拒因，直到撤销
- `forceReleasedAt` (`string (date-time)`): 最近一次行级强制放行时间(UTC)；未强制为空
- `forceReleasedReason` (`string`): 行级强制放行原因；撤销后为空
- `dispatchedQuantity` (`int32`): 该行已派/占用额度（dispatched，派单覆盖量、非实发量）= Σ(非 CANCELLED/REJECTED 的 FO 行 quantity)；订单确认即占满。实发量见 FO 行 fulfilledQty / OB shippedQuantity。由 ApplicationService 调用 FulfillmentOrderQueryApi 实时聚合写入
- `substitutions` (`OutboundSubstituteLineView[]`): 替代发货（详情接口回填）：这一行改发了别的商品的（自动分仓用替代商品补，或仓库换了商品），按出库行列出，已取消的出库单不计；没有替代为空列表
- `warehouseSkus` (`string[]`): 仓库 SKU 列表（详情接口回填）：该变体在各仓的货号去重后合并。空列表=主变体存在但无仓库货号映射；字段为 null=未关联主变体（masterVariantId 为空）
- `masterSku` (`string`): OMS 主数据 SKU（详情接口回填）：masterVariantId 对应的主变体 SKU；未关联主变体时为 null
- `channelListingId` (`string (int64)`): 渠道商品刊登 ID（详情接口回填）：即 channel_listing.id，前端据此直接调 catalog 配对端点；listing 不存在时为 null
- `unavailableProduct` (`SalesOrderItemResponse.UnavailableProduct`): 没关联商品的原因（详情接口回填）：OMS 有这件商品，但它是草稿、停用或已归档。已关联的行、OMS 真的没有这件商品、订单已取消或已关闭时为 null
- `extraAttributes` (`map<string, object>`): 扩展属性

#### `SalesOrderItemResponse.UnavailableProduct`
有这件商品，但它现在不能用。
- `masterProductId` (`string (int64)`): OMS 主数据 master_product.id
- `masterVariantId` (`string (int64)`): OMS 主数据 master_variant.id
- `sku` (`string`): OMS SKU
- `status` (`string`): 商品状态：DRAFT 草稿 / INACTIVE 停用 / ARCHIVED 已归档
- `linksWhenEnabled` (`boolean`): 为 true 时，商品启用或恢复后这一行会自动关联；为 false 时只是 SKU 相同、没有映射，可能要人工关联

#### `SalesOrderLabelsRequest`
在销售订单上挂一套面单：面单文件先经 `POST /app-api/v1/files/upload?isNonExpire=true` 逐张上传拿到文件 id。
- `carrierId` (`string (int64)`): 面单所属承运商 id（OMS 承运商主数据），可空
- `serviceName` (`string`): 长度: [0, 128]；运输服务名称，可空，例：USPS Ground Advantage
- `labelFormat*` (`string`): 格式: `PDF_4X6|PDF_4X8|PDF`；面单尺寸：PDF_4X6 热敏 4×6 / PDF_4X8 热敏 4×8 / PDF 信纸
- `labels*` (`SalesOrderLabelsRequest.Label[]`): 每张面单的运单号与文件，一张一个包裹

#### `SalesOrderLabelsRequest.Label`
一张面单。
- `trackingNo*` (`string`): 长度: [0, 128]；面单上的运单号
- `fileId*` (`string (int64)`): 已上传的面单文件 ID（oms_file.id），只收 PDF、不超过 10MB

#### `SalesOrderPreviewResponse`
销售订单创建预检响应（不落库，恒 200 返回，问题全收集不短路）。 形态对齐 catalog 发布预检（`CatalogChannelPublishPreviewResponse`）， 只保留 status / issues 两个维度，不带 source / payload。
- `status` (`string`): 整体状态：READY / WARNING / BLOCKED
- `issues` (`SalesOrderPreviewResponse.Issue[]`): 检查问题列表；为空表示 READY

#### `SalesOrderPreviewResponse.Issue`
检查问题列表；为空表示 READY
- `severity` (`string`): 严重级别：BLOCKER / WARNING
- `code` (`string`): 问题编码（短名）
- `field` (`string`): 字段路径
- `message` (`string`): 问题描述
- `fixHint` (`string`): 修复提示

#### `SalesOrderRefundResponse`
退款单响应（含行明细）。 退款单存在不代表钱已退回：零金额退款单（退货不退钱、订单编辑减量）是常态， 钱是否到账看 `PaymentTransactionResponse` 里 direction=REFUND 的流水。
- `id` (`string (int64)`): 退款单 id（雪花，序列化为字符串）
- `externalId` (`string`): 渠道退款单标识；人工创建时为空
- `refundedAt` (`string (date-time)`): 退款发生时间
- `reasonCode` (`string`): 退款原因：CUSTOMER / DAMAGED / OUT_OF_STOCK / ORDER_EDIT / OTHER；可空
- `note` (`string`): 退款备注；可空
- `currency` (`string`): 退款币种（店家结算币种）
- `totalAmount` (`number`): 本次退款总额，可以为 0
- `subtotalAmount` (`number`): 商品退款额
- `shippingAmount` (`number`): 运费退款额
- `taxAmount` (`number`): 税额退款额
- `adjustmentAmount` (`number`): 人工调整额，可为负
- `buyerCurrency` (`string`): 买家实付币种；可空
- `buyerTotalAmount` (`number`): 买家币种口径的退款总额；与 totalAmount 是同一笔钱的两个口径，禁止相加
- `lines` (`SalesOrderRefundResponse.Line[]`): 退款行明细

#### `SalesOrderRefundResponse.Line`
退款行明细
- `id` (`string (int64)`): 退款行 id（雪花，序列化为字符串）
- `salesOrderItemId` (`string (int64)`): 对应的销售订单行 id；渠道行号未匹配到本地行时为空
- `externalOrderLineId` (`string`): 渠道订单行标识
- `sku` (`string`): 退款时的 SKU 快照
- `quantity` (`int32`): 本次退款数量
- `subtotalAmount` (`number`): 本行退款的商品额
- `taxAmount` (`number`): 本行退款的税额
- `restockType` (`string`): 货是否回库：NO_RESTOCK / RETURN / CANCEL / LEGACY_RESTOCK；可空
- `restockLocationName` (`string`): 回库地点名称快照；可空

#### `SalesOrderResponse`
- `id` (`string (int64)`): 订单 ID
- `version` (`int32`): 订单编辑版本，提交修改时可用于校验预览所依据的订单
- `removalMode` (`string`): 仅业务详情返回。DELETE 逻辑删除，ARCHIVE 归档保留历史，空表示不可运维删除
- `orderNo` (`string`): 订单号
- `externalOrderNo` (`string`): 来源订单号
- `externalOrderId` (`string`): 来源系统内部 ID
- `salesChannelId` (`string (int64)`): 销售渠道 ID（强引用 sales_channel.id；MANUAL 渠道为手动建单）
- `customerId` (`string (int64)`): 客户主数据 ID（弱关联）
- `paymentTermId` (`string (int64)`): 账期 ID（payment_term.id）；为空表示没设
- `paymentTerm` (`SalesOrderResponse.PaymentTerm`): 订单选定时的账期快照，开票按它算到期日；为空表示没设
- `salesRep` (`string`): 销售代表名称快照
- `status` (`string`): 订单状态
- `reviewResult` (`string`): 规则建议：AWAITING_MANUAL 等待人工审核 / SUGGEST_REJECT 建议驳回；NULL 表示无规则建议。仅 PENDING_REVIEW 态展示徽标，人工裁决后保留供对照
- `reviewReason` (`string`): 规则建议原因（命中的规则与详情），待审核页展示
- `reviewVerdict` (`string`): 人工裁决：APPROVED 审核通过 / REJECTED 审核驳回；NULL 表示尚未裁决。重新拉回待审时清空
- `reviewedBy` (`string`): 裁决操作人（登录用户 id；自动重审通过时为触发方标识）
- `reviewedByName` (`string`): 裁决操作人姓名（仅详情接口回填；反查不到为 null，前端回落「手工」）
- `reviewedAt` (`string (date-time)`): 裁决时间（UTC）
- `cancellationStatus` (`string`): 整单取消的下游撤单收口状态：CANCELLING / CANCELLED / PARTIALLY_CANCELLED / CANCEL_FAILED；NULL 表示没有要撤的履约，或早先的手动取消
- `cancellationRetryable` (`boolean`): 整单取消是否可重试（仅详情下发；取消失败 / 部分取消且有撤单结果不明的出库单时为 true）
- `cancellationReleased` (`boolean`): 整单取消没撤回的货里是否有运营决定照常发货的（仅详情下发，取消失败 / 部分取消时才有值）；仓库发完或短装关闭后系统按实发收尾的不算
- `cancellationActionRequired` (`boolean`): 整单取消还要运营处理（仅详情下发，取消失败 / 部分取消时才有值）：有等运营决定的取消请求，或有撤单结果不明、可以再撤的出库单；已按实发收尾、已决定照常发货的为 false
- `warehouseCancelBlockedCount` (`int32`): 名下仓库此刻撤不了的出库单张数（如仓库已拣货），供取消弹窗提醒（仅详情下发，已确认订单才有值）
- `cancelScope` (`string`): 取消范围：CHANNEL_SYNCED 已同步取消渠道订单 / OMS_ONLY 仅取消 OMS（渠道订单仍有效） / CHANNEL_ORIGINATED 渠道先取消；NULL 表示未取消或历史数据
- `statusBeforeCancel` (`string`): 取消前的主状态（与 cancelScope 同写，恢复时清空）；可恢复的单据此决定恢复落点：CONFIRMED 回已确认 / PENDING_REVIEW 回待审核
- `recoverable` (`boolean`): 是否可恢复（仅详情下发；cancelScope=OMS_ONLY 且名下履约单已全部取消、无任何发货时为 true）
- `recoverBlockedReason` (`string`): 不可恢复的原因（recoverable=false 时下发，供前端说明为什么按钮不可用；可恢复时为 NULL）
- `localOverrideScopes` (`string[]`): 本地主张范围：SHIP_TO_ADDRESS / NOTE / TAGS / LINE_SET，这些内容在 OMS 改过且不再接受渠道覆盖
- `channelConflictAt` (`string (date-time)`): 渠道冲突时间：被本地主张锁住的内容渠道那边也改了；NULL 表示无冲突
- `channelConflictScopes` (`string[]`): 发生冲突的范围；除本地主张范围外可含 SHIP_WINDOW 履约冲突
- `financialStatus` (`string`): 支付状态
- `referenceNo` (`string`): 外部参考号
- `purchaseOrderNo` (`string`): 客户采购单号
- `customerCode` (`string`): 客户编码
- `retailerId` (`string (int64)`): 关联零售商 ID；用于按客户协议决定履约确认方式
- `orderType` (`string`): 订单类型
- `priority` (`string`): 订单优先级
- `businessType` (`string`): 业务类型
- `fulfillmentDecisionStatus` (`string`): 履约准入决策状态：NOT_EVALUATED / READY / HELD / TERMINATED
- `fulfillmentDecisionEvaluatedAt` (`string (date-time)`): 履约准入决策最近一次评估时间(UTC)
- `fulfillmentForced` (`boolean`): 强制履约豁免标记：true 表示该单已被强制履约(跳过准入规则)，详情页据此显示撤销入口
- `fulfillmentForcedAt` (`string (date-time)`): 强制履约时间(UTC)
- `fulfillmentForcedReason` (`string`): 强制履约原因(运营可选填)
- `promiseOriginalOnly` (`boolean`): 只用原商品：true 时这张单的所有履约单确认、重新承诺、补欠量都不用替代商品
- `committedAmount` (`number`): 信用占用的承诺货值（订单币种）：各行去重总覆盖量 × 销售行单价
- `commitmentRevision` (`int64 (number | string)`): 整单履约承诺业务修订号；投递重试不增加。
- `demandRevision` (`int64 (number | string)`): 销售需求业务版本，用于提交和决定订单变更时校验基准。
- `firstShippedAt` (`string (date-time)`): 首次发货时间(UTC)；账期从这一刻起算
- `fulfillmentStatus` (`string`): 履约执行状态：NOT_REQUIRED / HELD / PENDING_COMMITMENT / PENDING_FULFILLMENT / ALLOCATED / PARTIALLY_FULFILLED / FULFILLED；直接映射 sales_order.fulfillment_status（由履约侧回推维护），列表与详情均有值
- `invoiceStatus` (`string`): 开票进度：NONE 未开票 / PARTIAL 部分开票 / FULL 已开完 / OVER 多开了；只算待结算与已结算的发票
- `channelSyncStatus` (`string`): 渠道回传状态：SUCCESS / FAILED / NOT_SYNCED；NULL 表示尚无参与回传的发货记录
- `exceptionFlag` (`int32`): 异常旗：1 名下有未清的履约 / 出库异常（口径(d) 上卷 FO / OB），0 或 null 正常。列表行内异常徽标据此渲染
- `exceptionTypes` (`string[]`): 名下未清异常的类型去重集合（归一化筛选桶值，exception_flag=1 时非空）；列表异常徽标显示首个类型名
- `exceptionCount` (`int32`): 名下处于异常的子单数（异常履约单数 + 异常出库单数）；异常徽标悬浮展示
- `pendingActionTypes` (`string[]`): 这张单命中的待办类型（PENDING_REVIEW / ORDER_CHANGE_PENDING / ORDER_CHANGE_DIFFERENCE / FULFILLMENT_EXCEPTION / AWAITING_WAREHOUSE，等仓库处理的同时也算履约异常），按固定顺序返回，无待办时为空数组；列表「待办原因」列直接渲染，不要在前端照订单字段再推一遍。仅列表查询回填
- `buyerName` (`string`): 买家姓名
- `buyerEmail` (`string`): 买家邮箱
- `buyerPhone` (`string`): 买家电话
- `currency` (`string`): 币种 ISO 4217 代码，例：USD。本节其余金额一律是该币种（店家结算币种）口径
- `subtotalAmount` (`number`): 行项小计合计（Σ 行项 数量 × 单价）
- `taxAmount` (`number`): 整单税额
- `discountAmount` (`number`): 折扣合计 = 各行商品折扣 + 订单优惠 + 运费优惠（渠道给出整单折扣时以渠道为准）
- `orderDiscountAmount` (`number`): 订单优惠：作用于整单、不分摊到商品行的折扣，是 discountAmount 的一部分。为空表示渠道未区分
- `shippingDiscountAmount` (`number`): 运费优惠：作用于运费的折扣，是 discountAmount 的一部分；shippingAmount 是折前运费。为空表示渠道未区分
- `discountLines` (`map<string, object>[]`): 折扣名称明细 [{scope,title,code,amount}]，scope 为 PRODUCT / ORDER / SHIPPING；只作展示。为空表示渠道未给出
- `shippingAmount` (`number`): 整单运费
- `totalAmount` (`number`): 订单总额 = 小计 − 折扣 + 税 + 运费 + 关税；taxesIncluded 为 true 时不加税
- `taxesIncluded` (`boolean`): 价格是否已含税：为 true 时单价与运费里已含税，税额只作展示，不计入行总额与订单总额。为空表示渠道未给出，按不含税计算
- `buyerCurrency` (`string`): 买家实付币种 ISO 4217 代码，例：CNY。为空表示渠道未给出，或与 currency 相同
- `buyerTotalAmount` (`number`): 买家实付总额（币种为 buyerCurrency）。与 totalAmount 是同一笔钱的两个币种口径，禁止相加
- `currentTotalAmount` (`number`): 渠道现值总额（退款/订单编辑后的当前口径，币种为 currency）。纯上游事实，与 totalAmount 是不同时点口径，禁止混算。为空表示渠道未给出
- `currentSubtotalAmount` (`number`): 渠道现值小计（币种为 currency）。口径同 currentTotalAmount
- `currentTaxAmount` (`number`): 渠道现值税额（币种为 currency）。口径同 currentTotalAmount
- `currentDiscountAmount` (`number`): 渠道现值折扣额（币种为 currency）。口径同 currentTotalAmount
- `dutyAmount` (`number`): 关税总额（币种为 currency），参与 OMS 订单总额计算
- `receivableAmount` (`number`): 应收金额：开过票的部分按发票，没开票的部分按可开件数和订单价格，再减有效红冲单。待收 = 应收 − 已收 + 已退，负数是多收。还没算过的订单、渠道订单等于 totalAmount
- `refundableAmount` (`number`): 订单上最多还能登记的退款：只算直接登记在订单上的收款和退款，从发票收的钱到红冲单或收款单退。仅详情接口返回
- `paidAmount` (`number`): 累计已收金额（Σ 未作废收款流水）
- `refundedAmount` (`number`): 累计已退金额（Σ 未作废退款流水）
- `totalQuantity` (`int32`): 订单总件数
- `placedAt` (`string (date-time)`): 下单时间(UTC)
- `paidAt` (`string (date-time)`): 支付时间(UTC)
- `confirmedAt` (`string (date-time)`): 确认时间(UTC)
- `cancelledAt` (`string (date-time)`): 取消时间(UTC)
- `closedAt` (`string (date-time)`): 关闭时间(UTC)
- `buyerDataPurgedAt` (`string (date-time)`): 按渠道要求清除买家个人信息的时刻(UTC)；未清除为空
- `archivedAt` (`string (date-time)`): 归档时刻(UTC)，未归档为空；已归档订单只读，只能再逻辑删除
- `tags` (`string`): 标签，逗号分隔字符串
- `extraAttributes` (`map<string, object>`): 渠道补充字段快照
- `createTime` (`string (date-time)`): 记录创建时间
- `updateTime` (`string (date-time)`): 记录最后更新时间
- `items` (`SalesOrderItemResponse[]`): 订单行项
- `addresses` (`SalesOrderAddressResponse[]`): 多地址快照
- `shipping` (`SalesOrderShippingResponse`): 物流快照
- `extension` (`SalesOrderExtensionResponse`): 订单头扩展信息
- `instructions` (`SalesOrderInstructionResponse[]`): 订单指令和备注列表
- `events` (`SalesOrderStatusEventResponse[]`): 状态事件时间线
- `fulfillmentDecisions` (`FulfillmentDecisionView[]`): 本订单名下履约单的履约决策聚合视图（聚合态/选仓决策/出库单/行项）；详情场景填充，列表为 null
- `shipments` (`FulfillmentShipmentView[]`): 本订单名下全部履约台账的发货明细（各次发货 + 渠道同步结果）；详情场景填充，列表为 null

#### `SalesOrderResponse.PaymentTerm`
订单选定时的账期快照，开票按它算到期日；为空表示没设
- `id` (`string (int64)`)
- `code` (`string`)
- `name` (`string`)
- `dueRule` (`string`): 到期规则：DAYS / MONTH_END / NEXT_MONTH_DAY / NONE
- `dueDays` (`int32`): 到期增加的天数
- `dueDayOfMonth` (`int32`): 次月几号到期，NEXT_MONTH_DAY 使用
- `prepayPercent` (`number`): 预付比例百分比

#### `SalesOrderShippingResponse`
物流快照
- `id` (`string (int64)`): 物流快照 ID
- `carrierId` (`string`): 承运商 ID
- `carrierScac` (`string`): 承运商 SCAC 编码
- `carrierName` (`string`): 渠道承运商原文（如 Shopify-UPS）；归一后的 OMS 承运商见 omsCarrier*
- `omsCarrierCode` (`string`): OMS 承运商编码，仅详情接口反查填充，列表为 null
- `omsCarrierNameZh` (`string`): OMS 承运商中文名，仅详情接口反查填充，列表为 null
- `omsCarrierNameEn` (`string`): OMS 承运商英文名，仅详情接口反查填充，列表为 null
- `deliveryService` (`string`): 渠道配送服务原文（如 Shopify shippingLine.code）；归一后的 OMS 档位见 omsDeliveryService*
- `omsDeliveryServiceCode` (`string`): OMS 配送服务档位编码，仅详情接口反查填充，列表为 null
- `omsDeliveryServiceNameZh` (`string`): OMS 配送服务档位中文名，仅详情接口反查填充，列表为 null
- `omsDeliveryServiceNameEn` (`string`): OMS 配送服务档位英文名，仅详情接口反查填充，列表为 null
- `shipMethod` (`string`): 运输方式，例：parcel / ltl
- `freightTerm` (`string`): 运费条款，例：PREPAID / COLLECT / THIRD_PARTY
- `shipmentType` (`string`): 运输类型
- `payAccount` (`string`): 运费付款账号
- `originalCarrier` (`string`): 外部平台原始承运商
- `originalDeliveryService` (`string`): 外部平台原始配送服务
- `originalShipMethod` (`string`): 外部平台原始运输方式
- `originalFreightTerm` (`string`): 外部平台原始运费条款
- `signatureType` (`string`): 签名服务类型
- `labelCode` (`string`): 标签或面单代码
- `shippingAccountNo` (`string`): 物流账号或打单账号
- `shippingLabelChannel` (`string`): 打单渠道或标签来源渠道
- `extraAttributes` (`map<string, object>`): 物流要求扩展属性

#### `SalesOrderStatusEventResponse`
状态事件时间线
- `id` (`string (int64)`): 事件 ID
- `fromStatus` (`string`): 迁移前状态
- `toStatus` (`string`): 迁移后状态（FO/OB 履约链路事件无 SO 状态迁移，为 null）
- `reason` (`string`): 迁移原因
- `operator` (`string`): 操作人
- `operatorName` (`string`): 操作人姓名：operator 是真人用户 id 时反查 IAM 得到，反查不到为 null（前端回落「手工」）
- `operatorEmail` (`string`): 操作人邮箱：与 operatorName 同源，前端挂 hover 提示区分重名；反查不到为 null
- `createTime` (`string (date-time)`): 事件时间
- `eventType` (`string`): 事件类型枚举码，前端 i18n key（CREATED/IMPORTED/CONFIRMED/CANCELLED/CONTENT_UPDATED）
- `changedFields` (`string[]`): 变更字段名列表，仅 CONTENT_UPDATED 写，例 ["shipToCity","items"]
- `changes` (`map<string, object>[]`): 内容变更明细（前后值对比），仅 CONTENT_UPDATED 且新版本事件携带；元素 {path, from, to}，path 为点路径（标量如 buyerName；对象叶级如 shipping.shipMethod；列表按业务键如 addresses.SHIP_TO.shipToCity / items.<sku>.quantity），from/to 为 null 分别表示新增 / 清空
- `exceptionTypes` (`string[]`): 异常类型桶码集合，仅 EXCEPTION_RAISED 且新版本事件携带；前端按码本地化展示，历史事件为空降级只显示「标记异常」
- `commitmentDueAt` (`string`): 履约承诺截止时刻，带 Z 的 UTC ISO 串，仅 COMMITMENT_DUE_SOON / COMMITMENT_OVERDUE 新版本事件携带；前端按账号时区组句，历史事件为空（时刻在 reason 里）
- `changeNo` (`string`): 订单变更单号，仅 ORDER_CHANGE_UPDATED 新版本事件携带，例 SO-20260929-00013-C1
- `changeExecutionStatus` (`string`): 订单变更这一刻的落实状态，仅 ORDER_CHANGE_UPDATED 携带：PROCESSING / APPLIED / DIFFERENCE / RELEASED / SETTLED_BY_SHIPMENT / RESOLVED_OFFLINE 等
- `changeAspects` (`string[]`): 订单变更改了什么，仅 ORDER_CHANGE_UPDATED 新版本事件携带：表头按字段（HEADER.buyerName），地址按类型（ADDRESS.SHIP_TO 收货地址 / ADDRESS.SHIP_TO_CONTACT 收货人联系方式 / ADDRESS.OTHER 账单等其他地址），其余按类别（ADD_LINE / REMOVE_LINE / REPLACE_LINE / REPLACE_INSTRUCTIONS / CANCEL_ORDER）
- `offlineResolutionNote` (`string`): 订单变更标记已线下处理时运营填写的说明，其余为 null
- `relatedOrderType` (`string`): 关联单据类型，FO/OB 履约链路事件填 FULFILLMENT_ORDER / OUTBOUND_ORDER，SO 自身事件为 null
- `relatedOrderNo` (`string`): 关联单据号，FO/OB 履约链路事件填履约单号 / 出库单号，SO 自身事件为 null
- `fulfillmentId` (`string (int64)`): 渠道同步节点对应的履约台账 ID，仅 CHANNEL_SYNCED 携带；同一运单号可对应多条台账（渠道手工标的发货并入仓库发货后两条并存），前端展开面板按它取对应那条
- `sourceDisplayName` (`string`): 来源店铺名：渠道导入/更新类事件（operator 以 plugin: 开头）取订单关联销售渠道的 name，其它事件为 null

#### `SalesOrderTabCountsResponse`
销售订单列表页签计数
- `all` (`string (int64)`): 销售订单列表页签计数
- `pending` (`int64 (number | string)`): 待处理订单数：六类待办的并集，按订单去重
- `draft` (`string (int64)`): 草稿数
- `confirmed` (`string (int64)`): 已确认数
- `closed` (`string (int64)`): 已完成数
- `cancelled` (`string (int64)`): 已取消数

#### `SalesOrderUpdateRequest`
更新销售订单请求。 **PATCH 语义**：本 Request 走 MyBatis-Plus 默认 `FieldStrategy.NOT_NULL` 策略，*null = 不动*，*非 null = 覆盖*。无"显式清空"语义；需要把字段清空走独立端点。 **状态守卫**（由 DomainService 执行）： **DRAFT** —— 全量编辑：所有字段（含渠道 / 客户 / 高级区）按 PATCH 语义生效；**CONFIRMED** —— 字段级守卫：仅允许买家联系信息、收货地址（子集合）、备注（子集合）、 订单行项（子集合）、运费、tags、扩展属性变更；其他字段（渠道 / 客户 / 订单类型 / 币种 / 下单时间 / 外部单号 / 参考号 / 采购单号 / 优先级 / 业务类型 / 支付状态等）**无论 PATCH 入参是否为 null**， 一律由 DomainService 静默覆盖回 existing 值（前端误传不生效）。改动会通过 CONTENT_UPDATED 状态事件联动到下游履约单（applyDiff 自动同步 5 种 changeType）；其他状态（PLANNED / SHIPPED / CANCELLED / CLOSED 等）一律拒绝 **子集合特例**：`#items` / `#addresses` / `#instructions` 走"删旧+插新"全量替换语义——不是 PATCH。调用方必须把每次想要的最终状态完整传入， 传空数组等价于"清空该子表"；传 null 等价于"不传"，行为见 SalesOrderRepository.update 注释。
- `expectedVersion` (`int32`): 范围: >= 0；读取订单详情时的版本号；传入可拒绝基于过期详情的编辑
- `buyerName` (`string`): 买家姓名
- `buyerEmail` (`string`): 买家邮箱
- `buyerPhone` (`string`): 买家电话
- `customerCode` (`string`): 客户编码
- `customerId` (`string (int64)`): 客户 ID（DRAFT 状态可改；CONFIRMED 后字段守卫拦截）
- `paymentTermId` (`string (int64)`): 账期 ID（payment_term.id）。null = 沿用原值（已发布的命令行改单不带这个字段），清空传 noPaymentTerm=true； 草稿与已确认订单都可改。
- `noPaymentTerm` (`boolean`): When true, clears the existing payment term; when omitted or false, preserves it. Ignored when paymentTermId is supplied.
- `salesRep` (`string`): 长度: [0, 128]；Sales representative name snapshot; editable in DRAFT and CONFIRMED. Omit (null) to preserve existing value, or pass a blank string to clear.
- `salesChannelId` (`string (int64)`): 销售渠道 ID（DRAFT 状态可改；CONFIRMED 后字段守卫拦截）
- `referenceNo` (`string`): 参考号
- `purchaseOrderNo` (`string`): 采购单号
- `orderType` (`string`): 订单类型
- `priority` (`string`): 优先级：NORMAL / HIGH / URGENT
- `businessType` (`string`): 业务类型：B2B / B2C / D2C
- `currency` (`string`): 币种
- `shippingAmount` (`number`): 范围: >= 0；运费
- `orderDiscountAmount` (`number`): 范围: >= 0；订单优惠：作用于整单、不分摊到商品行的折扣，计入折扣合计。未传沿用原值
- `shippingDiscountAmount` (`number`): 范围: >= 0；运费优惠：作用于运费的折扣，计入折扣合计；运费仍填折前金额。未传沿用原值
- `placedAt` (`string (date-time)`): 下单时间
- `note` (`string`): 订单备注（GENERAL_NOTE 简化入口）
- `tags` (`string`): 标签（逗号分隔）
- `extraAttributes` (`map<string, object>`): 扩展属性
- `addresses` (`SalesOrderAddressRequest[]`): 地址列表（addressType=SHIP_TO 必含）
- `clearBillTo` (`boolean`): When true, explicitly removes the existing BILL_TO address; when omitted or false, preserves any existing BILL_TO address if not supplied in addresses.
- `instructions` (`SalesOrderInstructionRequest[]`): 指令列表
- `items*` (`SalesOrderItemRequest[]`): 订单行项
