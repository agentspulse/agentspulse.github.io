---
layout: article-sky
article_variant: research-review
lang: en
title: "Qwen4 vs Gemma 4 vs Muse Glimmer 1.5 Comparison: Benchmarks, VRAM & Ollama"
seo_title: "Qwen4, Gemma 4 & Muse Glimmer 1.5 Comparison: Benchmarks & VRAM"
description: "Qwen4, Gemma 4, and Muse Glimmer 1.5 comparison across Artificial Analysis v5.1.1 scores, hallucination rates, 1M vs 256K VRAM math, and Ollama setup."
keywords: "qwen4 gemma 4 glimmer comparison, gemma 4 31b, gemma 4 26b a4b, ollama gemma 4, qwen4 ollama"
tags: [qwen, gemma, muse-glimmer, open-weights, local-llm, benchmarks, ollama]
categories: [frontier-research]
permalink: /tutorials/qwen4-gemma-4-glimmer-comparison/
thumbnail: "/images/qwen4-gemma-4-glimmer-comparison/cover.png"
og_image: "/images/qwen4-gemma-4-glimmer-comparison/cover.png"
date: 2026-12-24
last_modified_at: 2026-12-24
author_name: "AgentsPulse Editorial Team"
cover_alt: "Four-panel horizontal bar chart comparing Muse Glimmer 1.5, Qwen4-35B-A3B, Gemma 4 31B, and Gemma 4 26B-A4B across Terminal-Bench 4.1, FrontierCode-AA 2.0, AutomationBench-AA v1.5, and MMMU-Pro from Artificial Analysis"
cover_width: 2400
cover_height: 1350
zoomable_images: true
review_eyebrow: "30B open-weight model comparison"
research_scope: "Artificial Analysis live v5.1.1 & Progress Index v1 data (Dec 24, 2026) · Google DeepMind Gemma 4 Technical Report (arXiv:2607.02770v1) · Unsloth local GGUF & benchmark docs (Gemma 4, Qwen4, Muse Glimmer 1.5) · Ollama model library live listings (Dec 24, 2026)"
scope_note: "We did not run private GPU benchmarks across all four checkpoints. Independent capability, hallucination, verbosity, latency, and API cost numbers come from Artificial Analysis's live December 24, 2026 evaluations. Architecture dimensions and text-only memory tables come from Google DeepMind's Gemma 4 Technical Report, Alibaba's Qwen4-35B-A3B model card, and Meta's Muse Glimmer 1.5 documentation. Local GGUF footprints and Ollama tags come from Unsloth and Ollama's live library pages."
dek: "A Qwen4, Gemma 4, and Muse Glimmer comparison splits cleanly across two release generations: on Artificial Analysis's December 2026 suite, Meta's Muse Glimmer 1.5 leads agentic coding (31.0 Intelligence Index, 34.8% Terminal-Bench 4.1) with 3.7x fewer output tokens than Alibaba's Qwen4-35B-A3B (24.0), Qwen4 delivers the lowest hallucination rate (20.4%) and cheapest hosted task cost ($0.69), while Google's April 2026 Gemma 4 31B and 26B-A4B lag on late-2026 terminal harnesses yet remain easier to pull on Ollama and lighter on disk."
key_takeaways:
  - "On Artificial Analysis's December 24, 2026 Progress Index v1, Muse Glimmer 1.5 (323.4) leads Qwen4-35B-A3B (304.7), Gemma 4 31B (252.9), and Gemma 4 26B-A4B (243.2); on Intelligence Index v5.1.1, Glimmer 1.5 scores 31.0 versus Qwen4-35B-A3B's 24.0 while both April 2026 Gemma 4 checkpoints remain unranked on the v5.1.1 composite."
  - "Late-2026 agentic coding benchmarks separate the December releases from Gemma 4: Terminal-Bench 4.1 stands at 34.8% for Muse Glimmer 1.5 and 21.7% for Qwen4-35B-A3B versus 0.0% for Gemma 4 31B and 26B-A4B (even though Gemma 4 31B scored 43.4% on the earlier Terminal-Bench 2.1 and 85.7% on GPQA Diamond)."
  - "Closed-book factual accuracy on AA-Omniscience v1.1 stays flat at 18.4%–20.9% across all four models; what separates them is abstention, cutting hallucination rates from 85.5%–86.3% on Gemma 4 down to 33.9% on Muse Glimmer 1.5 and 20.4% on Qwen4-35B-A3B (+2.4 net score)."
  - "Token verbosity flips hosted API speed and cost: Qwen4-35B-A3B (xhigh) outputs 278.3K tokens per Intelligence Index task (47.1 minutes/task) versus 74.5K (12.4 minutes/task) for Muse Glimmer 1.5, yet Alibaba's $0.06/$0.36 API pricing keeps Qwen4's cost per task at $0.69 against $2.77 on third-party Glimmer 1.5 endpoints."
  - "All four checkpoints fit a 24–32 GB machine in 4-bit GGUF, with distinct trade-offs: Gemma 4 26B-A4B (16–19 GB on Ollama) and 31B (19–20 GB) cap at 256K context, Muse Glimmer 1.5 (19 GB on Ollama, 15.69 GB Unsloth UD-Q4_K_XL) reaches 1M context in 32 GB with 4-bit global KV cache, and Qwen4-35B-A3B needs a 32–37 GB download whose 20.5B Engram table offloads to SSD."
