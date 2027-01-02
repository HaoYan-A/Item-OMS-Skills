# 履约单、承诺、变更请求与换仓

> 涵盖：履约单、履约承诺与明细、履约变更请求、发货台账、线下发货核实、换仓单（出入库合并列表与出库换仓）、履约诊断与订单问题。共 **46** 个端点、**75** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **Fulfillment Shipment**（5）
  - `POST /app-api/fulfillments/{fulfillmentId}/cancel` — 撤销渠道发货（只撤渠道侧，OMS 发货记录、履约单、出库单不动；渠道导入的镜像发货一并作废镜像履约单）
  - `POST /app-api/fulfillments/{fulfillmentId}/resync` — 重新触发渠道同步（对已有台账重发 created 事件，走 webhook→插件链路）
  - `POST /app-api/fulfillments/{fulfillmentId}/tracking` — 更新发货运单信息并同步渠道
  - `POST /app-api/fulfillments/outbound-orders/{obId}/correct` — 按已确认的核对摘要修复指定出库单履约台账
  - `GET /app-api/fulfillments/outbound-orders/{obId}/correction-preview` — 核对指定出库单有效凭证与履约台账差异
- **FulfillmentCommitment 履约承诺**（5）
  - `PUT /app-api/v1/fulfillment-orders/{fulfillmentOrderId}/commitment` — 调整未进入出库执行的履约批次
  - `POST /app-api/v1/fulfillment-orders/{fulfillmentOrderId}/release` — 立即放行待执行的履约批次
  - `GET /app-api/v1/fulfillment-orders/{fulfillmentOrderId}/remaining-cancellation` — 取消剩余数量预览：只发出部分组件的组套按「没发出」「发出」各记几套，渠道能否自动补报
  - `GET /app-api/v1/sales-orders/{salesOrderId}/fulfillment-commitments` — 读取销售订单的待确认需求与履约批次
  - `POST /app-api/v1/sales-orders/{salesOrderId}/fulfillment-commitments` — 按销售行、数量和批次确认履约
- **FulfillmentDiagnosis 履约诊断**（1）
  - `GET /app-api/v1/sales-orders/{salesOrderId}/fulfillment-diagnosis` — 查询销售订单的履约诊断(为什么生成 / 为什么没生成履约单)
- **FulfillmentOrder 履约单**（12）
  - `GET /app-api/v1/fulfillment-orders` — 分页查询履约单
  - `POST /app-api/v1/fulfillment-orders/{foId}/outbound-orders` — 派单建出库单（SALES 销售出库）
  - `GET /app-api/v1/fulfillment-orders/{id}` — 获取履约单详情（含行项）
  - `POST /app-api/v1/fulfillment-orders/{id}/cancel` — 取消履约单（PENDING / IN_FULFILLMENT / EXCEPTION → CANCELLED）
  - `POST /app-api/v1/fulfillment-orders/{id}/fulfill` — 手动履约：登记发货并累加履约进度（仅对名下无活跃出库单的履约单开放）
  - `POST /app-api/v1/fulfillment-orders/{id}/outbound-orders/{obId}/ship-as-is` — 照原样发货：出库单撤不回（出库单上的取消或修改被仓库拒绝、改地址后撤不回、货在合并出库单里）时放弃这次撤单，货按原内容照发；挂起中的先解除挂起
  - `GET /app-api/v1/fulfillment-orders/{id}/outbound-uom-preview` — 派单出库 UOM 预览：按所选仓库把各行派单量换算成出库单位（不落库）
  - `POST /app-api/v1/fulfillment-orders/{id}/over-fulfillment/acknowledge` — 多发货提醒「已核对，关闭提醒」：记下当前多发量、操作人与备注，之后多发量不超过它就不再提醒
  - `POST /app-api/v1/fulfillment-orders/{id}/recover` — 恢复异常履约单（EXCEPTION → PENDING 并重新广播 FO 创建）
  - `POST /app-api/v1/fulfillment-orders/{id}/ship-to-binding` — 选择收货地址：这批货绑定的地址被渠道删了，从订单现有收货地址里挑一个绑给这批，再按新地址重新分仓
  - `POST /app-api/v1/fulfillment-orders/outbound-orders/{obId}/release-without-label` — 不等面单直接下发
  - `POST /app-api/v1/fulfillment-orders/outbound-orders/{obId}/retry` — 原单重试下发
- **FulfillmentOrderChangeRequest 履约单变更请求**（7）
  - `GET /app-api/v1/fulfillment/order-change-requests` — 变更请求列表（按当前商户）
  - `GET /app-api/v1/fulfillment/order-change-requests/{id}` — 查询变更请求详情
  - `POST /app-api/v1/fulfillment/order-change-requests/{id}/mark-resolved` — MANUAL_REQUIRED 状态的变更请求标为已手动处理
  - `POST /app-api/v1/fulfillment/order-change-requests/{id}/ship-as-usual` — 核对选中出库单恢复结果后，按仓库原单发货
  - `GET /app-api/v1/fulfillment/orders/{fulfillmentOrderId}/change-requests` — 按履约单查所有变更请求
  - `POST /app-api/v1/outbound-orders/{id}/dissolve` — 解散合并主单，并按当前来源状态关闭或继续执行
  - `GET /app-api/v1/sales-orders/{salesOrderId}/fulfillment-order-change-requests` — 按销售订单查所有变更请求
- **FulfillmentPromise 履约承诺明细**（3）
  - `POST /app-api/v1/fulfillment-orders/{fulfillmentOrderId}/repromise` — 重新承诺选中的行：没动过的单位按当前规则重算，销售单开着只用原商品时只按原商品重算
  - `GET /app-api/v1/sales-orders/{salesOrderId}/fulfillment-promises` — 读取销售订单各履约单的承诺明细
  - `PUT /app-api/v1/sales-orders/{salesOrderId}/promise-original-only` — 设销售单只用原商品：开着时所有履约单都不用替代商品；可同时把已承诺、没上出库单的单位按新开关重算
- **OfflineConfirmation 线下发货核实**（3）
  - `GET /app-api/v1/sales-orders/{salesOrderId}/offline-confirmations` — 查看本单的线下发货核实历史
  - `POST /app-api/v1/sales-orders/{salesOrderId}/offline-confirmations` — 凭证核实线下已发数量
  - `POST /app-api/v1/sales-orders/{salesOrderId}/offline-confirmations/{id}/revoke` — 撤销线下发货核实并重算履约状态
- **Outbound 出库单换仓**（7）
  - `GET /app-api/v1/outbound-reassignments` — 分页查询换仓单（可按状态 / 批次号 / 原出库单过滤）
  - `POST /app-api/v1/outbound-reassignments` — 批量创建换仓单（逐条独立成败，不整批原子）
  - `GET /app-api/v1/outbound-reassignments/{id}` — 换仓单详情
  - `POST /app-api/v1/outbound-reassignments/{id}/redirect` — 改派目标仓并重新入场
  - `POST /app-api/v1/outbound-reassignments/{id}/retry` — 重试（按失败阶段断点续跑）
  - `POST /app-api/v1/outbound-reassignments/{id}/void` — 作废
  - `GET /app-api/v1/outbound-reassignments/tab-counts` — 换仓单列表页签计数
- **Reassignment 换仓单**（2）
  - `GET /app-api/v1/reassignments` — 出库、入库换仓单合并分页，可按类型、状态、批次号筛选
  - `GET /app-api/v1/reassignments/tab-counts` — 出库、入库换仓单各状态的张数，可按类型筛选
- **SalesOrderProblem 订单问题清单**（1）
  - `GET /app-api/v1/sales-orders/{salesOrderId}/problems` — 查询销售订单现在要处理的问题（红的在前、黄的在后，每条带涉及的商品与能点的按钮）

## 接口详情

### Fulfillment Shipment

#### `POST /app-api/fulfillments/{fulfillmentId}/cancel` — 撤销渠道发货（只撤渠道侧，OMS 发货记录、履约单、出库单不动；渠道导入的镜像发货一并作废镜像履约单）
- **Path 参数**: `fulfillmentId*` (`string (int64)`)
- **Body** (`application/json`, 可选): `CancelFulfillmentRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/fulfillments/{fulfillmentId}/resync` — 重新触发渠道同步（对已有台账重发 created 事件，走 webhook→插件链路）
- **Path 参数**: `fulfillmentId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/fulfillments/{fulfillmentId}/tracking` — 更新发货运单信息并同步渠道
- **Path 参数**: `fulfillmentId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `UpdateFulfillmentTrackingRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/fulfillments/outbound-orders/{obId}/correct` — 按已确认的核对摘要修复指定出库单履约台账
- **Path 参数**: `obId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `FulfillmentShipmentController.CorrectionRequest`
- **Response** (`RespData.data`): `FulfillmentShipmentCorrectionPreview`

#### `GET /app-api/fulfillments/outbound-orders/{obId}/correction-preview` — 核对指定出库单有效凭证与履约台账差异
- **Path 参数**: `obId*` (`string (int64)`)
- **Response** (`RespData.data`): `FulfillmentShipmentCorrectionPreview`

### FulfillmentCommitment 履约承诺

