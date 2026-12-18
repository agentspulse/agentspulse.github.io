---
layout: article-sky
article_variant: research-review
lang: en
title: "Muse Video 2 Benchmark: Arena #1 Scores, $0.16/s Edit Math, and 720p Limits"
seo_title: "Muse Video 2 Benchmark: Arena Scores, Pricing & 720p Limits"
description: "Muse Video 2 benchmark audit across Artificial Analysis and Arena.ai: #1 T2V Elo (1,260), I2V tie, $0.08/s input+output double billing, and 720p/ZDR limits."
keywords: "muse video 2 benchmark, muse video 2 pricing, muse video 2 ranking, muse video 2 vs kling 4.5, muse video 2 higgsfield"
tags: [meta, muse-video-2, ai-video, benchmarks, api-pricing]
categories: [ai-models]
permalink: /tutorials/muse-video-2-benchmark/
thumbnail: "/images/muse-video-2-benchmark/cover.jpg"
og_image: "/images/muse-video-2-benchmark/cover.jpg"
date: 2026-12-18
last_modified_at: 2026-12-18
author_name: "AgentsPulse Editorial Team"
cover_alt: "Meta Model API official launch banner for Muse Image 2 and Muse Video 2 showing a snow-scene frame and a natural-language lighting edit prompt"
cover_width: 1000
cover_height: 700
zoomable_images: true
review_eyebrow: "Benchmark, pricing & API audit"
research_scope: "Meta Model API official docs (dev.meta.ai/docs/muse-video, pricing-rate-limits, muse-code/video-generation, api-reference/videos/create-video) · Meta Video Generation Prompting Skill (muse-video-2-guide.md) · Meta AI Research launch post (Dec 16, 2026) · Artificial Analysis AA-Video-T2V v2.1, AA-Video-I2V v2.1, and AA-Video-Editing v1.2 leaderboards (verified Dec 18, 2026) · Arena.ai Text-to-Video, Image-to-Video, and Video Edit leaderboards (updated Dec 16, 2026) · Partner pricing listings (Higgsfield, OpenRouter, Vercel AI Gateway)"
scope_note: "We did not run paid API generation jobs ourselves. Quantitative benchmark figures come directly from Artificial Analysis's live Video Arena leaderboards (checked December 18, 2026) and Arena.ai's December 16, 2026 leaderboard snapshots. All pricing rules, endpoint parameters, 720p resolution limits, 24 fps input validation rules, and Zero Data Retention exclusions come verbatim from Meta's live developer documentation on dev.meta.ai."
dek: "Meta's Muse Video 2 debuts at #1 on Arena.ai across all three video boards and leads Artificial Analysis Text-to-Video by 51 Elo at $0.08/s, yet Image-to-Video lands in a three-way tie with HappyWan and PixVerse V7, video edits and extensions bill $0.08/s on both input and output ($0.16/s effective), resolution caps at 720p, and Zero Data Retention is explicitly excluded."
key_takeaways:
  - "On Artificial Analysis AA-Video-T2V v2.1 (With Audio), Muse Video 2 (720p) ranks #1 at 1,260 ±13 Elo (6,090 blind votes) at $4.80/min—51 Elo ahead of #2 PixVerse V7 (1,209 at $8.45/min) and 109 Elo ahead of Dreamina Seedance 2.5 (1,151 at $34.12/min)."
  - "On Artificial Analysis AA-Video-I2V v2.1, Muse Video 2 lands in a statistical three-way tie for first (1,185 ±13 Elo vs HappyWan 1,186 and PixVerse V7 1,186), whereas Arena.ai (Dec 16) ranks it #1 solo across Text-to-Video (1,595), Image-to-Video (1,580), and Video Edit (1,451)."
  - "Meta Model API bills $0.08/s for generated video AND $0.08/s for input video (reference_videos or previous_video): a 15-second edit or continuation costs $2.40 ($0.16/s effective, $9.60/min), double the headline text-to-video rate."
  - "Output resolution caps at 720p across six aspect ratios (1280×720 up to 1680×720, H.264 24 fps + AAC audio), input footage fails validation unless pre-converted to exact 720p geometry and 24 fps with rotation metadata stripped, and OpenAI SDK videos.create is rejected because POST /v1/videos requires JSON rather than multipart/form-data."
  - "Unlike Muse Spark, Muse Wonder, and Muse Ember, muse-video-2.0 is explicitly excluded from Meta's Zero Data Retention (ZDR) program; ZDR-enabled teams cannot run Muse Video 2 in Muse Code, and finished MP4s are stored for 30 days."
