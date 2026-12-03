# UPS 承运商连接专题

返回通用流程：[承运商账号连接](connections-carrier.md)。本文只说明 `ups` 插件特有的开发者凭据准备、静态目录结构、买面单与轨迹能力边界及避坑要点。

## 第 1 节 接入与授权特征

- **插件标识与多实例**：`pluginCode=ups`，`pluginType=LOGISTICS`，`multiInstance=true`。同一商户可接入多套 UPS 开发者凭据（如不同主体各建一条连接），凭据、账号与轨迹限额彼此独立。
- **凭据准备与鉴权方式**：在 UPS 开发者门户（`developer.ups.com`）创建应用获取 `Client ID` 与 `Client Secret`。插件采用 OAuth 2.0 `client_credentials` 模式换取访问令牌（默认缓存 4 小时，遇 `401` 自动丢弃重换）。沙箱/生产环境（`wwwcie.ups.com` / `onlinetools.ups.com`）为部署级配置，商户侧无切换开关。
- **单段式装机必填项**：打开 OMS 托管装机页（`/install-setup`）时，须一次性提交 `Client ID`、`Client Secret` 以及**至少 1 个 UPS 账号编号（Shipper Number）**。账号编号只做 6 位字母数字格式校验（`^[A-Z0-9]{6}$`，前端自动去空格、转大写并去重）。
- **真验凭据、不验账号**：提交装机或更换凭据时，插件会实时向 UPS 换一次令牌，换不到当场拒存（`CREDENTIALS_REJECTED`）；但 UPS 无账号校验接口，编号打错不会报错，须对照 UPS 后台逐位核对。
- **事后维护能力（无需卸载重装）**：装机后可通过插件菜单「连接配置」（`/config`）直接**轮换凭据**、随时增删账号编号，以及切换默认住宅地址选项。保存新凭据或增删账号后，插件会自动向 OMS 触发一轮目录同步（`carrier.shippingcatalog.sync.v1`）；卸载时会立即清空凭据、软删账号并清除轨迹任务。

## 第 2 节 同步资源与专属参数

- **纯本地装配目录，不调 UPS 接口**：UPS 没有“列出名下账号或可用服务”的 API。目录拉取能力（`logistics.shippingcatalog.list.v1`）直接把插件库内手工登记的账号清单与内置 **33 项 UPS 静态服务表**做笛卡尔积，因此每个账号都会挂出全部 33 项服务（实际可用性由寄收地决定），用不到的服务在 OMS 单账户下逐项关闭即可。
- **账户标识与删除语义**：每个账号的 `externalAccountId` 与 `accountNo` 均为 6 位大写账号编号，**无 `externalName`**（需在 OMS 承运商管理中自定别名）。在配置页移除账号后，OMS 仅将该账户标为外部不可用并保留历史档位映射，重新加回同一编号仍对回原账户；若删空全部账号，将同步出全空目录。
- **33 项内置服务与默认档位建议**（不含 `T0`/`T1` 零担报文码）：

| 服务分组 | 包含编码与数量 | 插件默认建议档位（`deliveryServiceCode`） |
|---|---|---|
| 美国境内 | 8 项：`14`/`01`/`13`、`59`/`02`、`12`、`03`、`75` | `14`/`01`/`13`→`NEXT_DAY`；`59`/`02`→`TWO_DAY`；`12`→`ECONOMY`；`03`→`GROUND`；**`75`（Heavy Goods）无建议** |
| 国际服务 | 11 项：`07`/`54`/`08`/`65`/`74`/`96`/`71`、`11`/`17`/`72`/`70` | 空运特快与国际货运 7 项→`EXPRESS`；`11`/`17`/`72`/`70`→`ECONOMY` |
| Mail Innovations | 6 项：`M2`–`M6`、`M7` | `M2`–`M6`→`ECONOMY`；**`M7`（Returns）无建议** |
| UPS Today（波兰当日达） | 5 项：`82`–`86` | **全部无建议（`null`）** |
| Roadie XD（众包当日达） | 3 项：`C6`–`C8` | **全部无建议（`null`）** |

- **同步触发与待归清理**：装机完成、换凭据或增删账号会自动通知 OMS 异步拉目录，另有 OMS 每日定时同步兜底，也可手动执行 `oms connections carriers catalog-sync <installationCode> --yes`。上述 **10 项无建议服务**同步后会落入「待归」，须全部指定档位或显式标记不归档位才能完成 `DELIVERY_SERVICE_MAPPING`。

## 第 3 节 专属规则、回写与能力边界

- **面单格式限制**：仅支持 **`PNG` 与 `ZPL`**（固定 `4×6` 英寸），**不出 PDF**（请求 `PDF` / `PDF_4X6` 等其余格式一律回落 `PNG`）。面单以 `labelContentBase64` 返回，`labelUrl` 为空。
- **计费、包装与协议价**：
  - 仅支持**寄件方自付**（`BillShipper`，`Type=01`），不支持到付或第三方付费；包装固定按顾客自备包装（`02`）；重量折算为 `LBS`/`KGS` 且最低 `0.1`，尺寸支持 `IN`/`CM`；签收支持 `SIGNATURE`（`DCISType=2`）与 `ADULT_SIGNATURE`（`DCISType=3`）。
  - 询价与下单均开启 `NegotiatedRatesIndicator=Y`，账号有协议价时优先采用协议价并标 `negotiated=true`，否则回落公开牌价。
  - 询价按账号逐个调用（并发上限 3），单账号失败不阻断其余账号返回；报价为现问现算（`expiresAt=null`）。
