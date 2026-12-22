# 零售商

## 第 1 节 查询与参数发现

本分册覆盖零售商列表、启用页和详情页的资料、SKU 映射、仓库映射、货主规则，以及批量设置和订单导入自动建策略。命令使用 `oms retailers`；当前源码包版本为 `0.1.0`，实际安装版本用 `oms --version` 查询。不要把包版本、代码合并或本地测试当作生产已发布的证明。

内置宿主调用 `oms_cli` 时，参数数组省略 `oms`，上下文由宿主提供。外部使用已经登录的 profile、租户和商户。所有 ID 使用查询返回的十进制字符串，不能转成浮点数。

```bash
oms --version
oms retailers --help
oms retailers input-schema
oms retailers input-schema update --summary
oms retailers input-schema update --field shipmentConfirmationOrderSources
oms retailers input-schema warehouse-mappings.upsert
oms retailers sku-mappings import --help
```

`input-schema` 离线返回真实字段、类型、必填项、约束和示例；动作包括 `create`、`update`、`batch-settings`、`builtin.enable`、`auto-create.update`、`warehouse-mappings.upsert`、`sku-mappings.create`、`sku-mappings.update`、`owner-rules.create`、`owner-rules.update`。首次写入前读取对应 schema，不能根据历史响应猜保存体。

| 命令 | 参数与结果 |
|---|---|
| `list` | 默认只看 `ACTIVE`；`--status ACTIVE｜INACTIVE｜NOT_ENABLED｜ALL`、`--keyword`、`--source BUILTIN,CUSTOM,AUTO_CREATED`；按页面合并商户记录和未启用内置目录后筛选、分页 |
| `get <id>` | 商户零售商资料、通知约定、内置引用与时间；返回 `merchantRetailerId` 和 `usableForOrders` |
| `builtin list` | 活跃内置目录；`--keyword`、`--available`；返回已经关联的 `merchantRetailerId` 和 `merchantStatus` |
| `builtin get <id>` | 内置业务账户、默认时区、全部推荐值、理由、来源链接与关联的商户记录 ID |
| `recommendations <id>` | 当前商户记录与关联内置推荐逐项对比，含 `currentValue`、`value`、`matches` |

`list` 的 `NOT_ENABLED` 与页面一致，包含停用商户记录和从未启用的内置目录；`INACTIVE` 只看停用商户记录。`source` 可用逗号组合，自动建记录单列 `AUTO_CREATED`。列表会遍历后端所有页再合并，关键字匹配编码、名称和品牌，避免只在一页内筛选。

**建单、渠道默认零售商和映射维护只接受商户记录 ID。** 使用 `merchantRetailerId`，同时确认 `usableForOrders=true`。未启用内置行的 `id`、`merchantRetailerId` 都为 null，`builtinRetailerId` 仅用于 `builtin get/enable`。已有但停用的内置关联仍是一条商户记录，应对该商户 ID 启用，不能重复创建。

```bash
oms retailers list --size 10 --fields merchantRetailerId,code,name,usableForOrders
oms retailers list --status ALL --source AUTO_CREATED --size 10
oms retailers list --status NOT_ENABLED --source BUILTIN --keyword Amazon --size 10
oms retailers builtin list --available --size 10
oms retailers get <merchant-retailer-id>
oms retailers builtin get <builtin-retailer-id> --section recommendedConfig --size 10
```

读命令支持 `--page/--size`、`--fields` 和 `--section`，`size` 为 1–100。`--fields` 是逗号分隔字段路径；`--section` 可选择嵌套对象或对嵌套数组分页。仓库插件候选的分页方式见第 5 节。

## 第 2 节 新建、资料维护与启停

| 命令 | 用途与保存语义 |
|---|---|
| `create --data ...` | 自建零售商，必填 `code/name`，其他字段采用页面缺省值 |
| `update <id> --data ...` | 只提交要修改的资料字段。CLI 先读取当前记录，保留内置关联和未指定的约定后，再调用后端全量保存接口 |
| `set-status <id> --status ACTIVE｜INACTIVE` | 走基础信息端点切换状态，保留编码、名称、备注与所有贸易约定 |
| `delete <id>` | 删除记录；仍被映射、渠道绑定或业务记录引用时由后端拒绝，不自动解除引用 |

创建缺省为 `ACTIVE`、`fulfillmentCommitmentMode=INHERIT`、允许分批和合并发货、关闭截止检查与原始 SKU 兜底、修订发货确认后重发。时区和可空约定未设置；通知来源不限。内置关联记录的编码与名称不可改。

