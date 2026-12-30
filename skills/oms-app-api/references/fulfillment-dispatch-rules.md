# 履约规则、自动分仓与面单规则

> 涵盖：履约准入规则、自动分仓策略与决策记录、面单规则与面单日志。共 **34** 个端点、**57** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **面单规则**（9）
  - `GET /app-api/v1/label-method-rules` — 列出全部面单规则（含停用），按优先级升序
  - `POST /app-api/v1/label-method-rules` — 新建面单规则（排到最后），返回规则 id
  - `PUT /app-api/v1/label-method-rules/{id}` — 更新面单规则
  - `DELETE /app-api/v1/label-method-rules/{id}` — 删除面单规则（软删）
  - `PATCH /app-api/v1/label-method-rules/{id}/enabled` — 启用 / 停用面单规则
  - `PUT /app-api/v1/label-method-rules/reorder` — 重排优先级（传入全部规则的完整有序 id 列表）
  - `GET /app-api/v1/label-method-rules/source-fact-paths` — 某店铺近期订单出现过的渠道原始字段（订单级 sourceFacts 路径），供条件编辑器选字段
  - `GET /app-api/v1/label-method-rules/source-fact-values` — 某店铺近期订单在某个渠道原始字段上出现过的值，供条件编辑器选值
  - `GET /app-api/v1/label-method-rules/summary` — 规则中心汇总：规则启用情况 + 时间窗内新建履约单按面单方式的分布（days 仅接受 7/30，缺省 7；tz 为账号时区，缺省 UTC）
- **面单日志**（3）
  - `GET /app-api/v1/label-method-logs` — 分页查询面单日志，求值时刻倒序
  - `GET /app-api/v1/label-method-logs/{id}` — 读取一条面单日志：当时的订单信息与逐条规则的判断过程
  - `GET /app-api/v1/label-method-logs/rule-options` — 日志里出现过的命中规则，含已删除的规则，供筛选
- **Dispatch 分仓决策记录**（3）
  - `GET /app-api/v1/dispatch/decisions` — 分页查询分仓决策记录
  - `GET /app-api/v1/dispatch/decisions/{id}` — 查询分仓决策记录详情（决策过程：每步轨迹 + 候选快照 + 最终方案 + 缺货）
  - `POST /app-api/v1/dispatch/decisions/redispatch/{fulfillmentOrderId}` — 手动重新分仓（对 HELD / PARTIAL 的履约单按剩余可派量重新寻仓落地，返回本轮决策与缺货汇总）
- **Dispatch 自动分仓配置**（10）
  - `POST /app-api/v1/dispatch/address-probe` — 仓库地址可定位性试算（保存地址后前端调用，返回 LOCATABLE / NOT_LOCATABLE / UNSUPPORTED_COUNTRY / SERVICE_UNAVAILABLE）
  - `GET /app-api/v1/dispatch/policies` — 列出当前商户所有分仓策略（含停用）
  - `POST /app-api/v1/dispatch/policies` — 新建分仓策略
  - `PUT /app-api/v1/dispatch/policies/{id}` — 更新分仓规则组
  - `DELETE /app-api/v1/dispatch/policies/{id}` — 删除分仓规则组（软删）
  - `PATCH /app-api/v1/dispatch/policies/{id}/enabled` — 启用 / 停用分仓规则组
  - `PUT /app-api/v1/dispatch/policies/reorder` — 重排分仓规则组顺序（传入完整有序 id 列表）
  - `GET /app-api/v1/dispatch/presets` — 列出系统推荐预设模板
  - `POST /app-api/v1/dispatch/simulate` — 用编辑器当前规则、或一个保存过的规则组，对选中销售订单试跑分仓（不建单、不占库存、不落库）
  - `GET /app-api/v1/dispatch/summary` — 规则中心汇总：策略启用数 + 时间窗内决策活动（days 仅接受 7/30，缺省 7；tz 为账号时区，按它切自然日，缺省 UTC）
- **FulfillmentRule 履约准入规则**（9）
  - `POST /app-api/v1/fulfillment/decision/force-fulfill` — 强制履约：对被搁置(HELD)订单跳过准入规则强制进入履约；给 itemIds 时只强制放行这些行
  - `POST /app-api/v1/fulfillment/decision/re-evaluate` — 手动重算指定销售订单的履约决策(同步, ≤50)
  - `POST /app-api/v1/fulfillment/decision/re-evaluate-batch` — 批量重算履约决策(异步任务, ≤200)：收单即返任务 id，进度轮询任务查询接口
  - `GET /app-api/v1/fulfillment/decision/re-evaluate-batch/{taskId}` — 查询批量重算任务进度
  - `POST /app-api/v1/fulfillment/decision/revoke-force` — 撤销强制履约：清豁免标记，恢复按规则评估；给 itemIds 时只撤销这些行的强制放行
  - `GET /app-api/v1/sales-channels/{channelId}/fulfillment-rules` — 列出销售渠道的履约规则(含未持久化的 BUILTIN 占位项)
  - `PUT /app-api/v1/sales-channels/{channelId}/fulfillment-rules/{ruleCode}` — upsert 销售渠道的某条履约规则
  - `DELETE /app-api/v1/sales-channels/{channelId}/fulfillment-rules/{ruleCode}` — 软删销售渠道的某条履约规则
  - `GET /app-api/v1/sales-channels/{channelId}/fulfillment-rules/{ruleCode}/options` — 拉履约规则的下拉候选集（BUILTIN 标签规则取渠道历史标记 / PLUGIN 经通用字典能力转发插件）

## 接口详情

### 面单规则

#### `GET /app-api/v1/label-method-rules` — 列出全部面单规则（含停用），按优先级升序
- **Response** (`RespData.data`): `LabelMethodRuleView[]`

#### `POST /app-api/v1/label-method-rules` — 新建面单规则（排到最后），返回规则 id
- **Body** (`application/json`, 必填): `LabelMethodRuleSaveRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `PUT /app-api/v1/label-method-rules/{id}` — 更新面单规则
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `LabelMethodRuleSaveRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/label-method-rules/{id}` — 删除面单规则（软删）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `PATCH /app-api/v1/label-method-rules/{id}/enabled` — 启用 / 停用面单规则
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**: `enabled*` (`boolean`)
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/v1/label-method-rules/reorder` — 重排优先级（传入全部规则的完整有序 id 列表）
- **Body** (`application/json`, 必填): `string (int64)[]`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/label-method-rules/source-fact-paths` — 某店铺近期订单出现过的渠道原始字段（订单级 sourceFacts 路径），供条件编辑器选字段
- **Query 参数**: `salesChannelId*` (`string (int64)`)
- **Response** (`RespData.data`): `string[]`

#### `GET /app-api/v1/label-method-rules/source-fact-values` — 某店铺近期订单在某个渠道原始字段上出现过的值，供条件编辑器选值
- **Query 参数**: `salesChannelId*` (`string (int64)`)；`path*` (`string`)
- **Response** (`RespData.data`): `string[]`

#### `GET /app-api/v1/label-method-rules/summary` — 规则中心汇总：规则启用情况 + 时间窗内新建履约单按面单方式的分布（days 仅接受 7/30，缺省 7；tz 为账号时区，缺省 UTC）
- **Query 参数**: `days` (`int32`, 默认: `7`)；`tz` (`string`)
- **Response** (`RespData.data`): `LabelMethodRuleSummaryView`

### 面单日志

#### `GET /app-api/v1/label-method-logs` — 分页查询面单日志，求值时刻倒序
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`): 长度: [0, 256]；出库单号、销售订单号或渠道单号，模糊匹配
  - `locationId` (`string (int64)`): 发货仓
  - `ruleId` (`string (int64)`): 命中的规则
  - `matched` (`boolean`): true 只看命中了规则的 / false 只看都不命中的
  - `labelMethod` (`string`): 格式: `WAREHOUSE|CHANNEL|LOGISTICS|MANUAL`；求出的面单方式
  - `triggerType` (`string`): 格式: `CREATE|REASSIGN|RETRY`；求值时机
  - `evaluatedFrom` (`string (date-time)`): 求值时刻下限（含），ISO 时间带偏移量
  - `evaluatedTo` (`string (date-time)`): 求值时刻上限（含），ISO 时间带偏移量
- **Response** (`RespData.data`): `RespPage<LabelMethodLogView>`

#### `GET /app-api/v1/label-method-logs/{id}` — 读取一条面单日志：当时的订单信息与逐条规则的判断过程
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `LabelMethodLogDetailView`

#### `GET /app-api/v1/label-method-logs/rule-options` — 日志里出现过的命中规则，含已删除的规则，供筛选
- **Response** (`RespData.data`): `LabelMethodLogRuleView[]`

### Dispatch 分仓决策记录

#### `GET /app-api/v1/dispatch/decisions` — 分页查询分仓决策记录
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `decision` (`string`)
  - `fulfillmentOrderId` (`string (int64)`)
  - `salesOrderNo` (`string`)
  - `triggerType` (`string`)
  - `hasShortage` (`int32`)
  - `policyId` (`string (int64)`)
