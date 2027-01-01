# 销售订单表结构参考

> 由 scripts/gen-ai-sql-skill.sh 从 information_schema 生成，勿手改。

字段说明含枚举取值。租户/商户/审计操作人/乐观锁版本列已隐去（tenant_id、merchant_id 系统自动注入，不要写进 SQL）。

## sales_order

销售订单主表 —— 意图层，承载订单从草稿到履约完成的全量状态

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键，雪花算法生成的 BIGINT ID |
| `order_no` | character varying | 订单号，格式 SO-YYYYMMDD-NNNNN，同商户同日递增 |
| `external_order_no` | character varying | 外部渠道单号，如 Shopify / Amazon / TikTok 的原始订单号 |
| `external_order_id` | character varying | 外部渠道的内部 ID，用于幂等去重 |
| `status` | character varying | 订单状态：DRAFT 草稿 / PENDING_REVIEW 待审核（审核开关开启时渠道导入按规则落的初始状态）/ CONFIRMED 已确认 / CLOSED 已完成 / CANCELLED 已取消 |
| `financial_status` | character varying | 支付状态，取值为小写：pending 待付款 / unpaid 未付款（部分渠道使用） / authorized 已授权 / partially_paid 部分付款 / paid 已付款 / partially_refunded 部分退款 / refunded 已退款 / voided 已作废；渠道没给支付状态时为空 |
| `buyer_name` | character varying | 客户姓名（内联存储，不查 customer 主数据） |
| `buyer_email` | character varying | 客户邮箱 |
| `buyer_phone` | character varying | 客户电话 |
| `currency` | character varying | 币种 ISO 4217 代码，如 CNY / USD / EUR |
| `subtotal_amount` | numeric | 商品小计 = Σ(qty × unit_price)，由后端计算回写 |
| `tax_amount` | numeric | 税额合计，由后端计算回写 |
| `discount_amount` | numeric | 折扣合计 = 各行商品折扣 + 订单优惠 + 运费优惠（渠道给出整单折扣时以渠道为准，对不上的部分在页面显示为其他优惠）。由后端计算回写 |
| `shipping_amount` | numeric | 运费，前端录入 |
| `total_amount` | numeric | 订单总额 = 商品小计 - 折扣 + 税额 + 运费 + 关税；taxes_included 为 true 时税已含在价格里，不再加税额。由后端计算回写 |
| `placed_at` | timestamp without time zone | 下单时间（业务时间，不是记录创建时间） |
| `paid_at` | timestamp without time zone | 付款完成时间 |
| `confirmed_at` | timestamp without time zone | 订单确认时间（DRAFT 到 CONFIRMED 的迁移时刻） |
| `cancelled_at` | timestamp without time zone | 取消时刻（UTC）：OMS 内取消取操作时刻，渠道取消取渠道给的时刻；订单已 CLOSED 后被渠道取消时同样写入（此时 status 仍为 CLOSED，取消事实看 cancel_scope） |
| `tags` | character varying | 标签，逗号分隔字符串 |
| `extra_attributes` | text | 扩展属性，JSON 字符串，由应用层 JacksonTypeHandler 解析 |
| `create_time` | timestamp without time zone | 记录创建时间 |
| `update_time` | timestamp without time zone | 记录最后更新时间 |
| `deleted` | smallint | 软删除标记：0 未删除 / 1 已删除 |
| `payload_digest` | character | 插件导入请求归一化后的 SHA-256 摘要（64 位十六进制小写），手动建单为 NULL |
| `purchase_order_no` | character varying | 客户采购单号（PO Number），B2B 场景高频使用，WMS 映射为 PONo |
| `priority` | character varying | 订单优先级：NORMAL 普通 / HIGH 高 / URGENT 紧急，默认 NORMAL，影响 WMS 排程和拣货优先级 |
| `business_type` | character varying | 业务类型：B2C / B2B，默认 B2C，影响 WMS 订单类型判定（如 DS vs RG）和物流规则 |
| `sales_channel_id` | bigint | 销售渠道 ID，强引用 sales_channel.id。手动建单走每个 merchant 的 MANUAL 虚拟渠道，由应用层启动钩子保证存在。 |
| `cancellation_status` | character varying | 渠道推送整单取消后的下游撤单收口状态:CANCELLING 撤单进行中(WMS受理中) / CANCELLED 下游全部确认撤单 / PARTIALLY_CANCELLED 部分撤成部分撤不掉 / CANCEL_FAILED 下游全部未撤成;NULL 未走渠道取消收口流程(含手动取消);与主状态 status=CANCELLED 正交 |
| `reference_no` | character varying | 外部参考号，用于承接平台参考号、客户参考号或其他可搜索的人读编号 |
| `customer_code` | character varying | 客户编码，B2B 或 EDI 场景用于识别下单客户 |
| `order_type` | character varying | 订单类型：STANDARD 标准 / PRESALE 预售 / WHOLESALE 批发 / DROPSHIP 代发，默认 STANDARD |
| `total_quantity` | integer | 订单总件数，按销售订单行下单数量汇总 |
| `closed_at` | timestamp without time zone | 订单关闭时间，按 UTC 存储 |
| `source_updated_at` | timestamp without time zone | 平台订单最近一次更新时间(UTC)，用于识别 STALE 乱序事件 |
| `source_event_id` | character varying | 最近一次成功落地的平台事件 id |
| `source_order_version` | character varying | 平台自身订单版本号(平台不提供时为 null) |
| `last_inbound_envelope_id` | bigint | 最近一次关联到本订单的 envelope id(用于审计追溯) |
| `fulfillment_decision_status` | character varying | 履约准入决策状态：NOT_EVALUATED 尚未评估 / READY 全部规则通过已触发 FO 创建 / HELD 任一规则不通过未创建 FO / TERMINATED 订单取消决策链路终止 |
| `fulfillment_decision_evaluated_at` | timestamp without time zone | 最近一次决策评估时间(UTC) |
| `customer_id` | bigint | 客户主数据 ID，弱关联 customer.id。导入时按 (merchant_id, customer_code) 反查命中则填，未命中保持 NULL（与 customer_code 文本并存，文本是上游事实）。 |
| `fulfillment_status` | character varying | 履约执行状态（贪心优先级判定）：NOT_REQUIRED（无活跃履约单且本就不用发货，无有效实物需求 / 渠道已自行全发 / 尚未评估 / 已取消） / HELD（无活跃履约单，整单被准入规则拦下，原因见 fulfillment_eligibility_trace） / PENDING_COMMITMENT（无活跃履约单但订单已确认、决策已放行且仍有可承诺残量，等商户选行数量和日期；典型来源是人工承诺模式，履约单被取消后也会落此） / PENDING_FULFILLMENT（有活跃履约单待分仓，非卡单指示器，卡单看履约单 exception_flag） / ALLOCATED（已有出库单承接未发货） / PARTIALLY_FULFILLED（部分发货，短装不补发时可为终态） / FULFILLED（严口径全满且无未决变更请求，联动订单关闭） |
| `paid_amount` | numeric | 累计已收金额：Σ 未作废 PAYMENT 流水，由支付流水推导写回 |
| `refunded_amount` | numeric | 累计已退金额：Σ 未作废 REFUND 流水，由支付流水推导写回 |
| `exception_flag` | smallint | 物化异常旗（正交旁状态，与主状态 / fulfillment_status 无关）：0 否 / 1 是；名下任一履约单或出库单 exception_flag=1 即为 1，全部消解清 0 |
| `exception_at` | timestamp without time zone | 最近一次置异常旗的时间（UTC），exception_flag=1 时写入，清旗置 null |
| `exception_count` | integer | 名下处于异常的子单数（异常履约单数 + 异常出库单数），供列表展示，清旗置 0 |
| `fulfillment_forced` | boolean | 强制履约持久豁免标记：TRUE 时履约准入评估短路放行(直接 READY 跳过所有规则)，重评不再打回 HELD，直到手动撤销；FALSE 正常受规则约束。与 fulfillment_decision_status 配合——强制时本列 TRUE 且决策状态复用 READY |
| `fulfillment_forced_at` | timestamp without time zone | 最近一次强制履约的时间(UTC)；未强制为空 |
| `fulfillment_forced_reason` | character varying | 强制履约原因(运营可选填，最长 512 字符)；未强制或未填为空 |
| `exception_types` | ARRAY | 名下未清异常的类型去重集合（筛选桶值）：履约单 fulfillment_order.exception_type 归一后上卷——OVER_FULFILLED_* 归为 OVER_FULFILLED、ADDRESS_CHANGE_* 归为 ADDRESS_CHANGE_FAILED、SHIP_TO_* 归为 SHIP_TO_NOT_SHIPPABLE，其余原值；出库单 outbound_order.exception_type 原值上卷。具体取值见这两列的说明。与 exception_flag 同步维护，flag=0 时置 null |
| `channel_sync_status` | character varying | 渠道回传状态（订单名下全部发货记录的聚合，按 失败>未回传>成功 优先级取值）：SUCCESS 全部发货记录回传成功 / FAILED 存在回传失败的发货记录 / NOT_SYNCED 无失败但存在尚未回传的发货记录 / NULL 尚无参与回传的发货记录。由履约侧发货记录同步态变更事件驱动重算，禁止手工维护 |
| `buyer_currency` | character varying | 买家实付币种，ISO 4217 三位大写码。为空表示渠道未给出该事实，或与店家结算币种 currency 相同 |
| `buyer_total_amount` | numeric | 买家实付总额，币种为 buyer_currency。与 total_amount 是同一笔钱的两个币种口径，禁止相加 |
| `current_total_amount` | numeric | 渠道现值总额（退款/订单编辑后的当前口径），币种为 currency。纯上游事实，与 total_amount 是不同时点口径，禁止混用 |
| `current_subtotal_amount` | numeric | 渠道现值小计，币种为 currency。纯上游事实，与 subtotal_amount 是不同时点口径，禁止混用 |
| `current_tax_amount` | numeric | 渠道现值税额，币种为 currency。纯上游事实，与 tax_amount 是不同时点口径，禁止混用 |
| `current_discount_amount` | numeric | 渠道现值折扣额，币种为 currency。纯上游事实，与 discount_amount 是不同时点口径，禁止混用 |
| `taxes_included` | boolean | 订单级含税标记：行价与订单金额是否已含税。订单成交时固化的渠道事实；为 true 时税额只作展示，不计入行总额与订单总额；区别于店铺级含税设置（落销售渠道档案）。为空表示渠道未给出，按不含税计算 |
| `tax_lines` | jsonb | 订单级税明细 [{title,rate,amount}]，amount 为 currency（店家结算币种）口径。纯上游事实。为空表示渠道未给出 |
| `channel_facts_source_updated_at` | timestamp without time zone | 渠道事实水位：current_* 四列最后一次落库所依据的渠道侧更新时间（UTC）。写入者在同一条 UPDATE 里推进本列，并以「本列为空或不晚于本次」为谓词守卫，保证晚到的旧快照写不进来。相同时点允许重复应用（崩溃重试补写依赖此语义）。渠道未给出更新时间时不参与定序，本列保持不动。 |
| `duty_amount` | numeric | 关税总额，币种为 currency。由后端权威计算回写（无关税时为 0）并参与订单总额计算；为空表示存量行尚未按含关税公式重算 |
| `review_result` | character varying | 规则建议：AWAITING_MANUAL 等待人工审核（内置规则命中动作为等待人工）/ SUGGEST_REJECT 建议驳回（内置规则命中动作为驳回，停住不进履约，待人工最终裁决）。为空表示无规则建议；仅 status=PENDING_REVIEW 时展示；人工裁决后保留，与 review_verdict 并排对照；重新拉回待审时覆写 |
| `review_reason` | character varying | 审核结论原因（命中的规则与命中详情，英文字面量），待审核页展示 |
| `cancel_scope` | character varying | 取消范围：CHANNEL_SYNCED 取消时已同步取消渠道订单（既成事实，无条件记） / OMS_ONLY 仅取消 OMS，渠道订单仍然有效 / CHANNEL_ORIGINATED 渠道先取消再同步进来，订单随之 CANCELLED / CHANNEL_CANCELLED_AFTER_CLOSE 订单已 CLOSED（货已发出）后被渠道取消，主状态不变仍为 CLOSED，只记事实供徽标、筛选与通知；NULL 表示未取消、历史数据，或本次取消不发放恢复入口（手动建单无渠道单；DRAFT 态取消）；仅 OMS_ONLY 允许恢复，落点由 status_before_cancel 决定，与 cancellation_status 正交（那一列表达下游出库单撤单收口结果） |
| `local_override_scopes` | jsonb | 本地主张范围(JSONB 字符串数组):记录在 OMS 本地改过、渠道推送不得覆盖的内容分组, 取值 SHIP_TO_ADDRESS 收货地址与买家联系方式 / NOTE 备注与说明 / TAGS 标签 / LINE_SET 行的增删(行集合以本地为准);渠道推送落库前按本列把对应字段从现值还原;行内数量的标记落在 sales_order_item.local_override_scopes;为空表示不拦截任何渠道推送;经「解除本地主张」清空后恢复跟随渠道 |
| `channel_conflict_at` | timestamp without time zone | 渠道冲突更新时间:被本地主张锁住的内容, 渠道那边也改了同一处时记录该时刻;冲突消解(渠道改回一致)时由下一次推送自动清空, 用户解除本地主张时一并清空;NULL 表示当前无冲突 |
| `channel_conflict_scopes` | jsonb | 发生冲突的范围(JSONB 字符串数组):取值同 local_override_scopes, 表示这些分组上本地值与渠道现值不一致;与 channel_conflict_at 同写同清 |
| `review_verdict` | character varying | 人工裁决：APPROVED 审核通过（人工通过，或渠道更新后自动重审通过）/ REJECTED 审核驳回（整单取消）。为空表示尚未裁决；重新拉回待审时清空；列表可按本列筛出被驳回的单 |
| `reviewed_by` | character varying | 裁决操作人：登录用户 id；自动重审通过时为触发方标识。随 review_verdict 一起写入与清空 |
| `reviewed_at` | timestamp without time zone | 裁决时间（UTC）。随 review_verdict 一起写入与清空 |
| `status_before_cancel` | character varying | 取消前的主状态:与 cancel_scope 同一笔写入(记了取消范围的取消都有值), 恢复时清空;能否恢复只看 cancel_scope, 本列只回答恢复落到哪:CONFIRMED 恢复回已确认并重走履约 / PENDING_REVIEW 恢复回待审核重走人工审核;NULL 表示未取消、没记取消范围的取消(手动单)或历史数据(历史 OMS_ONLY 单一律按 CONFIRMED 恢复, 当时只有 CONFIRMED 取消才发放恢复入口) |
| `retailer_id` | bigint | 零售商 retailer.id（逻辑外键），可空；由 sales_order_extension.retailer 编码反查得到，与该文本列指向同一个零售商，为空表示非零售商单或编码未匹配到主数据 |
| `committed_amount` | numeric | 履约覆盖货值（订单币种），按冻结原销售数量与销售单价计算，包含已履约未结清部分；NULL表示历史投影待初始化，信用校验先按FO覆盖计算，不能按零处理 |
| `first_shipped_at` | timestamp without time zone | 首次实际发货时刻（UTC）：取有效发货台账的最早时间，账期从这一刻起算逾期；迟到回报不重新起算 |
| `commitment_revision` | integer | 整单履约承诺结果的业务修订号：数量、交期或明确关闭需求等业务内容变化时递增，同一版本的投递重试不递增 |
| `demand_revision` | bigint | 需求内容修订，存量起点为 0，新建单从 1 开始 |
| `order_discount_amount` | numeric | 订单优惠：作用于整单的折扣金额，不分摊到商品行，币种为订单 currency。是 discount_amount 的一部分。为空表示渠道未区分商品折扣与订单优惠 |
| `shipping_discount_amount` | numeric | 运费优惠：作用于运费的折扣金额，币种为订单 currency。是 discount_amount 的一部分，shipping_amount 仍是折前运费。为空表示渠道未区分运费优惠 |
| `discount_lines` | jsonb | 折扣名称明细 [{scope,title,code,amount}]，scope 取值 PRODUCT 商品折扣 / ORDER 订单优惠 / SHIPPING 运费优惠，amount 为订单 currency 口径。纯上游事实，只作展示，不参与金额计算。为空表示渠道未给出 |
| `channel_cancel_requested_at` | timestamp without time zone | 要求同步取消渠道、渠道订单还没确认取消的起始时刻（UTC）：与本地取消同事务写入，重试失败不刷新；NULL 表示没有待处理的渠道取消。订单已取消时问题列表据此提示「渠道订单未取消」；渠道确认取消、渠道推回取消、恢复订单或标记已在渠道后台处理后清空 |
| `promise_original_only` | boolean | 是否只用原商品：TRUE 这张单不用替代商品，它的所有履约单（含之后加量、分批新建的）确认、重新承诺、补欠量时都只按原商品承诺，记有供应或欠货；设成 TRUE 之前已上出库单的替代份照原承诺执行完，出库单取消或换仓退回来的替代单位也照发替代品；设成 TRUE 时选了只对以后生效的，已承诺、还没上出库单的替代份也照发 / FALSE 按替代规则承诺（默认）。运营在销售单详情的开关或新建、编辑销售单时设置 |
| `completed_at` | timestamp without time zone | OMS 判定订单完结（进入 CLOSED 已完成或 CANCELLED 已取消）的时刻（UTC）；离开完结状态时清空，再次完结时重写。渠道传来的完成、取消时间不写本列 |
| `buyer_data_purged_at` | timestamp without time zone | 按渠道要求清除买家个人信息的时刻（UTC）；NULL 未清除。清除后渠道重导不再写入买家、地址与礼品留言 |
| `archived_at` | timestamp without time zone | 运维归档时间（UTC）；为空表示未归档，归档保留订单与外部来源关系 |
| `payment_term_id` | bigint | 账期，payment_term 主键；为空表示没设 |
| `payment_terms_snapshot` | jsonb | 选定时的账期快照：编码、名称、到期规则、天数或几号、预付比例；销售一律从开票日期起算 |
| `invoice_status` | character varying | 开票进度：NONE 未开票 / PARTIAL 部分开票 / FULL 已开完 / OVER 多开了（已开数量超过可开件数：没取消的订单是有效需求，已取消的手工 / B2B 订单是已发件数，已取消的店铺订单是 0）；只算有效发票（待收款、部分收款、已收款），未发货仅退款冲掉的件数不算已开 |
| `sales_rep` | character varying | 销售代表名称快照，建单时默认取自客户档案且可改，开票时带出 |
| `receivable_amount` | numeric | 应收金额 = 有效发票合计 + 现在再开一张票默认带出的金额 - 有效红冲单合计，币种同 currency；待收 = 应收 - 已收 + 已退，负数是多收。空 = 还没算过，按 total_amount 读；渠道订单不写 |

