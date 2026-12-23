# 财务应付（应付账单与供应商付款）

> 涵盖：采购应付账单（Bill）与供应商付款单（SupplierPayment）及核销。共 **18** 个端点、**23** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **Bill 应付账单**（9）
  - `GET /app-api/v1/bills` — 应付账单分页列表：按账单号、供应商账单号、采购单号、供应商名搜索（多个词可重复传或用逗号分隔，任一命中），按状态、逾期、供应商、采购单、币种、账单日期筛选
  - `POST /app-api/v1/bills` — 从采购单开一张账单，可同时用关联本采购单的预付款核销
  - `GET /app-api/v1/bills/{id}` — 账单详情：明细、付款核销记录、操作记录
  - `PATCH /app-api/v1/bills/{id}` — 改到期日、供应商账单号、备注、附件
  - `GET /app-api/v1/bills/{id}/pdf` — 账单 PDF；download=true 时按附件下载，否则在浏览器里预览
  - `POST /app-api/v1/bills/{id}/void` — 作废没有付款的账单，数量还给采购单
  - `GET /app-api/v1/bills/by-purchase-order/{purchaseOrderId}` — 采购单的全部账单（含作废的），新开的在前
  - `GET /app-api/v1/bills/draft` — 新建账单弹窗预填：可开的行、默认数量与税额、运费、附加税、到期日、可用预付、草稿令牌；不能开时带原因
  - `GET /app-api/v1/bills/summary` — 列表顶部汇总：各状态张数、逾期张数（today 前到期未付清），有效账单已付、未付按币种；不按状态筛
- **SupplierPayment 付款单**（9）
  - `GET /app-api/v1/supplier-payments` — 付款单分页列表：按单号、供应商名、参考号、采购单号搜索（多个词可重复传或用逗号分隔，任一命中），按状态、供应商、关联采购单、币种、付款日期筛选
  - `POST /app-api/v1/supplier-payments` — 录入一张付款单，可同时核销到账单
  - `GET /app-api/v1/supplier-payments/{id}` — 付款单详情：核销记录与操作记录
  - `PATCH /app-api/v1/supplier-payments/{id}` — 改备注与附件
  - `POST /app-api/v1/supplier-payments/{id}/applications` — 把付款单的钱核销到账单（可多张、可部分）
  - `POST /app-api/v1/supplier-payments/{id}/void` — 作废没有核销的付款单
  - `POST /app-api/v1/supplier-payments/applications/{applicationId}/revoke` — 撤销一笔核销：钱回到付款单，账单未付金额恢复
  - `GET /app-api/v1/supplier-payments/open-bills` — 可核销的账单：供应商某币种的待付款、部分付款账单，关联采购单的排最前，其余按到期日
  - `GET /app-api/v1/supplier-payments/summary` — 列表顶部汇总：各状态张数，未核销金额按币种；带供应商时就是该供应商的预付余额

## 接口详情

### Bill 应付账单

#### `GET /app-api/v1/bills` — 应付账单分页列表：按账单号、供应商账单号、采购单号、供应商名搜索（多个词可重复传或用逗号分隔，任一命中），按状态、逾期、供应商、采购单、币种、账单日期筛选
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string[]`): repeat-key
  - `statuses` (`string[]`): repeat-key
  - `overdueBefore` (`string (date)`)
  - `supplierId` (`string (int64)`)
  - `purchaseOrderId` (`string (int64)`)
  - `currency` (`string`)
  - `billDateFrom` (`string (date)`)
  - `billDateTo` (`string (date)`)
- **Response** (`RespData.data`): `RespPage<BillResult>`

#### `POST /app-api/v1/bills` — 从采购单开一张账单，可同时用关联本采购单的预付款核销
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Body** (`application/json`, 必填): `BillCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/bills/{id}` — 账单详情：明细、付款核销记录、操作记录
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `BillResult`

#### `PATCH /app-api/v1/bills/{id}` — 改到期日、供应商账单号、备注、附件
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `BillUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/bills/{id}/pdf` — 账单 PDF；download=true 时按附件下载，否则在浏览器里预览
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**: `download` (`boolean`, 默认: `false`)
- **Response**: PDF 二进制流（非 `RespData` 信封）

#### `POST /app-api/v1/bills/{id}/void` — 作废没有付款的账单，数量还给采购单
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `PaymentVoidRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/bills/by-purchase-order/{purchaseOrderId}` — 采购单的全部账单（含作废的），新开的在前
- **Path 参数**: `purchaseOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `BillResult[]`

