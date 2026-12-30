---
layout: article-sky
article_variant: research-review
lang: en
title: "Semantic SLAM Benchmark: Seasoned Place Results Across 180 Sessions"
seo_title: "Semantic SLAM Benchmark: Seasoned Place 180-Session Results"
description: "Seasoned Place semantic SLAM benchmark across 180 RGB-D sessions: 10 open-vocabulary methods, CT2 motion limits, and timestamp vs. event collapse."
keywords: "semantic slam, slam semantic map, metric semantic slam, semantic visual slam, semantic slam paper, seasoned place benchmark, preseasoned-slam, 3d scene graphs"
tags: [robotics, embodied-ai, semantic-slam, 3d-vision, benchmarks, scene-graphs]
categories: [frontier-research]
permalink: /tutorials/semantic-slam-benchmark-seasoned-place/
thumbnail: "/images/semantic-slam-benchmark-seasoned-place/cover.png"
og_image: "/images/semantic-slam-benchmark-seasoned-place/cover.png"
date: 2026-12-30
last_modified_at: 2026-12-30
author_name: "AgentsPulse Editorial Team"
cover_alt: "Seasoned Place overview showing 119 chronological office sessions across 251 objects, conditional drone location distributions under Meeting versus Cleanup events, and a novice versus seasoned robot preparing a room"
cover_width: 1600
cover_height: 706
zoomable_images: true
review_eyebrow: "Benchmark & Architecture Analysis"
research_scope: "Seasoned Place (arXiv:2612.41439v1, Dec 24, 2026; Seoul National University and KAIST), official benchmark repository JeonghwaHeo/seasoned-place, Hugging Face dataset Y-Jang/seasoned-place, and reference system tentothepowerof3/preseasoned_slam"
scope_note: "Seasoned Place records two academic laboratory rooms (a 55 m² office over 6 weeks and a 68 m² shared conference room over 11 weeks) under scripted event schedules; ground-truth poses are validated against held-out LiDAR and depth residuals (~11–12 mm) rather than optical motion capture. All reported Seasoned Task scores (ST1–ST3) supply ground-truth place histories to isolate history use from upstream mapping errors, and the ScanNet++ versus Replica transfer test covers two scenes per dataset."
dek: "Evaluating 10 open-vocabulary semantic SLAM pipelines and history-aware memory systems across 180 real-world RGB-D sessions in Seasoned Place exposes two structural bottlenecks. Even the top reference system, Preseasoned-SLAM, recovers 6DoF cross-session object motion within 10 cm and 10° on only 43.5% of office objects and 33.6% of conference-room objects—and when daily schedules shift out of distribution, relying on session timestamps actively degrades LLM prediction accuracy from 47.7% down to 39.5%, whereas supplying intervening activity events lifts accuracy by 40.4 percentage points to 79.9%."
key_takeaways:
  - "Preseasoned-SLAM leads 11 of 12 single-session semantic SLAM (CT1) settings across 10 open-vocabulary methods (mapping instance F1@0.25 of 0.695 office / 0.660 conference room; zero tracking failures), while ConceptGraphs and OVO drop sharply from rendered Replica scenes (0.780 / 0.675) to real ScanNet++ RGB-D (0.414 / 0.224)."
  - "Cross-session change detection (CT2) remains far from solved: Preseasoned-SLAM tops matching F1 (0.668 office / 0.533 conference room) and overall change accuracy (51.0% / 54.0%), ahead of HiPer (0.539 / 0.397) and Glasses (0.367 / 0.152), yet 6DoF motion accuracy at 10 cm / 10° caps at 43.5% and 33.6%."
  - "Decoupling timestamps from activity events reveals a sharp out-of-distribution cliff: on ST2 OOD pairs with reassigned timestamps, adding time drops a GPT-6.1 Sol baseline from 47.7% to 39.5% receptacle accuracy on changed objects, whereas adding activity events raises it to 79.9% (+40.4 pp)."
  - "Existing history-based mapping pipelines (PredictiveGraphs 25.0%, HiPer 35.6%, LT-Mem 33.7% on ST1 ID overall change accuracy) trail a simple time-conditioned statistical baseline (62.3%) even when given ground-truth histories and Preseasoned-SLAM's current maps."
  - "Reproducing the benchmark requires 443 GB for the SPARSE-only dataset (854 GB full) and an NVIDIA GPU with NVIDIA Warp; Preseasoned-SLAM requires Linux, CUDA (12–18 GB VRAM for semantic SLAM), gated Meta DINOv3 weights, and carries Ultralytics AGPL-3.0 licensing obligations if bundled."
