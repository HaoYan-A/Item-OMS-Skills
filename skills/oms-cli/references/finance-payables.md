# 财务应付（应付账单与供应商付款单）

覆盖供应商应付账单（`oms bills`）与供应商付款单（`oms supplier-payments`）的查询、草稿预检、预付款自动抵扣、PDF 下载、账单核销与作废操作。命令行示例以 `oms` 开头；内置宿主使用 `oms_cli` 时将 `oms` 后的参数拆为 `args` 数组。雪花 ID 一律保留字符串精度，金额与数量建议加引号保持十进制精确。

通用写操作规则：
- 先用 `oms bills input-schema <动作>` 或 `oms supplier-payments input-schema <动作>` 查看字段契约与示例；`--data` 接受内联 JSON、`@工作区文件`（外部终端支持 `-`）。
- 所有写操作支持 `--preview`（只读核对前态、草稿令牌与差异，不发幂等键，与 `--dry-run` 互斥）和 `--dry-run`（仅打印请求计划）；实际提交须在确认后加 `--yes`。
- **幂等键**：应付账单与供应商付款单的全部 JSON 写操作均发送 `X-OMS-Idempotency-Key`（自动生成并回显在 `meta.idempotency_key`），超时或网络异常后须先查详情/列表核实，仅对同一逻辑操作复用 `--idempotency-key <原键>`。
- **PDF 下载（`--to <path>`）**：`oms bills pdf <billId> --to <path>` 仅新建文件且拒绝覆盖已有文件；内置宿主传相对工作区根目录路径（如 `reports/bill-001.pdf`）。应付账单 PDF 模板（`--doc-type BILL`）维护见[财务应收与单据模板](finance-receivables.md)第 5 节。

跨模块衔接：采购单生命周期与实收验收见[采购管理](purchasing.md)；账期字典与到期日计算规则见[账期](payment-terms.md)。

## 第 1 节 应付账单查询、草稿、PDF 与建单

```bash
# 分页查询（支持关键词、状态、逾期截止日、供应商、采购单、币种与账单日期区间）与汇总
oms bills list --keyword 'PO-202612,Acme' --status UNPAID --status PARTIALLY_PAID --overdue-before 2026-12-31 --currency USD --size 20
oms bills list --supplier-id 2071234567890123400 --purchase-order-id 2071234567890123456 --bill-date-from 2026-12-01 --bill-date-to 2026-12-31 --size 20
oms bills summary --supplier-id 2071234567890123400 --today 2026-12-20
oms bills by-purchase-order 2071234567890123456

# 从采购单获取开账草稿（含可开账行、默认税额、到期日、可用预付款与 draftToken）
oms bills draft --purchase-order-id 2071234567890123456 --bill-date 2026-12-20

# 查看账单详情（含明细行、付款核销与时间线）并下载 PDF
oms bills get 2071234567890123500
oms bills pdf 2071234567890123500 --to reports/bill-2071234567890123500.pdf

# 基于草稿创建应付账单（可选 applyPrepayments: true 自动抵扣采购单关联预付款）
oms bills input-schema create
oms bills create --data @bill.json --preview
oms bills create --data @bill.json --yes
```

- 账单状态枚举：`UNPAID` | `PARTIALLY_PAID` | `PAID` | `VOIDED`。
- **草稿防陈旧（`draftToken`）**：建单前先运行 `oms bills draft --purchase-order-id <poId> [--bill-date YYYY-MM-DD]`，确认 `billable: true`（为 `false` 时查看 `blockReason`）并将返回的 `draftToken` 原样写入请求体；`--preview` 会实时比对 `context.draftTokenMatches` 及 `context.prepayments` 可用预付款清单。
- **自动抵扣预付款**：若采购单已关联未核销预付款且希望建单时一并抵扣，在 `create` 请求体传 `"applyPrepayments": true`，先经 `--preview` 展示待抵扣预付款明细再提交。
- 明细行中 `purchaseOrderItemId` 不可重复；无 `purchaseOrderItemId` 的额外费用行必须填非空 `productName`；数量最多 10 位小数、单价最多 6 位小数、税额与运费最多 2 位小数。

## 第 2 节 应付账单更新与作废

```bash
# 修改可编辑字段（到期日/清空到期日、供应商账单号、备注、附件），带 --if-version 防并发覆盖
oms bills input-schema update
oms bills update 2071234567890123500 --if-version 0 --data '{"dueDate":"2027-01-15","supplierBillNo":"SUP-INV-001","remark":"与供应商确认顺延"}' --preview
oms bills update 2071234567890123500 --if-version 0 --data '{"dueDate":"2027-01-15","supplierBillNo":"SUP-INV-001","remark":"与供应商确认顺延"}' --yes

# 作废未付款应付账单并退回采购单可开账数量（高危）
oms bills input-schema void
oms bills void 2071234567890123500 --data '{"reason":"供应商重开发票"}' --preview
oms bills void 2071234567890123500 --data '{"reason":"供应商重开发票"}' --yes
```