- **Response** (`RespData.data`): `RespPage<DispatchDecisionListView>`

#### `GET /app-api/v1/dispatch/decisions/{id}` — 查询分仓决策记录详情（决策过程：每步轨迹 + 候选快照 + 最终方案 + 缺货）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `DispatchDecisionDetailView`

#### `POST /app-api/v1/dispatch/decisions/redispatch/{fulfillmentOrderId}` — 手动重新分仓（对 HELD / PARTIAL 的履约单按剩余可派量重新寻仓落地，返回本轮决策与缺货汇总）
- **Path 参数**: `fulfillmentOrderId*` (`string (int64)`)
- **Response** (`RespData.data`): `ManualRescanResult`

### Dispatch 自动分仓配置

#### `POST /app-api/v1/dispatch/address-probe` — 仓库地址可定位性试算（保存地址后前端调用，返回 LOCATABLE / NOT_LOCATABLE / UNSUPPORTED_COUNTRY / SERVICE_UNAVAILABLE）
- **Body** (`application/json`, 必填): `DispatchAddressProbeRequest`
- **Response** (`RespData.data`): `string`

#### `GET /app-api/v1/dispatch/policies` — 列出当前商户所有分仓策略（含停用）
- **Response** (`RespData.data`): `DispatchPolicyView[]`

#### `POST /app-api/v1/dispatch/policies` — 新建分仓策略
- **Body** (`application/json`, 必填): `DispatchPolicySaveRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `PUT /app-api/v1/dispatch/policies/{id}` — 更新分仓规则组
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `DispatchPolicySaveRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/dispatch/policies/{id}` — 删除分仓规则组（软删）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `PATCH /app-api/v1/dispatch/policies/{id}/enabled` — 启用 / 停用分仓规则组
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**: `enabled*` (`boolean`)
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/v1/dispatch/policies/reorder` — 重排分仓规则组顺序（传入完整有序 id 列表）
- **Body** (`application/json`, 必填): `string (int64)[]`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/dispatch/presets` — 列出系统推荐预设模板
- **Response** (`RespData.data`): `DispatchPresetView[]`

#### `POST /app-api/v1/dispatch/simulate` — 用编辑器当前规则、或一个保存过的规则组，对选中销售订单试跑分仓（不建单、不占库存、不落库）
- **Body** (`application/json`, 必填): `DispatchSimulateRequest`
- **Response** (`RespData.data`): `DispatchSimulationResult[]`

#### `GET /app-api/v1/dispatch/summary` — 规则中心汇总：策略启用数 + 时间窗内决策活动（days 仅接受 7/30，缺省 7；tz 为账号时区，按它切自然日，缺省 UTC）
- **Query 参数**: `days` (`int32`, 默认: `7`)；`tz` (`string`)
- **Response** (`RespData.data`): `DispatchSummaryView`

### FulfillmentRule 履约准入规则

#### `POST /app-api/v1/fulfillment/decision/force-fulfill` — 强制履约：对被搁置(HELD)订单跳过准入规则强制进入履约；给 itemIds 时只强制放行这些行
- **Body** (`application/json`, 必填): `ForceFulfillRequest`
- **Response** (`RespData.data`): `ForceFulfillResponse`

#### `POST /app-api/v1/fulfillment/decision/re-evaluate` — 手动重算指定销售订单的履约决策(同步, ≤50)
- **Body** (`application/json`, 必填): `DecisionReEvaluateRequest`
- **Response** (`RespData.data`): `DecisionReEvaluateResponse`

#### `POST /app-api/v1/fulfillment/decision/re-evaluate-batch` — 批量重算履约决策(异步任务, ≤200)：收单即返任务 id，进度轮询任务查询接口
- **Body** (`application/json`, 必填): `DecisionReEvaluateBatchRequest`
- **Response** (`RespData.data`): `DecisionReEvaluateTaskResponse`

#### `GET /app-api/v1/fulfillment/decision/re-evaluate-batch/{taskId}` — 查询批量重算任务进度
- **Path 参数**: `taskId*` (`string (int64)`)
- **Response** (`RespData.data`): `DecisionReEvaluateTaskResponse`

#### `POST /app-api/v1/fulfillment/decision/revoke-force` — 撤销强制履约：清豁免标记，恢复按规则评估；给 itemIds 时只撤销这些行的强制放行
- **Body** (`application/json`, 必填): `ForceFulfillRequest`
- **Response** (`RespData.data`): `ForceFulfillResponse`

#### `GET /app-api/v1/sales-channels/{channelId}/fulfillment-rules` — 列出销售渠道的履约规则(含未持久化的 BUILTIN 占位项)
- **Path 参数**: `channelId*` (`string (int64)`)
- **Response** (`RespData.data`): `FulfillmentRuleResponse[]`

#### `PUT /app-api/v1/sales-channels/{channelId}/fulfillment-rules/{ruleCode}` — upsert 销售渠道的某条履约规则
- **Path 参数**: `channelId*` (`string (int64)`)；`ruleCode*` (`string`)
- **Body** (`application/json`, 必填): `FulfillmentRuleUpsertRequest`
- **Response** (`RespData.data`): `FulfillmentRuleResponse`

#### `DELETE /app-api/v1/sales-channels/{channelId}/fulfillment-rules/{ruleCode}` — 软删销售渠道的某条履约规则
- **Path 参数**: `channelId*` (`string (int64)`)；`ruleCode*` (`string`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/sales-channels/{channelId}/fulfillment-rules/{ruleCode}/options` — 拉履约规则的下拉候选集（BUILTIN 标签规则取渠道历史标记 / PLUGIN 经通用字典能力转发插件）
- **Path 参数**: `channelId*` (`string (int64)`)；`ruleCode*` (`string`)
- **Response** (`RespData.data`): `RuleOptionItemResponse[]`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `CandidateEvalSnapshot`
候选评估快照（DispatchDecisionSnapshotDO.candidateEval 的元素）
- `locationId` (`string`): 仓 id
- `code` (`string`): 仓 code
- `name` (`string`): 仓名称
- `priority` (`int32`): 寻仓优先级（小优先）
- `distanceMiles` (`number`): 仓 → 收货地距离（英里）；无经纬度为 null
- `inventoryTracked` (`boolean`): 该仓是否上报库存
- `servesDestination` (`boolean`): 该仓服务范围是否覆盖收货地
- `fulfillableEnabled` (`boolean`): 运营是否开启该仓履约
- `lines` (`CandidateLineSnapshot[]`): 该仓在本单各行的库存快照
- `assignedQty` (`number`): 分给该仓的量（OMS 基础单位）；未采用为 0
- `used` (`boolean`): 是否采用该仓
- `reason` (`string`): 未采用原因码；采用时为 null

#### `CandidateLine`
候选仓在某履约行上的数据快照。 `availableQty` 是该仓对该行的可用量，已从仓库基础单位换算到 OMS 基础单位（与 `requiredQty` 同口径；过占仓为负，评分侧口径为账面厚度）；不核库存的步分仓不看此量，只看该仓建不建得出 这一行的出库单（允许欠货，见 CandidateLocation#canTake），评分仍读此量。`warehouseSku` 是该仓对该 masterVariant 的翻译，未配则为 null（该仓发不了此行）。 `omsBaseUomCode` 是 `availableQty` 的 OMS 基础单位编码（决策快照展示用，让运营看出折算后量 的单位）；缺换算配置（可用量已置 0）时为 null。 `diagnostic` 是行级不可发诊断：仓侧**有货**（任一库存口径的换算前原始量 > 0）但缺 「仓库基础单位 → OMS 基础单位」换算行时为 `UOM_MAPPING_MISSING`、换算比率非法（≤0）时为 `UOM_RATE_INVALID`——两种情形可用量都已置 0，靠本字段与真实无库存区分（运营据此判断该补 库存还是补 UOM 映射）；三档库存均无正量时归真实无库存（diagnostic 为 null），补映射无法解决缺货。 危险品资质硬闸命中（本行 SKU 所需分类未被该仓资质覆盖，可用量已置 0）时为 `HAZMAT_NOT_QUALIFIED`。 该仓没有本行的仓库 SKU 翻译（`warehouseSku` 为 null，可用量无从查起、置 0）时为 `LOCATION_SKU_MISSING`——同样要与真实无库存区分：仓里可能堆着货，只是这个商品没在本仓建档， 运营该去补映射而不是补库存。 `requiredHazmatClasses` 是本行 SKU 所需危险品分类集合（UN 9 大类，来自商品主数据）； 空 = 非危险品。分仓引擎按「该仓资质集合是否全覆盖本集合」施加行级硬闸（见 DispatchPipeline）。
- `foLineId` (`string (int64)`): 履约单行 id
- `masterVariantId` (`string (int64)`): 主变体 id
- `warehouseSku` (`string`): 该仓对该主变体的仓库 SKU 翻译；未配置为 null（该仓发不了此行）
- `requiredQty` (`number`): 本行需求量（OMS 基础单位）
- `availableQty` (`number`): 该仓对本行的可用量（已换算到 OMS 基础单位；过占仓为负）
- `warehousePhysicalQty` (`number`): 仓库物理量口径下的可发量（同单位）：可用量摘掉「OMS 派生占用」减项， 语义是允许抢占其他单已占住、但仓库还没真正动过的货。策略步按库存口径 档位降级时改看此量（issue #1726）
- `onHandQty` (`number`): 在仓总量口径下的可发量（同单位）：不摘减任何占用桶，档位瀑布的最末一级
- `omsBaseUomCode` (`string`): availableQty 的 OMS 基础单位编码；缺换算配置时为 null
- `diagnostic` (`string`): 行级不可发诊断码：UOM_MAPPING_MISSING / UOM_RATE_INVALID / HAZMAT_NOT_QUALIFIED / LOCATION_SKU_MISSING；无诊断为 null
- `requiredHazmatClasses` (`string[]`): 本行 SKU 所需危险品分类集合（UN 9 大类）；空列表 = 非危险品
- `bindings` (`DispatchStockBinding[]`)
- `substitutes` (`SubstituteOption[]`): 本仓能给本行用的替代品，按优先级排；没配规则或都不适用时为空。三档可发量已按整数个原商品订单单位 把替代品算进去，单仓计算先用原商品、不够再按顺序用替代品补

