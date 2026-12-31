# 库存、口径规则、低库存阈值与库存成本

> 涵盖：库存查询与选品、可用/可售口径规则、低库存阈值、库存成本启用/台账/调整、库存看板。共 **41** 个端点、**69** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **入库出库选品**（4）
  - `GET /app-api/v1/location-item-candidates` — 搜索选品候选
  - `POST /app-api/v1/location-item-candidates/lookup` — 按编码精确查找选品候选
  - `POST /app-api/v1/location-item-candidates/stock` — 按仓库货号批量取本仓库存
  - `GET /app-api/v1/location-item-candidates/variants` — 按 id 取 OMS 商品展示信息
- **Inventory 库存口径规则**（5）
  - `GET /app-api/v1/inventory/availability-rule` — 读取当前商户的可用库存口径（未配置时返回默认公式）
  - `PUT /app-api/v1/inventory/availability-rule` — 保存当前商户的可用库存口径（全量覆盖；默认公式 = 全部减项在场）
  - `GET /app-api/v1/inventory/sellable-rule` — 读取当前商户的可售库存口径（merchant 默认行 + 全部渠道覆写行）
  - `PUT /app-api/v1/inventory/sellable-rule` — 保存当前商户的可售库存口径（merchant 默认行或渠道覆写行，全量覆盖）
  - `DELETE /app-api/v1/inventory/sellable-rule/channel-override` — 撤销某渠道的可售口径覆写（回到继承 merchant 默认；幂等）
- **Inventory 库存预警阈值**（5）
  - `GET /app-api/v1/inventory/low-stock-threshold` — 读取当前商户的预警阈值默认档（无配置返回三条线全空）
  - `PUT /app-api/v1/inventory/low-stock-threshold` — 保存当前商户的预警阈值默认档（三条线全量覆盖，缺省即不监控）
  - `GET /app-api/v1/inventory/low-stock-threshold/item` — 读取某货品的预警阈值覆写（全局线 + 各仓仓级线）
  - `PUT /app-api/v1/inventory/low-stock-threshold/item` — 保存某货品的一条预警阈值覆写（全局线或某仓的仓级线）
  - `DELETE /app-api/v1/inventory/low-stock-threshold/item` — 撤销某货品的一条预警阈值覆写（回到继承商户默认；幂等）
- **Inventory Cost 库存成本**（10）
  - `GET /app-api/v1/inventory-costs` — 查询各仓 SKU 库存成本余额列表
  - `POST /app-api/v1/inventory-costs/activate` — 确认期初并启用库存成本核算
  - `POST /app-api/v1/inventory-costs/adjustments` — 手工调整库存成本数量（正数入库需附单价，负数出库按移动均价）
  - `GET /app-api/v1/inventory-costs/ledger` — 分页查询库存成本收发分录台账
  - `GET /app-api/v1/inventory-costs/opening-preview` — 预览库存成本启用前的期初结存
  - `POST /app-api/v1/inventory-costs/resolve` — 为未定价来源补录成本单价
  - `GET /app-api/v1/inventory-costs/state` — 查询商户库存成本启用状态
  - `POST /app-api/v1/inventory-costs/sync/{sourceType}/{groupKey}` — 重试指定来源的成本同步
  - `GET /app-api/v1/inventory-costs/syncs` — 查询库存成本同步记录列表
  - `GET /app-api/v1/inventory-costs/unpriced-sources` — 查询指定仓 SKU 的未定价成本来源
- **Inventory Item**（6）
  - `GET /app-api/v1/inventory/items` — Item 维度库存分页（跨仓库 SUM 聚合，可按选中仓库过滤）
  - `GET /app-api/v1/inventory/items/{locationItemId}` — Item 维度库存详情（含各仓库分布）
  - `GET /app-api/v1/inventory/items/{locationItemId}/allocations` — SKU 维度平台预占明细（outbound_order_claim）分页，逐出库单列出订购 / 已发 / 已拣 / 贡献量，按贡献量 DESC
  - `GET /app-api/v1/inventory/items/{locationItemId}/in-transit-orders` — SKU 维度在途入库单明细（跨插件），按入库单 × 仓库 × 申报单位展开，不同单位不相加
  - `GET /app-api/v1/inventory/items/{locationItemId}/ledger-entries` — SKU 维度账本流水（inventory_ledger_entry）分页，按 posted_at DESC（跨插件）
  - `GET /app-api/v1/inventory/items/{locationItemId}/lines` — SKU 维度明细流水（plugin_inventory）分页，按 sync_run_id DESC（跨插件）
- **InventoryDashboard 库存概览**（5）
  - `GET /app-api/v1/inventory-dashboard/cover` — 可撑天数分布与断货风险清单
  - `GET /app-api/v1/inventory-dashboard/health` — 库龄 / 效期 / 在途到货 / 滞销
  - `GET /app-api/v1/inventory-dashboard/overview` — 库存概况（件数合计 / SKU 计数 / 按仓分布与最近全量同步）
  - `GET /app-api/v1/inventory-dashboard/transfer-suggestions` — 多仓调拨建议：同一 SKU 某仓积压、另一仓快断时建议调拨量
  - `GET /app-api/v1/inventory-dashboard/trend` — 在仓 / 可用趋势、指标带环比、周转天数与动销 SKU 平均断货天数（日期按洛杉矶时区）
- **Location Item Inventory**（3）
  - `GET /app-api/v1/location-item-inventories` — 分页查询库存（按 location / externalItemId 过滤）
  - `POST /app-api/v1/location-item-inventories/availability` — 按仓库 + 商品变体批量查可用量（建出库单前库存充足性软校验）
  - `GET /app-api/v1/location-item-inventories/by-location/{locationId}` — 按 location 查所有 SKU 库存（仓库详情用，支持 keyword 搜索）
- **Location Item Picker**（3）
  - `GET /app-api/v1/location-items` — 按关键字搜索 location item（picker 用）
  - `GET /app-api/v1/location-items/by-external-code` — 按 externalItemCode 查 location item（含 UOM）
  - `POST /app-api/v1/location-items/lookup-by-external-ids` — 按 externalItemId 批量查 location item（补商品名用）

## 接口详情

### 入库出库选品

#### `GET /app-api/v1/location-item-candidates` — 搜索选品候选
> 按 OMS 商品名、规格、编码、条码与本仓货号、仓库商品名、条码匹配，多个词须同时命中；kind=ALL（默认）两种都列，OMS 只列 OMS 商品，WAREHOUSE 只列本仓未配对的仓库商品；availableOnly=true 只列本仓有可用量的；能选的在前，最多 50 条
- **Query 参数**:
  - `locationId*` (`string (int64)`)
  - `keyword` (`string`)
  - `kind` (`string`): 枚举: `ALL | OMS | WAREHOUSE`；默认: `"ALL"`
  - `availableOnly` (`boolean`): 默认: `false`
- **Response** (`RespData.data`): `LocationItemCandidatePageResult`

#### `POST /app-api/v1/location-item-candidates/lookup` — 按编码精确查找选品候选
> 扫码与批量粘贴用；一个编码命中多个候选时全部返回，不能选的也返回并写明原因
- **Body** (`application/json`, 必填): `LocationItemCandidateLookupRequest`
- **Response** (`RespData.data`): `LocationItemLookupResult[]`

#### `POST /app-api/v1/location-item-candidates/stock` — 按仓库货号批量取本仓库存
> 单据明细行显示在仓、可用量用；货号完全相等匹配，取不到的不在结果里
- **Body** (`application/json`, 必填): `LocationItemStockRequest`
- **Response** (`RespData.data`): `LocationItemCandidateResult.WarehouseItem[]`

#### `GET /app-api/v1/location-item-candidates/variants` — 按 id 取 OMS 商品展示信息
> 单据上已保存的行回显图、名称、规格用；不看商品状态
- **Query 参数**: `ids*` (`string (int64)[]`, repeat-key)
- **Response** (`RespData.data`): `LocationItemCandidateResult.Variant[]`

### Inventory 库存口径规则

#### `GET /app-api/v1/inventory/availability-rule` — 读取当前商户的可用库存口径（未配置时返回默认公式）
- **Response** (`RespData.data`): `InventoryAvailabilityRuleResponse`

#### `PUT /app-api/v1/inventory/availability-rule` — 保存当前商户的可用库存口径（全量覆盖；默认公式 = 全部减项在场）
- **Body** (`application/json`, 必填): `InventoryAvailabilityRuleSaveRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/inventory/sellable-rule` — 读取当前商户的可售库存口径（merchant 默认行 + 全部渠道覆写行）
- **Response** (`RespData.data`): `InventorySellableRuleResponse`

#### `PUT /app-api/v1/inventory/sellable-rule` — 保存当前商户的可售库存口径（merchant 默认行或渠道覆写行，全量覆盖）
- **Body** (`application/json`, 必填): `InventorySellableRuleSaveRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/inventory/sellable-rule/channel-override` — 撤销某渠道的可售口径覆写（回到继承 merchant 默认；幂等）
- **Query 参数**: `channelInstallationCode*` (`string`)
- **Response** (`RespData.data`): `boolean`

### Inventory 库存预警阈值

#### `GET /app-api/v1/inventory/low-stock-threshold` — 读取当前商户的预警阈值默认档（无配置返回三条线全空）
- **Response** (`RespData.data`): `InventoryLowStockThresholdResponse`

