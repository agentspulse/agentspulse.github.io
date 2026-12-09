---
layout: article-sky
article_variant: research-review
lang: en
title: "Nano Banana 3 Benchmarks, API Pricing, and Limits vs 2.1 and GPT-Image-2.5"
seo_title: "Nano Banana 3 Benchmarks, API Pricing & Limits (vs 2.1)"
description: "Nano Banana 3 benchmarks from DeepMind's Model Card and a 7,000-vote blind test, exact Gemini API pricing up to 8K, and v1beta layer/SVG/mask limits."
keywords: "nano banana 3, nano banana 3 benchmark, nano banana 3 api, nano banana 3 vs 2.1, nano banana 3 vs pro, gemini-nano-banana-3"
tags: [google-deepmind, gemini, image-generation, api-pricing, benchmarks]
categories: [ai-models]
permalink: /tutorials/nano-banana-3-benchmarks/
thumbnail: "/images/nano-banana-3-benchmarks/cover.jpg"
og_image: "/images/nano-banana-3-benchmarks/cover.jpg"
date: 2026-12-09
last_modified_at: 2026-12-09
author_name: "AgentsPulse Editorial Team"
cover_alt: "Google DeepMind Nano Banana 3 launch graphic showing zoomed textile patterns beside a full editorial photo of a woman standing in a field beneath hanging geometric rugs"
cover_width: 1300
cover_height: 731
zoomable_images: true
review_eyebrow: "Image model benchmarks & API"
research_scope: "Google DeepMind Nano Banana 3 Model Card (Dec 8, 2026) · Gemini API model doc, pricing page, and image generation guide for gemini-nano-banana-3 (Dec 8, 2026) · Google Launch Blog & Cloud Blog (Dec 8, 2026) · micjm 7,000-vote HN blind test vs Nano Banana 2.1 (Dec 8, 2026) · Hacker News developer thread #50810966"
scope_note: "Checked December 9, 2026. Official scores come from DeepMind's internal Model Card evaluations (SxS human Elo and single-sided AutoRater); per-image dollar figures come directly from Google's Gemini API pricing tables; single-turn generation quality draws on an independent 7,000-vote blind test by micjm."
dek: "Google DeepMind's Nano Banana 3 (gemini-nano-banana-3) keeps 1K–4K API prices flat with Nano Banana 2.1 ($0.0336 to $0.113) while adding 8K upscaling, 3–6 layer decomposition, native RGBA alpha transparency, hard binary masks, and editable layered SVG. DeepMind's own Model Card and a 7,000-vote blind test show why it dominates structured editing yet still trails GPT-Image-2.5 on Color Control and Nano Banana 2.1 on Stylization."
key_takeaways:
  - "In DeepMind's December 8, 2026 Model Card, Nano Banana 3 (Thinking) leads GPT-Image-2.5 Sunburst by 112 Elo on Layer Decomposition (1109 vs 997) and 99 Elo on Layered SVG (1093 vs 994), while trailing GPT-Image-2.5 by 113 Elo on Color Control (1033 vs 1146) and trailing Nano Banana 2.1 by 58 Elo on Stylization (1040 vs 1098)."
  - "Across roughly 7,000 votes in micjm's independent 60-prompt HN blind test on single-turn text-to-image, Nano Banana 3 held a 60% win rate over Nano Banana 2.1, lost with statistical significance on 11 prompts, and shared counting errors such as drawing 4 oranges when asked for 3."
  - "Gemini API Standard pricing for gemini-nano-banana-3 matches Nano Banana 2.1 up to 4K ($0.0336/1K, $0.0504/2K, $0.113/4K), adds 8K at $0.3402, runs 50% cheaper on Batch API, and sits 75% below Nano Banana Pro at 1K—with no free API tier and no 0.5K (512px) resolution."
  - "Production v1beta pipelines hit hard API rules: 8K direct upsampling rejects 1K inputs with 400 INVALID_ARGUMENT (requiring a 2K input or two-step 1K→2K→8K chain), layered SVG is single-turn only with no search tools, and Layer 0 redraws the entire canvas unless blended back through a dilated mask."
  - "Complex layer splits and 4K/8K high-thinking requests can run for several minutes (Google recommends client timeouts of 300s+), while one UI-tool developer measured ~15-second average latency on single-image generations versus ~39 seconds for gpt-image."
