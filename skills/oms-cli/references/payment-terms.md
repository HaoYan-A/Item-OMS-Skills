# 账期

账期字典按当前商户维护，客户和供应商共用：客户档案的默认账期、供应商采购档案的默认账期都从这里选。新商户会自动预置一批常用账期（Net 7/15/30/45/60/90、EOM、COD、预付等）。

```bash
oms payment-terms list --fields id,code,name,dueRule,dueDays,version
```

| 业务问题 | 命令 | 输入与结果 |
|---|---|---|
| 查有哪些账期 | `payment-terms list` | 返回 ID、编码、名称、起算日、到期规则、天数、预付比例和版本。 |
| 新建、修改账期 | `payment-terms create / update <账期ID>` | 编码在商户内唯一、存为大写。修改只传要改的字段。 |
| 删除账期 | `payment-terms delete <账期ID>` | 仍被客户或供应商设为默认账期时会被拒绝，先给它们换一个。已下达采购单里的账期快照不受影响。 |

到期规则 `dueRule`：`DAYS` 起算日加天数，`MONTH_END` 起算日当月月末再加天数，`NEXT_MONTH_DAY` 次月指定日（另填 1 至 31 的 `dueDayOfMonth`，超过当月天数取月末），`NONE` 不自动计算到期日（分期等）。起算日 `baseDate`（发票、收货、下达）只对采购生效，销售一律从开票日起算。

先用 `input-schema` 查字段与示例，写操作用 `--preview` 看差异，再以相同参数加 `--yes` 提交。修改和删除可把刚核对的版本传给 `--if-version`，防止提交过时的预览。

```bash
oms payment-terms input-schema create
oms payment-terms create --data '{"code":"NET45","name":"Net 45","dueRule":"DAYS","dueDays":45}' --preview
oms payment-terms update "$TERM_ID" --data '{"name":"Net 45 days"}' --if-version 0 --yes
oms payment-terms delete "$TERM_ID" --if-version 1 --yes
```

供应商的默认账期用 `suppliers procurement update` 设置，见[供应商](party-suppliers.md)；客户的默认账期可在建档时传 `paymentTermId`，或用 `customers payment-term <customer-id>` 设置与清空，见[客户](party-customers.md)。