article_toc:
  - id: "qwen4-gemma-4-glimmer-benchmarks"
    label: "AA v5.1.1 & Progress Index"
  - id: "hallucination-verbosity-api-cost"
    label: "Hallucination, Verbosity & Cost"
  - id: "architecture-vram-kv-cache"
    label: "Architecture, VRAM & KV Cache"
  - id: "ollama-local-setup-quantization"
    label: "Ollama Setup & Quantization"
  - id: "which-model-to-pick"
    label: "Which 30B Model to Pick"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/muse-glimmer-1-5-benchmarks/"
    title: "Muse Glimmer 1.5 Benchmarks, VRAM Math, and Unsloth GGUF vs Qwen4"
    description: "Deep dive into Meta's 30B dense checkpoint, 1M 4-bit KV-cache math, DFlash-2 throughput, and INT4 QAT quantization."
  - url: "/tutorials/qwen-4-35b-a3b-benchmarks/"
    title: "Qwen 4 35B A3B Benchmarks, Architecture, and Local GGUF Limits"
    description: "Full breakdown of Qwen4's 57B on-disk weight split, SSD-offloaded Engram table, and 8 GiB NVFP4 1M KV cache."
  - url: "/tutorials/best-open-weight-models/"
    title: "Best Open Weight Models (Dec 2026): Lag, Benchmarks & TCO"
    description: "Broader open-weight leaderboard across local 30B models and 1T+ datacenter checkpoints."
---

Any practical **Qwen4, Gemma 4, and Muse Glimmer comparison** starts with one calendar fact: Google DeepMind released **Gemma 4 31B** and **Gemma 4 26B-A4B** on April 2, 2026, eight months before Alibaba's **Qwen4-35B-A3B** (December 4, 2026) and Meta's **Muse Glimmer 1.5** (December 18, 2026). All four checkpoints share the Apache 2.0 license, native text-image-video input, and a 24–32 GB single-device 4-bit envelope, yet Artificial Analysis's December 24, 2026 evaluations show a wide generational divide on multi-step terminal coding, hallucination control, and 1M-token context handling.

**Muse Glimmer 1.5** takes the top independent capability slot at **31.0** on Artificial Analysis Intelligence Index v5.1.1 and **323.4** on Progress Index v1 while keeping reasoning output compact at **74.5K tokens per task**. **Qwen4-35B-A3B** follows at **24.0** (Progress Index **304.7**), posts the only positive closed-book factuality net score (**+2.4** via a 20.4% hallucination rate), and costs one-fourth as much per hosted evaluation task (**$0.69 vs $2.77**), at the expense of **278.3K output tokens per task**. **Gemma 4 31B** (Progress Index **252.9**) and **Gemma 4 26B-A4B** (**243.2**) register **0.0%** on Artificial Analysis's late-2026 terminal and repository harnesses, while keeping advantages in mature Ollama distribution (32.1M downloads), compact 16–20 GB disk footprints, and audio-capable smaller family siblings.

