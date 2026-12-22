# 传文件：路径、网址、base64、管道

所有传文件的命令共用一套写法，自动识别给的是哪一种，不需要额外选项。

## 第 1 节 四种写法

```bash
oms catalog-media upload ./a.png --yes                                  # 本机路径
oms catalog-media upload 'https://example.com/a.png?token=abc' --yes    # 网址，整段加引号
oms catalog-media upload 'data:image/png;base64,iVBORw0…' --yes         # base64，不带 data: 开头也可以
cat a.b64 | oms catalog-media upload - --yes                            # 管道，原文件或 base64 文本都可以
```

| 写法 | 适合 | 注意 |
|---|---|---|
| 路径 | 文件已经在运行命令的机器上 | 内置助手只能用工作区里的相对路径 |
| 网址 | 生成服务给了下载链接 | 链接要能直接打开文件。下载时不带 OMS 登录信息，要登录才能看的链接请先下载成文件 |
| base64 | 生成接口直接返回了内容 | 由程序原样传递，模型不要自己抄写。命令行单个参数有长度上限，原文件超过约 96 KB 就改用管道或文件 |
| 管道 `-` | 内容较大，或上一个程序直接输出文件 | 一次命令只能用一次。内置助手的 `oms_cli` 没有管道，改用工作区文件 |

`--data` 里的 `file` 字段接受路径、网址和 base64，不接受 `-`。内容太大时让整段 JSON 走管道：`--data -`。

## 第 2 节 命令、类型和大小

| 用途 | 命令 | 类型和单个文件上限 |
|---|---|---|
| 商品图片 | `catalog-media upload <file>` | JPG、PNG、WebP，5 MiB |
| 内容发布图片 | `cms-media upload <file>` | JPG、PNG，5 MiB |
| 内容发布配音 | `cms-media upload-audio <file>` | WAV、MP3、M4A，20 MiB |
| 账单、收款单、付款单附件 | `files upload <file>` | PDF、JPG、PNG、WebP，10 MiB |
| 销售订单附件、面单 | `sales-orders attachment add`、`attachment add-labels` 的 `file` | PDF，10 MiB |
| 出库单附件、面单 | `outbound-orders create`、`label upload` 的 `file`，`attachment add --file` | PDF，10 MiB |
| 运单面单 | `shipping-orders label upload` 的 `file` | PDF，10 MiB |
| 出库、入库导入 | `outbound-orders import --preview`、`inbound-orders import --preview` | XLSX、XLS，20 MiB；出库另收 PDF 附件，10 MiB |
| 客户、零售商货号导入 | `customers import-excel --workbook`、`retailers sku-mappings import --workbook` | XLSX、XLS，20 MiB |

- 类型按内容判断。后缀写错时改正后再上传，例如内容是 PNG 的 `a.jpg` 会存成 `a.png`。其他类型一律拒绝，不做格式转换。
- 来源没有文件名时自动起名。要指定就用 `--filename <名字>`，`--data` 里写在 `file` 旁边的 `fileName`。
- 出库导入的 Excel 按文件名引用 PDF，用网址或 base64 时写成 `--attachment '文件名.pdf=<网址或 base64>'`。
- `--dry-run` 检查文件并显示 `sha256`，给网址时会真的下载，但不向 OMS 发送任何内容。只有 `retailers sku-mappings import --dry-run` 不读文件，要检查内容用 `--preview`。带 `<file>` 的上传命令可加 `--sha256 <摘要>`，内容变了会拒绝上传。

## 第 3 节 把生成的图片用到业务里

先上传，再用返回值做后面的步骤。不要把生成服务给的链接直接填进商品，那类链接常常很快失效。

| 上传命令 | 返回值 | 填到哪里 |
|---|---|---|
| `catalog-media upload` | `accessUrl` | 商品 `imageUrls`、SKU `defaultImageUrl`、渠道草稿图片 |
| `cms-media upload` | `fileId` | 图文草稿 `fileIds`、视频镜头 `fileId` |
| `files upload` | `fileId` | 账单、收款单、付款单的 `attachmentFileIds` |

- `accessUrl` 同时返回 `permanent`。为 `true` 表示地址长期有效；为 `false` 时如实告诉用户，不承诺永久可用。
- 上传成功后保留返回值。后面的步骤失败时用同一个值重试，不重新上传。
- WebP 可以存进商品资料。要发布到 Amazon 时改用 JPG 或 PNG，Amazon 可能拒收 WebP。

内置助手里，用户在对话中上传的文件在 `uploads/` 下，`generate_image` 生成的图片默认在 `images/` 下，直接用相对路径上传，不用转成 base64，也不让用户下载后重传：

```text
oms_cli({"args":["catalog-media","upload","images/shoe.png","--yes"]})
```

## 第 4 节 失败处理

| 提示 | 原因和处理 |
|---|---|
| `Cannot download …` | 链接过期、要登录或连不上。请用户换链接或给文件 |
| `Select … with matching content` | 内容不是支持的类型。给网址时，多半是打开了网页而不是文件本身 |
| `Argument list too long` 或 `Maximum call stack size exceeded` | base64 超过了单个参数的长度上限，改用管道或文件。提示里还有 `Request failed` 时，文件可能已经传上去，按结果未知处理 |
| `damaged or cut off` | base64 不完整。改用管道或文件，不要手工补 |
| `private network address` | 内置助手不访问内网地址，请用户给公网链接或上传文件 |
| `give the real file name` | 从内容看不出是不是 Excel、M4A 或 MP3，用 `--filename` 或 `fileName` 给出带后缀的真实文件名 |
| 没有 `files upload` 命令，或网址被当成文件路径 | 外部命令行工具版本太旧，先执行 `npm install -g @obsidian-oms/cli@latest` |

上传没有防重复保证。超时或没有拿到有效返回值时，如实说明结果未知，不自动重传。