article_toc:
  - id: "nano-banana-3-benchmarks"
    label: "Official & Blind-Test Benchmarks"
  - id: "nano-banana-3-api-pricing"
    label: "API Pricing (1K to 8K)"
  - id: "nano-banana-3-vs-2-1-and-pro"
    label: "Nano Banana 3 vs 2.1 & Pro"
  - id: "nano-banana-3-api-limits"
    label: "v1beta API Limits & Gotchas"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/gemini-4-hydrogen-benchmarks/"
    title: "Gemini 4 Hydrogen Benchmarks"
    description: "Benchmarks and thinking-level pricing for the Gemini 4 model backing parts of Nano Banana 3."
  - url: "/tutorials/gemini-4-models/"
    title: "Gemini 4 Models Compared"
    description: "How Argon, Carbon, Neon, and Hydrogen split reasoning, speed, and API cost across Google's lineup."
  - url: "/tutorials/minimax-h3-image-vs-p-h3-image/"
    title: "MiniMax H3 Image vs P-H3-Image"
    description: "Comparing hosted API image generators against self-hosted open-weight alternatives."
---
Google DeepMind released **Nano Banana 3** (`gemini-nano-banana-3`) on December 8, 2026 at the exact same 1K–4K Gemini API price as Nano Banana 2.1—$0.0336 per 1K image, $0.0504 at 2K, and $0.113 at 4K—while adding 8K upsampling ($0.3402), 3-to-6-layer raster decomposition, native RGBA transparency, hard binary masks, and editable SVG output. Adapted from Gemini 3.6 Flash with extended capabilities supported by models such as [Gemini 4 Hydrogen](/tutorials/gemini-4-hydrogen-benchmarks/), it adds structured asset-editing primitives on top of Google's fast Flash image tier.

DeepMind's own Model Card and an independent 7,000-vote Hacker News blind test draw a sharp performance boundary. Nano Banana 3 wins decisively on layer decomposition, layered SVG, text rendering, and multi-turn consistency, yet trails GPT-Image-2.5 Sunburst by 113 Elo on Color Control and trails Nano Banana 2.1 by 58 Elo on Stylization. On single-turn text-to-image prompts, the blind test puts Nano Banana 3 at a 60% win rate over 2.1, while Google's `v1beta` API docs enforce strict rules—including 8K rejecting 1K inputs and single-turn-only SVG—that break naive migrations.

## Nano Banana 3 Benchmarks: DeepMind Model Card vs 7,000-Vote Blind Test {#nano-banana-3-benchmarks}

Nano Banana 3 leads DeepMind's December 2026 internal evaluations in 11 of 14 reported categories—especially Layer Decomposition (+112 Elo over GPT-Image-2.5 Sunburst), Layered SVG (+99 Elo), and Agentic Thinking (+0.151 AutoRater)—while trailing GPT-Image-2.5 on Color Control and Font Control and trailing Nano Banana 2.1 on Stylization. On plain single-turn text-to-image prompts, an independent 7,000-vote blind test gives Nano Banana 3 a 60% win rate against Nano Banana 2.1.

### DeepMind Model Card Text-to-Image and Editing Scores

DeepMind's December 8, 2026 Model Card evaluates `Nano Banana 3 (Thinking)` against `Nano Banana 2.1 (Thinking)` and `GPT-Image-2.5 Sunburst` using two internal protocols: side-by-side (SxS) human preference ratings reported as Elo, and a single-sided AutoRater scored from 0 to 1 for factuality, text rendering, transparency, precise editing, and agentic tasks. Both tables below reproduce the published Model Card numbers verbatim.

