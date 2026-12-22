# 出库单的运单、面单与附件

所有命令都从出库单数字 ID 开始。示例中的 ID、文件路径、运单号和连接编码须替换为真实值。ID 保留字符串精度。先用 `outbound-orders list` 找单，再读 `get <id> --fields status,holdType,labelMethod,exceptionCode,supportedActions,shippingOrders,attachments` 核对当前事实。若处理非出库关联的独立运单（`MANUAL`）、推进运单状态、刷新/恢复物流轨迹或按 `shippingOrderId` 直接询价/买单/作废面单，请阅读[独立运单、物流追踪与换仓单](shipping-orders.md)。

附件增删和重推要求当前单据的 `MANAGE_DOCUMENTS` 动作可用。购买、重试获取面单、移除附件须明确确认：非交互场景带 `--yes`；`label quote --refresh` 也须确认，因为重新询价可能放弃此前待核实的自动购买。`--dry-run` 校验本地输入并显示请求计划，不查询单据、不上传、不询价、不购买。实际资格在执行时重新检查，以服务端最终结果为准。

同一出库单可关联多张运单。只有一张符合当前操作条件时自动使用；多张时返回 `candidates`，核对后传 `--shipping-order <运单ID>`。显式 ID 仍会校验归属。面单挂在运单上，BOL 与 PACKING_LIST 挂在出库单上。

## 建立运单与上传已有面单

```bash
oms outbound-orders shipping-order ensure 2070000000000000101
oms outbound-orders input-schema label.upload
oms outbound-orders label upload 2070000000000000101 --data '{"labelFormat":"PDF_4X6","labels":[{"file":"samples/label.pdf","trackingNo":"TEST-TRACK-001"}]}' --dry-run
oms outbound-orders label upload 2070000000000000101 --data '{"labelFormat":"PDF_4X6","labels":[{"file":"samples/label.pdf","trackingNo":"TEST-TRACK-001"}]}'
```

`ensure` 返回已有关联运单或新建运单的 `shippingOrderId`、`order.orderNo` 和当前状态。已发货、已完结、已取消、取消中、短装关闭、已并入其他单的出库单不能新建运单。小包运单须为 CREATED、尚无 BOOKED 面单，才能上传。

上传每张 PDF 非空且不超过 10 MiB，最多 50 张；`file` 可以是路径、网址或 base64，见 [传文件](file-sources.md)；`trackingNo` 必填且本次上传内唯一。格式只允许 PDF_4X6、PDF_4X8、PDF。`carrierId` 是 OMS 承运商 ID，省略沿用运单；`serviceName` 可选。已有包裹时必须给每个包裹恰好一张面单，逐张指定原 `packageNo`。没有包裹时省略包裹号，系统按文件顺序新建。用 `label rates <id> --shipping-order <运单ID>` 可只读取得 `packages`；此命令不会准备或询价。

```bash
oms outbound-orders label upload 2070000000000000101 --shipping-order 2070000000000000201 --data '{"labelFormat":"PDF","labels":[{"packageNo":"PKG-1","file":"samples/label.pdf","trackingNo":"TEST-TRACK-001"}]}'
```

上传成功返回实际包裹、跟踪号、文件 ID 和 `order.labelPushStatus`。面单到位可能使出库单自动放行。失败不会回滚已建出的出库单或运单，错误中保留 `outboundOrderId`、已知的 `shippingOrderId` 和 `pendingFiles`。`uploadOutcome=UNKNOWN` 表示请求已发出但结果未知，先读状态再判断是否补传。

手工新建 OTHER 出库单还可在创建 JSON 中给 `manualLabels`，结构与 `label.upload` 相同：先建出库单，再建立关联运单并上传。SALES 建单不接受这组文件。

## 询价、重看报价与购买

```bash
oms outbound-orders label quote 2070000000000000101
oms outbound-orders label rates 2070000000000000101 --shipping-order 2070000000000000201
oms outbound-orders input-schema label.quote
oms outbound-orders label quote 2070000000000000101 --refresh --data '{"installationCodes":["inst_simulated-carrier_test0001"],"signatureType":"NONE"}' --yes
oms outbound-orders label buy 2070000000000000101 --shipping-order 2070000000000000201 --rate 2070000000000000301 --format PDF_4X6 --dry-run
oms outbound-orders label buy 2070000000000000101 --shipping-order 2070000000000000201 --rate 2070000000000000301 --format PDF_4X6 --yes
```

人工询价仅用于 `holdType=AWAITING_LABEL` 且面单方式 MANUAL、或自动获取失败 `exceptionType=LABEL_FAILED` 的单。运单发货、收货地址都须有街道、城市、邮编、国家，发货方还须有邮箱；在仓库或运单页面补齐地址后再询价。准备步骤可能创建运单、默认包裹及重量；`preparation` 返回规则限定的承运商、配送档位、物流账户、签收要求。`packageProblem=WEIGHT_MISSING` 时看 `missingWeightSkus`，`PACKAGE_INCOMPLETE` 时补齐运单包裹的重量与长宽高。缺项时返回运单 ID，不继续询价。

