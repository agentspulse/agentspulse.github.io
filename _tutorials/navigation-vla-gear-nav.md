---
layout: article-sky
article_variant: research-review
lang: en
title: "Navigation VLA Without Robot Demos: How GEAR-Nav Trains From Video"
seo_title: "Navigation VLA Without Demos: GEAR-Nav Results & Design"
description: "How GEAR-Nav trains a navigation VLA from egocentric video via geometric energy gradients, with Isaac Sim and quadruped benchmarks vs VEGA and OmniVLA."
keywords: "navigation vla, robot navigation vla, vision language navigation, vision language navigation model, vision language navigation with energy based policy, gear-nav, vega vla"
tags: [robotics, vla, navigation, embodied-ai, research]
categories: [frontier-research]
permalink: /tutorials/navigation-vla-gear-nav/
thumbnail: "/images/navigation-vla-gear-nav/cover.jpg"
og_image: "/images/navigation-vla-gear-nav/cover.jpg"
date: 2026-12-10
last_modified_at: 2026-12-10
author_name: "AgentsPulse Editorial Team"
cover_alt: "GEAR-Nav architecture overview from Abeysinghe et al.: (a) inference and training pipeline where a navigation VLA takes an RGB image, a goal, and an initial path, predicts waypoint corrections for iterative refinement, and receives offline geometric energy supervision across five terms (clearance, goal progress, retreat, early heading, smoothness); (b) iterative energy-based dataset aggregation across rounds 1 through 14 on a fixed training scene and ESDF map"
cover_width: 1222
cover_height: 589
zoomable_images: true
review_eyebrow: "Robotics research"
research_scope: "The GEAR-Nav preprint (arXiv:2612.11564v1, December 7, 2026), the authors' preceding VEGA paper (arXiv:2606.18426v2, July 29, 2026), and the Google US English SERP for 'navigation vla', all read December 10, 2026"
scope_note: "GEAR-Nav is a three-day-old preprint submitted to IEEE with no public code release yet. All simulation and Ghost Vision 60 quadruped metrics come from the authors' own evaluation; we found no independent reproduction or community benchmarks yet. All figures are from arXiv:2612.11564v1."
dek: "Training a navigation VLA usually requires teleoperated robot demos or an offline motion planner to synthesize target paths. GEAR-Nav skips both by supervising a frozen pi0.5 action head with analytic ESDF energy gradients over in-the-wild egocentric video—reaching 86.7% success on a quadruped with wider obstacle clearance than VEGA, while trailing VEGA in raw completion rate."
key_takeaways:
  - "GEAR-Nav adapts a pretrained pi0.5 VLA for vision-language navigation from unlabeled egocentric video without robot demonstrations or planner-generated reference trajectories."
  - "Offline 3D reconstruction builds a 0.02 m local ESDF and a five-term analytic energy function; backpropagation through waypoints plus line search supplies local correction targets during training, while deployment uses only RGB images and a goal."
  - "DAgger-style iterative trajectory aggregation drives most of the multi-step gain: removing intermediate-path supervision drops NVIDIA Isaac Sim goal reaching from 89.0% to 73.7% under the same 57,500-step budget."
  - "On a Ghost Robotics Vision 60 quadruped, GEAR-Nav achieves 86.7% contact-free success (52/60) and beats VEGA's mean minimum obstacle clearance by 6.7 cm across three scenarios, though VEGA remains higher in raw success (90.0% real, 96.7% sim vs 89.0% sim)."
  - "OmniVLA, TIC-VLA, and NaVILA struggle in close-range clutter on the same quadruped tracker (0–15% per-scene success), showing how strongly geometric video supervision improves obstacle clearance."
