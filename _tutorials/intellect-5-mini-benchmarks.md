---
layout: article-sky
article_variant: research-review
lang: en
title: "INTELLECT-5-mini Benchmarks: UncheatableEval Pareto Claims, Code Loss, and TPP Limits"
seo_title: "INTELLECT-5-mini Benchmarks: Code Loss & Compute Multipliers"
description: "INTELLECT-5-mini benchmarks on UncheatableEval and internal code: 0.3485 bpb code loss, 82.9x DeepSeek-V4 Pro claims, TPP sensitivity, and release status."
keywords: "intellect 5 mini, bits per byte, bits per byte llm, intellect 5 mini benchmarks, prime intellect pretraining"
tags: [prime-intellect, open-weights, benchmarks, pretraining, moe]
categories: [frontier-research]
permalink: /tutorials/intellect-5-mini-benchmarks/
thumbnail: "/images/intellect-5-mini-benchmarks/cover.jpg"
og_image: "/images/intellect-5-mini-benchmarks/cover.jpg"
date: 2026-12-24
last_modified_at: 2026-12-24
author_name: "AgentsPulse Editorial Team"
cover_alt: "Official Prime Intellect launch visual for INTELLECT-5-mini showing its loss-versus-compute Pareto curve at 1x relative FLOPs against peer open models spanning 10x to 100x compute"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Pretraining benchmark audit"
research_scope: "Prime Intellect INTELLECT-5-mini research post and embedded 28-model interactive chart datasets (Dec 22, 2026) · Jellyfish042/UncheatableEval-2026-10 repository · SotAnalysis independent benchmark index check (Dec 24, 2026)"
scope_note: "Audits Prime Intellect's self-reported UncheatableEval-2026-10 and internal code bits-per-byte results across all 28 compared base models, including tokens-per-active-parameter (TPP) sensitivity and contamination filtering. Weights, architecture details, and third-party downstream runs remain unpublished as of December 24, 2026."
dek: "Prime Intellect's three-person pretraining team trained INTELLECT-5-mini—an 87B-total, 3.6B-active MoE base model—on 5.5 trillion tokens in 5.5 days across 1,024 H100s at 91.6% goodput with heavy AI-agent automation. Its 0.3485 bits-per-byte UncheatableEval code score edges out DeepSeek-V4 Pro at roughly 1/80th the estimated FLOPs, yet the underlying 28-model dataset tells a narrower story: INTELLECT-5-mini ranks 11th overall, trails DeepSeek-V4 Pro by 20.2 milli-bpb on Prime Intellect's own internal code benchmark, and still ships without public weights or downstream task scores."
key_takeaways:
  - "On filtered UncheatableEval-2026-10 (5,525 of 7,500 documents), INTELLECT-5-mini reaches 0.5540 bits per byte (bpb) overall (11th of 28 base models) and 0.3485 bpb on code (0.34725 EMA), edging out DeepSeek-V4 Pro (0.3487 bpb, 81.7× estimated FLOPs) on code while trailing it by 41.5 milli-bpb overall (0.5125 bpb)."
  - "On Prime Intellect's internal code benchmark (16K context, private files plus recent public edits), INTELLECT-5-mini finishes 10th of 28 at 0.3467 bpb—behind DeepSeek-V4 Pro (0.3265, −20.2 mBPB) and Hy4 Flash (0.3201, −26.6 mBPB), and statistically tied with Inkling 2 Mini (0.3461, 95% CI [−4.7, +3.5])."
  - "Matching every peer to INTELLECT-5-mini's 1,528 tokens per active parameter (TPP) cuts compute multipliers over overtrained small models sharply (Qwen3-Coder-Next drops from 23.5× to 7.2× on code) while widening gaps over lower-TPP giants (DeepSeek-V4 Pro rises from 82.9× to 188×)."
  - "Two models with unpublished token counts—Hy4 Flash (0.3055 bpb, 0.64× predicted code multiplier) and looped-Transformer Inkling 2 Mini (0.3089 bpb, 0.19×)—sit below INTELLECT-5-mini's code efficiency curve under Prime Intellect's FLOPs formula."
  - "Prime Intellect reports 91.6% goodput across 1,024 H100s over 5.5 days with zero manual infrastructure interventions, using an operator agent and agent-written GPU kernels, though open weights, architecture specs, and downstream benchmarks await the 2027 technical report and larger INTELLECT-5 release."
