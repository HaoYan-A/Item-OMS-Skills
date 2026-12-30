# 线索与独立归因

- 先明确时间区间和活动时区。线索与归因的 `--from` 和 `--to` 使用 YYYY-MM-DD。评论记录和审核队列使用带偏移的时间戳。默认查看正式数据，验收数据单独用 `--is-test true` 查询。VERIFY 的测试提交不能计为正式获客。
- 选项按当前权限分别查 `lead-options` 或 `attribution-options`，`--type` 为 product、campaign 或 account。不要为了补筛选项去取无权访问的产品、线索或全量账号。
- 查看整体漏斗用 `attribution-overview`，按推广和帖子分别用 `attribution-campaigns` 与 `attribution-posts`。入口 `--placement COMMENT_DM` 表示评论私信，BIO 表示主页链接。按 `--campaign-id`、`--publication-id` 或 `--account-id` 核实范围。归因回溯用 `attribution-events --receipt-no <回执>`，无需读取线索联系方式。
- 按返回字段区分帖子、命中评论、去重评论用户、私信接受、失败、未知、独立访客和线索。转化率 `rate` 为已转化的去重访客占独立访客的百分比。没有访客或存在无法匹配访客的线索时保留空值并说明原因。不可把线索数直接除以访客数，也不可相加每日去重数当作整段去重数。
- 用 `lead-list` 查看脱敏结果。用户明确要求处理某一条且有权访问时，按 [敏感读取约定](confirmation.md) 处理 `lead-get <leadId>`。只读宿主和只有归因权限的用户不能获取明文。禁止批量遍历详情、将联系人写入日志或用 SQL 补查。到线索进入 GTM 即止，不产生销售单或预约。
