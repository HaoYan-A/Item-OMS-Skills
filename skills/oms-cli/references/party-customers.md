# 客户页面

本分册覆盖商户侧「客户」页面：档案、联系人、地址、地区选择，以及 Excel 和已安装渠道应用导入。所有命令使用当前登录用户、租户和商户，不需要平台权限或插件凭据。ID 保持字符串。

## 第 1 节 找客户和查看详情

```bash
oms customers list --keyword ACME --type company --status active --size 10
oms customers get <customer-id>
oms customers contacts <customer-id> --size 10
oms customers addresses <customer-id> --size 10
oms customers regions --size 20
oms customers region-provinces --country US --size 20
oms customers region-cities --country US --region CA --size 20
```

`get` 返回档案及关联的 `contacts`、`addresses`；`--section contacts` / `--section addresses` 可分页，`--fields` 可选择字段。客户列表的 `type` 是 `individual/company`，`status` 是 `active/inactive`。地区命令的国家、省州编码应从上一级实际结果复制；不要按显示名称猜编码。

## 第 2 节 档案新增、更新、删除

先实际读取输入合同，再展示目标和变更预览。所有写命令均支持 `--preview`、`--dry-run` 和 `--yes`：预览读取当前数据，dry-run 离线展示请求计划，`--yes` 仅是 CLI 执行确认，不代替用户授权。

```bash
oms customers input-schema
oms customers input-schema create
oms customers input-schema update --summary
oms customers input-schema payment-term
oms customers create --data '{"name":"ACME","type":"company","email":"buyer@example.com","paymentTermId":"2070000000000000001","salesRep":"Alice Chen"}' --preview
oms customers create --data '{"name":"ACME","type":"company","email":"buyer@example.com","paymentTermId":"2070000000000000001","salesRep":"Alice Chen"}' --yes
oms customers update <customer-id> --data '{"phone":"+1-555-0100","salesRep":"Bob Lee","note":""}' --preview
oms customers update <customer-id> --data '{"phone":"+1-555-0100","salesRep":"Bob Lee","note":""}' --yes
oms customers payment-term <customer-id> --data '{"paymentTermId":"2070000000000000001"}' --preview
oms customers payment-term <customer-id> --data '{"paymentTermId":null}' --yes
oms customers delete <customer-id> --preview
oms customers delete <customer-id> --yes
```

`create` 默认 `type=individual`、`status=active`，可一并传入默认账期 `paymentTermId`（取自 `oms payment-terms list`，见[账期](payment-terms.md)）和默认销售代表 `salesRep`（最长 128 字符，手工建销售单不传时按它补上）。`update` 先读取档案，只修改输入中明确给出的字段，保留其余可写字段；`salesRep` 等可选文字字段用 `""` 清空，不接受 `null`，因为该接口不会按 `null` 清空数据库。`update` 不接受也不修改 `paymentTermId`；建档后设置或清空默认账期统一使用 `customers payment-term <customer-id>`，传 `{"paymentTermId":"<term-id>"}` 设置，显式传 `{"paymentTermId":null}` 清空。`code`、外部来源身份、创建时间等只读字段不能回填到写入体；不要把完整查询结果当作输入。删除客户同时删除其联系人和地址，预览会展示这些关联数据。

保存后会回读真实记录；回读失败时输出 `accepted:true`、原始结果和 `readbackError`，表示写入请求已返回，但新状态尚未核实。`accepted:false` 不能解释为完成。接口没有乐观锁版本参数，预览只代表读取时的状态。

## 第 3 节 联系人和地址

```bash
oms customers input-schema contact-create
oms customers input-schema contact-update
oms customers contact-create <customer-id> --data '{"name":"Alice","email":"alice@example.com","role":"PURCHASER"}' --preview
oms customers contact-create <customer-id> --data '{"name":"Alice","email":"alice@example.com","role":"PURCHASER"}' --yes
oms customers contact-update <customer-id> --contact <contact-id> --data '{"title":"Purchasing Manager"}' --preview
oms customers contact-primary <customer-id> --contact <contact-id> --preview
oms customers contact-primary <customer-id> --contact <contact-id> --yes
oms customers contact-delete <customer-id> --contact <contact-id> --preview
oms customers contact-delete <customer-id> --contact <contact-id> --yes
```

联系人字段包括 `name/title/department/email/phone/mobile/role/isPrimary/status/note`。创建默认 `role=OTHER`、`status=ACTIVE`、`isPrimary=false`，role/status 和 Web 表单一样为文字字段；`role` 为 `FINANCE` 或 `BILLING` 的联系人用于发票默认收件人邮箱。`contact-primary` 会取消其他联系人的主联系人标记。也可在 create/update 中传 `isPrimary:true`；要取消当前标记，使用 `contact-update --data '{"isPrimary":false}'`。更新保留省略字段。

```bash
oms customers input-schema address-create
oms customers input-schema address-update
oms customers address-create <customer-id> --data '{"label":"LA Warehouse","recipientName":"Alice","countryCode":"US","province":"California","city":"Los Angeles","street1":"123 Test Street","postalCode":"90001"}' --preview
oms customers address-create <customer-id> --data '{"label":"LA Warehouse","recipientName":"Alice","countryCode":"US","province":"California","city":"Los Angeles","street1":"123 Test Street","postalCode":"90001"}' --yes
oms customers address-update <customer-id> --address <address-id> --data '{"street2":"Suite 100"}' --preview
oms customers address-default-shipping <customer-id> --address <address-id> --preview
oms customers address-default-shipping <customer-id> --address <address-id> --yes
oms customers address-default-billing <customer-id> --address <address-id> --preview
oms customers address-default-billing <customer-id> --address <address-id> --yes
oms customers address-delete <customer-id> --address <address-id> --preview
oms customers address-delete <customer-id> --address <address-id> --yes
```