## sales_order_item

销售订单行项 —— 订单下的具体商品行，一张订单至少一行

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键，雪花算法生成的 BIGINT ID |
| `order_id` | bigint | 所属销售订单 ID，关联 sales_order.id |
| `order_no` | character varying | 所属订单号，冗余存储便于查询 |
| `line_no` | integer | 行号，从 1 开始递增 |
| `sku` | character varying | 商品 SKU 编码 |
| `product_name` | character varying | 商品名称快照 |
| `variant_name` | character varying | 规格/变体名称，例如 "红色 L" |
| `image_url` | character varying | 商品图片 URL |
| `external_item_id` | character varying | 外部渠道的 line item ID，用于幂等去重 |
| `qty` | integer | 购买数量，必须为正整数 |
| `unit_price` | numeric | 销售单价（保留最多 4 位小数，行小计与订单金额仍按 2 位小数舍入） |
| `discount_amount` | numeric | 行折扣：只含作用于本商品的折扣（商品折扣），整单优惠记在订单 order_discount_amount。订单 order_discount_amount 为空时渠道未区分，本列原样是渠道给的行折扣 |
| `tax_amount` | numeric | 行税额 |
| `subtotal_amount` | numeric | 行小计：qty 乘 unit_price 后减折扣、加税费，单位与订单币种一致 |
| `total_amount` | numeric | 行项金额 = 行项小计 - 行折扣。税额与关税照存在行上，只在订单总额里相加。由后端计算回写 |
| `extra_attributes` | text | 扩展属性 JSON 字符串 |
| `create_time` | timestamp without time zone | 记录创建时间 |
| `update_time` | timestamp without time zone | 记录最后更新时间 |
| `deleted` | smallint | 软删除标记：0 未删除 / 1 已删除 |
| `external_product_id` | character varying | 上游 SPU ID（可空）。例：gid://shopify/Product/123456 / Amazon ASIN。      仅作为 resolve master_variant_id 的辅助信息，不参与业务主链路。 |
| `external_variant_id` | character varying | 上游 SKU / Variant ID（可空）。例：gid://shopify/ProductVariant/456。      订单导入时按 (merchant, source_installation_code, external_variant_id)      反查 channel_listing 得到 master_variant_id（精准匹配，优先级高于 sku 降级）。 |
| `master_variant_id` | bigint | OMS 主数据 master_variant.id（软引用，不加外键约束）。      NULL = 订单导入时 resolve 未命中（listing 不存在或未合并），派单走 SKU 字面兜底路径。      非 NULL = 派单走 master_variant_location 精确路径。      合并事件（ListingMergeChangedEvent）触发 AFTER_COMMIT listener 回填，      仅回填 status NOT IN (CANCELLED, CLOSED) 的订单且本列为 NULL 时才写。 |
| `reference_no` | character varying | 订单行外部参考号，如 EDI PO 行号或平台行参考号 |
| `original_sku` | character varying | 外部平台原始 SKU，用于追溯和商品映射失败时展示 |
| `ordered_uom_code` | character varying | 下单计量单位编码（Code，权威，渠道下单单位） |
| `original_uom_code` | character varying | 原始计量单位编码（Code，渠道原样快照） |
| `unit_price_currency` | character varying | 订单行单价币种，未提供时默认沿用订单币种 |
| `shipping_amount` | numeric | 订单行分摊运费金额，未拆分到行时为 0 |
| `cancelled_quantity` | integer | 销售口径已取消数量；open_quantity = qty - cancelled_quantity - refunded_quantity - source_fulfilled_quantity，本列由订单修改/取消事件维护，不由履约链路写入 |
| `refunded_quantity` | integer | 销售口径已退款数量；含义同上，由退款事件维护 |
| `source_fulfilled_quantity` | integer | 平台侧已履约数量(例如 Shopify line.fulfillment_status = fulfilled 对应的数量)；与本 OMS 自己的 fulfilled_quantity 区分 |
| `decision_status` | character varying | 行级履约准入决策状态：NOT_EVALUATED 尚未评估 / READY 行级规则全部通过 / HELD 至少一条行级规则不通过 / SKIPPED 被规则排除不进履约（不拖累整单） / TERMINATED 订单取消决策链路终止 |
| `decision_reason_codes` | jsonb | 行级不通过的原因码数组(JSONB)，例 ["REQUIRES_SHIPPING_FALSE", "SOURCE_ALREADY_FULFILLED"]；通过时为 NULL |
| `decision_evaluated_at` | timestamp without time zone | 行级最近一次评估时间(UTC) |
| `ship_to_address_external_id` | character varying | 行级收货地址绑定，指向本订单 sales_order_address 中 address_type=SHIP_TO 行的 external_id；NULL 表示未绑定（单地址订单），归属首条收货地址 |
| `tax_lines` | jsonb | 行级税明细 [{title,rate,amount}]，amount 为订单 currency（店家结算币种）口径。纯上游事实。为空表示渠道未给出 |
| `channel_facts_source_updated_at` | timestamp without time zone | 渠道事实水位：refunded_quantity / cancelled_quantity 最后一次落库所依据的渠道侧更新时间（UTC）。语义与 sales_order 同名列一致。这两列参与「有效需求 = qty − cancelled_quantity − refunded_quantity」被履约重评读取，回退会直接影响履约决策，故与订单头现值同等守卫。 |
| `duty_amount` | numeric | 行级关税总额，币种为订单 currency。由后端权威计算回写（无关税时为 0）并参与行总额计算；为空表示存量行尚未按含关税公式重算 |
| `duty_lines` | jsonb | 行级关税明细 [{externalDutyId,harmonizedSystemCode,countryCodeOfOrigin,amount,taxLines}]，amount 为订单 currency 口径；为空表示渠道未给出 |
| `local_override_scopes` | jsonb | 行级本地主张范围(JSONB 字符串数组):当前仅 LINE_QTY 数量;渠道推送落库前按本列把该行数量从现值还原;订单级分组见 sales_order.local_override_scopes |
| `force_released` | boolean | 行级强制放行标记：TRUE 时履约准入评估对本行忽略行级拒因（本行按 READY 进履约单），直到撤销；FALSE 正常受规则约束。整单强制看 sales_order.fulfillment_forced |
| `force_released_at` | timestamp without time zone | 最近一次行级强制放行的时间（UTC）；未强制为空 |
| `force_released_reason` | character varying | 行级强制放行原因（必填，运营留痕）；撤销时清空 |
| `demand_cap_quantity` | integer | 需求上限（销售单位件数）：运营取消剩余数量后这一行最多还要发的数量，有效需求取 qty − cancelled_quantity − refunded_quantity 与它的较小值；为空表示没有上限。只由 OMS 写、只往小里改，不是渠道事实，也不回写渠道 |
| `demand_capped_at` | timestamp without time zone | 最近一次取消剩余数量的时间（UTC）；为空表示没取消过 |
| `demand_capped_by` | character varying | 最近一次取消剩余数量的操作人（运营账号）；为空表示没取消过 |
| `bundle_snapshot` | jsonb | 认货时冻结的组套快照。空表示普通商品或尚未认货。包含 bundleVariantId 组套变体、bomVersion 清单版本、setsPerSalesUnit 每个销售单位的套数、components 组件列表（variantId、sku、name、baseQtyPerSet 每套基准量、baseUomCode 基准单位码、uomCode 组套配方里配的单位、quantityPerSet 按配方单位每套几个；早先冻结的快照没有后两项，按基准单位）。unresolvedReason 非空表示不可拆，组件列表为空 |
| `source_fulfillment_snapshot` | jsonb | 本次渠道已发总数对应的发货 ID 到销售行数量，0 表示已撤销，空对象表示仅有汇总，NULL 表示未采集 |
| `invoiced_quantity` | integer | 已开票数量：有效发票（待收款、部分收款、已收款）里关联本行的数量之和，扣掉未发货仅退款已经红冲掉的件数，由发票侧回写 |

