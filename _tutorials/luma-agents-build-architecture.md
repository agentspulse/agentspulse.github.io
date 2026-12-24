---
layout: article-sky
article_variant: research-review
lang: en
title: "Luma Agents and Luma Build: Canvas Architecture, Remix Forks, and Credit Pricing"
seo_title: "Luma Agents & Luma Build: Architecture, Pricing & Limits"
description: "Luma Agents added Luma Build on Dec 21, 2026: Skills vs Mini-Apps vs Build, remix update cutoffs, Plus/Pro/Ultra credit math, and node-canvas limits."
keywords: "luma agents, luma agents pricing, luma agents app, luma agents reviews, luma agents api"
tags: [luma-ai, luma-agents, luma-build, creative-agents, multimodal-workflow, ai-pricing]
categories: [ai-tools]
permalink: /tutorials/luma-agents-build-architecture/
thumbnail: "/images/luma-agents-build-architecture/cover.jpg"
og_image: "/images/luma-agents-build-architecture/cover.jpg"
date: 2026-12-24
last_modified_at: 2026-12-24
author_name: "AgentsPulse Editorial Team"
cover_alt: "Official Luma Build Timeline Editor running inside Luma Agents with multi-track video, audio, and caption lanes, live multiplayer cursors, and an Agent panel logging a 5-credit AI tool call alongside parallel captioning and AI Extend jobs"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Creative agent workspace & credit audit"
research_scope: "Luma Build product page & FAQ (lumalabs.ai/build, Dec 24, 2026) · Luma Build launch post (lumalabs.ai/news/introducing-luma-build, Dec 21, 2026) · Luma Pricing & Credit Rate Card (lumalabs.ai/pricing, Dec 24, 2026) · Luma Skills, Mini-Apps, and Orca/Laya engineering posts (Jun–Dec 2026)"
scope_note: "Checked December 24, 2026 against Luma's live Build page, FAQ JSON-LD, monthly and yearly pricing sheets, and direct navigation to app.lumalabs.ai/build. No independent multi-hour stress test exists yet for complex agent-built Build apps; every credit figure and access rule comes from documented vendor specifications and dated live checks."
dek: "Luma AI opened Luma Build in beta on December 21, 2026, turning Luma Agents boards into an in-canvas marketplace where creative teams prompt, remix, and run custom photo, video, and 3D apps side by side. Beneath the no-code pitch sit four engineering and billing rules that shape real adoption: remixed apps permanently detach from creator updates, unauthenticated visits to app.lumalabs.ai/build still hit a sign-up wall, paid plans start at $30/month ($25/month billed yearly), and Luma publishes per-model credit rates while leaving Build-agent coding turns unpriced."
key_takeaways:
  - "Luma Build (December 21, 2026 beta) adds a third workflow layer inside Luma Agents above plain-language Luma Skills (June 2026) and the eight fixed preset Mini-Apps (October 2026), letting teams generate interactive canvas UIs with sliders, outliners, and timelines."
  - "Luma's November 2026 Orca and Laya architecture explains how canvas-native agents edit shared boards safely: agents read structured JSON views and parent–child trees rather than screenshots alone, and the server validates batched edits during multiplayer sessions."
  - "Direct use and remixing carry different maintenance contracts: installing a community app keeps automatic creator updates, while remixing forks an isolated copy that protects the original but stops receiving upstream fixes."
  - "Paid access starts at Plus ($30/month or $25/month billed yearly for 10,000 credits), scaling to Pro ($90/month, 40,000 credits, 4x Luma Agents usage) and Ultra ($300/month, 150,000 credits, 15x usage), with enterprise beta access controlled by workspace admins."
  - "Building and running apps draw from the shared Luma credit wallet with no separate subscription, yet Luma publishes exact credit tables only for underlying models and utilities—not for the Build coding agent itself—and app.lumalabs.ai/build redirected to sign-up when checked on December 24, 2026."
article_toc:
  - id: "luma-agents-architecture"
    label: "Skills, Mini-Apps & Luma Build"
  - id: "luma-agents-app"
    label: "Launch Apps, Remix & Gate"
  - id: "luma-agents-pricing"
    label: "Pricing & Credit Burn Math"
  - id: "luma-agents-api"
    label: "Models, API & Access Rules"
  - id: "luma-agents-reviews"
    label: "Limits & Node-Canvas Comparison"
  - id: "luma-agents-faq"
    label: "FAQ"
  - id: "references"
    label: "References"
