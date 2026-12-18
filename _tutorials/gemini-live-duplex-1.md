---
layout: article-sky
article_variant: research-review
lang: en
title: "Gemini Live Duplex 1 Benchmarks, $8.12/hr Pricing, and WebRTC Limits vs Live 1"
seo_title: "Gemini Live Duplex 1 Benchmarks, Pricing & WebRTC Limits"
description: "Gemini Live Duplex 1 benchmark and API audit: #1 Speech Index (90.9), #5 on Tau 3.0 (82.0%), $8.12/hr AA cost, $0.09/min billing, and WebRTC limits."
keywords: "gemini live duplex 1, gemini live duplex 1 features, gemini live api models, gemini live api free tier"
tags: [google, gemini, voice-agents, benchmarks, webrtc]
categories: [frontier-research]
permalink: /tutorials/gemini-live-duplex-1/
thumbnail: "/images/gemini-live-duplex-1/cover.jpg"
og_image: "/images/gemini-live-duplex-1/cover.jpg"
date: 2026-12-18
last_modified_at: 2026-12-18
author_name: "AgentsPulse Editorial Team"
cover_alt: "Google DeepMind launch graphic reading Introducing Gemini Live 1 and Gemini Live Duplex 1"
cover_width: 1408
cover_height: 792
zoomable_images: true
review_eyebrow: "Benchmark, pricing & architecture audit"
research_scope: "Google Keyword launch post (Dec 16, 2026) · DeepMind Gemini Live Duplex 1 Model Card & 7-page Evaluation PDF (Dec 16, 2026) · LiveAV-Bench 28-page technical report (Dec 16, 2026) · Google AI Studio Live Interactions API, Duplex, Gemini Live 1, and Rate Limits docs · Artificial Analysis Speech-to-Speech leaderboard and Vercel AI Gateway changelog, verified December 18, 2026"
scope_note: "We did not run private live audio-visual benchmark harnesses against the v1beta endpoint. Independent performance, latency, and hourly cost figures come directly from Artificial Analysis's live Speech-to-Speech leaderboard (checked December 18, 2026) and Hume's VoiceEQ ratings; full-duplex audio-visual scores come from DeepMind's LiveAV-Bench paper (vendor-introduced benchmark). All pricing, concurrent-session quotas, and protocol constraints come verbatim from live Google AI Studio documentation."
dek: "Gemini Live Duplex 1 takes #1 on the Artificial Analysis Speech-to-Speech Index (90.9) and leads human preference at 1,112 Elo, yet it finishes fifth on Sierra Tau Voice 3.0 (82.0% vs Gemini Live 1's 88.0%), costs $8.12/hr on Artificial Analysis's standardized benchmark (~2x Gemini 4 Live and Phonic 1.1), caps paid concurrency at 10–50 sessions, and breaks compatibility with BidiGenerateContent and partner SDKs."
key_takeaways:
  - "Gemini Live Duplex 1 (Medium) ranks #1 on the Artificial Analysis Speech-to-Speech Index (90.9) and leads Speech Agent Arena preference at 1,112 Elo (±28), but trails Phonic 1.1 (87.1%) and sibling Gemini Live 1 (86.9%) on Tau-Voice 2.0 (84.7%) and places fifth on Sierra Tau Voice 3.0 (82.0% vs Gemini Live 1's 88.0%)."
  - "On Artificial Analysis's 40-question Big Bench Audio hourly cost benchmark, Gemini Live Duplex 1 is the priciest top voice model at $8.12/hr—nearly 2x Gemini 4 Live ($4.15) and Phonic 1.1 ($4.20)—because it bills $0.09/min audio ($0.105/min with 1 FPS video) continuously including silence plus separate thinking tokens ($1.50/$7.50 per 1M)."
  - "DeepMind's LiveAV-Bench paper (861 tapes) shows Duplex 1 dominating overlapping speech (97.0 on backchannels, 86.0 ignoring side talk) while finishing last among four tested models on mid-sentence pause patience (62.0) and barge-in stop speed (64.0, 1.11s median vs Gemini Live 1's 0.24s)."
  - "The v1beta model runs exclusively on the new Live Interactions API (WebRTC or WebSocket with mandatory 100–500 ms zero-PCM keepalive), enforces store: false, rejects minimal thinking and mid-session text turns, and is incompatible with LiveKit, Pipecat, Agora, and other BidiGenerateContent partner plugins."
  - "Concurrency caps are 10x to 20x tighter than GA Gemini Live 1: 1 concurrent session and 5 requests/day on the Free tier (which uses data to improve Google products) and 10 / 25 / 50 concurrent sessions across Paid Tiers 1–3, versus 100 / 250 / 1,000 for Gemini Live 1."
