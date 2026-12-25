---
layout: article-sky
article_variant: research-review
lang: en
title: "HeyGen Computer: MCP Architecture, Setup, and 10-Tier Credit Pricing"
seo_title: "HeyGen Computer: MCP Architecture, Setup & Credit Pricing"
description: "HeyGen Computer architecture and billing audit: 102 MCP tools, Claude/Cursor setup, dual-connector HyperFrames limits, OAuth blocks, and Seedance 2.6 rates."
keywords: "heygen computer, heygen mcp, heygen mcp server, heygen hyperframes, hyperframes pricing"
tags: [heygen, mcp, ai-video, seedance, hyperframes, creative-agents]
categories: [ai-tools]
permalink: /tutorials/heygen-computer/
thumbnail: "/images/heygen-computer/cover.jpg"
og_image: "/images/heygen-computer/cover.jpg"
date: 2026-12-25
last_modified_at: 2026-12-25
author_name: "AgentsPulse Editorial Team"
cover_alt: "Official HeyGen Computer launch artwork showing the HeyGen Computer title with a glowing terminal cursor on a dark geometric tile grid"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Video agent MCP & credit audit"
research_scope: "HeyGen Computer product page & live credit calculator (heygen.com/heygen-computer, Dec 25, 2026) · HeyGen Remote MCP Overview (developers.heygen.com/docs/mcp/overview, 102 documented tools) · HeyGen Pricing & Seedance 2.6 model docs · HeyGen Enterprise & HyperFrames hosted MCP documentation"
scope_note: "Audited December 25, 2026 against HeyGen's live product pages, embedded 10-row calculator data, official Noticeable launch post (December 23, 2026), Help Center comparison, and MCP developer reference. Because HeyGen Computer launched on December 22–23, 2026, no independent multi-day hands-on stress test exists yet; every credit figure, tool contract, and access restriction below comes from documented vendor specifications checked on December 25, 2026."
dek: "HeyGen launched HeyGen Computer on December 22–23, 2026, exposing 102 remote MCP tools, persistent brand files, HyperFrames video assembly, and seven video models inside ChatGPT, Claude, Cursor, and Codex. Behind the zero-markup Seedance 2.6 headline sit four operational constraints that determine whether teams can actually ship with it: 9 of 10 calculator tiers exclude Free accounts, Seedance 2.6 jumps 2.44x in credit burn from 720p to 1080p, HyperFrames Pro/Max plans do not cover the HyperFrames MCP connector, and OAuth blocks n8n, Make, Zapier, and custom apps outright."
key_takeaways:
  - "HeyGen Computer routes personal AI agents (ChatGPT, Claude, Codex, Cursor, Gemini CLI, Muse, Grok, Lovable, Manus) through one OAuth-authenticated remote MCP server at https://mcp.heygen.com/mcp/v1/ with 102 documented tools across 18 categories, including 100-item batch endpoints."
  - "HeyGen operates two separate remote MCP connectors with a billing boundary that trips up teams: HeyGen Computer (mcp/v1) and HyperFrames by HeyGen (mcp/hyperframes, Beta) both bill against the connected HeyGen account plan—standalone HyperFrames Pro ($25/mo) and Max ($59/mo) subscriptions do not apply to the MCP connector."
  - "Live calculator data on heygen.com/heygen-computer lists 10 model/resolution tiers from 4 credits (HeyGen Video 1, 768p, 5s) to 61 credits (Seedance 2.6, 1080p, 5s); only HeyGen Video 1 at 768p is unlocked on the Free plan, and upgrading Seedance 2.6 from 720p (25 credits, ~$1.21 on Creator) to 1080p (61 credits, ~$2.95) cuts a 600-credit Creator month from 24 clips to 9."
  - "Self-hosted MCP clients, MCP gateways, custom apps, n8n, Make, and Zapier cannot authenticate to HeyGen Computer—they receive Invalid redirect_uri: not registered for this client and must use the pay-as-you-go REST API ($5 starting tier) with an API key."
  - "Four documented MCP contract caveats affect production prompts: duration: 'auto' caps HeyGen Video 1 clips at 8–15s (requiring explicit duration for 16–30s), edit_version in send_video_agent_message does not lock concurrent edits, media tools reject local/sandbox paths (/mnt/data/...), and create_video_from_avatar defaults to Avatar IV until January 1, 2027."