地址字段包括 `type/label/recipientName/phone/countryCode/province/city/district/street1/street2/postalCode/isDefaultShipping/isDefaultBilling/status/note`。创建默认 `type=SHIPPING`、`status=ACTIVE`、两个默认标记为 false。收货默认和账单默认互相独立；设为 true 会取消其他地址的同类默认标记，显式 false 可取消当前标记。预览包含受到默认切换影响的其他记录。

## 第 4 节 Excel 导入

```bash
oms customers input-schema import-excel
oms customers import-excel --workbook customers.xlsx --preview
oms customers import-excel --workbook customers.xlsx --data '{"decisions":[{"rowNumber":3,"action":"OVERWRITE"},{"rowNumber":5,"action":"SKIP"}]}' --preview
oms customers import-excel --workbook customers.xlsx --data '{"decisions":[{"rowNumber":3,"action":"OVERWRITE"},{"rowNumber":5,"action":"SKIP"}]}' --yes
```

也支持 `--data '{"file":"customers.xlsx","decisions":[]}'`。工作簿可以是路径、网址或 base64，见 [传文件](file-sources.md)；内置助手的路径必须相对工作区。使用真实的 XLSX/XLS 工作簿，CLI 上限 20 MiB。dry-run 会读取并校验选中的文件、显示大小及 SHA-256，不向 OMS 发请求，也不证明表内业务数据可用。

导入复用 Web 的服务端 multipart 接口，不把工作簿改写成另一种数据。首个工作表的第一行必须包含 `name`；其他支持的表头为 `type,status,email,phone,companyName,taxId,country,province,city,street,postalCode,note,displayName,legalName,website,source,lifecycleStage,defaultCurrency,language,timezone`。表头大小写须与这些字段一致，空行忽略。不要在工作簿中加 `parentCustomerId`、联系人或地址表字段并声称能导入。

`--preview` 返回 `previewResult.total/toCreate/conflicts/errors`、工作簿哈希和最终逐行决定。查重在当前商户内先匹配邮箱，再匹配电话；`rowNumber` 是包含表头的工作表行号，第一条数据从 2 开始。每个当前冲突行只能选择一次 `SKIP` 或 `OVERWRITE`，未选择的默认 SKIP。覆盖只影响 Excel 实际填写的列，空单元格不会清空已有资料。

正式执行会以读取的同一份文件字节重新试算，再提交这些逐行决定；过期或不属于当前冲突的决定会被拒绝。服务端执行时再次按最新数据查重，并逐行独立提交，同文件前后重复行也会受到默认 SKIP 规则影响。最终必须按真实 `result.created/updated/skipped/failed/errors` 报告：`outcome=partial_failure` 表示部分行失败，不能把 HTTP 成功说成整批成功。`outcome=unknown` 或导入请求丢失响应时，先按邮箱、电话及客户资料核实，不自动重传整批。

## 第 5 节 从已安装渠道应用导入

```bash
oms customers import-sources --size 10
oms customers import-customers --installation <installation-code> --search Alice --limit 10
oms customers import-customers --installation <installation-code> --cursor '<returned-cursor>' --limit 10
oms customers input-schema import-plugin
oms customers import-plugin --data '{"installationCode":"<installation-code>","customerIds":["<external-customer-id>"]}' --preview
oms customers import-plugin --data '{"installationCode":"<installation-code>","customerIds":["<external-customer-id>"]}' --yes
```

来源只能从当前商户服务端安装目录选择：已安装、Web 有 customers 菜单、已有经过核对的客户端点的系统应用。目前支持 Shopify 和 Shopline。自建应用、待配置或卸载的安装不能作为来源；输出只展示来源必要信息，不输出 setup URL 或配置。不得向用户索取插件密钥、平台 token、URL 或自定义请求头。

CLI 复用 Web 的安装入口 URL 和固定 `/api/installations/{installationCode}/customers` 业务路径，拒绝带凭据、查询串、片段的入口，以及远程明文 HTTP，并禁止请求重定向。本地开发仅在 OMS 本身也位于 loopback 时允许插件 loopback HTTP。安装身份及入口每次由服务器重新查询，输入不能覆盖。

插件分页保持真实响应：Shopify 客户在 `nodes`，下一页取 `pageInfo.endCursor`；Shopline 客户在 `items`，下一页取 `pageInfo.nextPageInfo`。两者均把游标传给 `--cursor`，CLI 自动转换实际接口字段。按需 `--section nodes` 或 `--section items` 查看本次响应中的客户；外部结果没有 OMS 总数，不用 `--page/--size` 伪装翻页。

从返回客户中复制 `externalCustomerId`（若存在）或 `id`，按页面每次最多选择 20 个不同客户，超过 20 个需要分批；不按猜测的分页范围导入。预览会按外部 ID 核对每位选中客户。每批最多并发请求四位客户，回执保持输入顺序。执行时逐条调用已安装插件的 `import-to-oms` 接口，不直接调用要求插件身份的 OMS inbound API。

结果按每条 `status/code/message` 说明：`CREATED` 新增、`UPDATED` 更新、`DUPLICATE` 无变化、`STALE_IGNORED` 保留较新或无法比较更新时间的 OMS 资料、`CONFLICT/FAILED` 失败。汇总 `counts` 同时区分 `failed` 与 `unknown`；丢失响应、服务端 5xx 或不能识别的响应归入未知，不自动重试。`outcome=partial_failure` 或 `unknown` 都不能报告全部导入成功。
