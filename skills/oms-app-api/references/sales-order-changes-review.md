# 销售订单变更与订单审核

> 涵盖：销售订单变更工作台（评估/接受/拒绝/重试/发货后处理）、审单规则配置与人工审核流水。共 **17** 个端点、**28** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **SalesOrderChange 销售订单变更**（10）
  - `GET /app-api/v1/sales-orders/{id}/changes` — 查看订单变更及其决定和落实状态
  - `GET /app-api/v1/sales-orders/{id}/changes/{changeId}` — 获取销售订单变更详情
  - `POST /app-api/v1/sales-orders/{id}/changes/{changeId}/accept` — 接受销售订单变更
  - `POST /app-api/v1/sales-orders/{id}/changes/{changeId}/arrange-shipment` — 发货后渠道加了货时安排发货：接受这项变更写进订单，已完成的订单重新打开，新加的部分走正常履约
  - `POST /app-api/v1/sales-orders/{id}/changes/{changeId}/effects/{effectId}/release-as-is` — 仓库撤不回时照原样发货：放行这项处理，仓库按原内容继续发货
  - `POST /app-api/v1/sales-orders/{id}/changes/{changeId}/re-evaluate` — 重新评估销售订单变更影响
  - `POST /app-api/v1/sales-orders/{id}/changes/{changeId}/reject` — 拒绝销售订单变更
  - `POST /app-api/v1/sales-orders/{id}/changes/{changeId}/reject-accepted` — 已接受的客户请求仓库撤不回时改为拒绝
  - `POST /app-api/v1/sales-orders/{id}/changes/{changeId}/resolve-offline` — 发货后的差异已在线下处理：记下说明，变更不再算待处理
  - `POST /app-api/v1/sales-orders/{id}/changes/{changeId}/retry` — 重试落实销售订单变更
- **SalesOrderReview 订单审核**（7）
  - `POST /app-api/v1/sales-orders/{id}/review/approve` — 人工审核通过（对等待人工与建议驳回的单均为最终裁决，写入 review_verdict=APPROVED）
  - `POST /app-api/v1/sales-orders/{id}/review/reject` — 人工审核驳回（整单取消 + 留痕）
  - `GET /app-api/v1/sales-orders/review-records` — 审核记录分页查询（审核类事件流水，按时间倒序；eventType 可筛选）
  - `GET /app-api/v1/sales-orders/review-setting` — 查审单配置（开关 + 内置规则 + 待审核单数）
  - `PUT /app-api/v1/sales-orders/review-setting` — 更新审单配置（开关 + 内置规则整份覆盖；关闭不回溯存量待审核单）
  - `GET /app-api/v1/sales-orders/review-setting/risk-level-options` — 渠道风险等级规则的下拉候选（近期订单出现过的值 + 常见兜底值；值域自由，允许手输）
  - `GET /app-api/v1/sales-orders/review-summary` — 规则中心汇总：审单配置概况 + 时间窗内审核活动（days 仅接受 7/30，缺省 7；tz 为账号时区，按它切自然日，缺省 UTC）

## 接口详情

### SalesOrderChange 销售订单变更

