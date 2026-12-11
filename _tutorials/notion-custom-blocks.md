---
layout: article-sky
article_variant: research-review
lang: en
title: "Notion Custom Blocks Architecture: Sandbox, SDK Limits, and Coding-Agent Setup"
seo_title: "Notion Custom Blocks: Architecture, Limits, and Setup"
description: "How Notion Custom Blocks work on Notion Workers: iframe sandbox, viewer permissions, 999-row SDK limits, HTML Blocks comparison, and ntn CLI setup."
keywords: "notion custom blocks, notion create custom blocks, notion workers, notion workers pricing, notion html blocks"
tags: [notion, ai-agents, coding-agents, web-sandbox, developer-tools]
categories: [agent-infrastructure]
permalink: /tutorials/notion-custom-blocks/
thumbnail: "/images/notion-custom-blocks/cover.png"
og_image: "/images/notion-custom-blocks/cover.png"
date: 2026-12-11
last_modified_at: 2026-12-11
author_name: "AgentsPulse Editorial Team"
cover_alt: "Architecture diagram of Notion Custom Blocks showing an agent or ntn CLI deploying a Worker definition to a sandboxed iframe at notion-custom.com, where SDK calls pass through a dual-layer gate of declared grants and viewer permissions before reaching Notion data sources or allowlisted HTTPS origins"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Architecture explainer"
research_scope: "Notion Custom Blocks beta · @notionhq/workers · @notionhq/custom-blocks · ntn CLI"
scope_note: "Written December 11, 2026 from Notion's December 8 beta announcement, Notion Help Center documentation, and the official Notion Workers and Custom Blocks SDK references. All query, sort, write, and deploy thresholds reflect the documented beta specifications."
dek: "Notion Custom Blocks turn a Notion Worker into a browser-rendered React interface wired directly to live workspace databases. Here is how the iframe sandbox, dual-layer permission gate, 999-row SDK limits, and coding-agent deploy flow actually behave in beta."
key_takeaways:
  - "A custom block is declared inside a Notion Worker with worker.customBlock() and has no server execute handler; its bundled frontend runs inside a sandboxed iframe at https://<definition-id>.notion-custom.com."
  - "Every read and write passes through two gates: declared grants approved by the viewer and that viewer's own Notion row-level permissions. Signed-out public visitors cannot hold any grants, including network.fetch."
  - "Beta SDK queries default to 20 rows and clamp at 999 rows with no cursor or offset pagination, cap active subscriptions at 32 per block, disallow OR and nested filters, and omit sorting on select, status, relation, formula, and rollup columns."
  - "Unlike Notion HTML Blocks—which render static or client-side code on all plans including Free—Custom Blocks persist reads and writes to live databases but require a Business or Enterprise plan with Workers enabled."
  - "Building with Notion AI spends Notion credits, while deploying via Claude Code, Codex, or the ntn CLI spends zero Notion credits; Workers are free during beta, Claude.ai is unsupported, and ChatGPT works on desktop only."
article_toc:
  - id: "notion-custom-blocks-architecture"
    label: "Workers & Sandbox Architecture"
  - id: "notion-custom-blocks-vs-html-blocks"
    label: "Custom Blocks vs HTML Blocks"
  - id: "notion-custom-blocks-security"
    label: "Security, Grants & Sandbox"
  - id: "notion-custom-blocks-limits"
    label: "SDK Query, Write & Deploy Limits"
  - id: "notion-workers-pricing"
    label: "Plans, Pricing & Credits"
  - id: "notion-create-custom-blocks"
    label: "Coding-Agent & CLI Setup"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/ai-agent-internal-access-security-boundary/"
    title: "When AI Agents Get Internal Access"
    description: "How least privilege and per-user identity boundaries behave when agents operate inside company workspaces."
  - url: "/tutorials/claude-artifacts-desktop-apps/"
    title: "Claude Artifacts as Desktop Apps"
    description: "Permissions, local isolation, and limits when AI-generated interfaces run outside the browser chat window."
---
Notion Custom Blocks move custom workspace interfaces from static embeds into sandboxed web apps backed by live Notion databases. Opened in beta by Notion on December 8, 2026, the feature lets developers, Notion AI, or external coding agents such as Claude Code and Codex ship React frontends through Notion Workers and bind them directly to workspace pages and data sources.

