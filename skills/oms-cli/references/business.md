# 业务查询与销售写操作

命令行示例以 `oms` 开头；内置宿主有 `oms_cli` 时，将后面的参数拆为 `args` 数组。遵守入口的上下文、权限与确认要求。

## 第 1 节 查询命令面

| 资源 | 动词 | 说明 |
|---|---|---|
| sales-orders | list, get <id>, payments <id>, envelopes <id>, pending-count | 支持 status、financial-status、invoice-status、from/to |
| fulfillment-orders | list, get <id>, uom-preview | 履约单 |
| inbound-orders | list, get <id>, sync-records <id>, create, edit, cancel, sync 等 | `list --counts` 返回未清异常数，详情按 SKU 和单位分别给出应收、实收。[入库单](inbound-orders.md) |
| outbound-orders | list, get <id>, sync-records <id>, create, edit, cancel, sync 等 | 列表加 `--counts` 可查待处理数，详情含单据进度与各 SKU 实发量。[出库单查询与 SQL](outbound-orders.md) |
| shipping-orders | list, get <id> | 运单 |
| dispatch | decisions, decision <id> | 分仓决策 |
| inventory | list, get, bucket, lines, ledger, low-stock 等 | [库存查询、数量来源与商品阈值](inventory.md) |
| customers | list, get, create, update, delete 等 | 客户联系人、地址、地区及导入见[客户](party-customers.md) |
| suppliers | list, get, create, update, delete, procurement, contact, address | 采购默认值、联系人与地址见[供应商](party-suppliers.md) |
| payment-terms | list, create, update, delete | 客户与供应商共用的账期字典见[账期](payment-terms.md) |
| invoices | list, summary, by-order <id>, draft, get <id>, pdf <id>, email-draft <id>, create, batch-create, send-email, void, settings | 销售发票、批量开票、PDF/邮件与开票设置见[财务应收与单据模板](finance-receivables.md) |
| document-templates | list, defaults, get <id>, versions <id>, version <id> <n>, preview, create, save, set-default, delete | 发票/账单/红冲单 PDF 模板管理见[财务应收与单据模板](finance-receivables.md) |
| customer-payments | list, summary, open-invoices, get <id>, create, apply, revoke-application, refund, void-refund, void, update | 客户收款、发票核销与退款见[财务应收与单据模板](finance-receivables.md) |
| credit-notes | list, summary, get <id>, pdf <id>, generate, apply, revoke-application, refund, void-refund, void | 客户红冲单、抵扣与退款见[财务应收与单据模板](finance-receivables.md) |
| bills | list, summary, draft, by-purchase-order <id>, get <id>, pdf <id>, create, void, update | 供应商应付账单与预付抵扣见[财务应付](finance-payables.md) |
| supplier-payments | list, summary, open-bills, get <id>, create, apply, revoke-application, void, update | 供应商付款与账单核销见[财务应付](finance-payables.md) |
| after-sales-orders | list, tab-counts, by-sales-order <id>, draft, get <id>, timeline <id>, create, update, submit, withdraw, approve, reject, cancel, regenerate-return-inbound, reassign-return-inbound | 已发货仅退款、未发货仅退款、退货退款与仅退货全流程见[售后单](after-sales-orders.md) |
| retailers | list, get, builtin, sku-mappings, warehouse-mappings, owner-rules 等 | 商户零售商 ID、贸易设置、映射和货主规则见[零售商](party-retailers.md) |
| carriers | list, get, accounts, services 等 | 承运商、发货账户和服务设置见[承运商](party-carriers.md) |
| locations | list, get <id>, fulfillment-eligible, create, update, routing-set, refresh, delete | 仓库/地点档案与分仓路由属性见[仓库与地点管理](locations.md) |
| product-suppliers | list, get, create, update | [供货关系和阶梯报价](product-suppliers.md) |
| purchase-orders | list, get, candidates, lookup, quotes, resolve-price, create, edit, order, approve, receipts, settings 等 | [采购单](purchasing.md) |
| purchase-arrivals | list, get, timeline, create, edit, confirm, cancel, reassign | [到货批次与验收](purchasing.md) |
| transfer-orders | list, get, legs, item-candidates, create, update, submit, approve, confirm, cancel, close-short, reassign-inbound 等 | [调拨单](transfers.md) |
| channels | list, get <id> | 销售渠道 |
| envelopes | list, get <id>, issues, revision, raw-payload | 渠道订单信封与原始报文 |
| dashboard | overview, top-products, top-customers, inventory-*, inbound-overview, outbound-overview, shipping-overview | 销售、库存、入库、出库、物流五大经营看板（见下） |
| merchants | list, get, by-slug, tenant-counts | 当前租户的全部商户，不看授权 |
| my-merchants | list | 本人在当前租户能看的商户：管理员为全部，其他人为分配给他的 |
| plugins | installations, installation <code>, marketplace, install, setup-url, rename, uninstall, skills, error-catalog | 插件市场全生命周期与错误码字典见[运维排障](ops-diagnostics.md) |
| notifications | list, unread-count, read, read-all, event-types, subscriptions*, email-recipient* | 站内通知、用户订阅与告警收件人见[运维排障](ops-diagnostics.md) |
| notification-events | since --since-id <id> --limit <n> | 按事件 ID 升序增量，排除已作废 |
| webhook-deliveries | list, get, exchange, summary, event-types, installation-*, replay | Webhook 投递日志与死信重放见[运维排障](ops-diagnostics.md) |
| mcp-logs | list, get, summary, installation-list, installation-get | Agent 与插件 MCP 调用日志见[运维排障](ops-diagnostics.md) |
| tasks | list, get, items, cancel, retry | 异步任务中心见[运维排障](ops-diagnostics.md) |
| inbound-receipt-envelopes | list, summary, by-external-code, get, reprocess, resolve-location | 入库仓库回传信封全局排查见[运维排障](ops-diagnostics.md) |
| outbound-writeback-envelopes | list, summary, by-dn, get, correction-context, reprocess, reprocess-batch, resolve-location, correct-and-reprocess, force-close-short | 出库仓库回传信封全局排查与批量处置见[运维排障](ops-diagnostics.md) |
| geo | tree, countries, provinces, cities | 行政区划 |
| search | <关键词> | 全局搜索 |
| whoami | 无 | 当前身份 |

