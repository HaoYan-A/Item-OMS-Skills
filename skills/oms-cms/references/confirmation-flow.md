# 确认与结果流程

## 核对发布方案

在原租户、原商户内按 [CMS 命令与回查示例](cms-commands.md) 使用 `oms_cli`。新发布核对已保存的当前稿件，取消或重试核对原任务的快照。向用户展示以下信息。

| 核对项 | 依据 |
| --- | --- |
| 商户与稿件 | 商户名称和 ID、内容标题、`contentId`、不可变的 `revisionId`。不能用更新计数 `version` 代替版本 ID。 |
| 完整内容 | 新发布时，`cms content-get` 的当前 `revisionId` 必须对应 `cms revisions` 中的版本 `id`，正文和有序媒体必须一致。展示完整正文和按顺序排列的素材名称或预览。视频展示时长和封面。不要泄露签名链接。 |
| 投递目标 | 列出每个目标的平台、账号名与 ID。新发布和重试须核实 `CONNECTED`、`publishingEnabled=true`、`publishingProvider` 为 `DIRECT` 或 `SPROUT`。排除 `scopeEligible=false`，LinkedIn 要求明确为 `true`。视频还要求 `DIRECT` 且 `canPublishVideo=true`。 |
| 时间 | 立即发布也要明确 IANA 时区。预约时将相对时间换算为明确的未来当地时间、时区及偏移，遇到夏令时歧义先澄清。 |

正文被截断、版本归属不明、媒体信息不全或投递目标不合格时停止。预览和 `--dry-run` 都不能证明投递会成功。

## 工作台确认

1. 先区分预览、查询与真实操作。只有用户明确要求执行，才在 Cyberbot Web 直聊中检查 `request_action_confirmation` 是否可用。工具缺失、权限不足或无法绑定当前用户、租户、商户和会话时，停在可核实的预览，说明“尚未提交发布”“取消尚未执行”或“重试尚未执行”。不展示无法执行的按钮。
2. 选择下列一个请求。顶层只传 `actionType` 和 `payload`，商户放在 `payload.merchantId`。用实际核实的正整数十进制字符串替换所有示例业务 ID，不传数值或前导零。不传 `args`、`approved`、`requestKey`、`confirmationId`、凭据或服务地址。
3. 同一方案只调用一次，发卡后立即结束本轮。工作台负责展示服务端核验的方案，用户点击确认后由后端复核并执行。普通表单、文字回复、默认选项、历史同意均不能触发提交。不要自行调用工作台确认接口或通过 `oms_cli` 写命令、终端、HTTP、`--yes` 代为投递。
4. 有效期从服务端保存该次工具调用起算 15 分钟。修改正文、媒体顺序、商户、账号、时间或时区后，旧方案不可沿用。用户仍要执行时，重新回读并请求确认。

### 立即发布

同一稿件的 1 至 20 个不同账号合并到一张卡。省略 `scheduledAt`，不能传 `null` 或空字符串。

```json
{
  "actionType": "cms.publish",
  "payload": {
    "merchantId": "42",
    "contentId": "123",
    "revisionId": "456",
    "accountIds": [
      "101",
      "102"
    ],
    "scheduleZone": "America/Los_Angeles"
  }
}
```

### 预约发布

使用同一发布动作。`scheduledAt` 必须在未来，显式偏移必须与 `scheduleZone` 在该时刻的实际偏移一致。预约由 CMS 调度，不另建定时任务。

```json
{
  "actionType": "cms.publish",
  "payload": {
    "merchantId": "42",
    "contentId": "123",
    "revisionId": "456",
    "accountIds": [
      "101"
    ],
    "scheduleZone": "America/Los_Angeles",
    "scheduledAt": "2031-07-01T10:00:00-07:00"
  }
}
```

### 取消已有任务

用户说“取消”且指代不清时，先区分放弃当前卡片与取消已有投递。放弃卡片保留草稿及原任务，不发起取消请求。取消已有任务先用 `cms publication-get <publicationId>` 核实状态、账号、版本和时间。仅允许取消 `SCHEDULED` 或 `READY_TO_DISPATCH` 且无外部帖子 ID 和链接的任务，不能撤回已公开的帖子。