article_toc:
  - id: "navigation-vla-training"
    label: "Training Paradigms"
  - id: "gear-nav-architecture"
    label: "Frozen pi0.5 Architecture"
  - id: "energy-based-policy"
    label: "Geometric Energy Terms"
  - id: "trajectory-aggregation"
    label: "Trajectory Aggregation"
  - id: "navigation-vla-benchmarks"
    label: "Real & Sim Benchmarks"
  - id: "gear-nav-vs-vega"
    label: "GEAR-Nav vs VEGA"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/physical-agents-world-action-models/"
    title: "From VLA Policies to World Action Models"
    description: "How vision-language-action policies and world models split perception, prediction, and control."
  - url: "/tutorials/world-action-model-architecture/"
    title: "World Action Model Architecture"
    description: "Inside joint video-and-action transformers and why updating 1.1% of heads beats full fine-tuning."
  - url: "/tutorials/bit-flip-attack-vla/"
    title: "Bit Flip Attack on VLA Robot Models"
    description: "How 68 weight bit flips plant an object-triggered backdoor in OpenVLA-OFT and GR00T N1.7."
---
A navigation VLA can now learn obstacle-aware trajectories from ordinary first-person walking videos without a single robot demonstration or a motion planner synthesizing target paths. In a December 7, 2026 preprint, Yohan Abeysinghe, Gershom Seneviratne, Jianyu An, and Dinesh Manocha at the University of Maryland, College Park introduce GEAR-Nav (Geometric Energy-Guided Aggregation and Refinement), which reaches 89.0% goal-reaching success across 300 NVIDIA Isaac Sim trials and 86.7% contact-free success across 60 trials on a Ghost Robotics Vision 60 quadruped.

Those numbers sit right behind the same group's June 2026 predecessor, VEGA (96.7% in Isaac Sim and 90.0% on the quadruped), while posting 6.7 cm more mean minimum obstacle clearance on collision-free real-world runs and eliminating planner-generated trajectory labels from the training pipeline. Code has not been released with v1 of the preprint, and every measurement comes from the authors' own evaluations.

## Navigation VLA training: demos vs planners vs geometric energy {#navigation-vla-training}

Navigation VLA systems fall into three supervision camps—robot demonstrations, planner-synthesized reference trajectories from video, and direct geometric energy gradients—and each trades data collection cost against how reliably the robot clears close-range clutter.

Models like OmniVLA and NaVILA ground language, image, or spatial goals directly in robot trajectories or hierarchical locomotion commands. Collecting teleoperated demonstrations across tight hallways, furniture, and moving pedestrians is expensive, so demonstration datasets under-sample dense near-field obstacles. As we covered in our broader breakdown of [VLA policies and world action models](/tutorials/physical-agents-world-action-models/), scaling embodied control depends on extracting usable action signals from cheap visual data alongside hardware-specific teleoperation.

In-the-wild egocentric videos solve visual diversity—walking tours naturally pass through cluttered sidewalks, rooms, and crowds—but contain no robot actions or goal-conditioned trajectories. Earlier video-based methods recover camera motion via visual odometry (CityWalker) or distill paths from pretrained navigation policies (LeLaN). VEGA (arXiv:2606.18426) went further by reconstructing local 3D geometry from monocular video to build a Euclidean signed distance field (ESDF), then running a geometric planner offline to synthesize reference paths for a flow-matching VLA.

GEAR-Nav keeps VEGA's offline 3D reconstruction and ESDF pipeline, then removes the trajectory planner entirely. Instead of generating a full target path for every training scene, an analytic energy oracle computes local waypoint descent gradients at whatever candidate path the model currently holds. That turns the action head into a repeatable trajectory-correction field trained directly from local geometry.

| Supervision paradigm | Representative models | Requires robot demos? | Requires offline path planner? | Runtime map/ESDF needed? |
|---|---|---|---|---|
| Robot demos / hierarchical control | OmniVLA, NaVILA, TIC-VLA | Yes (teleop / sim rollouts) | No | No |
| Video + offline geometric planner | VEGA | No | Yes (synthesizes reference paths) | No |
| Video + analytic energy gradients | GEAR-Nav | No | No (local gradient oracle only) | No |

*Comparison of supervision pipelines across the navigation VLA models benchmarked in Abeysinghe et al. (2026).*

## GEAR-Nav architecture: vision language navigation model with frozen pi0.5 {#gear-nav-architecture}

