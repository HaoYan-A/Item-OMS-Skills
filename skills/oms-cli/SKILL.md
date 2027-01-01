---
name: oms-cli
description: 通过 OMS CLI 查询和操作 Item OMS 业务数据，适用于内置及外部 Agent，覆盖连接中心（销售渠道、外部仓储与承运商账号接入、同步、库存策略、履约规则、发货回写与启停）、仓库与地点管理、多域经营看板、销售订单、履约、采购单与供货报价、到货验收、仓间调拨、入库与出库单（含换仓单与仓库回传信封）、独立运单与物流追踪、装运与收货通知单（856 ASN/945/944）、财务应收应付（销售发票、收款单、应付账单、付款单、红冲单、开票设置与单据模板）、售后单（已发货仅退款、未发货仅退款、退货退款与仅退货）、库存、商品主数据、映射中心配对和建档、图片与渠道发布、规则中心配置、缺货替代与履约承诺、规则执行记录，以及运维排障（Webhook 投递、MCP 日志、异步任务、插件市场与通知订阅）。
---

# OMS CLI 使用指南

## 第 1 节 先确认执行环境

这是同一个 Skill，不是工具或权限本身。外部 Agent 需要已安装的 `oms` 及宿主允许的 shell/命令执行能力；内置宿主若提供 `oms_cli`，传不含 `oms` 的参数数组。没有任一执行能力时，只能解释步骤，不能声称已查询或执行。

```bash
oms --output json sales-orders list --status DRAFT --size 10
```

```text
oms_cli({"args":["sales-orders","list","--status","DRAFT","--size","10"]})
```

外部先沿用 CLI 登录与上下文选择流程；以下占位符须替换为用户选择的值，各命令使用同一 profile：

```bash
oms --profile <profile> auth login
oms --profile <profile> context set-tenant <tenant-code>
oms --profile <profile> context set-merchant <merchant-slug-or-id>
oms --profile <profile> context show
oms --profile <profile> whoami
```

当前内置登录 profile 仅 staging/dev；既有登录仍有本地 clientSecret 配置前提，零配置登录需 IAM public client 支持，不能承诺已实现。失败时如实报告错误，让用户在本地完成登录或由管理员修复配置；**不要求用户向对话粘贴 token、API key 或 client secret**。内置上下文由宿主注入，不传 token、`--tenant`、`--merchant`，也不调用已禁用的 `auth/config/context`。不得通过改环境变量绕开宿主限制。要查用户名下所有商户时，给 `sql` 加 `--all-merchants`，见[业务查询](references/business.md)第 4 节。

## 第 2 节 按任务读取分册

