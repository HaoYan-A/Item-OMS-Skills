# 出库合并规则

命令挂在 `oms rules merge`。入池时确定归属规则与等待截止时间。放行时按该规则当时的启停、分组键、批次上限和继承设置处理，所以修改规则也可能改变已经在池中订单的合并结果。已下发的单不回溯合并。每条规则属于一个仓库，同仓按顺序首条命中的规则归属。ID、仓库 ID 和版本号均保持字符串或原样 JSON，不能转成浮点数。

先读取规则和仓库，再修改。写命令会先读取现状并合成目标；`--preview` 不写服务端，返回解析后的 `changes[]`，而不是整份规则；`--dry-run` 不请求服务端也不读取现状；非交互提交需 `--yes`。更新时显式提交的 `applyWhen`、`mergeFields` 或 `cutoffTimes` 会整体替换。locationIds 只在创建时使用，之后每份规则固定属于原仓。`inheritOverrides` 是对象补丁：单项写 `null` 会显式清除该覆盖并恢复跟随 `inheritPolicy`，其余覆盖保持。

```bash
oms rules merge list --location "$LOCATION_ID"
oms rules merge get "$RULE_ID" --location "$LOCATION_ID"
oms rules merge input-schema create
oms rules merge create --data @merge-rule.json --preview
oms rules merge create --data @merge-rule.json --yes
oms rules merge update "$RULE_ID" --location "$LOCATION_ID" --data @merge-rule-update.json --preview
oms rules merge set-enabled "$RULE_ID" --location "$LOCATION_ID" --enabled false --yes
oms rules merge reorder --location "$LOCATION_ID" --ids "$RULE_ID_1,$RULE_ID_2" --yes
oms rules merge reorder --location "$LOCATION_ID" --move "$RULE_ID" --before "$TARGET_RULE_ID" --yes
oms rules merge delete "$RULE_ID" --location "$LOCATION_ID" --yes
```

## 第 1 节 保存完整规则

新建的 `locationIds` 可列多个仓；服务端为每个仓各建一份独立副本，CLI 返回 `[{"id":"...","locationId":"..."}]` 对照关系。只传规则名和仓库时，CLI 使用页面默认值：排除 `rush`、按 `CHANNEL` 分组、固定等待 30 分钟、安全提前 1440 分钟、每批 10 张、`OLDEST` 继承。JSON 中显式传 `[]`、`null` 或字段值会覆盖该默认。更新不改变仓库；默认以刚读取的版本保存，如需防止读取后被他人修改，可传 `--if-version <当前version>`。同仓规则名唯一。`reorder` 可传该仓全部未删除规则的 `--ids`，或用 `--move` 搭配且仅搭配一个 `--before` / `--after`。

```json
{
  "name": "普通小包裹半小时合并",
  "locationIds": ["2070000000000000001"],
  "applyWhen": [
    {"field": "TYPE", "op": "EQ", "values": ["SALES"]},
    {"field": "SHIP_METHOD", "op": "EQ", "values": ["SP"]},
    {"field": "PRIORITY", "op": "NOT_IN", "values": ["rush"]}
  ],
  "mergeFields": ["CHANNEL"],
  "windowMode": "FIXED_DELAY",
  "windowMinutes": 30,
  "cutoffTimes": [],
  "safetyLeadMinutes": 1440,
  "maxOrders": 10,
  "inheritPolicy": "OLDEST",
  "inheritOverrides": {},
  "enabled": true
}
```

`applyWhen` 的字段为 `TYPE`、`SALES_CHANNEL`、`PRIORITY`、`SHIP_METHOD`、`RETAILER`、`INTERNATIONAL`、`ORDER_TAG`；算子为 `EQ`、`IN`、`NOT_IN`、`IS_NULL`、`IS_NOT_NULL`。条件全部满足才命中；空数组匹配全部订单。`PRIORITY` 中 `rush` 表示 `isRush=1`，不是普通优先级文本。多值字段正向匹配任一值；`NOT_IN` 是全部值都不在集合，故空标签或空零售商也会满足 `NOT_IN`，需要排除空值时另加 `IS_NOT_NULL`。

`mergeFields` 可选 `CHANNEL`、`CARRIER`、`PRIORITY`、`PLANNED_DELIVERY_DATE`、`EXPECTED_SHIPMENT_DATE`、`ORDER_DATE`、`ORDER_TAG`。`CARRIER` 为空的两单可视作相同；标签比较会忽略大小写、排序去重。不要提交历史字段 `SHIPPING_OPTION` 或 `RETAILER`，它们仍可从旧数据读取，但已由硬条件处理。

条件值先从动态选项取得，避免把名称当 ID 或把零售商 ID 当编码：

