# Walmart 插件专题

通用渠道配置流程与命令见[销售渠道连接](connections-channel.md)。本页仅记录 `walmart`（Walmart Marketplace）插件特有的授权机制、实时直连定位、能力边界与避坑点。

## 第 1 节 接入与授权特征

- **定位与多实例**：`pluginCode="walmart"`、`pluginType="CHANNEL"`、`multiInstance=true`（多店铺可安装多份并各自命名）。装机仅申请 `sales.channel.upsert.v1` 权限，用于在 OMS 登记销售渠道档案。
- **OAuth 2.0 弹窗授权（无需用户准备 API 密钥）**：平台端已统一配置 Solution Provider App 凭据，商户无需提供 Client ID / Secret。安装后在 OMS 装机页（`/install-setup`）选择站点并点击「连接 Walmart」，经插件 `/api/walmart-connect` 中转弹出 Walmart 登录授权窗（**不支持**从 Walmart Seller Center 直接发起，缺少预签发 `state`/`nonce` 会报 `MISSING_STATE`）。
- **站点选择与渠道档案**：装机页可选 `us`（`USD` / `America/Chicago`）、`ca`（`CAD` / `America/Toronto`）、`mx`（`MXN` / `America/Mexico_City`）。回调换取令牌后自动完成单阶段装机并创建/更新渠道：`name="Walmart <sellerId> (<MARKET>)"`、`code="walmart-<market>-<sellerId>"`、`externalId="<sellerId>:<market>"`、`supportedCapabilities=[]`。
- **令牌刷新与重授权限制**：
  - OAuth 会话 `state` 有效期 **10 分钟**（一次消费）；Access Token 距过期不足 **5 分钟**自动用 Refresh Token 刷新，上游返回 `401` 或 `403` 时也会自动强刷重试一次；Refresh Token 有效期按 365 天计，失效后报 `REAUTH_REQUIRED`。
  - **不支持渠道详情页抽屉重授权**：插件未提供 `/credentials` 路由（访问会重定向至 `/orders`）。令牌失效或补权限需进入插件菜单「设置」（`/settings`）点击「重新连接」。
  - **防换绑约束**：重授权沿用已绑定站点且强制校验回调 `sellerId` 一致（不一致报 `SELLER_MISMATCH`）；装机亦校验租户与商户归属（不一致报 `OWNERSHIP_MISMATCH`）。更换卖家账号或切换站点必须先卸载再重装。

## 第 2 节 同步资源与专属参数

**本插件未声明任何 `syncResources`（纯实时直连模式，无定时同步、无 Webhook）**：

- 订单、商品和库存均直接实时请求 Walmart Marketplace API，**不会**同步写入 OMS 销售订单、渠道商品表或库存快照，也**不会**把 OMS 可售库存推送到 Walmart。
- 执行 `oms connections channels sync-list <channelId>` 返回空列表，OMS 渠道详情页同步控制区自动隐藏；`sync-set`、`sync-run`、`sync-options` 对本插件均无可操作资源。
- 商户日常查询与操作在插件内 3 个直连菜单完成（**均仅支持 `us` 站**，非 `us` 站返回 `MARKET_NOT_SUPPORTED`）：

| 插件菜单 | 直连能力与查询参数 | 备注 |
|---|---|---|
| 订单管理（`/orders`） | 按下单时间（`created`，默认近 30 天）或更新时间（`lastModified`）、履约方式（`WFSFulfilled` / `SellerFulfilled` / `3PLFulfilled` / `all`）、状态及采购/客户订单号实时查询 | `fulfillment=all` 时并发拉取三类 `shipNodeType` 并归并游标分页；页面默认筛选为 `WFSFulfilled` |
| 商品管理（`/products`） | 按 SKU、GTIN、发布状态（`PUBLISHED` / `UNPUBLISHED`）、生命周期（`ACTIVE` / `ARCHIVED` / `RETIRED`）检索；详情支持 `SKU` / `ITEM_ID` / `GTIN` / `UPC` / `ISBN` / `EAN` | 列表分页参数 `cursor` 与 `offset` 互斥 |
| 库存管理（`/inventory`） | 按 SKU 查看各 Ship Node 实时库存，支持在插件页直接修改指定 Ship Node 数量（非负整数，单位固定 `EACH`） | 不留存 OMS 快照；依赖 Walmart Inventory API 对应读写权限 |

