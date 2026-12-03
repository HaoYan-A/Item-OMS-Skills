# SHEIN 插件专题（`shein`）

> 返回通用分册：[销售渠道连接](connections-channel.md)。本页只记录 `shein` 插件特有的授权方式、查询限制、能力边界与避坑点。

## 第 1 节 接入与授权特征

- **实例与安装**：`pluginType=CHANNEL`，`multiInstance=true`（同一商户可为每家 SHEIN 店铺各装一份，授权与数据隔离）。装机入口 `setupUrl` 为 `<pluginBaseUrl>/install-setup`，依赖 OMS 宿主通过 `PluginBridgeHost` 注入登录态，无法脱离 OMS 裸开。
- **两种 OAuth 授权模式**（均在装机页触发 720×820 浏览器弹窗，跳转 `https://openapi-sem.sheincorp.com/#/empower` 完成确认）：
  - **平台 SHEIN 应用授权（`PLATFORM_APP`）**：使用部署侧统一配置的 `SHEIN_PLATFORM_APP_ID` / `SHEIN_PLATFORM_APP_SECRET`，商户无需准备密钥；若服务端未配置这两项环境变量，发起授权直接返回 `409 SHEIN_APP_NOT_CONFIGURED`。
  - **自有 SHEIN 应用授权（`CUSTOM_APP`）**：商户需在 SHEIN 开放平台自备 `appId` 与 `appSecret`，在装机表单填写后跳转授权（服务端使用 `SHEIN_CREDENTIAL_ENCRYPTION_KEY` 加密存储）。
- **会话与建渠道行为**：
  - OAuth `state` 有效期 **10 分钟**且一次性消费，超时回调报 `STATE_INVALID`；授权回调以 `tempToken` 换取 `openKeyId` 与 AES-128-CBC 加密的 `secretKey`。
  - 首次装机（带 `setupToken`）授权成功后自动回调 OMS 创建销售渠道：`name` 固定为 `Shein`、`code` 为 `shein-<openKeyId>`（小写规范化）、`externalId` 为 `openKeyId`、`currency` 固定 `USD`、`timeZone` 固定 `UTC`，并自动启用绑定内置零售商 `SHEIN`。
- **单店绑定与抽屉重授权限制**：
  - 每份安装硬绑定唯一 `openKeyId`，重授权时若登录了另一家店铺会被拒绝（`STORE_MISMATCH`）。
  - 插件前端**未提供** `#/credentials` 凭证页，「设置」页也无主动「重新授权」按钮（仅在 `authorized=false` 或 `INSTALLATION_NOT_FOUND` 时由 `Layout` 兜底渲染重授权面板）。因此已授权后在连接中心「安装与授权」抽屉无法直接更换凭证/授权模式；装机中断（`PENDING_SETUP`）可凭 `setup-url` 续走，已授权后换店或切模式需卸载重装（同一 `openKeyId` 重装会自动接回原 `DETACHED` 渠道）。

## 第 2 节 同步资源与专属参数

- **无 OMS 托管同步资源**：`shein` 在 manifest 中未声明 `syncResources`，且 `providedCapabilities=[]`、`requiredScopes=['sales.channel.upsert.v1']`。`oms connections channels sync-list <channelId>` 为空，连接清单中 `ORDER_SYNC` / `PRODUCT_SYNC` / `INVENTORY_SYNC` 均判为**不适用**；不支持 `sync-set` / `sync-run` 定时同步，也无 Webhook 实时推送。
- **插件应用内实时只读查询**（数据直接查 SHEIN Open API，不自动入 OMS）：

| 插件菜单 | 上游能力 | 专属筛选与硬限制 |
|---|---|---|
| 订单管理（`/orders`） | `/open-api/order/order-list` + `/open-api/order/order-detail` | 必填 `queryType`（`1`=下单/下发时间、`2`=更新时间）、起止时间与页码；可选 `orderStatus`（`1`~`9`：待处理/待发货/待 Shein 发货/已发货/已签收/用户已退款/待揽收/已报损/已拒收）。**单次时间跨度上限 48 小时**（超限 `TIME_RANGE_TOO_LARGE`），**每页固定 10 条**不可调。 |
| 商品管理（`/products`） | `/open-api/goods/query-category-tree` + `/open-api/goods/searchProduct` | 支持多语言类目树（`en`/`fr`/`es`/`de`/`zh-cn`/`th`/`pt-br`，默认 `zh-cn`，须选末级类目）、`skcShelfStatus`（`0` 下架 / `1` 上架）、编码列表（SPU / SKC / SKU / SKC 货号 / 商家 SKU）与发布/更新时间。**每页上限 10 条**；编码和类目筛选各最多 **10 个**；`languageList` 最多 **5 个**（不选默认英语）。 |
| 设置（`/settings`） | `/open-api/openapi-business-backend/query-store-info` | 实时查看授权信息、店铺名、店铺状态（`0` 停用 / `1` 启用）、商家 ID（`supplierId`）、业务类型及发品总额度 / 已用 / 可用额度；支持卸载应用。 |

