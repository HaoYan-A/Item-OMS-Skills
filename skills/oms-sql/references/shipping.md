# 物流表结构参考

> 由 scripts/gen-ai-sql-skill.sh 从 information_schema 生成，勿手改。

字段说明含枚举取值。租户/商户/审计操作人/乐观锁版本列已隐去（tenant_id、merchant_id 系统自动注入，不要写进 SQL）。

## shipping_order

OMS 统一运单主表

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_no` | character varying | OMS 内部统一运单号 |
| `parent_order_no` | character varying | 父运单号，用于主子运单、Master BOL、多段运输 |
| `business_type` | character varying | 运单业务用途：OUTBOUND 销售出库 / RETURN 退货 / TRANSFER 转仓调拨 / EXCHANGE 换货 / REPLACEMENT 替换发货 / RESHIP 补发 / INBOUND 入库运输 / MANUAL 手工创建 / IMPORT 进口（货代插件同步进来，只读） |
| `status` | character varying | 运单主状态：DRAFT 草稿 / CREATED 已创建 / RATED 已询价 / BOOKING 订舱处理中 / BOOKED 已订舱 / TENDERED 已抛单 / ACCEPTED 已接单 / REJECTED 已拒单 / SHIPPED 已发运 / PICKUP_SCHEDULED 已预约提货 / PICKED_UP 已提货 / IN_TRANSIT 在途 / ARRIVED 已到港（到达目的港或机场，尚未送达） / OUT_FOR_DELIVERY 派送中 / DELIVERED 已送达 / CLOSED 已关闭 / CANCELING 取消中 / CANCELLED 已取消 / VOID 已作废 / ON_HOLD 挂起 / EXCEPTION 异常中 / OSD_REPORTED 已报 OSD / FORCE_CLOSED 强制关闭 |
| `booking_status` | character varying | 订舱子状态：空 未询价 / QUOTED 已有报价 / BOOKED 已有面单（购买或手动上传，来源见 label_source） / VOIDED 面单已作废（作废后可重新询价或上传） |
| `tender_status` | character varying | 承运商抛单子流程状态：TENDERED 已抛单 / ACCEPTED 已接受 / REJECTED 已拒绝 |
| `exception_status` | character varying | 异常摘要状态：NONE 无异常 / OPEN 有未关闭异常 / RESOLVED 已全部解决 |
| `primary_source_type` | character varying | 主要来源单据类型：OUTBOUND 出库单（从出库单建的、仓库按发货批次回报建的，单号见 primary_source_no）/ OUTBOUND_LOAD 装载单（零担、整车一车一张，primary_source_no 为装载号） |
| `primary_source_no` | character varying | 主要来源单据号，完整关联以 shipping_order_reference 为准 |
| `ship_method` | character varying | 运输方式：SP 快递小包 / LTL 零担 / TL 整车 / WILL_CALL 自提；上游回报未携带时为空 |
| `freight_term` | character varying | 运费条款，如 PREPAID、COLLECT、THIRD_PARTY |
| `carrier_scac` | character varying | 承运商 SCAC 代码 |
| `carrier_name` | character varying | 承运商名称 |
| `carrier_service_code` | character varying | 承运商服务代码 |
| `carrier_service_name` | character varying | 承运商服务名称 |
| `shipping_account_no` | character varying | 物流账号或承运商账号 |
| `tracking_no` | character varying | 主 tracking 号，摘要展示用 |
| `tracking_nos` | jsonb | 多 tracking 号 JSONB 数组，摘要展示用 |
| `bol_no` | character varying | BOL 编号 |
| `master_bol_no` | character varying | Master BOL 编号 |
| `pro_no` | character varying | PRO 编号，LTL 场景常用 |
| `load_no` | character varying | 装载编号，FTL 或 TL 场景常用 |
| `ship_from_address_id` | bigint | 发货地址快照或主数据关联 ID |
| `ship_to_address_id` | bigint | 收货地址快照或主数据关联 ID |
| `bill_to_address_id` | bigint | 账单地址快照或主数据关联 ID |
| `planned_ship_at` | timestamp without time zone | 计划发货时间（UTC） |
| `actual_ship_at` | timestamp without time zone | 实际发货时间（UTC） |
| `requested_pickup_start_at` | timestamp without time zone | 预约提货开始时间（UTC） |
| `requested_pickup_end_at` | timestamp without time zone | 预约提货结束时间（UTC） |
| `actual_pickup_at` | timestamp without time zone | 实际提货时间（UTC） |
| `planned_delivery_at` | timestamp without time zone | 计划送达时间（UTC） |
| `actual_delivery_at` | timestamp without time zone | 实际送达时间（UTC） |
| `mabd_start_at` | timestamp without time zone | 最早可到达时间（UTC） |
| `mabd_end_at` | timestamp without time zone | 最晚可到达时间（UTC） |
| `package_qty` | integer | 包裹数量摘要 |
| `pallet_qty` | integer | 托盘数量摘要 |
| `line_qty` | integer | 货品行数量摘要 |
| `total_weight` | numeric | 总重量 |
| `weight_uom` | character varying | 重量单位，如 LB、KG |
| `total_volume` | numeric | 总体积 |
| `volume_uom` | character varying | 体积单位，如 CUFT、CBM |
| `estimated_amount` | numeric | 预估运费金额 |
| `actual_amount` | numeric | 实际运费金额 |
| `currency` | character varying | 币种，如 USD、CNY |
| `source` | character varying | 创建来源：WMS 仓库发货回报建的 / MANUAL 手工建的（含从出库单建的） / PLUGIN 插件登记建的 |
| `source_version` | bigint | 来源版本号，用于外部推送乱序控制 |
| `ext` | jsonb | 主表级扩展字段，承接非标准化补充属性 |
| `idempotency_key` | character varying | 创建运单幂等键 |
| `remark` | character varying | 备注 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `location_id` | bigint | 发运仓库 location.id（逻辑外键，可空）。仓库回传建单时按仓库码解析写入；为空表示本单没有仓库轴，即不经仓库的纯运输单 |
| `oms_carrier_id` | bigint | 本单 OMS 主承运商 carrier.id（逻辑外键，可空）。两种来源：仓库回传建单时由承运商识别器按仓库报的名称、SCAC 认出写入（认不出自动建，分不清时留空不阻断入账）；OMS 侧建单时由建单方选定，作为对接承运商接口的下发输入。仓库原码仍在 carrier_name / carrier_scac，两者并存互不覆盖 |
| `oms_delivery_service_id` | bigint | 本单 OMS 配送服务档位 delivery_service.id（逻辑外键，可空）。仓库回传报文不携带这根轴，故仓库来源的单恒空；OMS 侧建单选定档位或询价定档后写入 |
| `installation_code` | character varying | 买面单用的物流连接（plugin_installation.installation_code，逻辑外键）；为空表示本单没有经 OMS 向承运商交易 |
| `shipping_account_id` | bigint | 买面单用的发货账户 shipping_account.id（逻辑外键），可空 |
| `shipping_service_id` | bigint | 买面单用的运输服务 shipping_service.id（逻辑外键），可空 |
| `external_shipment_id` | character varying | 上游运单标识（Shippo 的主交易 object_id、UPS 的 ShipmentIdentificationNumber），作废与追踪都靠它，可空 |
| `label_purchased_at` | timestamp without time zone | 面单生效时刻（UTC）：购买成功或手动上传完成的时刻，可空 |
| `label_refundable` | boolean | 这张面单能否经本平台退邮资：TRUE 能 / FALSE 不能，作废时只标记、邮资要商户自行向承运商申请 / 空 未知（视作能） |
| `last_tracked_at` | timestamp without time zone | 最近一次收到插件轨迹信息的时刻（UTC），插件上报或页面「立即更新」拉取都会刷新；为空表示一次都没收到过 |
| `label_source` | character varying | 当前面单（作废后为最近一张）的来源：PURCHASED 经物流连接购买 / UPLOADED 商户手动上传 / CHANNEL 经 OMS 在销售渠道买到 / PLUGIN 面单在插件或仓库侧开出、由插件登记带来；从未有过面单为空 |
| `label_push_status` | character varying | 面单推送到仓库的状态：空 无需推送（没有面单、运单不来自出库单，或面单已从仓库撤下） / PENDING 待推送（排队中，或等出库单下发到仓库） / PUSHED 已推送到仓库 / FAILED 推送失败（原因见 label_push_error，可重推） / NOT_SUPPORTED 出库仓库不支持接收面单，或面单没有运单号 |
| `label_push_error` | character varying | 最近一次推送失败的原因（受控消息引用，按读取者语言翻译），推送成功后清空 |
| `label_pushed_at` | timestamp without time zone | 面单最近一次成功推送到仓库的时刻（UTC），撤下后清空 |
| `label_push_snapshot` | jsonb | 已推送到仓库的面单：installationCode 仓库插件安装实例编码 / externalOrderNo 仓库出库单号 / locationExternalCode 发货仓外部编码 / documents 仓库侧文档（trackingNo 运单号、fileId 面单文件 ID、documentId 仓库文档 ID）；作废或换仓库单号时据此撤下，撤下后清空 |
| `merged_from_outbound_no` | character varying | 出库单合并前挂的原出库单号：原单并入合并主单时运单改挂到主单（primary_source_no 改为主单号），这里记下原单，拆开合并时据此挂回；没随合并改挂过为空。例：OB-20261018-00003 |
| `load_id` | bigint | 所属装载单 ID（outbound_load.id）：零担、整车一车一张的运单有值，所含发货批次见 shipping_order_shipment；其余运单为空 |
| `registrant_installation_code` | character varying | 登记这张运单的插件安装实例编码（plugin_installation.installation_code，逻辑外键）；不是插件登记的为空。一张运单只认一个登记插件；插件重装、旧实例被新实例认领时随之改挂到新实例（新实例已登记过同一外部运单标识的那张跳过）。例：inst_itemwms_a1b2 |
| `registrant_shipment_id` | character varying | 登记插件给的外部运单标识，在该插件实例内唯一，重复登记据此原地更新；与 registrant_installation_code 同时有值。例：SP-102938 |
| `tracking_status` | character varying | 跟踪状态，由插件上报：空 插件还没报过 / TRACKING 跟踪中 / STOPPED 已停止（原因见 tracking_stop_reason） |
| `tracking_stop_reason` | character varying | 停止跟踪的原因，跟踪状态为 STOPPED 时有值：DELIVERED 送达 / RETURNED 退回发货方 / CANCELLED 取消 / LOST 丢失 / NO_INFO_TIMEOUT 一直查不到轨迹而超时 / NO_PROGRESS_TIMEOUT 轨迹长时间没有进展而超时 |
| `tracking_blocker` | character varying | 插件查不了轨迹的原因，只在跟踪状态为 TRACKING 时有值：空 没有受阻 / AUTH_FAILED 授权失效 / QUOTA_EXCEEDED 额度不足 / UNSUPPORTED 服务方不支持 / PROVIDER_ERROR 服务方故障 |
| `tracking_observed_at` | timestamp without time zone | 当前跟踪概况是插件在什么时刻查到的（UTC）；乱序上报时比这个时刻旧的概况不覆盖 |
| `owner_installation_code` | character varying | 归属插件：负责跟踪这张运单轨迹的插件安装实例编码（plugin_installation.installation_code，逻辑外键），按面单来源写入：仓库开的面单为上报发货的仓库插件实例 / OMS 经物流连接买的为该物流连接实例 / 渠道面单为渠道插件实例 / 插件登记的为登记插件（OMS 买的、渠道的面单除外） / 手动上传的面单为空，不自动跟踪。面单作废不清空；插件重装、旧实例被新实例认领时改挂到新实例。存量为空的仓库回报运单，读取时按发货仓库所属插件兜底。例：inst_itemwms_a1b2 |
| `transport_mode` | character varying | 主运输方式：OCEAN 海运 / AIR 空运 / ROAD 陆运 / RAIL 铁路 / COURIER 快递 / MULTIMODAL 多式联运；未知为空。例：OCEAN |
| `load_type` | character varying | 装载方式：FCL 整箱 / LCL 拼箱 / FTL 整车 / LTL 零担 / LOOSE 散货 / BULK 散装 / OTHER 其他；未知为空。例：FCL |
| `incoterm` | character varying | 贸易术语，ICC Incoterms 2020 代码：EXW / FCA / FOB / CIF / DAP / DDP 等。例：FOB |
| `goods_description` | character varying | 货物描述，来源原文。例：MAILBOX |
| `vessel_name` | character varying | 干线船名；每段运输的船名见运输段。空运为空。例：WAN HAI A10 |
| `voyage_no` | character varying | 干线航次；空运放航班号。例：E013 |
| `vessel_imo` | character varying | 干线船舶 IMO 编号。例：9555125 |
| `package_type` | character varying | 件数（package_qty）的包装类型：CARTON 纸箱 / BOX 盒 / CASE 木箱 / CRATE 板条箱 / PALLET 托盘 / BAG 袋 / DRUM 桶 / ROLL 卷 / BUNDLE 捆 / PIECE 件 / PACKAGE 包 / ENVELOPE 信封 / OTHER 其他；未知为空。例：CARTON |
| `chargeable_weight` | numeric | 计费重，运费按它计：空运、快递、陆运取实重和体积重中较大的；海运是计费吨（立方米和公吨取大）。单位见 chargeable_weight_uom。例：2754.833 |
| `chargeable_weight_uom` | character varying | 计费重的单位：KG / LB 为重量，W/M 为海运计费吨。例：KG |
| `latest_milestone_code` | character varying | 最新已发生的里程碑：有实际时间的里程碑里实际时间最晚的那一个的标准代码，取值同 shipping_order_milestone.milestone_code。例：DEPARTED |
| `latest_milestone_at` | timestamp without time zone | 最新已发生的里程碑的实际时间，UTC |
| `last_location_name` | character varying | 货物最后已知位置的名称，来源原文：最近一个事件发生的地点，不是船的实时位置。例：Busan |
| `last_location_at` | timestamp without time zone | 货物到达最后已知位置的时间，UTC |
| `last_location_latitude` | numeric | 最后已知位置的纬度。例：35.133333 |
| `last_location_longitude` | numeric | 最后已知位置的经度。例：129.050000 |

## shipping_order_line

运单货品行表

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_no` | character varying | OMS 内部统一运单业务单据主号 |
| `package_no` | character varying | 所属包裹号，可为空 |
| `pallet_no` | character varying | 行所在托盘号；一行分拆到多个托盘时逗号连接（如 PLT-1,PLT-2） |
| `order_type` | character varying | 来源订单类型：SALES_ORDER 销售订单 / DELIVERY_ORDER 交付单 / PURCHASE_ORDER 采购单 / RETURN_ORDER 退货单 / TRANSFER_ORDER 调拨单 / MANUAL 手工单据 |
| `source_order_no` | character varying | 来源订单号 |
| `order_line_no` | character varying | 来源订单行号 |
| `reference_no` | character varying | 外部参考行号或平台行号 |
| `po_line_no` | character varying | PO 行号 |
| `item_sku` | character varying | 商品 SKU。进口运单的货物明细取来源的商品编码，来源只有品名时为空。例：196752285731 |
| `item_name` | character varying | 商品名称 |
| `item_barcode` | character varying | 商品条码 |
| `uom_code` | character varying | 物流单行计量单位编码（Code，权威） |
| `ordered_qty` | numeric | 订单数量 |
| `shipped_qty` | numeric | 实际发货数量 |
| `damaged_qty` | numeric | 破损数量 |
| `shortage_qty` | numeric | 短少数量 |
| `lot_no` | character varying | 批次号 |
| `sn` | character varying | 序列号，多个可按业务约定存储 |
| `weight` | numeric | 该行商品重量 |
| `weight_uom` | character varying | 重量单位，如 LB、KG |
| `price` | numeric | 商品单价 |
| `currency` | character varying | 币种 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `equipment_no` | character varying | 货品装在哪件运输设备里，取规范化设备号，与 shipping_order_equipment.normalized_equipment_no 对应；不知道为空。例：WHSU8555505 |

