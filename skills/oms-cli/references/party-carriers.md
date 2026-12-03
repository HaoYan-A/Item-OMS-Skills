# 承运商

## 第 1 节 页面范围与读取

本分册对应商户的承运商列表、详情、手工建档/编辑、归到已有承运商弹窗，以及详情里的发货账户与服务设置。全部命令使用已有商户 `/app-api`，不调用平台管理接口。

下表命令前加 `oms carriers`。ID 使用本轮查询返回的十进制字符串，不根据编码、名称或示例推测 ID。

| 命令 | 用途 / 输入 |
|---|---|
| `list` | 列表；`--keyword` 匹配编码、中英文名，`--region US\|CN\|INTL` 筛地区 |
| `get <id>` | 完整主数据、出处、来源名称、接入摘要和全部关联账户；`--section accounts` 可分页看账户 |
| `accounts <id>` | 关联账户清单，包含所属连接已卸载的账户 |
| `account <id> --account <accountId>` | 指定账户事实和商户设置，内含 `services` 与 `deliveryServiceOptions` |
| `services <id> --account <accountId>` | 该账户下的服务、两个外部状态、商户开关、实际档位与插件建议 |
| `delivery-service-options` | 当前商户可选的启用档位，包含内置与自建项 |
| `merge-targets <id>` | 自动创建项可归到的启用承运商，排除自己；支持 `--keyword` 搜索 |
| `input-schema [action]` | 离线查看写操作字段、约束和例子；支持 `--summary`、`--field` |

列表默认与页面一样开启“只看已接入”，可显式加无值开关 `--only-connected`；`--no-only-connected` 相当于“显示全部”。该规则**只隐藏没有在线关联账户的内置承运商**：自建与自动创建项即使没有账户仍显示，停用的自建项也不因此消失。账户只要没有 `disconnected=true` 就算已接入，`enabled=false` 或 `usable=false` 不代表连接已卸载。

CLI 先读取完整承运商目录及账户，按页面条件筛选和分页，然后只为当前页中自动建档的承运商查询来源。`--page` 从 1 开始，`--size` 为 1–100，默认 20；`--fields` 可选字段，`--section` 可选择嵌套对象或分页嵌套数组。不要把本次返回的一页当成完整关联集合。

`origin` 区分 `builtin`（平台内置）、`custom`（商户手工建档）和 `autoCreated`（识别不了外部原文后自动创建）。原始 `builtin/autoCreated/sourceSide/sourceScopeRefId/sourceText` 仍可从 `get` 或列表 `--fields` 读取。`sourceName` 从渠道/仓库完整目录解析；查不到名称时保留来源 ID。已断开的渠道仍可解析历史来源，通过 `sourceStatus=DETACHED` 识别。

列表默认给出 `connectedAccountCount/unusableAccountCount/serviceCount/usableServiceCount`。已断开账户不参与这四项计数；服务数按在线账户求和，与卡片页面一致，同一项服务被多个账户共用时也按每个账户分别计数。详情及账户清单保留已断开项用于查看历史。

```bash
oms carriers list --keyword Local --region US --size 10
oms carriers list --no-only-connected --size 10
oms carriers get 2070000000000000001
oms carriers get 2070000000000000001 --section accounts --page 2 --size 10 --fields id,alias,disconnected,usable
oms carriers account 2070000000000000001 --account 2070000000000000010 --section services --size 10
oms carriers delivery-service-options --size 10
```

## 第 2 节 写操作与回执

所有写操作都用 `--data`，支持内联 JSON、`@file.json` 或标准输入 `-`。先读取现状和 `input-schema`，形成能解释的改动，再用 `--preview` 阅读差异；确认后带 `--yes` 执行。`--preview` 会读取真实数据并核验资格，不发写请求；`--dry-run` 离线输出计划，不验证当前对象、归属或候选资格，两者互斥。只读上下文允许预览，拒绝正式写入。

| 命令 | 输入与效果 |
|---|---|
| `create` | 手工建承运商；必填 `code/nameZh/nameEn`，`status` 默认 `ACTIVE`，可填 `scac/trackingUrlTemplate/region/remark` |
| `update <id>` | 稀疏更新 `nameZh/nameEn/scac/trackingUrlTemplate/region/status/remark`；未给出的字段保留 |
| `set-status <id>` | `{ "status": "ACTIVE" }` 或 `{ "status": "INACTIVE" }`；保留其余主数据 |
| `merge <id>` | `{ "targetCarrierId": "…" }`；记住该来源原文应归到目标承运商，并停用自动创建的这家 |
| `account-set-alias <id> --account <accountId>` | `{ "alias": "…" }`；空字符串明确清除别名，恢复展示外部名称 |
| `account-set-enabled <id> --account <accountId>` | `{ "enabled": true }` 或 `false`；只改账户商户开关 |
| `service-set-enabled <id> --account <accountId> --service <serviceId>` | `{ "enabled": true }` 或 `false`；只改这个账户与服务之间的商户开关 |
| `service-set-delivery-service <id> --account <accountId> --service <serviceId>` | 设定、清空档位或跟随插件，见第 3 节 |
| `delivery-service-create` | 服务下拉里的快捷建档；必填 `code/nameEn`，可填 `nameZh`，仅覆盖此弹窗字段 |