#### `CandidateLineSnapshot`
候选仓行级库存快照。 `diagnostic` 为行级不可发诊断（UOM_MAPPING_MISSING / UOM_RATE_INVALID，见 `CandidateLine.diagnostic`）；历史快照无此键，读取时为 null。
- `foLineId` (`string`): 履约单行 id
- `warehouseSku` (`string`): 该仓对该主变体的仓库 SKU 翻译；未配置为 null
- `requiredQty` (`number`): 本行需求量（OMS 基础单位）
- `availableQty` (`number`): 该仓对本行的可用量（OMS 基础单位）
- `effectiveAvailableQty` (`number`): 共享池扣减后的行级有效可用量：同仓库 SKU 多行共享一份库存池时， 本行有效可用 = 池值 − 同 SKU 其他行需求之和；过占仓可为负
- `diagnostic` (`string`): 行级不可发诊断码：UOM_MAPPING_MISSING / UOM_RATE_INVALID / HAZMAT_NOT_QUALIFIED / LOCATION_SKU_MISSING；无诊断为 null
- `warehousePhysicalQty` (`number`): 仓库物理量（OMS 基础单位）；早先的记录没有
- `onHandQty` (`number`): 在仓总量（OMS 基础单位）；早先的记录没有

#### `CandidateSnapshotEntry`
轻量候选快照（DispatchDecisionRecordDO.candidateSnapshot 的元素）
- `locationId` (`string`): 仓 id
- `priority` (`int32`): 寻仓优先级（小优先）
- `distanceMiles` (`number`): 仓 → 收货地距离（英里）；无经纬度为 null
- `availableByLine` (`map<string, number>`): 该仓各行原始可用量，key 为履约行 id，value 为 OMS 基础单位量
- `effectiveAvailableByLine` (`map<string, number>`): 该仓各行共享池扣减后的有效可用量，key 为履约行 id

#### `Condition`
When 命中条件：`field op values`。 `values` 对 `IN/NOT_IN` 是集合，对 `EQ/NE/GT/LT` 取第一个元素。 field 取值如 sku / salesChannel / customer / orderQty / country / province / carrier / orderTag。
- `field` (`string`): 参与判定的字段名，如 sku / salesChannel / customer / orderQty / country / province / carrier / orderTag
- `op` (`string`): 枚举: `EQ | NE | GT | LT | IN | NOT_IN`；比较运算符：IN / NOT_IN / EQ / NE / GT / LT
- `values` (`string[]`): 比较值；IN / NOT_IN 取整个集合，EQ / NE / GT / LT 取第一个元素

#### `DecisionReEvaluateBatchRequest`
批量重算履约决策（异步任务）的请求体。 收单建任务立刻返回任务 id，实际重算由后台逐单执行，进度经任务查询接口轮询。
- `salesOrderIds*` (`string (int64)[]`): 待重算的销售订单 id 列表

#### `DecisionReEvaluateRequest`
手动重算履约决策的请求体。 同步处理，限制单次最多 50 个 SO，超过抛 400。批量异步重算属 v2 范围。
- `salesOrderIds*` (`string (int64)[]`): 待重算的销售订单 id 列表

#### `DecisionReEvaluateResponse`
手动重算响应：返回每个 SO 的最新决策结果。
- `results` (`DecisionReEvaluateResponse.Item[]`): 每个 SO 一条结果

#### `DecisionReEvaluateResponse.Item`
单 SO 重算结果。
- `salesOrderId` (`string (int64)`): 销售订单 id
- `status` (`string`): SKIPPED / READY / HELD
- `failReasonCodes` (`string[]`): HELD 时的拒因码集合；其他状态为空

#### `DecisionReEvaluateTaskResponse`
批量重算任务进度响应（前端轮询用）。
- `taskId` (`string (int64)`): 任务 id（雪花 id，框架全局 Long→String 序列化）
- `status` (`string`): RUNNING / COMPLETED / FAILED
- `total` (`int32`): 订单总数
- `processed` (`int32`): 已处理数
- `entered` (`int32`): 转 READY（进入履约）数
- `held` (`int32`): 仍搁置数
- `failed` (`int32`): 单单异常数

#### `DemandLineSnapshot`
需求行快照
- `foLineId` (`string`): 履约单行 id
- `masterVariantId` (`string`): 主变体 id
- `sku` (`string`): OMS SKU 编码
- `requiredBaseQty` (`number`): 需求量（OMS 基础单位）
- `baseQtyPerSalesUnit` (`int32`): 每销售单位对应的基础单位量（落地换回销售单位与拆量对齐用，缺省 1）
- `productType` (`string`): 商品分类（写入快照备查，分仓引擎不据此特殊处理）
- `salesOrderLineId` (`string`)
- `sourceBundleVariantId` (`string`)
- `bundleSku` (`string`)
- `bundleBaseQtyPerSet` (`int32`)
- `baseUomCode` (`string`)
- `bundleSnapshotValid` (`boolean`)
- `orderUomCode` (`string`): 下单单位（组套组件是配方单位），缺出库单位映射时据此展示缺失单位

#### `DispatchAddressProbeRequest`
仓库地址可定位性试算入参：用户在 OMS 保存仓库地址后，前端调本接口用「该地址 → 同国参考点」 的 1×1 距离调用探测地址能否被距离服务 geocode 成道路距离，当场提示「可定位 / 无法定位」。 只有 country 必填（决定同国参考点）；其余字段允许为空——空地址正是要被裁定为 无法定位的典型形态，不在入参层拦。
- `country*` (`string`): 国家（ISO alpha-2 如 US / CN，兼容少量全称别名），决定试算参考点
- `province` (`string`): 省 / 州
- `city` (`string`): 城市
- `street` (`string`): 街道 / 详细地址
- `postalCode` (`string`): 邮编

#### `DispatchDecisionDetailView`
分仓决策记录详情视图（完整决策过程：每步轨迹 + 候选快照 + 最终方案 + 缺货留账）。
- `id` (`string (int64)`): 决策记录 ID
- `fulfillmentOrderId` (`string (int64)`): 关联履约单 ID
- `salesOrderNo` (`string`): 关联销售订单号
- `externalOrderNo` (`string`): 关联销售订单的渠道外部单号快照，如 Shopify 的 #1001；手动建单 / 回查失败 / 历史记录为空
- `policyId` (`string (int64)`): 命中的分仓规则组 ID
- `presetCode` (`string`): 命中策略套用的预设 code
- `decision` (`string`): 决策结果：DISPATCHED 全分出 / PARTIAL 部分 / HELD 留账
- `hitStepHow` (`string`): 最终命中步的来源类型：EXPLICIT 指定仓 / AUTO 自动择优
- `engineVersion` (`string`): 引擎语义版本，回放时区分版本
- `triggerType` (`string`): 触发类型：INITIAL_DISPATCH / AUTO_RESCAN / MANUAL_RESCAN
- `splitWarehouseCount` (`int32`): 本次拆到几个仓
- `hasShortage` (`int32`): 是否有缺货留账：1 有 / 0 无
- `degraded` (`int32`): 是否发生策略降级：1 是 / 0 否
- `stepTrace` (`StepTrace[]`): 每步尝试轨迹
- `candidateSnapshot` (`CandidateSnapshotEntry[]`): 候选仓 + 各行可用量快照
- `candidateEval` (`CandidateEvalSnapshot[]`): 候选仓评估明细（采用 / 剔除原因 + 距离 + 库存）
- `filteredOut` (`FilteredOutEntry[]`): 被过滤掉的仓 + 过滤原因
- `planLines` (`DispatchPlanLineView[]`): 最终落仓方案行
- `shortages` (`ShortageView[]`): 缺货留账明细
- `candidateUniverse` (`UniverseSnapshot`): 候选宇宙：总数 / 参与数 / 被排除的仓及原因
- `createTime` (`string (date-time)`): 决策产生时间
- `updateTime` (`string (date-time)`): 决策记录最后更新时间（落账回填时刷新）
- `demands` (`DemandLineSnapshot[]`)
- `wholeOrderRescue` (`WholeOrderRescueView`)
- `automationRule` (`string`): 命中的是代码规则组时，规则的名称；不是的为空

