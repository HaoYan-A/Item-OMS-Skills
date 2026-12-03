# 连接中心

连接中心管理商户外部系统的接入与就绪检查，分为**销售渠道**、**外部仓储**与**承运商账号**三类连接。核心目标是把一条连接从安装授权一路配到可安全开闸，或在出问题时快速定位哪一项缺失或失效。

## 第 1 节 场景与分册路由

| 任务 | 正式入口 | 继续阅读 |
|---|---|---|
| 看全部连接状态、授权异常红点、待完成安装或已断开渠道 | `oms connections overview` | 本页第 2 节 |
| 浏览可接入应用、安装插件、重新拿授权链接、验真、重命名或卸载 | `oms connections market` / `install` / `verify` / `uninstall` | 本页第 3 节 |
| 配置或排查销售渠道（10 项清单、自定义渠道、同步、库存策略、履约规则、发货回写、启停） | `oms connections channels` | [销售渠道连接](connections-channel.md) |
| 配置或排查外部仓储（12 项清单、同步、商品推送、仓库开关、启停） | `oms connections warehouses` | [仓库连接](connections-warehouse.md) |
| 配置或排查承运商账号（4 项清单、目录同步、启停） | `oms connections carriers` | [承运商账号连接](connections-carrier.md) |
| 配对渠道/仓库商品、认领配送原文、维护供应商映射或承运服务归档位 | `oms mappings` / `oms product-pairings` | [映射中心与连接中心](mappings.md) |
| 配置全局自动分仓、订单审核、出库合并、面单规则或库存公式 | `oms rules` | [规则中心](rules.md) |
| 自建应用经插件连接代理调用上游平台 API | — | `plugin-connection` 技能（与连接中心配置无关） |

### 按插件读取专题分册

涉及具体插件的专属字段、授权方式或坑点时，先读对应类型分册，再按需读下表对应插件专题：

| 类别 | 插件编码 | 专题分册 |
|---|---|---|
| 销售渠道 | `shopify` | [Shopify 专题](connections-plugin-shopify.md) |
| 销售渠道 | `shopline` | [Shopline 专题](connections-plugin-shopline.md) |
| 销售渠道 | `amazon-fbm` | [Amazon FBM 专题](connections-plugin-amazon-fbm.md) |
| 销售渠道 | `bigcommerce` | [BigCommerce 专题](connections-plugin-bigcommerce.md) |
| 销售渠道 | `tiktok` | [TikTok Shop 专题](connections-plugin-tiktok.md) |
| 销售渠道 | `walmart` | [Walmart 专题](connections-plugin-walmart.md) |
| 销售渠道 | `shein` | [SHEIN 专题](connections-plugin-shein.md) |
| 销售渠道 | `squarespace` | [Squarespace 专题](connections-plugin-squarespace.md) |
| 销售渠道 | `wix` | [Wix 专题](connections-plugin-wix.md) |
| 销售渠道 | `woocommerce` | [WooCommerce 专题](connections-plugin-woocommerce.md) |
| 外部仓储 | `item-wms` | [Item WMS 专题](connections-plugin-item-wms.md) |
| 外部仓储 | `unis` | [UNIS 专题](connections-plugin-unis.md) |
| 承运商账号 | `shippo` | [Shippo 专题](connections-plugin-shippo.md) |
| 承运商账号 | `fedex` | [FedEx 专题](connections-plugin-fedex.md) |
| 承运商账号 | `ups` | [UPS 专题](connections-plugin-ups.md) |
| 承运商账号 | `itemship` | [ItemShip 专题](connections-plugin-itemship.md) |

## 第 2 节 全局铁律（配置与排障顺序）

1. **先查完整清单再动手**：先执行 `oms connections overview` 拿到 ID / `installationCode`，再跑对应类型的 `get`（`channels get <channelId>`、`warehouses get <installationCode>`、`carriers get <installationCode>`）。`get` 已自动合并实时插件同步状态，输出与浏览器详情页一致。
2. **动态字段绝不靠猜**：
   - 写 `sync-set` 前，先查 `sync-list` 读该资源的 `paramsSchema` 和当前 `fields`；若渠道资源的 `optionsDictionary` 非空，再查 `sync-options <channelId> --resource <rt> --field <field>` 取合法选项值。
   - 写 `rule-set` 前，先查 `rule-list`：`ruleSource=PLUGIN` 看 `paramsSchema`（有 `optionsDictionary` 再查 `rule-options`）；`ruleSource=BUILTIN` 按[销售渠道连接](connections-channel.md)第 4 节固定结构填写。
