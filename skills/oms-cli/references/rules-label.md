# 面单规则

命令挂在 `oms rules label`。规则是商户级全局有序列表，不按仓库分副本；发货仓只是可用于条件。每张履约来源出库单取第一条启用且命中的规则；没有命中时由 `WAREHOUSE` 出面单。已创建的出库单保留原方案。等待面单的履约来源单重试时会按最新规则重新匹配。换仓新建出库单时，如果原面单无法携带，也会按新仓重新求值。

更新前读取现状。对象只覆盖显式提供的属性，数组（包括 applyWhen）整体替换。空数组用 `[]`，清除可空对象或标量用 `null`。例如切换为 WAREHOUSE 时显式传 `"labelParams":null`。空对象 `{}` 会保留现有子字段。提交之前用 `--preview` 读取现状和 `changes[]`；`--dry-run` 可离线检查输入。使用 `--yes` 提交。

```bash
oms rules label list
oms rules label get "$RULE_ID"
oms rules label input-schema create
oms rules label create --data @label-rule.json --preview
oms rules label update "$RULE_ID" --data @label-rule-update.json --yes
oms rules label set-enabled "$RULE_ID" --enabled false --yes
oms rules label reorder --ids "$RULE_ID_1,$RULE_ID_2" --yes
oms rules label reorder --move "$RULE_ID" --after "$TARGET_RULE_ID" --yes
oms rules label delete "$RULE_ID" --yes
```

`automationRuleId` 有值的是代码规则：命不命中、面单方式和参数由代码返回，`applyWhen`、`labelMethod`、`labelParams` 都是空的，不要把空条件理解成全部订单都命中。它可以 `reorder`、`set-enabled`（同时启停「自动化」里的那条规则），不能 `update`、`delete`。改代码、改名在网页端「自动化」中进行；不用时停用。首次发布时排在最前面。

## 第 1 节 条件与方式

```json
{
  "name": "指定仓邮编以 967 开头的小包裹转人工",
  "applyWhen": [
    {"field": "LOCATION", "op": "EQ", "values": ["2070000000000000001"]},
    {"field": "SHIP_METHOD", "op": "EQ", "values": ["SP"]},
    {"field": "SHIP_TO_POSTAL_CODE", "op": "STARTS_WITH", "values": ["967"]}
  ],
  "labelMethod": "MANUAL",
  "labelParams": {
    "boxLength": 12,
    "boxWidth": 8,
    "boxHeight": 4,
    "dimensionUnit": "IN",
    "boxWeight": 0.3,
    "weightUnit": "LB"
  },
  "enabled": true
}
```

固定条件字段为 `SALES_CHANNEL`、`CHANNEL_TYPE`、`ORDER_TAG`、`LOCATION`、`SHIP_TO_COUNTRY`、`SHIP_TO_STATE`、`SHIP_TO_POSTAL_CODE`、`ORDER_AMOUNT`、`PACKAGE_WEIGHT`、`SHIP_METHOD`、`BUYER_DELIVERY_SERVICE`、`CHANNEL_SHIP_METHOD`、`CARRIER`。也可用 `source.` 开头的订单级渠道原始字段，例如 `source.shopify.order.source_name`。先运行 `sources --sales-channel-id` 或 `source-values --sales-channel-id --path` 找近期出现的路径和值；候选以外的路径和值仍可显式填写。

按需取当前动态值；输出只保留可选用的名称、编码与 ID 等摘要，不泄漏连接配置。分页字段可用 `--page` / `--size`：

```bash
oms rules label options --field SALES_CHANNEL --page 1 --size 50
oms rules label options --field LOCATION --page 1 --size 50
oms rules label options --field CARRIER
oms rules label options --field BUYER_DELIVERY_SERVICE
oms rules label options --field SHIPPING_ACCOUNT
oms rules label options --field CHANNEL_SERVICE --sales-channel-id "$CHANNEL_ID"
oms rules label options --method CHANNEL --sales-channel-id "$CHANNEL_ID"
oms rules label options --method LOGISTICS --section shippingAccounts --page 1 --size 20
```

`SALES_CHANNEL` 只列与页面一致的可选店铺（`status=ACTIVE`、非 `MANUAL`、`sourceStatus` 非 `DETACHED`），并回传这两个状态字段供复核。`LOCATION` 同样只列启用且非 Detached 的仓，并回传实际 `fulfillableEnabled`。`SALES_CHANNEL`、`LOCATION`、`CARRIER`、`BUYER_DELIVERY_SERVICE` 与 `SHIPPING_ACCOUNT` 的条件/参数值均使用输出中的 **ID**；渠道面单的 `carrierCode` / `serviceCode` 使用 `CHANNEL_SERVICE` 的代码。`--field CARRIER` 查询匹配条件可用的承运商字典。选购面单时用 `--method LOGISTICS --section carriers`，只列商户已有连接账户的承运商。shippingAccounts 排除已断开的账户，按 carrierId 对应承运商，并返回 usable 供判断当前可用性。只传 LOGISTICS 时返回各类候选数。

