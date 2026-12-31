# 出库单核心执行、附件与导入

> 涵盖：出库单 CRUD/下发/撤单/挂起/发运/托盘、出库附件、Excel 导入与出库概览看板。共 **33** 个端点、**62** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **OutboundDashboard 出库概览**（1）
  - `GET /app-api/v1/outbound-dashboard/overview` — 出库概览（未结单快照 + 流水线 + 期间发货 / 准时率 / 时长 + 每日量 + 仓库对比）
- **OutboundOrder 出库单**（26）
  - `GET /app-api/v1/outbound-orders` — 分页查询出库单
  - `POST /app-api/v1/outbound-orders` — 创建出库单（OTHER 手工出库）
  - `GET /app-api/v1/outbound-orders/{id}` — 获取出库单详情（含行项与动作可用性清单）
  - `DELETE /app-api/v1/outbound-orders/{id}` — 删除已停止作业的出库单
  - `POST /app-api/v1/outbound-orders/{id}/cancel` — 取消出库单
  - `POST /app-api/v1/outbound-orders/{id}/close-short` — 人工短装关闭出库单
  - `POST /app-api/v1/outbound-orders/{id}/confirm-external-code` — 补写仓库单号
  - `POST /app-api/v1/outbound-orders/{id}/confirm-resumed` — 人工核实仓库已解除当前暂停
  - `POST /app-api/v1/outbound-orders/{id}/confirm-warehouse-absent` — 人工核实仓库没有这张出库单
  - `PUT /app-api/v1/outbound-orders/{id}/dispatch-info` — 修改出库单下发信息
  - `POST /app-api/v1/outbound-orders/{id}/hold` — 挂起出库单
  - `POST /app-api/v1/outbound-orders/{id}/plugin-sync` — 手动同步仓库状态
  - `POST /app-api/v1/outbound-orders/{id}/resume` — 恢复挂起的出库单
  - `POST /app-api/v1/outbound-orders/{id}/revise-lines` — 编辑出库单行项（改量 / 删行 / 加行）
  - `GET /app-api/v1/outbound-orders/{id}/shipments` — 查询出库单下的发运信息（含明细行）
  - `POST /app-api/v1/outbound-orders/{id}/shipments` — 人工补录发货凭证
  - `PUT /app-api/v1/outbound-orders/{id}/shipments/{shipmentId}` — 人工修正发货批次
  - `GET /app-api/v1/outbound-orders/{id}/shipments/{shipmentId}/manual-draft` — 人工修正发货批次的表单默认值
  - `POST /app-api/v1/outbound-orders/{id}/shipments/{shipmentId}/pallets` — 人工补录托盘
  - `GET /app-api/v1/outbound-orders/{id}/shipments/manual-draft` — 人工补录发货的表单默认值
  - `GET /app-api/v1/outbound-orders/{id}/status-events` — 查询出库单状态事件流转记录
  - `GET /app-api/v1/outbound-orders/in-flight-counts` — 按仓库统计未完结的出库单数
  - `POST /app-api/v1/outbound-orders/lookup-by-external-codes` — 按外部单号批量反查出库单
  - `GET /app-api/v1/outbound-orders/pending-count` — 本商户待处理出库单数（菜单徽标）
  - `GET /app-api/v1/outbound-orders/tab-counts` — 列表页签计数（一次返回各状态分布）
  - `GET /app-api/v1/outbound-orders/types` — 本商户可选的出库类型
- **OutboundOrder 出库单附件**（4）
  - `GET /app-api/v1/outbound-orders/{id}/attachments` — 出库单附件列表
  - `POST /app-api/v1/outbound-orders/{id}/attachments` — 上传出库单附件
  - `DELETE /app-api/v1/outbound-orders/{id}/attachments/{attachmentId}` — 删除出库单附件
  - `POST /app-api/v1/outbound-orders/{id}/attachments/push` — 重新推送附件
- **OutboundOrder Excel Import 出库单 Excel 导入**（2）
  - `POST /app-api/v1/outbound-orders/excel-import/preview` — 试算
  - `GET /app-api/v1/outbound-orders/excel-import/template` — 下载导入模板

## 接口详情

### OutboundDashboard 出库概览

#### `GET /app-api/v1/outbound-dashboard/overview` — 出库概览（未结单快照 + 流水线 + 期间发货 / 准时率 / 时长 + 每日量 + 仓库对比）
- **Query 参数**:
  - `rangeType` (`string`)
  - `from` (`string`)
  - `to` (`string`)
  - `tz` (`string`)
- **Response** (`RespData.data`): `OutboundDashboardResult`

### OutboundOrder 出库单

#### `GET /app-api/v1/outbound-orders` — 分页查询出库单
> keyword 多个词可重复传或用逗号分隔，每个词模糊匹配，任一命中即返回，最多 200 个；statuses / workStatuses 为多值 in 筛选（逗号分隔），statuses 非空时优先于 status 单值匹配；workStatuses 支持合成值 SHIPPED（命中主状态发货族或已有实发时间的单，与列表作业进度列展示同口径）；ownerId 按货主筛选，货主挂在行上，单据命中任一行即命中；hasException=true 仅看有未清异常的单；complianceFlags 合规标记多选（BATTERY/HAZMAT/OVERSIZE，OR 语义命中任一）；fraudRecommendations 风控建议多选；createTimeFrom / createTimeTo 创建时间范围（UTC，含两端），列表页不用，供导出弹窗预估条数；archiveScope 归档范围 ACTIVE 未归档（默认）/ ARCHIVED 已归档 / ALL 全部
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string[]`): repeat-key
  - `status` (`string`)
  - `statuses` (`string[]`): repeat-key
  - `workStatuses` (`string[]`): repeat-key
  - `type` (`string`)
  - `locationId` (`string (int64)`)
  - `hasException` (`boolean`)
  - `complianceFlags` (`string[]`): repeat-key
  - `fraudRecommendations` (`string[]`): repeat-key
  - `ownerId` (`string (int64)`)
  - `createTimeFrom` (`string (date-time)`)
  - `createTimeTo` (`string (date-time)`)
  - `archiveScope` (`string`): 枚举: `ACTIVE | ARCHIVED | ALL`
- **Response** (`RespData.data`): `RespPage<OutboundOrderResponse>`

#### `POST /app-api/v1/outbound-orders` — 创建出库单（OTHER 手工出库）
> 手工建单：行项直接给 SKU + 数量，不碰 committed_qty / FO，持久化后同步下发插件并回写状态。SALES 销售出库请走履约单派发端点 POST /app-api/v1/fulfillment-orders/{foId}/outbound-orders
- **Body** (`application/json`, 必填): `CreateOutboundOrderRequest`
- **Response** (`RespData.data`): `CreateOutboundOrderResponse`

#### `GET /app-api/v1/outbound-orders/{id}` — 获取出库单详情（含行项与动作可用性清单）
> supportedActions 由后端按单推导（状态守卫 × 插件能力 × 作业状态白名单 × 旁路旗），前端只读不算；预判非权威，各动作端点仍有服务端双门控
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `OutboundOrderResponse`

#### `DELETE /app-api/v1/outbound-orders/{id}` — 删除已停止作业的出库单
> 按详情 supportedActions 里的 DELETE / ARCHIVE 提交 expectedMode；已归档的单据再删即逻辑删除，导入单同时释放导入单号
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**: `version*` (`int32`)；`expectedMode*` (`string`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/outbound-orders/{id}/cancel` — 取消出库单
> 未下发 / 已拒单 / 失败的出库单可直接取消：释放库存占用、回退承诺账。已接单的出库单走两阶段撤单。取消后履约单挂异常旗停下等人工，不自动重新分仓——要继续发货由运营恢复后手动重新分仓。cancelShippingOrders 是对关联运单的选择，出库单实际取消后才处理：true 同步取消运单并处理面单，false 保留，不传按默认（只自动作废经 OMS 物流买的面单）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `CancelOutboundOrderRequest`
- **Response** (`RespData.data`): `OutboundCancellationResult`

#### `POST /app-api/v1/outbound-orders/{id}/close-short` — 人工短装关闭出库单
> 部分发货的出库单确认仓库不再发剩余量时收口为短装关闭：未发量释放占用与承诺，单据进终态
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CloseShortOutboundOrderRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/outbound-orders/{id}/confirm-external-code` — 补写仓库单号
> 仓库已建单但 OMS 回写单号失败（异常类型 CONFIRM_WRITEBACK_FAILED）时，用暂存的仓库单号重放回写。成功后单据转已下发并清除异常旗。注意这类单不可走「重新下发」——仓库侧已有单据，重发会建出第二张单
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/outbound-orders/{id}/confirm-resumed` — 人工核实仓库已解除当前暂停
> 仅系统无法恢复或取得确认时使用，说明必填，暂停时间必须与当前记录一致；可信仓库暂停或终态不能覆盖
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `ConfirmOutboundResumedRequest`
- **Response** (`RespData.data`): `OutboundResumeResult`

#### `POST /app-api/v1/outbound-orders/{id}/confirm-warehouse-absent` — 人工核实仓库没有这张出库单
> 取消、修改、挂起、编辑行项返回「无法确认仓库是否已收到这张出库单」（业务码 `409200054`）时，人工核实仓库确实没有这张单后调用，再重做原来的操作。系统先再向仓库查一次：查到了以仓库的为准并补写仓库单号，查不到才按人工确认处理
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/v1/outbound-orders/{id}/dispatch-info` — 修改出库单下发信息
> 全量覆盖收件人 / 时间要求 / 运输要求 / 允许部分发货（字段 null = 清空）。未下发（待下发 / 已拒单 / 失败）仅本地保存；已下发在仓（拣货前）先下发改单到仓库、受理成功才回写。返回是否已下发改单（true 已修改并下发 / false 仅本地保存）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `UpdateOutboundDispatchInfoRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/outbound-orders/{id}/hold` — 挂起出库单
> 仓库侧无单（未下发）直接本端挂起，主状态进 ON_HOLD 即拦下后续下发；仓库侧有单则先通知仓库暂停作业，受理后才本端置 ON_HOLD 并记录回退记忆。返回 data=HELD_BEFORE_DISPATCH（本端已拦下）/ HELD_WITH_WAREHOUSE（仓库已受理）；未声明能力 / 仓库拒绝 / 请求未送达一律报错，OMS 状态不变
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `HoldOutboundOrderRequest`
- **Response** (`RespData.data`): `string`

#### `POST /app-api/v1/outbound-orders/{id}/plugin-sync` — 手动同步仓库状态
> 调插件实时查询仓库侧最新状态，插件把标准作业事件经状态事件链路推回 OMS。仅插件下发且已被仓库接单（有外部单号）的出库单可同步
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `OutboundOrderPluginSyncResponse`

#### `POST /app-api/v1/outbound-orders/{id}/resume` — 恢复挂起的出库单
> 仓库已有单时先确认恢复，再恢复本地；拒绝、不支持和结果不明保持暂停，恢复结果与状态同步结果分别返回。从没下发过的单恢复后直接下发，来源履约单已结束或正在取消、改单时报错、保持暂停
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `OutboundResumeResult`

#### `POST /app-api/v1/outbound-orders/{id}/revise-lines` — 编辑出库单行项（改量 / 删行 / 加行）
> 目标行清单语义：lines 缺席的既有行即删行，newLines 按手工行语义新增。已下发单先撤销仓库单、撤销确认后应用修改并以同单号自动重新下发（修改重下中）；待下发 / 被拒 / 失败单直接应用，需手动重新下发
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `ReviseOutboundOrderLinesRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/outbound-orders/{id}/shipments` — 查询出库单下的发运信息（含明细行）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `OutboundShipmentResponse[]`

#### `POST /app-api/v1/outbound-orders/{id}/shipments` — 人工补录发货凭证
> 仓库确实发货、发货回报却没到 OMS 或内容不全时的兜底入口。按新的发货单号补一笔凭证，走与插件回报完全相同的入账路径（写发货台账 + 重算已发数量 + 推进状态 + 驱动履约收口）。单号不能与本单已有的票重复（改已有的票请用修正）；同号同内容重复提交只入账一次。返回 data=true 表示本次新入账，false 表示重复提交
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `RecordManualShipmentRequest`
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/v1/outbound-orders/{id}/shipments/{shipmentId}` — 人工修正发货批次
> 改已入账的一票（仓库回报的或人工补录的都行）：按同一票号出新版本，台账、履约、装运通知修订都跟着走；表单不编辑的字段从旧版本保留。修正过的票以人工为准，仓库之后再回报同一票号不覆盖。返回 data=true 表示出了新版本，false 表示内容与现值一致、没有改动
- **Path 参数**: `id*` (`string (int64)`)；`shipmentId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `ReviseManualShipmentRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/outbound-orders/{id}/shipments/{shipmentId}/manual-draft` — 人工修正发货批次的表单默认值
> 这一票的现值：运输信息、各行数量、装箱明细
- **Path 参数**: `id*` (`string (int64)`)；`shipmentId*` (`string (int64)`)
- **Response** (`RespData.data`): `ManualShipmentDraftResult`

#### `POST /app-api/v1/outbound-orders/{id}/shipments/{shipmentId}/pallets` — 人工补录托盘
> 零售商要求托盘层的发货通知而仓库没回传托盘时，按托盘 SSCC 把本批次已有的箱归入托盘。只改包裹树、不动实发量；补完后发货通知按最新包裹重新检查，缺数据的通知补齐后自动继续发送
- **Path 参数**: `id*` (`string (int64)`)；`shipmentId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `RecordManualPalletsRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/outbound-orders/{id}/shipments/manual-draft` — 人工补录发货的表单默认值
> 建议的新单号、出库单头的运输信息、各行建议数量（仓库已发 − 已入账，读不到仓库快照时回落订购 − 已入账）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `ManualShipmentDraftResult`

