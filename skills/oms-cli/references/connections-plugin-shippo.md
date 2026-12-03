# Shippo 承运商账号专题

通用接入顺序与四项清单见[承运商账号连接](connections-carrier.md)，本页只补充 `shippo` 插件特有的令牌授权、目录拉取、面单/作废/轨迹边界与避坑点。

## 第 1 节 接入与授权特征

- **插件标识与多实例**：`pluginCode=shippo`，`pluginType=LOGISTICS`，`multiInstance=true`。同一商户可接入多条 Shippo 连接（例如按公司主体拆分不同 Shippo 账号），各连接的账户目录与轨迹跟踪彼此独立。
- **单段式 API 令牌装机**：无 OAuth 跳转；`install` 后在 OMS 接入向导内嵌装机页（`/install-setup`）填入 Shippo 后台 **Settings → API** 生成的 API Token（切勿要求用户在对话中粘贴明文令牌）。装机顺序为「先调 Shippo `/carrier_accounts` 验真 → 回调 OMS `setup-complete` 换取正式凭证 → AES-256-GCM 加密落库并自动登记账号级 `track_updated` Webhook → 自动触发首轮 OMS 目录同步」；令牌验不通直接报 `TOKEN_REJECTED` 且不落库。
- **统一域名，靠令牌前缀区分测试与正式**：Shippo 无独立沙箱域名，统一请求 `https://api.goshippo.com`（固定头 `SHIPPO-API-VERSION: 2018-02-08`）。`shippo_test_` 开头为测试令牌（可同步账户，买到的是带水印样例面单，Webhook 自动标 `is_test: true`）；`shippo_live_` 开头为正式令牌。
- **支持插件页直接轮换令牌**：与多数承运商需卸载重装换凭据不同，Shippo 菜单「连接配置」（`/config`）支持直接提交新令牌（界面仅展示尾 4 位打码），验真后立即替换旧令牌、为新账号重登记轨迹 Webhook 并触发一次目录同步。
- **所需权限与卸载清理**：`requiredScopes` 为 `carrier.shippingcatalog.sync.v1`、`shipping.tracking.sync.v1`；卸载时立即清除令牌密文置为 `DISCONNECTED` 并软删该连接全部轨迹记录。

## 第 2 节 同步资源与专属参数

Shippo 属于承运商连接，无渠道/仓库式 `syncResources` 表单；装机、换令牌与插件页「立即同步」均会异步通知 OMS 拉取目录，OMS 另每天自动拉取一轮，也可通过 `oms connections carriers catalog-sync` 同步等待结果。

- **全量分页与原子口径**：拉取 `GET /carrier_accounts?service_levels=true&results=100` 全部分页（单页 100 条、硬上限 100 页、单次请求 20 秒超时）。任一页失败即整次抛出 `UPSTREAM_RETRYABLE`，绝不返回半份快照误判账户下架；Shippo 中 `active=false` 的账户上报为 `sourceStatus=UNAVAILABLE`，其服务关系照常上报。
- **承运商主数据覆盖与跳过清单**：内置 61 个 Shippo 承运商编码映射（含特殊归并：`fastway_australia` 归 `ARAMEX`，西班牙邮政自连 `correos_espana` 与 Shippo 自有 `correos` 均归 `CORREOS_ESPANA`，额外收录 `couriersplease`）。OMS 主数据未收录的承运商会被整账户跳过，记录到插件配置页的「未同步承运商」提示清单，不阻断其余账户同步。
- **多账户自动区分命名**：Shippo API 会对 `account_id` 打码（自有合同账号为 `****`）。当同一承运商下存在多个账户时，插件按优先级拼接 `externalName`：`metadata`（Shippo 后台自定义名）→ `Shippo` / `Own`（折扣与自有混挂时）→ `object_id` 前 6 位。
- **服务档位自动建议**：按服务 `token` 与 `name` 关键词自上而下匹配推荐档位（优先级：`NEXT_DAY` > `TWO_DAY` > `GROUND` > `ECONOMY` > `EXPRESS`）与运输方式（`AIR` / `GROUND` / `UNKNOWN`）；无法识别则留空进入 OMS「待归」（`unclaimed`），且后续同步不会覆盖商户在 OMS 手动指定的档位。
- **插件专属参数——默认住宅地址开关（`residentialByDefault`）**：仅在插件「连接配置」页设置，**默认关闭（按商业地址询价）**。运单收件地址明确标了住宅/商业时以运单为准；未标明时（渠道订单大多不带）按该开关兜底，仅影响后续询价，不影响目录。

## 第 3 节 专属规则、回写与能力边界

插件提供 6 项能力：`logistics.shippingcatalog.list.v1`、`logistics.shipment.rate.v1`、`logistics.shipment.buy.v1`、`logistics.shipment.void.v1`、`logistics.shipment.track.v1`、`logistics.tracking.request.v1`。

