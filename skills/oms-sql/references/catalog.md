# 商品主数据表结构参考

> 由 scripts/gen-ai-sql-skill.sh 从 information_schema 生成，勿手改。

字段说明含枚举取值。租户/商户/审计操作人/乐观锁版本列已隐去（tenant_id、merchant_id 系统自动注入，不要写进 SQL）。

## master_product

主商品(SPU)—— catalog 聚合根父容器,承载渠道无关的共享信息

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `code` | character varying | 业务编码,可为空(如 Shopify 导入时自动生成 "SHOPIFY-PARENT-{external_id}") |
| `name` | character varying | 默认名(多语言通过 custom_attributes 扩展) |
| `description` | text | 默认描述,富文本 |
| `brand` | character varying | 品牌,跨渠道匹配的关键字段之一 |
| `product_class` | character varying | SIMPLE 单规格 / VARIATION_PARENT 变体父 / BUNDLE 捆绑(MVP 不做) |
| `category_id` | bigint | 类目 ID(MVP 阶段可为空,Phase 2 引入 category 表) |
| `status` | character varying | 商品状态：DRAFT 草稿 / ACTIVE 启用 / INACTIVE 停用 / ARCHIVED 归档 |
| `options` | text | JSON 数组:[{"name":"Color","values":["Red","Blue"]}] —— 定义变体轴 |
| `custom_attributes` | text | JSON 扁平 key-value,承载非核心字段(插件 extension 字段汇总) |
| `locked_fields` | text | JSON 字符串数组:["name","description"],字段在内的插件同步不触发 diff |
| `default_variant_id` | bigint | 默认 variant ID,列表缩略图用 |
| `remark` | character varying | 备注（自由文本），可空 |
| `extra_attributes` | text | 扩展 JSON,承载未归类的业务字段 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `dynamic_fields` | jsonb | 商品级动态字段 JSONB，只保存通用商品结构之外的渠道特殊要求 |
| `brand_id` | bigint | OMS 品牌 ID，可为空；为空时使用 brand_name 字符串事实 |
| `brand_name` | character varying | 品牌名称字符串事实，可自由录入；结构化治理后可关联 brand_id |
| `category_name` | character varying | 类目名称或路径字符串事实，可自由录入；结构化治理后可关联 category_id |
| `attributes` | jsonb | 商品级通用属性数组，仅承载非变体属性字符串事实及可选属性主数据关联，不用于 SKU 变体轴、属性值字典或渠道动态字段 |
| `product_type` | character varying | 产品类型：PHYSICAL_PRODUCT 实物商品 / VIRTUAL_PRODUCT 虚拟商品 / SERVICE_PRODUCT 服务 / GIFT_PRODUCT 赠品 / SAMPLE_PRODUCT 样品 / MATERIAL_PRODUCT 原料 / OTHER 其他类型 |
| `keywords` | jsonb | 商品关键词/标签数组，如 ["summer","casual"]，用于搜索和渠道发布标签映射 |
| `barcode` | character varying | SPU 级条码；SKU 级条码在 master_variant.barcode |
| `source` | character varying | 商品来源：MANUAL 手动创建 / SALES_CHANNEL_IMPORT 销售渠道导入 / WAREHOUSE_IMPORT 仓库商品导入 / BULK_IMPORT 批量导入 / ORDER_IMPORT 订单导入时自动创建 |
| `uom_code` | character varying | 商品默认计量单位编码（Code，权威） |
| `custom_product_type` | character varying | 自定义产品类型名称，仅当 product_type=OTHER 时填写，例如备件、耗材、试用样 |
| `image_urls` | jsonb | 商品图片 URL 数组，按数组顺序展示，最多 15 张，第一张作为商品主图 |
| `family_id` | bigint | 商品类型 ID，可为空；由标准类目默认商品类型解析得到，用于回显和后续 readiness |

## master_product_consumable

商品与包装耗材的多对多关联

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `master_product_id` | bigint | 关联的商品主键 |
| `consumable_id` | bigint | 关联的耗材主键 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## catalog_consumable

商户耗材主数据，维护包装规格与成本

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `consumable_no` | character varying | 系统生成的耗材编号，商户内唯一且不可编辑 |
| `name` | character varying | 耗材名称 |
| `type` | character varying | 耗材类型：BOX 纸箱 / ENVELOPE 信封 / POLYBAG 塑料袋 / BUBBLE_WRAP 气泡膜 / TAPE 胶带 / VOID_FILL 填充物 / LABEL 标签 / OTHER 其他 |
| `length` | numeric | 长度，可空且非负，单位见 dimension_uom |
| `width` | numeric | 宽度，可空且非负，单位见 dimension_uom |
| `height` | numeric | 高度，可空且非负，单位见 dimension_uom |
| `dimension_uom` | character varying | 尺寸单位，与商品单位代码一致：cm 厘米 / mm 毫米 / m 米 / in 英寸 |
| `weight` | numeric | 重量，可空且非负，单位见 weight_uom |
| `weight_uom` | character varying | 重量单位，与商品单位代码一致：kg 千克 / g 克 / lb 磅 / oz 盎司 |
| `unit` | character varying | 计量单位，与商品单位代码一致：EA 件 / CS 箱 / BOX 盒 / CTN 纸箱 / PL 托盘 / KG 千克 |
| `unit_cost` | numeric | 单位成本，可空且非负，零表示免费，币种见 currency |
| `currency` | character varying | 成本币种：USD 美元 / CNY 人民币 / EUR 欧元 / GBP 英镑 / JPY 日元 / CAD 加元 / AUD 澳元 / HKD 港币 / SGD 新加坡元 / MXN 墨西哥比索 |
| `supplier_name` | character varying | 供应商自由文本名称，不关联供应商主数据 |
| `status` | character varying | 状态：ACTIVE 启用 / INACTIVE 停用 |
| `remark` | character varying | 耗材备注，可空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## catalog_consumable_channel_alias

耗材销售渠道别名配置，由耗材聚合统一保存

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `consumable_id` | bigint | 所属耗材主键 |
| `sales_channel_id` | bigint | 销售渠道主键，同耗材同渠道仅一条活记录，渠道失效后保留关联 |
| `alias_no` | character varying | 渠道别名编号，空表示使用耗材编号 |
| `alias_name` | character varying | 渠道别名名称，空表示使用耗材名称 |
| `remark` | character varying | 渠道别名备注，可空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## master_variant