#### `GET /app-api/v1/outbound-orders/{id}/status-events` — 查询出库单状态事件流转记录
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `OutboundOrderStatusEventResponse[]`

#### `GET /app-api/v1/outbound-orders/in-flight-counts` — 按仓库统计未完结的出库单数
> 口径：未下发、已下发未发完，以及从这两类进入的挂起 / 撤单中（同卸载前的影响提示）；仓库详情与仓库列表的断开提示用，返回 locationId → 单数，没有的仓给 0
- **Query 参数**: `locationIds*` (`string (int64)[]`, repeat-key)
- **Response** (`RespData.data`): `map<string, string (int64)>`

#### `POST /app-api/v1/outbound-orders/lookup-by-external-codes` — 按外部单号批量反查出库单
> 库存账本分录只存三方来源单号（如仓库 DN 号）原文，前端拿单号批量调本端点解释「是不是本商户的出库单」。商户上下文内按 external_code 精确匹配；未命中的单号不返回（原生单 / 尚未同步进 OMS 的单）
- **Body** (`application/json`, 必填): `OutboundOrderExternalCodeLookupRequest`
- **Response** (`RespData.data`): `OutboundOrderExternalCodeLookupResponse[]`

#### `GET /app-api/v1/outbound-orders/pending-count` — 本商户待处理出库单数（菜单徽标）
- **Response** (`RespData.data`): `int32`

#### `GET /app-api/v1/outbound-orders/tab-counts` — 列表页签计数（一次返回各状态分布）
- **Response** (`RespData.data`): `OutboundOrderTabCountsResponse`

#### `GET /app-api/v1/outbound-orders/types` — 本商户可选的出库类型
> 内置值按固定顺序在前，本商户出库单上出现过的自动值按字母序在后，OTHER 放最后。自动值是仓库插件映射不到、原样上报的仓库订单类型规整后的值（如 CROSS_DOCK），只出现在仓库直建的单上。列表筛选、导出筛选与发货确认「要发的出库类型」用
- **Response** (`RespData.data`): `string[]`

### OutboundOrder 出库单附件

#### `GET /app-api/v1/outbound-orders/{id}/attachments` — 出库单附件列表
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `OutboundOrderAttachmentResponse[]`

#### `POST /app-api/v1/outbound-orders/{id}/attachments` — 上传出库单附件
> 文件先经 /app-api/v1/files/upload?isNonExpire=true 上传；出库单已下发到仓库时随即推送
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `OutboundAttachmentRequest`
- **Response** (`RespData.data`): `OutboundOrderAttachmentResponse`

#### `DELETE /app-api/v1/outbound-orders/{id}/attachments/{attachmentId}` — 删除出库单附件
> 已推到仓库的同时从仓库撤下
- **Path 参数**: `id*` (`string (int64)`)；`attachmentId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/outbound-orders/{id}/attachments/push` — 重新推送附件
> 推送失败或仓库不支持的附件立即重推
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

### OutboundOrder Excel Import 出库单 Excel 导入

#### `POST /app-api/v1/outbound-orders/excel-import/preview` — 试算
> 读表、按外部单号归组、逐单判定能否导入，不落库
- **请求说明**: 仅试算校验不落库；正式导入需提交至 `POST /app-api/v1/tasks`（`taskType: OUTBOUND_ORDER_EXCEL_IMPORT`，见 `platform-ops.md`）
- **Body** (`application/json`, 必填): `OutboundExcelImportPreviewRequest`
- **Response** (`RespData.data`): `OutboundExcelImportPreviewResponse`

#### `GET /app-api/v1/outbound-orders/excel-import/template` — 下载导入模板
> 按请求语言生成；仓库清单页列出可新建出库单的仓库
- **Response**: Excel 模板（`.xlsx`）二进制流（非 `RespData` 信封）

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `CancelOutboundOrderRequest`
取消出库单请求
- `reason` (`string`): 取消原因（可空）
- `cancelShippingOrders` (`boolean`): 是否同步取消关联运单并处理面单；不传按默认处理（只自动作废经 OMS 物流买的面单）

#### `CloseShortOutboundOrderRequest`
人工短装关闭出库单请求
- `reason*` (`string`): 关闭原因

#### `ConfirmOutboundResumedRequest`
人工核实仓库已恢复；暂停时间是详情返回的 UTC 毫秒时间戳，防止旧确认覆盖新暂停。
- `reason*` (`string`): 长度: [0, 1000]；线下核实说明。
- `expectedHeldAt*` (`int64 (number | string)`): 用户核实的当前暂停时间，Unix 毫秒，不接受本地时区字符串。

#### `CreateOutboundOrderRequest`
创建出库单请求
- `type*` (`string`): 出库类型：SALES 销售出库 / OTHER 其他出库（本期）
- `locationId*` (`string (int64)`): 发货仓 ID
- `source` (`CreateOutboundOrderRequest.Source`): 来源单据引用：SALES 必填且为 FULFILLMENT_ORDER，OTHER 可空
- `lines*` (`CreateOutboundOrderRequest.Line[]`): 出库行项
- `shipTo` (`CreateOutboundOrderRequest.ShipTo`): 收货信息，手工建单可填；SALES 留空时从履约单快照取
- `remark` (`string`): 备注
- `attachments` (`OutboundAttachmentRequest[]`): 附件（提单 / 装箱单），最多 10 份，可空
- `allowPartialShipment` (`boolean`): 是否允许部分发货（默认允许分批）：true 允许 / false 不允许；不传时按允许处理
- `shipNotBefore` (`string (date-time)`): 最早发运时间（UTC），早于该时间不得发货
- `shipNoLater` (`string (date-time)`): 最晚发运时间（UTC），SLA 锚点
- `requestedDeliveryAt` (`string (date-time)`): 要求送达时间（UTC，MABD）
- `shippingAccountNo` (`string`): 长度: [0, 64]；第三方承运账号（freightTerm = THREE_RD 时使用）
- `signatureType` (`string`): 长度: [0, 32]；签收类型：NONE 无需签名 / SIGNATURE 需签名 / ADULT_SIGNATURE 成人签名
- `omsCarrierId` (`string (int64)`): OMS 主承运商 ID（可空，仅 OTHER 手工出库用；下发经仓库映射转 carrierCode）
- `shipMethod*` (`string`): 格式: `SP|LTL|TL|WILL_CALL`；运输方式（必填）：SP 快递小包 / LTL 零担 / TL 整车 / WILL_CALL 自提
- `isRush` (`boolean`): 是否加急
- `pickNote` (`string`): 长度: [0, 512]；拣货备注（仓库作业指令）
- `packNote` (`string`): 长度: [0, 512]；打包备注（仓库作业指令）
- `referenceNo` (`string`): 长度: [0, 256]；参考号（跨系统对账锚点）
- `purchaseOrderNo` (`string`): 长度: [0, 128]；客户采购单号（PO #，下发落仓库 PO 号）
- `externalSalesOrderCode` (`string`): 长度: [0, 128]；上游销售单号（Sales Order #，下发落仓库 SO 号）
- `retailerId` (`string (int64)`): 零售商主数据 ID（可空；给了就以主数据为准覆盖 retailerCode 快照，不给则按 retailerCode 反查补上）
- `retailerCode` (`string`): 长度: [0, 64]；零售商 / 贸易伙伴编码（OMS 零售商主数据 code；下发经仓库零售商映射转仓库侧值）
- `orderSubType` (`string`): 长度: [0, 64]；子订单类型（自由文本，如退货打标 RETURN）
- `isInternational` (`boolean`): 是否国际运输（留空按收发货国自动推断）
- `billTo` (`CreateOutboundOrderRequest.Address`): 收票方地址，SALES 留空时从销售订单 BILL_TO 快照兜底
- `soldTo` (`CreateOutboundOrderRequest.Address`): 购买方地址，SALES 留空时从销售订单 SOLD_TO 快照兜底
- `erpExtras` (`OutboundErpExtrasRequest`): 头级 ERP 补充字段组：合规声明 / 装运预报 / 单证 / B2B 代码 / 作业指令 / O2O

#### `CreateOutboundOrderRequest.Address`
收票 / 购买方地址
- `name` (`string`): 长度: [0, 128]；联系人名称
- `phone` (`string`): 长度: [0, 32]；联系电话
- `email` (`string`): 长度: [0, 128]；联系邮箱
- `company` (`string`): 长度: [0, 128]；公司名
- `country` (`string`): 长度: [0, 64]；国家
- `province` (`string`): 长度: [0, 64]；省 / 州
- `city` (`string`): 长度: [0, 64]；城市
- `district` (`string`): 长度: [0, 64]；区 / 县
- `street` (`string`): 长度: [0, 256]；街道地址
- `postalCode` (`string`): 长度: [0, 16]；邮编

