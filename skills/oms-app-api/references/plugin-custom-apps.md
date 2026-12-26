# 自建应用、Webhook 与 MCP 日志

> 涵盖：商户级与租户级自建应用、静态 API Key、Webhook 目标管理与投递监控、MCP 调用日志。共 **54** 个端点、**41** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **Agent MCP Log 商户视角**（3）
  - `GET /app-api/agent/mcp-logs` — 分页查当前商户的全部 MCP 调用日志
  - `GET /app-api/agent/mcp-logs/{id}` — 查当前商户某条 MCP 日志详情（含 payload）
  - `GET /app-api/agent/mcp-logs/summary` — 日志中心汇总：时间窗内的调用量、出错数与最近记录
- **Custom App 商户自建应用**（13）
  - `GET /app-api/custom-apps` — 列出当前商户的全部自建应用
  - `POST /app-api/custom-apps` — 创建自建应用（响应含一次性明文凭证）
  - `GET /app-api/custom-apps/{appCode}` — 查看自建应用详情
  - `PATCH /app-api/custom-apps/{appCode}` — 更新自建应用（名称/回调地址/权限/订阅，null 字段不动）
  - `DELETE /app-api/custom-apps/{appCode}` — 删除自建应用（吊销凭证，在途令牌立即失效，不可恢复）
  - `POST /app-api/custom-apps/{appCode}/disable` — 暂停自建应用（断令牌与 webhook，可恢复）
  - `POST /app-api/custom-apps/{appCode}/enable` — 启用（恢复）自建应用
  - `PUT /app-api/custom-apps/{appCode}/plugin-connections` — 按完整清单替换自建应用的插件连接授权，返回替换后的已授权连接
  - `POST /app-api/custom-apps/{appCode}/plugin-connections/{connectionCode}/request` — 以自建应用的授权试调插件连接背后的上游接口（与应用共用限额）
  - `POST /app-api/custom-apps/{appCode}/secret` — 轮换客户端密钥（响应含一次性新明文）
  - `DELETE /app-api/custom-apps/{appCode}/webhook-url` — 清除 webhook 回调地址（此后事件不再产生推送）
  - `GET /app-api/custom-apps/catalog` — 创建/编辑界面的权限与事件勾选字典（平台权威中英描述）
  - `GET /app-api/custom-apps/plugin-connection-options` — 列出可授权给自建应用的插件连接（当前商户已安装、插件支持上游接口转发）
- **Custom App API Key 自建应用静态密钥**（3）
  - `GET /app-api/custom-apps/{appCode}/api-keys` — 列出应用的全部 API 密钥（含已吊销，不含明文）
  - `POST /app-api/custom-apps/{appCode}/api-keys` — 生成 API 密钥（响应含一次性明文，之后无法再次获取）
  - `DELETE /app-api/custom-apps/{appCode}/api-keys/{keyId}` — 吊销 API 密钥（状态置为已吊销，行保留，不可恢复；重复吊销幂等）
- **Custom App Webhook 目标（商户自建应用）**（4）
  - `GET /app-api/custom-apps/{appCode}/webhook-targets` — 查询自建应用的 Webhook 目标列表
  - `POST /app-api/custom-apps/{appCode}/webhook-targets` — 新增自建应用的 Webhook 目标
  - `PUT /app-api/custom-apps/{appCode}/webhook-targets/{targetId}` — 更新自建应用的 Webhook 目标
  - `DELETE /app-api/custom-apps/{appCode}/webhook-targets/{targetId}` — 删除自建应用的 Webhook 目标
- **Plugin MCP Log 商户视角**（2）
  - `GET /app-api/plugins/installations/{code}/mcp-logs` — 分页查本 installation 的 MCP 调用日志（当前商户）
  - `GET /app-api/plugins/installations/{code}/mcp-logs/{id}` — 查本 installation 的某条 MCP 日志详情（含 payload）
- **Tenant Custom App 租户级自建应用**（15）
  - `GET /app-api/tenant-custom-apps` — 列出当前租户的全部租户级自建应用
  - `POST /app-api/tenant-custom-apps` — 创建租户级自建应用（响应含一次性明文凭证）
  - `GET /app-api/tenant-custom-apps/{appCode}` — 查看租户级自建应用详情（含各商户授权情况）
  - `PATCH /app-api/tenant-custom-apps/{appCode}` — 更新租户级自建应用（名称/回调地址/权限/订阅，null 字段不动）
  - `DELETE /app-api/tenant-custom-apps/{appCode}` — 删除租户级自建应用（吊销凭证，卸载各商户安装实例，不可恢复）
  - `GET /app-api/tenant-custom-apps/{appCode}/api-keys` — 列出应用的全部 API 密钥（含已吊销，不含明文）
  - `POST /app-api/tenant-custom-apps/{appCode}/api-keys` — 生成 API 密钥（响应含一次性明文，之后无法再次获取）
  - `DELETE /app-api/tenant-custom-apps/{appCode}/api-keys/{keyId}` — 吊销 API 密钥（状态置为已吊销，行保留，不可恢复；重复吊销幂等）
  - `POST /app-api/tenant-custom-apps/{appCode}/disable` — 暂停租户级自建应用（断令牌与 webhook，可恢复）
  - `POST /app-api/tenant-custom-apps/{appCode}/enable` — 启用（恢复）租户级自建应用
  - `PUT /app-api/tenant-custom-apps/{appCode}/merchants` — 改写授权范围（全部商户或勾选商户，整体替换）
  - `POST /app-api/tenant-custom-apps/{appCode}/secret` — 轮换客户端密钥（响应含一次性新明文）
  - `DELETE /app-api/tenant-custom-apps/{appCode}/webhook-url` — 清除 webhook 回调地址（所有商户此后都不再产生推送）
  - `GET /app-api/tenant-custom-apps/catalog` — 租户应用的权限与事件勾选字典
  - `GET /app-api/tenant-custom-apps/merchant-options` — 授权范围的候选商户（当前租户下全部商户）
- **Tenant Custom App Webhook 目标（租户自建应用）**（4）
  - `GET /app-api/tenant-custom-apps/{appCode}/webhook-targets` — 查询租户自建应用的 Webhook 目标列表
  - `POST /app-api/tenant-custom-apps/{appCode}/webhook-targets` — 新增租户自建应用的 Webhook 目标
  - `PUT /app-api/tenant-custom-apps/{appCode}/webhook-targets/{targetId}` — 更新租户自建应用的 Webhook 目标
  - `DELETE /app-api/tenant-custom-apps/{appCode}/webhook-targets/{targetId}` — 删除租户自建应用的 Webhook 目标
- **Webhook Delivery 投递监控**（5）
  - `GET /app-api/plugins/installations/{installationId}/webhook-deliveries` — 列出最近的 webhook 派发记录
  - `GET /app-api/plugins/installations/{installationId}/webhook-deliveries/{deliveryId}/logs` — 查看某派发记录的全部重试日志
  - `POST /app-api/plugins/installations/{installationId}/webhook-deliveries/{deliveryId}/replay` — 把死信记录推回 PENDING 让 poller 重投
  - `GET /app-api/plugins/installations/{installationId}/webhook-deliveries/dead` — 列出死信派发记录（status=DEAD）
  - `GET /app-api/plugins/installations/{installationId}/webhook-deliveries/summary` — 投递健康度摘要（过去 24h）
