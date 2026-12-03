---
name: oms-amazon-fba
description: 通过对话帮助用户把 OMS 商品发布到 Amazon FBA 渠道——自动生成 productType 建议、变体规格映射、必填属性补全，用户确认后完成发布。
---

# Amazon FBA 商品发布指南

## 第 1 节 触发场景

用户说以下任意内容时使用本 Skill：
- 「帮我发布商品到亚马逊」
- 「把这个商品推送到 Amazon FBA」
- 「发布到 Amazon US 渠道」
- 「创建 Amazon listing」

---

## 第 2 节 发布流程（8 步）

### 步骤 1：确认商品信息

```
oms_cli({"args": ["catalog", "product", "<masterProductId>"]})
```

从响应中提取：
- 商品名称、品牌、描述
- SKU 列表及 `options`（规格维度，如 `size`、`color`）
- 主图 URL
- 价格

### 步骤 2：查询可用 Amazon FBA 渠道

```
oms_cli({"args": ["catalog-publish", "workbench-stores"]})
```

找到 `pluginCode=amazon-fba` 的渠道，获取 `id`（即 `salesChannelId`）和渠道名称。

### 步骤 3：创建发布草稿

```
oms_cli({"args": ["catalog-publish", "draft-create", "--data", "{\"masterProductId\":\"<id>\",\"salesChannelId\":\"<channelId>\",\"operationType\":\"CREATE_PRODUCT\"}"]})
```

记录返回的 `jobId`、`batchId`、`version`。

### 步骤 4：生成配置建议并向用户展示

根据商品信息自动推断，向用户展示建议：

```
准备发布商品「<商品名>」到 Amazon FBA <渠道名>

📦 建议配置：
- Amazon 商品类型：<推断的 productType>（<理由>）
- Listing 结构：<STANDALONE 或 PARENT_CHILD>
  <如果父子变体>：
  - 父商品 SKU：<SPU code>
  - 变体主题：<SIZE/COLOR/等>
  - 规格映射：
    <option 名>: <OMS 值> → Amazon <维度>: <建议值>
    （每个 SKU 逐行列出）

✅ OMS 自动填充（无需配置）：
  标题、品牌、描述、主图、价格、尺寸、重量

⚠️ 需要补充的字段：
  - item_highlight（商品卖点）：建议填写 2-3 条

是否采用以上配置？可以直接说「确认」或告诉我需要修改的部分。
```

**productType 推断规则：**

| 商品特征 | 推荐 productType |
|---|---|
| 桌子、工作台、书桌 | `DESK` |
| 椅子、座椅 | `CHAIR` |
| 衬衫、T恤、上衣 | `SHIRT` |
| 裤子 | `PANT` |
| 鞋类 | `SHOE` |
| 手机配件 | `MOBILE_PHONE_CASE` |
| 电脑配件 | `COMPUTER_KEYBOARD` |
| 灯具 | `LAMP` |
| 通用家居 | `HOME_FURNITURE` |

如果无法确定，提供 2-3 个候选，让用户选择。

**listingKind 判断：**
- `options` 为空或只有一个 SKU → `STANDALONE`
- `options` 非空且有多个 SKU → `PARENT_CHILD`

**variationTheme 推断：**
从 `options` 里的维度名推断，常见映射：
- `size` → `SIZE`
- `color` → `COLOR`
- `size` + `color` → `SIZE_COLOR`
- `style` → `STYLE_NAME`

### 步骤 5：等待用户确认或修改

用户可能说：
- 「确认」→ 进入步骤 6
- 「productType 改成 HOME_FURNITURE」→ 修改后重新展示
- 「卖点：防水、耐磨、环保材质」→ 记录 item_highlight

### 步骤 6：保存草稿

构造完整的 `dynamicFields["amazon-fba"]`，调用 draft-update：

```
oms_cli({"args": ["catalog-publish", "draft-update", "<jobId>", "--data", "<JSON>"]})
```

**dynamicFields 结构（单 SKU）：**
```json
{
  "version": <当前version>,
  "publishDraft": {
    "priceRule": {"base": "BASE_PRICE", "percentage": "100", "fixedAdjustment": "0"},
    "variantPrices": {}
  },
  "dynamicFields": {
    "amazon-fba": {
      "productType": "DESK",
      "listingKind": "STANDALONE",
      "attributes": {}
    }
  }
}
```

**dynamicFields 结构（父子变体）：**
```json
{
  "version": <当前version>,
  "publishDraft": {
    "priceRule": {"base": "BASE_PRICE", "percentage": "100", "fixedAdjustment": "0"},
    "variantPrices": {}
  },
  "dynamicFields": {
    "amazon-fba": {
      "productType": "DESK",
      "listingKind": "PARENT_CHILD",
      "parentSku": "<SPU code 或用户指定>",
      "variationTheme": "SIZE",
      "variantOptionMappings": [
        {
          "optionName": "size",
          "amazonThemeDimension": "SIZE",
          "values": {
            "<variantId1>": "<值1>",
            "<variantId2>": "<值2>"
          }
        }
      ],
      "attributes": {
        "item_highlight": [
          {"value": "<用户提供的卖点1>", "language_tag": "en_US"},
          {"value": "<用户提供的卖点2>", "language_tag": "en_US"}
        ]
      }
    }
  }
}
```

### 步骤 7：预览验证

```
oms_cli({"args": ["catalog-publish", "draft-preview", "<jobId>"]})
```

展示预览结果：
- ✅ READY：可以提交
- ⚠️ WARNING：解释影响，让用户决定是否继续
- ❌ BLOCKER：必须修复，说明原因和修复方法

常见 BLOCKER 处理：
- `VARIANT_SKU_MISSING`：商品 SKU 未填，需先完善主商品
- `IMAGE_MISSING`：缺少图片，需先上传图片到商品
- `BRAND_MAPPING_MISSING`：品牌未配置字典映射（Amazon FBA 场景可忽略，已有自动映射）

### 步骤 8：确认提交

```
oms_cli({"args": ["catalog-publish", "draft-submit", "<jobId>", "--data", "{\"version\":<version>,\"previewFingerprint\":\"<fingerprint>\"}"]})
```

提交后查询发布进度：

```
oms_cli({"args": ["catalog-publish", "batch-get", "<batchId>"]})
```

报告结果：
- `PROCESSING`：Amazon 正在处理，稍后查看
- `SUCCESS`：发布成功，`externalProductId` 是 Amazon ASIN
- `FAILED`：发布失败，展示 `errorCode` 和 `errorMessage`，说明处理方式

---

## 第 3 节 对话规范

**必须做：**
- 一次性展示完整建议，不逐字段问
- 展示 OMS 自动映射了哪些字段，减少用户心智负担
- 修改某项时保留其他已确认项
- 预览发现 BLOCKER 时清晰说明原因，不自动绕过

**不能做：**
- 不猜 masterVariantId，必须从商品数据里读取
- 不编造 productType，提供候选让用户选
- 不自动重复提交，提交失败先查原因
- 不清空已有的草稿配置（全量保存）

---

## 第 4 节 查询发布历史

用户说「查看发布状态」、「Amazon 发布成功了吗」时：

```
oms_cli({"args": ["catalog-publish", "batch-list", "--size", "5"]})
oms_cli({"args": ["catalog-publish", "batch-get", "<batchId>"]})
```

展示：商品名、渠道、状态、Amazon ASIN（如果成功）、错误信息（如果失败）。
