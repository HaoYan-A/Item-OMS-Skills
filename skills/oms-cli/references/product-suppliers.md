# 商品供货关系和阶梯报价

按商户、SKU 和供应商唯一。用 `oms suppliers list` 查供应商，用 `oms catalog variants` 找 SKU。商品和仓库 ID 请保留为十进制字符串。

```sh
oms product-suppliers list --supplier-id 21 --variant-id 31
oms product-suppliers input-schema create
oms product-suppliers create --dry-run --data '{"masterVariantId":"31","supplierId":"21","purchaseUomCode":"EA","supplierSku":"A-1","prices":[{"currency":"USD","uomCode":"EA","unitPrice":"6.123456","minQuantity":"1","maxQuantity":"9","validFrom":"2026-01-01"},{"currency":"USD","uomCode":"EA","unitPrice":"5.012345","minQuantity":"10","validFrom":"2026-01-01","locationId":"12"}]}'
```

确认供应商、单位、生效日期、仓库和税率后再去掉 `--dry-run`。设置 `isDefault` 会影响同一 SKU 的其他默认供货关系。用 [采购单](purchasing.md) 的 `resolve-price` 或 `quotes` 检查实际数量和仓库命中的价格及来源。

## 更新前核对整份报价

1. `oms product-suppliers get 41` 读取关系和各价格行。用 `oms product-suppliers input-schema update` 确认允许写入的字段。
2. 按完整替换准备 `terms.json`。保留关系的 `version`、商品与供应商 ID 和所有应保留字段。原价格行带回 `id` 和 `version`，新增价格行不带这两个字段。省略的原行会被删除，显式传空数组会清空全部报价。
3. 先运行 `oms product-suppliers update 41 --data @terms.json --dry-run`，核对每个阶梯后再用 `--yes` 替换 `--dry-run`。版本冲突时重新读取并核对差异。变更供货关系状态可用 `INACTIVE`，无需删除历史价格。