article_toc:
  - id: "intellect-5-mini-benchmarks"
    label: "UncheatableEval Benchmarks"
  - id: "intellect-5-mini-internal-code-benchmark"
    label: "Internal Code Ranking"
  - id: "intellect-5-mini-compute-multipliers"
    label: "Compute Multipliers & TPP"
  - id: "intellect-5-mini-pretraining-run"
    label: "1,024-H100 Agent Run"
  - id: "bits-per-byte-llm-evaluation"
    label: "BPB & Memorization Audit"
  - id: "intellect-5-mini-weights-release-date"
    label: "Weights & Release Status"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/intellect-4-benchmarks/"
    title: "INTELLECT-4 Benchmarks & RLM Harness"
    description: "Prime Intellect's earlier 284B/13B MoE post-trained on DeepSeek-V4-Flash-Base across 14 agent suites."
  - url: "/tutorials/best-open-weight-models/"
    title: "Best Open Weight Models (Dec 2026)"
    description: "Frontier lag, agent benchmarks, and self-hosting economics across open-weight releases."
  - url: "/tutorials/inkling-2-small/"
    title: "Inkling 2 Small Benchmarks & Pricing"
    description: "Thinking Machines' open-weight sibling to Inkling 2 Mini."
---
Prime Intellect released the first pretraining results for INTELLECT-5-mini on December 22, 2026: an 87B-parameter Mixture-of-Experts base model with 3.6B active parameters per token, trained from scratch on 5.5 trillion tokens in five and a half days on 1,024 NVIDIA H100 GPUs. Unlike [INTELLECT-4](/tutorials/intellect-4-benchmarks/), which post-trained a `DeepSeek-V4-Flash-Base` checkpoint four days earlier, INTELLECT-5-mini marks Prime Intellect's first full-stack pretraining run—built by a three-person team working alongside autonomous research agents, custom agent-written GPU kernels, and a cluster operator agent that held 91.6% goodput with zero manual infrastructure interventions.

Social coverage immediately focused on a single headline: matching DeepSeek-V4 Pro's code loss with roughly 1/80th of the pretraining FLOPs. Auditing the full 28-model interactive dataset embedded in Prime Intellect's research post shows where that claim holds and where it narrows. INTELLECT-5-mini edges out DeepSeek-V4 Pro on filtered UncheatableEval Code (0.3485 vs. 0.3487 bits per byte), yet finishes 11th overall across all domains (41.5 milli-bpb behind DeepSeek-V4 Pro) and 10th on Prime Intellect's own internal code benchmark (20.2 milli-bpb behind DeepSeek-V4 Pro). Every score below comes from Prime Intellect's December 22 primary post and chart data; SotAnalysis lists zero third-party runs as of December 24, 2026, and weights remain unpublished.

## INTELLECT-5-mini Benchmarks: UncheatableEval Overall vs Code Loss {#intellect-5-mini-benchmarks}

On filtered `UncheatableEval-2026-10` (5,525 of 7,500 documents across 15 domains), INTELLECT-5-mini finishes 11th of 28 open base models at 0.5540 bits per byte (bpb) overall and 6th on code at 0.3485 bpb (0.34725 with exponential moving average weights), using roughly 1.19 × 10²³ estimated FLOPs.

<img src="/images/intellect-5-mini-benchmarks/uncheatable-all-pareto.png" alt="UncheatableEval overall loss in bits per byte versus estimated pretraining FLOPs on a log scale for 28 open base models, highlighting INTELLECT-5-mini at 0.5540 bpb and 1.19e23 FLOPs alongside raw and EMA training curves" width="1600" height="1034" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*UncheatableEval-2026-10 overall loss (bits per byte, lower is better) vs. estimated pretraining FLOPs (6 × active parameters × training tokens) across 5,525 filtered documents. Solid dots mark models with published token counts; hollow diamonds mark estimated or partial token counts; dashed black curve tracks INTELLECT-5-mini EMA weights. Figure: Prime Intellect (Dec 22, 2026).*

