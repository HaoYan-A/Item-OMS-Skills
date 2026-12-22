# 出库单建单、修改与执行

命令挂在 `oms outbound-orders`。所有 ID 都按字符串处理，先查询确认租户、商户、仓库和单据；不按名称自动选第一条。`--data` 支持内联 JSON、`@file.json` 和 `-` 标准输入。`--dry-run` 完全不请求服务端，返回 `data.steps`；含读后合并的计划会明确标出依赖和占位字段，不能原样当实际请求重放。

危险操作在无人值守时需 `--yes`。只读宿主拒绝真实写入，允许离线 schema、dry-run 和 `revise-lines --preview`。出库写操作没有请求重放保证，不发送重放键，并拒绝 `--idempotency-key`。用服务端返回的 `supportedActions` 判断当前单据的操作资格。执行失败时返回具体原因。

## 第 1 节 选仓与选品

```bash
oms locations fulfillment-eligible
oms locations get "$LOCATION_ID"
oms catalog variants --keyword 'SKU-A'
oms catalog variant-locations "$VARIANT_ID"
oms catalog variant-inventory "$VARIANT_ID"
oms inventory by-location "$LOCATION_ID" --keyword 'SKU-A'
oms inventory location-items --installation-code "$INSTALLATION_CODE" --keyword 'SKU-A'
oms catalog unlinked-location-items --location-id "$LOCATION_ID" --keyword 'SKU-A'
oms fulfillment-orders list --keyword 'FO-001'
oms fulfillment-orders get "$FO_ID"
oms fulfillment-orders uom-preview "$FO_ID" --location-id "$LOCATION_ID"
```

OTHER 可选择已配对的 OMS 商品（填 `masterVariantId`、已确认的 `warehouseSku`）或未配对的仓库商品（只填 `warehouseSku`）。数量按选定仓库出库单位填写。库存和单位必须从候选核实，不把 OMS 基准单位数量当仓库箱数。多个同码或同名候选先返回候选供选择。销售建单只消费已确认的履约行 ID；履约单需处于 `PENDING` 或 `IN_FULFILLMENT`，核对可派数量及 UOM 预览。

## 第 2 节 创建 OTHER 与 SALES

两种建单走不同业务接口，分别查询输入契约：

```bash
oms outbound-orders input-schema create --type OTHER
oms outbound-orders input-schema create --type SALES
oms outbound-orders create --type OTHER --data @other.json --dry-run
oms outbound-orders create --type OTHER --data @other.json
oms outbound-orders create --type SALES --fulfillment-order-id "$FO_ID" --data @sales.json --dry-run
oms outbound-orders create --type SALES --fulfillment-order-id "$FO_ID" --data @sales.json
oms outbound-orders create --prepare --type OTHER --location 'APL-SW-01' --data '{"shipMethod":"SP","lines":[{"sku":"IPH16P-256-BLK","unit":"Each","quantity":2}]}'
oms outbound-orders create --prepare --type SALES --location 'APL-SW-01' --fulfillment-order 'FO-001' --data '{"lines":[{"sku":"IPH16P-256-BLK","unit":"EA","quantity":1}]}'
oms outbound-orders create --type OTHER --location 'APL-SW-01' --data @business-input.json
```

`--prepare` 真实只读，按完整仓库 ID、编码或名称、履约单号、SKU 和单位查询候选，返回 `data.data` 里的规范化输入及 SALES 的 `fulfillmentOrderId`。多个候选不会默认挑第一条；冲突、找不到商品、单位换算不确定时返回问题与候选。库存不足以 `warnings` 提示。取出规范化输入保存为 JSON 后按 `nextCommand` 创建，或直接用业务引用参数创建；实际创建的准备提示位于 `preparedWarnings`，不会误送进业务请求体。`--prepare` 与 `--dry-run` 互斥；业务引用的离线 dry-run 会明确保留 `$unresolvedReferences`，需要真实 prepare 后才能得到可提交 ID。

`other.json` 最小示例（用查到的真实 ID、仓库 SKU 和单位替换）：

