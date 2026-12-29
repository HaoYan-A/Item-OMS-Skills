# 库存表结构参考

> 由 scripts/gen-ai-sql-skill.sh 从 information_schema 生成，勿手改。

字段说明含枚举取值。租户/商户/审计操作人/乐观锁版本列已隐去（tenant_id、merchant_id 系统自动注入，不要写进 SQL）。

## location_item

仓库 item 主数据 (插件 mapping 后推送进来, OMS 自己的抽象层)

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `source_app_installation_id` | character varying | 来源仓库插件安装实例编码，例 inst_item-wms_a1b2c3d4；与所属仓库的 location.provider_app_installation_id 相等 |
| `external_item_id` | character varying | 插件来源系统的 item ID, 例 ITEM-10000732 |
| `external_item_code` | character varying | 插件来源系统的 item code (= warehouseSku 文本) |
| `location_ids` | ARRAY | 此 item 出现在哪些 location.id (BIGINT[]), 由插件端 facility 关联后推送 |
| `name` | character varying | 商品名称（仓库系统里的展示名） |
| `status` | character varying | 仓库系统回报的商品状态原值，常见 ACTIVE / INACTIVE / ORDER_ONLY / ARCHIVED / DRAFT / PENDING，各仓库系统取值不同；只用于展示与排障，是否可用看 available |
| `available` | boolean | 仓库商品是否可用：TRUE 可用 / FALSE 不可用。插件明确给出时直接采用，未给出时按 status 推断（ACTIVE、ORDER_ONLY 为可用，其余为不可用） |
| `base_uom_code` | character varying | 仓库基准单位编码（Code，权威；等同 uom_options 中 isBaseUom 项的 uomCode） |
| `base_uom_name` | character varying | 基本单位展示名，例 EA、Each |
| `uom_options` | jsonb | 可选 UOM 列表 JSONB，结构 [{uomCode, name, baseQty, isBaseUom, isDefaultUom}]（uomCode=单位编码 Code，name=展示名 Name） |
| `weight` | numeric | 重量，单位见 weight_uom |
| `weight_uom` | character varying | 重量单位，例 KG、LB |
| `length` | numeric | 长，单位见 dimension_uom |
| `width` | numeric | 宽，单位见 dimension_uom |
| `height` | numeric | 高，单位见 dimension_uom |
| `dimension_uom` | character varying | 长宽高单位，例 CM、IN |
| `barcode` | character varying | 商品条码（仓库系统自定义码，区别于 ean_code 和 upc_code），可空 |
| `image_url` | character varying | 商品主图地址 |
| `ean_code` | character varying | EAN 条码，可空 |
| `upc_code` | character varying | UPC 条码，可空 |
| `raw_payload` | text | 插件推送时原始 payload (排障用) |
| `external_updated_time` | timestamp without time zone | 仓库系统里该商品的最后更新时间（UTC），用作增量同步水位 |
| `last_sync_run_id` | bigint | 最近一次同步所属的批次 ID |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `description` | character varying | 仓库商品描述，原样取自仓库系统，可空；从仓库导入建档时写入 SKU 描述 |

## location_item_inventory

