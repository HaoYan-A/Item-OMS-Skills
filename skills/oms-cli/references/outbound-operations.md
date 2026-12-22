# 出库单文件任务、发货确认设置与仓库记录处置

这些命令沿用当前租户、商户和环境。先用 `outbound-orders list/get/sync-records` 找到目标。数字 ID 始终保留为字符串。写操作先给出具体文件、筛选、设置或记录，再用 `--yes` 确认；`--dry-run` 只输出计划，不发请求或写文件。只读执行环境允许读取任务、下载文件和读取修正上下文，拒绝提交任务、上传试算文件、更新设置与仓库记录处置。

文件路径在独立 CLI 中按当前目录解释。内置助手由宿主限定文件工作区，使用该工作区内的相对路径。输入可选实际文件或 PDF 目录；输出目录须已存在，下载和 `--save-preview` 只创建新文件，已有文件不会覆盖。输出的 `path`、`size`、`sha256` 对应实际落盘内容。试算的 Excel 和 PDF 也可以给网址或 base64，见 [传文件](file-sources.md)。不要把本地路径填成服务端 fileId。

## 导出 Excel

```bash
oms outbound-orders export --ids 2070000000000000101,2070000000000000102 --follow --download ./outbound.xlsx --yes
oms outbound-orders export --status DISPATCHED --location-id 2070000000000000301 --from 2026-11-01 --to 2026-11-21 --time-zone America/Los_Angeles --yes
oms outbound-orders export --keyword 'OB-42,DN-42' --all-dates --dry-run
oms outbound-orders export --task 2070000000000000501 --follow --download ./outbound.xlsx
```

两种范围：

- `--ids` 传逗号分隔 ID，可重复；会去重。与页面一致，该模式只提交选中 ID、`locale`、`timeZone` 和 `labels`，其它筛选不参与。
- 不传 `--ids` 时按筛选导出。支持与列表相同的关键词、主状态、作业状态、类型、仓库、货主、合规、风控、异常标记与创建时间。多选筛选重复传对应 flag。未给日期时默认当前时区最近 90 天；`--all-dates` 清除这个范围。`--from/--to` 可用该时区的 `YYYY-MM-DD`，或自带 `Z`/UTC 偏移的 ISO 时刻。日期包含全天并正确跨夏令时。

`--locale` 默认 `en`；`--time-zone` 默认 `UTC`。需要枚举中文等显示名时，用 `--labels` 给 `status/workStatus/type` 对照字典，例如 `{"status":{"PENDING":"待下发"},"workStatus":{"NONE":"未开始"},"type":{"OTHER":"其他出库"}}`，独立 CLI 也可用 `--labels @./labels.json`。未给对照值时 Excel 保留编码。

提交前估计命中单数，超过 50,000 单直接拦截。Excel 按商品行展开，一张单可能多行，最终 50,000 行限制仍以服务端执行结果为准。`submitted.id` 和 `task.id` 是任务 ID。任务状态包括 `QUEUED/RUNNING/COMPLETED/FAILED/CANCELLED`，只有 `COMPLETED` 且有 `resultFileId` 才能下载。

`--follow` 默认最多等 120 秒，可用 `--wait-seconds 1..1800` 调整；超时返回当前任务及 `timedOut:true`，之后继续 `--task` 查询。创建任务后 CLI 会先保存含 `taskId` 的最小恢复回执；即使宿主先结束进程，也应按回执中的 `--task` 查询，不能重新提交导入或导出。调用方显式设置的更短执行上限仍优先。未完成时 `download.saved=false` 并给出状态；失败看 `task.errorReason`。文件失效或下载失败的错误保留任务证据，可重新发起导出。任务由当前商户隔离，CLI 另核对它确为出库导出任务。

## 下载模板、试算、提交导入

```bash
oms outbound-orders import --template ./outbound-template.xlsx
oms outbound-orders import --preview ./orders.xlsx --attachment ./pdfs --time-zone America/Los_Angeles --save-preview ./preview.json --yes
oms outbound-orders import --submit --data @./preview.json --skip-errors --follow --yes
oms outbound-orders import --task 2070000000000000502 --item-status FAILED --page 1 --size 50
```

