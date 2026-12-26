# 仓库连接（外部仓储系统）

外部仓储系统（如 Item WMS、UNIS）通过连接中心接入后，详情页是一份 **12 项分 4 组清单**，存在严格前置依赖：前面的仓库与商品没拉回来之前，后面的映射与开关都无法配置。

## 第 1 节 查看完整清单与强前置依赖链

```bash
oms connections warehouses list
oms connections warehouses get <installationCode>
```

`get <installationCode>` 自动合并 OMS 侧清单、名下仓库列表、实时插件同步态与商品映射扫描结果，并在结果中标出被前置阻断的 `waitingFor` 字段（插件暂不可达时 `degraded=true`，仅 4 项插件同步标 `failed`，不影响本地 `PRODUCT_MAPPING`）：

| 顺序 | 分组 | 清单项 | 前置依赖 | 配置入口 |
|---|---|---|---|---|
| 1 | 连接建立 | `AUTHORIZATION`（接入与绑定） | — | 装机页选定客户主体（**事后不可改，换主体须卸载重装**） |
| 2 | 同步任务 | `LOCATION_SYNC`（仓库同步） | `AUTHORIZATION` | `warehouses sync-run/sync-set --resource locations` |
| 3 | 同步任务 | `PRODUCT_SYNC`（商品同步） | `LOCATION_SYNC` | `warehouses sync-* --resource items` |
| 4 | 同步任务 | `PRODUCT_PUSH`（商品推送，可选） | `LOCATION_SYNC` | `warehouses product-push-*`（不支持的插件标 `NOT_APPLICABLE`） |
| 5 | 同步任务 | `INVENTORY_SYNC`（库存同步） | `PRODUCT_SYNC`（有仓商品即可） | `warehouses sync-* --resource inventory` |
| 6 | 同步任务 | `OUTBOUND_ORDER_SYNC`（出库单同步） | `LOCATION_SYNC` | `warehouses sync-* --resource outbound_orders` |
| 7 | 同步任务 | `INBOUND_RECEIPT_SYNC`（入库单同步，可选） | `LOCATION_SYNC` | `warehouses sync-* --resource <资源码>`（先查 `sync-list` 确认是 `inbound_receipts` 还是 `inbound_orders`） |
| 8 | 履约配置 | `PRODUCT_MAPPING`（商品映射与单位换算） | `LOCATION_SYNC` | `oms mappings products` / `oms product-pairings` |
| 9 | 履约配置 | `DELIVERY_SERVICE_MAPPING`（配送下发值） | `LOCATION_SYNC` | `oms mappings delivery` |
| 10 | 履约配置 | `SUPPLIER_MAPPING`（供应商映射，有供应商时） | `LOCATION_SYNC` | `oms mappings suppliers` |
| 11 | 履约配置 | `LOCATION_SWITCHES`（仓库开关） | `LOCATION_SYNC` | `warehouses switches-set <locationId>` |
| 12 | 开闸 | `CONNECTION_ACTIVATION`（连接启用） | 以上就绪 | `warehouses set-active <installationCode>` |

零售商与货主不在连接中心配映射（下发按同名自动对应），需要手工覆写时分别使用 `oms retailers warehouse-mappings` 和 `oms owners warehouse-mappings`。

## 第 2 节 同步任务配置与触发

```bash
# 先查资源名、当前开关周期与专属 paramsSchema（切勿猜入库资源码）
oms connections warehouses sync-list <installationCode>

# 仓库同步（无定时周期下拉，按需改参数或立即同步）
oms connections warehouses sync-run <installationCode> --resource locations --yes

# 开启商品/库存/出库单/入库单定时同步（含专属参数示例）
oms connections warehouses sync-set <installationCode> --resource items --data '{"enabled":true,"intervalSeconds":3600,"fields":{"onlySellableItems":true}}' --preview
oms connections warehouses sync-set <installationCode> --resource items --data '{"enabled":true,"intervalSeconds":3600,"fields":{"onlySellableItems":true}}' --yes

# 立即同步 / 运行记录 / 逐条明细 / 重置全量（高危）
oms connections warehouses sync-run <installationCode> --resource inventory --yes
oms connections warehouses sync-runs <installationCode> --resource inventory --limit 10
oms connections warehouses sync-run-items <installationCode> <runId> --resource inventory --limit 50
oms connections warehouses sync-reset-full <installationCode> --resource items --preview
```

