# 商品字典（类目、品牌、属性与产品族）

> 涵盖：类目、类目属性模板、类目商品类型、品牌、属性、商品类型(产品族)、商户类目季节配置。共 **40** 个端点、**33** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **Catalog 类目**（4）
  - `GET /app-api/v1/catalog/categories` — 分页查询类目
  - `GET /app-api/v1/catalog/categories/{id}` — 获取类目详情
  - `GET /app-api/v1/catalog/categories/active` — 查询启用类目
  - `GET /app-api/v1/catalog/categories/tree` — 查询完整类目树
- **Catalog 类目商品类型**（2）
  - `GET /app-api/v1/catalog/category-product-families` — 查询类目关联商品类型
  - `PUT /app-api/v1/catalog/category-product-families/{categoryId}` — 全量保存类目关联商品类型
- **Catalog 类目属性模板**（3）
  - `GET /app-api/v1/catalog/category-attributes` — 查询类目属性模板
  - `PUT /app-api/v1/catalog/category-attributes/{categoryId}` — 全量保存类目属性模板
  - `GET /app-api/v1/catalog/category-attributes/form-schema` — 生成类目属性动态表单 Schema
- **Catalog 品牌**（6）
  - `GET /app-api/v1/catalog/brands` — 分页查询品牌
  - `POST /app-api/v1/catalog/brands` — 创建品牌
  - `GET /app-api/v1/catalog/brands/{id}` — 获取品牌详情
  - `PUT /app-api/v1/catalog/brands/{id}` — 更新品牌
  - `DELETE /app-api/v1/catalog/brands/{id}` — 删除品牌
  - `GET /app-api/v1/catalog/brands/active` — 查询启用品牌
- **Catalog 商户类目季节配置**（6）
  - `GET /app-api/v1/catalog/categories/{categoryId}/seasonality` — 查询商户类目季节配置
  - `PUT /app-api/v1/catalog/categories/{categoryId}/seasonality` — 全量保存商户类目季节配置
  - `GET /app-api/v1/catalog/category-seasonalities` — 批量查询已配置的商户类目季节系数
  - `POST /app-api/v1/catalog/category-seasonality-import/execute` — 季节指数导入执行：重新解析校验，无错误则事务内全量写入
  - `POST /app-api/v1/catalog/category-seasonality-import/preview` — 季节指数导入预览：解析校验全部行，不写库
  - `GET /app-api/v1/catalog/category-seasonality-import/template` — 下载季节指数导入模板（表头按请求语言，行内预填当前商户已有配置）
- **Catalog 商品类型**（13）
  - `GET /app-api/v1/catalog/product-families` — 分页查询商品类型
  - `POST /app-api/v1/catalog/product-families` — 创建商品类型
  - `GET /app-api/v1/catalog/product-families/{id}` — 获取商品类型详情
  - `PUT /app-api/v1/catalog/product-families/{id}` — 更新商品类型
  - `DELETE /app-api/v1/catalog/product-families/{id}` — 删除商品类型
  - `GET /app-api/v1/catalog/product-families/{id}/attributes` — 查询商品类型属性模板
  - `PUT /app-api/v1/catalog/product-families/{id}/attributes` — 全量保存商品类型属性模板
  - `GET /app-api/v1/catalog/product-families/{id}/categories` — 查询商品类型绑定类目
  - `PUT /app-api/v1/catalog/product-families/{id}/categories` — 全量保存商品类型绑定类目
  - `POST /app-api/v1/catalog/product-families/{id}/disable` — 停用商品类型
  - `POST /app-api/v1/catalog/product-families/{id}/enable` — 启用商品类型
  - `GET /app-api/v1/catalog/product-families/{id}/form-schema` — 生成商品类型动态表单 Schema
  - `GET /app-api/v1/catalog/product-families/active` — 查询启用商品类型
