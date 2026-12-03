# 销售渠道连接

销售渠道分两条路径：**插件渠道**（接店铺 App，默认 `INACTIVE`，配完清单再启用）和**自定义渠道**（手工创建，创建即 `ACTIVE`，无授权/同步/回写，但仍须配默认零售商与履约规则）。

## 第 1 节 查看清单与两条路径差异

```bash
oms connections channels list
oms connections channels list --include-detached
oms connections channels get <channelId>
oms connections channels profile <channelId>
```

`get <channelId>` 自动合并 OMS 侧清单、实时插件同步态与默认零售商检查，返回全部 10 项：

| 组 | 清单项 | 是否计入就绪环 | 配置入口 |
|---|---|---|---|
| 连接建立 | `AUTHORIZATION` | 计入 | OMS 页面「安装与授权」抽屉（`authLink`） |
| 数据接入 | `ORDER_SYNC` | **不计入** | `channels sync-* --resource orders` + `default-retailer-*` |
| 数据接入 | `PRODUCT_SYNC` | **不计入** | `channels sync-* --resource products` + `default-uom-*` |
| 数据接入 | `PRODUCT_MAPPING` | 计入 | `oms mappings products` / `oms product-pairings` |
| 对外可售 | `INVENTORY_SYNC` | **不计入** | `channels sync-* --resource inventory` |
| 对外可售 | `INVENTORY_SYNC_POLICY` | **不计入**（恒中性） | `channels push-policy-list` / `push-policy-set` |
| 履约链路 | `FULFILLMENT_RULE` | 计入 | `channels rule-*` / `order-settings-*` / `recalc-held` |
| 履约链路 | `DELIVERY_SERVICE_MAPPING` | 计入 | `oms mappings delivery` |
| 履约链路 | `FULFILLMENT_WRITEBACK` | 计入 | `channels writeback-*` |
| 开闸终点 | `CHANNEL_ACTIVATION` | 计入 | `channels set-active <channelId>` |

**就绪环盲区警示**：`ORDER_SYNC`、默认零售商、`PRODUCT_SYNC`、`INVENTORY_SYNC` 均不计入环分母。即使环显示 6/6，仍必须核对 `ORDER_SYNC` 已开且绑定了有效默认零售商（`noRetailer` 不为 true）、`INVENTORY_SYNC` 已开且选好目标地点，再决定是否开闸。

- **插件渠道档案只读**：`channels update` 仅用于自定义渠道，插件渠道档案由上游同步，修改会报错。
- **自定义渠道创建与编辑**：

```bash
oms retailers list --status ACTIVE --size 20
oms connections channels input-schema create
oms connections channels create --data '{"name":"电话订单","code":"PHONE","defaultRetailerId":"<零售商ID>","currency":"USD"}' --preview
oms connections channels create --data '{"name":"电话订单","code":"PHONE","defaultRetailerId":"<零售商ID>","currency":"USD"}' --yes
oms connections channels update <channelId> --data '{"orderNoPrefix":"PH-"}' --yes
```

## 第 2 节 0-1 配置标准顺序（插件渠道）

按以下顺序推进，每步确认后再走下一步：

1. **确认授权可用**：`channels get <channelId>` 确认 `AUTHORIZATION=READY` 且无上游不可用横幅（`AUTH_EXPIRED`/`SHOP_UNAVAILABLE`/`ACCESS_DENIED`）；异常时引导用户通过 `authLink` 重连。
2. **订单同步 + 默认零售商**：
   - 先查 `sync-list <channelId>` 看 `orders` 的 `paramsSchema`（如起始时间）和当前值；
   - 打开定时同步（常用 `intervalSeconds`：`300`=5 分钟、`900`=15 分钟、`1800`=30 分钟、`3600`=1 小时、`21600`=6 小时、`86400`=每天）；
   - 查 `default-retailer-get <channelId>`，未绑定或已删除时先查 `oms retailers list --status ACTIVE`（无合适零售商可用 `oms retailers create` 新建），再 `default-retailer-set` 绑定。
3. **商品同步 + 默认单位 + 商品映射**：
   - 可选打开 `products` 定时同步，或先 `sync-run <channelId> --resource products` 手拉一次；需要从渠道商品建主数据时先核对 `default-uom-get` / `default-uom-set`（常见 `EA`）；
   - 转[商品映射工作台](mapping-products.md)完成配对或建主数据。
4. **库存同步 + 库存推送策略**：
   - 查 `sync-list <channelId>` 看 `inventory` 的 `paramsSchema` 和 `optionsDictionary`；
   - 若有动态目标位置字段（如 Shopify Location），先调 `sync-options <channelId> --resource inventory --field <field>` 获取真实 Location ID 并让用户确认，切勿停留在默认/空值；
   - 保存 `sync-set` 后再按需调 `sync-run`；
   - 商品级预留/比例/停推通过 `push-policy-list` / `push-policy-set` 维护（未关联仓库货号的新配对默认停推，补仓后需手动打开）。