#### `PUT /app-api/v1/fulfillment-orders/{fulfillmentOrderId}/commitment` — 调整未进入出库执行的履约批次
- **Path 参数**: `fulfillmentOrderId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `FulfillmentCommitmentUpdateRequest`
- **Response** (`RespData.data`): `FulfillmentCommitmentResponse`

#### `POST /app-api/v1/fulfillment-orders/{fulfillmentOrderId}/release` — 立即放行待执行的履约批次
- **Path 参数**: `fulfillmentOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/fulfillment-orders/{fulfillmentOrderId}/remaining-cancellation` — 取消剩余数量预览：只发出部分组件的组套按「没发出」「发出」各记几套，渠道能否自动补报
- **Path 参数**: `fulfillmentOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `RemainingCancellationPreviewResult`

#### `GET /app-api/v1/sales-orders/{salesOrderId}/fulfillment-commitments` — 读取销售订单的待确认需求与履约批次
- **Path 参数**: `salesOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `FulfillmentCommitmentContextResponse`

#### `POST /app-api/v1/sales-orders/{salesOrderId}/fulfillment-commitments` — 按销售行、数量和批次确认履约
- **Path 参数**: `salesOrderId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `FulfillmentCommitmentCreateRequest`
- **Response** (`RespData.data`): `FulfillmentCommitmentResponse`

### FulfillmentDiagnosis 履约诊断

#### `GET /app-api/v1/sales-orders/{salesOrderId}/fulfillment-diagnosis` — 查询销售订单的履约诊断(为什么生成 / 为什么没生成履约单)
- **Path 参数**: `salesOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `FulfillmentDiagnosisResponse`

### FulfillmentOrder 履约单

#### `GET /app-api/v1/fulfillment-orders` — 分页查询履约单
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`)
  - `status` (`string`)
  - `aggregateStatus` (`string`)
  - `type` (`string`)
  - `salesOrderId` (`string (int64)`)
  - `salesChannelId` (`string (int64)`)
  - `channelSyncStatus` (`string`)
- **Response** (`RespData.data`): `RespPage<FulfillmentOrderResponse>`

#### `POST /app-api/v1/fulfillment-orders/{foId}/outbound-orders` — 派单建出库单（SALES 销售出库）
> 前端 FO 详情页选仓派单：防超量 + 累加 committed_qty + 推进 FO，持久化后同步下发插件并回写状态
- **Path 参数**: `foId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesOutboundCreateRequest`
- **Response** (`RespData.data`): `SalesOutboundCreateResponse`

#### `GET /app-api/v1/fulfillment-orders/{id}` — 获取履约单详情（含行项）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `FulfillmentOrderResponse`

#### `POST /app-api/v1/fulfillment-orders/{id}/cancel` — 取消履约单（PENDING / IN_FULFILLMENT / EXCEPTION → CANCELLED）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `FulfillmentOrderCancelRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/fulfillment-orders/{id}/fulfill` — 手动履约：登记发货并累加履约进度（仅对名下无活跃出库单的履约单开放）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `FulfillmentOrderManualFulfillRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/fulfillment-orders/{id}/outbound-orders/{obId}/ship-as-is` — 照原样发货：出库单撤不回（出库单上的取消或修改被仓库拒绝、改地址后撤不回、货在合并出库单里）时放弃这次撤单，货按原内容照发；挂起中的先解除挂起
- **Path 参数**: `id*` (`string (int64)`)；`obId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/fulfillment-orders/{id}/outbound-uom-preview` — 派单出库 UOM 预览：按所选仓库把各行派单量换算成出库单位（不落库）
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**: `locationId*` (`string (int64)`)；`lineQtys` (`string`)
- **Response** (`RespData.data`): `OutboundUomPreviewResponse[]`

#### `POST /app-api/v1/fulfillment-orders/{id}/over-fulfillment/acknowledge` — 多发货提醒「已核对，关闭提醒」：记下当前多发量、操作人与备注，之后多发量不超过它就不再提醒
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `FulfillmentOrderOverFulfillmentAckRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/fulfillment-orders/{id}/recover` — 恢复异常履约单（EXCEPTION → PENDING 并重新广播 FO 创建）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/fulfillment-orders/{id}/ship-to-binding` — 选择收货地址：这批货绑定的地址被渠道删了，从订单现有收货地址里挑一个绑给这批，再按新地址重新分仓
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `FulfillmentOrderShipToBindingRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/fulfillment-orders/outbound-orders/{obId}/release-without-label` — 不等面单直接下发
> 解除等待面单挂起并下发仓库，由仓库照常出面单；之后拿到的渠道面单只补推仓库。返回 data=下发后的出库单状态；出库单已不在等面单或履约单正在取消 / 改单时报错
- **Path 参数**: `obId*` (`string (int64)`)
- **Response** (`RespData.data`): `string`

#### `POST /app-api/v1/fulfillment-orders/outbound-orders/{obId}/retry` — 原单重试下发
> 已拒单 / 失败的出库单清空错误码后重新下发到仓库，库存占用按 SALES / OTHER 分流重占；已过最晚发货时间被拦下的单，请求体带 lateShipmentReason 即确认迟发后再下发；仓库存在性无法确认时，请求体带 presenceUnknownConfirmed=true 表示运营确认风险后继续下发
- **Path 参数**: `obId*` (`string (int64)`)
- **Body** (`application/json`, 可选): `OutboundRetryRequest`
- **Response** (`RespData.data`): `SalesOutboundCreateResponse`

### FulfillmentOrderChangeRequest 履约单变更请求

#### `GET /app-api/v1/fulfillment/order-change-requests` — 变更请求列表（按当前商户）
- **Query 参数**:
  - `salesOrderId` (`string (int64)`)
  - `fulfillmentOrderId` (`string (int64)`)
  - `status` (`string`)
  - `changeType` (`string`)
  - `pageNo` (`int32`): 默认: `1`
  - `pageSize` (`int32`): 默认: `20`
- **Response** (`RespData.data`): `FulfillmentOrderChangeRequestController.ChangeRequestListResponse`

#### `GET /app-api/v1/fulfillment/order-change-requests/{id}` — 查询变更请求详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `FulfillmentOrderChangeRequestResponse`

#### `POST /app-api/v1/fulfillment/order-change-requests/{id}/mark-resolved` — MANUAL_REQUIRED 状态的变更请求标为已手动处理
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `MarkResolvedRequest`
- **Response** (`RespData.data`): `FulfillmentOrderChangeRequestResponse`

#### `POST /app-api/v1/fulfillment/order-change-requests/{id}/ship-as-usual` — 核对选中出库单恢复结果后，按仓库原单发货
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `ShipAsUsualRequest`
- **Response** (`RespData.data`): `FulfillmentOrderChangeRequestResponse`

#### `GET /app-api/v1/fulfillment/orders/{fulfillmentOrderId}/change-requests` — 按履约单查所有变更请求
- **Path 参数**: `fulfillmentOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `FulfillmentOrderChangeRequestResponse[]`

#### `POST /app-api/v1/outbound-orders/{id}/dissolve` — 解散合并主单，并按当前来源状态关闭或继续执行
> URL 保持不变，来源资格与旧地址重建由履约侧同步编排。
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `OutboundMergeDissolveView`

#### `GET /app-api/v1/sales-orders/{salesOrderId}/fulfillment-order-change-requests` — 按销售订单查所有变更请求
- **Path 参数**: `salesOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `FulfillmentOrderChangeRequestResponse[]`

### FulfillmentPromise 履约承诺明细

#### `POST /app-api/v1/fulfillment-orders/{fulfillmentOrderId}/repromise` — 重新承诺选中的行：没动过的单位按当前规则重算，销售单开着只用原商品时只按原商品重算
- **Path 参数**: `fulfillmentOrderId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `FulfillmentRepromiseRequest`
- **Response** (`RespData.data`): `FulfillmentRepromiseResponse`

#### `GET /app-api/v1/sales-orders/{salesOrderId}/fulfillment-promises` — 读取销售订单各履约单的承诺明细
- **Path 参数**: `salesOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `FulfillmentPromiseViewResult`

#### `PUT /app-api/v1/sales-orders/{salesOrderId}/promise-original-only` — 设销售单只用原商品：开着时所有履约单都不用替代商品；可同时把已承诺、没上出库单的单位按新开关重算
- **Path 参数**: `salesOrderId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `PromiseOriginalOnlyRequest`
- **Response** (`RespData.data`): `PromiseOriginalOnlyResponse`

### OfflineConfirmation 线下发货核实

