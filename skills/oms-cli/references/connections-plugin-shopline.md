# Shopline 销售渠道专题

通用 10 项清单、映射及开闸流程见[销售渠道连接](connections-channel.md)；本页只列 `shopline` 插件特有的授权、同步参数、专属规则与边界。

## 第 1 节 接入与授权特征

- **实例与入口**：`pluginCode="shopline"`，`multiInstance=true`（每家店铺独立安装）。安装页（`/install-setup`）与凭证页（`/credentials`）共用同一表单，支持在 OMS 连接中心抽屉发起重授权；授权失效时用 `oms connections setup-url <installationCode> --yes` 获取 `authLink`。
- **表单输入与域名校验**：商户在装机/重授权抽屉仅需填两项并点击弹窗 OAuth 授权：
  - `shopDomain`：必须为 `<handle>.myshopline.com` 格式（不接受绑定后的自定义主域名）。
  - `apiVersion`：Shopline Admin API 版本，格式 `vYYYYMMDD`，默认 `v20260601`。
- **OAuth 会话与权限范围**：使用平台托管的 Shopline 应用发起弹窗授权，单次会话有效期 **10 分钟**（同实例重连会作废前一次会话）。默认申请 12 项 Scope：`read_store_information`、`read_store_metrics`、`read_products`、`write_products`、`read_orders`、`read_customers`、`read_shipping`、`read_assigned_fulfillment_orders`、`read_location`、`read_inventory`、`write_orders`、`write_inventory`。
- **令牌续期与共享轮换**：后台每 5 分钟扫描并提前 30 分钟自动刷新即将过期的 Token，遇 `401` 也会自动单飞刷新。由于 Shopline 按「应用 + 店铺」只保留一个有效 Token，刷新后会同步写回同 `shopDomain` 下全部活跃实例。
- **权限自动降级与限流**：
  - 缺少 `write_orders` 时，自动摘除 OMS 同步取消 Shopline 订单能力（其余能力保留）。
  - 缺少 `read_store_metrics` 时无法核验企业版套餐豁免，REST 请求统一受共享桶限流（桶容 40、4 req/s，按 `app+shop` 共享）；确认有效企业版订阅后自动豁免本地标准桶。

## 第 2 节 同步资源与专属参数

三个同步资源的 `intervalSeconds` 合法范围均为 **60–86400 秒**（默认 `900`），且资源处于 `running` 状态时禁止修改配置或重置（报错 `SYNC_RUNNING`）。

| `resourceType` | 机制与周期特性 | 专属 `fields` 与校验规则 |
|---|---|---|
| `orders` | 纯定时轮询（无 Shopline 订单 Webhook）；首次按创建时间回填，之后按更新时间增量并向前重叠 5 分钟；单轮最多 20 页 × 50 单，满页标 `partial` 下轮续跑；同步时会并发拉取订单欺诈风险评估 | `syncStartDate`（ISO 8601 时间，传 `null` 复位为近 90 天）。**最早仅支持近 2 年内**，更早报 `ARCHIVED_ORDERS_UNSUPPORTED`（已封存订单需在 Shopline 异步导出报表）。修改此字段会清空水位与游标并重跑回填 |
| `products` | 全量回填 + 增量拉取（5 分钟重叠）+ 全量完成后执行删除对账（将店铺已删商品同步删除到 OMS） | 无专属字段；`fields` 传入任意键均报 `PRODUCTS_NO_SYNC_FIELDS` |
| `inventory` | **双轨回传**（OMS → Shopline）：同时消费实时库存变动事件与定时全量对账（单轮最多 50 页 × 200 条），共用库存项事务锁与时间戳水位闸，拦截陈旧对账快照覆盖实时值（记 `STALE_RECONCILE`） | `shoplineLocationId`（**必填**，`optionsDictionary="channel-location"`）。保存时实时校验该地点在 Shopline 处于 `active`，否则报 `SHOPLINE_LOCATION_NOT_FOUND`。首次推送到非默认地点若库存层级不存在，插件会自动先 `connect`（不改店铺算库存地点）再覆盖写入 |

- **订单独立失败重试**：安装完成即自动注册独立重试任务（每分钟巡检），将超时/限流等瞬时失败（含风控拉取失败）按阶梯退避（5m→15m→30m→2h→6h→12h→24h）重试最长 7 天，不受订单同步开关停用影响；OMS 业务拒单或映射异常直接落为 `NEEDS_MANUAL`，在插件「导入失败」页人工复核重推。

## 第 3 节 专属规则、回写与能力边界