```bash
oms rules merge options --field SALES_CHANNEL --page 1 --size 50
oms rules merge options --field RETAILER
oms rules merge options --field SHIP_METHOD
```

`SALES_CHANNEL` 的条件值是销售渠道 **ID**；`RETAILER` 的条件值是零售商 **code**。`ORDER_TAG` 是渠道订单上的自由文本，没有完整固定字典。

无论表单字段怎样选择，自动合并还要求同仓、同插件安装、同出库类型、同运输方式、同收件人和地址、同零售商、同买家 OMS 运输档位。买家渠道原始运输方式存在但没映射到 OMS 档位的单不进入自动合并池；两个已映射的单要求 OMS 档位相同。没有档位且没有渠道原文的单也可以互相合并。

## 第 2 节 窗口、上限和继承

`FIXED_DELAY` 要正整数 `windowMinutes`。`DAILY_CUTOFF` 用 `cutoffTimes` 的 `HH:mm`，空数组才回退仓库截单时间；两者都没有时不能保存。放行时刻是窗口结束与 `shipNoLater - safetyLeadMinutes` 中较早者；若已过当前时刻，订单直接下发而不进池。`maxOrders` 最少 2，超过上限时按建单时间切组，剩余 1 张在到期后离池，未到期时继续等待伙伴。

`inheritPolicy` 是 `OLDEST`、`NEWEST`、`CLEAN`。`inheritOverrides` 可单独覆盖 `REMARK_ATTACHMENT`、`TIME_DATE`、`BUSINESS_REFERENCE`；`TIME_DATE` 只能 `OLDEST` 或 `NEWEST`，总策略选 CLEAN 时需明确指定 TIME_DATE 为 OLDEST 或 NEWEST。收件电话、邮箱、公司和发货地址固定使用最新来源单，不受此设置影响。

## 第 3 节 试算和日志

```bash
oms rules merge simulate --data @merge-simulate.json
oms rules merge logs --location "$LOCATION_ID" --rule-id "$RULE_ID" --outcome SUCCESS --page 1 --size 20
oms rules merge log "$LOG_ID"
oms rules merge summary --days 7 --tz America/Los_Angeles
oms rules merge recent-merges --limit 5
```

`merge-simulate.json` 必须在 body 内指定试算仓库，例如：

```json
{
  "locationId": "2070000000000000001",
  "days": 7,
  "applyWhen": [],
  "mergeFields": ["CHANNEL"],
  "maxOrders": 10
}
```

试算只接收 `locationId`、`days`（7 或 30）、可选 `ruleId`、`applyWhen`、`mergeFields`、`maxOrders`；样本最多取 2,000 张，sampleTruncated=true 时按实际取样范围解释。试算不计算等待窗口或继承，跨日历史样本可能高估实际合并量。结果中的 `takenByPriorCount` 是被更高优先级规则拿走的单；`deliveryServiceUnmappedCount` 与 `retailerDisallowedCount` 不进入样本；`deliveryServiceSplitCount` 是仅因买家档位不同而单独成组的数量。

合并日志可按 `--keyword`、`--location`、`--rule-id`、`--merge-method MANUAL|AUTOMATIC`、`--outcome SUCCESS|NOT_MERGED|FAILED`、`--dissolved true|false`、`--occurred-from`、`--occurred-to` 过滤。详情保留当时的规则快照、继承策略、每个候选单的纳入/排除原因和关键字段快照，即使规则后来删除仍可查。日志只保留 90 天。

## 第 4 节 生效与核实

满足入池条件且等待截止时间还在未来的单通常显示 `PENDING`，出库详情的 `mergeHoldUntilAt` 表示在等待合并。调度每分钟处理到期种子，也会把同组尚未到期的伙伴提前合并放行；不保证等到所有单均到期。规则停用或删除后，已在池中的单在到期时单独发；零售商中途关闭允许合并时，调度下次处理该池会让相关单离池。离池后，仍需面单且仓库接收文档的单可能转为等待面单。

先用 `oms outbound-orders get "$ORDER_ID" --fields status,holdType,mergeHoldUntilAt,mergedIntoId,mergeSources,lines` 核实等待和结果。出库详情没有归属规则 ID，发生合并后通过 `rules merge logs --keyword "$ORDER_NO"` 取得日志 ID，再用 `rules merge log "$LOG_ID"` 核对当时的规则与来源单。自动合并成功后来源单为 `MERGED` 并指向主单；主单汇总其行和附件。需要人为放弃等待时，使用既有危险命令 `oms outbound-orders release-merge-hold "$ORDER_ID" --yes`，它是业务放行而不是删除规则。

合并条件按出库单保存的销售渠道 ID 匹配，候选中可以出现手工单的 MANUAL 渠道。面单规则的店铺选择器只列启用、已连接的业务店铺。零售商条件使用 retailer code。
