# 装运与收货通知单（856 ASN / 945 / 944）

覆盖出库发货确认（`SHIPMENT_CONFIRMATION`，945）、预先发货通知（`ADVANCE_SHIP_NOTICE`，856 ASN）与入库收货确认（`RECEIPT_CONFIRMATION`，944）的查询、待处理排查、下游送达证据核验与人工处置。所有 ID 保留字符串精度；内置宿主使用 `oms_cli` 时将 `oms` 后的参数拆为 `args` 数组。

## 第 1 节 列表筛选、待处理计数与按单查询

```bash
# 查看当前商户待处理红点计数（未忽略的异常通知，不含 NO_RECIPIENT）
oms notices pending-count

# 按待处理桶、类型、发出/推送/下游状态、装载号、PO 号与时间筛选
oms notices list --attention true --size 20
oms notices list --type ADVANCE_SHIP_NOTICE --issue-status HELD --issue-status WAITING --size 20
oms notices list --type SHIPMENT_CONFIRMATION --push-status FAILED --downstream-status FAILED --size 20
oms notices list --keyword 'ASN-202612,OB-20261201-0001' --from 2026-12-01T00:00:00 --to 2026-12-05T23:59:59 --size 20
oms notices list --load-no 'LOAD-001' --po-no 'PO-8801' --size 20

# 按已知出库单 ID 或入库单 ID 查关联通知（合并出库主单会自动含所有来源单的通知）
oms notices by-outbound-order <outboundOrderId>
oms notices by-inbound-order <inboundOrderId>
```

- **筛选枚举**（`--type`、`--send-timing`、`--push-status`、`--downstream-status`、`--issue-status` 均支持重复传或逗号分隔）：
  - `--type`：`SHIPMENT_CONFIRMATION` | `ADVANCE_SHIP_NOTICE` | `RECEIPT_CONFIRMATION`
  - `--send-timing`：`EACH_SHIPMENT` | `ORDER_COMPLETE` | `BY_LOAD` | `BY_PO` | `BY_DN` | `BY_PO_ACROSS_LOADS` | `RECEIPT_COMPLETE` | `RECEIVE_TASK_COMPLETE`
  - `--push-status`：`PENDING` | `FAILED` | `RECEIVED` | `PROCESSED` | `PROCESSING_FAILED` | `NO_RECIPIENT`
  - `--downstream-status`：`NOT_REPORTED` | `DELIVERED` | `FAILED`
  - `--issue-status`：`WAITING` | `HELD` | `ISSUED` | `CANCELLED`
- `--attention true` 仅匹配存在待处理原因且未人工忽略的通知（覆盖 `HELD`、`WAIT_OVERDUE`、`PUSH_FAILED`、`PROCESSING_FAILED`、`DOWNSTREAM_FAILED`；`NO_RECIPIENT` 不计入待处理）。
- `--from` / `--to` 使用不带时区偏移的 UTC ISO 本地时间（如 `2026-12-01T00:00:00`）；`--keyword` 最多 200 个去重前缀词。

## 第 2 节 通知详情与下游送达完整证据

```bash
# 查看通知单完整详情（含 notification、shipments、pushes、load、orders、receipt）
oms notices get <noticeId>
oms notices get <noticeId> --section pushes --size 20
oms notices get <noticeId> --section shipments --size 20
oms notices get <noticeId> --section receipt.lines --size 50

# 读取某次推送轮次的完整下游送达证据原文（如完整 EDI X12 报文；get 详情中仅含前 2000 字符预览）
oms notices downstream-evidence <noticeId> <pushId>
```

- `pushes[]` 按 `pushSeq` 升序排列，含 `pushReason`（`FIRST` / `REVISION` / `RESEND`）、`status`、`httpStatus`、`downstreamStatus`、`downstreamReason`、`downstreamEvidenceLength` 与前 2000 字符预览 `downstreamEvidencePreview`。需要完整原文时，取 `pushes[].id` 调 `downstream-evidence <noticeId> <pushId>`。
- 挂起的 ASN 原因在 `notification.holdReasons[]`（如 `ORDER_NOT_FOUND`、`SHIPMENT_NOT_REPORTED`、`PO_MISSING`、`PO_SPLIT`、`SHIP_TO_MISMATCH`、`ORDER_NOT_COMPLETE`）。

## 第 3 节 重发通知与忽略待处理提醒

