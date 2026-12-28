# Item WMS 插件专题（item-wms）

通用 12 项仓储接入清单、仓库开关与连接启停边界见[仓库连接](connections-warehouse.md)。本册仅记录 `pluginCode="item-wms"`（`FULFILLMENT`）特有的授权约束、同步参数、推送/门控规则与避坑点。

## 第 1 节 接入与授权特征

- **多实例**：`multiInstance=true`。同一商户可按不同 Item WMS 客户账号安装多份实例，每实例绑定唯一 `customerCode`，数据按租户与客户隔离。
- **单段式装机（`setupUrl`）**：`oms connections install` 后实例处于 `PENDING_SETUP`，需运行 `oms connections setup-url <installationCode> --yes` 获取装机页链接，在页面中搜索并选定 Item WMS 客户账号保存。OMS 与 Item WMS 共用 IAM 租户体系，无需额外 API Key、外部 OAuth 或抽屉重授权。
- **绑定后锁定**：`customerCode` 保存后即锁定，前后端均拒绝换绑（`CUSTOMER_CHANGE_FORBIDDEN`）；切换客户必须卸载重装。
- **首轮自动拉仓**：装机保存成功后，插件自动派发首轮 `locations` 同步，并固定注册每日 1 次（86400 秒）仓库定时任务。

## 第 2 节 同步资源与专属参数

仓库插件无 `sync-options` 子命令；装机播种的 5 类 `syncResources` 默认全部关闭（`locations` 固定每日同步，不受开关控制）：

| `resourceType` | 默认状态 / 周期 | 专属参数（`fields`）与同步机制 |
|---|---|---|
| `locations` | 固定每日 1 次 | 无专属参数；全量快照（`FULL_SNAPSHOT`），CRM 移除的仓在 OMS 标为已脱离（`DETACHED`），重新出现后自动接回，支持随时 `sync-run` |
| `items` | 关 / `1800` 秒 | `onlySellableItems`（`boolean`，默认 `false`）：仅同步任一绑定仓有可售库存的商品；库存同步会补建新到货商品，库存归零时保留档案。**切换此项会自动清空水位并触发全量重扫** |
| `inventory` | 关 / `86400` 秒 | 无专属参数；开着就实时推：仓库库存一变几秒内推到 OMS，周期只管兜底的全量（按仓按创建时间窗口原子拉取并分批推送，每批 5000 行，末批核对总行数收尾）。前置：`locations` 已成功；且 `onlySellableItems=false` 时需至少完成一轮 `items` 同步，否则跳过 |
| `outbound_orders` | 关 / `900` 秒 | 无专属参数；实时通道走 Kafka 脏信号（`wms_order_status` / `wms_order_confirmation` / `wms_order`），定时轮询为兜底（逐仓水位 + 5 分钟重叠窗），支持 `sync-reset-full` |
| `inbound_receipts` | 关 / `900` 秒 | 无专属参数；实时 Kafka 脏信号（`wms_receipt_status` / `wms_receipt_confirmation`）与定时按仓水位轮询互补（同步收货快照、质量历史与收货确认）；不用 OMS 管入库可保持关闭 |

- `intervalSeconds` 接口校验区间为 `60–86400` 秒，**配置时请使用可整除小时/天的标准档**（`300` / `900` / `1800` / `3600` / `21600` / `86400`），避免换算 cron 后末尾周期不均。例外：`inventory` 只接受 `10800` / `21600` / `86400`，其他值报 `VALIDATION_ERROR`；`sync-list` 里 `inventory` 的 `paramsSchema` 带 `x-interval-options` 列出这几档。

## 第 3 节 专属规则、回写与能力边界

- **仓库覆盖口径（`itemLocationCoverage='ALL'`）**：Item WMS 商品归属客户而非单仓；新同步入库的仓库会自动并入该实例全部已有仓库商品的覆盖范围，无需重置商品同步。
- **库存过账口径（`EVENTUAL`）**：同一批货的库存数量和收发货回报谁先到都只算一次，按仓库出库单号 / 收货单号认：库存先到，回报来了不再加减；回报先到，OMS 先按回报预估，库存来了按绝对值覆盖。库存先到时，库存流水里这次变化记成库存调整、不带单号。迟到发货还会通过 `inventory.sync.trigger.v1` 触发加急全量。
- **收货确认来源（`receiptConfirmationSource='WAREHOUSE'`）**：由 Item WMS 关单或按收货任务产出收货确认，插件回报后 OMS 据此生成 EDI 944。
- **商品推送（`fulfillment.item.upsert.v1`）**：支持 OMS → WMS 新建/更新商品档案并自动回灌 OMS 仓库商品与全量单位（摘要一致则跳过，单批失败自动退回逐条写）。
  - 单位名仅允许英文字母（否则报 `ITEM_UOM_CODE_INVALID`）；与 WMS 已有商品基准单位名不一致时拒推（`ITEM_BASE_UOM_MISMATCH`）。
  - 更新不覆写 WMS 已有商品的 `name`（OMS 名称写入 `shortDescription`），也不以空值清空 WMS 现有仓储开关。
