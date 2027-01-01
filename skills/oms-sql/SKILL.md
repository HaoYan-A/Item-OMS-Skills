---
name: oms-sql
description: 用 oms_cli 的 sql 子命令对 OMS 业务库执行只读 SQL（白名单表，支持 JOIN/聚合/分组）——概要、SQL 约定与按业务域拆分的表结构参考目录
---

# OMS 只读 SQL 查询指南

出库单列表、单据详情（含发运、运单和附件）、仓库同步记录，优先用 `oms-cli` 分册中的 `outbound-orders` 命令。查一张入库单的收货进度、SKU 应收实收或仓库同步记录时使用 `inbound-orders`。按 SKU 跨单搜索、关联其他表或分组统计时使用本技能。

查询多个单据时，一条 SQL 可以完成关联、筛选和分组统计。例如按状态汇总销售订单数量。

```
oms_cli({ "args": ["sql", "SELECT status, COUNT(*) AS cnt FROM sales_order WHERE deleted = 0 AND placed_at >= '2026-10-01' GROUP BY status"] })
```

## 输出契约

- 成功：`{ "ok": true, "data": { "ok": true, "status": "SUCCESS", "rows": [...], "rowCount", "limitReached", "durationMs" } }`
- 失败也是 HTTP 200：`data.ok = false`，`data.status` 为 `REJECTED`（校验拒绝）/ `ERROR`（库端报错）/ `TIMEOUT`（超 30 秒），`data.error` 是具体原因——**读它，改写 SQL 重试**
- `limitReached: true` 表示结果被 500 行上限截断：加筛选条件、用聚合、或 `LIMIT n OFFSET m` 分页

## 查名下所有商户

默认只查当前商户。用户问「所有商户」「各商户」「哪几个商户」，或要比较几个商户时，在 SQL 后面加 `--all-merchants` 一次查完，不要让用户逐个切换商户：

```
oms_cli({ "args": ["sql", "SELECT COUNT(*) AS cnt FROM sales_order WHERE deleted = 0 AND placed_at >= '2026-10-01'", "--all-merchants"] })
```

- 「店铺」指销售渠道里的店，在当前商户里查。用户提到一个名字，分不清是店铺还是商户时，先用 `oms_cli({ "args": ["my-merchants", "list"] })` 看有没有叫这个名字的商户
- SQL 照单个商户写：系统在用户能看的每个商户下各执行一次，每行多出 `merchant`（商户名）和 `merchantId`。聚合和 `LIMIT` 都按每家算，跨商户的合计要自己把各行相加
- 合计最多 500 行，优先用聚合。`emptyMerchants` 是查了但没有数据的商户；`truncatedMerchants` 里的商户没有显示全，`failed` 里的商户没有查到，回答时要点名说明，不能说成没有数据
- 其他商户的单据只能查看：单号在不同商户之间会重复。用户要处理其他商户的单据时，请用户先切换到那个商户，不要在当前商户下按单号操作

## 写 SQL 的硬约束

1. **只能 SELECT**，仅限白名单表（见下方目录）；DML / DDL / 多语句 / `SELECT INTO` / `WITH`（CTE，用子查询代替）/ `FOR UPDATE` / `FETCH` 都会被拒
2. **不要写 tenant_id / merchant_id 条件**——系统在执行时自动注入当前商户隔离，你写了也只会缩小结果集
3. **必须自己过滤软删除**：每张表都有 `deleted` 列（0 有效 / 1 已删），参与查询的每张表都要加 `deleted = 0`；LEFT JOIN 的表把条件写在 ON 里，写进 WHERE 会变成内连接
4. **子查询只能放在 WHERE 和 FROM / JOIN 里**；放在 SELECT 列表（含 CASE、函数参数里）、GROUP BY、HAVING、ORDER BY、OFFSET、窗口函数 OVER 里都会被拒——改写成 JOIN，或在 FROM 里先做派生表再关联
5. 表名不带 schema 前缀：写 `sales_order`，不写 `public.sales_order`
6. 顶层 LIMIT 会被钳到 500；单次执行上限 30 秒，大表聚合尽量带时间范围条件
7. JOIN 时同名列（如两表都有 `id`）后者会覆盖前者，**用 AS 别名区分**
8. 允许：JOIN / GROUP BY / HAVING / 窗口函数 / UNION / CASE / 表达式计算
9. **列名只从参考文件里抄，不要凭命名习惯猜**：先读该表所在业务域的 `references/*.md`；`information_schema` / `pg_catalog` 不可查

## 数据约定

- 雪花 ID（绝大多数主键与 `*_id` 外键）在结果里以**字符串**返回，引用时原样传递不要转数字；`COUNT(*)` 这类普通整数仍是数字
- 状态枚举一律 SCREAMING_CASE（如 `CONFIRMED` / `PARTIAL_SHIPPED`），每张表的取值见列说明
- `*_at` 业务时间与 `create_time` / `update_time` 都是 **UTC** 的 TIMESTAMP，结果里是带 `Z` 的 ISO 串（如 `2026-09-26T03:10:05Z`）；审计时间叫 `create_time` / `update_time`，没有 `created_at` / `updated_at`
- 金额 / 数量多为 NUMERIC，返回 JSON 数字；**金额汇总先按币种分组**（同表的 `currency` 列或单据头币种）
- JSONB 列返回为 JSON 字符串；数组列（如 `location_item.location_ids`）返回 JSON 数组，过滤写 `列 @> '{值}'`（能用上索引，`值 = ANY(列)` 用不上）
- 列说明以「历史字段」或「已停用」开头的列不再写入，新数据为空，不要用来筛选或统计

## 常被猜错的列

查询日志里出错最多的几处，其余表一律以参考文件为准：

- 单据头的本单单号一律是 `order_no`，没有 `outbound_order_no` / `order_number` 这类列
- `sales_channel` 没有平台列（`platform` / `channel_type` / `channel_code`）：店铺名 `sales_channel.name`、编码 `sales_channel.code`；渠道属于哪个平台（Shopify / TikTok 等）SQL 查不到，改用 `oms channels list` 看 `pluginCode`
- `changelog` 没有 `entity_type` / `entity_id` / `event_type`：按 `changelog.aggregate_type`（如 `OutboundOrder`）+ `changelog.aggregate_id`（单据主键，不是单号）过滤，正文 `changelog.summary` / `changelog.detail`，操作者 `changelog.actor`

## 业务名词 → 表

先按名词找到表，再读对应业务域的参考文件看字段。

单个 SKU 的实时数量、仓库明细和商品低库存阈值优先用 `inventory list/get/bucket/low-stock`。跨 SKU 或按期间汇总库存使用只读 SQL。

