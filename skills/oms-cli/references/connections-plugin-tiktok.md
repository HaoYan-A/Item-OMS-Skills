# TikTok Shop 销售渠道专题

通用 10 项清单、映射及开闸流程见[销售渠道连接](connections-channel.md)；本页只列 `tiktok` 插件特有的授权、同步参数、能力边界与避坑点。

## 第 1 节 接入与授权特征

- **实例与多店**：`pluginCode="tiktok"`，`multiInstance=true`，每家 TikTok Shop 店铺独立安装一份实例。装机页（`/install-setup`）无需手填域名或密钥，点击 **Connect TikTok Shop** 走弹窗 OAuth 授权。
- **OAuth 会话与单店绑定**：使用平台托管的 TikTok Partner Center 应用发起授权，单次 `state` 会话有效期 **10 分钟**，须允许浏览器弹窗。回调取授权返回的首个店铺，并按 `shopRegion` 自动推导币种与时区（支持 US/GB/UK/JP/SG/MY/PH/TH/VN/ID，未知区域兜底 `USD`/`UTC`）。
- **重授权与换店防呆**：插件未设独立 `#/credentials` 页，OMS 连接中心「安装与授权」抽屉打开时自动重定向到插件「设置」页（`#/settings`），可查看已绑店铺及 `access_token` / `refresh_token` 有效期并弹窗重授权；待装机态用 `oms connections setup-url <installationCode> --yes` 续走授权。重授权时校验 `shop_id`，换了其他店铺会报 `SHOP_MISMATCH` 拒绝，换店须先卸载再重装。
- **令牌自动续期**：调用上游前若 `access_token` 距过期不足 **10 分钟**（或读接口遇 401/403），自动单飞刷新；若 `refresh_token` 也已过期则报 `TIKTOK_REAUTH_REQUIRED`，须卖家重新走 OAuth 同意页。
- **权限校验与按权裁剪**：
  - 装机/重授权强制校验 6 项基础 Scope，任一缺失即拒（`TIKTOK_SCOPE_INSUFFICIENT`）：`seller.authorization.info`、`seller.order.info`、`seller.product.basic`、`seller.product.write`、`seller.logistics`、`seller.fulfillment.basic`。
  - 同步取消店铺订单（`sales.order.cancel.v1`）额外依赖 `seller.return_refund.basic`：缺少该权限不阻断装机，但会自动从渠道能力中摘除撤单能力。

## 第 2 节 同步资源与专属参数

装机后三项同步资源**默认全部关闭（`enabled=false`）**，`intervalSeconds` 合法范围 **60–86400 秒**（调度 cron 按 `installationCode` 错开秒位削峰）；店铺仓库不落地同步，由插件实时查询。

| `resourceType` | 默认间隔与同步机制 | 专属 `fields` 与校验规则 |
|---|---|---|
| `orders` | 默认 `900s`，纯定时轮询（无 TikTok 订单 Webhook）。按 `update_time` 升序增量拉取，单轮最多 **20 页 × 50 单**，每页落库推进水位，满页下轮续跑；未送达 OMS 的失败单入补送队列（阶梯退避 5m→24h，坚持 **7 天**，超期转 `NEEDS_MANUAL`） | `syncStartDate`（ISO 8601 带时区偏移字符串或 `null`，缺省首次回看 **90 天**）。仅 `orders` 允许传（传给其他资源报 `SYNC_DATE_ORDERS_ONLY`）。已有水位后增量以水位优先，修改此项不会倒推历史，须重置全量 |
| `products` | 默认 `3600s`，首次全量回填后按固定上界窗口 + cursor 跨轮续传；每商品 N+1 拉详情，单轮上限 **5 页 × 100 条**。扫完窗口后执行失联对账，连续 **3 轮** 404 且非停售/审核失败态才通知 OMS 删除；含 7 天补送队列 | 无专属字段；传日期或仓库字段均报错 |
| `inventory` | 默认 `900s`，**双轨覆盖回传**（OMS → TikTok）：同时消费 `inventory.stock.adjusted.v1` 实时事件与定时全量对账（单轮最多 **50 页 × 200 条**，游标续传），共用每 SKU PG 事务锁与时间戳水位闸，拦截旧快照覆盖（`STALE_RECONCILE` / `STALE_EVENT`） | `tiktokWarehouseIds`（字符串数组，最多 **20 个**，`optionsDictionary="warehouse"`，动态候选仅含 `ENABLED` 销售仓）。留空时自动回落平台默认销售仓；**多选时向所选各仓写入同一份最终可售量，不自动拆分**。同步运行中禁止修改目标仓（报 `SYNC_BUSY`） |

- **库存多仓变更清理与带全仓硬约束**：移出已有目标仓后，后台恢复任务（每 60 秒巡检，**即使关闭库存定时同步仍会执行**）会把被移除旧仓的已托管 SKU 库存**自动归零**。TikTok 更新库存要求携带 SKU 全部现存备货仓，插件写入前会先调 `Inventory Search` 补齐其余仓原量；若某 SKU 在 TikTok 未关联任何目标仓则跳过并记 `TARGET_WAREHOUSE_MISMATCH`。

## 第 3 节 专属规则、回写与能力边界