资料覆盖时区、履约确认模式、确认时限/提醒、提前派发天数、缺货承诺日期、最晚发货/取消检查、原始 SKU 兜底、分批/合并发货、默认运费/装箱单/发货方式，以及发货确认和 ASN 的发送时机、来源与等待时间。完整字段与枚举以 `input-schema update` 为准。

```bash
oms retailers create --data '{"code":"MY_RETAILER","name":"My retailer","timeZone":"America/Los_Angeles"}' --preview
oms retailers update <merchant-retailer-id> --data '{"allowPartialShipment":false,"shipmentConfirmationOrderSources":["EDI"]}' --preview
oms retailers update <merchant-retailer-id> --data '{"remark":null}' --dry-run
oms retailers set-status <merchant-retailer-id> --status INACTIVE --preview
```

以上示例不写入。提交时在用户授权范围内换成 `--yes`；不要为探测合法值反复真实保存。`--preview` 在线读取当前数据并显示差异；`--dry-run` 离线输出目标与输入，不验证记录存在、重复、引用或服务端业务规则。两者不能同时使用。

省略字段保留当前值；允许为空的字段显式 `null` 才清空或恢复缺省。两种通知的来源白名单传 null 或空数组都表示不限制。来源值为 `MANUAL/API/EDI/SALES/WAREHOUSE/TRANSFER/PURCHASE_RETURN`，不能重复。发货确认时机 null 跟随商户默认，`NONE` 明确不发；ASN 时机 null 表示不发。ASN 等待时间为 1–72 小时，null 按 2 小时。

零售商资料接口没有版本字段，CLI 回读合并不能保证并发修改无覆盖。保存后返回实际回读资料。若写入已成功而回读失败，回执保留 `accepted`、服务端结果及 `readbackError`；先用 ID 查询核实。网络超时或服务端异常的写入结果可能未知，不能盲重试，也没有销售建单的重放式幂等保证。

## 第 3 节 内置启用与推荐配置

`builtin enable <builtin-id> --data '{}'` 创建一条 ACTIVE 商户记录。编码、名称取内置定义，时区预填默认时区，全部推荐配置先应用，再合入 `--data` 中明确指定的例外。`--data` 仍须提供，可以是 `{}`；它不能更改内置身份或启用状态。

`apply-recommended <merchant-id> --fields <字段列表>` 只采纳勾选项，其他资料保持当前值。`--fields all` 明确采用这家当前的全部推荐。先查询 `recommendations` 或 `builtin get`，从真实 `recommendedConfig[].field` 选字段；不能猜推荐值或来源。

```bash
oms retailers builtin enable <builtin-retailer-id> --data '{}' --preview
oms retailers builtin enable <builtin-retailer-id> --data '{"defaultRequirePackingList":false}' --dry-run
oms retailers recommendations <merchant-retailer-id>
oms retailers apply-recommended <merchant-retailer-id> --fields allowPartialShipment,defaultShipMethod --preview
```

启用前 CLI 检查当前商户是否已关联该内置行；已存在时返回已有商户 ID 并拒绝重复创建。成功启用后保存回执中的 `merchantRetailerId`，后续查询、映射和建单都用它。

## 第 4 节 批量设置与自动建策略

`batch-settings --data ...` 要求显式 `ids` 和非空 `settings`。只修改每个 `{field,value}` 指定的约定，其他项保留；不能批量改编码、名称、状态或备注。`value:null` 恢复该项缺省，字段和 ID 都不能重复，最多 2000 个 ID。预览包含实际找到的记录及 `missingIds`；提交保留服务端的 `updatedCount/unchangedCount/missingCount`，不能把已删除跳过的记录算成功。

```bash
oms retailers input-schema batch-settings
oms retailers batch-settings --data '{"ids":["2070000000000000101","2070000000000000102"],"settings":[{"field":"allowMergeShipment","value":false},{"field":"advanceShipNoticeWaitHours","value":null}]}' --preview
oms retailers auto-create get
oms retailers auto-create update --data '{"orderImportEnabled":true}' --preview
```

上述 ID 为示例，执行前换成本轮查询且用户选择的 ID。

`auto-create get/update` 管理订单导入时自动新建未知零售商的开关，以及新记录的发货确认/ASN 初始值。`update` 接受补丁，先读取当前完整设置、保留其余初始值，并带回真实 `version`。

```bash
oms retailers input-schema auto-create.update
oms retailers auto-create update --data '{"orderImportEnabled":true,"shipmentConfirmationTiming":"NONE"}' --if-version <刚读到的数字版本> --preview
oms retailers auto-create update --data '{"orderImportEnabled":true}' --if-version new --preview
```

