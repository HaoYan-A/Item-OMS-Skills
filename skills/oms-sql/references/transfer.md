# 调拨表结构参考

> 由 scripts/gen-ai-sql-skill.sh 从 information_schema 生成，勿手改。

字段说明含枚举取值。租户/商户/审计操作人/乐观锁版本列已隐去（tenant_id、merchant_id 系统自动注入，不要写进 SQL）。

## transfer_order

调拨单头：仓库间调拨的指挥层聚合根，唯一状态权威；出库执行复用出库单、收货执行按发货批次复用入库单

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `transfer_no` | character varying | 调拨单号，形如 TR-20260813-00001，每商户每天从 00001 起；本单号不下发 WMS，两执行腿分别用出库单号 / 入库单号下发 |
| `from_location_id` | bigint | 调出仓 ID，软引用 location.id，与调入仓不可相同 |
| `from_location_name` | character varying | 调出仓名称快照，建单时落，仓库改名或停用不回写 |
| `from_installation_id` | bigint | 调出仓绑定的插件安装实例 ID，确认时快照，出库腿经它下发 |
| `to_location_id` | bigint | 调入仓 ID，软引用 location.id |
| `to_location_name` | character varying | 调入仓名称快照，建单时落 |
| `to_installation_id` | bigint | 调入仓绑定的插件安装实例 ID，确认时快照，入库腿经它下发 |
| `status` | character varying | 主状态：DRAFT 草稿 / PENDING_APPROVAL 待审批（商户开启审批开关时提交后进入） / APPROVED 已确认（出库腿已建并派单） / IN_PROGRESS 执行中（任一进度轴离开初始值） / COMPLETED 已完成 / CLOSED_SHORT 短收关闭（已发货后差额显式核销） / CANCELLED 已取消（仅零发货可达）；由两条进度轴与指挥动作派生 |
| `shipping_progress` | character varying | 发货进度轴：NOT_SHIPPED 未发货 / PARTIALLY_SHIPPED 部分发货 / SHIPPED 发货收口（含出库腿短装关闭）；从出库腿发货凭证聚合派生，单调只进 |
| `receiving_progress` | character varying | 收货进度轴：NOT_RECEIVED 未收货 / PARTIALLY_RECEIVED 部分收货 / RECEIVED 收货收口；从全部入库腿收货事实聚合派生，单调只进 |
| `exception_flag` | smallint | 异常旁路旗：0 正常 1 异常；与主状态正交，随后续正常流转自动清除 |
| `exception_type` | character varying | 异常类型：OUTBOUND_REJECTED 出库腿被仓库拒单 / OUTBOUND_FAILED 出库腿下发失败 / INBOUND_DISPATCH_FAILED 入库腿下发失败 / ITEM_UNRESOLVED 行商品未在两仓完成解析 / CANCEL_REJECTED 撤单被仓库拒绝 |
| `exception_reason` | character varying | 异常原因描述，展示给运营的脱敏文案 |
| `exception_at` | timestamp without time zone | 异常置旗时间，UTC |
| `asn_mode` | character varying | 入库腿建单模式：ON_SHIPMENT 发货批次驱动（每次发货回报建一张入库单，expected 等于实发量） / ON_READY_TO_SHIP 批次锁定即下发（预留取值，尚未启用） |
| `outbound_order_id` | bigint | 出库腿出库单 ID，确认成功后回填，软引用 outbound_order.id |
| `outbound_order_no` | character varying | 出库腿出库单号冗余，便于列表展示与检索 |
| `expected_ship_at` | timestamp without time zone | 预计发运时间，UTC，运营填报 |
| `expected_arrival_at` | timestamp without time zone | 预计到达时间，UTC，运营填报；随发货批次下发到入库腿 |
| `submitted_at` | timestamp without time zone | 提交审批时间，UTC，仅商户开启审批开关时有值 |
| `approved_at` | timestamp without time zone | 确认（审批通过）时间，UTC，此刻建出库腿并占用源仓库存 |
| `first_shipped_at` | timestamp without time zone | 首次发货回报时间，UTC |
| `fully_shipped_at` | timestamp without time zone | 发货进度轴收口时间，UTC |
| `fully_received_at` | timestamp without time zone | 收货进度轴收口时间，UTC |
| `closed_at` | timestamp without time zone | 终态收口时间（COMPLETED 或 CLOSED_SHORT），UTC |
| `cancelled_at` | timestamp without time zone | 取消时间，UTC |
| `oms_carrier_id` | bigint | OMS 主承运商 ID，可空，软引用承运商主数据 |
| `shipping_method` | character varying | 运输方式：SP 快递小包 / LTL 零担 / TL 整车 / WILL_CALL 自提。确认建出库腿时随命令传入出库单 ship_method |
| `tracking_no` | character varying | 主运单号，可空；批次级运单以出库腿发货凭证为准 |
| `total_planned_qty` | numeric | 计划总量：跨行跨单位直接相加，仅列表粗览，禁止作为任何业务口径依据 |
| `total_shipped_qty` | numeric | 实发总量：跨行跨单位直接相加，仅列表粗览，禁止作为任何业务口径依据 |
| `total_received_qty` | numeric | 实收总量（含拒收）：跨行跨单位直接相加，仅列表粗览，禁止作为任何业务口径依据 |
| `note` | character varying | 备注 |
| `extra_attributes` | jsonb | 扩展属性 JSONB，低价值透传字段兜底 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## transfer_order_line

调拨单行：商品 + 计划量 + 四量执行聚合（实发 / 接收 / 拒收），未到量 = 实发 − 接收 − 拒收 读时计算

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `transfer_order_id` | bigint | 所属调拨单 ID |
| `line_no` | integer | 行号，OMS 自排 1..N，同单内唯一 |
| `master_variant_id` | bigint | 主变体 ID，软引用 master_variant.id，两端仓库商品解析的公共锚 |
| `sku` | character varying | SKU 快照 |
| `product_name` | character varying | 商品名快照 |
| `barcode` | character varying | 条码快照 |
| `from_external_item_id` | character varying | 调出仓 WMS 商品主键，确认时按调出仓解析快照，出库腿下发以此为准 |
| `to_external_item_id` | character varying | 调入仓 WMS 商品主键，确认时按调入仓解析快照，入库腿下发以此为准 |
| `planned_qty` | numeric | 计划调拨量，仓库 UOM 口径，必须为正 |
| `uom_code` | character varying | 仓库计量单位编码，锁定仓库 UOM，不引入销售双量纲 |
| `base_qty` | numeric | OMS 基准单位数量，两端换算与库存对账的公共锚 |
| `base_uom_code` | character varying | OMS 基准单位编码 |
| `shipped_qty` | numeric | 实发量：出库腿发货凭证按行聚合的派生值，重算写入不累加 |
| `accepted_qty` | numeric | 接收量：入库腿收货流水中正常接收部分的派生聚合 |
| `rejected_qty` | numeric | 拒收量：入库腿收货流水中拒收（破损等）部分的派生聚合；WMS 回传口径不区分时恒为 0 |
| `short_reason_code` | character varying | 短收原因码，短收关闭时落，开放词表 |
| `remark` | character varying | 行备注 |
| `extra_attributes` | jsonb | 扩展属性 JSONB |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## transfer_order_setting

调拨配置：商户级单行，缺行按全部默认值处理

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `approval_enabled` | smallint | 调拨审批开关：0 关闭（草稿确认即 APPROVED，默认） 1 开启（草稿须提交审批，DRAFT 到 PENDING_APPROVAL 到 APPROVED，可驳回） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
