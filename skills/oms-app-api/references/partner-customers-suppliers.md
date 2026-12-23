# 客户与供应商主数据

> 涵盖：客户档案/地址/联系人/Excel 导入/地区字典，供应商档案/采购资料/联系人/地址/映射。共 **38** 个端点、**36** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **Customer 客户管理**（6）
  - `GET /app-api/v1/customers` — 分页查询 Customer
  - `POST /app-api/v1/customers` — 创建 Customer
  - `GET /app-api/v1/customers/{id}` — 获取 Customer 详情
  - `PUT /app-api/v1/customers/{id}` — 更新 Customer
  - `DELETE /app-api/v1/customers/{id}` — 删除 Customer
  - `PUT /app-api/v1/customers/{id}/payment-term` — 设置 Customer 默认账期，paymentTermId 为空即清空
- **Customer Address 客户地址**（6）
  - `GET /app-api/v1/customers/{customerId}/addresses` — 查询客户地址
  - `POST /app-api/v1/customers/{customerId}/addresses` — 创建客户地址
  - `PUT /app-api/v1/customers/{customerId}/addresses/{id}` — 更新客户地址
  - `DELETE /app-api/v1/customers/{customerId}/addresses/{id}` — 删除客户地址
  - `PUT /app-api/v1/customers/{customerId}/addresses/{id}/default-billing` — 设置默认账单地址
  - `PUT /app-api/v1/customers/{customerId}/addresses/{id}/default-shipping` — 设置默认收货地址
- **Customer Contact 客户联系人**（5）
  - `GET /app-api/v1/customers/{customerId}/contacts` — 查询客户联系人
  - `POST /app-api/v1/customers/{customerId}/contacts` — 创建客户联系人
  - `PUT /app-api/v1/customers/{customerId}/contacts/{id}` — 更新客户联系人
  - `DELETE /app-api/v1/customers/{customerId}/contacts/{id}` — 删除客户联系人
  - `PUT /app-api/v1/customers/{customerId}/contacts/{id}/primary` — 设置主联系人
- **Customer Import 客户导入**（2）
  - `POST /app-api/v1/customers/imports/excel` — 通过 Excel 导入客户
  - `POST /app-api/v1/customers/imports/excel/preview` — Excel 导入试算（查重，不落库）
- **Customer Region 客户地区字典**（3）
  - `GET /app-api/v1/customers/regions` — 查询客户国家字典
  - `GET /app-api/v1/customers/regions/cities` — 按国家和省州查询客户城市字典
  - `GET /app-api/v1/customers/regions/provinces` — 按国家查询客户省州字典
- **Supplier 供应商管理**（5）
  - `GET /app-api/v1/suppliers` — 分页查询 Supplier
  - `POST /app-api/v1/suppliers` — 创建 Supplier
  - `GET /app-api/v1/suppliers/{id}` — 获取 Supplier 详情
  - `PUT /app-api/v1/suppliers/{id}` — 更新 Supplier
  - `DELETE /app-api/v1/suppliers/{id}` — 删除 Supplier
- **Supplier 供应商映射（商户端）**（5）
  - `GET /app-api/v1/supplier-mappings/external-suppliers` — 拉仓库侧供应商候选（仓库插件清单，fail-soft）
  - `PUT /app-api/v1/supplier-mappings/location-values` — 仓库列格 upsert（一格一值，已有则覆盖；同仓组织号唯一归属）
  - `DELETE /app-api/v1/supplier-mappings/location-values/{id}` — 清空仓库列格
  - `GET /app-api/v1/supplier-mappings/matrix` — 读矩阵一页（行按供应商分页，格只含本页这些行的）
  - `GET /app-api/v1/supplier-mappings/targets` — 矩阵列头（绑插件仓库）
- **Supplier Procurement Profile 供应商采购档案/联系人/地址**（6）
  - `POST /app-api/v1/suppliers/{supplierId}/addresses` — 新增或更新供应商地址
  - `DELETE /app-api/v1/suppliers/{supplierId}/addresses/{id}` — 删除供应商地址
  - `POST /app-api/v1/suppliers/{supplierId}/contacts` — 新增或更新供应商联系人
  - `DELETE /app-api/v1/suppliers/{supplierId}/contacts/{id}` — 删除供应商联系人
  - `GET /app-api/v1/suppliers/{supplierId}/procurement-profile` — 获取供应商采购档案（账期/模板/联系人/地址）
  - `PUT /app-api/v1/suppliers/{supplierId}/procurement-profile` — 保存供应商采购档案设置

## 接口详情

### Customer 客户管理

