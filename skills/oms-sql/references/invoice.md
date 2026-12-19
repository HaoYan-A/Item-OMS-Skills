# 销售发票、应付账单与收付款表结构参考

> 由 scripts/gen-ai-sql-skill.sh 从 information_schema 生成，勿手改。

字段说明含枚举取值。租户/商户/审计操作人/乐观锁版本列已隐去（tenant_id、merchant_id 系统自动注入，不要写进 SQL）。

## invoice

销售发票：按销售订单开具，一张订单可开多张；地址、账期、金额开票时冻结成快照

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `invoice_no` | character varying | 发票号，同一商户下唯一：订单的第一张用订单号，之后依次加 -1、-2（作废重开也继续往后编） |
| `sales_order_id` | bigint | 所属销售订单，sales_order 主键 |
| `sales_order_no` | character varying | 所属销售订单号（开票时快照） |
| `sequence_no` | integer | 订单内第几张发票，从 0 起：0 的发票号就是订单号，n 的发票号是「订单号-n」 |
| `status` | character varying | 状态：UNPAID 待收款 / PARTIALLY_PAID 部分收款 / PAID 已收款 / VOIDED 已作废 / CANCELLED 已取消（订单取消联动）；前三种按已收金额自动算，合计为 0 的发票开出即为 PAID |
| `currency` | character varying | 币种，取订单币种 |
| `invoice_date` | date | 开票日期（日历日，不带时区） |
| `due_date` | date | 到期日（日历日）：按账期从开票日期推算，可手改；账期不自动计算时为空 |
| `payment_term_id` | bigint | 账期，payment_term 主键；为空表示没设 |
| `payment_terms_snapshot` | jsonb | 开票时的账期快照：编码、名称、到期规则、天数或几号、预付比例 |
| `customer_id` | bigint | 客户，customer 主键；订单没挂客户时开票须选一个客户，不回写订单 |
| `customer_name` | character varying | 客户名称（开票时快照） |
| `purchase_order_no` | character varying | 客户采购单号（开票时快照） |
| `bill_to_address` | jsonb | 账单地址快照（联系人、公司、电话、邮箱、国家、省州、城市、区县、街道、邮编） |
| `ship_to_address` | jsonb | 收货地址快照，字段同账单地址 |
| `subtotal_amount` | numeric | 商品小计：各行金额之和（行金额 = 数量 × 单价 − 行折扣） |
| `discount_amount` | numeric | 订单级折扣：开票时默认带订单上的值，订单已有有效发票带过（作废、取消的不算）就默认 0；可手改 |
| `shipping_amount` | numeric | 运费（已扣运费折扣）：开票时默认带订单上的值，订单已有有效发票带过（作废、取消的不算）就默认 0；可手改 |
| `tax_amount` | numeric | 税额：各行税额之和，订单行的税按本次开票数量占比带入 |
| `taxes_included` | boolean | 单价是否已含税：是则税额只展示、不计入合计 |
| `total_amount` | numeric | 发票合计 = 小计 − 订单级折扣 + 运费 + 税额（单价含税时不加税额） |
| `voided_at` | timestamp without time zone | 作废时刻（UTC） |
| `void_reason` | character varying | 作废原因 |
| `cancelled_at` | timestamp without time zone | 随订单取消而取消的时刻（UTC） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `template_id` | bigint | 开票时选的发票模板，invoice_template 主键；为空表示开票时商户还没有模板，PDF 按商户当前默认模板出 |
| `sales_rep` | character varying | 销售代表名称（开票时快照，可按票修改，为空表示未填） |
| `remarks` | text | 发票备注，开票时默认带入销售订单备注且可改，印于发票详情与 PDF |
| `paid_amount` | numeric | 已收金额：有效核销（invoice_application.status = ACTIVE）金额之和，不超过合计；未收金额 = 合计 − 已收金额 |

## invoice_line