## sales_order_address

销售订单地址快照，承接收货地址、账单地址、售达方、门店和要求发货地

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_id` | bigint | 销售订单 ID，对应 sales_order.id |
| `order_no` | character varying | 销售订单号，冗余用于查询和排障 |
| `address_type` | character varying | 地址类型：SHIP_TO 收货地址 / BILL_TO 账单地址 / SOLD_TO 售达方地址 / STORE 门店地址 / REQUESTED_SHIP_FROM 要求发货地 |
| `contact_name` | character varying | 联系人姓名，如收货人、账单联系人或门店联系人 |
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
| `store_no` | character varying | 门店编号，地址类型为 STORE 时常用 |
| `store_name` | character varying | 门店名称，地址类型为 STORE 时常用 |
| `external_id` | character varying | 外部系统地址主键，用于追溯平台地址记录 |
| `external_code` | character varying | 外部系统地址编码或人读编号 |
| `raw_payload` | jsonb | 地址原始快照 JSON，用于保存平台地址差异字段 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## sales_order_shipping

销售订单物流要求和承运商快照，表示订单侧要求而非实际发货结果

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_id` | bigint | 销售订单 ID，对应 sales_order.id |
| `order_no` | character varying | 销售订单号，冗余用于查询和排障 |
| `carrier_id` | character varying | 承运商 ID，来源于平台、客户或规则映射 |
| `carrier_scac` | character varying | 承运商 SCAC 编码 |
| `carrier_name` | character varying | 渠道承运商原文（如 Shopify-UPS），不是 OMS 标准承运商名；归一结果见 oms_carrier_id。连接中心的未认领候选统计消费本列 |
| `delivery_service` | character varying | 渠道配送服务原文（如 Shopify shippingLine.code），不是 OMS 标准档位；归一结果见 oms_delivery_service_id。连接中心的未认领候选统计消费本列 |
| `ship_method` | character varying | OMS 规范运输方式：SP 快递小包 / LTL 零担 / TL 整车 / WILL_CALL 自提。导入时物化：渠道原文能识别成规范值用原文，否则落订单零售商默认（retailer.default_ship_method），零售商没设落系统默认 SP |
| `freight_term` | character varying | OMS 规范运费条款：PPD 预付 / COL 到付 / THREE_RD 第三方付。导入时物化：渠道原文能识别成规范值用原文，否则落订单零售商默认（retailer.default_freight_term），零售商没设落系统默认 PPD |
| `shipment_type` | character varying | 运输类型，如 PARCEL / LTL / FTL |
| `pay_account` | character varying | 运费付款账号 |
| `original_carrier` | character varying | 外部平台原始承运商名称 |
| `original_delivery_service` | character varying | 外部平台原始配送服务 |
| `original_ship_method` | character varying | 外部平台原始运输方式原文，原样留痕不参与决策（如 TikTok shipping_type） |
| `original_freight_term` | character varying | 外部平台原始运费条款 |
| `signature_type` | character varying | 签名服务类型，如 SIGNATURE_REQUIRED |
| `label_code` | character varying | 标签或面单代码 |
| `shipping_account_no` | character varying | 物流账号或打单账号 |
| `shipping_label_channel` | character varying | 打单渠道或标签来源渠道 |
| `extra_attributes` | jsonb | 物流要求扩展 JSON，用于承接平台差异字段 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `oms_carrier_id` | bigint | 归一后的 OMS 主承运商 carrier.id（逻辑外键，可空）；订单导入时由承运商识别器按渠道原文认出写入（认不出自动建），命中多家分不清时留空。渠道原文仍在 carrier_name / original_carrier |
| `oms_delivery_service_id` | bigint | 归一后的 OMS 配送服务档位 delivery_service.id（逻辑外键，可空）；订单导入时按销售渠道配送服务映射入站归一后写入，未命中时留空。渠道原文仍在 delivery_service / original_delivery_service |

