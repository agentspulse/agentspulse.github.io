---
layout: article-sky
article_variant: research-review
lang: en
title: "Robot Use Agent Benchmarks: Inside RUA-R1's 7-Simulator RL Stack"
seo_title: "Robot Use Agent Benchmarks: RUA-R1 vs GPT-6 Astra"
description: "How RUA-R1 trains a 27B open-weight robot use agent across 7 simulators with zero demos—reaching 80.0% across four suites and 3.1× faster real-robot runs."
keywords: "robot use agent, rua r1, robot use agents, pear robot use agent, open robot use agent, reinforcement learning robotics simulation"
tags: [robotics, embodied-ai, benchmarks, reinforcement-learning]
categories: [research]
permalink: /tutorials/robot-use-agent-rua-r1/
thumbnail: "/images/robot-use-agent-rua-r1/cover.jpg"
og_image: "/images/robot-use-agent-rua-r1/cover.jpg"
date: 2026-12-27
last_modified_at: 2026-12-27
author_name: "AgentsPulse Editorial Team"
cover_alt: "RUA-R1 overview figure showing seven training simulators across 10 robot morphologies and 13,890 scenes, the RUA-Harness, DAGPO, and RUA-Infra co-design, zero-shot physical transfer on Franka FR3, ARX X5, and YAM robots, and five summary charts comparing simulation success, simulator scaling, general VLM retention, real-world task time, and episode token use"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Embodied RL & RUA benchmarks"
research_scope: "arXiv 2612.41437v1 “RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents” (Dec 24, 2026, 45 pages, main text and Appendices A–F) · RLinf/RUA-R1 Hugging Face model card · RLinf & RPent reproduce/rua-r1 repositories · rua-r1.github.io project page, all read Dec 27, 2026"
scope_note: "Written three days after the preprint appeared. All simulation, general VLM, and physical-robot numbers are author-reported under the protocols noted beside each table; we found no independent third-party rerun yet and did not run any checkpoint ourselves."
dek: "RUA-R1 post-trains Qwen3.8-27B into a robot use agent with zero demonstration trajectories, using online reinforcement learning across seven physics simulators. It averages 80.0% across four shared manipulation benchmarks, loses only 0.7 points from LIBERO to perturbed LIBERO-PRO, and matches GPT-6 Astra on paired real-robot trials in a third of the time—while exposing clear remaining ceilings on high-precision bimanual work."
key_takeaways:
  - "Trained purely with online RL on Qwen3.8-27B across 7 simulators, 5 physics engines, 10 morphologies, and 13,890 scenes (11,000 H100 GPU-hours), Apache-2.0 RUA-R1 averages 80.0% across LIBERO, LIBERO-PRO, RoboLab-120, and RoboTwin 2.0—up 60.1 points over the base model and 9.7 points over SFT-trained Lento 1.0."
  - "In controlled scaling tests at matched LIBERO convergence, adding even two tasks from a second simulator cut the LIBERO-to-LIBERO-PRO OOD drop by 81% (−6.4 pp to −1.2 pp), and scaling to seven simulators flipped the matched gap to +2.0 pp while cutting required LIBERO episodes by 2.3×."
  - "RUA-Harness (calibrated SAM 3 + RGB-D 3D unprojection and 4-action chunking), DAGPO (three-policy off-policy correction and frontier sampling), and RUA-Infra (episode-level slot release and fast-pool braking over a 20.4× runtime skew) drive a 4.7× drop in episode token cost versus PEAR-27B."
  - "Zero-shot on physical Franka FR3 hardware, RUA-R1 scored 8/10 on drawer opening (vs. 9/10 for GPT-6 Astra), 10/10 on cup nesting (tied), and finished multi-object sorting in 67.5 s versus 207.3 s for cloud Astra (3.1× faster), while keeping general VLM scores intact at 81.96%."
  - "Weak spots remain visible in the full nine-suite breakdown: RUA-R1 scores 13.7% on bimanual RoboDojo (0.0% on Precision, 2.5% on Long-Horizon vs. 39.5% for GPT-6 Astra) and 34.0% on the unseen RoboUniverse simulator (20.0% bimanual)."
article_toc:
  - id: "robot-use-agent-benchmarks"
    label: "9-Suite Benchmarks"
  - id: "reinforcement-learning-robotics-simulation"
    label: "Why 7 Simulators"
  - id: "rua-r1-architecture"
    label: "System Architecture"
  - id: "rua-r1-token-efficiency"
    label: "Tokens & Test-Time Scaling"
  - id: "rua-r1-real-robot-transfer"
    label: "Real Robot & Latency"
  - id: "open-robot-use-agent-limits"
    label: "Limits & Deployment"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/gpt-6-astra-robotics/"
    title: "GPT-6 Astra Robotics: RoboLab-120 Results and Latency"
    description: "NVIDIA's benchmark of GPT-6 Astra as a robot policy: 74.8% success at 18.56 seconds per API call."
  - url: "/tutorials/libero-benchmark-results/"
    title: "LIBERO Benchmark Results: Why 98% No Longer Ranks VLAs"
    description: "Why specialized VLA policies saturate LIBERO and collapse to 0% on perturbed LIBERO-PRO."