#### `GET /app-api/v1/sales-orders/{salesOrderId}/offline-confirmations` — 查看本单的线下发货核实历史
- **Path 参数**: `salesOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `OfflineConfirmationResult[]`

#### `POST /app-api/v1/sales-orders/{salesOrderId}/offline-confirmations` — 凭证核实线下已发数量
- **Path 参数**: `salesOrderId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `OfflineConfirmationController.ConfirmRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/sales-orders/{salesOrderId}/offline-confirmations/{id}/revoke` — 撤销线下发货核实并重算履约状态
- **Path 参数**: `salesOrderId*` (`string (int64)`)；`id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `OfflineConfirmationController.RevokeRequest`
- **Response** (`RespData.data`): `boolean`

### Outbound 出库单换仓

#### `GET /app-api/v1/outbound-reassignments` — 分页查询换仓单（可按状态 / 批次号 / 原出库单过滤）
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `statuses` (`string[]`): repeat-key
  - `batchNo` (`string`)
  - `outboundOrderId` (`string (int64)`)
- **Response** (`RespData.data`): `RespPage<OutboundReassignmentResponse>`

#### `POST /app-api/v1/outbound-reassignments` — 批量创建换仓单（逐条独立成败，不整批原子）
> 逐条预检与落库，成功的共享批次号；一条坏单不堵死整批。原单未下发的场景在本次请求内就能走完，已下发的停在「撤原仓单中」等仓库回执
- **Body** (`application/json`, 必填): `OutboundReassignCreateRequest`
- **Response** (`RespData.data`): `OutboundReassignCreateResponse`

#### `GET /app-api/v1/outbound-reassignments/{id}` — 换仓单详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `OutboundReassignmentResponse`

#### `POST /app-api/v1/outbound-reassignments/{id}/redirect` — 改派目标仓并重新入场
> 仅失败态可改派；目标仓已经建出单来的不许改派——货已经承诺在那个仓，此时改换仓单的目标仓只会让单据说谎
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `OutboundReassignRedirectRequest`
- **Response** (`RespData.data`): `OutboundReassignmentResponse`

#### `POST /app-api/v1/outbound-reassignments/{id}/retry` — 重试（按失败阶段断点续跑）
> 撤原仓失败的重跑撤单；目标仓下发失败的——还没建出单的重新建，已经建出单的对那张新单重试下发，不会建第二张。人工与自动共用重试计数，人工重试过之后自动重试给人让位
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `OutboundReassignRetryRequest`
- **Response** (`RespData.data`): `OutboundReassignmentResponse`

#### `POST /app-api/v1/outbound-reassignments/{id}/void` — 作废
> 只允许从「待执行」发起——后面的阶段原单已经动过了
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `OutboundReassignmentResponse`

#### `GET /app-api/v1/outbound-reassignments/tab-counts` — 换仓单列表页签计数
> 一次返回本商户换仓单总数与各状态分布，各桶数字由前端按桶定义折叠
- **Response** (`RespData.data`): `OutboundReassignmentTabCountsResponse`

### Reassignment 换仓单

#### `GET /app-api/v1/reassignments` — 出库、入库换仓单合并分页，可按类型、状态、批次号筛选
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `types` (`string[]`): repeat-key；OUTBOUND / INBOUND，不传为全部
  - `statuses` (`string[]`): repeat-key；PENDING / CANCELLING / DISPATCHING / COMPLETED / FAILED / VOIDED，不传为全部
  - `batchNo` (`string`)
- **Response** (`RespData.data`): `RespPage<ReassignmentResponse>`

#### `GET /app-api/v1/reassignments/tab-counts` — 出库、入库换仓单各状态的张数，可按类型筛选
- **Query 参数**:
  - `types` (`string[]`): repeat-key；OUTBOUND / INBOUND，不传为全部
- **Response** (`RespData.data`): `ReassignmentTabCountsResponse`

### SalesOrderProblem 订单问题清单

#### `GET /app-api/v1/sales-orders/{salesOrderId}/problems` — 查询销售订单现在要处理的问题（红的在前、黄的在后，每条带涉及的商品与能点的按钮）
- **Path 参数**: `salesOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesOrderProblemResult[]`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `CancelFulfillmentRequest`
撤销发货请求体（运营端）。
- `reason` (`string`): 撤销原因（可空）

#### `FulfillmentCommitmentContextResponse`
销售订单履约承诺上下文。 `shipNoLaterCheckEnabled`：零售商开了「超过最晚发货时间检查」，承诺发货日晚于最晚发货时间要填迟发原因； `cancelAfter`：订单的取消截止时刻（UTC），可空；`cancelAfterCheckEnabled`：零售商开了「超过取消截止时间检查」， 承诺发货日晚于取消截止要填原因（一个原因同时越过最晚发货）； `retailerTimeZone`：零售商时区（IANA 名，空按 UTC），发货窗按它显示当地日期。
- `salesOrderId` (`string`)
- `expectedSalesOrderVersion` (`int32`)
- `commitmentRevision` (`int64 (number | string)`)
- `commitmentMode` (`string`)
- `canCommit` (`boolean`)
- `allowPartialShipment` (`boolean`)
- `backorderDateRequired` (`boolean`)
- `shipNotBefore` (`string (date-time)`)
- `shipNoLater` (`string (date-time)`)
- `shipNoLaterCheckEnabled` (`boolean`)
- `cancelAfter` (`string (date-time)`)
- `cancelAfterCheckEnabled` (`boolean`)
- `retailerTimeZone` (`string`)
- `lines` (`FulfillmentCommitmentContextResponse.Line[]`)
- `batches` (`FulfillmentCommitmentContextResponse.Batch[]`)

#### `FulfillmentCommitmentContextResponse.Address`
- `externalId` (`string`)
- `contactName` (`string`)
- `company` (`string`)
- `phone` (`string`)
- `email` (`string`)
- `country` (`string`)
- `countryCode` (`string`)
- `province` (`string`)
- `provinceCode` (`string`)
- `city` (`string`)
- `district` (`string`)
- `street1` (`string`)
- `street2` (`string`)
- `postalCode` (`string`)
- `storeNo` (`string`)

#### `FulfillmentCommitmentContextResponse.Batch`
- `fulfillmentOrderId` (`string`)
- `fulfillmentOrderNo` (`string`)
- `version` (`int32`)
- `status` (`string`)
- `commitmentKey` (`string`)
- `expectedShipAt` (`string (date-time)`)
- `releaseAt` (`string (date-time)`)
- `shipTo` (`FulfillmentCommitmentContextResponse.Address`)
- `lines` (`FulfillmentCommitmentContextResponse.BatchLine[]`)

#### `FulfillmentCommitmentContextResponse.BatchLine`
- `fulfillmentOrderLineId` (`string`)
- `salesOrderItemId` (`string`)
- `sourceSalesQuantity` (`int32`)
- `uomCode` (`string`)

#### `FulfillmentCommitmentContextResponse.Line`
- `salesOrderItemId` (`string`)
- `lineNo` (`int32`)
- `sku` (`string`)
- `uomCode` (`string`)
- `orderedQuantity` (`int32`)
- `effectiveDemand` (`int32`)
- `fulfilledQuantity` (`int32`)
- `committedQuantity` (`int32`)
- `remainingQuantity` (`int32`)
- `channelReportedQuantity` (`int32`)
- `pendingVerificationQuantity` (`int32`)
- `awaitingChannelReceipt` (`boolean`)
- `overReportedQuantity` (`int32`)
- `offlineConfirmedQuantity` (`int32`)

#### `FulfillmentCommitmentCreateRequest`
人工确认履约请求。
- `expectedSalesOrderVersion*` (`int32`): 前端读到的销售订单乐观锁版本。
- `requestKey*` (`string`): 长度: [0, 80]；一次点击生成并在重试时复用的幂等键。
- `shipmentReviewConfirmed` (`boolean`): 已对待核实商品逐行确认仍需仓库发货。
- `batches*` (`FulfillmentCommitmentCreateRequest.Batch[]`): 本次确认的交付批次。
- `lateShipmentReason` (`string`): 长度: [0, 512]；迟发原因：零售商开了「超过最晚发货时间检查」、承诺发货日晚于订单最晚发货时间时必填，填了才放行， 原因记进订单时间线；其余情况忽略。

#### `FulfillmentCommitmentCreateRequest.Batch`
一个交付批次。
- `batchKey*` (`string`): 长度: [0, 40]
- `shipToAddressExternalId` (`string`): 可空；为空时按销售行已有地址绑定分组。
- `expectedShipAt` (`string (date-time)`): 面向客户的承诺发货时刻，可空表示待定。
- `releaseAt` (`string (date-time)`): 允许仓库执行的时刻；可空表示交期待定，须先改期才能放行。
- `lines*` (`FulfillmentCommitmentCreateRequest.Line[]`)

#### `FulfillmentCommitmentCreateRequest.Line`
批次中的销售行数量。
- `salesOrderItemId*` (`string (int64)`)
- `quantity*` (`int32`): 范围: >= 1

#### `FulfillmentCommitmentResponse`
履约承诺提交响应。
- `commitmentRevision` (`int64 (number | string)`)
- `fulfillmentOrders` (`FulfillmentCommitmentResponse.Order[]`)

#### `FulfillmentCommitmentResponse.Order`
- `id` (`string`)
- `orderNo` (`string`)
- `status` (`string`)
- `exceptionType` (`string`): 异常类型码，非空表示这张单建出来了但发不出去，停在 CREATED 等补配置。 取值见 `FulfillmentExceptionCodes`，如 WAREHOUSE_SKU_MISSING / UOM_MISSING / SHIP_TO_ADDRESS_INCOMPLETE / RESERVE_FAILED。
- `exceptionReason` (`string`): 异常原因（英文，已脱敏），直接展示给商户说明要补什么。

#### `FulfillmentCommitmentUpdateRequest`
未进入出库执行的 FO 承诺调整请求。
- `expectedVersion*` (`int32`)
- `expectedShipAt` (`string (date-time)`): 面向客户的承诺发货时刻；显式传 null 表示改为待定。
- `releaseAt` (`string (date-time)`): 允许执行时刻；显式传 null 表示交期待定，须再次改期后才能放行。
- `lines*` (`FulfillmentCommitmentUpdateRequest.Line[]`)
- `lateShipmentReason` (`string`): 长度: [0, 512]；迟发原因：零售商开了「超过最晚发货时间检查」、承诺发货日晚于订单最晚发货时间时必填，填了才放行， 原因记进订单时间线；其余情况忽略。

#### `FulfillmentCommitmentUpdateRequest.Line`
- `salesOrderItemId*` (`string (int64)`)
- `quantity*` (`int32`): 新的销售单位承诺量；0 表示取消该行。

#### `FulfillmentDiagnosisResponse`
履约诊断响应：回答「这个销售订单为什么生成 / 为什么没生成履约单」。 四段链路(`ORDER_READY → DECISION → FO_CREATED → DISPATCH`)的只读投影， 由 SO 状态 + 最近一次决策评估轨迹 + 关联 FO 状态实时合成，不落库。 本响应只输出结构化 `reasonCode`，业务可读文案与处理建议由前端 i18n 翻译， 以同时支持中英双语并让"给业务用户看"的文案集中在前端维护。
- `salesOrderId` (`string (int64)`): 销售订单 id
- `outcome` (`string`): FULFILLED_CREATED 已生成履约单 / NOT_CREATED 未生成
- `headlineReasonCode` (`string`): 顶部结论核心码：未生成时=卡点阶段原因码；已生成时=派单阶段状态码
- `blockingStage` (`string`): 未生成时第一个卡住的阶段 stage；已生成为 null
- `primaryFulfillmentOrderId` (`string (int64)`): 已生成时的主履约单 id；未生成为 null
- `primaryFulfillmentOrderNo` (`string`): 已生成时的主履约单号；未生成为 null
- `evaluatedAt` (`string (date-time)`): 最近一次决策评估时间；从未评估为 null
- `reEvaluable` (`boolean`): 是否可手动重新评估(订单仍可履约且无活跃 FO 时为 true：HELD 被拦重评、READY 无单补建)
- `stages` (`FulfillmentDiagnosisResponse.Stage[]`): 四段链路逐阶段诊断

#### `FulfillmentDiagnosisResponse.FulfillmentOrderRef`
关联履约单概要。
- `id` (`string (int64)`): 履约单 id
- `orderNo` (`string`): 履约单号，例：FO-20260530-00007
- `status` (`string`): 履约单状态，例：PENDING / IN_FULFILLMENT（异常走正交 exception_flag 不占主状态）
- `rejectedCode` (`string`): 派单/下发失败码；正常为 null
- `rejectedReason` (`string`): 派单/下发失败原文；正常为 null

#### `FulfillmentDiagnosisResponse.RuleItem`
决策阶段单条规则结果。
- `ruleCode` (`string`): 规则代码，例：COUNTRY
- `ruleSource` (`string`): BUILTIN / PLUGIN
- `passed` (`boolean`): 是否通过
- `reasonCode` (`string`): 不通过原因码，例：COUNTRY_IN_BLACKLIST；通过为 null
- `reasonMessage` (`string`): 原因原文(技术描述)；通过为 null
- `reasonArgs` (`map<string, object>`): 结构化原因参数（如 `{required, current}`），供前端 i18n 模板拼可读句；通过的规则为 null

#### `FulfillmentDiagnosisResponse.Stage`
单个链路阶段的诊断。
- `stage` (`string`): 阶段码：ORDER_READY / DECISION / FO_CREATED / DISPATCH
- `state` (`string`): 阶段状态：PASS / HELD / BLOCKED / PENDING / NOT_STARTED / SKIPPED
- `reasonCode` (`string`): 该阶段关键原因码；无特殊为 null
- `reasonMessage` (`string`): 原因原文(技术描述，前端默认折叠)；无为 null
- `rules` (`FulfillmentDiagnosisResponse.RuleItem[]`): 仅 DECISION 阶段：逐条规则结果；其他阶段为 null
- `fulfillmentOrders` (`FulfillmentDiagnosisResponse.FulfillmentOrderRef[]`): 仅 FO_CREATED / DISPATCH 阶段：关联履约单概要；其他阶段为 null

#### `FulfillmentOrderCancelRequest`
履约单取消 — 请求。
- `reason` (`string`): 取消原因（可选）
- `cancelShippingOrders` (`boolean`): 是否同步取消名下出库单的关联运单并处理面单：true 取消（经 OMS 物流买的面单向承运商作废申请退款，上传面单与渠道面单在 OMS 本地作废）/ false 保留；不传表示弹窗没给这个选项（没有可取消的运单），按默认处理。出库单实际取消后才执行。

#### `FulfillmentOrderChangeRequestController.ChangeRequestListResponse`
列表响应
- `list` (`FulfillmentOrderChangeRequestResponse[]`): 改单申请列表
- `total` (`int64 (number | string)`): 总条数

#### `FulfillmentOrderChangeRequestResponse`
履约单变更请求 响应 DTO。
- `id` (`string (int64)`): 请求 ID
- `salesOrderId` (`string (int64)`): 关联销售订单
- `fulfillmentOrderId` (`string (int64)`): 关联履约单（CREATE 类型为 null）
- `salesOrderRevisionId` (`string (int64)`): 触发时 SO 第 N 版（雪花 ID，可空）
- `salesOrderChangeId` (`string (int64)`)
- `salesOrderChangeItemId` (`string (int64)`)
- `outboundOrderId` (`string (int64)`)
- `effectKey` (`string`)
- `evaluationRevision` (`int64 (number | string)`)
- `dispatchBlocked` (`boolean`)
- `changeType` (`string`): 变更类型
- `changeReasonCode` (`string`): 业务原因码
- `requestedChangeJson` (`map<string, object>`): 具体变更内容
- `status` (`string`): 请求状态
- `applyStrategy` (`string`): 应用策略
- `rejectedCode` (`string`): 拒绝码
- `rejectedReason` (`string`): 拒绝原因
- `foStatusWhenEvaluated` (`string`): 评估时 FO 状态
- `appliedAt` (`string (date-time)`): 应用时间
- `resolvedAt` (`string (date-time)`): 人工标已处理时间
- `resolvedBy` (`string`): 人工标已处理操作账号
- `resolvedRemark` (`string`): 人工标已处理说明
- `createTime` (`string (date-time)`): 创建时间
- `creator` (`string`): 创建账号
- `creatorName` (`string`): 创建人姓名：creator 是真人用户 id 时反查 IAM 得到，反查不到为 null（前端回落「手工」）
- `creatorEmail` (`string`): 创建人邮箱：与 creatorName 同源，前端挂 hover 提示区分重名；反查不到为 null
- `resolvedByName` (`string`): 人工处理人姓名：resolvedBy 是真人用户 id 时反查 IAM 得到，反查不到为 null（前端回落「手工」）
- `resolvedByEmail` (`string`): 人工处理人邮箱：与 resolvedByName 同源；反查不到为 null

#### `FulfillmentOrderLineResponse`
履约单行项 — 响应。
- `id` (`string (int64)`)
- `fulfillmentOrderId` (`string (int64)`)
- `salesOrderLineId` (`string (int64)`)
- `masterVariantId` (`string (int64)`): OMS 主数据 master_variant.id（V35 落锚 / V38 暴露给前端）
- `warehouseSku` (`string`): 仓库视角 SKU（V38 快照落库；NULL 表示未命中映射，下发时回退 sku）
- `sku` (`string`): OMS SKU 编码
- `productName` (`string`): 商品名称
- `variantName` (`string`): 规格名称
- `uomCode` (`string`): 销售单位编码；quantity / requiredQty / committedQty / fulfilledQty 均为此口径
- `quantity` (`int32`): 该行数量（销售单位口径）
- `sourceSalesQty` (`int32`): 来源销售订单单位的冻结承诺量；组合品组件行均保存同一销售数量。
- `baseQty` (`number`): 该行下单量换算成基准 UOM 的总量；前端按 baseQty/quantity 折算出库数量到 base UOM 再与可用量比对。NULL 仅在换算失败（缺 UOM 映射）时出现，1:1 正常情况落 quantity×1 不缺失；预留占用阶段据此标异常，下游折算/展示按 1:1 容错兜底
- `baseUomCode` (`string`): 库存基准单位编码，与 baseQty 配对落库；销售单位无法换算时为空
- `requiredQty` (`int32`): 总共要履约的数量（防超发上限；前端「剩余可发 = requiredQty − fulfilledQty」）
- `committedQty` (`int32`): 已安排出去的数量（出库单占用 + 手动履约累加）
- `fulfilledQty` (`int32`): 实际已发货数量
- `lineStatus` (`string`): 行级状态：ACTIVE（参与履约）/ CANCELLED（已取消，保留供审计、不参与履约）。对应 fulfillment_order_line.line_status
- `referenceNo` (`string`): 行项参考号
- `lotNo` (`string`): 批次号
- `remark` (`string`): 行备注
- `extraAttributes` (`map<string, object>`): 行级扩展属性
- `createTime` (`string (date-time)`): 记录创建时间
- `updateTime` (`string (date-time)`): 记录最后更新时间

#### `FulfillmentOrderManualFulfillRequest`
履约单手动履约（登记发货）请求。 仅对名下无活跃出库单的「纯人工履约单」开放：选择若干履约行、各填发货数量， 运单号 / 承运商为可选。提交后累加履约进度、发满即完成、回写销售订单。
- `lines*` (`FulfillmentOrderManualFulfillRequest.Line[]`): 本次履约的行项（至少一行）
- `carrierCode` (`string`): 承运商代码（可选）
- `carrierName` (`string`): 承运商名称（可选）
- `trackingNumber` (`string`): 长度: [0, 128]；运单号（可选）
- `trackingNumbers` (`string[]`): 全部运单号，首项为主号。未提供时使用 trackingNumber，空数组表示清空。
- `trackingUrl` (`string`): 物流追踪 URL（可选）
- `remark` (`string`): 备注（可选）

#### `FulfillmentOrderManualFulfillRequest.Line`
- `fulfillmentOrderLineId*` (`string (int64)`): 履约单行 ID
- `quantity*` (`int32`): 本次发货数量（正整数，不超过该行剩余可发量）

#### `FulfillmentOrderOverFulfillmentAckRequest`
多发货提醒「已核对，关闭提醒」— 请求。
- `note` (`string`): 长度: [0, 512]；核对备注（可选），例：多发的 1 件已和买家确认补收货款

#### `FulfillmentOrderResponse`
- `id` (`string (int64)`)
- `orderNo` (`string`): 履约单号
- `type` (`string`): 履约类型：SALES / RETURN / TRANSFER / EXCHANGE
- `status` (`string`): 履约单状态：PENDING / IN_FULFILLMENT / COMPLETED / CANCELLED
- `salesOrderId` (`string (int64)`)
- `salesOrderNo` (`string`): 来源销售订单号
- `externalOrderNo` (`string`): 外部系统（WMS）的履约单号，插件接单后回写，例：DN-7004216
- `externalOrderId` (`string`): 外部系统的履约单内部 ID
- `accountingCode` (`string`): 会计编码，快照自销售订单扩展，例：ACCT-US
- `originType` (`string`): 履约单来源：OMS_SYSTEM 系统派单 / OMS_MANUAL 手工建单 / EXTERNAL_IMPORT 外部平台导入
- `originAppInstallationId` (`string (int64)`)
- `originExternalId` (`string`): 来源外部履约 id，例：Shopify Fulfillment GID
- `originExternalNo` (`string`): 来源外部履约展示号，例：#1057-F1
- `purchaseOrderNo` (`string`): 客户采购单号（PO Number），快照自销售订单
- `shipToName` (`string`): 收货人姓名
- `shipToPhone` (`string`): 收货电话
- `shipToCountry` (`string`): 收货国家
- `shipToProvince` (`string`): 收货省/州
- `shipToCity` (`string`): 收货城市
- `shipToDistrict` (`string`): 收货区县
- `shipToStreet` (`string`): 收货街道/详细地址
- `shipToStreet2` (`string`): 收货街道第二行（公寓号 / 套房号等）
- `shipToPostalCode` (`string`): 收货邮编
- `shipToAddressExternalId` (`string`): 本单收货地址在 SO 地址子表的 externalId 绑定（存量单地址 FO 为 null）
- `buyerDataPurgedAt` (`string (date-time)`): 按渠道要求清除买家与收货人信息的时刻（UTC）；未清除为空
- `expectedShipDate` (`string (date-time)`): 预计发货时间
- `releaseAt` (`string (date-time)`): 允许生成并下发出库执行单的时间；空表示交期待定，须先补日期。
- `commitmentKey` (`string`): 创建承诺时的稳定幂等键。
- `exceptionFlag` (`int32`): 异常旗：1 有未清异常 / 0 正常
- `exceptionType` (`string`): 异常原因码，例：UNABLE_TO_ALLOCATE 无仓可发 / UOM_MISSING 缺单位换算 / RESERVE_FAILED 预留失败 / OUTBOUND_SHORT_CLOSED 出库单短装关闭联动；无异常为 null
- `exceptionReason` (`string`): 异常原因明文；无异常为 null
- `exceptionAt` (`string (date-time)`): 异常置旗时间；无异常为 null
- `remark` (`string`): 备注
- `createTime` (`string (date-time)`): 记录创建时间
- `updateTime` (`string (date-time)`): 记录最后更新时间
- `version` (`int32`): 乐观锁版本。
- `lines` (`FulfillmentOrderLineResponse[]`): 履约单行项；详情视图非空，列表视图为 null
- `aggregateStatus` (`string`): 聚合态：DECISION_PENDING / HELD / READY / IN_FULFILLMENT / PARTIAL_COMPLETED / COMPLETED / EXCEPTION / CANCELLED。 由 FO.status + 来源 SO 决策标签 + 下游 OB 状态分布合算， 取值对照见 `com.item.linker.oms.fulfillment.order.domain.enums.FulfillmentOrderAggregateStatusEnum`。
- `decisionStatus` (`string`): 来源 SO 的决策标签：READY / HELD / SKIPPED / NOT_EVALUATED / TERMINATED；FO 没有关联 SO 时为 null
- `outboundOrders` (`OutboundOrderSummary[]`): 下游 OutboundOrder 摘要列表（按 id 升序）；未派单时为空列表
- `pendingChangeRequestCount` (`int32`): 未结案变更请求数（status ∈ {PENDING, MANUAL_REQUIRED}）

#### `FulfillmentOrderShipToBindingRequest`
选择收货地址 — 请求：这批货绑定的地址被渠道删了，从订单现有收货地址里挑一个绑给这批。
- `addressExternalId*` (`string`): 订单上某条收货地址的渠道标识（地址 externalId），例 gid://shopify/MailingAddress/123

#### `FulfillmentPromiseViewResult`
一张销售单各履约单的承诺明细：履约页签展示每行由哪些商品承担、已派待派，重新承诺弹窗用修订号和可重新承诺量。
- `fulfillmentOrders` (`FulfillmentPromiseViewResult.Order[]`): 这张销售单的全部履约单（不限状态），按履约单 id 升序

#### `FulfillmentPromiseViewResult.Line`
Use revision when recalculating this line. movableQty counts untouched ordered units, including only complete bundle sets.
- `fulfillmentOrderLineId` (`string (int64)`): 履约行 id
- `salesOrderLineId` (`string (int64)`): 来源销售行 id，可空
- `masterVariantId` (`string (int64)`): 行上商品（原商品）
- `sku` (`string`): 行上商品 SKU
- `uomCode` (`string`): 行的下单单位，可空
- `quantity` (`int32`): 行数量，例 5
- `revision` (`int32`): 这一行承诺明细的最大修订号，重新承诺时回传；没有明细为 0
- `hasPromise` (`boolean`): 有没有承诺明细（老单没有）
- `bundleVariantId` (`string (int64)`): 组套组件行所属的组套商品；普通行为空
- `bundleSku` (`string`): 组套商品 SKU；普通行为空
- `bundleQtyPerSet` (`int32`): 每套几个本组件；普通行为空
- `movableQty` (`int32`): 现在能重新承诺的量：完全没动过的单位，组套按完整套折回本组件的量
- `unexecutedQty` (`int32`): 待派：各份有效明细还没执行完的覆盖量之和
- `lineVariantPendingHandoffQty` (`number`): 行上商品（原商品）已建出库单、实物还没接住的量，可有小数
- `parts` (`FulfillmentPromiseViewResult.Part[]`): 各份明细（不限状态），按执行顺序：有效的在前

#### `FulfillmentPromiseViewResult.Order`
一张履约单。
- `fulfillmentOrderId` (`string (int64)`): 履约单 id
- `status` (`string`): 履约单状态，例 PENDING
- `repromisable` (`boolean`): 状态允许运营点「重新承诺」：待放行、待分仓、履约中
- `lines` (`FulfillmentPromiseViewResult.Line[]`): 活跃行，按行 id 升序

#### `FulfillmentPromiseViewResult.Part`
PLAIN, SUPPLIED, SHORT or SUBSTITUTE. coveredQty is in ordered units. qty and executedQty use the actual item unit. CLOSED parts are historical.
- `promiseId` (`string (int64)`): 明细 id
- `kind` (`string`): PLAIN 未核供应 / SUPPLIED 有供应 / SHORT 欠货 / SUBSTITUTE 替代品
- `status` (`string`): OPEN 有效 / CLOSED 已关
- `state` (`string`): 展示用：PENDING 有效且还有没派的 / DONE 有效且已全部派出 / CLOSED 已关
- `revision` (`int32`): 修订号
- `masterVariantId` (`string (int64)`): 实际商品：原商品份是行上商品，替代份是替代商品
- `sku` (`string`): 实际商品 SKU
- `coveredQty` (`int32`): 覆盖几个行上商品（行的下单单位）
- `qty` (`int32`): 实际商品数量：原商品份等于覆盖量，替代份 = 覆盖量 × 倍率（规则单位）
- `uomCode` (`string`): 实际商品单位：原商品份是行的下单单位，替代份是规则单位
- `ruleId` (`string (int64)`): 替代规则 id，只有替代份有
- `rulePriority` (`int32`): 规则优先级，只有替代份有
- `ruleRatio` (`int32`): 1 个行上商品下单单位 = 几个替代品规则单位，只有替代份有
- `executedQty` (`number`): 已派，按本份自己的单位，可有小数：含已建出库单还没交接的、被仓库拒绝停放的、人工登记的
- `unexecutedCoveredQty` (`int32`): 待派，覆盖单位（行的下单单位）
- `pendingHandoffQty` (`number`): 已建出库单、实物还没接住的量（规则单位），只有替代份有；原商品份看行上的
- `manualCoveredQty` (`int32`): 人工登记分摊到本份的覆盖单位

#### `FulfillmentRepromiseRequest`
运营在履约单上点「重新承诺」：选中的行和页面看到的修订号；组套选任一组件，后端扩到整组。
- `lines*` (`FulfillmentRepromiseRequest.Line[]`): One current revision per selected fulfillment line. Selecting a component includes the bundle group.

#### `FulfillmentRepromiseRequest.Line`
One current revision per selected fulfillment line. Selecting a component includes the bundle group.
- `fulfillmentOrderLineId*` (`string (int64)`): Fulfillment line ID from the promise view.
- `expectedRevision*` (`int32`): Revision observed in the promise view, including zero for a line without a promise.

#### `FulfillmentRepromiseResponse`
重新承诺的结果。
- `revisedLines` (`int32`): 改了承担方式、加了修订的行数
- `unchangedLines` (`int32`): 重算结果和原承诺相同、没加修订的行数

#### `FulfillmentShipmentController.CorrectionRequest`
- `digest*` (`string`)

#### `FulfillmentShipmentCorrectionPreview`
- `digest` (`string`)
- `changes` (`FulfillmentShipmentCorrectionPreview.Change[]`)

#### `FulfillmentShipmentCorrectionPreview.Change`
- `fulfillmentId` (`string (int64)`)
- `fulfillmentOrderId` (`string (int64)`)
- `externalId` (`string`)
- `before` (`map<string, int32>`)
- `after` (`map<string, int32>`)
- `previousLines` (`FulfillmentShipmentCorrectionPreview.LineDetail[]`)
- `lines` (`FulfillmentShipmentCorrectionPreview.LineDetail[]`)
- `previousTracking` (`FulfillmentShipmentCorrectionPreview.Tracking`)
- `tracking` (`FulfillmentShipmentCorrectionPreview.Tracking`)

#### `FulfillmentShipmentCorrectionPreview.LineDetail`
- `fulfillmentOrderLineId` (`string (int64)`)
- `outboundOrderLineId` (`string (int64)`)
- `masterVariantId` (`string (int64)`)
- `sku` (`string`)
- `quantity` (`int32`)

#### `FulfillmentShipmentCorrectionPreview.Tracking`
- `carrierCode` (`string`)
- `carrierName` (`string`)
- `trackingNumber` (`string`)
- `trackingNumbers` (`string[]`)
- `trackingUrl` (`string`)
- `shippedAt` (`string (date-time)`)
- `remark` (`string`)

#### `MarkResolvedRequest`
MANUAL_REQUIRED 变更请求「标为已手动处理」入参。
- `remark` (`string`): 运营操作说明

#### `OfflineConfirmationController.ConfirmRequest`
- `expectedSalesOrderVersion*` (`int32`)
- `salesOrderItemId*` (`string (int64)`)
- `quantity` (`int32`)
- `shippedAt*` (`string (date-time)`)
- `evidence*` (`string`): 长度: [0, 128]
- `note*` (`string`): 长度: [0, 512]
- `requestKey*` (`string`): 长度: [0, 80]

#### `OfflineConfirmationController.RevokeRequest`
- `expectedSalesOrderVersion*` (`int32`)
- `reason*` (`string`): 长度: [0, 512]

#### `OfflineConfirmationResult`
人工核实的原始凭证和当前仍由该凭证贡献的数量。
- `id` (`string`)
- `salesOrderItemId` (`string`)
- `quantity` (`int32`)
- `effectiveQuantity` (`int32`)
- `evidence` (`string`)
- `shippedAt` (`string (date-time)`)
- `note` (`string`)
- `confirmedBy` (`string`)
- `confirmedAt` (`string (date-time)`)
- `matchedChannelId` (`string`)
- `revokedAt` (`string (date-time)`)
- `revokedBy` (`string`)
- `revokeReason` (`string`)

#### `OutboundMergeDissolveView`
行已退回的原出库单，包含因来源停止或旧内容失效而已取消的原单。
- `restoredOrderIds` (`string (int64)[]`)
- `restoredOrderNos` (`string[]`)

#### `OutboundOrderSummary`
履约单详情/列表中内嵌的出库单摘要。 履约单是决策聚合视图，下游派出的实际执行单是 OutboundOrder。聚合视图在列表/详情上 展示每张 OB 的关键状态，让运营从 FO 视角直接看到「这张履约单派到哪些仓库、哪个仓库 走到哪一步」，不必跳出去翻 OB 列表。 时间戳字段供销售订单详情时间线读时聚合 OB 生命周期事件（创建/发货/签收/取消）使用， OB 无独立的取消时间戳列，取消时刻以 `updateTime` 近似。
- `id` (`string (int64)`): 出库单 ID
- `orderNo` (`string`): 出库单号
- `locationId` (`string (int64)`): 发货仓 location id
- `status` (`string`): 出库单状态：PENDING 待下发 / DISPATCHED 已受理 / PARTIALLY_SHIPPED 部分发货 / SHIPPED 已发货 / COMPLETED 已完成 / ON_HOLD 挂起 / CANCEL_REQUESTED 取消请求已受理 / CANCELLED 已取消 / CLOSED_SHORT 短装关闭 / MERGED 已合并
- `carrierName` (`string`): 承运商名称
- `trackingNumber` (`string`): 运单号
- `createTime` (`string (date-time)`): 出库单建单时刻
- `updateTime` (`string (date-time)`): 最后更新时刻（取消等无独立时间戳的动作以此近似）
- `actualShipAt` (`string (date-time)`): 实际发货时刻（插件回写，未发货为 null）
- `deliveredAt` (`string (date-time)`): 签收时刻（插件回写，未签收为 null）
- `cancelReason` (`string`): 取消原因（status=CANCELLED 时留痕）
- `exceptionType` (`string`): 异常类型：REJECTED / FAILED / WMS_EXCEPTION；无未清异常为 null
- `exceptionReason` (`string`): 异常原因明文（有未清异常时留痕），供异常标记 tooltip 展示
- `pluginInstallationId` (`string (int64)`): 执行该出库的插件安装实例 ID；手工建单为 null
- `creator` (`string`): 建单人用户 id
- `externalCode` (`string`)
- `awaitingLabel` (`boolean`): 等待面单中（status=ON_HOLD 的一种：面单规则要求先拿面单，拿到后自动下发），与人工挂起区分展示
- `labelMethod` (`string`): 面单方式：WAREHOUSE 仓库出面单 / CHANNEL 渠道面单 / LOGISTICS OMS 物流购买 / MANUAL 手动； 没经面单规则求值的为空，按仓库出面单
- `labelMethodRuleName` (`string`): 命中的面单规则名称（建单时的快照，之后改名不影响），没有命中为空
- `archived` (`boolean`): 已归档，详情只读
- `removed` (`boolean`): 已从归档删除，只显示单号、不能跳转；不参与履约单聚合状态

#### `OutboundReassignCreated`
创建成功的换仓单
- `reassignmentId` (`string (int64)`)
- `reassignmentNo` (`string`): 换仓单号
- `outboundOrderId` (`string (int64)`)
- `outboundOrderNo` (`string`): 原出库单号
- `externalCode` (`string`): 原出库单的仓库侧单号 DN，未下发为空
- `status` (`string`): 创建后同步推进到的状态：原单未下发可直达 COMPLETED / FAILED，已下发的停在 CANCELLING 等仓库回执
- `failCode` (`string`): Machine-readable failure code when status is FAILED, such as WAREHOUSE_PRESENCE_UNKNOWN.
- `warehouseAbsenceEligibleAt` (`string (date-time)`): Earliest UTC time after which the system can automatically confirm absence at the warehouse.

#### `OutboundReassignCreateRequest`
批量创建换仓单请求
- `outboundOrderIds*` (`string (int64)[]`): 要换仓的出库单 id 列表（去重后 1-20 张）
- `toLocationId*` (`string (int64)`): 目标仓 id
- `reason*` (`string`): 换仓原因：INSUFFICIENT_STOCK / LEAD_TIME / SHIPPING_COST / LOCATION_DISABLED / CUSTOMER_REQUEST / OTHER
- `remark` (`string`): 运营备注
- `failurePolicy` (`string`): 失败处理规则：MANUAL（缺省）/ AUTO_RETRY
- `force` (`boolean`): 是否跳过目标仓可用库存预检强制创建；仅单张创建可用，批量传 true 会被拒
- `presenceUnknownConfirmed` (`boolean`): Proceed with local cancellation of the source order after operator confirmation when warehouse presence cannot be verified.

#### `OutboundReassignCreateResponse`
批量创建换仓单响应
- `batchNo` (`string`): 本批次号，成功创建的换仓单共享它，可按批查进度
- `created` (`OutboundReassignCreated[]`): 成功创建的换仓单
- `rejected` (`OutboundReassignRejected[]`): 未能创建的出库单及原因

#### `OutboundReassignmentResponse`
换仓单
- `id` (`string (int64)`): 换仓单
- `reassignmentNo` (`string`): 换仓单号，格式 RA-yyyyMMdd-NNNNN
- `outboundOrderId` (`string (int64)`): 原出库单 id
- `fulfillmentOrderId` (`string (int64)`): 来源履约单 id；手工出库单为空
- `fromLocationId` (`string (int64)`): 原发货仓 id
- `toLocationId` (`string (int64)`): 目标发货仓 id
- `newOutboundOrderId` (`string (int64)`): 目标仓新建出库单 id，建单成功后回填；下发被拒也保留
- `batchNo` (`string`): 批次号
- `status` (`string`): 状态：PENDING 待执行 / CANCELLING 撤原仓单中 / DISPATCHING 新仓下发中 / COMPLETED 已完成 / FAILED 已失败 / VOIDED 已作废
- `reason` (`string`): 换仓原因
- `remark` (`string`): 运营备注
- `failurePolicy` (`string`): 失败处理规则：MANUAL / AUTO_RETRY
- `failedPhase` (`string`): 失败阶段：CANCELLING / DISPATCHING；未失败为空
- `failReason` (`string`): 失败原因；未失败为空
- `failCode` (`string`): Machine-readable failure code when status is FAILED, such as WAREHOUSE_PRESENCE_UNKNOWN.
- `warehouseAbsenceEligibleAt` (`string (date-time)`): Earliest UTC time after which the system can automatically confirm absence at the warehouse.
- `lastFailedAt` (`string (date-time)`): 最近一次失败时刻
- `retryCount` (`int32`): 已重试次数
- `forceCreate` (`int32`): 是否跳过库存预检强制创建：1 是 / 0 否
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 更新时间

#### `OutboundReassignmentTabCountsResponse`
换仓单列表页签计数
- `total` (`int64 (number | string)`): 换仓单列表页签计数
- `byStatus` (`map<string, int64 (number | string)>`): 各状态的单数；某状态一条单都没有时不出现在这里，取值方自行兜 0

#### `OutboundReassignRedirectRequest`
改派换仓目标仓请求
- `toLocationId*` (`string (int64)`)
- `remark` (`string`): 运营备注，不传则保留原备注

#### `OutboundReassignRejected`
被拒绝的出库单
- `outboundOrderId` (`string (int64)`)
- `outboundOrderNo` (`string`): 原出库单号，未查到单据时为空
- `externalCode` (`string`): 原出库单的仓库侧单号 DN，未下发或未查到单据时为空
- `reasonCode` (`string`): 拒绝原因码：NOT_FOUND / ORDER_SHIPPED / ORDER_STATUS_UNSUPPORTED / ORDER_IS_MERGE_MASTER / ORDER_IS_MIRROR / USE_TRANSFER_ORDER / ORDER_HAS_EXCEPTION / WAREHOUSE_DISCONNECTED / SAME_LOCATION / NO_LINES_TO_MOVE / ALREADY_IN_PROGRESS / MAPPING_BLOCKED / LINES_NOT_SUPPORTED / STOCK_INSUFFICIENT / CREATE_FAILED
- `reason` (`string`): 拒绝原因文案（英文），前端按 reasonCode 映射不到时兜底展示

#### `OutboundReassignRetryRequest`
重试失败换仓单请求（请求体可省略）。
- `presenceUnknownConfirmed` (`boolean`): Proceed after operator confirmation when warehouse order presence cannot be verified.

#### `OutboundRetryRequest`
原单重试下发请求（请求体可省略）。 `lateShipmentReason`：出库单因已过最晚发货时间被拦下时，填原因即确认迟发、继续下发，原因记进出库单时间线； 空或省略表示普通重发。 `presenceUnknownConfirmed`：系统无法确认仓库是否已收到上一次下发时，传 true 表示运营已确认风险仍继续重新下发。
- `lateShipmentReason` (`string`): 长度: [0, 512]；迟发原因，最长 512 字；为空表示普通重发。
- `presenceUnknownConfirmed` (`boolean`): 运营已确认仓库存在性未知时仍继续重新下发；空或 false 表示普通重发。

#### `OutboundUomPreviewParams`
结构化诊断（前端做 i18n 插值；状态非 OK 且有可提示信息时非空）
- `offendingUomCode` (`string`): NOT_IN_WAREHOUSE：不在仓库字典中的越界出库 UOM 编码
- `candidateUomCodes` (`string[]`): NOT_IN_WAREHOUSE：该仓字典里可改用的候选 UOM 编码
- `mappingMissingSide` (`string`): MAPPING_MISSING：缺失侧（`#SIDE_CHANNEL` / `#SIDE_WAREHOUSE`）， 供前端决定「去配对页修复」自动打开渠道还是仓库 UOM 配置入口
- `missingUomCode` (`string`): MAPPING_MISSING 仓库侧：在这个仓没有映射的下单单位，例 CS

