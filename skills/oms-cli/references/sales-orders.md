# 销售订单

用户问“这张单怎样了，每个 SKU 发了多少”，先按单号找单，再一次读取订单详情。已知销售订单 ID 时直接从第二步开始。

```bash
oms sales-orders list --keyword SO-001 --size 10
oms sales-orders get "$SO_ID" --summary
oms sales-orders get "$SO_ID" --fields lines,skuQuantities,outbounds,shipments
```

## 找单和待办

`list` 可按订单号、渠道单号、买家姓名和电话、SKU 搜索，支持渠道、客户、下单时间、支付、订单及履约状态、异常类型、渠道回传、取消范围和人工裁决。支付状态 `--financial-status` 只认小写：`pending`、`unpaid`、`authorized`、`partially_paid`、`paid`、`partially_refunded`、`refunded`、`voided`，传大写会返回 0 单。时间边界用带时区的 ISO 时间。多个待办类型取并集，然后与其余条件交叉筛选。待办查询按页面口径省略履约决策筛选。内置助手默认返回列表摘要，独立终端可传 `--summary`。

```bash
oms sales-orders list --tab todo --counts --size 10
oms sales-orders list --pending-action-type AWAITING_WAREHOUSE --size 5
oms sales-orders list --fulfillment-status PARTIALLY_FULFILLED --channel-sync-status FAILED
oms sales-orders list --cancel-scope OMS_ONLY --review-verdict REJECTED
```

五类待办是 `PENDING_REVIEW`、`ORDER_CHANGE_PENDING`、`ORDER_CHANGE_DIFFERENCE`、`FULFILLMENT_EXCEPTION`、`AWAITING_WAREHOUSE`。“等仓库处理”与“履约异常”可能指同一张单。`page.total` 是当前筛选的订单数。`--counts` 另外返回整个商户的 all、pending、draft、confirmed、closed、cancelled，pending 已按订单去重。

## 问每一行或每个 SKU 的数量

`get` 用销售行 ID 对齐订单与履约事实。内置助手自动获取紧凑视图。订单行的单位和发货目的地都保留在明细中。

| 输出 | 业务含义 |
|---|---|
| `lines[].orderedQuantity / cancelledQuantity / refundedQuantity` | 下单、取消和退款数量 |
| `effectiveDemand` | 服务端计算的当前有效需求，含取消剩余后生效的需求上限 |
| `fulfilledQuantity` | 原销售单位的已履约量，含后端归属的渠道独立发货 |
| `committedQuantity / remainingQuantity` | 已承诺量、当前还可承诺的量 |
| `dispatchedQuantity` | 商品行上已有的派单覆盖量 |
| `skuQuantities` | 按 SKU 和销售单位汇总。单位或 SKU 缺失时单行列出 |
| `batches / outbounds / shipments` | 履约批次、关联仓库和出库单、发货台账。台账状态与渠道回传状态分别读取 |

问仓库实际发出的组件或箱数时，从 `outbounds[].id` 进入 `outbound-orders get <id> --fields lines,skuQuantities,shipments`。查看渠道履约和仓库发货的合并关系可选 `sales-orders get <id> --fields shipments`。保留业务定义的库存单位，不把箱、套和件相加。

同一张单有渠道自发、仓库出库或组套拆件时，用下面的字段关联销售行、实物组件和发货台账。

```bash
oms sales-orders get "$SO_ID" --fields lines,fulfillmentLines,shipments.sourceType,shipments.fulfillmentOrderId,shipments.lines --size 20
```

`fulfillmentLines[].salesOrderItemId` 对应 `lines[].id`，每个组件保留批次、SKU、原单位、基准单位及 `fulfilledQty`。`shipments[].lines` 提供该次实际登记的 SKU、数量、单位和外部订单行号，可与销售行的 `externalItemId` 对照。一套按已发结算时，未发的组件仍能显示为零。

按需读取 `addresses,shipping,payments,refunds,attachments,attachmentContext,shippingOrders,changes,events,envelopes`。`--fields` 可选嵌套字段。长列表按区块分页，读取 `pages.<区块>.nextPage` 并传 `--page` 和 `--size` 续读。`sectionErrors` 表示对应来源未取到，未知数量不能当作零。独立 `payments/refunds/envelopes/exception-details <id>` 也可分页。

## 审核与收付款

```bash
oms sales-orders review approve "$SO_ID" --preview
oms sales-orders review approve "$SO_ID" --yes
oms sales-orders review reject "$SO_ID" --reason '买家确认撤单' --yes
oms sales-orders review approve --ids "$SO_A,$SO_B" --follow --yes
oms sales-orders review approve --task "$TASK_ID" --item-status FAILED
oms sales-orders input-schema payment.add --summary
oms sales-orders payment add "$SO_ID" --data '{"direction":"PAYMENT","amount":"29.95","paymentMethod":"BANK_TRANSFER"}' --yes
oms sales-orders payment add "$SO_ID" --data '{"direction":"REFUND","amount":"10.00","paymentMethod":"BANK_TRANSFER"}' --yes
oms sales-orders payment void "$SO_ID" --transaction "$TXN_ID" --yes
oms sales-orders payment set-status "$SO_ID" --status refunded --yes
```

待审核单的规则建议看 reviewResult 和 reviewReason，人工裁决看 reviewVerdict。审核通过后查 fulfillmentDecisionStatus、fulfillmentStatus 和 batches，分清实际建批、等待人工承诺和规则拦截。驳回会取消整单。批量审核每次最多 1,000 个明确选择的 ID，任务终态后查看每项结果。规则配置与规则执行记录见[订单审核规则](rules-review.md)。

手工单可登记 PAYMENT 或 REFUND 流水、作废有效流水或标记财务状态。金额取订单币种。已完成、已取消的单不能再收款，仍可登记 REFUND；已发货或已完成的单只允许退款类财务状态。最多能退的金额看 `get "$SO_ID" --fields refundableAmount`，只算直接登记在订单上的钱，从发票收的钱到红冲单或收款单上退。待收 = `receivableAmount` − `paidAmount` + `refundedAmount`，负数是多收。退款单是业务单据，到账金额从未作废的退款流水核实。`payment add` 自动带防重复编号（回显在 `meta.idempotency_key`）：超时后先用支付流水和外部交易号回查，要重试就带 `--idempotency-key <原编号>` 重发同样的内容，不会记两笔。`payment void`、`payment set-status` 不带编号，超时后只回查。

建单改地址、恢复订单和快建商品见[建单与生命周期](sales-lifecycle.md)。处理客户改单、批次和仓库异常见[履约与变更](sales-fulfillment.md)。文件和渠道同步见[附件与导入导出](sales-files.md)。跨订单的销售额、退款、发货时效或 SKU 趋势用 oms-sql 的 sales、fulfillment 字典做只读统计。