faq_schema:
  - question: "Is Luma Build free to use inside Luma Agents?"
    answer: "No. Luma's Build FAQ states that the beta rolls out initially to eligible paid plans—starting with Plus at $30/month ($25/month billed yearly for 10,000 credits)—and that Luma will evaluate expanding access to free plans as the beta progresses. Enterprise workspaces require a workspace admin to enable beta access in enterprise settings."
  - question: "What happens to creator updates when you remix a Luma Build app?"
    answer: "Using an installed app directly keeps automatic updates whenever its creator modifies it. Making a remix creates a separate copy that you can customize freely without affecting the original app, but your forked copy stops receiving future updates or bug fixes from the original creator."
  - question: "How many Luma credits does Luma Build cost to build or run an app?"
    answer: "Luma does not charge a separate subscription for Luma Build and has not published a fixed credit rate card for the Build coding agent itself. Both creating and running apps draw from your existing Luma credit balance depending on the models and utilities invoked; Luma's Timeline Editor demo UI shows an inline agent step estimate of about 5 credits for one AI tool call, while underlying video, image, audio, and layer operations follow the published rate sheet."
related_research:
  - url: "/tutorials/ideogram-canvas/"
    title: "Ideogram Canvas: Architecture, Batch Pricing & Comparisons"
    description: "Node-based multimodal DAG workflow with $10 pay-as-you-go credits, pre-run estimates, and 10x source-image multipliers."
  - url: "/tutorials/kling-4-5-preview-pricing/"
    title: "Kling 4.5 Preview Pricing vs Kling 4.0"
    description: "Per-second video rates for the Kling tiers available inside Luma Agents' shared credit wallet."
  - url: "/tutorials/seedance-2-5-api/"
    title: "Seedance 2.5 API Pricing and Video Benchmarks"
    description: "Underlying video economics for Seedance 2.5, one of the highest-credit partner models routed inside Luma Agents."
---

**Luma Agents** expanded on December 21, 2026 with **Luma Build** in beta, turning Luma's infinite creative boards into an in-canvas marketplace where teams open, remix, or prompt-build interactive photo, video, and 3D tools without leaving their project. Originating in Luma's in-house Dream Lab studio—where Blockout Buddy creator Blake Johnson noted the team kept writing ad-hoc project utilities faster than traditional product roadmaps could ship them—Luma Build ships with community-style apps such as **Blockout Buddy**, **Timeline Editor**, **Image Editor**, **Motion Studio**, **Shotroom**, and **Void**.

Creative directors and AI engineers evaluating **Luma Agents** after the Luma Build debut have to piece together critical constraints scattered across Luma's launch post, FAQ schema, engineering blogs, and credit tables. Paid access starts at $30/month ($25/month billed yearly), remixing an app permanently disconnects it from creator updates, unauthenticated requests to `app.lumalabs.ai/build` still redirected to sign-up when tested on December 24, 2026, and Luma publishes per-second and per-image model credit rates without disclosing how many credits the Build coding agent spends while generating or revising an app. This architecture and billing audit joins the [AgentsPulse AI tools archive](/), complementing our teardown of [Ideogram Canvas's explicit node-based workflow and batch credit multipliers](/tutorials/ideogram-canvas/) with Luma's conversational, prompt-built app alternative.

## Luma Agents architecture: Skills, 8 Mini-Apps, and Luma Build compared {#luma-agents-architecture}

**Luma Agents** now runs three distinct workflow layers on top of its March 2026 infinite visual board—plain-language **Luma Skills** (June 2026), eight fixed **Mini-Apps** (October 2026), and prompt-generated interactive **Luma Build** apps (December 2026)—backed by a canvas-native agent engine that reads structured JSON board graphs rather than pixels alone.

