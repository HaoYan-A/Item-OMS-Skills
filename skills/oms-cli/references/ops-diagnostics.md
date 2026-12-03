# 运维排障、任务中心与通知插件

覆盖商户级运维可观测与排障（Webhook 投递、MCP 日志、异步任务、仓库回传信封）、全市场插件生命周期及错误码字典，以及站内通知、用户订阅和告警邮件收件人管理。内置宿主使用 `oms_cli` 时将 `oms` 后的参数拆为 `args` 数组。

## 第 1 节 Webhook 投递日志与死信重放

用于排查事件推送是否发出、下游接口返回了什么 HTTP 状态/报文，以及重放进入死信（`DEAD`）的投递。

```bash
# 全局统计与支持的事件类型
oms webhook-deliveries summary --window 7d --tz America/Los_Angeles
oms webhook-deliveries event-types --size 100

# 筛选投递记录（支持 --status PENDING|DELIVERED|DEAD|CANCELLED、--failed-only true、--installation-code 等）
oms webhook-deliveries list --failed-only true --size 20
oms webhook-deliveries list --status DEAD --event-type sales.order.created.v1 --size 10

# 查看单条详情与某次尝试的完整 HTTP 请求/响应报文（UUID 从 get 返回的尝试记录中取）
oms webhook-deliveries get <deliveryId>
oms webhook-deliveries exchange <deliveryId> <deliveryIdUuid>

# 按插件实例查询（同时接受 installationCode 或数字 installationId，CLI 自动转换）
oms webhook-deliveries installation-summary <installationCodeOrId>
oms webhook-deliveries installation-list <installationCodeOrId> --limit 50
oms webhook-deliveries installation-dead <installationCodeOrId>
oms webhook-deliveries installation-logs <installationCodeOrId> <deliveryId>

# 重放死信投递（仅 status=DEAD 允许重放）
oms webhook-deliveries replay <installationCodeOrId> <deliveryId> --preview
oms webhook-deliveries replay <installationCodeOrId> <deliveryId> --yes
```

- `list` 支持的时间筛选为 `--from` / `--to`（带时区偏移的 ISO-8601 时间），还可按 `--event-id`、`--target-id`（自定义应用目标 ID）、`--endpoint-url` 子串筛选。
- `replay` 前 CLI 会先读取投递详情，非 `DEAD` 状态会直接拦截，避免重复推送在途或已成功事件。

## 第 2 节 Agent 与插件 MCP 调用日志

用于排查 AI Agent 或插件通过 MCP 调用 OMS / 外部能力时的报错、慢请求与上下文参数。

```bash
# 商户级 Agent MCP 调用汇总与检索
oms mcp-logs summary --window 24h
oms mcp-logs list --error-only true --size 20
oms mcp-logs list --keyword 'outbound' --min-latency-ms 2000 --from 2026-12-01T00:00:00Z --size 20
oms mcp-logs get <logId>

# 单插件实例 MCP 调用日志
oms mcp-logs installation-list <installationCode> --keyword 'sync' --size 20
oms mcp-logs installation-get <installationCode> <logId>
```

- **筛选差异**：商户级 `mcp-logs list` 支持 `--error-only true|false`；单插件实例 `installation-list` 后端不接受 `errorOnly`，请用 `--keyword`、`--request-id`、`--min-latency-ms`、`--from`、`--to` 定位。

## 第 3 节 异步任务中心

用于追踪、取消或重试后台批处理任务（如导入导出、批量自动关联商品、批量重算搁置单等）。

```bash
# 查看任务列表（--type 如 OUTBOUND_ORDER_EXPORT、WAREHOUSE_ITEM_AUTO_LINK）
oms tasks list --status FAILED --size 20
oms tasks list --type OUTBOUND_ORDER_EXPORT --from 2026-12-01T00:00:00Z --size 10

# 看进度计数、失败原因与结果文件 ID，以及逐条子项明细
oms tasks get <taskId>
oms tasks items <taskId> --status FAILED --size 50
oms tasks items <taskId> --seq-no-after 100 --size 50

# 取消尚未开始（QUEUED）的任务
oms tasks cancel <taskId> --preview
oms tasks cancel <taskId> --yes

# 重试终态（COMPLETED / FAILED / CANCELLED）任务（服务端将失败/待办子项克隆到新任务）
oms tasks retry <taskId> --preview
oms tasks retry <taskId> --yes
```

- 任务主状态：`QUEUED | RUNNING | COMPLETED | FAILED | CANCELLED`；子项状态：`PENDING | SUCCEEDED | FAILED | SKIPPED`。
- `cancel` 仅允许 `QUEUED`；`retry` 仅允许 `COMPLETED | FAILED | CANCELLED`。涉及出库/入库导入导出文件下载时，仍分别按[入库文件任务与收货确认](inbound-operations.md)和[出库文件任务、设置与回传](outbound-operations.md)的专用命令操作。

## 第 4 节 仓库回传信封全局排查与处置

