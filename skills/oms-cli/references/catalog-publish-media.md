# 图片与渠道发布

发布写入前必须读取[发布输入契约与错误恢复](catalog-publish-input.md)，并用 `catalog-publish input-schema <action>` 核对请求形状；不能从预览输出或历史数据猜输入。

## 第 1 节 图片分三次确认

1. **上传确认**：展示用户提供的本地文件及用途；确认后 `oms catalog-media upload <file> --yes` 直接上传 file-app。
2. **关联确认**：取得返回 `accessUrl` 后，展示要放入的主商品/SKU/渠道草稿及图片顺序，确认后调用对应更新命令。
3. **发布确认**：关联成功不代表已发到渠道；保存草稿、预览影响，再单独确认 submit。

```bash
oms catalog-media upload './images/tee-front.jpg' --dry-run
oms catalog-media upload './images/tee-front.jpg' --yes
```

`<file>` 是相对工作区根目录的路径，`generate_image` 返回的 `images/xxx.jpg` 原样传入即可，前导 `./` 或 `/` 都按根目录理解；报「文件不存在」时先用文件工具确认路径，不要换写法反复重试。

此命令仅用于商品图片，不是通用文件上传。只支持 JPG/JPEG、PNG，非空且不超过 5 MiB；CLI 检查扩展名与文件头必须一致，拒绝 WebP/GIF/PDF/文档及改后缀文件，不自动转换。底层文件服务与 Native 聊天附件上传逻辑不变。dry-run 只展示请求与文件元信息，不上传。可在宿主实际支持的图片查看能力里预览，但不依赖专用 inspect/hash 工具。成功返回文件名、类型、大小、sha256、accessUrl、permanent；若使用 `--sha256 <已确认摘要>`，内容变化会被拒绝，须重新确认。

文件服务地址由所选 profile 固定解析，不让 Agent 传 URL，也不让用户为上传另外配置 API key。dev/staging 对应预发文件服务；已有定制 prod/production profile 对应生产文件服务，并校验 IAM 环境一致。这不代表 CLI 已提供内置生产登录。上传请求没有服务端重放保证；超时或返回无效 URL 时如实报告“上传结果未知”，不自动重传。

关联字段：主商品 `imageUrls`（首张主图，最多 15 张）；SKU `defaultImageUrl`；渠道草稿 `publishDraft.channelImageUrls` / `publishDraft.variantPrices[SKU_ID].channelImageUrl`。保留现有图片集合，先展示追加、替换、排序差异，不能把“上传一张”理解为清空旧图。只引用真实返回 URL，不伪造链接。

## 包装结果只由服务端派生

- 先读取商品 `consumableIds` 完整列表与各项真实耗材详情；关联属于商品，不是发布草稿参数，不向 draft-create/update 或 dynamicFields 填入耗材 ID 来替代商品关联。支持多耗材且不限类型，修改关联的全量替换与 `[]` 解绑规则见商品主数据分册。
- 服务端按 SKU 自重 + 耗材空重之和（各自单位换算、同一耗材 ID 去重）生成发布包裹重量；无耗材或耗材空重缺失时仅累计已有空重，自重缺失不能用空箱重量冒充。SKU 自重本身不被包装总重覆盖；无效单位等情况以服务端预览及阻断为准。
- 发布包裹尺寸按 SKU 本体与各项耗材换算后的长、宽、高逐轴取最大值，不累加三边，不要求必须有箱类耗材。渠道只接受单一商品级重量时，取本次参与发布 SKU 的包装重量最大值，不取合计或首项。
- Agent 不另算包装数值、不猜空重或尺寸、不要求旧 default/package 输入，也不从主数据库读取已删除的旧包裹/默认值。以服务端预览及阻断为准；预览没有返回某项数值时说明未返回，不伪造结果。需要补尺寸时核实 SKU 本体或真实耗材资料并让用户确认修改，不能用历史包裹字段绕过。
- 耗材或关联改变后必须重新预览，旧 fingerprint 不再沿用；已提交任务按冻结载荷发送与重试，不由 Agent 重新计算。物流按 SKU 本体/规则箱回退，不承诺物流、面单已自动计入耗材。发布草稿/capability 及渠道 listing 的包裹字段仍保留各自契约，不与已删除的主数据字段混同。

## 第 2 节 发布命令面

下表前缀均为 `oms catalog-publish`。

