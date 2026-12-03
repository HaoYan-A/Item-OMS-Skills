# Shopify 销售渠道专题

通用 10 项清单、映射与开闸顺序见[销售渠道连接](connections-channel.md)；本页仅列 `shopify` 插件特有的授权准备、同步参数、专属规则、能力边界与避坑点。

## 第 1 节 接入与授权特征

- **实例与重授权入口**：`pluginCode="shopify"`，`multiInstance=true`（每家店铺独立安装并命名）。首装走 `/install-setup`（带一次性 `setupToken`），已装态可在 OMS 销售渠道详情页「授权」页签内嵌的 `/credentials` 直接更换密钥重授权（无需重装）；装机令牌失效时执行 `oms connections setup-url <installationCode> --yes` 重新生成。
- **凭据形式与域名锁定**：
  - `shopDomain`：必须为小写 `xxx.myshopify.com`（不含协议，不填自定义主域名）。**首次保存即永久锁定**（后续修改报 `SHOP_DOMAIN_LOCKED`），换店须卸载重装；装机末步另落权威 `shop.myshopifyDomain` 派生渠道编码，避免店铺改过 myshopify 别名导致发货归属错位。
  - `authType="client_credentials"`（推荐默认）：填 Shopify 自定义应用 `clientId` + `clientSecret`。`shpss_` 开头走 `POST /admin/oauth/access_token`（client_credentials）换短期 Token 并提前 5 分钟自动刷新；`shpat_` 开头直接作为静态 `X-Shopify-Access-Token` 使用（遇 401 无法自动续期）。
  - `authType="basic"`：仅兼容少数旧版应用（填 `basicUsername` / `basicPassword`，无 OAuth Scope 探测概念）。
- **装机预检与受保护客户数据（关键门控）**：保存凭证时实时验证连接，并探测 `orders.customer/shippingAddress` 与 `customers.firstName`。若应用未获批 **Protected Customer Data**，直接拒装并报 `SHOPIFY_PROTECTED_DATA_NOT_APPROVED`——必须在 Shopify Partner Dashboard → Apps → `API access requests` → `Protected customer data access` 勾选受保护客户数据及 `name / address / email / phone` 并填写用途（开发/测试店填完即生效，无需提审）。
- **Access Scopes 门控与降级**：凭证页按三态探测展示缺失告警：缺 `read_all_orders` 时 Shopify 仅返回近 60 天订单；缺 `read_customers` 时客户页不可用（订单仍导入但不建客户档案）；缺 `write_products` 拒绝商品发布/更新（`SHOPIFY_SCOPE_MISSING`）；缺 `write_files` 禁用草稿本地上传图片；缺 `write_orders` 装机及开机对账时从渠道 `supportedCapabilities` 摘除 `sales.order.cancel.v1`；缺 `read_shipping` 时渠道面单服务下拉不按店铺承运商过滤；发货回传与库存写回另需对应履约与库存写权限（如 `write_merchant_managed_fulfillment_orders`、`write_inventory`）。
- **自动停用与自愈**：运行期遇确定性连接失效（401、402 冻结/停店、应用未安装、密钥错误、受保护数据未获批）会自动回报 OMS 停用渠道（`AUTH_EXPIRED` / `SHOP_UNAVAILABLE` / `CREDENTIALS_INVALID` / `ACCESS_DENIED`，5 分钟同因去重）；瞬时错误（429、5xx、GraphQL `THROTTLED`/`INTERNAL_SERVER_ERROR`、网络抖动）不误停。在凭证页保存并通过预检后自动回报 OMS 恢复可用。

## 第 2 节 同步资源与专属参数

三项同步装机初始化均为 `enabled=false`、`intervalSeconds=900`（合法范围 `60`–`86400` 秒，调度秒位按 `installationCode` 哈希自动错峰）。

