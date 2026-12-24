---
layout: article-sky
article_variant: research-review
lang: en
title: "Ideogram Canvas Workflow Architecture, Batch Pricing Traps, and vs Figma Weave"
seo_title: "Ideogram Canvas: Architecture, Batch Pricing & Comparisons"
description: "Ideogram Canvas rebuilt as a node-based AI workflow: Studio vs Canvas, partial reruns, 4-modality credit tables, 10x source-image traps, and vs Figma Weave."
keywords: "ideogram canvas, ideogram canvas free, ideogram studio, node based ai workflow, ideogram ai canvas"
tags: [ideogram, multimodal-workflow, node-based-canvas, generative-media, ai-pricing]
categories: [ai-tools]
permalink: /tutorials/ideogram-canvas/
thumbnail: "/images/ideogram-canvas/cover.jpg"
og_image: "/images/ideogram-canvas/cover.jpg"
date: 2026-12-24
last_modified_at: 2026-12-24
author_name: "AgentsPulse Editorial Team"
cover_alt: "Official Ideogram Canvas node-based batch workflow combining an original outerwear ad and four snowsuit references through an Outfit swap node into three languages and three aspect ratios for 36 ad variants"
cover_width: 1344
cover_height: 756
zoomable_images: true
review_eyebrow: "Multimodal workflow & pricing audit"
research_scope: "Ideogram Canvas launch page (ideogram.ai/tools/canvas/, Dec 23, 2026) · Ideogram Pricing & API rate sheet (ideogram.ai/pricing/, Dec 23, 2026) · Ideogram Docs (Studio, Batch Generation, Plans & Credits) · Figma Weave pricing (weave.figma.com, Dec 24, 2026)"
scope_note: "Checked December 24, 2026 against Ideogram's live Canvas launch documentation, published credit tables, and Figma Weave's official pricing sheet. No independent multi-hour throughput or failure-rate benchmark exists yet for the newly launched Canvas; every cost figure and workspace constraint reflects documented vendor rates."
dek: "Ideogram rebuilt Ideogram Canvas from scratch on December 23, 2026 as a node-based multimodal workspace that chains language, image, 3D, and video models—separating it from the old 2024 layer editor now renamed Studio. Behind the $10 pay-as-you-go entry point sit three billing and plan boundaries that decide whether a batch campaign saves money or stalls: 10× source-image credit multipliers on Ideogram 4.6, public-only outputs with a 1-job queue cap on personal credit packs, and team-only canvas sharing."
key_takeaways:
  - "The December 23, 2026 Ideogram Canvas (ideogram.ai/tools/canvas/) is a brand-new node-based workflow graph; the legacy 2024 Canvas and Magic Fill layer editor moved to Ideogram Studio, and /features/canvas/ now redirects straight to Studio docs."
  - "Canvas unlocks multi-step batching across current models—Ideogram 4.6, Nano Banana 3, GPT Image 2.6 Flare, Seedance 2.5, Kling 4.0/4.5 Preview, Tripo 3.1, Meshy 7.5, GPT-5.6, Claude Opus 5.5, and Gemini 3 Flash—whereas Ideogram's legacy CSV Batch tool caps at 500 text rows and blocks Ideogram 4.5+, partner models, and video."
  - "Every combination runs Cartesian products across image and prompt batches (such as 4 outfits × 3 languages × 3 sizes = 36 variants), while Run one step, Run up to here, and Run from here avoid rerunning upstream nodes."
  - "Base text-to-image rates hide a steep reference-image multiplier: Ideogram 4.6 jumps from 6 credits ($0.06) at 2K Medium text-to-image to 22 credits ($0.22) at 2K High with source images and 60 credits ($0.60) at 4K High with source images—and image references require priority credits rather than the slow queue."
  - "There is no free generation tier: personal pay-as-you-go packs start at $10 (1¢/credit, 365-day expiry) but keep generations public, cap running + queued jobs at 1, and disable canvas sharing, which requires a Team workspace."
article_toc:
  - id: "ideogram-canvas-vs-studio"
    label: "Canvas vs Studio & CSV Batch"
  - id: "node-based-ai-workflow"
    label: "Node Workflow & Batch Engine"
  - id: "ideogram-canvas-pricing-and-models"
    label: "Model Rates & 36-Variant Math"
  - id: "ideogram-canvas-free-and-limits"
    label: "Free Tier, PAYG & Team Rules"
  - id: "ideogram-canvas-vs-figma-weave-comfyui"
    label: "vs Figma Weave & ComfyUI"
  - id: "ideogram-canvas-faq"
    label: "FAQ"
  - id: "references"
    label: "References"