article_toc:
  - id: "slam-semantic-map-benchmarks-10-methods-on-seasoned-place-ct1"
    label: "CT1 Semantic SLAM Results"
  - id: "metric-semantic-slam-cross-session-change-detection-ct2"
    label: "CT2 Cross-Session Change"
  - id: "semantic-slam-with-history-timestamps-vs-activity-events-st1-to-st3"
    label: "ST1–ST3: Time vs. Events"
  - id: "seasoned-place-semantic-slam-paper-180-session-dataset-and-task-protocol"
    label: "Dataset & 5-Task Protocol"
  - id: "preseasoned-slam-architecture-rgb-d-semantic-visual-slam-and-cross-session-matcher"
    label: "Preseasoned-SLAM Architecture"
  - id: "how-to-run-seasoned-place-and-preseasoned-slam-dataset-size-vram-and-license-limits"
    label: "Setup, VRAM & Licenses"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/scene-graph-generation/"
    title: "Scene Graph Generation in the Foundation Model Era: Architecture, State Sufficiency & Limits"
    description: "Where structured 3D scene graphs help robotic planning and where visual-semantic representations hit state-sufficiency ceilings."
  - url: "/tutorials/streaming-3d-reconstruction-uspace/"
    title: "Streaming 3D Reconstruction With Uspace: StreamLink, Benchmarks & Limits"
    description: "Online 3D spatial reconstruction from streaming camera inputs and latency-accuracy trade-offs."
  - url: "/tutorials/navigation-vla-gear-nav/"
    title: "Navigation VLA Without Robot Demos: How GEAR-Nav Trains From Video"
    description: "Vision-language-action navigation policies and how spatial representations transfer across indoor environments."
---