article_toc:
  - id: "heygen-computer-architecture"
    label: "MCP Architecture & Workspace"
  - id: "heygen-computer-vs-mcp-hyperframes-api"
    label: "Computer vs MCP, HyperFrames & API"
  - id: "heygen-mcp-setup"
    label: "Setup: Claude, Codex, Cursor & ChatGPT"
  - id: "heygen-computer-pricing"
    label: "Pricing & 10-Tier Credit Math"
  - id: "heygen-mcp-limits"
    label: "OAuth Wall & API Pitfalls"
  - id: "heygen-computer-faq"
    label: "FAQ"
  - id: "references"
    label: "References"
faq_schema:
  - question: "Does HeyGen Computer require an API key or separate subscription?"
    answer: "No. HeyGen Computer authenticates through OAuth on supported personal AI agents (ChatGPT, Claude, Cursor, Codex, Gemini CLI, Muse, and others) and bills against your existing HeyGen web plan credits. However, custom apps, MCP gateways, and automation platforms like n8n, Make, or Zapier cannot use OAuth and require a HeyGen API key on separate pay-as-you-go billing starting at $5."
  - question: "Do HyperFrames Pro or Max plans work with the HyperFrames MCP connector?"
    answer: "No. HeyGen's Help Center states that the hosted HyperFrames by HeyGen MCP connector (https://mcp.heygen.com/mcp/hyperframes/) bills against the HeyGen plan of the connected account (3 connector videos per month on HeyGen Free), and standalone HyperFrames Pro ($25/month) and Max ($59/month) subscriptions do not apply to the connector."
  - question: "How much does Seedance 2.6 actually cost in HeyGen Computer?"
    answer: "According to HeyGen Computer's live cost calculator checked December 25, 2026, Seedance 2.6 is restricted to paid plans and costs 25 credits for a 5-second 720p clip (~$1.21 at Creator's $29/month for 600 credits, or 24 clips/month) and 61 credits for a 5-second 1080p clip (~$2.95 on Creator, or 9 clips/month—a 2.44x increase). Longer durations and reference media adjust credit burn."
  - question: "Why does HeyGen MCP return Invalid redirect_uri: not registered for this client?"
    answer: "HeyGen restricts Remote MCP OAuth sign-in to supported personal AI agent clients connecting to your own HeyGen account and does not register custom redirect URIs or approve third-party clients. Any self-hosted MCP client, custom web app, MCP gateway, Make, Zapier, or n8n workflow hits this error and must switch to the HeyGen REST API with an API key."
related_research:
  - url: "/tutorials/luma-agents-build-architecture/"
    title: "Luma Agents and Luma Build: Canvas Architecture, Remix Forks, and Credit Pricing"
    description: "Compare HeyGen's chat-and-MCP video workspace against Luma's canvas-native agent and prompt-built app model."
  - url: "/tutorials/seedance-2-5-api/"
    title: "Seedance 2.5 API Pricing and Video Benchmarks"
    description: "Baseline specs and pricing for Seedance 2.5 before ByteDance's December 16, 2026 Seedance 2.6 release."
  - url: "/tutorials/kling-4-5-preview-pricing/"
    title: "Kling 4.5 Preview Pricing vs Kling 4.0"
    description: "Per-second pricing breakdown for Kling 4.5 Preview, one of the paid partner models routed inside HeyGen Computer."
---

**HeyGen Computer** launched on December 22–23, 2026 as a hosted Model Context Protocol (MCP) workspace that lets ChatGPT, Claude, Cursor, Codex, Gemini CLI, and other compatible agents generate, edit, localize, and batch-render videos directly inside chat without API keys or local servers. HeyGen reported on December 23, 2026 that more than one in four videos on its platform are now generated by an AI agent, and positioned the release around persistent project files, style memory, built-in **HyperFrames** editing, and ByteDance's **Seedance 2.6** priced at cost with zero markup.