| `resourceType` | 机制与运行特征 | 专属 `fields` 与约束 |
|---|---|---|
| `orders` | 纯定时轮询（无 Shopify 订单 Webhook）：全量按 `CREATED_AT`、增量按 `UPDATED_AT`，每轮最多 20 页 × 50 单（并发 5）。**自动跳过 Shopify 测试单**（`order.test=true`，如 Bogus Gateway，推进水位不入 OMS）。未送达 OMS 的单进 `sync_retry` 补送队列，下一轮同步开头按 5m→15m→30m→2h→6h→12h→24h 退避重试最长 7 天，超期转 `NEEDS_MANUAL`（可在插件「导入失败」页重置） | `syncStartDate`（ISO 8601 **必须带时区偏移**，缺偏移报 `SYNC_DATE_OFFSET`，传 `null` 清空拉全量；默认初始化为装机前 90 天）。同时作为全量与增量 `created_at` 硬边界；**修改此字段不自动重置已完成的水位**，回补更早历史需另行 `sync-reset-full` 或手动导单 |
| `products` | 全量回填 + 增量拉取；仅全量回填结束时基于会话锚点执行删除对账（将店铺已删商品通知 OMS 删除）。每轮最多 20 页 × 8 商品；单品变体超过 100（`TOO_MANY_VARIANTS`）、无变体或规格超限记失败转人工，不支持部分导入 | 无专属字段（传入 `syncStartDate` 或 `shopifyLocationId` 均报 400） |
| `inventory` | **双轨覆盖写回**（OMS → Shopify）：消费 `inventory.stock.adjusted.v1` 实时推送 + 定时全量对账（单轮最多 50 页 × 200 条，满页标 `partial` 下轮续游标）。双轨共享 PG 事务 advisory lock 与 `adjustedAt`/页锚点单调水位，拦截旧事件或陈旧对账覆盖新值（记 `STALE_RECONCILE`）。关闭开关时实时推送一并跳过 | `shopifyLocationId`（纯数字 Location ID，`optionsDictionary="channel-location"`）。始终把 SKU 跨仓总可用量 `channelAtp` 覆盖写到单一目标 Location；留空时兜底选第一个活跃**自有** Location（跳过 3PL 履约服务地点，下拉中 3PL 地点会缀 `(fulfillment service: <handle>)`） |

## 第 3 节 专属规则、回写与能力边界

- **2 条插件专属履约规则**（通过 `rule-options` 与 `rule-set` 配置）：
  - `FULFILLMENT_SERVICE_FILTER`（`scope=LINE`，`onHit=SKIP_LINE`，`optionsDictionary="fulfillment-service"`）：`params={"values":["manual"]}`。按行级 `fulfillmentService.handle` 仅放行指定履约服务的订单行，自动跳过 Amazon FBA / SFN 等托管行且不拖累同单其余行。
  - `ORDER_SOURCE_FILTER`（`scope=ORDER`，`optionsDictionary="oms-order-source-fact"`，由 OMS 从近期订单汇总、不回调插件）：`params={"op":"NOT_IN"|"IN","values":["amazon",...]}`（`op` 默认 `NOT_IN` 排除所选来源），按 Shopify `order.sourceName` 过滤整单。
- **发货回写与 `notifyCustomer`**：`supportsNotifyCustomer=true`（默认关闭），建发货与 Webhook 改运单按单控制买家通知；同步运单能力（`fulfillment.shipmenttracking.update.v1`）固定不通知买家。建单按行 ID 优先、SKU 兜底匹配 `OPEN`/`IN_PROGRESS`/`SCHEDULED` 履约单——任一行未配平（含差额挂在 `ON_HOLD` 等不可履约单上）拒绝部分履约并报 `CHANNEL_PARTIAL_UNMATCHED`。支持同步撤销发货（`fulfillment.shipment.cancel.v1`）与修订更正（仅运单变则原地更新；行数量变先验余量再撤旧建新）。
- **手动搜单与导单**（`oms sales-orders import`）：完全旁路定时同步，不占同步锁也不推进水位；**放行测试单**（搜索结果标 `isTestOrder=true`），适合联调导入测试单或定向补拉。`extraFilters` 支持 `financialStatuses`（`paid|pending|authorized|partially_paid|partially_refunded|refunded|voided|expired`）与 `fulfillmentStatuses`（`fulfilled|unfulfilled|partial|scheduled|on_hold`）；单次最多提交 20 单。
- **扩展能力与边界**：
  - **同步取消订单**（`sales.order.cancel.v1`，须授 `write_orders`）：固定传 `restock=false`、`refund=false`、`notifyCustomer=false`，不回补 Shopify 库存也不驱动财务退款，退款须在 Shopify 后台操作。
  - **商品发布**：支持 OMS 主商品创建/更新/上架回 Shopify（须授 `write_products`，最多 3 个规格维度；更新/上架须带 `externalProductId` 与变体 `externalVariantId`）。
  - **Shopify Shipping 渠道面单**（`fulfillment.channellabel.acquire.v1`）：每次**仅支持单包裹**（多包裹报 `CHANNEL_LABEL_MULTI_PACKAGE_UNSUPPORTED`），按包裹行先拆履约单再买 4×6 PDF 面单。**买成即在 Shopify 自动建发货**（仓库后续回传时按运单号/行认领），且 Admin API 无法作废面单（`voidable=false`），退票作废须在 Shopify 后台手动完成。

