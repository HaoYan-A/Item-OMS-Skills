# 财务应收、红冲单与单据模板

覆盖销售发票（`oms invoices`）、客户收款单（`oms customer-payments`）、客户红冲单（`oms credit-notes`）与 PDF 单据模板（`oms document-templates`）的查询、下载、核销、退款、邮件发送与设置维护。命令行示例以 `oms` 开头；内置宿主使用 `oms_cli` 时将 `oms` 后的参数拆为 `args` 数组。雪花 ID 一律保留字符串精度，金额建议加引号保持十进制精确。

通用写操作规则：
- 先用 `oms <资源> input-schema <动作>` 查看字段契约与示例；`--data` 接受内联 JSON、`@工作区文件`（外部终端还支持 `-` 从标准输入读取）。
- 所有写操作支持 `--preview`（只读核对前态与拟变更差异，不发幂等键，与 `--dry-run` 互斥）和 `--dry-run`（仅打印请求计划，不发请求）。实际落库须在核对目标、金额、版本与影响后带 `--yes` 提交。
- **幂等键**：本分册除 `invoices batch-create` 与只读 `--preview` 外，其余 JSON 写操作均发送 `X-OMS-Idempotency-Key`（默认自动生成并回显在 `meta.idempotency_key`，重试同一逻辑操作时透传 `--idempotency-key <原键>`）。**`invoices batch-create` 不支持请求重放键且拒绝 `--idempotency-key`**；结果未知时先查 `oms tasks list` / `oms tasks get <taskId>` 与 `oms invoices by-order <salesOrderId>`，严禁盲目重复提交。
- **PDF 下载（`--to <path>`）**：`invoices pdf`、`credit-notes pdf`、`document-templates preview` 均要求 `--to <path>`（内置宿主须传工作区相对路径，如 `reports/inv-001.pdf`）；仅新建文件、拒绝覆盖已有路径，且后端返回错误时不会把错误体写成伪 PDF。

跨模块衔接：
- 按开票进度筛选销售订单：`oms sales-orders list --invoice-status NONE --invoice-status PARTIAL --size 20`（取值：`NONE` | `PARTIAL` | `FULL` | `OVER`），详见[销售订单](sales-orders.md)。
- 账期字典维护见[账期](payment-terms.md)；售后单审批与退货退款流程见[售后单](after-sales-orders.md)；应付账单与供应商付款见[财务应付](finance-payables.md)。

## 第 1 节 销售发票查询、草稿、PDF 与单张开票

```bash
# 分页列表（支持关键词、状态、逾期截止日与销售单）、状态与逾期汇总、按销售单查询
oms invoices list --keyword 'SO-202612,Acme' --status UNPAID --status PARTIALLY_PAID --size 20
oms invoices list --overdue-before 2026-12-20 --size 20
oms invoices list --sales-order-id 2071234567890123456 --size 20
oms invoices summary --keyword Acme --today 2026-12-20
oms invoices by-order 2071234567890123456

# 读取开票草稿（核对 invoiceable、可开数量、nextInvoiceNo、默认到期日与地址）
oms invoices draft --sales-order-id 2071234567890123456 --invoice-date 2026-12-20

# 查看详情（含明细行、收款/红冲核销记录与时间线）并下载 PDF
oms invoices get 2071234567890123500
oms invoices pdf 2071234567890123500 --to reports/invoice-2071234567890123500.pdf

# 单张开票（先查契约、--preview 核对，再 --yes 提交）
oms invoices input-schema create
oms invoices create --data @invoice.json --preview
oms invoices create --data @invoice.json --yes
```

- `--status` 枚举：`UNPAID` | `PARTIALLY_PAID` | `PAID` | `VOIDED` | `CANCELLED`（可重复传或逗号分隔）。
- 逾期不是状态：`--overdue-before <日期>` 只列待收款、部分收款且到期日早于该日的发票，传账号时区的今天即为「已逾期」；`summary --today <日期>` 按同一口径返回 `overdueCount`，不传按 UTC 当天算。同时返回的 `collectibleCount` 是需催收的张数：待收款、部分收款里，到期日是当天或更早的，加上没有到期日的（没设账期，或账期不自动计算到期日）。
- 开票前先查 `invoices draft`，核对 `invoiceable` 是否为 `true`，并将返回的 `nextInvoiceNo` 填入 `expectedNextInvoiceNo` 防止并发重复开票；草稿报 `invoiceable=false` 时 `--preview` 会带出警告。
- 明细行中无 `salesOrderItemId` 的额外费用行不允许传正的 `discountAmount` 或 `taxAmount`；当销售订单未关联客户时，必须在请求体补传 `customerId`。