Engineers and creative operations teams evaluating **HeyGen Computer** need exact architectural and billing details that are spread across five separate HeyGen surfaces: the launch landing page, its embedded 10-row credit calculator, the 102-tool MCP developer reference, the Help Center connector guide, and the Enterprise pilot page. This technical audit joins the [AgentsPulse AI tools archive](/), extending our analysis of creative agent workspaces such as [Luma Agents and Luma Build's canvas-native architecture](/tutorials/luma-agents-build-architecture/) and [Ideogram Canvas's node-based DAG credit math](/tutorials/ideogram-canvas/) to HeyGen's chat-first MCP execution model.

## HeyGen Computer architecture: 102 MCP tools, workspace state, and HyperFrames {#heygen-computer-architecture}

**HeyGen Computer** wraps HeyGen's v3 video, avatar, voice, translation, and batch backends behind a single hosted remote MCP server (`https://mcp.heygen.com/mcp/v1/`) paired with a persistent workspace ("Computer tab") and an HTML-to-MP4 editing layer powered by **HyperFrames**.

When an agent connects over OAuth, HeyGen's MCP overview documents **102 tools across 18 functional groups**, covering Video Agent orchestration (8 tools), core video creation and scene inspection (9), API-ready templates (7), audio search (1), video translation (6), AI clipping (4), asynchronous 100-item batch jobs across videos, translations, lipsyncs, and asset uploads (13 total across four batch groups), user billing lookup (1), avatar and consent management (15), direct-to-S3 asset uploads (4), folders (2), lipsync (5), brand kits and pronunciation glossaries (10), direct model inference for voice and video (15), and filler-word removal (2).

<figure>
<img src="/images/heygen-computer/heygen-computer-architecture.png" alt="Architecture diagram of HeyGen Computer showing supported personal agents connecting via OAuth to two separate remote MCP servers (mcp/v1 with 102 tools and mcp/hyperframes beta), third-party apps and automation tools like n8n, Make, and Zapier blocked with Invalid redirect_uri and routed to the REST API, and how HeyGen web plan credits stay isolated from HyperFrames Pro and Max plans" width="1600" height="907" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>HeyGen Computer execution stack, dual remote MCP endpoints, OAuth redirect_uri boundary, and billing isolation between HeyGen web plans and HyperFrames Studio subscriptions. Diagram: AgentsPulse, synthesized from HeyGen MCP Overview, Help Center, HyperFrames Docs, and Pricing (checked December 25, 2026).</em></figcaption>
</figure>

Inside chat, HeyGen structures execution as a five-stage loop: **Ask** (plain prompt, slash skill, or attached page/deck/doc), **Plan** (the agent pulls your saved avatar, voice, and brand kit and asks one clarifying question such as target aspect ratio), **Run** (multi-step execution across video, voice, and caption tools), **Review** (returning early drafts—such as the first 3 of 30 ad variants—so you can shorten hooks or adjust pacing before rendering the remainder), and **Finished** (saving final MP4s, source files, and reusable `~/skills` recipes such as `/ad-variants`, `/launch-video`, `/weekly-recap`, or `/translate` back into the Computer tab).

For post-generation assembly, HeyGen pairs generative video models with **HyperFrames**, its Apache-2.0 open-source framework (`heygen-com/hyperframes`, v0.10.55) that represents motion graphics, titles, captions, and cut lists as standard HTML, CSS, and JavaScript, then seeks frames deterministically in headless Chrome and encodes MP4 output via FFmpeg. That separation matters architecturally: generative models produce raw clips or talking-head takes, while HyperFrames handles deterministic layout, captions, and timeline edits that an LLM can patch as code without re-rolling diffusion seeds.

### Persistent workspace memory and multi-model routing

The Computer tab stores five shared object classes across sessions: **Files & Footage**, **Brand Kit** (logos, colors, heading/body fonts—which can also be auto-imported from a public website via `create_brand_kit`), **Avatars** (stock, photo, or consented digital twins on Avatar 6), **Voices** (instant or professional clones on HeyGen Voice 1), and **Past Projects**. Alongside HeyGen's proprietary models (**HeyGen Video 1**, **Avatar 6**, and **HeyGen Voice 1**), the execution layer routes to six partner video models—ByteDance's **Seedance 2.6** (released December 16, 2026), Kuaishou's **Kling 4.5 Preview**, Google's **Veo 3.1**, Meta's **Muse Video 2**, Sand.ai's **MAGI-2**, and Alibaba's **HappyWan**—either by explicit model selection or an **Auto** router.

