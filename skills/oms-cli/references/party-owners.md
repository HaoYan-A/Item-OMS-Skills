# 货主

## 第 1 节 查询与参数发现

本分册对应货主列表，以及货主详情的「基本信息」「仓库映射」两个页签。命令使用 `oms owners`。内置宿主调用 `oms_cli` 时，参数数组省略 `oms`，上下文由宿主提供。所有 ID 使用查询返回的十进制字符串，不能转成浮点数。

货主对应仓库侧的 title。title 是 Item WMS 记库存归属的组织：每行库存、每条出入库明细都记在某个 title 名下，出库只分配同一 title 的库存。

| 命令 | 参数与结果 |
|---|---|
| `list` | `--keyword` 匹配编码或名称，`--status ACTIVE｜INACTIVE`；后端分页，`--page/--size`（1–100），`--size -1` 逐页取齐全部；`--summary`、`--fields` 选字段 |
| `get <id>` | 编码、名称、状态、备注、`autoCreated`（是否由系统自动创建），以及创建、更新时间 |
| `input-schema [action]` | 离线查看 `create`、`update`、`warehouse-mappings.upsert` 的字段、约束和示例；支持 `--summary`、`--field` |

```bash
oms owners list --status ACTIVE --keyword BRAND --size 10 --fields id,code,name,status,autoCreated
oms owners get <owner-id>
oms owners input-schema update --summary
```

列表没有按来源筛选的参数；要找自动创建的货主，读出列表后看 `autoCreated`。首次写入前先读对应 schema，不能根据历史响应猜保存体。

## 第 2 节 新建、修改与删除

| 命令 | 用途与保存语义 |
|---|---|
| `create --data ...` | 必填 `code/name`，可选 `status`（缺省 `ACTIVE`）和 `remark` |
| `update <id> --data ...` | 只传要改的字段。CLI 先读取当前货主、保留没传的字段，再调用后端的整体保存接口。`remark:null` 清空备注；启用、停用也用它改 `status` |
| `delete <id>` | 还有手工映射时后端拒绝，CLI 不会自动清映射；不检查单据和库存是否还在用。零售商货主规则还引用它时不拦，删除后规则套用时跳过它，删除前可用 `oms retailers owner-rules by-owner --owner <id>` 查 |

编码在商户内唯一，服务端去掉首尾空白并转成大写，中间的空格保留。自动创建的编码常带空格（如 `NYDJ APPAREL LLC`），不要擅自改写。

```bash
oms owners create --data '{"code":"BRAND_OWNER","name":"Brand Owner"}' --preview
oms owners update <owner-id> --data '{"name":"Brand Owner US"}' --preview
oms owners update <owner-id> --data '{"status":"INACTIVE"}' --preview
oms owners update <owner-id> --data '{"remark":null}' --dry-run
oms owners delete <owner-id> --preview
```

以上示例不写入。用户确认后保持参数不变，换成 `--yes` 执行。`--preview` 在线读取当前货主并显示差异；`--dry-run` 离线输出目标与输入，不验证记录是否存在或重复，两者不能同时使用。货主接口没有版本字段，先读后合并不能防止并发修改被覆盖。保存后返回回读的货主；写入成功但回读失败时，回执保留 `accepted`、服务端结果和 `readbackError`，先按 ID 查询核实。网络超时或服务端异常时结果可能未知，不能盲重试。

改编码、改名对 Item WMS 的影响：
- 改编码：插件把已有的对应关系挪到新编码下，仍是原来那个 title。
- 改名：WMS 里 title 的名称不变，也不换成另一个 title，两边名称从此不一致。

停用、删除之后，仓库再报回这个货主的 title 时：
- 停用的货主在出库单、入库单（导入或仓库回报）绑定到它时自动改回启用，页面不额外提示；库存同步认到它不改回启用。
- 删除仍在使用的货主后，已绑定它的单据行仍记着原编号，按编号查不到名称；系统会用同一编码重新自动建一个货主，编号是新的，之后的单据和下次同步的库存挂到新货主上。

