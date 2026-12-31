# GTM 市场增长中心

77 个商户运营接口。使用同站 GTM 网关、当前登录用户的 `Authorization: Bearer …`、`x-tenant-id` 和 `x-merchant-id`。独立内容与视频见 [CMS 分册](cms.md)。商户标识及各实体 ID 保留十进制字符串，路径中的产品业务键按单个路径段编码。

- GET 使用查询参数，其他方法使用 JSON 请求体，包括删除产品。星号表示必填。路径变量不重复放入正文。同一参数只传一个值。分页使用 pageNo、pageSize，默认 1 和 10，每页最多 100 条。标准分页的 data 含 list、total。原生数组和复合响应保留原结构。
- 互动筛选包含分页、campaignId、publicationId、accountId、keyword、status、from、to、isTest。审核与互动时间使用带偏移的 ISO 时间戳。归因筛选含 productKey、campaignId、accountId、publicationId、placement、from、to、isTest。入口为 COMMENT_DM 或 BIO，按活动时区传 YYYY-MM-DD。测试开关以字符串 true 或 false 传入。各 options 的 type 使用 product、campaign、account，按当前权限获取候选。
- 创建产品、创建活动、计划确认及分发采用正文中的 requestKey。该键随一次操作生成，不能用 OMS 公共幂等头替代。遇到 401 重建登录态，403 核对权限，404 区分活动未启用与记录不存在，409 核对版本、摘要和状态。503 或结果未知时先回查，不盲目重发。
- 常规读取由服务端决定是否复用已核验的 GTM 权限。线索详情、写入和发布实时鉴权。归因与线索权限独立。内部鉴权、评论决策、平台回调及访客提交不属于本分册。

## 工作台与访问

| 方法与路径 | 查询参数或请求体字段 | 行为与约束 |
|---|---|---|
| `GET /gtm-api/v1/cms/campaign-workbench` | `today` | 按商户当天日期传 today，返回获授权的指标、进度、最近活动和状态。未授权指标不补零 |
| `GET /gtm-api/v1/cms/campaign-access` | `action` | 仅用于诊断指定读取权限和启用状态，正常业务命令不先调用它 |
| `GET /gtm-api/v1/cms/campaign-operations` | `分页` | 分页查看活动操作记录 |

## 自有产品

| 方法与路径 | 查询参数或请求体字段 | 行为与约束 |
|---|---|---|
| `GET /gtm-api/v1/cms/marketing-products` | `分页, keyword, state, linked, sort` | 支持状态、关键词、关联和排序，限营销产品 |
| `GET /gtm-api/v1/cms/marketing-products/{key}` | `revisionNo` | 按 productKey 查详情，支持 revisionNo |
| `POST /gtm-api/v1/cms/marketing-products` | `requestKey*, profile*, activate` | 传 requestKey 和 profile，默认草稿 |
| `POST /gtm-api/v1/cms/marketing-products/{key}/revisions` | `version*, profile*` | 携带当前 version 保存新版本，冲突回读 |
| `POST /gtm-api/v1/cms/marketing-products/{key}/actions` | `version*, action*` | 激活、停用、恢复，要求版本及确认 |
| `DELETE /gtm-api/v1/cms/marketing-products/{key}` | `version*` | 指定产品和版本，按服务端可删条件执行，强确认 |

## 资料与素材

| 方法与路径 | 查询参数或请求体字段 | 行为与约束 |
|---|---|---|
| `GET /gtm-api/v1/cms/evidence` | `productKey*` | 按 productKey 查产品依据 |
| `POST /gtm-api/v1/cms/evidence/preview` | `productKey*, rows*` | 预览导入，保留摘要 |
| `POST /gtm-api/v1/cms/evidence/confirm` | `productKey*, rows*, previewDigest*` | 携带原始输入和 previewDigest 确认 |
| `POST /gtm-api/v1/cms/evidence/{id}/review` | `version*, reviewState*` | 核实或撤销依据，检查 version |
| `GET /gtm-api/v1/cms/campaign-assets` | `productKey*, trash` | 按产品查素材及回收状态 |
| `POST /gtm-api/v1/cms/campaign-assets` | `rights*, proofRef, expiresAt, productKey*, name*, sourceKind*, fileId*, evidenceId, tags` | 登记素材并校验来源、使用范围和文件 |
| `PATCH /gtm-api/v1/cms/campaign-assets/{id}/rights` | `rights*, proofRef, expiresAt, version*, trashed` | 变更授权或回收状态，检查版本和确认 |