| Text-to-Image Benchmark | Metric | Nano Banana 3 (Thinking) | Nano Banana 2.1 (Thinking) | GPT-Image-2.5 Sunburst |
|---|---|---|---|---|
| Layered SVG | SxS Elo | **1093 ± 14** | — | 994 ± 18 |
| Visual Design | SxS Elo | **1015 ± 19.5** | 993 ± 13.0 | 1012 ± 13.0 |
| Color Control | SxS Elo | 1033 ± 20.5 | 879 ± 14.5 | **1146 ± 17.0** |
| Font Control | SxS Elo | 1034 ± 19.5 | 926 ± 15.0 | **1045 ± 14.0** |
| Transparency | AutoRater | **0.930** | 0.429 | 0.922 |
| World Knowledge | AutoRater | **0.776** | 0.600 | 0.738 |
| Text Rendering | AutoRater | **0.716** | 0.592 | 0.652 |
| Agentic Thinking | AutoRater | **0.601** | 0.201 | 0.450 |

| Editing Benchmark | Metric | Nano Banana 3 (Thinking) | Nano Banana 2.1 (Thinking) | GPT-Image-2.5 Sunburst |
|---|---|---|---|---|
| Layer Decomposition | SxS Elo | **1109 ± 24** | — | 997 ± 17 |
| Mask / Ink-Based Editing | SxS Elo | **1072 ± 16** | 972 ± 14 | 1065 ± 16 |
| Character Consistency | SxS Elo | **1053 ± 14** | 960 ± 20 | 1016 ± 9 |
| Product Consistency | SxS Elo | **1053 ± 15** | 979 ± 12 | 1003 ± 11 |
| Stylization | SxS Elo | 1040 ± 17.5 | **1098 ± 13.0** | 970 ± 11.5 |
| Precise Edit | AutoRater | **0.824** | 0.701 | 0.794 |

<figure>
<img src="/images/nano-banana-3-benchmarks/elo-benchmarks.png" alt="Horizontal grouped bar chart comparing DeepMind Model Card December 2026 SxS Elo scores for Nano Banana 3 Thinking, Nano Banana 2.1 Thinking, and GPT-Image-2.5 Sunburst across seven benchmarks, highlighting Nano Banana 3 leads in Layer Decomposition (1109) and Layered SVG (1093) and shaded rows where it trails Nano Banana 2.1 in Stylization (1040 vs 1098) and GPT-Image-2.5 in Color Control (1033 vs 1146)" width="1600" height="1014" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>DeepMind Model Card SxS human Elo scores (Dec 8, 2026). Shaded rows mark the two Elo categories where Nano Banana 3 trails a competitor in Google's own testing. Based on Google DeepMind Nano Banana 3 Model Card.</em></figcaption>
</figure>

Two details stand out once the numbers are side by side. First, the largest jumps over Nano Banana 2.1 sit in structural capabilities that 2.1 either lacked or scored poorly on: Transparency more than doubles (0.429 to 0.930), Agentic Thinking nearly triples (0.201 to 0.601), and Layer Decomposition and Layered SVG are new to the series. Second, despite Google's launch blog spotlighting exact hex-code and font prompting, GPT-Image-2.5 Sunburst still beats Nano Banana 3 by 113 Elo on Color Control (well outside both error bars) and sits within statistical noise ahead on Font Control (1045 ± 14.0 vs 1034 ± 19.5), while Nano Banana 2.1 stays 58 Elo ahead on Stylization.

### Nano Banana 3 vs 2.1 in the 7,000-Vote Blind Test

Because DeepMind's Model Card reflects internal evaluations rather than public leaderboards, the earliest large-sample independent check came from developer `micjm`, who built a blind side-by-side voting app on Hacker News comparing Nano Banana 3 against Nano Banana 2.1 across 60 single-turn prompts (30 animal-action prompts modeled on Simon Willison's pelican test and 30 random Midjourney archive prompts).

Across roughly 7,000 votes, Nano Banana 3 held a steady **60% win rate** overall (61% on the Midjourney subset). It won decisively—with confidence intervals entirely above 60%—on 26 prompts, led by complex photorealistic and multi-reference scenes such as a cuttlefish decorating a birthday cake (85.0%–94.2%) and layered film-style portraits (79%–94%). Yet Nano Banana 2.1 won with confidence intervals above 50% on 11 prompts, including a shoebill hula-hooping (2.1 win CI 77.2%–89.1%) and a macaque rolling a bowling ball (75.4%–87.5%), where Nano Banana 3 rolled the ball sideways. On "a cockatoo juggling three oranges," both generations drew nearly identical birds juggling four oranges.