| 名词 | 表 | 说明 |
|---|---|---|
| 销售订单 | `sales_order` | 单号 `SO-YYYYMMDD-NNNNN` |
| 履约单 | `fulfillment_order` | 订单经履约评估后生成的决策单，**不是出库单**；一张订单可有多张；单号 `FO-…` |
| 出库单 | `outbound_order` | 下发到某个仓库执行的单据；单号 `OB-…` |
| 发货批次 | `outbound_shipment` | 仓库每回报一次发货记一条，**不是通知单**（发货确认 / 预先发货通知）`notice` |
| 运单 | `shipping_order` | 物流运单（面单、跟踪号、轨迹）：小包一个发货批次一张，零担 / 整车一车一张 |
| 履约记录 | `fulfillment` | OMS 的已发货台账，累加履约单已发量并回传渠道 |
| 采购单 | `purchase_order` | 单号 `PO-…` |
| 入库单 | `inbound_order` | 仓库收货单的镜像；单号 `IB-…` |
| 商品 / SKU | `master_product` / `master_variant` | 商品父项 / 可售单元；`master_variant.sku` 在未归档的 SKU 里唯一，按 sku 查时加 `status <> 'ARCHIVED'` 才走唯一索引 |
| 渠道商品 | `channel_listing` | 渠道上的商品；与 SKU 的对应在 `master_variant_channel_listing` |
| 仓库商品 | `location_item` | 仓库系统同步来的商品档案，按仓库连接存 |
| 仓库货号映射 | `master_variant_location` | SKU 对应（仓库, 仓库货号） |
| 仓库 / 店铺 | `location` / `sales_channel` | 仓库、门店、虚拟仓 / 销售渠道店铺 |
| 库存 | `location_item_inventory` | 一行 = 仓库 × 仓库商品编号，含在仓、占用、残次、冻结、在途各数量 |
| 库存流水 / 库存成本 | `inventory_ledger_entry` / `inventory_cost` | 只追加的数量分录 / 按仓库 × SKU 的成本余额 |

## 主链路关联

库里没有外键约束，下面写成「子表.列 → 父表.列」；除注明外都是父表一行对子表多行。

**销售订单 → 履约单 → 出库单 → 发货批次**

- `sales_order_item.order_id`、`sales_order_address.order_id` → `sales_order.id`；`sales_order_shipping`、`sales_order_extension` 也按 `order_id`，一对一
- 主收货地址：`sales_order_address` 里 `address_type = 'SHIP_TO'` 且 `id` 最小的一行（多收货地址时有多条 SHIP_TO）
- `fulfillment_order.sales_order_id → sales_order.id`；`fulfillment_order_line.fulfillment_order_id → fulfillment_order.id`，`.sales_order_line_id → sales_order_item.id`
- `outbound_order.fulfillment_order_id → fulfillment_order.id`（拆仓、重派、换仓都会多出出库单）；`outbound_order_line.outbound_order_id → outbound_order.id`
- **合并发货**：合并会新建一张主单（`merge_master_flag = 1`、`source_doc_type = 'MERGE'`，表头 `fulfillment_order_id` / `sales_order_id` 为空），原单的行整行挪进主单（`outbound_order_line.merged_from_order_id` 记原单），原单变成 `status = 'MERGED'`、`merged_into_id` 指向主单。所以**从订单或履约单找出库单要经出库单行**：按 `outbound_order_line.sales_order_id` / `fulfillment_order_id` / `fulfillment_order_line_id` 找到行，再用行的 `outbound_order_id` 取单；直接用表头 `outbound_order.sales_order_id` 会漏掉合并主单
- 有效出库单：`status NOT IN ('CANCELLED', 'MERGED')`
- `outbound_shipment.outbound_order_id → outbound_order.id`（一张出库单可多次发货，合并发货挂主单）；`outbound_shipment_line.outbound_shipment_id → outbound_shipment.id`，`.outbound_order_line_id → outbound_order_line.id`
- `outbound_shipment_package.outbound_shipment_id → outbound_shipment.id`（`parent_package_id` 指托盘下的箱）；`outbound_shipment.load_id → outbound_load.id`（只有按车发运才有）

**运单**

- 运单的各张子表（`shipping_order_package`、`shipping_order_shipment`、`shipping_order_tracking_event` 等）都用 `order_no` 关联 `shipping_order.order_no`，没有 `shipping_order_id` 列
- 小包运单：`shipping_order.primary_source_type = 'OUTBOUND'` 且 `primary_source_no = outbound_order.order_no`；零担 / 整车：`shipping_order.load_id → outbound_load.id`（一车一张）
- 运单包含的发货批次：`shipping_order_shipment.outbound_shipment_id → outbound_shipment.id`、`.outbound_order_id → outbound_order.id`；反查运单时按 `outbound_order_no` 或 `outbound_order_id` 过滤（有索引，`outbound_shipment_id` 没有）
- 跟踪号：运单主跟踪号 `shipping_order.tracking_no`、包裹 `shipping_order_package.tracking_no`；仓库回报的 `outbound_shipment.tracking_number`；零担常用 `pro_no`
- 进口运单是 `shipping_order.business_type = 'IMPORT'` 的运单（货代同步进来）；报关单的子表 `customs_declaration_line`、`customs_declaration_shipment`、`customs_declaration_attachment` 都用 `declaration_id → customs_declaration.id`；报关单挂的进口运单：`customs_declaration_shipment.external_shipment_id = shipping_order.registrant_shipment_id` 且 `shipping_order.business_type = 'IMPORT'`

**履约记录、通知单**

- `fulfillment.fulfillment_order_id → fulfillment_order.id`、`.outbound_order_id → outbound_order.id`；`fulfillment_line.fulfillment_id → fulfillment.id`
- `fulfillment` 没有 `outbound_shipment_id`：`source_type = 'OMS_OUTBOUND'` 的记录与发货批次按 `outbound_order_id`、`provider_app_installation_id` 相同且 `fulfillment.external_fulfillment_id = outbound_shipment.external_shipment_id` 对应
- 数量单位不同：`fulfillment_line.quantity` 是销售单位，`outbound_shipment_line.shipped_qty` 是仓库单位
- `notice_push.notice_id → notice.id`；通知单挂在哪张单据上看 `notice.anchor_type`：`OUTBOUND_ORDER` 时 `anchor_id → outbound_order.id`，`OUTBOUND_LOAD` 时 `anchor_id → outbound_load.id`，`RETAILER_PO` 时 `anchor_no` 是采购单号；含哪些出库单：`notice_document.notice_id → notice.id`，`document_type = 'OUTBOUND_ORDER'` 时 `.document_id → outbound_order.id`（发货确认与预先发货通知都有）

**采购、入库、调拨**

- `purchase_order_item.order_id → purchase_order.id`；`purchase_order.supplier_id → supplier.id`，`.warehouse_id → location.id`（收货仓）
- `purchase_arrival_batch_line.batch_id → purchase_arrival_batch.id`，`.purchase_order_id → purchase_order.id`，`.purchase_order_item_id → purchase_order_item.id`（按采购单查批次行时带上 `purchase_order_id`，有索引）
- 采购入库：`inbound_order.source_doc_type = 'PURCHASE_ARRIVAL_BATCH'` 且 `source_doc_id → purchase_arrival_batch.id`，入库单行 `source_doc_line_id → purchase_order_item.id`；批次当前执行的入库单是 `purchase_arrival_batch.inbound_order_id`。行上没有 `source_doc_line_id` 的旧入库单按 `inbound_order.po_no = purchase_order.order_no` 整串匹配
- `inbound_order_line.inbound_order_id → inbound_order.id`；`inbound_receipt_event.inbound_order_line_id → inbound_order_line.id`；`inbound_receipt_confirmation.inbound_order_id → inbound_order.id`
- 调拨：`transfer_order_line.transfer_order_id → transfer_order.id`；出库 `transfer_order.outbound_order_id → outbound_order.id`（一对一）；收货 `inbound_order.source_doc_type = 'TRANSFER_ORDER'` 且 `source_doc_id → transfer_order.id`（每个发货批次一张入库单）

