# ItemShip 承运商连接专题

通用四步清单与总闸操作见[承运商账号连接](connections-carrier.md)；本页仅记录 ItemShip（`pluginCode: itemship`，`pluginType: LOGISTICS`）特有的授权准备、目录拆分、专属参数与面单/轨迹边界。

## 第 1 节 接入与授权特征

- **多实例**：支持同一商户接入多个 ItemShip 应用（如测试与正式各一条，或不同主体各一条），安装时以不同 `displayName` 区分，各连接账号与运单互不干扰。
- **单段式装机（`setupUrl`）**：须通过 OMS 接入向导内嵌窗口打开 `/install-setup`（依赖 `installationCode` 与一次性 `setupToken`，不可脱离 OMS 独立访问），填入一把 **ItemShip API Key**（测试 `ship_test_...` / 正式 `ship_live_...`）。提交顺序为：先调 ItemShip 账号列表验真 → 回调 OMS 换取正式凭证 → AES-256-GCM 加密落库（页面仅展示尾 4 位 `****xxxx`）→ 自动触发首次目录同步并登记轨迹定时任务。
- **API Key 必选权限（6 项）**：在 ItemShip 后台「应用」创建 API Key 时必须勾选 `carrier-accounts:read`、`shipments:read`、`shipments:write`、`labels:read`、`labels:write`、`tracking:read`；密钥无效返回 `TOKEN_REJECTED`，缺权限返回 HTTP 403。
- **测试应用与正式应用**：测试应用仅同步平台测试账号（如 `Item Virtual Carrier`）并出免费测试面单；正式应用使用真实承运商账号，从 ItemShip 预付款余额扣费。API Key 仅在创建它的对应 ItemShip 部署环境有效（预发与正式域名独立）。
- **凭证轮换与抽屉边界**：连接中心「接入与授权」抽屉为只读，**不支持抽屉重授权**；但 ItemShip 在 OMS 侧边栏提供专属菜单页**「连接配置」**（`/config`），可**原地更换 API Key**（无需卸载重装，旧 Key 立即失效，保存后自动重拉目录并补登轨迹任务）。卸载连接时会立即清除密文并置为 `DISCONNECTED`。

## 第 2 节 同步资源与专属参数

### 目录同步与拉取特征

- **触发时机**：装机完成与更换 API Key 时插件主动通知 OMS 立即拉取；日常由 OMS 每日定时同步兜底；也可随时用 `oms connections carriers catalog-sync <installationCode> --yes` 或插件「连接配置」页「立即同步」触发。
- **账号过滤**：仅拉回已授权给当前商户、已启用、且与 API Key 所属应用模式（测试/正式）一致的账号；**名下未开启任何运输服务的账号会被直接跳过**。
- **按承运商牌子拆分账户**：为兼容 EasyPost / ShipEngine 等多牌子聚合账号，插件统一按「ItemShip 账号 × 承运商牌子」拆为一对一的 OMS 发货账户，`externalAccountId` 为 `<accountId>:<BRAND>`，`accountNo` 为平台永久账号编码（如 `UPS-4721`）。多牌子账号显示为 `<别名> · <承运商名>`；单牌子同样带牌子后缀，后续加开新牌子不影响既有账户配置。
- **承运商建档与面单格式**：`UPS`、`FEDEX`、`USPS`、`AMAZON` 直接匹配 OMS 内置承运商；OMS 未内置的牌子自动建为自定义承运商（含 `VIRTUAL` → `Item Virtual Carrier`、`ROADIE`、`SMARTKARGO`、`SEKO`、`VEHO`，新牌子回退大写编码）。面单固定 4×6 英寸，`PDF` 上报为 `PDF_4X6`，`PNG` 与 `ZPL` 原样上报。
- **服务去重与档位建议**：跨账号同一服务按蛇形 `serviceCode` 去重，并按以下优先序关键词匹配服务码与展示名给出**建议档位**（不覆盖商户人工修改，未命中交 `null` 待认领）：
  - `NEXT_DAY`（`AIR`）：`next_day` / `overnight` / `nextday` / `1_day` / `one_day`
  - `TWO_DAY`（`AIR`）：`2_day` / `two_day` / `second_day` / `2nd_day` / `2day`
  - `GROUND`（`GROUND`）：`ground` / `home_delivery` / `surepost` / `smartpost` / `parcel_select`
  - `ECONOMY`（`UNKNOWN`）：`economy` / `media_mail` / `first_class` / `saver` / `standard` / `select`
  - `EXPRESS`（`AIR`）：`express` / `priority` / `expedited` / `worldwide`

### 插件专属配置（仅在侧边栏「连接配置」页维护）

- **`residentialByDefault`**（默认 `false`）：收件地址未声明住宅/商业属性时的默认询价口径。运单已标明的以运单为准；未标明时（电商渠道订单大多缺失）`true` 按住宅加收住宅附加费询价、`false` 按商业询价。须先保存 API Key 后方可切换，修改仅影响后续询价，无需重拉目录。

