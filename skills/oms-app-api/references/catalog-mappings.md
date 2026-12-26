# 商品配对、渠道挂载与字典映射

> 涵盖：渠道商品挂载、SKU-渠道/仓库映射、商品配对与 UOM 单位映射、渠道商品配对、平台字典映射。共 **41** 个端点、**54** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **Catalog 平台字典映射**（7）
  - `GET /app-api/v1/catalog/channel-dictionary-mappings` — 分页查询平台字典映射
  - `POST /app-api/v1/catalog/channel-dictionary-mappings` — 创建平台字典映射
  - `DELETE /app-api/v1/catalog/channel-dictionary-mappings/{id}` — 删除平台字典映射
  - `POST /app-api/v1/catalog/channel-dictionary-mappings/{id}/confirm` — 确认待审核映射
  - `POST /app-api/v1/catalog/channel-dictionary-mappings/{id}/reject` — 拒绝待审核映射
  - `GET /app-api/v1/catalog/channel-dictionary-mappings/candidates` — 查询插件 App 平台字典候选
  - `GET /app-api/v1/catalog/channel-dictionary-mappings/status` — 查询发布前基础属性平台映射状态
- **Catalog 渠道挂载**（4）
  - `GET /app-api/v1/catalog/channel-listings` — 渠道挂载分页查询
  - `GET /app-api/v1/catalog/channel-listings/{id}` — 渠道挂载详情（含 raw_payload）
  - `PATCH /app-api/v1/catalog/channel-listings/{id}` — 更新 override / buffer / push_enabled / 手动 sync_state（乐观锁）
  - `POST /app-api/v1/catalog/channel-listings/push-policy/batch` — 批量设置渠道商品级推送策略（是否推送 / 预留 / 同步比例 / 可售预警水位线 或 RESET 回默认）
- **Catalog 渠道商品配对**（5）
  - `GET /app-api/v1/catalog/channel-listing-pairings` — 分页查询渠道商品配对列表
  - `PUT /app-api/v1/catalog/channel-listing-pairings/{channelListingId}/manual-link` — 手动绑定或显式改绑渠道商品
  - `POST /app-api/v1/catalog/channel-listing-pairings/batch` — 批量配对（LINK / CREATE_MASTER，单次 ≤200 行，逐行结果，失败不整体回滚）
  - `POST /app-api/v1/catalog/channel-listing-pairings/create-master` — 为多选未配对商品创建主数据并自动配对（按 parent 分组，逐行结果）
  - `POST /app-api/v1/catalog/channel-listing-pairings/match` — 实时计算某渠道未配对商品的匹配建议（不落库）
- **Catalog 商品-仓库映射**（7）
  - `PUT /app-api/v1/catalog/variant-locations` — 新建一行商品与仓库货号的映射（带仓商品编号按编号幂等，否则按货号幂等）
  - `PATCH /app-api/v1/catalog/variant-locations/{id}` — 改绑某一行映射的仓库货号
  - `DELETE /app-api/v1/catalog/variant-locations/{id}` — 软删除一行 master_variant_location 映射
  - `POST /app-api/v1/catalog/variant-locations/auto-link` — 按预览里勾选的商品批量建立仓库映射（一键映射）
  - `GET /app-api/v1/catalog/variant-locations/auto-link/preview` — 预览这条仓库连接下还能自动建立哪些商品映射（只读，不落库）；在售仓库商品太多时只回总数
  - `GET /app-api/v1/catalog/variant-locations/unlinked` — 列出指定 location 下的仓库商品候选（仓库配对 picker 用）
  - `GET /app-api/v1/catalog/variants/{variantId}/locations` — 列出某 variant 的所有授权 location 映射
- **Catalog 商品-渠道商品关联**（6）
  - `GET /app-api/v1/catalog/channel-listings/channels` — 渠道挂载 picker 第一级：列出当前 merchant 的全部可用销售渠道
  - `GET /app-api/v1/catalog/channel-listings/unlinked` — 渠道挂载 picker 第二级：列出指定销售渠道下未关联到任何 variant 的 listing
  - `PUT /app-api/v1/catalog/variant-channel-listings` — 手动 upsert 一行 (variant, channelListing) 关联
  - `DELETE /app-api/v1/catalog/variant-channel-listings/{id}` — 解绑一行 master_variant_channel_listing 关联（软删）
  - `POST /app-api/v1/catalog/variant-channel-listings/unlink-removed` — 解除当前商品下已删除渠道商品的旧绑定
  - `GET /app-api/v1/catalog/variants/{variantId}/channel-listings` — 列出某 variant 下所有已关联渠道 listing
- **Catalog 商品配对**（7）
  - `GET /app-api/v1/catalog/product-pairings` — 分页查询商品配对列表
  - `GET /app-api/v1/catalog/product-pairings/auto-pairing-setting` — 读取商品映射「自动建立映射」开关
  - `PUT /app-api/v1/catalog/product-pairings/auto-pairing-setting` — 更新商品映射「自动建立映射」开关（字段为空表示不动该开关）
  - `GET /app-api/v1/catalog/product-pairings/channel-stats` — 单渠道商品映射四态计数（工作台筛选 chips）
  - `GET /app-api/v1/catalog/product-pairings/targets` — 查询配对目标集（渠道 + 仓库，矩阵页列头）
  - `GET /app-api/v1/catalog/product-pairings/upstream-exceptions` — 上游还有多少东西没认领，按连接分开列（商品映射汇总页横幅）
  - `GET /app-api/v1/catalog/product-pairings/variants/{variantId}` — 查询商品配对详情
- **Catalog 商品配对 UOM**（5）
  - `PUT /app-api/v1/catalog/master-variant-uoms` — 保存 OMS SKU 单位换算
  - `DELETE /app-api/v1/catalog/master-variant-uoms/{id}` — 删除 OMS SKU 单位换算
  - `PUT /app-api/v1/catalog/variant-location-uom-pairings` — 保存仓库/WMS 商品配对 UOM
  - `DELETE /app-api/v1/catalog/variant-location-uom-pairings/{id}` — 删除仓库/WMS 商品配对 UOM
  - `PATCH /app-api/v1/catalog/variant-location-uom-pairings/{id}/set-default-outbound` — 设为默认出库单位

## 接口详情

### Catalog 平台字典映射

#### `GET /app-api/v1/catalog/channel-dictionary-mappings` — 分页查询平台字典映射
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `pluginInstallationCode` (`string`)
  - `mappingType` (`string`)
  - `status` (`string`)
  - `keyword` (`string`)
- **Response** (`RespData.data`): `RespPage<CatalogChannelDictionaryMappingResponse>`

#### `POST /app-api/v1/catalog/channel-dictionary-mappings` — 创建平台字典映射
- **Body** (`application/json`, 必填): `CatalogChannelDictionaryMappingCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `DELETE /app-api/v1/catalog/channel-dictionary-mappings/{id}` — 删除平台字典映射
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/catalog/channel-dictionary-mappings/{id}/confirm` — 确认待审核映射
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/catalog/channel-dictionary-mappings/{id}/reject` — 拒绝待审核映射
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/catalog/channel-dictionary-mappings/candidates` — 查询插件 App 平台字典候选
- **Query 参数**:
  - `pluginInstallationCode*` (`string`)
  - `mappingType*` (`string`)
  - `keyword` (`string`)
  - `externalId` (`string`)
  - `limit` (`int32`)
- **Response** (`RespData.data`): `CatalogChannelDictionaryCandidateResponse[]`

#### `GET /app-api/v1/catalog/channel-dictionary-mappings/status` — 查询发布前基础属性平台映射状态
- **Query 参数**:
  - `pluginInstallationCode*` (`string`)
  - `brandId` (`string (int64)`)
  - `categoryId` (`string (int64)`)
  - `attributeId` (`string (int64)`)
  - `attributeValueKey` (`string`)
  - `attributeValueName` (`string`)
  - `variationKey` (`string`)
  - `variationName` (`string`)
- **Response** (`RespData.data`): `CatalogChannelDictionaryMappingStatusResponse[]`

### Catalog 渠道挂载

