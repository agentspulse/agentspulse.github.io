---
layout: article-sky
article_variant: research-review
lang: en
title: "ZONOS3-Small Benchmarks, 61B MoE Architecture, and H100 Deployment"
seo_title: "ZONOS3-Small Benchmarks: 61B MoE Architecture & H100 Serving"
description: "ZONOS3-Small benchmarks across TTS, ASR and audio understanding, its 48-layer Gated DeltaNet MoE architecture, and H100/H200 serving across three engines."
keywords: "zonos3 small, audio language model benchmark, audio language models, audio language model leaderboard, zyphra zonos3-small, open source tts asr"
tags: [zyphra, text-to-speech, speech-recognition, open-weights, benchmarks, mixture-of-experts]
categories: [frontier-research]
permalink: /tutorials/zonos3-small-benchmarks/
thumbnail: "/images/zonos3-small-benchmarks/cover.jpg"
og_image: "/images/zonos3-small-benchmarks/cover.jpg"
date: 2026-12-23
last_modified_at: 2026-12-23
author_name: "AgentsPulse Editorial Team"
cover_alt: "ZONOS3 Small title card showing ZONOS3 SMALL in metallic lettering over a pixelated orange and grey audio waveform on a dark background"
cover_width: 1600
cover_height: 837
zoomable_images: true
review_eyebrow: "Audio model benchmarks & architecture"
research_scope: "ZONOS3-Small (61B total / 3.9B active MoE) · Apache 2.0 base checkpoint · released Dec 22, 2026"
scope_note: "Based on Zyphra's December 22, 2026 release post, Hugging Face model card and config.json, the Zyphra/ZONOS3-Small runtime repository, the vLLM-Omni H100 serving recipe, and the SGLang-Omni cookbook. Because the model launched less than 24 hours before publication, independent third-party reproductions were not yet available; all scores reflect Zyphra's evaluation suite, Hugging Face Open ASR Leaderboard v1.20.0 (Dec 18, 2026), and upstream serving documentation."
dek: "Zyphra released ZONOS3-Small under Apache 2.0 as a 61B-parameter, 3.9B-active MoE audio-language model covering TTS, ASR, and audio understanding. It posts the lowest clean WER on ZTTS2-Eval and leads open models on multilingual ASR, while standalone audio reasoning still relies on pairing with a text LLM and serving requires at least one 80 GB Hopper GPU."
key_takeaways:
  - "On Zyphra's ZTTS2-Eval clean set, ZONOS3-Small reaches 4.84% macro-average WER across 35 languages (#1 of 23 full-coverage systems) and 2.52% across English and Chinese, improving over ZONOS3-Mini's 7.79% and 3.24%."
  - "On Hugging Face Open ASR Leaderboard v1.20.0 (Dec 18, 2026), ZONOS3-Small ranks #3 overall and #1 among open-weight models on the 10-language multilingual track (10.8 mean rank), and #9 overall (#5 open-weight) on long-form English (10.20% on Zyphra's chart; 10.27% in the model card table)."
  - "Because ZONOS3-Small ships as a base checkpoint without post-training, standalone audio understanding lags frontier omni models (79.4% Big Bench Audio, 63.9% MMSU). Pairing it as an audio tool with Qwen4-35B-A3B raises Big Bench Audio to 99.1% and MMSU to 84.2% (subset eval on MMSU and MMAU-Pro)."
  - "The backbone is Zyphra's own 48-layer 3:1 Gated DeltaNet + global attention hybrid with 256 latent-routed MoE experts (8 active/token) and a 16-layer audio context compressor—all 61B weights still reside in server VRAM."
  - "Day-0 serving spans three stacks with distinct memory budgets: zonos3-serve runs on one H100 80 GB in nvfp4 (~40 GiB) or q8 (~73 GiB), vLLM-Omni shares a GPU with ZAC-1 via CUDA MPS (1× H100 INT8 or 2× H100 BF16), and SGLang-Omni expands NVFP4 experts to BF16 (~114 GiB weights alone), requiring 2× H100 or 1× H200."
