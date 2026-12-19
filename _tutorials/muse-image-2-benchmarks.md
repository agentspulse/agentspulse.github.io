---
layout: article-sky
article_variant: research-review
lang: en
title: "Muse Image 2 Benchmarks: Arena.ai #4 Multi-Image Edit, $0.01 Pricing & API Limits"
seo_title: "Muse Image 2 Benchmarks: $0.01 Pareto Math & API Limits"
description: "Muse Image 2 benchmarks across all three Arena.ai image boards (#4 Multi-Image Edit, #7 T2I at $0.01/img), OpenRouter latency, and v1-to-v2 API & ZDR rules."
keywords: "muse image 2, muse image 2.0, meta muse api, muse image vs gpt image 2, muse image vs nano banana 2"
tags: [meta, muse-image-2, ai-image, benchmarks, api-pricing]
categories: [ai-models]
permalink: /tutorials/muse-image-2-benchmarks/
thumbnail: "/images/muse-image-2-benchmarks/cover.jpg"
og_image: "/images/muse-image-2-benchmarks/cover.jpg"
date: 2026-12-19
last_modified_at: 2026-12-19
author_name: "AgentsPulse Editorial Team"
cover_alt: "Official Muse Image 2 road-film still showing a suited courier holding a birthday cake outside a desert diner with crisp signage reading DINER PIE COFFEE EGGS and SPEED LIMIT 25"
cover_width: 1400
cover_height: 933
zoomable_images: true
review_eyebrow: "Benchmark, pricing & API audit"
research_scope: "Meta Model API live docs (dev.meta.ai/docs/muse-image, pricing-rate-limits, api-reference/images/schemas, skills/image-generation.md, help/policies-and-privacy/zero-data-retention) · Meta Model API developer blog (Dec 15, 2026) & Meta Newsroom (Dec 16, 2026) · Arena.ai Text-to-Image, Image Edit, and Multi-Image Edit leaderboards (updated Dec 16, 2026) · Artificial Analysis AA-Image-T2I v2.1 & AA-Image-Editing v2.1 live check (Dec 19, 2026) · OpenRouter live latency & availability telemetry (Dec 19, 2026)"
scope_note: "We did not run paid image-generation jobs ourselves. Blind Elo scores and P50 per-battle costs come from Arena.ai's December 16, 2026 image leaderboards; competitor API list rates and Muse Image 1.0 baselines come from Artificial Analysis live boards checked December 19, 2026 (where Muse Image 2 is not yet listed); latency and availability figures come from OpenRouter's live telemetry on December 19, 2026; and all API, sizing, and ZDR rules come verbatim from dev.meta.ai."
dek: "Meta's Muse Image 2 (muse-image-2.0) lands in the top seven across all three Arena.ai image boards—reaching #4 on Multi-Image Edit (1,480 Elo, +82 over v1) at a flat $0.01 per image—while cutting median OpenRouter latency to 10.20s, adding Zero Data Retention coverage, and dropping Muse Image 1's built-in web search, shell tool, Responses API state, and streaming."
key_takeaways:
  - "On Arena.ai (updated Dec 16, 2026), Muse Image 2 ranks #4 of 52 on Multi-Image Edit (1,480 ±6 Elo, #2 Portraits, #3 Photorealistic), #7 of 90 on Text-to-Image (1,368 ±8 Elo), and #7 of 67 on single Image Edit (1,459 ±7 Elo)—sitting on the $0.01/image Pareto frontier on all three boards."
  - "At $0.01 per returned image ($10 per 1,000), Muse Image 2 outscores Gemini Nano Banana 3 (+27 Elo, $0.05 P50) and Grok Imagine Image 2.0 (+50 Elo, $0.04 P50) on Arena Text-to-Image, and leads the next-best $0.01 frontier model (Krea 2 Turbo, 1,115) by +253 Elo."
  - "As of December 19, 2026, Muse Image 2 has not yet appeared on Artificial Analysis's AA-Image-T2I v2.1 or AA-Image-Editing v2.1 boards, where legacy Muse Image 1.0 sits at #18 (1,127 Elo) and #19 (1,131 Elo)."
  - "OpenRouter live telemetry (Dec 19, 2026) measures P50 end-to-end latency at 10.20s for muse-image-2.0 versus 15.69s for muse-image-1.0 (~35% faster), with 98.82% three-day availability across Meta's single upstream provider."
  - "Upgrading from muse-image-1.0 breaks stateful and agentic pipelines: muse-image-2.0 drops built-in web/image search, shell execution, Responses API conversations, SSE streaming, temperature, and url response_format, returning HTTP 400 on each."
  - "Unlike Muse Video 2 (excluded from ZDR), muse-image-2.0 supports Meta's Zero Data Retention program—but ZDR disables multipart/form-data and Files API uploads, breaking OpenAI SDK client.images.edit() calls unless rewritten as raw JSON with base64 data URLs."
