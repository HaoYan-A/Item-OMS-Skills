# FedEx 插件专题

通用四项清单、目录同步与总闸启停见 [承运商账号连接](connections-carrier.md)，本页仅说明 `fedex` 插件特有的授权准备、目录拼装、计费/面单限制与排障要点。

## 第 1 节 接入与授权特征

- **实例模式与环境**：`pluginCode=fedex`（`LOGISTICS`），支持多实例（`multiInstance=true`），同一商户可按主体接入多套 FedEx 开发者凭据。FedEx API 环境（生产 `apis.fedex.com` / 沙箱 `apis-sandbox.fedex.com`）为平台部署级配置，商户凭据须与当前环境一致。
- **开发者门户准备**：在 `developer.fedex.com` 创建项目并同时勾选 **Ship API、Rate API、Track API**，获取 `API Key`（`clientId`）与 `Secret Key`（`clientSecret`）。**无需 Meter Number**（仅旧版接口使用）。
- **单段式装机与必填项**：通过 `oms connections install --data '{"pluginCode":"fedex","displayName":"..."}' --yes` 安装后，在 OMS 装机页（`/install-setup`）一次性提交凭据与**至少 1 个 9 位数字 FedEx 账号**（正则 `/^\d{9}$/`，重复账号自动去重），随后执行 `oms connections verify <installationCode>`（若需重新打开装机页，用 `oms connections setup-url <installationCode> --yes`）。
- **凭据真验与账号校验边界**：保存前会实时调用 FedEx `/oauth/token`（`client_credentials`）换取令牌，失败即拒绝保存；但 FedEx 无第三方账号查询或校验接口，账号仅做 9 位格式校验，填错要到首次询价才由 FedEx 拒绝。
- **事后维护能力**：无独立凭证重授权抽屉，但装好后可直接在插件「连接配置」页（`/config`）**轮换 API Key/Secret Key、增删账号、调整住宅地址默认开关或手动触发同步**，不必卸载重装。

## 第 2 节 目录同步与拉取特征

- **静态拼装，不调 FedEx 接口**：目录拉取不访问上游，而是将配置页登记的账号清单与插件内置的 **13 项包裹服务表**做笛卡尔积；承运商编码固定为 `FEDEX`，每个账号默认支持 `PDF_4X6`、`PDF`、`PNG`、`ZPL` 四种面单格式。
- **无上游账号名称**：`externalAccountId` 与 `accountNo` 均为 9 位账号，`externalName` 为空；多账号辨识需在 OMS 发货账户中维护别名。
- **自动与手动触发**：装机完成、在配置页增删账号或轮换凭据时插件都会自动通知 OMS 立即同步，并有每日定时同步兜底；也可随时用 CLI 检查或重拉：
  ```bash
  oms connections carriers catalog-status <installationCode>
  oms connections carriers catalog-sync <installationCode> --yes
  ```
- **增删账号影响**：从配置页移除账号后，OMS 将该账户标为外部不可用并保留原档位映射，加回同号可接回原记录；若账号全部清空，插件返回空目录以避免产生孤立服务。
- **内置 13 项服务与默认建议档位**（刻意不收录需单独配 Hub ID 的 `SMART_POST`/Ground Economy、LTL 零担及航空托盘重货）：

| 区域 | 建议档位 | 服务码（`externalCode`） |
|---|---|---|
| 美国境内 | `NEXT_DAY` | `FIRST_OVERNIGHT`、`PRIORITY_OVERNIGHT`、`STANDARD_OVERNIGHT` |
| 美国境内 | `TWO_DAY` | `FEDEX_2_DAY_AM`、`FEDEX_2_DAY` |
| 美国境内 | `ECONOMY` | `FEDEX_EXPRESS_SAVER` |
| 美国境内 | `GROUND` | `FEDEX_GROUND`（商业）、`GROUND_HOME_DELIVERY`（住宅） |
| 国际 | `EXPRESS` | `INTERNATIONAL_FIRST`、`FEDEX_INTERNATIONAL_PRIORITY_EXPRESS`、`FEDEX_INTERNATIONAL_PRIORITY` |
| 国际 | `ECONOMY` | `INTERNATIONAL_ECONOMY`、`FEDEX_INTERNATIONAL_CONNECT_PLUS` |

## 第 3 节 专属规则、回写与能力边界

