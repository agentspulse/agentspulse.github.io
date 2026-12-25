---
layout: article-sky
article_variant: research-review
lang: en
title: "Ideogram 4.6 Layerize Benchmarks, Per-Layer API Pricing, and v2 Export Limits"
seo_title: "Ideogram 4.6 Layerize: Benchmarks, Pricing & API Limits"
description: "Ideogram 4.6 Layerize audit: Rapidata #1 overall vs #5 cutout/background scores, $0.04+$0.03/layer pricing, editable SVG/HTML text, and v2 API limits."
keywords: "ideogram 4.6 layerize, ideogram layerize, ideogram layerize text"
tags: [ideogram, image-editing, api-pricing, benchmarks, svg, comfyui]
categories: [ai-models]
permalink: /tutorials/ideogram-4-6-layerize/
thumbnail: "/images/ideogram-4-6-layerize/cover.jpg"
og_image: "/images/ideogram-4-6-layerize/cover.jpg"
date: 2026-12-25
last_modified_at: 2026-12-25
author_name: "AgentsPulse Editorial Team"
cover_alt: "Axonometric editorial diagram showing a flat graphic split by Ideogram 4.6 Layerize into a reconstructed z=0 background plane, transparent foreground cutout plane, and editable SVG text layer"
cover_width: 1300
cover_height: 731
zoomable_images: true
review_eyebrow: "Image layerization benchmark & API audit"
research_scope: "Ideogram 4.6 Layerize model page & v2 API Reference (Dec 22, 2026) · Rapidata Image Layerization benchmark (bmk_1ePDMaXWTsSSse, 125k responses across 3 sub-leaderboards) · Runware, ComfyUI Router, fal.ai, and Layer.ai integration docs"
scope_note: "Checked December 25, 2026 against Ideogram's published model page, API v2 documentation, Rapidata's live sub-leaderboards, and partner docs. Ideogram 4.6 Layerize launched three days ago (Dec 22, 2026); no independent Reddit or Hacker News production stress tests are available yet, and latency figures reflect vendor-reported and WaveSpeed estimates."
dek: "Ideogram 4.6 Layerize tops Rapidata's December 2026 Image Layerization leaderboard at 1,117 Elo and $0.19 per sample, yet ranks fifth of seven on both object separation and clean backgrounds—making its $0.04 + $0.03/layer API a clear win for pixel-faithful ad localization, but a sharper trade-off when heavy object removal comes first."
key_takeaways:
  - "Rapidata's three 12k-vote sub-leaderboards explain the headline #1 rank: Ideogram 4.6 Layerize scores 1,344 ±31 (#2) on Reconstruction (+371 Elo above #3 Seedream 5.5), while ranking #5 on Layer Separation (1,076 ±29) and #5 on Clean Background (979 ±28), tying Seedream 5.0 Pro 0.50 head-to-head."
  - "API billing is $0.04 per image (background included) plus $0.03 per foreground layer, capped at 30 billed foreground layers ($0.94 max) at both 1K and 2K—cutting an 8-layer 2K ad to $0.28 versus $0.323 on Seedream 5.5 and $0.4536+ on Nano Banana 3."
  - "Prompting directly governs your bill: Runware's documented flat-lay ad test returned 19 layers unprompted (9 of them loose paper clips, $0.58 at Ideogram rates), whereas naming three target elements left small props on the background ($0.13)."
  - "Operational boundaries in v2 API: editable_text defaults to false, native PSD export is absent, full-design SVG is not guaranteed on 4.6, signed asset/font URLs expire after 24 hours, and org concurrency caps at 40 in-flight assets."
article_toc:
  - id: "ideogram-4-6-layerize-benchmarks"
    label: "Rapidata Sub-Benchmarks"
  - id: "ideogram-4-6-layerize-pricing"
    label: "Per-Layer API Pricing"
  - id: "ideogram-layerize-text-api"
    label: "Editable Text & API Limits"
  - id: "ideogram-layerize-hosting"
    label: "Direct API vs. Partners"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/ideogram-4-6-dev/"
    title: "Ideogram 4.6 dev: Architecture & Weights"
    description: "Open-weight 9.3B single-stream DiT image editor released two weeks earlier, contrasted with hosted-only Layerize."
  - url: "/tutorials/nano-banana-3-benchmarks/"
    title: "Nano Banana 3 Benchmarks & Pricing"
    description: "API pricing and evaluation context for Google's Nano Banana 3, ranked #3 overall on the same Rapidata layerization board."
  - url: "/tutorials/ideogram-canvas/"
    title: "Ideogram Canvas Ecosystem"
    description: "How Ideogram's design canvas integrates native editing tools, including earlier text layerization workflows."
