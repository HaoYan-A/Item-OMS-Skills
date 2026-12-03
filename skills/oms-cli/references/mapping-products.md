# 商品映射工作台

本分册对应映射中心与连接中心的渠道商品、仓库商品工作台。渠道字典映射、单条 SKU/UOM 维护及自动配对开关继续使用[商品映射与配对](catalog-mappings-pairings.md)中的既有命令。终端示例从 `oms` 开始。内置 `oms_cli` 传入其后的参数数组，商户上下文由宿主提供。

## 第 1 节 先发现连接与实际对象

```bash
oms channels list --size 10
oms mappings suppliers targets --size 10
oms product-pairings upstream-exceptions
oms product-pairings targets
```

从 `channels list` 取用户指定渠道的 `id` 作为 `salesChannelId`。从 `mappings suppliers targets` 的仓库列取 `installationCode` 和仓库 `id`。一条安装连接可有多个仓，不能把安装编码当仓库 ID。`product-pairings upstream-exceptions` 按连接给出未认领汇总，`targets` 补充配对目标。这些返回值用于缩小范围，不能替代逐行查询。找主 SKU 用 `catalog variants --keyword <SKU>`，在结果中精确核对 `sku` 后取字符串 `id`，不能把模糊结果的第一行当成目标。

```bash
oms mappings products channel-list --channel-id <salesChannelId> --size 10
oms mappings products channel-list --channel-id <salesChannelId> --matched true --keyword <SKU> --size 10
oms mappings products warehouse-list --installation-code <installationCode> --size 10
oms mappings products warehouse-list --installation-code <installationCode> --matched true --size 10
oms mappings products warehouse-creatable --installation-code <installationCode> --size 10
```

`channel-list` 默认列未配对的变体刊登，`--matched true` 列已配对项。可筛 `--keyword`、`--sku-exists true/false`。`warehouse-list` 保留 `NO_MATCH` 与 `BASE_UOM_UNPAIRED`，后者已有商品绑定但基准单位未配对，不能再建一份商品解决。每页带 `total/pageNo/pageSize`。`summary` 始终是整条连接的计数，不随搜索缩小。两类列表均支持 `--page/--size/--fields`。

`warehouse-list` 的 `locations` 是该货号在本连接的实际仓库，`boundVariants` 提供现有商品、`mappingId` 和 `locationId`。已匹配清单也可再认领给另一个商品。多个商品共享同一仓库实物库存是允许的。

同一连接、同一货号可能对应多个不同的上游 `externalItemId`，列表会合并成一行，不能据此认定数据重复或要求只剩一个原始档案。认领使用 `warehouse-list` 返回的代表 `externalItemId`。建档沿用 `warehouse-creatable` 返回的服务端代表资料。预览中的 `currentSourceCount` 显示本轮查到的同码原始记录数，`warehouseSource.locations` 或 `source.locations` 显示合并后的实际仓范围。

## 第 2 节 已有商品的认领、自动匹配与解绑

用对应的 `input-schema` 查看必填字段、约束和 JSON 示例。

```bash
oms mappings products input-schema channel-auto-pair
oms mappings products input-schema warehouse-claim
oms mappings products input-schema warehouse-unlink
oms mappings products input-schema warehouse-auto-pair
```

| 命令 | 输入及真实语义 |
|---|---|
| `channel-auto-pair` | `{salesChannelId,channelListingIds}`，最多 200 个明确选中的刊登。重新计算建议后只提交选中且仍在该活跃连接、未删除、未配对的对象 |
| `warehouse-claim` | `{installationCode,externalItemCode,masterVariantId,locationIds?}`。省略仓库数组则在该货号返回的全部仓逐条新增绑定，已有同一商品绑定跳过，其他商品绑定保留 |
| `warehouse-unlink` | 同上。按当前货号、商品及所选仓库解析真实映射 ID，逐条解绑，省略仓库数组则解除该商品在此货号上的全部本连接绑定 |
| `warehouse-auto-pair` | `{installationCode,masterVariantIds}` 使用服务端当前预览，逐商品应用，保留新建/跳过计数。或显式 `{installationCode,all:true}` |