- **时效询价差异**：同国线路优先调用 `Shoptimeintransit` 以取回 Ground 等非保证时效服务的预计在途工作日，被拒时自动降级 `Shop`；**跨国线路仅调用 `Shop`**（询价不含申报货值），非保证时效服务无 `estimatedDays`。
- **默认住宅地址开关**（连接配置页 `residentialByDefault`，默认 `false`）：运单已明确标注住宅/商业时以运单为准；未标注时按该开关决定是否向 UPS 传 `ResidentialAddressIndicator`（询价与下单使用同一口径；修改该开关不触发目录同步）。
- **买面单幂等占位与当日作废窗口**：
  - 买面单按 `idempotencyKey` **先占位后下单**。仅在 UPS 明确 `4xx` 拒绝时撤占位放行重试；若遇超时、网络中断或落库失败，占位保留以防双重扣费，同一 `idempotencyKey` 重试会报 `UPSTREAM_REJECTED`（结果未知），须先到 UPS 后台核实再**重新询价**生成新幂等键。
  - 作废（`void`）按整票号（`ShipmentIdentificationNumber`）执行，**仅限打单当天作废窗口内且未被揽收扫描**；超窗或已扫（如 `190102`）返回 `REJECTED` 及 UPS 原始说明。
- **轨迹自动跟踪与限流**：
  - 经本连接买的面单自动入库跟踪，后台每 60 秒轮询到期任务，正常每 **3 小时 ±15 分钟**查一次 UPS Track API，仅轨迹/状态变化时上报 OMS（`shipping.tracking.sync.v1`），无变化时每 24 小时发送一次心跳。
  - 单连接默认每小时最多查 **600 个运单号**，超额延后并标 `QUOTA_EXCEEDED`；触发 UPS `429` 时整条连接冷却 15 分钟。
  - 全部包裹到达终局（`DELIVERED`/`RETURNED`/`LOST`/`CANCELLED`）、面单作废（`VOIDED`）或无信息/无进展满 **30 天**后自动停跟。已停跟单据发起「立即更新（`REFRESH`）」会报 `PARCEL_TRACKING_STOPPED`，须改用「重新跟踪（`RESUME`）」（30 天重新起算）。

## 第 4 节 推荐基线与常见坑点

### 推荐接入基线

```bash
# 1. 安装后引导用户在 OMS 装机页填 Client ID、Client Secret 与至少 1 个 6 位账号，再验真
oms connections install --data '{"pluginCode":"ups","displayName":"UPS US"}' --yes
oms connections verify <installationCode>

# 2. 检查自动同步的账户与 33 项服务（未就绪或刚改动可主动补拉）
oms connections carriers catalog-status <installationCode>
oms connections carriers catalog-sync <installationCode> --yes

# 3. 清理 10 项无建议服务（按需归档位，或对不用的服务设 deliveryServiceId=null）
oms mappings carriers services --installation <installationCode> --tier unclaimed --size 20
oms mappings carriers set-tier <serviceId> --installation <installationCode> --data '{"source":"MERCHANT","deliveryServiceId":null}' --yes

# 4. 可选：按单账户关掉不用的服务，并按业务决定是否在配置页开启默认住宅地址，最后开闸
oms carriers accounts <carrierId>
oms carriers service-set-enabled <carrierId> --account <accountId> --service <serviceId> --data '{"enabled":false}' --yes
oms connections carriers set-active <installationCode> --data '{"active":true}' --yes
```

### 常见坑点

1. **装机顺利但询价/下单报账号无效或 403**：UPS 不校验账号编号，6 位号输错或该账号未关联到当前开发者应用会在首次询价/打单才报错；直接在插件「连接配置」页删错号补正即可，无需卸载。
2. **档位映射始终剩 10 项「待归」**：`75`、`M7`、`82`–`86`、`C6`–`C8` 均无默认档位建议，须用 `oms mappings carriers set-tier` 逐项指定档位或明确设 `deliveryServiceId: null`。
3. **期望 PDF 面单却输出 PNG**：UPS 不提供 PDF；热敏打印机须在面单规则或买单时选 `ZPL`，常规打印需接受 `4×6` `PNG`。
4. **C 端寄个人报价偏低、实扣多出住宅附加费**：多数销售渠道订单不带住宅标记，默认按商业地址算价；以个人收件为主时，须在「连接配置」页打开默认按住宅地址询价。
5. **买面单超时后沿用旧报价重试直接失败**：幂等占位机制故意拦截防重复扣费；先登录 UPS 后台确认是否已出单，未出单时必须重新询价后再买。
6. **跨日作废被拒 / 轨迹刷新受阻**：作废仅限打单当天且未揽收；超 30 天停跟的运单点立即更新会报 `PARCEL_TRACKING_STOPPED`，改走重新跟踪即可；高峰期见 `QUOTA_EXCEEDED` 需等待小时配额或 `429` 的 15 分钟冷却恢复。
