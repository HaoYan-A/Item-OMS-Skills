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
| `shortages` | jsonb | 缺货留账（JSONB）：[{foLineId,masterVariantId,shortQty,reason,promiseId,promiseRevision,actualVariantId,evidence}]。有承诺明细的行按份各记一条：promiseId 明细编号，promiseRevision 这一行当时的承诺修订号，actualVariantId 实际缺货的商品（原商品份是原商品，替代份是替代商品），evidence 证据：STOCK_SHORT 这份商品在能用的仓里确实不够 / LANDING_GUARD 落地时库存守卫拒了这份用的货 / PROMISE_INVALID 明细已不能合法执行 / CONSTRAINT 库存够但被拆仓、整单同仓、面单等约束挡住 / COLLATERAL 同仓别的份缺货陪着失败或整单挂起被作废；没有明细的行这四项为空 |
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
| `input_snapshot` | jsonb | 输入快照（JSONB）：收货地址全字段 + channel/customer/carrier/orderTag/preferredLocationId + 需求行 + candidateUniverse + wholeOrderRescue（整单救援后那一轮记目标仓与承诺修订号） |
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
| `automation_rule_id` | bigint | 代码规则组对应的自动化规则（automation_rule.id）：命中条件和选仓步骤由代码返回，steps、group_when 是空的，名称和启停跟着自动化规则走；页面上配的规则组为空 |
