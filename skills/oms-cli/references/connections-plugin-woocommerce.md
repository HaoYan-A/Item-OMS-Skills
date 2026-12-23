# WooCommerce 渠道专题

通用 10 项清单、配对与开闸流程见[销售渠道连接](connections-channel.md)；本分册仅覆盖 `woocommerce` 插件特有的授权准备、同步参数、发货回写与避坑点。

## 第 1 节 接入与授权特征

- **实例与店铺绑定**：`pluginCode="woocommerce"`，`pluginType="CHANNEL"`，`multiInstance=true`（一店一实例）。安装授权完成后按店铺 `store_id` 生成渠道编码 `wc-<sha256前24位>`，并**永久锁定店铺地址与店铺身份**；换店必须新建连接，原连接重连他店会报 `WOOCOMMERCE_SITE_LOCKED` / `WOOCOMMERCE_SITE_MISMATCH`。
- **两种授权方式**（首次在 OMS 装机页 `/install-setup`，装后可在渠道详情页「授权」抽屉 `/#/credentials` 重授权、换密钥或点击「测试连接」）：
  - **网页授权（默认）**：跳转店铺 `/wc-auth/v1/authorize`（`scope=read_write`），回调送密钥至插件服务端后由装机页轮询完成验证，单次请求 30 分钟过期。依赖公网 HTTPS 回调地址，且**WordPress「朴素」固定链接店铺无法使用**（发起时拦截并报 `WOOCOMMERCE_WEB_AUTH_UNAVAILABLE`）。
  - **接口密钥**：在「WooCommerce → 设置 → 高级 → REST API」创建**读写（`read_write`）**密钥，填写 `ck_`（+40 位十六进制）与 `cs_`（+40 位十六进制）。
- **连通与权限校验**：
  - 仅接受公网 `https://` 店铺首页地址（不得带 `/wp-json`、`/wp-admin`、`/wc-auth`、查询串或账密；不跟随 3xx 重定向，拒绝内网/本机 IP）。
  - 自动探测接口入口：优先 `/wp-json/`，失败回退 `?rest_route=`。验证时会读 `system_status`、`orders` 并用空数组 `POST products/batch` 验写权限（不改动商品）；只读密钥会报 `WOOCOMMERCE_PERMISSION_REQUIRED`。
  - 仅当「测试连接」或同步请求被当前生效密钥拒收（401/403）时，插件才上报渠道不可用；提交错误的新密钥不会停用旧连接。

## 第 2 节 同步资源与专属参数

三个同步资源默认均关闭（`enabled=false`，默认周期 `900` 秒，合法范围 `60`–`86400` 秒），`effectiveMode="POLLING_ONLY"`，均**无** `optionsDictionary`（不需要调用 `sync-options`）。同一安装同一资源互斥执行（5 分钟租约、单轮预算 8 分钟、断点续跑；暂时性失败按 5/15/60/360 分钟补送；定时与即时记录各保留最近 50 条）。

| `resourceType` | 专属 `fields` | 核心同步逻辑与边界 |
|---|---|---|
| `orders` | `syncStartDate`（ISO-8601 `date-time`，**必带时区偏移**，默认近 90 天） | `syncStartDate` 是订单**创建时间硬下界**（全量补拉与修改时间增量都带该下界）；将起始时间改早会自动清进度重新补拉，但同步执行中改早报 `SYNC_RUNNING`。自动跳过 `checkout-draft`/`auto-draft`/`trash`；无测试单标记；同步带退款明细、店铺原生发货与虚拟商品标记。 |
| `products` | 无（传任意字段报 `SYNC_FIELDS_UNSUPPORTED`） | 仅同步 `simple`（规格 ID = 商品 ID）与 `variable`（各规格；父商品不作为可售规格），`grouped`/`external` 跳过。首次及每 24 小时全店扫描并逐个回查未见商品，单查 404 或回收站才通知删除；其余时间先扫回收站再增量。**不自动建主数据**，建主数据需到插件「商品」页勾选执行（单批上限 20 个）。 |
| `inventory` | 无（单店覆盖，无仓库/Location 字段） | **实时 + 定时双轨**：开启后订阅 `inventory.stock.adjusted.v1` 即时写回 `channelAtp`，并按周期分页核对；单规格加锁与水位防旧值覆盖（`STALE_IGNORED`/`STALE_RECONCILE`）。**只写独立开启 `manage_stock=true` 且有数值的条目**；未管理或 `manage_stock="parent"`（共用父商品库存）一律跳过，不代开管理也不写父商品。 |

## 第 3 节 专属规则、回写与能力边界

- **履约规则**：除 OMS 8 条内置规则（见[销售渠道连接](connections-channel.md)第 4 节）外，另有 1 条插件专属规则 `ORDER_STATUS_FILTER`（`scope=ORDER`，`optionsDictionary="order-status"`）：`params={"op":"IN"|"NOT_IN","values":["processing","completed"]}`（`op` 默认 `IN` 仅允许所选状态，`values` 必填），按店铺订单状态过滤整单，候选值通过 `rule-options` 读取店铺的订单状态（含自定义状态）。新建渠道自动启用，默认只放行 `processing` 与 `completed`，已付款的 `on-hold` 等挂起单会被搁置（`HELD`）；已有渠道不会自动启用，需用 `rule-set` 手工开启。
  - 付款状态口径：有退款单优先判 `refunded` / `partially_refunded`，否则严格以 `date_paid_gmt` 是否存在判 `paid` / `pending`（货到付款等处于 `processing` 但未记付款时间的订单仍为 `pending`）。
  - 虚拟商品行写入 `requires_shipping=false` 供 `REQUIRES_SHIPPING` 过滤；店铺状态为 `completed` 的订单按全行已发导入，供 `SOURCE_FULFILLED` 防重发；店铺缺失原生发货接口时在 `sourceFacts` 标 `fulfillments=UNKNOWN`。