#### `DispatchDecisionListView`
- `id` (`string (int64)`): 决策记录 ID
- `fulfillmentOrderId` (`string (int64)`): 关联履约单 ID
- `salesOrderNo` (`string`): 关联销售订单号
- `externalOrderNo` (`string`): 关联销售订单的渠道外部单号快照，如 Shopify 的 #1001；手动建单 / 回查失败 / 历史记录为空
- `policyId` (`string (int64)`): 命中的分仓规则组 ID
- `presetCode` (`string`): 命中策略套用的预设 code
- `decision` (`string`): 决策结果：DISPATCHED 全分出 / PARTIAL 部分 / HELD 留账
- `hitStepHow` (`string`): 最终命中步的来源类型：EXPLICIT 指定仓 / AUTO 自动择优
- `engineVersion` (`string`): 引擎语义版本，回放时区分版本
- `triggerType` (`string`): 触发类型：INITIAL_DISPATCH / AUTO_RESCAN / MANUAL_RESCAN
- `splitWarehouseCount` (`int32`): 本次拆到几个仓
- `hasShortage` (`int32`): 是否有缺货留账：1 有 / 0 无
- `degraded` (`int32`): 是否发生策略降级：1 是 / 0 否
- `createTime` (`string (date-time)`): 决策产生时间

#### `DispatchPlanLine.SubstituteUse`
用了一个替代商品补原商品。
- `ruleId` (`string (int64)`): 替代规则 id
- `variantId` (`string (int64)`): 替代商品 id
- `sku` (`string`): 替代商品 SKU
- `ratio` (`int32`): 1 个原商品订单单位折多少个替代商品单位
- `originalUnits` (`int32`): 补了几个原商品订单单位
- `quantity` (`int32`): 发出的替代商品仓库单位数
- `uomCode` (`string`): 替代商品的仓库单位
- `omsUomCode` (`string`): 规则里替代商品的 OMS 单位，与仓库单位一个顶一个，页面按它显示
- `promiseId` (`string (int64)`): 按哪一份承诺明细发，例 8001；试算按当前规则补的为空

#### `DispatchPlanLineView`
落仓方案行视图：在引擎输出 `DispatchPlanLine` 基础上补 sku（商品标识）， 供前端「最终落仓方案」按仓分组逐行展示「哪个订单行进了哪个仓」。 sku 来源：模拟取本次 demands、决策详情取快照 inputSnapshot.demands，按 foLineId 对齐回填； 老记录无快照或 sku 缺失时为 null，前端回退显示 masterVariantId / foLineId。 拆单时同一 foLineId 可跨多仓，分别成行落在各自仓下。
- `locationId` (`string (int64)`): 落仓 id
- `foLineId` (`string (int64)`): 履约单行 id
- `masterVariantId` (`string (int64)`): 主变体 id（欠货兜底 / untracked 行可能为 null）
- `sku` (`string`): 商品 SKU（缺失时 null）
- `qty` (`number`): 分配量（base UOM）
- `verifyStock` (`boolean`): 分出此行的策略步是否核库存
- `substitutes` (`DispatchPlanLine.SubstituteUse[]`): 本仓这一行用了哪些替代商品；没用替代为空（不输出）

#### `DispatchPolicySaveRequest`
新建 / 更新分仓策略入参（create 与 update 共用）。 update 时 version 回传做乐观锁校验；create 时忽略 version。
- `name*` (`string`): 规则组名称（必填，同商户不重名）
- `displayOrder` (`int32`): 规则组显示顺序（升序；缺省放末尾）
- `groupWhen` (`Condition[]`): 规则组级 When 条件（整单匹配，AND；空 = 全命中兜底组）
- `presetCode` (`string`): 套用的预设 code（自定义策略可空）
- `steps*` (`StrategyStep[]`): 有序策略步链（至少一步）
- `enabled` (`int32`): 是否启用：1 启用 / 0 停用（缺省启用）
- `version` (`int32`): 乐观锁版本（更新时必传）

#### `DispatchPolicyView`
分仓规则组配置项视图（配置页列表 / 编辑回显）。groupWhen 是整单级命中条件， steps 透出引擎 When / 来源 / 软过滤 / 优选 / 拆单结构。
- `id` (`string (int64)`): 规则组 ID
- `name` (`string`): 规则组名称（同商户内不重名）
- `displayOrder` (`int32`): 显示顺序：升序，值越小越先匹配（组间整单互斥首命中按此遍历）
- `groupWhen` (`Condition[]`): 规则组级整单命中条件；空列表表示全命中的兜底组
- `presetCode` (`string`): 套用的预设模板 code；自定义策略为 null
- `steps` (`StrategyStep[]`): 有序策略步骤链（组内瀑布）
- `enabled` (`int32`): 是否启用：1 启用 / 0 停用
- `automationRuleId` (`string (int64)`): 代码规则组对应的自动化规则，命中条件和步骤由代码返回，groupWhen、steps 是空的；页面上配的规则组为空
- `version` (`int32`): 乐观锁版本号
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 最后更新时间

#### `DispatchPresetView`
系统推荐预设模板视图（配置页「套用预设」展示）。
- `code` (`string`): 预设模板 code
- `name` (`string`): 预设模板名称
- `steps` (`StrategyStep[]`): 该预设内置的有序策略步骤链

#### `DispatchSimulateRequest`
分仓模拟入参：选中的销售订单 + 编辑器当前策略步,试跑分仓（不建单、不占库存、不落库）。 steps 与策略保存共用同一套 Jackson 映射（字段类型直接是 domain record `StrategyStep`）, 无需手写转换。salesOrderIds 前端传字符串雪花 id,框架反序列化为 Long。
- `salesOrderIds*` (`string (int64)[]`): 被测销售订单 id（人工多选,至多 20 个一批）
- `steps` (`StrategyStep[]`): 编辑器当前策略步链（至少一步）；传了 policyId 时不用传
- `policyId` (`string (int64)`): 试哪个保存过的规则组，代码规则组只能这样试

#### `DispatchSimulationResult`
单个销售订单的分仓模拟结果（dry-run,不落库）。 字段是 `DispatchDecisionDetailView` 的子集,前端可复用同一套决策详情展示。 `error` 非空表示该订单无法试算（`SO_NOT_FOUND` 订单不存在 / `NO_DISPATCHABLE_LINE` 无可分配行——行未匹配主变体或数量为 0，按明细模拟时是没结束的履约单都已派完 / `UOM_MISSING` 有下单单位但缺换算映射——真实履约会阻断寻仓,模拟不给乐观预览 / `BUNDLE_SNAPSHOT_MISSING` 组套快照不全 / `DISPATCH_BLOCKED` 这张履约单在等取消回执或改单生效，真实分仓现在不会派它（按明细模拟，带履约单） / `DISTANCE_UNAVAILABLE` 策略用到距离，但一个候选仓的距离都没拿到，真实分仓会挂起等重试 / `RULE_SKIPPED` 代码规则组跳过了这张单 / `RULE_FAILED` 代码规则组执行失败，原因见 `errorDetail` / `SIMULATION_FAILED` 试算过程异常）,此时 decision / hitStepHow 为 null、各集合为空。
- `salesOrderId` (`string (int64)`): 销售订单 id
- `salesOrderNo` (`string`): 销售订单号（订单不存在时 null）
- `externalOrderNo` (`string`): 渠道外部单号，如 Shopify 的 #1001（订单不存在或手动建单时 null）
- `decision` (`string`): 模拟决策 DISPATCHED 全分出 / PARTIAL 部分 / HELD 留账（error 非空时 null）
- `hitStepHow` (`string`): 命中步来源类型 EXPLICIT / AUTO（无命中或 error 时 null）
- `stepTrace` (`StepTrace[]`): 每步尝试轨迹
- `candidateEval` (`CandidateEvalSnapshot[]`): 候选仓评估（采用 / 剔除原因 + 距离 + 库存）,与决策记录同形态
- `planLines` (`DispatchPlanLineView[]`): 模拟落仓方案行
- `shortages` (`ShortageView[]`): 模拟缺货留账
- `candidateUniverse` (`UniverseSnapshot`): 候选宇宙（total/participated/excluded[仓+排除原因]）,解释「为什么只有这几个仓参与」
- `error` (`string`): 无法试算的原因码（可试算时 null）
- `demands` (`DemandLineSnapshot[]`): 试算用的需求行
- `inFlightOutboundOrderNos` (`string[]`): 这张单还没走完的出库单号：非空说明它已分过仓，实时库存里含它自己的占用，试算结果偏少。 按明细模拟时恒为空（需求行已扣掉派出去的量，不偏少）
- `promiseMode` (`string`): PROMISE 这张单已确认、有承诺明细，按明细模拟（和真实分仓同口径）/ ORIGINAL_ONLY 没有承诺明细（还没确认， 或承诺上线前确认的老单），只模拟原商品。订单不存在、或还没判断出来就试算出错时记 ORIGINAL_ONLY
- `fulfillmentOrderId` (`string (int64)`): 按明细模拟时这份结果是哪张履约单（没结束的履约单逐张各出一份）；只模拟原商品、或没有能派的履约单时为空
- `fulfillmentOrderNo` (`string`): 同上，履约单号
- `wholeOrderRescue` (`WholeOrderRescueView`)
- `errorDetail` (`string`): `RULE_FAILED` 时是哪条规则、为什么失败；其余为空

