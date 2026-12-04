# 分仓表结构参考

> 由 scripts/gen-ai-sql-skill.sh 从 information_schema 生成，勿手改。

字段说明含枚举取值。租户/商户/审计操作人/乐观锁版本列已隐去（tenant_id、merchant_id 系统自动注入，不要写进 SQL）。

## dispatch_decision_record

分仓决策记录：每次分仓一条，回答「为什么这么分」，落账后回填真实结果

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `fulfillment_order_id` | bigint | 关联履约单 id |
| `sales_order_no` | character varying | 关联销售订单号（冗余便于检索） |
| `policy_id` | bigint | 命中的 dispatch_policy id |
| `preset_code` | character varying | 命中策略套用的预设 code |
| `decision` | character varying | 决策结果（落账后回填真值）：DISPATCHED 全部下发 / PARTIAL 部分下发 / HELD 挂起人工 |
| `hit_step_how` | character varying | 最终命中步来源类型（扁平可聚合）：EXPLICIT 指定仓步 / AUTO 自动择优步 |
| `split_warehouse_count` | smallint | 拆了几个仓（扁平可聚合） |
| `has_shortage` | smallint | 是否有缺货留账：1 有 / 0 无 |
| `degraded` | smallint | 是否发生策略降级：1 是 / 0 否 |
| `step_trace` | jsonb | 每步尝试轨迹（JSONB）：[{order,how,when,result,dispatched}] |
| `candidate_snapshot` | jsonb | 候选仓快照（JSONB）：[{locationId,priority,distanceMiles,availableByLine}] |
| `filtered_out` | jsonb | 被过滤的仓 + 原因（JSONB）：[{locationId,reason}] |
| `plan_lines` | jsonb | 最终方案（JSONB，落账后回填实际）：[{locationId,foLineId,qty}] |
| `shortages` | jsonb | 缺货留账（JSONB）：[{foLineId,masterVariantId,shortQty,reason}] |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `engine_version` | character varying | 分仓引擎语义版本（人工维护常量，引擎语义变更时 +1），用于回放区分版本 |
| `trigger_type` | character varying | 触发类型：INITIAL_DISPATCH 初次分仓 / AUTO_RESCAN 补货自动重扫 / MANUAL_RESCAN 运营手动重分 |
| `external_order_no` | character varying | 关联销售订单的渠道外部单号快照，如 Shopify 的 #1001（冗余便于展示与检索，宽度与 sales_order.external_order_no 一致）；手动建单或历史记录为空 |

## dispatch_decision_snapshot

分仓决策全量快照：与 dispatch_decision_record 1:1，承载回放所需的策略 / 输入 / 候选评估大 JSONB

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `decision_record_id` | bigint | 关联 dispatch_decision_record id（1:1） |
| `policy_snapshot` | jsonb | 实际跑的策略全文快照（JSONB）：含合成的 SKU-PIN / SO 指定仓步，脱离 policy_id 也能复盘 |
| `input_snapshot` | jsonb | 输入快照（JSONB）：收货地址全字段 + channel/customer/carrier/orderTag/preferredLocationId + 需求行 |
| `candidate_eval` | jsonb | 候选评估快照（JSONB）：每候选仓 id+code+name + 原始因子值 + 各因子归一/加权/总分/rank + 被剔原因 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## dispatch_policy

分仓策略：一套有序 StrategyStep 链（策略瀑布），按作用域绑定

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `preset_code` | character varying | 套用的预设模板 code，对应代码内置预设目录 DispatchPresetCatalog 的 code |
| `steps` | jsonb | 有序 StrategyStep 链（JSONB）：每步含 order/when/how(PIN｜GENERIC｜DEFAULT)/onPartial/verifyStock；GENERIC 步含 filters/sortKeys/allowSplit/maxSplitWarehouses；PIN 步含 when+action.locationId |
| `enabled` | smallint | 是否启用：1 启用 / 0 停用 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `name` | character varying | 规则组名称：运营可读，同商户内不重名 |
| `display_order` | integer | 规则组显示顺序：升序，值越小越先匹配（组间整单互斥首命中按此遍历） |
| `group_when` | jsonb | 规则组级 When 条件：JSONB 数组 [{field,op,values}]，整单匹配（AND）；空数组或 NULL 表示全命中兜底组 |