主 SKU(Variant)—— 真正可销售的商品单元,价格/库存/物流属性挂这里

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `product_id` | bigint | 所属 master_product ID |
| `sku` | character varying | 业务 SKU 编码，merchant 内唯一；草稿商品允许暂缺 |
| `name` | character varying | 变体名(如 "Red / M"),用于列表展示 |
| `variant_class` | character varying | SIMPLE 单独存在 / CHILD 属于 VARIATION_PARENT(需配合 product_class 使用) |
| `selected_options` | text | JSON 对象:{"Color":"Red","Size":"M"} —— 在父 SPU 的 options 维度里的取值 |
| `gtin` | character varying | 全球贸易项目代码(GTIN/EAN/UPC 的超集,优先匹配键) |
| `upc` | character varying | UPC 码，可空 |
| `ean` | character varying | EAN 码，可空 |
| `isbn` | character varying | ISBN 码，可空 |
| `mpn` | character varying | 厂家零件号(Manufacturer Part Number),Brand+MPN 是 GTIN 缺失时的次选匹配键 |
| `barcode` | character varying | 商品条码，例 6925281901011，可空 |
| `weight` | numeric | 重量，单位见 weight_uom |
| `weight_uom` | character varying | 重量单位，例 kg、lb |
| `length` | numeric | 长，单位见 dimension_uom |
| `width` | numeric | 宽，单位见 dimension_uom |
| `height` | numeric | 高，单位见 dimension_uom |
| `dimension_uom` | character varying | 尺寸单位，例 cm、in |
| `hs_code` | character varying | 海关 HS 编码,跨境必填 |
| `country_of_origin` | character varying | 原产国编码，例 CN、US |
| `base_price` | numeric | 默认价,渠道 price_override 为 NULL 时 fallback 到这里 |
| `cost_price` | numeric | 成本价(采购/报关用,不对外) |
| `currency` | character varying | 价格币种，base_price / discount_price / cost_price 共用，例 USD、CNY |
| `default_image_url` | character varying | 默认主图地址 |
| `status` | character varying | SKU 状态：ACTIVE 启用 / INACTIVE 停用 / ARCHIVED 归档 |
| `sort_order` | integer | 排序权重：同一商品下的变体按此升序排列，越小越靠前 |
| `custom_attributes` | text | 插件扩展字段的扁平键值，JSON 字符串（text 存储） |
| `locked_fields` | text | JSON 字符串数组,列在内的字段插件同步时不触发 diff |
| `extra_attributes` | text | 扩展属性，JSON 字符串（text 存储） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `dynamic_fields` | jsonb | SKU 级动态字段 JSONB，只保存通用 SKU 结构之外的渠道特殊要求 |
| `discount_price` | numeric | 折扣价；为空时使用 base_price 作为销售价，应小于等于 base_price |
| `uom_code` | character varying | SKU 销售单位编码（Code，权威） |
| `hazmat_classes` | jsonb | 危险品分类集合(UN 9 大类,jsonb 字符串数组,如 ["CLASS_3","CLASS_8"]);空 = 非危险品 |
| `contains_battery` | smallint | 是否含电池：0 否 / 1 是。运输合规申报属性，出库单含电池标记的商品派生来源；与危险品分类 hazmat_classes 相互独立（含电池商品不一定按危险品运输） |
| `lot_tracking` | smallint | 批次管理：仓库收货时是否必须录批次号。NULL 未设置（不推仓库，沿用仓库现有设置）/ 0 否 / 1 是 |
| `expiry_tracking` | smallint | 效期管理：仓库收货时是否必须录过期日期。NULL 未设置 / 0 否 / 1 是 |
| `mfg_date_tracking` | smallint | 生产日期管理：仓库收货时是否必须录生产日期。NULL 未设置 / 0 否 / 1 是 |
| `shelf_life_days` | integer | 保质期天数：收货只录了生产日期时，仓库按生产日期加此天数推算过期日期；NULL 未设置 |
| `shipping_rule` | character varying | 出货规则：FIFO 先进先出（按入库时间）/ FEFO 先到期先出（按过期日期）；NULL 未设置 |
| `ship_allow_days` | integer | 最短可发货天数：剩余效期不足该天数的库存不发，仓库仅在出货规则为 FEFO 时执行；出库单行效期要求默认按下单日加此天数带出；NULL 未设置 |
| `serial_on_receive` | smallint | 收货采集序列号：仓库收货时是否逐件扫序列号（库存按序列号管理）。NULL 未设置 / 0 否 / 1 是 |
| `serial_on_shipping` | smallint | 发货采集序列号：仓库拣货发货时是否逐件扫序列号。NULL 未设置 / 0 否 / 1 是；出库单行「是否扫序列号」默认取此值 |
| `description` | character varying | SKU 描述，纯文本，可空；从仓库导入时取仓库商品描述，推送到仓库时原样写入，为空不推 |
| `has_serial_number` | smallint | 是否为序列号商品：0 否 / 1 是 / NULL 未显式指定，按收发货采集标志沿用历史推导 |
| `allow_component_substitution` | boolean | 是否允许组套里的组件按组件自己的替代规则补：TRUE 允许（组件缺货时用替代商品补，一套里可混发，凑成整套才分）/ FALSE 不允许（整套只用原商品）。只对组套（variant_class = BUNDLE）有意义，其他变体恒为 FALSE；分仓时现读，不冻结在订单上 |

## master_variant_location

OMS 内部 master_variant 与 location 的多对多授权关系，含仓库 SKU 精确映射。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `master_variant_id` | bigint | catalog 主数据 master_variant.id（软引用） |
| `location_id` | bigint | location 表主键（软引用） |
| `warehouse_sku` | character varying | 仓库视角的 SKU，对应 location_item.external_item_code（仓库原始货号，不等于 master.sku）。有仓商品编号的行，仓库改货号时随仓商品同步回写为新货号；无编号的行是手工录入值。示例：内部 variant 2001（SKU=RED-M）在 FBA 仓对应 warehouse_sku=B08XYZABCD |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `source` | character varying | 关联来源。取值固定为 MANUAL——系统不再区分自动建与人工建的映射，全部归人工维护 |
| `external_item_id` | character varying | 仓商品编号，对应同一仓库连接下 location_item.external_item_id。从已同步仓商品选择建立的映射才有值，有值时以它为准解析当前仓库货号；手工录入货号的映射为空 |

## master_variant_uom

OMS SKU 自身的单位换算关系

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `master_variant_id` | bigint | OMS SKU ID，对应 master_variant.id |
| `oms_uom_code` | character varying | OMS 单位编码，如 EA BOX CTN |
| `quantity_in_base` | numeric | 换算关系：1 个 OMS 单位等于多少 OMS 基准单位，必须大于 0 |
| `is_base` | boolean | 是否 OMS 基准单位，同一 SKU 只允许一个基准单位 |
| `source` | character varying | 维护来源：AUTO 系统自动生成 / MANUAL 用户手动维护 |
| `status` | character varying | 状态：ACTIVE 有效 / ARCHIVED 已归档 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `length` | numeric | 该单位整件的长；基准单位不填，取变体本体尺寸 |
| `width` | numeric | 该单位整件的宽；基准单位不填，取变体本体尺寸 |
| `height` | numeric | 该单位整件的高；基准单位不填，取变体本体尺寸 |
| `dimension_uom` | character varying | 长宽高的单位：cm / mm / m / in，与变体 dimension_uom 同口径 |
| `weight` | numeric | 该单位整件的毛重（如整箱毛重）；基准单位不填，取变体本体重量 |
| `weight_uom` | character varying | 重量单位：kg / g / lb / oz，与变体 weight_uom 同口径 |
| `barcode` | character varying | 该单位的条码（如箱条码）；推送仓库时箱单位的条码作箱条码 |

## master_variant_location_uom