## 推广活动

| 方法与路径 | 查询参数或请求体字段 | 行为与约束 |
|---|---|---|
| `GET /gtm-api/v1/cms/campaigns` | `分页, keyword, productKey, state, ownerId` | 产品、状态、关键词及负责人筛选 |
| `GET /gtm-api/v1/cms/campaigns/{id}` | `—` | 读取活动及计划版本 |
| `POST /gtm-api/v1/cms/campaigns` | `requestKey*, name*, productKey*, productProfileId, copyFrom, isTest, zone` | 指定产品版本，支持从已有活动复制，绑定 requestKey |
| `PATCH /gtm-api/v1/cms/campaigns/{id}/plan` | `version*, step*, fields*, name, productKey` | 按步骤保存，校验 version 与 fields |
| `POST /gtm-api/v1/cms/campaigns/{id}/topics/suggest` | `version*` | 取得选题建议，不默认采纳 |
| `POST /gtm-api/v1/cms/campaigns/{id}/plan/preview` | `version*` | 按版本生成排期预览，列出冲突及变更 |
| `POST /gtm-api/v1/cms/campaigns/{id}/plan/confirm` | `requestKey*, version*, previewDigest*, acceptItemIds` | 绑定 version、previewDigest、requestKey 和受影响内容 |
| `POST /gtm-api/v1/cms/campaigns/{id}/actions` | `version*, action*, reason*` | 暂停、恢复、结束、归档，显示影响范围并确认 |

## 图文与审核

| 方法与路径 | 查询参数或请求体字段 | 行为与约束 |
|---|---|---|
| `GET /gtm-api/v1/cms/campaign-items` | `分页, campaignId, state, unscheduled, keyword, from, to, isTest` | 跨活动审核队列，支持待审核和已通过未排期 |
| `GET /gtm-api/v1/cms/campaigns/{id}/items` | `trash` | 单个活动的内容和回收记录 |
| `GET /gtm-api/v1/cms/campaign-items/{id}` | `—` | 读取具体内容、版本、历史和审批状态 |
| `POST /gtm-api/v1/cms/campaigns/{id}/items` | `title*, caption*, fileId*, angle*, cta, evidenceIds, style, accountId*, ruleId*, pageVersionId*` | 在活动内新建图文 |
| `POST /gtm-api/v1/cms/campaign-items/{id}/revisions` | `title*, caption*, fileId*, angle, cta, evidenceIds, style, accountId*, ruleId*, pageVersionId*, itemVersion*, contentVersion*, cancelSchedule` | 核对 itemVersion 和 contentVersion，不隐式撤销排期 |
| `POST /gtm-api/v1/cms/campaign-items/{id}/preflight` | `revisionId*` | 按 revisionId 对当前稿件进行服务端预检 |
| `POST /gtm-api/v1/cms/campaign-items/{id}/reviews` | `revisionId*, itemVersion*, reviewDigest*, action*, reason, blockKey, checklist` | 提交、评论、通过或退回，按操作核对版本、清单及审核摘要 |
| `POST /gtm-api/v1/cms/campaign-items/{id}/trash` | `trashed*, itemVersion*, cancelSchedule` | 回收或恢复，涉及撤销排期时单独确认 |

## Instagram 分发