Lower bits per byte means a model assigns higher probability to unseen text, normalizing across different tokenizers so a 3.6B-active MoE can be compared directly against dense 32B or trillion-parameter base models. Across the seven UncheatableEval subsets reported in Prime Intellect's dataset, INTELLECT-5-mini's raw 5.5T checkpoint records 0.5540 bpb overall (5,525 docs), 0.3485 on Code (894 files), 0.4964 on Papers (2,196 arXiv and bioRxiv papers), 0.5990 on Wikipedia (740 articles), 0.6232 on News (320 BBC articles), 0.6717 on Markdown (409 GitHub files), and 0.8412 on Fiction (966 AO3 works).

| Base Model | Active / Total | Training Tokens | Est. FLOPs vs. INTELLECT-5-mini | UncheatableEval All (bpb ↓) | UncheatableEval Code (bpb ↓) | UncheatableEval Papers (bpb ↓) |
|---|---|---|---|---|---|---|
| Hy4 Flash | 11.3B / 220B | 17.26T (est.) | 9.9× | **0.5013** | **0.3055** | **0.4519** |
| ERNIE 5.5 Flash | 14B / 280B | 33.5T | 23.7× | 0.5042 | 0.3176 | 0.4603 |
| DeepSeek-V4 Pro | 49B / 1,600B | 33T | 81.7× | 0.5125 | 0.3487 | 0.4712 |
| Nemotron 3 Ultra | 55B / 550B | 20T | 55.6× | 0.5188 | 0.3391 | 0.4684 |
| Marin Mochi | 23B / 535B | 18.2T | 21.1× | 0.5235 | 0.3569 | 0.4711 |
| DeepSeek-V4 Flash | 13B / 284B | 32T | 21.0× | 0.5277 | 0.3628 | 0.4812 |
| MiMo-V2.5 | 15B / 310B | 48T | 36.4× | 0.5341 | 0.3465 | 0.4898 |
| GLM-4.5 | 32B / 355B | 23T | 37.2× | 0.5429 | 0.3669 | 0.4983 |
| Nemotron 3.5 Super VL | 12B / 120B | 21T (partial) | 12.7× | 0.5447 | 0.3565 | 0.4923 |
| Nemotron 3 Super | 12B / 120B | 25T | 15.2× | 0.5501 | 0.3676 | 0.4963 |
| **INTELLECT-5-mini** | **3.6B / 87B** | **5.5T** | **1.0×** | **0.5540** | **0.3485** | **0.4964** |
| Inkling 2 Mini | 5.4B / 26.4B | 8.25T (est.) | 2.3× | 0.5588 | 0.3089 | 0.5022 |
| Step 3.5 Flash | 11B / 196B | 17.6T | 9.8× | 0.5593 | 0.3846 | 0.5116 |
| Gemma 4 31B | 30.7B / 30.7B | 46.9T (est.) | 72.7× | 0.5677 | 0.3892 | 0.5250 |
| Qwen3.5 35B-A3B | 3B / 35B | 4.58T (est.) | 0.69× | 0.5815 | 0.4096 | 0.5197 |
| Qwen3-Coder-Next | 3B / 80B | 15T (partial) | 2.3× | 0.5927 | 0.3986 | 0.5372 |
| Gemma 4 26B-A4B | 3.8B / 25.2B | 5.81T (est.) | 1.11× | 0.5927 | 0.4092 | 0.5485 |
| Qwen3 30B-A3B | 3.3B / 30.5B | 36T | 6.0× | 0.6041 | 0.4219 | 0.5460 |

*Source: Prime Intellect INTELLECT-5-mini interactive UncheatableEval-2026-10 dataset (Dec 22, 2026; 5,525 of 7,500 docs retained after filtering). "est." denotes unpublished token counts assumed at INTELLECT-5-mini's 1,528 tokens per active parameter; "partial" denotes published pretraining lower bounds.*

### INTELLECT-5-mini vs DeepSeek-V4 Pro, Marin Mochi, and Small MoE Peers

The gap between overall text loss and code loss explains why INTELLECT-5-mini looks stronger in code-heavy charts than in general-domain rankings. Nine of the ten models that beat INTELLECT-5-mini overall spent more than 12× its estimated FLOPs (Hy4 Flash sits at 9.9× under the assumed 1,528-TPP formula). Against DeepSeek-V4 Pro—a 1,600B-total, 49B-active MoE in the same family as [DeepSeek V4.1 Flash](/tutorials/deepseek-v4-1-flash-1214-benchmarks/)—INTELLECT-5-mini wins by 0.0002 bpb on UncheatableEval Code (0.3485 vs. 0.3487) yet trails by 0.0415 bpb overall (0.5540 vs. 0.5125) and 0.0252 bpb on scientific papers (0.4964 vs. 0.4712).