商品主数据、渠道 listing 和配对命令见商品分册。常见查询：

```bash
oms sales-orders list --status PENDING_REVIEW --size 10
oms sales-orders get 2070000000000000001
oms sales-orders payments 2070000000000000001
oms inventory list --keyword SKU-XXX --size 10
oms inventory by-location 2070000000000000002 --size 10
oms plugins installations

# 五大经营看板（销售 / 入库 / 出库 / 物流支持 --range-type TODAY|LAST_7_DAYS|LAST_30_DAYS|THIS_MONTH|LAST_90_DAYS|CUSTOM、--from、--to、--tz）
oms dashboard overview --range-type LAST_30_DAYS --tz America/Los_Angeles
oms dashboard top-products --range-type CUSTOM --from 2026-11-01 --to 2026-11-30 --tz UTC
oms dashboard top-customers --range-type LAST_7_DAYS
oms dashboard inventory-overview
oms dashboard inventory-cover --window-days 30
oms dashboard inventory-health
oms dashboard inventory-trend --range-type LAST_30_DAYS
oms dashboard inventory-transfer-suggestions
oms dashboard inbound-overview --range-type LAST_30_DAYS
oms dashboard outbound-overview --range-type LAST_7_DAYS
oms dashboard shipping-overview --range-type LAST_30_DAYS
```

- `dashboard inventory-cover` 的 `--window-days` 仅接受 `7`、`30`（默认）或 `90`；`dashboard inventory-trend` 仅支持预设周期（不支持 `CUSTOM`），按 `America/Los_Angeles` 统计。
- `CUSTOM` 周期必须同时传 `--from yyyy-MM-dd` 与 `--to yyyy-MM-dd`。

已知 ID 优先详情，模糊线索才 list/search。每页建议 10–20，最大 100；只翻所需页面。金额、数量与状态依据真实返回，不补造。大 JSON 可在宿主允许的工作区保存后处理，但不能将业务数据发到未授权外部服务。

## 第 2 节 销售订单写操作

完整输入与状态条件见[销售订单](sales-orders.md)和[建单与生命周期](sales-lifecycle.md)。

以下 JSON 省略号是形状示意，不可直接发送；先补齐真实订单字段与 items，再 preview。

```bash
oms sales-orders preview --data @order.json
oms sales-orders create --data @order.json
oms sales-orders create --data @order.json --submit
oms sales-orders cancel 2070000000000000001 --reason 'buyer asked' --yes
```

内置对应调用（参数示意）：

```text
oms_cli({"args":["sales-orders","preview","--data","{\"shipToName\":\"...\",\"items\":[...]}"]})
oms_cli({"args":["sales-orders","create","--data","{\"shipToName\":\"...\",\"items\":[...]}" ]})
oms_cli({"args":["sales-orders","create","--data","{\"shipToName\":\"...\",\"items\":[...]}","--submit"]})
oms_cli({"args":["sales-orders","cancel","2070000000000000001","--reason","buyer asked","--yes"]})
```

