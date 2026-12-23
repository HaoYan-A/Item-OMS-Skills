# 账号、IAM 与商户管理

> 涵盖：当前用户与偏好、商户切换与管理、IAM 用户/角色/权限/邀请与接受邀请。共 **45** 个端点、**35** 个本域 DTO。
> 认证、公共请求头、`RespData<T>` / `RespPage<T>` 响应壳与数据类型约定见 `../SKILL.md`；跨多域共用 DTO 见 [common-schemas.md](common-schemas.md)。

## 接口目录

- **接受用户邀请**（2）
  - `GET /app-api/iam/invitation-acceptance/{token}` — 查看邀请
  - `POST /app-api/iam/invitation-acceptance/{token}` — 接受邀请
- **商户管理统计**（1）
  - `GET /app-api/merchant-stats` — 批量查询商户的授权用户数、近 30 天订单数、最近下单时间、渠道数、仓库数、商品数
- **用户邀请**（3）
  - `GET /app-api/iam/invitations` — 本租户的邀请记录
  - `POST /app-api/iam/invitations` — 邀请用户加入本租户
  - `DELETE /app-api/iam/invitations/{id}` — 撤销待接受的邀请
- **Account 用户偏好**（5）
  - `GET /app-api/v1/account/favorite-menus` — 获取当前用户的常用功能（收藏的菜单，按显示顺序）
  - `PUT /app-api/v1/account/favorite-menus` — 整体替换当前用户的常用功能：收藏、取消收藏、调整顺序都传完整列表
  - `GET /app-api/v1/account/preference` — 获取当前用户偏好
  - `PUT /app-api/v1/account/preference` — 写入当前用户偏好
  - `PUT /app-api/v1/account/profile` — 账户页合并保存：本地偏好 + IAM 改姓名（IAM 失败回滚偏好）
- **Account 用户商户授权**（2）
  - `GET /app-api/my/merchants` — 获取当前用户可访问商户
  - `GET /app-api/my/merchants/accessible` — 获取当前用户在当前租户能看的商户（管理员为全部，其他人为分配给他的）
- **IAM 当前用户**（3）
  - `GET /app-api/iam/me/installation-access` — 查询当前用户的已装应用读写授权（各角色合并取高）；管理员由前端直接放行，不看这里
  - `GET /app-api/iam/me/permissions` — 查询当前用户权限
  - `GET /app-api/iam/me/roles` — 查询当前用户角色
- **IAM 角色管理**（10）
  - `GET /app-api/iam/roles` — 查询 IAM 角色
  - `POST /app-api/iam/roles` — 创建 IAM 角色
  - `DELETE /app-api/iam/roles/{id}` — 删除 IAM 角色
  - `GET /app-api/iam/roles/{id}/oms-holders` — 查询持有该角色、且有商户授权的 OMS 用户
  - `GET /app-api/iam/roles/{id}/permissions` — 查询 IAM 角色权限
  - `PUT /app-api/iam/roles/{id}/permissions` — 替换 IAM 角色权限
  - `GET /app-api/iam/roles/{id}/plugin-access` — 查询角色的应用读写授权（按插件）
  - `PUT /app-api/iam/roles/{id}/plugin-access` — 替换角色的应用读写授权（按插件）
  - `GET /app-api/iam/roles/oms-permission-summary` — 查询每个 IAM 角色在 OMS 权限目录里的读、写权限数量
  - `GET /app-api/iam/roles/plugin-options` — 查询角色可授权的应用（当前租户装过的插件）
- **IAM 权限管理**（1）
  - `GET /app-api/iam/permissions/catalog` — 查询 OMS 权限目录
- **IAM 用户管理**（11）
  - `POST /app-api/iam/users` — 创建 IAM 用户
  - `PUT /app-api/iam/users/{id}` — 更新 IAM 用户
  - `DELETE /app-api/iam/users/{id}` — 删除 IAM 用户
  - `GET /app-api/iam/users/{id}/merchants` — 查询 OMS 用户商户授权
  - `PUT /app-api/iam/users/{id}/merchants` — 替换 OMS 用户商户授权
  - `PUT /app-api/iam/users/{id}/oms-authorization` — 开通或关闭 OMS 应用授权
  - `POST /app-api/iam/users/{id}/reset-password` — 重置 IAM 用户密码
  - `GET /app-api/iam/users/{id}/roles` — 查询 IAM 用户角色
  - `PUT /app-api/iam/users/{id}/roles` — 替换 IAM 用户角色
  - `PUT /app-api/iam/users/{id}/status` — 启用或停用 IAM 用户
  - `POST /app-api/iam/users/search` — 搜索 IAM 用户