#### `GET /app-api/v1/bills/draft` — 新建账单弹窗预填：可开的行、默认数量与税额、运费、附加税、到期日、可用预付、草稿令牌；不能开时带原因
- **Query 参数**: `purchaseOrderId*` (`string (int64)`)；`billDate` (`string (date)`)
- **Response** (`RespData.data`): `BillDraftResult`

#### `GET /app-api/v1/bills/summary` — 列表顶部汇总：各状态张数、逾期张数（today 前到期未付清），有效账单已付、未付按币种；不按状态筛
- **Query 参数**:
  - `keyword` (`string[]`): repeat-key
  - `supplierId` (`string (int64)`)
  - `purchaseOrderId` (`string (int64)`)
  - `currency` (`string`)
  - `billDateFrom` (`string (date)`)
  - `billDateTo` (`string (date)`)
  - `today` (`string (date)`)
- **Response** (`RespData.data`): `BillSummaryResult`

### SupplierPayment 付款单

#### `GET /app-api/v1/supplier-payments` — 付款单分页列表：按单号、供应商名、参考号、采购单号搜索（多个词可重复传或用逗号分隔，任一命中），按状态、供应商、关联采购单、币种、付款日期筛选
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string[]`): repeat-key
  - `statuses` (`string[]`): repeat-key
  - `supplierId` (`string (int64)`)
  - `purchaseOrderId` (`string (int64)`)
  - `currency` (`string`)
  - `dateFrom` (`string (date)`)
  - `dateTo` (`string (date)`)
- **Response** (`RespData.data`): `RespPage<SupplierPaymentResult>`

#### `POST /app-api/v1/supplier-payments` — 录入一张付款单，可同时核销到账单
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Body** (`application/json`, 必填): `SupplierPaymentCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/supplier-payments/{id}` — 付款单详情：核销记录与操作记录
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `SupplierPaymentResult`

#### `PATCH /app-api/v1/supplier-payments/{id}` — 改备注与附件
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `PaymentUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/supplier-payments/{id}/applications` — 把付款单的钱核销到账单（可多张、可部分）
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SupplierPaymentApplyRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/supplier-payments/{id}/void` — 作废没有核销的付款单
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `PaymentVoidRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/supplier-payments/applications/{applicationId}/revoke` — 撤销一笔核销：钱回到付款单，账单未付金额恢复
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `applicationId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/supplier-payments/open-bills` — 可核销的账单：供应商某币种的待付款、部分付款账单，关联采购单的排最前，其余按到期日
- **Query 参数**:
  - `supplierId*` (`string (int64)`)
  - `currency*` (`string`)
  - `purchaseOrderId` (`string (int64)`)
- **Response** (`RespData.data`): `OpenBillResult[]`

#### `GET /app-api/v1/supplier-payments/summary` — 列表顶部汇总：各状态张数，未核销金额按币种；带供应商时就是该供应商的预付余额
- **Query 参数**: `keyword` (`string[]`, repeat-key)；`supplierId` (`string (int64)`)
- **Response** (`RespData.data`): `PaymentSummaryResult`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `BillCreateRequest`
从采购单开一张应付账单。含税标记、税率、SKU、单位由后端按采购行带，前端传了也不用。
- `purchaseOrderId*` (`string (int64)`): 采购单
- `draftToken*` (`string`): 长度: [0, 128]；取草稿（GET /app-api/v1/bills/draft）时拿到的令牌；采购单或它的账单在这期间变了会被拒绝
- `billDate*` (`string (date)`): 账单日期
- `dueDate` (`string (date)`): 到期日；采购单账期会算出到期日时必填
- `supplierBillNo` (`string`): 长度: [0, 64]；供应商账单号（供应商自己的发票号），可空
- `remark` (`string`): 长度: [0, 512]；备注，可空
- `attachmentFileIds` (`string (int64)[]`): 附件文件 id（先调 /app-api/v1/files/upload 上传），可空
- `shippingAmount` (`number`): 运费，可空按 0，不为负、最多两位小数
- `extraTaxAmount` (`number`): 附加税，可空按 0，不为负、最多两位小数
- `lines*` (`BillCreateRequest.Line[]`): 明细，至少一行
- `applyPrepayments` (`boolean`): 是否用关联本采购单的预付款核销（按付款日期先后扣到付清或用完）
- `templateId` (`string (int64)`): 账单模板（出 PDF 用）；为空用当时的默认账单模板