The beta ships with hard engineering constraints that decide where it fits: it requires a Business or Enterprise workspace with Workers enabled, clamps every database query at 999 rows with no cursor pagination, and isolates each block inside a separate-origin iframe with strict browser and network rules. At the same time, deploying via Claude Code, Codex, or the `ntn` CLI spends zero Notion credits, making custom internal tooling practical for teams whose active databases stay under 1,000 rows.

## Notion Custom Blocks architecture: how Workers and the sandboxed iframe connect {#notion-custom-blocks-architecture}

A Notion Custom Block splits into two parts: a Worker declaration registered with `worker.customBlock()` in `@notionhq/workers` and a bundled browser frontend built with `@notionhq/custom-blocks`. Unlike syncs, tools, or webhooks inside Notion Workers, a custom block has no server-side `execute` handler; `ntn workers deploy` builds the frontend directory and publishes static assets that Notion loads inside a sandboxed iframe in each viewer's browser.

In the Worker entrypoint (`src/index.ts`), the declaration defines abstract **data source** and **page** schemas rather than hardcoding database IDs. A single data source schema accepts up to 256 properties, with at most one `title`, one `unique_id`, and one `verification` column. When a teammate places the published **definition** onto a workspace surface, Notion creates an **instance** and lets the user map those abstract keys to any concrete database and columns that match the declared types.

One deployed definition renders across four Notion form factors:

- **Custom block**: an inline interactive block placed on any page via `/custom` or a registered `slashCommand`.
- **Custom view**: a code-powered tab added directly inside a database's view bar.
- **Custom page**: a full-screen Notion page whose main body is the block interface.
- **Layout module**: a module embedded inside a database page layout that renders on records using that layout.

Inside the frontend, React components wrap their tree in `<NotionCustomBlock>` and communicate with Notion through typed references (`NotionDataSource.fromKey("tasks")`, `NotionPage.fromKey("brief")`, or `getContainingPage()`). Reads come in pairs: one-shot getters (`get()`) return an immutable snapshot for actions like button clicks, while live subscriptions (`subscribe()`, `usePage()`, `useQuerySubscription()`) push updates whenever underlying database rows or instance bindings change. Compared with streaming agent-to-UI protocols like [the AG-UI event-stream architecture](/tutorials/ag-ui-protocol-architecture/), Notion keeps the rendering loop local to a pre-built TypeScript bundle and mediates workspace state through its host-to-iframe SDK bridge.

## Notion Custom Blocks vs HTML Blocks: live data, plans, and persistence {#notion-custom-blocks-vs-html-blocks}

Notion Custom Blocks read from and write back to live workspace databases on Business and Enterprise plans, whereas Notion HTML Blocks render self-contained HTML, CSS, and JavaScript across all plans—including Free—with no database persistence. Choosing between them depends on whether the interface needs live workspace state or only client-side interactivity.

<img src="/images/notion-custom-blocks/notion-roster-live-binding.jpg" alt="Official Notion Custom Blocks launch demo showing an interactive soccer pitch custom block bound next to a live Notion Roster database table with Name and Position columns" width="1920" height="1080" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*Interactive pitch block bound alongside a live Notion Roster database in Notion's December 8, 2026 launch demo. Source: Notion (`@NotionHQ`).*

As documented in Notion consultant Matthias Frank's breakdown of HTML Blocks and Notion's Custom Blocks Help Center, the two block types target distinct tiers of tooling:

| Dimension | Notion Custom Blocks (Beta) | Notion HTML Blocks |
|---|---|---|
| Live Notion database reads & writes | Yes, via `@notionhq/custom-blocks` subscriptions and page mutations | No; isolated client-side state does not persist to databases |
| Required Notion plan | Business or Enterprise with Workers enabled | Viewing and embedding on all plans including Free (AI generation requires Business+) |
| Authoring workflow | Notion AI, Claude Code / Codex, or local `ntn` CLI + TypeScript/React project | `/HTML` inline paste, uploaded HTML file, or Notion AI prompt |
| Placements | Inline block, database custom view, full-screen custom page, database layout module | Inline page block (with pop-up expand mode) |
| External API access | HTTPS `fetch`/WebSocket via declared `network.fetch` grants and workspace allowlist | No workspace-managed Notion grant bridge |
| Reuse across databases | One Worker definition binds to different databases per instance | Copied per block; no typed schema binding |