#### `PUT /app-api/v1/inventory/low-stock-threshold` — 保存当前商户的预警阈值默认档（三条线全量覆盖，缺省即不监控）
- **Body** (`application/json`, 必填): `InventoryLowStockDefaultSaveRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/inventory/low-stock-threshold/item` — 读取某货品的预警阈值覆写（全局线 + 各仓仓级线）
- **Query 参数**: `externalItemId*` (`string`)
- **Response** (`RespData.data`): `InventoryLowStockItemThresholdResponse`

#### `PUT /app-api/v1/inventory/low-stock-threshold/item` — 保存某货品的一条预警阈值覆写（全局线或某仓的仓级线）
- **Body** (`application/json`, 必填): `InventoryLowStockItemSaveRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/v1/inventory/low-stock-threshold/item` — 撤销某货品的一条预警阈值覆写（回到继承商户默认；幂等）
- **Query 参数**:
  - `scope*` (`string`): 枚举: `MERCHANT_DEFAULT | ITEM_GLOBAL | ITEM_LOCATION`
  - `externalItemId*` (`string`)
  - `locationId` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

### Inventory Cost 库存成本

#### `GET /app-api/v1/inventory-costs` — 查询各仓 SKU 库存成本余额列表
- **Query 参数**: `locationId` (`string (int64)`)；`masterVariantId` (`string (int64)`)
- **Response** (`RespData.data`): `InventoryCostResult.Balance[]`

#### `POST /app-api/v1/inventory-costs/activate` — 确认期初并启用库存成本核算
- **Body** (`application/json`, 必填): `ActivateInventoryCostRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/inventory-costs/adjustments` — 手工调整库存成本数量（正数入库需附单价，负数出库按移动均价）
- **Body** (`application/json`, 必填): `AdjustInventoryCostRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/inventory-costs/ledger` — 分页查询库存成本收发分录台账
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `locationId` (`string (int64)`)
  - `masterVariantId` (`string (int64)`)
  - `sourceKey` (`string`)
- **Response** (`RespData.data`): `RespPage<InventoryCostResult.Ledger>`

#### `GET /app-api/v1/inventory-costs/opening-preview` — 预览库存成本启用前的期初结存
- **Query 参数**: `currency` (`string`)
- **Response** (`RespData.data`): `InventoryCostResult.Preview`

#### `POST /app-api/v1/inventory-costs/resolve` — 为未定价来源补录成本单价
- **Body** (`application/json`, 必填): `ResolveInventoryCostRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/inventory-costs/state` — 查询商户库存成本启用状态
- **Response** (`RespData.data`): `InventoryCostResult.State`

#### `POST /app-api/v1/inventory-costs/sync/{sourceType}/{groupKey}` — 重试指定来源的成本同步
- **Path 参数**: `sourceType*` (`string`, 枚举: `INBOUND | OUTBOUND`（成本来源类型）)；`groupKey*` (`string`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/v1/inventory-costs/syncs` — 查询库存成本同步记录列表
- **Response** (`RespData.data`): `InventoryCostResult.Sync[]`

#### `GET /app-api/v1/inventory-costs/unpriced-sources` — 查询指定仓 SKU 的未定价成本来源
- **Query 参数**: `locationId*` (`string (int64)`)；`masterVariantId*` (`string (int64)`)
- **Response** (`RespData.data`): `InventoryCostResult.UnpricedSource[]`

### Inventory Item

#### `GET /app-api/v1/inventory/items` — Item 维度库存分页（跨仓库 SUM 聚合，可按选中仓库过滤）
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`): 关键字模糊查 external_item_code / name / external_item_id
  - `locationIds` (`string (int64)[]`): repeat-key；可选，按选中仓库过滤（多值）：SKU 只保留出现在选中仓库的，数量只加总选中仓库
  - `hasInTransit` (`boolean`): 可选，true = 只看有在途的 SKU（选中仓库时按选中仓库的在途判定）
  - `ownerId` (`string (int64)`): 可选，按货主过滤：SKU 只保留该货主有库存的，数量只出该货主的在仓 / 仓库占用 / 残次 / 冻结；可用量、平台预占、在途在货主维度不成立，留空
  - `stockStatus` (`string`): 枚举: `OUT_OF_STOCK | NEGATIVE_AVAILABLE | LOW_STOCK`；可选，库存状态：OUT_OF_STOCK 断货 / NEGATIVE_AVAILABLE 负可用 / LOW_STOCK 低于预警线；与概览页库存页签同一份计算结果（短时缓存），按 SKU 跨全部仓库判定
- **Response** (`RespData.data`): `RespPage<InventoryItemSummaryResponse>`

#### `GET /app-api/v1/inventory/items/{locationItemId}` — Item 维度库存详情（含各仓库分布）
- **Path 参数**: `locationItemId*` (`string (int64)`)
- **Response** (`RespData.data`): `InventoryItemDetailResponse`

#### `GET /app-api/v1/inventory/items/{locationItemId}/allocations` — SKU 维度平台预占明细（outbound_order_claim）分页，逐出库单列出订购 / 已发 / 已拣 / 贡献量，按贡献量 DESC
- **Path 参数**: `locationItemId*` (`string (int64)`)
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `locationId` (`string (int64)`): 可选，按仓库筛选；省略则跨仓
  - `keyword` (`string`): 可选，关键字模糊查 出库单号 / 三方单号
- **Response** (`RespData.data`): `RespPage<InventoryAllocationLineResponse>`

#### `GET /app-api/v1/inventory/items/{locationItemId}/in-transit-orders` — SKU 维度在途入库单明细（跨插件），按入库单 × 仓库 × 申报单位展开，不同单位不相加
- **Path 参数**: `locationItemId*` (`string (int64)`)
- **Query 参数**: `locationId` (`string (int64)`): 可选，按仓库筛选；省略则跨仓
- **Response** (`RespData.data`): `InventoryInTransitOrderResponse[]`

#### `GET /app-api/v1/inventory/items/{locationItemId}/ledger-entries` — SKU 维度账本流水（inventory_ledger_entry）分页，按 posted_at DESC（跨插件）
- **Path 参数**: `locationItemId*` (`string (int64)`)
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `locationId` (`string (int64)`): 可选，按仓库筛选；须在该 SKU 的仓库集合内，否则返回空
  - `reasons` (`string[]`): repeat-key；可选，按过账原因精确筛选，多值（LedgerReason 枚举名，如 ALLOCATE）
- **Response** (`RespData.data`): `RespPage<InventoryLedgerEntryView>`

#### `GET /app-api/v1/inventory/items/{locationItemId}/lines` — SKU 维度明细流水（plugin_inventory）分页，按 sync_run_id DESC（跨插件）
- **Path 参数**: `locationItemId*` (`string (int64)`)
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `locationId` (`string (int64)`): 可选，按仓库筛选；自建仓库或不存在的仓库返回空
  - `bucket` (`string`): 枚举: `AVAILABLE | WMS_RESERVED | DAMAGED | HOLD`；可选，按库存桶钻取：AVAILABLE / WMS_RESERVED / DAMAGED / HOLD。取数条件与过账分桶口径同源；平台预占不在此列，走 allocations 端点
  - `keyword` (`string`): 可选，关键字模糊查 仓库code / 批次 / 序列号 / LP / 状态 / 行号
- **Response** (`RespData.data`): `RespPage<InventoryLineResponse>`

### InventoryDashboard 库存概览

#### `GET /app-api/v1/inventory-dashboard/cover` — 可撑天数分布与断货风险清单
- **Query 参数**: `windowDays` (`int32`, 默认: `30`，出库速度窗口（天）：7 / 30 / 90，其他值按 30)
- **Response** (`RespData.data`): `InventoryDashboardCoverResult`

#### `GET /app-api/v1/inventory-dashboard/health` — 库龄 / 效期 / 在途到货 / 滞销
- **Response** (`RespData.data`): `InventoryDashboardHealthResult`

#### `GET /app-api/v1/inventory-dashboard/overview` — 库存概况（件数合计 / SKU 计数 / 按仓分布与最近全量同步）
- **Response** (`RespData.data`): `InventoryDashboardResult`

#### `GET /app-api/v1/inventory-dashboard/transfer-suggestions` — 多仓调拨建议：同一 SKU 某仓积压、另一仓快断时建议调拨量
- **Response** (`RespData.data`): `InventoryDashboardTransferResult`

#### `GET /app-api/v1/inventory-dashboard/trend` — 在仓 / 可用趋势、指标带环比、周转天数与动销 SKU 平均断货天数（日期按洛杉矶时区）
- **Query 参数**:
  - `rangeType` (`string`): 默认: `"LAST_30_DAYS"`；时间范围：TODAY / LAST_7_DAYS / LAST_30_DAYS / THIS_MONTH / LAST_90_DAYS，其他值按 LAST_30_DAYS
- **Response** (`RespData.data`): `InventoryDashboardTrendResult`

### Location Item Inventory

#### `GET /app-api/v1/location-item-inventories` — 分页查询库存（按 location / externalItemId 过滤）
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `locationId` (`string (int64)`)
  - `externalItemId` (`string`)
- **Response** (`RespData.data`): `RespPage<LocationItemInventoryResponse>`

#### `POST /app-api/v1/location-item-inventories/availability` — 按仓库 + 商品变体批量查可用量（建出库单前库存充足性软校验）
- **Body** (`application/json`, 必填): `LocationItemAvailabilityRequest`
- **Response** (`RespData.data`): `LocationItemAvailabilityResponse`

