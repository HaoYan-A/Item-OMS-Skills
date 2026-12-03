# 承运商账号连接

承运商账号连接（如 Shippo、FedEx、UPS、ItemShip）把物流服务商接入 OMS，用于询价与购买面单。一条连接可能带出多家承运商、多个发货账户与多项运输服务。

## 第 1 节 四项清单与 0-1 配置顺序

```bash
oms connections carriers list
oms connections carriers get <installationCode>
```

按以下 4 步顺序完成配置：

| 顺序 | 清单项 | 说明 | 操作入口 |
|---|---|---|---|
| 1 | `AUTHORIZATION` | 装机填好服务商凭据（更换凭据须卸载重装） | `connections install` → OMS 授权页 → `connections verify` |
| 2 | `CATALOG_SYNC` | 把服务商名下的发货账户与运输服务拉进 OMS | `carriers catalog-status` / `carriers catalog-sync` |
| 3 | `DELIVERY_SERVICE_MAPPING` | 把每项运输服务归到 OMS 运输档位（或明确不归档位），把「待归」清零 | `oms mappings carriers`（见[映射中心](mappings.md)第 2 节） |
| 4 | `CONNECTION_ACTIVATION` | 打开连接启用总闸，之后才能询价与买面单 | `carriers set-active <installationCode>` |

## 第 2 节 目录同步与总闸启停

```bash
# 查看上次同步状态、账户数、服务数与失败原因
oms connections carriers catalog-status <installationCode>

# 立即同步目录（会等待服务商全部分页返回，可能需要数十秒）
oms connections carriers catalog-sync <installationCode> --preview
oms connections carriers catalog-sync <installationCode> --yes

# 启用 / 停用总闸（停用高危，须先 --preview 并确认）
oms connections carriers set-active <installationCode> --data '{"active":true}' --yes
oms connections carriers set-active <installationCode> --data '{"active":false}' --preview
```

- 同步跑完但拉到 0 个发货账户时，通常是服务商后台还未绑定承运商账号；让用户在服务商后台绑定后，再执行一次 `catalog-sync`。
- 停用连接后不再用于询价与购买面单；**已经买好的面单仍可作废，在途包裹轨迹照常更新，目录也可照常同步**。
- **高危红线**：停用连接（`set-active` 传 `active:false`）会返回 `risk: "high"`；**即使首轮要求「直接执行」，也必须先 `--preview` 并停下来等用户新一轮明确确认，绝不在同一轮直接加 `--yes`**。

## 第 3 节 后续衔接

- **服务归档位**（影响面单规则「跟随买家所选档位」）：使用 `oms mappings carriers services --installation <installationCode> --tier unclaimed` 与 `oms mappings carriers set-tier`（见[映射中心](mappings.md)第 2 节）。同一连接下所有发货账户共享服务档位归属。
- **单发货账户别名、启停或单账户服务开关**：转[承运商](party-carriers.md)（`oms carriers accounts` / `account-set-enabled` / `service-set-enabled`）。
- **买面单前检查**：确认发货仓已配置发货联系邮箱，并检查[面单规则](rules-label.md)是否选中了本连接或对应档位。
