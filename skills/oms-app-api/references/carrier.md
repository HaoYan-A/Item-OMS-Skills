# 承运商、发货账户与配送服务映射

> 涵盖：承运商主数据、发货账户、运输服务目录、配送服务档位与映射矩阵、物流映射候选。共 **30** 个端点、**32** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **Carrier 承运商主数据**（7）
  - `GET /app-api/v1/carriers` — 分页查询承运商（内置 + 当前租户自定义）
  - `POST /app-api/v1/carriers` — 创建自定义承运商
  - `GET /app-api/v1/carriers/{id}` — 获取承运商详情
  - `PUT /app-api/v1/carriers/{id}` — 更新自定义承运商（内置承运商不可编辑）
  - `DELETE /app-api/v1/carriers/{id}` — 删除自定义承运商（内置承运商不可删除）
  - `POST /app-api/v1/carriers/{id}/merge` — 把自动创建的承运商归到已有承运商（记该来源的确认并停用它，历史单据不改）
  - `GET /app-api/v1/carriers/active` — 列出启用承运商（内置 + 当前租户自定义），供下拉选择
- **DeliveryService 配送服务档位（商户端）**（4）
  - `GET /app-api/v1/delivery-services` — 列出可选的启用档位（下拉用）
  - `POST /app-api/v1/delivery-services` — 创建自定义档位
  - `PUT /app-api/v1/delivery-services/{id}` — 更新自定义档位（内置档位只读）
  - `DELETE /app-api/v1/delivery-services/{id}` — 删除自定义档位（被映射或兜底引用时拒删）
- **DeliveryService 配送服务映射（商户端）**（8）
  - `POST /app-api/v1/delivery-service-mappings/channel-values` — 渠道列格新增一条原文标签
  - `DELETE /app-api/v1/delivery-service-mappings/channel-values/{id}` — 删除渠道列格的一条原文标签
  - `GET /app-api/v1/delivery-service-mappings/external-delivery-services` — 拉外部配送服务档位候选（渠道/仓库插件清单，fail-soft）
  - `PUT /app-api/v1/delivery-service-mappings/fallback` — 保存某列兜底策略
  - `PUT /app-api/v1/delivery-service-mappings/location-values` — 仓库列格 upsert（一格一值，已有则覆盖）
  - `DELETE /app-api/v1/delivery-service-mappings/location-values/{id}` — 清空仓库列格
  - `GET /app-api/v1/delivery-service-mappings/matrix` — 读矩阵整表（行 + 全部单元格 + 按列兜底）
  - `GET /app-api/v1/delivery-service-mappings/targets` — 矩阵列头（全部可用渠道 + 绑插件仓库 + 可见承运商）
- **Logistics 物流映射候选（商户端）**（1）
  - `GET /app-api/v1/logistics-candidates/warehouses` — 拉渠道仓库候选（物流映射级联共用）
- **Shipping Accounts**（5）
  - `GET /app-api/v1/shipping-accounts` — 列出全部发货账户
  - `PUT /app-api/v1/shipping-accounts/{id}/alias` — 设置或清除发货账户别名
  - `PUT /app-api/v1/shipping-accounts/{id}/enabled` — 启用或停用发货账户
  - `GET /app-api/v1/shipping-accounts/{id}/services` — 列出某发货账户下的运输服务
  - `PUT /app-api/v1/shipping-accounts/{id}/services/{serviceId}/enabled` — 启用或停用某账户下的一项运输服务
- **Shipping Catalog**（4）
  - `GET /app-api/v1/shipping-catalog/{installationCode}/services` — 列出这条连接下的全部运输服务及各自归到的运输档位
  - `POST /app-api/v1/shipping-catalog/{installationCode}/sync` — 手动同步某条物流连接的发货账户与运输服务
  - `GET /app-api/v1/shipping-catalog/{installationCode}/sync-status` — 查这条连接当下的同步状态与最近一轮结果
  - `GET /app-api/v1/shipping-catalog/connections` — 列出能拉目录的物流连接