#### `GET /app-api/v1/location-item-inventories/by-location/{locationId}` — 按 location 查所有 SKU 库存（仓库详情用，支持 keyword 搜索）
- **Path 参数**: `locationId*` (`string (int64)`)
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`)
- **Response** (`RespData.data`): `RespPage<LocationItemInventoryResponse>`

### Location Item Picker

#### `GET /app-api/v1/location-items` — 按关键字搜索 location item（picker 用）
- **Query 参数**:
  - `installationCode*` (`string`)
  - `q` (`string`)
  - `pageNo` (`int32`): 默认: `1`
  - `pageSize` (`int32`): 默认: `20`
- **Response** (`RespData.data`): `RespPage<LocationItemSearchResponse>`

#### `GET /app-api/v1/location-items/by-external-code` — 按 externalItemCode 查 location item（含 UOM）
> 按 externalItemCode（= warehouseSku）查 location_item，返回完整 item 信息。 未命中时 data 字段为 null（200 OK，由前端区分"无数据"和"系统错误"）。
- **Query 参数**: `code*` (`string`)
- **Response** (`RespData.data`): `LocationItemSearchResponse`

#### `POST /app-api/v1/location-items/lookup-by-external-ids` — 按 externalItemId 批量查 location item（补商品名用）
> 只存了仓库系统商品档案号、需要展示商品名的页面（如入库单详情行）拿一页的档案号一次换回商品名与仓库 SKU 文本。未命中的档案号不返回，调用方保留原始档案号展示
- **Body** (`application/json`, 必填): `LocationItemLookupRequest`
- **Response** (`RespData.data`): `LocationItemSearchResponse[]`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `ActivateInventoryCostRequest`
- `currency*` (`string`)
- `cutoffAt*` (`string (date-time)`)
- `snapshotToken*` (`string`)
- `reason*` (`string`)
- `openings*` (`ActivateInventoryCostRequest.Opening[]`)

#### `ActivateInventoryCostRequest.Opening`
- `locationId*` (`string (int64)`)
- `masterVariantId*` (`string (int64)`)
- `quantity*` (`number`): 范围: >= 0
- `unitCost*` (`number`): 范围: >= 0

#### `AdjustInventoryCostRequest`
- `requestKey*` (`string`): 长度: [0, 64]
- `locationId*` (`string (int64)`)
- `masterVariantId*` (`string (int64)`)
- `expectedVersion` (`int32`)
- `quantity*` (`number`)
- `unitCost` (`number`): 范围: >= 0
- `reason*` (`string`): 长度: [0, 500]

#### `BucketTerm`
口径公式明细行：一个物理桶带一个符号，口径值 = Σ sign × bucket。 JSONB 持久化在 `inventory_availability_rule.bucket_terms`，元素形如 `{"bucket":"ON_HAND","sign":"ADD"}`。合法组合由 `InventoryAvailabilityRuleDomainService` 校验收口：底座三行 （ON_HAND 加、WMS_RESERVED 减、OMS_ALLOCATED 减）必在且方向固定； 可选行方向固定、缺席语义随方向相反——减项缺席即该桶计入口径值， 加项缺席即该桶不计入。AVAILABLE 口径可选行为 DAMAGED / HOLD（减）与 IN_TRANSIT（加，预计入库在途计入可用）；SELLABLE 口径额外允许 DEMAND_RESERVED（减，不落仓，逐仓求和后在 masterVariant 全局扣一次， 见 SellableAperture 的求值分解）。
- `bucket` (`string`): 枚举: `ON_HAND | WMS_RESERVED | OMS_ALLOCATED | DAMAGED | HOLD | DEMAND_RESERVED | IN_TRANSIT | WMS_DIRECT_UNPICKED`；物理桶（余额行分量桶；SELLABLE 公式还可含 DEMAND_RESERVED 全局桶与 IN_TRANSIT 在途桶）
- `sign` (`string`): 枚举: `ADD | SUBTRACT`；符号：ADD 加项 / SUBTRACT 减项

#### `InventoryAllocationLineResponse`
- `id` (`string`): outbound_order_claim.id（雪花），序列化为 String 防前端精度丢失
- `outboundOrderId` (`string`): OMS 出库单主键（String），供前端钻取出库单详情
- `orderNo` (`string`): OMS 出库单号（OB-yyyyMMdd-NNNNN）
- `externalOrderNo` (`string`): 该单的仓库单号（DN）。建单入场时为空，下发受理回填后才有
- `locationId` (`string`): 所在仓库
- `locationName` (`string`): 所在仓库展示名
- `orderedQty` (`number`): 该单该商品订购量（基本计量单位）
- `shippedQty` (`number`): 已发量（基本计量单位）
- `pickedQty` (`number`): 已拣量（基本计量单位），取自仓库按单占用镜像
- `contribution` (`number`): 本行计入平台预占的量 = max(订购 − 已发 − 已拣, 0)

#### `InventoryAvailabilityRuleResponse`
库存口径规则响应（当前仅可用口径 AVAILABLE）。
- `aperture` (`string`): 口径代码：AVAILABLE 可用库存（履约域：分仓 / 派单闸门 / 缺货异常旗）
- `bucketTerms` (`BucketTerm[]`): 当前生效的公式明细行：元素 {bucket, sign}，口径值 = Σ sign × 桶值。底座三行（ON_HAND 加、WMS_RESERVED 减、OMS_ALLOCATED 减）固定，可选行 DAMAGED / HOLD（减项，缺席即该桶计入可用）与 IN_TRANSIT（加项，缺席即在途不计入可用）
- `customized` (`boolean`): 是否已有持久化的自定义配置：false = 未保存过，默认公式生效中
- `version` (`int32`): 乐观锁版本（保存时回传校验）；无持久化配置时为 null

#### `InventoryAvailabilityRuleSaveRequest`
保存库存可用口径规则入参（全量覆盖语义）。 提交当前 merchant 可用口径的完整公式明细行；校验规则 （底座三行固定 / 可选行 DAMAGED、HOLD 减项与 IN_TRANSIT 加项 / 同桶不重复）由 DomainService 收口。
- `bucketTerms*` (`BucketTerm[]`): 公式明细行（非空；元素 {bucket, sign}）
- `version` (`int32`): 乐观锁版本（首次保存可空；编辑既有配置时必传，与库内不一致则 409）

#### `InventoryCostResult.Balance`
- `locationId` (`string (int64)`)
- `locationName` (`string`)
- `masterVariantId` (`string (int64)`)
- `sku` (`string`)
- `productName` (`string`)
- `baseUomCode` (`string`)
- `quantity` (`number`)
- `physicalQuantity` (`number`)
- `unitCost` (`number`)
- `totalValue` (`number`)
- `currency` (`string`)
- `quality` (`string`)
- `version` (`int32`)

#### `InventoryCostResult.Ledger`
- `id` (`string (int64)`)
- `sourceKey` (`string`)
- `documentNo` (`string`)
- `sequence` (`int32`)
- `entryType` (`string`)
- `quantity` (`number`)
- `amount` (`number`)
- `unitCost` (`number`)
- `currency` (`string`)
- `quality` (`string`)
- `originalLedgerId` (`string (int64)`)
- `previousLedgerId` (`string (int64)`)
- `occurredAt` (`string (date-time)`)
- `recordedAt` (`string (date-time)`)
- `reason` (`string`)
- `sourceQuantities` (`map<string, number>`)

#### `InventoryCostResult.OpeningCandidate`
- `locationId` (`string (int64)`)
- `locationName` (`string`)
- `masterVariantId` (`string (int64)`)
- `sku` (`string`)
- `productName` (`string`)
- `baseUomCode` (`string`)
- `physicalQuantity` (`number`)
- `referenceUnitCost` (`number`)

#### `InventoryCostResult.Preview`
- `currency` (`string`)
- `cutoffAt` (`string (date-time)`)
- `snapshotToken` (`string`)
- `sourceCount` (`int32`)
- `openings` (`InventoryCostResult.OpeningCandidate[]`)
- `warnings` (`InventoryCostWarningView[]`)
- `complete` (`boolean`)

#### `InventoryCostResult.State`
- `active` (`boolean`)
- `currency` (`string`)
- `cutoffAt` (`string (date-time)`)
- `activatedAt` (`string (date-time)`)

#### `InventoryCostResult.Sync`
- `sourceType` (`string`)
- `groupKey` (`string`)
- `status` (`string`)
- `warnings` (`InventoryCostWarningView[]`)
- `lastError` (`string`)
- `lastAttemptAt` (`string (date-time)`)

#### `InventoryCostResult.UnpricedSource`
- `sourceKey` (`string`)
- `documentNo` (`string`)
- `kind` (`string`)
- `quantity` (`number`)
- `unitCost` (`number`)
- `quality` (`string`)
- `version` (`int32`)
- `manualReason` (`string`)

#### `InventoryCostWarningView`
- `code` (`string`)
- `documentNo` (`string`)
- `sourceKey` (`string`)

#### `InventoryDashboardCoverResult`
可撑天数分布与断货风险清单（概览页「库存」页签），按所选速度窗口计算。
- `asOf` (`string (date-time)`): 计算时刻（UTC）
- `windowDays` (`int32`): 出库速度窗口（天）
- `buckets` (`InventoryDashboardCoverResult.BucketCount[]`): 各分档的 SKU 数，分档顺序固定
- `risks` (`InventoryDashboardCoverResult.RiskRow[]`): 断货风险前 10：已断货的排前（按日均出库降序），其余按可撑天数升序
- `snapshotDays` (`int32`): 近 `windowDays` 个过完的日子（洛杉矶时区）里有每日快照的天数；断货天数只在这些天里数， 小于窗口天数说明快照还没攒满

#### `InventoryDashboardCoverResult.BucketCount`
- `bucket` (`string`): 分档：OUT / UNDER_7 / D7_14 / D15_30 / D31_90 / OVER_90 / NO_MOVEMENT
- `skus` (`int64 (number | string)`): SKU 数

#### `InventoryDashboardCoverResult.RiskRow`
- `sku` (`string`): SKU 编码
- `name` (`string`): 仓库侧品名，可空
- `dailyShipped` (`number`): 日均出库（基准单位）
- `available` (`number`): 可用
- `inTransit` (`number`): 在途
- `earliestEta` (`string (date-time)`): 在途入库单里最早的预计到货时间（UTC），没有在途或都没填为 null
- `coverDays` (`number`): 可撑天数，已断货为 null
- `stockoutDays` (`int32`): 近 `windowDays` 个过完的日子里日终可用 ≤ 0 的天数（只数有快照的天，SKU 所在的仓里 最早接入 OMS 的那天之前不数）；一天都数不上为 null

#### `InventoryDashboardHealthResult`
库存健康（概览页「库存」页签的库龄、效期、在途到货、滞销），不随时间范围变化。 库龄与效期按仓库报的库存明细计（同一仓库的「今天」按仓库当地日期取），件数为基准单位； 在途按开放入库单剩余量换算成基准单位。
- `asOf` (`string (date-time)`): 计算时刻（UTC）
- `aging` (`InventoryDashboardHealthResult.Aging`): 库龄分布
- `expiry` (`InventoryDashboardHealthResult.Expiry`): 效期分布
- `arrivals` (`InventoryDashboardHealthResult.Arrivals`): 在途到货分布
- `slowMoving` (`InventoryDashboardHealthResult.SlowMoving`): 滞销

#### `InventoryDashboardHealthResult.Aging`
- `totalQty` (`number`): 明细行在仓合计
- `buckets` (`InventoryDashboardHealthResult.BucketQty[]`): D0_30 / D31_60 / D61_90 / D91_180 / D181_365 / OVER_365 / UNKNOWN（仓库没报入库时间）
- `valueCurrency` (`string`): 按库龄货值的币种（本位币）；商户未启用库存成本为 null
- `valueBuckets` (`InventoryDashboardHealthResult.BucketQty[]`): 按库龄的货值，分档同 `buckets`，各档合计等于总货值；明细里找不到的货值计入 UNKNOWN。商户未启用库存成本为 null

#### `InventoryDashboardHealthResult.Arrivals`
- `totalQty` (`number`): 在途合计（基准单位）
- `buckets` (`InventoryDashboardHealthResult.BucketQty[]`): OVERDUE / WITHIN_7D / D8_14 / D15_28 / LATER / NO_ETA
- `openOrders` (`int64 (number | string)`): 在途入库单数
- `staleOrders` (`int64 (number | string)`): 开单超过 30 天仍在途的入库单数

#### `InventoryDashboardHealthResult.BucketQty`
- `bucket` (`string`): 分档取值见各分布的说明
- `qty` (`number`): 件数

#### `InventoryDashboardHealthResult.Expiry`
- `trackedQty` (`number`): 带到期日的件数（含数据异常）
- `buckets` (`InventoryDashboardHealthResult.BucketQty[]`): EXPIRED / D0_30 / D31_90 / D91_180 / OVER_180 / ANOMALY（到期日不晚于入库日）
- `expiredSellableQty` (`number`): 已过期且仍可发（未冻结、非残次）的件数
- `expiredIsolatedQty` (`number`): 已过期且已被仓库冻结或转残次的件数
- `lots` (`InventoryDashboardHealthResult.LotRow[]`): 临期批次前 10：未隔离、90 天内到期（含已过期），按到期日升序

#### `InventoryDashboardHealthResult.LotRow`
- `sku` (`string`): SKU 编码
- `name` (`string`): 仓库侧品名，可空
- `lotNo` (`string`): 批次号，可空
- `locationId` (`string (int64)`): 仓库 id
- `locationName` (`string`): 仓库名
- `expirationDate` (`string (date)`): 到期日
- `qty` (`number`): 件数

#### `InventoryDashboardHealthResult.SlowMoving`
- `skus` (`int64 (number | string)`): 有在仓、近 90 天零出库的 SKU 数
- `qty` (`number`): 这些 SKU 的在仓件数
- `items` (`InventoryDashboardHealthResult.SlowRow[]`): 按在仓量降序的前 10

#### `InventoryDashboardHealthResult.SlowRow`
- `sku` (`string`): SKU 编码
- `name` (`string`): 仓库侧品名，可空
- `onHand` (`number`): 在仓
- `available` (`number`): 可用
- `oldestReceivedDate` (`string (date)`): 仓库报的最早入库日（按入库仓库的当地日期），没报为 null

#### `InventoryDashboardResult`
库存概况快照（概览页「库存」页签的指标带与按仓分布，「综合」页签的库存提示），不随时间范围变化。 只算仍归属的仓库，插件卸载后残留的幽灵仓不计。可用量按商户的可用口径公式逐行求值再相加， 与库存列表同一个数。SKU 按库存列表的行计（SKU 编码跨仓合计），没有商品档案的余额行只计入件数。
- `asOf` (`string (date-time)`): 计算时刻（UTC）；结果会短时缓存，页面据此标「数据截至」
- `totals` (`InventoryDashboardResult.Totals`): 各桶件数合计（各商品基准单位直接相加，只表示量级）
- `skus` (`InventoryDashboardResult.Skus`): SKU 计数
- `locations` (`InventoryDashboardResult.LocationRow[]`): 按仓分布，按在仓量降序
- `value` (`InventoryDashboardResult.Value`): 库存货值；商户未启用库存成本为 null

#### `InventoryDashboardResult.LocationRow`
- `locationId` (`string (int64)`): 仓库 id
- `name` (`string`): 仓库名
- `skus` (`int64 (number | string)`): 该仓在仓 > 0 的 SKU 数
- `onHand` (`number`): 在仓
- `available` (`number`): 可用
- `inTransit` (`number`): 在途
- `wmsReserved` (`number`): 仓库占用
- `omsAllocated` (`number`): 平台预占
- `hold` (`number`): 冻结
- `damaged` (`number`): 残次
- `lastFullSyncAt` (`string (date-time)`): 最近一次全量快照的收单时间（UTC），30 天内没有为 null
- `syncStale` (`boolean`): 全量快照超过 48 小时没来（含 30 天内没有）
- `value` (`number`): 该仓库存货值（本位币，见 `Value#currency()`）；商户未启用库存成本为 null

