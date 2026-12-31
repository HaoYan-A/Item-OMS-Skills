# 入库单查询

找单用 `list`，看一张单的状态、收货仓和各 SKU 应收实收用 `get`，查看仓库回传的处理结果用 `sync-records`。示例中的单号、ID、SKU 和日期均需替换。内置助手把 `oms` 后的参数按顺序放入 `oms_cli` 的 `args`，沿用当前租户和商户。

建单、改单、取消、换仓和恢复下发见[入库生命周期](inbound-lifecycle.md)；导入导出、收货确认设置和按单补出通知见[入库运营操作](inbound-operations.md)。仓库镜像单的收货事实由仓库回传；这些查询命令不会确认收货或短收关单。

## 找单、筛选和计数

```bash
oms inbound-orders list --keyword 'IB-20261101-00042' --size 10
oms inbound-orders list --keyword 'RN-1038' --location-id 2070000000000000042
oms inbound-orders list --keyword 'PO-1038' --status IN_TRANSIT
oms inbound-orders list --has-exception true --counts --size 1
oms inbound-orders list --fields id,orderNo,externalCode,locationCode,status --page 2 --size 10
```

列表一行一单，默认给出 OMS ID/单号、仓库 RN、收货仓、来源、分类、状态、预计到货和未清异常。使用 OMS 单号、RN、采购单号或参考号找到候选后，核对收货仓，再取 `data[].id`。**RN 按仓库各自编号，同一个 RN 可以对应不同仓的不同入库单。** `get`、`sync-records` 和旧的单据子命令接收数字 ID，不接收业务单号。

| 筛选 | 参数 |
|---|---|
| 主状态 | `--status PENDING`，可重复；还可选 `IN_TRANSIT / RECEIVING / RECEIVED / CLOSED_SHORT / CANCELLED` |
| 收货仓、收货分类 | `--location-id`、`--receipt-category`，均可重复 |
| 行级货主 | `--owner-id`，命中该单任意一行的货主 |
| 未清异常 | `--has-exception true`；`false` 关闭异常筛选 |
| 预计到货范围 | `--arrival-from`、`--arrival-to`，带时区的 ISO datetime（如 `2026-12-01T00:00:00Z`），不带时区会被拒绝 |
| 输出列与分页 | `--fields`、`--page`、`--size`；字段只在 CLI 裁剪 |

`page.total` 是本次筛选命中的单数。`--counts` 另外读取当前商户的 `counts.total`、`counts.byStatus` 和 `counts.exceptionCount`，不套用本次列表筛选。异常与主状态正交；待接单数量看 `byStatus.PENDING`，未清异常数看 `exceptionCount`。页面“已结束”计数是 `CLOSED_SHORT + CANCELLED`，缺失状态按零；`RECEIVED` 单独计数，不混进“已结束”。旧 `pending-count` 保持可调用，返回的也是未清异常数。

## 一次看状态与各 SKU 应收实收

```text
oms_cli({"args":["inbound-orders","get","2070000000000000101"]})
```

`get` 保留后端单头和原始行，并补出以下视图。独立 CLI 的 `--summary` 可以收窄为主要字段。

| 内容 | 输出与口径 |
|---|---|
| 单据状态和来源 | `status`、`externalStatus`、未清异常、`sourceDocType/sourceDocNo/sourceDocId`、采购/参考号、仓库 RN |
| 收货仓 | `warehouse` 给出仓库 ID、编码、名称、插件安装码及失联原因；也保留单头原字段 |
| 到仓运输 | `transport` 给出运输方式、跟踪号、提单、箱号、拖车、铅封及承运商标识 |
| 作业里程碑 | `milestones` 给出已到场、卸货、开始收货、结束和关单等实际时刻，以及 `arrived / receivingStarted / receiptFinished`。时刻可能乱序；有 `receivedAt` 不代表主状态已经完成 |
| 原始行 | `lines` 保留行 ID、仓库档案号、预计数量/单位和实收累计量/单位。按已保存的主商品 ID 批量查 SKU，`identityStatus` 区分 `verified / unpaired / not_found / unavailable` |
| 换仓 | `reassignment` 是把本单换到别的仓的换仓单：走到哪一步、失败原因、新单号。`reassignedFrom` 是换来本单的换仓单，带原单号。没有为 `null` |
| 商品数量 | `skuQuantities` 按已核实的 OMS SKU 合并拆行；未配对时保留 `warehouseIdentity.locationId/externalItemId`。身份不明的原行单列 |

仓库货号 `lines.warehouseSku` 只有经过收货仓、档案号复核后才补出。跨安装的查名接口只提供候选，不能据其显示货号认定为同一 OMS SKU。`warehouseLookupStatus=verified` 表示已复核，`not_found` 表示未能核实唯一档案，`unavailable` 表示查询失败。

**预计与实收的单位是独立事实。** 同一 SKU 预计 2 箱、实收 18 件时，输出如下；不能直接相减，也不能靠商品当前箱规把历史收货单位补成预计单位。

```json
{
  "sku": "SKU-A",
  "expected": [{ "quantity": "2", "uom": "CS" }],
  "received": [{ "quantity": "18", "uom": "EA" }]
}
```