#### `GET /app-api/v1/catalog/channel-listings` — 渠道挂载分页查询
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`)
  - `sourceChannel` (`string`)
  - `syncState` (`string`)
  - `salesChannelId` (`string (int64)`)
  - `listingRole` (`string`)
  - `hasMasterVariantLink` (`boolean`)
- **Response** (`RespData.data`): `RespPage<ChannelListingListItemResponse>`

#### `GET /app-api/v1/catalog/channel-listings/{id}` — 渠道挂载详情（含 raw_payload）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `ChannelListingDetailResponse`

#### `PATCH /app-api/v1/catalog/channel-listings/{id}` — 更新 override / buffer / push_enabled / 手动 sync_state（乐观锁）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `ChannelListingPatchRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/catalog/channel-listings/push-policy/batch` — 批量设置渠道商品级推送策略（是否推送 / 预留 / 同步比例 / 可售预警水位线 或 RESET 回默认）
- **Body** (`application/json`, 必填): `ChannelListingPushPolicyBatchRequest`
- **Response** (`RespData.data`): `boolean`

### Catalog 渠道商品配对

#### `GET /app-api/v1/catalog/channel-listing-pairings` — 分页查询渠道商品配对列表
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`): 关键字，模糊匹配渠道 SKU / 标题等 listing 标识
  - `sourceChannel` (`string`): 来源渠道过滤，如 SHOPIFY / TIKTOK
  - `storeKeyword` (`string`): 店铺关键字过滤（区分同渠道类型下的多个店铺）
  - `pairStatus` (`string`): 配对状态过滤：PAIRED 已配对 / RECOMMENDED 有推荐 / UNPAIRED 未配对
  - `salesChannelId` (`string (int64)`): 销售渠道实例过滤（工作台单渠道视角）。
  - `skuExists` (`boolean`): 渠道 SKU 是否已被主数据占用：true=已存在 / false=新 SKU / null=不限。
  - `listingRole` (`string`): 渠道商品层级：PRODUCT / VARIANT，默认 VARIANT 保持兼容。
  - `connectionScope` (`string`): 渠道连接范围：CURRENT / REMOVED / ALL，缺省时按 ALL 保持兼容。
  - `omsLinkStatus` (`string`): OMS 关联筛选：ALL / UNLINKED / PARTIAL / LINKED。
  - `productOrigin` (`string`): 首次建档来源筛选：ALL / OMS_PUBLISH / CHANNEL_SYNC / UNKNOWN。
- **Response** (`RespData.data`): `RespPage<CatalogListingPairingResponse>`

#### `PUT /app-api/v1/catalog/channel-listing-pairings/{channelListingId}/manual-link` — 手动绑定或显式改绑渠道商品
- **Path 参数**: `channelListingId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CatalogListingPairingManualLinkRequest`
- **Response** (`RespData.data`): `CatalogListingPairingActionResponse`

#### `POST /app-api/v1/catalog/channel-listing-pairings/batch` — 批量配对（LINK / CREATE_MASTER，单次 ≤200 行，逐行结果，失败不整体回滚）
- **Body** (`application/json`, 必填): `ChannelListingPairingBatchRequest`
- **Response** (`RespData.data`): `ChannelListingPairingBatchRowResponse[]`

#### `POST /app-api/v1/catalog/channel-listing-pairings/create-master` — 为多选未配对商品创建主数据并自动配对（按 parent 分组，逐行结果）
- **Body** (`application/json`, 必填): `ChannelListingCreateMasterRequest`
- **Response** (`RespData.data`): `ChannelListingPairingBatchRowResponse[]`

#### `POST /app-api/v1/catalog/channel-listing-pairings/match` — 实时计算某渠道未配对商品的匹配建议（不落库）
- **Body** (`application/json`, 必填): `ChannelListingMatchRequest`
- **Response** (`RespData.data`): `ChannelListingMatchResponse[]`

### Catalog 商品-仓库映射

#### `PUT /app-api/v1/catalog/variant-locations` — 新建一行商品与仓库货号的映射（带仓商品编号按编号幂等，否则按货号幂等）
- **Body** (`application/json`, 必填): `MasterVariantLocationUpsertRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `PATCH /app-api/v1/catalog/variant-locations/{id}` — 改绑某一行映射的仓库货号
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `MasterVariantLocationWarehouseSkuUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/catalog/variant-locations/{id}` — 软删除一行 master_variant_location 映射
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/catalog/variant-locations/auto-link` — 按预览里勾选的商品批量建立仓库映射（一键映射）
- **Body** (`application/json`, 必填): `VariantLocationAutoLinkRequest`
- **Response** (`RespData.data`): `VariantLocationAutoLinkResultResponse`

#### `GET /app-api/v1/catalog/variant-locations/auto-link/preview` — 预览这条仓库连接下还能自动建立哪些商品映射（只读，不落库）；在售仓库商品太多时只回总数
- **Query 参数**: `installationCode*` (`string`)
- **Response** (`RespData.data`): `VariantLocationAutoLinkPreviewResultResponse`

#### `GET /app-api/v1/catalog/variant-locations/unlinked` — 列出指定 location 下的仓库商品候选（仓库配对 picker 用）
- **Query 参数**:
  - `locationId*` (`string (int64)`)
  - `masterVariantId` (`string (int64)`)
  - `keyword` (`string`)
- **Response** (`RespData.data`): `UnlinkedLocationItemResponse[]`

#### `GET /app-api/v1/catalog/variants/{variantId}/locations` — 列出某 variant 的所有授权 location 映射
- **Path 参数**: `variantId*` (`string (int64)`)
- **Response** (`RespData.data`): `MasterVariantLocationResponse[]`

### Catalog 商品-渠道商品关联

#### `GET /app-api/v1/catalog/channel-listings/channels` — 渠道挂载 picker 第一级：列出当前 merchant 的全部可用销售渠道
- **Response** (`RespData.data`): `MappingChannelOptionResponse[]`

#### `GET /app-api/v1/catalog/channel-listings/unlinked` — 渠道挂载 picker 第二级：列出指定销售渠道下未关联到任何 variant 的 listing
- **Query 参数**: `salesChannelId*` (`string (int64)`)；`keyword` (`string`)
- **Response** (`RespData.data`): `UnlinkedChannelListingResponse[]`

#### `PUT /app-api/v1/catalog/variant-channel-listings` — 手动 upsert 一行 (variant, channelListing) 关联
- **Body** (`application/json`, 必填): `MasterVariantChannelListingUpsertRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `DELETE /app-api/v1/catalog/variant-channel-listings/{id}` — 解绑一行 master_variant_channel_listing 关联（软删）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/catalog/variant-channel-listings/unlink-removed` — 解除当前商品下已删除渠道商品的旧绑定
- **Body** (`application/json`, 必填): `MasterVariantChannelListingUnlinkRemovedRequest`
- **Response** (`RespData.data`): `int32`

#### `GET /app-api/v1/catalog/variants/{variantId}/channel-listings` — 列出某 variant 下所有已关联渠道 listing
- **Path 参数**: `variantId*` (`string (int64)`)
- **Response** (`RespData.data`): `MasterVariantChannelListingResponse[]`

### Catalog 商品配对

