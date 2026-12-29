---
layout: article-sky
article_variant: research-review
lang: en
title: "JEPA World Model: Inside ORIGIN-0's 1B Architecture and Multi-Domain Benchmarks"
seo_title: "JEPA World Model: ORIGIN-0 Architecture and Benchmarks"
description: "ORIGIN-0 trains a 1B JEPA world model from scratch across driving and robotics: RAW architecture, 5-benchmark results, ablations, and language limits."
keywords: "jepa world model, jepa world model architecture, jepa world model robotics, physical ai foundation model, jepa model, ORIGIN-0, World Transformer, RAW learning, AlpaSim, LIBERO-Plus, RoboTwin 2.0, RoboDojo"
tags: [world-models, jepa, robotics, autonomous-driving, embodied-ai]
categories: [frontier-research]
permalink: /tutorials/jepa-world-model-origin-0/
thumbnail: "/images/jepa-world-model-origin-0/cover.png"
og_image: "/images/jepa-world-model-origin-0/cover.png"
date: 2026-12-29
last_modified_at: 2026-12-29
author_name: "AgentsPulse Editorial Team"
cover_alt: "ORIGIN-0 JEPA world model architecture comparing posterior-driven RAW pretraining on the left with prior-driven latent-space rollout inference on the right across World Transformer, Inverse Dynamics, Forward Dynamics, Latent Action Predictor, and Generalist Action Interface modules"
cover_width: 1920
cover_height: 1080
zoomable_images: true
review_eyebrow: "Physical AI architecture review"
research_scope: "Technical report arXiv:2612.40796v1 (December 24, 2026, 54 pages) and official ZYT-AIM/ORIGIN-0 GitHub repository and project page assets, inspected December 29, 2026"
scope_note: "All benchmark scores, ablation curves, and real-robot demonstrations come from the ZYT AI Team's preprint and project repository. Public code and model weights are marked 'Coming Soon' as of December 29, 2026, and no independent third-party reproduction exists yet."
dek: "ZYT AI Team trains a 1.3B-parameter JEPA world model (0.9B active per single-chunk step) from scratch on 27,888 hours of driving, navigation, and manipulation data—matching or beating larger VLAs and video-based WAMs on physical robustness while dropping to 26.4% on LIBERO-Plus language perturbations."
key_takeaways:
  - "ORIGIN-0 replaces pretrained ViTs, VLMs, and pixel video decoders with Representation-Action-World (RAW) learning: three unit-weighted losses—action reconstruction, next-latent state prediction, and latent action prediction—stabilized with SimSiam-style stop-gradient rather than an EMA target network."
  - "Its ViT-free World Transformer compresses arbitrary camera rigs, resolutions, and frame rates into 512 latent state tokens via 3D Plücker ray encodings and physical-time RoPE, while a continuous-time flow-matching interface outputs SE(3) pose deltas or absolute joint angles across embodiments."
  - "The authors report 8.22 RFS on Waymo WOD-E2E and an 80.5 zero-shot closed-loop score on NVIDIA AlpaSim straight from pretraining (85.2 after fine-tuning only the action decoder), with latent-space rollout cutting 5-second validation endpoint error from 8.19 m to 5.27 m."
  - "Across robotics benchmarks, ORIGIN-0 posts 78.1% zero-shot on LIBERO-Plus (#2 behind π0.5's 84.4%), 73.69% average on RoboTwin 2.0 in arXiv v1 (updated to 77.28% in the GitHub README), and 21.75% on RoboDojo (23.72% in the README), including a 48.44% Memory score."
  - "Skipping a pretrained VLM leaves a clear semantic gap: LIBERO-Plus language-perturbation success drops to 26.4% (vs. 80.8% for π0.5 and 88.0% for OpenWAM-α) and RoboDojo open-vocabulary success sits at 0.67%. Real-robot runs on Unitree Go2-W and AgileX PiPER are qualitative only, with no trial counts or latency figures."
article_toc:
  - id: "jepa-world-model-architecture"
    label: "RAW & World Transformer"
  - id: "physical-ai-foundation-model-comparison"
    label: "RAW vs VLA & WAM"
  - id: "origin-0-driving-benchmarks"
    label: "Driving Benchmarks"
  - id: "jepa-world-model-robotics"
    label: "Robotics & Real Hardware"
  - id: "origin-0-ablation-study"
    label: "Plücker & Loss Ablations"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/world-action-model-vs-vla/"
    title: "World Action Model vs VLA: Controlled Benchmarks"
    description: "Matched 638M-expert comparison showing when future-video supervision beats VLM-backed policies."
  - url: "/tutorials/atlas-world-model-architecture/"
    title: "Atlas World Model Architecture: 14B RICE Diffusion"
    description: "Pixel-space video world model design, rollout limits, and compute trade-offs."
  - url: "/tutorials/libero-benchmark-results/"
    title: "LIBERO Benchmark Results: Why 98% Stopped Ranking VLAs"
    description: "How LIBERO-Plus separates visual, geometric, and language generalization across robot policies."