#### `GET /app-api/v1/customers` — 分页查询 Customer
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`): 关键词，模糊匹配客户编码 / 名称 / 邮箱 / 电话，空白则不过滤
  - `type` (`string`): 客户类型过滤：individual - 个人；company - 企业
  - `status` (`string`): 客户状态过滤：active - 启用；inactive - 停用
- **Response** (`RespData.data`): `RespPage<CustomerResponse>`

#### `POST /app-api/v1/customers` — 创建 Customer
- **Body** (`application/json`, 必填): `CustomerCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/customers/{id}` — 获取 Customer 详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `CustomerResponse`

#### `PUT /app-api/v1/customers/{id}` — 更新 Customer
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CustomerUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/customers/{id}` — 删除 Customer
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/v1/customers/{id}/payment-term` — 设置 Customer 默认账期，paymentTermId 为空即清空
> 设或清默认账期。单独开端点：整档案 PUT 里缺省字段一律不动，旧版命令行整档回写时不会把账期清掉。
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CustomerPaymentTermRequest`
- **Response** (`RespData.data`): `boolean`

### Customer Address 客户地址

#### `GET /app-api/v1/customers/{customerId}/addresses` — 查询客户地址
- **Path 参数**: `customerId*` (`string (int64)`)
- **Response** (`RespData.data`): `CustomerAddressResponse[]`

#### `POST /app-api/v1/customers/{customerId}/addresses` — 创建客户地址
- **Path 参数**: `customerId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CustomerAddressRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `PUT /app-api/v1/customers/{customerId}/addresses/{id}` — 更新客户地址
- **Path 参数**: `customerId*` (`string (int64)`)；`id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CustomerAddressRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/customers/{customerId}/addresses/{id}` — 删除客户地址
- **Path 参数**: `customerId*` (`string (int64)`)；`id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/v1/customers/{customerId}/addresses/{id}/default-billing` — 设置默认账单地址
- **Path 参数**: `customerId*` (`string (int64)`)；`id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/v1/customers/{customerId}/addresses/{id}/default-shipping` — 设置默认收货地址
- **Path 参数**: `customerId*` (`string (int64)`)；`id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

### Customer Contact 客户联系人

#### `GET /app-api/v1/customers/{customerId}/contacts` — 查询客户联系人
- **Path 参数**: `customerId*` (`string (int64)`)
- **Response** (`RespData.data`): `CustomerContactResponse[]`

#### `POST /app-api/v1/customers/{customerId}/contacts` — 创建客户联系人
- **Path 参数**: `customerId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CustomerContactRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `PUT /app-api/v1/customers/{customerId}/contacts/{id}` — 更新客户联系人
- **Path 参数**: `customerId*` (`string (int64)`)；`id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CustomerContactRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/customers/{customerId}/contacts/{id}` — 删除客户联系人
- **Path 参数**: `customerId*` (`string (int64)`)；`id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/v1/customers/{customerId}/contacts/{id}/primary` — 设置主联系人
- **Path 参数**: `customerId*` (`string (int64)`)；`id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

### Customer Import 客户导入

#### `POST /app-api/v1/customers/imports/excel` — 通过 Excel 导入客户
- **Body** (`multipart/form-data`, 必填):
  - `file*` (`file (binary)`)
  - `decisions` (`CustomerExcelImportDecisionsRequest`): JSON part，必须显式设置该段 `Content-Type: application/json`（如 `curl -F 'decisions={...};type=application/json'`）
- **Response** (`RespData.data`): `CustomerExcelImportResponse`

#### `POST /app-api/v1/customers/imports/excel/preview` — Excel 导入试算（查重，不落库）
- **Body** (`multipart/form-data`, 必填):
  - `file*` (`file (binary)`)
- **Response** (`RespData.data`): `CustomerExcelImportPreviewResponse`

### Customer Region 客户地区字典

#### `GET /app-api/v1/customers/regions` — 查询客户国家字典
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `CustomerRegionSummaryResponse[]`

#### `GET /app-api/v1/customers/regions/cities` — 按国家和省州查询客户城市字典
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Query 参数**: `countryCode*` (`string`, 国家编码)；`regionCode*` (`string`, 省州编码)
- **Response** (`RespData.data`): `CustomerCityResponse[]`

#### `GET /app-api/v1/customers/regions/provinces` — 按国家查询客户省州字典
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Query 参数**: `countryCode*` (`string`, 国家编码)
- **Response** (`RespData.data`): `CustomerProvinceSummaryResponse[]`

### Supplier 供应商管理

#### `GET /app-api/v1/suppliers` — 分页查询 Supplier
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`): 关键字，模糊匹配供应商编码 / 名称
  - `type` (`string`): 按类型过滤：MANUFACTURER / DISTRIBUTOR / WHOLESALER / SERVICE_PROVIDER
  - `status` (`string`): 按状态过滤：ACTIVE 启用 / INACTIVE 停用
- **Response** (`RespData.data`): `RespPage<SupplierResponse>`

#### `POST /app-api/v1/suppliers` — 创建 Supplier
- **Body** (`application/json`, 必填): `SupplierCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/suppliers/{id}` — 获取 Supplier 详情
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `SupplierResponse`

#### `PUT /app-api/v1/suppliers/{id}` — 更新 Supplier
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SupplierUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/suppliers/{id}` — 删除 Supplier
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

