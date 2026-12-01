---
layout: article-sky
article_variant: research-review
lang: en
title: "LLM-Based Robot Manipulation With Sparse Keyposes: SOLVE Architecture, Cost, and Limits"
seo_title: "LLM-Based Robot Manipulation: SOLVE Sparse Keyposes Explained"
description: "SOLVE cuts LLM-based robot manipulation cost 12x to $1.7/episode via sparse 6-DoF keyposes, hitting 74.5% on RoboDojo, 84.5% on RoboLab, and 88% on UR12e."
keywords: "llm based robot manipulation, llm for robotic manipulation, robot manipulation benchmark, sparse keyposes, SOLVE robot policy, training-free robot agent"
tags: [robotics, embodied-ai, benchmarks, agent-infrastructure, research]
categories: [frontier-research]
permalink: /tutorials/llm-based-robot-manipulation/
thumbnail: "/images/llm-based-robot-manipulation/cover.jpg"
og_image: "/images/llm-based-robot-manipulation/cover.jpg"
date: 2026-12-01
last_modified_at: 2026-12-01
author_name: "AgentsPulse Editorial Team"
cover_alt: "Four robot manipulation paradigms compared (VLA/WAM, code-as-policy, step-wise LLM, and SOLVE sparse keyposes), teleoperation compression from 100 frames to 6 keyposes, and benchmark results showing SOLVE leading RoboDojo-Sim at 74.5% ($1.7/episode) and RoboLab-120 at 84.5%"
cover_width: 1600
cover_height: 716
zoomable_images: true
review_eyebrow: "Robot agent architecture"
research_scope: "Primary paper SOLVE: Sparse, Ordered Keyposes Make LLM Agents Versatile and Efficient Robot Manipulators (arXiv:2611.34750v1, Tsinghua University & NVIDIA, November 25, 2026), its supplementary appendix (Tables 6–11, Figure 8), and the official project page (serenos.github.io/solve-website), all inspected December 1, 2026"
scope_note: "Written December 1, 2026, six days after the preprint release. The project page marks code as coming soon, so all figures are from the authors' evaluations (including the official RoboDojo seed-3 run) and have no independent third-party reproduction yet."
dek: "Step-wise LLM robot agents spend 150+ calls and $21 per episode inching a gripper forward, while learned VLA and world action models stall on unseen tasks. Tsinghua University and NVIDIA's SOLVE compresses manipulation into sparse, ordered 6-DoF keyposes grounded by on-demand 3D pixel queries, reaching 74.5% on RoboDojo, 84.5% on RoboLab-120, and 88% zero-shot on a real UR12e at $1.7 per episode—while exposing contact physics and 11.7-second inference latency as the real bottlenecks."
key_takeaways:
  - "Compressing 57,534 DROID teleoperation episodes shows over 91% of robot arm travel lies on straight segments longer than 5 cm, and a grasp or release compresses from 96 recorded actions (15 Hz) to 6.0 keyposes within 2 cm / 10° tolerance."
  - "SOLVE pairs a frozen multimodal LLM with four online tools—emitting up to 5 ordered 6-DoF keyposes per move_eef call (30 for drawing) and querying 3D coordinates only for task-critical pixels—while a non-learned motion planner interpolates straight segments."
  - "On RoboDojo-Sim (42 tasks, official seed-3 run), SOLVE with GPT-6 Astra reaches 74.5% success at $1.7 per episode, 18.1 points above the best leaderboard entry (GO-3 Nano Preview, 56.4%) and 12x cheaper than the step-wise GPT-6 Astra baseline ($21.1, 22.5%)."
  - "On RoboLab-120 without task guides, the same agent reaches 84.5% (27.4 points above SenseNova-RoboRSI); on a real UR12e arm zero-shot across 16 tasks, it completes 75 of 85 episodes (88%) at 6.6 minutes per episode."
  - "Failure analysis across 269 RoboDojo episodes attributes over three-quarters of failures to grasp slip or placement alignment and zero primary failures to 3D measurement or memory, leaving contact force control and 11.7-second call latency as the main boundary."