| 方法与路径 | 查询参数或请求体字段 | 行为与约束 |
|---|---|---|
| `GET /gtm-api/v1/cms/social-accounts/{id}/engagement-health` | `—` | 查询账号互动能力与异常 |
| `POST /gtm-api/v1/cms/campaign-items/{id}/distributions` | `requestKey*, action*, itemVersion*, accountId*, approvalId*, revisionId*, scheduleZone*, scheduledAt, distributionId` | 立即发布、排期或改期，绑定稿件、审批、账号、时区和请求键 |
| `POST /gtm-api/v1/cms/distributions/{id}/actions` | `action*, requestKey*, publicationId*` | 指定 publicationId 与请求键，按状态取消、对账或明确重试 |
| `GET /gtm-api/v1/cms/distributions/by-request-key` | `requestKey*` | 超时后按原请求键恢复，仍需发布权限 |

## 评论获客

| 方法与路径 | 查询参数或请求体字段 | 行为与约束 |
|---|---|---|
| `GET /gtm-api/v1/cms/engagement/rules` | `productKey, campaignId` | 查看产品默认规则和活动覆盖规则 |
| `POST /gtm-api/v1/cms/engagement/rules` | `productKey*, campaignId, version*, rule*` | 保存关键词、唯一链接占位符、有效时间和版本 |
| `POST /gtm-api/v1/cms/engagement/rules/{id}/actions` | `version*, enabled*` | 启停规则，提示对真实外发的影响 |
| `GET /gtm-api/v1/cms/engagement/comments` | `互动筛选` | 查询评论匹配记录 |
| `GET /gtm-api/v1/cms/engagement/replies` | `互动筛选` | 查询私信结果及异常，不提供强制重发 |
| `GET /gtm-api/v1/cms/engagement/options` | `分页, type*` | 仅在需要时查询本权限内的筛选项 |

## 落地页与链接

| 方法与路径 | 查询参数或请求体字段 | 行为与约束 |
|---|---|---|
| `GET /gtm-api/v1/cms/landing-pages` | `campaignId` | 查询版本、状态和关联活动 |
| `POST /gtm-api/v1/cms/campaigns/{id}/pages` | `locale*, blocks*, noticeVersion*, coverFileId` | 创建落地页版本，核对素材和隐私说明 |
| `POST /gtm-api/v1/cms/pages/{id}/actions` | `version*, action*` | 审核、上线或下线，分别核对权限 |
| `POST /gtm-api/v1/cms/campaigns/{id}/links` | `placement*, pageVersionId*` | 仅 VERIFY 或 BIO，使用已上线页面，返回服务端生成的链接 |
| `POST /gtm-api/v1/cms/links/{id}/verify` | `proofRef` | 核验真实存在的测试提交回执，写入验证记录 |

## 线索

| 方法与路径 | 查询参数或请求体字段 | 行为与约束 |
|---|---|---|
| `GET /gtm-api/v1/cms/leads` | `分页, 归因筛选, receiptNo` | 仅返回脱敏列表，默认排除测试数据 |
| `GET /gtm-api/v1/cms/leads/{id}` | `—` | 敏感单条明文，显式授权、实时鉴权、审计，普通 Agent 默认不调用 |
| `GET /gtm-api/v1/cms/leads/options` | `分页, type*` | 按所需类型读取线索筛选项 |

## 独立归因

| 方法与路径 | 查询参数或请求体字段 | 行为与约束 |
|---|---|---|
| `GET /gtm-api/v1/cms/attribution/overview` | `归因筛选` | 总览、渠道入口和每日数据 |
| `GET /gtm-api/v1/cms/attribution/campaigns` | `分页, 归因筛选` | 按推广活动分组 |
| `GET /gtm-api/v1/cms/attribution/posts` | `分页, 归因筛选` | 按帖子分组 |
| `GET /gtm-api/v1/cms/attribution/events` | `分页, 归因筛选, receiptNo` | 保留服务端脱敏口径，按回执回溯，不调用线索详情 |
| `GET /gtm-api/v1/cms/attribution/options` | `分页, type*` | 独立按归因权限获取筛选项 |

## 输入与结果示例

以下为合成数据。JSON 示例仅展示字段，版本、商户、账号、请求键和审批依据必须来自真实上下文。CLI 可用 `oms cms input-schema <命令>` 离线读取完整写请求结构。

### 工作台与产品

