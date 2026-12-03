# Squarespace 销售渠道专题

通用 0-1 配置流程、10 项清单与内置履约规则见[销售渠道连接](connections-channel.md)。本页仅补充 Squarespace（`pluginCode: squarespace`）特有的授权绑定、同步行为、回写限制与避坑点。

## 第 1 节 接入与授权特征

- **接入模式**：支持多实例（`multiInstance=true`），但**每份安装永久绑定「1 个 Squarespace 站点 + 该站点下的 1 个商品发布页（Store Page）」**。若同一站点有多个商品发布页需分别发布，须按发布页分别安装。
- **鉴权方式**：纯 **API Key（Bearer Token）**，非 OAuth。请提前在 Squarespace 开发者后台生成具备**订单、商品与库存**访问权限的 API Key。
- **装机流程**：`oms connections install --data '{"pluginCode":"squarespace","displayName":"Squarespace US"}' --yes` 后进入 `PENDING_SETUP`，引导用户在 OMS 连接中心打开装机页（`/install-setup`）填入 API Key，点击「加载商品发布页」选定目标 Store Page（仅 1 个时自动选中）并保存。保存时会实时校验站点与发布页并自动生成渠道档案（渠道 `externalId` 为 `storePageId`），完成后用 `oms connections verify <installationCode>` 确认 `INSTALLED`。
- **密钥轮换与锁定边界**：插件无独立 `/credentials` 路由，通配路由兜底进入「配置」页（`/config`），可在连接中心抽屉或插件配置页直接填入新 API Key 轮换密钥并刷新渠道档案。**但 `websiteId` 与 `storePageId` 一经绑定不可变更**：更换到其他站点的 API Key 会报 `WEBSITE_CHANGE_NOT_ALLOWED`，切换发布页会报 `STORE_PAGE_CHANGE_NOT_ALLOWED`；若原发布页已在 Squarespace 删除，只能新建一份安装。

## 第 2 节 同步资源与专属参数

3 类资源装机后默认 `enabled=false`、默认周期 `intervalSeconds=900`（15 分钟），且**均无 `optionsDictionary`**（无需调用 `sync-options`）。周期 `intervalSeconds` 须在 `60–86400` 秒内且能被 cron 精确整除（如 `300`/`900`/`1800`/`3600`/`21600`/`86400`），否则报 `CRON_INTERVAL_INVALID`。

| `resourceType` | 方向与模式 | 专属 `fields` | 插件特有同步行为 |
|---|---|---|---|
| `orders` | Squarespace → OMS（全量回填 + 增量） | `syncStartDate`（带时区 ISO 时间；初始化默认 90 天前；传 `null` 清空） | 拉取全部 9 种支付状态，交由 OMS 履约规则筛选。每页 50 单，回填单轮最多 20 页（1,000 单）断点续拉；同页遇冲突/失败即中止，不推进水位。**修改 `syncStartDate` 会重置游标与水位并重新触发全量回填**。 |
| `products` | Squarespace → OMS（全量 + 增量 + 删除对账） | 无（`{}`） | 同步范围覆盖**整个站点商品**（不限于装机所选发布页）。仅在**全量回填**扫描完整站点后执行删除对账，下线渠道已删商品；增量模式不感知删除。非 `DIGITAL` 商品缺变体报 `VARIANTS_EMPTY`，`DIGITAL` 无变体会合成虚拟 SKU `SQUARESPACE-DIGITAL-<productId>`。 |
| `inventory` | OMS → Squarespace（**实时事件 + 定时全量对账**） | 无（`{}`） | Squarespace 库存挂在变体上，无多仓 Location 字段。订阅 OMS `inventory.stock.adjusted.v1` 实时覆盖写回，并按变体加锁与单调水位防乱序；定时对账每页 200 条、单轮最多 50 页（10,000 变体）续跑。**开关由关切开时自动触发一次全量对账**。 |

## 第 3 节 专属规则、回写与能力边界

- **履约规则**：无插件专属 `fulfillmentRules`，全部采用 OMS 8 条内置规则（见[销售渠道连接](connections-channel.md)第 4 节）。
- **发货回写与通知买家**：
  - `supportsNotifyCustomer=true`（对应 Squarespace `shouldSendNotification`，默认关闭，可在 `writeback-set` 开启）。
  - **仅支持整单履约（核心硬限制）**：Squarespace Commerce API 不支持拆单或部分发货。插件会按每条 `externalOrderLineId` 核对发运数量是否与渠道原单完全一致；只要拆仓或部分发货，插件不会写入渠道，并直接回报失败 `CHANNEL_PARTIAL_FULFILLMENT_UNSUPPORTED`。
  - 运单回传时承运商名取映射后的 `channelCarrier`（缺失回退 `Other`），`service` 固定写 `Other`；渠道原单已 `FULFILLED` 时幂等回报成功，已 `CANCELED` 回报 `CHANNEL_ORDER_CANCELED`。