| Dimension | Muse Glimmer 1.5 (30B) | Qwen4-35B-A3B | Gemma 4 31B | Gemma 4 26B-A4B |
| --- | --- | --- | --- | --- |
| Developer & release date | Meta · Dec 18, 2026 | Alibaba · Dec 4, 2026 | Google DeepMind · Apr 2, 2026 | Google DeepMind · Apr 2, 2026 |
| Architecture (total / active) | 29.6B (30B) dense | 35B MoE / 3B active (+20.5B Engram + 2B MTP) | 30.7B dense (+550M ViT) | 25.2B MoE / 3.8B active (+550M ViT) |
| Native context window | 1,048,576 (1M) | 1,048,576 (984K on AA) | 262,144 (256K) | 262,144 (256K) |
| License & modalities | Apache 2.0 · Text, Image, Video | Apache 2.0 · Text, Image, Video | Apache 2.0 · Text, Image, Video | Apache 2.0 · Text, Image, Video |
| AA Intelligence Index v5.1.1 | **31.0** (`xhigh`) | 24.0 (`xhigh`) / 14 (non-reason) | N/A (`null`) | N/A (`null`) |
| AA Progress Index v1 (IRT) | **323.4** | 304.7 | 252.9 | 243.2 |
| 4-bit Ollama download size | 19 GB (`muse-glimmer-1.5:30b`) | 37 GB (`qwen4:35b-a3b`, incl. Engram) | 19–20 GB (`gemma4:31b`) | **16–19 GB** (`gemma4:26b`) |

## Qwen4 vs Gemma 4 vs Muse Glimmer 1.5 benchmarks: Artificial Analysis v5.1.1 {#qwen4-gemma-4-glimmer-benchmarks}

On Artificial Analysis's live December 24, 2026 evaluations, **Muse Glimmer 1.5** leads every shared v5.1.1 coding, agentic, and multimodal benchmark—**34.8%** on Terminal-Bench 4.1, **26.2%** on FrontierCode-AA 2.0, **54.7%** on AutomationBench-AA v1.5, and **80.3%** on MMMU-Pro—while **Qwen4-35B-A3B** ranks second across all four and both **Gemma 4** models drop to single digits or zero on late-2026 agentic harnesses (visualized in the four-panel chart above).

The table below compiles Artificial Analysis's December 24, 2026 scores under one independent methodology. Where Gemma 4 lacks a v5.1.1 composite score (`null` because newer suites such as GDP.pdf v1.1 and FrontierPhysics were not populated), Artificial Analysis's **Progress Index v1**—an item-response-theory estimate spanning evaluations across release eras—still places all four checkpoints on a single scale.

| Independent Benchmark (Artificial Analysis) | Muse Glimmer 1.5 (`xhigh`) | Qwen4-35B-A3B (`xhigh`) | Gemma 4 31B (`Reasoning`) | Gemma 4 26B-A4B (`Reasoning`) |
| --- | ---: | ---: | ---: | ---: |
| Intelligence Index v5.1.1 | **31.0** | 24.0 | N/A | N/A |
| Progress Index v1 (IRT) | **323.4** | 304.7 | 252.9 | 243.2 |
| Terminal-Bench 4.1 | **34.8%** | 21.7% | 0.0% | 0.0% |
| FrontierCode-AA 2.0 | **26.2%** | 16.1% | 0.0% | 0.0% |
| Terminal-Bench-Science 0.1 | **18.1%** | 5.2% | 0.0% | 0.0% |
| AutomationBench-AA v1.5 | **54.7%** | 49.1% | 8.8% | 3.9% |
| AA-Briefcase v1.1 (Elo) | **1,543** | 1,489 | 378 | 326 |
| GDP.pdf v1.1 (All-pass) | **44.4%** | 31.4% | N/A | N/A |
| HLE-Diamond | **24.7%** | 11.1% | 7.2% | 6.2% |
| CritPt v2 (Hard Subset) | **38.5%** | 13.5% | 4.0% | 6.0% |
| MMMU-Pro (Visual Reasoning) | **80.3%** | 76.3% | 73.4% | 69.2% |
| AA-Omniscience v1.1 Net | -5.9 | **+2.4** | -48.5 | -52.0 |

*Source: Artificial Analysis live model records (`muse-glimmer-1-5`, `qwen4-35b-a3b`, `gemma-4-31b`, `gemma-4-26b-a4b`), December 24, 2026. Bold marks the leading score per row.*

