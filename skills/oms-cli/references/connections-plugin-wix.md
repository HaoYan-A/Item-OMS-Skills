# Wix 销售渠道专题

通用安装、10 项清单、内置履约规则与启停顺序见[销售渠道连接](connections-channel.md)；本页仅记录 `wix` 插件特有的接入凭据、同步参数、回写限制与避坑点。

## 第 1 节 接入与授权特征

- **实例约束**：`pluginCode="wix"`，`pluginType="CHANNEL"`，`multiInstance=true`。允许安装多个实例，但同一 `wixInstanceId` 在任意时刻只能绑定一个活跃实例（冲突报 `WIX_INSTANCE_ALREADY_CONNECTED`）。
- **装机前自备凭据（商户自建 Wix App）**：需在 Wix Developer Center 准备 **App ID**、**App Secret**（按安装实例加密落库）、**Webhook 公钥**（RSA SPKI PEM，以 `-----BEGIN PUBLIC KEY-----` 开头）；**未上架 App 另须准备 Share URL ID**（已上架 App 可留空）。
- **Wix App 权限与回调**：在 Wix 后台授予 11 项最小权限（覆盖 App Instance 基本信息、Orders 读写、Products 读写、Inventory 读写、Locations 读取），并配置单一 HTTPS Webhook 回调（`/api/webhooks/wix`）与 20 个订单/商品/库存事件；OAuth 安装回跳（`/api/oauth/wix/callback`）由 OMS 在授权链接中通过 `postInstallationUrl` 自动传入，无需手填。
- **一次性装机授权、无抽屉重授权**：`setupUrl`（`/install-setup`）在浏览器弹窗完成 Wix External Install Flow，校验签名 `signedInstance` 并自动探测站点目录版本（`V1_CATALOG` 或 `V3_CATALOG`）后注册销售渠道。插件**不提供 `#/credentials` 凭证重授权页**（`/config` 为只读档案页）；已注册渠道不可改绑其他站点（`WIX_SITE_CHANGE_REQUIRES_NEW_INSTALLATION`），更换 App 凭据或改绑站点须先卸载再重装（同站点重装自动接回原渠道与历史数据）。

## 第 2 节 同步资源与专属参数

提供 `orders`、`products`、`inventory` 三个同步资源（初始均 `enabled=false`、`intervalSeconds=900`）。`intervalSeconds` 须在 `60`–`86400` 秒间且可被 cron 精确整除（如 `300`/`900`/`1800`/`3600`/`21600`/`86400`，否则报 `CRON_INTERVAL_INVALID`）。

| 资源 | 专属 `fields` | `optionsDictionary` | 同步模式与专属行为 |
|---|---|---|---|
| `orders` | `syncStartDate`（**必填**，须带时区偏移的 ISO8601，缺偏移报 `SYNC_DATE_OFFSET`） | 无 | 不强依赖 Webhook：Webhook 未就绪时走 `POLLING_ONLY`，条件齐备后自动升 `HYBRID`（实时+轮询兜底，且每 24 小时定时全量校准），切换不丢水位。修改 `syncStartDate` 会重置游标与水位。仅同步 `APPROVED`/`CANCELED`，从未入 OMS 的 `CANCELED` 单与 `INITIALIZED` 单自动跳过。 |
| `products` | 无（传任意字段报 `SYNC_FIELDS_UNSUPPORTED`） | 无 | 全量/增量同步 + Webhook 实时更新；全量无失败项时执行缺失商品删除对账。Wix 缺 SKU 或 SKU 超 128 字符时自动生成 `WIX-<SHA256前32位>` 兜底渠道 SKU。 |
| `inventory` | `wixLocationId`（选填，视目录版本而定） | `channel-location` | `V1_CATALOG` 为站点级库存，**不可传 `wixLocationId`**（传值报 `WIX_INVENTORY_LOCATION_NOT_SUPPORTED`）；`V3_CATALOG` 可指定活动 Location，留空则自动落到唯一活动默认 Location（缺省或多默认报 `WIX_DEFAULT_LOCATION_MISSING`/`WIX_DEFAULT_LOCATION_AMBIGUOUS`）。除定时全量对账外，还订阅 `inventory.stock.adjusted.v1` 实时覆盖写入；`V3_CATALOG` 数量上限 `99999`（超限跳过）。 |

- **启用前置探测**：开启同步时插件会实时探测 Wix 读权限；首次开启 `inventory` 还会抽样一条有效 Wix 库存项原值写回以验证写权限，无有效库存项会报 `WIX_INVENTORY_WRITE_PROBE_ITEM_REQUIRED`。
- **`sync-run` 前提**：手动触发要求该资源已 `enabled=true` 且 `readinessStatus=READY`，否则返回 `DISABLED`/`NOT_READY`。

## 第 3 节 专属规则、回写与能力边界

