# 财务应收、单据模板与账期

> 涵盖：销售发票、客户收款与核销、红冲单与退款、开票设置、单据打印模板、账期字典。共 **46** 个端点、**49** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **CreditNote 红冲单**（10）
  - `GET /app-api/v1/credit-notes` — 红冲单分页列表：按红冲单号、订单号、售后单号、客户名搜索（多个词可重复传或用逗号分隔，任一命中），按状态、客户、币种、售后单筛选
  - `GET /app-api/v1/credit-notes/{id}` — 红冲单详情：明细、核销、退款与操作记录
  - `POST /app-api/v1/credit-notes/{id}/applications` — 把红冲单的额度抵到发票上（可多张、可部分）
  - `GET /app-api/v1/credit-notes/{id}/pdf` — 红冲单 PDF：download=true 时作为附件下载，否则内联预览
  - `POST /app-api/v1/credit-notes/{id}/refunds` — 登记一笔退款（把额度退给客户）
  - `POST /app-api/v1/credit-notes/{id}/refunds/{refundId}/void` — 作废一笔退款，额度回到红冲单
  - `POST /app-api/v1/credit-notes/{id}/void` — 作废待核销的红冲单，售后单回到处理中
  - `POST /app-api/v1/credit-notes/applications/{applicationId}/revoke` — 撤销一笔红冲抵扣：额度回到红冲单，发票未收金额恢复，作废当时记到订单上的收款和已退
  - `POST /app-api/v1/credit-notes/generate` — 在售后单上手动生成红冲单（自动生成没到或作废后重新生成），已有有效红冲单时返回它
  - `GET /app-api/v1/credit-notes/summary` — 列表顶部汇总：各状态张数，剩余额度按币种；带客户时就是该客户的可用红冲额度
- **CustomerPayment 收款单**（11）
  - `GET /app-api/v1/customer-payments` — 收款单分页列表：按单号、客户名、参考号搜索（多个词可重复传或用逗号分隔，任一命中），按状态、客户、币种、收款日期筛选
  - `POST /app-api/v1/customer-payments` — 录入一张收款单，可同时核销到发票
  - `GET /app-api/v1/customer-payments/{id}` — 收款单详情：核销记录、退款记录与操作记录
  - `PATCH /app-api/v1/customer-payments/{id}` — 改备注与附件
  - `POST /app-api/v1/customer-payments/{id}/applications` — 把收款单的钱核销到发票（可多张、可部分）
  - `POST /app-api/v1/customer-payments/{id}/refunds` — 登记一笔退款（把没核销的钱退给客户）
  - `POST /app-api/v1/customer-payments/{id}/refunds/{refundId}/void` — 作废一笔退款，钱回到收款单
  - `POST /app-api/v1/customer-payments/{id}/void` — 作废没有核销、没有退款的收款单
  - `POST /app-api/v1/customer-payments/applications/{applicationId}/revoke` — 撤销一笔核销：钱回到收款单，发票未收金额恢复，作废当时写的订单收款
  - `GET /app-api/v1/customer-payments/open-invoices` — 可核销的发票：客户某币种的待收款、部分收款发票，关联订单的排最前
  - `GET /app-api/v1/customer-payments/summary` — 列表顶部汇总：各状态张数，未核销金额按币种；带客户时就是该客户的预收余额
- **Document Template 单据模板（发票、应付账单、红冲单）**（10）
  - `GET /app-api/v1/invoice-templates` — 当前商户某种单据的全部模板，按创建先后
  - `POST /app-api/v1/invoice-templates` — 新建单据模板：从这种单据的内置默认开始、复制同类型的一套，或按给定内容（mode、config、code）建；这种单据还没有默认模板时新建的就是默认
  - `GET /app-api/v1/invoice-templates/{id}` — 单据模板详情
  - `PUT /app-api/v1/invoice-templates/{id}` — 整份保存单据模板：先用这种单据的示例数据试渲染，模板有错就拦下；版本号加 1 并记一版历史
  - `DELETE /app-api/v1/invoice-templates/{id}` — 删除单据模板；默认模板、已有单据（含作废的）用过的模板不能删
  - `PUT /app-api/v1/invoice-templates/{id}/default` — 设为这种单据的默认模板，同类型原来的默认模板取消默认
  - `GET /app-api/v1/invoice-templates/{id}/versions` — 模板的历史版本，新的在前
  - `GET /app-api/v1/invoice-templates/{id}/versions/{versionNo}` — 某个历史版本的内容；回退就是把它载进编辑器再保存
  - `GET /app-api/v1/invoice-templates/defaults` — 某种单据的内置默认：默认配置，以及代码模式从它改起的默认版式源码
  - `POST /app-api/v1/invoice-templates/preview` — 用还没保存的模板预览 PDF：这种单据的示例数据或其中一张；模板有错返回错误与出错位置
- **Invoice 销售发票**（10）
  - `GET /app-api/v1/invoices` — 发票分页列表：按发票号、订单号、客户采购单号、客户名搜索（多个词可重复传或用逗号分隔，任一命中），按状态、逾期、订单、客户（可多选）筛选
  - `POST /app-api/v1/invoices` — 开一张发票；订单没客户时要选客户
  - `GET /app-api/v1/invoices/{id}` — 发票详情：行、收款核销与动态
  - `POST /app-api/v1/invoices/{id}/email` — 把发票 PDF 发给客户
  - `GET /app-api/v1/invoices/{id}/email-draft` — 发邮件弹窗的默认收件人、抄送、主题与正文
  - `GET /app-api/v1/invoices/{id}/pdf` — 发票 PDF；download=true 时按附件下载，否则在浏览器里预览
  - `POST /app-api/v1/invoices/{id}/void` — 作废还没收款的发票
  - `GET /app-api/v1/invoices/by-order/{salesOrderId}` — 一张订单的全部发票
  - `GET /app-api/v1/invoices/draft` — 开票弹窗预填：还没开的数量、折扣、税、运费、地址、账期与到期日
  - `GET /app-api/v1/invoices/summary` — 列表顶部汇总：各状态张数、逾期张数（today 前到期未收清）、需催收张数（today 或更早到期、或没有到期日的未收清），未收与已收金额按币种分开；可按订单、客户（可多选）筛
