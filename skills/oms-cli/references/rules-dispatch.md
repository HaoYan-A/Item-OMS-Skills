# 自动分仓规则

使用前先确认当前商户上下文。策略变更会影响后续履约单的自动分仓；先读取现状和预览差异，再执行写入。

```bash
oms rules dispatch list
oms rules dispatch get <policy-id>
oms rules dispatch summary --days 7 --tz America/Los_Angeles
oms rules dispatch presets
oms rules dispatch fulfillment-eligible
```

要填写条件值，先查当前商户字典。SKU 取 `oms catalog variants --keyword <关键词> --size 5` 的 sku；销售渠道取 `oms channels list --keyword <店名>` 的 id；客户取 `oms customers list --keyword <名称>` 的 id，二者都以十进制字符串放入 values。国家、省州可从 `oms geo countries`、`oms geo provinces -q countryCode=US` 获取。仓库取 `oms rules dispatch fulfillment-eligible` 的 id。

## 第 1 节 策略与步骤

首次分仓时，启用的规则组按 `displayOrder` 从小到大匹配，首个 `groupWhen` 命中的组处理整单；空 `groupWhen` 是兜底组。没有任何启用组时，服务端仍使用平台默认的就近分仓策略；已有启用组却没有任一组命中时，订单会挂起。

`create` 创建一条完整策略；`update` 默认只改显式提供的标量或对象字段，未提供的规则字段、步骤及顺序保留。若提交 `groupWhen` 或 `steps`，该数组整体替换，不能把它当作逐项 patch。先用 `--preview` 看 before/after：

```bash
oms rules dispatch create --data @dispatch-policy.json --preview
oms rules dispatch create --data @dispatch-policy.json --yes
oms rules dispatch update <policy-id> --data '{"enabled":0}' --preview
oms rules dispatch update <policy-id> --data @replacement-steps.json --preview
oms rules dispatch reorder --ids <first-policy-id>,<second-policy-id> --preview
```

保存已预览的内容时使用 `--if-version <预览返回的version>`。版本冲突后重新读取并预览。分仓的快速启停和重排独立更新相应字段，不递增内容版本，并行操作这些字段时要额外核对最终状态和顺序。

每个 step 的有效字段为：

- `when`: 条件数组。字段为 `sku`、`lineQty`、`salesChannel`、`customer`、`country`、`province`、`postalCode`、`carrier`、`orderTag`、`orderAmount`；算子为 `EQ`、`NE`、`GT`、`LT`、`IN`、`NOT_IN`。
- `source`: `AUTO`（候选仓）或 `EXPLICIT`（`sourceLocationIds` 指定仓）。
- `inventoryScope` 决定按哪档库存派单。新写的普通步骤缺省用 `AVAILABLE`（商户可用量）。`WAREHOUSE` 去掉 OMS 侧派生占用，`ON_HAND` 看实物在手，`NONE` 允许欠货下发。旧策略没有档位时沿用 verifyStock。
- `filters` 缺省采用 `SERVICE_ZONE` 检查服务范围，显式空数组允许越区。预设或旧步骤里的 FULFILLABLE 可以原样带回。仓库须启用、具备履约与出库能力。AUTO 还会排除已过截单时间的仓，并核对危险品资质。EXPLICIT 指定仓豁免后两项，选仓前应核实。
- `scoringMode`: `RANK` 或 `SCORE`；评分因子为 `DISTANCE`、`LOCATION_PRIORITY`、`STOCK_COVERAGE`、`STOCK_LEVEL`、`SPLIT_COUNT`、`TOTAL_DISTANCE`。
- `allowSplit=false` 要求本步匹配的剩余行同仓整发。`maxSplitWarehouses` 限制用仓数。库存不足时，`DEGRADE` 让余量走下一步，`ACCEPT` 保留已分配量并登记缺量，`HOLD_ALL` 放弃本轮已有分配并挂起整单。

`preset-draft <code>` 只生成待保存的新策略草稿，不写入。系统预设 code 为 `NEAREST_WHOLE_THEN_SPLIT`、`PRIMARY_HUB_THEN_FALLBACK`、`MIN_SPLIT_FIRST`、`REGION_CHANNEL_HARD_PIN`。带 EXPLICIT 步的预设必须显式给 `--location-id`。机器输出的 `data` 对象就是创建参数，内置工具取 `data`，外部终端可这样生成输入文件。

