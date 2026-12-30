---
layout: article-sky
article_variant: research-review
lang: en
title: "Full-Duplex Speech Model Training Without Native Stereo: Manushya-7B Architecture, SAIL Pipeline, and Benchmarks vs Human-1"
seo_title: "Full-Duplex Speech Model: Manushya-7B vs Human-1 Audit"
description: "How Manushya-7B trains a 7.7B full-duplex speech model on 16,503h of separated YouTube audio, hitting 95% vs 55% backchannel against Human-1, plus limits."
keywords: "full duplex speech model, full duplex spoken dialogue, full duplex spoken dialogue model, full duplex conversational speech models, full duplex spoken dialogue systems"
tags: [voice-agents, speech-to-speech, moshi, full-duplex, open-source, hindi]
categories: [frontier-research]
permalink: /tutorials/full-duplex-speech-model-manushya-7b/
thumbnail: "/images/full-duplex-speech-model-manushya-7b/cover.jpg"
og_image: "/images/full-duplex-speech-model-manushya-7b/cover.jpg"
date: 2026-12-30
last_modified_at: 2026-12-30
author_name: "AgentsPulse Editorial Team"
cover_alt: "Paired benchmark comparison of Manushya-7B versus Human-1 on Hindi backchannel listening tests, pause handling, and scripted service calls"
cover_width: 1408
cover_height: 792
zoomable_images: true
review_eyebrow: "Architecture, data pipeline & benchmark audit"
research_scope: "Manushya-7B technical report (arXiv:2612.40799v1, Dec 24, 2026) · LingoIITGN/Manushya-7B model card & config.json · LingoIITGN/SAIL dataset card & stats.json · lingo-iitgn/Indic-Duplex-Crawler pipeline repository · JoshTalksAI/Human-1 model card, verified December 30, 2026"
scope_note: "We did not run private live H200 audio inference against the released checkpoints. All paired listening-test and scripted service-call numbers come from the authors' single-seed evaluation in arXiv:2612.40799 (comparing LingoIITGN/Manushya-7B step 400 against JoshTalksAI/Human-1 rev 73af99e). Pipeline thresholds, DialogueSidon resynthesis caveats, and Human-1's topic-driven data profile are verified directly from the open-source repositories and Hugging Face model cards."
dek: "IIT Gandhinagar's Manushya-7B trains a 7.7B Moshi full-duplex speech model for Hindi in 600 H200 GPU-hours using 16,503.4 hours of speaker-separated Creative Commons YouTube audio plus 150 hours of native IndicVoices stereo—beating JoshTalks' 26,000-hour native Human-1 on backchannel floor-holding (95.0% vs 55.0%, p = 0.00014) while exposing low absolute service-call quality (1.50/5 vs 1.42/5) and untested turn-taking and barge-in latency."
key_takeaways:
  - "Manushya-7B keeps Kyutai's 7.7B Moshi architecture and frozen Mimi codec (12.5 Hz, 8 RVQ codebooks) intact, swapping only a 32,000-token Hindi SentencePiece tokenizer and reinitialising three text parameter groups from moshiko bf16 weights."
  - "The open-source Indic-Duplex-Crawler pipeline turns Creative Commons YouTube recordings into 16,503.4 hours (477,387 clips, ~162M timed words) of 24 kHz stereo Hindi dialogue; a 1,000.2-hour subset (8,184 sessions) is released as SAIL under CC BY 4.0."
  - "Full training completes in 75 wall-clock hours (600 H200 GPU-hours) on one 8× NVIDIA H200 node with PyTorch FSDP full-sharding, peaking at 35.9 GB VRAM per GPU during pretraining and 26.1 GB during 150-hour native finetuning (released checkpoint: step 400)."
  - "In paired single-seed tests against JoshTalks' Human-1 (~26,000 hours native stereo), Manushya-7B holds the floor in 95.0% of backchannel tests vs 55.0% (n = 40, exact McNemar p = 0.00014), while pause handling (88.9% vs 66.7%, n = 9, p = 0.63) and service-call gains (1.50 vs 1.42 dialogue score) lack statistical significance."
  - "Three caveats bound the headline: both models score below 1.8/5 per turn on scripted service calls, Full-Duplex-Bench turn-taking and user-interruption categories remain untested, and listening stimuli come from bandwidth-restored IndicVoices held-out sessions matching Manushya-7B's stage-2 distribution."
