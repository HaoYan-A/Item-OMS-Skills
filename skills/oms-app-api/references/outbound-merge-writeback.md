# 出库合单规则与仓库回写信封

> 涵盖：出库单手动/自动合并、合单规则与尝试日志、仓库回写信封留痕与人工处置。共 **24** 个端点、**34** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **出库合并日志**（3）
  - `GET /app-api/v1/outbound-merge-logs` — 分页查询合并尝试日志
  - `GET /app-api/v1/outbound-merge-logs/{id}` — 读取合并尝试详情及当时的规则和原单快照
  - `GET /app-api/v1/outbound-merge-logs/rule-options` — 日志中的历史规则选项，包含已删除规则
- **Outbound 出库单合并**（2）
  - `POST /app-api/v1/outbound-orders/{id}/release-hold` — 手动放行等待池中的出库单（立即离池单发）
  - `POST /app-api/v1/outbound-orders/merge` — 手动合并出库单（校验不通过返回逐单原因，全通过建主单并下发）
- **Outbound 合并规则配置**（9）
  - `GET /app-api/v1/outbound-merge-rules` — 按仓库列出全部合并规则（含停用），优先级升序
  - `POST /app-api/v1/outbound-merge-rules` — 新建合并规则（仓库多选各存独立副本，返回各副本 id）
  - `PUT /app-api/v1/outbound-merge-rules/{id}` — 更新合并规则
  - `DELETE /app-api/v1/outbound-merge-rules/{id}` — 删除合并规则（软删）
  - `PATCH /app-api/v1/outbound-merge-rules/{id}/enabled` — 启用 / 停用合并规则
  - `GET /app-api/v1/outbound-merge-rules/recent-merges` — 规则中心最近合并列表：最新的合并主单概要（limit 上限 20，缺省 5）
  - `PUT /app-api/v1/outbound-merge-rules/reorder` — 同仓内重排优先级（传入该仓完整有序 id 列表）
  - `POST /app-api/v1/outbound-merge-rules/simulate` — 规则试算：用编辑器里的草稿配置，对该仓最近一段时间的出库单跑一遍分组预览（只读，不落库）
  - `GET /app-api/v1/outbound-merge-rules/summary` — 规则中心汇总：跨全部仓库的规则启用情况 + 时间窗内合并产出（days 仅接受 7/30，缺省 7；tz 为账号时区，按它切自然日，缺省 UTC）
- **Outbound Writeback Envelope**（10）
  - `GET /app-api/outbound-writeback-envelopes` — 回写信封分页列表
  - `GET /app-api/outbound-writeback-envelopes/{id}` — 回写信封详情（含原始报文）
  - `POST /app-api/outbound-writeback-envelopes/{id}/correct-and-reprocess` — 保存行级修正并立即重试（发货轴 REJECTED / PROCESS_FAILED 信封）
  - `GET /app-api/outbound-writeback-envelopes/{id}/correction-context` — 行级修正上下文（发货轴 REJECTED / PROCESS_FAILED 信封）
  - `POST /app-api/outbound-writeback-envelopes/{id}/force-close-short` — 强制短装收口（仅状态事件轴 CLOSED_SHORT 的 REJECTED 信封：跳过行覆盖校验收口）
  - `POST /app-api/outbound-writeback-envelopes/{id}/reprocess` — 重新处理（REJECTED / PROCESS_FAILED 信封，复用消化路径返回真实终态）
  - `POST /app-api/outbound-writeback-envelopes/{id}/resolve-location` — 补写仓库码并重放（仓库码缺失 / 解析不到 OMS 仓库被拒的信封）
  - `GET /app-api/outbound-writeback-envelopes/by-dn` — 按出库单外部单号（DN）反查回写信封时间线（出库单详情页回写记录区）
  - `POST /app-api/outbound-writeback-envelopes/reprocess-batch` — 批量重新处理回写信封（逐条独立，返回逐条真实终态）
  - `GET /app-api/outbound-writeback-envelopes/summary` — 日志中心汇总：时间窗内的回写量、结局构成与最近记录

## 接口详情

### 出库合并日志

#### `GET /app-api/v1/outbound-merge-logs` — 分页查询合并尝试日志
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`): 长度: [0, 256]
  - `locationId` (`string (int64)`)
  - `ruleId` (`string (int64)`)
  - `mergeMethod` (`string`): 格式: `MANUAL|AUTOMATIC`
  - `outcome` (`string`): 格式: `SUCCESS|NOT_MERGED|FAILED`
  - `dissolved` (`boolean`)
  - `occurredFrom` (`string (date-time)`)
  - `occurredTo` (`string (date-time)`)
- **Response** (`RespData.data`): `RespPage<OutboundMergeLogResult>`

#### `GET /app-api/v1/outbound-merge-logs/{id}` — 读取合并尝试详情及当时的规则和原单快照
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `OutboundMergeLogDetailResult`

#### `GET /app-api/v1/outbound-merge-logs/rule-options` — 日志中的历史规则选项，包含已删除规则
- **Query 参数**: `locationId` (`string (int64)`)
- **Response** (`RespData.data`): `OutboundMergeLogRuleResult[]`

### Outbound 出库单合并

#### `POST /app-api/v1/outbound-orders/{id}/release-hold` — 手动放行等待池中的出库单（立即离池单发）
> 手动放行：等待池中的单立即离池单发（运营催单用，不置豁免）。
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/outbound-orders/merge` — 手动合并出库单（校验不通过返回逐单原因，全通过建主单并下发）
> 手动合并：校验不通过时返回逐单原因清单（不执行），全部通过时建主单并立即下发。
- **Body** (`application/json`, 必填): `OutboundMergeRequest`
- **Response** (`RespData.data`): `OutboundMergeResponse`

