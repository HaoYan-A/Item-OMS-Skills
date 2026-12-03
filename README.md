# Item OMS Skills

Official [Agent Skills](https://skills.sh) for **Item OMS** — modular domain playbooks, CLI command references, SQL schemas, and write-operation guardrails for AI coding agents.

Install with a single command via the [`skills`](https://skills.sh) CLI, and pair with [`@obsidian-oms/cli`](https://www.npmjs.com/package/@obsidian-oms/cli) to query and operate Item OMS directly from Claude Code, Codex, Cursor, Windsurf, GitHub Copilot, and other compatible agents.

---

## Quick Start

### 1. Install the OMS CLI

Requires **Node.js >= 20.10** (and **Node.js >= 22.20** for `npx skills`).

```bash
npm install -g @obsidian-oms/cli@latest
oms --version
```

Configure your IAM client secret and sign in once (credentials are cached locally with automatic token refresh):

```bash
export OMS_IAM_CLIENT_SECRET='<provided by your administrator>'
oms auth login
oms merchants list
oms context set-merchant <merchant-slug-or-id>
oms whoami
```

> Do not install the unrelated unscoped `oms-cli` package from npm — both register the `oms` command.
> Installing `@obsidian-oms/cli` from npm does not remove the IAM confidential-client secret requirement; never paste secrets or tokens into an agent conversation.

### 2. Install Agent Skills

Install all Item OMS skills into your current project:

```bash
npx skills add HaoYan-A/Item-OMS-Skills
```

Install globally across all projects:

```bash
npx skills add HaoYan-A/Item-OMS-Skills -g
```

Install a specific skill or target a specific agent:

```bash
npx skills add HaoYan-A/Item-OMS-Skills --skill oms-cli
npx skills add HaoYan-A/Item-OMS-Skills --skill oms-product -a claude-code
npx skills add HaoYan-A/Item-OMS-Skills --skill oms-sql -a codex
```

Discover available skills without installing:

```bash
npx skills add HaoYan-A/Item-OMS-Skills --list
```

---

## Available Skills

All skills follow the open [Agent Skills specification](https://skills.sh) with progressive disclosure (`SKILL.md` index + on-demand `references/`).

| Skill | Description | Install |
| :--- | :--- | :--- |
| **`oms-cli`** | Complete OMS CLI playbook: orders, fulfillment, inbound/outbound, inventory, catalog, rule center, Connection Center, CMS, operations diagnostics, and external CLI login guide. | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-cli` |
| **`oms-sql`** | Read-only SQL query playbook for `oms sql`: allow-listed tables, join paths, soft-delete rules, example queries, and 16 domain schema references. | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-sql` |
| **`oms-product`** | Product catalog & publishing guide: product analysis, missing-field checklists, reference pricing, image binding, and guided channel publishing (paired with `oms-cli`). | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-product` |
| **`oms-cms`** | CMS content & social publishing guide: image/video drafts, FilmCraft video rendering, social account selection, scheduled/immediate publishing, cancellation, and retry (paired with `oms-cli`). | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-cms` |
| **`oms-cms-analytics`** | Read-only social media analytics guide: daily KPIs, platform breakdown, trends, account rankings, data freshness/coverage, and period-over-period comparisons (paired with `oms-cli`). | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-cms-analytics` |
| **`oms-amazon-fba`** | Guided Amazon FBA product publishing workflow: `productType` recommendations, variation theme mapping, required attributes, and submission (paired with `oms-cli`). | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-amazon-fba` |

---

## Keeping Up to Date

Upgrade your local CLI to the latest npm release:

```bash
npm install -g @obsidian-oms/cli@latest
oms --version
```

Check and update installed skills:

```bash
npx skills check
npx skills update
```

---

## Supported Agents

Compatible with agents supported by [`skills.sh`](https://skills.sh), including:

- Claude Code (`-a claude-code`)
- OpenAI Codex (`-a codex`)
- Cursor (`-a cursor`)
- Windsurf (`-a windsurf`)
- GitHub Copilot (`-a github-copilot`)
- Antigravity

---

## Repository Structure

```text
Item-OMS-Skills/
├── README.md
└── skills/
    ├── oms-cli/
    │   ├── SKILL.md
    │   └── references/
    ├── oms-sql/
    │   ├── SKILL.md
    │   └── references/
    ├── oms-product/
    │   ├── SKILL.md
    │   └── references/
    ├── oms-cms/
    │   ├── SKILL.md
    │   └── references/
    ├── oms-cms-analytics/
    │   ├── SKILL.md
    │   └── references/
    └── oms-amazon-fba/
        └── SKILL.md
```

> **Note:** The `skills/` directory is synced automatically from the main `obsidian-oms` repository. Please submit skill changes in the main repository rather than editing `skills/` directly here.