Across 180 real-world RGB-D sessions in the **Seasoned Place** **semantic SLAM** benchmark, even the highest-scoring open-vocabulary matcher recovers cross-session 6DoF object motion within 10 cm and 10° on fewer than half of tracked items (43.5% in a lab office, 33.6% in a shared conference room)—and when daily schedules shift out of distribution, feeding session timestamps to an LLM drops unseen-object receptacle accuracy from 47.7% down to 39.5%, while adding intervening activity events lifts it to 79.9% ([Cheon et al., Dec 24, 2026](https://arxiv.org/abs/2612.41439)). Built by researchers at Seoul National University and KAIST, Seasoned Place tracks 362 persistent object instances across two rooms with RGB-D, LiDAR, and IMU sensors alongside an open-source reference pipeline, **Preseasoned-SLAM**.

For robotics teams choosing between static 3D scene mapping, periodic persistence filters, and event-conditioned spatial memory across [our embodied AI and robotics research coverage](/), the five-task benchmark exposes two bottlenecks hidden by single-visit datasets. First, open-vocabulary pipelines that score well on synthetic renders (ConceptGraphs at 0.780 F1@.25 on Replica) drop sharply on real hand-held RGB-D streams (0.414 on ScanNet++, 0.572 on Seasoned Place office). Second, time-based routines look strong when daily schedules hold (89.0% ST2 accuracy for GPT-6.1 Sol; 92.6% ST3 F1 for a time-slot majority heuristic) and collapse as soon as activities happen off-schedule—a failure mode with direct implications for [navigation VLA policies operating in changing indoor spaces](/tutorials/navigation-vla-gear-nav/).

## SLAM semantic map benchmarks: 10 methods on Seasoned Place CT1

On Seasoned Place Task CT1 (single-session semantic SLAM and mapping across 50 office sessions and 25 conference-room sessions), **Preseasoned-SLAM** achieves the highest class-agnostic instance F1 in 11 of 12 room-and-mode combinations—reaching 0.695 (office) and 0.660 (conference room) at IoU 0.25 with ground-truth trajectories, and 0.630 / 0.594 online while keeping tracking failures at zero. Only Boxer edges Preseasoned-SLAM in one cell: online conference-room F1 at IoU 0.50 (0.396 vs. 0.370).

CT1 scores every method on the same SPARSE 30 Hz RGB-D streams under three execution regimes: **Online SLAM** (real-time replay on 8 CPU cores of an AMD Ryzen Threadripper 3960X and one NVIDIA RTX A5000 GPU, dropping frames that arrive while the pipeline is busy), **Offline SLAM** (no time limit, processing frames in order), and **Mapping** (offline with ground-truth camera trajectories). Every baseline in the SLAM settings uses ORB-SLAM3 trajectories computed alongside it online or on all frames offline, whereas Preseasoned-SLAM jointly optimizes its camera trajectory and object map.

| Method | Online Office @.25 / @.50 | Online Conf. @.25 / @.50 | Offline Office @.25 / @.50 | Offline Conf. @.25 / @.50 | Mapping Office @.25 / @.50 | Mapping Conf. @.25 / @.50 |
|---|---:|---:|---:|---:|---:|---:|
| **Preseasoned-SLAM (Ours)** | **0.630** / **0.400** | **0.594** / 0.370 | **0.638** / **0.406** | **0.613** / **0.400** | **0.695** / **0.514** | **0.660** / **0.531** |
| **Boxer** | 0.544 / 0.347 | 0.589 / **0.396** | 0.470 / 0.285 | 0.507 / 0.358 | 0.510 / 0.374 | 0.541 / 0.438 |
| **Glasses** | 0.414 / 0.221 | 0.295 / 0.105 | 0.574 / 0.329 | 0.464 / 0.210 | 0.643 / 0.474 | 0.582 / 0.454 |
| **ConceptGraphs** | 0.374 / 0.173 | 0.316 / 0.101 | 0.572 / 0.344 | 0.500 / 0.234 | 0.590 / 0.389 | 0.522 / 0.299 |
| **EmbodiedSAM** | 0.455 / 0.205 | 0.415 / 0.173 | 0.484 / 0.232 | 0.435 / 0.187 | 0.534 / 0.320 | 0.531 / 0.330 |
| **OVO** | 0.395 / 0.209 | 0.386 / 0.174 | 0.426 / 0.254 | 0.363 / 0.213 | 0.444 / 0.290 | 0.393 / 0.285 |
| **OVI-MAP** | 0.046 / 0.010 | 0.037 / 0.001 | 0.438 / 0.176 | 0.307 / 0.111 | 0.516 / 0.265 | 0.438 / 0.255 |
| **Khronos** | 0.001 / 0.001 | 0.000 / 0.000 | 0.240 / 0.066 | 0.224 / 0.037 | 0.316 / 0.122 | 0.252 / 0.054 |
| **REACT** | 0.022 / 0.008 | 0.000 / 0.000 | 0.107 / 0.026 | 0.242 / 0.030 | 0.114 / 0.041 | 0.345 / 0.118 |
| **HOV-SG** | — | — | 0.265 / 0.152 | 0.144 / 0.078 | 0.279 / 0.178 | 0.149 / 0.105 |

*Source: Cheon et al., arXiv:2612.41439v1, Tables 2 and 19 (75 CT1 sessions). HOV-SG requires all frames before building its feature map and is not run online. EmbodiedSAM uses its public streaming script, which resets backbone memory per frame (resetting once per session changes F1 by at most 0.013 at @.25 and 0.043 at @.50).*

Three engineering trade-offs surface immediately in the CT1 breakdown:

- **Real-time replay exposes latency bottlenecks that offline tables mask:** Under 30 Hz online replay, OVI-MAP processes only 2.5% of selected frames, while Khronos and REACT fall behind so severely that their online maps are nearly empty (0.000–0.022 F1@.25). ConceptGraphs and Glasses process 10% and 22% of frames online and lose 0.16–0.20 in F1@.25 compared with offline execution.
- **Over-segmentation penalizes precision heavily in cluttered rooms:** HOV-SG achieves the highest recall of all tested methods at IoU 0.25 (0.71–0.80) but outputs 800–1,100 instances per session against 50–130 ground-truth objects, collapsing precision to 0.08–0.17. REACT's public COCO label space covers only chairs, couches, and dining tables, leaving most office items unmapped.
- **Trajectory accuracy and mapping accuracy decouple:** Preseasoned-SLAM records 0/50 office failures and 0/25 conference-room failures (against ORB-SLAM3 RGB-D's 1/50 and 4/25 online failures), and beats ORB-SLAM3 in conference-room translational APE (5.97 vs. 8.58 cm online; 5.00 vs. 9.16 cm offline). Yet in the office, ORB-SLAM3 posts slightly lower translational APE (3.69 vs. 3.77 cm online) and roughly half the rotation error (0.57° vs. 1.01°). Across other sensor modalities tested online in Appendix Table 19, LiDAR+IMU **Voxel-SLAM** reaches 1.56 cm (office) and 1.00 cm (conference room) APE—near the ~11–12 mm consistency floor of the reference map itself—while RGB-D **DROID-SLAM** leads RGB-D office tracking at 2.31 cm APE before jumping to 8.93 cm in the conference room.

### Why rendered Replica scores fail to predict real RGB-D semantic SLAM

Appendix Table 20 tests six CT1 methods on two rendered **Replica** scenes (`room0`, `office4`) and two real iPhone RGB-D **ScanNet++** scenes (`791a5c253d`, `95d525fbfd`) using the exact same evaluation protocol. The ranking flips between synthetic and real captures:

- **ConceptGraphs** drops from **0.780** offline SLAM F1@.25 on Replica down to **0.414** on ScanNet++ (and 0.572 / 0.500 on Seasoned Place).
- **OVO** falls from **0.675** on Replica to **0.224** on ScanNet++.
- **Preseasoned-SLAM** and **Glasses** degrade far less: Preseasoned-SLAM moves from **0.771** (Replica) to **0.654** (ScanNet++), and Glasses stays virtually flat (**0.654** vs. **0.655**).

Rendered Replica sequences provide noise-free depth, exact poses, and zero motion blur, masking border depth bleeding that causes ConceptGraphs and OVO to fuse adjacent chairs, tables, and floor segments into single objects on real hand-held sensors—a gap closely related to the online geometric stability issues examined in [our analysis of streaming 3D reconstruction with Uspace](/tutorials/streaming-3d-reconstruction-uspace/). Because each transfer dataset contributes only two scenes, the authors treat this result as a transfer check rather than a full leaderboard, but it explains why pipelines tuned on rendered data struggle on real indoor robots.

## Metric semantic SLAM cross-session change detection (CT2)

In **metric semantic SLAM** Task CT2—matching objects and estimating 6DoF pose changes across 50 office session pairs and 25 conference-room pairs—Preseasoned-SLAM's cross-session matcher achieves the highest matching F1 (**0.668** office, **0.533** conference room) and overall change classification accuracy (**51.0%** office, **54.0%** conference room), while every evaluated baseline stays below 44% on strict 6DoF motion accuracy within 10 cm and 10°.

All CT2 maps are built in the offline SLAM setting (using estimated trajectories, so each session carries independent drift). Living Scenes, HiPer, LT-Mem, and Preseasoned-SLAM's matcher all consume the exact same Preseasoned-SLAM session maps, isolating cross-session association and motion estimation from single-session perception.

| Method (Input Map) | Office Match P / R / F1 | Office Change Acc: Add / Rem / Move / All (%) | Office Motion @10 / @20 (%) | Conf. Match P / R / F1 | Conf. Change Acc: Add / Rem / Move / All (%) | Conf. Motion @10 / @20 (%) |
|---|---:|---:|---:|---:|---:|---:|
| **Preseasoned-SLAM (ours)** | **0.887** / **0.536** / **0.668** | **60.4** / 57.1 / **48.6** / **51.0** | **43.5** / **47.5** | **0.750** / **0.414** / **0.533** | 75.9 / 83.4 / **39.2** / **54.0** | **33.6** / **38.4** |
| **HiPer (ours)** | 0.627 / 0.473 / 0.539 | 21.7 / 17.9 / 33.8 / 30.4 | 29.1 / 38.1 | 0.473 / 0.342 / 0.397 | 39.0 / 57.0 / 31.9 / 38.4 | 13.9 / 20.7 |
| **Glasses (own)** | 0.473 / 0.300 / 0.367 | 20.8 / 12.5 / 18.9 / 18.3 | 19.9 / 24.2 | 0.215 / 0.118 / 0.152 | 31.2 / 21.1 / 15.5 / 18.9 | 3.5 / 6.2 |
| **Khronos (own)** | 0.660 / 0.194 / 0.300 | 10.4 / 15.0 / 0.0 / 3.1 | 18.0 / 18.7 | 0.558 / 0.053 / 0.097 | 12.8 / 16.6 / 0.0 / 5.5 | 4.6 / 4.8 |
| **LT-Mem (ours)** | 0.728 / 0.090 / 0.161 | 60.0 / **57.1** / 5.8 / 18.4 | 5.8 / 7.7 | 0.382 / 0.018 / 0.034 | **84.4** / **90.6** / 1.6 / 32.9 | 0.8 / 1.3 |
| **Living Scenes (ours)** | 0.120 / 0.114 / 0.117 | 12.5 / 6.1 / 11.6 / 11.0 | 3.2 / 5.0 | 0.175 / 0.150 / 0.161 | 27.0 / 37.2 / 22.3 / 26.1 | 2.4 / 5.1 |
| **REACT (own)** | 0.744 / 0.039 / 0.074 | 0.0 / 0.0 / 7.9 / 6.0 | 1.1 / 2.1 | 0.452 / 0.063 / 0.111 | 0.0 / 1.3 / 10.7 / 7.1 | 0.3 / 1.1 |
| **SceneDiff (RGB-D pair)** | 0.170 / 0.001 / 0.003 | 3.8 / 2.1 / 0.4 / 1.0 | N/A | 0.186 / 0.007 / 0.013 | 5.0 / 14.8 / 1.2 / 4.8 | N/A |

*Source: Cheon et al., arXiv:2612.41439v1, Tables 3 and 21 (75 CT2 pairs). Motion @10 / @20 denotes fraction of objects present in both sessions correctly matched with pose-change error within 10 cm & 10° or 20 cm & 20°. HiPer and LT-Mem output translations only (no rotation); SceneDiff outputs changed objects only without pose deltas.*

Two subtle failure modes in Table 21 matter directly when auditing change-detection benchmarks:

1. **High Add/Remove accuracy can hide collapsed relocation tracking:** LT-Mem scores the highest conference-room Add (84.4%) and Remove (90.6%) accuracy—beating Preseasoned-SLAM's 75.9% and 83.4%—yet its matching recall is only 0.018 and its Move accuracy is 1.6%. Because CT2 labels any unmatched instance as removed in session *i* or added in session *j*, an overly conservative re-identification module (LT-Mem's Qwen2.5-3B matcher) simply breaks moved objects into false remove-plus-add pairs. Reading Add/Remove metrics without Move and motion accuracy severely misstates system quality.
2. **Rigid-motion estimation after relocation is the primary bottleneck:** Even with high precision (0.887 office) and full DINOv3 ViT-L patch correspondence plus appearance-aware ICP, Preseasoned-SLAM classifies fewer than half of moved objects accurately (48.6% office, 39.2% conference room) and hits 10 cm / 10° pose accuracy on 43.5% and 33.6% of objects. Partial views across sessions, independent trajectory drift of a few centimeters, and visually identical object groups (28 groups of 88 instances in the office; 8 groups of 45 instances in the conference room, including 13 identical chairs) make exact cross-visit geometry harder than semantic labeling.

## Semantic SLAM with history: timestamps vs activity events (ST1 to ST3)

Across Seasoned Place's three history-conditioned tasks (ST1–ST3, evaluated on 18 in-distribution pairs with original timestamps and 24 out-of-distribution pairs whose timestamps are reassigned from different-event pairs), **session timestamps drive strong prediction on familiar routines, but break down as soon as schedules slip—where activity events raise LLM receptacle accuracy on changed objects from 39.5% to 79.9% (+40.4 percentage points)**. All ST experiments supply ground-truth place histories up to session *p* to isolate history reasoning from upstream CT1/CT2 mapping noise.

<img src="/images/semantic-slam-benchmark-seasoned-place/seasoned-place-event-changes.png" alt="Bar charts of changed object counts per session across office days and conference room weeks alongside event-to-object change heatmaps showing recurring patterns for laptops, monitors, drones, cushions, and furniture" width="1600" height="443" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Per-session changed object counts across history and test phases (left) and event-conditioned change frequency for the most frequently changing objects in the office and conference room (right). Source: Cheon et al., arXiv:2612.41439v1 (Figure 3).*

### ST2: Unobserved object prediction (LLM vs. STOT vs. PredictiveGraphs)

In ST2, a model receives the history up to session *p*, a partial semantic map covering one region of the room (in the office, always excluding the region of the latest event), and predicts the supporting receptacle—or absence—of every unobserved object (218 changed objects in ID, 329 in OOD). The paper tests **GPT-6.1 Sol** (low reasoning effort, structured outputs, one call per pair), **STOT** (a scene-graph neural network trained per pair, averaged over three seeds), and **PredictiveGraphs** (Perpetua persistence/emergence filters, time-only).

| Method | ID Receptacle Acc: Move / Rem / Add / All (%) | ID Change F1 (%) | OOD Receptacle Acc: Move / Rem / Add / All (%) | OOD Change F1 (%) |
|---|---:|---:|---:|---:|
| **PredictiveGraphs** (time only) | 32.7 / 65.0 / 49.5 / 52.4 | 70.1 | 15.4 / 45.9 / 19.0 / 30.5 | 48.9 |
| **STOT** (history only) | 33.9 / 78.9 / 30.6 / 53.8 | 74.9 | 23.8 / 76.2 / 16.0 / 45.5 | 61.8 |
| **STOT + time** | 55.8 / 92.7 / 50.5 / 71.4 | 84.5 | 25.4 / 66.4 / 27.9 / 45.0 | 66.5 |
| **STOT + time + events** | 53.3 / 90.8 / 62.4 / 73.2 | 88.0 | 44.6 / 80.4 / 33.7 / 57.8 | 73.3 |
| **LLM (GPT-6.1 Sol)** | 58.2 / **96.0** / 71.0 / 79.4 | 90.5 | 32.5 / 66.9 / 30.6 / 47.7 | 66.3 |
| **LLM + time** | **76.4** / **96.0** / 88.7 / **89.0** | 93.3 | 27.5 / 51.0 / 31.6 / 39.5 | 58.1 |
| **LLM + time + events** | 74.5 / **96.0** / **90.3** / **89.0** | **95.0** | **71.2** / **88.1** / **74.5** / **79.9** | **88.9** |

*Source: Cheon et al., arXiv:2612.41439v1, Tables 5 and 23 (both rooms pooled; 218 changed objects in 18 ID pairs, 329 in 24 OOD pairs). STOT and PredictiveGraphs are 3-seed means; GPT-6.1 Sol uses low reasoning effort with structured outputs.*

On ID pairs, adding timestamps lifts the LLM from 79.4% to 89.0% and STOT from 53.8% to 71.4%; supplying events adds zero overall receptacle accuracy for the LLM (still 89.0%) because fixed hourly and weekly schedules make timestamps a near-complete proxy for user activity. Once timestamps are reassigned in OOD (shifting the time slot in 23 of 24 pairs), the proxy turns harmful: **LLM + time drops 8.2 percentage points below history-only LLM** (39.5% vs. 47.7%), and PredictiveGraphs falls from 52.4% to 30.5%. Supplying event labels restores LLM accuracy to **79.9%** (88.9% change F1) and raises STOT from 45.0% to **57.8%**. Even with ground-truth events, moved-object prediction still misses 28.8% of cases for the LLM and 55.4% for STOT when objects are placed on novel receptacles during test-phase rearrangements.

### ST1 & ST3: History-based mapping gaps and event retrodiction

The same ID-to-OOD reversal appears across both **seasoned SLAM/mapping (ST1)** and **event retrodiction (ST3)**:

- **Existing history-aware mapping systems underperform simple statistics in ST1 (Tables 4 and 22):** On identical Preseasoned-SLAM current maps (mapping setting, ground-truth trajectories), a straightforward frequency-conditioned statistical baseline (`Base + time`) reaches **62.3%** ID overall change accuracy (up from 33.5% for `Base`), and `Base + time + events` maintains **59.5%** on OOD pairs (up from 46.8% for `+time`, with Move accuracy rising from 37.0% to 51.4%). By contrast, established history-aware pipelines trail far behind on ID—**PredictiveGraphs 25.0%**, **HiPer 35.6%**, **LT-Mem 33.7%**—and fall further on OOD (**19.7%**, **29.4%**, **28.4%**). When PredictiveGraphs and LT-Mem build their own current maps using SAM 3 instead of Preseasoned-SLAM, ID instance F1@.25 drops from 0.659 / 0.671 down to 0.438 / 0.430, confirming that both current-frame perception and temporal priors limit end-to-end systems.
- **Time-slot heuristics collapse to 0% exact match in ST3 (Table 6):** Inferring which events occurred between visits *p* and *c* from observed scene changes is trivially dominated on routine schedules by a **Time-slot majority** baseline (**92.6% F1**, **88.9% exact match**, beating LLM+time+events's 88.9% F1). On OOD pairs, Time-slot majority plunges to **26.4% F1** and **0.0% exact match**, whereas historical event labels lift **GPT-6.1 Sol** from 65.5% (`+time`) to **87.4% F1** (**95.8% Top-1**, **62.5% exact match**). Still, missing the exact multi-event set on 37.5% of OOD pairs leaves room for causal reasoning improvements—mirroring the state-representation ceilings documented in [our review of scene graph generation in the foundation model era](/tutorials/scene-graph-generation/).

## Seasoned Place semantic SLAM paper: 180-session dataset and task protocol

The **Seasoned Place semantic SLAM paper** addresses a data gap acknowledged across prior works (HiPer, LT-Mem, EGG, STOT): existing indoor benchmarks either capture static scans (ScanNet, ScanNet++), record at most 2–12 unordered rescans (3RScan), track roughly 20 objects over short windows (PredictiveGraphs, EGG), or rely entirely on simulation (DynamicTHOR, HOMER+). Seasoned Place pairs real multimodal sensors with multi-week chronological histories, persistent 3D object meshes, and explicit event causes for every recorded change.

<img src="/images/semantic-slam-benchmark-seasoned-place/seasoned-place-dataset-overview.png" alt="Seasoned Place benchmark overview showing 119 office sessions and 61 conference room sessions with 3D semantic snapshots, cross-session object tracking arcs, separately scanned instance meshes, and articulated objects" width="1600" height="691" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Seasoned Place dataset structure: chronological sessions across the office (119 sessions, 251 instances) and shared conference room (61 sessions, 111 instances), cross-session object tracking arcs, separately scanned meshes, and articulated objects. Source: Cheon et al., arXiv:2612.41439v1 (Figure 2).*

### Two rooms, multimodal rig, and ground-truth accuracy

A hand-carried rig mounted on an ASUS NUC 13 Pro pairs an **Intel RealSense D455** global-shutter RGB-D camera (1280×720, cropped after undistortion to pixel-aligned 1270×715 at 30 Hz, with 400/200 Hz IMU) and an **Ouster OS1-64** 64-beam LiDAR (64×1024 at 10 Hz, 100 Hz IMU, PTP-synchronized over Gigabit Ethernet). Across 359 released SEMI and SPARSE captures (DENSE captures are withheld exclusively for ground-truth fitting), the dataset totals **605K RGB-D frames** (456K office, 149K conference room), **201K LiDAR scans**, and **5.6 hours** of recordings, with median cross-sensor synchronization error of 0.18 ms (office) and 0.36 ms (conference room).

| Dimension | Lab Office | Shared Conference Room | Total / Notes |
|---|---:|---:|---|
| Floor area / ceiling | 55 m² / 2.79 m | 68 m² / 2.69 m | L-shaped lab office; rectangular shared room |
| Sessions (history / test) | 119 (101 / 18) | 61 (52 / 9) | 180 chronological sessions (6 weeks / 11 weeks) |
| Event types | 10 | 5 (+ Other use) | Scripted re-enactments; 1,027 conf. changes by other users |
| Tracked instances (labels) | 251 (100) | 111 (40) | 362 total (conf. includes 36 fixed fixtures; 126 articulated/shape-changing) |
| Receptacles | 38 | 12 | Supporting surfaces and containers in scene graphs |
| Total object changes (per session) | 2,969 (25.2) | 2,508 (41.8) | 5,477 total (includes 300 state changes; conf. folding also counted in moves/shifts) |
| Hugging Face dataset size | 627 GB | 227 GB | 854 GB full; **443 GB** excluding unused SEMI captures |

*Source: Cheon et al., arXiv:2612.41439v1, Tables 7–8, and official repository `JeonghwaHeo/seasoned-place` README.*

Because no optical motion-capture system was installed in the rooms, the authors verify ground truth against withheld sensor measurements (Table 10): held-out LiDAR points sit at a median RMS distance of **11.4–12.1 mm** from the reference map (against 10.8 mm for a static calibration board), per-object meshes reconstructed via SAM 3 + RGB-D fusion + ShapeR show **2.6–2.7 mm** point-to-mesh error (within D455 depth noise of 1.1–3.4 mm) and **0.91 / 0.87** silhouette IoU on unused views, and changed-object poses yield **11.8 / 12.2 mm** median held-out depth residuals (vs. 9.8 / 10.8 mm for static background). Two caveats apply when designing evaluations on these meshes: ShapeR-completed back surfaces are generated rather than directly observed, and 70 unscanned office objects use session reconstructions, cuboids, or templates.

### How the five benchmark tasks separate building vs. using history

<img src="/images/semantic-slam-benchmark-seasoned-place/seasoned-place-five-tasks.png" alt="Diagram of Seasoned Place benchmark tasks comparing Conventional Tasks CT1 and CT2 on single sessions or pairs against Seasoned Tasks ST1, ST2, and ST3 conditioned on multi-session place history and event labels" width="1600" height="549" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Task split in Seasoned Place: (a) Conventional Tasks build single-session maps (CT1) and cross-session correspondences/deltas (CT2); (b) Seasoned Tasks condition current mapping (ST1), partial-map completion (ST2), and event retrodiction (ST3) on accumulated place history. Source: Cheon et al., arXiv:2612.41439v1 (Figure 4).*

The protocol intentionally enforces a clean separation between perception and reasoning—a design principle shared with multi-stage robotic evaluation suites discussed in [our benchmark breakdown of RUA-R1 robot-use agents](/tutorials/robot-use-agent-rua-r1/) and [world action model vs. VLA evaluations](/tutorials/world-action-model-vs-vla/):

- **CT1 & CT2** (75 sessions / 75 pairs) operate without history, testing whether a robot can reliably construct semantic maps and link object identities across consecutive visits, same-event revisits, different-event revisits, large rearrangements, and multi-week gaps. Visually identical objects (such as the 13 conference-room chairs) are grouped as interchangeable; scoring them strictly would penalize matching F1 by up to 0.14 by chance.
- **ST1, ST2, & ST3** (42 pairs: 18 ID, 24 OOD) exclude training segments (office Days 1–9; conference room Weeks 1–7) from scoring and evaluate how well systems exploit accumulated history when timestamps match routines versus when timestamps are swapped across events.

## Preseasoned-SLAM architecture: RGB-D semantic visual SLAM and cross-session matcher

**Preseasoned-SLAM** is a two-stage **semantic visual SLAM** reference system that decouples online single-session mapping (CT1) from higher-resolution post-session comparison (CT2), using object instances as first-class landmarks inside a keyframe bundle-adjustment graph rather than bolting 2D segmentation onto a frozen external tracker.

<img src="/images/semantic-slam-benchmark-seasoned-place/preseasoned-slam-architecture.png" alt="Architecture diagram of Preseasoned-SLAM showing the four-module Semantic SLAM pipeline for CT1 on top and the three-stage Cross-Session Matcher for CT2 on the bottom" width="1600" height="883" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Preseasoned-SLAM reference architecture: online/offline Semantic SLAM (CT1) with per-frame perception, tracking, local mapping, and loop closure (top), followed by the three-stage Cross-Session Matcher (CT2) outputting In place, Moved (6DoF), Added, or Removed states (bottom). Source: Cheon et al., Preseasoned-SLAM repository & arXiv:2612.41439v1 (Figure 5).*

### Stage 1: Online and offline Semantic SLAM (CT1)

Each map instance maintains an SE(3) pose, a 2.5 cm voxel grid filtered to drop border background bleeding, summed class confidences, multi-channel appearance cluster averages, and 3D keypoint landmarks. Four modules run across every session:

1. **Per-frame perception:** **YOLOE-26x-seg** segments instances against a 2,042-name default vocabulary (prompting structural classes like walls and floors only to claim and discard their pixels). **DeDoDe** (detector L, descriptor B) extracts keypoints for tracking, while **DINOv3 ViT-S+/16** and **SigLIP 2** (base NaFlex) generate five descriptor channels per detection—object masks (`D-mask`, `S-mask`), full box (`S-box`), and surrounding context (`D-bg`, `S-bg`).
2. **Tracking and pose refinement:** A constant-velocity prior matches DeDoDe keypoints via PnP and pose-only GTSAM optimization, backed by three recovery fallbacks (windowless PnP, point-to-plane depth ICP, and 2D essential-matrix rotation). Across 56,825 frames over all 180 sessions at 6 Hz, only 75 frames triggered weak tracking and 9 failed. Detections match local-map instances via 3D generalized IoU gating, 5-channel appearance cosine, and visible point overlap; matched instance landmarks then refine camera pose against the persistent map.
3. **Local mapping and loop closure:** Keyframes run two-round Levenberg–Marquardt bundle adjustment (with inflated depth variance to suppress distance-dependent RGB-D bias plus relative-pose terms), move each instance rigidly with its updated landmarks, merge duplicate instances, and correct accumulated drift via pose-graph optimization on revisits. Offline mode processes every 5th frame (6 Hz) synchronously; online mode runs local mapping and loop closure in a forked background process and always grabs the latest frame.

### Stage 2: Cross-Session Matcher (CT2)

Because the matcher runs after both sessions are mapped, it returns to stored frames to compute richer features than real-time SLAM can hold: **DINOv3 ViT-L/16** crop descriptors for identity, high-resolution 3D patch features for part-level motion, and dense **5 mm** all-view surface clouds. Three stages produce the correspondences and scene delta:

1. **Map alignment:** Point-to-plane ICP with a shrinking Tukey loss registers both merged instance clouds so moved objects drop to zero weight automatically, leaving only a few centimeters of residual trajectory drift.
2. **Two-stage object association:** *Local matching* pairs spatially touching instances with an overlap bonus; *global matching* matches remaining instances across the whole room by appearance while projecting each candidate's dense cloud into the other session's depth frames (*presence verification*) to reject impossible relocations when the original spot is still visibly occupied.
3. **Scene delta estimation:** Each matched pair generates upright (planar + yaw) and free-6DoF motion hypotheses from patch RANSAC, appearance-aware ICP (jointly minimizing 3D distance and cosine feature distance), and geometric ICP. Crucially, Preseasoned-SLAM rejects motion unless the best moving hypothesis beats a refined no-motion baseline by a percentile overlap gain threshold (97th percentile on 21 held-out office tuning pairs), preventing partial views of static furniture from triggering false moves.

This separation—appearance for identity, depth free-space and overlap gain for motion—contrasts sharply with end-to-end policies discussed in [our analysis of physical agents and world action models](/tutorials/physical-agents-world-action-models/) and [robot world model failure modes](/tutorials/robot-world-model-simulated-failures/), where geometric drift and hallucinated object permanence silently compound over long horizons.

## How to run Seasoned Place and Preseasoned-SLAM: dataset size, VRAM, and license limits

Running Seasoned Place and Preseasoned-SLAM requires **443 GB** of storage for the SPARSE benchmark split (854 GB full; 3.6 GB for a two-session quickstart), **Linux with Python 3.11**, an NVIDIA GPU with **12–18 GB VRAM** (plus NVIDIA Warp for ground-truth prep), a manual Meta request for **DINOv3 ViT-S+/16**, and **AGPL-3.0** license review if bundling Ultralytics YOLOE-26. Engineering teams evaluating either repository (`JeonghwaHeo/seasoned-place` or `tentothepowerof3/preseasoned_slam`) should plan around five concrete constraints:

- **Storage footprint (3.6 GB quickstart vs. 443 GB benchmark vs. 854 GB full):** The Hugging Face dataset (`Y-Jang/seasoned-place`) totals **854 GB** (627 GB office + 227 GB conference room). Because all benchmark tasks use only SPARSE captures, excluding SEMI drops the download to **443 GB** (`hf download Y-Jang/seasoned-place --repo-type dataset --local-dir data/seasoned_place --exclude "*/SEMI/*"`). Teams testing Preseasoned-SLAM first can pull just two Day 03 sessions (Meal + Cleanup, **3.6 GB**) before committing half a terabyte.
- **OS and GPU hard requirements:** Benchmark ground-truth preparation (`python scripts/build.py`) requires Python 3.10+, **NVIDIA Warp**, and an NVIDIA GPU. Preseasoned-SLAM requires **Linux** (Ubuntu 22.04 tested; Windows fails due to `fork` multiprocessing and missing prebuilt GTSAM 4.3 wheels), **Python 3.11**, and **CUDA** (ruling out macOS).
- **VRAM budget:** On an RTX A5000 (24 GB), Semantic SLAM consumes **12–18 GB GPU VRAM** (scaling up on longer sessions), and the Cross-Session Matcher uses up to **5 GB**. Cards with 12 GB VRAM will sit right at the ceiling on full room tours.
- **Gated weights and AGPL-3.0 licensing:** Five Semantic SLAM checkpoints download via `download_weights.sh` (YOLOE-26x-seg, MobileCLIP2-B, DeDoDe L/B, SigLIP 2 NaFlex), while **DINOv3 ViT-S+/16** requires a manual access request on Meta's DINOv3 portal. While both Seasoned Place and Preseasoned-SLAM codebases are **MIT-licensed**, Preseasoned-SLAM depends on **Ultralytics / YOLOE-26 under AGPL-3.0**—as the authors note, shipping a combined container image triggers AGPL-3.0 obligations unless the detector is swapped out.
- **Code drift vs. paper tables & end-to-end history gap:** The official Preseasoned-SLAM project page notes that the released repository updates tracking recovery, uses corrected camera poses, and retains full DINOv3 features for matching, so reproduced numbers may differ slightly from Tables 2–3 in arXiv:2612.41439v1. More broadly, because every ST1–ST3 number in the paper starts from **ground-truth histories**, deploying a truly autonomous seasoned robot still requires closing the gap between noisy CT1/CT2 self-built histories (especially 33.6%–43.5% motion accuracy @10 cm/10°) and downstream event-conditioned reasoning—a gap robotics teams can now measure directly by running `scripts/validate.py` and `scripts/evaluate.py` against their own SLAM and memory stacks.

## References

1. Jonguk Cheon, Jeonghwa Heo, Seokjin Park, Yeonsoo Park, Gyeongrak Choe, H. Jin Kim, and Youngseok Jang (Seoul National University & KAIST), *Seasoned Place: Benchmarking Spatial Understanding for Seasoned Robots*, arXiv:2612.41439v1, December 24, 2026: [https://arxiv.org/abs/2612.41439](https://arxiv.org/abs/2612.41439)
2. Seasoned Place Official Project Page & Preseasoned-SLAM Guide, December 2026: [https://seasoned-place.github.io/](https://seasoned-place.github.io/)
3. Seasoned Place Benchmark & Evaluation Code (`JeonghwaHeo/seasoned-place`, MIT License): [https://github.com/JeonghwaHeo/seasoned-place](https://github.com/JeonghwaHeo/seasoned-place)
4. Preseasoned-SLAM Reference Implementation (`tentothepowerof3/preseasoned_slam`, MIT License): [https://github.com/tentothepowerof3/preseasoned_slam](https://github.com/tentothepowerof3/preseasoned_slam)
5. Seasoned Place Multimodal Dataset on Hugging Face (`Y-Jang/seasoned-place`): [https://huggingface.co/datasets/Y-Jang/seasoned-place](https://huggingface.co/datasets/Y-Jang/seasoned-place)