### Supplier 供应商映射（商户端）

#### `GET /app-api/v1/supplier-mappings/external-suppliers` — 拉仓库侧供应商候选（仓库插件清单，fail-soft）
- **Query 参数**:
  - `locationId*` (`string (int64)`)
  - `keyword` (`string`)
  - `page` (`int32`)
  - `pageSize` (`int32`)
- **Response** (`RespData.data`): `SupplierExternalOptionPageResponse`

#### `PUT /app-api/v1/supplier-mappings/location-values` — 仓库列格 upsert（一格一值，已有则覆盖；同仓组织号唯一归属）
- **Body** (`application/json`, 必填): `SupplierLocationValueUpsertRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `DELETE /app-api/v1/supplier-mappings/location-values/{id}` — 清空仓库列格
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/supplier-mappings/matrix` — 读矩阵一页（行按供应商分页，格只含本页这些行的）
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`)
- **Response** (`RespData.data`): `SupplierMatrixResponse`

#### `GET /app-api/v1/supplier-mappings/targets` — 矩阵列头（绑插件仓库）
- **Response** (`RespData.data`): `SupplierTargetsResponse`

### Supplier Procurement Profile 供应商采购档案/联系人/地址

#### `POST /app-api/v1/suppliers/{supplierId}/addresses` — 新增或更新供应商地址
- **Path 参数**: `supplierId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SupplierAddressRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `DELETE /app-api/v1/suppliers/{supplierId}/addresses/{id}` — 删除供应商地址
- **Path 参数**: `supplierId*` (`string (int64)`)；`id*` (`string (int64)`)
- **Query 参数**: `version*` (`int32`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/suppliers/{supplierId}/contacts` — 新增或更新供应商联系人
- **Path 参数**: `supplierId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SupplierContactRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `DELETE /app-api/v1/suppliers/{supplierId}/contacts/{id}` — 删除供应商联系人
- **Path 参数**: `supplierId*` (`string (int64)`)；`id*` (`string (int64)`)
- **Query 参数**: `version*` (`int32`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/suppliers/{supplierId}/procurement-profile` — 获取供应商采购档案（账期/模板/联系人/地址）
- **Path 参数**: `supplierId*` (`string (int64)`)
- **Response** (`RespData.data`): `SupplierProcurementProfileResponse`

#### `PUT /app-api/v1/suppliers/{supplierId}/procurement-profile` — 保存供应商采购档案设置
- **Path 参数**: `supplierId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `SupplierProcurementProfileRequest`
- **Response** (`RespData.data`): `boolean`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `CustomerAddressRequest`
- `type` (`string`): 长度: [0, 32]；格式: `^\s*(?:[Ss][Hh][Ii][Pp][Pp][Ii][Nn][Gg]|[Bb][Ii][Ll][Ll][Ii][Nn][Gg]|[Ww][Aa][Rr][Ee][Hh][Oo][Uu][Ss][Ee]|[Oo][Tt][Hh][Ee][Rr])?\s*$`；地址类型：SHIPPING 收货 / BILLING 账单 / WAREHOUSE 仓库 / OTHER 其他，大小写不限且忽略首尾空白，统一存大写；不传为收货
- `label` (`string`): 长度: [0, 128]；地址标签，例：总部、LA Warehouse、Home
- `recipientName` (`string`): 长度: [0, 255]；收件人，例：Alice Chen
- `phone` (`string`): 长度: [0, 64]；联系电话，例：+1-555-0100
- `countryCode` (`string`): 长度: [0, 16]；国家码，例：US、CN
- `province` (`string`): 长度: [0, 64]；省/州，例：California、上海
- `city` (`string`): 长度: [0, 64]；城市，例：Los Angeles、上海
- `district` (`string`): 长度: [0, 64]；区县，例：Pudong
- `street1` (`string`): 长度: [0, 256]；地址行 1，例：123 Test Street
- `street2` (`string`): 长度: [0, 256]；地址行 2，例：Suite 100
- `postalCode` (`string`): 长度: [0, 32]；邮编，例：90001
- `isDefaultShipping` (`boolean`): 是否默认收货地址
- `isDefaultBilling` (`boolean`): 是否默认账单地址
- `status` (`string`): 长度: [0, 32]；地址状态，例：active、inactive
- `note` (`string`): 备注

#### `CustomerAddressResponse`
- `id` (`string (int64)`)
- `customerId` (`string (int64)`)
- `type` (`string`): 地址类型，例：shipping、billing、business、warehouse、other
- `label` (`string`): 地址标签，例：总部、LA Warehouse、Home
- `recipientName` (`string`): 收件人，例：Alice Chen
- `phone` (`string`): 联系电话，例：+1-555-0100
- `countryCode` (`string`): 国家码，例：US、CN
- `province` (`string`): 省/州，例：California、上海
- `city` (`string`): 城市，例：Los Angeles、上海
- `district` (`string`): 区县，例：Pudong
- `street1` (`string`): 地址行 1，例：123 Test Street
- `street2` (`string`): 地址行 2，例：Suite 100
- `postalCode` (`string`): 邮编，例：90001
- `isDefaultShipping` (`boolean`): 是否默认收货地址
- `isDefaultBilling` (`boolean`): 是否默认账单地址
- `status` (`string`): 地址状态，例：active、inactive
- `note` (`string`): 备注
- `externalSource` (`string`): 来源系统，例：shopify、netsuite
- `externalAccountId` (`string`): 来源账号或店铺，例：demo.myshopify.com
- `externalId` (`string`): 外部 ID，例：Shopify 地址 ID 纯数字 123

#### `CustomerCityResponse`
- `code` (`string`): 城市编码
- `name` (`string`): 城市名称

#### `CustomerContactRequest`
- `name*` (`string`): 长度: [0, 255]；联系人姓名，必填，例：Alice Chen
- `title` (`string`): 长度: [0, 128]；职位，例：Purchasing Manager
- `department` (`string`): 长度: [0, 128]；部门，例：Finance、Warehouse
- `email` (`string`): 长度: [0, 255]；邮箱，例：buyer@example.com；财务、账单联系人的邮箱会带进发票邮件，格式不对的不收
- `phone` (`string`): 长度: [0, 64]；电话，例：+1-555-0100
- `mobile` (`string`): 长度: [0, 64]；手机，例：13800138000
- `role` (`string`): 长度: [0, 32]；角色，例：primary、purchaser、finance、billing、warehouse、decision_maker、technical、other
- `isPrimary` (`boolean`): 是否主联系人
- `status` (`string`): 长度: [0, 32]；联系人状态，例：active、inactive
- `note` (`string`): 备注

#### `CustomerContactResponse`
- `id` (`string (int64)`)
- `customerId` (`string (int64)`)
- `name` (`string`): 联系人姓名，例：Alice Chen
- `title` (`string`): 职位，例：Purchasing Manager
- `department` (`string`): 部门，例：Finance、Warehouse
- `email` (`string`): 邮箱，例：buyer@example.com
- `phone` (`string`): 电话，例：+1-555-0100
- `mobile` (`string`): 手机，例：13800138000
- `role` (`string`): 角色，例：primary、purchaser、finance、warehouse、decision_maker、technical、other
- `isPrimary` (`boolean`): 是否主联系人
- `status` (`string`): 联系人状态，例：active、inactive
- `note` (`string`): 备注
- `externalSource` (`string`): 来源系统，例：shopify、netsuite
- `externalAccountId` (`string`): 来源账号或店铺，例：demo.myshopify.com
- `externalId` (`string`): 外部 ID，例：Shopify 客户 ID 纯数字 123

#### `CustomerCreateRequest`
- `name*` (`string`): 长度: [0, 255]；客户名称，必填，最长 255 字符
- `type` (`string`): 格式: `individual|company`；客户类型：individual / company；为空时 DomainService 兜底 individual
- `status` (`string`): 格式: `active|inactive`；客户状态：active / inactive；为空时 DomainService 兜底 active
- `email` (`string`): 长度: [0, 255]；主邮箱，最长 255 字符
- `phone` (`string`): 长度: [0, 64]；主电话，最长 64 字符
- `companyName` (`string`): 长度: [0, 255]；公司名称，最长 255 字符
- `taxId` (`string`): 长度: [0, 128]；税号，最长 128 字符
- `country` (`string`): 长度: [0, 64]；档案快照地址 - 国家，最长 64 字符
- `province` (`string`): 长度: [0, 64]；档案快照地址 - 省份，最长 64 字符
- `city` (`string`): 长度: [0, 64]；档案快照地址 - 城市，最长 64 字符
- `street` (`string`): 长度: [0, 256]；档案快照地址 - 街道/详细地址，最长 256 字符
- `postalCode` (`string`): 长度: [0, 32]；档案快照地址 - 邮编，最长 32 字符
- `note` (`string`): 备注
- `displayName` (`string`): 长度: [0, 255]；客户展示名称，例：Alice Chen、ACME Trading
- `legalName` (`string`): 长度: [0, 255]；法定名称，例：ACME Trading Co., Ltd.
- `website` (`string`): 长度: [0, 512]；官网，例：https://example.com
- `source` (`string`): 长度: [0, 64]；客户来源，例：manual、shopify、netsuite
- `lifecycleStage` (`string`): 长度: [0, 32]；生命周期阶段，例：lead、prospect、customer、inactive
- `defaultCurrency` (`string`): 长度: [0, 8]；默认币种，例：USD、CNY
- `language` (`string`): 长度: [0, 16]；首选语言，例：en、zh-CN
- `timezone` (`string`): 长度: [0, 64]；时区，例：America/Los_Angeles、Asia/Shanghai
- `parentCustomerId` (`string (int64)`): 上级客户 ID，企业集团/门店层级使用
- `paymentTermId` (`string (int64)`): 默认账期，账期字典主键；不传表示不设
- `salesRep` (`string`): 长度: [0, 128]；默认销售代表名称，最长 128 字符
- `addresses` (`CustomerAddressRequest[]`): 一并创建的地址列表。可空。地址以 customer_address 地址簿为准，主表内联地址 （country/province/city/street/postalCode）只是默认地址的摘要；本字段没传而主表地址有值时， 由 ApplicationService 据此生成一条默认地址。 典型用法（销售订单"快建客户"场景）：传一条 `isDefaultShipping=true` 的收货地址， 由 ApplicationService 在同事务内级联落库；返回 customerId 后调用方再 `GET /customers/{id}/addresses` 把新建的地址拉回来填进订单的收货地址区。
- `contacts` (`CustomerContactRequest[]`): 一并创建的联系人列表。可空——客户新建页填了联系人时传一条 `isPrimary=true` 的主联系人， 由 ApplicationService 在同事务内级联落库。

#### `CustomerExcelImportDecisionsRequest`
Excel 导入执行阶段的「逐行决定」入参。 只针对试算命中已有客户的冲突行；`rowNumber` 用 Excel 1-based 行号（含表头）， `action` 取 SKIP / OVERWRITE。未列出的冲突行执行时默认跳过。
- `decisions` (`CustomerExcelImportDecisionsRequest.Decision[]`): 冲突行的逐行处理决定列表

#### `CustomerExcelImportDecisionsRequest.Decision`
单个冲突行的处理决定。
- `rowNumber` (`int32`): 范围: >= 2；Excel 中的 1-based 行号（含表头行，正文第一行是 2）
- `action*` (`string`): 格式: `SKIP|OVERWRITE`；处理动作：SKIP 跳过该行 / OVERWRITE 覆盖已有客户

#### `CustomerExcelImportPreviewResponse`
- `total` (`int32`): 解析出的非空数据行数
- `toCreate` (`int32`): 未命中已有客户、将直接新增的行数
- `conflicts` (`CustomerExcelImportPreviewResponse.Conflict[]`): 命中已有客户的冲突行明细，供前端逐条选择跳过或覆盖
- `errors` (`CustomerExcelImportRowError[]`): 解析 / 校验失败的行（如 name 为空）

#### `CustomerExcelImportPreviewResponse.Conflict`
一条与已有客户冲突的行。
- `rowNumber` (`int32`): Excel 中的 1-based 行号（含表头行，正文第一行是 2）
- `incoming` (`CustomerExcelImportPreviewResponse.Incoming`): Excel 这一行的客户信息
- `existing` (`CustomerExcelImportPreviewResponse.Existing`): 命中的已有客户信息
- `matchedField` (`string`): 命中字段：EMAIL 或 PHONE

#### `CustomerExcelImportPreviewResponse.Existing`
命中的已有客户信息（含系统编码，便于用户核对是哪一条）。
- `id` (`string (int64)`)
- `code` (`string`): 客户编码，同一商户下唯一
- `name` (`string`): 客户名称
- `email` (`string`): 主邮箱
- `phone` (`string`): 主电话

#### `CustomerExcelImportPreviewResponse.Incoming`
Excel 行里用于展示对比的客户信息。
- `name` (`string`): 客户名称
- `email` (`string`): 主邮箱
- `phone` (`string`): 主电话

#### `CustomerExcelImportResponse`
- `total` (`int32`): 解析出的非空数据行数
- `created` (`int32`): 未命中已有客户、新建成功的行数
- `updated` (`int32`): 命中已有客户且决定为 OVERWRITE、覆盖成功的行数
- `skipped` (`int32`): 命中已有客户且决定为 SKIP（含未给决定的默认跳过）的行数
- `failed` (`int32`): 校验或执行失败的行数，明细见 errors
- `errors` (`CustomerExcelImportRowError[]`): 失败行明细

#### `CustomerExcelImportRowError`
Excel 客户导入的单行错误（HTTP 出参）。试算与执行两个响应共用。
- `rowNumber` (`int32`): Excel 中的 1-based 行号（含表头行，正文第一行是 2）
- `message` (`string`): 错误信息

#### `CustomerPaymentTermRequest`
Set or clear a customer's default payment term. The paymentTermId field is required; pass null to clear.
- `paymentTermId` (`string (int64)`): 账期字典主键；显式传 null 即清空默认账期

#### `CustomerProvinceSummaryResponse`
客户省州字典项。
- `code` (`string`): 省州编码
- `name` (`string`): 省州名称

#### `CustomerRegionSummaryResponse`
客户国家字典项。
- `code` (`string`): 国家编码，如 US / CN
- `name` (`string`): 国家名称

#### `CustomerResponse`
- `id` (`string (int64)`)
- `code` (`string`): 客户编码（系统生成，同一商户下唯一）
- `name` (`string`): 客户名称
- `type` (`string`): 客户类型：individual - 个人；company - 企业
- `status` (`string`): 客户状态：active - 启用；inactive - 停用
- `email` (`string`): 主邮箱
- `phone` (`string`): 主电话
- `companyName` (`string`): 公司名称
- `taxId` (`string`): 税号
- `country` (`string`): 档案快照地址 - 国家
- `province` (`string`): 档案快照地址 - 省份
- `city` (`string`): 档案快照地址 - 城市
- `street` (`string`): 档案快照地址 - 街道/详细地址
- `postalCode` (`string`): 档案快照地址 - 邮编
- `note` (`string`): 备注
- `displayName` (`string`): 客户展示名称，例：Alice Chen、ACME Trading
- `legalName` (`string`): 法定名称，例：ACME Trading Co., Ltd.
- `website` (`string`): 官网，例：https://example.com
- `source` (`string`): 客户来源，例：manual、shopify、netsuite
- `lifecycleStage` (`string`): 生命周期阶段，例：lead、prospect、customer、inactive
- `defaultCurrency` (`string`): 默认币种，例：USD、CNY
- `language` (`string`): 首选语言，例：en、zh-CN
- `timezone` (`string`): 时区，例：America/Los_Angeles、Asia/Shanghai
- `parentCustomerId` (`string (int64)`): 上级客户 ID，企业集团/门店层级使用
- `paymentTermId` (`string (int64)`): 默认账期，账期字典主键；为空表示没设
- `salesRep` (`string`): 默认销售代表名称；为空表示未指定
- `externalSource` (`string`): 首次来源系统，例：shopify
- `externalAccountId` (`string`): 首次来源账号或店铺，例：demo.myshopify.com
- `externalId` (`string`): 首次来源外部 ID，例：Shopify 客户 ID 纯数字 123
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 最后更新时间

#### `CustomerUpdateRequest`
- `name*` (`string`): 长度: [0, 255]；客户名称，必填，最长 255 字符
- `type` (`string`): 格式: `individual|company`；客户类型：individual / company
- `status` (`string`): 格式: `active|inactive`；客户状态：active / inactive
- `email` (`string`): 长度: [0, 255]；主邮箱，最长 255 字符
- `phone` (`string`): 长度: [0, 64]；主电话，最长 64 字符
- `companyName` (`string`): 长度: [0, 255]；公司名称，最长 255 字符
- `taxId` (`string`): 长度: [0, 128]；税号，最长 128 字符
- `country` (`string`): 长度: [0, 64]；档案快照地址 - 国家，最长 64 字符
- `province` (`string`): 长度: [0, 64]；档案快照地址 - 省份，最长 64 字符
- `city` (`string`): 长度: [0, 64]；档案快照地址 - 城市，最长 64 字符
- `street` (`string`): 长度: [0, 256]；档案快照地址 - 街道/详细地址，最长 256 字符
- `postalCode` (`string`): 长度: [0, 32]；档案快照地址 - 邮编，最长 32 字符
- `note` (`string`): 备注
- `displayName` (`string`): 长度: [0, 255]；客户展示名称，例：Alice Chen、ACME Trading
- `legalName` (`string`): 长度: [0, 255]；法定名称，例：ACME Trading Co., Ltd.
- `website` (`string`): 长度: [0, 512]；官网，例：https://example.com
- `source` (`string`): 长度: [0, 64]；客户来源，例：manual、shopify、netsuite
- `lifecycleStage` (`string`): 长度: [0, 32]；生命周期阶段，例：lead、prospect、customer、inactive
- `defaultCurrency` (`string`): 长度: [0, 8]；默认币种，例：USD、CNY
- `language` (`string`): 长度: [0, 16]；首选语言，例：en、zh-CN
- `timezone` (`string`): 长度: [0, 64]；时区，例：America/Los_Angeles、Asia/Shanghai
- `parentCustomerId` (`string (int64)`): 上级客户 ID，企业集团/门店层级使用
- `salesRep` (`string`): 长度: [0, 128]；默认销售代表名称，最长 128 字符；不传保留原值，传空串或空白则清空

#### `SupplierAddressRequest`
供应商注册地址、账单地址及发货地址的保存参数。
- `id` (`string (int64)`)
- `version` (`int32`)
- `addressType*` (`string`)
- `country` (`string`)
- `province` (`string`)
- `city` (`string`)
- `street` (`string`)
- `postalCode` (`string`)
- `contactName` (`string`)
- `phone` (`string`)

#### `SupplierAddressResponse`
供应商注册地址、账单地址及发货地址的只读快照。
- `id` (`string (int64)`)
- `supplierId` (`string (int64)`)
- `addressType` (`string`)
- `country` (`string`)
- `province` (`string`)
- `city` (`string`)
- `street` (`string`)
- `postalCode` (`string`)
- `contactName` (`string`)
- `phone` (`string`)
- `version` (`int32`)

#### `SupplierContactRequest`
供应商多联系人的保存参数。
- `id` (`string (int64)`)
- `version` (`int32`)
- `role` (`string`)
- `name*` (`string`)
- `phone` (`string`)
- `email` (`string`)
- `isPrimary` (`boolean`)

#### `SupplierContactResponse`
供应商多联系人的只读快照。
- `id` (`string (int64)`)
- `supplierId` (`string (int64)`)
- `role` (`string`)
- `name` (`string`)
- `phone` (`string`)
- `email` (`string`)
- `isPrimary` (`boolean`)
- `version` (`int32`)

#### `SupplierCreateRequest`
- `code*` (`string`): 长度: [0, 64]；供应商编码，同一商户下唯一
- `name*` (`string`): 长度: [0, 128]；供应商名称
- `type*` (`string`): 格式: `MANUFACTURER|DISTRIBUTOR|WHOLESALER|SERVICE_PROVIDER`；供应商类型：MANUFACTURER 制造商 / DISTRIBUTOR 分销商 / WHOLESALER 批发商 / SERVICE_PROVIDER 服务商
- `status*` (`string`): 格式: `ACTIVE|INACTIVE`；状态：ACTIVE 启用 / INACTIVE 停用
- `contactName` (`string`): 长度: [0, 64]；主联系人姓名
- `contactPhone` (`string`): 长度: [0, 32]；主联系人电话
- `contactEmail` (`string`): 长度: [0, 128]；主联系人邮箱
- `country` (`string`): 长度: [0, 64]；地址 - 国家
- `province` (`string`): 长度: [0, 64]；地址 - 省份
- `city` (`string`): 长度: [0, 64]；地址 - 城市
- `street` (`string`): 长度: [0, 255]；地址 - 街道 / 详细地址
- `postalCode` (`string`): 长度: [0, 32]；地址 - 邮编
- `taxNo` (`string`): 长度: [0, 64]；税号
- `settlementCurrency` (`string`): 长度: [0, 16]；结算币种，例：USD、CNY
- `paymentTerm` (`string`): 长度: [0, 64]；付款条件，例：NET30、PREPAID
- `leadTimeDays` (`int32`): 标准交期（天）
- `remark` (`string`): 长度: [0, 500]；备注

#### `SupplierExternalOptionPageResponse`
仓库侧供应商候选页响应。
- `options` (`SupplierExternalOptionPageResponse.OptionItem[]`): 本页候选项
- `hasMore` (`boolean`): 是否还有下一页

#### `SupplierExternalOptionPageResponse.OptionItem`
- `value` (`string`): 仓库侧供应商组织号，选中后写入映射的 externalValue，如 ORG-16301
- `label` (`string`): 仓库侧展示名，如 Shenzhen Factory

#### `SupplierLocationValueUpsertRequest`
仓库列格 upsert 请求（一格一值，已有则覆盖；同仓组织号唯一归属）。
- `supplierId*` (`string (int64)`): OMS 供应商 id
- `locationId*` (`string (int64)`): 仓库 location id（矩阵仓库列）
- `externalValue*` (`string`): 长度: [0, 128]；仓库侧供应商组织号，如 Item WMS 的 ORG-16301
- `externalLabel` (`string`): 长度: [0, 255]；候选清单选中时的仓库侧展示名快照；自由输入不传

#### `SupplierMatrixResponse`
供应商映射矩阵一页的响应（矩阵只有仓库列，无兜底配置）。
- `rows` (`SupplierMatrixResponse.RowItem[]`): 矩阵行：本页的供应商
- `locationCells` (`SupplierMatrixResponse.LocationCellItem[]`): 矩阵格：本页这些供应商在各仓库已配置的映射值
- `total` (`int64 (number | string)`): 满足关键词的供应商总数，前端翻页用

#### `SupplierMatrixResponse.LocationCellItem`
仓库列格（一格一值；同仓组织号唯一归属）。
- `id` (`string (int64)`)
- `supplierId` (`string (int64)`)
- `locationId` (`string (int64)`)
- `externalValue` (`string`): 仓库侧供应商组织号，如 ORG-16301
- `externalLabel` (`string`): 候选清单选中时的仓库侧展示名快照；自由输入时为空

#### `SupplierMatrixResponse.RowItem`
矩阵行：一个供应商。
- `id` (`string (int64)`)
- `code` (`string`): 供应商编码，商户内唯一，如 SUP001
- `name` (`string`): 供应商名称，如 Shenzhen Factory
- `status` (`string`): 状态：ACTIVE 启用 / INACTIVE 停用

#### `SupplierProcurementProfileRequest`
供应商采购默认项，version 来自读取的资料版本。
- `version*` (`int32`)
- `paymentTermId` (`string (int64)`)
- `printTemplateCode` (`string`)

#### `SupplierProcurementProfileResponse`
供应商采购资料，联系人和地址分别保存。
- `supplierId` (`string (int64)`)
- `version` (`int32`)
- `paymentTermId` (`string (int64)`)
- `printTemplateCode` (`string`)
- `settlementCurrency` (`string`)
- `contacts` (`SupplierContactResponse[]`)
- `addresses` (`SupplierAddressResponse[]`)

#### `SupplierResponse`
- `id` (`string (int64)`)
- `code` (`string`): 供应商编码，同一商户下唯一
- `name` (`string`): 供应商名称
- `type` (`string`): 供应商类型：MANUFACTURER 制造商 / DISTRIBUTOR 分销商 / WHOLESALER 批发商 / SERVICE_PROVIDER 服务商
- `status` (`string`): 状态：ACTIVE 启用 / INACTIVE 停用
- `contactName` (`string`): 主联系人姓名
- `contactPhone` (`string`): 主联系人电话
- `contactEmail` (`string`): 主联系人邮箱
- `country` (`string`): 地址 - 国家
- `province` (`string`): 地址 - 省份
- `city` (`string`): 地址 - 城市
- `street` (`string`): 地址 - 街道 / 详细地址
- `postalCode` (`string`): 地址 - 邮编
- `taxNo` (`string`): 税号
- `settlementCurrency` (`string`): 结算币种，例：USD、CNY
- `paymentTerm` (`string`): 付款条件，例：NET30、PREPAID
- `leadTimeDays` (`int32`): 标准交期（天）
- `remark` (`string`): 备注
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 最后更新时间

#### `SupplierTargetsResponse`
供应商映射矩阵列头响应（仅仓库列）。
- `warehouses` (`SupplierTargetsResponse.WarehouseItem[]`): 矩阵的仓库列头

#### `SupplierTargetsResponse.WarehouseItem`
installationCode 非空表示可尝试拉插件供应商候选（拉取本身 fail-soft）。
- `id` (`string (int64)`)
- `name` (`string`): 仓库名称
- `code` (`string`): 仓库编码
- `installationCode` (`string`): 该仓绑定的插件 installation 编码；非空表示可尝试拉插件供应商候选

#### `SupplierUpdateRequest`
更新供应商请求体。id 通过 path variable 传入，不放在 body 里。
- `code*` (`string`): 长度: [0, 64]；供应商编码，同一商户下唯一
- `name*` (`string`): 长度: [0, 128]；供应商名称
- `type*` (`string`): 格式: `MANUFACTURER|DISTRIBUTOR|WHOLESALER|SERVICE_PROVIDER`；供应商类型：MANUFACTURER 制造商 / DISTRIBUTOR 分销商 / WHOLESALER 批发商 / SERVICE_PROVIDER 服务商
- `status*` (`string`): 格式: `ACTIVE|INACTIVE`；状态：ACTIVE 启用 / INACTIVE 停用
- `contactName` (`string`): 长度: [0, 64]；主联系人姓名
- `contactPhone` (`string`): 长度: [0, 32]；主联系人电话
- `contactEmail` (`string`): 长度: [0, 128]；主联系人邮箱
- `country` (`string`): 长度: [0, 64]；地址 - 国家
- `province` (`string`): 长度: [0, 64]；地址 - 省份
- `city` (`string`): 长度: [0, 64]；地址 - 城市
- `street` (`string`): 长度: [0, 255]；地址 - 街道 / 详细地址
- `postalCode` (`string`): 长度: [0, 32]；地址 - 邮编
- `taxNo` (`string`): 长度: [0, 64]；税号
- `settlementCurrency` (`string`): 长度: [0, 16]；结算币种，例：USD、CNY
- `paymentTerm` (`string`): 长度: [0, 64]；付款条件，例：NET30、PREPAID
- `leadTimeDays` (`int32`): 标准交期（天）
- `remark` (`string`): 长度: [0, 500]；备注