## sales_order_extension

销售订单头扩展信息，承接 B2B、EDI、零售商和订单侧计划字段

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_id` | bigint | 销售订单 ID，对应 sales_order.id |
| `order_no` | character varying | 销售订单号，冗余用于查询和排障 |
| `unique_key` | character varying | 外部唯一键或业务唯一键，用于平台事件或客户侧幂等追溯 |
| `automatic_shipping` | smallint | 是否自动发货：1 是 / 0 否 |
| `accounting_code` | character varying | 会计编码或财务归类编码 |
| `source_channel_name` | character varying | 来源渠道展示名称快照 |
| `title_id` | character varying | 货主或抬头 ID |
| `title_name` | character varying | 货主或抬头名称 |
| `retailer` | character varying | 零售商名称或编码 |
| `original_retailer` | character varying | 外部平台原始零售商字段 |
| `routed_date` | timestamp without time zone | 路由完成时间，按 UTC 存储 |
| `ship_to_store_no` | character varying | 收货门店编号 |
| `ship_to_batch_code` | character varying | 收货批次编码 |
| `ship_to_home` | smallint | 是否宅配收货：1 是 / 0 否 |
| `store_no` | character varying | 门店编号 |
| `bill_to_store_no` | character varying | 账单门店编号 |
| `bill_to_batch_code` | character varying | 账单批次编码 |
| `bill_to_home` | smallint | 是否宅配账单地址：1 是 / 0 否 |
| `action_code` | character varying | EDI 动作代码，如 ADD / CHANGE / CANCEL |
| `supplier_id` | character varying | 供应商 ID 或供应商编码 |
| `promo_code` | character varying | 促销代码 |
| `dc_code` | character varying | 配送中心编码 |
| `type_code` | character varying | 外部订单类型编码 |
| `dept_code` | character varying | 部门编码 |
| `department` | character varying | 部门名称或部门编码展示值 |
| `gift_message` | text | 礼品留言 |
| `retailer_authorization_number` | character varying | 零售商授权号 |
| `inco_term` | character varying | 国际贸易条款，如 FOB / DDP / EXW |
| `connection_type` | character varying | 连接类型，如 EDI / API / MANUAL |
| `is_international` | smallint | 是否国际订单：1 是 / 0 否 |
| `edi_order_type` | character varying | EDI 订单类型 |
| `sub_order_type` | character varying | 子订单类型 |
| `wms_sub_order_type` | character varying | WMS 子订单类型快照 |
| `requested_ship_at` | timestamp without time zone | 要求发货时间，按 UTC 存储 |
| `request_pick_up_date` | date | 要求提货日期 |
| `request_pick_up_begin_time` | timestamp without time zone | 要求提货开始时间，按 UTC 存储 |
| `request_pick_up_end_time` | timestamp without time zone | 要求提货结束时间，按 UTC 存储 |
| `load_date` | timestamp without time zone | 订单侧计划装车时间，按 UTC 存储 |
| `ship_date` | timestamp without time zone | 订单侧发货时间或平台传入实际发货时间，按 UTC 存储 |
| `ship_not_before` | timestamp without time zone | 不可早于发货时间，按 UTC 存储 |
| `ship_no_later` | timestamp without time zone | 不可晚于发货时间，按 UTC 存储 |
| `mabd` | timestamp without time zone | 客户要求到货日期，按 UTC 存储 |
| `appointment_time` | timestamp without time zone | 预约时间，按 UTC 存储 |
| `schedule_date` | timestamp without time zone | 排程日期或计划时间，按 UTC 存储 |
| `suggested_start_picking_date` | timestamp without time zone | 建议开始拣货时间，按 UTC 存储 |
| `require_print_packing_list` | smallint | 是否要求打印装箱单：NULL 渠道未声明（下发时回落订单零售商的 default_require_packing_list，零售商没设为不要求）/ 0 否 / 1 是 |
| `contain_battery` | smallint | 是否包含电池：1 是 / 0 否 |
| `customer_pallet_qty` | integer | 客户要求托盘数 |
| `total_cbft` | numeric | 订单总体积，单位 CBFT |
| `total_weight` | numeric | 订单总重量 |
| `total_pallets` | integer | 订单侧总托盘数 |
| `order_carton_qty` | integer | 订单箱数 |
| `customer_so_no` | character varying | 客户销售订单号 |
| `sold_to_reference` | character varying | 售达方参考号 |
| `reference_date01` | character varying | 外部参考日期字段 |
| `tms_id` | character varying | TMS 系统 ID |
| `good_type` | character varying | 货品类型 |
| `is_rush` | smallint | 是否加急：1 是 / 0 否 |
| `is_oms_calculated` | smallint | 是否由 OMS 计算产生：1 是 / 0 否 |
| `risk` | text | 风险信息 JSON 或文本快照 |
| `dynamic_fields` | text | 动态字段 JSON 字符串，承接未稳定字段 |
| `plugin_extra_attributes` | jsonb | 插件透传的额外属性（JSON 字符串）。重命名自旧 extra_attributes，语义化命名以区分系统级 extension 字段。 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `preferred_location_id` | bigint | 指定发货仓 location id：SO 下单时点名从哪个仓发货，分仓 PIN 硬路由最高优先级读取；空表示无指定 |
| `fraud_recommendation` | character varying | 渠道风控结论：ACCEPT 通过 / CANCEL 建议取消 / INVESTIGATE 建议人工核查 / NONE 无结论 |
| `fraud_assessments` | jsonb | 渠道风控评估明细（数组），元素结构 riskLevel（HIGH/MEDIUM/LOW/NONE/PENDING）+ provider 评估方 + facts 证据列表（description + sentiment） |
| `channel_order_source` | character varying | 渠道订单来源：订单在渠道内部的来源，人类可读；渠道只给内部编号时由插件换成可读名称。 Shopify 取订单的 sourceName（web / pos / shopify_draft_order 等），接口建单的应用编号换成应用名；其他渠道未声明时为 NULL。例：shopify_draft_order |
| `cancel_after` | timestamp without time zone | 取消截止（EDI 850 DTM 001）：超过该时刻零售商视为订单不可再履约，发货闸门据此拦截 |

## sales_order_payment_transaction

销售订单支付流水台账：逐笔收款/退款，对齐 Shopify transactions 简化为两方向

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `sales_order_id` | bigint | 所属销售订单 id（软关联 sales_order.id，不加外键） |
| `direction` | character varying | 资金方向：PAYMENT 收款 / REFUND 退款 |
| `amount` | numeric | 金额（正数），方向由 direction 表达 |
| `currency` | character varying | 币种，落库强制等于订单币种（单币种模型） |
| `payment_method` | character varying | 支付方式：CASH 现金 / BANK_TRANSFER 银行转账 / CARD 银行卡 / CHECK 支票 / THIRD_PARTY 第三方支付 / OTHER 其他；可空 |
| `external_txn_no` | character varying | 外部交易号/参考号，对账用；可空 |
| `occurred_at` | timestamp without time zone | 资金发生时间（业务时间，UTC） |
| `remark` | character varying | 备注/原因；可空 |
| `voided` | smallint | 是否作废红冲：0 有效 / 1 已作废（不计入金额推导） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `sales_order_refund_id` | bigint | 所属退款单 id，仅 direction=REFUND 的流水可能有值；为空表示该笔退款流水没有对应的退款单据（人工录入，或渠道只给了资金流水没给退款单） |
| `invoice_id` | bigint | 来源发票，invoice 主键：非空表示收款单核销、或别的订单的红冲单抵扣到这张发票时写的收款，只能撤销那笔核销来作废 |
| `credit_note_id` | bigint | 来源红冲单，credit_note 主键：非空表示红冲单退款、或红冲单抵别的订单的发票时记的已退，只能到红冲单上作废 |

## sales_order_refund

销售订单退款单：渠道或人工发起的一次退款，含行明细与金额分项；退款单存在不代表钱已退回，资金到账由 sales_order_payment_transaction 表达

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `sales_order_id` | bigint | 所属销售订单 id，软关联 sales_order.id，不加外键 |
| `external_id` | character varying | 渠道退款单标识，用于幂等去重；人工创建时为空 |
| `refunded_at` | timestamp without time zone | 退款发生时间，UTC。渠道给的原始时间，无则回落收到时间 |
| `reason_code` | character varying | 退款原因：CUSTOMER 客户申请 / DAMAGED 破损 / OUT_OF_STOCK 缺货 / ORDER_EDIT 订单编辑减量 / OTHER 其他；渠道未给时为空 |
| `note` | character varying | 退款备注，渠道原文或人工填写 |
| `currency` | character varying | 退款币种，店家结算币种，等于订单币种 |
| `total_amount` | numeric | 本次退款总额。可以为 0——退货不退钱与订单编辑减量都是零金额退款 |
| `subtotal_amount` | numeric | 商品退款额，等于各退款行商品额之和 |
| `shipping_amount` | numeric | 运费退款额，不摊进行，单独记 |
| `tax_amount` | numeric | 税额退款额 |
| `adjustment_amount` | numeric | 人工调整额，容纳按行摊不平的部分，可为负 |
| `buyer_currency` | character varying | 买家实付币种，与订单同口径；为空表示渠道未给出或与 currency 相同 |
| `buyer_total_amount` | numeric | 买家币种口径的退款总额，币种为 buyer_currency；与 total_amount 是同一笔钱的两个口径，禁止相加 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## sales_order_refund_line

销售订单退款行：一次退款里退了哪一行、几件、多少钱，以及货是否回库

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `sales_order_refund_id` | bigint | 所属退款单 id |
| `sales_order_id` | bigint | 所属销售订单 id，冗余一份便于按订单直接查行 |
| `sales_order_item_id` | bigint | 对应的销售订单行 id；渠道行号未能匹配到本地行时为空，此时只有 external_order_line_id 可用 |
| `external_order_line_id` | character varying | 渠道订单行标识，匹配 sales_order_item.external_item_id |
| `sku` | character varying | 退款时的 SKU 快照，本地行匹配不上时用于人工核对 |
| `quantity` | integer | 本次退款数量，正整数 |
| `currency` | character varying | 退款行币种，等于所属退款单币种 |
| `subtotal_amount` | numeric | 本行退款的商品额 |
| `tax_amount` | numeric | 本行退款的税额 |
| `restock_type` | character varying | 货是否回库（渠道原话翻译）：NO_RESTOCK 不回库 / RETURN 退货回库 / CANCEL 取消回库 / LEGACY_RESTOCK 历史回库；渠道未给时为空。本列只记事实，OMS 不据此驱动任何库存或入库动作 |
| `external_restock_location_id` | character varying | 回库地点的渠道标识，restock_type 表示回库时渠道才给 |
| `restock_location_name` | character varying | 回库地点名称快照 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## sales_order_instruction

销售订单指令和备注，承接发货说明、打包说明、装车说明、BOL 说明和礼品留言

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_id` | bigint | 销售订单 ID，对应 sales_order.id |
| `order_no` | character varying | 销售订单号，冗余用于查询和排障 |
| `instruction_type` | character varying | 指令类型：GENERAL_NOTE 通用备注 / LABEL_NOTE 标签备注 / SHIPPING_INSTRUCTION 发货说明 / DELIVERY_INSTRUCTION 配送说明 / PICK_NOTE 拣货说明 / PACK_NOTE 打包说明 / LOAD_NOTE 装车说明 / BOL_NOTE BOL 说明 / GIFT_MESSAGE 礼品留言 |
| `content` | text | 指令内容原文 |
| `source_channel` | character varying | 指令来源渠道，如 SHOPIFY / EDI / API / MANUAL |
| `source_field` | character varying | 来源字段名，如 note / MSG / NTE |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## sales_order_revision