Luma's November 16, 2026 engineering post by Aiwei Wu explains why the underlying board layer matters before any custom tool can operate reliably. In Luma's workspace, the main agent (**Orca**) delegates board organization to a dedicated canvas subagent (**Laya**). Instead of relying solely on screenshots—which lose explicit object IDs and container membership—shared search and inspection tools expose multi-level JSON views (compact rows, detailed cards, and persistent references) alongside parent–child trees of pages, frames, and nested media. During live collaboration, Laya submits checked batches that the server verifies against recorded canvas state so human edits and agent edits do not corrupt the same board.

<figure>
<img src="/images/luma-agents-build-architecture/luma-agents-architecture.png" alt="Architecture diagram of Luma Agents after the December 2026 Luma Build launch, showing the Orca and Laya canvas engine, the three workflow tiers (Luma Skills, 8 Preset Mini-Apps, and Luma Build App Store), the shared Luma Credits pool, beta access gate, and direct-use versus remix fork update rules" width="1600" height="907" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Luma Agents stack after the December 21, 2026 Luma Build beta: structured board state, three workflow layers, remix update isolation, and shared credit billing. Diagram: AgentsPulse, synthesized from Luma Build, Skills, Mini-Apps, Pricing, and Orca/Laya engineering documentation (checked December 24, 2026).</em></figcaption>
</figure>

Placing Luma Build beside Luma's earlier 2026 releases shows what changed in the workspace:

| Workflow Layer | Launch Date | How It Works | Custom Interactive UI | User Customization & Forking | Best Fit on a Board |
|---|---|---|---|---|---|
| **Luma Skills** | June 16, 2026 | Plain-language recipe made of three parts: input, available Luma tools, and step-by-step instructions triggered by the Skill's description | None — runs conversationally inside the agent chat | Fully editable text instructions written from scratch | Repeatable multi-step creative recipes across new assets |
| **Luma Mini-Apps** | October 27, 2026 | Eight preset one-click utilities in the Solutions tab: Face Swap, Camera Angles, Light Transfer, Relight Studio, Virtual Try-On, Background Swap, Ad Variants, and Product Shots | Fixed vendor UI per tool | None — fixed 8-tool catalog; users cannot build a ninth tool or alter controls | Fast single-element revisions without full image regeneration |
| **Luma Build** | December 21, 2026 (Beta) | In-canvas app store where creatives install community tools, fork them via Remix mode, or click New App and brief an AI agent to generate a working tool | Full docked app UIs (3D viewports, multi-track timelines, layer panels, sliders, knobs) | Open remixing and prompt-based iteration; favorite apps pin to the sidebar | Studio-specific utilities (3D previs, multi-track cutting, bespoke color grades) with direct manual controls |

That progression resolves an awkward gap between Skills and Mini-Apps. Skills standardized instructions but still left users steering complex edits through chat turns; Mini-Apps gave direct controls for eight common ad tasks but froze the toolset at whatever Luma shipped. Luma Build keeps hands-on controls on the canvas—camera focal lengths, keyframes, timeline cuts, blend modes—while letting an agent generate and revise the interface itself, echoing the broader shift toward prompt-generated software we tracked in our analysis of [Claude Artifacts desktop apps](/tutorials/claude-artifacts-desktop-apps/).

## Luma Agents app store: Luma Build apps, remix forks, and the sign-up wall {#luma-agents-app}

The **Luma Agents app** catalog introduced through Luma Build launches with six featured utilities from Luma's Dream Lab team—led by **Blockout Buddy**, **Timeline Editor**, and **Image Editor**—paired with one-click Remix forking that trades automatic creator updates for fork stability, while live visits to `app.lumalabs.ai/build` currently still require signing in.

Inspecting Luma's Build product page (`lumalabs.ai/build`), beta route IDs, and official demo footage shows that the launch apps are fuller editors than single-button prompt wrappers:

