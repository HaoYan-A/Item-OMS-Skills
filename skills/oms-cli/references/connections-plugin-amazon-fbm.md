# Amazon FBM 连接专题

通用安装、清单、映射与开闸顺序见[销售渠道连接](connections-channel.md)。本分册只记录 `amazon-fbm` 特有的授权准备、同步参数、能力边界与避坑点。

## 第 1 节 接入与授权特征

- **实例与站点边界**：`pluginCode="amazon-fbm"`，`pluginType="CHANNEL"`，`multiInstance=true`。一个安装实例固定对应「一个卖家 + 美国站（`ATVPDKIKX0DER` / `USD` / `America/Los_Angeles`）」，多店铺各装一份，可与 Amazon FBA 插件并存。
- **单店唯一约束**：同一卖家 + 美国站只能有一个生效连接，重复绑定会报 `STORE_ALREADY_CONNECTED`；重授权时不可更换 `sellerId`（报 `SHOP_MISMATCH`）。接入时不校验开店资格，需用户自行在 Seller Central 确认已开通美国站。
- **两种授权模式**（首次装机页与连接中心「安装与授权」抽屉均支持切换与重授权）：
  - **亚马逊网页授权（`OAUTH`）**：新窗口跳转 Seller Central 同意授权（`state` 有效期 10 分钟），由平台应用换取刷新令牌。
  - **手动录入凭证（`MANUAL`）**：使用自建 SP-API 应用，需准备同一应用与卖家的 4 项配套凭证：`sellerId`（仅大写字母与数字）、`clientId`、`clientSecret`、`refreshToken`。保存后密钥与令牌不回显，更新时需完整重填，且重授权时 `sellerId` 锁定只读。
- **SP-API 应用角色与权限提示**（授权后自动探测，只提示不阻断接入，结果展示在连接页）：
  - **库存与商品**：需开发者应用勾选 **Inventory and Order Tracking** 或 **Product Listing**。
  - **发货确认**：需勾选 **Inventory and Order Tracking** 或 **Direct-to-Consumer Shipping**（授权后查近 30 天订单收件地址探测，查不到时显示待确认，首次发货回传成功转正常、被拒则告警）。收货人电话同样依赖 `Direct-to-Consumer Shipping`，且超过最晚送达日后亚马逊不再返回。
- **健康检测与自动停用**：连接页健康检测每次实时刷新 LWA 令牌，切换标签页不自动重测。仅在刷新令牌确定性失效时自动通知 OMS 停用渠道（`invalid_grant` 报 `AUTH_EXPIRED`，手动模式 `invalid_client`/`unauthorized_client` 报 `CREDENTIALS_INVALID`）；接口级 401/403 缺角色不会停用整店。重授权或重新检测正常后，系统自动放回原停用渠道。

## 第 2 节 同步资源与专属参数

`syncResources` 包含 `orders`、`products`、`inventory` 三项，均**无** `optionsDictionary`（无需调用 `sync-options`）。安装后三项默认均关闭，`intervalSeconds` 默认 `900`（合法范围 `60`–`86400`）。

| `resourceType` | 专属 `fields` | 同步机制与过滤口径 |
|---|---|---|
| `orders` | `syncStartDate`（必填时区偏移的 ISO-8601 时间，如 `2026-11-01T00:00:00-08:00`；传 `null` 可清空；默认安装前近 90 天） | 首次按 `createdAfter=syncStartDate` 全量回捞（单轮上限 20 页、断点续跑），完成后切按 `lastUpdatedAfter` 水位增量拉取；仅拉美国站 `MERCHANT` 自配送单（FBA 不进入），逐单补齐买家、收货人、金额与已有包裹（并发 2）。 |
| `products` | 无（传 `syncStartDate` 会报校验错） | 每轮单次全量快照（无增量模式），按创建时间分段绕过单次查询 1,000 条上限；仅保留含 `DEFAULT` 自配送渠道的 listing，按 `parent_sku` + `variation_theme` 归组变体（缺主题或轴值全空时退化为逐 SKU 独立商品）。本轮拉全时自动删除已下架渠道商品，未拉全时跳删防误删。 |
| `inventory` | 无（固定写自配送 `DEFAULT` 渠道，无需选 Location） | **实时事件 + 定时全量对账双轨**：开启后订阅 `inventory.stock.adjusted.v1` 实时覆盖写自配送可售量（保留备货天数等其余属性），定时对账（每页 200 条、单轮上限 50 页）兜底修正漂移；两条链路共用按 SKU 的事务锁与 `adjustedAt` 水位防乱序覆盖。 |

- **库存写入保护**：仅写纯自配送 SKU。只要 listing 含 `AMAZON_*`（纯 FBA 或 FBA+FBM 双渠道，`AMAZON_FBM_FBA_LISTING`）或非 `DEFAULT` 供货来源（多发货地 MLI，`AMAZON_FBM_MULTI_LOCATION`），均跳过不写并在同步明细注明原因。
- **未送达订单补送台账**：拉单或推送 OMS 超时/网络失败的订单进入插件侧栏「导入失败」，按 `5/10/20/40/60` 分钟指数退避自动补送；超 24 小时或字段映射异常转 `NEEDS_MANUAL`，人工处理后可点击「立即重试」放回下一轮补送。已被 OMS 业务拒绝的单不进插件台账，请在 OMS 订单导入记录查看。