article_toc:
  - id: "muse-video-2-benchmark-scores"
    label: "Benchmark Scoreboard"
  - id: "muse-video-2-pricing"
    label: "Pricing & Double-Billing Math"
  - id: "muse-video-2-vs-kling-4-5"
    label: "vs Kling 4.5, PixVerse & Seedance"
  - id: "muse-video-2-api-limits"
    label: "API, 720p & ZDR Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/kling-4-5-preview-pricing/"
    title: "Kling 4.5 Preview Pricing: Free Tier Limits, Draft Mode Math, and vs Kling 4.0"
    description: "Per-second API math ($0.246/s at 1080p, 45s cap) and Draft Mode break-even analysis for a direct video rival."
  - url: "/tutorials/seedance-2-5-api/"
    title: "Seedance 2.5 API: Price per Clip, Flash vs 2.5, Benchmarks and Setup"
    description: "How ByteDance's Dreamina Seedance 2.5 ($34.12/min on AA) compares on cost and output quality."
  - url: "/tutorials/magi-2-ai/"
    title: "MAGI-2 AI: 480B Architecture, Seedance 2.5 Benchmarks and Open Weights"
    description: "Open-weight video alternative matching Muse Video 2's $4.80/min API price tier."
---

Every independent **Muse Video 2 benchmark** published since Meta released `muse-video-2.0` on December 16, 2026 shows a rare lead on text-to-video quality per dollar alongside four hard production constraints documented in Meta's developer portal. On Artificial Analysis's live **AA-Video-T2V v2.1 (With Audio)** board, Muse Video 2 (720p) takes first place at **1,260 ±13 Elo** (`$4.80/min`, `6,090` blind votes)—**51 Elo points** ahead of second-place PixVerse V7 (`1,209` at `$8.45/min`) and **109 points** above [Dreamina Seedance 2.5](/tutorials/seedance-2-5-api/) (`1,151` at `$34.12/min`). On **Arena.ai**, it swept #1 across Text-to-Video (`1,595`), Image-to-Video (`1,580`), and Video Edit (`1,451`) on launch day.

Reading Meta's live `dev.meta.ai` API docs, pricing tables, and 548-line prompting skill alongside both blind arenas surfaces four operational realities that headline launch summaries gloss over. First, Artificial Analysis's **Image-to-Video** board places Muse Video 2 in a statistical three-way tie (`1,185` vs HappyWan `1,186` and PixVerse V7 `1,186`). Second, Meta's `$0.08/s` list price applies to **both input video and output video**, doubling the cost of 1:1 video edits and extensions to `$0.16/s` (`$9.60/min`). Third, output resolution is locked to **720p at 24 fps**, with strict preprocessing rules on input footage and an HTTP JSON endpoint that rejects OpenAI's multipart `videos.create` SDK. Fourth, Meta explicitly excludes Muse Video 2 from **Zero Data Retention (ZDR)**—blocking ZDR-enabled enterprise teams from using it inside Muse Code.

## Muse Video 2 benchmark scores: Artificial Analysis vs Arena.ai {#muse-video-2-benchmark-scores}

Across the two major blind human-preference benchmarks checked on December 18, 2026, **Muse Video 2 benchmark** results rank it #1 solo on **Text-to-Video** (`1,260` on Artificial Analysis; `1,595` on Arena.ai), #1 on **Video Editing** (`1,255` on Artificial Analysis, tied range 1–2 with HappyWan; `1,451` on Arena.ai), and statistically tied for #1 on Artificial Analysis **Image-to-Video** (`1,185`, rank spread 1–3) despite ranking #1 solo on Arena.ai I2V (`1,580`).