article_toc:
  - id: "llm-based-robot-manipulation-action-granularity"
    label: "Action Granularity"
  - id: "solve-sparse-keypose-architecture"
    label: "SOLVE Architecture"
  - id: "sparse-3d-pixel-queries"
    label: "3D Pixel Queries"
  - id: "self-evolution-frozen-rules"
    label: "Frozen Experience Rules"
  - id: "robot-manipulation-benchmark-results"
    label: "Benchmark & Cost Results"
  - id: "real-robot-transfer-and-failure-modes"
    label: "Real Hardware & Failure Modes"
  - id: "when-to-use-llm-for-robotic-manipulation"
    label: "When Sparse Keyposes Fit"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/gpt-6-astra-robotics/"
    title: "GPT-6 Astra Robotics"
    description: "NVIDIA's earlier RoboLab-120 benchmark of GPT-6 Astra and why step-wise inference took 97% of the episode clock."
  - url: "/tutorials/physical-agents-world-action-models/"
    title: "From VLA Policies to World Action Models"
    description: "How vision-language-action policies and video world models represent dynamics—and where they stall on unseen tasks."
  - url: "/tutorials/visual-foundation-models-force/"
    title: "Visual Foundation Models and Force"
    description: "Why vision backbones detect contact moments well but still miss contact force magnitude."