## HeyGen Computer vs HeyGen MCP, HyperFrames, and REST API {#heygen-computer-vs-mcp-hyperframes-api}

**HeyGen Computer** and **HeyGen MCP** are the same product (`https://mcp.heygen.com/mcp/v1/`), whereas **HyperFrames by HeyGen** (`https://mcp.heygen.com/mcp/hyperframes/`) is a separate beta MCP connector, the **ChatGPT plugin** is a packaged distribution of the same `mcp/v1` server, and the **HeyGen REST API** is the only path allowed for custom apps and workflow automation platforms.

Teams regularly confuse the two HeyGen connectors appearing inside Claude and ChatGPT connector directories. HeyGen's Help Center spells out a sharp billing and scope boundary between all five surfaces:

| Surface | Endpoint / Entry | Best For | Auth & Client Access | Billing Pool & Catch |
|---|---|---|---|---|
| **HeyGen Computer (HeyGen MCP)** | `https://mcp.heygen.com/mcp/v1/` | Avatars, digital twins, voices, Video Agent, translations, multi-model video clips in chat | OAuth on supported personal AI agents (Claude, Cursor, Codex, Gemini CLI, Muse, Grok, Lovable, Manus) | Draws from your **HeyGen web plan** credits; 9 of 10 calculator model tiers require Creator or Pro |
| **ChatGPT / Codex Plugin** | Official ChatGPT & Codex plugin directory (`@HeyGen Computer`) | Fastest zero-config chat setup inside ChatGPT (including OpenAI Dots) and Codex app | One-click OAuth; includes HeyGen's video skills | Same **HeyGen web plan** credits; not a separate product |
| **HyperFrames by HeyGen (MCP Beta)** | `https://mcp.heygen.com/mcp/hyperframes/` | Conversational HTML-to-MP4 motion graphics, animated titles, captions, website-to-video | OAuth in Claude directory, ChatGPT Business/Enterprise/Edu custom MCP, or Grok | Bills against your **HeyGen plan** (3 connector videos/mo on Free). **HyperFrames Pro ($25/mo) and Max ($59/mo) do NOT apply to the MCP connector** |
| **HyperFrames Studio / Local CLI** | `hyperframes.studio` / `heygen-com/hyperframes` | Full local HTML source editing, unlimited local FFmpeg renders, custom CI/CD pipelines | Local CLI (Apache-2.0) or HyperFrames Studio account | Free ($0, 5,000 start credits, unlimited local exports); Pro ($25/mo, 25k credits) & Max ($59/mo, 60k credits) are separate from HeyGen |
| **HeyGen REST API & CLI** | `developers.heygen.com` / `heygen-cli` (Go) | Custom SaaS products, multi-tenant apps, MCP gateways, n8n, Make, Zapier | API key (`x-api-key`), webhooks, reserved compute, higher concurrency | Separate pay-as-you-go API billing starting from **$5** |

That third row is the single most expensive trap for creative engineering teams. If a team already pays for **HyperFrames Pro** ($25/month for 25,000 Studio credits) or **HyperFrames Max** ($59/month; $49 first month for 60,000 credits) and connects the hosted **HyperFrames by HeyGen** MCP connector inside Claude or ChatGPT, those Studio credits sit unused—the connector checks the connected HeyGen web plan instead and caps Free accounts at 3 connector videos per month. Teams that want local file control, unlimited local exports, or deterministic debugging without cloud connector caps should run the local open-source HyperFrames CLI directly alongside Claude Code or Codex.

A second architectural split mirrors the trade-off we documented in [Luma Agents vs. node-based creative tools](/tutorials/luma-agents-build-architecture/): **HeyGen Computer** lives inside the user's existing general-purpose AI client (so your agent can pull records from Airtable, Jira, Confluence, or a local codebase in the same conversation and feed them straight into video generation, or even trigger scheduled tasks inside [OpenAI Dots](/tutorials/chatgpt-dots-texting/)), whereas Luma Build and Ideogram Canvas keep agents inside a dedicated visual board. The trade-off is that HeyGen's chat-first MCP layer exposes no interactive visual timeline inside Claude or Cursor unless you open the resulting project in HeyGen's web editor or edit HyperFrames HTML locally.

## HeyGen MCP setup for Claude Code, Codex, Cursor, and ChatGPT {#heygen-mcp-setup}