#### `GET /app-api/v1/catalog/product-pairings` — 分页查询商品配对列表
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`): 关键字，模糊匹配主商品名 / SKU 等商品标识
  - `channelPairStatus` (`string`): 渠道轴配对状态过滤：BOUND 全部已配对 / UNBOUND 全部未配对 / PARTIAL 部分已配对
  - `warehousePairStatus` (`string`): 仓库轴配对状态过滤：BOUND / UNBOUND / PARTIAL
  - `uomStatus` (`string`): UOM 状态过滤：NORMAL / MISSING / PARTIAL / CONFLICT / WAREHOUSE_DICT_MISMATCH / ARCHIVED
  - `sourceChannel` (`string`): 来源渠道过滤，如 SHOPIFY / TIKTOK
  - `locationId` (`string (int64)`)
  - `salesChannelId` (`string (int64)`): 单渠道模式：按销售渠道收窄——行状态 / 筛选 / 渠道格均按本渠道口径计算（连接中心商品映射工作台用）
  - `channelState` (`string`): 单渠道三态筛选（UNPAIRED / UOM_MISSING / PAIRED），仅与 salesChannelId 同传时生效
- **Response** (`RespData.data`): `RespPage<ProductPairingItemResponse>`

#### `GET /app-api/v1/catalog/product-pairings/auto-pairing-setting` — 读取商品映射「自动建立映射」开关
- **Response** (`RespData.data`): `CatalogAutoPairingSettingResponse`

#### `PUT /app-api/v1/catalog/product-pairings/auto-pairing-setting` — 更新商品映射「自动建立映射」开关（字段为空表示不动该开关）
- **Body** (`application/json`, 必填): `CatalogAutoPairingSettingRequest`
- **Response** (`RespData.data`): `CatalogAutoPairingSettingResponse`

#### `GET /app-api/v1/catalog/product-pairings/channel-stats` — 单渠道商品映射四态计数（工作台筛选 chips）
- **Query 参数**: `salesChannelId*` (`string (int64)`)
- **Response** (`RespData.data`): `ProductPairingChannelStatsResult`

#### `GET /app-api/v1/catalog/product-pairings/targets` — 查询配对目标集（渠道 + 仓库，矩阵页列头）
- **Response** (`RespData.data`): `ProductPairingTargetsResponse`

#### `GET /app-api/v1/catalog/product-pairings/upstream-exceptions` — 上游还有多少东西没认领，按连接分开列（商品映射汇总页横幅）
- **Response** (`RespData.data`): `UpstreamMappingExceptionResult`

#### `GET /app-api/v1/catalog/product-pairings/variants/{variantId}` — 查询商品配对详情
- **Path 参数**: `variantId*` (`string (int64)`)
- **Response** (`RespData.data`): `ProductPairingDetailResponse`

### Catalog 商品配对 UOM

#### `PUT /app-api/v1/catalog/master-variant-uoms` — 保存 OMS SKU 单位换算
- **Body** (`application/json`, 必填): `MasterVariantUomUpsertRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `DELETE /app-api/v1/catalog/master-variant-uoms/{id}` — 删除 OMS SKU 单位换算
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/v1/catalog/variant-location-uom-pairings` — 保存仓库/WMS 商品配对 UOM
- **Body** (`application/json`, 必填): `VariantLocationUomPairingUpsertRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `DELETE /app-api/v1/catalog/variant-location-uom-pairings/{id}` — 删除仓库/WMS 商品配对 UOM
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `PATCH /app-api/v1/catalog/variant-location-uom-pairings/{id}/set-default-outbound` — 设为默认出库单位
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `CatalogAutoPairingSettingRequest`
商品映射自动建立开关更新请求
- `channelEnabled` (`boolean`): 销售渠道自动建立映射；null 表示不动该开关
- `locationEnabled` (`boolean`): 仓库自动建立映射；null 表示不动该开关
- `orderAutoCreateEnabled` (`boolean`): 订单导入自动建商品；null 表示不动该开关

#### `CatalogAutoPairingSettingResponse`
商品映射自动建立开关
- `channelEnabled` (`boolean`): 销售渠道自动建立映射是否开启
- `locationEnabled` (`boolean`): 仓库自动建立映射是否开启
- `orderAutoCreateEnabled` (`boolean`): 订单导入自动建商品是否开启

#### `CatalogChannelDictionaryCandidateResponse`
插件 App 平台字典候选响应。
- `externalId` (`string`): 平台字典项主键，例：gid://shopify/TaxonomyCategory/aa-1
- `externalCode` (`string`): 平台字典项人读编码
- `name` (`string`): 平台字典项名称
- `parentExternalId` (`string`): 平台父级字典项主键，类目层级或属性值的父属性用
- `path` (`string`): 平台字典项路径名称，例：Apparel > Men > T-Shirts
- `platformSchemaKey` (`string`): 平台 schema key，例：SHOPIFY:GLOBAL
- `status` (`string`): 候选项在平台侧的状态
- `rawPayload` (`map<string, object>`): 平台字典项原始快照

#### `CatalogChannelDictionaryMappingCreateRequest`
OMS 基础属性与平台字典映射创建请求。
- `pluginInstallationCode*` (`string`): 插件安装实例 code
- `mappingType*` (`string`): 映射类型：BRAND / CATEGORY / ATTRIBUTE / ATTRIBUTE_VALUE / VARIATION
- `omsObjectId` (`string (int64)`): OMS 主数据对象 ID，品牌、类目、属性使用
- `omsObjectKey` (`string`): OMS 主数据对象稳定 key，属性值、变体维度使用
- `omsParentObjectId` (`string (int64)`): OMS 父级对象 ID
- `omsParentObjectKey` (`string`): OMS 父级对象稳定 key
- `omsParentObjectName` (`string`): OMS 父级对象名称
- `omsObjectCode` (`string`): OMS 对象编码
- `omsObjectName` (`string`): OMS 对象名称，属性值、变体维度使用
- `externalId*` (`string`): 平台字典项 ID
- `externalCode` (`string`): 平台字典项编码
- `externalName*` (`string`): 平台字典项名称
- `externalParentId` (`string`): 平台父级字典项 ID
- `externalParentName` (`string`): 平台父级字典项名称
- `externalPath` (`string`): 平台字典项路径
- `platformSchemaKey` (`string`): 平台 schema key
- `status` (`string`): 映射状态：ACTIVE / NEEDS_REVIEW
- `confidence` (`int32`): 候选置信分，0 到 100
- `rawPayload` (`map<string, object>`): 平台字典项原始快照

#### `CatalogChannelDictionaryMappingResponse`
- `id` (`string`): 映射记录 id（雪花 ID，字符串传输）
- `pluginInstallationId` (`string`): 插件安装实例 id（雪花 ID，字符串传输）
- `pluginInstallationCode` (`string`): 插件安装实例编码，例：inst_shopify_us
- `platformCode` (`string`): 插件平台编码，例：shopify
- `sourceChannel` (`string`): 来源渠道大类，例：SHOPIFY
- `sourceChannelCode` (`string`): 来源渠道具体编码，例：demo.myshopify.com
- `mappingType` (`string`): 映射类型：BRAND 品牌 / CATEGORY 类目 / ATTRIBUTE 属性 / ATTRIBUTE_VALUE 属性值 / VARIATION 变体轴
- `omsObjectId` (`string`): OMS 主数据对象 id（雪花 ID，字符串传输）
- `omsObjectKey` (`string`): OMS 主数据对象稳定 key，例：MATERIAL:Cotton
- `omsParentObjectId` (`string`): OMS 父级对象 id（雪花 ID，字符串传输），例：属性值对应的属性 id
- `omsParentObjectKey` (`string`): OMS 父级对象稳定 key，例：属性编码 MATERIAL
- `omsParentObjectName` (`string`): OMS 父级对象名称
- `omsObjectCode` (`string`): OMS 主数据对象编码，例：NIKE / MEN-TSHIRT / MATERIAL
- `omsObjectName` (`string`): OMS 主数据对象名称
- `externalId` (`string`): 平台字典项主键，例：gid://shopify/TaxonomyCategory/aa-1
- `externalCode` (`string`): 平台字典项人读编码
- `externalName` (`string`): 平台字典项名称
- `externalParentId` (`string`): 平台父级字典项主键
- `externalParentName` (`string`): 平台父级字典项名称
- `externalPath` (`string`): 平台字典项路径名称，例：Apparel > Men > T-Shirts
- `platformSchemaKey` (`string`): 平台 schema key，例：SHOPIFY:GLOBAL
- `status` (`string`): 映射状态：ACTIVE 生效 / NEEDS_REVIEW 待人工确认 / REJECTED 已否决 / STALE 上游已变更
- `confidence` (`int32`): 候选匹配置信分，取值 0 到 100
- `rawPayload` (`map<string, object>`): 平台字典项原始快照
- `confirmedAt` (`string (date-time)`): 人工确认映射时间
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 最后更新时间

#### `CatalogChannelDictionaryMappingStatusResponse`
商品发布前基础属性平台映射状态响应。
- `mappingType` (`string`): 映射类型：BRAND / CATEGORY / ATTRIBUTE / ATTRIBUTE_VALUE / VARIATION
- `omsObjectId` (`string`): OMS 主数据对象 id（雪花 ID，字符串传输）
- `omsObjectKey` (`string`): OMS 主数据对象稳定 key，例：MATERIAL:Cotton
- `omsObjectName` (`string`): OMS 主数据对象名称
- `readiness` (`string`): 该对象的映射就绪度，供发布前预检判断是否可推
- `activeMapping` (`CatalogChannelDictionaryMappingResponse`): 当前生效的映射记录，未映射时为 null