- **Invoice Setting 开票设置**（2）
  - `GET /app-api/v1/invoice-settings` — 当前商户的开票设置，没保存过返回全空
  - `PUT /app-api/v1/invoice-settings` — 整份保存开票设置
- **Payment Term 账期**（3）
  - `GET /app-api/v1/payment-terms` — 列出当前商户的账期
  - `POST /app-api/v1/payment-terms` — 新建账期，或带 id 和当前版本修改
  - `DELETE /app-api/v1/payment-terms/{id}` — 按当前版本删除账期；还被客户或供应商设为默认账期时拒绝

## 接口详情

### CreditNote 红冲单

#### `GET /app-api/v1/credit-notes` — 红冲单分页列表：按红冲单号、订单号、售后单号、客户名搜索（多个词可重复传或用逗号分隔，任一命中），按状态、客户、币种、售后单筛选
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string[]`): repeat-key
  - `statuses` (`string[]`): repeat-key
  - `customerId` (`string (int64)`)
  - `currency` (`string`)
  - `afterSalesOrderId` (`string (int64)`)
- **Response** (`RespData.data`): `RespPage<CreditNoteResult>`

#### `GET /app-api/v1/credit-notes/{id}` — 红冲单详情：明细、核销、退款与操作记录
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CreditNoteResult`

#### `POST /app-api/v1/credit-notes/{id}/applications` — 把红冲单的额度抵到发票上（可多张、可部分）
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CreditNoteApplyRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/credit-notes/{id}/pdf` — 红冲单 PDF：download=true 时作为附件下载，否则内联预览
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**: `download` (`boolean`, 默认: `false`)
- **Response**: PDF 二进制流（非 `RespData` 信封）

#### `POST /app-api/v1/credit-notes/{id}/refunds` — 登记一笔退款（把额度退给客户）
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CreditNoteRefundRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/credit-notes/{id}/refunds/{refundId}/void` — 作废一笔退款，额度回到红冲单
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)；`refundId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `PaymentVoidRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/credit-notes/{id}/void` — 作废待核销的红冲单，售后单回到处理中
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CreditNoteVoidRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/credit-notes/applications/{applicationId}/revoke` — 撤销一笔红冲抵扣：额度回到红冲单，发票未收金额恢复，作废当时记到订单上的收款和已退
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `applicationId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/credit-notes/generate` — 在售后单上手动生成红冲单（自动生成没到或作废后重新生成），已有有效红冲单时返回它
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Body** (`application/json`, 必填): `CreditNoteGenerateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/credit-notes/summary` — 列表顶部汇总：各状态张数，剩余额度按币种；带客户时就是该客户的可用红冲额度
- **Query 参数**: `keyword` (`string[]`, repeat-key)；`customerId` (`string (int64)`)
- **Response** (`RespData.data`): `PaymentSummaryResult`

### CustomerPayment 收款单

#### `GET /app-api/v1/customer-payments` — 收款单分页列表：按单号、客户名、参考号搜索（多个词可重复传或用逗号分隔，任一命中），按状态、客户、币种、收款日期筛选
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string[]`): repeat-key
  - `statuses` (`string[]`): repeat-key
  - `customerId` (`string (int64)`)
  - `currency` (`string`)
  - `dateFrom` (`string (date)`)
  - `dateTo` (`string (date)`)
- **Response** (`RespData.data`): `RespPage<CustomerPaymentResult>`

#### `POST /app-api/v1/customer-payments` — 录入一张收款单，可同时核销到发票
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Body** (`application/json`, 必填): `CustomerPaymentCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/customer-payments/{id}` — 收款单详情：核销记录、退款记录与操作记录
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CustomerPaymentResult`

#### `PATCH /app-api/v1/customer-payments/{id}` — 改备注与附件
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `PaymentUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/customer-payments/{id}/applications` — 把收款单的钱核销到发票（可多张、可部分）
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CustomerPaymentApplyRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/customer-payments/{id}/refunds` — 登记一笔退款（把没核销的钱退给客户）
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CustomerPaymentRefundRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/customer-payments/{id}/refunds/{refundId}/void` — 作废一笔退款，钱回到收款单
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)；`refundId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `PaymentVoidRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/customer-payments/{id}/void` — 作废没有核销、没有退款的收款单
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `PaymentVoidRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/customer-payments/applications/{applicationId}/revoke` — 撤销一笔核销：钱回到收款单，发票未收金额恢复，作废当时写的订单收款
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `applicationId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/customer-payments/open-invoices` — 可核销的发票：客户某币种的待收款、部分收款发票，关联订单的排最前
- **Query 参数**:
  - `customerId*` (`string (int64)`)
  - `currency*` (`string`)
  - `salesOrderId` (`string (int64)`)
- **Response** (`RespData.data`): `OpenInvoiceResult[]`

#### `GET /app-api/v1/customer-payments/summary` — 列表顶部汇总：各状态张数，未核销金额按币种；带客户时就是该客户的预收余额
- **Query 参数**: `keyword` (`string[]`, repeat-key)；`customerId` (`string (int64)`)
- **Response** (`RespData.data`): `PaymentSummaryResult`

### Document Template 单据模板（发票、应付账单、红冲单）

#### `GET /app-api/v1/invoice-templates` — 当前商户某种单据的全部模板，按创建先后
- **Query 参数**: `docType*` (`string`, 枚举: `INVOICE | BILL | CREDIT_NOTE`)
- **Response** (`RespData.data`): `InvoiceTemplateSummaryResult[]`

#### `POST /app-api/v1/invoice-templates` — 新建单据模板：从这种单据的内置默认开始、复制同类型的一套，或按给定内容（mode、config、code）建；这种单据还没有默认模板时新建的就是默认
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Body** (`application/json`, 必填): `InvoiceTemplateCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/invoice-templates/{id}` — 单据模板详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `InvoiceTemplateResult`

#### `PUT /app-api/v1/invoice-templates/{id}` — 整份保存单据模板：先用这种单据的示例数据试渲染，模板有错就拦下；版本号加 1 并记一版历史
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `InvoiceTemplateSaveRequest`
- **Response** (`RespData.data`): `InvoiceTemplateResult`

#### `DELETE /app-api/v1/invoice-templates/{id}` — 删除单据模板；默认模板、已有单据（含作废的）用过的模板不能删
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/v1/invoice-templates/{id}/default` — 设为这种单据的默认模板，同类型原来的默认模板取消默认
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/invoice-templates/{id}/versions` — 模板的历史版本，新的在前
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `InvoiceTemplateVersionResult[]`

#### `GET /app-api/v1/invoice-templates/{id}/versions/{versionNo}` — 某个历史版本的内容；回退就是把它载进编辑器再保存
- **Path 参数**: `id*` (`string (int64)`)；`versionNo*` (`int32`)
- **Response** (`RespData.data`): `InvoiceTemplateContentResult`

#### `GET /app-api/v1/invoice-templates/defaults` — 某种单据的内置默认：默认配置，以及代码模式从它改起的默认版式源码
- **Query 参数**: `docType*` (`string`, 枚举: `INVOICE | BILL | CREDIT_NOTE`)
- **Response** (`RespData.data`): `InvoiceTemplateContentResult`

#### `POST /app-api/v1/invoice-templates/preview` — 用还没保存的模板预览 PDF：这种单据的示例数据或其中一张；模板有错返回错误与出错位置
- **Body** (`application/json`, 必填): `InvoiceTemplatePreviewRequest`
- **Response**: PDF 二进制流（非 `RespData` 信封）

### Invoice 销售发票

#### `GET /app-api/v1/invoices` — 发票分页列表：按发票号、订单号、客户采购单号、客户名搜索（多个词可重复传或用逗号分隔，任一命中），按状态、逾期、订单、客户（可多选）筛选
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string[]`): repeat-key
  - `statuses` (`string[]`): repeat-key
  - `overdueBefore` (`string (date)`)
  - `salesOrderId` (`string (int64)`)
  - `customerIds` (`string (int64)[]`): repeat-key