- **Catalog 属性**（6）
  - `GET /app-api/v1/catalog/attributes` — 分页查询属性
  - `POST /app-api/v1/catalog/attributes` — 创建属性
  - `GET /app-api/v1/catalog/attributes/{id}` — 获取属性详情
  - `PUT /app-api/v1/catalog/attributes/{id}` — 更新属性
  - `DELETE /app-api/v1/catalog/attributes/{id}` — 删除属性
  - `GET /app-api/v1/catalog/attributes/active` — 查询启用属性

## 接口详情

### Catalog 类目

#### `GET /app-api/v1/catalog/categories` — 分页查询类目
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`)
  - `parentId` (`string (int64)`)
  - `status` (`string`)
- **Response** (`RespData.data`): `RespPage<CatalogCategoryResponse>`

#### `GET /app-api/v1/catalog/categories/{id}` — 获取类目详情
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CatalogCategoryResponse`

#### `GET /app-api/v1/catalog/categories/active` — 查询启用类目
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Query 参数**:
  - `keyword` (`string`)
  - `parentId` (`string (int64)`)
  - `limit` (`int32`)
- **Response** (`RespData.data`): `CatalogCategoryResponse[]`

#### `GET /app-api/v1/catalog/categories/tree` — 查询完整类目树
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `CatalogCategoryResponse[]`

### Catalog 类目商品类型

#### `GET /app-api/v1/catalog/category-product-families` — 查询类目关联商品类型
- **Query 参数**: `categoryId*` (`string (int64)`)；`activeOnly` (`boolean`, 默认: `false`)
- **Response** (`RespData.data`): `CatalogCategoryProductFamilyResponse[]`

#### `PUT /app-api/v1/catalog/category-product-families/{categoryId}` — 全量保存类目关联商品类型
- **Path 参数**: `categoryId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CatalogCategoryProductFamilyReplaceRequest`
- **Response** (`RespData.data`): `boolean`

### Catalog 类目属性模板

#### `GET /app-api/v1/catalog/category-attributes` — 查询类目属性模板
- **Query 参数**: `categoryId*` (`string (int64)`)；`scope` (`string`)
- **Response** (`RespData.data`): `CatalogCategoryAttributeResponse[]`

#### `PUT /app-api/v1/catalog/category-attributes/{categoryId}` — 全量保存类目属性模板
- **Path 参数**: `categoryId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CatalogCategoryAttributeReplaceRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/catalog/category-attributes/form-schema` — 生成类目属性动态表单 Schema
- **Query 参数**:
  - `categoryId` (`string (int64)`)
  - `familyId` (`string (int64)`)
  - `scope` (`string`)
- **Response** (`RespData.data`): `CatalogAttributeFormSchemaResponse`

### Catalog 品牌

#### `GET /app-api/v1/catalog/brands` — 分页查询品牌
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`)
  - `status` (`string`)
- **Response** (`RespData.data`): `RespPage<CatalogBrandResponse>`

#### `POST /app-api/v1/catalog/brands` — 创建品牌
- **Body** (`application/json`, 必填): `CatalogBrandCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/catalog/brands/{id}` — 获取品牌详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CatalogBrandResponse`

#### `PUT /app-api/v1/catalog/brands/{id}` — 更新品牌
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CatalogBrandUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/catalog/brands/{id}` — 删除品牌
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/catalog/brands/active` — 查询启用品牌
- **Query 参数**: `keyword` (`string`)；`limit` (`int32`)
- **Response** (`RespData.data`): `CatalogBrandResponse[]`

### Catalog 商户类目季节配置

#### `GET /app-api/v1/catalog/categories/{categoryId}/seasonality` — 查询商户类目季节配置
- **Path 参数**: `categoryId*` (`string (int64)`)
- **Response** (`RespData.data`): `CatalogMerchantCategorySeasonalityResponse`