- `update` 至少提供 `dueDate`、`clearDueDate: true`、`supplierBillNo`、`remark` 或 `attachmentFileIds` 之一；当账期规则强制要求到期日（`dueDateRequired: true`）时 `clearDueDate: true` 会被忽略。`supplierBillNo` / `remark` 传 `""` 清空，`attachmentFileIds` 为整组替换（传 `[]` 清空）。
- **附件**（账单、付款单相同）：先 `oms files upload <文件> --yes`（PDF、JPG、PNG、WebP，最大 10 MiB；文件可以是路径、网址或 base64，见 [传文件](file-sources.md)），把返回的 `fileId` 填进 `create` 或 `update` 的 `attachmentFileIds`，最多 20 个。建单失败重试时用同一个 `fileId`，不重新上传。
- **高危二次确认红线**：`bills void`（作废账单并回退采购单开账数量，已付款账单须先撤销付款核销）在 `--preview` 返回 `risk: "high"`；**即使首轮提问带有「直接作废」等措辞，也必须先 `--preview` 展示账单状态与已付金额，等用户新一轮明确确认后再带 `--yes` 提交**。

## 第 3 节 供应商付款单查询、登记、核销与作废

```bash
# 付款单列表、汇总、待核销开放账单查询与详情
oms supplier-payments list --supplier-id 2071234567890123400 --purchase-order-id 2071234567890123456 --currency USD --status UNAPPLIED --status PARTIALLY_APPLIED --date-from 2026-12-01 --date-to 2026-12-31 --size 20
oms supplier-payments summary --supplier-id 2071234567890123400
oms supplier-payments open-bills --supplier-id 2071234567890123400 --currency USD --purchase-order-id 2071234567890123456
oms supplier-payments get 2071234567890123600

# 登记供应商付款单（关联 purchaseOrderId 可记为采购预付款，也可同时传 applications 核销账单）
oms supplier-payments input-schema create
oms supplier-payments create --data @supplier-payment.json --preview
oms supplier-payments create --data @supplier-payment.json --yes

# 将未核销余额核销到一张或多张应付账单
oms supplier-payments input-schema apply
oms supplier-payments apply 2071234567890123600 --data '{"applications":[{"billId":"2071234567890123500","amount":"250.00"}]}' --preview
oms supplier-payments apply 2071234567890123600 --data '{"applications":[{"billId":"2071234567890123500","amount":"250.00"}]}' --yes

# 修改备注或附件（带 --if-version 校验）
oms supplier-payments input-schema update
oms supplier-payments update 2071234567890123600 --if-version 1 --data '{"remark":"已补充银行回单","attachmentFileIds":["2071234567890123499"]}' --preview
oms supplier-payments update 2071234567890123600 --if-version 1 --data '{"remark":"已补充银行回单","attachmentFileIds":["2071234567890123499"]}' --yes

# 撤销单条账单核销或作废未核销付款单（均高危）
oms supplier-payments revoke-application 2071234567890123610 --preview
oms supplier-payments revoke-application 2071234567890123610 --yes

oms supplier-payments input-schema void
oms supplier-payments void 2071234567890123600 --data '{"reason":"银行退汇"}' --preview
oms supplier-payments void 2071234567890123600 --data '{"reason":"银行退汇"}' --yes
```

- 状态枚举：`UNAPPLIED` | `PARTIALLY_APPLIED` | `APPLIED` | `VOIDED`；付款方式 `paymentMethod`：`CASH` | `BANK_TRANSFER` | `CARD` | `CHECK` | `THIRD_PARTY` | `OTHER`。
- `open-bills` 按推荐核销顺序返回同供应商、同币种的未付/部分付款账单（传 `--purchase-order-id` 会优先排列该采购单关联账单）。
- 登记采购预付款时可只传 `purchaseOrderId` 而不传 `applications`，后续建应付账单时通过 `bills create` 的 `applyPrepayments: true` 自动抵扣，或手工调 `supplier-payments apply` 核销。
- **高危二次确认红线**：`supplier-payments revoke-application`（撤销核销并恢复账单应付余额）与 `supplier-payments void`（作废未核销付款单）在 `--preview` 返回 `risk: "high"`，须先 `--preview` 展示对象与影响，等用户新一轮明确确认后再带 `--yes` 执行。