- **Response** (`RespData.data`): `RespPage<InvoiceResult>`

#### `POST /app-api/v1/invoices` — 开一张发票；订单没客户时要选客户
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Body** (`application/json`, 必填): `InvoiceCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/invoices/{id}` — 发票详情：行、收款核销与动态
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `InvoiceResult`

#### `POST /app-api/v1/invoices/{id}/email` — 把发票 PDF 发给客户
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `InvoiceEmailRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/invoices/{id}/email-draft` — 发邮件弹窗的默认收件人、抄送、主题与正文
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `InvoiceEmailDraftResult`

#### `GET /app-api/v1/invoices/{id}/pdf` — 发票 PDF；download=true 时按附件下载，否则在浏览器里预览
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**: `download` (`boolean`, 默认: `false`)
- **Response**: PDF 二进制流（非 `RespData` 信封）

#### `POST /app-api/v1/invoices/{id}/void` — 作废还没收款的发票
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `InvoiceVoidRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/invoices/by-order/{salesOrderId}` — 一张订单的全部发票
- **Path 参数**: `salesOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `InvoiceResult[]`

#### `GET /app-api/v1/invoices/draft` — 开票弹窗预填：还没开的数量、折扣、税、运费、地址、账期与到期日
- **Query 参数**: `salesOrderId*` (`string (int64)`)；`invoiceDate` (`string (date)`)
- **Response** (`RespData.data`): `InvoiceDraftResult`

#### `GET /app-api/v1/invoices/summary` — 列表顶部汇总：各状态张数、逾期张数（today 前到期未收清）、需催收张数（today 或更早到期、或没有到期日的未收清），未收与已收金额按币种分开；可按订单、客户（可多选）筛
- **Query 参数**:
  - `keyword` (`string[]`): repeat-key
  - `salesOrderId` (`string (int64)`)
  - `customerIds` (`string (int64)[]`): repeat-key
  - `today` (`string (date)`)
- **Response** (`RespData.data`): `InvoiceSummaryResult`

### Invoice Setting 开票设置

#### `GET /app-api/v1/invoice-settings` — 当前商户的开票设置，没保存过返回全空
- **Response** (`RespData.data`): `InvoiceSettingResult`

#### `PUT /app-api/v1/invoice-settings` — 整份保存开票设置
- **请求说明**: 支持 `X-OMS-Idempotency-Key` 幂等
- **Body** (`application/json`, 必填): `InvoiceSettingRequest`
- **Response** (`RespData.data`): `boolean`

### Payment Term 账期

#### `GET /app-api/v1/payment-terms` — 列出当前商户的账期
- **Response** (`RespData.data`): `PaymentTermResponse[]`

#### `POST /app-api/v1/payment-terms` — 新建账期，或带 id 和当前版本修改
- **Body** (`application/json`, 必填): `PaymentTermRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `DELETE /app-api/v1/payment-terms/{id}` — 按当前版本删除账期；还被客户或供应商设为默认账期时拒绝
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**: `version*` (`int32`)
- **Response** (`RespData.data`): `boolean`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `CreditNoteApplyRequest`
把红冲单的额度抵到发票上。
- `version*` (`int32`): 页面上红冲单的版本号，与当前不一致时报「刚被别人改过」
- `applications*` (`CustomerPaymentCreateRequest.ApplicationLine[]`): 抵扣明细，至少一行；同一张发票只能出现一次

#### `CreditNoteGenerateRequest`
在售后单上手动生成红冲单（自动生成没到，或作废后重新生成）。
- `afterSalesOrderId*` (`string (int64)`): 售后单 id
- `afterSalesVersion*` (`int32`): 页面上售后单的版本号，与当前不一致时报「售后单刚被别人改过」

#### `CreditNoteRefundRequest`
红冲单登记退款。
- `version*` (`int32`): 页面上红冲单的版本号
- `amount*` (`number`): 退款金额，大于 0，不超过剩余额度
- `refundDate*` (`string (date)`): 退款日期（日历日）
- `refundMethod` (`string`): 长度: [0, 32]；退款方式：CASH / BANK_TRANSFER / CARD / CHECK / THIRD_PARTY / OTHER，可空
- `referenceNo` (`string`): 长度: [0, 128]；参考号，可空
- `remark` (`string`): 长度: [0, 512]；备注，可空