| 命令 | 用途 / 输入 |
|---|---|
| input-schema <action> | 本地只读查询 draft-create/update/preview/submit/cancel 的输入 schema、示例与保存语义，不访问网络 |
| targets | 真实可发布渠道，来自销售渠道接口 |
| forms | 必填 `--installation-code`（可重复，对应 installationCodes）及 `--operation-type`，读取渠道动态表单 |
| field-schema | 只读 GET；必填 `--installation-code`（单数 installationCode）、`--operation-type`，可选 `--channel-category-id`；读取本次规格/属性定义 |
| draft-create | `--data` 批量创建草稿；masterProductIds、salesChannelIds、operationType |
| draft-get <jobId> | 草稿、version、目标、publishDraft 与动态字段 |
| draft-update <jobId> | `--data` 保存 version、publishDraft，可带顶层 dynamicFields、dynamicFormSnapshotByInstallation |
| draft-preview <jobId> | `--data` 的 version、forceDraftPublish；只读校验已保存草稿 |
| draft-submit <jobId> | `--data --yes` 的 version、previewFingerprint、forceDraftPublish；触发渠道发布 |
| draft-cancel <jobId> | `--data '{"version":2}' --yes` 取消草稿 |
| list, get <batchId> | 发布批次历史/逐渠道 job；list 可筛 master-product-id、status、operation-type、source-channel/code、installation-code、submitted-from/to |
| workbench | 分页工作台，可筛 keyword/status/installation-code |
| workbench-summary, workbench-stores | 工作台统计/店铺；summary 可筛 keyword/installation-code |
| product-summaries | `--master-product-id` 可重复，查询商品发布摘要 |

## 第 3 节 Agent 编排与真实输入

先查主商品/SKU、targets、forms，再识别缺项。通用字段放主商品；平台特殊要求按 form schema 填动态字段，不塞进通用属性。映射缺失先走映射分册；READY 仅表示当前校验通过，不等于业务审批。

以下 ID、版本、安装 code、fingerprint 均需替换为实际查询结果；JSON 展示的是端点真实形状，不能整段盲执行：

```bash
oms catalog-publish targets
oms catalog-publish forms --installation-code shopify-1 --operation-type CREATE_PRODUCT
oms catalog-publish draft-create --data '{"masterProductIds":["2070000000000000001"],"salesChannelIds":["2070000000000000030"],"operationType":"CREATE_PRODUCT"}'
oms catalog-publish draft-get 2070000000000000080
oms catalog-publish draft-update 2070000000000000080 --data '{"version":1,"publishDraft":{"channelTitle":"Cotton T-shirt","priceRule":{"base":"BASE_PRICE","percentage":"110","fixedAdjustment":"2"},"variantPrices":{"2070000000000000002":{"channelPrice":"23.90","channelCurrency":"USD"}}},"dynamicFields":{}}'
oms catalog-publish draft-preview 2070000000000000080 --data '{"version":2,"forceDraftPublish":false}'
oms catalog-publish draft-submit 2070000000000000080 --data '{"version":2,"previewFingerprint":"<本次预览返回值>","forceDraftPublish":false}' --yes
oms catalog-publish get 2070000000000000090
```

草稿 update 是全量保存：从 draft-get 保留本次不改的配置，再构造请求；示例省略项不能机械覆盖已有草稿。null 覆盖值表示恢复继承，空文本/列表表示清空；`dynamicFields` 在请求顶层。只保存后再以新 version 预览，展示后端返回的 READY/WARNING/BLOCKED、价格、币种、问题与修复建议；BLOCKED 不提交，WARNING 解释后让用户决定。`forceDraftPublish` 会改变发布选择，不能为绕过问题自动设 true。

仅本次草稿的类目覆盖使用 `publishDraft.channelCategoryId` 和 `publishDraft.channelCategoryName`，值分别来自用户选定候选的 externalId 与 name（candidate.name 写入 channelCategoryName），不是 OMS categoryId。先 draft-get，保留现有 publishDraft、dynamicFields 与 dynamicFormSnapshotByInstallation，再替换这两个字段并携最新 version 保存；不是只发两个字段去覆盖整份草稿。清除本次类目覆盖时将两字段设为 null，恢复继承后须重新 preview，可能再次出现缺映射；此操作不写共享字典表。

价格规则 `base` 为 BASE_PRICE/COST_PRICE；percentage 是乘数百分比，110 表示 1.10 倍，fixedAdjustment 为固定调整。`variantPrices` 是 SKU ID → `{channelPrice,channelCurrency,channelImageUrl}` 的对象。CLI 校验输入形状后原样传递这些参数，不做定价/换汇算法；缺价格或币种不能编造，结果以服务端预览为准，没有 `prices-preview` 命令。

