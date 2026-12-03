# 库存规则

库存规则页管理商户可用量、商户可售量、渠道可售覆写和商户默认预警线。可用与可售各自生效、各有版本。用 `oms rules inventory` 操作。

| 命令 | 输入 | 返回 |
|---|---|---|
| `get` | 可选 `--part available｜sellable｜overrides｜thresholds`；`--channel 安装编码` 选择渠道 | 当前公式、业务开关、版本、作用范围或阈值。指定渠道时 inherited 表示是否继承商户默认 |
| `options channels` / `options locations` | 可分页 | 选择渠道用 installationCode，选择可售仓用 id |
| `set-available` | 用 --data 指定 countHold、countDamaged、countInTransit 中要改的开关 | 预览返回差异和版本，提交成功返回 true |
| `set-sellable` | 同上，可加 countDemandReserved。--channel 选择店铺，scopeLocationIds 选择参与仓 | 无渠道参数更新商户默认；有渠道参数创建或编辑一份独立覆写 |
| `remove-override <安装编码>` | 渠道安装编码 | 撤销该渠道整份覆写，继承商户当下的公式和全部可售仓 |
| `set-thresholds` | 三条预警线中要修改的字段。传 null 清空该线 | 保存商户默认阈值，其他线保留 |
| `input-schema [action]` | 可选动作和 --field 字段 | 支持的字段、示例及约束 |

## 数量如何变化

基础公式固定为 `ON_HAND − WMS_RESERVED − OMS_ALLOCATED`。默认还减冻结 HOLD、残次 DAMAGED。把 countHold 打开，相当于把冻结量计回。countDamaged 同理。打开 countInTransit 会加预计入库在途量。改变公式后，数量查询和后续计算采用新口径，仓库实物和历史流水保留原值。

可售先汇总范围内各可售仓，再按默认设置扣一次商品的全局 DEMAND_RESERVED。开启 countDemandReserved 后取消这次扣减。渠道读取 ATP 时最低为零。例如两仓各可用 8 和 5，全局已承诺 4，默认可售为 9。若只圈第一仓，可售为 4；再开启 countDemandReserved，则为 8。

首次创建渠道覆写时，CLI 从当前商户公式起算。已有覆写独立生效。改公式时省略 scopeLocationIds 会保留已有范围。传入非空 ID 数组替换整个范围，传 null 切回全部可售仓。仓库关闭或脱离来源后会影响有效范围。空数组无效。

```bash
oms rules inventory get --part available
oms rules inventory get --section overrides --page 1 --size 10
oms rules inventory options channels --fields name,installationCode
oms rules inventory options locations --fields id,name
oms rules inventory get --part sellable --channel <installationCode>
oms rules inventory set-sellable --channel <installationCode> --data '{"countInTransit":true,"scopeLocationIds":["<locationId>"]}' --preview
oms rules inventory set-sellable --channel <installationCode> --data '{"countInTransit":true,"scopeLocationIds":["<locationId>"]}' --if-version new --yes
```

上例最后一行适用首次另存覆写。对已存在的行使用预览返回的数字版本。撤销时先用 `remove-override <installationCode> --preview` 看影响，再按用户决定提交。

## 低库存预警

availableLocationThreshold 是单货品单仓可用量，availableGlobalThreshold 是同一货品跨仓可用量，sellableThreshold 是渠道商品可售量的默认线。货品或渠道商品的专属设置优先于商户默认。未配置的线显示 null，三条全空时 monitoring 为 false。单位是库存数量，最多 14 位整数、6 位小数，数值必须大于零。

```bash
oms rules inventory get --part thresholds
oms rules inventory set-thresholds --data '{"availableLocationThreshold":"12.500001","sellableThreshold":null}' --preview
```

数量从线上或线上方跌至线下才触发即时预警，刚好等于阈值不会触发。日常巡检还会检查持续低位。保存阈值的成功回执只能证明设置已写入。按单仓某个货品查或维护特例，转到库存明细的货品预警设置。
