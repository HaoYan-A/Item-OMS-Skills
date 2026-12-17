# 销售发票表结构参考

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
| `status` | character varying | 状态：PENDING 待结算 / SETTLED 已结算 / VOIDED 已作废 / CANCELLED 已取消（订单取消联动） |
| `currency` | character varying | 币种，取订单币种 |
| `invoice_date` | date | 开票日期（日历日，不带时区） |
| `due_date` | date | 到期日（日历日）：按账期从开票日期推算，可手改；账期不自动计算时为空 |
| `payment_term_id` | bigint | 账期，payment_term 主键；为空表示没设 |
| `payment_terms_snapshot` | jsonb | 开票时的账期快照：编码、名称、到期规则、天数或几号、预付比例 |
| `customer_id` | bigint | 客户，customer 主键；订单没挂客户时为空 |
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
| `settlement_date` | date | 结算日期（日历日），标记结算时填写 |
| `settlement_method` | character varying | 结算收款方式：CASH 现金 / BANK_TRANSFER 银行转账 / CARD 刷卡 / CHECK 支票 / THIRD_PARTY 第三方支付 / OTHER 其他；可空 |
| `settlement_remark` | character varying | 结算备注 |
| `payment_transaction_id` | bigint | 结算时补记的订单收款流水，sales_order_payment_transaction 主键；渠道单不补记，为空 |
| `voided_at` | timestamp without time zone | 作废时刻（UTC） |
| `void_reason` | character varying | 作废原因 |
| `cancelled_at` | timestamp without time zone | 随订单取消而取消的时刻（UTC） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `template_id` | bigint | 开票时选的发票模板，invoice_template 主键；为空表示开票时商户还没有模板，PDF 按商户当前默认模板出 |
| `sales_rep` | character varying | 销售代表名称（开票时快照，可按票修改，为空表示未填） |
| `remarks` | text | 发票备注，开票时默认带入销售订单备注且可改，印于发票详情与 PDF |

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

销售发票操作记录：开票、结算、撤销结算、作废、取消、发邮件，只增不改

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `invoice_id` | bigint | 所属发票，invoice 主键 |
| `event_type` | character varying | 事件：CREATED 开票 / SETTLED 结算 / SETTLEMENT_REVOKED 撤销结算 / VOIDED 作废 / CANCELLED 随订单取消 / EMAIL_SENT 邮件已发送 / EMAIL_FAILED 邮件发送失败 |
| `detail` | jsonb | 事件详情：结算日期与收款方式、作废原因、邮件收件人与抄送、失败原因等，按事件不同取不同的键 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