销售订单变更 revision: UPDATE 路径每次落地写一条 before/after 全量快照 + 顶层 changed_fields

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `sales_order_id` | bigint | 被变更的销售订单 id |
| `sales_order_no` | character varying | 冗余订单号, 便于审计页直接展示 |
| `envelope_id` | bigint | 触发本次变更的 envelope id, 可反查 raw_payload_ref / issue 明细 |
| `before_json` | jsonb | 变更前的订单聚合 JSON 快照(order header + items, NON_NULL + key 排序) |
| `after_json` | jsonb | 变更后的订单聚合 JSON 快照, 结构与 before_json 一致 |
| `changed_fields` | jsonb | 顶层变更字段名 JSON 数组, 例如 ["status","shippingAddress","items"]; items 内部不拆行级 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `demand_revision` | bigint | 真实需求修订，历史未知为空 |
| `change_id` | bigint | 统一销售订单变更标识 |
| `revision_source` | character varying | 需求修订来源：PLUGIN / MANUAL / REQUEST |

## sales_order_attachment

销售订单附件：分仓前上传的面单、提单与装箱单，生成出库单时带到出库单与运单上

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 附件主键（雪花） |
| `sales_order_id` | bigint | 所属销售订单 ID（sales_order.id） |
| `document_type` | character varying | 附件类型：SHIPPING_LABEL 面单（分仓前上传）/ BOL 提单 / PACKING_LIST 装箱单 / CHANNEL_LABEL 渠道面单（经 OMS 在销售渠道为出库单买到） |
| `file_id` | bigint | 文件 ID（oms_file.id），只收 PDF、不超过 10MB；带到出库单与运单上时共用同一文件；获取中的渠道面单为空 |
| `file_name` | character varying | 文件名快照，例：label-1Z999AA10123456784.pdf；获取中的渠道面单为空 |
| `tracking_no` | character varying | 面单上的运单号，仅面单填，例：1Z999AA10123456784；同一销售订单内不重复 |
| `label_format` | character varying | 面单尺寸，仅面单填：PDF_4X6 热敏 4×6 / PDF_4X8 热敏 4×8 / PDF 信纸；同一套面单相同 |
| `carrier_id` | bigint | 面单所属承运商（carrier.id），仅面单填，可空；同一套面单相同 |
| `service_name` | character varying | 运输服务名称，仅面单填，可空，例：USPS Ground Advantage；同一套面单相同 |
| `create_time` | timestamp without time zone | 创建时间 |
| `update_time` | timestamp without time zone | 更新时间 |
| `deleted` | smallint | 逻辑删除：0 未删除 / 1 已删除 |
| `outbound_order_no` | character varying | 渠道面单所属出库单号，仅渠道面单填，例：OB-20261019-00001 |
| `channel_shipment_id` | character varying | 买面单时渠道自动生成的那条发货的标识，仅渠道面单填，可空（渠道没给或没查到），例：Shopify Fulfillment 纯数字 ID 7310767358172 |
| `channel_lines` | jsonb | 渠道面单覆盖的渠道订单行与数量，仅渠道面单填，例：[{"externalOrderLineId":"50840205131996","quantity":1}]；获取中为请求的行与数量 |
| `label_status` | character varying | 面单状态。渠道面单必填：ACQUIRING 获取中（已向渠道提交，结果未定，还没有文件）/ ACQUIRED 已获取 / VOIDED 已在 OMS 作废（渠道上的发货不随之撤销）。上传的面单平时为空，取消出库单时选了同步取消运单、这套面单随之在 OMS 作废后为 VOIDED，之后不再挂到新建的出库单上。提单与装箱单为空 |

## sales_order_source_fact

销售订单平台命名空间事实：保留 source.shopify.line.requires_shipping 等平台特性字段供决策层使用

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `sales_order_id` | bigint | 所属销售订单 id |
| `sales_order_item_id` | bigint | 所属行项 id；订单级事实为 null |
| `envelope_id` | bigint | 产生该事实的 envelope id |
| `object_type` | character varying | 事实归属：ORDER 订单级 / LINE 行级 |
| `source_channel` | character varying | 来源渠道：SHOPIFY / TIKTOK / AMAZON 等 |
| `fact_json` | jsonb | 平台命名空间事实键值对，例如 {"source.shopify.line.requires_shipping": true} |
| `fact_hash` | character varying | fact_json 规范化后的 SHA-256，方便去重 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## sales_order_inbound_envelope

销售订单导入留痕主表：每一次插件推送都落一行，含失败原因

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `external_order_id` | character varying | 外部系统内部主键(幂等键之一) |
| `external_order_no` | character varying | 外部系统可见订单编号 |
| `source_order_version` | character varying | 平台自身订单版本号(平台不提供时为 null) |
| `source_event_id` | character varying | 平台事件 id(用于按事件粒度做幂等) |
| `event_type` | character varying | 插件声明的事件类型：ORDER_CREATED / ORDER_UPDATED / ORDER_CANCELLED / PAYMENT_UPDATED / LINE_UPDATED / FULFILLMENT_UPDATED；OMS 不依赖此字段判 CREATE 还是 UPDATE，仅作审计 |
| `event_time` | timestamp without time zone | OMS 收到本次推送的时刻（UTC） |
| `source_created_at` | timestamp without time zone | 平台订单创建时间(UTC) |
| `source_updated_at` | timestamp without time zone | 平台订单更新时间(UTC)，用于识别 STALE 乱序事件 |
| `payload_digest` | character varying | 归一化 payload 的 SHA-256 摘要(64 位十六进制)，用于幂等判定 |
| `raw_payload_ref` | character varying | 原始 payload 在对象存储上的 key(bucket-relative)，S3 故障时为 null |
| `ingest_status` | character varying | 处理状态：RECEIVED 已受理排队待处理 / PROCESSING 已被认领处理中 / IMPORTED 创建或更新成功 / UPDATE_DETECTED 识别到更新但订单状态守卫未通过 / DUPLICATE_IGNORED 同摘要重复 / STALE_IGNORED 乱序旧事件 / TERMINAL_IGNORED 订单已终态不再覆盖 / VALIDATION_FAILED 字段校验致命失败 / REJECTED 身份解析失败或冲突 / IMPORT_FAILED 系统异常按退避原地重试 |
| `ingest_stage` | character varying | 当前处理阶段：RECEIVE / UPLOAD / NORMALIZE / IDENTITY_RESOLVE / VALIDATE / IDEMPOTENCY_CHECK / UPSERT / DONE |
| `reject_reason_code` | character varying | 拒绝原因码：PAYLOAD_PARSE_FAILED / REQUIRED_FIELD_MISSING / FIELD_TYPE_INVALID / TENANT_NOT_FOUND / MERCHANT_NOT_FOUND / SOURCE_INSTALLATION_NOT_FOUND / EXTERNAL_ORDER_ID_MISSING / ORDER_OWNERSHIP_CONFLICT / STALE_SOURCE_EVENT / UNKNOWN_IMPORT_EXCEPTION 等 |
| `reject_reason_msg` | character varying | 拒绝原因的人话描述 |
| `retryable` | smallint | 是否可重试：0 否 / 1 是 |
| `retry_count` | integer | 已重试次数 |
| `next_retry_at` | timestamp without time zone | 下次处理时间(UTC)：IMPORT_FAILED 按指数退避写入，轮询任务扫到期行重新认领处理 |
| `sales_order_id` | bigint | 本次 envelope 关联的销售订单 id(IMPORTED / UPDATE_DETECTED / DUPLICATE_IGNORED / STALE_IGNORED 才有值) |
| `sales_order_no` | character varying | 冗余订单号，便于审计页直接展示 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `max_retry_count` | integer | 重试次数上限, retry_count 达到此值后 retryable 置 0 不再调度; 默认 6 对应指数退避总等待约 63 分钟 |
| `source_app_installation_id` | bigint | 插件安装实例 ID（plugin_installation.id），重试入口用它通过 PluginInstallationQueryApi.findById 反查 installationCode + pluginCode 重建 PluginPrincipal。IMPORT_FAILED 阶段 sales_order_id 可能为 NULL，envelope 必须自带本字段。 |
| `sales_channel_id` | bigint | 关联销售渠道 ID（sales_channel.id），写入 envelope 时即落地（成功态/失败态都填）。失败态 sales_order_id 为 NULL 时仍可通过本字段做渠道维度筛选。历史数据本字段为 NULL，旧脚本不回填。 |
| `raw_payload_local` | text | 对象存储上传失败时的容灾报文（归一化 JSON）；回迁任务搬回对象存储并写 raw_payload_ref 后清空本列；正常情况下为 NULL |
| `lease_expire_at` | timestamp without time zone | 处理租约到期时间(UTC)：信封被认领进入 PROCESSING 时写入，到达终态清空；轮询任务把租约过期的 PROCESSING 行重置回 RECEIVED，避免处理实例崩溃后订单组被永久卡死 |