---
**Ideogram 4.6 Layerize**—Ideogram's hosted image-decomposition model and v2 API (`POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6`), released December 22, 2026—ranks #1 overall (`1,117 ±16`) in Rapidata's 125,000-response Image Layerization benchmark at `$0.19` per sample, while finishing fifth of seven on both object separation (`1,076 ±29`) and clean backgrounds (`979 ±28`). It accepts flattened JPEG, PNG, or WebP files up to 50 MB and returns a reconstructed background, positioned transparent cutouts, and optional editable text layers at **$0.04 per image plus $0.03 per foreground layer** (capped at 30 billed layers, or `$0.94`, across 1K and 2K).

Unlike [Ideogram 4.6 dev](/tutorials/ideogram-4-6-dev/)—the 9.3B open-weight image editor shipped two weeks earlier—**ideogram 4.6 layerize** is cloud-only, and checking Rapidata's three underlying sub-leaderboards exposes a clear workload split: Ideogram takes #1 overall by scoring **1,344 ±31 (#2)** on pixel reconstruction (+371 Elo above #3 Seedream 5.5), while tying Seedream 5.0 Pro at a **0.50** head-to-head win rate. Teams wiring **ideogram layerize** into editors or ad-localization pipelines also need to design around four v2 API boundaries: `editable_text` defaults to `false`, native PSD export is absent, full-design SVG output is not guaranteed on 4.6, and signed asset, SVG, and font URLs expire after 24 hours.

## Ideogram 4.6 Layerize benchmarks: Rapidata sub-scores vs. Seedream 5.0 and Nano Banana 3 {#ideogram-4-6-layerize-benchmarks}

**Ideogram 4.6 Layerize** ranks **#1 overall (1,117 ±16)** on Rapidata's December 2026 Image Layerization benchmark because it pairs near-top **Reconstruction (1,344 ±31, #2)** with usable cutouts and background fill, whereas rivals either preserve pixels while failing to separate layers (Qwen-Image-Layered) or produce cleaner cutouts at the cost of altering the reassembled design (Seedream 5.0 Flash/Pro and Nano Banana 3).

Rapidata's public benchmark (`bmk_1ePDMaXWTsSSse`, published December 21–22, 2026) aggregates roughly 125,000 human pairwise votes across seven models—36,000 responses per model overall, split evenly across three 12,000-response sub-leaderboards: **Reconstruction** (how faithfully the reassembled stack matches the original image), **Layer Separation** (how cleanly objects are cut out), and **Clean Background** (how convincingly occluded regions are inpainted). Rapidata's own leaderboard note emphasizes that models whose 95% confidence intervals overlap cannot yet be statistically separated.

<figure>
<img src="/images/ideogram-4-6-layerize/rapidata-subbenchmarks.png" alt="Horizontal grouped bar chart comparing seven image layerization models across Rapidata's three sub-leaderboards: Reconstruction, Layer Separation, and Clean Background. Ideogram 4.6 Layerize scores 1344 (#2) on Reconstruction, 1076 (#5) on Layer Separation, and 979 (#5) on Clean Background, while Seedream 5.0 Flash leads Layer Separation (1232) and Clean Background (1282) but finishes last on Reconstruction (659), and Qwen-Image-Layered leads Reconstruction (1345) while collapsing to 445 and 483 on the other two." width="1600" height="886" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Rapidata Image Layerization sub-leaderboard breakdown (12k responses per model per sub-board, Dec 22, 2026). Ideogram's overall lead comes almost entirely from preserving pixel fidelity when layers are reassembled. Chart: AgentsPulse, based on Rapidata benchmark bmk_1ePDMaXWTsSSse.</em></figcaption>
</figure>

Putting all four Rapidata leaderboards side by side clarifies why the overall rank alone can mislead model selection:

| Model (Organization) | Rapidata Cost / Sample | Overall Elo (36k) | Reconstruction (12k) | Layer Separation (12k) | Clean Background (12k) | Ideogram H2H Win Rate |
|---|---:|---:|---:|---:|---:|---:|
| **Ideogram 4.6 Layerize** (Ideogram) | **$0.19** | **1,117 ±16 (#1)** | **1,344 ±31 (#2)** | 1,076 ±29 (#5) | 979 ±28 (#5) | — |
| **Seedream 5.0 Pro** (ByteDance) | $0.48 | 1,085 ±16 (#2) | 867 ±29 (#5) | 1,209 ±30 (#2) | 1,214 ±30 (#2) | 0.50 |
| **Nano Banana 3** (Google) | $0.28 | 1,080 ±16 (#3) | 961 ±29 (#4) | 1,132 ±29 (#3) | 1,177 ±29 (#3) | 0.51 |
| **Seedream 5.5** (ByteDance) | $0.29 | 1,052 ±16 (#4) | 973 ±29 (#3) | 1,130 ±29 (#4) | 1,075 ±29 (#4) | 0.55 |
| **Seedream 5.0 Flash** (ByteDance) | $0.21 | 1,050 ±16 (#5) | 659 ±31 (#7) | **1,232 ±30 (#1)** | **1,282 ±31 (#1)** | 0.53 |
| **Ming-Image-0.2-Design-Layer** (inclusionAI) | $0.16 | 815 ±16 (#6) | 851 ±30 (#6) | 775 ±31 (#6) | 790 ±30 (#6) | 0.69 |
| **Qwen-Image-Layered** (Alibaba) | $0.20 | 802 ±17 (#7) | **1,345 ±32 (#1)** | 445 ±37 (#7) | 483 ±36 (#7) | 0.71 |

Three practical findings fall directly out of this table:

1. **The fidelity-versus-separation split is real.** Alibaba's Qwen-Image-Layered ties Ideogram at the top of Reconstruction (`1,345 ±32` vs `1,344 ±31`) because its layers recombine into the original image with minimal drift, yet it collapses on Layer Separation (`445`) and Clean Background (`483`). ByteDance's Seedream 5.0 Flash sits at the opposite extreme: #1 in Layer Separation (`1,232`) and #1 in Clean Background (`1,282`), but dead last in Reconstruction (`659`). Ideogram occupies the middle ground that maximizes composite score—keeping pixel drift low enough for brand-strict ads while still isolating usable objects.
2. **Overall head-to-head margins at the top are razor-thin.** Ideogram's 95% confidence interval lower bound (`1,101`) touches Seedream 5.0 Pro's upper bound (`1,101`), and Rapidata's overall head-to-head matrix puts Ideogram at **0.50** against Seedream 5.0 Pro and **0.51** against Google's [Nano Banana 3](/tutorials/nano-banana-3-benchmarks/). Quality parity at the top shifts the decisive differentiator to unit cost and workload fit.
3. **Cost-per-sample is where Ideogram clearly dominates the Pareto frontier.** Across Rapidata's evaluation set, Ideogram averaged **$0.19 per sample** (corresponding to roughly five foreground layers on average), beating Seedream 5.0 Pro (`$0.48`) by 60%, Seedream 5.5 (`$0.29`) by 34%, and Nano Banana 3 (`$0.28`) by 32%. Only Ming-Image-0.2-Design-Layer (`$0.16`, overall 815) costs less.

<figure>
<img src="/images/ideogram-4-6-layerize/rapidata-cost-pareto.png" alt="Scatter plot of Rapidata overall Elo score versus cost per sample from December 21, 2026 showing Ideogram 4.6 Layerize (1117 plus or minus 16 at $0.19) and Ming-Image-0.2-Design-Layer (815 at $0.16) defining the Pareto frontier, ahead of Seedream 5.0 Flash ($0.21, 1050), Nano Banana 3 ($0.28, 1080), Seedream 5.5 ($0.29, 1052), and Seedream 5.0 Pro ($0.48, 1085)" width="1600" height="1181" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Rapidata overall Elo versus cost per sample (Dec 21, 2026; vertical bars show 95% CI). Ideogram 4.6 Layerize and Ming-Image-0.2-Design-Layer sit on the cost-quality Pareto frontier. Source: Rapidata (bmk_1ePDMaXWTsSSse), rendered from Ideogram's published SVG chart.</em></figcaption>
</figure>

### Ideogram 4.6 Layerize latency and 75-image reliability caveats {#vendor-latency-caveats}

Alongside Rapidata, Ideogram published an internal 75-image 2K test reporting **100% completion reliability** (`75/75` returned layers) for Layerize versus **96%** (`72/75`) for Nano Banana 3 and **93.3%** (`70/75`) for Seedream 5.5, plus a single illustrated railway poster case study (chosen from 57 internal images at `960 × 1,375` px) where Layerize scored `4.33 / 5` across 26 layers versus `3.33 / 5` (6 layers) for Nano Banana 3 and `2.67 / 5` (26 layers) for Seedream 5.5.

Treat the accompanying latency chart with caution. Ideogram lists **~37 seconds** per 2K image for Layerize against **111.6 seconds** median for Nano Banana 3 and **112.8 seconds** median for Seedream 5.5, plus WaveSpeed December 22 estimates for Seedream 5.0 Pro (`~69 s`), Seedream 5.0 Flash (`~55 s`), and Qwen-Image-Layered (`~12 s`). Ideogram's own methodology note discloses two measurement boundaries: the 111.6 s and 112.8 s medians came from an earlier 67-image overlap while the **~37 s** Layerize figure came from a separate post-optimization run—meaning *"these timings give context for each model and do not establish a head-to-head speed ratio"*—and WaveSpeed's estimates run faster than Ideogram's own timings on the overlapping models, so cross-harness numbers are not directly comparable. Similarly, the 75-image reliability percentage counts only whether a request returned layers, not whether those layers passed quality review.

## Ideogram 4.6 Layerize API pricing and prompt cost control {#ideogram-4-6-layerize-pricing}

The **Ideogram 4.6 Layerize** API charges **$0.04 per image** (including the reconstructed background) plus **$0.03 per foreground layer**, with billing capped after **30 foreground layers ($0.94 maximum)** at identical rates for both 1K and 2K outputs—making prompt discipline the primary lever for controlling per-request spend.

No subscription is required to call the v2 API (web-app credits follow a separate pricing grid). Because Ideogram charges per extracted foreground layer while ByteDance's Seedream 5.5 and Google's Nano Banana 3 bill per output image (background plus every foreground mask/cutout), the cost curve diverges immediately as scenes grow denser:

<figure>
<img src="/images/ideogram-4-6-layerize/per-layer-pricing-curve.png" alt="Line chart comparing 2K API cost per image from 1 to 35 foreground layers: Ideogram 4.6 Layerize rises linearly at $0.04 plus $0.03 per layer and flattens at the 30-layer $0.94 billing cap, staying below Seedream 5.5 ($0.008 plus $0.035 per output) and Nano Banana 3 ($0.0504 per output plus input and reasoning fees) across the full range. Callouts mark 3 prompted layers ($0.13), an 8-layer typical ad ($0.28 vs $0.4536+, -38%), and Runware's 18-foreground-layer unprompted test ($0.58)." width="1600" height="875" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>2K API cost per image by foreground layer count (full-size background + N foreground layers). Ideogram's 30-layer billing cap bounds worst-case spend at $0.94 even on dense illustrations. Chart: AgentsPulse, based on Ideogram, BytePlus ModelArk, Google Gemini API pricing, and Runware documentation (Dec 2026).</em></figcaption>
</figure>

| Foreground Layers (N) | Ideogram 4.6 Layerize (1K & 2K) | Seedream 5.5 (2K full-size)* | Nano Banana 3 (2K)* | Savings vs. Nano Banana 3 |
|---:|---:|---:|---:|---:|
| **3 layers** (prompt-scoped ad) | **$0.13** | $0.148 | $0.2016+ | ≥35.5% |
| **5 layers** (Rapidata avg ~$0.19) | **$0.19** | $0.218 | $0.3024+ | ≥37.2% |
| **8 layers** (Ideogram ad example) | **$0.28** | $0.323 | $0.4536+ | ≥38.3% |
| **18 layers** (unprompted flat-lay) | **$0.58** | $0.673 | $0.9576+ | ≥39.4% |
| **30 layers** (Ideogram billing cap) | **$0.94** | $1.093 | $1.5624+ | ≥39.8% |
| **35 layers** (above cap) | **$0.94** (capped) | $1.268 | $1.8144+ | ≥48.2% |

*\*Competitor formulas from Ideogram's published 2K rate breakdown citing BytePlus ModelArk (`$0.008` input + `$0.035` per full-size output; smaller outputs can cost less) and Google Gemini API pricing (`$0.0504` per output plus input/reasoning fees; Ideogram's published chart ends at 38 foreground layers). Ideogram's 1,000-ad campaign estimate at 8 foreground layers totals **$280** versus **$453.60+** on Nano Banana 3 (one request per ad).*

Per-layer billing creates a trap that standard per-image APIs (such as [Muse Image 2](/tutorials/muse-image-2-benchmarks/) or flat-rate generation endpoints) do not have: leaving `prompt` blank hands layer-splitting decisions entirely to the model. Runware's integration guide for `ideogram:4.6@layerize` documents a concrete back-to-school overhead flat-lay ad containing a backpack, notebook, scissors, ruler, eraser, pencils, six loose paper clips, a headline, and a CTA button. Without a prompt, Layerize returned **19 layers—nine of them individual paper clips** (1 background + 18 foreground layers = **$0.58** at Ideogram API rates). Passing a focused instruction—`"Separate only the headline, the backpack and the button, each on its own layer"`—kept all remaining props baked cleanly into the background and cut the output to three target foreground layers (**$0.13**, a 78% reduction on the same image).

For cost verification before and after execution, Ideogram's v2 API exposes two billing hooks:

- **Pre-flight quoting (`?dry_run=true`)**: Appending `dry_run=true` validates the request and returns a `PriceQuote` object with `usd_micros` and `upper_bound_usd_micros` without generating, storing, billing, or running safety moderation. Note that `dry_run` does not check account balance or in-flight limits, so the real call can still return `402` or `429`.
- **Post-run reconciliation**: Because Layerize uses variable per-layer pricing, read `usage_cost_usd_micros` from `GET /v2/generations/{generation_id}` or `GET /v2/account/usage` to log exact spend per asset rather than assuming a static per-call rate.

<p><strong>Managing multi-model creative stacks.</strong> Layerization pipelines rarely stop at one endpoint—teams often pair Ideogram's layer API with multimodal LLMs for prompt scoping, ad copy localization, or automated QA across localized variants. If you prefer consolidating multiple LLM and multimodal APIs under a single key and billing dashboard, a unified gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=ideogram-4-6-layerize"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> is one option to evaluate alongside direct provider accounts.</p>
<p><small>Disclosure: this page contains an affiliate link. If you sign up through it, we may earn a commission at no extra cost to you.</small></p>

## Ideogram Layerize text and v2 API schema: SVG, HTML, and no-PSD limits {#ideogram-layerize-text-api}

Calling `POST https://api.ideogram.ai/v2/design/layerize/ideogram-4-6` keeps all lettering baked inside raster image layers by default; you must pass `editable_text=true` to extract structured **ideogram layerize text** layers (with font matching, styled spans, and per-layer SVG downloads), while planning around three hard boundaries: no native PSD export, no guaranteed full-design SVG, and 24-hour signed URL expiry.

The endpoint accepts `multipart/form-data` with an `Api-Key` header and either a binary `image` upload (JPEG, PNG, or WebP up to **50 MB**) or an `image_asset_identifier` referencing a prior Ideogram upload/generation—never both in the same request. Optional parameters include `prompt`, `resolution_tier` (`1k` or `2k`), `private` (defaults to `true`; enterprise accounts are always private), `async` (defaults to `false`), `target_collection_id`, and `webhook_url`.

```bash
curl -X POST "https://api.ideogram.ai/v2/design/layerize/ideogram-4-6" \
  -H "Api-Key: $IDEOGRAM_API_KEY" \
  -F "image=@campaign-ad.png" \
  -F "resolution_tier=2k" \
  -F "editable_text=true" \
  -F "prompt=Keep the bottle, cap, and label on one layer. Separate the headline and CTA button."
```

On completion, `data[0].document` returns a `schema_version: 1` scene graph (`canvas.width`, `canvas.height`, and `layers[]`) ordered strictly **back to front**: index `0` is the reconstructed background and the array index acts directly as CSS `z-index` across three layer types (`image`, `text`, and `container`). Each layer specifies pixel coordinates `box` (`x`, `y`, `width`, `height`) from the top-left origin plus optional clockwise `rotation` in degrees around the box center.

When `editable_text=true` is enabled (extending the earlier text-only workflow documented in [Ideogram Canvas](/tutorials/ideogram-canvas/)), each reconstructed `type: "text"` layer carries:

- **Typography & styling**: `text`, `font` (`family`, `size_px`, `weight`, `style`, `horizontal_scale`, and an expiring `file_url`), `layout` (`alignment`), `fill` (`solid` hex or `gradient` with `angle_deg` and `stops`), `spans` (character-level color runs), `strokes`, `shadows`, `blend_mode`, and `opacity`.
- **Per-layer SVG download (`layers[].svg_url`)**: Available on individual text layers with matched fonts embedded, allowing web editors to edit text programmatically via JSON or download single-layer vectors.
- **Automatic raster fallback**: Any stylized, warped, or heavily occluded lettering that the model cannot cleanly rebuild as editable text stays inside its raster image layer rather than failing the request.

Five operational limits in the v2 API specification directly affect production pipelines:

| API Boundary | Exact v2 Specification | Production Impact |
|---|---|---|
| **No native PSD export** | Native response emits JSON (`document`), PNG/image URLs, per-text-layer `svg_url`, and standalone HTML. | Built for web canvases, HTML editors, and programmatic ad pipelines—teams needing Photoshop `.psd` files must convert client-side or route through a partner such as Layer.ai. |
| **No guaranteed full-design SVG** | Docs state explicitly: *"Ideogram 4.6 does not guarantee a full-design SVG"* (`data[0].svg_url`). | Do not build a pipeline that assumes `data[0].svg_url` exists; assemble from `document.layers` or fetch HTML via `GET /v2/design/html/{layerize_id}`. |
| **24-hour signed URL & font expiry** | Image, SVG, and `font.file_url` links expire after **24 hours**; `GET /v2/design/html/{layerize_id}` can fail once uploaded API font caches expire. | Download and persist all layer assets, SVGs, fonts, and HTML into your own object storage immediately after completion. |
| **Concurrency & polling caps** | **40 concurrent in-flight** images/videos per organization across all endpoints (`429` + `reject_reason: "inflight_limit"`); polling `GET /v2/generations/{generation_id}` capped at **1,000 requests / 10 s**. | Cap worker pools below 40 or switch batch jobs to `async=true` + `webhook_url` (HTTPS only, Ed25519 signed against `https://api.ideogram.ai/v1/.well-known/jwks.json`; private/loopback/metadata hosts rejected). |
| **Timeout retry risk** | Retrying after `429` is safe (request never ran); retrying after a client timeout is **not** safe. | Set HTTP timeouts comfortably above ~37 s (Ideogram's Python example uses `timeout=240`) or run asynchronously to avoid duplicate billing on slow 2K jobs. |

## Ideogram Layerize hosting options: direct API vs. Runware, ComfyUI, fal.ai, and Layer.ai {#ideogram-layerize-hosting}

Unlike open-weight checkpoints such as [Ideogram 4.6 dev](/tutorials/ideogram-4-6-dev/) or self-hosted [open-weight image models](/tutorials/best-open-weight-models/), **Ideogram 4.6 Layerize** has no downloadable local weights—teams choose between calling Ideogram's v2 API directly or routing through four third-party platforms that launched support on December 22–23, 2026.

| Access Path | Model ID / Endpoint | Billing & Privacy | Best Fit |
|---|---|---|---|
| **Ideogram v2 API (direct)** | `POST /v2/design/layerize/ideogram-4-6` | `$0.04 + $0.03/fg` (cap `$0.94`), `dry_run=true` quotes, `private=true` default | Full `schema_version: 1` JSON, `editable_text=true` font/span metadata, standalone HTML export (`GET /v2/design/html/{layerize_id}`), and Ed25519 webhooks. |
| **Runware** | `ideogram:4.6@layerize` | `$0.04` base + per-layer (capped at 30 billed layers; supports up to 130 returned layers); **Zero Data Retention (ZDR)** | Enterprise privacy policies requiring ZDR, or dense illustrations exceeding 30 layers where you still want the 30-layer billing cap. |
| **ComfyUI / Comfy Router** | `ideogram/ideogram-4-6-layerize` | Comfy API key (`COMFY_API_KEY`) via Partner Nodes / SDK (`comfy-sdk`, `@comfyorg/sdk`) | Node-based visual pipelines chaining Layerize with local upscaling, retouching, or [local-vs-cloud photo workflows](/tutorials/topaz-photo-enhancement/). |
| **Layer.ai** | `ideogram-v4-6-layerize` | `1 CU` per layer; Web UI, REST API, and MCP server (`https://mcp.app.layer.ai/mcp`) | Game art and studio teams that specifically need **layered PSD export** or agent-accessible MCP tooling without writing a custom PSD converter. |
| **fal.ai & Lovart** | `ideogram/v4.6/layerize` (fal) / Lovart web canvas | Platform credit/usage billing | Teams already standardized on fal serverless queues or designers wanting interactive canvas editing without touching HTTP code. |

### Ideogram 4.6 Layerize vs. Seedream 5.0 Flash and Nano Banana 3: which to pick {#choosing-model-and-endpoint}

Based on the verified Rapidata sub-leaderboards and API specifications checked on December 25, 2026, selection splits cleanly by use case:

- **Ad localization, price swaps, and brand-strict asset rework**: Use **Ideogram 4.6 Layerize** via the direct v2 API with `editable_text=true` and an explicit `prompt` naming only the elements you intend to edit. Its Reconstruction score (`1,344 ±31`) keeps untouched brand artwork faithful, and scoping prompts avoids paying `$0.03` per stray background prop.
- **Heavy object removal where hidden background reconstruction matters most**: Evaluate **Seedream 5.0 Flash** (`$0.21/sample`, #1 Clean Background at `1,282` and #1 Layer Separation at `1,232`), **Seedream 5.0 Pro** (`$0.48/sample`, #2 in both), or **Nano Banana 3** (`$0.28/sample`, #3 in both)—accepting weaker exact-pixel reconstruction (`659`–`961`) in exchange for cleaner cutouts and inpainted backdrops.
- **Photoshop-first studio handoffs or ZDR compliance**: Route **Ideogram 4.6 Layerize** through **Layer.ai** if layered PSD export is non-negotiable, or through **Runware** if Zero Data Retention is required. Keep in mind that Layerize is three days old as of December 25, 2026, with no independent community stress tests yet published on Reddit or Hacker News—validate edge cases (shadows, glass, overlapping typography) on a small `dry_run`-quoted batch before migrating full campaign volume.

## References {#references}

1. Ideogram AI, [*Ideogram 4.6 Layerize — Model Page, Benchmarks, Pricing, and Methodology*](https://ideogram.ai/models/ideogram-4.6-layerize/), December 22, 2026.
2. Ideogram AI, [*Ideogram API v2 Reference — Layerize (`POST /v2/design/layerize/ideogram-4-6`), Download HTML, Price Quotes, Rate Limits, and Responses*](https://developer.ideogram.ai/v2/api-reference/images/layerize/ideogram-4-6.md), checked December 25, 2026.
3. Rapidata, [*Image Layerization Human-Preference Benchmark (`bmk_1ePDMaXWTsSSse`)*](https://app.rapidata.ai/mri/benchmarks/bmk_1ePDMaXWTsSSse) — Overall, Reconstruction, Layer Separation, and Clean Background leaderboards (125k responses), December 21–22, 2026.
4. Runware, [*Choosing the Layers — Ideogram 4.6 Layerize API (`ideogram:4.6@layerize`) Documentation*](https://runware.ai/docs/en/providers/ideogram), December 22, 2026.
5. ComfyUI & Layer.ai, [*Comfy Router API Reference (`ideogram/ideogram-4-6-layerize`)*](https://docs.comfy.org/api-reference/partner-nodes/ideogram/ideogram-4-6-layerize) and [*Layer.ai Model Page (`ideogram-v4-6-layerize`)*](https://layer.ai/models/ideogram-v4-6-layerize), December 22–23, 2026.