- **Blockout Buddy (`@blakejohnson`, `app-mini-blockout_buddy`)**: A 3D previsualization editor mounted directly on the board. Users stage scenes in an interactive 3D viewport (`Look through`, `Snap to view`, WASD fly camera), manage objects in an Outliner (`Skybox`, `Ground`, `Camera`, `Sun Light`, primitives), switch between `PreVis Agent`, `Properties`, and `Actor` tabs, adjust Transform coordinates, Euler rotation, 35mm lens focal length, and 16:9 aspect ratio with a live camera picture-in-picture window, then cut sequences into video takes.
- **Timeline Editor (`@jieyi`, `app-mini-timeline_editor`)**: A multi-track editor (`CC` captions, `V1 Video`, `A1 Audio` waveform) fed by clips dropped from the board. The right-hand Agent sidebar accepts `@` clip mentions (`Ask for an edit · @ to point at a clip`), runs parallel background tasks (`Captioning...`, `AI Extend`), and logs actions step by step—including `Watched Astronaut garden.mp4`, `Started an AI tool · about 5 credits`, `Set looks and transitions`, and `Checked frames`—while multiple collaborators edit on the same timeline with live cursors.
- **Image Editor**: A layered raster and vector-export editor right on the board supporting retouching, masks, blend modes, AI fill, object removal, frame extension, background cutout, and upscaling, with exports to **layered PSD, PNG, JPEG, SVG, or print-ready PDF**.
- **Motion Studio**, **Shotroom** (`@paulmouland`, `app-mini-shotroom`), and **Void** (`@tonyhou`, `app-mini-void_studio`): Focused utilities for image-to-motion control, reference-matched light/color/crop grading, and layered brush painting inside a board frame.

<figure>
<img src="/images/luma-agents-build-architecture/blockout-buddy-ui.jpg" alt="Official Blockout Buddy 3D previsualization app running inside Luma Build, showing the 3D viewport, camera picture-in-picture preview, Outliner with Skybox, Ground, Camera, and Sun Light, PreVis Agent and Properties tabs, Transform fields, and 35mm Lens slider" width="1280" height="720" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Blockout Buddy by Dream Lab's Blake Johnson: an interactive 3D previs app inside Luma Build with Outliner hierarchy, PreVis Agent tab, Transform controls, and 35mm camera preview. Source: Luma AI (lumalabs.ai/build).</em></figcaption>
</figure>

Two operational rules in Luma's Build FAQ and live deployment deserve attention before a studio standardizes on community tools:

1. **Direct install vs. Remix fork maintenance split.** When a team opens a creator's app directly from the store (and optionally pins it to the sidebar), it automatically receives future updates from the original maker. Switching on **Remix mode** forks an isolated copy that lets you add a custom camera rig or punchier color grade and test both versions live on the same footage—without altering the original—**but permanently disconnects your copy from the creator's future bug fixes and model updates**. Teams remixing complex apps inherit ongoing maintenance through conversational agent edits.
2. **Sign-up gate vs. public-feed copy.** Luma's Build landing page invites visitors to *"Jump straight into the live store feed without even creating an account,"* and the FAQ adds *"Public previews of the Luma Build feed can be browsed without signing in where available."* Navigating directly to `https://app.lumalabs.ai/build` on December 24, 2026, however, redirected immediately to `https://auth.lumalabs.ai/sign-up`. Until Luma turns on unauthenticated previews more broadly, evaluating the live community catalog requires an account plus eligible paid beta access.

## Luma Agents pricing and credits: Plus, Pro, Ultra, and unpriced Build runs {#luma-agents-pricing}

**Luma Agents pricing** starts at **$30/month** ($25/month billed yearly) for **Plus** with 10,000 credits, **$90/month** ($75/month yearly) for **Pro** with 40,000 credits and 4× Luma Agents usage, and **$300/month** ($250/month yearly) for **Ultra** with 150,000 credits and 15× usage—with Luma Build drawing from the same shared credit wallet at unpublished Build-agent coding rates.

Luma charges no separate add-on fee for Luma Build, and the beta rolls out first to eligible paid plans while free-plan expansion remains under evaluation. Checking both Monthly and Yearly toggles on `lumalabs.ai/pricing` on December 24, 2026 shows how effective per-credit cost drops by tier:

| Plan | Monthly Price | Yearly Price (Billed Annually) | Monthly Credits | Effective Cost per 1,000 Credits (Mo / Yr) | Luma Agents & Team Scope |
|---|---|---|---|---|---|
| **Plus** | $30/mo | $25/mo ($300/yr) | 10,000 | $3.00 / $2.50 | Luma + 3rd-party image & video models, guest edit collaborators, commercial use |
| **Pro** | $90/mo | $75/mo ($900/yr) | 40,000 | $2.25 / $1.88 | Everything in Plus + **4× usage with Luma Agents** |
| **Ultra** | $300/mo | $250/mo ($3,000/yr) | 150,000 | $2.00 / $1.67 | Everything in Pro + **15× usage with Luma Agents** |
| **Team** | Contact sales | Contact sales | Shared pool | Custom | Team management, shared credits, projects, usage analytics, SSO |
| **Enterprise** | Contact sales | Contact sales | Custom | Custom | Team features + commitments, dedicated training, custom fine-tuning, **admin beta toggle for Build** |

