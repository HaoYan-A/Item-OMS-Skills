# 客户 / 仓库 / 供应商 / 零售商 / 货主表结构参考

> 由 scripts/gen-ai-sql-skill.sh 从 information_schema 生成，勿手改。

字段说明含枚举取值。租户/商户/审计操作人/乐观锁版本列已隐去（tenant_id、merchant_id 系统自动注入，不要写进 SQL）。

## customer

客户主档

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `code` | character varying | 客户编码，系统生成，同一 Merchant 下唯一 |
| `name` | character varying | 客户名称 |
| `type` | character varying | 客户类型：individual 个人，company 企业 |
| `status` | character varying | 客户状态：active 启用，inactive 停用 |
| `email` | character varying | 主邮箱 |
| `phone` | character varying | 主电话 |
| `company_name` | character varying | 公司名称 |
| `tax_id` | character varying | 税号 |
| `country` | character varying | 主地址摘要：国家码，取自地址簿 customer_address 的主地址（默认收货地址，没有就取最早建的一条），地址簿变化后由系统回写，没有地址时为空 |
| `province` | character varying | 主地址摘要：省/州，取自主地址，回写规则同 country |
| `city` | character varying | 主地址摘要：城市，取自主地址，回写规则同 country |
| `street` | character varying | 主地址摘要：街道，取自主地址的地址行 1，回写规则同 country |
| `postal_code` | character varying | 主地址摘要：邮编，取自主地址，回写规则同 country |
| `note` | text | 备注 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `display_name` | character varying | 客户展示名称，例：Alice Chen / ACME Trading |
| `legal_name` | character varying | 法定名称，例：ACME Trading Co., Ltd. |
| `website` | character varying | 官网完整 URL，例：https://example.com |
| `source` | character varying | 客户业务来源 manual 手工录入 / excel Excel 导入 / shopify Shopify 同步 / netsuite NetSuite 同步 |
| `lifecycle_stage` | character varying | 生命周期阶段 lead 线索 / prospect 潜在 / customer 正式 / inactive 已停 |
| `default_currency` | character varying | 默认币种 ISO 4217 三位代码，例：USD / CNY |
| `language` | character varying | 首选语言 BCP 47 标签，例：en / zh-CN |
| `timezone` | character varying | IANA 时区标识，例：America/Los_Angeles |
| `parent_customer_id` | bigint | 上级客户 ID，企业集团 / 门店层级使用 |
| `external_source` | character varying | 首次来源系统标识，例：shopify / netsuite |
| `external_account_id` | character varying | 首次来源账号或店铺，例：demo.myshopify.com |
| `external_id` | character varying | 首次来源系统中的客户 ID，例：Shopify 客户 ID 纯数字 8454916931627 |
| `payment_term_id` | bigint | 默认账期，payment_term 主键；为空表示没设 |
| `sales_rep` | character varying | 默认销售代表名称，手动建销售订单时自动带出；为空表示未指定 |

## customer_address

客户地址簿，单客户可挂多张地址

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `customer_id` | bigint | 所属客户 ID（customer.id） |
| `type` | character varying | 地址类型 SHIPPING 收货 / BILLING 账单 / WAREHOUSE 仓库 / OTHER 其他 |
| `label` | character varying | 用户起的别名，例：上海办公室、家、公司 |
| `recipient_name` | character varying | 收件人姓名 |
| `phone` | character varying | 收件电话 |
| `country_code` | character varying | 国家 ISO 3166-1 alpha-2，例：US / CN |
| `province` | character varying | 省 / 州 |
| `city` | character varying | 市 |
| `district` | character varying | 区 / 县 |
| `street1` | character varying | 街道地址第一行 |
| `street2` | character varying | 街道地址第二行 |
| `postal_code` | character varying | 邮政编码 |
| `is_default_shipping` | boolean | 是否默认收货地址，单客户最多一条 TRUE |
| `is_default_billing` | boolean | 是否默认账单地址，单客户最多一条 TRUE |
| `status` | character varying | 地址状态 ACTIVE 启用 / INACTIVE 停用 |
| `note` | text | 备注 |
| `external_source` | character varying | 来源系统标识，例：shopify |
| `external_account_id` | character varying | 来源账号或店铺，例：demo.myshopify.com |
| `external_id` | character varying | 来源系统中的地址 ID |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## customer_contact

