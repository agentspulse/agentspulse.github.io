---
layout: article-sky
article_variant: research-review
lang: en
title: "World Action Model vs VLA: Controlled Benchmarks Across 114 Robot Tasks"
seo_title: "World Action Model vs VLA: Controlled 114-Task Benchmark"
description: "World action model vs VLA under matched 638M action experts: W-WAM wins 62 of 114 tasks, widens its perturbation lead, and loses without video supervision."
keywords: "world action model vs vla, fast wam, fast wam joint, vision language action, vision language action model architecture, W-WAM, Q-VLA, LIBERO-Plus, RoboCasa"
tags: [robotics, world-models, vla, embodied-ai, benchmarks]
categories: [frontier-research]
permalink: /tutorials/world-action-model-vs-vla/
thumbnail: "/images/world-action-model-vs-vla/cover.png"
og_image: "/images/world-action-model-vs-vla/cover.png"
date: 2026-12-27
last_modified_at: 2026-12-27
author_name: "AgentsPulse Editorial Team"
cover_alt: "Side-by-side architecture and benchmark overview of Q-VLA (Qwen3-VL-8B plus 638M action expert) versus W-WAM (Wan2.2 DiT 5B with frozen 5.7B UMT5 encoder plus 638M action expert), showing W-WAM leading on standard LIBERO, RoboTwin, RoboCasa, and real-world Franka tasks as well as LIBERO-Plus, LIBERO-Pro, and real-world distractor evaluations"
cover_width: 1920
cover_height: 695
zoomable_images: true
review_eyebrow: "Controlled robotics benchmark"
research_scope: "Controlled comparison preprint (arXiv:2612.41454v1, December 24, 2026) including Appendices A–D, official JAX repository iPPLab/WAM-vs-VLA, and Hugging Face checkpoint index, all inspected December 27, 2026"
scope_note: "This December 24, 2026 preprint has no independent third-party reproduction yet. Every benchmark score and latency measurement comes from the authors' own experiments on one backbone pair (Wan2.2-TI2V-5B versus Qwen3-VL-8B), and real-robot checkpoints and demonstrations are not publicly released."
dek: "Hold the action expert, demonstrations, and schedule constant: a Wan2.2-based world action model wins 62 of 114 robot tasks against a Qwen3-VL-based VLA, widens its lead under perturbations, and falls behind in all six ablations once training-time video supervision is removed."
key_takeaways:
  - "With an identical, independently trained 638M-parameter flow-matching action expert and matched demonstrations, W-WAM (Wan2.2-TI2V-5B + frozen 5.68B UMT5-XXL) beats Q-VLA (Qwen3-VL-8B) on 62 of 114 tasks across LIBERO, RoboTwin 2.0, and RoboCasa, with 20 ties and 32 losses."
  - "Under distribution shifts with zero extra training, W-WAM's overall lead expands from 1.05 percentage points on standard LIBERO to 6.43 points on LIBERO-Plus (71.05% vs. 64.62%) and 9.08 points on LIBERO-Pro (43.55% vs. 34.47%), although Q-VLA dominates 1× background changes (79.37% vs. 39.41%) until 12 varied demos per task are added."
  - "On a physical Franka Research 3 arm, W-WAM finishes 78% of standard trials versus 72% for Q-VLA and 40.0% versus 26.7% with distractors, while Q-VLA leads on block stacking and cylinder insertion and runs faster per 32-step chunk (63.64 ms vs. 80.06 ms on an RTX 5090)."
  - "Training-time video supervision drives the win: removing the future-frame flow-matching loss drops W-WAM by 10.65–16.00 percentage points and puts it behind Q-VLA in all six tested settings."
  - "Generating future video at inference (W-WAM-Joint) adds 0.50–4.67 points over standard W-WAM, at 4.8× higher latency (399.91 ms vs. 83.25 ms per chunk)."