#### `CreateOutboundOrderRequest.Line`
出库行项
- `sourceDocLineId` (`string (int64)`)
- `sku` (`string`): SKU（OTHER 手工建单必填）
- `warehouseSku` (`string`): 仓库视角 SKU
- `masterVariantId` (`string (int64)`): 所选 OMS 商品（master_variant.id）。页面选的是 OMS 商品时必带：后端校验商品可出库、 `warehouseSku` 确是它在发货仓配对的仓库商品，并存到行上；选的是未配对 OMS 商品的 仓库商品时不传，行只认仓库货号。
- `productName` (`string`): 商品名称快照
- `variantName` (`string`): 规格名称快照
- `uomCode` (`string`): 仓库出库单位标识（Code，下发以此为准）；留空由仓库插件按 SKU 反查基准单位
- `quantity*` (`int32`): 本次出库数量
- `barcode` (`string`): 长度: [0, 64]；商品条码（留空时 SALES 行从商品主数据回填）
- `goodsType` (`string`): 格式: `GOOD|DAMAGE`；货品类型：GOOD 正品 / DAMAGE 残品（缺省 GOOD）
- `requireSerialNumber` (`boolean`): 是否要求扫描序列号（不传 = 跟随商品「发货采集序列号」）
- `expireDateAfter` (`string (date)`): 效期要求：出库批次过期日期不得早于该日期（不传 = 跟随商品「最短可发货天数」）
- `expirationDate` (`string (date)`): 指定到期日（纯日期，可空），不与最低效期要求相互推导。
- `lotNo` (`string`): 长度: [0, 64]；指定批次号：只出这个批次的货（可空）
- `isGift` (`boolean`): 是否赠品（缺省否）
- `extras` (`OutboundLineExtrasRequest`): 行级 ERP 补充字段组：计量 / 物权 / 托盘 / 保险 / 对账 / 报关

#### `CreateOutboundOrderRequest.ShipTo`
收货信息
- `name` (`string`): 收货方名称
- `phone` (`string`): 收货方电话
- `country` (`string`): 收货方国家
- `province` (`string`): 收货方省 / 州
- `city` (`string`): 收货方城市
- `district` (`string`): 收货方区 / 县
- `street` (`string`): 收货方街道地址
- `street2` (`string`): 收货方街道地址第二行（公寓号 / 套房号等）
- `postalCode` (`string`): 收货方邮编
- `company` (`string`): 长度: [0, 128]；收货方公司名
- `email` (`string`): 长度: [0, 128]；收货方邮箱（承运商派送通知用）

#### `CreateOutboundOrderRequest.Source`
来源单据引用
- `sourceDocType` (`string`): 来源单据类型：FULFILLMENT_ORDER / TRANSFER_ORDER / PURCHASE_RETURN_ORDER / MANUAL
- `sourceDocId` (`string (int64)`): 来源单据 ID（SALES 为履约单 ID）
- `sourceDocNo` (`string`): 来源单据号（冗余/手填）

#### `CreateOutboundOrderResponse`
创建出库单响应。
- `outboundOrderId` (`string (int64)`): 新出库单 ID（雪花，Jackson 全局转 String）
- `outboundOrderNo` (`string`): 出库单单号
- `status` (`string`): 初始状态

#### `HoldOutboundOrderRequest`
挂起出库单请求
- `reason*` (`string`): 挂起原因

#### `ManualShipmentContentRequest.Item`
包裹里的商品
- `outboundOrderLineId*` (`string (int64)`)
- `quantity*` (`int32`): 范围: >= 1；数量（仓库单位）

#### `ManualShipmentContentRequest.Line`
出库行发货数量
- `outboundOrderLineId*` (`string (int64)`)
- `quantity*` (`int32`): 范围: >= 1；本票发货数量（仓库单位）
- `uomCode*` (`string`): 数量的计量单位编码，须与出库行单位一致（防止照抄仓库大/小单位数量导致口径错账）

#### `ManualShipmentContentRequest.Package`
包裹
- `key*` (`string`): 本次提交内的包裹标识，供箱引用所属托盘
- `sourcePackageId` (`string (int64)`): 修正时原样带回的现有包裹 ID（雪花 ID 字符串）；表单不编辑的字段从它保留
- `parentKey` (`string`): 所属托盘的 key（只有箱能归托盘）
- `type*` (`string`): 格式: `CARTON|PALLET`；类型：CARTON 箱 / PALLET 托盘
- `packageNo` (`string`): 容器号（箱号 / 托盘号），空则用 SSCC
- `sscc` (`string`): SSCC 箱码：18 位或 00 开头的 20 位，校验位不对拒收
- `trackingNumber` (`string`): 包裹运单号
- `weight` (`number`): 重量
- `weightUom` (`string`): 重量单位
- `items` (`ManualShipmentContentRequest.Item[]`): 直接装在这个包裹里的商品

#### `ManualShipmentDraftResult`
人工补录 / 修正一票发货的表单默认内容。 补录新票：单号是建议的新单号，运输信息取出库单头（SCAC、柜号、所在的车取本单最近一票），各行数量默认 「仓库已发 − 已入账」，读不到仓库快照时回落「订购 − 已入账」，装箱明细为空。修正已有一票：全部取这一票的现值。
- `shipmentId` (`string (int64)`): 要修正的发货批次 ID；补录新票时为空
- `externalShipmentId` (`string`): 发货单号：补录时是建议的新单号（例 `DN-5054410-M1`），修正时是这一票的单号
- `origin` (`string`): 批次来源：WMS 仓库回报 / MANUAL 人工补录或修正；补录新票时为空
- `revisable` (`boolean`): 这一票能否在页面上修正：有归不到出库行的发货明细（历史数据）时不能
- `shippedAt` (`string (date-time)`): 发货时间（UTC）；补录新票时为空
- `carrierCode` (`string`): 仓库侧承运商编码，提交时原样带回；改了承运商名称就不要再带
- `carrierName` (`string`): 承运商名称
- `carrierScac` (`string`): 承运商 SCAC
- `trackingNumber` (`string`): 整票运单号
- `shipMethod` (`string`): 运输方式，例：LTL / TL / SP
- `freightTerm` (`string`): 运费条款，例：PP / CC
- `bolNo` (`string`): 提单号
- `masterBolNo` (`string`): 主提单号
- `proNo` (`string`): PRO 号
- `equipmentNo` (`string`): 柜号 / 车厢号
- `loadId` (`string (int64)`): 所在的车（装载单 ID）；补录新票时默认本单最近一票所在的车
- `loadOptions` (`ManualShipmentDraftResult.LoadOption[]`): 可选的车：本单各有效批次所在的装载单
- `lines` (`ManualShipmentDraftResult.Line[]`): 出库单各行：订购、已入账、仓库已发与这一票的数量
- `packagesEditable` (`boolean`): 装箱明细能否逐箱编辑：有对不上出库行的商品或层级不是托盘套箱时不能， 提交时不传 packages 即原样保留
- `packages` (`ManualShipmentDraftResult.Package[]`): 装箱明细：托盘与箱平铺，箱用 parentKey 指向所属托盘

#### `ManualShipmentDraftResult.Item`
包裹里的一种商品。
- `outboundOrderLineId` (`string (int64)`): 出库单行 ID
- `quantity` (`int32`): 数量（仓库单位）

#### `ManualShipmentDraftResult.Line`
一个出库行。
- `outboundOrderLineId` (`string (int64)`): 出库单行 ID
- `sku` (`string`): SKU
- `warehouseSku` (`string`): 仓库货号
- `productName` (`string`): 商品名称
- `uomCode` (`string`): 计量单位编码（仓库单位）
- `uomName` (`string`): 计量单位名称
- `orderedQuantity` (`int32`): 订购数量（仓库单位）
- `recordedQuantity` (`int32`): 已入账数量：本单各有效批次合计（修正时含这一票）
- `warehouseShippedQuantity` (`int32`): 仓库最新快照申报的已发数量；读不到快照或配不上行时为空
- `quantity` (`int32`): 这一票的数量：补录时是建议值，修正时是现值（不在这一票里为 0）

#### `ManualShipmentDraftResult.LoadOption`
一辆可选的车。
- `loadId` (`string (int64)`): 装载单 ID
- `loadNo` (`string`): 装载号
- `externalLoadId` (`string`): 仓库侧装载单 ID

#### `ManualShipmentDraftResult.Package`
一个包裹。
- `key` (`string`): 包裹标识（修正时是现有包裹 ID 的字符串）
- `sourcePackageId` (`string (int64)`): 现有包裹 ID，提交时原样带回
- `parentKey` (`string`): 所属托盘的 key
- `type` (`string`): CARTON 箱 / PALLET 托盘
- `packageNo` (`string`): 容器号
- `sscc` (`string`): SSCC 箱码
- `trackingNumber` (`string`): 包裹运单号
- `weight` (`number`): 重量
- `weightUom` (`string`): 重量单位，例：LBS / KG
- `origin` (`string`): 包裹来源：WMS / MANUAL
- `items` (`ManualShipmentDraftResult.Item[]`): 直接装在这个包裹里的商品

#### `OutboundAttachmentRequest`
A PDF attached to an outbound order
- `documentType*` (`string`): 格式: `BOL|PACKING_LIST`；BOL for a bill of lading or PACKING_LIST for a packing list
- `fileId*` (`string (int64)`): ID of a PDF previously uploaded by the merchant, up to 10 MB

#### `OutboundCancellationResult`
仓库撤单事实：CONFIRMED / PROCESSING / DIFFERENCE / FAILED；本地强制关闭不算确认。
- `status` (`string`)
- `code` (`string`)
- `reason` (`string`)

#### `OutboundDashboardResult`
出库概览（概览页「仓库」与「综合」页签共用）。 `backlog` / `pipeline` / 各仓库的未结数是此刻的快照，不随时间范围变化；其余按所选时间段统计， 并带紧邻等长上一周期的值。
- `backlog` (`OutboundDashboardResult.Backlog`): 未结单快照
- `pipeline` (`OutboundDashboardResult.PipelineStage[]`): 出库流水线各段单数（快照），按作业先后排列
- `period` (`OutboundDashboardResult.Period`): 所选时间段的产出与时效
- `trend` (`OutboundDashboardResult.TrendPoint[]`): 每个趋势桶的新建 / 发货单数，覆盖所选区间每个桶（无单补 0）
- `createdStatuses` (`OutboundDashboardResult.StatusCount[]`): 所选时间段内新建的出库单此刻各状态的单数，按单数降序
- `leadDistribution` (`OutboundDashboardResult.LeadBucket[]`): 所选时间段发货单的出库时长分档，按档位先后排列
- `locations` (`OutboundDashboardResult.LocationRow[]`): 各仓库对比，按未结单数降序

#### `OutboundDashboardResult.Backlog`
未结单快照。
- `pending` (`int64 (number | string)`): 待下发
- `inProgress` (`int64 (number | string)`): 仓内作业中（已下发未发完，含部分发货）
- `overdue` (`int64 (number | string)`): 已过最晚发运时间仍未发完（含挂起）
- `onHold` (`int64 (number | string)`): 挂起
- `onHoldByType` (`map<string, int64 (number | string)>`): 挂起按类型（MANUAL / AWAITING_LABEL）
- `exception` (`int64 (number | string)`): 有未清异常
- `exceptionByType` (`map<string, int64 (number | string)>`): 异常按类型（FAILED / REJECTED / WMS_EXCEPTION 等）

#### `OutboundDashboardResult.LeadBucket`
出库时长一档。
- `bucket` (`string`): UNDER_4H / H4_TO_12 / H12_TO_24 / D1_TO_2 / D2_TO_3 / OVER_3D
- `count` (`int64 (number | string)`): 单数

#### `OutboundDashboardResult.LocationRow`
仓库一行。未结数为快照，发货 / 准时率 / 时长为所选时间段。
- `locationId` (`string (int64)`): 仓库 id
- `locationName` (`string`): 仓库名称；仓库档案缺失时为空串
- `pending` (`int64 (number | string)`): 待下发
- `inProgress` (`int64 (number | string)`): 作业中
- `overdue` (`int64 (number | string)`): 超时未发
- `onHold` (`int64 (number | string)`): 挂起
- `exception` (`int64 (number | string)`): 异常
- `attention` (`int64 (number | string)`): 挂起或异常，两样都占的只算一张
- `shipped` (`int64 (number | string)`): 期间发货
- `onTimeRate` (`number`): 准时发货率，无可比单为 null
- `medianLeadHours` (`number`): 中位出库时长（小时），无发货为 null