客户联系人，单客户可挂多人

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `customer_id` | bigint | 所属客户 ID（customer.id） |
| `name` | character varying | 联系人姓名 |
| `title` | character varying | 职位 / 头衔，例：Purchasing Manager |
| `department` | character varying | 所属部门，例：Procurement |
| `email` | character varying | 邮箱 |
| `phone` | character varying | 座机或固定电话 |
| `mobile` | character varying | 手机 |
| `role` | character varying | 联系人角色 PRIMARY 主联系 / BILLING 财务联系 / SHIPPING 物流联系 / TECH 技术联系 / OTHER 其他 |
| `is_primary` | boolean | 是否主联系人，单客户最多一条 TRUE |
| `status` | character varying | 联系人状态 ACTIVE 启用 / INACTIVE 停用 |
| `note` | text | 备注 |
| `external_source` | character varying | 来源系统标识，例：shopify |
| `external_account_id` | character varying | 来源账号或店铺，例：demo.myshopify.com |
| `external_id` | character varying | 来源系统中的联系人 ID |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## customer_external_mapping

客户域第三方对象 ↔ OMS 本地对象映射，支撑导入幂等、反查与同步状态追踪

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `external_source` | character varying | 来源系统标识，例：shopify / netsuite |
| `external_account_id` | character varying | 来源账号或店铺，例：demo.myshopify.com |
| `external_object_type` | character varying | 外部对象类型 CUSTOMER 客户 / CONTACT 联系人 / ADDRESS 地址 |
| `external_object_id` | character varying | 第三方系统中的对象 ID |
| `local_object_type` | character varying | 本地对象类型 CUSTOMER 客户 / CUSTOMER_CONTACT 联系人 / CUSTOMER_ADDRESS 地址 |
| `local_object_id` | bigint | OMS 本地对象主键 |
| `payload_digest` | character varying | 入参规范化摘要 SHA-256，用于检测增量变化避免重复写库 |
| `external_updated_at` | timestamp without time zone | 第三方系统中该对象的最后更新时间（UTC） |
| `last_synced_at` | timestamp without time zone | 本地最后一次同步成功时间（UTC） |
| `raw_payload` | jsonb | 本次同步保留的入参原始 payload 快照 |
| `sync_status` | character varying | 同步状态 SYNCED 已同步 / DUPLICATE 重复跳过 / CONFLICT 冲突 / FAILED 失败 |
| `error_code` | character varying | 失败时的应用层错误码，成功时为空 |
| `error_message` | character varying | 失败时的简要原因，成功时为空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## location

