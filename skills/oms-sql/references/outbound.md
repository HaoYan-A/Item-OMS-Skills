# 出库表结构参考

> 由 scripts/gen-ai-sql-skill.sh 从 information_schema 生成，勿手改。

字段说明含枚举取值。租户/商户/审计操作人/乐观锁版本列已隐去（tenant_id、merchant_id 系统自动注入，不要写进 SQL）。

## outbound_order

出库单主表，承载实际下发给仓库执行的单据，由履约单分仓后生成

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `order_no` | character varying | 出库单号，格式 OB-YYYYMMDD-NNNNN，同商户同日递增 |
| `type` | character varying | 出库类型：SALES 销售出库 / TRANSFER 调拨出库 / PURCHASE_RETURN 采购退货出库 / OTHER 其他出库（手工建单、导入单，或仓库报来的类型规整不出合法代码）；仓库直建的单另有 TITLE_TRANSFER 所有权转移 / TRANSLOAD 转运 / DIRECT_SHIP_TO_FACILITY 直送仓库，以及自动值：仓库插件映射不到、原样上报的订单类型规整成的大写下划线代码（字母开头，最长 32 位，如 CROSS_DOCK）。仓库直建单只在建单时取插件换算的值，之后不随快照变；插件没报时记 SALES |
| `status` | character varying | 出库单状态：PENDING 待下发 / DISPATCHED 已下发受理 / PARTIALLY_SHIPPED 部分发货 / SHIPPED 已发货 / COMPLETED 已完成 / ON_HOLD 挂起（可恢复）/ CANCEL_REQUESTED 取消处理中 / CANCELLED 已取消 / CLOSED_SHORT 短装关闭 / MERGED 已合并（行已挪进合并主单的空壳原单）。仓库拒单、下发失败不占状态，记在 exception_flag 与 exception_type（REJECTED / FAILED），状态回到 PENDING。统计有效出库单时排除 CANCELLED 和 MERGED |
| `fulfillment_order_id` | bigint | 来源履约单 ID，关联 fulfillment_order.id |
| `fulfillment_order_no` | character varying | 来源履约单号（冗余方便查找） |
| `sales_order_id` | bigint | 关联销售订单 ID，可为空 |
| `sales_order_no` | character varying | 关联销售订单号（冗余方便查找） |
| `location_id` | bigint | 发货仓库 ID。新写入必须有值（ck_outbound_order_location_required 守卫）；为空仅存量遗留——历史上 facility 解析不到时曾降级建无仓单，该降级已移除 |
| `plugin_installation_id` | bigint | 处理出库的插件安装实例 ID |
| `external_code` | character varying | 外部系统（WMS）的出库单号，插件接单后回写 |
| `external_id` | character varying | 外部系统（WMS）的出库单内部 ID，插件接单后回写 |
| `ship_method` | character varying | 运输方式：SP 小包裹 / LTL 零担 / TL 整车 / WILL_CALL 自提 |
| `delivery_service` | character varying | 配送服务：Ground / Express / Next Day 等 |
| `freight_term` | character varying | 运费条款：PPD 预付 / COL 到付 / THREE_RD 第三方 |
| `purchase_order_no` | character varying | 采购订单号，B2B 场景买方提供，随出库单传给 WMS |
| `carrier_code` | character varying | 承运商代码，如 UPS / FEDEX / DHL |
| `carrier_name` | character varying | 承运商名称，插件回写 |
| `carrier_scac` | character varying | 承运商 SCAC 编码（Standard Carrier Alpha Code） |
| `tracking_number` | character varying | 物流单号，插件回写 |
| `ship_from_name` | character varying | 发货方名称，快照自 Location |
| `ship_from_phone` | character varying | 发货方电话，快照自 Location |
| `ship_from_country` | character varying | 发货国家，快照自 Location |
| `ship_from_province` | character varying | 发货省/州，快照自 Location |
| `ship_from_city` | character varying | 发货城市，快照自 Location |
| `ship_from_street` | character varying | 发货街道地址，快照自 Location |
| `ship_from_postal_code` | character varying | 发货邮编，快照自 Location |
| `ship_to_name` | character varying | 收货方名称，快照自销售订单 |
| `ship_to_phone` | character varying | 收货方电话，快照自销售订单 |
| `ship_to_country` | character varying | 收货国家，快照自销售订单 |
| `ship_to_province` | character varying | 收货省/州，快照自销售订单 |
| `ship_to_city` | character varying | 收货城市，快照自销售订单 |
| `ship_to_district` | character varying | 收货区/县，快照自销售订单 |
| `ship_to_street` | character varying | 收货街道地址，快照自销售订单 |
| `ship_to_postal_code` | character varying | 收货邮编，快照自销售订单 |
| `priority` | character varying | 优先级：NORMAL 普通 / HIGH 高 / URGENT 紧急 |
| `is_rush` | smallint | 是否加急：0 否 / 1 是 |
| `pick_note` | character varying | 拣货备注，传递给 WMS 的仓库作业指令 |
| `pack_note` | character varying | 打包备注，传递给 WMS 的仓库作业指令 |
| `expected_ship_at` | timestamp without time zone | 预计发货时间（UTC） |
| `actual_ship_at` | timestamp without time zone | 实际发货时间（UTC），插件回写 |
| `delivered_at` | timestamp without time zone | 签收时间（UTC），插件回写 |
| `exception_code` | character varying | 异常原因码（机器可读）：REJECTED 透传 envelope.code（如 INSUFFICIENT_STOCK），FAILED 协议码，WMS_EXCEPTION 分配失败码 |
| `rejected_reason` | character varying | 拒绝原因描述，插件业务拒绝时回写 |
| `remark` | character varying | 备注，人工填写的补充说明 |
| `extra_attributes` | jsonb | 扩展属性 JSONB，承载 WMS 定制字段 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `location_name` | character varying | 发货仓库名称快照，创建出库单时从 location.name 冗余写入 |
| `source_doc_type` | character varying | 来源单据类型：FULFILLMENT_ORDER 履约单（source_doc_id 指 fulfillment_order.id）/ TRANSFER_ORDER 调拨单（指 transfer_order.id）/ PURCHASE_RETURN_ORDER 采购退货单 / WMS_DIRECT 履约系统直建（无 OMS 上游单据）/ MANUAL 手工 / MERGE 合并主单（行各自带来源，表头 source_doc_id 为空）；空表示无来源 |
| `source_doc_no` | character varying | 来源单据号（冗余便于检索），例 FO-20260531-00001 |
| `source_doc_id` | bigint | 来源单据 ID（多态，按 source_doc_type 解释） |
| `cancel_reason` | character varying | 取消原因（运营取消出库单时填写的自由文本，可空） |
| `allow_partial_shipment` | smallint | 是否允许部分发货：0 否 / 1 是（默认 1 允许分批） |
| `dispatch_attempt` | integer | 出库单下发业务尝试次数：初次为 1，业务拒单后原单重试递增，协议失败重试不递增 |
| `work_status` | character varying | 作业进度轴：NONE 未开始 / ACCEPTED 已接单 / ALLOCATED 已分配 / PARTIALLY_ALLOCATED 部分分配 / SHORT_ALLOCATED 缺货短分配 / PICKING 拣货中 / PICKED 已拣货 / PACKING 包装中 / PACKED 已包装 / READY_TO_SHIP 待发运。由标准作业事件驱动，单调只进不退；发货之后的进度由主状态 status 表达；主状态终态后冻结 |
| `prev_status` | character varying | 旁路态回退记忆：进入 ON_HOLD / CANCEL_REQUESTED 前的主状态，恢复或取消被拒时回退用；同一时刻最多一个旁路态生效；事实优先（发货回报）跳出旁路态时清空 |
| `allocated_at` | timestamp without time zone | 库存分配完成时间（UTC），作业轴到达 ALLOCATED / PARTIALLY_ALLOCATED / SHORT_ALLOCATED 时按事件时间写入 |
| `picked_at` | timestamp without time zone | 拣货完成时间（UTC），作业轴到达 PICKED 时按事件时间写入 |
| `packed_at` | timestamp without time zone | 包装完成时间（UTC），作业轴到达 PACKED 时按事件时间写入 |
| `ship_not_before` | timestamp without time zone | 最早发运时间（UTC），早于该时间不得发货；快照自销售订单扩展同名字段，手工单允许直填 |
| `ship_no_later` | timestamp without time zone | 最晚发运时间（UTC），SLA 锚点，超过即逾期；快照自销售订单扩展同名字段，手工单允许直填 |
| `requested_delivery_at` | timestamp without time zone | 要求送达时间（UTC，即 MABD，Must Arrive By Date）；快照自销售订单扩展 mabd 字段，手工单允许直填 |
| `held_at` | timestamp without time zone | 挂起时间（UTC），挂起动作写入，恢复后保留最近一次挂起时间 |
| `hold_reason` | character varying | 挂起原因，挂起动作写入 |
| `close_reason` | character varying | 关闭原因，短装关闭动作写入 |
| `shipping_account_no` | character varying | 第三方承运账号，freight_term = THREE_RD（第三方付费）时下发给承运商记账 |
| `signature_type` | character varying | 签收类型：NONE 无需签名 / SIGNATURE 需签名 / ADULT_SIGNATURE 成人签名 |
| `ship_to_company` | character varying | 收货方公司名；快照自销售订单 SHIP_TO 地址 |
| `ship_to_email` | character varying | 收货方邮箱（承运商派送通知用）；快照自销售订单 SHIP_TO 地址 |
| `bill_to_address` | jsonb | 收票方地址快照，键名与下发地址契约一致：name / phone / email / company / country / province / city / district / street / postalCode；快照自销售订单 BILL_TO 地址，手工单允许直填 |
| `sold_to_address` | jsonb | 购买方地址快照，键名与下发地址契约一致：name / phone / email / company / country / province / city / district / street / postalCode；快照自销售订单 SOLD_TO 地址，手工单允许直填 |
| `cancel_requested_at` | timestamp without time zone | 异步撤单受理时间（UTC）：仓库 ack=async 受理撤单、主状态进入 CANCEL_REQUESTED 时写入，停留扫描告警的判定基准；收口（CANCELLED / 回退原状态）或事实优先跳出时清空 |
| `order_source` | character varying | 订单创建来源：MANUAL 人工录入 / API 接口创建 / EDI 电子数据交换 |
| `shipment_type` | character varying | 履约模式：REGULAR 常规仓库发货 / DROP_SHIP 直发（供应商代发，consumer-direct） |
| `order_sub_type` | character varying | 订单子类型，业务细分分类（自由文本） |
| `reference_no` | character varying | 外部参考号，跨系统对账锚点；建单时快照自销售订单参考号 |
| `retailer_code` | character varying | 零售商 / 贸易伙伴编码，B2B 场景标识目的零售商 |
| `batch_no` | character varying | 拣货波次 / 批次号，仓库按波次批量作业的批次标识 |
| `bol_no` | character varying | 提单号（Bill of Lading），承运交接凭证 |
| `master_bol_no` | character varying | 主提单号（Master BOL），整合多个提单的总运输凭证 |
| `pro_no` | character varying | PRO 号，承运商渐进式运输跟踪号，LTL 零担常用 |
| `load_no` | character varying | 装载号，整车 / 拼车的车次装载标识 |
| `master_tracking_no` | character varying | 主运单号，一票多件的总跟踪号，与 tracking_number 子件号配合 |
| `label_code` | character varying | 标签 / 路由规范代码，承运商或零售商指定的贴标 / 路由规则 |
| `is_international` | smallint | 是否国际运输：0 否 / 1 是，影响报关与面单类型 |
| `exception_reason` | character varying | 异常原因，履约执行过程中的异常说明 |
| `freight_cost` | numeric | 运费金额 |
| `appointment_at` | timestamp without time zone | 仓库提货预约时间（UTC）：仓库与承运商约定的到仓提货时间，来自仓库快照（Item WMS 取装车单的出库月台预约）；不是与收货方约定的送货预约 |
| `yard_arrival_at` | timestamp without time zone | 车辆到场时间（UTC），运输车辆进入仓库堆场的实际时刻 |
| `ordered_at` | timestamp without time zone | 下单时间（UTC），订单在来源系统的创建 / 下单时间；建单时快照自销售订单下单时间 |
| `scheduled_ship_at` | timestamp without time zone | 计划发运时间（UTC），仓库排程的预计发货日期；与 expected_ship_at（OMS 预计发货）区分，本列为仓库侧排程 |
| `cancelled_at` | timestamp without time zone | 取消时间（UTC），订单被取消的实际时刻；与 cancel_requested_at（撤单受理时间）区分 |
| `notes` | jsonb | 备注集合，键：order 业务备注 / cancellation 取消备注 / system 系统生成备注 |
| `custom_fields` | jsonb | 客户自定义字段，来源单据的扩展属性键值对；键为来源系统配置的字段槽，值随客户而定 |
| `source_version` | bigint | 来源单据版本号，来源系统每次变更单调递增；OMS 据此对乱序 / 重复快照去重，旧版本跳过 |
| `exception_flag` | smallint | 是否有未清除的异常：0 否 / 1 是；EXCEPTION 事件置 1，正常作业 / 生命周期事件清零 |
| `exception_at` | timestamp without time zone | 最近一次异常发生时间（UTC），exception_flag=1 时写入，清除置 null |
| `exception_type` | character varying | 异常类型（正交旁路异常轴分类）：REJECTED 仓库拒单 / FAILED 下发失败 / WMS_EXCEPTION 仓内作业异常 / CANCEL_REJECTED 撤单被拒 / CONFIRM_WRITEBACK_FAILED 仓库侧已建单但本地回写仓库单号失败 / SHIPMENT_EVIDENCE_MISSING 仓库已发货但缺对应发货回报 / WAREHOUSE_ITEM_UNRESOLVED 行上商品在该仓库商品主数据里定位不到，这些行没有占库存，不阻断发货 / LABEL_FAILED 获取面单失败；exception_flag=1 时有值 |
| `oms_carrier_id` | bigint | 预派 OMS 主承运商 carrier.id（逻辑外键，可空）；派单时把 OMS 承运商身份（编码、英文名、SCAC）交给仓库插件，由插件换成仓库侧承运商，为空则不下发让仓库自选 |
| `oms_delivery_service_id` | bigint | 归一后的 OMS 配送服务档位 delivery_service.id（逻辑外键，可空）；派单经仓库映射翻成仓库值下发，为空则按兜底策略降级 |
| `pending_external_code` | character varying | 待补写的仓库单号（WMS DN）。下发已受理但本地回写 external_code 失败时暂存，供人工重放补写；回写成功后清空 |
| `pending_external_id` | character varying | 待补写的仓库单据 ID。与 pending_external_code 成对暂存，语义同上 |
| `sales_channel_id` | bigint | 销售渠道快照，建单时从销售订单带入，合并规则的适用条件与分组键用；手工单与仓库直建单为空 |
| `order_tags` | jsonb | 订单标签快照（排序去重后的字符串数组），建单时从销售订单 tags 带入，合并条件按集合相等判定；无标签为空 |
| `ship_to_fingerprint` | character varying | 收件人加收货地址的归一指纹（姓名/国家/省/市/区/街道/邮编七段归一后以换行符拼接取 SHA-256 十六进制），建单与改单时计算，合并分组的硬条件 |
| `merge_rule_id` | bigint | 归属的合并规则 id（进池时写入，合并后保留留痕）；未命中规则或手动合并的主单为空 |
| `merge_hold_until_at` | timestamp without time zone | 合并等待池放行时间（UTC）；为空表示不在等待池。放行或离池时清空 |
| `merged_into_id` | bigint | 原单专用：被合并后并入的主单出库单 id；非原单为空 |
| `merge_exempt` | smallint | 豁免自动合并：0 否 / 1 是。解散产物与换仓产物置 1（两者都是运营显式意图：解散的单不应立刻被自动合回，换仓的新单必须立刻下发给目标仓） |
| `merge_master_flag` | smallint | 是否合并主单：0 否 / 1 是。主单是合并产生的新出库单，实际下发仓库执行 |
| `external_carrier_code` | character varying | 承运商在仓库侧的外部编码（可空）。OMS 不再翻译承运商身份，派单时恒写空（仓库侧标识由插件自己转换）；历史单留着当时映射出的值。OMS 侧承运商在 oms_carrier_id |
| `external_delivery_service_code` | character varying | 配送服务在仓库侧的外部值（出站映射结果，含兜底降级后的透传值，可空）；派单前回写，改单重发与重派按最新一次覆盖。OMS 侧档位在 oms_delivery_service_id |
| `external_retailer_code` | character varying | 零售商在仓库侧的外部编码（Item WMS 即组织编号形如 ORG-41358），双来源：派单前回写出站映射结果（末次为准）；仓库直建镜像单由快照回填。OMS 侧编码在 retailer_code |
| `contains_battery` | smallint | 是否含电池：0 否 / 1 是。锂电类货品的运输合规申报依据，影响仓库的存储与承运渠道选择 |
| `contains_hazmat` | smallint | 是否含危险品：0 否 / 1 是。任一行商品带危险品分类即整单置 1 |
| `contains_oversize_item` | smallint | 是否含超规商品：0 否 / 1 是。超长超重件走特殊搬运与承运渠道 |
| `requires_dangerous_goods_label` | smallint | 是否要求打印危险品标签：0 否 / 1 是。仓库打单作业指令 |
| `contains_battery_source` | character varying | 含电池标记的判定来源：CHANNEL 渠道声明 / CATALOG 按商品资料派生 / BOTH 两源同时断言。溯源展示用 |
| `contains_hazmat_source` | character varying | 含危险品标记的判定来源：CHANNEL 渠道声明 / CATALOG 按商品资料派生 / BOTH 两源同时断言 |
| `contains_oversize_item_source` | character varying | 超规标记的判定来源：CHANNEL 渠道声明 / CATALOG 按商品资料派生 / BOTH 两源同时断言 |
| `fraud_recommendation` | character varying | 风控结论：ACCEPT 通过 / CANCEL 建议取消 / INVESTIGATE 建议人工核查 / NONE 无结论。快照自销售订单扩展，来源为渠道风控引擎 |
| `fraud_assessments` | jsonb | 风控评估明细（数组），元素结构 riskLevel（HIGH/MEDIUM/LOW/NONE/PENDING）+ provider 评估方 + facts 证据列表（description + sentiment）。与渠道风控评估对象同构 |
| `incoterm` | character varying | 国际贸易术语（ISO Incoterms）：EXW 工厂交货 / FCA 货交承运人 / FAS 船边交货 / FOB 装运港船上交货 / CFR 成本加运费 / CIF 成本保险费加运费 / CPT 运费付至 / CIP 运费保险费付至 / DAP 目的地交货 / DPU 卸货地交货 / DDP 完税后交货 / DDU 未完税交货（已废止，历史数据兼容）。目标仓库不支持的取值在派单时拒单 |
| `total_weight` | numeric | 整单总重量预估，与 weight_uom 配对；仓库回报的实测值经快照回写覆盖 |
| `weight_uom` | character varying | 总重量单位：KG 千克 / LB 磅 |
| `total_volume` | numeric | 整单总体积预估，与 volume_uom 配对；仓库回报的实测值经快照回写覆盖 |
| `volume_uom` | character varying | 总体积单位：CBM 立方米 / CBF 立方英尺 |
| `total_pallets` | integer | 整单托盘数预估，零担/整车装运预报用；仓库实测值经快照回写覆盖 |
| `total_cartons` | integer | 整单箱数预估；仓库实测值经快照回写覆盖 |
| `require_packing_list` | smallint | 是否要求打印装箱单：0 否 / 1 是。零售商对包裹内随附装箱单的合规要求 |
| `label_note` | character varying | 面单附加备注，打单特殊指令 |
| `gift_message` | character varying | 礼品留言，随货打印给收件人 |
| `dc_code` | character varying | 零售商配送中心编码，B2B 单据的目的 DC 标识，随面单打印 |
| `retailer_authorization_no` | character varying | 零售商授权号，B2B 收货校验凭据 |
| `promo_code` | character varying | 促销代码，EDI 标签打印字段 |
| `dept_code` | character varying | 部门编码，EDI 标签打印字段 |
| `type_code` | character varying | 外部订单类型编码，EDI 标签打印字段 |
| `shipping_instructions` | character varying | 发运作业指令，指导仓库发运环节的自由文本 |
| `delivery_instructions` | character varying | 送货指令，交付环节要求（如预约、卸货方式） |
| `loading_note` | character varying | 装车备注，与拣货备注 pick_note、打包备注 pack_note 并列的装车环节指令 |
| `store_address` | jsonb | 门店地址快照（O2O 门店自提或门店发货），键名与 bill_to_address 一致：name / phone / email / company / country / province / city / district / street / postalCode |
| `original_carrier` | character varying | 外部平台原始承运商原文，承运商识别前的溯源值，快照自销售订单物流信息 |
| `external_unique_key` | character varying | 来源系统的业务唯一键，快照自销售订单扩展 unique_key，下发时供仓库幂等去重（主幂等键仍是出库单号） |
| `ship_to_country_code` | character varying | 收货国家 ISO 3166-1 alpha-2 编码（如 US）；NULL=无可信编码（WMS 回流镜像单/渠道未给）。下发 WMS 优先取本列，展示用 ship_to_country |
| `ship_to_province_code` | character varying | 收货省/州 ISO 3166-2 编码（如 US-CA）；NULL=无可信编码。下发 WMS 优先取本列（插件剥前缀成裸缩写），展示用 ship_to_province |
| `business_type` | character varying | 业务类型：B2C 企业卖给终端消费者 / B2B 企业卖给企业或经销商。建单时从来源销售订单快照带入，非销售来源为空 |
| `active_reassignment_id` | bigint | 进行中的换仓单 id（冗余展示列，权威在 reassignment）；无进行中换仓为空 |
| `reassign_target_location_id` | bigint | 换仓目标仓 id（冗余展示列）；无进行中换仓为空 |
| `pending_revision` | jsonb | 行编辑修改稿（JSONB）：目标行清单 + 操作人 + 请求时间。非空表示存在待应用的行修改（配合 CANCEL_REQUESTED 状态即「修改重下中」）；改道收口应用后清空，撤单被拒或用户取消时作废清空 |
| `external_import_order_code` | character varying | 外部系统单号：接口导入时由外部系统提供，Excel 导入时取表格里的外部单号，是重复推送 / 重复上传的去重锚点；页面手工建单、履约派发等其余建单路径为空 |
| `external_app_installation_id` | bigint | 推单进来的外部应用安装实例 id，接口导入建单时写入；Excel 导入与其余建单路径为空 |
| `ship_to_store_no` | character varying | 收货方门店号 / DUNS 编码，零售商路由用（EDI 940 N1 段 id code），随收货地址下发仓库 |
| `currency` | character varying | 单据币种，ISO 4217 编码如 USD；销售来源建单时取自销售订单，空表示该单无金额上下文（调拨腿 / 仓库直建镜像等）。单据内单币种：本列非空时行级币种必须为空或与之相同 |
| `ship_from_country_code` | character varying | 发货国家 ISO 3166-1 alpha-2 编码（如 US），快照自 Location；NULL=无可信编码（仓库地址归一不上 / 全名被仓库回写改动后清空）。下发 WMS 优先取本列，展示用 ship_from_country |
| `ship_from_province_code` | character varying | 发货省/州 ISO 3166-2 编码（如 US-CA），快照自 Location；NULL=无可信编码。下发 WMS 优先取本列（插件剥前缀成裸缩写），展示用 ship_from_province |
| `ship_to_street2` | character varying | 收货街道地址第二行（公寓号 套房号等），快照自履约单，与第一行分列不拼接 |
| `ship_from_contact_name` | character varying | 发货联系人姓名，快照自 Location.contactName；NULL=仓库未维护联系人。与 ship_from_name（仓库主体名）分列，随出库单下发给仓库插件，落到仓库侧哪个位由插件决定 |
| `location_code` | character varying | 发货仓库 OMS 编码快照（location.code），建单时以仓库主数据为准写入 |
| `location_external_code` | character varying | 发货仓库在仓库系统侧的编码快照（location.external_code），随建单写入 |
| `retailer_id` | bigint | 零售商主数据 id（软引用 retailer.id），可空。为空表示这单未接零售商主数据、retailer_code 是渠道透传原文；非空时 retailer_code 是其编码快照，下发经「零售商 × 仓库」映射翻译成仓库侧值。仓库侧值在 external_retailer_code |
| `external_carrier_name` | character varying | 承运商在仓库侧的外部名称，与 external_carrier_code 成对；派单时恒写空，历史单留着当时映射表的展示标签 |
| `external_retailer_name` | character varying | 零售商在仓库侧的外部名称，与 external_retailer_code 成对（取映射表展示标签），映射未配标签或快照回填时为空 |
| `ship_to_home` | smallint | 是否宅配收货：1 是 / 0 否 / NULL 上游未声明。快照自 sales_order_extension.ship_to_home， 建单时随销售订单事实一起带下来。承运商按住宅地址与商业地址分两套运费，仓库打面单时按这一位选。 渠道插件普遍不推这个标记（Shopify 就不给），实际多为 NULL——下发时压成 false 按商业地址报， 与老 OMS 经 wms-bam 建单时的口径一致。例：1 |
| `dispatch_warning` | character varying | 下发降级提示：本次派单成功、但插件在补全环节有动作没办成时的说明，多条以「; 」拼接。 NULL 表示这次下发一切正常。典型内容：仓库运输规则拉取失败故未应用 / 承运商未映射且仓库主档 里找不到 / 商品单位与仓库主数据对不上（单据已按异常旗进仓库）。 与 external_* 那组留痕列同为派单旁路列，末次派单覆盖，不参与乐观锁、不发状态事件。 例：shipping rules unavailable, order created without them |
| `bill_to_home` | smallint | 账单地址是否住宅：1 是 / 0 否 / NULL 上游未声明。快照自 sales_order_extension.bill_to_home， 建单时随销售订单事实一起带下来，下发时落仓库账单地址的住宅标记。渠道插件普遍不推这个标记， 实际多为 NULL——下发时压成 false 按商业地址，与收货地址 ship_to_home 同口径。例：1 |
| `channel_order_source` | character varying | 渠道订单来源：快照自 sales_order_extension.channel_order_source，建单时随销售订单事实一起带下来， 下发时落仓库出库单的原始数据通道。例：shopify_draft_order |
| `fulfillment_release_at` | timestamp without time zone | 履约单允许派发时间的快照，履约来源出库的实际下发与重试统一检查；非履约来源可空 |
| `warehouse_dispatch_started` | boolean | 仓库有没有这张单：false 确定没有（没发过建单请求、请求发出前就被拒，或人工核实过） / true 发过建单请求，可能有 / 空 历史单，不确定 |
| `cancellation_confirmed_at` | timestamp without time zone | 仓库明确取消或从未下发时本地取消的 UTC 时刻，人工强制关闭不写入 |
| `dispatch_retry_at` | timestamp without time zone | 自动重新下发到期时间（UTC）；空值不参与，仅新发生的下发失败或拒单登记；挂起、取消及已有仓库单号时不执行 |
| `cancel_after` | timestamp without time zone | 取消截止时刻（UTC），超过该时刻买方视为订单不可再履约；接口导入时由调用方给出，合并主单取各原单最早值；销售来源单与手工建单为空 |
| `evidence_check_at` | timestamp without time zone | 发货凭证缺口复查时刻（UTC）：快照比对出仓库已发量多于台账凭证时登记，到点仍未补齐才挂缺发货凭证异常旗；空表示无待复查 |
| `unattributed_shipped_sns` | jsonb | 归不了行的实发序列号，按仓库商品档案号分组，例 {"ITEM-10238741":["SN0001","SN0002"]}。同一商品分在几行且同在一个托盘或箱里时分不清属于哪一行，放这里；发货回报只增不减，某个号后来归到了行上就从这里去掉；NULL 表示没有 |
| `hold_type` | character varying | 挂起类型，仅挂起中（status=ON_HOLD）有值：MANUAL 人工挂起（含仓库上报的挂起）/ AWAITING_LABEL 等待面单（面单规则要求先拿面单，拿到面单后再下发）；解除挂起或进入终态时清空 |
| `previous_hold_type` | character varying | 人工挂起前的挂起类型：等待面单期间又被人工挂起时记 AWAITING_LABEL，恢复后回到等待面单；其余为空，解除挂起或进入终态时清空 |
| `label_method` | character varying | 面单方式：WAREHOUSE 仓库出面单 / CHANNEL 渠道面单（系统自动在销售渠道买）/ LOGISTICS OMS 物流购买（系统经物流连接询价后自动买）/ MANUAL 手动（由人决定上传、买渠道、买 OMS 或交仓库）；合并主单由原单推出：原单都不用等面单按仓库出面单，命中同一条规则且面单参数相同的沿用，其余转人工；为空表示未经面单规则求值，按仓库出面单处理 |
| `label_method_rule_id` | bigint | 命中的面单规则 label_method_rule.id（逻辑外键）；没有规则命中时为空 |
| `label_method_rule_name` | character varying | 命中的面单规则名称快照，之后规则改名不影响；没有规则命中时为空 |
| `label_params` | jsonb | 命中规则的面单参数快照，例：{"boxLength":12,"boxWidth":8,"boxHeight":4,"dimensionUnit":"IN","boxWeight":0.3,"weightUnit":"LB","carrierCode":null,"serviceCode":null,"logistics":{"shippingAccountIds":[],"carrierIds":[101],"deliveryServiceIds":[],"followBuyerDeliveryService":false,"sort":"PRICE","signatureType":"NONE","maxAmount":15,"maxAmountCurrency":"USD"},"onFailure":"MANUAL"}。carrierCode / serviceCode 为渠道面单指定的渠道侧承运商与服务；logistics 为 OMS 物流购买的过滤（发货账户、OMS 承运商、OMS 运输档位、跟随买家所选档位）与排序（PRICE 价格优先 / TRANSIT_TIME 时效优先）、签收要求、价格上限；onFailure 为自动获取没成时的去向：MANUAL 转人工 / WAREHOUSE 交给仓库出面单。仓库出面单为空 |
| `label_method_evaluated_at` | timestamp without time zone | 面单方式求值时刻（UTC），即建出库单时刻；为空表示未经面单规则求值，合并主单的面单方式由原单推出也为空 |
| `cancel_shipping_action` | character varying | 取消出库单时对关联运单的处理：CANCEL 同步取消运单并处理面单（经 OMS 物流买的面单向承运商作废申请退款，上传面单与渠道面单在 OMS 本地作废）/ KEEP 保留运单和面单；为空表示没有人做选择的取消（系统联动、渠道或仓库发起），按默认处理：只自动作废经 OMS 物流买的面单、不取消运单。撤单请求时写入，仓库拒绝撤单时清空 |
| `external_sales_order_code` | character varying | 上游销售单号，例 #1001：销售出库建单时取自销售订单外部渠道单号，导入建单取外部系统单号，手工出库由页面填写，调拨等其余来源为空；下发仓库落 itemWMS soNos / UNIS CustomerSONo |
| `late_shipment_acked_at` | timestamp without time zone | 确认迟发时刻（UTC）：已过最晚发货时间、人工填原因确认继续发货的时刻，原因记在出库单时间线；非空时下发前不再按最晚发货时间拦；为空表示没有确认过 |
| `ship_no_later_alerted_at` | timestamp without time zone | 超期告警时刻（UTC）：已下发到仓库、仓库还没发完货就过了最晚发货时间时发出告警的时刻，每张单只告警一次；为空表示没有告警过 |
| `dispatch_retry_count` | integer | 本轮已自动重新下发次数：每次自动重发领取时加 1，决定下一次间隔，达到上限后停止自动重发；人工重新下发、改行、下发成功时清零。间隔与上限见 OutboundDispatchRetryPolicy |
| `cancel_after_acked_at` | timestamp without time zone | 确认过了取消截止仍发货的时刻（UTC）：已过取消截止时间、人工填原因确认继续发货的时刻，原因记在出库单时间线；非空时下发前不再按取消截止时间拦；为空表示没有确认过 |
| `cancel_after_alerted_at` | timestamp without time zone | 过取消截止告警时刻（UTC）：已下发到仓库、仓库还没发完货就过了取消截止时间时发出告警的时刻，每张单只告警一次；为空表示没有告警过 |
| `external_order_type` | character varying | 仓库订单类型原文：仓库插件随快照上报什么存什么，只做展示与留档，不参与判断；例：Item WMS 的 RG / DS / ITO / TT，UNIS 的 Regular Order。仓库直建单的出库类型 type 由插件按它换算；仓库没回报过的单为空 |
| `buyer_data_purged_at` | timestamp without time zone | 随来源销售订单按渠道要求清除收货人、账单与购买方信息的时刻（UTC）；NULL 未清除。合并出库单要等全部来源订单都清除后才清 |
| `archived_at` | timestamp without time zone | 运营隐藏出库单的时间（UTC）；为空表示在业务界面显示，归档后仍保留仓库回写与履约记录 |

