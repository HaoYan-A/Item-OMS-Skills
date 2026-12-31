# 售后单（仅退款、退货退款与仅退货）

> 涵盖：售后单草稿预检、建单、审批、取消、重生成退货入库单与红冲衔接。共 **15** 个端点、**19** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **AfterSalesOrder 售后单**（15）
  - `GET /app-api/v1/after-sales-orders` — 售后单分页列表：按售后单号、订单号、客户名搜索（多个词可重复传或用逗号分隔，任一命中），按状态、类型、订单筛选，新建的在前
  - `POST /app-api/v1/after-sales-orders` — 新建草稿：退货退款的退款金额由后端按数量算，仅退款按填的；退货类按建议定退回商品
  - `GET /app-api/v1/after-sales-orders/{id}` — 售后单详情：明细、退回商品与已退回、退货入库单、能做的动作
  - `PUT /app-api/v1/after-sales-orders/{id}` — 修改草稿（含驳回回来的），整体替换明细与退回商品
  - `POST /app-api/v1/after-sales-orders/{id}/approve` — 审批通过：退货类先解析退回商品并预检退货仓库，通过后改处理中、生成退货入库单推给仓库
  - `POST /app-api/v1/after-sales-orders/{id}/cancel` — 取消，必填原因：处理中的只在确定仓库不会再收这张退货时能取消，要撤的退货入库单先撤
  - `POST /app-api/v1/after-sales-orders/{id}/reject` — 驳回到草稿，必填原因
  - `POST /app-api/v1/after-sales-orders/{id}/return-inbound/reassign` — 售后单改退货仓
  - `POST /app-api/v1/after-sales-orders/{id}/return-inbound/regenerate` — 重新生成退货入库单：当前没有有效退货入库单时可用；按凭证号找到没取消的就认领，已取消的换新凭证号
  - `POST /app-api/v1/after-sales-orders/{id}/submit` — 提交审批：按当前订单重新校验额度和金额
  - `GET /app-api/v1/after-sales-orders/{id}/timeline` — 操作记录，按发生时刻升序
  - `POST /app-api/v1/after-sales-orders/{id}/withdraw` — 撤回到草稿
  - `GET /app-api/v1/after-sales-orders/by-sales-order/{salesOrderId}` — 订单的全部售后单（含已取消的），新建的在前
  - `GET /app-api/v1/after-sales-orders/draft` — 新建 / 编辑页数据：订单、能不能建与原因、默认退货仓库，每个订单行的已发货、可退货数量、可退金额、金额组成、退回商品建议；按订单 id 或订单号，编辑时带售后单 id（额度不算它自己）
  - `GET /app-api/v1/after-sales-orders/tab-counts` — 列表页签计数：总数和各状态张数，带和列表一样的类型、关键词、订单条件

## 接口详情

### AfterSalesOrder 售后单

