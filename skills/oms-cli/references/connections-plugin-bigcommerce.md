# BigCommerce 销售渠道专题

通用 10 项清单、映射及开闸流程见[销售渠道连接](connections-channel.md)；本页只列 `bigcommerce` 插件特有的授权、同步参数、专属规则与边界。

## 第 1 节 接入与授权特征

- **实例与渠道标识**：`pluginCode="bigcommerce"`，`multiInstance=true`（每家店铺独立安装）。安装完成后以店铺永久标识 `storeHash` 作为 OMS `externalId`（小写形式作为 `channelCode`），不随店铺前台域名换绑而分裂渠道。
- **双授权模式与抽屉重连**：装机页（`/install-setup`）与已装态「店铺连接」页（`/credentials`）共用同一卡片，支持在 OMS 抽屉内重授权或更换凭证；授权失效时用 `oms connections setup-url <installationCode> --yes` 获取 `authLink`。
  - **OAuth 授权（推荐）**：仅当插件部署配置了 BigCommerce 应用凭证时展示 OAuth 选项卡（否则自动隐藏，仅留 API Key）。首次连接**必填 `storeHash`**（字母数字，取自 API Path 中的 `stores/{storeHash}`），因为 BigCommerce 授权页不支持选店（缺省报 `STORE_HASH_REQUIRED`）。单次授权会话有效期 **10 分钟**，同实例并发发起报 `OAUTH_STATE_CONFLICT`。默认申请 Scope：`store_v2_information_read_only`、`store_v2_customers_read_only`、`store_v2_orders`、`store_v2_products`。回跳后需点「刷新状态」，以装机完成标记落库为准。
  - **API Key 授权**：在 BigCommerce 后台 `Settings → API → Store-level API accounts` 创建商店级 API 账户，勾选 `Information & Settings`（Read-only）、`Orders`（Modify）、`Products`（Modify）、`Customers`（Read-only）（如需自动拉取配送方式下拉另需 Shipping 只读权限），下载仅展示一次的凭证文件并填入 `storeHash` 与 `accessToken`。保存前实时调用店铺信息接口预检（401/403/404 报 `BIGCOMMERCE_PRECHECK_FAILED`）。
- **令牌周期与锁定约束**：
  - OAuth 与 API Key 获得的 `accessToken` 均**永久有效**（无刷新机制），直至删除 API 账户、修改权限、在 BigCommerce 侧卸载应用或店主邮箱变更。
  - **`storeHash` 绑定后永久锁定**：已装态只允许同店重授权或换 Token，禁止改填其他店铺（报 `STORE_HASH_LOCKED`），换店必须卸载重装。
  - 两种模式互切时必须提供目标模式的新凭证（OAuth 切 API Key 未输新 Token 报 `AUTH_TYPE_SWITCH_REQUIRES_TOKEN`）；手工配置接口仅接受 `API_KEY`。

## 第 2 节 同步资源与专属参数

装机时三个同步资源默认均为 `enabled=false`、`intervalSeconds=900`（合法范围 **60–86400 秒**）；注册定时任务时按 `installationCode` 对秒位错峰，避免多店齐发。同步运行中禁止执行 `sync-reset-full`（报 `SYNC_RUNNING`；异常中断残留 `running` 将在重启时复位或 60 分钟超时兜底）。