仓库/WMS 商品配对下的 UOM 映射关系

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `variant_location_id` | bigint | 仓库/WMS 商品配对关系 ID，对应 master_variant_location.id |
| `warehouse_uom_code` | character varying | WMS UOM 编码，如 EA BOX CARTON |
| `warehouse_uom_name` | character varying | WMS UOM 展示名 |
| `oms_uom_id` | bigint | 映射到的 OMS 单位 ID，对应 master_variant_uom.id |
| `oms_uom_code` | character varying | 映射到的 OMS 单位编码，如 EA BOX CTN |
| `oms_base_uom_code` | character varying | OMS 基准 UOM 编码，用于统一数量换算 |
| `oms_base_uom_name` | character varying | OMS 基准 UOM 展示名 |
| `quantity_in_oms_uom` | numeric | 换算关系：1 个 WMS UOM 等于多少 OMS 单位，必须大于 0 |
| `quantity_in_oms_base` | numeric | 冗余换算结果：1 个 WMS UOM 等于多少 OMS 基准 UOM，必须大于 0 |
| `is_default_inventory_uom` | boolean | 是否默认库存展示或同步 UOM |
| `is_default_outbound_uom` | boolean | 是否默认出库 UOM：同一仓库商品配对下只能有一行 true，派单出库时取该单位 |
| `source` | character varying | 维护来源：AUTO 系统自动生成 / MANUAL 用户手动维护 |
| `status` | character varying | 状态：ACTIVE 有效 / MISSING 缺失 / CONFLICT 冲突 / ARCHIVED 上游已失效 |
| `raw_payload` | jsonb | WMS 原始 UOM 信息快照 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## master_variant_channel_listing

OMS 主数据 master_variant 与上游销售渠道商品 channel_listing 的关联表（仿 master_variant_location）。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `master_variant_id` | bigint | catalog 主数据 master_variant.id（软引用，不加外键约束） |
| `channel_listing_id` | bigint | 上游销售渠道商品 channel_listing.id（软引用）；唯一约束保证一个 listing 只能挂一个 variant |
| `source` | character varying | 关联来源：MANUAL = 用户建立（手动认领 / 自动匹配确认 / 创建主数据）；      PUBLISH = OMS 推送商品到渠道成功后生成的正式挂载。      语义保护：MANUAL 行不会被非 MANUAL 入参覆盖。 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `dynamic_fields` | jsonb | SKU 与渠道 VARIANT 正式关联关系上的动态字段 JSONB |
| `sales_channel_id` | bigint | 归属销售渠道 sales_channel.id（软引用）。两种绑定形态都必填：      LISTING 型经渠道商品行回填；SKU 型创建时直接指定。 |
| `channel_sku` | character varying | 渠道 SKU（仅 SKU 型绑定使用）。SKU 型映射不依赖渠道商品行存在，      服务手动/EDI 渠道：声明「该渠道下这个外部 SKU 对应本行的 master_variant」。      匹配时忽略大小写与首尾空白，同渠道下唯一（见 uk_mvcl_channel_sku）。 |
| `binding_type` | character varying | 绑定形态：LISTING 锚渠道商品行（channel_listing_id 必填，channel_sku 为空）/      SKU 锚渠道SKU（channel_sku 必填，channel_listing_id 为空） |
| `oms_uom_code` | character varying | 这条刊登卖变体的哪个 OMS 单位（master_variant_uom.oms_uom_code，如 EA / BOX）；NULL = 变体基准单位。换算系数不在本表，唯一取自 master_variant_uom.quantity_in_base |

## channel_listing

渠道挂载 + 合并状态 + 渠道字段 override,"源记录"与"已合并 listing"合二为一

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `source_channel` | character varying | 来源渠道大类:SHOPIFY / TIKTOK / WMS / MANUAL 等 |
| `source_channel_code` | character varying | 来源渠道具体编码,如 shop domain "us.myshopify.com" |
| `external_product_id` | character varying | 平台侧的 product ID(如 Shopify product_id),数字/字符串主键 |
| `external_variant_id` | character varying | 平台侧的 variant ID,唯一键组件 |
| `channel_sku` | character varying | 渠道上的 SKU(可能和 master.sku 不同) |
| `title_override` | character varying | NULL = 使用 master_variant.name/master_product.name |
| `description_override` | text | 渠道商品描述覆盖；为空时使用 master_product.description |
| `price_override` | numeric | NULL = fallback 到 master_variant.base_price |
| `compare_at_price` | numeric | 划线价：渠道上展示为被划掉的原价，币种见 currency |
| `currency` | character varying | 价格币种，例 USD、CNY |
| `image_override` | character varying | 渠道商品主图覆盖；为空时使用 master_variant.default_image_url |
| `published_status` | character varying | 渠道上架状态:PUBLISHED / UNPUBLISHED / DRAFT(语义来自源渠道) |
| `sync_state` | character varying | PENDING 待同步 / CONNECTED 正常 / ERROR 异常 / DISABLED 人工禁用 / CHANNEL_REMOVED 渠道侧已删 |
| `raw_payload` | text | JSON,原始 payload 快照,每次插件推送都覆盖 |
| `channel_attributes` | text | JSON，插件 extension 字段的值（字段定义见 plugin_product_extension.schema_json） |
| `last_error` | character varying | 最近一次同步的错误信息，可空 |
| `last_synced_at` | timestamp without time zone | 最后一次同步时间（UTC） |
| `last_diff_at` | timestamp without time zone | 最近一次字段差异检测时间（UTC，用于触发 merge_candidate） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `gtin` | character varying | 全球贸易项目代码(GTIN/EAN/UPC 的超集),匹配引擎 R1 规则的主键 |
| `mpn` | character varying | 厂家零件号(Manufacturer Part Number),匹配引擎 R2 规则和 brand 联合使用 |
| `brand` | character varying | 品牌,匹配引擎 R2/R4 规则 + Blocking K2/K4 |
| `weight` | numeric | 商品重量,匹配引擎 R7 规则(差值<5%) |
| `weight_uom` | character varying | 重量单位(kg/g/lb/oz) |
| `listing_role` | character varying | 渠道 listing 层级：PRODUCT 平台商品父项 / GROUP 平台中间层例如 SHEIN SKC / VARIANT 平台可售 SKU |
| `parent_channel_listing_id` | bigint | 父级 channel_listing.id：VARIANT 指向 PRODUCT 或 GROUP，GROUP 指向 PRODUCT，PRODUCT 为空 |
| `external_group_id` | character varying | 平台中间层 ID，例如 SHEIN SKC ID；没有中间层的平台为空 |
| `external_group_code` | character varying | 平台中间层人读编码，例如 SHEIN SKC 编码；没有中间层的平台为空 |
| `dynamic_fields` | jsonb | 渠道商品镜像动态字段 JSONB，保存通用渠道镜像结构之外的平台特殊要求当前值 |
| `package_weight` | numeric | 渠道侧发货包裹重量快照，用于导入后自动创建 master_variant |
| `package_weight_uom` | character varying | 渠道侧发货包裹重量单位快照，例如 kg g lb oz |
| `package_length` | numeric | 渠道侧发货包裹长度快照，用于导入后自动创建 master_variant |
| `package_width` | numeric | 渠道侧发货包裹宽度快照，用于导入后自动创建 master_variant |
| `package_height` | numeric | 渠道侧发货包裹高度快照，用于导入后自动创建 master_variant |
| `package_dimension_uom` | character varying | 渠道侧发货包裹尺寸单位快照，例如 cm mm m in |
| `sales_channel_id` | bigint | 归属销售渠道 sales_channel.id（软引用，不加外键）。渠道商品的唯一归属键：      幂等 upsert、订单解析、配对统计都按本列；插件信息需要时经渠道反查。 |
| `hs_code` | character varying | 海关 HS 编码（渠道侧原话快照），例：851713 |
| `country_of_origin` | character varying | 原产国 ISO 代码（渠道侧原话快照），例：CN、US |
| `cost_price` | numeric | 成本价（渠道侧原话快照），币种同 currency 列——渠道价格对象与币种同源 |
| `product_origin` | character varying | 商品首次建档来源：OMS_PUBLISH OMS 发布 / CHANNEL_SYNC 渠道同步；NULL 历史来源无法判定 |
| `channel_published_status` | character varying | 最近一次渠道同步观察到的商品状态；Shopify 保留 ACTIVE DRAFT ARCHIVED 原值，其他渠道保留入站 publishedStatus |
| `channel_status_observed_at` | timestamp without time zone | 最近一次渠道入站商品同步观察到状态的时间，UTC；OMS 发布回流不更新 |

