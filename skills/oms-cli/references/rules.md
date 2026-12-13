# 规则中心

先确认用户问的是配置、试算，还是某张订单实际发生的判定。规则详情显示当前配置，决策和日志保存业务发生时的事实。

| 任务 | 入口 | 继续阅读 |
|---|---|---|
| 看有哪些规则启用、近 7 天或 30 天的活动 | `oms rules overview` | 本页 |
| 原商品缺货后谁来补、如何调整顺序和重算已有承诺 | `oms rules substitution` | [缺货替代与履约承诺](rules-substitution.md) |
| 订单按哪些条件分到哪些仓，如何解释缺货、调整步骤或重分仓 | `oms rules dispatch` | [自动分仓](rules-dispatch.md) |
| 大额、地址、付款、风险标签等进入待审的原因及检查顺序 | `oms rules review` | [订单审核](rules-review.md) |
| 哪个仓的单可以等多久、按什么组单，实际合出了哪张主单 | `oms rules merge` | [出库合并](rules-merge.md) |
| 谁提供面单，哪个条件决定了这张出库单的获取方式 | `oms rules label` | [面单](rules-label.md) |
| 现有库存哪些计入可用或渠道可售，哪些仓参加，何时预警 | `oms rules inventory` | [库存](rules-inventory.md) |

## 查询和提交

```bash
oms rules overview --days 7 --domain dispatch
oms rules overview --days 30 --time-zone America/Los_Angeles --fields review.summary,merge.summary
oms rules merge --help
oms rules label input-schema create --summary
oms rules label input-schema create --field labelParams.logistics
```

时间窗按账号时区切自然日。账号未设置时采用 CLI 所在时区。`overview` 的 `timeZone` 返回本次实际采用的时区。例如 `oms rules overview --domain review --fields timeZone,review.summary` 可同时核对时区和审核统计。审核、分仓、合并的 recent 是当前最近 5 条，可早于窗口。面单统计按窗口内新建出库单的面单方式计数。库存卡显示当前生效配置。缺货替代卡显示商户当前的原商品偏好。

1. 读取当前配置，核对商户、仓库或渠道。列表默认每页 20 条，可用 `--page`、`--size` 和 `--fields`。对象内的大段明细用 `--section` 取数组后再翻页。入参先查对应组的 `input-schema [action]`。AI 工具传参数数组，JSON 作为一个参数；较长的配置可用 `--data @工作区文件.json`。
2. 编辑时只提交用户想改的字段。条件、步骤和仓范围等数组在明确提供时整组替换。单独调整一个币种的审核门槛用审核分册的专用命令。排序会改变首命中结果。
3. `--preview` 读取当前配置并返回差异，`--dry-run` 只在本地解析输入。分仓、合并和缺货替代另有业务 `simulate`。在用户指定的范围内提交，`--yes` 是实际写入。提交已预览的版本化配置时把返回的 `version` 传给 `--if-version`。库存预览标记为 null 的新配置用 `--if-version new`。审核配置使用分册中的内容校验方式。
4. 写后重新查询 ID、启停状态、顺序或公式。多仓合并规则逐仓核对。超时、断线时先按名称、ID 和作用范围回读。手动重分仓还要复核履约单和新决策。

在内置对话的只读上下文中可查询、预览和试算。用户确认修改时交办有写入能力的 Worker，外部 CLI 沿用已登录的商户上下文。

跨单统计、把多个模块的历史事实关联到一起时，按 `oms-sql` Skill 查表与字段并使用只读 SQL。配置修改走规则 CLI。