article_toc:
  - id: "muse-image-2-benchmarks"
    label: "Arena.ai & AA Benchmarks"
  - id: "muse-image-2-vs-gpt-image-2"
    label: "vs GPT Image 2 & Nano Banana 3"
  - id: "meta-muse-api-pricing"
    label: "Pricing, Latency & Sizing"
  - id: "muse-image-2-api-migration"
    label: "v2.0 vs v1.0 API & ZDR Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/muse-video-2-benchmark/"
    title: "Muse Video 2 Benchmark: Arena #1 Scores, $0.16/s Edit Math, and 720p Limits"
    description: "Companion video model released alongside Muse Image 2, including $0.08/s double billing and ZDR exclusion."
  - url: "/tutorials/nano-banana-3-benchmarks/"
    title: "Nano Banana 3 Benchmarks: Image Quality, Speed, and Pricing vs GPT Image 2"
    description: "Direct Google rival ranked #3 on Arena Multi-Image Edit and #8 on Text-to-Image."
  - url: "/tutorials/muse-ember-1-1/"
    title: "Muse Ember 1.1: Benchmarks, $0.07 Pricing, and Meta Model API Setup"
    description: "Meta Model API Standard mode billing and pay-as-you-go rules shared across the Muse family."
---

**Muse Image 2** (`muse-image-2.0`), released by Meta on December 16, 2026 alongside [Muse Video 2](/tutorials/muse-video-2-benchmark/), enters Arena.ai's top seven across all three image leaderboards at a flat **`$0.01` per image**. On Arena.ai's December 16 snapshots, it ranks **#4 of 52** on Multi-Image Edit (`1,480 ±6` Elo, an `+82` Elo gain over Muse Image 1), **#7 of 90** on Text-to-Image (`1,368 ±8`), and **#7 of 67** on single Image Edit (`1,459 ±7`), holding the `$0.01` Pareto frontier at one-fourth to one-fifth the median cost of rival frontier models.