GEAR-Nav builds its vision language navigation model by freezing almost all of a pretrained pi0.5 VLA—including its SigLIP vision encoder, language backbone, and action-expert transformer—and training only lightweight goal, waypoint, and time-conditioning adapters to output 2D waypoint corrections.

Leaving the large multimodal backbone untouched mirrors a broader parameter-efficient pattern we examined in [world action model architecture fine-tuning](/tutorials/world-action-model-architecture/), where adapting targeted pathways preserves pretrained visual-semantic priors while cutting training memory. In GEAR-Nav, SigLIP encodes the current forward RGB frame and any goal image crop, the frozen language backbone encodes tokenized text instructions, and a trainable two-layer MLP embeds robot-frame spatial waypoint goals. The trainable action interface also includes the waypoint input projection, waypoint output projection, and time-conditioning MLP, with model time fixed at 1 across every refinement step.

At both training and inference, each local plan starts from a randomly sampled forward path `x_0` of 16 waypoints (15 segments, with origin `(0, 0)` fixed). Its initial length is drawn uniformly from 2.2 to 3.0 m and its final heading from −20° to +20°. Given the image, goal, and current path `x_k`, the action head predicts a 2D correction vector for the 15 movable waypoints, caps the update field at unit root-mean-square (RMS) magnitude, and multiplies each waypoint by a linear ramp from 0.1 near the robot to 1.0 at the far end of the horizon while keeping the start point fixed. Smaller updates near the start prevent abrupt lateral jerks where the waypoint tracker begins executing.

Crucially, the offline 3D reconstruction, camera-to-robot transform, and local visibility-aware ESDF (0.02 m grid over `[0, 25] × [−10, 10]` m) exist strictly during training. Even when the policy receives a text prompt or an image crop, the training oracle reads the target's ground-plane coordinates and ESDF in the robot frame to compute gradient targets. At deployment, the robot runs 14 neural refinement steps from RGB frames and the goal alone, then hands the final 16-waypoint path to a standard waypoint tracker that contains no separate obstacle-avoidance layer. That clean separation between frozen foundation weights and thin control adapters also aligns with deployment-time considerations seen in [LLM-based robot manipulation with sparse keyposes](/tutorials/llm-based-robot-manipulation/) and [VLA deployment security audits](/tutorials/bit-flip-attack-vla/).

## Vision language navigation with energy based policy: five geometric terms {#energy-based-policy}

GEAR-Nav implements vision language navigation with an energy based policy by scoring candidate paths with five differentiable geometric terms—footprint clearance, goal progress, retreat penalty, near-field heading, and smoothness—and turning the negative energy gradient plus backtracking line search into supervised waypoint targets.

Two candidate paths can end at the same distance from a goal while only one clears an intervening chair or bollard. To teach the action head both obstacle avoidance and goal pursuit without a path planner, the oracle combines five weighted costs held fixed across the entire training run:

| Energy term | Weight (λ) | Geometric role |
|---|---:|---|
| Footprint clearance (`E_clr`) | 1.00 | Evaluates 225 cubic B-spline samples (15 per segment) against the ESDF to keep at least 0.75 m between the robot center and occupied or unobserved boundaries |
| Goal progress (`E_goal`) | 5.00 | Penalizes waypoints falling short of target progress toward the clipped goal, weighted more heavily toward later waypoints |
| Retreat penalty (`E_ret`) | 10.00 | Penalizes consecutive waypoints that move farther away from the goal (normalized by reference length `L = 1 m`) |
| Near-field heading (`E_head`) | 0.25 | Aligns segments starting within 2 m of the robot toward the goal direction |
| Smoothness (`E_sm`) | 0.50 | Penalizes abrupt changes in displacement between adjacent segments; equally spaced straight waypoints incur zero cost |

*Five analytic terms and heuristic weights used by GEAR-Nav's offline training oracle (Abeysinghe et al., 2026).*

At each candidate path during training, the oracle differentiates the total energy with respect to the 15 movable waypoints and runs a backtracking line search (initial step 1.0, decay factor 0.5, up to 10 trials) to pick the first step size that decreases the full energy within tolerance. The resulting displacement becomes the regression target trained under mean squared error.

