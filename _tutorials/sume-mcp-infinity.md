---
layout: article-sky
article_variant: research-review
lang: en
title: "Sume MCP and Sume Infinity: Architecture, Cloud Blender GPUs & 0% Markup Pricing"
seo_title: "Sume MCP & Sume Infinity: Architecture, GPUs & Pricing"
description: "Sume MCP and Sume Infinity audit: OAuth vs API-key endpoints, arm64 Mac studio, cloud Blender 5.3 GPU tiers, 0% markup model rates, and top-up fee math."
keywords: "sume mcp, sume ai, sume ai pricing, sume ai api, sume ai app"
tags: [sume, mcp, ai-video, blender, claude-code, codex, creative-agents]
categories: [ai-tools]
permalink: /tutorials/sume-mcp-infinity/
thumbnail: "/images/sume-mcp-infinity/cover.jpg"
og_image: "/images/sume-mcp-infinity/cover.jpg"
date: 2026-12-25
last_modified_at: 2026-12-25
author_name: "AgentsPulse Editorial Team"
cover_alt: "Official Sume Infinity launch artwork displaying the white Sume mark above the line Creative environment for the agent era on a black background"
cover_width: 1200
cover_height: 627
zoomable_images: true
review_eyebrow: "Creative agent MCP & GPU billing audit"
research_scope: "Sume Infinity product page & macOS download header (sume.com/infinity, Dec 25, 2026) · Sume MCP Overview, Quickstart & Tools/Gates (docs.sume.com/mcp) · Sume Cloud GPU specs (sume.com/gpu) · Sume Pricing, Billing & API rate card (sume.com/pricing, sume.com/sume-api, docs.sume.com/billing) · Sume CLI docs (docs.sume.com/cli)"
scope_note: "Audited December 25, 2026 against Sume's live product pages, developer documentation, rate cards, and stable macOS download redirect. Because Sume Infinity launched on December 22, 2026, independent multi-day hands-on stress tests do not yet exist; every tool boundary, GPU tier, payment fee, and per-second model rate below comes from vendor specifications and live HTTP endpoints verified on December 25, 2026."
dek: "Sume launched Sume Infinity on December 22, 2026, putting Claude Code and OpenAI Codex inside a native Apple Silicon Mac studio with a visual canvas, editable timeline layers, and cloud Blender 5.3 GPUs—while keeping Sume MCP and the Sume CLI open for external agents. Four operational boundaries govern production use: your Claude or ChatGPT plan pays only for agent reasoning while media and GPU seconds bill to one Sume USD balance, top-ups carry a 2.9% + $0.30 payment fee, only 3 of 8 cloud GPUs run Blender Desktop, and hosted OAuth MCP rejects API keys while omitting Avatar and Crawl tools."
key_takeaways:
  - "Sume splits agent execution across four surfaces sharing one USD workspace balance: Sume Infinity (Apple Silicon arm64 macOS studio), Hosted OAuth MCP (https://mcp.sume.com/mcp), API-key MCP (https://api.sume.com/mcp), and the Sume CLI (sumelabs/cli) plus REST API (https://api.sume.com/v1)."
  - "Hosted OAuth MCP at https://mcp.sume.com/mcp uses mcp:read and optional mcp:write consent scopes, rejects API keys with 401 api_key_not_accepted, and returns tool_not_found for Avatar, Crawl, script_run, and discovery tools; local stdio sume mcp is not yet shipped (coming_soon), and Image 1.0 / Video 1.0 stay REST-only."
  - "Sume's stable macOS download endpoint serves an arm64-only build (Sume-26.1225.220-arm64.dmg, checked December 25, 2026) with no Intel Mac, Windows, or Linux installer listed; heavy 3D rendering runs on cloud Linux Xfce machines with Blender 5.3, restricted to 3 of 8 GPUs (L4, L40S, RTX PRO 6000) and subject to +15% (US/EU/APAC) or +75% (Japan/South Korea) region-pinning surcharges."
  - "Zero-markup billing applies to the 155-model catalog (including Seedance 2.6 at $0.2527–$1.0109/s, Kling 4.5 at $0.0660–$0.5490/s, and Nano Banana 3 at $0.0336–$0.3402/image), but top-ups add a 2.9% + $0.30 payment processing fee (capped at 3%; waived on Enterprise), and monthly plans ($20 Pro, $100 Max, $200 Ultra) expire unused credits every month."