变更主数据、映射、图片、草稿或价格后，重新保存/预览并确认，不能沿用旧 fingerprint；版本冲突先读新详情，不盲增版本。submit 返回成功只说明请求被接受，须按返回 batch/job ID 查询结果，逐渠道区分成功、失败、处理中。超时/未知先查当前 draft、批次/工作台；不能重复创建草稿或重复发布来“试一次”。没有明确结果就报告未知及已知 ID。

## 第 5 节 本次渠道规格与属性

`forms` 管顶层 `dynamicFields`；`field-schema` 管 `publishDraft.channelFields`，两者不能互相替代。先 draft-get，使用草稿或最新预览的 `effectiveOperationType` 查询 schema，不沿用最初请求的 CREATE；渠道类目使用覆盖值或当前映射的 externalId，不是 OMS categoryId。示例中的实际动作、安装 code、类目 ID 必须来自本轮查询：

```bash
oms catalog-publish field-schema --installation-code shopify-1 --operation-type CREATE_PRODUCT --channel-category-id aa-1-13
```

下面只是 `publishDraft` 的局部字段形状，不是完整 PUT。示例假定只有一个现有 SKU，所有 ID、definitionId 和来源名称均须替换为真实查询结果：

```json
{
  "channelFields": {
    "axes": [{"name": "Color", "sourceOptionName": "Shade"}],
    "variants": [{"masterVariantId": "2070000000000000002", "values": {"Color": "Red"}}],
    "attributes": [{"definitionId": "gid://shopify/MetafieldDefinition/123", "value": "Cotton", "sourceAttributeId": "2070000000000000011"}]
  }
}
```

- `axes` 为 `{name, sourceOptionName?}`；`variants` 为 `{masterVariantId, values:{轴名:字符串}}`；`attributes` 为 `{definitionId, value:字符串, sourceAttributeId?}`。数字、布尔属性也用字符串值。`sourceOptionName` / `sourceAttributeId` 可不填，但不填不获得对应缺映射豁免。
- `definitionId` 必须来自当前 schema 的 `productAttributes`；按返回的 options（editable、maxAxes、allowCustomName/Value）、choices、validations 校验候选。namespace/key/type/validations/choices 等可信 metadata 由后端重新查询 schema 并补齐，Agent 不把它们填入草稿属性，不伪造定义或借 dynamicFields 绕过校验。
- `CREATE_PRODUCT` 可按 schema 编辑规格及属性；一旦提供规格覆盖，就要包含全部现有 SKU，每个 masterVariantId 恰好一次，每行覆盖全部轴且值非空，组合唯一。不是增删 SKU 或重建主商品矩阵。
- `UPDATE_PRODUCT` 只允许本次属性覆盖，axes/variants 必须为空或不提供；`PUBLISH_PRODUCT` 禁止非空 channelFields。不能用创建时的 schema 对更新或发布动作继续填规格。
- channelFields 仅作用于本次店铺发布，不回写主商品、不写共享字典表。只有整体校验通过且 source 合法时，sourceOptionName 才豁免对应 VARIATION 缺映射，sourceAttributeId 才豁免对应 ATTRIBUTE/ATTRIBUTE_VALUE 缺映射；不是任意填写就生效。品牌及未覆盖的缺映射仍阻断，是否可提交以最新 preview 为准。
- 换类目（含清除覆盖、恢复继承）必须重新查询 schema 并核对 channelFields。前端切换类目会清空 channelFields，但后端 PUT 不会自动清空；Agent 应展示影响，获得确认后显式清空或按新 schema 重建，不能机械保留旧规格/属性。
- Shopify 返回 `SHOPIFY:GLOBAL` 缓存中的规格建议及受支持的简单 PRODUCT 属性，非实时类目 schema；传 channelCategoryId 不代表按该类目实时拉取定义。检查 `truncated`，为 true 时明确结果被截断，为 false 也不代表 Shopify 全部字段或实时全集。空结果、不可编辑或 schema 查询失败时不编造字段。

保存时保留未改配置，携最新 version 执行 draft-update → draft-preview → 展示差异并确认 → draft-submit，使用新 previewFingerprint。实际动作、类目、channelFields 或 schema 发生变化后重新保存、预览和确认；BLOCKED 不提交，旧 fingerprint 和旧授权不能复用。CLI 校验固定输入结构后传递 JSON，不自动查询渠道 schema、修复映射或编排发布。
