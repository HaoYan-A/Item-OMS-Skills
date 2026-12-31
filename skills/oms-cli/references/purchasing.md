# 采购单、到货批次与收货验收

采购单用 `oms purchase-orders`，到货批次用 `oms purchase-arrivals`，供货关系和整份阶梯价见[商品供货关系](product-suppliers.md)。CLI 通过当前登录用户访问所选租户和商户。下文 ID 均为示例，实际执行前用查询结果替换。雪花 ID 用十进制字符串，金额和高精度数量建议加引号。

先用 `input-schema` 查看字段和示例。`--data` 接受内联 JSON、`@文件.json`，独立终端还支持 `-` 从标准输入读取。`--dry-run` 只列离线计划，`--preview` 会读实时单据或价格，二者互斥。只读环境可以查询、预览和查看计划。实际写入前须核对目标、金额、数量、版本和影响范围，确认后用 `--yes`。CLI 给真实写请求发送幂等键，输出的 `meta.idempotency_key` 可供查证。仅对同一请求复用 `--idempotency-key`。超时、断网或 `readbackError` 时先查详情与时间线，避免重复建单或下发。

## 第 1 节 查单、选品和取价

```bash
oms purchase-orders list --keyword PO-001 --keyword Acme --status ORDERED --supplier-id 11 --warehouse-id 12 --arrival-from 2026-12-01 --arrival-to 2026-12-31
oms purchase-orders get 21 --summary
oms purchase-orders get 21 --section items --fields id,sku,orderedQuantity,orderedUomCode,warehouseReceivedQuantity,acceptedQuantity,receiptEvidence,availableToNotifyQuantity,arrivals
oms purchase-orders timeline 21 --size 50
oms purchase-orders candidates --keyword SKU-A --supplier-id 11 --warehouse-id 12 --scope ALL
oms purchase-orders lookup --data '{"supplierId":"11","warehouseId":"12","codes":["SKU-A","SKU-B"]}'
oms purchase-orders quotes --data '{"supplierId":"11","warehouseId":"12","currency":"USD","items":[{"masterVariantId":"31","quantity":"5","uomCode":"EA"}]}'
oms purchase-orders resolve-price --variant-id 31 --quantity 5 --currency USD --uom EA --warehouse-id 12
```

`list` 可按 `--source`、`--external-code`、`--receipt-status`、`--invoice-status`、`--payment-status`、`--vendor-status` 和 `--receipt-exception true|false` 筛选。日期按 UTC 业务日处理，也接受带偏移的 ISO 时间。`--size -1` 收集全部匹配页。`get` 可用 `--section items|addresses|unassignedReceipts` 分页查看。

`candidates` 可按商品名、规格、SKU、条码或供应商货号搜索。`SUPPLIER` 限当前供应商启用的商品，`ALL` 搜索全部商品。最多 50 条，`truncated` 为真时缩小范围。`lookup` 每次最多 200 个编码，遇到多个候选先确认确切的 `masterVariantId`，组套须选可采购的实物。`quotes` 每次最多 100 行，按实际数量、单位、仓库和币种取价并附阶梯。`resolve-price` 还支持 `--supplier-id`、`--date`、`--quoted-price-id`。省略供应商时检查 OMS 选出的供应商及 `priceSource`。

## 第 2 节 建单、改单和报价回写

```bash
oms purchase-orders input-schema create --field items.unitPrice
oms purchase-orders create --preview --data '{"supplierId":"11","warehouseId":"12","currency":"USD","referenceNo":"ERP-501","customPoNo":"8899","items":[{"sku":"SKU-A","orderedQuantity":"5","orderedUomCode":"EA"}]}'
oms purchase-orders create --data @draft.json --dry-run
oms purchase-orders create --data @draft.json --idempotency-key purchasing-501-draft --yes
oms purchase-orders edit 21 --data '{"note":"Deliver at dock 3"}' --preview
oms purchase-orders edit 21 --if-version 3 --data '{"note":"Deliver at dock 3"}' --yes
```

