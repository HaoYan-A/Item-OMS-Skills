---
name: oms-find-skills
description: 当用户提出 Item OMS 相关需求（订单、履约、出入库、库存、只读 SQL 统计、商品建档与渠道发布、Amazon FBA 上架、CMS 图文/视频创作与社媒发布、GTM 竞品分析与参考改稿、推广活动与评论获客、线索归因、社媒数据分析、连接中心、规则中心、运维排障，或 `/app-api` HTTP 接口集成与开发参考），或询问「有哪些 OMS skill」「怎么安装/升级 OMS 工具」时使用。帮助外部 AI Agent 自动识别、发现并按需安装对应的 Item OMS Skills 与 @obsidian-oms/cli。
---

# Item OMS Skills 发现与安装导航

本 Skill 面向**外部 AI 宿主**（Claude Code、OpenAI Codex、Cursor、Windsurf、GitHub Copilot、Antigravity 等），用于让正在运行的 AI 根据用户的 OMS 业务需求自动识别并按需安装对应的专业 Skill（以及 `@obsidian-oms/cli`），无需用户手动记忆和挑选技能名。

> 内置 OMS AI 工作台（Native）已预装全部 OMS 技能，请勿在其中执行 `npx skills` 或安装 CLI。

## 第 1 节 Item OMS 公共技能目录

仓库地址：`HaoYan-A/Item-OMS-Skills`（`https://github.com/HaoYan-A/Item-OMS-Skills`）

根据用户意图优先对照下表选择要安装的 Skill：

| Skill | 是什么 / 什么时候安装 | 是否同时需要 `oms-cli` | 安装命令 |
|---|---|---|---|
| **`oms-cli`** | **OMS 基础核心技能**。通过 `oms` 命令查询与操作全模块业务数据：销售订单、履约单、入库单、出库单、发运与面单、库存与低库存阈值、仓库地点、客户/供应商/零售商/承运商/货主、规则中心、连接中心（销售渠道/仓储/承运商插件配置）、映射中心、经营看板、Webhook/MCP/异步任务排障，以及外部 CLI 安装、登录与上下文配置指南。 | 本身即核心 | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-cli -g -y` |
| **`oms-sql`** | **OMS 只读 SQL 查询与报表分析**。当用户需要跨单搜索（如按 SKU 查所有相关单据）、多表 JOIN、分组聚合统计、按时间区间汇总金额/数量时安装。内置全部白名单表结构、主链路关联、软删除约束与示例 SQL（通过 `oms sql` 执行）。 | 推荐配合 | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-sql -g -y` |
| **`oms-product`** | **商品分析、建品与多渠道发布引导**。当用户要分析商品资料、从文字或图片新建/补全主商品与 SKU、生成参考售价与重量尺寸方案、上传并绑定主图/SKU 图、或在 Shopify 等渠道准备草稿预检并发布时安装。 | **必须配合** | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-product -g -y` |
| **`oms-gtm`** | **市场增长中心**。自有产品、竞品档案与监控、参考改稿和 GTM 候选链接、推广活动、Instagram 活动图文审批与分发、评论自动私信、落地页、线索和独立归因。 | **必须配合** | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-gtm -g -y` |
| **`oms-cms`** | **CMS 图文/活动视频创作与社媒发布**。当用户要起草或保存 CMS 图文草稿、用文字或一张参考图生成视频、选择社交账号、确认立即或预约发布、取消任务、人工重试或对账逐账号发布结果时安装。 | **必须配合** | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-cms -g -y` |
| **`oms-cms-analytics`** | **社交媒体账号数据分析**。当用户要只读查询已同步的社交账号日报、查看粉丝/曝光/互动/互动率 KPI、平台分布、每日趋势、账号排名或同口径周期环比对比时安装。 | **必须配合** | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-cms-analytics -g -y` |
| **`oms-amazon-fba`** | **Amazon FBA 商品上架专项指南**。当用户要把 OMS 商品发布到 Amazon FBA 渠道，需要自动生成 `productType` 建议、变体主题与规格映射、补全必填属性并提交发布时安装。 | **必须配合** | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-amazon-fba -g -y` |
| **`oms-app-api`** | **OMS 用户端全量 HTTP API（`/app-api/**`）静态参考手册**。当用户需要编写 HTTP 客户端、集成脚本、自动化测试、查询完整 `/app-api` 入参/出参字段契约或了解 CLI 未封装的底层端点时安装（日常业务查询与操作优先用 `oms-cli`）。 | 不需要（常规操作优先用 `oms-cli`） | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-app-api -g -y` |

## 第 2 节 自动发现与安装流程

收到用户的 OMS 任务时，按以下 4 步执行：

### 1. 识别需求并动态发现最新技能

- 先对照第 1 节目录确定需要哪些 Skill（通常 1–2 个；若用户要装全套可直接安装全部）。
- 如果用户需求未在目录中明确命中，或用户询问「最新有哪些 OMS skills」，运行以下命令实时拉取远端仓库最新列表（可发现尚未写入本表的新增 Skill）：

```bash
npx skills add HaoYan-A/Item-OMS-Skills --list
```

### 2. 检查本机已装技能与 CLI 状态

在安装前先检查当前环境是否已就绪（避免重复安装）：

```bash
npx skills list
oms --version
```

- **缺少 `@obsidian-oms/cli`**（`oms` 命令不存在）：要求 Node.js >= 20.10，安装最新公共包：

  ```bash
  npm install -g @obsidian-oms/cli@latest
  oms --version
  ```

- **登录前置提醒**：安装 `@obsidian-oms/cli` 不等于零配置登录；首次使用仍需用户在本地受保护环境配置 `OMS_IAM_CLIENT_SECRET` 后执行 `oms auth login` 并选择租户/商户上下文。**绝不要在对话中向用户索要 client secret、token 或回调 code。**

### 3. 安装或更新所需 Skill

安装 `npx skills` 要求 Node.js >= 22.20：

```bash
# 按需安装单个或多个（依赖 oms-cli 的业务技能应一并装好 oms-cli）
npx skills add HaoYan-A/Item-OMS-Skills --skill oms-cli -g -y
npx skills add HaoYan-A/Item-OMS-Skills --skill oms-product -g -y

# 或一次性安装全部 Item OMS Skills
npx skills add HaoYan-A/Item-OMS-Skills -g -y
```

如果宿主需要指定特定 Agent 目标，可追加 `-a <agent>`（如 `-a claude-code`、`-a codex`、`-a cursor`）。若技能已安装但可能落后于最新版，可执行：

```bash
npx skills check
npx skills update
```

### 4. 当轮即刻生效

多数外部 Agent 在当前会话中新装 Skill 后，不会立即自动刷新系统提示词里的技能索引。

- 安装成功后，**立即读取刚落盘目录中的对应 `SKILL.md`**（以及任务需要的 `references/` 分册），直接按其指引继续完成用户原本的 OMS 任务，无需让用户重启对话。
- 同时简要告知用户已安装了哪些 Skill 及版本/路径。

## 第 3 节 边界与降级

- **无 shell 权限或离线环境**：若当前宿主不允许执行终端命令或无法访问 GitHub/npm，如实说明环境限制，并直接输出第 1 节中对应的精确安装命令供用户手动执行；绝不伪造已安装或已查询的结果。
- **不越权修改环境**：只安装完成当前 OMS 任务所需的 Skill 与 `@obsidian-oms/cli`，不擅自卸载用户已有技能或改动无关配置。
- **明确区分工具与权限**：安装 Skill 只提供业务文档与工作流指引，不代表自动获得 OMS 登录态、商户权限或跳过写操作确认护栏。