## 第 3 节 专属规则、回写与能力边界

- **履约规则与付款状态映射**：本插件不声明 `fulfillmentRules`，复用 OMS 8 条内置规则。由于亚马逊无独立付款状态，导入时按履约状态推导 `financialStatus`：`PENDING`/`PENDING_AVAILABILITY` → `pending`，`UNSHIPPED`/`PARTIALLY_SHIPPED`/`SHIPPED` → `paid`，`CANCELLED` → `voided`。订单同时写入 `sourceFacts`（含 `fulfillment_status`、`fulfilled_by`、`service_level`、`programs`、`channel_name`）及已有包裹 `sourceFulfillments` 防重复发货。
- **发货回写与改运单**：
  - 支持发货确认、发货更正与改运单；**不支持 `notifyCustomer`**（亚马逊侧无需也不开放该开关）。
  - 一次 OMS 发货对应亚马逊一个数字包裹号，**运单号与承运商均必填**。承运商按内置 594 个亚马逊标准 `CarrierCode` 及常见快递/LTL 别名映射，未命中时以 `carrierCode="Other"` + `carrierName` 提交。
  - **不支持撤销发货确认**：亚马逊无撤销接口；已确认包裹仅支持同包裹号改运单号与承运商，不可改商品与数量（`AMAZON_FBM_PACKAGE_ITEMS_LOCKED`），撤销须到卖家后台处理。
  - **自动忽略亚马逊自确认项目**：FBA 订单及 `FBM_SHIP_PLUS`（Ship+）、`AMAZON_EASY_SHIP`（Easy Ship）、`DELIVERY_BY_AMAZON`、`IN_STORE_PICK_UP` 订单一律回报 `IGNORED`（OMS 显示应用未处理）；待付款（`PENDING`/`PENDING_AVAILABILITY`）订单会触发退避重投。卖家后台已手工确认的同运单号、同商品包裹会被自动认领，不重复提交。
- **手动搜索与导单（`oms sales-orders import`）**：与定时同步完全旁路，不动游标与水位。
  - 按单号搜：一次最多 **20** 单（总时限 12 秒），仅返回美国站自配送单，且不叠加时间窗。
  - 按更新时间搜：必须传 `updatedAtFrom`，`updatedAtTo` 会被限制早于当前时刻至少 2 分 10 秒；列表仅含履约字段（候选行无买家、金额与收货地）；专属筛选 `extraFilters.fulfillmentStatuses` 可选 `PENDING_AVAILABILITY`、`PENDING`、`UNSHIPPED`、`PARTIALLY_SHIPPED`、`SHIPPED`、`CANCELLED`。
  - 勾选导入：单次最多 **20** 单、逐条串行（总时限 90 秒）；遇授权失效、缺角色或 429 限流立即短路剩余项。

## 第 4 节 推荐基线与常见坑点

```bash
# 1. 安装后引导用户在 OMS 连接中心完成 OAuth 或手动录入，再验真
oms connections install --data '{"pluginCode":"amazon-fbm","displayName":"Amazon US FBM"}' --yes
oms connections verify <installationCode>

# 2. 配置同步（orders 建议 900 秒起，syncStartDate 必须带时区偏移；products/inventory 不带 fields）
oms connections channels sync-set <channelId> --resource orders --data '{"enabled":true,"intervalSeconds":900,"fields":{"syncStartDate":"2026-11-01T00:00:00-08:00"}}' --yes
oms connections channels sync-run <channelId> --resource products --yes
oms connections channels sync-set <channelId> --resource inventory --data '{"enabled":true,"intervalSeconds":3600}' --yes

# 3. 规则、回写基线与按单号导入测试单
oms connections channels rule-set <channelId> --rule FINANCIAL_STATUS --data '{"enabled":true,"params":{"allowedStatuses":["paid"]}}' --yes
oms connections channels writeback-set <channelId> --data '{"enabled":true}' --yes
oms sales-orders import search --channel <channelId> --data '{"externalOrderNos":["112-0431983-4768233"]}'
```

**常见坑点**：
1. **北美统一账号跨站点订单不入库**：加拿大/墨西哥站订单会被过滤（手动导入报 `AMAZON_FBM_IMPORT_OTHER_MARKETPLACE`），仅处理美国站 FBM 订单。
2. **双渠道或 MLI SKU 不推库存**：SKU 只要同时存在 FBA 记录或多发货地设置，即使配对并开启 `inventory` 也会跳过不写，需在同步明细排查具体跳过码。
3. **SP-API 限流共享**：手动搜索导入与定时同步共用 `searchOrders`（约 3 分钟 1 次、突发 20）和 `getOrder` 配额；`orders` 周期过短或频繁翻页搜单易触发 429（`UPSTREAM_RETRYABLE`）。
4. **承运商落入 `Other` 影响 VTR**：发货承运商名称若未命中亚马逊标准代码表或内置别名，将以 `Other` 回传，虽可确认发货但无法追踪轨迹，可能拉低有效追踪率（VTR）。
5. **缺角色不拦安装**：开发者应用漏勾必需角色时授权仍能完成，必须留意连接页角色告警，在开发者后台补勾角色并重新授权，否则库存写入或发货确认会被拒。
6. **发货确认不可撤销与改行**：已回传包裹只能改运单号/承运商，不能在 OMS 改商品数量或撤销确认，需前往 Seller Central 手工处理。