| 任务 | 同 Skill 分册 |
|---|---|
| 外部宿主安装、用户登录、配置目录持久会话与只读连通核验 | [外部运行接入](references/external-runtime.md) |
| GTM 市场增长中心、自有产品、竞品调研与参考改稿、候选链接、Instagram 活动图文、评论自动私信、落地页、线索和归因 | [GTM 命令](references/gtm.md) |
| CMS 图文、视频草稿、渲染进度、社交账号和逐账号发布结果 | [CMS 内容与视频](references/cms.md) |
| CMS 社交媒体账号日报总览、趋势与账号排名只读查询 | [CMS 社交媒体分析命令](references/cms-analytics.md) |
| 传图片、PDF、Excel：本机路径、网址、base64 或管道，含账单和收付款单附件 | [传文件](references/file-sources.md) |
| CMS 图片选择、上传与写操作异常恢复 | [CMS 会话图片与异常恢复](references/cms-attachments-recovery.md) |
| 找销售订单、查金额和 SKU 实发量、待办、审核与资金流水 | [销售订单](references/sales-orders.md) |
| 销售订单建单、快建 SKU、改单、取消与恢复 | [销售订单建单与生命周期](references/sales-lifecycle.md) |
| 销售订单渠道改单、履约承诺、异常处置和发货台账 | [销售订单履约与变更](references/sales-fulfillment.md) |
| 销售订单附件、面单、渠道导入、报文修订与 Excel 导出 | [销售订单文件与渠道同步](references/sales-files.md) |
| 销售/库存/入库/出库/物流五大经营看板、跨模块查询与待办汇总 | [业务查询](references/business.md) |
| 自营仓与插件仓的新建、编辑、分仓路由属性（优先级/区域/截单/危品）、单仓刷新与删除 | [仓库与地点管理](references/locations.md) |
| Webhook 投递日志与死信重放、MCP 日志、异步任务中心、出入库回传信封全局处置、全市场插件及通知订阅 | [运维排障、任务中心与通知插件](references/ops-diagnostics.md) |
| 查入库单、收货仓、各 SKU 应收实收、收货流水、仓库同步记录或跨单统计 | [入库单查询](references/inbound-orders.md) |
| 手工建入库单、修改、撤单、重试下发、补写 RN、主动同步仓库，以及入库单换仓和换仓单的重试/改派/作废 | [入库执行](references/inbound-lifecycle.md) |
| 入库 Excel 导入导出、商户收货确认设置或按单补出收货确认 | [入库文件任务与收货确认](references/inbound-operations.md) |
| 找出库单，看从哪发到哪、各 SKU 应发/实发量、发运、面单和附件，核实仓库同步记录或按 SKU 跨单分析 | [出库单](references/outbound-orders.md) |
| 建出库单、改行、撤单、挂起、换仓、合并、补录发货或托盘 | [出库执行](references/outbound-lifecycle.md) |
| 对出库单关联运单询价、购买或上传面单，以及增删和下载单据附件 | [运单、面单和附件](references/outbound-shipping.md) |
| 独立运单建单、编辑、状态推进、物流轨迹刷新/恢复、直连面单操作与出库换仓单追踪/重试/改派/作废 | [独立运单、物流追踪与换仓单](references/shipping-orders.md) |
| 装运通知单（856 ASN）、发货确认（945）与收货确认（944）查询、下游送达证据、重发、忽略待处理与放行/取消/重判 | [装运与收货通知单](references/notices.md) |
| 出库单 Excel 导入导出、商户发货确认设置、仓库回传人工处置 | [文件任务、设置与回传](references/outbound-operations.md) |
| 库存列表、各仓可用量、占用与在途来源、库存流水、商品低库存阈值 | [库存页面操作](references/inventory.md) |
| 缺货替代配置、选品试算、待派替代品、整单只用原商品和重新承诺 | [缺货替代与履约承诺](references/rules-substitution.md) |
| 查看规则中心或解释、调整自动分仓、订单审核、出库合并、面单和库存规则 | [规则中心](references/rules.md) |
| 客户档案、地址和联系人、Excel 或渠道客户导入 | [客户](references/party-customers.md) |
| 采购选品与取价、下单、审批、改单、分批到货、到货批次换仓、验收和计价 | [采购管理](references/purchasing.md) |
| 建立商品供货关系、维护供应商阶梯报价 | [商品供货关系](references/product-suppliers.md) |
| 仓间调拨、审批、出入库执行、重试、入库单换仓和短收关闭 | [调拨管理](references/transfers.md) |
| 选供应商、维护采购默认值、联系人和地址 | [供应商](references/party-suppliers.md) |
| 账期字典（客户与供应商共用的默认账期）增删改 | [账期](references/payment-terms.md) |
| 销售发票、批量开票、PDF 下载与邮件发送、客户收款与核销、红冲单与退款、开票设置及单据模板（INVOICE/BILL/CREDIT_NOTE） | [财务应收与单据模板](references/finance-receivables.md) |
| 采购应付账单（草稿、预付抵扣、PDF 与作废）与供应商付款单（登记、核销、撤销与作废） | [财务应付](references/finance-payables.md) |
| 售后单（已发货仅退款、未发货仅退款、退货退款、仅退货）草稿预检、建单、审批、取消、重生成退货入库单、退货入库单换仓与红冲衔接 | [售后单](references/after-sales-orders.md) |
| 选零售商、启用内置零售商、设置贸易约定、对照仓库和 SKU、指定零售商的出货货主 | [零售商](references/party-retailers.md) |
| 选承运商、合并自动建档、查发货账户、设置运输服务 | [承运商](references/party-carriers.md) |
| 查货主和自动创建的货主、增改删，或手工指定某仓对应的 title | [货主](references/party-owners.md) |
| 主商品、SKU、品牌、类目、属性、产品族、版本和锁定字段 | [商品主数据](references/catalog-masterdata.md) |
| 连接中心总览、应用安装/验真/卸载、授权链接与各插件专题导航 | [连接中心](references/connections.md) |
| 销售渠道连接 10 项清单、自定义渠道、订单/商品/库存同步、推送策略、履约规则、发货回写与启用 | [销售渠道连接](references/connections-channel.md) |
| 外部仓储连接 12 项清单、仓库/商品/库存/出入库同步、商品推送、仓库开关与启用 | [仓库连接](references/connections-warehouse.md) |
| 承运商账号连接 4 项清单、目录同步与启用 | [承运商账号连接](references/connections-carrier.md) |
| 映射中心、连接中心待认领项、渠道和仓库建档绑定、配送方式、供应商、零售商或承运服务归档 | [映射中心与连接中心](references/mappings.md) |
| 平台字段字典、候选、映射确认、单条商品配对与单位换算 | [商品映射与配对](references/catalog-mappings-pairings.md) |
| 图片上传、关联、发布草稿、价格、渠道结果 | [图片与渠道发布](references/catalog-publish-media.md) |
| **Amazon FBA 商品发布：productType、变体主题、规格映射、AI 建议生成** | [Amazon FBA 发布](references/catalog-publish-amazon-fba.md) |