5. **履约规则与订单处理策略**：配置准入规则与自动/人工确认策略（见第 4 节），调整后对已有搁置单执行 `recalc-held`。
6. **配送原文认领**：若有待认领原文，转[配送映射](mapping-matrices.md)认领或配置兜底。
7. **发货同步**：查 `writeback-get <channelId>`，0-1 保持 `enabled=true`；仅当 `notifyCustomerSupported=true` 且用户明确要求通知买家时才开 `notifyCustomer`。
8. **渠道启用**：确认以上项及下游仓库（地点能力 + 分仓规则）准备就绪后，执行 `channels set-active <channelId> --data '{"active":true}' --yes`。

## 第 3 节 同步控制与库存推送策略命令

```bash
# 1. 查全部资源与 paramsSchema
oms connections channels sync-list <channelId>

# 2. 若某资源 optionsDictionary 非空，查动态字段选项
oms connections channels sync-options <channelId> --resource inventory --field <字段名>

# 3. 保存周期与专属字段（fields 中传 null 可清空该字段）
oms connections channels sync-set <channelId> --resource orders --data '{"enabled":true,"intervalSeconds":900}' --preview
oms connections channels sync-set <channelId> --resource orders --data '{"enabled":true,"intervalSeconds":900}' --yes

# 4. 立即执行 / 查运行日志 / 查逐条明细 / 重置全量（高危）
oms connections channels sync-run <channelId> --resource products --yes
oms connections channels sync-runs <channelId> --resource orders --limit 10
oms connections channels sync-run-items <channelId> <runId> --resource orders --limit 50
oms connections channels sync-reset-full <channelId> --resource orders --preview

# 5. 默认零售商与默认单位
oms connections channels default-retailer-get <channelId>
oms connections channels default-retailer-set <channelId> --data '{"retailerId":"<零售商ID>"}' --yes
oms connections channels default-uom-get <channelId>
oms connections channels default-uom-set <channelId> --data '{"defaultUom":"EA"}' --yes

# 6. 库存同步策略（CLI 自动保留每条未改动的其余旋钮，不会误抹原预留）
oms connections channels push-policy-list <channelId> --keyword <SKU> --size 20
oms connections channels push-policy-set <channelId> --data '{"channelListingIds":["<id1>"],"pushEnabled":true,"reserveMode":"ABSOLUTE","reserveValue":5,"syncRatio":100}' --preview
oms connections channels push-policy-set <channelId> --data '{"channelListingIds":["<id1>"],"reset":true}' --yes
```

注意：`reserveMode="PERCENT"` 时 `reserveValue` 是 `0` 到 `1` 的小数（如 `0.1` 表示预留 10%）；`syncRatio` 是 `0` 到 `500` 的整数百分比；`lowStockThreshold` 接受大于 0 的正数（支持小数，`null` 表示继承商户默认低库存阈值）。

## 第 4 节 履约规则（8 条内置契约 + 插件动态规则）

多条启用的准入规则按**全部同时满足**评估，任一不通过即搁置（`HELD`）。

```bash
oms connections channels rule-list <channelId>
oms connections channels rule-options <channelId> --rule TAG_FILTER
oms connections channels rule-set <channelId> --rule FINANCIAL_STATUS --data '{"enabled":true,"params":{"allowedStatuses":["paid"]}}' --preview
oms connections channels rule-set <channelId> --rule FINANCIAL_STATUS --data '{"enabled":true,"params":{"allowedStatuses":["paid"]}}' --yes
oms connections channels rule-delete <channelId> --rule COUNTRY --yes

# 订单变更决定方式（MANUAL | AUTOMATIC）与地址变更自动取消出库单
oms connections channels order-settings-get <channelId>
oms connections channels order-settings-set <channelId> --data '{"orderChangeDecisionMode":"MANUAL","addressChangeAutoCancelOb":false}' --yes

# 改完规则后重算本渠道被搁置（CONFIRMED + HELD）订单，每批最多 200 单
oms connections channels recalc-held <channelId> --preview
oms connections channels recalc-held <channelId> --yes
oms connections channels recalc-status <taskId>

# 查询指定主商品变体在本渠道因缺单位换算（UOM）被搁置的订单数
oms connections channels uom-held-counts <channelId> --variant-ids <variantId1>,<variantId2>
```

### 8 条内置规则精确 `params` 契约（后端 `paramsSchema` 为 null，按此表填写）

