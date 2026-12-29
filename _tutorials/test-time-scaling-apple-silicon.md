---
layout: article-sky
article_variant: research-review
lang: en
title: "Test-Time Scaling on Apple Silicon: Local LLM Benchmarks & Hardware Probe"
seo_title: "Test-Time Scaling on Apple Silicon: Local LLM Benchmarks"
description: "Test-time scaling benchmarks on Apple Silicon: why Kinetics plans overrun by 44%–49%, why 4B thinking beats voting, and a 2-minute MLX speed probe."
keywords: "test time scaling, apple silicon llm inference, apple silicon llm inference benchmark, test time scaling llm, test time scaling law"
tags: [test-time-scaling, apple-silicon, mlx, local-llm, benchmarks, qwen3]
categories: [frontier-research]
permalink: /tutorials/test-time-scaling-apple-silicon/
thumbnail: "/images/test-time-scaling-apple-silicon/cover.png"
og_image: "/images/test-time-scaling-apple-silicon/cover.png"
date: 2026-12-29
last_modified_at: 2026-12-29
author_name: "AgentsPulse Editorial Team"
cover_alt: "Bar chart comparing pre-registered per-problem wall-clock time on an unseen 8 GB Apple M2 across 20 held-out MATH-500 problems: the hardware-aware probe plan averages 41 s under a 60 s limit and 89 s under a 120 s limit, while the Kinetics-style server plan overruns both limits at 89 s (+48.5%) and 173 s (+43.9%)"
cover_width: 1600
cover_height: 740
zoomable_images: true
review_eyebrow: "Local inference benchmark"
research_scope: "Sneha Deshmukh (Datta Meghe College of Engineering), 'Probe, Predict, Plan: Hardware-Aware Test-Time Scaling on Personal Devices' (arXiv:2612.40754v1, Dec 24, 2026) and MIT-licensed reproducibility repository SnehaDeshmukh28/probe-predict-plan (raw logs, SHA-256 pre-registration files, MLX 0.32.3 / mlx-lm 0.32.0 device kit across five Apple Silicon Macs); cross-checked against Kinetics (Sadhukhan et al., arXiv:2506.05333) and BaseRT (Waschkowski et al., arXiv:2607.19438)."
scope_note: "All measurements cover Apple Silicon Macs running MLX 0.32.3 with models up to 14B parameters on math and science benchmarks (MATH-500, AIME 2024/2025, GPQA-Diamond). Full MATH-500 and GPQA runs cover 4-bit Qwen3-1.7B and Qwen3-4B; 0.6B, 14B, and 3/6/8-bit variants ran on a 30-problem hard MATH subset. End-to-end validation covers 20 held-out problems on an unseen 8 GB M2 and four configurations on an unseen M4 Pro; no independent third-party replication has been published yet."
dek: "Server-era test-time scaling laws ignore model weight reads because datacenter batches amortize them across many users. On a single-user Apple Silicon laptop running MLX, reading weights takes 53%–77% of every decoding step—making eight parallel samples cost 2.74–6.06x instead of 8x, yet single-sample Qwen3-4B still beats Qwen3-1.7B majority voting at equal wall-clock time."
key_takeaways:
  - "On an unseen 8 GB Apple M2 running 20 held-out MATH-500 Level-5 problems, Kinetics-style server plans overran 60 s and 120 s limits by 48.5% and 43.9%, whereas a two-minute hardware probe stayed under every limit on average (40.7 s, 89.1 s, and 172.7 s)."
  - "Single-user weight reads account for 53%–77% of each 4K-context decoding step on an M5 Pro (1.5B–14B models), dropping the wall-clock cost of eight parallel MLX samples to 2.74–6.06x one sample instead of 8x."
  - "Cheap parallel sampling still loses to model size and thinking length for Qwen3: at ~38 s per MATH-500 problem, one Qwen3-4B sample at a 4K budget scores 85.9% versus 77.2% for 4-sample Qwen3-1.7B majority voting."
  - "Scaling per-sample decode cost by dense FP16 TFLOPS produced a 50.7% error on an M4 Pro because M5 Pro GPU matrix hardware inflates dense throughput (30.34 vs 7.53 TFLOPS) without proportionally accelerating small-batch decode; switching to a 4-bit matvec delta (q8 - q1) cut unseen-Mac error to 7.5%–18.8%."
  - "On 8 GB Macs, a 55% RAM ceiling excludes 8B models and most 4-sample voting outright, and the probe's conservative single-sample estimates leave 7–13 accuracy points on the table to keep deadline overruns at 0%–5%."
