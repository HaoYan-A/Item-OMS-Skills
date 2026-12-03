# CMS 社交发布表结构参考

> 由 scripts/gen-ai-sql-skill.sh 从 information_schema 生成，勿手改。

字段说明含枚举取值。租户/商户/审计操作人/乐观锁版本列已隐去（tenant_id、merchant_id 系统自动注入，不要写进 SQL）。

## cms_social_account

社交账号投影

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `installation_code` | character varying | 安装实例，例如 inst_social_abcd1234 |
| `external_account_id` | character varying | 插件内账号 ID，CMS 账号 ID 在迁移期间保持不变 |
| `platform` | character varying | 平台：X / INSTAGRAM / FACEBOOK / LINKEDIN |
| `display_name` | character varying | 账号展示名，例如 @brand |
| `status` | character varying | 健康状态：CONNECTED / REAUTH_REQUIRED / DISCONNECTED |
| `projection_version` | bigint | 插件单调递增版本，防止乱序回报 |
| `create_time` | timestamp without time zone | 创建时间 UTC |
| `update_time` | timestamp without time zone | 更新时间 UTC |
| `deleted` | smallint | 软删除 0 有效 / 1 删除 |
| `publishing_provider` | character varying | 发布来源：DIRECT 官方 OAuth 直连 / SPROUT；NULL 未回报 |
| `publishing_enabled` | boolean | 发布是否启用；NULL 未回报 |
| `analytics_provider` | character varying | 数据分析来源：SPROUT；NULL 未回报 |
| `analytics_status` | character varying | 分析配置：NOT_CONFIGURED / REAUTH_REQUIRED / CUSTOMER_REQUIRED / PROFILES_REQUIRED / UNMAPPED / MAPPED / SYNC_DISABLED；NULL 未回报 |
| `scope_eligible` | boolean | 是否属于当前账号范围；托管 LinkedIn 按已选 Customer 和 Group 校验 |
| `native_account_id` | character varying | 平台原生账号 ID，用于 Sprout 匹配，与插件账号 ID 分开 |

## cms_content

内容主档

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `title` | character varying | 内部标题，例如 秋季新品 |
| `current_revision_id` | bigint | 当前不可变版本 ID |
| `create_time` | timestamp without time zone | 创建时间 UTC |
| `update_time` | timestamp without time zone | 更新时间 UTC |
| `deleted` | smallint | 软删除 0 有效 / 1 删除 |

## cms_content_revision

不可变内容版本

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `content_id` | bigint | 内容主档 ID |
| `revision_number` | integer | 内容版本号，从 1 开始 |
| `body` | text | 发布正文，最多 10000 字符 |
| `create_time` | timestamp without time zone | 创建时间 UTC |
| `update_time` | timestamp without time zone | 更新时间 UTC |
| `deleted` | smallint | 软删除 0 有效 / 1 删除 |

## cms_content_media

版本媒体引用

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `revision_id` | bigint | 不可变内容版本 ID |
| `file_id` | bigint | 本商户 oms_file ID |
| `position` | integer | 媒体顺序，从 0 开始 |
| `mime_type` | character varying | 文件类型：image/jpeg / image/png |
| `file_size` | bigint | 文件大小，字节，最大 5 MiB |
| `create_time` | timestamp without time zone | 创建时间 UTC |
| `update_time` | timestamp without time zone | 更新时间 UTC |
| `deleted` | smallint | 软删除 0 有效 / 1 删除 |

## cms_media_asset

CMS 视频资产及服务端探测元数据

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `file_id` | bigint | 视频 oms_file ID |
| `media_kind` | character varying | 媒体类别：VIDEO 视频 |
| `mime_type` | character varying | 服务端探测并归一化后的 MIME 类型，当前仅 video/mp4 |
| `file_size` | bigint | 视频文件字节数 |
| `duration_ms` | bigint | ffprobe 探测时长（毫秒） |
| `width` | integer | ffprobe 探测的视频画面宽度（像素） |
| `height` | integer | ffprobe 探测的视频画面高度（像素） |
| `video_codec` | character varying | 视频编码，当前仅 h264 |
| `audio_codec` | character varying | 音频编码：aac AAC 音频 / NULL 无音轨 |
| `poster_file_id` | bigint | 服务端提取封面 oms_file ID |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |

## cms_publication