## outbound_order_line

出库单行项表，商品快照 + 四级数量追踪

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `outbound_order_id` | bigint | 所属出库单 ID |
| `fulfillment_order_line_id` | bigint | 来源履约单行 ID，追溯拆单来源 |
| `sales_order_line_id` | bigint | 关联销售订单行 ID |
| `master_variant_id` | bigint | OMS 主数据 master_variant.id（软引用） |
| `warehouse_sku` | character varying | 仓库视角的 SKU，对应 location_item.external_item_code |
| `sku` | character varying | SKU 编码，快照自来源行 |
| `product_name` | character varying | 商品名称，快照自来源行 |
| `variant_name` | character varying | 规格名称，快照自来源行 |
| `uom_code` | character varying | 仓库出库单位编码（Code，权威，下发以此为准；SALES 行换轨后落仓库 UOM 映射编码）。可空：仓库回传只给单位名、反查不到对应标识时留空，不塞兜底值冒充 |
| `quantity` | integer | 需求数量（仓库单位），建单时确定，仓库改单后跟着变；仓库删了的行是 0，删之前发过货的是已发数量。原来订了多少看 ordered_quantity |
| `allocated_quantity` | integer | 已分配数量，WMS 插件锁定库存后回写 |
| `picked_quantity` | integer | 已拣货数量，WMS 插件拣货后回写 |
| `shipped_quantity` | integer | 已发货数量，WMS 插件发货后回写 |
| `unit_price` | numeric | 单价，报关/保险计算用：口径是每个行计量单位一个单位的价，与行数量配对相乘。保留 4 位小数，容纳按箱下单折成件后除不尽的每件价 |
| `unit_price_currency` | character varying | 单价币种 |
| `weight` | numeric | 单件重量 |
| `weight_uom` | character varying | 重量单位：kg / lb |
| `reference_no` | character varying | 行参考号，买方提供的行级追溯编号 |
| `lot_no` | character varying | 批次号，批次管理场景使用 |
| `remark` | character varying | 行备注，人工填写的补充说明 |
| `extra_attributes` | jsonb | 扩展属性 JSONB，承载 WMS 定制字段 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `source_doc_line_id` | bigint | 来源单据行 ID（多态，按所属出库单的 source_doc_type 解释） |
| `barcode` | character varying | 商品条码（EDI 落点 UPCCode）；建单时按 upc / gtin / ean / barcode 优先级快照自商品主数据，手工单允许直填 |
| `goods_type` | character varying | 货品类型：GOOD 正品 / DAMAGE 残品 |
| `require_serial_number` | smallint | 是否扫序列号（用户在单上指定）：NULL 跟随商品「发货采集序列号」/ 0 不采集 / 1 采集；下发时按此解析生效值 |
| `expire_date_after` | date | 效期要求（用户在单上指定）：出库批次的过期日期不得早于该日期；NULL 跟随商品「最短可发货天数」，下发时按下单日 + 天数解析 |
| `is_gift` | smallint | 是否赠品：0 否 / 1 是，影响装箱单展示与报关申报 |
| `short_reason_code` | character varying | 短装原因码，短装关闭动作按行回写，WMS 侧上报原值 |
| `sales_unit_qty` | integer | 销售单位数量快照（FO 行销售口径的派单量）；NULL 表示行单位即销售单位（存量行 / 手工行），换算按恒等处理 |
| `base_qty` | numeric | 行 OMS 基准量快照（= sales_unit_qty × 每销售单位基准量），与需求账本对账口径一致；存量行 / 手工行为空 |
| `base_uom_code` | character varying | OMS 基准单位编码快照，例 EA PCS，与 base_qty 配对落库；存量行 / 手工行为空 |
| `ordered_quantity` | integer | 原始订购数量，来源单据下单数量；与 quantity 需求量、shipped_quantity 实发量对比可识别短发 / 超发 |
| `line_no` | character varying | 行号，来源单据行项序号，跨系统行项对齐锚点 |
| `custom_fields` | jsonb | 行项客户自定义字段，键值对 |
| `uom_name` | character varying | 仓库出库单位展示名（Name，仅显示，不参与匹配/下发判定；建单从仓库 UOM 映射 warehouse_uom_name 快照） |
| `external_line_id` | character varying | 外部仓库系统的行主键（如 WMS 出库单行 id），与所属出库单一起唯一；行级回写按它精确定位，缺失时回落 warehouse_sku 单内唯一命中 |
| `external_po_line_no` | character varying | 外部仓库系统的采购/来源行号（WMS 出库单行 poLineNo），发货回写按它单内唯一命中定位；与 external_line_id 是两个不同的外部键，前者发货域回传、后者只在订单域出现 |
| `fulfillment_order_id` | bigint | 来源履约单 id，建行时从所属出库单表头带入；合并挪行到主单后保持原值不变，回流按行归属来源。手工单与仓库直建单表头无履约单，此列为空 |
| `sales_order_id` | bigint | 来源销售订单 id，建行时从所属出库单表头带入；合并挪行到主单后保持原值不变。手工单与仓库直建单此列为空 |
| `merged_from_order_id` | bigint | 合并前所属出库单 id（原单）。行被合并挪到主单时写入，解散时按此挪回；未参与合并的行为空 |
| `merged_from_line_no` | character varying | 合并前在原单内的行号（与 line_no 同型的字符串），解散还原行号用；未参与合并的行为空 |
| `external_item_id` | character varying | 仓库系统的商品主键（= location_item.external_item_id，如 ITEM-10079941），库存占用认领的第一取键；仅由仓库快照回写填充，缺失时认领回落 warehouse_sku、再回落 sku |
| `line_source` | character varying | 行来源：NULL=订单原生；SHIPMENT_DISCOVERED=发货回报夹带订单外商品（如仓库赠品/超发）时由发货消化段补建；WAREHOUSE_ADDED=仓库在 OMS 下发的单上加的行。后两种不是下单方要的货，不属于任何履约单和销售订单 |
| `secondary_qty` | integer | 第二计量单位数量（如按箱下单同时按件跟踪），纯透传展示轴，不参与任何量纲换算与账本计算 |
| `secondary_uom_code` | character varying | 第二计量单位编码，与 secondary_qty 配对 |
| `supplier_code` | character varying | 行级供应商编码快照，供应商直发场景各行可指向不同供应商；挂了 supplier_id 时以供应商主数据编码为准，未挂时是不接主数据的自由文本 |
| `owner_code` | character varying | 行级物权归属方编码（货主），B2B 物权转移场景标识该行货物属于谁；文本快照 |
| `pallet_qty` | integer | 行级计划托盘数，零担/整车装运规划用 |
| `adjusted_pallet_qty` | integer | 调整后托盘数，实操与计划不符时的修正值；仓库回报值经快照回写覆盖 |
| `pallet_length` | numeric | 托盘长度，与 dimension_uom 配对，承运商报价与装载规划依赖 |
| `pallet_width` | numeric | 托盘宽度，与 dimension_uom 配对 |
| `pallet_height` | numeric | 托盘高度，与 dimension_uom 配对 |
| `dimension_uom` | character varying | 托盘长宽高的尺寸单位：CM 厘米 / IN 英寸 |
| `pallet_weight` | numeric | 单托重量，与 pallet_weight_uom 配对 |
| `pallet_weight_uom` | character varying | 托盘重量单位：KG 千克 / LB 磅 |
| `insurance_amount` | numeric | 行级保险申报金额，高价值商品运输保险用，与 insurance_currency 配对 |
| `insurance_currency` | character varying | 保险金额币种，ISO 4217 编码，例 USD |
| `buyer_item_id` | character varying | 买家侧商品编码，B2B 采购对账锚点 |
| `bundle_spec_id` | character varying | 原始套装商品规格标识，套装拆解为散件出库时溯源到拆解前的套装 |
| `kit_parent_id` | character varying | 组合商品父项标识，组合出库的父子行关联 |
| `customs_description` | character varying | 报关品名，国际单报关与装箱单打印用的商品描述 |
| `owner_id` | bigint | 行级货主（货权归属方）主数据 id，引用 owner.id；为空表示未接主数据、按 owner_code 自由文本处理。下发时配了手工映射就发映射的 title 组织号，否则发货主编码；仓库快照回流时按仓库侧 title 重新判定归属 |
| `actual_title_id` | character varying | 仓库实际发货所属货主在仓库侧的 title 组织号（如 ORG-16201），来自发货回报、末次发货覆盖；与 owner_id 的关系是「事实 vs 指令」，两者不一致时记时间线告警而不互相覆盖 |
| `external_owner_code` | character varying | 行级货主在仓库侧的 title 组织号（如 ORG-16201）。来源：导入报文按仓库侧值给货主时留原文；下发时写入本次送出的值，插件接单后回报实际组织号再覆盖；仓库快照回流时按仓库侧值更新。未绑定货主时下发按本列原样透传 |
| `supplier_id` | bigint | 行级供应商主数据 id；为空表示这行未接主数据、只有 supplier_code 自由文本。非空时下发走「供应商 × 仓库」映射翻译成仓库侧组织号，未映射则留空不下发 |
| `external_supplier_code` | character varying | 行级供应商在仓库侧的外部编码（Item WMS 即供应商组织号，如 ORG-16301）；来源是仓库直建镜像单的快照回填，直建单据它反查映射补绑 supplier_id |
| `external_owner_name` | character varying | 行级货主在仓库侧的名称，与 external_owner_code 成对；下发时写手工映射的展示标签或插件回报的仓库侧名称，导入 / 快照来源不带名称时为空 |
| `external_supplier_name` | character varying | 行级供应商在仓库侧的外部名称，与 external_supplier_code 成对（派单回写映射展示标签），导入 / 快照来源不带名称时为空 |
| `upc_code` | character varying | 商品 UPC 编码，接口导入时由调用方给出，下发到仓库行 UPC 槽位；销售来源单与手工建单为空 |
| `shipped_sn_list` | jsonb | 实发序列号：仓库按订单的发货序列号记录，发货回传时合并去重写入（分票发货累计），报文没带不清空；字符串数组，NULL 表示仓库没回报过 |
| `expiration_date` | date | 指定到期日（纯日历日期，不作时区转换）；空表示未指定，与 expire_date_after 最低效期要求及实发批次效期独立 |
| `retailer_sku` | character varying | 零售商货号快照：建单当刻按零售商 SKU 映射冻结的零售商侧货号，对外发货 webhook 行 sku 优先取它；导入命中映射时为命中的报文原值，由履约单生成时为按零售商与规格反查的映射值；未命中映射为空 |
| `owner_rule` | jsonb | 行货主由零售商货主规则定出时的规则来源（JSONB），为空表示行货主不是规则定的（手填、导入或仓库回报）。结构：ruleId 规则 id；scope 规则范围 ALL_PRODUCTS 全部商品 / SELECTED_PRODUCTS 指定商品。建单时定下，改规则不影响已建的单；换仓、自动分仓重落时按新仓重新挑；行货主改了（页面改单或仓库改绑）时清空 |
| `substituted_from_variant_id` | bigint | 原商品 master_variant.id，例 5001：本行发的不是原来要的商品时有值（自动分仓用替代商品补，或仓库换了行上的商品）；普通行为空 |
| `substituted_from_sku` | character varying | 原商品 SKU 快照，例 FULL-PACK-01；普通行为空。原来的行没挂 OMS 商品时只有它，没有 substituted_from_variant_id |
| `substitution_ratio` | integer | 自动分仓用替代商品补时的倍率：1 个原商品订单单位 = 几个替代商品单位，例 2；普通行为空，仓库换了商品的行也为空（1 换 1） |
| `demand_variant_id` | bigint | 本行下沉到哪个商品的需求预留（master_variant.id），例 5001。来自履约单的行建行时写入：普通行、按承诺明细建的替代行取本行商品，没有明细编号的旧替代行取原商品；手工行、仓库直建行为空 |
| `demand_frozen_base_qty` | numeric | 冻结换算的基准量：demand_frozen_qty 个本行仓库单位折合多少下沉商品基准量，例 24（2 箱，每箱 12 件）。建行时取行基准量；按承诺明细建的替代行取替代商品的基准量（这种行的行基准量按原商品记）。仓库改了本行单位时按改前的总量重新冻结；不随仓库回写的行基准量变化 |
| `demand_frozen_qty` | integer | 冻结换算的仓库数量，与 demand_frozen_base_qty 配对，建行时取行数量，例 2 |
| `demand_drawn_base_qty` | numeric | 本行已成功下沉、还没冲回的需求预留量（下沉商品基准量，累计净额），例 24。出库侧按「应下沉 − 已下沉」下沉或冲回，与库存分录同一事务写入；应下沉量不落库，单没结束算整行，单结束或行删除只算已发部分 |
| `fulfillment_order_line_promise_id` | bigint | 按哪一份履约行承诺明细（fulfillment_order_line_promise.id）建的行，例 8001。只有按明细发替代商品的行有，已执行量精确落到这一份；原商品行、旧版本建的行、手工行、仓库直建行为空 |