#### `OutboundUomPreviewResponse`
派单出库 UOM 预览行响应。
- `fulfillmentOrderLineId` (`string (int64)`): FO 行 ID（雪花，Jackson 全局转 String）
- `sku` (`string`): SKU 编码
- `status` (`string`): 解析状态：OK / MAPPING_MISSING / NOT_IN_WAREHOUSE / BASE_UOM_MISMATCH
- `detail` (`string`): 失败原因（人类可读，状态非 OK 时）
- `params` (`OutboundUomPreviewParams`): 结构化诊断（前端做 i18n 插值；状态非 OK 且有可提示信息时非空）
- `uomCode` (`string`): 出库仓库 UOM 编码（OK 时）
- `quantity` (`int32`): 出库单位数量（OK 时）
- `salesUnitQty` (`int32`): 销售单位数量（OK 时，= 剩余可履约量）

#### `PromiseOriginalOnlyRequest`
设销售单「只用原商品」。
- `originalOnly*` (`boolean`): When true, use only originals for new or recalculated promises. Existing outbound allocations stay fixed.
- `repromise*` (`boolean`): Also recalculate eligible untouched units under the resulting policy.

#### `PromiseOriginalOnlyResponse`
设销售单「只用原商品」的结果。
- `changed` (`boolean`): 开关值有没有变（设成和现在一样为 false）
- `revisedLines` (`int32`): 重算后改了承担方式、加了修订的行数
- `unchangedLines` (`int32`): 重算结果和原承诺相同的行数
- `redispatchSuggested` (`boolean`): 有待分仓或履约中的履约单改了行：页面提示去点「重新分仓」

