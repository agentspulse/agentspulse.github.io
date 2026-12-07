---
layout: article-sky
article_variant: research-review
lang: en
title: "MiniCPM5-15B-A2.5B Benchmarks, Architecture, and Local Deployment Limits"
seo_title: "MiniCPM5-15B-A2.5B Benchmarks: AA Index, MoE & Local Setup"
description: "MiniCPM5-15B-A2.5B benchmarks across OpenBMB's 36 tasks and Artificial Analysis (score 11), plus MoE + MOPD design, 9.12 GB Q4 speed, and llama.cpp setup."
keywords: "minicpm5 15b a2.5b, minicpm5 15b, minicpm5 15b a2 5b, moe model, minicpm5 15b a2.5b benchmarks, minicpm5 15b a2.5b gguf"
tags: [openbmb, open-weights, benchmarks, local-llm, moe, on-device]
categories: [frontier-research]
permalink: /tutorials/minicpm5-15b-a2-5b-benchmarks/
thumbnail: "/images/minicpm5-15b-a2-5b-benchmarks/cover.jpg"
og_image: "/images/minicpm5-15b-a2-5b-benchmarks/cover.jpg"
date: 2026-12-07
last_modified_at: 2026-12-07
author_name: "AgentsPulse Editorial Team"
cover_alt: "Artificial Analysis Pareto chart of Intelligence Index versus active parameters, placing MiniCPM5-15B-A2.5B at a score of 11 with 2.77B active parameters on the sub-4B frontier"
cover_width: 1200
cover_height: 630
zoomable_images: true
review_eyebrow: "Benchmarks & architecture"
research_scope: "openbmb/MiniCPM5-15B-A2.5B model card, config.json & GGUF/LCO/MLX/DSpark repos (Dec 3, 2026) · Artificial Analysis evaluation & live model page (Dec 2–7, 2026) · vLLM Recipes · community RTX 3080 & M4 Pro tests"
scope_note: "We did not run MiniCPM5-15B-A2.5B on local hardware ourselves. The 36-benchmark table, RL + MOPD ablation, DSpark acceptance lengths, and iPhone 18 Pro Max speeds come from OpenBMB's model cards; the Intelligence Index (11), 9-evaluation breakdown, verbosity, and per-task runtime come from Artificial Analysis; the 10 GB RTX 3080 speed race comes from @PaulGug (quoted by OpenBMB) and the offline M4 Pro 24 GB walkthrough from QbitAI."
dek: "OpenBMB's Apache 2.0 sparse MoE packs 15B total and 2.5B non-embedding active parameters into a 9.12 GB Q4 GGUF, averages 64.4 on OpenBMB's 36-task table, and sits on Artificial Analysis's sub-4B active Pareto frontier with a score of 11. Independent sub-scores reveal sharp limits—0% on Terminal-Bench 4.1 and 3% on FrontierCode-AA 2.0—making its real advantage clean residency on 8–16 GB local hardware."
key_takeaways:
  - "OpenBMB's 36-benchmark thinking-mode table puts MiniCPM5-15B-A2.5B at a 64.4 average—ahead of Qwen3.6-35B-A3B (59.9) and competitive with 30B dense models—driven by math proofs (IMO-ProofBench 64.1 vs 28.0) and mid-tier agent suites (SWE-Bench Pro Verified 52.2, Terminal-Bench v2.1 50.2), while trailing on LongBench v2 128K (51.1 vs 59.4) and IFBench (64.3 vs 66.7)."
  - "Independent testing by Artificial Analysis (Intelligence Index v5.0.2) gives MiniCPM5-15B-A2.5B a score of 11—highest among open-weight models under 4B active parameters and ahead of 30B Muse Glimmer (6)—yet ranks it #9 of 17 in the 4B–40B open class, exposing hard ceilings on Terminal-Bench 4.1 (0%), FrontierCode-AA 2.0 (3%), and GDP.pdf (4%)."
  - "Knowledge calibration and conciseness stand out in independent testing: MiniCPM5-15B-A2.5B scores -2 on AA-Omniscience Net (23% accuracy, 67% non-hallucination rate, ahead of Qwen3.8 27B at -6) and finishes Index tasks in 84k output tokens / 10.2–11.4 minutes, far faster than Qwen3.8-Flash-Next (29.4 min) or Inkling 2 Mini (14.5 min)."
  - "Inside the 28-layer MiniCPM5MoEForCausalLM backbone (160 routed experts, 16 routed + 1 shared active, 524K context), JustRL-II long-horizon RL across 22 specialist teachers merged via Multi-Teacher On-Policy Distillation (MOPD) adds +7.85 points on average across 12 agent benchmarks over the SFT checkpoint."
  - "On 8–16 GB local hardware, the 9.12 GB Q4_K_M GGUF stays fully GPU-resident (146 tok/s at 51K context on a 10 GB RTX 3080 in a community test vs 38 tok/s for spilling Qwen4-35B-A3B); watch three setup traps—stock llama.cpp requires --min-p 0, LCO prefetch GGUFs require llama.cpp-omni, and multi-turn tool loops must keep prior <think> blocks."
