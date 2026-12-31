# Instagram 活动图文、审核与分发

先读 [确认与恢复](confirmation.md)。活动图文一直在活动内操作。独立 CMS 草稿和视频走 `oms-cms`。

以下写入命令供有权的交互终端或具备对应可信确认能力的宿主使用。Super Agent 主聊只做查询与预览，按[候选稿流程](competitors.md)暂存后由本人进入 GTM 操作。审核人使用自己的身份和待审队列，不转发他人的候选链接。

1. 用 `review-list --state IN_REVIEW --is-test false` 查待审。用 `review-list --state APPROVED --unscheduled true --is-test false` 查待排期。具体活动用 `item-list <campaignId>`，再用 `item-get <itemId>` 核对当前稿件、历史版本和审核事件。
2. 有生效计划和剩余名额时可用 `item-create <campaignId>` 插入图文。修改用 `item-update <itemId>`，带上当前 `itemVersion` 和 `contentVersion`。确认图片、标题、完整正文、引导词、账号、规则和落地页版本。回收与恢复用 `item-trash <itemId>`。有排期时说明撤销影响，禁止自行传 `cancelSchedule: true`。
3. 用 `item-preflight <itemId>` 传 `revisionId`。硬性问题 `hard` 解决后再提交或批准。暂缓项 `hold` 未解除前不能安排发布，`tips` 单独说明。
4. 用 `item-review <itemId>` 同时传 `action`、`itemVersion`、`revisionId`、`reviewDigest`。提交用 SUBMIT。评论 COMMENT 和退回 RETURN 要说明原因。批准 APPROVE 前须逐项核实事实、素材、正文、回复和页面，清单是 FACTS、MEDIA、CAPTION、REPLY、PAGE。不得自行填满清单或替审核人同意。
5. 用 `cms accounts` 和 `account-health <accountId>` 核对 Instagram 账号及评论回复条件。核对活动状态、日期范围、平台开关和 [落地页](engagement.md)。从已批准的当前版本取得对应的审批事件 ID，不能拿提交或评论事件 ID 代替。
6. 确认卡或经授权的终端展示原商户、准确图文、账号、审核记录、时间及其时区。确认后 `distribution-create <itemId>` 传 `requestKey`、`itemVersion`、`accountId`、`approvalId`、`revisionId`、`scheduleZone` 和动作。立即发布用 publishNow，排期 schedule 增加带偏移的未来 `scheduledAt`，改期 reschedule 再增加原 `distributionId`。夏令时重复时段先明确偏移。
7. 保存 `distributionId`、`publicationId` 和原始请求键。READY_TO_DISPATCH 表示等待投递，SCHEDULED 表示已排期。用原命令 `cms publication-get <publicationId>` 回查真实状态和帖子链接。取消、对账及重试必须经活动的 `distribution-action <distributionId>`，不直接调用普通 CMS 发布动作。