## outbound_order_change

出库单变更：外部系统推来的改单、撤单请求，一份请求一行，记处理状态与结论

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 变更主键（雪花 ID），接口里的 changeId |
| `external_app_installation_id` | bigint | 提交方的应用安装实例 id，结论只回推给它 |
| `installation_code` | character varying | 提交方的应用安装编码，例 inst_acme-erp_1a2b3c4d |
| `order_ref` | character varying | 请求里用来找单的单号：按 OMS 单号、外部单号、采购单号的先后取第一个给了的 |
| `source_change_id` | character varying | 提交方给的变更编号，同一应用、同一单号下唯一；重推同号返回已有结果 |
| `received_at` | timestamp without time zone | 收到的时刻（UTC），同一张单的变更按它排先后；被拒后同号再推时更新 |
| `action` | character varying | 动作：UPDATE 改单 / CANCEL 整单取消 |
| `content` | jsonb | 要改成什么样，由请求里的操作清单归并而来，处理与重试都按它来 |
| `outbound_order_id` | bigint | 对上的出库单 outbound_order.id；还没对上、或一个采购单号对上多张等人选单时为空 |
| `candidate_order_ids` | jsonb | 一个采购单号对上多张、分不开时的候选出库单 id 列表（JSON 数组），选定后保留；其余情况为空 |
| `diff` | jsonb | 要改的内容：lines 每行的原数量与要求数量，dates 每个日期的原值与要求值（UTC）。整单取消、没对上行时为空 |
| `status` | character varying | 处理状态：RECEIVED 已收到、排队中 / PROCESSING 处理中（等仓库撤单回执） / APPLIED 已生效 / NO_CHANGE 无需处理（单据已是要求的样子） / PENDING_REVIEW 待处理（要人决定） / REJECTED 已拒绝 |
| `reason_code` | character varying | 停在待处理或被拒的原因码，其余状态为空。待处理：ORDER_AMBIGUOUS 采购单号对上多张单 / MANUAL_OPERATION 含加行、改地址或文字说明 / LINE_NOT_FOUND 商品不在单上 / LINE_AMBIGUOUS 商品对上多行 / UOM_MISMATCH 单位不一致 / WAREHOUSE_WORK_STARTED 仓库已开始作业 / PARTIALLY_SHIPPED 已发出一部分 / ORDER_ON_HOLD 单据挂起中 / ORDER_MERGED 单据已合并 / ORDER_BUSY 单据正在换仓或被占用 / WAREHOUSE_UNSUPPORTED 仓库不支持撤单或改单 / WAREHOUSE_DISCONNECTED 联系不上仓库 / DEADLINE_PASSED 已过发货时限没人确认 / WAREHOUSE_REFUSED 仓库没接受。已拒绝：ORDER_NOT_FOUND 没有这张单 / ORDER_FROM_SALES_ORDER 销售订单派出 / ORDER_FROM_WAREHOUSE 仓库自建 / ORDER_FROM_OTHER_DOCUMENT 调拨或采购退货派出 / ORDER_CANCELLED 单据已取消 / ORDER_FINISHED 单据已发完或关闭 / REJECTED_BY_OPERATOR 人工拒绝。两种都可能：PROCESSING_FAILED 处理时出错 |
| `reason_msg` | character varying | 原因说明，存消息引用，按读取者语言翻译 |
| `settled_at` | timestamp without time zone | 得出结论（已生效、无需处理、已拒绝）的时刻（UTC） |
| `settled_by` | character varying | 人工标记已处理或拒绝时的操作人；系统自动得出结论的为空 |
| `settled_note` | character varying | 人工标记已处理时的说明或拒绝原因原文；拒绝原因会回推给提交方 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## outbound_order_claim

