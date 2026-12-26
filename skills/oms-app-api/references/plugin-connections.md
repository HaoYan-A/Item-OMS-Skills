# 连接中心与插件安装

> 涵盖：渠道/仓储/承运商连接中心、插件安装实例、应用市场目录、插件 Skill、当前能力矩阵、插件错误码目录与图标。共 **36** 个端点、**39** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **Connection 连接中心**（23）
  - `GET /app-api/v1/connections/authorization-problem-count` — 当前商户的授权异常连接数（仅系统确认的授权问题，不含主动停用与已断开的连接）
  - `GET /app-api/v1/connections/carrier-accounts` — 承运商账号连接列表（含就绪度与接入未完成的连接，一次全量，不分页）
  - `GET /app-api/v1/connections/carrier-accounts/{installationCode}` — 承运商账号连接详情（四项就绪度 + 未归运输档位的服务明细）
  - `PATCH /app-api/v1/connections/carrier-accounts/{installationCode}/activation` — 开启 / 停用承运商账号连接（清单最后一项的总闸）
  - `GET /app-api/v1/connections/channels` — 销售渠道连接列表（含就绪度与未完成连接，一次全量，不分页；默认不含已断开的渠道）
  - `GET /app-api/v1/connections/channels/{channelId}` — 销售渠道连接详情（OMS 侧就绪度清单项 + 渠道概要，不调插件，秒开首屏）
  - `GET /app-api/v1/connections/channels/{channelId}/failed-writeback-orders` — 销售渠道发货回传失败清单（SO 口径分页，与三桶统计 failed 同源，供 ⑦ 抽屉）
  - `GET /app-api/v1/connections/channels/{channelId}/fulfillment-sync-stats` — 销售渠道发货回传三桶统计（成功/失败/未回传，供 ⑦ 发货同步回传抽屉）
  - `GET /app-api/v1/connections/channels/{channelId}/sync-items` — 销售渠道连接的实时同步态（订单/库存同步项 + 商品同步区块态，实时查插件，异步补）
  - `GET /app-api/v1/connections/channels/{channelId}/unclaimed-delivery-services` — 销售渠道待认领配送服务原文清单（近期订单出现过、尚无渠道映射，供配送服务映射抽屉）
  - `GET /app-api/v1/connections/channels/{channelId}/uom-held-counts` — 商品映射工作台行级挂起履约单计数（渠道 × 当页变体，缺换算归因）
  - `GET /app-api/v1/connections/forwarders` — 货代连接列表（含接入未完成的连接与绑定的货代客户，一次全量，不分页）
  - `GET /app-api/v1/connections/installations/{installationCode}/uninstall-impact` — 卸载连接的影响范围（名下将断开的仓库，以及各仓未完结的出库单 / 入库单数；只提示不拦截）
  - `GET /app-api/v1/connections/warehouses` — 仓库连接列表（含就绪度与接入未完成的连接，一次全量，不分页）
  - `GET /app-api/v1/connections/warehouses/{installationCode}` — 仓库连接详情（OMS 侧就绪度清单项 + 这条连接带来的仓库清单，不调插件，秒开首屏）
  - `PATCH /app-api/v1/connections/warehouses/{installationCode}/activation` — 开启 / 停用仓库连接（清单最后一项的总闸）
  - `GET /app-api/v1/connections/warehouses/{installationCode}/sync` — 列出仓库连接的同步资源（融合定义 + 当前值 + 状态；按插件声明动态）
  - `GET /app-api/v1/connections/warehouses/{installationCode}/sync-items` — 仓库连接进不了首屏的清单项（同步四项实时查插件 + 商品映射要扫全量货号，异步补；附本次查插件是否降级）
  - `PUT /app-api/v1/connections/warehouses/{installationCode}/sync/{resourceType}` — 写仓库连接某同步资源的开关 / 周期 / 专属字段
  - `POST /app-api/v1/connections/warehouses/{installationCode}/sync/{resourceType}/reset-full` — 重置仓库连接某资源的全量游标（下一轮从头拉）
  - `POST /app-api/v1/connections/warehouses/{installationCode}/sync/{resourceType}/run-now` — 立即执行仓库连接某资源的同步
  - `GET /app-api/v1/connections/warehouses/{installationCode}/sync/{resourceType}/runs` — 查仓库连接某资源最近若干次同步的汇总行
  - `GET /app-api/v1/connections/warehouses/{installationCode}/sync/{resourceType}/runs/{runId}/items` — 查仓库连接某次同步的逐条明细
- **Me Capabilities**（1）
  - `GET /app-api/me/capabilities` — 拉取当前商户的能力矩阵（installation × capability）
- **Plugin Error Catalog 插件错误码翻译**（1）
  - `GET /app-api/plugin-error-catalog` — 拉取全量错误码翻译目录
- **Plugin Icon 插件图标**（1）
  - `GET /app-api/plugins/{pluginCode}/icon` — 获取插件图标（OMS 内化存储）
- **Plugin Installation 插件安装**（6）
  - `GET /app-api/plugins/installations` — 列出当前商户的全部插件安装
  - `POST /app-api/plugins/installations` — 安装插件
  - `GET /app-api/plugins/installations/{code}` — 查看自己 merchant 下某安装实例
  - `DELETE /app-api/plugins/installations/{code}` — 卸载安装实例
  - `PATCH /app-api/plugins/installations/{code}/name` — 重命名安装实例
  - `POST /app-api/plugins/installations/{code}/setup-url` — 重新生成安装配置 URL（含 setupToken）
- **Plugin Marketplace 插件目录**（1）
  - `GET /app-api/plugins/marketplace` — 列出 marketplace 中可安装的插件
- **Plugin Skill 商户端**（3）
  - `GET /app-api/plugins/{pluginCode}/skills/{skillName}.zip` — 下载单个 Skill ZIP
  - `GET /app-api/skills` — 列当前租户/商户可见的全部 Skill 元信息
  - `GET /app-api/skills/bundle.zip` — 聚合打包所有可见 Skill

## 接口详情

### Connection 连接中心

