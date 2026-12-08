# 报关表结构参考

> 由 scripts/gen-ai-sql-skill.sh 从 information_schema 生成，勿手改。

字段说明含枚举取值。租户/商户/审计操作人/乐观锁版本列已隐去（tenant_id、merchant_id 系统自动注入，不要写进 SQL）。

## customs_declaration

报关单表：货代插件同步进来的进口报关单（美国海关 entry），一张报关单一行。数据照来源原样保存、OMS 里只读，每次同步整张覆盖；按商户 + 插件 + 来源报关单标识认单，插件卸载重装后推来的还是原来那张

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键，雪花 ID |
| `plugin_code` | character varying | 同步这张报关单的插件代码，参与认单。例：cubeship |
| `installation_code` | character varying | 最近一次推送这张报关单的插件实例编码。例：inst_cubeship_a1b2c3d4 |
| `external_id` | character varying | 来源系统里的报关单标识。例：3e5bb3a7-49ea-4981-8187-35fcacd13337 |
| `declaration_no` | character varying | 报关单号（美国海关 entry number：报关行代码-流水号-校验位）。例：82G-0101679-0 |
| `declaration_date` | date | 申报日期，美国海关的 entry date，是日期不是时刻。例：2026-06-18 |
| `entry_type` | character varying | 报关类型，美国海关 entry type 代码：01 一般消费进口 / 11 非正式报关 / 21 进保税仓 等，照来源原值。例：01 |
| `transport_mode` | character varying | 运输方式标准值：OCEAN 海运 / AIR 空运 / ROAD 陆运 / RAIL 铁路 / MAIL 邮寄 / OTHER 其他；来源没给为空。例：OCEAN |
| `customs_mode_code` | character varying | 海关运输方式代码原值（美国海关 mode of transportation：10 海运非集装箱 / 11 海运集装箱 / 20、21 铁路 / 30、31 卡车 / 40、41 空运 等）。例：11 |
| `customs_mode_name` | character varying | 海关运输方式的名称，来源原文。例：Vessel Containerized |
| `importer_name` | character varying | 进口商（importer of record）名称，来源原文。例：ADOORN LLC |
| `importer_tax_id` | character varying | 进口商税号（importer number，美国多为 IRS 号加两位后缀）。例：85-067990200 |
| `broker_code` | character varying | 报关行代码，来源原值。例：JFS |
| `broker_file_no` | character varying | 报关行档案号。例：0101679 |
| `port_of_entry_code` | character varying | 入境口岸，美国海关 Schedule D 口岸代码（4 位）。例：1703 |
| `port_of_unlading_code` | character varying | 卸货口岸，美国海关 Schedule D 口岸代码（4 位）。例：1703 |
| `port_of_lading_code` | character varying | 外国装货港，美国海关 Schedule K 港口代码（5 位）。例：55206 |
| `carrier_scac` | character varying | 承运人代码（SCAC）。例：WHLC |
| `vessel_name` | character varying | 船名；非海运为空。例：WAN HAI A10 |
| `master_bill_scac` | character varying | 主提单（MBL）签发人的 SCAC。例：WHLC |
| `master_bill_no` | character varying | 主提单号（MBL），不含 SCAC 前缀；空运为主运单号。例：039GX40070 |
| `house_bill_scac` | character varying | 分提单（HBL）签发人的 SCAC。例：CCQR |
| `house_bill_no` | character varying | 分提单号（HBL）；空运为分运单号。例：SSGNS2607829 |
| `firms_location` | character varying | 货物所在地（FIRMS 代码对应的场站名称），来源原文。例：GARDEN CITY TER 50-53 61-62 |
| `gross_weight_kg` | numeric | 毛重，公斤。例：10542 |
| `currency` | character varying | 金额币种，ISO 4217；表头和明细的金额都是这个币种。例：USD |
| `total_entered_value` | numeric | 货值合计（申报货值），来源原值。例：31720.15 |
| `total_duty` | numeric | 关税合计，来源原值。例：8991.00 |
| `total_surcharge` | numeric | 附加费合计，照来源原值保存：CubeShip 把每个申报行分摊的 MPF、HMF 按 HTS 行重复累加，会比 MPF 加 HMF 大。例：448.14 |
| `mpf_fee` | numeric | 货物处理费（merchandise processing fee）。例：109.88 |
| `hmf_fee` | numeric | 港口维护费（harbor maintenance fee）；空运、陆运为 0 或空。例：39.65 |
| `bond_type` | character varying | 担保类型代码：8 连续担保 / 9 单次担保 / 0 免担保，照来源原值。例：8 |
| `surety_code` | character varying | 担保公司代码（surety code）。例：054 |
| `customer_reference_no` | character varying | 客户参考号，来源原文，常写着采购单号。例：PO2022-SS1191+PO2024-SS1195 UNIS Chicago |
| `data_source` | character varying | 来源系统里的报关数据来源，原文。例：NetCHB |
| `last_synced_at` | timestamp without time zone | 插件从来源读到这份数据的时刻（UTC）；比它旧的推送不覆盖 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## customs_declaration_line

