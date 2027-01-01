---
name: oms-app-api
description: Item OMS 全量用户端 HTTP API（/app-api/** 及 /gtm-api/v1/cms/**，共 1082 个端点）静态接口参考手册，涵盖请求基址、IAM Bearer 认证与租户/商户上下文头、幂等键、统一响应信封与数据类型约定，以及按 29 个业务域拆分的完整接口与数据模型分册。用于帮助外部 AI Agent 与开发者准确了解如何构造 Item OMS 用户端 HTTP 请求与解析响应。
---

# Item OMS 用户端 API（`/app-api` 与 `/gtm-api`）参考指南

本 Skill 提供 Item OMS **全量用户端 HTTP 接口（`/app-api/**` 和 `/gtm-api/v1/cms/**`，共 1082 个端点）** 的静态参考文档，聚焦于「如何正确构造 HTTP 请求与解析响应数据」，不包含具体调用工具或鉴权凭证。

> 如果宿主已安装 `oms-cli` 且任务仅需完成常规业务查询或操作，可优先使用 `oms-cli`；当你需要编写 HTTP 客户端、集成脚本、自动化测试、查询完整入参/出参字段契约或了解 CLI 未封装的端点时，查阅本 Skill。

## 第 1 节 全局请求规范

### 1.1 请求地址

```text
{BASE_URL}{path}
```

例如：`GET https://<your-oms-host>/app-api/v1/sales-orders?pageNo=1&pageSize=20`

### 1.2 认证与请求头

| Header | 是否必填 | 说明 |
|---|---|---|
| `Authorization` | 必填（公开媒体端点除外） | `Bearer <iam_access_token>`，使用 IAM OAuth2 签发的用户访问令牌 |
| `x-tenant-id` | 必填（免租户头端点除外） | 当前租户编码（Tenant Code），例如 `LT` |
| `x-merchant-id` | 商户级接口必填 | 当前商户的数字 ID（雪花 ID 字符串，**不是** slug；可先通过 `GET /app-api/my/merchants/accessible` 或 `GET /app-api/merchants/by-slug/{slug}` 获取） |
| `Content-Type` | 有请求体时必填 | JSON 请求为 `application/json`；文件上传为 `multipart/form-data`（由 HTTP 客户端自动生成带 `boundary` 的头；若同请求混含 JSON DTO part，该 part 必须单独设置 `Content-Type: application/json`，如 `curl -F 'request={...};type=application/json'`，否则返回 `415`）。上传上限：单文件 `110 MB`、单请求 `170 MB` |
| `Accept-Language` | 可选 | 返回文案与错误信息的语言偏好，例如 `en`、`zh-CN`（默认 `en`） |
| `X-OMS-Idempotency-Key` | 可选（白名单写端点生效） | 写操作幂等重放键（建议使用 UUID），详见第 1.4 节 |

**特殊上下文头规则**（对应端点在分册中也已单独标出）：

- **完全公开（免 `Authorization` / `x-tenant-id` / `x-merchant-id`）**：
  - `GET /app-api/plugins/{pluginCode}/icon`
  - `GET /app-api/v1/catalog/agent/images/proxy`
- **不要传 `x-tenant-id` 与 `x-merchant-id`**：
  - `/app-api/iam/invitation-acceptance/**`（受邀人查看/接受邀请，租户由邀请记录决定；**切勿**携带受邀人尚未归属的 `x-tenant-id`，否则租户过滤器会直接返回 `403`）
  - `GET /app-api/v1/files/stream`（需 `Authorization: Bearer`，直出对象存储流，免 `x-tenant-id` 与 `x-merchant-id`）
- **可选 `x-merchant-id`（行为随是否传入变化）**：
  - `GET /app-api/v1/search`：传入 `x-merchant-id` 时仅搜索该商户；省略时自动跨当前登录用户在当前租户下获授权的全部商户搜索
- **免 `x-merchant-id`（仅需 `Authorization` + `x-tenant-id`；调用时建议不传，避免带入跨租户残留商户头触发 `403`）**：
  - 商户解析、当前用户与个人偏好：`/app-api/my/merchants/**`、`/app-api/merchants/by-slug/**`、`/app-api/iam/me/**`、`/app-api/v1/account/**`
  - 个人通知开关、推送设备与事件类型：`/app-api/notification-subscriptions/**`、`/app-api/notification-push-devices/**`、`/app-api/notification-event-types`
  - 租户级管理接口：`/app-api/iam/users/**`、`/app-api/iam/roles/**`、`/app-api/iam/permissions/**`、`/app-api/iam/invitations/**`、`/app-api/tenant-custom-apps/**`、`/app-api/merchants/**`、`/app-api/merchant-stats`
  - 平台只读目录与字典：`/app-api/plugins/marketplace`、`/app-api/plugin-error-catalog`、`/app-api/custom-apps/catalog`、`/app-api/v1/geo/regions/**`、`/app-api/v1/customers/regions/**`、`/app-api/v1/catalog/categories`（含 `/active`、`/tree`、`/{id}`，不含商户级 `/seasonality`）、`/app-api/v1/builtin-retailers`、`/app-api/v1/cms/video-render-jobs/capabilities`

### 1.3 Query 参数编码规则

- **数组参数必须使用重复键（repeat-key）**：`?statusList=DRAFT&statusList=CONFIRMED`。**不要**序列化为 `statusList[]=DRAFT`（Spring `@RequestParam List<...>` 不识别 `[]` 后缀，会导致筛选条件静默失效）。
- 分册中的 Query 参数已全部平铺展开为实际 URL 参数名（直接拼接到 `?...` 中），路径参数与 Query 参数值需正常做 URL 编码。

### 1.4 幂等重放（`X-OMS-Idempotency-Key`）

- 仅对明确接入白名单的 JSON 写端点生效（分册中标有「支持 `X-OMS-Idempotency-Key` 幂等」，共 80 个端点，涵盖销售订单、采购单/到货批次/供货关系/采购费用类型、调拨单、销售发票/应付账单/收付款/红冲单/开票设置/单据模板、售后单等核心写接口）；未带该头时按普通请求执行。
- 幂等作用域为 `(tenantId, merchantId, method, uri, key)`，对**原始 queryString + 原始请求体字节**计算 SHA-256 摘要，因此重试时必须保持字节完全一致（不要改动 JSON 键序或查询串顺序）。
- 首次请求在途占位租约 **60 秒**；仅在成功（HTTP 2xx 且业务信封 `success: true`）后缓存响应快照 **24 小时**；业务失败（HTTP 200 + `success: false`）或异常不落缓存、占位立即释放，原键重试可重新执行：
  - 同键首个请求仍在执行中 → 返回 **HTTP 409**（业务码 `409900001`），稍后使用原键重试；
  - 同键用于内容不同的请求 → 返回 **HTTP 409**（业务码 `409900003`），拒绝执行。

### 1.5 CMS 接口说明

CMS 的内容、视频和社媒接口以及 GTM 的自有产品、竞品调研、参考改稿、推广活动、评论私信、落地页、线索和归因接口统一使用原站 `/gtm-api/v1/cms/**`。CMS 附件通过 `/gtm-api/v1/files/upload` 和 `/gtm-api/v1/files/{id}/download` 上传、下载。继续使用现有 IAM 登录态、租户和商户上下文。普通订单文件仍走 OMS。原 CMS 接口已退役，失败时禁止向旧地址重试。

## 第 2 节 响应信封、错误码与数据类型

### 2.1 统一响应信封 `RespData<T>`

除明确标注为「二进制流 / 文件下载」或「SSE 事件流」的端点外，全部 JSON 端点均返回以下统一信封：

```json
{
  "code": 200,
  "msg": "",
  "success": true,
  "data": {}
}
```

- **关键约定：OMS 后端的认证、权限与业务校验错误默认返回 HTTP 200 + `"success": false`**（例如未登录 `code: 401`、无权访问租户/商户 `code: 403`、缺租户头 `code: 400`、业务校验失败 `code: 400xxxxxx`）；网关层也可能直接返回非 200 的 HTTP 401/403。因此客户端必须**同时检查 HTTP 2xx 与信封 `success === true`（`code === 200`）**。
- **真正返回非 200 HTTP 状态码的 JSON 例外**：
  - **HTTP 400**：请求体 JSON 语法不可解析；
  - **HTTP 409**：幂等冲突（`409900001` 在途并发 / `409900003` 同键不同内容）；
  - **HTTP 400 / 403 / 429（带 `Retry-After`）/ 502 / 504**：自建应用插件代理端点（`POST /app-api/custom-apps/{appCode}/plugin-connections/{connectionCode}/request`）自身拒绝、限流或超时。
- 常见业务错误码速查：
  - **`401`**（HTTP 200 信封或网关 HTTP 401）：未认证或 access token 已过期，需刷新令牌后重试；
  - **`403`**（HTTP 200 信封或网关 HTTP 403）：当前用户无权访问该 `x-tenant-id` 或 `x-merchant-id`；
  - **`400900003`**：缺少商户上下文（未传 `x-merchant-id`）；
  - **`400900009`**：同一资源并发处理中（分布式锁繁忙），可退避重试。

### 2.2 分页结构 `RespPage<T>`

分页接口的 `RespData.data` 统一为 `RespPage<T>`：

```json
{
  "list": [],
  "total": 120
}
```

- `total` 为总条数（正常为 JSON 整数，达到 JS 安全整数边界 `9007199254740991` 时序列化为十进制字符串）。
- 分页查询参数名称以各端点定义为准，共存在 4 种命名形态：`pageNo` / `pageSize`（`PageParam` 标准分页，服务端默认 `1` / `10`，虽因框架注解标为 `*` 但省略亦可绑定，建议显式传参）、`page` / `size`、`pageNum` / `pageSize`（视频渲染任务）、`currentPage` / `pageSize`（IAM 用户搜索）。

### 2.3 数据类型与分册记法约定

- **64 位整数（`string (int64)` 与 `int64 (number | string)`）**：
  - 后端 Jackson `NumberSerializer` 对所有 Java `Long` 按阈值 `9007199254740991`（$2^{53}-1$）动态序列化：绝对值严格小于阈值（如计数、字节数、毫秒时长、时间戳、版本号）响应为 **JSON 数字**；达到或超过阈值（如 18–19 位雪花 ID）响应为 **十进制字符串**。
  - 分册中雪花 ID 类字段标作 `string (int64)`，统计/计数/时间戳类 `Long` 标作 `int64 (number | string)`。**强类型客户端反序列化 `int64` / `string (int64)` 响应字段时应兼容 `number | string`；请求传参时雪花 ID 一律按字符串传递，避免 JS `Number` 精度丢失。**
- **时间与日期**：
  - JSON 响应中的 `date-time` 统一为固定 3 位毫秒的 UTC ISO-8601 字符串（如 `2026-10-01T08:00:00.000Z`），`date` 为 `YYYY-MM-DD`。
  - JSON 请求体支持 ISO-8601 或 epoch 毫秒；但 **Query 参数**中的 `date-time` 部分绑定为 `LocalDateTime`（会忽略非 UTC 时区偏移），**务必统一传 UTC `Z` 结尾格式**（不要传 `+08:00`）。
- **枚举**：状态、类型等枚举值多为 `SCREAMING_CASE`，合法取值见对应分册的参数或 DTO 说明。
- **分册记法**：
  - 为节省篇幅，各分册中 `Response (RespData.data)` 直接写出业务载荷类型 `T`（省略外层 `RespData` 壳）；无载荷写 `null`；非信封端点会显式标注（如 PDF/Excel/ZIP/图片二进制流或 `text/event-stream`）。
  - 参数与 DTO 字段名后带 `*` 表示必填（required）。

## 第 3 节 按业务域查找接口

推荐采用**两步定位，按需读取**，避免一次读入多个无关分册：

1. **已知所属业务模块**：直接读取下表对应的分册文件 `references/<domain>.md`（每个分册自包含该域全部接口详情与本域 DTO 定义）。
2. **仅知关键词、路径片段或不确定分册**：先检索全量单行索引 [references/index.md](references/index.md) 定位所属分册，再打开对应分册查阅详细字段。
3. **跨模块共用 DTO**：若分册中标注 `见 common-schemas.md`，按需查阅 [references/common-schemas.md](references/common-schemas.md)。

| 业务分册 | 涵盖内容 | 端点数 |
|---|---|---:|
| [账号、IAM 与商户管理](references/account-merchant.md) | 当前用户与偏好、商户切换与管理、IAM 用户/角色/权限/邀请与接受邀请 | 45 |
| [商品主数据、耗材、尺码表与缺货替代](references/catalog-products.md) | 主商品(SPU)、主 SKU(Variant)、商品/仓库商品导入、商品视角库存、耗材、尺码表、图片代理、缺货替代规则 | 64 |
| [商品字典（类目、品牌、属性与产品族）](references/catalog-dictionary.md) | 类目、类目属性模板、类目商品类型、品牌、属性、商品类型(产品族)、商户类目季节配置 | 40 |
| [商品配对、渠道挂载与字典映射](references/catalog-mappings.md) | 渠道商品挂载、SKU-渠道/仓库映射、商品配对与 UOM 单位映射、渠道商品配对、平台字典映射 | 41 |
| [商品渠道发布与仓库推送](references/catalog-publish.md) | 多渠道商品发布草稿/预览/提交/任务监控、仓库商品推送设置与执行 | 28 |
| [销售订单（核心单据、选品、附件与看板）](references/sales-orders.md) | 销售订单 CRUD、预检/确认/取消/恢复、支付与退款台账、选品、附件与面单、销售仪表盘 | 37 |
| [销售订单变更与订单审核](references/sales-order-changes-review.md) | 销售订单变更工作台（评估/接受/拒绝/重试/发货后处理）、审单规则配置与人工审核流水 | 17 |
| [销售渠道、渠道同步与订单导入信封](references/sales-channels.md) | 销售渠道管理、渠道订单/商品/库存同步控制、销售订单导入信封记录与重试 | 37 |
| [售后单（已发货仅退款、未发货仅退款、退货退款与仅退货）](references/after-sales-orders.md) | 售后单草稿预检、建单、审批、取消、重生成退货入库单、改退货仓与红冲衔接 | 15 |
| [履约单、承诺、变更请求与换仓](references/fulfillment-orders.md) | 履约单、履约承诺与明细、履约变更请求、发货台账、线下发货核实、换仓单（出入库合并列表与出库换仓）、履约诊断与订单问题 | 46 |
| [履约规则、自动分仓与面单规则](references/fulfillment-dispatch-rules.md) | 履约准入规则、自动分仓策略与决策记录、面单规则与面单日志 | 34 |
| [出库单核心执行、附件与导入](references/outbound-orders.md) | 出库单 CRUD/下发/撤单/挂起/发运/托盘、出库附件、Excel 导入与出库概览看板 | 33 |
| [出库合单规则与仓库回写信封](references/outbound-merge-writeback.md) | 出库单手动/自动合并、合单规则与尝试日志、仓库回写信封留痕与人工处置 | 24 |
| [入库单、换仓、同步信封与 Excel 导入](references/inbound-orders.md) | 入库单 CRUD/下发/撤单/收货、入库单换仓、入库回写信封、Excel 导入与入库概览 | 33 |
| [库存、口径规则、低库存阈值与库存成本](references/inventory.md) | 库存查询与选品、可用/可售口径规则、低库存阈值、库存成本启用/台账/调整、库存看板 | 41 |
| [采购订单、到货批次、验收与供货关系](references/purchase.md) | 采购单全生命周期、采购选品、到货批次及换收货仓、到货验收与对账、采购费用类型、商品供货关系 | 44 |
| [仓间调拨单](references/transfer.md) | 调拨单 CRUD/审批/出入库执行/入库单换收货仓/短收关闭、调拨选品 | 21 |
| [独立运单、面单、物流追踪与报关单](references/shipping-customs.md) | 独立运单、直连面单与渠道/OMS 面单、物流轨迹、进口运单、报关单、运输概览 | 37 |
| [承运商、发货账户与配送服务映射](references/carrier.md) | 承运商主数据、发货账户、运输服务目录、配送服务档位与映射矩阵、物流映射候选 | 30 |
| [装运与收货通知单（856 ASN / 945 / 944）](references/notice.md) | 通知单通用查询/重发/忽略/放行、出库装运通知与发货确认、入库收货确认 | 36 |
| [财务应收、单据模板与账期](references/finance-receivables.md) | 销售发票、客户收款与核销、红冲单与退款、开票设置、单据打印模板、账期字典 | 46 |
| [财务应付（应付账单与供应商付款）](references/finance-payables.md) | 采购应付账单（Bill）与供应商付款单（SupplierPayment）及核销 | 18 |
| [客户与供应商主数据](references/partner-customers-suppliers.md) | 客户档案/地址/联系人/Excel 导入/地区字典，供应商档案/采购资料/联系人/地址/映射 | 38 |
| [零售商、货主与仓库地点](references/partner-retailers-locations.md) | 零售商主数据/内置清单/映射/SKU 映射/货主规则、货主主数据与映射、仓库与地点管理 | 49 |
| [自建应用、Webhook 与 MCP 日志](references/plugin-custom-apps.md) | 商户级与租户级自建应用、静态 API Key、Webhook 目标管理与投递监控、MCP 调用日志 | 54 |
| [连接中心与插件安装](references/plugin-connections.md) | 渠道/仓储/承运商连接中心、插件安装实例、应用市场目录、插件 Skill、当前能力矩阵、插件错误码目录与图标 | 36 |
| [GTM 市场增长中心](references/gtm.md) | 自有产品、竞品调研与改稿、活动计划、图文审核与分发、自动获客、落地页、线索与归因 | 77 |
| [CMS 内容创作、视频渲染与社媒发布](references/cms.md) | CMS 图文/视频内容与修订、社媒发布/日历/重试/对账、社交账号与数据分析、视频渲染任务 | 26 |
| [通知、任务中心、文件、变更日志与平台工具](references/platform-ops.md) | 站内通知/SSE/订阅/邮件收件人/推送设备、异步任务中心、审计变更记录、文件上传与下载、地区字典、映射概览、全局搜索、AI 只读 SQL | 35 |
| [全量接口速查索引](references/index.md) | 全部 1082 个端点的单行速查表（按分册分组，便于关键词检索） | 1082 |
| [跨模块公共数据模型](references/common-schemas.md) | 被 3 个及以上分册复用的公共 DTO 定义 | — |
