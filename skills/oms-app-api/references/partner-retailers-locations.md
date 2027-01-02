# 零售商、货主与仓库地点

> 涵盖：零售商主数据/内置清单/映射/SKU 映射/货主规则、货主主数据与映射、仓库与地点管理。共 **50** 个端点、**44** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **Location 仓库管理**（10）
  - `GET /app-api/v1/locations` — 分页查询 Location
  - `POST /app-api/v1/locations` — 创建 Location
  - `GET /app-api/v1/locations/{id}` — 获取 Location 详情
  - `PUT /app-api/v1/locations/{id}` — 更新 Location
  - `DELETE /app-api/v1/locations/{id}` — 删除 Location
  - `POST /app-api/v1/locations/{id}/plugin-sync/refresh` — 立即刷新：实时拉取插件侧该仓最新信息并整组覆盖落库
  - `PATCH /app-api/v1/locations/{id}/routing` — OMS 端更新 Location 寻仓/路由属性
  - `PATCH /app-api/v1/locations/{id}/switches` — OMS 端更新 Location 开关
  - `PUT /app-api/v1/locations/{id}/tags` — 更新 Location 标签
  - `GET /app-api/v1/locations/fulfillment-eligible` — 列出当前商户能创建出库单的仓库
- **Owner 货主映射（商户端）**（5）
  - `GET /app-api/v1/owner-mappings/external-titles` — 拉仓库侧 title 候选（仓库插件清单，fail-soft）
  - `PUT /app-api/v1/owner-mappings/location-values` — 映射格 upsert（一格一值，已有则覆盖；同仓 title 唯一归属）
  - `DELETE /app-api/v1/owner-mappings/location-values/{id}` — 清空映射格
  - `GET /app-api/v1/owner-mappings/matrix` — 读某货主在各仓库的手工映射格
  - `GET /app-api/v1/owner-mappings/targets` — 可配映射的仓库（绑插件仓库）
- **Owner 货主主数据**（6）
  - `GET /app-api/v1/owners` — 货主分页列表
  - `POST /app-api/v1/owners` — 创建货主
  - `GET /app-api/v1/owners/{id}` — 货主详情
  - `PUT /app-api/v1/owners/{id}` — 更新货主
  - `DELETE /app-api/v1/owners/{id}` — 删除货主（被映射格引用时拒删，推荐用停用替代）
  - `GET /app-api/v1/owners/active` — 列出启用货主，供单据货主选择器等下拉选择
- **Retailer 零售商 SKU 映射（商户端）**（7）
  - `GET /app-api/v1/retailers/{retailerId}/sku-mappings` — SKU 映射分页列表
  - `POST /app-api/v1/retailers/{retailerId}/sku-mappings` — 新建 SKU 映射
  - `PUT /app-api/v1/retailers/{retailerId}/sku-mappings/{id}` — 修改 SKU 映射
  - `DELETE /app-api/v1/retailers/{retailerId}/sku-mappings/{id}` — 删除 SKU 映射
  - `POST /app-api/v1/retailers/{retailerId}/sku-mappings/excel-import` — Excel 导入执行
  - `POST /app-api/v1/retailers/{retailerId}/sku-mappings/excel-import/preview` — Excel 导入预览
  - `GET /app-api/v1/retailers/{retailerId}/sku-mappings/excel-import/template` — 下载 Excel 导入模板
- **Retailer 零售商货主规则（商户端）**（5）
  - `GET /app-api/v1/retailer-owner-rules` — 查引用了某个货主的规则
  - `GET /app-api/v1/retailers/{retailerId}/owner-rules` — 货主规则列表
  - `POST /app-api/v1/retailers/{retailerId}/owner-rules` — 新建货主规则
  - `PUT /app-api/v1/retailers/{retailerId}/owner-rules/{ruleId}` — 修改货主规则
  - `DELETE /app-api/v1/retailers/{retailerId}/owner-rules/{ruleId}` — 删除货主规则
- **Retailer 零售商映射（商户端）**（5）
  - `GET /app-api/v1/retailer-mappings/external-retailers` — 拉仓库侧零售商候选（仓库插件清单，fail-soft）
  - `PUT /app-api/v1/retailer-mappings/location-values` — 仓库列格 upsert（一格一值，已有则覆盖）
  - `DELETE /app-api/v1/retailer-mappings/location-values/{id}` — 清空仓库列格
  - `GET /app-api/v1/retailer-mappings/matrix` — 读某零售商在各仓库的手工映射格
  - `GET /app-api/v1/retailer-mappings/targets` — 可配映射的仓库（绑插件仓库）
- **Retailer 零售商主数据**（11）
  - `GET /app-api/v1/retailers` — 零售商分页列表
  - `POST /app-api/v1/retailers` — 创建零售商（全量：贸易伙伴配置一并落库）
  - `GET /app-api/v1/retailers/{id}` — 零售商详情
  - `PUT /app-api/v1/retailers/{id}` — 更新零售商（全量替换：请求未带的贸易伙伴配置列会被清空）
  - `DELETE /app-api/v1/retailers/{id}` — 删除零售商（被映射格、渠道绑定、收货地点或商品对照引用时拒删）
  - `PUT /app-api/v1/retailers/{id}/basic` — 更新零售商基础字段（只覆盖编码 / 名称 / 状态 / 备注，贸易伙伴配置保持原值）
  - `GET /app-api/v1/retailers/active` — 列出启用零售商，供渠道默认绑定等下拉选择
  - `GET /app-api/v1/retailers/auto-create-setting` — 读取「订单导入自动建零售商」开关与新零售商的通知初始值
  - `PUT /app-api/v1/retailers/auto-create-setting` — 保存「订单导入自动建零售商」开关与新零售商的通知初始值（整行保存：字段为空表示设为空；须带回读到的 version，不一致报并发冲突）
  - `POST /app-api/v1/retailers/basic` — 创建零售商（只带基础字段，贸易伙伴配置走缺省，供就地快建用）
  - `PUT /app-api/v1/retailers/batch-settings` — 批量修改零售商约定项（只改列出的项，各家其余配置保持原值；取值不合法整批不改）
- **Retailer 内置零售商清单**（1）
  - `GET /app-api/v1/builtin-retailers` — 启用中的内置零售商清单（含推荐配置），供零售商表单选择与推荐配置卡使用

## 接口详情

### Location 仓库管理

#### `GET /app-api/v1/locations` — 分页查询 Location
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `name` (`string`)
  - `type` (`string`)
  - `status` (`string`)
  - `receivableEnabled` (`boolean`)
  - `enabled` (`boolean`)
  - `sourceStatus` (`string`)
  - `tag` (`string`): 只返回带这个标签的仓库，整个匹配、区分大小写
- **Response** (`RespData.data`): `RespPage<LocationResponse>`

#### `POST /app-api/v1/locations` — 创建 Location
- **Body** (`application/json`, 必填): `LocationCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/locations/{id}` — 获取 Location 详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `LocationResponse`

