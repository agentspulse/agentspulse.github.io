---
layout: article-sky
article_variant: research-review
lang: en
title: "Embodied Manipulation With Obs2Act: Co-Evolving Perception Tools vs Text Memory"
seo_title: "Embodied Manipulation With Obs2Act: Architecture & Benchmarks"
description: "Obs2Act pairs text memory with self-checking perception tools for embodied manipulation: 93.3% real-robot success, 44.3% fewer tokens, and key limits."
keywords: "embodied manipulation, embodied robot manipulation, embodied ai manipulation, Obs2Act, RPent, Harness VLA, Blackboard handoff, perception tool evolution"
tags: [robotics, embodied-ai, agent-architecture, benchmarks, tool-use]
categories: [frontier-research]
permalink: /tutorials/embodied-manipulation-obs2act/
thumbnail: "/images/embodied-manipulation-obs2act/cover.png"
og_image: "/images/embodied-manipulation-obs2act/cover.png"
date: 2026-12-30
last_modified_at: 2026-12-30
author_name: "AgentsPulse Editorial Team"
cover_alt: "Overview of Obs2Act co-evolving reusable Python perception tools and text task experience from structured execution feedback, alongside summary success-rate charts on real-robot tasks, RoboDojo, and breakfast scene shifts"
cover_width: 1601
cover_height: 734
zoomable_images: true
review_eyebrow: "Embodied agent architecture"
research_scope: "arXiv preprint 2612.40783v1 (December 24, 2026, Fudan University), Harness VLA / RPent baseline (arXiv:2607.08448), and independent paper review notes, inspected December 30, 2026"
scope_note: "Obs2Act v1 has no public code repository as of December 30, 2026. Real-robot conditions evaluate five trials per task (15 total), and the paper provides an offline Blackboard ablation on RoboDojo checkpoints rather than separate online ablations isolating tools, text memory, and Blackboard records."
dek: "Text memory tells a robot to open a drawer wider, yet still fails 0 of 5 USB insertions. Obs2Act splits strategy into text and 3D perception into self-checking Python tools, reaching 14 of 15 real-robot trials and cutting Blackboard handoff tokens by over 80%."
key_takeaways:
  - "On a physical Flexiv Rizon arm across three tasks (n=5 per task, 15 trials total), three rounds of Obs2Act co-evolution reach 93.3% success (14/15) versus 53.3% (8/15) for text-memory RPent (+40.0 percentage points), turning 0/5 USB insertions into 4/5 while cutting amortized tokens per successful trial by 44.3% (1.91M vs. 3.43M)."
  - "Obs2Act separates experience by function: high-level preconditions stay in natural-language Experience Memory, while recurring RGB-D, tactile, and force calculations compile into self-checking Python tools with interface (p, v) = f(x, q) authored and validated by GPT-6 Astra."
  - "Passing compact 5-field Blackboard records (goal, observations, decision, actions, verification) plus three live camera views matches raw 10-image history on RoboDojo failure attribution (7/7) and occluded uncovering order (3/3) while reducing receiver input tokens by 84.1% and 81.2%."
  - "Frozen stores keep 5/5 success under real-robot camera and object shifts (where RPent falls to 2/5 on camera shift), transfer zero-shot across unseen UniVTAC visuotactile tasks (-25.8% tokens), and lift a lighter Qwen3.8 Flash Next executor from 0/5 to 3/5 (+60.0 percentage points) on tube insertion."
  - "Deliberation-turn perception tools solve pre-contact 3D staging (RoboDojo Insert tubes and Align blocks reach 3/3) but regress on slip- and clutter-heavy tasks (Stack bowls drops from 2/3 to 1/3; Put bottles from 1/3 to 0/3), where high-frequency reactive servo control is still required."
article_toc:
  - id: "obs2act-architecture"
    label: "Co-Evolution & Blackboard"
  - id: "obs2act-vs-rpent-benchmarks"
    label: "Real-Robot Benchmarks"
  - id: "blackboard-ablation"
    label: "Blackboard Token Ablation"
  - id: "generalization-and-transfer"
    label: "Shifts & Lighter VLM Transfer"
  - id: "limitations-and-boundaries"
    label: "RoboDojo Limits & Caveats"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/llm-based-robot-manipulation/"
    title: "LLM-Based Robot Manipulation With Sparse Keyposes"
    description: "How SOLVE compresses vision-language robot control into 3D keyposes and where its cost and contact limits sit."
  - url: "/tutorials/world-action-model-vs-vla/"
    title: "World Action Model vs VLA: 114-Task Benchmark"
    description: "Controlled benchmark comparing video-backbone world action models and vision-language-action policies under perturbations."
  - url: "/tutorials/robot-use-agent-rua-r1/"
    title: "Robot Use Agent Benchmarks: RUA-R1"
    description: "Training generalist robot-use agents across seven simulators and comparing agentic control against monolithic VLAs."