**商品与库存**

- `master_variant.product_id → master_product.id`；`sales_order_item.master_variant_id → master_variant.id`（导入时没认出商品为空）
- 组套由 `master_variant.variant_class = 'BUNDLE'` 与 BOM 表达：`bundle_bom.bundle_variant_id → master_variant.id`，`bundle_bom_line.bom_id → bundle_bom.id`，`.component_variant_id → master_variant.id`；当前配方取 `bundle_bom.status = 'ACTIVE'`，组件数量按 `.oms_uom_id → master_variant_uom.id` 指向的单位计，历史空单位按基准单位计
- 商品包装耗材是多对多关联：`master_product_consumable.master_product_id → master_product.id`，`.consumable_id → catalog_consumable.id`；耗材不是商品 SKU，不参与 BOM 或库存
- 耗材渠道别名：`catalog_consumable_channel_alias.consumable_id → catalog_consumable.id`，`.sales_channel_id → sales_channel.id`；商品全部 SKU 共用商品级耗材关联，SKU 本体测量值在 `master_variant`，发布包裹数据按本体与关联耗材计算
- `master_variant_channel_listing.master_variant_id → master_variant.id`，`.channel_listing_id → channel_listing.id`（`binding_type = 'LISTING'` 时；为 `'SKU'` 时只有 `channel_sku` 文本）；`channel_listing.sales_channel_id → sales_channel.id`
- 库存换到 SKU（写法见示例 2）：`master_variant_location` 与 `location_item_inventory` 的 `location_id` 相同；映射行带 `external_item_id` 时它直接等于 `location_item_inventory.external_item_id`；不带时是手工映射，先在 `location_item` 里按 `source_app_installation_id = location.provider_app_installation_id` 且 `external_item_code = warehouse_sku` 找到仓库商品，再用它的 `external_item_id`
- `inventory_ledger_entry` 与库存同维度 `(location_id, external_item_id)`；`inventory_cost` 按 `(location_id, master_variant_id)`
- 可用库存：页面上的可用量按 `inventory_availability_rule`（`aperture = 'AVAILABLE'`、`channel_installation_code IS NULL`）的 `bucket_terms` 现算；商户没配置时等于 `location_item_inventory.available`

**变更记录与其他**

- `changelog.aggregate_id` 按 `aggregate_type` 指向：`SalesOrder` → `sales_order`、`FulfillmentOrder` → `fulfillment_order`、`OutboundOrder` → `outbound_order`、`InboundOrder` → `inbound_order`、`TransferOrder` → `transfer_order`、`PurchaseOrder` → `purchase_order`、`AfterSalesOrder` → `after_sales_order`、`Invoice` → `invoice`、`Bill` → `bill`、`CustomerPayment` → `customer_payment`、`SupplierPayment` → `supplier_payment`、`CreditNote` → `credit_note` 等
- 插件安装实例有两种存法，不能互相等值关联：数字 id（`sales_channel`、`outbound_order`、`outbound_shipment`、`fulfillment` 上的 `*installation_id`）和编码文本（`location.provider_app_installation_id`、`location_item.source_app_installation_id`）
- 承运商、配送服务的字典表不可查，`oms_carrier_id`、`oms_delivery_service_id` 查不出名称，改用 `carrier_name`、`delivery_service` 等文本列

## 示例 SQL

**1. 一张订单从履约单到出库单、发货批次的行级明细**（经出库单行关联，拆仓与合并发货都能覆盖）：

```sql
SELECT so.order_no AS sales_order_no,
       fo.order_no AS fulfillment_order_no, fo.status AS fo_status,
       fol.sku, fol.required_qty, fol.fulfilled_qty,
       ob.order_no AS outbound_order_no, ob.status AS ob_status, ob.location_code,
       ol.quantity AS ob_line_qty, ol.shipped_quantity AS ob_line_shipped_qty,
       os.external_shipment_id, os.shipped_at, os.tracking_number,
       osl.shipped_qty AS shipment_line_qty
FROM sales_order so
JOIN fulfillment_order fo ON fo.sales_order_id = so.id AND fo.deleted = 0
JOIN fulfillment_order_line fol ON fol.fulfillment_order_id = fo.id AND fol.deleted = 0
LEFT JOIN outbound_order_line ol ON ol.fulfillment_order_line_id = fol.id AND ol.deleted = 0
LEFT JOIN outbound_order ob ON ob.id = ol.outbound_order_id AND ob.deleted = 0
LEFT JOIN outbound_shipment_line osl ON osl.outbound_order_line_id = ol.id AND osl.deleted = 0
LEFT JOIN outbound_shipment os ON os.id = osl.outbound_shipment_id AND os.deleted = 0
WHERE so.deleted = 0 AND so.order_no = 'SO-20261101-00001'
ORDER BY fo.order_no, fol.id, ob.order_no, os.shipped_at
```

只看未取消的出库单时，在 `ob` 的 ON 里加 `AND ob.status <> 'CANCELLED'`。

**2. 按 SKU 查各仓库存，并按商户口径算出可用量**：

```sql
SELECT mv.sku, loc.code AS location_code, loc.name AS location_name,
       mvl.warehouse_sku, lii.external_item_id,
       lii.on_hand, lii.wms_reserved, lii.oms_allocated, lii.damaged, lii.hold, lii.in_transit,
       lii.available AS available_fixed,
       lii.on_hand - lii.wms_reserved - lii.oms_allocated
         - CASE WHEN r.id IS NULL OR r.bucket_terms @> '[{"bucket":"DAMAGED","sign":"SUBTRACT"}]' THEN lii.damaged ELSE 0 END
         - CASE WHEN r.id IS NULL OR r.bucket_terms @> '[{"bucket":"HOLD","sign":"SUBTRACT"}]' THEN lii.hold ELSE 0 END
         + CASE WHEN r.bucket_terms @> '[{"bucket":"IN_TRANSIT","sign":"ADD"}]' THEN lii.in_transit ELSE 0 END AS available_by_rule
FROM master_variant mv
JOIN master_variant_location mvl ON mvl.master_variant_id = mv.id AND mvl.deleted = 0
JOIN location loc ON loc.id = mvl.location_id AND loc.deleted = 0
LEFT JOIN location_item li ON mvl.external_item_id IS NULL AND li.deleted = 0
     AND li.source_app_installation_id = loc.provider_app_installation_id
     AND li.external_item_code = mvl.warehouse_sku
JOIN location_item_inventory lii ON lii.location_id = mvl.location_id AND lii.deleted = 0
     AND lii.external_item_id = COALESCE(mvl.external_item_id, li.external_item_id)
LEFT JOIN inventory_availability_rule r ON r.aperture = 'AVAILABLE'
     AND r.channel_installation_code IS NULL AND r.deleted = 0
WHERE mv.deleted = 0 AND mv.status <> 'ARCHIVED' AND mv.sku = 'RED-M'
ORDER BY loc.code
```

