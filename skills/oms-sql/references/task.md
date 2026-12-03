# 任务中心表结构参考

> 由 scripts/gen-ai-sql-skill.sh 从 information_schema 生成，勿手改。

字段说明含枚举取值。租户/商户/审计操作人/乐观锁版本列已隐去（tenant_id、merchant_id 系统自动注入，不要写进 SQL）。

## task

商户任务：用户提交的批量 / 导入 / 导出类后台任务，统一排队、执行与留痕

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `task_no` | character varying | 可读任务号，格式 TSK-yyyyMMdd-00001，同一商户下唯一 |
| `task_type` | character varying | 任务类型码，与后端 BatchTaskHandler.taskType 一一对应，例：SALES_ORDER_BATCH_APPROVE |
| `status` | character varying | 任务状态：QUEUED 排队中 / RUNNING 执行中 / COMPLETED 已跑完（含部分行失败，看 failed 计数）/ FAILED 整体失败（展开清单出错或反复停滞超次）/ CANCELLED 已取消 |
| `total` | integer | 明细总条数；明细骨架建成之前为空，建成后回填并不再变化 |
| `processed` | integer | 已处理条数，等于 succeeded + failed + skipped |
| `succeeded` | integer | 处理成功条数 |
| `failed` | integer | 处理失败条数，大于 0 表示部分失败，任务本身仍是 COMPLETED |
| `skipped` | integer | 跳过条数，目标已处于目标状态时由业务处理器返回 |
| `params` | jsonb | 提交时的入参快照，重试时原样复制，同时供审计追溯 |
| `started_at` | timestamp without time zone | 开始执行时间，被工作节点领取时写入 |
| `finished_at` | timestamp without time zone | 进入终态的时间 |
| `executor_node` | character varying | 当前执行节点标识，格式 hostname:pid；与 attempt_count 一起构成进度写入的栅栏，防被接管后的旧节点继续写 |
| `heartbeat_at` | timestamp without time zone | 执行节点最近一次心跳时间；超过停滞阈值未续约则任务被回收重排 |
| `attempt_count` | integer | 停滞回收的累计次数（执行代次）；心跳超时被回收重排时加一，达到上限直接判整体失败。与 executor_node 一起做栅栏——同一节点回收后重新领取时节点标识不变，只有它能区分新旧两代 |
| `retry_of_task_id` | bigint | 重试来源任务 ID：本任务由哪个任务的失败项与未处理项重试而来，空表示首次提交 |
| `error_reason` | character varying | 整体失败原因（脱敏后的英文文案），仅 FAILED 时填写；单条失败原因记在 task_item 上 |
| `result_file_id` | bigint | 结果文件 ID，指向 oms_file；供导出类任务回填下载地址 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## task_item

任务明细：任务展开出的逐条处理对象与各自的处理结果

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `task_id` | bigint | 所属任务 ID，指向 task.id |
| `seq_no` | integer | 任务内顺序号，从 1 开始连续，worker 按它升序处理 |
| `target_type` | character varying | 处理对象类型，由业务处理器给出，例：SALES_ORDER |
| `target_id` | bigint | 处理对象 ID；导入行这类没有实体 ID 的对象为空 |
| `target_label` | character varying | 处理对象的展示标签（单号 / 行号等），任务中心只存不解释 |
| `status` | character varying | 明细状态：PENDING 待处理 / SUCCEEDED 处理成功 / FAILED 处理失败 / SKIPPED 已跳过（目标已处于目标状态） |
| `error_code` | character varying | 失败错误码，由业务处理器给出，可空 |
| `error_reason` | character varying | 失败原因（脱敏后的文案） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `target_payload` | jsonb | 处理对象的原始数据：导入类任务展开清单时写入（如一张单在 Excel 里的全部行），逐条执行与重试都读它；重试任务原样复制；其余任务为空 |