Connecting **HeyGen Computer** takes one CLI command, a four-line JSON block, or a plugin install depending on your client, followed by a single HeyGen OAuth browser login—with no API key and no local MCP server to run.

HeyGen documents the following exact configurations for developer and chat clients against `https://mcp.heygen.com/mcp/v1` (with optional trailing slash):

### CLI and IDE agent setup (Claude Code, Codex, Cursor, Gemini CLI)

**Claude Code** (registers the hosted Streamable HTTP endpoint in one command):

```bash
claude mcp add --transport http heygen https://mcp.heygen.com/mcp/v1
```

**Codex CLI** (or install the official HeyGen plugin inside the Codex desktop app):

```bash
codex mcp add heygen --url https://mcp.heygen.com/mcp/v1
```

**Cursor** (add to `mcp.json`, or install from the Cursor marketplace):

```json
{
  "mcpServers": {
    "heygen": {
      "url": "https://mcp.heygen.com/mcp/v1"
    }
  }
}
```

**Gemini CLI** (add to `settings.json`; notice the `httpUrl` key rather than `url`):

```json
{
  "mcpServers": {
    "heygen": {
      "httpUrl": "https://mcp.heygen.com/mcp/v1"
    }
  }
}
```

After saving the config, start a session and complete the OAuth prompt with your HeyGen account. Verify the connection by asking your agent to call `get_current_user` (which returns your profile and remaining credit balance) or `list_avatar_groups` before triggering paid renders.

### ChatGPT, Claude Web, and OpenAI Dots setup

For **ChatGPT**, HeyGen recommends installing the official **HeyGen Computer** plugin from the ChatGPT plugin directory instead of adding a custom MCP URL manually, because the directory plugin bundles HeyGen's video skills and avoids the custom-MCP plan gate (HeyGen's HyperFrames docs note that custom MCP servers on ChatGPT web are limited to Business, Enterprise, and Edu plans, with Business restricted to workspace admins and owners). Once authorized, invoke `@HeyGen Computer` or a skill like `/ad-variants` inside any chat—or inside **OpenAI Dots** for recurring tasks such as weekly recap videos if your ChatGPT plan includes Dots.

<figure>
<img src="/images/heygen-computer/chatgpt-mcp-workflow.jpg" alt="Official HeyGen MCP screenshot inside ChatGPT showing a user prompt asking @HeyGen for a 30-second coffee shop weekend promo with scenes, B-roll, and music, and HeyGen returning a finished four-scene video with thumbnails and captions" width="1680" height="1120" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>HeyGen's chat-first MCP execution inside ChatGPT: a single prompt generates four scenes, B-roll, captions, and music directly in the conversation thread. Image: HeyGen (heygen.com/model-context-protocol).</em></figcaption>
</figure>

For **Claude Web and Desktop**, open **Customize → Connectors**, choose **Add custom connector**, paste `https://mcp.heygen.com/mcp/v1/`, and sign in with HeyGen OAuth (or connect **HyperFrames by HeyGen** separately from Claude's connector directory when you want HTML motion graphics). Other supported OAuth clients—**Muse**, **Grok**, **Lovable**, **Manus**, and **Superhuman**—follow the same custom MCP URL + OAuth flow.

## HeyGen Computer pricing: 10-tier credit rates and Seedance 2.6 cost math {#heygen-computer-pricing}

**HeyGen Computer** charges no extra platform fee on top of HeyGen web subscriptions, yet its live credit calculator reveals two decisive cost constraints: **9 of 10 model/resolution tiers are locked to paid plans**, and **Seedance 2.6 jumps 2.44x in credit burn** when moving from 720p (25 credits) to 1080p (61 credits).

On HeyGen's live pricing page checked December 25, 2026, individual plans are billed monthly as follows (annual billing advertises two months free and accumulates unused credits until the annual renewal date, whereas monthly credits roll over for one cycle only and expire upon cancellation):

- **Free ($0/month):** 3 watermarked videos/month, max 1 minute each, Avatar 6 and Video Agent access, 1 custom video avatar, 30+ languages. In HeyGen Computer's calculator, only **HeyGen Video 1 at 768p** is unlocked on Free.
- **Creator ($29/month):** **600 credits/month** (~$0.0483/credit at monthly list price), 1080p export, watermark removed, max 30 minutes/video, Avatar 6 Turbo, HeyGen Video 1, up to 10 hours TTS, 175+ languages.
- **Pro ($49/month base tier):** **1,000 credits/month** (~$0.0490/credit at $49/month, scaling across tiers up to 100,000 credits/month at $4,300/month, or $0.0430/credit). Adds Avatar 6 Pro, 1 Professional Voice Clone, Cinematic Avatars, 4K export, 16+ hours TTS, and faster processing.
- **Enterprise:** Custom contract with a **14-day pilot** (HeyGen Pro active while security review runs in parallel), zero-training default on enterprise data, **Identity Vault** on-camera likeness verification, and SOC 2 Type II, SOC 3, HIPAA, GDPR, CCPA, EU AI Act, EU-US DPF, and Zero Data Retention compliance documentation via HeyGen's Trust Center.

Extracting the full 10-row rate table embedded in HeyGen Computer's live cost calculator shows exact per-clip credits, Free-tier eligibility, and implied monthly clip budgets and dollar costs (computed at Creator's $29/600-credit monthly rate of $0.0483/credit):