原生单未拣占用认领清单。一行 = 某 (仓, 商品) 下某开放 WMS_DIRECT 单的当前认领；contribution 为上次计入 wms_direct_unpicked 桶的派生贡献量，整量 set 语义收敛，桶列 = Σ 活行 contribution。可由带 external_order_no 的 WMS_DIRECT_UNPICKED 分录重建。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `location_id` | bigint | OMS location.id（维度之一） |
| `external_item_id` | character varying | inventory 维度商品编号（例 ITEM-10079941），由 warehouseSku 反查而来 |
| `external_order_no` | character varying | 该单三方单号（DN，可空）。建单入场时为空、随快照回填单调更新；仅用于按单连接已拣镜像 wms_order_reserved_balance。 |
| `ordered_qty` | numeric | 该单该商品订购量（base UOM），来自 outbound 行 quantity |
| `shipped_qty` | numeric | 该单该商品已发量（base UOM），来自 outbound 行 shipped_quantity |
| `contribution` | numeric | 上次计入 oms_allocated 桶的派生贡献量，逐单差额分录以此为基准。仓库没报过已发量时 = max(ordered_qty − shipped_qty − picked_qty, 0)；报过时 = max(ordered_qty − max(shipped_qty, warehouse_shipped_qty + picked_qty), 0) |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `outbound_order_id` | bigint | OMS 出库单主键（占用归因键，维度之一）。下发单 / 手工单 / 原生镜像单统一以主键归因。 |
| `picked_qty` | numeric | 该单该 key 已拣量快照（base UOM，取 wms_order_reserved_balance 镜像）。贡献量 = max(ordered_qty − shipped_qty − picked_qty, 0) 的已拣分量；支持 key 级增量收敛与按分量差拆账本分录。 |
| `order_no` | character varying | OMS 出库单号（冗余自 outbound_order.order_no）。账本分录归因兜底：external_order_no 未回填时分录按它归因。 |
| `warehouse_shipped_qty` | numeric | 仓库说的该单该商品累计已发量（base UOM），已和在仓量一起入账；空 = 仓库没报过这张单 |
| `warehouse_reported_shipped_qty` | numeric | 仓库最近一次报来的累计已发量（base UOM），收下库存推送时写，入账时抄进 warehouse_shipped_qty；两列不同 = 收下了还没入账 |