article_toc:
  - id: "full-duplex-speech-model-architecture"
    label: "Moshi 7.7B Architecture & Hindi Swap"
  - id: "full-duplex-spoken-dialogue-curation"
    label: "7-Stage Web Stereo Data Pipeline"
  - id: "full-duplex-spoken-dialogue-model-training"
    label: "Training Recipe & 600 GPU-Hour Math"
  - id: "manushya-7b-vs-human-1-benchmarks"
    label: "Manushya-7B vs Human-1 Benchmarks"
  - id: "running-manushya-7b-and-sail"
    label: "Running Manushya-7B, SAIL & Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/gemini-live-duplex-1/"
    title: "Gemini Live Duplex 1 Benchmarks, $8.12/hr Pricing, and WebRTC Limits vs Live 1"
    description: "Commercial full-duplex audio-visual benchmark audit showing how backchannel dominance trades off against pause patience and barge-in stop speed."
  - url: "/tutorials/real-time-voice-agents-distributed-systems/"
    title: "Real-Time Voice Agents Are Distributed Systems"
    description: "Production media transport, echo cancellation, full-duplex inference budgets, and audio-aware evaluation across voice agent stacks."
  - url: "/tutorials/gpt-live-1-2/"
    title: "GPT Live 1.2 Benchmarks, $0.07/min Video API Pricing, and WebRTC Limits vs Gemini Live Duplex 1"
    description: "Closed-weight realtime voice API comparison covering Tau-Voice 2.0 accuracy, billing mechanics, and WebRTC constraints."
---

**Manushya-7B**, a 7.7B open-weight **full-duplex speech model** released by IIT Gandhinagar's Lingo Research Group (`arXiv:2612.40799`, December 2026), holds the conversational floor in **95.0%** of Hindi backchannel tests against **55.0%** for JoshTalks' **Human-1** (`n = 40`, exact McNemar `p = 0.00014`). Both models share the same 7.7B Moshi architecture and frozen Mimi codec, yet Manushya-7B trains on roughly **64%** of Human-1's audio volume (**16,653.4 hours** vs **~26,000 hours**)—substituting **16,503.4 hours** of speaker-separated Creative Commons YouTube audio plus **150 hours** of native IndicVoices finetuning (600 H200 GPU-hours total) for tens of thousands of hours of private studio recordings.

Cross-checking the paper against the released Hugging Face model cards (`LingoIITGN/Manushya-7B`, `LingoIITGN/SAIL`, `JoshTalksAI/Human-1`) and the MIT-licensed `Indic-Duplex-Crawler` repository pinpoints where separated web audio succeeds and where the recipe still falls short. Strict dyadic filtering (requiring at least 0.5% natural overlap and balanced turn-taking) builds strong listening restraint without proprietary stereo collection. At the same time, both models score poorly on scripted Hindi service calls (**1.50/5** vs **1.42/5** dialogue score), the authors have yet to evaluate turn-taking speed or user-interruption recovery, and Human-1's own model card confirms its training corpus was topic-driven assigned discussions—explaining why it drifted into an interviewer persona during customer-service role-play. Teams tracking [AgentsPulse voice AI research](/) can compare commercial duplex endpoints like [Gemini Live Duplex 1](/tutorials/gemini-live-duplex-1/) directly against this open-weight training blueprint.

## Full-duplex speech model architecture: how Manushya-7B adapts Moshi {#full-duplex-speech-model-architecture}

A **full-duplex speech model** removes the ASR–LLM–TTS cascade by modeling user speech and system speech as parallel token streams on a shared 80 ms frame clock. Manushya-7B keeps Kyutai's 7.7B **Moshi** architecture and frozen **Mimi** audio codec unchanged, replacing only the English tokenizer with a 32,000-token Hindi SentencePiece vocabulary and resetting three text-layer parameter groups.

### Mimi codec and 17-stream frame layout

