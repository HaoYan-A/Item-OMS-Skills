# Item OMS Skills

Official [Agent Skills](https://skills.sh) for **Item OMS** — modular domain playbooks, CLI command references, SQL schemas, and write-operation guardrails for AI coding agents.

Install with a single command via the [`skills`](https://skills.sh) CLI, and pair with [`@obsidian-oms/cli`](https://www.npmjs.com/package/@obsidian-oms/cli) to query and operate Item OMS directly from Claude Code, Codex, Cursor, Windsurf, GitHub Copilot, and other compatible agents.

---

## Quick Start

### 1. Recommended: Install the Auto-Discovery Entry Skill (`oms-find-skills`)

Install just **one** skill, and your AI agent will automatically recognize which Item OMS skill is needed for any task and install it on demand:

```bash
npx skills add HaoYan-A/Item-OMS-Skills --skill oms-find-skills -g
```

Or install **all** Item OMS skills at once:

```bash
npx skills add HaoYan-A/Item-OMS-Skills -g
```

Discover available skills without installing:

```bash
npx skills add HaoYan-A/Item-OMS-Skills --list
```

### 2. Install the OMS CLI (`@obsidian-oms/cli`)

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

---

## Available Skills

All skills follow the open [Agent Skills specification](https://skills.sh) with progressive disclosure (`SKILL.md` index + on-demand `references/`).

| Skill | Description | Install |
| :--- | :--- | :--- |
| **`oms-find-skills`** | **Start here (auto-discovery).** Teaches your AI agent what every Item OMS skill does and lets it dynamically discover and install the right skill (and `@obsidian-oms/cli`) on demand. | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-find-skills -g` |
| **`oms-cli`** | **Core OMS CLI playbook.** Orders, fulfillment, inbound/outbound, inventory, catalog, rule center, Connection Center, CMS, operations diagnostics, and external CLI login guide. | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-cli -g` |
| **`oms-sql`** | **Read-only SQL analytics.** Allow-listed tables, join paths, soft-delete rules, example queries, and 16 domain schema references for `oms sql`. | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-sql -g` |
| **`oms-product`** | **Product catalog & publishing.** Product analysis, missing-field checklists, reference pricing, image binding, and guided channel publishing (pairs with `oms-cli`). | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-product -g` |
| **`oms-cms`** | **CMS content & social publishing.** Image/video drafts, FilmCraft video rendering, social account selection, scheduled/immediate publishing, cancellation, and retry (pairs with `oms-cli`). | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-cms -g` |
| **`oms-cms-analytics`** | **Social media analytics.** Read-only daily KPIs, platform breakdown, trends, account rankings, data freshness/coverage, and period-over-period comparisons (pairs with `oms-cli`). | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-cms-analytics -g` |
| **`oms-amazon-fba`** | **Amazon FBA publishing.** Guided `productType` recommendations, variation theme mapping, required attributes, and submission (pairs with `oms-cli`). | `npx skills add HaoYan-A/Item-OMS-Skills --skill oms-amazon-fba -g` |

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
    ├── oms-find-skills/
    │   └── SKILL.md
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
