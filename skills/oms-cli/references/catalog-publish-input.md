# 发布输入契约与错误恢复

## 第 1 节 写入前读契约，不猜结构

发布前必须实际读取本分册和[图片与渠道发布](catalog-publish-media.md)，再查询本次命令的输入契约。加载 Skill 索引不代表已经读取分册。

```bash
oms catalog-publish input-schema draft-create
oms catalog-publish input-schema draft-update
oms catalog-publish input-schema draft-preview
oms catalog-publish input-schema draft-submit
```

Native 示例：`oms_cli({"args":["catalog-publish","input-schema","draft-update"]})`。这是本地契约查询，不保存数据、不需要额外登录。`forms` 是插件动态表单；`field-schema` 是渠道规格/属性定义；两者都不是完整请求体 schema。空 forms 表示当前没有该类表单，不能据此猜另一种 operationType。

发布草稿命令会在实际发送和 `--dry-run` 时校验输入结构。dry-run 通过只表示本地契约检查通过且已生成请求计划，不表示版本有效、SKU 存在、价格符合店铺要求或服务端预检 READY。其他没有声明输入 schema 的命令不能据 dry-run 推断结构正确。旧宿主不支持 input-schema 时报告 CLI 版本缺口，按已核对的分册处理；不能改用真实写入探测字段。

## 第 2 节 输入与输出分开

| 数据 | 正确输入 / 说明 |
|---|---|
| 创建动作 | `operationType="CREATE_PRODUCT"`，不是 `CREATE`；后续使用服务端 `effectiveOperationType` |
| 手工渠道价 | `publishDraft.variantPrices[masterVariantId].channelPrice` |
| 手工价币种 | 同一对象的 `channelCurrency`，必须等于目标店铺币种 |
| SKU 渠道图片 | 同一对象的 `channelImageUrl`；不覆盖其他 SKU |
| 单次渠道类目 | `publishDraft.channelCategoryId/channelCategoryName`，取真实候选的 `externalId/name` |
| 规格/属性覆盖 | `publishDraft.channelFields`，结构见发布分册第 5 节 |
| 动态表单实际值 | 顶层 `dynamicFields[outputKey]` |
| 动态表单快照 | 顶层 `dynamicFormSnapshotByInstallation[installationCode]`，按真实 formCode、schemaVersion、scope、outputKey、formData 构造 |
| 价格计算结果 | 顶层 `variantPrices[]`、冻结结果 `resolvedVariantPrices[]` 及其中 `manualPrice/sourcePrice/calculatedPrice` 是只读输出，不可回写 |

`variantPrices` 的输入是 **OMS masterVariantId → 对象**，不是 SKU 编码 → 字符串，也不是数组；不能把 `manualPrice` 当成 `channelPrice` 的别名。商品已有源价和目标店铺币种不同，应输入用户已确认的目标币种手工渠道价；这是本次店铺定价，**不是自动换汇**，也不需要把 OMS 基础价或币种改掉。没有自动汇率能力不等于不能填写手工渠道价。

示例展示一个 SKU 的完整保存形状，所有值均须来自当前草稿、真实候选或用户确认。实际商品有多个 SKU 时保留全部已有覆盖；未修改的描述、图片、动态字段等必须沿用实际内容，不能复制下面的 null/空集合清空它们。类目名称仅示意候选形状，不是本轮可直接采用的候选：

```json
{
  "version": 3,
  "publishDraft": {
    "priceRule": {"base":"BASE_PRICE","percentage":"100","fixedAdjustment":"0"},
    "variantPrices": {
      "2070000000000000002": {"channelPrice":"200","channelCurrency":"USD"}
    },
    "channelTitle": "Cotton T-shirt",
    "channelDescription": null,
    "channelBulletPoints": null,
    "channelKeywords": null,
    "channelImageUrls": ["https://example.com/product.jpg"],
    "channelCategoryId": "aa-1-13",
    "channelCategoryName": "Shirts & Tops",
    "channelFields": {
      "axes": [{"name":"Color","sourceOptionName":"Shade"}],
      "variants": [{"masterVariantId":"2070000000000000002","values":{"Color":"Red"}}],
      "attributes": []
    }
  },
  "dynamicFields": {},
  "dynamicFormSnapshotByInstallation": {}
}
```