#### `GET /app-api/v1/connections/authorization-problem-count` — 当前商户的授权异常连接数（仅系统确认的授权问题，不含主动停用与已断开的连接）
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/v1/connections/carrier-accounts` — 承运商账号连接列表（含就绪度与接入未完成的连接，一次全量，不分页）
- **Response** (`RespData.data`): `CarrierAccountCardResult[]`

#### `GET /app-api/v1/connections/carrier-accounts/{installationCode}` — 承运商账号连接详情（四项就绪度 + 未归运输档位的服务明细）
- **Path 参数**: `installationCode*` (`string`)
- **Response** (`RespData.data`): `CarrierAccountDetailResult`

#### `PATCH /app-api/v1/connections/carrier-accounts/{installationCode}/activation` — 开启 / 停用承运商账号连接（清单最后一项的总闸）
- **Path 参数**: `installationCode*` (`string`)
- **Body** (`application/json`, 必填): `CarrierAccountActivationRequest`
- **Response** (`RespData.data`): `null`（无业务载荷）

#### `GET /app-api/v1/connections/channels` — 销售渠道连接列表（含就绪度与未完成连接，一次全量，不分页；默认不含已断开的渠道）
- **Query 参数**: `includeDetached` (`boolean`)
- **Response** (`RespData.data`): `ConnectionListResult`

#### `GET /app-api/v1/connections/channels/{channelId}` — 销售渠道连接详情（OMS 侧就绪度清单项 + 渠道概要，不调插件，秒开首屏）
- **Path 参数**: `channelId*` (`string (int64)`)
- **Response** (`RespData.data`): `ConnectionDetailResult`

#### `GET /app-api/v1/connections/channels/{channelId}/failed-writeback-orders` — 销售渠道发货回传失败清单（SO 口径分页，与三桶统计 failed 同源，供 ⑦ 抽屉）
- **Path 参数**: `channelId*` (`string (int64)`)
- **Query 参数**: `pageNo*` (`int32`, 范围: >= 1，页码，从 1 开始)；`pageSize*` (`int32`, 范围: [1, 100]，每页条数，最大值为 100)
- **Response** (`RespData.data`): `RespPage<FailedWritebackOrderResult>`

#### `GET /app-api/v1/connections/channels/{channelId}/fulfillment-sync-stats` — 销售渠道发货回传三桶统计（成功/失败/未回传，供 ⑦ 发货同步回传抽屉）
- **Path 参数**: `channelId*` (`string (int64)`)
- **Response** (`RespData.data`): `FulfillmentSyncStatsResult`

#### `GET /app-api/v1/connections/channels/{channelId}/sync-items` — 销售渠道连接的实时同步态（订单/库存同步项 + 商品同步区块态，实时查插件，异步补）
- **Path 参数**: `channelId*` (`string (int64)`)
- **Response** (`RespData.data`): `ChannelSyncItemsResult`

#### `GET /app-api/v1/connections/channels/{channelId}/unclaimed-delivery-services` — 销售渠道待认领配送服务原文清单（近期订单出现过、尚无渠道映射，供配送服务映射抽屉）
- **Path 参数**: `channelId*` (`string (int64)`)
- **Response** (`RespData.data`): `UnclaimedDeliveryServiceResult[]`

#### `GET /app-api/v1/connections/channels/{channelId}/uom-held-counts` — 商品映射工作台行级挂起履约单计数（渠道 × 当页变体，缺换算归因）
- **Path 参数**: `channelId*` (`string (int64)`)
- **Query 参数**: `variantIds*` (`string (int64)[]`, repeat-key)
- **Response** (`RespData.data`): `UomHeldCountResult[]`

#### `GET /app-api/v1/connections/forwarders` — 货代连接列表（含接入未完成的连接与绑定的货代客户，一次全量，不分页）
- **Response** (`RespData.data`): `ForwarderConnectionCardResult[]`

#### `GET /app-api/v1/connections/installations/{installationCode}/uninstall-impact` — 卸载连接的影响范围（名下将断开的仓库，以及各仓未完结的出库单 / 入库单数；只提示不拦截）
- **Path 参数**: `installationCode*` (`string`)
- **Response** (`RespData.data`): `UninstallImpactResult`

#### `GET /app-api/v1/connections/warehouses` — 仓库连接列表（含就绪度与接入未完成的连接，一次全量，不分页）
- **Response** (`RespData.data`): `WarehouseConnectionCardResult[]`

#### `GET /app-api/v1/connections/warehouses/{installationCode}` — 仓库连接详情（OMS 侧就绪度清单项 + 这条连接带来的仓库清单，不调插件，秒开首屏）
- **Path 参数**: `installationCode*` (`string`)
- **Response** (`RespData.data`): `WarehouseConnectionDetailResult`

#### `PATCH /app-api/v1/connections/warehouses/{installationCode}/activation` — 开启 / 停用仓库连接（清单最后一项的总闸）
- **Path 参数**: `installationCode*` (`string`)
- **Body** (`application/json`, 必填): `WarehouseActivationRequest`
- **Response** (`RespData.data`): `null`（无业务载荷）

#### `GET /app-api/v1/connections/warehouses/{installationCode}/sync` — 列出仓库连接的同步资源（融合定义 + 当前值 + 状态；按插件声明动态）
- **Path 参数**: `installationCode*` (`string`)
- **Response** (`RespData.data`): `WarehouseSyncResourceResponse[]`

#### `GET /app-api/v1/connections/warehouses/{installationCode}/sync-items` — 仓库连接进不了首屏的清单项（同步四项实时查插件 + 商品映射要扫全量货号，异步补；附本次查插件是否降级）
- **Path 参数**: `installationCode*` (`string`)
- **Response** (`RespData.data`): `WarehouseSyncItemsResult`

#### `PUT /app-api/v1/connections/warehouses/{installationCode}/sync/{resourceType}` — 写仓库连接某同步资源的开关 / 周期 / 专属字段
- **Path 参数**: `installationCode*` (`string`)；`resourceType*` (`string`)
- **Body** (`application/json`, 必填): `WarehouseSyncSettingUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/connections/warehouses/{installationCode}/sync/{resourceType}/reset-full` — 重置仓库连接某资源的全量游标（下一轮从头拉）
- **Path 参数**: `installationCode*` (`string`)；`resourceType*` (`string`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/v1/connections/warehouses/{installationCode}/sync/{resourceType}/run-now` — 立即执行仓库连接某资源的同步
- **Path 参数**: `installationCode*` (`string`)；`resourceType*` (`string`)
- **Response** (`RespData.data`): `WarehouseSyncRunNowResponse`

#### `GET /app-api/v1/connections/warehouses/{installationCode}/sync/{resourceType}/runs` — 查仓库连接某资源最近若干次同步的汇总行
- **Path 参数**: `installationCode*` (`string`)；`resourceType*` (`string`)
- **Query 参数**: `limit` (`int32`, 默认: `20`，范围: [1, 100])
- **Response** (`RespData.data`): `WarehouseSyncRunResponse[]`

#### `GET /app-api/v1/connections/warehouses/{installationCode}/sync/{resourceType}/runs/{runId}/items` — 查仓库连接某次同步的逐条明细
- **Path 参数**:
  - `installationCode*` (`string`)
  - `resourceType*` (`string`)
  - `runId*` (`string`)