这些操作可先用 `--preview` 只读查看，再用同一 `--data --yes` 确认。也可带预览返回的 `--preview-fingerprint` 额外核对来源与范围未变。它们不强制使用建档凭据。`--dry-run` 只校验输入并输出离线计划，不访问 API。`--yes` 是 CLI 执行确认，不能替代用户授权。

```bash
oms mappings products warehouse-claim --data '{"installationCode":"inst_wms","externalItemCode":"SKU-1","masterVariantId":"2070000000000000001"}' --preview
oms mappings products warehouse-claim --data '{"installationCode":"inst_wms","externalItemCode":"SKU-1","masterVariantId":"2070000000000000001"}' --yes
```

先展示并核实实际仓库与商品后再执行。认领按当前源商品的 `externalItemId` 定位。增加认领会保留原有绑定。需要改已有货号绑定时用 `catalog variant-location-update <mappingId> --data --yes`。渠道单条认领/显式换绑用 `catalog listing-manual-link <listingId> --channel-id <salesChannelId> --data --yes` 核验当前渠道归属后再提交，解绑用 `catalog variant-channel-listing-delete <linkId> --yes`。手工录入没有上游对象的映射沿用 `catalog variant-channel-listing-upsert` 或 `catalog variant-location-upsert`，不要把占位编号伪装成同步对象。

渠道匹配只扫描服务端前 200 条未配对刊登。`NO_SUGGESTION_IN_LIMITED_SCAN` 表示这次有限扫描没有该建议，不能报告“没有任何可匹配商品”，更不能自动改为建新品。移除、跨渠道或已配对对象不会被批量认领。

仓库服务端返回 `previewable:false` 时，必须由用户明确选择 `all:true` 才能提交整连接任务。预览保留 `availableItemCount`。`totalSelected` 和 `expectedCounts` 为 null 表示逐行数量未知，实际成功或跳过的批数从任务读取。这个任务在执行时评估整个连接，可能包含确认后发生的变化，指纹不冻结它的对象集合。不得将它描述为只操作眼前勾选的 SKU。

多仓认领、解绑与逐商品自动配对会保留每条 `SUCCEEDED/SKIPPED/FAILED/UNKNOWN`。接口 HTTP 成功不等于每行成功。部分失败只报告实际结果，不回滚成功行，不自动重放结果未知的请求。

## 第 3 节 预览并确认从上游建档绑定

两个建档动作强制要求先进行一条独立只读调用，取得一次性 `previewFingerprint`。直接带 `--yes` 而没有有效凭据会被拒绝。预览显示完整选择的总数、当前页实际对象、预计 `CREATE/SKIP/CONFLICT`、作用域和假设。`scopeFingerprint` 覆盖整个选择及来源状态，`executionContext` 明示环境、租户和商户。

```bash
oms mappings products input-schema channel-create-master
oms mappings products channel-create-master --data '{"salesChannelId":"2070000000000000010","channelListingIds":["2070000000000000020"]}' --preview
# 用户确认对象和影响后，填入刚取得的凭据
oms mappings products channel-create-master --data '{"salesChannelId":"2070000000000000010","channelListingIds":["2070000000000000020"]}' --preview-fingerprint <previewFingerprint> --yes

oms mappings products input-schema warehouse-create-master
oms mappings products warehouse-create-master --data '{"installationCode":"inst_wms","codes":["SKU-1","SKU-2"]}' --preview --size 2
oms mappings products warehouse-create-master --data '{"installationCode":"inst_wms","codes":["SKU-1","SKU-2"]}' --preview-fingerprint <previewFingerprint> --yes
```

