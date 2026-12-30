# 装运与收货通知单（856 ASN / 945 / 944）

> 涵盖：通知单通用查询/重发/忽略/放行、出库装运通知与发货确认、入库收货确认。共 **36** 个端点、**25** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **通知单**（18）
  - `GET /app-api/v1/notices` — 通知单分页列表
  - `GET /app-api/v1/notices/{id}` — 通知单详情（当前版本的业务内容与推送记录）
  - `POST /app-api/v1/notices/{id}/ignore-attention` — 忽略通知单当前的待处理
  - `GET /app-api/v1/notices/{id}/pushes/{pushId}/downstream-evidence` — 推送记录的下游送达证据全文（详情只带前段预览）
  - `POST /app-api/v1/notices/{id}/resend` — 重发通知单（推送中则立即重试，否则按当前版本再推一次）
  - `POST /app-api/v1/notices/ignore-attention-batch` — 批量忽略通知单当前的待处理（逐条独立，允许部分成功）
  - `GET /app-api/v1/notices/pending-count` — 本商户待处理且未忽略的通知单数（菜单数量）
  - `POST /app-api/v1/notices/resend-batch` — 批量重发通知单（逐条独立，允许部分成功）
  - `GET /app-api/v1/notices/tab-counts` — 通知单列表页签计数
  - `GET /app-api/v1/shipment-notifications` — 通知单分页列表
  - `GET /app-api/v1/shipment-notifications/{id}` — 通知单详情（当前版本的业务内容与推送记录）
  - `POST /app-api/v1/shipment-notifications/{id}/ignore-attention` — 忽略通知单当前的待处理
  - `GET /app-api/v1/shipment-notifications/{id}/pushes/{pushId}/downstream-evidence` — 推送记录的下游送达证据全文（详情只带前段预览）
  - `POST /app-api/v1/shipment-notifications/{id}/resend` — 重发通知单（推送中则立即重试，否则按当前版本再推一次）
  - `POST /app-api/v1/shipment-notifications/ignore-attention-batch` — 批量忽略通知单当前的待处理（逐条独立，允许部分成功）
  - `GET /app-api/v1/shipment-notifications/pending-count` — 本商户待处理且未忽略的通知单数（菜单数量）
  - `POST /app-api/v1/shipment-notifications/resend-batch` — 批量重发通知单（逐条独立，允许部分成功）
  - `GET /app-api/v1/shipment-notifications/tab-counts` — 通知单列表页签计数
- **通知单 · 出库**（14）
  - `POST /app-api/v1/notices/{id}/cancel` — 等待中或挂起的预先发货通知改为不发送
  - `POST /app-api/v1/notices/{id}/re-evaluate` — 按当前数据重新判定未发出的预先发货通知所在的车（不发送的单按结果恢复；返回这张单是否还在）
  - `POST /app-api/v1/notices/{id}/release` — 放行等待中或挂起的预先发货通知（按已就绪的出库单发出）
  - `GET /app-api/v1/notices/by-outbound-order` — 出库单的通知单（出库单详情页；合并发货的主单列出各原单的）
  - `POST /app-api/v1/notices/outbound-orders/{outboundOrderId}/re-evaluate` — 按出库单重新判定装运通知（预先发货通知按汇总方式判定，发货确认补齐；没约定的那一样为空）
  - `GET /app-api/v1/notices/shipment-confirmation-setting` — 当前商户的发货确认默认设置（没设置过时为关；零售商时机留空、出库单没挂零售商时按这份）
  - `PUT /app-api/v1/notices/shipment-confirmation-setting` — 保存当前商户的发货确认默认设置（只管以后新出的单；单独设置了的零售商不受影响）
  - `POST /app-api/v1/shipment-notifications/{id}/cancel` — 等待中或挂起的预先发货通知改为不发送
  - `POST /app-api/v1/shipment-notifications/{id}/re-evaluate` — 按当前数据重新判定未发出的预先发货通知所在的车（不发送的单按结果恢复；返回这张单是否还在）
  - `POST /app-api/v1/shipment-notifications/{id}/release` — 放行等待中或挂起的预先发货通知（按已就绪的出库单发出）
  - `GET /app-api/v1/shipment-notifications/by-outbound-order` — 出库单的通知单（出库单详情页；合并发货的主单列出各原单的）
  - `POST /app-api/v1/shipment-notifications/outbound-orders/{outboundOrderId}/re-evaluate` — 按出库单重新判定装运通知（预先发货通知按汇总方式判定，发货确认补齐；没约定的那一样为空）
  - `GET /app-api/v1/shipment-notifications/shipment-confirmation-setting` — 当前商户的发货确认默认设置（没设置过时为关；零售商时机留空、出库单没挂零售商时按这份）
  - `PUT /app-api/v1/shipment-notifications/shipment-confirmation-setting` — 保存当前商户的发货确认默认设置（只管以后新出的单；单独设置了的零售商不受影响）