#### `CreditNoteResult`
- `id` (`string (int64)`)
- `creditNoteNo` (`string`)
- `afterSalesOrderId` (`string (int64)`)
- `afterSalesNo` (`string`)
- `salesOrderId` (`string (int64)`)
- `salesOrderNo` (`string`)
- `customerId` (`string (int64)`)
- `customerName` (`string`)
- `currency` (`string`)
- `creditDate` (`string (date)`)
- `taxesIncluded` (`boolean`)
- `subtotalAmount` (`number`)
- `taxAmount` (`number`)
- `totalAmount` (`number`)
- `appliedAmount` (`number`)
- `refundedAmount` (`number`)
- `remainingAmount` (`number`): 剩余额度 = 合计 − 已核销 − 已退款
- `status` (`string`)
- `reason` (`string`)
- `billToAddress` (`InvoiceAddress`)
- `shipToAddress` (`InvoiceAddress`)
- `voidedAt` (`string (date-time)`)
- `voidedBy` (`string`)
- `voidedByName` (`string`)
- `voidReason` (`string`)
- `createTime` (`string (date-time)`)
- `version` (`int32`)
- `templateId` (`string (int64)`): 生成时记的红冲单模板；为空表示当时还没有红冲单模板
- `templateName` (`string`): 出 PDF 实际用的模板名称（没记或已不在时是当前默认红冲单模板）；都没有为空，按内置版式；列表为空
- `lines` (`CreditNoteResult.Line[]`): 明细；列表为空
- `applications` (`CreditNoteResult.Application[]`): 抵发票的核销（含已撤销）；列表为空
- `refunds` (`CreditNoteResult.Refund[]`): 退款（含已作废）；列表为空
- `events` (`PaymentEventResult[]`): 操作记录；列表为空

#### `CreditNoteResult.Application`
- `id` (`string (int64)`)
- `invoiceId` (`string (int64)`)
- `invoiceNo` (`string`)
- `salesOrderId` (`string (int64)`)
- `salesOrderNo` (`string`)
- `amount` (`number`)
- `status` (`string`)
- `appliedAt` (`string (date-time)`)
- `appliedBy` (`string`)
- `appliedByName` (`string`)
- `revokedAt` (`string (date-time)`)
- `revokedBy` (`string`)
- `revokedByName` (`string`)

#### `CreditNoteResult.Line`
- `id` (`string (int64)`)
- `lineNo` (`int32`)
- `sku` (`string`)
- `productName` (`string`)
- `variantName` (`string`)
- `uomCode` (`string`)
- `quantity` (`int32`)
- `unitPrice` (`number`)
- `amount` (`number`)
- `taxAmount` (`number`)
- `netAmount` (`number`): 行显示金额：不含税单价的订单 = 行红冲金额 − 行税额；含税单价的订单 = 行红冲金额

#### `CreditNoteResult.Refund`
- `id` (`string (int64)`)
- `amount` (`number`)
- `refundDate` (`string (date)`)
- `refundMethod` (`string`)
- `referenceNo` (`string`)
- `remark` (`string`)
- `status` (`string`)
- `createdAt` (`string (date-time)`)
- `createdBy` (`string`)
- `createdByName` (`string`)
- `voidedAt` (`string (date-time)`)
- `voidedBy` (`string`)
- `voidedByName` (`string`)
- `voidReason` (`string`)

#### `CreditNoteVoidRequest`
作废红冲单。
- `version*` (`int32`): 页面上红冲单的版本号
- `reason*` (`string`): 长度: [0, 512]；作废原因，必填

#### `CustomerPaymentApplyRequest`
把收款单的钱核销到发票。
- `applications*` (`CustomerPaymentCreateRequest.ApplicationLine[]`): 核销明细，至少一行；同一张发票只能出现一次

#### `CustomerPaymentCreateRequest`
录入一张收款单，可以同时核销到发票。
- `customerId*` (`string (int64)`): 客户，必填
- `currency*` (`string`): 长度: [0, 8]；币种，必填，例 USD
- `amount*` (`number`): 收款金额，大于 0、最多两位小数
- `paymentDate*` (`string (date)`): 收款日期
- `paymentMethod` (`string`): 长度: [0, 32]；收款方式：CASH / BANK_TRANSFER / CARD / CHECK / THIRD_PARTY / OTHER，可空
- `referenceNo` (`string`): 长度: [0, 128]；参考号（银行流水号、支票号），可空
- `remark` (`string`): 长度: [0, 512]；备注，可空
- `attachmentFileIds` (`string (int64)[]`): 附件文件 id（先调 /app-api/v1/files/upload 上传），可空
- `salesOrderId` (`string (int64)`): 关联的销售订单（只用于标注），可空
- `applications` (`CustomerPaymentCreateRequest.ApplicationLine[]`): 同时核销的发票，可空；本次核销为 0 的行不要传

#### `CustomerPaymentCreateRequest.ApplicationLine`
核销到一张发票。
- `invoiceId*` (`string (int64)`): 发票
- `amount*` (`number`): 核销金额，大于 0、最多两位小数

#### `CustomerPaymentRefundRequest`
收款单登记退款。
- `version*` (`int32`): 页面上收款单的版本号
- `amount*` (`number`): 退款金额，大于 0，不超过未核销金额
- `refundDate*` (`string (date)`): 退款日期（日历日）
- `refundMethod` (`string`): 长度: [0, 32]；退款方式：CASH / BANK_TRANSFER / CARD / CHECK / THIRD_PARTY / OTHER，可空
- `referenceNo` (`string`): 长度: [0, 128]；参考号，可空
- `remark` (`string`): 长度: [0, 512]；备注，可空