In `LingoIITGN/Manushya-7B/config.json` and Section 4.1 of the paper, the frozen Mimi codec converts 24 kHz audio into discrete frames at **12.5 Hz** (one frame every **80 ms**) using `Q = 8` residual-vector-quantization (RVQ) codebooks of size `2,048`. Codebook 1 is distilled from WavLM and carries primarily phonetic/semantic content; codebooks 2–8 carry acoustic detail. Because both the model channel and the user channel run simultaneously alongside one time-aligned text stream, every frame consists of `K = 1 + 2Q = 17` parallel token streams (`1` model text token + `8` model audio tokens + `8` user audio tokens). Acoustic codebooks run with a 1-frame delay (`delays = [0, 0, 1, 1, 1, 1, 1, 1, 1, 0, 1, 1, 1, 1, 1, 1, 1]`).

Inside each 80 ms step, compute splits across two Transformers:

- **Temporal Transformer (32 layers, width 4,096, 32 heads, RoPE, 3,000-frame context = 240 s):** Sums the embeddings of all 17 token streams from the previous frame into a single vector and outputs one context vector covering the full two-speaker history. The large backbone steps only once per 80 ms frame.
- **Depth Transformer (6 layers, width 1,024, 16 heads, 8-step context):** Conditioned on the Temporal context vector, it autoregressively predicts the model's text token first (acting as a time-aligned inner monologue) and then its eight audio codebooks one by one.

Because user audio tokens stay present in the input at every frame whether the model is speaking or silent, silence, short acknowledgements (`हाँ`, `अच्छा`, `जी`), overlap, and turn switches reduce to standard next-token prediction with no external voice-activity gate or turn-taking classifier—unlike cascaded pipelines or turn-based models benchmarked in our [Gemini 4 Live analysis](/tutorials/gemini-4-live-benchmarks/).

<img src="/images/full-duplex-speech-model-manushya-7b/moshi-hindi-architecture.webp" alt="Hindi Moshi full-duplex architecture showing frozen Mimi encoder and decoder, retained Temporal and Depth Transformer attention and audio layers, three reinitialised Hindi text layers, and the new 32k Hindi SentencePiece vocabulary" width="1400" height="817" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Shared Hindi Moshi adaptation diagram from the JoshTalksAI/Human-1 model card (`hindi_moshi_architecture.svg`), illustrating the exact parameter-transfer boundary used by both Human-1 and Manushya-7B: Mimi stays frozen (blue), Transformer attention and 16 audio embeddings load from English `moshiko` weights (gray), and only three text parameter groups reset for the 32,000-token Hindi SentencePiece vocabulary (red/green).*

### Hindi vocabulary swap and weighted loss

Kyutai's released English Moshi checkpoint (`kyutai/moshiko-pytorch-bf16`) lacks Devanagari coverage. Following J-Moshi and Human-1, Manushya-7B trains a **32,000-token Hindi SentencePiece** tokenizer with byte fallback (requiring an incremental UTF-8 decoder during streaming to reassemble split Devanagari byte sequences) and randomly reinitialises exactly three parameter groups:

1. Temporal Transformer text input embedding (`text_emb`)
2. Temporal Transformer text output projection (`text_linear`)
3. Depth Transformer text input embedding (`depformer.emb.0`)

All 32 Temporal blocks, the 16 audio embeddings, and the remaining Depth Transformer weights initialize directly from `moshiko` in `bf16`. Mimi remains frozen throughout—a viable shortcut because JoshTalks' model card previously measured frozen Mimi generalizing to Hindi at **STOI 0.878** and **PESQ 2.55**.

Training optimizes teacher-forced next-token cross-entropy strictly on the model's nine output streams (`1` text + `8` audio; user streams are input-only):

- `L = L_text + L_audio`
- Semantic codebook 1 receives weight `α = 100` against unit weight on acoustic codebooks 2–8 (`L_audio = (α·ℓ₁ + Σ_{q=2..8} ℓ_q) / (α + 7)`).
- Text padding frames receive weight `λ_pad = 0.5` relative to word-start frames. As the Human-1 card notes, Devanagari encodes more phonemic content per subword than English, pushing Hindi text padding density to roughly **75%** versus **65%** in English—making padding down-weighting essential so the text head does not collapse into predicting silence.

## Full-duplex spoken dialogue curation: the 7-stage Indic-Duplex-Crawler pipeline {#full-duplex-spoken-dialogue-curation}

