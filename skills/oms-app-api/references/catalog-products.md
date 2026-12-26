# 商品主数据、耗材、尺码表与缺货替代

> 涵盖：主商品(SPU)、主 SKU(Variant)、商品/仓库商品导入、商品视角库存、耗材、尺码表、图片代理、缺货替代规则。共 **64** 个端点、**93** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **缺货替代规则**（10）
  - `GET /app-api/v1/substitution-rules` — 按原商品分组列出全部替代规则（含停用），组内按先后
  - `POST /app-api/v1/substitution-rules` — 新建一个原商品的替代规则（原商品已有规则时拒绝）
  - `PUT /app-api/v1/substitution-rules/{originalVariantId}` — 整组保存一个原商品的替代商品：列表顺序即先后，列表里没有的删除
  - `DELETE /app-api/v1/substitution-rules/{originalVariantId}` — 删除一个原商品下的全部替代规则
  - `GET /app-api/v1/substitution-rules/setting` — 读取商户级替代规则设置（未设置过默认全关）
  - `PUT /app-api/v1/substitution-rules/setting` — 更新商户级替代规则设置（字段为空表示不动该开关）
  - `POST /app-api/v1/substitution-rules/simulate` — 替代试算：选中的销售单（最多 10 张）按现在确认会怎么承诺，不用替代与用替代各算一遍还没执行的部分；不跑分仓、不建单、不占库存、不落库
  - `DELETE /app-api/v1/substitution-rules/substitutes/{id}` — 删除单个替代商品
  - `PATCH /app-api/v1/substitution-rules/substitutes/{id}/enabled` — 启用 / 停用单个替代商品
  - `GET /app-api/v1/substitution-rules/variant-options` — 选品下拉候选：按 SKU、名称、条码搜启用的商品，带可售量，组套标出（不可选）
- **Catalog - Agent Image Proxy**（1）
  - `GET /app-api/v1/catalog/agent/images/proxy` — 代理拉取 DI 图片并按检测到的 Content-Type 输出（公开端点，免认证）
- **Catalog 仓库商品导入**（3）
  - `GET /app-api/v1/catalog/warehouse-item-imports` — 分页查询还能建成主数据的仓库商品（已建过主数据的不列）
  - `GET /app-api/v1/catalog/warehouse-item-imports/creatable-codes` — 「选择全部筛选结果」：当前筛选下还能建的编码（最多 1000 条，另给真实总数）
  - `POST /app-api/v1/catalog/warehouse-item-imports/create-master` — 为多选仓库商品创建主数据（单次 ≤200 条，逐行结果，失败不整体回滚）
- **Catalog 仓库映射例外**（1）
  - `GET /app-api/v1/catalog/warehouse-mapping-exceptions` — 分页列出一条仓库连接的商品映射例外，matched=true 时反过来列已配上的（都附摘要）
- **Catalog 插件扩展 / 概览**（2）
  - `GET /app-api/v1/catalog/plugin-extensions` — 查询当前 merchant 已装插件的字段扩展（按 scope 过滤）
  - `GET /app-api/v1/catalog/summary` — Catalog 主页 / 侧边栏 Badge 数据源
- **Catalog 尺码表**（9）
  - `GET /app-api/v1/catalog/products/{productId}/size-chart` — 获取商品尺码表
  - `PUT /app-api/v1/catalog/products/{productId}/size-chart` — 保存商品尺码表
  - `DELETE /app-api/v1/catalog/products/{productId}/size-chart` — 删除商品尺码表
  - `GET /app-api/v1/catalog/size-chart-templates` — 分页查询尺码表模板
  - `POST /app-api/v1/catalog/size-chart-templates` — 创建尺码表模板
  - `GET /app-api/v1/catalog/size-chart-templates/{id}` — 获取尺码表模板详情
  - `PUT /app-api/v1/catalog/size-chart-templates/{id}` — 更新尺码表模板
  - `DELETE /app-api/v1/catalog/size-chart-templates/{id}` — 删除尺码表模板
  - `GET /app-api/v1/catalog/size-chart-templates/active` — 查询启用尺码表模板
- **Catalog 耗材**（7）
  - `GET /app-api/v1/catalog/consumables` — 分页查询耗材
  - `POST /app-api/v1/catalog/consumables` — 创建耗材
  - `GET /app-api/v1/catalog/consumables/{id}` — 获取耗材及渠道别名
  - `PUT /app-api/v1/catalog/consumables/{id}` — 整体更新耗材及渠道别名
  - `DELETE /app-api/v1/catalog/consumables/{id}` — 删除耗材及渠道别名
  - `PUT /app-api/v1/catalog/consumables/{id}/status` — 启用或停用耗材
  - `GET /app-api/v1/catalog/consumables/summary` — 查询当前商户耗材汇总
- **Catalog 商品 Excel 导入**（2）
  - `POST /app-api/v1/catalog/product-imports/preview` — 上传试算：校验全部行，通过后暂存并返回批次号与编码冲突清单，不写商品数据
  - `GET /app-api/v1/catalog/product-imports/template` — 下载商品导入模板（表头按请求语言）
- **Catalog 商品视角库存**（4）
  - `GET /app-api/v1/catalog/master-products/sellable-quantities` — 批量按商品查 merchant 级可售量（商品列表/详情用；平台视角，未经渠道覆写与商品级三旋钮折算）
  - `GET /app-api/v1/catalog/variants/{variantId}/bundle-stock` — 查询组套的商户总可售套数与各仓套数
  - `GET /app-api/v1/catalog/variants/{variantId}/inventory` — 按 master variant 查所有 location 库存明细
  - `GET /app-api/v1/catalog/variants/inventory-summary` — 批量按 master variant 摘要库存（商品详情页用）
- **Catalog 主 Variant**（7）
  - `POST /app-api/v1/catalog/products/{productId}/variants` — 在指定 product 下追加 variant
  - `GET /app-api/v1/catalog/variants` — 跨 product 的 variant 分页查询
  - `GET /app-api/v1/catalog/variants/{id}` — Variant 详情
  - `PUT /app-api/v1/catalog/variants/{id}` — 更新 variant（乐观锁）
  - `POST /app-api/v1/catalog/variants/{id}/archive` — 归档 variant
  - `PATCH /app-api/v1/catalog/variants/{id}/locked-fields` — 锁/解锁 variant 字段
  - `POST /app-api/v1/catalog/variants/{id}/sync` — OUTBOUND 手动同步 —— MVP 禁用，Phase 2 开启
- **Catalog 主商品**（18）
  - `GET /app-api/v1/catalog/products` — 分页查询主商品
  - `POST /app-api/v1/catalog/products` — 创建主商品（含 N variants）
  - `GET /app-api/v1/catalog/products/{id}` — 主商品详情（含 variants 聚合）
  - `PUT /app-api/v1/catalog/products/{id}` — 更新主商品（乐观锁）
  - `DELETE /app-api/v1/catalog/products/{id}` — 删除商品与全部 SKU，不能恢复；启用中、有过单据、有库存或被引用时拒绝（乐观锁）
  - `POST /app-api/v1/catalog/products/{id}/archive` — 归档主商品与全部 SKU（解除渠道映射，保留仓库映射与单位）
  - `PUT /app-api/v1/catalog/products/{id}/bundle` — 原子更新组套商品、组套 SKU 与 BOM（乐观锁）
  - `GET /app-api/v1/catalog/products/{id}/deletion-check` — 商品能不能删除、被什么挡住，以及删除时会一起清掉什么
  - `POST /app-api/v1/catalog/products/{id}/disable` — 停用主商品与未归档的 SKU（乐观锁）
  - `POST /app-api/v1/catalog/products/{id}/enable` — 启用主商品与未归档的 SKU（草稿会检查必填项，乐观锁）
  - `PATCH /app-api/v1/catalog/products/{id}/locked-fields` — 锁/解锁主商品字段（乐观锁）
  - `POST /app-api/v1/catalog/products/{id}/restore` — 恢复归档商品与选中的 SKU，变为启用（乐观锁）
  - `GET /app-api/v1/catalog/products/{id}/restore-options` — 已归档的 SKU 哪些能恢复、不能恢复的原因
  - `GET /app-api/v1/catalog/products/{id}/status-impact` — 停用、归档前要提示的情况：在手库存、把它当组件的组套
  - `PUT /app-api/v1/catalog/products/{id}/variant-matrix` — 同步主商品与 SKU 矩阵（乐观锁）
  - `GET /app-api/v1/catalog/products/management-summary` — 商品管理列表统计
  - `POST /app-api/v1/catalog/products/quick-create-variant` — 快建商品（SIMPLE，直接启用，供销售订单手填商品流程使用）
  - `POST /app-api/v1/catalog/products/quick-create-variants` — 批量快建商品（单事务 N 条，任一失败全回滚，省 N × HTTP RTT）

## 接口详情

### 缺货替代规则

#### `GET /app-api/v1/substitution-rules` — 按原商品分组列出全部替代规则（含停用），组内按先后
- **Response** (`RespData.data`): `SubstitutionRuleGroupView[]`

#### `POST /app-api/v1/substitution-rules` — 新建一个原商品的替代规则（原商品已有规则时拒绝）
- **Body** (`application/json`, 必填): `SubstitutionRuleSaveRequest`
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/v1/substitution-rules/{originalVariantId}` — 整组保存一个原商品的替代商品：列表顺序即先后，列表里没有的删除
- **Path 参数**: `originalVariantId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SubstitutionRuleSaveRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/substitution-rules/{originalVariantId}` — 删除一个原商品下的全部替代规则
- **Path 参数**: `originalVariantId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/substitution-rules/setting` — 读取商户级替代规则设置（未设置过默认全关）
- **Response** (`RespData.data`): `SubstitutionSettingResponse`

#### `PUT /app-api/v1/substitution-rules/setting` — 更新商户级替代规则设置（字段为空表示不动该开关）
- **Body** (`application/json`, 必填): `SubstitutionSettingUpdateRequest`
- **Response** (`RespData.data`): `SubstitutionSettingResponse`

#### `POST /app-api/v1/substitution-rules/simulate` — 替代试算：选中的销售单（最多 10 张）按现在确认会怎么承诺，不用替代与用替代各算一遍还没执行的部分；不跑分仓、不建单、不占库存、不落库
- **Body** (`application/json`, 必填): `SubstitutionSimulateRequest`
- **Response** (`RespData.data`): `SubstitutionSimulationView[]`

#### `DELETE /app-api/v1/substitution-rules/substitutes/{id}` — 删除单个替代商品
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `PATCH /app-api/v1/substitution-rules/substitutes/{id}/enabled` — 启用 / 停用单个替代商品
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**: `enabled*` (`boolean`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/substitution-rules/variant-options` — 选品下拉候选：按 SKU、名称、条码搜启用的商品，带可售量，组套标出（不可选）
- **Query 参数**: `keyword` (`string`)
- **Response** (`RespData.data`): `SubstitutionVariantView[]`

### Catalog - Agent Image Proxy

#### `GET /app-api/v1/catalog/agent/images/proxy` — 代理拉取 DI 图片并按检测到的 Content-Type 输出（公开端点，免认证）
- **请求说明**: 公开端点（免 `Authorization` / `x-tenant-id` / `x-merchant-id`）；响应带 `Cache-Control: no-store`；非法 `src` 返回 `HTTP 400`、上游异常返回 `HTTP 502` 或透传上游状态码（空体，非 `RespData`）
- **Query 参数**: `src*` (`string`)
- **Response**: 图片二进制流（inline，`Content-Type` 按实际图片类型返回）（非 `RespData` 信封）

### Catalog 仓库商品导入