建单前从 `resolvedLines` 核对商品、供货关系、库存、采购单位、币种、单价和来源。`LAST_PRICE` 是最近成交价，`CATALOG` 是商品档案参考价，先取得用户确认。`requiresManualPrice` 非空时必须补 `unitPrice`，明确的零单价有效。要固定已核对的金额，请将明确单价写入 `draft.json`。只保存 `DRAFT`，可能补建供货关系。下单后可记录最近成交价，并按商户设置回写商品档案成本。只有明确选择 `updatePriceList: true` 并给出 `productSupplierPriceId` 才申请更新该报价。

如果指定的 `productSupplierPriceId` 与自动匹配的报价不一致，用 `resolve-price --quoted-price-id` 核对后显式传入 `unitPrice`，避免把另一条报价的价格写回。

编辑单头时，CLI 读取最新详情并保留未提交的内容。显式传 `items` 或 `addresses` 会**替换整组**，遗漏的行会移除。保留原行必须带原 `id`，新增行不传 ID。改供应商或币种须重新核对并提供完整行集合。`customPoNo` 是商户自己的采购单号，选填，最多 64 个字符，可以重复；OMS 单号 `PO-…` 由系统生成，不能修改。草稿可改，传 `""` 清空，提交后锁定。安排到货后会带到入库单的 `customPoNo` 和仓库收货单的 PO 号，`list --keyword` 也能按它查单。草稿更换收货仓时，传 `"addresses":[]` 采用新仓默认收货地址，或提供完整地址组。已下达的采购单修改可能生成 `pendingAmendment`，批准前旧内容仍有效。

## 第 3 节 下单和审批

```bash
oms purchase-orders order 21 --preview
oms purchase-orders order 21 --if-version 4 --yes
oms purchase-orders approve 21 --if-version 5 --yes
oms purchase-orders mark-sent 21 --yes
oms purchase-orders mark-confirmed 21 --yes
```

`order` 提交后按 `persistedStatus` 判断。进入 `PENDING_APPROVAL` 时才审批。`approve` 也可批准待审修改，使用详情中的并发 `version`，生效内容的版本号为 `versionNo`。编辑与批准会将并发版本提交到服务端，其他采购状态动作的 `--if-version` 仅用于发请求前核对。`mark-sent` 和 `mark-confirmed` 记录已经发生的沟通，不发消息。改单批准后若出现 `NEEDS_RESEND`，在实际重发后重新标记。

按实际状态选择下列分支，不要顺序批量执行。

| 操作 | 示例 |
| --- | --- |
| 驳回、撤回 | `oms purchase-orders reject 21 --data '{"reason":"Check unit price"}' --yes` 或 `oms purchase-orders withdraw 21 --yes` |
| 结束剩余到货 | `oms purchase-orders close-remaining 21 --data '{"lineIds":["22"],"reason":"Supplier confirmed shortage"}' --yes`。明确整单结束可传 `{"all":true}`。先处理预告占用。 |
| 财务关闭、重开 | `oms purchase-orders financial-close 21 --yes`。`oms purchase-orders reopen 21 --data '{"reason":"Review invoices"}' --yes` 每次退回一个阶段。 |
| 取消 | `oms purchase-orders cancel 21 --data '{"reason":"Duplicate order"}' --yes`。先核实在途、收货、开票和付款。 |

## 第 4 节 分批到货

```bash
oms purchase-arrivals list --purchase-order 21
oms purchase-arrivals input-schema create
oms purchase-arrivals create --data '{"expectedArrivalAt":"2026-12-21","lines":[{"purchaseOrderId":"21","purchaseOrderItemId":"22","expectedQuantity":"2"}]}' --preview
oms purchase-arrivals create --data @batch.json --yes
oms purchase-arrivals get 41
oms purchase-arrivals edit 41 --if-version 0 --data '{"trackingNo":"TRACK-501"}' --yes
oms purchase-arrivals confirm 41 --yes
oms purchase-arrivals timeline 41
```

采购单须为 `ORDERED`，同批可合并同一供应商、同一收货仓的多张采购单。一个批次中同一采购行只出现一次。核对 `availableToNotifyQuantity`，按采购行单位原样填数量，分批到货分别建批。`list` 还支持 `--supplier`、`--warehouse`、`--status`、`--from`、`--to`。