`campaign-access` 的 action 支持 CMS_READ、CMS_PRODUCTS_READ、CMS_ENGAGEMENT_READ、CMS_LEADS_READ、CMS_ATTRIBUTION_READ，返回布尔值。工作台 today 传商户日历日期，缺省使用 UTC。返回的 data 如下，metrics 中的可选权限指标缺失时不补零。

```json
{"metrics":{"pending":0,"ready":1,"account":0,"today":2},"review":[],"recent":[],"totals":[{"state":"ACTIVE","total":1}]}
```

产品创建示例为 `{"requestKey":"demo-create","profile":{"code":"DEMO","name":"Demo product"}}`。保存后核对 productKey、profileId、version 与 revisionNo。修改提交完整 profile，激活时需要简介、受众、卖点、来源、模块和场景。修改 defaultRule 另需互动写权限。依据导入先预览 rows 中的 sourceKey、sourceType、observedAt、summary，检查 fresh、errors、duplicates 再携带原 rows 和摘要确认。素材授权为 LICENSED、REFERENCE_ONLY 或 PENDING。许可素材必须有 proofRef，图片必须是符合限制的 JPEG。

### 计划、图文与投递

活动详情的 data 含 campaign、product、plan、activeDraft、suggestions。计划更新使用 plan.version，按步骤限定 fields。1 选择产品，2 起止日期与时区，3 模块和场景，4 依据，5 选题，6 风格与素材，7 账号、规则、页面和工作量，8 发布时间。更换产品时先核对草案重置影响。确认计划后返回 planId 和 itemIds。

```json
{"step":2,"version":1,"fields":{"audience":"Retailers","count":3}}
```

图文修订提交 title、caption、fileId、accountId、ruleId、pageVersionId 与版本，后三类关联 ID 和 fileId 可显式传 null。新稿另需 angle。预检返回 hard、hold、tips。审核绑定 revisionId、reviewDigest、itemVersion，使用 SUBMIT、COMMENT、APPROVE、RETURN。评论和退回需 reason，批准前逐项完成 FACTS、MEDIA、CAPTION、REPLY、PAGE。用审批事件 ID 作为 approvalId。

```json
{"action":"publishNow","requestKey":"publish-demo","itemVersion":3,"accountId":"43","approvalId":"51","revisionId":"46","scheduleZone":"Asia/Shanghai"}
```

分发排期使用 schedule 和带偏移的未来 scheduledAt，改期使用 reschedule 并传原 distributionId。响应示例为 `{"distributionId":"11","publicationId":"12","publishBatchId":"13","status":"READY_TO_DISPATCH"}`。该状态表示等待投递。用原请求键查分发记录，再用 CMS publicationId 核实真实结果。对账 RECONCILE、取消 CANCEL、明确重试 RETRY 操作均定位到当前 publicationId。

### 获客、线索和归因

产品默认规则传产品版本，活动覆盖传 campaignId 和活动版本。规则关键词应唯一，模板只含一个 `{link}`。启停规则传规则自身的 version。示例为 `{"productKey":"demo","version":1,"rule":{"keywords":["DEMO"],"replyTemplate":"Details: {link}"}}`。

页面 blocks 需要 title、intro、button、notice，可加 highlights。页面动作按 APPROVE、PUBLISH、RETIRE 流转。页面列表同时返回 list 和 entries。创建链接使用已上线的 pageVersionId，返回 id 和 url。COMMENT_DM 链接由评论服务创建，客户端不模拟评论或访客。

线索列表默认排除测试，email 脱敏。明文详情受审计并禁止缓存。归因概览返回 total、entries、days 和 generatedAt。rate 按去重转化访客占独立访客的百分比计算，缺少访客关联或没有访客时为 null。归因事件不含联系人明文。

## 竞品研究和候选稿