- **手动导单边界**：插件未声明 `sync.orders.search.v1` / `sync.orders.import.v1`，**不会出现在 `oms sales-orders import targets` 中**，无法通过统一 CLI `sales-orders import` 按单号搜索导入。手工补单或导测试单需在 OMS 打开 Squarespace 插件的「订单」页勾选导入（单次最多 20 单，自动去重），或调整 `syncStartDate` 后执行 `sync-run --resource orders`。
- **OMS 商品发布到店铺（`catalog.product.publish.v1`）**：新建商品固定发布到装机绑定的 `storePageId` 且初始为 `HIDDEN`，支持动态表单参数 `type`（`PHYSICAL`/`SERVICE`/`DIGITAL`/`GIFT_CARD`，默认 `PHYSICAL`）与 `measurementStandard`（`OMIT`/`METRIC`/`IMPERIAL`，默认 `OMIT`）；上下架切 `VISIBLE`/`HIDDEN`。各变体须提供 `channelSku`、价格及 3 位币种。

## 第 4 节 推荐基线与常见坑点

### 推荐 0-1 基线命令

```bash
# 1. 确认装机完成并检查渠道清单
oms connections verify <installationCode>
oms connections channels get <channelId>

# 2. 按上线起点开启订单同步（修改 syncStartDate 会重跑全量回填）
oms connections channels sync-set <channelId> --resource orders \
  --data '{"enabled":true,"intervalSeconds":900,"fields":{"syncStartDate":"2026-11-01T00:00:00Z"}}' --yes

# 3. 首次全量拉商品配对，后续低频增量；配对完成后开启库存同步（开启即触发首次全量对账）
oms connections channels sync-run <channelId> --resource products --yes
oms connections channels sync-set <channelId> --resource products --data '{"enabled":true,"intervalSeconds":3600}' --yes
oms connections channels sync-set <channelId> --resource inventory --data '{"enabled":true,"intervalSeconds":3600}' --yes

# 4. 仅放行已付款订单，确认发货回写（默认不发买家通知）后启用渠道
oms connections channels rule-set <channelId> --rule FINANCIAL_STATUS --data '{"enabled":true,"params":{"allowedStatuses":["paid"]}}' --yes
oms connections channels writeback-set <channelId> --data '{"enabled":true,"notifyCustomer":false}' --yes
oms connections channels set-active <channelId> --data '{"active":true}' --yes
```

### 高频坑点速查

1. **拆仓或分批发货导致回写失败（`CHANNEL_PARTIAL_FULFILLMENT_UNSUPPORTED`）**：Squarespace 仅接受整单一次履约。配置分仓规则时应尽量避免对 Squarespace 订单拆仓；已拆单发出的订单无法通过重推恢复，需到 Squarespace 后台人工标记履约。
2. **开库存同步后插件内不能改库存（`INVENTORY_MANAGED_BY_OMS`）**：开启 `inventory` 同步后，Squarespace 插件「商品管理」页修改已有变体库存会被拒绝；须在 OMS 仓库库存侧调整，由实时事件或定时对账写回。
3. **无收货地址订单导入失败（`SHIPPING_ADDRESS_MISSING`）**：纯数字商品或服务订单在 Squarespace 常缺 `shippingAddress`，导单阶段即失败，属于上游数据结构限制，无法通过重试解决。
4. **部分付款单无支付流水**：Squarespace 订单接口对 `PARTIALLY_PAID` 不返回实收金额，插件不会构造虚构支付流水，需结合 `FINANCIAL_STATUS` 规则搁置或人工核实收款。
5. **站点删商品后 OMS 未自动下线**：增量商品同步不感知上游删除；需执行全量重置（先 `sync-reset-full --preview` 确认）并完整跑完一次全量回填，才会触发删除对账。
6. **插件内旧同步入口受限**：插件页面仅保留库存同步辅助接口，订单/商品定时同步设置与手动触发须统一在 OMS 连接中心（或 `oms connections channels sync-set` / `sync-run`）操作。