<img src="/images/navigation-vla-gear-nav/bollard-refinement.webp" alt="GEAR-Nav Figure 6: (a) an egocentric Amsterdam street view with a bollard ahead; (b) clearance map showing a dashed straight candidate path intersecting the bollard zone and an orange GEAR path curving around it; (c) four close-up updates shifting nearby waypoints laterally away from the bollard while keeping endpoints fixed" width="850" height="483" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 6 from Abeysinghe et al. (arXiv:2612.11564): lateral waypoint corrections around a street bollard on the recorded clearance map. At inference, the ESDF is unused and shown here only to visualize clearance.*

### Energy term ablation results in Isaac Sim {#energy-term-ablation}

Dropping any single term from the five-part energy degrades either goal completion or collision safety across the three NVIDIA Isaac Sim environments (100 trials per scene, mean values reported):

| Training energy variant | Goal reaching (S ↑) | Collision rate (C ↓) | Mean min clearance (Cl ↑) |
|---|---:|---:|---:|
| Full energy | 89.0% | 9.3% | 1.05 m |
| Without footprint clearance (`E_clr`) | 89.7% | 12.0% | 0.96 m |
| Without goal progress (`E_goal`) | 68.7% | 8.0% | 1.09 m |
| Without retreat penalty (`E_ret`) | 81.7% | 10.3% | 1.03 m |
| Without near-field heading (`E_head`) | 84.7% | 11.7% | 1.01 m |
| Without smoothness (`E_sm`) | 84.7% | 12.7% | 1.00 m |

*Table III from Abeysinghe et al. (2026); goal reaching and collision rates are reported separately, and clearance is averaged over collision-free trials.*

The ablation exposes two direct couplings. Removing `E_goal` drops completion by 20.3 percentage points (89.0% to 68.7%), leaving the robot safer mostly because it stops committing to goals. Removing `E_clr` barely alters completion (89.7%) but pushes collisions up from 9.3% to 12.0% and trims clearance by 9 cm (1.05 m to 0.96 m). Removing smoothness hurts collision rate even more sharply (12.7%), because jagged waypoint jumps translate directly into unstable tracking around obstacles.

## Iterative trajectory aggregation in navigation VLA refinement {#trajectory-aggregation}

Supervising a navigation VLA only on random initial paths causes compounding distribution shift during multi-step rollout; GEAR-Nav solves this with DAgger-style iterative trajectory aggregation, which raises simulated goal-reaching success from 73.7% to 89.0% under identical training compute.

When the action head updates an initial path `x_0`, the revised path `x_1` bends around obstacles and stretches toward the goal—moving out of the distribution of short forward initializations. To cover those intermediate states, GEAR-Nav fixes 1,024 frame–goal conditions (64 batches of 16) and runs 14 aggregation rounds of 2,500 optimizer steps each on four NVIDIA RTX A6000 GPUs. In round `i`, the oracle computes energy-descent targets on the paths reached after round `i − 1`, appends those labels to the cumulative dataset `R_1 ∪ ... ∪ R_i`, retrains the adapters, and advances each path using a line-search-verified update.

Across those 14 rounds, the median root-mean-square path change fell from 79.3 cm in round 1 to 2.54 cm in round 14 (with a 95th percentile of 5.83 cm). The authors then continued training from the round-14 checkpoint on 3.41 million previously unused frame–goal pairs drawn from 89 egocentric video clips, running on eight NVIDIA RTX A5000 GPUs up to 57,500 total optimizer steps. Within each shuffled block of 14 batches, the model rolls out depths 0 through 13 without an energy check before receiving oracle correction labels.

| Training policy (57,500 steps, 14 inference updates) | Isaac Sim goal reaching (S ↑) | Collision rate (C ↓) | Mean min clearance (Cl ↑) |
|---|---:|---:|---:|
| Full GEAR-Nav (with aggregation) | 89.0% | 9.3% | 1.05 m |
| GEAR-Nav without aggregation (initial paths only) | 73.7% | 9.1% | 1.06 m |