- **Query 参数**: `limit` (`int32`, 默认: `50`，范围: [1, 500])
- **Response** (`RespData.data`): `WarehouseSyncRunItemResponse[]`

### Me Capabilities

#### `GET /app-api/me/capabilities` — 拉取当前商户的能力矩阵（installation × capability）
- **Response** (`RespData.data`): `MeCapabilitiesResponse`

### Plugin Error Catalog 插件错误码翻译

#### `GET /app-api/plugin-error-catalog` — 拉取全量错误码翻译目录
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `map<string, ErrorEntry>`

### Plugin Icon 插件图标

#### `GET /app-api/plugins/{pluginCode}/icon` — 获取插件图标（OMS 内化存储）
- **请求说明**: 公开端点（免 `Authorization` / `x-tenant-id` / `x-merchant-id`）；支持 `ETag` 与 `If-None-Match`（按原值含双引号精确匹配），命中返回 `HTTP 304 Not Modified`（空体），图标不存在返回 `HTTP 404`（空体，非 `RespData`）；响应带 `Cache-Control: no-cache, must-revalidate`
- **Path 参数**: `pluginCode*` (`string`, 格式: `^[a-z][a-z0-9-]{1,31}$`)
- **额外 Header**: `If-None-Match` (`string`)
- **Response**: 图片二进制流（非 `RespData` 信封）

### Plugin Installation 插件安装

#### `GET /app-api/plugins/installations` — 列出当前商户的全部插件安装
- **Response** (`RespData.data`): `PluginInstallationResponse[]`

#### `POST /app-api/plugins/installations` — 安装插件
- **Body** (`application/json`, 必填): `PluginInstallRequest`
- **Response** (`RespData.data`): `PluginInstallationCreatedResponse`

