---
layout: article-sky
article_variant: research-review
lang: en
title: "Streaming 3D Reconstruction With Uspace: StreamLink, Benchmarks & Limits"
seo_title: "Streaming 3D Reconstruction: Uspace StreamLink & Benchmarks"
description: "How Uspace unifies streaming 3D reconstruction and MLLM spatial reasoning via StreamLink—plus CUDA-graph latency, ETH3D pose limits, and license caveats."
keywords: "streaming 3d reconstruction, online 3d reconstruction, mllm spatial reasoning, 3d reconstruction, uspace, streamlink"
tags: [multimodal-ai, 3d-reconstruction, spatial-reasoning, video-llm, streaming-inference, qwen3-5]
categories: [frontier-research]
permalink: /tutorials/streaming-3d-reconstruction-uspace/
thumbnail: "/images/streaming-3d-reconstruction-uspace/cover.jpg"
og_image: "/images/streaming-3d-reconstruction-uspace/cover.jpg"
date: 2026-12-27
last_modified_at: 2026-12-27
author_name: "AgentsPulse Editorial Team"
cover_alt: "Uspace overview showing a live video stream and timed spatial questions producing per-frame depth maps, camera poses, online 3D point clouds, and a six-axis radar chart comparing Uspace-4B against geometry-outputting MLLMs"
cover_width: 1600
cover_height: 534
zoomable_images: true
review_eyebrow: "Native multimodal streaming geometry"
research_scope: "Uspace paper (arXiv:2612.41456v1, Dec 24, 2026, 21 pp., Huazhong University of Science and Technology & SeerRay-Lab, Xiaomi) · H-EmbodVis/Uspace GitHub repository, docs/INFERENCE.md, THIRD_PARTY_NOTICES.md, and Hugging Face 4B/9B checkpoints live check (Dec 27, 2026)"
scope_note: "Written December 27, 2026. All geometry, spatial QA, ablation, and NVIDIA H100 latency measurements come from Yiran Guan et al. (arXiv:2612.41456v1) and the official repository documentation; no independent third-party replication exists yet. GitHub code, Hugging Face merged weights, and third-party license notices were verified directly on December 27, 2026."
dek: "Uspace adds 0.31B geometry parameters (StreamLink plus depth, camera, and scale heads) to Qwen3.5-4B/9B so one causal MLLM handles streaming 3D reconstruction and spatial question answering—matching CUT3R on Co3Dv2 pose (75.80 AUC@30), reaching 74.2 on VSI-Bench and 96.1% timing accuracy on Stream3D-Bench. Inspecting the ablations, inference docs, and license file exposes three practical boundaries: StreamLink drives video depth (−12% AbsRel) rather than pose, the 33 ms H100 figure depends on CUDA graphs (eager execution takes 84–90 ms), and the Apache-2.0 repo bundles a CC BY-NC 4.0 VGGT camera head."
key_takeaways:
  - "With 0.31B added geometry parameters instead of Stream3D-VLM's frozen 1.2B StreamVGGT sidecar, Uspace-4B matches dedicated streaming reconstructors on Co3Dv2 camera pose (75.80 AUC@30 vs CUT3R 75.35 and StreamVGGT 75.26), beats CUT3R on KITTI video depth (0.077 vs 0.111 AbsRel) and unaligned metric ScanNet ATE (0.077 m vs 0.121 m), and leads every compared spatial MLLM on VSI-Bench (74.2), OST-Bench (65.9), and Stream3D-Bench (67.5, 96.1% answer-timing accuracy)."
  - "The paper's own ablations separate where the gains actually come from: freezing either the ViT or the LLM hurts multi-frame geometry (Co3Dv2 drops 73.8 → 61.5 with frozen ViT; Sintel RPE_r rises 1.431 → 2.402 with frozen LLM), whereas adding full StreamLink cuts Sintel video depth error 12% (0.366 → 0.322 AbsRel) while leaving Co3Dv2 pose nearly flat (74.0 → 74.4). Fine-tuning on language without ongoing geometry supervision wipes out learned 3D pose (Co3Dv2 collapses to 1.6)."
  - "Per-frame latency of 31–40 ms on one NVIDIA H100 (32 to 360 streamed frames, 11–14 GiB peak VRAM) requires CUDA graphs (graph=True) plus flash-attn and liger-kernel in turn layout; eager execution with fast=True runs at 84–90 ms per frame (~2.7x slower), graph capture pauses ~0.3 s every 8,192 tokens (~32 frames), and decoding/preprocessing sit outside the reported timer."
  - "Full code and self-contained merged weights (Catalan258/Uspace-4B and Uspace-9B) are live on GitHub and Hugging Face as of December 27, 2026, yet commercial teams must inspect THIRD_PARTY_NOTICES.md: the root code is Apache-2.0, while model/vggt_imports/ (the VGGT camera head) carries CC BY-NC 4.0 and eval/geometry/g2vlm_overlay/ carries CC BY-NC-SA 4.0."