---
LLM-based robot manipulation usually hits an expensive wall: calling a frontier multimodal model for every small gripper movement burns more than 150 API calls and $21 per episode while still failing three-quarters of long-horizon tasks. On November 25, 2026, researchers from Tsinghua University and NVIDIA published [SOLVE](https://arxiv.org/abs/2611.34750), a training-free agent architecture that changes the action interface rather than the model weights. Instead of predicting dense 15–50 Hz motor chunks or inching forward one step per call, the model outputs a short sequence of absolute 6-DoF end-effector keyposes, queries 3D coordinates only for the pixels it needs, and lets a classical motion planner interpolate the straight-line path between them.

That single interface change separates the agent from both learned robot policies and earlier LLM controllers. In the authors' evaluations across two simulated benchmarks and a real UR12e arm, SOLVE reaches 74.5% success on RoboDojo-Sim (18.1 points above the best leaderboard entry) and 84.5% on RoboLab-120 at an average API cost of $1.7 per episode with GPT-6 Astra—12 times cheaper than the step-wise baseline running the exact same model—and completes 75 of 85 zero-shot episodes on physical hardware. The study also clarifies where the approach stops working: inference averages 11.7 seconds per call, confining SOLVE to quasi-static scenes, and over three-quarters of remaining failures happen at physical contact rather than perception or planning.

## LLM-based robot manipulation action granularity: sparse keyposes vs dense control {#llm-based-robot-manipulation-action-granularity}

LLM-based robot manipulation fails at dense control because human teleoperation itself is geometrically sparse, so forcing a slow, expensive reasoning model to emit dozens of tiny steps wastes token budget and compounds errors. To quantify that sparsity before designing SOLVE, the Tsinghua and NVIDIA team compressed 57,534 successful human-teleoperated episodes from the real-robot DROID dataset alongside RoboDojo demonstrations using the Ramer–Douglas–Peucker algorithm, keeping only the start, end, gripper state transitions, and the farthest intermediate frames needed to stay within a 2 cm position and 10° orientation tolerance.

The compression ratios are steep on both real and simulated robots. A single grasp or release spans a median of 96 recorded actions on DROID (15 Hz) and 56 actions on RoboDojo (25 Hz), yet collapses to 6.0 and 4.9 keyposes respectively—a 16x and 11x reduction. Across an entire DROID episode, the median trajectory compresses to 13 keyposes, roughly one per second. Over 91% of total arm travel sits on straight segments longer than 5 cm, and at a tighter 1 cm tolerance, 92.6% of DROID travel follows segments whose actual path length stays within 1.11 times the straight chord.

<img src="/images/llm-based-robot-manipulation/cover.jpg" alt="Comparison of VLA/WAM, code-as-policy, step-wise LLM, and SOLVE sparse keyposes alongside teleoperation compression and RoboDojo/RoboLab results" width="1600" height="716" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*Figure 1. Four ways to drive a robot through a manipulation primitive, teleoperation compression into 6 keyposes, and headline RoboDojo-Sim and RoboLab-120 results. Source: Xiang Li, Hongyu Zhou et al., SOLVE (arXiv:2611.34750).*

That geometry explains why existing control paradigms sit at awkward extremes:

| Paradigm | Action interface | Feedback loop | Main bottleneck |
|---|---|---|---|
| VLA / WAM | Dense motor chunks at 10–50 Hz | Closed-loop, high frequency | Data-hungry; weak generalization to unseen tasks without demonstrations (≤22.9% on RoboDojo Open) |
| Code-as-policy | Generated program over fixed primitives | Feedback only when program returns | Primitive library limits task coverage; failed mid-program steps are caught too late |
| Step-wise LLM | One small delta or pose per model call | Closed-loop every step | ~155 calls and ~$21/episode; runs out of step budget on long-horizon tasks |
| SOLVE (sparse keyposes) | 1–5 ordered absolute 6-DoF keyposes per call | Closed-loop after each primitive | Quasi-static latency (~11.7 s/call); no continuous force feedback during contact |

We saw this same latency wall in our earlier breakdown of [NVIDIA's Astranomy study on GPT-6 Astra robotics](/tutorials/gpt-6-astra-robotics/), where step-wise API calls filled roughly 97% of the episode clock, and in our review of [vision-language-action and world action models](/tutorials/physical-agents-world-action-models/), where learned policies struggled to transfer across unseen object layouts. SOLVE keeps the visual feedback loop of a direct LLM policy while offloading dense interpolation to a standard motion planner.

## SOLVE sparse keypose architecture for LLM robotic manipulation {#solve-sparse-keypose-architecture}

SOLVE runs a frozen multimodal LLM inside a minimal four-tool runtime where each model call emits exactly one tool invocation, keeping only the latest two camera observations as images in context to bound token cost. The same agent code, tool definitions, and motion executor run across dual-arm and single-arm robots; moving to a new embodiment requires changing only the kinematic model, camera calibration, and robot description in the system prompt.

<img src="/images/llm-based-robot-manipulation/solve-architecture.webp" alt="SOLVE architecture showing query_points 3D grounding, LLM agent tool selection, sparse ordered keyposes executed in 5 cm segments, and offline merged experience rules" width="1600" height="770" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*Figure 2. SOLVE is sparse at three levels: up to 5 keyposes per action call, a handful of queried pixels per keypose, and at most 5 merged task rules plus 8 general rules. Source: SOLVE (arXiv:2611.34750).*

Four design details make the `move_eef` keypose interface tractable for a language model without robot-specific fine-tuning:

- **Ordered primitive batches:** One `move_eef` call specifies up to five absolute 6-DoF grasp-point poses—roughly one manipulation primitive such as approach, descend-and-close, and lift—matching the 5–6 keypose empirical median per grasp. For continuous strokes like real-robot drawing, the cap is raised to 30 keyposes per call, letting the agent draw a 305-keypose portrait in 15 calls instead of 61+.
- **Absolute targets with partial specification:** Each keypose names world-frame position, orientation (pitch, roll, yaw), and gripper opening, and the agent writes only the dimensions it wants to change while holding the rest constant. Naming dimensions for both arms moves them simultaneously.
- **Arrive, then actuate:** Gripper opening or closing executes only after the arm reaches the target pose, turning "move there and grasp" into a single keypose rather than two sequential commands.
- **Agent-set speed ramps:** Each keypose accepts an optional trapezoidal ramp parameter (0–12 steps) controlling acceleration and braking. The agent chooses slower ramps for carrying liquids or gentle placement and fast ramps for knocking objects over.

Underneath, the non-learned executor splits each keypose transition into straight segments capped at 5 cm of translation and 20° of rotation, solves joint paths via a motion planner, and stops before any unreachable segment—returning exact failure feedback so the LLM can replan on the next call. In controlled ablations capping `move_eef` at 1, 3, or 5 keyposes per call, RoboDojo success stayed flat (69.8%, 67.8%, and 68.2%), while model calls per episode dropped 40% from 56.6 to 33.7. Even with five allowed, the agent voluntarily sent 1–3 keyposes in 89% of simulation calls so it could inspect intermediate visual outcomes.

## Sparse 3D pixel queries for metric grounding in RGB cameras {#sparse-3d-pixel-queries}

SOLVE grounds sparse keyposes in 3D using a `query_points` tool that takes up to 32 agent-selected pixels from any calibrated camera view—such as a cup rim, peg tip, or socket hole—and returns their world coordinates plus measurement source without advancing the environment step counter. Because every keypose is an absolute 3D commitment, guessing depth from 2D RGB images fails on millimeter-tolerance tasks.

In simulation (RoboDojo and RoboLab, which expose calibrated RGB cameras without stereo depth), `query_points` uses a two-stage pipeline:

1. **Cross-view epipolar matching:** For each queried pixel, the tool searches along its epipolar line in other current cameras—and then recent wrist-camera frames under stricter thresholds—using plane-induced patch warping and normalized cross-correlation to handle large scale and viewpoint differences between head and wrist views. Points are accepted only if they pass confidence, uniqueness, and texture checks.
2. **Table-scaled monocular fallback:** On textureless surfaces or single-view occlusions where triangulation rejects a pixel, the tool falls back to Depth Anything 3 run once per observation across all views, with scale corrected per view by intersecting table-pixel rays against the known table plane. On real hardware, `query_points` reads FoundationStereo depth from the wrist infrared stereo camera first, then falls back to cross-camera triangulation and the table plane.

Crucially, every returned 3D coordinate carries a source tag (`triangulated`, `monocular`, or `stereo`) and match confidence. That metadata lets the agent decide whether to act immediately or move a wrist camera closer to re-query a high-contrast pixel before a contact-critical move.

| 3D query source (offline, 1,182 Precision pixels) | Pixel coverage | Median error | Share within 1 cm |
|---|---|---|---|
| Ray–table plane intersection | 100% | 51.6 mm | 10% |
| Object silhouettes | 97% | 20.0 mm | 36% |
| Epipolar matching (current views) | 24% | 4.8 mm | 68% |
| Epipolar matching (+ past wrist frames) | 37% | 4.6 mm | 66% |
| Full SOLVE pipeline (epipolar + DA3 + table) | 100% | 5.4 mm | 64% |

*Source: SOLVE (arXiv:2611.34750), Table 7, measured against simulator ground-truth depth on RoboDojo Precision tasks.*

On holes where silhouette heuristics break down (such as coin deposition), epipolar matching cuts median error roughly tenfold (2.8 mm vs. 36.4 mm). In the RoboDojo ablation (Table 5), adding `query_points` on top of sparse keyposes lifts overall success from 49.5% to 62.2% and nearly doubles Precision from 32.5% to 60.0% with almost no change in model calls (31.9 to 35.2).

## Frozen merged experience rules vs continuous self-evolution {#self-evolution-frozen-rules}

Frozen merged experience rules outperform continuous self-evolution in SOLVE because unconstrained reflection overwrites general lessons with single-episode anecdotes once the 10-note buffer fills up. Instead of fine-tuning weights, SOLVE improves from execution feedback on disjoint training layouts—and offers a concrete systems lesson for [self-evolving agent architectures](/tutorials/self-evolving-agents-review-en/).

When the authors let SOLVE keep updating its 10-note task memory over 20 consecutive rounds on new RoboDojo layouts, success rose from 59.8% (no notes) to 66.0% at round 5, 68.4% at round 10, and 69.0% at round 15—then fell back to 65.6% by round 20, with individual rounds swinging wildly between 57.1% and 76.2%. Once the 10-note buffer filled up, the agent stopped adding general lessons and overwrote older rules with episode-specific anecdotes from the latest rollout. Worse, raw reflection notes frequently urged the agent to "verify carefully," which caused it to burn through the environment step budget and time out.

SOLVE avoids this collapse with a strict offline merge-and-freeze protocol:

- Run three independent 5-rollout writing sessions per task (15 rollouts total) on non-evaluation layouts.
- Merge the three note sets in a single LLM call that keeps only lessons supported by at least two rollouts, strips all layout-specific coordinates, enforces a `"When <condition>: <action>"` format under 70 words, and requires an explicit step or retry bound on any verification rule (at most 5 rules per task).
- Distill 8 cross-task general rules (covering measurement, grasping, transport, reachability, arm allocation, placing, move merging, and step budgeting) from lessons recurring across at least five tasks, then freeze both rule sets at test time.

On RoboDojo, frozen merged rules hold steady at 68.3%–68.6% across runs without extra API calls, adding +15.0 points on Open tasks and +12.5 on Precision. In a 49-episode controlled comparison (Table 9, GPT-6.1 Sol), removing either the demonstration-derived task guide or the frozen rules dropped solved episodes from 33/49 (67.3%) to 27/49 (55.1%), while removing both dropped it to 19/49 (38.8%, exact McNemar *p* = 0.009). Both inputs convey high-level strategy in the agent's action space, making them partly interchangeable when demonstrations are unavailable.

## Robot manipulation benchmark results: RoboDojo, RoboLab-120, and RoboTwin 2.0 {#robot-manipulation-benchmark-results}

Across three simulated benchmarks, SOLVE outperforms both learned VLA/WAM policies and earlier LLM agents while cutting per-episode API spend by more than an order of magnitude.

### RoboDojo-Sim (42 dual-arm tasks, RGB-only)

In the official seed-3 evaluation (2,100 episodes across two ARX-X5 arms), SOLVE with frozen experience rules and GPT-6 Astra reaches **74.5% success** (78.9 partial-credit score), leading every dimension on the board:

| Method | Category | Gen. (Std) | Gen. (Rand) | Precision | Long-Horizon | Memory | Open | Average SR |
|---|---|---|---|---|---|---|---|---|
| GR00T N1.7 | VLA | 2.4% | 0.0% | 0.7% | 3.6% | 0.9% | 0.2% | 1.3% |
| π0.5 | VLA | 14.9% | 1.4% | 5.5% | 14.7% | 4.7% | 1.7% | 6.9% |
| WALL-OSS-1.0-lite | VLA | 45.4% | 30.4% | 29.1% | 32.2% | 56.0% | 19.6% | 35.0% |
| VPP2 | WAM | 46.4% | 12.6% | 35.2% | 37.0% | 55.6% | 4.1% | 32.3% |
| GPT-6 Astra (RoboProbe) | Step-wise LLM | 32.7% | 28.3% | 4.0% | 8.2% | 38.7% | 31.0% | 22.5% |
| PyRUA-Lean | Code agent | 45.3% | 41.0% | 38.2% | 43.8% | 68.3% | 58.2% | 50.4% |
| GO-3 Nano Preview | Agent + WAM | 43.0% | 24.3% | 76.0% | 53.5% | 63.7% | 55.2% | 56.4% |
| SOLVE + exp (GPT-6.1 Sol)† | Sparse keyposes | 59.2% | 55.9% | 72.5% | 46.2% | 91.2% | 72.5% | 68.0% |
| **SOLVE + exp (GPT-6 Astra)‡** | **Sparse keyposes** | **61.7%** | **64.4%** | **81.5%** | **61.0%** | **94.3%** | **72.8%** | **74.5%** |

*Source: SOLVE (arXiv:2611.34750), Table 1. †Mean of two runs on seeds 0–1 (5 episodes/task). ‡Official evaluation on seed 3 (50 episodes/task).*

The gap between GPT-6 Astra (RoboProbe) at 22.5% and SOLVE running the same GPT-6 Astra model at 74.5%—a **52.0-point jump**—comes entirely from the harness and action representation, echoing the broader pattern that [the agent runtime and harness control loop](/tutorials/agent-framework-harness-runtime-production/) often dominates raw model swaps. Even with the cheaper GPT-6.1 Sol, SOLVE reaches 68.0% (61.5% without notes), and swapping in Gemini 4 Argon (high effort) on the 49-episode subset solved 30/49 (61.2%) in fewer calls (29.4 vs. 37.8) with zero prompt edits.

### API cost, RoboLab-120, and RoboTwin 2.0

At API list prices averaged across RoboDojo and RoboLab, SOLVE costs **$1.7 per episode** with GPT-6 Astra and **$0.5 per episode** with GPT-6.1 Sol—12x and 42x less than the **$21.1 per episode** of step-wise GPT-6 Astra Direct. On the public 50-episode RoboDojo subset, SOLVE (Astra) achieves 74% success in 36 model calls versus 26% in 154 calls for the step-wise baseline.

On **RoboLab-120** (single-arm Franka, 120 tasks, 5 episodes/task, no task guides), SOLVE reaches **84.5%** with self-evolved rules (79.8% on its first zero-notes rollout), beating SenseNova-RoboRSI (57.1%) by 27.4 points, Lakeside (51.0%), BiMind v0.5 (49.2%), FLUX 3 Action (42.9%), Cosmos3-Nano (36.8%), and π0.5 (28.0%). Difficulty degradation is notably shallow: SOLVE drops only 2.6 points from Simple (85.0%) to Complex (82.4%), whereas competing methods lose 8.8 to 20.9 points.

In the appendix's **RoboTwin 2.0** evaluation (50 tasks, GPT-6.1 Sol with one demonstration guide per task), SOLVE averages **94.8%** (94.6% Easy, 95.0% Hard) at a median of 8 model calls and ~$0.17 per episode, compared to 89.0% for leaderboard runner-up CloudRobo-WM (95.3% Easy, 82.7% Hard). The authors explicitly note a protocol caveat here: SOLVE was evaluated on 10 episodes per task (versus 100 on the leaderboard) using an API model and one demonstration guide rather than 50 training demonstrations, so the comparison contrasts paradigms rather than matched training budgets.

## Real-robot zero-shot transfer and failure modes {#real-robot-transfer-and-failure-modes}

On a physical UR12e arm with a Robotiq 2F-85 gripper, a wrist Orbbec Gemini 335Lg stereo camera, and a fixed third-person RealSense, SOLVE completed **75 of 85 episodes (88%)** zero-shot across 16 tasks—running the exact same agent, tools, and executor with zero pre-collected demonstrations, guides, or experience notes, and succeeding at least once on every task.

<img src="/images/llm-based-robot-manipulation/solve-three-robots.webp" alt="Three environments and three robots driven by SOLVE: dual-arm ARX-X5 in RoboDojo, single-arm Franka in RoboLab-120, and a real UR12e performing shirt folding, peg-in-hole, pouring, in-context building, and Gomoku" width="1600" height="720" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*Figure 3. One agent across three robots: dual-arm ARX-X5 (RoboDojo), Franka (RoboLab-120), and real UR12e zero-shot across 16 tasks. Source: SOLVE (arXiv:2611.34750).*

The real-robot logs show the agent dynamically adapting keypose density to task geometry: 1.6 keyposes per `move_eef` call on 1 mm-clearance peg-in-hole insertion (where it looks after nearly every move), 2.3–2.6 on multi-step stacking, and 20.3 on portrait drawing (305 keyposes in 15 calls). Because model calls stay bounded between 11 and 33 per episode (mean 21.9), API cost tracks how often the agent needs visual feedback rather than stroke length. The agent also exhibited closed-loop recovery without task-specific rules: lowering a marker by 1.5 mm after spotting a broken test stroke, lifting a thin shirt hem slightly to verify visually after the gripper reported an empty grasp, and waiting to rebuild a block castle until the human demonstrator finished scattering the pieces.

### Where SOLVE breaks: contact physics and inference latency

The 10 real-robot failures cluster sharply in three contact-heavy tasks: shirt folding (6/10, fabric sliding with the gripper), 1 mm peg-in-hole insertion (2/5, releasing before both pegs seated and triggering a protective stop), and portrait drawing (3/5, pen grasp clearance bringing the wrist camera near the table).

The authors' RoboDojo failure breakdown across 269 evaluated episodes per model (Figure 4) confirms the same boundary at scale:

<img src="/images/llm-based-robot-manipulation/solve-failure-analysis.webp" alt="Sankey diagram of RoboDojo failures across 269 episodes: 82 failures for GPT-6 Astra and 101 for GPT-6.1 Sol, dominated by grasp slip/empty grasp and placement/alignment, with zero primary failures from 3D measurement or memory" width="1600" height="578" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*Figure 4. Primary failure causes on RoboDojo (269 episodes per model). Over three-quarters of failures stem from grasp slip or placement alignment; zero are primarily attributed to 3D measurement or memory. Source: SOLVE (arXiv:2611.34750), Figure 8.*

- **Contact physics dominates failures:** For GPT-6 Astra (82 failures of 269), grasp slip/empty grasp accounts for 45 failures and placement/alignment for 24—84% combined—followed by planner refusal (8), strategy (3), and other (2). GPT-6.1 Sol (101 failures) shows the same split: 40 grasp slip, 39 placement/alignment, 16 planner refusal, 5 strategy, and 1 other. **Zero failures** are primarily caused by wrong 3D measurements or memory loss. This aligns closely with our recent analysis of [visual foundation models and contact force](/tutorials/visual-foundation-models-force/) and our [world action model attention-head breakdown](/tutorials/world-action-model-architecture/): visual systems locate objects and detect contact timing reliably, yet still lack the continuous force-magnitude feedback needed to seat tight pegs or manipulate slipping fabric.
- **Quasi-static speed ceiling:** Logged real-robot episodes averaged **6.6 minutes** (up to 12.4 minutes for a full human-vs-robot Gomoku game). Each model call took a median of **11.7 seconds** versus **6.1 seconds** for physical motion execution. Because inference sets the clock, SOLVE cannot handle dynamic catching, fast conveyor tracking, or reactive stabilization.

## LLM for robotic manipulation: when sparse keyposes fit {#when-to-use-llm-for-robotic-manipulation}

Sparse keypose policies like SOLVE are already practical for quasi-static, open-vocabulary, and long-horizon manipulation where collecting task-specific teleoperation data is too slow, while learned low-level policies remain mandatory for high-frequency, contact-rich control.

For robotics engineers evaluating whether to adopt this architecture once code or an internal replica is built:

1. **Use sparse keyposes for open-ended, quasi-static workflows:** Tabletop sorting, multi-step kitting, visual inspection, in-context assembly, and tasks requiring memory or reasoning over unseen objects fit SOLVE's sweet spot—especially when API costs around $0.5–$1.7 per episode are acceptable for prototyping or low-throughput automation.
2. **Instrument 3D queries with source metadata:** Exposing whether a 3D coordinate came from stereo, cross-view triangulation, or monocular fallback—rather than hiding uncertainty behind a single depth map—is what lets the LLM decide when to move a wrist camera closer before committing to a grasp.
3. **Merge and freeze self-evolved rules:** If you add rollout-based reflection, aggregate lessons across independent runs, enforce explicit retry/step bounds, and freeze the resulting prompt rules before deployment so single outlier episodes cannot overwrite general heuristics.
4. **Pair with a force-aware low-level controller for tight tolerances:** Anytime clearance drops to ~1 mm or objects deform and slip (fabric, cables, tight insertions), sparse kinematic waypoints alone hit a ceiling. As the authors note, the next architectural step is delegating contact-rich segments to a learned force- or tactile-feedback low-level policy while keeping the LLM agent at the sparse-keypose layer.

## References {#references}

1. Xiang Li, Hongyu Zhou, Ya-Li Li, Tao Li, Rui Zhang, Junjie Lai, Weihua Zhang, and Shengjin Wang (Tsinghua University & NVIDIA), *SOLVE: Sparse, Ordered Keyposes Make LLM Agents Versatile and Efficient Robot Manipulators*, [arXiv:2611.34750](https://arxiv.org/abs/2611.34750), November 25, 2026.
2. SOLVE Official Project Page (real-robot rollouts and full episode videos), [serenos.github.io/solve-website](https://serenos.github.io/solve-website), accessed December 1, 2026.
3. Alexander Khazatsky et al., *DROID: A Large-Scale In-the-Wild Robot Manipulation Dataset*, Robotics: Science and Systems (RSS), 2024 (source of the 57,534 compressed teleoperation episodes cited in SOLVE).
4. Haotong Lin et al., *Depth Anything 3: Recovering the Visual Space from Any Views*, [arXiv:2511.10647](https://arxiv.org/abs/2511.10647), 2025 (monocular depth fallback in SOLVE's sparse metric query pipeline).