## substitution_rule

缺货替代规则：原商品在某个仓缺货时按倍率改发替代商品，一行是一组「原商品 → 替代商品 + 替代商品单位」

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `master_variant_id` | bigint | 原商品（顾客下单的商品），master_variant.id |
| `substitute_variant_id` | bigint | 替代商品，master_variant.id；不能等于原商品 |
| `master_uom_code` | character varying | 原商品单位，原商品的 OMS 单位编码 master_variant_uom.oms_uom_code；同一原商品下各行相同，例 EA |
| `substitute_uom_code` | character varying | 替代商品单位，替代商品的 OMS 单位编码 master_variant_uom.oms_uom_code，例 CS |
| `ratio` | integer | 替代倍率：1 个 master_uom_code 的原商品 = ratio 个 substitute_uom_code 的替代商品，正整数，按配置原样使用、不折算基准单位，例 12 |
| `priority` | integer | 同一原商品下替代商品的先后，升序，值越小越先用 |
| `enabled` | smallint | 是否启用：1 启用 / 0 停用 |
| `retailer_scope` | character varying | 零售商订单的适用范围：ALL 全部零售商 / SELECTED 只限 retailer_ids 里的零售商 / NONE 不适用零售商订单。没有零售商的订单不看本列，启用即适用 |
| `retailer_ids` | jsonb | 适用的零售商 retailer.id 数组，仅 retailer_scope = SELECTED 时有值，例 [1930000000000101, 1930000000000102]；其余取值为空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## substitution_log

缺货替代日志：自动分仓给原商品不够发的行检查替代规则，一次分仓里的一行记一条

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `fulfillment_order_id` | bigint | 履约单 id |
| `fulfillment_order_line_id` | bigint | 履约单行 id，即订单要的原商品那一行 |
| `sales_order_id` | bigint | 销售订单 id，手工建的履约单可能为空 |
| `sales_order_no` | character varying | 销售订单号快照，例 SO-20261201-0012 |
| `retailer_code` | character varying | 零售商编码快照；不是零售商订单时为空 |
| `retailer_name` | character varying | 零售商名称快照；不是零售商订单或主数据里找不到时为空 |
| `trigger_type` | character varying | 触发方式：INITIAL_DISPATCH 首次分仓 / AUTO_RESCAN 挂起单定时重扫（只在本轮建出了出库单时记）/ MANUAL_RESCAN 手动重新分仓 |
| `master_variant_id` | bigint | 原商品 master_variant.id |
| `sku` | character varying | 原商品 SKU 快照 |
| `uom_code` | character varying | 下单单位，例 EA |
| `ordered_qty` | integer | 本次分仓要发的原商品数量（下单单位），已发过的不算 |
| `original_shipped_qty` | integer | 本次直接发原商品的数量（下单单位） |
| `substituted_qty` | integer | 本次用替代商品补上的原商品数量（下单单位），例 3 表示补了 3 个原商品 |
| `short_qty` | integer | 本次分仓后还缺的原商品数量（下单单位） |
| `result` | character varying | 结果：SUBSTITUTED 全部用替代商品发出 / PARTIAL 原商品发一部分其余用替代商品补齐 / OUT_OF_SCOPE 还缺货且没有一条规则在这家零售商的范围内 / INSUFFICIENT 用了替代商品也还缺货 |
| `shipments` | jsonb | 实际发货明细数组，每项：仓库 locationId、locationName，出库单 outboundOrderId、outboundOrderNo，商品 variantId、sku，数量 quantity、单位 uomCode，用的规则 ruleId（发原商品时为空） |
| `trace` | jsonb | 判断过程：rules 为原商品下每条规则的判断（含已停用），warehouses 为各仓原商品与各替代商品的可用量、用量或用不了的原因；数量按当时库存 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