当仓库回传的入库/出库事件**尚未匹配到 OMS 单据**（孤立/拒收信封）、需要**跨单看全局失败汇总与 `rawPayload` 原始报文**，或需要**批量重放**时，使用以下两组信封命令（已知单据 ID 逐单核对时也可从[入库单查询](inbound-orders.md)或[出库文件任务、设置与回传](outbound-operations.md)的 `sync-records` 进入）。

### 入库回传信封（`inbound-receipt-envelopes`）

```bash
oms inbound-receipt-envelopes summary --window 7d
oms inbound-receipt-envelopes list --status REJECTED --status PROCESS_FAILED --size 20
oms inbound-receipt-envelopes by-external-code <externalCode> --location-id <locationId>
oms inbound-receipt-envelopes get <envelopeId>

# 重处理 REJECTED / PROCESS_FAILED 信封
oms inbound-receipt-envelopes reprocess <envelopeId> --preview
oms inbound-receipt-envelopes reprocess <envelopeId> --yes

# 仅 REJECTED + FACILITY_UNRESOLVED：绑定 OMS 仓库编码并重放
oms inbound-receipt-envelopes input-schema resolve-location
oms inbound-receipt-envelopes resolve-location <envelopeId> --data '{"facilityCode":"FAC68"}' --preview
oms inbound-receipt-envelopes resolve-location <envelopeId> --data '{"facilityCode":"FAC68"}' --yes
```

- `list` 支持重复传 `--status`（`RECEIVED | PROCESSING | PROCESSED | DUPLICATE_IGNORED | STALE_IGNORED | PROCESS_FAILED | REJECTED`）与 `--report-type`（`RECEIPT_SNAPSHOT | ORDER_IMPORT | RECEIPT_CONFIRMATION`），并支持 `--external-code`、`--installation-code`、`--from`、`--to`。列表默认不含 `rawPayload`，查原始报文请调 `get <envelopeId>`。

### 出库回传信封（`outbound-writeback-envelopes`）

```bash
oms outbound-writeback-envelopes summary --window 7d
oms outbound-writeback-envelopes list --status REJECTED --status PROCESS_FAILED --size 20
oms outbound-writeback-envelopes list --keyword 'DN-1001,OB-20261201-0001' --report-type SHIPMENT --size 20
oms outbound-writeback-envelopes by-dn <dn> --location-id <locationId>
oms outbound-writeback-envelopes get <envelopeId>
oms outbound-writeback-envelopes correction-context <envelopeId>

# 单条重放 / 补仓库编码 / 纠偏行映射后重放
oms outbound-writeback-envelopes reprocess <envelopeId> --preview
oms outbound-writeback-envelopes resolve-location <envelopeId> --data '{"facilityCode":"FAC68"}' --preview
oms outbound-writeback-envelopes input-schema correct-and-reprocess
oms outbound-writeback-envelopes correct-and-reprocess <envelopeId> --data '{"lines":[{"lineIndex":0,"outboundOrderLineId":"<lineId>","quantity":2}],"reason":"核对仓库凭证修正行映射"}' --preview

# 批量重放（1-200 条，高危）与强制短装收口（高危）
oms outbound-writeback-envelopes input-schema reprocess-batch
oms outbound-writeback-envelopes reprocess-batch --data '{"ids":["<id1>","<id2>"]}' --preview
oms outbound-writeback-envelopes force-close-short <envelopeId> --data '{"reason":"仓库确认剩余缺货，按实发收口"}' --preview
```

- `list` 支持重复传 `--status`（含 `CANCELLED_IGNORED`、`FORCE_RECORDED`）、`--report-type`（`SHIPMENT | STATUS_EVENT | SNAPSHOT | ORDER_IMPORT`）、`--keyword`（DN/单号，可逗号分隔或重复传）、`--installation-code`、`--from`、`--to`。
- 处置前置条件：`reprocess` 仅限 `REJECTED`/`PROCESS_FAILED`；`resolve-location` 仅限 `REJECTED` 且原因为 `FACILITY_UNRESOLVED`/`FACILITY_MISSING`；`correct-and-reprocess` 仅限 `REJECTED`/`PROCESS_FAILED` 的 `SHIPMENT` 报文（`lineIndex` 取自 `correction-context` 且不可重复；`ignored: true` 不可同时传 `outboundOrderLineId` 或 `quantity`，未忽略时须传 `outboundOrderLineId`）；`force-close-short` 仅限 `REJECTED` 的 `CLOSED_SHORT` `STATUS_EVENT` 报文。
- **高危红线**：`outbound-writeback-envelopes reprocess-batch` 与 `force-close-short` 在 `--preview` 返回 `risk: "high"`；前者可能批量改写出库状态、发运记录与库存，后者会永久短装关闭关联出库单。**即使首轮要求「直接执行」，也必须先 `--preview` 并停下来等用户新一轮明确确认后，才能带 `--yes` 提交**。

## 第 5 节 全市场插件生命周期、技能与错误码字典