#### `BillCreateRequest.Line`
一行明细。
- `purchaseOrderItemId` (`string (int64)`): 关联的采购行；为空是额外行（杂费等）
- `productName` (`string`): 长度: [0, 256]；品名；额外行必填，采购行以采购单为准
- `quantity*` (`number`): 数量（采购单位），大于 0、最多 10 位小数
- `unitPrice*` (`number`): 单价，不为负、最多 6 位小数
- `taxAmount` (`number`): 税额，不为负、最多两位小数；可空按 0

#### `BillDraftResult`
新建账单弹窗的预填（只读）。
- `purchaseOrderId` (`string (int64)`)
- `purchaseOrderNo` (`string`)
- `purchaseOrderStatus` (`string`)
- `billable` (`boolean`): 能不能开：采购单已下达或已完成、没归档、供应商档案还在、有可开的行
- `blockReason` (`string`): 不能开的原因：STATUS 状态不对 / SUPPLIER_MISSING 没有供应商档案或已删除 / NO_BILLABLE_LINES 已全部开完；能开为空
- `supplierId` (`string (int64)`)
- `supplierName` (`string`)
- `currency` (`string`)
- `billDate` (`string (date)`): 账单日期：请求带的，或重开时沿用作废账单的
- `dueDate` (`string (date)`): 到期日：按账期快照算，重开时沿用作废账单的；没有账期为空
- `dueDateBasis` (`string`): 到期日起算：INVOICE 账单日期 / ORDER 下达日期 / RECEIPT 最近收货日期 / NONE 没有账期
- `receiptState` (`string`): 收货日期的情况：NONE 一件没收 / UNKNOWN 收了货但没有收货时间 / KNOWN 有收货时间
- `lastReceiptDate` (`string (date)`)
- `orderedDate` (`string (date)`)
- `receiptPending` (`boolean`): 按收货起算但还没有收货日期，到期日先按账单日期算
- `paymentTermId` (`string (int64)`)
- `paymentTerms` (`BillPaymentTerms`)
- `dueDateRequired` (`boolean`): 账期会算出到期日：为 true 时到期日必填
- `supplierBillNo` (`string`): 重开时沿用作废账单的供应商账单号，否则为空
- `reissuedFromBillNo` (`string`): 重开时沿用的作废账单号，否则为空
- `shippingAmount` (`number`): 默认运费：采购单运费（单头 + 各行）− 其他有效账单已带的，不小于 0
- `extraTaxAmount` (`number`): 默认附加税：采购单单头税额 − 其他有效账单已带的，不小于 0
- `invoicePriceTolerancePct` (`number`): 采购设置的发票价格容差（百分比），单价超出时只提示
- `lines` (`BillDraftResult.Line[]`): 可开数量大于 0 的采购行，按行号
- `prepayments` (`BillDraftResult.Prepayment[]`): 可用预付：关联本采购单、同币种、未作废、没核销完的付款单，按付款日期、付款单号
- `draftToken` (`string`): 草稿令牌，新建时原样带回

#### `BillDraftResult.Line`
一个可开的采购行。数量带两套：采购单位（页面显示、提交）和基准单位（前端按数量重算手填税额的分摊用）。
- `purchaseOrderItemId` (`string (int64)`)
- `lineNo` (`int32`)
- `sku` (`string`)
- `productName` (`string`)
- `variantName` (`string`)
- `uomCode` (`string`)
- `quantityInBase` (`number`)
- `orderedQuantity` (`number`): 下单数量（采购单位）
- `billableQuantity` (`number`): 可开数量（采购单位），也是默认数量
- `orderUnitPrice` (`number`): 采购单价，价格容差和它比
- `taxIncluded` (`boolean`): 单价是否含税（采购行的）
- `taxRate` (`number`): 税率百分数（采购行的）；为空表示手填税额，按累计数量分摊 orderTaxAmount
- `orderTaxAmount` (`number`): 采购行税额
- `orderedBase` (`number`): 下单数量（基准）
- `billedBase` (`number`): 其他有效账单已开的基准数量
- `remainingBase` (`number`): 可开的基准数量
- `billedTaxAmount` (`number`): 其他有效账单这一行已带的税额
- `quantity` (`number`): 默认数量（采购单位）= 可开数量
- `unitPrice` (`number`): 默认单价 = 采购单价
- `taxAmount` (`number`): 默认税额
- `amount` (`number`): 默认行净额（不含税）