## shipping_order_address_snapshot

运单地址快照表

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_no` | character varying | OMS 内部统一运单号 |
| `address_type` | character varying | 地址类型：SHIP_FROM 发货 / SHIP_TO 收货 / BILL_TO 账单 / RETURN 退货，这四种是单头地址，每种一条；站点地址一站一条、类型同站点类型（PICKUP 提货 / DELIVERY 派送，以及 PLACE_OF_RECEIPT 收货地等国际运输站点），由 shipping_order_stop.address_snapshot_id 引用；SHIPPER 发货人 / CONSIGNEE 收货人 / NOTIFY_PARTY 通知方 / CARRIER 承运人 / FORWARDER 货代 / ORIGIN_AGENT 起运港代理 / DESTINATION_AGENT 目的港代理 / CUSTOMS_BROKER 报关行是国际运输的参与方，同一角色可以有多个（如拼柜运单有多个发货人） |
| `address_id` | bigint | 地址主数据 ID，可为空 |
| `company_name` | character varying | 公司名称 |
| `contact_name` | character varying | 联系人姓名 |
| `phone` | character varying | 联系电话 |
| `email` | character varying | 联系邮箱 |
| `country` | character varying | 国家 |
| `state` | character varying | 州或省 |
| `city` | character varying | 城市 |
| `district` | character varying | 区县 |
| `postal_code` | character varying | 邮编 |
| `address1` | character varying | 地址行 1 |
| `address2` | character varying | 地址行 2 |
| `latitude` | character varying | 纬度 |
| `longitude` | character varying | 经度 |
| `raw_address` | jsonb | 原始地址 JSONB 快照 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `residential` | boolean | 是否住宅地址：true 住宅 / false 商业 / NULL 未声明。从出库单建运单时取出库单的 ship_to_home， 手工建单或改地址时由商户在收货地址上选。询价与买面单时随地址交给承运商插件， NULL 由插件按该承运商连接配置的默认值处理。只对收货地址有意义，其余地址类型恒为 NULL。例：true |
| `party_code` | character varying | 参与方在来源系统里的组织编码（如货代系统的组织代码、承运人 SCAC）。例：ADOORNMDW |
| `buyer_data_purged_at` | timestamp without time zone | 随销售订单按渠道要求清除联系人与街道信息的时刻（UTC）；NULL 未清除。多张订单共用的收货地址要等全部订单都清除后才清 |

## shipping_order_leg

运单运输分段表

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_no` | character varying | OMS 内部统一运单号 |
| `leg_no` | character varying | 运输分段编号，同一运单下唯一 |
| `sequence` | integer | 分段顺序，从小到大执行 |
| `leg_type` | character varying | 运输分段类型：FIRST_MILE 首段 / MIDDLE_MILE 中段 / LAST_MILE 末端 / LINEHAUL 干线 / DRAYAGE 短驳 / PRE_CARRIAGE 前程 / MAIN_CARRIAGE 主运输 / ON_CARRIAGE 后程（后三种是国际运输的分段） |
| `from_stop_no` | character varying | 起始站点编号 |
| `to_stop_no` | character varying | 目的站点编号 |
| `leg_status` | character varying | 分段状态：CREATED 已创建 / PLANNED 已规划 / TENDERED 已抛单 / ACCEPTED 已接单 / IN_TRANSIT 在途 / ARRIVED 已到达 / COMPLETED 已完成 / CANCELLED 已取消 |
| `carrier_scac` | character varying | 该分段承运商 SCAC |
| `carrier_name` | character varying | 该分段承运商名称 |
| `carrier_service_code` | character varying | 该分段承运商服务代码 |
| `carrier_service_name` | character varying | 该分段承运商服务名称 |
| `tracking_no` | character varying | 分段 tracking 号 |
| `pro_no` | character varying | 分段 PRO 编号 |
| `bol_no` | character varying | 分段 BOL 编号 |
| `load_no` | character varying | 分段装载编号 |
| `planned_departure_at` | timestamp without time zone | 计划出发时间（UTC） |
| `actual_departure_at` | timestamp without time zone | 实际出发时间（UTC） |
| `planned_arrival_at` | timestamp without time zone | 计划到达时间（UTC） |
| `actual_arrival_at` | timestamp without time zone | 实际到达时间（UTC） |
| `distance` | numeric | 分段距离 |
| `distance_uom` | character varying | 距离单位，如 MI、KM |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `oms_carrier_id` | bigint | 该运输分段的实际承运商 carrier.id（逻辑外键，可空）。多段运输里提货 / 干线 / 派送常分属不同承运商，本列是本段承运的那一家，不是单头主承运商的副本，也不参与单头取值 |
| `oms_delivery_service_id` | bigint | 该运输分段的 OMS 配送服务档位 delivery_service.id（逻辑外键，可空），口径与单头同列一致，按分段各自取值 |
| `transport_mode` | character varying | 本段运输方式，取值同 shipping_order.transport_mode。例：OCEAN |
| `vessel_name` | character varying | 本段船名；空运为空。例：WAN HAI A10 |
| `voyage_no` | character varying | 本段航次；空运放航班号。例：E013 |
| `vessel_imo` | character varying | 本段船舶 IMO 编号。例：9555125 |
| `estimated_departure_at` | timestamp without time zone | 预计出发时间（最新预测，区别于原计划），UTC |
| `estimated_arrival_at` | timestamp without time zone | 预计到达时间（最新预测，区别于原计划），UTC |

