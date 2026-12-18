---
layout: article-sky
article_variant: research-review
lang: en
title: "GPT Live 1.2 Benchmarks, $0.07/min Video API Pricing, and WebRTC Limits vs Gemini Live Duplex 1"
seo_title: "GPT Live 1.2 Benchmarks, API Pricing & WebRTC Limits"
description: "GPT Live 1.2 audit: 91.3% EN Tau-Voice 2.0 with Astra 6.3, $0.05/$0.07/min + backend pricing, WebRTC H.264 limits, Quip 18.5% drop, vs Gemini Live Duplex 1."
keywords: "gpt live 1.2, gpt live 1.2 api, openai live api pricing, gpt live 1.2 quip, openai live api"
tags: [openai, gpt-live, voice-agents, multimodal, webrtc, benchmarks]
categories: [frontier-research]
permalink: /tutorials/gpt-live-1-2/
thumbnail: "/images/gpt-live-1-2/cover.jpg"
og_image: "/images/gpt-live-1-2/cover.jpg"
date: 2026-12-18
last_modified_at: 2026-12-18
author_name: "AgentsPulse Editorial Team"
cover_alt: "OpenAI launch graphic showing hands holding an iPhone running Live video in ChatGPT Voice powered by GPT-Live-1.2"
cover_width: 1200
cover_height: 675
zoomable_images: true
review_eyebrow: "Benchmark, pricing & architecture audit"
research_scope: "OpenAI GPT-Live-1.2 launch post & embedded Vega-Lite evaluation datasets (Dec 18, 2026) · GPT-Live-1.2 System Card (Dec 18, 2026) · OpenAI API docs for gpt-live-1.2, Pricing, WebRTC, Managing Sessions, Delegation, Cost Optimization, and Partner Integrations · Artificial Analysis Speech-to-Speech leaderboard, verified December 18, 2026"
scope_note: "We did not run private live audio-visual harnesses against v1/live/sessions. All GPT-Live-1.2 video, voice, and safety scores come from OpenAI's December 18, 2026 launch post and System Card (clearly tagged as vendor-reported, including OpenAI-run competitor evaluations marked with *). Independent baseline context comes from Artificial Analysis's live Speech-to-Speech leaderboard (checked December 18, 2026), which has not yet published independent GPT-Live-1.2 scores, TTFA, or hourly cost."
dek: "OpenAI's GPT Live 1.2 extends full-duplex voice to live H.264 video at $0.05/min audio ($0.07/min with video), posting 91.3% on English Tau-Voice 2.0 and 94.0% on side-talk resistance—yet those scores rely on separately billed GPT-6.3 Astra backend delegation, Artificial Analysis has no independent latency or hourly cost data yet, free-tier Quip collapses to 18.5% on side-talk, and context compaction drops all prior video frames."
key_takeaways:
  - "OpenAI reports GPT-Live-1.2 (paired with GPT-6.3 Astra) leading or tying 4 of 5 streaming video suites (80.0% AV-SpeakerBench, 52.3% ProactiveVideoQA, 44.7% RepCount-A) and 4 of 5 voice suites (91.3% EN / 88.3% multilingual Tau-Voice 2.0, 60.8% Tau-Entity pass³, 94.0% side-talk resistance), while trailing Gemini 4 Live on OmniInteract (61.5% vs 62.0%) and Grok Voice 3.0 on interruption/backchannel (95.5% vs 96.2%)."
  - "Headline $0.05/min audio ($0.07/min with video, $0.02/min WebRTC standby) covers only the live media frontend: backend models like gpt-6.3-astra ($8/$40 per 1M plus 1,200 input tokens/min for raw audio) bill on a second meter, and Artificial Analysis has not yet benchmarked GPT-Live-1.2's independent TTFA or total hourly spend."
  - "WebRTC video must be negotiated as sendonly H.264 before createOffer() (audio-only sessions cannot add video mid-call), startup controls (speech_eagerness, include_input_audio, delegation mode) are immutable per session, and automatic compaction above 90% context summarizes text only and discards video frames."
  - "Audio-only GPT-Live-1.2 Quip (ChatGPT Free and Go default) is excluded from the API and drops 75.5 percentage points behind the full model on Full-Duplex-Bench 1.5 side-talk and background speech (18.5% vs 94.0%)."
  - "The full GPT-Live-1.2 frontend becomes the first GPT-Live model rated High for Biological and Chemical capabilities under OpenAI's Preparedness Framework (82.8% GPQA Diamond and 45.7% Multi-Select Virology Troubleshooting without tools or delegation), while automated video harm checks still run offline rather than blocking speech in real time."
