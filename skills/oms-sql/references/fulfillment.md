# 履约表结构参考

> 由 scripts/gen-ai-sql-skill.sh 从 information_schema 生成，勿手改。

字段说明含枚举取值。租户/商户/审计操作人/乐观锁版本列已隐去（tenant_id、merchant_id 系统自动注入，不要写进 SQL）。

## fulfillment_order

履约单主表：销售订单经履约评估或人工确认后生成的履约决策单，不是出库单 outbound_order；一张销售订单可有多张（按收货地址或交付批次拆分、取消后重建等）

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_no` | character varying | 履约单号，格式 FO-YYYYMMDD-NNNNN，同商户同日递增，例 FO-20260416-00001 |
| `type` | character varying | 履约类型：实际恒为 SALES（履约单都由销售订单派生）；枚举另含 RETURN 退货 / TRANSFER 调拨 / EXCHANGE 换货，当前不会产生。出库类型见 outbound_order.type |
| `status` | character varying | 履约状态：CREATED 创建计算中 / PENDING_RELEASE 已承诺待到期派发 / PENDING 待分仓 / IN_FULFILLMENT 履约中 / COMPLETED 已完成 / CANCELLED 已取消 |
| `sales_order_id` | bigint | 关联销售订单 sales_order.id；当前建单一定有值，早期调拨或 3PL 场景的存量单可能为空 |
| `sales_order_no` | character varying | 关联销售订单号（冗余方便查找） |
| `external_order_no` | character varying | 外部系统（WMS）的履约单号，插件接单后回写 |
| `purchase_order_no` | character varying | 客户采购单号（PO Number），快照自销售订单，可覆盖 |
| `ship_to_name` | character varying | 收件人姓名，快照自 SalesOrder.shipToName，可覆盖 |
| `ship_to_phone` | character varying | 收件人电话，快照自销售订单收货地址，例 5804218014 |
| `ship_to_country` | character varying | 收货国家或地区，快照自销售订单收货地址的原值，例 US；标准编码请用 ship_to_country_code |
| `ship_to_province` | character varying | 收货省州，快照自销售订单收货地址的原值，例 OK；标准编码请用 ship_to_province_code |
| `ship_to_city` | character varying | 收货城市，快照自销售订单收货地址，例 ADA |
| `ship_to_district` | character varying | 收货区县，快照自销售订单收货地址，可空 |
| `ship_to_street` | character varying | 收货街道地址第一行，快照自销售订单收货地址，例 1624 SANDY CREEK LANE；第二行见 ship_to_street2 |
| `ship_to_postal_code` | character varying | 收货邮编，快照自销售订单收货地址，例 74820 |
| `expected_ship_date` | timestamp without time zone | 预计发货时间，业务设定 |
| `remark` | character varying | 备注，纯文本：建单时取销售订单备注（超长截断），渠道自行发货导入的单写 Shipped by channel；随出库单下发给仓库 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `external_order_id` | character varying | 外部系统（WMS）的履约单主键 ID，插件接单后回写。与 external_order_no 成对存在（一个是 ID，一个是人类可读单号） |
| `exception_type` | character varying | 异常类型（机器可读分类码，用于筛选 / i18n）：UOM_MISSING 缺单位换算 / PRODUCT_MAPPING_MISSING 缺渠道商品映射 / BUNDLE_NOT_EXPLODED 组套未拆成组件 / WAREHOUSE_SKU_MISSING 商品在任何仓库都没建档 / RESERVE_FAILED 库存占用失败 / UNABLE_TO_ALLOCATE 寻仓失败 / OUTBOUND_SHORT_CLOSED 短装关闭 / OUTBOUND_LATE_SHIPMENT_AFTER_CLOSE 短关后仓库又发货 / OUTBOUND_WAREHOUSE_CANCELLED 仓库取消出库单 / OUTBOUND_MANUAL_CANCELLED 人工取消出库单 / OUTBOUND_WAREHOUSE_REDUCED 仓库减少出库数量 / OUTBOUND_WAREHOUSE_EXCEEDED 仓库出库数量超出订单 / MERGE_INVOLVED_MANUAL_REQUIRED 出库单已并入合并主单需人工处置 / OVER_FULFILLED_BY_EXTERNAL_IMPORT 外部导入超量 / OVER_FULFILLED_BY_FULFILLMENT_COVERAGE 改单超量 / OB_CANCEL_FAILED 出库取消失败 / ADDRESS_CHANGE_REBUILD_FAILED 改地址回退失败 / ADDRESS_CHANGE_OB_CANCEL_FAILED 改地址撤出库失败 / ADDRESS_CHANGE_BINDING_UNRESOLVED 绑定的收货地址已被删除 / SHIP_TO_MISSING 没有收货地址 / SHIP_TO_ADDRESS_INCOMPLETE 收货地址必填项缺失（exception_reason 列出缺哪几项） / SHIP_TO_CONTACT_MISSING 收件人姓名与公司名都为空 / SHIP_TO_NOT_LOCATABLE 地址无法定位 / DISPATCH_HELD 自动分仓整单无仓可发 / DISPATCH_PARTIAL 自动分仓部分缺货留账（DISPATCH_* 由分仓编排层维护，重扫全部落地后自动清除）；exception_flag=1 时写入，清除置 null |
| `exception_reason` | text | 异常原因明文（人读描述），exception_flag=1 时有值 |
| `accounting_code` | character varying | 会计编码，快照自销售订单扩展，用于分仓和履约下发判断 |
| `source_order_revision_id` | bigint | 该 FO 创建时基于的 SO 版本快照：sales_order_revision.id（雪花 ID）；为 NULL 表示创建当时 SO 还没有 revision 记录 |
| `last_so_diff_at` | timestamp without time zone | 上次基于 SO 触发自动 diff 时使用的 SO.update_time，幂等水位。listener 用 SO.update_time > last_so_diff_at 跳过重复事件。首次 diff 前为 NULL，不参与比较。 |
| `buyer_name` | character varying | 买家姓名，快照自 SalesOrder.buyerName，CONFIRMED 修改可同步覆盖 |
| `buyer_email` | character varying | 买家邮箱，快照自 SalesOrder.buyerEmail |
| `buyer_phone` | character varying | 买家电话，快照自 SalesOrder.buyerPhone |
| `origin_type` | character varying | 履约单来源：OMS_SYSTEM 系统生成 / OMS_MANUAL 手动创建 / EXTERNAL_IMPORT 外部平台导入 |
| `origin_app_installation_id` | bigint | 来源插件安装实例 id，外部平台导入时记录渠道插件安装实例 |
| `origin_external_id` | character varying | 来源外部履约 id，例如 Shopify Fulfillment ID 纯数字 |
| `origin_external_no` | character varying | 来源外部履约展示号，例如 #1057-F1 |
| `origin_raw_payload` | jsonb | 来源外部履约原始快照，用于排障追溯 |
| `exception_flag` | smallint | 是否有未清除的异常（正交旁状态）：0 否 / 1 是；异常事件置 1，恢复 / 离开异常清零，主状态不变 |
| `exception_at` | timestamp without time zone | 最近一次异常发生时间（UTC），exception_flag=1 时写入，清除置 null |
| `sales_channel_id` | bigint | 归属销售渠道 ID（软引用 sales_channel.id，不加 FK）。从 sales_order.sales_channel_id 冗余下来，      服务按渠道的履约统计 / 列表筛选 / 挂起数，避免 fulfillment_order → sales_order 二跳。 |
| `ship_to_address_external_id` | character varying | 本单收货地址在销售订单地址子表中的 external_id 绑定；NULL 表示按首条收货地址语义（存量单地址履约单） |
| `ship_to_country_code` | character varying | 收货地址国家编码快照（ISO alpha-2，如 US），分仓 zone 匹配直读本表不再回查销售订单 |
| `ship_to_province_code` | character varying | 收货地址省/州编码快照（ISO 3166-2 或裸缩写，如 CA），分仓 zone 匹配直读本表不再回查销售订单 |
| `ship_to_company` | character varying | 收货地址公司名快照，出库单创建直读本表不再回查销售订单地址子表 |
| `ship_to_email` | character varying | 收货地址邮箱快照，出库单创建直读本表不再回查销售订单地址子表 |
| `decision_evaluated_at` | timestamp without time zone | 产出本单的履约准入决策评估批次时间（UTC），与 fulfillment_eligibility_trace 按 sales_order_id 加评估时间关联；同一批次可产出多张履约单（按地址拆单）。NULL 表示非决策路径创建（如外部履约对账补量） |
| `ship_to_street2` | character varying | 收货街道地址第二行（公寓号 套房号等），快照自销售订单，与第一行分列不拼接 |
| `commitment_key` | character varying | 履约确认创建幂等键，由确认请求、请求内批次和收货地址稳定生成；原有履约单可空 |
| `release_at` | timestamp without time zone | 允许生成和下发出库单的时间（UTC）；PENDING_RELEASE 状态下空表示交期待定，永不自动派发 |
| `commitment_request_key` | character varying | 本销售订单内确认请求的稳定标识；同一请求创建的所有批次共用，历史或外部履约镜像可空 |
| `commitment_request_fingerprint` | character varying | 原始确认请求规范化内容的 SHA-256 摘要；批次改量或改期不覆盖，用于拒绝相同请求标识对应不同原始内容 |
| `commitment_batch_key` | character varying | 确认请求内的逻辑批次标识；同一批次按多地址拆出的履约单共享，历史或外部镜像可空 |
| `over_fulfillment_ack_qty` | integer | 运营已核对过的多发量（销售单位件数）：多发量不超过它时不再提醒多发货，超过才重新提醒；为空表示没核对过，按 0 算。渠道导入的多发按整张订单计，记在订单所有渠道镜像单上 |
| `over_fulfillment_ack_at` | timestamp without time zone | 最近一次核对多发货提醒的时间（UTC）；为空表示没核对过 |
| `over_fulfillment_ack_by` | character varying | 最近一次核对多发货提醒的操作人（运营账号）；为空表示没核对过 |
| `over_fulfillment_ack_note` | character varying | 核对多发货提醒时填写的备注，可空，例：多发的 1 件已和买家确认补收货款 |
| `buyer_data_purged_at` | timestamp without time zone | 随销售订单按渠道要求清除买家与收货人信息的时刻（UTC）；NULL 未清除 |

## fulfillment_order_line

履约单行：履约单 fulfillment_order 的商品行，sales_order_line_id 对应销售订单行 sales_order_item（组合品拆解时一行销售订单行可对应多行）

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `fulfillment_order_id` | bigint | 所属履约单 fulfillment_order.id |
| `sales_order_line_id` | bigint | 关联销售订单行 ID，追溯拆单来源 |
| `sku` | character varying | SKU 编码，快照自 SalesOrderItem.sku，可覆盖 |
| `product_name` | character varying | 商品名称，快照自 SalesOrderItem.productName，可覆盖 |
| `variant_name` | character varying | 规格名称，快照自 SalesOrderItem.variantName，可覆盖 |
| `quantity` | integer | 需求数量，创建时确定，不可变 |
| `reference_no` | character varying | 行参考号，WMS V2 映射为 LineNo，V3 映射为 poLineNo |
| `lot_no` | character varying | 批次号，批次管理场景使用 |
| `remark` | character varying | 行备注：通过履约单变更请求新增行时随请求写入，可空 |
| `extra_attributes` | text | 扩展属性，JSON 字符串，承载行项级定制字段（DTLMISC 等） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `master_variant_id` | bigint | OMS 主数据 master_variant.id（软引用，不加外键约束）。      创建出库单时从 sales_order_item.master_variant_id 快照而来；手动建单 / 调拨场景可空。      派单时按 (master_variant_id, location_id) 查 master_variant_location 解析仓库 SKU；      为空则直接用 sku 字面值回退。 |
| `source_bundle_variant_id` | bigint | 源 BUNDLE 的 master_variant.id（软引用，不加外键约束）。        NULL = 普通行（非套组 / BUNDLE 但 kit_pre_assembled=1 的 physical_kit 整发）；        非 NULL = 由 virtual_bundle 拆 BOM 产生的组件行，值是源 BUNDLE 的 variant id。      与 bom_version 必须同时 NULL 或同时非 NULL（DomainService 写入时校验）。      用于客服 / 报表反查"这条组件行属于哪个 BUNDLE 销售行"。 |
| `bom_version` | integer | 拆解时 bundle_bom.bom_version 的快照。        NULL = 不是 BOM 拆解行；        非 NULL = 创建出库单时固化的 BOM 版本号，BOM 后续改版不影响本行。 |
| `warehouse_sku` | character varying | 出库时按 (master_variant_id, location_id) 解析得到的仓库视角 SKU 快照。      NULL 表示未命中映射，Gateway 下发时回退到 line.sku 字面值。      落库后不随 master_variant_location 后续变更而漂移（历史快照语义）。 |
| `line_status` | character varying | 行级状态：ACTIVE 活跃（默认）/ CANCELLED 已取消（由 CANCEL_LINE 变更请求设置，不再参与履约） |
| `uom_code` | character varying | 履约单位编码。普通行：销售单行下单单位（ordered_uom_code）的快照；下单单位为空（按基础单位下的单）时记商品的基础单位编码，建行时没查到基础单位才记 EA，早先建的这类行一律是 EA。组套组件行：组套配方里给组件配的单位，早先没记配方单位的记组件的基础单位 |
| `required_qty` | integer | 总共要履约的数量（FO 创建时落库，不变）。防超量铁律 fulfilled_qty <= committed_qty <= required_qty 的上限 |
| `committed_qty` | integer | 已挂在未取消出库单里的数量（建/取消 OO 时累加/回退）。防超量校验：Σ(请求 qty) + committed_qty <= required_qty |
| `fulfilled_qty` | integer | 实际已发货数量（建/取消 Fulfillment 时累加/回退）。SO/FO/OO 状态推进依据此值 |
| `external_item_id` | character varying | 来源系统行项 ID（如 Shopify line_item id），建单时从 sales_order_item 快照，SO→FO 行级 diff 的稳定匹配键，可空 |
| `base_qty` | numeric | 库存基准数量快照：销售 UOM 按换算系数折算到库存基准单位（base）后的数量，承诺即占用与发货核销均以此为准。创建时落库即冻结，不随主数据 UOM 配置后续变更而漂移。销售单位无法换算（有下单单位但缺渠道 UOM 映射）时为空。 |
| `base_uom_code` | character varying | 库存基准单位编码快照，例 EA PCS，与 base_qty 配对落库；销售单位无法换算时为空。 |
| `source_sales_qty` | integer | 履约行承担的原销售单位数量，创建或明确调整批次时写入；组合品组件行保存同一份原销售数量，按履约单和销售行汇总只计一次，禁止按当前 BOM 反算 |
| `bundle_sets_per_sales_unit` | integer | 组套组件行的每销售单位套数。建批时从销售快照写入，调量不改。普通行和无快照的旧组件行为空 |
| `bundle_base_qty_per_set` | integer | 组套每套需要的本组件基准量。建批时从销售快照写入，调量不改。普通行和无快照的旧组件行为空 |
| `bundle_qty_per_set` | integer | 组套组件行每套需要几个本组件，按本行单位（组套配方里配的单位）计，例如配方 1 BOX 记 1、配方 3 EA 记 3。建批时从销售快照写入，调量不改。普通行为空；早先按基准单位拆出的组件行为空，按 bundle_base_qty_per_set 算 |

## fulfillment_order_line_promise

履约行承诺明细：确认订单时决定一条履约行由哪些商品、各多少来履约，一行是一份承担。库存需求预留按「履约行 × 实际商品」取这些明细的 base_qty 之和，有效和已关的都算（已关的份留着已执行的部分）；没有明细的履约行按整行由行上商品承担解释

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `fulfillment_order_id` | bigint | 所属履约单 fulfillment_order.id |
| `fulfillment_order_line_id` | bigint | 所属履约行 fulfillment_order_line.id |
| `revision` | integer | 修订号：首次承诺为 1，每次重新承诺加 1，例 2 |
| `kind` | character varying | 种类：PLAIN 行上商品、未核供应（不查库存直接由行上商品承担） / SUPPLIED 行上商品、有供应 / SHORT 行上商品、欠货 / SUBSTITUTE 替代商品 |
| `status` | character varying | 状态：OPEN 有效 / CLOSED 已关（重新承诺、短装关闭、取消时关掉没执行的部分，已执行的部分留在本份结清；之后出库单取消等退回的整单位重新打开这份，或另起一份有效的）。需求预留按两种状态合计，不能只算 OPEN |
| `master_variant_id` | bigint | 实际履约的商品 master_variant.id：行上商品或替代商品，例 5002 |
| `sku` | character varying | 实际履约商品的 SKU 快照，例 HALF-PACK-01 |
| `covered_qty` | integer | 本份承担的行上商品数量，按履约行的下单单位计，整数，例 3 |
| `qty` | integer | 实际商品数量，按本行 uom_code 计，整数。行上商品等于 covered_qty；替代商品等于 covered_qty × rule_ratio，例 6 |
| `uom_code` | character varying | 实际商品数量的单位编码：行上商品取履约行的下单单位，替代商品取规则里的替代商品单位，例 CS |
| `base_qty` | numeric | 实际商品的库存基准数量，就是进库存需求预留的量，例 72；行上商品的下单单位无法换算时为空，不占需求预留 |
| `base_uom_code` | character varying | 实际商品的库存基准单位编码，与 base_qty 配对，例 EA |
| `rule_id` | bigint | 替代规则 substitution_rule.id，只有 SUBSTITUTE 有值 |
| `rule_priority` | integer | 承诺时规则先后的快照，升序，只有 SUBSTITUTE 有值 |
| `rule_ratio` | integer | 承诺时倍率的快照：1 个行上商品下单单位 = 几个替代商品单位，正整数，只有 SUBSTITUTE 有值，例 2 |
| `rule_unit_base_qty` | numeric | 承诺时 1 个替代商品单位折多少实际商品基准量的快照，只有 SUBSTITUTE 有值，例 12 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `manual_covered_qty` | integer | 无出库单的人工发货分摊到本份的行上商品数量，按履约行的下单单位计，登记时固定、只增不减，例 2 |
| `manual_base_qty` | numeric | 人工发货分摊到本份的实际商品基准量，按冻结的倍率和单位折算：行上商品 = manual_covered_qty × 每下单单位基准量，替代商品 = manual_covered_qty × rule_ratio × rule_unit_base_qty；需求预留按它核销，例 48 |

## fulfillment_promise_log

履约承诺日志：每次承诺每条履约行一行，记触发方式、结果和输入快照（规则判断、各仓不合格原因、各商品全局余额）；决定本身看履约行承诺明细

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `fulfillment_order_id` | bigint | 所属履约单 fulfillment_order.id |
| `fulfillment_order_line_id` | bigint | 所属履约行 fulfillment_order_line.id |
| `trigger_type` | character varying | 触发方式：FIRST_PROMISE 首次承诺 / REPROMISE 重新承诺 / RELEASE_SWAP 放行时把替代份里能用原商品补上的部分换回原商品 / WHOLE_ORDER_RESCUE 整单同仓改用替代品 |
| `revision` | integer | 本次之后这条履约行的承诺修订号；失败时为空，例 2 |
| `result` | character varying | 结果：PROMISED 已写入新的承诺 / FAILED 失败、保留原承诺（首次承诺失败时履约单挂预留失败旗）。重新承诺算出的结果和原承诺相同时不写日志 |
| `trace` | jsonb | 输入与结果快照（JSON）：本行要承诺的量和单位、是否走快路径、结果（有供应、欠货、各份替代商品）、本行在各仓不合格的替代规则与原因、涉及商品的全局余额，失败时带原因 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## fulfillment

履约记录主表（业务事实层）：一次 APP 回写发货事件对应一条

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键（雪花 ID） |
| `fulfillment_order_id` | bigint | 所属履约单 ID；非履约来源发货已停止落台账，仅存量历史数据为 null |
| `outbound_order_id` | bigint | 所属出库单 ID；手动履约（无出库单）时为 null |
| `location_id` | bigint | 发货仓 ID；手动履约（不绑仓）时为 null |
| `provider_app_installation_id` | bigint | 回写来源 APP 安装实例 ID（用于幂等与排障） |
| `status` | character varying | SUCCESS（成功）/ CANCELLED（撤回） |
| `carrier_code` | character varying | 承运商代码，如 UPS / FEDEX |
| `carrier_name` | character varying | 承运商名称 |
| `tracking_number` | character varying | 主运单号，与 tracking_numbers 第一个号码相同，供只认一个号的读取方使用 |
| `tracking_url` | character varying | 物流追踪 URL |
| `external_fulfillment_id` | character varying | APP 侧发货单外部 ID（用作幂等 key） |
| `shipped_at` | timestamp without time zone | 发货时间 |
| `cancelled_at` | timestamp without time zone | 撤回时间 |
| `cancel_reason` | character varying | 撤回原因 |
| `remark` | character varying | 备注 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `channel_fulfillment_id` | character varying | 渠道侧 fulfillment 标识（如 Shopify Fulfillment ID 纯数字），渠道插件回写；区别于 external_fulfillment_id（仓库侧发货单号） |
| `channel_sync_status` | character varying | 渠道同步结果：NOT_SYNCED（默认未回报）/ SUCCESS（渠道已建成）/ FAILED（渠道拒绝或技术失败）；与 status（仓库侧发货事实）正交 |
| `channel_sync_error` | character varying | 渠道同步失败原因文本（FAILED 时填，SUCCESS / NOT_SYNCED 时为空） |
| `channel_synced_at` | timestamp without time zone | 最近一次收到渠道同步回报的时间（SUCCESS / FAILED 均更新） |
| `source_type` | character varying | 履约台账来源：OMS_OUTBOUND OMS 出库回写 / OMS_MANUAL 手动履约 / EXTERNAL_IMPORT 外部导入履约 |
| `channel_sync_error_code` | character varying | 渠道同步结构化原因码（与 channel_sync_error 原文并存；前端按码查 i18n 说法）。FAILED 时：CHANNEL_ALREADY_FULFILLED 渠道那边已发货 / CHANNEL_PARTIAL_UNMATCHED 发货商品与渠道订单对不上 / CHANNEL_REJECTED 渠道拒收 / CHANNEL_NOT_DELIVERED 多次重试后通知仍未送达渠道应用 / CHANNEL_REPORT_MISMATCH 报给渠道的数量和实际发货对不上且无法自动更正，待运营核对渠道后点重新同步清除；IGNORED 时（OMS 判定不回写渠道）：BUNDLE_SET_INCOMPLETE 组套组件还没凑满新的一套 / CHANNEL_DEMAND_MET 渠道要的数量此前已发齐 / SALES_ORDER_CANCELLED 订单已取消；插件回报的 IGNORED 不带码 |
| `oms_carrier_id` | bigint | 归一后的 OMS 主承运商 carrier.id(逻辑外键,可空);仓库回报承运商入站归一后写入,供出站回报渠道读取 |
| `content_revision` | integer | 发货内容修订号；0 为首次记录，每次实际更正递增，与乐观锁版本独立 |
| `source_mirror_quantities` | jsonb | 最近渠道履约明细快照中确认属于本记录历次镜像的销售订单行数量，用于排除重述前旧镜像覆盖 |
| `merged_channel_fulfillments` | jsonb | 按运单号并入本台账的渠道发货（渠道上人工补建、不是 OMS 推送的）：渠道发货 ID → 并入时的内容修订号，例 {"5512345678": 0}；没有并入过为空 |
| `channel_reported_quantities` | jsonb | 最近一次报给渠道的发货数量（渠道口径）：渠道订单行标识到数量的映射，缺渠道订单行标识的行用「sku:」加货号作键，例 {"gid://shopify/LineItem/1001": 2}；空对象表示报的是零（组套未凑满一套等）；空值表示没有记录（历史数据，或渠道上已有这批货未推送） |
| `channel_reported_revision` | integer | channel_reported_quantities 对应的内容修订号；小于 content_revision 表示当前修订还没报给渠道；空值同 channel_reported_quantities |
| `tracking_numbers` | jsonb | 这票发货的全部运单号，JSON 字符串数组，第一个就是 tracking_number；空数组表示没有运单号；为空表示还没写过这一列的历史记录，按 tracking_number 读 |

## fulfillment_line

履约明细表：一次履约可跨多条 FO line 与多条 OO line

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `fulfillment_id` | bigint | 所属履约记录 ID |
| `fulfillment_order_id` | bigint | 所属履约单 ID（冗余便于查询）；非履约来源发货已停止落台账，仅存量历史数据为 null |
| `fulfillment_order_line_id` | bigint | 关联履约单行 ID（决定 FOL.fulfilled_qty 累加目标）；非履约单派生的出库单回写时为 null，此时不累加 FOL |
| `outbound_order_id` | bigint | 所属出库单 ID；手动履约时为 null |
| `outbound_order_line_id` | bigint | 关联出库单行 ID；手动履约时为 null |
| `master_variant_id` | bigint | OMS 主数据 master_variant.id（软引用，冗余） |
| `sku` | character varying | SKU（冗余便于查询） |
| `quantity` | integer | 本次发货数量 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## fulfillment_shipment_revision

发货履约修订快照与历次渠道镜像标识

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `fulfillment_id` | bigint | 所属 OMS 履约记录 |
| `revision` | integer | 履约内容修订号，0 为首次记录 |
| `source_id` | bigint | 触发修订的有效出库发货凭证 ID，移除来源组时可空 |
| `snapshot` | jsonb | 修订时的完整履约头与销售量明细快照，键为 fulfillment 和 lines |
| `external_id` | character varying | 本修订对应的渠道发货标识，尚未回执时为空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## fulfillment_order_change_request

履约单变更请求：FO 层所有变更动作的统一审计与状态机入口

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `fulfillment_order_id` | bigint | 关联履约单 id；仅 CREATE 类型(FO 还没建)允许为 NULL |
| `sales_order_id` | bigint | 关联销售订单 id |
| `sales_order_revision_id` | bigint | 触发时 SO 第 N 版的 sales_order_revision.id 雪花；UI 人工触发可为 NULL |
| `change_type` | character varying | 变更类型：CREATE 新建 / UPDATE_ADDRESS 改地址 / UPDATE_NOTE 改备注 / CANCEL_ORDER 取消整单 / CANCEL_OUTBOUND 取消既有出库执行（销售变更的前置步骤，不取消履约单承诺） / CANCEL_LINE 取消行 / UPDATE_LINE_QTY 改行数量 / ADD_LINE 加行 |
| `change_reason_code` | character varying | 业务原因码：SOURCE_ORDER_CREATED 来源订单创建 / SOURCE_ORDER_CANCELLED 来源订单取消 / SOURCE_ADDRESS_UPDATED 来源地址变更 / SOURCE_LINE_QTY_UPDATED / SOURCE_LINE_ADDED / SOURCE_LINE_CANCELLED / MANUAL_TRIGGER 人工触发 / FO_FOLLOW_SO_CANCEL 跟随 SO 取消 |
| `requested_change_json` | jsonb | 具体要改成啥（结构按 change_type 而定）；UPDATE_ADDRESS 含完整 shipTo 字段；CANCEL_LINE 含 fulfillment_order_line_id；UPDATE_LINE_QTY 含 line_id + new_quantity 等 |
| `status` | character varying | 请求状态：PENDING 待处理 / PROCESSING 外部请求已发出，等待执行结果 / APPLIED 已应用 / REJECTED 被拒绝 / MANUAL_REQUIRED 需运营手工处理 / FAILED 系统异常 |
| `apply_strategy` | character varying | 评估后采取的策略：LOCAL_APPLY 本地直接改 / FORWARD_MANUAL 转人工 / REJECT 拒绝；策略一旦写入不再变化，status 后续流转独立 |
| `rejected_code` | character varying | 拒绝原因码：FO_ALREADY_SHIPPED FO 已发货不可逆 / FO_ALREADY_TERMINATED FO 已终态 / LINE_ALREADY_EXISTS 待加行已存在 / QTY_BELOW_SHIPPED 新数量低于已发货 / LINE_NOT_FOUND 目标行不存在 / FO_NOT_FOUND FO 不存在 |
| `rejected_reason` | character varying | 拒绝原因人读描述 |
| `fo_status_when_evaluated` | character varying | 评估当时 FO 的 status，审计用：取值参考 FulfillmentOrderStatusEnum |
| `applied_at` | timestamp without time zone | 变更成功 apply 到 FO 的时间（UTC）；MANUAL_REQUIRED 路径在被标为已手动处理后才填 |
| `resolved_at` | timestamp without time zone | 处理项收口时间（UTC）：MANUAL_REQUIRED 标为已手动处理，或改单处理项照原样放行 / 按实发落实 / 改为拒绝 / 已线下处理 |
| `resolved_by` | character varying | 收口操作人：运营账号，系统自动收口时为 system |
| `resolved_remark` | character varying | 收口说明：运营标为已处理时填写的说明，改为拒绝的原因，或已线下处理的说明 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `sales_order_change_id` | bigint | 所属统一销售变更标识 |
| `sales_order_change_item_id` | bigint | 所属销售变更业务项标识 |
| `evaluation_revision` | bigint | 执行所依据的销售变更评估版本 |
| `demand_revision` | bigint | 执行所依据的销售需求版本 |
| `outbound_order_id` | bigint | 本次效果对应的出库单 |
| `effect_key` | character varying | 稳定外部效果幂等键，重试保持不变 |
| `target_digest` | character varying | 执行目标摘要 |
| `execution_released_at` | timestamp without time zone | 销售最新目标落实后解除派仓守卫的 UTC 时刻 |
| `resolution_type` | character varying | 收口方式。销售订单变更产生的处理项：RELEASED_AS_IS 照原样放行（仓库按原内容继续发货）/ SETTLED_BY_SHIPMENT 按仓库实发落实 / RELEASED_BY_REJECTION 客户请求改为拒绝后放行 / RESOLVED_BY_CURRENT_DEMAND 最新需求与仓库执行一致，旧撤单不再需要 / RESOLVED_OFFLINE 变更已线下处理，还没发给仓库的撤单不再发出。整单取消的取消意图：仓库发完或短装关闭后由系统按实发收尾时记 SETTLED_BY_SHIPMENT，运营选「照常发货」不记；为空表示未收口，或按撤单成功收口，或运营选了照常发货（后者有 resolved_at） |
| `release_target` | jsonb | 照原样放行时这批货按变更目标本该发的数量：键为销售订单行 ID，值为销售单位数量，例 {"2001": 1}；仓库实发超过它时提醒多发货。为空表示不做多发货检测 |

## fulfillment_eligibility_trace

履约准入决策评估轨迹：每次评估按规则数写多行(rule_*) + 整体写一行(OVERALL_*)

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `sales_order_id` | bigint | 被评估的销售订单 id |
| `sales_channel_id` | bigint | 评估时的销售渠道 id；无 channel(手动建单)为 NULL |
| `trace_type` | character varying | 轨迹类型：OVERALL_PASSED 整体通过 / OVERALL_HELD 整体被拦 / RULE_PASSED 单规则通过 / RULE_FAILED 单规则失败 |
| `rule_source` | character varying | 单规则轨迹的规则来源：BUILTIN / PLUGIN；OVERALL_* 类型为 NULL |
| `rule_code` | character varying | 单规则轨迹的规则代码；OVERALL_* 类型为 NULL |
| `passed` | boolean | 规则评估结果：TRUE 通过 / FALSE 不通过；OVERALL_* 类型可用作整体结果 |
| `reason_code` | character varying | 不通过的原因码；通过时为 NULL |
| `reason_message` | character varying | 人类可读的不通过描述；通过时为 NULL |
| `detail_json` | jsonb | 结构化补充信息(JSONB)：规则参数快照 / 行级评估细节 / 插件元信息 等 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `fulfillment_order_id` | bigint | 关联的履约单 ID；决策评估时为 NULL，建单成功后由应用层回写（HELD 时永久 NULL） |

## label_method_rule

面单规则：商户级有序列表，按 display_order 首条命中决定出库单的面单方式，全部不命中按仓库出面单

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `name` | character varying | 规则名称，同一商户内唯一 |
| `display_order` | integer | 优先级，升序，值越小越先匹配 |
| `enabled` | smallint | 是否启用：1 启用 / 0 停用 |
| `apply_when` | jsonb | 条件数组，全部满足才命中，空数组表示全部订单。元素形如 {"field":"SALES_CHANNEL","op":"IN","values":["1930000000000101"]}。field 取值：SALES_CHANNEL 店铺 / CHANNEL_TYPE 渠道类型（插件编码）/ ORDER_TAG 订单标签 / SHIP_TO_COUNTRY 收货国家代码 / SHIP_TO_STATE 收货州省代码 / SHIP_TO_POSTAL_CODE 收货邮编 / ORDER_AMOUNT 订单金额（须带 currency，币种不同不命中）/ SHIP_METHOD OMS 运输方式 / CHANNEL_SHIP_METHOD 渠道原始运输方式 / CARRIER OMS 承运商 id / BUYER_DELIVERY_SERVICE 买家所选运输档位（OMS 运输档位 id）/ LOCATION 发货仓 id / PACKAGE_WEIGHT 包裹重量（须带 unit：LB / OZ / KG / G；按商品重量计算，不含空箱）/ 以 source. 开头的渠道原始字段（订单级 sourceFacts）。op 取值：EQ 等于 / NE 不等于 / IN 属于 / NOT_IN 不属于 / CONTAINS 包含 / STARTS_WITH 开头是（只用于收货邮编）/ IS_NULL 为空 / IS_NOT_NULL 不为空 / GTE 大于等于 / LTE 小于等于（后两种只用于订单金额与包裹重量） |
| `label_method` | character varying | 面单方式：WAREHOUSE 仓库出面单 / CHANNEL 渠道面单（系统自动在销售渠道买）/ LOGISTICS OMS 物流购买（系统经物流连接询价后自动买）/ MANUAL 手动（由人决定上传、买渠道、买 OMS 或交仓库）；代码规则每张单由代码决定，为空 |
| `label_params` | jsonb | 面单参数，仓库出面单为空，例：{"boxLength":12,"boxWidth":8,"boxHeight":4,"dimensionUnit":"IN","boxWeight":0.3,"weightUnit":"LB","carrierCode":null,"serviceCode":null,"logistics":{"shippingAccountIds":[],"carrierIds":[101],"deliveryServiceIds":[],"followBuyerDeliveryService":false,"sort":"PRICE","signatureType":"NONE","maxAmount":15,"maxAmountCurrency":"USD"},"onFailure":"MANUAL"}。默认箱长宽高与尺寸单位（IN / CM）、空箱重量与重量单位（LB / OZ / KG / G）成组填写或都不填；carrierCode / serviceCode 只用于渠道面单，成对填写或都不填，不填由渠道选择；logistics 只用于 OMS 物流购买：发货账户、OMS 承运商、OMS 运输档位、跟随买家所选档位四项过滤可叠加，sort 为 PRICE 价格优先或 TRANSIT_TIME 时效优先，signatureType 为 NONE 无需签名 / SIGNATURE 签名 / ADULT_SIGNATURE 成人签名，maxAmount 与 maxAmountCurrency 成对；onFailure 只用于渠道面单与 OMS 物流购买，自动获取没成时 MANUAL 转人工 / WAREHOUSE 交给仓库出面单 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `automation_rule_id` | bigint | 代码规则对应的自动化规则（automation_rule.id）：命不命中、面单方式和面单参数由代码返回，apply_when、label_method、label_params 是空的，名称和启停跟着自动化规则走；页面上配的规则为空 |

## label_method_log

面单日志：每次面单规则求值一行，记命中的规则、逐条规则的判断过程与当时的订单信息，保留九十天

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 日志主键，每次求值独立分配 |
| `trigger_type` | character varying | 求值时机：CREATE 分仓建出库单 / REASSIGN 换仓建新出库单 / RETRY 商户重试等面单时按最新规则重新匹配 |
| `outbound_order_id` | bigint | 求值的出库单 outbound_order.id |
| `outbound_order_no` | character varying | 出库单号快照 |
| `sales_order_id` | bigint | 来源销售订单 sales_order.id，非销售出库为空 |
| `sales_order_no` | character varying | 来源销售订单号快照 |
| `external_code` | character varying | 来源销售订单的渠道单号快照，如 Shopify 的 #1001 |
| `location_id` | bigint | 发货仓 location.id，即这张出库单分到的仓库 |
| `label_method` | character varying | 求出的面单方式：WAREHOUSE 仓库出面单 / CHANNEL 渠道面单 / LOGISTICS OMS 物流购买 / MANUAL 手动；都不命中为 WAREHOUSE |
| `rule_id` | bigint | 命中的面单规则 label_method_rule.id（逻辑外键）；都不命中为空 |
| `rule_name` | character varying | 命中规则的名称快照，之后规则改名不影响；都不命中为空 |
| `label_params` | jsonb | 命中规则的面单参数快照，结构同 outbound_order.label_params；都不命中或规则不带参数为空 |
| `facts` | jsonb | 参与判断的订单信息快照，例：{"salesChannelId":11,"channelType":"shopify","orderTags":["vip"],"shipToCountryCode":"US","shipToStateCode":"US-HI","shipToPostalCode":"96813","orderAmount":120.50,"currency":"USD","shipMethod":"SP","channelShipMethod":"standard","carrierId":33,"buyerDeliveryServiceId":101,"locationId":3001,"packageWeightGrams":907.18,"sourceFacts":{"source.shopify.order.source_name":"web"}}。包裹重量按商品主数据算、单位克、不含空箱，有商品缺重量为空；渠道原始字段只含启用规则的条件引用到的 |
| `rule_checks` | jsonb | 启用规则逐条的判断结果，按优先级，停用的规则不列；重试时商户没有启用的规则为空数组。例：[{"ruleId":1,"ruleName":"加拿大走仓库","position":1,"automationRuleId":null,"labelMethod":"WAREHOUSE","outcome":"NOT_MATCHED","conditions":[{"field":"SHIP_TO_COUNTRY","op":"EQ","values":["CA"],"currency":null,"unit":null,"matched":false}]}]。outcome：MATCHED 命中 / NOT_MATCHED 未命中 / SKIPPED 前面已命中、未参与；position 为判断当时这条规则在规则页上的序号，从 1 起，停用的规则也占位；matched 为该条件是否满足，未参与的规则为空；automationRuleId 为代码规则对应的自动化规则，页面上配的规则为空；代码规则由代码判断，conditions 为空数组，labelMethod 命中时是代码返回的方式，没命中、未参与时为空 |
| `previous_plan` | jsonb | 重新匹配前出库单上的面单方式快照，例：{"method":"MANUAL","ruleId":2,"ruleName":"大件手动","params":null}；仅 RETRY 有值 |
| `plan_changed` | smallint | 重新匹配出的面单方式、命中规则或参数与原来不同、已写回出库单：1 有变 / 0 没变；仅 RETRY 有值 |
| `operator` | character varying | 触发求值的操作人：用户 id，自动分仓等后台任务为 system |
| `evaluated_at` | timestamp without time zone | 求值时刻（UTC） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