#### `PUT /app-api/v1/catalog/categories/{categoryId}/seasonality` — 全量保存商户类目季节配置
- **Path 参数**: `categoryId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CatalogMerchantCategorySeasonalityRequest`
- **Response** (`RespData.data`): `CatalogMerchantCategorySeasonalityResponse`

#### `GET /app-api/v1/catalog/category-seasonalities` — 批量查询已配置的商户类目季节系数
- **Query 参数**: `categoryIds` (`string (int64)[]`, repeat-key)
- **Response** (`RespData.data`): `CatalogMerchantCategorySeasonalityResponse[]`

#### `POST /app-api/v1/catalog/category-seasonality-import/execute` — 季节指数导入执行：重新解析校验，无错误则事务内全量写入
- **Body** (`multipart/form-data`, 必填):
  - `file*` (`file (binary)`)
- **Response** (`RespData.data`): `CatalogMerchantCategorySeasonalityImportResponse`

#### `POST /app-api/v1/catalog/category-seasonality-import/preview` — 季节指数导入预览：解析校验全部行，不写库
- **Body** (`multipart/form-data`, 必填):
  - `file*` (`file (binary)`)
- **Response** (`RespData.data`): `CatalogMerchantCategorySeasonalityImportResponse`

#### `GET /app-api/v1/catalog/category-seasonality-import/template` — 下载季节指数导入模板（表头按请求语言，行内预填当前商户已有配置）
- **Response**: Excel 模板（`.xlsx`）二进制流（非 `RespData` 信封）

### Catalog 商品类型

#### `GET /app-api/v1/catalog/product-families` — 分页查询商品类型
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`)
  - `status` (`string`)
- **Response** (`RespData.data`): `RespPage<CatalogProductFamilyResponse>`

#### `POST /app-api/v1/catalog/product-families` — 创建商品类型
- **Body** (`application/json`, 必填): `CatalogProductFamilyCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/catalog/product-families/{id}` — 获取商品类型详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CatalogProductFamilyResponse`

#### `PUT /app-api/v1/catalog/product-families/{id}` — 更新商品类型
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CatalogProductFamilyUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/catalog/product-families/{id}` — 删除商品类型
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/catalog/product-families/{id}/attributes` — 查询商品类型属性模板
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**: `ownerLevel` (`string`)
- **Response** (`RespData.data`): `CatalogFamilyAttributeResponse[]`

#### `PUT /app-api/v1/catalog/product-families/{id}/attributes` — 全量保存商品类型属性模板
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CatalogFamilyAttributeReplaceRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/catalog/product-families/{id}/categories` — 查询商品类型绑定类目
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CatalogProductFamilyCategoryResponse[]`

#### `PUT /app-api/v1/catalog/product-families/{id}/categories` — 全量保存商品类型绑定类目
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CatalogProductFamilyCategoryReplaceRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/catalog/product-families/{id}/disable` — 停用商品类型
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/catalog/product-families/{id}/enable` — 启用商品类型
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/catalog/product-families/{id}/form-schema` — 生成商品类型动态表单 Schema
- **Path 参数**: `id*` (`string (int64)`)
- **Query 参数**: `categoryId` (`string (int64)`)；`scope` (`string`)
- **Response** (`RespData.data`): `CatalogProductFamilyFormSchemaResponse`

#### `GET /app-api/v1/catalog/product-families/active` — 查询启用商品类型
- **Query 参数**: `keyword` (`string`)；`limit` (`int32`)
- **Response** (`RespData.data`): `CatalogProductFamilyResponse[]`

### Catalog 属性

#### `GET /app-api/v1/catalog/attributes` — 分页查询属性
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`)
  - `status` (`string`)
  - `scope` (`string`)
- **Response** (`RespData.data`): `RespPage<CatalogAttributeResponse>`