*Table IV from Abeysinghe et al. (2026); both checkpoints start from the same pi0.5 weights and match data, batch size (16), schedule, and energy weights.*

Held-out video diagnostics across 300 frame–goal pairs from eight unseen clips show exactly where the initial-path-only baseline stalls:

- **Step 1 looks nearly identical.** On the first refinement step, GEAR-Nav lowers total energy on 295 of 300 paths versus 287 for the control, and their median endpoint errors differ by just 2 cm (7.66 m vs 7.68 m).
- **Step 8 exposes the covariate shift.** By update 8 on shared intermediate paths, the share of updates that reduce energy opens to a 20.3 percentage-point gap—236 of 300 for GEAR-Nav versus 175 of 300 for the control.
- **Steps 8 to 14 decide final accuracy.** On autonomous rollouts from step 8 to step 14, GEAR-Nav cuts median endpoint error from 2.77 m down to 1.26 m, while the non-aggregated policy stalls from 5.54 m to 5.40 m.

Over all 300 held-out pairs, 14 updates move 287 endpoints closer to the goal (95.7%), reducing median endpoint error from 8.87 m to 1.26 m and raising endpoints within 0.5 m of the goal from 16 to 83. Extending inference from 14 to 30 steps yields only 0.03 m of extra median reduction (164 pairs closer, 136 farther), confirming that 14 updates sit near the practical plateau. Like the failure-mode rollouts explored in [robot world model simulated failures](/tutorials/robot-world-model-simulated-failures/), exposing the policy to its own imperfect intermediate states matters more than adding extra iterations at test time.

## Robot navigation VLA benchmarks: GEAR-Nav vs VEGA, OmniVLA, TIC-VLA and NaVILA {#navigation-vla-benchmarks}

Across 60 real-world quadruped trials and 300 NVIDIA Isaac Sim trials, GEAR-Nav and VEGA sit in a separate tier from demonstration-trained navigation VLAs (OmniVLA, TIC-VLA, and NaVILA), with GEAR-Nav trading a small drop in completion rate for wider obstacle clearance and a planner-free training loop.

All five models were evaluated under a shared waypoint tracker that adds no obstacle avoidance of its own; NaVILA's high-level commands were converted into local waypoints for the same tracker.

### Real-world quadruped navigation results on Ghost Vision 60 {#real-world-results}

On a physical Ghost Robotics Vision 60 quadruped running only a forward RGB camera and odometry, GEAR-Nav reached within 0.5 m of the target without contact or safety intervention in 52 of 60 trials (86.7%), compared with 54 of 60 (90.0%) for VEGA. Every safety intervention counted as a collision.

<img src="/images/navigation-vla-gear-nav/real-world-trials.webp" alt="GEAR-Nav Figure 4: real-world navigation routes on a Ghost Robotics Vision 60 quadruped across Scenario 1 (Person, language goal), Scenario 2 (Blue chair, waypoint goal), and Scenario 3 (Scooter, image crop goal), showing solid orange GEAR-Nav paths reaching the starred targets while dashed baseline trajectories for OmniVLA, TIC-VLA, and NaVILA end in failure crosses" width="1532" height="615" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 4 from Abeysinghe et al. (arXiv:2612.11564): recorded GEAR-Nav trajectories (orange) versus schematic failed baseline paths on the Ghost Vision 60 across three physical test scenarios.*

| Method | S1 Person (Lang) S / C / Cl | S2 Blue chair (Waypoint) S / C / Cl | S3 Scooter (Image) S / C / Cl | Overall success |
|---|---|---|---|---:|
| OmniVLA | 15% / 85% / 0.35 m | 0% / 65% / 0.32 m | 0% / 50% / 0.44 m | 5.0% (3/60) |
| TIC-VLA | 0% / 100% / N/A | 10% / 85% / 0.37 m | 0% / 100% / N/A | 3.3% (2/60) |
| NaVILA | 0% / 100% / N/A | 0% / 80% / 0.35 m | 0% / 45% / 0.31 m | 0.0% (0/60) |
| VEGA | **95%** / **5%** / 0.93 m | 75% / 25% / 0.56 m | **100%** / **0%** / 0.94 m | **90.0%** (54/60) |
| GEAR-Nav | 80% / 20% / **0.97 m** | **80%** / **0%** / **0.61 m** | **100%** / **0%** / **1.05 m** | 86.7% (52/60) |