## 第 4 节 推荐基线与常见坑点

```bash
# 1. 安装店铺实例，用户在抽屉填域名与凭证通过预检后验真
oms connections install --data '{"pluginCode":"shopify","displayName":"Shopify US"}' --yes
oms connections verify <installationCode>

# 2. 查同步项与活跃 Shopify Location 候选
oms connections channels sync-list <channelId>
oms connections channels sync-options <channelId> --resource inventory --field shopifyLocationId

# 3. 开启订单/商品/库存同步（syncStartDate 须带时区偏移；显式指定目标 Location）
oms connections channels sync-set <channelId> --resource orders --data '{"enabled":true,"intervalSeconds":900,"fields":{"syncStartDate":"2026-01-01T00:00:00Z"}}' --yes
oms connections channels sync-set <channelId> --resource products --data '{"enabled":true,"intervalSeconds":900}' --yes
oms connections channels sync-set <channelId> --resource inventory --data '{"enabled":true,"intervalSeconds":3600,"fields":{"shopifyLocationId":"<locationId>"}}' --yes

# 4. 店里有 FBA/3PL 托管行时配履约服务白名单（先查真实 handle，常为 manual）
oms connections channels rule-options <channelId> --rule FULFILLMENT_SERVICE_FILTER
oms connections channels rule-set <channelId> --rule FULFILLMENT_SERVICE_FILTER --data '{"enabled":true,"params":{"values":["manual"]}}' --yes

# 5. 核对发货回写（0-1 推荐 enabled=true、notifyCustomer=false）后开闸；测单走手动导入
oms connections channels writeback-set <channelId> --data '{"enabled":true,"notifyCustomer":false}' --yes
oms connections channels set-active <channelId> --data '{"active":true}' --yes
oms sales-orders import search --channel <channelId> --data '{"externalOrderNos":["#1001"]}'
```

- **常见坑点**：
  1. **测试单永远进不了定时同步**：Bogus Gateway / 测试模式订单在扫描层直接跳过；联调必须走 `oms sales-orders import` 按单号导（刚建单 Shopify 搜索索引约有 20 秒传播延迟，搜不到稍等重搜）。
  2. **空新店装机通过、首次拉单却被停用**：Protected Customer Data 探测在无订单/无客户（或无 `read_all_orders` 且近 60 天无单）时呈盲区放行，首次进单才暴露并触发 `ACCESS_DENIED` 自动停用；务必按第 1 节提前在 Partner Dashboard 批好 4 项客户数据权限。
  3. **库存写回大量 `skipped`**：`ITEM_NOT_STOCKED_AT_LOCATION` 表示该变体未在目标 Location 开启库存追踪与 stocked；`NON_MUTABLE_INVENTORY_ITEM` 多见于组合/套装商品，不支持接口改数。店铺有多个 Location 时务必显式配 `shopifyLocationId`。
  4. **60 天历史截断与改期不回补**：缺 `read_all_orders` 只能拉近 60 天订单；在全量已完成后往前调早 `syncStartDate` 不会自动回补旧单，须手动导入或 `sync-reset-full`。
  5. **渠道面单与取消边界**：Shopify Shipping 面单买成即发货且不能经 API 作废；OMS 同步取消 Shopify 订单不触发退款，两者均须在 Shopify 后台做财务收尾。