#### `POST /app-api/v1/catalog/attributes` — 创建属性
- **Body** (`application/json`, 必填): `CatalogAttributeCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/catalog/attributes/{id}` — 获取属性详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CatalogAttributeResponse`

#### `PUT /app-api/v1/catalog/attributes/{id}` — 更新属性
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CatalogAttributeUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/catalog/attributes/{id}` — 删除属性
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/catalog/attributes/active` — 查询启用属性
- **Query 参数**:
  - `keyword` (`string`)
  - `limit` (`int32`)
  - `scope` (`string`)
- **Response** (`RespData.data`): `CatalogAttributeResponse[]`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `CatalogAttributeCreateRequest`
- `attributeCode` (`string`): 属性编码，同一商户下唯一，可空
- `attributeName*` (`string`): 属性名称
- `attributeScope` (`string`): 属性用途：PRODUCT_ATTRIBUTE / VARIANT_OPTION / BOTH
- `valueMode` (`string`): 值录入模式：FREE_TEXT / STANDARD_WITH_CUSTOM / STANDARD_ONLY
- `inputType` (`string`): 输入控件类型：TEXT / TEXTAREA / NUMBER / DECIMAL / PERCENT / SELECT / MULTI_SELECT / BOOLEAN / DATE / DATETIME / DIMENSION / WEIGHT
- `dataType` (`string`): 数据类型：STRING / NUMBER / DECIMAL / BOOLEAN / DATE / DATETIME / OBJECT / ARRAY
- `unitType` (`string`): 单位类型：PERCENT / WEIGHT / LENGTH / CURRENCY
- `defaultUnit` (`string`): 默认单位
- `validationRule` (`map<string, object>`): 校验规则 JSON
- `uiSchema` (`map<string, object>`): 动态表单 UI 配置 JSON
- `placeholder` (`string`): 输入提示文案
- `requiredFlag` (`int32`): 默认是否必填：0 / 1
- `sortOrder` (`int32`): 排序值，越小越靠前
- `status` (`string`): 状态：ACTIVE / INACTIVE
- `remark` (`string`): 备注
- `values` (`CatalogAttributeValueRequest[]`): 标准值列表

#### `CatalogAttributeFormMappingResponse`
SKU 级字段 key 到属性定义的映射
- `attributeId` (`string (int64)`): 属性 ID
- `attributeName` (`string`): 属性名称
- `attributeScope` (`string`): 属性用途
- `valueMode` (`string`): 值录入模式
- `inputType` (`string`): 输入控件类型
- `dataType` (`string`): 数据类型
- `defaultUnit` (`string`): 默认单位
- `requiredFlag` (`int32`): 是否必填
- `standardValueNames` (`map<string, string>`): 标准值 ID 到展示名映射

#### `CatalogAttributeFormSchemaResponse`
- `schemaVersion` (`string`): Schema 版本
- `schema` (`map<string, object>`): JSON Schema
- `uiSchema` (`map<string, object>`): RJSF uiSchema
- `attributeMappings` (`map<string, CatalogAttributeFormMappingResponse>`): 字段 key 到属性定义的映射
- `categoryTemplate` (`CatalogCategoryAttributeResponse[]`): 类目模板行
- `resolvedFamily` (`CatalogProductFamilyResponse`): 按类目解析出的默认商品类型（产品族）
- `familyTemplate` (`CatalogFamilyAttributeResponse[]`): 商品类型模板行
- `variantAxes` (`CatalogProductFamilyVariantAxisResponse[]`): 最终变体轴

#### `CatalogAttributeResponse`
该模板行引用的 OMS 属性定义详情
- `id` (`string (int64)`): 属性 ID
- `attributeCode` (`string`): 属性编码
- `attributeName` (`string`): 属性名称
- `attributeScope` (`string`): 属性用途
- `valueMode` (`string`): 值录入模式
- `inputType` (`string`): 输入控件类型
- `dataType` (`string`): 数据类型
- `unitType` (`string`): 单位类型
- `defaultUnit` (`string`): 默认单位
- `validationRule` (`map<string, object>`): 校验规则 JSON
- `uiSchema` (`map<string, object>`): 动态表单 UI 配置 JSON
- `placeholder` (`string`): 输入提示文案
- `requiredFlag` (`int32`): 默认是否必填
- `sortOrder` (`int32`): 排序值
- `status` (`string`): 状态
- `remark` (`string`): 备注
- `values` (`CatalogAttributeValueResponse[]`): 标准值列表
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 更新时间

#### `CatalogAttributeUpdateRequest`
- `attributeCode` (`string`): 属性编码，同一商户下唯一，可空
- `attributeName*` (`string`): 属性名称
- `attributeScope` (`string`): 属性用途：PRODUCT_ATTRIBUTE / VARIANT_OPTION / BOTH
- `valueMode` (`string`): 值录入模式：FREE_TEXT / STANDARD_WITH_CUSTOM / STANDARD_ONLY
- `inputType` (`string`): 输入控件类型：TEXT / TEXTAREA / NUMBER / DECIMAL / PERCENT / SELECT / MULTI_SELECT / BOOLEAN / DATE / DATETIME / DIMENSION / WEIGHT
- `dataType` (`string`): 数据类型：STRING / NUMBER / DECIMAL / BOOLEAN / DATE / DATETIME / OBJECT / ARRAY
- `unitType` (`string`): 单位类型：PERCENT / WEIGHT / LENGTH / CURRENCY
- `defaultUnit` (`string`): 默认单位
- `validationRule` (`map<string, object>`): 校验规则 JSON
- `uiSchema` (`map<string, object>`): 动态表单 UI 配置 JSON
- `placeholder` (`string`): 输入提示文案
- `requiredFlag` (`int32`): 默认是否必填：0 / 1
- `sortOrder` (`int32`): 排序值，越小越靠前
- `status` (`string`): 状态：ACTIVE / INACTIVE
- `remark` (`string`): 备注
- `values` (`CatalogAttributeValueRequest[]`): 标准值列表；全量替换语义，缺失的旧标准值会软删

#### `CatalogAttributeValueRequest`
Full set of standard values. Send an empty list to remove all values.
- `id` (`string (int64)`): 标准值 ID，新增时为空
- `valueCode` (`string`): 标准值编码，同一属性下唯一；为空时按展示名生成
- `valueName*` (`string`): 标准值展示名
- `status` (`string`): 状态：ACTIVE / INACTIVE
- `sortOrder` (`int32`): 排序值，越小越靠前

#### `CatalogAttributeValueResponse`
标准值列表
- `id` (`string (int64)`): 标准值 ID
- `attributeId` (`string (int64)`): 所属属性定义 ID
- `valueCode` (`string`): 标准值编码
- `valueName` (`string`): 标准值展示名
- `status` (`string`): 状态
- `sortOrder` (`int32`): 排序值

#### `CatalogBrandCreateRequest`
- `brandCode` (`string`): 品牌编码，同一商户下唯一，可空
- `brandName*` (`string`): 品牌名称
- `status` (`string`): 状态：ACTIVE / INACTIVE
- `remark` (`string`): 备注

#### `CatalogBrandResponse`
- `id` (`string (int64)`): 品牌 ID
- `brandCode` (`string`): 品牌编码
- `brandName` (`string`): 品牌名称
- `status` (`string`): 状态
- `remark` (`string`): 备注
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 更新时间

#### `CatalogBrandUpdateRequest`
- `brandCode` (`string`): 品牌编码，同一商户下唯一，可空
- `brandName*` (`string`): 品牌名称
- `status` (`string`): 状态：ACTIVE / INACTIVE
- `remark` (`string`): 备注

#### `CatalogCategoryAttributeReplaceRequest`
- `attributes` (`CatalogCategoryAttributeRequest[]`): 类目属性模板列表；全量替换语义，缺失旧行会软删

#### `CatalogCategoryAttributeRequest`
- `id` (`string (int64)`): 类目属性模板行 ID，新增时为空
- `attributeId*` (`string (int64)`): 属性 ID
- `attributeScope` (`string`): 属性用途：PRODUCT_ATTRIBUTE / VARIANT_OPTION / BOTH
- `attributeGroupCode` (`string`): 属性分组编码：BASIC / SPECIFICATION / LOGISTICS / CUSTOM
- `requiredFlag` (`int32`): 是否必填：0 / 1
- `variantAxis` (`int32`): 是否作为 SKU 变体轴：0 / 1
- `sortOrder` (`int32`): 排序值，越小越靠前
- `defaultValuePayload` (`map<string, object>`): 默认值 JSON
- `overrideValidationRule` (`map<string, object>`): 类目级覆盖校验规则 JSON
- `overrideUiSchema` (`map<string, object>`): 类目级覆盖动态表单 UI 配置 JSON
- `status` (`string`): 状态：ACTIVE / INACTIVE

#### `CatalogCategoryAttributeResponse`
叠加的类目模板行
- `id` (`string (int64)`): 类目属性模板行 ID
- `categoryId` (`string (int64)`): 类目 ID
- `attributeId` (`string (int64)`): 属性 ID
- `attributeScope` (`string`): 属性用途
- `attributeGroupCode` (`string`): 属性分组编码
- `requiredFlag` (`int32`): 是否必填
- `variantAxis` (`int32`): 是否作为 SKU 变体轴
- `sortOrder` (`int32`): 排序值
- `defaultValuePayload` (`map<string, object>`): 默认值 JSON
- `overrideValidationRule` (`map<string, object>`): 类目级覆盖校验规则 JSON
- `overrideUiSchema` (`map<string, object>`): 类目级覆盖动态表单 UI 配置 JSON
- `status` (`string`): 状态
- `attribute` (`CatalogAttributeResponse`): 该模板行引用的 OMS 属性定义详情

#### `CatalogCategoryProductFamilyReplaceRequest`
- `families` (`CatalogCategoryProductFamilyRequest[]`): 该类目下产品族的全量清单，整组替换（未出现的既有产品族被移除）

#### `CatalogCategoryProductFamilyRequest`
- `id` (`string (int64)`): 类目商品类型关联 ID，新增时为空
- `familyId*` (`string (int64)`): 商品类型 ID
- `defaultFlag` (`int32`): 是否默认商品类型：0 / 1
- `sortOrder` (`int32`): 排序值，越小越靠前
- `status` (`string`): 状态：ACTIVE / INACTIVE

#### `CatalogCategoryProductFamilyResponse`
- `id` (`string (int64)`): 类目商品类型关联 ID
- `categoryId` (`string (int64)`): 类目 ID
- `familyId` (`string (int64)`): 商品类型 ID
- `defaultFlag` (`int32`): 是否默认商品类型
- `sortOrder` (`int32`): 排序值
- `status` (`string`): 状态
- `family` (`CatalogProductFamilyResponse`): 该关联指向的商品类型（产品族）详情

#### `CatalogCategoryResponse`
- `id` (`string (int64)`): 类目 ID
- `parentId` (`string (int64)`): 父类目 ID
- `categoryCode` (`string`): 类目编码
- `categoryName` (`string`): 类目名称
- `categoryNameZh` (`string`): 简体中文名称
- `pathName` (`string`): 类目路径名称
- `status` (`string`): 状态
- `sortOrder` (`int32`): 排序值
- `remark` (`string`): 备注
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 更新时间

#### `CatalogFamilyAttributeReplaceRequest`
- `attributes` (`CatalogFamilyAttributeRequest[]`): 该产品族属性的全量清单，整组替换（未出现的既有属性被移除）

#### `CatalogFamilyAttributeRequest`
- `id` (`string (int64)`): 商品类型属性模板 ID，新增时为空
- `attributeId*` (`string (int64)`): OMS 属性定义 ID
- `ownerLevel` (`string`): 属性归属层级：PRODUCT / VARIANT
- `attributeGroupCode` (`string`): 属性分组编码：BASIC / SPECIFICATION / LOGISTICS / CUSTOM
- `requiredFlag` (`int32`): 是否必填：0 非必填 / 1 必填
- `variantAxis` (`int32`): 是否作为 SKU 变体轴：0 否 / 1 是
- `sortOrder` (`int32`): 排序值，越小越靠前
- `defaultValuePayload` (`map<string, object>`): 默认值 JSON
- `overrideValidationRule` (`map<string, object>`): 商品类型级覆盖校验规则 JSON
- `overrideUiSchema` (`map<string, object>`): 商品类型级覆盖动态表单 UI 配置 JSON
- `status` (`string`): 状态：ACTIVE / INACTIVE

#### `CatalogFamilyAttributeResponse`
商品类型模板行
- `id` (`string (int64)`): 商品类型属性模板 ID
- `familyId` (`string (int64)`): 商品类型 ID
- `attributeId` (`string (int64)`): OMS 属性定义 ID
- `ownerLevel` (`string`): 属性归属层级：PRODUCT / VARIANT
- `attributeGroupCode` (`string`): 属性分组编码
- `requiredFlag` (`int32`): 是否必填：0 非必填 / 1 必填
- `variantAxis` (`int32`): 是否作为 SKU 变体轴：0 否 / 1 是
- `sortOrder` (`int32`): 排序值
- `defaultValuePayload` (`map<string, object>`): 默认值 JSON
- `overrideValidationRule` (`map<string, object>`): 商品类型级覆盖校验规则 JSON
- `overrideUiSchema` (`map<string, object>`): 商品类型级覆盖动态表单 UI 配置 JSON
- `status` (`string`): 状态
- `attribute` (`CatalogAttributeResponse`): 该模板行引用的 OMS 属性定义详情

#### `CatalogMerchantCategorySeasonalityImportResponse`
商户类目季节指数 Excel 导入结果
- `totalRows` (`int32`): 数据行数
- `addedCount` (`int32`): 新增配置的类目数
- `updatedCount` (`int32`): 修改配置的类目数
- `failedCount` (`int32`): 有错跳过的行数
- `rows` (`CatalogMerchantCategorySeasonalityImportResponse.RowResult[]`): 每行处理结果，包含类目编码和操作
- `issues` (`CatalogMerchantCategorySeasonalityImportResponse.Issue[]`): 行级错误，按行号升序

#### `CatalogMerchantCategorySeasonalityImportResponse.Issue`
一行错误
- `rowNumber` (`int32`): Excel 行号（从 1 开始，含表头行）
- `column` (`string`): 出错的列名（已按请求语言解析）；与行整体相关时为 null
- `categoryCode` (`string`): 本行类目编码（原始值）
- `categoryName` (`string`): 本行类目名称（原始值）
- `message` (`string`): 原因（已按请求语言解析）

#### `CatalogMerchantCategorySeasonalityImportResponse.RowResult`
一行处理结果
- `rowNumber` (`int32`): Excel 行号
- `categoryCode` (`string`): 类目编码
- `action` (`string`): 操作：ADDED / UPDATED / FAILED
- `reason` (`string`): 失败原因

#### `CatalogMerchantCategorySeasonalityRequest`
商户类目季节配置全量保存请求，必须提供 1–12 月的全部系数。
- `monthlyFactors*` (`number[]`): Seasonality factors ordered January to December; exactly 12 non-negative decimals, zero is valid

#### `CatalogMerchantCategorySeasonalityResponse`
- `categoryId` (`string (int64)`)
- `configured` (`boolean`): Whether the current merchant has configured seasonality for this category
- `monthlyFactors` (`number[]`): January to December factors; null when not configured, never replaced with defaults

#### `CatalogProductFamilyCategoryReplaceRequest`
- `categories` (`CatalogProductFamilyCategoryReplaceRequest.CategoryRelation[]`): 当前商品类型和类目的适用关系列表

#### `CatalogProductFamilyCategoryReplaceRequest.CategoryRelation`
- `categoryId*` (`string (int64)`): 类目 ID
- `defaultFlag` (`int32`): 是否该类目的默认商品类型：0 否 / 1 是
- `sortOrder` (`int32`): 排序值
- `status` (`string`): 关联状态：ACTIVE 可用 / INACTIVE 停用

#### `CatalogProductFamilyCategoryResponse`
- `id` (`string (int64)`): 类目商品类型关联 ID
- `categoryId` (`string (int64)`): 类目 ID
- `categoryCode` (`string`): 类目编码
- `categoryName` (`string`): 类目名称
- `categoryPathName` (`string`): 类目路径名称
- `categoryStatus` (`string`): 类目状态
- `familyId` (`string (int64)`): 商品类型 ID
- `defaultFlag` (`int32`): 是否默认商品类型
- `sortOrder` (`int32`): 排序值
- `status` (`string`): 关联状态

#### `CatalogProductFamilyCreateRequest`
- `code*` (`string`): 商品类型编码，同一商户下唯一
- `name*` (`string`): 商品类型名称
- `description` (`string`): 商品类型说明
- `status` (`string`): 状态：ACTIVE / INACTIVE
- `sortOrder` (`int32`): 排序值，越小越靠前
- `defaultSizeChartTemplateId` (`string (int64)`): 默认尺码表模板 ID，可为空

#### `CatalogProductFamilyFormSchemaResponse`
- `schemaVersion` (`string`): Schema 版本
- `productSchema` (`map<string, object>`): 商品级属性 JSON Schema
- `productUiSchema` (`map<string, object>`): 商品级属性 uiSchema
- `productAttributeMappings` (`map<string, CatalogAttributeFormMappingResponse>`): 商品级字段 key 到属性定义的映射
- `variantSchema` (`map<string, object>`): SKU 级属性 JSON Schema
- `variantUiSchema` (`map<string, object>`): SKU 级属性 uiSchema
- `variantAttributeMappings` (`map<string, CatalogAttributeFormMappingResponse>`): SKU 级字段 key 到属性定义的映射
- `familyTemplate` (`CatalogFamilyAttributeResponse[]`): 商品类型模板行
- `categoryTemplate` (`CatalogCategoryAttributeResponse[]`): 叠加的类目模板行
- `variantAxes` (`CatalogProductFamilyVariantAxisResponse[]`): 变体轴字段

#### `CatalogProductFamilyResponse`
- `id` (`string (int64)`): 商品类型 ID
- `code` (`string`): 商品类型编码
- `name` (`string`): 商品类型名称
- `description` (`string`): 商品类型说明
- `status` (`string`): 状态
- `sortOrder` (`int32`): 排序值
- `defaultSizeChartTemplateId` (`string (int64)`): 默认尺码表模板 ID
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 更新时间

#### `CatalogProductFamilyUpdateRequest`
- `code*` (`string`): 商品类型编码，同一商户下唯一
- `name*` (`string`): 商品类型名称
- `description` (`string`): 商品类型说明
- `status` (`string`): 状态：ACTIVE / INACTIVE
- `sortOrder` (`int32`): 排序值，越小越靠前
- `defaultSizeChartTemplateId` (`string (int64)`): 默认尺码表模板 ID，可为空

#### `CatalogProductFamilyVariantAxisResponse`
变体轴字段
- `attributeId` (`string (int64)`): 属性定义 ID
- `attributeName` (`string`): 属性名称
- `inputType` (`string`): 输入控件类型
- `valueMode` (`string`): 值录入模式
- `sortOrder` (`int32`): 排序值
- `standardValueNames` (`map<string, string>`): 标准值 ID 到标准值名称的映射