## 第 2 节 批量开票、发邮件、作废与开票设置

```bash
# 批量按默认草稿开票（异步任务，高危；可选 --follow 轮询，--wait-seconds 1-1800 默认 120）
oms invoices input-schema batch-create
oms invoices batch-create --data '{"ids":["2071234567890123456","2071234567890123457"],"invoiceDate":"2026-12-20"}' --preview
oms invoices batch-create --data '{"ids":["2071234567890123456","2071234567890123457"],"invoiceDate":"2026-12-20"}' --follow --wait-seconds 180 --yes

# 读取默认收件人与邮件草稿，再发送发票 PDF 邮件（高危）
oms invoices email-draft 2071234567890123500
oms invoices input-schema send-email
oms invoices send-email 2071234567890123500 --data '{"to":["ap@customer.example.com"],"cc":["billing@merchant.example.com"]}' --preview
oms invoices send-email 2071234567890123500 --data '{"to":["ap@customer.example.com"],"cc":["billing@merchant.example.com"]}' --yes

# 作废未付款的有效发票（高危；--data 可省略，缺省送 {}）
oms invoices input-schema void
oms invoices void 2071234567890123500 --data '{"reason":"账单地址有误需重开"}' --preview
oms invoices void 2071234567890123500 --data '{"reason":"账单地址有误需重开"}' --yes

# 查询与整份覆写商户开票设置（公司名、地址、电话、回复邮箱、Logo、付款指引）
oms invoices settings get
oms invoices input-schema settings.update
oms invoices settings update --data @invoice-settings.json --preview
oms invoices settings update --data @invoice-settings.json --yes
```

- **高危二次确认红线**：`invoices batch-create`（一次最多 1000 单）、`invoices send-email`（对外发邮件且不可撤回）与 `invoices void`（作废发票）在 `--preview` 返回 `risk: "high"`；**即使首轮提问带有「直接执行」等措辞，也必须先 `--preview` 展示目标与影响，等用户新一轮明确确认后再带 `--yes` 执行**。
- `invoices batch-create` 不带 `--follow` 时立即返回 `{ taskId, taskNo, taskType }`，后续用 `oms tasks get <taskId>` 与 `oms tasks items <taskId>` 查逐单结果；带 `--follow` 超时后返回 `timedOut: true`，任务仍在后台执行，不要重新提交。
- `invoices settings update` 为**整份覆盖**：请求体中省略、为 `null` 或空白字符串的字段（`companyName`、`address`、`phone`、`email`、`logoUrl`、`paymentInstructions`）都会被清空；提交前务必先 `settings get` 并通过 `--preview` 核对 `context.clearedFields`。

## 第 3 节 客户收款单与发票核销

```bash
# 收款列表、汇总、待核销开放发票查询与详情
oms customer-payments list --customer-id 2071234567890123400 --currency USD --status UNAPPLIED --status PARTIALLY_APPLIED --date-from 2026-12-01 --date-to 2026-12-31 --size 20
oms customer-payments summary --customer-id 2071234567890123400
oms customer-payments open-invoices --customer-id 2071234567890123400 --currency USD --sales-order-id 2071234567890123456
oms customer-payments get 2071234567890123600

# 录入收款单（可同时核销多张发票）与后续追加核销
oms customer-payments input-schema create
oms customer-payments create --data @payment.json --preview
oms customer-payments create --data @payment.json --yes

oms customer-payments input-schema apply
oms customer-payments apply 2071234567890123600 --data '{"applications":[{"invoiceId":"2071234567890123500","amount":"150.00"}]}' --preview
oms customer-payments apply 2071234567890123600 --data '{"applications":[{"invoiceId":"2071234567890123500","amount":"150.00"}]}' --yes

# 修改备注或附件（须核对 --if-version）
oms customer-payments input-schema update
oms customer-payments update 2071234567890123600 --if-version 1 --data '{"remark":"已核对银行水单"}' --preview
oms customer-payments update 2071234567890123600 --if-version 1 --data '{"remark":"已核对银行水单"}' --yes

# 撤销单条核销、把没核销的钱退给客户、作废退款、作废收款单（均高危）
oms customer-payments revoke-application 2071234567890123610 --preview
oms customer-payments revoke-application 2071234567890123610 --yes

oms customer-payments input-schema refund
oms customer-payments refund 2071234567890123600 --if-version 1 --data '{"amount":"100.00","refundDate":"2026-12-31","refundMethod":"BANK_TRANSFER","referenceNo":"REF-002"}' --preview
oms customer-payments refund 2071234567890123600 --if-version 1 --data '{"amount":"100.00","refundDate":"2026-12-31","refundMethod":"BANK_TRANSFER","referenceNo":"REF-002"}' --yes

oms customer-payments input-schema void-refund
oms customer-payments void-refund 2071234567890123600 2071234567890123620 --data '{"reason":"退款金额录错"}' --preview
oms customer-payments void-refund 2071234567890123600 2071234567890123620 --data '{"reason":"退款金额录错"}' --yes

oms customer-payments input-schema void
oms customer-payments void 2071234567890123600 --data '{"reason":"重复录入"}' --preview
oms customer-payments void 2071234567890123600 --data '{"reason":"重复录入"}' --yes
```