- **插件专属履约规则（`FULFILLMENT_SERVICE_FILTER`）**：行级（`LINE`）白名单，仅允许指定 Shopline `location_id` 的订单行进 OMS 履约，第三方履约服务托管地点的行自动 `SKIP_LINE`。`params` 结构为 `{"values":["<shoplineLocationId>"]}`，候选值通过 `rule-options` 读取 `channel-location` 字典。
- **发货回写与 `notifyCustomer`**：`supportsNotifyCustomer=true`，建发货时透传 `notify_customer`（同步更新运单接口固定 `notify_customer=false`）。建单前实时核对 Shopline 订单行 `fulfillable_quantity`：超量截断至剩余量，无剩余或行不匹配直接失败。
- **运单与承运商限制**：
  - **不支持清空运单**：运单号、链接、承运商全空时回传直接报 `CHANNEL_TRACKING_CLEAR_UNSUPPORTED`，必须去 Shopline 后台手动清除。
  - 承运商名称对照 Shopline 认可列表提供候选，仍允许回传列表外的自定义名称。
- **OMS 双向扩展边界**：
  - **取消同步**：OMS 取消订单同步取消店铺单时固定 `restock=false`（以 OMS 为库存真相）且**不触发退款**，退款须在 Shopline 后台单独处理。
  - **商品发布**：支持将 OMS 主商品创建（REST）或更新/上架（GraphQL）到 Shopline，最多支持 3 个规格轴；更新/上架须带 `externalProductId`，更新须带全量变体的 `externalVariantId`。
  - **手动查单与导单**：支持 `oms sales-orders import search/submit`（单次提交最多 20 单；`extraFilters` 支持 `statuses`：`open|cancelled`、`financialStatuses`：`paid|unpaid|pending|authorized|partially_paid|partially_refunded|refunded`、`fulfillmentStatuses`：`unshipped|partial|shipped`）。按单号查每页最多 20 单，按组合筛选每页最多发 5 次上游请求，翻页时必须沿用同一筛选与游标（否则报 `INVALID_CURSOR`）；OMS 已取消/关闭的终态单会报 `TERMINAL_IGNORED` 失败。

## 第 4 节 推荐基线与常见坑点

```bash
# 1. 安装、引导抽屉完成 OAuth 后验真
oms connections install --data '{"pluginCode":"shopline","displayName":"Shopline US"}' --yes
oms connections verify <installationCode>

# 2. 查同步项与活跃 Shopline Location 候选
oms connections channels sync-list <channelId>
oms connections channels sync-options <channelId> --resource inventory --field shoplineLocationId

# 3. 开启订单/商品/库存同步（按需设置近 2 年内的 syncStartDate）
oms connections channels sync-set <channelId> --resource orders --data '{"enabled":true,"intervalSeconds":900,"fields":{"syncStartDate":"2026-11-01T00:00:00Z"}}' --yes
oms connections channels sync-set <channelId> --resource products --data '{"enabled":true,"intervalSeconds":900}' --yes
oms connections channels sync-set <channelId> --resource inventory --data '{"enabled":true,"intervalSeconds":900,"fields":{"shoplineLocationId":"<locationId>"}}' --yes

# 4. 若店铺含第三方履约地点，配置履约地点白名单（仅放行自有仓地点）
oms connections channels rule-options <channelId> --rule FULFILLMENT_SERVICE_FILTER
oms connections channels rule-set <channelId> --rule FULFILLMENT_SERVICE_FILTER --data '{"enabled":true,"params":{"values":["<locationId>"]}}' --yes

# 5. 核对发货回写（0-1 推荐 enabled=true、notifyCustomer=false）后开闸
oms connections channels writeback-get <channelId>
oms connections channels set-active <channelId> --data '{"active":true}' --yes
```

- **常见坑点**：
  1. **填错主域名导致无法发起 OAuth**：只接受 `*.myshopline.com`，不要填店铺对外独立域名；弹窗超时 10 分钟或中途二次点击连接会使旧回调报状态失效。
  2. **`syncStartDate` 踩 2 年红线或误触重跑**：设早于 2 年会报 `ARCHIVED_ORDERS_UNSUPPORTED`；在已有水位后修改 `syncStartDate` 会重置游标重跑全量回填。
  3. **漏配或停用 `shoplineLocationId`**：未填目标地点时实时事件与定时库存推送都会报错；Shopline 后台停用该地点后须重选活跃地点。
  4. **权限缺失引发静默降级或限流**：缺 `write_orders` 无法同步撤单、缺 `read_store_metrics` 企业店也会落入 4 req/s 限流、读欺诈风控缺权报错；一律通过抽屉重授权补齐全部 Scope。
  5. **发货占位与运单/退款边界**：建发货遇超时会在本地留 `PROCESSING` 占位防重，勿盲目重复推单，先去 Shopline 后台确认是否已建单；清空运单与订单退款均需在 Shopline 后台操作。
  6. **个别漏单勿直接全量重置**：先查插件「导入失败」页（瞬时错会自动重试 7 天）或用 `oms sales-orders import` 按单号补导，避免触发大范围重复回填。