article_toc:
  - id: "minicpm5-15b-a2-5b-benchmarks-official-vs-independent"
    label: "Official vs Artificial Analysis"
  - id: "minicpm5-15b-a2-5b-vs-qwen4-35b-a3b-and-qwen3-8-27b"
    label: "vs Qwen4-35B-A3B & Qwen3.8"
  - id: "minicpm5-15b-a2-5b-architecture-and-mopd-training"
    label: "MoE Architecture & RL + MOPD"
  - id: "minicpm5-15b-a2-5b-gguf-lco-and-hardware-limits"
    label: "GGUF, LCO & 8–16 GB Limits"
  - id: "minicpm5-15b-a2-5b-llama-cpp-vllm-and-dspark-setup"
    label: "llama.cpp, vLLM & DSpark Setup"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/qwen-4-35b-a3b-benchmarks/"
    title: "Qwen 4 35B A3B Benchmarks"
    description: "How Alibaba's 57B-on-disk / 20.5–24.7 GB resident MoE scores 25 on Artificial Analysis and trades VRAM for higher coding depth."
  - url: "/tutorials/qwen-3-8-27b/"
    title: "Qwen 3.8 27B Benchmarks and Setup"
    description: "Dense 27B open model benchmarked directly against MiniCPM5-15B-A2.5B on Artificial Analysis."
  - url: "/tutorials/speculative-decoding-draft-model/"
    title: "Speculative Decoding Draft Model Calibration"
    description: "Why DSpark and similar draft models lose acceptance when miscalibrated and how draft settings affect local throughput."
---