- **通知单 · 入库**（4）
  - `GET /app-api/v1/notices/by-inbound-order` — 入库单的通知单（入库单详情页）
  - `POST /app-api/v1/notices/inbound-orders/{inboundOrderId}/receipt-confirmation` — 给收货结束、还没有收货确认的入库单按当前设置补出一张
  - `GET /app-api/v1/notices/receipt-confirmation-setting` — 当前商户的收货确认设置（没设置过时为关）
  - `PUT /app-api/v1/notices/receipt-confirmation-setting` — 保存当前商户的收货确认设置（只管以后新出的单）

## 接口详情

### 通知单

#### `GET /app-api/v1/notices` — 通知单分页列表
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string[]`): repeat-key；通知单号、发货批次号、收货任务号、装载号、采购单号或关联出库单 / 入库单编号（前缀匹配）；可重复传或用逗号分隔，最多 200 个
  - `noticeTypes` (`string[]`): repeat-key；通知类型多选：SHIPMENT_CONFIRMATION 发货确认 / ADVANCE_SHIP_NOTICE 预先发货通知 / RECEIPT_CONFIRMATION 收货确认
  - `sendTimings` (`string[]`): repeat-key；发送时机或汇总方式多选：EACH_SHIPMENT 每次发货 / ORDER_COMPLETE 整单发完 / BY_LOAD 每车 / BY_PO 每个采购单 / RECEIPT_COMPLETE 收货结束 / RECEIVE_TASK_COMPLETE 收货任务完成
  - `pushStatuses` (`string[]`): repeat-key；推送状态多选：PENDING / FAILED / PROCESSING_FAILED / RECEIVED / PROCESSED / NO_RECIPIENT
  - `downstreamStatuses` (`string[]`): repeat-key；下游送达状态多选：NOT_REPORTED 未回报 / DELIVERED 已送达 / FAILED 送达失败
  - `createFrom` (`string (date-time)`): 生成时间范围起（含，UTC）
  - `createTo` (`string (date-time)`): 生成时间范围止（含，UTC）
  - `issueStatuses` (`string[]`): repeat-key；发出状态多选：WAITING 等待数据 / HELD 挂起待人工 / ISSUED 已发出 / CANCELLED 不发送
  - `loadNo` (`string`): 装载号（精确匹配）
  - `purchaseOrderNo` (`string`): 采购单号（精确匹配）
  - `attention` (`boolean`): true 只看待处理且未人工忽略的单：推送失败、处理失败、下游送达失败，预先发货通知挂起或等待超时； 没有接收方不算。空或 false 不过滤
- **Response** (`RespData.data`): `RespPage<NoticeView>`

#### `GET /app-api/v1/notices/{id}` — 通知单详情（当前版本的业务内容与推送记录）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `NoticeDetailView`

#### `POST /app-api/v1/notices/{id}/ignore-attention` — 忽略通知单当前的待处理
> 忽略这张单当前这一次待处理；原因变化后自动失效。写权限按通知类型校验。
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `NoticeIgnoreAttentionRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/notices/{id}/pushes/{pushId}/downstream-evidence` — 推送记录的下游送达证据全文（详情只带前段预览）
- **Path 参数**: `id*` (`string (int64)`)；`pushId*` (`string (int64)`)
- **Response** (`RespData.data`): `string`

#### `POST /app-api/v1/notices/{id}/resend` — 重发通知单（推送中则立即重试，否则按当前版本再推一次）
> 重发：最近一次推送还在推送中（等待重试）时让它立即重试，否则按当前版本再推一次；写权限按通知类型校验。
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/notices/ignore-attention-batch` — 批量忽略通知单当前的待处理（逐条独立，允许部分成功）
> 逐条按通知类型校验写权限，没权限或已不在待处理的那条算失败。
- **Body** (`application/json`, 必填): `NoticeBatchIgnoreAttentionRequest`
- **Response** (`RespData.data`): `NoticeBatchResendResult`

#### `GET /app-api/v1/notices/pending-count` — 本商户待处理且未忽略的通知单数（菜单数量）
- **Response** (`RespData.data`): `int32`

#### `POST /app-api/v1/notices/resend-batch` — 批量重发通知单（逐条独立，允许部分成功）
> 逐条按通知类型校验写权限（出库方向看出库单、收货确认看入库单），没权限的那条算失败。
- **Body** (`application/json`, 必填): `NoticeBatchResendRequest`
- **Response** (`RespData.data`): `NoticeBatchResendResult`

#### `GET /app-api/v1/notices/tab-counts` — 通知单列表页签计数
> 一次返回本商户通知单总数、待处理且未忽略数（与菜单数量同源）与各推送状态分布
- **Response** (`RespData.data`): `NoticeTabCountsView`