## channel_listing_push_policy

渠道商品级推送策略覆盖表。声明单个 channel_listing 偏离默认推送策略的三旋钮。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `channel_listing_id` | bigint | 渠道商品 channel_listing.id（软引用，不加外键）；唯一约束保证一个渠道商品最多一条活覆盖行 |
| `push_enabled` | smallint | 是否推送到渠道：1 推送（默认）/ 0 停推。停推时该渠道商品不进推送 payload、拉取列表也不返回 |
| `reserve_mode` | character varying | 预留模式：ABSOLUTE = 绝对件数预留（reserve_value 为件数）；PERCENT = 按比例预留（reserve_value 为 0~1 的小数）；      NULL = 不预留 |
| `reserve_value` | numeric | 预留数值。ABSOLUTE 模式为绝对件数（≥0）；PERCENT 模式为 0~1 的小数（如 0.1 表示预留 10%）；NULL = 不预留 |
| `sync_ratio` | integer | 同步比例（整数百分比）。100 = 按实际可推量 100%（默认，等同 NULL）；可放大（如 150）或缩小（如 80），软上限 500 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `low_stock_threshold` | numeric | 低库存预警水位线（base UOM）：该渠道商品折算后的可售量跌破此数即产出可售预警。NULL = 回落商户级默认（inventory_low_stock_threshold 的 MERCHANT_DEFAULT 档），默认也空则不监控。必须大于 0——压到 0 的情形由安全库存击穿通知负责，两者互斥以免同一时刻发两条内容相似的通知 |

## catalog_brand

OMS 品牌主数据，用于商品品牌治理和平台映射

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `brand_code` | character varying | 品牌编码，同一商户下唯一，可为空 |
| `brand_name` | character varying | 品牌名称，同一商户下唯一，例如 Nike、耐克 |
| `status` | character varying | 状态：ACTIVE 启用 / INACTIVE 停用 |
| `remark` | character varying | 备注 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## catalog_product_family

OMS 商品类型主数据，用于组织某类商品的通用属性模板和变体轴

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `code` | character varying | 商品类型编码，同一商户下唯一，例如 APPAREL、SHOES |
| `name` | character varying | 商品类型名称，例如 服装、鞋类 |
| `description` | text | 商品类型说明 |
| `status` | character varying | 状态：ACTIVE 启用 / INACTIVE 停用 |
| `sort_order` | integer | 排序值，越小越靠前 |
| `default_size_chart_template_id` | bigint | 默认尺码表模板 ID，可为空；创建商品时用于预选尺码表，不强制生成商品尺码表 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## catalog_attribute

OMS 属性主数据，维护商品级非变体属性的可选治理关联

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `attribute_code` | character varying | 属性编码，同一商户下唯一，可为空 |
| `attribute_name` | character varying | 属性名称，同一商户下唯一 |
| `status` | character varying | 状态：ACTIVE 启用 / INACTIVE 停用 |
| `remark` | character varying | 备注 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `attribute_scope` | character varying | 属性用途：PRODUCT_ATTRIBUTE 只能作为商品属性 / VARIANT_OPTION 只能作为变体规格 / BOTH 商品属性和变体规格都可使用 |
| `value_mode` | character varying | 值录入模式：FREE_TEXT 自由文本 / STANDARD_WITH_CUSTOM 标准值优先且允许自定义 / STANDARD_ONLY 只能选择标准值 |
| `sort_order` | integer | 排序值，越小越靠前 |
| `input_type` | character varying | 输入控件类型：TEXT 单行文本 / TEXTAREA 多行文本 / NUMBER 数字 / DECIMAL 小数 / PERCENT 百分比 / SELECT 单选下拉 / MULTI_SELECT 多选下拉 / BOOLEAN 是否 / DATE 日期 / DATETIME 日期时间 / DIMENSION 尺寸 / WEIGHT 重量 |
| `data_type` | character varying | 数据类型：STRING 字符串 / NUMBER 数字 / DECIMAL 小数 / BOOLEAN 布尔 / DATE 日期 / DATETIME 日期时间 / OBJECT 对象 / ARRAY 数组 |
| `unit_type` | character varying | 单位类型：PERCENT 百分比 / WEIGHT 重量 / LENGTH 长度 / CURRENCY 货币，可为空 |
| `default_unit` | character varying | 默认单位，例如 %、g、kg、cm、mm、inch |
| `validation_rule` | jsonb | 属性值校验规则 JSON，例如最小值、最大值、小数位、最大长度、正则表达式 |
| `ui_schema` | jsonb | 动态表单 UI 配置 JSON，按 RJSF uiSchema 结构保存控件提示和展示配置 |
| `placeholder` | character varying | 输入提示文案，用于动态表单占位展示 |
| `required_flag` | smallint | 属性默认是否必填：0 非必填 / 1 必填；类目属性模板可覆盖 |

## catalog_attribute_value

OMS 属性标准值，按属性定义维护可选择的标准输入值

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `attribute_id` | bigint | 所属属性定义 ID |
| `value_code` | character varying | 标准值编码，同一属性下唯一 |
| `value_name` | character varying | 标准值展示名，同一属性下唯一 |
| `status` | character varying | 状态：ACTIVE 启用 / INACTIVE 停用 |
| `sort_order` | integer | 排序值，越小越靠前 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## catalog_category_attribute