- **履约规则**：`fulfillmentRules` 为空，无插件专属规则；行级准入由 OMS 内置规则（`SOURCE_FULFILLED`、`REQUIRES_SHIPPING`、`FINANCIAL_STATUS`）承接。
- **买家发货通知（`notifyCustomer`）**：manifest 未声明支持按单通知。Wix 履约接口无通知开关，**是否发出货确认邮件完全由 Wix 站点后台订单邮件设置决定**；在 OMS 设为 `false` 仍可能发信，设为 `true` 仅记告警日志 `WIX_FULFILLMENT_NOTIFY_CUSTOMER_UNSUPPORTED` 且不改店铺全局设置。
- **发货回写与承运商约束**：
  - 支持发货创建、更新运单、取消履约回写；仅 `APPROVED` 订单可回写，超剩余量行自动截断至 Wix 剩余可发量。
  - **仅 5 家预定义承运商**免填轨迹链接：`fedex`、`ups`、`usps`、`dhl`、`canadaPost`。其余承运商均按自定义承运商回写，**必须提供合法 `http(s)://` 的 `trackingUrl`**（承运商名 ≤100 字符、链接 ≤2048 字符），缺失报 `WIX_FULFILLMENT_CUSTOM_PROVIDER_INVALID`。
  - **不支持清空已有履约单的运单信息**：传空运单会报 `CHANNEL_TRACKING_CLEAR_UNSUPPORTED`，需到 Wix 后台操作。
- **手动搜单与导单**：支持 `oms sales-orders import search` / `submit`（每批最多 20 单、110 秒预算，走同步建单，且允许人工显式导入未曾入 OMS 的 `CANCELED` 单）。`extraFilters` 严格校验，仅接受两个数组字段：
  - `paymentStatuses`：`NOT_PAID`、`PAID`、`PARTIALLY_REFUNDED`、`FULLY_REFUNDED`、`PENDING`、`PARTIALLY_PAID`、`PENDING_MERCHANT`、`CANCELED`、`DECLINED`
  - `fulfillmentStatuses`：`NOT_FULFILLED`、`FULFILLED`、`PARTIALLY_FULFILLED`
- **商品发布边界**：支持 `catalog.product.publish.v1` 及 `VARIATION` 字典查询，但不支持草稿发布（`forceDraftPublish=true` 报 `WIX_DRAFT_UNSUPPORTED`），重量单位须符合 Wix 站点单位（`KG`/`LB`）。

## 第 4 节 推荐基线与常见坑点

```bash
# 1. 安装后引导用户在 OMS 打开装机页填 App 凭据并完成弹窗授权，再验真
oms connections install --data '{"pluginCode":"wix","displayName":"Wix US"}' --yes
oms connections verify <installationCode>

# 2. 开启订单同步（syncStartDate 必填且须带时区偏移）与商品同步
oms connections channels sync-set <channelId> --resource orders \
  --data '{"enabled":true,"intervalSeconds":900,"fields":{"syncStartDate":"2026-11-01T00:00:00Z"}}' --yes
oms connections channels sync-set <channelId> --resource products --data '{"enabled":true,"intervalSeconds":3600}' --yes

# 3. 库存同步：V3 站点先查真实 Location ID 并确认；V1 站点省略 fields
oms connections channels sync-options <channelId> --resource inventory --field wixLocationId
oms connections channels sync-set <channelId> --resource inventory \
  --data '{"enabled":true,"intervalSeconds":900,"fields":{"wixLocationId":"<locationId>"}}' --yes
oms connections channels sync-run <channelId> --resource products --yes

# 4. 手动按状态搜单/补单
oms sales-orders import search --channel <channelId> \
  --data '{"extraFilters":{"paymentStatuses":["PAID"],"fulfillmentStatuses":["NOT_FULFILLED"]},"limit":20}'
```

- **部署门禁默认关闭导致库存/发货被拦**：后端环境变量 `WIX_WEBHOOK_EVENTS_VERIFIED`、`WIX_INVENTORY_WRITE_VERIFIED`、`WIX_FULFILLMENT_WRITE_VERIFIED` 默认全为 `false`。未开时订单降级 `POLLING_ONLY`，库存启用或发货回写分别报 `WIX_INVENTORY_WRITE_NOT_VERIFIED`/`WIX_FULFILLMENT_WRITE_NOT_VERIFIED`；可在插件「店铺连接」页三层就绪表（部署门控/凭据证据/最终就绪）核对。
- **自定义承运商漏 `trackingUrl` 回写失败**：使用非预定义 5 家承运商时，务必在配送映射或发货登记中补齐 `http(s)://` 轨迹链接，否则确定性失败。
- **`V1_CATALOG` 误填 Location 或新店空库开库存失败**：V1 站点填 `wixLocationId` 会报错；首次启用库存前须确保 Wix 店铺至少有一条有效库存项供写探测。
- **误用 OMS 开关控制买家邮件**：如商户需停发或恢复出货确认邮件，必须引导其修改 Wix 站点后台的订单邮件设置。
- **未上架 App 漏填 `Share URL ID` 或尝试抽屉换凭据**：未上架 App 不填 `Share URL ID` 无法拉起 Wix 安装；装机完成后如需更换 App 凭据或换站，需走卸载重装而非重授权。
