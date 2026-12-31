# GTM 市场增长中心命令

本页命令统一接在 `oms cms` 后面，外部 CLI 推荐 `oms --output json cms …`。内置宿主调用 `oms_cli` 时，参数从 `cms` 开始。使用已核实的商户 ID 字符串，在 `args` 同级传入 `merchantId`。先检查本机 `oms cms --help` 或宿主命令清单。找不到对应命令时，升级 CLI 或转 GTM 页面。普通发布、账号及视频命令见 [CMS 分册](cms.md)。

## 查询

- 分页使用 `--page` 和 `--size`，页号从 1 开始，每页 1 至 100 条。ID 保持十进制字符串。产品业务键取自 `product-list` 的 `productKey`。选项命令仅在用户需要筛选时调用，`--type` 取 `product`、`campaign` 或 `account`。
- 互动筛选支持分页以及 `--campaign-id`、`--publication-id`、`--account-id`、`--keyword`、`--status`、`--from`、`--to`、`--is-test`。互动与审核队列的起止时间使用带偏移的 ISO 时间。排除测试数据时显式传 `--is-test false`。
- 归因筛选支持 `--product-key`、`--campaign-id`、`--account-id`、`--publication-id`、`--placement`、`--from`、`--to`、`--is-test`。入口取 `COMMENT_DM` 或 `BIO`。线索和归因按活动时区使用 YYYY-MM-DD，默认排除测试流量。工作台用商户当地日期传 `--today`，缺省按服务端 UTC 日期。
- 工作台一次查询获取授权内指标。无需每次先调用 `campaign-access`。缺失指标不能当零。诊断时 `--action` 用相应的读取动作，例如 `CMS_PRODUCTS_READ`。只查线索数量优先用归因汇总。非必要不读取明文。

| 命令 | 参数 | 用途 |
|---|---|---|
| `workbench` | `--today` | 按商户当天日期传 today，返回获授权的指标、进度、最近活动和状态。未授权指标不补零 |
| `campaign-access` | `--action` | 仅用于诊断指定读取权限和启用状态，正常业务命令不先调用它 |
| `operation-list` | `分页` | 分页查看活动操作记录 |
| `product-list` | `分页 --keyword --state --linked --sort` | 支持状态、关键词、关联和排序，限营销产品 |
| `product-get` | `<productKey> --revision-no` | 按 productKey 查详情，支持 revisionNo |
| `evidence-list` | `--product-key (必填)` | 按 productKey 查产品依据 |
| `asset-list` | `--product-key (必填) --trash` | 按产品查素材及回收状态 |
| `campaign-list` | `分页 --keyword --product-key --state --owner-id` | 产品、状态、关键词及负责人筛选 |
| `campaign-get` | `<campaignId>` | 读取活动及计划版本 |
| `review-list` | `分页 --campaign-id --state --unscheduled --keyword --from --to --is-test` | 跨活动审核队列，支持待审核和已通过未排期 |
| `item-list` | `<campaignId> --trash` | 单个活动的内容和回收记录 |
| `item-get` | `<itemId>` | 读取具体内容、版本、历史和审批状态 |
| `account-health` | `<accountId>` | 查询账号互动能力与异常 |
| `distribution-by-request-key` | `--request-key (必填)` | 超时后按原请求键恢复，仍需发布权限 |
| `rule-list` | `--product-key --campaign-id` | 查看产品默认规则和活动覆盖规则 |
| `comment-list` | `互动筛选` | 查询评论匹配记录 |
| `reply-list` | `互动筛选` | 查询私信结果及异常，不提供强制重发 |
| `engagement-options` | `分页 --type (必填)` | 仅在需要时查询本权限内的筛选项 |
| `page-list` | `--campaign-id` | 查询版本、状态和关联活动 |
| `lead-list` | `归因筛选 分页 --receipt-no` | 仅返回脱敏列表，默认排除测试数据 |
| `lead-get` | `<leadId> (敏感查询，需确认)` | 敏感单条明文，显式授权、实时鉴权、审计，普通 Agent 默认不调用 |
| `lead-options` | `分页 --type (必填)` | 按所需类型读取线索筛选项 |
| `attribution-overview` | `归因筛选` | 总览、渠道入口和每日数据 |
| `attribution-campaigns` | `归因筛选 分页` | 按推广活动分组 |
| `attribution-posts` | `归因筛选 分页` | 按帖子分组 |
| `attribution-events` | `归因筛选 分页 --receipt-no` | 保留服务端脱敏口径，按回执回溯，不调用线索详情 |
| `attribution-options` | `分页 --type (必填)` | 独立按归因权限获取筛选项 |

```bash
oms --output json cms workbench --today 2026-12-30
oms --output json cms product-list --state ACTIVE --size 20
oms --output json cms review-list --state APPROVED --unscheduled true --is-test false
oms --output json cms reply-list --status FAILED --is-test false
oms --output json cms attribution-posts --from 2026-12-01 --to 2026-12-30 --placement COMMENT_DM
```