- **Webhook Delivery Merchant webhook 投递（商户端聚合）**（5）
  - `GET /app-api/webhook-deliveries` — 分页查询 webhook 投递记录（当前商户全部安装实例）
  - `GET /app-api/webhook-deliveries/{id}` — 查询 webhook 投递详情（含 payload 与各次投递日志）
  - `GET /app-api/webhook-deliveries/{id}/exchanges/{deliveryIdUuid}` — 查询某次投递的网络记录（实际发出的请求与对方原样回的响应）
  - `GET /app-api/webhook-deliveries/event-types` — 列出全部 webhook 事件类型，供筛选下拉
  - `GET /app-api/webhook-deliveries/summary` — 日志中心汇总：时间窗内的推送量、结局构成与最近记录

## 接口详情

### Agent MCP Log 商户视角

#### `GET /app-api/agent/mcp-logs` — 分页查当前商户的全部 MCP 调用日志
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`): 长度: [0, 256]；关键字模糊匹配：path / 请求体 / 响应体 / 异常消息 任一命中
  - `errorOnly` (`boolean`): 只看出错的调用：4xx、5xx 与连不上（没有状态码但记了异常类）。 日志中心汇总卡的「只看错误」链接落到这个参数上。
  - `requestId` (`string`): 长度: [0, 64]；请求 ID 精确匹配（kit 生成的 UUID），跨链路排障
  - `minLatencyMs` (`int32`): 范围: >= 0；慢调用阈值（毫秒）：仅命中 latency_ms ≥ minLatencyMs 的记录
  - `createTimeFrom` (`string (date-time)`): 创建时间起（含），带时区 ISO-8601；由服务按服务器时区转 LocalDateTime
  - `createTimeTo` (`string (date-time)`): 创建时间止（含），同上
- **Response** (`RespData.data`): `RespPage<PluginLogResponse>`

#### `GET /app-api/agent/mcp-logs/{id}` — 查当前商户某条 MCP 日志详情（含 payload）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `PluginLogDetailResponse`

#### `GET /app-api/agent/mcp-logs/summary` — 日志中心汇总：时间窗内的调用量、出错数与最近记录
- **Query 参数**: `window` (`string`, 默认: `"7d"`)；`tz` (`string`)
- **Response** (`RespData.data`): `LogSummary`（见 `common-schemas.md`）

### Custom App 商户自建应用

#### `GET /app-api/custom-apps` — 列出当前商户的全部自建应用
- **Response** (`RespData.data`): `CustomAppListItemResponse[]`

#### `POST /app-api/custom-apps` — 创建自建应用（响应含一次性明文凭证）
- **Body** (`application/json`, 必填): `CustomAppCreateRequest`
- **Response** (`RespData.data`): `CustomAppCreatedResponse`

#### `GET /app-api/custom-apps/{appCode}` — 查看自建应用详情
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `CustomAppResponse`

#### `PATCH /app-api/custom-apps/{appCode}` — 更新自建应用（名称/回调地址/权限/订阅，null 字段不动）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Body** (`application/json`, 必填): `CustomAppUpdateRequest`
- **Response** (`RespData.data`): `CustomAppResponse`

#### `DELETE /app-api/custom-apps/{appCode}` — 删除自建应用（吊销凭证，在途令牌立即失效，不可恢复）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/custom-apps/{appCode}/disable` — 暂停自建应用（断令牌与 webhook，可恢复）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `CustomAppResponse`

#### `POST /app-api/custom-apps/{appCode}/enable` — 启用（恢复）自建应用
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `CustomAppResponse`

#### `PUT /app-api/custom-apps/{appCode}/plugin-connections` — 按完整清单替换自建应用的插件连接授权，返回替换后的已授权连接
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Body** (`application/json`, 必填): `CustomAppPluginConnectionsUpdateRequest`
- **Response** (`RespData.data`): `CustomAppPluginConnectionResponse[]`

#### `POST /app-api/custom-apps/{appCode}/plugin-connections/{connectionCode}/request` — 以自建应用的授权试调插件连接背后的上游接口（与应用共用限额）
> AI 写代码时以这个应用的授权试调插件连接背后的上游接口。请求、响应、状态码与应用自己调用的开放接口相同， 限额共用；应用暂停期间同样拒绝。请求体可能含整份文件，访问日志排除了这个路径。
- **请求说明**: 上游插件返回的 4xx/5xx 会以 HTTP 200 + `success: true` 透传在 `data.status` 中；代理自身拒绝/限流/超时则返回真实 `HTTP 400 / 403 / 429（带 Retry-After）/ 502 / 504` + `RespData`
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)；`connectionCode*` (`string`, 格式: `^inst_[a-z][a-z0-9-]{1,31}_[a-z0-9]{8}$`)
- **Body** (`application/json`, 必填): `PluginProxyRequest`
- **Response** (`RespData.data`): `PluginProxyResponse`

#### `POST /app-api/custom-apps/{appCode}/secret` — 轮换客户端密钥（响应含一次性新明文）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `CustomAppSecretResponse`

#### `DELETE /app-api/custom-apps/{appCode}/webhook-url` — 清除 webhook 回调地址（此后事件不再产生推送）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `CustomAppResponse`

#### `GET /app-api/custom-apps/catalog` — 创建/编辑界面的权限与事件勾选字典（平台权威中英描述）
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `CustomAppCatalogResponse`

#### `GET /app-api/custom-apps/plugin-connection-options` — 列出可授权给自建应用的插件连接（当前商户已安装、插件支持上游接口转发）
- **Response** (`RespData.data`): `CustomAppPluginConnectionResponse[]`

### Custom App API Key 自建应用静态密钥

#### `GET /app-api/custom-apps/{appCode}/api-keys` — 列出应用的全部 API 密钥（含已吊销，不含明文）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `PluginApiKeyResponse[]`

#### `POST /app-api/custom-apps/{appCode}/api-keys` — 生成 API 密钥（响应含一次性明文，之后无法再次获取）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Body** (`application/json`, 必填): `PluginApiKeyCreateRequest`
- **Response** (`RespData.data`): `PluginApiKeyCreatedResponse`

#### `DELETE /app-api/custom-apps/{appCode}/api-keys/{keyId}` — 吊销 API 密钥（状态置为已吊销，行保留，不可恢复；重复吊销幂等）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)；`keyId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

### Custom App Webhook 目标（商户自建应用）

#### `GET /app-api/custom-apps/{appCode}/webhook-targets` — 查询自建应用的 Webhook 目标列表
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `CustomAppWebhookTargetResponse[]`

#### `POST /app-api/custom-apps/{appCode}/webhook-targets` — 新增自建应用的 Webhook 目标
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Body** (`application/json`, 必填): `CustomAppWebhookTargetRequest`
- **Response** (`RespData.data`): `CustomAppWebhookTargetResponse`

#### `PUT /app-api/custom-apps/{appCode}/webhook-targets/{targetId}` — 更新自建应用的 Webhook 目标
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)；`targetId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CustomAppWebhookTargetRequest`
- **Response** (`RespData.data`): `CustomAppWebhookTargetResponse`

