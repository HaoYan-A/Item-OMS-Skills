# 入库单、换仓、同步信封与 Excel 导入

> 涵盖：入库单 CRUD/下发/撤单/收货、入库单换仓、入库回写信封、Excel 导入与入库概览。共 **34** 个端点、**34** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **Inbound 入库单换仓**（7）
  - `GET /app-api/v1/inbound-reassignments` — 换仓单分页，可按状态、批次号、原入库单筛选
  - `POST /app-api/v1/inbound-reassignments` — 发起换仓，1 到 20 张
  - `GET /app-api/v1/inbound-reassignments/{id}` — 换仓单详情
  - `POST /app-api/v1/inbound-reassignments/{id}/redirect` — 改派目标仓并接着走
  - `POST /app-api/v1/inbound-reassignments/{id}/retry` — 重试失败的换仓单
  - `POST /app-api/v1/inbound-reassignments/{id}/void` — 作废
  - `GET /app-api/v1/inbound-reassignments/tab-counts` — 换仓单各状态的张数
- **InboundDashboard 入库概览**（1）
  - `GET /app-api/v1/inbound-dashboard/overview` — 入库概览（在途 / 收货中快照 + 期间收货 + 仓库分布）
- **InboundOrder 入库单**（16）
  - `GET /app-api/v1/inbound-orders` — 分页查询入库单
  - `POST /app-api/v1/inbound-orders` — 手工创建入库单并下发仓库系统
  - `GET /app-api/v1/inbound-orders/{id}` — 入库单详情（含行项）
  - `PUT /app-api/v1/inbound-orders/{id}` — 修改手工入库单
  - `DELETE /app-api/v1/inbound-orders/{id}` — 运维移除已停止作业的入库单
  - `POST /app-api/v1/inbound-orders/{id}/cancel` — 取消手工入库单
  - `POST /app-api/v1/inbound-orders/{id}/confirm-external-code` — 补写仓库单号
  - `POST /app-api/v1/inbound-orders/{id}/plugin-sync` — 手动同步仓库收货单
  - `GET /app-api/v1/inbound-orders/{id}/receipt-events` — 收货流水（事实层，按发生时刻倒序）
  - `POST /app-api/v1/inbound-orders/{id}/retry-dispatch` — 重试下发
  - `GET /app-api/v1/inbound-orders/{id}/timeline` — 入库单时间线（按发生时刻正序）
  - `GET /app-api/v1/inbound-orders/in-flight-counts` — 按仓库统计未完结的入库单数
  - `GET /app-api/v1/inbound-orders/in-transit/orders` — 在途明细（按单展开）
  - `GET /app-api/v1/inbound-orders/pending-count` — 本商户待处理入库单数（菜单徽标）
  - `GET /app-api/v1/inbound-orders/receipt-categories` — 本商户可选的收货分类
  - `GET /app-api/v1/inbound-orders/tab-counts` — 列表页签计数（一次返回各状态分布）
- **InboundOrder Excel Import 入库单 Excel 导入**（2）
  - `POST /app-api/v1/inbound-orders/excel-import/preview` — 试算
  - `GET /app-api/v1/inbound-orders/excel-import/template` — 下载导入模板
- **InboundReceiptEnvelope 入库同步记录**（8）
  - `GET /app-api/v1/inbound-receipt-envelopes` — 同步记录分页列表
  - `GET /app-api/v1/inbound-receipt-envelopes/{id}` — 同步记录详情（含原始报文）
  - `POST /app-api/v1/inbound-receipt-envelopes/reprocess-batch` — 批量重放入库导入记录
  - `POST /app-api/v1/inbound-receipt-envelopes/{id}/reprocess` — 重新处理（仅已拒绝 / 处理失败的记录）
  - `POST /app-api/v1/inbound-receipt-envelopes/{id}/resolve-location` — 补写仓库编码后重放（仅因仓库未解析被拒的记录）
  - `GET /app-api/v1/inbound-receipt-envelopes/by-external-code` — 按仓库系统入库单号反查同步记录（入库单详情页同步记录区）
  - `GET /app-api/v1/inbound-receipt-envelopes/summary` — 日志中心汇总：时间窗内的回执量、结局构成与最近记录
  - `GET /app-api/v1/inbound-receipt-envelopes/tab-counts` — 入库同步记录列表页签计数

## 接口详情

### Inbound 入库单换仓

#### `GET /app-api/v1/inbound-reassignments` — 换仓单分页，可按状态、批次号、原入库单筛选
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `statuses` (`string[]`): repeat-key
  - `batchNo` (`string`)
  - `inboundOrderId` (`string (int64)`)
- **Response** (`RespData.data`): `RespPage<InboundReassignmentResponse>`

#### `POST /app-api/v1/inbound-reassignments` — 发起换仓，1 到 20 张
> 当场逐张做完，有一张不能换不影响别的；没发起的在 rejected 里写明原因
- **Body** (`application/json`, 必填): `InboundReassignCreateRequest`
- **Response** (`RespData.data`): `InboundReassignCreateResponse`

#### `GET /app-api/v1/inbound-reassignments/{id}` — 换仓单详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `InboundReassignmentResponse`

#### `POST /app-api/v1/inbound-reassignments/{id}/redirect` — 改派目标仓并接着走
> 只有失败、新单还没建出来的可以
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `InboundReassignRedirectRequest`
- **Response** (`RespData.data`): `InboundReassignmentResponse`

#### `POST /app-api/v1/inbound-reassignments/{id}/retry` — 重试失败的换仓单
> 从失败的那一步接着走：新单已经建出来的只重新下发它，不会再建一张
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `InboundReassignRetryRequest`
- **Response** (`RespData.data`): `InboundReassignmentResponse`

#### `POST /app-api/v1/inbound-reassignments/{id}/void` — 作废
> 只有待执行的可以
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `InboundReassignmentResponse`

#### `GET /app-api/v1/inbound-reassignments/tab-counts` — 换仓单各状态的张数
- **Response** (`RespData.data`): `InboundReassignmentTabCountsResponse`

### InboundDashboard 入库概览

#### `GET /app-api/v1/inbound-dashboard/overview` — 入库概览（在途 / 收货中快照 + 期间收货 + 仓库分布）
- **Query 参数**:
  - `rangeType` (`string`)
  - `from` (`string`)
  - `to` (`string`)
  - `tz` (`string`)
- **Response** (`RespData.data`): `InboundDashboardResult`

### InboundOrder 入库单

