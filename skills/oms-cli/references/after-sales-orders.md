# 售后单（已发货仅退款、未发货仅退款、退货退款与仅退货）

覆盖客户售后单（`oms after-sales-orders`）的查询、草稿与额度预检、建单编辑、提交审批、驳回撤回、取消、重生成退货入库单以及退货入库单换仓全流程。命令行示例以 `oms` 开头；内置宿主使用 `oms_cli` 时将 `oms` 后的参数拆为 `args` 数组。雪花 ID 一律保留字符串精度，退款金额建议加引号保持十进制精确。

四种售后类型（`type`）：
- `REFUND_ONLY`（已发货仅退款）：发出去的货客户留着，只退钱。不退实物，无需 `returnLocationId`，但**每一条售后行必须填正的 `refundAmount`**（最多两位小数）。
- `REFUND_UNSHIPPED`（未发货仅退款）：退开了票、没发、也不再发的件数。无需 `returnLocationId`，不用填 `refundAmount`，金额由后端按发票算，运费不退。先取消剩余数量（一件没发的，改小订单数量），`draft` 里才有可退件数。
- `RETURN_AND_REFUND`（退货退款）：须填退货仓 `returnLocationId`，审批通过后生成退货入库单，收货满足条件后触发/生成红冲单。
- `RETURN_ONLY`（仅退货）：须填退货仓 `returnLocationId`，审批通过后仅生成退货入库单，不产生红冲单。

通用写操作规则：
- 先用 `oms after-sales-orders input-schema <动作>` 查看字段契约与示例；所有写操作支持 `--preview`（只读核对前态与版本，与 `--dry-run` 互斥）与 `--dry-run`（仅输出请求计划）。
- 除 `create` 外，所有状态流转与修改命令均支持 `--if-version <version>` 乐观锁校验（与 `--data.version` 一致性核对），避免基于陈旧状态审批或改单。
- **幂等键**：售后单全部 JSON 写操作均发送 `X-OMS-Idempotency-Key`（自动生成并回显在 `meta.idempotency_key`），超时或结果未知时先查 `get` / `timeline` 核实，再按需复用 `--idempotency-key <原键>`。

跨模块衔接：销售订单与发货事实见[销售订单](sales-orders.md)；退货入库单跟踪与收货明细见[入库单查询](inbound-orders.md)；红冲单抵扣与退款见[财务应收与单据模板](finance-receivables.md)第 4 节。

## 第 1 节 列表、状态计数、草稿预检与详情时间线

```bash
# 分页查询、按状态分桶计数、按销售单查询关联售后单（含已取消）
oms after-sales-orders list --keyword 'AS-202612,SO-202612' --status PENDING_APPROVAL --status PROCESSING --type RETURN_AND_REFUND --size 20
oms after-sales-orders list --sales-order-id 2071234567890123456 --size 20
oms after-sales-orders tab-counts --type RETURN_AND_REFUND
oms after-sales-orders by-sales-order 2071234567890123456

# 拉取售后草稿上下文（按 --sales-order-id 或 --sales-order-no 至少传其一；编辑已有草稿时加 --after-sales-order-id 剔除本单占用额度）
oms after-sales-orders draft --sales-order-id 2071234567890123456
oms after-sales-orders draft --sales-order-no SO-20261220-00001 --after-sales-order-id 2071234567890123800

# 查看售后单完整详情（含售后行、退回商品明细、关联退货入库单与可用动作）及操作时间线
oms after-sales-orders get 2071234567890123800
oms after-sales-orders timeline 2071234567890123800
```

- 状态枚举：`DRAFT`（草稿）| `PENDING_APPROVAL`（待审批）| `PROCESSING`（处理中）| `COMPLETED`（已完成）| `CANCELLED`（已取消）。
- 建单前必须先查 `draft`：核对 `creatable`（为 `false` 时查看 `blockReason`）、`types[]`（每种类型的 `available` 与不能选的 `blockReason`）、`defaultReturnLocationId`、各订单行剩余可售后数量/金额额度（未发货仅退款看 `unshippedRefundableQuantity`），以及组套或替代品展开后的 `returnItems` 退回建议（需要显式确认实物退回件时按建议逐行传入 `returnItems`）。

## 第 2 节 新建草稿、编辑、提交与撤回

```bash
# 新建售后单草稿（落 DRAFT 状态）
oms after-sales-orders input-schema create
oms after-sales-orders create --data @after-sales.json --preview
oms after-sales-orders create --data @after-sales.json --yes

# 整份替换编辑草稿（含被驳回退回 DRAFT 的售后单；lines 为全量替换）
oms after-sales-orders input-schema update
oms after-sales-orders update 2071234567890123800 --if-version 0 --data @after-sales-update.json --preview
oms after-sales-orders update 2071234567890123800 --if-version 0 --data @after-sales-update.json --yes

# 提交审批（DRAFT -> PENDING_APPROVAL；--data 可省略，CLI 自动注入当前 version）
oms after-sales-orders input-schema submit
oms after-sales-orders submit 2071234567890123800 --if-version 1 --preview
oms after-sales-orders submit 2071234567890123800 --if-version 1 --yes

# 撤回待审批售后单（PENDING_APPROVAL -> DRAFT；--data 可省略）
oms after-sales-orders input-schema withdraw
oms after-sales-orders withdraw 2071234567890123800 --if-version 2 --preview
oms after-sales-orders withdraw 2071234567890123800 --if-version 2 --yes
```