## outbound_order_attachment

出库单附件：提单与装箱单，出库单下发到仓库后逐份推送为仓库出库单的客户文件

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 附件主键（雪花），推送到仓库时以 ATT-{id} 作为仓库侧稳定键 |
| `outbound_order_id` | bigint | 所属出库单 ID（outbound_order.id）；合并时随行挪到主单，拆开合并时挪回原单 |
| `document_type` | character varying | 附件类型：BOL 提单 / PACKING_LIST 装箱单 |
| `file_id` | bigint | 文件 ID（oms_file.id），只收 PDF、不超过 10MB；换仓复制出的附件与原附件共用同一文件 |
| `file_name` | character varying | 上传时的文件名快照，例：bol-OB-20261018-00001.pdf |
| `push_status` | character varying | 推送状态：空 不再推送（出库单已到终态）/ PENDING 待推送（等下发或排队中）/ PUSHED 已推送 / FAILED 推送失败（原因见 push_error，可重推）/ NOT_SUPPORTED 仓库不支持 / REMOVING 已删除、待从仓库撤下 |
| `push_error` | character varying | 最近一次推送或撤下失败的原因（受控消息引用，读取时按语言翻译）；成功后清空 |
| `pushed_at` | timestamp without time zone | 最近一次推送成功的时刻（UTC） |
| `push_installation_code` | character varying | 推送时使用的仓库插件安装实例编码，撤下时沿用；未推送过为空 |
| `external_document_id` | character varying | 仓库侧客户文件 ID，撤下时据此删除；未推送过为空 |
| `external_order_code` | character varying | 推送时所在的仓库出库单号（例：DN-3674403）；与出库单当前仓库单号不同时需撤下重推 |
| `external_location_code` | character varying | 推送时发货仓的外部编码（location.external_code），撤下时沿用 |
| `merged_from_order_id` | bigint | 合并前所属的原出库单 ID，拆开合并时据此挪回；直接加在主单上或从未合并为空 |
| `create_time` | timestamp without time zone | 创建时间 |
| `update_time` | timestamp without time zone | 更新时间 |
| `deleted` | smallint | 逻辑删除：0 未删除 / 1 已删除 |

## outbound_shipment

发货批次：仓库每回报一次实际发货记一行，不是通知单 notice；仓库重述同一票时旧批次连同明细与包裹软删后重记

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `outbound_order_no` | character varying | 出库单号，关联 outbound_order.order_no |
| `sales_order_no` | character varying | 销售主单号，关联 sales_order.order_no，冗余方便按主单查所有发货 |
| `external_shipment_id` | character varying | WMS 发货单 ID，如 DN-1610764-1，同一出库单可能多次发货，长度对齐 external_order_id 放宽至 128 |
| `external_order_id` | character varying | WMS 出库单 ID，如 DN-1610764，长度放宽至 128 与写入来源 outbound_order.external_code 对齐 |
| `reference_no` | character varying | OMS 创单时传入的 referenceNo，omsId 为 null 时用于反查出库单 |
| `customer_code` | character varying | WMS 客户编码，DC 消息 customer 字段 |
| `facility_code` | character varying | WMS 仓库编码，DC 消息 facility 字段 |
| `carrier_name` | character varying | 仓库回报的承运商名称原值，例 FedEx；归一后的承运商见 oms_carrier_id |
| `carrier_scac` | character varying | 承运商 SCAC 编码（Standard Carrier Alpha Code） |
| `ship_method` | character varying | 运输方式：SP 快递小包 / LTL 零担 / TL 整车 / WILL_CALL 自提；仓库回报未携带时为空 |
| `freight_term` | character varying | 运费条款：PP 预付 / CC 到付，长度放宽至 32 与写入来源 outbound_order.freight_term 对齐 |
| `pro_no` | character varying | LTL 运单号，最常用的物流追踪号 |
| `bol_no` | character varying | 提单号（Bill of Lading） |
| `master_bol_no` | character varying | 主提单号 |
| `load_no` | character varying | 装载批次号 |
| `order_type` | character varying | 订单类型：RG 常规 / TR 调拨 / RT 退货 |
| `sub_order_type` | character varying | 子订单类型，如 D1 |
| `total_qty` | integer | 本批次发货总数量（仓库回报） |
| `total_qty_uom_code` | character varying | 发货总量计量单位编码（Code） |
| `total_weight` | numeric | 本批次总重量（仓库回报），单位见 total_weight_uom |
| `total_weight_uom` | character varying | 总重量单位（仓库回报原值），例 pound、KG |
| `total_carton_qty` | integer | 本批次总箱数（仓库回报） |
| `shipped_at` | timestamp without time zone | 实际发货时间，DC 消息 shipmentTime 毫秒时间戳转 UTC |
| `raw_payload` | jsonb | DC 消息原始 JSON 快照，用于审计和重放 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `outbound_order_id` | bigint | 所属出库单 ID，关联 outbound_order.id；反查不到时留空，outbound_order_no 降为冗余显示列 |
| `provider_app_installation_id` | bigint | 回写来源插件安装 ID，幂等键三段之一（merchant_id + provider_app_installation_id + external_shipment_id），如 201 |
| `oms_carrier_id` | bigint | 归一后的 OMS 主承运商 carrier.id（逻辑外键，可空）；发货回报入账时由承运商识别器按仓库报的编码、名称、SCAC 认出写入（认不出自动建），分不清时留空且不阻断入账。仓库原码仍在 carrier_name / carrier_scac |
| `tracking_number` | character varying | 整票运单号：发货回报命令携带的 trackingNumber，一次发货回报一票；包裹级子单号在 outbound_shipment_package.tracking_number |
| `equipment_no` | character varying | 装载设备 / 挂车号（EDI 945 W27 装备号槽位），仓库发货确认按 load 补查带回 |
| `total_volume` | numeric | 整票总体积，与 total_volume_uom 配对（EDI 945 W03 体积槽位） |
| `total_volume_uom` | character varying | 总体积单位（如 CF 立方英尺 / CBM 立方米） |
| `raw_payload_digest` | character varying | 本笔发货凭证来源报文的 SHA-256 摘要（64 位小写十六进制），取自受理该报文的回写信封。同票号判重以 content_digest 为准，只有 content_digest 为空的存量凭证才退回比这一列；两侧摘要缺任一则按行数量合计判断 |
| `fulfillment_metadata` | jsonb | 履约回写元数据：carrierCode 原始承运商代码 / trackingUrl 追踪链接 / remark 备注；空表示历史凭证未保存 |
| `ship_notice_no` | character varying | 发货通知编号（出库单号 + -S + 批次序号，如 OB-20260906-00001-S1），历史批次可能为空；仓库重述同一张票、撤销发货后重新发货，都沿用已作废那票的编号，通知单和对接方按编号加修订号认内容 |
| `notice_revision` | integer | 同一发货通知编号下的内容修订号，从 1 开始；仓库重述、人工变更装箱、撤销后重新发货时递增，消息重试不递增 |
| `content_digest` | character varying | 本笔发货凭证业务内容的 SHA-256 摘要（64 位小写十六进制）：发货行、数量、包裹内容、承运与装载信息、发货时间，不含来源原始报文、备注与包裹 SSCC 箱码（WMS 每次查询现生成）。入账时与同票号已有凭证比对：一致视为重复推送走幂等，不一致视为仓库重述了这张票，作废旧笔按新内容重记。空值为该列上线前入账的存量凭证，比对退回 raw_payload_digest |
| `custom_fields` | jsonb | 发货表头动态字段，保留来源键名和值；NULL 表示未启用动态字段记录的旧票，空对象表示已启用但无字段 |
| `delivery_service` | character varying | 实际配送服务（仓库发货确认原值），例：GRND 地面 / UPS_2DA 两日达 / USG 经济件 / GHME 家庭派送；整车零担单仓库常报 unknown |
| `external_load_id` | character varying | 仓库侧装载单 ID 原值（发货票所在的车），例 LOAD-17；小包、仓库未给装载单的为空 |
| `load_id` | bigint | 所属装载单 ID（outbound_load.id）：零担、整车、带装载单的客户自提等按车发运的批次入账时挂上；小包与仓库未给装载单的为空 |
| `origin` | character varying | 批次来源：WMS 仓库回报 / MANUAL 运营人工补录或修正（以人工为准，仓库再回报同一票号不覆盖） |
| `package_qty` | integer | 包装数量，与 package_qty_uom 配对，不计入商品实发量。取仓库报值，人工重建装箱后按托盘数或箱数重算 |
| `package_qty_uom` | character varying | 包装数量单位，例如 PLT 托盘、CTN 箱 |
| `seal_no` | text | 本票封条号，多封条保留仓库原文及分隔符 |
| `equipment_description_code` | character varying | 运输设备描述码，按仓库回传的设备分类记录 |
| `container_type` | character varying | 集装箱箱型，例如 40HQ |
| `booking_no` | character varying | 承运人订舱号 |
| `eta_at` | timestamp without time zone | 预计到达时刻（UTC） |
| `etd_at` | timestamp without time zone | 预计离港时刻（UTC） |
| `packing_code` | character varying | 包装形式代码，独立于商品和包装计量单位 |
| `transport_terms` | character varying | 运输条款，按实际发运约定记录 |
| `transportation_method` | character varying | 运输方式，保留仓库回传的代码 |
| `trade_mode` | character varying | 贸易方式，保留仓库回传的代码 |
| `customs_information` | jsonb | 本票清关信息，含进口商、预计卸货时刻（UTC）、船舶、航次、港口及海关编码 |

## outbound_shipment_line