#### `DispatchStockBinding`
单个仓库货号的实物池、三档库存和按出库优先级排列的单位。
- `warehouseSku` (`string`)
- `externalItemId` (`string`)
- `omsBasePerWarehouseBase` (`number`)
- `available` (`number`)
- `warehousePhysical` (`number`)
- `onHand` (`number`)
- `units` (`DispatchStockBinding.Unit[]`)

#### `DispatchStockBinding.Unit`
一个仓库单位。字典不接受的单位也保留，用来报「单位不在仓库字典里」。
- `code` (`string`)
- `name` (`string`)
- `omsBaseQuantity` (`number`)
- `inDictionary` (`boolean`)
- `warehouseBaseQuantity` (`number`)
- `omsUomCode` (`string`): 这个仓库单位映射到的 OMS 单位，例 CS

#### `DispatchSummaryView`
规则中心汇总视图：策略启用情况 + 时间窗内决策活动（只读）。
- `policyTotal` (`int32`): 策略总数（含停用）
- `policyEnabled` (`int32`): 启用中的策略数
- `windowDays` (`int32`): 统计时间窗天数（7 或 30）
- `dispatchedCount` (`int64 (number | string)`): 窗口内整单分仓（DISPATCHED）次数
- `partialCount` (`int64 (number | string)`): 窗口内部分分仓（PARTIAL）次数
- `heldCount` (`int64 (number | string)`): 窗口内挂起（HELD）次数
- `dailyActivity` (`DispatchSummaryView.DailyActivity[]`): 按天分桶明细（仅含有活动的日期，前端补零）

#### `DispatchSummaryView.DailyActivity`
单日决策活动（date 为 yyyy-MM-dd）。
- `date` (`string`)
- `dispatched` (`string (int64)`)
- `partial` (`string (int64)`)
- `held` (`string (int64)`)

#### `ExcludedLocation`
未参与候选的仓及排除原因
- `locationId` (`string`): 仓 id
- `code` (`string`): 仓 code
- `name` (`string`): 仓名称
- `reason` (`string`): 未进候选集的排除原因码

#### `FilteredOutEntry`
过滤出局条目（DispatchDecisionRecordDO.filteredOut 的元素）
- `locationId` (`string`): 仓 id
- `code` (`string`): 仓 code
- `reason` (`string`): 被过滤掉的原因码

#### `ForceFulfillRequest`
强制履约 / 撤销强制请求。撤销时 reason 忽略。 给了 itemIds 就是行级强制放行 / 撤销（只动这些行，原因必填）；不给就是整单强制 / 撤销。
- `salesOrderId*` (`string (int64)`)
- `reason` (`string`): 长度: [0, 512]；强制履约原因（整单强制运营可选填、批发单与行级强制必填）；撤销强制时忽略
- `itemIds` (`string (int64)[]`): 行级强制放行 / 撤销的销售订单行 id；为空表示整单

#### `ForceFulfillResponse`
强制履约 / 撤销强制响应。
- `decisionStatus` (`string`): 操作后的决策状态(READY / HELD / NOT_EVALUATED)
- `fulfillmentOrderIds` (`string (int64)[]`): 关联的履约单 id 列表(框架全局 Long→String 序列化防前端精度丢失， 多收货地址订单按地址拆单会有多张)；无则空列表
- `shipToPendingReason` (`string`): 已放行但本次建出的履约单收货地址待修时的原因明文；无则 null

#### `FulfillmentRuleResponse`
销售渠道履约规则响应。 列表接口会返回 BUILTIN 全集(含从未持久化过的规则)：未持久化时 id=null、enabled=false、 params={}。前端用 ruleCode 做行内开关展示，与 BuiltinRuleRegistry 已注册的元数据组合渲染。 BUILTIN 规则：`paramsSchema` / `optionsDictionary` / `pluginCode` 为 null（前端按 ruleCode 走硬编码 5 张卡片）。 PLUGIN 规则：`paramsSchema` 必填、`pluginCode` 必填，前端走 JSONSchema 动态表单。
- `id` (`string (int64)`): 主键(已持久化才有；未持久化为 null)
- `salesChannelId` (`string (int64)`): 关联 channel id
- `ruleSource` (`string`): BUILTIN / PLUGIN
- `ruleCode` (`string`): 规则代码
- `displayName` (`string`): 来自 @FulfillmentRule.displayName 或 manifest.displayName，前端用作卡片标题
- `scope` (`string`): ORDER / LINE
- `enabled` (`boolean`): 是否启用
- `params` (`map<string, object>`): 规则参数(空对象 {} 表示按默认行为评估)
- `displayOrder` (`int32`): 展示顺序
- `paramsSchema` (`map<string, object>`): PLUGIN 规则的完整 JSONSchema Draft 7；BUILTIN 为 null
- `optionsDictionary` (`string`): PLUGIN 规则的候选集字典 type；无候选集为 null（前端只判空决定是否渲染动态下拉）
- `pluginCode` (`string`): PLUGIN 规则归属的插件代码；BUILTIN 为 null

#### `FulfillmentRuleUpsertRequest`
销售渠道履约规则的 upsert 请求体。 `channelId` 与 `ruleCode` 来自路径，不在 body 重传。所有规则 source 默认 BUILTIN(Tier 1 不支持 PLUGIN 源)。 null 语义：`params` = null 视为「保留默认行为」，落库写空 JSON 对象 {}；`enabled` 必填以便明确切换开关状态。
- `enabled*` (`boolean`): 是否启用
- `params` (`map<string, object>`): 规则参数(任意 JSON 对象，由前端按各规则约定填)；null 视为「按默认行为评估」。 例：{"allowedStatuses":["paid","partially_refunded"]}
- `displayOrder` (`int32`): 展示顺序，越小越靠前；null 时使用默认值

#### `LabelConditionCheck`
面单日志里一个条件的判断结果：条件按判断当时原样记下，再标出满足与否。
- `field` (`string`): 条件字段，同 `LabelRuleCondition#field()`，例：SHIP_TO_COUNTRY
- `op` (`string`): 运算符，例：EQ
- `values` (`string[]`): 比较值，例：["US"]
- `currency` (`string`): 订单金额条件的币种，例：USD；其余字段为空
- `unit` (`string`): 包裹重量条件的单位，例：LB；其余字段为空
- `matched` (`boolean`): 是否满足；所在规则未参与判断（前面已有规则命中）时为空

#### `LabelMethodLogDetailView`
面单日志详情：列表行之外，再给出判断过程。
- `summary` (`LabelMethodLogView`): 列表行同款摘要
- `labelParams` (`OutboundLabelPlan.Params`): 命中规则的面单参数快照，都不命中或规则不带参数为空
- `facts` (`LabelRuleFacts`): 参与判断的订单信息快照
- `ruleChecks` (`LabelRuleCheck[]`): 启用规则逐条的判断结果，按优先级
- `previousPlan` (`OutboundLabelPlan`): 重新匹配前出库单上的面单方式；仅 RETRY 有值

#### `LabelMethodLogRuleView`
面单日志「命中规则」筛选项：日志里出现过的规则，含已删除的，名称取最近一次日志里的。
- `id` (`string (int64)`)
- `name` (`string`)

#### `LabelMethodLogView`
- `id` (`string (int64)`): 日志主键
- `triggerType` (`string`): 求值时机：CREATE 分仓建出库单 / REASSIGN 换仓建新出库单 / RETRY 重试时重新匹配
- `outboundOrderId` (`string (int64)`): 出库单主键
- `outboundOrderNo` (`string`): 出库单号快照
- `salesOrderId` (`string (int64)`): 来源销售订单主键，非销售出库为空
- `salesOrderNo` (`string`): 来源销售订单号快照
- `externalCode` (`string`): 来源销售订单的渠道单号快照
- `locationId` (`string (int64)`): 发货仓
- `labelMethod` (`string`): 求出的面单方式：WAREHOUSE / CHANNEL / LOGISTICS / MANUAL
- `ruleId` (`string (int64)`): 命中的规则，都不命中为空
- `ruleName` (`string`): 命中规则的名称快照
- `planChanged` (`boolean`): 重新匹配后是否有变并已写回出库单；仅 RETRY 有值
- `operator` (`string`): 操作人标识：用户 id，后台任务为 system
- `operatorName` (`string`): 操作人显示名，查不到为空
- `operatorEmail` (`string`): 操作人邮箱，查不到为空
- `evaluatedAt` (`string (date-time)`): 求值时刻（UTC）