article_toc:
  - id: "zonos3-small-tts-benchmarks-ztts2-eval-clean-and-multilingual-wer"
    label: "TTS Benchmarks (ZTTS2-Eval)"
  - id: "zonos3-small-asr-benchmarks-multilingual-and-long-form-leaderboards"
    label: "ASR Leaderboards"
  - id: "zonos3-small-audio-understanding-benchmarks-standalone-vs-qwen4-35b-a3b"
    label: "Audio Understanding & Tool Use"
  - id: "zonos3-small-architecture-48-layer-gated-deltanet-and-256-expert-latent-moe"
    label: "61B / 3.9B MoE Architecture"
  - id: "zonos3-small-hardware-requirements-and-h100-deployment-zonos3-serve-vs-vllm-omni-vs-sglang-omni"
    label: "Hardware & Serving Stacks"
  - id: "zonos3-small-vs-zonos3-mini-server-voice-agents-vs-on-device-tts"
    label: "ZONOS3-Small vs ZONOS3-Mini"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/zonos3-mini-benchmarks/"
    title: "ZONOS3-Mini Benchmarks vs Fish Audio, OmniVoice and ElevenLabs"
    description: "WER, speaker similarity, and on-device quantization limits of ZONOS3-Mini."
  - url: "/tutorials/qwen-4-35b-a3b-benchmarks/"
    title: "Qwen 4 35B A3B Benchmarks, Architecture, and Local GGUF Limits"
    description: "Architecture and evaluation profile of the text reasoning model paired with ZONOS3-Small."
  - url: "/tutorials/real-time-voice-agents-distributed-systems/"
    title: "Real-Time Voice Agents Are Distributed Systems"
    description: "Latency budgets and pipeline failure modes in cascaded speech-to-speech agents."
---