报关单明细表：一个 HTS 编码一行，照来源原样。一个申报行（7501 行）常有两三个 HTS 编码（主税号加 99 章附加税号），货值只记在主税号那行。金额币种见表头 currency。同步时整组替换

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键，雪花 ID |
| `declaration_id` | bigint | 所属报关单，customs_declaration.id |
| `sequence` | integer | 在这张报关单里的顺序，按来源给的顺序，从 1 开始 |
| `entry_line_no` | integer | 申报行号，即 CBP 7501 表上的行号。例：1 |
| `invoice_line_no` | integer | 发票行号，来源原值。例：1 |
| `commercial_invoice_no` | character varying | 商业发票号。例：CEN130B |
| `hts_no` | character varying | 美国协调关税表（HTS）编码，不带点。例：7323999080 |
| `hts_description` | character varying | HTS 编码的品名，来源原文。例：HSEHLD ART.N/COATED,N/FOOD CNT |
| `customs_description` | character varying | 报关品名，来源原文。例：MAILBOX |
| `country_of_origin` | character varying | 原产国，ISO 3166-1 两位代码。例：VN |
| `manufacturer_id` | character varying | 生产商识别码（MID）。例：VNWINWIN103HAI |
| `entered_value` | numeric | 申报货值；99 章附加税号行为 0。例：31625.15 |
| `tariff_quantity` | numeric | 计税数量（按 HTS 规定的计量单位）；99 章附加税号行为 0。例：672 |
| `duty_rate` | numeric | 从价税率，小数形式（0.034 即 3.4%）。例：0.034000 |
| `duty_amount` | numeric | 关税额。例：1075.25 |
| `surcharge_amount` | numeric | 附加费额，照来源原值：是这个申报行分摊的 MPF、HMF，同一申报行的每个 HTS 行重复记同一个数。例：149.08 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## customs_declaration_shipment

报关单关联的运单：一行一票来源运单。只记来源运单标识，对应的进口运单在查看时按「商户 + 插件 + 来源运单标识」现查，运单晚于报关单同步也能对上。同步时整组替换

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键，雪花 ID |
| `declaration_id` | bigint | 所属报关单，customs_declaration.id |
| `external_shipment_id` | character varying | 来源系统里的运单标识，与进口运单同步时的来源运单标识同值。例：2d724951-30d7-4190-2843-08db148cf1e4 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## customs_declaration_attachment

报关单附件：商业发票、HTS 清单、电放、到货通知、往来邮件等。插件把文件从来源下载后拷进 OMS 文件存储，这里记文件 id。同步时整组替换

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键，雪花 ID |
| `declaration_id` | bigint | 所属报关单，customs_declaration.id |
| `sequence` | integer | 在这张报关单里的顺序，从 1 开始 |
| `file_id` | bigint | OMS 文件 id，oms_file.id；下载走文件下载接口，按商户校验归属 |
| `file_name` | character varying | 文件名，来源原文。例：Arrival Notice SSHAS2505984.pdf |
| `uploaded_at` | timestamp without time zone | 文件上传到来源系统的时刻（UTC） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