#### `GET /app-api/v1/shipment-notifications` — 通知单分页列表
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string[]`): repeat-key；通知单号、发货批次号、收货任务号、装载号、采购单号或关联出库单 / 入库单编号（前缀匹配）；可重复传或用逗号分隔，最多 200 个
  - `noticeTypes` (`string[]`): repeat-key；通知类型多选：SHIPMENT_CONFIRMATION 发货确认 / ADVANCE_SHIP_NOTICE 预先发货通知 / RECEIPT_CONFIRMATION 收货确认
  - `sendTimings` (`string[]`): repeat-key；发送时机或汇总方式多选：EACH_SHIPMENT 每次发货 / ORDER_COMPLETE 整单发完 / BY_LOAD 每车 / BY_PO 每个采购单 / RECEIPT_COMPLETE 收货结束 / RECEIVE_TASK_COMPLETE 收货任务完成
  - `pushStatuses` (`string[]`): repeat-key；推送状态多选：PENDING / FAILED / PROCESSING_FAILED / RECEIVED / PROCESSED / NO_RECIPIENT
  - `downstreamStatuses` (`string[]`): repeat-key；下游送达状态多选：NOT_REPORTED 未回报 / DELIVERED 已送达 / FAILED 送达失败
  - `createFrom` (`string (date-time)`): 生成时间范围起（含，UTC）
  - `createTo` (`string (date-time)`): 生成时间范围止（含，UTC）
  - `issueStatuses` (`string[]`): repeat-key；发出状态多选：WAITING 等待数据 / HELD 挂起待人工 / ISSUED 已发出 / CANCELLED 不发送
  - `loadNo` (`string`): 装载号（精确匹配）
  - `purchaseOrderNo` (`string`): 采购单号（精确匹配）
  - `attention` (`boolean`): true 只看待处理且未人工忽略的单：推送失败、处理失败、下游送达失败，预先发货通知挂起或等待超时； 没有接收方不算。空或 false 不过滤
- **Response** (`RespData.data`): `RespPage<NoticeView>`

#### `GET /app-api/v1/shipment-notifications/{id}` — 通知单详情（当前版本的业务内容与推送记录）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `NoticeDetailView`

#### `POST /app-api/v1/shipment-notifications/{id}/ignore-attention` — 忽略通知单当前的待处理
> 忽略这张单当前这一次待处理；原因变化后自动失效。写权限按通知类型校验。
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 可选): `NoticeIgnoreAttentionRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/shipment-notifications/{id}/pushes/{pushId}/downstream-evidence` — 推送记录的下游送达证据全文（详情只带前段预览）
- **Path 参数**: `id*` (`string (int64)`)；`pushId*` (`string (int64)`)
- **Response** (`RespData.data`): `string`

#### `POST /app-api/v1/shipment-notifications/{id}/resend` — 重发通知单（推送中则立即重试，否则按当前版本再推一次）
> 重发：最近一次推送还在推送中（等待重试）时让它立即重试，否则按当前版本再推一次；写权限按通知类型校验。
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/shipment-notifications/ignore-attention-batch` — 批量忽略通知单当前的待处理（逐条独立，允许部分成功）
> 逐条按通知类型校验写权限，没权限或已不在待处理的那条算失败。
- **Body** (`application/json`, 必填): `NoticeBatchIgnoreAttentionRequest`
- **Response** (`RespData.data`): `NoticeBatchResendResult`

#### `GET /app-api/v1/shipment-notifications/pending-count` — 本商户待处理且未忽略的通知单数（菜单数量）
- **Response** (`RespData.data`): `int32`

#### `POST /app-api/v1/shipment-notifications/resend-batch` — 批量重发通知单（逐条独立，允许部分成功）
> 逐条按通知类型校验写权限（出库方向看出库单、收货确认看入库单），没权限的那条算失败。
- **Body** (`application/json`, 必填): `NoticeBatchResendRequest`
- **Response** (`RespData.data`): `NoticeBatchResendResult`

#### `GET /app-api/v1/shipment-notifications/tab-counts` — 通知单列表页签计数
> 一次返回本商户通知单总数、待处理且未忽略数（与菜单数量同源）与各推送状态分布
- **Response** (`RespData.data`): `NoticeTabCountsView`

### 通知单 · 出库

#### `POST /app-api/v1/notices/{id}/cancel` — 等待中或挂起的预先发货通知改为不发送
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/notices/{id}/re-evaluate` — 按当前数据重新判定未发出的预先发货通知所在的车（不发送的单按结果恢复；返回这张单是否还在）
> 重新判定：返回这张单是否还在，车上已没有它这一组时未发出的单会被删掉。
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/notices/{id}/release` — 放行等待中或挂起的预先发货通知（按已就绪的出库单发出）
> 放行：按组内已有本车发货批次的单出单并发出，其余检查不再拦；还没回报本车批次的单不含在内。
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `AdvanceShipNoticeReleaseRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/notices/by-outbound-order` — 出库单的通知单（出库单详情页；合并发货的主单列出各原单的）
- **Query 参数**: `outboundOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `NoticeView[]`

#### `POST /app-api/v1/notices/outbound-orders/{outboundOrderId}/re-evaluate` — 按出库单重新判定装运通知（预先发货通知按汇总方式判定，发货确认补齐；没约定的那一样为空）
> 出库单上人工重新判定装运通知：预先发货通知按零售商的汇总方式走对应锚点，发货确认按零售商的约定或商户默认 给已经发货的单补出该有而没有的。 对「从来没出过单」的出库单同样有效——覆盖约定晚于发货、自动触发已经走完的情况。 补出的发货确认照常推送，所以要写权限。两样都没约定则报错。
- **Path 参数**: `outboundOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `ShipmentNotificationReEvaluateResult`