## shipping_order_package

运单包裹表

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_no` | character varying | OMS 内部统一运单号 |
| `package_no` | character varying | OMS 包裹号，同一运单下唯一 |
| `parent_package_no` | character varying | 父包裹号，支持合箱或嵌套包装 |
| `pallet_no` | character varying | 所属托盘号，表示该包裹装在哪个托盘上 |
| `sequence` | integer | 包裹序号 |
| `package_type` | character varying | 包裹类型：CARTON 纸箱 / PACKAGE 包裹 / ENVELOPE 信封 / BAG 袋装 / CASE 箱体 / OTHER 其他 |
| `package_status` | character varying | 单件状态，由插件上报，取值与轨迹状态词表相同：PRE_TRANSIT 已出面单未揽收 / IN_TRANSIT 在途 / OUT_FOR_DELIVERY 派送中 / DELIVERED 已送达 / EXCEPTION 投递受阻 / RETURNED 退回 / LOST 丢失 / CANCELLED 取消 / UNKNOWN 认不出；空 插件还没报过 |
| `tracking_no` | character varying | 包裹级 tracking 号，小包场景常用 |
| `external_id` | character varying | 外部系统包裹主键 |
| `external_code` | character varying | 外部系统包裹编码或包裹号 |
| `length` | numeric | 包裹长度 |
| `width` | numeric | 包裹宽度 |
| `height` | numeric | 包裹高度 |
| `dimension_uom` | character varying | 尺寸单位，如 IN、CM |
| `weight` | numeric | 包裹重量 |
| `weight_uom` | character varying | 重量单位，如 LB、KG |
| `volume` | numeric | 包裹体积 |
| `volume_uom` | character varying | 体积单位，如 CUFT、CBM |
| `freight_class` | numeric | 货物等级，LTL 场景使用 |
| `linear_value` | numeric | 线性尺寸值，LTL 计费或限制使用 |
| `label_url` | character varying | 上游给的面单链接原文，只做留痕；链接可能带签名会过期，展示与打印一律走 label_file_id |
| `label_format` | character varying | 面单格式：PDF_4X6 热敏 4×6 / PDF_4X8 热敏 4×8 / PDF 信纸 / PNG / ZPL |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `label_file_id` | bigint | 面单文件 oms_file.id（逻辑外键），页面按它走 /app-api/v1/files/{id}/download 下载；可空 |
| `package_status_at` | timestamp without time zone | 单件状态是插件在什么时刻查到的（UTC）；乱序上报时比这个时刻旧的状态不覆盖 |

## shipping_order_pallet

运单托盘表

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_no` | character varying | OMS 内部统一运单号 |
| `pallet_no` | character varying | OMS 托盘号，同一运单下唯一 |
| `parent_pallet_no` | character varying | 父托盘号，支持托盘组合或层级关系 |
| `sequence` | integer | 托盘序号 |
| `pallet_status` | character varying | 托盘状态：CREATED 已创建 / STACKED 已码托 / READY_TO_PICKUP 待提货 / SHIPPED 已发运 / DELIVERED 已送达 / LOST 已丢失 / DAMAGED 已破损 / CANCELLED 已取消 |
| `pro_no` | character varying | PRO 编号，LTL 场景常用 |
| `tracking_no` | character varying | 托盘级 tracking 号或 PRO tracking |
| `external_id` | character varying | 外部系统托盘主键 |
| `external_code` | character varying | 外部系统托盘编码或托盘号 |
| `package_qty` | integer | 托盘内包裹数量 |
| `length` | numeric | 托盘长度 |
| `width` | numeric | 托盘宽度 |
| `height` | numeric | 托盘高度 |
| `dimension_uom` | character varying | 尺寸单位，如 IN、CM |
| `weight` | numeric | 托盘重量 |
| `weight_uom` | character varying | 重量单位，如 LB、KG |
| `volume` | numeric | 托盘体积 |
| `volume_uom` | character varying | 体积单位，如 CUFT、CBM |
| `freight_class` | numeric | 货物等级，LTL 计费用 |
| `linear_value` | numeric | 线性尺寸值 |
| `label_url` | character varying | 托盘标签文件地址 |
| `label_format` | character varying | 标签格式，如 PDF、ZPL、PNG |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## shipping_order_rate