#### `ReassignmentResponse`
换仓单列表的一行，出库、入库通用
- `id` (`string (int64)`): 换仓单主键
- `type` (`string`): 换仓类型：OUTBOUND 出库换仓 / INBOUND 入库换仓
- `reassignmentNo` (`string`): 换仓单号，出库 RA- 开头，入库 RI- 开头
- `sourceOrderId` (`string (int64)`): 原单主键：出库单或入库单，看换仓类型
- `sourceOrderNo` (`string`): 原单单号；单据已删除为空
- `newOrderId` (`string (int64)`): 目标仓的新单主键；还没建出来为空
- `newOrderNo` (`string`): 目标仓的新单单号；还没建出来为空
- `fromLocationId` (`string (int64)`): 原仓主键
- `toLocationId` (`string (int64)`): 目标仓主键
- `batchNo` (`string`): 批次号，同一次发起的多张相同
- `status` (`string`): 状态：PENDING / CANCELLING / DISPATCHING / COMPLETED / FAILED / VOIDED
- `reason` (`string`): 换仓原因，出库、入库各有一套取值
- `failedPhase` (`string`): 仅出库：失败在哪个阶段，CANCELLING / DISPATCHING；未失败为空
- `failCode` (`string`): 仅入库：失败分类；未失败为空
- `retryCount` (`int32`): 已重试次数
- `createTime` (`string (date-time)`): 创建时间