#### `OutboundDashboardResult.Metric`
本期值 + 上期值，任一侧可为 null（无数据）。
- `current` (`number`)
- `previous` (`number`)

#### `OutboundDashboardResult.Period`
所选时间段指标，previous 为上一周期同口径值。
- `created` (`OutboundDashboardResult.Metric`): 新建出库单数（不含被合并的原单）
- `shipped` (`OutboundDashboardResult.Metric`): 发货单数（按实际发货时间）
- `onTimeRate` (`OutboundDashboardResult.Metric`): 准时发货率，0.9640 = 96.4%；没有带最晚发运时间的发货单为 null
- `medianLeadHours` (`OutboundDashboardResult.Metric`): 建单 → 发货的中位时长（小时）

#### `OutboundDashboardResult.PipelineStage`
流水线一段。
- `stage` (`string`): PENDING / ACCEPTED / ALLOCATED / PICK_PACK / READY_TO_SHIP
- `count` (`int64 (number | string)`): 该段单数
- `shortAllocated` (`int64 (number | string)`): 其中分配不足的单数（仅 ALLOCATED 段可能非 0）

#### `OutboundDashboardResult.StatusCount`
状态 + 单数。
- `status` (`string`)
- `count` (`int64 (number | string)`)

#### `OutboundDashboardResult.TrendPoint`
趋势桶。
- `bucket` (`string`): yyyy-MM-dd（跨度超过 92 天按周，取该周周一）
- `created` (`int64 (number | string)`): 新建单数
- `shipped` (`int64 (number | string)`): 发货单数

#### `OutboundErpExtrasRequest`
出库单头级 ERP 补充字段组
- `containsBattery` (`boolean`): 是否含电池声明
- `containsHazmat` (`boolean`): 是否含危险品声明
- `containsOversizeItem` (`boolean`): 是否含超规商品声明
- `requiresDangerousGoodsLabel` (`boolean`): 是否要求打印危险品标签
- `incoterm` (`string`): 格式: `EXW|FCA|FAS|FOB|CFR|CIF|CPT|CIP|DAP|DPU|DDP`；国际贸易术语（ISO Incoterms）：EXW / FCA / FAS / FOB / CFR / CIF / CPT / CIP / DAP / DPU / DDP
- `totalWeight` (`number`): 整单总重量预估，与 weightUom 配对
- `weightUom` (`string`): 格式: `KG|LB`；总重量单位：KG 千克 / LB 磅
- `totalVolume` (`number`): 整单总体积预估，与 volumeUom 配对
- `volumeUom` (`string`): 格式: `CBM|CBF`；总体积单位：CBM 立方米 / CBF 立方英尺
- `totalPallets` (`int32`): 整单托盘数预估
- `totalCartons` (`int32`): 整单箱数预估
- `requirePackingList` (`boolean`): 是否要求打印装箱单
- `labelNote` (`string`): 长度: [0, 512]；面单附加备注
- `giftMessage` (`string`): 长度: [0, 512]；礼品留言
- `dcCode` (`string`): 长度: [0, 64]；零售商配送中心编码
- `retailerAuthorizationNo` (`string`): 长度: [0, 128]；零售商授权号
- `promoCode` (`string`): 长度: [0, 64]；促销代码
- `deptCode` (`string`): 长度: [0, 64]；部门编码
- `typeCode` (`string`): 长度: [0, 64]；外部订单类型编码
- `shippingInstructions` (`string`): 长度: [0, 1024]；发运作业指令
- `deliveryInstructions` (`string`): 长度: [0, 1024]；送货指令
- `loadingNote` (`string`): 长度: [0, 512]；装车备注
- `storeAddress` (`CreateOutboundOrderRequest.Address`): 门店地址（O2O 门店自提或门店发货）
- `externalUniqueKey` (`string`): 长度: [0, 128]；来源系统业务唯一键

#### `OutboundExcelImportPreviewRequest`
出库单 Excel 导入试算请求；字段与导入任务参数一致，试算通过后前端原样提交任务。
- `fileId*` (`string (int64)`): 已上传的 Excel 文件 id
- `attachments` (`OutboundExcelImportPreviewRequest.AttachmentFile[]`): 随表上传的附件与面单文件，表格里按文件名引用
- `timeZone` (`string`): 长度: [0, 64]；提交人的账号时区（IANA），日期时间列按它解释；空按 UTC

#### `OutboundExcelImportPreviewRequest.AttachmentFile`
随表上传的附件与面单文件，表格里按文件名引用
- `name*` (`string`): 长度: [0, 255]；原始文件名，区分大小写
- `fileId*` (`string (int64)`): 文件 id

#### `OutboundExcelImportPreviewResponse`
出库单 Excel 导入试算结果
- `total` (`int32`): 单据总数
- `ready` (`int32`): 可直接导入的单数
- `warning` (`int32`): 有警告、仍可导入的单数
- `error` (`int32`): 有错误、导入时会被跳过的单数
- `existing` (`int32`): 已导入过、会被跳过的单数
- `orders` (`OutboundExcelImportPreviewResponse.Order[]`): 逐单结论
- `unusedFiles` (`string[]`): 随表上传了、却没有任何一张单引用的文件名

#### `OutboundExcelImportPreviewResponse.Order`
一张单的试算结论
- `externalOrderNo` (`string`): 外部单号，表格里没填时为空
- `rows` (`int32[]`): 所在的 Excel 行号
- `lineCount` (`int32`): 商品行数
- `verdict` (`string`): 结论：READY 可导入 / WARNING 有警告 / ERROR 有错误 / EXISTING 已导入过
- `existingOrderNo` (`string`): 已导入过时那张出库单的单号
- `errors` (`string[]`): 挡单的问题
- `warnings` (`string[]`): 不挡单的提示

#### `OutboundLineExtrasRequest`
出库单行级 ERP 补充字段组
- `secondaryQty` (`int32`): 第二计量单位数量（纯透传展示轴，不参与量纲计算）
- `secondaryUomCode` (`string`): 长度: [0, 32]；第二计量单位编码，与 secondaryQty 配对
- `supplierCode` (`string`): 长度: [0, 64]；行级供应商编码自由文本；传了 supplierId 时由后端按主数据覆盖
- `supplierId` (`string (int64)`): 行级供应商主数据 id（可空）；选了主数据就传它，下发时按仓库映射翻译成仓库侧供应商组织号
- `ownerCode` (`string`): 长度: [0, 64]；行级物权归属方编码（货主）自由文本；传了 ownerId 时由后端按主数据覆盖
- `ownerId` (`string (int64)`): 行级货主主数据 id（可空）；选了主数据就传它，下发时按仓库映射翻译成仓库侧 title
- `palletQty` (`int32`): 行级计划托盘数
- `adjustedPalletQty` (`int32`): 调整后托盘数
- `palletLength` (`number`): 托盘长度，与 dimensionUom 配对
- `palletWidth` (`number`): 托盘宽度
- `palletHeight` (`number`): 托盘高度
- `dimensionUom` (`string`): 格式: `CM|IN`；托盘尺寸单位：CM 厘米 / IN 英寸
- `palletWeight` (`number`): 单托重量，与 palletWeightUom 配对
- `palletWeightUom` (`string`): 格式: `KG|LB`；托盘重量单位：KG 千克 / LB 磅
- `insuranceAmount` (`number`): 行级保险申报金额，与 insuranceCurrency 配对
- `insuranceCurrency` (`string`): 长度: [0, 8]；保险金额币种（ISO 4217）
- `buyerItemId` (`string`): 长度: [0, 128]；买家侧商品编码
- `bundleSpecId` (`string`): 长度: [0, 128]；原始套装商品规格标识
- `kitParentId` (`string`): 长度: [0, 128]；组合商品父项标识
- `customsDescription` (`string`): 长度: [0, 512]；报关品名

#### `OutboundOrderAttachmentResponse`
出库单附件
- `id` (`string (int64)`)
- `documentType` (`string`): 附件类型：BOL 提单 / PACKING_LIST 装箱单
- `fileId` (`string (int64)`): 文件 ID，下载走 GET /app-api/v1/files/{id}/download
- `fileName` (`string`): 文件名
- `pushStatus` (`string`): 推送状态：空 不再推送 / PENDING 待推送 / PUSHED 已推送 / FAILED 推送失败 / NOT_SUPPORTED 仓库不支持
- `pushError` (`string`): 推送失败原因（已按请求语言翻译）
- `pushedAt` (`string (date-time)`): 最近一次推送成功时刻（UTC）
- `externalOrderCode` (`string`): 推送到的仓库出库单号
- `creator` (`string`): 上传人
- `creatorName` (`string`): 上传人姓名，反查不到为空
- `createTime` (`string (date-time)`): 上传时间（UTC）

#### `OutboundOrderExternalCodeLookupRequest`
按外部单号批量反查出库单请求
- `externalCodes*` (`string[]`): 外部单号列表（出库单 external_code，如 DN-4021940007）

#### `OutboundOrderExternalCodeLookupResponse`
按外部单号反查出库单响应
- `externalCode` (`string`): 外部单号（出库单 external_code）
- `outboundOrderId` (`string`): 出库单 id
- `outboundOrderNo` (`string`): 出库单号
- `status` (`string`): 出库单主状态

