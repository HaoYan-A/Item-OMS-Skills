# 销售订单文件、渠道导入、导出与报文恢复

本分册覆盖销售订单页面里的附件、预上传面单、渠道订单手动导入、Excel 导出、导入报文重试，以及出库单/运单的面单文件动作。执行前遵守入口 Skill 的身份、上下文、确认和结果未知规则。

## 第 1 节 文件路径与只读边界

- 内置宿主中的路径一律相对用户工作区，不带开头 `/`，例如 `uploads/packing-list.pdf`、`reports/sales.xlsx`。独立 CLI 未设置受控文件根时可使用本机路径。PDF 也可以给网址或 base64，见 [传文件](file-sources.md)。
- PDF 按内容判断，必须非空，每份不超过 10 MiB。仅改后缀不会通过。
- 下载只新建文件，不覆盖已有文件。目标目录必须已经存在。受控宿主拒绝绝对路径、`..`、符号链接逃逸、目录替换和硬链接文件。
- `OMS_READ_ONLY=1` 下可以查目标、搜索渠道、读预填、预估或查看既有导出任务、下载已有文件。上传、绑定、删除、导入、创建导出任务、重试和作废均被拒绝。`--dry-run` 只输出计划，不读写 OMS。
- 上传没有服务端重放幂等。部分失败返回已经上传的 `fileId`。恢复时必须复用它，不能自动重新上传。

## 第 2 节 销售订单附件

附件只能在销售订单尚未生成有效出库单，且订单处于 DRAFT、PENDING_REVIEW 或 CONFIRMED 时维护。列表详情的 `attachmentContext.editable`、`lockedReason` 与 `outboundOrderNos` 是权威。一旦生成出库单，转到对应出库单维护。

提单和装箱单使用 `attachment add` 上传。

```bash
oms sales-orders input-schema attachment.add
oms sales-orders attachment add <销售订单ID> \
  --data '{"documentType":"PACKING_LIST","file":"uploads/packing-list.pdf"}'
```

单据附件 BOL 与 PACKING_LIST 合计最多 10 份。上传成功、绑定失败时，使用回执中的 `uploaded.fileId` 继续绑定。

```bash
oms sales-orders attachment add <销售订单ID> \
  --data '{"documentType":"PACKING_LIST","fileId":"<已上传文件ID>"}'
```

一整套承运商面单使用 `attachment add-labels` 预上传。

```bash
oms sales-orders input-schema attachment.add-labels
oms sales-orders attachment add-labels <销售订单ID> --data @inputs/labels.json
```

```json
{
  "carrierId": "2070000000000000001",
  "serviceName": "USPS Ground Advantage",
  "labelFormat": "PDF_4X6",
  "labels": [
    { "file": "uploads/pkg-1.pdf", "trackingNo": "TRACK-001" },
    { "file": "uploads/pkg-2.pdf", "trackingNo": "TRACK-002" }
  ]
}
```

一张销售订单只能有一套可用的预上传面单，多收货地址订单不接受预上传面单。每张 PDF 对应一个唯一跟踪号。部分上传失败时，`uploadedFiles` 是已完成部分，`pendingLabels` 是未上传部分。把已完成项的 `file` 换成返回的 `fileId` 后再恢复，不要重复传文件。`pendingLabels` 里的网址参数和 base64 已省略，未完成项用原来的 `file`。

下载或删除附件时，同时传销售订单 ID 和附件 ID，CLI 会核对归属。

```bash
oms sales-orders attachment download <销售订单ID> --attachment <附件ID> --to downloads/document.pdf
oms sales-orders attachment remove <销售订单ID> --attachment <附件ID> --yes
```

CHANNEL_LABEL 不能从销售订单附件入口删除，使用第 6 节的出库单渠道面单动作。

## 第 3 节 搜索渠道订单

先列出真正支持手动订单搜索的渠道。每项的 `importFilterSchema` 是该渠道专属筛选契约。通用订单号、更新时间窗、cursor 与 limit 不在动态 schema 内。

```bash
oms sales-orders import targets
oms sales-orders input-schema import.search
```

按渠道单号精确搜索时只传单号条件。

```bash
oms sales-orders import search --channel <渠道ID> \
  --data '{"externalOrderNos":["#1001","#1002"]}'
```

按更新时间搜索时，可以叠加渠道专属条件。

```bash
oms sales-orders import search --channel <渠道ID> --data @inputs/channel-search.json
```

```json
{
  "updatedAtFrom": "2026-11-01T00:00:00-07:00",
  "updatedAtTo": "2026-11-22T23:59:59-08:00",
  "extraFilters": { "financial_status": "paid" },
  "limit": 20
}
```

响应同时给目标渠道与动态 schema、候选订单、`nextCursor` 和 `hasMore`。翻页时必须冻结上一页全部条件，只追加上一页的 cursor。不要用新时间上界搭配旧 cursor。

## 第 4 节 导入选中的渠道订单

一次最多 20 单。提交前 CLI 会按这些单号重新搜索，防止沿用过期候选。搜索结果中 `omsOrder.status=CANCELLED` 的每一项都需要指定恢复或保留取消。

- 选择 `cancelledAction=RECOVER` 会先恢复 OMS-only 取消单，恢复成功才把它发给渠道导入。
- 选择 `cancelledAction=KEEP_CANCELLED` 会保留取消状态，并跳过该单。
- 非取消单不得带 `cancelledAction`。

```bash
oms sales-orders input-schema import.submit
oms sales-orders import submit --channel <渠道ID> --data @inputs/import-selected.json --yes
```