**3. 按出库单号查运单和包裹**（小包运单与按车运单都覆盖）：

```sql
SELECT sho.order_no AS shipping_order_no, sho.status AS shipping_status,
       sho.primary_source_type, sho.primary_source_no, sho.carrier_name,
       sho.tracking_no AS main_tracking_no, sho.pro_no,
       pkg.package_no, pkg.tracking_no AS package_tracking_no, pkg.package_status, pkg.weight, pkg.weight_uom
FROM shipping_order sho
LEFT JOIN shipping_order_package pkg ON pkg.order_no = sho.order_no AND pkg.deleted = 0
WHERE sho.deleted = 0
  AND sho.order_no IN (SELECT order_no FROM shipping_order
                        WHERE deleted = 0 AND primary_source_type = 'OUTBOUND'
                          AND primary_source_no = 'OB-20261101-00001'
                       UNION
                       SELECT order_no FROM shipping_order_shipment
                        WHERE deleted = 0 AND outbound_order_no = 'OB-20261101-00001')
ORDER BY sho.order_no, pkg.sequence
```

**4. 采购单 → 到货批次 → 入库单**：

```sql
SELECT po.order_no AS purchase_order_no, poi.line_no, poi.sku, poi.ordered_quantity,
       pab.batch_no, pab.status AS batch_status,
       ib.order_no AS inbound_order_no, ib.status AS inbound_status,
       ibl.expected_qty, ibl.received_qty
FROM purchase_order po
JOIN purchase_order_item poi ON poi.order_id = po.id AND poi.deleted = 0
LEFT JOIN purchase_arrival_batch_line pabl ON pabl.purchase_order_id = po.id
     AND pabl.purchase_order_item_id = poi.id AND pabl.deleted = 0
LEFT JOIN purchase_arrival_batch pab ON pab.id = pabl.batch_id AND pab.deleted = 0
LEFT JOIN inbound_order ib ON ib.source_doc_type = 'PURCHASE_ARRIVAL_BATCH'
     AND ib.source_doc_id = pab.id AND ib.deleted = 0
LEFT JOIN inbound_order_line ibl ON ibl.inbound_order_id = ib.id
     AND ibl.source_doc_line_id = poi.id AND ibl.deleted = 0
WHERE po.deleted = 0 AND po.order_no = 'PO-20261101-00001'
ORDER BY poi.line_no, pab.batch_no
```

到货批次可能挂着已取消的旧入库单，只看当前执行的那张时，在 `ib` 的 ON 里加 `AND ib.id = pab.inbound_order_id`。

## 表结构参考（按业务域）

每个业务域一份参考文件，**用到哪个域再读哪个文件**，不必一次读全。字段类型、枚举取值都在各文件的表格里。

| 业务域 | 参考文件 |
|---|---|
| 销售订单 | `references/sales.md` |
| 销售发票、应付账单、收付款与红冲单 | `references/invoice.md` |
| 履约 | `references/fulfillment.md` |
| 分仓 | `references/dispatch.md` |
| 出库 | `references/outbound.md` |
| 入库 | `references/inbound.md` |
| 调拨 | `references/transfer.md` |
| 库存 | `references/inventory.md` |
| 商品主数据 | `references/catalog.md` |
| 客户 / 仓库 / 供应商 / 零售商 / 货主 | `references/partner.md` |
| 映射 | `references/mapping.md` |
| 采购 | `references/purchase.md` |
| 物流 | `references/shipping.md` |
| 报关 | `references/customs.md` |
| 任务中心 | `references/task.md` |
| 变更流水 | `references/activity.md` |

## 全部可查询表清单