Two reporting caveats keep these numbers honest:

- **Why Gemma 4 shows 0.0% on late-2026 agent suites**: Those zeros reflect failure on multi-turn repository and CLI execution benchmarks introduced in late 2026, while Gemma 4 still scores respectably on earlier single-turn and mid-2026 evaluations recorded on the same Artificial Analysis pages. Gemma 4 31B reaches **85.7%** on GPQA Diamond, **75.6%** on IFBench, **69.7%** on AA-LCR v1.1, **45.5%** on SciCode, **43.4%** on Terminal-Bench 2.1, and **59.9%** on tau2-Bench Telecom (Gemma 4 26B-A4B scores 79.2%, 72.4%, 65.7%, 40.0%, 39.0%, and 43.6%). In Google DeepMind's own model-card evaluations published in Unsloth's documentation, Gemma 4 31B reports **80.0%** on LiveCodeBench v6, **89.2%** on AIME 2026 (no tools), **2150** Codeforces Elo, and **66.4%** on 128K MRCR v2 (26B-A4B: 77.1%, 88.3%, 1718 Elo, 44.1%).
- **Why Qwen4 vs Glimmer 1.5 narrows outside terminal harnesses**: Muse Glimmer 1.5 leads Qwen4-35B-A3B by 13.1 percentage points on Terminal-Bench 4.1 (34.8% vs 21.7%) and 10.1 points on FrontierCode-AA 2.0 (26.2% vs 16.1%). On SaaS workflow automation (AutomationBench-AA v1.5: 54.7% vs 49.1%), business knowledge work (AA-Briefcase Elo: 1,543 vs 1,489), and visual reasoning (MMMU-Pro: 80.3% vs 76.3%), the two December releases sit within 4 to 6 points of each other. For deeper single-model breakdowns—including vendor DeepSWE v1.1 runs and sub-40B peer comparisons—see our dedicated audits of [Muse Glimmer 1.5 benchmarks](/tutorials/muse-glimmer-1-5-benchmarks/) and [Qwen 4 35B A3B benchmarks](/tutorials/qwen-4-35b-a3b-benchmarks/).

<p><strong>Hybrid local and cloud routing.</strong> Teams running local 30B open-weight checkpoints for routine coding often still route hard reasoning or closed-book tasks to hosted frontier APIs. If you prefer one billing endpoint across multiple commercial model providers instead of managing separate vendor accounts, a shared gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=qwen4-gemma-4-glimmer-comparison"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> is one option.</p>
<p><small>Disclosure: this page contains an affiliate link. If you sign up through it, we may earn a commission at no extra cost to you.</small></p>

## Qwen4 vs Muse Glimmer 1.5 vs Gemma 4 hallucination, verbosity, and API cost {#hallucination-verbosity-api-cost}

Across all four models, **closed-book factual accuracy barely moves**—18.4% to 20.9% on AA-Omniscience v1.1—yet **hallucination rates diverge more than fourfold**, dropping from **85.5%–86.3%** on Gemma 4 to **33.9%** on Muse Glimmer 1.5 and **20.4%** on Qwen4-35B-A3B. Meanwhile, hosted API economics split sharply: Qwen4-35B-A3B burns **3.7× as many output tokens per task** as Muse Glimmer 1.5 (278.3K vs 74.5K) and runs **3.8× slower end-to-end** (47.1 vs 12.4 minutes/task), yet still finishes **4× cheaper per task** ($0.69 vs $2.77) thanks to Alibaba's low first-party token pricing.

<img src="/images/qwen4-gemma-4-glimmer-comparison/omniscience-hallucination-gap.png" alt="Paired horizontal bar chart of Artificial Analysis AA-Omniscience v1.1 showing accuracy near 18.4% to 20.9% across all four models while hallucination rate ranges from 20.4% on Qwen4-35B-A3B to 86.3% on Gemma 4 26B-A4B" width="2400" height="1160" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*AA-Omniscience v1.1 accuracy versus hallucination rate and net score across the four models. December 2026 post-training shifted models toward abstaining when uncertain rather than guessing. Based on Artificial Analysis (December 24, 2026).*