#### `GET /app-api/v1/sales-orders/{id}/changes` — 查看订单变更及其决定和落实状态
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesOrderChangeResult[]`

#### `GET /app-api/v1/sales-orders/{id}/changes/{changeId}` — 获取销售订单变更详情
- **Path 参数**: `id*` (`string (int64)`)；`changeId*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesOrderChangeResult`

#### `POST /app-api/v1/sales-orders/{id}/changes/{changeId}/accept` — 接受销售订单变更
- **Path 参数**: `id*` (`string (int64)`)；`changeId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesOrderChangeAcceptRequest`
- **Response** (`RespData.data`): `SalesOrderChangeResult`

#### `POST /app-api/v1/sales-orders/{id}/changes/{changeId}/arrange-shipment` — 发货后渠道加了货时安排发货：接受这项变更写进订单，已完成的订单重新打开，新加的部分走正常履约
- **Path 参数**: `id*` (`string (int64)`)；`changeId*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesOrderChangeResult`

#### `POST /app-api/v1/sales-orders/{id}/changes/{changeId}/effects/{effectId}/release-as-is` — 仓库撤不回时照原样发货：放行这项处理，仓库按原内容继续发货
- **Path 参数**:
  - `id*` (`string (int64)`)
  - `changeId*` (`string (int64)`)
  - `effectId*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesOrderChangeResult`

#### `POST /app-api/v1/sales-orders/{id}/changes/{changeId}/re-evaluate` — 重新评估销售订单变更影响
- **Path 参数**: `id*` (`string (int64)`)；`changeId*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesOrderChangeResult`

#### `POST /app-api/v1/sales-orders/{id}/changes/{changeId}/reject` — 拒绝销售订单变更
- **Path 参数**: `id*` (`string (int64)`)；`changeId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesOrderChangeRejectRequest`
- **Response** (`RespData.data`): `SalesOrderChangeResult`

#### `POST /app-api/v1/sales-orders/{id}/changes/{changeId}/reject-accepted` — 已接受的客户请求仓库撤不回时改为拒绝
- **Path 参数**: `id*` (`string (int64)`)；`changeId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesOrderChangeRejectAcceptedRequest`
- **Response** (`RespData.data`): `SalesOrderChangeResult`

#### `POST /app-api/v1/sales-orders/{id}/changes/{changeId}/resolve-offline` — 发货后的差异已在线下处理：记下说明，变更不再算待处理
- **Path 参数**: `id*` (`string (int64)`)；`changeId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesOrderChangeResolveOfflineRequest`
- **Response** (`RespData.data`): `SalesOrderChangeResult`

#### `POST /app-api/v1/sales-orders/{id}/changes/{changeId}/retry` — 重试落实销售订单变更
- **Path 参数**: `id*` (`string (int64)`)；`changeId*` (`string (int64)`)
- **Response** (`RespData.data`): `SalesOrderChangeResult`

### SalesOrderReview 订单审核

#### `POST /app-api/v1/sales-orders/{id}/review/approve` — 人工审核通过（对等待人工与建议驳回的单均为最终裁决，写入 review_verdict=APPROVED）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/sales-orders/{id}/review/reject` — 人工审核驳回（整单取消 + 留痕）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SalesOrderReviewRejectRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/sales-orders/review-records` — 审核记录分页查询（审核类事件流水，按时间倒序；eventType 可筛选）
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `eventType` (`string`)
- **Response** (`RespData.data`): `RespPage<SalesOrderReviewRecordResponse>`

#### `GET /app-api/v1/sales-orders/review-setting` — 查审单配置（开关 + 内置规则 + 待审核单数）
- **Response** (`RespData.data`): `SalesOrderReviewSettingResponse`

#### `PUT /app-api/v1/sales-orders/review-setting` — 更新审单配置（开关 + 内置规则整份覆盖；关闭不回溯存量待审核单）
- **Body** (`application/json`, 必填): `SalesOrderReviewSettingUpdateRequest`
- **Response** (`RespData.data`): `SalesOrderReviewSettingResponse`

#### `GET /app-api/v1/sales-orders/review-setting/risk-level-options` — 渠道风险等级规则的下拉候选（近期订单出现过的值 + 常见兜底值；值域自由，允许手输）
- **Response** (`RespData.data`): `string[]`

#### `GET /app-api/v1/sales-orders/review-summary` — 规则中心汇总：审单配置概况 + 时间窗内审核活动（days 仅接受 7/30，缺省 7；tz 为账号时区，按它切自然日，缺省 UTC）
- **Query 参数**: `days` (`int32`, 默认: `7`)；`tz` (`string`)
- **Response** (`RespData.data`): `SalesOrderReviewSummaryResponse`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `FulfillmentCommitmentCoverageView`
销售订单每行的承诺、执行下限及完整活动批次。
- `salesOrderId` (`string (int64)`)
- `lines` (`FulfillmentCommitmentCoverageView.Line[]`)
- `batches` (`FulfillmentCommitmentCoverageView.Batch[]`)

#### `FulfillmentCommitmentCoverageView.Address`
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

#### `FulfillmentCommitmentCoverageView.Batch`
- `fulfillmentOrderId` (`string (int64)`)
- `fulfillmentOrderNo` (`string`)
- `commitmentKey` (`string`)
- `status` (`string`)
- `expectedShipAt` (`string (date-time)`)
- `releaseAt` (`string (date-time)`)
- `shipTo` (`FulfillmentCommitmentCoverageView.Address`)
- `lines` (`FulfillmentCommitmentCoverageView.BatchLine[]`)

#### `FulfillmentCommitmentCoverageView.BatchLine`
- `fulfillmentOrderLineId` (`string (int64)`)
- `salesOrderItemId` (`string (int64)`)
- `sourceSalesQuantity` (`int32`)
- `uomCode` (`string`)

#### `FulfillmentCommitmentCoverageView.Line`
- `salesOrderItemId` (`string (int64)`)
- `committedQuantity` (`int32`)
- `dispatchedQuantity` (`int32`)
- `fulfilledQuantity` (`int32`)
- `totalCoverageQuantity` (`int32`)

#### `FulfillmentSalesOrderChangeEffectView`
一个确定目标下的实际履约处理项；状态沿用 FO 变更处理状态。
- `id` (`string (int64)`)
- `salesOrderId` (`string (int64)`)
- `changeId` (`string (int64)`)
- `itemId` (`string (int64)`)
- `fulfillmentOrderId` (`string (int64)`)
- `outboundOrderId` (`string (int64)`)
- `evaluationRevision` (`int64 (number | string)`)
- `demandRevision` (`int64 (number | string)`)
- `effectKey` (`string`)
- `targetDigest` (`string`)
- `action` (`string`)
- `status` (`string`)
- `failureCode` (`string`)
- `failureReason` (`string`)
- `dispatchBlocked` (`boolean`)
- `resolutionType` (`string`): 撤不回时的收口方式：RELEASED_AS_IS 照原样放行 / SETTLED_BY_SHIPMENT 按实发落实 / RELEASED_BY_REJECTION 改为拒绝后放行 / RESOLVED_BY_CURRENT_DEMAND 当前需求一致 / RESOLVED_OFFLINE 已线下处理（撤单没发给仓库）；未收口或撤单成功为 null
- `resolvedAt` (`string (date-time)`): 收口时间（UTC）
- `resolvedBy` (`string`): 收口操作人，系统自动收口为 system
- `failureKind` (`string`): 撤单失败的类别：DEFINITIVE 仓库明确不行（再撤也一样）/ UNKNOWN 结果不明（同步仓库状态后可重试）/ SHIPPED 仓库已发完或短装关闭（系统按实发收尾）；没有失败为 null

#### `ReviewRuleConfig`
单条内置审核规则配置（`sales_order_review_setting.builtin_rules` JSONB 数组的元素）。 数组顺序即求值优先级（商户可拖拽调整），首条命中的规则动作生效。参数字段按 `type` 各取所需，其余为 null；求值逻辑在 `SalesOrderReviewPolicy`， 写入校验与归一在 `SalesOrderReviewSettingDomainService`，本类只承载配置形状。 样例 JSON（数组片段）： [ { "type": "CHANNEL_FRAUD", "enabled": true, "action": "MANUAL", "riskLevels": ["CANCEL", "INVESTIGATE"] }, { "type": "CHANNEL_RISK_LEVEL", "enabled": true, "action": "MANUAL", "riskLevels": ["HIGH", "PENDING"] }, { "type": "INCOMPLETE_ADDRESS", "enabled": true, "action": "MANUAL", "requiredFields": ["COUNTRY", "STREET"] }, { "type": "UNSETTLED_PAYMENT", "enabled": true, "action": "REJECT" }, { "type": "LARGE_AMOUNT", "enabled": true, "action": "MANUAL", "thresholds": [ { "currency": "USD", "amount": 1000 } ] }, { "type": "RISK_TAG", "enabled": false, "action": "MANUAL", "keywordMode": "ANY", "keywords": ["risk", "fraud"] }, { "type": "SHIP_COUNTRY", "enabled": false, "action": "MANUAL", "allowedCountries": ["US", "CA"] } ]
- `type` (`string`): 规则类型（`ReviewRuleTypeEnum` 名称）
- `enabled` (`boolean`): 该条规则是否启用
- `action` (`string`): 命中动作（`ReviewActionEnum` 名称）
- `riskLevels` (`string[]`): CHANNEL_FRAUD 参数：命中档位（取值见 `CANCEL | INVESTIGATE`）； CHANNEL_RISK_LEVEL 参数：命中的风险等级值（自由值域，大写归一， 与评估明细里的 riskLevel 等值匹配）
- `requiredFields` (`string[]`): INCOMPLETE_ADDRESS 参数：必查字段（取值见 `COUNTRY | CITY | STREET | POSTAL_CODE | PHONE`；空 = 只查收货地址存在性）
- `thresholds` (`ReviewRuleConfig.Threshold[]`): LARGE_AMOUNT 参数：每币种阈值行（订单币种无对应行不命中）
- `keywordMode` (`string`): RISK_TAG 参数：关键词组合逻辑（ANY 任一命中 / ALL 全部包含才命中；空按 ANY， 取值见 `ANY | ALL`）
- `keywords` (`string[]`): RISK_TAG 参数：风险关键词（忽略大小写与订单 tags 匹配）
- `allowedCountries` (`string[]`): SHIP_COUNTRY 参数：国家二位码白名单（大写）

#### `ReviewRuleConfig.Threshold`
单币种金额阈值。
- `currency` (`string`): 币种 ISO 4217 码（大写，如 USD）
- `amount` (`number`): 阈值金额（订单总额严格大于该值命中）

#### `SalesOrderChangeAcceptRequest`
操作人确认所查看的评估版本，避免提交过期预览。
- `evaluationRevision*` (`int64 (number | string)`)

#### `SalesOrderChangeDifference`
未落实的业务差异，itemNo 为空表示整笔变更，message 不包含技术异常。
- `itemNo` (`int32`)
- `code` (`string`)
- `message` (`string`)

#### `SalesOrderChangeEvaluation`
一次不可变重新评估，不能覆盖操作人此前看到的目标和基准。
- `evaluationRevision` (`int64 (number | string)`)
- `evaluatedDemandRevision` (`int64 (number | string)`)
- `evaluatedAt` (`string (date-time)`)
- `base` (`SalesOrderDemandSnapshot`)
- `target` (`SalesOrderDemandSnapshot`)
- `differences` (`SalesOrderChangeDifference[]`)
- `executionBasis` (`FulfillmentCommitmentCoverageView`)

#### `SalesOrderChangeRejectAcceptedRequest`
已接受的客户请求仓库撤不回、改为拒绝的入参：原因必填，随冻结处理结果提供给订阅者。
- `reason*` (`string`): 长度: [0, 512]；Reason returned to the request source

#### `SalesOrderChangeRejectRequest`
拒绝客户销售订单变更请求的入参：原因必填，随冻结处理结果提供给订阅者。
- `reason*` (`string`): 长度: [0, 512]；Reason returned to the request source
- `evaluationRevision` (`int64 (number | string)`): Current evaluation revision; omit only for historical requests with unknown baseline

#### `SalesOrderChangeResolveOfflineRequest`
订单变更标记已线下处理的入参：说明必填，写清线下怎么处理的（联系买家、补寄、退款等）。
- `note*` (`string`): 长度: [0, 512]；How the difference was handled offline

#### `SalesOrderChangeResult`
商户查看的销售变更：业务决定、落实和交换结果分离。 `acceptanceStartedByName` / `repliedByName` 是读时回填的操作人展示名 （真人操作反查 IAM 得到登录名）。非真人（`system` / `plugin:` 前缀）或反查 不到时为空，前端按各自口径回落。
- `id` (`string (int64)`)
- `changeNo` (`string`)
- `sequenceNo` (`int32`)
- `orderId` (`string (int64)`)
- `currency` (`string`)
- `inputType` (`string`)
- `handlingType` (`string`)
- `sourceType` (`string`)
- `sourceInstallationCode` (`string`)
- `sourceChangeId` (`string`)
- `envelopeId` (`string (int64)`)
- `baseDemandRevision` (`int64 (number | string)`)
- `appliedDemandRevision` (`int64 (number | string)`)
- `evaluatedDemandRevision` (`int64 (number | string)`)
- `evaluationRevision` (`int64 (number | string)`)
- `resultRevision` (`int64 (number | string)`)
- `baselineStatus` (`string`)
- `decisionStatus` (`string`)
- `executionStatus` (`string`)
- `requestedAt` (`string (date-time)`)
- `acceptanceStartedAt` (`string (date-time)`)
- `acceptanceStartedBy` (`string`)
- `acceptanceStartedByName` (`string`)
- `repliedAt` (`string (date-time)`)
- `repliedBy` (`string`)
- `repliedByName` (`string`)
- `replyReason` (`string`)
- `supersededByChangeId` (`string (int64)`)
- `items` (`SalesOrderChangeResult.Item[]`)
- `differences` (`SalesOrderChangeDifference[]`)
- `evaluationHistory` (`SalesOrderChangeEvaluation[]`)
- `executionItems` (`FulfillmentSalesOrderChangeEffectView[]`)
- `legacyHeaderChanges` (`map<string, object>`)
- `legacyLines` (`map<string, object>[]`)
- `executionResolverNames` (`map<string, string>`): 处理项收口人的展示名，键为处理项的 resolvedBy（真人用户 id），只含反查得到的
- `warehouseCancelBlocked` (`boolean`): 待决定的客户请求接受后要撤的出库单里，有仓库已撤不了的（如仓库已拣货）； 接受前据此提醒「接受后需线下让仓库撤单，不方便撤就直接拒绝」
- `offlineResolvedAt` (`string (date-time)`)
- `offlineResolvedBy` (`string`)
- `offlineResolvedByName` (`string`)
- `offlineResolutionNote` (`string`): 运营标记已线下处理时填写的说明；同组的时间、操作人与展示名未标记时都为空
- `resumePendingOutboundNos` (`string[]`)

#### `SalesOrderChangeResult.Item`
- `id` (`string (int64)`)
- `itemNo` (`int32`)
- `operation` (`string`)
- `itemId` (`string (int64)`)
- `externalOrderLineId` (`string`)
- `before` (`SalesOrderChangeValue`)
- `target` (`SalesOrderChangeValue`)

#### `SalesOrderChangeValue`
一个销售变更业务项的强类型前值或目标；由操作类型选择相应字段。
- `header` (`SalesOrderDemandHeader`)
- `line` (`SalesOrderDemandLine`)
- `addresses` (`SalesOrderDemandAddress[]`)
- `instructions` (`SalesOrderDemandInstruction[]`)
- `cancelled` (`boolean`)

#### `SalesOrderDemandAddress`
Business address values, independent of internal address row identifiers
- `externalId` (`string`)
- `addressType` (`string`)
- `contactName` (`string`)
- `phone` (`string`)
- `email` (`string`)
- `company` (`string`)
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
- `storeName` (`string`)
- `externalCode` (`string`)

#### `SalesOrderDemandHeader`
Mutable commercial terms; null explicitly clears a nullable field in a complete snapshot
- `buyerName` (`string`)
- `buyerEmail` (`string`)
- `buyerPhone` (`string`)
- `tags` (`string[]`)
- `discountAmount` (`number`)
- `taxAmount` (`number`)
- `dutyAmount` (`number`)
- `shippingAmount` (`number`)
- `shipNotBefore` (`string (date-time)`)
- `shipNoLater` (`string (date-time)`)
- `cancelAfter` (`string (date-time)`)
- `requestedShipAt` (`string (date-time)`)
- `incoTerm` (`string`)

#### `SalesOrderDemandInstruction`
Order instructions compared by business content, independent of database row identifiers
- `instructionType` (`string`)
- `content` (`string`)
- `sourceChannel` (`string`)
- `sourceField` (`string`)

#### `SalesOrderDemandLine`
Ordered quantity and unit price use the original sales unit; cancelled and refunded quantities use base units
- `itemId` (`string (int64)`)
- `externalOrderLineId` (`string`)
- `referenceNo` (`string`)
- `sku` (`string`)
- `productName` (`string`)
- `variantName` (`string`)
- `externalProductId` (`string`)
- `externalVariantId` (`string`)
- `masterVariantId` (`string (int64)`)
- `orderedQuantity` (`int32`)
- `orderedUomCode` (`string`)
- `unitPrice` (`number`)
- `discountAmount` (`number`)
- `taxAmount` (`number`)
- `dutyAmount` (`number`)
- `shippingAmount` (`number`)
- `cancelledQuantity` (`int32`)
- `refundedQuantity` (`int32`)
- `shipToAddressExternalId` (`string`)

#### `SalesOrderDemandSnapshot`
Immutable sales demand projection, excluding payments, actual shipments, logistics and delivery attempts
- `currency` (`string`): Immutable sales demand projection, excluding payments, actual shipments, logistics and delivery attempts
- `header` (`SalesOrderDemandHeader`)
- `lines` (`SalesOrderDemandLine[]`)
- `addresses` (`SalesOrderDemandAddress[]`)
- `instructions` (`SalesOrderDemandInstruction[]`)
- `cancelled` (`boolean`)

#### `SalesOrderReviewRecordResponse`
- `id` (`string (int64)`)
- `salesOrderId` (`string (int64)`)
- `salesOrderNo` (`string`)
- `externalOrderNo` (`string`)
- `eventType` (`string`)
- `fromStatus` (`string`)
- `toStatus` (`string`)
- `ruleType` (`string`)
- `reason` (`string`)
- `operator` (`string`)
- `operatorName` (`string`)
- `operatorEmail` (`string`)
- `createTime` (`string (date-time)`)

#### `SalesOrderReviewRejectRequest`
人工审核驳回请求。
- `reason` (`string`): 长度: [0, 512]；驳回原因（可空，空则落默认原因），落审计与取消原因

#### `SalesOrderReviewSettingResponse`
审单配置响应。
- `reviewEnabled` (`boolean`): 审核总开关
- `pendingReviewCount` (`int64 (number | string)`): 当前待审核订单数
- `rules` (`ReviewRuleConfig[]`): 内置规则有序数组（数组顺序即求值优先级）

#### `SalesOrderReviewSettingUpdateRequest`
更新审单配置请求（开关 + 内置规则整份覆盖，数组顺序即求值优先级）。
- `reviewEnabled*` (`boolean`): 审核总开关
- `rules` (`ReviewRuleConfig[]`): 内置规则有序数组（形状与校验见 `ReviewRuleConfig` 与领域服务）

#### `SalesOrderReviewSummaryResponse`
规则中心汇总响应：审单配置概况 + 时间窗内审核活动。
- `reviewEnabled` (`boolean`): 审单总开关
- `totalRuleCount` (`int32`): 内置规则总数
- `enabledRuleCount` (`int32`): 启用中的内置规则数
- `pendingReviewCount` (`int64 (number | string)`): 当前待审核单数
- `windowDays` (`int32`): 统计时间窗天数（7 或 30）
- `approvedCount` (`int64 (number | string)`): 窗口内人工审核通过次数
- `rejectedCount` (`int64 (number | string)`): 窗口内人工审核驳回次数
- `dailyActivity` (`SalesOrderReviewSummaryResponse.DailyActivity[]`): 按天分桶明细（仅含有活动的日期；进入人工审核数只按天给出）

#### `SalesOrderReviewSummaryResponse.DailyActivity`
单日审核活动（date 为 yyyy-MM-dd）。
- `date` (`string`)
- `entered` (`string (int64)`)
- `approved` (`string (int64)`)
- `rejected` (`string (int64)`)
