# 仓间调拨单

> 涵盖：调拨单 CRUD/审批/出入库执行/短收关闭、调拨选品。共 **22** 个端点、**26** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **调拨单选品**（2）
  - `GET /app-api/v1/transfer-orders/item-candidates` — 搜索选品候选
  - `POST /app-api/v1/transfer-orders/item-candidates/lookup` — 按编码精确查找选品候选
- **TransferOrder 调拨单**（20）
  - `GET /app-api/v1/transfer-orders` — 分页查询调拨单
  - `POST /app-api/v1/transfer-orders` — 创建调拨单草稿
  - `GET /app-api/v1/transfer-orders/{id}` — 调拨单详情（含行）
  - `PUT /app-api/v1/transfer-orders/{id}` — 编辑调拨单草稿
  - `DELETE /app-api/v1/transfer-orders/{id}` — 删除调拨单草稿
  - `POST /app-api/v1/transfer-orders/{id}/approve` — 审批通过并确认
  - `POST /app-api/v1/transfer-orders/{id}/cancel` — 取消调拨
  - `POST /app-api/v1/transfer-orders/{id}/close-short` — 短收关闭
  - `POST /app-api/v1/transfer-orders/{id}/companion-inbound-orders/{inboundOrderId}/cancel` — 取消配套入库单
  - `POST /app-api/v1/transfer-orders/{id}/confirm` — 确认调拨
  - `POST /app-api/v1/transfer-orders/{id}/inbound-orders/{inboundOrderId}/reassign` — 调拨的一张入库单换收货仓
  - `GET /app-api/v1/transfer-orders/{id}/legs` — 调拨单两腿执行
  - `POST /app-api/v1/transfer-orders/{id}/reject` — 审批驳回
  - `POST /app-api/v1/transfer-orders/{id}/retry-dispatch` — 重试下发出库腿
  - `POST /app-api/v1/transfer-orders/{id}/retry-inbound-dispatch` — 重试下发入库腿
  - `POST /app-api/v1/transfer-orders/{id}/submit` — 提交审批
  - `GET /app-api/v1/transfer-orders/{id}/timeline` — 调拨单时间线
  - `GET /app-api/v1/transfer-orders/settings` — 查询调拨配置
  - `PUT /app-api/v1/transfer-orders/settings` — 更新调拨配置
  - `GET /app-api/v1/transfer-orders/tab-counts` — 列表页签计数（一次返回各状态分布）

## 接口详情

### 调拨单选品

#### `GET /app-api/v1/transfer-orders/item-candidates` — 搜索选品候选
> 按商品名、规格、SKU、条码与调出仓货号匹配，多个词须同时命中；scope=AVAILABLE（默认）只列调出仓有可用量的商品，ALL 列全部；只列启用的商品，最多 50 条
- **Query 参数**:
  - `keyword` (`string`)
  - `fromLocationId` (`string (int64)`)
  - `toLocationId` (`string (int64)`)
  - `scope` (`string`): 枚举: `AVAILABLE | ALL`；默认: `"AVAILABLE"`
- **Response** (`RespData.data`): `TransferItemCandidatePageResult`

#### `POST /app-api/v1/transfer-orders/item-candidates/lookup` — 按编码精确查找选品候选
> 扫码与批量粘贴用；不受调出仓有货范围限制；一个编码命中多个商品时全部返回
- **Body** (`application/json`, 必填): `TransferItemLookupRequest`
- **Response** (`RespData.data`): `TransferItemLookupResult[]`

### TransferOrder 调拨单