#### `GET /app-api/v1/inbound-orders` — 分页查询入库单
> statuses / locationIds / receiptCategories 为多值 in 筛选（逗号分隔）；keyword 模糊匹配 OMS 单号 / 仓库系统单号 / 采购单号 / 参考号 / 提单号 / 集装箱号 / 运单号，多个词可重复传或用逗号分隔，任一命中即返回，最多 200 个；hasException=true 仅看有未清异常的单（异常与主状态正交，不占状态轴）；ownerId 按货主筛选（货主在行上，命中口径是「该单任一行是这个货主」，一单两个货主时它在两个货主的结果里都出现）；archiveScope 归档范围 ACTIVE 未归档（默认）/ ARCHIVED 已归档 / ALL 全部；排序按仓库系统更新时刻倒序，该时刻为空的存量单退到建单时刻排
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string[]`): repeat-key
  - `statuses` (`string[]`): repeat-key
  - `locationIds` (`string (int64)[]`): repeat-key
  - `receiptCategories` (`string[]`): repeat-key
  - `hasException` (`boolean`)
  - `expectedArrivalFrom` (`string (date-time)`)
  - `expectedArrivalTo` (`string (date-time)`)
  - `ownerId` (`string (int64)`)
  - `archiveScope` (`string`): 枚举: `ACTIVE | ARCHIVED | ALL`
- **Response** (`RespData.data`): `RespPage<InboundOrderResponse>`

#### `POST /app-api/v1/inbound-orders` — 手工创建入库单并下发仓库系统
> 落库（PENDING）后同步下发插件建收货单：成功回写仓库单号转 IN_TRANSIT；失败单据停 PENDING + 异常旗（响应携带失败原因），详情页可重试。下发失败不回滚建单
- **Body** (`application/json`, 必填): `CreateInboundOrderRequest`
- **Response** (`RespData.data`): `CreateInboundOrderResponse`

#### `GET /app-api/v1/inbound-orders/{id}` — 入库单详情（含行项）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `InboundOrderResponse`

#### `PUT /app-api/v1/inbound-orders/{id}` — 修改手工入库单
> PUT 全量语义（未填 = 清空；行列表为全量目标，缺席行即删除）。PENDING（含拒单 / 失败挂旗）仅改本地库，重试下发时取新值；IN_TRANSIT 先下发仓库改单、受理成功才改本地库，仓库关窗 / 拒绝直接报错。行变更需插件声明行改单能力（fulfillment.inboundline.update.v1）。返回 true = 已下发仓库并修改，false = 仅本地保存
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `UpdateInboundOrderRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/inbound-orders/{id}` — 运维移除已停止作业的入库单
> 按详情返回的 removalMode 提交：DELETE 逻辑删除并释放导入单号，ARCHIVE 归档；已归档的单据再删即逻辑删除。版本或方式与详情不一致返回版本冲突
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**:
  - `expectedVersion*` (`int32`)
  - `expectedMode*` (`string`): 枚举: `DELETE | ARCHIVE`（逻辑删除或归档，须与详情返回的 removalMode 一致）
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/inbound-orders/{id}/cancel` — 取消手工入库单
> PENDING（未获仓库回执）本地直接取消；IN_TRANSIT 同步调插件撤单，拒绝 / 失败直接报错。已开始收货或回写失败挂旗态不可取消
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**: `reason` (`string`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/inbound-orders/{id}/confirm-external-code` — 补写仓库单号
> 回写失败（CONFIRM_WRITEBACK_FAILED）单据的恢复入口：把暂存的仓库单号正式落库并转 IN_TRANSIT
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/inbound-orders/{id}/plugin-sync` — 手动同步仓库收货单
> 调插件实时拉取仓库侧该收货单（RN）的最新全景，插件翻译成标准收货快照经 INBOUND 快照端点推回 OMS 覆写字段与状态。返回值仅供前端提示
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `InboundOrderPluginSyncResponse`

#### `GET /app-api/v1/inbound-orders/{id}/receipt-events` — 收货流水（事实层，按发生时刻倒序）
> 每次观察到行实收量变化追加一条不可改记录。仓库系统只给绝对累计值，增量由快照差分算出；负增量（仓库系统纠正过收）同样留痕
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `InboundReceiptEventResponse[]`

#### `POST /app-api/v1/inbound-orders/{id}/retry-dispatch` — 重试下发
> 仅拒单（REJECTED）/ 协议失败（FAILED）挂旗态可重试；回写失败（CONFIRM_WRITEBACK_FAILED）须走补写仓库单号，重试会建出第二张仓库单
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CreateInboundOrderResponse`

#### `GET /app-api/v1/inbound-orders/{id}/timeline` — 入库单时间线（按发生时刻正序）
> 发生时刻取仓库系统侧真实时刻而非同步投影时刻，按时刻正序读即是仓库侧真实发生顺序
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `InboundOrderTimelineResponse[]`

#### `GET /app-api/v1/inbound-orders/in-flight-counts` — 按仓库统计未完结的入库单数
> 口径：待下发、在途、收货中（同卸载前的影响提示）；仓库详情与仓库列表的断开提示用，返回 locationId → 单数，没有的仓给 0
- **Query 参数**: `locationIds*` (`string (int64)[]`, repeat-key)
- **Response** (`RespData.data`): `map<string, string (int64)>`

#### `GET /app-api/v1/inbound-orders/in-transit/orders` — 在途明细（按单展开）
> 口径与 /in-transit 同源，折叠键下钻到（入库单 × 商品 × 计量单位）并携带单号，供库存在途抽屉下钻到构成在途的具体入库单。计量单位仍进聚合键，调用方须分单位呈现
- **Query 参数**: `locationIds` (`string (int64)[]`, repeat-key)；`externalItemIds` (`string[]`, repeat-key)
- **Response** (`RespData.data`): `InboundInTransitOrderResponse[]`

#### `GET /app-api/v1/inbound-orders/pending-count` — 本商户待处理入库单数（菜单徽标）
- **Response** (`RespData.data`): `int32`

#### `GET /app-api/v1/inbound-orders/receipt-categories` — 本商户可选的收货分类
> 内置值按固定顺序在前，本商户入库单上出现过的自动值按字母序在后，OTHER 放最后。自动值是仓库插件映射不到、原样上报的仓库单据类型规整后的值（如 TRANSLOAD），只出现在仓库直建的单上。列表筛选和导出筛选用
- **Response** (`RespData.data`): `string[]`

#### `GET /app-api/v1/inbound-orders/tab-counts` — 列表页签计数（一次返回各状态分布）
- **Response** (`RespData.data`): `InboundOrderTabCountsResponse`

### InboundOrder Excel Import 入库单 Excel 导入

#### `POST /app-api/v1/inbound-orders/excel-import/preview` — 试算
> 读表、按外部单号归组、逐单判定能否导入，不落库
- **请求说明**: 仅试算校验不落库；正式导入需提交至 `POST /app-api/v1/tasks`（`taskType: INBOUND_ORDER_EXCEL_IMPORT`，见 `platform-ops.md`）
- **Body** (`application/json`, 必填): `InboundExcelImportPreviewRequest`
- **Response** (`RespData.data`): `InboundExcelImportPreviewResponse`

#### `GET /app-api/v1/inbound-orders/excel-import/template` — 下载导入模板
> 按请求语言生成；仓库清单页列出可收货的仓库
- **Response**: Excel 模板（`.xlsx`）二进制流（非 `RespData` 信封）

### InboundReceiptEnvelope 入库同步记录

#### `GET /app-api/v1/inbound-receipt-envelopes` — 同步记录分页列表
> ingestStatuses / reportTypes 多选；externalCode 按仓库系统入库单号前缀匹配；列表不返回原始报文（单条可达 5MB），要看报文走详情
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `ingestStatuses` (`string[]`): repeat-key
  - `reportTypes` (`string[]`): repeat-key
  - `externalCode` (`string`)
  - `installationCode` (`string`)
  - `createFrom` (`string (date-time)`)
  - `createTo` (`string (date-time)`)
- **Response** (`RespData.data`): `RespPage<InboundReceiptEnvelopeResponse>`

#### `GET /app-api/v1/inbound-receipt-envelopes/{id}` — 同步记录详情（含原始报文）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `InboundReceiptEnvelopeResponse`

#### `POST /app-api/v1/inbound-receipt-envelopes/reprocess-batch` — 批量重放入库导入记录
> 仅处理具备完整原文、仓库和外部单号的 `ORDER_IMPORT`，状态须为 `REJECTED` 或 `PROCESS_FAILED`。请求按首次出现顺序去重，逐条同步执行。

- **请求体**用 `InboundReceiptBatchReprocessRequest`，例如 `{"ids":["9007199254740993","9007199254740994"]}`。
- **响应**的 `RespData.data` 为 `InboundReceiptBatchReprocessResponse`。按 `results[].outcome` 判断本次操作，不能仅凭信封现状判断成功。若未收到完整响应，先查同步记录和关联单，再决定是否重试。

#### `POST /app-api/v1/inbound-receipt-envelopes/{id}/reprocess` — 重新处理（仅已拒绝 / 处理失败的记录）
> 与自动消化共用处理路径。未认领、记录变更或租约失效时返回 `reprocessed=false` 和记录现状。
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `InboundReceiptReprocessResponse`

#### `POST /app-api/v1/inbound-receipt-envelopes/{id}/resolve-location` — 补写仓库编码后重放（仅因仓库未解析被拒的记录）
> 仓库主数据补齐后、或插件送错了编码口径时，人工填一个 OMS 口径的仓库编码（= location.external_code）救回这条记录。只改仓库定位，不动原始报文
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `ResolveInboundEnvelopeLocationRequest`
- **Response** (`RespData.data`): `InboundReceiptReprocessResponse`

#### `GET /app-api/v1/inbound-receipt-envelopes/by-external-code` — 按仓库系统入库单号反查同步记录（入库单详情页同步记录区）
> 仓库系统单号按仓库各自编号、跨仓会撞号，传 locationId 收窄到本仓；不传则跨仓列出（排查用）
- **Query 参数**: `externalCode*` (`string`)；`locationId` (`string (int64)`)
- **Response** (`RespData.data`): `InboundReceiptEnvelopeResponse[]`

#### `GET /app-api/v1/inbound-receipt-envelopes/summary` — 日志中心汇总：时间窗内的回执量、结局构成与最近记录
- **Query 参数**: `window` (`string`, 默认: `"7d"`)；`tz` (`string`)
- **Response** (`RespData.data`): `LogSummary`（见 `common-schemas.md`）

#### `GET /app-api/v1/inbound-receipt-envelopes/tab-counts` — 入库同步记录列表页签计数
> 一次返回本商户入库同步记录总数与各处理状态分布，各桶数字由前端按桶定义折叠
- **Response** (`RespData.data`): `InboundReceiptEnvelopeTabCountsResponse`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `CreateInboundOrderRequest`
手工创建入库单请求。 雪花 ID 字段（locationId / omsCarrierId / 行级 ownerId / supplierId）用 String 接收， 应用层转回 Long（避免 JS 精度丢失）。 货主与供应商都在行上：一次入库进两个货主 / 两个供应商的货在仓库合法。
- `locationId*` (`string`): 收货仓库 id（必填，须可收货且绑定支持入库下发能力的插件）
- `receiptCategory` (`string`): 收货分类：PURCHASE 采购 / TRANSFER 调拨 / RETURN 退货，可空 = 按采购收货
- `poNo` (`string`): 采购订单号（手填关联，采购认领键），可空
- `referenceNo` (`string`): 上游参考号，可空
- `expectedArrivalAt` (`string (date-time)`): 预计到货时刻（UTC），可空
- `omsCarrierId` (`string`): OMS 承运商主数据 id，可空；下发时由仓库插件换成仓库系统承运商值
- `shippingMethod` (`string`): 到仓运输方式：TL / LTL / WILL_CALL / SP，可空
- `trackingNo` (`string`): 运单号，可空
- `containerNo` (`string`): 集装箱号，可空
- `bolNo` (`string`): 提单号，可空
- `sealNo` (`string`): 铅封号，可空
- `trailerNo` (`string`): 拖车号，可空
- `note` (`string`): 整单备注，可空
- `currency` (`string`): 长度: [0, 8]；单据币种（ISO 4217，如 USD），可空 = 无金额上下文。 非空时行级采购单价币种必须为空（沿用本值）或与之相同，服务层做大小写归一与校验。
- `lines*` (`CreateInboundOrderRequest.Line[]`): 行项（非空）

#### `CreateInboundOrderRequest.Line`
行项。
- `externalItemId*` (`string`): 仓库系统商品档案号（必填，建单页从仓库商品档案选择），例：ITEM-10079941
- `masterVariantId` (`string`): 所选 OMS 商品 id（雪花 id 字符串）。页面选的是 OMS 商品时带上：后端校验商品可入库、 档案号确是它在收货仓配对的仓库商品，并直接存到行上；选未配对 OMS 商品的仓库商品时不传， 按档案号尽力回填。例：1790000000000000001
- `quantity*` (`number`): 预计量（必填，正数）
- `uomCode` (`string`): 计量单位编码（仓库系统权威标识，如 EA1.0），可空 = 仓库默认单位
- `lotNo` (`string`): 批次号，可空
- `expirationDate` (`string (date)`): 效期，可空
- `mfgDate` (`string (date)`): 生产日期，可空
- `purchasePrice` (`number`): 采购单价，可空
- `purchasePriceCurrency` (`string`): 采购单价币种，可空
- `note` (`string`): 行备注，可空
- `ownerId` (`string`): 行级货主主数据 id，可空；非空时下发按「货主 × 仓库」映射翻译成仓库侧 title 组织号
- `ownerCode` (`string`): 行级货主编码自由文本，可空；给了 ownerId 时由后端按主数据覆盖
- `supplierId` (`string`): 行级供应商主数据 id，可空；非空时下发按「供应商 × 仓库」映射翻译成仓库侧组织号
- `supplierCode` (`string`): 行级供应商编码自由文本，可空；给了 supplierId 时由后端按主数据覆盖

#### `CreateInboundOrderResponse`
手工创建入库单响应（建单 / 重试下发共用）。 建单与下发是「落库 + 事务提交后同步下发」两段：id / orderNo 恒非空（单据已建成）； status 反映下发结果——IN_TRANSIT 已获仓库回执、PENDING 下发失败停留（dispatchCode / dispatchMessage 携带原因，详情页可重试）、DISPATCHED_PENDING_CONFIRM 受理但回写失败。
- `id` (`string (int64)`): 入库单 id
- `orderNo` (`string`): OMS 入库单号
- `status` (`string`): 下发后的状态语义：IN_TRANSIT / PENDING / DISPATCHED_PENDING_CONFIRM
- `dispatchCode` (`string`): 下发失败码，成功为空
- `dispatchMessage` (`string`): 下发失败原因（已脱敏），成功为空

#### `DocumentActionAvailability`
The business action and its availability at the time the document was read.
- `action` (`string`)
- `enabled` (`boolean`)
- `disabledReasonCode` (`string`)

#### `InboundDashboardResult`
入库概览（概览页「仓库」页签）。快照不随时间范围变化，期间值带上一周期。
- `pending` (`int64 (number | string)`): 待下发（快照）
- `inTransit` (`int64 (number | string)`): 在途（快照）
- `receiving` (`int64 (number | string)`): 收货中（快照）
- `received` (`int64 (number | string)`): 期间收货完成的单数（含短收关单）
- `previousReceived` (`int64 (number | string)`): 上一周期收货完成的单数
- `closedShort` (`int64 (number | string)`): 期间短收关单的单数
- `locations` (`InboundDashboardResult.LocationRow[]`): 各仓库，按在途 + 收货中 + 期间收货降序

#### `InboundDashboardResult.LocationRow`
仓库一行。
- `locationId` (`string (int64)`): 仓库 id
- `locationName` (`string`): 仓库名称；档案缺失为空串
- `inTransit` (`int64 (number | string)`): 在途（快照）
- `receiving` (`int64 (number | string)`): 收货中（快照）
- `received` (`int64 (number | string)`): 期间收货完成
- `closedShort` (`int64 (number | string)`): 期间短收关单

#### `InboundExcelImportPreviewRequest`
入库单 Excel 导入试算请求；字段与导入任务参数一致，试算通过后前端原样提交任务。
- `fileId*` (`string (int64)`): 已上传的 Excel 文件 id
- `timeZone` (`string`): 长度: [0, 64]；提交人的账号时区（IANA），日期时间列按它解释；空按 UTC

#### `InboundExcelImportPreviewResponse`
入库单 Excel 导入试算结果
- `total` (`int32`): 单据总数
- `ready` (`int32`): 可直接导入的单数
- `warning` (`int32`): 有警告、仍可导入的单数
- `error` (`int32`): 有错误、导入时会被跳过的单数
- `existing` (`int32`): 已导入过、会被跳过的单数
- `orders` (`InboundExcelImportPreviewResponse.Order[]`): 逐单结论

#### `InboundExcelImportPreviewResponse.Order`
一张单的试算结论
- `externalOrderNo` (`string`): 外部单号，表格里没填时为空
- `rows` (`int32[]`): 所在的 Excel 行号
- `lineCount` (`int32`): 商品行数
- `verdict` (`string`): 结论：READY 可导入 / WARNING 有警告 / ERROR 有错误 / EXISTING 已导入过
- `existingOrderNo` (`string`): 已导入过时那张入库单的单号
- `errors` (`string[]`): 挡单的问题
- `warnings` (`string[]`): 不挡单的提示

#### `InboundInTransitOrderResponse`
在途明细响应（按单展开）：一（入库单 × 商品 × 计量单位）一条。 与跨模块在途聚合（仓库 × 商品 × 计量单位）口径同源，折叠键下钻到入库单 并携带单号——回答「这个在途数由哪几张单构成」，前端据此跳转到具体入库单详情。 **计量单位进聚合键，不要跨单位相加**：同一单可以既有按箱申报的行也有按件申报的行， 两者无换算依据。消费方应按单位分别呈现。
- `inboundOrderId` (`string`): 入库单 id（雪花），序列化为 String 防前端精度丢失
- `orderNo` (`string`): OMS 入库单号，例：IB-20260814-00002
- `externalCode` (`string`): 仓库系统收货单号，例：RN-252415；仓库未接单的手工单为空
- `locationId` (`string (int64)`)
- `externalItemId` (`string`): 仓库系统商品档案号（与 location_item.external_item_id 同口径）
- `uomId` (`string`): 计量单位原文，例：EA1.0 / CS6.0
- `inTransitQty` (`number`): 在途量，恒大于零

#### `InboundOrderLineResponse`
入库单行响应。 商品只给仓库系统档案号，不带商品名称：`masterVariantId` 由建单 / 快照消化按 「(仓库, 档案号) → 主商品变体」映射尽力回填，映射未配的行为空；入库上下文不允许反向 依赖商品 / 库存上下文。前端拿档案号回头调库存侧的批量查名端点补全。
- `id` (`string (int64)`)
- `lineNo` (`int32`): OMS 行号，建行时按 1..N 重排（仓库系统行号实测恒空不可用）
- `externalLineId` (`string`): 仓库系统行主键（32 位十六进制串），行配对的精确定位键
- `externalPoLineNo` (`string`): 仓库系统记录的采购单行号
- `sourceDocLineId` (`string (int64)`): 来源单据行 id，仓库直建镜像单恒为空
- `externalItemId` (`string`): 仓库系统商品档案号，例：ITEM-10230487
- `masterVariantId` (`string (int64)`): OMS 主商品变体 id 软引用；按「(仓库, 档案号)」映射尽力回填，映射未配为空
- `expectedQty` (`number`): 预计数量（仓库系统申报量）
- `uomId` (`string`): 预计量的计量单位原文，例：EA1.0 / CS6.0
- `receivedQty` (`number`): 实收数量。仓库系统侧为绝对累计量，快照同步按覆盖语义写入； 允许大于预计量（超收合法，不是异常）。
- `receivedUomId` (`string`): 实收量的计量单位原文，与预计单位是独立字段、未收货时为空
- `expectedPalletQty` (`number`)
- `palletQty` (`number`)
- `lotNo` (`string`): 批次号
- `expirationDate` (`string (date)`)
- `mfgDate` (`string (date)`)
- `disposition` (`string`): 处置维度：GOOD 正品 / DAMAGE 残次
- `receiptQualityStatus` (`string`)
- `receiptQualityDetails` (`InboundOrderLineResponse.Quality[]`)
- `overReceiptTolerance` (`number`): 超收容差百分比，仅存值不做拦截
- `slotCode` (`string`): 收货落位库位码
- `palletNos` (`string[]`)
- `cartonNos` (`string[]`)
- `snList` (`string[]`)
- `receivedLots` (`InboundOrderLineResponse.ReceivedLot[]`): 按批次的实收明细（同一行分几批收时每批一笔）；仓库没给出时为空数组
- `ownerId` (`string (int64)`): 行级货主主数据 id；为空表示这行未接货主主数据
- `ownerCode` (`string`): 行级货主编码快照；挂了 ownerId 时以货主主数据编码为准
- `externalOwnerCode` (`string`): 行级货主在仓库侧的 title 组织号（导入原文 / 快照回填 / 下发回写，末次交换为准）；与 ownerCode 是「事实 vs 归属」的关系
- `externalOwnerName` (`string`): 行级货主在仓库侧的外部名称，与 externalOwnerCode 成对（下发回写映射展示标签），无标签来源为 null
- `supplierId` (`string (int64)`): 行级供应商主数据 id；为空表示这行未接供应商主数据
- `supplierCode` (`string`): 行级供应商编码快照；挂了 supplierId 时以供应商主数据编码为准
- `externalSupplierCode` (`string`): 行级供应商在仓库侧的组织号；与 supplierCode 的关系同 externalOwnerCode
- `externalSupplierName` (`string`): 行级供应商在仓库侧的外部名称，与 externalSupplierCode 成对（下发回写映射展示标签），无标签来源为 null
- `purchasePrice` (`number`)
- `purchasePriceCurrency` (`string`)
- `note` (`string`)
- `extraAttributes` (`map<string, object>`)
- `mismatchedConfirmedQty` (`number`): 仓库收货确认上这行的数量，只在它和实收对不上时有值（仅详情）；数量对不上的收货确认不会发送

#### `InboundOrderLineResponse.Quality`
- `externalDetailId` (`string`)
- `disposition` (`string`)
- `quantity` (`number`)
- `uomCode` (`string`)
- `occurredAt` (`string`)

#### `InboundOrderLineResponse.ReceivedLot`
一笔按批次的实收：批次号、过期日期、生产日期（YYYY-MM-DD，均可空）与实收数量、仓库单位
- `lotNo` (`string`)
- `expirationDate` (`string`)
- `mfgDate` (`string`)
- `quantity` (`number`)
- `uomCode` (`string`)

#### `InboundOrderPluginSyncResponse`
入库单手动同步仓库收货单响应。 字段覆写与状态推进由插件经 INBOUND 快照链路完成，本响应仅供前端提示用户本次拉取看到了什么。
- `status` (`string`): 仓库侧原始状态（如 CLOSED）。
- `lifecycleStatus` (`string`): 映射出的 OMS 标准生命周期词（如 RECEIVED）。
- `occurredAt` (`string`): 仓库侧报文业务时刻（ISO-8601，可空）。
- `lineCount` (`int32`): 本次快照携带的行数（可空）。

#### `InboundOrderResponse`
入库单响应。 列表视图时 lines 为 null，详情视图时携带完整 lines（与出库单响应同范式）。 镜像单（WMS_DIRECT）字段不可经 OMS 回改；手工单（MANUAL）另携带下发轨与承运商字段。 货主与供应商都在行上，不在本响应的头字段里。
- `id` (`string (int64)`)
- `orderNo` (`string`): OMS 入库单号，格式 IB-yyyyMMdd-NNNNN
- `externalOrderNo` (`string`)
- `sourceInstallationId` (`string (int64)`)
- `version` (`int32`)
- `supportedActions` (`DocumentActionAvailability[]`)
- `externalCode` (`string`): 仓库系统入库单号，例：RN-252379
- `externalUniqueKey` (`string`): 仓库系统天然去重键原文，排查重复建单用
- `externalOmsId` (`string`): 仓库系统记录的上游系统单号，识别单据归属
- `externalOmsMasterId` (`string`): 仓库系统记录的上游系统主单号
- `externalSource` (`string`): 仓库系统单据来源渠道原文：MANUAL / EDI / OMS / POM / WEB …
- `locationId` (`string (int64)`)
- `locationName` (`string`): 收货仓库名称快照
- `locationCode` (`string`): 收货仓库 OMS 编码快照
- `locationExternalCode` (`string`): 收货仓库在仓库系统侧的编码快照
- `sourceDocType` (`string`): 来源单据类型：WMS_DIRECT 仓库直建镜像 / PURCHASE_ORDER 采购单下发 / MANUAL 手工
- `sourceDocNo` (`string`)
- `sourceDocId` (`string (int64)`)
- `orderSource` (`string`): 创建来源：MANUAL 手工（含 Excel 导入）/ API 接口导入 / EDI；仓库直建镜像与调拨入库腿为空。 与 sourceDocType 正交：OMS 侧建的单 sourceDocType 都是 MANUAL，要靠本字段分手工还是接口
- `poNo` (`string`): 采购订单号（纯引用，不建外键）；采购到货批次生成的单是 OMS 采购单号，多张采购单用逗号拼在一起
- `customPoNo` (`string`): 商户自己的采购单号，只有采购到货批次生成的单才有，多个用逗号拼在一起
- `referenceNo` (`string`): 上游业务参考号
- `rmaNo` (`string`): 退货授权号
- `currency` (`string`): 单据币种（ISO 4217，如 USD），空 = 无金额上下文
- `receiptType` (`string`): 仓库系统单据类型原文，例：REGULAR_RECEIPT / INTERNAL_TRANSFER_RECEIVING
- `receiptCategory` (`string`): 收货分类：内置值（见 InboundReceiptCategoryEnum）或仓库直建单上的自动值（如 TRANSLOAD）
- `status` (`string`): OMS 派生状态：IN_TRANSIT / RECEIVING / RECEIVED / CLOSED_SHORT / CANCELLED
- `externalStatus` (`string`): 仓库系统状态原文（11 值）
- `exceptionFlag` (`int32`): 1 有未清异常 / 0 正常
- `exceptionType` (`string`): 异常分类：WMS_EXCEPTION / FACILITY_UNRESOLVED / PROCESS_FAILED / REJECTED / FAILED / CONFIRM_WRITEBACK_FAILED
- `exceptionReason` (`string`)
- `exceptionAt` (`string (date-time)`)
- `expectedArrivalAt` (`string (date-time)`): 预计到货时刻，填充率低，允许为空
- `inYardAt` (`string (date-time)`)
- `devannedAt` (`string (date-time)`)
- `receivedStartAt` (`string (date-time)`): 开始收货时刻；与卸货完成时刻不构成严格先后，实测存在乱序
- `receivedAt` (`string (date-time)`)
- `closedAt` (`string (date-time)`)
- `externalCreatedAt` (`string (date-time)`): 仓库系统侧创建时刻
- `externalUpdatedAt` (`string (date-time)`): 仓库系统侧更新时刻，兼作快照陈旧判定的守卫
- `externalCarrierCode` (`string`): 承运商在仓库侧的外部编码（仓库系统组织号，如 ORG-100）；下发回写或快照带回，末次交换为准
- `externalCarrierName` (`string`): 承运商在仓库侧的外部名称，与 externalCarrierCode 成对（派单回写映射展示标签），无标签来源为 null
- `trackingNo` (`string`)
- `containerNo` (`string`)
- `trailerNo` (`string`)
- `sealNo` (`string`)
- `bolNo` (`string`)
- `shippingMethod` (`string`): 到仓运输方式：TL 整车 / LTL 零担 / WILL_CALL 自提 / SP 小包
- `dispatchAttempt` (`int32`): 下发业务尝试次数（拒单重试递增）
- `dispatchedAt` (`string (date-time)`): 下发受理时刻（UTC）
- `pendingExternalCode` (`string`): 回写失败暂存的仓库系统单号（补写入口的展示依据）
- `omsCarrierId` (`string (int64)`): OMS 承运商主数据 id。内置承运商为种子小 ID（低于 JS 安全整数），框架仅超阈值才转 String，需显式声明
- `carrierCode` (`string`): OMS 承运商编码快照；与 omsCarrierId 成对
- `installationCode` (`string`): 收货仓插件安装码（仅详情解析，前端按插件能力判定动作可用性），列表为 null
- `warehouseDisconnectReason` (`string`): OMS 联系不上仓库的原因：WAREHOUSE_DETACHED 仓库已脱离 / DISPATCH_CONNECTION_GONE 记着的连接已卸载、 重装后的新连接还没认领这张单；联系得上为 null。详情对已取消的单照常给值（前端据此收掉同步，不显示提示条）； 列表只给还没走完的单（待下发 / 在途 / 收货中），据此标「仓库已断开」
- `warehouseDetachedReason` (`string`): 仓库已脱离的具体原因（仅 warehouseDisconnectReason=WAREHOUSE_DETACHED 时有值）：UNINSTALLED 来源插件已卸载 / ABSENT_FROM_SOURCE 插件上报的仓库清单里没有它了。两种情况恢复办法不同，页面据此写明出口
- `receiptConfirmedByWarehouse` (`boolean`): 所属仓库插件是否声明收货确认由仓库出（仅详情解析，列表为 null）；前端据此控制补出收货确认按钮
- `hasWarehouseReceiptConfirmation` (`boolean`): 是否已收到至少一份仓库收货确认（仅详情解析，列表为 null）
- `totalExpectedQty` (`number`): 行预计量算术和。跨行跨计量单位直接相加，仅列表页粗览用， 不作任何口径依据——同一单里可以既有按箱申报的行也有按件申报的行。
- `totalReceivedQty` (`number`): 行实收量算术和，口径同上
- `note` (`string`): 仓库系统用户备注
- `extraAttributes` (`map<string, object>`): 低价值镜像字段集合
- `createTime` (`string (date-time)`)
- `updateTime` (`string (date-time)`)
- `archivedAt` (`string (date-time)`): 归档时刻（UTC），未归档为 null；已归档单据只读，只能再逻辑删除
- `removalMode` (`string`): 业务端详情的移除方式：DELETE 逻辑删除 / ARCHIVE 归档，不能移除为 null；列表与开放接口不返回
- `warehouseCancelUnconfirmed` (`boolean`): 业务端详情：已取消但没有仓库撤单凭证，确认移除前须提示先到仓库核实
- `reassignment` (`InboundReassignmentResponse`): 把这张单换到别的仓的换仓单：正在换、没换成或已经换走；没有为 null，列表不返回
- `reassignedFrom` (`InboundReassignmentResponse`): 换来这张单的换仓单；不是换来的为 null，列表不返回
- `lines` (`InboundOrderLineResponse[]`): 行项，列表视图为 null

#### `InboundOrderTabCountsResponse`
入库单列表页签计数
- `total` (`int64 (number | string)`): 入库单列表页签计数
- `exceptionCount` (`int64 (number | string)`): 有异常（exception_flag=1）的单数，供「待处理」页签
- `byStatus` (`map<string, int64 (number | string)>`): 各状态的单数；某状态一条单都没有时不出现在这里，取值方自行兜 0

#### `InboundOrderTimelineResponse`
入库单时间线条目响应（复用变更记录共享设施，无独立事件表）。 发生时刻取仓库系统侧真实时刻而非同步投影时刻，因此同一次同步落下的多条记录 时刻可能早于同步时间，按时刻正序读即是仓库侧真实发生顺序。
- `id` (`string (int64)`)
- `action` (`string`): 动作码：MIRROR_CREATED 镜像建单 / STATUS_CHANGED 状态变化 / RECEIPT_PROGRESS 收货量推进 / EXCEPTION_FLAGGED 异常置旗 / EXCEPTION_CLEARED 异常摘除
- `summary` (`string`): 一句话摘要
- `detail` (`map<string, object>`): 事件领域字段（状态前后值、变化行数等），前端按动作码取用
- `actorType` (`string`): 操作者类型
- `actor` (`string`): 操作者，镜像单固定为 plugin:{插件码}
- `actorName` (`string`): 操作人姓名：actor 是真人用户 id 时反查 IAM 得到，反查不到为 null（前端回落「手工」）
- `actorEmail` (`string`): 操作人邮箱：与 actorName 同源，前端挂 hover 提示区分重名；反查不到为 null
- `occurredAt` (`string (date-time)`): 发生时刻（UTC）

#### `InboundReassignCreateRequest`
发起入库换仓
- `inboundOrderIds*` (`string (int64)[]`): 要换仓的入库单 id，去重后 1 到 20 张
- `toLocationId*` (`string (int64)`): 目标收货仓 id
- `reason*` (`string`): 换仓原因：CAPACITY_LIMIT 原仓收不下 / LOCATION_DISABLED 仓库停用 / WRONG_LOCATION 仓库选错 / BUSINESS_SCHEDULING 业务调度 / CUSTOMER_REQUEST 客户要求 / OTHER 其他
- `remark` (`string`): 长度: [0, 512]；备注
- `failurePolicy` (`string`): 失败处理规则：MANUAL 人工处理（缺省）/ AUTO_RETRY 新仓下发失败自动重试，最多 3 次
- `warehouseNotReceivedConfirmed` (`boolean`): 已和原仓核实它不会再收这张单。只在原仓可能有单、又没法通知它撤单时需要，一次只能确认一张

#### `InboundReassignCreateResponse`
发起入库换仓的结果
- `batchNo` (`string`): 批次号，这次发起的换仓单都带着它
- `created` (`InboundReassignmentResponse[]`): 发起了的换仓单，状态是当场走到的那一步，可能是失败
- `rejected` (`InboundReassignRejected[]`): 没发起的入库单，原单没动

#### `InboundReassignmentResponse`
入库换仓单
- `id` (`string (int64)`): 换仓单 id
- `reassignmentNo` (`string`): 换仓单号，格式 RI-yyyyMMdd-NNNNN
- `inboundOrderId` (`string (int64)`): 原入库单 id
- `inboundOrderNo` (`string`): 原入库单号；单据已删除为空
- `fromLocationId` (`string (int64)`): 原收货仓 id
- `toLocationId` (`string (int64)`): 目标收货仓 id
- `newInboundOrderId` (`string (int64)`): 新入库单 id，建出来才有；下发失败也保留
- `newInboundOrderNo` (`string`): 新入库单号，建出来才有
- `batchNo` (`string`): 批次号，同一次发起的多张相同
- `status` (`string`): 状态：PENDING 待执行 / CANCELLING 撤原仓中 / DISPATCHING 新仓下发中 / COMPLETED 已完成 / FAILED 失败 / VOIDED 已作废
- `reason` (`string`): 换仓原因
- `remark` (`string`): 备注
- `sourceCancelledAt` (`string (date-time)`): 确认原仓不会再收这张单的时刻；有值时重试不再通知原仓
- `failurePolicy` (`string`): 失败处理规则：MANUAL 人工处理 / AUTO_RETRY 自动重试
- `failCode` (`string`): 失败分类：PRECHECK_FAILED 检查没通过 / SOURCE_CONFIRMATION_REQUIRED 要先确认原仓不会再收 / SOURCE_CANCEL_REJECTED 原仓拒绝撤单 / SOURCE_CANCEL_UNKNOWN 不知道原仓撤没撤 / REPLACE_FAILED 新单没建出来 / DISPATCH_FAILED 新仓没接单 / EXTERNAL_CODE_PENDING 新仓已接单、要补写仓库单号；没失败为空
- `failReason` (`string`): 失败原因；没失败为空
- `lastFailedAt` (`string (date-time)`): 最近一次失败的时刻
- `retryCount` (`int32`): 已重试次数
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 更新时间

#### `InboundReassignmentTabCountsResponse`
入库换仓单各状态的张数
- `total` (`int64 (number | string)`): 总数
- `byStatus` (`map<string, int64 (number | string)>`): 状态 → 张数；一张都没有的状态不在里面

#### `InboundReassignRedirectRequest`
改派入库换仓单的目标仓
- `toLocationId*` (`string (int64)`): 新的目标收货仓 id
- `remark` (`string`): 长度: [0, 512]；备注，不传保留原来的
- `warehouseNotReceivedConfirmed` (`boolean`): 已和原仓核实它不会再收这张单。只在原仓可能有单、又没法通知它撤单时需要

#### `InboundReassignRejected`
没能发起换仓的入库单
- `inboundOrderId` (`string (int64)`): 入库单 id
- `inboundOrderNo` (`string`): 入库单号；单据不存在为空
- `externalCode` (`string`): 仓库单号；没下发成功过为空
- `reasonCode` (`string`): 原因码：ORDER_NOT_FOUND 单据不存在 / ORDER_ARCHIVED 已归档 / WAREHOUSE_CREATED 仓库自己建的 / USE_ARRIVAL_BATCH 到到货批次换 / USE_TRANSFER_ORDER 到调拨单换 / USE_AFTER_SALES_ORDER 到售后单换 / RECEIVING_STARTED 已开始收货 / ORDER_FINISHED 已收完、已关单或已取消 / EXTERNAL_CODE_PENDING 要先补写仓库单号 / REASSIGNING 正在换仓 / SAME_LOCATION 已在目标仓 / OUTCOME_UNKNOWN 说不清原仓有没有这张单，确认后可继续 / WAREHOUSE_DISCONNECTED 原仓已断开，确认后可继续 / WAREHOUSE_INACTIVE 原仓在来源系统里已停用 / CHECK_FAILED 目标仓的检查没通过
- `reason` (`string`): 原因

#### `InboundReassignRetryRequest`
重试入库换仓单（请求体可省略）
- `warehouseNotReceivedConfirmed` (`boolean`): 已和原仓核实它不会再收这张单。只在原仓可能有单、又没法通知它撤单时需要

#### `InboundReceiptEnvelopeResponse`
入库同步记录（信封）响应。 信封是「仓库系统推来的每一份收货快照报文」的留痕：先落信封再消化，消化失败也有据可查。 列表视图不带原始报文（单条可达 5MB），详情视图才带。
- `id` (`string (int64)`)
- `providerAppInstallationId` (`string (int64)`): 来源插件安装实例 id
- `installationCode` (`string`): 来源插件安装实例 code，例：inst_item-wms_a1b2c3d4
- `pluginCode` (`string`): 来源插件 code，例：item-wms
- `reportType` (`string`): 报文类型：RECEIPT_SNAPSHOT 收货快照 / RECEIPT_CONFIRMATION 收货确认 / ORDER_IMPORT 导入建单
- `externalCode` (`string`): 仓库系统入库单号，例：RN-252379；报文里解析不出时为空
- `facilityCode` (`string`): 报文携带的仓库编码原文
- `locationId` (`string (int64)`): 解析到的 OMS 仓库 id；解析不到时为空，这类记录会被拒收待人工补码
- `inboundOrderId` (`string (int64)`): 消化命中的入库单 id，建单成功后回填
- `idempotencyKey` (`string`): 幂等键：单号与归一化报文摘要拼接，同一份报文重复推送不会消化两次
- `rawPayloadDigest` (`string`): 归一化报文的摘要
- `payloadBytes` (`int32`): 原始报文字节数
- `rawPayloadTruncated` (`int32`): 1 = 报文超限被截断（只留摘要，不可重放）/ 0 = 完整
- `rawPayload` (`map<string, object>`): 原始报文，仅详情视图带
- `rawPayloadUnavailable` (`boolean`): true = 报文存在对象存储上、这次没取回来（不是没有原文），仅详情视图可能为 true
- `ingestStatus` (`string`): 处理状态：RECEIVED 已受理排队 / PROCESSING 处理中 / PROCESSED 已处理 / DUPLICATE_IGNORED 幂等重复已忽略 / STALE_IGNORED 报文陈旧已忽略 / PROCESS_FAILED 处理失败可重试 / REJECTED 已拒绝待人工
- `retryable` (`int32`): 1 = 可重试
- `retryCount` (`int32`)
- `maxRetryCount` (`int32`)
- `nextRetryAt` (`string (date-time)`)
- `leaseExpireAt` (`string (date-time)`): 认领租约到期时刻，处理中的记录才有
- `reprocessable` (`boolean`): true = 人工重新处理会被受理：已拒绝 / 处理失败，且单据定位键齐全（快照看仓库系统单号 + 仓库， 导入看外部系统单号 + 仓库）。缺定位键的记录重放也定位不到单据，页面据此不给「重新处理」
- `rejectReasonCode` (`string`): 拒绝 / 失败原因码，例：FACILITY_UNRESOLVED / PAYLOAD_TRUNCATED
- `rejectReasonMsg` (`string`): 拒绝 / 失败原因描述
- `warningDetail` (`string[]`): 消化成功但有告警的明细
- `sourceOccurredAt` (`string (date-time)`): 报文的业务时刻（仓库系统侧更新时刻）
- `sourceOccurredZoned` (`int32`): 1 = 上报串自带时区偏移 / 0 = 裸串；两者均按 UTC 解释，仅作留痕
- `processedAt` (`string (date-time)`): 到达终态的时刻
- `createTime` (`string (date-time)`): 接收时刻
- `updateTime` (`string (date-time)`)

#### `InboundReceiptEnvelopeTabCountsResponse`
入库同步记录列表页签计数
- `total` (`int64 (number | string)`): 入库同步记录列表页签计数
- `byStatus` (`map<string, int64 (number | string)>`): 各处理状态的记录数；某状态一条都没有时不出现在这里，取值方自行兜 0

#### `InboundReceiptEventResponse`
收货流水响应（事实层，追加不可改）。 一条流水 = 一次观察到的行实收量变化。仓库系统只给绝对累计值，增量由快照差分算出； 负增量（仓库系统纠正过收）同样留痕，不做丢弃。
- `id` (`string (int64)`)
- `inboundOrderId` (`string (int64)`)
- `inboundOrderLineId` (`string (int64)`)
- `locationId` (`string (int64)`)
- `externalItemId` (`string`): 仓库系统商品档案号（冗余，免二级关联）
- `qtyDelta` (`number`): 本次变化量 = 覆盖后 − 覆盖前，可为负
- `receivedQtyBefore` (`number`): 覆盖前的行实收绝对量
- `receivedQtyAfter` (`number`): 覆盖后的行实收绝对量
- `source` (`string`): 来源：INITIAL_IMPORT 首轮全量导入从零补到当前值 / SNAPSHOT_DIFF 快照差分产生的真实增量
- `occurredAt` (`string (date-time)`): 发生时刻（UTC），取仓库系统真实时刻，缺失则取同步时刻
- `envelopeId` (`string (int64)`): 产生本条流水的信封 id，可追溯到具体报文

#### `InboundReceiptBatchReprocessRequest`

- `ids*` (`string[]`) 为 1–20 个信封 ID。按原始列表长度校验上限，每个 ID 使用正整数的十进制字符串，最大值为 `9223372036854775807`。

#### `InboundReceiptBatchReprocessResponse`

- `total`、`succeeded`、`skipped`、`failed` (`int32`) 分别为去重后的总数、导入成功数、跳过数和失败数。
- `results` (`InboundReceiptBatchItem[]`) 与去重后的输入逐条对应。

#### `InboundReceiptBatchItem`

- `id` (`string (int64)`) 为信封 ID。`externalOrderNo` (`string`) 为可见的导入外部单号。
- `outcome` (`string`) 取 `SUCCEEDED`、`SKIPPED` 或 `FAILED`。不可重放、重复来源、未认领或失去租约均会跳过。
- `ingestStatus` (`string`) 为信封状态，跳过时可能是其他任务处理后的状态。无权访问或无法确认时可为空。
- `reason` (`string`) 说明跳过或失败的原因。`warningDetail` (`string[]`) 包含商品、下发等警告。
- `inboundOrderId` (`string (int64)`) 指向关联入库单。`dispatchStatus` (`string`) 只在本次建单后返回。`IN_TRANSIT` 表示仓库已接收，`PENDING` 表示下发未成功，`DISPATCHED_PENDING_CONFIRM` 表示仓库已接收但单号待补写，切勿再次下发。

#### `InboundReceiptReprocessResponse`
人工重新处理的结果响应。只有本次成功写入处理结论，才标为已重放。
- `envelopeId` (`string (int64)`)
- `ingestStatus` (`string`): 信封处理状态，未取得或失去租约时可能仍为 `PROCESSING`。
- `rejectReasonCode` (`string`): 仍失败时的原因码
- `rejectReasonMsg` (`string`): 仍失败时的原因描述
- `warningDetail` (`string[]`): 成功但有告警时的明细
- `inboundOrderId` (`string (int64)`): 消化命中的入库单 id
- `reprocessed` (`boolean`): 本次重放是否成功写入处理结论。值为 false 时，记录现状可能来自其他任务。

#### `ResolveInboundEnvelopeLocationRequest`
补写同步记录的仓库编码请求。
- `facilityCode*` (`string`): 长度: [0, 128]；OMS 口径仓库编码（= location.external_code），须能在本记录的插件安装实例下解析到仓库

#### `UpdateInboundOrderRequest`
修改手工入库单请求。 **PUT 全量语义：未填 = 清空**。编辑页复用建单表单、每次提交回传全部字段， 「不动」在这里没有表达对象，因此**不适用**仓库 PATCH 二态（null = 不动）默认约定。 行列表同样是全量目标：不在列表里的既有行即删除。 仓库（locationId）与仓库单据类型（receiptType）不可改——请求体里根本没有这两个字段， 从入参形状上根绝，无需运行时校验。换仓走 `POST /app-api/v1/inbound-reassignments`。 雪花 ID 字段（omsCarrierId / 行 id / 行级 ownerId、supplierId）用 String 接收， 应用层转回 Long。 货主与供应商都在行上：一次入库进两个货主 / 两个供应商的货在仓库合法。
- `poNo` (`string`): 采购订单号（采购认领键），未填 = 清空；变更时新旧单号的已收量都会重算
- `referenceNo` (`string`): 上游参考号，未填 = 清空
- `expectedArrivalAt` (`string (date-time)`): 预计到货时刻（UTC），未填 = 清空
- `omsCarrierId` (`string`): OMS 承运商主数据 id，未填 = 清除预派承运商
- `shippingMethod` (`string`): 到仓运输方式：TL / LTL / WILL_CALL / SP，未填 = 清空
- `trackingNo` (`string`): 运单号，未填 = 清空
- `containerNo` (`string`): 集装箱号，未填 = 清空
- `bolNo` (`string`): 提单号，未填 = 清空
- `sealNo` (`string`): 铅封号，未填 = 清空
- `trailerNo` (`string`): 拖车号，未填 = 清空
- `note` (`string`): 整单备注，未填 = 清空
- `currency` (`string`): 长度: [0, 8]；单据币种（ISO 4217，如 USD），未填 = 清空。 非空时行级采购单价币种必须为空（沿用本值）或与之相同，服务层做大小写归一与校验。
- `lines*` (`UpdateInboundOrderRequest.Line[]`): 完整目标行列表（非空；不在列表里的既有行即删除）

#### `UpdateInboundOrderRequest.Line`
目标行。
- `id` (`string`): OMS 行 id（雪花，字符串化）；未填 = 新增行
- `externalItemId*` (`string`): 仓库系统商品档案号（必填），例：ITEM-10079941
- `masterVariantId` (`string`): 所选 OMS 商品 id（雪花 id 字符串）。页面选的是 OMS 商品时带上：后端校验商品可入库、 档案号确是它在收货仓配对的仓库商品，并直接存到行上；选未配对 OMS 商品的仓库商品时不传， 按档案号尽力回填。例：1790000000000000001
- `quantity*` (`number`): 预计量（必填，正数）
- `uomCode` (`string`): 计量单位编码（仓库系统权威标识，如 EA1.0），可空 = 仓库默认单位
- `lotNo` (`string`): 批次号，可空
- `expirationDate` (`string (date)`): 效期，可空
- `mfgDate` (`string (date)`): 生产日期，可空
- `purchasePrice` (`number`): 采购单价，可空
- `purchasePriceCurrency` (`string`): 采购单价币种，可空
- `note` (`string`): 行备注，可空
- `ownerId` (`string`): 行级货主主数据 id，未填 = 解绑（此时编码取 ownerCode 自由文本）
- `ownerCode` (`string`): 行级货主编码自由文本；给了 ownerId 时由后端按主数据覆盖
- `supplierId` (`string`): 行级供应商主数据 id，未填 = 解绑（此时编码取 supplierCode 自由文本）
- `supplierCode` (`string`): 行级供应商编码自由文本；给了 supplierId 时由后端按主数据覆盖