OMS 类目属性模板，维护某类目下商品属性和变体规格的必填、排序、默认值与校验覆盖

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `category_id` | bigint | OMS 类目 ID |
| `attribute_id` | bigint | OMS 属性定义 ID |
| `attribute_scope` | character varying | 属性用途：PRODUCT_ATTRIBUTE 商品属性 / VARIANT_OPTION 变体规格 / BOTH 两者都可用 |
| `required_flag` | smallint | 是否必填：0 非必填 / 1 必填 |
| `sort_order` | integer | 排序值，越小越靠前 |
| `default_value_payload` | jsonb | 默认值 JSON，结构随属性数据类型变化 |
| `override_validation_rule` | jsonb | 类目级覆盖校验规则 JSON，为空时使用属性定义默认规则 |
| `override_ui_schema` | jsonb | 类目级覆盖动态表单 UI 配置 JSON，为空时使用属性定义默认配置 |
| `status` | character varying | 状态：ACTIVE 启用 / INACTIVE 停用 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `attribute_group_code` | character varying | 属性分组编码：BASIC 基础信息 / SPECIFICATION 规格参数 / LOGISTICS 物流属性 / CUSTOM 自定义 |
| `variant_axis` | smallint | 是否作为类目级 SKU 变体轴补充或覆盖：0 否 / 1 是；为 1 时 attribute_scope 必须为 VARIANT_OPTION |

## catalog_category_product_family

OMS 类目关联商品类型，维护标准类目默认应用的商品建模规则

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `category_id` | bigint | OMS 类目 ID |
| `family_id` | bigint | 商品类型 ID |
| `default_flag` | smallint | 是否默认商品类型：0 否 / 1 是；首期同一类目只允许一个默认商品类型 |
| `sort_order` | integer | 排序值，越小越靠前 |
| `status` | character varying | 状态：ACTIVE 启用 / INACTIVE 停用 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## catalog_family_attribute

OMS 商品类型属性模板，维护商品类型下商品级属性、SKU 级属性和变体轴配置

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `family_id` | bigint | 商品类型 ID |
| `attribute_id` | bigint | OMS 属性定义 ID |
| `owner_level` | character varying | 属性归属层级：PRODUCT 商品级属性 / VARIANT SKU 级属性 |
| `attribute_group_code` | character varying | 属性分组编码：BASIC 基础信息 / SPECIFICATION 规格参数 / LOGISTICS 物流属性 / CUSTOM 自定义 |
| `required_flag` | smallint | 是否必填：0 非必填 / 1 必填 |
| `variant_axis` | smallint | 是否作为 SKU 变体轴：0 否 / 1 是；为 1 时 owner_level 必须为 VARIANT |
| `sort_order` | integer | 排序值，越小越靠前 |
| `default_value_payload` | jsonb | 默认值 JSON，结构随属性数据类型变化 |
| `override_validation_rule` | jsonb | 商品类型级覆盖校验规则 JSON，为空时使用属性定义默认规则 |
| `override_ui_schema` | jsonb | 商品类型级覆盖动态表单 UI 配置 JSON，为空时使用属性定义默认配置 |
| `status` | character varying | 状态：ACTIVE 启用 / INACTIVE 停用 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## catalog_external_identity

外部渠道身份与 OMS 商品主数据的映射关系

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `source_channel` | character varying | 来源渠道类型，例如 SHOPIFY / SHEIN / AMAZON |
| `source_channel_code` | character varying | 来源渠道编码，例如 Shopify 店铺域名 |
| `identity_scope` | character varying | 身份作用域：PRODUCT 商品父项 / VARIANT 可售 SKU |
| `identity_type` | character varying | 身份类型：EXTERNAL_PRODUCT_ID 平台商品 ID / EXTERNAL_VARIANT_ID 平台 SKU ID / CHANNEL_SKU 平台 SKU 编码 / GTIN 全球贸易项目代码 / BRAND_MPN 品牌加制造商料号 |
| `identity_value` | character varying | 身份值，用于导入幂等与避免重复创建 OMS 商品主数据 |
| `master_product_id` | bigint | 关联的 OMS master_product.id，通常用于 PRODUCT 作用域 |
| `master_variant_id` | bigint | 关联的 OMS master_variant.id，通常用于 VARIANT 作用域 |
| `channel_listing_id` | bigint | 关联的渠道快照 channel_listing.id |
| `raw_evidence` | jsonb | 生成该身份映射时使用的原始证据 JSONB |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `sales_channel_id` | bigint | 归属销售渠道 sales_channel.id（软引用）。外部身份的唯一归属键，与 channel_listing 同口径。 |

## catalog_channel_dictionary_mapping

OMS 基础属性与插件 App 平台字典项的挂载映射

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `plugin_installation_id` | bigint | 插件安装实例主键，对应 plugin_installation.id |
| `plugin_installation_code` | character varying | 插件安装实例编码，用于调用插件能力 |
| `platform_code` | character varying | 插件平台编码，例如 shopify |
| `source_channel` | character varying | 来源渠道大类，例如 SHOPIFY |
| `source_channel_code` | character varying | 来源渠道具体编码，例如 Shopify shop domain |
| `mapping_type` | character varying | 映射类型：BRAND 品牌 / CATEGORY 类目 / ATTRIBUTE 属性 / ATTRIBUTE_VALUE 属性值 / VARIATION 变体维度 |
| `oms_object_id` | bigint | OMS 主数据对象 ID，品牌对应 catalog_brand.id，类目对应 catalog_category.id，属性对应 catalog_attribute.id，无独立实体 ID 的对象为空 |
| `oms_object_code` | character varying | OMS 主数据对象编码，用于展示和排查 |
| `oms_object_name` | character varying | OMS 主数据对象名称，用于展示和排查 |
| `external_id` | character varying | 平台字典项主键，用于发布时回传给插件 |
| `external_code` | character varying | 平台字典项人读编码 |
| `external_name` | character varying | 平台字典项名称 |
| `external_parent_id` | character varying | 平台父级字典项主键，类目层级或属性值父属性使用 |
| `external_path` | text | 平台字典项路径名称，类目层级使用 |
| `platform_schema_key` | character varying | 平台 schema key，例如 Shopify 全局或类目属性上下文 |
| `status` | character varying | 映射状态：ACTIVE 已确认 / NEEDS_REVIEW 待确认 / REJECTED 已拒绝 / STALE 已失效 |
| `confidence` | integer | 候选匹配置信分，0 到 100 |
| `raw_payload` | jsonb | 平台字典项原始快照 |
| `confirmed_at` | timestamp without time zone | 人工确认映射的时间（UTC） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `oms_object_key` | character varying | OMS 对象稳定 key，无独立实体 ID 的对象使用，例如 MATERIAL:Cotton 或 option:Color |
| `oms_parent_object_id` | bigint | OMS 父级对象 ID，例如属性值对应的 catalog_attribute.id |
| `oms_parent_object_key` | character varying | OMS 父级对象稳定 key，例如属性编码 MATERIAL |
| `oms_parent_object_name` | character varying | OMS 父级对象名称，例如 Material |
| `external_parent_name` | character varying | 平台父级字典项名称，例如 Material |

## catalog_channel_publish_batch