---
RUA-R1 pushes an open-weight 27B robot use agent to an 80.0% average success rate across four manipulation suites—with zero demonstration trajectories and zero supervised fine-tuning. Released on December 24, 2026 by researchers from Tsinghua University, Striding AI, and Infinigence-AI (arXiv:2612.41437, Apache-2.0), the policy post-trains [Qwen3.8-27B](/tutorials/qwen-3-8-27b/) purely through online reinforcement learning across seven physics simulators, holds 88.3% zero-shot on perturbed LIBERO-PRO (just 0.7 points below standard LIBERO), and matches cloud [GPT-6 Astra](/tutorials/gpt-6-astra-robotics/) on paired physical Franka FR3 tasks while running 3.1× faster end to end.

Unlike low-level motor policies, a robot use agent controls an arm by calling perception and motion tools from a vision-language model. Most prior robot use agents either rely on cloud frontier APIs that pause the arm for ten to twenty seconds per turn, or distill thousands of demonstration trajectories via SFT that erode general reasoning and overfit to fixed tabletop views. RUA-R1 scales demonstration-free RL across heterogeneous physics engines, camera setups, and arm morphologies so single-simulator 2D shortcuts stop paying off. The full nine-benchmark breakdown also shows where that recipe still hits a wall, including a 13.7% score on bimanual RoboDojo and 0.0% on its sub-millimeter precision split.

## Robot use agent benchmarks: RUA-R1 vs GPT-6 Astra, Lento 1.0, and PEAR {#robot-use-agent-benchmarks}

Across the four shared manipulation suites (LIBERO, LIBERO-PRO, RoboLab-120, and RoboTwin 2.0), RUA-R1 achieves an 80.0% mean success rate—60.1 percentage points above untuned Qwen3.8-27B on the same harness, 9.7 points above SFT-trained Lento 1.0, and 5.7 points behind cloud GPT-6 Astra. Every open-weight and proprietary baseline in the table below comes from Table 2 of Zhexuan Xu et al., combining unified reruns under RUA-Harness (128k context, 100 turns, `K_max = 4`) with published scores where external weights are unavailable.

| Model | Post-Training | 4-Suite Avg. | LIBERO | LIBERO-PRO | RoboLab-120 | RoboTwin 2.0 | RoboDojo | Meta-World | ManiSkill 3 | RoboPaint | RoboUniverse |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| *GPT-6 Astra*† | Cloud frontier (xhigh) | *85.7* | *94.0* | *93.0* | *77.9* | *78.0* | *39.5* | *92.0* | *80.5* | *54.3* | *63.0* |
| **RUA-R1 [Stage 2]** | Pure RL (200 steps, 7 sims) | **80.0** | **89.0** | **88.3** | 66.7 | **75.9** | 13.7 | **76.4** | **66.8** | **42.0** | **34.0** |
| PyRUA-Coder 1.0 (27B)† | SFT (2.0k) + RL (390) | 71.9 | 88.5 | 80.6 | 61.2 | 57.1 | **34.1** | — | — | — | — |
| RUA-R1 [Stage 1] | Pure RL (65 steps, 5 sims) | 70.8 | 82.5 | 78.5 | **67.9** | 54.2 | 12.2 | 73.0 | 65.0 | 37.9 | 23.0 |
| Lento 1.0 (27B) | SFT (6.6k demos) | 70.3 | 84.9 | 76.7 | 55.5 | 64.0 | — | — | — | — | — |
| PEAR-27B | Pure RL (340 steps, bare EEF) | 48.1 | 74.4 | 67.6* | 37.3 | 12.9* | 5.5 | 17.6* | 11.8* | 5.1* | 8.0* |
| Qwen3.8-27B (RUA-Harness) | Base (zero-shot) | 19.9 | 13.0 | 15.0 | 25.4 | 26.1 | 3.0 | 18.2 | 40.0 | 25.7 | 10.5 |
| Qwen3.8-27B (Bare-EEF) | Base (zero-shot) | 4.1 | 1.6 | 0.6* | 5.4 | 8.8* | 0.1 | 8.2* | 0.0* | 3.1* | 4.5* |

*Source: Xu et al., arXiv:2612.41437, Table 2. All columns are task success rates (%) except RoboPaint OOD, which reports continuous canvas visual similarity (0–100). †Closed-weight models. \*Author reruns using PEAR's native uncapped 256k-context bare-EEF interface.*

Two protocol caveats matter when reading that table. First, Lento 1.0 reports 76.7% on only the Position and Task perturbation subsets of LIBERO-PRO; on those exact two subsets, RUA-R1 scores 86.2% (and 88.3% across all four axes: Object 87.2%, Position 87.5%, Language 93.5%, Task 84.9%). Second, the PEAR-27B row mixes its official step-225 LIBERO score (74.4%) with step-340 checkpoints on the remaining benchmarks, and PyRUA-Coder 1.0 evaluated 800 LIBERO-PRO trials compared with RUA-R1's 780 valid initial states.