业务库存聚合视图 (按 location × external_item_id 维度), 数量统一为 base UOM

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `location_id` | bigint | OMS location.id, 主键维度之一 |
| `external_item_id` | character varying | 仓库系统的商品编号，与 location_id 一起确定一行，对应同一仓库连接下的 location_item.external_item_id（连接条件：location_item.source_app_installation_id 等于该仓库 location.provider_app_installation_id）。换成我方商品查 master_variant_location（location_id 相同）：映射行带 external_item_id 时按它与本列相等匹配；不带时是手工映射，按 warehouse_sku 等于 location_item.external_item_code 匹配。本列不是仓库货号，不能直接与 warehouse_sku 比较 |
| `on_hand` | numeric | 在仓总量（基本单位 base UOM），不含已发出；等于 available + wms_reserved + oms_allocated + damaged + hold |
| `available` | numeric | 可用量物化列（base UOM），固定窄口径：on_hand - wms_reserved - oms_allocated - damaged - hold，过占时为负不钳零。注意这不一定等于业务展示与分仓派单看到的可用量——那个按商户在 inventory_availability_rule 配置的口径读时求值（默认配置下两者相等，商户勾选把 damaged / hold 计入可用后本列会更小）。本列的职责有二：一是可用量变化事件的 delta 源（过账前后两次取本列相减，差值非零才推送渠道；前后值只在内存里参与算差，没有落库的前后值列）；二是对账基准，各分量桶被 inventory_ledger_entry 的 qty_delta 累加校验，发现漂移由对账任务改写本列。要业务口径的可用量请按 inventory_availability_rule 的 bucket_terms 对各分量桶带符号求和 |
| `damaged` | numeric | 残次量（基本单位 base UOM）：仓库库存里类型为 DAMAGE 的数量 |
| `hold` | numeric | 冻结量（基本单位 base UOM）：仓库库存里状态为 HOLD 的数量 |
| `last_synced_at` | timestamp without time zone | 本行最近一次被聚合刷新的时间（UTC） |
| `last_sync_run_id` | bigint | 本行最近一次参与聚合时所属的同步批次 ID，对应 plugin_inventory.sync_run_id |
| `source_app_installation_id` | character varying | 数据来源仓库插件安装实例编码，例 inst_item-wms_a1b2c3d4 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `wms_reserved` | numeric | WMS 报告的物理占用（base UOM）：plugin_inventory 里 status 属于 ALLOCATED PICKED PACKED LOADED 且 type=GOOD 的累加 |
| `oms_allocated` | numeric | OMS 派生占用量（base UOM）。全类型开放出库单（下发 / 手工 / 原生镜像）认领贡献之和，由收敛引擎按 max(ordered − shipped − picked, 0) 派生维护。 |
| `in_transit` | numeric | 预计入库在途（base UOM）：开放入库单 Σ max(预计量−实收量,0)，入库单事件收敛维护；不参与 available 物化公式，计入可售由 SELLABLE 口径的 IN_TRANSIT 加项决定 |

## inventory_availability_rule

库存口径规则：merchant 级可配置的库存量公式（带符号桶组合明细），履约与展示链路按此读时求值

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `aperture` | character varying | 口径代码：AVAILABLE 可用库存（履约域：分仓 / 派单闸门 / 缺货异常旗）/ SELLABLE 可售库存（渠道域：库存同步与 ATP 推送基数） |
| `bucket_terms` | jsonb | 公式明细行数组，元素形如 {"bucket":"ON_HAND","sign":"ADD"}。bucket 取值对齐 InventoryBucket 枚举（ON_HAND 在仓总量 / WMS_RESERVED 仓库物理占用 / OMS_ALLOCATED OMS 虚拟预占 / DAMAGED 残次 / HOLD 冻结暂存 / DEMAND_RESERVED 承诺预留 / IN_TRANSIT 预计入库在途），sign 取值 ADD 加项 / SUBTRACT 减项。底座三行（ON_HAND 加、WMS_RESERVED 减、OMS_ALLOCATED 减）必须存在且方向固定。可选行分两类，缺席语义相反：减项 DAMAGED / HOLD 缺席即该桶不再扣减（计入口径值），加项 IN_TRANSIT 缺席即在途不计入（默认）。AVAILABLE 可选 DAMAGED / HOLD / IN_TRANSIT，SELLABLE 额外允许 DEMAND_RESERVED（不落仓，逐仓求和后在 masterVariant 全局扣一次）。开了 IN_TRANSIT 加项时口径值可大于 on_hand（在途货未到仓）。校验由 InventoryAvailabilityRuleDomainService 收口 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `channel_installation_code` | character varying | 渠道覆写维度：NULL 表示 merchant 默认行；非 NULL 为该渠道 installation code 的覆写行（仅 SELLABLE 口径允许渠道覆写，AVAILABLE 严格 merchant 单份） |
| `scope_location_ids` | jsonb | 仓库范围：参与该渠道可售汇总的仓库 id（location.id）字符串数组，形如 ["7300000000000000001","7300000000000000002"]。NULL 表示全部可售仓（默认，现状语义）；仅 SELLABLE 口径的渠道覆写行允许非 NULL；求值时与仓库 sellable_enabled 开关取交集，范围只做过滤、与公式（bucket_terms）正交 |

