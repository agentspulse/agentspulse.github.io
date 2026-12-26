---
layout: article-sky
article_variant: research-review
lang: en
title: "INTACT-Zero Architecture, Release Limits, and Roll-JEPA Comparison"
seo_title: "INTACT-Zero Architecture, Limits & vs Roll-JEPA"
description: "Technical audit of INTACT-Zero: its ~18M sim-to-real policy, INTACT-JEPA and SADL architecture, missing code and weights, and comparison vs Roll-JEPA."
keywords: "intact zero, intact jepa, sim to real, real robot"
tags: [embodied-ai, jepa, world-models, sim-to-real, robotics, manipulation]
categories: [frontier-research]
permalink: /tutorials/intact-zero-architecture/
thumbnail: "/images/intact-zero-architecture/cover.jpg"
og_image: "/images/intact-zero-architecture/cover.jpg"
date: 2026-12-26
last_modified_at: 2026-12-26
author_name: "AgentsPulse Editorial Team"
cover_alt: "Dual-Arm AgileX Piper robot arranging colored JEPA letter blocks on a white tabletop with center and wrist cameras during an INTACT-Zero rollout"
cover_width: 1280
cover_height: 720
zoomable_images: true
review_eyebrow: "Embodied AI architecture & release audit"
research_scope: "Roboparty/INTACT-Zero site & commit history (December 23, 2026) · Upstream zju3dv/INTACT-JEPA (arXiv:2607.26056v2) & zju3dv/SADL (arXiv:2611.21596) · Same-week comparator teee000/Roll-JEPA (arXiv:2612.37438)"
scope_note: "Audited December 26, 2026 against the Roboparty/INTACT-Zero static site, Git history, upstream INTACT-JEPA and SADL repositories, and Roll-JEPA's public repository. INTACT-Zero model weights, training scripts, simulation scenes, and quantitative success-rate tables are not publicly released; real-robot latency and trajectory counts are self-reported by RoboParty Lab."
dek: "RoboParty Lab's INTACT-Zero pairs a ~18M-parameter policy trained on 500–1,000 simulated trajectories per task with 61 minutes of uncut real-robot video at ~5 ms RTX 5060 latency, yet the public repo ships only static web media while runnable code lives upstream in INTACT-JEPA, SADL, and same-week peer Roll-JEPA."
key_takeaways:
  - "INTACT-Zero reports a ~18M-parameter policy trained from scratch on 500–1,000 pure-simulation trajectories per task using three 320x240 RGB cameras (head, left wrist, right wrist) and deployed zero-shot onto Dual-Arm AgileX Piper and Tianji Gento Luna V3.0 at ~5 ms on an RTX 5060."
  - "Git history on Roboparty/INTACT-Zero shows commit de60f2ff ('Simplify README', December 23 at 12:29 UTC) deleted the 'Coming Soon' entries for training code, weights, and technical report before a history squash 27 minutes later; as of December 26, only static HTML and MP4/JPG rollout media are public."
  - "The runnable technical lineage sits in two MIT-licensed upstream repos from the same ZJU/RoboParty group: zju3dv/INTACT-JEPA (arXiv:2607.26056, 95.61% Direct macro SR across four LeWM simulation tasks at 3.9–4.8 ms with zero search) and zju3dv/SADL (arXiv:2611.21596, cutting 10-seed representation collapse from 50% to 0%)."
  - "Compared against same-week open-source peer Roll-JEPA (arXiv:2612.37438, ~20M LIBERO inference policy, 96.7%/97.3% on 40 LIBERO tasks in ~2 hours on one RTX 5090, and 50-trial AgileX PiPER real-robot ablations), INTACT-Zero pushes further on zero-shot sim-to-real transfer while trailing on open reproducibility and quantitative reporting."
  - "All five uncut INTACT-Zero recordings (61m 57s total) run on plain white or blue studio tabletops—with Luna V3's AirPods case seated in a fixed 3D-printed cradle—and omit per-task trial counts, success rates, and frozen-world-model MPC ablations."