#### `GET /app-api/v1/transfer-orders` — 分页查询调拨单
> statuses / fromLocationIds / toLocationIds 为多值 in 筛选；keyword 模糊匹配调拨单号 / 出库腿单号，多个词可重复传或用逗号分隔，任一命中即返回，最多 200 个；hasException=true 仅看有未清异常的单
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string[]`): repeat-key
  - `statuses` (`string[]`): repeat-key
  - `fromLocationIds` (`string (int64)[]`): repeat-key
  - `toLocationIds` (`string (int64)[]`): repeat-key
  - `hasException` (`boolean`)
- **Response** (`RespData.data`): `RespPage<TransferOrderResponse>`

#### `POST /app-api/v1/transfer-orders` — 创建调拨单草稿
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Body** (`application/json`, 必填): `TransferOrderCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/transfer-orders/{id}` — 调拨单详情（含行）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `TransferOrderResponse`

#### `PUT /app-api/v1/transfer-orders/{id}` — 编辑调拨单草稿
> 仅 DRAFT 可编辑，行整体替换
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `TransferOrderCreateRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/transfer-orders/{id}` — 删除调拨单草稿
> 仅 DRAFT 可删除，头行一并软删
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/transfer-orders/{id}/approve` — 审批通过并确认
> PENDING_APPROVAL 转 APPROVED：两端能力与商品配对校验、建出库腿（源仓占用入场，可用量不足拒绝，allowInsufficientStock=true 时照常建单）、事务提交后同步派单源仓，下发失败挂异常旗可重试。返回 true = 出库腿已下发；false = 下发未成功，异常保留（详情见出库单）
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `TransferOrderConfirmRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/transfer-orders/{id}/cancel` — 取消调拨
> 仅 APPROVED 且零发货可用：向出库腿发起撤单，撤单确认事件到达后转 CANCELLED（最终一致）；撤单被拒挂 CANCEL_REJECTED 异常旗。cancelShippingOrders 是对出库腿关联运单的选择，出库腿实际取消后才处理；force=true 时仓库没撤成也在 OMS 取消。出库腿取消后自动撤配套入库单，没撤成的留着
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `TransferOrderCancelRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/transfer-orders/{id}/close-short` — 短收关闭
> 发货与收货两轴均收口但逐行收货量未覆盖实发量时，运营显式核销缺口收口终态；缺口行落短收原因码
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `TransferOrderCloseShortRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/transfer-orders/{id}/companion-inbound-orders/{inboundOrderId}/cancel` — 取消配套入库单
> 仅已取消的调拨单可用：撤它留下的配套入库单。force=true 时仓库不同意或联系不上也在 OMS 取消，仓库可能照样收货；已开始收货的不能取消
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)，`inboundOrderId*` (`string (int64)`)
- **Body** (`application/json`, 可选): `TransferCompanionInboundCancelRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/transfer-orders/{id}/confirm` — 确认调拨
> 审批开关关闭时的直达入口：DRAFT 转 APPROVED，编排同审批通过；开关开启时草稿须走提交 / 审批。返回值同审批通过
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `TransferOrderConfirmRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/transfer-orders/{id}/inbound-orders/{inboundOrderId}/reassign` — 调拨的一张入库单换收货仓
> 只换这一张，调拨单上的调入仓不变
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)，`inboundOrderId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `InboundReassignFromSourceRequest`（见 `common-schemas.md`）
- **Response** (`RespData.data`): `InboundReassignCreateResponse`（见 `common-schemas.md`）

#### `GET /app-api/v1/transfer-orders/{id}/legs` — 调拨单两腿执行
> 出库腿 + 发运批次 + 每批次按凭证号配对的入库腿（ASN）；跨 BC 只读装配，与详情分开取，详情页先出主体再补执行信息
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `TransferOrderLegsResponse`

#### `POST /app-api/v1/transfer-orders/{id}/reject` — 审批驳回
> PENDING_APPROVAL 退回 DRAFT，原因落时间线
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `TransferOrderRejectRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/transfer-orders/{id}/retry-dispatch` — 重试下发出库腿
> 仅 APPROVED 且挂出库腿拒单 / 下发失败旗的单可重试；出库腿已由其他通道恢复时不再重发。返回 true = 出库腿已下发、异常已解除；false = 仍未下发成功，异常保留（详情见出库单）
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/transfer-orders/{id}/retry-inbound-dispatch` — 重试下发入库腿
> 仅未终态且挂入库单下发失败旗的单可重试：逐张重试下发被拒 / 失败的入库单。返回 true = 入库腿都已下发、异常已解除；false = 仍有入库单未下发成功，异常保留（详情见入库单）
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/transfer-orders/{id}/submit` — 提交审批
> 仅商户开启调拨审批开关时可用：DRAFT 转 PENDING_APPROVAL
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/transfer-orders/{id}/timeline` — 调拨单时间线
> 共享变更记录设施，按发生时刻升序
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `TransferOrderTimelineResponse[]`

#### `GET /app-api/v1/transfer-orders/settings` — 查询调拨配置
> 商户级；缺行按默认值（审批开关关闭）
- **Response** (`RespData.data`): `TransferOrderSettingResponse`