所有示例 ID、安装编码与 SKU 均须换成本轮已查询并由用户选择的值。确认调用必须保持同一环境、配置目录、profile、租户、商户与相同 JSON 选择。CLI 会重新读取来源与有效配对状态，变化时以 `preview_changed` 拒绝写入。凭据在首次写入前通过原子消费删除，两个并发调用只有一个能消费成功。结果未知时也不能复用。`OMS_READ_ONLY=1` 可做预览及离线计划，不能执行写入。

大选择默认每页展示 5 行，可用相同 `--data --preview --page <n> --size <n> --fields <paths>` 逐页看全。`totalSelected/hasMore` 表示完整范围。展示页码和字段不会改变选择，来源不变时各页的 `scopeFingerprint` 相同。目标 ID、SKU、预计动作、来源修订和完整作用域始终保留，不能通过字段投影隐藏。非空选择的页码越界，或请求字段在当前页全部不存在时，CLI 会报错且不发放凭据。修正页码或字段后重新预览。每次有效预览会给出新的可用凭据，可用最后审阅页返回的凭据提交完整选择。正式提交不接受展示分页参数，避免误把一页当成写入子集。输入 schema 的 `--field` 则用于看输入字段，与预览字段投影不同。

```bash
oms mappings products warehouse-create-master --data '{"installationCode":"inst_wms","allFiltered":true,"keyword":"SKU-"}' --preview --page 1 --size 5 --fields externalItemCode,source.name,source.baseUomName,expected,reason
oms mappings products warehouse-create-master --data '{"installationCode":"inst_wms","allFiltered":true,"keyword":"SKU-"}' --preview --page 2 --size 5 --fields externalItemCode,source.name,source.baseUomName,expected,reason
```

渠道建档单批最多 200 个刊登，按渠道与外部商品分组。已认领项跳过，已知 SKU 冲突会阻断同组未配对的选中行。商品标题、描述、品牌和图片来自该组的商品父刊登。预览会在同一当前连接核对父组，显示 `parentSources`、每行 `productSource` 及父、变体的`version/updateTime`。没有父刊登时，明确显示 `VARIANT_FALLBACK`，由组内第一个选中且未配对的变体提供商品头。父刊登和变体的核心资料与修订信息均进入指纹，描述或修订变化会中止建档。详情未单列的原料字段通过实际版本及更新时间核对，缺少可用修订信息时不会发凭据。

预计新建只是当前源与精确占用信息的估计，后端还会事务内校验、复用已有父商品或按行返回冲突。来源使用占位 SKU 时，以提交回执及主商品查询中的 SKU 为准。需要查看完整父或变体源详情时用 `catalog listing <listingId> --fields id,channelSku,titleOverride,descriptionOverride,channelAttributes,version,updateTime`。

仓库建档明确选 `codes` 时最多 1000 个。选 `allFiltered:true` 时可带 `keyword/locationId`，CLI 一次读取该筛选的可建编码和明细，核对行数与总数相等，且每个编码有效、唯一。若返回 `selection_changed` 或 `complete_selection_unavailable`，请缩小筛选或明确选择编码，再取得完整预览。

完整预览可能需要多个查询，每次快照查询最多等待 120 秒。出错时，`data.request` 给出端点、筛选和 `timeoutMs`，`data.sourceError` 保留服务端原因及可用的 HTTP 状态。超时后本次选择仍待核实。

确认时 CLI 重新核对来源，只把预览中的明确编码提交给后台，每个任务最多 1000 个编码。保存每个受理任务的 `id/taskNo` 以便逐项回查。

仓库任务的 `installationCode` 只限定名称、单位和条码的资料来源。建档后的自动补配会按 SKU 跨当前商户所有仓库连接执行，可能补映射和单位，也可能清理不可用货品的旧绑定。预览中的 `MERCHANT_WIDE_SKU_RECONCILIATION` 标识这个范围。向用户展示当前候选仓，完成后按第 4 节回查实际绑定和单位。

跨连接核对使用选中编码的精确匹配。即使用仓库商品名称搜到货号，预览仍会计入其他连接里同码、不同名的候选仓。

