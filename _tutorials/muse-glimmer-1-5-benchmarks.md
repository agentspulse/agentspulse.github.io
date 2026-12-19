---
layout: article-sky
article_variant: research-review
lang: en
title: "Muse Glimmer 1.5 Benchmarks, VRAM Math, and Unsloth GGUF vs Qwen4"
seo_title: "Muse Glimmer 1.5 Benchmarks, VRAM, GGUF & Qwen4 Comparison"
description: "Muse Glimmer 1.5 scores 31 on AA v5.1 (#1 under 40B), cuts output tokens 68% vs Qwen4-35B-A3B, drops to 21% knowledge accuracy, and needs 22 GiB for 1M KV."
keywords: "muse glimmer 1.5, muse glimmer 1.5 vram, muse glimmer 1.5 gguf, muse glimmer 1.5 unsloth, muse glimmer vs qwen 3.8 27b"
tags: [meta, muse-glimmer, open-weights, local-llm, benchmarks, quantization]
categories: [frontier-research]
permalink: /tutorials/muse-glimmer-1-5-benchmarks/
thumbnail: "/images/muse-glimmer-1-5-benchmarks/cover.jpg"
og_image: "/images/muse-glimmer-1-5-benchmarks/cover.jpg"
date: 2026-12-19
last_modified_at: 2026-12-19
author_name: "AgentsPulse Editorial Team"
cover_alt: "Meta AI Research official geometric spiral artwork for Muse Glimmer 1.5"
cover_width: 1408
cover_height: 792
zoomable_images: true
review_eyebrow: "Benchmark, VRAM & quantization audit"
research_scope: "Meta AI Research launch post (Dec 18, 2026) · Hugging Face Muse-Glimmer-1.5-30B Model Card, Getting Started guide, and GGUF LFS tree · Meta 8-page Evaluation Methodology PDF (Dec 2026) · Artificial Analysis Intelligence Index v5.1 report and model page (Dec 18–19, 2026) · Unsloth Muse Glimmer 1.5 local guide and INT4 QAT KLD audit (Dec 18, 2026) · meta-models/muse-inference GitHub README and Hacker News thread #50957517"
scope_note: "We did not run private GPU benchmarks against the 29.6B weights. Independent benchmark scores come from Artificial Analysis's December 18 v5.1 evaluation and Unsloth's published INT4 QAT conversion audit against Meta's dequantized QAT reference. Throughput, quantization degradation, and DeepSWE/OSWorld/Siren scores are Meta-reported at xhigh effort and labeled explicitly throughout."
dek: "Muse Glimmer 1.5 keeps the exact 30B dense architecture of Glimmer 1.0 under Apache 2.0, yet jumps from 6 to 31 on the Artificial Analysis Intelligence Index v5.1 (#1 under 40B) and cuts output tokens per task by 68% versus Qwen4-35B-A3B—at the cost of 21% closed-book knowledge accuracy, a 512K native ceiling on 24 GB GPUs, and upstream runtime support still landing in draft PRs."
key_takeaways:
  - "Artificial Analysis Intelligence Index v5.1 scores Muse Glimmer 1.5 (xhigh) at 31—7 points ahead of Qwen4-35B-A3B (24) and above 1T+ models MiMo-V2.6-Pro (27) and Mistral Large 4 (24); Meta's launch post cites 34 from an earlier December 4 v5.0.2 snapshot."
  - "Independent coding gains are steep: Terminal-Bench 4.1 rises from 0.5% to 34.8% (ahead of Claude Haiku 5.5 max at 33.3% and Mistral 5 Nano max at 32.8%), and FrontierCode-AA 2.0 reaches 26.2%, roughly matching 2.8T Kimi K3.1 Pro (25.5%)."
  - "Encyclopedic recall is the sharpest trade-off: AA-Omniscience v1.1 accuracy drops from 28% (Glimmer 1.0) to 21% (net score -5.9 vs Qwen4-35B-A3B's +2.0), while abstention climbs from 5% to 51%, cutting hallucinations from 84% to 34%."
  - "With 4-bit global KV cache across 13 full-attention layers, NVFP4 (~21.8 GiB) and INT4 (~22.1 GiB) fit 1M context in 32 GB RAM/VRAM, whereas 24 GB GPUs cap natively at 512K unless the 1.8B vision encoder moves to CPU; FP16 KV cache adds 13 GiB at 1M (1.6 GiB at 128K)."
  - "Unsloth's 15.69 GB UD-Q4_K_XL matches 99.90% of Meta's INT4 QAT weights (99.92% on DFlash-2) versus 96.59% (77.57% DFlash-2) for Meta's official GGUF and 5.97% for naive re-quantization—though llama.cpp's 8-bit activations narrow the practical mean KLD edge over Meta's GGUF to 1.3%."
