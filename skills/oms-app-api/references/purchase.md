# 采购订单、到货批次、验收与供货关系

> 涵盖：采购单全生命周期、采购选品、到货批次、到货验收与对账、采购费用类型、商品供货关系。共 **44** 个端点、**39** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **采购单选品**（3）
  - `GET /app-api/v1/purchase-orders/item-candidates` — 搜索选品候选
  - `POST /app-api/v1/purchase-orders/item-candidates/lookup` — 按编码精确查找选品候选
  - `POST /app-api/v1/purchase-orders/item-candidates/quotes` — 批量取价
- **Product Supplier 商品供货关系**（4）
  - `GET /app-api/v1/product-suppliers` — 分页查询商品供货关系列表
  - `POST /app-api/v1/product-suppliers` — 新建商品供货关系及阶梯报价
  - `GET /app-api/v1/product-suppliers/{id}` — 获取商品供货关系详情
  - `PUT /app-api/v1/product-suppliers/{id}` — 更新商品供货关系及阶梯报价
- **Purchase 采购订单**（22）
  - `GET /app-api/v1/purchase-orders` — 分页查询采购单
  - `POST /app-api/v1/purchase-orders` — 创建采购单
  - `GET /app-api/v1/purchase-orders/{id}` — 获取采购单详情
  - `PUT /app-api/v1/purchase-orders/{id}` — 编辑草稿或提交采购修改
  - `DELETE /app-api/v1/purchase-orders/{id}` — 运营删除采购单
  - `POST /app-api/v1/purchase-orders/{id}/approve` — 批准采购单或待审修改
  - `POST /app-api/v1/purchase-orders/{id}/cancel` — 取消采购单
  - `POST /app-api/v1/purchase-orders/{id}/close-remaining` — 短收关闭采购单剩余未收数量
  - `POST /app-api/v1/purchase-orders/{id}/financial-close` — 财务关闭采购单
  - `POST /app-api/v1/purchase-orders/{id}/mark-confirmed` — 标记采购单已由供应商确认
  - `POST /app-api/v1/purchase-orders/{id}/mark-sent` — 标记采购单已发送给供应商
  - `POST /app-api/v1/purchase-orders/{id}/order` — 草稿采购单下单
  - `POST /app-api/v1/purchase-orders/{id}/place` — 草稿采购单下单
  - `POST /app-api/v1/purchase-orders/{id}/reject` — 驳回采购单或待审修改
  - `POST /app-api/v1/purchase-orders/{id}/reopen` — 重新打开已完成或已财务关闭的采购单
  - `POST /app-api/v1/purchase-orders/{id}/submit` — 草稿采购单下单
  - `GET /app-api/v1/purchase-orders/{id}/timeline` — 查询采购单时间线
  - `POST /app-api/v1/purchase-orders/{id}/withdraw` — 撤回待审批采购单或待审修改
  - `GET /app-api/v1/purchase-orders/resolve-price` — 按供应商/SKU/数量试算采购单价
  - `GET /app-api/v1/purchase-orders/settings` — 获取采购管理商户配置
  - `PUT /app-api/v1/purchase-orders/settings` — 更新采购管理商户配置
  - `GET /app-api/v1/purchase-orders/tab-counts` — 采购单列表页签计数
- **Purchase Arrival Batch 采购到货批次**（9）
  - `GET /app-api/v1/purchase-arrival-batches` — 分页查询采购到货批次列表
  - `POST /app-api/v1/purchase-arrival-batches` — 创建采购到货批次
  - `GET /app-api/v1/purchase-arrival-batches/{id}` — 获取采购到货批次详情
  - `PUT /app-api/v1/purchase-arrival-batches/{id}` — 编辑采购到货批次
  - `POST /app-api/v1/purchase-arrival-batches/{id}/cancel` — 取消采购到货批次
  - `POST /app-api/v1/purchase-arrival-batches/{id}/confirm` — 确认采购到货批次（生成入库单）
  - `POST /app-api/v1/purchase-arrival-batches/{id}/reassign` — 到货批次换收货仓
  - `GET /app-api/v1/purchase-arrival-batches/{id}/timeline` — 查询采购到货批次时间线
  - `GET /app-api/v1/purchase-arrival-batches/by-purchase-order/{orderId}` — 按采购单 ID 查询到货批次列表
- **Purchase Fee Type 采购费用类型**（2）
  - `GET /app-api/v1/purchase-fee-types` — 查询采购费用类型字典列表
  - `PUT /app-api/v1/purchase-fee-types/{code}` — 保存或更新采购费用类型
- **Purchase Receipt 采购到货验收**（4）
  - `GET /app-api/v1/purchase-orders/{orderId}/receipts` — 查看采购实收及验收
  - `POST /app-api/v1/purchase-orders/{orderId}/receipts/{inboundLineId}/acceptance` — 明确接受或撤销接受破损数量
  - `GET /app-api/v1/purchase-orders/{orderId}/receipts/allocations` — 查看收货计价分配
  - `POST /app-api/v1/purchase-orders/{orderId}/receipts/reconcile` — 反查仓库事实重算采购验收与计价分配

## 接口详情

### 采购单选品

#### `GET /app-api/v1/purchase-orders/item-candidates` — 搜索选品候选
> 按商品名、规格、SKU、条码与当前供应商的供应商货号匹配，多个词须同时命中；scope=SUPPLIER（默认）只列该供应商启用的供货商品，ALL 列全部；只列启用的商品，最多 50 条
- **Query 参数**:
  - `keyword` (`string`)
  - `supplierId` (`string (int64)`)
  - `warehouseId` (`string (int64)`)
  - `scope` (`string`): 枚举: `SUPPLIER | ALL`；默认: `"SUPPLIER"`
- **Response** (`RespData.data`): `PurchaseItemCandidatePageResult`

#### `POST /app-api/v1/purchase-orders/item-candidates/lookup` — 按编码精确查找选品候选
> 扫码与批量粘贴用；不受供货范围限制；一个编码命中多个商品时全部返回
- **Body** (`application/json`, 必填): `PurchaseItemLookupRequest`
- **Response** (`RespData.data`): `PurchaseItemLookupResult[]`