平台内置承运商在商户端完全只读，不能编辑或启停；它的关联发货账户仍可按账户规则维护。承运商编码创建后不可改，`sort` 不是商户表单字段，更新时 CLI 回传当前值防止被整体更新端点抹掉。没有承运商删除命令。

新建编码会去除首尾空格并转大写，承运商编码只接受大写字母、数字和下划线。名称去除首尾空格且不能为空。编辑只接受上述字段，`scac/trackingUrlTemplate/region/remark` 传 `null` 表示明确清空；不要用 `null` 代替“保留”。CLI 读取最新字段并合成整体更新体，不提供未存在的版本号保护，读写之间仍可能发生其他人的编辑。

归到已有承运商只接受启用中的自动创建项；目标必须启用且与来源不同。先查 `merge-targets`，核对来源侧、渠道/仓库 ID、原文和目标，再预览。该动作会影响以后这个来源报来的相同原文，**不会改写已有单据上的承运商**；不要把它当成历史单据批量迁移。

账户写入先验证账户属于指定承运商；服务写入还验证服务属于该账户。已断开账户只读，不能改别名、账户开关、服务开关或档位。外部账户名称、账号、来源状态、服务定义等是同步来的事实，不能用这些命令修改。账户/服务“启用”不保证 `usable=true`，实际可用性还取决于外部状态、账户关系状态和连接在线情况。

以下仅为请求形状示例，必须替换为已读取、核对的真实 ID 和用户确认的数据，不执行示例制造测试数据。

```bash
oms carriers input-schema update
oms carriers update 2070000000000000001 --data '{"nameEn":"Local courier","remark":null}' --preview
oms carriers update 2070000000000000001 --data '{"nameEn":"Local courier","remark":null}' --yes
oms carriers set-status 2070000000000000001 --data '{"status":"INACTIVE"}' --yes
oms carriers merge-targets 2070000000000000002 --size 10
oms carriers merge 2070000000000000002 --data '{"targetCarrierId":"2070000000000000001"}' --preview
oms carriers account-set-alias 2070000000000000001 --account 2070000000000000010 --data '{"alias":""}' --yes
oms carriers account-set-enabled 2070000000000000001 --account 2070000000000000010 --data '{"enabled":false}' --yes
```

写入成功后 CLI 回读实际状态；建档回执包含新 ID，可继续绑定。若写入成功但回读失败，回执保留 `accepted=true`、原始 `result`（创建时为新 ID）及 `readbackError`。此时先按原 ID 查询，不再次创建。网络中断或服务端错误导致结果未知时，也先查原对象，不能直接重试并宣称上一次失败。

## 第 3 节 服务档位与快捷建档

档位归属有三个明确选择：

| 选择 | `--data` |
|---|---|
| 跟随插件建议 | `{ "source": "PLUGIN" }` |
| 指定启用档位 | `{ "source": "MERCHANT", "deliveryServiceId": "…" }` |
| 人工决定不归任何档位 | `{ "source": "MERCHANT", "deliveryServiceId": null }` |

`MERCHANT` 必须明确给出 ID 或 `null`，不能省略来猜测清空。`PLUGIN` 不接受附加 ID，实际采用当前 `pluginDeliveryServiceId`，以后随同步变化。指定档位要从当前 `delivery-service-options` 选择，不能猜 ID，也不能把历史已选但已停用的档位当作新选项。

**档位映射挂在运输服务上，同一连接里共享该服务的账户都会受影响。** 命令中的 `--account` 用来核验从哪个账户进入，不能把它理解成只影响这个账户。预览会标明 `sharedAcrossAccounts=true` 与所属连接。服务开关则只作用于命令指定账户的关系，不扩散到其他账户。

需要下拉中没有的新档位时，可用 `delivery-service-create` 快捷建档。它与页面一样只收编码、中英文名，中文名留空由服务端回退英文名；创建后回读启用候选并返回 `id`。先检查现有候选和编码含义，取得明确建档意图，再创建，避免为一次绑定重复造档。此命令不自动绑定服务，继续用返回的新 ID 执行映射预览。

```bash
oms carriers service-set-delivery-service 2070000000000000001 --account 2070000000000000010 --service 2070000000000000020 --data '{"source":"MERCHANT","deliveryServiceId":null}' --preview
oms carriers service-set-delivery-service 2070000000000000001 --account 2070000000000000010 --service 2070000000000000020 --data '{"source":"PLUGIN"}' --yes
oms carriers delivery-service-create --data '{"code":"LOCAL_SAME_DAY","nameEn":"Local same day","nameZh":"同城当日达"}' --preview
oms carriers delivery-service-create --data '{"code":"LOCAL_SAME_DAY","nameEn":"Local same day","nameZh":"同城当日达"}' --yes
```

## 第 4 节 连接中心边界

接入物流插件、同步目录、管理整条连接或使用连接级归档位工作台，入口是连接中心“承运商账号”分区：`/t/<tenantCode>/m/<merchantSlug>/connections`，单条连接的账户详情为 `/t/<tenantCode>/m/<merchantSlug>/connections/carrier-accounts/<installationCode>`。安装编码与展示名从账户返回的 `installationCode/installationName` 核对。

这些独立连接中心操作不在本分册命令范围内。没有账户或目录尚未同步时，指路连接中心核对连接与同步状态；不能通过新建承运商来宣称已经接入物流。档位的独立维护与映射矩阵也不在此范围内，只有账户服务下拉直接提供的候选、快捷新建和映射设置在这里执行。