Teams building calculators, static visual charts, or public lead-magnet tools on Free or Plus workspaces remain better served by HTML Blocks or standalone apps such as [Claude Artifacts packaged as desktop apps](/tutorials/claude-artifacts-desktop-apps/). Custom Blocks matter when the interface must mutate live records inside the page a team already opens—similar to how [Univer Office SDK gives agents a live edit loop inside spreadsheets](/tutorials/univer-office-sdk-ai-agents/) rather than exporting static snapshots.

## Notion Custom Blocks security and grants: sandbox rules and viewer permissions {#notion-custom-blocks-security}

Every deployed custom block runs inside a sandboxed iframe served from its own origin at `https://<definition-id>.notion-custom.com`, and every Notion SDK operation requires both a viewer-approved grant and the viewer's own Notion permissions. Separating the origin isolates block code from Notion's host DOM, JavaScript runtime, cookies, and storage while keeping user credentials out of the frontend bundle.

Notion's security documentation enforces two independent access layers at runtime:

1. **Declared grants in `worker.customBlock()`**: Each grant pairs one `action` (`page.read`, `page.insert`, `page.update`, `page.archive`, `page`, `user.read`, `user.read_email`, `user`, or `network.fetch`) with a narrow `resource` (`containing_page`, `page:<key>`, `pages`, `data_source:<key>`, `data_sources`, `workspace`, `current_user`, or an HTTPS origin such as `https://api.example.com` or `https://*.example.com`). Deployment fails unless every declared key in `pages` and `dataSources` is covered by a page grant. Viewers review and approve grants before the block loads, and Notion re-prompts when a new deployment adds grants or rebinds to another page or database.
2. **Viewer-scoped Notion permissions**: Grants never escalate access beyond what the signed-in viewer already holds in Notion, down to individual rows. Two teammates opening the same block instance can see different subsets of rows, and a viewer with read-only access can inspect tasks while `page.update` returns `permission_denied`. That avoids the service-account privilege trap we analyzed in [how internal access changes the security boundary for AI agents](/tutorials/ai-agent-internal-access-security-boundary/) and contrasts with server-side CMS plugins such as [the Payload MCP plugin, where write tools bypassed editor locks by inheriting trusted Local API defaults](/tutorials/payload-mcp-plugin-document-locks/).

Even when an external origin is approved under **Settings → Workers → Workspace-approved domains**, the sandbox imposes strict browser and network boundaries:

- **Blocked browser features**: Popups, top-level navigation (blocks must call the Navigation SDK), inline scripts, external-origin scripts (all JS must be bundled), dedicated/shared/service Web Workers, `<object>` and `<embed>` tags (including native PDF viewers), native HTML form submissions, `<base>`, and web app manifests are all blocked.
- **External network rules**: Outbound `fetch`, `XMLHttpRequest`, and `WebSocket` calls require a declared `network.fetch` origin, workspace allowlist approval (or eligible viewer approval when enabled), and CORS headers on the target server. Browsers supporting `Connection-Allowlist` also block WebRTC and HTTP redirects—including redirects originating from approved domains—so blocks must target final URLs directly. Managed corporate networks using firewalls or remote browser isolation must allow `notion-custom.com` subdomains.
- **Shared browser storage and inspectable code**: Instances of the same definition share `localStorage` in the same browser profile and `sessionStorage` in the same tab (separate definitions receive separate origins even inside one Worker). Because any viewer can inspect downloaded JavaScript and assets, API keys and secrets must never be bundled into a custom block.
- **Internal data exfiltration risk**: Notion's security guide notes that grant review still matters when `network.fetch` is disabled, because a block with read and write grants across multiple Notion pages can copy data between pages with different audiences.

## Notion Custom Blocks limits: 999-row queries, sorts, writes, and deploys {#notion-custom-blocks-limits}

In beta, Notion Custom Blocks cap every data source query at 999 rows with no cursor or offset pagination, limit each block to 32 active subscriptions, omit `or` and nested query filters, disallow SDK sorting on `select`, `status`, `relation`, `formula`, and `rollup` columns, and restrict writes to plain text without file uploads. Teams designing dashboards or operational apps need to architect around these documented boundaries up front.