That factuality chart exposes a common trap when deploying 30B local models. Neither Muse Glimmer 1.5 (20.9% accuracy) nor Qwen4-35B-A3B (18.9%) stores materially more encyclopedic trivia in weights than Gemma 4 31B (19.9%) or 26B-A4B (18.4%). The shift between April and December 2026 is calibration: Gemma 4 guesses on nearly every unknown prompt (85.5%–86.3% hallucination, dragging net Omniscience to -48.5 and -52.0), whereas Qwen4-35B-A3B and Muse Glimmer 1.5 refuse to answer unsupported factual questions unless backed by retrieval, search, or local files. Google's Gemma 4 Technical Report also documents a **January 2025** pre-training knowledge cutoff versus **February 28, 2026** for Muse Glimmer 1.5.

| Runtime & API Economics (Artificial Analysis) | Muse Glimmer 1.5 (`xhigh`) | Qwen4-35B-A3B (`xhigh`) | Gemma 4 31B (`Reasoning`) | Gemma 4 26B-A4B (`Reasoning`) |
| --- | ---: | ---: | ---: | ---: |
| Output tokens / Index task | **74.5K** (39.5K reason + 35.1K ans) | 278.3K (219.8K reason + 58.6K ans) | N/A | N/A |
| Time / Intelligence Index task | **12.4 min** (744s) | 47.1 min (2,824s) | N/A | N/A |
| Cost / Intelligence Index task | $2.77 (median 3P API) | **$0.69** (Alibaba 1P API) | N/A | N/A |
| API pricing (Input / Output per 1M) | $0.30 / $1.20 (cache hit $0.04) | **$0.06 / $0.36** (cache hit $0.003) | $0.00 / $0.00 (Google 1P tier) | $0.08 / $0.30 (median 3P API) |
| Hosted output speed | 100.2 tok/s (median) | 98.6 tok/s (Alibaba 1P) | 35.3 tok/s (Google 1P) | **148.4 tok/s** (median) |
| Time to first answer token (TTFAT) | 103.9s | 46.1s (2.6s non-reasoning) | 39.0s (3.4s non-reasoning) | **17.9s** |

*Source: Artificial Analysis live provider and Intelligence Index v5.1.1 telemetry (December 24, 2026). Meta does not operate a first-party hosted API for Muse Glimmer 1.5, so AA reports median third-party pricing and speed.*

Raw tokens per second hide the real latency story on reasoning models. On hosted endpoints, Qwen4-35B-A3B and Muse Glimmer 1.5 stream at almost identical median speeds (98.6 vs 100.2 tok/s), yet Qwen4's `xhigh` setting generates **5.6× more reasoning tokens per task** (219.8K vs 39.5K), stretching wall-clock completion to 47.1 minutes per index task. Switching Qwen4 to `high` or `low` reasoning effort curbs that tail on routine workflows; leaving it at `xhigh` makes sense mainly when API unit cost ($0.06/$0.36 per 1M tokens, 95% cache-hit discount at $0.003) outweighs interactive latency. Conversely, Gemma 4 26B-A4B remains the snappiest hosted MoE option on simple reasoning calls (**148.4 tok/s**, **17.9s** TTFAT, **$0.08/$0.30** median pricing).

## Gemma 4 31B and 26B-A4B vs Qwen4 and Glimmer 1.5 architecture and VRAM {#architecture-vram-kv-cache}

All four checkpoints squeeze into **17–25 GB of active RAM or VRAM** in 4-bit GGUF through three completely different memory architectures: **Gemma 4** compresses a 256K KV cache by sharing keys as values (`values = keys`) on global layers, **Qwen4-35B-A3B** hides a 20.5B layer-2 n-gram table on SSD or host RAM while keeping a 1M NVFP4 KV cache down to **8 GiB**, and **Muse Glimmer 1.5** pairs a 52-layer dense backbone with 4-bit global KV-cache quantization to fit **512K context in 24 GB** and **1M context in 32 GB**.