#### `GET /app-api/v1/notices/shipment-confirmation-setting` — 当前商户的发货确认默认设置（没设置过时为关；零售商时机留空、出库单没挂零售商时按这份）
- **Response** (`RespData.data`): `ShipmentConfirmationSettingView`

#### `PUT /app-api/v1/notices/shipment-confirmation-setting` — 保存当前商户的发货确认默认设置（只管以后新出的单；单独设置了的零售商不受影响）
- **Body** (`application/json`, 必填): `ShipmentConfirmationSettingRequest`
- **Response** (`RespData.data`): `ShipmentConfirmationSettingView`

#### `POST /app-api/v1/shipment-notifications/{id}/cancel` — 等待中或挂起的预先发货通知改为不发送
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/shipment-notifications/{id}/re-evaluate` — 按当前数据重新判定未发出的预先发货通知所在的车（不发送的单按结果恢复；返回这张单是否还在）
> 重新判定：返回这张单是否还在，车上已没有它这一组时未发出的单会被删掉。
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/shipment-notifications/{id}/release` — 放行等待中或挂起的预先发货通知（按已就绪的出库单发出）
> 放行：按组内已有本车发货批次的单出单并发出，其余检查不再拦；还没回报本车批次的单不含在内。
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `AdvanceShipNoticeReleaseRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/shipment-notifications/by-outbound-order` — 出库单的通知单（出库单详情页；合并发货的主单列出各原单的）
- **Query 参数**: `outboundOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `NoticeView[]`

#### `POST /app-api/v1/shipment-notifications/outbound-orders/{outboundOrderId}/re-evaluate` — 按出库单重新判定装运通知（预先发货通知按汇总方式判定，发货确认补齐；没约定的那一样为空）
> 出库单上人工重新判定装运通知：预先发货通知按零售商的汇总方式走对应锚点，发货确认按零售商的约定或商户默认 给已经发货的单补出该有而没有的。 对「从来没出过单」的出库单同样有效——覆盖约定晚于发货、自动触发已经走完的情况。 补出的发货确认照常推送，所以要写权限。两样都没约定则报错。
- **Path 参数**: `outboundOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `ShipmentNotificationReEvaluateResult`

#### `GET /app-api/v1/shipment-notifications/shipment-confirmation-setting` — 当前商户的发货确认默认设置（没设置过时为关；零售商时机留空、出库单没挂零售商时按这份）
- **Response** (`RespData.data`): `ShipmentConfirmationSettingView`

#### `PUT /app-api/v1/shipment-notifications/shipment-confirmation-setting` — 保存当前商户的发货确认默认设置（只管以后新出的单；单独设置了的零售商不受影响）
- **Body** (`application/json`, 必填): `ShipmentConfirmationSettingRequest`
- **Response** (`RespData.data`): `ShipmentConfirmationSettingView`

### 通知单 · 入库

#### `GET /app-api/v1/notices/by-inbound-order` — 入库单的通知单（入库单详情页）
- **Query 参数**: `inboundOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `NoticeView[]`

#### `POST /app-api/v1/notices/inbound-orders/{inboundOrderId}/receipt-confirmation` — 给收货结束、还没有收货确认的入库单按当前设置补出一张
> 补的是自动触发够不着的单：开关晚于收货才打开，或当时没出成；补出的照常推送。
- **Path 参数**: `inboundOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `ReceiptConfirmationBackfillResult`

#### `GET /app-api/v1/notices/receipt-confirmation-setting` — 当前商户的收货确认设置（没设置过时为关）
- **Response** (`RespData.data`): `ReceiptConfirmationSettingView`

#### `PUT /app-api/v1/notices/receipt-confirmation-setting` — 保存当前商户的收货确认设置（只管以后新出的单）
- **Body** (`application/json`, 必填): `ReceiptConfirmationSettingRequest`
- **Response** (`RespData.data`): `ReceiptConfirmationSettingView`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `AdvanceShipNoticeBrief`
一张预先发货通知的单号与发出状态。
- `noticeNo` (`string`): 装运通知单号，例 SN-20261023-00012
- `issueStatus` (`string`): 发出状态：WAITING 等待数据 / HELD 挂起待人工 / ISSUED 已发出 / CANCELLED 不发送