## inventory_ledger_entry

库存分录（append-only 不可变）。只 INSERT，永不 UPDATE 或 DELETE。余额永远 = Σ 分录，可全量重建 可对账。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `document_id` | bigint | 所属单据 inventory_document.id |
| `location_id` | bigint | OMS location.id |
| `external_item_id` | character varying | 仓库系统的商品编号，例 ITEM-10079941；与 location_id 一起对应 location_item_inventory 的一行。不是仓库货号 warehouse_sku |
| `bucket` | character varying | 余额桶：ON_HAND 物理在库总量 / WMS_RESERVED WMS 物理占用 / OMS_ALLOCATED OMS 虚拟预占 / DAMAGED 残次 / HOLD 冻结 / DEMAND_RESERVED 需求预留（承诺即占用，按 SKU 全局记账，不落在具体仓库商品上） / IN_TRANSIT 预计入库在途 / WMS_DIRECT_UNPICKED 已停用，仅历史分录（仓库直建单未拣占用，现已并入 OMS_ALLOCATED） |
| `qty_delta` | numeric | 本桶变更量（base UOM，DECIMAL 可正可负）。校正分录 = 目标绝对值 − 当前账面 |
| `reason` | character varying | 分录原因：OPENING_BALANCE 期初 / RECEIPT 入库 / ISSUE 出库 / STOCKTAKE_CORRECTION 盘点校正 / ALLOCATE 占用 / CONSUME 销账 / RELEASE 释放 / EXPIRE 超时释放 |
| `posted_at` | timestamp without time zone | 过账时间，按 UTC 存储 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `external_order_no` | character varying | 归因到的三方来源单号（如仓库出库单 DN-4021940007），仅 WMS_RESERVED 桶按单分录填。存原文不判归属，读取时按 outbound_order.external_code 反查解释。NULL = 无单号分录（其他桶 / 无单号残差 / 存量） |

## inventory_daily_snapshot

每日库存快照明细：每个（仓库，仓库商品）在快照日 24 点（美国洛杉矶时区）的各桶余额与当日需求类出库量。各桶与出库量都为 0 的组合不落行，缺行即全 0；整日重算时整日替换

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `snapshot_date` | date | 快照日，美国洛杉矶时区的日历日（不是 UTC）；余额取该日 24 点即次日 0 点的值 |
| `location_id` | bigint | OMS 仓库 location.id |
| `external_item_id` | character varying | 仓库侧商品主键（与 location_item_inventory.external_item_id 同口径），例 ITEM-10079941 |
| `on_hand` | numeric | 日终在仓（基准单位），同 location_item_inventory.on_hand |
| `wms_reserved` | numeric | 日终仓库占用（基准单位），同 location_item_inventory.wms_reserved |
| `oms_allocated` | numeric | 日终平台预占（基准单位），同 location_item_inventory.oms_allocated |
| `damaged` | numeric | 日终残次（基准单位），同 location_item_inventory.damaged |
| `hold` | numeric | 日终冻结（基准单位），同 location_item_inventory.hold |
| `in_transit` | numeric | 日终在途（基准单位），同 location_item_inventory.in_transit |
| `shipped_qty` | numeric | 当日需求类出库已发量（基准单位）：按出库单实际发货时间落在快照日（洛杉矶时区）的销售出库与其他出库，不含调拨出库与采购退货出库 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## inventory_daily_summary

