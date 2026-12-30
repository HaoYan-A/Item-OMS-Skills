# 落地页与评论自动私信

所有修改先读 [确认与恢复](confirmation.md)。此流程按商户、活动、账号和页面版本核对。

1. 用 `page-list --campaign-id <id>` 查询已有页面及链接。使用 `page-create <campaignId>` 保存语言、文案、按钮、隐私提示、提示版本和可选封面。用 `page-action <pageId>` 依次提交经授权的 APPROVE 和 PUBLISH，每步回读取得新版号。下线 RETIRE 前说明已投放链接的影响。
2. 选择已上线版本和绑定账号的活动。先用 `link-create <campaignId>` 传 `placement: VERIFY` 和 `pageVersionId`。仅使用服务端返回的 OMS 域名链接。需要受控演练时请授权测试人员通过页面提交，凭测试回执核验 `link-verify <linkId>`，请求体可用 `proofRef` 指定回执。不能虚构回执，也不自动提交个人信息。
3. 用 `rule-list --product-key <key>` 和 `rule-list --campaign-id <id>` 查默认规则、活动覆盖和版本。用 `rule-save <target>` 保存。产品默认规则的目标是产品业务键并传对应产品版本，活动覆盖的目标是活动 ID 并传对应活动版本。请求体始终包含产品业务键，活动覆盖另含 campaignId。模板只能含一个 `{link}`，禁止直接写网址。核对关键词去重、有效期和语言。
4. `rule-state <ruleId>` 按规则的当前版本启停。启动前确认外发范围。帖子文案要清楚说明留言关键词和将收到的内容。命中后由服务端生成 COMMENT_DM 链接并发送私信。手动创建仅支持 VERIFY、BIO 两类，不需要给每篇普通帖子手动添加可点击链接。
5. 排查顺序为 `account-health <accountId>`、已发布记录、已生效的规则和页面、`comment-list` 的命中决定及原因、`reply-list` 的回执与异常。按需用 `engagement-options --type campaign` 选择活动。UNKNOWN 表示待核查，不主动补发。平台回执、访客点击、提交线索是三个独立结果。