---

A single 1B-scale **JEPA world model** trained entirely from scratch without pixel generation, knowledge distillation, or a pretrained vision-language backbone just posted competitive scores across five autonomous driving and robot manipulation benchmarks. Released as a 54-page technical report by the ZYT AI Team on December 24, 2026 ([arXiv:2612.40796](https://arxiv.org/abs/2612.40796)), **ORIGIN-0** uses an action-centric latent prediction objective (**RAW learning**) and a ViT-free **World Transformer (WoT)** trained over 27,888 hours of multi-domain interaction data.

Most recent physical AI systems inherit their backbone from digital AI—either a multimodal LLM for vision-language-action (VLA) policies or a video generator for world-action models (WAMs). ORIGIN-0 tests the opposite bet: predict future latent states and latent actions directly in 4D space-time, decode only physical control chunks, and keep active inference size at 0.9B parameters for reactive control (1.1B for multi-chunk rollout). The authors' numbers make a strong case on geometric transfer, lighting, sensor noise, and long-context memory, while exposing an equally sharp boundary on language generalization (**26.4%** on LIBERO-Plus language perturbations) and leaving code and weights unreleased. This breakdown sits alongside our [frontier AI research coverage](/) and controlled analysis of [world action models vs VLA policies](/tutorials/world-action-model-vs-vla/).

<img src="/images/jepa-world-model-origin-0/cover.png" alt="ORIGIN-0 JEPA world model architecture comparing posterior-driven RAW pretraining on the left with prior-driven latent-space rollout inference on the right across World Transformer, Inverse Dynamics, Forward Dynamics, Latent Action Predictor, and Generalist Action Interface modules" width="1920" height="1080" loading="eager" decoding="async" data-zoomable title="Click to enlarge" />

*ORIGIN-0's training graph (left, 1.3B parameters with inverse dynamics) versus deployment graph (right, 0.9B active for single-chunk control and 1.1B for latent-space rollout). Figure 2 from ZYT AI Team (arXiv:2612.40796v1).*

## JEPA world model architecture: RAW learning and the ViT-free World Transformer {#jepa-world-model-architecture}

ORIGIN-0 combines a three-term Representation-Action-World (RAW) variational objective with five homogeneous 12-layer Transformer modules totaling 1.3B training parameters (0.9B active per single-chunk step), fusing calibrated camera rays and physical timestamps without a standalone ViT or pixel decoder.

Every module shares the same block geometry—width `C = 1024`, depth `L = 12`, 16 attention heads (`d_h = 64`) with per-head QK-RMSNorm, Pre-RMSNorm residuals, and SwiGLU feed-forward layers trained in BF16—and communicates strictly through two bottlenecks: **512 latent state tokens** (`s_t`) and **32 latent action tokens** (`a_t`). Language prompts still rely on cached umT5 text embeddings (excluded from the Table 2 parameter count) for parity with Wan-based WAM baselines, though the authors note a plain BPE tokenizer is also workable.

| Module | RAW role | Output shape | Parameters | Active at inference |
|---|---|---|---:|---|
| World Transformer (WoT) | Observation encoder `f_φ(x_{0:t})` | 512 × 1024 | 270M | Always |
| Inverse Dynamics Encoder | Posterior action `g_ψ(s_t, s_{t+1})` | 32 × 1024 | 200M | Training only |
| Forward Dynamics Predictor | Next-state Gaussian `p_θ(s_{t+1} \| s_t, a_t)` | 512 × 1024 (`μ, σ`) | 210M | Multi-chunk rollout |
| Latent Action Predictor | Action prior `p_θ(a_t \| s_t)` | 32 × 1024 (`μ, σ`) | 210M | Always |
| Flow-Matching Action Decoder | Generalist interface `p_θ(u_t \| s_t, a_t)` | `K_t × G × 10` | 430M | Always |
| **Total (Train / Rollout / Single-Chunk)** | — | — | **1.3B / 1.1B / 0.9B** | — |

*Module breakdown from Table 2 of arXiv:2612.40796v1. Excludes the cached umT5 text encoder.*

### How the three RAW losses prevent collapse without an EMA target network

Given an observation history `x_{0:t}` (multi-view video, proprioception, and task instructions), WoT encodes consecutive latent states `s_t` and `s_{t+1}`. During training, the inverse dynamics encoder `g_ψ` infers a compact posterior latent action `a_t` from `(s_t, s_{t+1})` alone—never seeing raw pixels or hardware commands. Applying Jensen's inequality to `-log p_θ(u_t, s_{t+1} | s_t)` yields three equally weighted (1.0) losses:

- **Action reconstruction (`L_action`)** trains the flow-matching decoder to recover the physical control chunk `u_t` from `(s_t, a_t)`. This is the only explicit decoding head in the entire system, anchoring both encoders in physical control.
- **Latent state prediction (`L_dynamics`)** trains the forward dynamics module to predict `sg(s_{t+1})` via diagonal Gaussian negative log-likelihood (with scale floor `σ_min = 1`), learning scene evolution without rendering future frames.
- **Latent action prediction (`L_policy`)** distills the hindsight posterior `sg(a_t)` into a prior `p_θ(a_t | s_t)` conditioned on horizon duration `Δτ_t`, so test-time control requires no future frame and no inverse dynamics module.

To prevent representation collapse—the classic failure mode of any **JEPA model**—the team borrows SimSiam's stop-gradient (`sg(·)`) on both latent prediction targets while letting `L_action` pass full gradients back into `f_φ` and `g_ψ`. No exponential moving average (EMA) target network or extra regularizer such as SIGReg is used for collapse prevention (Table 4 still maintains a standard FP32 weight EMA with 0.999 decay for optimization stability). The authors report that adding SIGReg gave no downstream advantage over simple gradient detachment.

<img src="/images/jepa-world-model-origin-0/raw-objective.jpg" alt="Diagram of the three RAW learning losses: (a) Action Reconstruction matching predicted and ground-truth robot arm control, (b) Latent State Prediction aligning predicted and stop-gradient future latent states, and (c) Latent Action Prediction distilling hindsight inverse dynamics into a current-state prior" width="1920" height="1080" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*The three equally weighted RAW losses operate in one latent space; disabling `L_action` enables training on action-free video, while disabling `L_policy` allows learning dynamics from failure trajectories. Figure 1 from ZYT AI Team (arXiv:2612.40796v1).*

### ViT-free early fusion, 3D Plücker rays, and continuous-time action queries

Standard Vision Transformers encode each camera frame independently before late fusion, making multi-camera high-resolution scaling expensive and tying features to fixed 2D pixel grids. WoT removes standalone ViT layers altogether and uses Perceiver-style early fusion:

1. **3D viewing rays per patch.** Each 16×16 RGB patch is summed with a 6-channel Plücker ray patch `[d, o × d]` computed in the agent-centric frame (robot base or ego-vehicle), supporting pinhole, Kannala-Brandt fisheye, F-theta, and FISHEYE624 calibration models. Uncalibrated feeds fall back to a learned missing-calibration embedding.
2. **Factorized 4D attention in fixed latent slots.** At each of the 12 layers, 512 latent slots cross-attend to raw frame tokens (`O(N_s|X_t|)`), update causally across time with **physical-time 1D RoPE** evaluated in continuous seconds rather than frame indices, and mix within each frame (`O(N_s^2)`). Adding cameras or raising resolution expands only the linear cross-attention read.
3. **Continuous-time generalist action decoder.** Instead of embodiment-specific output heads, the decoder queries an `x`-prediction flow-matching network (noise-shifted sampling `s = 5`, `δ = 0.1`, 10 Euler steps at inference) at arbitrary physical timestamps `τ_{t,k}`. Every target maps to a 10-dimensional tensor (`SE(3)` 3D translation + 6D continuous rotation + 1D gripper for poses, or absolute radians for joints), normalized per target via `q01/q99` quantiles so highway speeds and millimeter grasps do not compress each other.

<p><strong>Orchestrating vision-language models alongside System-1 controllers.</strong> Because a from-scratch JEPA world model leaves open-vocabulary reasoning to a separate planner, teams building System-2 + System-1 stacks or LLM-assisted benchmark evaluators frequently call multiple model providers in parallel; a unified API gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=jepa-world-model-origin-0"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> keeps those multi-provider calls on one endpoint.</p>

## Physical AI foundation model comparison: RAW vs VLA, WAM, and JEPA-AC {#physical-ai-foundation-model-comparison}

Compared with Vision-Language-Action policies, pixel-generative World-Action Models, and existing action-conditioned JEPAs, RAW drops pretrained vision-language backbones and future-frame rendering so a single latent space trains on both action-labeled trajectories and action-free video.

| Paradigm | Core formulation | Pixel-free | From scratch | World modeling | Action-free video | Direct System-1 policy | Latent rollout | Cross-embodiment |
|---|---|---|---|---|---|---|---|---|
| **VLA** | `p(u_t \| v_t, I_t)` | Yes | No | No | No | Yes | No | Partial |
| **WAM** | `p(v_{t+1}, u_t \| v_t, I_t)` | No | No | Yes | Yes | Yes | No | Partial |
| **JEPA-AC** | `p(s_{t+1} \| s_t, u_t)` | Yes | Partial | Yes | No | No | Yes | No |
| **RAW (ORIGIN-0)** | `p(u_t \| s_t, a_t)`, `p(s_{t+1} \| s_t, a_t)`, `p(a_t \| s_t)` | **Yes** | **Yes** | **Yes** | **Yes** | **Yes** | **Yes** | **Yes** |

*Conceptual paradigm matrix adapted from Table 1 of arXiv:2612.40796v1.*

In our earlier overview of [physical agents moving from VLA policies to world action models](/tutorials/physical-agents-world-action-models/) and our look at [Atlas's 14B pixel-diffusion world model architecture](/tutorials/atlas-world-model-architecture/), two recurring bottlenecks stood out: VLAs struggle with physical dynamics under sensor shifts, while video-backbone WAMs spend billions of parameters modeling lighting textures and incur heavy latency when generating future frames at test time. Existing action-conditioned JEPAs avoid pixel reconstruction but typically depend on hardware-specific physical control labels `u_t` during dynamics training, blocking action-free internet video and requiring test-time search rather than emitting a direct policy.

RAW resolves that split by routing dynamics through the learned 32-token latent action `a_t`. Because `L_action` is masked cleanly per sample, the same training run ingests **27,888 hours** of heterogeneous data standardized through one spatiotemporal alignment and three-stage curation pipeline:

- **Driving (8,741 h):** 3,242 h of real vehicle logs (Waymo Open Dataset, WOD-E2E, PhysicalAI-AV across 25 countries, nuPlan, nuScenes, ZOD, Argoverse 2, comma1M, CoVLA, MAN TruckScenes, TruckDrive, DrivingDojo, KITScenes-LongTail) plus **5,498 h** of internet driving video (**IVPA-Driving**) given 6-DoF pseudo-actions via ViPE 3D reconstruction.
- **Navigation (1,769 h):** 1,516 h of internet egocentric and animal video (IVPA-Cycling, IVPA-Pedestrian, action-free EgoPet), 47 h of real mobile teleoperation (RoboSense, GrandTour quadrupeds), and 206 h of simulated VLN-CE trajectories.
- **Manipulation (17,378 h):** 946 h single-arm real (DROID, OXE, RoboMIND), 1,567 h single-arm sim (InternData-A1, LIBERO, RoboMIND Sim), 8,776 h dual-arm real (ABC-130k, AgiBotWorld-Beta, RoboMIND 1.0/2.0, Galaxea Open-World, RoboCOIN, RoboDojo Real), and 6,090 h dual-arm sim (InternData-A1, RoboTwin Clean, RoboDojo Sim, RoboMIND Sim).

One detail in Section 5.1 matters when reading the manipulation tables below: the pretraining corpus explicitly includes the official training splits of **LIBERO, RoboTwin (Clean), and RoboDojo** so the team could track closed-loop checkpoints during pretraining. By contrast, **AlpaSim**, the **Argoverse 2 zero-shot split**, **LIBERO-Plus perturbations**, and the physical **AgileX PiPER** arm remain held-out zero-shot evaluations.

## ORIGIN-0 autonomous driving benchmarks: WOD-E2E and AlpaSim results {#origin-0-driving-benchmarks}

On autonomous driving benchmarks, ORIGIN-0 reports an **8.22** overall RFS on Waymo WOD-E2E open-loop planning and an **80.5** zero-shot closed-loop score on NVIDIA AlpaSim straight from pretraining, climbing to **85.2** after fine-tuning only the action decoder.

| WOD-E2E Open-Loop Method | Overall RFS ↑ | Spotlight RFS ↑ | 3 s ADE (m) ↓ | 5 s ADE (m) ↓ |
|---|---:|---:|---:|---:|
| EMMA | 7.53 | 6.60 | 1.32 | 3.02 |
| AutoVLA | 7.56 | 6.94 | 1.35 | 2.95 |
| Qwen-Drive-1.0 | 7.91 | – | 1.19 | 2.67 |
| Poutine (2025 challenge winner) | 7.99 | 6.89 | 1.21 | 2.74 |
| NTR | 8.05 | 7.12 | 1.17 | 2.64 |
| DriveMA-2B | 8.06 | 7.25 | 1.15 | 2.62 |
| DriveMA-4B | 8.08 | 7.17 | 1.17 | 2.67 |
| **ORIGIN-0** | **8.22** | **7.50** | **1.11** | **2.56** |

*Waymo WOD-E2E test set (1,505 long-tail segments), Table 6 of arXiv:2612.40796v1. ORIGIN-0 applies two-step rollout fine-tuning with 5-second trajectory supervision and rolls out ten 0.5 s chunks at inference.*

To verify whether the forward dynamics predictor actually tracks scene evolution rather than repeating static inertia, the team compared rolling out predicted latent states (`s_t → ŝ_{t+1} → … → ŝ_{t+9}`) against holding the initial latent state `s_t` fixed across ten 0.5 s chunks on 479 WOD-E2E validation frames. Full latent rollout trims mean displacement error by 0.10 m at 1 s, 1.30 m at 3 s, and **2.92 m at 5 s**—dropping the 5-second endpoint error from **8.19 m to 5.27 m** (-35.7%).

<img src="/images/jepa-world-model-origin-0/latent-rollout-wod-e2e.png" alt="WOD-E2E validation rollout comparison over 479 frames showing fixed-state chunk decoding reaching 8.19 m error at 5 seconds versus full latent-space rollout dropping to 5.27 m, a 2.92 m reduction" width="1920" height="667" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Autoregressive latent-space rollout versus fixed-state decoding across 479 WOD-E2E validation frames. Figure 9 from ZYT AI Team (arXiv:2612.40796v1).*

Closed-loop driving tests in [NVIDIA AlpaSim](https://github.com/NVlabs/alpasim) (441 scenes, 20 s at 10 Hz physics, 2 Hz video prefill, 1 Hz re-planning, zero AlpaSim scenes in post-training) isolate how much transfers directly from general-purpose pretraining:

| AlpaSim Closed-Loop Method | AlpaSim Score ↑ | km/Incident ↑ | Off-road ↓ | Collision ↓ | Corridor ↓ | Progress ↑ |
|---|---:|---:|---:|---:|---:|---:|
| VaVAM | 31.4 | 0.35 | 15.2% | 16.4% | 26.6% | 68.1 |
| Alpamayo 1 | 56.0 | 0.96 ± 0.05 | 10.3% | 5.4% | 24.3% | 75.3 |
| Alpamayo 1.5 | 55.3 | 0.94 ± 0.06 | 11.3% | 5.2% | 25.4% | 76.3 |
| TransFuser-K1 | 78.4 | 1.44 | 5.8% | 7.0% | 3.3% | 84.6 |
| **ORIGIN-0 (Pretrain, zero-shot)** | 80.5 | 1.59 | 7.0% | 4.9% | 4.1% | 87.1 |
| **ORIGIN-0 (Decoder-only Post-Train, zero-shot)** | **85.2** | **2.02** | **4.5%** | **4.1%** | **2.7%** | **88.5** |

*Zero-shot closed-loop evaluation on AlpaSim's 441-scene validation split, Table 7 of arXiv:2612.40796v1.*

Even without driving-specific post-training, the shared pretrained checkpoint scores 80.5—2.1 points above specialized baseline TransFuser-K1 (78.4). Freezing WoT, the forward predictor, and the latent action prior while adapting only the flow-matching action decoder to chunk-wise yaw and delta-speed lifts the score to **85.2**, cutting off-road rate by 35.7%, collisions by 16.3%, and corridor exits by 34.1%. One caveat from Section 3: although RAW's forward dynamics module could support test-time search over candidate trajectories (model-based planning), the authors leave search-based planning to future work and use the predictor strictly for deterministic autoregressive rollouts.

## JEPA world model robotics benchmarks: LIBERO-Plus, RoboTwin 2.0, and RoboDojo {#jepa-world-model-robotics}

Across three manipulation suites, ORIGIN-0 delivers top-tier visual, geometric, and long-context memory performance—**78.1%** zero-shot on LIBERO-Plus, **73.69%** average on RoboTwin 2.0 in arXiv v1 (**77.28%** in the updated GitHub README), and **21.75%** on RoboDojo (**23.72%** in the README)—while exposing a severe drop on language perturbations (**26.4%**).

### LIBERO-Plus: visual and noise leadership versus a 26.4% language cliff

Standard LIBERO has saturated near 97–98%, as detailed in our [LIBERO benchmark results breakdown](/tutorials/libero-benchmark-results/). Testing models fine-tuned strictly on the four unperturbed suites across 10,030 LIBERO-Plus perturbations separates perceptual robustness from semantic generalization:

| Method | Type | Background | Camera | Language | Light | Layout | Robot | Noise | Overall (%) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| π0 | VLA | 81.4 | 13.8 | 58.8 | 85.0 | 68.9 | 6.0 | 79.0 | 53.6 |
| X-VLA | VLA | **96.0** | 23.4 | 75.7 | 88.2 | 71.8 | **89.7** | 62.7 | 71.4 |
| **π0.5** | VLA | 94.1 | **78.4** | 80.8 | 96.2 | **84.5** | 73.6 | 89.0 | **84.4** |
| Fast-WAM | WAM | 53.7 | 16.4 | 68.9 | 78.2 | 60.7 | 44.5 | 37.7 | 51.5 |
| OpenWAM-α | WAM | 87.1 | 33.8 | **88.0** | 97.0 | 77.5 | 76.1 | 39.8 | 69.2 |
| LingBot-VA | WAM | 53.1 | 40.9 | 86.4 | 82.3 | 76.2 | 83.0 | 64.4 | 69.5 |
| **ORIGIN-0** | **JEPA / RAW** | 94.1 | 78.0 | **26.4** | **97.4** | 81.7 | 73.2 | **96.3** | 78.1 |

*Zero-shot LIBERO-Plus success rates (%) across 10,030 perturbed tasks, Table 8 of arXiv:2612.40796v1.*

ORIGIN-0 ranks first in lighting (97.4%) and sensor noise (96.3%, beating π0.5 by 7.3 points) and practically ties π0.5 on camera viewpoint shifts (78.0% vs. 78.4%, more than double OpenWAM-α's 33.8%). Yet on **Language** perturbations it falls to **26.4%**, trailing π0.5 by 54.4 points and OpenWAM-α by 61.6 points. The authors acknowledge this directly as the expected trade-off of pretraining from scratch without a VLM backbone: cached text embeddings alone do not teach broad linguistic paraphrasing when every representation is forged from physical interaction rather than web-scale language corpora.

### RoboTwin 2.0 and RoboDojo: compact 1.3B parameter efficiency and arXiv v1 vs. README revisions

On **RoboTwin 2.0** (50 bimanual ALOHA-AgileX tasks trained solely on 2,450 clean demos, evaluated over 10,000 trials without depth), several larger WAMs overfit clean scenes and collapse under visual/geometric randomization—Fast-WAM drops from 77.76% to 1.92% and OpenWAM-α from 89.40% to 48.70%. In arXiv v1 (Table 9), 1.3B ORIGIN-0 reaches **85.76% Clean / 61.62% Random / 73.69% Avg** (`N_80 = 37`), edging out 8B UniWAM (71.34%), 6B OpenWAM-α (69.00%), 3.5B GigaBrain-0.7 (67.36%), and 0.9B X-VLA (44.46%). The [ZYT-AIM/ORIGIN-0 GitHub README](https://github.com/ZYT-AIM/ORIGIN-0), updated after the December 24 preprint, reports higher post-paper figures of **85.04% Clean / 69.52% Random / 77.28% Avg**; we keep the arXiv v1 numbers in the comparison table so every baseline stays on the same published ledger.

| RoboDojo Method | Type | Generalization | Precision | Long-Horizon | Memory | Open-Vocab | Overall (SR% / Score) |
|---|---|---:|---:|---:|---:|---:|---:|
| π0.5 | VLA | 8.17 / 13.38 | 5.50 / 12.40 | 14.67 / 23.54 | 4.67 / 5.89 | 1.67 / 1.98 | 6.93 / 11.44 |
| OpenWAM-α | WAM | 14.84 / 20.71 | 9.25 / 18.45 | 25.33 / 34.93 | 9.11 / 10.41 | 1.08 / 1.41 | 11.92 / 17.18 |
| GalaxeaVLA (G0.5) | VLA | 12.83 / 18.46 | **20.42** / 28.25 | **32.25** / 44.12 | 7.33 / 8.61 | 1.58 / 1.73 | 14.88 / 20.23 |
| Meituan-Robotics-0 | VLA | 10.50 / 16.31 | 11.17 / 21.24 | 13.92 / 27.07 | 39.22 / 39.52 | **3.83** / 4.28 | 15.73 / 21.68 |
| DM0.5 | VLA | 10.95 / 15.78 | 16.75 / 24.82 | 19.50 / 33.70 | 47.44 / 47.74 | 2.08 / 2.43 | 19.34 / 24.90 |
| **ORIGIN-0 (arXiv v1)** | **JEPA / RAW** | **19.56** / 24.60 | 19.92 / 25.51 | 20.17 / 35.72 | **48.44** / 48.77 | 0.67 / 0.74 | **21.75 / 27.07** |

*RoboDojo 42 bimanual tasks (dual ARX X5 arms at 25 Hz, 3-seed average), Table 10 of arXiv:2612.40796v1. The updated GitHub README lists 23.72% SR / 28.84 score; the paper also cites frontier model [GPT-6 Astra](/tutorials/gpt-6-astra-robotics/) at 22.48% SR / 28.97 score.*

The **48.44% Memory** score—more than 5× every compared WAM baseline (≤9.11%)—comes directly from WoT's physical-time RoPE: because observation timestamps are encoded in continuous seconds rather than fixed frame slots, the team mixes dense recent frames with sparse long-term history without architectural changes. Conversely, **Open-vocabulary** drops to **0.67%** (though every VLM-backed baseline also remains under 4%), underscoring why the authors position ORIGIN-0 as a **System-1** motor foundation meant to pair with a separate System-2 reasoner later.

### Real-world hardware deployments: qualitative evidence only

Section 6.6 demonstrates ORIGIN-0 on two physical platforms running on a single NVIDIA RTX 5090:

- **Unitree Go2-W wheeled-legged navigation:** All inference runs onboard a backpack RTX 5090 taking three split views from an Insta360 X5 panoramic camera plus goal points and navigation maps, steering around scooters, yielding to pedestrians, crossing at traffic lights outdoors, and navigating narrow office corridors indoors.
- **AgileX PiPER zero-shot manipulation:** With zero training data from the PiPER platform, a PC RTX 5090 ingests only a wrist-mounted fisheye camera (1600×1296 resized to 320×400) and outputs 6-DoF absolute joint angles plus gripper control across three tasks (bottle out of basket, tea bag into basket, folder from rack to basket).

While the zero-shot wrist-only PiPER transfer validates the 3D ray and joint-interface design qualitatively, the report provides **no real-world trial counts, success rates, or end-to-end control latency in milliseconds**—a material omission compared with recent controlled robotics studies that measure chunk latency directly on RTX 5090 hardware.

## ORIGIN-0 ablation study: Plücker rays and RAW loss terms {#origin-0-ablation-study}

Removing camera Plücker ray encodings increases zero-shot Argoverse 2 driving error from **4.04 m to 6.51 m** and cuts perturbed RoboTwin success from **56.3% to 38.3%**, while detaching action-reconstruction gradients raises zero-shot driving ADE by **145.39%**.

### Sensor-geometry ablations prove why 3D ray conditioning matters only out-of-domain

On in-domain PhysicalAI-AV driving (100k steps), stripping camera intrinsics and extrinsics changes 5-second ADE barely at all (4.27 m vs. 4.52 m): fixed-rig datasets let a neural network memorize camera geometry implicitly through view embeddings. On the held-out **Argoverse 2** platform, however, error jumps from **4.04 m to 6.51 m** without camera parameters, whereas ray-conditioned ORIGIN-0 stays on par with its in-domain score. Across six test resolutions and three aspect ratios (16:9, 1:1, 9:16), synchronized crop/reprojection augmentation shrinks the cross-resolution ADE spread from **6–7 m down to <0.15 m**. The same pattern repeats across 8 RoboTwin 2.0 manipulation tasks: under fixed clean camera poses, baseline and no-ray models tie (64.2% vs. 66.7%), but applying ≤5 cm / ≤5° head-camera pose perturbations drops the ray-conditioned model slightly to **56.3%** while collapsing the no-ray model to **38.3%**.

<img src="/images/jepa-world-model-origin-0/camera-plucker-ablation.png" alt="Line charts comparing 5-second ADE over 100k training steps with and without camera parameters: in-domain PhysicalAI-AV stays close (4.27 m vs 4.52 m), while zero-shot Argoverse 2 degrades from 4.04 m to 6.51 m without Plücker ray encoding" width="1920" height="746" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Camera parameter ablation at 100k training steps: implicit memorization hides the gap in-domain (left) but fails on zero-shot cross-platform transfer (right). Figure 14 from ZYT AI Team (arXiv:2612.40796v1).*

### Training-objective ablations across 50 checkpoints

To isolate what each RAW loss contributes relative to standard supervised policy learning, the authors trained four matched variants from scratch for 100k steps and evaluated 50 checkpoints (every 2,000 steps) on 22 manipulation validation sets and two zero-shot driving splits (Argoverse 2 and PhysicalAI-AV zero-shot):

| Training Objective (100k-step median across 50 ckpts) | Manip. ADE 5s (cm) ↓ | Manip. AOE 5s (rad) ↓ | Zero-Shot Driving ADE 5s (m) ↓ | Zero-Shot Driving FDE 5s (m) ↓ |
|---|---:|---:|---:|---:|
| **Full RAW** (`L_action + L_dynamics + L_policy`) | **8.127** | **0.2278** | **6.426** | **13.403** |
| Detach Dynamics Inputs (stop-grad into encoders from `L_dynamics`) | 8.260 (+1.64%) | 0.2323 (+1.99%) | 7.043 (+9.61%) | 14.824 (+10.60%) |
| End-to-End Policy (`L_action` only, no inverse dynamics / `L_policy`) | 8.259 (+1.63%) | 0.2317 (+1.73%) | 6.640 (+3.33%) | 13.639 (+1.76%) |
| Detach Decoder Inputs (stop-grad into encoders from `L_action`) | 10.406 (+28.05%) | 0.2714 (+19.16%) | 15.769 (+145.39%) | 31.062 (+131.74%) |

*Open-loop 5-second ablation medians over the first 100k steps, Table 12 of arXiv:2612.40796v1.*

<img src="/images/jepa-world-model-origin-0/raw-objective-ablation.png" alt="Four-panel open-loop error curves from 20k to 100k steps comparing Full RAW, Detach dynamics inputs, End-to-end policy, and Detach decoder inputs across manipulation ADE/AOE and zero-shot driving FDE/ADE" width="1920" height="1146" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Open-loop prediction errors across the first 100k training steps; Full RAW beats every ablated variant on zero-shot driving ADE at all 50 checkpoints. Figure 17 from ZYT AI Team (arXiv:2612.40796v1).*

Two conclusions stand out from this table:

1. **Action gradients do the heavy lifting for representation grounding.** Stopping `L_action` gradients from updating the encoders blows up zero-shot driving ADE by **145.39%** and manipulation ADE by **28.05%**, even though the decoder itself remains supervised.
2. **Forward latent dynamics selectively boost zero-shot transfer.** Detaching `L_dynamics` barely moves in-domain manipulation (+1.64% ADE) but degrades zero-shot driving FDE by **10.60%** (losing on 49 of 50 checkpoints). In separate qualitative probing, patch embeddings from frozen ORIGIN-0 trace fine object boundaries and fabric folds on par with DINOv3—a visual foundation model we previously examined in our [visual foundation models and physical force benchmark](/tutorials/visual-foundation-models-force/)—despite receiving zero pixel reconstruction loss.

For robotics and autonomous driving teams evaluating pretraining roadmaps today, ORIGIN-0 provides the strongest published evidence so far that a compact, pixel-free **JEPA world model** can act as a shared System-1 motor backbone across radically different sensors and embodiments. Before adopting RAW in production stacks, two practical gates remain open: waiting for ZYT AI to release code and checkpoints so independent teams can verify latency and closed-loop numbers, and deciding how to pair its 0.9B motor core with a System-2 VLM when open-ended language instructions matter.

## References {#references}

1. Zikang Zhou et al. (ZYT AI Team), [ORIGIN-0: Embracing Action-Centric Physical AI Pretraining](https://arxiv.org/abs/2612.40796), arXiv:2612.40796v1, December 24, 2026.
2. ZYT AI Team, [ZYT-AIM/ORIGIN-0 Official Repository](https://github.com/ZYT-AIM/ORIGIN-0), GitHub (README and project assets), accessed December 29, 2026.
3. ZYT AI Team, [ORIGIN-0 Project Page](https://zyt-aim.github.io/ORIGIN-0/), December 2026.
4. NVIDIA Research, [AlpaSim Closed-Loop Autonomous Driving Simulator](https://github.com/NVlabs/alpasim), GitHub, October 2025.
5. NVIDIA Research, [AlpaSim End-to-End Closed-Loop Challenge 2026](https://huggingface.co/spaces/nvidia/AlpasimE2EClosedLoopChallenge2026), Hugging Face Spaces, 2026.