仓库/门店/虚拟仓 —— 履约基础单元，承载库存、发货来源和渠道映射

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键，雪花算法生成的 BIGINT ID |
| `name` | character varying | 仓库/门店名称，例如 "北京亦庄仓" |
| `code` | character varying | 仓库编码，同一商户下唯一 |
| `type` | character varying | 类型：WAREHOUSE 仓库 / STORE 门店 / VIRTUAL 虚拟仓 / DROPSHIP 直发，默认 WAREHOUSE |
| `status` | character varying | 状态：active 活跃 / inactive 停用 / maintenance 维护中 |
| `provider_app_id` | character varying | 承接插件 ID，如 Unis WMS 的 app id |
| `provider_app_installation_id` | character varying | 承接插件的安装实例 ID |
| `address_country` | character varying | 收货地址：国家 |
| `address_province` | character varying | 收货地址：省/州 |
| `address_city` | character varying | 收货地址：城市 |
| `address_street` | character varying | 收货地址：详细街道地址 |
| `address_postal_code` | character varying | 收货地址：邮政编码 |
| `contact_name` | character varying | 仓库联系人姓名 |
| `contact_phone` | character varying | 仓库联系人电话 |
| `is_default` | boolean | 是否默认仓库，每个商户应至少有一个默认仓 |
| `total_stock` | integer | 当前总库存快照，由 WMS 插件同步回写，非权威 |
| `capacity` | integer | 最大容量上限（可选） |
| `create_time` | timestamp without time zone | 记录创建时间 |
| `update_time` | timestamp without time zone | 记录最后更新时间 |
| `deleted` | smallint | 软删除标记：0 未删除 / 1 已删除 |
| `external_code` | character varying | 外部系统中的仓库编码（例 Item WMS facility_code=FAC68），手动建单为 NULL，插件同步时必填 |
| `external_id` | character varying | 外部系统中的仓库主键 ID（字符串形式，例 Item WMS facility.id=1234），手动建单为 NULL |
| `supported_capabilities` | jsonb | 该 location 支持的插件 capability 数组 每个元素强制 .v1 后缀 由插件 sync 时上报 没绑插件的自建仓为空数组 |
| `source_status` | character varying | 插件来源状态 由系统自动控制 ACTIVE 关联插件健在 / DETACHED 关联插件已卸载数据保留但不参与业务 |
| `fulfillable_enabled` | boolean | 可履约开关：true 参与寻仓候选、允许创建出库单 / false 移出履约候选；纯 OMS 本地配置，不代表插件侧仓库状态 |
| `sellable_enabled` | boolean | 可售开关：true 该仓库存计入对外渠道净可售汇总 / false 从汇总排除；纯 OMS 本地配置 |
| `receivable_enabled` | boolean | 可收货开关：true 可作为采购单/收货单目的仓 / false 不可选为收货目的仓；纯 OMS 本地配置 |
| `returnable_enabled` | boolean | 可收退货开关：true 可作为退货收货仓，售后单的退货仓库只能选开着的 / false 不可；纯 OMS 本地配置 |
| `priority` | integer | 寻仓优先级：数值越小越优先，默认 100；候选透出按此升序，排序算法在插件侧；纯 OMS 本地配置 |
| `shipping_zones` | jsonb | 服务范围（JSONB 数组）：元素 {"country":"US","provinces":["US-CA","US-NV"]}，country 为 ISO alpha-2 大写、provinces 为 ISO 3166-2 code（空数组=整国）；整体空数组=不限；纯 OMS 本地配置 |
| `time_zone` | character varying | 仓库时区（IANA 名，例 Asia/Shanghai），解释 cutoff_time 的墙钟基准；可在 OMS 手配，插件同步上报合法时区时覆盖，未上报或上报非法值时保留原值；NULL 表示未配置，按 UTC 解释 |
| `cutoff_time` | character varying | 当日截单时间（"HH:mm" 墙钟，按 time_zone 解释；非 UTC 时刻故不用 TIMESTAMP）；纯 OMS 本地配置 |
| `handling_days` | integer | 处理时效：接单到发出的处理工作日数，NULL=未配置；纯 OMS 本地配置 |
| `latitude` | numeric | 仓库纬度（-90~90，手动填写）；纯 OMS 本地配置 |
| `longitude` | numeric | 仓库经度（-180~180，手动填写）；纯 OMS 本地配置 |
| `daily_outbound_limit` | integer | 单日新建出库单数上限：NULL=不限；当日按 time_zone 界定。仅作提示与候选透出（todayOutboundCount），不做创建硬门禁；纯 OMS 本地配置 |
| `inventory_tracked` | smallint | 是否上报库存：1 是（默认，参与分仓库存校验）/ 0 否（不上报，分仓对该仓库存校验自动跳过、按未知处理） |
| `hazmat_certified_classes` | jsonb | 仓库持有经营资质的危险品分类集合(jsonb 字符串数组);空 = 无危险品资质 |
| `geocode_failed_at` | timestamp without time zone | 距离服务最近一次对该仓地址 geocode 失败（返回直线兜底距离）的观测时间，UTC；NULL 表示无失败观测。地址变更（手工编辑或插件同步）后清空重新观察 |
| `address_country_code` | character varying | 收货地址：国家 ISO 3166-1 alpha-2 编码（例 US / CN），由 address_country 归一而来；空 = 归一不上，无可信编码 |
| `address_province_code` | character varying | 收货地址：省/州 ISO 3166-2 编码（例 US-CA），由 address_province 配合国家编码拼接而来；空 = 归一不上，无可信编码 |
| `enabled` | boolean | 启用总闸（商户本地开关）：true 启用 / false 停用。停用的仓不进任何业务选仓、规则与分仓候选，已建单据不受影响；四个能力开关与库存追踪开关的值原样保留，只是整体不生效。与 status 各管各的——status 是来源系统推来的可用状态镜像，本列是商户自己的意愿，两者都通过才算这个仓可用 |
| `contact_email` | character varying | 发货联系邮箱：经 OMS 物流连接询价、买面单时用作发货地址的邮箱，例 warehouse@example.com；商户在 OMS 维护，仓库插件同步不覆盖；为空时从出库单建出的运单发货地址没有邮箱，询价会被拦下 |
| `accounting_code` | character varying | 仓库在来源系统里的会计编码，例 889；由仓库插件同步，插件没给时保留原值；不保证唯一，为空表示来源系统没有（例如自营仓） |
| `tags` | jsonb | 仓库标签，JSON 字符串数组，例 ["Factory","West"]；商户在 OMS 里维护，仓库插件同步不改它；空数组表示没有标签 |