Taken together with community tests on Hacker News—where one user saw Nano Banana 3 finally render a coherent multi-lane zipper-merge diagram after 2.x failed, while others still hit failures on sailing knots and occasional three-axle reverts on four-axle trucks—the pattern matches our earlier [AI pixel art benchmark](/tutorials/ai-pixel-art-benchmark/) findings: Nano Banana 3 sharpens photorealism, layout compliance, and structured editing, while classic spatial-counting slips remain.

## Nano Banana 3 API Pricing: Per-Image Cost From 1K to 8K {#nano-banana-3-api-pricing}

On Google's paid Gemini API, `gemini-nano-banana-3` costs **$0.0336 per 1K image**, **$0.0504 per 2K image**, **$0.113 per 4K image**, and **$0.3402 per 8K image** in Standard mode, with every tier cut in half on the Batch API ($0.0168 to $0.1701). There is no free API tier—free access with rate limits is restricted to the Gemini consumer app for users 18 and older—and input, thinking text, and Search grounding are billed on top of the image output tokens.

Google bills `gemini-nano-banana-3` by token: $1.50 per 1M input tokens (text, image, or video), $7.50 per 1M text and thinking output tokens, and $30.00 per 1M image output tokens on Standard (half across the board on Batch). Unlike per-second video APIs such as [HappyWan API pricing](/tutorials/happywan-api-pricing/), where resolution multiplies clip duration, Nano Banana 3 maps each resolution tier to a fixed image-output token budget regardless of aspect ratio:

| Model (Gemini API ID) | 0.5K | 1K (1,120 tok) | 2K (1,680 tok) | 4K (3,780 tok*) | 8K (11,340 tok) | Input / Text Out (per 1M) |
|---|---|---|---|---|---|---|
| **Nano Banana 3** (`gemini-nano-banana-3`, Std) | N/A | **$0.0336** | **$0.0504** | **$0.113** | **$0.3402** | $1.50 / $7.50 |
| **Nano Banana 3** (`gemini-nano-banana-3`, Batch) | N/A | **$0.0168** | **$0.0252** | **$0.0567** | **$0.1701** | $0.75 / $3.75 |
| Nano Banana 2.1 (`gemini-nano-banana-2.1`, Std) | N/A | $0.0336 | $0.0504 | $0.113 | N/A | $1.50 / $7.50 |
| Nano Banana 2 (`gemini-3.1-flash-image`, Std) | $0.045 | $0.067 | $0.101 | $0.151 | N/A | $0.50 / $3.00 |
| Nano Banana 2 Lite (`gemini-3.1-flash-lite-image`, Std) | — | $0.0336 | — | — | — | $0.25 / $1.50 |
| Nano Banana Pro (`gemini-3-pro-image`, Std) | N/A | $0.134 | $0.134 | $0.240 | N/A | $2.00 / $12.00 |

*\*Token counts differ on two older models: Nano Banana 2 bills 2,520 tokens at 4K ($60/1M image tokens) and Nano Banana Pro bills 1,120 tokens for 1K/2K and 2,000 tokens for 4K ($120/1M image tokens). Source: Google Gemini API pricing page, checked December 9, 2026.*

Three billing details matter once a pipeline scales past single test prompts:

- **Layered SVG has no surcharge tier:** Calling `task: "svg_layering"` bills the returned XML markup at the normal text-output rate ($7.50/1M Standard, $3.75/1M Batch) and the accompanying flattened PNG preview at the normal image-output rate ($30/1M Standard).
- **Direct upsampling bills both input and decoded output:** Each input image sent to `task: "upscale"` consumes 1,120 input tokens ($0.00168 at $1.50/1M), while output is billed at the actual decoded tier—so upscaling a 512×512 image with `"4K"` outputs 2048×2048 and bills at the 2K rate ($0.0504), not 4K.
- **Search grounding bills per query triggered:** Gemini 3 and newer models share 5,000 free Search grounding requests per month; beyond that, Google charges $14 per 1,000 searches with a 1,500-request daily cap, and one user prompt can trigger multiple underlying search queries.

