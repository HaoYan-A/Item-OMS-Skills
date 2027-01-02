# 调拨单

用 `oms transfer-orders` 管理同一商户下两个仓库间的调拨。以下示例中的仓库、变体、商户和调拨单 ID 都要换成实际值。内置助手将 `oms` 后的参数按顺序传给 `oms_cli`，沿用当前租户和商户。

## 找单、页签和执行进度

```bash
oms transfer-orders list --keyword TR-123 --keyword OB-456 --counts
oms transfer-orders list --tab draft --from-location-id 11 --to-location-id 22 --summary
oms transfer-orders list --status APPROVED --status IN_PROGRESS --has-exception true --page 1 --size 20
oms transfer-orders tab-counts
oms transfer-orders get "$ID" --fields transferNo,status,shippingProgress,receivingProgress,exceptionType,exceptionReason
oms transfer-orders get "$ID" --section lines --fields sku,uomCode,plannedQty,shippedQty,acceptedQty,rejectedQty,unreceivedQty
oms transfer-orders legs "$ID"
oms transfer-orders legs "$ID" --section batches --page 1 --size 10
oms transfer-orders timeline "$ID" --page 1 --size 20
```

`--keyword` 模糊匹配调拨单号或出库单号，最多 200 个词，命中任一词即可。`--status`、`--from-location-id`、`--to-location-id` 可重复。先核实商户、两仓和调拨单号，再用 `data[].id` 调用详情或写命令。JSON 里的 ID 请保留十进制字符串。会被 JavaScript 舍入的数量也以字符串返回。

| 页面页签 | CLI 筛选 | 计数口径 |
| --- | --- | --- |
| 全部 | `--tab all` | `total` |
| 草稿 | `--tab draft` | `DRAFT` 和 `PENDING_APPROVAL` |
| 已确认 | `--tab approved` | `APPROVED` |
| 执行中 | `--tab in-progress` | `IN_PROGRESS` |
| 异常 | `--tab exception` | `exceptionCount`，可与各主状态重叠 |
| 已结束 | `--tab closed` | `COMPLETED`、`CLOSED_SHORT` 和 `CANCELLED` |

`--counts` 和 `tab-counts` 都按全商户统计，`byStatus` 中缺少的状态按零处理。`page.total` 只统计本次筛选命中的单。指定具体页签时不要再传 `--status`。`--has-exception false` 关闭异常筛选。

`get` 返回单头和商品行。用相同单位的行核对实际数量，单头合计可能混合多个单位。`legs` 返回出库单 `outboundLeg` 和各发运批次 `batches`，每批按 `externalShipmentId` 配对入库单 `inboundLeg`，其中 `locationId` 是实际收货仓，换过仓的和调入仓不同，`reassigning` 表示正在换仓或换到一半停住。`PAIRED` 表示已配对，`PROPAGATING` 表示仍在传播，`UNPAIRED` 需排查缺单。`companionInbounds` 是配套入库单：建在调出仓，让仓库发得出这张调拨单的货，不是收货单，不计入收货量。可用对应 ID 继续查[出库单](outbound-orders.md)与[入库单](inbound-orders.md)。时间线从早到晚排列，`--page` 和 `--size` 在本地分页。

## 选品与准备草稿

```bash
oms transfer-orders item-candidates --from-location-id 11 --to-location-id 22 --keyword blue --scope AVAILABLE
oms transfer-orders lookup --data '{"codes":["SKU-001","002814"],"fromLocationId":"11","toLocationId":"22"}'
oms transfer-orders input-schema create --summary
oms transfer-orders input-schema create --field 'lines[].quantity'
```

搜索最多返回 50 个变体。停用的商品也会列出并标 `inactive: true`，照样能调拨。草稿和已归档的搜不到，也不能新加到调拨单。选择调出仓后，默认 `AVAILABLE` 限定该仓有可用量，`ALL` 也显示缺货商品。`truncated=true` 时缩小关键词范围。`lookup` 是只读操作，一次最多精确查 200 个 SKU、条码或调出仓货号，忽略大小写。逐个检查 `candidates`，空数组表示未找到，多条时请先消除歧义。组套不可调拨。库存为空表示未知。

从候选复制 `masterVariantId`，并在 `origin.units` 中核对调出仓单位和实际货号。数量按选定单位原样提交，省略 `uomCode` 时由后端在确认时选定调出仓默认单位。同一变体同一单位只能有一行。两仓必须不同，`shippingMethod` 支持 `SP`、`LTL`、`TL`、`WILL_CALL`。调拨数量为 1 至 2147483647 的整数。

下列完整请求可存为 `transfer.json`。

```json
{
  "fromLocationId": "11",
  "toLocationId": "22",
  "shippingMethod": "SP",
  "expectedShipAt": "2026-12-15T10:00:00Z",
  "expectedArrivalAt": "2026-12-17T10:00:00Z",
  "lines": [{"masterVariantId": "2071234567890123456", "quantity": 2, "uomCode": "EA"}]
}
```

```bash
oms transfer-orders create --data @transfer.json --dry-run
oms transfer-orders create --data @transfer.json --idempotency-key transfer-create-001
oms transfer-orders update "$ID" --data @transfer.json --dry-run
oms transfer-orders update "$ID" --data @transfer.json --yes
```