按这个顺序操作：

1. 下载当前环境模板。按模板字段填写，仓库引用页列出可建出库单的仓库。Excel 支持 XLSX/XLS，最大 20 MiB，服务端最多 5,000 数据行、1,000 单。
2. 试算给实际 Excel 文件。可重复 `--attachment` 传 PDF 或 PDF 目录，目录递归读取文件；目录应只含待上传的 PDF。同名 PDF 会拒绝，名称区分大小写，与 Excel 引用完全一致。PDF 是网址或 base64 时写成 `--attachment '文件名.pdf=<网址或 base64>'`。每份 PDF 非空且最多 10 MiB，总数最多 2,000 份。
3. 检查 `preview.orders` 的 `READY/WARNING/ERROR/EXISTING`、错误、警告和已有 OMS 单号，另看 `unusedFiles`。`--save-preview` 保存完整提交依据：已上传 Excel fileId、附件名称/fileId、时区、试算结论和输入文件校验值。试算会上传文件，非交互运行时需带 `--yes`。正式提交导入任务后才创建出库单。
4. 提交同一份试算 artifact，保留环境、租户、商户、Excel、附件映射与时区。CLI 不重复上传，也不允许在提交时另选 `orderNos`。存在 ERROR 时必须显式 `--skip-errors`，任务参数自动包含全部非 ERROR 单号，含 EXISTING。无 ERROR 时省略 `orderNos`。只有 EXISTING 或 ERROR、没有 READY/WARNING 时拒绝提交。
5. 按任务 ID 查实际执行结果。`task.succeeded/failed/skipped/processed/total` 和分页 `items` 来自任务中心；`EXISTING` 不是新建成功。失败/跳过原因见各项 `errorReason`。`--item-status` 支持 `PENDING/SUCCEEDED/FAILED/SKIPPED`；`page.total` 是该筛选下明细数。

内置助手调用 `oms_cli` 时把参数拆成数组。宿主支持内联输入时，可把试算返回的 artifact 对象原样序列化成 `--data` 的单个字符串值；不要提交整个 `{ok,data,meta}` 响应信封。独立 CLI 可直接读取 `--save-preview` 文件。输入 schema 可查 `outbound-orders input-schema import`。

上传或保存试算文件分步失败时，错误中的 `uploadedFiles` 保留已成功上传的 fileId；先检查这些结果，避免自动重传。任务提交后读取进度失败时，错误保留 `submitted.id`，用它继续查询。任务执行仍会按当时的业务状态校验，不要把试算 READY 当成最终成功。

## 商户发货确认默认设置

```bash
oms outbound-orders confirmation-setting
oms outbound-orders confirmation-setting --data '{"enabled":false,"sendTiming":"ORDER_COMPLETE","orderSources":[],"resendOnRevision":false}' --dry-run
oms outbound-orders confirmation-setting --data '{"enabled":true,"sendTiming":"EACH_SHIPMENT","orderSources":["MANUAL","WAREHOUSE"],"resendOnRevision":false}' --yes
oms outbound-orders confirmation-setting --data '{"enabled":true,"sendTiming":"ORDER_COMPLETE","orderSources":[],"orderTypes":["SALES","CROSS_DOCK"],"resendOnRevision":false}' --yes
```

无 `--data` 时读取。更新是四项完整替换：`enabled`、`sendTiming`、`orderSources`、`resendOnRevision`。开启时 `sendTiming` 必须是 `EACH_SHIPMENT` 或 `ORDER_COMPLETE`；关闭时可为 null。来源允许 `MANUAL/API/EDI/SALES/WAREHOUSE/TRANSFER/PURCHASE_RETURN`，空数组不限来源。

可选的 `orderTypes` 是要发发货确认的出库类型，只有这些类型的出库单会新出：不传保持已存的值，传空数组表示不限类型，最多 50 个。勾了一部分以后，仓库新出现的类型不会自动加进来。取值是内置出库类型 `SALES/TRANSFER/PURCHASE_RETURN/TITLE_TRANSFER/TRANSLOAD/DIRECT_SHIP_TO_FACILITY/OTHER`，或仓库直建单上的自动值：仓库订单类型映射不到内置值时，规整成的大写下划线代码（如 `CROSS_DOCK`）。本商户实际出现过哪些类型，以出库单列表的类型筛选为准。