销售发票行：可关联订单行，也可以是不关联订单行的自由行（如额外费用）

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `invoice_id` | bigint | 所属发票，invoice 主键 |
| `line_no` | integer | 行号，从 1 起 |
| `sales_order_item_id` | bigint | 关联的订单行，sales_order_item 主键；为空表示自由行，不计入订单开票数量 |
| `sku` | character varying | 商品编码（开票时快照，可改） |
| `product_name` | character varying | 商品名称（开票时快照，可改） |
| `variant_name` | character varying | 规格名称（开票时快照） |
| `uom_code` | character varying | 单位编码（取订单行下单单位） |
| `quantity` | integer | 本次开票数量 |
| `unit_price` | numeric | 单价，最多保留 4 位小数（订单单价含税时同样含税，见 invoice.taxes_included） |
| `discount_amount` | numeric | 行折扣，订单行的折扣按本次开票数量占比带入 |
| `tax_amount` | numeric | 行税额，订单行的税按本次开票数量占比带入 |
| `amount` | numeric | 行金额 = 数量 × 单价 − 行折扣（不含行税额） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## invoice_event

销售发票操作记录：开票、核销收款、撤销核销、作废、取消、发邮件，只增不改

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `invoice_id` | bigint | 所属发票，invoice 主键 |
| `event_type` | character varying | 事件：CREATED 开票 / PAYMENT_APPLIED 核销收款 / PAYMENT_UNAPPLIED 撤销核销 / VOIDED 作废 / CANCELLED 随订单取消 / EMAIL_SENT 邮件已发送 / EMAIL_FAILED 邮件发送失败；历史记录里还有已停用的 SETTLED 结算 / SETTLEMENT_REVOKED 撤销结算 |
| `detail` | jsonb | 事件详情：收款单号与核销金额、作废原因、邮件收件人与抄送、失败原因等，按事件不同取不同的键 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## invoice_application

发票核销：把收款单的钱核销到发票上，一行一笔；撤销不删行，改为 REVOKED 留痕；核销人、核销时刻取创建人、创建时间

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `invoice_id` | bigint | 被核销的发票，invoice 主键 |
| `source_type` | character varying | 来源单据类型：CUSTOMER_PAYMENT 收款单 |
| `source_id` | bigint | 来源单据主键：source_type = CUSTOMER_PAYMENT 时为 customer_payment 主键 |
| `amount` | numeric | 核销金额，大于 0 |
| `status` | character varying | 状态：ACTIVE 有效 / REVOKED 已撤销；同一来源对同一发票可以有多行（撤销后再核销） |
| `revoked_at` | timestamp without time zone | 撤销时刻（UTC） |
| `revoked_by` | character varying | 撤销人 |
| `payment_transaction_id` | bigint | 核销时写到订单上的收款流水，sales_order_payment_transaction 主键；渠道订单不写，为空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## bill

应付账单：从采购单生成，记欠供应商多少钱、哪天到期、付了多少；一张采购单可以出多张，付款单核销到账单

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `bill_no` | character varying | 账单号 AP-yyyyMMdd-NNNNN，按商户按日取序，同一商户下唯一，作废的不复用 |
| `supplier_bill_no` | character varying | 供应商账单号（供应商自己的发票号），选填，不校验唯一：一张供应商发票可能拆成多张账单 |
| `purchase_order_id` | bigint | 所属采购单，purchase_order 主键；一张账单只对应一张采购单 |
| `purchase_order_no` | character varying | 采购单号（开账单时快照） |
| `supplier_id` | bigint | 供应商，supplier 主键，取采购单的供应商 |
| `supplier_name` | character varying | 供应商名称（开账单时取供应商档案名称的快照） |
| `currency` | character varying | 币种，取采购单币种；核销的付款单必须同币种 |
| `bill_date` | date | 账单日期（日历日，不带时区），开出后不能改 |
| `due_date` | date | 到期日（日历日，不带时区），按采购单账期快照推算，可以手改，开出后也能改；采购单没有账期时为空 |
| `payment_term_id` | bigint | 账期，payment_term 主键，取采购单的账期 |
| `payment_terms_snapshot` | jsonb | 采购单账期快照（复制）：编码、名称、起算日期 INVOICE / RECEIPT / ORDER、到期规则、天数、每月几号、预付比例 |
| `subtotal_amount` | numeric | 小计：各行净额（不含税）之和 |
| `tax_amount` | numeric | 行税额之和 |
| `extra_tax_amount` | numeric | 附加税：采购单单头税额带到这张账单的部分，默认只带到第一张 |
| `shipping_amount` | numeric | 运费：采购单单头运费加各行分摊运费带到这张账单的部分，默认只带到第一张 |
| `total_amount` | numeric | 合计 = 小计 + 行税额 + 附加税 + 运费，不能为负 |
| `paid_amount` | numeric | 已付金额：有效核销（bill_application.status = ACTIVE）金额之和，不超过合计；未付金额 = 合计 − 已付金额 |
| `status` | character varying | 状态：UNPAID 待付款 / PARTIALLY_PAID 部分付款 / PAID 已付款 / VOIDED 已作废；前三种按已付金额自动算，合计为 0 的开出即已付款 |
| `remark` | character varying | 备注，开出后可改 |
| `attachments` | jsonb | 附件（供应商账单原件）：[{fileId, fileName}]，fileId 为 oms_file 主键，开出后可改 |
| `voided_at` | timestamp without time zone | 作废时刻（UTC） |
| `void_reason` | character varying | 作废原因 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## bill_line

