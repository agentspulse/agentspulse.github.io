---
layout: article-sky
article_variant: research-review
lang: en
title: "Scene Graph Generation in the Foundation Model Era: Architecture, State Sufficiency & Limits"
seo_title: "Scene Graph Generation: Architecture & State Sufficiency"
description: "How foundation models reshape scene graph generation across 2D, 3D, and robotics: L0–L3 evidence, raw-input gaps, and explicit vs latent state rules."
keywords: "scene graph generation, 3d scene graph, 3d scene graph generation, scene graph robotics, scene graph generation survey, state sufficiency, world-state abstraction, explicit scene graph vs latent state"
tags: [scene-graphs, foundation-models, 3d-vision, robotics, world-models, multimodal]
categories: [frontier-research]
permalink: /tutorials/scene-graph-generation/
thumbnail: "/images/scene-graph-generation/cover.png"
og_image: "/images/scene-graph-generation/cover.png"
date: 2026-12-29
last_modified_at: 2026-12-29
author_name: "AgentsPulse Editorial Team"
cover_alt: "Four-stage evolution of scene graph generation on one living room: single-photo visual relations, cross-view 3D environment graph, persistent graph updated after a mug moves to a shelf, and an actionable state over which a robot plans"
cover_width: 1600
cover_height: 466
zoomable_images: true
review_eyebrow: "Multimodal & Embodied AI Survey"
research_scope: "Survey arXiv:2612.41457v1 (December 24, 2026, 74 pages, 29 figures, 13 tables, covering 2015–October 2026), official project page scene-graph.github.io/survey, and companion scene-graph GitHub repositories, inspected December 29, 2026"
scope_note: "All task-level benchmark scores and L0–L3 sufficiency grades come from controlled studies synthesized in Wu et al. (2026). L0–L3 grades evaluate published experimental evidence rather than theoretical ceilings; individual downstream scores come from distinct reader models and benchmarks and are not directly comparable across papers."
dek: "Across three controlled studies reviewed in a 74-page Oxford, Bath, HKUST, TUM, and UW survey, models reading an explicit scene graph alone score 15 to 32 points below reading raw pixels or frames—yet adding a graph to raw inputs lifts embodied QA by 17.8 points and speeds up video memory queries by 8.5x."
key_takeaways:
  - "Modern scene graph generation spans three modality-independent axes—spatial scope, temporal scope, and functional role—moving from single-photo triplets to persistent 3D world-state abstractions."
  - "Foundation models took over open vocabularies, synthetic label writing, and token-sequence decoding, but cross-view entity association and change updates still rely on geometry, SLAM, tracking, and rendering residuals."
  - "In four of five persistent 3D scene graph systems that specify moved-object behavior, a relocated object gets a brand-new node ID instead of keeping its history; only hand-contact tracking (Lost & Found) preserves identity across moves."
  - "No published system yet estimates a scene graph with object states from its own sensors, learns an action-conditioned graph transition, scores those edits, and plans with it—meaning most 'scene graph world models' are state estimators."
  - "Explicit scene graphs earn their upkeep only when variables must be checked independently of a foundation model, queried over time, edited locally, or reused across tasks; continuous geometry, appearance, and contact forces belong in attached latent states."
article_toc:
  - id: "scene-graph-generation-architecture-spatial-temporal-and-functional-axes"
    label: "3-Axis Architecture & L0–L3"
  - id: "3d-scene-graph-generation-with-foundation-models-what-changed-and-what-stayed-broken"
    label: "3D SGs & World-Model Gap"
  - id: "scene-graph-robotics-and-multimodal-benchmarks-when-graphs-help-and-when-they-drop-1532-points"
    label: "Benchmark Evidence"
  - id: "explicit-scene-graph-vs-latent-state-how-to-split-variables-in-production"
    label: "Explicit vs Latent Split"
  - id: "scene-graph-evaluation-metrics-why-recallk-hides-consistency-and-update-failures"
    label: "Evaluation Gaps"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/jepa-world-model-origin-0/"
    title: "JEPA World Model: Inside ORIGIN-0's 1B Architecture"
    description: "How a latent world model bypasses explicit scene graphs and pixel decoding across driving and robotics."
  - url: "/tutorials/streaming-3d-reconstruction-uspace/"
    title: "Streaming 3D Reconstruction With Uspace"
    description: "A native MLLM that unifies streaming spatial reasoning and 3D geometry without an explicit graph stage."
  - url: "/tutorials/world-action-model-vs-vla/"
    title: "World Action Model vs VLA: Controlled Benchmarks"
    description: "Matched 114-task comparison contrasting future-video world supervision against VLM-backed robot policies."