<figure>
<img src="/images/heygen-computer/heygen-computer-credits.png" alt="Horizontal bar chart of all 10 official video model and resolution tiers from HeyGen Computer's live credit calculator, ranging from 4 credits for HeyGen Video 1 at 768p (the only Free tier option) up to 61 credits for Seedance 2.6 at 1080p" width="1600" height="880" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Per-clip credit cost and approximate Creator monthly unit cost ($29 / 600 credits) across all 10 official model/resolution rows in HeyGen Computer's calculator. Chart: AgentsPulse, from heygen.com/heygen-computer live calculator data (checked December 25, 2026).</em></figcaption>
</figure>

| Model | Resolution & Clip Length | Credits / Clip | Free Plan? | Est. Cost / Clip (Creator $29/600 cr) | Est. Cost / Sec | Clips / Mo (Creator 600 cr) | Clips / Mo (Pro 1,000 cr) |
|---|---|---|---|---|---|---|---|
| **HeyGen Video 1** | 768p, 5s | **4** | Yes | ~$0.19 | ~$0.039 | 150 | 250 |
| **HeyGen Video 1** | 1080p, 5s | **8** | Paid only | ~$0.39 | ~$0.077 | 75 | 125 |
| **Muse Video 2** | 720p, 5s | **10** | Paid only | ~$0.48 | ~$0.097 | 60 | 100 |
| **MAGI-2** | 1080p, 5s | **10** | Paid only | ~$0.48 | ~$0.097 | 60 | 100 |
| **HappyWan** | 720p, 5s | **12** | Paid only | ~$0.58 | ~$0.116 | 50 | 83 |
| **HappyWan** | 1080p, 5s | **24** | Paid only | ~$1.16 | ~$0.232 | 25 | 41 |
| **Seedance 2.6** | 720p, 5s | **25** | Paid only | ~$1.21 | ~$0.242 | 24 | 40 |
| **Veo 3.1** | 720p, 8s | **39** | Paid only | ~$1.89 | ~$0.236 | 15 | 25 |
| **Kling 4.5 Preview** | 1080p, 10s | **57** | Paid only | ~$2.75 | ~$0.275 | 10 | 17 |
| **Seedance 2.6** | 1080p, 5s | **61** | Paid only | ~$2.95 | ~$0.589 | 9 | 16 |

*Note: All credit rows come directly from `heygen.com/heygen-computer` on December 25, 2026. Monthly clip counts floor `plan_credits / clip_credits` assuming 100% of credits go to single-setting clips; HeyGen notes that longer durations and reference media change actual credit consumption.*