## 预览与操作

表内每个命令都需要 `--data`。内置宿主使用其支持的输入方式。外部终端可传 JSON 字符串、`@文件` 或 `-` 从标准输入读取。先用 `oms cms input-schema <命令> --summary` 查看必需字段和离线示例，去掉 `--summary` 查看嵌套结构和枚举。示例是虚构数据，操作时使用实际查询的对象、版本与全新业务请求键。

| 命令和位置参数 | 操作 | 必填 JSON 字段 | 用途 |
|---|---|---|---|
| `product-create <code>` | 确认 | `requestKey`、`profile` | 传 requestKey 和 profile，默认草稿 |
| `product-update <productKey>` | 确认 | `version`、`profile` | 携带当前 version 保存新版本，冲突回读 |
| `product-state <productKey>` | 确认 | `version`、`action` | 激活、停用、恢复，要求版本及确认 |
| `product-delete <productKey>` | 确认 | `version` | 指定产品和版本，按服务端可删条件执行，强确认 |
| `evidence-preview` | 预览 | `productKey`、`rows` | 预览导入，保留摘要 |
| `evidence-confirm <productKey>` | 确认 | `productKey`、`rows`、`previewDigest` | 携带原始输入和 previewDigest 确认 |
| `evidence-review <evidenceId>` | 确认 | `version`、`reviewState` | 核实或撤销依据，检查 version |
| `asset-add <productKey>` | 确认 | `rights`、`productKey`、`name`、`sourceKind`、`fileId` | 登记素材并校验来源、使用范围和文件 |
| `asset-rights <assetId>` | 确认 | `rights`、`version` | 变更授权或回收状态，检查版本和确认 |
| `campaign-create` | 保存 | `requestKey`、`name`、`productKey` | 指定产品版本，支持从已有活动复制，绑定 requestKey |
| `plan-update <campaignId>` | 保存 | `version`、`step`、`fields` | 按步骤保存，校验 version 与 fields |
| `topic-suggest <campaignId>` | 预览 | `version` | 取得选题建议，不默认采纳 |
| `plan-preview <campaignId>` | 预览 | `version` | 按版本生成排期预览，列出冲突及变更 |
| `plan-confirm <campaignId>` | 确认 | `requestKey`、`version`、`previewDigest` | 绑定 version、previewDigest、requestKey 和受影响内容 |
| `campaign-state <campaignId>` | 确认 | `version`、`action`、`reason` | 暂停、恢复、结束、归档，显示影响范围并确认 |
| `item-create <campaignId>` | 保存 | `title`、`caption`、`fileId`、`angle`、`accountId`、`ruleId`、`pageVersionId` | 在活动内新建图文 |
| `item-update <itemId>` | 确认 | `title`、`caption`、`fileId`、`accountId`、`ruleId`、`pageVersionId`、`itemVersion`、`contentVersion` | 核对 itemVersion 和 contentVersion，不隐式撤销排期 |
| `item-preflight <itemId>` | 预览 | `revisionId` | 按 revisionId 对当前稿件进行服务端预检 |
| `item-review <itemId>` | 确认 | `revisionId`、`itemVersion`、`reviewDigest`、`action` | 提交、评论、通过或退回，按操作核对版本、清单及审核摘要 |
| `item-trash <itemId>` | 确认 | `trashed`、`itemVersion` | 回收或恢复，涉及撤销排期时单独确认 |
| `distribution-create <itemId>` | 确认 | `requestKey`、`action`、`itemVersion`、`accountId`、`approvalId`、`revisionId`、`scheduleZone` | 立即发布、排期或改期，绑定稿件、审批、账号、时区和请求键 |
| `distribution-action <distributionId>` | 确认 | `action`、`requestKey`、`publicationId` | 指定 publicationId 与请求键，按状态取消、对账或明确重试 |
| `rule-save <target>` | 确认 | `productKey`、`version`、`rule` | 保存关键词、唯一链接占位符、有效时间和版本 |
| `rule-state <ruleId>` | 确认 | `version`、`enabled` | 启停规则，提示对真实外发的影响 |
| `page-create <campaignId>` | 保存 | `locale`、`blocks`、`noticeVersion` | 创建落地页版本，核对素材和隐私说明 |
| `page-action <pageId>` | 确认 | `version`、`action` | 审核、上线或下线，分别核对权限 |
| `link-create <campaignId>` | 确认 | `placement`、`pageVersionId` | 仅 VERIFY 或 BIO，使用已上线页面，返回服务端生成的链接 |
| `link-verify <linkId>` | 确认 | 空对象或指定回执 | 核验真实存在的测试提交回执，写入验证记录 |