#### `GET /app-api/v1/after-sales-orders` — 售后单分页列表：按售后单号、订单号、客户名搜索（多个词可重复传或用逗号分隔，任一命中），按状态、类型、订单筛选，新建的在前
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string[]`): repeat-key
  - `statuses` (`string[]`): repeat-key
  - `type` (`string`)
  - `salesOrderId` (`string (int64)`)
- **Response** (`RespData.data`): `RespPage<AfterSalesOrderResult>`

#### `POST /app-api/v1/after-sales-orders` — 新建草稿：退货退款的退款金额由后端按数量算，仅退款按填的；退货类按建议定退回商品
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Body** (`application/json`, 必填): `AfterSalesOrderCreateRequest`
- **Response** (`RespData.data`): `AfterSalesOrderResult`

#### `GET /app-api/v1/after-sales-orders/{id}` — 售后单详情：明细、退回商品与已退回、退货入库单、能做的动作
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `AfterSalesOrderDetailResult`

#### `PUT /app-api/v1/after-sales-orders/{id}` — 修改草稿（含驳回回来的），整体替换明细与退回商品
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `AfterSalesOrderUpdateRequest`
- **Response** (`RespData.data`): `AfterSalesOrderResult`

#### `POST /app-api/v1/after-sales-orders/{id}/approve` — 审批通过：退货类先解析退回商品并预检退货仓库，通过后改处理中、生成退货入库单推给仓库
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `AfterSalesVersionRequest`
- **Response** (`RespData.data`): `AfterSalesOrderResult`

#### `POST /app-api/v1/after-sales-orders/{id}/cancel` — 取消，必填原因：处理中的只在确定仓库不会再收这张退货时能取消，要撤的退货入库单先撤
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `AfterSalesReasonRequest`
- **Response** (`RespData.data`): `AfterSalesOrderResult`

#### `POST /app-api/v1/after-sales-orders/{id}/reject` — 驳回到草稿，必填原因
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `AfterSalesReasonRequest`
- **Response** (`RespData.data`): `AfterSalesOrderResult`

#### `POST /app-api/v1/after-sales-orders/{id}/return-inbound/reassign` — 售后单改退货仓
> 退货入库单换到新仓，售后单上的退货仓跟着改
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `InboundReassignFromSourceRequest`（见 `common-schemas.md`）
- **Response** (`RespData.data`): `InboundReassignCreateResponse`（见 `common-schemas.md`）

#### `POST /app-api/v1/after-sales-orders/{id}/return-inbound/regenerate` — 重新生成退货入库单：当前没有有效退货入库单时可用；按凭证号找到没取消的就认领，已取消的换新凭证号
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `AfterSalesVersionRequest`
- **Response** (`RespData.data`): `AfterSalesOrderResult`

#### `POST /app-api/v1/after-sales-orders/{id}/submit` — 提交审批：按当前订单重新校验额度和金额
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `AfterSalesVersionRequest`
- **Response** (`RespData.data`): `AfterSalesOrderResult`

#### `GET /app-api/v1/after-sales-orders/{id}/timeline` — 操作记录，按发生时刻升序
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `AfterSalesTimelineResult[]`

#### `POST /app-api/v1/after-sales-orders/{id}/withdraw` — 撤回到草稿
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `AfterSalesVersionRequest`
- **Response** (`RespData.data`): `AfterSalesOrderResult`

#### `GET /app-api/v1/after-sales-orders/by-sales-order/{salesOrderId}` — 订单的全部售后单（含已取消的），新建的在前
- **Path 参数**: `salesOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `AfterSalesOrderResult[]`

#### `GET /app-api/v1/after-sales-orders/draft` — 新建 / 编辑页数据：订单、能不能建与原因、默认退货仓库，每个订单行的已发货、可退货数量、可退金额、金额组成、退回商品建议；按订单 id 或订单号，编辑时带售后单 id（额度不算它自己）
- **Query 参数**:
  - `salesOrderId` (`string (int64)`)
  - `salesOrderNo` (`string`)
  - `afterSalesOrderId` (`string (int64)`)
- **Response** (`RespData.data`): `AfterSalesDraftResult`

#### `GET /app-api/v1/after-sales-orders/tab-counts` — 列表页签计数：总数和各状态张数，带和列表一样的类型、关键词、订单条件
- **Query 参数**:
  - `keyword` (`string[]`): repeat-key
  - `type` (`string`)
  - `salesOrderId` (`string (int64)`)
- **Response** (`RespData.data`): `AfterSalesTabCountsResult`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `AfterSalesDraftResult`
新建 / 编辑页数据（方案第 6.1 节）：订单、能不能建、默认退货仓库，每个订单行的额度、金额组成与退回商品建议。 前端用这些精确组成算默认退款金额、带默认退回数量，保存时以后端为准。
- `salesOrderId` (`string (int64)`)
- `salesOrderNo` (`string`)
- `salesOrderStatus` (`string`)
- `channelName` (`string`)
- `customerId` (`string (int64)`)
- `customerName` (`string`)
- `buyerName` (`string`)
- `currency` (`string`)
- `taxesIncluded` (`boolean`)
- `creatable` (`boolean`): 能新建售后单（编辑已有售后单时恒为 true，已有的单不再看订单状态和归档）
- `blockReason` (`string`): 不能新建的原因（按读取者语言翻译）
- `defaultReturnLocationId` (`string (int64)`): 默认退货仓库：最近一次有效发货的仓库，它不能收退货时为空
- `defaultReturnLocationName` (`string`)
- `lines` (`AfterSalesDraftResult.Line[]`)

