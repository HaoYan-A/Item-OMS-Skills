# 出库单

出库单有三个查询入口。找单用 `list`，看一张单用 `get`，查仓库报给 OMS 的处理记录用 `sync-records`。示例单号、数字 ID、SKU 和日期均须替换。内置助手把 `oms` 后的参数拆进 `oms_cli` 的 `args`，沿用当前租户和商户。

执行出库操作时按场景打开对应分册。建单先选手工 OTHER 或来自履约单的 SALES，用 `outbound-orders input-schema create --type OTHER` 或 `--type SALES` 查本次输入，`--summary` 提供最小示例，`--field lines.quantity` 可单看一项。单据状态、允许的动作、实际执行结果和后续仓库回传分别核实。 [建单与履约操作](outbound-lifecycle.md) · [运单、面单和附件](outbound-shipping.md) · [导入导出、设置与回传处置](outbound-operations.md)

## 查列表或看计数

```bash
oms outbound-orders list --keyword 'OB-20261101-00042' --size 10
oms outbound-orders list --keyword 'DN-1038' --location-id 2070000000000000042
oms outbound-orders list --status DISPATCHED --work-status PICKING
oms outbound-orders list --has-exception true --counts --size 1
```

`data[]` 是本页基本信息，含出库单号、仓库、仓库单号（DN）、收件人、主状态、作业进度和异常标记。`page.total` 是当前条件的命中数。加 `--counts` 同时返回当前商户的 `counts.total`、`counts.byStatus` 及待处理数 `counts.exceptionCount`。商户计数独立于本次筛选，异常单同时计入其主状态。

- `--keyword` 支持出库单号、FO/SO 单号、上游订单号、仓库 DN/外部 ID、参考号、采购订单号、跟踪号、收件人。英文逗号分隔多个词，任一词命中即可。DN 可能跨仓重复，用仓库核实后取 `data[].id`。
- 可按 `--status`、`--work-status`、`--type`、`--location-id`、`--owner-id`、`--compliance-flag`、`--fraud-recommendation` 筛选。状态、进度、合规和风控支持重复传参。`--from` / `--to` 按 UTC 创建时间筛选，包含两端。
- “待处理”用 `--has-exception true`，“待下发”用 `--status PENDING`。`--has-exception false` 等于关闭异常筛选。列表按创建时间倒序，可用 `--fields` 选列和 `--page`、`--size` 翻页。

## 查出库单详情

```text
oms_cli({"args":["outbound-orders","get","2070000000000000101"]})
```

问“这张单现在怎样、从哪发到哪、发了什么”，用这一次详情查询。基础信息来自单头和出库行。内置助手默认返回以下内容，独立 CLI 的 `--summary` 提供同一视图。

| 详情内容 | 主要输出 |
|---|---|
| 单据与仓库 | `id`、`orderNo`、仓库、仓库 DN、来源销售/履约单、主状态、作业状态、异常原因和预计/实际发货时间 |
| 发货方、收件人 | `shipFrom`、`shipTo` 中已记录的姓名、地址、联系方式。发货仓用 `locationId`、`locationName` |
| 出库行与实发量 | `lines` 给原行及 SKU、货号、单位、应发/分配/拣货/实发量。`skuQuantities` 将同一 OMS SKU 和单位的拆行合计。只有仓库 SKU 时按仓库 SKU 单列，单位不明时保留原行。实发量 `0` 是已知为零，`null` 是数量未报告。已进入发货阶段时，仓库可能未回报分配或拣货数，页面把这两项的零显示为未回报 |
| 物流要求 | `logistics` 中已设置的运输方式、承运商、服务、运费条款、签收、发货窗、加急或允许部分发货等要求 |
| 履约补充信息 | `fulfillment` 中已记录的来源单、参考号/采购单号、装载及提单号、预约时间、拣货/包装/运输说明等 |

用同一个 `get <id> --fields …` 选取页面区块，CLI 负责查询、关联和裁剪。只在问题需要时取以下内容。

| 用户要看 | `--fields` 示例 | 输出 |
|---|---|---|
| 发运信息 | `orderNo,shipments` | 每批实际发运的仓库发货号、时间、数量、装载号、承运商和跟踪号。`shipments.shippingOrder` 按仓库发货号匹配到该批的运单 ID 和单号，同车的多个批次可以是同一张运单。只看箱或行用 `shipments.packages`、`shipments.lines` |
| 运单与面单 | `orderNo,shippingOrders` | CLI 按本单 `orderNo` 查关联物流运单，返回运单号、承运商、跟踪号、订舱状态、面单来源和推仓状态。推仓失败时一并查 `labelPushError` |
| 附件 | `attachments` | 提单/装箱单的文件 ID、名称、类型与推仓结果 |
| 变更记录或操作资格 | `statusEvents` 或 `supportedActions` | 单据事件时间线，或服务端动作可用性及禁用原因 |
| 精确取字段 | `shipTo.city,logistics.shipMethod,lines.sku,lines.shippedQuantity` | 只返回选中的字段，行的对应关系保留 |

