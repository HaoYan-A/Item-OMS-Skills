# 销售订单建单、改单与生命周期

先用 `sales-orders list` 定位订单，再用 `sales-orders get <id>` 读取当前状态和版本。销售订单的详情包含订单行、地址、指令、审核和履约摘要。运单、出库执行和导入 envelope 属于关联模块。

手工建单的 `retailerId` 选填，填了须是启用中的零售商，先运行 `oms sales-orders options retailers` 按名称或编码选。不填时用 `salesChannelId` 渠道的默认零售商；渠道也不填，订单不属于任何零售商，运输方式、运费条款、装箱清单用系统默认。`oms sales-orders options channels` 给手工渠道，`oms sales-orders options items --keyword APP-USB-C` 给订单单位、币种、价格和可售量。首次预览被阻断时先修正字段，再保存准备文件。

行数量 `qty` 接受数字或十进制字符串，但范围固定为 Java Integer 的 `1..2147483647`。金额可用字符串保留十进制精度。原始 create 的平铺收货地址字段、订单 `extraAttributes` 和行 `extraAttributes` 会原样进入请求，不需要改写成另一种输入形状。

留空 `customerId` 时，服务端会按买家资料匹配已有客户，必要时自动建档。需要核实默认收货地址时，先按第 4 节快捷建客户，将返回的客户 ID 填入订单。

账期 `paymentTermId` 取自 `oms payment-terms list`。建单不传时按客户默认账期补上，客户没设就不设。订单保存账期快照，之后改账期字典或客户档案都不影响这张单。销售代表 `salesRep`（最长 128 字符）同样保存为订单快照，建单不传时按客户档案的 `salesRep` 补上。账单地址放在 `addresses` 里一条 `addressType=BILL_TO`，出库单生成时会带上它。

建单前用 `input-schema` 查看必填字段和最小示例。

```bash
oms sales-orders input-schema create --summary
oms sales-orders input-schema create --field items.qty
oms sales-orders input-schema edit --summary
oms sales-orders input-schema edit --field newLines
```

## 第 1 节 创建与预检

先预检，预检不会保存订单。

```bash
oms sales-orders create --prepare --data @order.json
oms sales-orders create --prepare --save-prepared prepared-order.json --data @order.json
oms sales-orders create --data @prepared-order.json
```

预检会按 SKU 检索当前销售渠道的商品候选，并验证已选择的 `masterVariantId`、下单单位和订单字段。一个 SKU 命中唯一候选时会写入预备数据。多个候选时必须在原输入指定正确的 `masterVariantId`。没有候选的 SKU 不会被自动建商品。

只有预检结果中无候选的新增 SKU 才能使用 `--create-sku <sku>`。每个 SKU 都要显式重复给出，`--yes` 不代表允许快建商品。`plannedQuickCreates` 和预备文件明确保存 SKU、名称、原价、币种、下单单位和对应行号。重新提交时任一身份字段变化都会被拒绝。同一个新 SKU 出现多行时，定义完全相同才合并为一次快建，名称、价格、币种或单位不同会阻断。

商品快建接口固定创建基础单位 `EA`，不配置换算，建好就是启用状态。新 SKU 的 `orderedUomCode` 只能为空或 `EA`。`BOX` 等其他单位会在无写入的预检阶段阻断。先在商品目录建品并配置单位换算，再将现有 `masterVariantId` 写入订单输入。

```bash
oms sales-orders create --data @prepared-order.json --create-sku NEW-SKU --yes
oms sales-orders create --data @prepared-order.json --create-sku NEW-SKU --submit --yes
```

创建默认落为 `DRAFT`。`--submit` 会先调用 `confirm-preview`，只有未阻断才确认。创建成功而确认响应丢失时，CLI 会回读实际状态。读到 `CONFIRMED` 就按成功收口，读不到才标记 `UNKNOWN`。

快建商品后尚未提交订单的错误会返回 `createdVariants` 和可执行的 `recoveryInput`。订单创建请求已经发出但响应丢失时还会在 `createRecoveryInput` 中返回实际提交的订单、原 `--submit` 选择和原幂等键。恢复时原样提交这份输入并显式传入其中的键。

```bash
oms sales-orders create --data @create-recovery.json --idempotency-key ORIGINAL_KEY
```

这个入口只重放原受保护的 create/confirm，不重新跑会随时间变化的候选和零售商预检。任意新键或普通订单 JSON 都不能借此绕过新 SKU 审批。同键重放拿到原订单 ID 后，即使订单已确认、`confirm-preview` 已不适用，CLI 也会读取实际 `CONFIRMED` 状态收口。

## 第 2 节 稀疏编辑