| Layer | Documented beta limit | Engineering impact |
|---|---|---|
| Query row limit | Defaults to 20 rows; hard cap **999 rows** (`limitClamp`), **no cursor or offset** | Increasing `limit` reloads from row 1; if `hasMore` is true at 999, split queries with tighter filters |
| Subscriptions & timeouts | Max **32 active subscriptions** per block; **30-second** initial snapshot timeout (`request_timeout`) | Always unsubscribe unmounted views; no idle timeout once first snapshot arrives |
| Filters | Single condition or flat `and` group up to **25 conditions**; **no `or` or nesting** | Complex OR logic must run client-side on filtered subsets or across separate subscriptions |
| Sorts | Up to **10 unique properties**; `select`, `multi_select`, `status`, `relation`, `files`, `place`, `unique_id`, `formula`, `rollup`, `button`, and `verification` are **not sortable** | Sort status/select boards in JavaScript after fetching rows |
| Text & computed writes | `title` and `rich_text` read/write **plain text only**; `formula`, `rollup`, `button`, `verification` are read-only stored text | Formatting, links, mentions, and equations are stripped; formulas do not evaluate in the SDK |
| Files, dates & relations | **No file upload API** (`files`/icons/covers accept existing Notion-hosted URLs only); `date` writes keep **minute precision**; `relation` writes replace the entire array | Signed Notion file URLs expire at `file.expiryTime`; seconds/ms are dropped on date writes |
| Worker deploy & config | Config rejected above **256 KB**; workspace deploy limit **100 builds/day** (burst **10 per 5 min**) | Heavy CI/agent deploy loops should iterate in the local dev shell before pushing |
| Public API & mobile | Public API covers custom blocks and custom pages (custom views pending); registered `slashCommand` does not appear on mobile | Help Center FAQs note mobile supports viewing but not creating or editing yet, though the overview mentions Notion AI on mobile |

For databases under 1,000 active rows—sprint boards, OKR trackers, team directories, approval calculators, or CRM stage views—these limits stay manageable as long as status/select sorting happens in React state and rich-text editing stays outside the block. Large event logs, multi-thousand-row inventories, or workflows requiring file uploads still need a conventional external app or a backend Notion Worker sync.

## Notion Custom Blocks and Notion Workers pricing, plans, and credits {#notion-workers-pricing}

Notion Custom Blocks require a Notion **Business** or **Enterprise** plan with **Workers** enabled; viewing or interacting with a deployed block consumes zero Notion credits, and Notion Workers themselves are free during the beta. Cost differences only appear in how a team authors and iterates on blocks.

Notion's Help Center splits billing across three authoring paths and flags two client restrictions:

- **Notion AI**: Describing or editing a custom block through Notion AI spends workspace **Notion credits** (tracked by workspace owners under **Settings → Notion AI → Usage**).
- **External coding agents (Claude Code, Codex)**: Generating, testing, and deploying a block through an external coding agent uses **zero Notion credits**; teams pay only their external agent or model provider.
- **Direct code via `ntn` CLI**: Building and deploying locally uses no Notion credits, subject to the workspace's Worker build quota (100 deploys per day; Worker usage appears under **Settings → Access & billing → Notion credits → Workers**).
- **Client compatibility limits**: Notion explicitly notes that **Claude.ai is not supported**, and **ChatGPT works on desktop only, not on the web**. Guests with page and connected-database access can view deployed custom blocks at no extra author permission, though guests cannot create or edit them.

## How to create Notion custom blocks with coding agents and the ntn CLI {#notion-create-custom-blocks}

To create and deploy a Notion custom block locally—either by hand or via Claude Code or Codex—install Node.js 22.23.4+, npm 10.9.9+, and the `ntn` CLI, scaffold a Worker project with `ntn workers new`, test in the local dev shell, and publish with `ntn workers deploy`. Because a custom block is a standard TypeScript and Vite/React project, external coding agents can inspect the workspace schema and ship iterations directly without consuming Notion credits.

```bash
# 1. Authenticate to your Business or Enterprise workspace
ntn login

# 2. Scaffold a Worker with one of four built-in templates:
#    custom | habit-tracker | org-chart | whiteboard
ntn workers new hello-block --template custom
cd hello-block
npm install

# 3. Run the local dev shell with sample workspace data
ntn workers customblocks dev

# 4. Build and deploy the block definition to Notion
ntn workers deploy --name hello-block
```