- **Merchant 商户管理**（7）
  - `GET /app-api/merchants` — 分页查询商户
  - `POST /app-api/merchants` — 创建商户
  - `GET /app-api/merchants/{id}` — 获取商户详情
  - `PUT /app-api/merchants/{id}` — 更新商户
  - `DELETE /app-api/merchants/{id}` — 删除商户
  - `GET /app-api/merchants/by-slug/{slug}` — 根据 slug 获取商户
  - `GET /app-api/merchants/tenant-counts` — 按租户统计商户数量

## 接口详情

### 接受用户邀请

#### `GET /app-api/iam/invitation-acceptance/{token}` — 查看邀请
- **请求说明**: **不要传** `x-tenant-id` 与 `x-merchant-id`（租户由邀请记录决定；传入受邀人尚未归属的租户编码会被租户过滤器返回 `403`）
- **Path 参数**: `token*` (`string`)
- **Response** (`RespData.data`): `UserInvitationPreviewResponse`

#### `POST /app-api/iam/invitation-acceptance/{token}` — 接受邀请
- **请求说明**: **不要传** `x-tenant-id` 与 `x-merchant-id`（租户由邀请记录决定；传入受邀人尚未归属的租户编码会被租户过滤器返回 `403`）
- **Path 参数**: `token*` (`string`)
- **Response** (`RespData.data`): `UserInvitationAcceptResponse`

### 商户管理统计

#### `GET /app-api/merchant-stats` — 批量查询商户的授权用户数、近 30 天订单数、最近下单时间、渠道数、仓库数、商品数
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Query 参数**: `merchantIds*` (`string (int64)[]`, repeat-key)
- **Response** (`RespData.data`): `MerchantStatsResponse[]`

### 用户邀请

#### `GET /app-api/iam/invitations` — 本租户的邀请记录
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Query 参数**: `pageNo` (`int32`, 默认: `1`)；`pageSize` (`int32`, 默认: `10`)
- **Response** (`RespData.data`): `RespPage<UserInvitationResponse>`

#### `POST /app-api/iam/invitations` — 邀请用户加入本租户
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Body** (`application/json`, 必填): `UserInvitationCreateRequest`
- **Response** (`RespData.data`): `UserInvitationCreateResponse`

#### `DELETE /app-api/iam/invitations/{id}` — 撤销待接受的邀请
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

### Account 用户偏好

#### `GET /app-api/v1/account/favorite-menus` — 获取当前用户的常用功能（收藏的菜单，按显示顺序）
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `FavoriteMenuResponse`

#### `PUT /app-api/v1/account/favorite-menus` — 整体替换当前用户的常用功能：收藏、取消收藏、调整顺序都传完整列表
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Body** (`application/json`, 必填): `FavoriteMenuUpdateRequest`
- **Response** (`RespData.data`): `FavoriteMenuResponse`

#### `GET /app-api/v1/account/preference` — 获取当前用户偏好
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `UserPreferenceResponse`

#### `PUT /app-api/v1/account/preference` — 写入当前用户偏好
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Body** (`application/json`, 必填): `UserPreferenceUpdateRequest`
- **Response** (`RespData.data`): `UserPreferenceResponse`

#### `PUT /app-api/v1/account/profile` — 账户页合并保存：本地偏好 + IAM 改姓名（IAM 失败回滚偏好）
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Body** (`application/json`, 必填): `AccountProfileUpdateRequest`
- **Response** (`RespData.data`): `boolean`

### Account 用户商户授权

#### `GET /app-api/my/merchants` — 获取当前用户可访问商户
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `MyMerchantResponse[]`

#### `GET /app-api/my/merchants/accessible` — 获取当前用户在当前租户能看的商户（管理员为全部，其他人为分配给他的）
> 与 `#listCurrentUserMerchants()` 的区别：管理员不用逐个分配，返回当前租户的全部商户。
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `MyMerchantResponse[]`

### IAM 当前用户