#### `OutboundOrderLineResponse`
出库单行项响应。
- `id` (`string (int64)`)
- `outboundOrderId` (`string (int64)`)
- `fulfillmentOrderLineId` (`string (int64)`)
- `sourceDocLineId` (`string (int64)`)
- `salesOrderLineId` (`string (int64)`)
- `masterVariantId` (`string (int64)`)
- `warehouseSku` (`string`): 仓库侧商品编码（仓库命名空间），派单下发与发货回报的定位键
- `sku` (`string`): OMS 侧商品编码（OMS 命名空间）
- `productName` (`string`): 商品名称快照
- `variantName` (`string`): 商品规格（变体）名称快照
- `uomCode` (`string`): 行数量所用计量单位编码，例：EA、CS
- `uomName` (`string`): 计量单位名称，与 uomCode 配对
- `quantity` (`int32`): 订购数量（按 uomCode 计量）
- `allocatedQuantity` (`int32`): 已分配数量（按 uomCode 计量）
- `pickedQuantity` (`int32`): 已拣货数量（按 uomCode 计量）
- `shippedQuantity` (`int32`): 已发货数量（按 uomCode 计量）
- `overShippedQuantity` (`int32`): 仓库多发数量（按 uomCode 计量）：发货台账累计实发超过本行订购数量的部分；没有多发（含仓库补建行）为 null
- `barcode` (`string`): 商品条码快照；是否下发到仓库由插件自定
- `upcCode` (`string`): 商品 UPC 编码，接口导入方给出或直建单快照带回；与 barcode 分开
- `goodsType` (`string`): 货品类型：GOOD 正品 / DAMAGE 残品
- `requireSerialNumber` (`int32`): 是否扫序列号（单上指定）：null 跟随商品「发货采集序列号」/ 0 不采集 / 1 采集
- `expireDateAfter` (`string (date)`): 效期要求（单上指定）：出库批次过期日期不得早于该日期；null 跟随商品「最短可发货天数」
- `expirationDate` (`string (date)`): 指定到期日，纯日历日期；可空，与最低效期要求和实际发货效期独立。
- `isGift` (`int32`): 是否赠品：0 否 / 1 是
- `shortReasonCode` (`string`): 短装原因码，短装关闭动作按行回写，取仓库侧上报原值
- `lineSource` (`string`): 行来源：null 订单原生 / SHIPMENT_DISCOVERED 发货回报夹带订单外商品时补建 / WAREHOUSE_ADDED 仓库在单上加的行
- `unitPrice` (`number`): 单价（按 uomCode 计量单位计），币种见 unitPriceCurrency
- `unitPriceCurrency` (`string`): 单价币种（ISO 4217）
- `weight` (`number`): 行重量，与 weightUom 配对
- `weightUom` (`string`): 行重量单位：KG / LB
- `referenceNo` (`string`): 行级外部参考号
- `lotNo` (`string`): 批次号
- `shippedSnList` (`string[]`): 实发序列号（仓库按订单的发货序列号记录），没回报过为 null
- `remark` (`string`): 行备注
- `secondaryQty` (`int32`): 第二计量单位数量（纯透传展示轴）
- `secondaryUomCode` (`string`): 第二计量单位编码，与 secondaryQty 配对
- `supplierCode` (`string`): 行级供应商编码；挂了 supplierId 时即供应商主数据编码
- `supplierId` (`string (int64)`): 行级供应商主数据 id；为空表示这行只有自由文本
- `ownerCode` (`string`): 行级物权归属方编码（货主）；挂了 ownerId 时即货主主数据编码
- `ownerId` (`string (int64)`): 行级货主主数据 id；为空表示这行只有自由文本
- `actualTitleId` (`string`): 仓库实际发货所属货主的 title 组织号，来自发货回报；与 ownerId 不一致时说明仓库发的不是指定货主的货
- `externalOwnerCode` (`string`): 行级货主在仓库侧的外部编码（导入原值 / 快照带回 / 派单回写，末次交换为准）；ownerId 为空即这行没认出 OMS 货主
- `externalOwnerName` (`string`): 行级货主在仓库侧的外部名称，与 externalOwnerCode 成对（派单回写映射展示标签），无标签来源为 null
- `ownerRuleId` (`string (int64)`): 行货主由零售商货主规则定出时的规则 id；不是规则定的为 null
- `ownerRuleScope` (`string`): 定出行货主的规则范围：ALL_PRODUCTS 全部商品 / SELECTED_PRODUCTS 指定商品；不是规则定的为 null
- `substitutedFromVariantId` (`string (int64)`): 原商品变体 id：这行发的不是原来要的商品时有值（自动分仓用替代商品补，或仓库换了商品）；原来的行没挂 OMS 商品时为 null
- `substitutedFromSku` (`string`): 原商品 SKU；没换过商品的行为 null
- `substitutedFromQty` (`int32`): 本行折合的原商品数量；没换过商品的行为 null
- `substitutionRatio` (`int32`): 自动分仓用替代商品补时的倍率：1 个原商品单位 = N 个本行单位；没换过商品的行、仓库换了商品的行（1 换 1）为 null
- `externalSupplierCode` (`string`): 行级供应商在仓库侧的外部编码（导入原值 / 快照带回 / 派单回写，末次交换为准）；supplierId 为空即这行没认出 OMS 供应商
- `externalSupplierName` (`string`): 行级供应商在仓库侧的外部名称，与 externalSupplierCode 成对（派单回写映射展示标签），无标签来源为 null
- `palletQty` (`int32`): 行级计划托盘数
- `adjustedPalletQty` (`int32`): 调整后托盘数
- `palletLength` (`number`): 托盘长度，与 dimensionUom 配对
- `palletWidth` (`number`): 托盘宽度
- `palletHeight` (`number`): 托盘高度
- `dimensionUom` (`string`): 托盘尺寸单位：CM / IN
- `palletWeight` (`number`): 单托重量，与 palletWeightUom 配对
- `palletWeightUom` (`string`): 托盘重量单位：KG / LB
- `insuranceAmount` (`number`): 行级保险申报金额，与 insuranceCurrency 配对
- `insuranceCurrency` (`string`): 保险金额币种（ISO 4217）
- `buyerItemId` (`string`): 买家侧商品编码
- `bundleSpecId` (`string`): 原始套装商品规格标识
- `kitParentId` (`string`): 组合商品父项标识
- `customsDescription` (`string`): 报关品名
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 最后更新时间

#### `OutboundOrderPluginSyncResponse`
出库单手动同步仓库状态响应。 状态推进由插件经 INBOUND 状态事件链路完成，本响应仅供前端提示用户本次拉取看到了什么。
- `status` (`string`): 仓库侧原始状态（如 COMMITTED）。
- `eventType` (`string`): 映射出的 OMS 标准作业事件（如 ALLOCATED；null = 该状态仅记原始台账，不推进状态轴）。
- `reasonCode` (`string`): 异常 / 拒绝原因码（可空）。
- `lineCount` (`int32`): 本次上报携带的行级数量明细条数（无行级回查时为 null）。
- `reportedCount` (`int32`): 本次经状态事件链路上报的事件条数（含历史流转补齐；可空 = 旧插件未返回）。
- `shipmentReportedCount` (`int32`): 本次经发货回写链路实际新落库的发货记录条数（可空 = 旧插件未返回）。
- `workReverted` (`boolean`): 本次同步是否触发了作业轴受控回退（true 时前端警示用户核实仓库实况）。
- `workRevertedFrom` (`string`): 回退前作业态（枚举 name，如 PICKED；未回退为 null）。
- `workRevertedTo` (`string`): 回退后作业态（枚举 name，如 ACCEPTED；未回退为 null）。