#### `InventoryDashboardResult.Skus`
- `total` (`int64 (number | string)`): 有余额行的 SKU 数
- `inStock` (`int64 (number | string)`): 在仓 > 0 的 SKU 数
- `inStockNoAvailable` (`int64 (number | string)`): 在仓 > 0 但可用 ≤ 0 的 SKU 数（货在仓里却一件也派不出去）
- `negativeAvailable` (`int64 (number | string)`): 可用 < 0 的 SKU 数（已派出的比在仓还多）
- `lowStock` (`int64 (number | string)`): 低于可用预警线的 SKU 数（任一仓低于仓级线或跨仓合计低于全局线）；商户没配任何 可用预警线时为 null
- `moving` (`int64 (number | string)`): 近 30 天有需求类出库的 SKU 数（动销）
- `movingInStock` (`int64 (number | string)`): 动销且此刻可用 > 0 的 SKU 数（动销有货率的分子）
- `outOfStock` (`int64 (number | string)`): 动销且此刻可用 ≤ 0 的 SKU 数（断货）
- `stockoutWithin7d` (`int64 (number | string)`): 动销、可用 > 0、按近 30 天速度撑不到 7 天的 SKU 数

#### `InventoryDashboardResult.Totals`
- `onHand` (`number`): 在仓
- `available` (`number`): 可用（口径公式求值）
- `inTransit` (`number`): 在途
- `wmsReserved` (`number`): 仓库占用
- `omsAllocated` (`number`): 平台预占
- `hold` (`number`): 冻结
- `damaged` (`number`): 残次

#### `InventoryDashboardResult.Value`
库存货值：成本余额按（仓库，商品）合计，只计未断开的仓。三档数量是成本口径在库数量（OMS 基准单位， 只计正数），跨商品相加只表示量级，用来算缺成本、暂估各占多少。
- `currency` (`string`): 本位币（启用库存成本时锁定），例 USD
- `total` (`number`): 在库成本价值合计
- `confirmedQty` (`number`): 成本已确认的在库数量
- `provisionalQty` (`number`): 成本暂估的在库数量
- `missingQty` (`number`): 缺成本的在库数量