销售渠道、外部仓储与承运商账号连接请优先使用[连接中心](connections.md)；**非连接类市场应用**、跨类目查装机、查插件声明的 Agent 技能或查询平台统一插件错误码字典时，使用 `oms plugins`：

```bash
# 查询市场目录、已安装实例、插件声明技能与错误码字典
oms plugins marketplace
oms plugins installations
oms plugins installation <installationCode>
oms plugins skills --plugin shopify
oms plugins error-catalog --code AUTH --size 100
oms plugins error-catalog --category BUSINESS_FATAL --size 100

# 安装任意市场插件（不限连接中心三大类目）
oms plugins input-schema install
oms plugins install --data '{"pluginCode":"<pluginCode>","displayName":"<自定义名称>"}' --preview
oms plugins install --data '{"pluginCode":"<pluginCode>","displayName":"<自定义名称>"}' --yes

# PENDING_SETUP 时重领一次性授权链接 / 重命名 / 卸载（高危）
oms plugins setup-url <installationCode> --yes
oms plugins rename <installationCode> --data '{"displayName":"<新名称>"}' --yes
oms plugins uninstall <installationCode> --preview
oms plugins uninstall <installationCode> --yes
```

- 支持多实例（`multiInstance: true`）的插件在 `install` 时须传 `displayName`；`install` 返回 `setupUrl` 与 `authLink`，需用户在 OMS 页面完成授权。
- `error-catalog` 的 `--category` 取值：`PROTOCOL_TRANSIENT`（可重试协议瞬态错误）、`BUSINESS_REJECT`（业务拒收）、`BUSINESS_FATAL`（不可自动恢复的业务致命错误）、`UNKNOWN`。
- **高危红线**：`plugins uninstall` 在 `--preview` 返回 `risk: "high"`（并对已装机实例拉取影响评估）；**必须先 `--preview` 展示影响并等用户新一轮明确确认后，才能带 `--yes` 执行**。

## 第 6 节 站内通知、用户订阅与告警邮件收件人

注意作用域区别：
- **站内通知消息**：当前商户维度。
- **告警邮件收件人**（`email-recipient*`）：**当前用户 + 当前商户维度**（仅创建者本人可见、修改与删除）。
- **用户通知订阅偏好**（`subscriptions*`）：**当前用户 + 租户维度**（不按商户隔离）。

```bash
# 站内通知列表、未读计数与标记已读（增量游标事件见 notification-events since）
oms notifications list --unread-only true --size 20
oms notifications unread-count
oms notifications read <messageId> --yes
oms notifications read-all --preview
oms notifications read-all --yes
oms notification-events since --since-id 0 --limit 50

# 查询全量事件类型目录与当前用户 BELL/EMAIL 订阅状态（--size 100 一次取全量）
oms notifications event-types --size 100
oms notifications subscriptions --size 100
oms notifications input-schema subscriptions-set
oms notifications subscriptions-set --data '{"items":[{"eventType":"PushFailedToWMS","channel":"EMAIL","enabled":true}]}' --preview
oms notifications subscriptions-set --data '{"items":[{"eventType":"PushFailedToWMS","channel":"EMAIL","enabled":true}]}' --yes

# 重置当前用户所有通知订阅为推荐默认值（高危）
oms notifications subscriptions-reset --preview
oms notifications subscriptions-reset --yes

# 当前用户在当前商户下的额外告警邮件收件人管理
oms notifications email-recipients
oms notifications input-schema email-recipient-create
oms notifications email-recipient-create --data '{"email":"ops@example.com","displayName":"Fulfillment Ops","locale":"zh-CN","eventTypes":["PushFailedToWMS"]}' --preview
oms notifications email-recipient-create --data '{"email":"ops@example.com","displayName":"Fulfillment Ops","locale":"zh-CN","eventTypes":["PushFailedToWMS"]}' --yes

# 更新收件人（CLI 自动保留未传字段；仅显式传 null 才清空 displayName/locale）
oms notifications email-recipient-update <recipientId> --data '{"displayName":"Warehouse Alerts","eventTypes":["PushFailedToWMS","OrderException"]}' --preview
oms notifications email-recipient-update <recipientId> --data '{"locale":null}' --yes

# 删除收件人（高危）
oms notifications email-recipient-delete <recipientId> --preview
oms notifications email-recipient-delete <recipientId> --yes
```

- 修改订阅或新增邮件收件人前，先运行 `oms notifications event-types` 获取真实 `eventType` 编码（告警邮件收件人仅接受非定向事件类型）。`locale` 仅支持 `en`、`zh-CN` 或 `null`（跟随商户默认）。
- **高危红线**：`notifications subscriptions-reset`（清空全部个人定制订阅）与 `notifications email-recipient-delete`（移除告警收件人）均在 `--preview` 返回 `risk: "high"`；**即使首轮要求「直接执行」，也必须先 `--preview` 并停下来等用户新一轮明确确认后，才能带 `--yes` 提交**。