article_toc:
  - id: "intact-zero-architecture"
    label: "INTACT-JEPA & SADL Architecture"
  - id: "intact-zero-sim-to-real-hardware"
    label: "Sim-to-Real Setup & Uncut Rollouts"
  - id: "intact-zero-code-and-weights"
    label: "Code, Weights & Runnable Repos"
  - id: "intact-zero-vs-roll-jepa"
    label: "INTACT-Zero vs Roll-JEPA"
  - id: "intact-zero-limits"
    label: "Missing Metrics & Tabletop Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/physical-agents-world-action-models/"
    title: "Agents Enter the Physical World: From VLA Policies to World Action Models"
    description: "How latent world models and action policies trade off pretraining scale, latency, and physical generalization."
  - url: "/tutorials/world-action-model-architecture/"
    title: "World Action Model Architecture: The 72 Attention Heads That Steer Robot Manipulation"
    description: "Internal mechanics of world-action models versus compact JEPA-based control policies."
  - url: "/tutorials/libero-benchmark-results/"
    title: "LIBERO Benchmark Results: Why 98% No Longer Ranks VLA Models"
    description: "Benchmark saturation context for interpreting Roll-JEPA's 96.7%–97.3% LIBERO and 86.1% LIBERO-Plus scores."
---

RoboParty Lab and Zhejiang University PhD researcher Junhan Sun published **INTACT-Zero** (`INTACT-zero`) on December 23, 2026: a compact ~18M-parameter manipulation policy trained from scratch on 500–1,000 simulated trajectories per task and transferred zero-shot to physical dual-arm robots at ~5 ms inference latency on a consumer NVIDIA RTX 5060. The showcase includes 61 minutes and 57 seconds of uncut 1x real-time robot video across four contact-rich tasks plus a three-task co-trained policy, yet the public `Roboparty/INTACT-Zero` repository ships zero model weights, zero training code, and zero per-task success-rate tables.

For robotics engineers tracking compact [world action models](/tutorials/physical-agents-world-action-models/) as an alternative to multi-billion-parameter VLAs, that split between visual proof and missing code creates an immediate practical question: how does the underlying **INTACT JEPA** mechanism actually work, what can be reproduced today, and how does it compare with Tianjin University's **Roll-JEPA**—a ~20M-parameter JEPA robot policy released one day earlier with a paper, LIBERO code, and 50-trial real-robot scores on the exact same AgileX Piper hardware? This audit belongs to the [AgentsPulse frontier research archive](/), building on our analyses of [world action model internals](/tutorials/world-action-model-architecture/) and [robot world model failure modes](/tutorials/robot-world-model-simulated-failures/).

## INTACT-Zero architecture: how the INTACT-JEPA and SADL lineage works {#intact-zero-architecture}

**INTACT-Zero** has no standalone technical paper yet, so its verified design lineage comes from two published open-source components by the same Zhejiang University and RoboParty Lab authors: **INTACT** (*Isomorphic Intent-to-Action Learning for Search-Free World Models*, arXiv:2607.26056v2) for zero-search direct action prediction, and **SADL** (*Supply And Demand Loss*, arXiv:2611.21596) for stopping JEPA representation collapse during shared-encoder training.

Standard forward JEPA world models such as LeWM predict future latent states given candidate actions, forcing deployment to run expensive Cross-Entropy Method (CEM) optimization over thousands of sampled action sequences per control step. INTACT keeps the forward JEPA predictor intact so the visual encoder preserves contact geometry and dynamics, then attaches a single conditional action-law predictor `G_η` that shares one four-slot input grammar across both physical transitions and deployment goals:

```text
x_t(m_t) = [ z_t,  m_t,  z_t ⊙ m_t,  A(a_{t-1}) ]
G_η(x_t(m_t)) = p_η(a_t | x_t(m_t))

Local physical intent (attached gradients):  m_t^local = z_{t+1} - z_t
Deployment goal intent (stop-gradient):      m_t^goal  = sg(z_g) - z_t
```

