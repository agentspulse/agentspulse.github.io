---
layout: article-sky
article_variant: research-review
lang: en
title: "HappyWan API Pricing, Benchmarks, and HappyWan vs Seedance 2.5"
seo_title: "HappyWan Pricing, Benchmarks & HappyWan vs Seedance 2.5"
description: "HappyWan (Happy Wan) API pricing per clip across Alibaba Cloud, Higgsfield, and fal, plus independent tests comparing HappyWan vs Seedance 2.5 and Wan 3.0."
keywords: "happywan, happy wan, happywan pricing, happywan api, happywan vs seedance 2.5, happywan vs wan 3.0, happywan prime"
tags: [ai-video, alibaba, video-generation, api-pricing]
categories: [ai-models]
permalink: /tutorials/happywan-api-pricing/
thumbnail: "/images/happywan-api-pricing/cover.jpg"
og_image: "/images/happywan-api-pricing/cover.jpg"
date: 2026-12-08
last_modified_at: 2026-12-08
author_name: "AgentsPulse Editorial Team"
cover_alt: "Still frame from a HappyWan video generation published by Higgsfield showing a person in a brown beanie and black leather jacket swinging a wooden bat into a green piñata on a salt flat with candy flying mid-air"
cover_width: 1600
cover_height: 906
zoomable_images: true
review_eyebrow: "AI video APIs"
research_scope: "Alibaba Cloud Model Studio HappyWan & HappyWan Prime pricing and API reference (updated Dec 8, 2026) · Higgsfield Happy Wan product page, launch guide, and Open Higgsfield API docs (Dec 7, 2026) · fal HappyWan developer guide and text-to-video endpoint docs (Dec 7, 2026) · Higgsfield Arena public API snapshot reported by SandBase (Dec 7, 2026) · Segmind 6-prompt side-by-side test (Dec 7, 2026) · Renoise 54-prompt evaluation vs Seedance 2.5 and MAGI-2 (Dec 8, 2026)"
scope_note: "Checked December 8, 2026. All per-clip bills are arithmetic on published list prices, excluding temporary launch discounts unless noted. Quality comparisons draw on Higgsfield Arena blind votes and independent hands-on tests from Segmind and Renoise; we did not generate video clips ourselves."
dek: "Alibaba's HappyWan—the model tested anonymously on Higgsfield Arena as Black Falcon and listed as Happy Wan on Higgsfield—cuts 1080p video API pricing to $0.165–$0.20 per second while stretching single-pass clips to 45 seconds and 70 multimodal references. That puts a 30-second 1080p clip at roughly a third of ByteDance Seedance 2.5's list price, though input-video billing, slower queues, unwanted music in quiet scenes, and the lack of a seed parameter decide which jobs actually belong on it."
key_takeaways:
  - "Alibaba Cloud Model Studio prices HappyWan at $0.05/$0.10/$0.20 per second (480p/720p/1080p) in Singapore, matching Higgsfield API and fal list rates, and at $0.0413/$0.0825/$0.1650 per second in Beijing, US Virginia, Tokyo, Frankfurt, and Hong Kong."
  - "A 30-second 1080p clip with no input video costs $4.95 on Alibaba Cloud US/Beijing or $6.00 on Higgsfield API, compared with about $17.06 on BytePlus ModelArk for Seedance 2.5; a full 45-second 1080p HappyWan clip is $9.00 on API or 303.75 credits (~$14.93) in the Higgsfield web app."
  - "Input video seconds are billed at the output resolution's rate in Reference, Edit, and Extend modes: editing a 10-second 1080p clip bills 20 seconds ($4.00 Standard, $4.48 Prime), and both Alibaba Cloud and Higgsfield APIs default to 1080p."
  - "In Segmind's 6-prompt side-by-side test ($6.82 HappyWan vs $20.34 Seedance 2.5), HappyWan won product-label retention and frame-accurate dialogue cuts but lost 1080p extreme close-up framing, keyframe time-lapse smoothness, and render speed on all six pairs."
  - "In Renoise's 54-prompt test, HappyWan led Seedance 2.5 and MAGI-2 on reference-locked faces, hand-object physics, and full-scene style transfer, while drifting on 20-second text-only takes and adding unrequested music to quiet scenes."
  - "Production integrations face hard constraints: no seed parameter, no 480p-to-1080p Draft mode, no 4K output, workspace-specific endpoints on Alibaba Cloud, and 24-hour expiry on task IDs and video URLs."
