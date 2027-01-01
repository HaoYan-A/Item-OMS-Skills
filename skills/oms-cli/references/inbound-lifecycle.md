# 入库单创建、修改与仓库处置

命令均挂在 `oms inbound-orders`。ID 必须是字符串。先通过 `list --keyword`、详情和收货仓核对目标；仓库 RN 可能在不同仓重复。写入沿用商户接口，不新增权限。现有端点没有通用请求重放保护：CLI 不发送重放键，拒绝 `--idempotency-key`。超时或断网后先查当前单据，不能盲目重复建单、取消或下发。

内置助手的 `--data` 接受内联 JSON 或 `@工作区文件.json`。在终端运行独立 CLI 时也可以用 `--data -` 从标准输入读取。`--dry-run` 给出离线请求计划 `data.steps`。读取原单或解析名称的步骤带有占位项。只读宿主允许 schema、dry-run、`create --prepare` 和 `edit --preview`。取消、换仓、重试下发、补 RN 需确认，无人值守传 `--yes`。

## 第 1 节 准备与建单

```bash
oms inbound-orders input-schema create
oms inbound-orders create --prepare --location 'APL-SW-01' --data '{"receiptCategory":"PURCHASE","lines":[{"sku":"IPH16P-256-BLK","unit":"Each","quantity":"2.5"}]}'
oms inbound-orders create --location 'APL-SW-01' --data @business-input.json
oms inbound-orders create --data @prepared.json --dry-run
oms inbound-orders create --data @prepared.json
```

`--prepare` 只查询，返回 `data.data` 中可提交的规范化输入、仓库和逐行解析结果。把该规范化对象保存成 `prepared.json` 再提交。也可直接用 `--location` 和业务输入创建，CLI 会执行同样解析。收货仓以精确 ID、编码或名称匹配，须启用、可收货、在线且绑定插件；同名候选不自动挑第一条。插件当前建单能力仍由保存接口裁决。

行可给 OMS `sku`、`masterVariantId`、仓库 `warehouseSku` 或仓库商品档案号 `externalItemId`。多个可选仓库商品时返回候选；使用明确档案号等缩小范围。给 `externalItemId` 的准备流程仍会核对它在所选仓。`uomCode` 是仓库权威单位码，`unit` 可填其精确编码或名称。数量按所选仓库单位原样提交，CLI 不换算。未明确单位时仅沿用唯一已上报默认单位；未上报默认时保持为空，由仓库默认单位处理，不擅自选基础单位。需要确定预计单位时应显式填写并核对。

原始商户请求同样支持，可以不经过准备：

```json
{
  "locationId": "2071234567890123456",
  "receiptCategory": "PURCHASE",
  "poNo": "PO-001",
  "referenceNo": "VERIFIED-INBOUND-001",
  "expectedArrivalAt": "2026-11-22T08:30:00",
  "shippingMethod": "LTL",
  "currency": "USD",
  "lines": [{
    "externalItemId": "ITEM-001",
    "quantity": "2.5",
    "uomCode": "EA",
    "ownerCode": "OWNER",
    "supplierCode": "SUPPLIER",
    "purchasePrice": "12.30",
    "purchasePriceCurrency": "USD"
  }]
}
```

`quantity` 为正数，`quantity` 和 `purchasePrice` 均接受 JSON number 或十进制字符串；高精度输入优先写成 `"12345678901234.123456"`。入库 CLI 在解析原始输入和 API 回包前，也会把可能被 JavaScript Number 舍入的数字保留为字符串。仅改备注时，原行的数量、单价按该精确原值构造 PUT；回读字段同样可能是 decimal string。行还支持货主/供应商主数据 ID、批次、生产日期、效期和备注。给 `ownerId` / `supplierId` 时编码由后端主数据覆盖。币种一致性、仓库商品配对和业务可建条件由后端校验。时间采用 UTC、不带偏移；日期为 `YYYY-MM-DD`。

手工建单可选的收货分类为 `PURCHASE`、`TRANSFER`、`RETURN`、`DIRECT_SHIP_TO_RETAILER`、`DIRECT_SHIP_TO_FACILITY`。省略时默认为 `PURCHASE`，`OTHER` 仅作仓库回报分类兜底。选择 `TRANSFER` 只表达收货用途，不会创建调拨单，调拨流程生成的入库腿来源为 `TRANSFER_ORDER`。

保存立即尝试下发。返回的 `status` / `dispatchStatus` 是建单接口的下发结果，`persistedStatus` 和 `inboundOrder` 来自后续详情回读；不要把二者混为一谈。`PENDING` 可能表示 OMS 已建单、仓库拒单或下发失败；保留 ID 后修正并重试同一张单。`DISPATCHED_PENDING_CONFIRM` 表示仓库已建单而 OMS 回写失败，持久状态仍为 `PENDING`，RN 在 `pendingExternalCode`，应走补写入口，不能重新建单。

## 第 2 节 安全修改

```bash
oms inbound-orders input-schema edit
oms inbound-orders edit "$IB_ID" --data @patch.json --preview
oms inbound-orders edit "$IB_ID" --data @patch.json --dry-run
oms inbound-orders edit "$IB_ID" --data @patch.json
```

