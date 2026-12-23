# 独立运单、面单、物流追踪与报关单

> 涵盖：独立运单、直连面单与渠道/OMS 面单、物流轨迹、进口运单、报关单、运输概览。共 **37** 个端点、**65** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **CustomsDeclaration 报关单**（3）
  - `GET /app-api/v1/customs-declarations` — 分页查询报关单
  - `GET /app-api/v1/customs-declarations/{id}` — 报关单详情
  - `GET /app-api/v1/customs-declarations/by-import-shipment/{importShipmentId}` — 挂着某票进口运单的报关单
- **ImportShipment 进口运单**（2）
  - `GET /app-api/v1/import-shipments` — 分页查询进口运单
  - `GET /app-api/v1/import-shipments/{id}` — 进口运单详情
- **ShippingDashboard 运输概览**（1）
  - `GET /app-api/v1/shipping-dashboard/overview` — 运输概览（期间发运 / 签收 / 运输时长 + 承运商对比 + 每日发运量 + 未处理异常）
- **ShippingOrder 渠道面单**（6）
  - `GET /app-api/v1/shipping-orders/channel-label/services` — 按销售渠道取获取面单可选的承运商与服务
  - `POST /app-api/v1/shipping-orders/outbound/{outboundOrderId}/channel-label` — 在销售渠道为出库单获取面单
  - `GET /app-api/v1/shipping-orders/outbound/{outboundOrderId}/channel-label/prefill` — 获取面单弹窗的预填
  - `POST /app-api/v1/shipping-orders/outbound/{outboundOrderId}/channel-label/retry` — 重试等面单的出库单
  - `GET /app-api/v1/shipping-orders/outbound/{outboundOrderId}/channel-label/services` — 获取面单可选的承运商与服务
  - `POST /app-api/v1/shipping-orders/outbound/{outboundOrderId}/channel-label/void` — 作废出库单上的渠道面单
- **ShippingOrder 运单**（14）
  - `GET /app-api/v1/shipping-orders` — 分页查询运单
  - `POST /app-api/v1/shipping-orders` — 手动创建运单
  - `GET /app-api/v1/shipping-orders/{id}` — 获取运单详情
  - `PUT /app-api/v1/shipping-orders/{id}` — 编辑运单
  - `POST /app-api/v1/shipping-orders/{id}/cancel` — 取消运单
  - `POST /app-api/v1/shipping-orders/{id}/deliver` — 标记运单已送达
  - `POST /app-api/v1/shipping-orders/{id}/mark-exception` — 标记运单异常
  - `POST /app-api/v1/shipping-orders/{id}/ship` — 标记运单已发运
  - `POST /app-api/v1/shipping-orders/{id}/start-transit` — 标记运单进入在途
  - `GET /app-api/v1/shipping-orders/by-outbound` — 按出库单号取运单（逗号分隔多个），供出库单详情的运单区块
  - `GET /app-api/v1/shipping-orders/by-sales-order` — 按销售订单取运单，供销售订单详情的运单区块
  - `POST /app-api/v1/shipping-orders/from-outbound/{outboundOrderId}` — 从出库单建运单；这张出库单已挂着没取消的运单时直接返回它
  - `GET /app-api/v1/shipping-orders/label-todos` — 销售订单的出库单（含已取消的）名下挂着面单待办的运单，供销售订单问题提醒
  - `GET /app-api/v1/shipping-orders/tab-counts` — 列表页签计数（一次返回各状态分布）
- **ShippingOrder OMS 物流面单**（1）
  - `POST /app-api/v1/shipping-orders/outbound/{outboundOrderId}/logistics-label/manual-quote` — 询价购买前备好运单
- **ShippingOrderLabel 运单面单**（8）
  - `POST /app-api/v1/shipping-orders/{id}/label` — 按报价购买面单；失败后用同一报价再调即重试
  - `POST /app-api/v1/shipping-orders/{id}/label/purchase-verified` — 核实那次没定论的购买
  - `POST /app-api/v1/shipping-orders/{id}/label/push` — 重新把面单推给仓库（推送失败后用），在后台执行
  - `POST /app-api/v1/shipping-orders/{id}/label/upload` — 手动上传在别处买好的面单（PDF），每个包裹一张
  - `POST /app-api/v1/shipping-orders/{id}/label/void` — 作废面单
  - `POST /app-api/v1/shipping-orders/{id}/label/void-locally` — 本地标记面单已作废（连接已作废不了时用，不通知承运商）
  - `POST /app-api/v1/shipping-orders/{id}/quotes` — 向物流连接询价，开新的一轮
  - `GET /app-api/v1/shipping-orders/{id}/quotes/latest` — 取最新一轮报价
- **ShippingOrderTracking 运单轨迹**（2）
  - `POST /app-api/v1/shipping-orders/{id}/tracking/refresh` — 请插件立即查一次这张单的轨迹；插件还不支持时由 OMS 同步拉一次
  - `POST /app-api/v1/shipping-orders/{id}/tracking/resume` — 请插件重新开始跟踪这张已停止跟踪的单

## 接口详情

### CustomsDeclaration 报关单

#### `GET /app-api/v1/customs-declarations` — 分页查询报关单
> keyword 模糊匹配报关单号 / 主提单号 / 分提单号 / 客户参考号 / 进口商名称，多个词可重复传或用逗号分隔，任一命中即返回；transportMode 多选用逗号分隔；dateFrom / dateTo 按申报日期筛，两端都含
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string[]`): repeat-key
  - `transportMode` (`string`)
  - `dateFrom` (`string (date)`)
  - `dateTo` (`string (date)`)
- **Response** (`RespData.data`): `RespPage<CustomsDeclarationListResult>`

#### `GET /app-api/v1/customs-declarations/{id}` — 报关单详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CustomsDeclarationDetailResult`

#### `GET /app-api/v1/customs-declarations/by-import-shipment/{importShipmentId}` — 挂着某票进口运单的报关单
> 不是进口运单返回空列表
- **Path 参数**: `importShipmentId*` (`string (int64)`)
- **Response** (`RespData.data`): `CustomsDeclarationListResult[]`

### ImportShipment 进口运单

#### `GET /app-api/v1/import-shipments` — 分页查询进口运单
> keyword 模糊匹配运单号 / 分提单号 / 主提单号 / 柜号，多个词可重复传或用逗号分隔，任一命中即返回；status 多选用逗号分隔；etaFrom / etaTo 按卸货港到港时间（有预计用预计，否则用计划）筛，两端都含
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string[]`): repeat-key
  - `status` (`string`)
  - `etaFrom` (`string (date-time)`)
  - `etaTo` (`string (date-time)`)
- **Response** (`RespData.data`): `RespPage<ImportShipmentListResult>`

#### `GET /app-api/v1/import-shipments/{id}` — 进口运单详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `ImportShipmentDetailResult`

### ShippingDashboard 运输概览

#### `GET /app-api/v1/shipping-dashboard/overview` — 运输概览（期间发运 / 签收 / 运输时长 + 承运商对比 + 每日发运量 + 未处理异常）
- **Query 参数**:
  - `rangeType` (`string`)
  - `from` (`string`)
  - `to` (`string`)
  - `tz` (`string`)
- **Response** (`RespData.data`): `ShippingDashboardResult`

### ShippingOrder 渠道面单

#### `GET /app-api/v1/shipping-orders/channel-label/services` — 按销售渠道取获取面单可选的承运商与服务
> 这家店通用的清单，不带买家所选；渠道不提供清单或调用失败时返回空，由商户手填代码
- **Query 参数**: `salesChannelId*` (`string (int64)`)
- **Response** (`RespData.data`): `ChannelLabelServiceOptionResult[]`

#### `POST /app-api/v1/shipping-orders/outbound/{outboundOrderId}/channel-label` — 在销售渠道为出库单获取面单
> 买面单即在渠道发货；不通知买家。结果未确认时用同一次获取重试续上，不会重复购买；出库单在等面单的，买到后立即下发仓库
- **Path 参数**: `outboundOrderId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `AcquireChannelLabelRequest`
- **Response** (`RespData.data`): `ChannelLabelAcquireResult`

#### `GET /app-api/v1/shipping-orders/outbound/{outboundOrderId}/channel-label/prefill` — 获取面单弹窗的预填
> 能否获取（不能时给原因码），以及按主数据预填的总重量与箱子尺寸
- **Path 参数**: `outboundOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `ChannelLabelPrefillResult`

#### `POST /app-api/v1/shipping-orders/outbound/{outboundOrderId}/channel-label/retry` — 重试等面单的出库单
> 先按当前启用的面单规则重新匹配，方案变了就换上新的，再按方案买一次面单；重新匹配成仓库出面单的不等面单直接下发。合并主单、独立出库单、没记录面单方式的存量单按原方案重试。获取在后台执行，结果在订单页提醒与出库单上更新。出库单已不在等面单、被人工挂起、已有面单或获取结果未定时报错；之前那次购买被中断的要传 purchaseVerified
- **Path 参数**: `outboundOrderId*` (`string (int64)`)
- **Body** (`application/json`, 可选): `RetryOutboundLabelRequest`
- **Response** (`RespData.data`): `OutboundLabelRetryResult`

#### `GET /app-api/v1/shipping-orders/outbound/{outboundOrderId}/channel-label/services` — 获取面单可选的承运商与服务
> 由销售渠道的插件给出，带出买家下单时选的那一项；渠道不提供清单或调用失败时返回空，由商户手填代码
- **Path 参数**: `outboundOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `ChannelLabelServiceOptionResult[]`

#### `POST /app-api/v1/shipping-orders/outbound/{outboundOrderId}/channel-label/void` — 作废出库单上的渠道面单
> 渠道支持时先向渠道作废，否则只在 OMS 移除并提示到渠道后台处理；获取结果未确认的，放弃这次获取
- **Path 参数**: `outboundOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `ShippingLabelVoidResult`

### ShippingOrder 运单

#### `GET /app-api/v1/shipping-orders` — 分页查询运单
> keyword 模糊匹配运单号 / 跟踪号 / 提单号 / 主提单号 / PRO 号 / 收件方，多个词可重复传或用逗号分隔，任一命中即返回，最多 200 个
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string[]`): repeat-key
  - `status` (`string`)
  - `businessType` (`string`)
  - `shipMethod` (`string`)
  - `carrierKeyword` (`string`)
  - `carrierIds` (`string`)
  - `labelStatus` (`string`)
  - `hasException` (`boolean`)
  - `trackingStatus` (`string`)
  - `createTimeStart` (`string (date-time)`)
  - `createTimeEnd` (`string (date-time)`)