article_toc:
  - id: "muse-glimmer-1-5-benchmarks"
    label: "AA v5.1 vs Meta Benchmarks"
  - id: "muse-glimmer-vs-qwen-and-mistral"
    label: "vs Qwen4, Qwen 3.8 & Mistral"
  - id: "muse-glimmer-1-5-vram"
    label: "VRAM, 1M KV Cache & Speed"
  - id: "muse-glimmer-1-5-gguf-unsloth"
    label: "GGUF, Unsloth QAT & Setup"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/qwen-4-35b-a3b-benchmarks/"
    title: "Qwen 4 35B A3B Benchmarks, Architecture, and Local GGUF Limits"
    description: "Closest sub-40B MoE rival (24 on AA v5.1, 3B active parameters) with higher closed-book knowledge accuracy (+2.0 AA-Omniscience) and 3x higher token verbosity."
  - url: "/tutorials/mistral-5-nano-benchmarks/"
    title: "Mistral 5 Nano Benchmarks: AA v5.1, VulnPR-100, and DGX Spark E32"
    description: "95B MoE (7B active) open-weight model sitting 2 points above Muse Glimmer 1.5 on AA v5.1 (33 vs 31), but requiring 64–128 GB class memory."
  - url: "/tutorials/best-open-weight-models/"
    title: "Best Open Weight Models (Dec 2026): Lag, Benchmarks & TCO"
    description: "Full open-weight leaderboard and deployment economics across small local models and 1T+ datacenter checkpoints."
---

Meta Superintelligence Labs released **Muse Glimmer 1.5** on December 18, 2026 under Apache 2.0, keeping the exact 29.6B dense architecture of Glimmer 1.0 while pushing its independent Artificial Analysis Intelligence Index v5.1 score from **6 to 31**—first among open-weight models under 40B parameters and seven points ahead of [Qwen 4 35B A3B](/tutorials/qwen-4-35b-a3b-benchmarks/). The release expands context eightfold to 1M+ tokens, adds video input alongside images (no audio), and ships with two quantization-aware distilled (QAD) 4-bit checkpoints plus DFlash-2 speculative drafters and the open-source `muse-inference` local server.

Those headline gains come with three practical constraints that decide whether the model fits your machine and workload. Independent evaluation shows closed-book knowledge accuracy falling from 28% to 21% even as coding and tool-use scores jump; fitting 1M context in 32 GB requires 4-bit KV-cache quantization and still leaves 24 GB GPUs capped natively at 512K; and native upstream support in `llama.cpp`, `SGLang`, and `vLLM` remains in open pull requests while Meta offers no first-party hosted API at launch.

## Muse Glimmer 1.5 benchmarks: AA v5.1 vs Meta internal scores {#muse-glimmer-1-5-benchmarks}

On December 18, 2026, Artificial Analysis scored Muse Glimmer 1.5 (`xhigh`) at **31** on Intelligence Index **v5.1**, placing it #1 among open-weight models in the 4B–40B class (median 17) and ahead of 30× larger checkpoints including MiMo-V2.6-Pro (27 at 1.02T) and Mistral Large 4 (24 at 1.05T). Meta's launch blog cites **34** because it uses Artificial Analysis's December 4 **v5.0.2** snapshot; on launch day, Artificial Analysis upgraded the index to v5.1 by adding FrontierPhysics and revising AutomationBench-AA and GDP.pdf, which lowered scores across models by roughly three points on average.

<img src="/images/muse-glimmer-1-5-benchmarks/aa-intelligence-index-pareto.webp" alt="Artificial Analysis Intelligence Index v5.1 bar chart and Intelligence Index vs total parameters Pareto plot highlighting Muse Glimmer 1.5 at 31 with 30B parameters" width="1600" height="1506" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Artificial Analysis Intelligence Index v5.1 rankings (top) and Intelligence Index versus total parameter count (bottom), showing Muse Glimmer 1.5 (31, 30B) sitting on the small-model Pareto frontier ahead of Qwen4-35B-A3B (24) and Inkling 2 Small (28). Source: Artificial Analysis, December 18, 2026.*