#### `LabelMethodRuleSaveRequest`
保存面单规则请求（新建 / 更新共用）。
- `name*` (`string`): 长度: [0, 128]；规则名称，同一商户内唯一
- `applyWhen` (`LabelRuleCondition[]`): 条件数组（field / op / values，订单金额另带 currency，包裹重量另带 unit），全部满足才命中；空表示全部订单。field：SALES_CHANNEL / CHANNEL_TYPE / ORDER_TAG / SHIP_TO_COUNTRY / SHIP_TO_STATE / SHIP_TO_POSTAL_CODE / ORDER_AMOUNT / SHIP_METHOD / CHANNEL_SHIP_METHOD / CARRIER / BUYER_DELIVERY_SERVICE / LOCATION / PACKAGE_WEIGHT，或以 source. 开头的渠道原始字段；op：EQ / NE / IN / NOT_IN / CONTAINS / STARTS_WITH（只用于收货邮编）/ IS_NULL / IS_NOT_NULL / GTE / LTE（后两种只用于订单金额与包裹重量）
- `labelMethod*` (`string`): 面单方式：WAREHOUSE 仓库出面单 / CHANNEL 渠道面单 / LOGISTICS OMS 物流购买 / MANUAL 手动
- `labelParams` (`OutboundLabelPlan.Params`): 面单参数（仓库出面单不填）：默认箱长宽高 + 尺寸单位 IN / CM、空箱重量 + 重量单位 LB / OZ / KG / G 成组填写或都不填；渠道面单可指定渠道侧承运商与服务（成对）；OMS 物流购买填 logistics（过滤：发货账户、OMS 承运商、运输档位、跟随买家所选档位；排序 sort：PRICE / TRANSIT_TIME；签收要求；价格上限与币种）；渠道面单与 OMS 物流购买可填 onFailure：MANUAL 转人工 / WAREHOUSE 交给仓库出面单
- `enabled` (`boolean`): 是否启用，缺省 true
- `version` (`int32`): 期望版本号（更新必填，取自查询返回的 version）；与库中不一致说明规则已被他人改过，返回 409

#### `LabelMethodRuleSummaryView`
规则中心「面单规则」卡片：规则启用情况，以及时间窗内新建出库单按面单方式的分布。
- `ruleCount` (`int32`): 规则总数（含停用）
- `enabledCount` (`int32`): 启用的规则数
- `days` (`int32`): 统计时间窗天数（7 / 30）
- `warehouseCount` (`int64 (number | string)`): 时间窗内面单方式为仓库出面单的出库单数
- `channelCount` (`int64 (number | string)`): 时间窗内面单方式为渠道面单的出库单数
- `logisticsCount` (`int64 (number | string)`): 时间窗内面单方式为 OMS 物流购买的出库单数
- `manualCount` (`int64 (number | string)`): 时间窗内面单方式为手动的出库单数

#### `LabelMethodRuleView`
面单规则列表项。
- `id` (`string (int64)`): 规则 id
- `name` (`string`): 规则名称
- `displayOrder` (`int32`): 优先级，升序
- `enabled` (`boolean`): 是否启用
- `applyWhen` (`LabelRuleCondition[]`): 条件数组
- `labelMethod` (`string`): 面单方式：WAREHOUSE / CHANNEL / LOGISTICS / MANUAL；代码规则为空
- `labelParams` (`OutboundLabelPlan.Params`): 面单参数，仓库出面单为空
- `automationRuleId` (`string (int64)`): 代码规则对应的自动化规则，命不命中、面单方式和参数由代码返回，applyWhen、labelMethod、labelParams 是空的；页面上配的规则为空
- `version` (`int32`): 乐观锁版本号，更新时带回

#### `LabelRuleCheck`
面单日志里一条启用规则的判断结果。规则内容按判断当时记下，之后改规则、删规则都不影响。
- `ruleId` (`string (int64)`): 规则主键
- `ruleName` (`string`): 规则名称，例：Shopify 小包自动买
- `position` (`int32`): 判断当时这条规则在规则页上的序号，从 1 起，停用的规则也占位，例：2
- `automationRuleId` (`string (int64)`): 代码规则对应的自动化规则；页面上配的规则为空
- `labelMethod` (`string`): 这条规则定的面单方式：WAREHOUSE 仓库出面单 / CHANNEL 渠道面单 / LOGISTICS OMS 物流购买 / MANUAL 手动；代码规则命中时是代码返回的，没命中、未参与时为空
- `outcome` (`string`): 判断结果：`LabelRuleCheckOutcomeEnum` 的取值，MATCHED 命中 / NOT_MATCHED 未命中 / SKIPPED 前面已命中、未参与
- `conditions` (`LabelConditionCheck[]`): 各条件的判断结果，顺序同规则；为空列表表示这条规则不设条件、全部订单都命中，或者是由代码判断的代码规则

#### `LabelRuleCondition`
条件数组（field / op / values，订单金额另带 currency，包裹重量另带 unit），全部满足才命中；空表示全部订单。field：SALES_CHANNEL / CHANNEL_TYPE / ORDER_TAG / SHIP_TO_COUNTRY / SHIP_TO_STATE / SHIP_TO_POSTAL_CODE / ORDER_AMOUNT / SHIP_METHOD / CHANNEL_SHIP_METHOD / CARRIER / BUYER_DELIVERY_SERVICE / LOCATION / PACKAGE_WEIGHT，或以 source. 开头的渠道原始字段；op：EQ / NE / IN / NOT_IN / CONTAINS / STARTS_WITH（只用于收货邮编）/ IS_NULL / IS_NOT_NULL / GTE / LTE（后两种只用于订单金额与包裹重量）
- `field` (`string`): 字段：`LabelRuleFieldEnum` 的取值，或以 `source.` 开头的渠道原始字段
- `op` (`string`): 运算符：`LabelRuleOpEnum` 的取值
- `values` (`string[]`): 比较值；等于 / 不等于通常只有一个，属于 / 不属于 / 开头是是列表，为空 / 不为空忽略。 店铺填销售渠道 id，承运商填 OMS 承运商 id，发货仓填仓库 id，买家所选档位填 OMS 运输档位 id， 订单金额与包裹重量填一个数字
- `currency` (`string`): 订单金额条件的币种（ISO 4217，如 USD），其余字段不填
- `unit` (`string`): 包裹重量条件的重量单位：LB / OZ / KG / G，其余字段不填

#### `LabelRuleFacts`
面单规则求值用到的订单事实，分仓建出库单时从销售订单、履约单收货地址与这张出库单的货品组装。
- `salesChannelId` (`string (int64)`): 销售渠道 id
- `channelType` (`string`): 销售渠道所属插件编码，如 shopify；手工渠道为空
- `orderTags` (`string[]`): 订单标签
- `shipToCountryCode` (`string`): 收货国家代码
- `shipToStateCode` (`string`): 收货州省，出库单上的 ISO 3166-2 编码，如 US-HI
- `shipToPostalCode` (`string`): 收货邮编
- `orderAmount` (`number`): 订单总额
- `currency` (`string`): 订单币种
- `shipMethod` (`string`): OMS 运输方式
- `channelShipMethod` (`string`): 渠道原始运输方式
- `carrierId` (`string (int64)`): OMS 承运商 id
- `buyerDeliveryServiceId` (`string (int64)`): 买家所选配送方式归一后的 OMS 运输档位 id，没归到档位为空
- `locationId` (`string (int64)`): 出库单分到的仓库 id
- `packageWeightGrams` (`number`): 这张出库单货品按主数据算出的重量（克，不含空箱）；有商品缺重量时为空
- `sourceFacts` (`map<string, object>`): 订单级渠道原始字段，键如 `source.shopify.order.source_name`

#### `ManualRescanResult`
手动重新分仓的执行结果（Controller 直接返回，前端据此区分提示）。 decision 本身即区分有无进展：HELD 表示本轮一行未落地（PARTIAL / DISPATCHED 必然有落地或异常已清）。缺货归因返回原因码 + 行数的结构化明细而非后端拼好的明文， 由前端按当前界面语言渲染，避免英文界面混入中文。
- `decision` (`string`): 本轮决策（DISPATCHED / PARTIAL / HELD）；null 表示本次未执行分仓 （履约单不存在 / 主状态不可寻仓 / 无剩余可派量且无异常旗）
- `shortages` (`ManualRescanResult.Item[]`): 缺货明细（按原因去重行数，保持决策记录行序；无缺货为空列表）

#### `ManualRescanResult.Item`
单个缺货原因的归因条目。
- `reason` (`string`): 缺货原因码（ShortageReasonEnum 名，如 NO_STOCK_IN_ELIGIBLE，前端按语言映射文案）
- `lines` (`string (int64)`): 该原因涉及的去重行数
- `uomCodes` (`string[]`): 该原因涉及的缺失单位码（仅 OUTBOUND_UOM_MAPPING_MISSING 填充，其余为空列表）