| 表名 | 描述 | 模块 |
|---|---|---|
| `sales_order` | 销售订单主表 —— 意图层，承载订单从草稿到履约完成的全量状态 | 销售订单 |
| `sales_order_item` | 销售订单行项 —— 订单下的具体商品行，一张订单至少一行 | 销售订单 |
| `sales_order_address` | 销售订单地址快照，承接收货地址、账单地址、售达方、门店和要求发货地 | 销售订单 |
| `sales_order_shipping` | 销售订单物流要求和承运商快照，表示订单侧要求而非实际发货结果 | 销售订单 |
| `sales_order_extension` | 销售订单头扩展信息，承接 B2B、EDI、零售商和订单侧计划字段 | 销售订单 |
| `sales_order_payment_transaction` | 销售订单支付流水台账：逐笔收款/退款，对齐 Shopify transactions 简化为两方向 | 销售订单 |
| `sales_order_refund` | 销售订单退款单：渠道或人工发起的一次退款，含行明细与金额分项；退款单存在不代表钱已退回，资金到账由 sales_order_payment_transaction 表达 | 销售订单 |
| `sales_order_refund_line` | 销售订单退款行：一次退款里退了哪一行、几件、多少钱，以及货是否回库 | 销售订单 |
| `sales_order_instruction` | 销售订单指令和备注，承接发货说明、打包说明、装车说明、BOL 说明和礼品留言 | 销售订单 |
| `sales_order_revision` | 销售订单变更 revision: UPDATE 路径每次落地写一条 before/after 全量快照 + 顶层 changed_fields | 销售订单 |
| `sales_order_attachment` | 销售订单附件：分仓前上传的面单、提单与装箱单，生成出库单时带到出库单与运单上 | 销售订单 |
| `sales_order_source_fact` | 销售订单平台命名空间事实：保留 source.shopify.line.requires_shipping 等平台特性字段供决策层使用 | 销售订单 |
| `sales_order_inbound_envelope` | 销售订单导入留痕主表：每一次插件推送都落一行，含失败原因 | 销售订单 |
| `sales_order_inbound_issue` | 销售订单导入问题明细：一个 envelope 可挂多条字段级问题 | 销售订单 |
| `sales_order_change` | 统一销售订单变更：请求决定、上游已生效目标和落实结果 | 销售订单 |
| `sales_order_change_item` | 销售订单变更业务项，保持接收时前值和目标不可变 | 销售订单 |
| `sales_order_change_receipt` | 可识别订单变更输入的持久化接收证据与幂等结论 | 销售订单 |
| `sales_order_source_demand_state` | 各认证来源最近观察的已生效需求基线，独立于 OMS 当前需求 | 销售订单 |
| `sales_order_review_record` | 订单审核流水：审核类事件（拦截/通过/驳回/拉回/结论刷新/命中提醒）的跨订单检索记录，与审核事件发布同事务写入 | 销售订单 |
| `sales_order_review_setting` | 审单配置：商户级单行，缺行按默认值（审核关闭、规则全禁用）处理，首次修改配置时懒建行 | 销售订单 |
| `after_sales_order` | 售后单：挂手工 / B2B 销售订单；已发货仅退款、退货退款、仅退货从已发货商品里选，未发货仅退款退开了票但不再发的件数；审批通过后退货类生成退货入库单，退款类等红冲单 | 销售订单 |
| `after_sales_order_line` | 售后明细：一行对应一个销售订单行，记售后数量（销售单位）和退款金额 | 销售订单 |
| `after_sales_return_item` | 退回商品：退货类售后明细下面告诉仓库预收什么，一条对应退货入库单的一行；组套按冻结配方带组件、发过替代品的列出替代品，由人按实际退回确认 | 销售订单 |
| `after_sales_line_invoice` | 未发货仅退款的售后明细退在哪张发票的哪一行；同一明细开在几张发票上时从最后一张往前退，一张发票一条。其他售后类型没有 | 销售订单 |
| `sales_channel` | 销售渠道：sales 类插件的能力归属实体，一对一绑定 plugin_installation | 销售订单 |
| `sales_channel_business_info` | 销售渠道工商地址副表：与 sales_channel 1:1 拆分的店铺注册地址/联系方式/经纬度，由同步店铺信息流程回填 | 销售订单 |
| `sales_channel_fulfillment_rule` | 销售渠道履约准入规则启用配置：一行 = 一个 channel 启用的一条规则(含参数) | 销售订单 |
| `invoice` | 销售发票：按销售订单开具，一张订单可开多张；地址、账期、金额开票时冻结成快照 | 销售发票、应付账单、收付款与红冲单 |
| `invoice_line` | 销售发票行：可关联订单行，也可以是不关联订单行的自由行（如额外费用） | 销售发票、应付账单、收付款与红冲单 |
| `invoice_application` | 发票核销：把收款单的钱、红冲单的额度、直接记在订单上的收款核销到发票上，一行一笔；撤销不删行，改为 REVOKED 留痕；核销人、核销时刻取创建人、创建时间 | 销售发票、应付账单、收付款与红冲单 |
| `bill` | 应付账单：从采购单生成，记欠供应商多少钱、哪天到期、付了多少；一张采购单可以出多张，付款单核销到账单 | 销售发票、应付账单、收付款与红冲单 |
| `bill_line` | 应付账单明细：关联采购行的行计入采购单开票数量，额外行（杂费等）不计入 | 销售发票、应付账单、收付款与红冲单 |
| `bill_application` | 账单核销：把付款单的钱核销到账单上，一行一笔；撤销不删行，改为 REVOKED 留痕；核销人、核销时刻取创建人、创建时间 | 销售发票、应付账单、收付款与红冲单 |
| `customer_payment` | 收款单：客户付来的一笔钱，可以核销到该客户同币种的一张或多张发票，也可以把没核销的退给客户；都没用掉的就是预收 | 销售发票、应付账单、收付款与红冲单 |
| `customer_payment_refund` | 收款单退款：把收款单里没核销的钱退给客户的一笔钱，币种同收款单；作废不删行，改为 VOIDED 留痕；只记在收款单上，不写订单收付款台账 | 销售发票、应付账单、收付款与红冲单 |
| `supplier_payment` | 付款单：付给供应商的一笔钱；还没核销到账单的就是预付，挂在供应商名下 | 销售发票、应付账单、收付款与红冲单 |
| `credit_note` | 红冲单：售后单（已发货仅退款、未发货仅退款、退货退款）审批通过后生成，冲减客户欠款；额度可核销到同客户同币种的发票，也可退款给客户，没用完的挂在客户名下 | 销售发票、应付账单、收付款与红冲单 |
| `credit_note_line` | 红冲单明细：来源售后单的退款行，一行对应一条订单行；未发货仅退款按发票行拆开，同一订单行可能有几条 | 销售发票、应付账单、收付款与红冲单 |
| `credit_note_refund` | 红冲单退款：把红冲额度退给客户的一笔钱；作废不删行，改为 VOIDED 留痕；同时在红冲单所属订单上记一笔已退 | 销售发票、应付账单、收付款与红冲单 |
| `fulfillment_order` | 履约单主表：销售订单经履约评估或人工确认后生成的履约决策单，不是出库单 outbound_order；一张销售订单可有多张（按收货地址或交付批次拆分、取消后重建等） | 履约 |
| `fulfillment_order_line` | 履约单行：履约单 fulfillment_order 的商品行，sales_order_line_id 对应销售订单行 sales_order_item（组合品拆解时一行销售订单行可对应多行） | 履约 |
| `fulfillment_order_line_promise` | 履约行承诺明细：确认订单时决定一条履约行由哪些商品、各多少来履约，一行是一份承担。库存需求预留按「履约行 × 实际商品」取这些明细的 base_qty 之和，有效和已关的都算（已关的份留着已执行的部分）；没有明细的履约行按整行由行上商品承担解释 | 履约 |
| `fulfillment_promise_log` | 履约承诺日志：每次承诺每条履约行一行，记触发方式、结果和输入快照（规则判断、各仓不合格原因、各商品全局余额）；决定本身看履约行承诺明细 | 履约 |
| `fulfillment` | 履约记录主表（业务事实层）：一次 APP 回写发货事件对应一条 | 履约 |
| `fulfillment_line` | 履约明细表：一次履约可跨多条 FO line 与多条 OO line | 履约 |
| `fulfillment_shipment_revision` | 发货履约修订快照与历次渠道镜像标识 | 履约 |
| `fulfillment_order_change_request` | 履约单变更请求：FO 层所有变更动作的统一审计与状态机入口 | 履约 |
| `fulfillment_eligibility_trace` | 履约准入决策评估轨迹：每次评估按规则数写多行(rule_*) + 整体写一行(OVERALL_*) | 履约 |
| `label_method_rule` | 面单规则：商户级有序列表，按 display_order 首条命中决定出库单的面单方式，全部不命中按仓库出面单 | 履约 |
| `label_method_log` | 面单日志：每次面单规则求值一行，记命中的规则、逐条规则的判断过程与当时的订单信息，保留九十天 | 履约 |
| `dispatch_decision_record` | 分仓决策记录：每次分仓一条，回答「为什么这么分」，落账后回填真实结果 | 分仓 |
| `dispatch_decision_snapshot` | 分仓决策全量快照：与 dispatch_decision_record 1:1，承载回放所需的策略 / 输入 / 候选评估大 JSONB | 分仓 |
| `dispatch_policy` | 分仓策略：一套有序 StrategyStep 链（策略瀑布），按作用域绑定 | 分仓 |
| `outbound_order` | 出库单主表，承载实际下发给仓库执行的单据，由履约单分仓后生成 | 出库 |
| `outbound_order_line` | 出库单行项表，商品快照 + 四级数量追踪 | 出库 |
| `outbound_order_change` | 出库单变更：外部系统推来的改单、撤单请求，一份请求一行，记处理状态与结论 | 出库 |
| `outbound_order_claim` | 原生单未拣占用认领清单。一行 = 某 (仓, 商品) 下某开放 WMS_DIRECT 单的当前认领；contribution 为上次计入 wms_direct_unpicked 桶的派生贡献量，整量 set 语义收敛，桶列 = Σ 活行 contribution。可由带 external_order_no 的 WMS_DIRECT_UNPICKED 分录重建。 | 出库 |
| `outbound_order_attachment` | 出库单附件：提单与装箱单，出库单下发到仓库后逐份推送为仓库出库单的客户文件 | 出库 |
| `outbound_shipment` | 发货批次：仓库每回报一次实际发货记一行，不是通知单 notice；仓库重述同一票时旧批次连同明细与包裹软删后重记 | 出库 |
| `outbound_shipment_line` | 发货明细表，对应 DC 消息 items[]，订单维度的聚合行 | 出库 |
| `outbound_shipment_package` | 发货包裹表（托盘 / 箱通用容器），parent_package_id 自引用承载托盘嵌套箱层级 | 出库 |
| `outbound_shipment_package_line` | 发货包裹明细表，挂在 package 容器下的货物行，含批次 / 序列号 | 出库 |
| `outbound_merge_rule` | 出库单自动合并规则：一仓多条按 display_order 升序首命中归属，适用条件 + 合并条件（分组键）+ 停留窗与安全阀 + 数据继承 | 出库 |
| `outbound_merge_log` | 出库合并尝试日志：每次真实尝试独立记录结果和当时配置，保留九十天 | 出库 |
| `outbound_merge_log_candidate` | 出库合并尝试候选明细：保存全部候选单及其判断依据，随对应日志过期清理 | 出库 |
| `outbound_inbound_envelope` | 出库回写信封主表：发货/状态事件/快照三轴统一留痕，异步消化、失败可重试、可人工处置 | 出库 |
| `reassignment` | 换仓单：把一张出库单或入库单从原仓换到目标仓，记录撤原仓、建新单、下发新仓的进度 | 出库 |
| `notice` | 通知单：单据发生约定的业务事实后按约定生成、冻结内容并推给对接系统，记推送、接收方处理结果与下游送达。出库方向有发货确认（回给下单方）与预先发货通知（发给零售商），入库方向有收货确认（回给下单方） | 出库 |
| `notice_push` | 通知单推送记录：每推一次，给每个接收方（订阅了这种通知的应用）各记一条，记送达情况、接收方回报的处理结果与下游送达 | 出库 |
| `notice_document` | 通知单所含单据：发货确认是它的出库单，收货确认是它的入库单；预先发货通知是一车（或一个采购单）里汇总的各张出库单，发出前每次判定整体替换、发出后随内容一起换；合并发货的记合并前的各张原单 | 出库 |
| `notice_setting` | 通知单的商户级设置，一个商户每种通知类型一行：开没开、发送时机、哪些来源和类型的单据能出、内容更正后是否重发；商户没有行等同于没开。收货确认只按这份出；发货确认是零售商约定的默认，出库单没挂零售商或零售商时机留空时按这份 | 出库 |
| `outbound_load` | 装载单：从仓库开走的一辆车。车上第一个发货批次到达时建立，仓库关车上报后补齐车级字段；车上有哪些批次以 outbound_shipment.load_id 为准 | 出库 |
| `inbound_order` | 入库单头，镜像外部仓库系统收货单据的预告层；以仓库系统为事实来源。行上实收量随快照覆盖，增量事实落在 inbound_receipt_event；采购单已收量由入库单生命周期回写 | 入库 |
| `inbound_order_line` | 入库单行项表，镜像仓库收货单行；预计量与实收量为绝对量覆盖语义 | 入库 |
| `inbound_receipt_event` | 收货流水表，每次观察到行实收量变化追加一条不可变记录，由快照差分生成；是采购进度派生与质检拆桶的事实落点 | 入库 |
| `inbound_receipt_confirmation` | 仓库出的收货确认：仓库关单（或按收货任务分次）时认定的收货结果，由插件报给 OMS，收货确认通知单照它出。只有插件声明收货确认由仓库出时才有 | 入库 |
| `inbound_envelope` | 入库回写信封表，收货单快照报文（标准契约）的统一留痕行；数据库即队列，收到即落库、状态在行上推进、失败带原因可重试，绝不静默丢弃 | 入库 |
| `transfer_order` | 调拨单头：仓库间调拨的指挥层聚合根，唯一状态权威；出库执行复用出库单、收货执行按发货批次复用入库单 | 调拨 |
| `transfer_order_line` | 调拨单行：商品 + 计划量 + 四量执行聚合（实发 / 接收 / 拒收），未到量 = 实发 − 接收 − 拒收 读时计算 | 调拨 |
| `transfer_order_setting` | 调拨配置：商户级单行，缺行按全部默认值处理 | 调拨 |
| `location_item` | 仓库 item 主数据 (插件 mapping 后推送进来, OMS 自己的抽象层) | 库存 |
| `location_item_inventory` | 业务库存聚合视图 (按 location × external_item_id 维度), 数量统一为 base UOM | 库存 |
| `inventory_availability_rule` | 库存口径规则：merchant 级可配置的库存量公式（带符号桶组合明细），履约与展示链路按此读时求值 | 库存 |
| `inventory_ledger_entry` | 库存分录（append-only 不可变）。只 INSERT，永不 UPDATE 或 DELETE。余额永远 = Σ 分录，可全量重建 可对账。 | 库存 |
| `inventory_daily_snapshot` | 每日库存快照明细：每个（仓库，仓库商品）在快照日 24 点（美国洛杉矶时区）的各桶余额与当日需求类出库量。各桶与出库量都为 0 的组合不落行，缺行即全 0；整日重算时整日替换 | 库存 |
| `inventory_daily_summary` | 每日库存快照按商户汇总：每个商户每个快照日一行，供趋势、环比、周转天数与断货天数读取；有这一行即表示该日快照已算完 | 库存 |
| `inventory_demand_reservation` | 库存需求预留台账：承诺即占用，每条履约单行在每个实际商品上一条，按 open_qty = reserved − drawn − consumed 累计下沉与核销 | 库存 |
| `inventory_document` | 库存变更单据头。一行 = 一次库存变更意图的载体，过账后生成不可变分录。 | 库存 |
| `wms_order_reserved_balance` | WMS 占用桶按单分布镜像。一行 = 某 (仓, 商品) 下某三方单号当前占用量，过账时与本轮快照分布逐单对比出分录 delta 后收敛到本轮值。只存单号非空行；无单号残差由过账推导不落库。可由带 external_order_no 的分录重建。 | 库存 |
| `plugin_inventory` | 插件同步的明细库存聚合根（1 行 = 1 条 WMS inventory line） | 库存 |
| `plugin_inventory_movement_log` | 库存变动审计台账。每行 = 一次 /plugin-api/installations/{code}/inventory/import 批次的追溯记录。append-only，只做追溯与对账，不参与 OMS 库存计算口径。 | 库存 |
| `master_variant_demand_balance` | 需求预留余额读模型：按 masterVariant 物化 demand_reserved（= Σ 预留台账 open_qty = Σ 账本 DEMAND_RESERVED 分录），上游 ATP 推送时从总可用量再减去它 | 库存 |
| `inventory_low_stock_threshold` | 库存预警阈值：低水位线配置，量跌破即产出站内通知。承载可用预警的覆写值与两条预警的商户级默认值 | 库存 |
| `inventory_cost` | 按仓库和主商品变体归集的成本余额 | 库存 |
| `inventory_cost_ledger` | 只追加的库存成本收发与差额分录 | 库存 |
| `inventory_cost_source` | 成本来源当前绝对事实、期初包含量与最新过账状态 | 库存 |
| `inventory_cost_activation` | 商户成本启用确认及期初截止依据 | 库存 |
| `inventory_cost_sync` | 来源聚合独立成本同步结果，失败保留原账并支持重试 | 库存 |
| `master_product` | 主商品(SPU)—— catalog 聚合根父容器,承载渠道无关的共享信息 | 商品主数据 |
| `master_product_consumable` | 商品与包装耗材的多对多关联 | 商品主数据 |
| `catalog_consumable` | 商户耗材主数据，维护包装规格与成本 | 商品主数据 |
| `catalog_consumable_channel_alias` | 耗材销售渠道别名配置，由耗材聚合统一保存 | 商品主数据 |
| `master_variant` | 主 SKU(Variant)—— 真正可销售的商品单元,价格/库存/物流属性挂这里 | 商品主数据 |
| `master_variant_location` | OMS 内部 master_variant 与 location 的多对多授权关系，含仓库 SKU 精确映射。 | 商品主数据 |
| `master_variant_uom` | OMS SKU 自身的单位换算关系 | 商品主数据 |
| `master_variant_location_uom` | 仓库/WMS 商品配对下的 UOM 映射关系 | 商品主数据 |
| `master_variant_channel_listing` | OMS 主数据 master_variant 与上游销售渠道商品 channel_listing 的关联表（仿 master_variant_location）。 | 商品主数据 |
| `channel_listing` | 渠道挂载 + 合并状态 + 渠道字段 override,"源记录"与"已合并 listing"合二为一 | 商品主数据 |
| `channel_listing_push_policy` | 渠道商品级推送策略覆盖表。声明单个 channel_listing 偏离默认推送策略的三旋钮。 | 商品主数据 |
| `catalog_brand` | OMS 品牌主数据，用于商品品牌治理和平台映射 | 商品主数据 |
| `catalog_product_family` | OMS 商品类型主数据，用于组织某类商品的通用属性模板和变体轴 | 商品主数据 |
| `catalog_attribute` | OMS 属性主数据，维护商品级非变体属性的可选治理关联 | 商品主数据 |
| `catalog_attribute_value` | OMS 属性标准值，按属性定义维护可选择的标准输入值 | 商品主数据 |
| `catalog_category_attribute` | OMS 类目属性模板，维护某类目下商品属性和变体规格的必填、排序、默认值与校验覆盖 | 商品主数据 |
| `catalog_category_product_family` | OMS 类目关联商品类型，维护标准类目默认应用的商品建模规则 | 商品主数据 |
| `catalog_family_attribute` | OMS 商品类型属性模板，维护商品类型下商品级属性、SKU 级属性和变体轴配置 | 商品主数据 |
| `catalog_external_identity` | 外部渠道身份与 OMS 商品主数据的映射关系 | 商品主数据 |
| `catalog_channel_dictionary_mapping` | OMS 基础属性与插件 App 平台字典项的挂载映射 | 商品主数据 |
| `catalog_channel_publish_batch` | OMS 发起的一次渠道商品批量推送操作 | 商品主数据 |
| `catalog_channel_publish_job` | OMS 渠道批量推送中某个平台的一次实际推送任务 | 商品主数据 |
| `catalog_channel_publish_job_event` | OMS 渠道推送平台任务状态事件历史 | 商品主数据 |
| `catalog_size_chart_template` | 尺码表模板主表，维护类目可复用的测量项集合 | 商品主数据 |
| `catalog_size_chart_template_dimension` | 尺码表模板测量项表，定义胸围、肩宽、衣长等列 | 商品主数据 |
| `master_product_size_chart` | 商品尺码表主表，一个商品维护一份独立测量信息 | 商品主数据 |
| `master_product_size_chart_row` | 商品尺码表尺码行，维护 S、M、L 等尺码标签 | 商品主数据 |
| `master_product_size_chart_cell` | 商品尺码表测量单元格，保存每个尺码在各测量项上的值 | 商品主数据 |
| `bundle_bom` | 套组 BOM 头表 —— 描述某个 BUNDLE master_variant 在某个版本下"由哪些组件构成"。 | 商品主数据 |
| `bundle_bom_line` | 套组 BOM 明细 —— "1 个 BUNDLE 拆成什么样的组件、各 N 件"。 | 商品主数据 |
| `catalog_auto_pairing_setting` | 商品自动化设置（商户级单行）：渠道自动映射、仓库自动映射、订单导入自动建商品三个开关，无记录视为全关 | 商品主数据 |
| `catalog_channel_listing_unlink_tombstone` | 渠道 listing 解除绑定墓碑，用于阻止已手动解除的旧绑定被同步流程自动恢复 | 商品主数据 |
| `master_variant_pallet_config` | SKU 的 B2B 托盘装载规则；无活跃记录表示未配置托盘规则 | 商品主数据 |
| `master_variant_pairing_summary` | 商品配对汇总：每个配过渠道或仓库的变体一行，存配到的渠道与仓、单位配置状态，供商品映射列表筛选分页与映射总览计数直接读取；一个都没配的变体没有行 | 商品主数据 |
| `warehouse_item_mapping` | 仓库货号映射结果：每个仓库连接下每个在售仓库货号是否配上了我方商品，供映射计数与抽屉列表直接读取 | 商品主数据 |
| `catalog_warehouse_push_setting` | 商品推送到仓库的连接级开关：一条仓库连接一行，没有行等同关 | 商品主数据 |
| `catalog_warehouse_push_record` | 商品推送到仓库的推送记录：一个 SKU 在一条仓库连接上一行，记当前推送状态与最近一次结果 | 商品主数据 |
| `substitution_rule` | 缺货替代规则：原商品在某个仓缺货时按倍率改发替代商品，一行是一组「原商品 → 替代商品 + 替代商品单位」 | 商品主数据 |
| `substitution_setting` | 商户级替代规则设置：每个商户至多一行，无记录等同全部开关关闭 | 商品主数据 |
| `customer` | 客户主档 | 客户 / 仓库 / 供应商 / 零售商 / 货主 |
| `customer_address` | 客户地址簿，单客户可挂多张地址 | 客户 / 仓库 / 供应商 / 零售商 / 货主 |
| `customer_contact` | 客户联系人，单客户可挂多人 | 客户 / 仓库 / 供应商 / 零售商 / 货主 |
| `customer_external_mapping` | 客户域第三方对象 ↔ OMS 本地对象映射，支撑导入幂等、反查与同步状态追踪 | 客户 / 仓库 / 供应商 / 零售商 / 货主 |
| `location` | 仓库/门店/虚拟仓 —— 履约基础单元，承载库存、发货来源和渠道映射 | 客户 / 仓库 / 供应商 / 零售商 / 货主 |
| `supplier` | 供应商主档：按 Merchant 隔离的可复用采购方资料 | 客户 / 仓库 / 供应商 / 零售商 / 货主 |
| `payment_term` | 账期字典，商户内客户与供应商共用；采购单下达时快照进单据 | 客户 / 仓库 / 供应商 / 零售商 / 货主 |
| `retailer` | 零售商主数据：商户自维护的下游贸易伙伴（B2B 代发的零售商），渠道默认绑定与出库映射矩阵的行主体 | 客户 / 仓库 / 供应商 / 零售商 / 货主 |
| `retailer_auto_create_setting` | 零售商自动建设置（商户级单行），保存订单导入自动建零售商开关和新零售商的通知初始值。无有效记录时，自动建开关关闭，发货确认内容更正后重发默认开启，其余通知配置未设置 | 客户 / 仓库 / 供应商 / 零售商 / 货主 |
| `retailer_owner_rule` | 零售商货主规则：指定零售商的出库行从哪些货主出货，分全部商品与指定商品两种范围，出库单建行时给没有货主的行套用 | 客户 / 仓库 / 供应商 / 零售商 / 货主 |
| `retailer_owner_rule_item` | 零售商货主规则明细：指定商品范围的规则选中的商品或输入的 SKU，一行一项，商品与 SKU 二选一 | 客户 / 仓库 / 供应商 / 零售商 / 货主 |
| `owner` | 货主主数据：商户自维护，或导入、仓库回报时认不出自动建的货权归属主体（对应仓库系统的 title 组织），出库/入库/库存的归属轴；不是仓库系统的 customer 签约主体 | 客户 / 仓库 / 供应商 / 零售商 / 货主 |
| `delivery_service_channel_mapping` | 配送服务渠道映射：渠道配送服务原文 → OMS 档位 的归一边，一行一条原文标签 | 映射 |
| `delivery_service_location_mapping` | 配送服务仓库映射：OMS 档位 → 仓库配送服务值 的翻译格，一行一格 | 映射 |
| `delivery_service_mapping_fallback` | 配送服务映射兜底策略：矩阵每列（side + scope）一行，映射未命中时按策略降级 | 映射 |
| `retailer_location_mapping` | 零售商仓库映射：OMS 零售商 → 仓库侧零售商值 的翻译格，一行一格 | 映射 |
| `retailer_sku_mapping` | 零售商 SKU 映射：零售商侧货号到我方主数据规格的一对一对照，导入订单与出库单时据此认货，发货 webhook 据此带出零售商货号 | 映射 |
| `supplier_location_mapping` | 供应商仓库映射：OMS 供应商 ↔ 仓库侧供应商组织号 的双向翻译格，一行一格；出站下发翻译与入站导入反查共用 | 映射 |
| `owner_location_mapping` | 货主仓库手工映射：某个 OMS 货主在某个仓库对应的 title 组织号，一行一格，只在需要覆盖默认对应时配置。没配时下发按货主编码发、由插件在仓库侧按编码、名称找或建 title；仓库回报时先按本表认货主，认不出再按编码、名称认，都认不出按插件识别出的编码自动建 | 映射 |
| `purchase_order` | 采购单主表，表达向供应商采购商品并送达指定仓库的采购意图 | 采购 |
| `purchase_order_item` | 采购单商品明细，记录采购单购买的 SKU、数量、价格和收货进度 | 采购 |
| `purchase_order_address` | 采购单地址快照，承接供应商发货地址、仓库收货地址和账单地址 | 采购 |
| `purchase_setting` | 商户采购设置，审批、验收与金额规则 | 采购 |
| `purchase_fee_type` | 商户自定义采购费用类型及预置类型的覆盖设置 | 采购 |
| `purchase_arrival_batch` | 采购到货批次，一批可关联同供应商同仓库的多张采购单 | 采购 |
| `purchase_arrival_batch_line` | 到货批次行，保存采购行引用和交易单位快照 | 采购 |
| `purchase_receipt_acceptance` | 采购对入库事实的验收决定和首次换算快照，不改变仓库品质事实 | 采购 |
| `purchase_receipt_allocation` | 原始收货明细到采购价格行的当前验收分配，作废后保留零量行供金额记录追溯 | 采购 |
| `product_supplier` | 商品供货关系，按商户、商品规格与供应商唯一 | 采购 |
| `product_supplier_price` | 供货关系价格，按币种、单位、数量阶梯、日期及仓库选择 | 采购 |
| `supplier_contact` | 供应商多联系人 | 采购 |
| `supplier_address` | 供应商注册地址、账单地址及发货地址 | 采购 |
| `shipping_order` | OMS 统一运单主表 | 物流 |
| `shipping_order_line` | 运单货品行表 | 物流 |
| `shipping_order_address_snapshot` | 运单地址快照表 | 物流 |
| `shipping_order_leg` | 运单运输分段表 | 物流 |
| `shipping_order_package` | 运单包裹表 | 物流 |
| `shipping_order_pallet` | 运单托盘表 | 物流 |
| `shipping_order_rate` | 运单询价结果：一轮询价的每条报价一行；购买依据与事后留痕，每轮都留，页面只显示最新一轮 | 物流 |
| `shipping_order_reference` | 运单业务引用表 | 物流 |
| `shipping_order_shipment` | 运单所含的发货批次：小包运单一张一个批次，零担 / 整车运单一车多个批次，每个批次记所在站点 | 物流 |
| `shipping_order_stop` | 运单站点表 | 物流 |
| `shipping_order_tracking_event` | 运单轨迹事件表 | 物流 |
| `shipping_order_attachment` | 运单签收附件：插件上传的签收照片、签名与回单，文件存在受控文件存储、按商户隔离 | 物流 |
| `shipping_order_equipment` | 运单运输设备表：一行一件运输设备（集装箱、拖车、航空集装器）。设备上的进港、装船、出港等事件记在里程碑表，按设备号关联。来源整票同步时整组替换 | 物流 |
| `shipping_order_milestone` | 运单里程碑表：国际运输的关键节点，一行一个里程碑，带计划、预计、实际三个时间；带设备号的是设备级里程碑。来源整票同步时整组替换 | 物流 |
| `shipping_account` | 物流发货账户：插件连接同步出来的承运商账户，商户用它决定运费记在哪个账号上 | 物流 |
| `shipping_account_service` | 发货账户与运输服务的可用关系：记录某账户能不能用某项服务，以及商户要不要用 | 物流 |
| `shipping_service` | 物流运输服务目录：一条连接内共享的外部运输服务定义及其到 OMS 运输档位的归一映射 | 物流 |
| `customs_declaration` | 报关单表：货代插件同步进来的进口报关单（美国海关 entry），一张报关单一行。数据照来源原样保存、OMS 里只读，每次同步整张覆盖；按商户 + 插件 + 来源报关单标识认单，插件卸载重装后推来的还是原来那张 | 报关 |
| `customs_declaration_line` | 报关单明细表：一个 HTS 编码一行，照来源原样。一个申报行（7501 行）常有两三个 HTS 编码（主税号加 99 章附加税号），货值只记在主税号那行。金额币种见表头 currency。同步时整组替换 | 报关 |
| `customs_declaration_shipment` | 报关单关联的运单：一行一票来源运单。只记来源运单标识，对应的进口运单在查看时按「商户 + 插件 + 来源运单标识」现查，运单晚于报关单同步也能对上。同步时整组替换 | 报关 |
| `customs_declaration_attachment` | 报关单附件：商业发票、HTS 清单、电放、到货通知、往来邮件等。插件把文件从来源下载后拷进 OMS 文件存储，这里记文件 id。同步时整组替换 | 报关 |
| `task` | 商户任务：用户提交的批量 / 导入 / 导出类后台任务，统一排队、执行与留痕 | 任务中心 |
| `task_item` | 任务明细：任务展开出的逐条处理对象与各自的处理结果 | 任务中心 |
| `changelog` | 通用变更记录（活动流）：领域事件投影成「谁·何时·对哪个单据·做了什么」的活动条目，驱动各单据时间线 | 变更流水 |