#### `AdvanceShipNoticeReleaseRequest`
人工放行等待中或挂起的预先发货通知。
- `note` (`string`): 长度: [0, 512]；放行说明，可空；与 notice.release_note 同长

#### `NoticeBatchIgnoreAttentionRequest`
批量忽略通知单当前这一次待处理的请求。
- `ids*` (`string (int64)[]`): 通知单雪花 ID 列表；前端以字符串传输，重复 ID 由服务端保序去重
- `note` (`string`): 长度: [0, 512]；忽略说明，可空，整批共用，例：零售商已线下确认收到

#### `NoticeBatchResendRequest`
通知单批量重发请求。
- `ids*` (`string (int64)[]`): 通知单雪花 ID 列表；前端以字符串传输，重复 ID 由服务端保序去重

#### `NoticeBatchResendResult`
通知单批量操作（重发、忽略待处理）的结果。
- `total` (`int32`)
- `succeeded` (`int32`)
- `failed` (`int32`)
- `results` (`NoticeBatchResendResult.Item[]`)

#### `NoticeBatchResendResult.Item`
单张通知单的操作结果。
- `id` (`string (int64)`)
- `noticeNo` (`string`)
- `success` (`boolean`)
- `reason` (`string`)

#### `NoticeDetailView`
通知单详情：表头、当前版本的业务内容（出库方向是所含发货批次，收货确认是收货结果）、逐次逐接收方的推送记录； 接口直接返回本视图。
- `notification` (`NoticeView`): 表头，同列表行
- `shipments` (`NoticeDetailView.Shipment[]`): 当前版本所含的发货批次（生成时冻结的内容），按出库单、入账顺序；还没发出的单与收货确认为空
- `pushes` (`NoticeDetailView.Push[]`): 推送记录，按推送次序升序，同一次推送每个接收方一条
- `load` (`NoticeDetailView.Load`): 所属装载单（当前值），只有按车汇总的预先发货通知有
- `orders` (`NoticeDetailView.Order[]`): 所含出库单：发出前是当前判定的组内单，发出后是内容里的单；发货确认与收货确认为空
- `releasedBy` (`string`): 人工放行的操作人姓名，查不到姓名时为用户 ID；没有人工放行为空
- `releaseNote` (`string`): 人工放行的说明
- `receipt` (`NoticeDetailView.Receipt`): 当前版本的收货结果（生成时冻结的内容），只有收货确认有
- `attentionIgnoredBy` (`string`): 忽略当前待处理的操作人姓名，查不到姓名时为用户 ID；未忽略为空
- `attentionIgnoreNote` (`string`): 忽略时填写的说明

#### `NoticeDetailView.Load`
所属装载单（一车货）。
- `id` (`string (int64)`)
- `externalLoadId` (`string`): 仓库装载单 ID，例 LOAD-17
- `loadNo` (`string`)
- `masterBolNo` (`string`)
- `proNo` (`string`)
- `carrierName` (`string`)
- `carrierScac` (`string`)
- `shippedAt` (`string (date-time)`): 发运时刻（UTC）

#### `NoticeDetailView.Order`
所含的一张出库单。
- `outboundOrderId` (`string (int64)`): 出库单 ID，合并发货的单是合并前的原单
- `outboundOrderNo` (`string`)
- `externalCode` (`string`): 装车的仓库单号，合并发货的原单取主单的

#### `NoticeDetailView.Push`
一次推送里的一个接收方。
- `id` (`string (int64)`): 推送记录 ID，取下游送达证据全文时用
- `pushSeq` (`int32`): 第几次推送
- `pushReason` (`string`): 推送原因：FIRST 首版 / REVISION 新版本 / RESEND 人工重发
- `versionNo` (`int32`): 这次推送的内容版本号
- `installationId` (`string (int64)`)
- `recipientName` (`string`): 接收方应用的名称，应用已卸载时仍显示原名称；查不到时为空
- `status` (`string`): 推送状态：PENDING / FAILED / RECEIVED / PROCESSED / PROCESSING_FAILED
- `attemptCount` (`int32`): 已投递次数，含重试
- `httpStatus` (`int32`)
- `message` (`string`): 接收方回报的说明（接收方原文），或推送失败的原因（已按请求语言翻译）
- `pushedAt` (`string (date-time)`): 推送时刻
- `deliveredAt` (`string (date-time)`): 送达时刻
- `resultAt` (`string (date-time)`): 接收方回报处理结果的时刻
- `deliveryId` (`string (int64)`): 这次推送对这个接收方的 webhook 投递单 ID，日志中心按它看每次投递的请求与响应；查不到时为空
- `webhookTargetId` (`string (int64)`)
- `webhookTargetName` (`string`)
- `endpointUrl` (`string`)
- `downstreamStatus` (`string`): 下游送达状态：NOT_REPORTED 未回报 / DELIVERED 已送达 / FAILED 送达失败
- `downstreamReason` (`string`): 接收方回报下游送达时附带的原因（接收方原文）
- `downstreamEvidencePreview` (`string`): 接收方回报下游送达时附带的证据的前段（长度见 EVIDENCE_PREVIEW_LENGTH），全文按推送记录 id 另取
- `downstreamEvidenceLength` (`int32`): 证据的字符数，没有证据时为空
- `downstreamReportedAt` (`string (date-time)`): OMS 收到最近一次下游送达回报的时刻
- `downstreamOccurredAt` (`string (date-time)`): 接收方给出的下游实际送达或失败的时刻，没给时为空