#### `AfterSalesDraftResult.Line`
一个订单行。
- `salesOrderItemId` (`string (int64)`)
- `lineNo` (`int32`)
- `masterVariantId` (`string (int64)`)
- `sku` (`string`)
- `productName` (`string`)
- `variantName` (`string`)
- `imageUrl` (`string`)
- `uomCode` (`string`): 下单单位，为空时已换成商品基准单位
- `orderedQuantity` (`int32`)
- `unitPrice` (`number`)
- `discountAmount` (`number`)
- `taxAmount` (`number`)
- `orderDiscountShare` (`number`): 分到这一行的订单优惠
- `lineAmount` (`number`): 整行金额精确值（未舍入）
- `shippedQuantity` (`int32`): 已发货（履约口径）
- `shippedAmount` (`number`): 已发货部分的金额
- `returnableQuantity` (`int32`): 可退货数量（不算正在编辑的这张）
- `otherReturnRefundQuantity` (`int32`): 其他退货退款已占的数量（算累计切片用）
- `refundableAmount` (`number`): 可退金额（不算正在编辑的这张）
- `returnable` (`boolean`): 能选退货类
- `notReturnableReason` (`string`): 不能选退货类的原因（按读取者语言翻译）
- `bundle` (`boolean`)
- `expanded` (`boolean`): 退回商品要展开由人确认（组套行、发过替代品的行）
- `substituted` (`boolean`): 发过替代品
- `returnSuggestions` (`AfterSalesDraftResult.Suggestion[]`)

#### `AfterSalesDraftResult.Suggestion`
退回商品建议。
- `role` (`string`): ORIGINAL 订单行商品 / COMPONENT 组套组件 / SUBSTITUTE 替代品
- `masterVariantId` (`string (int64)`)
- `sku` (`string`)
- `productName` (`string`)
- `variantName` (`string`)
- `uomCode` (`string`)
- `perSalesUnit` (`int32`): 每个销售单位退回多少；替代品为空，默认退 0
- `substitutedForSku` (`string`)

#### `AfterSalesLineRequest`
一行售后明细。
- `salesOrderItemId*` (`string (int64)`): 订单行
- `quantity*` (`int32`): 范围: >= 1；售后数量（销售单位），正整数；写成小数直接报错，不截断
- `refundAmount` (`number`): 退款金额：只有仅退款用（大于 0、最多两位小数），其他类型忽略、由后端算
- `returnItems` (`AfterSalesLineRequest.ReturnItem[]`): 退回商品：只有退货类、且这一行要展开确认（组套、发过替代品）时用；为空按建议带默认数量

#### `AfterSalesLineRequest.ReturnItem`
一条退回商品。
- `masterVariantId*` (`string (int64)`): 商品，要是这一行的建议商品之一
- `uomCode*` (`string`): 长度: [0, 64]；OMS 单位，要和建议一致
- `quantity*` (`int32`): 范围: >= 0；退回数量，非负整数；0 表示不退这件

#### `AfterSalesOrderCreateRequest`
新建售后单草稿。
- `salesOrderId*` (`string (int64)`): 关联订单（手工 / B2B 订单）
- `type*` (`string`): 长度: [0, 32]；REFUND_ONLY 仅退款 / RETURN_AND_REFUND 退货退款 / RETURN_ONLY 仅退货
- `customerId` (`string (int64)`): 客户：订单挂了客户的不用传；订单没挂客户时退款类必填
- `returnLocationId` (`string (int64)`): 退货仓库：退货类必填
- `reason*` (`string`): 长度: [0, 500]
- `note` (`string`): 长度: [0, 1000]
- `lines*` (`AfterSalesLineRequest[]`)