#### `InventoryDashboardTransferResult`
多仓调拨建议（概览页「库存」页签）：同一 SKU 在某仓积压、另一仓快断时，建议从哪个仓调多少到哪个仓。 口径见 `InventoryTransferSuggestionPolicy`；件数是基准单位，可撑天数为 null 表示没有出库、0 表示已断。
- `asOf` (`string (date-time)`): 计算时刻（UTC）；结果短时缓存
- `windowDays` (`int32`): 出库速度窗口（天）
- `sourceMinCoverDays` (`int32`): 调出仓可撑超过这么多天才算积压
- `sourceKeepDays` (`int32`): 调出仓调完仍须能撑的天数
- `targetMaxCoverDays` (`int32`): 调入仓撑不到这么多天才建议补货
- `targetCoverDays` (`int32`): 调入仓补到能撑的天数
- `total` (`int32`): 建议总条数（`rows` 只给最缺的前若干条）
- `rows` (`InventoryDashboardTransferResult.Row[]`): 建议，调入仓最缺的排前

#### `InventoryDashboardTransferResult.Row`
- `sku` (`string`): SKU 编码（仓库货号，带入新建调拨单时按调出仓货号找商品）
- `name` (`string`): 仓库侧品名，可空
- `fromLocationId` (`string (int64)`): 调出仓 id
- `fromLocationName` (`string`): 调出仓名
- `toLocationId` (`string (int64)`): 调入仓 id
- `toLocationName` (`string`): 调入仓名
- `qty` (`number`): 建议调拨量（整数）
- `fromAvailable` (`number`): 调出仓可用
- `fromDailyShipped` (`number`): 调出仓日均出库
- `fromCoverDays` (`number`): 调出仓调拨前可撑天数
- `fromCoverDaysAfter` (`number`): 调出仓调拨后可撑天数
- `toAvailable` (`number`): 调入仓可用
- `toIncoming` (`number`): 调入仓来货：在途 + 已确认还没发出的调拨
- `toDailyShipped` (`number`): 调入仓日均出库
- `toCoverDays` (`number`): 调入仓调拨前可撑天数（可用 + 来货）
- `toCoverDaysAfter` (`number`): 调入仓调拨后可撑天数

#### `InventoryDashboardTrendResult`
库存趋势、指标带环比与周转（概览页「库存」页签，随顶部时间范围变化）。 日期都是美国洛杉矶时区的日历日，与每日库存快照的快照日一一对应；时间范围也按这个时区解释。 过完的日子读快照，今天读此刻的概况。可用量按商户当前的可用口径公式求值，与概况同一个数。
- `asOf` (`string (date-time)`): 计算时刻（UTC）
- `timeZone` (`string`): 日期所在时区（IANA 名），固定 America/Los_Angeles
- `firstDay` (`string (date)`): 时间范围首日
- `lastDay` (`string (date)`): 时间范围末日（今天）
- `points` (`InventoryDashboardTrendResult.Point[]`): 每天一个点，按日期升序；没有快照的过完日子数值为 null
- `previous` (`InventoryDashboardTrendResult.Previous`): 上一段末尾（时间范围首日的前一天）的指标带数值，给环比用；那天没有快照为 null
- `current` (`InventoryDashboardTrendResult.Period`): 本段已过完的日子（不含今天）的周转与断货
- `prior` (`InventoryDashboardTrendResult.Period`): 紧挨着本段、同样天数的上一段的周转与断货

#### `InventoryDashboardTrendResult.Period`
一段日子的周转与断货，只用有快照的天。
- `from` (`string (date)`): 首日；本段没有过完的日子（时间范围只有今天）为 null
- `to` (`string (date)`): 末日；同上为 null
- `days` (`int32`): 天数
- `coveredDays` (`int32`): 其中有快照的天数
- `avgOnHand` (`number`): 平均日终在仓
- `avgDailyShipped` (`number`): 日均需求类出库
- `turnoverDays` (`number`): 周转天数 = 平均在仓 ÷ 日均出库；没有出库为 null
- `avgStockoutDays` (`number`): 动销 SKU 平均断货天数 = 每天断货的动销 SKU 数之和 ÷ 平均每天的动销 SKU 数；没有动销为 null

#### `InventoryDashboardTrendResult.Point`
- `date` (`string (date)`): 日期
- `onHand` (`number`): 日终在仓（今天为此刻）
- `available` (`number`): 日终可用（今天为此刻）
- `live` (`boolean`): 是不是今天此刻的值

#### `InventoryDashboardTrendResult.Previous`
上一段末尾那天的指标带数值。
- `date` (`string (date)`): 那一天
- `onHand` (`number`): 在仓
- `available` (`number`): 可用
- `inTransit` (`number`): 在途
- `blocked` (`number`): 冻结 + 残次
- `moving` (`int32`): 动销 SKU 数
- `movingInStock` (`int32`): 动销且可用 > 0 的 SKU 数
- `outOfStock` (`int32`): 动销且可用 ≤ 0 的 SKU 数
- `inventoryValue` (`number`): 库存货值；那天没记货值为 null
- `inventoryValueCurrency` (`string`): 货值币种；货值为 null 时为 null

#### `InventoryInTransitOrderResponse`
SKU 维度在途入库单明细响应（按入库单 × 仓库 × 计量单位展开，已由后端换算展示单位名）。
- `inboundOrderId` (`string`): 入库单主键 ID（雪花转 String 防精度丢失）
- `orderNo` (`string`): OMS 入库单号
- `externalCode` (`string`): 仓库侧入库单号（可空）
- `locationId` (`string`): OMS 仓库 ID（String）
- `locationName` (`string`): 仓库展示名
- `uomLabel` (`string`): 申报计量单位展示名（由 location_item.uom_options 解析，查不到时回落原 uomCode）
- `inTransitQty` (`number`): 在途量（按该申报单位原值，不同单位不相加）

#### `InventoryItemDetailResponse`
Item 维度库存详情响应（独立详情页）。 装配自 location_item 主数据 + 跨 location_item_inventory 行级聚合 + 各仓库分布展开。 前端 6 段 section 直接消费： Identity（`externalItemId / externalItemCode / name / sourceAppInstallationId`）；跨仓库总量（`*BaseQty` 字段）；UOM Conversion（`uomOptions` 透传 JSON）；各仓库分布（`#locations`，以 `location_ids` 为框架，缺失库存行填 0）；明细流水（独立 endpoint，本响应不含）；Sync metadata（`#lastSyncedAt` / `#lastSyncRunId` / `#externalUpdatedTime`）
- `locationItemId` (`string`): location_item.id（雪花），序列化为 String 防前端精度丢失
- `sourceAppInstallationId` (`string`): 来源插件安装实例 code，例 inst_item-wms_a1b2c3d4
- `pluginCode` (`string`): 来源插件码（按安装实例反查），例 item-wms；实例已不存在时为 null，前端回落展示实例 code
- `externalItemId` (`string`): 来源系统 item ID（外部主键），例 ITEM-10079941
- `externalItemCode` (`string`): 来源系统 item code（= warehouseSku 文本）
- `name` (`string`): 商品展示名
- `available` (`boolean`): 可用性二元值，由插件层按业务规则收敛而来
- `baseUomCode` (`string`): 基准 UOM 编码，例 EA1.0
- `baseUomName` (`string`): 基准 UOM 展示名，例 EA / Each
- `uomOptions` (`string`): 完整 UOM 选项 JSON，前端解析渲染 conversion table 与默认 UOM
- `onHandBaseQty` (`number`): 跨仓库总在仓量（base UOM）
- `availableBaseQty` (`number`): 跨仓库总可用量（base UOM）：按 merchant 可用口径规则求值（默认 = 在仓 − 仓库占用 − OMS 预占 − 残次 − 冻结），过占时为负
- `wmsReservedBaseQty` (`number`): 仓库侧物理占用（库存所在仓库系统已分配/拣货占用）
- `omsAllocatedBaseQty` (`number`): OMS 虚拟预占（OMS 选仓建出库单时占住，防超派）
- `damagedBaseQty` (`number`): 跨仓库总残次量（base UOM）
- `holdBaseQty` (`number`): 跨仓库总冻结量（base UOM）
- `inTransitBaseQty` (`number`): 跨仓库总预计入库在途量（base UOM）：开放入库单的 `Σ max(预计量 − 实收量, 0)`， 由入库单申报单位经 uom_options 折算而来。 货未到仓，故**不含在 `#onHandBaseQty` 里**，也不参与可用量求值； 是否计入可售由 merchant 可售口径的 IN_TRANSIT 加项决定（默认不计入）。
- `locations` (`InventoryItemDetailResponse.PerLocationInventory[]`): 各仓库分布数组。以 `location_item.location_ids` 为框架展开，缺失库存行的仓库填 0 （保证列表的 `locationCount` 与本数组长度一致）。
- `owners` (`InventoryItemDetailResponse.PerOwnerInventory[]`): 按货主分布数组（跨仓库汇总）。数据来自库存明细行——货主是仓库按行给的事实， 仓 × 品的余额表没有这一维。四个物理量直接折叠；可用量按货主实物口径求值 （平台预占、在途没有货主维度，按 0 代入）。平台预占 / 在途本身不在本段展示。 仓库没给货主、或货主未配映射的量汇总成一条 `ownerId` 为空的「未归属」行， 保证各行之和等于在仓总量。
- `lastSyncedAt` (`string (date-time)`): 跨仓库 max(lastSyncedAt)，用于展示库存最近聚合时间
- `lastSyncRunId` (`string (int64)`): location_item 主数据最近同步批次 ID（来自 location_item.lastSyncRunId）
- `externalUpdatedTime` (`string (date-time)`): 来源系统 updatedTime（来自 location_item.externalUpdatedTime）