article_toc:
  - id: "happywan-api-pricing"
    label: "API Pricing & Real Clip Bills"
  - id: "happywan-vs-seedance-2-5"
    label: "HappyWan vs Seedance 2.5"
  - id: "happywan-vs-wan-3-0"
    label: "HappyWan vs Wan 3.0"
  - id: "happywan-api-setup"
    label: "API Setup & Common Errors"
  - id: "which-model-to-pick"
    label: "Which Model to Pick"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/seedance-2-5-api/"
    title: "Seedance 2.5 API Pricing & Benchmarks"
    description: "ByteDance's token-billed competitor: per-clip math, Flash tier, and request rules."
  - url: "/tutorials/magi-2-ai/"
    title: "MAGI-2 AI Architecture & Benchmarks"
    description: "Sand AI's 480B video model tested alongside HappyWan and Seedance 2.5."
  - url: "/tutorials/higgsfield-gpu-harness/"
    title: "Higgsfield Credit Pricing"
    description: "How Higgsfield translates platform credits into real dollar costs."
---
HappyWan—Alibaba's multimodal AI video model released on December 7, 2026 (December 8, 00:00 UTC+8) and listed as Happy Wan on Higgsfield after running anonymously as "Black Falcon" at the top of Higgsfield Arena—drops 1080p single-pass video generation to $0.165–$0.20 per second while raising the ceiling to 45 seconds and 70 multimodal references. Worked out from official list prices, a 30-second 1080p clip costs $4.95 on Alibaba Cloud's US or Beijing regions and $6.00 on Higgsfield's API, roughly a third of the $17.06 list cost for ByteDance's [Seedance 2.5 API](/tutorials/seedance-2-5-api/).

Two early independent test suites—six identical prompts billed on Segmind and 54 prompts run by Renoise against Seedance 2.5 and [MAGI-2](/tutorials/magi-2-ai/)—split along clear workload lines. HappyWan leads when references, hand-object physics, or timed cuts matter, while rendering slower, capping at 1080p, omitting a `seed` parameter, and charging full output-resolution rates on input video seconds during edits and extensions.

## HappyWan API Pricing: Per-Second Rates and Real Clip Bills {#happywan-api-pricing}

HappyWan bills a flat USD rate per video second determined by the output resolution: $0.05 at 480p, $0.10 at 720p, and $0.20 at 1080p on Alibaba Cloud Singapore (International), Open Higgsfield API, and fal's list pricing. On Alibaba Cloud's Beijing, US Virginia, Tokyo, Frankfurt, and Hong Kong regions, the same `happywan` model lists roughly 17% lower at $0.0413, $0.0825, and $0.1650 per second.

Native audio and image references add $0 to the bill across every platform. Unlike Seedance 2.5's pixel-token formula—where 16:9 and 21:9 shift total token counts—HappyWan's per-second rate stays fixed across all seven aspect ratios. Multiplying those published list prices across common clip lengths (16:9, audio enabled, no input video) exposes how quickly platform choice and tier change the real cost:

| Provider and model tier | 480p / s | 720p / s | 1080p / s | 10s (1080p) | 30s (1080p) | 45s (1080p) |
|---|---|---|---|---|---|---|
| Alibaba Cloud `happywan` (US/CN/JP/DE/HK) | $0.0413 | $0.0825 | $0.1650 | $1.65 | $4.95 | $7.43 |
| Alibaba Cloud `happywan` (Singapore Intl.) | $0.0500 | $0.1000 | $0.2000 | $2.00 | $6.00 | $9.00 |
| Higgsfield API `alibaba/happy-wan/*` | $0.0500 | $0.1000 | $0.2000 | $2.00 | $6.00 | $9.00 |
| fal `alibaba/happy-wan/*` (list / 50% launch*) | $0.0500 | $0.1000 | $0.2000 | $2.00 | $6.00 | $9.00 |
| Alibaba Cloud `happywan-prime` (Global/CN) | $0.0636 | $0.1272 | $0.2544 | $2.54 | $7.63 | $11.45 |
| Higgsfield API / Alibaba SG `happywan-prime` | $0.0680 | $0.1400 | $0.2800 | $2.80 | $8.40 | $12.60 |
| Higgsfield Web App credits (Standard, ~est.†) | ~$0.086 | ~$0.172 | ~$0.332 | ~$3.32 | ~$9.96 | ~$14.93 |
| Wan 3.0 Standard (Higgsfield API, 30s cap) | $0.0375 | $0.0750 | $0.1500 | $1.50 | $4.50 | N/A |
| Seedance 2.5 (BytePlus ModelArk, 30s cap) | $0.1030 | $0.2310 | $0.5690 | $5.69 | $17.06 | N/A |

