# CMS 内容与视频命令

内置工作台使用 `oms_cli`，参数数组从资源名开始。所有 ID 用字符串，租户与商户取当前上下文。查询可由前台执行，草稿、上传、渲染操作交给获准写入的 Worker。工作台关闭该商户写入时，可继续查询原内容与任务。

| 操作 | 命令 |
|---|---|
| 找账号、草稿及版本 | `cms accounts`、`cms content-list`、`cms content-get <contentId>`、`cms revisions <contentId>` |
| 导入用户选定的图片或配音 | `cms-media upload <工作区相对路径>`、`cms-media upload-audio <工作区相对路径>` |
| 新建或改草稿 | `cms content-create --data <JSON>`、`cms content-update <contentId> --data <JSON>`，正文为 `{title,body,fileIds}`，更新另带当前 `version` |
| 查发布批次或账号任务 | `cms publication-by-request-key --request-key <原发布键>`、`cms publication-list --content-id <contentId>`、`cms publication-get <publicationId>` |
| 对账平台结果 | 确认目标处于 `UNKNOWN` 后，用 `cms publication-reconcile <publicationId>` 请求对账，再读原任务 |
| 查看可用视频模式、历史和进度 | `cms-video capabilities`、`cms-video history`、`cms-video status <jobId>` |
| 提交与找回视频 | `cms-video create --data <JSON>`、`cms-video by-request-key --request-key <原渲染键>` |
| 继续生成或应用成片 | 服务端返回 `canRetry` 且用户要求继续时用 `cms-video retry <jobId> --yes`；草稿冲突时按用户选择用 `cms-video apply <jobId> --yes --data <JSON>` |

发布、预约、取消及人工重试由前台 `cms_publication_confirm` 准备并核对业务确认卡。Worker 在报告中给出真实的内容 ID、版本、媒体文件或作业 ID。用户在工作台的 CMS 编辑器上传 MP4，Agent 接收 CMS 草稿或媒体引用。用户图片与生成图均从用户明确选定的工作区文件读取，保留顺序。