## 第 3 节 专属规则、回写与能力边界

- **账户管理与服务归档位**：目录入库后用 `oms mappings carriers services --installation <installationCode> --tier unclaimed` 与 `oms mappings carriers set-tier` 完成归档位；单账户别名、启停及单账户服务开关通过 `oms carriers accounts`、`account-set-enabled`、`service-set-enabled` 维护。
- **寄件区域与入参限制**：仅支持**美国本土**小包裹寄件（`country` 须为 `US`，`state` 须为 2 位大写州码，非美地址由上游拒绝并返回 `UPSTREAM_REJECTED`）；重量支持 `KG`/`LB`/`OZ`/`G`，尺寸支持 `IN`/`CM`（均须正数）；签收选项仅支持 `SIGNATURE`（→ `STANDARD`）与 `ADULT_SIGNATURE`（→ `ADULT`）。
- **询价、买面单与多件拆单**：
  - 询价固定关闭上游同服务去重（`cheapestPerService: false`），保留所有候选账户报价供 OMS 挑选；报价挂在 ItemShip 运单上，有效期 **24 小时**（`rateToken` 格式 `<shipmentId>:<rateId>`）。
  - 面单不提供公开下载链接（`labelUrl: null`），插件带密钥下载后以 Base64 字节交付。一票多件时 ItemShip 返回合成文件（多页 PDF / 拼接 ZPL / 竖拼 PNG），插件按件数拆回逐件面单；若 PDF 页数或 ZPL 段数与件数不一致，或 PNG 高度不能被件数整除，则降级为每件附完整文件，避免错贴。
  - 买单按运单状态保证幂等：同 `rateId` 重试直接交回已购面单（沿用原格式，不重复扣费）；该运单已用其他报价买过则拒绝并需重新询价；承运商处理中（`PURCHASING`）返回 `UPSTREAM_PENDING` 待 OMS 稍后按同幂等键重试。平台账号面单均标为 `refundable: true`。
- **作废面单**：当场确认返回 `COMPLETED` 并立即停止轨迹跟踪；承运商异步处理返回 `PENDING`；已揽收或不支持作废返回 `REJECTED` 及上游英文原因。
- **轨迹自动跟进与手动刷新**：装机自动登记定时任务 `sync-tracking`，按连接编码错峰**每 30 分钟**轮询一次（单轮最多 200 张，最久未查优先）；到达 `DELIVERED` / `RETURN_TO_SENDER`（`RETURNED`）/ `CANCELLED` / `VOIDED` 或购单满 **60 天**（`NO_INFO_TIMEOUT` / `NO_PROGRESS_TIMEOUT`）自动停止。手动刷新限 5 并发（距上次刷新超 15 分钟会向承运商重取）。一票多件各子单共享整票轨迹；**子单号依赖本插件购单记录反查**（上游搜索仅认主单号），非本插件购买的子单无法定位。

## 第 4 节 推荐基线与常见坑点

### 推荐开通基线

```bash
oms connections install --data '{"pluginCode":"itemship","displayName":"ItemShip US Live"}' --yes
# 未完成装机向导时可重取授权入口：oms connections setup-url <installationCode> --yes
oms connections verify <installationCode>
oms connections carriers catalog-status <installationCode>
oms mappings carriers services --installation <installationCode> --tier unclaimed
oms connections carriers set-active <installationCode> --data '{"active":true}' --yes
```

建议先用测试应用（`ship_test_...`）接入一条测试连接，用 `Item Virtual Carrier` 跑通询价、买单、一票多件拆单与作废，再接正式连接。

### 常见坑点

1. **同步后 0 个账号或缺少预期账号**：确认 ItemShip 后台该账号已授权、处于启用状态、与 API Key 所属应用的测试/正式模式一致，且**至少开启了 1 项服务**；调整后执行 `oms connections carriers catalog-sync <installationCode> --yes`。
2. **装机校验通过，但询价/买单/查轨迹报 403**：装机验真仅调用 `carrier-accounts:read`，漏勾 `shipments:*` / `labels:*` / `tracking:read` 会在实际交易时报错；补齐权限或新建 API Key 后到侧边栏「连接配置」页原地替换即可。
3. **B2C 订单询价低于实际扣费**：默认 `residentialByDefault=false` 按商业地址询价，渠道订单未带住宅标记时会漏算住宅附加费；个人收件为主的商户须在「连接配置」页开启该开关。
4. **报价过期或换报价重买失败**：`rateToken` 24 小时失效，且同一 ItemShip 运单只能购买一次；更换报价须重新询价。
5. **跨环境混用 API Key**：预发与正式 ItemShip 域名独立，在测试环境创建的 Key 无法用于正式环境部署（反之亦然），校验必报 `TOKEN_REJECTED`。
6. **PDF 尺寸固定 4×6 且无公网直链**：ItemShip 仅输出 4×6 面单且需鉴权下载，打印模板依赖普通信纸尺寸或外部 URL 时须改用 OMS 托管面单文件或切换 `ZPL` / `PNG`。
