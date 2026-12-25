---
layout: article-sky
article_variant: research-review
lang: en
title: "Local AI Intelligence Index: Best Local LLMs by VRAM, Quant Cliffs & Cost"
seo_title: "Local AI Intelligence Index: Best Local LLMs by VRAM & Cost"
description: "Audit of all 86 Pi runs in Hugging Face's Local AI Intelligence Index v0.1: 16-200 GB VRAM winners, bootstrap ties, 2-bit quant cliffs, and API cost."
keywords: "local ai intelligence index, local llm leaderboard, best local llm for coding, local llm benchmark comparison, local llm leaderboard huggingface"
tags: [local-llm, quantization, benchmarks, huggingface, llama-cpp, vllm, coding-agents]
categories: [frontier-research]
permalink: /tutorials/local-ai-intelligence-index/
thumbnail: "/images/local-ai-intelligence-index/cover.png"
og_image: "/images/local-ai-intelligence-index/cover.png"
date: 2026-12-25
last_modified_at: 2026-12-25
author_name: "AgentsPulse Editorial Team"
cover_alt: "Scatter chart of the Local AI Intelligence Index v0.1 Pareto frontier plotting index score against minimum 262K-context VRAM from 8 GB to 256 GB across 86 official Pi runs"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Local quantization & VRAM benchmark audit"
research_scope: "Hugging Face OpenEvals Local LLM Leaderboard live snapshot (index.json, results.json, tb21.json, tb41.json, ties.json · 2026-12-25 18:58 UTC) · Official Methodology page (v0.1 preview) · harbor-hf-jobs source repository"
scope_note: "Audited December 25, 2026 directly against OpenEvals's published JSON files (86 official Pi 1.10.0 runs and 4 incomplete unranked runs). All self-served evaluations ran on hosted NVIDIA H200 and RTX PRO 6000 GPUs through Hugging Face Jobs rather than consumer desktops; wall-clock times and cloud GPU costs reflect those datacenter servers, while minimum VRAM figures cover one request at a 262,144-token context window."
dek: "In Hugging Face OpenEvals's Local AI Intelligence Index v0.1 (86 official Pi runs as of December 25, 2026), a 15.8 GB quant of Muse-Glimmer-1.5-30B scores 72.8—beating every Qwen4-35B-A3B checkpoint on the board—while two 2-bit quants of the same 30B model separate by 66.2 points and rented cloud GPUs cost 20x to 39x more per task than hosted FP8 APIs."
key_takeaways:
  - "Across 86 official Pi 1.10.0 runs (DeepSWE 113 tasks + Terminal-Bench 2.1 88 tasks, 262K context), Muse-Glimmer-1.5-30B owns every consumer GPU tier: GSQ-RCO IQ3_S leads <=16 GB VRAM at 72.8 (15.8 GB), UD-Q5_K_M leads <=24 GB at 74.2 (23.2 GB), and Q8_0 leads <=48 GB at 75.3 (33.3 GB)."
  - "At the top end, DeepSeek-V4.1-Flash UD-Q2_K_XL (81.4, 201.3 GB VRAM, 334.79 GB file) statistically ties DeepSeek-V4.1-Flash FP8 API (81.0; +0.36, 95% CI [-3.06, +3.82]); paired bootstrap over 10,000 draws shows every adjacent rank from #3 (77.7) through #20 (70.3) is also a statistical tie."
  - "Bit-width alone fails to predict agent reliability: on Muse-Glimmer-1.5-30B, ISTA-DASLab's GSQ-RCO IQ2_XS scores 71.4 in 13.4 GB VRAM, whereas AtomicChat's Uncensored IQ2_XXS collapses to 5.2 (0.0% on DeepSWE) in 12.6 GB VRAM—a 66.2-point cliff."
  - "Renting cloud GPUs to self-host loses heavily on economics: DeepSeek-V4.1-Flash FP8 via API averages $0.061 and 10.3 minutes per DeepSWE task versus $2.403 and 37.4 minutes for UD-Q2_K_XL on 2x H200 (39x higher), and Qwen4 FP8 API ($0.058) undercuts H200-hosted Qwen4 UD-Q4_K_XL ($1.160) by 20x."
  - "On the harder Terminal-Bench 4.1 50-task subset (a future index candidate), scores roughly halve across the board—DeepSeek-V4.1-Flash FP8 drops from 86.7 to 43.0, Muse-Glimmer-1.5 Q8_0 drops from 81.4 to 29.0, and Uncensored Q8_0 loses another 11 points to 18.0."