## sales_order_inbound_issue

销售订单导入问题明细：一个 envelope 可挂多条字段级问题

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `envelope_id` | bigint | 所属 envelope id |
| `severity` | character varying | 严重级别：INFO 提示 / WARN 警告 / ERROR 错误 / FATAL 致命 |
| `issue_type` | character varying | 问题分类：PARSE 解析 / VALIDATION 字段校验 / IDENTITY 身份解析 / IDEMPOTENCY 幂等冲突 / SYSTEM 系统异常 / RULE 规则 |
| `issue_code` | character varying | 问题机器码：例如 REQUIRED_FIELD_MISSING / FIELD_TYPE_INVALID / STALE_SOURCE_EVENT |
| `issue_message` | character varying | 问题人话描述 |
| `field_path` | character varying | 出问题的字段路径，例如 shippingAddress / lines[2].sku |
| `field_value` | character varying | 出问题的字段值字符串截断(脱敏后) |
| `expected_type` | character varying | 期望类型描述，例如 String / Integer / yyyy-MM-ddTHH:mm:ssZ |
| `retryable` | smallint | 该问题修复后是否可重试：0 否 / 1 是 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## sales_order_change

统一销售订单变更：请求决定、上游已生效目标和落实结果

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键（雪花 ID） |
| `sales_order_id` | bigint | 所属销售订单 sales_order.id（逻辑外键） |
| `sales_order_no` | character varying | 所属销售订单号，供变更历史独立展示与检索 |
| `change_no` | character varying | 订单内递增的销售变更编号 |
| `sequence_no` | integer | 同一订单第几份变更请求，从 1 递增 |
| `source_change_id` | character varying | 来源业务输入幂等标识 |
| `change_type` | character varying | 变更类型：CHANGE 改量 / 改日期，CANCEL 整单取消 |
| `requested_at` | timestamp without time zone | 客户提出请求的时间（UTC） |
| `header_changes` | jsonb | 表头变更 JSON 对象：shipNotBefore / shipNoLater / cancelAfter 三个可选键，值为 UTC 时刻文本；没改的键不出现 |
| `lines` | jsonb | 行变更 JSON 数组：每项 itemId / lineNo / referenceNo / sku / oldQty / newQty；整单取消时为空数组 |
| `decision_status` | character varying | 业务决定：PENDING / ACCEPTING / ACCEPTED / REJECTED / SUPERSEDED / NOT_REQUIRED |
| `replied_at` | timestamp without time zone | 运营接受或拒绝的时刻（UTC） |
| `replied_by` | character varying | 接受或拒绝的操作人 |
| `reply_reason` | character varying | 拒绝原因（拒绝时必填）；接受时可空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `source_type` | character varying | 变更请求来源类型：PLUGIN / API / MANUAL；历史请求可空 |
| `source_installation_code` | character varying | 提出客户请求的安装实例编码；由认证上下文确定，非插件来源可空 |
| `input_type` | character varying | 输入类型：SNAPSHOT 完整需求快照 / EXPLICIT 直接业务操作 |
| `handling_type` | character varying | 处理权限：REQUEST 请求决定 / FORCED 来源已生效 |
| `execution_status` | character varying | 落实状态：WAITING_DECISION 等待决定 / PROCESSING 处理中 / APPLIED 已落实 / RELEASED 已放行，仓库照原样发货（运营决定，差异留档，不算待处理）/ SETTLED_BY_SHIPMENT 整单取消撤不回的货已发出、剩余已停发，由系统按实发收尾（没有人决定照常发货，差异留档，不算待处理）/ DIFFERENCE 存在差异 / FAILED 处理失败 / RESOLVED_OFFLINE 已线下处理（差异留档，不算待处理）/ NOT_APPLICABLE 无需落实 / UNKNOWN 历史数据未知 |
| `source_app_id` | character varying | 认证来源应用标识 |
| `source_revision` | bigint | 来源单调版本，独立于 OMS 需求版本 |
| `source_updated_at` | timestamp without time zone | 来源事实更新时间，UTC |
| `envelope_id` | bigint | 原始订单导入信封标识，可空 |
| `input_fingerprint` | character varying | 规范化业务输入 SHA-256 指纹 |
| `base_demand_revision` | bigint | 提出者看到的 OMS 需求版本，历史未知为空 |
| `applied_demand_revision` | bigint | 实际落实目标时的需求修订 |
| `baseline_status` | character varying | 基准可信度：KNOWN / BASELINE_UNKNOWN / SOURCE_BASELINE_UNKNOWN |
| `input_snapshot` | jsonb | 不可变原始目标需求投影 |
| `base_snapshot` | jsonb | 不可变接收时 OMS 需求基准 |
| `target_snapshot` | jsonb | 不可变接收时编译目标 |
| `operations` | jsonb | 固定业务操作列表，非任意 JSON Patch |
| `evaluation_history` | jsonb | 追加式评估历史，保存每次所据需求版本和目标 |
| `evaluation_revision` | bigint | 当前评估修订，接受必须匹配 |
| `result_revision` | bigint | 可见业务结果修订，投递重试不递增 |
| `acceptance_started_at` | timestamp without time zone | 操作人发起接受的 UTC 时刻 |
| `acceptance_started_by` | character varying | 发起接受的操作人 |
| `superseded_by_change_id` | bigint | 替代本提案的新来源变更标识 |
| `differences` | jsonb | 尚未落实的业务差异，包含业务项及固定原因码 |
| `offline_resolved_at` | timestamp without time zone | 标记已线下处理的时间（UTC）；未标记时为空 |
| `offline_resolved_by` | character varying | 标记已线下处理的操作人账号；未标记时为空 |
| `offline_resolution_note` | character varying | 运营填写的线下处理说明，例：已联系买家改寄新地址；未标记时为空 |

## sales_order_change_item

销售订单变更业务项，保持接收时前值和目标不可变

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `create_time` | timestamp without time zone | 创建 UTC 时刻 |
| `update_time` | timestamp without time zone | 更新 UTC 时刻 |
| `deleted` | smallint | 软删除标记：0 正常 / 1 删除 |
| `sales_order_change_id` | bigint | 所属销售变更 |
| `item_no` | integer | 业务项序号，从 1 开始 |
| `operation` | character varying | 固定业务操作类型 |
| `sales_order_item_id` | bigint | 本地销售行，订单级操作为空 |
| `external_order_line_id` | character varying | 稳定来源订单行标识 |
| `before_value` | jsonb | 强类型业务项前值 |
| `target_value` | jsonb | 强类型业务项目标 |

## sales_order_change_receipt

可识别订单变更输入的持久化接收证据与幂等结论

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `create_time` | timestamp without time zone | 创建 UTC 时刻 |
| `update_time` | timestamp without time zone | 更新 UTC 时刻 |
| `deleted` | smallint | 软删除标记：0 正常 / 1 删除 |
| `sales_order_id` | bigint | 销售订单 |
| `source_installation_code` | character varying | 认证来源安装实例编码 |
| `source_app_id` | character varying | 认证来源应用 |
| `source_change_id` | character varying | 来源业务输入标识 |
| `input_fingerprint` | character varying | 规范化业务输入指纹 |
| `receipt_status` | character varying | RECEIVED / NO_CHANGE / STALE / INVALID |
| `change_id` | bigint | 编译出的业务变更，无变化时可空 |
| `reason_code` | character varying | 固定接收原因码 |
| `reason_message` | character varying | 安全的接收说明 |
| `envelope_id` | bigint | 原始导入信封标识 |

## sales_order_source_demand_state

各认证来源最近观察的已生效需求基线，独立于 OMS 当前需求

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `create_time` | timestamp without time zone | 创建 UTC 时刻 |
| `update_time` | timestamp without time zone | 更新 UTC 时刻 |
| `deleted` | smallint | 软删除标记：0 正常 / 1 删除 |
| `sales_order_id` | bigint | 销售订单 |
| `source_installation_code` | character varying | 认证来源安装实例编码 |
| `source_app_id` | character varying | 认证来源应用 |
| `source_revision` | bigint | 来源单调版本 |
| `source_updated_at` | timestamp without time zone | 来源事实 UTC 水位 |
| `snapshot` | jsonb | 强类型来源需求投影 |
| `complete` | boolean | 是否已观察完整来源快照 |
| `last_change_id` | bigint | 最近未收口或实际来源变化关联 |
| `envelope_id` | bigint | 可信来源信封 |

## sales_order_review_record