## 第 3 节 专属规则、回写与能力边界

- **专属履约规则（`fulfillmentRules`）**：**无**。`oms connections channels rule-list <channelId>` 仅包含 OMS 8 条内置规则，无插件动态规则。
- **发货回写与买家通知**：
  - 插件未声明任何回写能力（`providedCapabilities=[]`、建渠道上报 `supportedCapabilities=[]`），**不支持**将 OMS 发货状态或运单号自动回传到 SHEIN。
  - manifest 未声明 `supportsNotifyCustomer`（OMS 侧默认 `false`），`writeback-get` 返回 `notifyCustomerSupported=false`，不可开启发货通知买家。
  - 注意：`FULFILLMENT_WRITEBACK` 清单项仅读取渠道开关本身，即便 `enabled=true` 也不会真正向 SHEIN 写回运单。
- **按单号手动导单**：因插件未声明 `importFilterSchema` 及订单搜索/导入能力，**不支持**通过 `oms sales-orders import` 按单号从 SHEIN 拉单导入 OMS。
- **定位边界**：当前 `shein` 插件是**只读查询与门户连接器**（在 OMS 内一站式查 SHEIN 订单、SPU/SKC/SKU 商品与店铺额度，并自动落渠道档案），尚不承担自动拉单、库存回推与运单回写。

## 第 4 节 推荐基线与常见坑点

### 推荐接入与核查命令

```bash
# 1. 安装实例（多店铺分别安装，displayName 区分店铺）
oms connections install --data '{"pluginCode":"shein","displayName":"SHEIN US"}' --yes

# 2. 若装机中断处于 PENDING_SETUP，重新获取装机链接引导用户在 OMS 浏览器内完成 OAuth
oms connections setup-url <installationCode> --yes

# 3. 授权完成后验真并查看渠道状态与边界
oms connections verify <installationCode>
oms connections channels get <channelId>
oms connections channels sync-list <channelId>
oms connections channels writeback-get <channelId>
```

### 常见坑点

1. **误期待授权后自动进单、推库存或回传运单**：本插件无 `syncResources` 与回写能力，不会自动拉单入 OMS，也不能执行 `sync-set` / `sync-run` 或 `oms sales-orders import`。如确需在 OMS 侧以该渠道承接手工/文件导单，先核对内置履约规则再按需 `oms connections channels set-active <channelId> --data '{"active":true}' --yes`。
2. **选「平台应用授权」报 `SHEIN_APP_NOT_CONFIGURED`**：服务端未配 `SHEIN_PLATFORM_APP_ID` / `SHEIN_PLATFORM_APP_SECRET` 时触发；需请运维补配，或改用「自有 SHEIN 应用授权」输入商户自申请的 App ID / Secret。
3. **弹窗被拦截或回调报 `STATE_INVALID`**：装机页依赖 `window.open` 打开 SHEIN 授权窗口，必须允许浏览器弹窗，且须在 **10 分钟**内完成授权回调，超时需重新发起。
4. **换店报 `STORE_MISMATCH` 且抽屉无法直接改密**：已授权实例锁死 `openKeyId` 且无 `#/credentials` 凭证页；切店或更换 App 模式只能卸载重装，多店经营直接再安装一份。
5. **时间跨度与口径误判**：订单查询超 **48 小时**必报 `TIME_RANGE_TOO_LARGE`；SHEIN 上游接口按 `Asia/Shanghai`（UTC+8）解析起止时间（页面按 OMS 账号时区换算展示）；商品查询的「更新时间」仅指 SKC 标题/品牌/IP/属性变更，**不包含价格与库存更新**。
6. **渠道初始档案只读**：建渠道时固定写入 `name=Shein`、`currency=USD`、`timeZone=UTC`，插件渠道档案在 OMS 不可手工修改。