- **发货回传与买家通知**：
  - `supportsNotifyCustomer=true`：仅新建/更新发货记录时透传 `notify_customer`；改运单与撤销发货固定不通知买家。
  - **强依赖 WooCommerce 原生发货记录接口（`orders/:id/fulfillments`）**：店铺版本未提供该接口时，发货回传、撤销与改运单均失败（`WOOCOMMERCE_FULFILLMENTS_UNAVAILABLE` / `CHANNEL_REJECTED`）。
  - 支持新建、修正（修正为 0 件时删除记录）、撤销发货与修改运单。通过元数据 `_oms_fulfillment_id` 幂等回查防重复建单；超发量按剩余可发自动截断，店铺已自发完时报错 `CHANNEL_ALREADY_FULFILLED`。
  - 承运商支持匹配内置 77 家承运商键/名，未命中时自动降级写入 `_shipment_provider=other` + `_provider_name=<原名>`。
  - **自动完成与恢复**：全部需发货实物行（扣已退、不含虚拟行）发完后，自动把 `processing` 订单改为 `completed`；撤销发货导致未发完时，**仅对本插件自动完成且仍为 `completed` 的订单**恢复为 `processing`（人工完成单不误改回），状态检查失败由订单同步按 1/5/15/60/360 分钟补做。
- **手动搜单与导单**：支持 `oms sales-orders import` 按单号（支持 `#` 前缀及自定义单号插件，单次搜索上限 100 单号）或按修改时间搜单；唯一专属过滤项 `extraFilters.statuses`，合法取值 `pending`、`processing`、`on-hold`、`completed`、`cancelled`、`refunded`、`failed`。单次最多导入 20 单、预算 100 秒，同步返回结果且不推进定时同步水位。

## 第 4 节 推荐基线与常见坑点

```bash
# 1. 安装后请用户在 OMS 连接中心完成网页授权或 API 密钥验证，再执行验真
oms connections install --data '{"pluginCode":"woocommerce","displayName":"Woo US Store"}' --yes
oms connections verify <installationCode>

# 2. 开启订单同步（指定带时区的起始时间）、商品同步与库存回传
oms connections channels sync-set <channelId> --resource orders \
  --data '{"enabled":true,"intervalSeconds":900,"fields":{"syncStartDate":"2026-01-01T00:00:00Z"}}' --yes
oms connections channels sync-set <channelId> --resource products --data '{"enabled":true,"intervalSeconds":3600}' --yes
oms connections channels sync-set <channelId> --resource inventory --data '{"enabled":true,"intervalSeconds":1800}' --yes

# 3. 履约规则、发货回传与手动补导单
oms connections channels rule-set <channelId> --rule FINANCIAL_STATUS --data '{"enabled":true,"params":{"allowedStatuses":["paid"]}}' --yes
oms connections channels writeback-set <channelId> --data '{"enabled":true,"notifyCustomer":false}' --yes
oms sales-orders import search --channel <channelId> --data '{"externalOrderNos":["#1001"]}'
oms sales-orders import search --channel <channelId> --data '{"updatedAtFrom":"2026-01-01T00:00:00Z","extraFilters":{"statuses":["processing","on-hold"]}}'
```

- **「朴素」固定链接坑**：网页授权直接不可用；且 WooCommerce 11.1 以下版本在 `?rest_route=` 入口不认 REST 密钥（报 `WOOCOMMERCE_PLAIN_PERMALINK_KEYS_REJECTED`），需引导商户在 WordPress 切换非朴素固定链接或升级 WooCommerce。
- **旧版店铺无原生发货接口**：遇到 `WOOCOMMERCE_FULFILLMENTS_UNAVAILABLE` 时，店铺无法读出已有发货量也不能回写运单，需升级店铺 WooCommerce 至支持原生 Fulfillments 的版本。
- **库存跳过不回写**：多规格商品默认可能勾选父级管理库存（`manage_stock="parent"`）或未开启管理库存，同步明细会显示跳过；需在 WooCommerce 逐规格勾选「管理库存」，且确认 OMS 渠道已启用（`ACTIVE`）。
- **商品整件同步失败**：以下任一情况均导致整个商品确定性失败，修正后随增量重试——无 SKU、规格缺独立 SKU 或与父 SKU 相同、规格属性为「任意（Any）」、属性轴超过 3 个、同商品内规格 SKU 重复。
- **`syncStartDate` 格式与时机**：未带时区偏移会报 `SYNC_DATE_OFFSET`（必须带 `Z` 或 `+08:00` 等偏移）；把起始时间改早时若同步正在运行会被拒（`SYNC_RUNNING`），需等待本轮结束再改。
- **货到付款 / 手动建单被 `FINANCIAL_STATUS` 拦住**：WooCommerce 处于 `processing` 但未写入 `date_paid_gmt` 的订单付款状态映射为 `pending`，若业务需放行未付款处理中单，按需调整规则或先在店铺标记已收款。