| Architecture & Memory Spec | Muse Glimmer 1.5 (30B) | Qwen4-35B-A3B | Gemma 4 31B | Gemma 4 26B-A4B |
| --- | --- | --- | --- | --- |
| Backbone topology | 52-layer dense (29.6B text + 1.8B ViT-G/14) | 40-layer MoE: 256 experts (8+1 active ≈ 3B) + 20.5B Engram | 30.7B dense + 550M ViT (262K vocab) | 30-layer MoE: 128 experts (8+1 active = 3.8B) + 550M ViT |
| Attention & long-context scheme | 3:1 Local (2,048 window) to Global (13 full layers, 2 KV heads) | 3:1 Gated DeltaNet linear + 1 QSA sparse (10 KV layers, top-2,048 tokens) | 5:1 Local to Global; `values = keys` + p-RoPE (0.25) cuts global KV 37.5% | 5:1 Local (1,024 window) to Global; `values = keys` + p-RoPE (0.25) |
| Speculative / MTP drafter | ~2.8B 5-layer DFlash-2 | 2B native MTP head (+15–20% speed) | 500M MTP drafter (1.4–2.2× speed) | 430M MTP drafter (1.4–2.2× speed) |
| BF16 checkpoint memory | 55.7 GB GGUF / 59.6 GB safetensors | 113.7 GB total (72.7 GB model + 41 GB Engram) | 64.0 GB text-only (Google Table 3) | 52.0 GB total / 7.6 GB active text-only |
| 4-bit active RAM/VRAM (short ctx) | 17 GB+ (`UD-Q4_K_XL` 15.69 GB + mmproj) | 20.5–24.7 GB resident (Engram on SSD; 32–36 GB disk) | 17–20 GB (19.2 GB `Q4_0` text-only) | **16–18 GB** (16.2 GB `Q4_0` text-only) |
| Long-context KV cache footprint | ~22.1 GiB total at 1M (4-bit global KV); FP16 KV adds 13 GiB at 1M | **8 GiB** at 1M (NVFP4 KV on 10 QSA layers in vLLM) | +1.10 GB at 32K (int8 KV, text-only) | **+0.28 GB** at 32K (int8 KV, text-only) |

*Sources: Google DeepMind Gemma 4 Technical Report (`arXiv:2607.02770v1`, Tables 1 & 3), Unsloth local documentation (`gemma-4.md`, `qwen4.md`, `muse-glimmer.md`), Qwen4-35B-A3B model card & vLLM Day-0 blog, and Meta Muse Glimmer 1.5 documentation.*

Three hardware boundaries decide which model runs cleanly on a workstation:

- **24 GB discrete GPU (RTX 4090 / RX 7900 XTX) vs 32 GB (RTX 5090 / 32 GB Mac)**: **Gemma 4 26B-A4B** (16–18 GB in 4-bit) and **Gemma 4 31B** (17–20 GB) leave comfortable headroom at 32K–128K context with tiny int8 KV caches (+0.28 GB and +1.10 GB at 32K). **Qwen4-35B-A3B** fits 24 GB VRAM via Unsloth's `UD-IQ4_XS` (20.5 GB resident) only when `llama.cpp` lazy-loads its 20.5B Engram table from SSD—meaning fast NVMe storage matters alongside GPU memory. **Muse Glimmer 1.5** fits 24 GB GPUs up to **512K context** natively with 4-bit global KV cache; holding the full **1M context** plus its 1.8B vision encoder requires **32 GB** unless you offload vision to CPU.
- **Dense vs MoE decode speed and draft acceleration**: On Apple Silicon or mid-range GPUs without speculative drafting, activating only **3B–3.8B parameters per token** makes **Qwen4-35B-A3B** and **Gemma 4 26B-A4B** feel dramatically faster per token than 30B dense **Muse Glimmer 1.5** or **Gemma 4 31B**. Pairing dense models with their native drafters closes much of that gap: Meta reports **258.6–271.8 tok/s** decode on an RTX 5090 with DFlash-2 (Unsloth notes 200–300 tok/s), while Unsloth reports **1.4–2.2×** acceleration from Gemma 4's June 2026 MTP drafters and **15–20%** from Qwen4's native MTP head. For how draft acceptance rates govern real-world local speed, see our [speculative decoding draft model analysis](/tutorials/speculative-decoding-draft-model/).
- **Modalities and sibling ecosystem**: None of these four ~30B checkpoints accepts native audio. Teams needing local speech-to-text or audio reasoning have to step down to Gemma 4's smaller family members—**Gemma 4 E2B** (4 GB 4-bit, 305M audio encoder), **E4B** (5.5–6 GB), or **12B Unified** (7–8 GB, encoder-free vision and audio)—or look at specialized derivatives such as [MedGemma 2 vs Gemma 4](/tutorials/medgemma-2-benchmarks/) for clinical FHIR/EHR pipelines. On the upper end, teams with 64–128 GB unified memory can also step up to 95B MoE [Mistral 5 Nano](/tutorials/mistral-5-nano-benchmarks/) (33 on AA v5.1) or compare smaller 26B peers like [Inkling 2 Mini on Ollama](/tutorials/inkling-2-mini-ollama/).

