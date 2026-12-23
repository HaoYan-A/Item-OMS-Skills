# 入库表结构参考

> 由 scripts/gen-ai-sql-skill.sh 从 information_schema 生成，勿手改。

字段说明含枚举取值。租户/商户/审计操作人/乐观锁版本列已隐去（tenant_id、merchant_id 系统自动注入，不要写进 SQL）。

## inbound_order

入库单头，镜像外部仓库系统收货单据的预告层；以仓库系统为事实来源。行上实收量随快照覆盖，增量事实落在 inbound_receipt_event；采购单已收量由入库单生命周期回写

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_no` | character varying | OMS 入库单号，格式 IB-yyyyMMdd-NNNNN，按商户按天递增 |
| `plugin_installation_id` | bigint | 同步来源的插件安装实例 id |
| `location_id` | bigint | 收货仓库 id，建单必填；仓库解析不到时报文停在信封不建单 |
| `location_name` | character varying | 收货仓库名称快照 |
| `external_code` | character varying | 仓库收货单号，形如 RN-252379；OMS 主动下发未获回执时为空 |
| `external_unique_key` | character varying | 仓库侧天然去重键原文（竖线拼接），排查重复建单的直接证据 |
| `external_oms_id` | character varying | 仓库记录的上游系统单号（omsId），用于识别单据归属并认领 OMS 自己下发的单；旧系统格式形如 PO100008674-RG-1 |
| `external_oms_master_id` | character varying | 仓库记录的上游系统主单号（omsMasterId），旧系统放采购单号 |
| `external_source` | character varying | 仓库单据来源渠道原话，如 MANUAL 人工 / EDI 电子报文 / OMS 与 POM 上游系统 / WEB / UPLOAD 等，开放词表原样镜像 |
| `external_customer_id` | character varying | 仓库货主组织号，形如 ORG-262，接收时与安装实例绑定校验 |
| `source_doc_type` | character varying | 来源类型：MANUAL 手工 / WMS_DIRECT 仓库直建 / TRANSFER_ORDER 调拨 / PURCHASE_ORDER 采购单预留 / PURCHASE_ARRIVAL_BATCH 采购到货批次 / AFTER_SALES_ORDER 售后单退货 |
| `source_doc_no` | character varying | 来源单据号 |
| `source_doc_id` | bigint | 来源单据 id |
| `po_no` | character varying | 采购订单号，纯引用不建外键；采购到货批次生成的单填 OMS 采购单号，一批多张采购单时用逗号拼在一起；OMS 下发的单以 OMS 为准、仓库快照不覆盖，仓库直建的单跟随仓库（仓库可把多个单号用逗号拼在一起） |
| `reference_no` | character varying | 上游业务参考号；OMS 下发的单以 OMS 为准、仓库快照不覆盖，仓库直建的单跟随仓库 |
| `rma_no` | character varying | 退货授权号 |
| `receipt_type` | character varying | 仓库单据类型原话（开放词表，纯审计展示）；收敛分类由插件在 receiptCategory 契约字段给出，本列不参与判断；仓库存量迁移单存在空值，允许为空 |
| `receipt_category` | character varying | 收货分类，取内置值或自动值。内置值：PURCHASE 采购收货 / TRANSFER 调拨收货 / RETURN 退货收货 / MATERIAL_PURCHASE 物料采购 / ASSEMBLY 组装收货 / INVENTORY_RECEIPT 库存收货 / CUSTOMER_TRANSFER 客户转入 / OTHER 其他（仓库没给单据类型）；只有 PURCHASE / TRANSFER / RETURN 能用来建单。自动值：仓库插件映射不到、原样上报的仓库单据类型，规整为大写下划线形式后存下（如 TRANSLOAD），只出现在仓库直建的单上。在途口径按分类过滤 |
| `status` | character varying | OMS 派生状态：PENDING 已建单未获仓库回执（手工下发单专属，不计在途）/ IN_TRANSIT 在途 / RECEIVING 收货中 / RECEIVED 已收完 / CLOSED_SHORT 短收关单 / CANCELLED 已取消（唯一硬终态） |
| `external_status` | character varying | 仓库状态原话（开放词表，纯审计展示）；状态派生走快照的标准生命周期词，本列不参与判断 |
| `exception_flag` | smallint | 异常旁路旗：1 有异常 / 0 正常；EXCEPTION 标准生命周期信号走这里，主状态不动 |
| `exception_type` | character varying | 异常分类：WMS_EXCEPTION 仓库侧异常镜像 / FACILITY_UNRESOLVED 仓库未解析 / PROCESS_FAILED 消化失败 / REJECTED 仓库拒单（可重试）/ FAILED 下发协议失败（可重试）/ CONFIRM_WRITEBACK_FAILED 受理后回写失败（禁止重试，只能补写单号） |
| `exception_reason` | character varying | 异常原因描述，用户可见文案需脱敏 |
| `exception_at` | timestamp without time zone | 异常置旗时刻（UTC） |
| `expected_arrival_at` | timestamp without time zone | 预计到货时刻（UTC）；仓库侧的预约时刻 / 预计到达双源取值在插件翻译层完成，两者填充率都低允许为空 |
| `in_yard_at` | timestamp without time zone | 车辆或货物到场时刻（UTC） |
| `devanned_at` | timestamp without time zone | 卸货完成时刻（UTC） |
| `received_start_at` | timestamp without time zone | 开始收货时刻（UTC）；与卸货完成时刻不构成严格先后顺序，实测存在乱序 |
| `received_at` | timestamp without time zone | 收货完成时刻（UTC） |
| `closed_at` | timestamp without time zone | 关单时刻（UTC） |
| `external_created_at` | timestamp without time zone | 仓库侧创建时刻（UTC） |
| `external_updated_at` | timestamp without time zone | 仓库侧更新时刻（UTC），兼作快照陈旧判定的单调守卫：报文严格早于本列则丢弃；仓库存量迁移单本列可为空，空值不参与判定 |
| `external_carrier_code` | character varying | 承运商在仓库侧的外部编码（Item WMS 即组织号形如 ORG-100），双来源：下发时回写出站映射结果，仓库收货单快照带回时落原文，末次交换为准。OMS 侧承运商在 oms_carrier_id / carrier_code |
| `tracking_no` | character varying | 运单号 |
| `container_no` | character varying | 集装箱号 |
| `trailer_no` | character varying | 拖车号 |
| `seal_no` | character varying | 铅封号 |
| `bol_no` | character varying | 提单号 |
| `shipping_method` | character varying | 到仓运输方式：TL 整车 / LTL 零担 / WILL_CALL 自提 / SP 小包 |
| `total_expected_qty` | numeric | 行预计量算术和（跨行跨单位直接相加），仅列表页粗览，不作任何口径依据 |
| `total_received_qty` | numeric | 行实收量算术和（跨行跨单位直接相加），仅列表页粗览，不作任何口径依据 |
| `note` | character varying | 仓库用户备注 |
| `extra_attributes` | jsonb | 单头扩展字段：OMS 下发的单是建单时给的值（如接口导入的 MISC01..MISC25），以 OMS 为准、仓库快照不覆盖；仓库直建的单是插件收进来的低价值镜像字段（动态字段、receiptSubType 等），跟随仓库 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `dispatch_attempt` | integer | 下发业务尝试次数：拒单重试时递增（换幂等键让仓库系统视为新单），协议失败重试不递增（同幂等键） |
| `dispatched_at` | timestamp without time zone | 下发受理时刻（UTC）：仓库系统返回单号的时刻 |
| `pending_external_code` | character varying | 回写失败暂存的仓库系统单号：插件已受理但本地确认落库失败时暂存，人工补写后清空 |
| `pending_external_id` | character varying | 回写失败暂存的仓库系统单据 id，与 pending_external_code 成对 |
| `oms_carrier_id` | bigint | OMS 承运商主数据 id（软引用 carrier.id）：下发时把 OMS 承运商身份交给仓库插件，由插件换成仓库系统承运商值 |
| `order_source` | character varying | 订单创建来源：MANUAL 人工录入 / API 接口创建 / EDI 电子数据交换；仓库直建的镜像单为空 |
| `external_import_order_code` | character varying | 外部系统单号：接口导入时由外部系统提供，Excel 导入时取表格里的外部单号，是重复推送 / 重复上传的去重锚点；页面手工建单等其余建单路径为空 |
| `external_app_installation_id` | bigint | 推单进来的外部应用安装实例 id，接口导入建单时写入；Excel 导入与其余建单路径为空 |
| `currency` | character varying | 单据币种，ISO 4217 编码如 USD；建单方声明，空表示该单无金额上下文（调拨批次等）。单据内单币种：本列非空时行级币种必须为空或与之相同 |
| `location_code` | character varying | 收货仓库 OMS 编码快照（location.code），建单时以仓库主数据为准写入 |
| `location_external_code` | character varying | 收货仓库在仓库系统侧的编码快照（location.external_code），随建单写入 |
| `carrier_code` | character varying | OMS 承运商编码快照，预派承运商时以承运商主数据为准覆盖；与 oms_carrier_id 成对，不承载自由文本 |
| `external_carrier_name` | character varying | 承运商在仓库侧的外部名称，与 external_carrier_code 成对（取映射表展示标签），映射未配标签或快照来源不带名称时为空 |
| `custom_fields` | jsonb | 仓库回报的单头动态字段，原键名原值，例 {"dynTxtPropertyValue05":"001"}；以仓库为准，每份收货快照整体替换，为空表示没有 |
| `archived_at` | timestamp without time zone | 运维移出单据页面的 UTC 时刻，保留仓库匹配及收货历史 |
| `custom_po_no` | character varying | 商户自己的采购单号，只有采购到货批次生成的单从采购单带入，一批多张采购单时用逗号拼在一起；其余来源为空，仓库快照不覆盖 |

## inbound_order_line

入库单行项表，镜像仓库收货单行；预计量与实收量为绝对量覆盖语义

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `inbound_order_id` | bigint | 所属入库单 id |
| `line_no` | integer | OMS 行号，建行时按 1..N 重排；仓库行号字段实测恒空不可用 |
| `external_line_id` | character varying | 仓库行主键，32 位十六进制字符串，行配对的精确定位键 |
| `external_po_line_no` | character varying | 采购到货批次生成的行填所属 OMS 采购单号，以 OMS 为准、仓库快照不覆盖；其余行是仓库记录的采购单行号，跟随仓库 |
| `source_doc_line_id` | bigint | 来源单据行 id，仓库直建镜像单恒为空，预告单下发时写入 |
| `external_item_id` | character varying | 仓库商品档案号，形如 ITEM-10230487，与 location_item.external_item_id 同口径；行上无商品编码与名称，品名在查询侧读时解析 |
| `master_variant_id` | bigint | OMS 主商品变体 id 软引用；商品配对未接入恒为空，由查询侧或对账任务按需解析 |
| `expected_qty` | numeric | 预计数量（仓库申报量），与实收量的计量单位可以不同，直接相减前必须核对单位 |
| `uom_id` | character varying | 预计数量的仓库计量单位原话，形如 EA1.0 |
| `received_qty` | numeric | 实收数量，仓库侧为绝对累计量，快照同步以覆盖语义写入；允许大于预计量——仓库允许超收，禁止加已收不超预计的校验 |
| `received_uom_id` | character varying | 实收数量的仓库计量单位原话，与预计单位是独立字段、未收货时为空 |
| `expected_pallet_qty` | numeric | 预计板数 |
| `pallet_qty` | numeric | 实际板数 |
| `lot_no` | character varying | 批次号 |
| `expiration_date` | date | 效期 |
| `mfg_date` | date | 生产日期 |
| `disposition` | character varying | 处置维度（行级品质轴）：GOOD 正品 / DAMAGE 残次，插件自仓库行的品质字段镜像；将来质检拆桶挂独立检验对象 |
| `over_receipt_tolerance` | numeric | 超收容差百分比，仅存值不做拦截规则；容差额度挂来源行还是入库行的口径待采购关联时定 |
| `slot_code` | character varying | 收货落位库位码 |
| `pallet_nos` | jsonb | 托盘号数组 |
| `carton_nos` | jsonb | 箱号数组 |
| `sn_list` | jsonb | 序列号数组 |
| `purchase_price` | numeric | 采购单价 |
| `purchase_price_currency` | character varying | 采购单价币种 |
| `note` | character varying | 行备注 |
| `extra_attributes` | jsonb | 行扩展字段：OMS 下发的单是建单时给的值（如接口导入的 MISC01..MISC25），以 OMS 为准、仓库快照不覆盖；仓库直建的单是插件收进来的低价值镜像字段（动态字段、第二计量单位等），跟随仓库 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `owner_id` | bigint | 行级货主（货权归属方）主数据 id；为空表示这行未接主数据。下发时配了手工映射就发映射的 title 组织号，否则发货主编码；收货单快照回流时按仓库侧 title 重新判定归属 |
| `owner_code` | character varying | 行级货主编码快照；挂了 owner_id 时以货主主数据编码为准 |
| `external_owner_code` | character varying | 行级货主在仓库侧的 title 组织号（如 ORG-16201）。来源：导入报文按仓库侧值给货主时留原文；下发时写入本次送出的值，插件接单后回报实际组织号再覆盖；收货单快照回流时按仓库侧值整体覆盖，快照没带这个字段时不动 |
| `supplier_id` | bigint | 行级供应商主数据 id；为空表示这行未接主数据。非空时下发走「供应商 × 仓库」映射翻译成仓库侧供应商组织号，未映射则留空不下发 |
| `supplier_code` | character varying | 行级供应商编码快照；挂了 supplier_id 时以供应商主数据编码为准 |
| `external_supplier_code` | character varying | 行级供应商在仓库侧的组织号（如 ORG-16301）；两个来源：导入报文按仓库侧值给供应商时留原文，仓库直建镜像单由快照回填。直建单据它反查映射补绑 supplier_id。权威属仓库，收货单快照回流时按仓库侧值整体覆盖 |
| `external_owner_name` | character varying | 行级货主在仓库侧的名称，与 external_owner_code 成对；下发时写手工映射的展示标签或插件回报的仓库侧名称，导入 / 快照来源不带名称时为空 |
| `external_supplier_name` | character varying | 行级供应商在仓库侧的外部名称，与 external_supplier_code 成对（派单回写映射展示标签），导入 / 快照来源不带名称时为空 |
| `receipt_quality_status` | character varying | 品质明细提供状态：DETAILED 已提供、UNAVAILABLE 暂缺；NULL 为未提供明细的来源 |
| `receipt_quality_details` | jsonb | 按原入库行锚定的品质明细：外部明细编号、品质、数量、单位与仓库业务时间；不使用当前库存余额 |
| `received_lots` | jsonb | 按批次的实收明细，仓库收货快照全量覆盖：数组，每项 lotNo 批次号 / expirationDate 过期日期（YYYY-MM-DD） / mfgDate 生产日期（YYYY-MM-DD） / quantity 实收数量 / uomCode 数量的仓库单位；三个批次字段都可空。NULL 表示仓库没给出或暂取不到 |
| `custom_fields` | jsonb | 仓库回报的行动态字段，原键名原值，例 {"dynTxtPropertyValue05":"001"}；以仓库为准，每份收货快照整体替换，为空表示没有 |
| `reference_no` | character varying | 下单方的稳定行号（接口导入行 referenceNo，对应 EDI 943 的 LX01），以 OMS 为准、仓库快照不覆盖；可重复、可空 |
| `sku` | character varying | 下单方给的 SKU 原文（接口导入行 sku），收货确认原样带回，以 OMS 为准、仓库快照不覆盖；页面手工建单与仓库直建的单为空 |
| `upc_code` | character varying | 下单方给的 UPC 原文（接口导入行 upcCode），收货确认原样带回，以 OMS 为准、仓库快照不覆盖；可空 |

## inbound_receipt_event

收货流水表，每次观察到行实收量变化追加一条不可变记录，由快照差分生成；是采购进度派生与质检拆桶的事实落点

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `inbound_order_id` | bigint | 所属入库单 id（冗余，免二级关联） |
| `inbound_order_line_id` | bigint | 所属入库单行 id |
| `location_id` | bigint | 收货仓库 id（冗余） |
| `external_item_id` | character varying | 仓库商品档案号（冗余）；主商品变体不冻结到流水，消费方从行上读 |
| `qty_delta` | numeric | 本次增量 = 覆盖后绝对量 - 覆盖前绝对量；仓库纠正超收时允许为负，负增量伴随告警留痕 |
| `received_qty_before` | numeric | 覆盖前的行实收绝对量 |
| `received_qty_after` | numeric | 覆盖后的行实收绝对量 |
| `source` | character varying | 流水来源：INITIAL_IMPORT 首轮全量导入从零补到当前值 / SNAPSHOT_DIFF 快照差分产生的真实增量 |
| `occurred_at` | timestamp without time zone | 收货事实时刻（UTC），按报文的收货完成时刻、更新时刻、创建时刻降级取值，不取消化时的当前时间——防收货趋势在上线日堆假柱 |
| `envelope_id` | bigint | 产生本条流水的信封 id，追溯到具体报文 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## inbound_receipt_confirmation

仓库出的收货确认：仓库关单（或按收货任务分次）时认定的收货结果，由插件报给 OMS，收货确认通知单照它出。只有插件声明收货确认由仓库出时才有

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `inbound_order_id` | bigint | 所属入库单 inbound_order.id |
| `plugin_installation_id` | bigint | 报来这份收货确认的仓库插件安装实例 plugin_installation.id |
| `external_code` | character varying | 仓库收货单号，例：RN-70375 |
| `receive_task_id` | character varying | 确认范围：仓库按收货任务分次出收货确认时为收货任务号，例：TASK-2001224；整单出一份时为空 |
| `external_id` | character varying | 仓库这份收货确认的记录号（当前内容取自的那一条），例：6040c298d9fec94e93b2c720a75326c1 |
| `warehouse_status` | character varying | 仓库收货单状态原话，纯留痕，例：CLOSED / FORCE_CLOSED / PARTIAL_RECEIVED |
| `lifecycle_status` | character varying | 收货结果的标准状态：RECEIVED 收完（含超收） / CLOSED_SHORT 短收关单 / RECEIVING 收货中（按收货任务分次出时收货单尚未关单） |
| `received_at` | timestamp without time zone | 仓库记的收货时刻（UTC） |
| `confirmed_at` | timestamp without time zone | 仓库出这份收货确认的时刻（UTC） |
| `location_time_zone` | character varying | 仓库时区，IANA 名，例：America/Los_Angeles；仓库没给时为空 |
| `note` | text | 仓库收货单备注 |
| `revision` | integer | 修订号，首份为 1；同一确认范围的内容变了（仓库重发更正）加 1，内容没变不加 |
| `content_digest` | character varying | 收货结果内容摘要（SHA-256 十六进制），判断仓库重报的是不是同一份内容 |
| `lines` | jsonb | 收货明细：每项对应一个入库单行上的一种品质与批次，含入库单行 id、实收数量与单位、品质、批次号、效期、生产日期。例：[{"inboundOrderLineId":1890000000000000101,"externalItemId":"ITEM-10230487","receivedQty":72,"uomCode":"EA1.0","disposition":"GOOD","lotNo":null}] |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `latest_confirmed_at` | timestamp without time zone | 同一确认范围已观察到的最新仓库确认时刻（UTC），含内容不变的重发，用于拦截迟到报文 |

## inbound_envelope

入库回写信封表，收货单快照报文（标准契约）的统一留痕行；数据库即队列，收到即落库、状态在行上推进、失败带原因可重试，绝不静默丢弃

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `provider_app_installation_id` | bigint | 来源插件安装实例 id |
| `installation_code` | character varying | 来源插件安装实例编码，消化时重建调用上下文用 |
| `plugin_code` | character varying | 来源插件编码，列表筛选展示用 |
| `external_code` | character varying | 仓库收货单号，形如 RN-252379，与仓库一起构成分组键：同仓同单号的信封按序串行消化；报文中解析不出时为空 |
| `facility_code` | character varying | 插件注入的仓库码（OMS 口径，等于 location.external_code）；仓库系统的收货单报文本身不含仓库字段，仓库上下文只通过其请求头传入，本列由插件按「这条数据从哪个仓查来的」注入 |
| `location_id` | bigint | 接收段按（安装实例, 仓库码）解析出的 OMS 仓库 id；解析不到为空，落 REJECTED 留痕待主数据补齐后重放 |
| `idempotency_key` | character varying | 幂等键 = 仓库单号竖线拼接归一化契约报文的 SHA-256 摘要；同报文重投撞键折叠，内容变化必落新信封；不用更新时刻做键——存量迁移单更新时刻为空会退化成同键互撞 |
| `source_occurred_at` | timestamp without time zone | 来源报文的业务时刻（UTC；仓库侧更新时刻，缺则创建时刻，回落取值在插件侧完成），组内消化排序用。裸串与带偏移串均按 UTC 解释，不按仓库时区换算 |
| `source_occurred_zoned` | smallint | 1=上报串自带时区偏移 / 0=裸串；两者均按 UTC 落值，本列仅留痕，不再触发按仓库时区的换算 |
| `raw_payload` | jsonb | 原始快照报文 JSONB 直存（重放数据源）；超过 5MB 的落库后搬到对象存储（见 raw_payload_ref），本列置空 |
| `raw_payload_truncated` | smallint | 1 = 报文超限、只留摘要与字节数，无法处理（历史上超 512KB 的报文，或超过 64MB 硬上限的报文；同一份完整报文重推时补回原文）/ 0 = 完整 |
| `raw_payload_digest` | character varying | 归一化报文的 SHA-256 摘要 |
| `payload_bytes` | integer | 原始报文字节数 |
| `ingest_status` | character varying | 处理状态：RECEIVED 排队 / PROCESSING 认领中 / PROCESSED 消化成功 / DUPLICATE_IGNORED 重复忽略 / STALE_IGNORED 陈旧忽略 / PROCESS_FAILED 失败待重试 / REJECTED 拒收留痕 |
| `lease_expire_at` | timestamp without time zone | 认领租约到期时刻，PROCESSING 行持有，崩溃后按到期回收 |
| `retryable` | smallint | 1 到期后可被队列重新认领 / 0 退出调度只能人工兜底 |
| `retry_count` | integer | 已失败重试次数 |
| `max_retry_count` | integer | 重试次数上限，默认 6 次指数退避 |
| `next_retry_at` | timestamp without time zone | 下次重试时刻 |
| `reject_reason_code` | character varying | 拒绝或失败原因码：RN_MISSING / FACILITY_MISSING / FACILITY_UNRESOLVED / FACILITY_REPLAY_CONFLICT / LIFECYCLE_UNRESOLVED（插件送了标准词表外的生命周期信号，含字面 UNKNOWN）/ PARAMS_INVALID / SOURCE_INSTALLATION_NOT_FOUND / PAYLOAD_TRUNCATED / OPTIMISTIC_LOCK / SYSTEM_ERROR |
| `reject_reason_msg` | character varying | 拒绝或失败原因描述，截断至 1024 字符 |
| `warning_detail` | jsonb | 消化成功但有告警的明细，如实收量下降的负增量留痕 |
| `processed_at` | timestamp without time zone | 到达终态的时刻 |
| `inbound_order_id` | bigint | 消化命中的入库单 id，成功后回填 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `report_type` | character varying | 报文类型：RECEIPT_SNAPSHOT 仓库收货快照回写 / ORDER_IMPORT 外部系统入库单导入 / RECEIPT_CONFIRMATION 仓库收货确认回写 |
| `raw_payload_ref` | character varying | 超过 5MB 的原始报文在对象存储上的 key（bucket 内相对路径，按信封 id + 报文摘要命名，一个对象只归一行）；报文直存在 raw_payload 时为空 |

## inbound_arrival_claim

入库到场预测锚点：一行 = 某入库单行上次评估时观察到的实收量（base UOM），增量补进在仓量后锚前移

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `inbound_order_line_id` | bigint | 入库单行主键 inbound_order_line.id，锚点身份键 |
| `location_id` | bigint | 上次预加落到的仓库 location.id |
| `external_item_id` | character varying | 上次预加落到的仓库商品档案号；行改绑商品时与最新键不一致，只重置锚不出账 |
| `uom_id` | character varying | 上次折算采用的申报单位（实收单位，缺席回落预期单位）；与最新事件不一致视为口径漂移，只重置锚不出账 |
| `uom_base_qty` | numeric | 上次折算采用的 base UOM 换算系数；单位码相同但商品档案重导致系数变化时同样视为口径漂移，只重置锚不出账 |
| `predicted_qty` | numeric | 上次评估时观察到的行实收量（base UOM）。观测值而非已落账值：负向差额被在仓余量钳位截断时本列仍落观测值，截断量不补记；镜像建单等不出账场景锚照常前移 |
| `source_version` | bigint | 锚水位：上次评估事件携带的入库单聚合乐观锁版本。发件箱重投可致同聚合事件乱序，早于水位的事件整行忽略（锚也不动），防旧观察覆盖新观察产生反向错账 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