#### `GET /app-api/v1/catalog/warehouse-item-imports` — 分页查询还能建成主数据的仓库商品（已建过主数据的不列）
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`): 关键词，命中仓库商品编码或商品名
  - `locationId` (`string (int64)`): 只看某个仓库下可见的商品
  - `installationCode` (`string`): 只看某条仓库连接名下的商品；与 locationId 同传时取交集
- **Response** (`RespData.data`): `RespPage<WarehouseItemImportItemResponse>`

#### `GET /app-api/v1/catalog/warehouse-item-imports/creatable-codes` — 「选择全部筛选结果」：当前筛选下还能建的编码（最多 1000 条，另给真实总数）
- **Query 参数**:
  - `keyword` (`string`): 关键词，命中仓库商品编码或商品名
  - `locationId` (`string (int64)`): 只看某个仓库下可见的商品
  - `installationCode` (`string`): 只看某条仓库连接名下的商品；与 locationId 同传时取交集
- **Response** (`RespData.data`): `WarehouseItemCreatableCodesResponse`

#### `POST /app-api/v1/catalog/warehouse-item-imports/create-master` — 为多选仓库商品创建主数据（单次 ≤200 条，逐行结果，失败不整体回滚）
- **Body** (`application/json`, 必填): `WarehouseItemCreateMasterRequest`
- **Response** (`RespData.data`): `WarehouseItemImportRowResponse[]`

### Catalog 仓库映射例外

#### `GET /app-api/v1/catalog/warehouse-mapping-exceptions` — 分页列出一条仓库连接的商品映射例外，matched=true 时反过来列已配上的（都附摘要）
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `installationCode*` (`string`)
  - `keyword` (`string`)
  - `matched` (`boolean`)
- **Response** (`RespData.data`): `WarehouseMappingExceptionPageResponse`

### Catalog 插件扩展 / 概览

#### `GET /app-api/v1/catalog/plugin-extensions` — 查询当前 merchant 已装插件的字段扩展（按 scope 过滤）
- **Query 参数**: `scope*` (`string`)
- **Response** (`RespData.data`): `PluginExtensionResponse[]`

#### `GET /app-api/v1/catalog/summary` — Catalog 主页 / 侧边栏 Badge 数据源
- **Response** (`RespData.data`): `CatalogSummaryResponse`

### Catalog 尺码表

#### `GET /app-api/v1/catalog/products/{productId}/size-chart` — 获取商品尺码表
- **Path 参数**: `productId*` (`string (int64)`)
- **Response** (`RespData.data`): `MasterProductSizeChartResponse`

#### `PUT /app-api/v1/catalog/products/{productId}/size-chart` — 保存商品尺码表
- **Path 参数**: `productId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `MasterProductSizeChartUpsertRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `DELETE /app-api/v1/catalog/products/{productId}/size-chart` — 删除商品尺码表
- **Path 参数**: `productId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/catalog/size-chart-templates` — 分页查询尺码表模板
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`)
  - `status` (`string`)
  - `categoryId` (`string (int64)`)
- **Response** (`RespData.data`): `RespPage<CatalogSizeChartTemplateResponse>`

#### `POST /app-api/v1/catalog/size-chart-templates` — 创建尺码表模板
- **Body** (`application/json`, 必填): `CatalogSizeChartTemplateCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/catalog/size-chart-templates/{id}` — 获取尺码表模板详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CatalogSizeChartTemplateResponse`

#### `PUT /app-api/v1/catalog/size-chart-templates/{id}` — 更新尺码表模板
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CatalogSizeChartTemplateUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/catalog/size-chart-templates/{id}` — 删除尺码表模板
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/catalog/size-chart-templates/active` — 查询启用尺码表模板
- **Query 参数**:
  - `keyword` (`string`)
  - `limit` (`int32`)
  - `categoryId` (`string (int64)`)
- **Response** (`RespData.data`): `CatalogSizeChartTemplateResponse[]`

### Catalog 耗材

#### `GET /app-api/v1/catalog/consumables` — 分页查询耗材
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`)
  - `type` (`string`)
  - `status` (`string`)
- **Response** (`RespData.data`): `RespPage<CatalogConsumableResponse>`

#### `POST /app-api/v1/catalog/consumables` — 创建耗材
- **Body** (`application/json`, 必填): `CatalogConsumableSaveRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/catalog/consumables/{id}` — 获取耗材及渠道别名
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CatalogConsumableDetailResponse`

#### `PUT /app-api/v1/catalog/consumables/{id}` — 整体更新耗材及渠道别名
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CatalogConsumableSaveRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/catalog/consumables/{id}` — 删除耗材及渠道别名
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/v1/catalog/consumables/{id}/status` — 启用或停用耗材
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CatalogConsumableStatusRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/catalog/consumables/summary` — 查询当前商户耗材汇总
- **Response** (`RespData.data`): `CatalogConsumableSummaryResponse`

### Catalog 商品 Excel 导入

#### `POST /app-api/v1/catalog/product-imports/preview` — 上传试算：校验全部行，通过后暂存并返回批次号与编码冲突清单，不写商品数据
- **请求说明**: 仅试算校验不落库；正式导入需将预览得到的导入文件提交至 `POST /app-api/v1/tasks`（`taskType: CATALOG_PRODUCT_EXCEL_IMPORT`，见 `platform-ops.md`）
- **Body** (`multipart/form-data`, 必填):
  - `file*` (`file (binary)`)
- **Response** (`RespData.data`): `ProductImportPreviewResponse`

#### `GET /app-api/v1/catalog/product-imports/template` — 下载商品导入模板（表头按请求语言）
- **Response**: Excel 模板（`.xlsx`）二进制流（非 `RespData` 信封）

### Catalog 商品视角库存

#### `GET /app-api/v1/catalog/master-products/sellable-quantities` — 批量按商品查 merchant 级可售量（商品列表/详情用；平台视角，未经渠道覆写与商品级三旋钮折算）
- **Query 参数**: `productIds*` (`string (int64)[]`, repeat-key)
- **Response** (`RespData.data`): `MasterVariantInventoryQueryApplicationService.ProductSellable[]`

#### `GET /app-api/v1/catalog/variants/{variantId}/bundle-stock` — 查询组套的商户总可售套数与各仓套数
- **Path 参数**: `variantId*` (`string (int64)`)
- **Response** (`RespData.data`): `MasterVariantInventoryQueryApplicationService.BundleStock`

#### `GET /app-api/v1/catalog/variants/{variantId}/inventory` — 按 master variant 查所有 location 库存明细
- **Path 参数**: `variantId*` (`string (int64)`)
- **Response** (`RespData.data`): `LocationItemInventoryView[]`

#### `GET /app-api/v1/catalog/variants/inventory-summary` — 批量按 master variant 摘要库存（商品详情页用）
- **Query 参数**: `variantIds*` (`string (int64)[]`, repeat-key)
- **Response** (`RespData.data`): `map<string, LocationItemInventoryView[]>`

### Catalog 主 Variant

#### `POST /app-api/v1/catalog/products/{productId}/variants` — 在指定 product 下追加 variant
- **Path 参数**: `productId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `MasterVariantCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/catalog/variants` — 跨 product 的 variant 分页查询
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`)
  - `productId` (`string (int64)`)
  - `status` (`string`): 变体状态过滤；传 ACTIVE 时还要求所属商品为 ACTIVE，即只返回可用于业务单据的变体
  - `ids` (`string (int64)[]`): repeat-key
- **Response** (`RespData.data`): `RespPage<MasterVariantListItemResponse>`

#### `GET /app-api/v1/catalog/variants/{id}` — Variant 详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `MasterVariantDetailResponse`

#### `PUT /app-api/v1/catalog/variants/{id}` — 更新 variant（乐观锁）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `MasterVariantUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/catalog/variants/{id}/archive` — 归档 variant
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `PATCH /app-api/v1/catalog/variants/{id}/locked-fields` — 锁/解锁 variant 字段
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `LockedFieldsPatchRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/catalog/variants/{id}/sync` — OUTBOUND 手动同步 —— MVP 禁用，Phase 2 开启
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

### Catalog 主商品