#### `OutboundOrderResponse`
出库单响应。 列表视图时 lines 为 null，详情视图时携带完整 lines。
- `id` (`string (int64)`)
- `orderNo` (`string`): 出库单号，格式 OB-yyyyMMdd-NNNNN
- `externalOrderNo` (`string`)
- `sourceInstallationId` (`string (int64)`)
- `version` (`int32`)
- `type` (`string`): 出库类型：SALES 销售出库 / TRANSFER 调拨出库 / PURCHASE_RETURN 采购退货出库 / OTHER 其他出库；仓库直建的单另有 TITLE_TRANSFER 所有权转移 / TRANSLOAD 转运 / DIRECT_SHIP_TO_FACILITY 直送仓库，以及仓库订单类型规整成的大写下划线代码
- `status` (`string`): 主状态：PENDING / DISPATCHED / PARTIALLY_SHIPPED / SHIPPED / COMPLETED / ON_HOLD / CANCEL_REQUESTED / CANCELLED / CLOSED_SHORT / REJECTED / FAILED
- `workStatus` (`string`): 作业进度轴：NONE / ACCEPTED / ALLOCATED / PARTIALLY_ALLOCATED / SHORT_ALLOCATED / PICKING / PICKED / PACKING / PACKED / READY_TO_SHIP
- `fulfillmentOrderId` (`string (int64)`)
- `fulfillmentOrderNo` (`string`): 来源履约单号，例：FO-20260519-00001
- `salesOrderId` (`string (int64)`)
- `salesOrderNo` (`string`): 关联销售订单号，例：SO-20260519-00001
- `salesOrderArchived` (`boolean`)
- `salesOrderRemoved` (`boolean`): 来源销售单已删除：只显示单号，不能跳转
- `externalSalesOrderCode` (`string`): 上游销售单号（如 Shopify 订单名 #1001）：销售出库取自销售订单，导入单是外部系统单号，手工出库由页面填写； 无来源单号为 null。区别于 `salesOrderNo`（OMS 销售订单号）与 `externalCode`（下游仓库侧出库单号）。
- `currency` (`string`): 单据币种（ISO 4217，如 USD），销售来源建单时快照自销售订单；无金额上下文的单为 null
- `sourceDocType` (`string`): 来源单据类型：FULFILLMENT_ORDER 履约单 / TRANSFER_ORDER 调拨单 / PURCHASE_RETURN_ORDER 采购退货单 / WMS_DIRECT 履约系统直建 / MANUAL 手工
- `sourceDocNo` (`string`): 来源单据号
- `sourceDocId` (`string (int64)`)
- `locationId` (`string (int64)`)
- `locationName` (`string`): 发货仓库名称快照
- `locationCode` (`string`): 发货仓库 OMS 编码快照
- `locationExternalCode` (`string`): 发货仓库在仓库系统侧的编码快照
- `locationTimeZone` (`string`): 发货仓库时区（IANA 名，仓库主数据）；实际发货日按它取仓库当地日期，未配为 null。
- `pluginInstallationId` (`string (int64)`)
- `installationCode` (`string`): 下发插件的安装实例编码。详情接口填充，列表为 null；前端按插件 manifest 做能力判定用。
- `externalCode` (`string`): 外部系统（WMS）的出库单号，插件接单后回写
- `externalId` (`string`): 外部系统（WMS）的出库单内部 ID，插件接单后回写
- `shipMethod` (`string`): 运输方式：SP 小包裹 / LTL 零担 / TL 整车 / WILL_CALL 自提
- `deliveryService` (`string`): 配送服务渠道原文快照，归一结果见 omsDeliveryServiceId
- `omsDeliveryServiceId` (`string (int64)`): 归一后的 OMS 配送服务档位 id（建单入站归一落列），未命中为 null。
- `omsDeliveryServiceCode` (`string`): 档位业务编码（如 ECONOMY），仅详情接口反查填充，列表为 null。
- `omsDeliveryServiceNameZh` (`string`): 档位中文名，仅详情接口反查填充，列表为 null。
- `omsDeliveryServiceNameEn` (`string`): 档位英文名，仅详情接口反查填充，列表为 null。
- `externalDeliveryServiceCode` (`string`): 配送服务在仓库侧的外部值（派单出站映射结果），未派单为 null。
- `freightTerm` (`string`): 运费条款：PPD 预付 / COL 到付 / THREE_RD 第三方付
- `shippingAccountNo` (`string`): 第三方承运账号，freightTerm = THREE_RD 时下发给承运商记账
- `signatureType` (`string`): 签收类型：NONE 无需签名 / SIGNATURE 需签名 / ADULT_SIGNATURE 成人签名
- `purchaseOrderNo` (`string`): 客户采购单号
- `carrierCode` (`string`): 仓库回报的实际发货承运商编码；预派承运商见 omsCarrier*
- `carrierName` (`string`): 仓库回报的实际发货承运商名称；预派承运商见 omsCarrier*
- `carrierScac` (`string`): 承运商 SCAC 编码
- `omsCarrierId` (`string (int64)`): 预派的 OMS 主承运商 id，未预派为 null。
- `omsCarrierCode` (`string`): OMS 承运商编码，仅详情接口反查填充，列表为 null。
- `omsCarrierNameZh` (`string`): OMS 承运商中文名，仅详情接口反查填充，列表为 null。
- `omsCarrierNameEn` (`string`): OMS 承运商英文名，仅详情接口反查填充，列表为 null。
- `externalCarrierCode` (`string`): 承运商在仓库侧的外部编码（派单出站映射结果），未派单或无预派承运商为 null。
- `externalCarrierName` (`string`): 承运商在仓库侧的外部名称，与 externalCarrierCode 成对（映射展示标签），未配为 null。
- `dispatchWarning` (`string`): 下发降级提示：本次派单成功、但插件有补全动作没办成（拉不到仓库的运输规则 / 承运商建不出档案 / 商品单位与仓库主数据对不上）。多条以「; 」拼接，一切正常为 null。
- `trackingNumber` (`string`): 物流单号，仓库回报后回写
- `trackingNumbers` (`string[]`): 该单去重后的整票运单号集合（列表批量回填；包裹级子单号不计入）。
- `shipFromName` (`string`): 发货方名称
- `shipFromPhone` (`string`): 发货方电话
- `shipFromCountry` (`string`): 发货方国家
- `shipFromProvince` (`string`): 发货方省 / 州
- `shipFromCity` (`string`): 发货方城市
- `shipFromStreet` (`string`): 发货方街道地址
- `shipFromPostalCode` (`string`): 发货方邮编
- `shipToName` (`string`): 收货方名称
- `shipToPhone` (`string`): 收货方电话
- `shipToCountry` (`string`): 收货方国家
- `shipToProvince` (`string`): 收货方省 / 州
- `shipToCity` (`string`): 收货方城市
- `shipToDistrict` (`string`): 收货方区 / 县
- `shipToStreet` (`string`): 收货方街道地址
- `shipToStreet2` (`string`): 收货街道第二行（公寓号 / 套房号等）
- `shipToPostalCode` (`string`): 收货方邮编
- `shipToCompany` (`string`): 收货方公司名
- `shipToEmail` (`string`): 收货方邮箱，承运商派送通知用
- `shipToStoreNo` (`string`): 收货方门店号 / DUNS 编码，零售商路由用
- `shipToHome` (`int32`): 是否宅配收货：1 是 / 0 否 / null 未声明
- `billToHome` (`int32`): 账单地址是否住宅：1 是 / 0 否 / null 未声明
- `billToAddress` (`map<string, object>`): 收票方地址快照，快照自销售订单 BILL_TO 地址
- `soldToAddress` (`map<string, object>`): 购买方地址快照，快照自销售订单 SOLD_TO 地址
- `priority` (`string`): 优先级：NORMAL / HIGH / URGENT
- `isRush` (`int32`): 是否加急：0 否 / 1 是
- `allowPartialShipment` (`int32`): 是否允许部分发货：0 否 / 1 是
- `pickNote` (`string`): 拣货备注
- `packNote` (`string`): 打包备注
- `shipNotBefore` (`string (date-time)`): 最早发运时间（UTC），早于该时间不得发货
- `shipNoLater` (`string (date-time)`): 最晚发运时间（UTC），SLA 锚点，超过即逾期
- `requestedDeliveryAt` (`string (date-time)`): 要求送达时间（UTC，即 MABD）
- `allocatedAt` (`string (date-time)`): 库存分配完成时间（UTC）
- `pickedAt` (`string (date-time)`): 拣货完成时间（UTC）
- `packedAt` (`string (date-time)`): 包装完成时间（UTC）
- `expectedShipAt` (`string (date-time)`): 预计发货时间（UTC），OMS 侧预估
- `actualShipAt` (`string (date-time)`): 实际发货时间（UTC），仓库回报后回写
- `deliveredAt` (`string (date-time)`): 签收时间（UTC），仓库回报后回写
- `rejectedCode` (`string`): 拒单原因码（机器可读），仓库业务拒单时透传
- `rejectedReason` (`string`): 拒单原因明文（人读描述）
- `prevStatus` (`string`): 旁路态回退记忆：进入 ON_HOLD / CANCEL_REQUESTED 前的主状态，恢复或撤单被拒时回退用
- `heldAt` (`string (date-time)`): 挂起时间（UTC），保留最近一次挂起时间
- `holdReason` (`string`): 挂起原因
- `holdType` (`string`): 挂起类型：AWAITING_LABEL 等待面单（面单规则要求先拿渠道面单，拿到后自动下发）/ MANUAL 人工挂起；未挂起为空
- `previousHoldType` (`string`): 等面单期间被人工挂起时记住的原挂起类型（AWAITING_LABEL），恢复后回到等面单；其余为空
- `labelMethod` (`string`): 面单方式：WAREHOUSE 仓库出面单 / CHANNEL 渠道面单 / LOGISTICS OMS 物流购买 / MANUAL 手动；没经面单规则求值的为空，按仓库出面单
- `labelMethodRuleName` (`string`): 命中的面单规则名称（建单时的快照），没有命中为空
- `cancelRequestedAt` (`string (date-time)`): 异步撤单受理时间（UTC），主状态进入 CANCEL_REQUESTED 时写入
- `closeReason` (`string`): 关闭原因，短装关闭时写入
- `cancelReason` (`string`): 取消原因（运营取消出库单时填写的自由文本）
- `orderSource` (`string`): 订单创建来源：MANUAL 人工录入 / API 接口创建 / EDI 电子数据交换；系统派发单为空
- `shipmentType` (`string`): 履约模式：REGULAR 常规仓库发货 / DROP_SHIP 直发（供应商代发）
- `orderSubType` (`string`): 订单子类型，业务细分分类（自由文本）
- `externalOrderType` (`string`): 仓库订单类型原文，仓库报什么存什么，只做展示，例：RG、Regular Order；仓库没回报过的单为空
- `referenceNo` (`string`): 外部参考号，跨系统对账锚点
- `retailerId` (`string (int64)`): 零售商主数据 id，为空表示未接主数据、retailerCode 是透传原文。
- `retailerCode` (`string`): 零售商编码（挂了 retailerId 时是其编码快照，未挂时是无绑定渠道透传的原文）。
- `retailerName` (`string`): OMS 零售商名称，仅详情接口反查填充；透传原文场景与列表为 null。
- `retailerTimeZone` (`string`): 零售商时区（IANA 名，零售商主数据），仅详情接口填充；发货窗按它取当地日期，未配为 null。
- `externalRetailerCode` (`string`): 零售商在仓库侧的外部编码（派单出站映射结果或直建单快照回填），未派单为 null。
- `externalRetailerName` (`string`): 零售商在仓库侧的外部名称，与 externalRetailerCode 成对（映射展示标签），未配为 null。
- `batchNo` (`string`): 拣货波次 / 批次号
- `bolNo` (`string`): 提单号（Bill of Lading），承运交接凭证
- `masterBolNo` (`string`): 主提单号（Master BOL），整合多个提单的总运输凭证
- `proNo` (`string`): PRO 号，承运商渐进式运输跟踪号，LTL 零担常用
- `loadNo` (`string`): 装载号，整车 / 拼车的车次装载标识
- `masterTrackingNo` (`string`): 主运单号，一票多件的总跟踪号，与 trackingNumber 子件号配合
- `labelCode` (`string`): 标签 / 路由规范代码，承运商或零售商指定的贴标 / 路由规则
- `isInternational` (`int32`): 是否国际运输：0 否 / 1 是
- `exceptionReason` (`string`): 异常原因明文（人读描述），exceptionFlag = 1 时有值
- `freightCost` (`number`): 运费金额
- `exceptionType` (`string`): 异常类型：REJECTED 拒单 / FAILED 下发失败 / WMS_EXCEPTION 作业异常，用于区分异常来源与文案
- `exceptionCode` (`string`): 异常技术码（如 UPSTREAM_ERROR / WMS_REJECTED），用于映射用户可读短语与筛选
- `exceptionFlag` (`int32`): 是否有未清除的异常：0 否 / 1 是
- `exceptionAt` (`string (date-time)`): 最近一次异常发生时间（UTC）
- `appointmentAt` (`string (date-time)`): 仓库提货预约时间（UTC）：仓库与承运商约定的到仓提货时间，不是与收货方约定的送货预约
- `yardArrivalAt` (`string (date-time)`): 车辆到场时间（UTC），运输车辆进入仓库堆场的实际时刻
- `orderedAt` (`string (date-time)`): 下单时间（UTC），订单在来源系统的创建时间
- `scheduledShipAt` (`string (date-time)`): 计划发运时间（UTC），仓库侧排程的预计发货日期
- `cancelledAt` (`string (date-time)`): 取消时间（UTC），订单被取消的实际时刻
- `buyerDataPurgedAt` (`string (date-time)`): 按渠道要求清除收货人信息的时刻（UTC）；未清除为空
- `notes` (`map<string, object>`): 备注集合，键：order 业务备注 / cancellation 取消备注 / system 系统生成备注
- `customFields` (`map<string, object>`): 客户自定义字段，来源单据扩展属性键值对
- `remark` (`string`): 备注
- `mergeMasterFlag` (`int32`): 是否合并主单：0 否 / 1 是
- `mergedIntoId` (`string (int64)`): 原单专用：并入的主单 id
- `mergedIntoOrderNo` (`string`): 并入主单单号（详情反查填充，列表为 null）
- `mergedIntoExternalCode` (`string`): 并入主单的仓库侧出库单号 DN（详情反查填充，主单未下发或列表为 null）
- `mergeHoldUntilAt` (`string (date-time)`): 合并等待池放行时间（UTC）；空 = 不在池
- `mergeSourceCount` (`int32`): 主单来源单数（主单时非空；列表批量回填）
- `mergeSources` (`OutboundOrderResponse.MergeSourceResponse[]`): 主单来源单摘要（详情且主单时非空，列表为 null）
- `activeReassignmentId` (`string (int64)`): 进行中的换仓单 id；无进行中换仓为空
- `reassignTargetLocationId` (`string (int64)`): 换仓目标仓 id；无进行中换仓为空
- `reassignTargetLocationName` (`string`): 换仓目标仓名（详情反查填充，列表为 null）
- `containsBattery` (`int32`): 是否含电池：0 否 / 1 是（双源并集，来源见 containsBatterySource）
- `containsHazmat` (`int32`): 是否含危险品：0 否 / 1 是
- `containsOversizeItem` (`int32`): 是否含超规商品：0 否 / 1 是
- `requiresDangerousGoodsLabel` (`int32`): 是否要求打印危险品标签：0 否 / 1 是
- `containsBatterySource` (`string`): 含电池标记来源：CHANNEL 渠道声明 / CATALOG 按商品资料派生 / BOTH 两者
- `containsHazmatSource` (`string`): 含危险品标记来源：CHANNEL / CATALOG / BOTH
- `containsOversizeItemSource` (`string`): 超规标记来源：CHANNEL / CATALOG / BOTH
- `fraudRecommendation` (`string`): 风控结论：ACCEPT / CANCEL / INVESTIGATE / NONE
- `fraudAssessments` (`map<string, object>[]`): 风控评估明细：riskLevel + provider + facts（description + sentiment）
- `incoterm` (`string`): 国际贸易术语（ISO Incoterms 编码）
- `totalWeight` (`number`): 整单总重量，与 weightUom 配对
- `weightUom` (`string`): 总重量单位：KG / LB
- `totalVolume` (`number`): 整单总体积，与 volumeUom 配对
- `volumeUom` (`string`): 总体积单位：CBM / CBF
- `totalPallets` (`int32`): 整单托盘数
- `totalCartons` (`int32`): 整单箱数
- `requirePackingList` (`int32`): 是否要求打印装箱单：0 否 / 1 是
- `labelNote` (`string`): 面单附加备注
- `giftMessage` (`string`): 礼品留言
- `shippingInstructions` (`string`): 发运作业指令
- `deliveryInstructions` (`string`): 送货指令
- `loadingNote` (`string`): 装车备注
- `dcCode` (`string`): 零售商配送中心编码
- `retailerAuthorizationNo` (`string`): 零售商授权号
- `promoCode` (`string`): 促销代码
- `deptCode` (`string`): 部门编码
- `typeCode` (`string`): 外部订单类型编码
- `storeAddress` (`map<string, object>`): 门店地址快照（O2O），键名与 billToAddress 一致
- `originalCarrier` (`string`): 外部平台原始承运商原文
- `externalUniqueKey` (`string`): 来源系统业务唯一键
- `businessType` (`string`): 业务类型：B2C / B2B，非销售来源为空
- `channelOrderSource` (`string`): 渠道订单来源原文，例：shopify_draft_order
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 最后更新时间
- `archivedAt` (`string (date-time)`): 归档时刻（UTC），未归档为 null；已归档单据只读，只能再逻辑删除
- `warehouseCancelUnconfirmed` (`boolean`): 业务端详情：已取消但没有仓库撤单凭证，确认归档或删除前须提示先到仓库核实
- `lines` (`OutboundOrderLineResponse[]`): 出库单行项，详情视图非空，列表视图为 null
- `unattributedShippedSns` (`OutboundOrderResponse.UnattributedShippedSns[]`): 归不了行的实发序列号，按仓库商品分组（仓库只记到商品和托盘/箱，同一商品分在几行又同在一个托盘或箱里时 分不清是哪一行）；仅详情视图，没有为 null
- `supportedActions` (`OutboundOrderResponse.ActionAvailabilityResponse[]`): 全部动作的可用性清单（动作码 + enabled + 不可用原因码），详情视图非空
- `lineRevisionPending` (`boolean`): 是否存在待应用的行修改稿（配合 CANCEL_REQUESTED 状态即「修改重下中」徽章），详情视图返回
- `warehouseDisconnectReason` (`string`): OMS 联系不上仓库处理这张单的原因（列表与详情都给）：WAREHOUSE_DETACHED 单据所在的仓库已脱离（来源插件已卸载 / 清单里没有了）；DISPATCH_CONNECTION_GONE 仓库已恢复但下发这张单的连接已卸载、新连接还没认领。 联系得上或单据已结束为 null。断开期间 OMS 不再跟仓库同步这张单，只能本地取消或换仓
- `warehouseDetachedReason` (`string`): 仓库已脱离的具体原因（仅 warehouseDisconnectReason=WAREHOUSE_DETACHED 时有值）：UNINSTALLED 来源插件已卸载 / ABSENT_FROM_SOURCE 插件上报的仓库清单里没有它了。两种情况恢复办法不同，页面据此写明出口；列表与详情都给
- `warehouseAbsenceEligibleAt` (`string (date-time)`): 仓库在不在还需核实的单：从该时刻（UTC）起仓库回「查无此单」系统即认定无单，可直接重新下发或换仓； 本地已能判定有无单、已终态或无异常时刻时为 null