#### `PUT /app-api/v1/locations/{id}` — 更新 Location
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `LocationUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/locations/{id}` — 删除 Location
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/locations/{id}/plugin-sync/refresh` — 立即刷新：实时拉取插件侧该仓最新信息并整组覆盖落库
> OMS 实时调插件 location.warehouse.get.v1 反查（不依赖推送记录），走与定时推送相同的覆盖路径落库（13 信息字段整组覆盖、externalId 空值不覆盖）。插件未提供该能力或非插件导入仓时报错。返回本次是否有实际变更。
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `PATCH /app-api/v1/locations/{id}/routing` — OMS 端更新 Location 寻仓/路由属性
> 本地自管：priority / shippingZones / timeZone / cutoffTime / handlingDays / dailyOutboundLimit / latitude / longitude 与发货联系邮箱 contactEmail，null 不动（shippingZones 传值为整列表替换，clearFields 显式清空标量字段）；不依赖也不调用下游插件能力，插件导入仓同样可配。
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `LocationUpdateRoutingRequest`
- **Response** (`RespData.data`): `boolean`

#### `PATCH /app-api/v1/locations/{id}/switches` — OMS 端更新 Location 开关
> 本地自管：切 enabled 启用总闸、fulfillable/sellable/receivable/returnable 四能力开关与 inventoryTracked 库存追踪开关，null 维度不动；不依赖也不调用下游插件能力。关闭启用总闸即整仓移出各类选仓、规则与分仓候选（其余维度的值原样保留）；关闭可履约即移出履约候选；关闭库存追踪后分仓对该仓跳过库存校验；插件导入仓（含未上报 update 能力的仓）同样可切。
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `LocationUpdateSwitchesRequest`
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/v1/locations/{id}/tags` — 更新 Location 标签
> 整组替换，空数组即清空；首尾空白会去掉，只差大小写的算同一个。标签只在 OMS 维护，插件导入仓同样可改，插件同步不会覆盖。
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `LocationUpdateTagsRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/locations/fulfillment-eligible` — 列出当前商户能创建出库单的仓库
> 筛选规则：active + 启用总闸 + 可履约 + 绑定了 installation + 该 installation 启用 fulfillment.outbound.create 能力
- **Response** (`RespData.data`): `LocationResponse[]`

### Owner 货主映射（商户端）

#### `GET /app-api/v1/owner-mappings/external-titles` — 拉仓库侧 title 候选（仓库插件清单，fail-soft）
- **Query 参数**:
  - `locationId*` (`string (int64)`)
  - `keyword` (`string`)
  - `page` (`int32`)
  - `pageSize` (`int32`)
- **Response** (`RespData.data`): `OwnerExternalOptionPageResponse`

#### `PUT /app-api/v1/owner-mappings/location-values` — 映射格 upsert（一格一值，已有则覆盖；同仓 title 唯一归属）
- **Body** (`application/json`, 必填): `OwnerLocationValueUpsertRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `DELETE /app-api/v1/owner-mappings/location-values/{id}` — 清空映射格
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/owner-mappings/matrix` — 读某货主在各仓库的手工映射格
- **Query 参数**: `ownerId*` (`string (int64)`)
- **Response** (`RespData.data`): `OwnerMatrixResponse`

#### `GET /app-api/v1/owner-mappings/targets` — 可配映射的仓库（绑插件仓库）
- **Response** (`RespData.data`): `OwnerTargetsResponse`

### Owner 货主主数据

#### `GET /app-api/v1/owners` — 货主分页列表
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`): 关键字，模糊匹配货主编码 / 名称
  - `status` (`string`): 按状态过滤：ACTIVE 启用 / INACTIVE 停用
- **Response** (`RespData.data`): `RespPage<OwnerResponse>`

#### `POST /app-api/v1/owners` — 创建货主
- **Body** (`application/json`, 必填): `OwnerSaveRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/owners/{id}` — 货主详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `OwnerResponse`

#### `PUT /app-api/v1/owners/{id}` — 更新货主
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `OwnerSaveRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/owners/{id}` — 删除货主（被映射格引用时拒删，推荐用停用替代）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/owners/active` — 列出启用货主，供单据货主选择器等下拉选择
- **Response** (`RespData.data`): `OwnerResponse[]`

### Retailer 零售商 SKU 映射（商户端）

#### `GET /app-api/v1/retailers/{retailerId}/sku-mappings` — SKU 映射分页列表
- **Path 参数**: `retailerId*` (`string (int64)`)
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`): 关键字，模糊匹配零售商货号，以及我方 SKU / 商品名 / 条码
- **Response** (`RespData.data`): `RespPage<RetailerSkuMappingResponse>`

#### `POST /app-api/v1/retailers/{retailerId}/sku-mappings` — 新建 SKU 映射
- **Path 参数**: `retailerId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `RetailerSkuMappingSaveRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `PUT /app-api/v1/retailers/{retailerId}/sku-mappings/{id}` — 修改 SKU 映射
- **Path 参数**: `retailerId*` (`string (int64)`)；`id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `RetailerSkuMappingSaveRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/retailers/{retailerId}/sku-mappings/{id}` — 删除 SKU 映射
> 已认货的订单不受影响，之后来的订单不再通过它认货
- **Path 参数**: `retailerId*` (`string (int64)`)；`id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/retailers/{retailerId}/sku-mappings/excel-import` — Excel 导入执行
> 有错的行跳过，其余一起提交；零售商货号已映射到别的商品时默认跳过，overwrite=true 才改指向
- **Path 参数**: `retailerId*` (`string (int64)`)
- **Query 参数**: `overwrite` (`boolean`, 默认: `false`)
- **Body** (`multipart/form-data`, 必填):
  - `file*` (`file (binary)`)
- **Response** (`RespData.data`): `RetailerSkuMappingImportResponse`

#### `POST /app-api/v1/retailers/{retailerId}/sku-mappings/excel-import/preview` — Excel 导入预览
> 读表、按我方 SKU 反查商品、逐行裁决，不落库
- **Path 参数**: `retailerId*` (`string (int64)`)
- **Query 参数**: `overwrite` (`boolean`, 默认: `false`)
- **Body** (`multipart/form-data`, 必填):
  - `file*` (`file (binary)`)
- **Response** (`RespData.data`): `RetailerSkuMappingImportResponse`

#### `GET /app-api/v1/retailers/{retailerId}/sku-mappings/excel-import/template` — 下载 Excel 导入模板
> 按请求语言生成
- **Path 参数**: `retailerId*` (`string (int64)`)
- **Response**: Excel 模板（`.xlsx`）二进制流（非 `RespData` 信封）

### Retailer 零售商货主规则（商户端）

#### `GET /app-api/v1/retailer-owner-rules` — 查引用了某个货主的规则
> 货主删除前提示用；删除不受它拦，规则套用时会跳过已删除的货主
- **Query 参数**: `ownerId*` (`string (int64)`)
- **Response** (`RespData.data`): `RetailerOwnerRuleReferenceResponse[]`

#### `GET /app-api/v1/retailers/{retailerId}/owner-rules` — 货主规则列表
> 按创建先后排列，全部商品规则与指定商品规则都在里面
- **Path 参数**: `retailerId*` (`string (int64)`)
- **Response** (`RespData.data`): `RetailerOwnerRuleResponse[]`

#### `POST /app-api/v1/retailers/{retailerId}/owner-rules` — 新建货主规则
- **Path 参数**: `retailerId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `RetailerOwnerRuleSaveRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `PUT /app-api/v1/retailers/{retailerId}/owner-rules/{ruleId}` — 修改货主规则
> 改货主列表与明细，范围不能改；已建的出库单不受影响
- **Path 参数**: `retailerId*` (`string (int64)`)；`ruleId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `RetailerOwnerRuleSaveRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/retailers/{retailerId}/owner-rules/{ruleId}` — 删除货主规则
> 已建的出库单不受影响，之后建的单不再按它定货主
- **Path 参数**: `retailerId*` (`string (int64)`)；`ruleId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

### Retailer 零售商映射（商户端）