Among comparable 3B-to-4B active-parameter MoE models—a tier tracked across our [open-weight model benchmarks](/tutorials/best-open-weight-models/) and [Qwen 4 35B A3B evaluation](/tutorials/qwen-4-35b-a3b-benchmarks/)—INTELLECT-5-mini opens a wide lead on both overall and code loss. It beats Qwen3.5 35B-A3B (0.5815 overall, 0.4096 code), Qwen3-Coder-Next (0.5927 overall, 0.3986 code), Gemma 4 26B-A4B (0.5927 overall, 0.4092 code), and Kimi Linear 48B-A3B (0.5991 overall, 0.4199 code) by roughly 27 to 61 milli-bpb on code. Part of that advantage reflects higher total capacity (87B total parameters vs. 25B–48B for most small MoEs), though INTELLECT-5-mini also beats the 80B-total Qwen3-Coder-Next by 50.1 milli-bpb on code and 38.7 milli-bpb overall.

## INTELLECT-5-mini Internal Code Benchmark: Ranking Among 28 Open Base Models {#intellect-5-mini-internal-code-benchmark}

On Prime Intellect's internal code benchmark (16K context, equally weighting private repository files and very recent public repository edits), INTELLECT-5-mini ranks 10th of 28 base models at 0.3467 bpb—trailing DeepSeek-V4 Pro by 20.2 milli-bpb while outperforming Nemotron 3.5 Super VL, Gemma 4 31B, and every 3B-active peer.

| Rank | Base Model | Active / Total | Internal Code (bpb ↓) | Gap vs. INTELLECT-5-mini (mBPB) | 95% Resample CI | Est. FLOPs Ratio |
|---|---|---|---|---|---|---|
| 1 | Hy4 Flash | 11.3B / 220B | **0.3201** | −26.6 | [−32.5, −21.0] | 9.9× (est.) |
| 2 | DeepSeek-V4 Pro | 49B / 1,600B | 0.3265 | −20.2 | [−28.6, −12.7] | 81.7× |
| 3 | ERNIE 5.5 Flash | 14B / 280B | 0.3280 | −18.7 | [−24.6, −13.5] | 23.7× |
| 4 | Nemotron 3 Ultra | 55B / 550B | 0.3322 | −14.5 | [−22.6, −7.7] | 55.6× |
| 5 | DeepSeek-V4 Flash | 13B / 284B | 0.3352 | −11.5 | [−19.6, −4.3] | 21.0× |
| 6 | MiMo-V2.5 | 15B / 310B | 0.3398 | −6.9 | [−13.1, −1.2] | 36.4× |
| 7 | Marin Mochi | 23B / 535B | 0.3403 | −6.4 | [−14.1, +0.2] | 21.1× |
| 8 | GLM-4.5 | 32B / 355B | 0.3405 | −6.2 | [−14.2, +0.8] | 37.2× |
| 9 | Inkling 2 Mini | 5.4B / 26.4B | 0.3461 | −0.6 | [−4.7, +3.5] | 2.3× (est.) |
| **10** | **INTELLECT-5-mini** | **3.6B / 87B** | **0.3467** | **0** | **—** | **1.0×** |
| 11 | Nemotron 3.5 Super VL | 12B / 120B | 0.3515 | +4.9 | [−0.5, +9.5] | 12.7× (partial) |
| 12 | Nemotron 3 Super | 12B / 120B | 0.3555 | +8.8 | [+2.1, +14.6] | 15.2× |
| 15 | Step 3.5 Flash | 11B / 196B | 0.3605 | +13.8 | [+7.5, +19.7] | 9.8× |
| 16 | Gemma 4 31B | 30.7B / 30.7B | 0.3611 | +14.4 | [+5.3, +24.8] | 72.7× (est.) |
| 18 | Qwen3-Coder-Next | 3B / 80B | 0.3686 | +21.9 | [+13.9, +28.9] | 2.3× (partial) |
| 19 | Gemma 4 26B-A4B | 3.8B / 25.2B | 0.3737 | +27.0 | [+19.3, +35.5] | 1.11× (est.) |
| 22 | Qwen3.5 35B-A3B | 3B / 35B | 0.3864 | +39.7 | [+33.9, +45.1] | 0.69× (est.) |