#### `AfterSalesOrderDetailResult`
售后单详情：单头、明细与退回商品（带已退回）、下游退货入库单、按状态能做的动作。
- `id` (`string (int64)`)
- `version` (`int32`)
- `afterSalesNo` (`string`)
- `salesOrderId` (`string (int64)`)
- `salesOrderNo` (`string`)
- `customerId` (`string (int64)`)
- `customerName` (`string`)
- `type` (`string`)
- `status` (`string`)
- `reason` (`string`)
- `note` (`string`)
- `currency` (`string`)
- `taxesIncluded` (`boolean`)
- `refundAmount` (`number`)
- `returnLocationId` (`string (int64)`)
- `returnLocationName` (`string`)
- `returnAttempt` (`int32`)
- `returnReferenceNo` (`string`)
- `returnError` (`string`): 建退货入库单失败的原因（按读取者语言翻译），没失败为空
- `returnInbound` (`AfterSalesOrderDetailResult.InboundRef`): 当前退货入库单，没生成为空
- `creditNoteId` (`string (int64)`): 当前有效红冲单，没有为空（状态由前端查红冲单接口）
- `creditNoteNo` (`string`)
- `previousInbounds` (`AfterSalesOrderDetailResult.InboundRef[]`): 之前生成过、已被取消替换的退货入库单
- `staleReceipts` (`AfterSalesOrderDetailResult.StaleReceipt[]`): 之前那些入库单上迟到的收货（不算进已退回，单独提示）
- `submittedAt` (`string (date-time)`)
- `submittedBy` (`string`)
- `approvedAt` (`string (date-time)`)
- `approvedBy` (`string`)
- `lastRejectReason` (`string`)
- `completedAt` (`string (date-time)`)
- `cancelledAt` (`string (date-time)`)
- `cancelReason` (`string`)
- `creator` (`string`)
- `createTime` (`string (date-time)`)
- `updateTime` (`string (date-time)`)
- `lines` (`AfterSalesOrderDetailResult.Line[]`)
- `actions` (`AfterSalesOrderDetailResult.Actions`)

#### `AfterSalesOrderDetailResult.Actions`
按状态能做的动作。
- `edit` (`boolean`)
- `submit` (`boolean`)
- `withdraw` (`boolean`)
- `approve` (`boolean`)
- `reject` (`boolean`)
- `cancel` (`boolean`)
- `cancelBlockedReason` (`string`): 处理中但现在不能取消的原因（按读取者语言翻译）；能取消或不是处理中为空
- `regenerate` (`boolean`)
- `generateCreditNote` (`boolean`): 退款类、处理中、没有有效红冲单：可以在红冲单接口手动生成

#### `AfterSalesOrderDetailResult.InboundRef`
退货入库单。
- `id` (`string (int64)`)
- `orderNo` (`string`)
- `referenceNo` (`string`)
- `status` (`string`)
- `exceptionType` (`string`): 当前挂着的异常（REJECTED 下发被拒 / FAILED 下发失败 / CONFIRM_WRITEBACK_FAILED 回写失败等），没有为空
- `archived` (`boolean`): 已归档，详情只读
- `removed` (`boolean`): 已从归档删除，只显示单号
- `reassigning` (`boolean`): 正在换仓，或换到一半停住了；这时已取消也不代表退货不收了

#### `AfterSalesOrderDetailResult.Line`
- `id` (`string (int64)`)
- `lineNo` (`int32`)
- `salesOrderItemId` (`string (int64)`)
- `masterVariantId` (`string (int64)`)
- `sku` (`string`)
- `productName` (`string`)
- `variantName` (`string`)
- `uomCode` (`string`)
- `quantity` (`int32`)
- `unitPrice` (`number`)
- `refundAmount` (`number`)
- `returnItems` (`AfterSalesOrderDetailResult.ReturnItem[]`)