faq_schema:
  - question: "Is Ideogram Canvas free to use?"
    answer: "No. New Ideogram accounts start with browsing access only, and Ideogram offers no free subscription trial. Generating inside Ideogram Canvas requires either a pay-as-you-go credit pack starting at $10 (1,000 credits at 1 cent each) or a paid subscription starting with Plus at $20/month ($16/month billed yearly). Previewing official example workflows on the Canvas landing page does not spend credits."
  - question: "What happened to the old Ideogram Canvas and Magic Fill?"
    answer: "Ideogram replaced the October 2024 layer-based Canvas and Magic Fill editor with Ideogram Studio (docs.ideogram.ai/edit/studio), and the old ideogram.ai/features/canvas/ URL now redirects there. The December 23, 2026 Ideogram Canvas at ideogram.ai/tools/canvas/ is a separate node-based workflow tool for chaining language, image, 3D, and video models."
  - question: "Can you share an Ideogram Canvas workflow on a personal plan?"
    answer: "No. Ideogram's Canvas documentation states that personal workspaces do not support sharing. Sharing a canvas with view or edit permissions and inline team comments requires a Team workspace—either Team pay-as-you-go ($10+ shared pool, no seat fee) or a Team subscription ($30/user/month, minimum 2 users)."
related_research:
  - url: "/tutorials/ideogram-4-6-dev/"
    title: "Ideogram 4.6 dev: Architecture, Weights & $1M License"
    description: "Local VRAM sizing, ComfyUI int8_convrot layout, and commercial revenue caps for self-hosting Ideogram 4.6 open weights."
  - url: "/tutorials/kling-4-5-preview-pricing/"
    title: "Kling 4.5 Preview Pricing vs Kling 4.0"
    description: "Per-second video rates and draft-mode economics for the Kling video tiers now available inside Ideogram Canvas."
  - url: "/tutorials/happywan-api-pricing/"
    title: "HappyWan API Pricing vs Seedance 2.5"
    description: "Cost and output comparisons between two video backends chained in Ideogram Canvas's showcase pipelines."
---

**Ideogram Canvas** launched on December 23, 2026 as a rebuilt, infinite **node-based AI workflow** workspace at `ideogram.ai/tools/canvas/` that chains language, image, 3D, and video models on one board and reruns campaign matrices in batches. Ideogram CEO Mohammad Norouzi framed the rewrite around reproducibility—acknowledging that Ideogram arrived late to node graphs after creative teams asked for a way to connect prompts, references, and third-party models into pipelines they can save and rerun rather than one-off prompt boxes.

Creative leads and AI engineers evaluating **ideogram ai canvas** face two immediate practical questions that the launch announcement leaves spread across separate documentation pages. First, older search results still describe the 2024 layer editor that Ideogram renamed Studio, making it easy to confuse single-image retouching with multi-model pipeline execution. Second, while pay-as-you-go credits start at $10 with no subscription, running reference-heavy batches triggers 3.7× to 10× credit multipliers on Ideogram 4.6, personal credit packs force public outputs with a 1-job concurrency ceiling, and workflow sharing is locked to Team workspaces. This teardown joins the [AgentsPulse AI tools archive](/), pairing our earlier audit of [Ideogram 4.6 dev open weights and ComfyUI deployment](/tutorials/ideogram-4-6-dev/) with the hosted workflow layer Ideogram now sells alongside it.

## Ideogram Canvas vs Ideogram Studio and legacy CSV Batch {#ideogram-canvas-vs-studio}

The December 2026 **Ideogram Canvas** is a multi-model node graph for chained, repeatable production, whereas **Ideogram Studio** replaced the October 2024 layer-based Canvas for single-board retouching and Ideogram's **Batch Generation** remains a flat 500-row CSV prompt runner limited to Ideogram 2.0–4.0.

Checking Ideogram's live routes confirms the product split directly: requesting the legacy `ideogram.ai/features/canvas/` URL redirects straight to `docs.ideogram.ai/edit/studio`, where Ideogram states that *"Studio is Ideogram's editor. It replaces the old Canvas and Magic Fill tools, and handles inpainting, outpainting, background changes and text."* Anyone following a 2024 or 2025 Canvas tutorial is reading instructions for Studio.

