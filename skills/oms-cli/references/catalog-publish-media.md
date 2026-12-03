# 图片与渠道发布

发布写入前必须读取[发布输入契约与错误恢复](catalog-publish-input.md)，并用 `catalog-publish input-schema <action>` 核对请求形状；不能从预览输出或历史数据猜输入。

示例以独立 CLI 的 `oms` 命令展示；Native 使用 `oms_cli` 参数数组，去掉 `oms` 并按原参数顺序传入，内联 JSON 作为一个字符串参数。业务选择与确认按 [oms-cli](../SKILL.md) 的实际宿主分支处理：优先调用实际 ask 工具，正文同时告知用户未看到卡片时如何回复确认；工具缺失或明确失败时按 [确认流程](../../oms-product/references/confirmation-flow.md) 等待明确文本确认，不绕过宿主强制审批。执行遵守宿主现有权限模式和 CLI guard，不额外引入强制审批策略。

## 第 1 节 按用户图片指令直接执行

用户明确要求“把这张图设为商品主图”或“设为指定 SKU 图片”，且图片、目标和用途明确时，该指令已授权所需上传和绑定，不再分别询问。核实当前环境、IAM 登录及租户/商户上下文即可沿用授权；不新增认证步骤或反复确认。仍需读取最新对象版本和现有图片，确保不覆盖无关内容。

1. **取得图片并上传**：Native 支持附件桥接时，按 [商品附件流程](../../oms-product/references/confirmation-flow.md) 第 4 节选择真实 reference，再通过 `oms_cli` 上传；外部直接运行 CLI 时，对获准的可读本地文件执行 `oms catalog-media upload <file> --yes`。只要求上传但未要求绑定时，不擅自关联商品。
2. **直接关联并回读**：取得真实 `accessUrl` 后，按用户指定用途更新并回读。设主图时将其置于 `imageUrls` 首位，保留其他图片的相对顺序并避免重复，不清空旧图；设 SKU 图片时只更新目标 SKU 的 `defaultImageUrl`，不修改其他 SKU 或主商品图片。目标归属不匹配、图片/目标有歧义、图片上限不足或并发冲突改变操作影响时才停下说明或补问。上传成功但绑定失败不重新上传。
3. **发布另行授权**：设图不等于授权发布到渠道；发布仍需针对最新预览按发布流程取得授权，不从图片指令推导。发布读取已存商品图及已保存的渠道图片覆盖，不重新从会话找图上传。

```bash
oms catalog-media upload './images/tee-front.jpg' --dry-run
oms catalog-media upload './images/tee-front.jpg' --yes
```

此命令仅用于商品图片，不是通用文件上传。只支持 JPG/JPEG、PNG，非空且不超过 5 MiB；CLI 检查扩展名与文件头必须一致，拒绝 WebP/GIF/PDF/文档及改后缀文件，不自动转换。底层文件服务不变。Native 工具声明支持 `attachments list` 时，由宿主把当前会话选中的用户图（`source=user`）或成功生成图（`source=generated`）原文件交给 CLI，Agent 只使用返回的真实 reference 执行 `catalog-media upload <reference> --yes`，不读取服务器路径。生成图依据成功 `mcp__image_gen__GenerateImage` 元数据，历史用 `generated:<message-id>:<tool-call-id>:<file-index>` 定位；当前轮尚未保存历史的成功原图用宿主返回的 `generated-live:<turn-id>:<tool-call-id>:<file-index>`，其 `messageId=null`，同轮可直接上传，不等待历史落库或要求用户补发消息。当前轮结束、停止、重置或重连后重新列出历史引用；Native 通过平台 `GET /api/v1/open/sessions/{sessionId}/files?path=...` 读取原文件。`size=null` 表示原文件大小未知，不代表缩略图大小；仍需校验 5 MiB PNG/JPEG。绝不上传 200px 预览，不用 `ShareFiles` 一次性链接，不让模型传 path/url/base64。未部署该扩展时不能因加载 Skill 就假定桥接可用。外部直接运行 CLI 仍需同环境真实存在且实际可读的文件；远端 `filePath` 不能作为本地路径，没有可读文件或受支持的桥接时说明缺项，不伪造路径、引用或自动下载远端地址。dry-run 只展示请求与文件元信息，不上传。可在宿主实际支持的图片查看能力里预览，但不依赖专用 inspect/hash 工具。成功返回文件名、类型、大小、sha256、accessUrl、permanent；若使用 `--sha256 <已确认摘要>`，内容变化会被拒绝，须重新确认。

文件服务地址由所选 profile 固定解析，不让 Agent 传 URL，也不让用户为上传另外配置 API key。dev/staging 对应预发文件服务；已有定制 prod/production profile 对应生产文件服务，并校验 IAM 环境一致。这不代表 CLI 已提供内置生产登录。上传请求没有服务端重放保证；超时或返回无效 URL 时如实报告“上传结果未知”，不自动重传。