article_toc:
  - id: "gemini-live-duplex-1-benchmarks"
    label: "Speech Index & Tau 3.0 Benchmarks"
  - id: "gemini-live-duplex-1-features-liveav-bench"
    label: "Full-Duplex Features & LiveAV-Bench"
  - id: "gemini-live-duplex-1-pricing-free-tier"
    label: "Pricing, $8.12/hr Math & Free Tier"
  - id: "live-interactions-api-architecture"
    label: "Live Interactions WebRTC & Limits"
  - id: "gemini-live-api-models-compared"
    label: "Duplex 1 vs Live 1 vs Gemini 4 Live"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/gemini-4-live-benchmarks/"
    title: "Gemini 4 Live Benchmarks, API Architecture and Pricing vs Phonic and GPT-Live-1"
    description: "Predecessor voice baseline ($0.023/min active audio, 0.39s TTFA, BidiGenerateContent WebSocket) now succeeded by Gemini Live 1."
  - url: "/tutorials/real-time-voice-agents-distributed-systems/"
    title: "Real-Time Voice Agents Are Distributed Systems"
    description: "WebRTC media transport, acoustic echo cancellation, barge-in buffers, and state handoffs for production voice stacks."
  - url: "/tutorials/gemini-4-hydrogen-benchmarks/"
    title: "Gemini 4 Hydrogen Benchmarks: Scores, Cost per Task and Which Thinking Level to Use"
    description: "Performance and thinking-level tradeoffs for the fast Gemini 4 model supplying extended capabilities to Gemini Live Duplex 1."
---

**Gemini Live Duplex 1** (`gemini-live-duplex-1`) takes first place on the Artificial Analysis Speech-to-Speech Index (**90.9**) and leads blind human preference at **1,112 Elo**, yet independent cost and agentic-task tables reverse the headline for production voice teams. Released on December 16, 2026 by Google DeepMind alongside turn-based sibling **Gemini Live 1** (`gemini-live-1`), Duplex 1 runs on a continuous full-duplex audio-visual timeline so it sees 1 FPS video, listens through backchannels, and talks simultaneously—at an Artificial Analysis standardized cost of **$8.12 per hour** (the highest among top-nine evaluated speech models) and a fifth-place **82.0%** Pass@1 finish on Sierra Tau Voice 3.0, six points behind Gemini Live 1 (**88.0%**).

Reading DeepMind's seven-page evaluation dossier, the 28-page LiveAV-Bench technical report, and live Google AI Studio documentation exposes four deployment constraints that determine whether to adopt Duplex 1 or stay on Gemini Live 1. First, two-meter billing charges **$0.09/min** for audio (**$0.105/min** with video) every second a session stays open—including silence—on top of thinking tokens, while standby pricing (`$0.02/min`) remains unlaunched. Second, LiveAV-Bench Section 3.4 shows full-duplex streaming trading off turn-boundary control: Duplex 1 finishes last among four tested models on mid-sentence pause patience (`62.0`) and barge-in stop speed (`1.11s` median vs `0.24s` on Gemini Live 1). Third, `v1beta` concurrency caps sit 10x to 20x below GA Gemini Live 1 (`1` session / `5` RPD on Free; `10 / 25 / 50` across Paid Tiers 1–3). Fourth, Duplex 1 drops `BidiGenerateContent` for the new **Live Interactions API**, leaving LiveKit, Pipecat, Agora, and other partner plugins unsupported at launch.

## Gemini Live Duplex 1 benchmarks: Speech Index #1 vs Tau 3.0 #5 {#gemini-live-duplex-1-benchmarks}