#### `DELETE /app-api/custom-apps/{appCode}/webhook-targets/{targetId}` — 删除自建应用的 Webhook 目标
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)；`targetId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

### Plugin MCP Log 商户视角

#### `GET /app-api/plugins/installations/{code}/mcp-logs` — 分页查本 installation 的 MCP 调用日志（当前商户）
- **Path 参数**: `code*` (`string`, 格式: `^inst_[a-z][a-z0-9-]{1,31}_[a-z0-9]{8}$`)
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `keyword` (`string`): 长度: [0, 256]；关键字模糊匹配：path / 请求体 / 响应体 / 异常消息 任一命中
  - `errorOnly` (`boolean`): 只看出错的调用：4xx、5xx 与连不上（没有状态码但记了异常类）。 日志中心汇总卡的「只看错误」链接落到这个参数上。
  - `requestId` (`string`): 长度: [0, 64]；请求 ID 精确匹配（kit 生成的 UUID），跨链路排障
  - `minLatencyMs` (`int32`): 范围: >= 0；慢调用阈值（毫秒）：仅命中 latency_ms ≥ minLatencyMs 的记录
  - `createTimeFrom` (`string (date-time)`): 创建时间起（含），带时区 ISO-8601；由服务按服务器时区转 LocalDateTime
  - `createTimeTo` (`string (date-time)`): 创建时间止（含），同上
- **Response** (`RespData.data`): `RespPage<PluginLogResponse>`

#### `GET /app-api/plugins/installations/{code}/mcp-logs/{id}` — 查本 installation 的某条 MCP 日志详情（含 payload）
- **Path 参数**: `code*` (`string`, 格式: `^inst_[a-z][a-z0-9-]{1,31}_[a-z0-9]{8}$`)；`id*` (`string (int64)`)
- **Response** (`RespData.data`): `PluginLogDetailResponse`

### Tenant Custom App 租户级自建应用

#### `GET /app-api/tenant-custom-apps` — 列出当前租户的全部租户级自建应用
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Response** (`RespData.data`): `TenantCustomAppListItemResponse[]`

#### `POST /app-api/tenant-custom-apps` — 创建租户级自建应用（响应含一次性明文凭证）
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Body** (`application/json`, 必填): `TenantCustomAppCreateRequest`
- **Response** (`RespData.data`): `CustomAppCreatedResponse`

#### `GET /app-api/tenant-custom-apps/{appCode}` — 查看租户级自建应用详情（含各商户授权情况）
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `TenantCustomAppResponse`

#### `PATCH /app-api/tenant-custom-apps/{appCode}` — 更新租户级自建应用（名称/回调地址/权限/订阅，null 字段不动）
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Body** (`application/json`, 必填): `CustomAppUpdateRequest`
- **Response** (`RespData.data`): `TenantCustomAppResponse`

#### `DELETE /app-api/tenant-custom-apps/{appCode}` — 删除租户级自建应用（吊销凭证，卸载各商户安装实例，不可恢复）
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/tenant-custom-apps/{appCode}/api-keys` — 列出应用的全部 API 密钥（含已吊销，不含明文）
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `PluginApiKeyResponse[]`

#### `POST /app-api/tenant-custom-apps/{appCode}/api-keys` — 生成 API 密钥（响应含一次性明文，之后无法再次获取）
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Body** (`application/json`, 必填): `PluginApiKeyCreateRequest`
- **Response** (`RespData.data`): `PluginApiKeyCreatedResponse`

#### `DELETE /app-api/tenant-custom-apps/{appCode}/api-keys/{keyId}` — 吊销 API 密钥（状态置为已吊销，行保留，不可恢复；重复吊销幂等）
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)；`keyId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/tenant-custom-apps/{appCode}/disable` — 暂停租户级自建应用（断令牌与 webhook，可恢复）
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `TenantCustomAppResponse`

#### `POST /app-api/tenant-custom-apps/{appCode}/enable` — 启用（恢复）租户级自建应用
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `TenantCustomAppResponse`

#### `PUT /app-api/tenant-custom-apps/{appCode}/merchants` — 改写授权范围（全部商户或勾选商户，整体替换）
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Body** (`application/json`, 必填): `TenantCustomAppMerchantsRequest`
- **Response** (`RespData.data`): `TenantCustomAppResponse`

#### `POST /app-api/tenant-custom-apps/{appCode}/secret` — 轮换客户端密钥（响应含一次性新明文）
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `CustomAppSecretResponse`

#### `DELETE /app-api/tenant-custom-apps/{appCode}/webhook-url` — 清除 webhook 回调地址（所有商户此后都不再产生推送）
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `TenantCustomAppResponse`

#### `GET /app-api/tenant-custom-apps/catalog` — 租户应用的权限与事件勾选字典
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Response** (`RespData.data`): `CustomAppCatalogResponse`

#### `GET /app-api/tenant-custom-apps/merchant-options` — 授权范围的候选商户（当前租户下全部商户）
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Response** (`RespData.data`): `TenantCustomAppResponse.MerchantAuthorization[]`

### Tenant Custom App Webhook 目标（租户自建应用）

#### `GET /app-api/tenant-custom-apps/{appCode}/webhook-targets` — 查询租户自建应用的 Webhook 目标列表
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Response** (`RespData.data`): `CustomAppWebhookTargetResponse[]`

#### `POST /app-api/tenant-custom-apps/{appCode}/webhook-targets` — 新增租户自建应用的 Webhook 目标
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)
- **Body** (`application/json`, 必填): `CustomAppWebhookTargetRequest`
- **Response** (`RespData.data`): `CustomAppWebhookTargetResponse`

#### `PUT /app-api/tenant-custom-apps/{appCode}/webhook-targets/{targetId}` — 更新租户自建应用的 Webhook 目标
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)；`targetId*` (`string (int64)`)
- **Body** (`application/json`, 必填): `CustomAppWebhookTargetRequest`
- **Response** (`RespData.data`): `CustomAppWebhookTargetResponse`