**MiniCPM5-15B-A2.5B** splits cleanly between headline capability density and hard agentic ceilings. Released on December 3, 2026 by OpenBMB (the joint lab of Tsinghua University's NLP group and ModelBest) under Apache 2.0, the text-only sparse Mixture-of-Experts model carries **15B total parameters** and **2.5B non-embedding active parameters** (measured as **2.77B active per token** by Artificial Analysis) across a **524,288-token** context window. In OpenBMB's 36-benchmark thinking-mode table, it averages **64.4**—beating Qwen3.6-35B-A3B (59.9) with less than half the weights—and holds an official **123/126** gold-medal certification from the CMO 2026 finals (plus a self-evaluated **32/42** on IMO 2026 against a 29-point gold cutoff).

Independent evaluation by [Artificial Analysis](https://artificialanalysis.ai/articles/openbmb-s-minicpm5-15b-a2-5b-scores-the-highest-of-any-open-weights-model-under-4b-active-parameters) confirms the parameter-efficiency edge while resetting expectations on hard tasks. MiniCPM5-15B-A2.5B scores **11** on the Artificial Analysis Intelligence Index v5.0.2—the highest score among open-weight models activating fewer than 4B parameters, ahead of Meta's 30B dense Muse Glimmer (6)—yet ranks **#9 of 17** in the broader 4B–40B open-weight class (class median: 11) and falls to **0% on Terminal-Bench 4.1**, **3% on FrontierCode-AA 2.0**, and **4% on GDP.pdf**. For local builders, the practical decision hinges on memory: its **9.12 GB** `Q4_K_M` GGUF stays completely inside a 10–16 GB GPU or 16 GB laptop where larger rivals like [Qwen 4 35B A3B](/tutorials/qwen-4-35b-a3b-benchmarks/) spill to host RAM and lose three-quarters of their speed.

| Specification | MiniCPM5-15B-A2.5B verified figure | Source & caveat |
|---|---|---|
| License & release | Apache 2.0, Dec 3, 2026 (text in / text out) | Official HF model card (`openbmb/MiniCPM5-15B-A2.5B`); no dedicated paper yet |
| Parameters | 15.00B total (15,002,556,640); 2.5B non-embedding active (2.77B–2.8B total active) | `config.json`, vLLM Recipes, Artificial Analysis |
| Backbone & context | 28 layers (Layer 0 dense MLP + 27 MoE layers, 160 routed experts, 16 routed + 1 shared); GQA 32Q/2KV; 524,288 ctx | `config.json` (`MiniCPM5MoEForCausalLM`, `use_gated_attention: true`) |
| Official 36-task average | **64.4** (leads MoE peers on 22/36 tasks; IMO-ProofBench 64.1; SWE-Bench Pro Verified 52.2) | OpenBMB internal think-mode eval (excludes Dec 4 Qwen4-35B-A3B) |
| Independent AA Index v5.0.2 | **11** (#1 under 4B active; #9/17 in 4B–40B open class); AA-Omniscience Net **-2** | Artificial Analysis (Dec 2 article & Dec 7 live model page) |
| Independent runtime efficiency | 84k tokens / 10.2 min per task (Dec 2); 94.3M suite tokens / 11.4 min / 123 tok/s (Dec 7) | Artificial Analysis on OpenBMB endpoint |
| Quantized file sizes | BF16 30 GB · Q8_0 16 GB · Q4_K_M 9.12 GB · MLX 4-bit 9.22 GB · GPTQ INT4 8.6 GB · `Q3_gud-LCO` 6.82 GB | Official Hugging Face repositories |
| Reported local speed | 52 tok/s unconstrained / 30 tok/s at ~3 GB RAM on iPhone 18 Pro Max (vendor); 146 tok/s Q4 at 51K ctx on 10 GB RTX 3080 (community) | OpenBMB model card; `@PaulGug` X test quoted by OpenBMB |

## MiniCPM5-15B-A2.5B benchmarks: official 36-task table vs Artificial Analysis {#minicpm5-15b-a2-5b-benchmarks-official-vs-independent}

MiniCPM5-15B-A2.5B averages **64.4** across OpenBMB's 36-benchmark thinking-mode table—ahead of Qwen3.6-35B-A3B (59.9) and competitive with 30B dense peers—while scoring **11** on Artificial Analysis's independent Intelligence Index v5.0.2, where hard software-engineering and terminal tests drop sharply toward zero. Reading both scorecards side by side shows exactly which workloads fall on the strong side of that split.

In OpenBMB's internal evaluation (all thinking-mode runs except three `*` entries pulled from Artificial Analysis; coding agents run on `mswe-2.4.6` and `codex-0.142.1`), MiniCPM5-15B-A2.5B ranks first among the six compared MoE models on **22 of 36 benchmarks**. Its biggest leads appear in competition math, proof writing, and mid-tier agent loops, whereas long-context comprehension at 128K and strict instruction-following benchmarks trail larger Qwen and Gemma models.

| Benchmark (OpenBMB table) | Category | MiniCPM5-15B-A2.5B | Qwen3.6-35B-A3B | Gemma-4-26B-A4B-it | Qwen3.6-27B (Dense) | Muse-Glimmer-30B (Dense) |
|---|---|---:|---:|---:|---:|---:|
| **36-Benchmark Average** | Overall | **64.4** | 59.9 | 55.1 | 63.0 | 61.5 |
| IMO-ProofBench | Math proofs | **64.1** | 28.0 | 19.5 | 35.8 | 35.8 |
| AIME 2025 / AIME 2026 | Competition math | **97.3 / 95.8** | 92.3 / 89.2 | 88.3 / 87.5 | 92.9 / 94.4 | 94.6 / 93.1 |
| LiveCodeBench v6 | Competitive code | 82.1 | 73.0 | 76.0 | 79.4 | **83.4** |
| SWE-Bench Verified | Coding agent | 68.4 | 67.8 | 58.4 | 70.7 | **72.0** |
| SWE-Bench Pro Verified | Hard coding agent | **52.2** | 47.3 | 20.9 | 50.6 | 44.9 |
| Terminal-Bench v2.1 | Terminal agent | 50.2 | 44.9 | 39.0 | **60.7** | 50.2 |
| AutomationBench (v1.0.6) | SaaS workflows | **26.2** | 8.3 | 13.8 | 14.5 | 14.3 |
| Claw-Gym | General agent | **73.2** | 64.5 | 72.0 | 65.1 | 65.1 |
| MMLU-Pro | General knowledge | 83.5 | 84.7 | 83.9 | **85.7** | 83.4 |
| IFBench | Instruction following | 64.3 | 66.7 | **83.7** | 70.3 | 75.3 |
| LongBench v2 (128K) | Long context | 51.1 | 59.4 | 58.5 | **61.2** | 58.9 |

*Source: OpenBMB official model card (`openbmb/MiniCPM5-15B-A2.5B`, Dec 3, 2026). All scores above are OpenBMB internal thinking-mode runs; bold marks the highest score in each row among the five listed models.*

Artificial Analysis's December 2 independent audit explains why a model averaging 64.4 on OpenBMB's table sits at **11** on the 0–100 Intelligence Index v5.0.2. That score puts MiniCPM5-15B-A2.5B on the Pareto frontier for both total and active parameters—tying K2 Horizon 7B (11) and beating Meta's Muse Glimmer 30B (6) with 91% fewer active parameters—yet places it **#9 of 17** in the 4B–40B open-weight bracket (class median: 11).

<img src="/images/minicpm5-15b-a2-5b-benchmarks/aa-intelligence-pareto.jpg" alt="Artificial Analysis Intelligence Index v5.0.2 bar chart and active-parameter Pareto scatter plot comparing MiniCPM5-15B-A2.5B at score 11 with 2.77B active parameters against Qwen3.8-Flash-Next at 28, Ling-3.2-air at 23, Inkling 2 Mini at 20, Qwen3.8 27B at 20, K2 Horizon MoVA 36B A4B at 14, and Muse Glimmer at 6" width="1600" height="1426" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Artificial Analysis Intelligence Index v5.0.2 and active-parameter Pareto frontier. MiniCPM5-15B-A2.5B leads all open-weight models below 4B active parameters at 11, while trailing larger open models such as Qwen3.8 27B (20), Inkling 2 Mini (20), and Qwen3.8-Flash-Next (28). Source: [Artificial Analysis](https://artificialanalysis.ai/articles/openbmb-s-minicpm5-15b-a2-5b-scores-the-highest-of-any-open-weights-model-under-4b-active-parameters).*

Looking inside the nine sub-evaluations resolves the apparent contradiction between OpenBMB's 50.2 terminal score and Artificial Analysis's 0%: OpenBMB reported **Terminal-Bench v2.1**, whereas Artificial Analysis evaluated the much harder **Terminal-Bench 4.1**. Across the independent suite, MiniCPM5-15B-A2.5B excels at factual restraint and mid-complexity SaaS automation, then hits a wall on frontier repository engineering, scientific terminal work, and multi-document PDF reasoning.

| Artificial Analysis v5.0.2 evaluation | MiniCPM5-15B-A2.5B | K2 Horizon MoVA 36B A4B | Qwen3.8 27B (xhigh) | Inkling 2 Mini | Qwen3.8-Flash-Next |
|---|---:|---:|---:|---:|---:|
| **Intelligence Index v5.0.2** | **11** | 14 | 20 | 20 | 28 |
| AA-Omniscience v1.1 Net Score | **-2** | -11 | -6 | -9 | -12 |
| AA-Omniscience Accuracy / Non-Hallucination | 23% / 67% | 15% / 69% | 17% / 71% | 21% / 63% | 24% / 53% |
| AutomationBench-AA | 28% | 26% | 48% | 42% | 56% |
| AA-Briefcase v1.1 (Elo) | 792 | 1164 | 1391 | 1263 | 1568 |
| HLE-Diamond | 8% | 9% | 15% | 15% | 16% |
| GDP.pdf (All-pass) | 4% | 4% | 16% | 17% | 16% |
| FrontierCode-AA 2.0 | 3% | 5% | 15% | 15% | 27% |
| CritPt v2 (Hard Subset) | 2% | 8% | 4% | 17% | 25% |
| Terminal-Bench 4.1 | 0% | 0% | 6% | 6% | 24% |
| Terminal-Bench-Science 0.1 | 0% | 0% | 0% | 1% | 7% |

*Source: Artificial Analysis December 2, 2026 evaluation charts and live model page. Higher is better on every row.*

<img src="/images/minicpm5-15b-a2-5b-benchmarks/aa-evaluations-breakdown.jpg" alt="Ten-panel Artificial Analysis evaluation breakdown showing MiniCPM5-15B-A2.5B at 792 Elo on AA-Briefcase v1.1, 23% accuracy and 67% non-hallucination on AA-Omniscience v1.1, 28% on AutomationBench-AA, 8% on HLE-Diamond, 4% on GDP.pdf, 3% on FrontierCode-AA 2.0, 2% on CritPt v2, and 0% on Terminal-Bench 4.1 and Terminal-Bench-Science 0.1" width="1600" height="2255" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*All nine Intelligence Index sub-evaluations plus Omniscience non-hallucination rate. MiniCPM5-15B-A2.5B avoids hallucination better than larger peers (-2 net score), but hits 0–4% ceilings on Terminal-Bench 4.1, FrontierCode-AA 2.0, and GDP.pdf. Source: [Artificial Analysis](https://artificialanalysis.ai/articles/openbmb-s-minicpm5-15b-a2-5b-scores-the-highest-of-any-open-weights-model-under-4b-active-parameters).*

Where MiniCPM5-15B-A2.5B genuinely separates itself in independent testing is **conciseness and wall-clock speed**. On Artificial Analysis's December 2 benchmark run, it spent **84k output tokens per Index task** (50k reasoning + 33k answer) versus 96k for K2 Horizon MoVA 36B A4B, 110k for [Qwen 3.8 27B](/tutorials/qwen-3-8-27b/) (`xhigh`), 148k for Qwen3.8-Flash-Next, and 152k for [Inkling 2 Mini](/tutorials/inkling-2-mini-ollama/). That brevity kept end-to-end runtime to **10.2 minutes per task** on OpenBMB's endpoint (updated to **11.4 minutes** at 123 tok/s and 94.3M suite output tokens on the December 7 live model page), compared with **14.5 minutes** for Inkling 2 Mini and **29.4 minutes** for Qwen3.8-Flash-Next.

<img src="/images/minicpm5-15b-a2-5b-benchmarks/aa-tokens-and-time.jpg" alt="Artificial Analysis charts of output tokens per Intelligence Index task (84k total: 50k reasoning plus 33k answer for MiniCPM5-15B-A2.5B) and minutes per task (10.2 minutes vs 14.5 for Inkling 2 Mini, 29.4 for Qwen3.8-Flash-Next, and 31.2 for Qwen3.8 27B xhigh)" width="1600" height="1263" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Token budget and end-to-end runtime per Intelligence Index task. MiniCPM5-15B-A2.5B uses nearly half the output tokens of Inkling 2 Mini and finishes in roughly a third of the time taken by Qwen3.8-Flash-Next or Qwen3.8 27B (`xhigh`). Source: [Artificial Analysis](https://artificialanalysis.ai/articles/openbmb-s-minicpm5-15b-a2-5b-scores-the-highest-of-any-open-weights-model-under-4b-active-parameters).*

<p><strong>Cloud escalation for hard agent loops.</strong> Because MiniCPM5-15B-A2.5B hits 0% on Terminal-Bench 4.1 and 3% on FrontierCode-AA 2.0, local agent harnesses still need a hosted fallback when a multi-file refactor or deep debugging task stalls; if you route overflow calls across Claude, OpenAI, Gemini, DeepSeek, or Qwen models without maintaining separate billing accounts, a shared gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=minicpm5-15b-a2-5b-benchmarks" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> is an option.</p>

## MiniCPM5-15B-A2.5B vs Qwen4-35B-A3B and Qwen3.8-27B: 10 GB VRAM comparison {#minicpm5-15b-a2-5b-vs-qwen4-35b-a3b-and-qwen3-8-27b}

**Qwen4-35B-A3B wins decisively on raw capability once you have 24–32 GB of memory (25 vs 11 on Artificial Analysis), while MiniCPM5-15B-A2.5B wins on 8–16 GB hardware where larger MoEs spill off the GPU.** OpenBMB published its comparison table on December 3, one day before Alibaba shipped [Qwen 4 35B A3B](/tutorials/qwen-4-35b-a3b-benchmarks/), so the two models never appear side by side in OpenBMB's launch chart.

| Metric | MiniCPM5-15B-A2.5B | Qwen4-35B-A3B | Qwen3.8-27B (Dense) | Inkling 2 Mini |
|---|---|---|---|---|
| Release & license | Dec 3, 2026 · Apache 2.0 | Dec 4, 2026 · Apache 2.0 | Nov 2026 · Open weights | Nov 2026 · Open weights |
| Total / active params | 15B / 2.5B (2.77B AA) | 57B stored (35B core + 20.5B PLE + 2B MTP) / 3–3.8B | 27B / 27B | 26.4B looped MoE |
| Native context & modality | 524K · Text only | 1M · Text, image, video | 256K+ · Text | Text |
| AA Intelligence Index v5.0.2 | **11** | **25** (`xhigh`) | **20** (`xhigh`) | **20** |
| AA Time per task | **10.2–11.4 min** | 14.3 min (`xhigh`) | 31.2 min (`xhigh`) | 14.5 min |
| 4-bit local disk / resident RAM | **9.12 GB** disk & RAM (`Q4_K_M`) | 32–36 GB disk / 20.5–24.7 GB RAM (PLE on SSD) | ~17 GB | 32 GB+ Mac (Ollama) |
| 10 GB RTX 3080 Q4 speed (51K ctx) | **146 tok/s** (community) | 38 tok/s (spills VRAM) | Spills VRAM | — |

*Sources: Official HF model cards, Artificial Analysis (Dec 2–7, 2026), AgentsPulse Qwen4-35B-A3B and Qwen3.8-27B analyses, and `@PaulGug`'s December 5 RTX 3080 test quoted by OpenBMB.*

That hardware cliff showed up immediately in community testing. On December 5, `@PaulGug` ran an output speed race on a **10 GB RTX 3080 at 51K context** using official 4-bit GGUF builds: **MiniCPM5-15B-A2.5B reached 146 tok/s**, ahead of WeMM-Ecom-9B (102 tok/s), NeoHorse 1 9B (99 tok/s), Gemma 4 12B IT (72 tok/s), and **Qwen4-35B-A3B at 38 tok/s**. Because Qwen4-35B-A3B needs at least 20.5 GB of resident memory even with its Engram table on SSD, a 10 GB card forces heavy PCIe offloading; MiniCPM5-15B-A2.5B's 9.12 GB `Q4_K_M` file fits cleanly alongside a 51K KV cache (aided by its 2-KV-head GQA design).

In practical local agent workflows, third-party hands-on testing reinforces that boundary. In an offline walkthrough published by QbitAI on December 5 on a **24 GB M4 Pro MacBook Pro** running the 4-bit GGUF through `llama.cpp` and OpenCode, MiniCPM5-15B-A2.5B generated a working single-file interactive HTML replay from F1 lap data, spotted two missing edge cases in an IMO Problem 4 proof draft, located and fixed an overnight shift-counting bug in a Python codebase with a new regression test, and reconciled six order/refund records into CSV—yet missed the optimal strategy on a best-of-three probability puzzle (recommending a 60% Game-1 boost instead of a 61.2% wait-for-Game-2/3 policy even after calculating the 49.2% and 12% winning branches). Across [open-weight models ranked by hardware tier](/tutorials/best-open-weight-models/), MiniCPM5-15B-A2.5B fits the **8–16 GB fast local coding and private-document slot**, while 24–32 GB workstations get substantially deeper coding performance from Qwen4-35B-A3B.

## MiniCPM5-15B-A2.5B architecture and RL + MOPD training recipe {#minicpm5-15b-a2-5b-architecture-and-mopd-training}

MiniCPM5-15B-A2.5B reaches its capability density through a compact **28-layer gated-attention MoE model** (`MiniCPM5MoEForCausalLM`) paired with a multi-stage post-training pipeline that merges **22 specialized RL teacher models** via Multi-Teacher On-Policy Distillation (MOPD), adding **+7.85 points on average** across 12 agent benchmarks over its SFT checkpoint.

According to the repository's `config.json`, the architecture avoids complex hybrid linear-attention blocks in favor of a lean, quantization-friendly sparse MoE stack:

- **Layer layout**: 28 transformer layers total (`hidden_size: 2,048`, untied embeddings with `vocab_size: 130,560`). Layer 0 is a dense MLP (`intermediate_size: 8,192`, `first_k_dense_replace: 1`); Layers 1–27 are MoE layers.
- **Fine-grained MoE routing**: Each MoE layer holds **160 routed experts** (`moe_intermediate_size: 512`), activating **16 routed experts plus 1 shared expert** per token with `routed_scaling_factor: 3.66` and FP32 sigmoid routing (confirmed in vLLM PR #69127). Total safetensors weight count is **15,002,556,640** parameters, with ~2.5B non-embedding parameters active per token.
- **Gated GQA with 2 KV heads**: Every layer enables gated attention (`use_gated_attention: true`) with **32 query heads, 2 key-value heads** (`head_dim: 128`), and `rope_theta: 5,000,000` supporting up to **524,288 tokens** natively. Having only 2 KV heads across 28 layers keeps KV-cache growth modest during 32K–128K local agent sessions—unlike denser-KV architectures or massive host-RAM lookup tables found in [Hy4 Flash GGUF](/tutorials/hy4-flash-gguf/) or [Edge0-145B](/tutorials/edge0-145b-hardware-requirements/).

<img src="/images/minicpm5-15b-a2-5b-benchmarks/training-recipe.jpg" alt="OpenBMB MiniCPM5-15B-A2.5B training pipeline diagram showing Pre-Training (15T Stable, 4T Short Decay, 32K to 512K Long Decay), 1.5T Mid-Training, SFT (400B Deep Thinking plus 200B Fusion Thinking), and RL plus Multi-Teacher On-Policy Distillation from Reasoning, General, and Agentic RL teachers into the final release" width="1600" height="590" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*MiniCPM5-15B-A2.5B end-to-end training pipeline across pre-training (19T+ tokens plus 32K→512K decay), 1.5T mid-training, 600B thinking SFT, and 22-teacher RL + OPD. Source: [OpenBMB MiniCPM5-15B-A2.5B model card](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B).*

OpenBMB released four intermediate BF16 checkpoints alongside the final weights (`Base`, `Midtrain`, `SFT`, and final `RL + OPD`), making the post-training recipe unusually transparent:

1. **UltraData pre-training and mid-training**: **15T tokens** of stable training, **4T tokens** of short decay, and progressive context extension (**32K → 128K → 256K → 512K**) produce `MiniCPM5-15B-A2.5B-Base`, followed by **1.5T tokens** of mid-training (`Midtrain`).
2. **Two-phase thinking SFT**: **400B tokens** of Deep Thinking SFT plus **200B tokens** of Fusion Thinking SFT produce `MiniCPM5-15B-A2.5B-SFT`, enabling switchable thinking/non-thinking generation.
3. **JustRL-II + 22-teacher MOPD**: OpenBMB synthesized millions of interactive task environments to train **22 domain-specific RL teachers** (math, code, agents, general writing) with JustRL-II. Instead of running expensive live rollouts against all 22 teachers simultaneously, the MOPD stage uses an offline data-generation strategy that reuses each RL teacher's training prompts and replaces verification rewards with token-level **reverse KL divergence** between the student and teacher full-vocabulary distributions.

<img src="/images/minicpm5-15b-a2-5b-benchmarks/rl-opd-agent-gains.jpg" alt="OpenBMB horizontal stacked bar chart showing MiniCPM5-15B-A2.5B score gains from RL plus OPD over the SFT baseline across 12 agent benchmarks, led by Terminal-Bench v2.1 (+17.39 to 50.19), SWE-Bench-Verified (+14.80 to 68.40), MCP-Atlas (+9.40 to 48.60), Claw-Gym (+8.86 to 73.24), and AA-Briefcase v1.1 (+8.65 to 14.60)" width="1600" height="1042" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Agent benchmark gains from JustRL-II + 22-teacher MOPD over `MiniCPM5-15B-A2.5B-SFT` (+7.85 average across 12 tasks). Largest jumps appear on Terminal-Bench v2.1 (+17.39) and SWE-Bench-Verified (+14.80). Source: [OpenBMB MiniCPM5-15B-A2.5B model card](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B).*

The ablation explains both MiniCPM5's strengths and its blind spots: RL + MOPD drives huge gains on structured terminal, tool, and repository loops (**Terminal-Bench v2.1** jumps from 32.80 to 50.19, **SWE-Bench-Verified** from 53.60 to 68.40, **MCP-Atlas** from 39.20 to 48.60, and **AA-Briefcase v1.1** from 5.95 to 14.60), yet cannot manufacture the broad world knowledge or 128K multi-hop retrieval capacity of a 30B+ dense parameter store—hence the 8.3-point lag behind Qwen3.6-35B-A3B on LongBench v2 128K.

## MiniCPM5-15B-A2.5B GGUF, LCO prefetching, and 8–16 GB hardware limits {#minicpm5-15b-a2-5b-gguf-lco-and-hardware-limits}

Running MiniCPM5-15B-A2.5B locally requires matching the **exact quantization repo to your runtime**: standard `Q4_K_M` GGUF (**9.12 GB**) and Apple Silicon MLX 4-bit (**9.22 GB**) fit comfortably on 12–16 GB GPUs and 16 GB Macs, whereas OpenBMB's phone-oriented **`Q3_gud-LCO` (6.82 GB)** and **`Q4_K_M-LCO` (9.19 GB)** files require the custom `llama.cpp-omni` fork and will fail to load in stock `llama.cpp`.

| Official Hugging Face repository | File size | Runtime compatibility | Target hardware & notes |
|---|---|---|---|
| `openbmb/MiniCPM5-15B-A2.5B` (BF16) | 30.0 GB (vLLM ~36 GB VRAM) | vLLM, SGLang, Transformers >= 5.25.0 | Single 40–80 GB GPU (H100/H200/A100) or 48 GB+ Mac |
| `openbmb/MiniCPM5-15B-A2.5B-GPTQ` (INT4) | 8.6 GB (vLLM ~11 GB VRAM) | vLLM, SGLang | 12–24 GB server/workstation GPU with KV cache headroom |
| `openbmb/MiniCPM5-15B-A2.5B-GGUF` (`Q8_0`) | 16.0 GB | Stock `llama.cpp` b12847+, Ollama, LM Studio | 24 GB GPU or 32 GB Mac; minimal quant loss |
| `openbmb/MiniCPM5-15B-A2.5B-GGUF` (`Q4_K_M`) | **9.12 GB** | Stock `llama.cpp` b12847+, Ollama, LM Studio | 10–16 GB GPU (RTX 3080/4070/4080) or 16 GB Mac |
| `openbmb/MiniCPM5-15B-A2.5B-MLX` (4-bit) | **9.22 GB** | MLX-VLM / Apple Silicon | 16–24 GB Apple Silicon Mac |
| `openbmb/MiniCPM5-15B-A2.5B-Q4_K_M-LCO-GGUF` | 9.19 GB | **`llama.cpp-omni` only** (not stock `llama.cpp`) | Repacked weights + embedded expert predictor |
| `openbmb/MiniCPM5-15B-A2.5B-Q3_gud-LCO-GGUF` | **6.82 GB** | **`llama.cpp-omni` / MiniCPM-V-Apps (iOS)** only | Routed experts in `Q3_K`, rest `Q4_K_M`; built for <=12 GB phones |
| `openbmb/MiniCPM5-15B-A2.5B-DSpark-GGUF` | 862 MB | Stock `llama.cpp` + vLLM/SGLang (BF16 repo) | Optional 0.43B speculative draft model (up to 7 draft tokens) |

*Sources: Direct file-tree inspection of official `openbmb/*` Hugging Face repositories and [vLLM Recipes](https://recipes.vllm.ai/openbmb/MiniCPM5-15B-A2.5B) (checked Dec 7, 2026).*

### MiniCPM5 15B 3 GB phone RAM streaming: how LES 1.0 and LCO work

Because a Mixture-of-Experts model stores all 160 experts even though only 16 fire per token, a standard 4-bit load still needs ~9.1 GB of memory. OpenBMB's **30 tok/s at ~3 GB RAM on an iPhone 18 Pro Max** (vendor-reported; 52 tok/s unconstrained) relies on two mechanisms bundled inside the LCO repositories:

1. **Native prefetch-routing training on LES 1.0**: OpenBMB trained the model alongside a small built-in expert predictor packed directly into the `-LCO.gguf` file, reporting an average **~11%** gain in next-layer expert-prefetch prediction accuracy.
2. **`llama.cpp-omni` Memory Saver streaming**: On phones with <=12 GB RAM (where iOS restricts per-app memory well below total RAM), `llama.cpp-omni` keeps non-expert weights plus a small hot-expert cache (~3 GB) in RAM and streams cold experts from flash storage ahead of execution using the embedded predictor. On desktops or laptops with enough free RAM, Fastest mode memory-maps the entire file.

No independent third-party benchmark has verified the iPhone 18 Pro Max 30 tok/s or 52 tok/s measurements yet, and downloading the `-LCO` GGUFs for stock `llama.cpp`, Ollama, or LM Studio will fail—desktop users should stick to `openbmb/MiniCPM5-15B-A2.5B-GGUF`.

## MiniCPM5-15B-A2.5B llama.cpp, vLLM, and DSpark setup {#minicpm5-15b-a2-5b-llama-cpp-vllm-and-dspark-setup}

Three runtime flags separate a clean MiniCPM5-15B-A2.5B deployment from broken loops or garbled tool calls: pass **`--min-p 0`** in stock `llama.cpp` (b12847+), pair **`--tool-call-parser minicpm5`** with **`--reasoning-parser qwen3`** in vLLM or SGLang, and **retain prior `<think>` blocks** in multi-turn agent loops.

### MiniCPM5-15B-A2.5B llama.cpp flags and the `--min-p 0` repetition fix

Stock `llama.cpp` defaults to `min_p=0.05`, filtering out any candidate token below 5% of the top token's probability. OpenBMB explicitly warns that on MiniCPM5-15B-A2.5B this threshold clips the exact transition tokens needed to exit repetitive loops. Disable it explicitly and use OpenBMB's recommended thinking-mode sampling (`temperature=1.0`, `top_p=0.95`, `min_p=0.0`; add `repetition_penalty=1.05` if looping persists):

```bash
./llama-server \
  -m MiniCPM5-15B-A2.5B-Q4_K_M.gguf \
  -a MiniCPM5-15B-A2.5B \
  --port 8080 -ngl 99 -fa on --min-p 0 -c 32768 --jinja
```

For non-thinking mode (`enable_thinking: false` in `chat_template_kwargs`, or `reasoning: {"effort": "none"}` on Responses endpoints), switch to `temperature=0.7`, `top_p=0.80`, `top_k=20`, and `presence_penalty=1.5`.

### DSpark speculative decoding: 0.43B draft model tuning

OpenBMB ships a dedicated 5-layer **DSpark** draft model (`openbmb/MiniCPM5-15B-A2.5B-DSpark`, ~0.43B non-shared parameters, **862 MB** in GGUF) that taps target hidden states from layers `[1, 7, 13, 19, 25]` and drafts up to **7 tokens per forward pass** without changing the target output distribution. In OpenBMB's BF16 evaluation (capped at 4,096 new tokens thinking / 2,048 non-thinking), mean acceptance length reaches **4.12** in greedy thinking mode (**4.98** math, **4.41** code, **3.67** general) and **3.46** at `T=1.0` (non-thinking: **3.82** at `T=0`, **3.40** at `T=1.0`).

Because quantized target weights lower draft-target alignment—a general behavior we examined in our [speculative decoding draft calibration analysis](/tutorials/speculative-decoding-draft-model/)—OpenBMB recommends reducing `--spec-draft-n-max` from 7 down to **2** when pairing DSpark with `Q4_K_M` in `llama.cpp`:

```bash
./llama-server \
  -m MiniCPM5-15B-A2.5B-Q4_K_M.gguf \
  -a MiniCPM5-15B-A2.5B \
  --port 8080 -ngl 99 -fa on --min-p 0 -c 32768 --jinja \
  -md MiniCPM5-15B-A2.5B-DSpark.gguf \
  --spec-type draft-dspark --spec-draft-n-max 2 --spec-draft-p-min 0 \
  --n-gpu-layers-draft 99
```

### vLLM, SGLang, and coding-agent harness integration

In datacenter or multi-user setups, vLLM (0.36.0+ nightly with PRs #69127 and #69128) and SGLang (main branch with PRs #52071 and #52072) natively implement `minicpm5_moe`—no `trust_remote_code` required (Transformers >= 5.25.0 also includes native support). To serve tool-calling agents such as Claude Code (Anthropic Messages protocol), Codex CLI (OpenAI Responses), [DeepSeek Harness](/tutorials/deepseek-harness-modes-explained/), or OpenCode, enable both parsers:

```bash
vllm serve openbmb/MiniCPM5-15B-A2.5B \
  --served-model-name MiniCPM5-15B-A2.5B \
  --port 8000 --max-model-len 32768 \
  --enable-auto-tool-choice \
  --tool-call-parser minicpm5 \
  --reasoning-parser qwen3 \
  --speculative-config '{"method":"dspark","model":"openbmb/MiniCPM5-15B-A2.5B-DSpark","num_speculative_tokens":7}'
```

One integration detail directly affects latency in multi-turn coding agents: MiniCPM5-15B-A2.5B's `chat_template.jinja` **does not strip historical `<think>` blocks**. OpenBMB advises passing prior `reasoning_content` back across consecutive tool-calling turns so the prompt prefix stays byte-identical and preserves Prefix KV Cache hits—otherwise every tool response forces a full prefill recomputation. For single-GPU 12–24 GB servers, swap the model path to `openbmb/MiniCPM5-15B-A2.5B-GPTQ` (~11 GB VRAM per vLLM Recipes).

## References {#references}

1. OpenBMB, *openbmb/MiniCPM5-15B-A2.5B Model Card, `config.json`, and Official Quantization Repositories (GGUF, LCO, MLX, GPTQ, DSpark)* (December 3, 2026): [https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)
2. Artificial Analysis, *OpenBMB's MiniCPM5-15B-A2.5B scores 11 on the Artificial Analysis Intelligence Index, the highest of any open weights model under 4B active parameters* (December 2, 2026): [https://artificialanalysis.ai/articles/openbmb-s-minicpm5-15b-a2-5b-scores-the-highest-of-any-open-weights-model-under-4b-active-parameters](https://artificialanalysis.ai/articles/openbmb-s-minicpm5-15b-a2-5b-scores-the-highest-of-any-open-weights-model-under-4b-active-parameters)
3. Artificial Analysis, *MiniCPM5-15B-A2.5B: Intelligence, Performance & Price Analysis* (checked December 7, 2026): [https://artificialanalysis.ai/models/minicpm5-15b-a2-5b](https://artificialanalysis.ai/models/minicpm5-15b-a2-5b)
4. vLLM Recipes, *openbmb/MiniCPM5-15B-A2.5B Serving Guide* (December 2026): [https://recipes.vllm.ai/openbmb/MiniCPM5-15B-A2.5B](https://recipes.vllm.ai/openbmb/MiniCPM5-15B-A2.5B)
5. OpenBMB on X (quoting `@PaulGug`), *10 GB RTX 3080 51K-context output speed race* (December 5, 2026): [https://x.com/OpenBMB/status/2129045831974264865](https://x.com/OpenBMB/status/2129045831974264865)