Inspecting Meta's live `dev.meta.ai` documentation, OpenRouter telemetry, and Artificial Analysis boards on December 19, 2026 reveals four practical details that launch summaries leave out. First, **Muse Image 2 has not yet been rated on Artificial Analysis's Image Arena** (only July 2026's `muse-image-1.0` appears there). Second, live OpenRouter telemetry puts median end-to-end latency at **`10.20s`** versus `15.69s` for Muse Image 1 (`~35%` faster). Third, migrating from `muse-image-1.0` to `muse-image-2.0` is a breaking change: v2 removes built-in web search, image search, shell code execution, Responses API multi-turn state, SSE streaming, and `url` responses. Fourth, while `muse-image-2.0` is covered by Meta's **Zero Data Retention (ZDR)** program, ZDR blocks `multipart/form-data` uploads—breaking OpenAI SDK `client.images.edit()` calls unless you switch to raw JSON with base64 data URLs.

## Muse Image 2 benchmarks: Arena.ai three-board scores and Artificial Analysis status {#muse-image-2-benchmarks}

On Arena.ai's December 16, 2026 blind leaderboards, **Muse Image 2** ranks **#4 of 52** in Multi-Image Edit (`1,480 ±6`, `11,047` votes), **#7 of 90** in Text-to-Image (`1,368 ±8`, `7,059` votes), and **#7 of 67** in Image Edit (`1,459 ±7`, `10,485` votes), while on Artificial Analysis's live Image boards (checked December 19, 2026) it remains unrated.

| Arena.ai Board (updated Dec 16, 2026) | Muse Image 2 Rank | Rank Spread | Elo Score | Votes | Muse P50 Cost | Board Median Cost | Top Model on Board |
|---|---|---|---|---|---|---|---|
| **Multi-Image Edit** (`52` models) | **#4** | 2 – 5 | **1,480 ±6** | 11,047 | **`$0.01`** | `$0.05` | GPT-Image-2.5 Sunburst (`1,529`) |
| **Text-to-Image** (`90` models) | **#7** | 5 – 7 | **1,368 ±8** | 7,059 | **`$0.01`** | `$0.04` | GPT-Image-2.5 Sunburst (`1,428`) |
| **Image Edit — Single** (`67` models) | **#7** | 5 – 8 | **1,459 ±7** | 10,485 | **`$0.01`** | `$0.05` | GPT-Image-2.5 Sunburst (`1,518`) |

*Source: Arena.ai model and leaderboard pages (snapshot updated December 16, 2026). P50 cost reflects Arena.ai's median per-battle API estimate; Muse Image 2's P25/P50/P95 battle cost spans `$0.01` / `$0.01` / `$0.06` on Text-to-Image.*

The steepest gain shows up at the `$0.01` price tier. On Arena.ai's Text-to-Image Pareto frontier, the next highest-scoring `$0.01` model behind Muse Image 2 (`1,368`) is **Krea 2 Turbo** at `1,115` Elo—a **`+253` Elo gap** at the exact same unit price, followed by Recraft V4.1 Flash V2 (`1,099`) and P-Image (`1,033`). On Multi-Image Edit, Muse Image 2 improves by **`+82` Elo** over Meta's own July 2026 `muse-image-1.0` (`1,398`, #13) while keeping the `$0.01` list rate unchanged.

<img src="/images/muse-image-2-benchmarks/arena-pareto-frontier.png" alt="Scatter plot of Arena.ai Text-to-Image Elo scores against median P50 cost per image from $0.01 to $0.06, highlighting Muse Image 2 at 1,368 Elo and $0.01 on the Pareto frontier, 253 Elo above Krea 2 Turbo" width="1200" height="696" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Arena.ai Text-to-Image Elo versus P50 median cost per battle on a linear cost axis. Muse Image 2 anchors the `$0.01` frontier (`1,368` Elo), outscoring `$0.05` Nano Banana 3 (`1,341`) and `$0.04` Grok Imagine Image 2.0 (`1,318`), while trailing `#1` GPT-Image-2.5 Sunburst (`1,428` at `$0.04`) by `60` Elo. Based on Arena.ai Text-to-Image Leaderboard data (December 16, 2026).*

Two evaluation caveats belong next to those rankings. First, a live check of **Artificial Analysis** (`AA-Image-T2I v2.1`, 87 models; `AA-Image-Editing v2.1`, 62 models) on December 19, 2026 confirms that **Muse Image 2 is not yet listed** on either board; only the earlier **Muse Image** (`muse-image-1.0`) appears there at #18 on Text-to-Image (`1,127 ±11`, `9,948` samples, `$10.00/1k`) and #19 on Image Editing (`1,131 ±11`, `15,171` samples). Until Artificial Analysis publishes private-evaluator scores for v2, Arena.ai's crowdsourced battles remain the sole large-sample public benchmark. Second, Arena.ai's P50 cost estimates reflect typical battle configurations (medium/standard settings) and are lower than Artificial Analysis's max-tier API quotes (for example, GPT Image 2.6 Sunburst max lists at `$210.72` per 1,000 images on AA versus `$0.05` P50 on Arena for Medium).

### Muse Image 2 category ranks: where it climbs to #2 and #3

Breaking down Arena.ai's sub-categories shows that Muse Image 2's strongest relative edge is keeping real faces, photographic lighting, and embedded lettering intact across multi-image compositions:

- **Multi-Image Edit sub-categories (`40` models; Agentic `25`, Art `39`):** **#2 in Portraits** (`1,486`), **#3 in Photorealistic & Cinematic Imagery** (`1,484`), **#4 in Product, Branding & Commercial Design** (`1,518`), **#5 in Text Rendering** (`1,536`), **#5 in Cartoon, Anime & Fantasy** (`1,489`), and #6 in 3D (`1,487`), Agentic (`1,476`), and Art (`1,468`).
- **Text-to-Image sub-categories (`90` models; Agentic `35`):** **#5 in Photorealistic & Cinematic Imagery** (`1,378`), **#6 in Text Rendering** (`1,404`), **#6 in Portraits** (`1,396`), and #7 across Product/Branding (`1,355`), Cartoon/Anime (`1,369`), 3D (`1,360`), Art (`1,357`), and Agentic (`1,331`).
- **Single Image Edit sub-categories (`50`–`53` models; Agentic `30`):** **#5 in Text Rendering** (`1,538`), **#6 in Portraits** (`1,456`), #7 in Product/Branding (`1,495`), Cartoon/Anime (`1,480`), 3D (`1,477`), Art (`1,464`), and Photorealistic (`1,455`), dropping to **#9 in Agentic** (`1,440`)—consistent with v2 dropping v1's built-in search and code-execution planner.

## Muse Image 2 vs GPT Image 2, Nano Banana 3, and MAI-Image-2.7 {#muse-image-2-vs-gpt-image-2}

In **Muse Image 2 vs GPT Image 2**, [Nano Banana 3](/tutorials/nano-banana-3-benchmarks/), MAI-Image-2.7, Grok Imagine Image 2.0, and Seedream 5.5, OpenAI's GPT-Image-2.5/2.6 Sunburst family still holds #1–#3 on raw Elo across all three Arena boards, while Muse Image 2 delivers `96%–97%` of top Elo at **`$0.01`/image**—beating Nano Banana 3 on Text-to-Image (`+27` Elo) and trailing it by only `10`–`12` Elo on Edit boards at roughly one-third to one-fifth the price.

| Model | Arena T2I Elo (Rank) | Arena Single Edit (Rank) | Arena Multi-Image Edit (Rank) | Arena T2I P50 Cost | AA T2I Creator API Price (`/1k imgs`) |
|---|---|---|---|---|---|
| **GPT-Image-2.5 Sunburst** | **1,428 (#1)** | **1,518 (#1)** | **1,529 (#1)** | `$0.04` | `$210.72` (max tier) |
| **GPT-Image-2.6 Sunburst (Med)** | 1,415 (#2) | 1,480 (#3) | 1,492 (#2) | `$0.05` | `$210.72` (max tier) |
| **GPT-Image-2.5 Flare** | 1,399 (#3) | 1,485 (#2) | 1,473 (#5) | `$0.04` | `$210.72` (max tier) |
| **MAI-Image-2.7** | 1,378 (#5) | 1,475 (#4) | 1,450 (#7) | `$0.03` | `$34.82` (`$10.24` Flash) |
| **GPT-Image-2.6 Flare (Med)** | 1,376 (#6) | 1,455 (#8) | 1,445 (#8) | `$0.02` | `$210.72` (max tier) |
| **Muse Image 2 (`muse-image-2.0`)** | **1,368 (#7)** | **1,459 (#7)** | **1,480 (#4)** | **`$0.01`** | **`$10.00`** (official list) |
| **[Gemini Nano Banana 3](/tutorials/nano-banana-3-benchmarks/)** | 1,341 (#8) | 1,471 (#5) | 1,490 (#3) | `$0.05` | `$33.60` |
| **Grok Imagine Image 2.0** | 1,318 (#10) | 1,438 (#9) | — | `$0.04` | `$60.00` |
| **Gemini Nano Banana 2.1** | 1,303 (#11) | 1,416 (#13) | 1,417 (#11) | `$0.05` | `$33.60` |
| **Seedream 5.5** | 1,294 (#13) | 1,420 (#11) | 1,432 (#9) | `$0.02` | `$20.00` |

*Sources: Arena.ai Text-to-Image, Image Edit, and Multi-Image Edit boards (updated December 16, 2026); AA T2I Creator API prices read live from Artificial Analysis `AA-Image-T2I v2.1` on December 19, 2026 (where OpenAI is benchmarked at `max` quality, while Arena's P50 column reflects Medium/standard battle routing).*

Four selection boundaries fall directly out of that cross-board comparison:

- **High-volume catalogs, multi-variant exploration, and video keyframes → Muse Image 2 (`$0.01`).** Generating 10 candidates per brief (`n=10`) costs `$0.10`, and locking four character/location sheets before calling [Muse Video 2](/tutorials/muse-video-2-benchmark/) (`$0.08/s`) costs `$0.04`—versus `$0.13`–`$0.84` on Nano Banana 3 or GPT-Image-2.6 max. On Multi-Image Edit, Muse Image 2 also outscores GPT-Image-2.5 Flare (`+7` Elo), GPT-Image-2 Medium (`+25` Elo), MAI-Image-2.7 (`+30` Elo), and Seedream 5.5 (`+48` Elo).
- **Zero-compromise hero stills where per-image spend is secondary → GPT-Image-2.5/2.6 Sunburst.** OpenAI maintains a `49`–`60` Elo lead at #1 across all three Arena boards (`1,428` T2I, `1,518` Edit, `1,529` Multi-Image Edit). If your app generates one final hero banner per paid customer and budget allows `$0.04`–`$0.21` per image, Sunburst remains the quality ceiling.
- **Muse Image 2 vs Nano Banana 2.1 and Nano Banana 3 → split by task.** Against Google's older Nano Banana 2.1, Muse Image 2 wins on all three boards by `+65` Elo (T2I), `+43` Elo (Edit), and `+63` Elo (Multi-Image Edit) at less than one-third the `$33.60/1k` API rate. Against [Nano Banana 3](/tutorials/nano-banana-3-benchmarks/) (also used in [Google Flow image pipelines](/tutorials/google-flow-nano-banana-3/)), Muse Image 2 leads Text-to-Image by `+27` Elo (`1,368` vs `1,341`), while Nano Banana 3 edges ahead by `10`–`12` Elo on Edit (`1,471` vs `1,459`) and Multi-Image Edit (`1,490` vs `1,480`) and retains native multimodal grounding inside Gemini's API.
- **Exact low-cost edit alternatives → MAI-Image-2.7-Flash vs Muse Image 2.** On Artificial Analysis's Image Editing board (where Muse Image 2 is not yet listed), Microsoft's MAI-Image-2.7-Flash sits at `$10.24/1k` (`1,180` AA Editing Elo), making it the closest price-tier rival to watch once Artificial Analysis scores `muse-image-2.0`.

## Meta Muse API pricing, OpenRouter latency, and pixel size math {#meta-muse-api-pricing}

**Meta Muse API** bills `muse-image-2.0` at a flat **`$0.01` per returned image** across every supported resolution (up to `4,608,000` pixels) and up to 10 reference inputs, while OpenRouter's live telemetry on December 19, 2026 measures P50 end-to-end latency at **`10.20s`**—about `35%` faster than `muse-image-1.0`'s `15.69s`.

Unlike [Muse Video 2](/tutorials/muse-video-2-benchmark/), which bills `$0.08/s` on both input and output clips, Meta's `dev.meta.ai/docs/pricing-rate-limits` table confirms that Muse Image 2 charges strictly per returned image: requesting `n=4` variants bills `$0.04` if all four succeed, and images blocked by safety filters or generation errors are not billed. Prompt length, attached reference images (up to 10, up to 50 MB each), and pixel dimensions do not change the unit price.

| Parameter / Metric | Exact `muse-image-2.0` specification | Production takeaway |
|---|---|---|
| **List API price** | **`$0.01` per returned image** (`$10 / 1,000`) | Same price at `512×512` and `2848×1600`; failed or safety-blocked outputs are `$0.00` |
| **Outputs per call (`n`)** | `1` to `10` (default `1`) | Batching `n=4` bills `$0.04`; use one call when exploring layout variants |
| **Pixel budget (`size`)** | `262,144` to `4,608,000` px (`WxH`, each side rounded up to a multiple of `16` for cap validation); aspect ratio `1:4` to `4:1` | Square runs `512×512` to `2144×2144`; 16:9 caps near `2848×1600`; exact non-multiple-of-16 sizes are returned verbatim; ratios like `"16x9"` return HTTP `400` |
| **Default (`auto` / omitted)** | Model picks aspect ratio up to `~2.6M` pixels (`1600×1600` square, `2048×1152` 16:9) | Leave `auto` for flexible framing; pass exact `"1280x720"` when generating Muse Video 2 keyframes |
| **Output format & encoding** | `webp` (default), `png`, `jpeg`; `response_format: "b64_json"` only | Base64 payloads at `2848×1600` PNG grow large—keep default `webp` unless downstream pipelines require lossless PNG |
| **OpenRouter P50 latency** | **`10.20s`** (3-day window, Dec 19, 2026; Playground `1536×864` sample `9.7s`) | `35%` faster median turnaround than `muse-image-1.0` (`15.69s` 1-week P50 on OpenRouter) |
| **OpenRouter 3-day availability** | `100.00%` uptime, **`98.82%` availability** (`98.13%` over last 24h; Meta upstream `98.99%`) | Early launch week still shows `~1.2%–1.9%` transient error rate; build exponential backoff retries |

Meta's `dev.meta.ai` rate-limit table currently lists `150 RPM` (no TPM limit) for `muse-image-1.0` and does not yet print a separate RPM row for `muse-image-2.0`. Even below team RPM caps, Meta enforces gradual ramp-up protection: sudden traffic spikes return `HTTP 429` with `"Your traffic to this model increased too quickly"` and a `Retry-After: 60` header, so batch migrations onto `muse-image-2.0` should step concurrency up over several minutes.

<img src="/images/muse-image-2-benchmarks/scoped-edit-stages.jpg" alt="Four sequential Muse Image 2 edits of a cutaway moka pot and glass siphon coffee maker keeping all six text labels legible while only water levels and burner flames change across stages" width="1400" height="916" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Scoped iterative editing documented by Meta Model API (December 15, 2026): a coding agent generated four sequential brewing stages—each an edit of the prior output—keeping all six technical callout labels ("Collecting chamber", "Filter basket", "Water chamber", "Upper funnel", "Glass filter", "Lower flask") fixed while updating liquid levels and burner state.*

### Meta Model API vs OpenRouter, fal, Higgsfield, and Muse Code

Access surface determines both data-training defaults and deployment architecture:

- **Meta Model API (`https://api.meta.ai/v1`):** Pay-as-you-go at `$0.01`/image with no monthly minimum. Runs exclusively in **Standard mode**—Meta states Standard-mode API inputs and outputs are not used to train future Meta models (consistent with [our Muse Ember 1.1 API review](/tutorials/muse-ember-1-1/)). Unlike Meta's open-weight [Muse Glimmer 1.5](/tutorials/muse-glimmer-1-5-benchmarks/), Muse Image 2 is proprietary and hosted API-only.
- **OpenRouter (`meta/muse-image-2`):** Lists the same `$0.01`/image rate routed 100% to Meta as the single upstream provider (`66K` context listed). Useful when you want one billing key across OpenRouter models, though direct Meta ZDR policies do not cover third-party gateways.
- **Muse Code CLI (`dev.meta.ai/install.sh`):** Supports either pay-as-you-go API keys (Standard mode) or monthly subscriptions (`$5` Everyday to `$200` Maximum). **Watch the privacy default**: Muse Code subscriptions default to **Contributor mode**, which allows Meta to train on prompts, files, and outputs unless you explicitly turn it off in settings.
- **Partner creative platforms & consumer apps:** Launch partners fal, Runway (including Runway Dev API), OpenArt, and Higgsfield (see [our Higgsfield credit math audit](/tutorials/higgsfield-gpu-harness/) before comparing platform credits against `$0.01` direct API calls) host Muse Image 2, Adobe Firefly announced upcoming support, and consumer rollout spans the [Meta Muse app](/tutorials/meta-muse-ai-agent/), Meta AI, Instagram, Edits, WhatsApp, Messenger, and Meta Advantage+ creative.

## Muse Image 2.0 vs Muse Image 1.0 API differences and ZDR limits {#muse-image-2-api-migration}

Upgrading from `muse-image-1.0` to **`muse-image-2.0`** breaks existing agentic and conversational code because v2 removes built-in web search, image search, shell execution, Responses API state, SSE streaming, `temperature`, and `url` responses—while adding exact `WxH` sizing, `@Image1`–`@Image10` multi-image references, and Zero Data Retention (ZDR) coverage that rejects OpenAI SDK multipart edit uploads.

| Capability / Parameter | `muse-image-1.0` (Jul 2026) | `muse-image-2.0` (Dec 2026) | Migration impact |
|---|---|---|---|
| **Endpoints** | `/v1/images/generations`, `/v1/images/edits`, **plus `/v1/responses`** | `/v1/images/generations` and `/v1/images/edits` **only** | Stateful `previous_response_id` loops fail; resend the previous output image to `/v1/images/edits` |
| **Built-in web / image search & shell** | Enabled by default (`tool_enablement`) | **Removed** (no internet access; setting any flag to `true` returns `400`) | Fetch current facts or reference photos in your own agent first, then inject facts into `prompt` and photos into `images` |
| **Input image references** | Single/basic edits; no `@ImageN` tag syntax | Up to **10 input images** (JPEG/PNG/GIF/WebP/ICO, `≤50 MB` each) named `@Image1`..`@Image10` | Case-sensitive tags unlock multi-subject composition and character/style transfer |
| **Sizing (`size`)** | Aspect ratio only (model picks resolution) | **Exact `WxH` pixels** (`262,144`–`4,608,000` px, `1:4` to `4:1`) | Replace ratio strings with exact pixel strings like `"1536x1024"` |
| **`response_format`** | `b64_json` or `url` | **`b64_json` only** (`url` returns `400 unsupported_parameter`) | Decode `data[].b64_json` directly and store in your own object bucket |
| **`stream` & `temperature`** | Supported (`stream: true`, `temperature` `0`–`2`) | **Unsupported** (both return `400 unsupported_parameter`) | Strip both fields before swapping the model ID |
| **Zero Data Retention (ZDR)** | Covered | **Covered** (unlike `muse-video-2.0`, which returns `404` for ZDR teams) | ZDR teams can run `muse-image-2.0`, provided edits use raw JSON instead of multipart uploads |

### ZDR edits, `@ImageN` mention limits, and common HTTP 400 errors

Three contract rules in Meta's live schema (`dev.meta.ai/docs/api-reference/images/schemas`) and ZDR policy (`dev.meta.ai/help/policies-and-privacy/zero-data-retention`) trip up production migrations even when developers use the official OpenAI SDK:

1. **OpenAI SDK `client.images.edit()` fails under ZDR.** Standard (non-ZDR) teams can point the OpenAI SDK at `base_url="https://api.meta.ai/v1"` and upload files via `multipart/form-data` or `POST /v1/files`. Under **ZDR**, Meta disables both Files API uploads and multipart image uploads. ZDR teams must call `POST /v1/images/edits` with raw JSON and pass each image as a base64 `data:` URI (or public URL) inside `images[].image_url`, keeping `response_format: "b64_json"`:

```python
import base64
import os
import requests

def to_data_url(path: str, mime: str = "image/webp") -> str:
    with open(path, "rb") as f:
        return f"data:{mime};base64,{base64.b64encode(f.read()).decode('ascii')}"

resp = requests.post(
    "https://api.meta.ai/v1/images/edits",
    headers={
        "Authorization": f"Bearer {os.environ['MODEL_API_KEY']}",
        "Content-Type": "application/json",
    },
    json={
        "model": "muse-image-2.0",
        "prompt": "Place the character from @Image1 inside the studio in @Image2, soft overcast light.",
        "images": [
            {"image_url": to_data_url("character.webp")},
            {"image_url": to_data_url("studio.webp")},
        ],
        "size": "1536x1024",
        "output_format": "webp",
        "safety_identifier": "hashed-end-user-id",
    },
    timeout=60,
)
resp.raise_for_status()
img_bytes = base64.b64decode(resp.json()["data"][0]["b64_json"])
```

2. **Every `@ImageN` mention counts toward the 10-image cap.** Meta's schema specifies that `@Image1`..`@Image10` tags are case-sensitive, referencing an unattached index returns HTTP `400`, and **each mention in the prompt counts toward the 10-image budget alongside any attached image that no tag names**. Repeating `@Image1` six times and `@Image2` five times in a long scene prompt counts as 11 image slots and fails with `400` naming `prompt`; introduce each reference once and refer back to it by subject name ("the courier", "the storefront").
3. **Safety identifiers and crop alignment.** Meta blocks A-list celebrities, national politicians, and iconic major-studio characters with `400 content_policy_violation`. Multi-tenant apps should attach a hashed `safety_identifier` (`≤64` chars, taking precedence over deprecated `user`) so abuse enforcement targets one user instead of your API key. For exact canvas alignment during in-place edits, Meta's prompting skill (`dev.meta.ai/docs/skills/image-generation.md`) recommends requesting the exact input dimensions or pre-cropping to a supported size and pasting back using the saved crop offset.

For teams building multi-model pipelines tracked on [AgentsPulse](/), the practical split is straightforward: route high-volume generation, multi-reference character sheets, and ZDR-compliant image editing to `muse-image-2.0` at `$0.01`/image, keep an external search step ahead of the prompt whenever real-world facts matter, and reserve `$0.04`–`$0.21` GPT-Image-2.5/2.6 Sunburst calls for final hero visuals where a `50`–`60` Elo ceiling justifies four to twenty times the spend.

## References {#references}

1. Meta Model API, [Image generation with Muse Image (`muse-image-2.0`)](https://dev.meta.ai/docs/muse-image) and [Images API schemas](https://dev.meta.ai/docs/api-reference/images/schemas) — official endpoints, exact `WxH` pixel limits, `@ImageN` reference rules, and `muse-image-1.0` vs `muse-image-2.0` differences (verified December 19, 2026).
2. Meta Model API, [Pricing and rate limits](https://dev.meta.ai/docs/pricing-rate-limits) and [Zero Data Retention (ZDR) policy](https://dev.meta.ai/help/policies-and-privacy/zero-data-retention) — flat `$0.01`/image billing, Standard vs Contributor privacy modes, and ZDR multipart upload restrictions (verified December 19, 2026).
3. Meta Model API, [Prompting Muse Image (`image-generation.md`)](https://dev.meta.ai/docs/skills/image-generation.md) and [Start creating with Muse Image 2 and Muse Video 2](https://dev.meta.ai/resources/blog/build-with-muse-image-2-and-muse-video-2) — official prompting guidance, no-internet constraint, and four-stage iterative edit workflow (December 15, 2026).
4. Arena.ai, [Text-to-Image Leaderboard](https://arena.ai/leaderboard/text-to-image) and [Image Edit / Multi-Image Edit Leaderboards](https://arena.ai/leaderboard/image-edit) — blind Elo rankings, sub-category ranks, and P50 battle-cost Pareto frontier (snapshot updated December 16, 2026).
5. Artificial Analysis, [AA-Image-T2I v2.1](https://artificialanalysis.ai/image/leaderboard/text-to-image) and [AA-Image-Editing v2.1](https://artificialanalysis.ai/image/leaderboard/editing), alongside [OpenRouter Muse Image 2 telemetry](https://openrouter.ai/meta/muse-image-2) — live competitor API pricing, AA listing verification, and P50 latency/availability metrics (checked December 19, 2026).