In `src/index.ts`, declare the block's build path, expected `dataSources` or `pages`, and minimum `grants`:

```ts
import { Worker } from "@notionhq/workers";

const worker = new Worker();
export default worker;

worker.customBlock("projectTasks", {
  name: "Project tasks",
  path: "./blocks/project-tasks",
  command: "npx vite build",
  output: "dist",
  slashCommand: "project-tasks",
  dataSources: {
    tasks: {
      name: "Tasks",
      properties: {
        title: { name: "Task name", type: "title" },
        done: { name: "Done", type: "checkbox" },
      },
    },
  },
  grants: [
    { action: "page.read", resource: "data_source:tasks" },
    { action: "page.update", resource: "data_source:tasks" },
  ],
});
```

If you use a coding agent, Notion's `makenotion/notion-cookbook` repository ships a `custom-blocks` agent skill (`apps/agents/skills/custom-blocks/SKILL.md`) that points the agent to `node_modules/@notionhq/apps/skills/custom-blocks/SKILL.md` before modifying code—the same skill-driven convention pattern seen across [Claude Plugins and agent skills](/tutorials/claude-plugins/). After deploying, place the block on any page with `/custom` or your registered `slashCommand`, add it as a database **Custom view**, create a full-screen **Custom page**, or insert it programmatically with `ntn workers customblocks make` or the Notion API.

### Local preview and in-app workspace testing

Run `ntn workers customblocks dev` to iterate against generated local sample rows in `data/worker_<key>.json` without burning daily Worker deploy quotas; pass `--json` when an agent or script needs machine-readable `shellUrl` and block URLs on stdout. Note that the local dev shell treats declared `network.fetch` origins as locally approved. Before rolling out to teammates, open **Develop locally → Local preview** inside a test Notion page, paste the local block URL (for example `http://task-board.localhost:9875/`), and verify real CORS headers, viewer permissions, and database bindings—remembering that in-app preview writes persist to the connected workspace.

### Sharing, public blocks, and the 30-day rename trap

Access splits across three independent layers: share the **Notion page** (plus any bound databases) so teammates or guests can view an instance; share the **Worker** in the Developer Portal with **Can connect** so members can place the block on other pages, or **Full access** to deploy updates; and share the **Git repository** for code reviews. Every new `ntn workers deploy` targeting the same block key updates existing instances on reload.

Two operational traps catch teams off guard during rollouts:

- **Public Notion Sites require `grants: []`**: Turning on **Allow public access** (or setting `"is_public": true` via the API) lets anonymous visitors load the block, but signed-out visitors cannot approve or hold any grant—including `network.fetch`. Any public block that requests private data or external network grants fails to load for signed-out readers.
- **Renaming a block key breaks live instances**: Each deploy reconciles declared keys against the previous release. Removing or renaming a `worker.customBlock()` key soft-deletes the old definition and stops existing instances from rendering. Notion retains soft-deleted definitions for **30 days**, during which redeploying the exact original key on the same Worker restores existing instances; after 30 days, the definition and deployment history are permanently deleted.

Before moving a custom block into team-wide production, lock the declaration key name in Git, test the deployed bundle with both an editor account and a read-only viewer account, and verify that every bound database will stay comfortably under the 999-row query ceiling.

## References {#references}

1. Notion Developers — [What are custom blocks? & Quickstart](https://developers.notion.com/custom-blocks/quickstart) (`@notionhq/workers` & `@notionhq/custom-blocks` beta docs, December 2026).
2. Notion Developers — [Custom blocks security: grants, viewer permissions, and browser isolation](https://developers.notion.com/custom-blocks/guides/security) (December 2026).
3. Notion Developers — [Data source queries and Pages SDK references](https://developers.notion.com/custom-blocks/reference/data-source-queries) (999-row limit, 32 subscriptions, filter/sort/write matrix, December 2026).
4. Notion Help Center — [Create custom blocks in Notion (beta)](https://www.notion.com/help/custom-blocks) (Business/Enterprise plans, credits, Claude.ai/ChatGPT caveats, December 2026).
5. Notion (`@NotionHQ`) — [Custom Blocks beta launch announcement](https://x.com/NotionHQ/status/2130372794101932270) (December 8, 2026).