*\*fal advertises 50% off its HappyWan endpoints until December 14, 2026 at 00:00 UTC. Note also that fal's developer guide and press release state its five endpoints output up to 720p, whereas the text-to-video endpoint page lists 480p/720p/1080p pricing—confirm 1080p availability on the exact endpoint before budgeting.*
*†Higgsfield blog approximate USD conversion uses $59 per 1,200 credits (~$0.0492/credit): 1.75 credits/s at 480p, 3.5 credits/s at 720p, and 6.75 credits/s at 1080p.*

<figure>
<img src="/images/happywan-api-pricing/happywan-cost-comparison.png" alt="Horizontal bar chart comparing list-price USD cost of a 30-second 1080p 16:9 video clip with audio and no input video: Wan 3.0 Standard $4.50, HappyWan Alibaba Cloud US/Beijing $4.95, HappyWan Higgsfield/SG/fal API $6.00, HappyWan Prime $8.40, HappyWan Higgsfield Web Credits ~$9.96, and Seedance 2.5 BytePlus ModelArk $17.06" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>30-second 1080p list-price clip cost across providers (16:9, audio enabled, no input video). Based on Alibaba Cloud Model Studio, Higgsfield API and blog (Dec 7–8, 2026), and BytePlus ModelArk (Nov 2026).</em></figcaption>
</figure>

### HappyWan vs HappyWan Prime: Cost and Speed Trade-Offs

Alibaba ships two tiers with identical capabilities, resolution ceilings, and 45-second limits: `happywan` (Standard) and `happywan-prime` (fast tier, with a `happywan-prime-us` model ID also listed in the API reference). Alibaba Cloud's documentation describes `happywan-prime` only as completing tasks faster with the same features—neither Alibaba nor Higgsfield publishes a guaranteed speedup multiple.

Output pricing for `happywan-prime` rises 36% to 40% in Singapore and on Higgsfield API ($0.068/$0.14/$0.28 per second), and roughly 54% in Alibaba Cloud's US/Beijing regions ($0.0636/$0.1272/$0.2544). Prime charges a lower rate on input video seconds than Standard ($0.0408/$0.084/$0.168 vs $0.05/$0.10/$0.20 in Singapore), though the combined cost of editing a 1080p clip still reaches $0.448 per second on Prime versus $0.40 on Standard.

### Happy Wan on Higgsfield: Credits vs Direct API

Buying Happy Wan through the Higgsfield web app's credit bundles costs noticeably more per finished second than calling the exact same model on `open.higgsfield.ai` with an API key. Using Higgsfield's December 7 blog table (calculated at $59 for 1,200 credits, consistent with our earlier look at [Higgsfield credit pricing](/tutorials/higgsfield-gpu-harness/)):

- **5 seconds, 480p:** 8.75 credits (~$0.43) vs $0.25 on Higgsfield API.
- **5 seconds, 720p:** 17.5 credits (~$0.86) vs $0.50 on Higgsfield API.
- **45 seconds, 720p:** 157.5 credits (~$7.74) vs $4.50 on Higgsfield API.
- **5 seconds, 1080p:** 33.75 credits (~$1.66) vs $1.00 on Higgsfield API.
- **45 seconds, 1080p:** 303.75 credits (~$14.93) vs $9.00 on Higgsfield API.

On Higgsfield's web app, Happy Wan Prime costs 23.75 credits for 5 seconds at 720p and 46.25 credits at 1080p. Teams generating dozens of 15–45 second clips a week save roughly 40% by moving from web credits to the direct API or Alibaba Cloud Model Studio.

### Input Video Billing and the Default 1080p Trap

Two billing mechanics push real HappyWan invoices well above the headline "$0.05/sec" figure:

1. **Both input video and output video are billed at the output resolution rate.** On Alibaba Cloud and Higgsfield API, `price = (input_video_seconds + output_video_seconds) × rate` for Standard. Passing a 10-second source video into Edit mode at 1080p bills 20 seconds ($4.00 Standard, $4.48 Prime). Higgsfield's own guide notes that attaching seven 5-second video references nearly doubled a 5-second 1080p clip from 33.75 credits to 66.25 credits. Trim reference videos before uploading—static reference images and audio clips are free.
2. **The API defaults to 1080p.** Both Alibaba Cloud's `video-synthesis` endpoint (`resolution: "1080P"`, `duration: -1`) and Higgsfield's `alibaba/happy-wan/text-to-video` endpoint (`resolution: "1080p"`, `duration: 5`) default to the most expensive resolution—4× the cost of 480p. Always pass `resolution: "480p"` (or `"480P"` on Alibaba Cloud) and an explicit `duration` while iterating on prompts. By comparison, Google's [Genie 4 API](/tutorials/genie-4-api/) runs roughly $0.10/s, matching HappyWan's 720p rate rather than its 1080p default.

## HappyWan vs Seedance 2.5: Benchmarks and Side-by-Side Tests {#happywan-vs-seedance-2-5}

HappyWan beats ByteDance Seedance 2.5 on blind preference votes in Higgsfield Arena (1195.30 vs 1137.90 Elo, a 59.47% direct win rate) and costs 65% to 71% less at 1080p, while independent side-by-side tests from Segmind and Renoise show Seedance 2.5 still leading on extreme close-up framing, smooth keyframe transitions, quiet-scene soundtracks, 4K delivery, and queue speed.

### Higgsfield Arena Blind Votes (Pre-Launch as Black Falcon)

In the Higgsfield Arena public API snapshot captured by SandBase on December 7, 2026 at 02:10 UTC (221 prompts, 87,146 total battles under a Bradley–Terry rating model), Black Falcon—the anonymous slot Higgsfield later revealed as Happy Wan—held first place:

- **#1 Black Falcon (HappyWan):** 1195.30 Elo (95% CI 1187.42–1204.04), 66.11% overall win rate across 24,450 votes.
- **#2 Seedance 2.5:** 1137.90 Elo, 54.20% overall win rate.
- **#3 MAGI-2:** 1029.82 Elo, 49.44% overall win rate.

In direct head-to-head matchups on that board, Black Falcon beat Seedance 2.5 4,126 to 2,812 (59.47% of 6,938 battles) and beat [MAGI-2](/tutorials/magi-2-ai/) 1,478 to 615 (70.62% of 2,093). Two caveats apply: the leaderboard reflects preference votes on Higgsfield's 221-prompt brief set rather than commercial API workflows, and as of December 8, 2026, HappyWan has not yet entered the Artificial Analysis Video Arena leaderboard where Seedance 2.5 is tracked.

### Segmind's 6-Prompt Billed Test ($6.82 vs $20.34)

On December 7, 2026, Himanshu Goel at Segmind ran six identical prompts through both HappyWan and Seedance 2.5 via Segmind's async API (12 clips total, $27.16 billed), checking cuts with automated scene detection, dialogue with Whisper Large V3, loudness with EBU R128, and reconciled invoices. HappyWan cost **$6.82** across the six clips versus **$20.34** for Seedance 2.5 (66% cheaper on Segmind's launch discount), with results splitting cleanly by shot type:

| Test prompt (same config on both) | Winner | Billed cost (HappyWan / Seedance) | Render time (HappyWan / Seedance) | Key measured difference |
|---|---|---|---|---|
| 10s 720p product ad (1 ref image) | **HappyWan** | $0.84 / $2.44 | 342 s / 187 s | HappyWan opened on the "kumo" label and kept the same tall glass; Seedance hid the label until pour and swapped glasses. HappyWan peaked hot at -0.3 dBFS. |
| 15s 720p two-character dialogue | **HappyWan** (narrowly) | $1.26 / $3.66 | 713 s / 193 s | Both spoke lines verbatim; HappyWan cut at 5.00s and 10.04s (within 1 frame of 5s/10s timestamps) vs Seedance 4.79s and 9.54s. HappyWan added an unrequested grey scarf. |
| 8s 720p 9:16 creator clip | **Tie** | $0.67 / $1.96 | 454 s / 201 s | Seedance matched wardrobe literally; HappyWan felt more like authentic handheld selfie video. |
| 30s 720p continuous single take | **Tie** | $2.53 / $7.31 | 459 s / 343 s | Zero unintended cuts on both; HappyWan staged the hand-off closer but invented Chinese street signs with made-up prices. |
| 5s 1080p extreme close-up | **Seedance 2.5** | $0.84 / $3.02 | 345 s / 210 s | Seedance framed a true extreme close-up; HappyWan pulled back to a medium shot (despite delivering 14.5 Mbps H.264 vs Seedance's 5.0 Mbps). |
| 8s 720p first-and-last-frame time-lapse | **Seedance 2.5** | $0.67 / $1.95 | 284 s / 270 s | Seedance darkened smoothly dawn-to-night; HappyWan held daylight for 3s then switched abruptly around second 5. |

Three operational differences stood out in Segmind's logs. First, Seedance 2.5 finished faster on every single pair (187–343 seconds vs HappyWan's 284–713 seconds on Segmind's launch-day queue). Second, HappyWan delivers 8-bit H.264 MP4 by default, while Seedance 2.5 defaults to 10-bit HEVC at 1080p and needs `output_codec: h264` for web playback. Third, HappyWan exposes neither a `seed` parameter nor a 480p-draft-to-1080p-final pipeline—every retry is a fresh roll.

### Renoise's 54-Prompt Evaluation (vs Seedance 2.5 and MAGI-2)

Between December 5 and 7, 2026, the Renoise team ran 54 prompts across text-to-video, image-to-video, and video-to-video comparing HappyWan (in its Black Falcon slot), Seedance 2.5, and MAGI-2 across six content categories. Their side-by-side cases reinforce the same boundary:

- **Where HappyWan won:** Hand-object cause and effect (a chef picking up butter and melting it in a hot pan, where MAGI-2 teleported the butter and Seedance kept it solid), mechanical motion transfer (pressing a thermos clasp so the hinged lid flipped open rather than lifting off with the finger), reference-locked faces under extreme shouting, and full-scene style transfer (rebuilding person, tripod, and brick wall into stop-motion clay instead of laying a flat filter over the face).
- **Where HappyWan lost:** Long text-only single takes without visual anchors—in a 20-second hallway shot with three checkpoints, HappyWan drifted into a café counter and skipped the mirror wall while MAGI-2 hit every beat (echoing the spatial drift challenges we examined in [long video generation](/tutorials/long-video-generation/) and [camera-controlled video models](/tutorials/camera-controlled-video-generation/)). In quiet scenes without dialogue, HappyWan repeatedly added cheerful background music even when prompted for natural sound only, whereas Seedance 2.5 kept just snow crunch and dogs panting. When dubbing a replacement speaker into existing video, HappyWan's synthesized voice sounded mechanical compared with MAGI-2.

## HappyWan vs Wan 3.0: What Changed at 45 Seconds {#happywan-vs-wan-3-0}

HappyWan extends Alibaba's Wan 3.0 single-pass cap from 30 seconds to 45 seconds, expands reference capacity to 50 images, 10 videos, and 10 audio clips, adds standalone last-frame support, and brings Edit, Extend, and 21:9 ultrawide directly into Higgsfield's UI—at a 33% higher API list rate (23% to 40% more in Higgsfield web credits).

| Capability | Wan 3.0 (Aug 2026) | HappyWan (Dec 2026) |
|---|---|---|
| Single-pass clip length | 2–30 seconds | 2–45 seconds |
| Resolutions | 480p, 720p, 1080p | 480p, 720p, 1080p |
| Aspect ratios (Higgsfield UI) | Auto, 16:9, 9:16, 1:1, 4:3, 3:4 | Adds ultrawide 21:9 (2206×946 at 1080p) |
| Max references (Higgsfield UI) | 10 images, 5 videos, 5 audio | 50 images, 10 videos (≤45s), 10 audio (≤45s) |
| Keyframe control | Start frame, or start + end | Start frame, end frame alone, or both |
| Edit & Extend modes (Higgsfield UI) | Not exposed in UI (API only) | Exposed in UI and API |
| Higgsfield API list price (Standard) | $0.0375 / $0.075 / $0.15 per s | $0.05 / $0.10 / $0.20 per s |
| Higgsfield Web credits (5s 720p / 1080p) | 12.5 / 27.5 credits | 17.5 / 33.75 credits |

<figure>
<img src="/images/happywan-api-pricing/happywan-21x9-sample.jpg" alt="Official fal HappyWan 45-second single-pass 21:9 ultrawide video frame showing a golden eagle gliding over snow-covered Altai mountain peaks at dawn" width="1280" height="548" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Frame from fal's 45-second single-pass HappyWan example ("The eagle huntress"), illustrating the 21:9 ultrawide format added alongside the 45-second duration ceiling. Source: fal HappyWan developer guide.</em></figcaption>
</figure>

Notice one subtle billing difference between the two Alibaba generations on Higgsfield's Reference-to-Video endpoint: Wan 3.0 does *not* add input video seconds to the billed duration, instead switching to a higher per-output-second tier ($0.0747/$0.1493/$0.3011). HappyWan bills `(input_video_seconds + output_video_seconds) × rate`. For a 10-second 1080p output guided by a 30-second reference video, Wan 3.0 bills 10s × $0.3011 = $3.01, whereas HappyWan bills 40s × $0.20 = $8.00. If your workflow relies on long video references for short outputs under 30 seconds, Wan 3.0 remains substantially cheaper—unless you need HappyWan's improved outfit and face stability (Renoise noted Wan 3.0 morphed a basketball jersey into a school uniform mid-shot, an artifact HappyWan eliminated).

## HappyWan API Setup: Endpoints, Parameters, and Common Errors {#happywan-api-setup}

Calling HappyWan directly through Alibaba Cloud Model Studio requires a workspace-specific regional URL (`https://{WorkspaceId}.{region}.maas.aliyuncs.com`), an `X-DashScope-Async: enable` header, and a two-step submit-and-poll loop; calling it via Higgsfield API or fal uses standard REST/SDK async queues with slightly different parameter names.

### Alibaba Cloud Model Studio vs Higgsfield API Calls

On Alibaba Cloud Model Studio (where HappyWan launched on December 7 alongside [Qwen4-Max](/tutorials/qwen4-max-benchmarks/)), the legacy `dashscope-intl.aliyuncs.com` domain is explicitly rejected for HappyWan models. Your model, endpoint region, and `DASHSCOPE_API_KEY` must match:

```bash
# 1. Submit an async HappyWan task on Alibaba Cloud Model Studio (US Virginia: us-east-1; Singapore: ap-southeast-1)
curl --location "https://${WORKSPACE_ID}.us-east-1.maas.aliyuncs.com/api/v1/services/aigc/video-generation/video-synthesis" \
  -H "X-DashScope-Async: enable" \
  -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "happywan",
    "input": {
      "prompt": "0-5s: Wide shot of a sunlit ceramic workshop. 5-10s: Close-up of hands shaping wet clay on a wheel. Sound: spinning wheel hum, wet clay. No music, ambient sound only."
    },
    "parameters": {
      "reference_task_type": "auto",
      "resolution": "720P",
      "ratio": "16:9",
      "duration": 10,
      "audio": true
    }
  }'

# 2. Poll every ~15 seconds (20 RPS query limit; task_id and video_url expire in 24 hours)
curl -X GET "https://${WORKSPACE_ID}.us-east-1.maas.aliyuncs.com/api/v1/tasks/${TASK_ID}" \
  -H "Authorization: Bearer $DASHSCOPE_API_KEY"
```

On Open Higgsfield API (`open.higgsfield.ai`), HappyWan is split into five dedicated endpoints per tier (`alibaba/happy-wan/text-to-video`, `image-to-video`, `reference-to-video`, `video-edit`, `video-extend`, plus `alibaba/happy-wan-prime/*`) with lowercase resolutions and `aspect_ratio` / `generate_audio` keys:

```typescript
import { config, higgsfield } from "@higgsfield/client/v2";

config({ credentials: process.env.HF_CREDENTIALS });

const result = await higgsfield.subscribe("alibaba/happy-wan/text-to-video", {
  input: {
    prompt: "0-5s: Wide shot of a sunlit ceramic workshop. 5-10s: Close-up of hands shaping wet clay on a wheel. No music, ambient sound only.",
    duration: 10,
    resolution: "720p",
    aspect_ratio: "16:9",
    generate_audio: true,
  },
  withPolling: true,
});
```

### Parameter Rules and Prompt Fixes That Prevent Wasted Spend

- **Do not mix keyframes with references.** Alibaba Cloud's media rules mark `first_frame`/`last_frame` mutually exclusive with `reference_image`, `reference_video`, and `reference_audio` inside the same request. Mixing them throws a validation error.
- **Lock `edit` and `extend` parameters.** On Alibaba Cloud, `reference_task_type: "edit"` requires `ratio: "adaptive"` and `duration: -1` (output may finish roughly 0.2 seconds shorter than the source clip). `extend` accepts only `reference_video` media with `ratio: "adaptive"`; one-direction extension returns only the new segment, while bidirectional extension returns the entire stitched clip—and both bill input plus output seconds.
- **Watch parameter casing across gateways.** Alibaba Cloud and Segmind expect uppercase resolutions (`"720P"`), `ratio`, `audio`, and `"Image 1"` prompt citations; Higgsfield API and fal expect lowercase resolutions (`"720p"`), `aspect_ratio`, `generate_audio`, and `@` or endpoint-specific reference arrays. Missing `X-DashScope-Async: enable` on Alibaba Cloud immediately fails with `"current user api does not support synchronous calls"`.
- **Save finished files promptly.** Both Alibaba Cloud task records and returned `video_url` links expire after 24 hours; query polling is capped at 20 RPS.
- **Control timing, audio, and unwanted text in the prompt.** Higgsfield's guide recommends assigning every shot a time range that sums exactly to your `duration` (ending early stretches action; running over blends shots). To prevent HappyWan's background-music habit noted by Renoise, end prompts with `"no music, ambient sound only"` or disable audio and mix in post. To reduce the invented street signs Segmind saw in dense scenes, append `"no on-screen text, no captions, no logos"`.

## HappyWan vs Seedance 2.5 vs MAGI-2: Which Model to Pick {#which-model-to-pick}

Pick **HappyWan** when you need single-pass scenes between 31 and 45 seconds, large reference packs (up to 50 images), reliable hand-object physics, timed multi-shot cuts, or budget-conscious 720p/1080p production at roughly a third of Seedance 2.5's API rate. Use Alibaba Cloud's US Virginia or Beijing endpoints ($0.165/s at 1080p) when you control the backend, or Higgsfield/fal API ($0.20/s list) for faster SDK integration; keep `happywan-prime` for latency-sensitive final renders rather than bulk drafts.

Stay with **Seedance 2.5** when a brief requires native 4K 10-bit output, strict extreme-close-up framing, smooth first-to-last-frame transitions, natural music-free ambience out of the box, or controlled iteration via `seed` and 480p Draft-to-1080p re-renders. Choose **Wan 3.0** for clips under 30 seconds that attach long reference videos (avoiding HappyWan's input-second multiplier) and **MAGI-2** for low-cost 1080p text-only long takes or presenter dubbing.

## References {#references}

1. Alibaba Cloud Model Studio, *HappyWan Model Information, Pricing, and Video Generation API Reference* (updated December 8, 2026): [Model pricing](https://www.alibabacloud.com/help/en/model-studio/happywan), [HappyWan Prime pricing](https://www.alibabacloud.com/help/en/model-studio/happywan-prime), and [API reference](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference).
2. Higgsfield, *Meet Happy Wan on Higgsfield: How It Works and What You Get* and *Open Higgsfield API* (December 7, 2026): [Launch guide](https://higgsfield.ai/blog/happy-wan-on-higgsfield) and [API reference](https://open.higgsfield.ai/models/alibaba/happy-wan/text-to-video/api-reference).
3. fal, *What is HappyWan? Alibaba's AI Video Model and How to Use It* (December 7, 2026): [Developer guide](https://fal.ai/learn/devs/happywan).
4. Himanshu Goel, Segmind, *Seedance 2.5 vs HappyWan: Both Tested with Detailed Pricing and Features Comparison* (December 7, 2026): [6-prompt test report](https://blog.segmind.com/seedance-2-5-vs-happywan-both-tested-with-detailed-pricing-and-features-comparison/).
5. Max, Renoise, *HappyWan Review: Tested vs Seedance 2.5 and MAGI-2* (December 8, 2026): [54-prompt evaluation](https://renoise.ai/blog/happywan-review).