article_toc:
  - id: "streaming-3d-reconstruction-architecture"
    label: "Uspace & StreamLink Architecture"
  - id: "online-3d-reconstruction-benchmarks"
    label: "Online 3D Reconstruction Benchmarks"
  - id: "mllm-spatial-reasoning-benchmarks"
    label: "MLLM Spatial Reasoning & 4B vs 9B"
  - id: "uspace-streaming-latency-vram"
    label: "Latency: CUDA Graphs vs Eager"
  - id: "uspace-failure-cases-limits"
    label: "ETH3D Pose Limits & License Catch"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/streaming-video-reasoning-streamfork/"
    title: "Streaming Video Reasoning With StreamFork"
    description: "How bounded Ring KV caches and 0-decode monitors cut waiting latency in proactive streaming video assistants."
  - url: "/tutorials/megakernel-vs-cuda-graphs/"
    title: "Megakernel vs CUDA Graphs + PDL"
    description: "Why host kernel-launch overhead dominates small-batch GPU inference and how CUDA graphs eliminate it."
  - url: "/tutorials/camera-controlled-video-generation/"
    title: "Camera-Controlled Video Generation"
    description: "Comparing explicit camera parameters, depth warps, and anchor geometry in multi-view video models."
---

**Streaming 3D reconstruction** and spatial question answering have historically forced embodied AI stacks to run two separate networks on every incoming video frame: a dedicated reconstructor for depth and camera pose, and a multimodal LLM for language reasoning. In their December 24, 2026 paper *One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction* ([arXiv:2612.41456](https://arxiv.org/abs/2612.41456)), researchers from Huazhong University of Science and Technology and Xiaomi's SeerRay-Lab drop the external 3D backbone altogether. Their model, **Uspace**, adds **0.31B** geometry parameters to `Qwen3.5-4B` (or `Qwen3.5-9B`) and decodes per-frame dense depth, metric scale, camera pose, and streaming dialogue decisions directly from the LLM's own causal hidden states.

Checking the paper's ablations alongside the live [H-EmbodVis/Uspace repository](https://github.com/H-EmbodVis/Uspace) and self-contained Hugging Face checkpoints (`Catalan258/Uspace-4B` and `Catalan258/Uspace-9B`, both verified live on December 27, 2026) turns up three engineering constraints absent from the abstract. First, the headline **33 ms** per-frame latency on one NVIDIA H100 requires CUDA graph replay (`graph=True`) with `flash-attn` and `liger-kernel`; running the exact same weights eagerly (`fast=True`) takes **84–90 ms** per frame. Second, **StreamLink**—the early cross-frame vision module—cuts Sintel video depth error by **12%** while barely moving Co3Dv2 camera pose (**74.0 → 74.4** AUC@30), meaning joint ViT-plus-LLM training does the heavy lifting for pose. Third, while original Uspace code carries an Apache-2.0 license, the bundled VGGT camera head (`model/vggt_imports/`) is licensed under **CC BY-NC 4.0**, blocking drop-in commercial redistribution without replacing that module.

| Dimension | Dedicated Streaming 3D (`CUT3R` / `StreamVGGT`) | External-3D VLM (`Stream3D-VLM-4B`) | Native Unified MLLM (`Uspace-4B`) |
|---|---|---|---|
| Architecture | Causal 3D reconstructor only (no language) | LLM + frozen **1.2B** StreamVGGT sidecar | `Qwen3.5-4B` + **0.31B** StreamLink & heads |
| Per-frame 3D outputs | Depth + camera pose | Internal 3D features only | Metric depth, camera-to-world pose, scale, `cloud.ply`/`scene.glb` |
| Co3Dv2 camera pose (AUC@30) | 75.35 (`CUT3R`) / 75.26 (`StreamVGGT`) | — | **75.80** (`Uspace-9B`: 74.78) |
| KITTI video depth (AbsRel ↓ / δ₁ ↑) | 0.111 / 0.883 (`CUT3R`) · 0.164 / 0.720 (`StreamVGGT`) | — | **0.077 / 0.944** (`Uspace-9B`: **0.076** / 0.941) |
| VSI-Bench (32 frames, 5,130 Q) | — | 50.7 | **74.2** (base `Qwen3.5-4B`: 54.4) |
| Stream3D-Bench Avg / Timing Acc. | — | 56.6 / 68.5% | **67.5 / 96.1%** |
| H100 latency at 90 frames (batch 1) | 28 ms (`CUT3R`, 4 GiB) | 152 ms (11 GiB) | **33 ms** (`graph=True`, 11 GiB) · **90 ms** (eager) |

## Streaming 3D reconstruction architecture: how Uspace and StreamLink work {#streaming-3d-reconstruction-architecture}

Uspace runs **streaming 3D reconstruction** and spatial dialogue inside one causal `Qwen3.5` pass: **StreamLink** links `16×16` patches across frames before `2×2` merging, and three heads decode depth, camera pose, and scale from LLM hidden states.

Standard multimodal LLMs break online 3D correspondence before the language model ever sees a token. Their vision encoders process every video frame in isolation, merge consecutive frames into temporal pairs, and run a `2×2` spatial merger so each visual token entering the LLM already spans a coarse `32×32`-pixel patch. Uspace changes that pipeline in four concrete places while keeping the underlying `Qwen3.5` hybrid architecture (interleaved full-attention and Gated DeltaNet linear-attention layers) intact:

<img src="/images/streaming-3d-reconstruction-uspace/uspace-streamlink-architecture.webp" alt="Uspace architecture diagram showing Vision Encoder feeding StreamLink with a Geometric KV Cache of anchor frame, sliding window of recent frames, and camera tokens before the Patch Merger, followed by Qwen3.5 LLM processing visual, camera query, and dialogue tokens to drive Depth, Camera and Scale, and LM heads" width="1600" height="448" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Uspace single-pass streaming architecture: StreamLink adds 4 cross-frame transformer blocks inside the vision encoder before patch merging, while Qwen3.5 processes each frame's visual tokens (blue), learnable `<camera>` query (orange), and interleaved dialogue turns (grey) causally to decode depth, pose, scale, and answers. Source: Uspace paper (arXiv:2612.41456), Figure 2 (p. 3).*

1. **Single-frame encoding with learnable `<camera>` queries.** Every incoming frame `I_t` (resized to at most `512×512` pixels) is encoded on its own—repeated to fill Qwen3.5's two-frame temporal patch slot—so visual tokens `v_t` are available immediately without waiting for frame `t+1`. Right after `v_t`, Uspace appends a learnable `<camera>` token `c_t` (one embedding for frame 1 to establish the world origin, and one shared embedding for all subsequent frames), followed by optional dialogue tokens `d_t`.
2. **StreamLink at `16×16` patch resolution (`55M` parameters).** Inserted between the last ViT block and the `2×2` merger, StreamLink copies the final four blocks of the vision encoder (blocks 20–23 at width 1024 in `Uspace-4B`; blocks 23–26 at width 1152 in `Uspace-9B`). Each frame's patches `P_t` and a StreamLink camera token `q_t` attend causally to a geometric KV cache holding three sets of keys: the **anchor frame** `P_1` (pinning global coordinates like an attention sink), a **sliding window** of the `W = 8` most recent frames, and **camera memory** `{q_1..q_t}` across the entire trajectory. Learnable key role offsets identify anchor, window age, and camera memory without custom attention masks so fused attention kernels stay active. Outputs enter the main path through zero-initialized linear layers `Z` and `Z_c`, leaving the pretrained MLLM unchanged at step 0, while a training-only auxiliary pose MLP supervises `q_t` with weight `λ_aux = 0.3`.
3. **Hidden-state geometry heads (`257M` parameters).** A **35M-parameter DPT depth head** reads visual token hidden states from full-attention layers 8, 16, 24, and the final LLM layer. A **221M-parameter VGGT-style causal camera head** projects `<camera>`'s final hidden state (from 2560-d in 4B or 4096-d in 9B to 2048-d) through a 4-layer causal transformer trunk with iterative refinement to output a 9-d pose (translation, unit quaternion, and vertical/horizontal field of view)—explicit camera geometry closely related to the parameter-versus-depth tradeoffs examined in [camera-controlled video generation](/tutorials/camera-controlled-video-generation/). A **1M-parameter scale head** regresses `log s_t` toward the first frame's mean valid depth `σ_0` (capped at 50 m) so every frame converts cleanly to meters without seeing future frames.
4. **Three-token streaming dialogue control.** Each assistant turn opens with one of three reserved vocabulary tokens—`<silence>` when no question is pending, `<standby>` while waiting for visual evidence, and `<response>` when enough frames have arrived to answer—trained with inverse-frequency focal loss (`γ = 2`). Unlike [StreamFork's dual-system monitor and responder split](/tutorials/streaming-video-reasoning-streamfork/), Uspace runs waiting, reconstruction, and answering inside one unified set of weights.

### StreamLink ablation: why video depth gains 12% while pose stays flat {#streamlink-ablation}

Isolating the vision encoder, LLM, and StreamLink across Tables 3 and 4 of the paper shows a sharper division of labor than the headline pitch implies: **jointly training both ViT and LLM builds camera pose**, whereas **StreamLink primarily sharpens temporal depth consistency**.

| Ablation Variant (Geometry-Only Checkpoints) | Co3Dv2 Pose (AUC@30 ↑) | Sintel Pose (RPE_r ↓) | Sintel Video Depth (AbsRel ↓) | NYU-v2 Mono Depth (AbsRel ↓) |
|---|---:|---:|---:|---:|
| Frozen ViT + LoRA LLM (20.7K steps, 64 GPUs) | 61.5 | 1.509 | — | 0.084 |
| Train ViT + Frozen LLM (20.7K steps, 64 GPUs) | 70.0 | 2.402 | — | **0.080** |
| Train both ViT + LoRA LLM (base for Table 4) | **73.8** | **1.431** | — | 0.089 |
| Continued 12K steps (8 GPUs): w/o StreamLink | 74.0 | 1.497 | 0.380 | 0.090 |
| Continued 12K steps: StreamLink current-frame only (`W=1`) | 74.3 | **1.481** | 0.366 | **0.088** |
| Continued 12K steps: Full StreamLink (`W=8` + anchor + cam mem) | **74.4** | 1.483 | **0.322** (−12%) | 0.089 |

*Source: Uspace paper (arXiv:2612.41456), Table 3 and Table 4 (p. 7). Table 3 runs 20.7K geometry-only steps on 64 GPUs; Table 4 continues the Train-both checkpoint for 12K steps on 8 GPUs from identical zero-initialized StreamLink projections.*

Freezing the ViT slashes Co3Dv2 pose accuracy by **12.3 points** (`73.8 → 61.5`), and freezing the LLM degrades Sintel rotational error from **1.431° to 2.402°**, confirming that both halves of the MLLM actively compute multi-frame geometry. When full cross-frame StreamLink turns on in Table 4, Sintel video-depth AbsRel drops **12%** beyond single-frame patch refinement (`0.366 → 0.322`, and −15.3% vs no StreamLink's `0.380`), while Co3Dv2 pose shifts by just **+0.4** (`74.0 → 74.4`) and single-image NYU-v2 depth stays unchanged. High-resolution `16×16` correspondence stabilizes per-pixel video depth across moving frames, while the causal LLM already handles most cross-frame camera reasoning at `32×32` resolution.

### Single-stage joint training: why language-only tuning erases 3D geometry {#joint-training-geometry-forgetting}

Two-stage "reconstruct first, chat second" training fails catastrophically on Uspace: fine-tuning a geometry-pretrained checkpoint on 100K language samples without ongoing geometric supervision (`Geo + 100K` in Table 5) collapses Co3Dv2 pose AUC@30 down to **1.6** and degrades NYU-v2 depth error to **0.156**, wiping out its 3D heads.

To prevent catastrophic forgetting, Uspace trains in **one 41K-step stage on 64 NVIDIA H100 (80 GB) GPUs** across **190.8K geometry sequences** from 36 public datasets (~86M frames sampled as 2–32 frame windows, with 81% at ≥16 frames) and **995K spatial and general instruction samples** (one pass). Inside every optimizer step, the fraction of GPUs processing geometry windows decays linearly from **95% to 30%** while the rest process language samples—with scenes that have ground-truth geometry supervising both objectives simultaneously. Keeping joint supervision through the full 1M-sample run preserves **75.8** Co3Dv2 AUC@30 and lifts VSI-Bench by **+8.1 points** over training on the identical 1M language corpus alone (**74.2 vs. 66.1**, Table 5)—even though predicted depth and poses are never fed back as LLM input during standard inference. Appendix A (Table 8) further confirms the authors deduplicated evaluation scenes by underlying physical scan/visit rather than filename, stripping overlapping ScanNet rooms (`1,198 → 942`), Stream3D-1M samples (`1,026,478 → 964,820`), and VSI-590K samples (`590,667 → 570,930`).

## Online 3D reconstruction benchmarks: Uspace vs CUT3R, StreamVGGT, and VGGT {#online-3d-reconstruction-benchmarks}

In **online 3D reconstruction** benchmarks scored by the authors under one unified harness (Tables 1, 9, and 10), `Uspace-4B` matches dedicated streaming reconstructors `CUT3R` and `StreamVGGT` on Co3Dv2 camera pose (**75.80** vs. **75.35** and **75.26** AUC@30) and leads both on KITTI driving depth (**0.077** vs. **0.111** and **0.164** AbsRel), while trailing offline bidirectional models (`VGGT`, `π³`) on unordered views and trailing `StreamVGGT` on Sintel video depth and TUM-dynamics pose.

| Method | Online | Co3Dv2 Pose (AUC@30 ↑) | KITTI Video Depth (AbsRel ↓ / δ₁ ↑) | ScanNet Video Depth (AbsRel ↓ / δ₁ ↑) | ScanNet Pose (ATE ↓) | Sintel Pose (ATE ↓) | TUM-dyn. Pose (ATE ↓) | ETH3D Point Map (Acc ↓ / Comp ↓) |
|---|:---:|---:|---|---:|---:|---:|---:|---|
| *Offline 3D reference (no language)* | | | | | | | | |
| **VGGT** | No | 88.42 | 0.052 / 0.968 | 0.026 / 0.985 | 0.037 | 0.167 | 0.012 | 0.272 / 0.278 |
| **π³** | No | 87.73 | 0.037 / 0.985 | 0.018 / 0.993 | 0.032 | 0.073 | 0.014 | 0.190 / 0.214 |
| *Streaming 3D reference (no language)* | | | | | | | | |
| **CUT3R** | Yes | 75.35 | 0.111 / 0.883 | 0.060 / 0.965 | 0.096 | 0.203 | 0.049 | 0.604 / 0.730 |
| **StreamVGGT** | Yes | 75.26 | 0.164 / 0.720 | 0.054 / 0.971 | 0.049 | 0.232 | 0.027 | 0.645 / 0.624 |
| *MLLMs that output geometry* | | | | | | | | |
| **G²VLM-2B** | No | 57.25 | 0.123 / 0.858 | 0.062 / 0.972 | 0.138 | 0.285 | 0.138 | **0.518 / 0.306** |
| **GeoVR-Ω-4B**\* | No | 4.86 | 0.242 / 0.548 | 0.096 / 0.914 | 0.191 | 0.393 | 0.143 | 0.851 / 0.999 |
| **DepthVLM-4B** | No | — | 0.085 / 0.930 | 0.103 / 0.899 | — | — | — | — |
| **Cambrian-P-7B** | Yes | 24.59 | — | — | 0.075 | 0.311 | 0.058 | — |
| **Uspace-4B** (ours) | Yes | **75.80** | 0.077 / **0.944** | **0.056** / 0.964 | 0.065 | **0.168** | 0.056 | 0.817 / 0.847 |
| **Uspace-9B** (ours) | Yes | 74.78 | **0.076** / 0.941 | 0.057 / **0.967** | **0.064** | 0.179 | **0.051** | 0.790 / 0.718 |

*Source: Uspace paper (arXiv:2612.41456), Table 1 (p. 5) and Appendix D Table 9 (p. 14), evaluated by the authors with official checkpoints in one scoring harness. \*GeoVR-Ω-4B runs its pretrained geometry heads offline with full-sequence scale prediction. Bold marks the best result among MLLMs.*

Three patterns stand out when comparing these numbers against specialized 3D stacks:

1. **Clear margin over every geometry-outputting MLLM on ordered video.** Among MLLMs that decode geometry, `Uspace-4B` beats offline `G²VLM-2B` by **18.55 AUC@30** on Co3Dv2 (75.80 vs. 57.25) and cuts ScanNet trajectory error in half (`0.065` vs. `0.138` ATE), while outpacing streaming `Cambrian-P-7B` by over **51 points** on Co3Dv2 (`75.80` vs. `24.59`) and producing dense depth maps that Cambrian-P omits.
2. **Unaligned metric geometry beats CUT3R by 36% on ScanNet.** Most 3D reconstruction benchmarks hide scale drift behind per-sequence `Sim(3)` alignment. In Appendix D (Table 10), evaluating raw metric predictions in meters with rigid alignment only (no scale fit), `Uspace-4B` reaches **0.077 m** ScanNet ATE versus **0.121 m** for `CUT3R` (**36% lower**), keeping predicted trajectory scale within 25% of ground truth on **94%** of scenes (and within 10% on **62%**, median ratio **1.02**) compared to `CUT3R`'s **80%** / **40%**. Unaligned ScanNet video depth lands at **0.069** AbsRel, close to the aligned `0.056`.
3. **Real gaps remain against both StreamVGGT and offline reconstructors.** On dynamic indoor/synthetic sequences in Table 9, `Uspace-4B` trails `StreamVGGT` on TUM-dynamics trajectory (**0.056** vs. **0.027** ATE; `CUT3R`: 0.049) and Sintel video depth (**0.322** vs. **0.263** AbsRel; `G²VLM`: 0.274), and on 7-Scenes point maps (`0.042 / 0.029`) it sits behind `CUT3R` (`0.024 / 0.027`). Meanwhile, offline bidirectional `VGGT` and `π³` still sit ~12–13 Co3Dv2 AUC points ahead of *every* causal streaming model, underscoring the structural cost of never seeing future frames—a tradeoff also visible in [agentic 3D scene editing pipelines](/tutorials/3d-scene-editing-scenedesigner3d/) that decouple global scene priors from step-by-step updates.

## MLLM spatial reasoning benchmarks: VSI-Bench, OST-Bench, Stream3D-Bench, and 4B vs 9B {#mllm-spatial-reasoning-benchmarks}

Across four **MLLM spatial reasoning** suites evaluated with official inference code under identical frame protocols (Table 2 and Appendix E), `Uspace-4B` reaches **74.2** on VSI-Bench (+19.8 over base `Qwen3.5-4B`), **65.9** on OST-Bench, and **67.5** on Stream3D-Bench with **96.1%** answer-timing accuracy—outscoring both 7B/8B offline spatial MLLMs and `Stream3D-VLM-4B`, while scaling to `Uspace-9B` helps primarily on MindCube-Tiny camera rotation (**67.5 → 82.5**).

| Method | Geometry Source | OST-Bench (9,528 Q, Streaming) | Stream3D-Bench Avg (10,000 Q) | Stream3D Timing (ATA %) | VSI-Bench Avg (32f, 5,130 Q) | VSI-Bench Debiased (2,362 Q) | MindCube-Tiny Avg (Rotation) |
|---|---|---:|---:|---:|---:|---:|---:|
| **Qwen3.5-4B** (base) | None | 46.9 | 31.6§ | — | 54.4 | 46.2 | 49.1 (46.0) |
| **Cambrian-S-7B** | None (offline) | 41.3 | 31.6 | — | 63.5 | 55.4 | 37.8 (33.0) |
| **SenseNova-SI-1.5-8B** | None (offline) | 37.8 | 30.8 | — | 67.1 | 60.8 | 92.0 (89.5) |
| **VLM-3R-7B** | External 3D | 43.3 | 31.1 | — | 61.2 | 56.0 | 38.6 (33.5) |
| **GeoVR-Ω-4B** | Own (offline) | 32.9 | 21.4 | — | 64.3 | 59.4 | 33.0 (35.0) |
| **Stream3D-VLM-4B** | External 1.2B `StreamVGGT` | 33.1§ | 56.6 | 68.5 | 50.7 | 39.6 | 32.5 (33.0) |
| **Cambrian-P-7B** | Own (pose only) | 39.6 | 26.8 | — | 67.2 | 60.8 | 35.1 (37.0) |
| **Uspace-4B** (ours) | Own (depth + pose) | 65.9 | **67.5** | **96.1** | **74.2** | **68.2** | 88.8 (67.5) |
| **Uspace-9B** (ours) | Own (depth + pose) | **66.3** | 67.2 | **96.1** | 74.0 | 67.6 | **92.5** (82.5) |

*Source: Uspace paper (arXiv:2612.41456), Table 2 (p. 6) and Appendix E Tables 11–14 (pp. 15–17). § indicates lenient answer parsing for models whose raw outputs break the official parser (without lenient parsing, Stream3D-VLM drops to 18.4 on OST-Bench and Qwen3.5 drops to 18.1 on Stream3D-Bench). Models without ATA evaluate Stream3D-Bench offline.*

<img src="/images/streaming-3d-reconstruction-uspace/uspace-streaming-case-study.webp" alt="Two Stream3D-Bench streaming case studies showing online point cloud accumulation and camera trajectories reconstructed by Uspace alongside response probability curves: Uspace waits until the queried future timestamp and answers accurately (back-left and 4.4 m vs 4.1 m ground truth), whereas Stream3D-VLM responds too early or too late with wrong answers" width="1355" height="637" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Online case studies from Stream3D-Bench: Uspace accumulates metric point clouds and camera paths causally while holding `<standby>` until the queried moment arrives (top: 25 s; bottom: 29 s), avoiding Stream3D-VLM's premature (19 s) and late (35 s) responses. Source: Uspace paper (arXiv:2612.41456), Figure 4 (p. 8).*

Looking inside the per-task breakdowns (Appendix E and Section 5) clarifies where Uspace wins—and where extra parameters stop paying off:

- **Timing accuracy drives the streaming gap.** On `Stream3D-Bench` (10,000 questions at 1 fps; open-ended answers judged by GPT-4o), answering before evidence appears scores zero and late replies decay exponentially. `Uspace-4B` beats `Stream3D-VLM-4B` by **+10.9** overall (`67.5` vs. `56.6`), with the widest lead on Forward Response (`70.9` vs. `50.1`, open-ended `67.7` vs. `33.3`) because its state tokens hit **96.1%** timing accuracy versus **68.5%**, forcing an end-of-stream reply on only **0.02%** of questions. On `VSI-Bench` (Table 11), `Uspace-4B` jumps over `Cambrian-P-7B` most sharply on metric room size (**80.7 vs. 53.4**) and absolute distance (**63.9 vs. 53.2**), while route planning (**45.4**) stays below `Cambrian-P-7B` (**48.5**).
- **Scaling to 9B helps MindCube rotation, not general streaming.** Moving from `Qwen3.5-4B` to `Qwen3.5-9B` under the identical recipe produces slightly *lower* Co3Dv2 pose (`74.78` vs. `75.80`), VSI-Bench (`74.0` vs. `74.2`), and Stream3D-Bench (`67.2` vs. `67.5`) scores, with only a small lift on OST-Bench (`66.3` vs. `65.9`). The sole clear win for `Uspace-9B` is **MindCube-Tiny Rotation** (**82.5 vs. 67.5**), pushing MindCube-Tiny overall from **88.8 to 92.5**—edging past `SenseNova-SI-1.5-8B` (**92.0**). For most real-time robotic and [video-trained navigation agents](/tutorials/navigation-vla-gear-nav/), `Uspace-4B` is the better default because 9B more than doubles weight footprint without improving streaming depth or timing.
- **General multimodal skills stay intact.** Table 7 evaluates 64-frame video and image benchmarks without spatial fine-tuning: `Uspace-4B` improves over base `Qwen3.5-4B` on **LongVideoBench** (**61.0**, `+2.5`) and **BLINK** (**55.6**, `+2.0`) and stays within a point on **StreamingBench** (**74.5**, `−0.1`) and **POPE** (**87.7**, `−1.0`), whereas `Stream3D-VLM-4B` suffers heavy general-capability drop (`40.4 / 59.6 / 43.7 / 68.8`).
- **Explicitly verbalizing predicted poses unlocks another +5.0 to +20.6 points.** In a separate 1.2K-step LoRA experiment (Table 6 and Appendix G), rendering Uspace's own predicted camera poses into a single text line inserted after `<camera>`—such as *"9s ago: path 2.6 m, net 1.7 m at 11 o'clock, turned 70 degrees counter-clockwise"*—lifts Stream3D-Bench camera-motion questions by **+5.0** (**73.6 → 78.6**, beating a rule-only calculator on the exact same poses at `75.8`) and open camera descriptions by **+20.6** (**53.6 → 74.2**), while 30% text dropout and a `λ = 100` hidden-state geometry anchor preserve offline benchmarks and camera-head accuracy. That verbalization variant is an experimental LoRA recipe rather than the default Hugging Face release weights.

## Uspace streaming latency and VRAM: 33 ms CUDA graphs vs 84–90 ms eager execution {#uspace-streaming-latency-vram}

On one NVIDIA H100 (`640×480`, batch 1), `Uspace-4B` processes each streamed frame—encoding, StreamLink, LLM prefill, depth, pose, and state—in **31 / 33 / 40 ms** at **32 / 90 / 360** frames (**4.7×–5.7× faster** than `Stream3D-VLM-4B`), only when CUDA graphs (`graph=True`) and fused kernels are enabled; eager execution (`fast=True`) takes **84–90 ms**.

<img src="/images/streaming-3d-reconstruction-uspace/uspace-efficiency-h100.webp" alt="Two-panel NVIDIA H100 efficiency chart from Uspace Figure 5 comparing Stream3D-VLM-4B, Cambrian-P, Uspace-4B, and CUT3R at k=32, 90, and 360 streamed frames: panel (a) per-frame latency in ms (Uspace 31, 33, 40 vs Stream3D-VLM 158, 152, 228, Cambrian-P 38, 44, 77, CUT3R 28, 28, 28) and panel (b) peak GPU memory in GiB (Uspace 11, 11, 14 vs Cambrian-P 16, 17, 21 and CUT3R 4, 4, 8)" width="1600" height="471" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Per-frame latency (a) and peak GPU memory (b) on one NVIDIA H100 (640×480, batch 1, `graph=True` with `flash-attn` and `liger-kernel`): Uspace stays close to dedicated `CUT3R` (28 ms) while running 4.7×–5.7× faster than `Stream3D-VLM-4B` and using 5–7 GiB less peak memory than `Cambrian-P`. Source: Uspace paper (arXiv:2612.41456), Figure 5 (p. 8).*

Understanding why eager execution is nearly **2.7× slower** matters for anyone deploying on non-H100 GPUs or integrating Uspace into an existing serving engine:

- **Host kernel-launch overhead dominates eager execution.** Each streaming frame dispatches a few thousand small CUDA kernels whose actual GPU compute time is roughly half the wall clock—the exact launch bottleneck documented in [CUDA Graphs vs. megakernels serving benchmarks](/tutorials/megakernel-vs-cuda-graphs/). Setting `graph=True` wraps the vision encoder + StreamLink + merger into one static CUDA graph, wraps the LLM frame turn into a second graph over fixed-capacity KV buffers (keeping Gated DeltaNet states in place), and caches the camera head's refinement KV across frames instead of recomputing all past poses.
- **Hidden conditions behind the 31–40 ms numbers.** The paper's latency table requires **three** components together: `graph=True`, `flash-attn` (`2.7.4.post1`, without which the LLM graph falls back to explicit attention costing several extra GiB on long streams), and `liger-kernel==0.8.4` (fused RMSNorm/SwiGLU), running strictly in `"turn"` layout (`"plain"` geometry-only layout falls back to eager execution). Furthermore, CUDA graphs trigger **~0.3 s capture pauses** on the first two frames of a process and once every **8,192 tokens (~32 frames)** when KV buffers expand; the **40 ms** reading at frame 360 is a median excluding those capture spikes.
- **What sits outside the timer and how memory scales.** The 31–40 ms timer excludes video frame decoding, image preprocessing, CPU output transfers (which `FrameResult.latency_s` includes), and autoregressive answer token decoding once `<response>` fires. Because Qwen3.5's full-attention layers retain an unbounded KV cache across all past frames, peak GPU memory climbs from **11 GiB** (32–90 frames) to **14 GiB** (360 frames), leading the authors to recommend a **24 GB GPU** for long streams—mirroring the long-horizon cache pressure addressed in [KV-cache memory tiering architectures](/tutorials/mflashkv-ssd-kv-cache/). On CPU (16 threads, bf16 PyTorch fallback), one frame takes **~8 seconds**, suitable only for smoke testing (`flash-linear-attention==0.4.2` must not be installed on CPU-only hosts). `Uspace-9B` has not been profiled for latency.

## Uspace 3D reconstruction failure cases: ETH3D large-viewpoint pose and license limits {#uspace-failure-cases-limits}

Two concrete boundaries limit where `Uspace` can be dropped into production today: **causal relative pose breaks down across large (>90°) outdoor viewpoint jumps** (causing ETH3D point-map folding), and **the Apache-2.0 repository depends on CC BY-NC 4.0 VGGT camera-head code**, restricting commercial redistribution.

<img src="/images/streaming-3d-reconstruction-uspace/uspace-eth3d-failure.webp" alt="ETH3D courtyard failure diagnostic across five panels: eight input views rotated up to 178 degrees, ground-truth vs Uspace predicted camera poses, folded point map produced with predicted cameras, accurate courtyard point map assembled using Uspace's own depth maps with ground-truth cameras, and ground-truth point cloud" width="1037" height="217" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*ETH3D courtyard failure diagnostic: with eight views spanning up to 178° rotation, Uspace's predicted cameras deviate by a 76° median rotation error and fold the point map (center), whereas plugging ground-truth cameras into the exact same Uspace depth maps recovers the courtyard geometry cleanly (fourth panel). Source: Uspace paper (arXiv:2612.41456), Figure 8 (p. 18).*

Appendix G's failure analysis pinpoints the geometric bottleneck with surgical precision:

1. **97% of the ETH3D error comes from >90° causal pose, not depth.** On ETH3D, `Uspace-4B` posts **0.847** completeness versus **0.214** for offline `π³` and **0.306** for offline `G²VLM`. Swapping in ground-truth cameras while keeping Uspace's predicted depth drops completeness from **0.847 to 0.192**—beating `π³`—and replacing rotations and translations alone recovers **97%** of that gain (intrinsics account for just **3%**). Across the **118** outdoor ETH3D view pairs rotated by more than **90°**, **43%** of Uspace's relative rotations err by >30° (versus **9%** for bidirectional `G²VLM`); on all pairs below 90°, Uspace actually outperforms `G²VLM` (**6.4° vs. 8.2°** median error). Any causal streaming model faces this gap when sparse cameras jump sharply without intermediate bridging frames (`CUT3R`: 0.730, `StreamVGGT`: 0.624).
2. **No confidence head and fixed point-cloud heuristics.** Unlike dedicated reconstructors that emit per-pixel uncertainty maps, `FrameResult.confidence` in `uspace_infer` is always `None`. Exported `.ply` and `.glb` meshes rely on fixed heuristic filters—dropping flying pixels whose `3×3` depth range exceeds **8%** of depth and stripping voxels with fewer than 6 neighbors in a `3×3×3` grid of 3 cm voxels—without post-hoc bundle adjustment.
3. **Code and weights ship today, with a non-commercial licensing boundary.** Direct inspection on December 27, 2026 confirms that [github.com/H-EmbodVis/Uspace](https://github.com/H-EmbodVis/Uspace) ships the complete training, evaluation, Python API (`uspace_infer`), CUDA-graph engine, CLI (`demo/run_video.py`), and Gradio app (`demo/app.py`), alongside self-contained merged weights at [Catalan258/Uspace-4B](https://huggingface.co/Catalan258/Uspace-4B) and [Catalan258/Uspace-9B](https://huggingface.co/Catalan258/Uspace-9B) (requiring `transformers==5.2.0`, `peft==0.19.1`, `qwen-vl-utils==0.0.14`, and GPU-only `flash-linear-attention==0.4.2`). Merging the fp32 LoRA into bf16 aligns the published checkpoints with `fast=True` (differing from the paper's fp32-LoRA evaluation tables at most in the final decimal). Before commercial deployment, teams must check `THIRD_PARTY_NOTICES.md`: original Uspace files are **Apache 2.0**, while `model/vggt_imports/` (adapted from Meta's VGGT via Cambrian-P) is **CC BY-NC 4.0** and `eval/geometry/g2vlm_overlay/` is **CC BY-NC-SA 4.0**.

For teams evaluating single-model streaming perception—alongside broader multimodal inference patterns tracked across [Molmo 3's vLLM serving architecture](/tutorials/molmo-3-vllm-architecture/) and the [AgentsPulse research archive](/)—the actionable split is straightforward: deploy `Uspace-4B` with `graph=True`, `flash-attn`, and `liger-kernel` on a ≥24 GB CUDA GPU for continuous first-person or robotic video streams with smooth camera motion; budget for ~0.3 s capture hiccups every 32 frames or stick to eager mode if ~85–90 ms/frame fits a 1–5 fps loop; and plan either a clean-room camera-head replacement or a non-commercial research scope until the `CC BY-NC 4.0` dependency is cleared.

## References {#references}

1. Yiran Guan, Cheng Wang, Yuhan Liu, Pei Fu, Zhenbo Luo, Jian Luan, Dingkang Liang, and Xiang Bai. *One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction*. [arXiv:2612.41456](https://arxiv.org/abs/2612.41456) (Submitted December 24, 2026).
2. H-EmbodVis / Huazhong University of Science and Technology & SeerRay-Lab, Xiaomi. *Uspace Official Repository, Inference Documentation, and Third-Party License Notices*. [github.com/H-EmbodVis/Uspace](https://github.com/H-EmbodVis/Uspace) (`docs/INFERENCE.md`, `THIRD_PARTY_NOTICES.md`; verified December 27, 2026).
3. H-EmbodVis. *Uspace-4B and Uspace-9B Self-Contained Merged Model Checkpoints*. [Catalan258/Uspace-4B](https://huggingface.co/Catalan258/Uspace-4B) and [Catalan258/Uspace-9B](https://huggingface.co/Catalan258/Uspace-9B) on Hugging Face (verified December 27, 2026).
4. H-EmbodVis. *Uspace Project Page*. [h-embodvis.github.io/Uspace](https://h-embodvis.github.io/Uspace/) (verified December 27, 2026).