#### `CatalogListingPairingActionResponse`
渠道商品配对操作响应。
- `channelListingId` (`string (int64)`)
- `masterVariantId` (`string (int64)`)
- `linkId` (`string (int64)`)

#### `CatalogListingPairingManualLinkRequest`
渠道商品手动绑定请求。
- `masterVariantId*` (`string (int64)`)
- `omsUomCode` (`string`): 这条刊登卖变体的哪个 OMS 单位（master_variant_uom.oms_uom_code）；空 = 变体基准单位
- `dynamicFields` (`map<string, object>`): 渠道侧动态字段键值对，随绑定写入渠道 listing 的动态字段列

#### `CatalogListingPairingResponse`
- `channelListingId` (`string (int64)`)
- `sourceChannel` (`string`): 来源渠道大类，例：SHOPIFY / TIKTOK
- `sourceChannelCode` (`string`): 来源渠道具体编码（区分同类型下的多个店铺）
- `salesChannelId` (`string (int64)`)
- `salesChannelName` (`string`)
- `salesChannelCode` (`string`)
- `channelConnectionStatus` (`string`): 渠道连接关系：CURRENT 当前连接 / REMOVED 失效连接。
- `channelSku` (`string`): 渠道侧 SKU
- `externalProductId` (`string`): 渠道侧商品 ID
- `productIdentifier` (`string`): 商品级显示标识：Shopify handle；无可读编码时退回外部商品 ID。
- `productIdentifierType` (`string`): HANDLE / EXTERNAL_ID，用于标识显示值是可读编码还是系统 ID。
- `externalVariantId` (`string`): 渠道侧规格（变体）ID
- `titleOverride` (`string`): 变体行自身的标题；为空时回退 parentTitle
- `imageOverride` (`string`): 变体行自身的主图；为空时回退 parentImage
- `parentTitle` (`string`): 商品级标题（parent 行），变体行自身无标题时的展示回退
- `parentImage` (`string`): 商品级主图（parent 行），变体行自身无图时的展示回退
- `skuExists` (`boolean`): VARIANT 的渠道 SKU 在主数据中是否已存在；PRODUCT 为 null
- `syncState` (`string`): 渠道同步状态：PENDING 待同步 / CONNECTED 正常 / ERROR 同步异常 / DISABLED 人工禁用 / 渠道侧已删除
- `channelPublishedStatus` (`string`): 最近一次渠道商品状态观察；Shopify 使用 ACTIVE / DRAFT / ARCHIVED。
- `channelStatusObservedAt` (`string (date-time)`): 最近渠道同步观察时间（UTC），不是当前平台实时状态。
- `productOrigin` (`string`): 首次建档来源：CHANNEL_SYNC / OMS_PUBLISH / UNKNOWN。
- `omsLinkStatus` (`string`): OMS 关联汇总：UNLINKED / PARTIAL / LINKED。
- `variantCount` (`int32`)
- `linkedVariantCount` (`int32`)
- `linkedProductCount` (`int32`)
- `linkedMasterProductCode` (`string`): 唯一关联的 OMS 商品编码；多目标时为空。
- `updateTime` (`string (date-time)`): listing 最后更新时间
- `pairStatus` (`string`): VARIANT 的配对状态：PAIRED / UNPAIRED；PRODUCT 为 null
- `linkId` (`string (int64)`)
- `linkedMasterVariantId` (`string (int64)`)
- `linkedMasterVariantSku` (`string`): 已配对的主商品规格 SKU
- `linkedMasterVariantName` (`string`): 已配对的主商品规格名称
- `linkedMasterProductId` (`string (int64)`)
- `linkedMasterProductName` (`string`): 已配对主商品的名称
- `linkedSource` (`string`): 配对关系来源：MANUAL 用户建立 / PUBLISH 推送到渠道后生成

#### `ChannelListingCreateMasterRequest`
创建主数据请求：多选未配对 listing，服务端按 parent 分组建主数据并自动配对。
- `channelListingIds*` (`string (int64)[]`): 待建主数据的渠道 listing id 列表，单次最多 200 条

#### `ChannelListingDetailResponse`
ChannelListing 详情响应（端点 #15）。 比 ListItem 多 raw_payload + channelAttributes（供 View JSON 按钮）。 Stage 2 暂不返回 activePluginExtensions（留给 Stage 4/5）。
- `id` (`string (int64)`): listing ID
- `masterVariantId` (`string (int64)`): 已合并的 master_variant ID
- `masterProductId` (`string (int64)`): 已合并的 master_product ID
- `salesChannelId` (`string (int64)`): 归属销售渠道 ID
- `sourceChannel` (`string`): 来源渠道
- `sourceChannelCode` (`string`): 来源渠道编码
- `externalProductId` (`string`): 外部 product ID
- `externalVariantId` (`string`): 外部 variant ID
- `channelSku` (`string`): 渠道 SKU
- `titleOverride` (`string`): 标题覆盖
- `descriptionOverride` (`string`): 描述覆盖
- `priceOverride` (`number`): 价格覆盖
- `compareAtPrice` (`number`): 划线价
- `currency` (`string`): 币种
- `imageOverride` (`string`): 图片覆盖
- `packageWeight` (`number`): 发货包裹重量
- `packageWeightUom` (`string`): 发货包裹重量单位
- `packageLength` (`number`): 发货包裹长度
- `packageWidth` (`number`): 发货包裹宽度
- `packageHeight` (`number`): 发货包裹高度
- `packageDimensionUom` (`string`): 发货包裹尺寸单位
- `pushEnabled` (`boolean`): 商品级推送策略：是否推送到渠道（无覆盖行时默认 true）
- `reserveMode` (`string`): 商品级推送策略：预留模式 ABSOLUTE / PERCENT；null=不预留
- `reserveValue` (`number`): 商品级推送策略：预留数值（ABSOLUTE 件数 / PERCENT 0~1 小数）；null=不预留
- `syncRatio` (`int32`): 商品级推送策略：同步比例（整数百分比）；null=100%
- `lowStockThreshold` (`number`): 商品级推送策略：低库存预警水位线（base UOM），可售量跌破它即告警；null=回落商户默认，默认也空则不监控
- `publishedStatus` (`string`): 渠道上架状态
- `syncState` (`string`): 同步状态
- `rawPayload` (`map<string, object>`): 原始 payload（View JSON 按钮）
- `channelAttributes` (`map<string, object>`): 渠道扩展属性
- `dynamicFields` (`map<string, object>`): 动态字段
- `lastError` (`string`): 最后错误
- `lastSyncedAt` (`string (date-time)`): 最后同步时间
- `lastDiffAt` (`string (date-time)`): 最后差异检测时间
- `version` (`int32`): 乐观锁版本号
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 更新时间

#### `ChannelListingListItemResponse`
- `id` (`string (int64)`): listing ID
- `masterVariantId` (`string (int64)`): 已合并的 master_variant ID（NULL = 未合并）
- `masterProductId` (`string (int64)`): 已合并的 master_product ID
- `masterVariantSku` (`string`): 已配对 OMS 变体 SKU（未配对为 NULL）
- `masterVariantName` (`string`): 已配对 OMS 变体名称（变体维度名，常空）
- `masterProductName` (`string`): 已配对 OMS 商品名称（master_product.name，展示优先）
- `displayTitle` (`string`): 渠道商品展示名（父行标题 · 变体标题；缺失取非空者）
- `channelAtp` (`number`): 推给本渠道的可推量 channelAtp（base UOM；仅带 salesChannelId 查询时回填）
- `salesChannelId` (`string (int64)`): 归属销售渠道 ID
- `sourceChannel` (`string`): 来源渠道大类
- `sourceChannelCode` (`string`): 来源渠道编码
- `channelSku` (`string`): 渠道 SKU
- `externalProductId` (`string`): 外部 product ID
- `externalVariantId` (`string`): 外部 variant ID
- `titleOverride` (`string`): 标题覆盖
- `priceOverride` (`number`): 价格覆盖
- `compareAtPrice` (`number`): 划线价
- `effectivePrice` (`number`): 有效价格（priceOverride ?? master.basePrice）
- `currency` (`string`): 币种
- `packageWeight` (`number`): 发货包裹重量
- `packageWeightUom` (`string`): 发货包裹重量单位
- `packageLength` (`number`): 发货包裹长度
- `packageWidth` (`number`): 发货包裹宽度
- `packageHeight` (`number`): 发货包裹高度
- `packageDimensionUom` (`string`): 发货包裹尺寸单位
- `pushEnabled` (`boolean`): 商品级推送策略：是否推送到渠道（无覆盖行时默认 true）
- `reserveMode` (`string`): 商品级推送策略：预留模式 ABSOLUTE / PERCENT；null=不预留
- `reserveValue` (`number`): 商品级推送策略：预留数值（ABSOLUTE 件数 / PERCENT 0~1 小数）；null=不预留
- `syncRatio` (`int32`): 商品级推送策略：同步比例（整数百分比）；null=100%
- `lowStockThreshold` (`number`): 商品级推送策略：低库存预警水位线（base UOM），可售量跌破它即告警；null=回落商户默认，默认也空则不监控
- `publishedStatus` (`string`): 渠道上架状态
- `syncState` (`string`): 同步状态
- `lastSyncedAt` (`string (date-time)`): 最后同步时间
- `version` (`int32`): 乐观锁版本号
- `updateTime` (`string (date-time)`): 更新时间