OMS 发起的一次渠道商品批量推送操作

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `master_product_id` | bigint | OMS master_product.id，本次推送的商品 |
| `operation_type` | character varying | 推送动作：CREATE_PRODUCT 创建商品 / UPDATE_PRODUCT 更新商品 / PUBLISH_PRODUCT 发布商品 |
| `status` | character varying | 发布状态：DRAFT 草稿 / SUBMITTED 已冻结待投递 / PROCESSING 处理中 / IN_REVIEW 审核中 / SUCCESS 成功 / PARTIAL_SUCCESS 部分成功 / FAILED 失败 / CANCELLED 草稿已取消 |
| `requested_channels` | jsonb | 目标渠道数组 JSONB，例如 SHOPIFY SHEIN |
| `total_job_count` | integer | 本次批量推送的平台任务总数 |
| `success_job_count` | integer | 成功的平台任务数量 |
| `failed_job_count` | integer | 失败的平台任务数量 |
| `processing_job_count` | integer | 处理中平台任务数量 |
| `idempotency_key` | character varying | 一次用户批量操作的幂等键 |
| `submitted_at` | timestamp without time zone | 提交时间（UTC） |
| `completed_at` | timestamp without time zone | 完成时间（UTC） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## catalog_channel_publish_job

OMS 渠道批量推送中某个平台的一次实际推送任务

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `batch_id` | bigint | 所属 catalog_channel_publish_batch.id |
| `master_product_id` | bigint | OMS master_product.id，本次推送的商品 |
| `target_master_variant_ids` | jsonb | 本次推送涉及的 OMS master_variant.id 数组 JSONB |
| `plugin_id` | character varying | 目标插件编码，例如 shopify |
| `plugin_installation_id` | bigint | 目标插件安装记录 ID |
| `plugin_installation_code` | character varying | 目标插件安装编码，例如 inst_shopify_xxx |
| `source_channel` | character varying | 目标渠道类型，例如 SHOPIFY / SHEIN / AMAZON |
| `source_channel_code` | character varying | 目标渠道编码，例如 Shopify 店铺域名 |
| `operation_type` | character varying | 推送动作：CREATE_PRODUCT 创建商品 / UPDATE_PRODUCT 更新商品 / PUBLISH_PRODUCT 发布商品 |
| `status` | character varying | 店铺任务状态：DRAFT 草稿 / SUBMITTED 已冻结待投递 / PROCESSING 处理中 / IN_REVIEW 审核中 / SUCCESS 成功 / FAILED 失败或结果待确认 / CANCELLED 草稿已取消 |
| `channel_version` | character varying | 平台返回的当前业务版本，例如商品版本、审核版本或平台 revision |
| `oms_payload_hash` | character varying | OMS 按 catalog.product.publish.v1 生成的请求 payload 内容指纹 |
| `platform_payload_hash` | character varying | App 转成平台请求后的 payload 内容指纹 |
| `idempotency_key` | character varying | 平台任务幂等键，不包含 batch_id |
| `app_draft_id` | character varying | App 为 OMS_PUSH 物化的草稿 ID |
| `app_publish_job_id` | character varying | App 侧发布任务 ID |
| `app_status` | character varying | App 返回的任务状态 |
| `app_response` | jsonb | App 接收或处理 OMS 请求时返回的响应 JSONB |
| `external_product_id` | character varying | 平台最终商品 ID |
| `external_group_ids` | jsonb | 平台最终中间层 ID 数组或映射 JSONB |
| `external_variant_ids` | jsonb | 平台最终变体 ID 数组或映射 JSONB |
| `request_payload` | jsonb | 发布内容 JSONB：DRAFT 为可编辑草稿 envelope，正式提交后为不可变提交 envelope，旧任务保留原 capability 请求 |
| `platform_response` | jsonb | App 回写的平台响应摘要 JSONB |
| `error_code` | character varying | 失败错误码 |
| `error_message` | character varying | 失败原因说明 |
| `last_callback_event_id` | character varying | 最后处理的 App 回调事件 ID，用于幂等排障 |
| `submitted_at` | timestamp without time zone | 提交时间（UTC） |
| `completed_at` | timestamp without time zone | 完成时间（UTC） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `next_delivery_at` | timestamp without time zone | 下一次允许认领投递的 UTC 时间，空表示未认领，不改变冻结发布内容 |
| `delivery_attempt_count` | integer | OMS 投递认领次数，恢复仍使用原发布尝试与幂等键 |
| `sales_channel_id` | bigint | 冻结发布目标的销售渠道主键；旧任务无法唯一定位时为空，不得默选安装下的首渠道 |
| `callback_version` | bigint | 当前冻结发布尝试已应用的单调回调版本；空表示插件未提供版本 |

## catalog_channel_publish_job_event

OMS 渠道推送平台任务状态事件历史

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `publish_job_id` | bigint | 所属 catalog_channel_publish_job.id |
| `event_type` | character varying | 事件类型：SUBMITTED 已提交 / APP_ACCEPTED App 已接收 / VALIDATION_FAILED 校验失败 / PLATFORM_SUBMITTED 已提交平台 / IN_REVIEW 审核中 / SUCCESS 成功 / FAILED 失败 / CALLBACK_RECEIVED 收到回调 |
| `from_status` | character varying | 事件发生前任务状态 |
| `to_status` | character varying | 事件发生后任务状态 |
| `callback_event_id` | character varying | App 回调事件 ID，用于回调幂等 |
| `message` | character varying | 事件说明或失败原因 |
| `raw_payload` | jsonb | 事件原始载荷 JSONB |
| `occurred_at` | timestamp without time zone | 事件发生时间（UTC） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## catalog_size_chart_template

尺码表模板主表，维护类目可复用的测量项集合

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `template_code` | character varying | 模板编码，同一商户下唯一 |
| `template_name` | character varying | 模板名称 |
| `category_id` | bigint | 适用 OMS 类目 ID，可为空表示通用模板 |
| `unit_system` | character varying | 单位体系：METRIC 公制 / IMPERIAL 英制 |
| `default_unit` | character varying | 默认测量单位，例如 cm / in |
| `status` | character varying | 状态：ACTIVE 启用 / INACTIVE 停用 |
| `remark` | character varying | 备注 |
| `external_mapping` | jsonb | 外部平台尺码模板映射 JSON |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## catalog_size_chart_template_dimension

尺码表模板测量项表，定义胸围、肩宽、衣长等列

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `template_id` | bigint | 尺码表模板 ID |
| `dimension_code` | character varying | 测量项编码，同一模板内唯一 |
| `dimension_name` | character varying | 测量项名称，例如 Bust / Shoulder / Length |
| `unit` | character varying | 测量项单位，未填时使用模板默认单位 |
| `value_type` | character varying | 值类型：NUMBER 单值数字 / RANGE 数值范围 / TEXT 文本说明 |
| `required_flag` | smallint | 是否必填：0 否 / 1 是 |
| `sort_order` | integer | 排序值，越小越靠前 |
| `external_mapping` | jsonb | 外部平台测量项映射 JSON |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## master_product_size_chart

商品尺码表主表，一个商品维护一份独立测量信息

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `product_id` | bigint | OMS 主商品 ID |
| `template_id` | bigint | 来源尺码表模板 ID，可为空 |
| `chart_name` | character varying | 商品尺码表名称 |
| `unit_system` | character varying | 单位体系：METRIC 公制 / IMPERIAL 英制 |
| `default_unit` | character varying | 默认测量单位，例如 cm / in |
| `status` | character varying | 状态：ACTIVE 启用 / INACTIVE 停用 |
| `source` | character varying | 来源：MANUAL 手工维护 / TEMPLATE 从模板初始化 / IMPORT 导入 |
| `external_mapping` | jsonb | 外部平台商品尺码表映射 JSON |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## master_product_size_chart_row