#### `GET /app-api/v1/retailer-mappings/external-retailers` — 拉仓库侧零售商候选（仓库插件清单，fail-soft）
- **Query 参数**:
  - `locationId*` (`string (int64)`)
  - `keyword` (`string`)
  - `page` (`int32`)
  - `pageSize` (`int32`)
- **Response** (`RespData.data`): `RetailerExternalOptionPageResponse`

#### `PUT /app-api/v1/retailer-mappings/location-values` — 仓库列格 upsert（一格一值，已有则覆盖）
- **Body** (`application/json`, 必填): `RetailerLocationValueUpsertRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `DELETE /app-api/v1/retailer-mappings/location-values/{id}` — 清空仓库列格
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/retailer-mappings/matrix` — 读某零售商在各仓库的手工映射格
- **Query 参数**: `retailerId*` (`string (int64)`)
- **Response** (`RespData.data`): `RetailerMatrixResponse`

#### `GET /app-api/v1/retailer-mappings/targets` — 可配映射的仓库（绑插件仓库）
- **Response** (`RespData.data`): `RetailerTargetsResponse`

### Retailer 零售商主数据

#### `GET /app-api/v1/retailers` — 零售商分页列表
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`): 关键字，模糊匹配零售商编码 / 名称 / 供应商编号
  - `status` (`string`): 按状态过滤：ACTIVE 启用 / INACTIVE 停用
- **Response** (`RespData.data`): `RespPage<RetailerResponse>`

#### `POST /app-api/v1/retailers` — 创建零售商（全量：贸易伙伴配置一并落库）
- **Body** (`application/json`, 必填): `RetailerSaveRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/retailers/{id}` — 零售商详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `RetailerResponse`

#### `PUT /app-api/v1/retailers/{id}` — 更新零售商（全量替换：请求未带的贸易伙伴配置列会被清空）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `RetailerSaveRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/retailers/{id}` — 删除零售商（被映射格、渠道绑定、收货地点或商品对照引用时拒删）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/v1/retailers/{id}/basic` — 更新零售商基础字段（只覆盖编码 / 名称 / 状态 / 备注，贸易伙伴配置保持原值）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `RetailerBasicSaveRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/retailers/active` — 列出启用零售商，供渠道默认绑定等下拉选择
- **Response** (`RespData.data`): `RetailerResponse[]`

#### `GET /app-api/v1/retailers/auto-create-setting` — 读取「订单导入自动建零售商」开关与新零售商的通知初始值
- **Response** (`RespData.data`): `RetailerAutoCreateSettingResponse`

#### `PUT /app-api/v1/retailers/auto-create-setting` — 保存「订单导入自动建零售商」开关与新零售商的通知初始值（整行保存：字段为空表示设为空；须带回读到的 version，不一致报并发冲突）
- **Body** (`application/json`, 必填): `RetailerAutoCreateSettingRequest`
- **Response** (`RespData.data`): `RetailerAutoCreateSettingResponse`