| 方法与路径 | 查询参数或请求体字段 | 行为与约束 |
|---|---|---|
| `GET /gtm-api/v1/cms/research/products` | 分页 keyword | 查当前已启用的自有产品摘要，支持独立研究 |
| `GET /gtm-api/v1/cms/research/competitors` | 分页 keyword status productKey | 查询候选、已确认、归档或排除的产品 |
| `GET /gtm-api/v1/cms/research/competitors/{id}` | 仅路径参数 | 查看产品、别名、版本与可比关系 |
| `POST /gtm-api/v1/cms/research/competitors` | requestKey name vendor canonicalUrl summary aliases matches | 保存候选，不启动采集 |
| `POST /gtm-api/v1/cms/research/competitors/{id}/actions` | version action targetId | 确认更新档案、激活、排除、归档、恢复或合并。UPDATE 传完整档案，MERGE 同时传 targetId |
| `GET /gtm-api/v1/cms/research/compare` | productKey ids | 选 1 至 3 个竞品，ID 逗号分隔 |
| `GET /gtm-api/v1/cms/research/sources` | 分页 competitorId | 查看来源、有效期与调度 |
| `POST /gtm-api/v1/cms/research/sources` | requestKey kind competitorId url query market productKeys grantRef rights expiresAt frequency | 确认创建获准来源。PAGE、FEED 用 URL，SEARCH 必填 query，可用 HTTPS 根地址 url 限定站点，仅允许 READ |
| `POST /gtm-api/v1/cms/research/sources/{id}/actions` | version action | 确认启用 ENABLE、停用 DISABLE 或撤权 REVOKE |
| `POST /gtm-api/v1/cms/research/runs` | sourceId requestKey version pages limit | 确认排队。返回 runKey 后按原 UUID 查询。单页 PAGE 的 pages 为 1 |
| `GET /gtm-api/v1/cms/research/runs` | 分页 sourceId | 查看后台任务，不触发采集 |
| `GET /gtm-api/v1/cms/research/runs/{key}` | 仅路径参数 | 查作业进度、游标和失败原因 |
| `POST /gtm-api/v1/cms/research/runs/{key}/actions` | action | 确认取消 CANCEL 或从失败处重试 RETRY |
| `GET /gtm-api/v1/cms/research/changes` | 分页 keyword status competitorId sourceId | 按来源查询待审、变更和历史记录，受限原文不得转入模型 |
| `POST /gtm-api/v1/cms/research/reviews` | id version action reason | 确认核验 APPROVE、驳回 REJECT 或撤回 REVOKE，附理由 |
| `GET /gtm-api/v1/cms/research/cards` | 分页 productKey itemId query market channel from to | 查有参考授权的已核内容，默认 3 条。日期 YYYY-MM-DD，按活动锁定的产品校验 |
| `GET /gtm-api/v1/cms/research/cards/{id}` | 仅路径参数 | 查看已核原文版本的角度、结构及限制 |
| `GET /gtm-api/v1/cms/research/assets/{id}/{slot}` | 仅路径参数 | GTM 页面受控预览，返回 WebP，不能作为发布图片 |
| `GET /gtm-api/v1/cms/research/usage` | 分页 revisionId contentVersionId | 按稿件修订或参考版本查实际采用 |
| `POST /gtm-api/v1/cms/research/preview` | kind campaignId itemId itemVersion revisionId | 预览 EDIT 或 SCHEDULE，详见下方，无业务写入 |
| `POST /gtm-api/v1/cms/research/proposals` | 预览原输入 previewDigest requestKey | 按用户明确要求暂存本人候选，返回目标链接和有效期，无正式修改 |
| `GET /gtm-api/v1/cms/research/proposals/{id}` | 仅路径参数 | 仅在 GTM 页面读取本人候选，拒绝跨人、跨商户与过期 |

改稿预览 EDIT 传 changes 和 references。每条引用为 contentVersionId、angleKey 和实际改变的 field。已有稿必须提供 itemId、itemVersion、revisionId、contentVersion。新稿至少提供 title、angle、caption。排期预览 SCHEDULE 只针对已批准稿，传 itemId、itemVersion、revisionId、scheduleZone，预约另传带偏移的未来 scheduledAt。不要混传其他动作字段。

候选只在 GTM 页面确认。按候选号和 previewDigest 核对授权、商户、修订与草稿。普通 CMS 发布确认不能代替活动审批。查询、预览不代表正式采用或发布。不得把未获模型处理授权的来源、运营后台凭证或原图传给模型。