#### `PUT /app-api/v1/transfer-orders/settings` — 更新调拨配置
> version 乐观锁保护，并发修改返回冲突
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Body** (`application/json`, 必填): `TransferOrderSettingUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/transfer-orders/tab-counts` — 列表页签计数（一次返回各状态分布）
- **Response** (`RespData.data`): `TransferOrderTabCountsResponse`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `TransferItemCandidatePageResult`
调拨单选品候选的一页。
- `list` (`TransferItemCandidateResult[]`): 候选商品
- `truncated` (`boolean`): 还有更多没列出，提示继续输入缩小范围

#### `TransferItemCandidateResult`
Variant and stock context for a transfer. Bundles cannot be transferred.
- `masterVariantId` (`string (int64)`): 商品变体 id
- `productId` (`string (int64)`): 所属商品 id
- `sku` (`string`): 主数据 SKU
- `productName` (`string`): 商品名
- `variantName` (`string`): 变体名（常是规格组合）
- `optionValues` (`string[]`): 规格取值
- `imageUrl` (`string`): 商品图，没有为 null
- `barcode` (`string`): 条码，没有为 null
- `bundle` (`boolean`): 组套：没有自己的实物，不能调拨
- `inactive` (`boolean`): 商品已停用：照样能调拨
- `omsBaseUomCode` (`string`): OMS 基础单位编码，例 EA
- `origin` (`TransferItemCandidateResult.Origin`): 调出仓库存与单位
- `destination` (`TransferItemCandidateResult.Destination`): 调入仓参考在仓量；没选调入仓为 null

#### `TransferItemCandidateResult.Destination`
Reference stock at the receiving warehouse.
- `known` (`boolean`): 合计可信
- `onHand` (`number`): 在仓量（基础单位）
- `reason` (`string`): 读不到的原因，同 `Origin#status()`

#### `TransferItemCandidateResult.Origin`
Source availability and eligible warehouse units. Unknown stock is null.
- `status` (`string`): OK / NOT_MAPPED 没绑仓库货号 / ITEM_NOT_SYNCED 仓库商品未同步 / NOT_REPORTED 没上报库存 / UOM_MAPPING_MISSING 缺单位换算；多个货号时取第一个读不到的原因
- `warehouseSkus` (`string[]`): 绑定的仓库货号，按绑定先后
- `available` (`number`): 各货号可用量合计（基础单位）；任一货号读不到为 null
- `onHand` (`number`): 在仓量合计（基础单位）；同上
- `reserved` (`number`): 占用合计（仓库占用 + OMS 出库单占用，基础单位）；同上
- `defaultUomCode` (`string`): 不指定单位时确认会落定的单位（仓库默认单位，没有就基础单位）
- `units` (`TransferItemCandidateResult.Unit[]`): 可选单位（调出仓仓库单位），去重后按货号绑定先后

#### `TransferItemCandidateResult.Unit`
A source unit and the warehouse SKU selected for that unit. Pass the requested quantity unchanged.
- `uomCode` (`string`): 仓库单位编码，例 CS
- `name` (`string`): 仓库单位展示名
- `omsQtyPerUnit` (`number`): 1 个该单位折合多少 OMS 基础单位；缺换算为 null
- `isDefault` (`boolean`): 仓库默认单位
- `isBase` (`boolean`): 仓库基础单位
- `warehouseSku` (`string`): 选这个单位时确认会挑中的货号（同确认时的规则：有这个单位的货号里可用量最多的）
- `skuAvailable` (`number`): 该货号可用量（基础单位）；读不到为 null

#### `TransferItemLookupRequest`
调拨选品时按编码精确查找（扫码回车、批量粘贴）。
- `codes*` (`string[]`): 编码列表，最多 200 个；每个按 SKU、条码、调出仓货号完全相等（忽略大小写）匹配
- `fromLocationId` (`string (int64)`): 调出仓；空 = 不按调出仓货号匹配、不带调出仓库存
- `toLocationId` (`string (int64)`): 调入仓；空 = 不带调入仓参考在仓量

#### `TransferItemLookupResult`
按一个编码精确查找的结果（扫码、批量粘贴）。
- `code` (`string`): 查找的编码（去掉首尾空白）
- `candidates` (`TransferItemCandidateResult[]`): 命中的商品；可能 0 个或多个，多个时由使用者挑

#### `TransferCompanionInboundCancelRequest`
调拨单取消后，再次取消它留下的配套入库单；整个请求体可以不传。
- `force` (`boolean`): 仓库不同意或联系不上时是否只在 OMS 取消（仓库可能照样收货）；不传或 false 时仓库没撤成就报错