`create` 只建草稿，返回的 `data` 是新 ID。`update` 仅用于 `DRAFT`，**整体替换单头和所有行**，省略的可空字段会清除。编辑前先取最新详情，与完整目标行逐一核对。放弃草稿时使用 `oms transfer-orders delete "$ID" --yes`。发生并发冲突时重新查询并确认变更。

所有写命令都支持 `--dry-run`，返回 `data.steps`，离线预演不会检查实时库存、权限或单据状态。只读宿主允许查询、选品、`input-schema` 和预演。除创建草稿外，实际写入均需确认，非交互环境传 `--yes`。带请求体的命令可用内联 JSON、`@文件`，独立 CLI 还支持 `--data -` 从标准输入读取。写请求自动生成幂等键，或传 `--idempotency-key`。超时后先核实原单，再用原键重试相同请求。新操作使用新键。

## 提审、下发和异常处理

先查 `oms transfer-orders settings`。按 `approvalEnabled` 和当前状态选择一项操作。

| 场景 | 命令 |
| --- | --- |
| 审批关闭，草稿直达确认并下发 | `oms transfer-orders confirm "$ID" --yes` |
| 审批开启，草稿提审 | `oms transfer-orders submit "$ID" --yes` |
| 待审批单批准并下发 | `oms transfer-orders approve "$ID" --yes` |
| 待审批单退回草稿 | `oms transfer-orders reject "$ID" --data '{"reason":"核对数量"}' --yes` |
| 已确认，异常为 `OUTBOUND_REJECTED` 或 `OUTBOUND_FAILED` | `oms transfer-orders retry-dispatch "$ID" --yes` |
| 入库单下发异常 `INBOUND_DISPATCH_FAILED` | `oms transfer-orders retry-inbound-dispatch "$ID" --yes` |
| 有一批货要改到别的仓收，仓库还没开始收 | `oms transfer-orders reassign-inbound "$ID" --data '{"inboundOrderId":"<inboundOrderId>","toLocationId":"33","reason":"CAPACITY_LIMIT"}' --yes` |
| 已确认且尚无发货，申请取消并保留运单 | `oms transfer-orders cancel "$ID" --data '{"cancelShippingOrders":false}' --yes` |
| 仓库没撤成出库单，用户决定强制取消 | `oms transfer-orders cancel "$ID" --data '{"force":true}' --yes` |
| 调拨单已取消，还留着配套入库单 | `oms transfer-orders cancel-companion-inbound "$ID" --data '{"inboundOrderId":"<inboundOrderId>"}' --yes` |
| 已发货与已收货两轴收口，仍有行短收，确认核销 | `oms transfer-orders close-short "$ID" --data '{"shortReasonCode":"LOSS","note":"两仓已核对"}' --yes` |

`approve`、`confirm` 和两端重试遇到 `data=false` 时，CLI 以业务错误 `transfer_dispatch_incomplete` 退出并保留单据 ID、失败方向和幂等键。确认或审批可能已经落库。先查 `get` 和 `legs`，修复对应的下发异常后使用新的重试操作。入库重试只作用于已建出的入库单。

确认或审批时调出仓可用量不够会报错，调拨单停在原状态。把缺的商品、需要量和可用量告诉用户，**用户同意后**才加 `--allow-insufficient-stock` 重发，照常建出库单，仓库可能发不齐。

`reassign-inbound` 一次换一张，`inboundOrderId` 取自 `legs` 的 `batches[].inboundLeg.inboundOrderId`。只有这一批改到新仓收，调拨单上的调入仓不变，也可以换回调出仓。返回成功还要看 `created[].status` 和 `rejected[].reasonCode`，没换成怎么继续见[入库执行](inbound-lifecycle.md)第 5 节。

调出仓失联时，须先线下核实未发货，撤单可能仅在 OMS 本地完成。`cancelShippingOrders=true` 表示出库单实际取消后同步取消关联运单并处理面单，`false` 表示保留，未提供运单选项时传 `--data '{}'`。取消申请受理后，回查状态直到 `CANCELLED` 或发现拒绝异常。仓库拒绝撤单、没有答复或核实不了时，不带 `force` 会报错，调拨单不取消。`force=true` 只在 OMS 取消，仓库可能照样发货，**只有用户明确决定线下与仓库处理时才传**；已经发过货的强制也不能取消。

出库单取消后，系统会自动撤一次配套入库单，仓库没撤成的留着并写进时间线，仍在 `legs` 的 `companionInbounds` 里。问用户是保留，还是用 `cancel-companion-inbound` 再撤；同样可传 `force=true` 只在 OMS 取消，仓库可能照样收货。已开始收货的撤不了。

短收核销只适用于 `IN_PROGRESS`、`shippingProgress=SHIPPED`、`receivingProgress=RECEIVED` 且实发量仍大于接收量加拒收量的行。

商户级开关会影响所有新确认流程。确有变更需求时，先核对 `oms context show`，再用当前商户的数字 ID 执行 `oms transfer-orders settings-update "$MERCHANT_ID" --data '{"approvalEnabled":true}' --yes`，之后重新查询设置。即使关闭开关，已经待审批的单据仍须批准或驳回。
