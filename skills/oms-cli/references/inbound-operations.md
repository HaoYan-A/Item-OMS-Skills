# 入库单文件任务与收货确认

先用 `inbound-orders list/get` 核对单据、收货仓和 RN。数字 ID 保留为字符串。上传、提交任务、保存设置和按单补出都要明确业务范围，并在确认后传 `--yes`；`--dry-run` 只打印请求计划，不发请求或写文件。入库接口没有通用请求重放保护，不接受 `--idempotency-key`。结果未知时先查单据、通知或任务，不能自动重做。

只读宿主允许查询任务、下载导入模板和导出结果、读取收货确认设置；拒绝上传试算、创建任务、保存设置和补出通知。内置助手使用宿主文件工作区内的相对路径；独立 CLI 按当前目录解释路径。试算的 Excel 也可以给网址或 base64，见 [传文件](file-sources.md)。下载和 `--save-preview` 只创建新文件，目标目录须已存在，已有文件不会覆盖。输出 `path/size/sha256` 对应实际文件内容。

## 导出 Excel

```bash
oms inbound-orders export --ids 2070000000000000101,2070000000000000102 --follow --download ./inbound.xlsx --yes
oms inbound-orders export --keyword 'IB-42,RN-42' --status RECEIVED --location-id 2070000000000000301 --yes
oms inbound-orders export --task 2070000000000000501 --follow --download ./inbound.xlsx
```

`--ids` 接受逗号分隔 ID，可重复，会去重。与页面一致，这个模式只提交选中 ID、语言、时区和字典，其它筛选不参与。不传 `--ids` 时可按关键词、`--status`、`--location-id`、`--receipt-category`、`--has-exception true|false`、`--owner-id` 筛选，多选项重复传 flag。关键词匹配 OMS 单号、RN、采购/参考号及运输标识，逗号分隔多个词。导出接口不支持预计到货日期范围，也没有默认 90 天限制。

`--locale` 默认 `en`，`--time-zone` 默认 `UTC`。`--labels` 接受内联 JSON 或 `@./labels.json`，例如 `{"status":{"RECEIVED":"已收货"},"receiptCategory":{"PURCHASE":"采购"},"sourceDocType":{"MANUAL":"手工单"}}`。缺对照值时 Excel 保留编码。

需要先确认范围与命中数时，用相同条件执行 `inbound-orders list`，核对 `page.total` 后再确认导出。导出在创建任务前重新查询命中单数，回执返回 `estimatedOrderCount`；超过 50,000 单时拦截。Excel 按单头和商品行展开，无行单也占一行，最终 50,000 行限制以任务结果为准。`submitted.id` 和 `task.id` 都是任务 ID，只有任务 `COMPLETED` 且有 `resultFileId` 才下载；未完成或文件已失效时返回原因，下载错误保留任务证据。

`--follow` 默认最多等 120 秒，`--wait-seconds` 可设 1..1800。超时返回当前任务与 `timedOut:true`，用 `--task` 继续查。CLI 在创建任务后、首轮状态查询前保存宿主恢复回执；进程被结束时按回执查任务，不要再次提交。任务由后端按当前商户隔离，CLI 另核对它确为入库导入或导出任务。

## 下载模板、试算和导入

```bash
oms inbound-orders import --template ./inbound-template.xlsx
oms inbound-orders import --preview ./inbound-orders.xlsx --time-zone America/Los_Angeles --save-preview ./preview.json --yes
oms inbound-orders import --submit --data @./preview.json --skip-errors --follow --yes
oms inbound-orders import --task 2070000000000000502 --item-status FAILED --page 1 --size 50
```