*Table I from Abeysinghe et al. (2026); 20 trials per method and scenario. S = contact-free success within 0.5 m, C = collision or safety intervention rate, Cl = mean minimum obstacle clearance on collision-free runs (N/A when all 20 runs collided).*

Two details stand out in the hardware logs. First, GEAR-Nav cleared obstacles with more margin than VEGA in every scenario—by +4 cm in Scenario 1, +5 cm in Scenario 2, and +11 cm in Scenario 3, averaging 6.7 cm wider minimum clearance on collision-free trials. Second, GEAR-Nav's four collisions all happened in Scenario 1 (passing a chair toward a person in orange); its four missed trials in Scenario 2 ended without contact or intervention. Because each real scene used a different goal modality (language in S1, waypoint in S2, image crop in S3), the hardware benchmark does not isolate how goal modality affects accuracy.

### NVIDIA Isaac Sim navigation benchmark results {#isaac-sim-results}

In NVIDIA Isaac Sim—100 trials per method across a hospital lobby, a hospital corridor, and a warehouse populated with moving pedestrians—GEAR-Nav reached the goal in 89.0% of trials (267/300) and reached it without collision in 82.0% of trials (246/300: 87 in the lobby, 80 in the corridor, 79 in the warehouse).

<img src="/images/navigation-vla-gear-nav/isaac-sim-scenarios.webp" alt="GEAR-Nav Figure 5: NVIDIA Isaac Sim evaluation environments showing a wheeled robot navigating around wheelchairs, moving pedestrians, carts, and shelves toward starred target people in a hospital lobby, hospital corridor, and warehouse" width="1532" height="350" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 5 from Abeysinghe et al. (arXiv:2612.11564): Isaac Sim test environments with static clutter and moving pedestrians (100 trials per scenario per method).*

| Method | Lobby S / C / Cl | Corridor S / C / Cl | Warehouse S / C / Cl | Mean S / C |
|---|---|---|---|---:|
| OmniVLA | 42% / 58% / 0.04 m | 6% / 96% / 0.00 m | 4% / 16% / 0.13 m | 17.3% / 56.7% |
| TIC-VLA | 18% / 50% / 0.45 m | 90% / 4% / 0.48 m | 74% / 6% / 0.61 m | 60.7% / 20.0% |
| NaVILA | 80% / **0%** / 0.84 m | 90% / **2%** / 0.53 m | 0% / **0%** / 1.52 m | 56.7% / **0.7%** |
| VEGA | **100%** / **0%** / 0.85 m | **90%** / 10% / 0.49 m | **100%** / **0%** / 1.06 m | **96.7%** / 3.3% |
| GEAR-Nav | 92% / 6% / **0.89 m** | 89% / 10% / **0.56 m** | 86% / 12% / **1.71 m** | 89.0% / 9.3% |

*Table II from Abeysinghe et al. (2026); goal reaching (S) and collisions (C) are tallied separately, and clearance (Cl) covers collision-free trials.*

The Isaac Sim table carries two evaluation caveats that mirror broader robot benchmark pitfalls we analyzed in [LIBERO benchmark results](/tutorials/libero-benchmark-results/). First, the simulator passes the target person's exact robot-frame coordinates at every policy query, so Table II isolates obstacle-aware path generation from visual person identification. Second, clearance is meaningless without completion: in the warehouse, NaVILA logged 1.52 m of clearance and 0% collisions solely because it never reached the goal in any of its 100 trials. Across all three scenes, VEGA stays ahead of GEAR-Nav on both completion (96.7% vs 89.0%) and collision rate (3.3% vs 9.3%), while GEAR-Nav posts higher collision-free clearance in every environment (0.89 vs 0.85 m, 0.56 vs 0.49 m, and 1.71 vs 1.06 m).