#### `TransferOrderCancelRequest`
取消调拨请求。
- `cancelShippingOrders` (`boolean`): 是否同步取消出库腿的关联运单并处理面单：true 取消（经 OMS 物流买的面单向承运商作废申请退款， 上传面单在 OMS 本地作废）/ false 保留；不传表示弹窗没给这个选项（没有可取消的运单）， 按默认处理。出库腿实际取消后才执行
- `force` (`boolean`): 仓库不同意撤单、没答复或核实不了时，是否只在 OMS 取消（仓库可能照样发货，由用户线下处理）；不传或 false 时仓库没撤成就报错、调拨单不取消

#### `TransferOrderCloseShortRequest`
短收关闭请求。
- `shortReasonCode` (`string`): 长度: [0, 64]；短收原因码（开放词表，可空；给定时落到全部缺口行）
- `note` (`string`): 核销备注（可空，落时间线）

#### `TransferOrderConfirmRequest`
确认 / 审批通过调拨单的请求，整个请求体可以不传。
- `allowInsufficientStock` (`boolean`): 调出仓可用量不足时是否仍然建出库单；不传或 false 时缺货报错、调拨单停在原状态

#### `TransferOrderCreateRequest`
Transfer draft with a source, a different destination and the complete line list.
- `fromLocationId*` (`string (int64)`): Transfer draft with a source, a different destination and the complete line list.
- `toLocationId*` (`string (int64)`)
- `expectedShipAt` (`string (date-time)`)
- `expectedArrivalAt` (`string (date-time)`)
- `omsCarrierId` (`string (int64)`)
- `shippingMethod*` (`string`): 枚举: `SP | LTL | TL | WILL_CALL`；格式: `SP|LTL|TL|WILL_CALL`
- `note` (`string`): 长度: [0, 1024]
- `lines*` (`TransferOrderCreateRequest.Line[]`)

#### `TransferOrderCreateRequest.Line`
One variant and source warehouse unit per line.
- `masterVariantId*` (`string (int64)`)
- `quantity*` (`int32`): 范围: [1, 2147483647]
- `uomCode` (`string`): 长度: [0, 32]；Source warehouse unit code. Omit to use the warehouse default at confirmation.
- `remark` (`string`): 长度: [0, 1024]

#### `TransferOrderLegsResponse`
调拨单两腿执行响应（雪花 ID 字段由框架全局 Long 转 String 序列化）。
- `outboundLeg` (`TransferOrderLegsResponse.OutboundLegResponse`): 出库腿，未确认建腿前为 null
- `batches` (`TransferOrderLegsResponse.BatchResponse[]`): 发运批次，按发生顺序
- `companionInbounds` (`TransferOrderLegsResponse.InboundLegResponse[]`): 配套入库单，不是收货腿

#### `TransferOrderLegsResponse.BatchLineResponse`
批次内的一行发货明细。
- `transferOrderLineId` (`string (int64)`)
- `lineNo` (`int32`)
- `sku` (`string`)
- `productName` (`string`)
- `itemName` (`string`)
- `uomCode` (`string`)
- `shippedQty` (`number`)

#### `TransferOrderLegsResponse.BatchResponse`
一个发运批次及其配对的入库腿。
- `externalShipmentId` (`string`)
- `shippedAt` (`string (date-time)`)
- `carrierName` (`string`)
- `trackingNumber` (`string`)
- `pairingState` (`string`)
- `inboundLeg` (`TransferOrderLegsResponse.InboundLegResponse`)
- `lines` (`TransferOrderLegsResponse.BatchLineResponse[]`)
- `packages` (`TransferOrderLegsResponse.PackageResponse[]`)

#### `TransferOrderLegsResponse.InboundLegResponse`
批次配对上的入库腿。`externalCode` 为仓库侧入库单号（RN），未下发为空。
- `inboundOrderId` (`string (int64)`)
- `orderNo` (`string`)
- `status` (`string`)
- `createTime` (`string (date-time)`)
- `receivedAt` (`string (date-time)`)
- `externalCode` (`string`)
- `archived` (`boolean`)
- `removed` (`boolean`)
- `locationId` (`string (int64)`): 实际收货仓，换过仓的和调入仓不同
- `reassigning` (`boolean`): 正在换仓，或换到一半停住了