#### `ReassignmentTabCountsResponse`
换仓单各状态的张数
- `total` (`int64 (number | string)`): 总数
- `byStatus` (`map<string, int64 (number | string)>`): 状态 → 张数；一张都没有的状态不在里面

#### `RemainingCancellationPreviewResult`
取消剩余数量确认框要的事实。
- `partialBundles` (`RemainingCancellationPreviewResult.PartialBundle[]`): 这批里只发出部分组件、凑不成整数个销售单位的组套；空表示不用让运营选怎么记
- `channelCorrection` (`string`): 按「发出」收尾时渠道怎么补报：NO_CHANNEL / AUTOMATIC / MANUAL； 两种记法记的销售单位一样（不用选）时为 null

#### `RemainingCancellationPreviewResult.Component`
还没发完的组件。
- `sku` (`string`)
- `productName` (`string`)
- `quantity` (`int32`)

#### `RemainingCancellationPreviewResult.PartialBundle`
- `sku` (`string`): 组套 SKU（销售订单行上的）
- `productName` (`string`): 组套商品名
- `unitsAsNotShipped` (`int32`): 按「没发出」记的销售单位：已凑满的
- `unitsAsShipped` (`int32`): 按「发出」记的销售单位：一件没发的组件不计入；不会少于 `unitsAsNotShipped`
- `unshippedComponents` (`RemainingCancellationPreviewResult.Component[]`): 还没发完的组件与差的件数，两种记法下都作废