Both calls supervise the same expert action `a_t` through one shared parameter set without adding a direct distance penalty between latent endpoints, without freezing the encoder, and without assuming globally linear latent dynamics. At deployment, evaluating the conditional mean of `G_η` on the current observation embedding `z_t` and target embedding `z_g` outputs an action chunk directly—zero search candidates required—or feeds an optional local CEM pass (`Guarded A`, 128 samples x 3 rounds = 384 candidates, 23.44x fewer than 300x30 CEM's 9,000 candidates).

<img src="/images/intact-zero-architecture/intact-shared-encoder-method.png" alt="Architecture diagram comparing LeWM iterative CEM search against the INTACT search-free actor using goal displacement m_k^goal = z_g - z_k and action history to emit a direct action chunk" width="1672" height="852" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Upstream INTACT-JEPA inference pipeline contrasting iterative latent search in LeWM (top) with the search-free INTACT actor and optional 128x3 local verification (bottom). Source: Junhan Sun et al., zju3dv/INTACT-JEPA (arXiv:2607.26056v2).*

In the audited Official LeWM simulation benchmarks reported in `zju3dv/INTACT-JEPA` (four tasks—PushT, Cube, Reacher, TwoRoom—across three training seeds, three evaluation seeds, and 100 episodes per cell), that shared intent-to-action coupling explains both speed and control accuracy:

| Upstream INTACT-JEPA Setting | Inference &amp; Candidate Budget | PushT | Cube | Reacher | TwoRoom | Macro SR |
|---|---|---:|---:|---:|---:|---:|
| Task-specific E1 Goal-displacement INTACT | Direct (0 search, 3.9–4.8 ms) | 87.44 | 100.00 | 97.33 | 97.67 | **95.61 ± 0.59%** |
| Task-specific E1 Goal-displacement INTACT | Guarded A 128x3 (384 seqs) | 91.56 | 99.67 | 97.56 | 97.56 | **96.58 ± 0.44%** |
| Task-specific E1 Goal-displacement INTACT | Pure CEM 300x30 (9,000 seqs, actor off) | 88.44 | 68.44 | 83.67 | 82.89 | 80.86 ± 0.51% |
| Task-specific E1 History-free ablation | Direct (no previous action) | 85.33 | 99.44 | 93.44 | 98.78 | 94.25 ± 0.08% |
| Shared-encoder E5 Goal-displacement INTACT | Direct (4 tasks, 1 encoder) | 86.11 | 100.00 | 97.22 | 81.56 | **91.22 ± 0.51%** |
| Shared-encoder E5 Goal intent only | Direct (no local physical call) | 81.78 | 100.00 | 88.67 | 69.22 | 84.92 ± 1.86% |
| Shared-encoder E5 LeWM baseline | CEM 300x30 (9,000 seqs) | 74.56 | 67.33 | 83.11 | 39.67 | 66.17 ± 2.67% |

Two numbers in that upstream table bear directly on INTACT-Zero. First, adding the attached physical intent call raises four-task shared-encoder Direct macro success by **+6.31 percentage points** over goal-conditioned imitation alone (84.92% to 91.22%). Second, when the same authors scaled four-task training to all-Flash attention with a shared BatchNorm population in `zju3dv/SADL`, batch-mean subtraction masked collapse inside the encoder `H` even while the projector output `Z` looked well-regularized. Adding SADL's one-sided Supply Regularizer—zero extra trainable parameters and one hyperparameter—cut 10-seed collapse rate from **50% to 0%**, increased epoch-1 encoder effective rank by **3.4–6.4x**, and lifted matched 1-epoch four-task Direct success from **28.2% to 95.6%** across three seeds.

Whether INTACT-Zero's ~18M real-robot policy uses the exact LeWM+INTACT+SADL stack or a modified multi-camera backbone remains unconfirmed until RoboParty Lab publishes the INTACT-Zero architecture specification.

## INTACT-Zero sim to real hardware setup and uncut real robot rollouts {#intact-zero-sim-to-real-hardware}

RoboParty Lab's **INTACT-Zero** project page reports a ~18M-parameter policy trained from scratch—with no pretraining and zero real-world fine-tuning—on **500–1,000 simulated trajectories per task**, feeding three `320x240` RGB cameras into a controller that runs in **~5 ms** on a consumer NVIDIA RTX 5060 GPU across two physical dual-arm platforms.

Inspection of the official simulation media (`media/posters/jepa_sim_poster.jpg`) confirms the exact visual observation layout: three synchronized `320x240` RGB streams labeled `Left Wrist (320x240)`, `Head Camera (320x240)`, and `Right Wrist (320x240)`. That compact low-resolution visual footprint aligns with the ~5 ms single-step policy latency reported for an RTX 5060, though RoboParty Lab does not publish camera-capture or end-to-end control-loop frequency breakdowns.

<img src="/images/intact-zero-architecture/jepa-sim-cameras.jpg" alt="Official INTACT-Zero simulation poster showing three 320x240 RGB camera inputs: Left Wrist, Head Camera, and Right Wrist viewing JEPA letter blocks" width="960" height="268" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Simulation camera layout from the INTACT-Zero repository confirming three 320x240 RGB viewpoints (left wrist, head, right wrist). Source: RoboParty Lab, Roboparty/INTACT-Zero.*

The project site archives five full-length, 1x real-time H.264/AAC MP4 recordings totaling **61 minutes and 57 seconds**, alongside three shorter autonomous recovery clips:

| Recording | Setting | Physical Robot Platform | Resolution | Uncut Duration (1x) | Documented Segments |
|---|---|---|---|---:|---|
| JEPA Letter Block Arrangement | Single-Task | Dual-Arm AgileX Piper | 960x540 | 19:37 | Static resets, dual-pair inversion (`EJ AP`), live human perturbation at 16:30 |
| Bimanual Rubik's Cube Face Turn | Single-Task | Dual-Arm AgileX Piper | 960x540 | 20:11 | Front-side camera, high-angle camera A and B |
| Upright Whiteboard Marker Insertion | Single-Task | Dual-Arm AgileX Piper | 960x540 | 11:50 | Blue, red, black markers, multi-marker clearing |
| Fine-Grained AirPods Case Insertion | Single-Task | Tianji Gento Luna V3.0 | 1280x720 | 03:37 | Insert and close lid across initial, mid-session, and late resets |
| 3-Task Co-Trained Policy | Single-Policy Multi-Task | Dual-Arm AgileX Piper | 1280x720 | 06:42 | Cube (00:02–02:17), Marker (02:29–03:52), JEPA blocks (04:05–06:42) |

Three recovery clips on Dual-Arm AgileX Piper highlight closed-loop reactions under disturbances: a 0:39 clip showing table re-grasp and second-turn alignment on the Rubik's Cube, a 0:42 clip where the policy corrects an initial wrong-direction cube twist via consecutive in-air turns, and a 0:32 clip tracking JEPA letter blocks pushed continuously by a human hand. In social discussion, the phrase "one-shot demonstration" caused confusion among readers expecting single-demonstration learning; the author clarified it referred to a single uncut camera take rather than one-shot training, since each task uses 500–1,000 simulated trajectories.

## INTACT-Zero code, weights, and what you can actually run today {#intact-zero-code-and-weights}

Cloning `Roboparty/INTACT-Zero` on December 26, 2026 gives you only an Apache-2.0 static website (`index.html`, CSS/JS assets, and MP4/JPG rollout media)—no model checkpoints, no training or inference scripts, no simulation scenes for AgileX Piper or Luna V3, and no technical report.

Git commit history explains why early readers expected code to follow immediately. On December 23 at `12:29:49Z`, commit `de60f2ff` (`Simplify README`) removed the `Code & Weights: Coming Soon` badge along with two status lines promising `[Coming Soon] Training & Inference Code` and `[Coming Soon] Pretrained Checkpoints & Technical Report`. Twenty-seven minutes later (`12:57:08Z`), the default branch was squashed into a single `Initial commit` (`d592ca1a`), leaving a minimal README linking to the live demo site and Apache-2.0 license.

That leaves three distinct repositories across the ZJU/RoboParty JEPA lineage, each with a different reproducibility boundary:

| Repository | License | What Is Actually Public (Dec 26, 2026) | Environments Supported |
|---|---|---|---|
| `Roboparty/INTACT-Zero` | Apache-2.0 | Static demo page and 61m 57s of uncut 1x H.264/AAC real-robot videos | None packaged (demos show AgileX Piper &amp; Luna V3) |
| `zju3dv/INTACT-JEPA` | MIT | Full PyTorch training/eval code, Direct/CEM/Guarded-A solvers, 72 paper checkpoints (`INTACT-JEPA/INTACT` on Hugging Face) | 4 LeWM sim benchmarks (PushT, Cube, Reacher, TwoRoom) |
| `zju3dv/SADL` | Open source (PyTorch) | Full PyTorch training/eval code for INTACT and LeWM with Supply And Demand Loss, Hugging Face checkpoints (`DavidSunok/SADL`) | 4 LeWM sim benchmarks (PushT, Cube, Reacher, TwoRoom) |

Engineers who want to test the search-free INTACT control mechanism right now can run the upstream `zju3dv/INTACT-JEPA` stack on Ubuntu 22.04 with Python 3.10, PyTorch 2.6.0, and CUDA 12.4:

```bash
git clone https://github.com/zju3dv/INTACT-JEPA.git
cd INTACT-JEPA
bash scripts/install.sh cu124
source .venv/bin/activate
cp .env.example .env
# Set local dataset and output directories in .env
source scripts/fleet_env.sh
"$INTACT_PYTHON" scripts/verify_install.py --require-cuda

# Download verified paper checkpoints and evaluate Direct (zero-search) control
bash scripts/download_paper_checkpoints.sh waypoint_intact all
bash scripts/eval_paper_matrix.sh goal_intact pusht 3072 42 100
```

For fast verification of the newer shared-BatchNorm SADL regularizer on a single GPU, `zju3dv/SADL` provides a 10-episode checkpoint check directly from Hugging Face:

```bash
git clone https://github.com/zju3dv/SADL.git
cd SADL
python -m pip install -r requirements.txt
hf download DavidSunok/SADL --include "checkpoints/intact/four_task/seed3072/reacher/*" --local-dir hf
hf download DavidSunok/SADL datasets/reacher.h5 --local-dir hf
python evaluate.py --checkpoint hf/checkpoints/intact/four_task/seed3072/reacher \
  --task reacher --data-dir hf/datasets --planner direct --seeds 0 --episodes 10
```

Neither upstream repository packages the dual-arm AgileX Piper simulator, the Luna V3 scene, or the domain-randomization pipeline used to generate INTACT-Zero's 500–1,000 simulated trajectories per task. Readers tracking Junhan Sun's separate December 13 social post claiming to have "completely solved JEPA" should also keep the two distinct: as of December 26, Sun has not labeled INTACT-Zero as that promised release.

## INTACT-Zero vs Roll-JEPA: 18M sim-only demos vs 20M open benchmarks {#intact-zero-vs-roll-jepa}

One day before **INTACT-Zero** appeared, researchers from Tianjin University, HKUST, and SUAT released **Roll-JEPA** (`teee000/Roll-JEPA`, arXiv:2612.37438)—a similarly compact JEPA robot manipulation policy tested on the exact same AgileX Piper arm—making the pair a clean side-by-side test of two competing priorities in lightweight robot learning: zero-shot **sim to real** transfer versus open quantitative benchmarking.

Roll-JEPA takes a different architectural route from INTACT. A shared ResNet-18 visual encoder maps a `224x224x3` frame to a single `384-D` latent token; during training, a recurrent latent predictor `P_ψ` rolls the state forward over short blocks of expert actions and matches only the final predicted latent against the future observation, while dual action heads supervise expert actions at both endpoints. Action supervision counters representation collapse without a separate target encoder, stop-gradient, or explicit anti-collapse regularizer. At deployment, Roll-JEPA discards the latent predictor entirely and executes directly from the current wrist camera (`robot0_eye_in_hand`), seven proprioceptive values, and a learned task ID.

<img src="/images/intact-zero-architecture/roll-jepa-architecture.png" alt="Roll-JEPA architecture diagram showing a shared encoder mapping 224x224x3 images to a 384-D token, a shared latent predictor unrolling over expert action blocks, and dual action heads" width="2100" height="1182" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Roll-JEPA training architecture combining multi-step latent prediction with dual action supervision; the predictor is dropped at inference. Source: Fan Yang et al., teee000/Roll-JEPA (arXiv:2612.37438).*

| Dimension | INTACT-Zero (RoboParty Lab / ZJU) | Roll-JEPA (Tianjin Univ. / HKUST / SUAT) |
|---|---|---|
| Release Date | December 23, 2026 | December 22, 2026 |
| Parameter Count | ~18M (self-reported) | 23–28M across 5 sim suites (~20M / 19.88M LIBERO inference policy) |
| Visual Input | 3x `320x240` RGB (head + left/right wrist) | `224x224` RGB (LIBERO base uses wrist view + 7-D proprio + task ID) |
| Training Data Regime | 500–1,000 pure-simulation trajectories/task; zero real-robot data | Benchmark sim datasets; real-robot AgileX Piper trained on real-robot demos |
| Real-Robot Evidence | 61m 57s uncut 1x videos on AgileX Piper &amp; Luna V3; no quantitative SR table | AgileX Piper 50-trial ablations: plug insertion **58% → 68%**, block stacking **64% → 76%** |
| Simulation Benchmarks | None published for INTACT-Zero (upstream INTACT-JEPA: 95.61% across 4 LeWM tasks) | LIBERO 40 tasks **96.7%** base (1,934/2,000, ~2h on 1x RTX 5090) / **97.3%** aug (**86.1%** zero-shot LIBERO-Plus); RoboTwin 2.0 **86.3%** clean / **83.7%** rand; Meta-World MT50 **91.7%**; DexJoCo **64.3%** |
| Public Artifacts (Dec 26) | Demo website &amp; MP4 videos only; no paper, code, or weights | Full arXiv paper (`2612.37438`), project page, runnable LIBERO training/eval code &amp; ModelScope data pipeline |

Comparing both projects clarifies what each proves today. Roll-JEPA gives robotics teams immediately reproducible code and a striking representation-compression result: in closed-loop LIBERO testing, its policy succeeded in **113 of 120 trials** using only the top **32 principal components** of its 384-D visual token with no retraining—though as we documented in our [LIBERO benchmark saturation analysis](/tutorials/libero-benchmark-results/), high single-suite LIBERO numbers need randomized transfer tests such as LIBERO-Plus (where Roll-JEPA's augmented checkpoint holds 86.1%) and physical trials. On the other hand, Roll-JEPA's real-world AgileX Piper tests still require real-robot demonstrations, whereas INTACT-Zero specifically demonstrates pure-simulation zero-shot deployment across multi-step contact tasks like Rubik's Cube twisting and AirPods insertion—a harder transfer gap closely related to [video-trained navigation VLAs](/tutorials/navigation-vla-gear-nav/) and [sparse-keypose robot manipulation](/tutorials/llm-based-robot-manipulation/).

## INTACT-Zero limits: missing success rates, tabletop setup, and dynamics tests {#intact-zero-limits}

Four concrete gaps limit how far engineering teams can extrapolate from **INTACT-Zero**'s uncut videos today: no quantitative per-task success-rate statistics, tightly controlled monochrome tabletop workspaces, undisclosed simulation engineering cost, and no ablation separating learned world dynamics from closed-loop imitation.

**Unmeasured trial statistics.** Long uncut footage prevents cherry-picking a single lucky clip, yet video alone leaves total trial counts, retry rates, and failure taxonomy unmeasured. Across the five recordings, RoboParty Lab publishes durations and chapter timestamps rather than an `N`-trial score table—leaving no quantitative basis to compare INTACT-Zero against diffusion policies, Roll-JEPA's 50-trial AgileX Piper ablations, or larger [world model architectures such as Atlas](/tutorials/atlas-world-model-architecture/).

**Controlled monochrome workspaces.** Direct inspection of the official rollout frames shows clean laboratory geometry that narrows the visual sim-to-real gap. All AgileX Piper evaluations take place on a plain white tabletop framed by gray curtains; on the Tianji Gento Luna V3.0 platform, the AirPods case sits inside a fixed gray 3D-printed mount on a uniform blue cloth with fiducial markers visible on both gripper wrists. Cluttered benches, shifting lighting, reflective surfaces, and unseen object instances remain untested in public footage.

<img src="/images/intact-zero-architecture/airpods-luna-setup.jpg" alt="Tianji Gento Luna V3.0 dual-arm robot inserting an AirPod into a case mounted in a fixed gray 3D-printed cradle on a solid blue tabletop with fiducial markers on the gripper wrists" width="1280" height="720" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Luna V3 AirPods insertion workspace showing the uniform blue tabletop, fixed 3D-printed case cradle, and wrist fiducial markers. Source: RoboParty Lab, Roboparty/INTACT-Zero.*

**Undisclosed simulator build cost.** Removing real-robot teleoperation shifts engineering effort into simulator construction. RoboParty Lab reports 500–1,000 simulated trajectories per task, while omitting how long it took to model contact friction, gripper compliance, object meshes, and visual randomization for the Rubik's Cube, whiteboard markers, and AirPods hinge—or how much compute generated those rollouts.

**Unisolated world-model dynamics.** Closed-loop recovery clips are consistent with both learned world dynamics and perturbation-trained imitation. As robotics practitioners noted on the project's technical thread, a compact closed-loop imitation policy trained with perturbation data can re-grasp a dropped cube from visual feedback alone. Separating genuine dynamics learning from task-specific imitation requires the exact control protocol already used in upstream `zju3dv/INTACT-JEPA`: freezing the visual encoder and forward predictor, removing the policy head, and planning with CEM toward an unseen goal image (such as spelling `PAJE` instead of `JEPA`), alongside shuffled-action and action-free predictor controls.

For teams deciding what to adopt right now, the split is straightforward: treat INTACT-Zero as an unverified hardware proof of concept until code, simulation configs, and `N`-trial metrics are published; use `zju3dv/INTACT-JEPA` and `zju3dv/SADL` to study search-free goal-displacement control and shared-BatchNorm collapse fixes on LeWM benchmarks; and use `teee000/Roll-JEPA` if you need an open ~20M JEPA manipulation codebase with runnable LIBERO scripts today.

## References {#references}

1. RoboParty Lab & Junhan Sun, *INTACT-zero · Zero-Shot Sim-to-Real Robot Demonstrations* (official project site & Apache-2.0 repository, Dec 23, 2026): [roboparty.github.io/INTACT-Zero](https://roboparty.github.io/INTACT-Zero/) · [github.com/Roboparty/INTACT-Zero](https://github.com/Roboparty/INTACT-Zero) (including `Simplify README` commit [`de60f2ff`](https://github.com/Roboparty/INTACT-Zero/commit/de60f2ffadfb0477438c60942483e8e3d929224d))
2. Junhan Sun, Hao Zhao, Guofeng Zhang et al., *INTACT: Isomorphic Intent-to-Action Learning for Search-Free World Models* (arXiv:2607.26056v2, Dec 3, 2026; MIT repository & audited results): [arxiv.org/abs/2607.26056](https://arxiv.org/abs/2607.26056) · [github.com/zju3dv/INTACT-JEPA](https://github.com/zju3dv/INTACT-JEPA)
3. Junhan Sun, Yigui Feng, Mingzhe Liu et al., *SADL: On the Demand-Supply Geometry of Representation Collapse* (arXiv:2611.21596, Nov 16, 2026; official PyTorch repository): [arxiv.org/abs/2611.21596](https://arxiv.org/abs/2611.21596) · [github.com/zju3dv/SADL](https://github.com/zju3dv/SADL)
4. Fan Yang, Yuting Su, Yuncheng You et al., *Roll-JEPA: Compressing the World Without Losing Control* (arXiv:2612.37438, Dec 22, 2026; official repository & LIBERO reproduction guide): [arxiv.org/abs/2612.37438](https://arxiv.org/abs/2612.37438) · [github.com/teee000/Roll-JEPA](https://github.com/teee000/Roll-JEPA)
5. Technical discussion on ablations, frozen world-model MPC, and generalization controls (Dec 24–25, 2026): [Roboparty/INTACT-Zero #10](https://github.com/Roboparty/INTACT-Zero/issues/10)