发货明细表，对应 DC 消息 items[]，订单维度的聚合行

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `outbound_shipment_id` | bigint | 所属发货批次 outbound_shipment.id |
| `outbound_order_no` | character varying | 出库单号，冗余自主表 |
| `sales_order_no` | character varying | 销售主单号，冗余自主表 |
| `line_no` | character varying | DC 消息行号 |
| `po_line_no` | character varying | 来源行号，依次取：出库单行调用方行号（reference_no，V3 兼容导入的 EDI 940 LX01）、出库单行来源行号（external_po_line_no，渠道下发单是渠道订单行 ID，仓库直建单由快照回填）、仓库回报的 poLineNo；V3 兼容发货确认原样输出为 poLineNo |
| `item_id` | character varying | WMS 商品 ID / SKU，留痕用，长度放宽至 128（与写入来源 outbound_order_line.sku 对齐） |
| `item_name` | character varying | 商品名称（仓库回报原值），例 auto_product6 |
| `uom_code` | character varying | 发货明细行单位编码（Code，仓库回报原样落库；itemWMS 口径为仓库单位标识如 CS6.0） |
| `upc` | character varying | 商品条码 |
| `order_qty` | integer | 订单数量 |
| `shipped_qty` | integer | 实际发货数量 |
| `difference_qty` | integer | 差异数量，不为 0 时表示短发或超发 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `outbound_order_line_id` | bigint | 关联的出库单行主键；发货入账时由行归一结果写入，是按行汇总已发量的唯一依据。历史行按（出库单号，商品编码）回填，商品编码在单内不唯一时留空 |
| `uom_name` | character varying | 发货明细行单位展示名（Name，仅显示，不参与匹配/判定；仓库回报原样落库） |
| `custom_fields` | jsonb | 发货商品行动态字段，保留来源键名和值；旧票为空，新票无字段时保存空对象 |
| `shipped_base_qty` | numeric | 基础单位实发量，例 发 2 箱、每箱 12 件时为 24；仓库报了用仓库的，没报由 OMS 折算，折不出为空 |
| `base_uom` | character varying | shipped_base_qty 的单位名，例 EA；仓库没报且单位字典没标基础单位时为空 |

## outbound_shipment_package

发货包裹表（托盘 / 箱通用容器），parent_package_id 自引用承载托盘嵌套箱层级

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `outbound_shipment_id` | bigint | 所属发货批次 outbound_shipment.id |
| `outbound_order_no` | character varying | 出库单号，冗余自主表，例 OB-20260506-00001 |
| `sales_order_no` | character varying | 销售主单号，冗余自主表，例 SO-20260506-00001 |
| `parent_package_id` | bigint | 父包裹 ID，自引用 outbound_shipment_package.id；顶层容器为 NULL（无 FK 约束，应用层维护） |
| `type` | character varying | 容器类型：PALLET 托盘 / CARTON 箱；预留 TOTE 周转箱 / CONTAINER 集装箱 |
| `package_no` | character varying | WMS 容器号（原 pallet_id 语义），例 CLP-9011250 / CTN-0001 |
| `package_lp` | character varying | 容器 License Plate 编码 |
| `sscc` | character varying | SSCC-18 序列货运容器代码（GS1，18 位数字），EDI 856 / 物流标签用 |
| `tracking_number` | character varying | 包裹级运单号（B2C 小包裹一箱一单场景）；整票运单号仍在 outbound_shipment 主表 |
| `weight` | numeric | 容器重量 |
| `weight_uom` | character varying | 重量单位，例 LBS / KG |
| `length` | numeric | 容器长度 |
| `width` | numeric | 容器宽度 |
| `height` | numeric | 容器高度 |
| `dimension_uom` | character varying | 尺寸单位，例 IN / CM |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `origin` | character varying | 包裹来源：WMS 仓库回传 / MANUAL 运营人工补录（发货通知缺托盘时补录的托盘） |
| `shipping_cost` | numeric | 包裹运费（仓库发货确认原值，小包裹买面单的费用），与 shipping_cost_currency 配对；未产生或仓库未报时为空 |
| `shipping_cost_currency` | character varying | 包裹运费币种（ISO 4217，例：USD）；仓库未报币种时为空，表示币种未知 |
| `pallet_type` | character varying | 仓库声明的托盘类型，例如 Slip Sheet |
| `stack` | integer | 托盘堆码层数，保留仓库回报的零值 |
| `carton_qty` | integer | 仓库声明的托盘内箱数，包括 0。仓库未报时为空，页面和通知按实际子箱数派生 |
| `volume` | numeric | 包装体积，保留仓库精度，与 volume_uom 配对 |
| `volume_uom` | character varying | 包装体积单位，例如 cu in、CBM |

## outbound_shipment_package_line

发货包裹明细表，挂在 package 容器下的货物行，含批次 / 序列号

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `outbound_shipment_id` | bigint | 所属发货批次 outbound_shipment.id |
| `outbound_order_no` | character varying | 出库单号，冗余自主表 |
| `sales_order_no` | character varying | 销售主单号，冗余自主表 |
| `package_id` | bigint | 所属包裹 ID，关联 outbound_shipment_package.id（整数外键，替代旧表的 pallet_id 字符串 join） |
| `line_no` | character varying | DC 消息行号 |
| `po_line_no` | character varying | 行参考号 / 行标识，留痕用（与 outbound_shipment_line.po_line_no 对齐 128） |
| `item_id` | character varying | WMS 商品 ID / SKU，留痕用（与 outbound_shipment_line.item_id 对齐 128） |
| `item_name` | character varying | 商品名称（仓库回报原值），例 auto_product6 |
| `uom_code` | character varying | 发货包裹行单位编码（Code，与出库行仓库单位同源） |
| `goods_type` | character varying | 货物品质：GOOD 良品 / DAMAGE 残损 |
| `shipped_qty` | integer | 实际发货数量 |
| `title_id` | character varying | WMS Title ID，货权归属标识 |
| `lot_no` | character varying | 批次号（实发批次） |
| `sn_list` | jsonb | 序列号列表，JSON 数组，序列号管理场景使用 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `uom_name` | character varying | 发货包裹行单位展示名（Name，仅显示，不参与匹配/判定；仓库回报原样落库） |
| `external_line_id` | character varying | 外部仓库出库单行主键（与出库单行 external_line_id 同源，快照通路写入的行主键）；留痕用，不参与行定位。仓库旧版本报文不携带时为 NULL |
| `expiration_date` | date | 实发批次的过期日期（EDI 945 行级 G62*36 槽位），与 lot_no 配对 |
| `custom_fields` | jsonb | 装箱明细动态字段，保留来源键名和值；旧票为空，新票无字段时保存空对象 |

## outbound_merge_rule

出库单自动合并规则：一仓多条按 display_order 升序首命中归属，适用条件 + 合并条件（分组键）+ 停留窗与安全阀 + 数据继承

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `name` | character varying | 规则名，同商户同仓库内唯一 |
| `location_id` | bigint | 所属仓库 location.id（逻辑外键），一条规则一个仓 |
| `display_order` | integer | 同仓内优先级，升序，值越小越先匹配 |
| `apply_when` | jsonb | 适用条件数组（JSONB，元素为 field/op/values 三元组，全部满足才命中）；空数组或 NULL 表示全命中。field 取值：TYPE 出库类型 / SALES_CHANNEL 销售渠道 / PRIORITY 优先级与加急 / SHIP_METHOD 运输方式 / RETAILER 零售商 / INTERNATIONAL 国际单 / ORDER_TAG 订单标签；op 取值：EQ 等于 / IN 在集合内 / NOT_IN 不在集合内 / IS_NULL 为空 / IS_NOT_NULL 非空 |
| `merge_fields` | jsonb | 合并条件字段码数组（JSONB，分组键字典）：CHANNEL 销售渠道 / CARRIER 承运商归一档位 / SHIPPING_OPTION 配送服务归一档位 / PRIORITY 优先级 / PLANNED_DELIVERY_DATE 要求送达日 / EXPECTED_SHIPMENT_DATE 期望发运日 / ORDER_DATE 下单日 / ORDER_TAG 订单标签集合 / RETAILER 零售商；姓名与地址指纹为锁定必选项不入字典 |
| `window_mode` | character varying | 停留窗模式：FIXED_DELAY 固定延迟 / DAILY_CUTOFF 对齐每日截单时点 |
| `window_minutes` | integer | 固定延迟分钟数（FIXED_DELAY 模式用） |
| `cutoff_times` | jsonb | 每日截单时点数组（JSONB，如 ["10:00","14:00"]，DAILY_CUTOFF 模式用），按仓库时区解释；为空默认取仓库自身的截单时间 |
| `safety_lead_minutes` | integer | 安全阀提前量（分钟）：放行时间不晚于 ship_no_later 减去本值，默认 1440（24 小时） |
| `max_orders` | integer | 单张主单最多合并的原单数，默认 10，下限 2 |
| `inherit_policy` | character varying | 主单数据继承总开关：OLDEST 按最早原单 / NEWEST 按最新原单 / CLEAN 置空 |
| `inherit_overrides` | jsonb | 继承分组覆盖（JSONB 对象，组码到策略）：REMARK_ATTACHMENT 备注附件组 / TIME_DATE 时效日期组（仅 OLDEST 或 NEWEST）/ BUSINESS_REFERENCE 业务参考组；空 = 全部跟随总开关，联系方式组固定取最新不可配 |
| `enabled` | smallint | 是否启用：1 启用 / 0 停用 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## outbound_merge_log

出库合并尝试日志：每次真实尝试独立记录结果和当时配置，保留九十天

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 日志主键，每次尝试独立分配 |
| `merge_method` | character varying | 发起方式：MANUAL 手动 / AUTOMATIC 自动 |
| `outcome` | character varying | 尝试结果：SUCCESS 成功 / NOT_MERGED 未合并 / FAILED 失败 |
| `rule_id` | bigint | 当时使用的规则标识，手动合并为空 |
| `rule_name` | character varying | 当时使用的规则名称快照 |
| `rule_snapshot` | jsonb | 当时完整的规则配置，含适用条件、分组字段、等待设置和继承策略 |
| `inherit_policy` | character varying | 当时使用的继承策略：OLDEST 较早订单 / NEWEST 较新订单 / CLEAN 清空 |
| `inherit_overrides` | jsonb | 当时的字段组继承设置，组码到继承策略的映射 |
| `locations` | jsonb | 本次尝试涉及的仓库快照数组，每项为 id 和 name，跨仓失败可含多个仓库 |
| `master_order_id` | bigint | 实际成功生成的主单标识，失败或未合并为空 |
| `master_order_no` | character varying | 实际成功生成的主单单号快照 |
| `candidate_count` | integer | 本次尝试的候选原单数 |
| `included_count` | integer | 本次实际合入主单的原单数 |
| `excluded_count` | integer | 本次因校验不通过而被排除的原单数 |
| `operator` | character varying | 操作人标识，自动任务为 system |
| `reason_code` | character varying | 失败或未合并的原因码 |
| `reason` | text | 可向用户展示的失败或未合并原因 |
| `occurred_at` | timestamp without time zone | 本次尝试结果确定的时刻，按 UTC 保存 |
| `dissolved_at` | timestamp without time zone | 合并主单解散时刻，按 UTC 保存，未解散为空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## outbound_merge_log_candidate

出库合并尝试候选明细：保存全部候选单及其判断依据，随对应日志过期清理

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 候选明细主键 |
| `log_id` | bigint | 所属合并尝试日志标识 |
| `outbound_order_id` | bigint | 本次选中的原出库单标识 |
| `outbound_order_no` | character varying | 原出库单号快照，无法读取时为空 |
| `location_id` | bigint | 候选原单所属仓库标识 |
| `location_name` | character varying | 候选原单所属仓库名称快照 |
| `sales_order_id` | bigint | 关联销售订单标识，无销售来源时为空 |
| `sales_order_no` | character varying | 关联销售订单号快照 |
| `external_code` | character varying | 关联销售订单的渠道单号快照 |
| `outcome` | character varying | 参与结果：INCLUDED 已合入 / EXCLUDED 被排除 / NOT_MERGED 未合入 |
| `reason_code` | character varying | 本候选单被排除或未合入的原因码 |
| `reason` | text | 可向用户展示的原因 |
| `snapshot` | jsonb | 实际校验时的关键字段快照，包含资格、地址及规则判断所需字段 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## outbound_inbound_envelope