运单询价结果：一轮询价的每条报价一行；购买依据与事后留痕，每轮都留，页面只显示最新一轮

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_no` | character varying | OMS 运单号 shipping_order.order_no |
| `quote_round` | integer | 询价轮次，同一运单从 1 起递增；重新询价开新一轮，旧轮保留 |
| `installation_code` | character varying | 报价来自哪条物流连接 plugin_installation.installation_code |
| `shipping_account_id` | bigint | 报价用的发货账户 shipping_account.id |
| `shipping_service_id` | bigint | 报价用的运输服务 shipping_service.id |
| `carrier_id` | bigint | 归一后的 OMS 承运商 carrier.id，取自运输服务；可空 |
| `delivery_service_id` | bigint | 归一后的 OMS 运输档位 delivery_service.id，取运输服务询价当时的有效档位；没归档位为空 |
| `external_account_id` | character varying | 发货账户的外部标识，购买时原样交给插件 |
| `external_service_id` | character varying | 运输服务的外部标识，购买时原样交给插件 |
| `account_name` | character varying | 询价当时的账户展示名快照（商户别名优先），账户后来改名不影响历史报价的可读性 |
| `service_name` | character varying | 询价当时的运输服务名称快照 |
| `amount` | numeric | 商户要付的金额，按承运商原币种原样记录，不换算 |
| `currency` | character varying | 币种，ISO 三位字母 |
| `estimated_days` | integer | 预计天数，可空 |
| `duration_terms` | character varying | 上游的时效说明原文，可空 |
| `rate_token` | character varying | 插件交出的不透明报价凭据，购买时原样带回；OMS 不解析 |
| `expires_at` | timestamp without time zone | 凭据过期时刻，UTC；为空表示插件没给，按报价创建后 7 天算 |
| `raw_payload` | jsonb | 上游原始报价对象，只做留痕 |
| `selected` | boolean | 这条报价是否被买下：TRUE 已按它买面单 / FALSE 未选 |
| `invalidated_at` | timestamp without time zone | 报价失效时刻，UTC：运单地址或包裹改动、面单作废后置上，有值的报价不能再买、页面也不再显示；行本身保留作留痕 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `negotiated` | boolean | 这条报价是不是承运商给商户的协议价：true 协议价 / false 公开价 / 空表示上游没区分 |

## shipping_order_reference

运单业务引用表

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_no` | character varying | OMS 内部统一运单号 |
| `ref_type` | character varying | 关联单据类型：OUTBOUND 出库单（ref_no 为 OMS 出库单号） / WMS_SHIPMENT 仓库发货票（ref_no 为仓库发货票号） / CHANNEL_ORDER 渠道订单（ref_no 为渠道订单 ID，与渠道订单导入时的 externalOrderId 同值；读取时按它现查销售单，不回填）；以下是外部单证号，relation_type 为 REFERENCE：BOOKING_NO 订舱号 / FORWARDER_REF 货代业务号 / CUSTOMER_REF 客户参考号 / PO_NO 采购单号 / INVOICE_NO 发票号 / CUSTOMS_ENTRY_NO 报关单号 / IN_BOND_NO 保税转运号（美国海关 IT 号） / AMS_NO AMS 舱单号 / CARRIER_REF 承运人参考号（如铁路参考号） |
| `ref_no` | character varying | 关联单据号 |
| `ref_line_no` | character varying | 关联单据行号，可为空 |
| `relation_type` | character varying | 关联关系类型：SOURCE 来源 / FULFILLMENT 履约 / DISPATCH 分配 / RETURN 退货 / TRANSFER 转仓 / REFERENCE 参考 |
| `channel_no` | character varying | 销售渠道 id（sales_channel.id）：渠道订单关联时，登记插件认得出渠道才有值；其余关联为空 |
| `reference_no` | character varying | 外部参考号，如平台订单号 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## shipping_order_shipment