article_toc:
  - id: "sume-mcp-vs-infinity-cli-api"
    label: "Sume MCP vs Infinity, CLI & API"
  - id: "sume-mcp-setup"
    label: "Setup: Claude Code, Codex, Cursor & ChatGPT"
  - id: "sume-infinity-app-cloud-blender-gpus"
    label: "Sume Infinity App & Cloud Blender GPUs"
  - id: "sume-ai-pricing"
    label: "Sume AI Pricing & 0% Markup Math"
  - id: "sume-mcp-faq"
    label: "FAQ"
  - id: "references"
    label: "References"
faq_schema:
  - question: "Does Sume Infinity replace Sume MCP or make your Claude/ChatGPT subscription cover video generation?"
    answer: "No. Sume Infinity embeds Claude Code or Codex inside a native Apple Silicon Mac workspace with a canvas and timeline, while Sume continues to operate hosted OAuth MCP (https://mcp.sume.com/mcp) and API-key MCP (https://api.sume.com/mcp). Your Claude or ChatGPT plan covers only the orchestrating agent; every generated image, video clip, and cloud GPU second bills against your Sume USD workspace balance."
  - question: "Why does https://mcp.sume.com/mcp reject API keys and miss Avatar or Crawl tools?"
    answer: "Sume restricts https://mcp.sume.com/mcp to interactive OAuth sign-in (mcp:read and optional mcp:write) for personal clients like Claude, Cursor, Codex, and ChatGPT, answering API keys with 401 api_key_not_accepted and returning tool_not_found for Avatar, Crawl, script_run, tools_list, and tools_schema. Scripts and automation servers needing those tools must authenticate with a Sume API key on https://api.sume.com/mcp and supply idempotency_key on paid calls."
  - question: "Which Sume cloud GPUs run Blender 5.3 Desktop, and when do surcharges apply?"
    answer: "Only three of Sume's eight GPU tiers—L4 ($1.19/h Standard), L40S ($2.44/h), and RTX PRO 6000 ($3.84/h)—support the streamed 60 fps Linux Xfce Blender 5.3 desktop; A100 through B300 are compute-only. Base per-second rates apply to any-region placement, while pinning a specific region adds 15% for the US, Europe, or Asia-Pacific and 75% for Japan or South Korea."
  - question: "Does Sume's 0% markup pricing have any fees or credit expiration?"
    answer: "Yes. Individual model runs draw at the provider's published list price (rounded up to $0.0001), with failed or canceled jobs refunded. However, pay-as-you-go top-ups add a 2.9% + $0.30 payment processing fee (capped at 3%; $51.50 billed for $50 of credit, waived on Enterprise) and last 365 days, while monthly plans ($20 Pro, $100 Max, $200 Ultra) reset every month without rolling over unused credits."
related_research:
  - url: "/tutorials/heygen-computer/"
    title: "HeyGen Computer: MCP Architecture, Setup, and 10-Tier Credit Pricing"
    description: "Compare Sume Infinity's native Mac studio against HeyGen's 102-tool chat-first remote MCP model."
  - url: "/tutorials/luma-agents-build-architecture/"
    title: "Luma Agents and Luma Build: Canvas Architecture, Remix Forks, and Credit Pricing"
    description: "How Luma's browser-native creative canvas compares with Sume's desktop workspace and cloud GPU model."
  - url: "/tutorials/cloud-gpu-prices/"
    title: "Cloud GPU Prices in Late 2026: What an H100, A100, L40S or L4 Costs per Hour"
    description: "Market baseline for L4, L40S, A100, and H100 hourly rates alongside Sume's per-second GPU schedule."
---

