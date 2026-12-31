# 跨模块公共数据模型（Common Schemas）

> 收录被 3 个及以上业务分册共同引用的 DTO（及其递归依赖），共 **7** 个。字段名后带 `*` 表示必填。

#### `InboundReassignCreateResponse`
发起入库换仓的结果
- `batchNo` (`string`): 批次号，这次发起的换仓单都带着它
- `created` (`InboundReassignmentResponse[]`): 发起了的换仓单，状态是当场走到的那一步，可能是失败
- `rejected` (`InboundReassignRejected[]`): 没发起的入库单，原单没动

#### `InboundReassignFromSourceRequest`
从来源单据发起入库换仓
- `toLocationId*` (`string (int64)`): 目标收货仓 id
- `reason*` (`string`): 换仓原因：CAPACITY_LIMIT 原仓收不下 / LOCATION_DISABLED 仓库停用 / WRONG_LOCATION 仓库选错 / BUSINESS_SCHEDULING 业务调度 / CUSTOMER_REQUEST 客户要求 / OTHER 其他
- `remark` (`string`): 长度: [0, 512]；备注
- `failurePolicy` (`string`): 失败处理规则：MANUAL 人工处理（缺省）/ AUTO_RETRY 新仓下发失败自动重试，最多 3 次
- `warehouseNotReceivedConfirmed` (`boolean`): 已和原仓核实它不会再收这张单。只在原仓可能有单、又没法通知它撤单时需要，一次只能确认一张

#### `InboundReassignmentResponse`
入库换仓单
- `id` (`string (int64)`): 换仓单 id
- `reassignmentNo` (`string`): 换仓单号，格式 RI-yyyyMMdd-NNNNN
- `inboundOrderId` (`string (int64)`): 原入库单 id
- `inboundOrderNo` (`string`): 原入库单号；单据已删除为空
- `fromLocationId` (`string (int64)`): 原收货仓 id
- `toLocationId` (`string (int64)`): 目标收货仓 id
- `newInboundOrderId` (`string (int64)`): 新入库单 id，建出来才有；下发失败也保留
- `newInboundOrderNo` (`string`): 新入库单号，建出来才有
- `batchNo` (`string`): 批次号，同一次发起的多张相同
- `status` (`string`): 状态：PENDING 待执行 / CANCELLING 撤原仓中 / DISPATCHING 新仓下发中 / COMPLETED 已完成 / FAILED 失败 / VOIDED 已作废
- `reason` (`string`): 换仓原因
- `remark` (`string`): 备注
- `sourceCancelledAt` (`string (date-time)`): 确认原仓不会再收这张单的时刻；有值时重试不再通知原仓
- `failurePolicy` (`string`): 失败处理规则：MANUAL 人工处理 / AUTO_RETRY 自动重试
- `failCode` (`string`): 失败分类：PRECHECK_FAILED 检查没通过 / SOURCE_CONFIRMATION_REQUIRED 要先确认原仓不会再收 / SOURCE_CANCEL_REJECTED 原仓拒绝撤单 / SOURCE_CANCEL_UNKNOWN 不知道原仓撤没撤 / REPLACE_FAILED 新单没建出来 / DISPATCH_FAILED 新仓没接单 / EXTERNAL_CODE_PENDING 新仓已接单、要补写仓库单号；没失败为空
- `failReason` (`string`): 失败原因；没失败为空
- `lastFailedAt` (`string (date-time)`): 最近一次失败的时刻
- `retryCount` (`int32`): 已重试次数
- `createTime` (`string (date-time)`): 创建时间
- `updateTime` (`string (date-time)`): 更新时间

#### `InboundReassignRejected`
没能发起换仓的入库单
- `inboundOrderId` (`string (int64)`): 入库单 id
- `inboundOrderNo` (`string`): 入库单号；单据不存在为空
- `externalCode` (`string`): 仓库单号；没下发成功过为空
- `reasonCode` (`string`): 原因码：ORDER_NOT_FOUND 单据不存在 / ORDER_ARCHIVED 已归档 / WAREHOUSE_CREATED 仓库自己建的 / USE_ARRIVAL_BATCH 到到货批次换 / USE_TRANSFER_ORDER 到调拨单换 / USE_AFTER_SALES_ORDER 到售后单换 / RECEIVING_STARTED 已开始收货 / ORDER_FINISHED 已收完、已关单或已取消 / EXTERNAL_CODE_PENDING 要先补写仓库单号 / REASSIGNING 正在换仓 / SAME_LOCATION 已在目标仓 / OUTCOME_UNKNOWN 说不清原仓有没有这张单，确认后可继续 / WAREHOUSE_DISCONNECTED 原仓已断开，确认后可继续 / WAREHOUSE_INACTIVE 原仓在来源系统里已停用 / CHECK_FAILED 目标仓的检查没通过
- `reason` (`string`): 原因

#### `LogSummary`
日志中心汇总页里单张卡的统计结果 —— 七类日志共用同一形状，前端一套渲染逻辑吃下。 柱子**补齐到窗口全长**（没有记录的时段给 0），前端拿到即渲染，不需要自己按日期补零。 24 个 / 7 个 / 30 个柱子的数据量很小，补齐带来的传输开销可以忽略。
- `window` (`string`): 窗口码回显（前端据此决定横轴标签是「几点」还是「几月几号」）
- `total` (`int64 (number | string)`): 窗口内记录总数
- `settled` (`int64 (number | string)`): 已处理完毕、无需人管的条数
- `failed` (`int64 (number | string)`): 失败、需要人工介入的条数
- `pending` (`int64 (number | string)`): 仍在处理中的条数
- `buckets` (`LogSummary.Bucket[]`): 按时间顺序排列的柱子，长度恒等于窗口的柱子数
- `recent` (`LogSummary.Entry[]`): 最近几条记录，有失败时给失败的、否则给最新的
- `available` (`boolean`): 数据源是否可用。false 表示这类日志的存储没启用或查不通，前端要显示 「未启用」而不是「0 条、一切正常」——后者会让人以为链路是通的

#### `LogSummary.Bucket`
单根柱子。
- `ts` (`string`): 桶起始时刻，调用方本地时区的 `yyyy-MM-dd'T'HH:mm`（天桶固定 T00:00）
- `total` (`int64 (number | string)`): 该时段记录数
- `failed` (`int64 (number | string)`): 其中失败的条数（前端在柱子上叠色）

#### `LogSummary.Entry`
「最近记录」里的一行 —— 七类日志的取样共用这个形状。
- `id` (`string`): 记录 id，雪花 ID 一律以字符串传出（JS 精度）
- `code` (`string`): 主标识：单号 / 商品编码 / 事件类型 / 接口路径，各卡语义不同
- `note` (`string`): 补充说明：失败原因码或渠道名等，可空
- `occurredAt` (`string (date-time)`): 发生时刻
- `failed` (`boolean`): 是否失败行，前端据此决定要不要标红