### Outbound 合并规则配置

#### `GET /app-api/v1/outbound-merge-rules` — 按仓库列出全部合并规则（含停用），优先级升序
- **Query 参数**: `locationId*` (`string (int64)`)
- **Response** (`RespData.data`): `OutboundMergeRuleView[]`

#### `POST /app-api/v1/outbound-merge-rules` — 新建合并规则（仓库多选各存独立副本，返回各副本 id）
- **Body** (`application/json`, 必填): `OutboundMergeRuleSaveRequest`
- **Response** (`RespData.data`): `string (int64)[]`

#### `PUT /app-api/v1/outbound-merge-rules/{id}` — 更新合并规则
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `OutboundMergeRuleSaveRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/outbound-merge-rules/{id}` — 删除合并规则（软删）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `PATCH /app-api/v1/outbound-merge-rules/{id}/enabled` — 启用 / 停用合并规则
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**: `enabled*` (`boolean`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/outbound-merge-rules/recent-merges` — 规则中心最近合并列表：最新的合并主单概要（limit 上限 20，缺省 5）
- **Query 参数**: `limit` (`int32`, 默认: `5`)
- **Response** (`RespData.data`): `OutboundMergeRecentMergeView[]`

#### `PUT /app-api/v1/outbound-merge-rules/reorder` — 同仓内重排优先级（传入该仓完整有序 id 列表）
- **Query 参数**: `locationId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `string (int64)[]`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/outbound-merge-rules/simulate` — 规则试算：用编辑器里的草稿配置，对该仓最近一段时间的出库单跑一遍分组预览（只读，不落库）
- **Body** (`application/json`, 必填): `OutboundMergeSimulateRequest`
- **Response** (`RespData.data`): `OutboundMergeSimulationResult`

#### `GET /app-api/v1/outbound-merge-rules/summary` — 规则中心汇总：跨全部仓库的规则启用情况 + 时间窗内合并产出（days 仅接受 7/30，缺省 7；tz 为账号时区，按它切自然日，缺省 UTC）
- **Query 参数**: `days` (`int32`, 默认: `7`)；`tz` (`string`)
- **Response** (`RespData.data`): `OutboundMergeRuleSummaryView`

### Outbound Writeback Envelope

#### `GET /app-api/outbound-writeback-envelopes` — 回写信封分页列表
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `reportTypes` (`string[]`): repeat-key；回写轴多选：SHIPMENT / STATUS_EVENT / SNAPSHOT
  - `ingestStatuses` (`string[]`): repeat-key；处理状态多选：RECEIVED / PROCESSING / PROCESSED / DUPLICATE_IGNORED / STALE_IGNORED / PROCESS_FAILED / REJECTED / FORCE_RECORDED
  - `keyword` (`string[]`): repeat-key；信封 DN、导入建单与变更请求的外部单号、Reference No、OMS 出库单号或仓库 DN（前缀匹配）；可重复传或用逗号分隔，最多 200 个
  - `installationCode` (`string`): 来源安装实例 code
  - `createFrom` (`string (date-time)`): 受理时间范围起（含，UTC）
  - `createTo` (`string (date-time)`): 受理时间范围止（含，UTC）
- **Response** (`RespData.data`): `RespPage<OutboundWritebackEnvelopeResponse>`

#### `GET /app-api/outbound-writeback-envelopes/{id}` — 回写信封详情（含原始报文）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `OutboundWritebackEnvelopeResponse`

#### `POST /app-api/outbound-writeback-envelopes/{id}/correct-and-reprocess` — 保存行级修正并立即重试（发货轴 REJECTED / PROCESS_FAILED 信封）
> 只存修正列不动原始报文；修正与报文叠加后重新过完整校验消化，返回真实终态。仍失败时信封回 REJECTED、修正保留可再改
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CorrectEnvelopeRequest`
- **Response** (`RespData.data`): `WritebackReceiptResponse`

#### `GET /app-api/outbound-writeback-envelopes/{id}/correction-context` — 行级修正上下文（发货轴 REJECTED / PROCESS_FAILED 信封）
> 报文行 + 逐行定位诊断（按原始报文与当前修正叠加后的有效视图算）+ 出库单行候选。原始报文不可修改，修正以独立列叠加
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `OutboundEnvelopeCorrectionContextView`

#### `POST /app-api/outbound-writeback-envelopes/{id}/force-close-short` — 强制短装收口（仅状态事件轴 CLOSED_SHORT 的 REJECTED 信封：跳过行覆盖校验收口）
> 定位得到的报文行照常核对发货凭证，定位不到的行按 OMS 已入账实发量处理；理由必填、操作人落审计列
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `ForceCloseShortRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/outbound-writeback-envelopes/{id}/reprocess` — 重新处理（REJECTED / PROCESS_FAILED 信封，复用消化路径返回真实终态）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `WritebackReceiptResponse`

#### `POST /app-api/outbound-writeback-envelopes/{id}/resolve-location` — 补写仓库码并重放（仓库码缺失 / 解析不到 OMS 仓库被拒的信封）
> 只改仓库定位列，不改原始报文（报文是留痕证据）。补完立即走重放路径消化并返回真实终态
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `ResolveEnvelopeLocationRequest`
- **Response** (`RespData.data`): `WritebackReceiptResponse`

#### `GET /app-api/outbound-writeback-envelopes/by-dn` — 按出库单外部单号（DN）反查回写信封时间线（出库单详情页回写记录区）
> 仓库单号按仓库各自编号、跨仓会撞号，传 locationId 收窄到本仓；不传则跨仓列出（排查用）
- **Query 参数**: `dn*` (`string`)；`locationId` (`string (int64)`)
- **Response** (`RespData.data`): `OutboundWritebackEnvelopeResponse[]`

#### `POST /app-api/outbound-writeback-envelopes/reprocess-batch` — 批量重新处理回写信封（逐条独立，返回逐条真实终态）
- **Body** (`application/json`, 必填): `OutboundWritebackBatchReprocessRequest`
- **Response** (`RespData.data`): `OutboundWritebackBatchReprocessResult`

#### `GET /app-api/outbound-writeback-envelopes/summary` — 日志中心汇总：时间窗内的回写量、结局构成与最近记录
- **Query 参数**: `window` (`string`, 默认: `"7d"`)；`tz` (`string`)
- **Response** (`RespData.data`): `LogSummary`（见 `common-schemas.md`）

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `CorrectEnvelopeRequest`
保存信封行级修正并立即重试的请求。 只传被修正的行；每行「忽略」与「归属修正」互斥。结构约束（下标界内不重复、至少留一行、 归属行属本单、单位不一致时数量必填）由应用服务校验。
- `lines*` (`CorrectEnvelopeRequest.Line[]`): 被修正的行（未出现的报文行原样进定位链）
- `reason*` (`string`): 长度: [0, 1024]；修正理由（必填，落审计列）

#### `CorrectEnvelopeRequest.Line`
被修正的行（未出现的报文行原样进定位链）
- `lineIndex*` (`int32`): 原始报文 lines 数组下标（0 起）
- `outboundOrderLineId` (`string`): 归属的出库单行 ID（雪花，String 传输）。与 ignored 互斥
- `quantity` (`int32`): 范围: >= 1；按归属行单位换算后的发货数量。报文行单位与归属行单位不一致时必填
- `ignored` (`boolean`): true=该行不入台账（报文含本单不存在的行）。与归属修正互斥

#### `ForceCloseShortRequest`
强制短装收口请求（仅状态事件轴 CLOSED_SHORT 事件的 REJECTED 信封）。
- `reason*` (`string`): 长度: [0, 1024]；强制短装收口理由（必填，落审计列）

#### `MergeApplyCondition`
适用条件数组（field/op/values 三元组，全部满足才命中；空 = 全命中）
- `field` (`string`): 参与判定的字段码（取值见 MergeApplyFieldEnum）
- `op` (`string`): 比较运算符（取值见 MergeConditionOpEnum）：IN / NOT_IN / EQ / IS_NULL / IS_NOT_NULL
- `values` (`string[]`): 比较值：IN / NOT_IN 取全集，EQ 取第一个元素，IS_NULL / IS_NOT_NULL 忽略

#### `OutboundEnvelopeCorrectionContextView`
信封行级修正上下文——修正对话框一屏所需的全部数据：报文行（含逐行定位诊断与当前修正）、 出库单行候选、单头。只暴露对话框实际消费的字段；既有修正审计走信封详情接口，不在此重复。 诊断按「原始报文 + 当前修正」合并后的有效视图算——重试真正执行什么口径，界面就展示什么 口径；报文行字段本身展示原始值（原始报文是证据，修正另列呈现）。
- `dn` (`string`): 报文解析出的仓库出库单号（DN），与仓库共同构成信封分组键
- `orderNo` (`string`): 定位到的 OMS 出库单号
- `orderStatus` (`string`): 出库单当前状态：前端据此提示重试后是「完整入账推状态」还是「只补台账」
- `payloadLines` (`OutboundEnvelopeCorrectionContextView.PayloadLine[]`): 报文行清单（含逐行定位诊断与当前修正）
- `orderLines` (`OutboundEnvelopeCorrectionContextView.OrderLine[]`): 出库单行候选清单（归属下拉的数据源）

#### `OutboundEnvelopeCorrectionContextView.OrderLine`
出库单行候选（归属下拉的数据源）。
- `id` (`string (int64)`): 出库单行 ID
- `sku` (`string`): OMS 侧商品编码
- `warehouseSku` (`string`): 仓库侧商品编码
- `uomCode` (`string`): 该行数量所用计量单位编码
- `quantity` (`int32`): 订购数量（按 uomCode 计量）
- `shippedQuantity` (`int32`): 已发货数量（按 uomCode 计量）

#### `OutboundEnvelopeCorrectionContextView.PayloadLine`
一条报文行：原始字段 + 有效视图诊断 + 当前修正。
- `lineIndex` (`int32`): 该行在原始报文行数组中的下标（从 0 起）
- `itemId` (`string`): 报文原始商品编码
- `itemName` (`string`): 报文原始商品名称
- `uomCode` (`string`): 报文原始计量单位编码
- `quantity` (`int32`): 报文原始数量（按报文单位计量）
- `matchLevel` (`string`): 定位命中级别（LineMatchLevel 名），失败时为空
- `failureKind` (`string`): 定位失败类别（LineFailureKind 名），命中时为空
- `failureKey` (`string`): 引发键错配失败的键值（仅键错配类失败有值）
- `uomExpected` (`string`): 命中行的单位编码（供单位比对展示）
- `uomMismatch` (`boolean`): 定位成功但报文单位与命中行单位冲突
- `correctedOrderLineId` (`string`): 当前修正指定的归属出库行 id（雪花字符串）
- `correctedQuantity` (`int32`): 当前修正指定的数量（按归属行单位）
- `ignored` (`boolean`): 当前修正标记该行不入台账
- `correctionStale` (`boolean`): 当前修正已失效（归属行不再属于本单），需重新修正

#### `OutboundMergeLogCandidateResult`
候选原单的当时信息及实际参与结果。
- `outboundOrderId` (`string (int64)`)
- `outboundOrderNo` (`string`)
- `locationId` (`string (int64)`)
- `locationName` (`string`)
- `salesOrderId` (`string (int64)`)
- `salesOrderNo` (`string`)
- `externalCode` (`string`)
- `outcome` (`string`)
- `reasonCode` (`string`)
- `reason` (`string`)
- `snapshot` (`OutboundMergeOrderSnapshot`)

#### `OutboundMergeLogDetailResult`
单次尝试的详情：摘要、完整规则或手动设置、全部候选单。
- `log` (`OutboundMergeLogResult`)
- `ruleSnapshot` (`OutboundMergeRuleSnapshot`)
- `inheritPolicy` (`string`)
- `inheritOverrides` (`map<string, string>`)
- `candidates` (`OutboundMergeLogCandidateResult[]`)

#### `OutboundMergeLogLocation`
合并尝试涉及的仓库快照，名称不随仓库改名更新。
- `id` (`string (int64)`): 仓库标识
- `name` (`string`): 当时的仓库名称

#### `OutboundMergeLogResult`
- `id` (`string (int64)`)
- `mergeMethod` (`string`)
- `outcome` (`string`)
- `ruleId` (`string (int64)`)
- `ruleName` (`string`)
- `locations` (`OutboundMergeLogLocation[]`)
- `masterOrderId` (`string (int64)`)
- `masterOrderNo` (`string`)
- `candidateCount` (`int32`)
- `includedCount` (`int32`)
- `excludedCount` (`int32`)
- `operator` (`string`)
- `operatorName` (`string`)
- `operatorEmail` (`string`)
- `reasonCode` (`string`)
- `reason` (`string`)
- `occurredAt` (`string (date-time)`)
- `dissolvedAt` (`string (date-time)`)

#### `OutboundMergeLogRuleResult`
历史日志中的规则筛选选项。
- `id` (`string (int64)`)
- `name` (`string`)

#### `OutboundMergeOrderSnapshot`
候选出库单在实际校验时的关键字段快照。 状态与异常标记用于判断资格；类型、运输方式、安装和地址用于共同条件； 渠道、承运商、配送服务、日期、标签等用于规则分组，全部保存当时值。
- `status` (`string`)
- `exceptionFlag` (`int32`)
- `mergeMasterFlag` (`int32`)
- `mergeExempt` (`int32`)
- `type` (`string`)
- `shipMethod` (`string`)
- `pluginInstallationId` (`string (int64)`)
- `mergeRuleId` (`string (int64)`)
- `salesChannelId` (`string (int64)`)
- `omsCarrierId` (`string (int64)`)
- `omsDeliveryServiceId` (`string (int64)`)
- `priority` (`string`)
- `isRush` (`int32`)
- `isInternational` (`int32`)
- `retailerCode` (`string`)
- `orderTags` (`string[]`)
- `shipToName` (`string`)
- `shipToCountry` (`string`)
- `shipToCountryCode` (`string`)
- `shipToProvince` (`string`)
- `shipToProvinceCode` (`string`)
- `shipToCity` (`string`)
- `shipToDistrict` (`string`)
- `shipToStreet` (`string`)
- `shipToStreet2` (`string`)
- `shipToPostalCode` (`string`)
- `requestedDeliveryAt` (`string (date-time)`)
- `expectedShipAt` (`string (date-time)`)
- `orderedAt` (`string (date-time)`)
- `createdAt` (`string (date-time)`)
- `mergeHoldUntilAt` (`string (date-time)`)
- `shipNoLater` (`string (date-time)`)

#### `OutboundMergeRecentMergeView`
规则中心「最近合并」列表行：一次合并产出的主单概要。
- `id` (`string (int64)`): 主单出库单 id
- `orderNo` (`string`): 主单出库单号
- `locationName` (`string`): 执行仓库名
- `sourceCount` (`int64 (number | string)`): 被并入的原单数
- `createTime` (`string (date-time)`): 主单创建时间（即合并发生时间）

#### `OutboundMergeRejectedOrder`
校验不通过的单据清单（为空表示合并已执行）
- `orderId` (`string (int64)`)
- `orderNo` (`string`): 出库单单号（单不存在时为空）
- `reasonCode` (`string`): 原因编码：NOT_FOUND / NOT_PENDING / HAS_EXCEPTION / IS_MASTER / LOCATION_MISMATCH / INSTALLATION_MISMATCH / TYPE_MISMATCH / SHIP_METHOD_MISMATCH / ADDRESS_MISMATCH
- `reason` (`string`): 人读原因（英文）

#### `OutboundMergeRequest`
手动合并出库单请求。
- `orderIds*` (`string (int64)[]`): 待合并出库单 ID 列表（去重后 2-20 张，全部 PENDING 且同仓 / 同类型 / 同运输方式 / 地址一致）
- `inheritPolicy` (`string`): 数据继承策略：OLDEST 按最早原单（缺省默认）/ NEWEST 按最新原单 / CLEAN 置空
- `remarkInheritPolicy` (`string`): 备注附件组单独指定的策略（OLDEST / NEWEST / CLEAN）；留空则跟随 inheritPolicy。三个文本备注恒为多单聚合，本策略在其上只定顺序与是否置空；notes / 扩展属性 / 自定义字段按本策略整取一张原单

#### `OutboundMergeResponse`
手动合并出库单响应。校验不通过时 `masterId` 为空、`rejected` 给出逐单原因， 不执行合并；全部通过时 `rejected` 为空。
- `masterId` (`string (int64)`): 合并主单 ID（校验失败时为空）
- `masterOrderNo` (`string`): 合并主单单号（校验失败时为空）
- `rejected` (`OutboundMergeRejectedOrder[]`): 校验不通过的单据清单（为空表示合并已执行）

#### `OutboundMergeRuleSaveRequest`
保存合并规则请求（新建 / 更新共用；新建时 locationIds 必填、支持多选各存独立副本，更新时忽略）。
- `name*` (`string`): 规则名，同商户同仓库内唯一
- `locationIds` (`string (int64)[]`): 所属仓库 id 列表（新建必填，多选各存独立副本；更新时忽略）
- `applyWhen` (`MergeApplyCondition[]`): 适用条件数组（field/op/values 三元组，全部满足才命中；空 = 全命中）
- `mergeFields*` (`string[]`): 合并条件字段码数组：CHANNEL / CARRIER / SHIPPING_OPTION / PRIORITY / PLANNED_DELIVERY_DATE / EXPECTED_SHIPMENT_DATE / ORDER_DATE / ORDER_TAG / RETAILER
- `windowMode*` (`string`): 停留窗模式：FIXED_DELAY 固定延迟 / DAILY_CUTOFF 对齐每日截单
- `windowMinutes` (`int32`): 固定延迟分钟数（FIXED_DELAY 必填）
- `cutoffTimes` (`string[]`): 每日截单时点数组（HH:mm，DAILY_CUTOFF 用；空则取仓库自身截单时间）
- `safetyLeadMinutes` (`int32`): 安全阀提前量分钟数，缺省 1440（24 小时）
- `maxOrders` (`int32`): 单张主单最多合并原单数，缺省 10，下限 2
- `inheritPolicy` (`string`): 数据继承总开关：OLDEST（缺省）/ NEWEST / CLEAN
- `inheritOverrides` (`map<string, string>`): 继承分组覆盖（组码到策略）：REMARK_ATTACHMENT / TIME_DATE（不支持 CLEAN）/ BUSINESS_REFERENCE；空 = 全跟随总开关
- `enabled` (`boolean`): 是否启用，缺省 true
- `version` (`int32`): 期望版本号（更新必填，取自查询返回的 version）；与库中不一致说明规则已被他人改过，返回 409

#### `OutboundMergeRuleSnapshot`
合并时实际使用的完整规则配置，保留历史参数，不随当前规则变更。
- `id` (`string (int64)`)
- `name` (`string`)
- `locationId` (`string (int64)`)
- `displayOrder` (`int32`)
- `applyWhen` (`MergeApplyCondition[]`)
- `mergeFields` (`string[]`)
- `windowMode` (`string`)
- `windowMinutes` (`int32`)
- `cutoffTimes` (`string[]`)
- `safetyLeadMinutes` (`int32`)
- `maxOrders` (`int32`)
- `inheritPolicy` (`string`)
- `inheritOverrides` (`map<string, string>`)
- `enabled` (`int32`)
- `version` (`int32`)

#### `OutboundMergeRuleSummaryView`
规则中心汇总视图：合并规则跨仓库启用情况 + 时间窗内合并产出（只读）。
- `ruleTotal` (`int32`): 规则总数（含停用，跨全部仓库）
- `ruleEnabled` (`int32`): 启用中的规则数
- `locationCount` (`int32`): 配置了至少一条规则的仓库数
- `windowDays` (`int32`): 统计时间窗天数（7 或 30）
- `mergedSourceCount` (`int64 (number | string)`): 窗口内被并入主单的原单数（只给窗口总量）
- `mergeMasterCount` (`int32`): 窗口内合并产出的主单数
- `dailyActivity` (`OutboundMergeRuleSummaryView.DailyActivity[]`): 按天分桶明细（仅含有合并的日期，前端补零；按天只数主单）

#### `OutboundMergeRuleSummaryView.DailyActivity`
单日合并产出（date 为 yyyy-MM-dd）。
- `date` (`string`)
- `masterCount` (`int64 (number | string)`)

#### `OutboundMergeRuleView`
合并规则视图（列表 / 详情共用，Controller 直接序列化返回；照 DispatchPolicyView 先例放 application/result）。
- `id` (`string (int64)`): 规则 ID
- `name` (`string`): 规则名，同商户同仓库内唯一
- `locationId` (`string (int64)`): 所属仓库 ID
- `displayOrder` (`int32`): 同仓内优先级，升序，值越小越先匹配
- `applyWhen` (`MergeApplyCondition[]`): 适用条件数组（全部满足才命中；空表示全命中）
- `mergeFields` (`string[]`): 合并条件字段码数组（分组键；收件人姓名与地址指纹为锁定必选，不入列）
- `windowMode` (`string`): 停留窗模式：FIXED_DELAY 固定延迟 / DAILY_CUTOFF 对齐每日截单时点
- `windowMinutes` (`int32`): 固定延迟分钟数（FIXED_DELAY 模式用）
- `cutoffTimes` (`string[]`): 每日截单时点数组（如 ["10:00","14:00"]，DAILY_CUTOFF 模式用），按仓库时区解释；空则取仓库自身截单时间
- `safetyLeadMinutes` (`int32`): 安全阀提前量（分钟）：放行时间不晚于最晚发运时间减本值
- `maxOrders` (`int32`): 单张主单最多合并的原单数，下限 2
- `inheritPolicy` (`string`): 主单数据继承总开关：OLDEST 取最早原单 / NEWEST 取最新原单 / CLEAN 不继承
- `inheritOverrides` (`map<string, string>`): 继承分组覆盖（组码到策略的映射；空表示全跟随总开关）
- `enabled` (`boolean`): 是否启用
- `version` (`int32`): 乐观锁版本号，更新时回传

#### `OutboundMergeSimulateRequest`
规则试算入参：拿编辑器里还没保存的草稿，对该仓最近一段时间的出库单跑一遍分组预览。 只收影响分组结果的三项（适用条件 / 合并条件 / 单批上限）。停留窗与数据继承不收—— 试算不算时间窗，继承策略只影响主单表头取哪张原单的值、不影响哪些单分到一组， 收了会让人误以为它们参与了计算。
- `locationId*` (`string (int64)`): 试算用的仓库 id（编辑时为规则所属仓，新建多选仓时由用户挑一个）
- `days` (`int32`): 回看天数，仅接受 7 / 30，其余值按 7 处理
- `ruleId` (`string (int64)`): 被编辑规则的 id：编辑已存规则时传，用于在同仓规则队列里把库中那份换成草稿；新建不传
- `applyWhen` (`MergeApplyCondition[]`): 草稿的适用条件数组（全部满足才归本规则管；空 = 该仓订单全归本规则）
- `mergeFields*` (`string[]`): 草稿的合并条件字段码数组（取值同规则保存接口）
- `maxOrders` (`int32`): 单张主单最多合并原单数，缺省 10，下限 2

#### `OutboundMergeSimulationResult`
规则试算结果：样本去向（谁管这批单）+ 本规则的合并效果（能合出什么）+ 分组明细。 三类计数互斥且相加等于 `sampleTotal`：`ownedCount`（归草稿规则管）、 `takenByPriorCount`（被优先级更高的规则先挑走）、`unmatchedCount`（谁都不管，不进合并）。 样例数据： | sampleTotal | ownedCount | takenByPrior | unmatched | groups | masters | reduction | singleton | |-------------|------------|--------------|-----------|--------|---------|-----------|-----------| | 128 | 86 | 30 | 12 | 19 | 21 | 65 | 12 |
- `windowDays` (`int32`): 生效的回看天数（7 或 30）
- `sampleTotal` (`int32`): 样本单数（取样上限截断后的实际条数）
- `sampleTruncated` (`boolean`): 样本是否因上限被截断（true 时下面所有数字都只反映被取到的那部分）
- `ownedCount` (`int32`): 归草稿规则管的单数
- `takenByPriorCount` (`int32`): 被优先级更高的规则先挑走的单数
- `priorRules` (`OutboundMergeSimulationResult.PriorRuleShare[]`): 各前序规则分别挑走多少（按优先级升序，只含挑走过单的规则）
- `unmatchedCount` (`int32`): 没有任何规则命中、不进合并的单数
- `mergeableGroupCount` (`int32`): 至少两张单的分组数
- `estimatedMasterCount` (`int32`): 预计合出的主单数（一组超 maxOrders 会切成多张）
- `estimatedReduction` (`int32`): 预计少发的出库单数 = 参与合并的单数 − 预计主单数
- `singletonCount` (`int32`): 归本规则但找不到同伴、仍会单独发的单数
- `deliveryServiceUnmappedCount` (`int32`): 买家运输档位未映射、不参与自动合并的单数（不进合并池， 也不计入 sampleTotal）
- `retailerDisallowedCount` (`int32`): 零售商关闭了「允许合并出库」、不参与合并的单数（不进合并池， 也不计入 sampleTotal）
- `deliveryServiceSplitCount` (`int32`): 只因买家运输档位不同才落单的单数（已计入 singletonCount）
- `groupsOmitted` (`int32`): 因明细条数上限未列出的分组数（已计入上面的汇总数字）
- `groups` (`OutboundMergeSimulationResult.SimulatedGroup[]`): 分组明细，按组内单数倒序

#### `OutboundMergeSimulationResult.GroupFieldValue`
分组键上某个合并条件字段的取值。 取值是数组而非单值：订单标签本身就是集合；优先级在加急单上额外带一个 `rush` 元素（同 `MergeApplyConditions.RUSH_TOKEN` 的写法）， 由前端各自配文案——后端拼「高 · 加急」这类中文会把界面语言写死。
- `field` (`string`): 字段码（见 MergeGroupFieldEnum，前端按码取标签）
- `values` (`string[]`): 该组的取值；id 类字段（渠道 / 承运商 / 配送服务）已回填成名字， 查不到名字时回落 id 原值。字段为空时为空数组（前端显示「未指定」）

#### `OutboundMergeSimulationResult.GroupOrder`
组内一张出库单。 带建单时间是有意为之：试算不算等待时间窗，跨天的单也会分到同一组， 给出日期让人自己看得见这一组实际横跨多久、真实放行时未必凑得齐。
- `id` (`string (int64)`): 出库单 id
- `orderNo` (`string`): 出库单号
- `createTime` (`string (date-time)`): 建单时间

#### `OutboundMergeSimulationResult.PriorRuleShare`
某条前序规则挑走的单数。
- `ruleId` (`string (int64)`): 规则 id
- `ruleName` (`string`): 规则名（取试算那一刻的值）
- `orderCount` (`int32`): 挑走的单数

#### `OutboundMergeSimulationResult.SimulatedGroup`
一个分组：这些单的分组键完全相同，会被合成 masterCount 张主单。 收件人与地址四段不是规则勾出来的，是合并写死的硬条件（同人同址才合包裹）； type / shipMethod / deliveryService 同理。mergeFieldValues 才是规则勾选的合并条件及其取值。
- `shipToName` (`string`): 收件人姓名
- `shipToCity` (`string`): 收货城市
- `shipToProvince` (`string`): 收货省州（优先编码，空则全名）
- `shipToPostalCode` (`string`): 收货邮编
- `shipToCountry` (`string`): 收货国家（优先编码，空则全名）
- `type` (`string`): 出库类型
- `shipMethod` (`string`): 运输方式
- `deliveryService` (`string`): 买家运输档位名（查不到名字回落 id）；为空表示这组单都没有档位要求
- `mergeFieldValues` (`OutboundMergeSimulationResult.GroupFieldValue[]`): 规则勾选的合并条件各自的取值（id 类字段已回填成人能读的名字）
- `orderCount` (`int32`): 组内单数
- `masterCount` (`int32`): 预计合出几张主单（按 maxOrders 切段，余 1 张的那段不算）
- `leftoverCount` (`int32`): 组内凑不成对、仍会单独发的单数——11 张按上限 10 切成 10 + 1 时， 主单只有 1 张，不交代这 1 张的去向会让人对不上账
- `orders` (`OutboundMergeSimulationResult.GroupOrder[]`): 组内出库单，按建单时间升序

#### `OutboundWritebackBatchReprocessRequest`
出库回写信封批量重新处理请求。
- `ids*` (`string (int64)[]`): 信封雪花 ID 列表；前端以字符串传输，重复 ID 由服务端保序去重

#### `OutboundWritebackBatchReprocessResult`
出库回写信封批量重新处理结果。
- `total` (`int32`)
- `succeeded` (`int32`)
- `failed` (`int32`)
- `results` (`OutboundWritebackBatchReprocessResult.Item[]`)

#### `OutboundWritebackBatchReprocessResult.Item`
单条信封的实际处理结果。
- `id` (`string (int64)`)
- `dn` (`string`)
- `success` (`boolean`)
- `status` (`string`)
- `reason` (`string`)

#### `OutboundWritebackEnvelopeResponse`
出库回写信封响应（列表 / 详情共用；rawPayload 仅详情端点填充）。
- `id` (`string`): 信封 id（雪花，字符串传输）
- `reportType` (`string`): 回写轴：SHIPMENT / STATUS_EVENT / SNAPSHOT
- `dn` (`string`): 出库单外部单号（DN）
- `facilityCode` (`string`): 报文携带的仓库码原值（OMS 口径 = location.external_code，形如 FAC260）；缺失为 null
- `locationId` (`string`): 仓库码解析出的 OMS 仓库 id（字符串传输）；解析不到为 null，此时信封被拒，需补码重放
- `locationName` (`string`): 仓库名（按 locationId 回填，便于人工核对；解析不到为 null）
- `idempotencyKey` (`string`): 轴内幂等键
- `installationCode` (`string`): 来源插件安装实例 code
- `pluginCode` (`string`): 来源插件 code
- `ingestStatus` (`string`): 处理状态
- `retryable` (`boolean`): 是否还会被重试调度
- `retryCount` (`int32`): 已失败重试次数
- `nextRetryAt` (`string (date-time)`): 下次重试时间（UTC）
- `rejectReasonCode` (`string`): 拒绝 / 失败原因码
- `rejectReasonMsg` (`string`): 拒绝 / 失败原因描述
- `warningDetail` (`string[]`): 消化成功但有告警的明细
- `outboundOrderId` (`string`): 命中的出库单 id（字符串传输）
- `sourceOccurredAt` (`string (date-time)`): 来源事件发生时刻墙钟
- `processedAt` (`string (date-time)`): 到达终态的时刻（UTC）
- `createTime` (`string (date-time)`): 受理时间
- `forceRecordedBy` (`string`): 强制落账操作人
- `forceRecordedByName` (`string`): 强制落账操作人姓名：是真人用户 id 时反查 IAM 得到，反查不到为 null（前端回落展示原始 id）
- `forceRecordedReason` (`string`): 强制落账理由
- `forceRecordedAt` (`string (date-time)`): 强制落账时刻
- `correctedBy` (`string`): 人工行级修正操作人（仅发货轴，修正过的信封有值）
- `correctedByName` (`string`): 人工行级修正操作人姓名：口径同 forceRecordedByName
- `correctedReason` (`string`): 人工行级修正理由
- `correctedAt` (`string (date-time)`): 人工行级修正时刻（重复修正时刷新）
- `rawPayloadTruncated` (`boolean`): 报文是否被截断（不可重放）
- `payloadBytes` (`int32`): 报文字节数
- `rawPayload` (`map<string, object>`): 原始报文（仅详情端点填充）
- `rawPayloadUnavailable` (`boolean`): true = 报文存在对象存储上、这次没取回来（不是没有原文），仅详情端点可能为 true

#### `ResolveEnvelopeLocationRequest`
补写信封仓库码请求（仓库码缺失 / 解析不到 OMS 仓库被拒的信封）。
- `facilityCode*` (`string`): 长度: [0, 128]；OMS 口径仓库码（= location.external_code，形如 FAC260），须能在本信封的安装实例下解析到仓库。 不要填 WMS 侧的记账码 / facilityId。

#### `WritebackReceiptResponse`
Acceptance receipt for a writeback payload (shared by the endpoints of all three axes). Asynchronous acceptance returns status=RECEIVED; synchronous processing returns the real terminal status (degrading to RECEIVED on timeout); a duplicate delivery returns idempotent=true together with the current state of the existing envelope. Business failures no longer surface as HTTP 4xx: every call is accepted with 200, the failure is recorded on the envelope, and retries are owned by OMS.
- `envelopeId` (`string`): Envelope id (snowflake ID, transmitted as a string)
- `status` (`string`): Envelope processing status: RECEIVED / PROCESSED / DUPLICATE_IGNORED / STALE_IGNORED / PROCESS_FAILED / REJECTED
- `idempotent` (`boolean`): Whether this delivery was a duplicate that matched an existing envelope
- `reasonCode` (`string`): Failure or rejection reason code
- `reasonMsg` (`string`): Failure or rejection reason description
- `warnings` (`string[]`): Details of warnings raised on otherwise successful processing (for example the shipment ledger was written but the status progression failed)