#### `OutboundLabelPlan`
出库单的面单方式快照：分仓建出库单时按面单规则求出，之后改规则不影响已建的单。
- `method` (`string`): 枚举: `WAREHOUSE | CHANNEL | LOGISTICS | MANUAL`；面单方式；没经面单规则求值的单按仓库出面单
- `ruleId` (`string (int64)`): 命中的面单规则，没有命中为空
- `ruleName` (`string`): 命中规则的名称快照，没有命中为空
- `params` (`OutboundLabelPlan.Params`): 命中规则的面单参数快照；仓库出面单为空

#### `OutboundLabelPlan.Logistics`
OMS 物流购买的选价设置：过滤条件可叠加、同时满足，排序只有一个。
- `shippingAccountIds` (`string (int64)[]`): 只在这些发货账户（shipping_account.id）里挑，空表示不限
- `carrierIds` (`string (int64)[]`): 只挑这些 OMS 承运商（carrier.id）的服务，空表示不限
- `deliveryServiceIds` (`string (int64)[]`): 只挑归到这些 OMS 运输档位（delivery_service.id）的服务，空表示不限
- `followBuyerDeliveryService` (`boolean`): 只挑归到买家所选档位的服务；买家所选的配送方式没归到 OMS 档位时转人工
- `sort` (`string`): 排序：PRICE 价格优先（同价取预计天数少的）/ TRANSIT_TIME 时效优先 （同天数取金额低的，没返回天数的报价不参与）
- `signatureType` (`string`): 签收要求：NONE 无需签名 / SIGNATURE 签名 / ADULT_SIGNATURE 成人签名，空表示不提要求
- `maxAmount` (`number`): 价格上限，空表示不限；选出的报价超过上限不买，按失败处理
- `maxAmountCurrency` (`string`): 价格上限的币种（ISO 4217），与上限成对；报价币种不同按超限处理 三个 id 列表一律按字符串序列化：内置承运商与运输档位是手工排的小号，框架只把超过 JS 安全整数的 Long 转成字符串，小号会成为数字，前端按字符串比对就认不出来。读回时数字与字符串都认。

#### `OutboundLabelPlan.Params`
面单参数（仓库出面单不填）：默认箱长宽高 + 尺寸单位 IN / CM、空箱重量 + 重量单位 LB / OZ / KG / G 成组填写或都不填；渠道面单可指定渠道侧承运商与服务（成对）；OMS 物流购买填 logistics（过滤：发货账户、OMS 承运商、运输档位、跟随买家所选档位；排序 sort：PRICE / TRANSIT_TIME；签收要求；价格上限与币种）；渠道面单与 OMS 物流购买可填 onFailure：MANUAL 转人工 / WAREHOUSE 交给仓库出面单
- `boxLength` (`number`): 默认箱长，例 12
- `boxWidth` (`number`): 默认箱宽，例 8
- `boxHeight` (`number`): 默认箱高，例 4
- `dimensionUnit` (`string`): 尺寸单位：IN / CM
- `boxWeight` (`number`): 空箱重量，例 0.3
- `weightUnit` (`string`): 重量单位：LB / OZ / KG / G
- `carrierCode` (`string`): 渠道面单指定承运商（渠道侧代码），例 usps
- `serviceCode` (`string`): 渠道面单指定服务（渠道侧代码），例 GroundAdvantage
- `logistics` (`OutboundLabelPlan.Logistics`): OMS 物流购买的选价设置，仅 OMS 物流购买填写
- `onFailure` (`string`): 自动获取没成时怎么办：MANUAL 转人工（挂获取面单失败，等人处理）/ WAREHOUSE 交给仓库出面单； 仅渠道面单与 OMS 物流购买填写，空按转人工

#### `ParticipatedLocation`
参与候选评估的仓（与 `ExcludedLocation` 互为补集，两者并集 = 商户名下全部仓）。 没有 reason 字段——进了候选集就是因为过了准入底线，没有可归的「原因」。
- `locationId` (`string`): 仓 id
- `code` (`string`): 仓 code
- `name` (`string`): 仓名称

#### `PlanTrace`
方案轨迹：方案评估的可解释性快照，挂在 StepTrace 供前端展示「共评估了多少方案、前 N 名对比」。
- `locationIds` (`string (int64)[]`): 方案内的仓 id 列表
- `warehouseCount` (`int32`): 仓数
- `feasible` (`boolean`): 是否能整单凑齐
- `totalDistanceMiles` (`number`): 各仓距离之和
- `planScore` (`number`): 综合评分
- `isWinner` (`boolean`): 是否为最终选中方案

#### `RuleOptionItemResponse`
履约规则候选集中的单项响应（PLUGIN 规则下拉候选）。
- `value` (`string`): 下拉项 value
- `label` (`string`): 下拉项展示标签

#### `ScoringFactor`
评分因子：因子 + 权重。方向由 `SortFactorEnum#lowerIsBetter()` 内置，无需外部指定。
- `factor` (`string`): 枚举: `DISTANCE | LOCATION_PRIORITY | STOCK_COVERAGE | STOCK_LEVEL | SPLIT_COUNT | TOTAL_DISTANCE`；评分因子（DISTANCE / LOCATION_PRIORITY / STOCK_COVERAGE / SPLIT_COUNT / TOTAL_DISTANCE）
- `weight` (`number`): 权重值（0-100），引擎按总和自动归一

#### `ShortageView`
缺货留账视图：在引擎输出 `Shortage` 基础上补 sku（商品标识）与下单单位， 供前端按商品行展示「这一行缺多少、为什么」。 sku 与下单单位来源与 `DispatchPlanLineView` 同一套机制：模拟取本次 demands、决策详情取快照 inputSnapshot.demands，按 foLineId 对齐回填；老记录无快照或缺失时为 null， 前端回退显示 masterVariantId / foLineId，不带单位后缀。
- `foLineId` (`string (int64)`): 履约单行 id
- `masterVariantId` (`string (int64)`): 主变体 id
- `sku` (`string`): 商品 SKU（缺失时 null）
- `shortQty` (`number`): 缺口量（OMS 基础单位）
- `reason` (`string`): 缺货原因码
- `orderUomCode` (`string`): 行下单单位（老记录或缺失时 null）

#### `StepCandidate`
单步候选仓评估（可解释性）：本步实际参与择优的某个候选仓 + 它在本步的排序结果。 挂在 `StepTrace#candidates()` 下,逐步独立——同一仓可能在不同步以不同剩余需求、 不同排序键被评估。决策记录为 append-only 审计表,历史行的 JSONB 形态不回写,故容忍未知字段。
- `locationId` (`string (int64)`): 仓 id
- `code` (`string`): 仓 code
- `name` (`string`): 仓名称
- `priority` (`int32`): 寻仓优先级(小优先;null 视为缺省 100)
- `distanceMiles` (`number`): 仓 → 收货地距离(英里);无经纬度为 null
- `inventoryTracked` (`boolean`): 是否上报库存
- `servesDestination` (`boolean`): 服务范围是否覆盖收货地
- `fulfillableEnabled` (`boolean`): 运营是否开启该仓履约
- `lines` (`CandidateLine[]`): 该仓在本单各行的快照(可用/需求/warehouseSku)
- `assignedQty` (`number`): 本步分给该仓的量(base);未采用为 0
- `assignedByLine` (`map<string, number>`): 本步该仓分给各行的量(key 为履约行 id 字符串,value 为 OMS 基础单位量); 未采用为空 Map。`assignedQty` 是它的合计——一步内多行落多仓时, 仓级合计与行级分出量都无法互推,故两者并存:展示侧据此回答「这一行的这几件 是哪个仓在哪一步发的」
- `used` (`boolean`): 本步是否采用该仓(assignedQty > 0)
- `rank` (`int32`): 本步排序名次(1 起,按本步排序键链;并列同名次)
- `weightedScore` (`number`): 加权综合分(仅本步排序键含 WEIGHTED_SCORE 时有值,否则 null)
- `decisiveFactor` (`string`): 仅 winner 携带:决胜因子码 WEIGHTED / PRIORITY / NEAREST / STOCK / ONLY_CANDIDATE / TIE;其余候选为 null
- `reason` (`string`): 仓级未采用原因码 NO_STOCK / NOT_SELECTED / SPLIT_LIMIT_EXCLUDED(有货但因 累计拆仓额度被排除) / 行级诊断码(UOM_MAPPING_MISSING / UOM_RATE_INVALID / HAZMAT_NOT_QUALIFIED / LOCATION_SKU_MISSING,透出后与真实无库存区分);本仓一行都接不了、 或本步要求整单同仓而本仓缺某一行时,取接不了那一行的原因;采用时 null
- `planRank` (`int32`): 该仓在最终选中方案内的次序(1 起);不在选中方案内为 null
- `planScore` (`number`): 最终选中方案的综合评分;不在选中方案内为 null
- `effectiveAvailableByLine` (`map<string, number>`): 该仓各行的有效可用量(key 为履约行 id 字符串,value 为 OMS 基础单位量)
- `reasonByLine` (`map<string, string>`): 该仓逐行的未采用原因码(key 为履约行 id 字符串),取值同 `reason`,另有 OTHER_ITEMS_UNAVAILABLE(本步要求整单同仓,本仓接得了这一行、接不了本单别的行); 本步分给该仓的行不写,已采用的仓只写接不了的行。缺省(历史行)为 null