#### `ChannelListingMatchRequest`
实时匹配请求：扫描某渠道未配对 listing 并现场重算匹配。
- `salesChannelId*` (`string (int64)`)

#### `ChannelListingMatchResponse`
实时匹配单行响应。
- `channelListingId` (`string (int64)`)
- `channelSku` (`string`): 该 listing 的渠道 SKU（确认弹窗展示渠道侧）。
- `listingTitle` (`string`): 该 listing 的标题（可空）。
- `masterVariantId` (`string (int64)`)
- `matchBasis` (`string`): 匹配依据：SKU_EXACT / EXTERNAL_ID / GTIN / BRAND_MPN / SKU_SIMILAR。
- `matchedVariantSku` (`string`): 匹配到的主商品规格 SKU（确认弹窗展示 OMS 侧）
- `matchedVariantName` (`string`): 匹配到的主商品规格名称

#### `ChannelListingPairingBatchRequest`
批量配对请求：单次 ≤200 行，逐行 LINK / CREATE_MASTER。
- `rows*` (`ChannelListingPairingBatchRequest.Row[]`): 批量配对行，单次最多 200 行

#### `ChannelListingPairingBatchRequest.Row`
批量配对单行。
- `channelListingId*` (`string (int64)`)
- `action*` (`string`): 枚举: `LINK | CREATE_MASTER`；本行动作：LINK 配到既有主变体 / CREATE_MASTER 新建主数据后自动配对
- `masterVariantId` (`string (int64)`): LINK 时必填：配到的既有主变体 ID。

#### `ChannelListingPairingBatchRowResponse`
批量配对 / 创建主数据的单行响应（逐行结果，失败不整体回滚）。
- `channelListingId` (`string (int64)`)
- `success` (`boolean`): 该行是否处理成功（逐行独立，失败不整体回滚）
- `errorCode` (`string`): 失败机器码（成功为 null）。
- `message` (`string`): 失败的用户可读文案（已脱敏；成功为 null）。
- `masterVariantId` (`string (int64)`): 成功时的主变体 ID（LINK=既有 / CREATE_MASTER=新建）。
- `masterProductId` (`string (int64)`): 成功时的主商品 ID。

#### `ChannelListingPatchRequest`
ChannelListing 补丁请求（端点 #16）。 允许更新： title_override / description_override / price_override / compare_at_price / image_override；sync_state：仅允许 CONNECTED ↔ DISABLED 互转（DomainService 守卫） 推送策略（推送开关 / 预留 / 同步比例）已下沉到商品级覆盖表，走独立批量端点 `POST /push-policy/batch`，不再随本 PATCH 走。 必须带 version（乐观锁）。
- `titleOverride` (`string`): 标题覆盖（NULL 不动，传空串清空）
- `descriptionOverride` (`string`): 描述覆盖
- `priceOverride` (`number`): 价格覆盖（NULL 回退到 master_variant.basePrice）
- `compareAtPrice` (`number`): 划线价
- `imageOverride` (`string`): 主图覆盖
- `syncState` (`string`): 同步状态：仅允许 CONNECTED / DISABLED 互转
- `dynamicFields` (`map<string, object>`): 动态字段，只保存通用渠道镜像结构之外的渠道特殊要求
- `version*` (`int32`): 乐观锁版本号

#### `ChannelListingPushPolicyBatchRequest`
批量设置渠道商品级推送策略入参。 对勾选的 channel_listing 批量应用三旋钮：`reset=true` 时删除覆盖行（回默认——推送、不预留、100%）； 否则按 `pushEnabled / reserveMode / reserveValue / syncRatio` upsert 覆盖行。
- `channelListingIds*` (`string[]`): 勾选的渠道商品 channel_listing.id（雪花 ID 字符串，前端传字符串防精度丢失）。
- `reset` (`boolean`): true = 清空预留、同步比例与预警水位线（推送开关不动）；false = 按下列三旋钮 upsert。
- `pushEnabled` (`int32`): 是否推送：1 推送（默认）/ 0 停推；reset=true 时忽略。
- `reserveMode` (`string`): 预留模式 ABSOLUTE / PERCENT；null = 不预留；reset=true 时忽略。
- `reserveValue` (`number`): 范围: >= 0；预留数值：ABSOLUTE 为件数（≥0）、PERCENT 为 0~1 小数；null = 不预留；reset=true 时忽略。
- `syncRatio` (`int32`): 范围: [0, 500]；同步比例（整数百分比）：100=100%（默认），软上限 500；reset=true 时忽略。
- `lowStockThreshold` (`number`): 低库存预警水位线（base UOM）：折算后的可售量跌破它即产出可售预警。null = 回落商户默认； reset=true 时忽略。必须为正数——压到 0 的情形由安全库存击穿通知负责，两者互斥。 位数按库列 `NUMERIC(20,6)` 拦：整数位超了落库时数值溢出，小数位超了会被数据库四舍五入。

#### `MappingChannelOptionResponse`
「渠道挂载 picker 第一级」响应：销售渠道选项。 列出当前 merchant 下全部可用（ACTIVE）销售渠道——含插件渠道与手动 / EDI 渠道， 给 master_variant 渠道挂载 sheet 用。第二级再按 salesChannelId 拉该渠道 下未挂载的渠道商品行，或直接输入渠道 SKU 建 SKU 型映射。
- `id` (`string (int64)`): 销售渠道 sales_channel.id，第二级 unlinked 接口与 SKU 型 upsert 的入参
- `name` (`string`): 渠道名称（商户可读展示名）
- `code` (`string`): 渠道编码（可空）
- `defaultUomCode` (`string`): 渠道配置的默认下单单位编码（归一化，缺省 EA；渠道 UOM 映射下拉候选）

#### `MasterVariantChannelListingResponse`
master_variant_channel_listing 响应（V42）。 展示给 catalog 管理页"渠道挂载"sheet：一行 = 一个 (variant, channel_listing) 关联。 响应携带 channel_listing 的渠道展示字段，避免前端 N+1。
- `id` (`string (int64)`)
- `masterVariantId` (`string (int64)`)
- `channelListingId` (`string (int64)`)
- `source` (`string`): MANUAL / PUBLISH
- `dynamicFields` (`map<string, object>`): 渠道侧动态字段键值对
- `version` (`int32`): 乐观锁版本号
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 最后更新时间
- `sourceChannel` (`string`): 来源渠道大类：SHOPIFY / TIKTOK / AMAZON / WMS / MANUAL
- `sourceChannelCode` (`string`): 来源渠道具体编码（如 Shopify shop domain）
- `syncState` (`string`): 渠道同步状态
- `channelSku` (`string`): 渠道 SKU
- `externalVariantId` (`string`): 平台侧 variant ID
- `salesChannelId` (`string (int64)`): 归属销售渠道 sales_channel.id
- `bindingType` (`string`): 映射形态：LISTING 锚渠道商品行 / SKU 锚渠道 SKU
- `omsUomCode` (`string`): 这条刊登卖变体的哪个 OMS 单位（master_variant_uom.oms_uom_code）；null = 变体基准单位
- `linkState` (`string`): 关系状态：ACTIVE 当前绑定 / UNLINKED 历史解除
- `unlinkReason` (`string`): 解除原因
- `unlinkedAt` (`string (date-time)`): 解除时间
- `oldChannelLinkId` (`string (int64)`): 解除前的 master_variant_channel_listing.id