```json
{
  "locationId": "2071234567890123456",
  "shipMethod": "SP",
  "lines": [{ "warehouseSku": "SKU-A", "uomCode": "EA", "quantity": 2 }],
  "shipTo": { "name": "Test Buyer", "country": "US", "city": "Boston", "street": "100 Test St", "postalCode": "02108" },
  "remark": "Verified manual order"
}
```

运输方式为 `SP`、`LTL`、`TL` 或 `WILL_CALL`。时间窗为 UTC，例如 `2026-11-22T08:30:00`；批次、最低效期、指定到期日、序列号要求和行级 ERP 扩展见 schema。提单/装箱单可直接附 PDF：`attachments: [{"documentType":"PACKING_LIST","file":"samples/packing.pdf"}]`。已有文件可改用 `{"documentType":"BOL","fileId":"..."}`，每份必须在 `file` 与 `fileId` 中二选一，最多 10 份。`file` 可以是路径、网址或 base64，见 [传文件](file-sources.md)。CLI 先验证所有 PDF（非空、每份不超过 10 MiB），再上传并用文件 ID 建单。`--prepare` 的结果带 `fileNote` 时，表示 `data` 里的网址参数或 base64 已省略，提交前把原来的 `file` 填回去。已上传文件会在成功响应和后续失败中保留为 `uploadedAttachments`；建单结果未知时保留 `submittedInput` 与上传文件 ID，先按业务参考和当前状态查单，不能重新上传后盲目再建。面单属于运单，不能放入附件数组。

OTHER 如需建单后挂自有面单，可增加：

```json
{
  "manualLabels": {
    "labelFormat": "PDF_4X6",
    "labels": [{ "file": "samples/label.pdf", "trackingNo": "TRACK-001" }]
  }
}
```

文件会在建单前校验，建单成功后才建立/复用运单并上传。普通本地 CLI 可使用绝对路径；受限执行环境使用工作目录内的相对路径。失败不回滚出库单：错误保留 `outboundOrderId`、已知的 `shippingOrderId`、`created`、`uploadedAttachments` 和 `pendingFiles`，按已有 ID 补传，不能重新创建一张出库单。

`sales.json` 示例：

```json
{
  "locationId": "2071234567890123456",
  "lines": [{ "fulfillmentOrderLineId": "2071234567890123457", "quantity": 1 }],
  "allowPartialShipment": true
}
```

销售建单沿用上游收件资料，不支持随单上传。省略 `lotNo` 沿用履约行，显式空串表示本次不指定批次。两类创建都返回服务端的 `outboundOrderId`、`outboundOrderNo`、`status`；再用 `get` 核对 DN 与异常。

## 第 3 节 修改信息与完整目标行清单

```bash
oms outbound-orders input-schema edit
oms outbound-orders edit "$OB_ID" --data '{"shipTo":{"phone":"+1 555 0100"},"remark":null}' --dry-run
oms outbound-orders edit "$OB_ID" --data '{"shipTo":{"phone":"+1 555 0100"},"remark":null}'
oms outbound-orders edit "$OB_ID" --data '{"lines":[{"id":"2071234567890123457","extras":{"buyerItemId":"BUYER-A"}}]}'
```

`edit` 先读原单，再组装后端需要的全量下发信息。未提供字段保留；显式 `null` 清空字段或整组。收件信息、头级 ERP 组以及本次修改行的 ERP 扩展会读后合并，其他行不变。它不改数量、SKU 或仓库。PENDING 只保存，DISPATCHED 在可编辑阶段可能向仓库发改单；看返回的实际状态和 `warehouseAmendmentRequested`。

行修订必须给**完整目标**，现有行在 `lines` 中缺席就是删除。先真实只读预览，再提交同一份 JSON：

```bash
oms outbound-orders get "$OB_ID" --fields status,lines,supportedActions
oms outbound-orders input-schema revise-lines
oms outbound-orders revise-lines "$OB_ID" --data @target-lines.json --preview
oms outbound-orders revise-lines "$OB_ID" --data @target-lines.json --dry-run
oms outbound-orders revise-lines "$OB_ID" --data @target-lines.json --yes
```