每日库存快照按商户汇总：每个商户每个快照日一行，供趋势、环比、周转天数与断货天数读取；有这一行即表示该日快照已算完

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `snapshot_date` | date | 快照日，美国洛杉矶时区的日历日（不是 UTC） |
| `on_hand` | numeric | 日终在仓合计（基准单位，跨商品相加只表示量级），只计未断开的仓 |
| `wms_reserved` | numeric | 日终仓库占用合计（基准单位） |
| `oms_allocated` | numeric | 日终平台预占合计（基准单位） |
| `damaged` | numeric | 日终残次合计（基准单位） |
| `hold` | numeric | 日终冻结合计（基准单位） |
| `in_transit` | numeric | 日终在途合计（基准单位） |
| `shipped_qty` | numeric | 当日需求类出库已发量合计（基准单位），口径同 inventory_daily_snapshot.shipped_qty |
| `moving_sku_count` | integer | 动销 SKU 数：截至快照日的近 30 天（洛杉矶时区自然日）有需求类出库的 SKU（库存列表的行，即仓库货号跨仓合计） |
| `moving_in_stock_sku_count` | integer | 动销且日终可用大于 0 的 SKU 数；可用按计算时商户的可用口径公式求值 |
| `inventory_value` | numeric | 日终库存货值（本位币）：商户启用库存成本时，首次计算该日时记下的成本余额合计；未启用或回补的历史日为空 |
| `inventory_value_currency` | character varying | 库存货值币种，即商户启用库存成本时锁定的本位币；货值为空时为空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## inventory_demand_reservation

库存需求预留台账：承诺即占用，每条履约单行在每个实际商品上一条，按 open_qty = reserved − drawn − consumed 累计下沉与核销

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `source_fulfillment_order_line_id` | bigint | 履约行需求预留的来源，与 master_variant_id 一起作对冲匹配键（软删唯一） |
| `source_fulfillment_order_id` | bigint | 关联履约单 id，订单 / 履约单取消时按此批量释放 |
| `source_sales_order_id` | bigint | 关联销售单 id，溯源 |
| `sales_channel_installation_code` | character varying | 来源销售渠道插件 installation 编码，溯源 |
| `master_variant_id` | bigint | 预留维度 master_variant.id：这条履约行实际用哪个商品履约（行上商品或替代商品）。全渠道共享一份物理库存，余额按商品汇总 |
| `reserved_qty` | numeric | 预留量（库存基准单位 base） |
| `drawn_qty` | numeric | 已下沉到执行分配（oms_allocated）的累计量（base） |
| `consumed_qty` | numeric | 已直发核销（未下沉直接发货）的累计量（base） |
| `status` | character varying | 状态：COMMITTED 已承诺有剩余 open / DRAWN 全部下沉 / CONSUMED 全部直发核销 / RELEASED 取消释放 / EXPIRED 僵尸超时释放 |
| `committed_at` | timestamp without time zone | 承诺预留时间（UTC），僵尸超时窗口从此算 |
| `resolved_at` | timestamp without time zone | 终态时间（DRAWN / CONSUMED / RELEASED / EXPIRED）（UTC） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `source_fulfillment_order_no` | character varying | 来源履约单号（如 FO-20260416-00001），承诺预留时从履约链路冗余，供需求预留账流水按单追溯；存量行为 NULL |
| `source_type` | character varying | 预留来源：只能为 FULFILLMENT_ORDER_LINE |

## inventory_document

库存变更单据头。一行 = 一次库存变更意图的载体，过账后生成不可变分录。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `source_type` | character varying | 单据来源：WMS_EXTERNAL 外部仓库服务推送 / OMS_INTERNAL OMS 自身业务（分配 释放） |
| `source_installation_code` | character varying | 来源仓库服务插件安装 code（外部单据填）；OMS 内部单据可空 |
| `doc_type` | character varying | 单据类型：STOCKTAKE 盘点 / INVENTORY_FLOW 流水 / INBOUND 仓库收货入库 / OUTBOUND 仓库发货出库 / ALLOCATION 分配 / RELEASE 释放 / ADJUSTMENT 调整 / DEMAND_RESERVE 需求预留 / DEMAND_RELEASE 需求预留释放 |
| `posting_mode` | character varying | 过账语义：DELTA 每行直接一条分录 / PARTIAL_SET 局部绝对值校正 / FULL_SET 全量绝对值校正（作用域内未出现归零） |
| `doc_no` | character varying | 业务单据号，幂等键之一（来源单号 / 同步批次号） |
| `status` | character varying | 单据状态：RECEIVED 已收单未过账 / POSTED 已过账 / FAILED 过账失败待重试 / SKIPPED 不用再过（这个仓已有更新一轮的全量明细，由那一轮过账） |
| `received_at` | timestamp without time zone | OMS 收到本单据的时间，按 UTC 存储 |
| `posted_at` | timestamp without time zone | 过账完成时间，按 UTC 存储，未过账为空 |
| `sync_run_id` | bigint | 同步批次 ID（来自插件 plugin DB 的 sync_run.id），溯源用 |
| `source_event_id` | character varying | 插件侧 event id，去重 排障关联用 |
| `fail_reason` | character varying | 过账失败原因摘要，status=FAILED 时填 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `scope_facility_codes` | ARRAY | 单据涉及的外部仓库编码。FULL_SET 为快照声明覆盖的仓，过账按此确定消失归零的范围，含本批一行都没有、要整仓清空的仓，未声明为空；PARTIAL_SET 为本批出现过的仓；DELTA 为空 |
| `external_item_ids` | ARRAY | PARTIAL_SET 单据涉及的外部商品编号，补算时和仓库编码一起用来重取明细；FULL_SET 与 DELTA 为空 |

