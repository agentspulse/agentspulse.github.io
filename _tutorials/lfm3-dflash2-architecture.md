---
layout: article-sky
article_variant: research-review
lang: en
title: "LFM3-DFlash2 Architecture: Hardware-Aware Draft Trees, Edge Benchmarks & DSpark Tradeoffs"
seo_title: "LFM3-DFlash2 Architecture: Draft Trees, Benchmarks & Limits"
description: "How Liquid AI's LFM3-DFlash2 scales 4-bit edge inference to 1,353 tok/s on M5 Max and 4.5x on Galaxy S26 Ultra, vs DSpark and Metal 4 limits."
keywords: "dflash2, liquid ai lfm3, liquid ai lfm3 1.7b, liquid ai lfm3 benchmark, lfm3 dflash2"
tags: [liquid-ai, lfm3, speculative-decoding, dflash2, edge-ai, apple-silicon]
categories: [ai-infrastructure]
permalink: /tutorials/lfm3-dflash2-architecture/
thumbnail: "/images/lfm3-dflash2-architecture/cover.jpg"
og_image: "/images/lfm3-dflash2-architecture/cover.jpg"
date: 2026-12-21
last_modified_at: 2026-12-21
author_name: "AgentsPulse Editorial Team"
cover_alt: "Three-step LFM3-DFlash2 speculative decoding diagram showing target prefill, parallel speculator and selector with hardware-aware tree builder, and single-pass tree attention verification"
cover_width: 1600
cover_height: 1000
zoomable_images: true
review_eyebrow: "Architecture & edge inference audit"
research_scope: "Liquid AI LFM3-DFlash2 release blog, Hugging Face technical post, LFM3-1.7B-DFlash2 / LFM3-VL-2B-DFlash2 / LFM3-DSpark model cards, lfm3-metal repository, and LFM3 Technical Report (arXiv:2612.00514)"
scope_note: "Technical breakdown of Liquid AI's hardware-aware DFlash2 draft trees for 4-bit LFM3-1.7B and LFM3-VL-2B, full SpecForge and MMSpec throughput and acceptance benchmarks across Apple M5 Max, iPhone 18 Pro, and Galaxy S26 Ultra, DFlash2 vs DSpark comparison, and Metal 4 and runtime compatibility limits."
dek: "Liquid AI released LFM3-DFlash2 draft models and its lfm3-metal engine on December 21, 2026, pushing 4-bit LFM3-1.7B decode throughput to 1,353 tok/s on an Apple M5 Max (3.4x) and 178 tok/s on a Galaxy S26 Ultra (4.5x). Beneath the headline numbers sit two counterintuitive engineering details: the slower smartphone achieves a larger speedup multiplier because 8x lower memory bandwidth makes wider 34-node verification trees nearly free, and public runtimes plus M1–M4 Macs cannot run the native checkpoints yet."
key_takeaways:
  - "LFM3-1.7B-DFlash2 and LFM3-VL-2B-DFlash2 are 338.8M-parameter, 5-layer parallel drafters (block size 16) that assemble probability-scored adaptive token trees and verify the entire tree in one target forward pass without altering the target model's output distribution."
  - "Measured memory-to-compute ratios dictate different tree sizes per chip: Apple M5 Max (585 GB/s, 33 TMAC/s FP16, 16-row matrix tiles) uses a 15-node tree for 3.4x text speedup (1,353 tok/s sampled), while Galaxy S26 Ultra's Hexagon NPU (75 GB/s, 40 TMAC/s INT8) uses a 34-row tree for 4.5x text speedup (178 tok/s sampled)."
  - "Liquid AI trained both drafters on BF16 SGLang rollouts but selected checkpoints by 4-bit target acceptance rate rather than validation loss; M5 Max text benchmarks use epoch 13 weights while Galaxy S26 Ultra text benchmarks use epoch 7 from the same run."
  - "Practical deployment is currently gated by hardware and runtime support: lfm3-metal requires Metal 4 Neural Accelerators (Apple M5/M6 or iPhone 17/18), llama.cpp/vLLM/SGLang/MLX do not yet support native LFM3-DFlash2 checkpoints, and the Snapdragon NPU runtime remains unreleased."
