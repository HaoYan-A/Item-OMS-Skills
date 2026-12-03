# 配送服务与供应商映射矩阵

## 第 1 节 先选择正确的行与列

这些命令对应映射中心，以及连接中心的渠道配送服务抽屉、仓库配送服务/供应商抽屉。内置宿主将示例去掉开头 `oms`，以参数数组调用 `oms_cli`。认证、上下文、输出与写入授权遵守主 Skill。

| 命令根 | 行 | 列与约束 |
|---|---|---|
| `mappings delivery` | OMS 配送档位，含内置与自建 | 渠道一格可有多条原文，仓库一格一个下发值，兜底按列保存 |
| `mappings suppliers` | 供应商主档引用 | 仅仓库，同仓一个外部组织号只能归属一个供应商，无兜底 |

货主的仓库对应在[货主](party-owners.md)分册维护，不在映射矩阵里。

`--channel` 是销售渠道 ID，`--location` 是 **OMS 仓库 ID**。`--installation` 是插件安装代码，用来筛选该安装下的全部仓库，不能拿来代替某个仓库。渠道范围和仓库范围二选一。ID 保留字符串。外部组织号、仓库号、配送值也按原文保留，不转整数，不把标签当作值。

```bash
oms mappings delivery targets --size 10
oms mappings suppliers targets --installation <installation-code> --page 2 --size 10
oms mappings delivery matrix --channel <channel-id> --size 5
oms mappings suppliers matrix --installation <installation-code> --keyword <supplier-code> --page 1 --size 5
```

用 `matrix` 分页查询各行，`get` 读取指定行。矩阵返回每行的 `channelCells`（仅配送）和 `locationCells`，格中带删除所需的 `id`。配送矩阵整表读取后本地分页。供应商矩阵的行由后端 `pageNo/pageSize` 分页，格只属于当前页。供应商单行 `get` 与写前读取会按主档编码缩小范围并逐页匹配 ID，不把第一页当作全部供应商。

读取同一行的更多格时，在 `get --section` 上指定页码。

```bash
oms mappings delivery get <tier-id> --channel <channel-id> --section channelCells --page 1 --size 10
oms mappings suppliers get <supplier-id> --location <location-id> --section locationCells --size 10
```

`matrix --section 0.locationCells` 可分页配送矩阵完整结果第一行的格。供应商矩阵用 `--section list.0.locationCells`，其中行仍由本次后端分页决定。通常先 `matrix` 找行，再 `get --section` 读格更清晰。`--fields` 可投影字段。对 `--section` 数组，它投影每个格的字段。

## 第 2 节 外部候选与需要先选仓的渠道

```bash
oms mappings delivery candidates --channel <channel-id> --page 1 --size 10
oms mappings delivery candidates --location <location-id> --keyword <text> --page 1 --size 10
oms mappings suppliers candidates --location <location-id> --keyword <text> --page 1 --size 10
```

候选返回 `options` 和 `hasMore`，按需翻下一页。两类候选端点实际使用 **`page/pageSize`**，CLI `--page/--size` 已正确转换。只有供应商矩阵用 `pageNo/pageSize`。配送候选还保留 `reason` 与 `channelDeliveryOptionId`。

TikTok 等渠道可能返回 `reason: WAREHOUSE_REQUIRED`，此时先从渠道查询外部仓库，然后用选中的仓库值读取配送候选。

```bash
oms mappings delivery channel-warehouses --channel <channel-id> --size 10
oms mappings delivery candidates --channel <channel-id> --channel-warehouse <external-warehouse-value> --page 1 --size 10
```

`--channel-warehouse` 使用渠道仓候选的外部 `value`。`--location` 使用 OMS 仓库 ID。保留 `NOT_AUTHORIZED`、`INSUFFICIENT_SCOPE`、`LOAD_FAILED` 等原因，不能把它们解释成“渠道没有配送服务”。仓组织候选在未安装插件、插件未声明能力或请求失败时均可能返回空页，不能据此判定仓内不存在该组织。页面允许手填外部值。仅在用户明确指定或已核实外部编码时使用，不猜值。供应商从候选选中时把 `value` 写为 `externalValue`，`label` 写为 `externalLabel`。自由输入不伪造展示名。

## 第 3 节 渠道待认领、认领及快捷建档

```bash
oms mappings delivery unclaimed --channel <channel-id> --size 10
oms mappings delivery input-schema claim
oms mappings delivery claim <tier-id> --channel <channel-id> --data '{"externalValue":"Economy Shipping"}' --preview
oms mappings delivery claim <tier-id> --channel <channel-id> --data '{"externalValue":"Economy Shipping"}' --yes
oms mappings delivery get <tier-id> --channel <channel-id> --section channelCells --size 10
```

未认领清单保留近期订单原文 `rawValue`、出现次数 `count`、最后出现时间 `lastSeenAt`。原文可认领到已有档位。同渠道原文按去空格、忽略大小写唯一，跨档位重复也会拒绝。认领不会自动移走旧归属。需要迁移时先展示旧格和新档位，确认后移除旧格，再认领，分别核实结果。

