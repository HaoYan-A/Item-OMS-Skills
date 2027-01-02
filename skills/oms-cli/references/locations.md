# 仓库与地点管理

管理 OMS 内的自营地点（`WAREHOUSE` / `STORE` / `VIRTUAL` / `DROPSHIP`）与外部仓储插件导入仓的档案、分仓路由属性和单仓元数据刷新。内置宿主使用 `oms_cli` 时将 `oms` 后的参数拆为 `args` 数组。

## 第 1 节 查询与筛选

```bash
oms locations list --type WAREHOUSE --enabled true --size 20
oms locations list --status active --source-status ACTIVE --receivable-enabled true --size 20
oms locations list --keyword 'CA' --size 10
oms locations list --tag Factory --size 20
oms locations get <locationId>
oms locations fulfillment-eligible
```

- `list` 支持的筛选参数：`--keyword`（按地点名称模糊查询）、`--type`（`WAREHOUSE | STORE | VIRTUAL | DROPSHIP`）、`--status`（`active | inactive | maintenance`）、`--enabled`（`true | false`）、`--source-status`（`ACTIVE | DETACHED`）、`--receivable-enabled`（`true | false`）、`--tag`（标签完全一致，区分大小写）。
- `fulfillment-eligible` 返回当前商户具备履约资格的仓库列表；具体自动分仓逻辑见[自动分仓规则](rules-dispatch.md)。

## 第 2 节 新建、编辑与插件单仓刷新

```bash
# 查看新建与编辑的完整 JSON Schema
oms locations input-schema create
oms locations input-schema update

# 新建自营仓
oms locations create --data '{"name":"CA Local Hub","code":"CA-HUB-01","type":"WAREHOUSE","addressCountry":"US","addressProvince":"CA","addressCity":"Ontario","addressStreet":"100 Main St","addressPostalCode":"91761","timeZone":"America/Los_Angeles","cutoffTime":"16:00"}' --preview
oms locations create --data '{"name":"CA Local Hub","code":"CA-HUB-01","type":"WAREHOUSE","addressCountry":"US","addressProvince":"CA","addressCity":"Ontario","addressStreet":"100 Main St","addressPostalCode":"91761","timeZone":"America/Los_Angeles","cutoffTime":"16:00"}' --yes

# 修改自营仓（或支持更新能力的插件仓）档案，未传字段保持原值
oms locations update <locationId> --data '{"name":"CA West Hub","contactName":"Warehouse Ops","contactPhone":"+1-909-555-0100"}' --preview
oms locations update <locationId> --data '{"name":"CA West Hub","contactName":"Warehouse Ops","contactPhone":"+1-909-555-0100"}' --yes

# 单仓从外部插件拉新元数据（仅限插件导入仓）
oms locations refresh <locationId> --preview
oms locations refresh <locationId> --yes
```

- **自营仓 vs 插件仓新建**：省略 `providerAppInstallationId` 时在 OMS 创建本地自营地点；在外部仓储插件建仓时，`providerAppInstallationId` 填插件的 **`installationCode`**（如 `inst_item-wms_a1b2c3d4`，不是数字 ID；服务端会自动推导 `providerAppId` 并同步调用插件建仓），此时 `code` 须满足 `^[A-Z0-9_-]{1,24}$`。
- **插件仓档案只读保护**：多数外部 WMS 导入仓不声明 `location.warehouse.update.v1`，直接调用 `locations update` 会被 CLI 预检拦截。修改 OMS 本地分仓属性请用第 3 节的 `routing-set`，修改仓库能力开关请用 `oms connections warehouses switches-set <locationId>`（见[仓库连接](connections-warehouse.md)）。
- **单仓刷新前置**：`refresh` 仅适用于已绑定外部插件且声明 `location.warehouse.get.v1` 的导入仓；自营仓无外部来源，调用会被拦截。批量拉取仓库列表请使用 `oms connections warehouses sync-run <installationCode> --resource locations`。

## 第 3 节 分仓路由属性（OMS 本地配置）

`routing-set` 仅更新 OMS 本地分仓路由字段，**对自营仓和外部插件导入仓均有效**，不调用外部仓储系统。