商品尺码表尺码行，维护 S、M、L 等尺码标签

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `size_chart_id` | bigint | 商品尺码表 ID |
| `size_label` | character varying | 尺码标签，例如 S / M / L |
| `sort_order` | integer | 排序值，越小越靠前 |
| `variant_option_value_id` | bigint | 关联的变体规格标准值 ID，可为空，仅用于初始化来源追踪 |
| `external_size_code` | character varying | 外部平台尺码编码 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## master_product_size_chart_cell

商品尺码表测量单元格，保存每个尺码在各测量项上的值

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `row_id` | bigint | 商品尺码表尺码行 ID |
| `dimension_code` | character varying | 测量项编码 |
| `dimension_name_snapshot` | character varying | 测量项名称快照，模板后续改名不影响历史商品 |
| `unit` | character varying | 测量单位 |
| `value_text` | character varying | 文本值或展示值 |
| `value_min` | numeric | 数值或范围最小值，支持小数 |
| `value_max` | numeric | 范围最大值，支持小数 |
| `sort_order` | integer | 排序值，越小越靠前 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## bundle_bom

套组 BOM 头表 —— 描述某个 BUNDLE master_variant 在某个版本下"由哪些组件构成"。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `bundle_variant_id` | bigint | 指向 master_variant.id，必须是 variant_class=BUNDLE 的记录（业务校验在 BundleBomDomainService） |
| `bom_version` | integer | 语义版本号，同一 BUNDLE 内从 1 开始递增；新版本激活时旧版本应被运营手动改成 INACTIVE |
| `status` | character varying | DRAFT 草稿 / ACTIVE 生效（同 BUNDLE 同时刻仅 1 条，由 uk_bundle_bom_active_per_variant 兜底） / INACTIVE 已停用 |
| `remark` | character varying | 备注（自由文本），可空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## bundle_bom_line

套组 BOM 明细 —— "1 个 BUNDLE 拆成什么样的组件、各 N 件"。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `bom_id` | bigint | 所属 bundle_bom.id |
| `component_variant_id` | bigint | 组件 master_variant.id，必须是 SIMPLE / CHILD（DomainService 写入时校验 variant_class != BUNDLE） |
| `quantity` | integer | 每个 BUNDLE 包含的组件数量（必须 ≥ 1） |
| `sort_order` | integer | 展示排序权重，仅影响 UI / 派单行顺序 |
| `remark` | character varying | 备注（自由文本），可空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `oms_uom_id` | bigint | 组件选用的 OMS SKU 单位 ID，对应 master_variant_uom.id；历史行为空，按基准单位数量理解 |

## catalog_auto_pairing_setting

商品自动化设置（商户级单行）：渠道自动映射、仓库自动映射、订单导入自动建商品三个开关，无记录视为全关

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `channel_auto_pairing_enabled` | boolean | 销售渠道自动建立映射：开启后，同步进来的未配对渠道商品，若 SKU 与 OMS 商品精确相同、且渠道默认单位能在该商品的单位里找到同名单位，自动建立映射与 1:1 单位换算行；单位对不上则不建映射 |
| `location_auto_pairing_enabled` | boolean | 仓库自动建立映射：开启后，仓库商品同步进来时按 SKU 与仓库商品编码相同自动建立映射并按单位字典配换算行。关闭只停「建」，商品下架清映射、仓库卸载断映射照常执行；「仓库商品导入」页面的显式建档也不受本开关约束 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `order_auto_create_product_enabled` | boolean | 订单导入自动建商品：开启后，销售订单、出库单、入库单导入时认不出的货号自动建成 OMS 商品并建好映射；请求里的 options.autoCreateProducts 非空时以请求为准；推单应用须有 catalog.masterdata.import.v1 权限，Excel 导入不受本开关影响 |

## catalog_channel_listing_unlink_tombstone

渠道 listing 解除绑定墓碑，用于阻止已手动解除的旧绑定被同步流程自动恢复

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `sales_channel_id` | bigint | 销售渠道 ID，来自解除前的渠道绑定关系 |
| `channel_listing_id` | bigint | 渠道商品快照 ID，指向解除前绑定的 channel_listing 行 |
| `source_channel` | character varying | 来源渠道类型，例如 TIKTOK / SHOPIFY |
| `source_channel_code` | character varying | 来源渠道编码，例如店铺域名或渠道账号编码 |
| `external_product_id` | character varying | 平台侧商品 ID，用于恢复同步后识别旧渠道商品 |
| `external_variant_id` | character varying | 平台侧 SKU ID，用于恢复同步后识别旧渠道 SKU |
| `channel_sku` | character varying | 渠道 SKU 编码，用于展示与匹配抑制辅助判断 |
| `old_channel_link_id` | bigint | 解除前的 master_variant_channel_listing.id，用于幂等记录解除决策 |
| `old_master_product_id` | bigint | 解除前绑定的 OMS master_product.id |
| `old_master_variant_id` | bigint | 解除前绑定的 OMS master_variant.id |
| `unlink_reason` | character varying | 解除原因：MANUAL_UNLINK 用户手动解除 / CHANNEL_REMOVED_UNLINK 渠道商品已删除后解除 |
| `decision` | character varying | 后续自动处理决策：SUPPRESS_AUTO_RELINK 禁止同步流程自动恢复旧绑定 |
| `unlinked_by` | character varying | 执行解除的 OMS 用户 ID；系统上下文为空 |
| `unlinked_at` | timestamp without time zone | 解除发生时间（UTC） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## master_variant_pallet_config

SKU 的 B2B 托盘装载规则；无活跃记录表示未配置托盘规则

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `master_variant_id` | bigint | OMS SKU ID，对应 master_variant.id |
| `pallet_type` | character varying | 托盘类型：GMA_STANDARD GMA 标准托盘 / EURO_PALLET 欧标托盘 / CUSTOM 自定义托盘 |
| `cartons_per_pallet` | integer | 每托最大箱数，必须为正整数 |
| `max_pallet_weight` | numeric | 单托最大重量，单位千克，必须为正数 |
| `max_pallet_height` | numeric | 单托最大高度，单位厘米，必须为正数 |
| `pallet_length` | numeric | 自定义托盘长度，单位厘米；仅 CUSTOM 使用 |
| `pallet_width` | numeric | 自定义托盘宽度，单位厘米；仅 CUSTOM 使用 |
| `pallet_height` | numeric | 自定义托盘高度，单位厘米；仅 CUSTOM 使用 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## master_variant_pairing_summary