#### `BillDraftResult.Prepayment`
一张可用的预付款。
- `supplierPaymentId` (`string (int64)`)
- `paymentNo` (`string`)
- `paymentDate` (`string (date)`)
- `paymentMethod` (`string`)
- `unappliedAmount` (`number`)

#### `BillPaymentTerms`
账单上的账期快照（`bill.payment_terms_snapshot`），开账单时从采购单的账期快照复制。
- `id` (`string (int64)`): 账期主键
- `code` (`string`): 账期编码，例 NET30
- `name` (`string`): 账期名称，例 Net 30
- `baseDate` (`string`): 起算日期：INVOICE 开票 / RECEIPT 收货 / ORDER 下达
- `dueRule` (`string`): 到期规则：DAYS / MONTH_END / NEXT_MONTH_DAY / NONE
- `dueDays` (`int32`): 到期天数，DAYS 与 MONTH_END 用
- `dueDayOfMonth` (`int32`): 次月几号，NEXT_MONTH_DAY 用
- `prepayPercent` (`number`): 预付比例

#### `BillResult`
- `id` (`string (int64)`)
- `billNo` (`string`)
- `supplierBillNo` (`string`)
- `purchaseOrderId` (`string (int64)`)
- `purchaseOrderNo` (`string`)
- `supplierId` (`string (int64)`)
- `supplierName` (`string`)
- `currency` (`string`)
- `billDate` (`string (date)`)
- `dueDate` (`string (date)`)
- `paymentTermId` (`string (int64)`)
- `paymentTerms` (`BillPaymentTerms`)
- `subtotalAmount` (`number`)
- `taxAmount` (`number`)
- `extraTaxAmount` (`number`)
- `shippingAmount` (`number`)
- `totalAmount` (`number`)
- `paidAmount` (`number`)
- `balanceAmount` (`number`): 未付金额 = 合计 − 已付
- `status` (`string`): UNPAID 待付款 / PARTIALLY_PAID 部分付款 / PAID 已付款 / VOIDED 已作废
- `remark` (`string`)
- `attachments` (`PaymentAttachmentResult[]`)
- `voidedAt` (`string (date-time)`)
- `voidReason` (`string`)
- `createTime` (`string (date-time)`)
- `version` (`int32`)
- `dueDateRequired` (`boolean`): 账期会算出到期日：为 true 时到期日不能清空
- `templateId` (`string (int64)`): 开账单时记的账单模板；为空表示当时还没有账单模板
- `templateName` (`string`): 出 PDF 实际用的模板名称（没记或已不在时是当前默认账单模板）；都没有为空，按内置版式；列表为空
- `lines` (`BillResult.Line[]`): 明细，按行号；列表为空
- `applications` (`BillResult.Application[]`): 付款核销记录（含已撤销），按时间升序；列表为空
- `events` (`PaymentEventResult[]`): 操作记录，按时间倒序；列表为空

#### `BillResult.Application`
一笔付款核销。
- `id` (`string (int64)`): 核销行主键，撤销核销用它
- `supplierPaymentId` (`string (int64)`)
- `paymentNo` (`string`)
- `paymentDate` (`string (date)`)
- `paymentMethod` (`string`)
- `amount` (`number`)
- `status` (`string`): ACTIVE 有效 / REVOKED 已撤销
- `appliedAt` (`string (date-time)`): 核销时刻（UTC）
- `appliedBy` (`string`)
- `appliedByName` (`string`)
- `revokedAt` (`string (date-time)`): 撤销时刻（UTC），没撤销为空
- `revokedBy` (`string`)
- `revokedByName` (`string`)