#### `POST /app-api/v1/purchase-orders/item-candidates/quotes` — 批量取价
> 每项按实际数量、单位与单行取价同口径，附价格阶梯；结果与 items 一一对应，取不了价的项 price 为空
- **Body** (`application/json`, 必填): `PurchaseItemQuoteRequest`
- **Response** (`RespData.data`): `PurchaseItemQuoteResult[]`

### Product Supplier 商品供货关系

#### `GET /app-api/v1/product-suppliers` — 分页查询商品供货关系列表
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `masterVariantId` (`string (int64)`)
  - `supplierId` (`string (int64)`)
  - `source` (`string`)
- **Response** (`RespData.data`): `RespPage<ProductSupplierResponse>`

#### `POST /app-api/v1/product-suppliers` — 新建商品供货关系及阶梯报价
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Body** (`application/json`, 必填): `ProductSupplierRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/product-suppliers/{id}` — 获取商品供货关系详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `ProductSupplierResponse`

#### `PUT /app-api/v1/product-suppliers/{id}` — 更新商品供货关系及阶梯报价
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `ProductSupplierRequest`
- **Response** (`RespData.data`): `string (int64)`

### Purchase 采购订单

#### `GET /app-api/v1/purchase-orders` — 分页查询采购单
> keyword 模糊匹配采购单号 / 外部单号 / 参考号 / 供应商名称，多个词可重复传或用逗号分隔，任一命中即返回，最多 200 个；archiveScope 归档范围 ACTIVE 未归档（默认）/ ARCHIVED 已归档 / ALL 全部
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string[]`): repeat-key
  - `status` (`string`)
  - `supplierId` (`string (int64)`)
  - `warehouseId` (`string (int64)`)
  - `expectedArrivalAtFrom` (`string (date-time)`)
  - `expectedArrivalAtTo` (`string (date-time)`)
  - `sourceChannel` (`string`)
  - `externalCode` (`string`)
  - `receiptStatus` (`string`)
  - `invoiceStatus` (`string`)
  - `paymentStatus` (`string`)
  - `vendorCommStatus` (`string`)
  - `receiptException` (`boolean`)
  - `archiveScope` (`string`): 枚举: `ACTIVE | ARCHIVED | ALL`
- **Response** (`RespData.data`): `RespPage<PurchaseOrderResponse>`

#### `POST /app-api/v1/purchase-orders` — 创建采购单
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Body** (`application/json`, 必填): `PurchaseOrderCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/purchase-orders/{id}` — 获取采购单详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `PurchaseOrderResponse`

#### `PUT /app-api/v1/purchase-orders/{id}` — 编辑草稿或提交采购修改
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `PurchaseOrderCreateRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/purchase-orders/{id}` — 运营删除采购单
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**:
  - `version*` (`int32`)
  - `expectedMode*` (`string`): 枚举: `DELETE | ARCHIVE`（逻辑删除或归档，须与详情返回的 removalMode 一致）
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/purchase-orders/{id}/approve` — 批准采购单或待审修改
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `PurchaseOrderStatusChangeRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/purchase-orders/{id}/cancel` — 取消采购单
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `PurchaseOrderStatusChangeRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/purchase-orders/{id}/close-remaining` — 短收关闭采购单剩余未收数量
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `PurchaseOrderStatusChangeRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/purchase-orders/{id}/financial-close` — 财务关闭采购单
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `PurchaseOrderStatusChangeRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/purchase-orders/{id}/mark-confirmed` — 标记采购单已由供应商确认
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/purchase-orders/{id}/mark-sent` — 标记采购单已发送给供应商
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/purchase-orders/{id}/order` — 草稿采购单下单
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等；与 `/place`、`/submit` 映射到同一动作，推荐使用 `/order`
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/purchase-orders/{id}/place` — 草稿采购单下单
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等；与 `/order`、`/submit` 等价别名（推荐使用 `/order`）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/purchase-orders/{id}/reject` — 驳回采购单或待审修改
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `PurchaseOrderStatusChangeRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/purchase-orders/{id}/reopen` — 重新打开已完成或已财务关闭的采购单
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `PurchaseOrderStatusChangeRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/purchase-orders/{id}/submit` — 草稿采购单下单
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等；与 `/order`、`/place` 等价别名（推荐使用 `/order`）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/purchase-orders/{id}/timeline` — 查询采购单时间线
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `PurchaseOrderTimelineResponse[]`

#### `POST /app-api/v1/purchase-orders/{id}/withdraw` — 撤回待审批采购单或待审修改
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/purchase-orders/resolve-price` — 按供应商/SKU/数量试算采购单价
- **Query 参数**:
  - `masterVariantId*` (`string (int64)`)
  - `supplierId` (`string (int64)`)
  - `warehouseId` (`string (int64)`)
  - `quantity*` (`number`)
  - `currency*` (`string`)
  - `uomCode` (`string`)
  - `date` (`string (date)`)
  - `quotedPriceId` (`string (int64)`)
- **Response** (`RespData.data`): `PurchasePriceResponse`

#### `GET /app-api/v1/purchase-orders/settings` — 获取采购管理商户配置
- **Response** (`RespData.data`): `PurchaseSettingResponse`

#### `PUT /app-api/v1/purchase-orders/settings` — 更新采购管理商户配置
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Body** (`application/json`, 必填): `PurchaseSettingRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/purchase-orders/tab-counts` — 采购单列表页签计数
> 一次返回本商户未归档采购单总数与各状态分布，各档只按页签自身条件统计，不含筛选器条件
- **Response** (`RespData.data`): `PurchaseOrderTabCountsResponse`

### Purchase Arrival Batch 采购到货批次

#### `GET /app-api/v1/purchase-arrival-batches` — 分页查询采购到货批次列表
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `supplierId` (`string (int64)`)
  - `warehouseId` (`string (int64)`)
  - `status` (`string`)
  - `from` (`string (date-time)`)
  - `to` (`string (date-time)`)
- **Response** (`RespData.data`): `RespPage<PurchaseArrivalBatchResponse>`