- **先预检再建单**：preview 不落库，收集字段/业务校验，返回 `READY|WARNING|BLOCKED` 及 `issues[{severity,code,field,message,fixHint}]`。问题如实告知，BLOCKED 不建单；预检不是审批。
- create 默认落 DRAFT；`--submit` 同时确认，DRAFT → CONFIRMED 并触发履约，需向用户说明差异。
- 销售订单创建、确认、取消生成并回显 `meta.idempotency_key`。这些销售写接口的服务端重放在 24 小时内用同键返回首次成功结果。同一逻辑操作重试须传 `--idempotency-key <原键>`；新操作不用旧键。业务失败不缓存，同键重试仍会真执行。在途请求 HTTP 409 不缓存，可稍后用同键获取首次结果。
- 任意写命令加 `--dry-run` 只打印 `data.steps[]` 的 method/path/body，不发送请求；它不是 preview。
- cancel 在非交互环境缺 `--yes` 时 exit 2、`confirmation_required`；先获取用户确认再发送。内置定时上下文只允许查询、preview、dry-run；`read_only_context` 不得重试绕过，工具可见不等于有写权限。
- `create --submit` 部分失败保留错误种类/退出码与恢复键，`error.data={id,status:"UNKNOWN"}`。UNKNOWN 是 CLI 未确认结果，不是订单状态；服务端可能已确认，先 get 或同键恢复，不能再建一单或断言仍为草稿。
- 成功 `meta={operation,idempotency_key,dry_run}`；create 的 `data={id,status}`，默认 DRAFT、提交成功 CONFIRMED。复合操作只返回一个信封。

## 第 3 节 待办：「今天有什么要处理的」

待办是卡住、等人处理的单据，不包括未写完的草稿或正常在途单据。销售单支持以下五种待办。

| pending-action-type | 含义 |
|---|---|
| PENDING_REVIEW | 等人工审批 |
| ORDER_CHANGE_PENDING | 客户申请改单，未接受/拒绝 |
| ORDER_CHANGE_DIFFERENCE | 改单结果与预期不同或执行失败 |
| FULFILLMENT_EXCEPTION | 履约或出库异常，包括待补单位换算、信用搁置 |
| AWAITING_WAREHOUSE | 关联出库单已挂起，等待仓库处理 |

```bash
oms sales-orders pending-count
oms sales-orders list --pending-action-type PENDING_REVIEW --size 1
oms sales-orders list --pending-action-type PENDING_REVIEW --pending-action-type ORDER_CHANGE_PENDING --pending-action-type ORDER_CHANGE_DIFFERENCE --pending-action-type FULFILLMENT_EXCEPTION --pending-action-type AWAITING_WAREHOUSE --size 20
oms outbound-orders list --counts --size 1
oms inbound-orders list --counts --size 1
```

销售单五类待办可重叠，销售待办总数用 `sales-orders pending-count`。每类计数读对应查询 `page.total`，专用筛选参数会校验待办类型。出库待办读 `counts.exceptionCount`，入库待办读 `inbound-orders list --counts` 的 `counts.exceptionCount`，两者各自按模块的异常口径统计。

先展示总数和五类（零也列），再按用户选择展示单类清单。使用宿主已有展示能力；若支持指标卡与下钻可提供完整追问，否则用文本表格，不依赖白板或 artifact 工具。`pendingActionTypes` 为数组：只支持标量的表格不要直接放它，可用文字解释原因。

只查够回答的范围：总数一次、五类各一次、其他模块各一次；不顺便拉状态分布或日报。不把在途、已下发、今日新增并列为待办。

## 第 4 节 只读 SQL

聚合/关联查询可优先 `sql` 直查白名单业务表，商户隔离由服务端强制注入：

```bash
oms sql 'SELECT status, COUNT(*) AS cnt FROM sales_order WHERE deleted = 0 GROUP BY status'
```

默认只查当前商户。要看用户名下所有商户时加 `--all-merchants`，同一条 SQL 在 `my-merchants list` 列出的每个商户下各执行一次，结果合并返回：

```bash
oms sql 'SELECT status, COUNT(*) AS cnt FROM sales_order WHERE deleted = 0 GROUP BY status' --all-merchants
```

- 每行多出 `merchant`（商户名）和 `merchantId`；聚合和 `LIMIT` 按每家算，合计最多 500 行。
- `emptyMerchants` 是查了但没有数据的商户。`failed` 是没查到的商户，`truncatedMerchants` 是没显示全的商户，回答时要点名说明，不能当成没有数据。
- 只能查询。单号在不同商户之间会重复，要处理其他商户的单据，先请用户切换到那个商户。

若宿主提供 `oms-sql` Skill，可先读取其表结构与约定；外部未安装它且没有可信表结构时不要猜表/列，改用 list/detail。SQL 不是绕过业务写接口或权限的入口。
