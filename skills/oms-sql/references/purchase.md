# 采购表结构参考

> 由 scripts/gen-ai-sql-skill.sh 从 information_schema 生成，勿手改。

字段说明含枚举取值。租户/商户/审计操作人/乐观锁版本列已隐去（tenant_id、merchant_id 系统自动注入，不要写进 SQL）。

## purchase_order

采购单主表，表达向供应商采购商品并送达指定仓库的采购意图

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_no` | character varying | OMS 采购单号，格式 PO-yyyyMMdd-NNNNN，同一商户下唯一 |
| `external_id` | character varying | 外部系统采购单内部主键，用于幂等去重和反查 |
| `external_code` | character varying | 外部系统采购单人读编码或展示编号 |
| `reference_no` | character varying | 外部参考号、供应商参考号或业务沟通使用的人读编号 |
| `source_channel` | character varying | 来源渠道：MANUAL 页面手动创建 / IMPORT 文件导入 / PLUGIN 插件导入 |
| `source_channel_code` | character varying | 来源渠道代码，如店铺、平台账号、供应商系统编码 |
| `external_app_id` | character varying | 来源插件 ID，用于追溯触发采购单创建的插件 |
| `external_app_installation_id` | character varying | 来源插件安装实例 ID，用于区分同一商户下多个插件安装实例 |
| `supplier_id` | bigint | 供应商 ID，软关联 supplier.id |
| `supplier_no` | character varying | 供应商编号快照 |
| `supplier_name` | character varying | 供应商名称快照 |
| `warehouse_id` | bigint | 入库仓库 ID，软关联 location.id |
| `warehouse_no` | character varying | 入库仓库编号快照 |
| `warehouse_name` | character varying | 入库仓库名称快照 |
| `status` | character varying | 采购单状态：DRAFT 草稿 / PENDING_APPROVAL 首次待审批 / ORDERED 已下达 / COMPLETED 收货结束 / CLOSED 财务关闭 / CANCELLED 已取消 |
| `currency` | character varying | 采购币种，如 CNY / USD |
| `subtotal_amount` | numeric | 商品金额小计，按采购明细商品金额汇总 |
| `tax_amount` | numeric | 税额合计 |
| `shipping_amount` | numeric | 采购运费金额 |
| `total_amount` | numeric | 采购总金额，通常为商品小计加税额加运费 |
| `total_quantity` | numeric | 采购总数量，按采购明细采购数量汇总 |
| `received_quantity` | numeric | 已收总数量，收货确认后按收货明细累计更新 |
| `pending_quantity` | numeric | 待收总数量，采购数量扣减已收数量和关闭数量后的剩余数量 |
| `closed_quantity` | numeric | 关闭数量，表示不再等待收货的数量 |
| `ordered_at` | timestamp without time zone | 下单时间，按 UTC 存储 |
| `expected_arrival_at` | timestamp without time zone | 预计到货时间，按 UTC 存储 |
| `closed_at` | timestamp without time zone | 采购单关闭时间，按 UTC 存储 |
| `cancelled_at` | timestamp without time zone | 采购单取消时间，按 UTC 存储 |
| `note` | character varying | 采购单备注 |
| `tags` | character varying | 采购单标签，多个标签用逗号分隔 |
| `extra_attributes` | jsonb | 采购单扩展属性 JSON，用于承接少量未稳定字段 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `receipt_status` | character varying | 收货进度：NOT_RECEIVED / PARTIALLY_RECEIVED / FULLY_RECEIVED |
| `invoice_status` | character varying | 开票进度：NOT_INVOICED / PARTIALLY_INVOICED / FULLY_INVOICED |
| `payment_status` | character varying | 付款进度：UNPAID / PARTIALLY_PAID / PAID |
| `vendor_comm_status` | character varying | 供应商沟通：NOT_SENT 未发送 / SENT 已发送 / CONFIRMED 已确认 / NEEDS_RESEND 修改后待重发 |
| `version_no` | integer | 已生效采购内容的业务版本，首次下达为 1 |
| `amendment_status` | character varying | 修改审批：NONE / PENDING_APPROVAL |
| `pending_amendment` | jsonb | 待审修改快照，不覆盖当前生效的采购内容 |
| `receipt_exception` | boolean | 收货与采购承诺存在需要处理的差异 |
| `base_currency` | character varying | 交易本位币快照，例如 USD |
| `exchange_rate` | numeric | 一单位采购币种折合的本位币金额 |
| `base_subtotal` | numeric | 按交易汇率折算的本位币货值 |
| `base_total_amount` | numeric | 按交易汇率折算的本位币总金额 |
| `tax_included` | boolean | 采购行单价是否含税 |
| `paid_amount` | numeric | 已核销付款金额，币种沿用采购单 |
| `payment_term_id` | bigint | 付款条款主键 |
| `prepay_percent` | numeric | 预付比例，范围 0 到 100 |
| `approval_submitted_at` | timestamp without time zone | 首次提交审批时间，UTC |
| `approved_at` | timestamp without time zone | 批准时间，UTC |
| `approval_submitted_by` | character varying | 提交审批的人，用于识别提交人自审；审批不限制人，只留痕 |
| `approved_by` | character varying | 最后批准人标识 |
| `last_reject_reason` | character varying | 最后驳回原因 |
| `sent_at` | timestamp without time zone | 首次发送供应商时间，UTC |
| `confirmed_at` | timestamp without time zone | 供应商确认时间，UTC |
| `resent_at` | timestamp without time zone | 最后重新发送时间，UTC |
| `completed_at` | timestamp without time zone | 收货业务结束时间，UTC |
| `amended_from_order_id` | bigint | 取消重下的原采购单主键 |
| `payment_terms_snapshot` | jsonb | 采购选择时的付款条款快照，包含起算点、到期规则、天数及预付比例；历史缺失为空 |
| `archived_at` | timestamp without time zone | 从业务页面移除的 UTC 时间，保留收货和财务回查 |

## purchase_order_item

采购单商品明细，记录采购单购买的 SKU、数量、价格和收货进度

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_id` | bigint | 采购单 ID，对应 purchase_order.id |
| `order_no` | character varying | 采购单号，冗余用于查询和排障 |
| `line_no` | integer | 采购单明细行号，同一采购单内从 1 开始 |
| `master_variant_id` | bigint | 主商品规格 ID，软关联 catalog master_variant.id |
| `sku` | character varying | OMS SKU 编码 |
| `original_sku` | character varying | 外部平台或供应商原始 SKU |
| `product_name` | character varying | 商品名称快照 |
| `variant_name` | character varying | 商品规格或变体名称快照 |
| `image_url` | character varying | 商品图片 URL 快照 |
| `external_id` | character varying | 外部系统采购单行内部主键，用于追溯和幂等 |
| `external_code` | character varying | 外部系统采购单行人读编码或行号 |
| `supplier_sku` | character varying | 供应商 SKU 或供应商货号 |
| `ordered_quantity` | numeric | 采购数量，采购单位。买家下单时填的意图，不是派生值：提交采购单时按它乘以当时的换算系数重新冻结基准量 |
| `ordered_uom_code` | character varying | 下单计量单位编码（Code，权威，采购下单单位） |
| `original_uom_code` | character varying | 原始计量单位编码（Code，上游原样快照） |
| `unit_price` | numeric | 采购单价 |
| `unit_price_currency` | character varying | 采购单价币种，未提供时沿用采购单币种 |
| `tax_amount` | numeric | 采购行税额 |
| `shipping_amount` | numeric | 采购行分摊运费金额 |
| `subtotal_amount` | numeric | 采购行商品金额，通常为采购数量乘以采购单价 |
| `total_amount` | numeric | 采购行总金额，通常为商品金额加税额加分摊运费 |
| `extra_attributes` | jsonb | 采购行扩展属性 JSON，用于承接少量未稳定字段 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `accepted_damaged_quantity` | numeric | 已明确接受的破损数量，采购单位 |
| `tax_rate` | numeric | 税率百分比，例如 10 表示百分之十；空值表示按手工税额计税 |
| `tax_included` | boolean | 行单价是否含税 |
| `quantity_in_base` | numeric | 一采购单位对应的 OMS 基准量，交易时冻结 |
| `base_uom_code` | character varying | OMS 基准单位编码，例如 EA |
| `base_unit_price` | numeric | 每采购单位的本位币货值 |
| `base_total_amount` | numeric | 行本位币货值合计 |
| `product_supplier_id` | bigint | 供货关系主键 |
| `price_source` | character varying | 取价来源：RFQ / WAREHOUSE_PRICE / PRICE_LIST / LAST_PRICE / CATALOG / MANUAL |
| `sort_order` | integer | 显示排序，不用于业务行引用 |
| `product_supplier_price_id` | bigint | 本次选用的供货关系报价行主键 |
| `update_price_list` | boolean | 用户明确要求按有效采购价更新所选报价 |
| `base_quantities` | jsonb | 各数量轴的 OMS 基准单位精确值，只存事实：ORDERED 已订 / RECEIVED 已收 / REJECTED 未验收破损 / NOTIFIED 到货批次占用 / CLOSED 已结案 / REPLACEMENT 免费换货恢复 / INVOICED 已开票 / RETURNED 已退回。缺键按 0，ORDERED 缺键时取 ordered_quantity × quantity_in_base（quantity_in_base 为空按 1）。待收、超收与行状态不落库，按公式现算：待收 = max(0, ORDERED + REPLACEMENT - RECEIVED - CLOSED)；超收 = max(0, RECEIVED - ORDERED - REPLACEMENT)；行状态为待收大于 0 时 OPEN 未收完，否则 CLOSED 大于 0 为 SHORT_CLOSED 短收结案，再否则 RECEIVED 已收齐。采购单位的数字由基准值除以 quantity_in_base 现算，不落列 |