Because Luma states that *"Building and running apps uses Luma credits, like everything else in Luma but how many depends on what you build and how you use it,"* budget predictability hinges on two distinct cost buckets:

### 1. Published model and utility credit rates (what Build apps spend when running)

Every generative or utility button inside a Luma Build app bills against Luma's published rate card. Across photo, video, audio, and editing utilities, credit burn spans two orders of magnitude:

| Modality | Model or Utility | Resolution / Scope | Published Credit Cost | Approximate Cost on Pro Monthly ($0.00225/cr) |
|---|---|---|---|---|
| **Video (Luma)** | **Ray3.2** (SDR) | 720p / 1080p, 5 sec (+30 cr without keyframes) | 100 / 400 credits (10s: 300 / 1,200) | $0.23 / $0.90 per 5s clip |
| **Video (Luma)** | **Ray3.2** (HDR 2× / HDR+EXR 3×) | 1080p, 5 sec | 800 / 1,200 credits | $1.80 / $2.70 per 5s clip |
| **Video (Partner)** | **Kling 4.5 Preview** | 480p / 1080p with audio | 22 / 82 credits/sec | $0.25 / $0.92 per 5s clip |
| **Video (Partner)** | **Seedance 2.6 / 2.5** | 1080p / 4K with audio | 2.6: 203 / 327 cr/s · 2.5: 191 / 307 cr/s | $2.15–$3.68 per 5s clip |
| **Video (Partner)** | **Veo 3.1** | 720p or 1080p with audio | 140 credits/sec | $1.58 per 5s clip |
| **Video (Partner)** | **MiniMax H3** | 768p / 2K with audio (first 5 ref imgs free) | 28 / 46 credits/sec | $0.32 / $0.52 per 5s clip |
| **Image** | **Uni-1.1 / Nano Banana 3** | Create/Modify (NB3: Minimal-1K to High-8K) | Uni-1.1: 30 cr · NB3: 13–121 cr | $0.03–$0.27 per image |
| **Image** | **Ideogram 4.6** | 2K Medium to 4K High with reference images | 20 cr base → **200 cr** (4K High + refs) | $0.045 → $0.45 per image |
| **Image** | **GPT Image 2.6 Flare / Sunburst** | Low-1K to Max-4K (Create / Modify) | 9–241 cr (Create) · 18–250 cr (Modify) | $0.02–$0.56 per image |
| **Utilities** | **Remove background / Blend** | Per image | 1 credit | $0.002 |
| **Utilities** | **Layers** (selective decomposition) | 1K / 2K / 4K per image | 75 / 105 / 175 credits | $0.17 / $0.24 / $0.39 |
| **Utilities** | **Video upscale** (Luma / Topaz) | 1080p / 4K | Luma: 10 / 25 cr/s · Topaz: 10 / 17 cr/s | $0.11–$0.28 per 5s clip |
| **Audio** | **ElevenLabs v4 / Music v2.5 / Whisper v3** | TTS per 1k chars / Music per min / Transcribe | 21 cr / 98 cr / 1 cr | $0.002–$0.22 |

Putting those numbers into a realistic workflow makes the Plus vs. Pro boundary obvious. A single 5-second **Ray3.2 1080p HDR+EXR** hero shot costs **1,200 credits**—meaning a 10,000-credit Plus plan funds eight EXR hero takes before any image layering (`175 credits` at 4K), upscaling, or voiceover. Even an image-heavy campaign running 4K **Ideogram 4.6** reference edits (`200 credits` each) burns 10,000 credits in 50 outputs.

### 2. The unpriced Build-agent coding bucket