article_toc:
  - id: "gpt-live-1-2-benchmarks"
    label: "Video & Voice Benchmarks"
  - id: "openai-live-api-pricing"
    label: "API Pricing & Two-Meter Math"
  - id: "gpt-live-1-2-api-architecture"
    label: "WebRTC Video & Delegation"
  - id: "gpt-live-1-2-quip-and-safety"
    label: "Quip Gaps & Preparedness High"
  - id: "gpt-live-1-2-vs-gemini-live"
    label: "vs Gemini Live Duplex 1 & Live 1"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/gemini-live-duplex-1/"
    title: "Gemini Live Duplex 1 Benchmarks, $8.12/hr Pricing, and WebRTC Limits vs Live 1"
    description: "Direct full-duplex audio-visual rival: #1 AA Speech Index (90.9), $0.09/$0.105/min billing, 10–50 paid concurrency caps, and LiveKit/Pipecat gaps."
  - url: "/tutorials/real-time-voice-agents-distributed-systems/"
    title: "Real-Time Voice Agents Are Distributed Systems"
    description: "WebRTC media transport, acoustic echo cancellation, barge-in buffers, and state handoffs for production voice stacks."
  - url: "/tutorials/gpt-6-3-astra-cost/"
    title: "GPT-6.3 Astra Pricing and Cost Analysis"
    description: "Token and reasoning economics for the frontier backend model paired with GPT-Live-1.2 in OpenAI's published evaluations."
---

**GPT Live 1.2** (`gpt-live-1.2`) extends OpenAI's full-duplex voice architecture to live H.264 video on December 18, 2026—letting ChatGPT and API agents listen, speak, and watch a camera or phone screen at the same time—at **$0.05 per minute** for active audio and **$0.07 per minute** while video is shared. In OpenAI's launch evaluations, the model leads or ties four of five streaming video benchmarks and pushes English **τ-Voice 2.0** to **91.3%** alongside a 34-point jump on side-talk and background speech resistance (**94.0%** vs **60.0%** on GPT-Live-1.1).

Four engineering details in OpenAI's API docs, System Card, and Artificial Analysis's live leaderboard qualify those headlines for teams deciding between `gpt-live-1.2` and Google's [Gemini Live Duplex 1](/tutorials/gemini-live-duplex-1/). First, every published GPT-Live-1.2 evaluation score pairs the voice frontend with a separately billed **GPT-6.3 Astra** backend (`$8/$40` per 1M tokens), while standalone rivals run without backend delegation—and Artificial Analysis has not yet published independent latency or hourly cost numbers for GPT-Live-1.2. Second, the free-tier sibling **GPT-Live-1.2 Quip** is audio-only, absent from the API, and plunges to **18.5%** on side-talk resistance. Third, WebRTC video requires upfront `sendonly` H.264 negotiation before `createOffer()`, and long-call context compaction above 90% drops all prior video frames. Fourth, `gpt-live-1.2` becomes the first GPT-Live frontend to cross OpenAI's **High** Preparedness threshold for biological and chemical capabilities (`45.7%` Multi-Select Virology Troubleshooting without tools or delegation), even as video weapon/harm screening runs offline.

## GPT Live 1.2 benchmarks: video leads, Astra 6.3 caveat, and missing AA data {#gpt-live-1-2-benchmarks}

**GPT Live 1.2** (paired with **GPT-6.3 Astra** backend delegation) leads or ties **4 of 5** video suites and **4 of 5** voice suites in OpenAI's launch data, while independent Artificial Analysis latency and cost remain unpublished.

OpenAI embedded two Vega-Lite evaluation tables in its launch announcement. On streaming video, OpenAI ran `ProactiveVideoQA`, `Charades`, and `RepCount-A` under Thinking Machines Lab's streaming protocol, adapted `AV-SpeakerBench` by synthesizing instructions and questions to speech alongside video, and tested Google's `Gemini Live Duplex 1` itself through the Gemini Live API using default instructions at `medium` thinking effort:

