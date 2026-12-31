---
name: oms-gtm
description: 使用 OMS CLI 操作市场增长中心的自有产品、推广活动、Instagram 活动图文审核与分发、评论自动私信、落地页、线索及归因。适用于通过评论获客、查询活动待办和分析帖子转化。普通内容或视频发布用 oms-cms，账号粉丝与曝光日报用 oms-cms-analytics。
---

# 市场增长中心

先判断用户想查看、准备、审批还是对外发布。只查进度时直接读取对应数据。只要创意或文案时提供草案，不代为保存、上传或发布。线索进入 GTM 后结束本流程。

在 Cyberbot Super Agent 主聊中，竞品参考只取 GTM 已核内容。允许按需预览，用户明确要求进入送审、保存或排期步骤后可暂存候选，返回本人使用的 GTM 链接。正式保存、送审、审核与发布由用户在 GTM 操作。主聊不使用普通发布卡、直接写入命令或其他工具代办。

## 确认当前商户和可用命令

- 需要执行时使用宿主的 `oms_cli` 或已获授权的外部 `oms`。核对 `oms cms --help` 或宿主提供的命令清单。缺少所需命令时先升级 CLI 或转 GTM 页面。没有工具时只提供方案，不声称任务已完成。
- 首次操作、重新登录或切换租户与商户时，先用 `my-merchants list` 分页核对有权访问的商户。按用户指定的名称、短名或 ID 匹配。多个候选时展示名称和 ID 供选择。未匹配或无权访问时停止。不要用租户全部商户、历史链接或其他会话替代授权。
- 内置宿主先传 `{"args":["my-merchants","list"]}`。后续请求形如 `{"merchantId":"42","args":["cms","workbench","--today","2026-12-30"]}`。示例商户与日期须替换，商户 ID 用已核实的十进制字符串。用户与租户由宿主注入，不传令牌、地址或上下文覆盖参数。
- 外部终端使用同一已登录 profile，先核对 `oms context show`。分册中的独立子命令前加 `oms --output json cms`。已带 `cms` 或 `cms-media` 前缀时只加 `oms --output json`，例如 `oms --output json cms accounts`。复杂输入用 `input-schema <命令> --summary` 或完整的 `input-schema <命令>` 查询。不可向对话索取登录密钥。

## 按任务读取

| 用户要做的事 | 读取分册 |
|---|---|
| 看同行资料、对比产品、参考竞品优化图文、转入 GTM 确认或查实际采用 | [竞品与候选稿](references/competitors.md) |
| 建营销档案、查资料、创建或调整推广计划 | [产品与活动](references/campaigns.md) |
| 制作图文、送审、核对排期和投递结果 | [图文与审核](references/posts.md) |
| 核验落地页、设置评论关键词和自动私信、排查回复 | [落地页与自动获客](references/engagement.md) |
| 查看线索、追踪帖子效果、解释转化率 | [线索与独立归因](references/attribution.md) |
| 保存、修改、确认、重试、读取联系信息或处理超时 | [确认与恢复](references/confirmation.md) |

## 工作台

询问“今天要做什么”时，按当前商户日期只调用一次 `workbench --today YYYY-MM-DD`。汇报待审 `pending`、已通过待排期 `ready`、进行中活动（`totals` 中的 ACTIVE）和今日线索 `today`。将 Instagram 账号异常 `account`、私信失败 `failed`、待核查 `unknown` 单列。只在需要时展开队列 `review` 与近期活动 `recent`。未返回的可选指标不能补零或借其他权限查询。

同一商户内的普通读取直接请求业务命令，无需先跑 `campaign-access`。用户要求排查时再检查指定的读取权限。未启用、无权、无数据和服务不可用分别说明。