- **账户管理与服务归档**：同连接下所有发货账户共享服务档位归属（`oms mappings carriers services` / `set-tier`）；单账户别名、账户启停及单账户服务开关在 `oms carriers accounts` / `account-set-enabled` / `service-set-enabled` 维护。Shippo 统一支持 `PDF_4X6`（默认）、`PDF`、`PNG`、`ZPL`（上游传 `ZPLII`）四种面单格式。
- **询价与买面单限制**：
  - Shippo 买面单强校验地址 `name`（仅填 `company` 能询价但买单会被拒），插件自动将空 `name` 回退为 `company`；两者均空仍会被上游拒绝。
  - 签收要求仅映射 `SIGNATURE`（`STANDARD`）与 `ADULT_SIGNATURE`（`ADULT`），其余不传。
  - Shippo 不返回报价过期时刻（官方口径 7 天内可买）；买单前按 `rateToken` 复用已成功交易保证幂等，若交易在 `QUEUED`/`WAITING` 则返回 `UPSTREAM_PENDING` 需稍后重试。
  - **多件报价失败不可复购**：一票多件的同一报价一旦有失败交易，Shippo 禁止再次购买该报价，插件会直接回传首次失败原因并要求重新询价（单件允许原报价重试）。
- **作废与退款边界**：
  - **Shippo 折扣账号（`is_shippo_account=true`）**：`refundable=true`，调用 `/refunds` 退款，映射为 `COMPLETED`、`PENDING`（承运商最长 14 天确认）或 `REJECTED`（已扫描/超期/已退等）。
  - **商户自有合同账号（`is_shippo_account=false`）**：`refundable=false`，Shippo 不经手邮资；作废直接返回 `MARKED_ONLY`（OMS 标作废，退费须商户自行联系承运商）。
  - **多件作废全有或全无**：逐件申请退款，任一件被拒则整票返回 `REJECTED` 并列出未退成的交易 ID，不清空整票运单号，避免仍有效的面单失联。
- **轨迹自动跟进（Webhook + 定时轮询双通道）**：买单成功即建跟踪行，作废非 `REJECTED` 自动标 `VOIDED` 停跟。单件 `track_updated` 推送即时结算上报，多件推送则触发立即整票重查；兜底轮询每 3 小时（±15 分钟）查一次，有变更即上报、无变更每 24 小时心跳上报一次。单连接默认每小时轨迹查询上限 600 次，遇 429 冷却 15 分钟（此时运单页「立即更新」返回 `DEFERRED` 及下次可查时间）。全包裹终局（`DELIVERED`/`RETURNED`/`LOST`/`CANCELLED`）或连续 30 天无信息/无进展后自动 `STOPPED`，须在运单页点「重新跟踪」（`RESUME`）重置 30 天计时；已作废面单不可恢复。

## 第 4 节 推荐基线与常见坑点

### 推荐配置基线

```bash
# 1. 安装并引导用户在 OMS 接入向导填写 shippo_live_... 令牌（重取向导链接用 setup-url）
oms connections install --data '{"pluginCode":"shippo","displayName":"Shippo US"}' --yes
oms connections setup-url <installationCode> --yes
oms connections verify <installationCode>

# 2. 核对目录同步（若刚在 Shippo 增删账号，立刻同步一次）
oms connections carriers get <installationCode>
oms connections carriers catalog-status <installationCode>
oms connections carriers catalog-sync <installationCode> --yes

# 3. 清理待归档运输服务，并按需在承运商页停用不需要参与比价的折扣/自有账号
oms mappings carriers services --installation <installationCode> --tier unclaimed
oms mappings carriers set-tier <serviceId> --installation <installationCode> --data '{"source":"MERCHANT","deliveryServiceId":"<tierId>"}' --yes
oms carriers accounts <carrierId>

# 4. 全部核对完毕后再开闸（停用前务必 --preview）
oms connections carriers set-active <installationCode> --data '{"active":true}' --yes
```

- 以 B2C 寄送个人包裹为主时，务必提醒用户在插件「连接配置」页打开「收件地址没标明类型时按住宅地址询价」（`residentialByDefault`）。

### 常见坑点

1. **误用 `shippo_test_` 测试令牌上线**：因无独立沙箱域名，测试令牌同样能验真、同步账户并买单，但产出的是带水印样例面单；直接去插件「连接配置」页替换为 `shippo_live_` 令牌保存即可，无需卸载重装。
2. **同承运商折扣账号与自有账号混选**：`account_id` 被打码，建议先在 Shippo 后台给账号起名（`metadata`）再同步，并用 `oms carriers account-set-enabled` 关掉不用的账号；注意自有账号面单作废仅 `MARKED_ONLY`，不会由 Shippo 自动退邮资。
3. **B2C 报价偏低与实际扣费不符**：`residentialByDefault` 默认关闭，渠道订单通常不带住宅标记，未开启时会按商业地址报价，导致实际结算被承运商补收住宅附加费。
4. **Shippo 已有承运商账号但 OMS 里找不到**：先检查插件「连接配置」页是否列出 `unmappedCarriers`（OMS 承运商主数据未收录，需补齐主数据后再跑 `catalog-sync`）；若同步到 0 个账户，则是 Shippo 后台尚未绑定承运商账号。
5. **多件购单失败反复重试同一报价 / 多件部分作废被拒**：多件购单失败后不能复用原报价，须重新询价再买；多件作废报 `REJECTED` 且提示部分成功时，须按报错中的交易 ID 到 Shippo 或承运商后台手动处理剩余包裹。
6. **轨迹 30 天后停更或「立即更新」被延后**：超 30 天无进展会自动停跟，点击「立即更新」会报 `PARCEL_TRACKING_STOPPED`，改用「重新跟踪」即可；若返回 `DEFERRED`（`QUOTA_EXCEEDED`），说明触发每小时 600 次额度或 429 冷却，等待提示时间后自动恢复。
