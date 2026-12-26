# 商品主数据

示例以独立 CLI 的 `oms` 命令展示；Native 使用 `oms_cli` 参数数组，去掉 `oms` 并按原参数顺序传入，内联 JSON 作为一个字符串参数。业务选择与确认按 [oms-cli](../SKILL.md) 的实际宿主分支处理：优先调用实际 ask 工具，正文同时告知用户未看到卡片时如何回复确认；工具缺失或明确失败时按 [确认流程](../../oms-product/references/confirmation-flow.md) 等待明确文本确认，不绕过宿主强制审批。执行遵守宿主现有权限模式与 CLI guard。

## 第 1 节 判断与读取

先确认用户要维护 OMS 主商品、SKU 还是渠道草稿。`product` 是主商品，`variant` 是 SKU，`listing` 是渠道商品；同名不等于同一对象。通用属性、SKU 变体轴与渠道特殊字段不能混为一谈。

以下表格所有命令前加 `oms catalog`，ID 用查询返回的十进制字符串；列表从小页开始。用途合并展示，但逗号分隔的是独立单接口命令。

| 命令 | 用途 / 输入 |
|---|---|
| products, product <id> | 主商品列表/详情；列表可筛 status（重复）、brand-name、category-id/name、product-type/class |
| variants, variant <id> | SKU 列表/详情；product-id、status、id（重复） |
| product-create | `--data` 创建主商品，内含至少一个 variants |
| product-update <id> | `--data` 修改商品自身字段，带最新 version，不级联 SKU |
| variant-create <productId>, variant-update <id> | 添加 SKU / 修改 SKU；更新带最新 version |
| variant-matrix-update <productId> | `--data --yes` 全量矩阵；带商品 version、全部非归档 SKU 的 knownVariantVersions 及目标 variants，未保留 SKU 可能被归档 |
| bundle-update <productId> | `--data --yes` 原子更新商品、bundleVariant、bundleBom；各版本取详情，不能用普通矩阵代替 |
| archive <productId>, variant-archive <id> | `--yes` 归档；商品归档会连同全部 SKU，解除渠道映射，保留仓库映射和单位，不是物理删除，以后可以恢复 |
| product-locked-fields-update <productId>, variant-locked-fields-update <id> | `--data` 的 add/remove 字段锁；按详情携带 version，不能猜锁字段 |
| consumables, consumable <id> | 耗材分页列表/详情；列表支持 `--type`、`--status`、`--keyword`、`--page`、`--size`，仅查询无耗材写命令 |
| brands, brand <id>, brands-active | 品牌列表/详情/有效候选 |
| brand-create, brand-update <id>, brand-delete <id> | create/update 用 `--data`，delete 用 `--yes` |
| categories, category <id>, categories-active | 类目列表/详情/有效候选；可筛 parent-id |
| category-create, category-update <id>, category-delete <id> | create/update 用 `--data`，delete 用 `--yes` |
| attributes, attribute <id>, attributes-active | 属性列表/详情/有效候选；scope 筛选 |
| attribute-create, attribute-update <id>, attribute-delete <id> | 属性定义与值选项维护；create/update 用 `--data`，delete 用 `--yes` |
| attribute-form-schema | 按 category-id、family-id、scope 解析表单，不凭名称猜字段类型 |
| category-attributes, category-attributes-update <categoryId> | 读用 `--category-id`；写 `--data --yes` 全量替换模板 |
| families, family <id>, family-create, family-update <id> | 产品族列表/详情/创建/修改；写用 `--data` |
| family-enable <id>, family-disable <id>, family-delete <id> | 启用/停用/删除；后两者用 `--yes` |
| family-attributes <familyId>, family-attributes-update <familyId> | 读可带 owner-level；写 `--data --yes` 全量替换属性 |
| family-categories <familyId>, family-categories-update <familyId> | 查询/全量替换类目；写 `--data --yes` |
| family-form-schema <familyId> | category-id、scope 解析产品族表单 |
| category-families, category-families-update <categoryId> | 读 `--category-id`、可选 `--active-only true`；写 `--data --yes` 全量替换 |
| plugin-extensions | `--scope MASTER_PRODUCT\|MASTER_VARIANT\|CHANNEL_LISTING` 读取安装插件扩展定义 |
| summary, management-summary | 商品概览 / 商品管理计数 |

## 第 2 节 输入示例与版本

以下为真实请求字段形状，ID、编码和版本仅为示例，必须替换成本轮读取且经用户确认的值。不要执行示例来制造测试数据。