## wms_order_reserved_balance

WMS 占用桶按单分布镜像。一行 = 某 (仓, 商品) 下某三方单号当前占用量，过账时与本轮快照分布逐单对比出分录 delta 后收敛到本轮值。只存单号非空行；无单号残差由过账推导不落库。可由带 external_order_no 的分录重建。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `location_id` | bigint | OMS location.id（维度之一） |
| `external_item_id` | character varying | WMS 侧商品编号（= warehouseSku，维度之一），例 ITEM-10079941 |
| `external_order_no` | character varying | 三方来源单号（维度之一），例仓库出库单 DN-4021940007。插件透传原文、OMS 不判归属 |
| `reserved_qty` | numeric | 该单当前占用量（base UOM）。= 该单在最近一轮快照占用行（ALLOCATED/PICKED/PACKED/LOADED × GOOD）的 Σ baseQty |
| `source_app_installation_id` | character varying | 数据来源插件安装实例 code，便于追溯 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## plugin_inventory

插件同步的明细库存聚合根（1 行 = 1 条 WMS inventory line）

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键（雪花 ID） |
| `source_app_installation_id` | character varying | 来源插件安装实例 code，例：inst_item-wms_a1b2c3d4 |
| `external_line_id` | character varying | 插件侧库存明细行的幂等主键，(installation_code, external_line_id) 唯一。语义由插件定义：自营仓用 {仓库id}:{商品id}[:{出库单号}]:RESERVED 区分可用桶与按单占用桶 |
| `external_item_id` | character varying | WMS item ID，例：ITEM-123456 |
| `external_customer_id` | character varying | WMS 内部 customer ID，例：ORG-987654 |
| `external_facility_id` | character varying | WMS MDM 仓库 ID，例：LT_F22 |
| `external_location_id` | character varying | WMS slot 级 location ID（仓内库位），可空 |
| `external_location_name` | character varying | WMS slot 级 location 展示名（冗余便于排障） |
| `lp_id` | character varying | License Plate ID（托盘/容器标识），可空 |
| `lot_no` | character varying | 批次号，可空 |
| `sn` | character varying | 序列号，可空 |
| `status` | character varying | 库存状态：OPEN 可用 / ALLOCATED 仓库已分配给出库单、还没发运 / PICKED 已拣货 / PACKED 已打包 / LOADED 已装车 / HOLD 冻结 / SHIPPED 已发运 / ...，仓库给的其他值原样保存 |
| `inv_type` | character varying | 库存类型：GOOD / DAMAGE / RETURN / QUARANTINE / ...（可空） |
| `mode` | character varying | 来源系统：WMS / OMS / RMS（可空） |
| `qty` | numeric | 当前可用数量（以 uom_id 为单位） |
| `base_qty` | numeric | 归一化到基准单位的数量（用于跨单位汇总） |
| `uom_code` | character varying | 库存计量单位编码（Code，权威）；源头未提供单位时为空（如 WMS 库存调整产生的行） |
| `uom_name` | character varying | 计量单位展示名，例：Each / Case（可空） |
| `received_time` | timestamp without time zone | 入库时间，可空 |
| `expiration_date` | date | 过期日期（仅对有效期管理品），可空 |
| `payload_digest` | character | 归一化 line payload 的 SHA-256 摘要（64 位十六进制小写），digest 相同 → 跳过更新 |
| `last_synced_at` | timestamp without time zone | 最近一次被插件同步的时间 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `sync_run_id` | bigint | 所属同步批次 ID（来自插件 plugin DB 的 sync_run.id）。0 = 历史数据 / 未带批次的旧记录。      聚合服务只看最新批次行，避免全量同步时旧行污染聚合结果。 |
| `external_facility_code` | character varying | WMS facility_code（=CRM facility_code，例 FAC68），与 location.external_code 对齐。      聚合服务按 (source_app_installation_id, external_facility_code) → location.external_code      反查 location.id。来自插件 sync-inventory 透传的 customer_facility_map.crmFacilityCode。 |
| `external_order_no` | character varying | 三方来源单号（WMS 行上的 orderId，如仓库出库单 DN-4021940007）。插件原样透传、OMS 不判归属；占用行按此归因 WMS_RESERVED 分录。NULL = 无单号（在架/盘点/调整/老插件未推） |
| `external_title_id` | character varying | 仓库侧货权归属方组织号原文（如 ORG-16201），为空表示该行在仓库侧未指定货主 |
| `owner_id` | bigint | 货主主数据 id，引用 owner.id；由 external_title_id 判定：先按手工映射认，再按编码、名称认，都认不出按插件识别出的编码自动建货主；仍认不出时，title 与上次相同则保留原值，否则为空 |
| `mfg_date` | date | 生产日期（仅对管生产日期的商品），可空 |
| `external_receipt_no` | character varying | 这行货是哪张仓库收货单收进来的，例 RN-254121，插件透传原文；空 = 来源没报。收货回报到达时据此判断这批货在仓量里是否已经有了 |