article_toc:
  - id: "local-ai-intelligence-index-vram-tiers"
    label: "Best Local LLMs by VRAM Tier"
  - id: "huggingface-local-llm-leaderboard-methodology"
    label: "Methodology, Pi Harness & Ties"
  - id: "local-llm-quantization-comparison"
    label: "Quantization Formats & 2-Bit Cliffs"
  - id: "local-llm-cost-per-task-vs-api"
    label: "API vs Rented GPU Cost Math"
  - id: "terminal-bench-4-1-local-llm-performance"
    label: "Terminal-Bench 4.1 Reality Check"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/qwen4-gemma-4-glimmer-comparison/"
    title: "Qwen4 vs Gemma 4 vs Muse Glimmer 1.5 Comparison: Benchmarks, VRAM & Ollama"
    description: "Hosted Artificial Analysis v5.1.1 scores, hallucination rates, and 1M context VRAM math for the 30B class."
  - url: "/tutorials/muse-glimmer-1-5-benchmarks/"
    title: "Muse Glimmer 1.5 Benchmarks, VRAM Math, and Unsloth GGUF vs Qwen4"
    description: "Deep dive into Meta's 30B dense model architecture, 4-bit KV cache, and local GGUF options."
  - url: "/tutorials/deepseek-v4-1-flash-1214-benchmarks/"
    title: "DeepSeek V4.1 Flash 1214 Benchmarks: 1214 vs 1017, 8K Token Cliff, and Computer Use"
    description: "Independent evaluation of the base DeepSeek-V4.1-Flash checkpoint behind the top five local runs."
---

A single 16 GB consumer GPU now runs an autonomous coding agent that outscores every 35B Qwen4 checkpoint—including Alibaba's hosted FP8 API—by more than 7 to 11 points. That result sits inside the **Local AI Intelligence Index** v0.1 preview from Hugging Face's OpenEvals team, led by Niels Rogge, which benchmarks downloadable quantized weights (`GGUF`, `EXL3`, `NVFP4`, `MXFP4`) served through real local engines (`llama.cpp`, `TabbyAPI`, `vLLM`) rather than full-precision datacenter endpoints.

When Rogge first previewed the **Local LLM Leaderboard** on December 22, 2026 (reporting roughly 12,000 GPU hours across all Space evaluations), the board held 64 runs with three provisional entries still relying on the older `terminus-2` harness. By the live December 25, 2026 (18:58 UTC) snapshot audited here, all **86 ranked runs** across 10 base models have finished migrating to the standardized **Pi 1.10.0** coding harness, leaving zero provisional rows and four incomplete unranked runs. Joining OpenEvals's raw `index.json`, `results.json`, `ties.json`, and `tb41.json` files turns 86 scattered points into clear hardware picks—and exposes statistical ties, quantization cliffs, and cloud-GPU cost traps that the headline ranking alone hides. This benchmark audit expands the [AgentsPulse frontier research archive](/), connecting directly to our hosted model evaluations in [Best Open Weight Models (Dec 2026)](/tutorials/best-open-weight-models/) and [Qwen4 vs Gemma 4 vs Muse Glimmer 1.5](/tutorials/qwen4-gemma-4-glimmer-comparison/).

## Local AI Intelligence Index benchmarks by VRAM tier: 16 GB to 200+ GB {#local-ai-intelligence-index-vram-tiers}

On the December 25, 2026 **Local AI Intelligence Index** snapshot, **Muse-Glimmer-1.5-30B** sweeps every single-GPU tier from 16 GB through 48 GB VRAM (72.8 to 75.3), **NemoChonk-Nano-95B-A7B UD-Q4_K_XL** takes the 64–96 GB bracket at 76.0 (56.7 GB VRAM), and **DeepSeek-V4.1-Flash UD-Q2_K_XL** tops the entire leaderboard at 81.4 (201.3 GB VRAM), statistically tied with its own hosted FP8 API reference at 81.0 (plotted in the VRAM Pareto frontier chart above).

For developers choosing the **best local LLM for coding** around a fixed hardware budget, the jump from 16 GB to 48 GB VRAM buys only 2.5 index points (72.8 to 75.3), while stepping up from a 9.6 GB 1.7B model (`LFM3-1.7B Q8_0`, 5.7) to a 13.4 GB 30B quant (`Muse-Glimmer-1.5 GSQ-RCO IQ2_XS`, 71.4) yields a 65.7-point leap. Every VRAM figure in OpenEvals's dataset assumes one concurrent request at a full **262,144-token context window** (weights resident on GPU + KV cache + ~1.5 GB compute buffers), so shorter contexts need less memory than the minimums below.