运单所含的发货批次：小包运单一张一个批次，零担 / 整车运单一车多个批次，每个批次记所在站点

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_no` | character varying | 运单号（shipping_order.order_no） |
| `outbound_order_id` | bigint | 发货批次所属出库单 ID（outbound_order.id）；合并发货的是合并主单 |
| `outbound_order_no` | character varying | 出库单号快照，例 OB-20261023-00007 |
| `external_shipment_id` | character varying | 仓库发货票号（outbound_shipment.external_shipment_id），例 DN-145-1；仓库重述同一票时批次会作废重记，按它认同一个批次 |
| `outbound_shipment_id` | bigint | 当前有效的发货批次 ID（outbound_shipment.id），仓库重述后换成重记的那一行 |
| `stop_no` | character varying | 所在站点编号（shipping_order_stop.stop_no），按出库单收货地址归站；小包运单为空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## shipping_order_stop

运单站点表

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_no` | character varying | OMS 内部统一运单号 |
| `stop_no` | character varying | 站点编号，同一运单下唯一 |
| `stop_type` | character varying | 站点类型：PICKUP 提货 / DELIVERY 派送 / TRANSFER 中转 / TERMINAL 站点 / CROSS_DOCK 交叉转运 / RETURN 退回 / PLACE_OF_RECEIPT 收货地 / PORT_OF_LOADING 装货港 / TRANSSHIPMENT_PORT 中转港 / PORT_OF_DISCHARGE 卸货港 / PLACE_OF_DELIVERY 交货地（后五种是国际运输的站点，港口含机场） |
| `sequence` | integer | 站点顺序，从小到大执行；仓库回报建的整车运单仓库不给派送顺序，按批次首次到达的先后编号，不代表派送顺序 |
| `stop_status` | character varying | 站点状态：PLANNED 已规划 / SCHEDULED 已预约 / ARRIVED 已到达 / LOADING 装货中 / UNLOADING 卸货中 / DEPARTED 已离开 / SKIPPED 已跳过 / CANCELLED 已取消 |
| `address_snapshot_id` | bigint | 站点地址快照 ID（shipping_order_address_snapshot.id，地址类型 PICKUP / DELIVERY） |
| `address_id` | bigint | 地址主数据 ID |
| `contact_name` | character varying | 站点联系人 |
| `contact_phone` | character varying | 站点联系电话 |
| `contact_email` | character varying | 站点联系邮箱 |
| `appointment_start_at` | timestamp without time zone | 预约窗口开始时间（UTC） |
| `appointment_end_at` | timestamp without time zone | 预约窗口结束时间（UTC） |
| `planned_arrival_at` | timestamp without time zone | 计划到达时间（UTC） |
| `actual_arrival_at` | timestamp without time zone | 实际到达时间（UTC） |
| `planned_departure_at` | timestamp without time zone | 计划离开时间（UTC） |
| `actual_departure_at` | timestamp without time zone | 实际离开时间（UTC） |
| `note` | character varying | 站点备注 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `location_code` | character varying | 地点代码，UN/LOCODE。例：USSAV |
| `location_name` | character varying | 地点名称，来源原文。例：Savannah |
| `estimated_arrival_at` | timestamp without time zone | 预计到达时间（最新预测，区别于原计划），UTC |
| `estimated_departure_at` | timestamp without time zone | 预计离开时间（最新预测，区别于原计划），UTC |
| `latitude` | numeric | 站点纬度。例：32.080610 |
| `longitude` | numeric | 站点经度。例：-81.090100 |