#### `POST /app-api/v1/retailers/basic` — 创建零售商（只带基础字段，贸易伙伴配置走缺省，供就地快建用）
- **Body** (`application/json`, 必填): `RetailerBasicSaveRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `PUT /app-api/v1/retailers/batch-settings` — 批量修改零售商约定项（只改列出的项，各家其余配置保持原值；取值不合法整批不改）
- **Body** (`application/json`, 必填): `RetailerBatchSettingsRequest`
- **Response** (`RespData.data`): `RetailerBatchSettingsResponse`

### Retailer 内置零售商清单

#### `GET /app-api/v1/builtin-retailers` — 启用中的内置零售商清单（含推荐配置），供零售商表单选择与推荐配置卡使用
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `BuiltinRetailerResponse[]`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `BuiltinRetailerRef`
零售商关联的内置零售商快照（只读回显）。 商户零售商记录按 id 引用平台内置行，列表与详情直接带上这一组基础信息，前端不必再拉 整份内置清单反查。推荐配置不在其中——那是表单场景另取的大对象，见 `BuiltinRetailerView`。内置行被物理删除留下悬挂引用时只回显 id，其余为空。
- `id` (`string (int64)`)
- `code` (`string`)
- `name` (`string`)
- `brandCode` (`string`)
- `brandName` (`string`)
- `accountKind` (`string`)
- `retailerType` (`string`)
- `country` (`string`)
- `website` (`string`)
- `integrationHint` (`string`)
- `status` (`string`)

#### `BuiltinRetailerResponse`
内置零售商响应（商户端选择器与平台端列表 / 详情共用）。
- `id` (`string (int64)`)
- `code` (`string`): 内置零售商编码，全局唯一，如 AMAZON_FBM
- `brandCode` (`string`): 品牌键，如 AMAZON；前端按它取商标
- `name` (`string`): 展示名，如 Amazon FBM
- `brandName` (`string`): 品牌名，如 Amazon
- `accountKind` (`string`): 业务账户类型：MARKETPLACE_SELLER / PLATFORM_FULFILLED / VENDOR / DROPSHIP / DTC
- `retailerType` (`string`): 零售商业态枚举
- `country` (`string`): 总部国家两位码
- `website` (`string`): 官网域名
- `integrationHint` (`string`): 常见对接方式提示
- `defaultTimeZone` (`string`): 建议时区（IANA 名）
- `recommendedConfig` (`RecommendedConfigItem[]`): 推荐配置项
- `status` (`string`): 状态：ACTIVE / INACTIVE
- `sort` (`int32`)
- `remark` (`string`)
- `createTime` (`string (date-time)`)
- `updateTime` (`string (date-time)`)

#### `LocationCreateRequest`
- `name*` (`string`): 仓库名称
- `code*` (`string`): 仓库编码，同一商户下唯一
- `type*` (`string`): 仓库类型，允许值 WAREHOUSE/STORE/VIRTUAL/DROPSHIP（大小写不敏感，落库归一为大写）。
- `providerAppId` (`string`): 提供该仓库服务的插件 ID，例：item-wms、shipbob；自建仓库留空
- `providerAppInstallationId` (`string`): 提供该仓库服务的插件安装实例 ID；自建仓库留空
- `addressCountry` (`string`): 地址 - 国家
- `addressProvince` (`string`): 地址 - 省份
- `addressCity` (`string`): 地址 - 城市
- `addressStreet` (`string`): 地址 - 街道 / 详细地址
- `addressPostalCode` (`string`): 地址 - 邮编
- `contactName` (`string`): 联系人姓名
- `contactPhone` (`string`): 联系人电话
- `isDefault` (`boolean`): 是否设为该商户的默认仓库（履约未指定仓库时优先分配）
- `capacity` (`int32`): 仓库最大容量（件），留空表示无限制
- `priority` (`int32`): 范围: >= 0；寻仓优先级：数值越小越优先，缺省 100
- `shippingZones` (`ShippingZone[]`): 服务范围：country ISO alpha-2 大写 / provinces ISO 3166-2 code，缺省不限
- `hazmatCertifiedClasses` (`string[]`): 危险品经营资质分类集合（UN 9 大类，CLASS_1..CLASS_9；空=无资质）
- `timeZone` (`string`): IANA 时区，例 Asia/Shanghai（不收 +08:00、GMT+8 这类偏移写法，也不收空串）；null 不设
- `cutoffTime` (`string`): 格式: `^([01]\d|2[0-3]):[0-5]\d$`；当日截单时间，"HH:mm" 墙钟（按 timeZone 解释）
- `handlingDays` (`int32`): 范围: >= 0；处理时效：接单到发出的处理工作日数
- `dailyOutboundLimit` (`int32`): 范围: >= 0；单日新建出库单数上限：null=不限；仅提示不做创建硬门禁
- `latitude` (`number`): 范围: [-90, 90]；仓库纬度（-90~90）
- `longitude` (`number`): 范围: [-180, 180]；仓库经度（-180~180）

#### `LocationResponse`
- `id` (`string (int64)`)
- `name` (`string`): 仓库名称
- `code` (`string`): 仓库编码，同一商户下唯一
- `type` (`string`): 仓库类型：WAREHOUSE 仓库 / STORE 门店 / VIRTUAL 虚拟仓 / DROPSHIP 代发点
- `status` (`string`): 仓库可用状态（来源系统推来的镜像，商户改不了）：active 正常运营 / inactive 已停用 / maintenance 维护中
- `enabled` (`boolean`): 启用总闸（商户本地意愿）：false 整仓停用，从各类选仓、规则与分仓候选移出，下面几个开关的值原样保留但不生效
- `fulfillableEnabled` (`boolean`): 可履约开关：参与寻仓候选、允许创建出库单（OMS 本地配置）
- `sellableEnabled` (`boolean`): 可售开关：该仓库存计入对外渠道净可售汇总（OMS 本地配置）
- `receivableEnabled` (`boolean`): 可收货开关：可作为采购单/收货单目的仓（OMS 本地配置）
- `returnableEnabled` (`boolean`): 可收退货开关：可作为退货收货仓，售后单的退货仓库只能选开着的（OMS 本地配置）
- `inventoryTracked` (`boolean`): 库存追踪开关：false 该仓不上报库存，分仓跳过库存校验（OMS 本地配置，存量未配置按 true 回显）
- `providerAppId` (`string`): 提供该仓库服务的插件 ID，例：item-wms、shipbob；自建仓库为 null
- `providerAppInstallationId` (`string`): 提供该仓库服务的插件安装实例 ID；自建仓库为 null
- `sourceDisplayName` (`string`): 仓库来源展示名：优先取安装实例 displayName，取不到时由调用方兜底到 providerAppId
- `sourceStatus` (`string`): 归属状态：ACTIVE 仍归属该插件 / DETACHED 插件已卸载或全量同步清单缺席，数据保留但不再有同步来源
- `detachedReason` (`string`): 脱离原因（读时推导，不落库），只对 DETACHED 的仓给值：UNINSTALLED 来源插件已卸载 / ABSENT_FROM_SOURCE 来源插件还在、但它上报的仓库清单里已经没有这个仓
- `addressCountry` (`string`): 地址 - 国家（原文）
- `addressCountryCode` (`string`): 地址 - 国家 ISO 3166-1 alpha-2 编码，例 US；空 = 归一不上，无可信编码
- `addressProvince` (`string`): 地址 - 省份（原文）
- `addressProvinceCode` (`string`): 地址 - 省/州 ISO 3166-2 编码，例 US-CA；空 = 归一不上，无可信编码
- `addressCity` (`string`): 地址 - 城市
- `addressStreet` (`string`): 地址 - 街道 / 详细地址
- `addressPostalCode` (`string`): 地址 - 邮编
- `addressIncomplete` (`boolean`): 地址不完整警示（查询时派生，不落库）：可履约仓的 5 个地址字段（国家/省/市/街道/邮编） 任一为空即 true——该仓无法参与分仓距离计算，会阻断所属商户分仓。不可履约仓恒 false。
- `geocodeFailedAt` (`string (date-time)`): 距离服务最近一次对该仓地址 geocode 失败（返回直线兜底距离）的观测时间；null=无失败观测
- `contactName` (`string`): 联系人姓名
- `contactPhone` (`string`): 联系人电话
- `contactEmail` (`string`): 发货联系邮箱：经 OMS 物流连接询价、买面单时用作发货地址的邮箱；没填为 null
- `isDefault` (`boolean`): 是否该商户的默认仓库（履约未指定仓库时优先分配）
- `totalStock` (`int32`): 当前总库存量（件），该仓在手库存汇总的冗余快照，仅作展示不参与库存计算
- `capacity` (`int32`): 仓库最大容量（件），null 表示无限制
- `externalCode` (`string`): 外部系统中的仓库编码（例 Item WMS 的 facility_code）
- `externalId` (`string`): 外部系统中的仓库主键 ID（字符串形式）
- `supportedCapabilities` (`string[]`): 插件 sync 时上报的本仓库支持的能力码列表，前端按此逐操作放开改 / 删 UI
- `priority` (`int32`): 寻仓优先级：数值越小越优先，默认 100（OMS 本地配置）
- `shippingZones` (`ShippingZone[]`): 服务范围：country ISO alpha-2 / provinces ISO 3166-2，空数组=不限（OMS 本地配置）
- `hazmatCertifiedClasses` (`string[]`): 危险品经营资质分类集合（UN 9 大类，CLASS_1..CLASS_9；空=无资质，OMS 本地配置）
- `tags` (`string[]`): 仓库标签，没有为空数组（OMS 本地维护）
- `timeZone` (`string`): IANA 时区，解释 cutoffTime 的墙钟基准
- `effectiveTimeZone` (`string`): 后端实际使用的时区；固定偏移如 +08:00，零偏移为 UTC，地理时区保留名称
- `timeZoneFallback` (`boolean`): 原时区缺失或非法、实际采用 UTC 默认值时为 true
- `cutoffTime` (`string`): 当日截单时间 "HH:mm"（按 timeZone 解释）
- `handlingDays` (`int32`): 处理时效：接单到发出的处理工作日数，null=未配置
- `dailyOutboundLimit` (`int32`): 单日新建出库单数上限：null=不限；仅提示不做创建硬门禁（OMS 本地配置）
- `todayOutboundCount` (`int32`): 今日已建出库单数（按 timeZone 界定当日）：仅候选接口 listFulfillmentEligibleLocations 组装，详情/分页接口为 null
- `latitude` (`number`): 仓库纬度（-90~90）
- `longitude` (`number`): 仓库经度（-180~180）
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 最后更新时间

#### `LocationUpdateRequest`
- `id*` (`string (int64)`)
- `name` (`string`): 仓库名称
- `type` (`string`): 仓库类型，允许值 WAREHOUSE/STORE/VIRTUAL/DROPSHIP（大小写不敏感）；null 不更新该列。
- `status` (`string`): 仓库状态：active 正常运营 / inactive 已停用 / maintenance 维护中
- `providerAppId` (`string`): 提供该仓库服务的插件 ID，例：item-wms、shipbob；自建仓库留空
- `providerAppInstallationId` (`string`): 提供该仓库服务的插件安装实例 ID；自建仓库留空
- `addressCountry` (`string`): 地址 - 国家
- `addressProvince` (`string`): 地址 - 省份
- `addressCity` (`string`): 地址 - 城市
- `addressStreet` (`string`): 地址 - 街道 / 详细地址
- `addressPostalCode` (`string`): 地址 - 邮编
- `contactName` (`string`): 联系人姓名
- `contactPhone` (`string`): 联系人电话
- `isDefault` (`boolean`): 是否设为该商户的默认仓库（履约未指定仓库时优先分配）
- `capacity` (`int32`): 仓库最大容量（件），留空表示无限制

#### `LocationUpdateRoutingRequest`
OMS 端更新 location 寻仓/路由属性的请求体。 PATCH 二态语义：每个字段 `null = 不动`，非 null 才更新对应属性； 全部字段为 null 等价于 no-op。纯 OMS 本地配置，不触发下游插件调用， 插件导入仓同样可配（不经导入仓只读守卫）。 **`shippingZones` 为整列表替换语义**：传非 null 即用入参整体覆盖 既有列表（传 `[]` 即清空为"不限"），不传（null）则不动——与四开关那种逐字段二态 不同，列表字段不做逐元素合并。 需要把可空标量字段写回 NULL 时，传 `clearFields` 明确列出字段名；不要把业务字段本身 传 null 当成清空，避免破坏既有 PATCH 二态语义。
- `priority` (`int32`): 范围: >= 0；寻仓优先级：数值越小越优先；null 不动
- `shippingZones` (`ShippingZone[]`): 服务范围：整列表替换，[] = 清空为不限；null 不动
- `hazmatCertifiedClasses` (`string[]`): 危险品经营资质分类集合（UN 9 大类，CLASS_1..CLASS_9）：整列表替换，[] = 清空为无资质；null 不动
- `timeZone` (`string`): IANA 时区，例 Asia/Shanghai（不收 +08:00、GMT+8 这类偏移写法，也不收空串）；null 不动，清空走 clearFields
- `cutoffTime` (`string`): 格式: `^([01]\d|2[0-3]):[0-5]\d$`；当日截单时间 "HH:mm" 墙钟（按 timeZone 解释）；null 不动
- `handlingDays` (`int32`): 范围: >= 0；处理时效：接单到发出的处理工作日数；null 不动
- `dailyOutboundLimit` (`int32`): 范围: >= 0；单日新建出库单数上限（仅提示不做创建硬门禁）；null 不动
- `latitude` (`number`): 范围: [-90, 90]；仓库纬度（-90~90）；null 不动
- `longitude` (`number`): 范围: [-180, 180]；仓库经度（-180~180）；null 不动
- `contactEmail` (`string`): 长度: [0, 255]；发货联系邮箱：经 OMS 物流连接询价、买面单时用作发货地址的邮箱；null 不动，清空走 clearFields
- `clearFields` (`string[]`): 显式清空的可空标量字段名；仅支持 timeZone / cutoffTime / handlingDays / dailyOutboundLimit / latitude / longitude / contactEmail

#### `LocationUpdateSwitchesRequest`
OMS 端更新 location 开关（启用总闸 + 履约能力维度）的请求体。 PATCH 二态语义：每个字段 `null = 不动`，非 null 才更新对应维度。 全字段 null 等价于 no-op（后端不写库不发事件）。 纯 OMS 本地开关，不触发下游插件调用，也不改插件上报状态。
- `enabled` (`boolean`): 启用总闸：false 停用整个仓库，从各类业务选仓、规则与分仓候选中一并移出；null 不动。 下面几个维度的值不受影响、原样保留，只是整仓停用后轮不到生效。
- `fulfillableEnabled` (`boolean`): 可履约开关：true 参与寻仓候选、允许创建出库单；null 不动
- `sellableEnabled` (`boolean`): 可售开关：true 该仓库存计入对外渠道净可售汇总；null 不动
- `receivableEnabled` (`boolean`): 可收货开关：true 可作为采购单/收货单目的仓；null 不动
- `returnableEnabled` (`boolean`): 可收退货开关：true 可作为退货收货仓（售后单的退货仓库只能选开着的）；null 不动
- `inventoryTracked` (`boolean`): 库存追踪开关：false 该仓不上报库存，分仓对有 warehouseSku 映射的行跳过库存校验（按可发处理）；null 不动

#### `LocationUpdateTagsRequest`
更新仓库标签的请求体。
- `tags*` (`string[]`): 整组替换，空数组即清空；最多 20 个，每个最长 32 个字符；必填，避免漏传字段时把标签清掉

#### `OwnerExternalOptionPageResponse`
仓库侧 title 候选页响应。
- `options` (`OwnerExternalOptionPageResponse.OptionItem[]`): 本页候选项
- `hasMore` (`boolean`): 是否还有下一页

#### `OwnerExternalOptionPageResponse.OptionItem`
- `value` (`string`): 仓库侧 title 组织号，选中后写入映射的 externalValue，如 ORG-16201
- `label` (`string`): 仓库侧展示名，如 OMS-OWNER-TEST
- `code` (`string`): 仓库侧人读编码（Item WMS 即 customerCode）

#### `OwnerLocationValueUpsertRequest`
仓库列格 upsert 请求（一格一值，已有则覆盖；同仓 title 唯一归属）。
- `ownerId*` (`string (int64)`): OMS 货主 id
- `locationId*` (`string (int64)`): 仓库 location id（矩阵仓库列）
- `externalValue*` (`string`): 长度: [0, 128]；仓库侧 title 组织号，如 Item WMS 的 ORG-16201
- `externalLabel` (`string`): 长度: [0, 255]；候选清单选中时的仓库侧展示名快照；自由输入不传

#### `OwnerMatrixResponse`
某货主在各仓库的手工映射格响应。
- `locationCells` (`OwnerMatrixResponse.LocationCellItem[]`): 已配置的映射格；没配格的仓库不出现，下发时按货主编码发

#### `OwnerMatrixResponse.LocationCellItem`
仓库映射格（一格一值；同仓 title 唯一归属）。
- `id` (`string (int64)`)
- `ownerId` (`string (int64)`)
- `locationId` (`string (int64)`)
- `externalValue` (`string`): 仓库侧 title 组织号，下发时代替货主编码进单据货权字段，如 ORG-16201
- `externalLabel` (`string`): 候选清单选中时的仓库侧展示名快照，如 OMS-OWNER-TEST；自由输入时为空

#### `OwnerResponse`
- `id` (`string (int64)`)
- `code` (`string`): 货主编码，商户内唯一、统一大写，如 FLAG_ANTHEM
- `name` (`string`): 货主名称，如 Flag & Anthem
- `status` (`string`): 状态：ACTIVE 启用 / INACTIVE 停用（停用后不可被新的单据与映射选中，已有映射继续生效）
- `remark` (`string`): 备注
- `autoCreated` (`boolean`): 是否由仓库回报自动创建：仓库回报的 title 认不出货主时按插件识别出的编码建
- `createTime` (`string (date-time)`)
- `updateTime` (`string (date-time)`)

#### `OwnerSaveRequest`
货主创建 / 更新请求（货主列表页与详情页维护）。
- `code*` (`string`): 长度: [0, 64]；货主编码，商户内唯一，服务端统一大写，如 FLAG_ANTHEM
- `name*` (`string`): 长度: [0, 255]；货主名称，如 Flag & Anthem
- `status` (`string`): 状态：ACTIVE / INACTIVE；创建时可空，缺省 ACTIVE
- `remark` (`string`): 长度: [0, 512]；备注

#### `OwnerTargetsResponse`
货主映射矩阵列头响应（仅仓库列）。
- `warehouses` (`OwnerTargetsResponse.WarehouseItem[]`): 矩阵的仓库列头

#### `OwnerTargetsResponse.WarehouseItem`
installationCode 非空表示可尝试拉插件 title 候选（拉取本身 fail-soft）。
- `id` (`string (int64)`)
- `name` (`string`): 仓库名称
- `code` (`string`): 仓库编码
- `installationCode` (`string`): 该仓绑定的插件 installation 编码；非空表示可尝试拉插件 title 候选

#### `RecommendedConfigItem`
推荐配置项数组；字段键限定为零售商约定字段白名单，值与字段类型须匹配（服务端校验）
- `field` (`string`): 零售商约定字段键，如 shipNoLaterCheckEnabled
- `value` (`object`): 推荐值：布尔开关为 Boolean，天数 / 小时为 Integer，运费条款 / 发货方式为 String 枚举值
- `reasonZh` (`string`): 中文依据，一句话
- `reasonEn` (`string`): 英文依据，一句话
- `sourceUrl` (`string`): 来源链接，可空

#### `RetailerAutoCreateSettingRequest`
保存零售商自动建设置（整行保存）。 **每个字段为空都表示「设为空」，不是「不动」**：初始值的「空」本身就是「不发 / 按缺省」， 无法再用空表示「不动」，所以开关与四项初始值总是一起提交、整行替换。`version` 原样带回读到的值， 与库里不一致时报并发冲突。
- `version` (`int32`): 读到的版本号，原样带回；读的时候还没有设置（读取结果 version 为空）时传空
- `orderImportEnabled` (`boolean`): 订单导入自动建零售商：true 销售订单、出库单接口导入时认不出的零售商按报文原文自动建；空按 false
- `shipmentConfirmationTiming` (`string`): 格式: `EACH_SHIPMENT|ORDER_COMPLETE|NONE`；新零售商发货确认的发送时机：EACH_SHIPMENT 每次发货 / ORDER_COMPLETE 整单发完 / NONE 不发；空表示跟随商户默认
- `shipmentConfirmationResendOnRevision` (`boolean`): 新零售商发货确认内容更正后是否重发；空按 true
- `advanceShipNoticeTiming` (`string`): 格式: `BY_LOAD|BY_PO|BY_DN|BY_PO_ACROSS_LOADS`；新零售商预先发货通知（ASN）的汇总方式：BY_LOAD 每车一张 / BY_PO 每车每个采购单一张 / BY_DN 每出库单一张 / BY_PO_ACROSS_LOADS 每采购单一张（跨车）；空表示不发
- `advanceShipNoticeWaitHours` (`int32`): 范围: [1, 72]；新零售商预先发货通知的等待超时（小时，1-72）；空表示按 2 小时

#### `RetailerAutoCreateSettingResponse`
零售商自动建设置；从未保存过时开关关、初始值全空、版本号为空。
- `version` (`int32`): 版本号，保存时原样带回；从未保存过为空
- `orderImportEnabled` (`boolean`): 订单导入自动建零售商开关
- `shipmentConfirmationTiming` (`string`): 新零售商发货确认的发送时机：EACH_SHIPMENT / ORDER_COMPLETE / NONE 不发；空表示跟随商户默认
- `shipmentConfirmationResendOnRevision` (`boolean`): 新零售商发货确认内容更正后是否重发
- `advanceShipNoticeTiming` (`string`): 新零售商预先发货通知的汇总方式：BY_LOAD / BY_PO / BY_DN / BY_PO_ACROSS_LOADS；空表示不发
- `advanceShipNoticeWaitHours` (`int32`): 新零售商预先发货通知的等待超时（小时）；空表示按 2 小时

#### `RetailerBasicSaveRequest`
零售商基础信息创建 / 更新请求（矩阵页首列行内维护专用）。 只覆盖 code / name / status / remark 四列，贸易伙伴配置列不动——矩阵页的行数据本就不含 那些字段，回填不出来。这四列本身仍是全量替换：remark 不传即清空原备注。 要维护贸易伙伴配置走 `RetailerSaveRequest` 的全量端点。
- `code*` (`string`): 长度: [0, 64]；零售商编码，商户内唯一，服务端统一大写，如 WAYFAIR
- `name*` (`string`): 长度: [0, 255]；零售商名称，如 Wayfair
- `status` (`string`): 状态：ACTIVE / INACTIVE；创建时可空，缺省 ACTIVE
- `remark` (`string`): 长度: [0, 512]；备注，不传即清空

#### `RetailerBatchSettingsRequest`
批量修改零售商约定项请求。 只改 `settings` 列出的项，没列出的项保持各家原值；列出的项取值为 null 表示恢复系统缺省， 与详情页留空同义（开关恢复各自的缺省开关，三项业务默认值与两项装运通知回到「未设置 / 不发送」）。 编码、名称、状态、备注不在可批量修改的范围内。
- `ids*` (`string (int64)[]`): 要修改的零售商 id
- `settings*` (`RetailerBatchSettingsRequest.Setting[]`): 要改的约定项与新值；没列出的项保持各家原值

#### `RetailerBatchSettingsRequest.Setting`
要改的约定项与新值；没列出的项保持各家原值
- `field*` (`string`): 约定项键名，与零售商保存接口的同名字段一致，如 allowMergeShipment
- `value` (`object`): 新值：开关传布尔、小时与天数传整数、下拉与时区传文本、通知的订单来源传文本数组；null 表示恢复系统缺省

#### `RetailerBatchSettingsResponse`
批量修改零售商约定项的结果。
- `updatedCount` (`int32`): 实际改了的零售商家数
- `unchangedCount` (`int32`): 选中的项本来就是新值、没有改动的家数
- `missingCount` (`int32`): 已不存在（提交前被删掉）而跳过的家数

#### `RetailerExternalOptionPageResponse`
仓库侧零售商候选页响应。
- `options` (`RetailerExternalOptionPageResponse.OptionItem[]`): 本页候选项
- `hasMore` (`boolean`): 是否还有下一页

#### `RetailerExternalOptionPageResponse.OptionItem`
- `value` (`string`): 仓库侧零售商值，选中后写入映射的 externalValue，如 ORG-41358
- `label` (`string`): 仓库侧展示名，如 Wayfair
- `code` (`string`): 仓库侧零售商编码

#### `RetailerLocationValueUpsertRequest`
仓库列格 upsert 请求（一格一值，已有则覆盖）。
- `retailerId*` (`string (int64)`): OMS 零售商 id
- `locationId*` (`string (int64)`): 仓库 location id（矩阵仓库列）
- `externalValue*` (`string`): 长度: [0, 128]；仓库侧零售商值，如 Item WMS 组织编号 ORG-41358
- `externalLabel` (`string`): 长度: [0, 255]；候选清单选中时的仓库侧展示名快照；自由输入不传

#### `RetailerMatrixResponse`
某零售商在各仓库的手工映射格响应。
- `locationCells` (`RetailerMatrixResponse.LocationCellItem[]`): 已配置的映射格；没配格的仓库不出现，下发时按自动关联处理

#### `RetailerMatrixResponse.LocationCellItem`
仓库映射格（一格一值）。
- `id` (`string (int64)`)
- `retailerId` (`string (int64)`)
- `locationId` (`string (int64)`)
- `externalValue` (`string`): 仓库侧零售商值，派单下发进 retailerCode，如 ORG-41358
- `externalLabel` (`string`): 候选清单选中时的仓库侧展示名快照，如 Wayfair；自由输入时为空

#### `RetailerOwnerRuleReferenceResponse`
引用了某个货主的零售商货主规则
- `ruleId` (`string (int64)`): 引用了某个货主的零售商货主规则
- `scope` (`string`): 范围：ALL_PRODUCTS 全部商品 / SELECTED_PRODUCTS 指定商品
- `retailerId` (`string (int64)`): 零售商 id
- `retailerCode` (`string`): 零售商编码；零售商已删除时为空
- `retailerName` (`string`): 零售商名称；零售商已删除时为空

#### `RetailerOwnerRuleResponse`
零售商货主规则
- `id` (`string (int64)`): 零售商货主规则
- `retailerId` (`string (int64)`): 零售商 id
- `scope` (`string`): 范围：ALL_PRODUCTS 全部商品 / SELECTED_PRODUCTS 指定商品
- `owners` (`RetailerOwnerRuleResponse.Owner[]`): 有序货主，按优先级排：出库行取第一个在发货仓够发的
- `items` (`RetailerOwnerRuleResponse.Item[]`): 指定商品规则的明细，全部商品规则为空
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 更新时间

#### `RetailerOwnerRuleResponse.Item`
规则明细：选商品时商品字段有值，输入 SKU 时只有 sku
- `id` (`string (int64)`)
- `masterVariantId` (`string (int64)`): 选中的商品规格 id
- `sku` (`string`): 输入的 SKU
- `variantSku` (`string`): 商品 SKU；商品已不存在时为空
- `productName` (`string`): 商品名
- `variantName` (`string`): 规格名
- `variantStatus` (`string`): 商品状态：ACTIVE / INACTIVE / DRAFT / ARCHIVED；商品已不存在时为空

#### `RetailerOwnerRuleResponse.Owner`
规则里的货主
- `ownerId` (`string (int64)`)
- `code` (`string`): 货主编码；货主已删除时为空
- `name` (`string`): 货主名称；货主已删除时为空
- `status` (`string`): 货主状态 ACTIVE / INACTIVE；货主已删除时为空，套用时会跳过它

#### `RetailerOwnerRuleSaveRequest`
零售商货主规则新建 / 修改请求。修改时 `scope` 不生效：范围建好后不能改，要换范围就删了重建。
- `scope` (`string`): 格式: `ALL_PRODUCTS|SELECTED_PRODUCTS`；规则范围（新建时必填，修改时忽略）：ALL_PRODUCTS 全部商品，每个零售商最多一条，不带明细 / SELECTED_PRODUCTS 指定商品，至少一项明细
- `ownerIds*` (`string (int64)[]`): 有序货主 id，至少一个、不重复，按优先级排：出库行取第一个在发货仓够发这一行的，都不够取第一个
- `items` (`RetailerOwnerRuleSaveRequest.Item[]`): 指定商品规则的明细，每项商品与 SKU 二选一；同一零售商内同一商品、同一 SKU（大小写不敏感）只能出现在一条规则里。全部商品规则不传

#### `RetailerOwnerRuleSaveRequest.Item`
指定商品规则的明细，每项商品与 SKU 二选一；同一零售商内同一商品、同一 SKU（大小写不敏感）只能出现在一条规则里。全部商品规则不传
- `masterVariantId` (`string (int64)`): 选中的主数据商品规格 id，须存在、有 SKU、未归档；出库行有商品 id 时直接比，没有时看行的仓库货号是不是该商品在发货仓绑定的货号
- `sku` (`string`): 输入的 SKU，去首尾空白后保存原样；和出库行的 SKU、仓库货号比，大小写不敏感，任一相等即命中

#### `RetailerResponse`
- `id` (`string (int64)`)
- `code` (`string`): 零售商编码，商户内唯一、统一大写，如 WAYFAIR
- `name` (`string`): 零售商名称，如 Wayfair
- `status` (`string`): 状态：ACTIVE 启用 / INACTIVE 停用（停用后不可被新的渠道绑定选中，已有绑定与映射继续生效）
- `remark` (`string`): 备注
- `customerName` (`string`): 结账主体客户名称（详情接口回填，列表不下发）
- `builtin` (`BuiltinRetailerRef`): 关联的内置零售商快照（id / 编码 / 品牌 / 账户类型 / 业态 / 官网等），未关联为空
- `fulfillmentCommitmentMode` (`string`): 履约确认模式：INHERIT / AUTOMATIC / MANUAL
- `commitmentSlaHours` (`int32`): 确认时限（小时），可空表示不限时
- `allowPartialShipment` (`boolean`): 是否允许分批发货
- `timeZone` (`string`): 零售商所在时区（IANA 名），可空按 UTC
- `commitmentRemindBeforeHours` (`int32`): 履约确认截止提醒提前量（小时），可空按系统默认
- `batchReleaseLeadDays` (`int32`): 提前派发出库天数
- `backorderDateRequired` (`boolean`): 确认缺货待交需求时是否必须给承诺日期
- `shipNoLaterCheckEnabled` (`boolean`): 是否启用超过最晚发货时间检查
- `cancelAfterCheckEnabled` (`boolean`): 是否启用超过取消截止时间检查
- `rawSkuFallbackEnabled` (`boolean`): 是否允许原始 SKU 兜底匹配
- `allowMergeShipment` (`boolean`): 是否允许合并发货
- `defaultFreightTerm` (`string`): 默认运费条款：PPD / COL / THREE_RD；空表示未设置、用系统默认 PPD
- `defaultRequirePackingList` (`boolean`): 默认是否要求装箱单；空表示未设置、用系统默认（不要求）
- `defaultShipMethod` (`string`): 默认发货方式：SP / LTL / TL / WILL_CALL；空表示未设置、用系统默认 SP
- `shipmentConfirmationTiming` (`string`): 发货确认的发送时机：EACH_SHIPMENT 每次发货 / ORDER_COMPLETE 整单发完 / NONE 不发；空表示跟随商户默认
- `advanceShipNoticeTiming` (`string`): 预先发货通知（ASN）的汇总方式：BY_LOAD 每车一张 / BY_PO 每车每个采购单一张；空表示不发
- `advanceShipNoticeWaitHours` (`int32`): 预先发货通知的等待超时（小时）；空表示按 2 小时
- `shipmentConfirmationResendOnRevision` (`boolean`): 发货确认内容更正后是否重发：true 重发 / false 不重发，新版本只留存
- `advanceShipNoticeResendOnRevision` (`boolean`): 预先发货通知内容更正后是否重发：true 重发 / false 不重发，新版本只留存
- `shipmentConfirmationOrderSources` (`string[]`): 发货确认允许新建通知的订单来源白名单；空表示不限制
- `advanceShipNoticeOrderSources` (`string[]`): 预先发货通知允许新建通知的订单来源白名单；空表示不限制
- `autoCreated` (`boolean`): 是否导入单据时认不出、由系统自动创建
- `createTime` (`string (date-time)`)
- `updateTime` (`string (date-time)`)

#### `RetailerSaveRequest`
零售商创建 / 更新请求（零售商主数据页表单专用）。 **全量替换语义**：更新时按本请求的全部字段覆盖整行，未带的字段落 NULL——详情页表单 靠这条语义清空备注、联系人等可空字段。因此拿它做局部更新会静默清掉没传的贸易伙伴配置； 只想改编码 / 名称 / 状态 / 备注请走 `RetailerBasicSaveRequest` 的 /basic 端点。 确认模式和分批开关必填，正是为了拦住局部更新：它们背后的列 NOT NULL，缺了会被缺省值悄悄重置， 比其他字段被清空更难发现。
- `code*` (`string`): 长度: [0, 64]；零售商编码，商户内唯一，服务端统一大写，如 WAYFAIR
- `name*` (`string`): 长度: [0, 255]；零售商名称，如 Wayfair
- `status` (`string`): 状态：ACTIVE / INACTIVE；创建时可空，缺省 ACTIVE
- `remark` (`string`): 长度: [0, 512]；备注
- `builtinRetailerId` (`string (int64)`): 关联的内置零售商 id，可空；不存在的 id 会被拒绝
- `fulfillmentCommitmentMode*` (`string`): 格式: `INHERIT|AUTOMATIC|MANUAL`；履约确认模式：INHERIT 沿用渠道 / AUTOMATIC 自动 / MANUAL 人工
- `commitmentSlaHours` (`int32`): 确认时限（小时），正整数；可空表示不限时
- `allowPartialShipment*` (`boolean`): 是否允许分批发货；必填，缺省场景由调用方显式传 true
- `timeZone` (`string`): 长度: [0, 64]；零售商所在时区（IANA 名，如 America/Los_Angeles）；采购单只传日期时按它取当地日界，可空按 UTC
- `commitmentRemindBeforeHours` (`int32`): 履约确认截止提醒提前量（小时），正整数；可空按系统默认 2 小时
- `batchReleaseLeadDays` (`int32`): 提前派发出库天数，非负整数；可空按 2 天
- `backorderDateRequired` (`boolean`): 确认缺货待交需求时是否必须给承诺日期；可空按 false
- `shipNoLaterCheckEnabled` (`boolean`): 是否启用超过最晚发货时间检查；可空按 false
- `cancelAfterCheckEnabled` (`boolean`): 是否启用超过取消截止时间检查；可空按 false
- `rawSkuFallbackEnabled` (`boolean`): 是否允许原始 SKU 兜底匹配；可空按 false
- `allowMergeShipment` (`boolean`): 是否允许合并发货；可空按 true
- `defaultFreightTerm` (`string`): 格式: `PPD|COL|THREE_RD`；默认运费条款：PPD / COL / THREE_RD；空表示未设置、用系统默认 PPD
- `defaultRequirePackingList` (`boolean`): 默认是否要求装箱单；空表示未设置、用系统默认（不要求）
- `defaultShipMethod` (`string`): 格式: `SP|LTL|TL|WILL_CALL`；默认发货方式：SP / LTL / TL / WILL_CALL；空表示未设置、用系统默认 SP
- `shipmentConfirmationTiming` (`string`): 格式: `EACH_SHIPMENT|ORDER_COMPLETE|NONE`；发货确认的发送时机：EACH_SHIPMENT 每次发货 / ORDER_COMPLETE 整单发完 / NONE 不发；空表示跟随商户默认
- `advanceShipNoticeTiming` (`string`): 格式: `BY_LOAD|BY_PO|BY_DN|BY_PO_ACROSS_LOADS`；预先发货通知（ASN）的汇总方式：BY_LOAD 每车一张 / BY_PO 每车每个采购单一张 / BY_DN 每出库单一张 / BY_PO_ACROSS_LOADS 每采购单一张（跨车）；空表示不发
- `advanceShipNoticeWaitHours` (`int32`): 范围: [1, 72]；预先发货通知的等待超时（小时，1-72）：车已发运但单据迟迟不齐，等到这么久仍不齐就列入需处理；空表示按 2 小时
- `shipmentConfirmationOrderSources` (`string[]`): 发货确认允许新建通知的订单来源白名单：MANUAL / API / EDI / SALES / WAREHOUSE / TRANSFER / PURCHASE_RETURN；空列表或不传表示不限制
- `advanceShipNoticeOrderSources` (`string[]`): 预先发货通知允许新建通知的订单来源白名单：MANUAL / API / EDI / SALES / WAREHOUSE / TRANSFER / PURCHASE_RETURN；空列表或不传表示不限制
- `shipmentConfirmationResendOnRevision` (`boolean`): 发货确认内容更正后是否重发：true 重发 / false 不重发，新版本只留存、需要时人工重发；空表示重发
- `advanceShipNoticeResendOnRevision` (`boolean`): 预先发货通知内容更正后是否重发：true 重发 / false 不重发，新版本只留存、需要时人工重发；空表示重发

#### `RetailerSkuMappingImportResponse`
零售商 SKU 映射 Excel 导入结果
- `total` (`int32`): 数据行数
- `created` (`int32`): 新建条数
- `overwritten` (`int32`): 改指向条数（勾选覆盖时）
- `unchanged` (`int32`): 与已有映射相同、不动的条数
- `conflict` (`int32`): 零售商货号已映射到别的商品、未勾选覆盖而跳过的条数
- `invalid` (`int32`): 有错跳过的条数
- `issues` (`RetailerSkuMappingImportResponse.Issue[]`): 需要处理的行（冲突与错误），按行号升序

#### `RetailerSkuMappingImportResponse.Issue`
需要处理的一行
- `rowNumber` (`int32`): Excel 行号
- `retailerSku` (`string`): 零售商货号
- `masterSku` (`string`): 我方 SKU
- `verdict` (`string`): 结论：CONFLICT 冲突跳过 / INVALID 有错跳过
- `message` (`string`): 原因（已按请求语言解析）

#### `RetailerSkuMappingResponse`
零售商 SKU 映射
- `id` (`string (int64)`): 零售商 SKU 映射
- `retailerId` (`string (int64)`): 零售商 id
- `retailerSku` (`string`): 零售商货号（原样）
- `masterVariantId` (`string (int64)`): 我方规格 id
- `variantSku` (`string`): 我方 SKU；规格已不存在时为空
- `productName` (`string`): 商品名
- `variantName` (`string`): 规格名
- `variantStatus` (`string`): 规格状态：ACTIVE / INACTIVE / DRAFT / ARCHIVED；规格已不存在时为空
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 更新时间

#### `RetailerSkuMappingSaveRequest`
零售商 SKU 映射新建 / 修改请求。
- `retailerSku*` (`string`): 长度: [0, 128]；零售商货号，去首尾空白后保存原样；同一零售商内不区分大小写、不能重复，如 I17
- `masterVariantId*` (`string (int64)`): 我方主数据规格 id；须是当前商户存在且未归档的规格，同一零售商内只能映射一次

#### `RetailerTargetsResponse`
零售商「仓库映射」可配的仓库响应。
- `warehouses` (`RetailerTargetsResponse.WarehouseItem[]`): 矩阵的仓库列头

#### `RetailerTargetsResponse.WarehouseItem`
installationCode 非空表示可尝试拉插件零售商候选（拉取本身 fail-soft）。
- `id` (`string (int64)`)
- `name` (`string`): 仓库名称
- `code` (`string`): 仓库编码
- `installationCode` (`string`): 该仓绑定的插件 installation 编码；非空表示可尝试拉插件零售商候选

#### `ShippingZone`
One entry of a location's service area (one country + an optional province list + optional postal code ranges). Code conventions (ISO codes are always stored, and translated into names through the geo dictionary for display): `country` —— ISO 3166-1 alpha-2 in upper case, for example `US` / `CN`；`provinces` —— list of ISO 3166-2 codes, for example `["CN-BJ"]` / `["US-CA","US-NV"]`; an empty list covers the whole country；`postalCodeRanges` —— list of postal code ranges that narrows the match further once country + province have matched; empty / null means no postal code restriction (province level coverage). Each entry takes one of two forms: a single postal code matched exactly (`"94105"`), or a purely numeric range (`"90001-90099"`, both ends inclusive, compared numerically, suited to US ZIP codes). Postal codes that are not purely numeric (Canadian alphanumeric codes, for instance) only support exact single-value matching. Examples: `{"country":"US","provinces":["US-CA"],"postalCodeRanges":["90001-90099","94105"]}` serves only California in the United States and only postal codes within 90001–90099 or equal to 94105; `{"country":"CN","provinces":[]}` serves all of China (any province, any postal code). When a location's shippingZones is an empty array as a whole, its service area is unrestricted. For the matching semantics see `LocationShippingZonePolicy`: the arguments are expected to be normalized ISO codes, and normalization (free-text address to code) is the caller's responsibility.
- `country` (`string`): country ISO alpha-2 code (upper case)
- `provinces` (`string[]`): list of province or state ISO 3166-2 codes; empty means the whole country
- `postalCodeRanges` (`string[]`): list of postal code ranges; empty / null means no postal code restriction (province level coverage)