What Luma's pricing page does **not** document is how many credits the Build coding agent consumes when you click `New App`, describe a utility, and run ten rounds of conversational UI revisions. The only concrete in-product cue visible in Luma's public materials on December 24, 2026 is a single log line inside the official Timeline Editor demo video: **`Started an AI tool · about 5 credits`**. Until Luma adds pre-run estimates for app generation and revision turns—or publishes a Build-agent metering policy—teams on the $30 Plus tier should budget conservatively for iterative app-building sessions alongside heavy video renders.

## Luma Agents API and model ecosystem: built-in partners, MCP, and access boundaries {#luma-agents-api}

**Luma Agents API** access and canvas apps sit on two separate surfaces: Luma exposes standalone developer endpoints at `lumalabs.ai/api` plus a Model Context Protocol bridge (`lumalabs.ai/mcp`) for calling Luma inside Claude and ChatGPT, whereas Luma Build apps run strictly inside Luma's hosted board and route across Luma's first-party and partner models under one account.

Inside the canvas, an agent or Build app can invoke a wide catalog of models without requiring separate vendor keys or billing accounts:

- **First-party Luma models**: **Ray3.2** and **Ray3.14** for SDR, 2× HDR, and 3× HDR+16-bit EXR video production, plus **Uni-1.1** for native image creation and modification.
- **Partner video backends**: **Veo 3.1**, **Kling 4.5 Preview / 4.0 / 3.0** (examined in our [Kling 4.5 Preview vs Kling 4.0 pricing breakdown](/tutorials/kling-4-5-preview-pricing/)), **Seedance 2.6 / 2.5 / 2.0** (see our [Seedance 2.5 API rate analysis](/tutorials/seedance-2-5-api/)), **MiniMax H3 / H3 Max** (paired with our [MiniMax H3 image comparison](/tutorials/minimax-h3-image-vs-p-h3-image/)), **Gemini Omni 1.2 Flash**, **Flux 3**, and **Sync Lipsync 2/3**.
- **Partner image, audio, and utility backends**: **Gemini Nano Banana 3** (covered in our [Nano Banana 3 benchmarks and pricing review](/tutorials/nano-banana-3-benchmarks/)), **GPT Image 2.6 Flare / Sunburst**, **Seedream 5.5**, **Ideogram 4.6 / Vector**, **ElevenLabs v4 / SFX v2 / Music v2.5**, **Whisper v3**, and **Topaz** video upscaling (alongside our look at [Topaz enhancement workflows](/tutorials/topaz-photo-enhancement/)).

Governance and portability set clear operational limits on that ecosystem. Sharing a custom Build app requires the recipient to hold both **Luma Build access** and **explicit permission** to use the app; enterprise workspaces cannot self-activate Build from the launch link alone—workspace admins must turn on the beta toggle in enterprise settings. Luma's public Build documentation also describes no export of generated Build app source code to external web apps or standalone REST endpoints, so custom Build utilities remain tied to Luma's hosted boards.

## Luma Agents reviews and limits: Luma Build vs Ideogram Canvas, Figma Weave, and ComfyUI {#luma-agents-reviews}

Early **Luma Agents reviews** of the December 21 Luma Build beta highlight a clear divide between fast no-code customization and unverified complex-app reliability—Accelerated (December 22, 2026, citing Russian tech outlet vc.ru) notes that no independent tests have yet measured how consistently agent-built Luma Build utilities hold up across multi-hour studio jobs.

Where Luma Build differs structurally from competing creative workspaces is **abstraction level**. Tools like **Ideogram Canvas** (launched two days later on December 23, 2026), **Flora**, **Figma Weave**, and **ComfyUI** expose explicit node graphs where every prompt, model, and batch wire stays visible and inspectable. Luma deliberately hides the wiring behind conversational agents and generated app interfaces—trading graph transparency and pay-as-you-go entry for non-technical speed and real-time multiplayer editing.