*Source: Prime Intellect Internal Code Benchmark table (Dec 22, 2026). All models scored on identical bytes at 16K context (4K for Marin 32B); negative gaps favor the comparison model in thousandths of a bit per byte (mBPB), with 95% confidence intervals across repository resamples.*

This second table is the single cleanest reality check on the viral "matches DeepSeek-V4 Pro" narrative. On UncheatableEval Code (894 retained files), INTELLECT-5-mini edges out DeepSeek-V4 Pro by 0.2 mBPB (0.3485 vs. 0.3487) and beats DeepSeek-V4 Flash by 14.3 mBPB (0.3628). On Prime Intellect's private-plus-recent-edit benchmark, both DeepSeek models flip ahead by wide, statistically significant margins: DeepSeek-V4 Pro leads by 20.2 mBPB (95% CI [−28.6, −12.7]) and DeepSeek-V4 Flash leads by 11.5 mBPB (95% CI [−19.6, −4.3]). Even Marin Mochi (−6.4 mBPB) and GLM-4.5 (−6.2 mBPB) move ahead of INTELLECT-5-mini, though their 95% resample intervals cross zero.

At the same time, INTELLECT-5-mini stays clearly ahead of much larger mid-tier models on the internal suite. It beats Nemotron 3 Super (12B/120B, 15.2× FLOPs) by 8.8 mBPB, Step 3.5 Flash (11B/196B, 9.8×) by 13.8 mBPB, dense Gemma 4 31B (72.7× est.) by 14.4 mBPB, and Qwen3-Coder-Next (3B/80B) by 21.9 mBPB, with non-overlapping 95% confidence intervals in every case. Prime Intellect notes that every model was scored on identical byte spans—even splitting prompt boundaries for Motif 3 where its tokenizer otherwise merged or dropped whitespace—and explicitly chose to favor disadvantaging INTELLECT-5-mini over leaving suspected memorization in the public-edit half.

## INTELLECT-5-mini Compute Multipliers: How TPP Normalization Changes the 82.9x Claim {#intellect-5-mini-compute-multipliers}

Prime Intellect's headline 82.9× predicted (88.1× observed EMA) compute multiplier over DeepSeek-V4 Pro measures how many times more FLOPs DeepSeek-V4 Pro spent than INTELLECT-5-mini needed to match its UncheatableEval Code loss—and that ratio moves sharply once you adjust for each model's tokens per active parameter (TPP).

<img src="/images/intellect-5-mini-benchmarks/uncheatable-code-pareto.png" alt="UncheatableEval Code loss in bits per byte versus relative estimated pretraining FLOPs on a log scale, showing INTELLECT-5-mini reaching 0.3485 bpb at 1x FLOPs on the same loss line as DeepSeek-V4 Pro near 82x FLOPs" width="1600" height="759" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*UncheatableEval-2026-10 Code loss (bits per byte, lower is better) vs. estimated pretraining FLOPs relative to INTELLECT-5-mini (1× = 1.19 × 10²³ FLOPs) across 894 filtered code files. Solid dots indicate published training token counts; hollow diamonds indicate estimated or partial token counts. Figure: Prime Intellect (Dec 22, 2026).*

Prime Intellect computes two multipliers per peer: a **predicted multiplier** derived by fitting a scaling curve across smaller runs anchored to INTELLECT-5-mini's unaveraged 5.5T checkpoint, and an **EMA match multiplier** measured from the first checkpoint where INTELLECT-5-mini's exponential moving average weights reached or beat that peer's loss. Across 81 model-domain targets (27 models × Overall, Code, Papers), INTELLECT-5-mini's EMA checkpoints hit 57 targets, beating the scaling-law prediction on 42 of them. On UncheatableEval Code, EMA matched Marin Mochi (0.3569 bpb) at 3.02T tokens—2.6% of Marin Mochi's estimated compute, for a 38.5× observed multiplier (vs. 32.9× predicted)—and matched DeepSeek-V4 Pro at 5.1T tokens (88.1× observed vs. 82.9× predicted).