## supplier

供应商主档：按 Merchant 隔离的可复用采购方资料

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `code` | character varying | 供应商编码，同一 Merchant 下唯一 |
| `name` | character varying | 供应商名称 |
| `type` | character varying | 供应商类型：MANUFACTURER 工厂，DISTRIBUTOR 分销商，WHOLESALER 批发商，SERVICE_PROVIDER 服务商 |
| `status` | character varying | 供应商状态：ACTIVE 启用，INACTIVE 停用 |
| `contact_name` | character varying | 主联系人姓名 |
| `contact_phone` | character varying | 主联系人电话 |
| `contact_email` | character varying | 主联系人邮箱 |
| `country` | character varying | 国家 |
| `province` | character varying | 省份 |
| `city` | character varying | 城市 |
| `street` | character varying | 街道/详细地址 |
| `postal_code` | character varying | 邮编 |
| `tax_no` | character varying | 税号 |
| `settlement_currency` | character varying | 结算币种 |
| `payment_term` | character varying | 付款条件 |
| `lead_time_days` | integer | 标准交期（天） |
| `remark` | character varying | 备注 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `payment_term_id` | bigint | 默认账期，payment_term 主键；为空时保留原付款条件文本 |
| `print_template_code` | character varying | 默认采购打印模板编码 |
| `procurement_version` | integer | 结构化采购资料的并发版本 |

## payment_term

账期字典，商户内客户与供应商共用；采购单下达时快照进单据

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `code` | character varying | 账期编码，商户内唯一，例：NET30 |
| `name` | character varying | 账期名称，例：Net 30 |
| `base_date` | character varying | 起算日期：INVOICE 开票 / RECEIPT 收货 / ORDER 下达；只对采购生效，销售一律从开票日期起算 |
| `due_rule` | character varying | 到期规则：DAYS 加天数 / MONTH_END 月末加天数 / NEXT_MONTH_DAY 次月指定日 / NONE 不自动计算（如分期付款） |
| `due_days` | integer | 到期增加天数 |
| `due_day_of_month` | integer | 次月到期日，超过该月天数取月末 |
| `prepay_percent` | numeric | 预付比例百分比 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## retailer