```bash
oms catalog products --keyword COTTON-TEE --size 10
oms catalog product 2070000000000000001
oms catalog variants --product-id 2070000000000000001 --size 10
oms catalog attribute-form-schema --category-id 2070000000000000010 --scope PRODUCT_ATTRIBUTE
oms catalog consumables --status ACTIVE --keyword mailer --page 1 --size 10
oms catalog consumable 2070000000000000020
oms catalog product-create --data '{"code":"COTTON-TEE","name":"Cotton T-shirt","productClass":"SIMPLE","productType":"PHYSICAL_PRODUCT","status":"DRAFT","uomCode":"EA","consumableIds":["2070000000000000020","2070000000000000021"],"variants":[{"sku":"COTTON-TEE-WHITE","name":"White","variantClass":"SIMPLE","uomCode":"EA","basePrice":"19.90","currency":"USD"}]}'
oms catalog product-update 2070000000000000001 --data '{"version":2,"name":"Cotton T-shirt White","consumableIds":["2070000000000000020","2070000000000000021"]}'
oms catalog product-update 2070000000000000001 --data '{"version":3,"consumableIds":[]}'
oms catalog variant-update 2070000000000000002 --data '{"version":3,"basePrice":"21.90","currency":"USD"}'
oms catalog product-locked-fields-update 2070000000000000001 --data '{"version":3,"add":["name"],"remove":[]}'
oms catalog archive 2070000000000000001 --yes
```

`--data @payload.json` 适合大矩阵/组合体；也支持 stdin。CLI 原样传递 `version`、数组和 null，不生成版本、不合并并发差异、不计算 SKU 笛卡尔积。版本冲突后重新读取、解释差异、重新确认，不能只改 version 再发旧内容。字段的 null/空数组含义依端点而异，不能统一当“不修改”。

创建前实际读取本分册，先根据用户资料和 schema 形成可解释草稿，一次列出全部 SKU 缺失或不确定内容；Agent 可给建议，但品牌/类目 ID、SKU、条码、重量、价格不能编造。主商品 `code` 合法，SKU 编码用 `sku`；售价用 `basePrice`，不是 `price`；单位用 `uomCode/weightUom/dimensionUom`，不是 unit/weightUnit/dimensionUnit。多规格用 `productClass=VARIATION_PARENT`，实体商品用 `productType=PHYSICAL_PRODUCT`，不是 `MULTI`；规格定义为 `options=[{name,values:[{value}]}]`，SKU 选项为 `selectedOptions={轴名:值}`，不是 specs 数组。不能因命令帮助或 dry-run 没报错就声称输入契约已验证，更不能先正式创建再逐项补首个错误。替换矩阵、BOM、模板前先读现有集合，向用户列出保留、新增、删除项；空数组不能作为省略字段的替代。

## 第 3 节 可发布状态的逐 SKU 检查

保存后状态是 ACTIVE 的商品，每个 SKU 检查下列11项；DRAFT、INACTIVE 不检查。Agent 应一次展示缺项清单；后端只报首个缺项，不能为探测而反复尝试真实创建。下面是当前创建/状态校验契约，不代表渠道全部要求；规则变化以对应接口为准。

| 类别 | 必填字段 |
|---|---|
| 基本（3项） | `sku`、`name`、`uomCode` |
| 价格（2项） | `basePrice`、`currency` |
| 重量尺寸（6项） | `weight`、`weightUom`、`length`、`width`、`height`、`dimensionUom` |

状态只能这样变：DRAFT → ACTIVE，ACTIVE ↔ INACTIVE，ACTIVE/INACTIVE → 归档，归档 → 恢复成 ACTIVE；启用过的不能退回 DRAFT，新建只能是 DRAFT 或 ACTIVE。停用用 `product-update` 传 `status:"INACTIVE"`，全部未归档 SKU 一起停用；传 `status:"ACTIVE"` 改回启用时照样检查这11项。资料不全的停用商品、恢复已归档商品、永久删除商品，CLI 没有对应命令，引导用户到 OMS 商品详情页操作，不为了启用编造缺项。

顶层另需 code/name/productClass 和非空 variants；SIMPLE 恰好一个 SKU、selectedOptions 省略或为空。商品未传 status 默认 DRAFT，不将用户要求 ACTIVE 自动降级。不再询问或提交商品 `defaultWeight/defaultLength/...`、`defaultPackage*` 或 SKU `package*`；这些主数据字段已移除，仍须填写 SKU 自重和本体尺寸。品牌、类目、图片、条码、HS Code、产地不在这组通用11项内，但特定渠道可能要求。所有单位带明确数值口径，币种使用真实有效代码。