#### `GET /app-api/iam/me/installation-access` — 查询当前用户的已装应用读写授权（各角色合并取高）；管理员由前端直接放行，不看这里
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `InstallationAccessResponse[]`

#### `GET /app-api/iam/me/permissions` — 查询当前用户权限
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `IamPermissionResponse[]`

#### `GET /app-api/iam/me/roles` — 查询当前用户角色
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Response** (`RespData.data`): `IamRoleResponse[]`

### IAM 角色管理

#### `GET /app-api/iam/roles` — 查询 IAM 角色
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Response** (`RespData.data`): `IamRoleResponse[]`

#### `POST /app-api/iam/roles` — 创建 IAM 角色
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Body** (`application/json`, 必填): `IamRoleCreateRequest`
- **Response** (`RespData.data`): `IamRoleResponse`

#### `DELETE /app-api/iam/roles/{id}` — 删除 IAM 角色
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/iam/roles/{id}/oms-holders` — 查询持有该角色、且有商户授权的 OMS 用户
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `IamRoleHolderResponse[]`

#### `GET /app-api/iam/roles/{id}/permissions` — 查询 IAM 角色权限
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `IamPermissionResponse[]`

#### `PUT /app-api/iam/roles/{id}/permissions` — 替换 IAM 角色权限
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `IamRolePermissionsRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/iam/roles/{id}/plugin-access` — 查询角色的应用读写授权（按插件）
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `PluginAccessResponse[]`

#### `PUT /app-api/iam/roles/{id}/plugin-access` — 替换角色的应用读写授权（按插件）
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `IamRolePluginAccessRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/iam/roles/oms-permission-summary` — 查询每个 IAM 角色在 OMS 权限目录里的读、写权限数量
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Response** (`RespData.data`): `IamRoleOmsPermissionSummaryResponse[]`

#### `GET /app-api/iam/roles/plugin-options` — 查询角色可授权的应用（当前租户装过的插件）
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Response** (`RespData.data`): `PluginOptionResponse[]`

### IAM 权限管理

#### `GET /app-api/iam/permissions/catalog` — 查询 OMS 权限目录
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Response** (`RespData.data`): `IamPermissionResponse[]`

### IAM 用户管理

#### `POST /app-api/iam/users` — 创建 IAM 用户
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Body** (`application/json`, 必填): `IamUserCreateRequest`
- **Response** (`RespData.data`): `IamUserResponse`

#### `PUT /app-api/iam/users/{id}` — 更新 IAM 用户
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `IamUserUpdateRequest`
- **Response** (`RespData.data`): `IamUserResponse`

#### `DELETE /app-api/iam/users/{id}` — 删除 IAM 用户
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/iam/users/{id}/merchants` — 查询 OMS 用户商户授权
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `MyMerchantResponse[]`

#### `PUT /app-api/iam/users/{id}/merchants` — 替换 OMS 用户商户授权
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `IamUserMerchantsRequest`
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/iam/users/{id}/oms-authorization` — 开通或关闭 OMS 应用授权
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `IamUserOmsAuthorizationRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/iam/users/{id}/reset-password` — 重置 IAM 用户密码
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `IamUserResetPasswordRequest`
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/iam/users/{id}/roles` — 查询 IAM 用户角色
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `IamRoleResponse[]`

#### `PUT /app-api/iam/users/{id}/roles` — 替换 IAM 用户角色
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `IamUserRolesRequest`
- **Response** (`RespData.data`): `boolean`

#### `PUT /app-api/iam/users/{id}/status` — 启用或停用 IAM 用户
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `IamUserStatusRequest`
- **Response** (`RespData.data`): `boolean`

#### `POST /app-api/iam/users/search` — 搜索 IAM 用户
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Query 参数**:
  - `keyword` (`string`)
  - `statuses` (`string[]`): repeat-key
  - `currentPage` (`int32`): 默认: `1`
  - `pageSize` (`int32`): 默认: `10`
- **Response** (`RespData.data`): `RespPage<IamUserResponse>`

### Merchant 商户管理

#### `GET /app-api/merchants` — 分页查询商户
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Query 参数**:
  - `pageNo*` (`int32`): 范围: >= 1；页码，从 1 开始
  - `pageSize*` (`int32`): 范围: [1, 100]；每页条数，最大值为 100
  - `name` (`string`)