<p><strong>Managing multi-model API keys.</strong> Because Nano Banana 3 pairs a Gemini 3.6 Flash image backbone with companion Gemini 4 models—and many production pipelines still route color-critical or copywriting steps to separate LLM and image providers—teams running Gemini alongside Claude or OpenAI models under one billing account can use a shared API gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=nano-banana-3-benchmarks" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> as an option.</p>

## Nano Banana 3 vs 2.1 and Nano Banana Pro: Which Model to Pick {#nano-banana-3-vs-2-1-and-pro}

For editing, transparency, layers, SVG, 8K output, or text rendering, Nano Banana 3 is a drop-in upgrade over Nano Banana 2.1 at the exact same 1K–4K price: output token capacity doubles from 32,768 to 65,536, and Nano Banana 3 leads 2.1 by 74 to 100 Elo on consistency and mask editing. Nano Banana 2.1 remains the better choice only for heavy stylization jobs (where 2.1 still leads by 58 Elo) or workflows that pass PDF inputs directly, while Nano Banana Pro makes sense only if legacy prompts depend specifically on `gemini-3-pro-image`.

| Selection Factor | Nano Banana 3 (`gemini-nano-banana-3`) | Nano Banana 2.1 (`gemini-nano-banana-2.1`) | Nano Banana Pro (`gemini-3-pro-image`) |
|---|---|---|---|
| Base architecture | Adapted from Gemini 3.6 Flash (+ Gemini 4 extended tasks) | Updated Gemini 3.1 Flash Image line | Gemini 3 Pro Image |
| Supported inputs (API doc) | Text, Image, Video | Text, Image, Video, PDF | Text, Image |
| Input / Output token limits | 131,072 / 65,536 | 131,072 / 32,768 | 65,536 / 32,768 |
| Output resolutions | 1K, 2K, 4K, 8K | 1K, 2K, 4K | 1K, 2K, 4K |
| 1K / 4K Standard API price | $0.0336 / $0.113 | $0.0336 / $0.113 | $0.134 / $0.240 |
| Layers, alpha RGBA, SVG, hard masks | Supported (`v1beta`) | Not supported | Not supported |
| Strongest benchmark niches | Layer split, SVG, consistency, text, precise edits | Stylization (1098 vs 1040 Elo) | Legacy high-cost reasoning tier |

Three practical trade-offs sit outside Google's pricing sheet:

- **Cost vs Nano Banana Pro:** At 1K Standard pricing, `gemini-nano-banana-3` ($0.0336) costs 75% less than `gemini-3-pro-image` ($0.134) and 53% less at 4K ($0.113 vs $0.240), while adding native alpha, layer decomposition, and 8K upscaling that Pro does not offer.
- **Latency vs GPT-Image and open-weight models:** Early developer measurements vary sharply by workload. On Hacker News, Linen UI-tool builder `jjcm` reported roughly 15-second average latency for single-image UI mockups on Nano Banana 3 versus a 39-second monthly average for `gpt-image`, with cleaner flat fills. Partner testimonials on DeepMind's launch page claim "true 8K images in about a minute" (ComfyUI) and 30% faster 4K renders (Pixelcut)—both partner-reported figures rather than SLAs. Teams that need fixed local latency or zero per-image API spend still need to weigh hosted endpoints against self-hosted options covered in [MiniMax H3 Image vs P-H3-Image](/tutorials/minimax-h3-image-vs-p-h3-image/).
- **Where you can run it without paying API bills:** Nano Banana 3 is rolling out to the Gemini app (free tier with usage limits, 18+), Google Search, Gemini Notebook, Google Pics, Google Workspace, Google Flow (where layered SVG is also exposed alongside the API—see our [Google Flow workflow and credit costs](/tutorials/flex-aura-ai-video/) breakdown), and [Antigravity Gemini quota](/tutorials/antigravity-gemini-quota/) plans. Across Google's broader [Gemini 4 model lineup](/tutorials/gemini-4-models/), Nano Banana 3 remains a Gemini 3-series image specialist backed selectively by Gemini 4 Hydrogen for extended capabilities.