#### `CustomerPaymentResult`
- `id` (`string (int64)`)
- `paymentNo` (`string`)
- `customerId` (`string (int64)`)
- `customerName` (`string`)
- `salesOrderId` (`string (int64)`)
- `salesOrderNo` (`string`)
- `currency` (`string`)
- `amount` (`number`)
- `appliedAmount` (`number`)
- `refundedAmount` (`number`): 已退款金额（有效退款之和）
- `unappliedAmount` (`number`): 未核销金额 = 金额 − 已核销 − 已退款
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
- `applications` (`CustomerPaymentResult.Application[]`): 核销记录（含已撤销），按时间升序；列表为空
- `refunds` (`CustomerPaymentResult.Refund[]`): 退款记录（含已作废），按时间升序；列表为空
- `events` (`PaymentEventResult[]`): 操作记录，按时间倒序；列表为空

#### `CustomerPaymentResult.Application`
一笔核销。
- `id` (`string (int64)`): 核销行主键，撤销核销用它
- `invoiceId` (`string (int64)`)
- `invoiceNo` (`string`)
- `salesOrderId` (`string (int64)`)
- `salesOrderNo` (`string`)
- `amount` (`number`)
- `status` (`string`): ACTIVE 有效 / REVOKED 已撤销
- `appliedAt` (`string (date-time)`): 核销时刻（UTC）
- `appliedBy` (`string`)
- `appliedByName` (`string`): 核销人姓名，查不到为空
- `revokedAt` (`string (date-time)`): 撤销时刻（UTC），没撤销为空
- `revokedBy` (`string`)
- `revokedByName` (`string`)

#### `CustomerPaymentResult.Refund`
一笔退款。
- `id` (`string (int64)`): 退款记录主键，作废退款用它
- `amount` (`number`)
- `refundDate` (`string (date)`)
- `refundMethod` (`string`)
- `referenceNo` (`string`)
- `remark` (`string`)
- `status` (`string`): ACTIVE 有效 / VOIDED 已作废
- `createdAt` (`string (date-time)`): 登记时刻（UTC）
- `createdBy` (`string`)
- `createdByName` (`string`): 登记人姓名，查不到为空
- `voidedAt` (`string (date-time)`): 作废时刻（UTC），没作废为空
- `voidedBy` (`string`)
- `voidedByName` (`string`)
- `voidReason` (`string`)

#### `InvoiceAddress`
发票上的地址快照（`invoice.bill_to_address` / `ship_to_address`），开票时从订单冻结，可改。
- `contactName` (`string`): 联系人
- `company` (`string`): 公司
- `phone` (`string`): 电话
- `email` (`string`): 邮箱
- `country` (`string`): 国家名称
- `countryCode` (`string`): 国家编码，例 US
- `province` (`string`): 省 / 州
- `city` (`string`): 城市
- `district` (`string`): 区县
- `street1` (`string`): 街道地址
- `street2` (`string`): 补充地址
- `postalCode` (`string`): 邮编

#### `InvoiceCreateRequest`
开一张发票。
- `salesOrderId*` (`string (int64)`)
- `invoiceDate` (`string (date)`): 开票日期，为空按 UTC 当天
- `dueDate` (`string (date)`): 到期日，为空按账期推算
- `paymentTermId` (`string (int64)`): 账期，为空表示不设
- `billTo` (`InvoiceAddress`)
- `shipTo` (`InvoiceAddress`)
- `discountAmount` (`number`): 订单级折扣，为空按 0
- `shippingAmount` (`number`): 运费，为空按 0
- `lines*` (`InvoiceCreateRequest.Line[]`)
- `templateId` (`string (int64)`): 发票模板，为空用默认模板
- `expectedNextInvoiceNo` (`string`): 长度: [0, 64]；预填草稿拿到的下一张发票号（可选）；若提交时已有新发票开出则报冲突，防止旧草稿重收运费与折扣
- `salesRep` (`string`): 长度: [0, 128]；销售代表名称（可选，最长 128 字）
- `remarks` (`string`): 长度: [0, 4000]；发票备注（可选，最长 4000 字）
- `customerId` (`string (int64)`): 客户：订单没客户时必填，订单有客户时不传

#### `InvoiceCreateRequest.Line`
发票行。
- `salesOrderItemId` (`string (int64)`): 关联的订单行；为空表示自由行（不计入订单开票进度）
- `sku` (`string`): 长度: [0, 128]
- `productName` (`string`): 长度: [0, 256]
- `variantName` (`string`): 长度: [0, 128]
- `uomCode` (`string`): 长度: [0, 32]
- `quantity` (`int32`)
- `unitPrice` (`number`)
- `discountAmount` (`number`)
- `taxAmount` (`number`)

#### `InvoiceDraftResult`
开票弹窗的预填内容。
- `salesOrderId` (`string (int64)`)
- `salesOrderNo` (`string`)
- `orderStatus` (`string`)
- `invoiceable` (`boolean`): 能不能开：订单已确认或已完成（已取消的只限发过货的手工 / B2B 订单），且还有没开完的数量
- `nextInvoiceNo` (`string`): 这次开出来的发票号
- `currency` (`string`)
- `invoiceDate` (`string (date)`)
- `dueDate` (`string (date)`)
- `paymentTermId` (`string (int64)`)
- `paymentTerms` (`InvoicePaymentTerms`)
- `customerId` (`string (int64)`)
- `customerName` (`string`)
- `purchaseOrderNo` (`string`)
- `billTo` (`InvoiceAddress`)
- `shipTo` (`InvoiceAddress`)
- `discountAmount` (`number`): 订单级优惠：各行按还没开的件数带入的份额，加上分不到行的部分；不超过有效发票还没带走的，也不超过这张的小计加运费
- `shippingAmount` (`number`): 运费：已有有效发票带过时为 0
- `taxesIncluded` (`boolean`)
- `orderLines` (`InvoiceDraftResult.OrderLine[]`): 订单的全部行；还有没开数量的行就是弹窗的默认行
- `salesRep` (`string`): 默认销售代表名称，取自销售订单快照；为空表示未指定
- `remarks` (`string`): 默认发票备注，取自销售订单备注；为空表示未填
- `buyerDataRestricted` (`boolean`): 渠道按规定不用买家信息建客户档案；订单没客户时页面提示选渠道通用客户
- `reissueOfInvoiceNo` (`string`): 重开时沿用了日期的那张作废发票号；不是重开为空
- `orderDiscountLeft` (`number`): 订单级优惠里有效发票还没带走的部分，改件数重算优惠时的上限
- `unallocatedOrderDiscount` (`number`): 订单级优惠里分不到行的部分（超出各行金额合计的那部分），跟运费走；运费开过为 0

