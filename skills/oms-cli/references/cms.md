# CMS 内容与视频命令

内置工作台使用 `oms_cli`，参数数组从资源名开始（直接终端运行则在前面加 `oms`）。所有 ID 用字符串，租户与商户取当前上下文。查询可由前台执行，草稿、上传、渲染操作需要获准写入；工作台关闭该商户写入时，可继续查询原内容与任务。

- 业务编排与发布确认见 [oms-cms](../../oms-cms/SKILL.md) 与 [确认与结果流程](../../oms-cms/references/confirmation-flow.md)。
- 竞品分析、活动稿改写及 GTM 候选链接见 [GTM 命令](gtm.md)。活动稿只在原活动内编辑、审批和分发。
- 社交媒体只读分析命令见 [CMS 社交媒体分析命令](cms-analytics.md)。
- 会话附件上传与异常恢复见 [CMS 会话图片与异常恢复](cms-attachments-recovery.md)。

## 第 1 节 查询

| 操作 | 命令 |
|---|---|
| 查社交账号 | `cms accounts`（返回 `id/platform/displayName/status/publishingEnabled`） |
| 查内容列表 | `cms content-list --keyword <词> --size 10`（支持 `--page/--size/--keyword`） |
| 查内容详情与版本 | `cms content-get <contentId>`、`cms revisions <contentId>`（最多返回 100 条不可变版本，版本标识为 `id`） |
| 查发布批次或逐账号任务 | `cms publication-by-request-key --request-key <原发布键>`、`cms publication-list --content-id <contentId> --size 10`、`cms publication-get <publicationId>` |
| 查社交媒体分析 | `cms social-analytics ...`（参数与视图见 [CMS 社交媒体分析命令](cms-analytics.md)） |
| 查视频模式、历史与进度 | `cms-video capabilities`、`cms-video history`、`cms-video status <jobId>`、`cms-video by-request-key --request-key <原渲染键>` |

任务列表的 `--platform`、`--account-id`、`--status` 可重复（如 `--status UNKNOWN --status FAILED`），另支持 `--keyword/--from/--to`。账号必须来自真实查询，核对 `publishingEnabled`，最终以服务端平台校验为准；版本查询不是分页接口，准确版本未返回时停止，不替换为当前版本。

## 第 2 节 媒体导入与草稿保存

- 导入用户选定的图片或配音：`cms-media upload <文件> --yes`、`cms-media upload-audio <文件> --yes`（文件可以是路径、网址或 base64，见 [传文件](file-sources.md)；音频支持 WAV/MP3/M4A、最大 20 MiB；图片支持 JPEG/PNG、单张最大 5 MiB）。
- 新建或修改草稿：

```bash
oms cms content-create --data '{"title":"活动预告","body":"本周活动开始啦","fileIds":["2071234567890123459"]}'
oms cms content-update <contentId> --data '{"title":"活动预告","body":"更新正文","fileIds":[],"version":1}'
```

标题必填、最多 200 字符；正文最多 10,000 字符；`fileIds` 按最终展示顺序、最多 4 个字符串 ID，无图片时传 `[]`，正文和图片不能同时为空。更新必须带整数 `version`，冲突时不覆盖。

保存返回内容 ID 后 CLI 自动回读真实 `version/revisionId`。若回读失败，错误携带 `error.data.contentId` 与 `status:UNKNOWN`；用该 ID 查询，不再次创建。文件 ID 只能来自成功上传或已核实的当前内容，不用商品图片 URL 替代。

## 第 3 节 活动视频渲染

先用 `cms-video capabilities` 核实对应的 `modes.TEXT.enabled` 或 `modes.IMAGE.enabled`，使用对应 `model`。旧接口没有 modes 时按 `ltxEnabled` 和 `ltx-2-3-fast` 处理，确认用户选定的模式、素材和生成意图。每次新创作使用独立的 `requestKey` 并在提交前保存。两种模式新任务均使用 AIOP。以下为单图请求示例，请替换请求键和真实图片 ID。AIOP 的 `generateAudio` 表示保留成片声音。文生视频使用 `creationMode=TEXT`、`modes.TEXT.model` 与 `fileId=null`。`modes.TEXT.model` 为 `aiop-local-video`，由描述生成首帧。两种方式均只传一段画面描述。LTX 时长为 6 至 20 秒的偶数、描述最多 5000 字符，使用 `width`、`height`。AIOP 支持 1 至 60 秒整数、描述最多 20000 字符，`ratio` 可选 auto、16:9、9:16、1:1、4:3、3:4，`resolution` 可选 auto、480p、720p、1080p。AIOP 默认使用两个 auto，推荐 15 秒。原片和成片均受 50 MiB 限制。