#### `MasterVariantChannelListingUnlinkRemovedRequest`
解除已删除渠道商品旧绑定请求。
- `masterProductId*` (`string (int64)`): OMS master_product.id
- `salesChannelId*` (`string (int64)`): 销售渠道 sales_channel.id

#### `MasterVariantChannelListingUpsertRequest`
master_variant_channel_listing 手动 upsert 请求（双形态，两锚二选一）。 LISTING 形态：传 channelListingId（salesChannelId / channelSku 留空）——按 channelListingId 幂等，一个 channel_listing 只能挂到一个 master_variant（DB 唯一约束 uk_mvcl_listing）； 如已挂在其他 variant，后端抛 LISTING_ALREADY_LINKED，调用方需先 DELETE 解绑再重新挂。 SKU 形态：传 salesChannelId + channelSku（channelListingId 留空）——按 (salesChannelId, channelSku) 幂等（大小写不敏感，DB 唯一约束 uk_mvcl_channel_sku）； 同渠道同 SKU 已指向其他 variant 时抛 SKU_BINDING_ALREADY_LINKED。 两形态都不传或都传视为非法入参。提交即标记 source=MANUAL。
- `masterVariantId*` (`string (int64)`): OMS master_variant.id
- `channelListingId` (`string (int64)`): 上游销售渠道商品 channel_listing.id（LISTING 形态锚，二选一）
- `salesChannelId` (`string (int64)`): 销售渠道 sales_channel.id（SKU 形态锚，与 channelSku 成对）
- `channelSku` (`string`): 渠道 SKU（SKU 形态锚，与 salesChannelId 成对）
- `omsUomCode` (`string`): 这条刊登卖变体的哪个 OMS 单位（master_variant_uom.oms_uom_code）；空 = 变体基准单位
- `dynamicFields` (`map<string, object>`): 关联关系级动态字段

#### `MasterVariantLocationResponse`
master_variant_location 响应。 展示给 catalog 管理页：一行 = 一个 (variant, location) 绑定。包含 warehouseSku 和 source 标记，前端展示 source=MANUAL 时给"已被你手动维护"的徽章。
- `id` (`string (int64)`)
- `masterVariantId` (`string (int64)`)
- `locationId` (`string (int64)`)
- `locationName` (`string`): location 名称（响应时附带，避免前端再发一次请求）
- `locationCode` (`string`): location 编码（同名仓库靠它区分，如 FAC58 / FAC133 两个 Texas）
- `locationDetached` (`boolean`): 仓库是否已脱离（来源插件已卸载 / 清单里没有了）：配对保留但这个仓暂时不能用
- `warehouseSku` (`string`): 该仓库侧的当前商品编码（有仓商品编号时按编号解析出的当前货号）
- `externalItemId` (`string`): 仓商品编号；手工录入货号的映射为 null
- `source` (`string`): AUTO / MANUAL
- `version` (`int32`): 乐观锁版本号
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 最后更新时间

#### `MasterVariantLocationUpsertRequest`
master_variant_location 新建绑定请求。 语义：带 externalItemId 时按 (masterVariantId, locationId, externalItemId) 幂等，否则按 (masterVariantId, locationId, warehouseSku) 三元组幂等；已存在则原样返回， 不存在则新建。**不改绑**——同一个 (商品, 仓库) 下再提一个新的 warehouseSku 是 再加一条绑定，要改已有的那条走 PATCH。
- `masterVariantId*` (`string (int64)`): OMS master_variant.id
- `locationId*` (`string (int64)`): location.id
- `warehouseSku*` (`string`): 仓库视角 SKU
- `externalItemId` (`string`): 仓商品编号；从已同步仓商品选择时必传，手工录入货号时不传

#### `MasterVariantLocationWarehouseSkuUpdateRequest`
master_variant_location 改绑请求：把某一条已有绑定指向另一个仓库货号。 要改哪一条由路径上的主键说了算——一个商品在同一个仓可能绑了好几个货号， (商品, 仓库) 已经不能唯一定位一条绑定了。
- `warehouseSku*` (`string`): 改绑到的仓库视角 SKU
- `externalItemId` (`string`): 改绑到的仓商品编号；null 表示手工录入货号

#### `MasterVariantUomUpsertRequest`
OMS SKU 单位换算保存请求。
- `id` (`string (int64)`)
- `masterVariantId*` (`string (int64)`)
- `omsUomCode*` (`string`): OMS 单位编码
- `quantityInBase*` (`number`): 范围: >= 0.000001；折算为基准单位的数量（1 个本单位 = 该数量个基准单位），须大于 0
- `isBase` (`boolean`): 是否设为该 SKU 的基准单位
- `packaging` (`UomPackagingRequest`): 整件尺寸、重量与条码，整组提交：给了就整组覆盖（组内为 null 即清空），不给则不动

#### `ProductPairingChannelStatsResult`
单渠道商品映射工作台的四态计数（筛选 chips 用）。 口径与列表的单渠道行状态同源（`ProductPairingChannelStateEnum` 三态互斥）， all = unpaired + uomMissing + paired。不受关键词搜索影响（chips 反映渠道全量）。
- `all` (`string (int64)`): 参与配对的活跃主商品变体总数
- `unpaired` (`string (int64)`): 本渠道未配对数
- `uomMissing` (`string (int64)`): 本渠道已配对但换算缺失 / 异常数
- `paired` (`string (int64)`): 本渠道已配对且换算正常数

#### `ProductPairingDetailResponse`
商品配对详情响应。
- `masterVariant` (`ProductPairingDetailResponse.MasterVariantSummary`): 被配对的主商品规格摘要
- `omsUoms` (`ProductPairingDetailResponse.OmsUom[]`): 该 SKU 的 OMS 单位列表
- `channelPairings` (`ProductPairingDetailResponse.ChannelPairing[]`): 渠道侧配对清单
- `warehousePairings` (`ProductPairingDetailResponse.WarehousePairing[]`): 仓库侧配对清单

#### `ProductPairingDetailResponse.ChannelPairing`
- `linkId` (`string (int64)`)
- `channelListingId` (`string (int64)`)
- `sourceChannel` (`string`): 渠道 listing 的来源渠道标识，如 SHOPIFY / TIKTOK
- `sourceChannelCode` (`string`): 来源渠道实例编码（区分同类型的多个店铺）
- `salesChannelId` (`string (int64)`)
- `salesChannelName` (`string`): 销售渠道名称
- `channelSku` (`string`): 渠道侧 SKU
- `externalProductId` (`string`): 渠道侧商品 ID
- `externalVariantId` (`string`): 渠道侧规格（变体）ID
- `title` (`string`): 渠道侧商品标题
- `pairStatus` (`string`): 配对关系状态：BOUND 全部已配对 / UNBOUND 全部未配对 / PARTIAL 部分已配对 / 无目标时为空态
- `matchHint` (`string`): 配对来源提示，取渠道关联行的 source：MANUAL 用户建立 / PUBLISH 推送到渠道后生成
- `uomStatus` (`string`): 该配对的 UOM 聚合状态：NORMAL / MISSING / PARTIAL / CONFLICT / WAREHOUSE_DICT_MISMATCH / ARCHIVED
- `omsUomCode` (`string`): 这条刊登卖变体的哪个 OMS 单位；null = 变体基准单位。

#### `ProductPairingDetailResponse.MasterVariantSummary`
- `id` (`string (int64)`)
- `bundle` (`boolean`)
- `enabled` (`boolean`): 商品与 SKU 都启用。没启用的不能新增渠道映射，已有的保留
- `productId` (`string (int64)`)
- `sku` (`string`): 主商品规格 SKU
- `name` (`string`): 主商品规格名称
- `productName` (`string`): 所属主商品名称
- `imageUrl` (`string`): 主图 URL
- `baseUomCode` (`string`): OMS 基准单位编码
- `baseUomName` (`string`): OMS 基准单位名称

