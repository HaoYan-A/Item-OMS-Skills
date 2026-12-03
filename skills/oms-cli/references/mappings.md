# 映射中心与连接中心

用户问“哪些映射要处理”时先读 `oms mappings overview`。返回五类映射各自的状态、指标和待处理类别数。商品配对、平台字典待审、配送原文未认领会触发总览的待处理标记。供应商映射是选填项，零售商 SKU 显示已维护条数。

| 用户的问题 | 正式入口 | 操作指南 |
|---|---|---|
| 哪个渠道或仓库缺商品配对、哪个单位没换算 | `mappings overview --domain product`、`product-pairings` | [已知 OMS 规格的映射和单位](catalog-mappings-pairings.md) |
| 连接收到一个新货号，要认领、批量匹配或先建商品再绑定 | `mappings products` | [从渠道或仓库货号处理](mapping-products.md) |
| 平台的品牌、类目、属性、属性值、变体轴要怎样翻译 | `catalog-mappings sources`、`catalog-mappings` | [平台字段与候选](catalog-mappings-pairings.md) |
| 某种配送原文对应哪个档位，某仓应下发什么代码，没配时怎么办 | `mappings delivery` | [配送和供应商矩阵](mapping-matrices.md) |
| 某个供应商在一个仓库对应哪个组织号 | `mappings suppliers` | [供应商矩阵](mapping-matrices.md) |
| 某个货主在一个仓库对应哪个 title，要手工覆盖自动对应 | `owners warehouse-mappings` | [货主的仓库映射](party-owners.md) |
| 零售商的 SKU 属于哪个规格、要导入对照表或覆盖某仓零售商编号 | `retailers sku-mappings`、`retailers warehouse-mappings` | [零售商的 SKU 和仓库映射](party-retailers.md) |
| 运输服务跟随插件建议、指定档位或明确不归档 | `mappings carriers` | 本页第 2 节 |

## 第 1 节 查到具体对象

```bash
oms mappings overview
oms mappings overview --domain product --section bars --size 10
oms mappings overview --domain delivery --section samples --size 10
oms mappings overview --domain retailer-sku --section bars --fields label,configured
```

`--domain` 支持 `product`、`dictionary`、`delivery`、`suppliers`、`retailer-sku`。默认只看汇总，需要具体渠道、仓库或零售商时读取 `bars`，需要原文例子时读取 `samples`。商品重复缺项按变体去重，配送原文按出现次数统计，零售商 SKU 按映射条数统计。跨单据的历史统计可用 `oms-sql` 的映射表说明。

手工配对已有商品之前，先查映射两端和绑定 ID。建档时先向用户展示只读预览中的商品来源、将新建和将绑定的对象，以及跳过或有冲突的行。取得明确确认后提交原选择，提交时若对象已变动要重新预览。异步任务收到任务 ID 后继续读取任务和逐项结果，再按 SKU 回查真实绑定。

## 第 2 节 承运连接的运输服务

先取安装编码，再按连接列出服务。`--keyword` 按服务或承运商的编码和名称筛选，`--carrier` 限一家承运商。`--tier unclaimed` 表示插件没有建议且商户也未指定，`--tier none` 表示商户已明确选择不归档，传档位 ID 则看该档位下的服务。

```bash
oms mappings carriers connections
oms mappings carriers services --installation <安装编码> --tier unclaimed --size 10
oms carriers delivery-service-options
oms mappings carriers input-schema set-tier
oms mappings carriers set-tier <运输服务ID> --installation <安装编码> --data '{"source":"MERCHANT","deliveryServiceId":"<档位ID>"}' --preview
oms mappings carriers set-tier <运输服务ID> --installation <安装编码> --data '{"source":"MERCHANT","deliveryServiceId":"<档位ID>"}' --yes
```

把占位符替换为查询得到的值。跟随插件发送 `{"source":"PLUGIN"}`，明确不归档发送 `{"source":"MERCHANT","deliveryServiceId":null}`。保存后读返回的 `service.mappingSource` 和 `service.deliveryServiceId`。这条归属在同一连接的发货账户间共享。用户问的是某个账户的服务开关时，使用[承运商账户与服务](party-carriers.md)。