#### `OutboundOrderResponse.ActionAvailabilityResponse`
单个动作的可用性：前端按 action 码定位按钮，disabledReasonCode 走 i18n 出置灰引导文案。
- `action` (`string`): 动作码（RETRY_DISPATCH / CANCEL / HOLD / RESUME / REVISE_LINES 等）
- `enabled` (`boolean`): 当前单据是否可执行
- `disabledReasonCode` (`string`): 不可用的首要原因码（enabled=true 时为 null）

#### `OutboundOrderResponse.MergeSourceResponse`
主单来源单摘要（原单号 + 各自销售订单 / 履约单链接锚点）。
- `id` (`string (int64)`)
- `orderNo` (`string`): 原单出库单号
- `externalCode` (`string`): 原单仓库侧出库单号 DN；未下发为 null
- `salesOrderId` (`string (int64)`)
- `salesOrderNo` (`string`): 原单关联销售订单号
- `externalSalesOrderCode` (`string`): 原单的上游销售单号；无来源单号为 null
- `fulfillmentOrderId` (`string (int64)`)
- `fulfillmentOrderNo` (`string`): 原单关联履约单号

#### `OutboundOrderResponse.UnattributedShippedSns`
一个仓库商品下归不了行的实发序列号。
- `externalItemId` (`string`): 仓库商品档案号，例：ITEM-10238741
- `sku` (`string`): 本单这个仓库商品第一行的 SKU，对不上为空
- `productName` (`string`): 商品名，对不上为空
- `snList` (`string[]`): 序列号，例：["SN0001","SN0002"]

#### `OutboundOrderStatusEventResponse`
出库单状态事件响应对象。
- `id` (`string`): 状态事件记录 id（雪花 ID，字符串传输）
- `externalOrderNo` (`string`): WMS 外部单号
- `crmCustomerCode` (`string`): CRM 客户编码
- `status` (`string`): WMS 原始状态原话（raw），例 OPEN / PICKING / SHIPPED
- `eventType` (`string`): 标准作业事件（OutboundStandardEventEnum 取值），空表示纯 raw 台账
- `reasonCode` (`string`): 异常 / 短装 / 挂起原因码
- `reason` (`string`): 原因描述
- `reasonMissing` (`boolean`): 仓库改了 OMS 下发单的行但没有原因，此时为 true；其他记录为 null
- `source` (`string`): 事件来源：PLUGIN 插件上报 / OMS 本端动作
- `creator` (`string`): 操作人（框架审计 creator，用户 id；插件上报行为系统身份或空）
- `creatorName` (`string`): 操作人姓名：creator 是真人用户 id 时反查 IAM 得到，反查不到为 null（前端回落「手工」）
- `creatorEmail` (`string`): 操作人邮箱：与 creatorName 同源，前端挂 hover 提示区分重名；反查不到为 null
- `warehouseOperator` (`string`): 仓库里的操作人：只有仓库改行记录有，例 wise；客户在仓库的客户门户里改的是 Client Portal；仓库没给为 null
- `linesPayload` (`map<string, object>[]`): 行级明细（omsLineId / quantity），空表示事件不携带行明细
- `changedFields` (`map<string, object>[]`): 变更字段明细（field / old / new），内容更新、行修订事件携带，时间线展示字段级变更
- `occurredAt` (`string (date-time)`): 事件实际发生时间（UTC）
- `createTime` (`string (date-time)`): 记录创建时间

#### `OutboundOrderTabCountsResponse`
出库单列表页签计数
- `total` (`int64 (number | string)`): 出库单列表页签计数
- `exceptionCount` (`int64 (number | string)`): 有未清异常（exception_flag=1）的单数，供「待处理」页签
- `byStatus` (`map<string, int64 (number | string)>`): 各状态的单数；某状态一条单都没有时不出现在这里，取值方自行兜 0

#### `OutboundResumeResult`
解除挂起的实际结果，仓库恢复与后续状态同步分别表达。
- `status` (`string`): CONFIRMED 已完成；REJECTED 明确拒绝；UNSUPPORTED 不支持；UNKNOWN 结果不明； WRITEBACK_PENDING 本地写回尚未完成，确认来源单独表示；STATE_CHANGED 当前事实已变化
- `code` (`string`): 可选业务原因码或插件失败码，不是 HTTP 状态码；已完成时只有恢复回到等面单给 AWAITING_LABEL
- `reason` (`string`): 可公开的失败说明
- `confirmationSource` (`string`): WAREHOUSE 仓库确认；LOCAL 无仓库单的本地恢复；OPERATOR 人工核实；未确认时为空
- `refreshStatus` (`string`): NOT_REQUIRED 未执行或无需同步；SUCCEEDED 同步成功；FAILED 同步失败

#### `OutboundShipmentLineResponse`
发货明细响应对象。
- `customFields` (`map<string, object>`): 本条发货商品行的动态字段。
- `id` (`string`): 发货明细行 id（雪花 ID，字符串传输）
- `outboundShipmentId` (`string`): 所属发货通知 id（雪花 ID，字符串传输）
- `outboundOrderNo` (`string`): 出库单号，冗余自发货通知主表，例：OB-20260506-00001
- `salesOrderNo` (`string`): 销售主单号，冗余自发货通知主表，例：SO-20260506-00001
- `lineNo` (`string`): 仓库回报的消息行号
- `poLineNo` (`string`): 采购单行号，关联原始 PO
- `itemId` (`string`): 仓库侧商品编码，例：ITEM-10000936
- `itemName` (`string`): 商品名称
- `uomCode` (`string`): 计量单位编码（Code，仓库回报原样落库），例：EA1.0 / CS6.0
- `uomName` (`string`): 计量单位展示名（Name，仅显示）
- `upc` (`string`): 商品条码（UPC）
- `orderQty` (`int32`): 订单数量（按 uomCode 计量）
- `shippedQty` (`int32`): 实际发货数量（按 uomCode 计量）
- `differenceQty` (`int32`): 差异数量 = 订单数量 − 实际发货数量，正数短发 / 负数超发 / 0 完全匹配
- `shippedBaseQty` (`number`): 基础单位实发量（仓库报的，没报由 OMS 折算），折不出或旧凭证为空。例：24（发 2 箱、每箱 12 件）
- `baseUom` (`string`): shippedBaseQty 的单位名，例：EA

#### `OutboundShipmentPackageResponse`
发货包裹响应对象（托盘 / 箱嵌套树节点）。
- `id` (`string`): 包裹 id（雪花 ID，字符串传输）
- `parentPackageId` (`string`): 父包裹 id，顶层容器为 null
- `type` (`string`): 容器类型：PALLET 托盘 / CARTON 箱
- `packageNo` (`string`): 仓库容器号，例：CLP-9011250 / CTN-0001
- `packageLp` (`string`): 容器 License Plate 编码
- `sscc` (`string`): 包装 SSCC，保留前导零及仓库可能随附的 00 应用标识符。
- `trackingNumber` (`string`): 包裹级运单号（B2C 一箱一单场景）；整票运单号在发货通知主表
- `weight` (`number`): 容器重量，与 weightUom 配对
- `weightUom` (`string`): 重量单位，例：LBS / KG
- `length` (`number`): 容器长度，与 dimensionUom 配对
- `width` (`number`): 容器宽度，与 dimensionUom 配对
- `height` (`number`): 容器高度，与 dimensionUom 配对
- `dimensionUom` (`string`): 尺寸单位，例：IN / CM
- `palletType` (`string`): 托盘类型，保留仓库原值。
- `stack` (`int32`): 堆码层数。
- `cartonQty` (`int32`): 托盘声明箱数，缺失且有实际子箱时按子箱数派生。
- `volume` (`number`): 包装体积，与 volumeUom 配对。
- `volumeUom` (`string`): 包装体积单位。
- `origin` (`string`): 包裹来源：WMS 仓库回报 / MANUAL 人工补录
- `itemLines` (`OutboundShipmentPackageResponse.ItemLine[]`): 本容器直挂的货物明细
- `children` (`OutboundShipmentPackageResponse[]`): 嵌套子容器

#### `OutboundShipmentPackageResponse.ItemLine`
包裹明细行。
- `customFields` (`map<string, object>`): 本条装箱明细的动态字段。
- `id` (`string`): 包裹明细行 id（雪花 ID，字符串传输）
- `lineNo` (`string`): 仓库回报的消息行号
- `poLineNo` (`string`): 采购单行号
- `itemId` (`string`): 仓库侧商品编码
- `itemName` (`string`): 商品名称
- `uomCode` (`string`): 计量单位编码（Code，权威）
- `uomName` (`string`): 计量单位展示名（Name，仅显示）
- `goodsType` (`string`): 货物品质：GOOD 正品 / DAMAGE 残品
- `shippedQty` (`int32`): 实际发货数量（按 uomCode 计量）
- `titleId` (`string`): 仓库侧物权归属标识（Title ID）
- `lotNo` (`string`): 实发批次号
- `expirationDate` (`string (date)`): 实发批次的过期日期（仓库没给为空）
- `snList` (`string[]`): 序列号列表