**Sume MCP** (`https://mcp.sume.com/mcp` and `https://api.sume.com/mcp`) connects coding and chat agents to **Sume AI**'s 155-model media catalog and per-second cloud GPUs, and on December 22, 2026 Sume expanded that stack with **Sume Infinity**—a native Apple Silicon macOS studio that runs Claude Code or OpenAI Codex directly beside a visual canvas, layered timeline, and streamed Blender 5.3 desktops. Early launch commentary on X framed Sume Infinity as replacing MCP outright and letting users produce films on an existing Claude or ChatGPT plan without paying twice.

Checking Sume's live documentation, rate cards, and macOS download headers on December 25, 2026 shows a sharper engineering reality across the **Sume AI** ecosystem. Your Claude or ChatGPT subscription covers only the agent loop, while every video second, image, and cloud GPU second bills against one Sume USD workspace balance. This audit joins the [AgentsPulse AI tools archive](/), contrasting Sume's desktop-plus-MCP stack against chat-embedded MCP workspaces like [HeyGen Computer's 102-tool MCP architecture](/tutorials/heygen-computer/) and browser-based creative boards such as [Luma Agents and Luma Build](/tutorials/luma-agents-build-architecture/).

## Sume MCP vs Sume Infinity, Sume CLI, and Sume AI API {#sume-mcp-vs-infinity-cli-api}

**Sume MCP** is Sume's remote protocol layer for external chat and IDE agents, whereas **Sume Infinity** flips the topology by embedding your coding agent inside Sume's native Mac canvas, and the **Sume CLI** plus **Sume AI API** serve deterministic scripts, spend caps, and REST-only endpoints.

The architectural difference explains why developers talk about both surfaces in the same breath. A remote MCP connection inside Claude Code, Cursor, or ChatGPT returns URLs for generated clips and images inside a linear text thread; visual layout, multi-shot canvas organization, and layer-level motion timing stay outside the client. **Sume Infinity** pulls the coding agent into a dedicated macOS workspace with a shared board, asset browser, usage readout, and editable timeline layers, while leaving Sume's remote MCP servers and CLI intact for teams that prefer terminal or CI orchestration.

<figure>
<img src="/images/sume-mcp-infinity/sume-mcp-infinity-architecture.png" alt="Architecture diagram of Sume Infinity, Sume MCP, and billing topology showing Sume Infinity arm64 macOS studio, Hosted OAuth MCP at mcp.sume.com/mcp, API-key MCP and REST at api.sume.com, routing into 155 media models, cloud Blender 5.3 GPUs, and a single shared USD workspace balance" width="1600" height="934" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Sume Infinity, Hosted OAuth MCP, API-key MCP, and CLI/REST execution boundaries sharing one USD workspace balance. Diagram: AgentsPulse, based on Sume official documentation (sume.com/infinity, sume.com/gpu, docs.sume.com/mcp, docs.sume.com/billing), audited December 25, 2026.</em></figcaption>
</figure>

Sume's own documentation explicitly states that hosted MCP does not achieve parity with the HTTP API, and that the in-app Studio Agent is not a public MCP connector. Each of the four surfaces enforces distinct authentication, tool coverage, and failure modes:

| Surface | Entry / Endpoint | Authentication | Tool & Workflow Scope | Hard Boundaries Documented Dec 25, 2026 |
|---|---|---|---|---|
| **Sume Infinity (`sume ai app`)** | Native macOS desktop (`Sume-26.1225.220-arm64.dmg`) | Sign in with Claude or ChatGPT plan (runs Claude Code / Codex) or API key; lists Vercel, Muse Code, Grok, Kimi Code | Visual Canvas, multi-shot storyboards, editable motion-design layers, cloud Blender 5.3 GPU orchestration | Apple Silicon `arm64` build only; no Intel Mac, Windows, or Linux download; media & GPU runs still draw from Sume USD balance |
| **Hosted OAuth MCP (`sume mcp`)** | `https://mcp.sume.com/mcp` | Browser OAuth (`mcp:read` required; `mcp:write` "Create and spend credits" optional; no `mcp:paid` scope) | Image, video, audio generation & batch tools, cost estimators (`estimate_*_cost`), Director Studio, Remix, timeline compose, GPU tools | Rejects API keys (`401 api_key_not_accepted`); omits Avatar, Crawl, `script_run`, `tools_list`, `tools_schema`, and `mcp_health` (`tool_not_found`) |
| **API-Key MCP** | `https://api.sume.com/mcp` | Sume Developer API key (`Authorization: Bearer`) | Full MCP tool set: all OAuth tools plus `avatars_*`, `avatar_videos_*`, `crawl_*`, `music_create`, `tts_create`, `stt_create`, `script_run`, discovery tools | Paid/write calls require `idempotency_key`; Dashboard keys scoped only to model API return `403 open_key_route_not_allowed`; Image 1.0 / Video 1.0 excluded |
| **Sume CLI & REST (`sume ai api`)** | `sumelabs/cli` & `https://api.sume.com/v1` | `sume login` (browser OAuth on `127.0.0.1` or `--device`) or API key | All model families, `--max-usd` spend cap, `sume estimate`, `--json`, automatic media upload, REST-only `images_create` / `videos_create` | Local stdio `sume mcp` is unshipped (`sume mcp doctor` returns `coming_soon`); async jobs return `202 Accepted` for polling |

### OAuth scopes, API-key errors, and unshipped stdio limits

Sume separates human interactive sessions from server automation at the URL boundary rather than accepting both credentials on one endpoint. Sending a Developer API key to `https://mcp.sume.com/mcp` fails immediately with `401 api_key_not_accepted`, and calling restricted endpoints with a key generated under Dashboard → API keys returns `403 open_key_route_not_allowed` because that key class is scoped to the model API only.

Tool discovery also behaves differently across the two MCP hosts. On an OAuth connection, the client's native MCP tool list is the sole contract; invoking `tools_list`, `tools_schema`, or `mcp_health` returns `tool_not_found`. Live tool IDs use `snake_case` (such as `generate_image`, `generate_video`, `avatar_image_to_video_create`), with the server canonicalizing dotted aliases (`.` → `_`) and older dashed names while retiring `image-generations_create` and `video-router_create`. Leaving **Create and spend credits** (`mcp:write`) unchecked at OAuth consent restricts the session to read-only inspection and free price quotes (`estimate_image_cost`, `estimate_video_cost`, `estimate_audio_cost`, `balance`, `models_explore`, `jobs_list`).

Compared with [HeyGen Computer's OAuth-only remote MCP server](/tutorials/heygen-computer/), which blocks third-party gateways and automation platforms like n8n and Zapier with `Invalid redirect_uri`, Sume's split architecture gives backend engineers an official API-key MCP route (`https://api.sume.com/mcp`) alongside `sumelabs/cli`. Compared with node-graph boards like [Ideogram Canvas](/tutorials/ideogram-canvas/), Sume's advantage is running real coding agents (Claude Code and Codex) across both code-driven motion layers and cloud 3D scenes—at the cost of locking its desktop studio to Apple Silicon Macs.

## Sume MCP setup for Claude Code, Codex, Cursor, and ChatGPT {#sume-mcp-setup}

Connecting **Sume MCP** to Claude Code, Codex, Cursor, or Claude Desktop points the client at `https://mcp.sume.com/mcp` and completes browser OAuth without an API key, while automated terminals can install `sumelabs/cli` for `--max-usd` spend caps and `AGENTS.md` scaffolding.

Sume's quickstart documentation specifies the following client configurations for the hosted OAuth endpoint:

**Claude Code** (registers the remote HTTP MCP server and launches browser login):

```bash
claude mcp add --transport http sume https://mcp.sume.com/mcp
claude mcp login sume
```

Inside a Claude Code session, `/mcp` confirms `sume` is connected.

**OpenAI Codex**:

```bash
codex mcp add sume --url https://mcp.sume.com/mcp
codex mcp login sume
```

**Cursor** (add to `~/.cursor/mcp.json` globally or `.cursor/mcp.json` per repository, then click **Needs login** next to `sume`):

```json
{
  "mcpServers": {
    "sume": {
      "url": "https://mcp.sume.com/mcp"
    }
  }
}
```

**Claude (`claude.ai` and Claude Desktop)**: Open **Customize → Connectors**, add a custom connector with `https://mcp.sume.com/mcp`, and authorize in browser. On Claude Team or Enterprise plans, an organization owner must add custom connectors.

**ChatGPT**: Sume is not yet listed in ChatGPT's official plugin directory, so teams must add it as a custom MCP server on the web (mobile apps do not expose this setup): open **Plugins → + → Add custom MCP server**, enter `https://mcp.sume.com/mcp`, set authentication to **OAuth**, and select **Create as a plugin**. On ChatGPT Business, only workspace admins and owners can add custom MCP servers; Enterprise and Edu workspaces gate access through admin permissions.

### Agent-safe Sume CLI setup with hard spend caps

Teams running coding agents in CI or headless terminals can pair or replace OAuth MCP with the native **Sume CLI** (`sumelabs/cli`), which ships verified binaries for macOS, Linux, Windows, and Node.js 22+:

```bash
# macOS / Linux (SHA-256 verified against checksums.txt, installs to ~/.sume/bin)
curl -fsSL https://raw.githubusercontent.com/sumelabs/cli/main/install.sh | sh

# Browser sign-in (callback on 127.0.0.1) or headless SSH device flow
sume login
sume login --device

# Write AGENTS.md, install the Claude Code skill, and add a Cursor rule
sume init
```

Unlike raw MCP calls where spend checks depend on workspace balance and agent discipline (`dry_run`), the CLI enforces per-run dollar limits and idempotent crash recovery directly in command flags:

```bash
sume models --brief --json
sume estimate <model_id> "<prompt>" --json
sume run <model_id> "<prompt>" --max-usd 0.25 --json -o out/
```

If a run drops after submission, the error JSON prints both `job_id` and `idempotency_key`, letting the agent poll `sume jobs wait <job_id> --json` or retry with `--idempotency-key <key>` without double-billing.

## Sume Infinity macOS app: Apple Silicon build and cloud Blender GPUs {#sume-infinity-app-cloud-blender-gpus}

**Sume Infinity** (`sume ai app`) ships as an Apple Silicon-only native macOS installer (`Sume-26.1225.220-arm64.dmg` as of December 25, 2026) that offloads Blender 5.3 modeling and Cycles rendering to cloud Linux GPU desktops streamed at up to 60 fps rather than burning local MacBook hardware.

Inspecting Sume's stable macOS download endpoint (`https://www.sume.com/api/desktop/download/mac?channel=stable`) on December 25, 2026 returns a 302 redirect to `Sume-26.1225.220-arm64.dmg`. Sume's landing page does not specify a minimum macOS version and lists no Intel Mac (`x86_64`), Windows, or Linux desktop installers; developers on non-Apple-Silicon hardware have to use Sume's web Canvas, `https://mcp.sume.com/mcp`, or `sumelabs/cli`.

Inside the desktop workspace, signing in with a Claude or ChatGPT account runs **Claude Code** or **Codex** against your existing AI subscription, while Sume also lists API-key connections and provider integrations for **Vercel**, **Muse Code**, **Grok**, and **Kimi Code**. Sume's landing page demonstrates three timed agent runs using `GPT-6.3-Astra High`—11 minutes 59 seconds to generate 4 Seadream 5.5 concept drafts and 29 2K cuts (`IMPACT.mp4`), 25 minutes 17 seconds to model a product from photos and cloud-render 120 Cycles turntable frames (`turntable.mp4`), and 10 minutes 3 seconds to assemble a 15-second 1080p launch video (`launch.mp4`) with editable text, shape, logo, and audio tracks (`beat.m4a`). Those timings are vendor product demonstrations rather than independent benchmarks.

### Cloud GPU tiers: Desktop vs Compute and region-pinning surcharges

The cloud GPU layer behind Sume's Blender workflows (`sume.com/gpu`) exposes eight NVIDIA GPU tiers billed by the second with 0% markup over Sume Cloud's base rate, plus a persistent `/workspace` volume mounted across sessions at no extra charge. Two hardware modes share `/workspace`: **Blender desktop** (Blender 5.3 on a full Linux Xfce desktop with terminal, file manager, GPU viewport, and Cycles on OptiX or CUDA, streamed at up to 60 fps) and **GPU compute** (PyTorch 2.8 on CUDA 12.8 with Diffusers, Transformers, PEFT, Accelerate, JupyterLab, and root access).

Only three of the eight GPUs support the streamed Blender 5.3 desktop; the five higher-memory tiers are compute-only:

| GPU Tier | VRAM | Standard (8 vCPU / 32 GiB) | Large (16 vCPU / 64 GiB) | Per-Second (Std) | Modes Supported |
|---|---|---|---|---|---|
| **L4** | 24 GB | $1.19/h | $1.63/h | $0.000329/s | Blender Desktop + Compute |
| **L40S** | 48 GB | $2.44/h | $2.88/h | $0.000676/s | Blender Desktop + Compute |
| **RTX PRO 6000** | 96 GB | $3.84/h | $4.28/h | $0.001065/s | Blender Desktop + Compute |
| **A100 80GB** | 80 GB | $3.14/h | $3.58/h | $0.000871/s | Compute only |
| **H100** | 80 GB | $4.74/h | $5.18/h | $0.001315/s | Compute only |
| **H200** | 141 GB | $5.44/h | $5.88/h | $0.001510/s | Compute only |
| **B200** | 180 GB | $7.94/h | $8.38/h | $0.002204/s | Compute only |
| **B300** | 288 GB | $9.44/h | $9.88/h | $0.002621/s | Compute only |

Against broader late-2026 spot and on-demand rates tracked in our [cloud GPU hourly price comparison](/tutorials/cloud-gpu-prices/), Sume's any-region rates carry a steep catch if you require regional placement: **pinning a GPU to the US, Europe, or Asia-Pacific adds 15%, and pinning Japan or South Korea adds 75%**.

Agents drive these machines through eight explicit GPU tools—`gpu_machine_types`, `gpu_start`, `gpu_status`, `gpu_exec`, `gpu_files`, `gpu_screenshot`, `gpu_open`, and `gpu_stop`—quoting the hourly rate before starting a machine and holding part of your balance until stop refunds the unused hold. In Sume's November 2026 internal measurements, an L40S Blender desktop took roughly 20 seconds to boot (longer under high GPU load) and an agent-triggered Cycles render on an L4 finished in 11 seconds. Four operational constraints govern every session:

- **Ephemeral filesystem outside `/workspace`**: Anything written outside `/workspace` disappears when the machine stops.
- **Auto-pause and max runtime**: Idle shutdown is configurable from 5 minutes to 24 hours (with a 2-minute browser warning before pause), and maximum single-run length spans 1 to 24 hours.
- **Strict 9-host HTTPS egress allowlist**: Cloud machines can download only from Hugging Face, Civitai, PyPI, PyTorch, GitHub, npm, conda, Blender, and the Ubuntu mirror; all other outbound hosts are blocked, which prevents pulling assets from private S3 buckets or arbitrary URLs directly from the GPU box.
- **Acceptable-use enforcement**: Crypto mining triggers immediate termination and workspace blocking.

## Sume AI pricing: 0% markup model rates, top-up fees, and subscription math {#sume-ai-pricing}

**Sume AI pricing** bills third-party models at each provider's published list rate (rounded up to $0.0001) from one shared USD balance, while adding a **2.9% + $0.30** payment fee (capped at 3%) on top-ups and expiring unused monthly credits.

That billing boundary separates agent orchestration from media compute. Your Claude or ChatGPT subscription covers the coding agent loop; every image, video second, audio track, and cloud Blender GPU second reserves funds from your Sume workspace balance on submission, settles on completion, and refunds in full if a job fails or cancels.

Choosing between monthly plans and pay-as-you-go top-ups comes down to rollover rules versus the card fee:

| Payment Path | Price | Balance Expiration | Extra Fee | Published Max Output at Lowest-Cost Setting |
|---|---|---|---|---|
| **Pay-as-you-go Top-Up** | Custom ($5+ / $100 / $200 / $600 / $1,000) | **365 days** from purchase | **2.9% + $0.30** (max 3%; e.g. $51.50 for $50 balance; waived on Enterprise) | $100 top-up = 2,976 Nano Banana 3 (1K) · 98 Seedance 2.6 (720p 4s) · 1,000 HappyWan (480p 2s) |
| **Pro (Monthly)** | $20 / month | Resets monthly (**no rollover**) | Plan subscription fee | 595 Nano Banana 3 (1K) · 19 Seedance 2.6 (720p 4s) · 200 HappyWan (480p 2s) |
| **Max (Monthly)** | $100 / month | Resets monthly (**no rollover**) | Plan subscription fee | 2,976 Nano Banana 3 (1K) · 98 Seedance 2.6 (720p 4s) · 1,000 HappyWan (480p 2s) |
| **Ultra (Monthly)** | $200 / month | Resets monthly (**no rollover**) | Plan subscription fee | 5,952 Nano Banana 3 (1K) · 197 Seedance 2.6 (720p 4s) · 2,000 HappyWan (480p 2s) |

A $100 Max monthly subscription and a $100 top-up yield the exact same output ceiling (2,976 Nano Banana 3 1K images or 98 four-second 720p Seedance 2.6 clips), except the top-up stays valid for a full year for an extra $3.00 processing fee while monthly credits vanish if unused. Monthly plans remain relevant only when a team consistently burns the full tier each month and wants the higher concurrency allowances advertised on Sume's pricing page.

### Provider-rate breakdown across Sume's 155-model catalog

Sume's model directory lists **155 models** across five categories (62 Video, 41 Image, 32 3D, 19 Lipsync, and 1 Captions). Checking Sume's live API rate card on December 25, 2026 shows how steeply resolution and audio flags change per-clip spend—making MCP `dry_run` / `estimate_video_cost` and CLI `--max-usd` essential before letting an agent render a 20-shot storyboard:

| Model Family | Resolution / Tier | Sume Rate (0% Markup) | 10-Second Clip / 10-Image Cost | Notes |
|---|---|---|---|---|
| **ByteDance Seedance 2.6** | 720p / 1080p / 4K | $0.2527 / $0.6221 / $1.0109 per s | $2.53 / $6.22 / $10.11 | 4K costs 4.0× 720p; successor to [Seedance 2.5 API](/tutorials/seedance-2-5-api/); Flash at $0.1015–$0.2041/s |
| **Kling 4.5** | 480p / 720p / 1080p / 2K / 4K | $0.0660 / $0.1570 / $0.2460 / $0.2820 / $0.5490 per s | $0.66 / $1.57 / $2.46 / $2.82 / $5.49 | Mirrors draft-at-480p, finish-at-4K math in our [Kling 4.5 Preview pricing breakdown](/tutorials/kling-4-5-preview-pricing/) |
| **Google Veo 3.1** | 720p or 1080p (audio off / on) | $0.2000 / $0.4000 per s | $2.00 / $4.00 | Enabling native audio doubles per-second spend; Fast $0.08–$0.12/s, Lite $0.03–$0.08/s |
| **HappyWan** | 480p / 720p / 1080p | $0.0500 / $0.1000 / $0.2000 per s | $0.50 / $1.00 / $2.00 | Low-cost draft option; see [HappyWan API pricing and benchmarks](/tutorials/happywan-api-pricing/) |
| **Meta Muse Video 2** | 720p | $0.0800 per s | $0.80 | Matches the 720p ceiling noted in our [Muse Video 2 benchmark audit](/tutorials/muse-video-2-benchmark/) |
| **Alibaba Wan 3.0** | 480p / 720p / 1080p | $0.0450 / $0.0900 / $0.1800 per s | $0.45 / $0.90 / $1.80 | Prime tiers run $0.0612–$0.2520/s |
| **Nano Banana 3** | 1K / 2K / 4K / 8K | $0.0336 / $0.0504 / $0.1134 / $0.3402 per image | $0.34 / $0.50 / $1.13 / $3.40 | 8K stills cost 10.1× 1K; Layers tiers match 1K/2K pricing |

In practice, each Sume surface maps to a distinct workflow: use **Sume Infinity** on Apple Silicon when an agent needs a visual canvas, editable timeline layers, or interactive cloud Blender 5.3 sessions; use **Hosted OAuth MCP** (`https://mcp.sume.com/mcp`) inside Claude Code, Codex, or Cursor for ad-hoc generation with `estimate_*_cost` quotes; and switch to **API-key MCP** (`https://api.sume.com/mcp`) or **`sumelabs/cli`** with `--max-usd` caps and 365-day top-ups whenever you need Avatar/Crawl tools, CI automation, or non-Mac machines.

## Sume MCP and Sume Infinity FAQ {#sume-mcp-faq}

### Does Sume Infinity replace Sume MCP or make your Claude/ChatGPT subscription cover video generation?

No. Sume Infinity embeds Claude Code or Codex inside a native Apple Silicon macOS workspace with a visual canvas and timeline, while Sume continues to run Hosted OAuth MCP (`https://mcp.sume.com/mcp`) and API-key MCP (`https://api.sume.com/mcp`). Your Claude or ChatGPT plan pays only for agent reasoning; every generated image, video clip, and cloud GPU second bills against your Sume USD balance.

### Why does `https://mcp.sume.com/mcp` reject API keys and miss Avatar or Crawl tools?

Sume restricts `https://mcp.sume.com/mcp` to browser OAuth sign-in (`mcp:read` and optional `mcp:write`) for personal AI clients, returning `401 api_key_not_accepted` for API keys and `tool_not_found` for Avatar, Crawl, `script_run`, `tools_list`, and `tools_schema`. Automated scripts and servers needing those tools must authenticate with a Developer API key on `https://api.sume.com/mcp` and pass `idempotency_key` on paid write calls.

### Which Sume cloud GPUs run Blender 5.3 Desktop, and when do surcharges apply?

Only three of Sume's eight GPU tiers—**L4** ($1.19/h Standard), **L40S** ($2.44/h), and **RTX PRO 6000** ($3.84/h)—support the streamed 60 fps Linux Xfce Blender 5.3 desktop; A100 through B300 are compute-only. Base per-second rates assume any-region placement, while pinning a region adds **+15%** for the US, Europe, or Asia-Pacific and **+75%** for Japan or South Korea.

### Does Sume's 0% markup pricing have any fees or credit expiration?

Yes. Model jobs draw at the provider's published list rate (rounded up to $0.0001) with automatic refunds on failed or canceled runs, but top-ups carry a **2.9% + $0.30 payment processing fee** (capped at 3%; waived on Enterprise) and last 365 days, while monthly plans ($20 Pro, $100 Max, $200 Ultra) reset every month with zero rollover.

## References {#references}

1. Sume, Inc., [Sume Infinity: Creative environment for the agent era](https://www.sume.com/infinity) (and stable macOS download endpoint checked December 25, 2026).
2. Sume Docs, [MCP overview, quickstart, and tools & gates](https://docs.sume.com/mcp) (checked December 25, 2026).
3. Sume, Inc., [Sume Cloud GPU machines and Blender 5.3 Desktop specs](https://www.sume.com/gpu) (checked December 25, 2026).
4. Sume Docs, [Billing, 0% markup, and Payment Processing Fee](https://docs.sume.com/billing) and [Sume API live rate card](https://www.sume.com/sume-api) (checked December 25, 2026).
5. Sume Docs, [Sume CLI overview and agent skills (`sumelabs/cli`)](https://docs.sume.com/cli) (checked December 25, 2026).