| VRAM Tier (262K ctx) | Top Pareto Local Run | Index (95% CI) | DeepSWE / TB 2.1 | Min VRAM / Mac RAM | File Size | Engine &amp; Quant Org |
|---|---|---:|---:|---:|---:|---|
| **<= 12 GB** | `LFM3-1.7B Q8_0` (#81) | 5.7 (±3.6) | 0.0 / 11.4 | 9.6 / 9.9 GB | 1.85 GB | `llama.cpp` · LiquidAI |
| **<= 16 GB** | `Muse-Glimmer-1.5-30B GSQ-RCO IQ3_S` (#13) | **72.8** (±6.1) | 69.6 / 76.1 | 15.8 / 18.5 GB | 13.44 GB | `llama.cpp` · ISTA-DASLab |
| **<= 16 GB (tight)** | `Muse-Glimmer-1.5-30B GSQ-RCO IQ2_XS` (#17) | 71.4 (±6.3) | 68.1 / 74.7 | 13.4 / 16.1 GB | 10.99 GB | `llama.cpp` · ISTA-DASLab |
| **<= 24 GB** | `Muse-Glimmer-1.5-30B UD-Q5_K_M` (#9) | **74.2** (±6.0) | 69.9 / 78.4 | 23.2 / 24.3 GB | 19.19 GB | `llama.cpp` · Unsloth |
| **<= 24 GB (FP4)** | `Muse-Glimmer-1.5-30B NVFP4` (#14) | 72.3 (±5.8) | 68.8 / 75.9 | 20.0 / 21.4 GB | 16.36 GB | `llama.cpp` · Unsloth |
| **<= 48 GB** | `Muse-Glimmer-1.5-30B Q8_0` (#8) | **75.3** (±4.9) | 69.2 / 81.4 | 33.3 / 34.7 GB | 29.61 GB | `llama.cpp` · Unsloth |
| **<= 64–96 GB** | `NemoChonk-Nano-95B-A7B UD-Q4_K_XL` (#6) | **76.0** (±5.7) | 65.5 / **86.4** | 56.7 / 57.6 GB | 53.38 GB | `llama.cpp` · Unsloth |
| **<= 141 GB** | `DeepSeek-V4.1-Flash GSQ-RCO IQ2_XXS` (#4) | 77.4 (±5.8) | 74.1 / 80.7 | 140.5 / 251.8 GB | 249.41 GB | `llama.cpp` · ISTA-DASLab |
| **<= 141 GB (1-bit)** | `DeepSeek-V4.1-Flash UD-IQ1_S` (#5) | 76.2 (±5.5) | 73.0 / 79.5 | 124.2 / 235.4 GB | 232.98 GB | `llama.cpp` · Unsloth |
| **<= 256 GB** | `DeepSeek-V4.1-Flash UD-Q2_K_XL` (#1) | **81.4** (±4.5) | **79.5** / 83.3 | 201.3 / 337.2 GB | 334.79 GB | `llama.cpp` · Unsloth |
| **Hosted API ref** | `DeepSeek-V4.1-Flash FP8 (API)` (#2) | 81.0 (±4.2) | 75.4 / **86.7** | N/A (API) | N/A | HF Inference Providers |

Two practical patterns jump out for local builders. First, if you own a 16 GB or 24 GB GPU (or a 32–48 GB unified-memory Mac), [Muse Glimmer 1.5](/tutorials/muse-glimmer-1-5-benchmarks/) dominates the entire sub-48 GB spectrum: its 15.8 GB `GSQ-RCO IQ3_S` build (72.8) sits 7.6 points ahead of the best Qwen4 run on the board (`Qwen4 NVFP4` on vLLM at 65.2) and 13.6 points ahead of `Qwen4 UD-Q4_K_XL` (59.2, 31.6 GB VRAM). Second, **NemoChonk-Nano-95B-A7B** is the only mid-tier checkpoint that challenges DeepSeek on terminal engineering—its 56.7 GB `UD-Q4_K_XL` run scores **86.4** on Terminal-Bench 2.1, matching DeepSeek-V4.1-Flash FP8's **86.7**, while trailing on repository-level DeepSWE fixes (65.5 vs 75.4).

<p><strong>Hosted API fallback.</strong> On OpenEvals's own DeepSWE runs, hosted FP8 APIs beat rented cloud GPUs by 20x to 39x per task; when a workflow pairs local weights with frontier hosted APIs under one billing account, a shared gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=local-ai-intelligence-index" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> is an option.</p>
<p><small>Disclosure: this page contains an affiliate link. If you sign up through it, we may earn a commission at no extra cost to you.</small></p>

## Local LLM leaderboard Hugging Face methodology: Pi harness, 262K memory, and statistical ties {#huggingface-local-llm-leaderboard-methodology}

The **local LLM leaderboard Hugging Face** OpenEvals published calculates `Index = 0.5 × DeepSWE (113 tasks) + 0.5 × Terminal-Bench 2.1 (88 of 89 tasks)` using zero LLM judges, a fixed 262,144-token context window, and the **Pi 1.10.0** coding harness inside Hugging Face Jobs CPU sandboxes.

Modelled explicitly on Artificial Analysis's methodology, v0.1 preview tests the exact downloadable artifact through the inference engine a local user runs—`llama.cpp` (70 ranked rows, 4 concurrent slots), `vLLM` (9 rows, 16 slots on H200 or 4 on RTX PRO 6000), `TabbyAPI` / ExLlamaV3 (2 rows, 4 slots), plus 5 grey API reference rows routed through Hugging Face Inference Providers. Neither benchmark is normalized before averaging, so whichever suite has wider spread drives more of the composite gap. Model timeouts, context overflows, and output-cap hits count as `0`; infrastructure failures (dead sandboxes, rate limits, verifier timeouts) are rerun once, and any task still ungraded drops from the denominator provided at least 110 of 113 DeepSWE tasks and 85 of 88 Terminal-Bench 2.1 tasks are graded. One Terminal-Bench 2.1 task (`install-windows-3.11`) is excluded for every model because its period broke Hugging Face Jobs sandbox labels prior to December 19, 2026.

Standardizing on [Pi agent](/tutorials/deepseek-harness-vs-pi-agent/) turned out to matter as much as the weights themselves. Earlier Space runs used Harbor's `terminus-2` harness on DeepSWE, and 41 configurations in `results.json` have scores under both harnesses. Moving from `terminus-2` to `Pi` shifted DeepSWE pass rates by **−11.6 to +17.9 percentage points** across identical quants: `Inkling 2 Mini UD-Q8_K_XL` jumped +17.9 pp (25.7% to 43.6%) and `Qwen4 Abliterated UD-Q2_K_XL` gained +17.7 pp (39.8% to 57.5%), whereas `Qwen3.8-Flash-Next UD-IQ1_S` dropped −11.6 pp (60.2% to 48.6%) and `Qwen4 FP8 (API, default)` fell −6.7 pp (54.9% to 48.2%). Because the official DeepSWE board uses `mini-swe-agent`, OpenEvals warns that its scores are strictly self-comparable and should never be mixed with model-card numbers. OpenEvals also logged a transparent December 24 correction: three FP8 rows (`Qwen4 FP8 API`, `ThinkingCap FP8`, and `Swift FP8`) had been labelled `xhigh` when Pi had actually passed `high`; the labels were fixed with unchanged scores.

### Paired bootstrap ties: why ranks #3 through #20 overlap {#paired-bootstrap-ties}

Single-rank gaps on a 201-task composite carry ±4.2 to ±7.1 point 95% confidence intervals, so OpenEvals publishes `ties.json`—a 10,000-draw paired bootstrap over shared tasks comparing adjacent rows. That test kills most leaderboard nitpicking:

- **#1 vs #2 is a statistical tie**: `DeepSeek-V4.1-Flash UD-Q2_K_XL` (81.4, 3 attempts) edges `DeepSeek-V4.1-Flash FP8 (API)` (81.0) by `+0.36` points, with a 95% bootstrap interval of `[-3.06, +3.82]`.
- **#2 vs #3 is statistically significant**: `DeepSeek-V4.1-Flash FP8 (API)` (81.0) leads `UD-IQ2_XXS` (77.7) by `+3.39` points (`[+0.02, +6.85]`).
- **Every adjacent pair from #3 (77.7) through #20 (70.3) is statistically tied**: `Muse-Glimmer-1.5-30B UD-Q5_K_M` (#9, 74.2), `GSQ-RCO IQ3_S` (#13, 72.8), `NVFP4 llama.cpp` (#14, 72.3), `NVFP4 vLLM` (#15, 72.0), and `UD-Q4_K_XL` (#18, 71.2) all sit within overlapping noise of their neighbors.

Use the board to compare **VRAM brackets and model families** rather than single-rank differences. A 2-point gap inside the same family often reflects task variance across 1–3 attempts, whereas a 10-point separation across families—such as Muse-Glimmer-1.5 IQ3_S (72.8) over Qwen4 UD-Q4_K_XL (59.2)—reflects real capability difference.

### Why llama.cpp file size exceeds minimum VRAM {#llama-cpp-file-size-vs-vram}

Several top entries look paradoxical at first glance: `DeepSeek-V4.1-Flash UD-Q2_K_XL` has a **334.79 GB** GGUF file yet lists **201.3 GB** minimum VRAM (and **337.2 GB** Mac unified memory), while `Qwen4 GSQ-RCO Q3_K_XL` weighs **59.73 GB** on disk yet needs only **24.9 GB** VRAM. OpenEvals's memory formula excludes input/embedding tables that `llama.cpp` holds in host system RAM (such as [Qwen4-35B-A3B's 20.5B Engram table](/tutorials/qwen-4-35b-a3b-benchmarks/)). On a discrete GPU workstation you therefore need **both** the listed VRAM and enough host RAM (or fast NVMe swap) for the remaining file size; on Apple Silicon, GPU and CPU share unified memory, so the Mac requirement tracks the full file size plus KV cache and macOS's default ~75% GPU memory allocation ceiling.

## Local LLM benchmark comparison across quantization formats: GGUF, NVFP4, EXL3, and 2-bit cliffs {#local-llm-quantization-comparison}

Across the 86 runs in this **local LLM benchmark comparison**, quantization algorithm and post-training recipe matter far more than nominal bit-width: two 2-bit quants of `Muse-Glimmer-1.5-30B` differ by **66.2 points** (71.4 vs 5.2), `DeepSeek-V4.1-Flash` holds **76.2** even at 1-bit (`UD-IQ1_S`), and `Qwen4-35B-A3B` stays essentially flat from Q8_0 down to 2-bit before falling off a cliff at 1-bit.

The table below isolates how each major base model degrades from full-precision/8-bit down through 4-bit, 3-bit, 2-bit, and 1-bit local formats on the exact same Pi 1.10.0 harness:

| Base Model | High Precision / Ref | 4-Bit / FP4 Mid-Tier | 2-Bit to 3-Bit Quant | Extreme / Broken Floor | Observed Cliff |
|---|---|---|---|---|---|
| **DeepSeek-V4.1-Flash** (7 runs) | FP8 API: **81.0** | `UD-Q2_K_XL` (201.3 GB): **81.4** | `UD-IQ2_XXS` (167.0 GB): **77.7**; `GSQ-RCO IQ2_XXS` (140.5 GB): **77.4** | `UD-IQ1_S` (124.2 GB): **76.2**; `GSQ-RCO IQ1_S`: **66.7** | Holds >76 even at 1-bit Unsloth Dynamic (`UD-IQ1_S`); `GSQ-RCO IQ1_S` drops 9.5 pts lower |
| **Muse-Glimmer-1.5-30B** (20 runs) | `Q8_0` (33.3 GB): **75.3** | `UD-Q5_K_M` (23.2 GB): **74.2**; `NVFP4 llama.cpp` (20.0 GB): **72.3**; `NVFP4 vLLM`: **72.0**; `UD-Q4_K_XL` (20.0 GB): **71.2** | `GSQ-RCO IQ3_S` (15.8 GB): **72.8**; `GSQ-RCO IQ2_XS` (13.4 GB): **71.4**; `Magnitude QAD IQ2_XXS` (13.0 GB): **62.5** | `Uncensored IQ2_XXS` (AtomicChat, 12.6 GB): **5.2** (DeepSWE **0.0%**) | **66.2-point cliff** between ISTA-DASLab 2-bit (`71.4`) and broken uncensored 2-bit (`5.2`) |
| **NemoChonk-Nano-95B-A7B** (3 runs) | `UD-Q8_K_XL` (60.6 GB): **74.2** | `UD-Q4_K_XL` (56.7 GB): **76.0**; `MXFP4 vLLM high`: **75.3** | None evaluated yet | None evaluated yet | Q4_K_XL and MXFP4 both match Q8_0 within 95% bootstrap noise |
| **Qwen4-35B-A3B** (36 runs) | `NVFP4 vLLM` (NVIDIA): **65.2**; `Q8_0` (44.9 GB): **61.2**; `FP8 API high`: **61.0** | `QUASAR Q4_K_XL` (30.4 GB): **60.2**; `EXL3 4.04 bpw` (25.5 GB): **60.0**; `UD-Q4_K_XL` (31.6 GB): **59.2** | `GSQ-RCO Q3_K_XL` (24.9 GB): **60.4**; `EXL3 2.61 bpw` (19.5 GB): **58.5**; `UD-Q2_K_XL` (23.1 GB): **58.5** | `UD-IQ1_S` (16.7 GB): **39.3**; `QUASAR IQ1_S` (16.6 GB): **32.9** | Flat from 8-bit through 2.6-bit EXL3 / UD-Q2_K_XL; **−19.2 to −25.6 pt cliff** at 1-bit |
| **Small / Ternary Models** | `Inkling 2 Mini FP4 API`: **44.6** | `Inkling 2 Mini UD-Q4_K_XL` (23.0 GB): **45.6**; `Flint v1.1 UD-Q4_K_XL` (33.9 GB): **36.1** | `Inkling 2 Mini UD-Q2_K_XL`: **37.4**; `Flint v1.1 UD-Q2_K_XL`: **29.6** | `Loyal Puli 1.5 30B Ternary`: **17.2** (DS 3.7%); `LFM3-1.7B Q8_0`: **5.7** (DS 0.0%) | Sub-2B dense and 30B native ternary checkpoints cannot finish repository-level coding tasks |

Three engineering takeaways separate real-world local setups from naive "pick any Q4 or Q2" advice:

1. **Calibration beats raw bit-width below 4 bits.** On `Muse-Glimmer-1.5-30B`, ISTA-DASLab's `GSQ-RCO` 2-bit and 3-bit builds (`IQ2_XS` at 71.4, `IQ3_S` at 72.8) preserve nearly all of `Q8_0`'s 75.3 score while cutting VRAM in half. By contrast, AtomicChat's `Uncensored IQ2_XXS` (12.6 GB VRAM, 7.96 GB file) passes **0 of 113** DeepSWE tasks and collapses to 5.2 overall, even though it generates 116,769 output tokens per task over 71.8 minutes.
2. **Engine parity holds across llama.cpp, vLLM, and TabbyAPI when weights are clean.** `Muse-Glimmer-1.5-30B NVFP4` scores **72.3** on `llama.cpp` and **72.0** on `vLLM` (tied in bootstrap). On Qwen4, Mia-AiLab's `EXL3` quants on TabbyAPI (`4.04 bpw` at 60.0 in 25.5 GB VRAM; `2.61 bpw` at 58.5 in 19.5 GB VRAM) match Unsloth's `UD-Q4_K_XL` (59.2, 31.6 GB) and `UD-Q2_K_XL` (58.5, 23.1 GB) while saving 3.6–6.1 GB of VRAM at 262K context.
3. **Fine-tunes rarely rescue a weaker base model, and ternary/1.7B models remain below the agentic floor.** Across 36 Qwen4 runs—including `ThinkingCap` (best 63.5 on NVFP4 xhigh), `QUASAR-QAT` (best 62.8 on Q8_0), `Swift` (59.5), `pi-adapted` (56.6), and `Unbound` (51.0)—none reaches `Muse-Glimmer-1.5-30B`'s 15.8 GB quant (72.8). Similarly, `Loyal Puli 1.5 30B Ternary` (17.2) and all five `LFM3-1.7B` runs (2.4 to 5.7, 0.0% on DeepSWE) show that ultra-small or pure ternary weights still break down on multi-file software fixes.

## Local LLM cost per task vs hosted API: H200 and RTX PRO 6000 economics {#local-llm-cost-per-task-vs-api}

On OpenEvals's DeepSWE runs, calling a hosted FP8 API costs **20× to 39× less per task** and runs **3× faster** than renting cloud GPUs to self-host the same model: `DeepSeek-V4.1-Flash FP8 (API)` averages **$0.061 and 10.3 minutes per task**, whereas self-hosting `DeepSeek-V4.1-Flash UD-Q2_K_XL` on two rented H200s costs **$2.403 and 37.4 minutes per task**.

<figure>
<img src="/images/local-ai-intelligence-index/api-vs-self-hosted-cost.png" alt="Horizontal bar chart comparing mean DeepSWE cost per task in USD and wall-clock minutes across hosted FP8 APIs and self-hosted local quants on rented RTX PRO 6000 and H200 GPUs" width="1600" height="840" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Mean DeepSWE cost per task (USD) and agent wall-clock minutes across hosted FP8 API references and self-served local quants billed at $5.00/H200-hr and $2.75/RTX PRO 6000-hr (excluding shared CPU sandboxes). Chart: AgentsPulse, based on OpenEvals Local LLM Leaderboard (results.json, Pi harness, Dec 25, 2026).</em></figcaption>
</figure>

OpenEvals bills self-served jobs at **$5.00 per H200-hour** (141 GB) and **$2.75 per RTX PRO 6000-hour** (96 GB), capturing total job GPU time including reruns and tail idle time—benchmarks aligned with broader [late-2026 cloud GPU hourly rates](/tutorials/cloud-gpu-prices/)—while API rows bill recorded tokens at Hugging Face Inference Providers list rates. Across the 134 DeepSWE records in `results.json`, total logged DeepSWE compute alone reaches **5,295.7 GPU hours** (out of the ~12,000 total GPU hours Rogge cited across all Space suites and retries under Hugging Face Jobs's 50 H200 / 15 RTX PRO 6000 cap).

That pricing gap exposes two common budgeting mistakes for local AI teams:

- **Never rent dedicated cloud GPUs solely to run a low-concurrency local quant.** `Qwen4 FP8 (API, high)` finishes DeepSWE tasks in 12.3 minutes for **$0.058/task**, while self-hosting `Qwen4 UD-Q4_K_XL` on a rented H200 takes 38.2 minutes and **$1.160/task** (20× more). Even on the cheaper RTX PRO 6000, `Muse-Glimmer-1.5 GSQ-RCO IQ3_S` costs **$0.382/task** (23.6 min) and `UD-Q5_K_M` costs **$0.443/task** (32.7 min)—reasonable only when running on **owned local hardware** (where marginal cost is electricity) or under hard offline/privacy rules.
- **Verbose reasoning models blow up local wall-clock cost even at small parameter counts.** `Inkling 2 Mini UD-Q4_K_XL` (23.0 GB VRAM; see our [Inkling 2 Mini local setup guide](/tutorials/inkling-2-mini-ollama/)) generates **151,843 output tokens per task** (66.6% reasoning share), stretching mean DeepSWE wall-clock time to **99.5 minutes** and cost to **$2.497/task** on H200—more expensive and 2.7× slower than 334 GB `DeepSeek-V4.1-Flash UD-Q2_K_XL` (57,463 output tokens, 37.4 minutes, $2.403/task) while scoring 35.8 index points lower (45.6 vs 81.4). Similarly, `Muse-Glimmer-1.5` averages only **46K–51K output tokens/task** (54% reasoning), less than half of Qwen4's **104K–136K output tokens/task** (70%–76% reasoning).
- **Datacenter speeds do not translate to consumer cards.** Every self-hosted run ran on H200 (4.8 TB/s HBM3e) or RTX PRO 6000 (96 GB GDDR7) at 4 concurrent slots; the same 23.2 GB or 15.8 GB quant running on a consumer desktop GPU or Apple Silicon laptop will hit lower tokens-per-second and longer wall-clock minutes, though scores remain hardware-independent.

## Terminal-Bench 4.1 local LLM performance: why v0.1 scores halve on harder tasks {#terminal-bench-4-1-local-llm-performance}

When the same models and Pi 1.10.0 harness move from v0.1's Terminal-Bench 2.1 (88 tasks) to OpenEvals's separate **Terminal-Bench 4.1** evaluation (50-task runnable subset, 2 attempts), pass rates drop by **43.7 to 54.7 percentage points** across every tier—cutting `DeepSeek-V4.1-Flash FP8` from 86.7 to **43.0**, `Muse-Glimmer-1.5-30B Q8_0` from 81.4 to **29.0**, and `Qwen4 UD-Q4_K_XL` from 62.5 to **10.0**.

<figure>
<img src="/images/local-ai-intelligence-index/quant-cliffs-and-tb41.png" alt="Horizontal dumbbell chart showing the 43.7 to 54.7 percentage-point score drop from Terminal-Bench 2.1 to Terminal-Bench 4.1 across seven local and API models" width="1600" height="896" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Score drop from Terminal-Bench 2.1 (88 tasks, hollow circles) to Terminal-Bench 4.1 (50-task runnable subset, solid blue circles) under the same Pi 1.10.0 harness and 262K context window. Chart: AgentsPulse, based on OpenEvals Local LLM Leaderboard (index.json &amp; tb41.json, Dec 25, 2026).</em></figcaption>
</figure>

OpenEvals intentionally kept Terminal-Bench 4.1 out of v0.1 preview (and excluded 16 of its 66 v4.1.0 tasks that cannot run in single-container CPU Hugging Face Jobs sandboxes: 11 multi-container `docker-compose` tasks, 2 resource-exceeded tasks, and 3 GPU-required tasks) precisely because most local checkpoints barely clear single digits on it. Yet `tb41.json` already reveals three critical patterns that v0.1's saturated 70–86 range conceals:

1. **The 30B local tier still trails frontier MoE models by a wide margin on hard engineering.** On v0.1, `Muse-Glimmer-1.5-30B Q8_0` (75.3) sits only 6.1 points behind `DeepSeek-V4.1-Flash UD-Q2_K_XL` (81.4). On Terminal-Bench 4.1, that gap widens to **10.0 points** (29.0 vs 39.0), and `DeepSeek-V4.1-Flash FP8` with a 1M-token context and 250K output cap climbs further to **46.0** (see our full [DeepSeek V4.1 Flash 1214 benchmark audit](/tutorials/deepseek-v4-1-flash-1214-benchmarks/)).
2. **Uncensored fine-tunes pay a steep hidden tax on difficult multi-step tasks.** On v0.1, `Muse-Glimmer-1.5-30B Uncensored Q8_0` (70.6) trails base `Q8_0` (75.3) by 4.7 points. On Terminal-Bench 4.1, `Uncensored Q8_0` drops **11.0 full points** below base `Q8_0` (**18.0 vs 29.0**), confirming that refusal-removal fine-tuning degrades long-horizon debugging precision much more sharply than easier benchmarks suggest.
3. **NemoChonk-Nano-95B-A7B MXFP4 scales strongly with high reasoning effort.** Under vLLM at `max` reasoning effort, `NemoChonk-Nano-95B-A7B MXFP4` hits **40.8** on TB 4.1 (1 attempt, 49/50 graded), outscoring local `DeepSeek-V4.1-Flash UD-Q2_K_XL` (39.0) while needing far less memory—though its `llama.cpp` `UD-Q4_K_XL` build drops to **21.4**, highlighting how strongly serving precision and chat templates affect 95B MoE agents.

OpenEvals's trial traces remain private on the Hugging Face Hub (`OpenEvals/deep-swe-harbor-traces` and `OpenEvals/terminal-bench-harbor-traces`) to avoid test-set contamination and respect gated benchmark licenses, and because the preview launched three days before this audit, independent consumer-hardware reproductions on `r/LocalLLaMA` are not yet published. Even with those caveats, the hardware selection rule from the 86 official runs is clear: pick **Muse-Glimmer-1.5-30B** (`GSQ-RCO IQ3_S` for 16 GB, `UD-Q5_K_M` or `NVFP4` for 24 GB, `Q8_0` for 48 GB) for single-GPU coding rigs, step up to **NemoChonk-Nano-95B-A7B** for 64–96 GB workstations, reserve **DeepSeek-V4.1-Flash UD-Q2_K_XL** for 200+ GB multi-GPU hosts—and use hosted FP8 APIs whenever you would otherwise pay hourly cloud GPU rates.

## References {#references}

1. Hugging Face OpenEvals — [Local LLM Leaderboard (Live Space)](https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard) (v0.1 preview, audited December 25, 2026).
2. Hugging Face OpenEvals — [Local AI Intelligence Index Methodology](https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard/raw/main/methodology.html) (v0.1 preview, updated December 24, 2026).
3. Hugging Face OpenEvals — [Published Benchmark Datasets (`index.json`, `results.json`, `tb21.json`, `tb41.json`, `ties.json`)](https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard/tree/main) (snapshot `2026-12-25 18:58 UTC`, 86 official Pi runs).
4. Niels Rogge / OpenEvals — [`harbor-hf-jobs` Evaluation Runner & Benchmark Profiles](https://github.com/NielsRogge/harbor-hf-jobs) (Harbor on Hugging Face Jobs, Pi 1.10.0 harness, paired bootstrap scripts).
5. Hugging Face — [OpenEvals Organization Page](https://huggingface.co/OpenEvals) (Hugging Face Evaluation Team hub, datasets, and container specs).