商品首次写入前必须实际读取对应分册，不能只加载本索引：建品读商品主数据及逐 SKU 缺项清单；发布读图片与渠道发布、[发布输入契约](references/catalog-publish-input.md)，并查询 `catalog-publish input-schema <action>`。不能从历史响应或命令帮助猜输入。只读当前任务需要的分册。商品 CLI 逐条封装已有接口；语义理解、缺项诊断、候选解释及操作顺序由 Agent 负责，不需要专用商品执行工具。需要商品分析、资料完善、价格或文案建议时，可搭配 [oms-product](../oms-product/SKILL.md)；普通查询与明确字段的修改不强制加载它。只安装 `oms-cli` 也能使用本技能命令，`oms-product` 是可选业务指导。

## 第 3 节 输出与查询

外部加 `--output json` 获取机器信封；内置工具输出 JSON。成功为 `{ok:true,data,page?}`，错误为 `{ok:false,error:{kind,code?,message,hint?}}`（CLI 错误在 stderr）。ID 一律保留字符串，不能转浮点数。列表先 `--size 10`，按需 `--page`；支持的筛选看 `<资源> <命令> --help`，`-q key=value` 可重复透传，不假设所有资源都有 keyword/sort。

鉴权失败 exit 3：外部重新登录，内置刷新登录；缺上下文 exit 4：按宿主方式选择租户/商户。业务/HTTP 错误 exit 5/6 原样解释；只读网络失败 exit 7 可缩小范围重试一次。写结果未知须先查询核实，不能盲重试。

## 第 4 节 写操作共同规则

- 先展示目标商户、对象、变更前后与影响，使用宿主实际提供的交互/审批；宿主没有相应能力时才用文本确认，不假设存在特定工具。缺参数先问，不猜商品、映射或价格。
- `--data` 接受 JSON 字符串，或 `@工作区文件`（如 `@order.json`，先用文件工具写好；路径相对用户文件夹的根目录），内置工具使用内联 JSON 或工作区文件，外部终端还支持 `--data -` 从标准输入读取；`version`、数组、null 原样透传，字段语义以端点为准。`--dry-run` 不发请求；发布草稿命令先校验固定输入结构再输出请求计划，但仍不等于服务端业务预检。其他未声明 schema 的命令不能据 dry-run 推断结构正确。
- 危险操作在非交互环境须 `--yes`，但它不是用户授权。确认失效或内容变化后重新确认。`OMS_READ_ONLY=1` / `read_only_context` 不可绕过；内置定时上下文只读。
- **高危操作二次确认红线**：凡 `--preview` 返回 `risk: "high"` 或分册标明高危的写操作（如卸载、停用连接、删除地点、重置全量同步、关闭 `REQUIRES_SHIPPING`/`SOURCE_FULFILLED`、关闭发货回写、开启买家通知、批量重算搁置单、开启或全量推送仓库商品、批量重放或强制短装出库回传信封、批量重发/批量忽略通知单或放行/取消挂起 ASN、独立运单签收/取消及直连买单/作废面单、换仓单改派/作废、作废销售发票/应付账单/收付款单/红冲单/红冲退款、发送发票邮件、批量开票、撤销收付款或红冲核销、登记红冲退款、删除单据模板、售后单审批/驳回/取消/重生成退货入库单/退货入库单换仓、重置通知订阅、删除告警邮件收件人等），**即使首轮提问带有「直接执行 / 直接改 / 不用问」等措辞，也绝不能当作已确认**；外部 CLI 须先执行 `--preview` 并停下来展示目标、变更前后与风险，等用户在新一轮明确答复后再带 `--yes` 提交；内置 OMS AI 宿主中由前台先运行只读 `--preview` 将差异与风险写入确认卡（`job_create(canWrite=true, confirm=true)`），用户点击卡片「允许」按钮即完成授权。
- 保存实体 ID 和任务 ID；仅销售订单创建、确认、取消以及财务与售后 JSON 写操作（不含 `invoices batch-create` 与只读 `--preview`）可按服务端重放契约保存和复用 `X-OMS-Idempotency-Key`（`--idempotency-key`）。`invoices batch-create`、入库、出库及其文件、关联运单操作不发送重放键，也不接受 `--idempotency-key`；结果未知时按业务号、资源 ID、任务和状态核实后再决定恢复。商品写入不能套用销售订单的重放保证。上传、关联图片、渠道发布分别确认。
- 结果只依据返回事实：草稿保存不等于发布，HTTP 成功不等于渠道成功。报告已完成、失败、未知及下一步，不掩盖验证缺口。