## GEAR-Nav vs VEGA: navigation VLA deployment trade-offs {#gear-nav-vs-vega}

Choosing between GEAR-Nav's energy-gradient distillation and VEGA's planner-trajectory distillation comes down to whether a team prioritizes a planner-free training pipeline and wider obstacle clearance (GEAR-Nav) or peak completion rate and fewer simulated collisions (VEGA).

- **Planner-free training vs peak completion rate.** Eliminating the offline motion planner simplifies label generation over millions of video frames, yet VEGA leads by 7.7 percentage points in Isaac Sim goal reaching (96.7% vs 89.0%), cuts simulated collisions by nearly two-thirds (3.3% vs 9.3%), and finishes two more real-world runs (54/60 vs 52/60). Teams that already maintain a fast offline geometric planner for static training clips currently get higher completion from planner-supervised trajectories.
- **Open-loop inference without energy verification.** At deployment, GEAR-Nav runs 14 neural updates without querying an ESDF or checking whether each step lowers the energy—the paper notes that an individual inference step can raise energy. Pairing the policy with a lightweight runtime safety filter or local depth check remains necessary for safety-critical mobile robots.
- **Monocular visibility boundaries.** On 278 held-out video pairs evaluated beyond 2 m ahead, a modeled 0.50 m robot footprint still crossed outside observed free space on 49.3% of refined paths (compared with 57.2% for straight paths ending equally close to the goal, with a 5 mm median gain at the tightest point). That metric combines unmapped regions with mapped obstacles, showing how single-frame monocular visibility constrains longer local paths.
- **Reproducibility gap.** As of December 10, 2026, neither training code nor checkpoints are public for GEAR-Nav v1, and all hardware and simulator numbers are self-reported by the University of Maryland authors.

If your team already runs an offline geometric planner on reconstructed video clips, VEGA's trajectory distillation currently delivers higher goal completion; if you want to train thin adapters over a frozen VLA directly from differentiable geometric costs with extra clearance margin, GEAR-Nav provides the concrete recipe—assuming you add a runtime safety check around its 14 open-loop updates. More evaluations of embodied policies and robotics foundations live in our [Frontier Research archive](/tutorials/category/frontier-research/).

## References {#references}

1. Yohan Abeysinghe, Gershom Seneviratne, Jianyu An, and Dinesh Manocha. *GEAR-Nav: Geometric Energy-Guided Aggregation and Refinement for Vision-Language Navigation*. arXiv:2612.11564v1, December 7, 2026. [https://arxiv.org/abs/2612.11564](https://arxiv.org/abs/2612.11564)
2. Gershom Seneviratne, Yohan Abeysinghe, Jianyu An, Vaibhav Shende, Rahul Kumar, and Dinesh Manocha. *VEGA: Learning Navigation VLAs from In-the-Wild Egocentric Video with Geometric Trajectory Supervision*. arXiv:2606.18426v2, July 29, 2026. [https://arxiv.org/abs/2606.18426](https://arxiv.org/abs/2606.18426)
3. Noriaki Hirose, Catherine Glossop, Dhruv Shah, and Sergey Levine. *OmniVLA: An Omni-Modal Vision-Language-Action Model for Robot Navigation*. arXiv:2509.19480, 2025. [https://arxiv.org/abs/2509.19480](https://arxiv.org/abs/2509.19480)
4. An-Chieh Cheng, Yandong Ji, Zhaojing Yang, Zaitian Gongye, Xueyan Zou, Jan Kautz, Erdem Bıyık, Hongxu Yin, Sifei Liu, and Xiaolong Wang. *NaVILA: Legged Robot Vision-Language-Action Model for Navigation*. 2025. [https://navila-bot.github.io/](https://navila-bot.github.io/)
5. Zihao Huang, Yuxiang Zhang, Jiaqi Liu, Rui Song, Chen Tang, and Jun Ma. *TIC-VLA: A Think-in-Control Vision-Language-Action Model for Robot Navigation in Dynamic Environments*. arXiv:2602.02459, 2026. [https://huggingface.co/papers/2602.02459](https://huggingface.co/papers/2602.02459)