创建先保存待下发计划。`confirm` 占用采购数量并创建或重试关联入库单，核对 `inboundOrderId`、`syncError` 和 `pendingRevision`。已确认批次的修改可能等待仓库接受；仓库不支持修改或拒绝时报 `400900207`，修改不保留，批次保持原计划。之前超时、没等到结果的修改，用 `confirm` 重试时被拒会报 `400220012`，修改仍保留，仓库收完货后自动清掉。编辑时默认保留原行，明确传整个 `lines` 时还需 `--replace-lines`。开始收货后不能继续编辑、确认或取消。整批取消会影响关联入库单，核实仓库未收货后才可用 `oms purchase-arrivals cancel 41 --data '{"reason":"Supplier cancelled shipment"}' --yes`。报 `400220049` 说明之前的下发没有得到明确结果，仓库可能已经有这张入库单：先用 `confirm` 重新下发，或者让用户和仓库核实没有这张单，再在 `--data` 里加 `"warehouseNotReceivedConfirmed":true`。不要自行替用户核实。

已下发、还没收货的批次要改到别的仓收：

```bash
oms purchase-arrivals reassign 41 --data '{"toLocationId":"13","reason":"CAPACITY_LIMIT"}' --preview
oms purchase-arrivals reassign 41 --data '{"toLocationId":"13","reason":"CAPACITY_LIMIT"}' --yes
```

OMS 撤掉原仓的入库单，在目标仓建一张新单，批次改挂新单、改到新仓收货，采购单上的仓库不变。返回成功还要看 `created[].status` 和 `rejected[].reasonCode`。换到一半停住时（原仓已撤，新单没建出来）批次不能编辑、不能重新下发，要先处理换仓单，或取消整批。原因怎么选、没换成怎么继续，见[入库执行](inbound-lifecycle.md)第 5 节。

## 第 5 节 实收、验收与计价

```bash
oms purchase-orders receipts list 21
oms purchase-orders receipts allocations 21
oms purchase-orders input-schema receipts.accept
oms purchase-orders receipts accept 21 --line 42 --data '{"disposition":"DAMAGE","quantity":"1","sourceRevision":"81","decisionVersion":null,"reason":"Inspected and usable"}' --preview
oms purchase-orders receipts reconcile 21 --yes
```

`receipts list` 的 `warehouseQuantity` 和 `warehouseUom` 是仓库事实。`get` 按采购行汇总 `purchaseQuantity` 为 `warehouseReceivedQuantity`，另列 `acceptedQuantity`，两项均以采购行单位展示。单据进度 `receivedQuantity` 异步更新，可能短暂落后。`receiptEvidence` 不是 `COMPLETE` 时，先查 `unassignedReceipts`、`linkedReadErrors` 和 `mappingRequired`，不能把未知量填成零。`allocations` 可按入库行核对实收、验收、计价状态和单价。

`--line` 使用收货记录的 `inboundOrderLineId`。仅能对 `qualityQuantities` 中有数量的非 `GOOD` 品质做决定，回传最新 `sourceRevision` 和 `decisionVersion`，首次决定可能为 `null`。`quantity` 是所选品质的绝对验收量，零表示撤销。核对预览后用 `--yes` 替换 `--preview`。其他品质与仓库实收量保持原值。`reconcile` 依据已保存的入库事实重算，查仓库最新数据应先核对关联入库单。

## 第 6 节 采购设置和费用类型

```bash
oms purchase-orders settings get
oms purchase-orders settings edit --if-version 3 --data '{"approvalEnabled":true,"approvalAmountThreshold":"1000"}' --preview
oms purchase-orders fee-types list
oms purchase-orders input-schema fee-types.save
oms purchase-orders fee-types save FREIGHT --if-version new --data '{"name":"Freight","payeeType":"SUPPLIER","allocationMethod":"VALUE","capitalize":true,"active":true}' --dry-run
```

设置局部更新，开审批后按本位币阈值判断。首次提交采购单会锁定商户本位币，先核对 `baseCurrencyLocked`。费用类型按编码完整保存，修改时保留全部需要的字段。先查当前版本，`--if-version new` 仅适用于还未保存的记录。确认对商户的影响后再执行写入。