article_toc:
  - id: "wam-vs-vla-architecture"
    label: "Matched 638M MoT Setup"
  - id: "standard-benchmarks"
    label: "114 Standard Tasks"
  - id: "perturbation-benchmarks"
    label: "LIBERO-Plus and Pro"
  - id: "real-robot-results"
    label: "Real Franka and Latency"
  - id: "data-scaling"
    label: "Data Scaling Split"
  - id: "video-supervision-ablation"
    label: "Video Supervision vs Joint"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/physical-agents-world-action-models/"
    title: "From VLA Policies to World Action Models"
    description: "Broader framing of why physical agents pair video prediction with action generation."
  - url: "/tutorials/world-action-model-architecture/"
    title: "World Action Model Architecture: 72 Attention Heads"
    description: "Inside joint-attention WAMs: how 24 Next-Interaction and 48 Motion heads steer grasps."
  - url: "/tutorials/libero-benchmark-results/"
    title: "LIBERO Benchmark Results: Why 98% Stopped Ranking VLAs"
    description: "Why standard LIBERO saturates and how LIBERO-Plus separates robot policies."
---

Hold the action head, training data, and optimizer schedule constant, and a world action model vs VLA comparison stops looking like a tie. In a controlled study posted on December 24, 2026 by researchers at Peking University, Southern University of Science and Technology, and the National University of Singapore ([arXiv:2612.41454](https://arxiv.org/abs/2612.41454)), a video-backbone world action model (**W-WAM**) wins **62 of 114** simulated manipulation tasks against a vision-language-action model (**Q-VLA**), with 20 ties and 32 losses. Remove W-WAM's future-video training loss while keeping its pretrained video backbone intact, and the ranking flips completely: W-WAM loses to Q-VLA in all six tested benchmark and data-scale settings.

Published comparisons between vision language action policies and video-based world action models usually mix four variables at once—backbone scale, action-expert architecture, large-scale embodied pretraining, and robot datasets. Ying Wu, Weihao Yu, and colleagues strip those confounds away by training both paradigms from general-purpose pretrained checkpoints with zero extra robot pretraining, then releasing the JAX/Flax NNX codebase, 46 training recipes, and 10 simulation checkpoints on [GitHub](https://github.com/iPPLab/WAM-vs-VLA) and [Hugging Face](https://huggingface.co/ipplab/WAM-vs-VLA). The findings sit alongside our broader [frontier AI research coverage](/) and earlier overview of [world action models for physical agents](/tutorials/physical-agents-world-action-models/).

<img src="/images/world-action-model-vs-vla/cover.png" alt="Side-by-side architecture and benchmark overview of Q-VLA (Qwen3-VL-8B plus 638M action expert) versus W-WAM (Wan2.2 DiT 5B with frozen 5.7B UMT5 encoder plus 638M action expert), showing W-WAM leading on standard LIBERO, RoboTwin, RoboCasa, and real-world Franka tasks as well as LIBERO-Plus, LIBERO-Pro, and real-world distractor evaluations" width="1920" height="695" loading="eager" decoding="async" data-zoomable title="Click to enlarge" />

*Controlled comparison of Q-VLA and W-WAM architectures and aggregate success rates across standard and perturbed evaluations. Figure 1 from Ying Wu et al. (iPPLab/WAM-vs-VLA).*

## World action model vs VLA architecture: matched 638M MoT setup {#wam-vs-vla-architecture}

Both Q-VLA and W-WAM use a mixture-of-transformers (MoT) layout that couples a pretrained backbone to an identical, independently trained 638M-parameter, 30-layer flow-matching action expert, leaving backbone type and training objective as the only changing variables.

| Design dimension | W-WAM | Q-VLA (default M30) |
|---|---|---|
| Pretrained backbone | Wan2.2-TI2V-5B (30 layers, 24 KV heads) + frozen 5.68B UMT5-XXL | Qwen3-VL-8B-Instruct (36 language layers, 8 KV heads via GQA) |
| Additional embodied pretraining | None | None |
| Action expert | 30 layers, 1,024 hidden / 4,096 FFN, 24×128 heads, ≈638M params, random init | Identical 638M design, independent random init |
| Backbone-to-expert interface | 1-to-1 across all 30 Wan layers (current-frame KV only) | Contiguous 30-layer window: layers 4–33 (M30); variants F30 (1–30) and L30 (7–36) |
| Training loss | Action flow matching + future-video flow matching (`L_a + L_v`) | Action flow matching (`L_a`) |
| Standard inference | Predict 32 actions in 10 Euler steps from current observation (no future video) | Predict 32 actions in 10 Euler steps from current observation |

*Matched MoT specifications from Section 3 and Table S1 of arXiv:2612.41454v1.*

In a vision language action model architecture, a multimodal LLM encodes camera images, text instructions, and a projected proprioceptive state token into a prefix, and each action block attends jointly to its paired backbone layer's keys and values plus the noisy 32-step action chunk. Qwen3-VL-8B uses grouped-query attention with 8 KV heads, so Q-VLA repeats each prefix KV head across three of the expert's 24 query heads with no extra learned projection. Because earlier work such as GR00T N1 found intermediate VLM layers outperform final layers for manipulation—a layer sensitivity that also matters in [VLA backbone security analyses](/tutorials/bit-flip-attack-vla/)—the authors test three 30-layer windows on Qwen3-VL's 36 layers: early **F30** (1–30), middle **M30** (4–33, default Q-VLA), and late **L30** (7–36). Action gradients still backpropagate through layers below the window, while layers above it receive none.

W-WAM adapts the **Fast-WAM** design ([arXiv:2603.16666](https://arxiv.org/abs/2603.16666)), which keeps future-frame video prediction as a training target while dropping video generation at test time. To match Q-VLA strictly, the team replaces Fast-WAM's interpolated weight initialization with random initialization and removes the action blocks' direct cross-attention to text and robot state; language and state enter Wan2.2 through its own cross-attention, and the action expert reads that context solely through the current frame's KV pairs. Both models receive identical camera canvases and matched visual token counts, optimize with AdamW (`1e-4` cosine decay to `1e-6`, BF16 attention/FFN with FP32 modulation and residual gates), and execute the same receding-horizon action counts per benchmark. For a look inside which individual attention heads carry grasp and motion signals inside joint-attention WAMs, see our [world action model architecture head-ablation review](/tutorials/world-action-model-architecture/).

<p><strong>Evaluating VLMs alongside robot policies.</strong> Teams benchmarking vision-language models and orchestration agents next to manipulation policies often call several model providers in parallel during data labeling or evaluation; a shared API gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=world-action-model-vs-vla"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> keeps those multi-provider calls under one billing endpoint.</p>

## World action model vs VLA benchmark results on LIBERO, RoboTwin, and RoboCasa {#standard-benchmarks}

Across 114 standard simulation tasks in three benchmark suites, W-WAM posts higher aggregate success than Q-VLA and both of its layer-window variants on every benchmark, winning 62 tasks against default Q-VLA (20 ties, 32 losses), 71 against F30, and 70 against L30.

| Benchmark | Episodes / policy | W-WAM (%) | Q-VLA M30 (%) | Q-VLA F30 (%) | Q-VLA L30 (%) | W-WAM vs. M30 (W / T / L) |
|---|---:|---:|---:|---:|---:|---|
| LIBERO (40 tasks) | 2,000 | **97.30** | 96.25 | 91.75 | 94.95 | 16 / 12 / 12 |
| RoboTwin 2.0 (50 tasks, Clean + Rand) | 10,000 | **91.91** | 89.06 | 89.62 | 89.78 | 30 / 6 / 14 |
| RoboCasa Kitchen-24 (24 tasks, unseen objects) | 1,200 | **60.25** | 57.25 | 55.08 | 57.83 | 16 / 2 / 6 |
| **Total (114 tasks)** | **13,200** | — | — | — | — | **62 / 20 / 32** |

*Standard multi-task simulation results from Tables 1–3 and Figure 2a of arXiv:2612.41454v1.*

<img src="/images/world-action-model-vs-vla/task-outcomes.png" alt="Horizontal stacked bar charts of task-level wins, ties, and losses for W-WAM against Q-VLA M30, F30, and L30 across 114 standard manipulation tasks and across LIBERO-Plus and LIBERO-Pro perturbed tasks" width="1920" height="924" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Task-level win/tie/loss shares for W-WAM versus Q-VLA (M30), F30, and L30 across standard and perturbed benchmarks. Figure 2 from Ying Wu et al. (iPPLab/WAM-vs-VLA).*

The aggregate gap hides sharp differences across task types and VLM layer choices:

- **LIBERO (1,712 demos, 10 epochs, 10 actions executed).** Almost the entire 1.05-point margin comes from **LIBERO-Long** (95.80% vs. 91.20%). On Spatial (97.40% vs. 97.60%), Object (99.40% vs. 99.00%), and Goal (96.60% vs. 97.20%), the two models sit within 0.60 points, and W-WAM wins fewer than half of the 40 individual tasks (16 wins, 12 ties, 12 losses).
- **RoboTwin 2.0 (27,225 training trajectories across Clean and Randomized scenes, 5 epochs, 24 actions executed).** W-WAM leads consistently under both Clean (92.04% vs. 89.16% for M30) and Randomized (91.78% vs. 88.96%) evaluations, beating the strongest VLA variant (L30 at 89.78%) by 2.13 points.
- **RoboCasa Kitchen-24 (2,361 training trajectories, 10 epochs, 16 actions executed, held-out objects across three seen and two unseen kitchen styles).** W-WAM reaches 59.86% on familiar kitchen styles and 60.83% on held-out styles (60.25% overall). Among VLAs, layer choice flips the split: L30 leads familiar styles at 60.83%—even nudging past W-WAM—before dropping to 53.33% on unseen styles, whereas M30 trails on familiar styles (55.69%) and holds up better on unseen styles (59.58%). No single Q-VLA window ranks best across all three benchmarks.

## WAM vs VLA under perturbations: LIBERO-Plus and LIBERO-Pro {#perturbation-benchmarks}

When the exact same LIBERO checkpoints face distribution shifts without further training, W-WAM's overall lead over Q-VLA expands from 1.05 points to 6.43 points on LIBERO-Plus (71.05% vs. 64.62%, winning 29 of 40 tasks) and 9.08 points on LIBERO-Pro (43.55% vs. 34.47%, winning 32 of 40 tasks).

Standard LIBERO has largely saturated near 97–98%, a ceiling we documented in our [LIBERO benchmark results breakdown](/tutorials/libero-benchmark-results/). Evaluating the unadapted checkpoints across 10,030 LIBERO-Plus trials and 10,000 LIBERO-Pro episodes exposes a pronounced category split between the two paradigms.

| Model | Background | Robot state | Camera | Language | Sensor noise | Object layout | Lighting | LIBERO-Plus Overall |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **W-WAM** | 39.41 | 62.45 | **59.29** | **88.87** | 71.02 | **77.84** | **95.97** | **71.05** |
| **Q-VLA (M30)** | **79.37** | **65.16** | 48.03 | 44.70 | 68.89 | 73.18 | 82.57 | 64.62 |
| Q-VLA (F30) | 70.45 | 58.06 | 40.65 | 31.16 | 70.33 | 67.74 | 81.00 | 58.53 |
| Q-VLA (L30) | 68.77 | 55.35 | 53.60 | 39.75 | **72.08** | 74.69 | 80.39 | 62.58 |
| *π0.5 (external ref.)* | *95.63* | *77.16* | *70.61* | *86.27* | *87.07* | *86.49* | *96.32* | *84.68* |
| *Fast-WAM (external ref.)* | *58.64* | *66.39* | *40.03* | *66.88* | *64.08* | *76.20* | *90.72* | *65.32* |

*LIBERO-Plus success rates (%) from Table 4 of arXiv:2612.41454v1. External references use their own pretraining and adapters.*

Two opposite forces create W-WAM's 645-trial overall lead on LIBERO-Plus (7,126 vs. 6,481 successes):

- **Language rephrasing favors W-WAM heavily.** W-WAM solves 1,366 of 1,537 language-perturbed trials (88.87%) against 687 for Q-VLA (44.70%), a +679-trial swing. Across all five W-WAM variants tested in Section 5.4, every W-WAM model beats all three Q-VLA windows on language changes. Architecturally, W-WAM keeps its 5.68B UMT5-XXL text encoder frozen during robot training, whereas Q-VLA updates its vision-language backbone jointly with the action expert.
- **Background shifts favor Q-VLA at 1× data.** On LIBERO-Plus backgrounds, Q-VLA succeeds on 79.37% of trials against W-WAM's 39.41% (+430 trials for Q-VLA). Even the strongest W-WAM variant trained only on original LIBERO (60.87%) stays below the weakest Q-VLA window (68.77%). Across the six non-language categories combined, Q-VLA actually completes 34 more trials than W-WAM (5,794 vs. 5,760).

On **LIBERO-Pro**, W-WAM leads on Object appearance (79.00% vs. 69.60%), Language (92.85% vs. 63.70%, accounting for 583 of its 908 extra successes), and Environment (22.80% vs. 18.40%). Both zero-embodied-pretraining policies collapse on object-position **Swap** (3.50% vs. 0.75%) and stay near 20% on **Task** goal modifications (19.60% vs. 19.90%). The externally pretrained **π0.5** checkpoint reaches 84.68% on LIBERO-Plus and 58.52% on LIBERO-Pro (including 31.20% on Swap), showing how far large-scale embodied pretraining still sits ahead of both zero-robot-pretraining baselines.

## Real-world Franka robot results and RTX 5090 latency {#real-robot-results}

On a physical Franka Research 3 arm trained on 1,000 demonstrations across four manipulation tasks, W-WAM completes 78 of 100 standard trials versus 72 for Q-VLA and 40.0% versus 26.7% with workspace distractors, while Q-VLA wins the two precision tasks and runs 16.4 ms faster per 32-step action chunk.

| Franka evaluation | Trials / policy | W-WAM (%) | Q-VLA (%) | π0.5 (external ref., %) |
|---|---:|---:|---:|---:|
| Stand flipping (standard) | 25 | **100** (25/25) | 64 (16/25) | 84 (21/25) |
| Produce into basket (standard) | 25 | **92** (23/25) | 80 (20/25) | 100 (25/25) |
| Block stacking (standard) | 25 | 68 (17/25) | **76** (19/25) | 100 (25/25) |
| Cylinder insertion (standard) | 25 | 52 (13/25) | **68** (17/25) | 88 (22/25) |
| **Standard overall** | **100** | **78.0** | **72.0** | *93.0* |
| Irrelevant distractors (pick / full) | 40 | **85.0 / 57.5** | 65.0 / 32.5 | *97.5 / 87.5* |
| Visually similar distractors (pick / full) | 40 | **75.0 / 37.5** | 60.0 / 30.0 | *67.5 / 52.5* |
| Task-related distractors (pick / full) | 40 | **60.0 / 25.0** | 45.0 / 17.5 | *77.5 / 65.0* |
| **Distractors overall (pick / full)** | **120** | **73.3 / 40.0** | **56.7 / 26.7** | *80.8 / 68.3* |

*Physical Franka Research 3 results (30,000-step checkpoints) from Tables 6 and 7 of arXiv:2612.41454v1.*

Each policy wins two of the four standard tasks: W-WAM sweeps stand flipping (100% vs. 64%) and leads produce placement (92% vs. 80%), whereas Q-VLA leads tight-tolerance block stacking (76% vs. 68%) and cylinder insertion (68% vs. 52%). Under clutter, W-WAM maintains higher pickup and full-completion rates across all three distractor categories—most sharply with irrelevant objects (57.5% vs. 32.5% full completion). When distractors come from other trained tasks, both policies frequently reach for the wrong familiar object (such as lifting a stacking block instead of produce) and drop to 25.0% and 17.5% full completion, mirroring the contact and off-nominal failure modes seen in our review of [robot world model failure modes](/tutorials/robot-world-model-simulated-failures/).

For latency, synchronous closed-loop execution on an **RTX 5090** (after JAX compilation and warm-up, executing 16 of 32 predicted actions at 30 Hz before replanning) averages **63.64 ms** per chunk for Q-VLA, **80.06 ms** for W-WAM, and **64.53 ms** for π0.5. Wall-clock task completion depends on total replan requests as well as per-chunk latency: Q-VLA finishes faster on stand flipping and block stacking, while W-WAM needs fewer requests and finishes sooner on produce placement and cylinder insertion.

## WAM vs VLA data scaling: fixed budget and more demonstrations {#data-scaling}

Scaling demonstrations widens the gap in W-WAM's favor under both fixed compute budgets and fixed epoch counts: on RoboCasa at 4×–5× data, W-WAM climbs monotonically to 66.75% while Q-VLA peaks early and declines, and on LIBERO-Plus adding just 12 varied demos per task reverses W-WAM's background weakness.

<img src="/images/world-action-model-vs-vla/robocasa-data-scaling.png" alt="Two-panel plot of RoboCasa scaling under a fixed training budget (scale times epochs equals 20): panel (a) shows W-WAM rising from 49.33% at 1x to 66.75% at 5x while Q-VLA drops to 51.50% at 4x and L30 drops to 55.58% at 5x; panel (b) shows W-WAM task wins against L30 climbing from 10/24 at 1x to 19/24 at 5x" width="1580" height="518" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*RoboCasa success rates and task wins under a fixed trajectory-presentation budget (`scale × epochs = 20`). Figure 5 from Ying Wu et al. (arXiv:2612.41454v1).*

Under a **fixed training budget on RoboCasa** (`scale × epochs = 20`, holding 1,199 human demonstrations as 1× and adding MimicGen trajectories up to 5×), the two paradigms diverge sharply:

| Data scale | Epochs | W-WAM overall (seen / unseen) | Q-VLA M30 overall (seen / unseen) | Q-VLA L30 overall (seen / unseen) | W-WAM vs. L30 (W / T / L) |
|---|---:|---:|---:|---:|---|
| 1× (~50 demos/task) | 20 | 49.33% (51.11 / 46.67) | 47.00% (46.25 / 48.13) | **51.08%** (52.50 / 48.96) | 10 / 3 / 11 |
| 2× (~100 demos/task) | 10 | **60.25%** (59.86 / 60.83) | 57.25% (55.69 / 59.58) | 57.83% (60.83 / 53.33) | 13 / 4 / 7 |
| 4× (~200 demos/task) | 5 | **64.92%** (65.14 / 64.58) | 51.50% (50.56 / 52.92) | 58.75% (58.33 / 59.38) | 17 / 1 / 6 |
| 5× (~250 demos/task) | 4 | **66.75%** (66.94 / 66.46) | — | 55.58% (52.92 / 59.58) | 19 / 0 / 5 |

*RoboCasa fixed-budget scaling across 24 tasks (1,200 trials per policy) from Table 8 and Figure 5 of arXiv:2612.41454v1.*

At 1× human-only data (20 epochs), Q-VLA (L30) actually edges out W-WAM (51.08% vs. 49.33%). Once demonstrations double to 2×, W-WAM moves ahead and keeps climbing on both seen and unseen kitchen styles even as epoch count shrinks to 4. By contrast, fewer passes over a larger pool hurt Q-VLA on familiar kitchens: L30 drops from 60.83% on seen styles at 2× down to 52.92% at 5×, widening W-WAM's overall lead to 11.17 points and 19 of 24 task wins.

Under a **fixed 10-epoch schedule on LIBERO-Plus**, adding 12 visually varied demonstrations per task (1.25×, drawn equally from environment, camera pose, and sensor noise subsets) lifts W-WAM from 71.05% to **86.23%** and Q-VLA from 64.62% to **74.69%**. W-WAM's background score jumps from 39.41% to **93.68%**, overtaking Q-VLA's 88.75% and putting W-WAM ahead in all seven LIBERO-Plus categories. At 2× (+51 demos/task), W-WAM reaches **87.79%** versus **75.25%** for Q-VLA (+12.53 points, winning 38 of 40 tasks), while Q-VLA degrades monotonically on robot-state perturbations (65.16% down to 54.58%). Extra demonstrations also beat extra epochs at matched optimizer updates: 10 epochs at 2× (48,380 updates) beats 14 epochs at 1.5× (47,978 updates) for both W-WAM (87.79% vs. 85.73%) and Q-VLA (75.25% vs. 74.20%).

## Video supervision vs Fast-WAM Joint inference: what drives the WAM lead {#video-supervision-ablation}

Training-time video supervision accounts for W-WAM's entire advantage over Q-VLA: removing the future-frame flow-matching loss drops W-WAM by 10.65 to 16.00 percentage points and puts it behind Q-VLA in all six tested settings, while adding **Fast-WAM Joint** inference (attending to generated future video tokens at test time) buys another 0.50 to 4.67 points at 4.8× the latency.

<img src="/images/world-action-model-vs-vla/video-supervision-ablation.png" alt="Matched-schedule dot plot across six benchmark and data-scale settings (LIBERO, LIBERO-Plus 1x and 1.5x, LIBERO-Pro, RoboCasa 1x and 2x) showing consistent ranking: W-WAM without video co-training (w/o VCT) trails Q-VLA in all six settings, while training-only video supervision (W-WAM Main) jumps ahead of Q-VLA and W-WAM-Joint adds a smaller margin" width="1580" height="772" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Matched-schedule ablations separating pretrained video backbone (`w/o VCT`), training-only video supervision (`Main`), and inference-time joint video-action generation (`Joint`). Figure 7 from Ying Wu et al. (arXiv:2612.41454v1).*

| Setting | W-WAM Joint (%) | W-WAM Standard (%) | Q-VLA M30 (%) | W-WAM w/o VCT (%) | Video-loss gain (pp) |
|---|---:|---:|---:|---:|---:|
| LIBERO (original) | **98.30** | 97.30 | 96.25 | 86.65 | +10.65 |
| LIBERO-Plus (1×) | **73.00** | 71.05 | 64.62 | 58.53 | +12.52 |
| LIBERO-Plus (1.5×) | **90.31** | 87.17 | 75.07 | 73.04 | +14.13 |
| LIBERO-Pro (original) | **46.22** | 43.55 | 34.47 | 30.04 | +13.51 |
| RoboCasa (1× human) | **54.00** | 49.33 | 47.00 | 38.58 | +10.75 |
| RoboCasa (2× human + gen) | **60.75** | 60.25 | 57.25 | 44.25 | +16.00 |

*Six-setting video supervision and future-token ablation from Section 5.2 and Figure 7 of arXiv:2612.41454v1.*

The ordering **`W-WAM Joint > W-WAM Standard > Q-VLA (M30) > W-WAM w/o VCT`** holds in all six rows. Starting from a pretrained Wan2.2 video model alone (`w/o VCT`) leaves W-WAM worse than Q-VLA everywhere—even on standard LIBERO, where its Long-suite score plunges from 95.80% to 65.20%. Because standard W-WAM keeps the current frame clean and lets future-frame tokens attend back to it during training, the future-video loss reshapes the current-frame representation read by the action expert at zero inference-time latency penalty (83.25 ms vs. 83.11 ms on an RTX 5090). This echoes why other recent robot policies, such as [video-supervised navigation VLAs](/tutorials/navigation-vla-gear-nav/), extract dense physical supervision from video trajectories during training without paying for online video rollouts.

| Policy (LIBERO-Plus 1.5×) | Success (%) | Mean latency / 32-action chunk (RTX 5090) | Relative latency |
|---|---:|---:|---:|
| Q-VLA (M30) | 75.07 | **67.57 ms** | 0.81× |
| W-WAM w/o VCT | 73.04 | 83.11 ms | 1.00× |
| W-WAM (Standard, train-only video) | 87.17 | 83.25 ms | 1.00× |
| W-WAM-Joint (train + inference video) | **90.31** | 399.91 ms | 4.80× |

*Offline single-sample inference latency over 200 calls on an RTX 5090 after JAX warm-up, from Table 11 of arXiv:2612.41454v1.*

Two secondary ablations in Section 5.3 narrow what matters inside the action expert itself:

- **Interpolated Wan weight initialization hurts transfer.** Initializing the 638M expert from interpolated Wan2.2 weights instead of random weights drops scores on LIBERO (95.65% vs. 97.30%), LIBERO-Plus (67.85% vs. 71.05%), and LIBERO-Pro (36.69% vs. 43.55%), trading higher 1× background accuracy (60.87%) for a nearly 20-point drop on language (69.49%).
- **Direct text/state cross-attention fades with data.** Adding Fast-WAM's direct text and state cross-attention into the action blocks boosts LIBERO-Plus at 1× (75.31% vs. 71.05%), yet once 12 varied demos per task are added at 1.25×, the gap vanishes (86.34% vs. 86.23%).

For robotics teams picking a policy architecture today, the controlled numbers draw a practical line: if you can afford to collect modest visual diversity (even a dozen varied trajectories per task) and have enough training compute for a video diffusion backbone, **training-only video supervision (`Standard W-WAM`) captures most of the WAM accuracy and scaling advantage while staying within ~16 ms of a VLM-backed VLA at inference**. Reserve `W-WAM-Joint` for slow, high-stakes manipulation where a 400 ms replanning cycle is acceptable, and expect a VLA backbone to remain competitive when training data is tiny (1× human demos), scene backgrounds shift without visual data augmentation, or tight-tolerance insertion matters more than language robustness.

## References {#references}

1. Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo, Junyi Hu, Weijia Wu, Zhenxiong Tan, and Weihao Yu. *WAM Beats VLA on Most Tasks in a Controlled Comparison*. arXiv:2612.41454v1, December 24, 2026. [https://arxiv.org/abs/2612.41454](https://arxiv.org/abs/2612.41454)
2. iPPLab. *WAM-vs-VLA: JAX/Flax NNX training recipes and closed-loop simulation clients* (MIT License). GitHub, December 2026. [https://github.com/iPPLab/WAM-vs-VLA](https://github.com/iPPLab/WAM-vs-VLA)
3. iPPLab. *WAM-vs-VLA Simulation Checkpoints* (10 released policies). Hugging Face, December 2026. [https://huggingface.co/ipplab/WAM-vs-VLA](https://huggingface.co/ipplab/WAM-vs-VLA)
4. T. Yuan, Z. Dong, Y. Liu, and H. Zhao. *Fast-WAM: Do World Action Models Need Test-time Future Imagination?* arXiv:2603.16666, 2026. [https://arxiv.org/abs/2603.16666](https://arxiv.org/abs/2603.16666)
5. Wan-Video. *Wan2.2 Open and Advanced Large-Scale Video Generative Models*. GitHub. [https://github.com/Wan-Video/Wan2.2](https://github.com/Wan-Video/Wan2.2)