#### `InventoryItemDetailResponse.PerLocationInventory`
- `locationItemId` (`string`): 本仓库存所对应的 OMS 仓库商品档案 ID。
- `externalItemId` (`string`): 仓库系统的商品档案号，用于定位该仓的在途入库和预警阈值。
- `locationId` (`string`): location.id（String 防精度）
- `locationName` (`string`): 仓库展示名
- `locationCode` (`string`): 仓库 code
- `baseUomCode` (`string`): 该仓库自己的 UOM（取自拥有此 location 的那条 location_item）。 SKU 级聚合下同一 SKU 可能由多个插件供货、各仓 UOM 不同（如 item-wms 仓为 EA1.0、 self-op 仓为 EA），故每个仓库行展示各自的单位，而非顶层单一 UOM。
- `baseUomName` (`string`): 该仓库的基准 UOM 展示名，例 EA / Each
- `uomOptions` (`string`): 该仓库 location_item 的完整 UOM 选项 JSON（前端解析出默认 UOM 做双单位展示）
- `onHandBaseQty` (`number`): 该仓在仓量（base UOM），缺失库存行时为 0
- `availableBaseQty` (`number`): 该仓可用量（base UOM）：按 merchant 可用口径规则求值（默认 = 在仓 − 仓库占用 − OMS 预占 − 残次 − 冻结），过占时为负
- `wmsReservedBaseQty` (`number`): 该仓仓库侧物理占用（base UOM）
- `omsAllocatedBaseQty` (`number`): 该仓 OMS 虚拟预占（base UOM）
- `damagedBaseQty` (`number`): 该仓残次量（base UOM）
- `holdBaseQty` (`number`): 该仓冻结量（base UOM）
- `inTransitBaseQty` (`number`): 该仓预计入库在途量（base UOM），不含在该仓 onHand 里
- `lastSyncedAt` (`string (date-time)`): 该仓库行的最近聚合时间，缺失库存行时为 null

#### `InventoryItemDetailResponse.PerOwnerInventory`
单个货主的分布：四个物理量 + 货主实物口径可用量（不含平台预占 / 在途）。
- `ownerId` (`string`): 货主 id（雪花，序列化为 String）；null = 未归属（仓库未给货主或货主未配映射）
- `ownerCode` (`string`): 货主编码，未归属时为 null
- `ownerName` (`string`): 货主名称，未归属时为 null
- `onHandBaseQty` (`number`): 该货主在仓总量（base UOM）
- `ownerPhysicalAvailableBaseQty` (`number`): 该货主实物口径可用量：同一套可用公式，平台预占和在途按 0 代入。 字段名带 ownerPhysical 前缀与列表接口的同口径字段对齐——两处都不叫 available， 免得被当成「还能接多少单」的完整可用（分仓按仓 × 商品记账，不按货主）。
- `wmsReservedBaseQty` (`number`): 该货主的仓库侧物理占用
- `damagedBaseQty` (`number`): 该货主的残次量
- `holdBaseQty` (`number`): 该货主的冻结量

#### `InventoryItemSummaryResponse`
- `locationItemId` (`string`): location_item.id（雪花），序列化为 String 防前端精度丢失
- `sourceAppInstallationId` (`string`): 来源插件安装实例 code，例 inst_item-wms_a1b2c3d4
- `externalItemId` (`string`): 来源系统 item ID（外部主键），例 ITEM-10079941
- `externalItemCode` (`string`): 来源系统 item code（= warehouseSku 文本）
- `name` (`string`): 商品展示名
- `available` (`boolean`): 业务可用性（来源插件推送），前端可结合数量判断展示
- `baseUomCode` (`string`): 基准 UOM 编码，例 EA1.0
- `baseUomName` (`string`): 基准 UOM 展示名，例 EA / Each
- `uomOptions` (`string`): 完整 UOM 选项 JSON 数组（透传 location_item.uom_options）。 前端解析 `isDefaultUom=true` 渲染默认 UOM Badge + 双 UOM 数量。
- `locationCount` (`int32`): 该 SKU 在多少个仓库可见（= location_ids.length）
- `onHandBaseQty` (`number`): 跨仓库总在仓量（base UOM）
- `availableBaseQty` (`number`): 跨仓库总可用量（base UOM）：按 merchant 可用口径规则求值（库存规则页可配， 默认 = 在仓 − 仓库占用 − OMS 预占 − 残次 − 冻结），过占时为负。 按货主筛选时为 null——可用按仓 × 商品记账，没有货主维度， 那种场景下的数在 `#ownerPhysicalAvailableBaseQty`。
- `ownerPhysicalAvailableBaseQty` (`number`): 货主实物口径可用量（base UOM）：**只在按货主筛选时有值**，不筛时为 null。 同一套可用公式套在该货主的四堆实物上（在仓 / 仓库占用 / 残次 / 冻结）， 平台预占与在途没有货主维度、按 0 代入。它回答的是「这个货主名下还有多少实物能动」， **不是**「还能接多少单」——分仓仍按仓 × 商品记账，不按货主。 没有和 `#availableBaseQty` 合成一个字段，是因为两者口径不同却都是「可用」： 合成一个的话，筛与不筛返回的报文形状完全一样，导出、AI 助手、插件这些消费者 分不出手里的数是哪一种，会把货主实物量当成真可用去承诺订单。
- `wmsReservedBaseQty` (`number`): 仓库侧物理占用（库存所在仓库系统已分配/拣货占用）
- `omsAllocatedBaseQty` (`number`): OMS 虚拟预占（OMS 选仓建出库单时占住，防超派）
- `damagedBaseQty` (`number`): 跨仓库总残次量（base UOM）
- `holdBaseQty` (`number`): 跨仓库总冻结量（base UOM）
- `inTransitBaseQty` (`number`): 跨仓库总在途量（base UOM）：在途 / 收货中入库单还没收的部分，货未到仓，不计入在仓量
- `lastSyncedAt` (`string (date-time)`): 跨仓库最近一次同步时间（取所有 location_item_inventory 行的 max）

#### `InventoryLedgerEntryView`
- `id` (`string`): 分录主键，雪花 ID 以 String 传输
- `documentId` (`string`): 所属库存单据 ID，雪花 ID 以 String 传输
- `locationId` (`string`): OMS 仓库 ID，雪花 ID 以 String 传输
- `locationName` (`string`): 仓库展示名，enrich 得到
- `externalItemId` (`string`): 来源系统 item ID（= warehouseSku），例 ITEM-10079941
- `bucket` (`string`): 余额桶：ON_HAND / WMS_RESERVED / OMS_ALLOCATED / DAMAGED / HOLD
- `qtyDelta` (`number`): 本桶变更量（base UOM，可正可负）；校正分录 = 目标绝对值 − 当前账面
- `reason` (`string`): 分录原因，如 RECEIPT / ISSUE / ALLOCATE / ORDER_CLAIMED / STOCKTAKE_CORRECTION
- `postedAt` (`string (date-time)`): 过账时间（UTC）
- `docType` (`string`): 单据类型，如 STOCKTAKE / INBOUND / OUTBOUND / ADJUSTMENT / INVENTORY_FLOW / ALLOCATION / RELEASE
- `docNo` (`string`): 业务单据号，来源单号或同步批次号
- `sourceType` (`string`): 单据来源：WMS_EXTERNAL 外部仓库服务推送 / OMS_INTERNAL OMS 自身业务
- `externalOrderNo` (`string`): 归因到的三方来源单号，如仓库出库单号；无单号分录为 null

#### `InventoryLineResponse`
- `id` (`string`): plugin_inventory.id（雪花），序列化为 String 防前端精度丢失
- `syncRunId` (`string`): 所属 sync_run_id（雪花，String），同批次同号
- `syncTime` (`string (date-time)`): 本行最近同步时间（来自 lastSyncedAt）
- `facilityName` (`string`): 仓库名（enrich 自 location.name，按 externalFacilityCode 反查）
- `externalFacilityCode` (`string`): 外部仓库 code（直接来自 plugin_inventory.externalFacilityCode）
- `facilityTimeZone` (`string`): 仓库时区（IANA 名，enrich 自 location.time_zone，与仓库名同一次反查）；入库日按它取仓库当地日期，未配为 null
- `externalItemCode` (`string`): SKU 文本（同 location_item.externalItemCode，所有行同值）
- `uomName` (`string`): 该行数量所用的 UOM 展示名
- `qty` (`number`): 行级数量（uomName 单位）
- `baseQty` (`number`): 行级数量（基本计量单位）。库存桶按本列累加，桶下钻对数时看这个而非 qty
- `status` (`string`): OPEN / ALLOCATED / PICKED / PACKED / LOADED / SHIPPED / HOLD 等
- `invType` (`string`): GOOD / DAMAGE / RETURN / QUARANTINE 等（来源 plugin_inventory.invType）
- `externalOrderNo` (`string`): 占着这行货的仓库单号（DN），占用类行才有值；是「仓库占用为什么是这个数」的答案所在
- `receivedAt` (`string (date-time)`): 入库时间（来自 receivedTime）
- `externalLineId` (`string`): 来源 line ID（plugin_inventory.externalLineId）
- `lpId` (`string`): License Plate ID（托盘/容器标识），例：LP-20260421-0001
- `lotNo` (`string`): 批次号，例：LOT-20241001
- `sn` (`string`): 序列号，例：SN-1234567890
- `expirationDate` (`string (date)`): 过期日期（仅对有效期管理品）
- `mfgDate` (`string (date)`): 生产日期（仅对管生产日期的商品）