## plugin_inventory_movement_log

库存变动审计台账。每行 = 一次 /plugin-api/installations/{code}/inventory/import 批次的追溯记录。append-only，只做追溯与对账，不参与 OMS 库存计算口径。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `installation_code` | character varying | 来源插件安装实例 code（外部可见），例 inst_item-wms_a1b2c3d4 |
| `sync_source` | character varying | 同步来源插件身份标识：ITEM_WMS 第三方 WMS 插件 / SELF_OPERATED_WAREHOUSE 自营仓插件，可空 |
| `document_type` | character varying | 单据类型：STOCKTAKE 全量盘点（配 FULL_SNAPSHOT）/ OUTBOUND 出库 / INBOUND 入库 / ADJUSTMENT 库存调整（配 TOUCHED_ITEMS_ONLY）/ UNSPECIFIED 未声明（调用方未带 documentType 时的缺省，不做隐式推断） |
| `document_no` | character varying | 来源单号，例 self-op 调整单号 / 每日盘点批次号 / item-wms 盘点 run 号，可空 |
| `aggregation_mode` | character varying | 本批次聚合刷新模式：FULL_SNAPSHOT 全量快照按 syncRunId 清零重算 / TOUCHED_ITEMS_ONLY 局部增量只重算本批次涉及桶，可空 |
| `sync_run_id` | bigint | 同步批次 ID（来自插件 plugin DB sync_run.id），FULL_SNAPSHOT 模式下用于失效隔离，可空 |
| `source_event_id` | character varying | 插件侧 event id，用于去重 / 排障关联，可空 |
| `line_count` | integer | 本批次请求 lines 总数 |
| `created_count` | integer | 本批次首次插入条数 |
| `updated_count` | integer | 本批次 digest 变化的更新条数 |
| `skipped_count` | integer | 本批次 digest 相同的跳过条数 |
| `failed_count` | integer | 本批次处理失败条数 |
| `received_at` | timestamp without time zone | OMS 收到本批次的时间，全系统按 UTC 存储，显示层动态转用户时区 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## master_variant_demand_balance

需求预留余额读模型：按 masterVariant 物化 demand_reserved（= Σ 预留台账 open_qty = Σ 账本 DEMAND_RESERVED 分录），上游 ATP 推送时从总可用量再减去它

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `master_variant_id` | bigint | 预留维度 master_variant.id |
| `demand_reserved` | numeric | 当前需求预留量（库存基准单位 base），物化值由过账服务在锁内维护 |
| `last_changed_at` | timestamp without time zone | 最近一次预留量变化时间（UTC） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## inventory_low_stock_threshold