| Dimension | Luma Agents + Luma Build (Dec 21, 2026) | Ideogram Canvas (Dec 23, 2026) | Figma Weave / Flora | ComfyUI (Local Open-Source) |
|---|---|---|---|---|
| **Core interaction model** | Conversational canvas + prompt-built interactive mini-apps | Explicit node-based DAG with partial reruns & Cartesian batching | Browser-based visual node graphs (Flora: 50+ models) | Local visual node graphs with Python custom nodes |
| **Entry pricing** | $30/mo Plus ($25/mo yearly); no free Build access yet | $10 pay-as-you-go credit pack (1¢/credit, no subscription) | Hosted subscription / seat plans | Free open-source software; requires local or rented GPU |
| **Cost preview before run** | Published model/utility rates; Build coding agent turns unpriced (demo UI shows inline ~5 cr cue) | Explicit pre-run credit estimate in the Run menu | Plan/model dependent | Hardware/GPU time only |
| **Customization & reuse** | Remix any community app (isolated fork; stops creator updates) or prompt a new app | Save & rerun node templates; swap assets and run from any node | Reusable node pipelines & batch nodes | Full source-code control, Git versioning, community custom nodes |
| **Team collaboration** | Built-in real-time multiplayer cursors & board editing; Enterprise admin toggle | Team workspaces only for canvas sharing (blocked on personal plans) | Real-time browser collaboration | Single-user local by default; needs custom server wrapper |
| **Production output edge** | Ray3.2 native HDR + 16-bit EXR, Image Editor layered PSD / print PDF, audio + video timeline | 36+ variant ad matrices across text, image, 3D, and video in one pass | Multi-model side-by-side experimentation | Arbitrary local checkpoints, LoRAs, quantized open weights |

Choose **Luma Agents with Luma Build** when a small agency or film team wants non-technical artists to tweak bespoke tools—3D shot blocking, multi-track rough cuts, reference color matching, or layered PSD/EXR exports—inside one multiplayer board without wiring nodes or managing GPUs. Choose **Ideogram Canvas** when repeatable Cartesian campaign matrices (multiple SKUs × languages × aspect ratios), pre-run credit estimates, and a $10 no-subscription entry point matter more than custom interactive editors. Choose **ComfyUI** when your team needs deterministic open-weight reproducibility, Git-tracked custom nodes, and zero per-generation platform lock-in.

## Luma Agents and Luma Build FAQ {#luma-agents-faq}

### Is Luma Build free to use inside Luma Agents?

No. Luma's Build FAQ specifies that the beta rolls out initially to eligible paid plans—beginning with Plus at $30/month ($25/month billed yearly for 10,000 credits)—and that Luma will evaluate expanding access to free plans as the beta progresses. Enterprise teams must have a workspace admin enable beta access inside enterprise settings.

### What happens to creator updates when you remix a Luma Build app?

Using an installed app directly keeps automatic updates whenever the original maker improves or fixes it. Creating a remix forks a separate copy that you can alter freely without touching the original app, but your copy permanently stops receiving the original creator's future updates.

### How many Luma credits does Luma Build cost to build or run an app?

Luma charges no separate Build subscription, and both creating and running apps spend credits from your existing Luma wallet. Underlying generation and utility actions follow Luma's published rate sheet—from 1 credit for background removal to 175 credits for 4K Layers and 1,200 credits for a 5-second Ray3.2 1080p HDR+EXR video—while Luma has not published a fixed credit table for the Build coding agent itself (its Timeline Editor demo UI shows an inline estimate of about 5 credits for one AI tool step).

## References {#references}

1. Luma AI, *"Introducing Luma Build: the app store for creatives"*, December 21, 2026 — [lumalabs.ai/news/introducing-luma-build](https://lumalabs.ai/news/introducing-luma-build)
2. Luma AI, *"Luma Build: Your team's dream tools. Built together."* (Product page & FAQ schema), accessed December 24, 2026 — [lumalabs.ai/build](https://lumalabs.ai/build)
3. Luma AI, *"Plans & Pricing"* (Subscription tiers & model/utility credit rate card), accessed December 24, 2026 — [lumalabs.ai/pricing](https://lumalabs.ai/pricing)
4. Aiwei Wu (Luma AI), *"Building canvas-native agents: lessons from Laya"*, November 16, 2026 — [lumalabs.ai/news/building-canvas-native-agents](https://lumalabs.ai/news/building-canvas-native-agents)
5. Luma AI, *"Luma Mini-Apps: One-Click Tools Inside Luma Agents"*, October 27, 2026 — [lumalabs.ai/news/luma-mini-apps](https://lumalabs.ai/news/luma-mini-apps)