## 第 4 节 任务受理、逐行结果与安全回查

```bash
oms mappings products tasks --type create-master --created-from <ISO时间> --size 10
oms mappings products tasks --type auto-pair --size 10
oms mappings products task <taskId>
oms mappings products task-items <taskId> --status FAILED --page 1 --size 10
oms mappings products task-items <taskId> --seq-no-after 20 --size 10
oms mappings products task-items <taskId> --verify-bindings --size 1 --fields targetLabel,status,verification.masterVariantId,verification.bindings,verification.pairing.warehouses
```

这些查询限定本商户的 `WAREHOUSE_ITEM_CREATE_MASTER/WAREHOUSE_ITEM_AUTO_LINK` 任务，拿其他业务的任务 ID 会拒绝。`task` 状态 `QUEUED/RUNNING` 只是排队或运行中。`COMPLETED` 仍可能含失败、跳过行，逐行看 `task-items`。明细支持 `PENDING/SUCCEEDED/FAILED/SKIPPED` 与分页/顺序游标。

`--verify-bindings` 对本页建档成功或跳过的行按精确 SKU 查找主变体，再读取实际仓库绑定和单位配对。找不到唯一商品或回查失败时返回 `verification.outcome:unverified`，不能据任务成功声称可正常出入库。用小页和 `--fields` 看必要内容。UOM 缺项用 `product-pairings variant <variantId>` 及既有 `catalog variant-uom-upsert/location-uom-upsert` 修复，真实换算关系必须来自用户或仓库事实，不能按单位名字猜。

同仓同码有多个外部档案编号时，分别读取商品、每条绑定的 ID、绑定状态和单位状态。一条关系可以同时显示 `BOUND` 和单位 `MISSING`。先确认该商品、仓库和货号的生效绑定，核对仓库单位字典，再决定在哪条绑定上补配。

任务提交响应丢失、返回缺少受理 ID 或网络错误时，结果是 `unknown`。先用相同商户、任务类型、提交时间范围查 `tasks`，再按商品编码和任务明细核实，不能自动重新建档。已经返回真实 ID 后，后续回查失败只保留 `readbackError`，不把已受理任务误报为未提交。

## 第 5 节 商品抽屉的立即同步

```bash
oms mappings products channel-sync-resources --channel-id <salesChannelId>
oms mappings products warehouse-sync-resources --installation-code <installationCode>
oms mappings products input-schema channel-sync
oms mappings products input-schema warehouse-sync
```

页面按钮仅在插件声明该资源且当前用户可写时显示。渠道只同步 `products`，仓库只同步 `items`。定时 `enabled:false` 不阻止手动调用，不能把定时开关当按钮存在与否的依据。调用前向用户说明同步会更新哪些 OMS 商品资料。

```bash
oms mappings products channel-sync --data '{"salesChannelId":"2070000000000000010"}' --preview
oms mappings products channel-sync --data '{"salesChannelId":"2070000000000000010"}' --yes
oms mappings products warehouse-sync --data '{"installationCode":"inst_wms"}' --yes
oms mappings products channel-sync-runs --channel-id <salesChannelId> --limit 20
oms mappings products warehouse-sync-runs --installation-code <installationCode> --limit 20
oms mappings products warehouse-sync-items <runId> --installation-code <installationCode> --limit 50
```

`started:true` 只表示发起，`started:false` 保留 `reason/message`，例如已在运行或未配置。同步完成要读取同连接的 `*-sync-resources` 和 `*-sync-runs`，必要时用 `channel-sync-items <runId>` 或 `warehouse-sync-items <runId>` 查看逐条结果。从插件同步运行记录复制 `runId`。任务中心使用独立的 `taskId`。

同步运行列表服务端最多取最近 100 次，明细最多 500 条。`--limit` 控制这次取数上限，`--page/--size` 只在已取回的数组上分页，不能声称包含全部历史。`--dry-run` 不访问插件。同步同样受只读上下文与确认护栏约束。