- **Response** (`RespData.data`): `RespPage<MerchantResponse>`

#### `POST /app-api/merchants` — 创建商户
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Body** (`application/json`, 必填): `MerchantCreateRequest`
- **Response** (`RespData.data`): `string (int64)`

#### `GET /app-api/merchants/{id}` — 获取商户详情
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `MerchantResponse`

#### `PUT /app-api/merchants/{id}` — 更新商户
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Body** (`application/json`, 必填): `MerchantUpdateRequest`
- **Response** (`RespData.data`): `boolean`

#### `DELETE /app-api/merchants/{id}` — 删除商户
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Path 参数**: `id*` (`string (int64)`)
- **Response** (`RespData.data`): `boolean`

#### `GET /app-api/merchants/by-slug/{slug}` — 根据 slug 获取商户
- **请求说明**: 免 `x-merchant-id`（建议不传，避免带入跨租户残留值）
- **Path 参数**: `slug*` (`string`)
- **Response** (`RespData.data`): `MerchantResponse`

#### `GET /app-api/merchants/tenant-counts` — 按租户统计商户数量
- **请求说明**: 租户级接口（无需 `x-merchant-id`，建议不传以避免带入残留商户头）
- **Query 参数**: `tenantCodes` (`string[]`, repeat-key)
- **Response** (`RespData.data`): `TenantMerchantCountResponse[]`

## 数据模型（Schemas）

> 字段名后带 `*` 表示必填（required）。未在本节列出的嵌套类型位于 [common-schemas.md](common-schemas.md)。

#### `AccountProfileUpdateRequest`
账户页合并保存请求体。 firstName / lastName 同步到 IAM；language / timeZone 写本地偏好。 四项均可空：可空项不传则不改（偏好按「null 不覆盖」处理）。
- `firstName` (`string`): 长度: [0, 64]；名，同步到 IAM；不传则不改
- `lastName` (`string`): 长度: [0, 64]；姓，同步到 IAM；不传则不改
- `language` (`string`): 长度: [0, 16]；界面语言偏好，IETF BCP 47 标签，如 zh-CN / en-US；不传则不改
- `timeZone` (`string`): 长度: [0, 64]；时区偏好，须为 IANA 名，如 Asia/Shanghai（不收 +08:00、GMT+8 这类偏移写法）；空串表示跟随浏览器；不传则不改

#### `FavoriteMenuResponse`
- `menuKeys` (`string[]`): 收藏的菜单键，按显示顺序；没有收藏时为空数组

#### `FavoriteMenuUpdateRequest`
整体替换常用功能请求体：收藏、取消收藏、调整顺序都传完整列表。
- `menuKeys*` (`string[]`): 收藏的菜单键，按显示顺序；菜单键是去掉商户段的页面路径，如 /sales-orders。传空数组表示清空

#### `IamPermissionResponse`
- `id` (`string`)
- `name` (`string`)
- `title` (`string`)
- `parentId` (`string`)
- `app` (`string`)
- `group` (`string`)
- `remark` (`string`)

#### `IamRoleCreateRequest`
- `name*` (`string`): 长度: [0, 64]；长度上限是身份服务实测的列宽（按字符算），超了它只报笼统的数据库异常。
- `description` (`string`): 长度: [0, 255]
- `permissionIds` (`string (int64)[]`): 可选。带上时与角色一起创建，省掉再建完单独写一次权限；不带就建一个没有 OMS 权限的角色。
- `pluginAccess` (`PluginAccessGrantRequest[]`): 可选。带上时与角色一起写入应用授权；不带就建一个看不到任何已装应用的角色。

#### `IamRoleHolderResponse`
- `id` (`string`)
- `userName` (`string`)
- `firstName` (`string`)
- `lastName` (`string`)

#### `IamRoleOmsPermissionSummaryResponse`
- `roleId` (`string`): 角色编号，字符串形式
- `readCount` (`int32`): OMS 权限目录里的读权限数量
- `writeCount` (`int32`): OMS 权限目录里的写权限数量

#### `IamRolePermissionsRequest`
- `permissionIds*` (`string (int64)[]`): 空列表表示清空该角色的全部 OMS 权限；缺字段直接拒绝，不当成清空。

#### `IamRolePluginAccessRequest`
- `grants*` (`PluginAccessGrantRequest[]`): 空列表表示清空该角色的全部应用授权；缺字段直接拒绝，不当成清空。

