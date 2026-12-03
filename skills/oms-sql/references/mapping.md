# 映射表结构参考

> 由 scripts/gen-ai-sql-skill.sh 从 information_schema 生成，勿手改。

字段说明含枚举取值。租户/商户/审计操作人/乐观锁版本列已隐去（tenant_id、merchant_id 系统自动注入，不要写进 SQL）。

## delivery_service_channel_mapping

配送服务渠道映射：渠道配送服务原文 → OMS 档位 的归一边，一行一条原文标签

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `delivery_service_id` | bigint | OMS 配送服务档位 delivery_service.id（逻辑外键） |
| `sales_channel_id` | bigint | 销售渠道 sales_channel.id（逻辑外键），矩阵渠道列身份 |
| `external_value` | character varying | 渠道配送服务原文，如 Shopify shippingLine.code 的 CODX-GROUND；匹配时大小写不敏感 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## delivery_service_location_mapping

配送服务仓库映射：OMS 档位 → 仓库配送服务值 的翻译格，一行一格

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `delivery_service_id` | bigint | OMS 配送服务档位 delivery_service.id（逻辑外键） |
| `location_id` | bigint | 仓库 location.id（逻辑外键），矩阵仓库列身份 |
| `external_value` | character varying | 仓库配送服务值，派单下发进 shipping.deliveryService，如 Item WMS 的 ECON / 1DAY / 2DAY |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## delivery_service_mapping_fallback

配送服务映射兜底策略：矩阵每列（side + scope）一行，映射未命中时按策略降级

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `side` | character varying | 列类型：CHANNEL 销售渠道列 / WAREHOUSE 仓库列 |
| `scope_ref_id` | bigint | 列身份：CHANNEL 时为 salesChannelId，WAREHOUSE 时为 locationId |
| `inbound_policy` | character varying | 入站（渠道原文归一）未命中策略，仅 CHANNEL 列有效：A_DEFAULT 归到默认档位 / C_PASSTHROUGH 留空且原文继续携带（默认） |
| `outbound_policy` | character varying | 出站（档位翻仓库值）未命中策略，仅 WAREHOUSE 列有效：A_DEFAULT 用默认档位的本仓库值 / B_BLOCK 阻塞派单回写 REJECTED / C_PASSTHROUGH 透传渠道原文（默认）/ D_EMPTY 留空不下发 |
| `default_delivery_service_id` | bigint | A_DEFAULT 策略用的默认档位 delivery_service.id，出入站共用 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## retailer_location_mapping

零售商仓库映射：OMS 零售商 → 仓库侧零售商值 的翻译格，一行一格

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `retailer_id` | bigint | OMS 零售商 retailer.id（逻辑外键），矩阵行身份 |
| `location_id` | bigint | 仓库 location.id（逻辑外键），矩阵仓库列身份 |
| `external_value` | character varying | 仓库侧零售商值，派单下发进 retailerCode，Item WMS 即内部组织编号，如 ORG-41358 |
| `external_label` | character varying | 候选清单选中时的仓库侧展示名快照，如 Wayfair；自由输入时为空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## retailer_sku_mapping

零售商 SKU 映射：零售商侧货号到我方主数据规格的一对一对照，导入订单与出库单时据此认货，发货 webhook 据此带出零售商货号

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `retailer_id` | bigint | 零售商 retailer.id（逻辑外键） |
| `retailer_sku` | character varying | 零售商侧货号，即该零售商在采购单与发货单上使用的商品编码；去首尾空白后保存原样，同一零售商内大小写不敏感唯一 |
| `master_variant_id` | bigint | 我方主数据规格 master_variant.id（逻辑外键），同一零售商内唯一 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## supplier_location_mapping

供应商仓库映射：OMS 供应商 ↔ 仓库侧供应商组织号 的双向翻译格，一行一格；出站下发翻译与入站导入反查共用

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键（雪花 ID） |
| `supplier_id` | bigint | OMS 供应商 supplier.id（逻辑外键），矩阵行身份 |
| `location_id` | bigint | 仓库 location.id（逻辑外键），矩阵仓库列身份 |
| `external_value` | character varying | 仓库侧供应商组织号，出站下发进单据供应商字段，Item WMS 形如 ORG-16201；同仓内唯一，入站反查按它定位供应商 |
| `external_label` | character varying | 候选清单选中时的仓库侧展示名快照，如 Shenzhen Factory；自由输入时为空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## owner_location_mapping

货主仓库手工映射：某个 OMS 货主在某个仓库对应的 title 组织号，一行一格，只在需要覆盖默认对应时配置。没配时下发按货主编码发、由插件在仓库侧按编码、名称找或建 title；仓库回报时先按本表认货主，认不出再按编码、名称认，都认不出按插件识别出的编码自动建

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键（雪花 ID） |
| `owner_id` | bigint | OMS 货主 owner.id（逻辑外键） |
| `location_id` | bigint | 仓库 location.id（逻辑外键） |
| `external_value` | character varying | 仓库侧 title 组织号，Item WMS 形如 ORG-16201；下发时代替货主编码进单据货权字段，仓库回报时按它认出货主；同仓内唯一 |
| `external_label` | character varying | 候选清单选中时的仓库侧展示名快照，如 OMS-OWNER-TEST；自由输入时为空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