商品配对汇总：每个配过渠道或仓库的变体一行，存配到的渠道与仓、单位配置状态，供商品映射列表筛选分页与映射总览计数直接读取；一个都没配的变体没有行

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `master_variant_id` | bigint | 变体（master_variant.id），同一商户下唯一 |
| `channel_ids` | ARRAY | 配到的销售渠道编号，升序去重；不含内置兜底渠道，含已断开或已删除的渠道（查询时只认当前可配对的渠道） |
| `channel_uom_normal_ids` | ARRAY | 有单位正常的配对的渠道编号，升序去重；配对没指定单位（即基准单位）或指定的单位在变体上启用，算正常 |
| `channel_uom_missing_ids` | ARRAY | 有单位失效的配对的渠道编号，升序去重；配对指定的单位在变体上已删除或未启用，算失效。同一渠道可同时出现在本列与上一列 |
| `source_channels` | ARRAY | 配到的渠道商品所属平台，升序去重，例：SHOPIFY；只取刊登型配对、渠道商品仍存在的 |
| `channel_source_keys` | ARRAY | 「渠道编号:平台」组合，升序去重，例：1932900000000000101:SHOPIFY；按单个渠道筛平台时用 |
| `location_ids` | ARRAY | 绑到的仓库编号，升序去重；含已断开、已停用的仓（查询时只认当前挂在连接上的在用仓） |
| `channel_uom_status` | character varying | 渠道配对的单位汇总状态：NOT_CONFIGURED 没有渠道配对 / NORMAL 全部正常 / PARTIAL 有正常也有失效 / MISSING 全部失效 |
| `warehouse_uom_status` | character varying | 仓库绑定的单位汇总状态，取各绑定中最严重的：NOT_CONFIGURED 没有仓库绑定 / WAREHOUSE_DICT_MISMATCH 有单位编码不在仓库单位字典里 / CONFLICT 有单位冲突 / ARCHIVED 有单位已归档 / NORMAL 全部正常 / PARTIAL 有正常也有缺单位 / MISSING 全部缺单位 |
| `computed_at` | timestamp without time zone | 最近一次重算这一行的时刻（UTC），取写入事务的开始时刻；两次重算并发时，先开始的那次后写回不会覆盖或删除开始得更晚的那次写下的行 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## warehouse_item_mapping

仓库货号映射结果：每个仓库连接下每个在售仓库货号是否配上了我方商品，供映射计数与抽屉列表直接读取

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `installation_code` | character varying | 仓库连接的插件安装编码，例：inst_item-wms_jmetggx7 |
| `external_item_code` | character varying | 仓库货号（location_item.external_item_code），同一连接下唯一；只收在售的货号，下架或删除后这一行随之删除 |
| `external_item_id` | character varying | 仓库商品编号（location_item.external_item_id）；同货号有多行时取其中一行，仓库改货号时据此清掉旧货号那一行 |
| `item_name` | character varying | 仓库商品名称，抽屉按名称搜索用，随仓库商品同步更新 |
| `mapping_status` | character varying | 映射状态：MATCHED 已配上 / NO_MATCH 没有有效绑定（绑定的商品须在售、仓库须仍挂在本连接上） / BASE_UOM_UNPAIRED 有绑定但仓库基准单位在商品上没有对应单位 |
| `computed_at` | timestamp without time zone | 最近一次重算这一行的时刻（UTC），取写入事务的开始时刻；两次重算并发时，先开始的那次后写回不会覆盖或删除开始得更晚的那次写下的行 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## catalog_warehouse_push_setting

商品推送到仓库的连接级开关：一条仓库连接一行，没有行等同关

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `installation_code` | character varying | 仓库连接的插件安装编码（plugin_installation.installation_code） |
| `enabled` | smallint | 是否推送：0 关（默认）/ 1 开。开着时商品有改动即推送到该连接的仓库系统，并按 SKU 自动绑定该连接下的各个仓 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## catalog_warehouse_push_record

商品推送到仓库的推送记录：一个 SKU 在一条仓库连接上一行，记当前推送状态与最近一次结果

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `master_variant_id` | bigint | OMS SKU（master_variant.id） |
| `installation_code` | character varying | 仓库连接的插件安装编码 |
| `status` | character varying | 推送状态：PENDING 待推送（含仓库暂时不可用、等待退避重推）/ SYNCED 已推送 / FAILED 推送失败（需人处理，改了商品或手动重推后重新推送） |
| `force_push` | smallint | 下次推送是否强制写仓库：0 否（内容与上次推送相同时插件跳过）/ 1 是（手动重推置位，推送成功后复位） |
| `revision` | integer | 改动序号：每次标记待推送加一。推送结果只在序号未变时才收口，推送途中商品又改了就保持待推送、下一轮推最新内容 |
| `attempts` | integer | 仓库暂时不可用时的连续重推次数，推送成功或标记新改动时清零 |
| `next_attempt_at` | timestamp without time zone | 待推送记录最早可推送的时刻（UTC）：新改动稍作合并后推，暂时性失败按退避推迟 |
| `external_item_id` | character varying | 仓库系统的商品档案 ID（如 item-wms 的 ITEM-10238636），首次推送成功后回填 |
| `last_outcome` | character varying | 最近一次推送结果：CREATED 新建了仓库商品 / UPDATED 更新了仓库已有商品 / UNCHANGED 内容未变未写仓库 / FAILED 失败 |
| `last_pushed_at` | timestamp without time zone | 最近一次推送成功的时刻（UTC） |
| `last_attempt_at` | timestamp without time zone | 最近一次尝试推送的时刻（UTC） |
| `error_code` | character varying | 最近一次失败的错误码（插件错误目录中的 code，如 ITEM_BASE_UOM_MISMATCH），成功后清空 |
| `error_message` | character varying | 最近一次失败的原因，存受控消息引用，读取时按用户语言翻译，成功后清空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## substitution_rule

缺货替代规则：原商品在某个仓缺货时按倍率改发替代商品，一行是一组「原商品 → 替代商品 + 替代商品单位」

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `master_variant_id` | bigint | 原商品（顾客下单的商品），master_variant.id |
| `substitute_variant_id` | bigint | 替代商品，master_variant.id；不能等于原商品 |
| `master_uom_code` | character varying | 原商品单位，原商品的 OMS 单位编码 master_variant_uom.oms_uom_code；同一原商品下各行相同，例 EA |
| `substitute_uom_code` | character varying | 替代商品单位，替代商品的 OMS 单位编码 master_variant_uom.oms_uom_code，例 CS |
| `ratio` | integer | 替代倍率：1 个 master_uom_code 的原商品 = ratio 个 substitute_uom_code 的替代商品，正整数，按配置原样使用、不折算基准单位，例 12 |
| `priority` | integer | 同一原商品下替代商品的先后，升序，值越小越先用 |
| `enabled` | smallint | 是否启用：1 启用 / 0 停用 |
| `retailer_scope` | character varying | 零售商订单的适用范围：ALL 全部零售商 / SELECTED 只限 retailer_ids 里的零售商 / NONE 不适用零售商订单。没有零售商的订单不看本列，启用即适用 |
| `retailer_ids` | jsonb | 适用的零售商 retailer.id 数组，仅 retailer_scope = SELECTED 时有值，例 [1930000000000101, 1930000000000102]；其余取值为空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## substitution_setting

商户级替代规则设置：每个商户至多一行，无记录等同全部开关关闭

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `prefer_original_item` | boolean | 原商品优先（宁可拆单也先发原商品）：false 关闭，默认整单优先，整单同仓凑不齐时优先改用替代品在单仓凑整单 / true 开启，保留原商品拆单，仅整单将挂起时才改用替代品凑整单 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