#### `POST /app-api/v1/purchase-arrival-batches` — 创建采购到货批次
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Body** (`application/json`, 必填): `PurchaseArrivalBatchRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/purchase-arrival-batches/{id}` — 获取采购到货批次详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `PurchaseArrivalBatchResponse`

#### `PUT /app-api/v1/purchase-arrival-batches/{id}` — 编辑采购到货批次
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `PurchaseArrivalBatchRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/purchase-arrival-batches/{id}/cancel` — 取消采购到货批次
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `PurchaseArrivalBatchCancelRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/purchase-arrival-batches/{id}/confirm` — 确认采购到货批次（生成入库单）
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/purchase-arrival-batches/{id}/reassign` — 到货批次换收货仓
> 换的是这一批现在挂的入库单，采购单上的仓库不变
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `InboundReassignFromSourceRequest`（见 `common-schemas.md`）
- **Response** (`RespData.data`): `InboundReassignCreateResponse`（见 `common-schemas.md`）

#### `GET /app-api/v1/purchase-arrival-batches/{id}/timeline` — 查询采购到货批次时间线
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `PurchaseOrderTimelineResponse[]`

#### `GET /app-api/v1/purchase-arrival-batches/by-purchase-order/{orderId}` — 按采购单 ID 查询到货批次列表
- **Path 参数**: `orderId*` (`string (int64)`)
- **Response** (`RespData.data`): `PurchaseArrivalBatchResponse[]`

### Purchase Fee Type 采购费用类型

#### `GET /app-api/v1/purchase-fee-types` — 查询采购费用类型字典列表
- **Response** (`RespData.data`): `PurchaseFeeTypeResult[]`

#### `PUT /app-api/v1/purchase-fee-types/{code}` — 保存或更新采购费用类型
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `code*` (`string`)
- **Body** (`application/json`, 必填): `PurchaseFeeTypeRequest`
- **Response** (`RespData.data`): `boolean`

### Purchase Receipt 采购到货验收

#### `GET /app-api/v1/purchase-orders/{orderId}/receipts` — 查看采购实收及验收
- **Path 参数**: `orderId*` (`string (int64)`)
- **Response** (`RespData.data`): `PurchaseReceiptResponse[]`

#### `POST /app-api/v1/purchase-orders/{orderId}/receipts/{inboundLineId}/acceptance` — 明确接受或撤销接受破损数量
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `orderId*` (`string (int64)`)；`inboundLineId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `PurchaseReceiptAcceptanceRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/purchase-orders/{orderId}/receipts/allocations` — 查看收货计价分配
- **Path 参数**: `orderId*` (`string (int64)`)
- **Response** (`RespData.data`): `PurchaseReceiptAllocationResponse[]`