## Ollama Gemma 4, Qwen4, and Muse Glimmer 1.5 local setup and quantization {#ollama-local-setup-quantization}

All three model families are live in the official Ollama library as of December 24, 2026—**Gemma 4** leads adoption with **32.1M downloads** (`gemma4:26b` at 16–19 GB, `gemma4:31b` at 19–20 GB), **Qwen4** sits at **2.1M downloads** (`qwen4:35b-a3b` at 37 GB including Engram), and **Muse Glimmer 1.5** has **119.6K downloads** (`muse-glimmer-1.5:30b` at 19 GB).

```bash
# Gemma 4 26B-A4B MoE (16–19 GB, 256K context) or 31B Dense (19–20 GB, 256K)
ollama run gemma4:26b
ollama run gemma4:31b

# Qwen4-35B-A3B MoE (37 GB disk download incl. Engram, 1M context)
ollama run qwen4:35b-a3b

# Meta Muse Glimmer 1.5 30B Dense (19 GB download, 1M context, xhigh default)
ollama run muse-glimmer-1.5:30b
```

For `llama.cpp` and Unsloth users tuning quantization quality against VRAM, each family carries one non-obvious quantization rule:

- **Gemma 4 (`UD-Q4_K_XL` and Ollama HF tags)**: Unsloth's Mean KL Divergence benchmarks across eight GGUF providers place Unsloth Dynamic quants along the lower KLD Pareto frontier—letting you pull `ollama run hf.co/unsloth/gemma-4-26B-A4B-it-GGUF:UD-Q4_K_XL` (~16.5 GB) with markedly lower distribution drift than naive 4-bit builds. Enabling reasoning in raw `llama.cpp` templates requires prepending `<|think|>` to the system prompt with `temperature=1.0`, `top_p=0.95`, `top_k=64`.