应付账单明细：关联采购行的行计入采购单开票数量，额外行（杂费等）不计入

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `bill_id` | bigint | 所属账单，bill 主键 |
| `line_no` | integer | 行号，从 1 起 |
| `purchase_order_item_id` | bigint | 关联的采购行，purchase_order_item 主键；为空表示额外行，不计入采购单开票数量 |
| `sku` | character varying | SKU（开账单时快照），额外行为空 |
| `product_name` | character varying | 品名（开账单时快照）；额外行是用户填的名称 |
| `variant_name` | character varying | 规格名称（开账单时快照） |
| `uom_code` | character varying | 采购单位编码，额外行为空 |
| `quantity` | numeric | 数量（采购单位），大于 0，精度同采购行 |
| `quantity_in_base` | numeric | 每采购单位折合的 OMS 基准数量（开账单时快照）；额外行为空 |
| `base_quantity` | numeric | 基准数量：回写采购单开票数量用的精确值；开完一行剩余量时直接取剩余基准量，不用乘回去的近似值；额外行为空 |
| `unit_price` | numeric | 单价（采购单位），精度同采购行；含税行为含税价 |
| `tax_included` | boolean | 单价是否含税，沿用采购行 |
| `tax_rate` | numeric | 税率百分比，沿用采购行，例如 10 表示百分之十；为空表示税额手填 |
| `tax_amount` | numeric | 行税额，四舍五入到分 |
| `amount` | numeric | 行净额（不含税）：含税行为数量 × 单价 − 税额，不含税行为数量 × 单价，四舍五入到分 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## bill_event

应付账单操作记录：开出、核销付款、撤销核销、作废、改到期日或备注附件，只增不改；操作人取创建人，时间取创建时间

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `bill_id` | bigint | 所属账单，bill 主键 |
| `event_type` | character varying | 事件：CREATED 开出 / PAYMENT_APPLIED 核销付款 / PAYMENT_UNAPPLIED 撤销核销 / VOIDED 作废 / UPDATED 改到期日、供应商账单号、备注或附件 |
| `detail` | jsonb | 事件详情：付款单号与金额、作废原因、改了哪些字段的旧值和新值等，按事件不同取不同的键 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## bill_application

账单核销：把付款单的钱核销到账单上，一行一笔；撤销不删行，改为 REVOKED 留痕；核销人、核销时刻取创建人、创建时间

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `bill_id` | bigint | 被核销的账单，bill 主键 |
| `source_type` | character varying | 来源单据类型：SUPPLIER_PAYMENT 付款单 |
| `source_id` | bigint | 来源单据主键：source_type = SUPPLIER_PAYMENT 时为 supplier_payment 主键 |
| `amount` | numeric | 核销金额，大于 0 |
| `status` | character varying | 状态：ACTIVE 有效 / REVOKED 已撤销；同一来源对同一账单可以有多行（撤销后再核销） |
| `revoked_at` | timestamp without time zone | 撤销时刻（UTC） |
| `revoked_by` | character varying | 撤销人 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## customer_payment