```bash
oms cms-video create --data '{"requestKey":"sunrise-demo-1","title":"日出活动","body":"活动文案","renderSpec":{"creationMode":"IMAGE","model":"aiop-local-video","generateAudio":false,"scenes":[{"fileId":"2071234567890123459","durationSeconds":6,"motion":"镜头向海平面推进，太阳缓缓升起"}],"output":{"ratio":"9:16","resolution":"1080p","fps":24,"bitrateKbps":6000}}}'
```

- 创建立即返回 `id/status=QUEUED`。用 `cms-video status <jobId>` 查询进度。`PREPARING/RENDERING/UPLOADING` 均为正常中间态。
- `READY_TO_APPLY` 表示成片已就绪。经用户确认后执行 `cms-video apply <jobId> --data '{}' --yes` 新建草稿。`SUCCEEDED` 后读取 `contentId/revisionId/videoFileId/posterFileId`。发布前仍须走确认流程。
- 仅在服务端返回 `canRetry=true` 且用户要求继续时执行 `cms-video retry <jobId> --yes`。请求超时先用 `cms-video by-request-key --request-key <原渲染键>` 找回，避免重复提交。
- `retryAction=REGENERATE` 时需明确说明再次生成可能消耗额度，用户同意后执行 `cms-video retry <jobId> --regenerate <generationNo> --yes`。提交响应丢失时先重新查任务轮次。待核对任务禁止重发。

## 第 4 节 发布与任务动作

内置工作台由前台 `cms_publication_confirm` 准备并核对确认卡；外部 CLI 在取得完整方案确认后提交：

```bash
oms cms publish <contentId> --data '{"revisionId":"2071234567890123457","accountIds":["101","102"],"scheduleZone":"Asia/Shanghai"}' --yes
```

- `revisionId` 必须属于显式 `contentId` 且为已确认的不可变版本；`accountIds` 为 1–20 个不重复字符串 ID。
- 立即发布省略 `scheduledAt`，仍显式传 IANA `scheduleZone`；预约另加带明确偏移的 `scheduledAt`（如 `2026-12-01T10:00:00+08:00`）。
- CLI 内部核验准确 revision 仅允许纯文字、JPEG/PNG 图集或单个合规 MP4（最大 50 MiB、最长 180 秒）。`--dry-run` 只输出请求计划，不是平台预检。

| 动作 | 命令与语义 |
|---|---|
| 取消发布任务 | `cms publication-cancel <publicationId> --yes`（仅 `SCHEDULED/READY_TO_DISPATCH` 可取消，不删除已公开帖子） |
| 人工重试 | `cms publication-retry <publicationId> --yes`（仅 `REJECTED/FAILED` 且无外部帖子 ID 可重试，会立即提交；原任务转 `CANCELLED`） |
| 对账平台结果 | `cms publication-reconcile <publicationId>`（确认处于 `UNKNOWN` 后请求对账，再回查原任务；属写操作） |

CMS 写端点没有重放去重保证，失败或超时先查记录，不自动重试。

## 第 5 节 核对发布结果与帖子链接

1. 沿用当前商户及本次发布确认回执里的 `publicationIds`，逐条调用 `cms publication-get <publicationId>`。只有原发布请求键时，先用 `cms publication-by-request-key --request-key <原发布键>` 找回任务 ID；只有内容 ID 时，先用 `cms publication-list --content-id <contentId>` 找任务。同一内容有多次发布且目标不明确时，请用户按账号、版本或发布时间选择。
2. 从详情读取 `status`、`accountDisplayName`、`error` 和 `externalPostUrl`，按账号回复。处理中、失败、取消或待对账时，按实际状态说明；追问链接时也查原任务详情。
3. 已发布且 `externalPostUrl` 有值时，直接展示指向该地址的「查看帖子」；已发布且字段明确为空时，提示「已发布，暂未取得公开链接」；详情查询失败或字段缺失时，说明公开链接未能核实。帖子 ID 可作核对依据，公开链接取自详情中的 `externalPostUrl`。
