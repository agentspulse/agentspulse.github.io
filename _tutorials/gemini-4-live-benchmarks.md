---
layout: article-sky
article_variant: research-review
lang: en
title: "Gemini 4 Live Benchmarks, API Architecture and Pricing vs Phonic and GPT-Live-1"
seo_title: "Gemini 4 Live Benchmarks, API Architecture & Pricing"
description: "Gemini 4 Live benchmarks, pricing, and WebSocket architecture: 0.39s TTFA, 79.6% Tau Voice V2 vs Phonic 1.1 and GPT-Live-1, $0.023/min audio, migration."
keywords: "gemini 4 live, gemini live api, gemini live api pricing, gemini live api voices, gemini 4 live translate"
tags: [google, gemini, benchmarks, voice-agents, llm-pricing]
categories: [frontier-research]
permalink: /tutorials/gemini-4-live-benchmarks/
thumbnail: "/images/gemini-4-live-benchmarks/cover.jpg"
og_image: "/images/gemini-4-live-benchmarks/cover.jpg"
date: 2026-12-05
last_modified_at: 2026-12-05
author_name: "AgentsPulse Editorial Team"
cover_alt: "Google launch graphic reading Introducing Gemini 4 Live and Gemini 4 Live Translate"
cover_width: 1300
cover_height: 731
zoomable_images: true
review_eyebrow: "Benchmark & architecture review"
research_scope: "Google Keyword launch post, DeepMind Gemini 4 Audio Model Card and Evaluation PDF (Dec 2, 2026) · Google AI Studio Gemini 4 Live, Live API Capabilities, Thinking and Session Management docs, read Dec 5, 2026"
scope_note: "Evaluations come from Google DeepMind's published Artificial Analysis and streaming-video benchmark charts plus official API documentation; we did not run independent live audio benchmarks. Rival per-minute price comparisons are attributed to VentureBeat's launch-day analysis."
dek: "Gemini 4 Live cuts time to first audio to 0.39 seconds and merges fast voice and background reasoning onto one WebSocket endpoint at $0.023/min active audio. Yet Google's own charts show it trailing Phonic 1.1 by 7.5 points on Tau Voice V2, and enabling thinking_level changes client state tracking and tool rules."
key_takeaways:
  - "On Big Bench Audio, Gemini 4 Live (High) drops Time to First Audio to 0.39s—more than 3x faster than Gemini 3.8 Live (1.18s) and faster than Eleven Realtime v1 Max (0.57s) and Phonic 1 (0.61s), though behind Raon Speech Chat Krafton (0.04s)."
  - "On Tau Voice V2, Gemini 4 Live (High) jumps to 79.6% from 65.1% on Gemini 3.8 Live Extended Thinking, but still trails Phonic 1.1 (87.1%), Phonic 1 (85.6%), and GPT-Live-1 Astra Med (80.4%)."
  - "DeepMind's Model Card discloses that Gemini 4 Audio is primarily based on Gemini 3 Pro with extended capabilities from Gemini 4 Hydrogen, carrying a January 2025 knowledge cutoff."
  - "Paid active audio costs $0.005/min input and $0.018/min output (~$0.023/min combined), identical to Gemini 3.8 Live with higher paid-tier TPM limits; Free Tier requests are used to improve Google products."
  - "Enabling thinking_level (LOW, MEDIUM, HIGH) requires switching clients from turnComplete to server_content.interaction_status and making every function declaration NON_BLOCKING."