article_toc:
  - id: "lfm3-dflash2-architecture"
    label: "Tree DFlash2 Architecture"
  - id: "hardware-aware-tree-sizing"
    label: "Hardware-Aware Tree Sizing"
  - id: "liquid-ai-lfm3-benchmark"
    label: "Edge Benchmarks & Speedups"
  - id: "lfm3-dflash2-training"
    label: "BF16 Training vs 4-Bit Selection"
  - id: "dflash2-vs-dspark"
    label: "DFlash2 vs DSpark"
  - id: "how-to-run-lfm3-dflash2"
    label: "lfm3-metal Setup & Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/cerebras-disaggregated-inference/"
    title: "Cerebras Disaggregated Inference: GPU Prefill, Wafer-Scale Decode"
    description: "Why autoregressive decoding hits memory-bandwidth ceilings and how hardware architectures decouple decode latency."
  - url: "/tutorials/megakernel-vs-cuda-graphs/"
    title: "Megakernel vs CUDA Graphs + PDL"
    description: "Tradeoffs between chip-specific custom inference kernels and general-purpose serving frameworks."
  - url: "/tutorials/qvac-grid-benchmarks/"
    title: "QVAC Grid Benchmarks vs vLLM & SGLang"
    description: "Performance and compatibility limits when specialized C++ runtimes replace generic inference stacks."
---
Liquid AI released the **LFM3-DFlash2** speculative-decoding draft models (`LFM3-1.7B-DFlash2` and `LFM3-VL-2B-DFlash2`) alongside its open-source `lfm3-metal` Apple silicon engine on December 21, 2026, accelerating 4-bit quantized Liquid AI LFM3 generation to 1,353 tokens per second on an Apple M5 Max (3.4× baseline) and 178 tokens per second on a Samsung Galaxy S26 Ultra (4.5× baseline) under recommended non-greedy sampling. Both drafters pair Inco AI's parallel block-drafting DFlash2 design with hardware-aware adaptive draft trees, 4-bit acceptance checkpoint selection, and per-device output vocabulary pruning.

Two engineering realities separate this release from standard speculative-decoding benchmarks. First, the smartphone chip posts a higher speedup multiplier than the laptop (4.5× vs. 3.4×) specifically because its memory bandwidth is roughly 8× lower (75 GB/s vs. 585 GB/s), leaving abundant spare NPU compute to verify a 34-row token tree while waiting on weights. Second, developers attempting to run these weights today face sharp compatibility boundaries: `lfm3-metal` requires Apple Metal 4 Neural Accelerators (`MTLGPUFamilyApple10` on M5/M6 Macs and iPhone 17/18, excluding M1–M4 hardware), public inference frameworks such as llama.cpp, MLX, vLLM, and SGLang do not yet support the native LFM3-DFlash2 checkpoints, and the Snapdragon Hexagon NPU runtime is not publicly released.

## How LFM3-DFlash2 architecture works: adaptive draft trees and attention masks {#lfm3-dflash2-architecture}

LFM3-DFlash2 pairs a 338.8M-parameter, 5-layer parallel drafter with a rank-256 selector to build a connected token tree in one pass, then verifies every node at once through an ancestor-only attention mask.

Standard autoregressive decoding is memory-bandwidth bound because the runtime reloads model weights for every single generated token—the same hardware bottleneck analyzed in our breakdown of [disaggregated prefill and decode architectures](/tutorials/cerebras-disaggregated-inference/). Speculative decoding amortizes those weight reads by letting a small draft model propose multiple tokens that the target verifies in parallel. While classic draft models generate guesses one token at a time, upstream DFlash (block diffusion) drafts an entire block in one pass, and Inco AI's DFlash 2 (released August 2026 for models such as Qwen3.8-27B and GLM 5.3) retains multiple candidates per position and applies a lightweight selector to trace a coherent single path.

