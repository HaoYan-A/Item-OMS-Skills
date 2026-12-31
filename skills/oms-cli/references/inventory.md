# 库存页面操作

库存入口是 `oms inventory`。内置助手调用 `oms_cli` 时传入从 `inventory` 开始的参数数组。以下例子中的 ID 从当前商户的查询结果取得。

## 从 SKU 找到库存

```sh
oms inventory list --keyword APP-USB-C --size 10
oms inventory list --keyword APP-USB-C --warehouse APL-CA-01 --owner APPLE
oms inventory list --location-id 101 --location-id 102 --has-in-transit true --size 10
oms inventory list --owner-id 301 --fields locationItemId,externalItemCode,onHandBaseQty,ownerPhysicalAvailableBaseQty
oms inventory get 201
oms inventory get 201 --fields externalItemCode,availableBaseQty,locations.locationName,locations.baseUomCode,locations.availableBaseQty
```

列表按仓库 SKU 汇总。仓库筛选同时收窄命中商品和数量合计，`locationCount` 表示该 SKU 商品档案覆盖的仓库总数。货主筛选下看 `ownerPhysicalAvailableBaseQty`。商户口径的 `availableBaseQty`、平台预占和在途在货主维度会返回 `null`，已知库存为零时返回 `0`。

`--warehouse` 可重复，`--owner` 单选。两者都接受精确名称、编码或 OMS ID。CLI 使用页面相同的仓库和启用货主清单解析名称，重名时返回候选 ID。已有 ID 也可直接用 `--location-id` 和 `--owner-id`。

常用列表默认每页 20 条。`--size -1` 会通过普通分页取齐筛选结果，`page.total` 是全部命中条数。如果读取过程中总数变化，CLI 提示重查。明细较多时优先缩小筛选或用 `--fields` 选择字段。

详情使用 **`locationItemId`**，即列表返回的 OMS 仓库商品档案 ID。仓库 ID 是 `locationId`，仓库系统内部货号是 `externalItemId`。这三种标识用途不同。同一 SKU 可以来自多个仓库系统，详情的每个仓库行都带自己的两个商品标识和基础单位。跨仓基础单位有差异时，按仓库行解释数量；列表合计沿用页面口径。

`get` 一次给出在仓、可用、仓库占用、OMS 预占、残次、冻结、在途、仓库和货主分布、单位换算选项、同步时刻、可用公式及低库存阈值。用 `--fields availabilityRule` 看商户当前生效的可用公式。用 `--fields thresholds.global` 单独取当前档案的跨仓阈值。辅助查询失败时查 `sectionErrors`；此时该区块的空值表示查询失败。分布较多时可用 `--page`、`--size` 分页，查看 `pages` 的总数。

## 数量来自哪里

```sh
oms inventory bucket 201 AVAILABLE --location-id 101 --size 10
oms inventory bucket 201 OMS_ALLOCATED --keyword OB- --size 10
oms inventory bucket 201 IN_TRANSIT --page 2 --size 1
oms inventory lines 201 --location-id 101 --keyword LOT- --size 20
oms inventory ledger 201 --location-id 101 --reason ALLOCATE --reason RELEASE --size 20
```

| 数量桶 | CLI 返回的依据 |
|---|---|
| `AVAILABLE` | 应用商户公式后的可用量、带符号的公式项，以及可用实物明细。公式值与明细合计的口径可能不同。 |
| `WMS_RESERVED` | 仓库已占用的行、数量、仓库单号和可核实的 OMS 出库单。 |
| `OMS_ALLOCATED` | 平台预占的出库单、订购量、已拣量、已发量和本单占用贡献。 |
| `DAMAGED`、`HOLD` | 对应仓库的残次或冻结实物行，可继续看批次、序列号、货盘和收货时间。 |
| `IN_TRANSIT` | 这个 SKU 在各仓库的在途入库单，`--location-id` 只看一个仓。按入库单分页，每张单的 `quantities` 分单位返回仓库申报量，桶头显示库存基础单位的在途余额。 |

