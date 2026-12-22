# 独立运单、物流追踪与出库换仓单

覆盖独立运单（`oms shipping-orders`）的检索、建单、编辑、状态推进、物流轨迹刷新/恢复与直连面单操作，以及出库换仓单（`oms outbound-reassignments`）的追踪、重试、改派与作废。所有 ID 保留字符串精度；内置宿主使用 `oms_cli` 时将 `oms` 后的参数拆为 `args` 数组。

若从**出库单维度**处理关联运单建单、规则询价、下载面单或 BOL/装箱单附件，优先使用[出库单的运单、面单与附件](outbound-shipping.md)；发起新换仓任务请使用 `oms outbound-orders reassign`（见[出库执行](outbound-lifecycle.md)）。

## 第 1 节 运单列表、状态统计与详情

```bash
# 商户级状态/面单/异常分桶计数
oms shipping-orders tab-counts

# 多条件筛选运单（--status / --label-status / --tracking-status / --carrier-ids 支持重复传或逗号分隔）
oms shipping-orders list --status CREATED,SHIPPED --business-type MANUAL --counts --size 20
oms shipping-orders list --ship-method SP --label-status NONE,QUOTED --has-exception true --size 20
oms shipping-orders list --tracking-status BLOCKED,STOPPED --from 2026-12-01T00:00:00Z --to 2026-12-05T23:59:59Z --size 20
oms shipping-orders list --carrier-keyword 'UPS' --summary --size 20

# 查看运单完整详情、字段裁剪或子集合分页
oms shipping-orders get <shippingOrderId> --summary
oms shipping-orders get <shippingOrderId> --fields order.orderNo,order.status,order.trackingNo,order.trackingStatus,order.trackingBlocker
oms shipping-orders get <shippingOrderId> --section trackingEvents --size 20
oms shipping-orders get <shippingOrderId> --section packages --size 20
```

- `list` 筛选取值：
  - `--status`：`CREATED` | `SHIPPED` | `IN_TRANSIT` | `DELIVERED` | `EXCEPTION` | `CANCELLED` | `CLOSED` | `FORCE_CLOSED`
  - `--business-type`：`OUTBOUND` | `MANUAL`
  - `--ship-method`：`SP` | `LTL` | `TL` | `WILL_CALL`
  - `--label-status`：`NONE` | `QUOTED` | `BOOKED` | `VOIDED`（CLI 自动转大写）
  - `--tracking-status`：`TRACKING` | `STOPPED` | `BLOCKED` | `NONE`
  - `--from` / `--to` 须为带时区偏移的 ISO-8601 时间（如 `2026-12-01T00:00:00Z`）；同时传 `--carrier-ids` 与 `--carrier-keyword` 时后端仅按 `carrierIds` 过滤。
- `get` 支持 `--section`：`addresses`、`references`、`lines`、`pallets`、`packages`、`stops`、`legs`、`trackingEvents`、`shipments`、`attachments`。

## 第 2 节 独立运单创建、编辑与生命周期推进

```bash
# 查看离线输入契约
oms shipping-orders input-schema
oms shipping-orders input-schema create
oms shipping-orders input-schema update

# 新建独立运单（MANUAL，至少含 SHIP_FROM 与 SHIP_TO 两个唯一地址及至少 1 条明细行）
oms shipping-orders create --data @shipping-order.json --dry-run
oms shipping-orders create --data @shipping-order.json --preview
oms shipping-orders create --data @shipping-order.json --yes

# 修改 CREATED 运单（头字段增量合并；addresses/lines/references/packages 传入即全量替换，不支持修改 pallets）
oms shipping-orders update <shippingOrderId> --data '{"carrierName":"UPS","trackingNo":"1Z999AA10123456784"}' --preview
oms shipping-orders update <shippingOrderId> --data '{"carrierName":"UPS","trackingNo":"1Z999AA10123456784"}' --yes

# 推进状态：CREATED -> SHIPPED -> IN_TRANSIT -> DELIVERED，或标记 EXCEPTION / CANCELLED
oms shipping-orders ship <shippingOrderId> --data '{"trackingNo":"1Z999AA10123456784","carrierName":"UPS"}' --preview
oms shipping-orders ship <shippingOrderId> --data '{"trackingNo":"1Z999AA10123456784","carrierName":"UPS"}' --yes
oms shipping-orders start-transit <shippingOrderId> --preview
oms shipping-orders start-transit <shippingOrderId> --yes
oms shipping-orders deliver <shippingOrderId> --preview
oms shipping-orders deliver <shippingOrderId> --yes

oms shipping-orders mark-exception <shippingOrderId> --data '{"reason":"承运商反馈收货地址无法投递"}' --preview
oms shipping-orders mark-exception <shippingOrderId> --data '{"reason":"承运商反馈收货地址无法投递"}' --yes

oms shipping-orders cancel <shippingOrderId> --data '{"reason":"发货计划取消","voidLabel":true}' --preview
oms shipping-orders cancel <shippingOrderId> --data '{"reason":"发货计划取消","voidLabel":true}' --yes
```