- 状态枚举：`UNAPPLIED` | `PARTIALLY_APPLIED` | `APPLIED` | `VOIDED`；收款方式 `paymentMethod`：`CASH` | `BANK_TRANSFER` | `CARD` | `CHECK` | `THIRD_PARTY` | `OTHER`。
- 金额最多两位小数，同一次核销中每张 `invoiceId` 最多出现一次；`update` 至少传 `remark` 或 `attachmentFileIds` 之一（传 `""` / `[]` 清空），并建议传 `--if-version <version>` 防并发覆盖。
- **附件**：先 `oms files upload <文件> --yes`（PDF、JPG、PNG、WebP，最大 10 MiB；文件可以是路径、网址或 base64，见 [传文件](file-sources.md)），把返回的 `fileId` 填进 `create` 或 `update` 的 `attachmentFileIds`，最多 20 个。建单失败重试时用同一个 `fileId`，不重新上传。
- **退款**：`refund` 只能退没核销的钱（`unappliedAmount`），已核销的先 `revoke-application` 再退；只记在收款单上，不改销售订单。直接登记在订单上的收款在订单上退，发过票要退货款的走售后单和红冲单。
- **高危二次确认红线**：`customer-payments revoke-application`（撤销核销恢复发票欠款）、`customer-payments refund`（登记真实对外退款）、`customer-payments void-refund` 与 `customer-payments void`（作废收款单，须先撤销全部已核销记录、作废全部退款）在 `--preview` 返回 `risk: "high"`，须先预览再等用户新一轮确认后执行。

## 第 4 节 红冲单（Credit Notes）、抵扣与退款

```bash
# 列表、汇总、详情与 PDF 下载
oms credit-notes list --customer-id 2071234567890123400 --status UNAPPLIED --status PARTIALLY_APPLIED --size 20
oms credit-notes list --after-sales-order-id 2071234567890123800 --size 10
oms credit-notes summary --customer-id 2071234567890123400
oms credit-notes get 2071234567890123700
oms credit-notes pdf 2071234567890123700 --to reports/credit-note-2071234567890123700.pdf

# 在已审批退款类售后单上手动生成红冲单
oms credit-notes input-schema generate
oms credit-notes generate --data '{"afterSalesOrderId":"2071234567890123800","afterSalesVersion":2}' --preview
oms credit-notes generate --data '{"afterSalesOrderId":"2071234567890123800","afterSalesVersion":2}' --yes

# 将剩余红冲额度抵扣到发票（支持 --if-version）
oms credit-notes input-schema apply
oms credit-notes apply 2071234567890123700 --if-version 0 --data '{"applications":[{"invoiceId":"2071234567890123500","amount":"120.00"}]}' --preview
oms credit-notes apply 2071234567890123700 --if-version 0 --data '{"applications":[{"invoiceId":"2071234567890123500","amount":"120.00"}]}' --yes

# 撤销红冲抵扣、登记现金/银行退款、作废退款、作废红冲单（均高危）
oms credit-notes revoke-application 2071234567890123710 --preview
oms credit-notes revoke-application 2071234567890123710 --yes

oms credit-notes input-schema refund
oms credit-notes refund 2071234567890123700 --if-version 1 --data '{"amount":"50.00","refundDate":"2026-12-20","refundMethod":"BANK_TRANSFER","referenceNo":"REF-001"}' --preview
oms credit-notes refund 2071234567890123700 --if-version 1 --data '{"amount":"50.00","refundDate":"2026-12-20","refundMethod":"BANK_TRANSFER","referenceNo":"REF-001"}' --yes

oms credit-notes input-schema void-refund
oms credit-notes void-refund 2071234567890123700 2071234567890123720 --data '{"reason":"退款流水录入错误"}' --preview
oms credit-notes void-refund 2071234567890123700 2071234567890123720 --data '{"reason":"退款流水录入错误"}' --yes

oms credit-notes input-schema void
oms credit-notes void 2071234567890123700 --if-version 2 --data '{"reason":"售后退货数量需调整"}' --preview
oms credit-notes void 2071234567890123700 --if-version 2 --data '{"reason":"售后退货数量需调整"}' --yes
```