库存预警阈值：低水位线配置，量跌破即产出站内通知。承载可用预警的覆写值与两条预警的商户级默认值

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `scope` | character varying | 档位：MERCHANT_DEFAULT 商户级默认（货品与仓库两列皆空，三个阈值列都在本档取默认值）/ ITEM_GLOBAL 单货品跨仓合计的覆写（仓库列空）/ ITEM_LOCATION 单货品在单仓的覆写（两列皆有值） |
| `external_item_id` | character varying | 货品号（WMS 侧商品编号），取值与 location_item_inventory.external_item_id 同源。MERCHANT_DEFAULT 档为空。挂事实层而非 OMS 内部商品，是为了让告警里的数与库存页面上显示的数是同一个 |
| `location_id` | bigint | 仓库 id（location.id）。仅 ITEM_LOCATION 档有值；MERCHANT_DEFAULT 档的仓级默认值套用到该商户所有仓，故本列为空 |
| `available_location_threshold` | numeric | 可用预警的仓级水位线（base UOM）：某货品在某个仓的可用口径值跌破此数即告警。可用口径是商户可配公式（inventory_availability_rule 的 AVAILABLE 档），非物化列 available。空值语义：覆写行为空则回落 MERCHANT_DEFAULT，默认行为空则不监控这条线 |
| `available_global_threshold` | numeric | 可用预警的全局水位线（base UOM）：某货品跨该商户所有仓的可用口径合计值跌破此数即告警。合计不排除停售仓（停售只影响推渠道，货仍可发），但跳过 source_status=DETACHED 的失效仓。空值语义同仓级列 |
| `sellable_threshold` | numeric | 可售预警的水位线（base UOM）：折算后的渠道可售量跌破此数即告警。仅 MERCHANT_DEFAULT 档有意义——渠道商品级的覆写值落在 channel_listing_push_policy.low_stock_threshold。空值即不监控可售预警 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## inventory_cost

按仓库和主商品变体归集的成本余额

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键，雪花 ID |
| `location_id` | bigint | 仓库主键 |
| `master_variant_id` | bigint | 主商品变体主键 |
| `currency` | character varying | 本位币 |
| `on_hand_quantity` | numeric | 成本口径在库数量，OMS 基准单位，可为待补资料的负数 |
| `unit_cost` | numeric | 移动加权单位成本，本位币每基准单位 |
| `total_value` | numeric | 在库成本价值，保留内部精度避免连续出库舍入损失 |
| `quality` | character varying | 成本质量：CONFIRMED 已确认 / PROVISIONAL 暂估 / MISSING 缺成本 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## inventory_cost_ledger

只追加的库存成本收发与差额分录

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键，雪花 ID |
| `source_id` | bigint | 成本来源主键 |
| `source_key` | character varying | 稳定来源键 |
| `sequence` | integer | 同一来源递增分录序号 |
| `source_revision` | text | 本次分录对应的来源修订依据 |
| `trigger_key` | character varying | 触发重新计价的聚合或操作键 |
| `location_id` | bigint | 仓库主键 |
| `master_variant_id` | bigint | 主商品变体主键 |
| `entry_type` | character varying | 分录类型：OPENING 期初 / RECEIPT 入库 / ISSUE 出库 / RETURN_ISSUE 采购退回 / TRANSFER_ISSUE 调出 / TRANSFER_RECEIPT 调入 / ADJUSTMENT_IN 调增 / ADJUSTMENT_OUT 调减 / ADJUSTMENT 数量更正 / COST_ADJUSTMENT 金额或质量调整 / REVERSAL 冲销 |
| `quantity` | numeric | 本次有符号数量差额，成本调整为零 |
| `amount` | numeric | 本次有符号价值差额，本位币 |
| `unit_cost` | numeric | 记录当次来源单位成本，不回改原冻结单价 |
| `currency` | character varying | 本位币 |
| `quality` | character varying | 成本质量：CONFIRMED 已确认 / PROVISIONAL 暂估 / MISSING 缺成本 |
| `source_quantities` | jsonb | 当次成本计算所依据的原收货数量份额 |
| `original_ledger_id` | bigint | 原始冻结分录主键，首笔为空 |
| `previous_ledger_id` | bigint | 同一来源前一分录主键 |
| `occurred_at` | timestamp without time zone | 业务事实或更正发生时点，UTC |
| `reason` | text | 来源回报、费用确认或人工调整说明 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## inventory_cost_source