- **出库作业门控（`outboundActionPolicy`）与操作边界**：
  - **撤单（`fulfillment.outbound.cancel.v1`）**：同步撤单，仅允许 `workStatus` ∈ `{NONE, ACCEPTED, ALLOCATED, PARTIALLY_ALLOCATED, SHORT_ALLOCATED}`；进入 `PICKING` 及之后须先挂起再到 WMS 人工撤单（插件使用无用户上下文的 client token，无法在 WMS 建退货上架任务）。
  - **挂起 / 恢复**：`fulfillment.outbound.hold.v1` 覆盖 `NONE` 至 `READY_TO_SHIP` 全部作业态；恢复仅受 `ON_HOLD` 门控。
  - **出库改单**：先调用 `check-allow-update` 探窗，仓库开始拣货后返回 `OUTBOUND_UPDATE_WINDOW_CLOSED`。
  - **出库附件**：支持 `BOL`（PDF）、`PACKING_LIST`（PDF）及面单（`PDF` / `PDF_4X6` / `PDF_4X8` / `PNG` / `ZPL`，单文件 ≤ 10MB）；WMS 单进入 `CANCELLED / SHIPPED / CLOSED` 后拒挂。
- **入库、伙伴与轨迹能力**：
  - 入库支持建单、改单（`IMPORTED/OPEN` 窗口内，支持行整组替换，但 `expectedArrivalAt` 不可清空）、收货前撤单（先校验客户归属）与手动刷新。
  - 订阅 `partner.retailer.*`（自动按名称查找或新建 WMS 零售商）与 `partner.owner.*`（仅按名称预关联已有 title，找不到留待下发时按需创建）；配送服务映射取自租户 MDM 档位去重列表；供应商映射按**单个仓库**查询客户-供应商关系。
  - 运单轨迹主动查询（`logistics.tracking.request.v1`）仅在服务端开启跟踪且实例位于白名单时生效，且不支持 LTL/整车（`PARCEL_FREIGHT_NOT_SUPPORTED`）。

## 第 4 节 推荐基线与常见坑点

### 推荐配置命令

```bash
# 1. 安装并生成装机页链接（用户在页面选定 Item WMS 客户账号）
oms connections install --data '{"pluginCode":"item-wms","displayName":"Item WMS US"}' --yes
oms connections setup-url <installationCode> --yes

# 2. 装机后验通并检查仓库与同步状态
oms connections verify <installationCode>
oms connections warehouses get <installationCode>
oms connections warehouses sync-list <installationCode>

# 3. 按需开启定时同步（若只管有库存活跃 SKU，items 传 onlySellableItems=true）
oms connections warehouses sync-set <installationCode> --resource items --data '{"enabled":true,"intervalSeconds":1800,"fields":{"onlySellableItems":false}}' --yes
oms connections warehouses sync-set <installationCode> --resource inventory --data '{"enabled":true,"intervalSeconds":900}' --yes
oms connections warehouses sync-set <installationCode> --resource outbound_orders --data '{"enabled":true,"intervalSeconds":900}' --yes

# 4. 按前置顺序首轮手动拉齐（先商品再库存）
oms connections warehouses sync-run <installationCode> --resource items --yes
oms connections warehouses sync-run <installationCode> --resource inventory --yes
```

### 常见坑点

- **CRM 仓库 `account_code` 冲突导致仓未落库**：同一客户下多个 CRM facility 共用 `account_code` 时，`locations` 同步会 fail-closed 记入 `conflictCount` 而不入映射（避免同仓双倍推库存超卖）。需在 Item WMS 插件「设置与同步」页弹窗选择保留仓后再运行 `sync-run --resource locations`。
- **新客户在 WMS 无任何商品导致后续全链路受阻**：插件需通过商品查询解析并缓存 WMS 内部 `customerId`（`ORG-xxx`）；若该客户在 WMS 零商品，`inventory` / `outbound_orders` / `inbound_receipts` 同步与单据下发均会失败。需先在 WMS 建档，或先启用 `product-push-set` 由 OMS 推送商品。
- **单仓库存坏数触发 fail-closed**：某仓存在无法解析的数量（`WMS_INVALID_QUANTITY`）或探测有货但窗口拉空时，该仓会拒绝提交整仓快照（防止清零库存）并将本轮记为 `failed`，其余仓仍正常推送。排查见同步明细与插件「库存核对」页。
- **出库对账完成不等于 OMS 立刻更新**：`outbound_orders` 定时任务只将变更单写入脏单队列，实际拉取上报由后台处理器异步消化（积压可在插件「脏单队列」与「上报重试」页查看）；WMS 已归档的超龄单据不再出现在增量列表，需在出库单详情触发手动刷新收口。
- **商品维护方向二选一**：主商品在 WMS 维护时开 `items` 同步、关 `product-push`；主商品在 OMS 维护时开 `product-push-set`（写入即自动回灌 OMS 仓库商品），避免双向配置引发预期外覆盖。