#### `TransferOrderLegsResponse.OutboundLegResponse`
出库腿。`externalCode` 为仓库侧出库单号（DN），未下发为空。
- `outboundOrderId` (`string (int64)`)
- `orderNo` (`string`)
- `status` (`string`)
- `externalCode` (`string`)
- `archived` (`boolean`)
- `removed` (`boolean`)

#### `TransferOrderLegsResponse.PackageResponse`
包裹运单；仓库容器号可空，运单号非空。
- `packageNo` (`string`)
- `trackingNumber` (`string`)

#### `TransferOrderLineResponse`
调拨单行响应。imageUrl / itemName / variantName / optionValues 读时从商品主数据取，见 TransferOrderLineView。
- `id` (`string (int64)`)
- `lineNo` (`int32`)
- `masterVariantId` (`string (int64)`)
- `sku` (`string`)
- `productName` (`string`)
- `barcode` (`string`)
- `fromExternalItemId` (`string`)
- `toExternalItemId` (`string`)
- `plannedQty` (`number`)
- `uomCode` (`string`)
- `baseQty` (`number`)
- `baseUomCode` (`string`)
- `shippedQty` (`number`)
- `acceptedQty` (`number`)
- `rejectedQty` (`number`)
- `unreceivedQty` (`number`)
- `shortReasonCode` (`string`)
- `remark` (`string`)
- `imageUrl` (`string`)
- `itemName` (`string`)
- `variantName` (`string`)
- `optionValues` (`string[]`)

#### `TransferOrderRejectRequest`
审批驳回请求。
- `reason` (`string`): 驳回原因，可空；落时间线摘要

#### `TransferOrderResponse`
- `id` (`string (int64)`)
- `transferNo` (`string`)
- `fromLocationId` (`string (int64)`)
- `fromLocationName` (`string`)
- `toLocationId` (`string (int64)`)
- `toLocationName` (`string`)
- `status` (`string`)
- `shippingProgress` (`string`)
- `receivingProgress` (`string`)
- `exceptionFlag` (`int32`)
- `exceptionType` (`string`)
- `exceptionReason` (`string`)
- `exceptionAt` (`string (date-time)`)
- `asnMode` (`string`)
- `outboundOrderId` (`string (int64)`)
- `outboundOrderNo` (`string`)
- `outboundExternalCode` (`string`)
- `expectedShipAt` (`string (date-time)`)
- `expectedArrivalAt` (`string (date-time)`)
- `submittedAt` (`string (date-time)`)
- `approvedAt` (`string (date-time)`)
- `firstShippedAt` (`string (date-time)`)
- `fullyShippedAt` (`string (date-time)`)
- `fullyReceivedAt` (`string (date-time)`)
- `closedAt` (`string (date-time)`)
- `cancelledAt` (`string (date-time)`)
- `omsCarrierId` (`string (int64)`)
- `shippingMethod` (`string`)
- `trackingNo` (`string`)
- `totalPlannedQty` (`number`)
- `totalShippedQty` (`number`)
- `totalReceivedQty` (`number`)
- `note` (`string`)
- `createTime` (`string (date-time)`)
- `lines` (`TransferOrderLineResponse[]`): 行清单；列表页为 null

#### `TransferOrderSettingResponse`
调拨配置响应。
- `approvalEnabled` (`boolean`): 调拨审批开关

#### `TransferOrderSettingUpdateRequest`
调拨配置更新请求。
- `approvalEnabled*` (`boolean`): 调拨审批开关

#### `TransferOrderTabCountsResponse`
Merchant-wide transfer counts before list filters.
- `total` (`int64 (number | string)`): Merchant-wide transfer counts before list filters.
- `exceptionCount` (`int64 (number | string)`): Transfers with an unresolved exception, regardless of status.
- `byStatus` (`map<string, int64 (number | string)>`): Counts keyed by transfer status. Missing statuses have zero transfers.

#### `TransferOrderTimelineResponse`
调拨单时间线条目响应。
- `id` (`string (int64)`)
- `action` (`string`)
- `summary` (`string`)
- `detail` (`map<string, object>`)
- `actorType` (`string`)
- `actor` (`string`)
- `actorName` (`string`): 操作人姓名：actor 是真人用户 id 时反查 IAM 得到，反查不到为 null（前端回落「手工」）
- `actorEmail` (`string`): 操作人邮箱：与 actorName 同源，前端挂 hover 提示区分重名；反查不到为 null
- `occurredAt` (`string (date-time)`)
