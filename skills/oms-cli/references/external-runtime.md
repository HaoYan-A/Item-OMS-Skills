# 外部运行接入与保持登录

## 第 1 节 分发技能不等于安装运行环境

内置 OMS AI 工作台（Native）已经预装并运行 CLI，通过宿主注入身份的 `oms_cli` 工具执行，不需要安装 Node 或 CLI，也不需要重复登录。只有外部宿主（如 Claude Code、Cursor、Codex 或本地终端）提供独立 Bash/shell 执行环境时，才适用本分册的直接 CLI 模式。

加载 Skill 不会自动安装 CLI，也不证明宿主已具备命令执行、持久目录、私密终端或登录条件；这些须由使用环境实际满足：

- **公共 npm 安装（推荐）**：要求 Node >= 20.10：

  ```bash
  npm install -g @obsidian-oms/cli@latest
  oms --version
  ```

- **源码构建（仓库内开发）**：在可信代码检出的 `cli/` 目录执行 `pnpm install --ignore-workspace --frozen-lockfile`、`pnpm build`、`pnpm link --global`，或运行 `node <CLI目录>/bin/oms.js`。

这些属于宿主准备工作，不让 Skill 自行安装软件或修改宿主运行环境。

## 第 2 节 直接 CLI 模式的宿主隔离与首次用户登录

Native-hosted 模式不执行本节的 CLI 登录流程：用户登录、租户、商户和 token 由 Native 会话注入；只需确认当前会话提供 `oms_cli`。

直接 CLI 模式下，`OMS_CONFIG` 可选，不要求用户手动填写。目录选择优先级为 `--config` > `OMS_CONFIG` > `$XDG_CONFIG_HOME/oms` > `~/.config/oms`。Agent 沿用已有配置；宿主已提供每位用户独立、可写、跨会话持久的 HOME 时，直接使用默认目录，CLI 保存登录态时会自动创建目录，无须 Agent 每次新建或更换路径。只有默认 HOME 非持久或多人共享时，才由可信宿主按用户绑定持久 `OMS_CONFIG`，不能让模型按聊天输入拼路径代替访问隔离。

`config.yaml`、`credentials.json` 均在选定目录，profile 内保存 token 与默认租户/商户。不能让多个用户共用 `credentials.json`、共用登录会话，或把它放入 Git、Skill 包、聊天附件和公共日志。宿主需限制文件/备份访问，不能仅依赖 CLI 的 `0600` 文件权限替代平台隔离。容器的临时 HOME 不保证重启后仍在，是否持久挂载须核实。

用户或管理员在受保护环境中预配 `OMS_IAM_CLIENT_ID`、`OMS_IAM_CLIENT_SECRET`、`OMS_PROFILE`；Client Secret 用密钥字段注入，不放入对话或模型可读的普通配置。内置 profile 仅 `staging`/`dev`，不含 secret。

例如预先配置 `OMS_PROFILE=staging`，然后在当前用户的私密终端执行；使用默认目录时不用设置 `OMS_CONFIG`：

```bash
oms --profile "$OMS_PROFILE" auth login
```

### 本机与远程执行的区别

- **同机终端**：`auth login` 在 CLI 所在主机启动 `127.0.0.1:<端口>` loopback 回调；浏览器必须能到达该回调。
- **远程平台**：用户本机浏览器的 `127.0.0.1` 不会自动回到远程 CLI。不要承诺点击授权链接即可回调远程任务，也不临时公开回调端口或新增登录 API。
- **手工模式**：只有宿主提供当前用户可私密使用的交互终端，且 IAM 允许对应 redirect URI 时，才可在该终端执行 `oms --profile "$OMS_PROFILE" auth login --manual`。用户直接在终端粘贴回调 URL/code，不经过聊天、表单、Agent 工具结果或日志。`--manual` 需要交互输入，不能通过 `--no-input` 或普通非交互 Bash 自动完成；不是 Device Code 流程。
- **没有安全交互通道**：报告「外部 CLI 首次登录条件未具备」，停在说明/分析；不向聊天索要 code、回调 URL、token、secret，不复制别人的凭据，不假造登录成功。

登录完成后，用户在同一 `OMS_CONFIG` / profile 下选择真实上下文。保留已有上下文，除非用户明确要求切换；切租户会清空商户：

```bash
oms --profile "$OMS_PROFILE" tenant list
oms --profile "$OMS_PROFILE" context set-tenant <tenant-code>
oms --profile "$OMS_PROFILE" --output json merchants list --size 10
oms --profile "$OMS_PROFILE" context set-merchant <merchant-slug-or-id>
oms --profile "$OMS_PROFILE" context show
```

## 第 3 节 保持登录与只读核验

后续任务沿用同一用户的配置目录（默认目录或已配置的 `OMS_CONFIG`）与固定 profile，无须每次重新登录；不为每个任务随机创建临时目录。CLI 在请求前接近过期时自动使用 refresh token，遇 401 再兜底刷新一次；目录需可写以保存更新后的凭据。刷新失败、会话撤销或 refresh token 不再可用时，由用户在私密终端重新登录；不保证永不过期。用户退出执行 `oms --profile "$OMS_PROFILE" auth logout`，只清除当前 profile 本地凭据，不宣称撤销所有远端会话。

任务结束不会自动删除配置目录，也不应由 Agent 自动 logout 或清理：否则会丢失可复用登录态。显式执行 `auth logout` 只清除当前 profile 凭据，不删除目录、其他 profile 或 `config.yaml`；不要执行 `rm -rf` 清理凭据目录。

不要用 `OMS_TOKEN` 作为长期保持登录方案：它会跳过凭据缓存和自动刷新。外部用户登录路径不设置它，也不运行 `auth token` 将凭据打印给 Agent。

核验只运行只读请求，不执行写入：

```bash
oms --profile "$OMS_PROFILE" auth status
oms --profile "$OMS_PROFILE" --output json whoami
oms --profile "$OMS_PROFILE" --output json merchants list --size 1
# 已选商户后可抽查业务只读命令，例如：
oms --profile "$OMS_PROFILE" --output json catalog products --size 1
```

- `auth status` 输出文本而非 JSON，未登录也可能 exit 0，只适合人工诊断，不能作为严格 gate。
- `whoami` 发起 IAM user-info 只读请求；非鉴权错误可能回退本地 identity 并 exit 0。检查 stderr 的 fallback 提示，不能只凭它证明远端连通或商户授权。
- 结合 `merchants list` 或已选商户的只读查询实际成功信封、错误与当前上下文核验。身份请求成功不代表所有业务写权限。

## 第 4 节 交互和文件边界

- Native-hosted 使用宿主实际提供的交互/确认卡并等待真实答案；独立宿主优先使用宿主实际提供的提问/审批工具，工具缺失、明确失败或用户未看到卡片时等待明确文本确认。没有授权或只读宿主不执行写入，`--yes` 不能绕过业务授权。
- 外部直接运行 CLI 时，图片上传要求同一执行环境中实际可读、用户批准的 JPG/JPEG 或 PNG 文件（非空、最大 5 MiB），聊天附件不自动等于本地文件。Native 工具声明支持 `attachments list` 时，使用真实会话引用由宿主交接，不执行 `oms attachments list`，不将引用交给独立 CLI。