Even with those differences accounted for, the gap between paradigms is stark. As we saw in our [LIBERO benchmark analysis](/tutorials/libero-benchmark-results/), demonstration-trained [VLA and world action models](/tutorials/physical-agents-world-action-models/) saturate standard LIBERO above 96% and drop sharply—sometimes to 0%—when LIBERO-PRO swaps object positions, appearances, or goals. RUA-R1 drops 0.7 percentage points across the full four-axis perturbation suite (89.0% to 88.3%). On bimanual RoboTwin 2.0, Stage 2 reaches 75.9%, within 2.1 points of GPT-6 Astra (78.0%) and 11.9 points ahead of SFT-trained Lento 1.0.

The table also surfaces two clear ceilings for the open robot use agent. On **RoboDojo** (54 bimanual ARX-X5 tasks in Isaac Sim), RUA-R1 reaches only 13.7% overall, trailing closed-weight PyRUA-Coder 1.0 (34.1%) and GPT-6 Astra (39.5%). On **RoboUniverse**—an unseen OpenUSD simulator withheld completely from training—RUA-R1 lifts zero-shot success from 10.5% to 34.0% (48.0% on single-arm Franka, 20.0% on bimanual AgileX Piper), still roughly half of GPT-6 Astra's 63.0%.

## Reinforcement learning robotics simulation: why seven simulators beat one {#reinforcement-learning-robotics-simulation}

Scaling reinforcement learning robotics simulation across heterogeneous engines beats scaling steps inside one simulator because diverse camera geometries, contact dynamics, and arm kinematics break 2D pixel-to-tabletop shortcuts. In Xu et al.'s controlled single-variable study, training on one simulator left a −6.4 percentage-point OOD drop on LIBERO-PRO; adding just two tasks from a second physics engine erased 81% of that gap, and expanding to seven simulators flipped the matched OOD difference to +2.0 points.

<img src="/images/robot-use-agent-rua-r1/simulator-scaling-roadmap.jpg" alt="Methodological roadmap bar chart tracking four-suite average success, zero-shot LIBERO-PRO success, and OOD episode token cost from Bare-EEF Qwen3.8-27B and PEAR-27B through RUA-Harness, 1-Sim, 2-Sim, 5-Sim, doubled 5-Sim saturation, 7-Sim RUA-R1, action-chunking and test-time scaling ablations, and SFT baselines Lento 1.0 and RoMA-27B" width="1600" height="697" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 1. Step-by-step ablation from bare end-effector RL to seven-simulator RUA-R1, alongside OOD LIBERO-PRO token cost per episode (right). Source: Xu et al., arXiv:2612.41437, Figure 2.*

To separate simulator diversity from extra training compute, the authors initialized 1-Sim, 2-Sim, and 5-Sim from the exact same untuned Qwen3.8-27B weights, held the global batch size fixed at 128 valid groups (1,024 trajectories per update), used identical RUA-Harness tools, and trained on the exact same 1,500 LIBERO Spatial/Object/Goal scenes (excluding LIBERO-10). Every tier was evaluated once its in-domain LIBERO convergence hit the same 92.7%–94.7% plateau:

| Training Regime | Engines / Morphologies | Tasks / Scenes | LIBERO Batch Share | 4-Suite Avg. | LIB ID (G/S/O) | LIB-PRO (G/S/O, Δ) | LIB-PRO All | RoboLab-120 | RoboTwin 2.0 |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.8-27B Base | 0 / 0 | 0 / 0 | — | 19.9 | 17.3 | 18.3 (+1.0) | 15.0 | 25.4 | 26.1 |
| 1-Sim (LIBERO-Only, 65 steps) | 1 / 1 | 30 / 1,500 | 100.0% | 67.3 | **94.7** | 88.3 (−6.4) | 79.0 | 59.6 | 49.0 |
| 2-Sim (+RoboDojo 2 tasks, 65 steps) | 2 / 2 | 32 / 1,818 | 63.8% | 68.6 | 92.7 | 91.5 (−1.2) | 83.1 | 62.5 | 47.0 |
| 5-Sim (Stage 1 Pool, 78 steps) | 4 / 8 | 218 / 7,650 | 36.9% | 71.4 | 92.7 | 92.0 (−0.7) | 80.5 | **70.4** | 53.0 |
| **7-Sim (RUA-R1, 200 steps)** | **5 / 10** | **332 / 13,890** | **32.3%** | **80.0** | 93.3 | **95.3 (+2.0)** | **88.3** | 66.7 | **75.9** |

*Source: Xu et al., arXiv:2612.41437, Tables 3 and 4. 1-Sim, 2-Sim, and 5-Sim use uniform sampling without LIBERO-10; 7-Sim adds Stage 2 bimanual simulators, LIBERO-10, and frontier difficulty sampling.*

Three empirical results anchor the paper's thesis:

- **Faster target-domain learning with less target-domain data.** At 25,000 cumulative LIBERO episodes, online LIBERO accuracy rose monotonically from 60.7% (1-Sim) to 76.5% (2-Sim) and 85.2% (5-Sim). Reaching 85% accuracy took **2.3× fewer** LIBERO episodes under 5-Sim than under 1-Sim (24.9k vs. 57.3k), and 2-Sim hit 85% ten global steps earlier than 1-Sim despite giving 36.2% of every batch to RoboDojo.
- **Why single-simulator RL overfits.** The authors formalize multi-simulator RL as an epistemic contextual POMDP. Inside a single tabletop simulator with fixed camera extrinsics, mapping 2D pixel landmarks directly to open-loop poses avoids both active 3D measurement latency and perception error—yielding higher in-domain return at the cost of collapsing when the scene shifts. Once cross-simulator diversity pushes open-loop 2D shortcut failure above the cost of active 3D grounding, the policy is forced to query calibrated 3D geometry and react to closed-loop feedback.
- **Fixed-pool uniform RL hits a hard ceiling.** Doubling uniform RL updates on the fixed 5-Sim pool from Step 65 to Step 130 produced **+0.0 percentage points** on the four-suite average after Step 78 (stalling at 71.4%), while zero-shot RoboTwin 2.0 drifted down from 54.2% to 51.4%. The bottleneck was rollout waste: mastered tabletop tasks drove overall zero-variance group drops to 62.7% (and LIBERO all-success drops to 67.2%, peaking at 79.9% on single steps). Breaking that plateau required Stage 2's dual expansion—adding harder bimanual domains plus frontier difficulty sampling.

## RUA-R1 architecture: RUA-Harness, DAGPO, and RUA-Infra {#rua-r1-architecture}

RUA-R1 splits its stack into three co-designed layers: **RUA-Harness** standardizes 3D RGB-D perception and chunked actuation across diverse robot morphologies, **DAGPO** optimizes perception and control jointly with asynchronous off-policy correction and frontier sampling, and **RUA-Infra** keeps slow physics engines from being drowned out across a 20.4× runtime skew. Just as production software agents shifted focus from prompt frameworks to the [harness and runtime owning state and tool loops](/tutorials/agent-framework-harness-runtime-production/), RUA-R1 moves deterministic projective geometry out of the VLM's chain of thought and into verified native tools.

<img src="/images/robot-use-agent-rua-r1/rua-r1-architecture.png" alt="Co-designed RUA-R1 architecture diagram: (a) RUA-Harness coupling Qwen3.8-27B chain of thought with active RGB-D 3D perception tools, four-step chunked actuation, structured feedback, and dynamic context compaction; (b) DAGPO joint credit assignment across perception and action turns under a two-stage 5-to-7 simulator frontier curriculum; (c) RUA-Infra time-sharing RL GPUs between rollout and actor updates while disaggregating fast, medium, and slow simulator pools with episode-level slot release and per-simulator quotas" width="1502" height="813" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 2. The three pillars of RUA-R1 across RPent (RUA-Harness and simulator pools) and RLinf (DAGPO and RUA-Infra). Source: Xu et al., arXiv:2612.41437, Figure 3.*

### RUA-Harness: 3D RGB-D perception and four-action chunking {#rua-harness}

RUA-Harness exposes one coordinate convention and four structured tools across eight simulators and eleven robot kinematic chains (spanning 4-DoF Sawyer and 5-DoF SO-100 arms up to dual 6-DoF and 7-DoF manipulators) without flattening each engine's native rendering or contact physics:

- **Canonical coordinates and inner-pad TCP.** Every arm maps into a right-handed mounting-base frame (`+X` forward, `+Y` left, `+Z` up; linear positions in centimeters, fixed-axis roll-pitch-yaw in radians). Bimanual setups center the origin at the midpoint between arm bases so `Y > 0` cleanly identifies the left workspace and `Y < 0` the right. The tool center point sits at the inner-pad grasp centroid between opposing fingers, removing morphology-specific flange offsets, while gripper commands use normalized `[0, 1]` aperture paired with physical jaw clearance in millimeters (`jaw_mm`).
- **Active 3D perception (`view_env`, `segment`, `back_project`).** Calling `segment` queries a frozen SAM 3 HTTP service via text prompt or 2D point, unprojects the resulting depth pixels using calibrated camera intrinsics and extrinsics, and returns compact JSON (`world_xyz`, `top_z_cm`, `size_xyz_cm`, `axis_yaw`) without injecting redundant mask-overlay images into context. `back_project` unprojects any pixel, box, or cached `mask_id` with optional height filtering (`z_range_cm`).
- **Contact-non-blocking action chunking (`execute_actions`).** Each turn emits strictly one tool call. When calling `execute_actions`, the agent batches up to `K_max = 4` sequential `move_to` and `set_gripper` primitives (or 16 timed brush waypoints in RoboPaint) with selective post-chunk camera capture. If `move_to` returns `partial` (collision, blockage, or IK limit) or `error`, the remaining chunk aborts immediately for closed-loop replanning. If `set_gripper` returns `partial` because the jaws closed onto an object with nonzero clearance, the chunk keeps going straight into the lift action—allowing a full approach-descend-grasp-lift sequence in a single LLM turn.
- **Lazy anchor-preserving context compaction.** Multi-camera histories append purely by prefix until exceeding `B_comp` (48,000 tokens in RL; 115,000 of 131,072 tokens at deployment), preserving SGLang's KV cache (94.3% prefix-cache hit rate). Once triggered, compaction permanently pins the `step=0` opening views and instruction, retains a trailing window of messages, images, and reasoning traces (`keep=6/2/2` in RL, `10/4/4` at deployment), and seals the pre-compaction segment as an immutable prefix chain for training.