#### `InvoiceDraftResult.OrderLine`
订单行与它的开票情况。
- `salesOrderItemId` (`string (int64)`)
- `lineNo` (`int32`)
- `sku` (`string`)
- `productName` (`string`)
- `variantName` (`string`)
- `uomCode` (`string`)
- `orderedQuantity` (`int32`): 下单数量
- `effectiveQuantity` (`int32`): 有效需求（扣掉取消、退款，取消剩余封顶），订单取消时为 0
- `billableQuantity` (`int32`): 可开件数：订单没取消按有效需求；取消后手工 / B2B 订单按已发件数，渠道订单为 0
- `invoicedQuantity` (`int32`): 有效发票已开数量
- `remainingQuantity` (`int32`): 还没开的数量 = 可开件数 − 已开，不小于 0
- `unitPrice` (`number`)
- `lineDiscountAmount` (`number`): 整行折扣，改数量时按占比重算用
- `lineTaxAmount` (`number`): 整行税额，改数量时按占比重算用
- `discountAmount` (`number`): 按没开数量带入的折扣（开到整行最后一件时用剩余金额补齐）
- `taxAmount` (`number`): 按没开数量带入的税额（同上）
- `invoicedDiscountAmount` (`number`): 有效发票已带入的行折扣，改数量时算补齐用
- `invoicedTaxAmount` (`number`): 有效发票已带入的行税额，改数量时算补齐用
- `lineOrderDiscountAmount` (`number`): 订单级优惠按各行金额分到整行的部分，改数量时按件数重算这一行该带的优惠
- `orderDiscountAmount` (`number`): 按没开数量该带的订单级优惠（已开件数的份不再带）

#### `InvoiceEmailDraftResult`
发邮件弹窗的默认内容。
- `to` (`string[]`): 默认收件人：客户的财务联系人，没有就用客户邮箱
- `cc` (`string[]`): 默认抄送：点发送的人
- `replyTo` (`string`): 回信地址：开票设置里的邮箱，没填就用发送人的邮箱
- `subject` (`string`)
- `body` (`string`)

#### `InvoiceEmailRequest`
发发票邮件。
- `to*` (`string[]`)
- `cc` (`string[]`)
- `subject` (`string`): 长度: [0, 300]；主题，为空用默认主题
- `body` (`string`): 长度: [0, 20000]；纯文本正文，为空用默认正文

#### `InvoicePaymentTerms`
发票上的账期快照（`invoice.payment_terms_snapshot`），开票时从订单或所选账期冻结。
- `id` (`string (int64)`): 账期主键
- `code` (`string`): 账期编码，例 NET30
- `name` (`string`): 账期名称，例 Net 30
- `dueRule` (`string`): 到期规则：DAYS / MONTH_END / NEXT_MONTH_DAY / NONE
- `dueDays` (`int32`): 到期天数，DAYS 与 MONTH_END 用
- `dueDayOfMonth` (`int32`): 次月几号，NEXT_MONTH_DAY 用
- `prepayPercent` (`number`): 预付比例

#### `InvoiceResult`
- `id` (`string (int64)`)
- `invoiceNo` (`string`)
- `salesOrderId` (`string (int64)`)
- `salesOrderNo` (`string`)
- `sequenceNo` (`int32`)
- `status` (`string`)
- `currency` (`string`)
- `invoiceDate` (`string (date)`)
- `dueDate` (`string (date)`)
- `paymentTermId` (`string (int64)`)
- `paymentTerms` (`InvoicePaymentTerms`)
- `customerId` (`string (int64)`)
- `customerName` (`string`)
- `purchaseOrderNo` (`string`)
- `billTo` (`InvoiceAddress`)
- `shipTo` (`InvoiceAddress`)
- `subtotalAmount` (`number`)
- `discountAmount` (`number`)
- `shippingAmount` (`number`)
- `taxAmount` (`number`)
- `taxesIncluded` (`boolean`)
- `totalAmount` (`number`)
- `paidAmount` (`number`): 已收金额：有效核销之和
- `balanceAmount` (`number`): 未收金额 = 合计 − 已收
- `voidedAt` (`string (date-time)`)
- `voidReason` (`string`)
- `cancelledAt` (`string (date-time)`)
- `createTime` (`string (date-time)`)
- `version` (`int32`)
- `orderInvoiceStatus` (`string`): 订单的开票进度，OVER 时页面提示「多开了」
- `paymentRecordable` (`boolean`): 收款核销时会不会同步订单收款（手工 / 自建渠道单会，渠道单不会）；列表为空
- `templateId` (`string (int64)`): 开票时选的模板；为空表示开票时还没有模板
- `templateName` (`string`): 出 PDF 实际用的模板名称（没选或已不在时是默认模板）；都没有为空，按内置默认版式；列表为空
- `lines` (`InvoiceResult.Line[]`)
- `events` (`InvoiceResult.Event[]`)
- `salesRep` (`string`): 销售代表名称快照；为空表示未填
- `remarks` (`string`): 发票备注；为空表示未填
- `applications` (`InvoiceResult.Application[]`): 收款核销（含已撤销），按时间升序；列表为空
- `receivableBlock` (`string`): 不能登记收款的原因：NO_CUSTOMER 没有客户 / ORDER_CANCELLED 订单发货前已取消；已收款的只会带 ORDER_CANCELLED；能收、已作废、已取消或列表为空