```bash
oms locations input-schema routing-set

# 更新优先级、截单时间与打单联系邮箱
oms locations routing-set <locationId> --data '{"priority":10,"timeZone":"America/Los_Angeles","cutoffTime":"15:30","handlingDays":1,"dailyOutboundLimit":500,"contactEmail":"ship@example.com"}' --preview
oms locations routing-set <locationId> --data '{"priority":10,"timeZone":"America/Los_Angeles","cutoffTime":"15:30","handlingDays":1,"dailyOutboundLimit":500,"contactEmail":"ship@example.com"}' --yes

# 配置覆盖区域与危险品资质（均采用整表替换，传 [] 清空）
oms locations routing-set <locationId> --data '{"shippingZones":[{"country":"US","provinces":["US-CA","US-NV"],"postalCodeRanges":["90001-90099"]}],"hazmatCertifiedClasses":["CLASS_9"]}' --yes

# 显式清空可空路由字段
oms locations routing-set <locationId> --data '{"clearFields":["dailyOutboundLimit","cutoffTime"]}' --yes
```

关键字段约束：

| 字段 | 约束与语义 |
|---|---|
| `priority` | 非负整数，**数值越小优先级越高**（默认 100） |
| `shippingZones` | 整表替换（传 `[]` 清空）；`country` 须为 ISO 3166-1 两位大写国码（如 `US`），`provinces` 为 ISO 3166-2 州省码（空数组表示覆盖全国），`postalCodeRanges` 可选 |
| `hazmatCertifiedClasses` | 整表替换（传 `[]` 清空）；取值 `CLASS_1` 到 `CLASS_9` |
| `timeZone` | 严格 IANA 时区名（如 `America/Los_Angeles`），**不接受固定偏移**（如 `+08:00`、`UTC-8`） |
| `cutoffTime` | 当日截单时间，24 小时制 `HH:mm`（按该仓 `timeZone` 解释） |
| `handlingDays` / `dailyOutboundLimit` | 非负整数：作业准备天数 / 每日出库上限 |
| `latitude` / `longitude` | 纬度 `[-90, 90]`、经度 `[-180, 180]` |
| `contactEmail` | 仓库发件联系邮箱（供运单打单等场景使用） |
| `clearFields` | 显式清空以下可空字段：`timeZone`、`cutoffTime`、`handlingDays`、`dailyOutboundLimit`、`latitude`、`longitude`、`contactEmail` |

标签用 `tags-set` 改，自营仓和插件仓都能打，只存在 OMS，仓库同步不会覆盖。**整组替换**，改之前先 `get` 取现有 `tags`，传 `[]` 清空；最多 20 个，每个最长 32 字，大小写不同算同一个。自动化规则可以按标签判断仓库。

```bash
oms locations tags-set <locationId> --data '{"tags":["Factory","Overseas"]}' --preview
oms locations tags-set <locationId> --data '{"tags":["Factory","Overseas"]}' --yes
```

与仓库开关的分工：
- 决定仓库是否参与履约/对外可售/收货/退货/追踪库存（`enabled`、`fulfillableEnabled`、`sellableEnabled`、`receivableEnabled`、`returnableEnabled`、`inventoryTracked`），走 `oms connections warehouses switches-set <locationId>`（见[仓库连接](connections-warehouse.md)）。
- 决定订单如何按区域、优先级或承运偏好选仓，走[自动分仓规则](rules-dispatch.md)。

## 第 4 节 删除地点（高危红线）

```bash
oms locations delete <locationId> --preview
oms locations delete <locationId> --yes
```

- 仅允许删除自营地点，或声明了 `location.warehouse.delete.v1` 的插件仓；不支持删除的插件仓应改用停用开关或卸载仓库连接。
- **高危红线**：`locations delete` 在 `--preview` 返回 `risk: "high"` 并展示当前编码、状态和库存总量；**即使首轮要求「直接删」，也必须先执行 `--preview` 并停下来向用户确认无在库库存与在途单据，等用户在新一轮明确同意后再带 `--yes` 提交**。