- **服务归档与单账户裁剪**：同一连接下所有账号共用服务档位归属，用 `oms mappings carriers services --installation <installationCode> --tier unclaimed` 与 `oms mappings carriers set-tier` 核对归档位；每个账号默认挂齐 13 项服务，需按账号停用多余服务或单个账号时用 `oms carriers accounts`、`oms carriers account-set-enabled`、`oms carriers service-set-enabled`。
- **住宅地址默认开关（配置页专属）**：`/config` 页提供「收件地址未标明类型时按住宅地址询价」（`residentialByDefault`，默认关闭即商业地址）。运单已标明住宅/商业时以运单为准，未标明时沿用此开关，决定 FedEx 按 `FEDEX_GROUND` 还是 `GROUND_HOME_DELIVERY` 报价并计入住宅附加费；修改该项**无需重拉目录**。
- **询价与计费特征**：按账号逐个并发询价（并发上限 3），揽收方式固定为 `USE_SCHEDULED_PICKUP`；同时请求 `ACCOUNT`（协议价）与 `LIST`（牌价），有账号价优先采用并标记折扣价；报价实时计算，无有效期。
- **买面单限制**：
  - **暂不支持国际件**：OMS 运单尚未携带报关品名与货值，发国际件会被 FedEx 拒绝。
  - **付费与包装**：仅支持寄件方自付（`SENDER`）与自备包装（`YOUR_PACKAGING`），不支持到付/第三方付费；签收支持 `SIGNATURE`（`DIRECT`）与 `ADULT_SIGNATURE`（`ADULT`）。
  - **单位与格式**：整票包裹统一按首件重量单位制换算（`LB+IN` 或 `KG+CM`），最小重量 `0.1`，尺寸向上取整且最小为 `1`；面单默认 `PDF_4X6`（亦支持 `PNG`、`ZPL` 热敏卷纸及 `PDF` 8.5×11 信纸上半张），以 base64 随响应直接返回。
  - **幂等防重开**：FedEx 下单无原生幂等键，插件先占位再下单。遇超时或 5xx 时占位不自动释放，原报价重试会被拒，需人工核查 FedEx Ship Manager 后**重新询价**再买。
- **作废与自动轨迹**：仅支持作废**经本连接买出**的面单（需按主运单号反查寄件账号），揽收前作废不计费且自动停止跟踪。经本连接买出的面单由插件每 3 小时（±15 分钟）自动轮询并上报 OMS（单批最多 30 个号，单连接默认每小时限额 600 次调用，429 冷却 15 分钟），无信息或无进展满 30 天停止，可在运单页发起重新跟踪。

## 第 4 节 推荐基线与常见坑点

### 推荐 0-1 配置基线

1. 在 `developer.fedex.com` 一次勾选 **Ship + Rate + Track** 三个 API；执行 `oms connections install`，在 OMS 装机页录入凭据与全部 9 位账号后运行 `oms connections verify <installationCode>`。
2. 到插件「连接配置」页按客群设置住宅地址默认开关（面向个人消费者发货为主时务必打开）。
3. 核对目录、档位并裁剪暂不可用的服务，确认后开闸：
   ```bash
   oms connections carriers get <installationCode>
   oms mappings carriers services --installation <installationCode> --tier unclaimed
   oms carriers accounts
   oms connections carriers set-active <installationCode> --data '{"active":true}' --yes
   ```

### 常见坑点

- **询价/买面单正常，但运单轨迹始终不更新**：开发者项目漏勾了 **Track API**（上游返回 403，跟踪按授权失败每 6 小时重试）。回 FedEx 开发者门户补勾 Track API 即可，无需重填凭据。
- **个人件报价偏低、事后被补收差价，或不出 Home Delivery**：渠道订单大多不带地址住宅标记，插件默认按商业地址询价；ToC 业务未开启配置页住宅默认开关会导致按 Ground 报价。
- **装机保存成功，但第一次询价失败**：账号只校验 9 位数字，核对是否录错或该账号未关联到当前开发者项目。
- **买面单超时后点重试一直提示结果未知**：插件为防重复扣费保留了幂等占位；先去 FedEx Ship Manager 核查是否已开单，未开单时须**重新询价**生成新报价后再买。
- **发国际件报错或规则误命中**：当前不支持国际报关，建议用 `oms carriers service-set-enabled` 关闭 5 项国际服务。
- **询价正常但买面单报缺电话**：询价不看联系人，但下单时 FedEx 要求寄件方必填电话且插件不伪造假号，须在发货仓补齐联系电话与邮箱。