| `resourceType` | 机制与周期特性 | 专属 `fields` 与校验规则 |
|---|---|---|
| `orders` | 纯定时轮询（无 BigCommerce 订单 Webhook）；单轮最多 20 页 × 100 单，每单并发拉 6 类子资源（行项、地址、运单、交易流水、consignments、优惠码）。首次按创建时间偏移回填，之后按 `min_date_modified` 闭区间 keyset 增量（防偏移漏单，同秒溢出退回偏移翻页）。自动跳过弃单（`status_id=0`）；单笔可重试失败会停滞本轮水位待下轮重拉；OMS 终态忽略（`TERMINAL_IGNORED`）记跳过并推进水位 | `syncStartDate`（ISO 8601 时间，装机默认自动回溯 **90 天**；传 `null` 或空串则不限起点，拉全部历史）。仅作用于全量回填阶段 |
| `products` | 单轮最多 40 页 × 50 个商品（内联变体与图片）。全量回填按商品 ID 升序翻页，收尾以会话起始时间落水位并执行**删除对账**：对未见到的历史商品先回源复核，仅确认 `404` 才调 OMS 删除（防翻页漂移误删）。增量按修改时间（秒级）拉取。插件「商品」页另支持按名称/SKU 搜索勾选手动导入（单次上限 20 个） | 无专属字段；`fields` 传入任意键均报 `SYNC_FIELDS_UNSUPPORTED` |
| `inventory` | **双轨覆盖写回**（OMS → BigCommerce）：同时消费实时库存变动事件与定时全量对账（单轮最多 50 页 × 200 条，整页聚合成绝对量批量写，单次上限 2000 条）。双轨共用按变体的事务锁与时间戳水位闸，拦下陈旧对账快照（`STALE_RECONCILE`）或迟到实时事件（`STALE_EVENT`）。实测批量遇 422 会自动解析坏 `variant_id` 剔除并重试一次，坏行记 `skipped/VARIANT_NOT_FOUND`。实时轨遵循未开开关即跳过 | `bigcommerceLocationId`（字符串形态正整数，`optionsDictionary="channel-location"`，下拉仅返回启用中的地点）。传 `null`/空串清空时回落**首个启用的 location**，无启用地点记 `NO_LOCATION` |

## 第 3 节 专属规则、回写与能力边界

- **插件专属履约规则（`FULFILLMENT_TYPE_FILTER`）**：订单级（`ORDER`）白名单，按 BigCommerce `consignments.pickups` 判定订单履约方式（BigCommerce 规定一单只能是配送或门店自提、不可混用）。`params` 为 `{"values":["SHIPPING"]}` 或 `{"values":["SHIPPING","PICKUP"]}`（`values` 必填，默认 `["SHIPPING"]`，无动态字典）。用于拦截自提单避免派发仓库。
- **发货回写与 `notifyCustomer`**：本插件**不支持**逐单控制通知买家（`notifyCustomerSupported=false`），发货邮件通知由 BigCommerce 店铺自身邮件设置控制。
  - **建单配平与防重**：BigCommerce 建运单接口无幂等语义，插件以本地映射（渠道标识 `bigcommerce:{orderId}:{shipmentId}`）防重。建单前实时拉取渠道订单行按 `order_product_id` 配平：行不存在或跨多个 `order_address_id` 整单报 `CHANNEL_PARTIAL_UNMATCHED`；超量自动截断至剩余可发量，无剩余报 `CHANNEL_ALREADY_FULFILLED`。多收货地址订单在导入时已按地址分轨交 OMS 拆单。
  - **承运商双轴与改运单**：10 家内置标识（`auspost`、`canadapost`、`endicia`、`usps`、`fedex`、`royalmail`、`ups`、`upsready`、`upsonline`、`shipperhq` 及 `carrier_{id}`）写入 `shipping_provider` 生成官网原生追踪链接，其余写入 `tracking_carrier`（AfterShip 码，后台显示名退化为 Other）。两轴互斥，更新运单跨轴换承运商时插件自动分两次 PUT（先清旧轴再写新轴）；运单号与承运商均支持清空。
  - **撤销发货状态修正**：BigCommerce 删除运单只回退已发件数不回退订单状态，插件仅当原状态为已发货/部分发货时自动改回「部分发货」或「待履约」，不触碰已取消/已退款状态。