单账号发布任务

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `revision_id` | bigint | 冻结的内容版本 ID |
| `account_id` | bigint | 本商户社交账号 ID |
| `installation_code` | character varying | 冻结的插件安装实例 |
| `external_account_id` | character varying | 冻结的插件账号 ID |
| `platform` | character varying | 冻结的平台 X / INSTAGRAM / FACEBOOK |
| `status` | character varying | SCHEDULED / READY_TO_DISPATCH / SUBMITTING / PROCESSING / PUBLISHED / REJECTED / FAILED / UNKNOWN / CANCELLED |
| `scheduled_at` | timestamp without time zone | 计划发布时间（UTC） |
| `schedule_zone` | character varying | 用户选择的 IANA 时区，例如 Asia/Shanghai |
| `execution_id` | character varying | 插件持久执行 ID，字符串雪花 |
| `external_post_id` | character varying | 平台帖子 ID |
| `external_post_url` | character varying | 平台帖子链接 |
| `error_key` | character varying | 安全的 i18n 错误键，不保存平台原文 |
| `request_key` | character varying | 发布幂等键，每次人工重试生成新值 |
| `previous_publication_id` | bigint | 确认失败后人工重试的前次任务 ID |
| `submitted_at` | timestamp without time zone | 首次提交时间（UTC） |
| `create_time` | timestamp without time zone | 创建时间 UTC |
| `update_time` | timestamp without time zone | 更新时间 UTC |
| `deleted` | smallint | 软删除 0 有效 / 1 删除 |
| `publish_batch_id` | character varying | 同一次发布请求的批次 ID；历史任务为空 |
| `publishing_provider` | character varying | 创建时冻结执行来源：LEGACY_PLUGIN / DIRECT / SPROUT；历史任务保持原插件对账 |

## cms_publication_event

发布状态事实

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 雪花主键 |
| `publication_id` | bigint | 发布任务 ID |
| `event_key` | character varying | 本任务内唯一事件键，例如 插件事件 ID |
| `status` | character varying | 接收的状态 |
| `error_key` | character varying | 安全错误键 |
| `create_time` | timestamp without time zone | 创建时间 UTC |
| `update_time` | timestamp without time zone | 更新时间 UTC |
| `deleted` | smallint | 软删除 0 有效 / 1 删除 |

## cms_video_render_job

CMS 活动视频异步渲染任务

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint |  |
| `request_key` | character varying | 调用方请求幂等键，同一商户内唯一 |
| `title` | character varying | 完成后写入 CMS 草稿的内部标题 |
| `body` | text | 完成后写入 CMS 草稿的发布正文 |
| `render_spec` | jsonb | 渲染参数：镜头素材、时长、字幕、音轨和输出规格 |
| `engine_version` | character varying | Worker 实际使用的 FilmCraft 版本 |
| `target_content_id` | bigint | 改稿目标内容 ID，空表示新建草稿 |
| `expected_content_version` | integer | 提交改稿时看到的内容乐观锁版本 |
| `status` | character varying | 任务状态：QUEUED 排队 / PREPARING 准备素材 / RENDERING 渲染 / UPLOADING 入库 / READY_TO_APPLY 等待显式应用 / SUCCEEDED 成功 / FAILED 失败 |
| `attempt_no` | integer | Worker 执行代次，从 1 开始 |
| `next_run_at` | timestamp without time zone | 失败退避后允许再次领取的时刻（UTC） |
| `lease_owner` | character varying | 当前领取任务的 Worker 标识 |
| `lease_token` | character varying | 当前执行代次随机令牌，用于拒绝过期回调 |
| `lease_until` | timestamp without time zone | 当前 Worker 租约到期时刻（UTC） |
| `video_file_id` | bigint | 合规 MP4 的 oms_file ID |
| `poster_file_id` | bigint | JPEG 封面的 oms_file ID |
| `project_file_id` | bigint | FilmCraft 工程文件的 oms_file ID |
| `result_content_id` | bigint | 生成或更新后的 CMS 内容 ID |
| `result_revision_id` | bigint | 任务完成时创建的不可变 CMS 版本 ID |
| `error_code` | character varying | 最近一次失败的稳定错误码 |
| `error_message` | character varying | 最近一次失败原因，最多 1000 字符 |
| `started_at` | timestamp without time zone | 首次领取时刻（UTC） |
| `finished_at` | timestamp without time zone | 成功或最终失败时刻（UTC） |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
| `shot_checkpoints` | jsonb | 按镜头序号保存外部提交状态、LTX 任务 ID 和已下载镜头文件 ID |
| `failed_shot_index` | smallint | 最近一次失败的镜头序号（从零开始），整片错误为空 |
