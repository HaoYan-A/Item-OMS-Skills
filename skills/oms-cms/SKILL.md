---
name: oms-cms
description: Item OMS 内容与社交发布指南：准备图文和视频草稿、编排视频生成、选择社交账号、确认立即或预约发布、取消、重试与查询逐账号结果，配合 oms-cli 执行。
---

# CMS 内容与社交发布

实际 CMS 命令、字段与附件恢复见 [CMS 内容与视频命令](../oms-cli/references/cms.md) 与 [会话图片与异常恢复](../oms-cli/references/cms-attachments-recovery.md)；发布、预约、取消与人工重试的完整确认及回查规则见 [确认与结果流程](references/confirmation-flow.md)。

## 准备可预览的草稿

运营要求策划社媒并写可选用的文案时，通过 job_create 选择 marketing-copy、outputKind=cms-social-copy、canWrite=false。用户在候选稿下点击“用这条建草稿”，编辑后才保存。

已有内容用 `cms content-get` 回读。新文案可交给 `marketing-copy`，配图可用 `generate_image`。询问用户缺失的素材选择、图片顺序、账号或预约时间。获取上传和保存意图后，Worker 用 `cms-media upload` 上传选定的 JPG/PNG 图片（文件、网址或 base64，见 [传文件](../oms-cli/references/file-sources.md)），保存草稿并回读版本。每份最多四图、每图 5 MiB。草稿更新带 `version`，冲突时展示当前草稿再决定。

已有成片用工作台 CMS 编辑器直接上传，一个 MP4 最大 50 MiB、最长 180 秒。预览使用 CMS 媒体授权。视频目标限发布可用的 Facebook / Instagram 直连账号。文本和图片按账号实际能力发布，目标最多 20 个。素材上传、生成成功及保存草稿都只完成准备步骤。

## 视频创作

1. 先查 `cms-video capabilities`。仅当 `ltxEnabled=true` 且用户确认生成意图后才能提交。文生视频用 `TEXT` 和 `fileId=null`。单图生视频用 `IMAGE` 和原商户的一张已上传图片。用户提供多图时请用户选择一张参考图，不能自动拆成多个收费任务。
2. 提交 `requestKey,title,body,renderSpec`。在 `renderSpec` 中明确填写 `creationMode`、`model=ltx-2-3-fast` 和布尔值 `generateAudio`。`scenes` 只含一项，其中 `motion` 写画面描述，`durationSeconds` 取 6 到 20 之间的偶数。`output` 选 24 fps、720×1280 或 1080×1920，可横竖互换。
3. 提交前保存请求键和原商户。提交超时用原键查询，拿到 `jobId` 后向用户汇报，通过历史或任务 ID 查看进度。结果不明时先核实是否已经受理，避免重复计费。
4. `READY_TO_APPLY` 表示成片可供预览。用户确认保存后，用空对象执行 `apply` 新建草稿。`SUCCEEDED` 后读取 `contentId/revisionId`，再按发布流程单独发卡。历史任务只在 `canRetry=true` 且用户明确要求时重试。

## 确认和跟踪

前台查询真实账号和当前版本，使用 `cms_publication_confirm`。发布入参为 `action=publish, contentId, revisionId, accountIds, scheduleZone`；预约另加带偏移的 `scheduledAt`。把相对日期换算成明确的当地日期、时间及 IANA 时区，有歧义时先澄清。让用户在卡上检查原商户、完整正文、媒体和账号。文本回复不能代替按钮。改内容、目标或时间后回读并发新卡。CMS 自行调度预约，只登记一次。

取消用 `action=cancel, publicationId` 发卡，仅待预约或待投递任务可取消。人工重试用 `action=retry, publicationId`，限已拒绝或失败且没有外部帖子 ID 的任务。重试会立即提交。未知结果先回读并对账。取得回执后逐个查询账号任务，分别展示其真实状态、失败原因和可用的外部链接，只有 `PUBLISHED` 表示平台已发布。卡片响应丢失后用原发布键查询，避免重复发帖。