```json
{
  "lines": [{ "lineId": "2071234567890123457", "quantity": 1 }],
  "newLines": [{ "warehouseSku": "SKU-NEW", "uomCode": "EA", "quantity": 2 }],
  "reason": "Customer verified the reduced quantity"
}
```

`--preview` 仅查询并返回 `changes.changed/removed/added`，只读宿主可用；`--dry-run` 仅给无网络计划，两者不可并用。至少保留或新增一行；销售履约来源原行只能减量。已下发单可能先撤仓再以同一单号重下，响应后仍可能是 `CANCEL_REQUESTED` 或修改重下中，不能当最终完成。

## 第 4 节 下发、挂起、恢复与取消

```bash
oms outbound-orders retry-dispatch "$OB_ID" --yes
oms outbound-orders retry-dispatch "$OB_ID" --reason 'Warehouse approved shipment after deadline' --yes
oms outbound-orders confirm-external-code "$OB_ID"
oms outbound-orders sync "$OB_ID"
oms outbound-orders hold "$OB_ID" --reason 'Warehouse verification pending' --yes
oms outbound-orders resume "$OB_ID" --yes
oms outbound-orders get "$OB_ID" --fields status,heldAt,supportedActions
oms outbound-orders resume "$OB_ID" --confirmed-offline --expected-held-at "$VERIFIED_HELD_AT" --reason 'Verified with warehouse supervisor' --yes
oms outbound-orders cancel "$OB_ID" --reason 'Customer cancelled' --keep-shipping-orders --yes
oms outbound-orders cancel "$OB_ID" --cancel-shipping-orders --yes
oms outbound-orders cancel --local --ids "$OB_ID_1,$OB_ID_2" --reason 'Disconnected warehouse verified unshipped' --yes
```

`SHIP_NO_LATER_PASSED` 与 `CANCEL_AFTER_PASSED` 都要求 `retry-dispatch --reason`，原因落服务端迟发依据。暂存 DN 回写失败应选 `confirm-external-code`，重发可能让仓库再建一张单。`sync` 是实时查询仓库，历史报文走 `sync-records`。

`resume` 只有服务端 `result.status=CONFIRMED` 才表示恢复完成。线下恢复确认需先核实本次挂起，保存 `heldAt`，用 `--expected-held-at` 提交该 UTC 毫秒或 UTC 时间；CLI 和服务端都会防止旧核实记录解除新的挂起。状态未定时继续查详情。

取消只对主来源为 OUTBOUND 且状态 CREATED 的关联运单给选择。未显式选择时普通单默认取消这些运单并处理面单，失联仓默认保留；没有可选运单就省略该请求字段。实际出库取消后才处理运单，购买面单可能触发承运商作废/退款。`--cancel-shipping-orders` 与 `--keep-shipping-orders` 互斥。取消响应 `PROCESSING` 是受理中，继续读取实际状态。即使出库已 `CONFIRMED`，关联运单仍可能等待异步处理；实际选择 CANCEL 时，`shippingCancellation` 按运单 ID 给出已取消、待处理或未知及下一条只读命令，回查失败不会抹掉出库取消结果，也不能据此重跑取消。

批量 `--local` 每次最多 20 张，仅处理已核实未发货的失联仓单，状态限 PENDING、DISPATCHED、ON_HOLD、CANCEL_REQUESTED，排除仓库直建镜像和合并主单。仓库收不到撤单通知。响应逐单给跳过或错误，并给 `pendingIds`，不能只数 HTTP 成功。若宿主超时，先按恢复回执中的 `unconfirmedIds` 和 `remainingIds` 逐单查当前状态；没有回执时查原输入的全部 ID，不能直接重跑整批。

## 第 5 节 合并与换仓

```bash
oms outbound-orders merge --ids "$OB_ID_1,$OB_ID_2" --inherit-policy OLDEST --remark-inherit-policy CLEAN --yes
oms outbound-orders release-merge-hold "$OB_ID" --yes
oms outbound-orders dissolve "$MASTER_ID" --yes
oms outbound-orders reassign "$OB_ID" --to-location "$TARGET_LOCATION_ID" --reason INSUFFICIENT_STOCK --failure-policy MANUAL --yes
oms outbound-orders reassign --ids "$OB_ID_1,$OB_ID_2" --to-location "$TARGET_LOCATION_ID" --reason CUSTOMER_REQUEST --failure-policy AUTO_RETRY --yes
oms outbound-orders reassign "$OB_ID" --to-location "$TARGET_LOCATION_ID" --skip-stock-check --yes
```