```bash
oms --output json rules dispatch preset-draft PRIMARY_HUB_THEN_FALLBACK --location-id "$WAREHOUSE_ID" | jq -e '.data' > dispatch-policy.json
oms rules dispatch create --data @dispatch-policy.json --preview
```

`sku-pin <policy-id>` 会把 SKU 指定仓步骤插到现有瀑布首位；它会用 `NONE`、不拆仓、无服务范围过滤、`ACCEPT`，可能欠货或越区下发。若业务要求核库存，先在完整步骤草稿中改为 AVAILABLE，预览后一次提交。

```bash
oms rules dispatch sku-pin <policy-id> --data '{"sku":"SKU-RED","locationId":"<location-id>"}' --preview
```

## 第 2 节 模拟、决策与重新分仓

模拟可三选一使用显式编辑器 `steps`、已保存的 `policyId` 或内置 `presetCode`；CLI 会读取后两者的步骤。试算只执行传入的步骤，不检查该组 groupWhen、启停状态或其他组的优先级。判断一张单实际命中了哪个组要查决策记录中的 policyId。`PRIMARY_HUB_THEN_FALLBACK` 与 `REGION_CHANNEL_HARD_PIN` 的预设含未绑定仓的 EXPLICIT 步，模拟时必须额外传 `locationId`；也可先用带 `--location-id` 的 `preset-draft` 生成步骤。模拟不保存策略、不建出库单、不占库存、不写决策记录，并允许只读宿主执行。每张销售订单基于当时库存独立试算。检查每行的 `error`，某张单不存在、没有可派行或单位缺失时，该行可返回错误而其他行仍有结果。

```bash
oms rules dispatch simulate --data '{"salesOrderIds":["<so-id>"],"steps":[{"source":"AUTO","onPartial":"HOLD_ALL","allowSplit":false,"maxSplitWarehouses":1}]}'
oms rules dispatch simulate --data '{"salesOrderIds":["<so-id>"],"policyId":"<policy-id>"}'
oms rules dispatch simulate --data '{"salesOrderIds":["<so-id>"],"presetCode":"MIN_SPLIT_FIRST"}'
oms rules dispatch simulate --data '{"salesOrderIds":["<so-id>"],"presetCode":"PRIMARY_HUB_THEN_FALLBACK","locationId":"<warehouse-id>"}'
oms rules dispatch decisions --decision HELD --page 1 --size 20
oms rules dispatch decision <decision-id>
```

决策结果是 `DISPATCHED`、`PARTIAL`、`HELD`。详情中的计划是实际成功落地后的事实；单仓落地失败会把该仓数量转为缺货留账。

`redispatch <fulfillment-order-id>` 是写操作：按尚未 committed 的剩余数量重跑、可能创建出库单。若上次命中的规则组仍启用，重分仓沿用该组当前的步骤，单纯把其他组调到第一位不会改变归属。原组已停用、删除或上次没有命中具体组时才重新匹配。预览的 context 显示当前状态、最近决策和前 20 条有余量的行，remainingLineCount 是全部余量行数。

```bash
oms rules dispatch redispatch <fulfillment-order-id> --preview
oms rules dispatch redispatch <fulfillment-order-id> --yes
```

分仓决策的历史“回放”是只读快照查看，不会按历史版本重新执行策略。

`summary --days 7|30 --tz <IANA>` 按给定账号时区统计自然日；省略 `--tz` 时 CLI 读取账号偏好并回落本机时区。写命令的成功回执仅说明配置已保存或请求已受理；`redispatch` 的真实结果应读取返回的 decision/shortages，再回查 `decisions` 与出库单事实。返回 `decision:null` 表示本次没有执行分仓。策略 create/update 的 `--preview` 输出 before/after 差异，`--dry-run` 仅离线展示请求，不读取服务端现状。

重分仓产生新决策后，若履约单仍显示分仓异常，先读新出库单是否等待合并、面单或仓库受理。仓库受理量覆盖每个履约行后，履约链会复查并清除分仓异常。核对最新决策、出库受理和剩余量再决定是否继续。