Three practical budgeting takeaways jump out of that table. First, HeyGen markets **Seedance 2.6** (ByteDance's December 16, 2026 follow-up to [Seedance 2.5](/tutorials/seedance-2-5-api/), supporting 4–30s clips, up to 50 multimodal references—30 images, 10 videos, 10 audio files—native 10+ language dialogue, timestamp editing, and 480p draft through 10-bit 4K) as priced "at cost, with zero markup." HeyGen does not publish ByteDance's upstream wholesale rate card to verify zero markup independently, and at **$0.59/second** for 1080p 5-second clips, a 30-variant ad batch in 1080p Seedance 2.6 would burn **1,830 credits**—exceeding an entire base Pro monthly allowance (1,000 credits) in a single prompt. Drafting first at **720p Seedance 2.6** (25 credits, ~$0.24/sec) or routing B-roll through **MAGI-2** (10 credits at 1080p; see our [MAGI-2 architecture review](/tutorials/magi-2-ai/)), **Muse Video 2** (10 credits at 720p; see [Muse Video 2 benchmarks](/tutorials/muse-video-2-benchmark/)), **HappyWan** (12–24 credits; see [HappyWan API pricing](/tutorials/happywan-api-pricing/)), or **Kling 4.5 Preview** (57 credits for 10 seconds at 1080p, ~$0.28/sec; see [Kling 4.5 Preview pricing](/tutorials/kling-4-5-preview-pricing/)) preserves 2x–6x more monthly volume before committing to final 1080p renders.

Second, **HyperFrames pricing** stays completely separate when you use HyperFrames Studio ($0 Free with 5,000 start credits and unlimited local exports; $25/month Pro with 25,000 credits; $59/month Max—$49 first month—with 60,000 credits). Buying HyperFrames Pro will not raise your **HeyGen Computer** or **HyperFrames MCP** credit pool. Third, while HeyGen's Enterprise page illustrates declining per-video costs once agents reuse saved project assets and tuned `~/skills`, HeyGen has not published independent benchmark measurements quantifying that cost reduction across repeated runs.

## HeyGen MCP server limits: OAuth blocks, duration caps, and concurrency pitfalls {#heygen-mcp-limits}

Production engineers wiring **HeyGen Computer** into agentic workflows hit six documented constraints inside HeyGen's MCP overview (`developers.heygen.com/docs/mcp/overview`) that determine whether a workflow belongs on Remote MCP or the REST API.

### Hard OAuth wall for automation tools and MCP gateways

HeyGen's Remote MCP server (`https://mcp.heygen.com/mcp/v1/`) only permits OAuth login from supported personal AI clients connecting to the user's own HeyGen account. Custom web apps, multi-tenant platforms, self-hosted MCP clients, [stateless MCP agent gateways](/tutorials/stateless-mcp-agent-gateway/), **Make**, **n8n**, and **Zapier** fail with `Invalid redirect_uri: not registered for this client`. HeyGen explicitly states that it does not register third-party redirect URIs or approve external clients for Remote MCP; teams building automated pipelines or SaaS integrations must authenticate with an API key against the REST API or `heygen-cli` on separate pay-as-you-go billing ($5 starting tier).

### Five tool-contract pitfalls to handle in agent prompts

Even inside approved clients like Claude Code, Cursor, and Codex, five tool contracts in the 102-tool schema require explicit guardrails in your prompts or custom skills:

1. **`duration: "auto"` caps clips at 8–15 seconds.** On `text_to_video`, `image_to_video`, and `reference_to_video`, HeyGen Video 1 supports 5–30 seconds on all plans (and `happywan-prime` supports 2–45 seconds), yet omitting an explicit duration defaults `auto` to 8–15 seconds. Prompts asking for a 20- or 30-second clip must pass an explicit numeric duration parameter.
2. **`edit_version` is not a document lock.** Calling `send_video_agent_message` with a scene `edit_plan` retrieved from `get_video_scenes` sends an `edit_version`, yet HeyGen documents that `edit_version` does not lock the underlying document—two concurrent edits referencing the same version can both be accepted, creating last-write or split-scene surprises compared to strict [MCP document-locking patterns](/tutorials/payload-mcp-plugin-document-locks/). In addition, `get_video_scenes` returns `409 resource_not_ready` while an editor document is still preparing, so agents must retry after state transitions.
3. **No local or sandbox file paths.** Media parameters across `create_video_from_image`, `create_digital_twin`, `create_photo_avatar`, `image_to_video`, and `reference_to_video` reject `/mnt/data/...` and `file://` paths. Agents must either pass a public `https://` URL or run the two-step direct-to-S3 upload (`create_asset_upload` → HTTP `PUT` to the presigned URL → `complete_asset_upload`, or `create_asset_upload_batch` for up to 100 files) and pass the returned `asset_id`.
4. **Avatar engine default flips on January 1, 2027.** In `create_video_from_avatar`, omitting `engine` routes to **Avatar IV** until January 1, 2027 and switches to **Avatar 6** afterward. Workflows that need Avatar 6 immediately—or deterministic behavior across the year boundary—should set `engine` explicitly.
5. **Voice, consent, and polling caps.** `create_speech` and `convert_speech` enforce a rate limit of **30 requests per minute per workspace member** (and OAuth calls to `convert_speech` require a paid plan with up to 300 seconds of source audio). `create_professional_voice` requires at least 20 minutes of training audio (up to 10 files, 1.5 GB total) and speaks exclusively on `heygen-voice-1`. Private digital twins require subject approval via a `create_avatar_consent` browser link that expires in **24 hours**, and model-video tools (`text_to_video`, `image_to_video`, `reference_to_video`) must be polled with `get_model_video` rather than `get_video` (recommended 30-second interval).

## HeyGen Computer FAQ {#heygen-computer-faq}

### Does HeyGen Computer require an API key or separate subscription?

No. HeyGen Computer connects to supported personal AI agents (ChatGPT, Claude, Cursor, Codex, Gemini CLI, Muse, Grok, Lovable, Manus, Superhuman) via one-time HeyGen OAuth and consumes credits from your existing HeyGen web plan. Custom apps, MCP gateways, Make, n8n, and Zapier cannot use Remote MCP and require a HeyGen API key on separate pay-as-you-go API billing starting at $5.

### Do HyperFrames Pro or Max plans work with the HyperFrames MCP connector?

No. According to HeyGen's Help Center, the hosted HyperFrames by HeyGen MCP connector (`https://mcp.heygen.com/mcp/hyperframes/`) bills against the connected HeyGen account plan (capped at 3 connector videos per month on HeyGen Free), and standalone HyperFrames Studio Pro ($25/month) or Max ($59/month) subscriptions do not apply to the MCP connector.

### How much does Seedance 2.6 actually cost in HeyGen Computer?

On HeyGen Computer's live calculator checked December 25, 2026, Seedance 2.6 is restricted to paid plans and costs **25 credits** for a 5-second 720p clip (~$1.21 at Creator's $29/600-credit monthly tier, or 24 clips/month) and **61 credits** for a 5-second 1080p clip (~$2.95 on Creator, or 9 clips/month—2.44x higher than 720p). Longer durations and reference files adjust credit usage.