| Capability | Ideogram Canvas (Dec 2026) | Ideogram Studio (replaced 2024 Canvas) | Legacy Batch Generation (CSV) |
|---|---|---|---|
| **Primary workspace model** | Infinite node graph (`ideogram.ai/canvas-workspaces`) | Layered 2D image/text editor (`docs.ideogram.ai/edit/studio`) | Spreadsheet / prompt-list uploader (`docs.ideogram.ai/create/batch`) |
| **Supported modalities** | Language, image, 3D, and video in one graph | Image layers, text layers, inpainting, outpainting, remix | Text-to-image only |
| **Supported models** | Ideogram 4.6, Nano Banana 3, GPT Image 2.6 Flare, Seedream 5.5, P-Image, Bria, Topaz, Seedance 2.5/2.0, Kling 4.0/4.5 Preview, Hailuo 3, Muse Video 2, Wan, Tripo 3.1, Hunyuan 3D, Meshy 7.5, Seed3D 3.0, GPT-5.6, Claude Opus 5.5, Gemini 3 Flash | Ideogram native editing tools (AI edit, Extend, Regenerate, Remix, Layerize text) | Ideogram 2.0, 2a, 3.0, 4.0, and `auto` only; **explicitly blocks Ideogram 4.5, partner models, and video** |
| **Batching & rerun logic** | `Every combination` Cartesian product across image + prompt batches; partial graph reruns | Single-canvas version strip; manual duplication before layer edits | Up to 500 prompt rows (1–4 images/row, 1 MB `.csv`/`.xlsx`/`.ods` cap); no cross-step chaining |
| **Cost preview before run** | Yes — `Run` menu estimates credits for selected steps | No — docs note Studio Generate buttons omit pre-run prices | Review screen before batch submission |
| **Team sharing** | Team workspaces only (`view`/`edit` + comments); blocked on personal workspaces | Standard account library / export | Account-scoped download |

The legacy Batch Generation warning explains why Canvas matters for Ideogram's existing customers. Spreadsheet batching could pump out 500 independent text-to-image rows on Ideogram 3.0 or 4.0, yet teams could never attach a product reference image, translate ad copy with an LLM, swap outfits on Ideogram 4.6, and animate winning frames into video inside one repeatable job.

## Node-based AI workflow architecture: partial reruns and Every combination batching {#node-based-ai-workflow}

**Ideogram Canvas** structures a **node-based AI workflow** as an autosaved directed acyclic graph (DAG) where prompts, uploaded assets, language planners, and image/3D/video generators wire together explicitly—supporting three partial-execution scopes (`Run one step`, `Run up to here`, `Run from here`) and Cartesian **`Every combination`** batching.

<figure>
<img src="/images/ideogram-canvas/canvas-architecture.png" alt="Architecture diagram of Ideogram Canvas showing Input and Planning nodes (Asset batches and Language nodes capped at 8 references and 10K characters) feeding Multimodal Generation nodes (Image, Video, 3D) with partial rerun scopes, Every combination Cartesian batching, Grid and Focus review, and priority-credit billing boundaries" width="1600" height="886" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Ideogram Canvas execution topology, partial-rerun scopes, and priority-credit plan constraints. Diagram: AgentsPulse, based on Ideogram Canvas and Pricing documentation (December 23, 2026).</em></figcaption>
</figure>

Four concrete mechanics govern how pipelines behave once a graph grows beyond a single prompt:

1. **Scoped execution instead of full-graph reruns.** Every connection records lineage—which inputs produced which output. Rather than repaying for upstream generations every time a downstream prompt shifts, Canvas exposes three run controls: **`Run one step`** to test a single edit in place, **`Run up to here`** to inspect intermediate outputs before spending credits on expensive video or 3D stages, and **`Run from here`** to propagate an asset swap or prompt revision through every downstream node.
2. **Language-model orchestration with hard input caps.** Six language nodes—`Gemini 3 Flash`, `Claude Opus 5.5`, `GPT-5.6`, `GPT-5.6 Sol`, `GPT-5.6 Terra`, and `GPT-5.6 Luna`—convert a brief into shot lists, frame prompts, motion instructions, or localized copy. Ideogram caps every language node at **8 reference images** and **10,000 prompt characters**. Before a run starts, Canvas estimates language credit cost using your prompt, attached images, and a **1,000-token reply**, then bills the actual input and output tokens consumed.
3. **Cross-modal reference locking.** In Ideogram's published *Fantasy short* pipeline, `Gemini 3 Flash` expands a one-sentence brief into a shot plan while four image reference nodes (character, landmark, prop, background) and a 3D motion guide feed into `Happy Wan` (examined in our [HappyWan API pricing and Seedance 2.5 comparison](/tutorials/happywan-api-pricing/)). In the *Film a story* pipeline, `GPT-5.6` generates a six-shot breakdown, `Ideogram 4.6` renders shared-reference storyboard frames, `GPT-5.6` writes motion prompts, and `Kling 4.5 Preview` renders six clips (see our [Kling 4.5 Preview vs Kling 4.0 pricing breakdown](/tutorials/kling-4-5-preview-pricing/)).
4. **`Every combination` Cartesian batching and Grid/Focus review.** Connecting a batch of images and a batch of prompts to the same step and selecting **`Every combination`** runs every prompt against every image. In Ideogram's outerwear ad example, one original ad plus 4 snowsuit references flow into an `Outfit swap` node, branch into 3 localized text nodes (English, German, Japanese), and fan out across 3 placements (`1:1`, `4:5`, `9:16`) to produce **36 ads** in one pass. Reviewers switch to **`Grid`** to scan the matrix together or open **`Focus`** to inspect a single output, refine it, and scroll through earlier node versions.

<figure>
<img src="/images/ideogram-canvas/batch-matrix.png" alt="Official Ideogram Canvas Create in batches interface showing an original outerwear ad and a four-snowsuit Library node connected through Outfit swap to English, German, and Japanese text nodes, outputting 36 variants across 1:1, 4:5, and 9:16 aspect ratios" width="1338" height="504" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Ideogram Canvas combinatorial batch graph: 4 outfits × 3 languages × 3 aspect ratios generating 36 ad variants in a single reusable workflow. Source: Ideogram (ideogram.ai/tools/canvas/).</em></figcaption>
</figure>

## Ideogram Canvas pricing and models: image, video, 3D, and language credit math {#ideogram-canvas-pricing-and-models}

**Ideogram Canvas** charges all nodes from one wallet at **$0.01 per credit** on pay-as-you-go, with December 23, 2026 baseline rates running from **$0.01 per 1K image** (`P-Image-Ideogram`) to **$1.155 per 5s 720p video** (`Seedance 2.5`) and **$1.20 per textured 3D mesh** (`Meshy 7.5`).

### Image node rates (text-to-image baseline)

Ideogram's Canvas rate card publishes baseline per-image prices from a text prompt (ChatGPT Image estimates assume a short prompt and square output):

| Image Model | 1K Output | 2K Output | Notes & Related Benchmark |
|---|---|---|---|
| **P-Image-Ideogram** (Medium) | 1 credit ($0.01) | 2 credits ($0.02) | Lowest-cost draft / layout node |
| **Seedream 5.5** | 2 credits ($0.02) | 3.5 credits ($0.035) | Low-cost stylized / commercial alternative |
| **Nano Banana 3** | 4 credits ($0.04) | 6 credits ($0.06) | See [Nano Banana 3 benchmarks & API pricing](/tutorials/nano-banana-3-benchmarks/) |
| **ChatGPT Image** (`GPT Image 2.6 Flare`, Medium) | 4.45 credits ($0.0445) | 8.94 credits ($0.0894) | Token-based estimate; actual charge varies by prompt/tokens |
| **Ideogram 4.6** (Medium) | 6 credits ($0.06) | 6 credits ($0.06) | Same 1K/2K baseline; jumps sharply with reference images (below) |