```json
{
  "note": "Warehouse verified the new arrival plan",
  "trackingNo": null,
  "lines": [{ "id": "2071234567890123457", "quantity": "4" }],
  "newLines": [{ "externalItemId": "ITEM-002", "quantity": "1", "uomCode": "EA" }],
  "deleteLineIds": ["2071234567890123458"]
}
```

后端 PUT 是全量替换，缺字段会清空、缺行会删除。CLI 先读原单再组完整 PUT：未提供单头字段与行保持原值；`null` 明确清空可空字段；`lines` 仅按已有 ID 改指定字段；加行和删行分别使用 `newLines`、`deleteLineIds`。未知、重复、同时改删的行 ID 均拒绝，至少保留一行。仓库和收货分类不在编辑输入中，换仓见第 5 节。

`--preview` 真实只读，给单头差异、修改/新增/删除行和完整目标请求；提交时仍会重新读单，不能把预览当作锁定快照。手工 `PENDING` 在本地保存；手工 `IN_TRANSIT` 须有 RN、仓库连接正常并支持改单，行变更还须支持行改单。仓库接受后才写 OMS；仓库拒绝或已收货则失败。返回 `true` 表示仓库已受理修改，`false` 同时可能是仅本地保存或无实际变化，输出标记为 `LOCAL_SAVE_OR_NO_CHANGE`。

## 第 3 节 取消与失联处置

```bash
oms inbound-orders cancel "$IB_ID" --reason 'Customer cancelled before receipt' --yes
oms inbound-orders cancel "$IB_ID" --local --reason 'Verified offline: no receipt' --yes
oms inbound-orders cancel "$IB_ID" --warehouse-not-received-confirmed --reason 'Verified offline: no such order' --yes
```

只处理手工单。`PENDING` 在本地取消，不通知仓库；之前的下发没有明确结果（例如超时）时仓库可能已有这张单，会报 `400220049`：可以先 `retry-dispatch`，仓库接单后再取消；重试后仍没接单（包括被拒单）的，请用户和仓库核实没有这张单，再加 `--warehouse-not-received-confirmed`，不要自行代为确认。正常 `IN_TRANSIT` 需仓库支持并受理撤单；已开始收货、已结束或 RN 回写失败挂旗不可取消。失联的 `IN_TRANSIT` 必须先在线下核实仓库尚未收货，再显式 `--local --yes`；CLI 不能替代线下核实，仓库收不到这条本地撤单通知。连接正常或非在途时拒绝 `--local`。

取消原因和 `--warehouse-not-received-confirmed` 走 query 参数，`--local` 是 CLI 确认控制，不是后端请求字段。`preflightCancellationPath` 记录预读时的路径（`PENDING_LOCAL / WAREHOUSE / DISCONNECTED_LOCAL`）；后端按执行当时的连接状态选择路径，连接并发变化可能改变实际分支。终态看 `persistedStatus`，实际处理证据可进一步查时间线。

## 第 4 节 下发重试、补 RN 与主动同步

```bash
oms inbound-orders retry-dispatch "$IB_ID" --yes
oms inbound-orders confirm-external-code "$IB_ID" --yes
oms inbound-orders sync "$IB_ID"
oms inbound-orders get "$IB_ID"
```

重试只对连接正常、`PENDING` 且异常旗为 `REJECTED / FAILED` 的手工单或调拨入库腿开放。它重试同一张单，回执同时保留下发结果、持久状态、RN 和失败原因。

`CONFIRM_WRITEBACK_FAILED` 表示仓库已有单，只有手工单可用本入口将暂存 RN 正式写回并转 `IN_TRANSIT`。补写不接受用户任填 RN；它使用原来暂存的 `pendingExternalCode`。重发可能在仓库建出第二张单，因此 CLI 会阻止此时重试、编辑和取消。

`sync` 调用仓库实时刷新能力，适用于有 RN 的手工单与仓库镜像单；仓库已脱离时不能调用。记着的连接已卸载而仓库当前连接能找到该 RN 时，后端可完成认领。返回 `result.status / lifecycleStatus / occurredAt / lineCount` 是本次仓库拉取摘要，`inboundOrder` 是 OMS 最新回读，快照消化可能仍在继续。若回读实收尚未变化，继续查询，不为等待收货回写重复执行写操作。历史回传查 `sync-records`。

## 第 5 节 换仓

货要改到另一个仓收时用 `reassign`，不要自己取消再重建：OMS 撤掉原仓的单，按原单内容在目标仓建一张新单并下发，外部单号和导入记录跟到新单。

```bash
oms locations list --status active --enabled true --receivable-enabled true
oms inbound-orders reassign "$IB_ID" --to-location "$TARGET_LOCATION_ID" --reason CAPACITY_LIMIT --yes
oms inbound-orders reassign --ids "$IB_ID_1,$IB_ID_2" --to-location "$TARGET_LOCATION_ID" --reason BUSINESS_SCHEDULING --failure-policy AUTO_RETRY --yes
```