#### `ProductPairingDetailResponse.OmsUom`
- `id` (`string (int64)`)
- `omsUomCode` (`string`): OMS 单位编码
- `quantityInBase` (`number`): 折算为基准单位的数量（1 个本单位 = 该数量个基准单位）
- `isBase` (`boolean`): 是否基准单位
- `source` (`string`): 维护来源：AUTO 系统或插件同步生成 / MANUAL 用户手动维护
- `status` (`string`): 记录状态：ACTIVE 有效 / MISSING 缺失 / CONFLICT 冲突 / ARCHIVED 上游已失效

#### `ProductPairingDetailResponse.WarehousePairing`
- `mappingId` (`string (int64)`)
- `locationId` (`string (int64)`)
- `locationName` (`string`): 仓库名称
- `locationCode` (`string`): 仓库编码（同名仓库靠它区分，如 FAC58 / FAC133 两个 Texas）。
- `locationDetached` (`boolean`): 仓库是否已脱离（来源插件已卸载 / 清单里没有了）：配对保留但这个仓暂时不能用
- `pluginInstallationCode` (`string`): 承接该仓库的插件安装实例编码
- `warehouseSku` (`string`): 仓库侧商品编码
- `warehouseItemName` (`string`): 仓库侧商品名称
- `pairStatus` (`string`): 配对关系状态：BOUND 全部已配对 / UNBOUND 全部未配对 / PARTIAL 部分已配对 / 无目标时为空态
- `source` (`string`): 关联来源：AUTO 仓库同步自动生成 / MANUAL 运营手动维护（MANUAL 行不被 AUTO 覆盖）
- `uomStatus` (`string`): 该配对的 UOM 聚合状态：NORMAL / MISSING / PARTIAL / CONFLICT / WAREHOUSE_DICT_MISMATCH / ARCHIVED
- `uoms` (`ProductPairingUomResponse[]`): 该配对下的全部单位映射行
- `availableUoms` (`ProductPairingItemResponse.WarehouseUomOption[]`): 该仓库商品同步来的单位字典选项（前端 UOM 下拉候选；空 = 字典未同步，退化为手输）。

#### `ProductPairingItemResponse`
- `masterProductId` (`string (int64)`)
- `masterProductName` (`string`): 所属主商品名称
- `masterVariantId` (`string (int64)`)
- `masterVariantSku` (`string`): 主商品规格 SKU
- `masterVariantName` (`string`): 主商品规格名称
- `bundle` (`boolean`): 是否组套：组套没有自己的仓库商品，库存按组件算，仓库轴恒为无目标
- `imageUrl` (`string`): 主图 URL
- `baseUomCode` (`string`): OMS 基准单位编码
- `baseUomName` (`string`): OMS 基准单位名称
- `omsUoms` (`ProductPairingItemResponse.OmsUom[]`): 该 SKU 的 OMS 单位列表（矩阵子行：每个 OMS UOM 一行）。
- `channelPairedCount` (`int32`): 已配对的渠道数
- `channelTargetCount` (`int32`): 可配对的渠道目标总数
- `channelPairStatus` (`string`): 渠道轴配对关系状态：BOUND 全部已配对 / UNBOUND 全部未配对 / PARTIAL 部分已配对 / 无目标时为空态
- `channelUomStatus` (`string`): 渠道轴 UOM 聚合状态：NORMAL / MISSING / PARTIAL / CONFLICT / ARCHIVED
- `channelPairings` (`ProductPairingItemResponse.ChannelPairingSummary[]`): 渠道侧配对摘要清单
- `channelState` (`string`): 单渠道模式的三态（UNPAIRED / UOM_MISSING / PAIRED）；未按渠道收窄时为 null
- `warehousePairedCount` (`int32`): 已配对的仓库数
- `warehouseTargetCount` (`int32`): 可配对的仓库目标总数；组套为 0
- `warehousePairStatus` (`string`): 仓库轴配对关系状态：BOUND / UNBOUND / PARTIAL / 无目标时为空态
- `warehouseUomStatus` (`string`): 仓库轴 UOM 聚合状态：NORMAL / MISSING / PARTIAL / CONFLICT / WAREHOUSE_DICT_MISMATCH / ARCHIVED
- `warehousePairings` (`ProductPairingItemResponse.WarehousePairingSummary[]`): 仓库侧配对摘要清单
- `uomStatus` (`string`): 渠道轴与仓库轴合并后的整行 UOM 聚合状态
- `lastPairingUpdateTime` (`string (date-time)`): 该 SKU 配对关系的最后更新时间

#### `ProductPairingItemResponse.ChannelPairingSummary`
- `linkId` (`string (int64)`): 映射行 ID（master_variant_channel_listing.id，格内增删 UOM / 解绑用）。
- `channelListingId` (`string (int64)`)
- `sourceChannel` (`string`): 渠道 listing 的来源渠道标识，如 SHOPIFY / TIKTOK
- `sourceChannelCode` (`string`): 来源渠道实例编码（区分同类型的多个店铺）
- `salesChannelId` (`string (int64)`)
- `salesChannelName` (`string`): 销售渠道名称
- `channelSku` (`string`): 渠道侧 SKU
- `externalProductId` (`string`): 渠道侧商品 ID
- `externalVariantId` (`string`): 渠道侧规格（变体）ID
- `title` (`string`): 渠道侧商品标题
- `source` (`string`): 关联来源（MANUAL / AUTO）。
- `uomStatus` (`string`): 该配对的 UOM 聚合状态。
- `omsUomCode` (`string`): 这条刊登卖变体的哪个 OMS 单位；null = 变体基准单位。

#### `ProductPairingItemResponse.OmsUom`
- `id` (`string (int64)`)
- `omsUomCode` (`string`): OMS 单位编码
- `quantityInBase` (`number`): 折算为基准单位的数量（1 个本单位 = 该数量个基准单位）
- `isBase` (`boolean`): 是否基准单位
- `source` (`string`): 维护来源：AUTO 系统或插件同步生成 / MANUAL 用户手动维护
- `status` (`string`): 记录状态：ACTIVE 有效 / MISSING 缺失 / CONFLICT 冲突 / ARCHIVED 上游已失效

#### `ProductPairingItemResponse.WarehousePairingSummary`
- `mappingId` (`string (int64)`)
- `locationId` (`string (int64)`)
- `locationName` (`string`): 仓库名称
- `locationCode` (`string`): 仓库编码（同名仓库靠它区分）。
- `pluginInstallationCode` (`string`): 承接该仓库的插件安装实例编码
- `warehouseSku` (`string`): 仓库侧商品编码
- `warehouseItemName` (`string`): 仓库侧商品名称
- `source` (`string`): 关联来源（MANUAL / AUTO，AUTO 行需先转 MANUAL 才能删）。
- `uomStatus` (`string`): 该配对的 UOM 聚合状态。
- `uoms` (`ProductPairingUomResponse[]`): 该配对下的全部单位映射行（矩阵格内直接展示与编辑）。
- `availableUoms` (`ProductPairingItemResponse.WarehouseUomOption[]`): 该仓库商品同步来的单位字典选项（前端 UOM 下拉候选；空 = 字典未同步，退化为手输）。

#### `ProductPairingItemResponse.WarehouseUomOption`
- `uomCode` (`string`): 仓库单位编码（Code，权威）
- `uomName` (`string`): 仓库单位展示名（Name，仅显示）

#### `ProductPairingTargetsResponse`
商品配对目标集响应（矩阵页列头：渠道 + 仓库两个维度）。
- `channels` (`ProductPairingTargetsResponse.ChannelTarget[]`): 可配对的渠道列头清单
- `warehouses` (`ProductPairingTargetsResponse.WarehouseTarget[]`): 可配对的仓库列头清单

#### `ProductPairingTargetsResponse.ChannelTarget`
- `id` (`string (int64)`)
- `name` (`string`): 渠道名称
- `code` (`string`): 渠道编码
- `defaultUomCode` (`string`): 渠道配置的默认下单单位编码（归一化，缺省 EA；渠道 UOM 映射下拉候选）

#### `ProductPairingTargetsResponse.WarehouseTarget`
- `id` (`string (int64)`)
- `name` (`string`): 仓库名称
- `code` (`string`): 仓库编码（同名仓库靠它区分）。
- `pluginInstallationCode` (`string`): 承接该仓库的插件安装实例编码