#### `POST /app-api/v1/purchase-orders/{orderId}/receipts/reconcile` — 反查仓库事实重算采购验收与计价分配
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `orderId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `ProductSupplierPriceRequest`
供货关系价格，按币种、单位、数量阶梯、日期及仓库选择的保存参数。
- `id` (`string (int64)`)
- `version` (`int32`)
- `currency` (`string`)
- `uomCode` (`string`)
- `unitPrice` (`number`)
- `taxIncluded` (`boolean`)
- `taxRate` (`number`)
- `minQuantity` (`number`)
- `maxQuantity` (`number`)
- `validFrom` (`string (date)`)
- `validTo` (`string (date)`)
- `locationId` (`string (int64)`)
- `priceType` (`string`)
- `source` (`string`)

#### `ProductSupplierPriceResponse`
供货关系价格，按币种、单位、数量阶梯、日期及仓库选择的只读快照。
- `id` (`string (int64)`)
- `productSupplierId` (`string (int64)`)
- `currency` (`string`)
- `uomCode` (`string`)
- `unitPrice` (`number`)
- `taxIncluded` (`boolean`)
- `taxRate` (`number`)
- `minQuantity` (`number`)
- `maxQuantity` (`number`)
- `validFrom` (`string (date)`)
- `validTo` (`string (date)`)
- `locationId` (`string (int64)`)
- `priceType` (`string`)
- `source` (`string`)
- `version` (`int32`)

#### `ProductSupplierRequest`
商品供货关系，按商户、商品规格与供应商唯一的保存参数。
- `id` (`string (int64)`)
- `version` (`int32`)
- `masterVariantId` (`string (int64)`)
- `supplierId` (`string (int64)`)
- `supplierSku` (`string`)
- `supplierProductName` (`string`)
- `barcode` (`string`)
- `purchaseUomCode` (`string`)
- `moq` (`number`)
- `orderMultiple` (`number`)
- `packQuantity` (`number`)
- `leadTimeDays` (`int32`)
- `isDefault` (`boolean`)
- `priority` (`int32`)
- `status` (`string`)
- `prices` (`ProductSupplierPriceRequest[]`)

#### `ProductSupplierResponse`
- `id` (`string (int64)`)
- `masterVariantId` (`string (int64)`)
- `supplierId` (`string (int64)`)
- `supplierSku` (`string`)
- `supplierProductName` (`string`)
- `barcode` (`string`)
- `purchaseUomCode` (`string`)
- `moq` (`number`)
- `orderMultiple` (`number`)
- `packQuantity` (`number`)
- `leadTimeDays` (`int32`)
- `leadTimeActualDays` (`number`)
- `isDefault` (`boolean`)
- `priority` (`int32`)
- `status` (`string`)
- `source` (`string`)
- `lastPrice` (`number`)
- `lastCurrency` (`string`)
- `lastPurchasedAt` (`string (date-time)`)
- `lastOrderNo` (`string`)
- `lastOrderVersion` (`int32`)
- `version` (`int32`)
- `prices` (`ProductSupplierPriceResponse[]`)

#### `PurchaseArrivalBatchCancelRequest`
- `reason` (`string`): 取消原因，可空
- `warehouseNotReceivedConfirmed` (`boolean`): 操作人已核实仓库没有这张入库单。下发结果不明时不传会报 `400220049`；传 `true` 只在 OMS 取消，不通知仓库

#### `PurchaseArrivalBatchLineResponse`
到货批次行，保存采购行引用和交易单位快照的只读快照。
- `id` (`string (int64)`)
- `version` (`int32`)
- `batchId` (`string (int64)`)
- `purchaseOrderId` (`string (int64)`)
- `purchaseOrderNo` (`string`)
- `purchaseOrderArchived` (`boolean`)
- `purchaseOrderRemoved` (`boolean`)
- `purchaseOrderItemId` (`string (int64)`)
- `masterVariantId` (`string (int64)`)
- `sku` (`string`)
- `expectedQuantity` (`number`)
- `receivedQuantity` (`number`)
- `purchaseUomCode` (`string`)
- `quantityInBase` (`number`)
- `externalItemId` (`string`)
- `warehouseSku` (`string`)
- `warehouseUomCode` (`string`)
- `warehouseQuantityInBase` (`number`)
- `lotNo` (`string`)
- `expirationDate` (`string (date)`)
- `note` (`string`)

#### `PurchaseArrivalBatchRequest`
到货批次计划，采购来源由业务主键校验，不接受执行状态写入。
- `version` (`int32`)
- `externalCode` (`string`)
- `carrierId` (`string (int64)`)
- `shippingMethod` (`string`)
- `trackingNo` (`string`)
- `bolNo` (`string`)
- `containerNo` (`string`)
- `expectedShipAt` (`string (date-time)`)
- `expectedArrivalAt` (`string (date-time)`)
- `cartonCount` (`int32`)
- `palletCount` (`int32`)
- `note` (`string`)
- `lines` (`PurchaseArrivalBatchRequest.Line[]`)

#### `PurchaseArrivalBatchRequest.Line`
数量按所引用采购行的批准单位填写。
- `id` (`string (int64)`)
- `purchaseOrderId` (`string (int64)`)
- `purchaseOrderItemId` (`string (int64)`)
- `expectedQuantity` (`number`)
- `lotNo` (`string`)
- `expirationDate` (`string (date)`)
- `note` (`string`)

#### `PurchaseArrivalBatchResponse`
- `id` (`string (int64)`)
- `version` (`int32`)
- `batchNo` (`string`)
- `externalCode` (`string`)
- `supplierId` (`string (int64)`)
- `supplierName` (`string`)
- `warehouseId` (`string (int64)`)
- `warehouseName` (`string`)
- `status` (`string`)
- `inboundOrderId` (`string (int64)`)
- `inboundOrderNo` (`string`)
- `inboundArchived` (`boolean`)
- `inboundRemoved` (`boolean`)
- `confirmationAttempt` (`int32`)
- `confirmedAt` (`string (date-time)`)
- `syncError` (`string`)
- `carrierId` (`string (int64)`)
- `shippingMethod` (`string`)
- `trackingNo` (`string`)
- `bolNo` (`string`)
- `containerNo` (`string`)
- `expectedShipAt` (`string (date-time)`)
- `expectedArrivalAt` (`string (date-time)`)
- `cartonCount` (`int32`)
- `palletCount` (`int32`)
- `note` (`string`)
- `lines` (`PurchaseArrivalBatchLineResponse[]`)
- `pendingRevision` (`PurchaseArrivalBatchResponse`)

#### `PurchaseFeeTypeRequest`
- `version` (`int32`)
- `name*` (`string`): 长度: [0, 100]
- `payeeType*` (`string`)
- `allocationMethod*` (`string`)
- `capitalize*` (`boolean`)
- `active*` (`boolean`)

#### `PurchaseFeeTypeResult`
- `code` (`string`)
- `name` (`string`)
- `payeeType` (`string`)
- `allocationMethod` (`string`)
- `capitalize` (`boolean`)
- `active` (`boolean`)
- `version` (`int32`)
- `builtin` (`boolean`)

#### `PurchaseItemCandidatePageResult`
采购单选品候选的一页。
- `list` (`PurchaseItemCandidateResult[]`): 候选商品
- `truncated` (`boolean`): 还有更多没列出，提示继续输入缩小范围

#### `PurchaseItemCandidateResult`
采购单选品弹窗的一条候选商品。价格不在这里：要按数量、单位现取（`PurchaseItemQuoteResult`）。
- `masterVariantId` (`string (int64)`): 商品变体 id
- `productId` (`string (int64)`): 所属商品 id
- `sku` (`string`): 主数据 SKU
- `productName` (`string`): 商品名
- `variantName` (`string`): 变体名（常是规格组合）
- `optionValues` (`string[]`): 规格取值，例 [Black, 128GB]
- `imageUrl` (`string`): 商品图，没有为 null
- `barcode` (`string`): 条码，没有为 null
- `bundle` (`boolean`): 组套：没有自己的实物，不能采购
- `baseUomCode` (`string`): OMS 基础单位编码，例 EA；商品没配单位为 null
- `uoms` (`PurchaseItemCandidateResult.Uom[]`): 可选采购单位，基础单位在前
- `supply` (`PurchaseItemCandidateResult.Supply`): 与当前供应商的供货关系；没选供应商或没建关系为 null
- `stock` (`PurchaseItemCandidateResult.Stock`): 收货仓库存；没选收货仓为 null

#### `PurchaseItemCandidateResult.Stock`
收货仓库存：各仓库货号逐个换到 OMS 基础单位后合计。
- `known` (`boolean`): 合计可信
- `onHand` (`number`): 在仓量（基础单位），无法确定为 null
- `reason` (`string`): 无法确定的原因：NOT_MAPPED 没绑仓库货号 / ITEM_NOT_SYNCED 仓库商品未同步 / NOT_REPORTED 仓库没上报库存 / UOM_MAPPING_MISSING 缺单位换算；可信时为 null

#### `PurchaseItemCandidateResult.Supply`
供货关系。起订量、倍数、包装数都已换成 OMS 基础单位，用来按整单同商品的基础数量合计校验。
- `productSupplierId` (`string (int64)`): 供货关系 id
- `supplierSku` (`string`): 供应商货号，没填为 null
- `purchaseUomCode` (`string`): 约定的采购单位，例 CS
- `active` (`boolean`): 关系是否启用；停用的关系取不到供应商报价
- `moqBase` (`number`): 起订量（基础单位），0 = 不限；采购单位没有换算时为 null
- `multipleBase` (`number`): 订购倍数（基础单位），不限为 null
- `packBase` (`number`): 包装数（基础单位），不限为 null
- `leadTimeDays` (`int32`): 约定交期（天）

#### `PurchaseItemCandidateResult.Uom`
一个可选采购单位。
- `uomCode` (`string`): OMS 单位编码，例 CS
- `quantityInBase` (`number`): 1 个该单位等于多少基础单位，例 6
- `base` (`boolean`): 是否基础单位

#### `PurchaseItemLookupRequest`
采购选品时按编码精确查找（扫码回车、批量粘贴）。
- `codes*` (`string[]`): 编码列表，最多 200 个；每个按 SKU、条码、当前供应商的供应商货号完全相等（忽略大小写）匹配
- `supplierId` (`string (int64)`): 当前采购单的供应商；空 = 不按供应商货号匹配
- `warehouseId` (`string (int64)`): 当前收货仓；空 = 不带收货仓库存

#### `PurchaseItemLookupResult`
按一个编码精确查找的结果（扫码、批量粘贴）。
- `code` (`string`): 查找的编码（去掉首尾空白）
- `candidates` (`PurchaseItemCandidateResult[]`): 命中的商品；可能 0 个或多个，多个时由使用者挑

#### `PurchaseItemQuoteRequest`
采购选品弹窗按「商品 × 数量 × 单位」批量取价。
- `supplierId` (`string (int64)`): 当前采购单的供应商；空 = 每个商品各取默认 / 最优供应商（同单行取价）
- `warehouseId` (`string (int64)`): 收货仓，按仓专价用
- `currency*` (`string`): 订单币种，例 USD
- `items*` (`PurchaseItemQuoteRequest.Item[]`): 最多 100 项

#### `PurchaseItemQuoteRequest.Item`
- `masterVariantId*` (`string (int64)`): 商品变体
- `quantity*` (`number`): 范围: >= 0；数量（按 uomCode 计）
- `uomCode` (`string`): 采购单位；空 = 供货关系约定的采购单位

#### `PurchaseItemQuoteResult`
选品弹窗按「商品 × 数量 × 单位」取的价，附这条供货关系在同一单位、币种、仓库、日期下的价格阶梯。
- `masterVariantId` (`string (int64)`): 商品变体 id
- `quantity` (`number`): 取价用的数量（按 uomCode 计）
- `uomCode` (`string`): 取价用的单位；入参没给时为实际采用的单位
- `price` (`PurchasePriceResult`): 取价结果，口径同单行取价；商品取不了价（单位没有换算等）为 null
- `tiers` (`PurchaseItemQuoteResult.Tier[]`): 适用的价格阶梯，仓库专价在前；没有供应商价格为空

#### `PurchaseItemQuoteResult.Tier`
一档价格。
- `priceId` (`string (int64)`): 价格行 id
- `minQuantity` (`number`): 阶梯下限（含）
- `maxQuantity` (`number`): 阶梯上限（含），不封顶为 null
- `unitPrice` (`number`): 每单位价格
- `taxRate` (`number`): 税率百分比
- `taxIncluded` (`boolean`): 单价是否含税
- `warehouseSpecific` (`boolean`): 收货仓专价

#### `PurchaseOrderAddressRequest`
- `addressType*` (`string`): 地址类型，必填：SHIP_FROM / SHIP_TO / BILL_TO
- `contactName` (`string`): 联系人姓名
- `phone` (`string`): 联系电话
- `email` (`string`): 联系邮箱
- `company` (`string`): 公司或组织名称
- `country` (`string`): 国家或地区名称
- `countryCode` (`string`): 国家或地区编码
- `province` (`string`): 省份或州名称
- `provinceCode` (`string`): 省份或州编码
- `city` (`string`): 城市名称
- `district` (`string`): 区县名称
- `street1` (`string`): 地址第一行
- `street2` (`string`): 地址第二行
- `postalCode` (`string`): 邮政编码
- `externalId` (`string`): 外部系统地址内部主键
- `externalCode` (`string`): 外部系统地址展示编号
- `rawPayload` (`map<string, object>`): 地址原始快照

#### `PurchaseOrderAddressResponse`
- `id` (`string (int64)`)
- `orderId` (`string (int64)`)
- `orderNo` (`string`): 采购单号，例：PO-20260513-00001
- `addressType` (`string`): 地址类型：SHIP_FROM / SHIP_TO / BILL_TO
- `contactName` (`string`): 联系人姓名
- `phone` (`string`): 联系电话
- `email` (`string`): 联系邮箱
- `company` (`string`): 公司或组织名称
- `country` (`string`): 国家或地区名称
- `countryCode` (`string`): 国家或地区编码
- `province` (`string`): 省份或州名称
- `provinceCode` (`string`): 省份或州编码
- `city` (`string`): 城市名称
- `district` (`string`): 区县名称
- `street1` (`string`): 地址第一行
- `street2` (`string`): 地址第二行
- `postalCode` (`string`): 邮政编码
- `externalId` (`string`): 外部系统地址内部主键
- `externalCode` (`string`): 外部系统地址展示编号
- `rawPayload` (`map<string, object>`): 地址原始快照

#### `PurchaseOrderAmendmentResponse`
待审批修改的展示快照，不影响生效订单。
- `baseVersionNo` (`int32`)
- `items` (`PurchaseOrderItemResponse[]`)
- `taxAmount` (`number`)
- `shippingAmount` (`number`)
- `expectedArrivalAt` (`string (date-time)`)
- `note` (`string`)
- `reason` (`string`)
- `tags` (`string`)
- `taxIncluded` (`boolean`)
- `paymentTermId` (`string (int64)`)
- `prepayPercent` (`number`)
- `paymentTermsSnapshot` (`PurchasePaymentTermsResponse`)

#### `PurchaseOrderCreateRequest`
- `externalId` (`string`): 外部系统采购单内部主键
- `externalCode` (`string`): 外部系统采购单展示编号
- `referenceNo` (`string`): 外部参考号或供应商参考号
- `customPoNo` (`string`): 长度: [0, 64]；商户自己的采购单号，选填、可重复；编辑时不传或 null 表示不改，空串表示清空，提交后不能改
- `sourceChannel` (`string`): 来源渠道：MANUAL / IMPORT / PLUGIN
- `sourceChannelCode` (`string`): 来源渠道代码，如店铺、平台账号、供应商系统编码
- `externalAppId` (`string`): 来源插件 ID
- `externalAppInstallationId` (`string`): 来源插件安装实例 ID
- `supplierId*` (`string (int64)`)
- `warehouseId*` (`string (int64)`)
- `currency` (`string`): 采购币种，例：CNY / USD
- `taxAmount` (`number`): 范围: >= 0；税额合计，不可为负
- `shippingAmount` (`number`): 范围: >= 0；运费金额，不可为负
- `orderedAt` (`string (date-time)`): 下单时间，按 UTC 存储
- `expectedArrivalAt` (`string`): 预计到货时间，可传 yyyy-MM-dd（按当日零点）或 ISO 日期时间；格式非法报错
- `note` (`string`): 采购单备注
- `tags` (`string`): 标签，逗号分隔
- `extraAttributes` (`map<string, object>`): 扩展属性
- `items*` (`PurchaseOrderItemRequest[]`): 采购单明细，必填且不可为空列表
- `addresses` (`PurchaseOrderAddressRequest[]`): 采购单地址快照列表
- `exchangeRate` (`number`): 单据币种到本位币的汇率快照
- `taxIncluded` (`boolean`): 单价是否含税
- `paymentTermId` (`string (int64)`): 付款条款主键
- `prepayPercent` (`number`): 预付比例，0 到 100
- `version` (`int32`): 编辑依据的数据库版本。
- `reason` (`string`): 修改原因。

#### `PurchaseOrderItemRequest`
- `masterVariantId` (`string (int64)`)
- `sku*` (`string`): OMS SKU 编码，必填
- `originalSku` (`string`): 外部平台或供应商原始 SKU
- `productName` (`string`): 商品名称快照
- `variantName` (`string`): 商品规格或变体名称快照
- `imageUrl` (`string`): 商品图片 URL 快照
- `externalId` (`string`): 外部系统采购单行内部主键
- `externalCode` (`string`): 外部系统采购单行展示编号
- `supplierSku` (`string`): 供应商 SKU 或供应商货号
- `orderedQuantity*` (`number`): 范围: > 0；采购数量，必填且大于 0，以 orderedUomCode 为量纲
- `orderedUomCode` (`string`): 归一化采购单位，如 EA / PCS / CASE
- `originalUomCode` (`string`): 外部平台或供应商原始单位
- `unitPrice*` (`number`): 范围: >= 0；采购单价，必填且不可为负
- `unitPriceCurrency` (`string`): 采购单价币种
- `taxAmount` (`number`): 范围: >= 0；采购行税额，不可为负
- `shippingAmount` (`number`): 范围: >= 0；采购行分摊运费，不可为负
- `extraAttributes` (`map<string, object>`): 扩展属性
- `id` (`string (int64)`): 编辑时的既有采购行 id；新增行为空
- `taxRate` (`number`): 税率百分比
- `taxIncluded` (`boolean`): 单价是否含税
- `productSupplierId` (`string (int64)`): 所选供货关系 id
- `productSupplierPriceId` (`string (int64)`): 本次选择的报价行；回写时校验所属关系、单位、币种及数量阶梯。
- `updatePriceList` (`boolean`): 用户明确要求更新所选报价。

#### `PurchaseOrderItemResponse`
- `baseQuantities` (`map<string, number>`): 精确基准数量，用于不能整除的采购单位换算。
- `availableToNotifyQuantity` (`number`): 尚未预告的开放采购数量。
- `id` (`string (int64)`)
- `orderId` (`string (int64)`)
- `orderNo` (`string`): 采购单号，例：PO-20260513-00001
- `lineNo` (`int32`): 明细行号，同一采购单内从 1 开始
- `masterVariantId` (`string (int64)`)
- `sku` (`string`): OMS SKU 编码
- `originalSku` (`string`): 外部平台或供应商原始 SKU
- `productName` (`string`): 商品名称快照
- `variantName` (`string`): 商品规格或变体名称快照
- `imageUrl` (`string`): 商品图片 URL 快照
- `externalId` (`string`): 外部系统采购单行内部主键
- `externalCode` (`string`): 外部系统采购单行展示编号
- `supplierSku` (`string`): 供应商 SKU 或供应商货号
- `orderedQuantity` (`number`): 采购数量，以 orderedUomCode 为量纲
- `receivedQuantity` (`number`): 已收数量，以 orderedUomCode 为量纲
- `pendingQuantity` (`number`): 待收数量，以 orderedUomCode 为量纲
- `closedQuantity` (`number`): 关闭数量，以 orderedUomCode 为量纲
- `orderedUomCode` (`string`): 归一化采购单位，如 EA / PCS / CASE
- `originalUomCode` (`string`): 外部平台或供应商原始单位
- `unitPrice` (`number`): 采购单价，币种取 unitPriceCurrency
- `unitPriceCurrency` (`string`): 采购单价币种
- `taxAmount` (`number`): 采购行税额
- `shippingAmount` (`number`): 采购行分摊运费
- `subtotalAmount` (`number`): 采购行商品金额
- `totalAmount` (`number`): 采购行总金额
- `extraAttributes` (`map<string, object>`): 扩展属性
- `notifiedQuantity` (`number`): 有效到货批次尚未收货的占用数量，采购单位
- `rejectedQuantity` (`number`): 未验收破损数量，采购单位
- `overReceivedQuantity` (`number`): 超出采购承诺的验收数量，采购单位
- `invoicedQuantity` (`number`): 已匹配的货款开票数量，采购单位
- `acceptedDamagedQuantity` (`number`): 已明确接受的破损数量，采购单位
- `lineStatus` (`string`): 采购行状态：OPEN / RECEIVED / SHORT_CLOSED / CANCELLED
- `taxRate` (`number`): 税率百分比，例如 10 表示百分之十
- `taxIncluded` (`boolean`): 行单价是否含税
- `quantityInBase` (`number`): 一采购单位对应的 OMS 基准量，交易时冻结
- `baseUomCode` (`string`): OMS 基准单位编码，例如 EA
- `baseUnitPrice` (`number`): 每采购单位的本位币货值
- `baseTotalAmount` (`number`): 行本位币货值合计
- `productSupplierId` (`string (int64)`): 供货关系主键
- `priceSource` (`string`): 取价来源：RFQ / WAREHOUSE_PRICE / PRICE_LIST / LAST_PRICE / CATALOG / MANUAL
- `sortOrder` (`int32`): 显示排序，不用于业务行引用
- `productSupplierPriceId` (`string (int64)`): 本次选择的报价行；回写时校验所属关系、单位、币种及数量阶梯。
- `updatePriceList` (`boolean`): 用户明确要求更新所选报价。

#### `PurchaseOrderResponse`
- `id` (`string (int64)`)
- `orderNo` (`string`): OMS 采购单号，例：PO-20260513-00001
- `externalId` (`string`): 外部系统采购单内部主键
- `externalCode` (`string`): 外部系统采购单展示编号
- `referenceNo` (`string`): 外部参考号或供应商参考号
- `customPoNo` (`string`): 商户自己的采购单号，未填为空
- `sourceChannel` (`string`): 来源渠道：MANUAL / IMPORT / PLUGIN
- `sourceChannelCode` (`string`): 来源渠道代码，如店铺、平台账号、供应商系统编码
- `externalAppId` (`string`): 来源插件 ID
- `externalAppInstallationId` (`string`): 来源插件安装实例 ID
- `supplierId` (`string (int64)`)
- `supplierNo` (`string`): 供应商编号快照
- `supplierName` (`string`): 供应商名称快照
- `warehouseId` (`string (int64)`)
- `warehouseNo` (`string`): 入库仓库编号快照
- `warehouseName` (`string`): 入库仓库名称快照
- `status` (`string`): 采购单状态：DRAFT / PENDING_APPROVAL / ORDERED / COMPLETED / CLOSED / CANCELLED
- `removalMode` (`string`): 仅详情返回，DELETE 表示逻辑删除，ARCHIVE 表示保留历史，空表示当前不可移除。
- `hasFinanceRecords` (`boolean`): 仅详情返回：有有效账单或关联的未作废付款单（这时不能取消、归档、删除），列表为空。
- `archivedAt` (`string (date-time)`): 归档时刻（UTC），未归档为 null；已归档单据只读，只能再逻辑删除
- `currency` (`string`): 采购币种，例：CNY / USD
- `subtotalAmount` (`number`): 商品金额小计
- `taxAmount` (`number`): 税额合计
- `shippingAmount` (`number`): 运费金额
- `totalAmount` (`number`): 采购总金额
- `totalQuantity` (`number`): 采购总数量
- `receivedQuantity` (`number`): 已收总数量
- `pendingQuantity` (`number`): 待收总数量
- `closedQuantity` (`number`): 关闭数量
- `orderedAt` (`string (date-time)`): 下单时间，按 UTC 存储
- `expectedArrivalAt` (`string (date-time)`): 预计到货时间，按 UTC 存储
- `closedAt` (`string (date-time)`): 关闭时间，按 UTC 存储
- `cancelledAt` (`string (date-time)`): 取消时间，按 UTC 存储
- `note` (`string`): 采购单备注
- `tags` (`string`): 标签，逗号分隔
- `extraAttributes` (`map<string, object>`): 扩展属性
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 最后更新时间
- `items` (`PurchaseOrderItemResponse[]`): 采购单明细列表
- `addresses` (`PurchaseOrderAddressResponse[]`): 采购单地址快照列表
- `receiptStatus` (`string`): 收货进度：NOT_RECEIVED / PARTIALLY_RECEIVED / FULLY_RECEIVED
- `invoiceStatus` (`string`): 开票进度：NOT_INVOICED / PARTIALLY_INVOICED / FULLY_INVOICED
- `paymentStatus` (`string`): 付款进度：UNPAID / PARTIALLY_PAID / PAID
- `vendorCommStatus` (`string`): 供应商沟通进度：NOT_SENT / SENT / CONFIRMED
- `versionNo` (`int32`): 已生效采购内容的业务版本，首次下达为 1
- `amendmentStatus` (`string`): 修改审批：NONE / PENDING_APPROVAL
- `receiptException` (`boolean`): 收货与采购承诺存在需要处理的差异
- `baseCurrency` (`string`): 交易本位币快照，例如 USD
- `exchangeRate` (`number`): 一单位采购币种折合的本位币金额
- `baseSubtotal` (`number`): 按交易汇率折算的本位币货值
- `baseTotalAmount` (`number`): 按交易汇率折算的本位币总金额
- `taxIncluded` (`boolean`): 采购行单价是否含税
- `paidAmount` (`number`): 已核销付款金额，币种沿用采购单
- `paymentTermId` (`string (int64)`): 付款条款主键
- `paymentTermsSnapshot` (`PurchasePaymentTermsResponse`): 本单保存的付款规则，历史未保存时为空。
- `prepayPercent` (`number`): 预付比例，范围 0 到 100
- `approvalSubmittedAt` (`string (date-time)`): 首次提交审批时间，UTC
- `approvedAt` (`string (date-time)`): 批准时间，UTC
- `approvedBy` (`string`): 最后批准人标识
- `lastRejectReason` (`string`): 最后驳回原因
- `sentAt` (`string (date-time)`): 首次发送供应商时间，UTC
- `confirmedAt` (`string (date-time)`): 供应商确认时间，UTC
- `resentAt` (`string (date-time)`): 最后重新发送时间，UTC
- `completedAt` (`string (date-time)`): 收货业务结束时间，UTC
- `amendedFromOrderId` (`string (int64)`): 取消重下的原采购单主键
- `pendingAmendment` (`PurchaseOrderAmendmentResponse`): 待审修改内容。
- `version` (`int32`): 数据并发版本，编辑时原样回传。

#### `PurchaseOrderStatusChangeRequest`
- `version` (`int32`): 页面已查看的采购版本，审批时必填。
- `lineIds` (`string (int64)[]`): 要结束到货的采购行 id；为空表示全部开放行。
- `reason` (`string`): 关闭或取消采购单的原因，可空

#### `PurchaseOrderTabCountsResponse`
采购单列表页签计数
- `total` (`int64 (number | string)`): 采购单列表页签计数
- `byStatus` (`map<string, int64 (number | string)>`): 各状态的未归档采购单数；某状态一条单都没有时不出现在这里，取值方自行兜 0

#### `PurchaseOrderTimelineResponse`
采购单审计时间线，字段差异和币种来自操作时的快照。
- `id` (`string (int64)`)
- `action` (`string`)
- `summary` (`string`)
- `detail` (`map<string, object>`)
- `actorType` (`string`)
- `actor` (`string`)
- `actorName` (`string`)
- `actorEmail` (`string`)
- `occurredAt` (`string (date-time)`)

#### `PurchasePaymentTermsResponse`
- `id` (`string (int64)`)
- `code` (`string`)
- `name` (`string`)
- `baseDate` (`string`)
- `dueRule` (`string`)
- `dueDays` (`int32`)
- `dueDayOfMonth` (`int32`)
- `prepayPercent` (`number`)

#### `PurchasePriceResponse`
采购取价与数量约束展示，缺价时 unitPrice 为空。
- `supplierId` (`string (int64)`)
- `supplierName` (`string`)
- `productSupplierId` (`string (int64)`)
- `priceId` (`string (int64)`)
- `supplierSku` (`string`)
- `uomCode` (`string`)
- `quantityInBase` (`number`)
- `unitPrice` (`number`)
- `currency` (`string`)
- `priceSource` (`string`)
- `taxRate` (`number`)
- `taxIncluded` (`boolean`)
- `moq` (`number`)
- `orderMultiple` (`number`)
- `packQuantity` (`number`)
- `roundedQuantity` (`number`)
- `leadTimeDays` (`int32`)

#### `PurchasePriceResult`
采购取价与数量约束展示，缺价时 unitPrice 为空。
- `supplierId` (`string (int64)`)
- `supplierName` (`string`)
- `productSupplierId` (`string (int64)`)
- `priceId` (`string (int64)`)
- `supplierSku` (`string`)
- `uomCode` (`string`)
- `quantityInBase` (`number`)
- `unitPrice` (`number`)
- `currency` (`string`)
- `priceSource` (`string`)
- `taxRate` (`number`)
- `taxIncluded` (`boolean`)
- `moq` (`number`)
- `orderMultiple` (`number`)
- `packQuantity` (`number`)
- `roundedQuantity` (`number`)
- `leadTimeDays` (`int32`)

#### `PurchaseReceiptAcceptanceRequest`
- `quantity` (`number`)
- `sourceRevision` (`int64 (number | string)`)
- `decisionVersion` (`int32`)
- `reason` (`string`)
- `disposition` (`string`)

#### `PurchaseReceiptAllocationResponse`
- `id` (`string (int64)`)
- `inboundOrderLineId` (`string (int64)`)
- `purchaseOrderItemId` (`string (int64)`)
- `lineNo` (`int32`)
- `sku` (`string`)
- `receiptKey` (`string`)
- `disposition` (`string`)
- `receivedAt` (`string (date-time)`)
- `physicalQuantity` (`number`)
- `acceptedQuantity` (`number`)
- `purchaseUom` (`string`)
- `unitPrice` (`number`)
- `currency` (`string`)
- `priceStatus` (`string`)
- `version` (`int32`)

#### `PurchaseReceiptResponse`
- `inboundOrderId` (`string (int64)`)
- `inboundOrderNo` (`string`)
- `inboundOrderLineId` (`string (int64)`)
- `batchId` (`string (int64)`)
- `purchaseOrderItemId` (`string (int64)`)
- `sku` (`string`)
- `disposition` (`string`)
- `inboundStatus` (`string`)
- `inboundArchived` (`boolean`)
- `warehouseQuantity` (`number`)
- `warehouseUom` (`string`)
- `purchaseQuantity` (`number`)
- `purchaseUom` (`string`)
- `acceptedQuantity` (`number`)
- `rejectedQuantity` (`number`)
- `sourceRevision` (`int64 (number | string)`)
- `decisionVersion` (`int32`)
- `reason` (`string`)
- `mappingRequired` (`boolean`)
- `observedAt` (`string (date-time)`)
- `nonGoodQuantity` (`number`)
- `acceptedDamagedQuantity` (`number`)
- `qualityQuantities` (`map<string, number>`)
- `acceptedQualityQuantities` (`map<string, number>`)

#### `PurchaseSettingRequest`
商户采购设置；本位币通过 merchant 契约维护。
- `baseCurrency` (`string`)
- `approvalEnabled` (`boolean`)
- `approvalAmountThreshold` (`number`)
- `overReceiptTolerancePct` (`number`)
- `taxIncludedCosting` (`boolean`)
- `autoCompleteOnReceived` (`boolean`)
- `autoCloseOnFullyInvoiced` (`boolean`)
- `costPriceWritebackEnabled` (`boolean`)
- `invoicePriceTolerancePct` (`number`)
- `version` (`int32`)

#### `PurchaseSettingResponse`
商户采购设置；本位币通过 merchant 契约维护。
- `baseCurrency` (`string`)
- `baseCurrencyLocked` (`boolean`)
- `approvalEnabled` (`boolean`)
- `approvalAmountThreshold` (`number`)
- `overReceiptTolerancePct` (`number`)
- `taxIncludedCosting` (`boolean`)
- `autoCompleteOnReceived` (`boolean`)
- `autoCloseOnFullyInvoiced` (`boolean`)
- `costPriceWritebackEnabled` (`boolean`)
- `invoicePriceTolerancePct` (`number`)
- `version` (`int32`)