- **修改保护**：仅 `status=CREATED` 可 `update`。若 `bookingStatus=BOOKED`，禁止修改 `addresses` 或 `packages`；若 `bookingStatus=QUOTED`，修改 `addresses` 或 `packages` 会使现有报价全部失效并清空 `bookingStatus`。
- **状态机约束**：`ship` 仅允许 `CREATED`（`--data` 可选，可覆盖 `trackingNo`/`carrierName`/`bolNo`/`proNo`）；`start-transit` 仅允许 `SHIPPED`；`deliver` 仅允许 `IN_TRANSIT`；`mark-exception` 允许 `CREATED | SHIPPED | IN_TRANSIT`；`cancel` 仅允许 `CREATED`（`voidLabel: true` 且存在已购面单时先向承运商作废面单，作废失败则不会取消运单）。
- **高危红线**：`shipping-orders deliver`（进入终态已签收，不可回退）与 `shipping-orders cancel`（永久取消运单，且 `voidLabel: true` 会触发承运商作废/退费）在 `--preview` 返回 `risk: "high"`；**必须先 `--preview` 展示状态与面单影响，等用户新一轮明确确认后再带 `--yes` 提交**。

## 第 3 节 物流轨迹刷新与恢复跟踪

```bash
# 请归属插件立即查询一次轨迹（插件未声明该能力时回退 OMS 同步拉取）
oms shipping-orders tracking-refresh <shippingOrderId> --preview
oms shipping-orders tracking-refresh <shippingOrderId> --yes

# 请归属插件重新开始跟踪已停止跟踪的运单
oms shipping-orders tracking-resume <shippingOrderId> --preview
oms shipping-orders tracking-resume <shippingOrderId> --yes
```

- 返回字段解释：
  - `mode=REQUESTED`：已通知归属插件，具体看 `outcome`（`ACCEPTED` 已受理异步上报；`DEFERRED` 被延后，看 `deferReason`：`RATE_LIMITED | QUOTA_EXCEEDED | ALREADY_QUEUED` 与 `nextAttemptAt`）。
  - `mode=SYNCED`：由 OMS 直接同步拉取完成，`advanced=true` 表示本次拉取推进了运单/包裹状态。
- 每次操作都会在 `trackingEvents` 中记录 `TRACKING_REFRESH` / `TRACKING_RESUME` 留痕；后续可用 `oms shipping-orders get <id> --section trackingEvents` 核实新轨迹。

## 第 4 节 运单直连面单询价、购买、上传、推仓与作废

适用于独立运单（`MANUAL`）或已知 `shippingOrderId` 直接操作面单的场景：

```bash
# 查看最新报价与过期标记 / 发起实时询价
oms shipping-orders label rates <shippingOrderId>
oms shipping-orders input-schema label.quote
oms shipping-orders label quote <shippingOrderId> --data '{"signatureType":"NONE"}' --preview
oms shipping-orders label quote <shippingOrderId> --data '{"signatureType":"NONE"}' --yes

# 购买最新一轮未过期报价（产生真实运费，高危）
oms shipping-orders input-schema label.buy
oms shipping-orders label buy <shippingOrderId> --data '{"rateId":"<rateId>","labelFormat":"PDF_4X6"}' --preview
oms shipping-orders label buy <shippingOrderId> --data '{"rateId":"<rateId>","labelFormat":"PDF_4X6"}' --yes

# 上传自有 PDF 面单 / 关联出库单重试推仓
oms shipping-orders input-schema label.upload
oms shipping-orders label upload <shippingOrderId> --data '{"labelFormat":"PDF_4X6","labels":[{"file":"samples/label.pdf","trackingNo":"TEST-TRACK-001"}]}'
oms shipping-orders label push <shippingOrderId> --preview
oms shipping-orders label push <shippingOrderId> --yes

# 作废 CREATED + BOOKED 面单（常规作废，高危）及异常待办补救
oms shipping-orders label void <shippingOrderId> --preview
oms shipping-orders label void <shippingOrderId> --yes
oms shipping-orders label retry-void <shippingOrderId> --yes
oms shipping-orders label void-locally <shippingOrderId> --yes
oms shipping-orders label confirm-purchase-verified <shippingOrderId> --yes
```