```json
{
  "actionType": "cms.publication.cancel",
  "payload": {
    "merchantId": "42",
    "publicationId": "777"
  }
}
```

### 人工重试

先回读原任务。仅当任务为 `REJECTED` 或 `FAILED`、服务端未禁止重试（`canRetry` 不为 `false`）且无外部帖子 ID 和链接时才可申请重试。展示原任务的完整正文、媒体和账号，明确重试会立即投递原版本，不切换到最新草稿，不沿用原预约时间。取消和重试均只传商户和原发布任务 ID，不传视频渲染 `jobId`。

```json
{
  "actionType": "cms.publication.retry",
  "payload": {
    "merchantId": "42",
    "publicationId": "778"
  }
}
```

## 回执恢复与报告

`PENDING` 和 `EXECUTING` 是工作台内部状态，不会作为工具回执交给 Agent。发卡后结束本轮，等待工作台返回结果，不轮询、不重复发卡或提交。以下是两个账号的受理回执示例。

```json
{
  "confirmationId": "b5fe7c01-0c11-43dd-95ce-23f81e51c390",
  "actionType": "cms.publish",
  "status": "ACCEPTED",
  "result": {
    "status": "ACCEPTED",
    "message": "已受理，请按任务 ID 查询实际投递结果。",
    "requestKey": "f80466ed-3611-459c-a54e-8f7c60876125",
    "publicationIds": ["801", "802"]
  }
}
```

保留原商户上下文。`confirmationId` 只标识确认记录，任务和回查凭据在 `result` 内。刷新、断网或切换会话后优先在原卡核对结果，历史卡仅用于查回执。

| 确认状态 | 处理方式 |
| --- | --- |
| `DISMISSED` | 用户放弃本次操作，保留草稿和已有任务。 |
| `EXPIRED` / `STALE` | 确认过期或方案已变化，停止使用旧卡。 |
| `FAILED` | 说明本次操作失败及可公开的原因，不自动重试。 |
| `ACCEPTED` | 先说明已受理，按下表核对 `result.publicationIds` 中的任务。按内容、版本和账号 ID 匹配，不按数组顺序猜测账号。 |
| `UNKNOWN` 或回执缺失 | 仅按下表查原操作。无法唯一核实时标记“结果待核对”，不换键、不拆批、不重发，不自动发起写入式对账。 |

| 操作 | 在原商户下使用 `oms_cli` 回查 |
| --- | --- |
| 立即或预约发布 | 有任务 ID 时逐个用 `cms publication-get <id>` 查详情。仅有 `result.requestKey` 时用 `cms publication-by-request-key --request-key <原发布键>` 找回任务 ID。只有内容 ID 时用 `cms publication-list --content-id <contentId>` 核对历史记录。 |
| 取消已有任务 | 受理后查原任务 ID。结果不明时用 `result.previousPublicationId` 或原输入的 `publicationId` 查询，核实 `CANCELLED` 后才报告取消成功。 |
| 人工重试 | `result.previousPublicationId` 指原任务，受理后查 `result.publicationIds` 中的新任务。结果不明时先查原任务，再按内容和账号查 `publication-list`，匹配 `previousPublicationId`、原版本及账号。原任务已取消不能证明重试成功。 |

逐账号展示平台、账号名称、任务 ID、真实状态及失败原因。部分成功时分别说明，不重发已成功账号。仍在处理时保留任务 ID，不持续轮询。只有 `PUBLISHED` 可报告已发布。有 `externalPostUrl` 时提供“查看帖子”链接。明确为空时说明“已发布，暂未取得公开链接”。查询失败或字段缺失时说明链接未核实，不根据帖子 ID 拼接地址。

| 状态 | 对用户的说明 |
| --- | --- |
| `SCHEDULED`、`READY_TO_DISPATCH` | 已预约或等待投递 |
| `SUBMITTING`、`PROCESSING` | 提交中或平台处理中 |
| `PUBLISHED` | 已发布 |
| `REJECTED`、`FAILED` | 已拒绝或失败，展示 `error` |
| `UNKNOWN` 或无法核实 | 结果待核对 |
| `CANCELLED` | 已取消，存在重试后继时结合 `previousPublicationId` 说明 |