零售商主数据：商户自维护的下游贸易伙伴（B2B 代发的零售商），渠道默认绑定与出库映射矩阵的行主体

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `code` | character varying | 零售商编码，商户内唯一，如 WAYFAIR；销售订单扩展 retailer 与出库单 retailer_code 存的就是本编码 |
| `name` | character varying | 零售商名称，如 Wayfair |
| `status` | character varying | 状态：ACTIVE 启用 / INACTIVE 停用。停用后不可被新的渠道绑定选中，已有绑定与映射继续生效 |
| `remark` | character varying | 备注 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `commitment_sla_hours` | integer | 履约确认时限（小时），可空表示不限时 |
| `allow_partial_shipment` | boolean | 是否允许分批发货：TRUE 允许 / FALSE 一张采购单必须一次发齐 |
| `time_zone` | character varying | 零售商所在时区（IANA 名，如 America/Los_Angeles）；采购单的发货窗与取消截止只传日期时按它取当地日界换算，为空按 UTC |
| `commitment_remind_before_hours` | integer | 履约确认截止前的提醒提前量（小时），可空按默认值 |
| `batch_release_lead_days` | integer | 允许派发出库时间相对承诺发货时间的提前天数，0表示承诺当天派发 |
| `backorder_date_required` | boolean | 确认缺货待交数量时是否必须填写承诺发货日期：TRUE 必填 / FALSE 允许交期待定（默认） |
| `fulfillment_commitment_mode` | character varying | 履约确认模式：INHERIT 沿用渠道 / AUTOMATIC 自动确认未覆盖需求 / MANUAL 由操作者选择行、数量和批次确认 |
| `builtin_retailer_id` | bigint | 关联的内置零售商 builtin_retailer.id（逻辑外键），可空；同一商户多条记录可引用同一品牌的不同业务账户 |
| `ship_no_later_check_enabled` | boolean | 是否启用超过最晚发货时间检查：TRUE 超过 Ship No Later 的相关履约操作暂停并提示 / FALSE 不检查（默认） |
| `cancel_after_check_enabled` | boolean | 是否启用超过取消截止时间检查：TRUE 超过 Cancel After 的相关履约操作暂停并提示，不等于自动取消 / FALSE 不检查（默认） |
| `raw_sku_fallback_enabled` | boolean | 是否允许原始 SKU 兜底匹配：TRUE 渠道商品映射与零售商 SKU 映射都没命中时按订单行 SKU 直配 OMS 商品 / FALSE 不允许（默认），订单没有零售商时同不允许 |
| `allow_merge_shipment` | boolean | 是否允许合并发货：TRUE 允许（默认）/ FALSE 该零售商订单不参与出库合并，即使通用合并规则匹配 |
| `default_freight_term` | character varying | 零售商默认运费条款：PPD 预付 / COL 到付 / THREE_RD 第三方付；订单原文识别不出时用它，空表示用系统默认 PPD |
| `default_require_packing_list` | boolean | 零售商默认是否要求装箱单：TRUE 要求 / FALSE 不要求；订单未声明时用它，空表示用系统默认（不要求） |
| `default_ship_method` | character varying | 零售商默认运输方式：SP 快递小包 / LTL 零担 / TL 整车 / WILL_CALL 自提；订单原文识别不出时用它，空表示用系统默认 SP |
| `shipment_confirmation_timing` | character varying | 发货确认的发送时机，回给下发出库单的外部系统：EACH_SHIPMENT 每次发货 / ORDER_COMPLETE 整单发完 / NONE 不发；为空表示跟随商户默认（notice_setting 里发货确认那一行）。配了的整段按零售商：发送时机、订单来源、更正后重发都不看商户默认 |
| `advance_ship_notice_timing` | character varying | 预先发货通知（ASN）的汇总方式，发给零售商供其预约收货：BY_LOAD 每车一张，车上该零售商的出库单合在一起 / BY_PO 每车每个采购单一张；为空表示不发 |
| `advance_ship_notice_wait_hours` | integer | 预先发货通知的等待超时（小时，1-72）：车已发运但单据迟迟不齐，等到这么久仍不齐就列入需处理；为空按 2 小时。例 4 |
| `shipment_confirmation_resend_on_revision` | boolean | 发货确认内容更正后是否重发：TRUE 重发（默认）/ FALSE 不重发，只出新版本留存，需要时人工重发 |
| `auto_created` | boolean | 是否导入单据时自动创建：TRUE 导入时认不出零售商、按报文原文自动建 / FALSE 商户建或从内置清单启用 |
| `shipment_confirmation_enabled_at` | timestamp without time zone | 发货确认设置最近一次改动的时刻（UTC）：发送时机或订单来源有变化时记为当时（含改成跟随商户默认、改成不发），其余保存不变。自动出新的发货确认只认这之后才发货的批次；跟随商户默认时与商户设置的生效起点取晚的；为空表示没有记录、不限 |
| `advance_ship_notice_enabled_at` | timestamp without time zone | 预先发货通知开关最近一次打开的时刻（UTC）：汇总方式从不发改成发、或换成另一种时记为当时，改回不发时清空，其余保存不变。自动出新的预先发货通知只认所含批次最晚在这之后才发货的；空值且配了汇总方式表示没有记录，不限 |
| `shipment_confirmation_order_sources` | jsonb | 发货确认允许新建通知的出库来源白名单（JSON 字符串数组）：MANUAL 手工创建 / API 接口创建 / EDI 电子数据交换 / SALES 销售履约 / WAREHOUSE 仓库直建 / TRANSFER 调拨 / PURCHASE_RETURN 采购退货；NULL 或空数组表示不限制 |
| `advance_ship_notice_order_sources` | jsonb | 预先发货通知允许新建通知的出库来源白名单（JSON 字符串数组）：MANUAL 手工创建 / API 接口创建 / EDI 电子数据交换 / SALES 销售履约 / WAREHOUSE 仓库直建 / TRANSFER 调拨 / PURCHASE_RETURN 采购退货；NULL 或空数组表示不限制 |
| `advance_ship_notice_resend_on_revision` | boolean | 预先发货通知内容更正后是否重发：TRUE 重发（默认）/ FALSE 不重发，只出新版本留存，需要时人工重发 |