文本条件为 `EQ`、`NE`、`IN`、`NOT_IN`、`CONTAINS`、`IS_NULL`、`IS_NOT_NULL`；`STARTS_WITH` 只用于邮编。金额只支持 `EQ`、`GTE`、`LTE`，必须给 ISO 币种，币种不同不做汇率换算而是不命中。重量只支持 `GTE`、`LTE`、`IS_NULL`、`IS_NOT_NULL`，单位为 `LB`、`OZ`、`KG`、`G`；按商品主数据合计，不含空箱，只要任一商品缺重便没有数值重量。多值的 `NE` / `NOT_IN` 是全部实际值均不相同，空值也会满足，不能把它当作“字段必填”。

`labelMethod` 为：

- `WAREHOUSE`：仓库出面单。将有面单参数的规则切到此方式时，必须显式传 `"labelParams":null`。
- `MANUAL`：人工上传、询价购买或决定仓库出面单；可给默认箱。
- `CHANNEL`：从销售渠道获取面单。条件必须用 `SALES_CHANNEL` 或 `CHANNEL_TYPE` 的 `EQ` / `IN` 限定范围，且每个限定店铺或类型必须提供渠道面单能力。
- `LOGISTICS`：OMS 经物流连接询价购买。条件必须用 `SHIP_METHOD EQ|IN [SP]` 显式限定小包裹，且 `labelParams.logistics.sort` 必填（PRICE 或 TRANSIT_TIME）。新建时三个筛选列表缺省为空，followBuyerDeliveryService 缺省为 false。局部更新已有条件时其余筛选保留。

默认箱的长、宽、高、尺寸单位、空箱重量、重量单位要么六项齐全，要么全部省略；长宽高必须大于零，空箱重量不小于零。CHANNEL 的 `carrierCode` 与 `serviceCode` 成对填写。LOGISTICS 可限制发货账户、OMS 承运商、运输档位、跟随买家档位、签收和价格上限；价格上限须大于零，并与 ISO 币种成对填写。CHANNEL 和 LOGISTICS 的 `onFailure` 只可为 `MANUAL` 或 `WAREHOUSE`。

## 第 2 节 来源和日志

```bash
oms rules label sources --sales-channel-id "$CHANNEL_ID"
oms rules label source-values --sales-channel-id "$CHANNEL_ID" --path source.shopify.order.source_name
oms rules label logs --location "$LOCATION_ID" --matched true --label-method MANUAL --trigger-type CREATE --page 1 --size 20
oms rules label log "$LOG_ID"
oms rules label summary --days 30 --tz America/Los_Angeles
```

日志可按 `--keyword`（出库单号、销售订单号或渠道订单号）、`--location`、`--rule-id`、`--matched true|false`、`--label-method`、`--trigger-type CREATE|REASSIGN|RETRY`、`--evaluated-from`、`--evaluated-to` 筛选。详情给出本次 facts、命中规则参数、各启用规则的 outcome（MATCHED、NOT_MATCHED、SKIPPED）及其条件的 matched（true、false，跳过时为 null），代码规则没有逐个条件；RETRY 额外有旧计划和 `planChanged`。规则已删除仍可用日志中的历史规则选项筛选。日志保留 90 天。

一个重要例外：创建时商户没有任何启用规则，系统直接采用 WAREHOUSE 且不写 CREATE 日志；换仓时若原面单随单带过去，也不会重新匹配或记日志。RETRY 即使没有启用规则仍会记录空规则判断过程。代码规则执行失败的那次不写日志，原因在网页端「自动化 → 运行日志」。

## 第 3 节 等待面单、合并和核实

CHANNEL、LOGISTICS、MANUAL 通常会使单据进入 `ON_HOLD` + `AWAITING_LABEL`，直到面单已到、失败策略交给仓库，或商户显式无需面单才下发。销售订单已经有上传面单、换仓携带面单、或仓库不接收文档时，系统会跳过等待并在时间线留下原因。

合并主单不重新跑面单规则：来源都没有方案时主单快照留空，均为无需先取面单的方式时按 WAREHOUSE 处理；来源必须是同一个非 CHANNEL 规则、方式和面单参数都相同，才会沿用最早来源单的计划；来源的方式、规则或参数有不同，或任何来源是 CHANNEL 时，主单改为 MANUAL。不要假设渠道面单能在多张来源销售订单合并后自动取得。

对等待面单的履约来源单可用既有危险命令 `oms outbound-orders label retry "$ORDER_ID" --yes`，它会按最新规则重匹配且自动购买可能产生费用；轮到代码规则时重新执行代码，执行失败则命令报错，原来的方案不变。先读 `status,holdType,labelMethod,labelMethodRuleId,labelMethodRuleName,shippingOrders,exceptionCode`；请求受理不等于已取得面单。合并主单和独立非履约单不会由该重试重新匹配。