`edit` 输入是稀疏补丁。CLI 先读取详情并组装完整安全 PUT，保留没有改动的订单行、未映射历史行和行级扩展属性。删除行只能使用 `deleteLineIds`。新增行同样需要已有唯一候选，或在预检后的命令中显式给出 `--create-sku`。

```bash
oms sales-orders edit 2071234567890123456 --preview --data @patch.json
oms sales-orders edit 2071234567890123456 --data @patch.json
```

`--preview` 返回合并后的请求体、地址预检、差异和 `plannedQuickCreates`。预览新 SKU 不需要 `--create-sku`，也绝不会建商品。实际提交才要求逐个 `--create-sku` 和 `--yes`。CLI 会先在线读取目标、验证状态和版本、调用 `update-preview`，获得同意后才快建。快建后保存或二次预检失败时，错误保留 `createdVariants`、可重试的 `recoveryInput` 和回读命令。

详情的 `version` 会自动带为 `expectedVersion`，服务器在锁定订单后再比较它。客户端也可以在补丁中显式给出版本。显式版本过期或详情未返回有效版本时，CLI 会在任何快建和 PUT 前拒绝，绝不静默降级为无保护写入。

已确认订单只能改买家资料、运费、标签、备注、地址、账期、销售代表和订单行。CLI 会拒绝修改渠道、客户、币种、下单时间、订单类型和优先级。补丁不带 `paymentTermId` 时沿用原账期，账期只能换不能清空；`salesRep` 在草稿和已确认订单均可修改，省略时沿用原值，传空串 `""` 可清空。多收货地址订单不能通过 CLI 改地址或订单行，应在来源渠道修改。改备注时，CLI 会保留其他指令。

## 第 3 节 生命周期

```bash
oms sales-orders confirm 2071234567890123456
oms sales-orders confirm 2071234567890123456 --preview
oms sales-orders delete 2071234567890123456 --yes
oms sales-orders cancel 2071234567890123456 --reason 'buyer request' --yes
oms sales-orders recover 2071234567890123456 --yes
oms sales-orders cancel-retry 2071234567890123456 --yes
oms sales-orders release-overrides 2071234567890123456 --yes
```

确认会先运行确认预检。取消默认只取消 OMS。`--sync-channel` 会请求取消渠道订单，`--cancel-shipping-orders` 会取消关联运单和面单，`--keep-shipping-orders` 显式保留它们，两个运单选项不能同时给。恢复仅适用于 OMS-only 取消、所有履约单已取消且从未发货的订单。解除本地主张后，未来渠道同步可覆盖本地变更。

`recover` 先核对详情中的 `cancelScope=OMS_ONLY` 和 `recoverable=true`。条件不满足时返回当前状态及 `recoverBlockedReason`。`delete` 成功后的详情 `not found` 是预期成功。仍能读到时只报告 `PENDING_VERIFICATION`，其他回读错误单列 `readbackError`。所有写入已成功但末次 GET 失败的回执都保留资源 ID、写响应和 `nextCommand`，不能把回读失败误报成写失败。

`cancel`、`recover`、`cancel-retry`、`release-overrides` 和 `delete` 在发写请求前保存 `IN_FLIGHT` 宿主检查点。遇到网络中断或 HTTP 5xx 时，CLI 按订单 ID 回读。只有确认取消、恢复、解除覆盖或删除后的终态才返回 `observedSuccess=true`。否则保留原错误类别并返回 `actionStatus=UNKNOWN`、当前订单快照和回读证据。看到 `UNKNOWN` 必须先 `sales-orders get <id>`，不能把响应丢失当作写失败后直接重试。

## 第 4 节 订单页快捷建客户

使用 `customers quick-create` 从销售订单快捷建客户。`type` 可以是 `individual` 或 `company`（默认 `individual`），名称必填，客户电话或邮箱至少一个。还必须恰好带一条 `type=SHIPPING`、`isDefaultShipping=true` 的地址，其中收件人、地址电话、国家码和街道必填。

```bash
oms customers input-schema quick-create --summary
oms customers input-schema quick-create --field addresses
oms customers quick-create --data @customer.json
```

**客户与默认收货地址示例**

```json
{
  "name": "Alice",
  "type": "individual",
  "email": "alice@example.test",
  "addresses": [{
    "type": "SHIPPING",
    "isDefaultShipping": true,
    "recipientName": "Alice",
    "phone": "+1-555-0100",
    "countryCode": "US",
    "street1": "1 Main St"
  }]
}
```

创建后 CLI 会同时回读客户详情和地址。只有核实恰好一条匹配的默认收货地址才返回 `completionStatus=COMPLETE`。客户已建但地址缺失、错误或回读失败会返回客户 ID 和 `INCOMPLETE`/`UNKNOWN`，不能直接当作完整的销售单快建结果。