article_toc:
  - id: "test-time-scaling-law-laptops"
    label: "Laptop vs Kinetics Law"
  - id: "test-time-scaling-llm-benchmarks"
    label: "Voting vs Larger Models"
  - id: "apple-silicon-inference-cost-model"
    label: "Cost Model & 2-Min Probe"
  - id: "apple-silicon-probe-benchmark"
    label: "Unseen Mac Benchmarks"
  - id: "run-mlx-probe-local-config"
    label: "Run Probe & Pick Config"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/local-ai-intelligence-index/"
    title: "Local AI Intelligence Index"
    description: "VRAM sizing, 4-bit vs sub-4-bit quantization cliffs, and local open-weight model trade-offs."
  - url: "/tutorials/qwen3-0-6b-cpu-benchmark/"
    title: "Qwen3-0.6B CPU Benchmark"
    description: "Memory bandwidth and cache behavior during single-user local Qwen3 decoding."
---
On an unseen 8 GB Apple M2 laptop running 20 held-out MATH-500 Level-5 problems, a server-style **test-time scaling** planner overran 60-second and 120-second per-problem budgets by 48.5% and 43.9%. Under the same pre-registered rules, a planner calibrated with a two-minute local hardware probe stayed below every deadline on average (40.7 s, 89.1 s, and 172.7 s) while matching target accuracy.