桶命令的 `--fields` 选择来源记录字段，`page.total` 给出来源记录总数。出库单号可从预占行的 `outboundOrderId` 或明细、账本的 `outboundOrder.outboundOrderId` 继续查询；入库用 `inboundOrderId`。反查遇到多个同号出库单时会列出 `outboundCandidates`。未匹配及查询失败分别标成 `not_found` 和 `unavailable`，保留原单号。账本中的 `qtyDelta` 是带正负号的过账增量。一般明细与账本分别使用 `lines` 和 `ledger`；`--reason` 可重复传。三个内部对账标识 `INBOUND-IN-TRANSIT-SYNC`、`INBOUND-ARRIVAL-PREDICT`、`OUTBOUND-CLAIM-SYNC` 表示系统对账单据。

## 商品低库存阈值

```sh
oms inventory low-stock 201
oms inventory low-stock 201 --location-id 101
oms inventory low-stock 201 --set 12.5 --dry-run
oms inventory low-stock 201 --set 12.5 --yes
oms inventory low-stock 201 --location-id 101 --set 3 --yes
oms inventory low-stock 201 --location-id 101 --inherit --yes
oms inventory low-stock 201 --inherit --yes
```

每次只操作一条线。省略仓库表示当前档案的跨仓全局线，带仓库表示该仓商品的仓级线。全局线按当前商户的 `externalItemId` 生效，共用此货号的仓库共享这条线。商品覆写优先于同档商户默认值，两者都空时返回 `NOT_MONITORED`。各仓继承商户仓级线。仓级 `belowThreshold` 只在可用量严格小于有效阈值时为真。正数最多 14 位整数、6 位小数。清空或恢复默认用 `--inherit`。

保存时 CLI 解析目标仓库和货号，读取现有版本，提交后再读生效值。回执的 `before` 是原覆盖值，`current` 是回读结果，`matchesRequested` 表示回读是否符合要求。版本冲突、超时或回读失败时，通过同一商品和仓库的 `low-stock` 重新核实。只读宿主可查询和执行 `--dry-run`。这项操作只修改预警阈值，库存数量来自仓库和 OMS 业务过账。

## 页面与 CLI 输入输出对照

| 命令 | 输入 | 输出 |
|---|---|---|
| `list` | 关键词、多个仓库、货主、有在途、页码、字段 | SKU 列表及在所选范围的基本数量，附详情 ID |
| `get <id>` | 列表返回的档案 ID、字段、分布分页 | SKU 基本信息、七项数量、各仓及货主分布、单位、可用口径、同步信息、阈值 |
| `bucket <id> <数量桶>` | 六类可下钻的数量桶，可选仓库、分页、记录字段，可搜索实物行或预占来源 | 选定范围的桶值、单位和来源明细，相关入库或出库单 ID |
| `lines <id>` | 仓库、关键字、四个实物桶之一、分页、字段 | 库存实物行、单位、数量、批次、序列号、货盘和单号 |
| `ledger <id>` | 仓库、可重复的过账原因、分页、字段 | 带符号的过账记录、桶、来源和相关出库单 |
| `low-stock <id>` | 读当前值，或选择一项 `--set`、`--inherit`；可选仓库，写入时确认 | 商品全局或仓库阈值、继承来源、版本及写后回读 |
| `items`、`item <id>` | 既有列表条件或档案 ID | 原始库存列表或原始详情，适用于已有脚本 |
| `location-inventories` | 可选仓库 ID、外部商品档案号、分页 | 商品在仓库的库存余额行 |
| `by-location <仓库ID>` | 仓库、关键词、分页 | 一个仓库的 SKU 库存清单 |
| `location-items` | `--installation-code` 仓库连接、`--keyword`、分页 | 该连接下匹配的仓库商品档案及单位 |
| `location-item-by-code` | `--code` 仓库 SKU | 一个匹配的仓库商品档案或空值。同码有多个来源时以库存详情的每仓标识为准 |

页面上的刷新、重置筛选、复制和翻页对应重查、调整筛选、读取标识和分页。仓库、出入库单通过返回的 ID 进入各自模块。库存规则设置、成本、渠道推送和仓库连接同步各有独立入口。

跨 SKU、跨期或按货主/仓库分组的复杂问题使用只读 SQL。库存余额看 `location_item_inventory`，期间变化看 `inventory_ledger_entry`，仓库原始行看 `plugin_inventory`。核对物理余额与商户可用量时先查 `availabilityRule`。SQL 的明细查询应按仓库和外部商品档案限定，跨连接查询同时核对连接身份与单位。[库存数据字典](../../oms-sql/references/inventory.md) · [只读 SQL 指南](../../oms-sql/SKILL.md)