```json
{
  "orders": [
    { "externalOrderNo": "#1001", "externalOrderId": "450789469" },
    { "externalOrderNo": "#1002", "cancelledAction": "RECOVER" },
    { "externalOrderNo": "#1003", "cancelledAction": "KEEP_CANCELLED" }
  ]
}
```

恢复逐单执行。恢复失败或结果未知的单不会进入本批导入。渠道导入在回执中列出每项的 `pushed / duplicate / conflict / failed` 状态。

- `retryableFailures` 与 `retryInput` 只包含渠道明确返回 `failed`、可直接组成下一次 submit 的项。
- 恢复失败和 `conflict` 放在 `needsReview`，先处理原因，不直接重放。
- 网络中断或响应丢失放在 `unknownOrders`。先按渠道单号查销售订单与 envelope，确认是否已经导入，再决定下一步。

导入最长可等待 180 秒。工具超时也不代表 OMS 没执行。恢复回执会保留已恢复项、即将导入的单和结果未知状态。

## 第 5 节 Excel 导出

筛选导出复用 `sales-orders list` 的筛选与 `--tab` 口径，默认按 `--time-zone` 取最近 90 个日历日。`--all-dates` 明确取消默认范围。`--ids` 是精确选择模式，不能与筛选条件混用。

用 `--preview` 预估当前条件命中的订单数。

```bash
oms sales-orders export --preview --status CONFIRMED \
  --from 2026-11-01 --to 2026-11-22 --time-zone America/Los_Angeles
```

用 `--follow --download` 等待导出任务并下载文件。

```bash
oms sales-orders export --status CONFIRMED --follow --download reports/sales.xlsx --yes
```

按所选订单导出时传 `--ids`。

```bash
oms sales-orders export --ids <销售订单ID1>,<销售订单ID2> --follow --download reports/selected.xlsx --yes
```

任务已经建立时用 `--task` 续查和下载。

```bash
oms sales-orders export --task <任务ID> --follow --download reports/sales.xlsx
```

预估数是订单数。Excel 展开商品行，后端以 50,000 个数据行为最终上限。任务提交回执保留 task ID 与恢复命令。任务响应丢失时先到任务中心核对，不能直接再提交一份。

## 第 6 节 渠道面单

这些命令属于出库单 `label` 组。渠道取面单会购买邮资，并可能在渠道同步标记发货。

取面单前，通过预填查询核对资格、预计重量和尺寸，以及渠道提供的服务。

```bash
oms outbound-orders label channel-prefill <出库单ID>
oms outbound-orders input-schema label.channel-acquire
```

首次购买与继续同一笔未决购买都使用 `channel-acquire`。

```bash
oms outbound-orders label channel-acquire <出库单ID> \
  --data '{"weight":"2.5","weightUnit":"LB","length":"10","width":"8","height":"4","dimensionUnit":"IN"}' --yes
```

如果销售订单附件中同一出库单的渠道面单是 ACQUIRING，再次执行 `channel-acquire` 会由服务端复用原 marker 与幂等键，续同一笔未决购买，不新开第二笔。等待自动面单的出库单使用 `outbound-orders label retry` 按当前面单规则恢复。

未决获取使用 `channel-abandon` 放弃。已获取面单使用 `channel-void` 在 OMS 作废。

```bash
oms outbound-orders label channel-abandon <出库单ID> --yes
oms outbound-orders label channel-void <出库单ID> --yes
```

`channel-void` 不会在渠道作废邮资，也不会撤销渠道因买面单生成的发货。必须到渠道后台另行处理。网络结果未知时先回读渠道面单状态，不能开始另一笔购买。

## 第 7 节 独立运单面单

已知运单 ID 时用 `shipping-orders label upload`。可上传的小包裹运单须为 CREATED 且尚未 BOOKED。已知出库单时也可从 `outbound-orders label upload` 定位关联运单。

```bash
oms shipping-orders input-schema label.upload
oms shipping-orders label upload <运单ID> --data @inputs/shipping-labels.json
```

已有包裹时，每个包裹必须恰好给一张 PDF，并用 `packageNo` 一一对应。没有包裹时省略 packageNo，后端按文件顺序建包裹。上传响应丢失时先查运单，不能直接重传。

**处理运单面单待办**

```bash
oms shipping-orders label retry-void <运单ID> --yes
oms shipping-orders label void-locally <运单ID> --yes
oms shipping-orders label confirm-purchase-verified <运单ID> --yes
```

- `retry-void` 只处理 `labelTodo=VOID_FAILED`。
- `void-locally` 只在物流连接已断开，或 PURCHASED 面单作废失败时使用，不联系承运商、不保证退款。
- `confirm-purchase-verified` 只在 `labelTodo=PURCHASE_UNVERIFIED` 时使用，表示已到承运商或渠道后台核实该笔未决购买。

## 第 8 节 envelope 重试与编辑重导

`envelopes get / issues / revision / raw-payload` 保持原只读入口。状态为 IMPORT_FAILED 且沿用原文时可直接重试。

```bash
oms envelopes retry <envelopeID> --yes
```

修正报文后重导支持完整 payload，或 RFC 7396 JSON Merge Patch。Merge Patch 中对象递归合并、数组整体替换、`null` 删除对应字段。

```bash
oms envelopes input-schema edit-and-reimport
oms envelopes edit-and-reimport <envelopeID> \
  --data '{"patch":{"shippingAddress":{"postalCode":"94105"}}}' --yes
```

CLI 只在完整原始报文可取、未截断时应用 patch，保留未知高级字段与有损小数原文。提交前返回/记录 changedPaths 与 payload SHA-256。重导会创建新 envelope，旧记录保留。响应丢失时按外部订单号查新 envelope，不要在未核实前再次重导。