**Gemini Live Duplex 1** scores **90.9** (#1 overall) on the Artificial Analysis Speech-to-Speech Index v2.1 at default `medium` thinking effort, driven by a 68-point human-preference Elo lead over Phonic 1.1 (**1,112** vs **1,044**), while trailing both Phonic 1.1 and **Gemini Live 1** on structured voice tool-use accuracy across Tau-Voice 2.0 and Sierra Tau Voice 3.0.

Cross-checking DeepMind's December 2026 evaluation table against Artificial Analysis's live leaderboard (verified December 18, 2026, where top-line index scores round to whole integers) shows how sharply conversational naturalness and structured task execution diverge across the current speech-to-speech field:

| Model (eval effort) | AA S2S Index v2.1 | Arena Elo | Arena Task Success | Big Bench Audio | Tau-Voice 2.0 (EN) | Sierra Tau 3.0 | BBA TTFA (s) | AA Cost / Hr |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Gemini Live Duplex 1 (Medium)** | **90.9** (`91`) | **1,112 ±28** | 94.7% | 98.3% | 84.7% | 82.0% (#5) | 0.58s | **$8.12** |
| **Phonic 1.1 (High)** | 90.2 (`90`) | 1,044 | 93.2% | 99.5% | **87.1%** | 87.3% | 0.80s | $4.20 |
| **Gemini Live 1 (High)** | 89.6 | 1,028 | **95.8%** | 96.9% | 86.9% | **88.0% (#1)** | — | — |
| **Phonic 1 (High)** | 89.1 | 1,016 | 94.4% | 98.9% | 85.6% | 83.2% | — | — |
| **[Gemini 4 Live](/tutorials/gemini-4-live-benchmarks/) (High)** | 86.6 (`87`) | 1,020 | 90.7% | 97.9% | 79.3% | 79.2% | **0.41s** | $4.15 |
| **Grok Voice 3.0** | 85.5 (`86`) | 1,066 | 94.8% | 98.5% | 66.9% | — | 0.81s | $4.80 |
| **Realtime1-Mini** | 85.0 (`85`) | 1,005 | 82.6% | **99.7%** | 80.7% | — | 1.45s | **$1.20** |
| **GPT-Live-1 (Astra, Medium)** | 83.6 (`84`) | 962 | 89.6% | 90.1% | 80.4% | 79.9% | 1.34s | $5.83 |

*Sources: DeepMind Gemini Live Duplex 1 Evaluation PDF (Dec 2026; single-attempt pass@1, default medium effort for Duplex 1) and Artificial Analysis live Speech-to-Speech leaderboard (checked Dec 18, 2026, which also lists Muse Realtime Voice at index 87, 0.88s TTFA, and $1.41/hr). Artificial Analysis notes that GPT-Live-1 Astra runs with Sierra's default prompt instructing the voice model to hand task reasoning and tool calls to its backend model, whereas all other models use the standard caller and shared prompt alone.*

<img src="/images/gemini-live-duplex-1/aa-sts-table.webp" alt="Artificial Analysis Speech-to-Speech Index table showing Gemini Live Duplex 1 Medium at 90.9 overall and 1112 Arena Elo ahead of Phonic 1.1 at 90.2 and Gemini Live 1 High at 89.6, while Phonic 1.1 leads Tau 2.0 at 87.1 percent and Gemini Live 1 leads Task Success at 95.8 percent" width="1075" height="605" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Artificial Analysis Speech-to-Speech Index breakdown published by Google DeepMind (December 16, 2026). Gemini Live Duplex 1 claims #1 overall via its 1,112 Arena Elo margin, while Phonic 1.1 (87.1%) and Gemini Live 1 (86.9%) lead Tau-Voice 2.0 task completion.*

Three score splits matter when mapping these benchmarks to real workloads:

- **Voice naturalness and emotional robustness favor Duplex 1.** Beyond its `1,112` Arena Elo (+84 over Gemini Live 1 and +150 over GPT-Live-1), Duplex 1 ranks first on Hume's third-party human-rated **Real-World VoiceEQ** benchmark at **4.09 / 5.0**, ahead of Gemini Live 1 (`4.01`), Gemini 3.1 Flash Live (`3.93`), GPT-Live-1 (`3.93`), and GPT-Realtime-2 (`3.52`). On audio-only **Full-Duplex-Bench**, it reaches **92.7%** on Artificial Analysis's four-pillar suite (Pause `95.6%`, Turn `100%` at `0.81s`, Interruption `82.5%` at `1.05s`, Backchannel `92.9%` at `1.00s`) and **88.4%** on the four-task v1.5 average against GPT-Live-1's `80.1%`.
- **Multi-step customer-service tool accuracy favors Gemini Live 1 and Phonic 1.1.** On Tau-Voice 2.0 (450 English conversations), Duplex 1 resolves **84.7%** overall (Airline `82.7%`, Retail `80.0%`, Telecom `91.3%`)—beating [Gemini 4 Live](/tutorials/gemini-4-live-benchmarks/) by 5.4 points (`79.3%`), yet finishing behind Phonic 1.1 (`87.1%`), Gemini Live 1 (`86.9%`), and Phonic 1 (`85.6%`). On **Sierra Tau Voice 3.0**, the gap widens: Gemini Live 1 (`High`) takes first place at **88.0%**, followed by Ava Zero (`Max`, `87.3%`), Phonic 1.1 (`High`, `87.3%`), and Phonic 1 (`High`, `83.2%`), leaving Duplex 1 (`Medium`) fifth at **82.0%**.
- **TTFA latency is faster than Phonic and GPT-Live-1, slower than Gemini 4 Live.** On Big Bench Audio (`98.3%`, `983/1,000`), Duplex 1 averages **0.58s** Time to First Audio (`0.67s` median, `0.90s` p90)—faster than Phonic 1.1 (`0.80s`), Grok Voice 3.0 (`0.81s`), and GPT-Live-1 (`1.34s`), though `0.17s` behind Gemini 4 Live (`0.41s` on AA's live card).

DeepMind's Model Card also clarifies the shared architectural lineage behind those numbers: Gemini Live Duplex 1 is built primarily on **Gemini 3 Pro** with extended capabilities from [Gemini 4 Hydrogen](/tutorials/gemini-4-hydrogen-benchmarks/), carries a **January 2025** knowledge cutoff, and blocks bring-your-own-reasoning-model client delegation inside a live session.

<p><strong>Pairing voice streams with backend reasoning.</strong> Because Gemini Live Duplex 1 runs a fixed 64K session window and forbids client delegation, teams often offload post-call synthesis, long-document planning, or multi-model evaluation to text endpoints such as Gemini 4 Hydrogen or Gemini 4 Carbon—where routing across providers through a shared gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=gemini-live-duplex-1"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> avoids managing separate vendor accounts for non-realtime workloads.</p>

## Gemini Live Duplex 1 features and LiveAV-Bench trade-offs {#gemini-live-duplex-1-features-liveav-bench}

The core **Gemini Live Duplex 1 features**—continuous 200 ms audio ingestion, live 1 FPS camera or screen streaming, backchannel survival, and ambient speech filtering—lift its overall **LiveAV-Bench** score to **72.8** (+6.2 over Gemini Live 1 and +25.7 over GPT-Realtime-2.1), while exposing measurable regressions on mid-sentence pause patience (**62.0**) and barge-in stop speed (**64.0**, **1.11s** median stop).

Google DeepMind introduced **LiveAV-Bench** alongside Duplex 1 to evaluate full-duplex audio and live video simultaneously across **861 real camera and screen tapes** (`16.4` hours, `1,944` scored moments, `13` scenarios; its LLM judge agrees with human raters on `78.6%` of judgments versus `79.8%` inter-rater agreement). Both Gemini models ran at `thinking_level=medium`, with Gemini Live 1 using Proactive Video (`PV`):

| LiveAV-Bench metric (0–100, higher is better) | Gemini Live Duplex 1 | Gemini Live 1 (PV) | Qwen3.8-Omni | GPT-Realtime-2.1 |
|---|---:|---:|---:|---:|
| **LiveAV Index (Overall)** | **72.8** `[71.0, 74.6]` | 66.6 `[65.0, 68.1]` | 47.6 `[46.2, 48.9]` | 47.1 `[45.9, 48.3]` |
| **Natural (40% weight)** | **75.2** | 60.2 | 44.9 | 48.7 |
| — Keeps going through backchannel | **97.0** | 53.6 | 19.3 | 35.7 |
| — Ignores non-addressed speech | **86.0** | 39.3 | 0.0 | 8.4 |
| — Stays quiet (open-floor distractors) | **66.9** | 40.9 | 38.3 | 14.0 |
| — Lets you finish (0.7–3.7s pauses) | 62.0 | 67.8 | 77.7 | **91.7** |
| — Yields to barge-in (median stop) | 64.0 (`1.11s`) | **99.7** (`0.24s`) | 89.3 (`0.75s`) | 93.4 (`0.36s`) |
| **Smart (40% weight)** | 62.3 | **63.7** (stat. tie) | 45.4 | 51.0 |
| — Visual answers / Abstains unseen | 72.7 / 85.0 | **77.2** / **91.4** | 53.9 / 82.0 | 60.8 / **91.4** |
| — Proactive visual call-outs | **29.3** | 22.7 | 0.4 | 0.7 |
| **Fast (20% weight; median / p90 TTFA)** | **93.2** (`0.6s / 1.0s`) | 88.7 (`0.8s / 1.2s`) | 58.4 (`1.6s / 2.4s`) | 37.6 (`2.2s / 4.1s`) |

*Source: Google DeepMind LiveAV-Bench technical report (Dec 16, 2026), Table 4 and Section 3.4 / Figure 4 (vendor-introduced benchmark; 95% source-recording bootstrap CIs across 542 source videos). DeepMind's launch blog chart also reports Gemini 4 Live at 62.3 overall (56.8 Natural, 60.9 Smart, 78.3 Fast).*

<img src="/images/gemini-live-duplex-1/liveav-bench.webp" alt="Grouped bar chart of LiveAV-Bench scores comparing Gemini Live Duplex 1, Gemini Live 1, Gemini 4 Live, Qwen3.8-Omni, and GPT-Realtime-2.1 across Overall Index, Natural turn-taking, Smart VQA and proactivity, and Fast response latency" width="1200" height="675" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*LiveAV-Bench four-pillar scores at medium thinking effort (Google DeepMind, December 16, 2026). Duplex 1 pulls 15 points ahead of Gemini Live 1 on Natural turn-taking (75.2 vs 60.2), while Gemini Live 1 matches it statistically on Smart visual accuracy (63.7 vs 62.3).*

Section 3.4 of the LiveAV-Bench paper breaks down how full-duplex timing splits into concrete gains and regressions:

- **Overlapping speech is the decisive win.** Saying "yeah" or "mm-hmm" mid-explanation barely dents Duplex 1 (`97.0`), whereas turn-based APIs repeatedly abort or restart (`53.6` on Gemini Live 1, `35.7` on GPT-Realtime-2.1, `19.3` on Qwen3.8-Omni). Side conversations and TV chatter while the model speaks show an even wider gulf (`86.0` vs `39.3`, `8.4`, and `0.0`).
- **Turn-boundary patience and hard barge-in stops favor turn-based pipelines.** Because Duplex 1 responds aggressively (`0.6s` median TTFA) and yields acoustically without a server-side audio buffer flush, it cuts into 0.7–3.7s user pauses more often than turn-based rivals (`62.0` vs GPT-Realtime-2.1's `91.7` at `2.2s` median TTFA) and takes `1.11s` median to stop on a barge-in (`64.0`), compared with `0.24s` (`99.7`) on Gemini Live 1's server-flushed stream.
- **Proactive visual reactions remain brittle across every tested model.** Duplex 1 leads Proactivity at just **29.3** (vs `22.7` on Gemini Live 1 and `<1` on turn-based third-party APIs without proactive triggers). Both Gemini models hit `66.7` on quiet-floor call-outs, then collapse to `20.8–22.9` while the model is speaking (`1.7–11.9` on mid-answer visual steering) and `0.0–8.8` while the user speaks. On pure reactive visual Q&A (`77.2` vs `72.7`) and unanswerable abstention (`91.4` vs `85.0`), Gemini Live 1 slightly edges out Duplex 1.

Unlike OpenAI's desktop-control assistant covered in [our OpenAI Skydive analysis](/tutorials/openai-skydive/), Duplex 1 watches a shared screen or camera at 1 FPS to talk and call declared tools rather than driving mouse clicks and keyboard events directly.

## Gemini Live Duplex 1 pricing and Gemini Live API free tier limits {#gemini-live-duplex-1-pricing-free-tier}

**Gemini Live Duplex 1** replaces per-token audio pricing with a two-meter model—**$0.09 per minute** for audio (**$0.105/min** with 1 FPS video), billed every second the connection stays open including silence, plus separate thinking tokens (**$1.50** input / **$7.50** output per 1M)—pushing its Artificial Analysis hourly cost to **$8.12/hr** and restricting the **Gemini Live API free tier** to **1 concurrent session** and **5 requests per day**.

| Billing & quota dimension | Gemini Live Duplex 1 (`v1beta`) | Gemini Live 1 (`GA`) | Cost / scale impact |
|---|---|---|---|
| **Paid audio rate** | **$0.09/min** (`$0.0015/s`, incl. silence) | `$3.00/1M` in (`$0.005/min`) + `$12.00/1M` out (`$0.018/min`) ≈ **$0.023/min** active | Duplex 1 base audio floor is ~3.9x higher per active minute and keeps metering during silence |
| **Paid audio + 1 FPS video** | **$0.105/min** (`$0.09` + `$0.015` video) | Active audio + `$1.00/1M` video (`~$0.015/min`) ≈ **$0.038/min** | 10-minute AV session starts at **$1.05** before thinking tokens |
| **Standby / minimum charge** | `$0.02/min` standby **coming soon**; **15s min** on empty WebRTC sessions (0s on WS) | Token-based only; no silent session-time meter | Open Duplex 1 tabs drain `$5.40/hr` (audio) or `$6.30/hr` (AV) until `interaction.complete` or 60s idle timeout |
| **Thinking & cache tokens** | `$1.50/1M` in (`$0.075/1M` implicit cache, 95% off); `$7.50/1M` out | `$0.75/1M` text in (`$0.0375` cached); `$4.50/1M` text out; `$0.15` audio / `$0.05` video cache | Thinking tokens bill on top of Duplex 1 session time; explicit caching unsupported on both |
| **AA Cost / Hr (40-Q BBA)** | **$8.12/hr** (#9 / priciest of top 9) | Not yet listed on AA live card (`Gemini 4 Live`: **$4.15/hr**) | ~2x Gemini 4 Live (`$4.15`) & Phonic 1.1 (`$4.20`); 5.8x Muse Realtime Voice (`$1.41`) |
| **Free tier limits & terms** | **1 concurrent**, `5` RPM, `65K` TPM, **5 RPD**; data **used to improve Google products** | **5 concurrent**, `5` RPM, `65K` TPM, **20 RPD**; data **used to improve Google products** | Free tier suits single-developer prototyping only; Paid tier does not train on traffic |
| **Paid concurrency (T1/T2/T3)** | **10 / 25 / 50** concurrent (`500` RPD at T1; Unlimited T2–T3) | **100 / 250 / 1,000** concurrent (`5K` RPD at T1; `15K` at T2) | Gemini Live 1 offers **10x–20x** higher concurrency at every billing tier |

*Source: Google AI Studio official pricing and rate-limits documentation for `gemini-live-duplex-1` and `gemini-live-1` (verified Dec 18, 2026) and Artificial Analysis Speech-to-Speech leaderboard (Dec 18, 2026). Google Search grounding shares 5,000 free requests/month across Gemini 3+ models, then bills $14 per 1,000 requests (1,500/day cap).*

Three cost traps stand out in Google's billing mechanics:

1. **Idle time bills at the active rate until standby ships.** A 10-minute audio-only Duplex 1 session has a `$0.90` floor (`$1.05` with 1 FPS video) before counting background reasoning or Google Search queries, and direct WebSocket keepalive silence counts as billable session time. Teams must explicitly invoke `interaction.complete` (`session.complete()`) when a user closes a drawer or finishes a task rather than relying on the 60-second `session_idle_timeout`.
2. **Concurrency caps block mass consumer rollouts on `v1beta`.** Even a Tier 3 paid project tops out at **50 simultaneous Duplex 1 calls** (returning `RESOURCE_EXHAUSTED` / HTTP 429 / WebSocket close `1011` once exceeded), a tight ceiling similar to Google's early [Genie 4 Interactions API](/tutorials/genie-4-api/) caps (`2 / 5 / 10` concurrent sessions) and far below Gemini Live 1's `1,000`-session Tier 3 cap.
3. **Free-tier privacy terms differ from Paid.** Google's pricing tables confirm that Free Tier requests on both Live models are **used to improve Google products**, while Paid Tier requests are not. Because Duplex 1 listens continuously and captures bystander audio or screen content, Google explicitly warns against always-on deployments and mandates end-user notice and consent.

## Live Interactions API architecture: WebRTC, WebSocket keepalive, and SDK gaps {#live-interactions-api-architecture}

**Gemini Live Duplex 1** runs exclusively on Google's new **Live Interactions API** (`/v1beta/interactions/{id}:webrtc` and `wss://generativelanguage.googleapis.com/v1beta/interactions/live`, requiring `google-genai >= 3.11.0` or `@google/genai >= 3.11.0`), rejecting `BidiGenerateContent`, enforcing `"store": false`, and requiring WebRTC or continuous 100–500 ms zero-PCM WebSocket keepalive loops.

<img src="/images/gemini-live-duplex-1/duplex-architecture.webp" alt="Google AI Studio architecture diagram contrasting Gemini Live 1 turn-based bidirectional channels with VAD and output.interrupted buffer flushes against Gemini Live Duplex 1 simultaneous full-duplex channels with 100 to 500 ms zero-PCM or RTP keepalive, 250 ms shallow playback buffers, 1 FPS vision track, and parallel async Gemini reasoning" width="1600" height="888" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Official Google AI Studio architecture diagram comparing turn-based `gemini-live-1` channels (top) with `gemini-live-duplex-1` simultaneous full-duplex streaming (bottom). Rendered faithfully from Google's published SVG in the Live API Duplex guide.*

Moving from turn-based voice stacks—whose transport and state-machine mechanics we detailed in [Real-Time Voice Agents Are Distributed Systems](/tutorials/real-time-voice-agents-distributed-systems/)—to Duplex 1 changes six concrete engineering details:

- **WebRTC is the practical default; raw WebSocket demands constant silence framing.** Over WebRTC, browsers negotiate SDP with an `"events"` DataChannel using interaction-scoped ephemeral `auth_tokens`, getting Opus RTP, adaptive jitter buffering, and hardware/OS acoustic echo cancellation (`echoCancellation: true`) automatically. Over direct WebSockets, backends must stream 16 kHz, 16-bit mono PCM continuously—injecting all-zero (`0x00`) chunks every **100 ms to 500 ms** (3,200 zero bytes per 100 ms) during pauses, mute, and tool execution. Sending `input.audio.stop` or halting audio stalls full-duplex inference and terminates the session after the **60-second `session_idle_timeout`**.
- **Shallow playback buffers (~250 ms) replace `output.interrupted`.** Duplex 1 streams 24 kHz audio faster than real time (`~2–3s` lead) and intentionally emits **no `output.interrupted` event**. Client audio queues deeper than ~250 ms create multi-second overlap lag when a user barges in, while hard-cutting playback on client-side VAD produces clipped, mechanical stops instead of the model's acoustic yield.
- **Overlapping transcripts require a Rolling Captions UI.** Because user backchannels and model speech arrive concurrently on `output.transcript.*`, Google's reference pattern keys active streams by `transcript_id` and `source` (`"user"` / `"model"`) inside a 3-row Rolling Captions buffer (splitting rows after `~900 ms` of intra-speaker silence or `~13` words) rather than alternating chat bubbles.
- **Strict input, video, and state limits.** Mid-session discrete text turns, static files, File API URIs, manual VAD, `"minimal"` thinking (`INVALID_ARGUMENT`; only `low`, `medium`, `high` work), voice replication (preset voices only, default `Fola`), translation mode, 8 kHz telephony/SIP, and Vertex AI are all unsupported. Video streams cap at **1 FPS** (640×360 camera; up to 1280 px 720p JPEG at quality 0.8 for screen share; DataChannel single payloads must stay under `~48 KiB` raw JPEG to fit WebRTC's 64 KiB SCTP limit, and frames above 1 FPS drop silently). Mandatory `"store": false` disables cross-session resumption; in-memory state survives up to 24 hours only while actively connected (individual stream legs drain up to 60 minutes via `interaction.requires_reconnection`).
- **Tool execution and steering remain best-effort.** Google advises keeping client tools under **15–20 seconds** with concise schemas; slow tools trigger repetitive filler speech or premature claims of results, declared tools can occasionally be delayed or skipped, and active tools continue running through barge-in with no server cancellation event. Backchannel and interruption frequencies can be nudged via four verbatim `system_instruction` blocks (`Model backchannel frequency: LOW/HIGH`, `Model interruption frequency: LOW/HIGH`), yet Google explicitly labels them **soft steering**—no strict `OFF` mode exists, and `Backchannel: LOW` can still emit mid-turn cues on long user monologues.
- **Third-party voice SDK compatibility is still missing.** Google's Live API partner compatibility notice explicitly states that **LiveKit, Pipecat by Daily, Agora, Stream Agents, Fishjam, Voximplant, and Firebase AI SDK** currently connect via `BidiGenerateContent` and **do not yet support `gemini-live-duplex-1` or the Live Interactions API**. Among third-party gateways, **Vercel AI Gateway** added `google/gemini-live-duplex-1` via `gateway.experimental_realtime` on launch week; teams on LiveKit or Pipecat must either stay on `gemini-live-1` or build directly against Google's Live Interactions SDK.

## Gemini Live API models compared: Duplex 1 vs Gemini Live 1 vs Gemini 4 Live {#gemini-live-api-models-compared}

Among Google's **Gemini Live API models**, choose **Gemini Live 1** (`gemini-live-1`, GA) for multilingual production voice agents, telephony, partner SDKs, and high-reliability tool calling (**88.0%** on Sierra Tau Voice 3.0, **100–1,000** paid concurrent sessions, `~$0.023/min` active audio), and reserve **Gemini Live Duplex 1** (`gemini-live-duplex-1`, `v1beta`) for English-first interactive screen co-working, live critique, and camera coaching where overlapping human-like flow justifies **$8.12/hr** and 10–50 concurrency caps.

<img src="/images/gemini-live-duplex-1/sierra-tau-3.webp" alt="Bar chart of Sierra Tau Voice 3.0 Overall Pass@1 scores showing Gemini Live 1 High first at 88.0 percent ahead of Ava Zero and Phonic 1.1 at 87.3 percent, while Gemini Live Duplex 1 Medium ranks fifth at 82.0 percent" width="1200" height="675" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Sierra Tau Voice 3.0 Pass@1 scores published by Google DeepMind (December 16, 2026). Gemini Live 1 (88.0%) outperforms Gemini Live Duplex 1 (82.0%) by 6.0 percentage points on grounded multi-turn voice tool tasks.*

| Decision criterion | Gemini Live Duplex 1 (`gemini-live-duplex-1`) | Gemini Live 1 (`gemini-live-1`) | Gemini 4 Live (`gemini-4-live`) |
|---|---|---|---|
| **Status & consumer rollout** | `v1beta` (AI Studio & Gemini API only) | **Stable GA** (also powers mobile Gemini App Live) | Stable GA (no announced shutdown date) |
| **Core interaction model** | Full-duplex overlapping AV stream on shared timeline | Turn-based dialogue + Proactive Video + auto/manual VAD | Turn-based dialogue + Proactive Video |
| **Languages & voices** | **English-optimized**; 2,000+ preset voices (no voice cloning) | **70+ languages**; 2,000+ voices; Tier 3 voice replication | **70+ languages**; 2,000+ voices; Tier 3 voice replication |
| **API & partner SDKs** | **Live Interactions API only** (no partner plugins yet; Vercel experimental) | Live Interactions **and** `BidiGenerateContent` (LiveKit, Pipecat, Agora, etc.) | `BidiGenerateContent` WebSocket only |
| **Context & thinking levels** | 64K compacted; `low / medium / high` (no `minimal`) | 131K in / 65K out; `minimal / low / medium / high` | `minimal / low / medium / high` |
| **Mid-session text & history** | No mid-session text; silent create-time seeding only | Mid-session text supported; silent seeding on Live Interactions (note: `BidiGenerateContent` drops `setup.history_config`) | Supports `BidiGenerateContent` `setup.history_config` & `role: "model"` turns |
| **Cost baseline (Paid)** | `$0.09/min` audio / `$0.105/min` AV (incl. silence) + thinking tokens (`$8.12/hr` AA) | `~$0.023/min` active audio + 95% implicit caching | `~$0.023/min` active audio (`$4.15/hr` AA), no implicit cache discount |
| **Paid concurrency (T1/T2/T3)** | `10 / 25 / 50` concurrent sessions | **`100 / 250 / 1,000`** concurrent sessions | Token-rate capped (no separate Duplex cap) |

Two practical migration notes apply across the rest of Google's [Gemini 4 model lineup](/tutorials/gemini-4-models/) and our broader [AI engineering tutorials archive](/tutorials/):

1. **Upgrading from Gemini 4 Live to Gemini Live 1 keeps your WebSocket client mostly intact, with three breaking exclusions.** Changing the model ID on `BidiGenerateContent` keeps existing WebSocket code, partner SDKs, and per-token pricing while adding 95% implicit caching and jumping Sierra Tau Voice 3.0 from `79.2%` to `88.0%`. However, `gemini-live-1` drops `setup.history_config`, `role: "model"` turns on `BidiGenerateContent`, and File API URIs (requiring inline base64 media or a move to Live Interactions silent seeding). Teams relying on `BidiGenerateContent` history seeding should stay on `gemini-4-live` until they migrate endpoints.
2. **Adopt Duplex 1 only when full-duplex overlap is the product.** If users think out loud over a live camera or shared IDE while giving brief "yeah/right" confirmations—and your app runs English sessions inside a browser WebRTC client under 50 concurrent users—Duplex 1 delivers conversational flow no turn-based API matches (`1,112` Elo, `97.0` backchannel score). For customer support, multilingual apps, telephony, or cost-sensitive voice agents, Gemini Live 1 or Phonic 1.1 delivers higher task completion at half the hourly spend.

## References {#references}

1. Google DeepMind (Slav Petrov, Tara Sainath), [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/), Google Keyword, December 16, 2026.
2. Google DeepMind, [Gemini Live Duplex 1 Model Card](https://deepmind.google/models/model-cards/gemini-live-duplex-1/) and [Evals & Methodology PDF](https://deepmind.google/models/evals-methodology/gemini-live-duplex-1/), December 16, 2026.
3. Camila Escobar et al. (Google DeepMind), [LiveAV-Bench: Evaluating Real-Time Audio-Visual Full-Duplex Assistants](https://storage.googleapis.com/gweb-uniblog-publish-prod/documents/liveav-bench__evaluating_real-time_audio-visual_full-duplex_assistants.pdf), December 16, 2026.
4. Google AI Studio Documentation, [Gemini Live Duplex 1](https://aistudio.google.com/docs/models/gemini-live-duplex-1), [Full-duplex audio and video with Duplex 1](https://aistudio.google.com/docs/live-api/duplex), and [Rate Limits](https://aistudio.google.com/docs/rate-limits), verified December 18, 2026.
5. Artificial Analysis, [Speech to Speech AI Model & Provider Leaderboard](https://artificialanalysis.ai/speech-to-speech), verified December 18, 2026.