Building **full-duplex spoken dialogue** training data from monaural web recordings requires putting each speaker on an isolated channel while keeping simultaneous speech intact and aligning every word to 80 ms frames. IIT Gandhinagar's open-source `Indic-Duplex-Crawler` pipeline processes Creative Commons YouTube audio through waveform-only selection, neural source separation (`DialogueSidon`), per-channel ASR (`Indic-Transcribe`), and CTC forced alignment (`IndicWav2Vec`) to produce **16,503.4 hours** of 24 kHz stereo Hindi dialogue across **477,387 clips**.

<img src="/images/full-duplex-speech-model-manushya-7b/curation-pipeline.webp" alt="Seven-stage Indic-Duplex-Crawler curation pipeline splitting into Selection (yt-dlp, audio language ID, VAD and diarization, speaker count dyadic filter) and Annotation (DialogueSidon separation, Indic-Transcribe per channel, CTC forced alignment, stereo clips plus word sidecar)" width="1428" height="516" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Curation pipeline from arXiv:2612.40799 (Figure 2, Lingo Research Group, IIT Gandhinagar). Selection filters strictly from the waveform without trusting YouTube titles or tags; annotation produces 24 kHz two-channel WAV clips paired with Devanagari word timestamps.*

### Selection thresholds and why the 0.005 overlap floor matters

Platform metadata fails badly for conversational speech harvesting: queries for Hindi podcasts return monologues, dubbed videos, music-heavy broadcasts, and English interviews tagged as Hindi. `Indic-Duplex-Crawler` stores titles and descriptions only for bookkeeping and drives every accept/reject gate from the audio waveform via `duplex_corpus.py`:

| Stage / Quality Gate | Default Threshold (`duplex_corpus.py`) | Engineering Role |
|---|---|---|
| Download (`yt-dlp`) | Audio-only, 16 kHz mono; `--cc-only` for CC BY | Restricts pool to uploader-marked Creative Commons recordings |
| Duration | `2 min – 4 h` | Drops short clips with insufficient turn-taking |
| Speech ratio (`Silero VAD`) | `0.45 – 0.98` | Removes music-heavy files, long silences, and wall-to-wall read monologues |
| Audio verification (`Nemotron 3 Nano Omni`) | 5 × 45 s windows from middle 80%; ≥60% & ≥2 agree Hindi; ≥2 speakers; conversational | Votes across interior windows so intro jingles or solo cold opens do not skew classification; rejects dubbing and ads |
| Diarization (`pyannote`) | Exactly `2` active speakers; mines contiguous 2-speaker segments (`_seg0`, `_seg1`) from multi-speaker videos | Salvages two-party stretches even when a third host opens or closes a podcast |
| Turn rate & dominance | `≥20` total turns, `≥3` turns/min, single-speaker dominance `≤0.75` | Enforces genuine two-way floor exchange and removes interview monologues |
| Overlap ratio | `0.005 – 0.35` (`0.5% – 35%`) | Rejects both crosstalk/bad diarization and separately recorded or dubbed tracks |

The repository README highlights why the `0.005` overlap floor matters more than expected: separately recorded remote tracks and dubbed dialogues pass every other filter cleanly, yet contain zero simultaneous speech and end up teaching a full-duplex model *never to interrupt or backchannel*. Across a 23,999-clip random audit of the final 16,503.4-hour corpus (Table 1 of the paper), the pipeline yields **99.6%** clips with timed words on both channels, roughly **162 million** timed words, a median speaking rate of **190 words/min**, a median channel-1 word share of **0.48**, and **8.8%** median overlapped speech.

### DialogueSidon separation, CTC alignment, and bandwidth restoration

Once a recording passes selection, the annotation phase runs three models in sequence:

1. **Speaker separation (`DialogueSidon`):** Splits each monaural mixture into two 24 kHz, 16-bit PCM tracks (`SPEAKER_MAIN` on left, `SPEAKER_OTHER` on right), preserving overlapping speech as simultaneous energy on both channels. Unlike J-Moshi's diarization-based channel splitting (which drops or corrupts overlap), neural separation keeps backchannel energy intact—at a cost documented candidly in the crawler's README: `DialogueSidon` was trained mainly on English and **resynthesises** the waveform through a neural vocoder, so models trained solely on its output absorb vocoder acoustics.
2. **Per-channel ASR and CTC forced alignment:** Each separated track is transcribed independently into Devanagari by `bodhan-ai/indic-transcribe-core` (an Indic ASR covering 27 Indian languages, complementary to India-focused inference stacks like [Sarvam Token Factory](/tutorials/sarvam-token-factory/)), then word-aligned via `ai4bharat/indicwav2vec-hindi` using `torchaudio.functional.forced_align` in overlapping 5-minute emission windows followed by one global Viterbi alignment. Subprocess crash isolation falls back to `faster-whisper` or evenly interpolated estimates (`approx_timestamps: true`). Because raw CTC timestamps peak early, `end_fix: v1` extends each word end toward the next word start (fully if the gap is ≤0.25 s, otherwise by +0.10 s)—leaving **word start times reliable and end times approximate**. On 8 GPUs, transcription throughput reaches roughly **190 audio-hours per wall-clock hour**.
3. **Stage-2 native stereo + bandwidth restoration:** To scrub `DialogueSidon` resynthesis artefacts, stage 2 uses **149.8 hours** of natively recorded two-channel Hindi conversations filtered from AI4Bharat's **IndicVoices** (`2,683` train clips / `146.7 h`; `61` speaker-disjoint held-out clips / `3.1 h`, dropping read speech and monologues). Because IndicVoices telephony recordings arrive at 8 kHz narrowband while Mimi expects 24 kHz, the team resamples each channel to 16 kHz, restores bandwidth to 48 kHz with `sarulab-speech/sidon-v0.1` (`b3b02d8`), and downsamples to 24 kHz.

## Full-duplex spoken dialogue model training recipe and 600 H200 GPU-hour compute math {#full-duplex-spoken-dialogue-model-training}

Adapting Moshi into a Hindi **full-duplex spoken dialogue model** took **75.0 wall-clock hours** (**600 H200 GPU-hours**) on a single 8× NVIDIA H200 node (`141 GB` HBM3e per GPU) using `moshi-finetune`, PyTorch FSDP full-sharding, `bf16`, and gradient checkpointing. Peak memory stayed at **35.9 GB per GPU** during pretraining and **26.1 GB** during finetuning—meaning the memory footprint fits comfortably inside standard 80 GB H100/A100 GPUs as well, though wall-clock speed scales with GPU throughput.

| Parameter | Stage 1: Web Pretraining | Stage 2: Native Finetuning |
|---|---|---|
| Initialisation | `kyutai/moshiko-pytorch-bf16` (3 text groups reset) | Stage 1 step `6,843` |
| Corpus | `16,503.4 h` separated web stereo (`875,836` windows ≤100 s) | `146.7 h` train / `3.1 h` held-out IndicVoices (`149.8 h` total) |
| Batch (per GPU / global) | `16 / 128` windows (~2.4 h avg real audio/step) | `8 / 64` windows |
| Optimiser steps | `6,843` (1 epoch; `37.9 s`/step avg) | `1,000` (released checkpoint: **step 400**) |
| Peak learning rate | `3 × 10⁻⁵` (AdamW, β=(0.9, 0.95), wd 0.1, one-cycle 5% warm-up) | `2 × 10⁻⁶` Temporal / `4 × 10⁻⁶` Depth |
| Supervised real-audio tokens | `~6.7 B` (`9.85 B` padded window positions) | `≤0.72 B` |
| Wall-clock / GPU-hours | `72.0 h` / `576` H200 GPU-h | `3.0 h` / `24` H200 GPU-h |
| Peak VRAM per GPU | `35.9 GB` | `26.1 GB` |

*Source: arXiv:2612.40799 Tables 3 and 4. Both stages freeze Mimi and use `α = 100`, `λ_pad = 0.5`, seed `42`.*

Two loss dynamics from Section 4.3 matter for anyone reproducing this recipe on another language:

- **Stage 1 remained undertrained at 1 epoch:** Training loss dropped rapidly from `4.76` (step 10) to `~2.07` over the final 500 steps as the three reset text layers converged, while held-out loss on unseen native two-channel Hindi was **still falling** at step 6,843. Scaling the web corpus beyond 16.5k hours or training past one epoch remains an untapped lever.
- **Stage 2 overfits fast on 150 hours:** Held-out loss fell from `2.50` (step 50) to a broad floor between steps `350` and `450` (`2.292–2.296`, perplexity `~4.90`), then climbed back to `2.33` by step `1,000` while training loss kept dropping. The authors released the **step 400** checkpoint (`2.296` loss, `4.91` perplexity) after multi-turn listening checks and stopped well before step 1,000. By comparison, JoshTalks' Human-1 trained Stage 1 on 26,000 hours in roughly 13 hours on 8× H100 80 GB (~10,000 steps, batch 64) and ran Stage 2 on 990 curated hours to step 4,812.

## Full-duplex conversational speech models compared: Manushya-7B vs Human-1 benchmarks {#manushya-7b-vs-human-1-benchmarks}

Comparing **full-duplex conversational speech models** under identical hardware (`1× H200`, `bf16`), identical streaming harness, fixed single seed, and identical Moshi sampling (`audio temp 0.8 / top-k 250`, `text temp 0.7 / top-k 25`), **Manushya-7B** (`step 400`, `16,653.4 h` total audio) outperforms **Human-1** (`rev 73af99e`, `~26,000 h` native stereo) by **40 percentage points** on backchannel floor-holding (**95.0%** vs **55.0%**, exact McNemar `p = 0.00014`), while differences on pause handling and scripted service calls do not reach statistical significance.

<img src="/images/full-duplex-speech-model-manushya-7b/manushya-vs-human1-benchmarks.webp" alt="Side-by-side benchmark bar charts comparing Manushya-7B and Human-1: backchannel success 95.0 percent vs 55.0 percent (p=0.00014), pause handling 88.9 percent vs 66.7 percent, and scripted service call turns out of 204 showing 22 vs 16 strong replies, 8 vs 4 perfect replies, and 3 vs 5 looping replies" width="1540" height="623" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Paired benchmark results from arXiv:2612.40799 (Figure 1, Lingo Research Group, IIT Gandhinagar). Error bars on the left show 95% Wilson confidence intervals; only the n = 40 backchannel margin reaches statistical significance (p = 0.00014).*

| Metric | Human-1 (~26k h native) | Manushya-7B (16.5k h web + 150 h native) | Sample Size | p-value |
|---|---:|---:|---:|---:|
| Backchannel floor-holding (%) ↑ | 55.0 `[39.8, 69.3]` | **95.0** `[83.5, 98.6]` | `n = 40` | **0.00014** (McNemar) |
| Pause-handling success (%) ↑ | 66.7 `[35.4, 87.9]` | **88.9** `[56.5, 98.0]` | `n = 9` | 0.63 (McNemar) |
| Service-call mean turn score (1–5) ↑ | 1.72 | **1.74** | `204` turns | — |
| Service-call mean dialogue score (1–5) ↑ | 1.42 | **1.50** | `36` dialogues | — |
| Strong replies, score ≥ 4 (%) ↑ | 7.8% (`16/204`) | **10.8%** (`22/204`) | `204` turns | 0.39 (Fisher) |
| Perfect replies, score 5 (count) ↑ | 4 | **8** | `204` turns | 0.38 (Fisher) |
| Looping replies, rep ratio > 0.4 (%) ↓ | 2.5% (`5/204`) | **1.5%** (`3/204`) | `204` turns | 0.72 (Fisher) |