- 红冲单状态枚举：`UNAPPLIED` | `PARTIALLY_APPLIED` | `APPLIED` | `VOIDED`；抵扣金额与退款金额之和不得超过 `remainingAmount`。
- **记到销售订单**（只有手工 / B2B 订单）：红冲单开出来，本订单的应收就减掉它；作废后加回来。抵本订单的发票不再记订单收款；抵同一客户别的订单的发票，本订单记已退、那张订单记已收；退款给客户，本订单记已退。撤销抵扣、作废退款时，当时记的一起作废。
- `apply`、`refund`、`void` 均支持 `--if-version <version>` 乐观锁校验（与 `--data.version` 二选一或同时核对一致）。
- **高危二次确认红线**：`credit-notes revoke-application`、`credit-notes refund`（登记真实对外退款）、`credit-notes void-refund` 与 `credit-notes void`（作废未核销/未退款红冲单并使关联售后单退回处理中）在 `--preview` 返回 `risk: "high"`，须先预览并获用户新一轮确认后再带 `--yes` 执行。

## 第 5 节 单据 PDF 模板管理（INVOICE / BILL / CREDIT_NOTE）

`oms document-templates` 统一管理销售发票（`INVOICE`）、应付账单（`BILL`）与红冲单（`CREDIT_NOTE`）三类单据的 PDF 模板，支持可视化配置模式（`CONFIG`）与 Mustache HTML/CSS 代码模式（`CODE`）。

```bash
# 按单据类型列模板、读内置默认配置与代码、查详情与版本历史
oms document-templates list --doc-type INVOICE
oms document-templates defaults --doc-type BILL
oms document-templates get 2071234567890123900
oms document-templates versions 2071234567890123900
oms document-templates version 2071234567890123900 1

# 试渲染未保存模板为本地 PDF（只读，可用示例数据或指定真实单据 documentId）
oms document-templates input-schema preview
oms document-templates preview --data '{"docType":"INVOICE","mode":"CONFIG","config":{"title":"TAX INVOICE","accentColor":"#0f4c81","fontSize":"MEDIUM"}}' --to reports/template-preview.pdf

# 新建、整份保存（试渲染校验通过后自增 versionNo）、设为默认、删除（高危）
oms document-templates input-schema create
oms document-templates create --data '{"docType":"INVOICE","name":"Wholesale Net 30"}' --preview
oms document-templates create --data '{"docType":"INVOICE","name":"Wholesale Net 30"}' --yes

oms document-templates input-schema save
oms document-templates save 2071234567890123900 --if-version 1 --data @template-save.json --preview
oms document-templates save 2071234567890123900 --if-version 1 --data @template-save.json --yes

oms document-templates set-default 2071234567890123900 --preview
oms document-templates set-default 2071234567890123900 --yes

oms document-templates delete 2071234567890123900 --preview
oms document-templates delete 2071234567890123900 --yes
```

- `create` 后 `docType` 不可修改；传 `copyFromId` 可从同类型现有模板复制；传 `mode`（及 `config`、`code`）则直接按给定内容新建，此时不看 `copyFromId`，服务端先试渲染，有错就不建。
- `save` 在服务端先试渲染验证通过才递增 `versionNo`（内部请求超时 60s）；`mode: "CODE"` 时必填非空 `code`（最大 100000 字符），`mode: "CONFIG"` 会丢弃自定义 `code`。务必传 `--if-version <versionNo>` 防止覆盖他人修改。
- **高危二次确认红线**：`document-templates delete`（仅可删除非默认且未被单据引用的模板）在 `--preview` 返回 `risk: "high"`，须先预览再等用户新一轮确认后带 `--yes` 执行。