- **Shipping Services**（1）
  - `PUT /app-api/v1/shipping-services/{id}/delivery-service` — 设置该运输服务归到哪个运输档位

## 接口详情

### Carrier 承运商主数据

#### `GET /app-api/v1/carriers` — 分页查询承运商（内置 + 当前租户自定义）
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`): 关键字，模糊匹配承运商编码 / 中英文名
  - `region` (`string`): 按地区分组过滤：US / CN / INTL
  - `status` (`string`): 按状态过滤：ACTIVE 启用 / INACTIVE 停用
- **Response** (`RespData.data`): `RespPage<CarrierResponse>`

#### `POST /app-api/v1/carriers` — 创建自定义承运商
- **Body** (`application/json`, 必填): `CarrierCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/carriers/{id}` — 获取承运商详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CarrierResponse`

#### `PUT /app-api/v1/carriers/{id}` — 更新自定义承运商（内置承运商不可编辑）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CarrierUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/carriers/{id}` — 删除自定义承运商（内置承运商不可删除）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/carriers/{id}/merge` — 把自动创建的承运商归到已有承运商（记该来源的确认并停用它，历史单据不改）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CarrierMergeRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/carriers/active` — 列出启用承运商（内置 + 当前租户自定义），供下拉选择
- **Response** (`RespData.data`): `CarrierResponse[]`

### DeliveryService 配送服务档位（商户端）

#### `GET /app-api/v1/delivery-services` — 列出可选的启用档位（下拉用）
- **Response** (`RespData.data`): `DeliveryServiceOptionView[]`

#### `POST /app-api/v1/delivery-services` — 创建自定义档位
- **Body** (`application/json`, 必填): `DeliveryServiceCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `PUT /app-api/v1/delivery-services/{id}` — 更新自定义档位（内置档位只读）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `DeliveryServiceUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/delivery-services/{id}` — 删除自定义档位（被映射或兜底引用时拒删）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

### DeliveryService 配送服务映射（商户端）

#### `POST /app-api/v1/delivery-service-mappings/channel-values` — 渠道列格新增一条原文标签
- **Body** (`application/json`, 必填): `DeliveryServiceChannelValueCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `DELETE /app-api/v1/delivery-service-mappings/channel-values/{id}` — 删除渠道列格的一条原文标签
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/delivery-service-mappings/external-delivery-services` — 拉外部配送服务档位候选（渠道/仓库插件清单，fail-soft）
- **Query 参数**:
  - `side*` (`string`): 枚举: `CHANNEL | WAREHOUSE`（映射方向）
  - `scopeRefId*` (`string (int64)`)
  - `keyword` (`string`)
  - `page` (`int32`)
  - `pageSize` (`int32`)
  - `channelWarehouseId` (`string`)
- **Response** (`RespData.data`): `DeliveryServiceExternalOptionPageResponse`

#### `PUT /app-api/v1/delivery-service-mappings/fallback` — 保存某列兜底策略
- **Body** (`application/json`, 必填): `DeliveryServiceFallbackRequest`
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/v1/delivery-service-mappings/location-values` — 仓库列格 upsert（一格一值，已有则覆盖）
- **Body** (`application/json`, 必填): `DeliveryServiceLocationValueUpsertRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `DELETE /app-api/v1/delivery-service-mappings/location-values/{id}` — 清空仓库列格
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/delivery-service-mappings/matrix` — 读矩阵整表（行 + 全部单元格 + 按列兜底）
- **Response** (`RespData.data`): `DeliveryServiceMatrixResponse`

#### `GET /app-api/v1/delivery-service-mappings/targets` — 矩阵列头（全部可用渠道 + 绑插件仓库 + 可见承运商）
- **Response** (`RespData.data`): `DeliveryServiceTargetsResponse`

### Logistics 物流映射候选（商户端）

#### `GET /app-api/v1/logistics-candidates/warehouses` — 拉渠道仓库候选（物流映射级联共用）
- **Query 参数**: `side*` (`string`, 枚举: `CHANNEL | WAREHOUSE`（映射方向）)；`scopeRefId*` (`string (int64)`)
- **Response** (`RespData.data`): `WarehouseExternalOptionPageResponse`

