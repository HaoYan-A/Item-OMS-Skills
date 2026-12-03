# 订单审核规则

订单审核是商户级总开关加一条固定规则链。规则数组顺序是优先级；只取首个启用且命中的规则。读取、预览、写入都应使用当前商户上下文。

```bash
oms rules review get
oms rules review summary
oms rules review records --page 1 --size 20
```

`get` 和每个配置变更的 `--preview` 都返回 `configurationFingerprint`。把预览返回的值放到写命令的 `--if-match`，可在写入前发现其他人已经修改了配置；该指纹只覆盖总开关与规则，不受 `pendingReviewCount` 波动影响。服务端 PUT 本身没有客户端 version 条件，因此 GET 到 PUT 之间仍有极短竞态窗口，重要变更应在执行前重新 preview。

## 第 1 节 固定规则与动作

系统提供 7 类固定检查。

| 类型 | 可修改字段 | 命中事实 |
|---|---|---|
| `CHANNEL_FRAUD` | `enabled`、`action`、`riskLevels`（仅 `CANCEL`/`INVESTIGATE`） | 渠道 `fraudRecommendation` |
| `CHANNEL_RISK_LEVEL` | `enabled`、`action`、`riskLevels` | 渠道评估明细任一 `riskLevel`，可使用渠道特有值 |
| `INCOMPLETE_ADDRESS` | `enabled`、`action`、`requiredFields` | 缺少 SHIP_TO 或勾选的必查字段为空。requiredFields 为空时只检查地址是否存在 |
| `UNSETTLED_PAYMENT` | `enabled`、`action` | 支付状态不是 `PAID`；缺失也命中 |
| `LARGE_AMOUNT` | `enabled`、`action`、`thresholds` | 原币总额严格大于同币种阈值；不换汇 |
| `RISK_TAG` | `enabled`、`action`、`keywordMode`、`keywords` | 逗号分隔的标签按关键词子串匹配，忽略大小写。ANY 任意关键词命中，ALL 要求每个关键词均命中 |
| `SHIP_COUNTRY` | `enabled`、`action`、`allowedCountries` | 收货国家不在白名单；缺失也命中 |

动作是 `APPROVE`、`MANUAL`、`REJECT`。`APPROVE` 自动进入已确认；`MANUAL` 和 `REJECT` 都先停在待审核，后者只是给出建议驳回，不会自动取消订单。

## 第 2 节 局部修改和优先级

规则设置端点是整份保存，但 CLI 默认会先读取当前设置、仅合并目标改动，并保留其余规则、参数和规则顺序。`rule-update <类型>` 整体替换该类型显式提交的数组（thresholds、riskLevels、requiredFields、keywords 或 allowedCountries）。调整整条规则链的顺序用 `reorder` 的 `types`，包含全部七种类型各一次。

```bash
oms rules review set-enabled --data '{"reviewEnabled":true}' --preview
oms rules review rule-update RISK_TAG --data '{"enabled":true,"action":"MANUAL","keywordMode":"ANY","keywords":["fraud"]}' --preview
oms rules review reorder --data '{"types":["RISK_TAG","LARGE_AMOUNT","UNSETTLED_PAYMENT","CHANNEL_FRAUD","CHANNEL_RISK_LEVEL","INCOMPLETE_ADDRESS","SHIP_COUNTRY"]}' --preview
```

单币种阈值修改不替换其他币种：

```bash
oms rules review threshold-set USD --data '{"amount":"1000.00"}' --preview
oms rules review threshold-set USD --data '{"amount":"1000.00"}' --if-match <configurationFingerprint> --yes
```

`threshold-delete <currency>` 只删除该币种阈值。若大额规则启用，保存后仍必须至少有一个有效、正数的 ISO 4217 币种阈值。渠道风险等级候选可查询，但允许使用渠道特有的其他值：

```bash
oms rules review risk-level-options
```

关闭总开关只影响后续导入订单，不会自动通过既有待审核订单。

## 第 3 节 审核记录与人工裁决

审核记录支持按事件类型分页。主要事件为 `CREATED_PENDING_REVIEW`、`REVIEW_APPROVED`、`REVIEW_REJECTED`、`RECOVERED`、`REVIEW_RECALLED`、`REVIEW_REFRESHED`、`REVIEW_FLAGGED`。

```bash
oms rules review records --event-type CREATED_PENDING_REVIEW --page 1 --size 20
```

审核记录只用于追溯并可跳转订单。人工裁决使用销售订单待处理页或 `oms sales-orders review approve|reject`。驳回会取消整单。对已经有活跃履约单的已确认订单，渠道更新命中规则只会写 `REVIEW_FLAGGED`，不会自动撤销履约。

规则设置写成功仅表示整份设置已保存；不会自动处理已有待审核订单。`summary --days 7|30 --tz <IANA>` 的日期按传入账号时区切自然日；省略 `--tz` 时先取账号偏好，再回落 CLI 所在时区。需要核对实际时区时，读取 `rules overview --domain review` 的 timeZone。`--preview` 是实时读取并比较，`--dry-run` 仅展示离线请求。