订单审核流水：审核类事件（拦截/通过/驳回/拉回/结论刷新/命中提醒）的跨订单检索记录，与审核事件发布同事务写入

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `sales_order_id` | bigint | 销售订单 ID |
| `sales_order_no` | character varying | 销售订单号（冗余，列表展示免回查） |
| `event_type` | character varying | 审核事件类型：CREATED_PENDING_REVIEW 导入拦截落待审核 / REVIEW_APPROVED 审核通过（人工或渠道更新后自动）/ REVIEW_REJECTED 人工审核驳回 / REVIEW_RECALLED 渠道更新后重审拉回待审核 / REVIEW_REFRESHED 渠道更新后重审仍命中刷新结论 / REVIEW_FLAGGED 已确认已建履约单重审命中提醒 |
| `from_status` | character varying | 事件前订单状态（导入拦截时为空） |
| `to_status` | character varying | 事件后订单状态 |
| `rule_type` | character varying | 命中的内置规则类型（CHANNEL_FRAUD 渠道风控结论 / CHANNEL_RISK_LEVEL 渠道风险等级 / INCOMPLETE_ADDRESS 地址不完整 / UNSETTLED_PAYMENT 支付未落定 / LARGE_AMOUNT 大额订单 / RISK_TAG 风险标签 / SHIP_COUNTRY 收货国管控），与规则无关的事件（人工驳回等）为空 |
| `reason` | character varying | 事件原因（规则命中原因 / 驳回原因 / 自动通过说明），英文字面量 |
| `operator` | character varying | 操作者：人工为用户 ID，渠道触发为 plugin:<installationCode>（较早写入的为 plugin:<pluginCode>:<installationCode>） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## sales_order_review_setting

审单配置：商户级单行，缺行按默认值（审核关闭、规则全禁用）处理，首次修改配置时懒建行

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `review_enabled` | smallint | 审核总开关：0 关闭（渠道导入直落 CONFIRMED，默认）/ 1 开启（渠道导入按内置规则求值落态）。关闭只影响新导入单，存量待审核单保持待审等人工处置 |
| `builtin_rules` | jsonb | 内置审核规则配置（JSONB 有序数组，数组顺序即求值优先级，首条命中的动作生效）。每个元素形如 {type, enabled, action, ...参数}：type 规则类型 CHANNEL_FRAUD 渠道风控风险（参数 riskLevels 命中档位数组，取值 CANCEL / INVESTIGATE）/ CHANNEL_RISK_LEVEL 渠道风险等级（参数 riskLevels 命中的风险等级值数组，自由值域大写归一，风控评估明细中任一条的 riskLevel 等值命中，明细缺失不命中）/ INCOMPLETE_ADDRESS 地址不完整（参数 requiredFields 必查字段数组，取值 COUNTRY / CITY / STREET / POSTAL_CODE / PHONE，收货地址缺失或勾选字段为空命中）/ UNSETTLED_PAYMENT 支付未落定（支付状态归一后非 paid 命中，缺失也命中，无参数）/ LARGE_AMOUNT 大额订单（参数 thresholds 数组，元素 currency 币种三位码 + amount 阈值，订单币种匹配到行且总额超阈值命中，不做汇率折算）/ RISK_TAG 风险标签（参数 keywords 关键词数组 + keywordMode 组合逻辑，取值 ANY 任一命中 / ALL 全部包含才命中，订单 tags 按组合逻辑命中关键词）/ SHIP_COUNTRY 收货国管控（参数 allowedCountries 国家二位码白名单，收货国不在白名单命中，缺失也命中）；enabled 该条规则是否启用；action 命中动作 APPROVE 自动通过 / REJECT 审核不通过 / MANUAL 等待人工。为空表示全部规则未启用 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## after_sales_order

售后单：挂手工 / B2B 销售订单；已发货仅退款、退货退款、仅退货从已发货商品里选，未发货仅退款退开了票但不再发的件数；审批通过后退货类生成退货入库单，退款类等红冲单

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `after_sales_no` | character varying | 售后单号 RMA-yyyyMMdd-NNNNN，按商户按 UTC 日期取序，同一商户下唯一，取消的不复用 |
| `sales_order_id` | bigint | 关联的销售订单，sales_order 主键 |
| `sales_order_no` | character varying | 销售订单号（建单时快照） |
| `customer_id` | bigint | 客户，customer 主键：订单挂了客户就是它；订单没挂客户时退款类必须选，仅退货可以为空；未发货仅退款取发票上的客户 |
| `customer_name` | character varying | 客户名称（取客户档案名称的快照）；没有客户时是订单买家名 |
| `type` | character varying | 售后类型：REFUND_ONLY 已发货仅退款 / REFUND_UNSHIPPED 未发货仅退款 / RETURN_AND_REFUND 退货退款 / RETURN_ONLY 仅退货 |
| `status` | character varying | 状态：DRAFT 草稿（含驳回回来的）/ PENDING_APPROVAL 待审批 / PROCESSING 处理中（审批通过、等下游单据）/ COMPLETED 已完成 / CANCELLED 已取消；处理中与已完成之间按事实自动切换：退货类看当前退货入库单收完或短收关单，退款类看有没有有效红冲单，退货退款两者都要 |
| `reason` | character varying | 售后原因（用户填写的原文） |
| `note` | character varying | 备注 |
| `currency` | character varying | 币种，取订单币种 |
| `taxes_included` | boolean | 订单单价是否含税（建单时快照）：TRUE 含税，退款金额不另加税 / FALSE 不含税，退款金额含行税分摊 |
| `refund_amount` | numeric | 退款合计：各行退款金额之和；仅退货为 0 |
| `return_location_id` | bigint | 退货仓库，location 主键；退货类必填，其他类型为空 |
| `return_location_name` | character varying | 退货仓库名称（快照） |
| `return_attempt` | integer | 退货入库单第几次生成：审批通过时置 1，当前那张被仓库取消后重新生成时加 1；没生成过为 0 |
| `return_reference_no` | character varying | 当前退货入库单的批次凭证号 = 售后单号-次数，审批通过时写定，建入库单按它幂等 |
| `inbound_order_id` | bigint | 当前退货入库单，inbound_order 主键；建单成功或按凭证号认领后写入 |
| `inbound_order_no` | character varying | 当前退货入库单号 |
| `inbound_status` | character varying | 当前退货入库单的主状态（同 inbound_order.status：PENDING / IN_TRANSIT / RECEIVING / RECEIVED / CLOSED_SHORT / CANCELLED），收货事件刷新 |
| `return_error` | text | 建退货入库单失败的原因（存消息键引用，按读取者语言翻译）；建成或认领成功后清空 |
| `submitted_at` | timestamp without time zone | 最近一次提交审批的时刻（UTC） |
| `submitted_by` | character varying | 最近一次提交审批的人 |
| `approved_at` | timestamp without time zone | 审批通过的时刻（UTC） |
| `approved_by` | character varying | 审批通过的人 |
| `last_reject_reason` | character varying | 最近一次驳回的原因，重新提交后清空；不为空的草稿在列表上标已驳回 |
| `completed_at` | timestamp without time zone | 完成时刻（UTC）；从已完成回到处理中时清空 |
| `cancelled_at` | timestamp without time zone | 取消时刻（UTC） |
| `cancel_reason` | character varying | 取消原因（用户填写的原文） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `credit_note_id` | bigint | 当前有效的红冲单，credit_note 主键：退款类审批通过后生成时写入，红冲单作废时清空；有值时售后单不能取消 |
| `credit_note_no` | character varying | 当前有效的红冲单号（快照），随 credit_note_id 一起写入、清空 |

## after_sales_order_line

售后明细：一行对应一个销售订单行，记售后数量（销售单位）和退款金额

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `after_sales_order_id` | bigint | 所属售后单，after_sales_order 主键 |
| `line_no` | integer | 行号，从 1 起 |
| `sales_order_item_id` | bigint | 销售订单行，sales_order_item 主键；同一张售后单里不重复 |
| `master_variant_id` | bigint | 订单行的商品，master_variant 主键（快照），订单行没认上商品时为空 |
| `sku` | character varying | SKU（订单行快照） |
| `product_name` | character varying | 品名（订单行快照） |
| `variant_name` | character varying | 规格名称（订单行快照） |
| `uom_code` | character varying | 下单单位（订单行快照）；订单行下单单位为空时是商品基准单位 |
| `quantity` | integer | 售后数量（销售单位），大于 0：退货类占可退货数量，已发货仅退款只说明退的是哪些货，未发货仅退款是退掉的没发件数 |
| `unit_price` | numeric | 订单行单价（快照，展示用）；未发货仅退款取发票行单价 |
| `ordered_quantity` | integer | 保存时订单行的下单数量（快照），已从订单删除的行是 0；退货退款提交、审批时和订单当前值比，变了说明订单改过，要重新保存 |
| `line_amount` | numeric | 保存时订单行的整行金额精确值（快照，未舍入）= 下单数量 × 单价 − 行折扣 − 订单优惠分摊 + 行税额（单价含税不加税）；提交、审批时和订单当前值比，变了说明订单改过价，要重新保存 |
| `refund_amount` | numeric | 这一行的退款金额：退货退款按数量算；已发货仅退款可以改，不超过可退金额；未发货仅退款按发票算好；仅退货为 0 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `tax_amount` | numeric | 保存时订单行的整行税额（快照），与整行金额 line_amount 一起保存；红冲单按「税额 ÷ 整行金额」的比例拆税 |

## after_sales_return_item

退回商品：退货类售后明细下面告诉仓库预收什么，一条对应退货入库单的一行；组套按冻结配方带组件、发过替代品的列出替代品，由人按实际退回确认

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `after_sales_order_id` | bigint | 所属售后单，after_sales_order 主键 |
| `after_sales_line_id` | bigint | 所属售后明细，after_sales_order_line 主键；同一明细里同一商品同一单位只有一条 |
| `item_role` | character varying | 角色：ORIGINAL 订单行商品 / COMPONENT 组套组件 / SUBSTITUTE 替代品 |
| `substituted_for_sku` | character varying | 替代品替代的原商品或组件 SKU（展示用）；不是替代品为空 |
| `master_variant_id` | bigint | 退回的商品，master_variant 主键 |
| `sku` | character varying | SKU（快照） |
| `product_name` | character varying | 品名（快照） |
| `variant_name` | character varying | 规格名称（快照） |
| `uom_code` | character varying | OMS 单位：普通行是下单单位（为空按基准单位），组件是配方单位，替代品按发货仓单位映射反查 |
| `quantity` | integer | 退回数量（OMS 单位），大于 0；退货入库单按这个数量原样下发，不换算 |
| `warehouse_sku` | character varying | 退货仓库里的仓库货号，审批时解析 |
| `external_item_id` | character varying | 退货仓库里的仓库商品档案 ID（location_item.external_item_id），审批时解析 |
| `warehouse_uom_code` | character varying | 退货仓库的仓库单位：OMS 单位在这个货号上映射到的仓库单位，审批时解析 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## after_sales_line_invoice