关联字段：主商品 `imageUrls`（首张主图，最多 15 张）；SKU `defaultImageUrl`；渠道草稿 `publishDraft.channelImageUrls` / `publishDraft.variantPrices[SKU_ID].channelImageUrl`。保留现有图片集合，不能把“上传一张”理解为清空旧图；明确的设主图/SKU 图片指令直接执行，不追加绑定确认，未明确的追加/替换范围才询问。只引用真实返回 URL，不伪造链接。

## 包装结果只由服务端派生

- 先读取商品 `consumableIds` 完整列表与各项真实耗材详情；关联属于商品，不是发布草稿参数，不向 draft-create/update 或 dynamicFields 填入耗材 ID 来替代商品关联。支持多耗材且不限类型，修改关联的全量替换与 `[]` 解绑规则见商品主数据分册。
- 服务端按 SKU 自重 + 耗材空重之和（各自单位换算、同一耗材 ID 去重）生成发布包裹重量；无耗材或耗材空重缺失时仅累计已有空重，自重缺失不能用空箱重量冒充。SKU 自重本身不被包装总重覆盖；无效单位等情况以服务端预览及阻断为准。
- 发布包裹尺寸按 SKU 本体与各项耗材换算后的长、宽、高逐轴取最大值，不累加三边，不要求必须有箱类耗材。渠道只接受单一商品级重量时，取本次参与发布 SKU 的包装重量最大值，不取合计或首项。
- Agent 不另算包装数值、不猜空重或尺寸、不要求旧 default/package 输入，也不从主数据库读取已删除的旧包裹/默认值。以服务端预览及阻断为准；预览没有返回某项数值时说明未返回，不伪造结果。需要补尺寸时核实 SKU 本体或真实耗材资料并让用户确认修改，不能用历史包裹字段绕过。
- 耗材或关联改变后必须重新预览，旧 fingerprint 不再沿用；已提交任务按冻结载荷发送与重试，不由 Agent 重新计算。物流按 SKU 本体/规则箱回退，不承诺物流、面单已自动计入耗材。发布草稿/capability 及渠道 listing 的包裹字段仍保留各自契约，不与已删除的主数据字段混同。

## 第 2 节 发布命令面

下表命令均加 `oms catalog-publish` 前缀；Native 按入口转换为 `oms_cli` 参数数组，`--data` 建议内联 JSON。外部沿用宿主固定的 profile；写入遵循 [oms-cli 执行边界](../SKILL.md)。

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
| draft-cancel <jobId> | `--data` 的 version 与 `--yes`；取消草稿，不是渠道下架 |
| list, get <batchId> | 发布批次历史/逐渠道 job；list 可筛 master-product-id、status、operation-type、source-channel/code、installation-code、submitted-from/to |
| workbench | 分页工作台，可筛 keyword/status/installation-code |
| workbench-summary, workbench-stores | 工作台统计/店铺；summary 可筛 keyword/installation-code |
| product-summaries | `--master-product-id` 可重复，查询商品发布摘要 |

## 第 3 节 Agent 执行步骤