#### `BillResult.Line`
一行明细。
- `id` (`string (int64)`)
- `lineNo` (`int32`)
- `purchaseOrderItemId` (`string (int64)`): 关联的采购行；为空是额外行
- `sku` (`string`)
- `productName` (`string`)
- `variantName` (`string`)
- `uomCode` (`string`)
- `quantity` (`number`): 数量（采购单位）
- `baseQuantity` (`number`): 基准数量；额外行为空
- `unitPrice` (`number`)
- `taxIncluded` (`boolean`): 单价是否含税
- `taxRate` (`number`): 税率百分数；为空表示手填税额
- `taxAmount` (`number`)
- `amount` (`number`): 行净额（不含税）

#### `BillSummaryResult`
应付账单列表顶部汇总。金额按币种分开，不跨币种相加。
- `total` (`int64 (number | string)`): 账单总张数
- `countByStatus` (`map<string, int64 (number | string)>`): 各状态张数
- `overdueCount` (`int64 (number | string)`): 逾期张数：待付款、部分付款且到期日早于今天
- `unpaidAmounts` (`InvoiceSummaryResult.CurrencyAmount[]`): 有效账单的未付金额（合计 − 已付），按币种
- `paidAmounts` (`InvoiceSummaryResult.CurrencyAmount[]`): 有效账单的已付金额，按币种

#### `BillUpdateRequest`
改账单：到期日、供应商账单号、备注、附件（开出后只有这几项能改；明细、金额、账单日期不在请求里，传了也不生效）。 二态语义：字段为 null 表示不改。供应商账单号、备注传空串表示清空；附件传完整列表替换，传空列表表示清空。 到期日要清空时传 `clearDueDate = true`（采购单账期会算出到期日的账单不能清空）。
- `dueDate` (`string (date)`): 新到期日；null 不改
- `clearDueDate` (`boolean`): 为 true 时清空到期日，此时忽略 dueDate
- `supplierBillNo` (`string`): 长度: [0, 64]；新供应商账单号；null 不改，空串清空
- `remark` (`string`): 长度: [0, 512]；新备注；null 不改，空串清空
- `attachmentFileIds` (`string (int64)[]`): 新的完整附件文件 id 列表；null 不改，空列表清空
- `version*` (`int32`): 详情里拿到的版本号；账单已被别人改过时报并发修改

#### `InvoiceSummaryResult.CurrencyAmount`
- `currency` (`string`)
- `amount` (`number`)

#### `OpenBillResult`
可核销的账单（待付款、部分付款），付款单核销表格的一行。
- `billId` (`string (int64)`)
- `billNo` (`string`)
- `supplierBillNo` (`string`)
- `purchaseOrderId` (`string (int64)`)
- `purchaseOrderNo` (`string`)
- `currency` (`string`)
- `billDate` (`string (date)`)
- `dueDate` (`string (date)`)
- `totalAmount` (`number`)
- `paidAmount` (`number`)
- `balanceAmount` (`number`): 未付金额 = 合计 − 已付

#### `PaymentAttachmentResult`
收付款单附件，下载走 `/app-api/v1/files/{fileId}/download`。
- `fileId` (`string (int64)`): 文件 id（oms_file）
- `fileName` (`string`): 文件名

#### `PaymentEventResult`
收付款单的一条操作记录。
- `id` (`string (int64)`)
- `eventType` (`string`): CREATED 录入 / APPLIED 核销 / UNAPPLIED 撤销核销 / VOIDED 作废 / UPDATED 改备注或附件
- `detail` (`map<string, object>`)
- `operator` (`string`): 操作人（用户 id 或系统 / 应用标识）
- `operatorName` (`string`): 操作人姓名，查不到为空
- `occurredAt` (`string (date-time)`)

#### `PaymentSummaryResult`
收付款单列表顶部汇总。金额按币种分开，不跨币种相加。
- `total` (`int64 (number | string)`): 总张数
- `countByStatus` (`map<string, int64 (number | string)>`): 各状态张数
- `unappliedAmounts` (`InvoiceSummaryResult.CurrencyAmount[]`): 未核销、部分核销单据的未核销金额，按币种；带了客户 / 供应商时就是它的预收 / 预付余额