未发货仅退款的售后明细退在哪张发票的哪一行；同一明细开在几张发票上时从最后一张往前退，一张发票一条。其他售后类型没有

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `after_sales_order_id` | bigint | 所属售后单，after_sales_order 主键 |
| `after_sales_line_id` | bigint | 所属售后明细，after_sales_order_line 主键 |
| `invoice_id` | bigint | 退的是哪张发票，invoice 主键 |
| `invoice_no` | character varying | 发票号（快照） |
| `invoice_line_id` | bigint | 退的是发票的哪一行，invoice_line 主键 |
| `quantity` | integer | 在这一发票行上退几件（销售单位），大于 0 |
| `amount` | numeric | 在这一发票行上退多少钱：不含税单价的订单含税额；币种同售后单 |
| `tax_amount` | numeric | 退款金额里的税额，红冲单明细直接用它 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## sales_channel

销售渠道：sales 类插件的能力归属实体，一对一绑定 plugin_installation

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `name` | character varying | 渠道名称，由用户输入，例「我的 Shopify 美国店」 |
| `code` | character varying | 渠道编码，同一商户下唯一 |
| `status` | character varying | 渠道运营状态，由用户主动控制：ACTIVE 启用 / INACTIVE 停用 / MAINTENANCE 维护中 |
| `source_status` | character varying | 渠道来源状态，由系统自动控制：ACTIVE 关联插件健在 / DETACHED 关联插件已卸载 |
| `provider_app_installation_id` | bigint | 绑定的插件安装实例 id（plugin_installation.id），同一时刻最多 1 个，未绑定为 null |
| `supported_capabilities` | jsonb | 该 channel 支持的 OMS→插件 能力码列表（JSONB 数组），由插件 sync 时上报，例 ["sales.order.cancel.v1"] |
| `currency` | character varying | 渠道币种 ISO 4217 代码，例 USD JPY CNY |
| `time_zone` | character varying | 渠道时区 IANA 名，例 America/Los_Angeles |
| `default_locale` | character varying | 渠道默认语言 IETF BCP 47 标签，例 en-US |
| `order_no_prefix` | character varying | 订单号生成规则前缀，例 US- JP- |
| `external_id` | character varying | 插件方系统中的店铺主键 ID（字符串），用于幂等去重，例 shopify-store-12345 |
| `external_code` | character varying | 插件方系统中的店铺人读 handle |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `external_domain` | character varying | 渠道对外的店铺域名/host，供展示用；各渠道产出方语义不一（Shopify 为 primaryDomain 即顾客访问的售卖地址，Wix / Squarespace 为站点 host，BigCommerce / Shopline 为后台域名），会随商户换绑域名而变，不作为去重锚点 |
| `country_code` | character varying | 店铺注册国家 ISO-3166 alpha-2，例 US JP CN |
| `shop_owner` | character varying | 店主姓名（运营联系用） |
| `contact_email` | character varying | 店主邮箱（OMS 运营侧联系用） |
| `customer_email` | character varying | 客服邮箱（对消费者展示） |
| `weight_unit` | character varying | 重量单位原文，例 lb kg g oz KILOGRAMS；履约/包裹计算时按此换算 |
| `taxes_included` | boolean | 商品价格是否含税；NULL=未知 / TRUE=含税 / FALSE=不含税，三态 |
| `presentment_currencies` | jsonb | 多币种结算白名单 JSONB 数组，已去重并按字母序排序，例 ["EUR","JPY","USD"] |
| `default_uom_code` | character varying | 从渠道商品创建主数据时初始化的默认下单单位编码（读写两侧 trim + 大写归一化，空兜底 EA）。 |
| `fulfillment_writeback_enabled` | boolean | 履约回写开关：TRUE 开（默认）/ FALSE 关。关闭时该渠道的发货 created / tracking / cancelled 不回写渠道；      与 status=ACTIVE 共同构成履约回写双闸。重新开启或渠道由非 ACTIVE 激活时，异步补推曾被拦下的发货。 |
| `default_retailer_id` | bigint | 渠道默认零售商 retailer.id（逻辑外键）：业务上必填，只能改绑不能解绑，存量未补绑的渠道暂为空；订单导入时报文零售商对不上主数据就用它 |
| `inactive_source` | character varying | 停用来源：MANUAL 商户主动停用 / SYSTEM 系统判定渠道不可用（上游授权失效等）。 NULL 表示渠道可用，或存量数据未标注——读取侧一律当 MANUAL 处理，避免把商户手动停的渠道误自动激活。 只有 SYSTEM 停用的渠道才在插件回报恢复时自动激活，且禁止商户手动启用（须先重新授权） |
| `inactive_reason` | character varying | 渠道不可用原因码。与 inactive_source 是两个独立的轴：本列记「上游为什么不可用」（事实）， inactive_source 记「谁把 status 改成非 ACTIVE 的」（归属）——商户自己停用或维护中的渠道遇到 上游失效时只补记本列、不改归属。取值：AUTH_EXPIRED 令牌被撤销或过期 / SHOP_UNAVAILABLE 店铺已停用或欠费 / CREDENTIALS_INVALID 应用密钥失效 / ACCESS_DENIED 受保护数据未获批 / UNKNOWN 未归类的确定性失败。 由插件把自家上游错误映射到本枚举，OMS 不认识任何渠道的私有错误码。例：AUTH_EXPIRED |
| `inactive_detail` | character varying | 上游错误原文摘要，供商户区分同一原因码下的不同处置方式（如令牌被撤销 vs 店铺欠费）。 内容由插件负责、OMS 不做脱敏：OMS 无法对自由文本判断哪些是客户数据，契约上要求插件只传协议级文案、不传响应体，OMS 侧只做 512 字长度校验。例：Shopify HTTP 402 |
| `order_change_decision_mode` | character varying | 订单变更请求决定模式：MANUAL / AUTOMATIC，与自动履约独立 |
| `notify_customer_on_shipment` | boolean | 仓库发货后通知买家：TRUE 发货首次同步到渠道时要求渠道通知买家 / FALSE 不通知（默认）。更正运单、发货同步重新开启后补推的积压发货一律不通知；仅 supports_notify_customer 为 TRUE 的渠道可开启 |
| `external_target_key` | character varying | 插件安装内授权目标的不透明键，由插件生成；空表示单渠道模式，非空按安装和目标键隔离 |
| `buyer_data_retain_days` | integer | 买家个人信息保留天数：订单完结（sales_order.completed_at）满该天数后清除买家与收货人信息，并且不为该渠道的订单建客户档案；NULL 表示开关关闭，不清除、照常建档。取值 0 到 3650 |
| `buyer_data_retention_set_at` | timestamp without time zone | 商户在 OMS 设置买家个人信息保留开关的时刻（UTC）；NULL 表示商户没设置过，保留天数跟随渠道应用登记渠道时声明的默认值 |
| `supports_notify_customer` | boolean | 渠道能否按单控制发货后是否通知买家：TRUE 渠道接口有逐单通知参数，插件按发货载荷 notifyCustomer 执行，可开启 notify_customer_on_shipment / FALSE 不能（通知由渠道自己决定）。由渠道应用登记渠道时声明，未声明视作 FALSE |

## sales_channel_business_info

销售渠道工商地址副表：与 sales_channel 1:1 拆分的店铺注册地址/联系方式/经纬度，由同步店铺信息流程回填

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `channel_id` | bigint | 关联 sales_channel.id（软关联，不加 FK） |
| `business_address1` | character varying | 店铺注册地址行 1（不是发货地址） |
| `business_address2` | character varying | 店铺注册地址行 2（不是发货地址） |
| `business_city` | character varying | 城市 |
| `business_province` | character varying | 省/州全称，例 California |
| `business_province_code` | character varying | 省/州代码，例 CA NY |
| `business_zip` | character varying | 邮编 |
| `business_phone` | character varying | 店铺客服电话（注册地址附属，非订单收件人电话） |
| `business_latitude` | numeric | 注册地址纬度（−90~90），精度到小数点后 7 位 ≈ 1cm |
| `business_longitude` | numeric | 注册地址经度（−180~180），精度到小数点后 7 位 ≈ 1cm |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## sales_channel_fulfillment_rule

销售渠道履约准入规则启用配置：一行 = 一个 channel 启用的一条规则(含参数)

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `sales_channel_id` | bigint | 关联 sales_channel.id；软关联不加 FK，规则评估时一并校验存在性 |
| `rule_source` | character varying | 规则来源：BUILTIN OMS 内置规则 / PLUGIN 插件提供的规则 |
| `rule_code` | character varying | 规则代码；BUILTIN 取 @FulfillmentRule.code(如 FINANCIAL_STATUS / COUNTRY / CURRENCY / REQUIRES_SHIPPING / SOURCE_FULFILLED)，PLUGIN 取 plugin manifest 声明 |
| `plugin_installation_code` | character varying | 插件规则才有；BUILTIN 为 NULL；同商户多次安装同插件时区分启用归属 |
| `params` | jsonb | 规则参数 JSONB；BUILTIN 由 Java record 序列化保证 schema，PLUGIN 由插件契约定义；OMS 不验证插件规则的 params 结构 |
| `enabled` | boolean | 是否启用：FALSE 时即使存在也不参与评估 |
| `display_order` | integer | 前端展示顺序，越小越靠前；不影响评估顺序 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
