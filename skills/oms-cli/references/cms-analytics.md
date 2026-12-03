# CMS 社交媒体分析命令

`cms social-analytics` 只读查询 OMS 已有的社交媒体账号日报，不会触发数据同步、回填或发布。Native 参数数组不含 `oms`，ID 始终使用字符串。

## 参数

```text
["cms","social-analytics",
 "--from","2026-10-17",
 "--to","2026-11-15",
 "--time-zone","Asia/Shanghai",
 "--platform","INSTAGRAM",
 "--account-id","101",
 "--view","summary"]
```

| 参数 | 规则 |
|---|---|
| `--from` / `--to` | 必填的 `YYYY-MM-DD` 报表自然日；开始不得晚于结束，服务端限制最大跨度 |
| `--time-zone` | IANA 时区；相对日期由业务技能先换算为明确日期 |
| `--platform` | 可重复；仅 `X`、`INSTAGRAM`、`FACEBOOK`、`LINKEDIN` |
| `--account-id` | 可重复；只能使用 `cms accounts` 返回的当前商户账号 ID |
| `--view` | `summary`（默认）、`trend`、`accounts` |
| `--sort` | `accounts` 可用：`followers`、`growth`、`impressions`、`engagements`、`engagement-rate`；默认 `impressions` |
| `--limit` | `accounts` 可用，1–20，默认 10 |

平台和账号筛选走 repeat-key，不拼成逗号字符串。`--view/--sort/--limit` 只整形 CLI 输出，不发送给 OMS。

## 紧凑视图

所有视图都返回：

- `range`：实际请求的日期、时区、平台和账号筛选。
- `configured/dataState/reportingTimeZone`：配置与可用状态。
- `coverage/freshness`：完整率、缺失日期、数据截止日和最近抓取时间。
- `summary`：期末粉丝、净新增、曝光、互动和互动率。

`summary` 追加最多四个平台的贡献；`trend` 沿用 Social Plugin 口径，把多平台点按日期分别汇总非空指标，某项全部为空时才返回 `null`，并用汇总后的总互动除以总曝光计算每日互动率；`accounts` 返回排序后的前 N 个账号，同时返回 `accountTotal/returnedAccountCount/sort`。这些视图不返回原始完整 `overview`，避免 Agent 宿主截断大 JSON。

`reportingTimeZone` 是服务端权威报表时区。相对日期按其他时区首次查询后发现不一致时，由业务技能用权威时区重新计算并最多重查一次；明确自定义日期不自动改写。

## 失败与边界

- 缺日期、日期范围非法、时区非法或插件不可用时保留 OMS 结构化错误，不猜测结果。
- `dataState` 不是 `READY` 也可能返回成功信封；这是业务状态，不是可分析数据。
- 单个 `null` 指标表示该来源没有可用值，不显示成零；聚合时只合计其他非空来源，全部来源都为空时聚合值才是 `null`。
- 不用 SQL、直接 HTTP、插件私有路由或其他 OMS 命令补齐社交媒体分析。
- 用户要求同步、回填、映射或凭证配置时说明本技能仅支持只读分析，不尝试调用 `social.analytics.sync.v1`。