#### `IamRoleResponse`
- `id` (`string`)
- `name` (`string`)
- `description` (`string`)
- `roleType` (`string`)
- `isDefault` (`boolean`): 必须用包装类型：基本类型 boolean 会让 JSON 字段名变成 default
- `createdAt` (`string`): IAM 返回的 ISO 时间文本，原样透传，例：2024-11-20T06:07:18.000+00:00

#### `IamUserCreateRequest`
- `userName*` (`string`): 长度: [0, 40]；身份服务删号时在用户名后追加 24 个字符的删除标记，列宽 64：超过 40 个字符的账号建得出来却删不掉。
- `rawPassword` (`string`): 长度: [0, 128]
- `firstName` (`string`): 长度: [0, 64]
- `lastName` (`string`): 长度: [0, 64]
- `email` (`string`): 长度: [0, 256]
- `contactNumber` (`string`): 长度: [0, 64]
- `employeeCode` (`string`): 长度: [0, 64]
- `roleIds` (`string (int64)[]`)
- `merchantIds` (`string (int64)[]`)

#### `IamUserMerchantsRequest`
- `merchantIds*` (`string (int64)[]`): 空列表表示清空该用户的全部商户授权；缺字段直接拒绝，不当成清空。

#### `IamUserOmsAuthorizationRequest`
- `authorized*` (`boolean`)

#### `IamUserResetPasswordRequest`
- `newPassword*` (`string`): 长度: [0, 128]

#### `IamUserResponse`
- `id` (`string`)
- `userName` (`string`)
- `firstName` (`string`)
- `lastName` (`string`)
- `email` (`string`)
- `contactNumber` (`string`)
- `employeeCode` (`string`)
- `status` (`string`)
- `userType` (`int32`): 用户类型：0 内部 / 1 外部；IAM 没返回时为 null
- `roleIds` (`string[]`): 角色编号，字符串形式
- `omsAuthorized` (`boolean`)
- `multiTenant` (`boolean`): 此人还属于其他租户：删除改为移出本租户，改资料、重置密码、启用停用不可用

#### `IamUserRolesRequest`
- `roleIds*` (`string (int64)[]`): 身份服务要求用户至少保留一个角色，空列表它会拒绝，这里先拦下。要撤销 OMS 使用权，清空商户授权。

#### `IamUserStatusRequest`
- `active*` (`boolean`)

#### `IamUserUpdateRequest`
- `firstName` (`string`): 长度: [0, 64]
- `lastName` (`string`): 长度: [0, 64]
- `email` (`string`): 长度: [0, 256]
- `contactNumber` (`string`): 长度: [0, 64]
- `employeeCode` (`string`): 长度: [0, 64]

#### `InstallationAccessResponse`
- `installationCode` (`string`): 安装实例对外编码
- `accessLevel` (`string`): 访问级别：READ 只读 / WRITE 读写（含读）

#### `MerchantCreateRequest`
- `name*` (`string`): 商户名称
- `slug*` (`string`): 长度: [2, 64]；格式: `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$`；URL 标识，仅允许小写字母、数字、连字符
- `defaultLocale` (`string`): 格式: `^(en|zh-CN)$`；商户默认语言，未传时保持历史英文默认行为。

#### `MerchantResponse`
- `id` (`string (int64)`)
- `name` (`string`): 商户名称
- `slug` (`string`): URL 标识，仅小写字母、数字与连字符
- `defaultLocale` (`string`): 商户默认语言：en / zh-CN
- `createTime` (`string (date-time)`): 记录创建时间
- `updateTime` (`string (date-time)`): 记录最后更新时间

#### `MerchantStatsResponse`
- `merchantId` (`string`): 商户编号，固定按字符串输出：框架只把超出前端安全整数的 Long 转成字符串，小编号仍会是数字
- `authorizedUserCount` (`int64 (number | string)`): 被授权访问该商户的用户数
- `orderCount30d` (`int64 (number | string)`): 近 30 天下单的订单数，不看状态
- `lastOrderAt` (`string (date-time)`): 最近一笔订单的下单时间，没有订单时为 null
- `channelCount` (`int64 (number | string)`): 销售渠道数，不含系统内置的手工建单渠道
- `warehouseCount` (`int64 (number | string)`): 仓库数，全部类型、全部状态
- `productCount` (`int64 (number | string)`): 商品数，全部状态