| Peer Base Model | Est. FLOPs vs. INTELLECT-5-mini | Code Predicted Multiplier | Code EMA Match | Code Multiplier at Matched 1,528 TPP | Overall Predicted Multiplier |
|---|---|---|---|---|---|
| DeepSeek-V4 Pro | 81.7× | 82.9× | 88.1× (at 5.1T) | **188×** | 13.0× (no EMA match) |
| DeepSeek-V4 Flash | 21.0× | 44.0× | 55.5× | 27.3× | 6.8× (no EMA match) |
| Marin Mochi | 21.1× | 32.9× | 38.5× (at 3.02T) | 63.5× | 5.7× (no EMA match) |
| Nemotron 3 Ultra | 55.6× | 32.9× | No EMA match | 138× | 11.9× (no EMA match) |
| Step 3.5 Flash | 9.8× | 56.2× | 61.6× | 53.6× | 12.1× |
| Laguna M.1 | 34.8× (partial) | 267× | 317× | 313× | 116× |
| Qwen3-Coder-Next | 2.3× (partial) | 23.5× | 23.3× | **7.2×** | 9.8× (3.0× at 1,528 TPP) |
| Qwen3 30B-A3B | 6.0× | 151× | 82.0× | **21.2×** | 38.3× (5.4× at 1,528 TPP) |
| Hy4 Flash | 9.9× (est.) | **0.64×** | No EMA match | **0.64×** | **0.90×** (no EMA match) |
| Inkling 2 Mini | 2.3× (est.) | **0.19×** | No EMA match | **0.19×** | 2.7× (2.6× EMA) |

*Source: Prime Intellect interactive compute-multiplier dataset (`blob_5`, Dec 22, 2026). Matched-TPP sensitivity recomputes each peer's FLOPs at 1,528 tokens per active parameter while holding measured loss fixed.*