article_toc:
  - id: "gemini-4-live-benchmarks-latency-and-tau-voice-v2"
    label: "Latency & Tau Voice V2 Benchmarks"
  - id: "gemini-4-live-proactive-video-benchmarks"
    label: "Proactive Video Benchmarks"
  - id: "gemini-live-api-architecture-thinking-level"
    label: "Unified Endpoint & State Machine"
  - id: "gemini-live-api-pricing"
    label: "API Pricing & Free-Tier Terms"
  - id: "gemini-live-api-voices-vad-and-limits"
    label: "Voices, VAD & Session Limits"
  - id: "gemini-4-live-migration-and-model-choice"
    label: "3.8 Live Migration & Choice"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/gemini-4-models/"
    title: "Gemini 4 Models Compared"
    description: "How Argon, Carbon, Neon, and Hydrogen compare on Artificial Analysis scores and API pricing."
  - url: "/tutorials/gemini-4-hydrogen-benchmarks/"
    title: "Gemini 4 Hydrogen Benchmarks"
    description: "Score, cost, and thinking-level tradeoffs for the fast Gemini 4 model that supplies extended capabilities to Gemini 4 Audio."
  - url: "/tutorials/real-time-voice-agents-distributed-systems/"
    title: "Real-Time Voice Agents Are Distributed Systems"
    description: "Media transport, full-duplex inference, state handoffs, and evaluation for production voice stacks."
---
**Gemini 4 Live** (`gemini-4-live`) cuts Time to First Audio (TTFA) to **0.39 seconds**—more than three times faster than Gemini 3.8 Live—while collapsing Google's fast and extended-thinking voice endpoints onto one WebSocket connection at roughly **$0.023 per active audio minute**. Google DeepMind released the model on December 2, 2026 alongside **Gemini 4 Live Translate** across the Gemini Live API, Google AI Studio, Antigravity, Search Live, and the Gemini app.

The headline latency figure tells only part of the engineering story. Google's published Tau Voice V2 evaluation scores Gemini 4 Live (High) at **79.6%**, ahead of Gemini 3.8 Live Extended Thinking (65.1%) but behind voice-agent specialist Phonic 1.1 (**87.1%**) and narrowly below GPT-Live-1 Astra (**80.4%**). DeepMind's Model Card also discloses that Gemini 4 Audio is primarily built on **Gemini 3 Pro** with extended capabilities from [Gemini 4 Hydrogen](/tutorials/gemini-4-hydrogen-benchmarks/) and a **January 2025** knowledge cutoff, and turning on background reasoning (`thinking_level`) alters WebSocket turn tracking and rejects synchronous tool declarations.

## Gemini 4 Live benchmarks: latency and Tau Voice V2 vs Phonic and GPT-Live-1 {#gemini-4-live-benchmarks-latency-and-tau-voice-v2}

Gemini 4 Live (High) delivers a **0.39s** Time to First Audio on Big Bench Audio and **79.6%** accuracy on Tau Voice V2—beating every previous Gemini Live generation by more than 3x on startup latency and 14.5 percentage points on agentic task completion, while trailing Phonic 1.1 and GPT-Live-1 Astra on Tau Voice V2 reliability.

Across the 16 models in Google DeepMind's published Artificial Analysis TTFA chart (measured in seconds on Big Bench Audio, lower is better), Gemini 4 Live (High) places second overall behind Raon Speech Chat Krafton (0.04s) and ahead of every major commercial speech-to-speech API:

| Model | Big Bench Audio TTFA (s) | Tau Voice V2 Accuracy (%) | Notes from Google / AA Charts |
|---|---:|---:|---|
| Raon Speech Chat Krafton | 0.04 | — | Fastest raw TTFA on AA chart |
| **Gemini 4 Live (High)** | **0.39** | **79.6%** | >3x faster than 3.8 Live; +14.5 pp on Tau Voice V2 |
| Deepslate Opal | 0.44 | — | Lower Big Bench Audio reasoning (~85%) on scatter plot |
| Eleven Realtime v1 Max | 0.57 | — | Slower TTFA than Gemini 4 Live; high reasoning band |
| Phonic 1 | 0.61 | 85.6% | Phonic 1.1 (High) reaches 87.1% on Tau Voice V2 |
| Eleven Realtime v1 Mini | 0.62 | — | 0.23s slower to first audio than Gemini 4 Live |
| Gemini 2.5 Flash Dialog | 0.63 | — | Legacy Gemini dialog model; ~68% Big Bench reasoning |
| Qwen3.5 Omni Flash | 0.79 | — | Open-weight family omitted from scatter plot |
| GPT Realtime Mini (Oct '25) | 0.81 | — | OpenAI budget realtime tier |
| Grok Voice 3.0 | 0.81 | 66.9% | 12.7 pp behind Gemini 4 Live on Tau Voice V2 |
| Gemini 3.1 Flash Live (Minimal) | 0.96 | — | Synchronous tool calling only |
| Gemini 3.8 Live | 1.18 | — | Direct predecessor (fast endpoint) |
| GPT-Real-time-2.1 (High) | 1.21 | — | 3.1x slower TTFA than Gemini 4 Live |
| GPT-Live-1 Sol (Low) | 1.24 | 74.7% | 4.9 pp below Gemini 4 Live on Tau Voice V2 |
| GPT-Live-1 Astra (Med) | 1.34 | 80.4% | 0.8 pp above Gemini 4 Live, at 3.4x higher TTFA |
| Gemini 3.8 Live Extended Thinking | 1.35 | 65.1% | Direct predecessor (thinking endpoint; High) |

*Values read from Google DeepMind's December 2026 evaluation charts citing Artificial Analysis evaluations (pass@1, production checkpoints).*

<img src="/images/gemini-4-live-benchmarks/aa-time-to-first-audio.jpg" alt="Bar chart of Artificial Analysis Time to First Audio on Big Bench Audio showing Gemini 4 Live High at 0.39 seconds versus 1.18 seconds for Gemini 3.8 Live and 1.34 seconds for GPT-Live-1 Astra" width="1075" height="605" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Artificial Analysis Time to First Audio on Big Bench Audio (seconds, lower is better). Gemini 4 Live (High) drops from 1.18s on Gemini 3.8 Live and 1.35s on Gemini 3.8 Live Extended Thinking down to 0.39s. Chart by Google DeepMind.*

The latency drop is most pronounced when reasoning is turned on. Previously, moving from `gemini-3.8-live` (1.18s) to `gemini-3.8-live-extended-thinking` (1.35s) meant accepting more than a second of silence before audio started, comparable to GPT-Live-1 Astra (1.34s) and GPT-Real-time-2.1 (1.21s). Gemini 4 Live hits 0.39s even with `High` thinking configured because it starts speaking an immediate acknowledgment while background reasoning and tool calls run asynchronously.

<img src="/images/gemini-4-live-benchmarks/tau-voice-v2-accuracy.jpg" alt="Bar chart of Tau Voice V2 Accuracy reported by Artificial Analysis showing Phonic 1.1 at 87.1 percent, Phonic 1 at 85.6 percent, GPT-Live-1 Astra at 80.4 percent, and Gemini 4 Live High at 79.6 percent" width="1075" height="605" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Tau Voice V2 accuracy (higher is better, AA reported). Gemini 4 Live (High) closes much of the gap with OpenAI's GPT-Live-1 Astra (80.4%), but Phonic 1.1 (87.1%) and Phonic 1 (85.6%) retain a 6.0 to 7.5 percentage-point lead. Chart by Google DeepMind.*

The Tau Voice V2 spread clarifies the trade-off for production voice agents. If an agent handles high-stakes multi-step policy enforcement where a 7.5-point error-rate gap matters more than sub-400ms first audio, specialist models like Phonic 1.1 still score higher in Google's own benchmark table. Where Gemini 4 Live shifts the frontier is the speed-to-accuracy ratio: cutting TTFA to a third of GPT-Live-1 Astra's 1.34s while staying within 0.8 percentage points of its Tau Voice V2 score. For how the rest of Google's text and reasoning family stacks up on Artificial Analysis, see our [Gemini 4 models comparison](/tutorials/gemini-4-models/) and [GPT-6.2 benchmarks](/tutorials/gpt-6-2-benchmarks/).

<p><strong>Pairing voice loops with text models.</strong> Production voice stacks often route real-time audio through a native speech endpoint while offloading long-context summarization, ticket drafting, or post-call evaluation to standard Gemini 4 text models such as <code>gemini-4-hydrogen</code>, <code>gemini-4-neon</code>, or <code>gemini-4-carbon</code>. Teams running those companion text workloads across multiple providers can route them through a unified gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=gemini-4-live-benchmarks" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> as an option.</p>

## Gemini 4 Live proactive video benchmarks: OmniInteract and ProactiveVideoQA {#gemini-4-live-proactive-video-benchmarks}

With `proactive_video=True` enabled, Gemini 4 Live (High) scores **0.620** Global IA-QTF1 on OmniInteract and **49.8** PAUC@0.5 on ProactiveVideoQA—leading the streaming systems reported in both evaluations, subject to subset and synthesized-audio methodology limits documented by DeepMind.

Proactive video is off by default on `gemini-4-live`. When turned on alongside a live camera or screen stream via `send_realtime_input`, the model stays silent while frames pass by and initiates speech unprompted only when visual state changes warrant intervention—for example, Aira's prototype for blind and low-vision users calling out newly visible objects or dropped items in a camera feed. Enabling it requires `proactive_audio=True` (permanently active on `gemini-4-live`) and `turn_coverage` set to `TURN_INCLUDES_AUDIO_ACTIVITY_AND_ALL_VIDEO` (the default) or `TURN_INCLUDES_ALL_INPUT`.

<img src="/images/gemini-4-live-benchmarks/omniinteract-proactive-video.jpg" alt="OmniInteract benchmark chart showing Gemini 4 Live High scoring 0.620 Global IA-QTF1 versus 0.368 for MiniCPM-o 4.5, 0.363 for Aura, and 0.323 for Qwen3.5-Omni Flash RT" width="1200" height="675" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*OmniInteract streaming audio-visual interaction across 250 videos (1Q1A + 1QnA). Google evaluated Gemini 4 Live on the production API using the paper's protocol; competitor scores are quoted from the original OmniInteract paper (arXiv:2605.26485). Chart by Google DeepMind.*

<img src="/images/gemini-4-live-benchmarks/proactivevideoqa-benchmark.jpg" alt="ProactiveVideoQA benchmark chart showing Gemini 4 Live High scoring 49.8 PAUC at 0.5 versus 33.5 for TML-Interaction-Small and 31.9 for Higgs Realtime Duplex" width="1200" height="675" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*ProactiveVideoQA (PAUC@0.5) on the WEB and EGO subsets (82.7% of turns). Competitor figures are taken from their respective blog posts rather than re-run in the same harness. Chart by Google DeepMind.*

Two methodological details in DeepMind's evaluation PDF matter when reading these leads:
- **Subset coverage on ProactiveVideoQA**: Google evaluated only the WEB and EGO subsets (82.7% of full-dataset turns), omitting the remaining subsets due to compliance restrictions, and synthesized audio for the dataset's text prompts to simulate audio-visual streaming against the production API.
- **Unmatched evaluation runs and token cost**: On both benchmarks, rival scores are copied from the original paper or vendor blog posts rather than re-executed under identical streaming conditions. In production, Google's Capabilities guide warns that proactive video generation frequency scales with video frame rate and increases token usage—so frame sampling rates directly govern monthly bills.

## Gemini Live API architecture: unified thinking_level and breaking state-machine changes {#gemini-live-api-architecture-thinking-level}

`gemini-4-live` merges fast conversational dialogue and background reasoning onto one WebSocket endpoint (`BidiGenerateContent`), controlled by `thinking_level`, while relying on a **Gemini 3 Pro** base with extended capabilities from **Gemini 4 Hydrogen** and a **January 2025** knowledge cutoff.

Switching `thinking_level` from default/`MINIMAL` to `LOW`, `MEDIUM`, or `HIGH` changes how turns terminate and which tool contracts the server accepts:

| Capability / Behavior | Fast Default Mode (`MINIMAL` or omitted) | Deeper Thinking Mode (`LOW`, `MEDIUM`, `HIGH`) |
|---|---|---|
| Endpoint & model string | `gemini-4-live` (`v1beta` WebSocket) | `gemini-4-live` (`v1beta` WebSocket) |
| Unsupported thinking params | `thinking_budget`, `XHIGH` | `thinking_budget`, `XHIGH` (`include_thoughts` supported) |
| Turn-completion signal | `turnComplete: true` marks session idle | `turnComplete: true` ends one utterance; must track `server_content.interaction_status` (`IN_PROGRESS` vs `IDLE`) |
| Conversational fillers | Responds directly without background fillers | Speaks intermediate updates while reasoning/calling tools in background |
| Tool calling contract | Both `NON_BLOCKING` (default) and `BLOCKING` | `NON_BLOCKING` only; `BLOCKING` calls return an error |
| Function response scheduling | `SILENT`, `WHEN_IDLE`, `INTERRUPT` supported | Not supported; returns an error |
| Mid-session context updates | `send_context_update` supported | `send_context_update` supported |

*Compiled from Google AI Studio's Gemini 4 Live model doc and Thinking in the Live API guide (read December 5, 2026).*

### Gemini Live API `turnComplete` vs `interaction_status` in deeper thinking mode

In a standard voice session, clients switch microphone and UI state back to listening as soon as `serverContent.turnComplete: true` arrives. In Gemini 4 Live's `LOW`/`MEDIUM`/`HIGH` modes, the model emits an immediate spoken filler (such as *"Checking flight options now"*) accompanied by `turnComplete: true` **and** `interactionStatus: "IN_PROGRESS"`. Tool calls then arrive while `interactionStatus` remains `IN_PROGRESS`; only after the final spoken answer completes does the server send `interactionStatus: "IDLE"`. Any client that still treats `turnComplete: true` as session idle will prematurely reset UI state or cut across an active tool loop—one of the core state-handoff failure modes we covered in [Real-Time Voice Agents Are Distributed Systems](/tutorials/real-time-voice-agents-distributed-systems/).

```python
async for message in session.receive():
    status = (
        message.server_content.interaction_status
        if message.server_content
        else None
    )
    if status == types.InteractionStatus.IN_PROGRESS:
        set_ui_state("thinking")
    elif status == types.InteractionStatus.IDLE:
        set_ui_state("listening")
```

### Mid-session `send_context_update` and base-model lineage

`gemini-4-live` introduces `send_context_update` (`BidiGenerateContentContextUpdate`), letting servers override `system_instruction` or replace/clear active `tools` (passing `tools=[]` to strip them) without tearing down the WebSocket connection. Because both fields live in the model preamble, Google recommends using `send_context_update` only when workflow stages genuinely change, and appending lightweight background state via `send_client_content` with `turn_complete=False`.

One detail absent from the launch blog appears in Google DeepMind's official Gemini 4 Audio Model Card: *Gemini 4 Audio is primarily based on Gemini 3 Pro, with extended capabilities from Gemini 4 Hydrogen*, with a **January 2025** knowledge cutoff. Applications that need post-2025 facts inside voice turns must wire up Google Search grounding or external tools—and for deterministic yes/no routing or rubric checks outside the audio loop, a dedicated classifier like the [Gemini Decisions API](/tutorials/gemini-decisions-api/) avoids paying audio-output token rates.

## Gemini Live API pricing: per-minute audio cost and free-tier terms {#gemini-live-api-pricing}

Paid-tier `gemini-4-live` keeps token rates identical to Gemini 3.8 Live—**$0.005/min** for audio input and **$0.018/min** for audio output, or roughly **$0.023 per combined active audio minute**—while raising paid-tier tokens-per-minute (TPM) limits and keeping Free Tier traffic eligible to improve Google products.

| Billing Dimension | Free Tier | Paid Tier (USD) | Notes & Caveats |
|---|---|---|---|
| Text input | Free | $0.75 / 1M tokens | System prompts, client text turns, tool outputs |
| Audio input | Free | $3.00 / 1M tokens (~$0.005/min) | 16kHz 16-bit PCM; tokenized at fixed rate per second |
| Image / video input | Free | $1.00 / 1M tokens (~$0.002/min) | Frame token allocation varies with `mediaResolution` |
| Text output (incl. thinking) | Free | $4.50 / 1M tokens | Includes internal thinking tokens |
| Audio output (incl. thinking) | Free | $12.00 / 1M tokens (~$0.018/min) | 24kHz PCM native audio |
| Google Search grounding | Supported | 5,000 free req/mo, then $14 / 1,000 req | Shared across Gemini 3+ models; 1,500 req/day cap; 1 turn may trigger multiple queries |
| Used to improve Google products | **Yes** | **No** | Disqualifies Free Tier for confidential enterprise audio |

*Source: Google AI Studio Gemini 4 Live pricing documentation (December 2026).*

In its launch-day cost breakdown, VentureBeat noted that the ~$0.023/min combined active audio rate undercuts ElevenLabs by at least 3.5x and flagship speech-to-speech offerings from OpenAI, Phonic AI, and xAI by roughly 3x or more, while narrowing against OpenAI's full-duplex tier and disappearing against OpenAI's budget mini realtime tier. Three hidden cost multipliers still apply when budgeting `gemini-4-live`:
1. **Thinking tokens bill at output rates**: Turning `thinking_level` up to `HIGH` increases output token consumption—similar to the verbosity overhead we measured in [Gemini 4 Neon benchmarks](/tutorials/gemini-4-neon-benchmarks/).
2. **Proactive video scales with frame rate**: Streaming video adds $0.002/min in baseline visual input plus extra unprompted audio generation whenever scenes shift.
3. **Search grounding bills per search query, not per user turn**: A single spoken question that fans out into multiple Search queries consumes multiple billable requests toward the 5,000/month free pool and 1,500/day cap.

## Gemini Live API voices, telephony VAD, and production limits {#gemini-live-api-voices-vad-and-limits}

`gemini-4-live` expands the built-in voice catalog from 30 to **over 2,000 preset voices** (`GET /v1beta/voices?type=prebuilt`) across 99 supported languages, adds Tier 3 custom voice replication and upgraded 8kHz telephony VAD, and enforces hard limits on session duration, response modality, and unsupported API features.

### Voice selection, `language_code` pitfall, and SynthID

Teams can pass a preset voice name via `speech_config.voice_config.prebuilt_voice_config` or supply a preset name, Tier 3 replicated `voice_...` ID, or stateless `voicekey_...` via `speech_config.voice_config.voice`. Custom voice replication requires Tier 3 project status and verbal consent verification; **Designed voices (Voice design) are not supported**, and **Affective dialog has been removed** (omit `enable_affective_dialog`).

One subtle configuration trap in Google's Capabilities guide: if you omit `language_code` (BCP-47 locale such as `en-GB`, `en-IN`, or `en-AU`), prebuilt voices default to `en-US` conditioning, which can override accent instructions written inside your system prompt. Every generated audio stream also carries an imperceptible SynthID watermark.

### Telephony VAD tuning and audio/video session caps

`gemini-4-live` accepts raw 16-bit little-endian 16kHz PCM audio and outputs 24kHz PCM audio. Its automatic VAD has been upgraded for noisy 8kHz telephony lines, with three operating patterns:
- **Automatic server VAD (default)**: Server silence threshold defaults to ~800ms (Google recommends 500–800ms; values of 100–200ms fragment mid-sentence pauses and degrade transcription quality).
- **Hybrid VAD**: Keep automatic server VAD enabled for start-of-speech prefix buffering, and send `audio_stream_end=True` from a client-side VAD to finalize turns immediately without waiting for server silence timeouts.
- **Manual VAD**: Disable automatic VAD and emit `activityStart`/`activityEnd` manually, keeping client silence thresholds at >=500ms because server pre-speech buffering is bypassed.

Before shipping to production, account for four documented platform ceilings on `gemini-4-live`:
1. **Session duration**: Raw audio-only sessions cap at **15 minutes**, and audio-plus-video sessions cap at **2 minutes** unless you implement session resumption and context window compression.
2. **Context and output limits**: **131,072 input tokens** (128K) and **65,536 output tokens** (64K); native audio models support `AUDIO` response modality only (enable `output_audio_transcription` for text transcripts, and `input_audio_transcription.custom_vocabulary` for up to 1,000 domain terms, with best results at <=100 terms).
3. **Authentication**: Server-to-server by default; browser or mobile clients connecting directly require ephemeral tokens.
4. **Unsupported Gemini API features**: `gemini-4-live` does **not** support Code execution, Context caching, File search, Google Maps grounding, Image generation, Structured outputs, URL context, Batch API, Flex inference, or Priority inference.

## Gemini 4 Live migration from 3.8 Live and model choice {#gemini-4-live-migration-and-model-choice}

Migrating from `gemini-3.8-live` to `gemini-4-live` requires changing only the model string if you omit `thinking_level` or set `MINIMAL`, whereas migrating from `gemini-3.8-live-extended-thinking` requires preserving `thinking_level` (`LOW`/`MEDIUM`/`HIGH`), `NON_BLOCKING` function declarations, and `interaction_status` tracking.

### Migration checklist by starting endpoint

- **From `gemini-3.8-live` or `gemini-3.1-flash-live-preview` (fast dialogue)**: Update the model string to `gemini-4-live` and omit `thinking_level` (or set `MINIMAL`). Your existing `turnComplete: true` handler, `BLOCKING` tools, and function response scheduling keep working while gaining the >3x TTFA speedup and higher paid-tier TPM limits at the same token rates.
- **From `gemini-3.8-live-extended-thinking` (multi-step agents)**: Switch the model string to `gemini-4-live`, set `thinking_level` to `LOW`, `MEDIUM`, or `HIGH`, verify no code passes `thinking_budget` or `XHIGH` (both unsupported), keep `"behavior": "NON_BLOCKING"` on all tools, and drive UI state from `server_content.interaction_status`.
- **When to choose `Gemini 4 Live Translate` instead**: If the workload is dedicated one-way or two-way speech-to-speech interpretation across 70+ languages rather than tool-calling agents, Google ships `Gemini 4 Live Translate` separately (cutting initial translation startup from >3s to <2s with automatic echo reduction for speakers and wearables, also rolling out across Google Translate, Google Meet, and smart glasses).
- **When a rival still fits better**: For high-stakes contact-center workflows where complex multi-turn policy adherence outweighs sub-400ms latency, Phonic 1.1's 87.1% Tau Voice V2 score leads Gemini 4 Live's 79.6% by 7.5 points in Google's published chart. For hands-free developer coding workflows, Google has already wired `gemini-4-live` into desktop and CLI voice mode inside [Antigravity](/tutorials/antigravity-teamwork/), pairing live verbal interrupts with click-required approval for high-impact actions.

## References {#references}

1. Bo Li & Evan Crew (Gemini Audio Team, Google), [Introducing Gemini 4 Live and Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/), Google Keyword Blog (December 2, 2026)
2. Google AI Studio, [Gemini 4 Live Model Documentation & Pricing (`gemini-4-live`)](https://aistudio.google.com/docs/models/gemini-4-live) (December 2026)
3. Google AI Studio, [Thinking in the Live API](https://aistudio.google.com/docs/live-api/thinking) and [Live API Capabilities Guide](https://aistudio.google.com/docs/live-api/capabilities) (December 2026)
4. Google DeepMind, [Gemini 4 Audio (Live, Live Translate) Model Card](https://deepmind.google/models/model-cards/gemini-4-audio/) (December 2, 2026)
5. Google DeepMind, [Gemini 4 Audio (Live) Model Evaluation: Approach, Methodology & Results (PDF)](https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-model-evaluation.pdf) (December 2026)