#### `GET /app-api/v1/catalog/products` — 分页查询主商品
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`)
  - `status` (`string`)
  - `statusList` (`string[]`): repeat-key
  - `brandName` (`string`)
  - `categoryId` (`string (int64)`)
  - `categoryName` (`string`)
  - `productType` (`string`)
  - `productClass` (`string`)
- **Response** (`RespData.data`): `RespPage<MasterProductListItemResponse>`

#### `POST /app-api/v1/catalog/products` — 创建主商品（含 N variants）
- **Body** (`application/json`, 必填): `MasterProductCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/catalog/products/{id}` — 主商品详情（含 variants 聚合）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `MasterProductDetailResponse`

#### `PUT /app-api/v1/catalog/products/{id}` — 更新主商品（乐观锁）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `MasterProductUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/catalog/products/{id}` — 删除商品与全部 SKU，不能恢复；启用中、有过单据、有库存或被引用时拒绝（乐观锁）
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**: `version*` (`int32`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/catalog/products/{id}/archive` — 归档主商品与全部 SKU（解除渠道映射，保留仓库映射与单位）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/v1/catalog/products/{id}/bundle` — 原子更新组套商品、组套 SKU 与 BOM（乐观锁）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `MasterProductBundleUpdateRequest`
- **Response** (`RespData.data`): `MasterProductDetailResponse`

#### `GET /app-api/v1/catalog/products/{id}/deletion-check` — 商品能不能删除、被什么挡住，以及删除时会一起清掉什么
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `ProductDeletionCheckResult`

#### `POST /app-api/v1/catalog/products/{id}/disable` — 停用主商品与未归档的 SKU（乐观锁）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `MasterProductVersionRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/catalog/products/{id}/enable` — 启用主商品与未归档的 SKU（草稿会检查必填项，乐观锁）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `MasterProductVersionRequest`
- **Response** (`RespData.data`): `boolean`

#### `PATCH /app-api/v1/catalog/products/{id}/locked-fields` — 锁/解锁主商品字段（乐观锁）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `LockedFieldsPatchRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/catalog/products/{id}/restore` — 恢复归档商品与选中的 SKU，变为启用（乐观锁）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `MasterProductRestoreRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/catalog/products/{id}/restore-options` — 已归档的 SKU 哪些能恢复、不能恢复的原因
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `ProductRestoreOptionsResult`

#### `GET /app-api/v1/catalog/products/{id}/status-impact` — 停用、归档前要提示的情况：在手库存、把它当组件的组套
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `ProductStatusImpactResult`

#### `PUT /app-api/v1/catalog/products/{id}/variant-matrix` — 同步主商品与 SKU 矩阵（乐观锁）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `MasterProductVariantMatrixSyncRequest`
- **Response** (`RespData.data`): `MasterProductDetailResponse`

#### `GET /app-api/v1/catalog/products/management-summary` — 商品管理列表统计
- **Response** (`RespData.data`): `MasterProductManagementSummaryResponse`

#### `POST /app-api/v1/catalog/products/quick-create-variant` — 快建商品（SIMPLE，直接启用，供销售订单手填商品流程使用）
- **Body** (`application/json`, 必填): `CatalogQuickCreateRequest`
- **Response** (`RespData.data`): `CatalogQuickCreateResult`

#### `POST /app-api/v1/catalog/products/quick-create-variants` — 批量快建商品（单事务 N 条，任一失败全回滚，省 N × HTTP RTT）
- **Body** (`application/json`, 必填): `CatalogQuickCreateRequest[]`
- **Response** (`RespData.data`): `CatalogQuickCreateResult[]`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `BundleBomComponentRequest`
目标 BOM 组件列表
- `componentVariantId*` (`string (int64)`): 组件 variant ID
- `quantity*` (`int32`): 范围: >= 1；组件数量
- `omsUomId*` (`string (int64)`): 组件 SKU 自身的 OMS 单位 ID

#### `BundleBomLineResponse`
BOM 明细列表
- `componentVariantId` (`string (int64)`): 组件 variant ID
- `componentSku` (`string`): 组件 SKU 编码
- `componentName` (`string`): 组件名称
- `quantity` (`int32`): 数量
- `omsUomId` (`string (int64)`): 所选 OMS 单位 ID；历史 BOM 行为空
- `omsUomCode` (`string`): 当前所选组件 OMS 单位编码；历史 BOM 行按基准单位展示
- `baseUomCode` (`string`): 当前组件基准单位编码；历史 BOM 行无基准记录时按 EA 展示
- `quantityInBase` (`number`): 当前一个所选单位折合的基准数量；历史 BOM 行固定为 1
- `costPrice` (`number`): 组件成本价
- `currency` (`string`): 组件成本币种
- `imageUrl` (`string`): 组件图片
- `sortOrder` (`int32`): 排序

#### `BundleBomRequest`
组套 BOM 配置，仅 productClass=BUNDLE 时需要
- `components*` (`BundleBomComponentRequest[]`): BOM 组件列表
- `allowComponentSubstitution` (`boolean`): 是否允许组件按组件自己的替代规则补：组件缺货时用替代商品补，一套里可混发，凑成整套才分；不传按不允许

#### `BundleBomResponse`
组套 BOM 配置，仅 productClass=BUNDLE 时返回
- `bomId` (`string (int64)`): BOM ID
- `bomVersion` (`int32`): BOM 版本号
- `status` (`string`): BOM 状态
- `version` (`int32`): 乐观锁版本号
- `lines` (`BundleBomLineResponse[]`): BOM 明细列表
- `allowComponentSubstitution` (`boolean`): 是否允许组件按组件自己的替代规则补

#### `BundleBomUpdateRequest`
BOM 配置
- `bomId` (`string (int64)`): 当前 ACTIVE BOM ID；无现存 BOM 时为空
- `bomVersion` (`int32`): 当前 BOM 业务版本；无现存 BOM 时为空
- `version` (`int32`): 当前 BOM 乐观锁版本；无现存 BOM 时为空
- `components*` (`BundleBomComponentRequest[]`): 目标 BOM 组件列表
- `allowComponentSubstitution` (`boolean`): 是否允许组件按组件自己的替代规则补；不传保持原值。只改它不会生成新的 BOM 版本

#### `CatalogConsumableDetailResponse`
- `id` (`string (int64)`)
- `consumableNo` (`string`)
- `name` (`string`)
- `type` (`string`)
- `length` (`number`)
- `width` (`number`)
- `height` (`number`)
- `dimensionUom` (`string`)
- `weight` (`number`)
- `weightUom` (`string`)
- `unit` (`string`)
- `unitCost` (`number`)
- `currency` (`string`)
- `supplierName` (`string`)
- `status` (`string`)
- `remark` (`string`)
- `createTime` (`string (date-time)`)
- `updateTime` (`string (date-time)`)
- `aliases` (`CatalogConsumableDetailResponse.Alias[]`)

#### `CatalogConsumableDetailResponse.Alias`
- `salesChannelId` (`string (int64)`)
- `aliasNo` (`string`)
- `aliasName` (`string`)
- `remark` (`string`)
- `channelName` (`string`)
- `channelCode` (`string`)
- `pluginCode` (`string`)
- `available` (`boolean`)

#### `CatalogConsumableResponse`
- `id` (`string (int64)`)
- `consumableNo` (`string`)
- `name` (`string`)
- `type` (`string`)
- `length` (`number`)
- `width` (`number`)
- `height` (`number`)
- `dimensionUom` (`string`)
- `weight` (`number`)
- `weightUom` (`string`)
- `unit` (`string`)
- `unitCost` (`number`)
- `currency` (`string`)
- `supplierName` (`string`)
- `status` (`string`)
- `remark` (`string`)
- `createTime` (`string (date-time)`)
- `updateTime` (`string (date-time)`)

#### `CatalogConsumableSaveRequest`
创建或整体更新耗材；长宽高和重量必填，成本、供应商、备注 null 表示清空，编号不可编辑。
- `name*` (`string`): 长度: [0, 256]
- `type*` (`string`): 长度: [0, 32]
- `length*` (`number`): 范围: >= 0
- `width*` (`number`): 范围: >= 0
- `height*` (`number`): 范围: >= 0
- `dimensionUom*` (`string`): 长度: [0, 32]
- `weight*` (`number`): 范围: >= 0
- `weightUom*` (`string`): 长度: [0, 32]
- `unit*` (`string`): 长度: [0, 32]
- `unitCost` (`number`): 范围: >= 0
- `currency*` (`string`): 长度: [0, 32]
- `supplierName` (`string`): 长度: [0, 256]
- `status*` (`string`): 长度: [0, 32]
- `remark` (`string`): 长度: [0, 1000]
- `aliases*` (`CatalogConsumableSaveRequest.Alias[]`)

#### `CatalogConsumableSaveRequest.Alias`
- `salesChannelId*` (`string (int64)`)
- `aliasNo` (`string`): 长度: [0, 128]
- `aliasName` (`string`): 长度: [0, 256]
- `remark` (`string`): 长度: [0, 1000]

#### `CatalogConsumableStatusRequest`
- `status*` (`string`): 格式: `ACTIVE|INACTIVE`

#### `CatalogConsumableSummaryResponse`
- `total` (`int64 (number | string)`)
- `activeCount` (`int64 (number | string)`)
- `typeCount` (`int64 (number | string)`)

#### `CatalogQuickCreateRequest`
销售订单"手填商品"快建入参。 前端在用户提交订单前，对每个未绑定 master_variant 的行单独调一次本端点 拿到 master_variant_id 再带进 SO 创建请求。建好的商品直接启用。
- `sku*` (`string`): 长度: [0, 128]；SKU——variant.sku 与 product.code 都取此值
- `name*` (`string`): 长度: [0, 255]；商品名——同时用作 product.name 与 variant.name
- `basePrice` (`number`): 默认价格
- `currency` (`string`): 长度: [0, 8]；币种（ISO 4217）

#### `CatalogQuickCreateResult`
"手动建单快建商品"成功后回传给调用方的最小结果。 前端拿到 `masterVariantId` 后带进销售订单创建请求写入订单行的 master_variant_id， 同时把 `sku` / `name` / `basePrice` 作为快照写到订单行的对应快照列， 保证后续 catalog 改名/调价不会冲掉历史订单的展示。
- `masterProductId` (`string (int64)`): 新建 master_product 的 ID
- `masterVariantId` (`string (int64)`): 新建 master_variant 的 ID——sales 订单行的 master_variant_id 取此值
- `sku` (`string`): 回显新建规格的 SKU
- `name` (`string`): 回显新建规格的商品名
- `basePrice` (`number`): 回显基础售价，请求未传时为 null

#### `CatalogSizeChartTemplateCreateRequest`
- `templateCode*` (`string`): 模板编码，同一商户下唯一
- `templateName*` (`string`): 模板名称
- `categoryId` (`string (int64)`): 适用 OMS 类目 ID，可为空
- `unitSystem` (`string`): 单位体系：METRIC / IMPERIAL
- `defaultUnit` (`string`): 默认测量单位
- `status` (`string`): 状态：ACTIVE / INACTIVE
- `remark` (`string`): 备注
- `externalMapping` (`map<string, object>`): 外部平台尺码模板映射 JSON
- `dimensions*` (`CatalogSizeChartTemplateDimensionRequest[]`): 测量项列表

#### `CatalogSizeChartTemplateDimensionRequest`
测量项列表
- `id` (`string (int64)`): 测量项 ID，更新时传入
- `dimensionCode*` (`string`): 测量项编码，同一模板内唯一
- `dimensionName*` (`string`): 测量项名称
- `unit` (`string`): 测量单位，未填时使用模板默认单位
- `valueType` (`string`): 值类型：NUMBER / RANGE / TEXT
- `requiredFlag` (`int32`): 是否必填：0 / 1
- `sortOrder` (`int32`): 排序值，越小越靠前
- `externalMapping` (`map<string, object>`): 外部平台测量项映射 JSON

#### `CatalogSizeChartTemplateDimensionResponse`
测量项列表
- `id` (`string (int64)`): 测量项 ID
- `templateId` (`string (int64)`): 尺码表模板 ID
- `dimensionCode` (`string`): 测量项编码
- `dimensionName` (`string`): 测量项名称
- `unit` (`string`): 测量单位
- `valueType` (`string`): 值类型
- `requiredFlag` (`int32`): 是否必填
- `sortOrder` (`int32`): 排序值
- `externalMapping` (`map<string, object>`): 外部平台测量项映射 JSON

#### `CatalogSizeChartTemplateResponse`
- `id` (`string (int64)`): 模板 ID
- `templateCode` (`string`): 模板编码
- `templateName` (`string`): 模板名称
- `categoryId` (`string (int64)`): 适用 OMS 类目 ID
- `unitSystem` (`string`): 单位体系
- `defaultUnit` (`string`): 默认测量单位
- `status` (`string`): 状态
- `remark` (`string`): 备注
- `externalMapping` (`map<string, object>`): 外部平台尺码模板映射 JSON
- `dimensions` (`CatalogSizeChartTemplateDimensionResponse[]`): 测量项列表
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 更新时间

#### `CatalogSizeChartTemplateUpdateRequest`
- `templateCode*` (`string`): 模板编码，同一商户下唯一
- `templateName*` (`string`): 模板名称
- `categoryId` (`string (int64)`): 适用 OMS 类目 ID，可为空
- `unitSystem` (`string`): 单位体系：METRIC / IMPERIAL
- `defaultUnit` (`string`): 默认测量单位
- `status` (`string`): 状态：ACTIVE / INACTIVE
- `remark` (`string`): 备注
- `externalMapping` (`map<string, object>`): 外部平台尺码模板映射 JSON
- `dimensions*` (`CatalogSizeChartTemplateDimensionRequest[]`): 测量项列表

#### `CatalogSummaryResponse`
Catalog Summary 响应（端点 #22）—— 主页 / 侧边栏 Badge 数据源。
- `syncErrorCount` (`int64 (number | string)`): 同步失败 listing 数（sync_state=ERROR）

#### `ChannelMountSummaryResponse`
渠道挂载摘要
- `linkId` (`string (int64)`): 映射行 ID（master_variant_channel_listing.id，双形态均有，前端匹配与列表 key 用）
- `masterVariantId` (`string (int64)`): 本地 SKU ID
- `masterVariantSku` (`string`): 本地 SKU
- `channelListingId` (`string (int64)`): 渠道 listing ID
- `sourceChannel` (`string`): 来源渠道大类
- `sourceChannelCode` (`string`): 来源渠道具体编码
- `syncState` (`string`): 渠道同步状态
- `salesChannelId` (`string (int64)`): 归属销售渠道 ID
- `listingRole` (`string`): 渠道商品层级
- `parentChannelListingId` (`string (int64)`): 父级渠道 listing ID
- `externalProductId` (`string`): 平台侧 product ID
- `externalGroupId` (`string`): 平台侧中间层 ID
- `externalGroupCode` (`string`): 平台侧中间层编码
- `externalVariantId` (`string`): 平台侧 variant ID
- `channelSku` (`string`): 渠道 SKU
- `listingTitle` (`string`): 渠道商品标题
- `salesChannelName` (`string`): 销售渠道名称
- `salesChannelCode` (`string`): 销售渠道编码
- `source` (`string`): 关联来源

#### `LocationItemInventoryView`
库存项跨上下文只读视图。 跨上下文消费方（catalog 商品视角反查、未来其它编排者）通过 `LocationItemInventoryQueryApi` 拿到本视图，不应直接 import `inventory.domain.model.LocationItemInventoryDO` / `LocationItemDO`。 字段集对应 `inventory.interfaces.response.LocationItemInventoryResponse`； 数量字段命名带 `BaseQty` 后缀（单位 base UOM）；location 名 / item 元数据 / UOM 由 ApiImpl 内部 enrich 后填入，调用方拿到时即可直接展示。 字段说明： `id` — location_item_inventory 主键；`locationItemId` — location_item.id（雪花，String 防精度丢失）；`locationId` / `locationName` — location 主键 + 展示名；`externalItemId` — location_item.external_item_id（例 ITEM-10079941）；`externalItemCode` — location_item.external_item_code（= warehouseSku 文本）；`itemName` — location_item.name；`baseUomCode` / `baseUomName` / `uomOptions` — UOM 元数据， 前端据此渲染原始 UOM ↔ base UOM 的换算展示；`onHandBaseQty` = available + wmsReserved + omsAllocated + damaged + hold；`wmsReservedBaseQty` 仓库占用、`omsAllocatedBaseQty` 全类型开放出库单派生占用， 两个独立预占桶
- `id` (`string (int64)`): 库存余额行主键（location_item_inventory.id）
- `locationItemId` (`string`): Location Item 主键（location_item.id），雪花 ID 以 String 传输防精度丢失
- `locationId` (`string (int64)`): OMS 仓库 ID
- `locationName` (`string`): 仓库展示名
- `externalItemId` (`string`): 来源系统 item ID，例 ITEM-10079941
- `externalItemCode` (`string`): 来源系统 item code（= warehouseSku 文本）
- `itemName` (`string`): 商品展示名
- `baseUomCode` (`string`): 基准 UOM 编码，例 EA1.0
- `baseUomName` (`string`): 基准 UOM 展示名，例 EA / Each
- `uomOptions` (`string`): 可选 UOM 列表 JSON，结构 [{uomCode, name, baseQty, isBaseUom, isDefaultUom}, ...]
- `onHandBaseQty` (`number`): 在仓总量（base UOM）= 可用 + 仓库占用 + OMS 派生占用 + 残次 + 冻结
- `availableBaseQty` (`number`): 物理可用量（base UOM，物化列窄口径原值），过占时为负表示欠账缺口。 渠道域推送链继续消费本字段；履约与展示域应改读 effectiveAvailableBaseQty
- `effectiveAvailableBaseQty` (`number`): 按 merchant 可用口径规则读时求值的可用量（base UOM）。 默认口径下与 availableBaseQty 恒等；分仓 / 派单 / 展示消费本字段
- `warehousePhysicalBaseQty` (`number`): 仓库物理量（base UOM）：merchant 公式**摘掉「OMS 派生占用」 减项**后求值，其余减项跟随 merchant 配置。语义是「允许抢占 其他单已占住、但仓库还没真正动过的货」——OMS 派生占用只表示单据已建、 未必已拣，摘掉它算出的量等于仓库侧可用量口径。分仓策略步按库存口径 档位降级时消费本字段（issue #1726）
- `wmsReservedBaseQty` (`number`): 仓库报告的物理占用（base UOM）
- `omsAllocatedBaseQty` (`number`): OMS 侧全类型开放出库单派生占用（base UOM）
- `damagedBaseQty` (`number`): 残次量（base UOM）
- `holdBaseQty` (`number`): 冻结量（base UOM）
- `inTransitBaseQty` (`number`): 预计入库在途（base UOM）：开放入库单 Σ max(预计量 − 实收量, 0)， 不参与 available 物化列（该列固定窄口径）；是否计入 effectiveAvailableBaseQty / 可售由对应口径的 IN_TRANSIT 加项决定 （默认均不计入；计入时 effectiveAvailableBaseQty 可大于 onHandBaseQty）
- `lastSyncedAt` (`string (date-time)`): 本行最近一次被聚合刷新的时间

#### `LockedFieldsPatchRequest`
locked_fields 字段锁补丁请求（master_product / master_variant 共用）。 { "add": ["name", "brand"], "remove": ["description"], "version": 3 } 语义：先做 remove，再做 add；最终 lockedFields = (existing - remove) ∪ add。 必须带 version（乐观锁），失败抛 CATALOG_OPTIMISTIC_LOCK_FAILED 409。
- `add` (`string[]`): 要新增到锁定列表的字段名集合
- `remove` (`string[]`): 要从锁定列表移除的字段名集合
- `version*` (`int32`): 乐观锁版本号

#### `MasterProductBundleUpdateRequest`
组套商品聚合更新请求。 一次提交原子更新商品主数据、唯一 BUNDLE variant 与 BOM。
- `name` (`string`): 商品名
- `description` (`string`): 默认描述
- `brandId` (`string (int64)`)
- `consumableIds` (`string (int64)[]`): 商品耗材 ID 列表，省略或 null 保留原关联，空列表清空，重复 ID 只计一次
- `brandName` (`string`): 品牌名称，可自由录入
- `categoryId` (`string (int64)`)
- `categoryName` (`string`): 类目冗余名称，仅兼容随 ID 传入；不能单独用自由文本归类
- `clearCategory` (`boolean`): 仅 true 表示主动清空类目；不可与 categoryId 同时传入
- `status` (`string`): 状态：DRAFT / ACTIVE / INACTIVE；启用过的不能退回 DRAFT，草稿不能直接改成 INACTIVE；归档、恢复走单独的接口
- `productType` (`string`): 产品类型：PHYSICAL_PRODUCT / VIRTUAL_PRODUCT / SERVICE_PRODUCT / GIFT_PRODUCT / SAMPLE_PRODUCT / MATERIAL_PRODUCT / OTHER
- `customProductType` (`string`): 自定义产品类型名称，仅 productType=OTHER 时填写
- `keywords` (`string[]`): 商品关键词/标签数组
- `barcode` (`string`): SPU 级条码
- `imageUrls` (`string[]`): 商品图片 URL 数组，最多 15 张，第一张作为商品主图；null 表示不修改，空数组表示清空
- `uomCode` (`string`): 基础计量单位：EA / CS / PL / KG 等
- `options` (`map<string, object>[]`): options 维度定义
- `attributes` (`map<string, object>[]`): 商品级通用属性数组，不用于 SKU 变体轴
- `customAttributes` (`map<string, object>`): 扩展属性
- `extraAttributes` (`map<string, object>`): 扩展 JSON
- `dynamicFields` (`map<string, object>`): 动态字段，只保存通用商品结构之外的渠道特殊要求
- `remark` (`string`): 备注
- `clearFields` (`string[]`): 需要显式清空的字段名；普通字段 null 仍表示不修改
- `version*` (`int32`): 乐观锁版本号
- `bundleVariant*` (`MasterProductBundleVariantUpdateRequest`): 唯一 BUNDLE variant
- `bundleBom*` (`BundleBomUpdateRequest`): BOM 配置

#### `MasterProductBundleVariantUpdateRequest`
唯一 BUNDLE variant
- `id*` (`string (int64)`): BUNDLE variant ID
- `version*` (`int32`): 乐观锁版本
- `sku` (`string`): SKU 编码；null 表示不修改
- `name` (`string`): 名称
- `barcode` (`string`): 条码
- `uomCode` (`string`): 销售单位
- `weight` (`number`): 重量
- `weightUom` (`string`): 重量单位
- `length` (`number`): 长
- `width` (`number`): 宽
- `height` (`number`): 高
- `dimensionUom` (`string`): 尺寸单位
- `basePrice` (`number`): 销售价
- `costPrice` (`number`): 成本价
- `currency` (`string`): 币种
- `clearFields` (`string[]`): 需要显式清空的字段
- `warehouseAttributes` (`VariantWarehouseAttributesRequest`): 仓储属性，整组提交：给了就整组覆盖（组内字段为 null = 未设置），不给则不动

#### `MasterProductCreateRequest`
创建 MasterProduct 请求（含 N variants 一次性提交）。 商品 + variants 在单事务内落库。
- `code*` (`string`): 商品编码，merchant 内唯一
- `name*` (`string`): 商品名
- `description` (`string`): 默认描述（富文本）
- `brandId` (`string (int64)`): 品牌 ID（可空）
- `consumableIds` (`string (int64)[]`): 商品耗材 ID 列表，省略或 null 保留原关联，空列表清空，重复 ID 只计一次
- `brandName` (`string`): 品牌名称，可自由录入
- `productClass*` (`string`): 商品分类：SIMPLE / VARIATION_PARENT
- `productType` (`string`): 产品类型：PHYSICAL_PRODUCT / VIRTUAL_PRODUCT / SERVICE_PRODUCT / GIFT_PRODUCT / SAMPLE_PRODUCT / MATERIAL_PRODUCT / OTHER
- `customProductType` (`string`): 自定义产品类型名称，仅 productType=OTHER 时填写
- `keywords` (`string[]`): 商品关键词/标签数组
- `barcode` (`string`): SPU 级条码
- `imageUrls` (`string[]`): 商品图片 URL 数组，最多 15 张，第一张作为商品主图
- `uomCode` (`string`): 基础计量单位：EA / CS / PL / KG 等
- `categoryId` (`string (int64)`): 有效系统类目 ID，可空；不默认归入其他
- `categoryName` (`string`): 类目冗余名称，仅兼容随 ID 传入；名称以后端标准类目为准
- `familyId` (`string (int64)`): 商品类型 ID；为空表示不使用模板的自由模式
- `status` (`string`): 状态：DRAFT / ACTIVE，为空默认 DRAFT；新建不能直接停用
- `options` (`map<string, object>[]`): options 维度定义（≤ 3 个），SIMPLE 商品可空
- `attributes` (`map<string, object>[]`): 商品级通用属性数组，不用于 SKU 变体轴
- `customAttributes` (`map<string, object>`): 扁平扩展属性（插件扩展字段汇总）
- `extraAttributes` (`map<string, object>`): 扩展 JSON
- `dynamicFields` (`map<string, object>`): 动态字段，只保存通用商品结构之外的渠道特殊要求
- `remark` (`string`): 备注
- `variants*` (`MasterVariantCreateRequest[]`): variants 集合（至少 1 个）
- `bundleBom` (`BundleBomRequest`): 组套 BOM 配置，仅 productClass=BUNDLE 时需要

#### `MasterProductDetailResponse`
MasterProduct 详情响应。 包含 variants 聚合 + locked_fields 全量回显。 Stage 2 暂不返回 channelListingCount / activePluginExtensions（留给 Stage 4/5 接入插件后补）。
- `id` (`string (int64)`): 商品 ID
- `code` (`string`): 业务编码
- `name` (`string`): 商品名
- `description` (`string`): 默认描述
- `brandId` (`string (int64)`): 品牌 ID
- `consumableIds` (`string (int64)[]`): 商品耗材 ID 列表，省略或 null 保留原关联，空列表清空，重复 ID 只计一次
- `brandName` (`string`): 品牌名称
- `productClass` (`string`): 商品分类
- `productType` (`string`): 产品类型
- `customProductType` (`string`): 自定义产品类型名称
- `keywords` (`string[]`): 商品关键词/标签数组
- `barcode` (`string`): SPU 级条码
- `imageUrls` (`string[]`): 商品图片 URL 数组，最多 15 张，第一张作为商品主图
- `source` (`string`): 商品来源
- `uomCode` (`string`): 基础计量单位
- `categoryId` (`string (int64)`): 类目 ID
- `categoryName` (`string`): 类目名称或路径
- `familyId` (`string (int64)`): 商品类型 ID
- `familyCode` (`string`): 商品类型编码
- `familyName` (`string`): 商品类型名称
- `status` (`string`): 状态
- `options` (`map<string, object>[]`): options 维度定义
- `attributes` (`map<string, object>[]`): 商品级通用属性数组
- `customAttributes` (`map<string, object>`): 扁平扩展属性
- `lockedFields` (`string[]`): 已锁定字段名列表
- `defaultVariantId` (`string (int64)`): 默认 variant ID
- `remark` (`string`): 备注
- `extraAttributes` (`map<string, object>`): 扩展 JSON
- `dynamicFields` (`map<string, object>`): 动态字段
- `version` (`int32`): 乐观锁版本号
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 更新时间
- `variants` (`MasterVariantListItemResponse[]`): 聚合内 variants 列表
- `channelMountSummaries` (`ChannelMountSummaryResponse[]`): 渠道挂载摘要
- `bundleBom` (`BundleBomResponse`): 组套 BOM 配置，仅 productClass=BUNDLE 时返回

#### `MasterProductListItemResponse`
- `id` (`string (int64)`): 商品 ID
- `code` (`string`): 业务编码
- `name` (`string`): 商品名
- `brandId` (`string (int64)`): 品牌 ID
- `consumableIds` (`string (int64)[]`): 商品耗材 ID 列表，省略或 null 保留原关联，空列表清空，重复 ID 只计一次
- `brandName` (`string`): 品牌名称
- `categoryId` (`string (int64)`): 类目 ID
- `categoryName` (`string`): 类目名称或路径
- `familyId` (`string (int64)`): 商品类型 ID
- `familyCode` (`string`): 商品类型编码
- `familyName` (`string`): 商品类型名称
- `productClass` (`string`): 商品分类
- `productType` (`string`): 产品类型
- `primarySku` (`string`): 主 SKU
- `status` (`string`): 状态
- `variantCount` (`int32`): variants 数量
- `channelMountCount` (`int32`): 渠道挂载数
- `defaultImageUrl` (`string`): 默认主图（优先取商品图库第一张，否则取 default_variant 或第一个 variant 的 defaultImageUrl）
- `lockedFieldCount` (`int32`): 已锁定字段数量
- `version` (`int32`): 乐观锁版本号
- `updateTime` (`string (date-time)`): 更新时间

#### `MasterProductManagementSummaryResponse`
商品管理列表顶部统计。
- `productCount` (`int64 (number | string)`): 未归档商品数
- `variantCount` (`int64 (number | string)`): 未归档 SKU 数
- `channelMountCount` (`int64 (number | string)`): 未归档 SKU 的渠道挂载数

#### `MasterProductRestoreRequest`
恢复归档商品：必须写明恢复哪些 SKU，不传不会默认全部恢复。
- `version*` (`int32`): 乐观锁版本号
- `variantIds*` (`string (int64)[]`): 要恢复的 SKU ID，不能为空；能恢复哪些先查 restore-options

#### `MasterProductSizeChartCellRequest`
测量单元格列表
- `id` (`string (int64)`): 单元格 ID，更新时传入
- `dimensionCode*` (`string`): 测量项编码
- `dimensionNameSnapshot*` (`string`): 测量项名称快照
- `unit` (`string`): 测量单位
- `valueText` (`string`): 文本值或展示值
- `valueMin` (`number`): 数值或范围最小值，支持小数
- `valueMax` (`number`): 范围最大值，支持小数
- `sortOrder` (`int32`): 排序值，越小越靠前

#### `MasterProductSizeChartCellResponse`
测量单元格列表
- `id` (`string (int64)`): 单元格 ID
- `rowId` (`string (int64)`): 尺码行 ID
- `dimensionCode` (`string`): 测量项编码
- `dimensionNameSnapshot` (`string`): 测量项名称快照
- `unit` (`string`): 测量单位
- `valueText` (`string`): 文本值或展示值
- `valueMin` (`number`): 数值或范围最小值
- `valueMax` (`number`): 范围最大值
- `sortOrder` (`int32`): 排序值

#### `MasterProductSizeChartResponse`
- `id` (`string (int64)`): 商品尺码表 ID
- `productId` (`string (int64)`): OMS 主商品 ID
- `templateId` (`string (int64)`): 来源尺码表模板 ID
- `chartName` (`string`): 商品尺码表名称
- `unitSystem` (`string`): 单位体系
- `defaultUnit` (`string`): 默认测量单位
- `status` (`string`): 状态
- `source` (`string`): 来源
- `externalMapping` (`map<string, object>`): 外部平台商品尺码表映射 JSON
- `rows` (`MasterProductSizeChartRowResponse[]`): 尺码行列表
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 更新时间

#### `MasterProductSizeChartRowRequest`
尺码行列表
- `id` (`string (int64)`): 尺码行 ID，更新时传入
- `sizeLabel*` (`string`): 尺码标签
- `sortOrder` (`int32`): 排序值，越小越靠前
- `variantOptionValueId` (`string (int64)`): 关联的变体规格标准值 ID，可为空
- `externalSizeCode` (`string`): 外部平台尺码编码
- `cells` (`MasterProductSizeChartCellRequest[]`): 测量单元格列表

#### `MasterProductSizeChartRowResponse`
尺码行列表
- `id` (`string (int64)`): 尺码行 ID
- `sizeChartId` (`string (int64)`): 商品尺码表 ID
- `sizeLabel` (`string`): 尺码标签
- `sortOrder` (`int32`): 排序值
- `variantOptionValueId` (`string (int64)`): 关联的变体规格标准值 ID
- `externalSizeCode` (`string`): 外部平台尺码编码
- `cells` (`MasterProductSizeChartCellResponse[]`): 测量单元格列表

#### `MasterProductSizeChartUpsertRequest`
- `templateId` (`string (int64)`): 来源尺码表模板 ID，可为空
- `chartName*` (`string`): 商品尺码表名称
- `unitSystem` (`string`): 单位体系：METRIC / IMPERIAL
- `defaultUnit` (`string`): 默认测量单位
- `status` (`string`): 状态：ACTIVE / INACTIVE
- `source` (`string`): 来源：MANUAL / TEMPLATE / IMPORT
- `externalMapping` (`map<string, object>`): 外部平台商品尺码表映射 JSON
- `rows` (`MasterProductSizeChartRowRequest[]`): 尺码行列表

#### `MasterProductUpdateRequest`
更新 MasterProduct 请求。 普通字段 null 表示不修改；consumableIds 空列表清空全部耗材关联；类目仅 clearCategory=true 时主动清空。 仅更新 product 自身字段（不级联 variants）。 必须带 version（乐观锁），失败抛 CATALOG_OPTIMISTIC_LOCK_FAILED 409。
- `name` (`string`): 商品名
- `description` (`string`): 默认描述
- `brandId` (`string (int64)`): 品牌 ID（可空）
- `consumableIds` (`string (int64)[]`): 商品耗材 ID 列表，省略或 null 保留原关联，空列表清空，重复 ID 只计一次
- `brandName` (`string`): 品牌名称，可自由录入
- `categoryId` (`string (int64)`): 有效系统类目 ID；null 表示不修改，原 ID 回传也视为未修改
- `categoryName` (`string`): 类目冗余名称，仅兼容随 ID 传入；不能单独用自由文本归类
- `clearCategory` (`boolean`): 仅 true 表示主动清空类目；不可与 categoryId 同时传入
- `status` (`string`): 状态：DRAFT / ACTIVE / INACTIVE；启用过的不能退回 DRAFT，草稿不能直接改成 INACTIVE；归档、恢复走单独的接口
- `productType` (`string`): 产品类型：PHYSICAL_PRODUCT / VIRTUAL_PRODUCT / SERVICE_PRODUCT / GIFT_PRODUCT / SAMPLE_PRODUCT / MATERIAL_PRODUCT / OTHER
- `customProductType` (`string`): 自定义产品类型名称，仅 productType=OTHER 时填写
- `keywords` (`string[]`): 商品关键词/标签数组
- `barcode` (`string`): SPU 级条码
- `imageUrls` (`string[]`): 商品图片 URL 数组，最多 15 张，第一张作为商品主图；null 表示不修改，空数组表示清空
- `uomCode` (`string`): 基础计量单位：EA / CS / PL / KG 等
- `options` (`map<string, object>[]`): options 维度定义
- `attributes` (`map<string, object>[]`): 商品级通用属性数组，不用于 SKU 变体轴
- `customAttributes` (`map<string, object>`): 扩展属性
- `extraAttributes` (`map<string, object>`): 扩展 JSON
- `dynamicFields` (`map<string, object>`): 动态字段，只保存通用商品结构之外的渠道特殊要求
- `remark` (`string`): 备注
- `clearFields` (`string[]`): 需要显式清空的字段名；普通字段 null 仍表示不修改
- `version*` (`int32`): 乐观锁版本号

#### `MasterProductVariantMatrixItemRequest`
目标 SKU 矩阵行集合
- `id` (`string (int64)`): 已有 SKU ID；新增行为空
- `version` (`int32`): 已有 SKU 乐观锁版本号；新增行为空
- `sku` (`string`): SKU 编码；新增行可为空由后端生成；已有 SKU 允许修改，提交后校验 merchant 内唯一（排除自身）
- `name` (`string`): 变体名
- `description` (`string`): 长度: [0, 255]；SKU 描述（纯文本）；空白表示清空
- `selectedOptions` (`map<string, object>`): selectedOptions
- `gtin` (`string`): GTIN
- `upc` (`string`): UPC
- `ean` (`string`): EAN
- `isbn` (`string`): ISBN
- `mpn` (`string`): MPN
- `barcode` (`string`): Barcode
- `uomCode` (`string`): SKU 销售单位
- `weight` (`number`): 重量
- `weightUom` (`string`): 重量单位
- `length` (`number`): 长
- `width` (`number`): 宽
- `height` (`number`): 高
- `dimensionUom` (`string`): 尺寸单位
- `hsCode` (`string`): 海关 HS 编码
- `countryOfOrigin` (`string`): 原产国
- `basePrice` (`number`): 默认价
- `discountPrice` (`number`): 折扣价，应小于等于默认价
- `costPrice` (`number`): 成本价
- `currency` (`string`): 币种
- `defaultImageUrl` (`string`): 默认主图
- `sortOrder` (`int32`): 排序权重；后端按矩阵顺序重写
- `customAttributes` (`map<string, object>`): 扁平扩展属性
- `extraAttributes` (`map<string, object>`): 扩展 JSON
- `dynamicFields` (`map<string, object>`): 动态字段，只保存通用 SKU 结构之外的渠道特殊要求
- `status` (`string`): 状态：ACTIVE / INACTIVE；保存 ACTIVE/INACTIVE 商品时由商品状态覆盖
- `clearFields` (`string[]`): 需要显式清空的 SKU 字段名；矩阵全量同步时用户清空字段必须列在这里
- `warehouseAttributes` (`VariantWarehouseAttributesRequest`): 仓储属性，整组提交：给了就整组覆盖（组内字段为 null = 未设置），不给则不动

#### `MasterProductVariantMatrixSyncRequest`
商品编辑页商品信息 + SKU 矩阵同步请求。
- `name` (`string`): 商品名
- `description` (`string`): 默认描述
- `brandId` (`string (int64)`)
- `consumableIds` (`string (int64)[]`): 商品耗材 ID 列表，省略或 null 保留原关联，空列表清空，重复 ID 只计一次
- `brandName` (`string`): 品牌名称，可自由录入
- `categoryId` (`string (int64)`)
- `categoryName` (`string`): 类目冗余名称，仅兼容随 ID 传入；不能单独用自由文本归类
- `clearCategory` (`boolean`): 仅 true 表示主动清空类目；不可与 categoryId 同时传入
- `status` (`string`): 状态：DRAFT / ACTIVE / INACTIVE；启用过的不能退回 DRAFT，草稿不能直接改成 INACTIVE；归档、恢复走单独的接口
- `productType` (`string`): 产品类型：PHYSICAL_PRODUCT / VIRTUAL_PRODUCT / SERVICE_PRODUCT / GIFT_PRODUCT / SAMPLE_PRODUCT / MATERIAL_PRODUCT / OTHER
- `customProductType` (`string`): 自定义产品类型名称，仅 productType=OTHER 时填写
- `keywords` (`string[]`): 商品关键词/标签数组
- `barcode` (`string`): SPU 级条码
- `imageUrls` (`string[]`): 商品图片 URL 数组，最多 15 张，第一张作为商品主图；null 表示不修改，空数组表示清空
- `uomCode` (`string`): 基础计量单位：EA / CS / PL / KG 等
- `options` (`map<string, object>[]`): options 维度定义
- `attributes` (`map<string, object>[]`): 商品级通用属性数组，不用于 SKU 变体轴
- `customAttributes` (`map<string, object>`): 扩展属性
- `extraAttributes` (`map<string, object>`): 扩展 JSON
- `dynamicFields` (`map<string, object>`): 动态字段，只保存通用商品结构之外的渠道特殊要求
- `remark` (`string`): 备注
- `clearFields` (`string[]`): 需要显式清空的字段名；普通字段 null 仍表示不修改
- `version*` (`int32`): 乐观锁版本号
- `productClass` (`string`): 商品分类：SIMPLE / VARIATION_PARENT；两者可互相转换，不支持与 BUNDLE 互转
- `knownVariantVersions*` (`VariantVersionRequest[]`): 进入编辑页时全部非归档 SKU 的 id/version 快照
- `variants*` (`MasterProductVariantMatrixItemRequest[]`): 目标 SKU 矩阵行集合

#### `MasterProductVersionRequest`
启用、停用商品：只带版本号，和当前不一致就拦（防止覆盖别人刚做的改动）。
- `version*` (`int32`): 乐观锁版本号

#### `MasterVariantCreateRequest`
variants 集合（至少 1 个）
- `sku` (`string`): SKU 编码（merchant 内唯一）；草稿商品允许暂缺
- `name` (`string`): 变体名（如 'Blue / 256GB'）
- `description` (`string`): 长度: [0, 255]；SKU 描述（纯文本）；推送到仓库时写进仓库商品描述，空白按没有描述处理
- `variantClass` (`string`): 变体分类：SIMPLE / CHILD
- `selectedOptions` (`map<string, object>`): 在父 SPU options 维度的取值
- `gtin` (`string`): GTIN 全球贸易项目代码
- `upc` (`string`): UPC 码
- `ean` (`string`): EAN 码
- `isbn` (`string`): ISBN 码
- `mpn` (`string`): 厂家零件号
- `barcode` (`string`): 商品条码
- `uomCode` (`string`): SKU 销售单位，例：EA / CS / PL / KG
- `weight` (`number`): 重量
- `weightUom` (`string`): 重量单位
- `length` (`number`): 长
- `width` (`number`): 宽
- `height` (`number`): 高
- `dimensionUom` (`string`): 尺寸单位
- `hsCode` (`string`): 海关 HS 编码
- `countryOfOrigin` (`string`): 原产国
- `hazmatClasses` (`string[]`): 危险品分类集合（UN 9 大类，CLASS_1..CLASS_9；空=非危险品）
- `basePrice` (`number`): 默认价
- `discountPrice` (`number`): 折扣价，应小于等于默认价
- `costPrice` (`number`): 成本价
- `currency` (`string`): 币种
- `defaultImageUrl` (`string`): 默认主图 URL
- `sortOrder` (`int32`): 排序权重
- `customAttributes` (`map<string, object>`): 扁平扩展属性
- `extraAttributes` (`map<string, object>`): 扩展 JSON
- `dynamicFields` (`map<string, object>`): 动态字段，只保存通用 SKU 结构之外的渠道特殊要求
- `status` (`string`): 状态：ACTIVE / INACTIVE；为空时，停用商品下默认 INACTIVE，其余默认 ACTIVE
- `warehouseAttributes` (`VariantWarehouseAttributesRequest`): 仓储属性；不传则全部未设置

#### `MasterVariantDetailResponse`
MasterVariant 详情响应（端点 #8）。 Stage 2 暂不返回 channelListings 与 activePluginExtensions（留给 Stage 4/5 接入插件后补）。
- `id` (`string (int64)`): variant ID
- `productId` (`string (int64)`): 所属 product ID
- `sku` (`string`): SKU
- `name` (`string`): 变体名
- `description` (`string`): SKU 描述（纯文本），可空
- `variantClass` (`string`): 变体分类
- `selectedOptions` (`map<string, object>`): selectedOptions
- `gtin` (`string`): GTIN
- `upc` (`string`): UPC
- `ean` (`string`): EAN
- `isbn` (`string`): ISBN
- `mpn` (`string`): MPN
- `barcode` (`string`): Barcode
- `uomCode` (`string`): SKU 销售单位
- `weight` (`number`): 重量
- `weightUom` (`string`): 重量单位
- `length` (`number`): 长
- `width` (`number`): 宽
- `height` (`number`): 高
- `dimensionUom` (`string`): 尺寸单位
- `hsCode` (`string`): 海关 HS 编码
- `countryOfOrigin` (`string`): 原产国
- `hazmatClasses` (`string[]`): 危险品分类集合（UN 9 大类，CLASS_1..CLASS_9；空=非危险品）
- `basePrice` (`number`): 默认价
- `discountPrice` (`number`): 折扣价
- `costPrice` (`number`): 成本价
- `currency` (`string`): 币种
- `defaultImageUrl` (`string`): 默认主图
- `status` (`string`): 状态
- `sortOrder` (`int32`): 排序权重
- `customAttributes` (`map<string, object>`): 扁平扩展属性
- `lockedFields` (`string[]`): 已锁定字段名列表
- `extraAttributes` (`map<string, object>`): 扩展 JSON
- `dynamicFields` (`map<string, object>`): 动态字段
- `warehouseAttributes` (`VariantWarehouseAttributesResponse`): 仓储属性
- `version` (`int32`): 乐观锁版本号
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 更新时间

#### `MasterVariantInventoryQueryApplicationService.BundleStock`
- `sellableSets` (`number`)
- `locations` (`MasterVariantInventoryQueryApplicationService.BundleStock.LocationSets[]`)

#### `MasterVariantInventoryQueryApplicationService.BundleStock.LocationSets`
- `locationId` (`string (int64)`)
- `locationName` (`string`)
- `sets` (`number`)

#### `MasterVariantInventoryQueryApplicationService.ProductSellable`
商品维度的 merchant 级可售量（平台视角）。
- `productId` (`string (int64)`): 商品 ID
- `sellableQty` (`number`): 商品可售量 = 各变体可售量之和（变体已各自钳非负，base UOM）
- `variants` (`MasterVariantInventoryQueryApplicationService.ProductSellable.VariantSellable[]`): 变体明细（含可售量为 0 的变体，前端展开子行按 variantId 取数）

#### `MasterVariantInventoryQueryApplicationService.ProductSellable.VariantSellable`
单变体的 merchant 级可售量。
- `variantId` (`string (int64)`)
- `sellableQty` (`number`)

#### `MasterVariantListItemResponse`
聚合内 variants 列表
- `id` (`string (int64)`): variant ID
- `productId` (`string (int64)`): 所属 product ID
- `sku` (`string`): SKU
- `name` (`string`): 变体名
- `description` (`string`): SKU 描述（纯文本），可空
- `variantClass` (`string`): 变体分类
- `selectedOptions` (`map<string, object>`): 在父 SPU options 维度的取值
- `dynamicFields` (`map<string, object>`): 动态字段
- `gtin` (`string`): GTIN
- `upc` (`string`): UPC
- `ean` (`string`): EAN
- `isbn` (`string`): ISBN
- `mpn` (`string`): MPN
- `barcode` (`string`): Barcode
- `uomCode` (`string`): SKU 销售单位
- `weight` (`number`): 重量
- `weightUom` (`string`): 重量单位
- `length` (`number`): 长
- `width` (`number`): 宽
- `height` (`number`): 高
- `dimensionUom` (`string`): 尺寸单位
- `hsCode` (`string`): 海关 HS 编码
- `countryOfOrigin` (`string`): 原产国
- `hazmatClasses` (`string[]`): 危险品分类
- `basePrice` (`number`): 默认价
- `discountPrice` (`number`): 折扣价
- `costPrice` (`number`): 成本价
- `currency` (`string`): 币种
- `defaultImageUrl` (`string`): 默认主图
- `status` (`string`): 状态
- `sortOrder` (`int32`): 排序权重
- `warehouseAttributes` (`VariantWarehouseAttributesResponse`): 仓储属性；组内字段为 null 表示未设置
- `uoms` (`VariantUomResponse[]`): OMS 单位列表（换算 + 整件尺寸重量条码）；仅商品详情返回，列表接口为 null
- `version` (`int32`): 乐观锁版本号
- `updateTime` (`string (date-time)`): 更新时间

#### `MasterVariantUpdateRequest`
更新 MasterVariant 请求（端点 #10 PUT）。 所有字段均为 patch 语义（null 表示不动）。必须带 version（乐观锁）。 SKU 不允许在 update 中修改（避免改 SKU 引发主数据漂移）。
- `name` (`string`): 变体名
- `description` (`string`): 长度: [0, 255]；SKU 描述（纯文本）；null 或空白表示不动，清空放进 clearFields
- `selectedOptions` (`map<string, object>`): selectedOptions
- `gtin` (`string`): GTIN
- `upc` (`string`): UPC
- `ean` (`string`): EAN
- `isbn` (`string`): ISBN
- `mpn` (`string`): MPN
- `barcode` (`string`): Barcode
- `uomCode` (`string`): SKU 销售单位
- `weight` (`number`): 重量
- `weightUom` (`string`): 重量单位
- `length` (`number`): 长
- `width` (`number`): 宽
- `height` (`number`): 高
- `dimensionUom` (`string`): 尺寸单位
- `hsCode` (`string`): 海关 HS 编码
- `countryOfOrigin` (`string`): 原产国
- `hazmatClasses` (`string[]`): 危险品分类集合（UN 9 大类，CLASS_1..CLASS_9；空=非危险品）
- `basePrice` (`number`): 默认价
- `discountPrice` (`number`): 折扣价，应小于等于默认价
- `costPrice` (`number`): 成本价
- `currency` (`string`): 币种
- `defaultImageUrl` (`string`): 默认主图
- `status` (`string`): 状态：ACTIVE / INACTIVE；全部 SKU 停用时商品随之停用，有一个启用商品就是启用
- `sortOrder` (`int32`): 排序权重
- `customAttributes` (`map<string, object>`): 扁平扩展属性
- `extraAttributes` (`map<string, object>`): 扩展 JSON
- `dynamicFields` (`map<string, object>`): 动态字段，只保存通用 SKU 结构之外的渠道特殊要求
- `clearFields` (`string[]`): 需要显式清空的字段名；普通字段 null 仍表示不修改
- `warehouseAttributes` (`VariantWarehouseAttributesRequest`): 仓储属性，整组提交：给了就整组覆盖（组内字段为 null = 未设置），不给则不动
- `version*` (`int32`): 乐观锁版本号

#### `PluginExtensionResponse`
插件商品字段扩展响应（端点 #21）。 schemaJson 与 uiHint 用 String 透传给前端 @rjsf 渲染。
- `pluginId` (`string`): 插件代码
- `code` (`string`): 扩展模块代码
- `label` (`string`): 显示名
- `description` (`string`): 描述
- `scope` (`string`): 作用层级：MASTER_PRODUCT / MASTER_VARIANT / CHANNEL_LISTING
- `schemaVersion` (`int32`): schema 版本号
- `schemaJson` (`string`): JSON Schema 字符串
- `uiHint` (`string`): UI 提示 JSON 字符串
- `status` (`string`): 状态：ACTIVE / DEPRECATED / DISABLED

#### `ProductDeletionCheckResult`
商品现在能不能删除、被什么挡住，以及删除时会一起清掉什么。
- `productId` (`string (int64)`): 商品 ID
- `version` (`int32`): 商品当前版本号，删除时原样带回
- `deletable` (`boolean`): 现在能不能删除
- `blockedReason` (`string`): 不能删除的原因；能删除时为空
- `documents` (`ProductDeletionDocument[]`): 用过这件商品的单据，每类一项；没有为空列表
- `hasStock` (`boolean`): 任一仓库还有在手、占用或在途库存
- `bundles` (`ProductStatusImpactBundle[]`): 把它当组件的组套，含已归档的
- `substitutionRuleSkus` (`string[]`): 用到它的替代规则，给的是规则里原商品的 SKU
- `cleanup` (`ProductDeletionCleanup`): 删除时会一起清掉的设置条数

#### `ProductDeletionCleanup`
删除时会一起清掉的设置条数
- `channelMappings` (`int32`): 渠道映射
- `warehouseMappings` (`int32`): 仓库映射
- `retailerSkuMappings` (`int32`): 零售商货号映射
- `retailerOwnerRules` (`int32`): 含这件商品的零售商货主规则
- `supplierRelations` (`int32`): 供货关系

#### `ProductDeletionDocument`
用过这件商品的单据，每类一项；没有为空列表
- `type` (`string`): 枚举: `SALES_ORDER | FULFILLMENT_ORDER | OUTBOUND_ORDER | INBOUND_ORDER | PURCHASE_ORDER | TRANSFER_ORDER | INVENTORY_COST`；单据类型
- `documentNos` (`string[]`): 单号，最多 3 个；库存成本流水没有单号，为空列表

#### `ProductImportPreviewResponse`
Product Excel import preview
- `importId` (`string (int64)`)
- `rowCount` (`int32`): Data rows read from the file
- `productCount` (`int32`): Products the rows form
- `errors` (`ProductImportPreviewResponse.RowError[]`): Errors that block the import, ordered by row
- `conflicts` (`ProductImportPreviewResponse.Conflict[]`): Products whose code already exists; the user chooses skip or overwrite for each
- `newBrands` (`string[]`): Brands that do not exist yet and will be created
- `newCategories` (`string[]`): Category paths with at least one level that does not exist yet and will be created

#### `ProductImportPreviewResponse.Conflict`
Products whose code already exists; the user chooses skip or overwrite for each
- `productCode` (`string`): Product code
- `rowLabel` (`string`): Rows of this product in the file
- `existingName` (`string`): Name of the existing product
- `newSkuCount` (`int32`): SKUs in the file that the existing product does not have yet
- `overwritable` (`boolean`): Whether the product can be overwritten; otherwise it can only be skipped
- `reason` (`string`): Localized reason why it can only be skipped

#### `ProductImportPreviewResponse.RowError`
Errors that block the import, ordered by row
- `rowNumber` (`int32`): Excel row number; the header is row 1
- `column` (`string`): Column header; empty when the error is not about one column
- `message` (`string`): Localized reason

#### `ProductRestoreOptionSku`
全部已归档的 SKU，最近归档的在前
- `id` (`string (int64)`): SKU ID
- `sku` (`string`): SKU
- `name` (`string`): SKU 名称
- `selectedOptions` (`map<string, object>`): 规格取值
- `archivedAt` (`string (date-time)`): 归档时间
- `restorable` (`boolean`): 这个 SKU 现在能不能恢复
- `blockedReason` (`string`): 不能恢复的原因；能恢复时为空
- `selectedByDefault` (`boolean`): 建议默认勾选
- `conflictsWith` (`string (int64)[]`): 不能和它一起恢复的 SKU ID（规格组合或 SKU 相同）

#### `ProductRestoreOptionsResult`
归档商品能恢复哪些 SKU，以及不能恢复的原因。
- `productId` (`string (int64)`): 商品 ID
- `version` (`int32`): 商品当前版本号，恢复时原样带回
- `restorable` (`boolean`): 整件商品现在能不能恢复
- `blockedReason` (`string`): 整件不能恢复的原因；能恢复时为空
- `skus` (`ProductRestoreOptionSku[]`): 全部已归档的 SKU，最近归档的在前

#### `ProductStatusImpactBundle`
把它当组件的组套，不含已归档的组套
- `productId` (`string (int64)`): 组套商品 ID
- `sku` (`string`): 组套 SKU
- `name` (`string`): 组套商品名称

#### `ProductStatusImpactResult`
停用、归档之前要让用户知道的情况，只提示不拦。
- `onHandQuantity` (`number`): 全部 SKU 在各仓的在手总量
- `bundles` (`ProductStatusImpactBundle[]`): 把它当组件的组套，不含已归档的组套

#### `SubstituteView`
原商品下的一个替代商品。
- `id` (`string (int64)`): substitution_rule.id，单个启停、删除用
- `variant` (`SubstitutionVariantView`): 替代商品
- `masterUomCode` (`string`): 原商品单位，例 EA
- `substituteUomCode` (`string`): 替代商品单位，例 CS
- `ratio` (`int32`): 1 个原商品单位 = ratio 个替代商品单位
- `priority` (`int32`): 先后，从 0 起，越小越先用
- `enabled` (`boolean`): 是否启用
- `retailerScope` (`string`): 零售商适用范围：ALL / SELECTED
- `retailers` (`SubstitutionRetailerView[]`): SELECTED 时适用的零售商，其余为空列表

#### `SubstitutionRetailerView`
替代规则限定的零售商。
- `id` (`string (int64)`): retailer.id
- `code` (`string`): 零售商编码，例 TARGET；已删除为 null
- `name` (`string`): 零售商名称，例 Target；已删除为 null

#### `SubstitutionRuleGroupView`
一个原商品和它的全部替代商品（规则页上的一张卡片）。
- `original` (`SubstitutionVariantView`): 原商品
- `substitutes` (`SubstituteView[]`): 替代商品，按先后排好

#### `SubstitutionRuleSaveRequest`
新建或整组保存一个原商品的替代商品。新建时必填 originalVariantId；整组保存以路径上的原商品为准、忽略本字段。 各字段的合法性（商品可用、不是组套、倍率、零售商范围）由领域服务校验并返回具体原因。
- `originalVariantId` (`string (int64)`): 原商品 master_variant.id（新建时必填）
- `substitutes` (`SubstitutionRuleSaveRequest.Substitute[]`): 替代商品，列表顺序即先后（越靠前越先用），至少一个

#### `SubstitutionRuleSaveRequest.Substitute`
替代商品，列表顺序即先后（越靠前越先用），至少一个
- `substituteVariantId` (`string (int64)`): 替代商品 master_variant.id
- `masterUomCode` (`string`): 原商品单位（原商品的 OMS 单位编码），例 EA
- `substituteUomCode` (`string`): 替代商品单位（替代商品的 OMS 单位编码），例 CS
- `ratio` (`int32`): 倍率：1 个原商品单位 = ratio 个替代商品单位，正整数，不折算基准单位
- `enabled` (`boolean`): 是否启用，不传按启用
- `retailerScope` (`string`): 零售商适用范围：ALL 全部订单（含不属于任何零售商的订单）/ SELECTED 只限 retailerIds 里零售商的订单
- `retailerIds` (`string (int64)[]`): retailerScope = SELECTED 时适用的零售商 id

#### `SubstitutionSettingResponse`
替代规则设置
- `preferOriginalItem` (`boolean`): 原商品优先（宁可拆单也先发原商品）是否开启

#### `SubstitutionSettingUpdateRequest`
替代规则设置更新请求
- `preferOriginalItem` (`boolean`): 原商品优先（宁可拆单也先发原商品）；null 表示不动该开关

#### `SubstitutionSimulateRequest`
替代试算入参：选中的销售订单，一次最多 10 张。
- `salesOrderIds*` (`string (int64)[]`): 销售订单 id，前端传字符串雪花 id

#### `SubstitutionSimulationView`
一张销售单的替代试算：按「现在确认会怎么承诺」算还没执行的部分，「不用替代」和「用替代」各算一遍。 加回这张单自己占着的开放预留，不和自己抢；不跑分仓、不说哪个仓发；不建单、不占库存、不落库。
- `salesOrderId` (`string (int64)`): 销售订单 id
- `salesOrderNo` (`string`): 销售订单号；订单不存在时为空
- `externalOrderNo` (`string`): 渠道单号，例 #1001；订单不存在或手工建单时为空
- `retailerCode` (`string`): 零售商编码；不是零售商订单时为空
- `retailerName` (`string`): 零售商名称；不是零售商订单、或试算的行都没配替代规则时为空
- `error` (`string`): 不能试算的原因：SO_NOT_FOUND 订单不存在 / NO_PROMISABLE_LINE 没有还没执行的行 / UOM_MISSING 有行折不出基准量 / BUNDLE_SNAPSHOT_MISSING 组套行没有可用的配方快照 / SUPPLY_UNKNOWN 库存或货主查不到 / SIMULATION_FAILED 试算出错；能试算时为空
- `confirmed` (`boolean`): 这张单已确认、有承诺明细，当前承诺见订单详情
- `originalOnly` (`boolean`): 销售单开着「只用原商品」：「用替代」一栏也只按原商品算
- `changed` (`boolean`): 用替代后承诺有变化（有一行两栏不同）
- `lines` (`SubstitutionSimulationView.Line[]`): 这次算的行：已确认的行在前（按履约单、行），还没被履约单承接的行在后；组套按组件各占一行

#### `SubstitutionSimulationView.Line`
一行。
- `masterVariantId` (`string (int64)`): 原商品 id
- `sku` (`string`): 原商品 SKU
- `bundleSku` (`string`): 原商品是组套里的组件时，所在组套的 SKU；不是组件时为空
- `uomCode` (`string`): 下单单位，例 EA；组套组件是组套配方里配的单位
- `qty` (`int32`): 这次算的量（下单单位）：还没执行的部分
- `without` (`SubstitutionSimulationView.Side`): 不用替代
- `with` (`SubstitutionSimulationView.Side`): 用替代
- `result` (`string`): 用替代时的替代结果：SUBSTITUTED / PARTIAL / OUT_OF_SCOPE / INSUFFICIENT，含义见 SubstitutionResultEnum； 原商品够或这一行没配规则时为空
- `trace` (`SubstitutionTrace`): 判断过程，结构见 SubstitutionTrace；result 为空时为空

#### `SubstitutionSimulationView.Side`
一栏的承诺，数量都按下单单位，有供应 + 欠货 + 未核供应 + 各份替代品覆盖 = 行的 qty。
- `suppliedQty` (`int32`): 原商品有供应
- `shortQty` (`int32`): 欠货
- `plainQty` (`int32`): 未核供应：这一行不进试算（1 个下单单位折的基准量不是正整数，或组套凑不成完整套）
- `substitutes` (`SubstitutionSimulationView.Substitute[]`): 替代品各份，按规则优先级排

#### `SubstitutionSimulationView.Substitute`
一份替代品。
- `ruleId` (`string (int64)`)
- `priority` (`int32`): 规则优先级，小的先用
- `variantId` (`string (int64)`)
- `sku` (`string`)
- `uomCode` (`string`): 规则里替代商品的单位，例 CS
- `ratio` (`int32`): 1 个原商品下单单位折几个替代商品单位
- `coveredQty` (`int32`): 覆盖几个原商品（下单单位）
- `qty` (`int32`): 替代商品单位个数 = coveredQty × ratio

#### `SubstitutionTrace`
替代试算的判断过程。存代码和数字，页面按语言拼文字；数量都是试算那一刻的库存和开放需求。
- `rules` (`SubstitutionTrace.Rule[]`): 原商品下每条规则的判断（含已停用），按优先级排
- `skips` (`SubstitutionTrace.Skip[]`): 适用的规则在某个仓用不了的原因
- `supplies` (`SubstitutionTrace.Supply[]`): 这一行相关商品（原商品和它适用规则里的替代商品）的可承诺量，按商品 id 升序
- `bundleSku` (`string`): 原商品是组套里的组件时，所在组套的 SKU；数量和单位都按组套配方里配的单位记。不是组件时为空

#### `SubstitutionTrace.Rule`
- `ruleId` (`string (int64)`)
- `variantId` (`string (int64)`)
- `sku` (`string`)
- `uomCode` (`string`)
- `ratio` (`int32`)
- `status` (`string`): `SubstitutionRuleCheckEnum` 的名称

#### `SubstitutionTrace.Skip`
一条规则在一个仓用不了。
- `locationId` (`string (int64)`)
- `locationName` (`string`): 仓库名称；仓库已删除时为空
- `ruleId` (`string (int64)`)
- `sku` (`string`): 规则里替代商品的 SKU
- `uomCode` (`string`): 规则里替代商品的单位，例 CS
- `reason` (`string`): `SubstituteSkipReasonEnum` 的名称：HAZMAT_NOT_CERTIFIED / NOT_SET_UP / NO_MATCHING_UNIT / SAME_ITEM

#### `SubstitutionTrace.Supply`
一个商品的可承诺量，都按商品自己的基准单位。
- `variantId` (`string (int64)`)
- `sku` (`string`)
- `baseUomCode` (`string`)
- `supplyQty` (`number`): 候选仓供应合计
- `openDemand` (`number`): 全部开放需求
- `addBack` (`number`): 本单加回：这张单自己占着的开放预留，减去不进试算的行确认时要占的，可为负
- `limit` (`number`): 最多还能承诺多少 = max(0, 供应合计 − 全部开放需求 + 本单加回)

#### `SubstitutionVariantView`
替代规则页上一件商品的展示信息（原商品、替代商品、选品候选共用）。
- `id` (`string (int64)`): master_variant.id
- `sku` (`string`): SKU；商品已删除时为 null
- `productName` (`string`): 商品名，例 Adoorn Linen Pillow — Full Pack
- `variantName` (`string`): 变体名，常是规格组合，例 Ivory
- `optionValues` (`string[]`): 规格取值，例 [Ivory]
- `imageUrl` (`string`): 商品图，没有为 null
- `inactive` (`boolean`): 变体或所属商品已停用（或已删除），分仓不会再用它
- `bundle` (`boolean`): 是组套；组套不能用于替代规则，选品下拉里据此置灰
- `uoms` (`string[]`): 当前有效的 OMS 单位编码，基础单位在前，例 [EA, CS]；没配单位为空列表
- `warehouses` (`SubstitutionWarehouseStockView[]`): 各可发货仓的可用量，按仓库优先级排，只列这件商品在该仓绑了货号的仓；只在规则列表里给，选品下拉为空列表

#### `SubstitutionWarehouseStockView`
替代规则页上一件商品在一个可发货仓的可用量，与自动分仓逐仓判断时读的是同一个数。
- `locationId` (`string (int64)`): 仓库 id
- `locationName` (`string`): 仓库名称，例 Valley View
- `available` (`number`): 可用量（OMS 基础单位），各货号按 0 截底后合计；仓库货号读不到或换算不了时为 null

#### `VariantPalletConfigRequest`
SKU pallet loading rules; null = not configured
- `palletType` (`string`): Pallet type: GMA_STANDARD / EURO_PALLET / CUSTOM
- `cartonsPerPallet` (`int32`): Maximum number of cartons per pallet
- `maxPalletWeight` (`number`): Maximum weight per pallet in kilograms
- `maxPalletHeight` (`number`): Maximum height per pallet in centimeters
- `palletLength` (`number`): Custom pallet length in centimeters; applicable only to CUSTOM
- `palletWidth` (`number`): Custom pallet width in centimeters; applicable only to CUSTOM
- `palletHeight` (`number`): Custom pallet height in centimeters; applicable only to CUSTOM

#### `VariantPalletConfigResponse`
SKU pallet loading rules; null = not configured
- `palletType` (`string`): Pallet type
- `cartonsPerPallet` (`int32`): Maximum number of cartons per pallet
- `maxPalletWeight` (`number`): Maximum weight per pallet in kilograms
- `maxPalletHeight` (`number`): Maximum height per pallet in centimeters
- `palletLength` (`number`): Custom pallet length in centimeters
- `palletWidth` (`number`): Custom pallet width in centimeters
- `palletHeight` (`number`): Custom pallet height in centimeters

#### `VariantUomResponse`
OMS 单位列表（换算 + 整件尺寸重量条码）；仅商品详情返回，列表接口为 null
- `id` (`string (int64)`): 单位记录 ID（master_variant_uom.id）
- `omsUomCode` (`string`): OMS 单位编码，例 EA / CS
- `quantityInBase` (`number`): 1 个本单位等于多少基准单位
- `isBase` (`boolean`): 是否基准单位
- `status` (`string`): 记录状态：ACTIVE 有效 / MISSING 缺失 / CONFLICT 冲突 / ARCHIVED 上游已失效
- `length` (`number`): 整件长
- `width` (`number`): 整件宽
- `height` (`number`): 整件高
- `dimensionUom` (`string`): 长宽高的单位：cm / mm / m / in
- `weight` (`number`): 整件毛重
- `weightUom` (`string`): 重量单位：kg / g / lb / oz
- `barcode` (`string`): 该单位的条码（如箱条码）

#### `VariantVersionRequest`
进入编辑页时全部非归档 SKU 的 id/version 快照
- `id*` (`string (int64)`): SKU ID
- `version*` (`int32`): SKU 乐观锁版本号

#### `VariantWarehouseAttributesRequest`
仓储属性，整组提交：给了就整组覆盖（组内字段为 null = 未设置），不给则不动
- `lotTracking` (`int32`): 范围: [0, 1]；Lot tracking: whether a lot number is required at receiving; 0 = no, 1 = yes, null = not set
- `expiryTracking` (`int32`): 范围: [0, 1]；Expiry tracking: whether an expiration date is required at receiving; 0 = no, 1 = yes, null = not set
- `mfgDateTracking` (`int32`): 范围: [0, 1]；Manufacturing date tracking: whether a manufacturing date is required at receiving; 0 = no, 1 = yes, null = not set
- `shelfLifeDays` (`int32`): 范围: >= 0；Shelf life in days; null = not set
- `shippingRule` (`string`): 格式: `^(FIFO|FEFO)$`；Shipping rule: FIFO = first in, first out; FEFO = first expired, first out; null = not set
- `shipAllowDays` (`int32`): 范围: >= 0；Minimum remaining shelf life in days required for shipping; null = not set
- `hasSerialNumber` (`int32`): 范围: [0, 1]；Whether the SKU is serialized: 0 = no, 1 = yes, null = retain the existing serialized status
- `serialOnReceive` (`int32`): 范围: [0, 1]；Capture serial numbers at receiving; 0 = no, 1 = yes, null = not set
- `serialOnShipping` (`int32`): 范围: [0, 1]；Capture serial numbers at shipping; 0 = no, 1 = yes, null = not set
- `palletConfig` (`VariantPalletConfigRequest`): SKU pallet loading rules; null = not configured

#### `VariantWarehouseAttributesResponse`
仓储属性；组内字段为 null 表示未设置
- `lotTracking` (`int32`): Lot tracking: whether a lot number is required at receiving
- `expiryTracking` (`int32`): Expiry tracking: whether an expiration date is required at receiving
- `mfgDateTracking` (`int32`): Manufacturing date tracking: whether a manufacturing date is required at receiving
- `shelfLifeDays` (`int32`): Shelf life in days
- `shippingRule` (`string`): Shipping rule: FIFO = first in, first out; FEFO = first expired, first out
- `shipAllowDays` (`int32`): Minimum remaining shelf life in days required for shipping
- `hasSerialNumber` (`int32`): Whether the SKU is serialized: 0 = no, 1 = yes, null = not explicitly specified
- `serialOnReceive` (`int32`): Capture serial numbers at receiving
- `serialOnShipping` (`int32`): Capture serial numbers at shipping
- `palletConfig` (`VariantPalletConfigResponse`): SKU pallet loading rules; null = not configured

#### `WarehouseItemCreatableCodesResponse`
「选择全部筛选结果」要勾上的仓库商品编码。
- `total` (`int64 (number | string)`): 筛选条件下还能建成主数据的真实总数，可能大于 codes 的条数
- `codes` (`string[]`): 按列表顺序取的前若干条编码，不超过一个建档任务的上限（1000）

#### `WarehouseItemCreateMasterRequest`
创建主数据请求：多选仓库商品编码，服务端逐条建商品 + 变体并落基准计量单位。
- `externalItemCodes*` (`string[]`): 待建主数据的仓库商品编码列表，单次最多 200 条

#### `WarehouseItemImportItemResponse`
- `externalItemCode` (`string`): 仓库商品编码，建档后即主变体 SKU
- `name` (`string`): 商品展示名
- `imageUrl` (`string`): 商品主图
- `baseUomCode` (`string`): 仓库基准单位编码，带版本号（如 EA1.0）
- `baseUomName` (`string`): 仓库基准单位展示名（如 EA），建档取的是它
- `locations` (`WarehouseItemImportItemResponse.LocationRefResponse[]`): 可见仓库并集

#### `WarehouseItemImportItemResponse.LocationRefResponse`
仓库引用。
- `id` (`string (int64)`): 仓库 ID
- `name` (`string`): 仓库名

#### `WarehouseItemImportRowResponse`
仓库商品建档的单行结果（HTTP 200 也可能含失败行）。
- `externalItemCode` (`string`): 仓库商品编码
- `success` (`boolean`): 该行是否成功
- `errorCode` (`string`): 失败机器码
- `message` (`string`): 失败的用户可读文案
- `masterVariantId` (`string (int64)`): 成功时新建的主变体 ID

#### `WarehouseMappingExceptionPageResponse`
仓库连接商品映射例外清单的分页响应。 不用框架的 `RespPage`：抽屉顶部要「已自动匹配 N / 总数」，这个摘要与清单同一趟算出来， 分成两个端点会把同样的取数跑两遍。
- `total` (`int64 (number | string)`): 例外总数（按关键词筛过之后的总数）
- `list` (`WarehouseMappingExceptionResponse[]`): 当页例外行
- `summary` (`WarehouseMappingExceptionPageResponse.SummaryResponse`): 顶部摘要，不受关键词影响（反映整条连接）

#### `WarehouseMappingExceptionPageResponse.SummaryResponse`
「已自动匹配 N / 总数」。
- `items` (`string (int64)`): 本连接仓库那边仍在售的货号总数
- `matched` (`string (int64)`): 已匹配的货号数
- `unmatched` (`string (int64)`): 例外货号数

#### `WarehouseMappingExceptionResponse`
仓库连接商品映射例外清单的一行。
- `externalItemCode` (`string`): 仓库货号，认领后即主变体 SKU
- `externalItemId` (`string`): 仓商品编号，认领建映射时回传
- `name` (`string`): 货号展示名
- `imageUrl` (`string`): 货号主图
- `baseUomCode` (`string`): 仓库基准单位编码，带版本号（如 EA1.0）
- `baseUomName` (`string`): 仓库基准单位展示名（如 EA），配换算时问的是它
- `exceptionType` (`string`): 例外类型：`NO_MATCH` 找不到同名 SKU / `BASE_UOM_UNPAIRED` 编码对上了但基准单位对不上
- `locations` (`WarehouseMappingExceptionResponse.LocationRefResponse[]`): 该货号在本条连接可见的仓库
- `boundVariants` (`WarehouseMappingExceptionResponse.BoundVariantResponse[]`): 该货号已绑到的商品；NO_MATCH 时为空

#### `WarehouseMappingExceptionResponse.BoundVariantResponse`
已绑到该货号的商品。
- `mappingId` (`string (int64)`): 这条绑定本身的 ID（`master_variant_location.id`），解绑按它定位
- `masterVariantId` (`string (int64)`): 主变体 ID
- `sku` (`string`): 主变体 SKU
- `name` (`string`): 变体名，回落商品名
- `locationId` (`string (int64)`): 这条绑定所在的仓库 ID

#### `WarehouseMappingExceptionResponse.LocationRefResponse`
仓库引用。
- `id` (`string (int64)`): 仓库 ID
- `name` (`string`): 仓库名
- `code` (`string`): 仓库编码（同名仓库靠它区分）