3. **按依赖顺序补齐，最后再开闸**：未配齐就打开 `set-active` 会导致订单涌入后卡在映射/规则、库存错推或拒单。同时注意就绪度环的盲区（如渠道的订单同步、默认零售商、库存同步不计入环分母，必须逐一核对）。
4. **高危操作必先 `--preview` 并经显式确认**：卸载（先查 `uninstall-impact`）、停用连接、重置全量同步、关闭 `REQUIRES_SHIPPING`/`SOURCE_FULFILLED`、关闭发货回写、开启发货后通知买家、批量重算搁置单、开启或全量推送仓库商品，以及任何 `--preview` 返回 `risk: "high"` 的操作，**即使首轮提问带有「直接执行 / 直接改」等措辞，也绝不算已确认**——外部 CLI 须先跑 `--preview` 展示目标、差异与影响面并停下来，等用户新一轮明确确认后再加 `--yes` 提交；内置 OMS AI 宿主由前台先运行只读 `--preview` 并在 `job_create(canWrite=true, confirm=true)` 确认卡中写明差异与风险，用户点击确认卡批准按钮后执行。
5. **内置 OMS AI 宿主的页内闭环入口**：若当前宿主提供 `connection_install` 与 `connection_auth_prompt` 卡片工具，安装新连接插件优先调用 `connection_install`（用户点允许后系统直调 OMS 建实例，并在同张卡片提供页内授权按钮，无需起 Worker）；已有 `PENDING_SETUP` 实例续装或销售渠道凭据失效重连调用 `connection_auth_prompt` 发授权卡，让用户在当前 Agent 页内完成 OAuth/凭据配置，系统在授权完成后会自动唤醒并继续 `connections verify` 与后续配置。常规 0-1 配置按阶段打包成 1 张 `job_create` 确认卡批量执行，不要每改一项单独建任务。

## 第 3 节 公共安装、授权、验真与卸载

```bash
oms connections overview
oms connections overview --type channel --include-detached
oms connections market --type channel --keyword shopify
oms connections input-schema install
oms connections install --data '{"pluginCode":"shopify","displayName":"US Store"}' --preview
oms connections install --data '{"pluginCode":"shopify","displayName":"US Store"}' --yes
oms connections verify <installationCode>
oms connections rename <installationCode> --data '{"displayName":"US West Store"}' --yes
oms connections uninstall-impact <installationCode>
oms connections uninstall <installationCode> --preview
oms connections uninstall <installationCode> --yes
```

### 第三方授权与凭据边界

- 多数插件安装后处于 `PENDING_SETUP`，需要在插件装机页完成第三方 OAuth、API 密钥或客户主体绑定。
- **插件装机页（`/install-setup`）与渠道凭证页（`#/credentials`）依赖 OMS 主站通过 `PluginBridgeHost` 注入登录态**，不能靠外部裸开 `setupUrl` 独立运行，也**不要要求用户在对话中粘贴第三方密钥或 token**。
- `install` 与 `setup-url <installationCode>` 会返回 `setupUrl` 及 OMS 托管路径 `authLink`：引导用户在已登录的 OMS 连接中心完成对应待授权卡片（或渠道详情页「安装与授权」抽屉）的授权操作；完成后执行 `oms connections verify <installationCode>` 确认 `status=INSTALLED` 且已生成渠道 / 仓库 / 承运商目录，再继续后续清单配置。
- `verify` 若发现渠道插件 `INSTALLED` 但 `channel=null`，说明该店铺已被另一张渠道占用，提示用户卸载本次重复安装或回到已有渠道。
- 卸载后原渠道会标为 `DETACHED` 并从默认列表隐藏（查历史需 `--include-detached`）；用同一店铺重装会自动接回原渠道，不新建第二张。