Canvas also exposes **Bria** (such as `Bria Expand`, listed at $0.04 on Ideogram's API table) and **Topaz** upscalers (`Topaz Wonder 4`, `Bloom 2`, `Redefine`, `Text Refine`, from $0.03 per output megapixel on the API table) inside the image tier.

### Video and 3D node rates

Video nodes bill per second of output, while 3D nodes turn a single front-view image into a mesh with or without surface textures:

| Modality | Model | Base Unit Rate | Typical Full Output |
|---|---|---|---|
| **Video** | **MiniMax Hailuo 3** (768p w/ audio) | 8 credits/s ($0.08/s) | 40 credits ($0.40 / 5s) |
| **Video** | **Muse Video 2** (720p w/ audio) | 8 credits/s ($0.08/s) | 40 credits ($0.40 / 5s) — see [Muse Video 2 benchmark & edit math](/tutorials/muse-video-2-benchmark/) |
| **Video** | **Kling 4.0** (720p w/ audio) | 15.7 credits/s ($0.157/s) | 78.5 credits ($0.785 / 5s) |
| **Video** | **Seedance 2.0** (720p) | 16 credits/s ($0.16/s) | 80 credits ($0.80 / 5s) |
| **Video** | **Seedance 2.5** (720p) | 23.1 credits/s ($0.231/s) | 115.5 credits ($1.155 / 5s) |
| **3D** | **Seed3D 3.0** (Low detail, 4K texture) | 16.8 credits ($0.168) shape only | 45.6 credits ($0.456) textured |
| **3D** | **Tripo 3.1** (Standard quality) | 20 credits ($0.20) shape only | 30 credits ($0.30) textured |
| **3D** | **Hunyuan 3D Rapid** | 22.5 credits ($0.225) shape only | 22.5 credits ($0.225) textured |
| **3D** | **Hunyuan 3D Pro** | 22.5 credits ($0.225) shape only | 37.5 credits ($0.375) textured |
| **3D** | **Meshy 7.5** (Standard geometry) | 80 credits ($0.80) shape only | 120 credits ($1.20) textured |

On the Canvas landing page, Ideogram states that its five-second 720p `Seedance 2.5` price ($1.155) saves 50% compared with fal.ai's API rate as of December 23, 2026. That figure is Ideogram's published comparison rather than an independent cross-provider invoice audit; teams sensitive to per-second video margins should verify live API quotes before locking high-volume video batches to a single aggregator, just as teams check provider spreads on [OpenRouter Batch API pricing](/tutorials/openrouter-batch-api/).

### Ideogram Canvas 36-variant batch cost and source-image multipliers {#batch-cost-and-multipliers}

The headline $0.06 Ideogram 4.6 rate applies only to **2K Medium text-to-image without source images**. Because real Canvas graphs wire reference images into editing nodes (outfit swaps, fabric swaps, character turnarounds), Ideogram's main pricing table (`ideogram.ai/pricing/`) reveals a steep reference multiplier:

| Ideogram 4.6 Setting | Credits / Image | Cost at 1¢/cr | 36-Variant Batch (4×3×3) | Multiplier vs 2K Med Text |
|---|---|---|---|---|
| **2K Low** (text-to-image) | 3 | $0.03 | 108 credits ($1.08) | 0.5× |
| **2K Medium** (text-to-image) | 6 | $0.06 | 216 credits ($2.16) | 1.0× (headline) |
| **2K High** (text-to-image) | 10 | $0.10 | 360 credits ($3.60) | 1.67× |
| **2K High (with source images)** | **22** | **$0.22** | **792 credits ($7.92)** | **3.67×** |
| **4K Medium (with source images)** | **20** | **$0.20** | **720 credits ($7.20)** | **3.33×** |
| **4K High (with source images)** | **60** | **$0.60** | **2,160 credits ($21.60)** | **10.0×** |

That spread turns a single 36-variant ad matrix from **$2.16** on 2K Medium text-to-image into **$21.60** at 4K High with source images—before counting upstream LLM copy translation or any downstream video node (animating all 36 frames into 5-second `Kling 4.0` clips would add **2,826 credits / $28.26**, or **4,158 credits / $41.58** on `Seedance 2.5`). Practical workflow discipline is straightforward: draft the full matrix at 2K Low/Medium with `Run up to here`, prune weak variants in `Grid` view, and reserve 4K High reference passes and 5-second video nodes strictly for approved winners.

## Ideogram Canvas free tier, pay-as-you-go limits, and team workspace rules {#ideogram-canvas-free-and-limits}

There is **no Ideogram Canvas free tier** for generating assets: new accounts get browsing access only, and running nodes requires a **$10+ pay-as-you-go credit pack** (1¢/credit, 365-day expiry) or a subscription starting at **$20/month** ($16/month yearly).

Ideogram's plan matrix creates four operational traps for teams testing pay-as-you-go before subscribing:

| Plan / Option | Price (Monthly / Yearly) | Monthly Credits | Running + Queued Cap | Private Generations | Canvas Sharing & Credit Pool |
|---|---|---|---|---|---|
| **Personal Pay-As-You-Go** | $10–$1,000 pack (1¢/cr) | On demand (365-day rollover) | **1** | **No (public outputs)** | Personal workspace: **no sharing** |
| **Plus** | $20/mo ($16/mo, $192/yr) | 2,400 ($24 value) | 8 | Yes | Personal workspace: **no sharing** |
| **Pro** | $60/mo ($48/mo, $576/yr) | 7,500 ($75 value) | 32 | Yes | Personal workspace: **no sharing** |
| **Max** | $125/mo ($99/mo, $1,188/yr) | 16,000 ($160 value) | 32 | Yes | Personal workspace: **no sharing** |
| **Team Pay-As-You-Go** | $10–$1,000 pack, **$0 seat fee** | On demand (365-day rollover) | Team workspace | Yes (all team plans) | **Shared balance** + `view`/`edit` sharing |
| **Team Subscription** | $30/user/mo ($24/user/mo, min 2 users) | 3,600/user ($36 value) | Team workspace | Yes | **Per-seat allowance (not pooled)** + `view`/`edit` sharing |

Three billing rules directly govern how Canvas behaves in production:

- **Personal credit packs are public and single-file.** Ideogram's pricing FAQ states explicitly that *"in a personal account without a plan, images are public, including ones made with credit packs,"* and the plan comparison caps personal credit packs at **1 running + queued generation** versus 8 on Plus and 32 on Pro/Max. For confidential client campaigns or multi-branch batches, a $10 personal pack exposes assets publicly and serializes execution.
- **Team Pay-As-You-Go beats Team Subscription for sporadic agency work.** Canvas FAQ confirms that *"personal workspaces don't support sharing."* Upgrading to **Team Pay-As-You-Go** unlocks a shared team workspace, private generation for every member, and one pooled credit balance valid for a full year—with zero monthly seat fees. By contrast, the $30/user/month Team subscription allocates 3,600 monthly credits **per member** (non-pooled) and expires unused monthly priority credits at the end of each billing cycle.
- **Slow queue does not cover reference edits.** Subscriptions include unlimited Ideogram generations in the relaxed (slow) queue after priority credits run out, yet Ideogram's FAQ notes that **Editing with AI and Image Reference require priority credits** and cannot run in the slow queue. Multi-step Canvas pipelines built around reference locking therefore stop on priority-credit exhaustion until you top up (top-up credits roll over for 365 days and spend only after monthly subscription credits hit zero).

## Ideogram Canvas vs Figma Weave and ComfyUI {#ideogram-canvas-vs-figma-weave-comfyui}

Pick **Ideogram Canvas** for no-subscription access to Ideogram 4.6, Nano Banana 3, Kling 4.0/4.5, and Seedance 2.5 in one batchable graph; **Figma Weave** for a free tier, audio models, and Enterprise workflow APIs; **ComfyUI** for local zero-markup open weights.

| Dimension | Ideogram Canvas (Dec 2026) | Figma Weave (formerly Weavy) | ComfyUI (Local Open-Weight Engine) |
|---|---|---|---|
| **Entry pricing** | No free generation tier; $10 pay-as-you-go (1¢/cr) or $20/mo Plus | **Free tier** ($0/mo, 150 credits, 5 workflows); Starter $17/mo annual (1,500 cr) | Free, open-source software; pay only for local/cloud GPU |
| **Team billing & rollover** | Team PAYG: $0 seat fee, shared 1-year pool; Team sub: $30/user/mo ($24 annual), non-pooled | Team: $42/user/mo annual ($504/yr), 4,500 cr/user in shared pool; Pro/Max roll over 3–4 months | Local/self-hosted infra; no seat fees |
| **Listed model versions (Dec 2026)** | Ideogram 4.6, Nano Banana 3, GPT Image 2.6 Flare, Seedream 5.5, Kling 4.0/4.5 Preview, Seedance 2.5, Meshy 7.5, Tripo 3.1, GPT-5.6, Claude Opus 5.5, Gemini 3 Flash | Ideogram V4.5, Nano Banana 2.1, GPT Image 2.5, Seedream V5.0, Flux 3, Kling 3, Seedance 2.5, Runway Aleph 2.0, LTX 2.3, Meshy V6, WorldLabs Marble | Open weights natively (`Ideogram 4.6 dev` `bf16`/`int8_convrot` via `Ideogram-4.6-dev-Comfy`); closed models need external API nodes |
| **Audio / speech nodes** | No standalone audio/TTS models listed on Canvas rate card (relies on video models with native audio) | **Yes** — Lyria 3, Minimax Speech, Seed Audio 1.0, Gemini 3.8 Flash TTS, Whisper 3 | Via local open audio nodes or third-party API nodes |
| **Workflow API & BYOK** | No public Canvas workflow execution API documented yet (Ideogram API bills single endpoints, 10 in-flight default) | **Enterprise tier** adds BYOK (your own API keys) and **Run workflows through API** | Full local JSON workflow API and headless batch scripting |
| **Editing precision & local control** | Prompt-driven editing nodes, Bria/Topaz, `Every combination` batching, Grid/Focus history | Pro editing nodes (inpaint, outpaint, relight, masking, curves/levels) and simplified teammate app mode | Deterministic seeds, masks, LoRAs, ControlNets, custom Python nodes |

For solo creators or small studios who only want single-ecosystem browser tools without wiring node graphs, Google's hosted creative suite offers a simpler alternative (see our [Google Flow and Nano Banana 3 daily limits review](/tutorials/google-flow-nano-banana-3/)). For engineering teams running high-volume `Ideogram 4.6` edits under US$1M annual revenue, self-hosting `Ideogram 4.6 dev` inside ComfyUI eliminates per-image credit charges altogether—while Ideogram Canvas stays faster to deploy whenever a single campaign must mix closed frontier models (GPT-5.6, Claude Opus 5.5, Nano Banana 3, Seedance 2.5, Kling 4.5 Preview) under one invoice.

## Ideogram Canvas FAQ {#ideogram-canvas-faq}

### Is Ideogram Canvas free to use?

No. New Ideogram accounts receive browsing access only, and Ideogram does not offer free trials on subscription plans. Running nodes inside Ideogram Canvas requires either a pay-as-you-go credit pack ($10 minimum at 1¢ per credit, valid 365 days) or a paid plan starting at Plus ($20/month or $16/month billed annually). Previewing the sample workflows on `ideogram.ai/tools/canvas/` does not consume credits.

### What happened to the old Ideogram Canvas and Magic Fill?

Ideogram replaced the October 2024 layer-based Canvas and Magic Fill editor with **Ideogram Studio** (`docs.ideogram.ai/edit/studio`). The legacy `ideogram.ai/features/canvas/` URL redirects directly to the Studio documentation, while the December 23, 2026 Ideogram Canvas at `ideogram.ai/tools/canvas/` is a rebuilt node-based workflow workspace for chaining text, image, 3D, and video models.

### Can you share an Ideogram Canvas workflow on a personal plan?

No. Ideogram's Canvas documentation states that personal workspaces do not support sharing. To grant colleagues `view` or `edit` access and collaborate with canvas comments, you must run inside a Team workspace—either **Team Pay-As-You-Go** ($10+ shared pool, no monthly seat charge) or a **Team subscription** ($30/user/month, minimum two seats).

## References {#references}

1. Ideogram, *Ideogram Canvas — Build reusable creative workflows* (model roster, partial execution, `Every combination` batching, language node limits, and Dec 23, 2026 Canvas credit rates): [https://ideogram.ai/tools/canvas/](https://ideogram.ai/tools/canvas/)
2. Ideogram, *Pricing: Plans, Credits and API Rates* (Pay-as-you-go rules, Plus/Pro/Max/Team tiers, Ideogram 4.6 source-image credit multipliers, and priority vs slow queue FAQ, Dec 23, 2026): [https://ideogram.ai/pricing/](https://ideogram.ai/pricing/)
3. Ideogram Docs, *Studio* & *Batch Generation* (official confirmation that Studio replaces legacy Canvas/Magic Fill, and 500-row CSV Batch model restrictions): [https://docs.ideogram.ai/edit/studio](https://docs.ideogram.ai/edit/studio) and [https://docs.ideogram.ai/create/batch](https://docs.ideogram.ai/create/batch)
4. Ideogram (`@ideogram_ai`) & Mohammad Norouzi, *Ideogram Canvas Launch Announcement* (Dec 23, 2026): [https://x.com/ideogram_ai/status/2135828440565662108](https://x.com/ideogram_ai/status/2135828440565662108)
5. Figma Weave, *Figma Weave Pricing & Model Credit Allowances* (checked Dec 24, 2026): [https://weave.figma.com/](https://weave.figma.com/)