```bash
# 重发单张已发出（ISSUED）通知（若最新轮次仍有 PENDING 投递则立即重试，否则新开 RESEND 轮次）
oms notices resend <noticeId> --preview
oms notices resend <noticeId> --yes

# 批量重发（1–200 条，高危）
oms notices input-schema resend-batch
oms notices resend-batch --data '{"ids":["<id1>","<id2>"]}' --preview
oms notices resend-batch --data '{"ids":["<id1>","<id2>"]}' --yes

# 忽略单条或批量待处理提醒（不修复底层推送/挂起问题；若后续 attentionReason 变化会自动重新出现）
oms notices input-schema ignore-attention
oms notices ignore-attention <noticeId> --data '{"note":"已与零售商 EDI 团队线下核对确认"}' --preview
oms notices ignore-attention <noticeId> --data '{"note":"已与零售商 EDI 团队线下核对确认"}' --yes

oms notices input-schema ignore-attention-batch
oms notices ignore-attention-batch --data '{"ids":["<id1>","<id2>"],"note":"批量确认已线下闭环"}' --preview
oms notices ignore-attention-batch --data '{"ids":["<id1>","<id2>"],"note":"批量确认已线下闭环"}' --yes
```

- `resend` 仅允许 `issueStatus=ISSUED` 的通知；非 `ISSUED` 的等待/挂起单须先查明原因或通过第 4 节放行/重判。
- `ignore-attention` 仅允许存在当前 `attentionReason` 且尚未忽略（`attentionIgnoredAt=null`）的通知；`--data` 可省略。
- **高危红线**：`notices resend-batch`（批量对外重推最多 200 张通知）与 `notices ignore-attention-batch`（批量清除待处理红点）在 `--preview` 返回 `risk: "high"`；**即使首轮要求「直接执行」，也必须先 `--preview` 展示目标与风险，等用户新一轮明确确认后再带 `--yes` 提交**。批量结果逐条看 `results[]` 中的 `success` 与 `reason`，不把 HTTP 成功当作全部成功。

## 第 4 节 按车 ASN 放行、取消与重新判定

```bash
# 放行 WAITING / HELD 的按车预先发货通知（立即按本车已就绪发运批次发出并推送，高危）
oms notices input-schema release
oms notices release <noticeId> --data '{"note":"已与承运商核对装车清单，先按已就绪发运发出"}' --preview
oms notices release <noticeId> --data '{"note":"已与承运商核对装车清单，先按已就绪发运发出"}' --yes

# 取消 WAITING / HELD 的按车预先发货通知（置为 CANCELLED，不再自动发出，高危）
oms notices cancel <noticeId> --preview
oms notices cancel <noticeId> --yes

# 按当前装载发运与规则重新判定未发出的按车 ASN（可恢复 CANCELLED；若该车已无此分组则会被清理并返回 stillExists=false）
oms notices re-evaluate <noticeId> --preview
oms notices re-evaluate <noticeId> --yes

# 按出库单重新判定（同时评估 4 种 ASN 分组并按零售商/商户规则补出缺失的发货确认）
oms notices re-evaluate-outbound <outboundOrderId> --preview
oms notices re-evaluate-outbound <outboundOrderId> --yes
```

- `release`、`cancel`、`re-evaluate` 仅适用于**按车汇总的 `ADVANCE_SHIP_NOTICE`**（带 `loadId` / `load`）：
  - `release` 与 `cancel` 仅允许 `issueStatus` 为 `WAITING` 或 `HELD`；`release` 不传 `--data` 时 CLI 自动发送 `{}`。
  - `re-evaluate` 允许 `WAITING`、`HELD`、`CANCELLED`，不允许已 `ISSUED` 的单；返回 `stillExists: false` 表示该装载分组已不存在且未发出单已被清理。
- `re-evaluate-outbound` 返回 `advanceShipNotices`（按零售商汇总方式判定的 ASN 列表，未配置时为 `null`）与 `shipmentConfirmation`（含 `outcome`：`GENERATED | SOURCE_NOT_ALLOWED | TYPE_NOT_ALLOWED | ORDER_NOT_COMPLETE | NO_SHIPMENT | UP_TO_DATE` 及 `noticeNos`）。
- **高危红线**：`notices release`（立即放行并对外推送 856 ASN，发出后不可撤回）与 `notices cancel`（停止自动发出 ASN）在 `--preview` 返回 `risk: "high"`；**必须先 `--preview` 展示挂起原因与影响并等用户新一轮明确确认后再带 `--yes` 执行**。

## 第 5 节 商户默认配置与入库按单补出入口

以下 3 组配置/补出命令保留在对应出库/入库资源下，与本分册配合使用：

- 出库发货确认默认设置：`oms outbound-orders confirmation-setting`（详见[出库文件任务、设置与回传](outbound-operations.md)）。
- 入库收货确认默认设置：`oms inbound-orders confirmation-setting`（详见[入库文件任务与收货确认](inbound-operations.md)）。
- 入库按单补出收货确认：`oms inbound-orders backfill-confirmation <inboundOrderId> --yes`（详见[入库文件任务与收货确认](inbound-operations.md)），生成后用 `oms notices by-inbound-order <inboundOrderId>` 跟踪推送与送达状态。