#### `NoticeDetailView.Receipt`
收货确认当前版本的收货结果；所挂的入库单在表头。
- `externalCode` (`string`): 仓库收货单号
- `receiveTaskId` (`string`): 仓库按收货任务分次出时的收货任务号；整单出为空
- `status` (`string`): 冻结这一版时入库单的状态：RECEIVED 已收完 / CLOSED_SHORT 短收关单 / RECEIVING 收货中
- `receivedAt` (`string (date-time)`): 收货完成时刻（UTC）
- `receivedDate` (`string (date)`): 收货完成日期，按收货仓库时区取日
- `confirmedAt` (`string (date-time)`): 仓库出这份收货确认的时刻（UTC）；OMS 自己出的为空
- `locationTimeZone` (`string`): 取收货日期用的收货仓库时区（IANA 名）；仓库没配为空，这时收货日期按 UTC 取日
- `lines` (`NoticeDetailView.ReceiptLine[]`): 各行的预期与实收，按 OMS 行号

#### `NoticeDetailView.ReceiptLine`
收货结果里的一行。
- `lineNo` (`int32`)
- `referenceNo` (`string`): 下单方行号（943 的 LX01）；仓库多收的、943 上没有的行为空
- `sku` (`string`): 下单方给的 SKU
- `upcCode` (`string`): 下单方给的 UPC
- `warehouseSku` (`string`): 仓库货号
- `expectedQty` (`number`)
- `uomCode` (`string`): 预计数量的仓库单位码
- `uomName` (`string`): 预计数量的单位名，查不到时为空
- `receivedQty` (`number`)
- `receivedUomCode` (`string`): 实收数量的仓库单位码
- `receivedUomName` (`string`): 实收数量的单位名，查不到时为空
- `qualityStatus` (`string`): 品质明细状态：DETAILED 已提供 / UNAVAILABLE 暂缺；仓库不提供为空
- `quality` (`NoticeDetailView.ReceiptQuality[]`): 各品质的实收数量，同一品质同一单位合并

#### `NoticeDetailView.ReceiptQuality`
一种品质的实收数量。
- `disposition` (`string`): 品质，取仓库原值，例：GOOD 良品 / DAMAGE 残次
- `quantity` (`number`)
- `uomCode` (`string`): 数量的仓库单位码
- `uomName` (`string`): 单位名，查不到时为空

#### `NoticeDetailView.Shipment`
当前版本里的一个发货批次。
- `outboundOrderId` (`string (int64)`): 批次所属的出库单；合并发货的单是合并前的原单
- `outboundOrderNo` (`string`): 批次所属的出库单号
- `shipNoticeNo` (`string`)
- `revision` (`int32`): 批次修订号，仓库更正或补录托盘后加 1
- `shippedAt` (`string (date-time)`)
- `carrierName` (`string`)
- `trackingNumber` (`string`)
- `bolNo` (`string`)
- `totalQty` (`int32`)
- `totalQtyUomCode` (`string`)
- `totalWeight` (`number`)
- `totalWeightUom` (`string`)
- `palletCount` (`int32`): 托盘数（包裹树里 PALLET 的个数）
- `cartonCount` (`int32`): 箱数（包裹树里 CARTON 的个数）
- `lineCount` (`int32`): 发货行数

#### `NoticeIgnoreAttentionRequest`
忽略通知单当前这一次待处理的请求；请求体可省略。
- `note` (`string`): 长度: [0, 512]；忽略说明，可空，例：零售商已线下确认收到

#### `NoticeTabCountsView`
通知单列表页签计数：按推送状态的分布 + 待处理且未忽略数。 与菜单红标同源：`exceptionCount` 复用待处理且未忽略口径； 尚未发出的通知单没有推送状态，不进 `byStatus` 但计入 `total`。
- `total` (`int64 (number | string)`): 本商户名下通知单总数（含尚未发出的单）
- `exceptionCount` (`int64 (number | string)`): 待处理且未忽略的通知单数，供「需处理」页签
- `byStatus` (`map<string, int64 (number | string)>`): 各推送状态的单数；某状态一条单都没有时不出现在这里