#### `GET /app-api/plugins/installations/{code}` — 查看自己 merchant 下某安装实例
- **Path 参数**: `code*` (`string`, 格式: `^inst_[a-z][a-z0-9-]{1,31}_[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `PluginInstallationResponse`

#### `DELETE /app-api/plugins/installations/{code}` — 卸载安装实例
- **Path 参数**: `code*` (`string`, 格式: `^inst_[a-z][a-z0-9-]{1,31}_[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `boolean`

#### `PATCH /app-api/plugins/installations/{code}/name` — 重命名安装实例
- **Path 参数**: `code*` (`string`, 格式: `^inst_[a-z][a-z0-9-]{1,31}_[a-z0-9]{8}$`)
- **Body** (`application/json`, 必填): `PluginInstallationRenameRequest`
- **Response** (`RespData.data`): `PluginInstallationResponse`

#### `POST /app-api/plugins/installations/{code}/setup-url` — 重新生成安装配置 URL（含 setupToken）
- **Path 参数**: `code*` (`string`, 格式: `^inst_[a-z][a-z0-9-]{1,31}_[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `string`

### Plugin Marketplace 插件目录

#### `GET /app-api/plugins/marketplace` — 列出 marketplace 中可安装的插件
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `PluginMarketplaceItemResponse[]`

### Plugin Skill 商户端

#### `GET /app-api/plugins/{pluginCode}/skills/{skillName}.zip` — 下载单个 Skill ZIP
- **请求说明**: 支持 `ETag` 与 `If-None-Match`（按原值含双引号精确匹配），命中返回 `HTTP 304 Not Modified`（空体），不存在或无权访问返回 `HTTP 404`（空体，非 `RespData`）；响应带 `Cache-Control: no-cache, must-revalidate`
- **Path 参数**: `pluginCode*` (`string`, 格式: `^[a-z][a-z0-9-]{1,63}$`)；`skillName*` (`string`, 格式: `^[a-z0-9][a-z0-9-]{0,63}$`)
- **额外 Header**: `If-None-Match` (`string`)
- **Response**: ZIP 压缩包二进制流（非 `RespData` 信封）

#### `GET /app-api/skills` — 列当前租户/商户可见的全部 Skill 元信息
- **Response** (`RespData.data`): `PluginSkillSummaryResponse[]`

#### `GET /app-api/skills/bundle.zip` — 聚合打包所有可见 Skill
- **请求说明**: 支持 `ETag` 与 `If-None-Match`（按原值含双引号精确匹配），命中返回 `HTTP 304 Not Modified`（空体），无可见 Skill 返回 `HTTP 404`（空体，非 `RespData`）；响应带 `Cache-Control: no-cache, must-revalidate`
- **额外 Header**: `If-None-Match` (`string`)
- **Response**: ZIP 压缩包二进制流（非 `RespData` 信封）

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `CarrierAccountActivationRequest`
开启 / 停用承运商账号连接的请求。 只有一位布尔，必填——这是清单最后一项的总闸，语义不容缺省。
- `activated*` (`boolean`): true 开启，false 停用

#### `CarrierAccountCardResult`
承运商账号卡片（承运商账号分区一行 = 一条物流插件安装实例）。 与销售渠道卡片的差别在身份：渠道卡挂在 `sales_channel` 这个实体上， 承运商账号没有对应实体，连接本身就是身份，所以主键位是 installationCode。
- `installationCode` (`string`): 安装实例对外编码，卡片身份 + 同步/卸载的入参
- `pluginCode` (`string`): 所属插件代码（前端自拼 /plugins/{pluginCode}/icon 取图标）
- `displayName` (`string`): 商户给这条连接起的名字
- `installationStatus` (`string`): 安装实例状态（PENDING_SETUP / INSTALLED），卸载确认框按此选文案
- `activated` (`boolean`): 连接启用总闸。关着时不拿这条连接去询价、买面单，已买的面单仍可作废、 在途包裹仍继续追轨迹、目录仍照常同步
- `accounts` (`int32`): 该连接下的发货账户数
- `services` (`int32`): 该连接下的运输服务数
- `readyCount` (`int32`): 就绪度环分子（READY 项数）
- `applicableCount` (`int32`): 就绪度环分母（READY + MISSING 项数；不适用与中性项不计）
- `items` (`ReadinessItemResult[]`): 清单项明细，按接入流程顺序

#### `CarrierAccountDetailResult`
承运商账号连接详情。 卡片字段原样带上，再加一份「这条连接带来了哪几家承运商」——卡片上的数字只说了 拉到多少东西，商户还想知道都是谁。接一条 Shippo 可能一口气带来 UPS、FedEx、USPS 好几家。 **不含发货账户明细，也不含运输服务明细**：前者在承运商详情页里， 后者在归档位工作台里。同一批数据在两个页面各列一遍，改一边必忘另一边。
- `card` (`CarrierAccountCardResult`): 卡片字段（含三项清单与环）
- `carriers` (`ConnectionCarrierResult[]`): 这条连接带来的承运商，按编码排序

#### `ChannelSyncItemsResult`
连接详情第二接口结果（实时查插件的同步态：订单 / 商品 / 库存同步三个清单项）。 与主接口拆开异步加载：这三项都依赖一次 `sync.settings.query.v1` 实时插件 调用，插件慢 / 挂时前端就地降级为「无法获取 + 重试」，不牵连详情主接口首屏。
- `orderSync` (`ReadinessItemResult`): 订单同步清单项（ORDER_SYNC，判色 = 不适用/中性/就绪/缺失）
- `inventorySync` (`ReadinessItemResult`): 库存同步清单项（INVENTORY_SYNC，同判色口径）
- `productSync` (`ReadinessItemResult`): 商品同步清单项（PRODUCT_SYNC，可选项——已声明但未开启定时时为中性而非缺失）

#### `ConnectionCardResult`
连接卡片（销售渠道分区一行 = 一个 sales_channel，含自定义 / EDI 渠道）。
- `channelId` (`string (int64)`): 渠道主键
- `name` (`string`): 渠道名
- `code` (`string`): 渠道编码
- `status` (`string`): 用户控制状态（ACTIVE / INACTIVE / MAINTENANCE）
- `sourceStatus` (`string`): 系统控制状态（ACTIVE / DETACHED，DETACHED 时卡片头部亮「连接已断开」）
- `pluginCode` (`string`): 所属插件代码（前端自拼 /plugins/{pluginCode}/icon 取图标），自定义渠道为 null
- `installationCode` (`string`): 安装实例对外编码（卡片操作菜单发起卸载用），自定义渠道为 null
- `installationStatus` (`string`): 安装实例状态（PENDING_SETUP / INSTALLED，卸载确认框按此选文案），自定义渠道为 null
- `displayName` (`string`): 插件安装实例展示名，自定义渠道为 null
- `externalDomain` (`string`): 外部店铺域名（卡片副标），可为 null
- `inactiveSource` (`string`): 停用来源（MANUAL / SYSTEM），渠道可用时为 null； SYSTEM 时卡片把停用展示成「连接不可用」而非普通停用
- `inactiveReason` (`string`): 不可用原因码，可为 null
- `inactiveDetail` (`string`): 上游错误原文摘要，可为 null
- `readyCount` (`int32`): 就绪度环分子（READY 项数）
- `applicableCount` (`int32`): 就绪度环分母（READY + MISSING 项数；不适用与中性项不计）
- `items` (`ReadinessItemResult[]`): 清单项明细，按接入流程顺序

#### `ConnectionCarrierResult`
连接详情里列出的一家承运商。 中英文名都给，前端按当前语言挑；带上 carrierId 让这一行能点进承运商详情。
- `carrierId` (`string (int64)`): 承运商 ID
- `code` (`string`): 承运商编码，如 UPS
- `nameZh` (`string`): 中文名
- `nameEn` (`string`): 英文名
- `accounts` (`int32`): 这条连接下归属这家的发货账户数
- `services` (`int32`): 这条连接下归属这家的运输服务数

#### `ConnectionDetailResult`
连接详情主接口结果（一条销售渠道连接的概要 + OMS 侧就绪度清单项）。 拆两段加载：本结果只含 OMS 侧即时可判的清单项（授权 / 商品映射 / 履约规则 / 承运商 / 发货同步 / 激活），秒开首屏；订单同步 / 库存同步两项要实时查插件，走第二接口 `/channels/{id}/sync-items` 异步补，插件慢 / 挂不拖累详情页首屏。
- `channelId` (`string (int64)`): 渠道主键
- `name` (`string`): 渠道名
- `code` (`string`): 渠道编码
- `status` (`string`): 用户控制状态（ACTIVE / INACTIVE / MAINTENANCE）
- `sourceStatus` (`string`): 系统控制状态（ACTIVE / DETACHED）
- `providerAppInstallationId` (`string (int64)`): 绑定的插件安装实例 ID，手工 / EDI 渠道为 null（授权抽屉用）
- `installationCode` (`string`): 安装实例对外编码，无安装实例为 null
- `pluginCode` (`string`): 所属插件代码（拼图标 URL），自定义渠道为 null
- `displayName` (`string`): 插件安装实例展示名，自定义渠道为 null
- `installationStatus` (`string`): 安装实例状态（PENDING_SETUP / INSTALLED / UNINSTALLED），无为 null
- `externalDomain` (`string`): 外部店铺域名，可空
- `inactiveSource` (`string`): 停用来源（MANUAL / SYSTEM），渠道可用时为 null； SYSTEM 时前端禁用「启用」开关并给出重新授权入口
- `inactiveReason` (`string`): 不可用原因码，可空
- `inactiveDetail` (`string`): 上游错误原文摘要，可空
- `readyCount` (`int32`): 就绪度环分子（READY 项数，仅本结果含的 OMS 侧项）
- `applicableCount` (`int32`): 就绪度环分母（READY + MISSING；不适用与中性项不计）
- `items` (`ReadinessItemResult[]`): OMS 侧清单项明细，按枚举声明序

#### `ConnectionListResult`
销售渠道连接列表：已建出渠道的连接卡 + 尚未建出渠道的未完成连接。 汇总数（连接数 / 需关注数）由前端从全量数据自算，不在此重复返回。
- `channels` (`ConnectionCardResult[]`): 渠道连接卡（含就绪度）
- `pendingInstallations` (`PendingConnectionResult[]`): 未完成的连接（安装实例存在但无渠道），前端混排在网格最前

#### `ConnectionLocationResult`
连接详情里列出的一个仓库。 带上 locationId 让这一行能点进仓库详情；externalCode 是仓库那边的编码， 商户对着 WMS 核对时找的是这个而不是 OMS 主键。 带上开关的当前值：详情页的「仓库开关」一项就在抽屉里一仓一行直接改， 不必再为读当前值单独去查一遍仓库列表。
- `locationId` (`string (int64)`): 仓库主键
- `name` (`string`): 仓库名
- `code` (`string`): OMS 仓库编码
- `externalCode` (`string`): 外部仓库编码（WMS 那边的 facility code）
- `status` (`string`): 来源系统推来的可用状态，取值为小写的 active / inactive / maintenance
- `fulfillableEnabled` (`boolean`): 可履约：开着才进寻仓候选、才允许建出库单。就绪度只看这一个
- `sellableEnabled` (`boolean`): 可售：该仓库存计入对外渠道的净可售汇总
- `receivableEnabled` (`boolean`): 可收货：可作为采购单 / 收货单的目的仓
- `returnableEnabled` (`boolean`): 可收退货：可作为退货收货仓
- `inventoryTracked` (`boolean`): 库存追踪：关掉则该仓不上报库存，分仓时按可发处理
- `enabled` (`boolean`): 启用总闸：商户自己的意愿，关掉则整仓停用，上面几个开关的值原样保留但不生效

#### `ErrorEntry`
错误码翻译条目。 对应一个错误码在 zh-CN / en 下的人读释义 + 类别归属。 由 `PluginErrorCatalog` 持有；前端通过 `GET /app-api/plugin-error-catalog` 拉全量缓存后按 code 查询。
- `zhCN` (`string`): 该错误码的简体中文人读释义；未登记时回落为原始 code
- `en` (`string`): 该错误码的英文人读释义；未登记时回落为原始 code
- `category` (`string`): 枚举: `PROTOCOL_TRANSIENT | BUSINESS_REJECT | BUSINESS_FATAL | UNKNOWN`；错误类别：PROTOCOL_TRANSIENT 协议瞬时失败可重试 / BUSINESS_REJECT 业务拒绝需人工介入 / BUSINESS_FATAL 业务致命不可恢复 / UNKNOWN 未登记

#### `FailedWritebackOrderResult`
- `salesOrderId` (`string (int64)`): 销售订单 ID（Long 出口自动序列化为字符串）
- `orderNo` (`string`): 销售订单号
- `externalOrderNo` (`string`): 渠道外部单号，如 Shopify 的 #1001；手动建单为空

#### `ForwarderConnectionCardResult`
货代连接卡片（货代分区一行 = 一条货代插件安装实例）。 货代连接只展示「接的是谁」：没有就绪度清单、没有详情页。连接本身就是身份，所以主键位是 installationCode，与承运商账号卡同理。
- `installationCode` (`string`): 安装实例对外编码，卡片身份 + 续走授权 / 卸载的入参
- `pluginCode` (`string`): 所属插件代码（前端自拼 /plugins/{pluginCode}/icon 取图标）
- `displayName` (`string`): 商户给这条连接起的名字，如 CubeShip ADOORN
- `installationStatus` (`string`): 安装实例状态（PENDING_SETUP / INSTALLED），卸载确认框按此选文案
- `boundAccountName` (`string`): 这条连接绑定的货代客户名，如 ADOORN LLC；装机时由插件写进安装实例配置的 `accountName`，接入没走完时为 null

#### `FulfillmentSyncStatsResult`
连接详情 ⑦ 发货同步回传的三桶统计（渠道维度，订单数口径）。 数据源为 sales 侧订单渠道回传状态物化列计数（`SalesOrderQueryApi.countChannelSyncByChannel`）； 订单名下发货记录按 失败 > 未回传 > 成功 优先级聚合后互斥分桶，无参与回传发货记录的订单 不计入任何桶。连接中心只做透传，自持 REST 契约不外泄 sales api 类型。
- `synced` (`int64 (number | string)`): 全部发货记录回传成功的订单数
- `failed` (`int64 (number | string)`): 存在回传失败发货记录的订单数
- `notSynced` (`int64 (number | string)`): 无失败但存在尚未回传发货记录的订单数

#### `MeCapabilitiesResponse`
当前商户能力矩阵响应。 前端登录后调 `GET /app-api/me/capabilities` 拉一次缓存到 store， UI 渲染时通过 `useCapability(installationCode, capabilityCode)` 决定按钮显隐。
- `matrix` (`map<string, string[]>`): 能力矩阵：installationCode → 已启用的 capabilityCode 列表
- `policy` (`map<string, map<string, string[]>>`): 出库动作状态门控：installationCode → (capabilityCode → 可操作 workStatus 白名单)。插件未声明则不含对应键，前端据此回退到 status-only 守卫（不约束 workStatus）
- `version` (`string`): 版本号，前端缓存失效用。取 matrix + policy 内容确定性哈希

#### `PendingConnectionResult`
未完成的连接：渠道类插件的安装实例尚未建出销售渠道，在连接列表中以 「未完成的渠道」卡片呈现，引导用户续完接入。 两种形态由 `installationStatus` 区分：`PENDING_SETUP` = 授权未完成 （可重取 setupUrl 续走安装向导）；`INSTALLED` = 授权已完成但插件建渠道失败 （引导去应用市场卸载重装）。
- `installationId` (`string (int64)`): 插件安装实例主键
- `installationCode` (`string`): 安装实例对外编码（重取 setupUrl 用）
- `pluginCode` (`string`): 所属插件代码（拼图标 URL 用）
- `displayName` (`string`): 安装实例展示名，可能为 null（回退显示插件代码）
- `installationStatus` (`string`): 安装实例状态（PENDING_SETUP / INSTALLED 等）

#### `PluginInstallationCreatedResponse`
插件安装成功响应。凭证通过 server-to-server 能力调用下发，不在此响应中暴露。
- `installationCode` (`string`): 安装实例对外可读 ID，例：inst_shopify_a1b2c3d4
- `status` (`string`): 安装后的初始状态，PENDING_SETUP / INSTALLED 之一。 PENDING_SETUP 时前端弹安装期配置 iframe，INSTALLED 直接进插件页。
- `setupUrl` (`string`): 安装期配置页 URL（manifest.setupUrl + setupToken 查询参数）。 status=PENDING_SETUP 时前端用本字段拉起 iframe；INSTALLED 时为 null。

#### `PluginInstallationRenameRequest`
插件安装实例重命名请求（商户视角）。 只允许改 displayName；installation_code、pluginCode 等业务主键不变， 业务侧持有的 installation 引用不受影响。
- `displayName*` (`string`): 长度: [0, 128]；新的展示名称。同 plugin 下不允许与其它实例重名（domain 层校验）。

#### `PluginInstallationResponse`
插件安装实例响应（商户视角）。 除 installation 自身字段外，还携带从所属 plugin 表 join 过来的少量 "前端渲染必需"字段（pluginName / frontendUrl / menus / version / developer）， 让前端列出"我装的插件"时不需要二次查 plugin 表。 readme / permissions / priceText / rating / installCount 等仅在 marketplace 展示的字段不在此 Response 中（它们是浏览/安装弹框的展示字段，已装实例无需重复携带）。
- `id` (`string (int64)`): 主键 ID（仅内部使用，前端通常用 installationCode）
- `installationCode` (`string`): 对外可读 ID，例：inst_shopify_a1b2c3d4
- `pluginCode` (`string`): 所属插件代码
- `pluginName` (`map<string, string>`): 插件展示名称（多语言，来自 plugin 表 join；前端按当前 locale 解析）
- `frontendUrl` (`string`): 插件前端入口 URL（来自所属 plugin 表，非 installation 自有字段）。 iframe 加载基地址。例：http://localhost:2002
- `menus` (`PluginMenuItem[]`): 插件菜单列表（来自 plugin 表 join，sidebar 渲染用）
- `version` (`string`): 插件版本（来自 plugin 表 join），例：v1.12.0
- `developer` (`string`): 开发者名称（来自 plugin 表 join）
- `displayName` (`string`): 商户起的展示名称
- `status` (`string`): 运行状态：PENDING_SETUP / INSTALLED / UNINSTALLED
- `setupUrl` (`string`): 安装期配置页 URL（冗余自 manifest.setupUrl）。 前端在 PENDING_SETUP 状态下用 iframe 拉起该 URL 让用户填配置； PENDING_SETUP 时 URL 中含一次性 setupToken 参数。
- `config` (`string`): 非敏感配置 JSON 字符串
- `tokenVersion` (`int32`): Token 版本号
- `lastAuthenticatedAt` (`string (date-time)`): 最近一次成功签发 token 的时间
- `installedAt` (`string (date-time)`): 安装时间
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 更新时间
- `requiredScopes` (`string[]`): 插件请求的 OAuth scope 列表（PLUGIN_TO_OMS 方向），来自 manifest.requiredScopes。 App Store 详情页展示用；manifest 未声明时为 null，前端不渲染对应区块。
- `providedCapabilities` (`string[]`): 插件提供的能力 code 列表（OMS_TO_PLUGIN 方向），来自 manifest.providedCapabilities。 App Store 详情页展示用；manifest 未声明时为 null，前端不渲染对应区块。
- `multiInstance` (`boolean`): 所属插件是否允许同一商户安装多份（来自 plugin 表 join）。 前端按这个字段区分 sidebar UI：true → 实例列表 + 新增实例按钮； false → 单实例状态卡片 + 重命名/卸载按钮。
- `supportsMcp` (`boolean`): 所属插件是否接入 MCP（来自 plugin 表 join）。 前端 Agent > MCP 页据此筛出「支持 MCP 的已装插件」，为每个安装实例 渲染可一键复制的 MCP 接入配置（含 `{pluginUrl}/mcp` 端点 + 鉴权 header）。 true 才渲染配置卡片；false / null 不渲染。

#### `PluginInstallRequest`
插件安装请求（商户视角）。
- `pluginCode*` (`string`): 格式: `^[a-z][a-z0-9-]{1,31}$`；要安装的插件代码，必须是 marketplace 中 ACTIVE 的 plugin。 校验规则与 PluginCreateRequest 保持一致。
- `displayName` (`string`): 长度: [0, 128]；商户为本次安装起的展示名称，例：US Store。 多实例插件必填（domain 层校验）；单实例插件可空，缺省取 plugin.pluginName 作为 实例名。具体的"是否必填"取决于 plugin.multiInstance，这里只做长度上限校验。
- `config` (`string`): 长度: [0, 4096]；非敏感配置 JSON 字符串。例：{"shopDomain":"my-shop.myshopify.com"}

#### `PluginMarketplaceItemResponse`
Marketplace 中可安装的插件展示项（商户视角）。 v1 自描述化后字段精简：rating / installCount 已删除（v0 mock 字段，未对接真实统计）； iconUrl 改为 iconPath（相对路径，前端拼 pluginUrl + iconPath）；frontendUrl 改名 pluginUrl （合并后的统一 URL）。 结构上与 `PluginResponse` 高度重叠是有意为之：admin 和 marketplace 各自维护一份 Response，避免某一侧字段调整时另一侧被动跟随，导致权限边界变模糊。
- `pluginCode` (`string`): 插件唯一标识
- `pluginUrl` (`string`): 插件统一对外 URL（iframe 加载 / 调能力 / 加载图标都用它）
- `pluginName` (`map<string, string>`): 插件展示名称（多语言，前端按当前 locale 解析）
- `pluginType` (`string`): 插件类型：CHANNEL / FULFILLMENT / LOGISTICS / FREIGHT_FORWARDER / SOCIAL_MEDIA / OTHER
- `description` (`map<string, string>`): 插件描述（多语言，前端按当前 locale 解析）
- `iconPath` (`string`): 插件图标的相对路径（前端拼 pluginUrl + iconPath 显示）
- `menus` (`PluginMenuItem[]`): 插件菜单列表（marketplace 卡片可预览菜单结构）
- `readme` (`map<string, string>`): 插件介绍 markdown（多语言，前端按当前 locale 解析后再渲染）
- `version` (`string`): 插件版本
- `developer` (`string`): 开发者名称
- `requiredScopes` (`RequiredScopeView[]`): 插件装进来后能访问的 OMS 权限（manifest.requiredScopes，描述来自平台权威字典）
- `providedCapabilities` (`string[]`): 插件提供的能力 code 列表（OMS_TO_PLUGIN 方向），来自 manifest.providedCapabilities。 连接中心「新建连接」弹窗据此在同一插件类型里再分一层（如履约类里只认外部仓储系统）。
- `priceText` (`string`): 价格展示文本
- `multiInstance` (`boolean`): 是否允许同一商户安装多份。 true：商户可重复安装并各自命名；false：商户只能装一份。

#### `PluginMenuItem`
插件菜单项（值对象）。 每个 PluginMenuItem 对应 OMS 主站 sidebar "已装插件" 分组下的一个子菜单。 一个插件可以声明多个菜单项（例如 Shopify 同时提供 Orders / Settings 两个入口）。 整个列表以 JSON 数组形式存储到 `plugin.menus` (JSONB) 列。 该值对象只承担 JSON 序列化职责，不持有业务行为，因此不区分聚合内/外。 样例： { "code": "orders", "name": {"zh-CN": "订单", "en": "Orders"}, "icon": "shopping-bag", "path": "/orders", "sortOrder": 10, "badgeSource": "pending_count" }
- `code*` (`string`): 菜单项唯一 code，在同一插件内必须唯一。 例：`orders`、`settings`
- `name` (`map<string, string>`): 菜单展示名称（多语言）。 结构形如 `{"zh-CN":"订单","en":"Orders"}`，前端按当前 locale 解析。 老插件 manifest 用裸字符串声明时，`I18nValue#fromJson` 会自动包装成 `{"zh-CN": "..."}` 单语言条目，保持后端反序列化向后兼容。
- `icon` (`string`): lucide 图标 kebab-case 名，前端按此 key 渲染 lucide-react 图标。 可选：留空时前端使用默认占位图标。 例：`shopping-bag`、`package`
- `path*` (`string`): 插件内部相对路径 (hash route)，OMS 主站会拼装到 iframe URL 后传给插件前端。 必须以 `/` 开头。 例：`/orders`、`/settings`
- `sortOrder` (`int32`): 排序权重，升序排列；null 视为最大值放到最后。
- `badgeSource` (`string`): 角标数据来源 key，可选。 前端解读为某个统计字段（例如 `pending_count` → 待处理订单数）。 留空 = 不展示角标。

#### `PluginSkillSummaryResponse`
商户端可见的插件 Skill 元信息
- `pluginCode` (`string`): 所属插件 code
- `skillName` (`string`): Skill 名
- `version` (`string`): 版本号（可空）
- `description` (`string`): 一句话描述
- `contentHash` (`string`): 内容 hash，差量同步对账锚点
- `zipSize` (`int32`): ZIP 字节数

#### `ReadinessItemResult`
清单项就绪度结果（对前端）。
- `key` (`string`): 清单项标识（ChannelReadinessItemKey 枚举名）
- `status` (`string`): READY / MISSING / NOT_APPLICABLE / NEUTRAL
- `metrics` (`map<string, string (int64)>`): 命名计数（如 unpaired / recommended / uomMissing / needsReview），无数字时为空
- `reason` (`string`): 同一个状态有多种成因时判定器给出的结论，只有一种成因就是 null。 展示层据此挑文案，不要拿 metrics 反推——见 ReadinessItem.reason 的说明

#### `RequiredScopeView`
「插件装进来后能对你 OMS 数据做什么」的单条权限展示项。 marketplace 安装授权弹框 / 详情页「权限声明」给商户看的「知情同意」用它渲染。 `code` 是插件 manifest 声明的 OMS INBOUND scope（如 `sales.order.import.v1`），`description` 是**平台权威**的 中英描述——取自 `OmsApiScopeCatalog`，不是插件自己写的文案，杜绝插件把 「删除你的商品」粉饰成「优化目录」骗授权。 样例： { "code": "catalog.product.delete.v1", "description": { "zh-CN": "通知 OMS 渠道上的商品已经删除", "en": "Tell OMS that a sales channel product was deleted" } }
- `code` (`string`): 插件 manifest 声明的 OMS INBOUND scope 码，例：sales.order.import.v1
- `description` (`map<string, string>`): 平台权威的中英文权限描述（取自 scope 目录，不用插件自述文案）；scope 未登记时为 null

#### `UnclaimedDeliveryServiceResult`
某渠道待认领的一条配送服务原文（近期订单出现过、尚无渠道映射）， 供连接中心配送服务映射抽屉的待认领区展示与一键认领。
- `rawValue` (`string`): 配送服务原文（已 trim，大小写不同的变体已合并、取最近一次写法）
- `count` (`int32`): 近期扫描窗口内的出现次数
- `lastSeenAt` (`string (date-time)`): 最近一次出现时间

#### `UninstallImpactResult`
卸载一条连接会带来的影响：它名下仍归属中的仓库会脱离，仓上没走完的单据 OMS 不再跟仓库同步； 它对应的销售渠道会断开，没结束的订单收不到渠道侧的改单与取消，发货也要等重装后才补推回渠道； 它名下的发货账户会断开，不再参与询价和买面单，在途运单查不到轨迹，面单只能在 OMS 本地作废。 只做提示、不拦卸载：卸载弹窗列出来建议商户先处理，商户执意卸载照常卸。
- `locations` (`UninstallImpactResult.Location[]`): 这条连接名下仍归属中的仓库，按编码排序；不是仓库连接、或名下没有仓库时为空
- `channels` (`UninstallImpactResult.Channel[]`): 这条连接对应的销售渠道；不是渠道连接、或还没建出渠道时为空
- `shippingAccounts` (`UninstallImpactResult.ShippingAccount[]`): 这条连接名下的发货账户；不是物流连接、或还没同步出账户时为空

#### `UninstallImpactResult.Channel`
一个会断开的销售渠道。
- `channelId` (`string (int64)`): 渠道主键
- `name` (`string`): 渠道名
- `code` (`string`): 渠道编码
- `openOrderCount` (`int64 (number | string)`): 没结束的订单数（草稿、待审核、已确认）

#### `UninstallImpactResult.Location`
一个会脱离的仓库。
- `locationId` (`string (int64)`): 仓库主键
- `name` (`string`): 仓库名
- `code` (`string`): OMS 仓库编码
- `inFlightOutboundCount` (`int64 (number | string)`): 没走完的出库单数（未下发、已下发未发完，及由它们进入的挂起 / 撤单中）
- `inFlightInboundCount` (`int64 (number | string)`): 没走完的入库单数（待下发、在途、收货中）

#### `UninstallImpactResult.ShippingAccount`
一个会断开的发货账户。
- `accountId` (`string (int64)`): 发货账户主键
- `name` (`string`): 账户展示名（别名优先）
- `inFlightShipmentCount` (`int64 (number | string)`): 在途运单数（买了面单还没发运，或已发运、在途、异常中）

#### `UomHeldCountResult`
商品映射工作台行级「挂起 N 张履约单」计数（渠道 × 主商品变体维度）。 数据源为履约侧缺换算（UOM_MISSING）挂起单按变体归因计数；只返回有挂起的变体。
- `masterVariantId` (`string (int64)`): 主商品变体 ID
- `heldCount` (`int32`): 含该变体行的缺换算挂起履约单数

#### `WarehouseActivationRequest`
开启 / 停用仓库连接的请求。 只有一位布尔，必填——这是清单最后一项的总闸，语义不容缺省。
- `activated*` (`boolean`): true 开启，false 停用

#### `WarehouseConnectionCardResult`
仓库连接卡片（仓库分区一行 = 一个外部仓储系统的插件安装实例）。 身份与承运商账号同形：没有对应实体，连接本身就是身份，主键位是 installationCode。 与承运商账号的不同在于**一条连接对应 N 个仓库**——一个 Item WMS 客户主体下面可能有好几个仓。
- `installationCode` (`string`): 安装实例对外编码，卡片身份 + 卸载的入参
- `pluginCode` (`string`): 所属插件代码（前端自拼 /plugins/{pluginCode}/icon 取图标）
- `displayName` (`string`): 商户给这条连接起的名字
- `installationStatus` (`string`): 安装实例状态（PENDING_SETUP / INSTALLED），卸载确认框按此选文案
- `activated` (`boolean`): 连接的启用总闸。关着时卡片打「未启用」标，详情页最后一项也据此判色
- `boundAccountName` (`string`): 这条连接对接的外部账号名（Item WMS 的客户主体名）。装机时由插件写进 安装实例配置，**存量安装实例没有这一项**（它们是在插件菜单里绑的），此时为 null
- `locations` (`int32`): 这条连接名下仍归属中的仓库数
- `readyCount` (`int32`): 就绪度环分子（READY 项数）
- `applicableCount` (`int32`): 就绪度环分母（READY + MISSING 项数；不适用与中性项不计）
- `items` (`ReadinessItemResult[]`): 清单项明细，按接入流程顺序

#### `WarehouseConnectionDetailResult`
仓库连接详情。 卡片字段原样带上，再加一份「这条连接带来了哪几个仓库」——卡片上只说了同步到几个， 商户还想知道都是哪些、各自开没开可履约。 **不含仓库的地址、路由、库存明细**：那些在仓库详情页里， 同一批数据在两个页面各列一遍，改一边必忘另一边。
- `card` (`WarehouseConnectionCardResult`): 卡片字段（含 OMS 侧十项清单与环）
- `locations` (`ConnectionLocationResult[]`): 这条连接名下仍归属中的仓库，按编码排序

#### `WarehouseSyncItemsResult`
仓库连接详情第二接口结果：进不了首屏的那几个清单项。 与主接口拆开异步加载的理由有两种，两种都是「列表页有几条连接就要付几次代价」： **要打插件**——商品 / 库存 / 出库单 / 入库单同步，判据来自一次 `sync.settings.query.v1` 实时插件调用。插件慢 / 挂时前端就地降级为 「无法获取 + 重试」，不牵连详情主接口首屏；**判定昂贵**——商品映射，判据全在本地库，但评估一次要把这条连接名下的全部货号 连绑定、换算行、商品一起装配一遍。一条连接可以有几万个货号，几条连接叠起来对首屏的 后果和插件慢没有区别 与销售渠道的 `ChannelSyncItemsResult` 同一分法。 `degraded` 单独报一份，是因为「中性」这一档承载了两件事：问不到插件（同步那四项 都中性）和可选项已声明但没开启（只有入库单同步会这样）。光看状态分不出来，前端就只能写一句 含糊的「还没开启（或此刻问不到插件）」，也没法决定该给「重试」还是给「配置」。有了这个标志， 前端按它分流：降级就那四项一律「无法获取 + 重试」，没降级时入库单同步的中性就确定是没开启。 **商品映射不在这个标志的管辖范围**——它的判据不来自插件，插件问不到不影响它可不可信。
- `productSync` (`ReadinessItemResult`): 商品同步（PRODUCT_SYNC）
- `inventorySync` (`ReadinessItemResult`): 库存同步（INVENTORY_SYNC）
- `outboundOrderSync` (`ReadinessItemResult`): 出库单同步（OUTBOUND_ORDER_SYNC，必需）
- `inboundReceiptSync` (`ReadinessItemResult`): 入库单同步（INBOUND_RECEIPT_SYNC，可选，没开算中性不计环）
- `productMapping` (`ReadinessItemResult`): 商品映射（PRODUCT_MAPPING，判据在本地库、不受 degraded 影响）
- `degraded` (`boolean`): 这次实时查插件是否降级（true = 同步那四项的开关值都不可信）

#### `WarehouseSyncResourceResponse`
仓库连接单个同步资源的融合视图（manifest 定义 + 插件侧当前值 + 状态）。 **刻意不带动态候选集字典**：那一项是给「字段值要实时查上游才知道有哪些」的资源用的 （如 Shopify 库存要选目标仓），外部仓储系统的同步资源没有这类字段，配套的候选集端点因此 也不开。哪天真有插件声明了，再连字段带端点一起补。
- `resourceType` (`string`): 资源类型（locations / items / inventory / outbound_orders / inbound_receipts）
- `displayName` (`map<string, object>`): 资源显示名（多语言 Map）
- `description` (`map<string, object>`): 资源说明（多语言 Map），可空
- `paramsSchema` (`map<string, object>`): 资源专属字段 JSONSchema，可空
- `enabled` (`boolean`): 是否启用定时同步
- `intervalSeconds` (`int32`): 同步周期（秒）
- `effectiveMode` (`string`): 当前实际同步模式，无则 null
- `lastSyncStatus` (`string`): 上次同步状态
- `lastSyncedAt` (`string`): 上次同步时间（ISO 字符串），无则 null
- `lastSyncMessage` (`string`): 上次同步附加说明，无则 null
- `fields` (`map<string, object>`): 资源专属字段当前值

#### `WarehouseSyncRunItemResponse`
同步运行日志的单条明细。字段镜像插件侧的 sync_item 表。
- `id` (`string`): 明细雪花 id（String）
- `externalId` (`string`): 外部对象 id
- `externalRef` (`string`): 外部对象可读引用（单号 / 货号），无则 null
- `status` (`string`): pushed / skipped / conflict / failed …
- `quantity` (`int32`): 写入值，无则 null
- `delta` (`int32`): 变化量，无则 null
- `trackingId` (`string`): 跨系统处理追踪 id，无则 null
- `errorCode` (`string`): 错误码，无则 null
- `errorMessage` (`string`): 错误明细，无则 null
- `createdAt` (`string`): 明细产生时间（ISO 字符串）

#### `WarehouseSyncRunNowResponse`
立即同步的应答。
- `started` (`boolean`): 本次是否真的发起了一轮同步（false = 被跳过，前端给提示而不是报成功）
- `reason` (`string`): 未发起的原因：ALREADY_RUNNING 已在运行 / DISABLED 未启用；started=true 时为 null
- `message` (`string`): 插件侧给的人类可读说明，可空

#### `WarehouseSyncRunResponse`
同步运行日志汇总行。字段镜像插件侧的 sync_run 表。
- `id` (`string`): 运行记录雪花 id（String，避免前端精度丢失）
- `resourceType` (`string`): 资源类型
- `startedAt` (`string`): 开始时间（ISO 字符串）
- `finishedAt` (`string`): 结束时间（ISO 字符串），未结束为 null
- `status` (`string`): running / success / partial / failed
- `mode` (`string`): backfill / incremental / realtime
- `fetchedCount` (`int32`): 本次拉取条数
- `pushedCount` (`int32`): 本次推送 / 入库条数
- `duplicateCount` (`int32`): 重复条数
- `conflictCount` (`int32`): 冲突条数
- `failedCount` (`int32`): 失败条数
- `deletedCount` (`int32`): 删除条数
- `skippedCount` (`int32`): 跳过条数
- `errorMessage` (`string`): 整次错误说明，无则 null
- `itemScopeStats` (`map<string, int32>`)

#### `WarehouseSyncSettingUpdateRequest`
写仓库连接某个同步资源的设置（PUT .../sync/{resourceType}）。 三个字段都是二态：null 表示本次不动它。开关是即时生效的，改一下就只传 enabled； 周期与专属字段攒批保存，一起传。`fields` 里某个键的值为 null 表示清空那个字段。
- `enabled` (`boolean`): 启用开关；null = 不动
- `intervalSeconds` (`int32`): 同步周期（秒）；null = 不动
- `fields` (`map<string, object>`): 资源专属字段补丁（某键值为 null 表示清空那个字段）；null / 空 = 不动专属字段