## Nano Banana 3 API Limits: Layers, SVG, 8K Upscaling, and Hard Masks {#nano-banana-3-api-limits}

Every headline Nano Banana 3 editing capability runs exclusively on `gemini-nano-banana-3` under `v1beta` (via the Interactions API or `generateContent`), and each one enforces strict parameter rules that return `400 INVALID_ARGUMENT` or silently degrade output if misconfigured. Across all modes, Google's docs explicitly warn that `max_output_tokens` is unsupported (setting it causes incomplete or failed requests), `temperature` and `top_p` are deprecated for image diffusion in favor of `thinking_level` (`minimal`, `medium`, `high`), and complex multi-layer or 4K/8K `high`-thinking requests require client timeouts of **300 seconds or higher**.

### Layer Decomposition and Layer 0 Drift

Layer decomposition splits an input image into **3 to 6 full-canvas raster PNG layers** in one request: Layer 0 is the inpainted opaque background, and Layers 1 through N are transparent RGBA foreground elements positioned at their original canvas coordinates.

<figure>
<img src="/images/nano-banana-3-benchmarks/layer-decomposition.png" alt="Google Gemini API example showing a Kyoto travel poster split by gemini-nano-banana-3 into four full-canvas PNG layers: Layer 0 inpainted RGB background, Layer 1 transparent RGBA torii gate midground, Layer 2 transparent RGBA cat foreground, and Layer 3 transparent RGBA title and border" width="1568" height="501" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Single-request four-layer decomposition on gemini-nano-banana-3 (v1beta). Layer 0 returns an inpainted RGB background while Layers 1–3 return canvas-aligned transparent RGBA PNGs. Figure: Google AI for Developers.</em></figcaption>
</figure>

Three traps in the official guide catch first-time integrations:

1. **Do not set `response_format.background: "transparent"` on layer splits.** Doing so forces transparency onto every returned image, including Layer 0. Keep `background` unset or `"auto"` and set `mime_type: "image/png"` so Layer 0 returns as lossless PNG instead of JPEG.
2. **Layer 0 regenerates the full canvas.** Even untouched background regions outside removed objects can subtly shift. When untouched pixels must remain byte-exact, Google recommends keeping the original image and compositing Layer 0 only inside a dilated mask of the foreground layers.
3. **Output layers are raster PNGs, not editable vector text.** If a design pipeline needs live editable copy between layers, prompt the model to omit text during raster layer splitting or switch to `svg_layering`.

### Native Alpha Transparency and Hard Binary Masks

Passing `response_format.background: "transparent"` (or `imageConfig.background` in `generateContent`) outputs true four-channel RGBA PNGs and preserves alpha channels during material or lighting edits on existing transparent PNGs. Combining `"background": "transparent"` with `"mime_type": "image/jpeg"` triggers `400 INVALID_ARGUMENT`, and opaque outputs default to `image/jpeg` unless `"image/png"` is requested explicitly.

For strict region locks, hard mask-based editing takes a base image tagged `reference_type: "base_image"` and a matching-dimension binary PNG tagged `reference_type: "mask"`, constraining edits to white pixels while keeping black pixels intact.

<figure>
<img src="/images/nano-banana-3-benchmarks/hard-mask-editing.png" alt="Google Gemini API hard mask-based editing example showing a cracked blue coffee mug inside a cardboard box on the left, a white square binary PNG mask in the center, and a replaced matte terracotta mug on the right with the box and packing paper preserved" width="1224" height="298" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Hard binary mask editing via ImageMetadata (reference_type: base_image and mask) keeps unmasked black regions intact while replacing the masked region. Figure: Google AI for Developers.</em></figcaption>
</figure>

### Direct 8K Upsampling, Layered SVG, and Area-Based Aspect Ratios

Direct upsampling (`task: "upscale"` in Interactions API or `task: "UPSCALE"` in `generateContent`) scales 1 to 14 images to 2K, 4K, or 8K, but enforces hard validation gates:

- **8K requires at least a 2K input.** Inputs must exceed 2,048 patches of 32×32 px (roughly 2048×2048 / 4 MP) or have a long side of at least 4,096 px. Sending a 1K image directly to `"8K"` returns `400 INVALID_ARGUMENT`; Google instructs developers to chain two calls (`1K → 2K → 8K`).
- **No text prompts, no `aspect_ratio`, no tools.** Passing any text string or `aspect_ratio` field with `task: "upscale"` returns `400 INVALID_ARGUMENT`. Search grounding is unsupported and `thinking_level` is ignored.
- **Layered SVG (`task: "svg_layering"`) is single-turn only.** Multi-turn chaining (`previous_interaction_id`) and tools (Search, Image Search, code execution) are disabled when requesting `image/svg+xml` output.
- **Area-based pixel dimensions on extreme ratios:** All 14 aspect ratios (including `1:4`, `4:1`, `1:8`, `8:1`) hold total pixels roughly constant per tier (~16 MP at 4K, ~67 MP at 8K). A `1:8` banner at 4K outputs **1408×11264 px** and at 8K outputs **2816×22528 px**, which breaks apps that assume "4K" caps the long edge at 4,096 px.

### Promptable Dense Visual Perception and Model Card Limits

Beyond consumer editing, `gemini-nano-banana-3` adds promptable dense visual perception on `v1beta`: lossless PNG outputs for dense instance segmentation, camera-space 3D surface normals, and steerable monocular metric depth (where natural-language prompts decide whether depth passes through glass or stops at the first surface).

<figure>
<img src="/images/nano-banana-3-benchmarks/metric-depth.png" alt="Google Gemini API promptable dense visual perception example showing a hotel sliding glass window photo on the left, a through-glass metric depth map showing the outdoor balcony and river in the center, and a first-surface metric depth map stopping at the glass pane on the right" width="1560" height="371" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Promptable monocular metric depth on gemini-nano-banana-3: natural-language prompts steer depth estimation through glass (center) or onto the glass plane itself (right). Figure: Google AI for Developers.</em></figcaption>
</figure>

Finally, Google's Model Card and API limitations list constraints that remain unsolved in this release: small text is still frequently blurry at 1K (use 2K+ for dense typography), long paragraphs remain weak, multi-reference workflows cap at 14 reference images (with resemblance targets of up to 4 characters and 10 objects), Search grounding cannot pull real-world images of people, knowledge cuts off at March 2026 (January 2025 in some domains), and every generated or edited asset embeds an invisible SynthID watermark plus C2PA Content Credentials. Unsupported API features include context caching, function calling, structured outputs, Live API, and `0.5K` (512 px) output.

For teams deciding today: migrate existing Nano Banana 2.1 and Nano Banana Pro API pipelines to `gemini-nano-banana-3` if your workload uses edits, transparency, layers, SVG, or 8K—just raise HTTP timeouts past 300 seconds, drop `max_output_tokens`, and validate 2K input sizing before calling 8K upscale. Keep Nano Banana 2.1 on stylized illustration routes and keep GPT-Image-2.5 in your routing table wherever strict palette accuracy matters more than layered export.

## References {#references}

1. Google DeepMind, *Nano Banana 3 — Model Card* (Published December 8, 2026): [https://deepmind.google/models/model-cards/nano-banana-3/](https://deepmind.google/models/model-cards/nano-banana-3/)
2. Google AI for Developers, *Gemini Nano Banana 3 Model Documentation & Image Generation Guide* (Updated December 2026): [https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-3](https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-3) and [https://ai.google.dev/gemini-api/docs/image-generation](https://ai.google.dev/gemini-api/docs/image-generation)
3. Google AI for Developers, *Gemini API Pricing* (Checked December 9, 2026): [https://ai.google.dev/gemini-api/docs/pricing](https://ai.google.dev/gemini-api/docs/pricing)
4. Bea Alessio & Nicole Segaran (Google DeepMind), *Nano Banana 3 brings precise creative control to your images* (December 8, 2026): [https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)
5. micjm, *Nano Banana v3 vs v2.1 (7,000-vote HN blind test)* (December 8, 2026): [https://micjm.com/blog/nano-banana-v3-vs-v2-1/](https://micjm.com/blog/nano-banana-v3-vs-v2-1/) and [Hacker News thread #50810966](https://news.ycombinator.com/item?id=50810966)