Those numbers come from *Probe, Predict, Plan: Hardware-Aware Test-Time Scaling on Personal Devices* ([arXiv:2612.40754](https://arxiv.org/abs/2612.40754)), released on December 24, 2026 by Sneha Deshmukh (Datta Meghe College of Engineering) alongside MIT-licensed MLX code and raw logs in [SnehaDeshmukh28/probe-predict-plan](https://github.com/SnehaDeshmukh28/probe-predict-plan). The study tests five Apple Silicon Macs (M1 through M5 Pro) across 11 configurations of Qwen3 and DeepSeek-R1-Distill (0.6B–14B parameters) to answer a gap left open by datacenter scaling laws: when one user pays the full memory-bandwidth bill for reading model weights on every token, how should extra inference time be split among a larger model, a longer thinking chain, and parallel samples?

## Test-time scaling law on laptops vs Kinetics server serving {#test-time-scaling-law-laptops}

On a single-user laptop, reading model weights from unified memory accounts for 53%–77% of a one-sample decoding step at 4K context for 1.5B–14B models (28% for 0.6B), so batching eight parallel reasoning samples costs 2.74–6.06× a single sample instead of the 8× predicted by server cost models.

In June 2025, [Kinetics](https://arxiv.org/abs/2506.05333) (Sadhukhan et al.) revised compute-only FLOP scaling laws by showing that KV-cache attention reads dominate long generations in large-batch serving, leading to a 14B critical model size and a recommendation for sparse attention (a bottleneck we also examine in our [MFlashKV SSD KV cache analysis](/tutorials/mflashkv-ssd-kv-cache/)). Because datacenter servers amortize each weight read across dozens of concurrent requests, Kinetics drops parameter-read cost from its per-request equation—while explicitly warning that local deployments where weight access dominates might favor smaller models.

Deshmukh's measurements across five Apple Silicon machines running MLX 0.32.3 and `mlx-lm` 0.32.0 show both what changes locally and what survives:

- **The wall-clock economics flip for parallel batches:** On the reference 48 GB Apple M5 Pro (hard-100 Level-5 MATH problems, 8K thinking budget), `k = 2` parallel samples cost **1.29–1.73×** one sample, `k = 4` cost **1.80–3.18×**, and `k = 8` cost **2.74–6.06×**. Across full MATH-500 and GPQA-Diamond, four Qwen3 samples cost **1.68–2.45×** one sample. Across speed tests on all five Macs, eight samples cost **2.5–6.6×**. Larger models save a bigger fraction per extra branch because the shared weight read is a larger piece of each step.
- **The equal-time model frontier shifts down from 14B to 4B–8B:** Under measured laptop wall-clock time on hard-100, 4B and 8B models running 4K–8K thinking chains sit on the Pareto frontier, while 14B models never reach it.
- **Server planners miss local deadlines heavily:** Even after rescaling Kinetics-style cost by its median ratio to measured time on the reference M5 Pro, random half-split simulations (200 splits on hard-100 with majority voting) saw Kinetics-style selections overrun 15–60 s limits in **100%** of splits and 90–120 s limits in **68%–70%**, compared with **0%–2%** for the laptop-aware planner.

<img src="/images/test-time-scaling-apple-silicon/parallel-sampling-cost.png" alt="Line chart of wall-clock time multiplier versus parallel tries k = 1, 2, 4, 8 on an Apple M5 Pro for Qwen3-0.6B through Qwen3-14B at an 8K budget compared against the dashed Kinetics-style linear k-times baseline, showing larger models scaling far below linear cost" width="1600" height="1401" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Measured wall-clock cost of k parallel samples relative to a single sample on the reference Apple M5 Pro (hard-100 MATH, 8K budget) versus Kinetics-style linear k× accounting. Source: Deshmukh (arXiv:2612.40754), Fig. 2.*

## Test-time scaling LLM benchmarks: voting vs larger models on Mac {#test-time-scaling-llm-benchmarks}

Even with cheap parallel batching on Apple Silicon, majority voting loses to a larger model or a longer thinking chain at equal wall-clock time for Qwen3: on MATH-500 at ~38 s per question, a single Qwen3-4B sample (4K budget) scores **85.9%**, beating 4-sample Qwen3-1.7B majority voting at **77.2%**.

### Qwen3-4B single-sample vs Qwen3-1.7B majority voting on MATH-500 and GPQA {#qwen3-voting-vs-thinking}

Full benchmark runs on MATH-500 (`n = 500`) and GPQA-Diamond (`n = 198`, 25% chance baseline) show that majority voting adds only **1.4–3.1 percentage points** on MATH-500 and **0.1–2.1 points** on GPQA for 4-bit Qwen3-1.7B and Qwen3-4B (temperature 0.6, top-p 0.95, top-k 20; shorter budgets created by truncating thinking at 2,048 or 4,096 tokens and forcing an answer).

| Model (4-bit MLX) | Budget | 1 Sample (95% CI) | maj@4 | cov@4 (Perfect Verifier) | Time (1 Sample) | Time (4 Samples) |
|---|---|---:|---:|---:|---:|---:|
| **MATH-500 (`n = 500`)** | | | | | | |
| Qwen3-1.7B | 2K | 65.0% [61.3, 68.6] | 67.1% | 73.6% | 10 s | 19 s |
| Qwen3-1.7B | 4K | 74.5% [71.1, 77.8] | 77.2% | 82.6% | 18 s | 38 s |
| Qwen3-1.7B | 8K | 80.1% [76.9, 83.3] | 82.7% | 87.8% | 29 s | 70 s |
| Qwen3-4B | 2K | 76.5% [73.1, 79.6] | 79.6% | 84.6% | 22 s | 37 s |
| Qwen3-4B | 4K | 85.9% [83.1, 88.4] | 87.7% | 92.6% | 38 s | 70 s |
| Qwen3-4B | 8K | 92.7% [90.8, 94.7] | 94.1% | 95.4% | 56 s | 112 s |
| **GPQA-Diamond (`n = 198`)** | | | | | | |
| Qwen3-1.7B | 2K | 28.8% [23.2, 34.7] | 28.9% | 38.4% | 10 s | 20 s |
| Qwen3-1.7B | 4K | 29.0% [23.6, 35.0] | 29.5% | 39.9% | 22 s | 48 s |
| Qwen3-1.7B | 8K | 32.7% [27.6, 38.3] | 34.8% | 49.0% | 49 s | 120 s |
| Qwen3-4B | 2K | 35.9% [29.5, 42.2] | 37.1% | 40.9% | 23 s | 39 s |
| Qwen3-4B | 4K | 41.4% [35.1, 47.5] | 43.2% | 49.0% | 48 s | 89 s |
| Qwen3-4B | 8K | 45.8% [39.9, 52.0] | 46.5% | 59.6% | 91 s | 192 s |

*Decoding times on the reference Apple M5 Pro computed from measured output lengths via the calibrated three-term cost model. Source: Deshmukh (arXiv:2612.40754), Table 1.*

Compare rows at matching latency on the reference M5 Pro:

- **~38 s on MATH-500:** Qwen3-4B single-sample at 4K hits **85.9%**, ahead of Qwen3-1.7B `maj@4` at 4K (**77.2%**) by 8.7 points.
- **~56–70 s on MATH-500:** Qwen3-4B single-sample at 8K reaches **92.7%** in **56 s**, beating Qwen3-1.7B `maj@4` at 8K (**82.7%**) while finishing 14 s faster.
- **~48 s on GPQA-Diamond:** Qwen3-4B single-sample at 4K reaches **41.4%**, versus **29.5%** for Qwen3-1.7B `maj@4` at 4K.

<img src="/images/test-time-scaling-apple-silicon/equal-time-accuracy.png" alt="Two-panel scatter and line plot comparing accuracy versus log laptop seconds per question on MATH-500 (n=500) and GPQA-Diamond (n=198) for Qwen3-1.7B and Qwen3-4B across 1, 2, and 4 voted samples plus faded best-of-4 coverage markers, showing 4B single-sample and longer thinking budgets outperforming voting at equal time" width="1600" height="869" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Accuracy against decoding seconds per question on the reference M5 Pro across MATH-500 and GPQA-Diamond. Solid markers show 1 sample, open markers show 2- and 4-sample majority vote, and faded points show best-of-4 coverage (perfect verifier). Source: Deshmukh (arXiv:2612.40754), Fig. 3.*

Two scenarios break that single-sample rule and make parallel samples worthwhile:

1. **Verifiable outputs (unit tests, compilers, proof checkers):** On GPQA-Diamond at 8K, Qwen3-4B moves from **45.8%** (1 sample) to **46.5%** (`maj@4`), then jumps to **59.6%** under `cov@4` (at least one of four samples correct). Real verifiers add latency and false positives, so `cov@4` is an upper bound, but the 13.1-point gap over majority voting identifies cheap on-device verification as the main way to convert cheap local batches into accuracy.
2. **Model-specific variance:** On hard-100 MATH, **DeepSeek-R1-Distill-1.5B** gains **6–10 percentage points** from `maj@8` (rising from 61% to 71% at 8K), making 4-sample voting with it the top choice at tight 20 s and 45 s limits. Because different model families exhibit different error correlation across samples—similar to how [speculative decoding draft calibration](/tutorials/speculative-decoding-draft-model/) depends on model confidence distributions—voting payoff has to be checked per model family.

### Equal-time model size frontier, 4-bit quantization, and energy per answer {#model-size-quantization-energy}

On hard-100 Level-5 MATH problems, 4-bit weights at 4B–8B parameters anchor the laptop equal-time frontier; stepping up to 14B doubles latency without improving accuracy on the tested subset, and stepping down to 3-bit collapses accuracy by 40 points.

Because 0.6B, 14B, and the 3/6/8-bit Qwen3-4B runs covered 30 of the 100 hard problems (giving wider confidence intervals), Deshmukh compares them on that identical 30-problem slice at an 8K budget with one sample:

- **14B never reaches the equal-time frontier:** Qwen3-4B scored **82.5%**, Qwen3-8B **78.3%**, and Qwen3-14B **82.1%**, while 14B took more than twice as long per problem. DeepSeek-R1-Distill-14B similarly finished at 77% single-sample (83% `maj@8`, 93% `cov@8`).
- **4-bit is the quantization sweet spot:** On the 30-problem slice at 8K, 4-bit Qwen3-4B reached **82.5%**, 6-bit **79%**, and 8-bit **81%**, while 3-bit dropped sharply to **42.5%** (42% overall in Table 5). That sharp sub-4-bit cliff mirrors broader local-model findings tracked in our [Local AI Intelligence Index](/tutorials/local-ai-intelligence-index/) and complements [single-user Qwen3-0.6B CPU decode tests](/tutorials/qwen3-0-6b-cpu-benchmark/).
- **Single-sample wins on battery energy too:** During AIME generation on the M5 Pro, chip power averaged **18.5–21.7 W**. Energy per correct answer was **3.5 kJ** for single-sample Qwen3-4B at 4K, compared with **6.6 kJ** for 4-sample majority voting—nearly twice the energy per solved problem.

## Apple Silicon LLM inference cost model and two-minute hardware probe {#apple-silicon-inference-cost-model}

To predict decoding speed across Macs whose memory bandwidth varies by more than 5× (53.8 GB/s on an M1 to 289.1 GB/s on an M5 Pro), Deshmukh fits a three-term per-step equation and transfers it to any unseen Mac using a two-minute MLX probe built around bandwidth and a 4-bit matrix-vector increment.

For `b` parallel samples decoded together at context length `L` tokens, one decoding step takes:

```text
t(b, L) = a + c * b + kappa * b * (L / 1000)
```

- **`a` (shared weight read):** Constant per step regardless of batch size `b`. For 4-bit Qwen3-4B on the reference M5 Pro, `a = 7.4 ms`. Dropping `a` yields the Kinetics-style server approximation.
- **`c` (per-sample compute work):** Scales linearly with batch size `b`. For Qwen3-4B on the M5 Pro, `c = 1.4 ms`.
- **`kappa` (per-sample KV-cache read per 1K tokens):** Scales with `b * L`. For Qwen3-4B on the M5 Pro, `kappa = 0.66 ms`—yielding ~11 ms/step for 1 sample at 4K context and ~24 ms/step for 4 samples.

Fitted by least squares on 64-token timing runs (1K–16K context, 1–16 samples), the equation achieves **4.0%–9.0%** step-fit error on the reference M5 Pro. Adding one fixed per-model scheduling factor (`1.00–1.38`) brings per-problem decoding error down to **0.8%–3.8%** on the fitting runs and **3.3%–4.9%** across 1,396 problems generated weeks later—including GPQA-Diamond, which was never used during fitting. Because repeating 27 timing configurations days later on the same M5 Pro varied by **3.8%** on average (median 2.9%), the model sits close to the laptop's intrinsic run-to-run noise.

### Why dense FP16 TFLOPS failed on M4 Pro and how Probe v2 fixed it {#why-dense-tflops-failed}

Transferring `(a, c, kappa)` to a new Mac without running an hour-long benchmark suite requires scaling each term from a short hardware probe (`kit/mac_speed_test/device_timing.py`). The probe measures three quantities in roughly two minutes:

1. **Memory bandwidth `B`:** Median of 15 FP16 sum reductions (`mx.eval(x.sum())`) over up to 2 GB (capped at 8% of RAM on 8 GB Macs).
2. **Dense FP16 matmul throughput `F`:** Median of 10 `4096 × 4096` FP16 matrix multiplications.
3. **4-bit quantized matrix-vector time `q1` and `q8`:** Median of 30 `mx.quantized_matmul` calls (`4096 × 16384`, `transpose=True`, `group_size=64`, `bits=4`) at batch sizes `b = 1` and `b = 8`.

| Mac | RAM | Measured Bandwidth `B` | Dense FP16 `F` | 4-Bit Per-Sample Ratio `(q8-q1)` | Speed-Test Points |
|---|---:|---:|---:|---:|---:|
| M5 Pro, 20-core GPU (reference) | 48 GB | 289.1 GB/s | 30.34 TFLOPS | 1.00× | — |
| M5 Pro, 16-core GPU | 24 GB | 276.2 GB/s | 24.69 TFLOPS | 1.33× | 34 |
| M4 Pro, 20-core GPU | 24 GB | 254.7 GB/s | 7.53 TFLOPS | 1.64× | 34 |
| M2, 10-core GPU | 8 GB | 89.1 GB/s | 3.36 TFLOPS | 7.10× | 16 |
| M1, 7-core GPU | 8 GB | 53.8 GB/s | 2.11 TFLOPS | 9.52× | 16 |

*Probe measurements across all five Apple Silicon Macs running MLX 0.32.3. Source: Deshmukh (arXiv:2612.40754), Table 3.*

**Probe v1** scaled `a` and `kappa` by bandwidth ratio `B_ref / B` and scaled `c` by dense throughput ratio `F_ref / F`. Locked before the M1 speed test, v1 missed its 20% pre-registered error bar at **24.8%** on the M1—and later blew up to **50.7%** on the M4 Pro.

The architectural reason shows up directly in Table 3: the M5 Pro's GPU delivers **30.34 TFLOPS** of dense FP16 matmul against **7.53 TFLOPS** on the M4 Pro (a 4× gap), yet small-batch 4-bit decoding runs at nearly the same speed on both chips. Independent Metal 4 benchmarking in [BaseRT](https://arxiv.org/abs/2607.19438) (Waschkowski et al., July 2026) documents the same split: Apple M5 GPU cores integrate dedicated Neural Accelerators that accelerate compute-bound prompt prefill up to 3.9× over MLX (6.4× over `llama.cpp`), while token-by-token decoding stays memory-bandwidth-bound (up to 1.33× over MLX). That prefill-versus-decode hardware split is the single-device analog of [disaggregated prefill and decode serving](/tutorials/cerebras-disaggregated-inference/) in datacenters.

**Probe v2**—locked with a SHA-256 fingerprint after the M1 diagnosis and before any M4 Pro, M2, or 16-core M5 Pro data was collected—replaces `F_ref / F` with the measured per-sample 4-bit cost increment `(q8 - q1) / (q8 - q1)_ref`. On the M4 Pro, that ratio is **1.64×** instead of 4.03×, immediately collapsing prediction error from 50.7% to **7.7%**.

## Apple Silicon LLM inference benchmark: probe accuracy on unseen Macs {#apple-silicon-probe-benchmark}

Under rules locked before data collection, Probe v2 predicted per-step decoding speed across three unseen Macs with **7.5%–18.8%** mean absolute error—two to four times lower than a standard bandwidth roofline (**25.7%–40.5%**).

| Target Mac (Validation Status) | Probe v1 (TFLOPS) | Probe v2 (Locked Primary) | Probe v2b (`q1` Weight Scale) | Same-Speed Baseline | Bandwidth Roofline |
|---|---:|---:|---:|---:|---:|
| M4 Pro, 20c GPU, 24 GB (unseen, locked) | 50.7% | **7.7%** | 7.9% | 18.3% | 30.6% |
| M2, 10c GPU, 8 GB (unseen, locked) | 24.5% | **18.8%** | 15.6% | 76.0% | 40.5% |
| M5 Pro, 16c GPU, 24 GB (unseen, locked) | 6.6% | **7.5%** | 6.3% | 6.2% | 25.7% |
| M1, 7c GPU, 8 GB (v1 locked; v2 in-sample) | 24.8% | **17.6%** | 15.4% | 84.3% | 35.0% |

*Cross-device mean absolute error of per-step decoding time across 16–34 settings per Mac (Qwen3 1.7B, 4B, and 8B where RAM allows; 1K–8K context; 1–8 samples). Source: Deshmukh (arXiv:2612.40754), Table 4.*

<img src="/images/test-time-scaling-apple-silicon/unseen-mac-probe-error.png" alt="Grouped bar chart comparing mean absolute per-step decoding time error (%) across four Apple Silicon Macs: Probe v2 scores 7.7% on unseen M4 Pro, 18.8% on unseen M2 8GB, 7.5% on unseen M5 Pro 16c, and 17.6% on in-sample M1 8GB, consistently outperforming Probe v1 raw TFLOPS and the 25.7% to 40.5% bandwidth roofline" width="1600" height="710" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Mean absolute error of predicted per-step decoding time across four volunteer Macs. The M5 Pro 16-core matches the reference bandwidth closely and primarily tests reproducibility; the M1 was used to diagnose Probe v2. Source: Deshmukh (arXiv:2612.40754), Fig. 5.*

Two hardware details stand out from the cross-device table:

- **GPU core count barely changes single-user decode:** The 16-core M5 Pro decoded at nearly the same speed as the 20-core reference M5 Pro (6.2% baseline difference), confirming that memory bandwidth governs small-batch token generation.
- **Thermal throttling adds variance on fanless laptops:** Repeated runs on the fanless M1 agreed within 6.5% in three of four cases, yet one run drifted by **41%**. Long unattended local batches on fanless Air-class laptops therefore require thermal headroom.

### Pre-registered end-to-end planning on an unseen 8 GB M2 and M4 Pro {#unseen-mac-e2e-planning}

In a pre-registered test on 20 held-out MATH-500 Level-5 problems (problems 101–120, never seen during fitting) on the unseen 8 GB M2, Probe v2 plans met all three mean time limits—**40.7 s** under 60 s, **89.1 s** under 120 s, and **172.7 s** under 240 s—while Kinetics-style selections ran **89.1 s (+48.5%)** at the 60 s limit and **172.7 s (+43.9%)** at the 120 s limit.

Held-out accuracy tracked the reference M5 Pro estimates within sampling noise (**40%**, **60%**, and **70%** measured versus 37.6%, 57.1%, and 70.9% estimated). At the 240 s budget, the Kinetics choice (Qwen3-4B at 8K) ran 252 s (+5%) across only five problems, leaving that third tier inconclusive. Deadlines also apply to mean latency rather than every single prompt: under the 120 s plan, one of the 20 problems finished in 138 s.

A subtle caveat sits behind the headline **1.5%** match between predicted times (40.9 s, 87.8 s, 174.4 s) and measured totals (40.7 s, 89.1 s, 172.7 s). The cost model predicts **decoding only**, omitting prompt prefill and answer-forcing overhead (**6–19 s** per problem on the M2). Measured decoding alone took 35.1 s, 75.3 s, and 153.9 s, so the model over-predicted decoding by **13%–17%**—consistent with its 18.8% speed-test error—and that over-prediction happened to cancel the omitted prefill and answer-forcing time. Because the hardware-aware plans retained 26%–32% safety margin under each limit while Kinetics overran by 44%–49%, the planning win holds independently of that cancellation, though explicitly modeling prefill remains necessary for tight budgets.

Applying the same locked rules on the unseen M4 Pro (not separately pre-registered) yielded total-time errors of **−9.4%, −4.5%, +0.9%, and −2.0%** across four configurations (pure decode within 1%–10%), staying inside 20 s, 30 s, and 45 s limits where Kinetics-style choices overran by **46%, 84%, and 23%**.

### Single slowdown factor vs hardware probe and 8 GB RAM limits {#single-factor-vs-probe-8gb}

Multiplying reference times by a single per-Mac slowdown factor fails across machines because parallel batches slow down faster than single samples on low-memory Macs: on the M2, one-sample runs are **3.0×** slower than on the M5 Pro, whereas four-sample runs are **5.1×** slower.

Across 60 time limits per machine, **2.0%–5.2%** of configuration pairs swap speed order on the Pro Macs and **8.8%–14.3%** swap on the 8 GB M1 and M2. That reordering exposes the trade-off between Probe v2 and a single measured factor:

| Target Mac | Benchmark | Probe v2 Overruns [Acc. Loss] | One Measured Factor Overruns [Acc. Loss] | Bandwidth Factor Overruns [Acc. Loss] | Reference Times Overruns [Acc. Loss] |
|---|---|---:|---:|---:|---:|
| M5 Pro 16c | MATH-500 | **0%** [2.6] | 3% [4.2] | 2% [2.6] | 12% [9.5] |
| M5 Pro 16c | GPQA | **0%** [1.3] | 10% [4.4] | 5% [2.5] | 12% [4.5] |
| M4 Pro | MATH-500 | **2%** [10.1] | 18% [20.3] | 12% [16.1] | 28% [25.9] |
| M4 Pro | GPQA | **3%** [3.9] | 30% [13.2] | 18% [9.3] | 42% [17.5] |
| M2 8 GB | MATH-500 | **0%** [12.7] | 3% [4.0] | 0% [4.0] | 83% [62.6] |
| M2 8 GB | GPQA | **5%** [7.2] | 28% [11.5] | 25% [11.2] | 92% [32.1] |
| M1 8 GB | MATH-500 | **0%** [10.5] | 2% [1.3] | 0% [4.6] | 80% [59.7] |
| M1 8 GB | GPQA | **5%** [6.7] | 27% [10.0] | 20% [9.7] | 92% [31.9] |

*Share of 60 time limits exceeded and [mean accuracy points lost vs the best feasible choice, counting an overrun as total loss]. Ground truth excludes two anomalous synthetic speed-test settings on 8 GB Macs (Qwen3-4B@8K prefill cliff at 231 ms/step that did not appear in real generation, and M1 1.7B@4K 4-sample at 139 ms/step). Keeping all points raises Probe v2 M2 overruns to 11.7% (MATH-500) and 28.3% (GPQA), and single-factor overruns up to 43%. Source: Deshmukh (arXiv:2612.40754), Table 2.*

Two practical boundaries govern 8 GB laptops:

- **Memory eliminates options before speed does:** Under the planner's safety rule (estimated peak memory ≤ **55% of RAM**; `device_timing.py` skips any model where `size_gb * 1.3 > 0.55 * mem_gb`), Qwen3-8B is excluded completely on 8 GB Macs, and Qwen3-4B with four parallel samples fits only up to roughly **2.6K** thinking tokens. Similar unified-memory ceilings show up across larger local deployments in our [Edge0-145B hardware requirements breakdown](/tutorials/edge0-145b-hardware-requirements/) and [Hy4 Flash GGUF memory sizing guide](/tutorials/hy4-flash-gguf/).
- **Safety margin costs accuracy on 8 GB machines:** Because Probe v2 over-predicts single-sample decoding time by 12%–26% on the M2, it picks smaller configurations than strictly necessary and gives up **7–13 accuracy points** across MATH-500 and GPQA (10.5–12.7 points on MATH-500 vs 1.3–4.0 for a single factor timed directly on the machine). When deadline compliance without pre-timing models matters most, the probe stays at 0%–5% overruns; when squeezing maximum accuracy out of a single known 8 GB laptop, timing one target model directly recovers those points.

## How to run the MLX Apple Silicon probe and choose a local reasoning config {#run-mlx-probe-local-config}

To calibrate an Apple Silicon Mac (M1–M5, Python 3.10–3.14, MLX 0.32.3) in two minutes without downloading 8 GB of weights, run the open-source probe kit with `--probe-only`, then allocate time in strict priority order: **model size and thinking length first, parallel samples only when answers can be checked or memory caps out**.

### Running the two-minute probe and reproducing the paper logs {#running-the-probe}

```bash
git clone https://github.com/SnehaDeshmukh28/probe-predict-plan.git
cd probe-predict-plan

# Option 1: Run ONLY the 2-minute hardware probe on your Mac (no 8 GB model download)
cd kit/mac_speed_test
bash run_kit.sh --probe-only

# Option 2: Run the full 1-2 hour MLX speed suite (~8 GB download, 12 GB free disk)
bash run_kit.sh

# Option 3: Regenerate every paper table from raw logs (~3 min on any laptop CPU)
cd ../..
pip install numpy matplotlib math-verify==0.9.0
python reproduce_all.py
```

`run_kit.sh` creates an isolated `.venv` inside `kit/mac_speed_test/`, pins `mlx==0.32.3` and `mlx-lm==0.32.0`, runs under `caffeinate -i`, and writes `device_results.json` locally (`mem_bandwidth_gbs`, `fp16_matmul_tflops`, and `q4_matvec` latencies at batch 1 and 8).

### Practical decision rule for local reasoning on Mac {#local-reasoning-decision-rule}

Within the tested scope—Apple Silicon Macs running MLX on math and science reasoning with models up to 14B (non-MLX backends such as `llama.cpp`, discrete NVIDIA GPUs, sparse attention, and coding/agentic benchmarks remain untested)—the measurements translate into four concrete defaults:

1. **Default to 4-bit weights in the 4B–8B band:** Step up from 1.7B to 4B (4-bit) before adding parallel samples. Avoid 3-bit quantization on small reasoning models (40-point accuracy drop on Qwen3-4B) and skip 14B when wall-clock time is tight.
2. **Extend thinking budget before turning on majority vote:** Moving Qwen3-4B from 2K to 4K or 8K thinking tokens delivers steeper accuracy gains per second—and nearly half the energy per solved problem (3.5 kJ vs 6.6 kJ)—than voting across four samples.
3. **Reserve parallel batching for verifiable tasks or voting-friendly models:** Turn on `k = 4` or `k = 8` batched generation when you have a deterministic checker (unit tests, compiler, symbolic grader) that unlocks `cov@k`, or when using a model family verified to benefit from voting (such as DeepSeek-R1-Distill-1.5B under 20–45 s budgets).
4. **Size plans from measured 4-bit matvec ratios, and enforce a RAM cap first:** On 8 GB Macs, stay below ~55% of unified memory to avoid swap cliffs, add 10–20 s of headroom for unmodeled prompt prefill and answer forcing, and expect thermal variance on fanless laptops. For broader local and datacenter inference benchmarks, browse the [AgentsPulse research archive](/).

## References {#references}

1. Sneha Deshmukh (Datta Meghe College of Engineering), *Probe, Predict, Plan: Hardware-Aware Test-Time Scaling on Personal Devices*, [arXiv:2612.40754v1](https://arxiv.org/abs/2612.40754), December 24, 2026.
2. Sneha Deshmukh, *probe-predict-plan: Code, Raw Logs, Pre-Registration Files, and MLX Device Kit* (MIT License), [GitHub repository](https://github.com/SnehaDeshmukh28/probe-predict-plan), pushed December 24, 2026.
3. Ranajoy Sadhukhan, Zhuoming Chen, Haizhong Zheng, Yang Zhou, Emma Strubell, and Beidi Chen, *Kinetics: Rethinking Test-Time Scaling Laws*, [arXiv:2506.05333](https://arxiv.org/abs/2506.05333), June 2025.
4. Fabian Waschkowski, Prabod Rathnayaka, and Lukas Wesemann, *BaseRT: Advancing Best-in-Class LLM Inference with Apple M5 Neural Accelerators*, [arXiv:2607.19438](https://arxiv.org/abs/2607.19438), July 21, 2026.
5. Apple Machine Learning Research, *MLX: An Array Framework for Apple Silicon*, [GitHub repository (`ml-explore/mlx`)](https://github.com/ml-explore/mlx), MLX 0.32.3 / `mlx-lm` 0.32.0.