#### `DELETE /app-api/tenant-custom-apps/{appCode}/webhook-targets/{targetId}` — 删除租户自建应用的 Webhook 目标
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `appCode*` (`string`, 格式: `^capp-[a-z0-9]{8}$`)；`targetId*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

### Webhook Delivery 投递监控

#### `GET /app-api/plugins/installations/{installationId}/webhook-deliveries` — 列出最近的 webhook 派发记录
- **Path 参数**: `installationId*` (`string (int64)`)
- **Query 参数**: `limit` (`int32`, 默认: `100`)
- **Response** (`RespData.data`): `WebhookDeliveryAppResponse[]`

#### `GET /app-api/plugins/installations/{installationId}/webhook-deliveries/{deliveryId}/logs` — 查看某派发记录的全部重试日志
- **Path 参数**: `installationId*` (`string (int64)`)；`deliveryId*` (`string (int64)`)
- **Response** (`RespData.data`): `WebhookDeliveryLogAppResponse[]`

#### `POST /app-api/plugins/installations/{installationId}/webhook-deliveries/{deliveryId}/replay` — 把死信记录推回 PENDING 让 poller 重投
- **Path 参数**: `installationId*` (`string (int64)`)；`deliveryId*` (`string (int64)`)
- **Response** (`RespData.data`): `null`（无业务载荷）

#### `GET /app-api/plugins/installations/{installationId}/webhook-deliveries/dead` — 列出死信派发记录（status=DEAD）
- **Path 参数**: `installationId*` (`string (int64)`)
- **Response** (`RespData.data`): `WebhookDeliveryAppResponse[]`

#### `GET /app-api/plugins/installations/{installationId}/webhook-deliveries/summary` — 投递健康度摘要（过去 24h）
- **Path 参数**: `installationId*` (`string (int64)`)
- **Response** (`RespData.data`): `WebhookSummaryResponse`

### Webhook Delivery Merchant webhook 投递（商户端聚合）

#### `GET /app-api/webhook-deliveries` — 分页查询 webhook 投递记录（当前商户全部安装实例）
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `status` (`string`): 格式: `^(PENDING|DELIVERED|DEAD|CANCELLED)$`；投递状态精确匹配：PENDING / DELIVERED / DEAD。failedOnly=true 时本字段被忽略
  - `eventType` (`string`): 长度: [0, 128]；事件类型精确匹配，如 fulfillment.outbound.failed.v1
  - `installationCode` (`string`): 长度: [0, 64]；安装实例编码精确匹配（application 层反查成 installationId 再过滤）
  - `eventId` (`string`): 长度: [0, 64]；事件 ID 精确匹配，定位某张单据的推送结果
  - `failedOnly` (`boolean`): 只看失败：DEAD 或已尝试过仍 PENDING；为 true 时忽略 status
  - `occurredFrom` (`string (date-time)`): 事件发生时间起（含）。 接受任意带时区的 ISO-8601 串，由 ApplicationService 按服务器时区转为 LocalDateTime 进 SQL。
  - `occurredTo` (`string (date-time)`): 事件发生时间止（含）。同上。
  - `webhookTargetId` (`string (int64)`): 接收配置编号精确匹配，已删除配置也可检索。
  - `endpointUrl` (`string`): 长度: [0, 512]；最近实际发送地址包含此文本。
- **Response** (`RespData.data`): `RespPage<WebhookDeliveryMerchantResponse>`

#### `GET /app-api/webhook-deliveries/{id}` — 查询 webhook 投递详情（含 payload 与各次投递日志）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `WebhookDeliveryMerchantDetailResponse`

#### `GET /app-api/webhook-deliveries/{id}/exchanges/{deliveryIdUuid}` — 查询某次投递的网络记录（实际发出的请求与对方原样回的响应）
- **Path 参数**: `id*` (`string (int64)`)；`deliveryIdUuid*` (`string`)
- **Response** (`RespData.data`): `WebhookDeliveryExchangeAppResponse`

#### `GET /app-api/webhook-deliveries/event-types` — 列出全部 webhook 事件类型，供筛选下拉
- **Response** (`RespData.data`): `string[]`

#### `GET /app-api/webhook-deliveries/summary` — 日志中心汇总：时间窗内的推送量、结局构成与最近记录
- **Query 参数**: `window` (`string`, 默认: `"7d"`)；`tz` (`string`)
- **Response** (`RespData.data`): `LogSummary`（见 `common-schemas.md`）

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `CustomAppCatalogResponse`
自建应用创建/编辑界面的勾选字典：平台已注册的进站权限全集 + webhook 事件全集， 描述均为平台权威中英文案（不由前端硬编码）。
- `scopes` (`RequiredScopeView[]`): 进站权限范围全集（来自运行时注册中心，新增进站接口自动出现在这里）
- `events` (`CustomAppCatalogResponse.WebhookEventItem[]`): webhook 事件全集

#### `CustomAppCatalogResponse.WebhookEventItem`
webhook 事件展示项。
- `code` (`string`): 事件码，例：sales.order.created.v1
- `description` (`map<string, string>`): 平台权威中英描述

#### `CustomAppCreatedResponse`
自建应用创建成功响应，携带一次性明文凭证。 `clientSecret` 明文只在本次响应回传一次，库内只存散列，之后不可再取； 前端必须以一次性弹窗展示并要求用户确认已保存。
- `appCode` (`string`): 自建应用编码
- `appName` (`string`): 应用名称
- `installationCode` (`string`): 安装实例编码；租户级应用每个商户各有一个，此处为 null
- `omsBaseUrl` (`string`): OMS 协议基地址，用它拼 /open-api/** 请求
- `clientId` (`string`): OAuth 客户端 ID
- `clientSecret` (`string`): OAuth 客户端密钥明文，仅本次回传
- `webhookSigningSecret` (`string`): webhook HMAC-SHA256 验签密钥

#### `CustomAppCreateRequest`
创建商户自建应用请求。 权限与订阅事件由用户勾选（不来自 manifest）：`scopes` 必须是平台已注册 进站权限全集的子集，`subscribedEvents` 必须是已注册 webhook 事件全集的子集， 二者都允许为空（零权限应用只能接收 webhook，无法换取访问令牌）。
- `appName*` (`string`): 长度: [0, 128]；应用名称，同一商户内唯一。
- `webhookUrl` (`string`): 长度: [0, 512]；webhook 回调完整地址（http/https），OMS 原样 POST 不追加路径。 可空（不接收推送）。
- `scopes` (`string[]`): 勾选的进站权限范围，可空或空列表。例：["sales.order.import.v1"]
- `subscribedEvents` (`string[]`): 勾选的订阅事件，可空或空列表。例：["sales.order.created.v1"]
- `webhookAuth` (`WebhookAuthRequest`): webhook 投递认证配置，可空（不认证）。
- `webhookTargets` (`CustomAppWebhookTargetRequest[]`): 创建时可配置零条或多条通知接收地址。

#### `CustomAppListItemResponse`
商户自建应用列表项（轻量：凭证相关字段只在详情返回）。
- `appCode` (`string`): 自建应用编码
- `appName` (`string`): 应用名称
- `status` (`string`): 运行状态：INSTALLED 正常 / DISABLED 已暂停
- `installationCode` (`string`): 鉴权/webhook 锚点安装实例编码，业务模块（如字典映射）以它引用本应用
- `webhookUrl` (`string`): webhook 回调地址，可为 null
- `createTime` (`string (date-time)`): 创建时间
- `webhookTargetCount` (`int32`)

#### `CustomAppPluginConnectionResponse`
自建应用可授权或已授权的插件连接。
- `connectionCode` (`string`): 连接编码，即插件安装实例编码，例：inst_shopify_a1b2c3d4
- `pluginCode` (`string`): 插件编码，例：shopify
- `pluginName` (`map<string, string>`): 插件展示名（多语言），例：{"zh-CN":"Shopify","en":"Shopify"}
- `connectionName` (`string`): 连接名称，即安装实例展示名，例：美国店

#### `CustomAppPluginConnectionsUpdateRequest`
替换自建应用的插件连接授权：按完整清单替换，清单外已授权的连接取消授权。
- `connectionCodes*` (`string[]`): 替换后应用能使用的全部连接编码；空列表 = 取消全部授权。

#### `CustomAppResponse`
商户自建应用详情。 `clientSecret` 永不出现在本响应——明文只在创建 （`CustomAppCreatedResponse`）和轮换（`CustomAppSecretResponse`）时 各回传一次。`webhookSigningSecret` 是验签用对称密钥（库内即明文存储）， 详情页可随时查看。
- `appCode` (`string`): 自建应用编码，例：capp-a1b2c3d4
- `appName` (`string`): 应用名称
- `status` (`string`): 运行状态：INSTALLED 正常 / DISABLED 已暂停
- `installationCode` (`string`): 安装实例编码（鉴权与 webhook 锚点），例：inst_capp-a1b2c3d4_e5f6g7h8
- `installationId` (`string (int64)`): 安装实例主键（雪花，序列化为字符串），webhook 投递记录端点按它定位
- `clientId` (`string`): OAuth 客户端 ID
- `scopes` (`string[]`): 已授予的进站权限范围
- `subscribedEvents` (`string[]`): 已订阅的 webhook 事件
- `webhookUrl` (`string`): webhook 回调完整地址，可为 null
- `webhookSigningSecret` (`string`): webhook HMAC-SHA256 验签密钥
- `webhookAuth` (`WebhookAuthResponse`): webhook 投递认证配置（不含密钥与密码）
- `pluginConnections` (`CustomAppPluginConnectionResponse[]`): 已授权的插件连接：应用能经 OMS 转发调用这些连接背后的上游接口
- `createTime` (`string (date-time)`): 创建时间

#### `CustomAppSecretResponse`
自建应用密钥轮换响应，携带一次性新明文密钥。 轮换为原地更新散列：旧密钥立即不可再换取新令牌，但在途访问令牌 在自然过期前仍有效（需要立即止损时用「暂停」）。
- `clientId` (`string`): OAuth 客户端 ID（轮换不变）
- `clientSecret` (`string`): 新客户端密钥明文，仅本次回传

#### `CustomAppUpdateRequest`
更新商户自建应用请求（PATCH 二态语义）。 所有字段 `null` = 不动该字段；非 null = 覆盖为新值： `appName` — 改名（custom_app.app_name 与安装实例 display_name 同事务双写）；`webhookUrl` — 覆盖回调地址（非空白校验为合法 http/https）； 清空回调地址走独立端点 `DELETE /custom-apps/{appCode}/webhook-url`， 不在本字段塞三态语义；`scopes` — 覆盖权限集合并使在途令牌立即失效；**空列表 = 清空全部权限**；`subscribedEvents` — 覆盖订阅集合；**空列表 = 取消全部订阅**（停止接收推送的方式）；`webhookAuth` — 覆盖 webhook 投递认证配置；type 为 NONE = 取消认证； 认证方式不变时密钥 / 密码留空沿用原值
- `appName` (`string`): 长度: [0, 128]；新应用名称。null = 不改。
- `webhookUrl` (`string`): 长度: [0, 512]；新回调地址。null = 不改。
- `scopes` (`string[]`): 新权限集合。null = 不改；空列表 = 清空。
- `subscribedEvents` (`string[]`): 新订阅事件集合。null = 不改；空列表 = 取消全部订阅。
- `webhookAuth` (`WebhookAuthRequest`): 新 webhook 投递认证配置。null = 不改；type 为 NONE = 取消认证。

#### `CustomAppWebhookTargetRequest`
新增或完整编辑一条通知接收配置。认证留空表示编辑时保留原配置。
- `name` (`string`): 长度: [0, 128]；名称选填。
- `webhookUrl*` (`string`): 长度: [0, 512]；完整接收地址。
- `subscribedEvents*` (`string[]`): 至少一个已支持的事件编码。
- `webhookAuth` (`WebhookAuthRequest`): 独立认证配置，响应不会返回认证密钥。

#### `CustomAppWebhookTargetResponse`
应用接收配置响应，长整型编号由统一序列化规则输出为字符串。
- `id` (`string (int64)`)
- `name` (`string`)
- `webhookUrl` (`string`)
- `subscribedEvents` (`string[]`)
- `webhookAuth` (`WebhookAuthResult`)
- `createTime` (`string (date-time)`)

#### `PluginApiKeyCreatedResponse`
生成 API 密钥的响应，携带一次性明文。
- `keyId` (`string (int64)`): 密钥 ID
- `keyName` (`string`): 密钥名称
- `keyPrefix` (`string`): 展示用前缀片段。例：omak_live_ab12
- `plaintextKey` (`string`): 明文密钥，仅本次回传，之后无法再次获取
- `expiresAt` (`string (date-time)`): 过期时间，null 表示永不过期

#### `PluginApiKeyCreateRequest`
生成自建应用静态 API 密钥的请求。
- `keyName*` (`string`): 长度: [0, 128]；密钥名称，商户用于区分用途，应用内不要求唯一。例：CI Pipeline
- `expiresAt` (`string (date-time)`): 过期时间（ISO 带偏移量），缺省 = 永不过期。必须是将来时间。

#### `PluginApiKeyResponse`
API 密钥列表项响应。不含明文与散列。
- `keyId` (`string (int64)`): 密钥 ID
- `keyName` (`string`): 密钥名称
- `keyPrefix` (`string`): 展示用前缀片段。例：omak_live_ab12
- `status` (`string`): 状态：ACTIVE 生效 / REVOKED 已吊销
- `lastUsedAt` (`string (date-time)`): 最近一次使用时间（节流精度 5 分钟），null 表示从未使用
- `expiresAt` (`string (date-time)`): 过期时间，null 表示永不过期
- `createTime` (`string (date-time)`): 创建时间

#### `PluginLogDetailResponse`
平台运营 - 插件交互日志单条详情，比列表项多 payload 与异常消息。
- `id` (`string (int64)`)
- `direction` (`string`): 调用方向：INBOUND 插件调 OMS / OUTBOUND OMS 调插件 / MCP AI 工具调用
- `tenantId` (`string`): 所属租户 id
- `merchantId` (`string`): 所属商户 id
- `merchantName` (`string`): 商户名（解析失败为 null）
- `installationCode` (`string`): 插件安装实例编码
- `pluginCode` (`string`): 安装实例所属插件 code（由 installationCode 批量反查 installation 填充） installation 已卸载 / 不存在时为 null，前端回退只展示 installationCode
- `displayName` (`string`): 安装实例展示名（由 installationCode 批量反查 installation 填充） installation 已卸载 / 不存在时为 null，前端回退只展示 installationCode
- `installationId` (`string (int64)`)
- `capabilityCode` (`string`): 本次调用的能力码，例：fulfillment.outbound.create.v1
- `httpMethod` (`string`): HTTP 方法
- `path` (`string`): 请求路径
- `statusCode` (`int32`): HTTP 响应状态码
- `latencyMs` (`int32`): 调用耗时（毫秒）
- `requestId` (`string`): 请求追踪 id，跨系统日志串联用
- `requestPayload` (`string`): 请求体原文，已截断到 64KB
- `responsePayload` (`string`): 响应体原文，已截断到 64KB
- `errorClass` (`string`): 异常类（仅 OUTBOUND 失败时有值）
- `errorMessage` (`string`): 异常消息（仅 OUTBOUND 失败时有值）
- `userId` (`string`): AI 客户端 IAM 用户 ID（仅 MCP 方向有值；INBOUND/OUTBOUND 为 null）
- `createTime` (`string (date-time)`): 日志落库时间

#### `PluginLogResponse`
- `id` (`string (int64)`): 日志主键
- `direction` (`string`): 调用方向：INBOUND / OUTBOUND
- `tenantId` (`string`): 租户 ID（平台运营视角下需要展示）
- `merchantId` (`string`): 商户 ID
- `merchantName` (`string`): 商户名（由 MerchantQueryApi 批量解析填充） 解析失败或商户已删除时为 null，前端展示 merchantId 即可
- `installationCode` (`string`): 安装实例编码
- `pluginCode` (`string`): 安装实例所属插件 code（由 installationCode 批量反查 installation 填充） installation 已卸载 / 不存在时为 null，前端回退只展示 installationCode
- `displayName` (`string`): 安装实例展示名（由 installationCode 批量反查 installation 填充） installation 已卸载 / 不存在时为 null，前端回退只展示 installationCode
- `installationId` (`string (int64)`): 安装实例主键，OUTBOUND 时由 invoker 填充，反查友好
- `capabilityCode` (`string`): 能力码：INBOUND=业务端点 / OUTBOUND=能力契约 code
- `httpMethod` (`string`): HTTP 方法
- `path` (`string`): HTTP 路径
- `statusCode` (`int32`): HTTP 状态码（OUTBOUND 异常时为 null）
- `latencyMs` (`int32`): 调用耗时毫秒
- `requestId` (`string`): X-Request-Id
- `errorClass` (`string`): 异常类（仅 OUTBOUND 失败时有值）
- `userId` (`string`): AI 客户端 IAM 用户 ID（仅 MCP 方向有值；INBOUND/OUTBOUND 为 null）
- `createTime` (`string (date-time)`): 创建时间

#### `PluginProxyMultipartPart`
One form part: a plain field with value, or a file with filename, contentType and contentBase64
- `name` (`string`): Field name
- `value` (`string`): Value of a plain field
- `filename` (`string`): File name
- `contentType` (`string`): Content type of the file
- `contentBase64` (`string`): File content, base64-encoded

#### `PluginProxyRequest`
Request to forward to the upstream platform behind a connection
- `method*` (`string`): HTTP method: GET, POST, PUT, PATCH or DELETE
- `path*` (`string`): Path relative to the API base URL of the platform behind the connection, without a leading slash. Put query parameters in query, not in the path.
- `query` (`map<string, string>`): Query parameters
- `headers` (`map<string, string>`): Request headers. Only an allow-list that depends on the platform is forwarded, such as accept and content-type; credential headers always come from the connection's own credentials.
- `body` (`object`): JSON request body. Use at most one of body, bodyText and multipart.
- `bodyText` (`string`): Raw text request body; set its content-type in headers
- `multipart` (`PluginProxyMultipartPart[]`): Multipart form body, including files. At most 10 MB in total after decoding.

#### `PluginProxyResponse`
The upstream response, passed through unchanged
- `status` (`int32`): Upstream HTTP status. Upstream 4xx and 5xx responses come back here with success=true, not as errors
- `headers` (`map<string, string>`): Upstream response headers on an allow-list that depends on the platform, lower-cased, such as content-type and the platform's rate-limit and pagination headers.
- `body` (`object`): Response body when it is JSON
- `bodyText` (`string`): Response body when it is text
- `bodyBase64` (`string`): Response body when it is binary, base64-encoded

#### `RequiredScopeView`
「插件装进来后能对你 OMS 数据做什么」的单条权限展示项。 marketplace 安装授权弹框 / 详情页「权限声明」给商户看的「知情同意」用它渲染。 `code` 是插件 manifest 声明的 OMS INBOUND scope（如 `sales.order.import.v1`），`description` 是**平台权威**的 中英描述——取自 `OmsApiScopeCatalog`，不是插件自己写的文案，杜绝插件把 「删除你的商品」粉饰成「优化目录」骗授权。 样例： { "code": "catalog.product.delete.v1", "description": { "zh-CN": "通知 OMS 渠道上的商品已经删除", "en": "Tell OMS that a sales channel product was deleted" } }
- `code` (`string`): 插件 manifest 声明的 OMS INBOUND scope 码，例：sales.order.import.v1
- `description` (`map<string, string>`): 平台权威的中英文权限描述（取自 scope 目录，不用插件自述文案）；scope 未登记时为 null

#### `TenantCustomAppCreateRequest`
创建租户级自建应用请求。 权限与订阅事件的规则同商户级（`CustomAppCreateRequest`）。授权范围二选一： `allMerchants = true` 授权租户下全部商户（含以后新建的），此时 `merchantIds` 忽略； 否则 `merchantIds` 至少一个，且都必须属于当前租户。
- `appName*` (`string`): 长度: [0, 128]；应用名称，同一租户内的租户级应用不重名。
- `webhookUrl` (`string`): 长度: [0, 512]；webhook 回调完整地址（http/https），所有授权商户的事件都推到这里， 请求头 X-Merchant-Id 标明事件属于哪个商户。可空（不接收推送）。
- `scopes` (`string[]`): 勾选的进站权限范围，可空或空列表。例：["sales.order.import.v1"]
- `subscribedEvents` (`string[]`): 勾选的订阅事件，可空或空列表。例：["sales.order.created.v1"]
- `webhookAuth` (`WebhookAuthRequest`): webhook 投递认证配置，可空（不认证）。
- `allMerchants` (`boolean`): 是否授权租户下全部商户（含以后新建的）。
- `merchantIds` (`string[]`): allMerchants 为 false 时勾选的商户 ID。例：["1001","1002"]
- `webhookTargets` (`CustomAppWebhookTargetRequest[]`): 创建时可配置零条或多条通知接收地址。

#### `TenantCustomAppListItemResponse`
租户级自建应用列表项。
- `appCode` (`string`): 自建应用编码
- `appName` (`string`): 应用名称
- `status` (`string`): 应用启停状态：INSTALLED 正常 / DISABLED 已暂停
- `allMerchants` (`boolean`): 是否授权租户下全部商户
- `authorizedMerchantCount` (`int32`): 当前授权范围内的商户数
- `webhookUrl` (`string`): webhook 回调地址，可为 null
- `createTime` (`string (date-time)`): 创建时间
- `webhookTargetCount` (`int32`)

#### `TenantCustomAppMerchantsRequest`
改写租户级自建应用的授权范围（整体替换）。 新纳入的商户立即可调用；移出的商户立即不可调用（安装实例停用不删除，重新纳入后沿用）。
- `allMerchants` (`boolean`): 是否授权租户下全部商户（含以后新建的）；为 true 时 merchantIds 忽略。
- `merchantIds` (`string[]`): allMerchants 为 false 时勾选的商户 ID，至少一个。例：["1001","1002"]

#### `TenantCustomAppResponse`
租户级自建应用详情。 `clientSecret` 永不出现在本响应——明文只在创建和轮换时各回传一次。
- `appCode` (`string`): 自建应用编码，例：capp-a1b2c3d4
- `appName` (`string`): 应用名称
- `status` (`string`): 应用启停状态：INSTALLED 正常 / DISABLED 已暂停
- `allMerchants` (`boolean`): 是否授权租户下全部商户（含以后新建的）
- `clientId` (`string`): OAuth 客户端 ID
- `scopes` (`string[]`): 已授予的进站权限范围
- `subscribedEvents` (`string[]`): 已订阅的 webhook 事件
- `webhookUrl` (`string`): webhook 回调完整地址，可为 null
- `webhookSigningSecret` (`string`): webhook HMAC-SHA256 验签密钥，所有商户的推送共用
- `webhookAuth` (`WebhookAuthResponse`): webhook 投递认证配置（不含密钥与密码），所有商户共用
- `merchants` (`TenantCustomAppResponse.MerchantAuthorization[]`): 租户下全部商户及授权情况
- `createTime` (`string (date-time)`): 创建时间

#### `TenantCustomAppResponse.MerchantAuthorization`
单个商户的授权情况。
- `merchantId` (`string`): 商户 ID，调用开放接口时可填在请求头 X-Merchant-Id
- `merchantCode` (`string`): 商户编码（slug），调用开放接口时可填在请求头 X-Merchant-Code
- `merchantName` (`string`): 商户名称
- `authorized` (`boolean`): 是否在授权范围内
- `installationCode` (`string`): 该商户下的安装实例编码，从未授权过为 null
- `installationStatus` (`string`): INSTALLED 可调用 / DISABLED 不可调用（未授权或应用已暂停），从未授权过为 null

#### `WebhookAuthRequest`
自建应用 webhook 投递认证配置。认证头在 HMAC 签名头之外追加，签名头照常发送。 按 `type` 只读对应字段： `NONE` — 不加认证头，其余字段忽略；`API_KEY` — 请求头 `headerName: apiKey`；头名不能是 Content-Type、X-Tenant-Id、 X-Merchant-Id、X-OMS-* 等系统请求头；`BASIC` — 请求头 `Authorization: Basic base64(username:password)`；账号不能含冒号；`OAUTH2` — 读 `oauth2`，密码模式另读 username / password；投递时带 `Authorization: Bearer <access token>`；`SESSION_TOKEN` — 读 `session` 与 headerName；登录模板用到 {{username}} / {{password}} 时另读 username / password；投递时带 `headerName: headerPrefix + token` 更新时认证方式不变，apiKey / password / clientSecret / refreshToken 留空 = 沿用原值； 但回调地址、令牌地址或登录地址改了，必须在同一次保存里重新填写。
- `type` (`string`): 长度: [0, 16]；认证方式：NONE / API_KEY / BASIC / OAUTH2 / SESSION_TOKEN。
- `headerName` (`string`): 长度: [0, 128]；API_KEY 的请求头名，例：X-API-Key；SESSION_TOKEN 放令牌的请求头名，例：Authorization。
- `apiKey` (`string`): 长度: [0, 4096]；API_KEY 的密钥值；更新时留空沿用原值。
- `username` (`string`): 长度: [0, 256]；BASIC / OAUTH2 密码模式 / SESSION_TOKEN 的账号。
- `password` (`string`): 长度: [0, 1024]；BASIC / OAUTH2 密码模式 / SESSION_TOKEN 的密码；更新时留空沿用原值。
- `oauth2` (`WebhookAuthRequest.OAuth2`): OAUTH2 配置。
- `session` (`WebhookAuthRequest.Session`): SESSION_TOKEN 配置。

#### `WebhookAuthRequest.OAuth2`
OAuth 2.0（client_credentials / password / 手填 refresh_token）。
- `grantType` (`string`): 长度: [0, 32]；授权方式：CLIENT_CREDENTIALS / PASSWORD / REFRESH_TOKEN。
- `tokenUrl` (`string`): 长度: [0, 2048]；令牌地址（http/https）。例：https://auth.veritas.com/oauth/token
- `clientId` (`string`): 长度: [0, 512]；Client ID。
- `clientSecret` (`string`): 长度: [0, 4096]；Client Secret；客户端模式必填；更新时留空沿用原值。
- `scope` (`string`): 长度: [0, 1024]；申请的 scope，空格分隔，可空。
- `clientAuthMethod` (`string`): 长度: [0, 32]；Client 凭证提交方式：CLIENT_SECRET_BASIC（默认）/ CLIENT_SECRET_POST。
- `refreshToken` (`string`): 长度: [0, 8192]；刷新令牌模式的刷新令牌；更新时留空沿用原值（含对方轮换后的最新值）。
- `refreshTokenExpiresAt` (`string (date-time)`): 刷新令牌到期时刻，可空；过期后投递直接失败并提示重新填写。
- `tokenTtlSeconds` (`int32`): 令牌响应没带 expires_in 时 access token 缓存多少秒，可空（默认 3600）。

#### `WebhookAuthRequest.Session`
Session Token：先 POST JSON 登录，再从响应里取令牌。
- `loginUrl` (`string`): 长度: [0, 2048]；登录接口地址（http/https）。
- `loginBody` (`string`): 长度: [0, 4096]；登录请求体 JSON 模板，可写 {{username}} / {{password}} 占位。例：{"user":"{{username}}","pwd":"{{password}}"}
- `tokenSource` (`string`): 长度: [0, 32]；令牌位置：RESPONSE_BODY（JSON 字段路径）/ RESPONSE_HEADER（响应头）。
- `tokenPath` (`string`): 长度: [0, 256]；RESPONSE_BODY 为字段路径，例：data.token；RESPONSE_HEADER 为响应头名，例：X-Session-Token。
- `headerPrefix` (`string`): 长度: [0, 64]；令牌前缀，原样拼接（含空格），例："Bearer "；可空。
- `tokenTtlSeconds` (`int32`): 令牌缓存秒数，必填。

#### `WebhookAuthResponse`
自建应用 webhook 投递认证配置。密钥、密码、Client Secret、刷新令牌只写不读，永不出现在响应里。
- `type` (`string`): 认证方式：NONE 不认证 / API_KEY 自定义请求头携带密钥 / BASIC 账号密码 / OAUTH2 换取 access token / SESSION_TOKEN 登录换取会话令牌
- `headerName` (`string`): API_KEY 的请求头名，例：X-API-Key；SESSION_TOKEN 放令牌的请求头名；其他方式为 null
- `username` (`string`): BASIC / OAUTH2 密码模式 / SESSION_TOKEN 的账号；其他方式为 null
- `oauth2` (`WebhookAuthResponse.OAuth2`): OAUTH2 的公开配置；其他方式为 null
- `session` (`WebhookAuthResponse.Session`): SESSION_TOKEN 的公开配置；其他方式为 null

#### `WebhookAuthResponse.OAuth2`
- `grantType` (`string`): 授权方式：CLIENT_CREDENTIALS / PASSWORD / REFRESH_TOKEN
- `tokenUrl` (`string`): 令牌地址
- `clientId` (`string`): Client ID
- `clientSecretSaved` (`boolean`): 是否保存过 Client Secret（编辑时据此提示可留空沿用；值本身不返回）
- `scope` (`string`): scope，可空
- `clientAuthMethod` (`string`): CLIENT_SECRET_BASIC / CLIENT_SECRET_POST
- `refreshTokenExpiresAt` (`string (date-time)`): 刷新令牌到期时刻，未知为 null
- `tokenTtlSeconds` (`int32`): 响应没带 expires_in 时 access token 缓存秒数，可空

#### `WebhookAuthResponse.Session`
- `loginUrl` (`string`): 登录接口地址
- `loginBody` (`string`): 登录请求体模板
- `tokenSource` (`string`): RESPONSE_BODY / RESPONSE_HEADER
- `tokenPath` (`string`): JSON 字段路径或响应头名
- `headerPrefix` (`string`): 令牌前缀
- `tokenTtlSeconds` (`int32`): 令牌缓存秒数

#### `WebhookAuthResult`
webhook 投递认证配置的展示结果。只含可公开的字段，密钥、密码、Client Secret、刷新令牌永不出现。
- `type` (`string`): 认证方式：NONE / API_KEY / BASIC / OAUTH2 / SESSION_TOKEN
- `headerName` (`string`): API_KEY 的请求头名 / SESSION_TOKEN 放令牌的请求头名，其他方式为 null
- `username` (`string`): BASIC / OAUTH2 密码模式 / SESSION_TOKEN 的账号，其他方式为 null
- `oauth2` (`WebhookAuthResult.OAuth2`): OAUTH2 的公开配置，其他方式为 null
- `session` (`WebhookAuthResult.Session`): SESSION_TOKEN 的公开配置，其他方式为 null

#### `WebhookAuthResult.OAuth2`
- `grantType` (`string`): CLIENT_CREDENTIALS / PASSWORD / REFRESH_TOKEN
- `tokenUrl` (`string`): 令牌地址
- `clientId` (`string`): Client ID
- `clientSecretSaved` (`boolean`): 是否保存过 Client Secret（编辑时据此提示可留空沿用；值本身不返回）
- `scope` (`string`): scope
- `clientAuthMethod` (`string`): CLIENT_SECRET_BASIC / CLIENT_SECRET_POST
- `refreshTokenExpiresAt` (`string (date-time)`): 刷新令牌到期时刻，未知为 null
- `tokenTtlSeconds` (`int32`): access token 缓存秒数兜底

#### `WebhookAuthResult.Session`
- `loginUrl` (`string`): 登录接口地址
- `loginBody` (`string`): 登录请求体模板
- `tokenSource` (`string`): RESPONSE_BODY / RESPONSE_HEADER
- `tokenPath` (`string`): JSON 字段路径或响应头名
- `headerPrefix` (`string`): 令牌前缀
- `tokenTtlSeconds` (`int32`): 令牌缓存秒数

#### `WebhookDeliveryAppResponse`
Webhook 投递记录响应（商户视角）。 对应 `GET /app-api/plugins/installations/{installationId}/webhook-deliveries` 与 `/dead` 列表元素。仅包含商户视角排障所需字段，`payload` 不在列表里 返回（敏感且体积大），需要查载荷请单独查 `/logs` 端点或后台。
- `id` (`string (int64)`): 派发记录主键
- `eventId` (`string`): 业务事件唯一 ID
- `eventType` (`string`): 事件类型，如 sales.order.created.v1
- `status` (`string`): 投递状态：PENDING / DELIVERED / DEAD
- `attemptCount` (`int32`): 已尝试投递次数
- `nextAttemptAt` (`string (date-time)`): 下次投递触发时间，终态为 NULL
- `lastStatusCode` (`int32`): 最近一次 HTTP 响应状态码，网络失败为 NULL
- `lastErrorMsg` (`string`): 最近一次失败原因
- `occurredAt` (`string (date-time)`): 业务事件发生时刻
- `webhookTargetId` (`string (int64)`): 自建应用接收配置编号；普通插件为空。
- `webhookTargetName` (`string`): 创建投递单时的接收配置名称。
- `endpointUrl` (`string`): 最近一次实际发送使用的地址。

#### `WebhookDeliveryExchangeAppResponse`
一次 webhook 投递的网络记录（商户视角）：实际发出的请求与对方原样回的响应。 对应 `GET /app-api/webhook-deliveries/{id}/exchanges/{deliveryIdUuid}`。
- `attempt` (`int32`): 第几次投递，1 为首次
- `deliveryIdUuid` (`string`): 这次投递的请求头 X-OMS-Delivery-Id
- `method` (`string`): 请求方法，例：POST
- `url` (`string`): 投递地址
- `requestHeaders` (`map<string, string>`): 请求头，认证头的值已打码
- `requestBody` (`string`): 请求体
- `sentAt` (`string (date-time)`): 请求发出时刻
- `responseStatus` (`int32`): 响应状态码；没有收到响应时为 null
- `responseHeaders` (`map<string, string>`): 响应头；没有收到响应时为空
- `responseBody` (`string`): 响应体；没有收到响应时为 null
- `responseBodyTruncated` (`boolean`): 响应体是否超过记录上限（1 MiB）被截断
- `error` (`string`): 没有收到响应的原因（超时、网络错误）；收到响应时为 null
- `latencyMs` (`int32`): 耗时（毫秒）

#### `WebhookDeliveryLogAppResponse`
Webhook 投递日志响应（商户视角）。 对应 `GET /app-api/plugins/installations/{installationId}/webhook-deliveries/{deliveryId}/logs` 列表元素，每次实际 HTTP 请求一行，按 `attempt` 升序。
- `attempt` (`int32`): 重试序号：1=首次、2=第一次重试
- `httpStatus` (`int32`): HTTP 响应状态码，网络失败为 NULL
- `latencyMs` (`int32`): 请求耗时（毫秒）
- `errorMsg` (`string`): 失败原因
- `sentAt` (`string (date-time)`): 请求发出时间
- `deliveryIdUuid` (`string`): 这次投递的请求头 X-OMS-Delivery-Id，按它查网络记录；请求没发出时为 n/a
- `exchangeRecorded` (`boolean`): 这次投递有没有可查看的网络记录（完整请求与响应）

#### `WebhookDeliveryMerchantDetailResponse`
商户端 - webhook 投递记录详情（含 payload 事件载荷与各次投递日志）。
- `id` (`string (int64)`): 派发记录主键
- `installationId` (`string (int64)`): 目标安装实例 ID（重放端点需要携带）
- `installationCode` (`string`): 安装实例编码（由 installationId 反查填充，已卸载为 null）
- `pluginCode` (`string`): 安装实例所属插件 code（反查填充，已卸载为 null）
- `displayName` (`string`): 安装实例展示名（反查填充，已卸载为 null）
- `eventId` (`string`): 事件唯一 ID，定位某张单据的推送
- `eventType` (`string`): 事件类型，如 fulfillment.outbound.failed.v1
- `status` (`string`): 投递状态：PENDING / DELIVERED / DEAD
- `attemptCount` (`int32`): 已尝试投递次数
- `lastStatusCode` (`int32`): 最近一次 HTTP 响应状态码，网络失败为 null
- `lastErrorMsg` (`string`): 最近一次失败原因
- `nextAttemptAt` (`string (date-time)`): 下次投递触发时间，终态为 null
- `lastAttemptAt` (`string (date-time)`): 最近一次投递时间
- `occurredAt` (`string (date-time)`): 业务事件发生时刻
- `payload` (`string`): 事件载荷（JSON 字符串）
- `logs` (`WebhookDeliveryLogAppResponse[]`): 各次实际 HTTP 投递日志，按 attempt 升序
- `webhookTargetId` (`string (int64)`): 自建应用接收配置编号；普通插件为空。
- `webhookTargetName` (`string`): 创建投递单时的接收配置名称。
- `endpointUrl` (`string`): 最近一次实际发送使用的地址。

#### `WebhookDeliveryMerchantResponse`
- `id` (`string (int64)`): 派发记录主键
- `installationId` (`string (int64)`): 目标安装实例 ID（重放端点需要携带）
- `installationCode` (`string`): 安装实例编码（由 installationId 反查填充，已卸载为 null）
- `pluginCode` (`string`): 安装实例所属插件 code（反查填充，已卸载为 null）
- `displayName` (`string`): 安装实例展示名（反查填充，已卸载为 null）
- `eventId` (`string`): 事件唯一 ID，定位某张单据的推送
- `eventType` (`string`): 事件类型，如 fulfillment.outbound.failed.v1
- `status` (`string`): 投递状态：PENDING / DELIVERED / DEAD
- `attemptCount` (`int32`): 已尝试投递次数
- `lastStatusCode` (`int32`): 最近一次 HTTP 响应状态码，网络失败为 null
- `lastErrorMsg` (`string`): 最近一次失败原因
- `nextAttemptAt` (`string (date-time)`): 下次投递触发时间，终态为 null
- `lastAttemptAt` (`string (date-time)`): 最近一次投递时间
- `occurredAt` (`string (date-time)`): 业务事件发生时刻
- `webhookTargetId` (`string (int64)`): 自建应用接收配置编号；普通插件为空。
- `webhookTargetName` (`string`): 创建投递单时的接收配置名称。
- `endpointUrl` (`string`): 最近一次实际发送使用的地址。

#### `WebhookSummaryResponse`
Webhook 投递健康度摘要（商户视角，过去 24h 窗口）。 对应 `GET /app-api/plugins/installations/{installationId}/webhook-deliveries/summary`。 数值口径： `total` = 24h 内本 installation 全部派发记录数；`success` = 其中 status=DELIVERED 的；`failed` = 其中 status=PENDING 的（含失败重试中）；`dead` = 其中 status=DEAD 的；`successRate` = success / total，total=0 时返回 null；`avgLatencyMs` = 同窗口投递日志的平均 latency_ms，无日志时返回 null
- `total` (`int32`): 24h 内派发总数
- `success` (`int32`): 24h 内成功数（status=DELIVERED）
- `failed` (`int32`): 24h 内待投/失败重试中数（status=PENDING）
- `dead` (`int32`): 24h 内死信数（status=DEAD）
- `successRate` (`number`): 成功率（0-1），total=0 时为 null
- `avgLatencyMs` (`int32`): 平均请求耗时（毫秒），窗口内无日志时为 null
- `subscribedEvents` (`string[]`): 当前 installation 订阅的事件 code 列表，来自 plugin_installation.subscribed_events。 让前端无需额外接口就能渲染"我订阅了哪些事件"。