## retailer_auto_create_setting

零售商自动建设置（商户级单行），保存订单导入自动建零售商开关和新零售商的通知初始值。无有效记录时，自动建开关关闭，发货确认内容更正后重发默认开启，其余通知配置未设置

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键（雪花 ID） |
| `order_import_enabled` | boolean | 订单导入自动建零售商：TRUE 销售订单、出库单接口导入时认不出的零售商按报文原文自动建 / FALSE 不建（默认）。请求里的 options.autoCreateRetailer 非空时以请求为准；Excel 导入与仓库回报的单据不看本开关 |
| `shipment_confirmation_timing` | character varying | 自动建出的零售商的发货确认发送时机初值：EACH_SHIPMENT 每次发货 / ORDER_COMPLETE 整单发完 / NONE 不发；空表示跟随商户默认。请求的 options.newRetailer 给了该项时以请求为准 |
| `shipment_confirmation_resend_on_revision` | boolean | 自动建出的零售商的「发货确认内容更正后是否重发」初值：TRUE 重发（默认）/ FALSE 不重发 |
| `advance_ship_notice_timing` | character varying | 自动建出的零售商的预先发货通知（ASN）汇总方式初值：BY_LOAD 每车一张 / BY_PO 每车每个采购单一张 / BY_DN 每出库单一张 / BY_PO_ACROSS_LOADS 每采购单一张（跨车）；空表示不发 |
| `advance_ship_notice_wait_hours` | integer | 自动建出的零售商的预先发货通知等待超时初值（小时，1-72）；空表示按零售商缺省 2 小时 |
| `create_time` | timestamp without time zone | 创建时间 |
| `update_time` | timestamp without time zone | 最后更新时间 |
| `deleted` | smallint | 软删除标记：0 未删除 / 1 已删除 |

## retailer_owner_rule

零售商货主规则：指定零售商的出库行从哪些货主出货，分全部商品与指定商品两种范围，出库单建行时给没有货主的行套用

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `retailer_id` | bigint | 零售商 retailer.id（逻辑外键） |
| `scope` | character varying | 规则范围：ALL_PRODUCTS 全部商品（每个零售商最多一条，没有明细） / SELECTED_PRODUCTS 指定商品（明细见 retailer_owner_rule_item） |
| `owner_ids` | jsonb | 有序货主 owner.id 列表（JSONB 数组，至少一个），如 [2120000000000000001, 2120000000000000002]：按优先级排，出库行取第一个在发货仓够发这一行的货主，都不够取第一个 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## retailer_owner_rule_item

零售商货主规则明细：指定商品范围的规则选中的商品或输入的 SKU，一行一项，商品与 SKU 二选一

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `rule_id` | bigint | 所属规则 retailer_owner_rule.id（逻辑外键） |
| `retailer_id` | bigint | 零售商 retailer.id，冗余自所属规则，供同一零售商内的唯一约束使用 |
| `master_variant_id` | bigint | 选中的主数据规格 master_variant.id（逻辑外键），与 sku 二选一：出库行有商品 id 时直接比，没有时看行的仓库货号是不是该商品在发货仓绑定的货号 |
| `sku` | character varying | 输入的 SKU 文本，与 master_variant_id 二选一，去首尾空白后保存原样：和出库行的 SKU、仓库货号比，大小写不敏感，任一相等即命中；同一零售商内大小写不敏感唯一 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## owner

货主主数据：商户自维护，或导入、仓库回报时认不出自动建的货权归属主体（对应仓库系统的 title 组织），出库/入库/库存的归属轴；不是仓库系统的 customer 签约主体

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键（雪花 ID） |
| `code` | character varying | 货主编码，商户内唯一，统一大写，如 FLAG_ANTHEM；单据货主快照存的就是本编码 |
| `name` | character varying | 货主名称，如 Flag & Anthem |
| `status` | character varying | 状态：ACTIVE 启用 / INACTIVE 停用。停用只影响下拉可见性，不是写入约束——接口层不校验状态，已有单据与映射继续生效 |
| `remark` | character varying | 备注 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `auto_created` | boolean | 是否自动创建：TRUE 导入单据或仓库回报的货主认不出、按导入原文或插件识别出的编码自动建 / FALSE 商户手工建 |
