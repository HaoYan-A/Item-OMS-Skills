# 跨模块公共数据模型（Common Schemas）

> 收录被 3 个及以上业务分册共同引用的 DTO（及其递归依赖），共 **3** 个。字段名后带 `*` 表示必填。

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