#### `InvoiceResult.Application`
一笔核销：收款单核销或红冲单抵扣。
- `id` (`string (int64)`): 核销行主键，撤销核销用它（按来源调收款单或红冲单的撤销）
- `customerPaymentId` (`string (int64)`): 来源收款单；红冲单抵扣为空
- `paymentNo` (`string`): 收款单号；红冲单抵扣为空
- `paymentDate` (`string (date)`): 收款日期；红冲单抵扣为空（看核销时刻）
- `paymentMethod` (`string`): 收款方式，可空
- `amount` (`number`)
- `status` (`string`): ACTIVE 有效 / REVOKED 已撤销
- `appliedAt` (`string (date-time)`): 核销时刻（UTC）
- `appliedBy` (`string`): 核销人（用户 id 或系统标识）
- `appliedByName` (`string`): 核销人姓名，查不到为空
- `revokedAt` (`string (date-time)`): 撤销时刻（UTC），没撤销为空
- `revokedBy` (`string`): 撤销人
- `revokedByName` (`string`): 撤销人姓名
- `sourceType` (`string`): 来源：CUSTOMER_PAYMENT 收款单 / CREDIT_NOTE 红冲单 / SALES_ORDER 销售订单（直接记在订单上的收款，开票时自动核销）
- `sourceId` (`string (int64)`): 来源单据 id
- `sourceNo` (`string`): 来源单号（收款单号、红冲单号或销售订单号）

#### `InvoiceResult.Event`
操作记录。
- `id` (`string (int64)`)
- `eventType` (`string`)
- `detail` (`map<string, object>`)
- `operator` (`string`): 操作人（用户 id 或系统 / 应用标识）
- `operatorName` (`string`): 操作人姓名，查不到为空
- `occurredAt` (`string (date-time)`)

#### `InvoiceResult.Line`
- `id` (`string (int64)`)
- `lineNo` (`int32`)
- `salesOrderItemId` (`string (int64)`)
- `sku` (`string`)
- `productName` (`string`)
- `variantName` (`string`)
- `uomCode` (`string`)
- `quantity` (`int32`)
- `unitPrice` (`number`)
- `discountAmount` (`number`)
- `taxAmount` (`number`)
- `amount` (`number`)

#### `InvoiceSettingRequest`
保存开票设置；整份覆盖，空串或不传按清空处理。
- `companyName` (`string`): 长度: [0, 256]
- `address` (`string`): 长度: [0, 1024]；公司地址，多行
- `phone` (`string`): 长度: [0, 64]
- `email` (`string`): 长度: [0, 254]；收发票问题的邮箱，也是发票邮件的回信地址
- `logoUrl` (`string`): 长度: [0, 1024]；标志图片地址（http / https，PNG / JPEG / GIF，2MB 以内）
- `paymentInstructions` (`string`): 长度: [0, 2048]；付款说明，多行，印在发票底部

#### `InvoiceSettingResult`
开票设置；没保存过时各字段为空。
- `companyName` (`string`)
- `address` (`string`)
- `phone` (`string`)
- `email` (`string`)
- `logoUrl` (`string`)
- `paymentInstructions` (`string`)

#### `InvoiceSummaryResult`
发票列表顶部汇总。金额按币种分开，不跨币种相加。
- `total` (`int64 (number | string)`): 发票总张数
- `countByStatus` (`map<string, int64 (number | string)>`): 各状态张数
- `overdueCount` (`int64 (number | string)`): 逾期张数：待收款、部分收款且到期日早于今天
- `collectibleCount` (`int64 (number | string)`): 需催收张数：待收款、部分收款，且到期日是今天或更早，或没有到期日（没设账期，或账期不自动计算到期日）
- `unpaidAmounts` (`InvoiceSummaryResult.CurrencyAmount[]`): 有效发票的未收金额（合计 − 已收），按币种
- `paidAmounts` (`InvoiceSummaryResult.CurrencyAmount[]`): 有效发票的已收金额，按币种

#### `InvoiceSummaryResult.CurrencyAmount`
- `currency` (`string`)
- `amount` (`number`)

#### `InvoiceTemplateConfig`
单据模板配置（invoice_template.config）：配置模式按它套内置版式，代码模式的模板代码里也能引用。 发票、应付账单、红冲单共用这个结构，栏目开关、各处文字、明细列有哪些按单据类型的字段清单（`TemplateDocType`）。 缺的项按默认补（见 `InvoiceTemplateDomainService.normalize`），全取默认时出来的 PDF 与内置版式一致。
- `title` (`string`): 标题，默认按单据类型：INVOICE / BILL / CREDIT NOTE
- `accentColor` (`string`): 主色，#RRGGBB：标题、明细表头下划线、合计上划线用它；默认 #1f2328
- `fontSize` (`string`): 正文字号档：SMALL / MEDIUM / LARGE，默认 MEDIUM
- `show` (`map<string, boolean>`): 各栏目显隐，键见单据类型的清单。例：{"logo": true, "dueDate": true, "buyerContact": false}
- `labels` (`map<string, string>`): 各处文字，键见单据类型的清单。例：{"invoiceNo": "Invoice #", "total": "Total"}
- `columns` (`InvoiceTemplateConfig.Column[]`): 明细列，按显示顺序，每列可隐藏、改列名
- `footerText` (`string`): 页脚条款或备注，多行，印在最后；为空不印

#### `InvoiceTemplateConfig.Column`
明细列。
- `key` (`string`): 列，取值见 `InvoiceTemplateColumn`
- `label` (`string`): 列名
- `visible` (`boolean`): 是否显示

#### `InvoiceTemplateContentResult`
模板内容：内置默认，或某个历史版本。
- `mode` (`string`): CONFIG / CODE
- `config` (`InvoiceTemplateConfig`): 已补齐的配置
- `code` (`string`): 模板代码；内置默认给的是默认版式的源码，代码模式从它改起

#### `InvoiceTemplateCreateRequest`
新建单据模板。
- `docType*` (`string`): 枚举: `INVOICE | BILL | CREDIT_NOTE`；哪种单据的模板：INVOICE 发票 / BILL 应付账单 / CREDIT_NOTE 红冲单；建好后不能改
- `name*` (`string`): 长度: [0, 64]
- `copyFromId` (`string (int64)`): 复制哪套模板（只能是同一种单据的）；为空从这种单据的内置默认开始
- `mode` (`string`): 格式: `CONFIG|CODE`；按给定内容新建时传：CONFIG 配置模式 / CODE 代码模式；传了就用下面的配置和代码，不看 copyFromId
- `config` (`InvoiceTemplateConfig`): 给定内容的配置；缺的项按默认补
- `code` (`string`): 长度: [0, 100000]；给定内容的模板代码，代码模式必填；配置模式忽略