#### `PaymentUpdateRequest`
改收付款单的备注与附件（录入后只有这两项能改；金额、日期、客户等不在请求里，传了也不生效）。 二态语义：字段为 null 表示不改。备注传空串表示清空；附件传完整列表替换，传空列表表示清空。
- `remark` (`string`): 长度: [0, 512]；新备注；null 不改，空串清空
- `attachmentFileIds` (`string (int64)[]`): 新的完整附件文件 id 列表；null 不改，空列表清空
- `version*` (`int32`): 详情里拿到的版本号；单据已被别人改过时报并发修改

#### `PaymentVoidRequest`
作废收付款单。
- `reason*` (`string`): 长度: [0, 512]；作废原因，必填

#### `SupplierPaymentApplyRequest`
把付款单的钱核销到账单。
- `applications*` (`SupplierPaymentCreateRequest.ApplicationLine[]`): 核销明细，至少一行；同一张账单只能出现一次

#### `SupplierPaymentCreateRequest`
录入一张付款单，可以同时核销到账单。
- `supplierId*` (`string (int64)`): 供应商，必填
- `currency*` (`string`): 长度: [0, 8]；币种，必填，例 USD
- `amount*` (`number`): 付款金额，大于 0、最多两位小数
- `paymentDate*` (`string (date)`): 付款日期
- `paymentMethod` (`string`): 长度: [0, 32]；付款方式：CASH / BANK_TRANSFER / CARD / CHECK / THIRD_PARTY / OTHER，可空
- `referenceNo` (`string`): 长度: [0, 128]；参考号（银行流水号、支票号），可空
- `remark` (`string`): 长度: [0, 512]；备注，可空
- `attachmentFileIds` (`string (int64)[]`): 附件文件 id（先调 /app-api/v1/files/upload 上传），可空
- `purchaseOrderId` (`string (int64)`): 关联的采购单，可空：必须是该供应商的、已下达 / 已完成 / 已关闭、同币种
- `applications` (`SupplierPaymentCreateRequest.ApplicationLine[]`): 同时核销的账单，可空；本次核销为 0 的行不要传

#### `SupplierPaymentCreateRequest.ApplicationLine`
核销到一张账单。
- `billId*` (`string (int64)`): 账单
- `amount*` (`number`): 核销金额，大于 0、最多两位小数

#### `SupplierPaymentResult`
- `id` (`string (int64)`)
- `paymentNo` (`string`)
- `supplierId` (`string (int64)`)
- `supplierName` (`string`)
- `purchaseOrderId` (`string (int64)`)
- `purchaseOrderNo` (`string`)
- `currency` (`string`)
- `amount` (`number`)
- `appliedAmount` (`number`)
- `unappliedAmount` (`number`): 未核销金额 = 金额 − 已核销
- `status` (`string`): UNAPPLIED 未核销 / PARTIALLY_APPLIED 部分核销 / APPLIED 已核销 / VOIDED 已作废
- `paymentDate` (`string (date)`)
- `paymentMethod` (`string`)
- `referenceNo` (`string`)
- `remark` (`string`)
- `attachments` (`PaymentAttachmentResult[]`)
- `voidedAt` (`string (date-time)`)
- `voidReason` (`string`)
- `createTime` (`string (date-time)`)
- `version` (`int32`)
- `applications` (`SupplierPaymentResult.Application[]`): 核销记录（含已撤销），按时间升序；列表为空
- `events` (`PaymentEventResult[]`): 操作记录，按时间倒序；列表为空

#### `SupplierPaymentResult.Application`
一笔核销到账单。
- `id` (`string (int64)`): 核销行主键，撤销核销用它
- `billId` (`string (int64)`)
- `billNo` (`string`)
- `purchaseOrderId` (`string (int64)`)
- `purchaseOrderNo` (`string`)
- `amount` (`number`)
- `status` (`string`): ACTIVE 有效 / REVOKED 已撤销
- `appliedAt` (`string (date-time)`): 核销时刻（UTC）
- `appliedBy` (`string`)
- `appliedByName` (`string`): 核销人姓名，查不到为空
- `revokedAt` (`string (date-time)`): 撤销时刻（UTC），没撤销为空
- `revokedBy` (`string`)
- `revokedByName` (`string`)