出库回写信封主表：发货/状态事件/快照三轴统一留痕，异步消化、失败可重试、可人工处置

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 信封主键（雪花 ID） |
| `report_type` | character varying | 报文类型：SHIPMENT 发货回写 / STATUS_EVENT 状态事件 / SNAPSHOT 整单快照 / ORDER_IMPORT 外部系统出库单导入 / ORDER_CHANGE 外部系统出库单变更 |
| `provider_app_installation_id` | bigint | 来源插件安装实例 id（履约提供方） |
| `installation_code` | character varying | 来源插件安装实例 code（消化时重建调用上下文用） |
| `plugin_code` | character varying | 来源插件 code（如 item-wms，列表筛选展示用） |
| `dn` | character varying | 出库单外部单号（DN，跨三轴分组键：同 DN 的信封按序串行消化）；报文中解析不出时为 NULL |
| `idempotency_key` | character varying | 轴内幂等键：SHIPMENT=externalFulfillmentId\|raw_payload_digest（缀报文摘要，仓库重述同一张票时内容变了即是新信封，不会被已收口的旧信封挡回）；STATUS_EVENT=DN\|eventType\|occurredAt（backfill 报文追加 \|BACKFILL）；SNAPSHOT=DN\|sourceVersion；ORDER_IMPORT=外部单号；ORDER_CHANGE=请求里用来找单的单号，只用来排队，防重看 outbound_order_change；提取失败回退 raw_payload_digest |
| `source_occurred_at` | timestamp without time zone | 来源事件发生时刻（UTC，组内消化排序用）；发货轴报文无 occurredAt，用 shippedAt 代位。裸串与带偏移串均按 UTC 解释，不按仓库时区换算 |
| `source_occurred_zoned` | smallint | 1=上报串自带时区偏移 / 0=裸串；两者均按 UTC 落值，本列仅留痕，不再触发按仓库时区的换算 |
| `raw_payload` | jsonb | 原始回写报文 JSONB 直存（人工重放的数据源）；超过 5MB 的落库后搬到对象存储（见 raw_payload_ref），本列置空 |
| `raw_payload_truncated` | smallint | 1 = 报文超限、只留摘要与字节数，无法处理（历史上超 512KB 的报文，或超过 64MB 硬上限的报文；同一份完整报文重推时补回原文）/ 0 = 完整 |
| `raw_payload_digest` | character varying | 归一化报文的 SHA-256 摘要（幂等键提取失败时的回退幂等键） |
| `payload_bytes` | integer | 原始报文字节数（截断告警与体量观察用） |
| `ingest_status` | character varying | 处理状态：RECEIVED 已受理排队 / PROCESSING 认领中 / PROCESSED 消化成功（可带 warning）/ DUPLICATE_IGNORED 幂等命中忽略 / CANCELLED_IGNORED 已取消缺单忽略 / STALE_IGNORED 版本落后忽略 / PROCESS_FAILED 可重试失败（退避）/ REJECTED 确定性拒绝 / FORCE_RECORDED 人工强制处置（发货轴强制落账 / 状态事件轴强制短装收口） |
| `lease_expire_at` | timestamp without time zone | 认领租约到期时间（UTC）；PROCESSING 行持有，实例崩溃后按到期回收 |
| `retryable` | smallint | 是否还会被重试调度：1=到期后可被重新认领 / 0=退出调度（重试耗尽或已终态） |
| `retry_count` | integer | 已失败重试次数 |
| `max_retry_count` | integer | 重试次数上限（默认 6，指数退避总等待约 61 分钟） |
| `next_retry_at` | timestamp without time zone | 下次重试时间（UTC，指数退避 1min×2^n 封顶 30min） |
| `reject_reason_code` | character varying | 拒绝/失败原因码（如 ORDER_TERMINAL / QTY_EXCEEDED / ORDER_NOT_YET_PRESENT / DN_MISSING） |
| `reject_reason_msg` | character varying | 拒绝/失败原因描述（截断至 1024 字符） |
| `warning_detail` | jsonb | 消化成功但有告警的明细（JSON 数组，如发货台账已落但状态推进失败） |
| `processed_at` | timestamp without time zone | 到达终态的时刻（UTC） |
| `outbound_order_id` | bigint | 命中的出库单 id（消化成功后回填；单不存在的失败态为空） |
| `force_recorded_by` | character varying | 人工强制处置操作人（用户 id） |
| `force_recorded_reason` | character varying | 人工强制处置理由（必填） |
| `force_recorded_at` | timestamp without time zone | 人工强制处置时刻（UTC） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `facility_code` | character varying | 插件上报的仓库码原值（OMS 口径，= location.external_code）。解析失败时供人工补码重放与排查 |
| `location_id` | bigint | 接收段按 (installation_code, facility_code) 解析出的 OMS 仓库 ID。分组串行与出库单定位的权威键；解析不到为空，消化段拒收留痕 |
| `manual_correction` | jsonb | 人工行级修正（仅发货轴）。只存被修正的行，lineIndex 是原始报文 lines 数组下标，两种互斥形态：归属修正 {"lines":[{"lineIndex":0,"outboundOrderLineId":"…","quantity":10}]}（quantity 为按归属行单位换算后的数量，单位由消化段自动对齐归属行）；忽略 {"lines":[{"lineIndex":2,"ignored":true}]}（该行不入台账）。消化重放时与 raw_payload 叠加生效；为空表示无修正 |
| `corrected_by` | character varying | 人工修正操作人（用户 id） |
| `corrected_reason` | character varying | 人工修正理由（保存修正必填） |
| `corrected_at` | timestamp without time zone | 人工修正时刻（UTC），重复修正时刷新 |
| `raw_payload_ref` | character varying | 超过 5MB 的原始回写报文在对象存储上的 key（bucket 内相对路径，按信封 id + 报文摘要命名，一个对象只归一行）；报文直存在 raw_payload 时为空 |
| `lifecycle_status` | character varying | 报文带的生命周期信号：OPEN 开放中 / ON_HOLD 挂起 / EXCEPTION 仓内作业异常 / COMPLETED 已全量发货 / CLOSED_SHORT 短装关闭 / CANCELLED 已取消；报文没带、认不出或本列上线前落库时为空。随报文一起刷新 |
| `legacy_shipment_payload_digest` | character varying | 发货报文移除三层 customFields 后的接收时摘要，用于旧票判重；在 JSONB 重排键之前计算 |

## reassignment

换仓单：把一张出库单或入库单从原仓换到目标仓，记录撤原仓、建新单、下发新仓的进度

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `type` | character varying | 换仓类型：OUTBOUND 出库换仓 / INBOUND 入库换仓 |
| `reassignment_no` | character varying | 换仓单号，同商户内唯一：出库 RA-yyyyMMdd-NNNNN，入库 RI-yyyyMMdd-NNNNN |
| `source_order_id` | bigint | 被换仓的原单：出库为 outbound_order.id，入库为 inbound_order.id |
| `fulfillment_order_id` | bigint | 原出库单的来源履约单 fulfillment_order.id；手工出库单和入库换仓为空 |
| `from_location_id` | bigint | 原仓 location.id，建单时从原单取，之后不变 |
| `to_location_id` | bigint | 目标仓 location.id，新单建出来之前可以改派 |
| `new_order_id` | bigint | 目标仓的新单：出库为 outbound_order.id，入库为 inbound_order.id；建单成功即回填，下发失败时也保留 |
| `batch_no` | character varying | 批次号，同一次发起的多张换仓单相同；单张发起也生成 |
| `status` | character varying | 换仓单状态：PENDING 待执行 / CANCELLING 撤原仓中 / DISPATCHING 新仓下发中 / COMPLETED 已完成 / FAILED 已失败（停住等重试）/ VOIDED 已作废 |
| `reason` | character varying | 换仓原因：LOCATION_DISABLED 仓库停用 / CUSTOMER_REQUEST 客户要求 / OTHER 其他；仅出库 INSUFFICIENT_STOCK 原仓缺货 / LEAD_TIME 时效优化 / SHIPPING_COST 运费优化；仅入库 CAPACITY_LIMIT 原仓收不下 / WRONG_LOCATION 仓库选错 / BUSINESS_SCHEDULING 业务调度 |
| `remark` | character varying | 运营备注，自由文本 |
| `source_cancelled_at` | timestamp without time zone | 仅入库：确认原仓不会再收这张单的时刻（UTC）；有值时重试不再通知原仓撤单，直接建新单 |
| `failure_policy` | character varying | 失败处理规则：MANUAL 停住等人工 / AUTO_RETRY 新仓下发失败自动重试（上限 3 次），撤原仓失败不自动重试 |
| `failed_phase` | character varying | 仅出库：失败发生在哪个阶段，CANCELLING 撤原仓 / DISPATCHING 新仓下发，重试从这个阶段接着走；未失败为空 |
| `fail_code` | character varying | 仅入库，失败分类：PRECHECK_FAILED 检查没通过，原单没动 / SOURCE_CONFIRMATION_REQUIRED 要先确认原仓不会再收 / SOURCE_CANCEL_REJECTED 原仓拒绝撤单 / SOURCE_CANCEL_UNKNOWN 不知道原仓撤没撤 / REPLACE_FAILED 原仓不会再收，但新单没建出来 / DISPATCH_FAILED 新单已建好，新仓没接单 / EXTERNAL_CODE_PENDING 新仓已接单，仓库单号没记上；未失败为空 |
| `fail_reason` | character varying | 失败原因，存受控消息键与参数，读取时按语言翻译；未失败为空 |
| `last_failed_at` | timestamp without time zone | 最近一次失败时刻（UTC），自动重试按它加 5 / 15 / 60 分钟 |
| `retry_count` | integer | 已重试次数，人工重试与自动重试共用，自动重试上限 3 次 |
| `force_create` | smallint | 仅出库：是否跳过目标仓可用库存检查强制创建，1 强制 / 0 不强制；入库恒为 0 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## notice

通知单：单据发生约定的业务事实后按约定生成、冻结内容并推给对接系统，记推送、接收方处理结果与下游送达。出库方向有发货确认（回给下单方）与预先发货通知（发给零售商），入库方向有收货确认（回给下单方）

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `notice_no` | character varying | 通知单号，SN-yyyyMMdd-NNNNN，同一商户下唯一，例：SN-20261019-00001 |
| `notice_type` | character varying | 通知类型：SHIPMENT_CONFIRMATION 发货确认，回给下发出库单的外部系统，一张出库单一张 / ADVANCE_SHIP_NOTICE 预先发货通知（ASN），发给零售商，按零售商约定的汇总方式一车、一车里的一个采购单、一张出库单或一个采购单各一张 / RECEIPT_CONFIRMATION 收货确认，入库单收完或短收关单后回给对接系统，一张入库单一张 |
| `send_timing` | character varying | 发送时机或汇总方式，生成时取自约定。发货确认：EACH_SHIPMENT 每次发货，一个发货批次一张 / ORDER_COMPLETE 整单发完，一张出库单一张、含全部批次；预先发货通知：BY_LOAD 每车一张 / BY_PO 每车每个采购单一张 / BY_DN 每张出库单一张 / BY_PO_ACROSS_LOADS 每个采购单跨车一张；收货确认：RECEIPT_COMPLETE 入库单收完或短收关单后一张 / RECEIVE_TASK_COMPLETE 仓库按收货任务分次出收货确认，每个收货任务一张 |
| `retailer_id` | bigint | 零售商 ID（retailer.id），生成时单据关联的零售商；单据没挂零售商的为空，收货确认恒为空 |
| `version_no` | integer | 内容版本号，首版 1；所含发货批次被仓库更正或补录托盘后加 1 |
| `content` | jsonb | 当前版本的通知内容，发出时冻结，结构按通知类型：发货确认是出库单表头、行与所含发货批次的完整凭证；预先发货通知另含装载单与零售商；收货确认是入库单表头与各行的预期量、实收量、单位、批次与品质。等待、挂起、不发送的预先发货通知为空 |
| `fact_revisions` | jsonb | 当前版本所含业务事实及其修订号，形如 {"OB-20261019-00001-S1": 2}；出库方向是发货批次号 → 批次修订号，仓库出的收货确认是仓库收货单号（按收货任务分次出时加 / 收货任务号）→ 修订号，修订号变大或有了新的事实时出新版本。OMS 自己出的收货确认为空对象，按冻结内容有没有变判定出新版本 |
| `push_count` | integer | 已推送次数：首版、每个新版本和每次人工重发各推一次；推送中点重发是让这一次立即重试，不计新的一次 |
| `push_status` | character varying | 最近一次推送的状态，有多个接收方时取最需要关注的：PENDING 推送中 / FAILED 推送失败，多次重试仍未送达 / PROCESSING_FAILED 接收方处理失败 / RECEIVED 已接收，等接收方回报处理结果 / PROCESSED 已处理 / NO_RECIPIENT 没有接收方，没有应用订阅装运通知 |
| `last_pushed_at` | timestamp without time zone | 最近一次推送时刻（UTC） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `issue_status` | character varying | 发出状态：WAITING 等待数据，车上单据或发货批次还没到齐 / HELD 挂起，检查不通过待人工放行 / ISSUED 已发出 / CANCELLED 不发送，人工决定不发；发货确认与收货确认生成即发出，恒为 ISSUED |
| `issue_status_at` | timestamp without time zone | 进入当前发出状态的时刻（UTC） |
| `wait_deadline_at` | timestamp without time zone | 等待截止时刻（UTC），进入等待时按零售商的等待超时算出；过了仍未到齐即列入需处理；不在等待时为空 |
| `hold_reasons` | jsonb | 等待或挂起的原因，形如 [{"code": "PO_SPLIT", "message": 受控消息引用}]；code 取值：ORDER_NOT_FOUND 车上单据在 OMS 找不到 / SHIPMENT_NOT_REPORTED 发货批次未到 / PO_MISSING 缺采购单号 / PO_SPLIT 采购单未合车 / SHIP_TO_MISMATCH 收货地址不一致 / ORDER_NOT_COMPLETE 出库单还没发完（以单据为锚点的汇总方式才有）；已发出时为空，不发送的保留不发送时的原因 |
| `released_by` | character varying | 人工放行的操作人；自动发出的为空 |
| `release_note` | character varying | 人工放行时填写的说明 |
| `last_sent_payload` | text | 最近一次实际发送的完整标准载荷 JSON 文本，仅实际发送时覆盖 |
| `last_sent_event_id` | character varying | 最近一次实际发送的事件 ID |
| `last_sent_event_type` | character varying | 最近一次实际发送的标准事件类型 |
| `last_sent_version_no` | integer | 最近一次实际发送的内容版本号，静默修订不更新 |
| `downstream_status` | character varying | 最近一次推送的下游送达状态，有多个接收方时：有一个报失败即为失败，否则有一个报送达即为送达：NOT_REPORTED 未回报 / DELIVERED 已送达 / FAILED 送达失败 |
| `advance_ship_notice_order_sources_snapshot` | jsonb | 预先发货通知创建时冻结的出库来源白名单（JSON 字符串数组）：MANUAL 手工创建 / API 接口创建 / EDI 电子数据交换 / SALES 销售履约 / WAREHOUSE 仓库直建 / TRANSFER 调拨 / PURCHASE_RETURN 采购退货；仅用于 ASN，NULL 或空数组表示创建时不限制，历史行 NULL 按不限制处理 |
| `anchor_type` | character varying | 锚点类型，通知单挂在哪种单据上：OUTBOUND_ORDER 出库单（发货确认、按出库单汇总的预先发货通知） / OUTBOUND_LOAD 装载单（按车汇总的预先发货通知） / RETAILER_PO 零售商采购单（按采购单跨车汇总的预先发货通知，没有主键） / INBOUND_ORDER 入库单（收货确认） |
| `anchor_id` | bigint | 锚点单据主键：出库单为 outbound_order.id，装载单为 outbound_load.id，入库单为 inbound_order.id；零售商采购单没有主键，为空。例：1890000000000000100 |
| `anchor_no` | character varying | 锚点单号快照：出库单号、装载号、采购单号或入库单号；锚点没有主键时（零售商采购单）唯一约束按它认锚点。例：OB-20261019-00001 |
| `group_no` | character varying | 分组值，同一锚点下再按什么拆成多张单：每次发货的发货确认为发货批次号（出库单号 + -S + 批次序号），每车每个采购单的预先发货通知为采购单号，仓库按收货任务分次出的收货确认为收货任务号；不拆为空。例：OB-20261019-00001-S1 |
| `attention_reason` | character varying | 待处理原因，空表示不需要人处理：HELD 挂起待放行 / WAIT_OVERDUE 等待超时 / PUSH_FAILED 推送失败 / PROCESSING_FAILED 接收方处理失败 / DOWNSTREAM_FAILED 下游送达失败；同时命中多项时按此顺序取第一项 |
| `attention_at` | timestamp without time zone | 进入当前待处理原因的时刻（UTC）；不待处理时为空 |
| `attention_ignored_at` | timestamp without time zone | 人工忽略当前待处理的时刻（UTC）；未忽略为空，原因变化时清空 |
| `attention_ignored_by` | character varying | 人工忽略的操作人；未忽略为空，原因变化时清空 |
| `attention_ignore_note` | character varying | 人工忽略时填写的说明，可空；原因变化时清空 |