---

An agent that stores written lessons from failed robot runs can remember to pull a drawer open wider on the next attempt, yet after three rounds of accumulating text memory on a physical Flexiv Rizon arm, the **Harness VLA / RPent** baseline still failed **0 of 5** precision USB insertions. Text reminders describe where to align a plug, whereas computing a 3D insertion axis from noisy RGB-D depth around a recessed socket—and confirming seating from force readings—requires executable geometry code. In **Obs2Act** ([arXiv:2612.40783](https://arxiv.org/abs/2612.40783), released December 24, 2026 by researchers at Fudan University's Institute of Trustworthy Embodied AI), splitting **embodied manipulation** experience into natural-language task strategies and self-checking Python perception tools lifts real-robot success across three tasks from **53.3% (8/15)** to **93.3% (14/15)** while cutting amortized tokens per successful trial by **44.3%**.

Most agentic approaches to physical control sit on a spectrum between end-to-end policies—covered in our [controlled world action model vs. VLA benchmark](/tutorials/world-action-model-vs-vla/) and [physical agents overview](/tutorials/physical-agents-world-action-models/)—and multimodal coding agents that invoke sensing and motion interfaces turn by turn. Obs2Act leaves model weights completely frozen, co-evolves its dual experience stores over three rounds using structured per-subtask Blackboard logs, and then freezes both stores for deployment across scene perturbations, unseen visuotactile tasks, and lighter executors, extending the embodied robotics track in our [frontier AI research index](/).

## Obs2Act embodied manipulation architecture: dual-store co-evolution and Blackboard {#obs2act-architecture}

Obs2Act structures **embodied manipulation** around two co-evolving stores updated across three training-free rounds (`K = 3`): an **Experience Memory** (`M`) holding natural-language strategies, preconditions, and verification rules, and a **Tool Library** (`T`) holding validated, self-checking Python perception functions. After round three, both stores are frozen (`T*`, `M*`) and reused without weight updates or further edits.

When an instruction arrives, the execution agent retrieves global and task-specific notes from `M` and decomposes the job into ordered subtasks (`g_1 ... g_N`). Inside each subtask, retrieved rules specify physical preconditions—such as centering the gripper above a bowl before opening—while evolved tools in `T` compute 3D poses, surface normals, or contact checks from live RGB-D, tactile, and force streams. Whenever no evolved tool matches the subtask, the agent falls back to raw sensing calls (2D segmentation, depth lookup, 3D back-projection) and drives the arm through pose increments, target moves, or a frozen VLA/WAM primitive for compliant contact.

<img src="/images/embodied-manipulation-obs2act/architecture-blackboard.png" alt="End-to-end Obs2Act architecture illustrated on the lemon-in-drawer task: task planning, subtask execution with Tool Library and Experience Memory, five-field structured Blackboard handoff, and retrospective failure tracing" width="1601" height="860" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Obs2Act execution loop on lemon-in-drawer: compact Blackboard records decouple downstream context from earlier camera histories and enable cross-subtask root-cause routing. Figure 2 from Weiyao Zhang et al. (arXiv:2612.40783v1).*

### Self-checking perception tools and port localization evolution

Every perception tool in `T` follows the uniform interface `(p, v) = f(x, q)`. Given live sensor observations `x` (aligned RGB-D frames plus runtime camera intrinsics and extrinsics) and a semantic query `q`, the function returns action-ready 3D quantities `p` in the robot frame alongside a structured validity report `v` containing confidence scores, inlier counts, or diagnostic failure codes. Certain tools bundle geometric estimation and approach motion into a single call, such as `move_near_target()`, replacing multi-turn segmentation-to-pose chains.

The USB port-localization tool `locate_port()` illustrates how execution feedback refines perception code across versions (where superscripts track tool revisions rather than evolution rounds):

1. **Version `f^(1)`** sampled depth points around the detected USB port face to fit a 3D plane and slot edges. Depth points falling inside the recessed socket created sharp discontinuities that tilted the fitted plane and caused misaligned insertions.
2. **Version `f^(2)`** added a coplanarity check that rejected sample sets failing a single-plane fit. Accuracy improved, yet rejecting the whole call forced the executor to spend extra interaction turns re-sampling images.
3. **Version `f^(3)`** filtered recessed-slot outliers internally and re-estimated the port pose from surviving inliers, requesting new sensor samples only when too few inliers remained.

A candidate function generated by the tool maker (**GPT-6 Astra**) replaces the active library entry only if it runs cleanly without runtime or interface errors and either fixes the targeted failure mode or reduces turns and token spend without lowering task success. If validation fails, the library retains the previous verified tool.

### Retrospective routing from 5-field Blackboard records

At the end of every subtask `i`, the agent writes one structured five-field record `r_i = (g_i, O_i, D_i, A_i, Y_i)` to a shared **Blackboard**: subtask goal (`g_i`), indexed key observations and measurements (`O_i`), state interpretation and decision (`D_i`), tool calls with arguments/outputs and robot commands (`A_i`), and physical verification outcome (`Y_i`). Subtask `i + 1` receives only the compact sequence `r_1 ... r_i` plus live camera views rather than the raw multi-turn image transcript of previous subtasks—a state-compression pattern closely related to the harness engineering principles we analyzed in [unhobbling agent harnesses](/tutorials/unhobbling-agent-harnesses/).

After the episode ends with binary outcome `z`, GPT-6 Astra inspects the full record chain `r_1 ... r_N` and routes findings along three update paths:

| Update path | Trigger condition in Blackboard records | Target store & action |
|---|---|---|
| Tool consolidation | Recurring raw sensing chains (segmentation → depth crop → frame transform → offset) appear in `A_i` and `D_i`, even when `z = 1` | Tool Library (`T`): compile the chain into one callable Python function |
| Tool repair & refinement | `O_i`, `A_i`, and `Y_i` show corrupted 3D geometry, missed edge cases, or repeated re-queries | Tool Library (`T`): patch outlier filtering, validation thresholds, or recovery logic, subject to validation |
| Experience update | Backward tracing from failure `r_j` reveals an upstream planning error or loose completion check in an earlier subtask `r_i` (e.g., insufficient drawer pull in subtask 1 causing a rim collision in subtask 3) | Experience Memory (`M`): append a text planning precondition or verification criterion |

<p><strong>Running multi-model tool-maker and executor loops.</strong> Agent pipelines that pair a frontier model for retrospective code synthesis with a faster vision-language executor across multi-turn rollouts often span multiple model providers during evaluation; a unified API gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=embodied-manipulation-obs2act"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> keeps multi-provider calls and billing under a single endpoint.</p>

## Obs2Act vs RPent real-robot manipulation benchmarks {#obs2act-vs-rpent-benchmarks}

Across 15 real-robot trials on a **Flexiv Rizon** arm equipped with a wrist-mounted **RealSense D435** RGB-D camera and built-in force sensing, Obs2Act achieves **93.3% overall success (14/15)** after three co-evolution rounds compared with **53.3% (8/15)** for text-memory **RPent** (+40.0 percentage points) and **40.0% (6/15)** for the initial `k = 0` configuration. Amortized tokens per successful trial drop **44.3%** against RPent, from **3.43M** to **1.91M** (down from 6.00M at `k = 0`).

All real-robot conditions use the same backbone (**GPT-6 Astra**, low effort) and matched interaction budgets (`n = 5` trials per task; 1,200 s cap on USB insertion; 2,000 s and 200-turn caps on Lemon in drawer and Breakfast preparation). The baseline **RPent**—the open-source Recursive Physical Agent released with **Harness VLA** ([arXiv:2607.08448](https://arxiv.org/abs/2607.08448))—accumulates task-specific and global text memory over three rounds while keeping its sensing and analytic control primitives fixed.

<img src="/images/embodied-manipulation-obs2act/real-robot-tasks.png" alt="Flexiv Rizon real-robot hardware setup and four-stage execution sequences for precision USB insertion, lemon in drawer, and breakfast preparation" width="851" height="322" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Physical Flexiv Rizon testbed and representative execution stages across precision USB insertion and two multi-stage household tasks. Figure 3 from Weiyao Zhang et al. (arXiv:2612.40783v1).*

| Real-robot task (`n = 5` each) | Metric | Initial (`k = 0`) | RPent (text memory) | Obs2Act (3 rounds) | Obs2Act vs. RPent |
|---|---|---:|---:|---:|---:|
| **USB insertion** (Precision) | Success | 0/5 (0%) | 0/5 (0%) | **4/5 (80%)** | +80.0 pp |
| | Mean tokens / trial | 3.27M | 1.89M | 2.64M | Complete run vs. early fail |
| | Completion time (s) | 1,200† | 944† | **494** | †0/5 failed/timed out |
| **Lemon in drawer** (Multi-stage) | Success | 4/5 (80%) | 5/5 (100%) | **5/5 (100%)** | 0.0 pp |
| | Mean tokens / trial | 2.03M | 1.87M | **1.44M** | **−22.8%** |
| | Completion time (s) | 1,507 | 1,406 | **1,247** | **−11.3%** |
| **Breakfast prep** (Multi-stage) | Success | 2/5 (40%) | 3/5 (60%) | **5/5 (100%)** | +40.0 pp |
| | Mean tokens / trial | 1.89M | 1.72M | **1.26M** | **−26.7%** |
| | Completion time (s) | 1,873 | 1,649 | **1,137** | **−31.0%** |
| **Overall (15 trials)** | **Aggregate success** | **40.0% (6/15)** | **53.3% (8/15)** | **93.3% (14/15)** | **+40.0 pp** |
| | **Mean tokens / trial** | 2.40M | 1.83M | **1.78M** | −2.7% |
| | **Amortized tokens / success** | 6.00M | 3.43M | **1.91M** | **−44.3%** |

*Real-robot RQ1 measurements from Figure 4 and Section 4.2 of arXiv:2612.40783v1 (Flexiv Rizon + RealSense D435, GPT-6 Astra low effort). Completion times cover successful runs; † denotes failed or timed-out USB baselines excluded from speedup ratios.*

<img src="/images/embodied-manipulation-obs2act/real-robot-benchmarks.png" alt="Four-panel real-robot benchmark chart comparing Initial, RPent, and Obs2Act across per-task success rates, mean online tokens per trial, amortized tokens per successful trial, and completion time" width="2040" height="557" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Real-robot comparison after three evolution rounds (n = 5 per task, 15 trials total). Figure 4 from Weiyao Zhang et al. (arXiv:2612.40783v1).*

Two distinct efficiency regimes emerge in the table:

- **Precision contact tasks need executable geometry.** Text memory lifted RPent on Lemon in drawer (4/5 → 5/5) and Breakfast preparation (2/5 → 3/5), where high-level ordering and clearance rules help. On USB insertion, RPent stayed at **0/5** because verbal hints cannot filter recessed-slot depth noise or verify socket contact force. Obs2Act's evolved `locate_port()` plus force verification unlocked **4/5** insertions in a mean **494 s**; its higher per-trial token count on USB (**2.64M** vs. RPent's **1.89M**) reflects running full multi-step alignment and verification to completion instead of aborting early.
- **Multi-stage tasks save tokens by collapsing sensing chains.** Even where text memory already reached 100% on Lemon in drawer, compiling repeated segmentation-to-3D-pose loops into single tool calls cut online tokens by **22.8%** (1.87M → 1.44M) and time by **11.3%** (1,406 s → 1,247 s). On Breakfast preparation, Obs2Act pushed success to **5/5** while cutting tokens by **26.7%** and wall-clock time by **31.0%**. That same tradeoff between multi-turn VLM probing cost and compact geometric abstractions also shows up in [sparse-keypose LLM robot manipulation systems such as SOLVE](/tutorials/llm-based-robot-manipulation/).

## Blackboard handoff token reduction and failure attribution ablation {#blackboard-ablation}

In offline **RoboDojo** checkpoint evaluations using independent GPT-6 Astra (high effort) question-answering sessions, passing **Blackboard records plus three live camera views** matches the full 10-image history at **100% accuracy** on both failure attribution (**7/7**) and occluded red–green–blue uncovering order (**3/3**), while cutting receiver handoff input tokens by **84.1%** and **81.2%**.

Long-horizon visual logs grow linearly with exploratory camera views and bury failure causes inside dozens of images. To measure whether compact `(g, O, D, A, Y)` handoffs lose critical temporal or occluded-state cues, the team ran two controlled offline panels on archived RoboDojo trajectories (covering *Align blocks*, *Insert tubes*, and *Cover blocks*), counting cached input tokens alongside uncached tokens:

| Offline RoboDojo panel | Handoff input condition | Exact / Mode+Target | Accuracy (%) | Receiver input tokens | Δ vs. Raw 10-img |
|---|---|---:|---:|---:|---:|
| **Failure anomaly & target attribution** (`n = 7` checkpoints) | Raw history + 10 images | 7/7 | 100.0 | 582,069 | 0.0% |
| | History text + current 3 views | 6/7 | 85.7 | 564,039 | −3.1% |
| | **Blackboard + current 3 views** | **7/7** | **100.0** | **92,453** | **−84.1%** |
| | Current 3 views only | 2/7 | 28.6 | 86,027 | −85.2% |
| **Occluded RGB uncovering order** (`n = 3` checkpoints) | Raw history + 10 images | 3/3 | 100.0 | 207,507 | 0.0% |
| | **Blackboard + current 3 views** | **3/3** | **100.0** | **38,989** | **−81.2%** |
| | Current 3 views only | 0/3 (3 abstain) | 0.0 | 36,414 | −82.5% |

*Offline Blackboard handoff ablation from Table 3 of arXiv:2612.40783v1 (GPT-6 Astra, high effort; cached tokens included in receiver input totals).*

Three specific contrasts stand out in the ablation:

- **Live camera views alone miss temporal failures and occlusion.** Seeing only the final three views identifies static block misalignment (*Align blocks*, **2/2**) yet misses temporally extended faults—incomplete retraction, post-release toppling, and in-transit slip (**0/5** across *Insert tubes* and *Cover blocks*)—and abstains on all three occluded uncovering sequences (**0/3**).
- **Dropping images while keeping raw transcripts barely saves tokens.** Passing the raw text transcript alongside three live views trims input tokens by only **3.1%** (564,039 vs. 582,069) and still misclassifies an in-transit cover drop as a failed grasp (**6/7**).
- **Structured records cost under 1k tokens per checkpoint.** Comparing Blackboard + 3 views against 3 views alone adds just **6,426 tokens across 7 checkpoints** (92,453 vs. 86,027) and **2,575 tokens across 3 checkpoints** (38,989 vs. 36,414)—preserving verification outcomes and pre-occlusion object bindings at less than 1,000 extra tokens per checkpoint.

## Embodied AI manipulation generalization: shifts, zero-shot tasks, and Qwen3.8 Flash Next {#generalization-and-transfer}

Once frozen after three nominal rounds, Obs2Act's perception tools and text memory generalize across three stress tests for **embodied AI manipulation**: they hold **100% (5/5)** under real-robot camera and object shifts, transfer zero-shot across unseen **UniVTAC** visuotactile tasks at **80.0% (8/10)** with **25.8% fewer tokens**, and raise a lighter **Qwen3.8 Flash Next** executor from **0/5 to 3/5 (+60.0 percentage points)** on contact-rich tube insertion.

### Real-robot viewpoint and object perturbations

On Breakfast preparation with frozen stores (`T*`, `M*`, `n = 5` per condition), shifting the camera viewpoint drops text-memory RPent from **3/5 (60%)** to **2/5 (40%)** and pushes its token consumption up from **1.72M** to **1.92M** as the agent issues extra exploratory camera queries to re-orient around nominal-viewpoint text rules. Obs2Act keeps **5/5 (100%)** across nominal, camera-shift, and object-shift conditions because its tools recompute 3D object poses directly from live RGB-D frames and runtime camera intrinsics/extrinsics rather than memorized pixel coordinates.

<img src="/images/embodied-manipulation-obs2act/perturbation-robustness.png" alt="Real-robot breakfast perturbation comparison showing frozen Obs2Act maintaining 100% success across original, camera-shift, and object-shift conditions while cutting online tokens by 25 to 42 percent versus RPent" width="1632" height="680" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Frozen robustness under breakfast scene shifts (n = 5 per condition). Obs2Act cuts online tokens by 41.7% under camera shift and 24.8% under object shift while maintaining 5/5 success. Figure 5 from Weiyao Zhang et al. (arXiv:2612.40783v1).*

| Breakfast condition (`n = 5`) | RPent success | Obs2Act success | RPent tokens | Obs2Act tokens (Δ) | RPent time (s) | Obs2Act time (Δ) |
|---|---:|---:|---:|---:|---:|---:|
| Nominal (original) | 3/5 (60%) | **5/5 (100%)** | 1.72M | **1.26M (−26.7%)** | 1,649 | **1,137 (−31.0%)** |
| Camera shift | 2/5 (40%) | **5/5 (100%)** | 1.92M | **1.12M (−41.7%)** | 1,685 | **1,250 (−25.8%)** |
| Object shift | 4/5 (80%) | **5/5 (100%)** | 1.64M | **1.24M (−24.8%)** | 1,454 | **1,321 (−9.1%)** |

*Frozen breakfast perturbation measurements from Figure 5 of arXiv:2612.40783v1. Elapsed time averages successful nominal runs and all trials under shifts.*

### Zero-shot UniVTAC cross-task reuse and lighter-VLM transfer

To test cross-task reuse in visuotactile simulation (**UniVTAC**, seeds 0–4, 60-response and 3,600 s limits), GPT-6 Astra (high effort) evolved a single **patch-geometry tool** on inclined-hole insertion and then froze it for zero-shot deployment on two held-out tasks: *tube insertion* and *key extraction*.

| UniVTAC evaluation (seeds 0–4) | Executor | Method | Successes | Success rate (%) | Mean tokens (M) | Mean time (s) |
|---|---|---|---:|---:|---:|---:|
| Held-out **Tube insertion** | GPT-6 Astra (high) | RPent (init. / rep.) | 4/5 / 3/5 | 70.0* | 0.73* | **311.5*** |
| | GPT-6 Astra (high) | **Obs2Act (frozen)** | **4/5** | **80.0** | **0.67** | 362.3 |
| Held-out **Key extraction** | GPT-6 Astra (high) | RPent (init. / rep.) | 2/5 / 5/5 | 70.0* | 1.09* | 366.8* |
| | GPT-6 Astra (high) | **Obs2Act (frozen)** | **4/5** | **80.0** | **0.68** | **258.1** |
| **Held-out overall (10 trials)** | GPT-6 Astra (high) | RPent (pooled*) | 6/10 / 8/10 | 70.0* | 0.91* | 339.2* |
| | GPT-6 Astra (high) | **Obs2Act (frozen)** | **8/10** | **80.0** | **0.68 (−25.8%)** | **310.2** |
| Lighter-executor **Tube insertion** | Qwen3.8 Flash Next | Obs2Act (`k = 0`) | 0/5 | 0.0 | — | — |
| | Qwen3.8 Flash Next | **Obs2Act (`k = 3`)** | **3/5** | **60.0 (+60.0 pp)** | 1.09 | 1,047.6 |

*UniVTAC results from Tables 1b and 2 of arXiv:2612.40783v1. *RPent figures pool two 5-seed batches (initial batch: 0.92M tokens, 356.5 s; repeat batch: 0.90M, 321.9 s). Table 1b averages valid runs including failures (cached input counted once); Table 2 covers successful runs only.*

Two findings matter for deployment teams building agentic manipulation stacks—especially alongside RL-trained generalist controllers like [RUA-R1's seven-simulator robot-use agent](/tutorials/robot-use-agent-rua-r1/):

- **Local surface geometry transfers without batch swing.** On *key extraction*, RPent's two five-seed runs swung from **2/5** to **5/5**, whereas Obs2Act's frozen patch-normal tool delivered **4/5** on both held-out tasks while reducing overall tokens by **25.8%** (0.91M → 0.68M).
- **Raw 3D and tactile grounding accounts for the main bottleneck in lighter executors.** On *tube insertion*, **Qwen3.8 Flash Next** solved **0/5** trials when invoking raw primitives directly (`k = 0`), then jumped to **3/5 (60.0%)** once calling perception tools synthesized by GPT-6 Astra (`k = 3`, mean 1.09M tokens and 1,047.6 s on successful trials). Packaging 3D and tactile math into validated tool calls lets a smaller executor operate near frontier-agent reliability on contact-rich insertion.

## Embodied robot manipulation limits: RoboDojo regressions and servo bottlenecks {#limitations-and-boundaries}

On **RoboDojo** (five capability tasks across three layouts each, 15 trials total with GPT-6 Astra), Obs2Act lifts aggregate success by **+20.0 percentage points** (**33.3% → 53.3%**, 5/15 → 8/15), yet task-level results split cleanly by physical failure mode: pose-critical tasks climb to **3/3**, whereas clutter- and slip-sensitive tasks regress (**Stack bowls** drops from **2/3 to 1/3**, and **Put bottles** drops from **1/3 to 0/3**).

| RoboDojo task (Category) | Init (`k = 0`) | Obs2Act (`k = 3`) | Init tokens (M) | Obs2Act tokens (M) | Init time (s) | Obs2Act time (s) |
|---|---:|---:|---:|---:|---:|---:|
| Insert tubes (Precision) | 1/3 | **3/3** | 5.47 | 10.22 | 1,121 | 2,314 |
| Align blocks (Open) | 1/3 | **3/3** | 2.09 | 3.44 | 443 | 988 |
| Cover blocks (Memory) | 0/3 | **1/3** | — | 3.40 | — | 744 |
| Stack bowls (Generalization) | **2/3** | 1/3 | 6.00 | 5.18 | 984 | 1,736 |
| Put bottles (Long-Horizon) | **1/3** | 0/3 | 4.41 | — | 793 | — |
| **Overall (15 trials)** | **5/15 (33.3%)** | **8/15 (53.3%)** | 4.79 | 6.20 | 865 | 1,548 |

*RoboDojo same-task evolution breakdown from Table 1a of arXiv:2612.40783v1 (3 layouts per task; costs averaged over successful runs, where solving harder layouts raises mean token and time figures).*

That split defines the engineering boundary of **embodied robot manipulation** agents built around tool synthesis:

- **Deliberation-turn tools cannot substitute for high-frequency reactive servoing.** Evolved Python tools run at VLM decision turns—seconds apart—so they excel at pre-contact 3D localization, surface-normal estimation, and discrete contact checks. Once a bowl slips mid-grasp or a cluttered bottle shifts during contact, physical dynamics evolve faster than turn-level reasoning can respond; reactive visuotactile or force-aware controllers (and failure-aware policy training such as [WorldReforge's simulated-failure approach](/tutorials/robot-world-model-simulated-failures/)) remain necessary underneath the agent loop.
- **Evaluation scale and ablation coverage leave open engineering questions.** Every real-robot condition runs **five trials per task** (`n = 5`), and as independent reviewer [Changhyun Choi](https://changhyunchoi.com/paper/p/2612.40783/) notes, the paper runs an offline Blackboard ablation on RoboDojo checkpoints without a full online ablation isolating evolved tools, text memory, and Blackboard handoff separately.
- **Reproducibility depends on code release.** Version 1 of the preprint (December 24, 2026) includes no public GitHub repository or executable tool artifacts yet, and relies on GPT-6 Astra as the tool maker and retrospective reviewer.

For teams designing physical agents today, the actionable architectural split is clear: store task preconditions and recovery ordering as concise text memory, compile recurring 3D geometry and threshold verification into self-checking code tools with explicit validity reports `(p, v)`, pass compact per-subtask state records instead of multi-turn image logs across stages, and keep a low-level reactive controller responsible for sub-second slip and force stabilization.

## References {#references}

1. Weiyao Zhang, Guojin Zhong, Yue Han, Qirong Wen, Yunbo Tao, Shikun Yang, Conghan Yue, Xingsong Ye, and Zhineng Chen (Institute of Trustworthy Embodied AI, Fudan University), [*Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback*](https://arxiv.org/abs/2612.40783), arXiv:2612.40783v1, December 24, 2026.
2. Yixian Zhang et al. (Tsinghua University et al.), [*Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents*](https://arxiv.org/abs/2607.08448), arXiv:2607.08448v5, September 24, 2026.
3. RLinf / RPent Documentation, [*Harness VLA — RPent Documentation*](https://rpent.readthedocs.io/en/latest/rst_source/resources/harnessvla.html) and reference codebase ([RLinf/RPent](https://github.com/RLinf/RPent)).
4. T. Chen et al., [*RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies*](https://arxiv.org/abs/2607.04434), arXiv:2607.04434, 2026.
5. Changhyun Choi, [*Paper Notes: Obs2Act — Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback*](https://changhyunchoi.com/paper/p/2612.40783/), December 25, 2026.