`new` 仅用于 `get` 返回 `version:null` 的首次保存，已有行使用返回的数字版本。发生冲突后重新读取并审阅差异，不只换版本重发旧内容。这些初始值只影响随后自动建出的零售商；要修改已有记录，使用资料或批量设置。

## 第 5 节 仓库映射

所有命令必须加 `--retailer <商户零售商ID>`。

| 命令 | 输入与含义 |
|---|---|
| `warehouse-mappings list` | 仅返回这家零售商的手工映射格 |
| `warehouse-mappings targets` | 可配置仓库及各仓已有 `mapping`，未手工配置时为 null |
| `warehouse-mappings candidates --location <id>` | 仓库插件零售商候选；支持 `--keyword/--page/--size`，返回 `options/hasMore/pageNo/pageSize` |
| `warehouse-mappings upsert --data ...` | `locationId/externalValue` 必填；候选选择时传 `externalLabel`，自由输入省略它；一仓一值，已有则替换 |
| `warehouse-mappings delete <映射ID>` | 清空手工值，恢复该仓的默认匹配；CLI 先验证映射属于指定零售商 |

```bash
oms retailers warehouse-mappings targets --retailer <merchant-retailer-id> --size 10
oms retailers warehouse-mappings candidates --retailer <merchant-retailer-id> --location <location-id> --keyword Target --page 1 --size 20 --fields value,label
oms retailers warehouse-mappings upsert --retailer <merchant-retailer-id> --data '{"locationId":"2070000000000000301","externalValue":"ORG-42","externalLabel":"Warehouse retailer"}' --preview
oms retailers warehouse-mappings delete <mapping-id> --retailer <merchant-retailer-id> --preview
```

候选没有总数；`hasMore=true` 表示可继续翻页，不能伪造 total 或据一页结果推断不存在。不要同时使用 `--section` 和分页参数，以免把远程页再次本地分页。插件不可用时后端可能返回空候选；这不证明仓库中没有零售商。未绑定插件时可手工输入值。

默认不需要配置手工映射：下发时带零售商编码，Item WMS 插件按名称对应仓库零售商；这里不展示插件自动匹配出的结果。删除手工映射不会删除仓库里的零售商，也不修改历史出库单。

## 第 6 节 SKU 映射与 Excel

所有命令必须加 `--retailer <商户零售商ID>`。零售商 SKU 在本零售商内忽略大小写唯一，我方规格也只能占用一次。

| 命令 | 输入与结果 |
|---|---|
| `sku-mappings list` | `--keyword` 匹配零售商 SKU、我方 SKU、商品名或条码；后端分页 |
| `sku-mappings get <映射ID>` | 在指定零售商下查完整映射，不接受其他零售商的映射 ID |
| `sku-mappings variants` | `--keyword` 查询页面选品器的 ACTIVE 商品规格；返回可提交的规格 `id` |
| `sku-mappings create --data ...` | 必填 `retailerSku/masterVariantId`；由后端验证商户归属、未归档及一对一约束 |
| `sku-mappings update <映射ID> --data ...` | 可只改一个字段，另一个先回读并保留 |
| `sku-mappings delete <映射ID>` | 删除映射，已认货订单保留原结果，后续订单不再用它认货 |
| `sku-mappings template --out <路径>` | 下载真实带鉴权的 XLSX 模板，仅新建文件，不覆盖现有输出 |
| `sku-mappings import --workbook <路径>` | `--preview` 真实在线试算，`--yes` 执行；`--dry-run` 离线计划；`--overwrite true｜false` 控制冲突覆盖，默认 false |

```bash
oms retailers sku-mappings list --retailer <merchant-retailer-id> --keyword SKU --size 10
oms retailers sku-mappings variants --retailer <merchant-retailer-id> --keyword IPHONE17 --size 10
oms retailers sku-mappings create --retailer <merchant-retailer-id> --data '{"retailerSku":"I17","masterVariantId":"2070000000000000601"}' --preview
oms retailers sku-mappings template --retailer <merchant-retailer-id> --out retailer-sku-template.xlsx
oms retailers sku-mappings import --retailer <merchant-retailer-id> --workbook retailer-skus.xlsx --overwrite false --preview
oms retailers sku-mappings import --retailer <merchant-retailer-id> --workbook retailer-skus.xlsx --overwrite false --yes
```

工作簿由用户提供或在已授权工作区按真实数据填写，不能为了通过示例编造 SKU。受控宿主内 `--workbook/--out` 使用工作区相对路径，经统一文件访问器读写，禁止绝对路径、越界、软链或覆盖现有输出。`--workbook` 也可以给网址或 base64，见 [传文件](file-sources.md)。CLI 按内容识别 XLSX/XLS，单文件上限 20 MiB；服务端读取第一个工作表，最多 1000 条数据行。模板的两列为零售商 SKU 和我方 SKU（列键 `retailerSku/masterSku`），不是规格 ID；我方 SKU 查找区分大小写并排除归档规格。

