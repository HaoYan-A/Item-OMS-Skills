# 供应商与采购档案

采购单、出入库单需要供应商 ID 时，按名称或编码搜索已启用的档案。取返回的 `id`，同时核对商户编码 `code`。名称可能重复。

```bash
oms suppliers list --status ACTIVE --keyword ACME --size 10 --summary
oms suppliers get "$SUPPLIER_ID" --fields id,code,name,status,settlementCurrency,procurement
```

详情包含基本资料、采购默认值、采购联系人和地址。只查电话或币种时可以用 `--fields` 选择基础字段。采购档案如果读取失败，`sectionErrors.procurement` 会带原因。

| 业务问题 | 命令 | 输入与结果 |
|---|---|---|
| 建档、编辑、删除 | `suppliers create / update / delete` | 建档填唯一编码、名称、类型与状态。编辑只传要改的字段。删除存在仓库映射或供货关系的供应商会被阻止。 |
| 查采购默认值 | `suppliers procurement get <供应商ID>` | 返回版本、默认付款条件 ID、打印模板、采购联系人和地址。可用 `--section addresses --page 2 --size 10` 查看更多地址。 |
| 设置默认条款或打印模板 | `suppliers procurement update <供应商ID>` | 支持 `paymentTermId`、`printTemplateCode`。明确传 `null` 可清空。回执包含保存后的采购档案。 |
| 维护采购联系人 | `suppliers contact list / create / update / delete <供应商ID>` | 更新或删除另传 `--entry <联系人ID>`。角色可选采购、对账或质量。设置 `isPrimary` 会替换同角色的主要联系人。 |
| 维护地址 | `suppliers address list / create / update / delete <供应商ID>` | 地址类型为 `REGISTERED`、`BILLING` 或 `SHIPPING`。更新和删除用 `--entry <地址ID>`。 |
| 维护付款条件字典 | `suppliers payment-term list / create / update` | 按当前商户共享。更新以付款条件 ID 为位置参数。基准日与到期规则见输入契约，`NEXT_MONTH_DAY` 还需要 1 至 31 的 `dueDayOfMonth`。 |

先用 `input-schema` 查字段、必填项和示例。写操作用 `--preview` 在线看差异，再以相同参数加 `--yes` 提交。采购设置、付款条件、联系人和地址具有版本号，CLI 从当前档案读取。把刚才核对的版本传给 `--if-version` 可以防止提交过时的预览。

```bash
oms suppliers input-schema create --summary
oms suppliers input-schema contact.create --field role
oms suppliers create --data '{"code":"ACME","name":"Acme Supply","type":"DISTRIBUTOR","status":"ACTIVE"}' --preview
oms suppliers update "$SUPPLIER_ID" --data '{"leadTimeDays":7}' --yes
oms suppliers payment-term list --fields id,code,name,version
oms suppliers procurement update "$SUPPLIER_ID" --data '{"paymentTermId":"2070000000000000001"}' --preview
oms suppliers contact create "$SUPPLIER_ID" --data '{"name":"Alex","role":"PURCHASE","isPrimary":true}' --yes
```

基础资料的 `contactName`、`street` 和文字 `paymentTerm` 与采购档案中的联系人列表、地址列表、结构化 `paymentTermId` 分别保存。用户指定采购、对账、按条件计算到期日等用途时，操作相应的采购档案。跨单据比较供货与采购表现可用 oms-sql 的只读字典。