- `REFUND_ONLY` 与 `RETURN_AND_REFUND` 在原销售单未关联客户时，须在请求体显式提供 `customerId`。
- `REFUND_UNSHIPPED` 用发票上的客户，一般不传 `customerId`；`draft` 的 `invoiceCustomers` 多于一个时必须传其中一个，一张售后单只退一个客户的发票。
- 用到的发票在这张售后单待审批、处理中或已完成时不能作废：先作废红冲单，再取消售后单，最后作废发票。
- `update` 的 `lines` 为**完整替换**，遗漏的明细行会被删除，提交前通过 `--preview` 核对 `before.lines` 与 `after.lines`。

## 第 3 节 审批、驳回、取消、重生成退货入库单与换仓（高危）

```bash
# 审批通过（PENDING_APPROVAL -> PROCESSING；退货类将自动生成退货入库单，高危）
oms after-sales-orders input-schema approve
oms after-sales-orders approve 2071234567890123800 --if-version 2 --preview
oms after-sales-orders approve 2071234567890123800 --if-version 2 --yes

# 驳回至草稿（PENDING_APPROVAL -> DRAFT，须填 reason，高危）
oms after-sales-orders input-schema reject
oms after-sales-orders reject 2071234567890123800 --if-version 2 --data '{"reason":"退货数量超出客户实际反馈"}' --preview
oms after-sales-orders reject 2071234567890123800 --if-version 2 --data '{"reason":"退货数量超出客户实际反馈"}' --yes

# 取消售后单并释放占用额度（须填 reason，高危）
oms after-sales-orders input-schema cancel
oms after-sales-orders cancel 2071234567890123800 --if-version 3 --data '{"reason":"客户放弃退货"}' --preview
oms after-sales-orders cancel 2071234567890123800 --if-version 3 --data '{"reason":"客户放弃退货"}' --yes

# 当无有效退货入库单时重新生成退货入库单（高危；--data 可省略）
oms after-sales-orders input-schema regenerate-return-inbound
oms after-sales-orders regenerate-return-inbound 2071234567890123800 --if-version 3 --preview
oms after-sales-orders regenerate-return-inbound 2071234567890123800 --if-version 3 --yes

# 货还没退到仓库，改到另一个仓收（高危）
oms after-sales-orders input-schema reassign-return-inbound
oms after-sales-orders reassign-return-inbound 2071234567890123800 --data '{"toLocationId":"2070000000000000302","reason":"CAPACITY_LIMIT"}' --preview
oms after-sales-orders reassign-return-inbound 2071234567890123800 --data '{"toLocationId":"2070000000000000302","reason":"CAPACITY_LIMIT"}' --yes
```

- **高危二次确认红线**：`approve`、`reject`、`cancel`、`regenerate-return-inbound` 与 `reassign-return-inbound` 在 `--preview` 返回 `risk: "high"`；**即使首轮提问带有「直接审批 / 直接取消」等措辞，也必须先 `--preview` 展示售后类型、退款金额、退货仓与当前退货入库单状态，等用户新一轮明确确认后再带 `--yes` 执行**。

## 第 4 节 与退货入库单及红冲单的联动

- **退货入库单**：`RETURN_AND_REFUND` 或 `RETURN_ONLY` 审批通过后，系统按 `returnLocationId` 和 `returnItems` 创建退货入库单，可在 `oms after-sales-orders get <id>` 的 `returnInbound` 查看单号与状态，并用 `oms inbound-orders get <inboundOrderId>` 跟踪仓库收货进度。若原退货入库单被取消或不存在有效入库单，可用 `regenerate-return-inbound` 重新生成。
- **退货改到别的仓收**：用 `reassign-return-inbound`。OMS 撤掉原仓的退货入库单，在新仓建一张，售后单的 `returnLocationId` 和 `returnInbound` 一起改过去。返回成功还要看 `created[].status` 和 `rejected[].reasonCode`。`returnInbound.reassigning` 为真表示正在换仓或换到一半停住，这时不能重新生成退货入库单。没换成怎么继续见[入库执行](inbound-lifecycle.md)第 5 节。
- **红冲单生成**：
  - `REFUND_ONLY`、`REFUND_UNSHIPPED` 与 `RETURN_AND_REFUND` 在满足条件时自动或手动生成客户红冲单，可用 `oms credit-notes list --after-sales-order-id <afterSalesOrderId>` 核对是否已生成。
  - 若需要手动补生（例如原红冲单作废后售后单回到 `PROCESSING`，或需手工触发生成），先读取售后单当前 `version`，再执行 `oms credit-notes generate --data '{"afterSalesOrderId":"<id>","afterSalesVersion":<version>}' --preview` 并确认提交；生成后的红冲抵扣发票与现金退款操作见[财务应收与单据模板](finance-receivables.md)第 4 节。