#### `MerchantUpdateRequest`
- `name` (`string`): 商户名称；`null` 表示不修改（PATCH 二态语义，仅非 null 才覆盖）。
- `defaultLocale` (`string`): 格式: `^(en|zh-CN)$`；商户默认语言；`null` 表示不修改。

#### `MyMerchantResponse`
- `id` (`string (int64)`): 商户 ID
- `name` (`string`): 商户名称
- `slug` (`string`): URL 标识，仅小写字母、数字与连字符

#### `PluginAccessGrantRequest`
- `pluginCode*` (`string`): 插件代码
- `accessLevel*` (`string`): 格式: `READ|WRITE`；访问级别：READ 只读 / WRITE 读写（含读）

#### `PluginAccessResponse`
- `pluginCode` (`string`): 插件代码
- `accessLevel` (`string`): 访问级别：READ 只读 / WRITE 读写（含读）

#### `PluginOptionResponse`
- `pluginCode` (`string`): 插件代码，前端据此取插件图标
- `pluginName` (`map<string, string>`): 插件多语言名称；插件目录行缺失时为 null

#### `TenantMerchantCountResponse`
- `tenantCode` (`string`): 租户编码
- `count` (`int64 (number | string)`)

#### `UserInvitationAcceptResponse`
- `tenantId` (`string`): 已加入的租户编码，前端据此跳到该租户

#### `UserInvitationCreateRequest`
- `email*` (`string`): 长度: [0, 256]；被邀请人邮箱，只有登录账号邮箱与之相同的人能接受
- `roleIds` (`string (int64)[]`): 接受后在本租户授予的角色；不传或为空表示沿用 IAM 加入租户时给的默认角色
- `merchantIds` (`string (int64)[]`): 接受后授予的商户；不传或为空表示不授予商户
- `sendEmail` (`boolean`): 是否同时给被邀请人发邀请邮件，默认不发

#### `UserInvitationCreateResponse`
- `invitation` (`UserInvitationResponse`)
- `token` (`string`): 链接 token，只在创建时返回这一次；邀请链接为 `/invite/{token}`
- `emailSent` (`boolean`): 是否已安排发送邀请邮件

#### `UserInvitationPreviewResponse`
- `tenantId` (`string`): 邀请方租户编码
- `tenantName` (`string`): 邀请方租户名称，可能为空
- `inviterName` (`string`)
- `email` (`string`): 邀请发给的邮箱
- `emailMatches` (`boolean`): 当前登录账号的邮箱是否与邀请邮箱相同
- `status` (`string`): PENDING 可接受 / EXPIRED 已过期 / ACCEPTED 已被当前账号接受 / INVALID 已失效
- `expiresAt` (`string (date-time)`): 过期时刻（UTC）

#### `UserInvitationResponse`
- `id` (`string`)
- `email` (`string`)
- `roleIds` (`string[]`): 角色编号，字符串形式
- `merchantIds` (`string[]`): 商户编号，字符串形式
- `status` (`string`): PENDING 待接受 / EXPIRED 已过期 / ACCEPTED 已接受 / REVOKED 已撤销 / SUPERSEDED 被新邀请取代
- `expiresAt` (`string (date-time)`): 过期时刻（UTC）
- `inviterName` (`string`)
- `createdAt` (`string (date-time)`)
- `acceptedAt` (`string (date-time)`): 接受时刻（UTC），未接受为空

#### `UserPreferenceResponse`
- `language` (`string`): 界面语言偏好，IETF BCP 47 标签，如 zh-CN / en-US
- `timeZone` (`string`): 时区偏好，IANA 名，如 Asia/Shanghai

#### `UserPreferenceUpdateRequest`
更新用户偏好请求体。 language / timeZone 均可空：切换语言下拉只传 language，不传的项保留原值。
- `language` (`string`): 长度: [0, 16]；界面语言偏好，IETF BCP 47 标签，如 zh-CN / en-US；不传则保留原值
- `timeZone` (`string`): 长度: [0, 64]；时区偏好，须为 IANA 名，如 Asia/Shanghai（不收 +08:00、GMT+8 这类偏移写法）；空串表示跟随浏览器；不传则保留原值