1. **读商品、选目标**：查询主商品/SKU 和 targets；通过实际 ask_single_choice/ask_multiple_choice 展示渠道选择卡并等待结果，已经通过本流程选择的目标不重复问；选择只授权准备草稿与预检，不是最终发布确认。展示 name、pluginCode、externalCode、installationCode，目标 id 是 salesChannelId，不是安装 ID。通用字段放主商品，渠道要求不反写通用属性。
2. **读表单、补缺项与映射**：已有草稿先 draft-get；新任务先 draft-create 再 draft-get，取得 effectiveOperationType 后按选定 installation 读取 forms；规格/属性另读 field-schema，按当前渠道类目传 channelCategoryId。依据 schema 和 [映射分册](catalog-mappings-pairings.md) 解释缺项，按入口确认规则收集本次 channelFields 或共享映射的选择并等待结果；不猜 externalId，不借 dynamicFields 绕过字典。需要激活商品或修改映射时分别取得业务确认，不自动降级或跳过。
3. **创建/保存草稿**：已有发布意图且目标、载荷已明确时，直接执行 draft-create 或 draft-update；不为已确认的发布意图追加保存确认。已有草稿先 draft-get，保留未改配置，使用最新 version；只把成功返回的 ID/版本作为后续输入。
4. **技术预检与补全**：对已保存草稿调用 draft-preview，展示 READY/WARNING/BLOCKED、实际动作、价格/币种、图片、阻断与警告。预检 BLOCKED 不提交；按真实候选/schema 展示缺项推荐，通过选择卡收集类目、属性和规格。方案完整时展示全部补全项、作用范围及发布摘要，调用 ask_single_choice 提供“采用方案并发布”“修改方案”“暂不发布”。例如 Color/red/blue 只有真实候选支持且 SKU 对应明确时才推荐，不把示例当事实。用户确认“采用方案并发布”后保存并重新预检；同一确认方案通过后直接提交，不再追加最终发布确认卡。仍 BLOCKED、查询失败或无可行候选时说明剩余问题，不伪造修复成功。实际动作变化需重新读取 forms 与 field-schema 并核对方案。违规词检查未接入实际工具时标记“未执行”，READY 不表示合规审核、平台审核或用户审批通过。
5. **最终确认与提交**：首次预检通过后必须展示最终发布确认卡。先在正文展示商品、店铺、实际动作、SKU 价格币种、图片、类目/属性/规格及警告，再调用 ask_single_choice 提供“确认发布”“修改方案”“暂不发布”；正文同时提示“如果没有看到确认卡，也可以回复‘确认发布’”；等待用户确认后才能 draft-submit。最初发布请求与渠道选择均不代替此确认。失败补全路径已确认“采用方案并发布”且复检同方案通过时，不重复出卡。ask 返回 pending_action_request 后停止等待，取消/未提交不得 submit。使用最新 version、previewFingerprint 和已确认的 forceDraftPublish，不自动设 true，不沿用旧 fingerprint。超出已确认范围或新增待决定风险时重新确认；仅刷新版本且方案与影响未变时重新预检，不重复询问。完整规则见 [确认流程](../../oms-product/references/confirmation-flow.md)。
6. **回查并报告**：按真实 batch/job ID 查询，逐渠道报告成功、失败、处理中或未知。HTTP 成功/请求被接受不等于渠道上架；未知时附已知 ID 和错误，不无限等待，不重复创建或发布“试试看”。没有实际终态证据不宣称成功，也不承诺会话结束后自动通知。

### 页面六步

以上是 Agent 执行步骤，不是页面向导。当前页面顺序为：

1. **价格设置**：价格规则与 SKU 价格/币种。
2. **类目设置**：渠道类目及本次规格/属性 channelFields。
3. **标题与描述**：本次渠道文案。
4. **图片设置**：沿用当前图片步骤与执行边界。
5. **合规检查（占位）**：违规词检查未执行，不表示已通过合规审核。
6. **审阅与提交**：汇总本次配置、预览并确认提交。

## 第 4 节 草稿字段与并发

以下展示独立 CLI 的 shell 输入形状；所有命令沿用入口确定的同一 profile。示例 ID、金额、币种、版本和 fingerprint 不是已确认业务事实，须替换为本轮查询及用户确认的值；不要整段盲执行：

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

草稿 update 是全量保存：从 draft-get 保留本次不改的配置，再构造请求；示例省略项不能机械覆盖已有草稿。null 覆盖值表示恢复继承，空文本/列表表示清空；`dynamicFields` 在请求顶层。只保存后再以新 version 预览。

仅本次草稿的类目覆盖使用 `publishDraft.channelCategoryId` 和 `publishDraft.channelCategoryName`，值分别来自用户选定候选的 externalId 与 name（candidate.name 写入 channelCategoryName；共享映射请求的 externalName 也取 candidate.name），不是 OMS categoryId。先 draft-get，保留现有 publishDraft、dynamicFields 与 dynamicFormSnapshotByInstallation，再替换这两个字段并携最新 version 保存；不是只发两个字段去覆盖整份草稿。清除本次类目覆盖时将两字段设为 null，恢复继承后须重新 preview，可能再次出现缺映射；此操作不写共享字典表。

价格规则 `base` 为 BASE_PRICE/COST_PRICE；percentage 是乘数百分比，110 表示 1.10 倍，fixedAdjustment 为固定调整。`variantPrices` 是 SKU ID → `{channelPrice,channelCurrency,channelImageUrl}` 的对象。CLI 校验输入形状后原样传递这些参数，不做定价/换汇算法；缺价格或币种不能编造，结果以服务端预览为准，没有 `prices-preview` 命令。

变更主数据、映射、图片、草稿或价格后重新保存/预览；是否再次确认按第 3 节处理，同一补全方案已获发布授权且复检通过不重复确认。版本冲突先读新详情，不盲增版本。超时/未知先查当前 draft、批次/工作台；幂等头不等于所有端点都支持去重。externalProductId 属于渠道，新建处理中可为 null，不能仅凭 null 判定失败或渠道未创建。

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

保存时保留未改配置，携最新 version 执行 draft-update → draft-preview → 按第 3 节取得最终确认或沿用补全方案授权 → draft-submit，使用新 previewFingerprint。实际动作、类目、channelFields 或 schema 发生变化后重新保存、预览；超出已确认补全方案或新增业务风险才重新确认；BLOCKED 不提交，旧 fingerprint 和旧授权不能复用。CLI 校验固定输入结构后传递 JSON，不自动查询渠道 schema、修复映射或编排发布。