## shipping_order_tracking_event

运单轨迹事件表

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_no` | character varying | OMS 内部统一运单号 |
| `tracking_no` | character varying | tracking 号 |
| `package_no` | character varying | 关联包裹号，可为空 |
| `pallet_no` | character varying | 关联托盘号，可为空 |
| `leg_no` | character varying | 关联运输分段号，可为空 |
| `stop_no` | character varying | 关联站点号，可为空 |
| `event_code` | character varying | 外部或标准化轨迹事件编码 |
| `event_name` | character varying | 轨迹事件名称 |
| `event_status` | character varying | 标准化轨迹状态：插件上报的事件取轨迹词表 PRE_TRANSIT 已出面单未揽收 / IN_TRANSIT 在途 / OUT_FOR_DELIVERY 派送中 / DELIVERED 已送达 / EXCEPTION 投递受阻 / RETURNED 退回 / LOST 丢失 / CANCELLED 取消 / UNKNOWN 认不出；状态变更、面单与跟踪操作的留痕记当时的运单主状态 CREATED / SHIPPED / IN_TRANSIT / DELIVERED / EXCEPTION / CANCELLED / CLOSED / FORCE_CLOSED |
| `event_at` | timestamp without time zone | 轨迹事件发生时间，口径看 event_time_precision：精确时刻与收到时刻为 UTC，只有当地时间的存事发地墙钟，只到日期的为当日零点 |
| `timezone` | character varying | 事件发生地时区，插件原样透传，仅作留痕，目前各插件均不传；event_at 已是 UTC，换算与显示都不读本列 |
| `location` | character varying | 事件发生地点描述 |
| `city` | character varying | 城市 |
| `state` | character varying | 州或省 |
| `country` | character varying | 国家 |
| `postal_code` | character varying | 邮编 |
| `source` | character varying | 轨迹来源：PLUGIN 插件上报或拉回的事件，以及插件登记带来的状态变更 / DERIVED OMS 按轨迹补齐的中间状态 / MANUAL 页面上的操作、面单留痕与仓库发货回报的状态变更 |
| `source_event_id` | character varying | 来源系统事件 ID |
| `idempotency_key` | character varying | 轨迹事件幂等键 |
| `raw_payload` | jsonb | 外部轨迹原始报文 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `event_time_precision` | character varying | 事件时间的精度：EXACT 精确时刻，event_at 为 UTC / LOCAL 只有事发地当地时间、没有时区，event_at 存的是当地墙钟 / DATE 只到日期，event_at 为当日零点 / NONE 插件没给时间，event_at 为 OMS 收到的时刻（UTC）；空 按 EXACT 理解（历史数据） |

## shipping_order_attachment

运单签收附件：插件上传的签收照片、签名与回单，文件存在受控文件存储、按商户隔离

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_no` | character varying | 所属运单号（shipping_order.order_no） |
| `package_no` | character varying | 所属包裹号（shipping_order_package.package_no）；整票的附件为空 |
| `attachment_type` | character varying | 附件类型：POD_PHOTO 签收照片 / SIGNATURE 签名 / DOCUMENT 回单或其他签收文件 |
| `file_id` | bigint | 文件 ID（oms_file.id），页面按它走文件下载接口；单个不超过 10MB |
| `file_name` | character varying | 插件给的文件名，例：pod-1Z999AA10123456784.jpg |
| `content_type` | character varying | 文件类型（MIME），例：image/jpeg / application/pdf |
| `file_size` | bigint | 文件大小，单位字节 |
| `installation_code` | character varying | 上传这份附件的插件安装实例编码（plugin_installation.installation_code，逻辑外键） |
| `external_id` | character varying | 插件侧的附件标识，同一插件实例内唯一，用于去重 |
| `captured_at` | timestamp without time zone | 签收照片拍摄或签名采集的时刻（UTC）；插件没给为空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## shipping_order_equipment