## 第 3 节 商品推送（OMS → 仓库系统，可选）

商品本来就在外部 WMS 维护时**不要开启**。仅当由 OMS 统一维护主商品并向 WMS 建档时启用：

```bash
oms connections warehouses product-push-get <installationCode>
oms connections warehouses product-push-set <installationCode> --data '{"enabled":true}' --preview
oms connections warehouses product-push-set <installationCode> --data '{"enabled":true}' --yes

# 全量推送前必看预览（总量 / 已有 / 新建）
oms connections warehouses product-push-preview <installationCode>
oms connections warehouses product-push-all <installationCode> --preview
oms connections warehouses product-push-all <installationCode> --yes

# 查失败记录、全部重推失败、单变体强制重推，或按主商品查看各仓库推送态
oms connections warehouses product-push-records <installationCode> --status FAILED --size 20
oms connections warehouses product-push-retry-failed <installationCode> --yes
oms connections warehouses product-push-variant <installationCode> <variantId> --yes
oms connections warehouses product-push-by-product <productId>
```

只推启用的单品、规格与实物组套。商品停用或归档后不再推送，也不通知仓库，仓库里的商品保持原样；重新启用后自动重新推送。

## 第 4 节 仓库开关（OMS 本地能力控制）

从 `warehouses get <installationCode>` 的 `locations` 数组中获取每个仓库的 `locationId` 与当前开关，逐仓按需调整（只影响 OMS 如何使用该仓，不改外部 WMS）：

```bash
oms connections warehouses switches-set <locationId> --data '{"fulfillableEnabled":true,"sellableEnabled":true,"receivableEnabled":true,"inventoryTracked":true}' --preview
oms connections warehouses switches-set <locationId> --data '{"fulfillableEnabled":true,"sellableEnabled":true,"receivableEnabled":true,"inventoryTracked":true}' --yes
```

- 计入连接就绪环的只有 `fulfillableEnabled`（关掉后订单派不进来、建不出出库单）。
- 6 个可选开关字段：`enabled`（整仓总闸）、`fulfillableEnabled`（可履约）、`sellableEnabled`（库存计入对外可售）、`receivableEnabled`（可收货）、`returnableEnabled`（可收退货）、`inventoryTracked`（追踪库存）。未传字段保持原值。
- 仓库的 OMS 本地分仓路由属性（优先级、覆盖区域、危品资质、时区、截单时间、打单邮箱）以及单仓刷新元数据，请使用 `oms locations routing-set <locationId>` 与 `oms locations refresh <locationId>`（见[仓库与地点管理](locations.md)）。

## 第 5 节 连接启用总闸与停用影响

```bash
oms connections warehouses set-active <installationCode> --data '{"active":true}' --yes
oms connections warehouses set-active <installationCode> --data '{"active":false}' --preview
```

停用前必须向用户说清影响边界：
- **会拦住**：新出库单/入库单下发（落成仓库拒单）、出入库单改单、追加出库附件（BOL/装箱单/面单）、仓库入库回执消化（先暂存，重开自动补消化）、定时同步任务。
- **不拦住**：已在途单据的撤单/挂起/恢复/回查、作废附件撤回、仓库状态回报接收、手动 `sync-run`、以及已开启的商品推送（由 `product-push-set` 独立控制）。
- **高危红线**：停用仓库连接（`set-active` 传 `active:false`）、重置全量同步（`sync-reset-full`）、切换商品推送或触发全量推送（`product-push-set` / `product-push-all`）均会返回 `risk: "high"`；**即使首轮要求「直接执行」，也必须先 `--preview` 并停下来等用户新一轮明确确认，绝不在同一轮直接加 `--yes`**。
- 启用连接后，订单能否自动分到此仓还依赖[自动分仓规则](rules-dispatch.md)；若订单因缺单位换算挂起，转[商品映射与配对](catalog-mappings-pairings.md)补齐 UOM。