#### `InvoiceTemplatePreviewRequest`
用还没保存的模板预览 PDF。
- `docType*` (`string`): 枚举: `INVOICE | BILL | CREDIT_NOTE`；哪种单据的模板：INVOICE 发票 / BILL 应付账单 / CREDIT_NOTE 红冲单
- `mode*` (`string`): 格式: `CONFIG|CODE`；CONFIG 配置模式 / CODE 代码模式
- `config` (`InvoiceTemplateConfig`): 配置；缺的项按这种单据的默认补
- `code` (`string`): 长度: [0, 100000]；模板代码，代码模式必填
- `documentId` (`string (int64)`): 用这种单据的哪一张的数据（发票、账单或红冲单 id）；为空用示例数据，查不到报不存在

#### `InvoiceTemplateResult`
单据模板详情。
- `id` (`string (int64)`)
- `docType` (`string`): 单据类型：INVOICE 发票 / BILL 应付账单 / CREDIT_NOTE 红冲单
- `name` (`string`)
- `defaultTemplate` (`boolean`): 是否这种单据的默认模板
- `mode` (`string`): CONFIG / CODE
- `config` (`InvoiceTemplateConfig`): 已补齐的配置
- `code` (`string`): 模板代码，配置模式为空
- `versionNo` (`int32`): 当前版本号
- `updateTime` (`string (date-time)`): 最后保存时间（UTC）

#### `InvoiceTemplateSaveRequest`
整份保存单据模板；保存前会用示例数据试渲染，模板有错就拦下。
- `name*` (`string`): 长度: [0, 64]
- `mode*` (`string`): 格式: `CONFIG|CODE`；CONFIG 配置模式 / CODE 代码模式
- `config` (`InvoiceTemplateConfig`): 配置；缺的项按默认补
- `code` (`string`): 长度: [0, 100000]；模板代码（Mustache + HTML / CSS），代码模式必填；配置模式忽略，切回配置模式即丢弃代码
- `versionNo*` (`int32`): 这次改动从第几版改起（打开编辑页时的版本号）；保存时已被别人存成新版本就拒绝

#### `InvoiceTemplateSummaryResult`
模板列表的一行。
- `id` (`string (int64)`)
- `docType` (`string`): 单据类型：INVOICE 发票 / BILL 应付账单 / CREDIT_NOTE 红冲单
- `name` (`string`)
- `defaultTemplate` (`boolean`): 是否这种单据的默认模板
- `mode` (`string`): CONFIG / CODE
- `versionNo` (`int32`): 当前版本号
- `updateTime` (`string (date-time)`): 最后保存时间（UTC）

#### `InvoiceTemplateVersionResult`
模板的一个历史版本。
- `versionNo` (`int32`)
- `mode` (`string`): 这一版的模式：CONFIG / CODE
- `operator` (`string`): 保存人（用户 id）
- `operatorName` (`string`): 保存人姓名，查不到为空
- `savedAt` (`string (date-time)`): 保存时间（UTC）

#### `InvoiceVoidRequest`
作废发票，原因可空。
- `reason` (`string`): 长度: [0, 500]

#### `OpenInvoiceResult`
可核销的发票（待收款、部分收款），收款单核销表格的一行。
- `invoiceId` (`string (int64)`)
- `invoiceNo` (`string`)
- `salesOrderId` (`string (int64)`)
- `salesOrderNo` (`string`)
- `currency` (`string`)
- `invoiceDate` (`string (date)`)
- `dueDate` (`string (date)`)
- `totalAmount` (`number`)
- `paidAmount` (`number`)
- `balanceAmount` (`number`): 未收金额 = 合计 − 已收
- `blockedReason` (`string`): 不能收款的原因：ORDER_CANCELLED 订单发货前已取消；能收为空。不能收的行页面置灰，自动分配跳过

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

#### `PaymentTermRequest`
账期的保存参数：不带 id 为新建，带 id 和当前版本为修改。
- `id` (`string (int64)`)
- `version` (`int32`)
- `code*` (`string`): 长度: [0, 64]
- `name*` (`string`): 长度: [0, 128]
- `baseDate` (`string`): 起算日期：INVOICE / RECEIPT / ORDER，缺省 INVOICE；只对采购生效，销售一律从开票日期起算
- `dueRule` (`string`): 到期规则：DAYS / MONTH_END / NEXT_MONTH_DAY / NONE，缺省 DAYS
- `dueDays` (`int32`): 范围: [0, 3650]；到期增加天数（0–3650），缺省 0
- `dueDayOfMonth` (`int32`): 范围: [1, 31]；次月到期日 1–31，NEXT_MONTH_DAY 必填
- `prepayPercent` (`number`): 范围: [0, 100]；预付比例 0–100（最多 6 位小数），缺省 0

#### `PaymentTermResponse`
账期。
- `id` (`string (int64)`)
- `code` (`string`)
- `name` (`string`)
- `baseDate` (`string`)
- `dueRule` (`string`)
- `dueDays` (`int32`)
- `dueDayOfMonth` (`int32`)
- `prepayPercent` (`number`)
- `version` (`int32`)

#### `PaymentUpdateRequest`
改收付款单的备注与附件（录入后只有这两项能改；金额、日期、客户等不在请求里，传了也不生效）。 二态语义：字段为 null 表示不改。备注传空串表示清空；附件传完整列表替换，传空列表表示清空。
- `remark` (`string`): 长度: [0, 512]；新备注；null 不改，空串清空
- `attachmentFileIds` (`string (int64)[]`): 新的完整附件文件 id 列表；null 不改，空列表清空
- `version*` (`int32`): 详情里拿到的版本号；单据已被别人改过时报并发修改

#### `PaymentVoidRequest`
作废收付款单。
- `reason*` (`string`): 长度: [0, 512]；作废原因，必填