Liquid AI extends DFlash2 from a single selected chain to an **adaptive candidate tree** tailored to the 24-layer tri-hybrid `LiquidAI/LFM3-1.7B` backbone (13 gated short convolutions, 5 sliding-window attention layers, and 6 global attention layers, per [arXiv:2612.00514](https://arxiv.org/abs/2612.00514)), illustrated in the three-step cover diagram above:

1. **Conditioned parallel block drafting:** On each step, the drafter receives one verified anchor token plus 15 mask slots (block size 16) and conditions on the target model's hidden states captured at layers `[2, 6, 10, 18, 22]`. Its 5 full-attention layers (`hidden_size=2048`, `intermediate_size=6144` with SiLU/SwiGLU, GQA with 16 query heads and 4 KV heads, `head_dim=128`) are followed by a 2-tap block-local dynamic convolution (`conv_group_size=16`) and produce the top-16 candidate tokens at every drafted position simultaneously.
2. **Joint path-probability tree construction:** A rank-256 candidate selector scores each candidate token conditioned on its preceding token. Each node receives a joint path score equal to its parent's score multiplied by its own conditional probability. Because a child's score can never exceed its parent's score, selecting the top-*K* highest-scoring candidates across the block automatically yields a valid connected tree. When the drafter is confident, the tree collapses into a single deep chain; when uncertain, it branches into competing alternatives.
3. **Single-pass tree verification and exact distribution:** During target verification, a custom tree attention mask restricts every candidate token to attend only to the prompt and its own ancestors, hiding sibling branches. The target model checks all *K* nodes in one pass. Under greedy decoding, tokens matching the target's top choice are kept (up to floating-point near-ties); under sampling, modified rejection sampling (Leviathan et al., 2022; Chen et al., 2023) preserves the exact target output distribution. Even if every drafted branch fails, the pass still yields one valid token from the verified anchor.

<img src="/images/lfm3-dflash2-architecture/draft-tree-probabilities.png" alt="Diagram showing how LFM3-DFlash2 multiplies conditional probabilities along token paths so the top-K joint path probabilities automatically form a connected adaptive tree" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*How LFM3-DFlash2 constructs the draft tree: multiplying conditional probabilities along each path ensures every child scores below its parent, guaranteeing that the top-K nodes form a connected tree. Figure: Liquid AI.*

| Specification | `LFM3-1.7B-DFlash2` | `LFM3-VL-2B-DFlash2` |
|---|---|---|
| **Target model** | `LiquidAI/LFM3-1.7B` (1.73B params) | `LiquidAI/LFM3-VL-2B` |
| **Draft parameters (BF16)** | 338.8M | 338.8M |
| **Backbone** | 5 full attention layers (`h=2048`, `ffn=6144`, GQA 16Q/4KV, `head_dim=128`) | Same 5-layer backbone |
| **Target conditioning layers** | Layers `2, 6, 10, 18, 22` | Layers `2, 6, 10, 18, 22` |
| **Extra heads** | 2-tap block-local dynamic conv + rank-256 selector (top-16/position) | Same extra heads |
| **Block size** | 16 (1 verified anchor + 15 drafted tokens) | 16 (1 verified anchor + 15 drafted tokens) |
| **Shared runtime components** | 128,000-token embeddings & LM head shared with target | Embeddings, LM head & vision encoder shared with target |
| **Context / training data** | 32,768 train / 128,000 RoPE max | 32,768 train / ~19.5M image & video conversations |
| **License** | LFM Open License v1.0 | LFM Open License v1.0 |

*Source: `LiquidAI/LFM3-1.7B-DFlash2` and `LiquidAI/LFM3-VL-2B-DFlash2` model cards and `config.json` (December 21, 2026).*

<p><strong>Pairing local edge models with cloud fallbacks.</strong> On-device 2B-class models like LFM3-1.7B handle fast local routing, extraction, and offline workflows, while complex multi-step coding or long-horizon research tasks still exceed local capacity—or land on machines that lack M5 Metal 4 acceleration. Teams balancing local execution with hosted frontier models often route multi-provider cloud calls through a shared API gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=lfm3-dflash2-architecture"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> alongside direct vendor endpoints.</p>

## DFlash2 hardware-aware tree sizing: Apple M5 Max vs Galaxy S26 Ultra {#hardware-aware-tree-sizing}

Liquid AI verifies a 15-node tree on Apple M5 Max and a 34-row tree on Galaxy S26 Ultra because the phone has 8× lower measured bandwidth (75 vs. 585 GB/s), leaving spare NPU compute while waiting on weights.

Liquid AI co-designed custom per-chip forward-pass kernels alongside the speculation schedule—a pattern similar to the engineering tradeoff explored in [QVAC Grid's custom C++ inference stack](/tutorials/qvac-grid-benchmarks/) and [Together AI's CUDA Graphs vs. megakernel benchmarks](/tutorials/megakernel-vs-cuda-graphs/). Generic quantized runtimes often lose speculative-decoding gains to kernel launch overhead and unaligned matrix tiles.

| Hardware & Runtime Parameter | Apple M5 Max (MacBook Pro) | Samsung Galaxy S26 Ultra (Snapdragon 8 Elite Gen 5) |
|---|---|---|
| **Measured memory bandwidth** | 585 GB/s | 75 GB/s (~7.8× lower) |
| **Measured compute** | 33 TMAC/s (FP16) | 40 TMAC/s (INT8) |
| **Quantized target format** | Public `Q4_0` QAD checkpoint | Calibration-quantized W4A8 for Hexagon NPU |
| **Verification tree size** | **15 nodes** (+1 anchor = 16-row GPU matrix tile) | **34 rows** (amortized inside ~20 ms weight-bound pass) |
| **Pruned drafter LM head (of 128k)** | 48,000 tokens (text) · 96,000 tokens (vision) | 72,000 tokens |
| **Execution backend** | Open-source `lfm3-metal` (Metal 4 Neural Accelerators) | Liquid AI on-device Hexagon NPU runtime (closed) |

*Source: Liquid AI blog "LFM3-DFlash2: Hardware-Aware Draft Trees for Edge Devices" (December 21, 2026) and `lfm3-metal` README. Bandwidth and TMAC/s figures are Liquid AI's measured values, not silicon datasheet peaks.*

Two device-specific optimizations explain the gap between theoretical acceptance and real wall-clock speed:

- **Tile-aligned vs. bandwidth-starved verification trees:** On the Apple M5 Max, Metal 4 GPU matrix units operate on 16-row tiles, meaning one target verification pass processes 15 drafted tokens plus the current anchor token at the same tile cost as fewer rows. Pushing past 16 rows crosses into a second tile. On the Galaxy S26 Ultra's Hexagon NPU, each verification pass takes roughly 20 ms and spends most of that cycle stalled on 75 GB/s weight reads, so scaling the tree up to 34 rows adds negligible latency while lifting mean sampled text acceptance from 5.09 to 5.37 tokens per pass.
- **Asymmetric vocabulary pruning on the drafter head:** Projecting hidden states across the full 128,000-token vocabulary is the single most expensive step inside a 5-layer drafter pass. Because rare tokens are seldom drafted, Liquid AI's runtimes restrict the drafter's output head to the most frequent tokens measured per workload (`token_freq_mix.npy` in `lfm3-metal`): 48,000 for text and 96,000 for vision on M5 Max, and 72,000 on Galaxy S26 Ultra. The target model still evaluates its full 128,000-token head during verification, so rare tokens are never proposed by the drafter yet are still emitted with exact target probabilities.

## Liquid AI LFM3 benchmark results: M5 Max, iPhone 18 Pro, and Galaxy S26 Ultra {#liquid-ai-lfm3-benchmark}

Under LFM3's recommended non-greedy sampling (temperature 0.1, top-k 50, repetition penalty 1.1) on 4-bit targets at batch size 1 with thinking enabled and prefill excluded, LFM3-1.7B-DFlash2 reaches 1,353 tok/s on Apple M5 Max (3.4×), 395.6 tok/s on iPhone 18 Pro (3.8×), and 177.9 tok/s on Galaxy S26 Ultra (4.5×), while LFM3-VL-2B-DFlash2 delivers 3.0× to 3.8× speedups across the same devices.

### Text decode speed and acceptance (`LFM3-1.7B-DFlash2` on SpecForge)

Liquid AI evaluated `LFM3-1.7B-DFlash2` across all five SpecForge datasets (2,320 prompts total, up to 8,192 tokens per reply, equal weight per dataset). Every dataset on M5 Max exceeds 1,170 tok/s with recommended sampling, and every dataset on Galaxy S26 Ultra stays above 163 tok/s under sustained warm NPU execution with no cooldown between prompts.

| Benchmark (SpecForge) | M5 Max Sampled (Greedy) | M5 Max Acc. S / G | iPhone 18 Pro Sampled (Greedy) | Galaxy S26 Ultra Sampled (Greedy) | S26 Ultra Acc. S / G |
|---|---|---|---|---|---|
| **MATH-500** | 1,482 (1,711) tok/s | 5.66 / 6.44 | 434.6 (497.9) tok/s | 188.0 (221.5) tok/s | 5.89 / 6.92 |
| **GSM8K** | 1,443 (1,730) tok/s | 5.32 / 6.22 | 418.2 (492.7) tok/s | 190.1 (236.4) tok/s | 5.60 / 6.95 |
| **HumanEval** | 1,335 (1,562) tok/s | 5.05 / 5.84 | 391.3 (455.2) tok/s | 172.0 (209.3) tok/s | 5.34 / 6.49 |
| **MBPP** | 1,335 (1,594) tok/s | 5.04 / 5.92 | 390.0 (461.7) tok/s | 176.0 (216.1) tok/s | 5.34 / 6.50 |
| **MT-Bench** | 1,172 (1,382) tok/s | 4.37 / 4.99 | 344.1 (398.0) tok/s | 163.6 (188.0) tok/s | 4.67 / 5.44 |
| **Mean of 5 sets** | **1,353** (**1,596**) tok/s | **5.09 / 5.88** | **395.6** (**461.1**) tok/s | **177.9** (**214.3**) tok/s | **5.37 / 6.46** |
| **Baseline (no drafter, sampled)** | 400 tok/s (**3.4×**) | 1.00 | 104.9 tok/s (**3.8×**) | 39.5 tok/s (**4.5×**) | 1.00 |

*Sources: `LiquidAI/LFM3-1.7B-DFlash2` model card and `lfm3-metal` README (December 21, 2026). On a 50-prompt SpecForge quick subset reported in `lfm3-metal`, iPhone 17 Pro reaches 246.0 tok/s sampled (4.92 accepted) and 277.2 tok/s greedy (5.49 accepted) versus a 69.1 tok/s baseline (3.6×). Acceptance on iPhone 18 Pro matches M5 Max to two decimal places across all five sets.*

<img src="/images/lfm3-dflash2-architecture/m5-max-text-throughput.png" alt="Bar chart of LFM3-1.7B Q4 decoding throughput on Apple M5 Max comparing DFlash2 greedy at 1,596 tok/s mean, DFlash2 recommended sampling at 1,353 tok/s mean (3.4x), and baseline sampling at 400 tok/s across MATH-500, GSM8K, HumanEval, MBPP, and MT-Bench" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*LFM3-1.7B (Q4_0) decode speed on Apple M5 Max with a 15-node DFlash2 tree: structured math and code prompts hit 3.3×–3.7× speedup, while open-ended MT-Bench chat drops to 2.9×. Figure: Liquid AI.*

<img src="/images/lfm3-dflash2-architecture/s26-ultra-text-throughput.png" alt="Bar chart of LFM3-1.7B Q4 decoding throughput on Samsung Galaxy S26 Ultra Hexagon NPU comparing DFlash2 greedy at 214 tok/s mean, DFlash2 sampling at 178 tok/s mean (4.5x), and baseline sampling at 40 tok/s across five SpecForge sets" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*LFM3-1.7B (Q4 W4A8) sustained warm-NPU decode speed on Samsung Galaxy S26 Ultra with a 34-row DFlash2 tree: speedup reaches 4.9× on MATH-500 and 4.5× overall against the 39.5 tok/s baseline. Figure: Liquid AI.*

### Vision-language decode speed and acceptance (`LFM3-VL-2B-DFlash2` on MMSpec)

On the MMSpec test split (600 image samples, 723 turns, up to 4 turns per image and 1,024 tokens per turn, thinking on, prefill excluded), multimodal generation shows lower acceptance than math or code because visual descriptions have higher token entropy, yet still clears 3.0×–3.8× across all three target devices:

| Topic (MMSpec) | M5 Max Sampled (Greedy) | M5 Max Acc. S / G | iPhone 18 Pro Sampled (Greedy) | Galaxy S26 Ultra Sampled (Greedy) | S26 Ultra Acc. S / G |
|---|---|---|---|---|---|
| **Text VQA** | 1,458 (1,564) tok/s | 5.24 / 5.54 | 393.4 (423.2) tok/s | 218.7 (235.2) tok/s | 5.78 / 6.25 |
| **General VQA** | 1,401 (1,509) tok/s | 4.71 / 5.04 | 364.3 (391.9) tok/s | 215.6 (226.1) tok/s | 5.38 / 5.67 |
| **Chart understanding** | 1,300 (1,454) tok/s | 4.82 / 5.36 | 366.6 (410.2) tok/s | 200.6 (223.9) tok/s | 5.30 / 5.96 |
| **Image captioning** | 1,270 (1,314) tok/s | 4.60 / 4.76 | 354.3 (368.7) tok/s | 191.4 (197.8) tok/s | 5.18 / 5.37 |
| **Complex reasoning** | 1,170 (1,270) tok/s | 4.36 / 4.68 | 327.5 (359.0) tok/s | 182.7 (198.7) tok/s | 4.79 / 5.26 |
| **Multi-turn conversation** | 1,098 (1,223) tok/s | 4.21 / 4.60 | 307.9 (344.5) tok/s | 159.1 (173.1) tok/s | 4.54 / 5.02 |
| **Mean of 6 topics** | **1,283** (**1,389**) tok/s | **4.66 / 5.00** | **352.3** (**382.9**) tok/s | **194.7** (**209.1**) tok/s | **5.16 / 5.59** |
| **Baseline (no drafter, sampled)** | 426 tok/s (**3.0×**) | 1.00 | 106.7 tok/s (**3.3×**) | 50.6 tok/s (**3.8×**) | 1.00 |

*Source: `LiquidAI/LFM3-VL-2B-DFlash2` model card (December 21, 2026). All figures are Liquid AI self-reported vendor measurements at batch size 1 excluding prefill latency.*

Four measurement conditions sit behind those tables:
- **Decode-only throughput:** Time-to-first-token (prefill) is excluded from all tok/s figures. For long-context prompts or high-resolution images, end-to-end latency still depends on prefill speed.
- **Sampling vs. greedy gap:** Recommended sampling drops M5 Max text throughput by 15.2% compared with greedy (1,353 vs. 1,596 tok/s) because rejection sampling lowers mean accepted tokens per step from 5.88 to 5.09; the gap originates in acceptance rate, not target verification speed.
- **Sampled phone baselines:** Because undrafted mobile decoding has low prompt-to-prompt variance, Liquid AI timed the Galaxy S26 Ultra baselines on subsets rather than the full splits (note a minor documentation discrepancy: the Hugging Face text model card states 10 prompts per set while the Liquid AI blog post states 50 prompts per set; vision baseline is 2 samples per topic).
- **Single-stream evaluation:** All runs are batch size 1, which matches interactive phone and laptop apps rather than multi-tenant server batching.

## LFM3-DFlash2 training and 4-bit checkpoint selection: BF16 rollouts vs quantized acceptance {#lfm3-dflash2-training}

Liquid AI trained both DFlash2 drafters on BF16 target rollouts generated in SGLang, then selected deployment checkpoints after each epoch by measuring real acceptance rate against 4-bit quantized targets rather than trusting BF16 validation loss—because validation loss continues falling past the point where 4-bit acceptance peaks.

Quantizing a 1.7B–2B model down to 4 bits subtly shifts its token distribution, the same quantization-divergence dynamic seen in [MedGemma 2's 4-bit GGUF KLD evaluation](/tutorials/medgemma-2-benchmarks/). A drafter that fits BF16 logits tightly can start proposing tokens that the 4-bit runtime disagrees with. Liquid AI's training curves over 15 epochs show BF16 validation loss declining monotonically through epoch 15, while greedy acceptance on a 4-bit target on M5 Max peaks earlier—at epoch 13 (6.24 tokens/pass) for `LFM3-1.7B` and epoch 12 (5.74 tokens/pass) for `LFM3-VL-2B`—before dipping and fluctuating.

<img src="/images/lfm3-dflash2-architecture/drafter-training-acceptance.png" alt="Dual-axis training curves over 15 epochs for LFM3-1.7B and LFM3-VL-2B DFlash2 drafters showing BF16 validation loss steadily decreasing while 4-bit M5 Max greedy acceptance peaks at epoch 13 (6.24) for text and epoch 12 (5.74) for vision" width="1600" height="1585" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*Validation loss on BF16 rollouts versus measured accepted tokens per pass against 4-bit targets on Apple M5 Max across 15 training epochs. Validation loss keeps dropping after 4-bit acceptance has already peaked. Figure: Liquid AI.*

The `LFM3-1.7B-DFlash2` model card's evaluation footnotes reveal a cross-device checkpoint split: the published Hugging Face weights are **epoch 13** of the training run (used for all Apple M5 Max and iPhone 18 Pro measurements), whereas the Galaxy S26 Ultra text numbers were measured with **epoch 7** of the same training run. Despite targeting two completely different 4-bit formats—public `Q4_0` Quantization-Aware Distillation (QAD) checkpoints on Apple silicon versus calibration-quantized W4A8 weights for Qualcomm's Hexagon NPU—both 4-bit targets stay close enough to BF16 that one drafter trained on BF16 rollouts serves both chips without retraining.

## DFlash2 vs DSpark for LFM3: architecture, acceptance rates, and M4 fallback {#dflash2-vs-dspark}

On Apple M5 Max with a 15-node draft tree, `LFM3-1.7B-DFlash2` beats `LFM3-1.7B-DSpark` on every text benchmark (5.66 vs. 5.27 on MATH-500, 5.32 vs. 4.99 on GSM8K under recommended sampling), while `LFM3-VL-2B-DSpark` slightly edges out DFlash2 on General VQA (4.89 vs. 4.71) and Image Captioning (4.76 vs. 4.60) despite trailing on overall mean acceptance (4.54 vs. 4.66).

Liquid AI released DSpark drafters (`LFM3-1.7B-DSpark` and `LFM3-VL-2B-DSpark`) alongside DFlash2 specifically for devices with less spare compute, such as Apple M4 Macs. Earlier LFM2.5 and LFM2.5-VL releases used DSpark because older mobile and laptop GPUs could not afford the compute overhead of drafting 15 tokens per pass.

| Property / M5 Max Metric (Tree 15, Sampled) | `LFM3-DFlash2` | `LFM3-DSpark` |
|---|---|---|
| **Target hardware tier** | High-compute edge chips (Apple M5/M6, A19/A20, Snapdragon 8 Elite Gen 5) | Lower-compute edge chips (e.g., Apple M4) |
| **Draft parameters (BF16)** | 338.8M | 327.7M |
| **Block size** | 16 (1 anchor + 15 drafted) | 9 |
| **Extra heads** | 2-tap block-local dynamic conv + rank-256 candidate selector (top-16) | Markov head (rank 256) + confidence head |
| **Text: MATH-500 / GSM8K acceptance** | **5.66** / **5.32** | 5.27 / 4.99 |
| **Text: HumanEval / MBPP / MT-Bench** | **5.05** / **5.04** / **4.37** | 4.83 / 4.91 / 4.17 |
| **Text overall summary** | **5.09** (unweighted mean of 5 sets) | 5.01 (All prompts; 4.83 unweighted mean) |
| **Vision: Text VQA / Chart / Complex / Multi-turn** | 5.24 / 4.82 / **4.36** / **4.21** | **5.26** / **4.83** / 4.35 / 4.19 |
| **Vision: General VQA / Image Captioning** | 4.71 / 4.60 | **4.89** / **4.76** |
| **Vision overall summary** | **4.66** (mean of 6 topics) | 4.54 (All prompts) |

*Sources: `LiquidAI/LFM3-1.7B-DFlash2`, `LiquidAI/LFM3-1.7B-DSpark`, `LiquidAI/LFM3-VL-2B-DFlash2`, and `LiquidAI/LFM3-VL-2B-DSpark` model cards (December 21, 2026). All acceptance numbers measured on Apple M5 Max at batch size 1 with recommended sampling (T 0.1, top-k 50, repetition penalty 1.1). Note that DFlash2 cards report equal-weighted dataset means while DSpark cards report prompt-weighted "All" totals; per-dataset rows are directly comparable.*

The decision boundary is straightforward: if your target device has spare matrix compute (M5 Max, A19/A20, or flagship NPU), DFlash2's block-16 drafting extracts higher acceptance across every reasoning, math, and coding workload. On chips where drafting 15 tokens starts eating into verification savings—or for image-heavy captioning and general VQA workloads where block-9 DSpark matches or slightly exceeds DFlash2—DSpark remains the lighter fallback.

## How to run LFM3-DFlash2 with lfm3-metal: Mac setup, hardware wall, and engine limits {#how-to-run-lfm3-dflash2}

You can run `LFM3-1.7B-DFlash2` and `LFM3-VL-2B-DFlash2` today on an Apple M5 or M6 Mac (or iPhone 17/18 via Xcode and iOS 27+) by building Liquid AI's open-source `lfm3-metal` engine; M1–M4 Macs, non-Apple GPUs, and standard runtimes like llama.cpp, MLX, vLLM, and SGLang do not support the native checkpoints yet.

### Mac quick start (`lfm3-metal`)

Prerequisites are an **Apple M5 or M6 chip** (`MTLGPUFamilyApple10` or newer with Metal 4 Neural Accelerators), Xcode Command Line Tools, and [`uv`](https://docs.astral.sh/uv/):

```bash
git clone https://github.com/Liquid4All/lfm3-metal.git
cd lfm3-metal
make

# Text model (LFM3-1.7B + LFM3-1.7B-DFlash2 Q4_0 GGUF, ~1.5 GB first-run download)
uv run chat.py

# Vision-language model (LFM3-VL-2B + LFM3-VL-2B-DFlash2 Q4_0 GGUF, ~2.4 GB; use /image PATH in chat)
uv run chat.py --vision
```

Useful CLI flags exposed by `lfm3-metal` for verifying local speedup on your own prompts:
- `--plain`: disables the DFlash2 drafter so you can measure raw Q4_0 target speed on the same machine.
- `--greedy`: switches from model-card sampling (`T=0.1, top-k=50, rep=1.1`) to greedy decoding.
- `--nodes N`: overrides the default 15-node draft tree size to test how tree width interacts with your chip's memory bandwidth.

The first launch downloads the `Q4_0` GGUF pairs from Hugging Face (`LiquidAI/LFM3-1.7B-GGUF` + `LiquidAI/LFM3-1.7B-DFlash2-GGUF`, or the `LFM3-VL-2B` equivalents) and converts them into `models/` in roughly one minute. An iOS test app (`ios/`) ships in the same repository for iPhone 17/18 hardware running iOS 27+.

### Four practical limits to check before adopting LFM3-DFlash2

Just as [MiniCPM5-15B-A2.5B's local deployment audit](/tutorials/minicpm5-15b-a2-5b-benchmarks/) and [Inkling 2 Mini's Mac setup requirements](/tutorials/inkling-2-mini-ollama/) showed that small-model benchmarks often mask runtime constraints, LFM3-DFlash2 comes with four concrete boundaries at launch:

1. **Hard Apple Silicon floor (`MTLGPUFamilyApple10`):** `lfm3-metal` compiles directly against Metal 4's per-core Neural Accelerators introduced in A19 and M5. Developers on M1, M2, M3, or M4 Macs cannot run `lfm3-metal` and must either wait for general backend support or evaluate other local open-weight options such as [Mistral 5 Nano](/tutorials/mistral-5-nano-benchmarks/) or LFM3 without DFlash2.
2. **No public inference engine support yet:** Both Hugging Face model cards state explicitly that "support in public inference engines is not available yet." Even though upstream `z-lab/dflash` supports DFlash 2 inside SGLang, vLLM, oMLX, and llama.cpp for Qwen3.8 and GLM 5.3, Liquid AI's tri-hybrid LFM3 backbone plus tree-verification native checkpoint format has not yet landed in those engines.
3. **Closed Android / Snapdragon NPU runtime:** While the Galaxy S26 Ultra 4.5× benchmark is the release's marquee mobile result, only the Apple silicon reference engine (`lfm3-metal`) is open source on GitHub. Deploying on Snapdragon 8 Elite Gen 5 Hexagon NPUs requires Liquid AI's proprietary on-device runtime.
4. **Custom license:** All LFM3 base models and DFlash2/DSpark drafters use the **LFM Open License v1.0** (`lfm1.0`) rather than Apache-2.0 or MIT; commercial edge integrators should review its revenue and distribution terms before bundling weights in production apps.

## References {#references}

1. Liquid AI, ["LFM3-DFlash2: Hardware-Aware Draft Trees for Edge Devices"](https://www.liquid.ai/blog/lfm3-dflash2), Liquid AI Blog, December 21, 2026.
2. Liquid AI, ["Up to 4.5x faster LFM3 on laptops and phones with DFlash2 drafters"](https://huggingface.co/blog/LiquidAI/lfm3-dflash2), Hugging Face Blog, December 21, 2026.
3. Liquid AI, [`LiquidAI/LFM3-1.7B-DFlash2`](https://huggingface.co/LiquidAI/LFM3-1.7B-DFlash2) and [`LiquidAI/LFM3-VL-2B-DFlash2`](https://huggingface.co/LiquidAI/LFM3-VL-2B-DFlash2) model cards & `config.json`, Hugging Face, December 21, 2026.
4. Liquid AI, [`Liquid4All/lfm3-metal`](https://github.com/Liquid4All/lfm3-metal) — Metal 4 inference engine for LFM3 with DFlash2 tree verification, GitHub, December 2026.
5. Mayank Agarwal et al. (Liquid AI), ["LFM3 Technical Report"](https://arxiv.org/abs/2612.00514), arXiv:2612.00514, November 30, 2026.

