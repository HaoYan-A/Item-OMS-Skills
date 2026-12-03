# 商品映射与配对

## 第 1 节 渠道字典映射

`catalog-mappings` 解决 OMS 品牌/类目/属性与平台字典的对应关系，不是 SKU 与 listing 的配对。先确定安装实例，再看 status、已有映射与候选，Agent 解释差异，由用户选择；不能按商品标题猜 externalId。

| `oms catalog-mappings` 命令 | 用途 / 输入 |
|---|---|
| sources | 列出当前商户可用的安装编码。`CANDIDATES` 可检索插件候选，`MANUAL` 是页面允许手填外部值的自建应用 |
| input-schema create | 离线查询新建参数、必填字段和示例。`--field` 可查单个字段 |
| list | 映射记录；installation-code、type、status、keyword、分页 |
| status | 必填 installation-code；brand-id、category-id、attribute-id、attribute-value-key/name、variation-key/name 按需传 |
| candidates | 必填 installation-code、type；可选 keyword、external-id、limit |
| create | `--data` 创建映射候选，明确 `status:"NEEDS_REVIEW"` |
| confirm <id> | `--yes` 确认生效，可能把冲突的旧 ACTIVE 映射置 STALE |
| reject <id>, delete <id> | `--yes` 拒绝/删除；先展示当前状态与影响 |

类型为 `BRAND/CATEGORY/ATTRIBUTE/ATTRIBUTE_VALUE/VARIATION`。status 就绪度是 `READY/NEEDS_MAPPING/STALE_MAPPING/UNSUPPORTED`，记录状态是 `ACTIVE/NEEDS_REVIEW/REJECTED/STALE`，不要混用。

候选来自现有有限缓存接口，只有 limit，没有 page/total/hasMore；返回少于 limit 也不代表平台全量字典，不能报告“全部匹配完毕”。无结果或调用失败时说明范围/错误，改关键词或让用户提供准确线索，不臆造候选。

```bash
oms catalog-mappings status --installation-code shopify-1 --category-id 2070000000000000010
oms catalog-mappings candidates --installation-code shopify-1 --type CATEGORY --keyword shirts --limit 20
oms catalog-mappings list --installation-code shopify-1 --type CATEGORY --size 10
oms catalog-mappings create --data '{"pluginInstallationCode":"shopify-1","mappingType":"CATEGORY","omsObjectId":"2070000000000000010","externalId":"aa-1-13","externalName":"Shirts & Tops","status":"NEEDS_REVIEW"}'
oms catalog-mappings confirm 2070000000000000020 --yes
```

安装来源为 `CANDIDATES` 时从本次查询结果取 externalId/name，可以用 `candidates --summary` 省略原始报文。来源为 `MANUAL` 时使用用户提供并核实的外部编号、名称，不请求插件候选。用 `NEEDS_REVIEW` 建立待审记录，confirm 前展示旧关系及替换影响，确认后重查 status。list、status 和 candidates 都支持 `--fields` 精选返回字段。

冲突核对：用 list 限定同 installation-code、type、status=ACTIVE，分页读取所需记录。分别比对同一 OMS 对象（有 omsObjectKey 用 key，否则用 omsObjectId）和同一 externalId；任一匹配的其他 ACTIVE 记录都可能被置为 STALE，不能只检查同名或同父级。候选的父级/schema 还需作为语义证据核实，不能据此忽略同 externalId 冲突。列表不提供精确字段筛选时在已读取结果中比对，未读完就明确冲突范围未核全，不声称无冲突。当前命令不能直接列出共享映射影响的全部商品；告知后续使用该关系的商品可能受影响，影响范围未确认时不要声称已完成全面核对。

BRAND/CATEGORY/ATTRIBUTE 以 `omsObjectId` 定位。ATTRIBUTE_VALUE/VARIATION 使用后端稳定 key：当前属性值形状为 `Material:Cotton`，变体轴为 `option:Color`（两部分去首尾空格，不改大小写）；优先沿用返回 key，避免翻译或自行归一化。请求透传 `omsObjectKey/omsObjectName`，有父级时保留 `omsParentObjectId/Key/Name` 与候选 `externalParentId/Name`、`externalPath`、`platformSchemaKey`。CLI 不生成 key、不做语义匹配。

## 第 2 节 SKU 配对、库存与 UOM