```bash
oms outbound-orders get 2070000000000000101 --fields orderNo,status,shipments,shippingOrders,attachments
oms outbound-orders get 2070000000000000101 --fields shipments.externalShipmentId,shipments.shippingOrder.orderNo
```

基础摘要按整单先合计 SKU，原始行与 SKU 汇总超过 50 条时分开分页。关联区块默认各返回 10 条。`pages.<区块>.total` 是对应区块总数，`--page`、`--size` 对本次选择的数组生效。成功查到零条返回 `[]`。批次的 `shippingOrder` 为空时，检查 `sectionErrors`。若其中有 `shipments.shippingOrder`，表示运单查询失败，批次和实发量仍可读。若无这个错误，表示没有匹配到运单。

查序列号或效期要求可选 `lines.requireSerialNumber,lines.expireDateAfter`。这些字段表示单上明确指定的要求，留空时页面还会参考商品当前设置。

## 查仓库同步记录

仓库把状态变化、发货或快照报给 OMS 后，每次接收会产生一条记录。先查“仓库发了什么、OMS 是否处理成功”，失败时再看原因或原文。

```bash
oms outbound-orders sync-records 2070000000000000101
oms outbound-orders sync-records 2070000000000000101 --record 2070000000000000201
oms outbound-orders sync-records 2070000000000000101 --record 2070000000000000201 --pointer /lines/0/sku
```

第一个数字始终是出库单 ID。CLI 用该单的仓库 ID 和 DN 定位。列表在接口返回的最近 200 条内分页，含记录 ID、类型、处理状态及拒绝原因。`sourceOccurredAt` 是仓库事件发生时间，`createTime` 是 OMS 收到记录的时间，`processedAt` 是 OMS 处理到终态的时间。尚无 DN 表示暂时无法关联，已有 DN 但缺仓库时会报告数据问题。`--record` 读取属于这张单的一条记录，给出处理结果和原始 JSON 的顶层键名。`--pointer` 读取实际 JSON 路径，空路径 `''` 表示整份留存原文。长文本默认每段 1,200 字符，`--length` 可选 1 至 2,000。用返回的 `nextOffset` 续读。`rawPayloadTruncated` 和 `rawPayloadUnavailable` 分别表示留存时截断、本次无法取得原文。

判断 OMS 是否还会自动重试时，读 **同一条回传** 的 `retryable`（是否可自动重试）、`retryCount`（已重试次数）和 `nextRetryAt`（下次计划时间）。`retryable=false` 且没有计划时间表示当前没有安排自动重试。`retryable=true` 时只有实际返回的时间才能作为下一次计划。字段缺失时说明调度状态未知。`rejectReasonMsg` 有时是通用提示，单据是否可重新下发另见 `supportedActions`。

## 需要跨单搜索或统计时用 SQL

按行 SKU/批次找单、跨仓分组、追多表或汇总一段时间的数据时，加载 `oms-sql`，读其 `references/outbound.md`。SQL 走 `oms sql` 或 `oms_cli({"args":["sql","SELECT …"]})`。网关自动按当前商户隔离。各参与表过滤 `deleted = 0`，按用户时区先换算 UTC 时间边界。 按 SKU 跨单时定位分册中的 `outbound_order` 与 `outbound_order_line` 两节。单号、状态取单头的 `order_no`、`status`，SKU 取行的 `sku`，关联键是 `l.outbound_order_id = o.id`。

下面按 SKU 找出一个时间段内创建的未清异常出库单。用 `EXISTS` 保证同一单多行命中时仍只返回一张单。

```sql
SELECT o.id, o.order_no, o.location_id, o.status, o.work_status, o.exception_code
FROM outbound_order o
WHERE o.deleted = 0 AND o.exception_flag = 1
  AND o.create_time >= '2026-11-01' AND o.create_time < '2026-11-08'
  AND EXISTS (
    SELECT 1 FROM outbound_order_line l
    WHERE l.outbound_order_id = o.id AND l.deleted = 0 AND l.sku = 'SKU-42'
  )
ORDER BY o.create_time DESC, o.id DESC
LIMIT 50
```

统计各仓按主状态的单量时，直接数单头，避免行数或发货批次放大计数。

```sql
SELECT location_id, status, COUNT(*) AS order_count
FROM outbound_order
WHERE deleted = 0 AND create_time >= '2026-11-01' AND create_time < '2026-11-08'
GROUP BY location_id, status
ORDER BY location_id, status
```

SQL 结果先检查 `data.ok` 和 `data.status`。`limitReached=true` 时收窄范围或分组。命中单据后可拿 `id` 回到详情。`oms-sql` 未随宿主安装时，仅用已核实的表和字段，普通查询沿用上表命令。