普通 `quote` 仅在没有有效报价、没有待核实的自动购买时询一次。`rates` 始终只读。`--refresh` 开新一轮；`--data` 可覆盖 `carrierIds`、`deliveryServiceIds`、`shippingAccountIds`、`installationCodes`、`signatureType`，空 ID 数组取消对应限制。签收值为 NONE、SIGNATURE、ADULT_SIGNATURE。多张活跃运单且显式选定一张时，准备接口无法定向这张单，CLI 使用其现有包裹并返回 `preparationMode=SELECTED_EXISTING_ORDER`；此时规则预选范围为空，需在 `--data` 给出本次范围。

报价保留各连接的成功/失败、说明、价格、币种、到期时间和报价 ID，并附 `expired`。新一轮失败时错误附 `previousQuote.retained=true`，这些是上轮报价，不能当作本轮新价。购买只接受选中运单最新一轮的未过期报价，格式受该报价的 `labelFormats` 限制，可选 PDF_4X6、PDF、PNG、ZPL。

购买会产生费用，也可能放行出库。响应丢失或中断时 `purchaseOutcome=UNKNOWN`，必须先核实已有面单与承运商结果；不要自动改买另一条报价。返回 `order.actualAmount`、币种、跟踪号、`packages[].labelFileId` 及推仓状态都是回读的真实值。`sectionErrors` 表示某个回读失败，已受理的操作仍保留。

需要核对面单活动或承运商跟踪链接时，用运单 ID 查询对应区块：`oms shipping-orders get 2070000000000000201 --fields order.actualAmount,order.currency,order.ext.trackingUrl,trackingEvents.eventCode,trackingEvents.eventName,trackingEvents.eventAt`。面单活动的 `eventCode` 以 LABEL_ 开头。出库操作的简洁回执不会默认嵌入整份运单快照。

## 下载与重试

```bash
oms outbound-orders label download 2070000000000000101 --shipping-order 2070000000000000201 --package PKG-1 --to outputs/label.pdf
oms outbound-orders label retry 2070000000000000101 --yes
oms outbound-orders label retry --ids 2070000000000000101,2070000000000000102 --yes
oms outbound-orders label push 2070000000000000101 --shipping-order 2070000000000000201
```

下载返回 `fileId`、本地 `path`、`size`、`sha256`，不在详情中嵌入二进制。多张有面单的包裹须用 `--package` 明确选择。目标文件必须不存在，不能覆盖。内置助手只可读写宿主允许的文件位置；在助手已提供的文件目录内填写路径。

`retry` 需 `RETRY_LABEL` 可用，按最新规则重匹配后在后台获取面单，可能再次购买。响应里的 `rematched`、`planChanged`、`labelMethod`、`ruleName` 和 `notRematchedReason` 说明方案变化；受理不表示面单已买到。用 `get <id> --fields status,holdType,exceptionCode,shippingOrders` 继续查。

`LABEL_UNCONFIRMED` 仍由系统核对，CLI 阻止重复购买。`LABEL_PURCHASE_INTERRUPTED` 要先逐单核实承运商未开面单，之后才可单张执行 `label retry <id> --purchase-verified --yes`。批量每次最多 20 张，不接受这个声明，会逐单返回 `retried`、`skipped`、原因及 UNKNOWN 结果；已受理的单不会因回读失败被算作未处理。宿主超时时先按恢复回执中的 `unconfirmedIds` 和 `remainingIds` 查出库单及关联运单；没有回执时核对原输入的全部 ID，不能盲目重试购买。

`label push` 仅在 FAILED 或 NOT_SUPPORTED 时登记重试，不重新购买或上传。推送也可能是在撤下已作废的面单。返回受理和当前 `order.labelPushStatus`，最终看 PENDING、PUSHED、FAILED、NOT_SUPPORTED 与 `labelPushError`。不等面单直接下发使用独立的 `outbound-orders release-without-label <id>`。

## 提单和装箱单

```bash
oms outbound-orders attachment add 2070000000000000101 --type BOL --file samples/bol.pdf
oms outbound-orders attachment add 2070000000000000101 --type PACKING_LIST --file samples/packing.pdf
oms outbound-orders get 2070000000000000101 --fields attachments
oms outbound-orders attachment download 2070000000000000101 --attachment 2070000000000000401 --to outputs/bol.pdf
oms outbound-orders attachment push 2070000000000000101
oms outbound-orders attachment remove 2070000000000000101 --attachment 2070000000000000401 --yes
```

增删、重推先核对 `MANAGE_DOCUMENTS`；开始发货或结束的单不能再改。类型只允许 BOL、PACKING_LIST，每份非空 PDF 不超过 10 MiB，每单最多 10 份，`--file` 也可以给网址或 base64。添加先永久上传，再绑定出库单。返回 `uploaded.fileId` 与 `attachment.id`、推仓状态。上传成功但绑定失败时错误保留文件 ID，先查是否已挂单，再用 `attachment add <id> --type BOL --file-id <保留的文件ID>` 恢复；不用重复上传。

下载与移除会核对附件属于这张出库单。移除已推送文件会触发仓库撤下。重推仅用于存在 FAILED 或 NOT_SUPPORTED 的附件，按单登记；返回各附件真实的 `pushStatus`、`pushError`，受理后继续读 `attachments` 核实最终状态。