Zyphra released **ZONOS3-Small** under Apache 2.0 on December 22, 2026: a 61-billion-parameter Mixture-of-Experts (MoE) audio-language model with 3.9 billion active parameters per token that unifies text-to-speech (TTS), automatic speech recognition (ASR), and audio understanding (Omni) inside one server checkpoint. Despite the "Small" label, the model scales [ZONOS3-Mini's](/tutorials/zonos3-mini-benchmarks/) active parameter budget by roughly 40×, drops on-device targets in favor of NVIDIA Hopper GPUs, and ships as a **base checkpoint** before post-training.

Across Zyphra's release evaluations and the Hugging Face Open ASR Leaderboard, ZONOS3-Small posts the lowest clean WER on ZTTS2-Eval (4.84% across 35 languages) and ranks #1 among open-weight audio language models on 10-language ASR (10.8 mean rank). Two engineering constraints govern adoption: standalone audio reasoning lags cascaded LLM pairing by up to 20 points (79.4% vs 99.1% on Big Bench Audio), and holding all 61B parameters in GPU memory splits deployment sharply between 40–73 GiB single-H100 quantized serving and 114–140 GiB multi-GPU BF16 serving.

## ZONOS3-Small TTS benchmarks: ZTTS2-Eval clean and multilingual WER

On Zyphra's ZTTS2-Eval clean benchmark, ZONOS3-Small posts the lowest word error rate of all 23 full-coverage systems at **4.84%** across 35 languages and **2.52%** across English and Chinese, ahead of Gemini-3.8-Flash (5.61% / 3.04%) and Fish Audio Drama 3 (5.62% / 2.72%).

<img src="/images/zonos3-small-benchmarks/tts-wer-benchmark.jpg" alt="Bar charts comparing ZONOS3-Small ZTTS2-Eval clean-set word error rate across all 35 languages and across English and Chinese against Gemini-3.8-Flash, Fish Audio Drama 3, ZONOS3-Mini, Breeze TTS 2, Fish S2 Pro, and MOSS-TTS v1.5" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Figure 1. ZTTS2-Eval clean-set macro-average WER (lower is better) across 35 languages (left) and English plus Chinese (right). Source: Zyphra release post.*

The table below compiles all speech-generation scores reported across Zyphra's blog and Hugging Face model card, including conditions where an earlier checkpoint was evaluated.

| TTS Benchmark | Scope & Metric | ZONOS3-Small | Key Comparisons | Standing & Caveat |
|---|---|---|---|---|
| ZTTS2-Eval Clean (35 langs) | Macro-avg WER ↓ | **4.84%** | Gemini-3.8-Flash 5.61%, Fish Audio Drama 3 5.62%, ZONOS3-Mini 7.79%, MOSS-TTS v1.5 10.95%, Fish S2 Pro 11.04% | #1 of 23 full-coverage systems (vendor benchmark) |
| ZTTS2-Eval Clean (EN & ZH) | Macro-avg WER ↓ | **2.52%** | Fish Audio Drama 3 2.72%, Gemini-3.8-Flash 3.04%, Fish S2 Pro 3.08%, ZONOS3-Mini 3.24%, Breeze TTS 2 3.25%, MOSS-TTS v1.5 3.37% | #1 among compared models |
| ZTTS2-Eval In-the-Wild (20 langs) | WER ↓ | **4.7%** | — | #2 overall on Zyphra's noisy-reference split |
| Zyphra TTS Capability Index v1 | Reference-mode score ↑ | **53.9** | ZONOS3-Mini 44.6 | #9 of 38 overall |
| Higgs Multilingual Eval (110 langs) | Error rate ↓ / Speaker sim ↑ | **18.8% / 0.673** | Outperforms ZONOS3-Mini in 69 of 110 languages | #5 of 14; measured on **early step 110,000 of 269,000** |

Where ZONOS3-Small diverges structurally from ZONOS3-Mini is controllability. Mini exposed explicit numeric sliders for accent, pacing, and emotion, which Zyphra notes degraded naturalness when pushed. ZONOS3-Small moves control entirely into natural-language system prompts and inline bracket tags—such as `[laughs]`, `[dog barking in the background]`, `[nvidia pronounced en vi dee uh]`, `[seething and growling with rage]`, 65 canonical non-speech events, and timed `[pause:x]` gaps—alongside multi-speaker `[speaker:1]` / `[speaker:2]` scripts with per-speaker reference clips up to 240 seconds total. Recording acoustics (for example, asking for a close-miked studio recording) are steered in plain text rather than dedicated conditioning vectors.

## ZONOS3-Small ASR benchmarks: multilingual and long-form leaderboards

On the Hugging Face Open ASR Leaderboard (v1.20.0, December 18, 2026), ZONOS3-Small ranks **#3 overall and #1 among open-weight models** on the 10-language multilingual track with a **10.8** mean rank, trailing only closed APIs from AssemblyAI (7.6) and Google Gemini Transcribe 1 (8.0).

<img src="/images/zonos3-small-benchmarks/asr-multilingual-leaderboard.jpg" alt="Horizontal bar chart of the Open ASR Leaderboard v1.20.0 multilingual top 20 by average rank across 10 languages, placing ZONOS3-Small third overall and first among open-weight models at 10.8" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Figure 2. Open ASR Leaderboard v1.20.0 (December 18, 2026) multilingual top 20 by average rank across 10 languages (lower is better). Source: Zyphra release post.*

Across the 10-language multilingual audio language model leaderboard, the gap to the next open-weight system is wide: `hf-audio/omniasr-llm-7b-v2` sits at rank #10 (23.3), `SperoAI/odesa-1-pro` at #12 (23.9), `openai/whisper-large-v3` at #15 (26.7), and `CohereLabs/cohere-transcribe-2.0` at #16 (27.8). ZONOS3-Small also finishes ahead of closed services including Microsoft Azure Speech (12.2), OpenAI `gpt-transcribe` (13.6), and ElevenLabs `scribe_v2` (27.8). On the 8 commonly supported languages subset reported in the model card, its mean error rate is **4.07%** (#4 overall, #1 open-weight).

Long-form English and general English show a more crowded field. On the long-form English track, ZONOS3-Small places **#9 overall and #5 among open-weight models** at **10.20%** mean error rate on Zyphra's blog and Figure 3 chart (the Hugging Face model card table prints **10.27%** for the same December 18, 2026 snapshot). Dedicated open ASR models such as `CohereLabs/cohere-transcribe-2.0` (9.00%), `cohere-transcribe-2.0-nano` (9.48%), `SperoAI/odesa-1-pro` (9.59%), and `freetranscribe/parakeet-ft-v1` (9.81%) score lower on long-form English, while ZONOS3-Small edges out `Nemotron 3.5 Transcribe 30B` (10.52%), `openai/gpt-transcribe` (12.10%), and `whisper-large-v3` (13.10%). On general English, ZONOS3-Small ranks #14 among open-weight models, ahead of Whisper-Large-V3 and Canary-1B-v2.

<img src="/images/zonos3-small-benchmarks/asr-longform-leaderboard.jpg" alt="Horizontal bar chart of the Open ASR Leaderboard v1.20.0 long-form English top 20 by mean error rate, placing ZONOS3-Small ninth overall at 10.20 percent" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Figure 3. Open ASR Leaderboard v1.20.0 (December 18, 2026) long-form English top 20 by mean error rate (lower is better). Source: Zyphra release post.*

Beyond raw word error rate, Zyphra differentiates ZONOS3-Small's ASR through prompt-controlled formatting: callers can request inline language-switch tags, structured YAML/JSON utterance cards, speech translation into **195 target languages** (trained on ~71 million pairs), or descriptive transcripts that wrap speaker identity, emotion, breaths, and background sound cues in square brackets. Those bracketed delivery tags mirror the exact syntax ZONOS3-Small's TTS path consumes, allowing a text model in the middle of a voice agent to read *how* a user spoke and instruct the voice frontend on *how* to respond.

<p><strong>Routing the text LLM in a cascaded voice agent.</strong> Because ZONOS3-Small is built to pair expressive ASR and TTS with an external reasoning model in the middle—such as Claude Sonnet 5.6, Gemini 4 Neon, or GPT-6.3 Astra—teams benchmarking multiple frontier text backbones without managing separate vendor keys can route those calls through a shared gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=zonos3-small-benchmarks"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> as an option.</p>

## ZONOS3-Small audio understanding benchmarks: standalone vs Qwen4-35B-A3B

Standalone ZONOS3-Small is a base checkpoint that trails frontier omni models on reasoning-heavy audio benchmarks (**79.4%** Big Bench Audio, **63.9%** MMSU, **55.3%** MMAU-Pro), while pairing it as an audio tool with [Qwen4-35B-A3B](/tutorials/qwen-4-35b-a3b-benchmarks/) lifts Big Bench Audio to **99.1%** and MMSU to **84.2%**.

<img src="/images/zonos3-small-benchmarks/audio-understanding-benchmarks.jpg" alt="Grouped bar charts showing ZONOS3-Small audio understanding accuracy across MMAU, MMAR, Big Bench Audio, MMSU, and MMAU-Pro standalone versus paired with Qwen4-35B-A3B and competing open and closed audio models" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Figure 4. Audio understanding accuracy (higher is better) across five benchmarks for ZONOS3-Small standalone (dark orange) and paired as an audio tool with Qwen4-35B-A3B (light orange). Source: Zyphra release post.*

The five-benchmark breakdown clarifies where ZONOS3-Small stands alone versus inside a cascaded agent loop—and where Zyphra evaluated tool use on partial subsets rather than full test sets.

| Audio Language Model Benchmark | ZONOS3-Small Standalone | Qwen4-35B-A3B + ZONOS3-Small (Tool) | Leading Open Baseline (Fig. 4) | Leading Closed Baseline (Fig. 4) | Evaluation Scope |
|---|---|---|---|---|---|
| MMAU (1,000 test-mini) | **74.9%** | **81.1%** | Nemo 3.5 (73.4%), MiMo Audio (72.59%) | Nova 2 Omni (75.28%), Gemini 2.5 Pro (69.36%) | Full test-mini |
| MMAR | **64.0%** | **73.9%** | Nemo 3.5 (66.67%), Qwen2.5 Omni (56.7%) | Gemini 3.1 Pro (83.7%), Qwen3.8 Omni Fl. (79.8%) | Full |
| Big Bench Audio | **79.4%** | **99.1%** | Qwen3 Omni (85.67%), MiMo Audio (72.9%) | Qwen3.5 Omni+ (98.7%), Grok Voice 3 (98.5%), Gemini 4 Live (98.3%) | Full |
| MMSU (after reasoning) | **63.9%** | **84.2%** | Qwen3 Omni (69.0%), Qwen2.5 Omni (60.57%) | Gemini 3.8 Fl. (83.3%), Qwen3.8 Omni Fl. (82.1%), Gemini 3.1 Pro (81.3%) | **Tool-use on 1,600 / 5,000 questions** |
| MMAU-Pro | **55.3%** | **66.6%** | Qwen3 Omni (62.9%), MiMo Audio (53.35%) | Gemini 3.1 Pro (72.2%), Qwen3.8 Omni Fl. (70.02%), Gemini 3.8 Fl. (65.21%) | **Tool-use on 1,100 / 5,304 questions** |

Two details matter when reading Figure 4. First, on four of the five suites—MMAR, Big Bench Audio, MMSU, and MMAU-Pro—standalone ZONOS3-Small scores below Qwen3 Omni or Nemo 3.5; as an un-post-trained base checkpoint, it focuses on acoustic perception and controllable speech output while delegating multi-step reasoning to a paired text model. Second, Zyphra supports OpenAI-format audio tool calling specifically so a text reasoning model can query the clip and keep control of logic, safety, and tool execution. In Zyphra's cascaded voice-agent loop—ZONOS3-Small handling ASR and TTS around a middle text LLM—first audio arrives **0.6 to 0.85 seconds** after the user stops speaking, keeping end-to-end turn latency within the interactive budget analyzed in our breakdown of [real-time voice agents as distributed systems](/tutorials/real-time-voice-agents-distributed-systems/).

## ZONOS3-Small architecture: 48-layer Gated DeltaNet and 256-expert latent MoE

ZONOS3-Small uses a 48-layer, 2,560-width hybrid backbone with **36 Gated DeltaNet (GDN) layers and 12 global attention layers** (a 3:1 ratio), Attention Residuals (block size 8), and a **256-expert latent MoE** (8 experts active per token, routed in 640-d space), paired with the 15 fps, 10-codebook **ZAC-1** codec.

Despite early social-media posts speculating that ZONOS3-Small wrapped Qwen4-35B with audio adapters, the published `config.json` (`model_type: "zonos3_small"`, `architectures: ["Zonos3SmallForConditionalGeneration"]`) confirms it is Zyphra's own hybrid architecture scaled up from ZONOS3-Mini. Qwen4-35B-A3B appears only as an external reasoning LLM paired during tool-use evaluation.

| Architectural Component | Verified Specification (`config.json` & Release Post) |
|---|---|
| Parameter count | 61B total / 3.9B active per token (`dtype: bfloat16`) |
| Depth & width | 48 layers, `hidden_size: 2560`, `max_position_embeddings: 16384` |
| Sequence mixers (3:1 hybrid) | 36 `linear_attention` (Gated DeltaNet: 12 Q/K heads, 24 V heads, dim 128, conv kernel 4) + 12 `full_attention` (32 Q heads, 4 KV heads, head dim 128) |
| Residual & logit stability | Block Attention Residuals (`block_attnres_block_size: 8`), `embedding_norm: true`, `final_logit_softcapping: 15.0` |
| Feed-forward / MoE | Layer 0 `dense` (`intermediate_size: 5120`); Layers 1–47 `sparse` latent MoE (`num_experts: 256`, `num_experts_per_tok: 8`, `moe_intermediate_size: 2560`, `moe_latent_size: 640`) |
| Text tokenizer | 40,960-entry SuperBPE (`vocab_size: 41089` including special audio tokens); 1.37× more text per FLOP than Mini's 8,192 vocab |
| Audio codec | Zyphra Audio Codec 1 (ZAC-1): 44.1 kHz mono, 15 fps, 10 codebooks × 4,096 entries |

### Audio context compression and config.json parameters

Audio that ZONOS3-Small *reads* rather than *generates*—voice reference clips, ASR inputs, and audio-QA clips—passes through a 16-layer transformer encoder (`refcomp_enc_layers: 16`, `refcomp_enc_dim: 1024`, `wave_encoder` at 44.1 kHz / 15 fps with `lookahead: 4`) before entering the 48-layer backbone. Zyphra's release post summarizes this compression as 2× for voice references (supporting up to **240 seconds** of reference audio across multiple clips and speakers) and 8× for audio understanding and transcription, reporting a **1.29× training speedup** (including encoder cost) and roughly **5× faster ASR/Omni prefill**. Checking the released `config.json` and SGLang-Omni's serving docs adds a finer distinction: `config.json` sets `refcomp_x: 8`, `refcomp_x_tts: 2` (2 wave-encoder frames per prompt row for voice references), and `refcomp_x_asr: 4` (4 wave-encoder frames per prompt row for transcription, translation, captioning, and audio chat).

Zyphra also removed the dedicated speaker-embedding path (`speaker_enabled: false`) used in ZONOS3-Mini because it proved unstable during long-horizon training. Instead, voice identity is learned in-context from reference clips matched through **17 million mined same-speaker clip pairs**.

### Pretraining mix and open datasets

Pretraining ran for **269,000 steps** at a global batch size of **12 million tokens per step** using Muon and AdamW under a warmup-stable-decay schedule that decays over the final 20% of training. Speech and audio records were rendered on the fly into a unified chat format supporting bidirectional TTS/ASR, multi-turn history, speaker labels, pause markers, and chunked streaming with short lookahead:

| Pretraining Share | Volume | Data Composition |
|---|---|---|
| 58% | ~5M unique hours | Speech with transcripts, trained bidirectionally (TTS & ASR) across 100+ primary languages (500+ long-tail) |
| 35% | 1.1T tokens | Text: instruction/conversation data, web text (1,870 FineWeb-2 subsets across 1,000+ languages), and parallel translation |
| 4% | 2.2M unique hours | Raw audio continuation |
| 1.4% | ~330k hours | Natural-language + audio pretraining corpus and ASR translation data (~71M pairs into 195 languages) |
| 0.8% | ~19k hours | SFT-quality natural-language + audio set |

Alongside the Apache 2.0 weights, Zyphra published the openly licensed portion of its speech corpus in `Zyphra/ZONOS3-dataset`—split by license family into `cc0` (88,675 accepted hours, 6.17 TiB), `cc-by` (133,856 hours, 11.66 TiB), `cc-by-sa` (4,787 hours, 0.70 TiB), and `labels` (731,672 accepted hours of upstream links)—plus 25,946,958 chat-task label rows in `Zyphra/ZONOS3-Omni-Atlas`. Opt-in spoken-form text normalization (`zyphra-textnorm`) covers 43 languages, passing other languages through verbatim.

## ZONOS3-Small hardware requirements and H100 deployment: zonos3-serve vs vLLM-Omni vs SGLang-Omni

Serving ZONOS3-Small requires at least **one 80 GB NVIDIA H100** (`nvfp4` at ~40 GiB or `q8` at ~73 GiB via `zonos3-serve`, or INT8 via vLLM-Omni), while full BF16 requires **two 80 GB H100s** or **one 141 GB H200** across all three day-0 serving runtimes.

As with other sparse MoE releases analyzed in our [Edge0-145B hardware requirements breakdown](/tutorials/edge0-145b-hardware-requirements/), activating 3.9B parameters per token speeds up decode compute, yet **all 61B parameters still live in GPU memory**. How much VRAM you actually need depends heavily on which runtime you pick and whether it keeps expert weights quantized in memory.

| Serving Stack | Precision / Mode | GPU Requirement | VRAM / Disk Footprint | Key Strengths & Operational Constraints |
|---|---|---|---|---|
| **Native `zonos3-serve`** (CuTe DSL `sm_90a`) | `q8` (default, 8-bit experts) | 1× H100 80 GB | ~73 GiB VRAM / ~65 GiB disk | Lowest latency (70 ms p95 TTFA at 1 stream); teacher-forced audio CE 5.960 vs 5.961 bf16; **Hopper `sm_90a` only** (driver 570+, CUDA 12.8, Linux x86-64) |
| **Native `zonos3-serve`** | `nvfp4` (4-bit NVFP4 experts) | 1× H100 80 GB | ~40 GiB VRAM / ~40 GiB disk | Pure CuTe DSL kernels; frees ~40 GiB headroom for higher concurrency on one H100 |
| **Native `zonos3-serve`** | `bf16` (full precision) | 2× H100 80 GB | ~140 GiB VRAM / ~120 GiB disk | Reference precision; ~45 s warmup after first-run kernel cache in `~/.cache/zonos3/cute` |
| **vLLM-Omni** (`vllm 0.35.0+` nightly) | INT8 experts + BF16 linear (`zonos3_small_1gpu.yaml`) | 1× H100 80 GB | 80 GB profile | Official Docker image (`vllm/vllm-omni:zonos3-small`), Linux amd64/arm64; uses **CUDA MPS** to share a GPU with the ZAC-1 decoder |
| **vLLM-Omni** | BF16 TP=2 (`zonos3_small.yaml`) | 2× H100 80 GB | 160 GB profile | Unified OpenAI endpoints for streaming speech, cloning, ASR, translation, audio chat |
| **SGLang-Omni** (`sgl-omni serve`) | BF16 (NVFP4 experts expanded on load) | 2× H100 (TP=2) or 1× H200 141 GB (TP=1) | **~114 GiB weights alone** + encoders/vocoder/CUDA graphs | Single `/v1/chat/completions` streaming text+audio endpoint; optional DFlash2 draft for **greedy text-only** tasks |

### Launching each runtime

**1. Native `zonos3-serve` (single H100, q8 default or nvfp4):**

```bash
# Single H100 80 GB with q8 8-bit experts (downloads only q8 files from HF)
uvx --python 3.12 \
  --index https://download.pytorch.org/whl/cu128 \
  --index-strategy unsafe-best-match \
  --from "zonos3[server] @ git+https://github.com/Zyphra/ZONOS3-Small" \
  zonos3-serve --devices 0 --precision q8 --port 8000

# Lower-VRAM 4-bit NVFP4 experts (~40 GiB VRAM) on one H100
zonos3-serve --devices 0 --precision nvfp4 --port 8000
```

Once `GET /health` returns `{"status":"ok"}`, `zonos3-serve` exposes `/v1/audio/speech`, `/v1/audio/transcriptions`, `/v1/audio/translations`, `/v1/chat/completions`, and incremental WebSocket streaming (`WS /v1/audio/speech/stream`, which begins emitting audio once 3 words arrive). On one H100 80 GB running `q8`, Zyphra's `tools/bench.py` measures **3.6 ms** per decode step at 1 stream (**10.9 ms** at 16 streams), **15 ms / 44 ms** prefill at 50 / 1,024 rows, registered-voice p95 time-to-first-audio of **70 / 115 / 175 / 220 ms** at 1 / 4 / 8 / 16 concurrent streams, and a **0.010** transcription real-time factor on LibriSpeech `test-clean` at 16 concurrent streams. For NVFP4 expert serving patterns on other MoE models, compare our [GLM-5.3 NVFP4 serving guide](/tutorials/glm-5-3-nvfp4/).

**2. vLLM-Omni (Docker with CUDA MPS, 1× or 2× H100):**

```bash
docker run --gpus all \
  --privileged --ipc=host -p 8000:8000 \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  vllm/vllm-omni:zonos3-small \
  vllm serve Zyphra/ZONOS3-Small \
  --host 0.0.0.0 \
  --deploy-config /app/vllm-omni/vllm_omni/deploy/zonos3_small_1gpu.yaml \
  --port 8000 \
  --omni
```

Swap `zonos3_small_1gpu.yaml` for `zonos3_small.yaml` when running BF16 across two 80 GB H100s. The container loads `Zyphra/ZAC-1-hf` automatically (or accepts a mounted local codec via `ZONOS3_CODEC_PATH`).

**3. SGLang-Omni (2× H100 TP=2 or 1× H200 TP=1):**

```bash
CUDA_VISIBLE_DEVICES=0,1 sgl-omni serve \
  --model-path Zyphra/ZONOS3-Small \
  --port 8000
```

Three SGLang-Omni details catch teams off guard during deployment:
- **BF16 expansion memory budget**: Even though the released checkpoint stores experts in NVFP4, SGLang-Omni decompresses them to BF16 at load time (~114 GiB for weights alone), so an 80 GB single H100 will OOM; use two H100s (preprocessing GPU 0, vocoder GPU 1) or one H200 141 GB.
- **Sampling and guidance pitfalls**: Keep the audio defaults (`temperature=1.2`, `top_k=240`, `top_p=0.8`); setting `temperature=0` or low `top_p` can loop on silence until the 2,048-row budget exhausts. Enabling classifier-free guidance (`reference_cfg`, `instruction_cfg`, or `tag_cfg` in `[1, 5]`) consumes one extra engine slot per active scale.
- **DFlash2 speculative decoding is text-only**: Attaching `wilsonzheng0327/Zonos3-Small-DFlash2-draft` speeds up greedy ASR, translation, and audio chat (SGLang-Omni lists historical 2.09× chat and 2.62× ASR single-client speedups on one H200, explicitly flagged as pre-release measurements rather than the final NVFP4 checkpoint), **and rejects TTS, sound generation, CFG > 1, or temperature > 0 with HTTP 400** with no per-request fallback. Serve TTS on a separate non-draft instance; see our analysis of [speculative decoding draft model calibration](/tutorials/speculative-decoding-draft-model/) for why draft heads stay tightly scoped to greedy text.

In Zyphra's separate 3-GPU BF16 measurement (two H100s TP=2 for the backbone plus a third GPU for ZAC-1), SGLang delivered a single-request TTS RTF of **0.17**, **12.4 requests/second** at 32 concurrent requests, and **0.28 s** streaming time to first audio.

## ZONOS3-Small vs ZONOS3-Mini: server voice agents vs on-device TTS

ZONOS3-Small replaces ZONOS3-Mini's fixed conditioning knobs with natural-language prompting, 100+-language ASR, and audio understanding at 40× active parameters, while [ZONOS3-Mini](/tutorials/zonos3-mini-benchmarks/) remains the right choice for phones, browsers, and laptops via WebGPU and GGML.

| Dimension | ZONOS3-Mini (Nov 2026) | ZONOS3-Small (Dec 2026) |
|---|---|---|
| Parameters | ~800M total / ~100M active | 61B total / 3.9B active (256-expert latent MoE) |
| Modalities | TTS & zero-shot voice cloning | Unified TTS, ASR, 195-lang speech translation, Omni audio QA, sound generation |
| Voice / delivery control | Numeric sliders + speaker embedding | Natural-language prompts, inline `[tags]`, `[pause:x]`, multi-speaker `[speaker:k]`; no speaker embedding |
| ZTTS2-Eval Clean WER (35 langs / EN+ZH) | 7.79% / 3.24% | **4.84% / 2.52%** |
| Zyphra TTS Capability Index v1 (ref mode) | 44.6 | **53.9** |
| Target hardware | Phones, browsers, laptops (0.66 GB 4-bit QAT GGUF, WebGPU) | Server GPUs: 1× H100 80 GB (`q8`/`nvfp4`/`INT8`) or 2× H100 / 1× H200 (`bf16`) |
| Checkpoint stage | Released model | **Base checkpoint** (post-trained release pending) |

Choose **ZONOS3-Small** when you operate Hopper-class GPUs (or Zyphra Inference Cloud) and want one Apache 2.0 server model to handle expressive tagged ASR, 195-language translation, and prompt-directed multi-speaker TTS around a frontier text LLM. Keep **ZONOS3-Mini** whenever inference must run client-side or on consumer GPUs without an 80 GB H100. For broader context on how open-weight releases compare against proprietary APIs on total cost of ownership, see our [best open weight models TCO benchmark](/tutorials/best-open-weight-models/) and the full [frontier research archive](/tutorials/category/frontier-research/).

## References

1. Zyphra, [*ZONOS3-Small: Advanced TTS, ASR and Omni Model*](https://zyphra.com/our-work/zonos3-small) (December 22, 2026).
2. Zyphra, [*Zyphra/ZONOS3-Small* Model Card and `config.json`](https://huggingface.co/Zyphra/ZONOS3-Small) on Hugging Face (Apache 2.0, December 2026).
3. Zyphra, [*Zyphra/ZONOS3-Small* Native CuTe DSL Inference Engine (`zonos3-serve`)](https://github.com/zyphra/zonos3-small) on GitHub (December 2026).
4. vLLM Project, [*Zyphra/ZONOS3-Small H100 Serving Recipe (vLLM-Omni)*](https://recipes.vllm.ai/Zyphra/ZONOS3-Small) (`vllm-project/vllm-omni@945e8d0`, updated December 22, 2026).
5. SGLang Project, [*Zonos3 Cookbook — SGLang-Omni*](https://sgl-project.github.io/sglang-omni/cookbook/zonos3.html) (December 2026).