- `label quote` / `label buy` 要求运单为 `CREATED` 且未 `BOOKED`；`label buy` 仅接受最新一轮（`quoteRound`）且未过期的 `rateId`，`labelFormat` 受报价 `labelFormats` 限制。响应丢失或超时时先用 `shipping-orders get <id>` 核实是否已出单，**切勿重复买单**。
- `label upload` 的 `file` 可以是路径、网址或 base64，见 [传文件](file-sources.md)。
- `label push` 仅适用于 `primarySourceType=OUTBOUND` 的运单。
- `label void` 适用于任意 `CREATED` + `BOOKED` 运单（已购面单调承运商作废/退款，上传或渠道面单在 OMS 标记作废）；仅当产生 `labelTodo=VOID_FAILED` / 物流断连 / `PURCHASE_UNVERIFIED` 异常待办时使用 `retry-void`、`void-locally`、`confirm-purchase-verified`。
- **高危红线**：`shipping-orders label buy`（产生真实面单费用）与 `shipping-orders label void`（作废承运商面单/退款）在 `--preview` 返回 `risk: "high"`；**即使首轮要求「直接买/直接作废」，也必须先 `--preview` 展示金额、承运商与风险并等用户新一轮明确确认后再带 `--yes` 提交**。

## 第 5 节 出库换仓单查询与异常处置（`outbound-reassignments`）

发起换仓后（`oms outbound-orders reassign`，见[出库执行](outbound-lifecycle.md)第 5 节），用 `oms outbound-reassignments` 追踪原仓撤单与目标仓下发进度，并处理卡住或失败的换仓单：

```bash
# 按状态、换仓批次号或原出库单 ID 查询换仓单
oms outbound-reassignments list --status FAILED,PENDING --size 20
oms outbound-reassignments list --batch-no 'RA-BATCH-20261201-0001' --size 20
oms outbound-reassignments list --outbound-order-id <outboundOrderId> --size 20
oms outbound-reassignments get <reassignmentId>

# 重试 FAILED 换仓单（从原失败阶段 CANCELLING 或 DISPATCHING 继续）
oms outbound-reassignments retry <reassignmentId> --preview
oms outbound-reassignments retry <reassignmentId> --yes

# 改派到新目标仓并立即重试（仅 FAILED 且尚未生成 newOutboundOrderId，跳过库存预检，高危）
oms outbound-reassignments input-schema redirect
oms outbound-reassignments redirect <reassignmentId> --data '{"toLocationId":"<newLocationId>","remark":"原目标仓拒单，改派备用仓"}' --preview
oms outbound-reassignments redirect <reassignmentId> --data '{"toLocationId":"<newLocationId>","remark":"原目标仓拒单，改派备用仓"}' --yes

# 作废尚未进入原仓撤单的 PENDING 换仓单（不可恢复，高危）
oms outbound-reassignments void <reassignmentId> --preview
oms outbound-reassignments void <reassignmentId> --yes
```

- 换仓单状态：`PENDING` | `CANCELLING` | `DISPATCHING` | `COMPLETED` | `FAILED` | `VOIDED`；失败阶段 `failedPhase` 为 `CANCELLING` 或 `DISPATCHING`，具体原因看 `failReason`。
- `redirect` 新目标仓必须从 `oms locations fulfillment-eligible` 核实，不得等于原仓 `fromLocationId`；一旦已生成 `newOutboundOrderId`，不可再改派（需针对新出库单单独处理）。
- **高危红线**：`outbound-reassignments redirect`（跳过目标仓库存预检并立即重派）与 `outbound-reassignments void`（永久作废待处理换仓单）在 `--preview` 返回 `risk: "high"`；**必须先 `--preview` 展示原仓/目标仓与影响，等用户新一轮明确确认后再带 `--yes` 提交**。