成本来源当前绝对事实、期初包含量与最新过账状态

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键，雪花 ID |
| `source_type` | character varying | 来源类型：INBOUND 入库 / OUTBOUND 出库 / PURCHASE_LANDED_COST 采购费用 / OPENING 期初 / MANUAL 人工调整 |
| `group_key` | character varying | 来源聚合键，完整事实快照的替换范围 |
| `source_key` | character varying | 稳定物理来源或费用分摊键，改价与认领不改变身份 |
| `source_revision` | text | 原来源聚合及计价依据的修订水位 |
| `location_id` | bigint | 仓库主键 |
| `master_variant_id` | bigint | 主商品变体主键 |
| `document_no` | character varying | 来源单号，用于查询和追溯 |
| `uom_code` | character varying | 来源数量单位快照 |
| `quantity_in_base` | numeric | 来源单位换算为 OMS 基准单位的系数快照 |
| `movement` | jsonb | 当前收发绝对事实，数量为基准单位、金额为本位币 |
| `charge` | jsonb | 已确认费用的绝对分摊与原收货来源键 |
| `baseline_quantity` | numeric | 已经包含在期初库存中的来源数量 |
| `baseline_amount` | numeric | 期初已经包含的已知本位币货值，历史缺汇率时为空 |
| `baseline_charge` | boolean | 该费用已包含在期初，历史费用不重复资本化 |
| `calculation_at` | timestamp without time zone | 期初后累计来源新增部分的首次观察时点，UTC |
| `estimate_reference` | jsonb | 首次暂估单价与质量，后续更正不覆盖最初依据 |
| `posted_quantity` | numeric | 当前已过账有符号数量，供差额与冲销计算 |
| `posted_value` | numeric | 当前已过账有符号金额 |
| `unit_cost` | numeric | 当前来源单位成本 |
| `quality` | character varying | 成本质量：CONFIRMED 已确认 / PROVISIONAL 暂估 / MISSING 缺成本 |
| `source_quantities` | jsonb | 移动加权消耗的原收货来源份额，调拨沿用此依据 |
| `unallocated` | boolean | 费用因原收货无有效数量而暂未分配 |
| `ledger_sequence` | integer | 该来源已经追加的分录序号 |
| `first_ledger_id` | bigint | 首次冻结或收发分录主键 |
| `last_ledger_id` | bigint | 最近分录主键 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `manual_unit_cost` | numeric | 缺少原单据金额时人工确认的本位币单位成本，不覆盖后来补齐的原金额 |
| `manual_quantity` | numeric | 人工确认时的原来源累计基准量，数量改变后重新标记暂估 |
| `manual_reason` | text | 最近人工补成本或盘点调整的说明，历次说明随不可变流水保留 |

## inventory_cost_activation

商户成本启用确认及期初截止依据

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键，雪花 ID |
| `currency` | character varying | 商户已确认并锁定的本位币 |
| `cutoff_at` | timestamp without time zone | 期初库存截止时点，UTC |
| `snapshot_token` | character varying | 确认期初时的完整来源水位摘要 |
| `activated_at` | timestamp without time zone | 成本台账启用时点，UTC |
| `reason` | text | 期初确认说明 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## inventory_cost_sync

来源聚合独立成本同步结果，失败保留原账并支持重试

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键，雪花 ID |
| `source_type` | character varying | 来源类型：INBOUND 入库 / OUTBOUND 出库 / PURCHASE_LANDED_COST 采购费用 |
| `group_key` | character varying | 来源聚合键 |
| `applied_revision` | text | 已经应用的来源修订水位 |
| `status` | character varying | 同步状态：SYNCED 已同步 / PENDING 缺资料 / FAILED 过账失败 |
| `warnings` | jsonb | 待补资料的代码、单号与来源键 |
| `last_error` | text | 最近过账失败说明 |
| `last_attempt_at` | timestamp without time zone | 最近尝试时点，UTC |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