#### `InventoryLowStockDefaultSaveRequest`
保存库存预警阈值商户默认档入参（三条线全量覆盖语义）。 三条线各自独立：缺省 = 该条线默认不监控，保存时会把库里的旧值清掉。阈值必须为正数， 正数校验由 DomainService 收口；位数按库列 `NUMERIC(20,6)` 在入口拦——整数位超了会在 落库时数值溢出报 500，小数位超了会被数据库四舍五入，存进去的和用户填的不是一个数。
- `availableLocationThreshold` (`number`): 可用预警仓级线的默认值：某货品在某个仓的可用口径值跌破它即告警。缺省 = 不监控
- `availableGlobalThreshold` (`number`): 可用预警全局线的默认值：某货品跨所有仓的可用口径合计跌破它即告警。缺省 = 不监控
- `sellableThreshold` (`number`): 可售预警的默认值：渠道可售量跌破它即告警。缺省 = 不监控
- `version` (`int32`): 乐观锁版本（首次保存可空；编辑既有配置时必传，与库内不一致则 409）

#### `InventoryLowStockItemSaveRequest`
保存库存预警阈值货品覆写入参。 档位决定这条覆写作用在哪：ITEM_GLOBAL 是该货品跨仓合计的线（仓库缺省）， ITEM_LOCATION 是该货品在指定仓的线（仓库必传）。阈值缺省表示这条覆写回落商户默认。
- `scope*` (`string`): 枚举: `MERCHANT_DEFAULT | ITEM_GLOBAL | ITEM_LOCATION`；档位：ITEM_GLOBAL 货品跨仓合计 / ITEM_LOCATION 货品在单仓（MERCHANT_DEFAULT 走独立端点）
- `externalItemId*` (`string`): 货品号，取值同库存页展示的那个编号
- `locationId` (`string (int64)`): 仓库 id，仅 ITEM_LOCATION 档需要
- `threshold` (`number`): 水位线，缺省 = 这条覆写回落商户默认。位数按库列 NUMERIC(20,6) 拦，超了会溢出或被四舍五入
- `version` (`int32`): 乐观锁版本（首次保存可空；编辑既有配置时必传，与库内不一致则 409）

#### `InventoryLowStockItemThresholdResponse`
单货品的库存预警阈值覆写响应：全局线一条 + 仓级线每仓一条。 只列实际存在的覆写行——没有覆写的维度不出现，按「回落商户默认」理解。
- `externalItemId` (`string`): 货品号
- `globalThreshold` (`number`): 全局线覆写值（该货品跨仓合计）；null = 没有全局覆写行，回落商户默认
- `globalVersion` (`int32`): 全局覆写行乐观锁版本；无行时为 null
- `locations` (`InventoryLowStockItemThresholdResponse.LocationThreshold[]`): 仓级线覆写行清单（没有覆写的仓不出现，回落商户默认）

#### `InventoryLowStockItemThresholdResponse.LocationThreshold`
仓级线覆写行清单（没有覆写的仓不出现，回落商户默认）
- `locationId` (`string (int64)`): 仓库 id
- `threshold` (`number`): 该仓的水位线
- `version` (`int32`): 该行乐观锁版本（保存时回传校验）

#### `InventoryLowStockThresholdResponse`
库存预警阈值商户默认档响应。
- `availableLocationThreshold` (`number`): 可用预警仓级线的默认值：某货品在某个仓的可用口径值跌破它即告警。null = 该条线默认不监控
- `availableGlobalThreshold` (`number`): 可用预警全局线的默认值：某货品跨所有仓的可用口径合计跌破它即告警。null = 该条线默认不监控
- `sellableThreshold` (`number`): 可售预警的默认值：渠道可售量跌破它即告警。渠道商品可在推送策略里单独覆写。null = 该条线默认不监控
- `customized` (`boolean`): 是否已有持久化配置行：false = 该商户从未保存过预警阈值
- `version` (`int32`): 乐观锁版本（保存时回传校验）；无持久化配置时为 null

#### `InventorySellableRuleResponse`
库存可售口径规则响应：merchant 默认行 + 全部渠道覆写行。
- `aperture` (`string`): 口径代码：SELLABLE 可售库存（渠道域：库存同步 / ATP 推送基数）
- `bucketTerms` (`BucketTerm[]`): merchant 默认行当前生效的公式明细行：元素 {bucket, sign}。底座三行（ON_HAND 加、WMS_RESERVED 减、OMS_ALLOCATED 减）固定，可选行 DAMAGED / HOLD（逐仓减项）与 DEMAND_RESERVED（跨仓汇总后的全局减项），均为减项、缺席即不再扣减
- `customized` (`boolean`): merchant 默认行是否已有持久化配置：false = 未保存过，默认公式生效中
- `version` (`int32`): merchant 默认行乐观锁版本（保存时回传校验）；无持久化配置时为 null
- `channelOverrides` (`InventorySellableRuleResponse.ChannelOverride[]`): 渠道覆写行清单（无覆写的渠道不出现，继承 merchant 默认）

#### `InventorySellableRuleResponse.ChannelOverride`
渠道覆写行清单（无覆写的渠道不出现，继承 merchant 默认）
- `channelInstallationCode` (`string`): 渠道 installation code
- `bucketTerms` (`BucketTerm[]`): 该渠道覆写的公式明细行
- `scopeLocationIds` (`string[]`): 仓库范围（字符串形式仓库 id）：null = 全部可售仓；非 null 时该渠道可售量仅统计范围内仓库，与仓库 sellable_enabled 开关取交集
- `version` (`int32`): 该覆写行的乐观锁版本（保存时回传校验）

#### `InventorySellableRuleSaveRequest`
保存库存可售口径规则入参（全量覆盖语义）。 提交 merchant 默认行（channelInstallationCode 缺省）或某渠道覆写行的完整公式明细行； 校验规则（底座三行固定 / 可选行仅 DAMAGED、HOLD、DEMAND_RESERVED 减项 / 同桶不重复） 由 DomainService 收口。
- `channelInstallationCode` (`string`): 渠道覆写维度：缺省 = 保存 merchant 默认行；非空 = 保存该渠道 installation code 的覆写行
- `bucketTerms*` (`BucketTerm[]`): 公式明细行（非空；元素 {bucket, sign}）
- `scopeLocationIds` (`string[]`): 仓库范围（字符串形式仓库 id）：缺省 = 全部可售仓；仅渠道覆写行允许携带， 空集与非法元素由 DomainService 拒绝
- `version` (`int32`): 乐观锁版本（首次保存可空；编辑既有配置时必传，与库内不一致则 409）

#### `LocationItemAvailabilityRequest`
按仓库 + 商品变体批量查可用量请求
- `locationId*` (`string (int64)`)
- `masterVariantIds*` (`string (int64)[]`): 商品变体 ID 列表（master_variant_id）

#### `LocationItemAvailabilityResponse`
按 (仓库, 商品变体) 批量查可用量响应。 每个入参 masterVariantId 对应一项，按入参顺序返回；变体在该仓库无 warehouseSku 映射、 或映射后查不到库存行时 `availableBaseQty` 为 null（前端按「未知，不提示」处理）。 可用量口径为 base UOM 的净可承诺量（在仓 − WMS 占用 − OMS 预占 − 残次 − 冻结）。
- `items` (`LocationItemAvailabilityResponse.Item[]`): 各 masterVariantId 的可用量

#### `LocationItemAvailabilityResponse.Item`
单个商品变体在选中仓库的可用量。
- `masterVariantId` (`string (int64)`): 商品变体 ID（master_variant_id）
- `availableBaseQty` (`number`): 可用量（base UOM）；未命中映射 / 无库存行时为 null

#### `LocationItemCandidateLookupRequest`
入库单、出库单选品时按编码精确查找（扫码回车、批量粘贴）。
- `locationId*` (`string (int64)`): 入库收货仓 / 出库发货仓
- `codes*` (`string[]`): 编码列表，最多 200 个；每个按 OMS 商品编码 / 条码、本仓货号 / 仓库商品条码完全相等（忽略大小写）匹配

#### `LocationItemCandidatePageResult`
入库单、出库单选品弹窗的一页候选。
- `list` (`LocationItemCandidateResult[]`): 候选；能选的在前，不能选的沉底
- `truncated` (`boolean`): 结果多于一页，提示继续输入缩小范围

#### `LocationItemCandidateResult`
入库单、出库单选品弹窗的一条候选：一个 OMS 商品（连同它在本仓配对的仓库商品）， 或本仓一个还没配对 OMS 商品的仓库商品。 入库、出库行以仓库商品为准下发（入库传档案号、出库传货号），单位是仓库档案单位，所以库存也按 仓库基础单位给，不换成 OMS 单位——换不了的情况（缺单位换算）在这里不会出现。
- `kind` (`string`): OMS_VARIANT = OMS 商品；WAREHOUSE_ITEM = 本仓未配对 OMS 商品的仓库商品
- `variant` (`LocationItemCandidateResult.Variant`): OMS 商品展示信息；仓库商品行为 null
- `warehouseItems` (`LocationItemCandidateResult.WarehouseItem[]`): OMS 商品行：它在本仓配对的仓库商品，按绑定先后，没配对为空列表； 仓库商品行：只有它自己一条
- `selectable` (`boolean`): 能不能加入单据
- `reason` (`string`): 不能选的原因：BUNDLE 组套 / NOT_IN_WAREHOUSE 本仓没有配对的仓库商品 / ITEM_NOT_SYNCED 配对了但仓库商品还没同步进 OMS / WAREHOUSE_INACTIVE 仓库已停用；能选为 null