## purchase_order_address

采购单地址快照，承接供应商发货地址、仓库收货地址和账单地址

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_id` | bigint | 采购单 ID，对应 purchase_order.id |
| `order_no` | character varying | 采购单号，冗余用于查询和排障 |
| `address_type` | character varying | 地址类型：SHIP_FROM 供应商发货地址 / SHIP_TO 仓库收货地址 / BILL_TO 账单地址 |
| `contact_name` | character varying | 联系人姓名 |
| `phone` | character varying | 联系电话 |
| `email` | character varying | 联系邮箱 |
| `company` | character varying | 公司或组织名称 |
| `country` | character varying | 国家或地区名称 |
| `country_code` | character varying | 国家或地区编码，如 CN / US |
| `province` | character varying | 省份或州名称 |
| `province_code` | character varying | 省份或州编码 |
| `city` | character varying | 城市名称 |
| `district` | character varying | 区县名称 |
| `street1` | character varying | 地址第一行，通常为街道和门牌号 |
| `street2` | character varying | 地址第二行，通常为公寓、楼层或补充地址 |
| `postal_code` | character varying | 邮政编码 |
| `external_id` | character varying | 外部系统地址内部主键，用于追溯平台地址记录 |
| `external_code` | character varying | 外部系统地址人读编码 |
| `raw_payload` | jsonb | 地址原始快照 JSON，用于保存平台地址差异字段 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## purchase_setting

商户采购设置，审批、验收与金额规则

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `approval_enabled` | boolean | 是否启用采购审批 |
| `approval_amount_threshold` | numeric | 审批本位币金额阈值，0 表示全部审核 |
| `over_receipt_tolerance_pct` | numeric | 超收容差百分比 |
| `tax_included_costing` | boolean | 是否将采购税计入库存成本 |
| `auto_complete_on_received` | boolean | 收齐或结束到货后是否自动完成；默认关闭，因为进入已完成后不能再建到货批次，供应商补发需要先重新打开 |
| `auto_close_on_fully_invoiced` | boolean | 完成且票齐后是否自动财务关闭 |
| `cost_price_writeback_enabled` | boolean | 下达后是否更新商品参考采购价 |
| `invoice_price_tolerance_pct` | numeric | 开票单价容差百分比 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## purchase_fee_type

商户自定义采购费用类型及预置类型的覆盖设置

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键，雪花 ID |
| `code` | character varying | 商户内费用类型编码，创建后不变 |
| `name` | character varying | 费用类型名称 |
| `payee_type` | character varying | 默认收款方类型：SUPPLIER 供应商 / THIRD_PARTY 第三方 / BANK 银行 |
| `allocation_method` | character varying | 默认分摊方法：QUANTITY 数量 / VALUE 货值 / WEIGHT 重量 / VOLUME 体积 / BILLABLE_WEIGHT 计费重 / MANUAL 手工 |
| `capitalize` | boolean | 默认是否计入库存成本 |
| `active` | boolean | 是否允许新费用选用；停用不改变已有费用快照 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## purchase_arrival_batch

采购到货批次，一批可关联同供应商同仓库的多张采购单

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `batch_no` | character varying | 到货批次号 |
| `external_code` | character varying | 供应商到货通知号 |
| `supplier_id` | bigint | 供应商主键 |
| `supplier_name` | character varying | 供应商名称快照 |
| `warehouse_id` | bigint | 收货仓库主键 |
| `warehouse_name` | character varying | 收货仓库名称快照 |
| `status` | character varying | 状态：PENDING 待确认 / IN_TRANSIT 在途 / PARTIALLY_RECEIVED 部分到货 / RECEIVED 已到齐 / CLOSED 已结束 / CANCELLED 已取消 |
| `inbound_order_id` | bigint | 执行入库单主键 |
| `inbound_order_no` | character varying | 执行入库单号 |
| `confirmation_attempt` | integer | 入库建单尝试号，取消后新尝试使用新的幂等参考号 |
| `confirmed_at` | timestamp without time zone | 批次确认并预留待收量的时刻，UTC |
| `sync_error` | text | 入库下发或修改失败原因 |
| `carrier_id` | bigint | 承运商主键 |
| `shipping_method` | character varying | 运输方式：TL 整车 / LTL 零担 / WILL_CALL 自提 / SP 包裹 |
| `tracking_no` | character varying | 物流运单号 |
| `bol_no` | character varying | 提单号 |
| `container_no` | character varying | 集装箱号 |
| `expected_ship_at` | timestamp without time zone | 预计发运时刻，UTC |
| `expected_arrival_at` | timestamp without time zone | 预计到仓时刻，UTC |
| `carton_count` | integer | 箱数 |
| `pallet_count` | integer | 托盘数 |
| `note` | text | 批次备注 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `pending_revision` | jsonb | 等待仓库受理的到货修改；包含目标资料和行快照，当前批次保持原计划，数量占用取两者较大值 |

## purchase_arrival_batch_line

到货批次行，保存采购行引用和交易单位快照

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `batch_id` | bigint | 所属到货批次主键 |
| `purchase_order_id` | bigint | 采购单主键 |
| `purchase_order_no` | character varying | 采购单号快照 |
| `purchase_order_item_id` | bigint | 稳定采购行主键 |
| `master_variant_id` | bigint | 主商品规格标识 |
| `sku` | character varying | 商品 SKU 快照 |
| `expected_quantity` | numeric | 本批预计数量，采购单位 |
| `received_quantity` | numeric | 本批物理实收量，含未验收破损，采购单位 |
| `purchase_uom_code` | character varying | 采购单位编码快照 |
| `quantity_in_base` | numeric | 一采购单位折合 OMS 基准量，批准采购内容的快照 |
| `external_item_id` | character varying | 收货仓商品档案主键 |
| `warehouse_sku` | character varying | 收货仓商品识别号 |
| `warehouse_uom_code` | character varying | 下发仓库的计量单位编码 |
| `warehouse_quantity_in_base` | numeric | 一仓库申报单位折合 OMS 基准量 |
| `lot_no` | character varying | 供应商生产批次号 |
| `expiration_date` | date | 失效日期 |
| `note` | text | 行备注 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `warehouse_uom_conversions` | jsonb | 确认发运时的完整仓库单位换算快照，单位编码到 OMS 基准量 |
| `expected_base_quantity` | numeric | 预告的OMS基准单位精确数量，与采购单位展示值一同冻结 |

## purchase_receipt_acceptance

采购对入库事实的验收决定和首次换算快照，不改变仓库品质事实

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `purchase_order_id` | bigint | 所属采购单主键 |
| `purchase_order_item_id` | bigint | 所属采购行主键 |
| `inbound_order_line_id` | bigint | 稳定 OMS 入库行主键 |
| `accepted_damaged_quantity` | numeric | 明确接受的破损量，采购单位 |
| `reason` | text | 明确接受或撤销接受的原因 |
| `decision_revision` | bigint | 作出验收决定时的仓库事实版本 |
| `purchase_uom_code` | character varying | 采购单位快照 |
| `purchase_quantity_in_base` | numeric | 一采购单位的 OMS 基准量快照 |
| `warehouse_uom_conversions` | jsonb | 首次认领时的仓库单位编码到 OMS 基准量映射，后续主数据变更不改旧交易 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `accepted_sources` | jsonb | 明确验收所对应的原收货明细、品质和OMS基准数量；后到的另一批非正品不自动继承验收 |

## purchase_receipt_allocation

原始收货明细到采购价格行的当前验收分配，作废后保留零量行供金额记录追溯

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `purchase_order_id` | bigint | 采购单主键 |
| `purchase_order_item_id` | bigint | 本份验收数量归属的采购行 |
| `inbound_order_id` | bigint | OMS入库单主键 |
| `inbound_order_line_id` | bigint | 稳定OMS入库行主键 |
| `batch_id` | bigint | 采购到货批次主键，盲收认领可为空 |
| `receipt_key` | character varying | 仓库收货明细的稳定来源键，不依赖当前库存余额 |
| `disposition` | character varying | 仓库品质原文的标准编码：GOOD 正品 / DAMAGE 破损 / ON_HOLD 待检，其他原文保留 |
| `received_at` | timestamp without time zone | 原收货发生时点，UTC；无法确定时为空并保留计价待确认 |
| `physical_base_quantity` | numeric | 本份物理实收的OMS基准数量 |
| `accepted_base_quantity` | numeric | 本份采购验收的OMS基准数量 |
| `rejected_base_quantity` | numeric | 本份未验收的OMS基准数量 |
| `price_status` | character varying | 计价依据：CONFIRMED 已确定 / PROVISIONAL 收货时点缺失，按审批时已知数量暂分 |
| `source_revision` | bigint | 本次使用的入库事实版本，金额匹配并发另用本行version |
| `purchase_uom_code` | character varying | 对应采购价格行的单位快照 |
| `quantity_in_base` | numeric | 每采购单位对应的OMS基准数量快照 |
| `unit_price` | numeric | 采购单位单价快照 |
| `currency` | character varying | 采购币种快照 |
| `tax_rate` | numeric | 税率百分比快照 |
| `tax_included` | boolean | 采购单位单价是否含税 |
| `create_time` | timestamp without time zone | 创建时间，UTC |
| `update_time` | timestamp without time zone | 更新时间，UTC |
| `deleted` | smallint | 逻辑删除：0 未删除 / 1 已删除 |
| `net_base_unit_price` | numeric | 首次计价时每基准单位不含税采购价，原采购币种 |
| `tax_base_unit_price` | numeric | 首次计价时每基准单位采购税额，原采购币种 |
| `cost_tax_included` | boolean | 本份收货采用的采购税资本化政策，后续设置修改不回改 |

## product_supplier

商品供货关系，按商户、商品规格与供应商唯一

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `master_variant_id` | bigint | 主商品规格标识，跨上下文软引用 |
| `supplier_id` | bigint | 供应商主键 |
| `supplier_sku` | character varying | 供应商商品编码 |
| `supplier_product_name` | character varying | 供应商商品名称 |
| `barcode` | character varying | 供应商条码 |
| `purchase_uom_code` | character varying | 采购单位编码，由商品单位字典解释 |
| `moq` | numeric | 最小起订量，采购单位 |
| `order_multiple` | numeric | 订购数量倍数，采购单位 |
| `pack_quantity` | numeric | 整箱数量，采购单位 |
| `lead_time_days` | integer | 约定提前期天数 |
| `lead_time_actual_days` | numeric | 实际提前期中位数，天 |
| `is_default` | boolean | 该规格的默认供应商 |
| `priority` | integer | 优先级，数值越小越优先 |
| `status` | character varying | 状态：ACTIVE 可用 / INACTIVE 停用 |
| `source` | character varying | 建档来源：MANUAL 人工维护 / AUTO 采购下单时自动补建，采购单位以外的约束都是缺省值 |
| `last_price` | numeric | 最近成交单价，采购单位 |
| `last_currency` | character varying | 最近成交币种 |
| `last_purchased_at` | timestamp without time zone | 最近下达时间，UTC |
| `last_order_no` | character varying | 最近成交采购单号 |
| `last_order_version` | integer | 最近成交采购单内容版本 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `last_uom_code` | character varying | 最近成交的报价单位快照 |
| `last_tax_rate` | numeric | 最近成交税率百分比 |
| `last_tax_included` | boolean | 最近成交价是否含税 |

## product_supplier_price

供货关系价格，按币种、单位、数量阶梯、日期及仓库选择

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `product_supplier_id` | bigint | 所属供货关系主键 |
| `currency` | character varying | 价格币种 |
| `uom_code` | character varying | 报价单位编码 |
| `unit_price` | numeric | 每报价单位的价格 |
| `tax_included` | boolean | 报价单价是否含税 |
| `tax_rate` | numeric | 税率百分比 |
| `min_quantity` | numeric | 阶梯下限，含边界 |
| `max_quantity` | numeric | 阶梯上限，含边界；空为无限 |
| `valid_from` | date | 生效日期，含边界 |
| `valid_to` | date | 失效日期，含边界；空为无限 |
| `location_id` | bigint | 适用仓库；空为商户通用报价 |
| `price_type` | character varying | 价格类型：REGULAR 常规 / PROMO 促销 / QUOTE 询价 |
| `source` | character varying | 来源：MANUAL 手工 / RFQ 询价 / PURCHASE_WRITEBACK 采购回写 / IMPORT 导入 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## supplier_payment_term

结构化采购付款条款

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `code` | character varying | 条款编码 |
| `name` | character varying | 条款名称 |
| `base_date` | character varying | 起算日期：INVOICE 发票 / RECEIPT 收货 / ORDER 下达 |
| `due_rule` | character varying | 到期规则：DAYS 加天数 / MONTH_END 月末加天数 / NEXT_MONTH_DAY 次月指定日 |
| `due_days` | integer | 到期增加天数 |
| `due_day_of_month` | integer | 次月到期日，超过该月天数取月末 |
| `prepay_percent` | numeric | 预付比例百分比 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## supplier_contact

供应商多联系人

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `supplier_id` | bigint | 所属供应商主键 |
| `role` | character varying | 角色：PURCHASE 采购 / RECONCILE 对账 / QUALITY 质量 |
| `name` | character varying | 联系人姓名 |
| `phone` | character varying | 联系电话 |
| `email` | character varying | 联系邮箱 |
| `is_primary` | boolean | 是否该角色的主联系人 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## supplier_address

供应商注册地址、账单地址及发货地址

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `supplier_id` | bigint | 所属供应商主键 |
| `address_type` | character varying | 地址类型：REGISTERED 注册 / BILLING 账单 / SHIPPING 发货 |
| `country` | character varying | 国家代码 |
| `province` | character varying | 省州 |
| `city` | character varying | 城市 |
| `street` | character varying | 街道地址 |
| `postal_code` | character varying | 邮政编码 |
| `contact_name` | character varying | 联系人姓名 |
| `phone` | character varying | 联系电话 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