Simply swapping untuned Qwen3.8-27B from bare 2D end-effector poses onto RUA-Harness lifts zero-shot LIBERO success by over 8× (1.6% to 13.0%) and four-suite average from 4.1% to 19.9%—giving online RL an immediate nonzero reward signal without needing supervised warm-start trajectories.

### DAGPO: decoupled asynchronous RL and frontier curriculum {#dagpo}

DAGPO (Decoupled Asynchronous Group Policy Optimization) solves three failure modes of multi-turn embodied RL: credit assignment across read-only perception calls and physical actions, gradient instability under asynchronous lag and context compaction, and rollout saturation as easy tasks reach 100%.

1. **Joint perception-action credit with penalty-free filtering.** Read-only 3D queries (`U_perc`) and physical chunks (`U_act`) share the same trajectory-level return under unnormalized Dr.GRPO advantages (`A_i = R_i - mean(R)`). A soft single-turn length penalty trims turns above `L_soft = 3,072` tokens (`beta = 0.15`), with a hard truncation penalty (`r_trunc = -0.1`) at `8,192` tokens. Crucially, zero-variance group filtering runs strictly on raw physical scores `R_task` before length penalties are applied; otherwise, a group where all eight rollouts failed physically but one hit the token cap would generate a false positive advantage for the non-truncated failures.
2. **Three-policy decoupled off-policy correction.** Asynchronous rollouts come from stale behavior checkpoints (`pi_behav`, up to 4 steps behind) while actor updates take two mini-batches per step. DAGPO computes a proximal anchor (`pi_recomp`) at the start of each step, decoupling historical behavior ratio `w = pi_recomp / pi_behav` from proximal update ratio `r(theta) = pi_theta / pi_recomp`. Tokens outside the bilateral IcePop trust band `[0.2, 5.0]` are masked, retained weights are capped at `C_TIS = 2.0`, and dividing each compacted prefix chain by its pre-filter token count `n_j` prevents 400× gradient spikes when few tokens survive filtering. Across all 200 steps, both TIS clipping and IcePop masking trigger on fewer than 0.035% of tokens.
3. **Two-stage frontier curriculum.** Stage 1 (Steps 1–65) samples uniformly across five single-arm and brushwork simulators (LIBERO, RoboLab-120, ManiSkill 3, Meta-World, RoboPaint). Stage 2 (Steps 66–200) adds bimanual RoboTwin 2.0, RoboDojo, and LIBERO-10 while activating a Hierarchical Frontier Difficulty Sampler that assigns full weight (`1.0`) to skill buckets with EMA success in `[0.10, 0.85]`, down-weights mastered buckets (`> 0.85`) to `0.15`, and cools persistent all-zero buckets to `0.10`. That single switch cuts zero-variance group drops from the 62.7% uniform plateau back to 33.1%–38.7%.

### RUA-Infra: handling a 20.4× simulator runtime skew {#rua-infra}

Running seven physics engines concurrently creates severe timing imbalance. Profiled under a unified 100-turn closed-loop horizon to isolate per-engine physics, rendering, and motion-planning overhead, median episode duration varies by **20.4×** across the training pool:

| Simulator | Engine / Renderer | Median Turns | P50 Duration (s) | P95 Duration (s) | P50 Skew vs. LIBERO |
|---|---|---:|---:|---:|---:|
| LIBERO | MuJoCo + OpenGL | 7.0 | 46.4 | 975.6 | 1.0× |
| Meta-World | MuJoCo + OpenGL | 16.0 | 112.1 | 973.6 | 2.4× |
| ManiSkill 3 | SAPIEN | 19.0 | 152.0 | 929.3 | 3.3× |
| RoboTwin 2.0 | SAPIEN + cuRobo | 12.0 | 209.0 | 1,611.8 | 4.5× |
| RoboPaint | Unity Canvas | 24.0 | 416.5 | 1,442.5 | 9.0× |
| RoboLab-120 | IsaacLab / PhysX 5 RTX | 22.5 | 737.0 | 4,974.1 | 15.9× |
| RoboDojo | Isaac Sim / PhysX 5 RTX | 100.0 | 946.8 | 1,738.3 | **20.4×** |

*Source: Xu et al., arXiv:2612.41437, Table 9 (profiled under identical 100-turn caps across all seven training simulators).*

Left unchecked, fast MuJoCo pools flood the replay buffer and starve slow Isaac Sim and IsaacLab pools of rollout inference bandwidth, collapsing the effective batch back toward single-simulator overfitting. RUA-Infra (built on RLinf and RPent) prevents this with four design choices:

- **Hybrid GPU placement.** RL nodes colocate SGLang 0.5.22 (`TP=4`, FlashAttention-3, NEXTN multi-token speculative decoding) and Megatron-LM (`TP=4, CP=2`) on shared NVIDIA H100 GPUs via pause-and-resume time-sharing (phase-transition overhead is 2.1% of steady-state step time). Persistent simulator pools live on spatially disaggregated nodes—dedicated GPUs for ray-traced IsaacLab and Isaac Sim, shared GPUs for the five lighter pools plus cuRobo and frozen SAM 3—so scene graphs stay warm across policy updates.
- **Episode-granularity early slot release.** Cleanly completed episodes return their simulator worker slot to the pool immediately instead of waiting for slow stragglers in the same 8-rollout group, freeing 35.7% of in-flight group slots ahead of group tails.
- **Ready-buffer fast-pool braking and two-pass quotas.** Once a simulator meets its per-step floor `G_min` and its ready buffer reaches `1.3 × G_max`, new surplus launches pause so SGLang bandwidth shifts to slower pools. Two-pass batch assembly satisfies all seven `[G_min, G_max]` bounds on 100% of updates, keeping mean policy lag at 1.86 steps (max 4) and capping any single simulator below 36.7% of the realized batch (Stage 2 averages: RoboTwin 2.0 34.0%, LIBERO 32.3%, Meta-World 8.5%, RoboLab-120 7.8%, ManiSkill 3 6.8%, RoboPaint 5.9%, RoboDojo 4.6%).

The full 200-step two-stage run—counting both RL compute nodes and disaggregated simulation nodes—consumed **11,000 NVIDIA H100 GPU-hours**. That is roughly 4.5× less compute than PEAR-27B's ~50,000 H100-equivalent GPU-hours (340 steps) and under PyRUA-Coder 1.0's ~12,000 GPU-hours plus 2,048 proprietary GPT-6 Astra SFT trajectories.

## RUA-R1 token efficiency and test-time scaling vs PEAR-27B {#rua-r1-token-efficiency}

On OOD LIBERO-PRO, RUA-R1 reaches 88.3% success using 442 tokens per turn and 10.1k tokens per episode—**4.7× fewer episode tokens** (and 6.5× fewer tokens per turn) than bare-interface RL agent PEAR-27B (47.0k tokens/episode, 2,879 tokens/turn at 67.6% success). Online RL also cuts JSON schema retries from 4.9% on untuned Qwen3.8-27B to 0.1% and keeps 8,192-token overthinking truncations at 0.8% across all nine benchmarks.

| Model / Protocol Variant (LIBERO-PRO) | Success (%) | Avg. Turns | Tokens / Turn | Tokens / Episode | Actions / Call | Schema Retry (%) |
|---|---:|---:|---:|---:|---:|---:|
| PEAR-27B (native 256k bare-EEF)* | 67.6 | 16.3 | 2,879 | 47.0k | 1.00 | 0.3 |
| Qwen3.8-27B Base (RUA-Harness) | 15.0 | 25.6 | 1,597 | 40.8k | 1.88 | 4.9 |
| RUA-R1 [Stage 1] (5 sims, 65 steps) | 78.5 | 33.3 | 360 | 12.0k | 3.47 | 0.1 |
| **RUA-R1 [Stage 2] (`K_max=4`, 128k / 100 turns)** | **88.3** | **22.9** | **442** | **10.1k** | **2.98** | **0.1** |
| RUA-R1 ablation: `K_max=1` (single action) | 78.3 | 38.0 | 267 | 10.1k | 1.00 | 1.9 |
| RUA-R1 ablation: `K_max=2` (two actions) | 77.3 | 39.7 | 385 | 15.3k | 1.77 | 0.3 |
| RUA-R1 ablation: 64k / 40 turns (RL horizon) | 74.0 | 18.3 | 359 | 6.6k | 3.05 | 0.0 |

*Source: Xu et al., arXiv:2612.41437, Table 6. \*PEAR-27B rerun by the authors with official weights under its native 256k workflow.*

Trajectory telemetry shows why token compression coincides with higher accuracy. Before RL, Qwen3.8-27B fell into perception-doubt loops—querying `segment` followed by repeated `back_project` slices on the same object 632 times across LIBERO-PRO before timing out. RUA-R1 cuts redundant `segment -> back_project` transitions by 97.0% (632 down to 19) and increases direct `segment -> execute_actions` calls by 2.55×. Both routine and post-error `<think>` traces shrink roughly 4.5× (1,446 → 323 tokens on normal turns; 1,853 → 409 after anomalies), while preserving a **+27% diagnostic expansion** right after a partial stall or missed grasp.

Two runtime levers compound on top of that compressed policy:

- **Action chunking pays twice.** Raising the chunk limit on the same Stage 2 checkpoint from `K_max = 1` to `K_max = 4` adds **+10.0 points** on LIBERO-PRO (78.3% to 88.3%) and **+6.8 points** across the four-suite average (73.2% to 80.0%, including +9.1 points on bimanual RoboTwin 2.0) while cutting interaction turns by 40%.
- **Test-time scaling depends on simulator diversity.** Expanding the inference budget from the RL training cap (`64k` context, 40 turns) to deployment (`128k` context, 100 turns) adds just +4.7 points for untuned Base and +8.5 points for 1-Sim on LIBERO-PRO, compared with **+14.3 points** for seven-simulator RUA-R1 (74.0% to 88.3%), **+20.9 points** on bimanual RoboTwin 2.0 (55.0% to 75.9%), and **+10.5 points** on unseen RoboUniverse (23.5% to 34.0%). Extra turns pay off because heterogeneous RL raises closed-loop error recovery monotonically across tiers: on the 590 matched LIBERO-PRO episodes, recovery after a partial motion stall climbs from 26.2% (Base) and 84.4% (1-Sim) to **94.4%** (RUA-R1), and recovery after an empty gripper close rises from 15.4% and 60.6% to **81.4%**. In RoboTwin 2.0 case studies, the policy verifies overhanging placements, rotates a stapler 90° to fit a mat's long axis, and hands off bread across a central waypoint from left arm to right arm when single-arm reach stalls.

Pure online RL also avoided the general-intelligence regression seen in demonstration SFT. Evaluated statelessly without robot tools across seven multimodal, math, and coding benchmarks (3,554 questions via EvalScope 1.13.0: RealWorldQA, ERQA, MMMU-Pro, IFBench, GPQA-Diamond, AIME 2026, and LiveCodeBench v6), RUA-R1 averaged **81.96%**, versus **81.82%** for untuned Qwen3.8-27B (+0.14 pp) and **79.23%** for CoT-free SFT baseline Lento 1.0 (+2.73 pp). The authors note that because Lento 1.0 differs in training data, objective, and inference format, that benchmark comparison alone cannot isolate the effect of dropping chain of thought during SFT.

## RUA-R1 real robot transfer and GPT-6 Astra latency comparison {#rua-r1-real-robot-transfer}

Deployed zero-shot onto real Franka FR3 arms with zero physical demonstrations, RUA-R1 scored 80% on drawer opening (8/10 vs. 9/10 for GPT-6 Astra) and 100% on cup nesting (10/10, tied), while finishing multi-object sorting in **67.5 seconds**—a **3.1× end-to-end speedup** over cloud GPT-6 Astra (207.3 seconds) and 1.4× faster than untuned local Qwen3.8-27B (96.0 seconds).

<img src="/images/robot-use-agent-rua-r1/physical-robot-trials.jpg" alt="Real-world Franka FR3 physical robot rollouts and paired quantitative comparison for Open the top drawer (8/10 RUA-R1 vs 9/10 GPT-6 Astra vs 3/10 Qwen3.8-27B), Nest one cup inside another (10/10 vs 10/10 vs 2/10), and mean completion time on Place all yellow objects on the green plate (67.5 s for RUA-R1 vs 207.3 s for GPT-6 Astra and 96.0 s for Qwen3.8-27B)" width="1352" height="1397" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 3. Paired zero-shot physical Franka FR3 trials comparing Qwen3.8-27B Base, cloud GPT-6 Astra, and RUA-R1 under identical RUA-Harness hardware calibration. Source: Xu et al., arXiv:2612.41437, Figure 11.*

Connecting each workstation required specifying only three parameters in RUA-Harness: the mounting-base rigid transform, the inner-pad grasp TCP, and calibrated RGB-D camera intrinsics/extrinsics. The Franka station mounted two FR3 arms 57.5 cm apart with Robotiq 2F-85 grippers and three Intel RealSense D435i RGB-D cameras (one fixed oblique workspace view and one wrist view per arm), running a 10 Hz Slerp impedance/joint servo.

| Physical Franka FR3 Task | Trial Protocol | Qwen3.8-27B Base | **RUA-R1 (Local 27B)** | *GPT-6 Astra (Cloud)* |
|---|---|---:|---:|---:|
| Open the top drawer | 10 trials per model | 30% (3/10) | **80% (8/10)** | *90% (9/10)* |
| Nest one cup inside another | 10 trials per model | 20% (2/10) | **100% (10/10)** | *100% (10/10)* |
| Place all yellow objects on green plate | 3 trials per model (all 9/9 succeeded) | 96.0 s | **67.5 s (3.1× faster than Astra)** | *207.3 s* |

*Source: Xu et al., arXiv:2612.41437, Section 5.6 and Figure 11. All three models ran under identical physical RUA-Harness conditions.*