*Source: arXiv:2612.40799 Table 5 (authors' single-seed paired run; no independent third-party replications published as of December 30, 2026). Brackets show 95% Wilson intervals.*

Across the 40 backchannel clips, both models pass 21, Human-1 alone passes 1, and Manushya-7B alone passes **17**. In those 17 clips, Human-1 talks over the user for **2.5 to 15.7 seconds**, whereas Manushya-7B speaks for at most **1.9 seconds** and stays completely silent in 9 of them.

### Three evaluation caveats that narrow the headline gap

Reading the evaluation protocol alongside Human-1's model card surfaces three constraints that change how engineering teams should interpret the table:

1. **Both open models fail production service-call accuracy:** On the 9 scripted Hindi customer scenarios (gas booking, tailoring, travel, vegetables, milk delivery, hotel room; 4 samples each = 36 dialogues / 204 turns synthesized with Gemini 3.8 Flash TTS voice Kore and blind-judged by Gemini 3.8 Flash at `temperature = 0`), Manushya-7B averages **1.74/5** per turn and **1.50/5** per dialogue, with only **10.8%** strong replies (`≥4`). Human-1 averages **1.72/5** and **1.42/5** (`7.8%`), echoing JoshTalks' own human rubric where Human-1 hit ~85% human-like interaction but only ~53% appropriateness and ~42% completion. Listening discipline comes from stereo dialogue structure; task completion requires synthetic multi-stream instruction data—the same gap separating open Moshi checkpoints from commercial APIs like [GPT Live 1.2](/tutorials/gpt-live-1-2/) on Tau-Voice 2.0.
2. **Half of Full-Duplex-Bench remains unmeasured:** The listening suite tests only *restraint*—not seizing the floor during backchannels (`n = 40`) or internal pauses (`n = 9`). Section 6 of the paper explicitly leaves **turn-taking response speed** and **user-interruption yielding** to future work. A model biased toward staying quiet scores high on restraint while risking sluggish turn pickup; as our [Gemini Live Duplex 1 audit](/tutorials/gemini-live-duplex-1/) showed on LiveAV-Bench, backchannel dominance and barge-in stop speed often pull in opposite directions.
3. **Domain alignment and Human-1's training persona skew the comparison:** Listening stimuli come from the bandwidth-restored, speaker-disjoint held-out split of IndicVoices—unseen during training, yet drawn from the exact recording and `sidon-v0.1` restoration pipeline used in Manushya-7B's stage-2 finetuning. Meanwhile, in Table 6's milk-delivery dialogue, Human-1 scores `1/5` because it drops the shopkeeper role and announces *"our topic is the first day of college."* Checking `JoshTalksAI/Human-1`'s model card explains why: Human-1 was deliberately trained on **assigned topic-driven discussions** designed to steer users into structured topic chats, whereas Manushya-7B's stage-2 IndicVoices subset consists of **role-play and situational conversations**.

## Full-duplex spoken dialogue systems: running Manushya-7B, SAIL, and Indic-Duplex-Crawler {#running-manushya-7b-and-sail}

Teams prototyping **full-duplex spoken dialogue systems** or extending this pipeline to other Indic or low-resource languages get three public artifacts from the release—model weights, a 1,000-hour stereo subset, and the end-to-end curation codebase—under permissive open licenses (`CC BY 4.0` and `MIT`), subject to clear engineering and legal boundaries.

| Artifact | Repository | Scale / Spec | License |
|---|---|---|---|
| **Manushya-7B weights** | `LingoIITGN/Manushya-7B` | `15.3 GB` `model_bf16.safetensors`, frozen `mimi.safetensors`, 32k `tokenizer_hindi.model`, `config.json` (`fp16` listed as coming soon) | CC BY 4.0 |
| **SAIL stereo corpus** | `LingoIITGN/SAIL` | `1,000.199 h` (`8,184` sessions, `11,489,917` words), 24 kHz 16-bit PCM stereo WAV + Moshi word-alignment JSON sidecars | CC BY 4.0 |
| **Indic-Duplex-Crawler** | `lingo-iitgn/Indic-Duplex-Crawler` | `duplex_corpus.py`, `dialogue_sidon_infer.py`, `to_moshi.py`, `nemo_audio.py`, starter LoRA YAML generator | MIT |

### Quickstart commands for weights, SAIL, and pipeline reuse

Loading the **SAIL** corpus through Hugging Face `datasets` takes two lines, while Moshi trainers can read `data/sail_XXXXXX.wav` directly alongside `alignments/sail_XXXXXX.json`:

```python
from datasets import load_dataset

ds = load_dataset("LingoIITGN/SAIL")
print(ds["train"][0]["id"], ds["train"][0]["audio"]["sampling_rate"])
```

To crawl and prepare a new stereo corpus with `Indic-Duplex-Crawler` (requires Python 3.10+, CUDA GPU, `ffmpeg`, a free-tier `NVIDIA_API_KEY` for Nemotron Omni, and Hugging Face access to gated `pyannote/speaker-diarization-3.1`, `sarulab-speech/DialogueSidon`, `bodhan-ai/indic-transcribe-core`, and `ai4bharat/indicwav2vec-hindi`):

```bash
git clone https://github.com/lingo-iitgn/Indic-Duplex-Crawler.git
cd Indic-Duplex-Crawler
pip install -r requirements.txt

# 1. Discover CC BY candidates and run VAD + Nemotron Omni + pyannote + DialogueSidon
python duplex_corpus.py discover --query "hindi podcast interview" --limit 200 --out urls.txt
python duplex_corpus.py run --urls urls.txt --root ./corpus --gpus 0 --cc-only

# 2. Generate per-channel word timestamps and convert to moshi-finetune layout
python duplex_corpus.py transcribe --root ./corpus --gpus 0,1,2,3
python to_moshi.py --root ./corpus --out ./moshi_data
```

For inference, `model_bf16.safetensors` (`15.3 GB`) runs faster than real time (`<80 ms` per frame) on a single modern `bf16` GPU (A100, H100, H200, or L40S, mirroring single-node serving footprints we tracked for open speech models in our [ZONOS3-Small H100/H200 deployment review](/tutorials/zonos3-small-benchmarks/)). Serving uses the standard `moshi.server` entry point with `--moshi-weight`, `--mimi-weight`, and `--tokenizer`, paired with an incremental UTF-8 stream decoder for Hindi byte-fallback tokens. Any production deployment still needs echo cancellation, jitter buffering, and state handoffs covered in [Real-Time Voice Agents Are Distributed Systems](/tutorials/real-time-voice-agents-distributed-systems/).

### Practical boundaries before adapting to another language

- **Stage-2 native stereo finetuning is mandatory to clear vocoder artefacts:** Because `DialogueSidon` resynthesises speech and was trained mainly on English, inspect `spk0.wav` and `spk1.wav` end-to-end for speaker-swap drift and budget 100–200 hours of native two-channel recordings (bandwidth-restored to 24 kHz if telephony) with early stopping on held-out loss.
- **Filter fallback clips before timestamp-sensitive training:** Exclude clips flagged `suspect_language: true` (`<50%` Devanagari) or transcribed via `faster-whisper` fallback, and build frame alignment on CTC word start times because `end_fix: v1` end times remain heuristic estimates.
- **Account for platform ToS and consent:** Section 7 of the paper and the crawler README both note that automated YouTube downloading can violate platform Terms of Service independently of a video's Creative Commons tag, and uploader licensing does not equal individual speaker consent. Both Manushya-7B and SAIL are released strictly for research, with explicit prohibitions against voice cloning, impersonation, and undisclosed automated calling.

## References {#references}

1. Indrayudh Mandal, Vandan Raval, and Mayank Singh (Lingo Research Group, IIT Gandhinagar), *Manushya-7B: Full-Duplex Spoken Dialogue in Hindi*, arXiv:2612.40799v1, December 24, 2026 — [https://arxiv.org/abs/2612.40799](https://arxiv.org/abs/2612.40799)
2. Lingo Research Group, IIT Gandhinagar, *LingoIITGN/Manushya-7B Model Card & Config*, Hugging Face (CC BY 4.0) — [https://huggingface.co/LingoIITGN/Manushya-7B](https://huggingface.co/LingoIITGN/Manushya-7B)
3. Lingo Research Group, IIT Gandhinagar, *LingoIITGN/SAIL: Stereo Audio in Indic Languages (1,000h)*, Hugging Face Dataset (CC BY 4.0) — [https://huggingface.co/datasets/LingoIITGN/SAIL](https://huggingface.co/datasets/LingoIITGN/SAIL)
4. Lingo Research Group, IIT Gandhinagar, *Indic-Duplex-Crawler (SAIL-Lingo) Curation Pipeline*, GitHub (MIT) — [https://github.com/lingo-iitgn/Indic-Duplex-Crawler](https://github.com/lingo-iitgn/Indic-Duplex-Crawler)
5. Bhaskar Singh, Shobhit Banga, and Pranav Sharma (JoshTalks), *JoshTalksAI/Human-1 Model Card & Architecture*, Hugging Face (CC BY 4.0, rev `73af99e`) — [https://huggingface.co/JoshTalksAI/Human-1](https://huggingface.co/JoshTalksAI/Human-1)