| Model | AA T2V v2.1 (With Audio) | AA I2V v2.1 (With Audio) | AA Video Editing v1.2 | Arena T2V (Dec 16) | Arena Edit (Dec 16) | AA T2V API Price |
|---|---|---|---|---|---|---|
| **Muse Video 2 (720p)** | **1,260 ±13 (#1)** | 1,185 ±13 (tie #1–3) | **1,255 ±11 (tie #1–2)** | **1,595 (#1)** | **1,451 (#1)** | **`$4.80/min`** (`$9.60` edit) |
| **PixVerse V7** | 1,209 ±13 (#2) | **1,186 ±13 (tie #1–3)** | — | — | — | `$8.45/min` |
| **HappyWan** | 1,197 ±14 (#3) | **1,186 ±16 (tie #1–3)** | 1,245 ±14 (tie #1–2) | — | — | `$12.00/min` (`$24.00` edit) |
| **Wan 3.0** | 1,169 ±11 (#6) | 1,107 ±12 (#20) | 1,217 ±9 (#3) | 1,476 (#9) | 1,424 (#2) | `$12.00/min` |
| **MiniMax H3 (768p)** | 1,161 ±11 (#7) | 1,133 ±12 (#11) | 1,152 ±9 (#10) | 1,455 (#13) | 1,390 (#5) | `$4.80/min` |
| **Dreamina Seedance 2.5** | 1,151 ±11 (#9) | 1,158 ±12 (#4) | 1,168 ±9 (#7) | 1,486 (#7) | 1,413 (#3) | `$34.12/min` (`$40.82` edit) |
| **[MAGI-2](/tutorials/magi-2-ai/)** | 1,149 ±12 (#11) | 1,156 ±12 (#5) | — | — | — | `$4.80/min` |
| **Gemini Omni Flash 1.2** | 1,148 ±11 (#13) | 1,083 ±12 (#23) | 1,178 ±10 (#5) | 1,539 (#2) | 1,391 (#4) | `$6.26/min` |
| **Kling 4.0** | 1,143 ±13 (#15) | 1,137 ±14 (#10) | — | 1,507 (#5) | — | `$12.60/min` |

*Sources: Artificial Analysis live Video Arena boards verified December 18, 2026 (`6,090`–`6,429` samples per board for Muse Video 2); Arena.ai Text-to-Video (`52` models, `1,285` Muse Video 2 votes) and Video Edit (`13` models, `842` votes) snapshots updated December 16, 2026. Artificial Analysis API prices reflect creator API cost per minute at benchmarked settings (1080p where offered; Muse Video 2 benchmarked at 720p).*

<img src="/images/muse-video-2-benchmark/aa-elo-vs-cost.png" alt="Horizontal bar chart comparing Artificial Analysis AA-Video-T2V v2.1 Elo scores and creator API cost per minute across eight video models, with Muse Video 2 (720p) leading at 1,260 Elo and $4.80 per minute" width="1000" height="540" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Artificial Analysis AA-Video-T2V v2.1 (With Audio) blind Elo scores paired with creator API cost per generated minute. Muse Video 2 holds a 51-point lead over PixVerse V7 while matching the `$4.80/min` floor of MAGI-2 and MiniMax H3. Based on Artificial Analysis leaderboard data checked December 18, 2026.*

### Why Artificial Analysis I2V disagrees with Arena.ai

Two methodological differences explain why **Muse Video 2 ranking** looks like a clean sweep on Arena.ai yet tightens into a three-way tie on Artificial Analysis Image-to-Video:

1. **December 2026 rivals were absent from Arena.ai's launch-day snapshot.** Arena.ai's December 16 Text-to-Video and Image-to-Video boards pit Muse Video 2 against Google's Gemini Omni 1.2 Flash (`1,539` T2V), Kling 4.0 (`1,507`), Grok Imagine Video 1.5 (`1,488`), and Seedance 2.5 (`1,486`), while neither **PixVerse V7** nor **HappyWan** appeared on those December 16 tables. Artificial Analysis added PixVerse V7, HappyWan, and Muse Video 2 in the same December window—and both PixVerse V7 (`1,186 ±13`) and HappyWan (`1,186 ±16`) match Muse Video 2 (`1,185 ±13`) within a single Elo point on Image-to-Video.
2. **Resolution ceilings diverge across benchmarked settings.** Artificial Analysis's pricing footnote specifies that models are benchmarked at 1080p where offered, while Muse Video 2 runs at its maximum **720p**. Winning Text-to-Video by 51 Elo and tying Image-to-Video at 720p indicates strong motion, character performance, and synchronized audio fidelity—Higgsfield also reported that Muse Video 2 led Higgsfield Arena's text-to-video board during blind testing under the codename **Black Swan**—yet teams delivering native 1080p or 4K masters still need an external upscaler or a 1080p-native model.

## Muse Video 2 pricing: $0.08/s output vs $0.16/s edit and extension math {#muse-video-2-pricing}

**Muse Video 2 pricing** on the official Meta Model API is **`$0.08` per second of generated video** (`$4.80/min`) **plus `$0.08` per second of input video**, meaning text-to-video and image-to-video clips cost `$0.80` for 10 seconds or `$2.40` for 30 seconds, while 1:1 video edits and full-clip continuations effectively double to **`$0.16/s`** (`$9.60/min`).

Meta's `dev.meta.ai/docs/pricing-rate-limits` table states the billing rule explicitly: synchronized audio and up to 20 reference images are included at no extra charge, whereas every second of video passed via `reference_videos` (editing or motion transfer) or `previous_video` (continuation) is metered at `$0.08/s` alongside the output `duration`. That explains why Artificial Analysis lists Muse Video 2 at `$4.80/min` on Text-to-Video and Image-to-Video, yet **`$9.60/min`** on AA-Video-Editing v1.2.

| Workflow on Meta Model API (`muse-video-2.0`) | Input video billed | Output video billed | Total API cost | Effective cost per output second |
|---|---|---|---|---|
| **10s Text-to-Video or Image-to-Video** (up to 20 images + 5 audios) | 0s (`$0.00`) | 10s (`$0.80`) | **`$0.80`** | `$0.080/s` |
| **30s Single-Take Text/Image-to-Video** (max single call) | 0s (`$0.00`) | 30s (`$2.40`) | **`$2.40`** | `$0.080/s` |
| **10s Video Edit** (`reference_videos`: 10s in, 10s out) | 10s (`$0.80`) | 10s (`$0.80`) | **`$1.60`** | `$0.160/s` |
| **30s Video Edit** (`reference_videos`: 30s in, 30s out) | 30s (`$2.40`) | 30s (`$2.40`) | **`$4.80`** | `$0.160/s` |
| **45s Chained Film — Full-Context Extensions** (20s → +10s w/ 20s in → +15s w/ 30s in) | 50s (`$4.00`) | 45s (`$3.60`) | **`$7.60`** | `$0.169/s` |
| **45s Chained Film — 5s Tail Extensions** (20s → +10s w/ 5s in → +15s w/ 5s in) | 10s (`$0.80`) | 45s (`$3.60`) | **`$4.40`** | `$0.098/s` |

Two practical budget levers fall out of that table. First, pairing Muse Image 2 (`$0.01` per generated image) to lock character sheets and opening keyframes before calling Muse Video 2 costs pennies (`$0.04` for four assets) and avoids burning `$0.80`–`$2.40` per rejected video take—the same front-loaded visual-iteration logic developers already apply with [Nano Banana 3 keyframe pipelines](/tutorials/nano-banana-3-benchmarks/). Second, for multi-clip stories over 30 seconds, sending the entire preceding clip (`previous_video`) preserves audio and scene continuity at `$7.60` per 45 seconds, whereas trimming `previous_video` to the last 5 seconds (a pattern shown in Meta's own bridal-shop demo) drops the same 45-second sequence to `$4.40` (`$0.098/s`).

<p><strong>Orchestrating coding agents across models.</strong> Meta's developer cookbook pairs Muse Video 2 with coding agents that draft prompts, inspect extracted frames, and stitch multi-shot MP4s via ffmpeg—joining workflows where developers combine Meta's video endpoint with external reasoning models such as Claude, GPT, Gemini, and DeepSeek. Teams running those multi-vendor reasoning agents alongside Meta's media API can consolidate their text-model API keys under a shared gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=muse-video-2-benchmark" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> as an option.</p>

### Meta Model API vs Muse Code, Higgsfield, OpenRouter, and Vercel AI Gateway

Where you call `muse-video-2.0` changes both billing mechanics and privacy defaults:

- **Meta Model API (`api.meta.ai/v1/videos`):** Pay-as-you-go at `$0.08/s` input and output with no monthly minimum. Runs exclusively in **Standard mode**—Meta explicitly states Standard-mode API content is not used to train future Meta models (and removed Contributor-mode LLM variants from Model API on December 16, 2026). This mirrors the Standard-mode pay-as-you-go setup documented in [our Muse Ember 1.1 breakdown](/tutorials/muse-ember-1-1/).
- **Muse Code 1.5.0+:** Built-in terminal video creation (`muse --version`) using either a pay-as-you-go API key or monthly subscriptions (**Everyday `$5`**, **High `$15`**, **Power `$50`**, **Maximum `$200`**). Subscription plans **default to Contributor mode**, which grants Meta permission to train on your prompts, code, files, and outputs unless you explicitly switch it off in settings.
- **OpenRouter & Vercel AI Gateway:** Both list `meta/muse-video-2.0` at Meta's `$0.08/s` base rate. Vercel AI Gateway gives non-paying users `$5` in free credits every 30 days—enough for roughly 62 seconds of text-to-video testing without attaching a credit card.
- **Higgsfield, fal, Runway, Ideogram, and Consumer Muse App:** **Muse Video 2 on Higgsfield** launched December 16 with promotional credit pricing through December 22, 2026 plus Higgsfield MCP server integration for Claude Code; teams estimating dollar equivalents on Higgsfield's subscription credit tiers should factor in monthly credit reset rules detailed in [our Higgsfield cost audit](/tutorials/higgsfield-gpu-harness/). Meta also named fal and Runway (including Runway Dev API) as live launch partners, Ideogram added Muse Video 2 on December 17, Adobe Firefly announced upcoming integration, and consumer access is rolling out in the standalone [Meta Muse app](/tutorials/meta-muse-ai-agent/) alongside Meta AI on Instagram, WhatsApp, and Messenger.

## Muse Video 2 vs Kling 4.5, PixVerse V7, and Seedance 2.5 {#muse-video-2-vs-kling-4-5}

In **Muse Video 2 vs Kling 4.5**, PixVerse V7, HappyWan, and Seedance 2.5, Meta's model undercuts all four rivals on Text-to-Video API cost (`$4.80/min` vs `$8.45`–`$34.12/min`) and leads AA Text-to-Video by 51+ Elo, in exchange for a hard 720p ceiling and a 30-second single-clip cap.

| Dimension | Muse Video 2 (`muse-video-2.0`) | [Kling 4.5 Preview](/tutorials/kling-4-5-preview-pricing/) | PixVerse V7 | HappyWan | [Dreamina Seedance 2.5](/tutorials/seedance-2-5-api/) |
|---|---|---|---|---|---|
| **AA T2V v2.1 Elo** | **1,260 ±13 (#1)** | Not yet on AA board (Kling 4.0: 1,143) | 1,209 ±13 (#2) | 1,197 ±14 (#3) | 1,151 ±11 (#9) |
| **AA I2V v2.1 Elo** | 1,185 ±13 (tie #1–3) | Not yet on AA board (Kling 4.0: 1,137) | **1,186 ±13 (tie #1–3)** | **1,186 ±16 (tie #1–3)** | 1,158 ±12 (#4) |
| **AA Video Editing v1.2** | **1,255 ±11 (tie #1–2)** | Dropped video editing in 4.5 Preview | — | 1,245 ±14 (tie #1–2) | 1,168 ±9 (#7) |
| **Native Max Resolution** | **720p only** (`1280×720`, `1680×720` in 21:9) | **1080p** (+ 480p Draft Mode) | Up to 1080p | Up to 1080p | Up to 1080p / 4K tiers |
| **Max Single-Pass Clip** | 30 seconds (4–30s; ~10s sweet spot) | **45 seconds** | Up to 60 seconds | — | 30 seconds |
| **Multimodal References** | **20 images + 5 videos + 5 audios** + `previous_video` | Dropped Omni Reference & editing in 4.5 Preview | Multi-reference | Multi-reference | Multi-reference |
| **T2V / I2V API Cost** | **`$4.80/min`** (`$0.08/s`) | `$14.76/min` (`$0.246/s` 1080p reg; `$3.96/min` 480p draft) | `$8.45/min` | `$12.00/min` | `$34.12/min` |
| **Editing API Cost** | **`$9.60/min`** (`$0.16/s` for 1:1 edit) | N/A (Kling 4.0 only) | — | `$24.00/min` | `$40.82/min` |

Three clear selection boundaries emerge from the table:

- **Pick Muse Video 2 over Kling 4.5 Preview** when you need text-to-video, reference-driven character consistency (20 images + 5 videos + 5 audio clips), video editing, or lower API spend: a 30-second Muse Video 2 clip costs `$2.40`, whereas Kling 4.5 Preview bills `$7.38` for 30 seconds (`$11.07` for 45 seconds) at regular 1080p API Balance rates and currently removes Omni Reference and video editing compared with Kling 4.0.
- **Pick Kling 4.5 Preview over Muse Video 2** when your delivery spec requires **native 1080p** without post-upscaling, a single continuous **45-second** take, or a low-cost 480p Draft Mode (`$0.066/s`) for multi-take iteration before rendering 1080p.
- **Pick PixVerse V7 or HappyWan** only when Image-to-Video requires native 1080p output and justifies paying `1.76×` to `2.5×` more per minute (`$8.45`–`$12.00/min` vs `$4.80/min`) for statistically identical AA I2V Elo scores (`1,186` vs `1,185`). Against Seedance 2.5 (`$34.12/min` T2V, `$40.82/min` Edit), Muse Video 2 leads by `+109` Elo on AA T2V and `+87` Elo on AA Editing at one-seventh to one-fourth the API price.

## Muse Video 2 API limits: 720p cap, 24 fps input rules, and ZDR exclusion {#muse-video-2-api-limits}

Production integrations against `POST https://api.meta.ai/v1/videos` hit five hard contract constraints documented on `dev.meta.ai`: output caps at **720p / 24 fps**, input videos fail validation unless preprocessed to exact geometry and zero rotation metadata, OpenAI SDK `videos.create` fails on multipart encoding, finished MP4s expire after **30 days**, and **Zero Data Retention (ZDR)** is explicitly excluded.

| API constraint | Exact documented rule (`dev.meta.ai/docs/muse-video`) | Production impact |
|---|---|---|
| **Resolution & format** | `resolution: "720p"` only (`16:9` `1280×720`, `9:16` `720×1280`, `4:3` `960×720`, `3:4` `720×960`, `1:1` `720×720`, `21:9` `1680×720`); MP4 H.264 24 fps + AAC audio | No native 1080p/4K API tier; requires post-upscaling for HD broadcast/commercial delivery |
| **HTTP request encoding** | `POST /v1/videos` requires `Content-Type: application/json` | **OpenAI SDK `videos.create` sends `multipart/form-data` and is rejected**; call over plain HTTP JSON |
| **Input video validation** | MP4 or MOV only; exact match to one of the 6 output sizes; **exact 24 fps**; **no rotation metadata**; each clip `≥4s`; **all input video `≤30s` total per request** | Phone clips (vertical rotation flags, 30/60 fps) fail unless normalized first with `ffmpeg` |
| **Reference media caps** | Up to 20 `reference_images`, 5 `reference_videos`, 5 `reference_audios` (`≤128 MiB` total audio, WAV/MP3), plus `previous_video`; case-sensitive `@Image1`/`@Video1`/`@Audio1` | Referencing an unattached tag (e.g., `@Image3` with 2 images) returns HTTP `400` immediately; `previous_video` must be called `"the previous video"`, never `@Video1` |
| **Job polling & 30-day TTL** | Typical render `1–4` minutes; `progress` stays `0` until `completed` (`100`); MP4 deleted after **30 days** (or immediately if project deleted) | Poll `status` every `10–20s`, not `progress`; copy outputs to your own bucket before day 30 |
| **Zero Data Retention (ZDR)** | `muse-video-2.0` is explicitly excluded from Meta's ZDR program (unlike Muse Spark, Muse Wonder, Muse Ember, and Muse Image 1) | ZDR-enabled teams cannot generate videos in Muse Code; strict no-storage compliance workloads cannot use the API |
| **Safety & end-user IDs** | Post-generation safety check returns `"status": "failed"` (`code: content_policy_violation`, `retryable: false`, structured `block_reasons`); blocks A-list celebrities, politicians, iconic studio characters | Pass a hashed `safety_identifier` (≤64 chars) in multi-tenant apps so abuse enforcement targets one end user instead of your app key |

Before passing user-uploaded footage into `reference_videos` or `previous_video`, normalize size, frame rate, and phone rotation metadata in one `ffmpeg` pass:

```bash
# Normalize a 16:9 clip to exact 1280x720, 24 fps, with rotation baked into pixels
ffmpeg -i input.mov -vf "scale=1280:720:force_original_aspect_ratio=decrease,pad=1280:720:(ow-iw)/2:(oh-ih)/2,fps=24" -c:v libx264 -pix_fmt yuv420p -c:a aac input_720p_24fps.mp4
```

<img src="/images/muse-video-2-benchmark/character-reference-workflow.jpg" alt="Meta Model API official workflow example showing felt hedgehog Pip and felt sparrow Wren character sheets generated with Muse Image 2 above a consistent Muse Video 2 tea shop scene" width="1200" height="1191" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Reference-driven character workflow documented by Meta: generate multi-angle character sheets with Muse Image 2 (`$0.01/image`), then bind them as `@Image1` and `@Image2` across Muse Video 2 shots to prevent face and wardrobe drift. Source: Meta Model API developer blog (December 15, 2026).*

### Prompting and multi-clip extension gotchas in Meta's official guide

Meta's 548-line model-team guide (`dev.meta.ai/docs/skills/muse-video-2-guide.md`) documents several failure modes that affect multi-shot pipelines and audio-synchronized workflows:

- **10 seconds is the script-following sweet spot.** Single 30-second takes avoid seams during one continuous action with few beats, whereas multi-beat scripts above ~10–12 seconds drop shots, insert unwanted cuts, and reorder events. Meta recommends generating 20–30 second openings only when needed and repairing weak second halves by cutting at an audio breath pause and extending via `previous_video`.
- **Exact soundtrack copying breaks on extensions.** Appending one of Meta's soundtrack-copy lines (such as `Copy the audio from @Audio1 as is.`) works for new clips and video edits, yet **fails with `invalid_request` when paired with `previous_video`**. Even on supported modes, Meta recommends remuxing the original uncompressed WAV back onto the rendered MP4 in post so lip sync stays locked while preserving original audio fidelity.
- **Voice adjectives override audio references, and similar voices blend.** Adding descriptive words like "deep baritone" causes the model to follow the text instead of `@Audio1`; 10–12 second solo voice clips clone cleanest, and two speakers with similar vocal ranges blend unless generated one speaker per clip.
- **Chaining extensions accumulates color and audio drift.** Successive `previous_video` handoffs dull high frequencies, shift color spaces between BT.709 and BT.601 (and convert phone HDR inputs lossily to SDR), and can introduce millisecond audio gaps at clip seams unless converted to matching SDR color standards before joining.

Before wiring `muse-video-2.0` into production, add an `ffmpeg` 720p/24 fps normalization pass ahead of `reference_videos`, budget edits and full-context continuations at `$0.16/s`, and verify that your compliance policy does not require Zero Data Retention.

## References {#references}

1. Meta Model API, [Video generation with Muse Video 2 (`muse-video-2.0`)](https://dev.meta.ai/docs/muse-video) — official API contract, 720p output sizes, 24 fps input rules, safety, and ZDR exclusion (verified December 18, 2026).
2. Meta Model API, [Pricing and rate limits](https://dev.meta.ai/docs/pricing-rate-limits) — official `$0.08/s` output and `$0.08/s` input video pricing, Standard vs Contributor mode rules (verified December 18, 2026).
3. Meta Model API, [Video Generation Prompting: Best Practices (`muse-video-2-guide.md`)](https://dev.meta.ai/docs/skills/muse-video-2-guide.md) — model-team guidance on clip length, `@Image`/`@Audio`/`@Video` references, audio copying, and multi-clip extension seams (verified December 18, 2026).
4. Artificial Analysis, [AA-Video-T2V v2.1](https://artificialanalysis.ai/video/leaderboard/text-to-video), [AA-Video-I2V v2.1](https://artificialanalysis.ai/video/leaderboard/image-to-video), and [AA-Video-Editing v1.2](https://artificialanalysis.ai/video/leaderboard/video-editing) leaderboards (verified December 18, 2026).
5. Arena.ai, [Text-to-Video Arena](https://arena.ai/leaderboard/text-to-video) and [Video Edit Arena](https://arena.ai/leaderboard/video-edit) leaderboards (updated December 16, 2026).
