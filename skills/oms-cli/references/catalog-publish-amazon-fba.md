# Amazon FBA 商品发布

本分册覆盖通过 OMS 把商品发布到 Amazon FBA 渠道的完整流程，包括发布配置结构、AI 建议生成、确认后提交。

---

## 第 1 节 发布前提条件

1. 商品已有至少一个有效 SKU（非 ARCHIVED 状态）
2. Amazon FBA 插件已安装并授权（`inst_amazon-fba_*`）
3. 目标销售渠道已启用（FBA 插件配置页 enable store 后自动激活）
4. 商品有标题、品牌、描述、主图

查询 FBA 安装和可用渠道：

```bash
oms catalog-publish workbench-stores
```

---

## 第 2 节 Amazon FBA 发布配置结构（dynamicFields）

Amazon FBA 的发布配置存在草稿的 `dynamicFields["amazon-fba"]`，结构如下：

```json
{
  "productType": "DESK",
  "listingKind": "STANDALONE",
  "parentSku": null,
  "variationTheme": null,
  "variantOptionMappings": [],
  "attributes": {},
  "variantAttributes": {},
  "attributeSources": {},
  "schemaVersion": null
}
```

**父子变体（PARENT_CHILD）时的完整结构：**

```json
{
  "productType": "DESK",
  "listingKind": "PARENT_CHILD",
  "parentSku": "DESK-PARENT-001",
  "variationTheme": "SIZE",
  "variantOptionMappings": [
    {
      "optionName": "size",
      "amazonThemeDimension": "SIZE",
      "values": {
        "2070000000000000001": "55 Inch",
        "2070000000000000002": "71 Inch"
      }
    }
  ],
  "attributes": {
    "item_highlight": [{"value": "Premium solid wood construction", "language_tag": "en_US"}]
  },
  "variantAttributes": {},
  "attributeSources": {},
  "schemaVersion": "DESK-2026"
}
```

---

## 第 3 节 字段说明

| 字段 | 必填 | 说明 |
|---|---|---|
| `productType` | ✓ | Amazon 商品类型，如 `DESK`、`HOME_FURNITURE`；从发布表单 SP-API 获取 |
| `listingKind` | ✓ | `STANDALONE`（单 SKU）或 `PARENT_CHILD`（父子变体） |
| `parentSku` | 父子时必填 | 父商品的 Seller SKU，建议用 OMS 商品的 SPU code |
| `variationTheme` | 父子时必填 | 变体主题，如 `SIZE`、`COLOR`、`SIZE_COLOR`；必须是该商品类型支持的值 |
| `variantOptionMappings` | 父子时必填 | OMS 规格 → Amazon 维度 → 每个 SKU 的规格值映射 |
| `attributes` | 视类型 | Amazon 商品类型特有属性（OMS 没有对应字段的），如 `item_highlight` |
| `attributeSources` | 可选 | OMS 自定义属性 → Amazon 属性的来源映射 |

**OMS 自动映射的字段（不需要填写）：**
- `item_name`：OMS 商品名称
- `brand`：OMS 品牌
- `product_description`：OMS 描述
- `main_product_image_locator`：OMS 主图（自动转为 OMS 代理地址）
- `purchasable_offer`：OMS SKU 价格
- `item_dimensions`、`item_weight`：OMS SKU 规格
- `externally_assigned_product_identifier`：OMS 条码（UPC/EAN/ISBN）

---

## 第 4 节 AI 建议生成流程

当用户说「帮我发布商品到 Amazon」时，按以下步骤进行：

### 步骤 1：读取商品信息

```bash
oms catalog-products get <masterProductId>
```

检查：标题、品牌、描述、图片、SKU 列表、`options`（规格维度）

### 步骤 2：查询可用 Amazon FBA 渠道

```bash
oms catalog-publish workbench-stores
```

找到 `pluginCode=amazon-fba` 的渠道，获取 `salesChannelId`

### 步骤 3：创建或获取发布草稿

```bash
oms catalog-publish draft-create --data '{
  "masterProductId": "<id>",
  "salesChannelId": "<channelId>",
  "operationType": "CREATE_PRODUCT"
}'
```

### 步骤 4：查询 Amazon 商品类型建议

根据商品名称/类目，向用户建议合适的 Amazon productType。常见映射：