#### `OutboundShipmentResponse`
发货通知响应对象（含明细行）。
- `customFields` (`map<string, object>`): 发货表头动态字段，保留来源键名和值。
- `id` (`string`): 发货通知 id（雪花 ID，字符串传输）
- `outboundOrderNo` (`string`): 出库单号，例：OB-20260506-00001
- `salesOrderNo` (`string`): 销售主单号，通过出库单反查冗余，例：SO-20260506-00001
- `externalShipmentId` (`string`): 仓库侧发货单 id，同一出库单分批发货时每次不同，例：DN-1610764-1
- `externalOrderId` (`string`): 仓库侧出库单 id，例：DN-1610764
- `referenceNo` (`string`): 建单时传给仓库的参考号，出库单 id 缺失时用于反查出库单
- `customerCode` (`string`): 仓库侧客户编码，例：FLAANT0001
- `facilityCode` (`string`): 仓库侧仓库编码
- `carrierName` (`string`): 仓库回报的承运商名称原码；归一结果见 omsCarrier*
- `carrierScac` (`string`): 承运商 SCAC 编码（Standard Carrier Alpha Code），例：FEDG
- `omsCarrierCode` (`string`): OMS 承运商编码，仅出库单详情接口反查填充
- `omsCarrierNameZh` (`string`): OMS 承运商中文名，仅出库单详情接口反查填充
- `omsCarrierNameEn` (`string`): OMS 承运商英文名，仅出库单详情接口反查填充
- `shipMethod` (`string`): 运输方式，例：LTL 零担 / PARCEL 小包裹 / TL 整车
- `freightTerm` (`string`): 运费条款，例：PP 预付 / CC 到付
- `trackingNumber` (`string`): 整票运单号：一次发货回报一票；包裹级子单号在 packages[].trackingNumber
- `proNo` (`string`): LTL 运单号；仓库未回报时会用整票运单号替补
- `bolNo` (`string`): 提单号（Bill of Lading）
- `masterBolNo` (`string`): 主提单号
- `equipmentNo` (`string`) 集装箱号或装载设备号
- `sealNo` (`string`) 封条原串，可含多个封条
- `equipmentDescriptionCode` (`string`) 设备描述码
- `containerType` (`string`) 箱型
- `bookingNo` (`string`) 订舱号
- `eta` (`string (date-time)`) 预计到达时间（UTC）
- `etd` (`string (date-time)`) 预计离港时间（UTC）
- `packingCode` (`string`) 包装码
- `transportTerms` (`string`) 运输条款
- `transportationMethod` (`string`) 运输方式
- `tradeMode` (`string`) 贸易模式
- `customsInformation` (`ShipmentOceanInfo.CustomsInformation`) 本票清关信息
- `loadNo` (`string`): 装载批次号
- `externalLoadId` (`string`): 仓库侧装载单 ID（发货票所在的车），例：LOAD-17；小包与仓库未给装载单的为空
- `loadId` (`string (int64)`): 所属装载单主键，按车发运的批次才有
- `orderType` (`string`): 仓库侧订单类型，例：RG 常规 / TR 调拨 / RT 退货
- `subOrderType` (`string`): 仓库侧子订单类型
- `totalQty` (`int32`): 商品实发总量，与 totalQtyUomCode 配对
- `totalQtyUomCode` (`string`): 商品实发单位，例：EA
- `totalWeight` (`number`): 总重量，与 totalWeightUom 配对
- `totalWeightUom` (`string`): 总重量单位，例：pound / KG
- `totalCartonQty` (`int32`): 总纸箱数量
- `packageQty` (`int32`): 仓库声明的包装数量，与商品实发量分开。
- `packageQtyUom` (`string`): 包装单位，例如 PLT、CTN。
- `shippedAt` (`string (date-time)`): 实际发货时间（UTC）
- `shipNoticeNo` (`string`): 发货通知单号（出库单号 + -S + 序号）；不挂零售商的出库单为空
- `origin` (`string`): 批次来源：WMS 仓库回报 / MANUAL 运营人工补录或修正（人工维护过的票，仓库再回报同一票号不覆盖）
- `lines` (`OutboundShipmentLineResponse[]`): 发货明细行
- `packages` (`OutboundShipmentPackageResponse[]`): 包裹装箱明细（托盘 / 箱嵌套树）

#### `RecordManualPalletsRequest`
人工补录托盘请求：给发货批次补上托盘层并把箱归入托盘，不改实发量
- `pallets*` (`RecordManualPalletsRequest.Pallet[]`): 补录的托盘

#### `RecordManualPalletsRequest.Pallet`
补录的托盘
- `sscc*` (`string`): 托盘 SSCC-18 序列货运包装箱代码：18 位或 00 开头的 20 位，校验位不对拒收
- `packageNo` (`string`): 托盘容器号；不填则用 SSCC
- `cartonIds*` (`string[]`): 归入本托盘的箱（发货包裹 ID，字符串形式的雪花 ID）

#### `RecordManualShipmentRequest`
人工补录发货凭证请求
- `shippedAt*` (`string (date-time)`): 发货时间（UTC）
- `reason*` (`string`): 理由
- `carrierCode` (`string`): 仓库侧承运商编码（从默认值原样带回，与名称、SCAC 一起认 OMS 承运商）
- `carrierName` (`string`): 承运商名称
- `carrierScac` (`string`): 承运商 SCAC
- `trackingNumber` (`string`): 整票运单号
- `shipMethod` (`string`): 运输方式
- `freightTerm` (`string`): 运费条款
- `bolNo` (`string`): 提单号
- `masterBolNo` (`string`): 主提单号
- `proNo` (`string`): PRO 号
- `equipmentNo` (`string`): 柜号 / 车厢号
- `loadId` (`string (int64)`)
- `lines*` (`ManualShipmentContentRequest.Line[]`): 各出库行本票的发货数量
- `packages` (`ManualShipmentContentRequest.Package[]`): 装箱明细：托盘与箱平铺，箱用 parentKey 指向所属托盘
- `externalShipmentId*` (`string`): 这一票的发货单号，本单内不能与已有批次同号（已有的票请改走修正）

#### `ReviseManualShipmentRequest`
人工修正发货批次请求
- `shippedAt*` (`string (date-time)`): 发货时间（UTC）
- `reason*` (`string`): 理由
- `carrierCode` (`string`): 仓库侧承运商编码（从默认值原样带回，与名称、SCAC 一起认 OMS 承运商）
- `carrierName` (`string`): 承运商名称
- `carrierScac` (`string`): 承运商 SCAC
- `trackingNumber` (`string`): 整票运单号
- `shipMethod` (`string`): 运输方式
- `freightTerm` (`string`): 运费条款
- `bolNo` (`string`): 提单号
- `masterBolNo` (`string`): 主提单号
- `proNo` (`string`): PRO 号
- `equipmentNo` (`string`): 柜号 / 车厢号
- `loadId` (`string (int64)`)
- `lines*` (`ManualShipmentContentRequest.Line[]`): 各出库行本票的发货数量
- `packages` (`ManualShipmentContentRequest.Package[]`): 装箱明细：托盘与箱平铺，箱用 parentKey 指向所属托盘

#### `ReviseOutboundOrderLinesRequest`
出库单行编辑请求（目标行清单语义）
- `lines` (`ReviseOutboundOrderLinesRequest.ExistingLine[]`): 保留的既有行清单（清单中缺席的既有行将被删除）
- `newLines` (`CreateOutboundOrderRequest.Line[]`): 新增行清单（手工行语义）
- `reason` (`string`): 修订原因（可空，落时间线与仓库撤单原因）

#### `ReviseOutboundOrderLinesRequest.ExistingLine`
保留的既有行
- `lineId*` (`string`): 出库单行 ID
- `quantity*` (`int32`): 目标数量（仓库单位；销售派单行不得超过原行量）

#### `ShipmentOceanInfo.CustomsInformation`

- `importerName` (`string`) 进口商
- `estimatedPointOfDisch` (`string (date-time)`) 预计卸货时间（UTC）
- `vesselInformation` (`ShipmentOceanInfo.VesselInformation`) 船务信息

#### `ShipmentOceanInfo.VesselInformation`

- `vesselCode` (`string`) 船舶代码
- `vesselName` (`string`) 船名
- `countryOfRegistration` (`string`) 船籍国
- `voyageNumber` (`string`) 航次
- `originalPort` (`string`) 始发港
- `entryPort` (`string`) 入境港
- `dischargePort` (`string`) 卸货港
- `loadingPort` (`string`) 装货港
- `hsCode` (`string`) 海关编码，保留前导零

#### `UpdateOutboundDispatchInfoRequest`
修改出库单下发信息请求（PUT 全量，null = 清空）
- `shipTo` (`UpdateOutboundDispatchInfoRequest.ShipTo`): 修改出库单下发信息请求（PUT 全量，null = 清空）
- `expectedShipAt` (`string (date-time)`): 预计发货时间（UTC）
- `shipNotBefore` (`string (date-time)`): 最早发运时间（UTC）
- `shipNoLater` (`string (date-time)`): 最晚发运时间（UTC，SLA 锚点）
- `requestedDeliveryAt` (`string (date-time)`): 要求送达时间（MABD，UTC）
- `shipMethod` (`string`): 格式: `SP|LTL|TL|WILL_CALL`；运输方式：SP / LTL / TL / WILL_CALL
- `priority` (`string`): 优先级：NORMAL / HIGH / URGENT
- `isRush` (`boolean`): 是否加急
- `signatureType` (`string`): 签收类型：NONE / SIGNATURE / ADULT_SIGNATURE
- `freightTerm` (`string`): 运费条款：PPD / COL / THREE_RD
- `shippingAccountNo` (`string`): 第三方承运账号（THREE_RD 付费模式用）
- `allowPartialShipment` (`boolean`): 是否允许部分发货（null 按允许处理，与建单默认一致）
- `pickNote` (`string`): 长度: [0, 512]；拣货备注（仓库作业指令）
- `packNote` (`string`): 长度: [0, 512]；打包备注（仓库作业指令）
- `remark` (`string`): 长度: [0, 512]；整单业务备注（已下发时同步 WMS orderNote）
- `deliveryService` (`string`): 长度: [0, 128]；配送服务（渠道快照原值透传，如 Ground / Express；已下发时同步 WMS deliveryService）
- `orderSubType` (`string`): 长度: [0, 64]；子订单类型（自由文本，如退货打标 RETURN）
- `isInternational` (`boolean`): 是否国际运输
- `purchaseOrderNo` (`string`): 长度: [0, 128]；客户采购单号（PO #）；仅手工出库可改，其余类型沿用现值、本字段忽略
- `externalSalesOrderCode` (`string`): 长度: [0, 128]；上游销售单号（External Sales Order #）；仅手工出库可改，其余类型沿用现值、本字段忽略
- `erpExtras` (`OutboundErpExtrasRequest`): 头级 ERP 补充字段组（PUT 全量语义，null 字段 = 清空；合规旗为声明值，保存时与商品资料派生取并集重算来源标注）
- `lines` (`UpdateOutboundDispatchInfoRequest.LineUpdate[]`): 行级 ERP 扩展字段更新（按行 id 部分更新：只更新提交的行、只替换 ERP 扩展字段组，不触碰 sku / 数量；null / 空 = 本次不改任何行）

#### `UpdateOutboundDispatchInfoRequest.LineUpdate`
行级 ERP 扩展字段更新项
- `id*` (`string (int64)`)
- `extras` (`OutboundLineExtrasRequest`): 行级 ERP 扩展字段组（整组替换，null 字段 = 清空）

#### `UpdateOutboundDispatchInfoRequest.ShipTo`
收件人信息
- `name` (`string`): 收货方名称
- `phone` (`string`): 收货方电话
- `country` (`string`): 收货方国家
- `province` (`string`): 收货方省 / 州
- `city` (`string`): 收货方城市
- `district` (`string`): 收货方区 / 县
- `street` (`string`): 收货方街道地址
- `street2` (`string`): 收货方街道地址第二行（公寓号 / 套房号等）
- `postalCode` (`string`): 收货方邮编
- `company` (`string`): 收货方公司名
- `email` (`string`): 收货方邮箱，承运商派送通知用