Beyond those three controlled benchmarks, the authors demonstrated qualitative zero-shot rollouts across twelve unseen physical tasks on four embodiments—Single-Arm Franka FR3 (live Tic-Tac-Toe against a human, four-block order restoration, uprighting a fallen bottle), Dual-Arm Franka FR3 (ordered three-color stacking, mid-air bimanual Rubik's Cube face rotations, cup extraction), Bimanual ARX X5 (mug hanging, Xiangqi endgame checkmate, pen uncapping), and Single-Arm YAM (six-layer block tower, multi-tray color sorting, peg-in-hole insertion).

The latency comparison directly addresses the bottleneck highlighted in NVIDIA's earlier study of [GPT-6 Astra as a robot policy](/tutorials/gpt-6-astra-robotics/), where cloud inference averaged 18.56 seconds per call and filled 97% of simulated episode time. Running a 27B open-weight model locally with four-action chunking and ~440-token turns brings multi-object tasks down to roughly a minute. The quantitative physical sample is small—10 trials per model on the two success tasks and 3 trials per model on timing—leaving long-run edge-case reliability to independent testing.

## Open robot use agent deployment limits and when to use RUA-R1 {#open-robot-use-agent-limits}

An open robot use agent like RUA-R1 fits teams that have calibrated RGB-D cameras, rigid parallel-jaw manipulators, and tasks where 3D spatial reasoning, multi-step planning, or unseen scene variation matters more than sub-100 ms reflex loops. Where a task requires sub-millimeter bimanual precision, dexterous multi-finger contact, or continuous high-frequency force control, RUA-R1's own numbers show clear gaps today.

Four concrete boundaries come straight from the paper's extended tables and Section 8:

1. **Sub-millimeter precision and long-horizon bimanual suites remain weak.** In Appendix F (Table 14), RUA-R1's 13.7% macro score on RoboDojo breaks down to 40.0% on Open tasks, 13.3% on Memory, 12.5% on Generalization, **2.5% on Long-Horizon**, and **0.0% on Precision** (native subgoal score 4.6/100). On unseen RoboUniverse (Table 15), bimanual AgileX Piper success sits at 20.0% versus 48.0% on single-arm Franka. Teams tackling tight-tolerance bimanual assembly still see a large gap to frontier models or specialist policies—the same accuracy-versus-generalization trade-off seen in [world action model vs. VLA benchmarks](/tutorials/world-action-model-vs-vla/).
2. **Rigid parallel-jaw arms and RGB-D calibration are mandatory.** RUA-Harness currently assumes a calibrated depth camera (such as RealSense D435i) and a co-hosted SAM 3 service to produce metric 3D coordinates, plus a single- or dual-arm rigid gripper with normalized aperture. Humanoid whole-body control, multi-fingered dexterous hands, deformable objects, and tactile/force-feedback insertion are outside the current interface.
3. **Closed-loop speed still trails feed-forward VLAs.** While 3.1× faster than cloud GPT-6 Astra, a 27B reasoning VLM plus SAM 3 calls remains far slower per control step than lightweight feed-forward VLA policies or sparse-keypose controllers evaluated in earlier [LLM-based robot manipulation architectures](/tutorials/llm-based-robot-manipulation/). Dynamic moving targets still require a fast low-level controller underneath.
4. **Training relies on programmatic simulator predicates.** DAGPO requires verifiable simulator completion scores; scaling demonstration-free RL directly into open-world real environments still awaits reliable learned multimodal reward verifiers.

For engineering teams evaluating RUA-R1 on tabletop single- or dual-arm hardware today, the full reproduction stack is open under Apache-2.0:

- **Weights:** [`RLinf/RUA-R1`](https://huggingface.co/RLinf/RUA-R1) (Stage 2 final checkpoint, BF16, 18 safetensors shards, standard `Qwen3_5ForConditionalGeneration` architecture) and [`RLinf/RUA-R1-Stage1`](https://huggingface.co/RLinf/RUA-R1-Stage1).
- **Serving and runtime:** Serve directly with SGLang or vLLM inside [`RPent:reproduce/rua-r1`](https://github.com/RLinf/RPent/tree/reproduce/rua-r1) using the recommended deployment settings: `temperature=0.6`, `top_p=0.90`, `top_k=20`, `128k` context window (`115k` compaction, `keep=10/4/4`), `max_turns=100`, and `K_max=4` action chunking, paired with a local SAM 3 segmentation endpoint.
- **Training reproduction:** Check out paired `reproduce/rua-r1` branches of [`RLinf`](https://github.com/RLinf/RLinf/tree/reproduce/rua-r1) and `RPent`, verify on a single node with the bundled `Qwen3.5-4B` smoke config (`runner.max_steps=2`), and scale Stage 1 (5 simulators, Steps 1–65) → Stage 2 (7 simulators, Steps 66–200) only if you can provision disaggregated simulation GPUs alongside RL compute.

## References {#references}

1. Zhexuan Xu, Yuchen Yan, Zuojun Li, Chao Yu, Yu Wang, et al., [“RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents”](https://arxiv.org/abs/2612.41437), arXiv:2612.41437v1, December 24, 2026.
2. RLinf Team, [RLinf/RUA-R1 Model Card and Apache-2.0 Checkpoint](https://huggingface.co/RLinf/RUA-R1), Hugging Face, December 2026.
3. RLinf Team, [RLinf `reproduce/rua-r1` Training Engine (DAGPO & RUA-Infra)](https://github.com/RLinf/RLinf/tree/reproduce/rua-r1), GitHub, December 2026.
4. RLinf Team, [RPent `reproduce/rua-r1` Robot Interface (RUA-Harness & Simulator Pools)](https://github.com/RLinf/RPent/tree/reproduce/rua-r1), GitHub, December 2026.
5. RUA-R1 Authors, [RUA-R1 Project Page and Physical Rollout Demos](https://rua-r1.github.io), December 2026.