### Shipping Accounts

#### `GET /app-api/v1/shipping-accounts` — 列出全部发货账户
- **Response** (`RespData.data`): `ShippingAccountView[]`

#### `PUT /app-api/v1/shipping-accounts/{id}/alias` — 设置或清除发货账户别名
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `ShippingAccountAliasRequest`
- **Response** (`RespData.data`): `null`（无业务载荷）

#### `PUT /app-api/v1/shipping-accounts/{id}/enabled` — 启用或停用发货账户
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `ShippingEnabledRequest`
- **Response** (`RespData.data`): `null`（无业务载荷）

#### `GET /app-api/v1/shipping-accounts/{id}/services` — 列出某发货账户下的运输服务
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `ShippingAccountServiceView[]`

#### `PUT /app-api/v1/shipping-accounts/{id}/services/{serviceId}/enabled` — 启用或停用某账户下的一项运输服务
- **Path 参数**: `id*` (`string (int64)`)；`serviceId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `ShippingEnabledRequest`
- **Response** (`RespData.data`): `null`（无业务载荷）

### Shipping Catalog

#### `GET /app-api/v1/shipping-catalog/{installationCode}/services` — 列出这条连接下的全部运输服务及各自归到的运输档位
- **Path 参数**: `installationCode*` (`string`)
- **Response** (`RespData.data`): `ShippingCatalogServiceView[]`

#### `POST /app-api/v1/shipping-catalog/{installationCode}/sync` — 手动同步某条物流连接的发货账户与运输服务
- **Path 参数**: `installationCode*` (`string`)
- **Response** (`RespData.data`): `ShippingCatalogSyncResult`

#### `GET /app-api/v1/shipping-catalog/{installationCode}/sync-status` — 查这条连接当下的同步状态与最近一轮结果
- **Path 参数**: `installationCode*` (`string`)
- **Response** (`RespData.data`): `ShippingCatalogSyncStatusResult`

#### `GET /app-api/v1/shipping-catalog/connections` — 列出能拉目录的物流连接
- **Response** (`RespData.data`): `ShippingCatalogConnectionResult[]`

### Shipping Services

#### `PUT /app-api/v1/shipping-services/{id}/delivery-service` — 设置该运输服务归到哪个运输档位
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `ShippingServiceMappingRequest`
- **Response** (`RespData.data`): `null`（无业务载荷）

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `CarrierCreateRequest`
- `code*` (`string`): 长度: [0, 64]；格式: `[A-Z0-9_]+`；承运商业务编码，稳定标识（大写字母 / 数字 / 下划线），例：UPS、FEDEX、SF
- `nameZh*` (`string`): 长度: [0, 128]；承运商中文名，例：顺丰速运
- `nameEn*` (`string`): 长度: [0, 128]；承运商英文名，例：SF Express
- `scac` (`string`): 长度: [0, 16]；标准承运商字母码 SCAC（NMFTA 行业标准，EDI / 货运用），例：UPSN
- `trackingUrlTemplate` (`string`): 长度: [0, 512]；追踪链接模板，含 {tracking_number} 占位；回传渠道时拼成可点链接
- `region` (`string`): 长度: [0, 32]；所属地区分组，展示与筛选用：US 美国 / CN 中国 / INTL 国际
- `status*` (`string`): 格式: `ACTIVE|INACTIVE`；状态：ACTIVE 启用 / INACTIVE 停用
- `sort` (`int32`): 排序值，越小越靠前
- `remark` (`string`): 长度: [0, 512]；备注

#### `CarrierMergeRequest`
把自动创建的承运商归到已有承运商的请求体。
- `targetCarrierId*` (`string (int64)`): 归并目标：另一家启用中的承运商 id

#### `CarrierResponse`
- `id` (`string (int64)`): 内置承运商为种子小 ID（低于 JS 安全整数），框架仅超阈值才转 String，需显式声明
- `code` (`string`): 承运商业务编码，稳定标识，例：UPS、FEDEX、SF
- `nameZh` (`string`): 承运商中文名
- `nameEn` (`string`): 承运商英文名
- `scac` (`string`): 标准承运商字母码 SCAC（NMFTA 行业标准，EDI / 货运用）
- `trackingUrlTemplate` (`string`): 追踪链接模板，含 {tracking_number} 占位
- `region` (`string`): 所属地区分组：US 美国 / CN 中国 / INTL 国际
- `status` (`string`): 状态：ACTIVE 启用 / INACTIVE 停用
- `sort` (`int32`): 排序值，越小越靠前
- `remark` (`string`): 备注
- `builtin` (`boolean`): 是否平台内置承运商：true 只可停用不可编辑其他字段、不可删除；false 自定义可增删改
- `autoCreated` (`boolean`): 是否识别器认不出外部承运商时自动创建的；是的话可「归到已有承运商」
- `sourceText` (`string`): 自动创建时的外部原文，例：Speedy Express
- `sourceSide` (`string`): 自动创建时的来源侧：CHANNEL 销售渠道 / WAREHOUSE 仓库
- `sourceScopeRefId` (`string (int64)`): 自动创建时的来源作用域：CHANNEL 为销售渠道 id，WAREHOUSE 为仓库 id
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 最后更新时间

#### `CarrierUpdateRequest`
- `code*` (`string`): 长度: [0, 64]；格式: `[A-Z0-9_]+`；承运商业务编码，稳定标识（大写字母 / 数字 / 下划线），例：UPS、FEDEX、SF
- `nameZh*` (`string`): 长度: [0, 128]；承运商中文名，例：顺丰速运
- `nameEn*` (`string`): 长度: [0, 128]；承运商英文名，例：SF Express
- `scac` (`string`): 长度: [0, 16]；标准承运商字母码 SCAC（NMFTA 行业标准，EDI / 货运用），例：UPSN
- `trackingUrlTemplate` (`string`): 长度: [0, 512]；追踪链接模板，含 {tracking_number} 占位；回传渠道时拼成可点链接
- `region` (`string`): 长度: [0, 32]；所属地区分组，展示与筛选用：US 美国 / CN 中国 / INTL 国际
- `status*` (`string`): 格式: `ACTIVE|INACTIVE`；状态：ACTIVE 启用 / INACTIVE 停用
- `sort` (`int32`): 排序值，越小越靠前
- `remark` (`string`): 长度: [0, 512]；备注

#### `DeliveryServiceChannelValueCreateRequest`
渠道列格新增一条原文标签请求。
- `deliveryServiceId*` (`string (int64)`): OMS 配送服务档位 id
- `salesChannelId*` (`string (int64)`): 销售渠道 id（矩阵渠道列）
- `externalValue*` (`string`): 长度: [0, 128]；渠道配送服务原文，如 CODX-GROUND

#### `DeliveryServiceCreateRequest`
创建自定义配送服务档位请求。
- `code*` (`string`): 长度: [0, 64]；档位编码（统一转大写），如 FREIGHT
- `nameEn*` (`string`): 长度: [0, 128]；英文名
- `nameZh` (`string`): 长度: [0, 128]；中文名，缺省回退英文名
- `remark` (`string`): 长度: [0, 512]；备注

#### `DeliveryServiceExternalOptionPageResponse`
仓库配送服务档位候选页响应。
- `options` (`DeliveryServiceExternalOptionPageResponse.OptionItem[]`): 本页仓库配送服务档位候选项
- `hasMore` (`boolean`): 是否还有下一页
- `reason` (`string`): 平台中立的候选失败原因；null 表示正常或插件不支持

#### `DeliveryServiceExternalOptionPageResponse.OptionItem`
- `value` (`string`): 外部配送服务值，落到映射格的 externalValue
- `label` (`string`): 外部配送服务展示标签
- `channelDeliveryOptionId` (`string`): 查询承运商候选所需的渠道配送方案 ID，与映射值分离

#### `DeliveryServiceFallbackRequest`
保存某列兜底策略请求。
- `side*` (`string`): 列类型：CHANNEL / WAREHOUSE
- `scopeRefId*` (`string (int64)`): 列身份：CHANNEL=salesChannelId，WAREHOUSE=locationId
- `policy*` (`string`): 兜底策略：渠道列 A_DEFAULT/C_PASSTHROUGH；仓库列 A_DEFAULT/B_BLOCK/C_PASSTHROUGH/D_EMPTY
- `defaultDeliveryServiceId` (`string (int64)`): A_DEFAULT 策略的默认档位 id

#### `DeliveryServiceLocationValueUpsertRequest`
仓库列格 upsert 请求（一格一值，已有则覆盖）。
- `deliveryServiceId*` (`string (int64)`): OMS 配送服务档位 id
- `locationId*` (`string (int64)`): 仓库 location id（矩阵仓库列）
- `externalValue*` (`string`): 长度: [0, 128]；仓库配送服务值，如 ECON / 1DAY

#### `DeliveryServiceMatrixResponse`
配送服务映射矩阵整表响应。
- `rows` (`DeliveryServiceMatrixResponse.RowItem[]`): 矩阵行：配送服务档位主数据清单
- `channelCells` (`DeliveryServiceMatrixResponse.ChannelCellItem[]`): 渠道列格：各档位下的渠道原文标签
- `locationCells` (`DeliveryServiceMatrixResponse.LocationCellItem[]`): 仓库列格：各档位在各仓库的翻译值（一格一值）
- `fallbacks` (`DeliveryServiceMatrixResponse.FallbackItem[]`): 按列的兜底配置；缺省列等效出厂默认 C_PASSTHROUGH

#### `DeliveryServiceMatrixResponse.ChannelCellItem`
渠道列格里的一条原文标签。
- `id` (`string (int64)`)
- `deliveryServiceId` (`string (int64)`): 同 RowItem.id 的种子小 ID 序列化约束
- `salesChannelId` (`string (int64)`)
- `externalValue` (`string`): 渠道侧配送服务原文，入站按它归一到本档位

#### `DeliveryServiceMatrixResponse.FallbackItem`
某列的兜底配置；缺省列等效出厂默认 C_PASSTHROUGH。
- `side` (`string`)
- `scopeRefId` (`string (int64)`)
- `inboundPolicy` (`string`): 入站未命中策略（仅渠道列有效）：A_DEFAULT 归到默认档位 / C_PASSTHROUGH 档位留空、原文继续携带（出厂默认）
- `outboundPolicy` (`string`): 出站未命中策略（仅仓库列有效）：A_DEFAULT 用默认档位的本仓库值 / B_BLOCK 阻塞派单 / C_PASSTHROUGH 透传渠道原文（出厂默认）/ D_EMPTY 留空不下发
- `defaultDeliveryServiceId` (`string (int64)`): 同 RowItem.id 的种子小 ID 序列化约束

#### `DeliveryServiceMatrixResponse.LocationCellItem`
仓库列格（一格一值）。
- `id` (`string (int64)`)
- `deliveryServiceId` (`string (int64)`): 同 RowItem.id 的种子小 ID 序列化约束
- `locationId` (`string (int64)`)
- `externalValue` (`string`): 该仓库侧的配送服务值，派单时下发它

#### `DeliveryServiceMatrixResponse.RowItem`
矩阵行：一个档位（builtin 行只读）。
- `id` (`string (int64)`): 内置档位为种子小 ID（低于 JS 安全整数），框架仅超阈值才转 String，需显式声明
- `code` (`string`): 档位业务编码，例：GROUND / ECONOMY
- `nameZh` (`string`): 档位中文名
- `nameEn` (`string`): 档位英文名
- `status` (`string`): 状态：ACTIVE 启用 / INACTIVE 停用
- `builtin` (`boolean`)
- `sort` (`int32`): 排序值，越小越靠前
- `remark` (`string`): 备注

#### `DeliveryServiceOptionView`
运输档位下拉项：只有选一个档位所需的最少字段。 与 `DeliveryServiceMatrixView.Row` 的区别在用途——那份是给映射矩阵页 行内维护用的，带 builtin / sort / remark 这些编辑态才需要的字段；这份只回答 「有哪些档位可选、怎么显示」，给别的页面填下拉。
- `id` (`string (int64)`): 档位 ID
- `code` (`string`): 档位编码，如 ECON
- `nameZh` (`string`): 中文名
- `nameEn` (`string`): 英文名

#### `DeliveryServiceTargetsResponse`
配送服务映射矩阵列头响应。
- `channels` (`DeliveryServiceTargetsResponse.ChannelItem[]`): 渠道列头清单
- `warehouses` (`DeliveryServiceTargetsResponse.WarehouseItem[]`): 仓库列头清单

#### `DeliveryServiceTargetsResponse.ChannelItem`
hasPlugin=false 的渠道（Manual / EDI）无插件档位候选，格子纯自由输入维护。
- `id` (`string (int64)`)
- `name` (`string`): 渠道名称
- `code` (`string`): 渠道编码
- `hasPlugin` (`boolean`): 该渠道是否接了插件；false（手动 / EDI）时无档位候选，格子纯自由输入

#### `DeliveryServiceTargetsResponse.WarehouseItem`
installationCode 非空表示该仓库列可尝试拉插件档位候选。
- `id` (`string (int64)`)
- `name` (`string`): 仓库名称
- `code` (`string`): 仓库编码
- `installationCode` (`string`): 承接该仓库的插件安装实例编码；非空表示该列可拉插件档位候选

#### `DeliveryServiceUpdateRequest`
更新自定义配送服务档位请求（内置档位只读，走此路径会被领域层拒绝）。
- `code*` (`string`): 长度: [0, 64]；档位编码（统一转大写）
- `nameEn*` (`string`): 长度: [0, 128]；英文名
- `nameZh` (`string`): 长度: [0, 128]；中文名，缺省回退英文名
- `status*` (`string`): 格式: `ACTIVE|INACTIVE`；状态
- `sort` (`int32`): 排序值，越小越靠前
- `remark` (`string`): 长度: [0, 512]；备注

#### `ShippingAccountAliasRequest`
发货账户别名
- `alias` (`string`): 长度: [0, 256]；别名；留空即清除别名、恢复展示外部名称

#### `ShippingAccountServiceView`
某个发货账户下的一项运输服务（application 层返回）。 一项服务在这里有**两个外部状态**：服务自己的（这个产品还卖不卖）与 账户关系的（这个账号能不能用这个产品）。两者都要露出来——账号用不了某项服务， 和这项服务整个下架了，商户的处理办法完全不同。
- `shippingServiceId` (`string (int64)`): 运输服务 ID
- `externalCode` (`string`): 外部服务码，可空，如 03
- `externalName` (`string`): 外部服务名称，可空，如 UPS Ground
- `transportMode` (`string`): 运输方式：AIR 空运 / GROUND 陆运 / UNKNOWN 未知
- `serviceSourceStatus` (`string`): 服务自身的外部状态：AVAILABLE 可用 / UNAVAILABLE 不可用
- `relationSourceStatus` (`string`): 该账户能否使用该服务（外部口径）：AVAILABLE 允许 / UNAVAILABLE 不允许
- `enabled` (`boolean`): 商户对这项服务的开关（账户维度）
- `usable` (`boolean`): 此刻能不能用（账户可用 + 关系外部允许 + 服务未下架 + 商户开着）
- `mappingSource` (`string`): 档位归属来源：PLUGIN 跟随插件建议 / MERCHANT 商户指定。 MERCHANT 且 `deliveryServiceId` 为空，是商户明确说了 「不归任何档位」，同步不会拿插件建议来补
- `deliveryServiceId` (`string (int64)`): 实际归到的运输档位 ID；为空表示未映射，界面上要引导商户去配
- `deliveryServiceCode` (`string`): 实际归到的运输档位编码，如 ECON
- `deliveryServiceNameZh` (`string`): 实际归到的运输档位中文名
- `deliveryServiceNameEn` (`string`): 实际归到的运输档位英文名
- `pluginDeliveryServiceId` (`string (int64)`): 插件建议的档位 ID，可空；商户切回「跟随插件」后生效的就是它

#### `ShippingAccountView`
发货账户列表行（application 层返回）。 外部事实（承运商、外部名称、外部状态）与商户设置（别名、开关）并排放在同一行上， 前端要同时展示两边：只给「能不能用」这个结论，商户没法判断该去承运商后台修， 还是在 OMS 这边把开关打开。
- `id` (`string (int64)`): 账户 ID
- `installationCode` (`string`): 来源连接编码
- `installationName` (`string`): 来源连接展示名；连接已卸载时给卸载前的名字
- `carrierId` (`string (int64)`): 承运商 ID
- `carrierCode` (`string`): 承运商编码，如 UPS
- `carrierNameZh` (`string`): 承运商中文名
- `carrierNameEn` (`string`): 承运商英文名
- `externalName` (`string`): 外部账户名称，可空
- `accountNo` (`string`): 承运商账号，可空；只用于让商户认出是哪个账号，不是凭据
- `sourceStatus` (`string`): 外部状态：AVAILABLE 可用 / UNAVAILABLE 不可用
- `alias` (`string`): 商户取的别名，为空表示沿用外部名称
- `enabled` (`boolean`): 商户开关
- `usable` (`boolean`): 此刻能不能用（连接还在、外部状态可用、商户开着三者的合取，读时算不落库）
- `disconnected` (`boolean`): 已断开：来源连接已卸载，只读展示、不参与询价；重装同一账号的连接后整体接回
- `serviceCount` (`int32`): 名下运输服务总数
- `usableServiceCount` (`int32`): 名下此刻可用的运输服务数
- `lastSyncedAt` (`string (date-time)`): 最近一次同步到的时间（UTC）

#### `ShippingCatalogConnectionResult`
一条能拉目录的物流连接，供页面上的「同步」入口列出可选项。 只列**装好了、是物流类、且插件确实声明了目录能力**的连接。让前端自己 从安装列表里筛是筛不准的：安装列表上没有插件类型，能力声明也在 manifest 里， 判定口径只有后端拿得全。
- `installationCode` (`string`): 连接编码，同步接口的入参
- `displayName` (`string`): 商户给这条连接取的名字

#### `ShippingCatalogServiceView`
一条物流连接下的一项运输服务（归档位工作台用）。 与 `ShippingAccountServiceView` 的差别在视角：那份站在**某个发货账户**下看， 带着「这个账号能不能用这项服务」的关系状态；这份站在**整条连接**下看， 一项服务只出现一次——档位归属本来就是连接级的事实，同一条连接下的两个账户共用同一批服务定义。
- `shippingServiceId` (`string (int64)`): 运输服务 ID，归档位时按它调 PUT /app-api/v1/shipping-services/{id}/delivery-service
- `externalCode` (`string`): 外部服务码，可空，如 03
- `externalName` (`string`): 外部服务名称，可空，如 UPS Ground
- `transportMode` (`string`): 运输方式：AIR 空运 / GROUND 陆运 / UNKNOWN 未知
- `sourceStatus` (`string`): 服务自身的外部状态：AVAILABLE 可用 / UNAVAILABLE 已下架
- `carrierId` (`string (int64)`): 归一后的 OMS 承运商 ID，可空
- `carrierCode` (`string`): 承运商编码，可空
- `carrierNameZh` (`string`): 承运商中文名，可空
- `carrierNameEn` (`string`): 承运商英文名，可空
- `mappingSource` (`string`): 档位归属来源：PLUGIN 跟随插件建议 / MERCHANT 商户指定
- `deliveryServiceId` (`string (int64)`): 实际归到的运输档位 ID，为空表示没归任何档位
- `deliveryServiceCode` (`string`): 实际归到的运输档位编码
- `deliveryServiceNameZh` (`string`): 实际归到的运输档位中文名
- `deliveryServiceNameEn` (`string`): 实际归到的运输档位英文名
- `pluginDeliveryServiceId` (`string (int64)`): 插件建议的档位 ID，可空；商户切回「跟随插件」后生效的就是它
- `unclaimed` (`boolean`): 还没人管过档位——插件没给默认值、商户也没碰过。商户主动清空的 （MERCHANT + 空）不算，那是他的明确决定。与卡片上的缺口计数同源

#### `ShippingCatalogSyncResult`
一条连接同步完一轮目录后的结果，用于回给触发方看「这次拉到了什么」。 三个计数都是**本轮快照里的条数**，不是数据库里的总数——本地那些 在快照里缺席、被标成外部不可用的行不计入。想知道库里现在有多少，看列表页。
- `installationCode` (`string`): 本次同步的连接
- `accounts` (`int32`): 本轮快照里的发货账户数
- `services` (`int32`): 本轮快照里的运输服务数
- `accountServices` (`int32`): 本轮快照里的账户服务关系数

#### `ShippingCatalogSyncRunResult`
一条连接最近一轮目录同步的结果快照。 **为什么要留这么一份**：目录同步是后台异步跑的，触发方拿不到结果。接入向导走完 授权停在成功页等账户进来时，只靠「发货账户列表里有没有这条连接的行」判断的话， 「还在拉」和「拉完了但这个账号下一个承运商都没绑」长得一模一样，只能白等到超时。 留下这一轮的成败与计数，页面才能说准话。 **不落库、只在 Redis 里放一会儿**：它服务的是「刚接入那几十秒」的页面反馈， 不是可追溯的运行历史——后者的正解是让插件自己记（渠道插件的 sync.runs.query.v1 就是这么做的）， 不该在 OMS 这侧为一个进度条新起一张表。过期即消失，读不到就当没跑过。
- `status` (`string`): 本轮结局：SUCCESS 成功 / FAILED 失败
- `accounts` (`int32`): 本轮快照里的发货账户数，失败时为 0
- `services` (`int32`): 本轮快照里的运输服务数，失败时为 0
- `accountServices` (`int32`): 本轮快照里的账户服务关系数，失败时为 0
- `errorMessage` (`string`): 失败原因（已脱敏的用户可见文案），成功时为 null
- `finishedAt` (`string (date-time)`): 本轮结束时刻，UTC

#### `ShippingCatalogSyncStatusResult`
一条连接当下的目录同步状态，供页面判断「还在跑 / 跑完了 / 从没跑过」。 两个字段各答一半：`running` 来自连接锁，答「此刻有没有一轮正在跑」； `lastRun` 来自上一轮留下的结果快照，答「上一轮是什么结局」。两个都要， 因为单看任一个都会误判——锁不在可能是还没开始（插件的就绪回调还没到）， 也可能是已经跑完；有结果快照也不代表此刻空闲（可能又起了新的一轮）。
- `running` (`boolean`): 此刻是否有一轮同步正在跑
- `lastRun` (`ShippingCatalogSyncRunResult`): 最近一轮的结果，从没跑过或记录已过期时为 null

#### `ShippingEnabledRequest`
启停开关
- `enabled*` (`boolean`): true 启用 / false 停用

#### `ShippingServiceMappingRequest`
运输服务的档位归属
- `source*` (`string`): 来源：PLUGIN 跟随插件建议 / MERCHANT 商户自己定
- `deliveryServiceId` (`string (int64)`): 运输档位 ID；source=MERCHANT 时留空即「不归任何档位」，source=PLUGIN 时本字段被忽略

#### `WarehouseExternalOptionPageResponse`
物流映射共用的渠道仓库候选响应。
- `options` (`WarehouseExternalOptionPageResponse.OptionItem[]`): 渠道仓库候选
- `reason` (`string`): 平台中立的候选失败原因；null 表示正常或插件不支持

#### `WarehouseExternalOptionPageResponse.OptionItem`
- `value` (`string`): 渠道仓库标识
- `label` (`string`): 渠道仓库展示标签