| `ruleCode` | 范围 | 语义 | `params` 结构与合法取值 |
|---|---|---|---|
| `FINANCIAL_STATUS` | `ORDER` | 仅放行指定付款状态（0-1 推荐仅 `["paid"]`） | `{"allowedStatuses":["paid"\|"partially_paid"\|"pending"\|"partially_refunded"\|"refunded"\|"voided"]}` |
| `COUNTRY` | `ORDER` | 收货国家黑白名单（ISO 3166-1 两位大写国码） | `{"mode":"BLACKLIST"\|"WHITELIST","countries":["US","CA"]}` |
| `CURRENCY` | `ORDER` | 仅放行指定币种（三位大写币种码） | `{"allowedCurrencies":["USD","EUR"]}` |
| `TAG_FILTER` | `ORDER` | 订单标签匹配（不区分大小写；候选见 `rule-options --rule TAG_FILTER`） | `{"mode":"ANY"\|"ALL"\|"NONE","tags":["vip","rush"]}` |
| `PRODUCT_FILTER` | `LINE` | 按已配对 OMS 主商品变体 ID 过滤（未配对行不命中黑名单、但会被白名单处置）；每组 `variantIds` 不可为空，`ONLY` 仅允许 1 组 | `{"mode":"EXCLUDE"\|"ONLY","groups":[{"variantIds":["<variantId>"],"onHit":"SKIP_LINE"\|"HOLD_ORDER"}]}` |
| `REQUIRES_SHIPPING` | `LINE` | 过滤数字/虚拟/礼品卡商品（**高危**：关闭会发仓物理发货，0-1 保持 `true`） | `{}`（仅控制 `enabled`） |
| `SOURCE_FULFILLED` | `LINE` | 过滤平台已发货行（**高危**：关闭可能重复发货，0-1 保持 `true`） | `{}`（仅控制 `enabled`） |
| `AUTO_CREATE_FULFILLMENT_COMMITMENT` | `ORDER` | 准入通过后自动建立履约承诺（`true`=自动确认，`false`=人工选批次确认） | `{}`（仅控制 `enabled`） |

**插件动态规则**（`ruleSource="PLUGIN"`）：严格按 `rule-list` 返回的 `paramsSchema` 构造 `params`；若 `optionsDictionary` 非空，先调 `rule-options <channelId> --rule <ruleCode>` 取候选值。

## 第 5 节 发货同步与总闸启停

```bash
oms connections channels writeback-get <channelId>
oms connections channels writeback-set <channelId> --data '{"enabled":true}' --yes
oms connections channels writeback-set <channelId> --data '{"notifyCustomer":true}' --preview
oms connections channels writeback-failed <channelId> --page 1 --size 20

oms connections channels set-active <channelId> --data '{"active":true}' --yes
oms connections channels set-active <channelId> --data '{"active":false}' --preview
```

- 发货回传是**双闸**：渠道 `ACTIVE` 且 `writeback.enabled=true` 才会写回；`DETACHED` 或上游失效期间（`inactiveSource="SYSTEM"`）开关被锁，`channels set-active` 也会预检并提示先通过 `authLink` 重连。
- 查出 `writeback-failed` 失败单后，按[销售订单履约与变更](sales-fulfillment.md)到单据履约记录排查原因并 `resync`，不要重复登记发货。
- **高危红线**：关闭 `REQUIRES_SHIPPING` / `SOURCE_FULFILLED`、执行 `recalc-held`、关闭发货回写、开启 `notifyCustomer`、停用渠道（`set-active` 传 `active:false`）或 `sync-reset-full` 均会返回 `risk: "high"`；**即使首轮要求「直接执行」，也必须先 `--preview` 并停下来等用户新一轮明确确认，绝不在同一轮直接加 `--yes`**。

## 第 6 节 高频排障速查

| 现象 | 排查顺序 |
|---|---|
| 店里下单后 OMS 没进单 | 1) `channels get` 看授权、`CHANNEL_ACTIVATION`、`ORDER_SYNC`；2) `sync-list` 看 `orders.enabled` 与 `syncStartDate`；3) `sync-runs --resource orders` 看报错；4) 测试单不走定时同步，改走 `sales-orders import`。 |
| 订单进来了但停在「无需履约 / HELD」 | 1) `rule-list` 核对 `FINANCIAL_STATUS` / `COUNTRY` / `CURRENCY` / `TAG_FILTER` / 插件规则；2) 调规则后跑 `recalc-held` 放行。 |
| 库存没推回店铺或数字不对 | 1) `channels get` 看 `CHANNEL_ACTIVATION` 与 `INVENTORY_SYNC`；2) `sync-list` 看 `inventory` 开关与目标 Location；3) `push-policy-list` 查该 SKU 是否已配对、`pushEnabled` 是否开启及预留/比例；4) 核对仓库的 `sellableEnabled` 开关。 |
| 仓库发完货店铺没收到运单号 | 1) `writeback-get` 看 `enabled` 与 `stats.failed`；2) `channels get` 看渠道是否 `ACTIVE` 且未断开；3) `writeback-failed` 拉失败订单查原因。 |