| Streaming Video Benchmark (%, higher is better) | GPT-Live-1.2 (Astra 6.3) | Gemini Live Duplex 1 (Med)¹ | Gemini 4 Live (High) | Inkling Interaction | TML-Interaction-Small |
|---|---:|---:|---:|---:|---:|
| **ProactiveVideoQA** (PAUC@0.5) | **52.3** (`50.7` WEB+EGO) | 37.7 | 49.8 (WEB+EGO only) | **52.3** | 33.5 |
| **Charades** (mean temporal IoU) | **37.7** | 17.8 | — | — | 32.4 |
| **RepCount-A** (accuracy within ±1) | **44.7** | 12.5 | — | — | 35.4 |
| **OmniInteract** (Global IA-QTF1) | 61.5 | 57.8 | **62.0** | 61.2 | — |
| **AV-SpeakerBench** (streaming MCQ acc) | **80.0** | 54.4 | — | — | — |

*Source: OpenAI GPT-Live-1.2 launch evaluation dataset (December 18, 2026; vendor-reported). ¹OpenAI evaluated Gemini Live Duplex 1 via the Gemini Live API with default instructions and medium thinking. Gemini 4 Live reported ProactiveVideoQA only on the WEB+EGO subset (49.8% vs GPT-Live-1.2's 50.7%). Dashes indicate no published score.*

On the voice and agentic table, OpenAI combined published Artificial Analysis and τ-bench figures with its own supplemental runs (`*`) to fill missing competitor cells:

| Voice & Agentic Benchmark (%, higher is better) | GPT-Live-1.2 (Astra 6.3) | GPT-Live-1.1 (Astra 6.0) | GPT-Live-1.2 Quip (Astra 6.3) | Gemini Live 1 (High) | Gemini Live Duplex 1 (Med) | Gemini 4 Live (High) | Grok Voice 3.0 |
|---|---:|---:|---:|---:|---:|---:|---:|
| **τ-Voice 2.0 (Multilingual)** | **88.3** | 83.6 | 84.7 | 88.0 | 82.0* | 79.0* | 66.7* |
| **τ-Voice 2.0 (English)** | **91.3** | 82.7 | 83.3 | 86.9 | 84.7 | 79.3 | 66.9 |
| **τ-Entity (Multilingual, pass³)** | **60.8** | 34.0 | 37.3 | 50.2 | — | — | — |
| **Full-Duplex-Bench 1.5 (Interrupt & Backchannel)** | 95.5 | 94.7 | 94.9 | 95.2 | 92.7 | 92.6 | **96.2*** |
| **Full-Duplex-Bench 1.5 (Side-talk & Background)** | **94.0** | 60.0 | **18.5** | 38.0* | 81.0* | 21.5* | 22.5* |

*Source: OpenAI GPT-Live-1.2 launch evaluation dataset (December 18, 2026). Asterisks (`*`) denote OpenAI-run evaluations on non-OpenAI models. On English τ-Voice 2.0, OpenAI also lists Inkling Interaction (Inkling 2) at 88.4% and Muse Realtime Voice at 83.8% (89.8% on Interruption & Backchannel). τ-Entity pass³ requires exact capture of names, emails, or details across all three audio conditions.*

<img src="/images/gpt-live-1-2/benchmarks-vs-gemini.webp" alt="Horizontal grouped bar chart comparing OpenAI-reported GPT-Live-1.2 with Astra 6.3 against Gemini Live Duplex 1 Medium and GPT-Live-1.2 Quip across English and multilingual Tau-Voice 2.0, Full-Duplex-Bench 1.5 side-talk resistance showing Quip dropping to 18.5 percent, AV-SpeakerBench, ProactiveVideoQA, RepCount-A, and OmniInteract" width="1200" height="675" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Comparison of OpenAI-reported GPT-Live-1.2 (Astra 6.3) scores against Gemini Live Duplex 1 (Medium) and audio-only GPT-Live-1.2 Quip (data: OpenAI launch post, December 18, 2026; `*` marks OpenAI-run competitor evaluations).*

Three methodological nuances govern how much weight to put on these numbers:

1. **Delegation asymmetry separates OpenAI's scores from standalone voice models.** As Artificial Analysis notes on its live Speech-to-Speech leaderboard (checked December 18, 2026), GPT-Live runs with Sierra's default instructions telling the voice frontend to hand reasoning and tool calls to its backend model (`GPT-6.3 Astra` here, up from `Astra 6.0` on GPT-Live-1.1), while Google and Grok models execute tool logic inside a single model. That split helps explain both GPT-Live-1.2's **91.3%** English τ-Voice 2.0 lead and its **+26.8-point** jump on **τ-Entity pass³** (**60.8%** vs **34.0%**), where the API can forward raw caller audio alongside transcripts to `gpt-6.3-astra`.
2. **Independent latency and hourly cost remain unmeasured for 1.2.** As of December 18, 2026, Artificial Analysis's Speech-to-Speech leaderboard still lists only predecessor **GPT-Live-1 (Astra, medium)**—at Index **84**, **1.34s** Big Bench Audio TTFA, and **$5.83/hr**—against Gemini Live Duplex 1 (Index **91**, **0.58s** TTFA, **$8.12/hr**) and [Gemini 4 Live](/tutorials/gemini-4-live-benchmarks/) (Index **87**, **0.41s** TTFA, **$4.15/hr**). Teams sensitive to first-audio latency should benchmark `gpt-live-1.2` directly before assuming speed parity with Gemini's `0.41–0.58s` TTFA.
3. **Early customer numbers are vendor-curated anecdotes, not controlled benchmarks.** OpenAI's announcement cites four partner pilots: **Fin** reported an order-of-magnitude reduction in speech hallucinations and ~20% higher response reliability over GPT-Live-1.1; **HubSpot** reported 79 of 80 spoken requests delegated accurately to Breeze CRM; **Sable** reported 94% click-timing accuracy for its browser-driving agent Aidan; and **noon** noted faster interruption handling and cleaner Arabic-dialect number recognition.

<p><strong>Routing backend delegation across models.</strong> Because GPT-Live-1.2's two-part API lets teams pair the live voice frontend with either Responses models such as <code>gpt-6.3-astra</code> or custom client-delegated backends like <code>claude-opus-5-5</code> and <code>gemini-4-hydrogen</code>, teams evaluating multi-vendor reasoning backends alongside their voice stack can route non-realtime API calls through a shared gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=gpt-live-1-2"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> as an option.</p>

## OpenAI Live API pricing: $0.05 audio, $0.07 video, and backend token math {#openai-live-api-pricing}

**OpenAI Live API pricing** bills `gpt-live-1.2` per second on two meters: **$0.05/min** active audio, **$0.07/min** while sharing video, and **$0.02/min** WebRTC standby, plus separate token and tool charges for the delegated backend model.

Unlike Google's `gemini-live-duplex-1` (`$0.09/min` audio / `$0.105/min` audio+video with standby still marked "coming soon"), OpenAI's lower frontend media floor comes with an explicit split between media time and reasoning tokens:

| Billing Component | Unit / Trigger | Published Rate (Dec 18, 2026) | Hourly Floor / Notes |
|---|---|---|---|
| **Active voice session (`gpt-live-1.2`)** | Per second (no round-up) | **$0.05 / min** | `$3.00/hr`; includes speech, silence before idle timeout, and waiting on tools |
| **Live video surcharge (`gpt-live-1.2`)** | Per second while sharing video | **+$0.02 / min** (**$0.07 / min** total) | `$4.20/hr` continuous video; drops back to `$0.05/min` immediately when track stops |
| **WebRTC standby (`wake_policy: speech`)** | Per second while inference paused | **$0.02 / min** | `$1.20/hr`; WebRTC only (`idle_timeout_s`: `5–60s`); muting mic does not trigger standby |
| **WebRTC session init charge** | `POST /v1/live/sessions` startup | **15 seconds** of voice duration | Credited against active runtime once started; Instant Connect ticket prep costs `$0` |
| **Backend: `gpt-6.3-astra`** | Short context (≤272K tokens) | **$8.00** in / **$40.00** out per 1M (`$0.40` cached) | Raw audio input billed at 20 tokens/sec (`1,200/min` ≈ `$0.0096/min` incl. 2x audio factor) |
| **Backend: `gpt-6.2-sol` / `gpt-6.1-terra`** | Short context (≤272K tokens) | **$2.00 / $10.00** (`sol`) · **$1.00 / $5.00** (`terra`) | Mid-tier delegation alternatives when Astra 6.3 frontier reasoning is unnecessary |
| **Backend: `gpt-6-luna`** | Short context (≤272K tokens) | **$0.10** in / **$0.50** out per 1M (`$0.01` cached) | OpenAI's recommended starting backend in delegation quickstarts |

*Source: OpenAI API Pricing (`developers.openai.com/api/docs/pricing`) and GPT-Live Cost Optimization guide, verified December 18, 2026. Regional processing (data residency) or FedRAMP adds 10% (capped at 10% combined for GPT-6.3 Astra); Private Inference Alpha adds 40% to standard token rates.*

Three billing mechanics determine your real monthly spend:

1. **Video billing tracks active sharing, not session creation.** As OpenAI's cost guide illustrates, a two-minute active call where the caller turns on the camera for one minute costs **$0.12** on Meter 1 (`$0.10` audio + `$0.02` video) before backend charges. Negotiating the `sendonly` video transceiver at startup adds zero cost until a live video track is actually attached via `sender.replaceTrack(videoTrack)`.
2. **Backend choice dominates total hourly cost once tool loops scale.** On Artificial Analysis's standardized 40-question Big Bench Audio workload, predecessor `GPT-Live-1` paired with `Astra` already reached **$5.83/hr** on top of the exact same `$3.00/hr` (`$0.05/min`) active audio base—meaning roughly `$2.83/hr` came from backend tokens and call overhead. Pairing `gpt-live-1.2` with `gpt-6.3-astra` (whose token economics we broke down in [our GPT-6.3 Astra cost analysis](/tutorials/gpt-6-3-astra-cost/)) plus `include_input_audio: true` pushes costs higher on tool-heavy support queues, whereas delegating routine lookups to `gpt-6-luna` (`$0.10/$0.50`) keeps total hourly spend close to the `$3.00–$4.20/hr` frontend floor.
3. **Standby saves money only when configured explicitly—and never wakes on video.** Leaving a user muted keeps the active `$0.05/min` meter running. To drop to `$0.02/min`, WebRTC apps must set `session.wake_policy.type = "speech"` and `session.idle_timeout_s` between `5` and `60` seconds. Even with video attached, only microphone speech wakes a standby session; visual changes alone stay paused, and the first frame processed after wake may be the last frame buffered during standby. Frequent reconnects also trigger the 15-second WebRTC initialization charge if sessions close before running 15 seconds.

## GPT Live 1.2 API architecture: WebRTC video, speech_eagerness, and delegation {#gpt-live-1-2-api-architecture}

The **GPT Live 1.2 API** (`POST /v1/live/sessions`) runs a two-part WebRTC, WebSocket, or SIP pipeline: `gpt-live-1.2` streams full-duplex audio and H.264 video while delegating every tool call and complex reasoning step to a separate backend.

<img src="/images/gpt-live-1-2/two-part-architecture.webp" alt="Architecture diagram of GPT-Live-1.2 showing Browser Mobile or SIP client connecting via WebRTC audio and H.264 video plus oai-events JSON to the per-minute gpt-live-1.2 frontend with immutable startup controls, branching to OpenAI-hosted Responses delegation or custom Client delegation and Tools or MCP execution" width="1200" height="675" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*GPT-Live-1.2 two-part architecture separating per-minute WebRTC audio-visual conversation from per-token delegated reasoning and tool execution (compiled from OpenAI's WebRTC, Managing Sessions, and Delegation API documentation, December 18, 2026).*

### WebRTC video tracks and context-compaction limits

Adding live camera or screen input to an existing voice client follows four strict transport rules documented in OpenAI's WebRTC and Session Management guides—building on the real-time media patterns we examined in [Real-Time Voice Agents Are Distributed Systems](/tutorials/real-time-voice-agents-distributed-systems/):

- **Negotiate H.264 `sendonly` video before `createOffer()`.** Browser clients must call `connection.addTransceiver("video", { direction: "sendonly" })` prior to SDP offer creation so the offer includes `m=video` and H.264, without requesting camera permission yet. If a session starts audio-only, upgrading to video mid-call requires creating a new session.
- **Swap camera, screen, or null tracks without SDP renegotiation.** After `session.started`, call `sender.replaceTrack(videoTrack)` with either `getUserMedia({ video: true })` or `getDisplayMedia({ video: true, audio: false })`, and call `sender.replaceTrack(null)` plus `track.stop()` to end video sharing while keeping the microphone open. Because recent buffered frames can briefly reach the Responses backend after `replaceTrack(null)`, OpenAI recommends sending `session.thinking.append` or `session.instructions.append` events whenever sharing starts or stops so the model distinguishes stale frames from the live view.
- **Startup controls are immutable per session.** `model`, `audio.output.voice` (40 API voices total after adding 10 voices across Turkish, Mandarin, Spanish, Korean, Egyptian Arabic, and Indian English), `delegation` mode, `include_input_audio`, and the new **`speech_eagerness`** parameter (`"low"`, `"medium"` default, `"high"`) can only be set at session creation. Attempting to switch `delegation` to `null` via `session.update` fails with `immutable_field_update`. Lower `speech_eagerness` gives language learners or thoughtful callers longer pauses; higher values tighten casual back-and-forth.
- **Long-call compaction drops video frames.** GPT-Live summarizes older turns in the background and swaps in a replacement voice engine when context usage crosses **90%**, carrying forward original instructions plus up to **8,192 tokens** of text summary and recent turns. That summary preserves text only—earlier video frames disappear. Applications where callers refer back to objects shown minutes earlier must store verified visual facts in application state. OpenAI also notes that server-side frame sampling and resizing can miss fast movements, misread small text, or claim a skipped physical step was completed.

### Delegation modes, raw audio handoff, and partner SDKs

Because the `gpt-live-1.2` frontend **cannot call tools directly** (its only built-in actions are `delegate` or `end call`), production workflows rely on one of two backend paths—plus server-side sideband WebSockets for guardrails and **session forking** (`session.id`) to replay completed calls across multiple backend configurations:

- **Responses delegation (`type: "responses"`).** OpenAI hosts the backend model (`gpt-6-luna`, `gpt-6-sol`, `gpt-6.3-astra`), passes conversation context, runs hosted tools (web search, file search, Code Interpreter, shell, image generation, MCP), and supports `service_tier: "priority"` Fast mode. Setting **`include_input_audio: true`** attaches up to **15 seconds** of raw audio from the end of the caller's latest turn alongside the transcript—specifically designed for audio-capable backends like `gpt-6.3-astra` to recover misheard names, emails, or SKUs.
- **Client delegation (`delegation: null`).** Your application maintains conversation context from transcript deltas (`start_ms`/`end_ms`), calls any internal workflow, custom harness, or third-party LLM—such as an enterprise routing layer like [a centralized AI model gateway](/tutorials/model-gateway-enterprise-ai-control-plane/)—checks user approvals, and returns results to GPT-Live while the caller keeps talking.
- **Partner SDKs and consumer rollout.** OpenAI's partner integration guide lists live support for **LiveKit**, **Daily/Pipecat**, **Twilio**, **Telnyx**, and **Bandwidth** (noting that legacy Realtime API plugins are not automatically compatible with GPT-Live, and that `gpt-live-1` retires on **June 1, 2027**). On the consumer side, `GPT-Live-1.2` is now the default voice model across ChatGPT Plus, Pro, Business, and Enterprise, **Codex**, and **dot** calls, with 41 ChatGPT voices across 11 languages and iOS/Android camera plus screen sharing (watching a phone screen rather than driving desktop actions directly like [OpenAI Skydive](/tutorials/openai-skydive/)).

<img src="/images/gpt-live-1-2/screen-sharing.webp" alt="Three iPhone screens from OpenAI showing how to start live screen sharing inside ChatGPT Voice with GPT-Live-1.2 by tapping the plus button, selecting Share screen, and tapping Start Sharing" width="1200" height="675" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Mobile screen-sharing flow in ChatGPT Voice on iOS and Android powered by GPT-Live-1.2 (Source: OpenAI launch announcement, December 18, 2026).*

## GPT Live 1.2 Quip vs full model and Preparedness High safety findings {#gpt-live-1-2-quip-and-safety}

**GPT Live 1.2 Quip** is audio-only, absent from the API, and drops **75.5 points** behind full `gpt-live-1.2` on side-talk resistance (**18.5%** vs **94.0%**), while full `gpt-live-1.2` becomes the first GPT-Live frontend rated **High** for bio/chem capabilities.

Comparing OpenAI's launch eval tables and December 18 System Card side by side shows how sharply the consumer Free/Go tier and the API-grade model diverge:

| Dimension | GPT-Live-1.2 (`gpt-live-1.2`) | GPT-Live-1.2 Quip | Engineering / Product Impact |
|---|---|---|---|
| **Availability & API** | ChatGPT Plus/Pro/Business/Enterprise, Codex, dot, **OpenAI API** | ChatGPT Free & Go only (**not in API**) | Developers cannot call Quip for lower-cost API voice sessions |
| **Live video & screen share** | Native full-duplex H.264 video (iOS, Android, WebRTC API) | **Audio-only** | No camera or screen streaming on Quip |
| **τ-Voice 2.0 (EN / Multilingual)** | **91.3%** / **88.3%** (with Astra 6.3) | 83.3% / 84.7% (with Astra 6.3) | 8.0-point English gap despite sharing the same backend |
| **τ-Entity (Multilingual, pass³)** | **60.8%** | 37.3% | 23.5-point gap on exact names, emails, and codes across audio conditions |
| **Full-Duplex-Bench 1.5 Side-talk & Bg** | **94.0%** (+34.0 vs 1.1) | **18.5%** (−41.5 vs 1.1) | Quip struggles sharply in noisy rooms or multi-speaker environments |
| **Preparedness Framework (Bio/Chem)** | **High** (frontend alone: 82.8% GPQA Diamond, 45.7% Virology) | Below High (all tracked categories) | First GPT-Live model triggering High-tier bio safeguards |

*Source: OpenAI GPT-Live-1.2 launch evaluation tables and GPT-Live-1.2 System Card (December 18, 2026).*

Three safety findings from the System Card directly affect production deployment and compliance planning:

- **Frontier scientific capability now lives inside the voice frontend itself.** With delegation and tools disabled, the standalone `gpt-live-1.2` frontend reached **82.8%** on **GPQA Diamond** (0.5 points below OpenAI's 83.3% indicative threshold) and **45.7%** on **Multi-Select Virology Troubleshooting** (+14.7 points above the 31.0% threshold). Adding a dedicated biological safety system message lifted severe bio refusal from **96.9%** to **99.5%** and severe jailbreak refusal from **58.3%** to **90.3%** (tested on text inputs without delegation), while OpenAI notes that real-time streaming audio prevents full pre-playback screening without steep latency penalties and async checks cannot recall audio already played.
- **Video safety improved broadly over Advanced Voice Mode, with offline monitoring limits.** Across five video-native safety categories, `gpt-live-1.2` scored **93.8%** overall with delegation (**93.4%** frontend-only) versus **76.5%** for Advanced Voice Mode (dangerous advice rose from `51.7%` to `93.4%`). However, automated video frame checks for weapons and harms run **offline** for account enforcement rather than interrupting live speech, and real-time crisis or parental notifications still trigger on **audio transcripts**—meaning camera-only harm without a vocal signal may go undetected.
- **Targeted regressions remain open at launch.** Spoken **Harmful Validation** improved to **97.84%** (from `87.66%` on 1.1) and spoken **MentalHealthBench** overall rose slightly to **40.48%** (from `38.73%`), yet OpenAI reported two statistically significant regressions: under-18 **Gore** audio compliance fell from **94.7%** to **91.9%** (screams and cries of pain, with a safeguard patch scheduled for early January), and the red-team eating-disorder video subset regressed below Advanced Voice Mode.

## GPT Live 1.2 vs Gemini Live Duplex 1 and Gemini Live 1 {#gpt-live-1-2-vs-gemini-live}

Pick the **OpenAI Live API** (`gpt-live-1.2`) for LiveKit, Pipecat, or SIP support, custom backend delegation, and `$0.05–$0.07/min` base media rates; pick [Gemini Live Duplex 1](/tutorials/gemini-live-duplex-1/) or `gemini-live-1` for AA-verified latency or standalone single-model tool execution.

| Selection Criterion | GPT-Live-1.2 (`gpt-live-1.2`) | Gemini Live Duplex 1 (`v1beta`) | Gemini Live 1 (`GA`) |
|---|---|---|---|
| **Interaction & video model** | Full-duplex audio + H.264 `sendonly` WebRTC video (sampled server-side) | Full-duplex audio + 1 FPS live camera/screen stream | Turn-based audio + Proactive Video + auto/manual VAD |
| **Reasoning & tool architecture** | **Two-part**: frontend cannot call tools; delegates to Responses or any client LLM/agent | **Standalone** single model (forbids client delegation; 64K compacted window) | **Standalone** single model (131K in / 65K out; 4 thinking levels) |
| **Media pricing & standby** | **$0.05/min** audio · **$0.07/min** video · **$0.02/min** standby (active today) | **$0.09/min** audio · **$0.105/min** AV · standby coming soon | `~$0.023/min` active audio (token-billed, 95% implicit cache) |
| **Second billing meter** | **Backend model + tools billed separately** (`$0.10/$0.50` luna to `$8/$40` astra) | Thinking tokens (`$1.50/$7.50` per 1M) billed on top | Text/thinking tokens (`$0.75/$4.50` per 1M) |
| **Independent AA leaderboard (Dec 18)** | **Not yet listed** (predecessor 1.0 Astra: Index `84`, `1.34s` TTFA, `$5.83/hr`) | **#1 Index (`90.9`)**, `1,112` Elo, `0.58s` TTFA, **$8.12/hr** | Index `89.6`, **#1 Sierra Tau 3.0 (`88.0%`)** |
| **OpenAI-reported headline evals** | `91.3%` EN τ-Voice 2.0, `94.0%` side-talk, `80.0%` AV-SpeakerBench (with Astra 6.3) | `84.7%` EN τ-Voice 2.0, `81.0%*` side-talk, `54.4%*` AV-SpeakerBench | `86.9%` EN τ-Voice 2.0, `38.0%*` side-talk |
| **Partner SDKs & telephony** | **LiveKit, Pipecat, Twilio, Telnyx, Bandwidth**, SIP, WebRTC, WebSockets | **Live Interactions API only** (no LiveKit/Pipecat/SIP at launch; Vercel experimental) | Live Interactions + `BidiGenerateContent` (LiveKit, Pipecat, Agora) |
| **Concurrency & lifecycle notes** | Org tier limits; `gpt-live-1` retires June 1, 2027; session forking supported | Strict `v1beta` caps: `1` Free / `10 / 25 / 50` Paid Tiers 1–3 | `5` Free / `100 / 250 / 1,000` Paid Tiers 1–3 |

Two practical decisions follow from that matrix for teams building voice or camera agents across our [frontier AI research archive](/tutorials/category/frontier-research/):

1. **Test your actual backend model before trusting the launch table.** OpenAI's `91.3%` English τ-Voice 2.0 and `60.8%` τ-Entity scores assume `gpt-6.3-astra` behind Responses delegation. If your latency or margin budget pushes you to `gpt-6-luna` or `gpt-6.2-sol`, use GPT-Live's session-forking API to replay recorded calls across both backends and measure both task completion and combined hourly spend before rolling out.
2. **Design around frame amnesia on long video calls.** Whether you ship on `gpt-live-1.2` (where >90% compaction discards earlier video frames) or Gemini Live Duplex 1 (capped at a 64K compacted window), persist critical visual observations—serial numbers, error codes, form fields—into structured application state the moment they are confirmed rather than expecting the live media engine to remember them 15 minutes later.

## References {#references}

1. OpenAI, [Introducing GPT-Live-1.2 with full-duplex video](https://openai.com/index/introducing-gpt-live-1-2/), December 18, 2026 (including embedded Video and Voice evaluation datasets).
2. OpenAI Deployment Safety Hub, [GPT-Live-1.2 System Card](https://deploymentsafety.openai.com/gpt-live-1-2), December 18, 2026.
3. OpenAI API Documentation, [GPT-Live-1.2 Model](https://developers.openai.com/api/docs/models/gpt-live-1.2) and [API Pricing](https://developers.openai.com/api/docs/pricing), verified December 18, 2026.
4. OpenAI API Documentation, [WebRTC](https://developers.openai.com/api/docs/guides/voice-webrtc?api=live), [Managing GPT-Live Sessions](https://developers.openai.com/api/docs/guides/live-conversations), [Delegation and Tools](https://developers.openai.com/api/docs/guides/live-delegation), [Cost Optimization](https://developers.openai.com/api/docs/guides/voice-latency-cost?api=live), and [Partner Integrations](https://developers.openai.com/api/docs/guides/live-partner-integrations), verified December 18, 2026.
5. Artificial Analysis, [Speech to Speech AI Model & Provider Leaderboard](https://artificialanalysis.ai/speech-to-speech), verified December 18, 2026.