- **履约规则**：无插件专属 `fulfillmentRules`，`rule-list` 仅包含 OMS 8 条内置规则。订单映射时 TikTok 原始「一件一行」会按 `(product_id, sku_id, seller_sku)` 聚合；有 `paid_time` 映射 `financialStatus=paid`、`UNPAID` 映射 `pending`；仅包裹状态 `FULFILLING`/`COMPLETED` 计入平台已发（已打单未揽收的 `PROCESSING` 不算已发）。
- **发货回写与 `notifyCustomer`**：
  - **不支持通知买家**：`notifyCustomerSupported=false`，无需也不应开启 `notifyCustomer`。
  - **Seller Shipping（自寄）与 TikTok Shipping 双路径**：自寄单按订单行/SKU 定位预建包裹调 `packages/{id}/ship`（部分行不匹配整单拒绝 `CHANNEL_PARTIAL_UNMATCHED`；承运商按「数字 provider ID → 匹配订单配送方案下 provider 名称 → 订单预分配 provider」顺序解析）。若出库前已购买 TikTok 渠道面单，仓库发货回传时直接按出库单号认领已有 Package 并回写 `SUCCESS`，不重复调 `ship`。
  - **两项不可逆限制**：TikTok 无撤销已发货包裹接口，OMS 撤销本店已映射发货会报 `CHANNEL_CANCEL_UNSUPPORTED` 并阻断本地撤销，须先在 TikTok 卖家后台人工处理；运单更新不接受空运单号，清空运单会报 `CHANNEL_TRACKING_CLEAR_UNSUPPORTED`。
- **渠道面单购买边界**（`fulfillment.channellabel*.v1`）：仅支持美国站 `FULFILLMENT_BY_SELLER` + `shipping_type=TIKTOK` + `AWAITING_SHIPMENT` 且无买家取消请求的订单（自寄与 FBT 不适用）；一次仅限 **1 个包裹**（多包报 `CHANNEL_LABEL_MULTI_PACKAGE_UNSUPPORTED`），固定出 A6 `PDF`（链接 24 小时有效，由 OMS 立即转存），返回 `channelMarkedShipped=false` 且 **`voidable=false`（不支持 API 作废退面单）**。
- **其他能力边界**：
  - **不支持 CLI 手动导单**：未接入 `oms sales-orders import`；单笔补单或测试单请在 TikTok 插件「订单管理」详情页点击「同步到 OMS」，失败重试单可在插件「导入失败」页重投。
  - **欧盟站点承运商映射**：`DE`/`ES`/`FR`/`IT`/`IE` 站点查询承运商候选会报 `ROUTE_CONTEXT_REQUIRED`（依赖起运与目的国路线），需在 TikTok 后台核对后手动填写 provider ID 与名称。
  - **商品发布**：支持将 OMS 主商品创建、更新或激活上架至 TikTok Shop，图片会自动转存上传至 TikTok 图片接口。

## 第 4 节 推荐基线与常见坑点

```bash
# 1. 安装实例，在 OMS 待授权卡片弹窗完成 OAuth 后验真
oms connections install --data '{"pluginCode":"tiktok","displayName":"TikTok US"}' --yes
oms connections verify <installationCode>

# 2. 查看同步参数与启用中的 TikTok 销售仓候选
oms connections channels sync-list <channelId>
oms connections channels sync-options <channelId> --resource inventory --field tiktokWarehouseIds

# 3. 开启订单、商品与库存同步（显式指定目标销售仓，避免默认仓变动带来漂移）
oms connections channels sync-set <channelId> --resource orders --data '{"enabled":true,"intervalSeconds":900,"fields":{"syncStartDate":"2026-11-01T00:00:00Z"}}' --yes
oms connections channels sync-set <channelId> --resource products --data '{"enabled":true,"intervalSeconds":3600}' --yes
oms connections channels sync-set <channelId> --resource inventory --data '{"enabled":true,"intervalSeconds":900,"fields":{"tiktokWarehouseIds":["<warehouseId>"]}}' --yes

# 4. 确认发货回写开启（无需开 notifyCustomer）并启用渠道
oms connections channels writeback-get <channelId>
oms connections channels set-active <channelId> --data '{"active":true}' --yes
```

- **常见坑点**：
  1. **弹窗被拦、10 分钟超时或换店重授权失败**：OAuth 会话 10 分钟过期且依赖浏览器弹窗；重授权绑定到不同店铺会报 `SHOP_MISMATCH`，换店必须先卸载重装，多店须分别安装。
  2. **装机后默认不拉单、改起始时间不倒退**：三项同步初始均关闭；`orders` 推进过水位后再改 `syncStartDate` 不会拉回旧单，需先重置全量，或去插件「订单管理」页单笔点「同步到 OMS」。
  3. **多选目标仓的同值覆盖与旧仓自动归零**：`tiktokWarehouseIds` 填多个仓会把同一份可售量复制到各仓（不拆单/不按比例分摊），超卖风险高；从集合中移出旧仓会触发后台将旧仓托管 SKU 归零，切仓前务必确认影响范围。
  4. **库存推送报 `TARGET_WAREHOUSE_MISMATCH`**：TikTok 禁止通过库存接口给 SKU 挂新仓，须先在 TikTok 卖家后台把对应商品/SKU 关联到目标销售仓后再对账。
  5. **发货与面单不可回退**：已发货包裹无法经 API 撤销、运单号无法清空、渠道面单购买后无法经 API 作废，操作发货与打单前务必核实包裹重量、尺寸及运单信息。
  6. **撤单能力缺失或欧盟拉不到承运商**：缺少 `seller.return_refund.basic` 时 OMS 取消订单不会同步取消店铺单，须在 Partner Center 开通后重授权；欧盟 5 国店铺的承运商映射须按后台 provider ID 手动维护。