同 SKU 多行分别在 `expected`、`received` 内按原始单位合计，数量使用十进制字符串。入库 API 原始数字若经 JavaScript Number 会舍入，CLI 在解析前将其保留为字符串，例如 `12345678901234.123456`；消费原始行、流水和回读结果时需接受 number 或 decimal string。已知为零保留 `"0"`；数量为 `null`、单位缺失时，保留带 `lineId` 的原行，不把未知值并进已知零。只有两侧各一种明确且相同的单位、数量齐全时才给 `comparison`；其中 `difference = 实收 − 预计`，`overReceived` 表示是否超收。单头 `totalExpectedQty/totalReceivedQty` 是跨行跨单位的算术粗览，不能用作 SKU 对账依据。收货流水的增量不再加到当前累计实收上。

## 选区块、字段和分页

```bash
oms inbound-orders get 2070000000000000101 --fields orderNo,status,locationCode,skuQuantities
oms inbound-orders get 2070000000000000101 --fields lines.id,lines.sku,lines.receivedQty,lines.receivedUomId
oms inbound-orders get 2070000000000000101 --fields receiptEvents,timeline --page 2 --size 10
oms inbound-orders get 2070000000000000101 --fields lines.receivedLots,lines.snList,lines.receiptQualityStatus,lines.receiptQualityDetails
oms inbound-orders get 2070000000000000101 --fields availableActions
```

`--fields` 支持点路径并保持数组行的对应关系。收货流水 `receiptEvents` 和时间线 `timeline` 只在请求时加载；详情时间线最近在前。`receiptEvents.qtyDelta` 保留负数，用于追查仓库纠正过收。**流水没有保存事件发生时的计量单位**，`receiptEventsUnitStatus=not_recorded` 明示这个限制；不能借用当前行单位给历史负增量贴单位。

`lines` 与 `skuQuantities` 超过 50 条时默认分别返回前 50 条，SKU 始终先按全单计算再切页；关联流水和时间线默认各 10 条。`--page`、`--size` 对本次选择的数组区块分别生效，`pages.<区块>.total` 给该区块总数，`--size -1` 取全部。各区块总数可能不同，某个区块第二页为空并不代表整单没有明细。

查询成功但没有记录返回 `[]`；获取失败返回 `null` 并在 `sectionErrors.<区块>` 说明原因。商品资料查询失败不抹掉原始行或仓库档案身份。`lines=null` 与 `lines=[]` 分别表示未提供行资料和已查到零行。

`availableActions[]` 给出动作、判断依据和 `availability`：`available / unavailable / unknown`。判断使用本单来源、状态、异常、RN、连接状态及当前商户实际插件能力矩阵。能力读不到时，需要该能力的动作是 `unknown`，不能解读为仓库不支持；状态或来源已经不允许的动作仍为 `unavailable`。`reassign` 直接用后端给的结论，`reasonCode` 说明为什么不能换，或该到哪张来源单据上换。这只是查询时的资格判断，实际执行由商户接口裁决。仓库失联的在途手工单可能显示 `path=local-after-offline-verification`，实际取消仍须显式确认已线下核实未收货。

## 看本仓本 RN 的同步记录

```bash
oms inbound-orders sync-records 2070000000000000101
oms inbound-orders sync-records 2070000000000000101 --page 2 --size 10 --fields id,locationId,ingestStatus,rejectReasonCode,rejectReasonMsg
```

CLI 先读本单，以该单的 `locationId + externalCode` 查同步记录，再核对返回记录的仓库、RN 和已有入库单归属。缺 RN 时返回 `reasonCode=RN_MISSING`；已有 RN 却缺收货仓、或返回记录归属不明时，提示先核实，不能把另一仓的同号记录算作本单。

列表保留记录 ID、处理状态、拒绝/失败原因和告警。`sourceOccurredAt` 是仓库业务时刻，`createTime` 是 OMS 接收时刻，`processedAt` 是处理完成时刻。`retryable / retryCount / nextRetryAt` 表示实际调度状态；没有明确时间时不承诺何时自动重试。报文原文、全局列表/汇总、重处理和补仓库码后重放属于 `inbound-receipt-envelopes` 模块（见[运维排障、任务中心与通知插件](ops-diagnostics.md)），使用返回的记录 ID 继续。

## 旧命令与跨单统计

`receipt-events <id>`、`timeline <id>` 继续可用，数组在 CLI 真正分页，默认 10 条，`page.total` 保留全量条数，`--size -1` 取全部。旧 `timeline` 维持接口正序，`receipt-events` 维持发生时间倒序。

某个 SKU 的在途量来自哪几张入库单，用 `oms inventory bucket <商品 ID> IN_TRANSIT` 查（见[库存](inventory.md)）；跨 SKU 统计在途用 OMS SQL。只计算在途或收货中的单，已有实收且两侧单位明确不同的行会跳过。不同单位不能相加。

按月、跨仓或跨单按 SKU、批次、质量统计时，加载 [OMS SQL Skill](../../oms-sql/SKILL.md)，读[入库表结构](../../oms-sql/references/inbound.md)。现势实收从 `inbound_order_line.received_qty/received_uom_id` 取，与单头关联确定仓库和时间口径；若问期间实际发生的增减，则按 `inbound_receipt_event.occurred_at` 查流水。由于流水没有历史单位，不能据它给出可靠的历史分单位净收量。SQL 仍须按当前商户、软删和用户时区后的 UTC 边界限定。