#### `LocationItemCandidateResult.Variant`
OMS 商品展示信息。
- `id` (`string (int64)`): master_variant.id
- `productId` (`string (int64)`): 所属商品 id
- `sku` (`string`): 商品编码，例 IPH16P-128-BLK
- `productName` (`string`): 商品名
- `variantName` (`string`): 变体名（常是规格组合）
- `optionValues` (`string[]`): 规格取值，例 [Black, 128GB]
- `imageUrl` (`string`): 商品图，没有为 null
- `barcode` (`string`): 条码，没有为 null
- `inactive` (`boolean`): 已停用（变体或所属商品 INACTIVE）
- `bundle` (`boolean`): 组套：派单时拆成成分发仓库，仓库里没有这件货
- `tracking` (`VariantWarehouseTracking`): SKU 仓储属性里单据要用的几项（批次 / 效期 / 生产日期管理、发货采集序列号、最短可发货天数）

#### `LocationItemCandidateResult.WarehouseItem`
本仓的一个仓库商品。
- `warehouseSku` (`string`): 仓库货号，例 ITEM-100799
- `externalItemId` (`string`): 仓库商品档案号（入库下发用）；配对了但仓库商品还没同步进 OMS 时为 null
- `name` (`string`): 仓库商品名
- `imageUrl` (`string`): 仓库商品图，没有为 null
- `barcode` (`string`): 条码（依次取 barcode / UPC / EAN 第一个非空）
- `baseUomCode` (`string`): 仓库基础单位，库存按它计，例 EA
- `units` (`LocationItemUomOption[]`): 可选单位（仓库档案单位）
- `locationIds` (`string (int64)[]`): 这个仓库商品出现过的仓（就地配对到已有商品时每个仓都绑，与连接中心同口径）
- `selectable` (`boolean`): 能不能选：已同步且仓库没停用
- `reason` (`string`): 不能选的原因：ITEM_NOT_SYNCED / WAREHOUSE_INACTIVE；能选为 null
- `stockStatus` (`string`): OK 读到库存 / NOT_REPORTED 仓库还没上报过库存 / ITEM_NOT_SYNCED 仓库商品未同步
- `onHand` (`number`): 在仓量（仓库基础单位），非 OK 为 null
- `available` (`number`): 可用量（仓库基础单位，按商户可用口径），非 OK 为 null

#### `LocationItemInventoryResponse`
- `id` (`string (int64)`)
- `locationItemId` (`string`): location_item.id (snowflake, a String to prevent precision loss), used by the front end to navigate to the item detail page /inventory/{locationItemId}
- `locationId` (`string (int64)`)
- `locationName` (`string`): location.name
- `locationExternalCode` (`string`): location.external_code (for example FAC68), the warehouse identifier plugins hold. Plugins never see the OMS snowflake locationId, so a cross-location page needs this to tell which warehouse a row belongs to.
- `externalItemId` (`string`): Location item ID (for example ITEM-10079941); after enrichment it is the key the front end uses to look up uom_options
- `warehouseSku` (`string`): Warehouse SKU text (for example DSPM-NL21-WOODDK), enriched from location_item.external_item_code
- `itemName` (`string`): Location item display name, enriched from location_item.name
- `baseUomCode` (`string`): Base UOM code (for example EA), enriched from location_item.base_uom_code
- `baseUomName` (`string`): Base UOM display name (for example EA / Each), enriched from location_item.base_uom_name
- `uomOptions` (`string`): Complete UOM options JSON of this location_item, enriched from location_item.uom_options. Structure: [{uomCode, name, baseQty, isBaseUom, isDefaultUom}, ...]. The front end uses it for the conversion table on the detail page and to detect archived UOMs.
- `onHandBaseQty` (`number`): Total on-hand quantity (base unit) = physical available component + wmsReservedBaseQty + omsAllocatedBaseQty + damagedBaseQty + holdBaseQty
- `availableBaseQty` (`number`): Available quantity (base unit), negative when over-reserved. How it is computed depends on the endpoint: app-api (the inventory list and the location inventory tab) evaluates it against the merchant availability rule, which is configurable on the inventory rules page; the open-api reconciliation endpoint returns the raw materialized column (the physical fact: on hand − warehouse reserved − OMS allocated − damaged − hold), which keeps it consistent with the five component buckets in the same response and free from drift as the merchant rule changes
- `wmsReservedBaseQty` (`number`): Physical reservation on the warehouse side (allocated or picked in the warehouse system holding the stock)
- `omsAllocatedBaseQty` (`number`): Virtual OMS allocation (held when OMS sources a location and creates an outbound order, to prevent over-dispatch)
- `damagedBaseQty` (`number`): Damaged quantity (base unit)
- `holdBaseQty` (`number`): Held quantity (base unit)
- `inTransitBaseQty` (`number`): Expected inbound in transit (base unit): the sum of max(planned − received, 0) over open inbound receipts. The goods have not arrived, so it is outside on hand and outside the available formula — the reconciliation identity onHand = available + wmsReserved + omsAllocated + damaged + hold still holds without it. Callers compare it against the warehouse system's own open-receipt figure on a separate axis.
- `lastSyncedAt` (`string (date-time)`): Time this row was last refreshed by aggregation

#### `LocationItemLookupRequest`
Looks up warehouse items by their external item IDs.
- `externalItemIds*` (`string[]`): Up to 200 item IDs from the warehouse system, such as ITEM-10079941. Split larger lookups into batches.

#### `LocationItemLookupResult`
按编码精确查找的结果（扫码、批量粘贴）。
- `code` (`string`): 使用者输入的编码
- `candidates` (`LocationItemCandidateResult[]`): 命中的候选，可能是多个（由使用者挑）或空（没找到）

#### `LocationItemSearchResponse`
Location item picker 搜索响应（前端 variant-locations-sheet 选 item 时用）。 V49 起：替代 WmsItemSearchResponse，数据源换 location_item，去掉 customerId 字段（D4）。
- `id` (`string`): location_item.id（雪花），序列化为 String 防前端精度丢失；库存详情页路由锚点
- `externalItemId` (`string`): Location item ID（外部主键）
- `externalItemCode` (`string`): Location item code（= warehouseSku 文本）
- `name` (`string`): 商品展示名
- `status` (`string`): 状态
- `baseUomCode` (`string`): 基准 UOM 编码（Code）
- `baseUomName` (`string`): 基准 UOM 展示名
- `uomOptions` (`LocationItemSearchResponse.UomOption[]`): 可选 UOM 列表（picker 选 UOM 用）
- `eanCode` (`string`): EAN 条码
- `upcCode` (`string`): UPC 条码

#### `LocationItemSearchResponse.UomOption`
可选 UOM 列表（picker 选 UOM 用）
- `uomCode` (`string`): UOM 编码，例 EA1.0
- `name` (`string`): UOM 展示名，例 EA / Each
- `baseQty` (`number`): 1 个该 UOM 折合多少个基准 UOM
- `isBaseUom` (`boolean`): 是否基准 UOM
- `isDefaultUom` (`boolean`): 是否默认 UOM

#### `LocationItemStockRequest`
按仓库货号批量取本仓库存（入库单、出库单明细行显示在仓、可用量）。
- `locationId*` (`string (int64)`): 入库收货仓 / 出库发货仓
- `warehouseSkus*` (`string[]`): 仓库货号，最多 200 个，完全相等匹配

#### `LocationItemUomOption`
location_item 跨上下文 UOM 选项视图。 由 `LocationItemQueryApi` 返回，供跨上下文调用方读取仓库 item 的 UOM 选项。 字段集与 `inventory.api.command.LocationItemImportUomOption` 相同（写入与读出结构一致）， 但分作两个 record 以避免读写概念混用 / 让两个方向各自演进。
- `uomCode` (`string`)
- `name` (`string`)
- `baseQty` (`number`)
- `isBaseUom` (`boolean`)
- `isDefaultUom` (`boolean`)

#### `ResolveInventoryCostRequest`
- `sourceKey*` (`string`)
- `expectedVersion*` (`int32`)
- `unitCost*` (`number`): 范围: >= 0
- `reason*` (`string`): 长度: [0, 500]

#### `VariantWarehouseTracking`
SKU 仓储属性里单据要用的几项（跨上下文只读）；每项 null 表示商品上没设置。入库、出库据此给默认值和提示，不拦截。
- `lotTracking` (`boolean`): 批次管理：收货要录批次号
- `expiryTracking` (`boolean`): 效期管理：收货要录过期日期
- `mfgDateTracking` (`boolean`): 生产日期管理：收货要录生产日期
- `serialOnShipping` (`boolean`): 发货采集序列号（出库单「是否扫序列号」的默认值）
- `shipAllowDays` (`int32`): 最短可发货天数（出库单效期要求的默认值 = 下单日 + 这个天数）
