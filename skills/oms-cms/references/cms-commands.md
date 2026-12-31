# CMS 命令与回查示例

工作台的 `oms_cli` 每次接收一个对象。`args` 从资源名开始，所有参数和 ID 都用字符串。宿主提供身份及服务地址。以下 ID 只用于演示，调用时替换为已核实的值。独立终端使用获授权的 OMS CLI 上下文，核对租户和商户后在资源命令前加 `oms`。不要从工作台改走终端绕过限制。

## 选商户、选稿和账号

先执行 `{"args":["my-merchants","list"]}`。候选分多页时用 `--page`、`--size` 继续查。商户 `id` 放在外层 `merchantId`。账号、内容及任务 ID 都属于该商户，不能混用。

```json
{"merchantId":"42","args":["cms","content-list","--keyword","促销","--page","1","--size","10"]}
```

```json
{"merchantId":"42","args":["cms","content-get","123"]}
```

```json
{"merchantId":"42","args":["cms","revisions","123"]}
```

```json
{"merchantId":"42","args":["cms","accounts"]}
```

- 列表可按标题筛选。详情的 `id` 为内容 ID，`revisionId` 对应版本列表中某一项的 `id`。指定版本未返回或媒体不完整时停止，不换成最新版本。
- 账号展示 `platform`、`displayName` 和 `id`。发布时核对 `status=CONNECTED`、`publishingEnabled=true` 及账号授权范围。排除 `scopeEligible=false` 的账号。视频还要求 `canPublishVideo=true`。逐个核对目标，不根据分析数据或账号名称推断可发布。
- 若没有访问权限、GTM 配置异常或服务不可用，告知用户当前步骤及原因。不要改用旧服务、其他商户或其他凭据。

## 素材与草稿

仅在宿主提供写入能力且用户要求保存时执行。下列命令与所有视频命令均使用相同的 `merchantId` 和 `args` 结构。`--data` 的值是一个序列化后的 JSON 字符串。

| 目的 | 资源命令 | 要点 |
| --- | --- | --- |
| 上传图片 | `cms-media upload <file> --yes` | 按用户选定顺序逐张上传原图。支持 JPG、PNG，单张最大 5 MiB。 |
| 上传配音 | `cms-media upload-audio <file> --yes` | WAV、MP3 或 M4A，最大 20 MiB。 |
| 新建草稿 | `cms content-create --data <json>` | 提供 `title`、`body` 和有序的 `fileIds`。纯文字传空数组。 |
| 修改草稿 | `cms content-update <contentId> --data <json>` | 另带回读的整数 `version`。发生冲突先重新读取，不覆盖。 |

工作台优先用已授权的工作区相对路径，CLI 也支持可访问的文件网址或 base64。保留素材与实际 `fileId` 的对应关系，不用同名文件或商品外链替代。标题必填，最多 200 字符，正文最多 10,000 字符，图片最多四张。正文与附件不能同时为空。

上传或保存结果不明时先核对已有数据，不能自动重传或新建。已保存但回读失败时用 `error.data.contentId` 查详情。保存成功只说明有草稿，不代表已发布。

## 视频生成

1. 查询 `cms-video capabilities`。仅在支持生成且用户明确同意后保存独立渲染请求键，并调用一次 `cms-video create --data <json>`。
2. 提交 `requestKey`、`title`、`body`、`renderSpec`。规格含 `creationMode`、当前商户对应 `modes[creationMode].model`、布尔值 `generateAudio`（AIOP 表示保留成片声音） 和一个场景的 `scenes`。场景填写 `motion`、`durationSeconds` 和 `fileId`。文生视频用 `TEXT` 和 `fileId=null`。AIOP 会先根据描述生成首帧，进度为 `GENERATING_FIRST_FRAME`，此时继续等待原任务。单图用 `IMAGE` 和原商户一张图片的 ID。`output` 固定 24 fps。LTX 取 6 至 20 秒偶数、描述最多 5000 字符，按横竖方向传 720×1280 或 1080×1920 的像素。AIOP 取 1 至 60 秒整数、描述最多 20000 字符，按 `output.ratio`（auto、16:9、9:16、1:1、4:3、3:4）和 `output.resolution`（auto、480p、720p、1080p）传参。用户未指定时用 auto、auto、15 秒。超过 15 秒自动分段，原片及成片仍各限 50 MiB。
3. 用 `cms-video status <jobId>` 查进度，或用 `cms-video history` 查历史。创建超时用 `cms-video by-request-key --request-key <渲染键>` 找回，不使用发布键。`canRetry=true` 且用户同意时可用 `cms-video retry <jobId> --yes`。`retryAction=REGENERATE` 需告知会消耗额度，明确确认后执行 `cms-video retry <jobId> --regenerate <generationNo> --yes`。申请重开超时先回查轮次，提交未知时禁止重发。
4. `READY_TO_APPLY` 时先预览，用户同意后用 `cms-video apply <jobId> --data '{}' --yes` 新建草稿。回读成功保存的版本后另走 [确认与结果流程](confirmation-flow.md)。

## 查发布结果

已有任务 ID 时直接查详情。有原发布请求键时先取各账号的任务 ID。只有内容 ID 时查询该内容的历史记录，再按账号、版本与时间消除歧义。以下是三种查询入口，不必全部执行。

```json
{"merchantId":"42","args":["cms","publication-get","777"]}
```

```json
{"merchantId":"42","args":["cms","publication-by-request-key","--request-key","original-publish-key"]}
```

```json
{"merchantId":"42","args":["cms","publication-list","--content-id","123","--size","10"]}
```

逐项核对 `contentId`、`revisionId`、`accountId`，用 `platform`、`accountDisplayName`、`status`、`error` 和 `externalPostUrl` 回答。回查无结果时标记待核对，不以新请求替代原任务。