金额优先使用十进制字符串，ID 始终保留字符串。手工价优先于 priceRule，不是与默认 100% 规则冲突。没有手工价才按来源价格计算；最终价格以服务端 preview 为准。一次性展示全部 SKU 的缺项、目标币种、候选及拟补内容；已经确认的价格不因 JSON 写法修正反复索要。

## 第 3 节 安全保存与补齐

- **全量保存**：draft-get 读完整详情，只提取 version、publishDraft、dynamicFields、dynamicFormSnapshotByInstallation 等请求允许字段，保留未修改配置。不要把整个响应回写，不以“先只改标题测试接口”清空其余配置。
- **缺项分流**：OMS 事实字段回到主商品/SKU；单次店铺价格和分类用草稿覆盖；规格与属性按 field-schema；插件动态表单按 forms 同步填写实际值和快照。不要把所有缺项塞入 dynamicFields，或因未找到结构去修改主数据/永久映射。
- **动态表单**：以服务端返回的 outputKey 为完整键，包括其中的点号，不自行拆成多层；快照 formData 与对应实际值一致。没有表单就保留合法空集合，不编造 Shopify 表单名。
- **类型/未知字段错误**：一次阅读全部 issues 的路径、预期形状及 hint，按 input-schema 修正。不轮换数组、字符串、manualPrice 等猜法，不真实保存来验证推测。
- **版本冲突**：重新 draft-get 并比对配置与已确认方案，不能只递增 version；不能根据 409 后读到的值推断刚才的字段写法生效。
- **截断**：详情被截断时，禁止根据残缺 JSON 构造全量 PUT；draft-get 不是分页列表，不能盲加 --size/--page。没有可获得完整数据的受支持方式时停止保存并说明限制。
- **保存后**：核对返回配置是否与目标一致，用返回的新 version 调 draft-preview，一次展示全部 BLOCKER/WARNING 及最终 SKU 价格币种。BLOCKED 不 submit，也不自动设置 forceDraftPublish。
- **确认与提交**：沿用发布分册的确认规则，不为相同补全方案重复出卡。仅使用本次预览真实 fingerprint；超时或结果未知先查已有 job/batch，不能重新创建草稿或重复提交探测结果。

## 第 4 节 商品成功不等于图片已就绪

回查同时读取 `status`、`externalProductId` 和 `platformResponse.warnings`。`SUCCESS + SHOPIFY_IMAGE_SYNC_FAILED` 表示商品主体已发布，但图片流程没有验证全部成功；**不重新创建商品**，也不重新上传已成功取得 URL 的图片。

- `diagnostics.reason=READINESS_TIMEOUT`：在有限等待内未验证图片全部 READY 或默认图关系可见，报告“商品已发布，图片状态待核验”。不是下载失败证明，不等于必须手工补图。
- `diagnostics.reason=MEDIA_FAILED` 且错误码为 `IMAGE_DOWNLOAD_FAILURE`：这是平台已明确下载源图失败，不是单纯等待不足；列出真实失败媒体及关联 SKU，不能靠延长轮询声称修复。白图成功、蓝图失败时分别报告，不笼统声称全部图片失败。
- 其他诊断按实际 reason、media 状态、受影响 ID 和安全错误码解释；没有具体原因的旧 warning 只能报告未验证，不自行归因为鉴权、MIME、平台限制或“与 OMS 无关”。
- 单个 variantId 不足以证明该 SKU 失败；以明确的未就绪/失败媒体及关系诊断为准。
- 有受支持的只读平台状态查询时先核实；仅有 OMS 批次历史则说明它是当时结果，不能把反复读取旧 warning 当作实时图片状态。没有能力时交由排障，不编造命令或绕过宿主权限直连平台。
- 平台明确媒体 FAILED、关系异常或最终需要补图时，按证据展示修复范围，再取得对应写授权；不自动重发 productSet、重新发布或启动无限轮询。