- **Response** (`RespData.data`): `RespPage<ShippingOrderListResult>`

#### `POST /app-api/v1/shipping-orders` — 手动创建运单
- **Body** (`application/json`, 必填): `ShippingOrderCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/shipping-orders/{id}` — 获取运单详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `ShippingOrderDetailResult`

#### `PUT /app-api/v1/shipping-orders/{id}` — 编辑运单
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `ShippingOrderUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/shipping-orders/{id}/cancel` — 取消运单
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CancelShippingOrderRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/shipping-orders/{id}/deliver` — 标记运单已送达
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/shipping-orders/{id}/mark-exception` — 标记运单异常
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `MarkShippingOrderExceptionRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/shipping-orders/{id}/ship` — 标记运单已发运
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `ShipShippingOrderRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/shipping-orders/{id}/start-transit` — 标记运单进入在途
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/shipping-orders/by-outbound` — 按出库单号取运单（逗号分隔多个），供出库单详情的运单区块
- **Query 参数**: `outboundOrderNos*` (`string`)
- **Response** (`RespData.data`): `ShippingOrderListResult[]`

#### `GET /app-api/v1/shipping-orders/by-sales-order` — 按销售订单取运单，供销售订单详情的运单区块
> 经销售订单的出库单找到的运单，加上插件登记时关联到它的渠道订单的运单
- **Query 参数**: `salesOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `ShippingOrderListResult[]`

#### `POST /app-api/v1/shipping-orders/from-outbound/{outboundOrderId}` — 从出库单建运单；这张出库单已挂着没取消的运单时直接返回它
- **Path 参数**: `outboundOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/shipping-orders/label-todos` — 销售订单的出库单（含已取消的）名下挂着面单待办的运单，供销售订单问题提醒
> 待办：VOID_FAILED 出库单取消后面单没能作废 / PURCHASE_UNVERIFIED 取消前那次购买的结果核不清
- **Query 参数**: `salesOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `ShippingLabelTodoResult[]`

#### `GET /app-api/v1/shipping-orders/tab-counts` — 列表页签计数（一次返回各状态分布）
- **Response** (`RespData.data`): `ShippingOrderTabCountsResult`

### ShippingOrder OMS 物流面单

#### `POST /app-api/v1/shipping-orders/outbound/{outboundOrderId}/logistics-label/manual-quote` — 询价购买前备好运单
> 没有运单就从出库单建；还没有包裹时按面单规则的默认箱与商品重量算一个，算不出给出原因；返回运单与按面单规则预选的询价范围
- **Path 参数**: `outboundOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `ManualLabelQuoteResult`

### ShippingOrderLabel 运单面单

