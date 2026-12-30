# 产品、依据与推广计划

使用前确认 [商户与命令](../SKILL.md)。任何写入先读 [确认与恢复](confirmation.md)。

## 选定产品

1. 用 `product-list --keyword <名称>` 查营销档案，按 `product-get <productKey>` 回读。产品业务键、档案版本 ID、版本号和 OMS 商品 SKU 分开使用。多条候选先请用户选定。
2. 建档用 `product-create <code>`，目标必须与 `profile.code` 一致。请求体含唯一 `requestKey` 和 `profile`。默认保存草稿。编辑用 `product-update <productKey>` 传当前 `version` 和完整档案，先把要保留的字段从原档案中列出。默认规则调整会影响自动获客，需要单独讲清。
3. 激活前检查简介、目标受众、卖点、来源、模块和场景。每个模块都应有使用场景。用 `product-state <productKey>` 执行 ACTIVATE、DISABLE 或 RESTORE。删除只用 `product-delete <productKey>`，先看关联活动和版本，再由服务端判定是否可删。
4. 核对依据用 `evidence-list --product-key <key>`。导入先运行 `evidence-preview`，报告错误行与重复数。修正或替换行后重新预览。用原输入加返回的 `previewDigest` 调用 `evidence-confirm <productKey>`。由有权限的审核人使用 `evidence-review <evidenceId>` 核实或撤销。
5. 用 `asset-list --product-key <key>` 查素材。在已获授权的情况下用原 `cms-media upload` 上传图片，然后 `asset-add <productKey>` 登记。活动图片使用符合服务端要求的 JPEG。确认授权依据、到期时间和用途后再调用 `asset-rights <assetId>`。竞品、广告、参考资料不得当成许可图片使用。

## 活动与计划

先查 `campaign-list --product-key <key>` 防止重复建档。用 `campaign-create` 新建，核对激活的产品版本和活动时区。要做演练时明确 `isTest: true`。读取 `campaign-get <campaignId>`，计划编辑使用 `plan.version`，活动状态变更使用 `campaign.version`。

用 `plan-update <campaignId>` 逐步保存。每次带上一步返回的计划版本。一步只发送本步变更，避免旧值覆盖其他步骤。

| step | 可改的内容 |
|---|---|
| 1 | 顶层 name、productKey，fields 为空对象。换产品前先确认对草案的影响 |
| 2 | audience、startsOn、endsOn、zone、count |
| 3 | moduleIds、sceneIds、custom |
| 4 | evidenceIds |
| 5 | selected、excluded、feedback |
| 6 | style、assetIds |
| 7 | accountId、ruleId、pageVersionId、hoursPerPost、hoursPerDay、advanceHours |
| 8 | localTime、locked |

用 `topic-suggest <campaignId>` 查看候选，选择后再保存。用 `plan-preview <campaignId>` 查看排期、冲突、替换和撤销影响。确认用户接受的范围后，`plan-confirm <campaignId>` 携带原版本、摘要、请求键及明确接受的 `acceptItemIds`，返回 `planId` 和 `itemIds`。进入 [图文与审核](posts.md)。

暂停、恢复、结束、归档使用 `campaign-state <campaignId>`，说明原因。暂停或结束可能撤销待发任务，逐项核对已取消及仍在途的内容。操作回查用 `operation-list`。