### Why does HeyGen MCP return `Invalid redirect_uri: not registered for this client`?

HeyGen restricts Remote MCP OAuth authentication to supported personal AI agent clients and does not register custom redirect URIs for third-party applications, self-hosted MCP clients, MCP gateways, or workflow tools like n8n, Make, and Zapier. Those integrations must switch to the HeyGen REST API using an API key.

## References {#references}

1. HeyGen, [HeyGen Computer: Give Your AI Agent a Computer to Make Videos](https://www.heygen.com/heygen-computer) — Product page, workspace workflow, FAQ schema, and embedded 10-row credit rate calculator (checked December 25, 2026).
2. HeyGen Developer Documentation, [Remote MCP Overview](https://developers.heygen.com/docs/mcp/overview) — OAuth endpoint (`https://mcp.heygen.com/mcp/v1/`), 102 documented tools across 18 categories, OAuth `redirect_uri` restrictions, and tool contract limits (checked December 25, 2026).
3. Tony Faccenda (HeyGen Updates), [Introducing HeyGen Computer](https://heygen.noticeable.news/publications/introducing-heygen-computer) — Official launch changelog covering supported models, file system, memory, HyperFrames editing, and Creator/Pro availability (December 23, 2026).
4. HeyGen, [Pricing Plans for Creators and Marketers](https://www.heygen.com/pricing) — Monthly and annual credit tiers ($0 Free, $29 Creator / 600 cr, $49 Pro / 1,000 cr up to $4,300 / 100k cr) and rollover rules (checked December 25, 2026).
5. HeyGen, [Seedance 2.6: AI Video Generator by ByteDance](https://www.heygen.com/models/seedance-2-6) — Seedance 2.6 specifications (December 16, 2026 release, 4–30s duration, 50 multimodal references, 480p–4K, native 10+ language audio; checked December 25, 2026).