#### `POST /app-api/v1/shipping-orders/{id}/label` — 按报价购买面单；失败后用同一报价再调即重试
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `BuyShippingLabelRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/shipping-orders/{id}/label/purchase-verified` — 核实那次没定论的购买
> 运单挂着「购买结果待核对」待办时（出库单取消前那次购买核不清，或没定论的自动购买被重新询价、上传替代面单、不等面单直接下发顶掉），商户到承运商或渠道后台核对后调用：停止续查、摘掉待办；来源出库单已取消、取消时选了同步取消运单的，运单接着取消。运单没挂这个待办时不做任何事
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/shipping-orders/{id}/label/push` — 重新把面单推给仓库（推送失败后用），在后台执行
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/shipping-orders/{id}/label/upload` — 手动上传在别处买好的面单（PDF），每个包裹一张
- **请求说明**: `files` 需以同名 part 重复上传（如 `-F "files=@1.pdf" -F "files=@2.pdf"`），数量与顺序必须与 `request.labels` 一一对应
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`multipart/form-data`, 必填):
  - `files*` (`file (binary)[]`): 同名 part 重复上传（如 `-F 'files=@a.pdf' -F 'files=@b.pdf'`）
  - `request*` (`UploadShippingLabelRequest`): JSON part，必须显式设置该段 `Content-Type: application/json`（如 `curl -F 'request={...};type=application/json'`）
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/shipping-orders/{id}/label/void` — 作废面单
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `ShippingLabelVoidResult`

#### `POST /app-api/v1/shipping-orders/{id}/label/void-locally` — 本地标记面单已作废（连接已作废不了时用，不通知承运商）
> 物流连接已断开，或出库单取消后经承运商作废没成（运单挂着作废失败待办）时可用
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `ShippingLabelVoidResult`

#### `POST /app-api/v1/shipping-orders/{id}/quotes` — 向物流连接询价，开新的一轮
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `ShippingOrderQuoteRequest`
- **Response** (`RespData.data`): `ShippingOrderQuoteResult`

#### `GET /app-api/v1/shipping-orders/{id}/quotes/latest` — 取最新一轮报价
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `ShippingOrderQuoteResult`

### ShippingOrderTracking 运单轨迹

#### `POST /app-api/v1/shipping-orders/{id}/tracking/refresh` — 请插件立即查一次这张单的轨迹；插件还不支持时由 OMS 同步拉一次
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `ShippingTrackingActionResult`

#### `POST /app-api/v1/shipping-orders/{id}/tracking/resume` — 请插件重新开始跟踪这张已停止跟踪的单
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `ShippingTrackingActionResult`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `AcquireChannelLabelRequest`
在销售渠道为出库单获取面单的请求。
- `weight*` (`number`): 范围: > 0；总重量（含货与箱），大于 0
- `weightUnit*` (`string`): 格式: `(?i)LB|OZ|KG|G`；LB / OZ / KG / G
- `length` (`number`): 范围: > 0；箱长，可空；长宽高要么都填要么都不填
- `width` (`number`): 范围: > 0；箱宽，可空
- `height` (`number`): 范围: > 0；箱高，可空
- `dimensionUnit` (`string`): 格式: `(?i)IN|CM`；IN / CM，填了尺寸时必填
- `carrierCode` (`string`): 长度: [0, 64]；渠道侧承运商代码，可空，例：usps；与 serviceCode 一起填才生效，不填由渠道默认选择
- `serviceCode` (`string`): 长度: [0, 64]；渠道侧服务代码，可空，例：GroundAdvantage
- `rateToken` (`string`): 报价凭据，可空

#### `BuyShippingLabelRequest`
购买面单请求。
- `rateId*` (`string (int64)`): 要买的报价 id，必须是最新一轮里的
- `labelFormat` (`string`): 格式: `PDF_4X6|PDF|PNG|ZPL`；期望的面单格式，可空：PDF_4X6 / PDF / PNG / ZPL，空按 PDF_4X6

#### `CancelShippingOrderRequest`
运单取消请求。取消时刻取当前时间，同时写入运单轨迹事件。
- `reason*` (`string`): 取消原因，必填
- `voidLabel` (`boolean`): 是否连同已买的面单一起作废，为空当 false。作废失败时取消不会发生， 调用方可以改传 false 保留面单强制取消

#### `ChannelLabelAcquireResult`
买到的渠道面单。
- `trackingNos` (`string[]`): 每张面单的运单号
- `messages` (`string[]`): 渠道给的补充说明（如某些行没买到的原因），渠道原文
- `channelMarkedShipped` (`boolean`): 渠道是否已因此把商品标为已发货

#### `ChannelLabelPrefillResult`
获取渠道面单弹窗的预填与能否获取。
- `supported` (`boolean`): 能否获取
- `unsupportedCode` (`string`): 不能获取的原因，能获取时为空：NOT_SALES_ORDER 不是销售出库 / MULTI_SALES_ORDER 合并了多张销售订单 / NOT_SHIPPABLE 已发货、已取消、正在撤单或已并入别的单 / NO_CHANNEL_ORDER 销售订单没有渠道订单号 / CHANNEL_NOT_CONNECTED 销售渠道没有接插件或已断开 / NOT_SUPPORTED_BY_CHANNEL 销售渠道不支持获取面单 / LINE_UNMAPPED 有行没有渠道订单行号 / BUNDLE_COMPONENT 有组套组件行 / LABEL_EXISTS 运单上已有面单
- `unsupportedDetail` (`string`): 原因的补充，可空，例：对应的 SKU
- `weight` (`number`): 预填总重量：只有一件商品取包装重量（没有取商品重量），多件按商品重量 × 数量求和再加面单规则的空箱重量； 一个也取不到为空
- `weightUnit` (`string`): 总重量的单位：LB / OZ / KG / G，取第一个有重量的商品的单位；为空表示没有预填
- `missingWeightSkus` (`string[]`): 主数据缺重量的 SKU
- `length` (`number`): 预填箱长：只有一件商品时依次取包装尺寸、商品尺寸、面单规则默认箱；多件取默认箱；都没有为空
- `width` (`number`): 预填箱宽
- `height` (`number`): 预填箱高
- `dimensionUnit` (`string`): 尺寸单位：IN / CM；没有预填为空
- `carrierCode` (`string`): 面单规则指定的承运商（渠道侧代码），没指定为空
- `serviceCode` (`string`): 面单规则指定的服务（渠道侧代码），与承运商成对

#### `ChannelLabelServiceOptionResult`
获取渠道面单弹窗里可选的一项承运商与服务，代码原样提交回获取面单。
- `carrierCode` (`string`): 渠道侧承运商代码，例：usps
- `carrierName` (`string`): 承运商名称，可空，例：USPS
- `serviceCode` (`string`): 渠道侧服务代码，例：GroundAdvantage
- `serviceName` (`string`): 服务名称，可空，例：Ground Advantage
- `buyerSelected` (`boolean`): 是否买家下单时选的那一项
- `amount` (`number`): 报价金额，可空
- `currency` (`string`): 报价币种，可空
- `deliveryStart` (`string (date-time)`): 预计送达窗口起点，可空
- `deliveryEnd` (`string (date-time)`): 预计送达窗口终点，可空
- `rateToken` (`string`): 渠道报价凭据，可空，选中服务时原样回传

#### `CustomsDeclarationDetailResult`
报关单详情：表头、明细、附件与挂着的进口运单。金额都是 `currency` 币种，照来源原值；时间一律 UTC。
- `id` (`string (int64)`)
- `declarationNo` (`string`)
- `declarationDate` (`string (date)`)
- `entryType` (`string`)
- `transportMode` (`string`)
- `customsModeCode` (`string`)
- `customsModeName` (`string`)
- `importerName` (`string`)
- `importerTaxId` (`string`)
- `brokerCode` (`string`)
- `brokerFileNo` (`string`)
- `portOfEntryCode` (`string`)
- `portOfUnladingCode` (`string`)
- `portOfLadingCode` (`string`)
- `carrierScac` (`string`)
- `vesselName` (`string`)
- `masterBillScac` (`string`)
- `masterBillNo` (`string`)
- `houseBillScac` (`string`)
- `houseBillNo` (`string`)
- `firmsLocation` (`string`)
- `grossWeightKg` (`number`)
- `currency` (`string`)
- `totalEnteredValue` (`number`)
- `totalDuty` (`number`)
- `totalSurcharge` (`number`)
- `mpfFee` (`number`)
- `hmfFee` (`number`)
- `bondType` (`string`)
- `suretyCode` (`string`)
- `customerReferenceNo` (`string`)
- `dataSource` (`string`)
- `connectionName` (`string`): 最近一次推送这张报关单的连接名称
- `lastSyncedAt` (`string (date-time)`)
- `createTime` (`string (date-time)`)
- `lines` (`CustomsDeclarationDetailResult.Line[]`): 明细，一个 HTS 编码一行，按来源顺序
- `attachments` (`CustomsDeclarationDetailResult.Attachment[]`): 附件，文件在 OMS 文件存储里
- `importShipments` (`CustomsDeclarationDetailResult.ImportShipment[]`): 挂着的进口运单；来源运单还没同步进 OMS 的不出现

#### `CustomsDeclarationDetailResult.Attachment`
- `fileId` (`string (int64)`): OMS 文件 id，按它下载
- `fileName` (`string`)
- `fileSize` (`int64 (number | string)`): 文件大小（字节）；文件已不在时为空
- `uploadedAt` (`string (date-time)`): 文件上传到来源系统的时间

#### `CustomsDeclarationDetailResult.ImportShipment`
挂着的进口运单，带保税转运号。
- `id` (`string (int64)`)
- `orderNo` (`string`)
- `status` (`string`)
- `houseBillNo` (`string`)
- `masterBillNo` (`string`)
- `inBondNos` (`string[]`)

#### `CustomsDeclarationDetailResult.Line`
一个 HTS 编码一行。`dutyRate` 是小数形式的从价税率（0.034 即 3.4%）。
- `entryLineNo` (`int32`)
- `invoiceLineNo` (`int32`)
- `commercialInvoiceNo` (`string`)
- `htsNo` (`string`)
- `htsDescription` (`string`)
- `customsDescription` (`string`)
- `countryOfOrigin` (`string`)
- `manufacturerId` (`string`)
- `enteredValue` (`number`)
- `tariffQuantity` (`number`)
- `dutyRate` (`number`)
- `dutyAmount` (`number`)
- `surchargeAmount` (`number`)

#### `CustomsDeclarationListResult`
- `id` (`string (int64)`)
- `declarationNo` (`string`)
- `declarationDate` (`string (date)`)
- `entryType` (`string`)
- `transportMode` (`string`)
- `customsModeCode` (`string`)
- `customsModeName` (`string`)
- `importerName` (`string`)
- `masterBillScac` (`string`)
- `masterBillNo` (`string`)
- `houseBillNo` (`string`)
- `vesselName` (`string`)
- `currency` (`string`)
- `totalEnteredValue` (`number`)
- `totalDuty` (`number`)
- `mpfFee` (`number`)
- `hmfFee` (`number`)
- `importShipments` (`CustomsDeclarationListResult.ImportShipment[]`): 挂着的进口运单；来源运单还没同步进 OMS 的不出现
- `lastSyncedAt` (`string (date-time)`): 最近一次从货代同步的时间，UTC

#### `CustomsDeclarationListResult.ImportShipment`
挂着的进口运单。
- `id` (`string (int64)`)
- `orderNo` (`string`)

#### `ImportShipmentDetailResult`
进口运单详情。字段取值都是 OMS 标准值，含义见运单相关表的列注释；时间一律 UTC。
- `id` (`string (int64)`)
- `orderNo` (`string`)
- `status` (`string`)
- `houseBillNo` (`string`)
- `masterBillNo` (`string`)
- `transportMode` (`string`)
- `loadType` (`string`)
- `incoterm` (`string`)
- `goodsDescription` (`string`)
- `vesselName` (`string`)
- `voyageNo` (`string`)
- `vesselImo` (`string`)
- `carrierName` (`string`)
- `carrierScac` (`string`)
- `packageCount` (`int32`)
- `packageType` (`string`)
- `grossWeight` (`number`)
- `weightUom` (`string`)
- `volume` (`number`)
- `volumeUom` (`string`)
- `chargeableWeight` (`number`)
- `chargeableWeightUom` (`string`)
- `latestMilestoneCode` (`string`)
- `latestMilestoneAt` (`string (date-time)`)
- `lastLocationName` (`string`): 货物最后已知位置：最近一个事件发生的地点，不是船的实时位置
- `lastLocationAt` (`string (date-time)`)
- `lastLocationLatitude` (`number`)
- `lastLocationLongitude` (`number`)
- `sourceConnectionName` (`string`): 推送这票的货代连接名称；连接已卸载时仍显示原名
- `lastSyncedAt` (`string (date-time)`): 最近一次从货代同步的时间
- `createTime` (`string (date-time)`)
- `stops` (`ImportShipmentDetailResult.Stop[]`)
- `legs` (`ImportShipmentDetailResult.Leg[]`)
- `equipment` (`ImportShipmentDetailResult.Equipment[]`)
- `milestones` (`ImportShipmentDetailResult.Milestone[]`)
- `parties` (`ImportShipmentDetailResult.Party[]`)
- `references` (`ImportShipmentDetailResult.Reference[]`)
- `items` (`ImportShipmentDetailResult.Item[]`): 货物明细
- `inboundOrders` (`ImportShipmentDetailResult.InboundOrder[]`): 按柜号关联到的入库单（同一商户、未取消、建于匹配时间窗内）

#### `ImportShipmentDetailResult.Equipment`
- `equipmentType` (`string`)
- `equipmentNo` (`string`)
- `isoSizeType` (`string`)
- `sourceTypeCode` (`string`)
- `seals` (`ImportShipmentDetailResult.Seal[]`)
- `cargoGrossWeightKg` (`number`)
- `tareWeightKg` (`number`)
- `cargoVolumeCbm` (`number`)
- `packageCount` (`int32`)

#### `ImportShipmentDetailResult.InboundOrder`
按柜号关联到的入库单。
- `id` (`string (int64)`)
- `orderNo` (`string`)
- `status` (`string`)
- `containerNo` (`string`)
- `locationName` (`string`)
- `poNo` (`string`)
- `referenceNo` (`string`)
- `expectedArrivalAt` (`string (date-time)`)
- `receivedAt` (`string (date-time)`)
- `createTime` (`string (date-time)`)

#### `ImportShipmentDetailResult.Item`
货物明细的一行：商品编码、品名、数量、所在设备号。
- `sku` (`string`)
- `description` (`string`)
- `quantity` (`number`)
- `equipmentNo` (`string`)

#### `ImportShipmentDetailResult.Leg`
- `legNo` (`string`)
- `legType` (`string`)
- `fromStopNo` (`string`)
- `toStopNo` (`string`)
- `transportMode` (`string`)
- `vesselName` (`string`)
- `voyageNo` (`string`)
- `vesselImo` (`string`)
- `carrierName` (`string`)
- `carrierScac` (`string`)
- `plannedDepartureAt` (`string (date-time)`)
- `estimatedDepartureAt` (`string (date-time)`)
- `actualDepartureAt` (`string (date-time)`)
- `plannedArrivalAt` (`string (date-time)`)
- `estimatedArrivalAt` (`string (date-time)`)
- `actualArrivalAt` (`string (date-time)`)

#### `ImportShipmentDetailResult.Milestone`
- `milestoneCode` (`string`)
- `sourceCode` (`string`)
- `name` (`string`)
- `equipmentNo` (`string`)
- `locationCode` (`string`)
- `locationName` (`string`)
- `plannedAt` (`string (date-time)`)
- `estimatedAt` (`string (date-time)`)
- `actualAt` (`string (date-time)`)

#### `ImportShipmentDetailResult.Party`
参与方或站点地址；站点地址的 addressType 同站点类型。
- `addressType` (`string`)
- `partyCode` (`string`)
- `companyName` (`string`)
- `contactName` (`string`)
- `phone` (`string`)
- `email` (`string`)
- `address1` (`string`)
- `address2` (`string`)
- `city` (`string`)
- `state` (`string`)
- `postalCode` (`string`)
- `country` (`string`)

#### `ImportShipmentDetailResult.Reference`
- `refType` (`string`)
- `refNo` (`string`)

#### `ImportShipmentDetailResult.Seal`
- `number` (`string`)
- `source` (`string`)

#### `ImportShipmentDetailResult.Stop`
- `stopNo` (`string`)
- `stopType` (`string`)
- `locationCode` (`string`)
- `locationName` (`string`)
- `address` (`ImportShipmentDetailResult.Party`)
- `plannedArrivalAt` (`string (date-time)`)
- `estimatedArrivalAt` (`string (date-time)`)
- `actualArrivalAt` (`string (date-time)`)
- `plannedDepartureAt` (`string (date-time)`)
- `estimatedDepartureAt` (`string (date-time)`)
- `actualDepartureAt` (`string (date-time)`)
- `latitude` (`number`)
- `longitude` (`number`)

#### `ImportShipmentListResult`
- `id` (`string (int64)`)
- `orderNo` (`string`)
- `status` (`string`)
- `houseBillNo` (`string`)
- `masterBillNo` (`string`)
- `transportMode` (`string`)
- `loadType` (`string`)
- `vesselName` (`string`)
- `voyageNo` (`string`)
- `carrierName` (`string`)
- `originCode` (`string`)
- `originName` (`string`)
- `destinationCode` (`string`)
- `destinationName` (`string`)
- `etd` (`string (date-time)`)
- `atd` (`string (date-time)`)
- `eta` (`string (date-time)`): 预计到港：有预计用预计，否则用计划
- `ata` (`string (date-time)`)
- `latestMilestoneCode` (`string`)
- `latestMilestoneAt` (`string (date-time)`)
- `equipmentNos` (`string[]`): 设备号（柜号等），按顺序
- `lastSyncedAt` (`string (date-time)`): 最近一次从货代同步的时间

#### `ManualLabelQuoteResult`
人工经 OMS 询价购买面单前备好的运单，以及按出库单面单规则预选的询价范围。
- `shippingOrderId` (`string (int64)`): 出库单的运单（没有就新建的）
- `carrierIds` (`string (int64)[]`): 预选的 OMS 承运商；规则不是 OMS 物流购买或没限承运商为空
- `deliveryServiceIds` (`string (int64)[]`): 预选的 OMS 运输档位；规则跟随买家所选档位且归得上时只有买家那一档
- `shippingAccountIds` (`string (int64)[]`): 预选的发货账户
- `signatureType` (`string`): 预选的签收要求：NONE / SIGNATURE / ADULT_SIGNATURE；没要求为空
- `packageProblem` (`string`): 运单没有包裹、也没能按默认箱与商品重量算出来的原因：WEIGHT_MISSING 有商品缺重量 / PACKAGE_INCOMPLETE 算不出尺寸；运单已有包裹或已有面单为空
- `missingWeightSkus` (`string[]`): 缺重量的 SKU，packageProblem 为 WEIGHT_MISSING 时有
- `autoPurchasePending` (`boolean`): 运单上还有一次没定论的自动购买（可能已在承运商开出面单），重新询价会放弃那一次 id 列表按字符串序列化，内置承运商与运输档位的小号 id 也不会成为数字（见 `OutboundLabelPlan.Logistics`）。

#### `MarkShippingOrderExceptionRequest`
运单标记异常请求。异常时刻取当前时间，同时写入运单轨迹事件。
- `reason*` (`string`): 异常原因，必填

#### `OutboundLabelRetryResult`
重试等面单的出库单的结果：有没有按最新面单规则重新匹配、出库单现在按什么方式拿面单。获取本身在后台进行，结果稍后在 订单页提醒与出库单上更新。
- `rematched` (`boolean`): 是否按最新面单规则重新匹配了
- `notRematchedReason` (`string`): 没有重新匹配的原因：MERGE_MASTER 合并主单 / STANDALONE 手工、Excel、接口建的独立出库单 / NOT_EVALUATED 没经面单规则求值的存量单；重新匹配了为空
- `labelMethod` (`string`): 出库单现在的面单方式：WAREHOUSE 仓库出面单（不再等面单，接着下发）/ CHANNEL / LOGISTICS / MANUAL；没经面单规则求值为空
- `ruleName` (`string`): 命中的面单规则名称，没有命中为空
- `planChanged` (`boolean`): 重新匹配出的方式、规则或参数与原来不同，已更新到出库单上

#### `RetryOutboundLabelRequest`
重试等面单的出库单的请求，请求体可省略。
- `purchaseVerified` (`boolean`): 商户已到承运商后台确认，之前被中断的那次购买没有开出面单；只有购买被中断的单需要， 不传按没确认

#### `ShippingDashboardResult`
运输概览（概览页「运输」「综合」页签）。期间运单按实际发运时间归属，previous 为上一周期同口径值； `openExceptions` 是此刻快照。承运商没有回传轨迹时签收数为 0、时长为 null。
- `shipped` (`ShippingDashboardResult.Metric`): 期间发运运单数
- `delivered` (`ShippingDashboardResult.Metric`): 其中已签收的单数
- `medianTransitHours` (`ShippingDashboardResult.Metric`): 发运 → 签收的中位时长（小时）
- `openExceptions` (`int64 (number | string)`): 此刻未处理的异常运单数
- `trend` (`ShippingDashboardResult.TrendPoint[]`): 每个趋势桶的发运单数，覆盖所选区间每个桶（无单补 0）
- `transitDays` (`ShippingDashboardResult.TransitDay[]`): 签收运单按运输天数分布：day 1~6 为第几天内签收，7 为 7 天及以上
- `carriers` (`ShippingDashboardResult.CarrierRow[]`): 各承运商，按发运单数降序

#### `ShippingDashboardResult.CarrierRow`
承运商一行。
- `carrierName` (`string`): 承运商名称；未知为空串
- `shipped` (`int64 (number | string)`): 期间发运
- `delivered` (`int64 (number | string)`): 其中已签收
- `exceptions` (`string (int64)`): 出过异常（未处理 + 已解决）
- `medianTransitHours` (`number`): 中位运输时长（小时），无签收为 null

#### `ShippingDashboardResult.Metric`
本期值 + 上期值，任一侧可为 null（无数据）。
- `current` (`number`)
- `previous` (`number`)

#### `ShippingDashboardResult.TransitDay`
运输天数一档。
- `day` (`int32`)
- `count` (`int64 (number | string)`)

#### `ShippingDashboardResult.TrendPoint`
趋势桶：bucket 为 yyyy-MM-dd（跨度超过 92 天按周，取该周周一）。
- `bucket` (`string`)
- `shipped` (`int64 (number | string)`)

#### `ShippingLabelTodoResult`
运单上挂着的面单待办：出库单取消后面单没能作废、取消前那次购买的结果核不清。销售订单问题提醒里列出并直接处理。
- `shippingOrderId` (`string (int64)`): 运单主键
- `shippingOrderNo` (`string`): 运单号
- `shippingOrderStatus` (`string`): 运单主状态（选了同步取消、取消前那次购买核不清的，运单已取消、待办还挂着）
- `outboundOrderNo` (`string`): 来源出库单号
- `todo` (`string`): VOID_FAILED 面单没能作废（可重试作废、本地标记作废）/ PURCHASE_UNVERIFIED 购买结果核不清（核对后点已核实）
- `reason` (`string`): 原因，已按请求语言翻译
- `since` (`string (date-time)`): 挂上待办的时刻，UTC；没记下为空

#### `ShippingLabelVoidResult`
作废面单的受理结果。
- `status` (`string`): COMPLETED 已作废（渠道面单不保证已退款） / PENDING 已受理、退款异步 / MARKED_ONLY 仅在 OMS 作废
- `reason` (`string`): 说明，可空

#### `ShippingOrderAddressSnapshotResult`
运单地址快照。
- `id` (`string (int64)`): 地址快照主键，雪花 ID
- `orderNo` (`string`): OMS 统一运单号
- `addressType` (`string`): 地址类型，如 SHIP_FROM / SHIP_TO / BILL_TO
- `addressId` (`string (int64)`): 地址主数据 ID，可为空
- `companyName` (`string`): 公司名称
- `contactName` (`string`): 联系人姓名
- `phone` (`string`): 联系电话
- `email` (`string`): 联系邮箱
- `country` (`string`): 国家
- `state` (`string`): 州或省
- `city` (`string`): 城市
- `district` (`string`): 区县
- `postalCode` (`string`): 邮编
- `address1` (`string`): 地址行 1
- `address2` (`string`): 地址行 2
- `residential` (`boolean`): 是否住宅地址：true 住宅 / false 商业 / null 未声明
- `latitude` (`string`): 纬度
- `longitude` (`string`): 经度
- `rawAddress` (`map<string, object>`): 原始地址快照，来源系统的地址原文
- `buyerDataPurgedAt` (`string (date-time)`): 按渠道要求清除收货人信息的时刻（UTC）；未清除为空

#### `ShippingOrderAttachmentResult`
运单签收附件：插件上传的签收照片、签名与回单。
- `id` (`string (int64)`): 主键，雪花 ID
- `packageNo` (`string`): 所属包裹号；整票的附件为空
- `attachmentType` (`string`): 附件类型：POD_PHOTO 签收照片 / SIGNATURE 签名 / DOCUMENT 回单或其他签收文件
- `fileId` (`string (int64)`): 文件 id，按它走文件下载接口
- `fileName` (`string`): 文件名
- `contentType` (`string`): 文件类型（MIME），如 image/jpeg
- `fileSize` (`int64 (number | string)`): 文件大小，单位字节
- `capturedAt` (`string (date-time)`): 拍摄或签名采集的时刻，UTC；插件没给为空
- `createTime` (`string (date-time)`): OMS 收到的时刻，UTC

#### `ShippingOrderCreateRequest`
手动创建运单请求。
- `businessType*` (`string`): 运单业务用途，必填：OUTBOUND / MANUAL
- `shipMethod*` (`string`): 格式: `SP|LTL|TL|WILL_CALL`；运输方式，必填：SP / LTL / TL / WILL_CALL
- `freightTerm` (`string`): 运费条款，如 PREPAID
- `carrierScac` (`string`): 承运商 SCAC
- `carrierName` (`string`): 承运商名称
- `carrierServiceCode` (`string`): 承运商服务代码
- `carrierServiceName` (`string`): 承运商服务名称
- `shippingAccountNo` (`string`): 物流账号或承运商账号
- `trackingNo` (`string`): 主 tracking 号
- `bolNo` (`string`): BOL 编号
- `masterBolNo` (`string`): Master BOL 编号
- `proNo` (`string`): PRO 编号
- `loadNo` (`string`): 装载编号
- `plannedShipAt` (`string (date-time)`): 计划发货时间
- `requestedPickupStartAt` (`string (date-time)`): 预约提货开始时间
- `requestedPickupEndAt` (`string (date-time)`): 预约提货结束时间
- `plannedDeliveryAt` (`string (date-time)`): 计划送达时间
- `mabdStartAt` (`string (date-time)`): 最早可到达时间
- `mabdEndAt` (`string (date-time)`): 最晚可到达时间
- `totalWeight` (`number`): 总重量，单位取 weightUom
- `weightUom` (`string`): 重量单位，如 LB / KG
- `totalVolume` (`number`): 总体积，单位取 volumeUom
- `volumeUom` (`string`): 体积单位
- `estimatedAmount` (`number`): 预估运费金额，币种取 currency
- `currency` (`string`): 币种
- `remark` (`string`): 备注
- `addresses*` (`ShippingOrderCreateRequest.AddressItem[]`): 运单地址列表，必填且至少 2 条（发货地址 + 收货地址）
- `lines*` (`ShippingOrderCreateRequest.LineItem[]`): 运单货品行列表，必填且至少 1 条
- `references` (`ShippingOrderCreateRequest.ReferenceItem[]`): 运单业务引用列表
- `pallets` (`ShippingOrderCreateRequest.PalletItem[]`): 运单托盘列表
- `packages` (`ShippingOrderCreateRequest.PackageItem[]`): 运单包裹列表

#### `ShippingOrderCreateRequest.AddressItem`
运单地址项。
- `addressType*` (`string`): 地址类型，必填：SHIP_FROM / SHIP_TO / BILL_TO
- `companyName` (`string`): 公司名称
- `contactName` (`string`): 联系人姓名
- `phone` (`string`): 联系电话
- `email` (`string`): 联系邮箱
- `country` (`string`): 国家
- `state` (`string`): 州或省
- `city` (`string`): 城市
- `district` (`string`): 区县
- `postalCode` (`string`): 邮编
- `address1` (`string`): 地址行 1
- `address2` (`string`): 地址行 2
- `residential` (`boolean`): 是否住宅地址：true 住宅 / false 商业 / null 未声明（承运商按连接默认值处理）；只对 SHIP_TO 生效

#### `ShippingOrderCreateRequest.LineItem`
运单货品行项。
- `itemSku*` (`string`): 商品 SKU，必填
- `itemName` (`string`): 商品名称
- `itemBarcode` (`string`): 商品条码
- `uomCode` (`string`): 计量单位编码
- `orderedQty*` (`number`): 订单数量，必填，以 uomCode 为量纲
- `shippedQty` (`number`): 实际发货数量，以 uomCode 为量纲
- `lotNo` (`string`): 批次号
- `sn` (`string`): 序列号
- `weight` (`number`): 行重量，单位取 weightUom
- `weightUom` (`string`): 重量单位，如 LB / KG
- `price` (`number`): 商品单价，币种取 currency
- `currency` (`string`): 币种
- `packageNo` (`string`): 所属包裹号
- `palletNo` (`string`): 所属托盘号

#### `ShippingOrderCreateRequest.PackageItem`
运单包裹项。
- `packageNo*` (`string`): OMS 包裹号，必填
- `palletNo` (`string`): 所属托盘号
- `trackingNo` (`string`): 包裹级 tracking 号
- `packageType` (`string`): 包裹类型
- `weight` (`number`): 包裹重量，单位取 weightUom
- `weightUom` (`string`): 重量单位，如 LB / KG
- `length` (`number`): 长度，单位取 dimensionUom
- `width` (`number`): 宽度，单位取 dimensionUom
- `height` (`number`): 高度，单位取 dimensionUom
- `dimensionUom` (`string`): 尺寸单位，如 IN / CM

#### `ShippingOrderCreateRequest.PalletItem`
运单托盘项。
- `palletNo*` (`string`): OMS 托盘号，必填
- `trackingNo` (`string`): 托盘级 tracking 号
- `proNo` (`string`): PRO 编号
- `weight` (`number`): 托盘重量，单位取 weightUom
- `weightUom` (`string`): 重量单位，如 LB / KG
- `length` (`number`): 长度，单位取 dimensionUom
- `width` (`number`): 宽度，单位取 dimensionUom
- `height` (`number`): 高度，单位取 dimensionUom
- `dimensionUom` (`string`): 尺寸单位，如 IN / CM

#### `ShippingOrderCreateRequest.ReferenceItem`
运单业务引用项，把运单关联到来源单据或履约单据。
- `refType*` (`string`): 关联单据类型，必填：OUTBOUND / WMS_SHIPMENT
- `refNo*` (`string`): 关联单据号，必填
- `refLineNo` (`string`): 关联单据行号
- `relationType*` (`string`): 关联关系类型，必填：FULFILLMENT / REFERENCE
- `channelNo` (`string`): 渠道编号冗余
- `referenceNo` (`string`): 外部参考号

#### `ShippingOrderDetailResult`
运单详情聚合。承载 summary + 子表集合，由 controller 直接序列化给前端。
- `order` (`ShippingOrderSummaryResult`): 运单主信息
- `addresses` (`ShippingOrderAddressSnapshotResult[]`): 运单地址快照列表，含发货 / 收货 / 账单地址
- `references` (`ShippingOrderReferenceResult[]`): 运单业务引用列表，关联来源单据或履约单据
- `lines` (`ShippingOrderLineResult[]`): 运单货品行列表
- `pallets` (`ShippingOrderPalletResult[]`): 运单托盘列表
- `packages` (`ShippingOrderPackageResult[]`): 运单包裹列表
- `stops` (`ShippingOrderStopResult[]`): 运单站点列表，按 sequence 顺序执行
- `legs` (`ShippingOrderLegResult[]`): 运单运输分段列表，按 sequence 顺序执行
- `trackingEvents` (`ShippingOrderTrackingEventResult[]`): 运单轨迹事件列表
- `connectionDisconnected` (`boolean`): 物流连接已断开（已卸载）、且单还在途（已买面单没发，或已发没送达）。 查不到轨迹、也没法经承运商作废，只能在 OMS 本地作废面单；重装同一账号后账户被接回即恢复
- `load` (`ShippingOrderLoadResult`): 所在的车（装载单），只有零担 / 整车一车一张的运单有，其余为空
- `shipments` (`ShippingOrderShipmentResult[]`): 所含的发货批次：零担 / 整车运单是车上各票（带所在站点），小包运单是它那一票；没记发货批次为空列表
- `attachments` (`ShippingOrderAttachmentResult[]`): 插件上传的签收附件，按收到先后；没有为空列表

#### `ShippingOrderLegResult`
运单运输分段。
- `id` (`string (int64)`): 分段主键，雪花 ID
- `orderNo` (`string`): OMS 统一运单号
- `legNo` (`string`): 运输分段编号，同一运单下唯一
- `sequence` (`int32`): 分段顺序，从小到大执行
- `legType` (`string`): 分段类型，如 FIRST_MILE / LINEHAUL / LAST_MILE
- `fromStopNo` (`string`): 起始站点编号
- `toStopNo` (`string`): 目的站点编号
- `legStatus` (`string`): 分段状态，如 CREATED / IN_TRANSIT / COMPLETED
- `carrierScac` (`string`): 该分段承运商 SCAC
- `carrierName` (`string`): 该分段承运商名称
- `carrierServiceCode` (`string`): 该分段承运商服务代码
- `carrierServiceName` (`string`): 该分段承运商服务名称
- `omsCarrierId` (`string (int64)`): 该分段实际承运商的 OMS 主数据 id；多段运输里各段可分属不同承运商，不是单头主承运商的副本
- `omsCarrierCode` (`string`): 该分段 OMS 承运商编码
- `omsCarrierNameZh` (`string`): 该分段 OMS 承运商中文名
- `omsCarrierNameEn` (`string`): 该分段 OMS 承运商英文名
- `omsDeliveryServiceId` (`string (int64)`): 该分段 OMS 配送服务档位 id
- `trackingNo` (`string`): 分段 tracking 号
- `proNo` (`string`): 分段 PRO 编号
- `bolNo` (`string`): 分段 BOL 编号
- `loadNo` (`string`): 分段装载编号
- `plannedDepartureAt` (`string (date-time)`): 计划出发时间
- `actualDepartureAt` (`string (date-time)`): 实际出发时间
- `plannedArrivalAt` (`string (date-time)`): 计划到达时间
- `actualArrivalAt` (`string (date-time)`): 实际到达时间
- `distance` (`number`): 分段距离，单位取 distanceUom
- `distanceUom` (`string`): 距离单位，如 MI / KM

#### `ShippingOrderLineResult`
运单货品行。
- `id` (`string (int64)`): 主键，雪花 ID
- `orderNo` (`string`): OMS 运单号
- `packageNo` (`string`): 所属包裹号
- `palletNo` (`string`): 所属托盘号
- `orderType` (`string`): 来源订单类型，如 OUTBOUND
- `sourceOrderNo` (`string`): 来源订单号
- `orderLineNo` (`string`): 来源订单行号
- `referenceNo` (`string`): 外部参考行号
- `poLineNo` (`string`): PO 行号
- `itemSku` (`string`): 商品 SKU
- `itemName` (`string`): 商品名称
- `itemBarcode` (`string`): 商品条码
- `uomCode` (`string`): 计量单位编码
- `orderedQty` (`number`): 订单数量，以 uomCode 为量纲
- `shippedQty` (`number`): 实际发货数量，以 uomCode 为量纲
- `shortageQty` (`number`): 短少数量，以 uomCode 为量纲
- `damagedQty` (`number`): 破损数量，以 uomCode 为量纲
- `lotNo` (`string`): 批次号
- `sn` (`string`): 序列号
- `weight` (`number`): 行重量，单位取 weightUom
- `weightUom` (`string`): 重量单位，如 LB / KG
- `price` (`number`): 商品单价，币种取 currency
- `currency` (`string`): 币种

#### `ShippingOrderListResult`
- `id` (`string (int64)`): 运单主键，雪花 ID
- `orderNo` (`string`): OMS 统一运单号
- `status` (`string`): 运单主状态：CREATED / SHIPPED / IN_TRANSIT / DELIVERED / EXCEPTION / CANCELLED / CLOSED / FORCE_CLOSED
- `businessType` (`string`): 运单业务用途：OUTBOUND / MANUAL
- `primarySourceType` (`string`): 主要来源单据类型，如 OUTBOUND
- `primarySourceNo` (`string`): 主要来源单据号
- `shipMethod` (`string`): 运输方式：SP / LTL / TL / WILL_CALL；上游回报未携带时为空
- `carrierScac` (`string`): 承运商 SCAC，仓库回报原码
- `carrierName` (`string`): 承运商名称，仓库回报原文
- `carrierServiceCode` (`string`): 承运商服务代码
- `carrierServiceName` (`string`): 承运商服务名称
- `omsCarrierId` (`string (int64)`): 本单 OMS 主承运商 id；反查认不出为空，界面回退展示上面的原码
- `omsCarrierCode` (`string`): OMS 承运商编码，与 id 成对，主数据被删或不可见时为空
- `omsCarrierNameZh` (`string`): OMS 承运商中文名
- `omsCarrierNameEn` (`string`): OMS 承运商英文名
- `trackingNo` (`string`): 主 tracking 号
- `trackingNos` (`string[]`): 全部 tracking 号列表
- `bolNo` (`string`): BOL 编号
- `masterBolNo` (`string`): Master BOL 编号
- `proNo` (`string`): PRO 编号
- `loadNo` (`string`): 装载编号
- `exceptionStatus` (`string`): 异常摘要状态
- `bookingStatus` (`string`): 订舱子状态：空 未询价 / QUOTED 已有报价 / BOOKED 已有面单（购买或手动上传） / VOIDED 面单已作废
- `labelSource` (`string`): 当前面单（作废后为最近一张）的来源：PURCHASED 经物流连接购买 / UPLOADED 手动上传 / CHANNEL 经 OMS 在销售渠道买到 / PLUGIN 在插件或仓库侧开出、由插件登记带来；从未有过面单为空
- `labelPushStatus` (`string`): 面单推送到仓库的状态：空 无需推送 / PENDING 待推送 / PUSHED 已推送 / FAILED 推送失败 / NOT_SUPPORTED 仓库不支持
- `packageQty` (`int32`): 包裹数
- `estimatedAmount` (`number`): 预估费用（询价选中的报价金额）
- `actualAmount` (`number`): 实付费用（买面单成交金额），作废后清空
- `currency` (`string`): 费用币种
- `shipToName` (`string`): 收件方展示名：公司名优先，其次联系人
- `shipToCity` (`string`): 收件城市
- `shipToState` (`string`): 收件州 / 省
- `shipToCountry` (`string`): 收件国家，ISO 两位码
- `deliveryStopCount` (`int32`): 按车的运单的派送站数，收件方取的是第一站；其余运单为空
- `plannedShipAt` (`string (date-time)`): 计划发货时间
- `actualShipAt` (`string (date-time)`): 实际发货时间
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 最后更新时间
- `externalShipmentIds` (`string[]`): 按出库单列运单时：本运单所含、属于所查出库单的发货批次仓库票号，例：["DN-145-1"]； 运单列表页与没记发货批次的运单为空列表
- `trackingStatus` (`string`): 插件报的跟踪状态：TRACKING 跟踪中 / STOPPED 已停止；插件还没报过为空
- `trackingStopReason` (`string`): 停止跟踪的原因：DELIVERED / RETURNED / CANCELLED / LOST / NO_INFO_TIMEOUT / NO_PROGRESS_TIMEOUT
- `trackingBlocker` (`string`): 插件查不了轨迹的原因：AUTH_FAILED / QUOTA_EXCEEDED / UNSUPPORTED / PROVIDER_ERROR；没受阻为空
- `packageProgress` (`ShippingOrderPackageProgressResult`): 单件送达进度；插件一件都没报过单件状态时为空

#### `ShippingOrderLoadResult`
整车运单所在的车（装载单），取自出库模块；仓库还没上报这辆车时只有仓库装载单 ID 与装载号。
- `id` (`string (int64)`): 装载单主键
- `externalId` (`string`): 仓库侧装载单 ID，例：LOAD-17
- `loadNo` (`string`): 装载号，例：TF-AAFES-1023122030
- `loadType` (`string`): 装载方式（仓库原值），例：LTL / TL
- `status` (`string`): 仓库侧状态原值，例：SHIPPED；仓库没上报时为空
- `masterBolNo` (`string`): 主提单号
- `proNo` (`string`): PRO 号
- `carrierName` (`string`): 承运商名称（仓库原值）
- `trailerNo` (`string`): 拖车号
- `equipmentNo` (`string`): 车辆 / 集装箱设备号
- `freightTerm` (`string`): 运费条款（仓库原值）
- `retailerAuthorizationNo` (`string`): 零售商授权号
- `shippedAt` (`string (date-time)`): 发运时刻（UTC）
- `reportedAt` (`string (date-time)`): 最近一次仓库上报时刻（UTC）；为空表示仓库还没上报

#### `ShippingOrderPackageProgressResult`
运单的单件送达进度，页面显示为「已送达 2/3 件」。插件一件都没报过单件状态时整个对象为空。
- `delivered` (`int32`): 单件状态为 DELIVERED 的包裹数
- `total` (`int32`): 这张运单的包裹总数

#### `ShippingOrderPackageResult`
运单包裹。
- `id` (`string (int64)`): 主键，雪花 ID
- `orderNo` (`string`): OMS 运单号
- `packageNo` (`string`): OMS 包裹号
- `parentPackageNo` (`string`): 父包裹号
- `palletNo` (`string`): 所属托盘号
- `sequence` (`int32`): 包裹序号
- `packageType` (`string`): 包裹类型
- `packageStatus` (`string`): 单件状态，由插件上报：PRE_TRANSIT / IN_TRANSIT / OUT_FOR_DELIVERY / DELIVERED / EXCEPTION / RETURNED / LOST / CANCELLED / UNKNOWN；插件还没报过为空
- `trackingNo` (`string`): 包裹级 tracking 号
- `externalId` (`string`): 外部系统主键
- `externalCode` (`string`): 外部系统编码或包裹号
- `length` (`number`): 长度，单位取 dimensionUom
- `width` (`number`): 宽度，单位取 dimensionUom
- `height` (`number`): 高度，单位取 dimensionUom
- `dimensionUom` (`string`): 尺寸单位，如 IN / CM
- `weight` (`number`): 包裹重量，单位取 weightUom
- `weightUom` (`string`): 重量单位，如 LB / KG
- `volume` (`number`): 体积，单位取 volumeUom
- `volumeUom` (`string`): 体积单位
- `freightClass` (`number`): 货物等级
- `linearValue` (`number`): 线性尺寸值
- `labelUrl` (`string`): 面单标签地址
- `labelFormat` (`string`): 面单标签格式
- `labelFileId` (`string (int64)`): 面单文件 oms_file.id，按它走文件下载接口；没买面单为空
- `packageStatusAt` (`string (date-time)`): 单件状态是插件在什么时刻查到的，UTC

#### `ShippingOrderPalletResult`
运单托盘。
- `id` (`string (int64)`): 主键，雪花 ID
- `orderNo` (`string`): OMS 运单号
- `palletNo` (`string`): OMS 托盘号
- `parentPalletNo` (`string`): 父托盘号
- `sequence` (`int32`): 托盘序号
- `palletStatus` (`string`): 托盘状态
- `proNo` (`string`): PRO 编号
- `trackingNo` (`string`): 托盘级 tracking 号
- `externalId` (`string`): 外部系统主键
- `externalCode` (`string`): 外部系统编码或托盘号
- `packageQty` (`int32`): 托盘内包裹数量
- `weight` (`number`): 托盘重量，单位取 weightUom
- `weightUom` (`string`): 重量单位，如 LB / KG
- `length` (`number`): 长度，单位取 dimensionUom
- `width` (`number`): 宽度，单位取 dimensionUom
- `height` (`number`): 高度，单位取 dimensionUom
- `dimensionUom` (`string`): 尺寸单位，如 IN / CM
- `volume` (`number`): 体积，单位取 volumeUom
- `volumeUom` (`string`): 体积单位
- `freightClass` (`number`): 货物等级
- `linearValue` (`number`): 线性尺寸值
- `labelUrl` (`string`): 面单标签地址
- `labelFormat` (`string`): 面单标签格式

#### `ShippingOrderQuoteRequest`
运单询价请求。四个筛选条件都是「空表示不限」，同时给则取交集。
- `carrierIds` (`string (int64)[]`): 只问这些 OMS 承运商
- `deliveryServiceIds` (`string (int64)[]`): 只问归到这些运输档位的服务
- `shippingAccountIds` (`string (int64)[]`): 只问这些发货账户
- `installationCodes` (`string[]`): 只问这些物流连接
- `signatureType` (`string`): 格式: `NONE|SIGNATURE|ADULT_SIGNATURE`；签收要求，可空：NONE / SIGNATURE / ADULT_SIGNATURE

#### `ShippingOrderQuoteResult`
一轮询价的结果：报价清单加上每条连接的受理情况。 查历史轮次时只有报价，连接情况为空——那是询价当下的事，不落库。
- `quoteRound` (`int32`): 轮次；一次都没询过为 0
- `rates` (`ShippingOrderRateResult[]`): 报价，按金额升序
- `connections` (`ShippingOrderQuoteResult.ConnectionOutcome[]`): 本轮各连接的受理情况

#### `ShippingOrderQuoteResult.ConnectionOutcome`
一条连接在本轮的受理情况。
- `installationCode` (`string`): 连接编码
- `installationName` (`string`): 连接展示名
- `status` (`string`): OK 正常应答 / FAILED 调不通 / UNSUPPORTED 连接没装好或插件不支持询价 / DEACTIVATED 商户在连接中心关着这条连接，没有向它询价
- `message` (`string`): FAILED / UNSUPPORTED / DEACTIVATED 的说明，可空
- `messages` (`string[]`): 插件附带的说明（如「地址不在服务范围」「账户被限流」），解释为什么有些服务没出价，可空

#### `ShippingOrderRateResult`
一条报价。
- `id` (`string (int64)`): 报价主键，雪花 ID
- `quoteRound` (`int32`): 所属询价轮次
- `installationCode` (`string`): 报价来自哪条物流连接
- `installationName` (`string`): 连接的展示名
- `shippingAccountId` (`string (int64)`): 发货账户 id
- `accountName` (`string`): 发货账户展示名（询价时快照）
- `shippingServiceId` (`string (int64)`): 运输服务 id
- `serviceName` (`string`): 运输服务名称（询价时快照）
- `carrierId` (`string (int64)`): 归一后的 OMS 承运商 id，可空
- `carrierCode` (`string`): 承运商编码，可空
- `carrierNameZh` (`string`): 承运商中文名，可空
- `carrierNameEn` (`string`): 承运商英文名，可空
- `deliveryServiceId` (`string (int64)`): 归一后的运输档位 id，可空
- `deliveryServiceCode` (`string`): 档位编码，可空
- `deliveryServiceNameZh` (`string`): 档位中文名，可空
- `deliveryServiceNameEn` (`string`): 档位英文名，可空
- `amount` (`number`): 金额
- `currency` (`string`): 币种
- `estimatedDays` (`int32`): 预计天数，可空
- `durationTerms` (`string`): 时效说明原文，可空
- `expiresAt` (`string (date-time)`): 报价过期时刻，UTC，可空
- `negotiated` (`boolean`): 金额是不是协议价：true 协议价 / false 公开价 / 空表示上游不区分
- `labelFormats` (`string[]`): 按这条报价买面单能拿到哪些格式（PDF_4X6 / PDF / PNG / ZPL）， 空表示插件没报，此时不限制商户选哪种
- `selected` (`boolean`): 是否已按它买了面单
- `createTime` (`string (date-time)`): 询价时刻

#### `ShippingOrderReferenceResult`
运单关联单据。
- `id` (`string (int64)`): 主键，雪花 ID
- `orderNo` (`string`): OMS 运单号
- `refType` (`string`): 关联单据类型：OUTBOUND 出库单 / WMS_SHIPMENT 仓库发货票 / CHANNEL_ORDER 渠道订单
- `refNo` (`string`): 关联单据号：出库单为 OMS 出库单号，渠道订单为渠道订单 ID
- `refLineNo` (`string`): 关联单据行号
- `relationType` (`string`): 关联关系类型：FULFILLMENT / REFERENCE
- `channelNo` (`string`): 渠道订单关联的销售渠道 id；登记插件认不出渠道时为空
- `referenceNo` (`string`): 外部参考号
- `salesOrderId` (`string (int64)`): 渠道订单关联对到的 OMS 销售订单 id，读取时现查；没导入或认不出渠道为空
- `salesOrderNo` (`string`): 对到的 OMS 销售订单号
- `salesOrderArchived` (`boolean`): Whether the linked sales order is archived and only its historical summary is available.

#### `ShippingOrderShipmentResult`
运单所含的一个发货批次，取自出库模块的发货批次与出库单。
- `outboundOrderId` (`string (int64)`): 所属出库单主键（合并发货的是合并主单）
- `outboundOrderNo` (`string`): 出库单号，例：OB-20261023-00007
- `purchaseOrderNo` (`string`): 出库单的采购单号，可空
- `externalShipmentId` (`string`): 仓库发货票号，例：DN-145-1
- `shipNoticeNo` (`string`): 发货通知编号，例：OB-20261023-00007-S1，可空
- `stopNo` (`string`): 所在站点编号，例：DL-1；小包运单为空
- `bolNo` (`string`): 本批次的提单号，可空
- `palletQty` (`int32`): 托盘数
- `cartonQty` (`int32`): 箱数，可空
- `totalWeight` (`number`): 总重量，与 totalWeightUom 配对，可空
- `totalWeightUom` (`string`): 重量单位，可空
- `shippedAt` (`string (date-time)`): 实际发货时间（UTC）
- `outboundOrderArchived` (`boolean`): Whether the outbound order is archived and only its historical summary is available.
- `outboundOrderRemoved` (`boolean`): Whether the outbound order was deleted after being archived. Only its number remains available.

#### `ShippingOrderStopResult`
运单站点。
- `id` (`string (int64)`): 站点主键，雪花 ID
- `orderNo` (`string`): OMS 统一运单号
- `stopNo` (`string`): 站点编号，同一运单下唯一
- `stopType` (`string`): 站点类型，如 PICKUP / DELIVERY / TRANSFER
- `sequence` (`int32`): 站点顺序，从小到大执行
- `stopStatus` (`string`): 站点状态，如 PLANNED / ARRIVED / DEPARTED
- `addressSnapshotId` (`string (int64)`): 运单地址快照 ID
- `addressId` (`string (int64)`): 地址主数据 ID
- `contactName` (`string`): 站点联系人
- `contactPhone` (`string`): 站点联系电话
- `contactEmail` (`string`): 站点联系邮箱
- `appointmentStartAt` (`string (date-time)`): 预约窗口开始时间
- `appointmentEndAt` (`string (date-time)`): 预约窗口结束时间
- `plannedArrivalAt` (`string (date-time)`): 计划到达时间
- `actualArrivalAt` (`string (date-time)`): 实际到达时间
- `plannedDepartureAt` (`string (date-time)`): 计划离开时间
- `actualDepartureAt` (`string (date-time)`): 实际离开时间
- `note` (`string`): 站点备注

#### `ShippingOrderSummaryResult`
运单主表摘要。
- `id` (`string (int64)`): 运单主键，雪花 ID
- `orderNo` (`string`): OMS 统一运单号
- `parentOrderNo` (`string`): 父运单号
- `businessType` (`string`): 运单业务用途：OUTBOUND / MANUAL
- `status` (`string`): 运单主状态：CREATED / SHIPPED / IN_TRANSIT / DELIVERED / EXCEPTION / CANCELLED / CLOSED / FORCE_CLOSED
- `bookingStatus` (`string`): 订舱子状态
- `tenderStatus` (`string`): 抛单子状态
- `exceptionStatus` (`string`): 异常摘要状态
- `primarySourceType` (`string`): 主要来源单据类型，如 OUTBOUND
- `primarySourceNo` (`string`): 主要来源单据号
- `shipMethod` (`string`): 运输方式：SP / LTL / TL / WILL_CALL；上游回报未携带时为空
- `freightTerm` (`string`): 运费条款，如 PREPAID
- `carrierScac` (`string`): 承运商 SCAC，仓库回报原码
- `carrierName` (`string`): 承运商名称，仓库回报原文
- `carrierServiceCode` (`string`): 承运商服务代码
- `carrierServiceName` (`string`): 承运商服务名称
- `locationId` (`string (int64)`): 发运仓库 id；纯运输单无仓库轴时为空
- `omsCarrierId` (`string (int64)`): 本单 OMS 主承运商 id；反查认不出为空，界面回退展示原码
- `omsCarrierCode` (`string`): OMS 承运商编码，与 id 成对，主数据被删或不可见时为空
- `omsCarrierNameZh` (`string`): OMS 承运商中文名
- `omsCarrierNameEn` (`string`): OMS 承运商英文名
- `omsDeliveryServiceId` (`string (int64)`): 本单 OMS 配送服务档位 id；仓库回报不携带这根轴，仓库来源的单恒空
- `omsDeliveryServiceCode` (`string`): OMS 配送服务档位编码
- `omsDeliveryServiceNameZh` (`string`): OMS 配送服务档位中文名
- `omsDeliveryServiceNameEn` (`string`): OMS 配送服务档位英文名
- `shippingAccountNo` (`string`): 物流账号或承运商账号
- `trackingNo` (`string`): 主 tracking 号
- `trackingNos` (`string[]`): 全部 tracking 号列表
- `bolNo` (`string`): BOL 编号
- `masterBolNo` (`string`): Master BOL 编号
- `proNo` (`string`): PRO 编号
- `loadNo` (`string`): 装载编号
- `shipFromAddressId` (`string (int64)`): 发货地址 ID
- `shipToAddressId` (`string (int64)`): 收货地址 ID
- `billToAddressId` (`string (int64)`): 账单地址 ID
- `plannedShipAt` (`string (date-time)`): 计划发货时间
- `actualShipAt` (`string (date-time)`): 实际发货时间
- `requestedPickupStartAt` (`string (date-time)`): 预约提货开始时间
- `requestedPickupEndAt` (`string (date-time)`): 预约提货结束时间
- `actualPickupAt` (`string (date-time)`): 实际提货时间
- `plannedDeliveryAt` (`string (date-time)`): 计划送达时间
- `actualDeliveryAt` (`string (date-time)`): 实际送达时间
- `mabdStartAt` (`string (date-time)`): 最早可到达时间
- `mabdEndAt` (`string (date-time)`): 最晚可到达时间
- `packageQty` (`int32`): 包裹数量摘要
- `palletQty` (`int32`): 托盘数量摘要
- `lineQty` (`int32`): 货品行数量摘要
- `totalWeight` (`number`): 总重量，单位取 weightUom
- `weightUom` (`string`): 重量单位，如 LB / KG
- `totalVolume` (`number`): 总体积，单位取 volumeUom
- `volumeUom` (`string`): 体积单位
- `estimatedAmount` (`number`): 预估运费金额，币种取 currency
- `actualAmount` (`number`): 实际运费金额，币种取 currency
- `currency` (`string`): 币种
- `source` (`string`): 创建来源：WMS 仓库发货回报建的 / MANUAL 手工建的 / PLUGIN 插件登记建的
- `sourceVersion` (`string (int64)`): 来源版本号，用于乱序控制
- `ext` (`map<string, object>`): 主表扩展字段
- `remark` (`string`): 备注
- `installationCode` (`string`): 这张单现在经哪条物流连接办（作废面单、查轨迹走它）：物流插件重装认领了旧账户时 为账户现在所属的连接，否则为买面单用的连接；没经 OMS 交易过为空
- `shippingAccountId` (`string (int64)`): 买面单用的发货账户 id
- `shippingServiceId` (`string (int64)`): 买面单用的运输服务 id
- `externalShipmentId` (`string`): 上游运单标识
- `labelPurchasedAt` (`string (date-time)`): 面单生效时刻（购买成功或手动上传完成），UTC
- `labelRefundable` (`boolean`): 面单能否经本平台退邮资；false 时作废只标记、邮资要商户自行申请
- `labelSource` (`string`): 当前面单（作废后为最近一张）的来源：PURCHASED 经物流连接购买 / UPLOADED 手动上传 / CHANNEL 经 OMS 在销售渠道买到 / PLUGIN 在插件或仓库侧开出、由插件登记带来；从未有过面单为空
- `labelPushStatus` (`string`): 面单推送到仓库的状态：空 无需推送 / PENDING 待推送 / PUSHED 已推送 / FAILED 推送失败 / NOT_SUPPORTED 仓库不支持
- `labelPushError` (`string`): 推送失败的原因，已按请求语言翻译；没失败为空
- `labelPushedAt` (`string (date-time)`): 面单最近一次推到仓库的时刻，UTC
- `labelPushOrderNo` (`string`): 面单推到的仓库出库单号，例：DN-3674270；没推过为空
- `lastTrackedAt` (`string (date-time)`): 最近一次收到插件轨迹信息的时刻，UTC；页面上「最后同步于」显示的就是它
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 最后更新时间
- `exceptionReason` (`string`): 标异常的原因，已按请求语言翻译（人工填的原文原样返回）；没标过为空， 例：出库单取消后作废面单没成、承运商轨迹报异常
- `labelTodo` (`string`): 挂着的面单待办：VOID_FAILED 出库单取消后面单没能作废（可重试作废、本地标记作废）/ PURCHASE_UNVERIFIED 取消前那次购买的结果核不清（核对后点已核实）；没挂为空，原因见 exceptionReason
- `registrantInstallationCode` (`string`): 登记这张运单的插件安装实例编码；不是插件登记的为空
- `registrantName` (`string`): 登记插件的显示名；插件已卸载查不到时为空
- `registrantShipmentId` (`string`): 登记插件给的外部运单标识
- `ownerInstallationCode` (`string`): 归属插件：负责跟踪这张运单轨迹的插件安装实例编码，「立即更新 / 重新跟踪」只请它； 没记的老单里仓库回报建的按发货仓所属插件兜底；手动上传的面单等没有归属为空
- `trackingStatus` (`string`): 插件报的跟踪状态：TRACKING 跟踪中 / STOPPED 已停止；插件还没报过为空
- `trackingStopReason` (`string`): 停止跟踪的原因：DELIVERED 已送达 / RETURNED 退回发货方 / CANCELLED 已取消 / LOST 已丢失 / NO_INFO_TIMEOUT 一直查不到轨迹 / NO_PROGRESS_TIMEOUT 轨迹长期没有进展
- `trackingBlocker` (`string`): 插件查不了轨迹的原因：AUTH_FAILED 授权失效 / QUOTA_EXCEEDED 额度不足 / UNSUPPORTED 服务方不支持 / PROVIDER_ERROR 服务方故障；没受阻为空
- `trackingObservedAt` (`string (date-time)`): 这份跟踪概况是插件在什么时刻查到的，UTC
- `packageProgress` (`ShippingOrderPackageProgressResult`): 单件送达进度，与列表同一口径；插件一件都没报过单件状态时为空

#### `ShippingOrderTabCountsResult`
运单列表页签计数：按状态的分布这份原料，不是「每个页签一个数字」。 哪个状态归哪个页签由前端按自己的页签清单取，与点进该页签后查列表用的状态同源。
- `total` (`int64 (number | string)`): 本商户名下运单总数（不分状态）
- `exceptionCount` (`int64 (number | string)`): 挂着未关闭异常旗（exception_status = OPEN）的单数，供「异常」页签。 异常旗与主状态是两根独立的轴：承运商报投递异常时只挂旗、主状态照常在途， 所以这个数不是 byStatus 里 EXCEPTION 那一档，两者也不互斥
- `byStatus` (`map<string, int64 (number | string)>`): 各状态的单数；某状态一条单都没有时不出现在这里
- `byLabelStatus` (`map<string, string (int64)>`): 主状态为 CREATED 的单按面单状态的分布：NONE 未询价 / QUOTED / BOOKED / VOIDED； 供「待买面单 / 面单已买」两个页签取数，其他主状态下面单状态没有页签意义故不分

#### `ShippingOrderTrackingEventResult`
运单轨迹事件结果。
- `id` (`string (int64)`): 轨迹事件主键，雪花 ID
- `orderNo` (`string`): OMS 统一运单号
- `trackingNo` (`string`): Tracking 号
- `packageNo` (`string`): 关联包裹号
- `palletNo` (`string`): 关联托盘号
- `legNo` (`string`): 关联运输分段号
- `stopNo` (`string`): 关联站点号
- `eventCode` (`string`): 轨迹事件编码，如 STATUS_SHIPPED
- `eventName` (`string`): 轨迹事件名称，如 已发运
- `eventStatus` (`string`): 标准化轨迹状态，如 SHIPPED
- `eventAt` (`string (date-time)`): 轨迹事件发生时间，口径看 eventTimePrecision：精确时刻与 NONE 为 UTC，LOCAL 为事发地墙钟，DATE 只有日期
- `timezone` (`string`): 事件发生地时区
- `location` (`string`): 事件发生地点描述
- `city` (`string`): 城市
- `state` (`string`): 州或省
- `country` (`string`): 国家
- `postalCode` (`string`): 邮编
- `source` (`string`): 轨迹来源，如 MANUAL
- `sourceEventId` (`string`): 来源系统事件 ID
- `rawPayload` (`map<string, object>`): 外部轨迹原始报文；跟踪操作记录里的失败原因已按请求语言翻译
- `eventTimePrecision` (`string`): 事件时间的精度：LOCAL 只有当地时间 / DATE 只到日期 / NONE 插件没给、用收到时刻顶替；空为精确时刻
- `creatorName` (`string`): 操作人姓名：只给人工登记（MANUAL）与跟踪操作留痕（TRACKING_REFRESH / TRACKING_RESUME）的事件； 其余事件的写入人是框架按当前登录用户自动填的，不代表真实操作人，一律为空；反查不到也为空

#### `ShippingOrderUpdateRequest`
编辑运单请求。 header 字段全部可选，null 表示不修改。children 为全量替换语义：传了就整体替换，null 表示不动。
- `shipMethod` (`string`): 格式: `SP|LTL|TL|WILL_CALL`；运输方式：SP / LTL / TL / WILL_CALL
- `freightTerm` (`string`): 运费条款，如 PREPAID
- `carrierScac` (`string`): 承运商 SCAC
- `carrierName` (`string`): 承运商名称
- `carrierServiceCode` (`string`): 承运商服务代码
- `carrierServiceName` (`string`): 承运商服务名称
- `shippingAccountNo` (`string`): 物流账号或承运商账号
- `trackingNo` (`string`): 主 tracking 号
- `bolNo` (`string`): BOL 编号
- `masterBolNo` (`string`): Master BOL 编号
- `proNo` (`string`): PRO 编号
- `loadNo` (`string`): 装载编号
- `plannedShipAt` (`string (date-time)`): 计划发货时间
- `requestedPickupStartAt` (`string (date-time)`): 预约提货开始时间
- `requestedPickupEndAt` (`string (date-time)`): 预约提货结束时间
- `plannedDeliveryAt` (`string (date-time)`): 计划送达时间
- `mabdStartAt` (`string (date-time)`): 最早可到达时间
- `mabdEndAt` (`string (date-time)`): 最晚可到达时间
- `totalWeight` (`number`): 总重量，单位取 weightUom
- `weightUom` (`string`): 重量单位，如 LB / KG
- `totalVolume` (`number`): 总体积，单位取 volumeUom
- `volumeUom` (`string`): 体积单位
- `estimatedAmount` (`number`): 预估运费金额，币种取 currency
- `currency` (`string`): 币种
- `remark` (`string`): 备注
- `addresses` (`ShippingOrderCreateRequest.AddressItem[]`): 运单地址列表，全量替换
- `lines` (`ShippingOrderCreateRequest.LineItem[]`): 运单货品行列表，全量替换，传了则至少 1 条
- `references` (`ShippingOrderCreateRequest.ReferenceItem[]`): 运单业务引用列表，全量替换
- `packages` (`ShippingOrderCreateRequest.PackageItem[]`)

#### `ShippingTrackingActionResult`
跟踪操作（立即更新、重新跟踪）的结果。
- `mode` (`string`): REQUESTED 已请插件去查，结果稍后经上报回来 / SYNCED 插件还不支持跟踪操作，OMS 同步拉了一次
- `outcome` (`string`): REQUESTED 时插件的回答：ACCEPTED 已受理 / DEFERRED 稍后再查；SYNCED 时为空
- `deferReason` (`string`): DEFERRED 时的原因：RATE_LIMITED / QUOTA_EXCEEDED / ALREADY_QUEUED，可空
- `nextAttemptAt` (`string (date-time)`): DEFERRED 时预计什么时候去查（UTC），可空
- `advanced` (`boolean`): SYNCED 时主状态有没有被这次拉取推进

#### `ShipShippingOrderRequest`
运单发运请求。发运时刻取运单已有值或当前时间，不接受调用方指定。
- `trackingNo` (`string`): 主 tracking 号，为空则保留运单原值
- `carrierName` (`string`): 承运商名称，为空则保留运单原值
- `bolNo` (`string`): BOL 编号，为空则保留运单原值
- `proNo` (`string`): PRO 编号，为空则保留运单原值

#### `UploadShippingLabelRequest`
手动上传面单请求：multipart 里名为 `request` 的 JSON 段。面单文件放在同一请求名为 `files` 的文件段里，与 `labels` 按顺序一一对应。
- `carrierId` (`string (int64)`): 面单所属承运商 id（OMS 承运商主数据），可空：不选沿用运单上的承运商
- `serviceName` (`string`): 长度: [0, 128]；运输服务名称，可空，例：USPS Ground Advantage
- `labelFormat*` (`string`): 格式: `PDF_4X6|PDF_4X8|PDF`；面单尺寸：PDF_4X6 热敏 4×6 / PDF_4X8 热敏 4×8 / PDF 信纸
- `labels*` (`UploadShippingLabelRequest.Label[]`): 每张面单对应的包裹与运单号，顺序与 files 一致

#### `UploadShippingLabelRequest.Label`
一张面单。
- `packageNo` (`string`): 长度: [0, 64]；对应的包裹号；运单还没有包裹时留空，按顺序新建
- `trackingNo*` (`string`): 长度: [0, 128]；面单上的运单号