The table below separates Artificial Analysis's independent December 18 v5.1 results from Meta's own internal evaluation runs (`xhigh` reasoning effort 512 for Glimmer 1.5, `high` 256 for Glimmer 1.0; Meta's methodology report notes that third-party agent prompts and scaffolds were not provider-tuned).

| Benchmark | Source / Version | Muse Glimmer 1.5 (xhigh) | Muse Glimmer 1.0 (high) | Qwen4-35B-A3B (xhigh) | Qwen 3.8-27B (xhigh) | Inkling 2 Mini (xhigh) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| AA Intelligence Index | AA independent (v5.1) | **31** | 6 | 24 | — | — |
| AA Intelligence Index | Meta / AA snapshot (v5.0.2) | **34** | 6 | 25 | 20 | 20 |
| Output tokens / task (↓) | Meta / AA (v5.0.2) | 66.2K | **26.1K** | 205.1K | 110.0K | 151.8K |
| Terminal-Bench 4.1 | AA independent (v5.1) | **34.8%** | 0.5% | 21.2% | 5.6%* | 5.6%* |
| FrontierCode-AA 2.0 | AA independent (v5.1) | **26.2%** | 1.3% | 16.1% | 14.9%* | 15.1%* |
| DeepSWE v1.1 (k=4) | Meta internal (`mini_swe_agent_v2`) | **74.1%** | 4.4% | 63.0% | 49.1% | 48.2%† |
| AA-Briefcase v1.1 (Elo) | AA independent (v5.1) | **1,545** | 487 | 1,488 | 1,391* | 1,263* |
| AutomationBench-AA | AA independent (v5.1) | **55%** | 7% | 49% | — | — |
| GDP.pdf v1.1 (All-pass) | AA independent (v5.1) | **44%** | 19% | 31% | — | — |
| Terminal-Bench-Science 0.1 | AA independent (v5.1) | **18%** | 0% | 5% | 0.5%* | 1.4%* |
| OSWorld v2.1 (k=4, 256K) | Meta internal | **32.1%** | 1.9% | 17.2% | 22.4% | 10.0% |
| ScreenSpot Pro (Orig / Py) | Meta internal | 72.6 / 83.9 | 60.4 / 53.7 | 70.0 / 71.4 | 60.2 / 43.3 | **76.5 / 87.7**† |
| VideoMME v2 (2fps, no audio) | Meta internal (raw pass@1) | **66.0%** | 52.3% | 62.8% | 61.1% | 56.6% |
| HLE-Diamond | AA independent (v5.1) | **24.7%** | 9.1%* | 11.1%* | 15.3%* | 15.2%* |
| AA-Omniscience v1.1 Net | Meta / AA (v5.0.2) | -5.9 | -32.0 | **+2.0** | -6.0 | -9.0 |
| Siren AgentDojo attack (↓) | Meta internal (pass@5) | **1.3%** | 32.2% | 6.5% | 4.6% | 5.0% |

*\*Sourced from Meta's December 4 AA v5.0.2 table where v5.1 columns were not published for every comparator. †Inkling 2 Mini DeepSWE v1.1 and ScreenSpot Pro figures come from its provider model card per Meta's methodology PDF.*

### Coding and agentic scores: Terminal-Bench 4.1, FrontierCode, and DeepSWE

Terminal and repository-level coding drive almost the entire leap from Glimmer 1.0 to 1.5. On Artificial Analysis's independent Terminal-Bench 4.1 run (66 tasks, averaged over three repeats), Muse Glimmer 1.5 climbs from **0.5% to 34.8%**, edging past Claude Haiku 5.5 max (33.3%) and [Mistral 5 Nano](/tutorials/mistral-5-nano-benchmarks/) max (32.8%) and beating Qwen4-35B-A3B (21.2%) by 13.6 percentage points. On FrontierCode-AA 2.0 (132 merge-readiness tasks), it scores **26.2%**, roughly level with 2.8T [Kimi K3.1 Pro](/tutorials/kimi-k3-1-pro/) (25.5%) and 594B Inkling 2 Small (25.4%).

<img src="/images/muse-glimmer-1-5-benchmarks/aa-coding-benchmarks.webp" alt="Artificial Analysis bar charts for Terminal-Bench 4.1 and FrontierCode-AA 2.0 showing Muse Glimmer 1.5 at 34.8% and 26.2%" width="1600" height="1365" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Independent Terminal-Bench 4.1 (top) and FrontierCode-AA 2.0 (bottom) pass@1 and rubric scores. Muse Glimmer 1.5 jumps from 0.5% to 34.8% on Terminal-Bench 4.1 and from 1.3% to 26.2% on FrontierCode-AA 2.0. Source: Artificial Analysis, December 18, 2026.*

Meta's internal suite shows the same pattern across longer multi-step agent runs, alongside two visible ceilings. DeepSWE v1.1 jumps from 4.4% to **74.1%** (four attempts per task in `mini_swe_agent_v2`), Agents' Last Exam v1.1 reaches **39.7%** (121 tasks), and OSWorld v2.1 rises to **32.1%** under a 256K compaction window. By contrast, GUI grounding on ScreenSpot Pro (`72.6` original / `83.9` with Python) still trails [Inkling 2 Mini](/tutorials/inkling-2-mini-ollama/) (`76.5 / 87.7`), FrontierPhysics sits at **2%**, and an early independent image-to-HTML check (`linen.ai/evals/muse-glimmer-1-5`) noted on Hacker News found that while 1.5 captures basic page layout far better than 1.0, fine visual polish remains rough.

### Muse Glimmer 1.5 AA-Omniscience accuracy and hallucination rate

The sharpest weakness in independent testing is closed-book factual recall. Across Artificial Analysis's 10-panel v5.1 breakdown, Muse Glimmer 1.5's AA-Omniscience v1.1 accuracy drops from **28%** in Glimmer 1.0 to **21%**—among the lowest of all models compared—leaving its net Omniscience score at **-5.9** behind Qwen4-35B-A3B (**+2.0**).

<img src="/images/muse-glimmer-1-5-benchmarks/aa-v5-1-components.webp" alt="Ten-panel Artificial Analysis Intelligence Index v5.1 component breakdown showing AA-Omniscience accuracy at 21% and non-hallucination rate at 66%" width="1600" height="2465" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Artificial Analysis Intelligence Index v5.1 ten-benchmark breakdown for Muse Glimmer 1.5 (xhigh): strong marks in GDP.pdf v1.1 (44%), AutomationBench-AA (55%), Terminal-Bench 4.1 (35%), and AA-Briefcase (1,545 Elo) contrast with 21% AA-Omniscience accuracy and 66% non-hallucination rate. Source: Artificial Analysis, December 18, 2026.*

Its net score still improved from -32.0 to -5.9 despite lower raw accuracy because abstention climbed from **5%** in Glimmer 1.0 to **51%**, cutting the hallucination rate from **84% to 34%** (66% non-hallucination). Post-training shifted capacity away from closed-book trivia toward conservative refusal and tool-backed retrieval: when web search is enabled on Meta's internal DeepSearchQA (900 questions) and MultiLoKo-with-search (31 languages), it reaches **90.7** and **74.9** EM respectively. In practice, Muse Glimmer 1.5 works best when grounded by a local codebase, documentation index, or search tool, while closed-book recall remains weak.

## Muse Glimmer 1.5 vs Qwen4-35B-A3B, Qwen 3.8-27B, and Mistral 5 Nano {#muse-glimmer-vs-qwen-and-mistral}

Against its three closest open-weight peers—[Qwen 4 35B A3B](/tutorials/qwen-4-35b-a3b-benchmarks/), [Qwen 3.8 27B](/tutorials/qwen-3-8-27b/), and [Mistral 5 Nano](/tutorials/mistral-5-nano-benchmarks/)—Muse Glimmer 1.5 wins on sub-40B coding intelligence and token conciseness, while trading per-token decode speed against small-active MoE models and two points of overall v5.1 intelligence against 95B Mistral 5 Nano.

| Decision Dimension | Muse Glimmer 1.5 | Qwen4-35B-A3B | Qwen 3.8-27B | Mistral 5 Nano |
| --- | --- | --- | --- | --- |
| Total / active params | 29.6B / 29.6B (dense) | 35B / ~3B (MoE) | 27B / 27B (dense) | 95.2B / 6.7B (MoE) |
| AA Intelligence Index v5.1 | **31** | 24 | — (20 on v5.0.2) | **33** |
| Terminal-Bench 4.1 (AA v5.1) | **34.8%** | 21.2% | 5.6% (v5.0.2) | 32.8% |
| FrontierCode-AA 2.0 (AA v5.1) | **26.2%** | 16.1% | 14.9% (v5.0.2) | **28.2%** |
| Output tokens / task (AA v5.0.2 ↓) | **66.2K** (74.5K v5.1) | 205.1K | 110.0K | 115K (134K v5.1) |
| AA-Omniscience Net | -5.9 | **+2.0** | -6.0 | — (82.4% non-halluc.) |
| 4-bit single-device footprint | 24–32 GB GPU / Mac | 24–32 GB GPU / Mac | 24–32 GB GPU / Mac | 64–128 GB (e.g. DGX Spark) |

Three architecture and deployment differences separate these choices in day-to-day local work:

- **Token count offsets dense decode latency**: Because Muse Glimmer 1.5 activates all ~27.85B text parameters per step, raw tokens per second on a given Mac or mid-range GPU trail 3B-active Qwen4-35B-A3B—a point early adopters on Hacker News confirmed immediately on Apple Silicon. Yet across Artificial Analysis's v5.0.2 suite, Glimmer 1.5 finishes tasks in **66.2K output tokens** (74.5K on v5.1, below the 4B–40B class median of 87.7K) versus **205.1K** for Qwen4-35B-A3B (**68% fewer output tokens**) and **110.0K** for Qwen 3.8-27B (**40% fewer**). On multi-step agent loops, generating one-third as many reasoning tokens narrows wall-clock time substantially, though Glimmer 1.5 still writes more tokens than Glimmer 1.0 (26.1K).
- **Hardware envelope vs Mistral 5 Nano**: Mistral 5 Nano scores two points higher on AA v5.1 (33 vs 31) and edges ahead on FrontierCode-AA 2.0 (28.2% vs 26.2%), while Glimmer 1.5 edges ahead on Terminal-Bench 4.1 (34.8% vs 32.8%). The dividing line is memory: Mistral 5 Nano's 95.2B parameter pool needs 64–128 GB class hardware (such as an H100, RTX PRO 6000, or 128 GB DGX Spark), whereas Muse Glimmer 1.5 fits in a single 24–32 GB consumer GPU or a 32–48 GB MacBook.
- **Prompt-injection resilience and sibling cloud options**: On Meta's internal Siren AgentDojo evaluation (949 workspace, banking, Slack, and travel task pairs under 6-turn adaptive attacks), Glimmer 1.5 cuts attack pass@5 from 32.2% (Glimmer 1.0) to **1.3%** while keeping **95.9%** benign completion, compared with 4.6% attack pass@5 on Qwen 3.8-27B and 6.5% on Qwen4-35B-A3B. Teams that prefer managed API inference over local GPUs can compare Meta's hosted [Muse Ember 1.1](/tutorials/muse-ember-1-1/) or our broader [open-weight model leaderboard](/tutorials/best-open-weight-models/) before provisioning hardware.

## Muse Glimmer 1.5 VRAM and 1M context memory requirements {#muse-glimmer-1-5-vram}

Muse Glimmer 1.5 needs **17 GB+ of RAM/VRAM** for 4-bit text chat at short context, **24 GB** for 4-bit weights plus up to **512K context** with 4-bit KV cache, and **32 GB** to hold full **1M-token context** alongside the vision encoder without CPU offloading. Full-precision BF16 weights take **55.73 GB** as a text-only GGUF (59.6 GB in multimodal safetensors), requiring 58 GB+ before context buffers.

| Quantization / Format | Disk Weight Size | Recommended RAM / VRAM (Text Chat) | 1M Context Memory Math | Target Hardware |
| --- | --- | --- | --- | --- |
| INT4 (`Q4_K` / `UD-Q4_K_XL`) | 15.69 GB (+1.66–3.85 GB `mmproj`) | 17 GB+ | ~22.1 GiB (4-bit KV) + ~2.5–3.5 GiB buffers | Mac 32 GB, RTX 4090/5090, RX 7900 XTX, CPU |
| NVFP4 (ModelOpt / GGUF) | 16.36–17.4 GB | 17 GB+ | ~21.8 GiB (4-bit KV) + ~2.5–3.5 GiB buffers | NVIDIA Blackwell+ (RTX 5090, B200/B300) |
| 8-bit (`Q8_0` GGUF) | 29.61 GB | 32 GB+ | +13 GiB at 1M with FP16 KV (1.6 GiB at 128K) | RTX 5090 (short ctx), Mac 64–128 GB, DGX Spark |
| BF16 (Full Precision) | 55.73 GB GGUF / 59.6 GB safetensors | 58 GB+ | Research / fine-tuning / multi-GPU serving | H100 80 GB, Mac 128 GB, MI210 |

The reason a 30B dense model can even approach 1M tokens on a 32 GB machine lies in its attention topology. According to Meta's model card, Muse Glimmer 1.5 retains Glimmer 1.0's 52-layer `[Local, Local, Local, Global]` repeating pattern with a 2,048-token sliding window on 39 layers and full global attention on only **13 layers**, paired with 16:1 grouped-query attention (32 query heads, **2 KV heads**, head dimension 128) and RoPE (θ = 500,000) restricted to local layers.

Unsloth's memory breakdown makes the KV-cache math explicit: for the 13 global layers in FP16, each token consumes `13 × 2 KV heads × 128 × 2 (K and V) × 2 bytes = 13 KiB/token`. That equals **1.6 GiB at 128K tokens** and **13 GiB at 1M tokens** on top of weights—excluding sliding-window allocations and compute scratchpads. Meta's quantized schemes compress only those 13 global KV layers to 4-bit (asymmetric INT4 group-size 32, or NVFP4 1×16 blocks) while keeping the 39 sliding-window layers in BF16/FP16. That brings weights plus 1M KV cache to **~21.8 GiB** (NVFP4) or **~22.1 GiB** (INT4), leaving **~2.5–3.5 GiB** for runtime compute and activation buffers. Consequently, a **24 GB GPU** (RTX 4090, RX 7900 XTX, Arc Pro B60) fits **512K context** natively and reaches 1M only if you offload the ~1.8B ViT-G/14 perception encoder to CPU.

Across Meta's 16-benchmark average, QAD 4-bit quantization loses **1.3%** accuracy on NVFP4 (which keeps attention projections and `lm_head` in BF16 and applies NVFP4 activations only to FFN layers) and **2.0%** on INT4 (which uses group-size 256 asymmetric weights and dynamic per-token symmetric INT8 activations). Meta did not publish an official FP8 checkpoint, a gap several developers flagged on Hacker News.

### Muse Glimmer 1.5 throughput with DFlash-2 on RTX 5090 and M5 Max

Meta's local speed figures rely on pairing the 30B checkpoint with its ~2.8B 5-layer **DFlash-2** speculative drafter (batch size 1, verifying 8 tokens per step on Apple M5 Max and 16 tokens per step on discrete GPUs; acceptance rates averaged over reasoning/agentic traces). For background on how draft-model verification shapes effective throughput, see our [speculative decoding draft calibration analysis](/tutorials/speculative-decoding-draft-model/).

| Device (Meta `muse-inference`, DFlash-2, batch=1) | Prefill 2K (tok/s) | Prefill 128K (tok/s) | Decode 128 (tok/s) | Decode 32K (tok/s) | Decode 128K (tok/s) |
| --- | ---: | ---: | ---: | ---: | ---: |
| NVIDIA RTX 5090 (NVFP4) | 12,900 | 6,800 | 258.6 | 226.7 | 162.1 |
| NVIDIA RTX 5090 (INT4) | 9,700 | 5,400 | **271.8** | **230.3** | **182.7** |
| NVIDIA A100 | 5,400 | 3,400 | 218.8 | 175.3 | 114.9 |
| AMD MI300X *(proxy for AMD desktop)* | 3,100 | 1,100 | 160.0 | 117.8 | 81.1 |
| Apple M5 Max | 1,400 | 812 | 55.6 | 49.8 | 45.8 |

Two details stand out in Meta's throughput numbers. First, on an RTX 5090, NVFP4 leads prefill by 26%–33% (12.9K vs 9.7K at 2K), yet **INT4 beats NVFP4 on decode** at short and long contexts (271.8 vs 258.6 tok/s at 128 tokens; 182.7 vs 162.1 tok/s at 128K). Second, AMD's column was measured on a datacenter MI300X as a proxy for desktop RDNA/ROCm cards, and all figures assume `muse-inference` plus DFlash-2 rather than stock `llama.cpp` without speculative drafting.

## Muse Glimmer 1.5 GGUF vs Unsloth UD-Q4_K_XL and muse-inference {#muse-glimmer-1-5-gguf-unsloth}

For `llama.cpp` users, **Unsloth's `UD-Q4_K_XL` GGUF (15.69 GB)** matches **99.90%** of Meta's trained INT4 QAT weights versus **96.59%** for Meta's own `Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf` (also 15.69 GB), while naive Q4_K re-quantization from dequantized weights matches only **5.97%** and worsens `llama.cpp` mean KLD roughly sixfold. On macOS 26.2+ or Linux with CUDA 13.2/ROCm 10.0, Meta's native `muse-inference` server avoids GGUF format conversion altogether—but does not yet support native Windows.

The fidelity gap comes from an arithmetic mismatch between Meta's QAT grid and `llama.cpp`'s `Q4_K` super-blocks. Meta's INT4 scheme stores each group of 256 weights as `(q + offset) × scale` with an FP16 scale and a fractional FP16 zero-point offset, whereas `llama.cpp`'s `Q4_K` represents blocks as `d × sc × q - dmin × m`. Meta's official GGUF preserves the 4-bit integer codes and rounds the offset, leaving roughly **950 million weights** one BF16 step away from the trained QAT value (and matching only **77.57%** of weights in the 1.88 GB DFlash-2 drafter). Unsloth searches per-block scales and minimums while keeping the same 4-bit codes, cutting mismatches 34× to roughly **28 million weights** (and **99.92%** on the DFlash-2 drafter).

| GGUF Variant (15.69 GB, 27 × 4,096-token eval) | Exact Match vs Meta INT4 QAT | Weights-Only Mean KLD | `llama.cpp` Mean KLD | `llama.cpp` 99.9% Tail KLD | DFlash-2 Drafter Exact Match |
| --- | ---: | ---: | ---: | ---: | ---: |
| Unsloth `UD-Q4_K_XL` | **99.90%** | **0.00231** | **0.01330** | **1.52** | **99.92%** |
| Meta official `INT4-Q4_K` | 96.59% | 0.00247 | 0.01348 | 1.69 | 77.57% |
| Naive `Q4_K` (re-quantized) | 5.97% | — | 0.08135 | 3.51 | — |

Unsloth's own audit includes an important practical caveat: when actually executed inside `llama.cpp`, 8-bit activation quantization during `Q4_K` matrix multiplies adds roughly **0.011 mean KLD** to every `Q4_K` checkpoint. That runtime floor narrows the real-world gap between Unsloth `UD-Q4_K_XL` and Meta's official GGUF to **1.3% lower mean KLD** (`0.01330` vs `0.01348`) and **10% lower 99.9% tail KLD** (`1.52` vs `1.69`). The real pitfall is naive re-quantization—both Meta's Getting Started guide (~3% perplexity hit) and Unsloth's KLD test (`0.08135`) warn against re-quantizing from BF16 or smaller block sizes instead of converting directly from `meta-models/Muse-Glimmer-1.5-30B-INT4`.

For Blackwell GPUs running `llama.cpp`, Unsloth's `Muse-Glimmer-1.5-30B-NVFP4.gguf` (16.36 GB) preserves **0 mismatches across all 27.85B linear weights** and stores the token embedding table in `Q8_0` (+0.67 GB) so it loads on stock `llama.cpp` builds that lack per-tensor scaling on NVFP4 embedding lookups. Across Unsloth's tests of all four DFlash-2 drafter precisions (INT4 1.88 GB, NVFP4 1.88 GB, Q8_0 2.96 GB, BF16 5.56 GB), draft acceptance stayed tightly clustered at **24.1%–24.8%**, meaning the 1.88 GB INT4 drafter pairs cleanly with any GGUF precision.

### Muse Glimmer 1.5 setup commands: muse-inference, llama.cpp, vLLM, and SGLang

Before picking an engine, note that native Muse Glimmer 1.5 support is still landing across upstream runtimes—Meta's Getting Started guide links to open draft PRs for `llama.cpp` (PR `#35153` for 1.5 vision/video and `#35154` for hybrid SWA KV cache), `SGLang` (`#59492`), and `vLLM` (`#75696`). Meta recommends the same sampling defaults across every runtime: `temperature=1.0`, `top_p=0.95`, `top_k=64`, and `reasoning_effort` set to `high` or `xhigh` for coding (`low` or `medium` for quick extraction).

**1. `muse-inference` (macOS 26.2+ Apple Silicon, or Linux x86-64 with glibc 2.34+ and CUDA 13.2 / ROCm 10.0):**

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install muse-inference
muse-inference pull glimmer_1_5
muse-inference serve
# Or launch directly with a supported coding harness (pi, omp, hermes, opencode):
muse-inference serve pi
```

`muse-inference` exposes an OpenAI-compatible HTTP endpoint (`http://127.0.0.1:8000/v1/chat/completions`, model ID `glimmer_1_5`) and includes built-in launchers for Pi, Oh My Pi, Hermes Agent, OpenCode, and Open WebUI (`--launch open-webui`). Two current caveats appear in its README: ROCm `.ptn` vision sessions hold only one image per conversation, and local video input requires a Glimmer 1.5 MLX export with `--no-dflash`.

**2. `llama.cpp` with hybrid 4-bit global / FP16 local KV cache and DFlash-2:**

```bash
llama-server \
  -m Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf \
  --mmproj mmproj-Muse-Glimmer-1.5-30B-Q4_K_M.gguf --image-max-tokens 4096 \
  --model-draft dflash-Muse-Glimmer-1.5-30B-Q4_K_M.gguf \
  --spec-type draft-dflash --spec-draft-n-max 15 -ngld 999 \
  -ngl 999 -fa on \
  -ctk q4_1 -ctv q4_1 --cache-type-k-swa f16 --cache-type-v-swa f16 \
  --temp 1.0 --top-p 0.95 --top-k 64
```

For CUDA builds of `llama.cpp`, compile with `q4_1-q4_1` enabled in `-DGGML_CUDA_FA_QUANTS`, and keep `ffmpeg`/`ffprobe` on `PATH` if you pass video frames. Windows users without WSL CUDA 13.2 should use `llama.cpp` or Unsloth Desktop (`unsloth run --model unsloth/Muse-Glimmer-1.5-30B-GGUF:UD-Q4_K_XL`) rather than `muse-inference`.

**3. `vLLM` / `SGLang` on Blackwell (NVFP4 + 4-bit global KV cache):**

```bash
vllm serve meta-models/Muse-Glimmer-1.5-30B-NVFP4 \
  --kv-cache-dtype nvfp4_swa_fp8 \
  --speculative-config '{"method": "dflash", "model": "meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant", "num_speculative_tokens": 15}'
```

On SGLang, pair `--model-path meta-models/Muse-Glimmer-1.5-30B-NVFP4` with `--kv-cache-dtype nvfp4` and `--speculative-algorithm DFLASH --speculative-num-draft-tokens 16`. Across the current sub-40B local coding checkpoints tracked on [AgentsPulse](/), pick Unsloth `UD-Q4_K_XL` (or `NVFP4` on Blackwell) if you run `llama.cpp`, use `muse-inference` on macOS 26.2+ or Linux CUDA 13.2/ROCm 10.0 for zero-conversion local serving, keep external search or repository tools attached to cover its 21% closed-book recall, and confirm that your engine build includes the hybrid 4-bit KV-cache PR before sizing a 1M-token session on 32 GB hardware.

## References {#references}

1. Meta AI Research, *Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models* (December 18, 2026): [https://research.meta.ai/blog/muse-glimmer-1-5](https://research.meta.ai/blog/muse-glimmer-1-5)
2. Meta Superintelligence Labs, *Muse-Glimmer-1.5-30B Model Card & Getting Started Guide* (Hugging Face, December 18, 2026): [https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)
3. Meta Superintelligence Labs, *Muse Glimmer 1.5 Evaluation Methodology* (8-page technical report, December 2026): [https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology](https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology)
4. Artificial Analysis, *Muse Glimmer 1.5 is the highest scoring open weights model under 40B parameters* (Intelligence Index v5.1, December 18, 2026): [https://artificialanalysis.ai/articles/meta-muse-glimmer-1-5](https://artificialanalysis.ai/articles/meta-muse-glimmer-1-5)
5. Unsloth Documentation, *Muse Glimmer 1.5 - How to Run Locally & INT4 QAT Analysis* (December 18, 2026): [https://unsloth.ai/docs/models/muse-glimmer](https://unsloth.ai/docs/models/muse-glimmer)