| OMS 类目 | Amazon productType |
|---|---|
| 家具/桌子 | `DESK`、`HOME_FURNITURE` |
| 服装/上衣 | `SHIRT`、`TOP` |
| 电子产品 | `CONSUMER_ELECTRONICS` |
| 鞋类 | `SHOE` |

提供 2-3 个候选让用户选择，说明差异。

### 步骤 5：生成发布配置建议

根据商品信息自动生成配置，向用户展示：

```
准备发布商品「Large Solid Wood Work Desk」到 Amazon FBA 渠道 www-2 (US)

建议配置：
- 商品类型：DESK（办公桌）
- Listing 结构：父子变体（2 个 SKU：55寸、71寸）
- 父商品 SKU：Large-Solid-Wood-Work-Desk（来自 SPU code）
- 变体主题：SIZE
- 规格映射：
  - size: 55 → Amazon SIZE: 55 Inch
  - size: 71 → Amazon SIZE: 71 Inch

OMS 自动映射的字段（无需填写）：
✓ 标题：Large Solid Wood Work Desk
✓ 品牌：LinkerOffice
✓ 描述：Elevate your workspace...
✓ 主图：1 张
✓ 价格：$19,999 USD（两个 SKU）

需要补充的 Amazon 专有字段：
- item_highlight（商品亮点/卖点）：是否需要填写？

是否采用以上配置？可以修改任意字段后确认发布。
```

### 步骤 6：用户确认后保存草稿

```bash
oms catalog-publish draft-update <jobId> --data '{
  "version": 1,
  "publishDraft": {
    "priceRule": {"base": "BASE_PRICE", "percentage": "100", "fixedAdjustment": "0"},
    "variantPrices": {}
  },
  "dynamicFields": {
    "amazon-fba": {
      "productType": "DESK",
      "listingKind": "PARENT_CHILD",
      "parentSku": "Large-Solid-Wood-Work-Desk",
      "variationTheme": "SIZE",
      "variantOptionMappings": [
        {
          "optionName": "size",
          "amazonThemeDimension": "SIZE",
          "values": {
            "<variantId1>": "55 Inch",
            "<variantId2>": "71 Inch"
          }
        }
      ],
      "attributes": {}
    }
  }
}'
```

### 步骤 7：预览验证

```bash
oms catalog-publish draft-preview <jobId>
```

展示所有 BLOCKER/WARNING，逐一说明处理方式。

### 步骤 8：确认提交

```bash
oms catalog-publish draft-submit <jobId> --data '{
  "version": <最新version>,
  "previewFingerprint": "<预览fingerprint>"
}'
```

提交后查询发布进度：

```bash
oms catalog-publish batch-get <batchId>
```

---

## 第 5 节 常见问题处理

### 类目缺少字典映射

> `product.categoryId 类目缺少目标渠道字典映射`

**原因**：商品有 OMS 类目，但未配置 Amazon FBA 渠道的类目映射。
**处理**：只要在 `dynamicFields["amazon-fba"]` 里填了 `productType`，此校验自动跳过，无需配置字典映射。

### 变体维度缺少字典映射

> `product.options 变体维度缺少目标渠道字典映射`

**原因**：商品有规格维度，但未配置渠道字典映射。
**处理**：在 `variantOptionMappings` 里填写规格映射即可，无需配置字典映射。

### variation_theme 不合法

> `AMAZON_SUBMISSION_REJECTED: variation_theme is invalid`

**处理**：查询该商品类型支持的变体主题列表（在发布表单 `variationThemeOptions` 里），选择正确的值。

### 父商品 SKU 已存在

> `AMAZON_SUBMISSION_REJECTED: seller sku already exists`

**处理**：换一个唯一的 `parentSku`，如加上渠道后缀 `DESK-PARENT-001-US`。

---

## 第 6 节 Native 对话示例

用户：「帮我把办公桌发布到亚马逊 FBA US 渠道」

Agent 应：

1. 查商品信息 → 确认标题/品牌/SKU/规格
2. 查可用 FBA 渠道 → 确认 `www-2 (US)`
3. 建议 `productType=DESK`，展示理由
4. 自动生成 `variantOptionMappings`（从 `options` 里读规格维度）
5. 展示完整建议配置，标明哪些 OMS 自动映射、哪些需要用户补充
6. 等用户确认或修改
7. 保存草稿 → 预览 → 展示 BLOCKER → 再次确认 → 提交
8. 查询发布状态，报告结果