只换手工、Excel、接口来的，`PENDING` 或 `IN_TRANSIT` 且还没收货的单。采购、调拨、售后来的单从来源单据换，一次一张，来源单据一起改挂新单：

```bash
oms purchase-arrivals reassign "$ARRIVAL_ID" --data '{"toLocationId":"<newLocationId>","reason":"CAPACITY_LIMIT"}' --yes
oms transfer-orders reassign-inbound "$TRANSFER_ID" --data '{"inboundOrderId":"<inboundOrderId>","toLocationId":"<newLocationId>","reason":"CAPACITY_LIMIT"}' --yes
oms after-sales-orders reassign-return-inbound "$AFTER_SALES_ID" --data '{"toLocationId":"<newLocationId>","reason":"CAPACITY_LIMIT"}' --yes
```

采购单和调拨单上的仓库不变，售后单的退货仓跟着改。这三个命令的其余选项写在 `--data` 里：`failurePolicy`、`remark`、`warehouseNotReceivedConfirmed`。原因可选 `CAPACITY_LIMIT` 原仓收不下、`LOCATION_DISABLED` 仓库停用、`WRONG_LOCATION` 仓库选错、`BUSINESS_SCHEDULING` 业务调度、`CUSTOMER_REQUEST` 客户要求、`OTHER`。`--failure-policy AUTO_RETRY` 只管目标仓下发失败，最多自动重试 3 次。

命令返回成功只表示都处理过了，要逐张看：`created[]` 是发起了的换仓单，`status` 可能是 `FAILED`；`rejected[]` 是没换的，原单没动，`reasonCode` 和 `reason` 说明原因。`OUTCOME_UNKNOWN`（上次下发没有明确结果，原仓可能已有这张单）和 `WAREHOUSE_DISCONNECTED`（原仓已断开，没法通知它撤单）要先请用户和原仓核实它不会收，再逐张加 `--warehouse-not-received-confirmed`（从来源单据换的写 `"warehouseNotReceivedConfirmed": true`）。CLI 不能代替线下核实。

```bash
oms inbound-reassignments list --status FAILED --size 20
oms inbound-reassignments list --inbound-order-id "$IB_ID"
oms inbound-reassignments get "$REASSIGNMENT_ID"
oms inbound-reassignments retry "$REASSIGNMENT_ID" --preview
oms inbound-reassignments retry "$REASSIGNMENT_ID" --yes
oms inbound-reassignments redirect "$REASSIGNMENT_ID" --data '{"toLocationId":"<newLocationId>"}' --preview
oms inbound-reassignments redirect "$REASSIGNMENT_ID" --data '{"toLocationId":"<newLocationId>"}' --yes
oms inbound-reassignments void "$REASSIGNMENT_ID" --yes
```

| `failCode` | 含义 | 怎么继续 |
|---|---|---|
| `PRECHECK_FAILED` | 检查没通过，例如商品在目标仓没有对应货号。原单没动 | 按 `failReason` 处理后 `retry`，或 `redirect` 到别的仓 |
| `SOURCE_CONFIRMATION_REQUIRED` | 说不清原仓有没有这张单，或原仓已断开 | 和原仓核实后 `retry --warehouse-not-received-confirmed`；`redirect` 在输入里写 `"warehouseNotReceivedConfirmed": true` |
| `SOURCE_CANCEL_REJECTED` | 原仓不同意撤单，多半已开始收货。原单照旧 | 和仓库说好后 `retry`；不换了就不用处理 |
| `SOURCE_CANCEL_UNKNOWN` | 不知道原仓撤没撤 | `retry` 会再通知原仓一次 |
| `REPLACE_FAILED` | 原仓不会再收，新单没建出来 | `retry` |
| `DISPATCH_FAILED` | 新单已建，目标仓没接单 | `retry` 只重新下发这张新单，不会再建；要换到别的仓，对新单重新发起换仓 |
| `EXTERNAL_CODE_PENDING` | 目标仓已接单，只差仓库单号 | 对新单 `confirm-external-code` |

`retry` 和 `redirect` 也一样：命令返回成功只表示处理过了，仍要看返回的 `status`，还是 `FAILED` 就按新的 `failCode` 继续。换仓进行中，原单不能修改、取消、重试下发。`redirect` 只在还没有 `newInboundOrderId` 时可用，`void` 只作废还没开始的换仓单。原单或来源单据取消、货不收了，没换成的换仓单会自动变成 `VOIDED`。换仓要当场等两边仓库答复，超时后 OMS 仍会继续做完：先按原单查换仓单，不要重复发起。

## 第 6 节 不确定结果

回读失败不会丢掉原写入结果：响应保留资源 ID、`result`、`readbackError` 与 `nextCommand`。建单网络结果未知时错误保留 `submittedInput`、`creationStatus: UNKNOWN`，用采购/参考号查证是否已建单。其他动作失败保留 `inboundOrderId`；先读持久状态、异常、正式/暂存 RN 和时间线，再判断恢复步骤。HTTP 成功、仓库已受理和 OMS 已收货是不同事实，不能互相替代。