- **配送服务映射候选**：按店铺所有 Shipping Zones 聚合配送方式（含已停用方式，便于承接历史单）按名去重；BigCommerce 无配送方式时的本地化哨兵 `'None'` / `'无'` 自动归一为空。若凭证无 Shipping 权限（403），下拉退回空白，仍可自由输入原文。
- **能力边界**：
  - **不支持 `oms sales-orders import` 按单号手动搜索导单**（未声明 `importFilterSchema` 或拉单能力）；插件「订单」页仅查看店铺订单及最近一次同步结论。
  - **不支持商品发布（OMS → BigCommerce）与 OMS 取消订单同步取消店铺单**。
  - BigCommerce 无独立单号与取消/关闭时间戳：`externalOrderId` 与 `externalOrderNo` 同取纯数字订单 ID，取消（`Cancelled`/`Declined`）与关闭（`Completed`）时刻用 `date_modified` 近似。

## 第 4 节 推荐基线与常见坑点

```bash
# 1. 安装、引导抽屉完成 OAuth/API Key 授权后验真
oms connections install --data '{"pluginCode":"bigcommerce","displayName":"BigCommerce US"}' --yes
oms connections verify <installationCode>

# 2. 查同步项与启用中的 BigCommerce Location 候选
oms connections channels sync-list <channelId>
oms connections channels sync-options <channelId> --resource inventory --field bigcommerceLocationId

# 3. 开启订单/商品/库存同步（orders 按需设起始时间，inventory 显式指定目标 location）
oms connections channels sync-set <channelId> --resource orders --data '{"enabled":true,"intervalSeconds":900,"fields":{"syncStartDate":"2026-11-01T00:00:00Z"}}' --yes
oms connections channels sync-set <channelId> --resource products --data '{"enabled":true,"intervalSeconds":900}' --yes
oms connections channels sync-set <channelId> --resource inventory --data '{"enabled":true,"intervalSeconds":900,"fields":{"bigcommerceLocationId":"<locationId>"}}' --yes

# 4. 配置履约方式白名单（仅放行配送单，拦下门店自提单）
oms connections channels rule-set <channelId> --rule FULFILLMENT_TYPE_FILTER --data '{"enabled":true,"params":{"values":["SHIPPING"]}}' --yes

# 5. 核对发货回写（仅控制 enabled，勿配 notifyCustomer）后开闸
oms connections channels writeback-get <channelId>
oms connections channels set-active <channelId> --data '{"active":true}' --yes
```

- **常见坑点**：
  1. **商品未开库存跟踪导致推库存静默无效（`NOT_TRACKED`）**：BigCommerce 商品为 `inventory_tracking=none` 时，绝对量接口虽返回成功但前台仍恒判可售，插件会在同步明细标 `skipped/NOT_TRACKED`；必须在 BigCommerce 后台开启商品级或变体级库存跟踪。
  2. **留空 `bigcommerceLocationId` 会漂移，且多店面共享库存**：BigCommerce 地点无默认标记，留空回落「首个启用 location」，增删地点可能令实时轨与对账轨落到不同地点，务必显式绑定；另 BigCommerce 库存接口不区分 storefront，多店面（MSF）写入会影响全部店面，且始终推送跨仓总可售 `channelAtp`。
  3. **首次 OAuth 必填 `storeHash`，绑定后不可换店**：漏填 `storeHash` 直接报 `STORE_HASH_REQUIRED`；已绑定后无论 OAuth 或 API Key 均锁定 `storeHash`（`STORE_HASH_LOCKED`），换店须卸载重装；BigCommerce 后台卸载应用会使本地凭证立即失效（后续 401）。
  4. **商品规格超 3 维或空变体直接失败**：BigCommerce 允许超过 3 个商品选项，但超过 3 维会在映射层报 `TOO_MANY_OPTIONS`（空变体报 `VARIANTS_EMPTY`），须在 BigCommerce 调整选项结构后再同步。
  5. **漏单无法按单号手导，且切勿后台直删 OMS 运单**：本插件无 `oms sales-orders import` 按单号补导能力，需补更早历史单时先调早 `syncStartDate` 再执行 `sync-reset-full`（运行中会报 `SYNC_RUNNING`）；若在 BigCommerce 后台手动删掉 OMS 建出的运单，后续改运单或重传会报 `CHANNEL_SHIPMENT_MISSING`，撤销发货务必从 OMS 发起。