从未保存过设置时，读取为关闭、`sendTiming:null`、来源不限、更正后重发。页面第一次打开会预选 `ORDER_COMPLETE`，保存后便有一条设置记录；CLI 按实际请求保存并返回服务端结果。关闭与删除记录不同，没有删除或“恢复从未配置”的命令；需要核对保存效果时再读一次设置。

设置适用于没有零售商或跟随商户默认的出库单，零售商独立配置不受影响。返回的 `enabledAt` 是自动发送的生效点；开着时改时机、来源或要发的类型会重算它。历史发运需要在通知模块显式重新判定（使用 `oms notices re-evaluate-outbound <outboundOrderId>`，详见[装运与收货通知单](notices.md)）；保存设置不会自动补发历史通知。`resendOnRevision` 决定已出确认内容更正后的自动重推行为。

## 仓库回传记录处置

每条命令必须同时给出库单 ID 和记录 ID。CLI 读取两者，核对 DN、仓库和记录上已有的 outboundOrderId；不匹配则拒绝写入。服务端按当前商户处理并做最终业务校验。

```bash
oms outbound-orders sync-record reprocess 2070000000000000101 2070000000000000201 --yes
oms outbound-orders sync-record resolve-location 2070000000000000101 2070000000000000202 --facility-code APL-SW-01 --yes
oms outbound-orders sync-record correct 2070000000000000101 2070000000000000203 --context
oms outbound-orders sync-record correct 2070000000000000101 2070000000000000203 --data @./correction.json --yes
oms outbound-orders sync-record force-close-short 2070000000000000101 2070000000000000204 --reason '已核对仓库短装凭证，确认按实际发货收口' --yes
```

- `reprocess`：直接重试 REJECTED 或 PROCESS_FAILED。FACILITY_MISSING 引导补码；FACILITY_UNRESOLVED 提示等待仓库同步或已排队重放，避免抢先重试制造乱序。
- `resolve-location`：仅处理 REJECTED 且原因为 FACILITY_MISSING/FACILITY_UNRESOLVED 的记录。补码前读取目标仓库，要求 facilityCode 等于它的 externalCode，且仓库来自记录的同一插件安装实例。即使记录尚无 locationId，也要求 DN 与出库单相同，已有归属不得冲突。原始报文保留不变。
- `correct --context`：读取合格 SHIPMENT 记录的逐行诊断和候选出库行。只有 REJECTED/PROCESS_FAILED、完整原文才可修正。用原始 `lineIndex`，不要用 Excel 行号或出库行序号。
- `force-close-short`：只处理完整原文中的 CLOSED_SHORT 状态事件，记录必须 REJECTED。理由必填。它依据该条仓库事实越过行覆盖校验，和操作员主动短装关闭的依据不同。

修正 JSON 示例：

```json
{
  "reason": "已核对仓库凭证，换算为箱并归属正确出库行",
  "lines": [
    {"lineIndex": 0, "outboundOrderLineId": "2070000000000000102", "quantity": 10},
    {"lineIndex": 1, "ignored": true}
  ]
}
```

修正只列需要纠偏的报文行。忽略与归属互斥；下标不能重复；至少留一条报文行；归属必须选本单候选行，单位不同时必须填人工确认后、按目标行单位计算的正整数数量。提交会替换已保存的整份修正列表，原文不改；已有修正需要保留时，把它也带上。

结果包含接口真实返回的 `result`、回读的 `record` 和出库单 `order`。HTTP 调用成功后仍可能是 REJECTED/PROCESS_FAILED；以 `result.status`、`record.ingestStatus` 和原因判断。强制短装接口返回布尔值，最终收口看回读记录/单据。若错误中结果标为 UNKNOWN，先查询这两个 ID，再判断能否重试。

需要跨单查看未匹配/孤立的仓库回传、全局失败汇总或执行批量重放（`reprocess-batch`）时，请改用 `oms outbound-writeback-envelopes`（见[运维排障、任务中心与通知插件](ops-diagnostics.md)）。