#### `SalesOrderProblemResult`
销售订单顶部提醒里的一条问题：发生了什么、红还是黄、从什么时候开始、落在哪批货哪张出库单、涉及哪些商品、能点哪些按钮。 说法不在后端：前端按问题码取语言包 `problems.{code}`，用 `params` 填参数； 改单类的「改了什么」按 `changeId` 取订单变更里的改前改后。
- `key` (`string`): 稳定键（问题码 + 落点），前端列表键
- `code` (`string`): 问题码，与站内通知标题、前端语言包 `problems.{code}` 一一对应
- `severity` (`string`): RED 要人动手 / YELLOW 系统在自动重试或在等仓库
- `escalated` (`boolean`): 黄色问题过了时限还没好、已转红（severity 已是 RED），说法换成「已自动重试 N 小时仍失败」
- `since` (`string (date-time)`): 问题出现时间（UTC）：异常出现时间，挂起等仓库的为挂起时间；前端据此算「已挂起 N 天」等
- `fulfillmentOrderIds` (`string (int64)[]`): 落在哪几批货（同类合成一条的可能有多批）
- `outboundOrderId` (`string (int64)`): 落在哪张出库单，没有为 null
- `locationId` (`string (int64)`): 哪个仓库：出库单的发货仓；按批次的取这批最近一张出库单的仓； 还没派过仓、或几批仓库不一时为 null
- `changeId` (`string (int64)`): 改单类：最新那条销售变更
- `effectId` (`string (int64)`): 改单类：可放行的处理项，「照原样发货」按它放行
- `changeRequestId` (`string (int64)`): 整单取消类：这批货的取消请求，「照常发货」按它结案
- `items` (`SalesOrderProblemResult.Item[]`): 涉及的商品与件数，件数口径见各问题码
- `reason` (`string`): 仓库原话等原因原文，前端单独一行原样显示；没有为 null
- `params` (`map<string, object>`): 文案参数，键见 `SalesOrderProblemQueryApplicationService` 的 PARAM_* 常量
- `actions` (`SalesOrderProblemResult.Action[]`): 按钮，按显示顺序排；收进「更多」的标 secondary
- `shipmentQuantities` (`SalesOrderProblemResult.ShipmentQuantities`)