合并为 2–20 张同仓、同类型、同运输方式、相同地址的 PENDING 单，服务端全部合格才建主单。继承策略 OLDEST、NEWEST 或 CLEAN，备注附件可单独指定；看 `rejected`，建主单后另看下发结果。`release-merge-hold` 适用于仍在等待池的单；`dissolve` 适用于未下发的合并主单，返回来源单与逐单回读结果。解散可能已经恢复来源，随后才在重派来源单时失败；CLI 会保留原错误，并在 `error.data` 返回解散前来源 ID、主单与每张来源的回读、可观察到的 `restoredOrderIds`、`partialSuccess` 和 `unresolvedOrderIds`。`partialSuccess:null` 表示回读证据仍不足。错误中的 `doNotRepeatDissolve:true` 必须遵守：按已观察状态处理来源派发问题，不要重试已取消的主单。

换仓返回 `created/rejected`，一张失败不回滚其他单；`followUp` 给换仓记录路径，原仓撤单和目标仓下发可异步继续。原因还支持 LEAD_TIME、SHIPPING_COST、LOCATION_DISABLED、OTHER。失败策略默认 MANUAL，单张才可 `--skip-stock-check`。原仓断连前先核实未发货；指定批次需核实目标仓存在相同批次。目标仓必须从 `locations fulfillment-eligible` 选择。换仓发起后的进度追踪、失败重试、改派新仓与作废请使用 `oms outbound-reassignments list/get/retry/redirect/void`（详见[独立运单、物流追踪与换仓单](shipping-orders.md)第 5 节）。

## 第 6 节 发货凭证、短装与托盘

```bash
oms outbound-orders input-schema record-shipment
oms outbound-orders record-shipment "$OB_ID" --data @shipment.json --yes
oms outbound-orders close-short "$OB_ID" --reason 'Warehouse confirmed no further shipment' --yes
oms outbound-orders get "$OB_ID" --fields shipments
oms outbound-orders input-schema record-pallets
oms outbound-orders record-pallets "$OB_ID" --shipment "$SHIPMENT_ID" --data @pallets.json --yes
oms outbound-orders release-without-label "$OB_ID" --yes
```

补录发货仅用于 `SHIPMENT_EVIDENCE_MISSING`。输入真实 `externalShipmentId`、UTC `shippedAt`、`reason`，以及 `lines: [{outboundOrderLineId,quantity,uomCode}]`。数量为正整数，单位须与出库行一致；会推进履约。`newlyRecorded=false` 表示该发货号此前已入账，不是新入账失败。返回匹配发运与各行累计实发。

短装关闭仅适用 PARTIALLY_SHIPPED；关闭后状态 CLOSED_SHORT，剩余量不会冒充已发量。

`pallets.json` 为 `{"pallets":[{"sscc":"000123456789012343","packageNo":"PALLET-1","cartonIds":["2071234567890123457"]}]}`。所选箱必须是本批次已有的顶层未归托箱，一箱只能属于一个托盘。保存后重读包装树，不改变实发数量。

`release-without-label` 只用于 ON_HOLD + AWAITING_LABEL，尝试直接下发，由仓库照常出面单。响应后查实际 DN 与异常。

## 第 7 节 部分成功与异步结果

写操作返回 `result` 和尽可能读取的 `outboundOrder`。回读失败会保留写入结果、资源 ID、`readbackError` 与 `nextCommand`，不能为补取详情重跑写操作。批量结果看每一条 rejected/skipped/failed；断网导致请求结果未知时，按业务号、已知资源 ID、任务和当前状态核实，再针对尚未完成的步骤恢复。出库请求键不会阻止重复建单、上传或购买；补录发货按仓库发货号去重属于该业务自己的契约。不要把 HTTP 成功、撤单受理、推仓入队或恢复待核实解释为最终完成。