That sensitivity column reveals a subtle distortion built into raw FLOPs comparisons. Small inference-optimized models are routinely overtrained far past Chinchilla-optimal token budgets to lower serving cost—Qwen3 30B-A3B trained on 36T tokens across 3.3B active parameters (~10,909 TPP, more than 7× INTELLECT-5-mini's 1,528 TPP), and Qwen3-Coder-Next trained on at least 15T tokens across 3B active parameters (5,000+ TPP). Diminishing returns on those extra tokens inflate raw FLOPs multipliers: once Prime Intellect normalizes budgets to 1,528 TPP, the predicted code multiplier over Qwen3 30B-A3B drops from 151× to 21.2×, and over Qwen3-Coder-Next from 23.5× to 7.2× (overall drops from 9.8× to 3.0×). Conversely, frontier giants trained at lower TPP than INTELLECT-5-mini—DeepSeek-V4 Pro sits near 673 TPP (33T tokens / 49B active) and Nemotron 3 Ultra near 364 TPP—see their normalized code multipliers jump to 188× and 138×. As Prime Intellect cautions, this toggle is strictly a sensitivity check, since it holds measured loss constant rather than predicting what loss a peer would achieve at a different token count.

### Why Hy4 Flash and Inkling 2 Mini Sit Below INTELLECT-5-mini on Code

Hidden inside the full 27-model multiplier table are two exceptions where INTELLECT-5-mini's own scaling curve predicts it would need *more* compute than the peer to match code loss: **Hy4 Flash** (0.3055 bpb, predicted multiplier 0.64× on code and 0.90× overall) and **Inkling 2 Mini** (0.3089 bpb, predicted multiplier 0.19× on code, though INTELLECT-5-mini still beats Inkling 2 Mini overall at 0.5540 vs. 0.5588).

Both cases come with major accounting caveats that Prime Intellect documents openly. Neither Hy4 Flash (11.3B active text parameters / 220B total) nor Inkling 2 Mini (5.4B active / 26.4B total, from the same Thinking Machines family as [Inkling 2 Small](/tutorials/inkling-2-small/)) publishes training token counts, so Prime Intellect conservatively plugged in its own 1,528 TPP ratio—even though six of the seven small models (<6B active) that *do* publish token counts used more than double that ratio. Inkling 2 Mini introduces an additional complication: it uses a looped Transformer architecture (similar to the weight-tying recurrence examined in our [GLM-5.4 Loop Transformer analysis](/tutorials/glm-5-4-loop-transformer/)) plus pruning and distillation from a larger parent model, making the simple `6 × active_params × tokens` formula unreliable as a true compute denominator.

## INTELLECT-5-mini Pretraining Run: 1,024 H100s, 91.6% Goodput, and Agent Automation {#intellect-5-mini-pretraining-run}

Three researchers—Elie Bakouch, Sebastian Müller, and Garrett Goon—trained INTELLECT-5-mini on 5.5 trillion tokens across 1,024 NVIDIA H100 GPUs in 5.5 days, reaching 91.6% goodput with zero manual infrastructure interventions by delegating experiment sweeps, custom GPU kernels, and cluster operations to AI agents.

Prime Intellect formed its pretraining team less than two months before publishing these results, moving from post-training external checkpoints ([INTELLECT-4](/tutorials/intellect-4-benchmarks/) built on DeepSeek-V4-Flash-Base) to owning the full pretraining stack. That timeline only fit a three-person team because agents handled three high-overhead loops in parallel:

- **Multidimensional scaling-ladder research**: Human researchers formulated hypotheses and experimental grids while autonomous agents implemented changes, tuned baselines, ran parallel ablations, and investigated metric anomalies, letting the team revise nearly every pipeline component multiple times in weeks.
- **Agent-authored GPU kernels**: Prime Intellect states that AI agents wrote and optimized most of the custom GPU kernels used during the 87B/3.6B MoE run.
- **Autonomous cluster operation**: Throughout the full 5.5-day training run—including a learning-rate decay phase over the final 1.1T tokens (4.4T to 5.5T)—an operator agent continuously monitored all 1,024 H100s, diagnosed training-metric anomalies, scheduled evaluations across 82 checkpoints, and executed failure recovery automatically.

One minor spec detail appears across Prime Intellect's launch channels: the research post and interactive tables specify **3.6B active parameters** (matching the `1.19 × 10²³` FLOPs figure: `6 × 3.6 × 10⁹ × 5.5 × 10¹² = 1.188 × 10²³`), while Elie Bakouch's X post rounds to "3.7B active" and the company's summary post writes "(3B/87B MoE)". What Prime Intellect has not yet published is the engineering blueprint behind the run—model architecture specifics, optimizer choices, data mixture ratios, kernel speedups, and which agent frameworks or model backends drove the research swarm are all deferred to the upcoming technical report.

## Bits per Byte LLM Evaluation: Contamination Filtering and Memorization Spikes {#bits-per-byte-llm-evaluation}

Evaluating a bits per byte LLM benchmark reliably requires stripping out hidden overlap even on newly published corpora: Prime Intellect removed 1,975 of 7,500 `UncheatableEval-2026-10` documents—including 1,106 of 2,000 code files—using both corpus matching and a 5% single-checkpoint loss-drop filter across all 82 checkpoints.

<img src="/images/intellect-5-mini-benchmarks/edith-stein-memorization.png" alt="Line chart tracking percentage loss change on the Edith Stein Wikipedia bibliography relative to checkpoint zero before two training exposures, showing a 15.3 percent drop after the first read and 11.3 percent after the second before decaying back toward baseline over 12 checkpoints" width="1600" height="585" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*Loss change on the Edith Stein Wikipedia bibliography relative to the last checkpoint before INTELLECT-5-mini read an older Edith Stein article sharing ~75% of 8-token sequences. Blue solid line = first exposure (−15.3% at checkpoint +1); black dashed line = second exposure (−11.3% at checkpoint +1), decaying back toward baseline across +12 checkpoints. Figure: Prime Intellect (Dec 22, 2026).*

Prime Intellect's contamination audit offers concrete empirical data on how memorization behaves during pretraining—and why "recently published" datasets still leak:

- **Delayed decay after single exposures**: Even though the Wikipedia page *Bibliography of Edith Stein* appeared inside UncheatableEval, roughly 75% of its 8-token sequences overlapped with an older Edith Stein Wikipedia article seen twice during pretraining. Loss plunged 15.3% after the first read and 11.3% after the second, then decayed gradually back toward the pre-exposure curve over the next 12 checkpoints.
- **Strong leakage in papers, weak leakage across GitHub repos**: Measuring median next-checkpoint loss change relative to category medians across related training documents, Prime Intellect found strong memorization effects in papers and general text (41 of 60 exact same-paper matches triggered the ≥5% drop filter, as did 24 of 34 documents with 80%–100% text overlap). On GitHub repositories, related exposure moved loss far less: −3.3% for matching text in the original repo (5 docs, 95% CI [−13.0%, −1.1%]), −3.6% for another version of the same file (8 docs), −2.8% for a copy in another repo (88 docs), and +0.3% (slightly higher loss) when reading a different file from the same repository.
- **One-sided filtering penalty**: Because Prime Intellect only had access to its own training corpus and 82 checkpoints, it could filter out documents INTELLECT-5-mini found easy—raising INTELLECT-5-mini's reported loss on the remaining 5,525 documents—without performing the same overlap removal for the 27 comparison models.

### Perplexity Limits: Base Models Only, Late-2026 Commits, and Missing Downstream Tests

Even cleanly filtered bits-per-byte loss leaves three gaps that matter before anyone treats INTELLECT-5-mini as a proven coding or reasoning model. First, every comparison covers **base checkpoints only**; post-training typically raises perplexity on raw next-byte prediction, and Prime Intellect skipped base-recovery fine-tuning for models without public base weights. Second, perplexity rankings shift with data recency and compressibility: in a separate 17-repository test comparing early-2025 commits against late-2026 commits, every model recorded higher loss on newer code, with smaller increases for INTELLECT-5-mini and Inkling 2 Mini. Prime Intellect notes that newer commits were less repetitive and harder to compress, while older commits were more likely to overlap with peers' pretraining corpora—and filtering commits by explicit AI-assistance markers barely changed the trend. Third, no downstream task benchmarks (SWE-bench, Terminal-Bench, AIME, or agent tool-use suites) exist yet for INTELLECT-5-mini, leaving open how well its 3.6B-active MoE converts low base perplexity into post-trained RL gains.

## INTELLECT-5-mini Weights and Release Date: What Is Public Today {#intellect-5-mini-weights-release-date}

As of December 24, 2026, INTELLECT-5-mini has no public Hugging Face weights, no published architecture specification, and no independent third-party benchmark runs; Prime Intellect is currently pretraining a larger INTELLECT-5 model targeted for open release alongside a full technical report in early 2027.

For engineering teams deciding what to act on today, the practical boundary is straightforward:

- **Available now**: Prime Intellect's December 22 research blog, interactive 28-model UncheatableEval-2026-10 and internal code datasets, and the earlier MIT-licensed [INTELLECT-4](/tutorials/intellect-4-benchmarks/) checkpoint if you need a runnable Prime Intellect model today (alongside the broader [AgentsPulse research archive](/) covering open-weight MoE releases).
- **Pending for early 2027**: Full INTELLECT-5-mini / INTELLECT-5 technical report (architecture, data recipe, ablations, and agent-assisted research workflow), open weights for the larger INTELLECT-5 model, and post-trained agent evaluations.

For infrastructure and modeling teams, hold off on self-hosting hardware plans or model swaps until the technical report and open weights arrive: base perplexity establishes an unusually fast pretraining recipe, while post-trained reasoning accuracy and serving economics will decide production fit.

## References {#references}

1. Elie Bakouch, Sebastian Müller, Garrett Goon, and Prime Intellect Team, ["INTELLECT-5-mini: Automating Pretraining Research"](https://www.primeintellect.ai/pretraining), Prime Intellect Blog, December 22, 2026.
2. Jellyfish042, ["UncheatableEval-2026-10 Dataset"](https://huggingface.co/datasets/Jellyfish042/UncheatableEval-2026-10), Hugging Face Datasets, October 2026.
3. Jellyfish042, ["uncheatable_eval: Evaluating LLMs with Dynamic Data"](https://github.com/Jellyfish042/uncheatable_eval), GitHub repository, December 2026.
4. Prime Intellect (`@PrimeIntellect`), ["INTELLECT-5-mini Pareto frontier and INTELLECT-5 release announcement"](https://x.com/PrimeIntellect/status/2135451847746019568), X, December 22, 2026.
5. Elie Bakouch (`@eliebakouch`), ["Semi-autonomous pretraining thread on INTELLECT-5-mini"](https://x.com/i/status/2135455593578025151), X, December 22, 2026.