收款单：客户付来的一笔钱，可以核销到该客户同币种的一张或多张发票；没核销完的就是预收

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `payment_no` | character varying | 收款单号 RCP-yyyyMMdd-NNNNN，按商户按日取序，同一商户下唯一，作废的不复用 |
| `customer_id` | bigint | 客户，customer 主键，必填 |
| `customer_name` | character varying | 客户名称（录入时取客户档案名称的快照） |
| `sales_order_id` | bigint | 关联的销售订单，sales_order 主键；选填，只用于标注这笔钱属于哪张订单，核销时该订单的发票排最前 |
| `sales_order_no` | character varying | 关联的销售订单号（录入时快照） |
| `currency` | character varying | 币种，核销的发票必须同币种 |
| `amount` | numeric | 收款金额，大于 0，录入后不能改 |
| `applied_amount` | numeric | 已核销金额：有效核销（invoice_application.status = ACTIVE）金额之和；未核销金额 = 收款金额 − 已核销金额 |
| `status` | character varying | 状态：UNAPPLIED 未核销 / PARTIALLY_APPLIED 部分核销 / APPLIED 已核销 / VOIDED 已作废；前三种按已核销金额自动算 |
| `payment_date` | date | 收款日期（日历日，不带时区） |
| `payment_method` | character varying | 收款方式：CASH 现金 / BANK_TRANSFER 银行转账 / CARD 刷卡 / CHECK 支票 / THIRD_PARTY 第三方支付 / OTHER 其他；可空 |
| `reference_no` | character varying | 参考号：银行流水号、支票号等，可空 |
| `remark` | character varying | 备注，录入后可改 |
| `attachments` | jsonb | 附件（水单等）：[{fileId, fileName}]，fileId 为 oms_file 主键，录入后可改 |
| `voided_at` | timestamp without time zone | 作废时刻（UTC） |
| `void_reason` | character varying | 作废原因 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## supplier_payment

付款单：付给供应商的一笔钱；还没核销到账单的就是预付，挂在供应商名下

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `payment_no` | character varying | 付款单号 PAY-yyyyMMdd-NNNNN，按商户按日取序，同一商户下唯一，作废的不复用 |
| `supplier_id` | bigint | 供应商，supplier 主键，必填 |
| `supplier_name` | character varying | 供应商名称（录入时取供应商档案名称的快照） |
| `purchase_order_id` | bigint | 关联的采购单，purchase_order 主键；选填，必须是该供应商、同币种、已下达及之后状态的采购单；核销时该采购单的账单排最前，未核销余额计入该采购单的付款进度 |
| `purchase_order_no` | character varying | 关联的采购单号（录入时快照） |
| `currency` | character varying | 币种 |
| `amount` | numeric | 付款金额，大于 0，录入后不能改 |
| `applied_amount` | numeric | 已核销金额：有效核销（bill_application.status = ACTIVE）金额之和；未核销金额 = 付款金额 − 已核销金额 |
| `status` | character varying | 状态：UNAPPLIED 未核销 / PARTIALLY_APPLIED 部分核销 / APPLIED 已核销 / VOIDED 已作废；前三种按已核销金额自动算 |
| `payment_date` | date | 付款日期（日历日，不带时区） |
| `payment_method` | character varying | 付款方式：CASH 现金 / BANK_TRANSFER 银行转账 / CARD 刷卡 / CHECK 支票 / THIRD_PARTY 第三方支付 / OTHER 其他；可空 |
| `reference_no` | character varying | 参考号：银行流水号、支票号等，可空 |
| `remark` | character varying | 备注，录入后可改 |
| `attachments` | jsonb | 附件（水单等）：[{fileId, fileName}]，fileId 为 oms_file 主键，录入后可改 |
| `voided_at` | timestamp without time zone | 作废时刻（UTC） |
| `void_reason` | character varying | 作废原因 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## payment_event

收款单、付款单操作记录：录入、核销、撤销核销、作废、改备注附件，只增不改

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `doc_type` | character varying | 单据类型：CUSTOMER_PAYMENT 收款单 / SUPPLIER_PAYMENT 付款单 |
| `doc_id` | bigint | 单据主键：customer_payment 或 supplier_payment 的主键 |
| `event_type` | character varying | 事件：CREATED 录入 / APPLIED 核销 / UNAPPLIED 撤销核销 / VOIDED 作废 / UPDATED 改备注或附件 |
| `detail` | jsonb | 事件详情：核销到的发票号或账单号与金额、作废原因、改了哪些字段等，按事件不同取不同的键 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