预览直接上传到只读试算端点，不创建临时文件记录、不写映射；只读宿主可以执行。输出 `data.context.result` 保留 `total/created/overwritten/unchanged/conflict/invalid/issues`；每条 issue 包含真实行号、两个 SKU、`CONFLICT/INVALID` 和原因。提交结果在 `data` 原样保留这些字段，并附工作簿路径、大小和摘要及覆盖策略。

默认冲突行跳过；显式 `--overwrite true` 才会把既有零售商 SKU 改指向另一规格，一对一约束仍有效。无效行跳过，其余有效行一起提交，存在 issues 的 HTTP 成功不是全表成功。执行时后端重新计算，预览不是锁定的提交计划；若数据或覆盖意图变化，重新预览并确认。读写阶段的失败要保留行错误或原始错误，不自动改 SKU、不自动开启覆盖，也不自动重复提交。

## 第 7 节 货主规则

规定这家零售商的出库行从哪些货主出货。一条规则是「一组商品 / SKU → 一组有序货主」：全部商品规则（`ALL_PRODUCTS`）每个零售商最多一条、没有明细；指定商品规则（`SELECTED_PRODUCTS`）可以建多条，同一零售商内同一商品、同一 SKU（忽略大小写）只能出现在一条规则里。除 `by-owner` 外，命令都要加 `--retailer <商户零售商ID>`。

| 命令 | 输入与结果 |
|---|---|
| `owner-rules list` | 这家零售商的全部规则，按创建先后；货主带编码、名称、状态，已删除的货主三项都为 null |
| `owner-rules get <规则ID>` | 在指定零售商下查一条规则，不接受其他零售商的规则 ID |
| `owner-rules create --data ...` | 必填 `scope/ownerIds`；指定商品规则至少一项 `items`，每项是 `{"masterVariantId":...}`（规格 ID 用 `sku-mappings variants` 查）或 `{"sku":...}` |
| `owner-rules update <规则ID> --data ...` | 只给 `ownerIds` 或只给 `items` 时，另一项先回读保留；范围建好后不能改，要换就删了重建 |
| `owner-rules delete <规则ID>` | 删除规则，已建的出库单不受影响 |
| `owner-rules by-owner --owner <货主ID>` | 哪些零售商的规则用到了这个货主；删除货主不受它拦，删除前用它提示 |

```bash
oms retailers input-schema owner-rules.create
oms retailers owner-rules list --retailer <merchant-retailer-id>
oms retailers owner-rules create --retailer <merchant-retailer-id> --data '{"scope":"ALL_PRODUCTS","ownerIds":["<owner-id>","<second-owner-id>"]}' --preview
oms retailers owner-rules create --retailer <merchant-retailer-id> --data '{"scope":"SELECTED_PRODUCTS","ownerIds":["<owner-id>"],"items":[{"masterVariantId":"<variant-id>"},{"sku":"198562337853"}]}' --preview
oms retailers owner-rules update <rule-id> --retailer <merchant-retailer-id> --data '{"ownerIds":["<second-owner-id>","<owner-id>"]}' --preview
oms retailers owner-rules by-owner --owner <owner-id>
```

套用口径：出库单建行（页面手工建、接口 / EDI / Excel 导入、履约派单）和改单加行时，只给**没有货主**的行套规则，报文或页面上已经给了货主的行不动。先看指定商品规则：行上有商品就按商品比，接口或 EDI 导入的行没有商品时，看行的仓库货号是不是所选商品在发货仓绑定的货号；再看输入的 SKU 是否等于行的 SKU 或仓库货号。商品命中优先于 SKU 命中，都没命中才用全部商品规则。规则里的货主按优先级排，一行只给一个货主：取第一个在发货仓够发这一行的，都不够取第一个。够不够按库存规则的「可用」算；自动分仓派出的单按派出它的那一步的库存口径算，不核库存的步直接取第一个；同一张单里排在前面的行先扣。已删除的货主跳过，停用的会改回启用。

自动分仓也按规则：销售单的零售商配了规则时，命中规则的行在每个候选仓的可发量只算规则货主里单个货主最多的那份（一行只落一个货主，不相加），平台预占按货主扣。规则在建单时定到行上，之后改规则或删规则不影响已建的单，已下发的单也不会重新套用；换仓、自动分仓重落时按新仓重新挑；页面上改了行货主，这一行的规则来源随之清空。不要为了换货主去改规则后等旧单变化，旧单要改货主走改单。