## 第 3 节 专属规则、回写与能力边界

- **履约规则（`fulfillmentRules`）**：未声明任何插件动态规则（`rule-list` 仅列 OMS 8 条内置规则）。因订单不导入 OMS 销售单，履约准入规则与 `recalc-held` 当前不作用于 Walmart 实时订单。
- **发货回写与通知买家**：`providedCapabilities=[]`，登记渠道时不声明 `supportsNotifyCustomer`（视作 `false`）。不支持 OMS 履约单自动回传运单到 Walmart，也不支持按单控制通知买家（`writeback-set` 无需也不应开启 `notifyCustomer`）。
- **手动导单（`oms sales-orders import`）**：未提供订单搜索/导入能力，**不支持**按单号导入 Walmart 订单或测试单至 OMS。
- **插件内实时订单写操作边界（仅 `us` 站 + `SellerFulfilled`）**：
  - `WFSFulfilled` 与 `3PLFulfilled` 订单仅只读查看（尝试写操作报 `ORDER_NOT_SELLER_FULFILLED`）。
  - **确认接单**：将 `Created` 订单行转为 `Acknowledged`（无可确认行报 `NO_ACKNOWLEDGEABLE_LINES`）。
  - **按行发货**：仅允许 `Acknowledged` 状态行（未确认直接发货报 `REQUIRES_ACKNOWLEDGE`）；需填承运商、配送方式代码（默认订单 `methodCode` 或 `VALUE`）、运单号、发货时间与可选跟踪链接。提交后触发买家扣款且**不可撤销**。
  - **按行取消**：仅允许 `Created` 或 `Acknowledged` 行，须选 5 种固定取消原因之一（客户要求、缺货、定价错误、地址不可达、欺诈风控），提交后**不可撤销**。

## 第 4 节 推荐基线与常见坑点

### 接入与核查命令基线

```bash
# 1. 安装插件实例（多店铺各自命名）
oms connections install --data '{"pluginCode":"walmart","displayName":"Walmart US"}' --yes

# 2. 需要再次获取装机页引导信息时使用（引导用户在已登录 OMS 内打开弹窗授权）
oms connections setup-url <installationCode> --yes

# 3. 授权完成后验真并查看已登记渠道
oms connections verify <installationCode>
oms connections channels get <channelId>

# 4. 如需对外标记渠道启用（确认默认零售商已绑定后执行）
oms connections channels set-active <channelId> --data '{"active":true}' --yes
```

### 常见坑点

1. **CA / MX 站可授权但业务页不可用**：装机页允许选加拿大/墨西哥站，但订单、商品、库存后端均强校验 `market === 'us'`，非美国站调用业务页必报 `MARKET_NOT_SUPPORTED`（409）。
2. **误按同步型渠道排障**：不要因 `sync-list` 为空或 OMS 销售单列表无订单而尝试 `sync-set` / `sync-run` / `sales-orders import`；当前所有 Walmart 订单查看、接单、发货、取消与改库存均在插件页面直连操作。
3. **订单页默认看不到自发货单**：插件订单页默认筛选 `fulfillment=WFSFulfilled`（近 30 天），排查卖家自发货单需手动切换为 `SellerFulfilled` 或「全部履约」。
4. **未确认直接回传发货失败**：`SellerFulfilled` 订单必须先执行「确认订单」（`Created` → `Acknowledged`）才可提交发货，否则被拦截 `REQUIRES_ACKNOWLEDGE`。
5. **库存读写报 403 或节点更新失败**：授权未包含 Inventory API 权限时，读库存报 `WALMART_INVENTORY_PERMISSION_DENIED`、改库存报 `WALMART_INVENTORY_WRITE_PERMISSION_DENIED`，需确认权限后在插件「设置」页重连；上游返回异常节点状态报 `WALMART_INVENTORY_NODE_UPDATE_FAILED`；高频查询触发限流报 `WALMART_RATE_LIMITED`（429），稍后重试。
6. **弹窗拦截、会话超时与换号失败**：授权窗被浏览器拦截会导致停在等待态；超过 10 分钟未完成 OAuth 需重新发起；切账号或切站点不能直接重连（报 `SELLER_MISMATCH`），必须卸载后重装。