#### `NoticeView`
通知单列表行，出库单、入库单详情的通知区块同用；接口直接返回本视图。
- `id` (`string (int64)`)
- `noticeNo` (`string`)
- `noticeType` (`string`)
- `sendTiming` (`string`): 发货确认为发送时机 EACH_SHIPMENT / ORDER_COMPLETE；按车汇总的预先发货通知为汇总方式 BY_LOAD / BY_PO
- `outboundOrderId` (`string (int64)`): 所挂的出库单；合并发货的单是合并前的原单。按出库单汇总的预先发货通知是它锚定的那张， 按车与按采购单跨车汇总的为空，所含出库单见 orderCount
- `outboundOrderNo` (`string`)
- `shipNoticeNo` (`string`): 每次发货的单对应的发货批次号，整单发完的单为空
- `retailerId` (`string (int64)`)
- `retailerName` (`string`): 零售商名称，零售商已删除时为空
- `versionNo` (`int32`): 内容版本号，首版 1
- `pushCount` (`int32`): 已推送次数
- `pushStatus` (`string`): 最近一次推送的状态：PENDING / FAILED / PROCESSING_FAILED / RECEIVED / PROCESSED / NO_RECIPIENT； 还没发出的为空
- `downstreamStatus` (`string`): 最近一次推送的下游送达状态：NOT_REPORTED 未回报 / DELIVERED 已送达 / FAILED 送达失败
- `lastPushedAt` (`string (date-time)`): 最近一次推送时刻
- `createTime` (`string (date-time)`): 生成时刻
- `issueStatus` (`string`): 发出状态：WAITING 等待数据 / HELD 挂起待人工 / ISSUED 已发出 / CANCELLED 不发送
- `issueStatusAt` (`string (date-time)`): 进入当前发出状态的时刻（UTC）
- `waitDeadlineAt` (`string (date-time)`): 等待截止时刻（UTC），只有等待中的单有
- `waitingOverdue` (`boolean`): 等待中且已过截止时刻
- `holdReasons` (`NoticeView.HoldReason[]`): 等待或挂起的原因（已按请求语言翻译）；不发送的单保留不发送时的原因
- `loadId` (`string (int64)`): 所属装载单，只有按车汇总的预先发货通知有
- `loadNo` (`string`): 装载号
- `purchaseOrderNo` (`string`): 按采购单汇总的采购单号
- `orderCount` (`int32`): 所含出库单数，只有预先发货通知有：发出前是当前判定的组内单数，发出后是内容里的单数
- `inboundOrderId` (`string (int64)`): 所挂的入库单，只有收货确认有
- `inboundOrderNo` (`string`): 入库单号
- `receiveTaskId` (`string`): 仓库按收货任务分次出的收货确认对应的收货任务号；整单出的为空
- `attentionReason` (`string`): 待处理原因：HELD 挂起 / WAIT_OVERDUE 等待超时 / PUSH_FAILED 推送失败 / PROCESSING_FAILED 处理失败 / DOWNSTREAM_FAILED 下游送达失败；不需要处理为空
- `attentionAt` (`string (date-time)`): 进入当前待处理原因的时刻（UTC）
- `attentionIgnoredAt` (`string (date-time)`): 人工忽略当前待处理的时刻（UTC）；未忽略为空，有值时不计入待处理

#### `NoticeView.HoldReason`
一条等待或挂起的原因。
- `code` (`string`): 原因码：ORDER_NOT_FOUND / SHIPMENT_NOT_REPORTED / PO_MISSING / PO_SPLIT / SHIP_TO_MISMATCH
- `message` (`string`): 说明，已按请求语言翻译

#### `ReceiptConfirmationBackfillResult`
人工补出收货确认的结果。
- `outcome` (`string`): 枚举: `GENERATED | UP_TO_DATE | NOT_FINISHED | NO_WAREHOUSE_CONFIRMATION | QUANTITY_MISMATCH | DISABLED | SOURCE_NOT_ALLOWED | CATEGORY_NOT_ALLOWED`；这次的结果
- `noticeNo` (`string`): 这次新出的首张收货确认单号，例 SN-20261120-00003；没新出时为空
- `noticeNos` (`string[]`): 这次新出的全部收货确认单号（增量模式下一次可能补出多张）；没新出时为空列表

#### `ReceiptConfirmationSettingRequest`
保存收货确认设置：开关、来源、更正后重发三项整份替换，都要给；要发的收货分类不传保持原值，传空数组才清空 （对外公开接口早于这一项上线，只传原有三项的调用方不能把它清掉）。
- `enabled*` (`boolean`): 是否发收货确认：入库单收完或短收关单后出一张
- `orderSources*` (`string[]`): 允许新出收货确认的入库单来源：API 接口导入 / MANUAL 手工建或 Excel 导入 / WAREHOUSE 仓库直建 / TRANSFER 调拨 / PURCHASE 采购 / AFTER_SALES 售后退货；空数组表示不限制
- `receiptCategories` (`string[]`): 允许新出收货确认的收货分类：内置值 PURCHASE / TRANSFER / RETURN / MATERIAL_PURCHASE / ASSEMBLY / INVENTORY_RECEIPT / CUSTOMER_TRANSFER / OTHER，或仓库直建单上的自动值（如 TRANSLOAD）；空数组表示不限制，不传保持原值
- `resendOnRevision*` (`boolean`): 收完后数量又变了、出了新版本时是否自动再推一次