#### `StepTrace`
单个 step 的尝试轨迹（决策记录 + 可解释性）。 决策记录为 append-only 审计表，历史行的 JSONB 形态不回写。来源类型字段早期叫 `how`，重构为 `source` 后旧行仍带 `how`，故容忍未知字段以保证历史回放可读 （旧行 `source` 反序列化为 null，展示侧以 whenDesc / result 为准）。可解释性字段 （enteredByLine / remainingByLine / candidateCount / degradeReason / candidates）在历史行中可能缺失 → 反序列化为 null / 0 / 空，前端按「缺则不显」降级。
- `order` (`int32`): 步序
- `source` (`string`): 枚举: `EXPLICIT | AUTO`；候选来源类型 EXPLICIT / AUTO
- `whenDesc` (`string`): 命中条件文字描述（Any / sku∈(...) 等）。英文内部串，仅供历史记录回放兜底， 展示侧优先用结构化的 `when` 自行组词
- `when` (`Condition[]`): 命中条件结构化快照；空列表 = 无条件（命中任意剩余行）。 历史行没有这个键，反序列化为 null，展示侧据此回落 whenDesc
- `result` (`string`): 结果：SKIP_NO_MATCH 未命中 / DISPATCHED 分出 / DEGRADED 部分降级 / NO_CANDIDATE 无候选
- `dispatchedByLine` (`map<string, number>`): 本步各行分出量（foLineId → base 量）
- `enteredByLine` (`map<string, number>`): 本步进入前各行剩余量（foLineId → base 量）
- `remainingByLine` (`map<string, number>`): 本步处理后各行剩余量（foLineId → base 量）
- `candidateCount` (`int32`): 本步实际参与择优的候选仓数（source + 软过滤后的子集大小）
- `degradeReason` (`string`): 降级原因码：SKIP_NO_MATCH / NO_CANDIDATE / INSUFFICIENT_STOCK（有仓建了档、货不够）/ WHOLE_ORDER_UNMET（要求整单同仓、没有一个仓凑得齐）/ LINES_UNASSIGNED（没有仓接得了、 被拆仓额度挡住等非库存缺口）/ ON_PARTIAL_ACCEPT / ON_PARTIAL_HOLD_ALL；本步全分出（DISPATCHED）时 null
- `candidates` (`StepCandidate[]`): 本步候选仓评估（逐仓排序结果 + 决胜因子，可解释性）；非择优步为空
- `plansEvaluated` (`int32`): 本步评估的方案总数（全量方案评分路径有值，其余为 null；历史行反序列化为 null）
- `topPlans` (`PlanTrace[]`): 本步评分前 N 名方案轨迹（可解释性：共评估了多少方案、前 N 名对比）；历史行反序列化为 null
- `scoringMode` (`string`): 枚举: `RANK | SCORE`；本步实际生效的评分模式（RANK 按因子顺序逐级比较 / SCORE 加权打分）。 只有真正做过择优的步才有值——未命中条件、无候选的步没排过序，写 null 避免读者 误以为排过。展示侧据此决定候选对比表出「名次」还是「加权分」列
- `scoringFactors` (`ScoringFactor[]`): 本步的评分因子与权重快照；null = 本步没有因子（如订单指定仓的隐式步， 引擎走兜底排序键：优先级 → 距离）
- `inventoryScope` (`string`): 枚举: `AVAILABLE | WAREHOUSE | ON_HAND | NONE`；本步实际生效的库存口径档位（AVAILABLE 可用量 / WAREHOUSE 仓库物理量 / ON_HAND 在仓总量 / NONE 不核）。多步瀑布逐级放宽口径时，看轨迹的人要能 一眼看出「这一步是拿哪个量判的」，否则同一个仓在相邻两步一个判无货一个 判有货，读起来像自相矛盾。历史记录缺该键为 null，展示侧按缺则降级处理
- `matchedSkuByLine` (`map<string, string>`): 组套整组命中本步时，满足正向 SKU 条件的是哪个 SKU（foLineId → 母 SKU 或组件 SKU， 多个用逗号连接）。只记组套组件行；普通行、无 SKU 条件的步不记。历史记录缺该键为 null

#### `StrategyStep`
策略步：策略瀑布的一环，本质是一条声明式「选仓查询」。 统一骨架 `When → 来源 → 软过滤 → 优选 → 拆单 → Else`。
- `order` (`int32`): 执行顺序（升序）
- `when` (`Condition[]`): 命中条件（List 内 AND；空 / null = Any 任何剩余）
- `source` (`string`): 枚举: `EXPLICIT | AUTO`；候选来源 EXPLICIT 指定一组仓｜AUTO 全部可履约仓
- `sourceLocationIds` (`string (int64)[]`): EXPLICIT 来源的目标仓 location id 列表（1..N；AUTO 时为 null / 空）
- `onPartial` (`string`): 枚举: `DEGRADE | ACCEPT | HOLD_ALL`；分不全时降级还是接受
- `verifyStock` (`boolean`): 【历史字段，读取用 `#effectiveInventoryScope()`，新写入统一走 inventoryScope】是否校验库存（false = 允许欠货 / 缺货强发，库存可负）
- `inventoryScope` (`string`): 枚举: `AVAILABLE | WAREHOUSE | ON_HAND | NONE`；库存口径档位（null 兜底见 `#effectiveInventoryScope()`， 兼容历史只有 verifyStock 布尔值的 JSONB）
- `filters` (`string[]`): 本步采纳的软过滤维度（SERVICE_ZONE 服务范围 / FULFILLABLE 可履约开关）； 空 = 不采纳任何软约束（EXPLICIT 据此实现「越区 / 无视运营关闭强发」）
- `scoringMode` (`string`): 枚举: `RANK | SCORE`；评分模式：RANK 字典序（按因子顺序逐个比较）/ SCORE 加权打分（min-max 归一 + 加权求和）； null 视为 SCORE（兼容历史 JSONB）
- `scoringFactors` (`ScoringFactor[]`): 评分因子列表（扁平，每个因子自带权重，方向由因子内置）
- `allowSplit` (`boolean`): 是否允许跨仓拆量
- `maxSplitWarehouses` (`int32`): 最多拆几个仓
- `inListedOrder` (`boolean`): EXPLICIT 来源按 sourceLocationIds 的先后当仓库优先级，不看仓库自己的；页面上配的步骤没有这一项

#### `SubstituteOption`
某个仓里一条订单行能用的一个替代品：1 个原商品订单单位 = `ratio` 个替代商品单位，从 `binding` 的实物池按 `unit`（规则里替代商品单位对应的仓库出库单位）出货。列表顺序就是替代优先级。
- `ruleId` (`string (int64)`): 替代规则 id
- `variantId` (`string (int64)`): 替代商品 id
- `sku` (`string`): 替代商品 SKU
- `ratio` (`int32`): 1 个原商品订单单位折多少个替代商品单位
- `originalBaseQty` (`int32`): 1 个原商品订单单位是多少原商品基准量（替代子行的 baseQty 按原商品记）
- `binding` (`DispatchStockBinding`): 替代商品在该仓的货号与三档库存（仓库基准量）
- `unit` (`DispatchStockBinding.Unit`): 出库单位，已确认在仓库字典里且知道折多少仓库基准量
- `omsUomCode` (`string`): 规则里替代商品的 OMS 单位，例 EA；与 `unit` 一个顶一个，页面按它显示
- `rulePriority` (`int32`): 替代规则的优先级，小的先用，例 0
- `promiseId` (`string (int64)`): 按哪一份承诺明细发（真实分仓的替代品只来自明细），例 8001；试算按当前规则配的为空

#### `UniverseSnapshot`
候选宇宙快照：全部仓 vs 实际进候选的仓
- `total` (`int32`): 商户名下仓总数
- `participated` (`int32`): 实际进入候选集参与评估的仓数
- `excluded` (`ExcludedLocation[]`): 未参与候选的仓及各自排除原因
- `participants` (`ParticipatedLocation[]`): 实际进入候选集参与评估的仓清单；条数恒等于 `participated`。 历史行只存了数字没存清单，反序列化为 null → 展示侧只报数不列名

#### `WholeOrderRescueView`
整单同仓替代救援展示视图（分仓决策详情与分仓模拟预览共用）。
- `locationId` (`string (int64)`): 胜出仓库 id
- `locationCode` (`string`): 胜出仓库编码
- `locationName` (`string`): 胜出仓库名称
- `promiseRevision` (`int32`): 真实分仓救援写出的承诺修订号；模拟预览时不改承诺，为 null
- `preview` (`boolean`): 是否为分仓模拟预览（true = 会改用替代品；false = 已改用替代品）