```bash
oms mappings delivery unclaim <tier-id> --channel <channel-id> --cell <channel-cell-id> --preview
oms mappings delivery unclaim <tier-id> --channel <channel-id> --cell <channel-cell-id> --yes
oms mappings delivery input-schema create-and-claim
oms mappings delivery create-and-claim --channel <channel-id> --data '{"code":"ECONOMY","nameEn":"Economy","externalValue":"Economy Shipping"}' --preview
oms mappings delivery create-and-claim --channel <channel-id> --data '{"code":"ECONOMY","nameEn":"Economy","externalValue":"Economy Shipping"}' --yes
```

快捷建档先创建档位，再 POST 认领。预览会显示两步的目标。若创建成功但认领失败，输出 `status: PARTIAL_SUCCESS`、`deliveryServiceId`、`claimStatus: FAILED/UNKNOWN` 及错误。保留已建 ID。读 `get` 和 `unclaimed` 核实，恢复时只对该 ID 执行 `claim`，**不能重新 `create-and-claim`**。网络错误或服务端错误导致 `UNKNOWN` 时，先查映射，不能盲重试。

## 第 4 节 仓库格设置与清空

```bash
oms mappings suppliers input-schema set-location
oms mappings suppliers set-location <supplier-id> --location <location-id> --data '{"externalValue":"ORG-16301","externalLabel":"Supplier"}' --preview
oms mappings suppliers set-location <supplier-id> --location <location-id> --data '{"externalValue":"ORG-16301","externalLabel":"Supplier"}' --yes
oms mappings delivery set-location <tier-id> --location <location-id> --data '{"externalValue":"ECON"}' --yes
```

设置会替换该行、该仓的旧值。配送格只接受 `externalValue`，供应商格另可携带 `externalLabel`。先展示旧值和新值再授权。`--installation <code>` 可额外断言仓库属于指定安装。一个安装有多个仓时必须逐仓确认。

```bash
oms mappings suppliers get <supplier-id> --location <location-id> --section locationCells
oms mappings suppliers clear-location <supplier-id> --location <location-id> --cell <cell-id> --preview
oms mappings suppliers clear-location <supplier-id> --location <location-id> --cell <cell-id> --yes
```

配送同样支持 `clear-location`。清空必须同时提供行、仓库和当前格 ID。CLI 在 DELETE 前核实三者归属，旧 ID 或其他行/仓的格会拒绝。清空供应商格后，未映射按业务约定留空，不下发该字段，没有“清空后套用兜底”。

## 第 5 节 行主数据与配送兜底

```bash
oms mappings delivery input-schema create
oms mappings delivery create --data '{"code":"FREIGHT","nameEn":"Freight","nameZh":"货运"}' --preview
oms mappings delivery delete <custom-tier-id> --preview
```

以上预览确认后，保持参数不变，以 `--yes` 执行。配送内置档位主档不可删改，但可以维护其映射格和列兜底。自建档位仅提供页面已有的创建/删除，没有档位编辑命令。编码由服务端归一为大写，英文名必填。档位被映射、兜底或运输服务引用时服务端拒删。

供应商行只读引用，主档维护走现有 `suppliers` 命令，参阅[供应商](party-suppliers.md)。

```bash
oms mappings delivery fallback get --channel <channel-id>
oms mappings delivery input-schema fallback.set
oms mappings delivery fallback set --channel <channel-id> --data '{"policy":"A_DEFAULT","defaultDeliveryServiceId":"<tier-id>"}' --preview
oms mappings delivery fallback set --location <location-id> --data '{"policy":"B_BLOCK"}' --preview
```

渠道只允许 `A_DEFAULT`（默认档位）和 `C_PASSTHROUGH`（原文透传）。仓库另允许 `B_BLOCK`（阻止）和 `D_EMPTY`（留空）。`A_DEFAULT` 必须选当前商户可见的档位，其余策略不得附带默认档位 ID。未保存该列时，`get` 返回有效默认 `C_PASSTHROUGH`。兜底仅作用于所选渠道或仓库。

## 第 6 节 护栏与结果

所有写命令均支持 `--preview`、`--dry-run`、`--yes`。`input-schema [action]` 离线提供严格字段契约、示例及 `--field` / `--summary`，首次写入必须先读对应 schema。`--preview` 只读当前数据并展示差异。`--dry-run` 离线校验输入并显示请求入口，不能代替实时预览。无用户授权不传 `--yes`。非交互真实写入没有确认会被拒绝。只读宿主允许读取与预览，拒绝真实写入，不能绕过限制。

成功写入后会回查行或格。`verified:false`、`deleted:false` 或 `readbackError` 必须如实报告。`accepted:true` 但回查失败只说明写请求已成功返回，不证明最终内容正确。快捷建档按第 3 节处理部分成功。其他写入结果未知时，按原行、渠道/仓和格 ID 回查，再决定恢复。这些接口不提供销售订单式的幂等重放保证。