#### `ReceiptConfirmationSettingView`
当前商户的收货确认设置；接口直接返回本视图。
- `enabled` (`boolean`): 是否发收货确认：入库单收完或短收关单后出一张
- `orderSources` (`string[]`): 允许新出收货确认的入库单来源：API / MANUAL / WAREHOUSE / TRANSFER / PURCHASE；空表示不限制
- `receiptCategories` (`string[]`): 允许新出收货确认的收货分类：内置值或仓库直建单上的自动值；空表示不限制
- `resendOnRevision` (`boolean`): 收完后数量又变了、出了新版本时是否自动再推一次
- `enabledAt` (`string (date-time)`): 生效起点（UTC）：开关打开、或开着时改了来源或要发的收货分类时记为当时，只给这之后才收完的 入库单自动出；从没打开过为空

#### `ShipmentConfirmationBackfillResult`
人工补齐发货确认的结果。
- `outcome` (`string`): 枚举: `GENERATED | SOURCE_NOT_ALLOWED | TYPE_NOT_ALLOWED | ORDER_NOT_COMPLETE | NO_SHIPMENT | UP_TO_DATE`；这次的结果；合并发货的主单按各原单的结果取 `Outcome` 里排在最前的一种
- `noticeNos` (`string[]`): 这次新出的发货确认单号，按出单顺序，例 [SN-20261105-00012]；没新出时为空

#### `ShipmentConfirmationSettingRequest`
保存发货确认的商户默认：开关、发送时机、来源、更正后重发四项整份替换，都要给；打开时必须给发送时机，关着时给不给都行 （下次打开沿用）。要发的出库类型不传保持原值，传空数组才清空（对外公开接口早于这一项上线，只传原有四项的调用方不能把它清掉）。
- `enabled*` (`boolean`): 是否按商户默认出发货确认：出库单没挂零售商、或零售商的发送时机留空时按这份
- `sendTiming` (`string`): 格式: `EACH_SHIPMENT|ORDER_COMPLETE`；发送时机：EACH_SHIPMENT 每次发货 / ORDER_COMPLETE 整单发完；打开时必填
- `orderSources*` (`string[]`): 允许新出发货确认的出库原单来源：MANUAL 手工创建 / API 接口创建 / EDI / SALES 销售履约 / WAREHOUSE 仓库直建 / TRANSFER 调拨 / PURCHASE_RETURN 采购退货；空数组表示不限制
- `orderTypes` (`string[]`): 按商户默认出的单里，允许新出发货确认的出库类型：内置值 SALES 销售出库 / TRANSFER 调拨出库 / PURCHASE_RETURN 采购退货出库 / TITLE_TRANSFER 所有权转移 / TRANSLOAD 转运 / DIRECT_SHIP_TO_FACILITY 直送仓库 / OTHER 其他出库，也可以填仓库直建单上的自动值（大写下划线代码，如 CROSS_DOCK）；零售商配了发送时机的单不受影响。空数组表示不限制，不传保持原值
- `resendOnRevision*` (`boolean`): 已出的发货确认出了新版本时是否自动再推一次

#### `ShipmentConfirmationSettingView`
当前商户的发货确认默认设置：出库单没挂零售商、或零售商的发送时机留空时按这份；接口直接返回本视图。
- `enabled` (`boolean`): 是否按商户默认出发货确认
- `sendTiming` (`string`): 发送时机 EACH_SHIPMENT 每次发货 / ORDER_COMPLETE 整单发完；从没设置过为空
- `orderSources` (`string[]`): 允许新出发货确认的出库原单来源：MANUAL / API / EDI / SALES / WAREHOUSE / TRANSFER / PURCHASE_RETURN；空表示不限制
- `orderTypes` (`string[]`): 允许新出发货确认的出库类型（内置值或仓库直建单上的自动值）；空表示不限制
- `resendOnRevision` (`boolean`): 已出的发货确认出了新版本时是否自动再推一次
- `enabledAt` (`string (date-time)`): 生效起点（UTC）：只给这之后才发货的批次自动出；从没打开过为空

#### `ShipmentNotificationReEvaluateResult`
在出库单上人工重新判定装运通知的结果，预先发货通知与发货确认各一份；零售商没约定的那一样为 null。
- `advanceShipNotices` (`AdvanceShipNoticeBrief[]`): 判定后这张单相关的预先发货通知
- `shipmentConfirmation` (`ShipmentConfirmationBackfillResult`): 发货确认这次补齐的结果