| 命令（均加 `oms`） | 用途 |
|---|---|
| catalog listings, listing <id>, listing-pairings | 渠道商品与配对状态。`listings --channel-id <id> --sync-state CHANNEL_REMOVED --summary` 可核对已移除来源 |
| catalog variant-channel-listings <variantId>, listing-channels | SKU 已绑 listing / 可选渠道 |
| catalog unlinked-listings --channel-id <id> | 未绑定渠道候选，可筛 keyword |
| catalog variant-locations <variantId>, variant-inventory <variantId> | SKU 仓库绑定 / 库存 |
| catalog inventory-summary --variant-id <id> | 多 SKU 库存汇总，variant-id 可重复 |
| catalog unlinked-location-items --location-id <id> | 仓商品候选，可筛 variant-id、keyword |
| catalog location-auto-link-preview --installation-code <code> | 只读自动绑定建议，不执行绑定 |
| catalog listing-match --data | 只读匹配建议，body 为 salesChannelId |
| catalog listing-manual-link <listingId> --channel-id <id> --data --yes | 手工认领/换绑至 masterVariantId。传当前渠道 ID 会在写前检查归属和移除状态 |
| catalog variant-channel-listing-upsert --data | 新增 listing 或渠道 SKU 绑定 |
| catalog variant-channel-listing-delete <id> --yes | 解绑关系，不是删除渠道商品 |
| catalog variant-location-upsert --data | 新增仓商品绑定，不修改原绑定 |
| catalog variant-location-update <id> --data --yes | 修改已有仓商品绑定 |
| catalog variant-location-delete <id> --yes | 删除仓商品绑定 |
| catalog variant-uom-upsert --data, variant-uom-delete <id> --yes | OMS SKU 单位换算保存/删除 |
| catalog location-uom-upsert --data, location-uom-delete <id> --yes | 仓库单位与 OMS 单位配对保存/删除 |
| catalog location-uom-default-outbound <id> | 设置默认出库单位 |
| product-pairings list, variant <variantId>, channel-stats --channel-id <id> | 配对矩阵、详情、渠道计数 |
| product-pairings targets, upstream-exceptions | 渠道/仓库目标、上游未认领汇总 |
| product-pairings variant <variantId> --section warehousePairings --page 1 --size 5 | 分页看仓库绑定；也可选 channelPairings 或 omsUoms。用 --fields 选择该区块的行字段 |
| product-pairings auto-pairing-setting, auto-pairing-setting-update --data | 查询/修改自动配对开关 |

```bash
oms catalog listing-match --data '{"salesChannelId":"2070000000000000030"}'
oms catalog listing-manual-link 2070000000000000040 --channel-id 2070000000000000030 --data '{"masterVariantId":"2070000000000000002"}' --yes
oms catalog variant-channel-listing-upsert --data '{"masterVariantId":"2070000000000000002","channelListingId":"2070000000000000040","omsUomCode":"EA"}'
oms catalog variant-location-upsert --data '{"masterVariantId":"2070000000000000002","locationId":"2070000000000000050","warehouseSku":"TEE-WHITE","externalItemId":"ITEM-123"}'
oms catalog variant-uom-upsert --data '{"masterVariantId":"2070000000000000002","omsUomCode":"CS","quantityInBase":"12","isBase":false}'
oms catalog location-uom-upsert --data '{"variantLocationId":"2070000000000000060","warehouseUomCode":"CASE","omsUomId":"2070000000000000070"}'
oms product-pairings auto-pairing-setting-update --data '{"channelEnabled":true,"locationEnabled":false}'
```

示例 ID 与换算数量仅展示输入形状，须来自本轮查询/用户明确提供。渠道 upsert 两形态二选一：`channelListingId`，或 `salesChannelId+channelSku`；不能一起传，也不能偷偷解绑已归属其他 SKU 的 listing。仓绑定改绑用 update，不用再次 upsert。UOM 是真实包装关系，不能凭单位名称猜换算；兼容字段 `quantityInOmsUom/isDefaultInventoryUom/isDefaultOutboundUom` 保存时被后端忽略，默认出库用专门命令。

本次发布可用 publishDraft.channelFields 按用户选择覆盖规格和属性，不必先创建共享映射。先查询 field-schema；合法 sourceOptionName/sourceAttributeId 仅豁免对应缺映射。详见 [图片与渠道发布](catalog-publish-media.md)。
