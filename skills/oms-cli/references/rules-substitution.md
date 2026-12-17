# 缺货替代与履约承诺

先确认商户和用户要处理的对象。商户偏好决定原商品和整单发货谁优先，销售单的「只用原商品」会禁止该单使用替代品。规则调整不回写历史承诺。

## 查规则和影响范围

```bash
oms rules substitution setting
oms rules substitution variant-options --keyword BLUE
oms rules substitution list --page 1 --size 20
oms rules substitution get 41
oms sales-orders list --pending-substitute true
oms sales-orders list --pending-substitute-original-variant-id 41 --pending-substitute-variant-id 42
oms rules substitution simulate --data '{"salesOrderIds":["11","12"]}'
```

用原商品变体 ID 取规则组，检查替代顺序、单位、倍率、启停和零售商范围。候选里的组套不能直接配置。任一变体筛选会启用待派过滤，两者同时指定时要求同时匹配。模拟一次查 1 至 10 张销售单，逐单检查 `error`、`originalOnly` 和 `lines`，对比剩余需求在两种方案下的数量。查本单实际履约情况用下面的承诺明细。

## 改配置

```bash
oms rules substitution input-schema create
oms rules substitution create --data '{"originalVariantId":"41","substitutes":[{"substituteVariantId":"42","masterUomCode":"EA","substituteUomCode":"EA","ratio":2,"retailerScope":"ALL"}]}' --preview
oms rules substitution update 41 --data @group.json --preview
oms rules substitution set-enabled 51 --enabled false --preview
oms rules substitution delete-substitute 51 --preview
oms rules substitution delete 41 --preview
oms rules substitution set-setting --data '{"preferOriginalItem":true}' --preview
```

- 新建要求该原商品没有规则。更新文件只含完整的 `substitutes` 数组，顺序决定优先级，未列出的条目会删除。每条都写明 `enabled`，省略会启用。
- 同组使用相同原商品单位。每个替代变体与单位的组合只能出现一次。例中 1 个原商品需要 2 个替代品。零售商范围选 `ALL` 或 `SELECTED`：`ALL` 用于全部订单（含不属于任何零售商的订单），`SELECTED` 只用于 `retailerIds` 里零售商的订单，需要非空 `retailerIds`。
- 停用或删除一条用 `substitutes[].id`，示例为 51。删除整组用原商品 ID。商户 `preferOriginalItem=true` 允许为优先发原商品而拆单，false 优先整单发货。
- 核对预览差异，经用户确认后把 `--preview` 换成 `--yes`，再回读。仅做本地输入检查可用 `--dry-run`。

## 试算与回读

```bash
oms sales-orders promise-trial --data '{"retailerId":"30","lines":[{"key":"a","masterVariantId":"41","uomCode":"EA","quantity":4}]}'
oms sales-orders get 11 --fields id,status,promiseOriginalOnly
oms sales-orders fulfillment-promises 11
```

试算一次提交全部拟购行，最多 200 行，按唯一 `key` 对回。新建可传 `retailerId`，不传时按 `salesChannelId` 渠道的默认零售商，都不传按不属于任何零售商算。改单传 `salesOrderId`，保留行带 `salesOrderItemId`。试算不占库存。`RETAILER_REQUIRED` 表示所传零售商停用或不存在，`UNKNOWN` 时数量不可信。`applicable=false` 时请查可售量，不能把返回的零当成库存数量。创建订单可传 `promiseOriginalOnly`，试算和切换策略用 `originalOnly`。

看履约单的 `repromisable` 和行的 `movableQty`、`revision`。只合计 `status=OPEN` 的份额。分清未核供应 PLAIN、原品有货 SUPPLIED、替代 SUBSTITUTE 和欠货 SHORT。替代品的 `coveredQty` 按原品单位，`qty` 和 `executedQty` 按替代品单位。

## 重新承诺

```bash
oms fulfillment-orders repromise 12 --data '{"lines":[{"fulfillmentOrderLineId":"13","expectedRevision":2}]}' --prepare
oms sales-orders promise-original-only 11 --data '{"originalOnly":true,"repromise":true}' --prepare
```

两种操作按用户目标选一项。选行时传履约单 ID 和该单 1 至 500 条不同的履约行，使用刚核对的修订号。选组套组件会带上整组。整单操作必须明确是否同时重算，`repromise=false` 只改开关。即使开关值相同，true 也会尝试重算。

先看准备结果，获准后将 `--prepare` 换成 `--yes`。仅重算尚未动用的数量，已建出库单的份额保持原样。回读修订和已派量。出现版本冲突或写入超时先重新查询，不能自动换成最新修订重试。`redispatchSuggested=true` 时说明需要另行评估重新分仓，未经确认不要执行。