---

Every controlled study that pits an explicit scene graph alone against raw visual input reaches the same verdict: the graph-only model trails by **15 to 32 points**. That gap sits at the center of a 74-page **scene graph generation** survey released on December 24, 2026 ([arXiv:2612.41457](https://arxiv.org/abs/2612.41457)) by Shengqiong Wu and Hao Fei (University of Oxford), Michael Ying Yang (University of Bath), Long Chen (HKUST), Angela Dai (TUM), and Ranjay Krishna (University of Washington). Covering a decade of work from 2015 through October 2026 across images, text, video, 3D reconstructions, and 4D sequences, the survey asks a practical engineering question: once multimodal foundation models can answer relational questions straight from pixels and latent world models can roll out dynamics without symbolic labels, when is an explicit graph still worth building?

The empirical answer splits sharply by role. Explicit graphs deliver clear gains when paired with raw observations—GraphEQA climbs from **45.7%** on images alone to **63.5%** with both images and a 3D graph, and VL-KnG cuts egocentric video query latency from **6.8 seconds** to **0.8 seconds**—and when they act as editable specifications for image, video, or 3D generation. Where teams still overclaim is embodied autonomy: object states for manipulation come mostly from annotations or simulators, four of five persistent 3D pipelines drop an object's identity the moment it moves between visits, and no published system yet learns an action-conditioned transition over a graph it estimates from its own sensors. This review connects directly to our [frontier AI research coverage](/) and recent breakdowns of [latent JEPA world models](/tutorials/jepa-world-model-origin-0/) and [native 3D spatial MLLMs](/tutorials/streaming-3d-reconstruction-uspace/).

<img src="/images/scene-graph-generation/cover.png" alt="Four-stage evolution of scene graph generation on one living room: single-photo visual relations, cross-view 3D environment graph, persistent graph updated after a mug moves to a shelf, and an actionable state over which a robot plans" width="1600" height="466" loading="eager" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 1 from Wu et al. (2026): the same living room represented as (a) an observation-centric photo graph, (b) a cross-view environment graph, (c) a persistent graph updated after a mug moves from the table to the shelf, and (d) an actionable state G<sub>t</sub> read by a robot planner. Source: [arXiv:2612.41457](https://arxiv.org/abs/2612.41457).*

## Scene graph generation architecture: spatial, temporal, and functional axes

Modern **scene graph generation** organizes every graph—whether parsed from one caption or maintained online across a multi-floor building—along three modality-independent axes: **spatial scope**, **temporal scope**, and **functional role**. A graph becomes a **world-state abstraction** only when all three extend to the full environment, the current moment, and action selection.

Formally, every scene graph in this **scene graph generation survey** is a directed, labeled graph `G = (V, E)`. Each node `v = (c_v, q_v, g_v)` pairs a category and attribute set with a grounding `g_v` (image box, segmentation mask, text span, tracked mask tube, 3D point segment, mesh region, or 3D Gaussian cluster). Each directed edge `e = (u, r, w)` states a labeled predicate `r` from subject `u` to object `w`, optionally carrying a time interval `τ_e` in video or 4D graphs.

| Axis | Regime | What the graph holds | Concrete failure when misapplied |
|---|---|---|---|
| **Spatial scope** | Observation-centric | Objects and relations inside one image, frame, or text | Two views of one living room create two mug nodes and flip viewpoint predicates like `left of` |
| **Spatial scope** | Environment-centric | Merged entity nodes in a shared room/building frame (often hierarchical: building → floor → room → object → part) | Building-scale graphs (Hydra, HOV-SG, Clio) drop object-to-object edges because candidate pairs grow quadratically |
| **Temporal scope** | Snapshot / Episodic | One instant (image, static 3D scan) or a finished recording `[1, T]` (video, 4D sequence) | Static 3D pipelines like ConceptGraphs and HOV-SG assume objects never move, duplicating relocated items on revisit |
| **Temporal scope** | Persistent (G<sub>t</sub>) | Live estimate updated via `(G_t, a_t, o_{t+1}) → G_{t+1}` | Unobserved edges go stale because few systems decay confidence over elapsed time |
| **Functional role** | Descriptive / Instrumental | Output scored against annotations, or input to retrieval, QA, generation, or verification | High triplet recall on sparse labels fails to measure whether a downstream model got the variable it needed |
| **Functional role** | Actionable / Predictive state | State read repeatedly by a planner, or rolled forward under an action via `(G_t, a_t) → Ĝ_{t+1}` | Omitting one variable—gap width on a shelf, or whether a closed cabinet is locked—causes physical plan failure |

### State sufficiency and the L0–L3 evidence ladder

Agreement with human annotations misses the engineering question that determines whether a graph actually helps a downstream system. Wu et al. formalize **state sufficiency**: a scene graph G<sub>t</sub> is ε-sufficient for a target `Y` and action set `A` when the best prediction made from G<sub>t</sub> alone stays within divergence ε of the prediction made from the full observation-action history `h_t`:

```text
E_{h_t}[ D( P(Y | h_t, a) || P(Y | G_t, a) ) ] <= ε    for every action a in A
```

Under Kullback–Leibler divergence, the left side equals the conditional mutual information `I(Y; h_t | G_t, a)`—the exact amount of task-relevant signal discarded when compressing observations into the graph. Sufficiency is always task-specific. In a single living room, a coarse topological graph that merges the sofa, lamp, and table into one obstacle block is sufficient to walk to the window and insufficient to pick up the mug; a fine object-and-part graph that keeps `mug on shelf (middle shelf, reachable, graspable)` flips that result.

<img src="/images/scene-graph-generation/state-sufficiency-granularity.png" alt="One living room represented as a detailed scene graph and two coarser task-specific scene graphs: a navigation graph merging furniture into obstacles and a mug-picking graph keeping reachability and graspable attributes" width="1600" height="453" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 6 from Wu et al. (2026): state sufficiency depends on the target and action set. Both derived graphs omit most edges of the detailed room graph G<sub>t</sub>, yet each stays sufficient for its own task and insufficient for the other. Source: [arXiv:2612.41457](https://arxiv.org/abs/2612.41457).*

Because `P(Y | h_t, a)` cannot be computed directly in open environments, the survey grades published experimental evidence on four cumulative levels:

| Evidence Level | Definition | Where published methods currently land |
|---|---|---|
| **L0** | Schema lacks variables the task requires | Single-image SGs for metric placement (no size/free-space variables); uncertainty over action-conditioned graph transitions |
| **L1** | Schema represents the variables, but values come from annotations, simulators, or privileged state | Manipulation object states (`open`/`closed`/`locked`) in most planners; learned action-conditioned graph transitions; priors for unobserved rooms/objects |
| **L2** | Values are estimated online from task-allowed sensor inputs, without an ablation isolating the graph's contribution | Static 3D navigation and manipulation spatial consistency; persistent moved-object updates on real robots (DovSG, DynamicGSG, DGSG-Mind); physically consistent 3D generation; action-free relation forecasting |
| **L3** | Meets L2 and adds controlled comparisons under a fixed reader attributing a gain to the graph (still falls short of proving full sufficiency) | Image/video/3D retrieval and QA; controllable image, video, and 3D layout generation; simulated object-goal navigation; MomaGraph QA planning; MessyMem interaction-revealed object properties |

Notice the strict bar for **L3**: running online construction in one paper and ablating ground-truth graphs in another never adds up to L3. Even at L3, a positive ablation establishes that the graph contributes while leaving open whether it keeps every variable the task needs.

<p><strong>Testing multimodal backbones behind a graph pipeline.</strong> Modern scene graph pipelines call multiple vision-language and language models across extraction, relation verification, and planning, and teams comparing backbones across vendors can route those calls through a shared API gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=scene-graph-generation"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> as one option.</p>
<p><small>Disclosure: this page contains an affiliate link. If you sign up through it, we may earn a commission at no extra cost to you.</small></p>

## 3D scene graph generation with foundation models: what changed and what stayed broken

Foundation models took over the **knowledge** steps of **3D scene graph generation**—open-vocabulary object and predicate naming, caption-to-graph supervision, synthetic dataset labeling, and autoregressive token decoding—while leaving the **state-estimation** steps (cross-view correspondence, dynamic change detection, and action-conditioned transitions) dependent on geometry, SLAM, tracking, and rendering residuals.

In single-image and episodic pipelines, the shift is dramatic. Earlier closed-vocabulary models on Visual Genome (VG150's 150 object and 50 predicate classes) suffered so heavily from long-tail annotation bias that MotifNet's frequency baseline nearly matched trained networks. Open-vocabulary systems such as OvSGTR and RelateAnything score candidate pairs against text embeddings without retraining, while generative MLLMs (PGSG, OpenPSG, R1-SGG, SGG-R3, Relation-R1) emit triplets as token sequences and apply graph-level reinforcement learning rewards to penalize language-prior hallucinations like predicting `person drinks milk` when the person only holds the glass. At annotation scale, SVG2 chains SAM 2, Describe Anything, GPT-4.1-nano, GPT-5, and SAM 3 to label more than **636K videos**, reaching **93.8%** object accuracy and **85.4%** relation accuracy under human verification.

Even on static semantics, pretrained encoders carry structural traps. RelateAnything observes that contrastive text encoders place even antonymous predicates at a cosine similarity of roughly **0.95**, forcing a dedicated text encoder to separate them. On Winoground, SugarCrepe, and SpatialSense, VLMs still struggle when subject and object swap or when basic spatial prepositions (`left of`, `under`, `behind`) determine the answer. Across multi-sentence text descriptions, TSG-Bench shows eleven LLMs struggle to split narratives into discrete scenes, while DiscoSG demonstrates that fine-tuned discourse parsing beats sentence-by-sentence merging by over **40%** in SPICE.

### Cross-view association and moved-object identity

Once a system moves from a single photograph to a **3D scene graph** built across viewpoints and time, foundation models supply only the feature embeddings or labels—never the geometric proof that two detections are the same physical object. In ConceptGraphs, HOV-SG, TrackGraph, and GaussianGraph, cross-view merging relies on 3D point/voxel overlap, mesh vertices, or SLAM reconstructions, and almost no construction paper evaluates association accuracy on its own (only Wu et al., MSG, SGAligner, and the cross-modal associator USG-Par measure identity directly).

The gap widens sharply once objects move. Static 3D pipelines only add and merge nodes; when a mug moves from the table to the shelf between visits, they keep the stale `mug on table` edge and spawn a duplicate node on the shelf. Persistent 3D pipelines fix stale geometry using relocalization and rendering residuals—DovSG projects stored voxels to delete mismatched depth/color regions, while DynamicGSG, DGSG-Mind, and DSG render 3D Gaussian objects into the current camera view and delete objects whose SSIM score drops below threshold.

<img src="/images/scene-graph-generation/persistent-3d-scene-graph-loop.png" alt="Online construction and maintenance loop for a persistent 3D scene graph showing perception, association, update operations, and three types of change evidence: in-progress tracking, revisit mismatch creating mug2, and unobserved content priors" width="1600" height="757" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 16 from Wu et al. (2026): persistent 3D scene graph maintenance loop (top) and three classes of change evidence (bottom). On revisit mismatches (b), rendering residuals delete `mug1` and instantiate a new node `mug2` on the shelf, breaking identity continuity. Source: [arXiv:2612.41457](https://arxiv.org/abs/2612.41457).*

That delete-and-recreate pattern creates a quiet identity bug. Across the five persistent systems in the survey's Table 7 that specify what happens to a relocated item—Lost & Found, DynamicGSG, DGSG-Mind, DSG, and LOST-3DSG—**four of five assign the moved object a brand-new node ID**. Only **Lost & Found** preserves the same node across a move, because it tracks hand-object contact and 6-DoF hand poses from Aria glasses continuously (with about a 1-second update delay). Meanwhile, directional predicates such as `left of` still flip whenever a room is reoriented unless the schema tags each edge with its reference frame (camera, room, or object front), and building-scale hierarchies like Hydra, HOV-SG, and Clio drop object-to-object relations altogether to avoid O(N²) pair queries.

### Why most scene graph world models are only state estimators

In model-based control, a **world model** predicts the next state under a candidate action *before* the next observation arrives:

```text
(G_t, a_t) -> Ĝ_{t+1}
```

Maintaining G<sub>t</sub> from incoming observations via `(G_t, a_t, o_{t+1}) → G_{t+1}` is **state estimation** (filtering), not world modeling—even when papers label their persistent 3D graph a "world model." Checking 19 graph prediction and world-model systems against both definitions (survey Table 8) reveals a stark split:

- **Unlabeled dynamics models** (Interaction Networks, graph network simulators, SlotFormer, World-as-Graph) learn multi-step action-conditioned rollouts, but over unlabeled particles or slots rather than semantic entities and predicates.
- **Semantic forecasting models** (SceneSayer, FDSG, OOTSM) predict future relations from video without an action input—and suffer steep perception drops (SceneSayer R@10 falls from **45.0** on ground-truth inputs to **27.3** on raw frames; FDSG drops from **51.1** to **28.3**).
- **Action-conditioned semantic systems** rely either on hand-written simulators/rules (SayPlan, GiG), unverified prompting (IVE), annotated/fixed label maps (SonoGraph-WM, at most seven anatomical nodes), or narrated activities without object states (GLEN, reaching **36.7** R@20 vs. **25.9** for copying the current graph).

Across the entire literature through October 2026, **zero systems** estimate a scene graph with object states from their own sensors, learn an action-conditioned transition over that estimated graph, score the predicted graph edits, and plan with those rollouts. By contrast, latent architectures such as [ORIGIN-0's 1B JEPA world model](/tutorials/jepa-world-model-origin-0/) and [video-supervised world-action models](/tutorials/world-action-model-vs-vla/) already roll out multi-step physical dynamics in continuous vector or video space, trading symbolic readability for end-to-end dynamics.

## Scene graph robotics and multimodal benchmarks: when graphs help and when they drop 15–32 points

Controlled comparisons across retrieval, QA, generation, and **scene graph robotics** establish two simultaneous facts: adding an explicit scene graph improves task scores when paired with raw observations or used as a generation spec, while replacing raw visual input with the scene graph alone consistently loses **15 to 32 points**.

| System | Task & Benchmark | Raw Input / No-SG Baseline | SG Alone | Raw Input + SG (or Full Method) | Sufficiency Level & Caveat |
|---|---|---|---|---|---|
| **CCoT** (LLaVA-1.5-13B) | SEED-Bench (excl. counting/text) | 69.9% (image alone) | **46.0%** (-23.9 pts) | **72.1%** | L3; unstable across tasks (-0.8 pts on GQA; -7.3 pts in HyperVis small-model rerun) |
| **GraphEQA** | HM-EQA (embodied QA) | 45.7% (images alone) | **13.6%** (-32.1 pts) | **63.5%** (+17.8 pts) | L3 in simulation; complements images rather than replacing them |
| **VL-KnG** | Egocentric video QA memory | **69.8** (raw frames, 6.8 s/query) | **50.7–55.2** (0.8 s/query) | — | 8.5× faster queries at a 14.6–19.1 point accuracy cost |
| **GraphPad** | OpenEQA (agent memory) | 52.3% (25 raw frames) | — | **55.3%** (5 frames + SG) | Compact hybrid memory outperforms 5× more raw frames |
| **SG-Adapter** | Stable Diffusion (SG-IoU) | 0.157 (base) / 0.145 (no-SG adapter) | **0.623** (SG spec) | — | L3; SG acts as explicit layout/relation specification |
| **Dysen-VDM** | Video generation (UCF-101 FVD, lower better) | 346 (no SG) | **255** (timed SGs) | — | L3; event ordering from LLM-generated frame SGs |
| **SG-Nav** | Simulated navigation (MP3D) | 25.7% (random) / 38.0% (nodes only) | — | **40.1%** (with edges) | L3 in simulation; edges add +2.1 pts over object nodes alone |
| **MSGNav** | Simulated navigation (GOAT-Bench) | 28.8% (image memory) | — | **43.8%** (SG) | L3 in simulation; +15.0 pts over image-only memory |
| **Open Scene Graphs** | Simulated navigation (HM3D) | 67.5% (metric map frontiers, GT) | — | **77.5%** (GT) / **69.3%** (FM perception) | L3 in simulation; perception errors consume 8.2 pts of the gain |
| **SayNav** | Multi-object search (sim) | — | — | **71.3%** (est. SG) vs **95.4%** (GT SG) | 24.1-pt upper-bound gap exposes construction error |
| **SGImagineNav** | Simulated navigation (HM3D) | 55.8% (no SG) | — | **57.3%** (SG) → **67.0%** (+imagination; GT **72.3%**) | Largest jump (+9.7 pts) comes from imagining unseen regions |
| **MomaGraph** | Manipulation planning QA (GPT-5) | 66.5% (direct) | — | **71.6%** (59.9% spatial / 64.9% functional) | L3 on multiple-choice QA; no physical execution test |
| **GF-VLA** | Real dual-arm manipulation (2 tasks) | 0.48 / 0.35 (without SG) | — | **0.88 / 0.92** (with SG behavior tree) | Real robot ablation tying demonstration SGs to action head |
| **MessyMem** | 25-task manipulation sequence (sim) | 49.1% (SG without interaction outcomes) | — | **65.2%** (SG with interaction outcomes) | Only L3 result for online object states (e.g., locked drawers) |

### Retrieval, visual QA, and controllable generation

Where an explicit graph wins cleanest is **controllable generation** and **model verification**, because the graph serves as a structured contract rather than a lossy compression of a camera stream. Beyond SG-Adapter (**0.157 → 0.623** SG-IoU) and Dysen-VDM (**346 → 255** FVD), LAION-SG lifts graph-output overlap from **0.371** (caption) to **0.558** (SG), sg2im box recall collapses from **32.2** to **7.6** when relation edges are removed, GraphDreamer prevents 3D object blending (CLIP **0.333** vs. **0.302**), and HOI-PAGE's human-object contact score plunges from **0.76** to **0.26** without part-level contacts—a pattern echoed in structured [3D scene editing workflows like SceneDesigner3D](/tutorials/3d-scene-editing-scenedesigner3d/).

For **visual QA**, the gains from prompting an MLLM to write its own scene graph are modest and fragile. CCoT boosts LLaVA-1.5-13B on SEED-Bench (**68.2% → 69.7%**) and Winoground (**17.3% → 22.3%**), yet drops **0.8 points** below direct answering on GQA, and HyperVis measures a **7.3-point** drop when rerunning CCoT on a smaller model—plus a drop from **60.4% to 58.9%** when piping off-the-shelf SGG triplets as text into LLaVA-1.5. By contrast, using scene graphs **during training or verification** delivers steadier gains: CS-CLIP improves SugarCrepe from **85.9 to 88.5** with graph-derived hard negatives, Herzig et al. lift BLIP's Winoground score from **15.0** (**16.0** with extra captions) to **21.5**, ASMv2 rises from **55.3 to 64.5** on its relation benchmark, Davidsonian Scene Graph increases human-judgment agreement from **64.7% to 72.1%**, and VQS raises annotator-verified QA accuracy from **76% to 94%**.

### Simulated navigation, manipulation, and agent memory

In **scene graph robotics**, navigation reaches **L3 only in simulation**. SG-Nav's layer ablation on MP3D shows steady incremental value (**38.3%** objects → **39.0%** + rooms → **40.1%** + object groups), and MSGNav gains **15.0 points** over image-only memory on GOAT-Bench, whereas real-robot deployments report end-to-end success without removing the graph—leaving open how much an explicit graph beats direct [video-trained navigation VLAs](/tutorials/navigation-vla-gear-nav/) on physical hardware.

Manipulation reveals the sharpest evidence boundary. To open a cabinet, a robot needs four layers of state: node-level affordances, part-level functional relations (`handle → pull to open → cabinet`, as in OpenFunGraph and SceneFun3D), joint articulation axes (ArtiSG, Pandora, FunArt), and live object states (`open`, `closed`, `locked`). Most planners still receive those states from simulators or pre-annotated maps (**L1**), just as [LLM-based robot manipulation with sparse keyposes](/tutorials/llm-based-robot-manipulation/) must offload fine contact geometry to low-level controllers. Only **MessyMem** reaches L3 on object states by recording interaction outcomes (such as discovering a drawer is locked) back into a persistent graph, lifting 25-task sequence progress from **49.1% to 65.2%** and stopping real-robot retries on locked drawers.

For long-horizon **agent memory**—a problem shared with general [persistent AI agent memory systems](/tutorials/memorax-ai-memory/)—the trade-off is latency versus recall. VL-KnG runs **8.5× faster** from its graph (**0.8 s** vs. **6.8 s** on raw frames) while surrendering up to **19.1 points**, KeySG grounds **49.8%** on Nr3D by reading relations from retrieved keyframes versus **44.1%** from explicit edges, and GraphPad lands on the practical sweet spot: **5 frames plus a graph (55.3%)** beats **25 raw frames (52.3%)** on OpenEQA.

## Explicit scene graph vs latent state: how to split variables in production

An explicit scene graph justifies its construction and update cost only when a task requires **independent checks**, **queries over time**, **local edits**, or **reuse across tasks**; variables that change continuously or carry perceptual detail belong in latent states attached to the graph's nodes and edges rather than forced into symbolic predicates.

Pretraining gives a foundation model world *knowledge* (what mugs look like, where they usually sit), while an agent operating in a room needs world *state* (where *this* mug sits ten minutes after someone moved it). Context windows rebuild state from scratch on every call without linking repeated mentions to one entity, and latent world models persist state across steps but expose no readable relation without a task-specific probe. Meanwhile, accuracy alone is not a reason to write out an explicit graph: any graph produced by a foundation model inherits that model's spatial and compositional errors, including relation hallucinations that Tri-HE finds are more severe than object hallucinations.

### Four requirements that justify an explicit scene graph

1. **Independent checks.** Decomposing a prompt, caption, or robot plan into atomic nodes and edges lets an external verifier test each fact separately—powering prompt-adherence metrics (TIFA, Davidsonian Scene Graph, PSGEval), diffusion rewards (CAST), and symbolic plan checks (VeriGraph, SayPlan). Caution: if the same model family generates both the output and the verification graph, the check stops being independent.
2. **Queries over time.** Assigning persistent IDs lets an agent ask where `mug#7` was last seen, attach timestamps to track staleness, and query memory in sub-second latency without re-scanning dozens of raw video frames.
3. **Local edits and control.** Changing a single edge (`mug on table` → `mug on shelf`) updates one region of a generated image, video, or 3D layout deterministically, avoiding full prompt rewrites where generators unpredictably alter unrelated objects.
4. **Reuse across tasks.** One maintained 3D graph can feed a navigation planner, a QA module, a training-data negative sampler, and a safety verifier—provided every reader agrees on a typed core schema (`identity`, `pose`, `part`, `state`, `affordance`, `action effect`) rather than incompatible free-text conventions.

### Variable-by-variable split between graphs and latents

Wu et al. divide state representations variable by variable using a three-way rule:

<img src="/images/scene-graph-generation/explicit-vs-latent-state-split.png" alt="Decision tree dividing task variables into explicit scene graph nodes and edges, implicit latent variables, or hybrid nodes with attached continuous latents, illustrated on a robot manipulation example" width="1600" height="729" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 25 from Wu et al. (2026): dividing state variables between explicit scene graph structure (identities, topology, discrete relations, object states) and attached latent states (appearance, local geometry, contact forces, fast dynamics). Source: [arXiv:2612.41457](https://arxiv.org/abs/2612.41457).*

| Variable type (e.g., robot moving a mug) | Where it belongs | Reason |
|---|---|---|
| Object identity (`mug#7`), discrete support (`mug on shelf`), object state (`door: open`), belief/staleness timestamp | **Explicit scene graph** | Must survive across views and calls, be audited before planning, or trigger a revisit when confidence decays |
| 6-DoF object pose, local mesh/Gaussian geometry, visual appearance embeddings | **Hybrid (continuous feature attached to a graph node)** | Indexed by discrete entity ID while preserving metric precision that symbolic predicates discard |
| Grasp contact forces, friction, deformation, continuous motor dynamics | **Implicit latent state** | Changes rapidly at control frequency, dominated by perceptual/physical continuity, never queried symbolically |

Where the optimal explicit/latent boundary sits has not yet been tested directly: no published experiment has held the task, observations, and planner fixed while moving a single variable (such as 6-DoF pose) across the boundary to measure the exact trade-off in plan quality, update latency, and editability.

## Scene graph evaluation metrics: why Recall@K hides consistency and update failures

Standard **scene graph generation** metrics—`R@K` and `mR@K` on VG150, Action Genome, or 3DSSG—measure agreement with sparse human annotations and cannot compute precision, verify cross-view consistency, track identity across revisits, or score state updates after an action.

Because human annotators label only a handful of salient pairs per image, a true relation missing from the ground truth is penalized as a miss and pushes annotated triplets out of the top K. On 3DSSG, benchmarks supply class-agnostic 3D instance segments at test time, hiding segmentation errors from the reported score; on panoptic graphs, Lorenz et al. showed that fixing a protocol bug where duplicate masks per object produced multiple relation distributions caused two-stage methods to rise and one-stage methods to drop. Open-vocabulary pipelines shift scoring to embedding alignment (`RelCLIPScore`) or LLM judges, yet LLM judges exhibit position, verbosity, and self-preference biases while few papers report judge-to-human agreement on synonyms or viewpoint-dependent predicates.

To evaluate scene graphs as actual world-state abstractions rather than static image tags, teams should pair downstream ablations with four concrete checks proposed in Section 8 of the survey:

- **Fixed-reader four-way ablation.** Run the same reader on (1) the estimated scene graph, (2) the same detected object list without relation edges, (3) a ground-truth scene graph, and (4) the raw observations. That cleanly separates relation value, construction error, and information loss.
- **Disjoint-view self-consistency.** Build graphs from two disjoint camera subsets of the same scene to count split instances, wrong merges, and flipped predicates (recording each directional edge's reference frame).
- **Revisit identity tracking.** Score persistent 3D nodes across room rescans (such as 3RScan) using multi-object tracking metrics (`IDF1` and `HOTA`), penalizing pipelines that spawn new IDs when an object moves.
- **Action-edit precision/recall and calibration.** Log annotated `(G_t, a_t, G_{t+1})` triples to score added, removed, and stale edges directly, and report per-predicate Expected Calibration Error (ECE) so a belief of `0.8` on an out-of-view relation actually holds roughly four out of five times on revisit.

For teams deciding today whether to invest in a scene graph layer, the survey's evidence yields a clear operating rule: skip explicit graphs for single-turn visual perception where a VLM already reads pixels directly, use them immediately for controllable generation, atomic verification, and structured training negatives, and in robotics pair a compact persistent graph (identities, room topology, interaction-revealed states, and timestamps) with raw keyframes or attached continuous latents rather than asking symbolic triplets to carry the entire world alone.

## References

1. Shengqiong Wu, Michael Ying Yang, Long Chen, Angela Dai, Ranjay Krishna, and Hao Fei. *Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions*. arXiv:2612.41457v1 (December 24, 2026; 74 pages, 29 figures, 13 tables). [https://arxiv.org/abs/2612.41457](https://arxiv.org/abs/2612.41457)
2. Wu et al. *Rethinking Scene Graphs in the Foundation Model Era — Official Survey Project Page & Interactive Atlas*. [https://scene-graph.github.io/survey/](https://scene-graph.github.io/survey/)
3. `scene-graph/Awesome-Scene-Graph-Generation`. *Curated Scene Graph Generation Paper List (GitHub)*. [https://github.com/scene-graph/Awesome-Scene-Graph-Generation](https://github.com/scene-graph/Awesome-Scene-Graph-Generation)
4. `scene-graph/OmniSG`. *Omni-modal Scene Graph Parser (GitHub, MIT License)*. [https://github.com/scene-graph/OmniSG](https://github.com/scene-graph/OmniSG)


