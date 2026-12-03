# 会话图片与异常恢复

## 附件选择与上传

1. 用户授权把指定图片用于当前 CMS 内容后，调用 `oms_cli({"args":["attachments","list"]})`，使用返回的真实 `reference/source/messageId/index/name/mimeType`。这是 Native 扩展，不是独立 CLI 命令。`source=user` 是用户附件，`source=generated` 是可信的 AI 生成原图。
2. 每页最多 5 张，使用返回的 `nextCursor` 通过 `--before` 翻页，找到所需图片即可停止。结果按新到旧排列。用户附件引用为 `attachment:<message-id>:<index>`；`index` 是原消息全部附件（含文档）的零基下标，不是第几张图片。用户说“第二张图”时，找到相应消息的所有图片，按原始 `index` 升序选择第二个引用。消息不明确时先澄清。
3. 历史生成图引用为 `generated:<message-id>:<tool-call-id>:<file-index>`；当前轮生成图引用为 `generated-live:<turn-id>:<tool-call-id>:<file-index>`，其 `messageId` 为 `null`。生成图按生成任务和用途确认，多次生成时不按文件名猜测。只使用列表真实返回的引用，不自行拼接。
4. 依照用户选择的图片顺序逐个上传，用户附件和生成图可混合使用。保留“图片引用 → fileId”映射，不以同名文件认定相同图片，不重复上传已取得有效 `fileId` 的同一引用。

```json
{"args":["cms-media","upload","generated:actual-message-id:actual-tool-id:0","--yes"]}
```

上例各 ID 和 index 只是格式示意，执行时必须替换为实际列表结果。Native 只从当前用户、租户、商户有权访问的当前会话读取图片原图，物化临时文件后运行 CLI，并在完成、失败、超时或取消后清理。不要传本地路径、URL、base64、预览图、一次性分享链接、猜测引用或其他会话 ID。

`generated-live:` 只在当前运行轮次有效。轮次结束、停止、重置或断开后不能继续用于写入，应重新列出历史引用；不得把旧引用改写成 `generated:`。列表中的 `generationStatuses` 表示生成中、缺少原图元信息、失败或结果冲突，应如实说明，不轮询历史、不重新生成或要求用户下载重传来掩盖问题。

CLI 校验扩展名、魔数、实际大小和可选 `--sha256`；只接受 JPEG/PNG，单张最大 5 MiB。上传到 OMS 文件服务的 multipart 字段为 `file`，结果含 `fileId/kind/mimeType/fileSize/sha256/originalName`。`fileId` 用于保存 CMS 内容；商品上传的外部 URL 不能代替它。历史附件 `size` 仅是元数据，不是实际大小校验。

## 失败处理

| 情况 | 行动 |
|---|---|
| 登录失效 / 缺商户 | 告知用户在 OMS 恢复登录或选择商户，不索要 token，不重复写 |
| 宿主只读 / 审批拒绝 | 停止相应写操作，保留已完成结果 |
| 文件无效 / 引用失效 / 跨用户、会话、租户或商户 | 说明具体问题，重新列出当前会话有效图片，不访问其他路径或 URL |
| 更新版本冲突 | 重新查询并展示冲突，不能自动覆盖；涉及发布方案变化须重新确认 |
| 上传结果不明或无有效文件 ID | 不自动重传；保留已知元信息并提示核实，不编造文件 ID |
| 保存成功但回读失败 | 使用错误中的 `contentId` 查询，不再创建 |
| 创建内容请求结果不明 | 查询内容列表和详情；无法唯一确定时停止，不能仅凭同名标题认定是本次内容 |
| 发布提交超时 / 无完整任务 ID | 按内容、账号、时间范围查询任务，并核对准确 `revisionId`；无法唯一确定时报告未知，不能再次提交 |

CMS 写端点未支持接口重放去重，`--idempotency-key` 不能提供安全重试保证。Native 执行器有超时上限；多账号平台校验可能超过该时限，子进程被终止不代表服务端未执行。不要拆批重发或更换幂等键来“恢复”。

## 逐账号结果

保留并查询每个 `publicationId`，按账号展示状态、错误、外部帖子链接；只展示平台返回的公开帖子链接，不回显媒体签名下载链接。

- `SCHEDULED/READY_TO_DISPATCH`：已预约或等待调度，未公开。
- `SUBMITTING/PROCESSING`：平台提交中或处理中，不报告成功。
- `PUBLISHED`：确认发布；链接未返回时如实说明。
- `REJECTED/FAILED`：展示原因；需要人工重试时先确认原版本、账号和重试后立即提交的效果，再使用状态机允许的重试命令。
- `UNKNOWN`：先查询，必要时 `publication-reconcile` 再回查；不能自动重发或重试。
- `CANCELLED`：已取消或已被重试后继替代；结合 `previousPublicationId` 和后继任务解释。

只读查询可缩小范围重查一次。仍在处理时保留任务 ID 并告知用户稍后查询；不持续占用会话轮询，不把部分成功写成全成功。
