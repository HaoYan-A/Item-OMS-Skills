# UNIS 专题（`unis`）

本页只覆盖 UNIS 外部仓储插件特有的认证、同步参数、能力边界与避坑点；通用 12 项清单、商品/配送映射与开关流程见[仓库连接](connections-warehouse.md)。

## 第 1 节 接入与授权特征

- **基本信息**：`pluginCode=unis`，`pluginType=FULFILLMENT`，支持多实例（`multiInstance=true`）；装机页 `/install-setup` 内嵌在 OMS 连接中心向导中（`setup-url` 返回托管入口），依赖主站注入登录态，不可裸开。
- **双平台认证（装机时二选一）**：
  - **UNIS 平台（`UNIS`）**：在 UNIS 后台进入 *Modules → Foundation Data → Account Data Sync → Account Data Sync Authorization Code*，新建并启用（`ACTIVE`）对应客户与仓库的记录，复制 **Authorization Code**（1–255 字符）到装机页校验绑定（公司编码固定 `LT`）。
  - **SaaS 平台（`SAAS`）**：输入 SaaS 账号密码，依次选择账号有权的公司 → 客户组织 → 仓库（仓库范围取决于登录账号在该公司的权限，非客户级 Authorization Code；若插件未配置 `UNIS_SAAS_BASE_URL` 会报 `UNIS_LOGIN_FAILED`）。
- **选仓与不可变约束**：
  - 仅状态为 `Enable` 的仓库允许勾选（默认全选，至少选 1 个）；未选仓不绑定也不参与同步。
  - **无重授权抽屉，绑定后永久只读**：同一实例不可换平台、换客户、换凭据或增减绑定仓；变更主体或扩缩仓库须卸载重装。
  - 同租户同商户下，同一 Authorization Code 或同一「平台 +（SaaS 公司）+ 客户编码」仅允许绑定一个实例（重复报 `SERVICE_AUTHORIZATION_ALREADY_BOUND` / `SERVICE_CUSTOMER_ALREADY_BOUND`）。
- **绑定后自动引导**：装机完成后自动按 `locations → items → inventory` 串行跑一轮首轮引导同步，写入各资源默认定时配置与出入库默认起始时间（当天 `00:00:00.000Z`），并登记 OMS 定时任务。

## 第 2 节 同步资源与专属参数

本插件**不支持 Webhook**，全部数据通过定时轮询与手动触发拉取（仓库连接无 `sync-options`）。

| `resourceType` | 默认开关与周期 | 合法 `intervalSeconds` 预设 | 专属 `fields` 与水位特征 |
|---|---|---|---|
| `locations` | 仅手动（无排期） | 不支持 `sync-set`（报 `SYNC_SETTINGS_UNSUPPORTED`） | 无专属参数；实时拉绑定仓目录与地址，不缓存、`PARTIAL` 不清理缺席仓；仅映射 `Enable→ACTIVE`、`Disable/Disabled→INACTIVE`；不支持 `sync-reset-full` |
| `items` | 开启 / `86400` 秒（每天 00:00 UTC） | `3600`、`86400`、`604800` | 无专属参数；前置需 `locations` 至少 `success`/`partial`；首轮全量（支持页断点续跑）后落 `max(updatedWhen)-10min` 增量水位；支持 `sync-reset-full` |
| `inventory` | 开启 / `3600` 秒（每小时整点 UTC） | `3600`、`86400`、`604800` | 无专属参数；前置需 `items` 至少 `success`/`partial`；按 Item 级 `availableQty` 逐仓提全量快照（含零库存，按货主/品质/批次/SN/效期分维度，单仓上限 10 万行）；不支持 `sync-reset-full` |
| `outbound_orders` | 开启 / `900` 秒（每 15 分钟） | `300`、`600`、`900`、`1800`、`3600`、`21600`、`86400` | `fields.startDateTime`（必带时区偏移 ISO8601，如 `2026-05-01T00:00:00Z`；传 `null` 重置为当天 UTC 零点）；单次运行依次跑 **DN（订单快照+状态事件）→ DC（发货确认，缺单自动补 DN 快照）**，逐仓水位带 10 分钟重叠窗；改 `startDateTime` 或 `sync-reset-full` 同事务清双阶段水位 |
| `inbound_orders` | **关闭** / `900` 秒（每 15 分钟） | `300`、`600`、`900`、`1800`、`3600`、`21600`、`86400` | `fields.startDateTime`（同上）；单次运行依次跑 **RN（入库单快照，增量外加 `createdWhen` 补扫）→ RC（收货确认，补入 `GoodsType`/实收品质明细，需本轮或历史 RN 曾达 `success`/`partial`）**；改 `startDateTime` 或 `sync-reset-full` 清双阶段水位 |

> `sync-set` 传入非预设 `intervalSeconds` 会报 `SYNC_INTERVAL_PRESET`；手动 `sync-run` 不受定时开关 `enabled=false` 限制。

## 第 3 节 专属规则、回写与能力边界