## 第 3 节 仓库映射：可选的手工覆盖

所有命令必须加 `--owner <货主ID>`。

默认不需要配置。没配手工映射时，下发带货主编码和名称，Item WMS 插件在整个 WMS 里按名称找 title：先用编码、再用名称去比 title 名称，整名一致、不分大小写、只认启用的，同名时取组织号最小的；找不到就在 WMS 新建一个。新建启用的货主时插件只按这个规则先找、找到就记下对应关系，找不到不建；第一次下发带这个货主的单子时才会在 WMS 里新建 title，写入前要告诉用户。对应关系记在插件里，这里不展示自动对应的结果。UNIS、自营仓没有自动对应，没配手工映射就原样传货主编码。配了手工映射，下发和仓库回报的归属判定都以手工值为准。

| 命令 | 输入与含义 |
|---|---|
| `warehouse-mappings list` | 只返回这个货主的手工映射 |
| `warehouse-mappings targets` | 可配置的仓库（启用且接了仓库插件）及各仓已有的 `mapping`；为 null 表示该仓走自动对应 |
| `warehouse-mappings candidates --location <id>` | 仓库插件的 title 候选，在整个 WMS 里按关键字搜，可能列出别家客户的 title；支持 `--keyword/--page/--size`，返回 `options/hasMore/pageNo/pageSize` |
| `warehouse-mappings upsert --data ...` | `locationId/externalValue` 必填；从候选选中时把 `value` 写为 `externalValue`、`label` 写为 `externalLabel`，手工输入省略 `externalLabel`；一仓一值，已有则替换 |
| `warehouse-mappings delete <映射ID>` | 清空手工值，这个仓库回到自动对应；CLI 先核实映射属于指定货主 |

```bash
oms owners warehouse-mappings targets --owner <owner-id> --size 10
oms owners warehouse-mappings candidates --owner <owner-id> --location <location-id> --keyword Brand --page 1 --size 20 --fields value,label
oms owners input-schema warehouse-mappings.upsert
oms owners warehouse-mappings upsert --owner <owner-id> --data '{"locationId":"2070000000000000301","externalValue":"ORG-16201","externalLabel":"Brand Owner"}' --preview
oms owners warehouse-mappings delete <mapping-id> --owner <owner-id> --preview
```

同一仓库里一对一：一个货主只有一个值，一个值也只能属于一个货主，已被别的货主占用时后端拒绝。候选没有总数，`hasMore=true` 表示可继续翻页；不要同时使用 `--section` 和分页参数，以免把远程页再次本地分页。插件不可用、没声明候选能力或请求失败时会返回空页，这不证明仓库里没有这个 title，可以手工输入已核实的值。

要让货主对上一个已知的仓库组织号，用手工映射指定，不要把组织号填成货主的编码或名称。删除手工映射不会删除仓库里的 title，也不修改历史单据。

## 第 4 节 自动创建

两种情况会自动建货主，记录都带 `autoCreated: true`，规则都是和 OMS 已有货主一样就直接认上、认不出才建：

- 导入的出库单、入库单上写的货主，按编码、仓库手工映射、名称（不分大小写）都认不出：按原文建，编码是原文转大写，名称是原文。导入前的试算只提示会建，不建。
- 仓库报回的 title：先认本仓手工映射，再按编码（插件识别出的编码，或组织号本身）、名称认，都认不出才建：Item WMS 插件把组织号翻成 WMS 里的名称，转大写当编码，原名当名称。

Item WMS 的每行库存都有 title，不指定时默认是客户自己，所以通常会有一个以商户公司名命名的自动创建货主。

自动创建的货主和手工建的一样可以改、停用和删除。停用和删除之后仓库再报回时的结果见第 2 节。