#### `SalesOrderProblemResult.Action`
一个按钮。
- `code` (`string`): 动作码，前端按码定位处理函数、文案与样式
- `enabled` (`boolean`): 能不能点
- `disabledReason` (`string`): 不能点的原因码（出库单动作沿用出库单详情页的原因码），能点为 null
- `secondary` (`boolean`): 收进「更多」菜单

#### `SalesOrderProblemResult.Item`
涉及的一个商品。
- `salesOrderItemId` (`string (int64)`): 销售订单行
- `sku` (`string`): SKU
- `productName` (`string`): 商品名
- `variantName` (`string`): 规格名
- `quantity` (`int32`): 件数（销售单位）：没派出去的、剩下没发的、多发的……口径随问题码
- `shippedQuantity` (`int32`): 多发货：发出去的（渠道导入的为渠道已发加 OMS 已安排的合计；仓库多发的为发货台账累计实发），其余为 null
- `expectedQuantity` (`int32`): 多发货：本该发的（订单有效需求、照原样放行时的目标、仓库多发的为出库单要求的数量），其余为 null
- `uomName` (`string`): 仓库多发：quantity、shippedQuantity、expectedQuantity 的单位（出库行的单位），其余为 null，数量是销售单位
- `masterVariantId` (`string (int64)`): 这一项自己的商品：取自履约行，组套拆出的组件行是组件而不是订单行上的组套（缺配对、缺换算要修的是它）； 不是从履约行来的为 null，前端按销售订单行取商品

#### `SalesOrderProblemResult.SalesLine`
销售行数量，全部使用 uomCode 原销售单位。planned / shipped / remaining 为当前出库范围， orderShipped 为整张订单已入账数量，otherPlanned 为其他仍有效的安排。 estimatedReport / estimatedExcess 假定本范围待发全部发出且没有后续变化；无法证明时为 null。
- `salesOrderItemId` (`string (int64)`)
- `sku` (`string`)
- `uomCode` (`string`)
- `orderDemandQuantity` (`int32`)
- `channelDemandQuantity` (`int32`)
- `plannedQuantity` (`int32`)
- `shippedQuantity` (`int32`)
- `remainingQuantity` (`int32`)
- `orderShippedQuantity` (`int32`)
- `otherPlannedQuantity` (`int32`)
- `estimatedReportQuantity` (`int32`)
- `estimatedExcessQuantity` (`int32`)
- `estimateUnavailableReason` (`string`)

#### `SalesOrderProblemResult.ShipmentQuantities`
当前来源在目标出库单内的数量及按订单系统记录计算的估算，不代表渠道实时保证。
- `calculatedAt` (`string (date-time)`)
- `warehouseLines` (`SalesOrderProblemResult.WarehouseLine[]`)
- `salesLines` (`SalesOrderProblemResult.SalesLine[]`)

#### `SalesOrderProblemResult.WarehouseLine`
本来源实物行，全部数量均使用 uomCode 仓库单位；未知字段为 null。
- `outboundOrderLineId` (`string (int64)`)
- `salesOrderItemId` (`string (int64)`)
- `sku` (`string`)
- `uomCode` (`string`)
- `uomName` (`string`)
- `plannedQuantity` (`int32`)
- `shippedQuantity` (`int32`)
- `remainingQuantity` (`int32`)

#### `SalesOutboundCreateRequest`
履约单派发出库建单请求
- `locationId*` (`string (int64)`)
- `lines*` (`SalesOutboundCreateRequest.Line[]`): 出库行项
- `shipNotBefore` (`string (date-time)`): 最早发运时间（UTC），早于该时间不得发货
- `shipNoLater` (`string (date-time)`): 最晚发运时间（UTC），SLA 锚点
- `requestedDeliveryAt` (`string (date-time)`): 要求送达时间（UTC，MABD）
- `shippingAccountNo` (`string`): 长度: [0, 64]；第三方承运账号（freightTerm = THREE_RD 时使用）
- `signatureType` (`string`): 长度: [0, 32]；签收类型：NONE 无需签名 / SIGNATURE 需签名 / ADULT_SIGNATURE 成人签名
- `billTo` (`SalesOutboundCreateRequest.Address`): 收票方地址（可空）
- `soldTo` (`SalesOutboundCreateRequest.Address`): 购买方地址（可空）
- `remark` (`string`): 备注
- `allowPartialShipment` (`boolean`): 是否允许部分发货（默认允许分批）：true 允许 / false 不允许；不传时按允许处理
- `shipmentType` (`string`): 长度: [0, 32]；履约模式：REGULAR 常规仓发 / DROP_SHIP 供应商直发（决定下发 WMS 的 orderType）
- `omsCarrierId` (`string (int64)`): OMS 主承运商 id（可空）：留空时按销售订单渠道承运商自动识别；下发时只给仓库 OMS 承运商身份，由仓库插件换成仓库侧承运商

#### `SalesOutboundCreateRequest.Address`
收票 / 购买方地址
- `name` (`string`): 长度: [0, 128]；联系人姓名
- `phone` (`string`): 长度: [0, 32]；联系电话
- `email` (`string`): 长度: [0, 128]；邮箱
- `company` (`string`): 长度: [0, 128]；公司
- `country` (`string`): 长度: [0, 64]；国家
- `province` (`string`): 长度: [0, 64]；省/州
- `city` (`string`): 长度: [0, 64]；城市
- `district` (`string`): 长度: [0, 64]；区县
- `street` (`string`): 长度: [0, 256]；街道/详细地址
- `postalCode` (`string`): 长度: [0, 16]；邮编

#### `SalesOutboundCreateRequest.Line`
出库行项
- `fulfillmentOrderLineId*` (`string (int64)`)
- `quantity*` (`int32`): 本次出库数量
- `warehouseSku` (`string`): 仓库视角 SKU（留空时按所选仓库解析补全）
- `uom` (`string`): 计量单位（SALES 行换轨以 FO 行单位为准，本字段仅透传）
- `barcode` (`string`): 长度: [0, 64]；商品条码（留空时从商品主数据回填）
- `goodsType` (`string`): 格式: `GOOD|DAMAGE`；货品类型：GOOD 正品 / DAMAGE 残品（缺省 GOOD）
- `requireSerialNumber` (`boolean`): 是否要求扫描序列号（不传 = 跟随商品「发货采集序列号」）
- `expireDateAfter` (`string (date)`): 效期要求：出库批次过期日期不得早于该日期（不传 = 跟随商品「最短可发货天数」）
- `expirationDate` (`string (date)`): 指定到期日（纯日期，可空），不与最低效期要求相互推导。
- `lotNo` (`string`): 长度: [0, 64]；指定批次号：只出这个批次的货（不传沿用履约单行的批次；传空串 = 不指定批次）
- `isGift` (`boolean`): 是否赠品（缺省否）
- `extras` (`SalesOutboundCreateRequest.LineExtras`): 行级 ERP 补充字段组（计量 / 物权 / 托盘 / 保险 / 对账 / 报关，可空）

#### `SalesOutboundCreateRequest.LineExtras`
行级 ERP 补充字段组
- `secondaryQty` (`int32`): 第二计量单位数量（纯透传展示轴）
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

#### `SalesOutboundCreateResponse`
履约单派单 / 原单重试建出库单响应（SALES 销售出库）。
- `outboundOrderId` (`string (int64)`): 新出库单 ID（雪花，Jackson 全局转 String）
- `outboundOrderNo` (`string`): 出库单单号
- `status` (`string`): 初始状态

#### `ShipAsUsualRequest`
取消订单后按选中仓库原单继续发货；其他出库单不隐式恢复。
- `outboundOrderId*` (`string (int64)`): 本次核对并处理的出库单。
- `remark` (`string`): 长度: [0, 1000]；运营处理说明，未提供时使用标准审计说明。

#### `UpdateFulfillmentTrackingRequest`
更新发货运单信息请求体（运营端）。 全量替换承运商和运单，按渠道发货标识同步更新，已有更正修订的发货走更正流程。
- `omsCarrierId` (`string (int64)`): OMS 承运商主数据 ID；为空时清除归一承运商
- `carrierCode` (`string`): 承运商代码，如 FEDEX / UPS
- `carrierName` (`string`): 承运商名称
- `trackingNumber` (`string`): 长度: [0, 128]；运单号
- `trackingNumbers` (`string[]`): 全部运单号，首项为主号。未提供时使用 trackingNumber，空数组表示清空。
- `trackingUrl` (`string`): 物流追踪 URL