1. 下载当前环境的入库模板，按模板列键和说明填写真实 XLSX/XLS，最大 20 MiB。模板中的收货仓引用页来自当前商户，不能复用出库模板。服务端最多接受 5,000 数据行、1,000 单。入库导入只用 Excel 与时区，不支持出库的 PDF 附件。
2. 试算上传 Excel，返回逐单 `READY/WARNING/ERROR/EXISTING`、所在 Excel 行、错误、警告和已存在的 OMS 单号。上传属于写动作，非交互运行须带 `--yes`。试算不会创建入库单。
3. `--save-preview` 保存 `kind:inbound-import-preview` artifact，包含环境、租户、商户、Excel fileId、时区、试算结论与文件校验值。提交时传这个对象，不要传整个 `{ok,data,meta}` 响应信封。内置助手可把 artifact 原样序列化为 `--data` 的一个字符串参数。输入契约见 `inbound-orders input-schema import`。
4. 正式提交复用同一个 fileId 和时区，不再次上传。CLI 拒绝跨环境、租户或商户复用。存在 ERROR 必须显式 `--skip-errors`，此时任务参数包含所有非 ERROR 单号，含 EXISTING；没有 ERROR 时省略 `orderNos`。没有 READY/WARNING 的预览不能提交。EXISTING 可能被跳过；之前下发失败的已建单可能由服务端继续同单下发，以任务明细为准。
5. 用任务 ID 检查实际结果。`task.total/processed/succeeded/failed/skipped` 和分页 `items` 来自任务中心，失败或跳过原因看 `errorReason`。`--item-status` 接受 `PENDING/SUCCEEDED/FAILED/SKIPPED`，`page.total` 为该筛选下的总明细数。预览 READY 不等于仓库已受理；导入仍会按执行时的状态校验。

上传后预览或保存 artifact 失败时，错误中的 `uploadedFiles` 保留已成功的 fileId，若预览已完成也保留 `artifact`。检查证据后决定恢复方式，避免自动重传。提交后查询失败时保留 `submitted.id`，用 `import --task` 继续。

## 商户收货确认设置

```bash
oms inbound-orders confirmation-setting
oms inbound-orders confirmation-setting --data '{"enabled":true,"orderSources":["MANUAL","WAREHOUSE"],"resendOnRevision":false}' --yes
oms inbound-orders confirmation-setting --data '{"enabled":true,"orderSources":[],"receiptCategories":["PURCHASE"],"resendOnRevision":false}' --yes
```

无 `--data` 时读取当前商户设置。保存是 `enabled/orderSources/resendOnRevision` 三项完整替换，不接受发货确认的 `sendTiming`。来源为 `API/MANUAL/WAREHOUSE/TRANSFER/PURCHASE`，空数组不限来源。可选的 `receiptCategories` 是要发收货确认的收货分类，只有这些分类的入库单会新出：不传保持已存的值，传空数组表示不限分类，最多 50 个；取值是内置收货分类（如 `PURCHASE`、`MATERIAL_PURCHASE`），或仓库直建单上的自动值（大写下划线代码，如 `TRANSLOAD`）。保存后返回服务端当前设置和 `enabledAt`；需要核对持久结果时再读取一次。

从未保存过时默认关闭、来源不限、更正后重发。开启或开着时修改来源或要发的分类会重算自动生效点。设置只影响符合条件的新通知；历史已结束入库单需要按单补出。已有通知的内容修订与是否重推分别处理，`resendOnRevision` 控制更正后的自动重推。

## 按单补出收货确认

```bash
oms inbound-orders backfill-confirmation 2070000000000000101 --yes
```

命令提交前读单，执行后回读单据 `id/orderNo/status/externalCode`。结果放在 `result` 中，保留后端五种业务结论：

| `result.outcome` | 含义 |
|---|---|
| `GENERATED` | 已补出通知，`noticeNo` 为新单号 |
| `UP_TO_DATE` | 本单已有收货确认，无需再补 |
| `DISABLED` | 商户收货确认设置关闭 |
| `SOURCE_NOT_ALLOWED` | 当前来源不在设置范围内 |
| `NOT_FINISHED` | 入库尚未达到 `RECEIVED/CLOSED_SHORT` |

只有 GENERATED 表示本次新建了通知，不能据此声称下游已收到。通知详情、投递、下游处理和重推请使用 `oms notices`（如 `oms notices by-inbound-order <inboundOrderId>`，详见[装运与收货通知单](notices.md)）。若回执标为 UNKNOWN，先查该入库单及其通知列表，保留 `noticeNo` 等已返回证据后再决定是否重试。