SKU 查重和商品模糊查询仅提供已查范围内证据，不是唯一性保证；空页不能证明编码未占用，冲突以服务端结果为准，不自动换编码重建。

SKU 编码/名称可以根据用户给定商品编码提出命名建议，先查询是否占用并经用户确认，不伪称已有标识。用户要求价格、尺寸估算时参考 [oms-product](../../oms-product/SKILL.md)：标明仅为建议、依据与不确定性，未确认不进入请求；没有市场或成本资料不编造行情，不默认USD。ACTIVE 创建成功仅表示OMS档案满足当前校验，不等于渠道字段或映射齐全、已发布。

## 第 4 节 商品耗材、组套与序列号

- `consumableIds` 是商品级可选耗材列表，所有 SKU 共用，ID 保留字符串。候选从真实 `consumables` 查询选择，仅新增关联 ACTIVE 耗材，不限耗材类型；`--type` 是可选查询筛选，不是关联限制。按需翻页，不臆造耗材或数值。详情可读取历史已选停用项，不因候选页没有该 ID 就解绑。
- 创建可不传耗材；更新省略或 null 保留关联，传列表全量替换，明确全部解绑才传 `consumableIds:[]`。增删单个耗材前读取完整现有列表，保留用户未要求删除的 ID；不使用单值 `consumableId` 或 `clearFields` 解绑耗材。
- 主商品不再存储默认本体重量/尺寸六字段和默认包裹六字段，SKU 不再存储包裹六字段。不询问、不提交、不从主数据库读取旧 default/package 字段，也不生成它们的清空指令；本体测量只读写 SKU 的 `weight/weightUom/length/width/height/dimensionUom`。
- Native 主链为 `oms_cli → cli → app-api`，与 Form 共用服务端规则。`productClass=BUNDLE` 统一表示组套，履约按 BOM 组件拆分；非组套保留完整 SKU。Agent 不询问或提交组套子类型。BOM、规格轴、PRODUCT_ATTRIBUTE、仓储与托盘配置仍保留。
- Excel/插件导入与渠道回流不向主数据写入包裹字段；渠道 `channel_listing` / listing 仍保留平台原始包裹事实，发布草稿及 capability 的同名字段也不是本次删除的主数据字段。物流估重与尺寸回退到 SKU 本体/规则箱，不承诺物流、面单自动计入耗材。
- 商品 Agent Open API 仍只支持原有 SIMPLE / VARIATION_PARENT 创建，不据 Native 能力扩展为 BUNDLE；不再使用旧 default/package 入参或响应。

### 序列号与仓储属性

- 序列号商品身份是 SKU 的 `warehouseAttributes.hasSerialNumber`，不是商品类型或顶层字段：`1` 表示序列号商品，`0` 表示明确非序列号商品，`null` 表示历史未设置；更新传 null 保留原身份，不表示关闭或清空。旧客户端未给身份但开启采集时，服务端兼容已有身份；Agent 应按用户意图明确提交 0 或 1，不依赖兼容推断。
- `serialOnReceive` / `serialOnShipping` 是收货/发货采集策略，分别使用 `0/1/null`，不是商品身份。身份为 0 时不能开启任一采集策略；关闭身份时应一并明确关闭采集。已有双采集配置可保留，不擅自删除其中一项。
- `warehouseAttributes` 更新是完整对象更新：整组省略或 null 表示不改；提交对象后，普通组内字段的 null（或遗漏）表示清成未设置，`hasSerialNumber` 的 null 保留身份是例外。因此改 SN 前先读最新 SKU/version，复制完整 `warehouseAttributes`（批次、效期、生产日期、保质期、出货规则、最短可发货天数、序列号身份/采集及 `palletConfig`），仅改用户指定项，再带版本提交；不要只传一个 SN 子字段导致其他仓储配置被清空。
- 首次创建需要设置 SN 时，在 `variants[].warehouseAttributes` 传完整对象；新增 SKU/更新 SKU 用相同的 `warehouseAttributes`，矩阵和组套更新也保留该对象，不能从是否启用采集反向猜测用户的身份意图。

## 第 5 节 范围边界

这些命令不包含快速建品专用接口、尺码表 CRUD、商品导入工作台、仓库商品推送、批量配对/自动配对执行或渠道同步按钮。没有对应命令时如实说明，不把一个单接口包装成“已自动完成全部流程”。渠道表单及发布配置见图片与发布分册，字典映射和商品配对见映射与配对分册。