- 预览命令请求服务端，但没有业务写入。只读宿主依然需要服务端授权。保存需要用户授权。标为确认的操作由终端要求操作者确认。内置宿主没有匹配的确认能力时停在预览，引导至 GTM 页面。不得自行传 `--yes`。所有操作的 `--dry-run` 只在本地展示请求计划。
- `product-create` 位置参数与 `profile.code` 一致。指定 `productKey` 的集合操作需与请求体一致。`rule-save` 的目标按作用范围填写，活动覆盖填 campaignId，产品默认填 productKey。启用规则前核对关键词、有效时间和模板中的唯一 `{link}`。
- 计划步骤及图文审核见 [GTM 操作指南](../../oms-gtm/SKILL.md)。版本或摘要冲突后回读并重新确认。提交分发超时保留原始 `requestKey`，用 `distribution-by-request-key` 查询，不重复发起。真实状态用 `publication-get` 核对。活动重试通过 `distribution-action` 操作，禁止通过普通 `publish` 代替。

```bash
oms cms input-schema plan-update --summary
oms cms product-create DEMO --data '{"requestKey":"demo-create","profile":{"code":"DEMO","name":"Demo product"}}' --dry-run
oms cms plan-preview 42 --data '{"version":2}' --dry-run
oms cms item-preflight 42 --data '{"revisionId":"46"}' --dry-run
oms cms rule-save demo --data '{"productKey":"demo","version":1,"rule":{"keywords":["DEMO"],"replyTemplate":"Details: {link}"}}' --dry-run
```

## 竞品研究和候选稿

命令统一接在 `oms cms` 后。写操作通过 `--data` 传 JSON，运行 `input-schema <命令>` 核对字段与示例。需确认的管理操作由授权终端本人执行。主聊天只使用获准查询、无副作用预览和用户要求的候选暂存，正式保存、审核和分发转至 GTM。

| 命令 | 参数 | 用途 |
|---|---|---|
| `research-products` | `分页 --keyword` | 查当前已启用的自有产品摘要，支持独立研究 |
| `competitor-list` | `分页 --keyword --status --product-key` | 查询候选、已确认、归档或排除的产品 |
| `competitor-get <competitorId>` | 仅位置参数 | 查看产品、别名、版本与可比关系 |
| `competitor-create` | `--data` | 保存候选，不启动采集 |
| `competitor-action <competitorId>` | `--data` | 确认更新档案、激活、排除、归档、恢复或合并。UPDATE 传完整档案，MERGE 同时传 targetId |
| `competitor-compare` | `--product-key --ids` | 选 1 至 3 个竞品，ID 逗号分隔 |
| `research-sources` | `分页 --competitor-id` | 查看来源、有效期与调度 |
| `source-save <url或query>` | `--data` | 确认创建获准来源。PAGE、FEED 用 URL，SEARCH 用完整检索词作确认目标。SEARCH 可另传 `url` 限定 HTTPS 站点根地址，仅授予 READ，返回待核产品链接 |
| `source-action <sourceId>` | `--data` | 确认启用 ENABLE、停用 DISABLE 或撤权 REVOKE |
| `research-start <sourceId>` | `--data` | 确认排队。返回 runKey 后按原 UUID 查询。单页 PAGE 的 pages 为 1 |
| `research-runs` | `分页 --source-id` | 查看后台任务，不触发采集 |
| `research-status <runKey>` | 仅位置参数 | 查作业进度、游标和失败原因 |
| `research-control <runKey>` | `--data` | 确认取消 CANCEL 或从失败处重试 RETRY |
| `change-list` | `分页 --keyword --status --competitor-id --source-id` | 按来源查询待审、变更和历史记录，受限原文不得转入模型 |
| `research-review <contentVersionId>` | `--data` | 确认核验 APPROVE、驳回 REJECT 或撤回 REVOKE，附理由 |
| `reference-list` | `分页 --product-key --item-id --query --market --channel --from --to` | 查有参考授权的已核内容，默认 3 条。日期 YYYY-MM-DD，按活动锁定的产品校验 |
| `reference-get <contentVersionId>` | 仅位置参数 | 查看已核原文版本的角度、结构及限制 |
| `reference-usage` | `分页 --revision-id --content-version-id` | 按稿件修订或参考版本查实际采用 |
| `reference-preview` | `--data` | 预览 EDIT 或 SCHEDULE，详见下方，无业务写入 |
| `proposal-create` | `--data` | 按用户明确要求暂存本人候选，返回目标链接和有效期，无正式修改 |

改稿预览 EDIT 传 changes 和 references。每条引用为 contentVersionId、angleKey 和实际改变的 field。已有稿必须提供 itemId、itemVersion、revisionId、contentVersion。新稿至少提供 title、angle、caption。排期预览 SCHEDULE 只针对已批准稿，传 itemId、itemVersion、revisionId、scheduleZone，预约另传带偏移的未来 scheduledAt。不要混传其他动作字段。

候选只在 GTM 页面确认。按候选号和 previewDigest 核对授权、商户、修订与草稿。普通 CMS 发布确认不能代替活动审批。查询、预览不代表正式采用或发布。不得把未获模型处理授权的来源、运营后台凭证或原图传给模型。
完整操作与链接恢复见 [竞品参考](../../oms-gtm/references/competitors.md)。