## notice_push

通知单推送记录：每推一次，给每个接收方（订阅了这种通知的应用）各记一条，记送达情况、接收方回报的处理结果与下游送达

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `notice_id` | bigint | 通知单 ID（notice.id） |
| `push_seq` | integer | 第几次推送，首版为 1，与通知单 push_count 对应 |
| `push_reason` | character varying | 推送原因：FIRST 首版 / REVISION 出了新版本 / RESEND 人工重发，内容与版本号不变 |
| `version_no` | integer | 这次推送的内容版本号 |
| `event_id` | character varying | webhook 事件 ID（webhook_delivery.event_id），每推一次换一个 |
| `installation_id` | bigint | 接收方应用安装实例 ID（plugin_installation.id） |
| `status` | character varying | 推送状态：PENDING 推送中，含等待重试 / FAILED 推送失败，多次重试仍未送达 / RECEIVED 已接收，等接收方回报处理结果 / PROCESSED 已处理 / PROCESSING_FAILED 接收方处理失败 |
| `attempt_count` | integer | 已投递次数，含重试；等待重试、送达、推送失败时回填 |
| `http_status` | integer | 最近一次投递的 HTTP 状态码，没有收到响应时为空 |
| `message` | character varying | 接收方回报的说明，或等待重试、推送失败的原因 |
| `delivered_at` | timestamp without time zone | 送达时刻（UTC），即接收方返回 2xx 的时刻 |
| `result_at` | timestamp without time zone | 接收方回报处理结果（已处理 / 处理失败）的时刻（UTC） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `delivery_cancelled` | boolean | 接收配置删除后取消的未送达通知，不再接受回执 |
| `webhook_delivery_id` | bigint | 对应的稳定通知投递单编号 |
| `webhook_target_id` | bigint | 接收配置编号，普通插件为空 |
| `downstream_status` | character varying | 下游送达状态，由对接系统经接口回报，以最后一次为准：NOT_REPORTED 未回报 / DELIVERED 已送达 / FAILED 送达失败 |
| `downstream_reason` | character varying | 对接系统回报下游送达时附带的原因（原文），如送达失败的原因；可选，成功失败都可带，超过 512 字截断 |
| `downstream_evidence` | text | 对接系统回报下游送达时附带的证据（原文，完整保存不截断），如回执编号、链接或整份 X12 回执文件；可选，成功失败都可带，最长 5000000 字符 |
| `downstream_evidence_length` | integer | 下游送达证据的字符数，页面据此决定直接显示还是只显示预览；没有证据时为空 |
| `downstream_reported_at` | timestamp without time zone | OMS 收到最近一次下游送达回报的时刻（UTC），未回报时为空 |
| `downstream_occurred_at` | timestamp without time zone | 对接系统给出的下游实际送达或失败的时刻（UTC），对接系统没给时为空 |

## notice_document

通知单所含单据：发货确认是它的出库单，收货确认是它的入库单；预先发货通知是一车（或一个采购单）里汇总的各张出库单，发出前每次判定整体替换、发出后随内容一起换；合并发货的记合并前的各张原单

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `notice_id` | bigint | 通知单 ID（notice.id） |
| `document_id` | bigint | 单据 ID：出库单为 outbound_order.id，入库单为 inbound_order.id |
| `document_no` | character varying | 单据号快照，例：OB-20261023-00007 / IB-20261119-00001 |
| `external_code` | character varying | 仓库单号快照：出库单是装车的仓库单号，合并发货的原单取主单的，例：DN-145；入库单是仓库收货单号，例：RN-252493 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `document_type` | character varying | 单据类型：OUTBOUND_ORDER 出库单 / INBOUND_ORDER 入库单 |

## notice_setting

通知单的商户级设置，一个商户每种通知类型一行：开没开、发送时机、哪些来源和类型的单据能出、内容更正后是否重发；商户没有行等同于没开。收货确认只按这份出；发货确认是零售商约定的默认，出库单没挂零售商或零售商时机留空时按这份

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `enabled` | boolean | 是否出这种通知：TRUE 出 / FALSE 不出。收货确认是入库单收完或短收关单后出一张；发货确认按发送时机出 |
| `order_sources` | jsonb | 允许新出通知的单据来源（JSONB 字符串数组），取值按通知类型：收货确认是入库单来源 API 接口导入 / MANUAL 页面手工建或 Excel 导入 / WAREHOUSE 仓库直建 / TRANSFER 调拨 / PURCHASE 采购 / AFTER_SALES 售后退货；发货确认是出库原单来源 MANUAL 手工创建 / API 接口创建 / EDI 电子数据交换 / SALES 销售履约 / WAREHOUSE 仓库直建 / TRANSFER 调拨 / PURCHASE_RETURN 采购退货；NULL 或空数组表示不限制，例：["API"] |
| `resend_on_revision` | boolean | 内容更正后是否重发：TRUE 已出的单出了新版本就自动再推一次 / FALSE 新版本只留存，需要时人工重发 |
| `enabled_at` | timestamp without time zone | 设置的生效起点（UTC）：开关由关变开、或开着时改了发送时机、来源或要发的类型时记为当时，其余保存不变；自动出单与对账只认这之后才收完（收货确认）或发货（发货确认）的单，从没打开过为空 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `notice_type` | character varying | 通知类型：RECEIPT_CONFIRMATION 收货确认 / SHIPMENT_CONFIRMATION 发货确认 |
| `send_timing` | character varying | 发送时机：发货确认 EACH_SHIPMENT 每次发货，仓库每回报一个发货批次出一张 / ORDER_COMPLETE 整单发完，出库单发完后出一张，打开时必填；收货确认只有一种时机，为空 |
| `order_types` | jsonb | 允许新出通知的单据类型（JSONB 字符串数组），取值按通知类型：收货确认是入库单收货分类，内置值 PURCHASE 采购收货 / TRANSFER 调拨收货 / RETURN 退货收货 / MATERIAL_PURCHASE 物料采购 / ASSEMBLY 组装收货 / INVENTORY_RECEIPT 库存收货 / CUSTOMER_TRANSFER 客户转入 / OTHER 其他，另可填仓库直建单上的自动值（如 TRANSLOAD）；发货确认是出库类型，内置值 SALES 销售出库 / TRANSFER 调拨出库 / PURCHASE_RETURN 采购退货出库 / TITLE_TRANSFER 所有权转移 / TRANSLOAD 转运 / DIRECT_SHIP_TO_FACILITY 直送仓库 / OTHER 其他出库，另可填仓库直建单上的自动值，只作用于按商户默认出的单。只拦新出通知，已出的单照常出新版本；NULL 或空数组表示不限制，例：["PURCHASE","TRANSFER"] |

## outbound_load

装载单：从仓库开走的一辆车。车上第一个发货批次到达时建立，仓库关车上报后补齐车级字段；车上有哪些批次以 outbound_shipment.load_id 为准

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `plugin_installation_id` | bigint | 上报的仓储应用安装实例 ID（plugin_installation.id） |
| `location_id` | bigint | 发货仓库 ID（location.id） |
| `external_id` | character varying | 仓库侧装载单 ID，例 LOAD-17 |
| `load_no` | character varying | 装载号，与发货批次上的装载号一致，例 TF-AAFES-1023122030 |
| `load_type` | character varying | 装载方式，仓库原值，例 LTL / TL |
| `status` | character varying | 仓库侧装载单状态原值；只有 SHIPPED 已发运的车才判定预先发货通知。为空表示仓库还没上报这辆车 |
| `master_bol_no` | character varying | 主提单号，例 00079181000120001 |
| `pro_no` | character varying | PRO 号（承运商运单号），例 PRO-1023122030 |
| `carrier_name` | character varying | 承运商名称，仓库原值，例 FedEx Freight Economy |
| `carrier_scac` | character varying | 承运商 SCAC 码，仓库未给时为空，例 FXNL |
| `trailer_no` | character varying | 拖车号 |
| `equipment_no` | character varying | 车辆 / 集装箱设备号 |
| `freight_term` | character varying | 运费条款，仓库原值，例 PP 预付 / CC 到付 |
| `retailer_authorization_no` | character varying | 零售商授权号（发运参考号，如 Amazon ARN），仓库未给时为空 |
| `shipped_at` | timestamp without time zone | 发运时刻（UTC），取仓库关车时刻 |
| `orders` | jsonb | 仓库上报的车上单据清单，原样留痕：[{"externalOrderNo": 仓库出库单号, "omsOrderNo": OMS 出库单号（仓库手工单为空）, "purchaseOrderNo": 采购单号, "status": 仓库侧状态, "bolNo": 提单号}]；用于发现车上有 OMS 找不到的单据。为空表示仓库还没上报 |
| `external_updated_at` | timestamp without time zone | 仓库侧装载单最后更新时刻（UTC）；上报的值比它旧时视为过期报文，不覆盖 |
| `reported_at` | timestamp without time zone | 最近一次仓库上报时刻（UTC）；为空表示只由发货批次建立、仓库还没上报 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