#### `AfterSalesOrderDetailResult.Received`
一笔已退回。
- `uomCode` (`string`): 实收单位（为空用预收单位）
- `quantity` (`number`)
- `unitDiffers` (`boolean`): 实收单位和预收的仓库单位不同

#### `AfterSalesOrderDetailResult.ReturnItem`
退回商品。
- `id` (`string (int64)`)
- `itemRole` (`string`)
- `substitutedForSku` (`string`)
- `masterVariantId` (`string (int64)`)
- `sku` (`string`)
- `productName` (`string`)
- `variantName` (`string`)
- `uomCode` (`string`)
- `quantity` (`int32`)
- `warehouseSku` (`string`)
- `externalItemId` (`string`)
- `warehouseUomCode` (`string`)
- `received` (`AfterSalesOrderDetailResult.Received[]`): 已退回：当前退货入库单上这一条的实收，按实收单位分开、数量原样

#### `AfterSalesOrderDetailResult.StaleReceipt`
旧入库单上迟到的收货。
- `inboundOrderNo` (`string`)
- `sku` (`string`)
- `uomCode` (`string`)
- `quantity` (`number`)

#### `AfterSalesOrderResult`
售后单列表行（列表页、订单详情的售后单卡片）。
- `id` (`string (int64)`)
- `version` (`int32`)
- `afterSalesNo` (`string`)
- `salesOrderId` (`string (int64)`)
- `salesOrderNo` (`string`)
- `customerId` (`string (int64)`)
- `customerName` (`string`)
- `type` (`string`)
- `status` (`string`)
- `rejected` (`boolean`): 驳回过、还没重新提交的草稿（列表打「已驳回」标记）
- `lastRejectReason` (`string`)
- `currency` (`string`)
- `refundAmount` (`number`): 退款合计；仅退货为 0
- `returnLocationId` (`string (int64)`)
- `returnLocationName` (`string`)
- `inboundOrderId` (`string (int64)`): 当前退货入库单，没生成为空
- `inboundOrderNo` (`string`)
- `inboundStatus` (`string`)
- `createTime` (`string (date-time)`)

#### `AfterSalesOrderUpdateRequest`
修改售后单草稿（整体替换）：字段含义同新建，不能换订单。
- `version*` (`int32`): 页面上的版本号，和当前不一致就拦
- `type*` (`string`): 长度: [0, 32]
- `customerId` (`string (int64)`)
- `returnLocationId` (`string (int64)`)
- `reason*` (`string`): 长度: [0, 500]
- `note` (`string`): 长度: [0, 1000]
- `lines*` (`AfterSalesLineRequest[]`)

#### `AfterSalesReasonRequest`
驳回、取消：都必填原因。
- `version*` (`int32`): 页面上的版本号，和当前不一致就拦
- `reason*` (`string`): 长度: [0, 500]；原因（原文展示）

#### `AfterSalesTabCountsResult`
列表页签计数原料：总数和各状态张数，页签数字由前端按页签自己的状态集合折叠。
- `total` (`int64 (number | string)`): 符合条件的总张数（不分状态）
- `byStatus` (`map<string, int64 (number | string)>`): 各状态张数；一张都没有的状态不出现

#### `AfterSalesTimelineResult`
售后单操作记录一条。
- `id` (`string (int64)`)
- `action` (`string`)
- `summary` (`string`): 用户填的原因（驳回、取消）原文；系统生成的原因已按读取者语言翻译
- `detail` (`map<string, object>`)
- `actorType` (`string`)
- `actor` (`string`)
- `actorName` (`string`): 操作人姓名：真人用户反查得到，反查不到为空（前端显示「系统」或原值）
- `actorEmail` (`string`): 操作人邮箱
- `occurredAt` (`string (date-time)`)

#### `AfterSalesVersionRequest`
提交、撤回、审批、重新生成退货入库单。
- `version*` (`int32`): 页面上的版本号，和当前不一致就拦（防止批到别人刚改过的内容）