<img src="/images/qwen4-gemma-4-glimmer-comparison/unsloth-gemma4-26b-kld.webp" alt="Unsloth Mean KL Divergence versus disk space plot for Gemma-4-26B-A4B-it-GGUF comparing Unsloth Dynamic quants against Bartowski, DevQuasar, ggml-org, and other providers" width="1600" height="937" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Mean KL divergence (log scale, lower is better) versus disk footprint for Gemma 4 26B-A4B GGUF builds across providers. Unsloth Dynamic quants trace the lower Pareto frontier around 16–17 GB (`UD-Q4_K_XL`). Source: [Unsloth Gemma 4 Documentation](https://unsloth.ai/docs/models/gemma-4).*

- **Qwen4-35B-A3B (SSD Engram + MLX trap)**: On 24 GB GPUs, start with Unsloth `UD-IQ4_XS` (32.0 GB download, **20.5 GB resident** with `--lazy-mode on -ot per_layer_token_embd=CPU`) rather than full `Q4_K_M` (36.0 GB download, 21.9 GB resident). On Apple Silicon, skip default `mlx_lm.convert -q` 4-bit (which jumps to 0.3356 KLD) and use Unsloth's mixed-precision MLX-4bit (0.0432 KLD) or Ollama's `qwen4:35b-a3b-nvfp4` MLX tag (36 GB).
- **Muse Glimmer 1.5 (QAT fidelity + runtime PR status)**: Avoid naive Q4 re-quantization from BF16 (which matches only **5.97%** of Meta's trained INT4 QAT weights); use Unsloth's `UD-Q4_K_XL` (15.69 GB, **99.90%** exact QAT match) or Meta's native `muse-inference` server on macOS 26.2+ / Linux CUDA 13.2. Remember that full hybrid 4-bit global / FP16 local KV-cache flags in upstream `llama.cpp`, `vLLM`, and `SGLang` are still landing across recent builds, so confirm your runtime version before allocating a 1M-token window.

## Qwen4 vs Gemma 4 vs Muse Glimmer 1.5: which 30B model to pick {#which-model-to-pick}

Pick **Muse Glimmer 1.5** for local coding agents on a 24–32 GB machine, **Qwen4-35B-A3B** for ultra-cheap hosted API automation or lower hallucination risk with 1M context, and **Gemma 4 (26B-A4B or 31B)** only when you need rock-solid Ollama/MLX compatibility, smaller 16–20 GB disk size, fast hosted MoE responses (148.4 tok/s), or Gemma 4's smaller audio-capable E2B/E4B/12B siblings.

| Primary Workload | Best Pick | Concrete Reason | Caveat to Watch |
| --- | --- | --- | --- |
| Local repo coding & CLI agents (24–32 GB GPU / Mac) | **Muse Glimmer 1.5** | #1 AA v5.1.1 (31.0), 34.8% Terminal-Bench 4.1, 26.2% FrontierCode-AA 2.0, 3.7× fewer tokens than Qwen4 | Attach search/repo tools (20.9% closed-book accuracy); 24 GB caps natively at 512K |
| High-volume hosted API agents & 1M long-context batch jobs | **Qwen4-35B-A3B** | $0.06/$0.36 API ($0.003 cache hit, $0.69/task), lowest hallucination rate (20.4%, +2.4 Omniscience), 8 GiB 1M NVFP4 KV in vLLM | Avoid `xhigh` for interactive chat (278.3K tokens / 47.1 min per Index task); 37 GB Ollama download |
| Fast lightweight local MoE or edge/audio family standardization | **Gemma 4 26B-A4B** (or **31B / 12B**) | 16–19 GB on Ollama (32.1M family pulls), 148.4 tok/s hosted MoE, tiny +0.28 GB 32K KV, E2B/E4B/12B add native audio | 0% on late-2026 Terminal-Bench 4.1 & FrontierCode-AA 2.0; 85.5%–86.3% closed-book hallucination; Jan 2025 cutoff |

For broader hardware and total-cost-of-ownership context across both sub-40B checkpoints and trillion-parameter open weights, see our [best open-weight models leaderboard](/tutorials/best-open-weight-models/) or return to the [AgentsPulse homepage](/) for the latest model audits.

## References {#references}

1. Artificial Analysis, *Qwen4 35B A3B vs Gemma 4 31B Release Comparison & Live Model Telemetry* (`gemma-4-31b`, `gemma-4-26b-a4b`, `qwen4-35b-a3b`, `muse-glimmer-1-5`, accessed December 24, 2026): [https://artificialanalysis.ai/models/comparisons/qwen4-35b-a3b-vs-gemma-4-31b](https://artificialanalysis.ai/models/comparisons/qwen4-35b-a3b-vs-gemma-4-31b)
2. Google DeepMind Gemma Team, *Gemma 4 Technical Report* (arXiv:2607.02770v1, July 2, 2026): [https://arxiv.org/html/2607.02770v1](https://arxiv.org/html/2607.02770v1)
3. Unsloth Documentation, *Gemma 4 — How to Run Locally & GGUF Benchmarks* (2026): [https://unsloth.ai/docs/models/gemma-4](https://unsloth.ai/docs/models/gemma-4)
4. Unsloth Documentation, *Qwen4 35B-A3B & Muse Glimmer 1.5 Local Deployment Guides* (December 2026): [https://unsloth.ai/docs/models/qwen4](https://unsloth.ai/docs/models/qwen4) · [https://unsloth.ai/docs/models/muse-glimmer](https://unsloth.ai/docs/models/muse-glimmer)
5. Ollama Model Library, *Official Tags and Footprint Listings for `gemma4`, `qwen4`, and `muse-glimmer-1.5`* (accessed December 24, 2026): [https://ollama.com/library/gemma4](https://ollama.com/library/gemma4) · [https://ollama.com/library/qwen4](https://ollama.com/library/qwen4) · [https://ollama.com/library/muse-glimmer-1.5](https://ollama.com/library/muse-glimmer-1.5)

