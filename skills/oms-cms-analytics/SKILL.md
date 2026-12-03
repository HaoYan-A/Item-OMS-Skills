---
name: oms-cms-analytics
description: Item OMS 社交媒体数据分析指南：只读查询当前商户已同步的社交媒体账号日报，解释粉丝、曝光、互动、账号排名、趋势与同口径周期对比，配合 oms-cli 执行。
---

# CMS 社交账号分析

命令参数与紧凑视图见 [CMS 社交媒体分析命令](../oms-cli/references/cms-analytics.md)；完整分析步骤与指标口径见 [社交媒体分析流程](references/analysis-flow.md) 和 [指标与数据质量](references/metric-definitions.md)。

先明确日期、报表时区、平台或真实账号。账号选项从 `cms accounts` 读取。范围完整可直接查询。使用 `cms social-analytics --from YYYY-MM-DD --to YYYY-MM-DD --time-zone <IANA>`；`--platform` 和 `--account-id` 可重复。总览选 `--view summary`、每日趋势选 `trend`、账号排行选 `accounts` 并按需附 `--sort`、`--limit 1..20`。

按服务端 `reportingTimeZone` 解读自然日；相对日期首次解析与权威时区不符时，按权威时区重算一次。先看 `configured/dataState`。未配置、待同步、筛选无数据等状态按实际情况说明。回答中带上数据截止日 `dataThrough`、完整率及缺失日期；最近抓取时间与数据截止日分别说明。查询不会触发同步或回填。

期末粉丝取各账号范围内最后一个非空快照求和，净新增、曝光、互动分别按可用日报求和。互动率用总互动除以总曝光。缺失值保留未知，全部为空或分母为零时不推算。排名结合账号自己的覆盖率。周期对比使用相同筛选、时区和天数，分别列本期、基期和绝对差；基期非零且两期数据齐全才算变化率。报告仅解释账号级已同步数据，单帖归因与内容识别不在统计口径内。
