# 销售订单履约与发货

先用 `sales-orders get <id>` 了解订单、履约单、出库摘要、发货记录与未履约行。规则原因需要时读 `fulfillment-diagnosis`。不要凭状态名猜一个操作是否可用。

每个资源用自己的 `input-schema` 查输入。下面几项涵盖批次、实发和渠道改单，使用 `--summary` 查看必填与示例，再用 `--field` 取嵌套字段。

| 要做的事 | 查输入的命令 | 执行后核对 |
|---|---|---|
| 新建人工承诺 | `sales-orders input-schema commitment.create --field batches` | 每批行 ID、数量、日期、请求键和剩余可承诺量 |
| 调整未派批次 | `fulfillment-orders input-schema edit-commitment` | 当前批次版本、数量及放行时间 |
| 手工登记发货 | `fulfillment-orders input-schema manual-fulfill --summary` | 履约行实发数量、发货台账与跟踪号 |
| 完成线下变更处置 | `fulfillment-orders input-schema resolve-change` | 以变更请求 ID 执行并核对状态、处理备注 |
| 修改渠道发货跟踪 | `sales-orders input-schema shipment.update-tracking` | 新跟踪号、保留的承运商和渠道回传状态 |
| 接受客户改单 | `sales-orders input-schema change.accept` | 实际裁决、执行状态、差异和仓库执行项 |

商品缺货时，用 `sales-orders fulfillment-promises <id>` 核对原商品、替代品和欠货各承担多少。试算、只用原商品和重新承诺见[缺货替代与履约承诺](rules-substitution.md)。下文的人工承诺管理批次、数量和日期。

## 第 1 节 履约承诺与准入

承诺日期使用 UTC 时间或带时区偏移的 ISO 时间。人工承诺先读上下文，复制返回的版本、行 ID 和剩余数量。`commitment create` 能一次创建多个批次，并会填入当前版本与新 UUID。需要恢复结果未知的相同请求时，保留输出中的 `requestKey` 与每个 `batchKey`。

```bash
oms sales-orders commitment context 2070000000000000001
oms sales-orders commitment create 2070000000000000001 --data @commitment.json
oms sales-orders fulfillment reevaluate 2070000000000000001
oms sales-orders fulfillment force 2070000000000000001 --item 2070000000000000101 --reason 'approved exception' --yes
oms sales-orders fulfillment revoke 2070000000000000001 --item 2070000000000000101 --yes
```

`fulfillment force` 不带 `--item` 时是整单豁免，带一个或多个 `--item` 时只放行 HELD 行。两者都不跳过商品映射、单位或收货地址等必需事实。订单已关闭或取消时不要强制或重算。

`fulfillment-orders edit-commitment <foId>` 只适合没有活跃出库单且尚未派出的批次。`release` 只在承诺到达 releaseAt 后可用。先用 `fulfillment-orders get <foId>` 读取当前状态与 version。

## 第 2 节 履约单与发货记录

```bash
oms fulfillment-orders get 2070000000000000101
oms fulfillment-orders manual-fulfill 2070000000000000101 --data @shipment.json --yes
oms fulfillment-orders cancel-remaining 2070000000000000101 --preview
oms fulfillment-orders cancel-remaining 2070000000000000101 --partial-bundle-settlement NOT_SHIPPED --yes
oms sales-orders shipment update-tracking 2070000000000000001 --shipment 2070000000000000301 --data @tracking.json --yes
oms sales-orders shipment resync 2070000000000000001 --shipment 2070000000000000301 --yes
```

手动发货只适用于没有活跃出库单的履约单。取消剩余量前先执行 `cancel-remaining --preview`。若响应含 partialBundles，选择 `NOT_SHIPPED` 或 `SHIPPED`，让组套结算事实明确。发货台账 `update-tracking` 只需提供要改动的字段。显式 `null` 清空该字段，CLI 会在提交前补齐其余当前字段。`cancel-channel` 会撤销渠道侧发货，需 `--yes`。

`fulfillment-orders why <foId>` 查询最新分仓决定，`activity <foId>` 查看批次事件和关联变更。用 `change-requests <foId>` 找到请求，再将请求 ID 传给 `change-request` 或 `resolve-change`。异常批次可用 `recover`，需要重新分仓用 `redispatch`。取消整批用 `cancel`，有关联运单时用 `--keep-shipping-orders` 或 `--cancel-shipping-orders` 明确处置。

核对渠道时一起看 `channelSyncStatus`、`channelFulfillmentId`、`channelSyncedAt` 和 `channelSyncDeliveryStatus`。前三项描述已收到的业务回执，最后一项描述最近一次对应事件的投递。重复投递可能得到不同结果。已经有成功回执时，应先核对具体哪次投递失败，再决定是否重传。`channelSyncRetryable` 表示服务端当前允许重试。

## 第 3 节 渠道改单和问题

`sales-orders changes <id>` 返回每项变更的最新 `evaluationRevision` 与状态。用 `--change <changeId>` 读取单条的商品行、差异与执行明细。接受时传当前评估版本。驳回已知基线的请求也需要版本，基线未知时可只传原因。

在 `sales-orders change` 下，`reevaluate` 按当前订单重评，`retry` 重试执行。仓库遇阻时，`release-as-is` 要求指定 effectId，`reject-accepted` 要求改拒绝的原因。发货后新增需求用 `arrange-shipment`，线下结案用 `resolve-offline` 写明处理结果。每项 JSON 结构可用 `sales-orders input-schema change.<动作>` 查询。

```bash
oms sales-orders changes 2070000000000000001
oms sales-orders change accept 2070000000000000001 --data '{"changeId":"2070000000000000201","evaluationRevision":3}' --yes
oms sales-orders problems 2070000000000000001
oms sales-orders problem act 2070000000000000001 --key '...' --effect-id '...' --action RETRY_CHANNEL_CANCEL --yes
```

`problems` 合并订单问题和运单面单待办。任一来源加载失败会在 `sectionErrors` 中报告，同时保留另一来源结果。执行 `problem act` 前会重新读取问题，并核对 key、effectId 和 action 仍然 enabled。能在当前模块完成的动作直接执行。归属出库、运单、商品映射或跳转页面的动作会返回可直接使用的参数数组 `nextArgs` 或目标页面，按该命令继续。

渠道面单首次获取、物流询价购买、自动购单重试、面单本地作废和购买核实属于 `outbound-orders label` 或 `shipping-orders label`。不要将渠道面单获取与物流连接询价购买混为同一操作。