#### `ProductPairingUomResponse`
商品配对 UOM 响应。
- `id` (`string (int64)`)
- `uomCode` (`string`): 仓库 UOM 编码（Code，权威）
- `uomName` (`string`): 仓库 UOM 展示名（Name，仅显示）
- `omsUomId` (`string (int64)`)
- `omsUomCode` (`string`): 映射到的 OMS 单位编码
- `quantityInOmsUom` (`number`): 1 个仓库 / 渠道单位折算为多少个该 OMS 单位
- `omsBaseUomCode` (`string`): 该 SKU 的 OMS 基准单位编码
- `omsBaseUomName` (`string`): 该 SKU 的 OMS 基准单位名称
- `quantityInOmsBase` (`number`): 1 个仓库 / 渠道单位折算为多少个 OMS 基准单位
- `isDefaultOutboundUom` (`boolean`): 是否为该配对的默认出库单位
- `source` (`string`): 维护来源：AUTO 系统或插件同步生成 / MANUAL 用户手动维护
- `status` (`string`): 记录状态：ACTIVE 有效 / MISSING 缺失 / CONFLICT 冲突 / ARCHIVED 上游已失效

#### `UnlinkedChannelListingResponse`
"渠道挂载 picker 第二级"listing 候选响应（issue #20）。 返回指定 installationCode 下的 channel_listing 行，给前端 picker 展示。已被别的 master_variant 关联的也一并返回并用 `#linkedVariantSku` 标出——藏起来商户只会 看到空列表，分不清是渠道没同步过来还是已经被占了。仅 variant listing （external_variant_id IS NOT NULL），parent listing 不参与挂载。
- `id` (`string (int64)`): channel_listing.id（前端 PUT MVCL 时回传）
- `channelSku` (`string`): 渠道 SKU（如 IP17-BLUE-256）
- `externalVariantId` (`string`): 外部 variant id（Shopify 使用数字型 variant id，如 9527001）
- `titleOverride` (`string`): 变体标题（如 Shopify variant 的 option 名 "Sunset"，可空）
- `productTitle` (`string`): 商品标题，从同 product 的 parent listing（external_variant_id IS NULL）反查得到。 用于 picker 主标题展示，例如 "Snowboard"；同 product 多 variant 时所有候选行共享。
- `imageOverride` (`string`): 渠道侧主图 URL（channel_listing.image_override），可空。 用于 picker 缩略图展示。
- `linkedVariantSku` (`string`): 关联该 listing 的 OMS 商品 SKU；null 表示未被关联、可选。 一条 channel_listing 至多被一个 master_variant 关联。

#### `UnlinkedLocationItemResponse`
"仓库配对 picker"仓库商品候选响应。 返回指定 location 下的全部 location_item 候选。已经被绑走的也一并返回并用 `#linkedVariantSkus` 标出——藏起来商户只会看到空列表，分不清是仓库没同步过来 还是已经被绑了。
- `externalItemId` (`string`): 外部主键（如 ITEM-10079941）
- `externalItemCode` (`string`): 仓库商品编码（= warehouseSku，前端 PUT variant-locations 时回传）
- `name` (`string`): 商品展示名
- `linkedVariantSkus` (`string[]`): 已绑定该仓库货号的 OMS 商品 SKU 列表；空表示还没人绑。 同一个仓库货号可以被同仓多个商品绑走（这些商品共享同一份实物库存），所以是列表。 绑定指向的商品查不到时，该位置是空串。
- `linkedToCurrentVariant` (`boolean`): 当前正在配对的这个商品是否已经绑了它。 true 时前端禁选：同一条绑定重复建没有意义。查询没带 masterVariantId 时恒为 false。

#### `UomPackagingRequest`
单位整件的尺寸、重量与条码（如整箱）。基准单位不填，取变体本体尺寸。 **整组提交**：外层请求带了本对象，就以本对象覆盖全部 7 个字段，字段为 null 即清空； 外层请求不带本对象则一个字段都不动（配对页只改换算时不会冲掉尺寸重量）。
- `length` (`number`): 范围: >= 0；长
- `width` (`number`): 范围: >= 0；宽
- `height` (`number`): 范围: >= 0；高
- `dimensionUom` (`string`): 长宽高的单位：cm / mm / m / in
- `weight` (`number`): 范围: >= 0；整件毛重
- `weightUom` (`string`): 重量单位：kg / g / lb / oz
- `barcode` (`string`): 长度: [0, 64]；该单位的条码（如箱条码）

#### `UpstreamMappingExceptionResult`
上游映射例外的两方向汇总：各渠道有多少刊登没认领、各仓库连接有多少货号没认领。 两个方向的条目单位一致（都是「上游的一个对象」），所以 `total` 是两边相加。 注意这与连接中心那两个方向相反的统计不同——那边一个数的是货号、一个数的是我方商品，不能相加。
- `channels` (`UpstreamMappingExceptionResult.ChannelEntry[]`): 有例外的渠道，没例外的不出现
- `warehouses` (`UpstreamMappingExceptionResult.WarehouseEntry[]`): 有例外的仓库连接，没例外的不出现
- `total` (`int64 (number | string)`): 两个方向的例外条目总数，为 0 时页面不显示横幅

#### `UpstreamMappingExceptionResult.ChannelEntry`
- `salesChannelId` (`string (int64)`): 渠道主键，前端据此跳对应渠道连接的商品映射抽屉
- `name` (`string`): 渠道名
- `count` (`int64 (number | string)`): 该渠道下没认领的刊登数

#### `UpstreamMappingExceptionResult.WarehouseEntry`
- `installationCode` (`string`): 仓库连接的插件安装编码，前端据此跳对应仓库连接的商品映射抽屉
- `name` (`string`): 连接显示名，取插件安装的 displayName，查不到时回落编码
- `count` (`int64 (number | string)`): 该连接下没认领的货号数

#### `VariantLocationAutoLinkPreviewResponse`
一键映射预览的一行：一个商品规格，加上它将要建进的仓库。
- `masterVariantId` (`string (int64)`)
- `sku` (`string`)
- `variantName` (`string`): 商品规格名称
- `locations` (`VariantLocationAutoLinkTargetResponse[]`): 将要建进的仓库，至少一个

#### `VariantLocationAutoLinkPreviewResultResponse`
一键映射预览结果。在售的仓库商品太多时不逐个预览，前端据 `previewable` 改为提示后提交后台任务。
- `availableItemCount` (`int64 (number | string)`): 这条连接下在售的仓库商品数
- `previewable` (`boolean`): 能否逐个预览；为 false 时 rows 为空，确认后交给任务中心按批建立全部能建的映射
- `previewLimit` (`int32`): 能逐个预览的在售仓库商品数上限
- `rows` (`VariantLocationAutoLinkPreviewResponse[]`): 候选，一个商品规格一行

#### `VariantLocationAutoLinkRequest`
一键映射落库请求：商户在预览里勾选了哪些商品。
- `installationCode*` (`string`): 这条仓库连接的安装编码
- `masterVariantIds*` (`string (int64)[]`): 商户勾选的商品规格 id。 上限与逐个预览的上限相同：预览最多列这么多个在售仓库商品，候选不会更多；连接再大就不预览， 改走任务中心。服务端只认「这条连接下确实还能建」的那部分，多传的 id 落不到任何一行。

#### `VariantLocationAutoLinkResultResponse`
一键映射落库结果计数。
- `created` (`int32`): 实际新建的映射行数
- `skipped` (`int32`): 跳过的：槽位已有映射，或该仓库货号已绑给别的商品

#### `VariantLocationAutoLinkTargetResponse`
一键映射预览行里的一个仓库。
- `locationId` (`string (int64)`)
- `locationName` (`string`)
- `locationCode` (`string`)

#### `VariantLocationUomPairingUpsertRequest`
仓库/WMS 商品配对 UOM 保存请求。
- `id` (`string (int64)`)
- `variantLocationId*` (`string (int64)`)
- `warehouseUomCode*` (`string`): 仓库侧单位编码，与 OMS 单位建立映射的仓库一侧键
- `omsUomId*` (`string (int64)`)
- `quantityInOmsUom` (`number`): 兼容保留字段，保存时忽略。
- `isDefaultInventoryUom` (`boolean`): 兼容保留字段，保存时忽略。
- `isDefaultOutboundUom` (`boolean`): 兼容保留字段，保存时忽略。