运单运输设备表：一行一件运输设备（集装箱、拖车、航空集装器）。设备上的进港、装船、出港等事件记在里程碑表，按设备号关联。来源整票同步时整组替换

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键，雪花 ID |
| `order_no` | character varying | OMS 内部统一运单号 |
| `sequence` | integer | 设备在这票运单里的顺序，从 1 开始 |
| `equipment_type` | character varying | 设备类型：CONTAINER 集装箱 / TRAILER 拖车 / ULD 航空集装器 / OTHER 其他。例：CONTAINER |
| `equipment_no` | character varying | 设备号，来源原值：集装箱为柜号，拖车为车牌或拖车号，ULD 为集装器编号。例：WHSU8555505 |
| `normalized_equipment_no` | character varying | 规范化设备号：去掉空格和符号、转大写，按设备号查找时用它。例：WHSU8555505 |
| `iso_size_type` | character varying | 集装箱尺寸类型，ISO 6346 代码（22G1 = 20 英尺普柜、42G1 = 40 英尺普柜、45G1 = 40 英尺高柜、45R1 = 40 英尺高冷柜等）；非集装箱或认不出为空。例：45G1 |
| `source_type_code` | character varying | 来源系统的设备类型原始代码，只存不用，用于核对翻译。例：40HC |
| `seals` | jsonb | 铅封列表，JSON 数组，每项 {number 铅封号, source 施封方：CARRIER 承运人 / SHIPPER 发货人 / CUSTOMS 海关 / OTHER}。例：[{"number":"WHLW847513","source":"CARRIER"}] |
| `cargo_gross_weight_kg` | numeric | 设备内货物毛重，千克 |
| `tare_weight_kg` | numeric | 设备皮重，千克 |
| `cargo_volume_cbm` | numeric | 设备内货物体积，立方米 |
| `package_count` | integer | 设备内货物件数 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## shipping_order_milestone