- **商品推送（`PRODUCT_PUSH`）**：**不支持**（未提供商品上推能力），清单中该项自动标 `NOT_APPLICABLE`；商品须在 UNIS 维护后由 `items` 同步至 OMS。
- **商品覆盖口径**：manifest 声明 `itemLocationCoverage=ALL`，同步入 OMS 的商品自动覆盖本安装下的全部已绑定仓库。
- **库存过账与收货确认口径**：manifest 未声明定制策略，OMS 采用默认口径——库存按 `EVENTUAL`（非原子过账，OMS 仍按自身占用计算可售量；迟到发货入账后 OMS 可触发 `inventory.sync.trigger.v1` 催跑即时库存快照收敛），收货确认按 `OMS` 口径基于入库同步快照生成。
- **出库能力与动作门控**：
  - 仅提供 **创建 DN（`fulfillment.outbound.create.v1`）**、**只读全量核实（`fulfillment.outbound.lookup.v1`）**、**同步撤单（`fulfillment.outbound.cancel.v1`）**，并额外提供货主候选（`partner.title.list.v1`）与承运商候选（`logistics.carrier.list.v1`）。
  - **不支持**：出库改单、挂起/恢复、追加出库附件（面单/BOL/装箱单）、入库单下发（建/改/撤 RN）与任何 Webhook。
  - manifest 未声明 `outboundActionPolicy`（无前端/后端额外作业阶段白名单限制）：撤单直接发往 UNIS，已取消响应（`already been canceled`）幂等折为成功；UNIS 处于不可撤阶段时由上游返回 400 拒撤并原样透传原因，OMS 保持原状态。
- **出库下发核心字段约束**：
  - 幂等键 `ReferenceNo = omsOrderNo`，重下（`dispatchAttempt > 1`）追加 `-R{N}`，**总长上限 50 字符**（超长拒单 `REFERENCE_NO_TOO_LONG`）。
  - 必填：`shipTo` 地址（`MISSING_SHIP_TO`）、SKU（优先 `warehouseSku`，`MISSING_SKU`）；运费条款 `THREE_RD`（映射 `TP`）时必填 `shippingAccountNo`（`MISSING_SHIPPING_ACCOUNT`）。
  - 小包裹承运商白名单仅限 `FedEx / USPS / UPS / DHL / Endicia`：表外承运商（且非 `LTL/TL + SCAC`）会去掉 `CarrierName` 照常下发、交仓库自选，并回传 `dispatch_warning`；`LTL/TL` 缺 SCAC 兜底 `UNKN`。

## 第 4 节 推荐基线与常见坑点

### 推荐基线

```bash
# 1. 安装后在 OMS 连接中心向导完成 /install-setup 绑定，再验真并检查首轮引导结果
oms connections install --data '{"pluginCode":"unis","displayName":"UNIS US"}' --yes
oms connections verify <installationCode>
oms connections warehouses get <installationCode>
oms connections warehouses sync-list <installationCode>

# 2. 按需设置出库起始时间，并开启入库单同步（注意资源码为 inbound_orders 且时间必带时区偏移）
oms connections warehouses sync-set <installationCode> --resource outbound_orders \
  --data '{"enabled":true,"intervalSeconds":900,"fields":{"startDateTime":"2026-05-01T00:00:00Z"}}' --yes
oms connections warehouses sync-set <installationCode> --resource inbound_orders \
  --data '{"enabled":true,"intervalSeconds":900,"fields":{"startDateTime":"2026-05-01T00:00:00Z"}}' --yes

# 3. 补齐映射并开启仓库开关后开闸（高危操作先 --preview）
oms connections warehouses switches-set <locationId> \
  --data '{"fulfillableEnabled":true,"sellableEnabled":true,"receivableEnabled":true,"inventoryTracked":true}' --yes
oms connections warehouses set-active <installationCode> --data '{"active":true}' --yes
```

### 常见坑点

1. **入库同步依赖仓库有效 IANA `timeZone`**：`inbound_orders` 默认关闭；任一绑定仓在 UNIS 目录中缺少合法 `timeZone` 会导致整轮入库同步失败（拒绝猜测时区）。
2. **`startDateTime` 缺时区偏移被拒，且单据失败不靠自动重试**：修改 `startDateTime` 必须带 `Z` 或 `±HH:MM`（否则报 `SYNC_START_OFFSET_REQUIRED`）；同步中遇到坏单或 OMS 拒收会记失败明细并继续推进水位，数据修复后需把 `startDateTime` 调早或执行 `sync-reset-full` 重放。
3. **库存报表列映射与连续超时归零风险**：UNIS 库存按客户报表 `fieldMapping` 解析 `availableQty` 与 `uom`，缺失会报 `UNIS_INVENTORY_CONFIG_MISSING_QTY` / `UOM`；若某仓拉取连续 3 页超时会提前提交已收集行（甚至空快照），可能导致未扫到的库存被全量快照归零，发现超时明细后须及时补跑 `sync-run --resource inventory`。
4. **商品页提交失败会继续翻页**：`items` 单页向 OMS 提交失败时，该页商品记失败且断点照常前进，排查修复后须用 `sync-reset-full --resource items` 全量补齐。
5. **查看 DC 发货票与 RC 收货明细须进插件「同步日志」页**：连接中心 `sync-run-items` 对出入库仅返回 `orders` 阶段明细；发货票（DC）、收货确认（RC）与原始回执 JSON 留在插件菜单 `/sync-logs` 中按仓库和阶段子类型查询。
6. **严防长单号撞 50 字符与非白名单小包裹承运商**：重下追加 `-R{N}` 超 50 字符会直接拒单；非 `FedEx/USPS/UPS/DHL/Endicia` 小包裹单会由仓库自选承运商并在出库单挂下发警告。