运单里程碑表：国际运输的关键节点，一行一个里程碑，带计划、预计、实际三个时间；带设备号的是设备级里程碑。来源整票同步时整组替换

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键，雪花 ID |
| `order_no` | character varying | OMS 内部统一运单号 |
| `sequence` | integer | 里程碑顺序，按来源给的顺序 |
| `milestone_code` | character varying | 里程碑标准代码：BOOKING_CONFIRMED 订舱确认 / EXPORT_DOCS_RECEIVED 出口单证齐 / IMPORT_DOCS_RECEIVED 进口单证齐 / CARGO_RECEIVED 货物收妥 / GATE_IN 进港 / LOADED 装船（装机） / DEPARTED 离港 / TRANSSHIPMENT_ARRIVED 中转到港 / TRANSSHIPMENT_DEPARTED 中转离港 / ARRIVED 到港 / DISCHARGED 卸船 / CUSTOMS_RELEASED 清关放行 / AVAILABLE_FOR_PICKUP 可提货 / GATE_OUT 出港 / DELIVERED 送达 / EMPTY_RETURNED 还空箱 / OTHER 其他（看 name）。例：DEPARTED |
| `source_code` | character varying | 来源系统的里程碑原始代码，只存不用，用于核对翻译。例：DEP |
| `name` | character varying | 来源系统给的里程碑名称原文。例：Departure from First Load Port |
| `equipment_no` | character varying | 设备级里程碑对应的设备号，与运输设备表的 equipment_no 一致；整票级为空 |
| `location_code` | character varying | 发生地点，UN/LOCODE。例：VNCMT |
| `location_name` | character varying | 发生地点名称，来源原文 |
| `planned_at` | timestamp without time zone | 计划时间（原计划），UTC |
| `estimated_at` | timestamp without time zone | 预计时间（最新预测），UTC |
| `actual_at` | timestamp without time zone | 实际时间，UTC；为空表示还没发生 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## shipping_account

物流发货账户：插件连接同步出来的承运商账户，商户用它决定运费记在哪个账号上

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `installation_code` | character varying | 来源连接 plugin_installation.installation_code（逻辑外键），账户身份的一半，同步建立后不可改 |
| `external_account_id` | character varying | 插件提供的稳定账户标识，同一连接内唯一，例如 Shippo 的 object_id；账户身份的另一半，不可改 |
| `carrier_id` | bigint | 归一后的 OMS 承运商 carrier.id（逻辑外键），由插件报承运商编码、OMS 按编码解析得到 |
| `external_name` | character varying | 外部账户名称，插件同步维护；Shippo 这类不提供账户名的来源由插件自行拼出可读名称 |
| `account_no` | character varying | 可展示的承运商账号，仅供人识别不作身份判定，可空；Shippo 返回的账号是脱敏值，此列会是空或掩码 |
| `source_status` | character varying | 外部账户状态：AVAILABLE 外部可用 / UNAVAILABLE 外部已停用或已删除；同步维护，外部删除时置为 UNAVAILABLE 并保留本行 |
| `last_synced_at` | timestamp without time zone | 最近一次成功同步到本行的时刻，UTC |
| `alias` | character varying | 商户自定义别名，可空；展示时优先用别名，没有才回落到外部名称 |
| `enabled` | boolean | 商户是否启用本账户：TRUE 启用（新同步进来默认启用）/ FALSE 停用；停用后该账户下所有服务都不可用，但各服务自己的开关保持原样 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `label_formats` | jsonb | 这个账户出得了的面单格式清单，字符串数组，取值 PDF_4X6 四寸六寸面单 / PDF 整页 / PNG 图片 / ZPL 热敏指令；插件同步维护，空表示插件没报、买面单时不做格式过滤 |

## shipping_account_service

发货账户与运输服务的可用关系：记录某账户能不能用某项服务，以及商户要不要用

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `shipping_account_id` | bigint | 所属发货账户 shipping_account.id（逻辑外键） |
| `shipping_service_id` | bigint | 引用的运输服务 shipping_service.id（逻辑外键），该服务在连接内共享 |
| `source_status` | character varying | 外部是否允许该账户使用该服务：AVAILABLE 允许 / UNAVAILABLE 不再允许；同步维护。同一项服务可能对账户 A 开放、对账户 B 不开放，所以状态放在关系上而不是服务上 |
| `last_synced_at` | timestamp without time zone | 最近一次成功同步到本行的时刻，UTC |
| `enabled` | boolean | 商户是否启用该账户下的这项服务：TRUE 启用（新同步进来默认启用）/ FALSE 停用；与账户总开关相互独立，关掉账户不会改写本列 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## shipping_service

物流运输服务目录：一条连接内共享的外部运输服务定义及其到 OMS 运输档位的归一映射

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `installation_code` | character varying | 来源连接 plugin_installation.installation_code（逻辑外键），服务身份的一半 |
| `external_id` | character varying | 插件提供的稳定服务标识，同一连接内唯一；上游服务码仅在承运商内唯一时由插件拼成连接内唯一值 |
| `carrier_id` | bigint | 归一后的 OMS 承运商 carrier.id（逻辑外键） |
| `external_code` | character varying | 外部服务码，例如 UPS 的 03 陆运、Shippo 的 ups_ground；展示与排查用，不作身份判定 |
| `external_name` | character varying | 外部服务名称，插件同步维护，例如 UPS Ground |
| `transport_mode` | character varying | 运输方式：AIR 空运 / GROUND 陆运 / UNKNOWN 未知；由插件归一，确认不了就是 UNKNOWN。运输方式与服务时效是两回事，两日达不能推断为空运 |
| `source_status` | character varying | 外部服务状态：AVAILABLE 外部可用 / UNAVAILABLE 外部已下架；同步维护。本状态只表示外部公布了这项服务，不表示对所有地址和包裹都能用 |
| `plugin_delivery_service_id` | bigint | 插件给出的默认 OMS 运输档位 delivery_service.id（逻辑外键），可空表示插件没有合适的档位可归；同步维护 |
| `last_synced_at` | timestamp without time zone | 最近一次成功同步到本行的时刻，UTC |
| `mapping_source` | character varying | 当前采用哪份档位映射：PLUGIN 用插件给的默认档位 / MERCHANT 用商户自己指定的档位；同步不改本列 |
| `override_delivery_service_id` | bigint | 商户指定的 OMS 运输档位 delivery_service.id（逻辑外键），可空。与 mapping_source 配合区分两种情况：MERCHANT 且本列为空表示商户主动清空了映射，后续同步不会再自动补回 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
