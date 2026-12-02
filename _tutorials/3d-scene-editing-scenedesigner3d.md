---
layout: article-sky
article_variant: research-review
lang: en
title: "3D Scene Editing via Agentic Evolution: SceneDesigner3D Architecture and Benchmarks"
seo_title: "3D Scene Editing: SceneDesigner3D Architecture & Benchmarks"
description: "3D scene editing with SceneDesigner3D: how ShinkaEvolve, MAP-Elites, and 9 geometric checks lift diversity to 0.80 at $10/scene, plus VLM ablations."
keywords: "3D scene editing, indoor scene, 3D scene, SceneDesigner3D, 3D indoor scene rearrangement, MAP-Elites, ShinkaEvolve"
tags: [3d-scene-editing, scenedesigner3d, indoor-scene, evolutionary-search, vlm-agents]
categories: [frontier-research]
permalink: /tutorials/3d-scene-editing-scenedesigner3d/
thumbnail: "/images/3d-scene-editing-scenedesigner3d/cover.png"
og_image: "/images/3d-scene-editing-scenedesigner3d/cover.png"
date: 2026-12-02
last_modified_at: 2026-12-02
author_name: "AgentsPulse Editorial Team"
cover_alt: "Side-by-side 3D indoor scene editing outputs for a social couch-gaming lounge prompt: Opus-Agent generates three nearly identical layouts while SceneDesigner3D produces three distinct room arrangements"
cover_width: 1600
cover_height: 621
zoomable_images: true
review_eyebrow: "Architecture & benchmark review"
research_scope: "SceneDesigner3D arXiv preprint (arXiv:2611.34783v1, November 25, 2026, including Sections 6–7 supplementary tables and implementation details) and official TUM project page (cy94.github.io/scenedesigner3d), verified December 2, 2026"
scope_note: "We did not run SceneDesigner3D ourselves because the official repository is still marked Coming Soon as of December 2, 2026. All benchmark scores, user-study counts, ablations, and budget figures come directly from Yeshwanth and Dai (Technical University of Munich)."
dek: "Single-pass VLM agents struggle with 3D scene editing when a prompt demands room-wide rethinking: run Claude Opus 5.5 three times on the same indoor scene and it returns nearly identical local tweaks (diversity 0.18–0.28). SceneDesigner3D treats rearrangement as an evolving Python program with hard geometry checks and a MAP-Elites archive, pushing scene-graph diversity to 0.74–0.80 and computed design scores up 15.2%—at a cost of $10 and 24 minutes per room, with much smaller gains (+2.1%) on independent VLM design ratings."
key_takeaways:
  - "SceneDesigner3D evolves a Python rearrange(scene, prompt) function across 4 ShinkaEvolve islands and a MAP-Elites archive rather than predicting raw 3D coordinates in one shot."
  - "On SAGE-10k (33 scenes), it beats six Claude Opus 5.5 baselines by 5.1% on Prompt Adherence (6.64 vs LayoutVLM's 6.32) and 15.2% on Computed Principles (0.76 vs Opus-Agent's 0.66), while tripling layout diversity over Opus-Agent (0.80 vs 0.23)."
  - "Independent VLM Design Principles (averaged across held-out Qwen3-VL-32B and Gemma 4 31B) improve by only 0.12 to 0.15 points over Opus-Agent across SAGE, SAGE-Opus, and SceneSmith (+2.1% on SAGE)."
  - "Each scene consumes a $10 budget (~35 proposals in 24 minutes), plus another $5 for optional Dijkstra move planning; baselines were evaluated across three independent runs rather than matched at $10."
  - "Swapping Opus 5.5 for open-weight 27B–35B VLMs lowers prompt adherence from 7.37 to 5.93–6.73 on the 15-scene ablation set, yet diversity stays at 0.67–0.72—still well above single-pass Opus-Agent."
article_toc:
  - id: "evolutionary-3d-scene-editing-loop"
    label: "Evolutionary 3D Editing Loop"
  - id: "scenedesigner3d-vs-baselines-benchmarks"
    label: "SAGE & SceneSmith Benchmarks"
  - id: "scenedesigner3d-ablation-components"
    label: "What Drives the Gains"
  - id: "scenedesigner3d-vlm-model-cost"
    label: "Model Swaps & $10 Cost"
  - id: "indoor-scene-rearrangement-planning"
    label: "Physical Move Planning"
  - id: "scenedesigner3d-evaluation-limits"
    label: "Limits & Open Questions"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/claude-opus-5-5-pricing/"
    title: "Claude Opus 5.5 Pricing"
    description: "How Opus 5.5 effort levels translate into per-task dollar cost on multi-turn agent loops."
  - url: "/tutorials/monocular-4d-reconstruction-dynmf2/"
    title: "Monocular 4D Reconstruction with DynMF2"
    description: "How structured rigid-body representations outperform unstructured neural edits in 3D/4D scenes."
  - url: "/tutorials/harnessdev-agent-harness-benchmark/"
    title: "HarnessDev Agent Harness Benchmark"
    description: "Why scaffold design and verification loops often matter more than switching the base model."
---

3D scene editing with vision-language models usually breaks down at the room level. Give a strong agent a furnished 3D indoor scene and ask it to convert a living area into a social gaming lounge or a conference check-in desk, and most pipelines—whether stylesheet generators like LayoutGPT, constraint solvers like LayoutVLM, or direct tool-using agents—nudge only the objects named in the prompt and leave the rest of the room untouched. Run Claude Opus 5.5 three times on the same SAGE-10k room and its three layouts score just 0.23 on scene-graph diversity.

In [SceneDesigner3D](https://arxiv.org/abs/2611.34783) (released November 25, 2026 by Chandan Yeshwanth and Angela Dai at Technical University of Munich), the authors reframe 3D indoor scene rearrangement as an agentic evolutionary search over executable Python programs. Spending a $10 API budget and roughly 24 minutes per room to evaluate an average of 35 proposals, the system raises scene-graph diversity to 0.74–0.80 across three synthetic benchmarks, improves computed geometric design scores by up to 15.2% (0.76 vs 0.66), and wins 77.8%–95.6% of pairwise comparisons in a 15-participant user study. Yet the headline numbers hide a split: on independent VLM Design Principles, SceneDesigner3D edges a direct Opus-Agent baseline by only 0.12 to 0.15 points on a 10-point scale, so the $10 search mainly buys structural diversity and verified room geometry while leaving single-layout VLM taste scores close to the baseline.

## 3D scene editing with evolutionary search: how SceneDesigner3D works {#evolutionary-3d-scene-editing-loop}

SceneDesigner3D turns 3D scene editing into a program-evolution loop over a single Python function, `rearrange(scene, prompt)`, that repositions and rotates existing rigid objects through a fixed scene API (`move`, `put_on`, `free_spot`, `place_near`, and `push_against_wall`). Every candidate in the population is an editable program rather than a static list of 3D coordinates, letting a VLM mutator inspect prior code, test geometry in a sandbox, and rewrite whole zones at once.

<img src="/images/3d-scene-editing-scenedesigner3d/scenedesigner3d-evolution-loop.jpg" alt="SceneDesigner3D architecture diagram showing input scene and prompt decomposition into requirements, design seeds, and object cards, feeding a ShinkaEvolve population and MAP-Elites archive mutated by a VLM writing Python rearrange programs with validity checks and dual VLM plus geometric fitness scoring" width="1800" height="434" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*SceneDesigner3D's evolutionary loop: prompt requirements, design seeds, and object cards seed an island population whose Python `rearrange()` programs are mutated by a VLM, filtered for physical validity, scored by both VLM and geometric evaluators, and stored in a MAP-Elites archive. Source: [Yeshwanth & Dai, arXiv:2611.34783](https://arxiv.org/abs/2611.34783) (Figure 2).*

Before evolution starts, the pipeline prepares three shared inputs:

1. **Verifiable prompt requirements**: An LLM decomposes the user prompt into 4–6 atomic requirements so the evaluator can grade each constraint separately instead of giving one holistic score.
2. **Design seeds ($K = 8$)**: A single LLM call proposes eight high-level room concepts that place large furniture pieces in distinct zones, seeding $M = 4$ independent evolutionary islands adapted from ShinkaEvolve (itself building on [AlphaEvolve](https://arxiv.org/abs/2506.13131) and related [self-evolving agent architectures](/tutorials/self-evolving-agents-review-en/)).
3. **VLM object cards**: `Qwen3-VL-32B-Instruct` reads multiview renders of every asset in the 3D scene and writes a compact card covering appearance, material, and function, so the mutator knows what a chair or sideboard looks like without re-inspecting raw meshes every turn.

### Multi-mode VLM mutation and hard physical validity checks {#scenedesigner3d-mutation-validity}

In each iteration, parent selection follows ShinkaEvolve's sigmoid-weighted sampling rule ($\lambda = 10$), balancing high fitness against parents with fewer children. The VLM mutator—Claude Opus 5.5 running inside an isolated workspace with file and shell tools, top-down labeled plans, parent renders, and a local collision/metric test script—operates in one of three regimes:

- **Seed and Refine**: Seed initialization runs at low effort for up to 12 turns. Whenever the selected parent sits in the top three by fitness, the mutator enters **Refine** (low effort, no thinking, 8 turns) to fix the weakest requirement or design principle locally.
- **Explore**: Non-top parents pick from six explicit exploration moves—re-seeding, moving large anchors, moving previously untouched objects, relocating 1–2 large objects into unoccupied zones, swapping two large pieces, or crossing over the parent program with an inspiration program drawn from another island (low effort, no thinking, 8 turns). The agent sees success counts for each option, and any sub-strategy that fails twice on the same parent is locked out.
- **Scheduled Redesign**: At exponentially spaced intervals after the seed phase—the 1st, 3rd, and 7th evaluations ($2^j - 1$)—the loop forces a **Redesign** (medium effort with thinking, 10 turns) that discards prior coordinates, follows the least-used design seed, and must move at least 70% of movable floor objects, followed by medium-effort **Redesign-Refinements** (8 turns).

Before any layout costs a VLM judge call, a deterministic validity gate rejects invalid or near-duplicate proposals across seven checks: moving fixed fixtures, going out of bounds, increasing bounding-box overlap by more than $0.006\text{ m}^3$ (or 1 cm voxel mesh overlap by more than $0.0005\text{ m}^3$) beyond the input, shifting a supported object's center off its support, placing an object taller than 0.25 m in front of a door, placing an object taller than 1.3 m within 0.4 m of a window, or disconnecting doors that were originally connected. Supported small objects automatically travel with the surface underneath them.

### Dual VLM + geometric fitness and MAP-Elites archiving {#scenedesigner3d-fitness-map-elites}

Valid layouts are rendered from fixed viewpoints and scored along three axes combined into one geometric-mean fitness:

$$F = \sqrt[3]{F_{\mathrm{rel}} \cdot F_{\mathrm{abs}} \cdot F_{\mathrm{code}}}$$

Because the product is a cube root, every factor has to clear a high bar: a layout that looks appealing to a VLM while blocking walkways—or maximizes geometric clearance while ignoring the prompt—loses fitness immediately.

- **Relative and absolute VLM judging ($F_{\mathrm{rel}}, F_{\mathrm{abs}}$)**: A tool-free Claude Opus 5.5 judge inspects two $1280 \times 720$ renders each of the parent and child plus a labeled top-down plan. It grades each prompt requirement and each of **10 abstract interior-design principles** (zoning, floating and anchoring, architectural alignment, balance and proportion, emphasis, composition, comfort, harmony and contrast, function, and order) on both a 5-point relative preference $q \in \{-2,\dots,2\}$ ($\alpha = 0.1$, initialized at 1, floored at 0.2) and a 0–10 absolute scale. Principle scores aggregate via a soft minimum (mean minus half the standard deviation) to penalize single glaring flaws.
- **9 computed geometric principles ($F_{\mathrm{code}} \in [0,1]$)**: Deterministic geometry code scores **circulation** (paths $\ge 0.6\text{ m}$, full score at $0.9\text{ m}$), **zoning**, **conversation** (seating angled within $45^\circ$ of group center and $\le 3.2\text{ m}$ apart), **focal point** (largest seat within $30^\circ$ of TV or whiteboard), **clearance** ($0.75\text{ m}$ behind chairs, $0.8\text{ m}$ before storage, $0.3\text{–}0.5\text{ m}$ to coffee tables), **wall alignment** (tall items $>1.2\text{ m}$ within $0.15\text{ m}$ of a wall, furniture aligned within $5^\circ$, seats never facing walls), **windows** (no $>1\text{ m}$ object within $0.6\text{ m}$), **clutter** (floor density $<0.3/\text{m}^2$, tabletop $\le 6/\text{m}^2$), and **visual balance** (weight balanced across room axes, mirror symmetry within $0.35\text{ m}$, largest empty floor square $\le 20\%$).
- **MAP-Elites structural archive**: Adapting [MAP-Elites](https://arxiv.org/abs/1504.04909), archive cells partition the room by which floor quadrants hold the anchor objects (the two largest movable floor items, prompt-mentioned objects $\ge 0.4\text{ m}^2$, and other large items $\ge 0.6\text{ m}^2$). Opening a new cell adds a $+0.03$ parent-sampling bonus; beating a cell's incumbent adds $+0.01$. That mechanism is what prevents the search from collapsing onto minor variations of a single floorplan.

## SceneDesigner3D benchmarks vs LayoutGPT, LayoutVLM, and Opus-Agent {#scenedesigner3d-vs-baselines-benchmarks}

Across 89 synthetic indoor scenes from [SAGE-10k](https://research.nvidia.com/labs/cosmos-lab/sage/) (33 scenes), SAGE-Opus (31 scenes regenerated with Opus 5.5), and [SceneSmith](https://scenesmith.github.io/) (25 scenes), SceneDesigner3D posts its largest margins in layout diversity (0.74–0.80 vs 0.06–0.39) and computed geometric principles (+15.2% on SAGE), while gains on independent VLM Prompt Adherence (+5.1%) and VLM Design Principles (+2.1%) are noticeably tighter.

All six baselines—LayoutGPT, LayoutVLM, ScanEdit, Edit-As-Act, SceneAssistant, and a direct tool-using Opus-Agent given the same instructions and design principles—were run on Claude Opus 5.5 for model parity, with three independent runs per baseline used to measure pairwise scene-graph diversity against SceneDesigner3D's top-3 proposals. Final PA and DP ratings come from two held-out VLM judges not used during evolution: `Qwen3-VL-32B-Instruct` and `Gemma 4 31B Instruct` (0–10 scale, averaged).

| Dataset | Method | PA (0–10) | DP (0–10) | Circulation | Focal | Clutter | CP (0–1) | Diversity |
|---|---|---|---|---|---|---|---|---|
| **SAGE** (33) | LayoutGPT | 6.20 | 7.06 | 0.57 | 0.64 | 0.56 | 0.64 | 0.39 |
| | LayoutVLM | 6.32 | 6.73 | 0.50 | 0.54 | 0.54 | 0.63 | 0.36 |
| | ScanEdit | 4.94 | 6.44 | 0.44 | 0.67 | 0.55 | 0.61 | 0.24 |
| | Edit-As-Act | 4.39 | 5.98 | 0.56 | 0.63 | 0.53 | 0.60 | 0.23 |
| | SceneAssistant | 4.94 | 6.64 | 0.55 | 0.63 | 0.55 | 0.64 | 0.07 |
| | Opus-Agent | 6.06 | 7.16 | 0.62 | 0.64 | 0.55 | 0.66 | 0.23 |
| | **SceneDesigner3D** | **6.64** | **7.31** | **0.81** | **0.96** | **0.65** | **0.76** | **0.80** |
| **SAGE-Opus** (31) | LayoutGPT | 6.16 | 7.31 | 0.68 | 0.65 | 0.73 | 0.70 | 0.27 |
| | LayoutVLM | 6.34 | 6.69 | 0.62 | 0.65 | 0.54 | 0.66 | 0.34 |
| | ScanEdit | 5.11 | 6.72 | 0.49 | 0.69 | 0.76 | 0.66 | 0.25 |
| | Edit-As-Act | 4.53 | 6.43 | 0.63 | 0.56 | 0.73 | 0.68 | 0.19 |
| | SceneAssistant | 5.44 | 7.15 | 0.63 | 0.65 | 0.73 | 0.67 | 0.06 |
| | Opus-Agent | 6.34 | 7.34 | 0.70 | 0.66 | 0.74 | 0.71 | 0.18 |
| | **SceneDesigner3D** | **6.55** | **7.46** | **0.78** | **0.94** | **0.81** | **0.78** | **0.77** |
| **SceneSmith** (25) | LayoutGPT | 7.32 | 7.75 | 0.93 | 0.42 | 0.76 | 0.66 | 0.22 |
| | LayoutVLM | 7.08 | 7.54 | 0.93 | 0.43 | 0.72 | 0.65 | 0.29 |
| | ScanEdit | 5.54 | 7.08 | 0.90 | 0.42 | 0.74 | 0.66 | 0.20 |
| | Edit-As-Act | 5.04 | 6.93 | 0.86 | 0.59 | 0.76 | 0.64 | 0.17 |
| | SceneAssistant | 6.74 | 7.60 | 0.94 | 0.56 | 0.77 | 0.67 | 0.14 |
| | Opus-Agent | 7.06 | 7.78 | 0.90 | 0.76 | 0.76 | 0.66 | 0.28 |
| | **SceneDesigner3D** | **7.48** | **7.90** | **0.98** | **0.92** | **0.80** | **0.74** | **0.74** |

*Table 1 from [Yeshwanth & Dai (2026)](https://arxiv.org/abs/2611.34783). All methods run Claude Opus 5.5; PA and DP are averaged across held-out Qwen3-VL-32B-Instruct and Gemma 4 31B Instruct.*

Two details in Table 1 deserve close attention. First, the computed geometric score (CP) is part of SceneDesigner3D's own fitness objective during search—so beating Opus-Agent by 15.2% on SAGE CP (and pushing focal-point alignment to 0.92–0.96) directly confirms that evolutionary search optimizes the exact geometry signals fed into the loop; it measures loop adherence more than unconstrained aesthetic taste. Second, on independent VLM Design Principles (DP), SceneDesigner3D leads Opus-Agent by only +0.15 on SAGE (7.31 vs 7.16), +0.12 on SAGE-Opus (7.46 vs 7.34), and +0.12 on SceneSmith (7.90 vs 7.78).

<img src="/images/3d-scene-editing-scenedesigner3d/vlm-judge-agreement.png" alt="Line charts comparing Qwen3-VL-32B and Gemma 4 31B prompt adherence and design principle scores across seven 3D scene editing methods on SAGE, SAGE-Opus, and SceneSmith, with Kendall rank correlations tau from 0.71 to 0.90" width="1600" height="831" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Held-out VLM judge agreement across SAGE, SAGE-Opus, and SceneSmith. Gemma 4 31B scores stricter than Qwen3-VL-32B, yet both preserve method rankings ($\tau = 0.71\text{–}0.88$ for PA, $\tau = 0.81\text{–}0.90$ for DP). Source: [Yeshwanth & Dai, arXiv:2611.34783](https://arxiv.org/abs/2611.34783) (Figure 4).*

The human perceptual study widens that small VLM gap. Across 15 participants evaluating 18 pairwise comparisons and 21 scenes on a 1–5 scale, humans preferred SceneDesigner3D over every baseline by wide margins—including 95.6% (PA) and 88.9% (DP) over Opus-Agent—and rated it 4.29 / 4.27 versus LayoutVLM's 3.60 / 3.60 and Opus-Agent's 3.38 / 3.29. Three-run variance checks on the held-out VLM judges stayed within $\pm 0.05$ standard deviation (SceneDesigner3D PA $7.41 \pm 0.05$, DP $7.67 \pm 0.03$ vs Opus-Agent $7.19 \pm 0.04$, $7.50 \pm 0.02$).

| Method | Human Pairwise Preference for SceneDesigner3D (PA %) | Human Pairwise Preference for SceneDesigner3D (DP %) | Mean Human PA (1–5) | Mean Human DP (1–5) |
|---|---|---|---|---|
| LayoutGPT | 88.9% | 91.1% | 2.69 | 2.58 |
| LayoutVLM | 88.9% | 93.3% | 3.60 | 3.60 |
| ScanEdit | 95.6% | 84.4% | 2.24 | 2.24 |
| Edit-As-Act | 91.1% | 95.6% | 1.76 | 1.78 |
| SceneAssistant | 80.0% | 77.8% | 3.00 | 2.76 |
| Opus-Agent | 95.6% | 88.9% | 3.38 | 3.29 |
| **SceneDesigner3D** | — | — | **4.29** | **4.27** |

*Perceptual study (Table 2, $n = 15$ participants across SAGE, SAGE-Opus, and SceneSmith).*

## SceneDesigner3D ablation study: which components drive diversity and geometry {#scenedesigner3d-ablation-components}

In the authors' 15-scene SAGE ablation, removing the nine computed geometric principles causes the largest collapse in room usability (CP drops from 0.75 to 0.65, with focal-point alignment plunging from 0.91 to 0.61), while removing the evolutionary loop or scheduled refine-and-redesign strategies causes the steepest drop in diversity (0.80 down to 0.61 and 0.64).

| Variant (15 SAGE scenes) | PA (0–10) | DP (0–10) | Circulation | Focal | Clutter | CP (0–1) | Diversity |
|---|---|---|---|---|---|---|---|
| **Full model (SceneDesigner3D)** | **7.37** | **7.65** | 0.74 | 0.91 | 0.64 | **0.75** | **0.80** |
| w/o numeric principles | 7.13 | 7.41 | 0.62 | 0.61 | 0.51 | 0.65 | 0.71 |
| w/o abstract principles | 7.23 | 7.55 | **0.75** | 0.87 | 0.56 | 0.72 | 0.75 |
| w/o evolution (one-shot multi-design) | 7.23 | 7.45 | 0.67 | **1.00** | 0.55 | 0.69 | 0.61 |
| w/o refine + redesign | **7.37** | 7.41 | 0.71 | 0.92 | 0.58 | 0.71 | 0.64 |
| w/o agentic mutation (single VLM turn) | 7.10 | 7.48 | 0.70 | 0.93 | 0.61 | 0.70 | 0.68 |
| w/o MAP-Elites archive | 7.00 | 7.44 | 0.68 | 0.94 | 0.61 | 0.73 | 0.79 |
| w/o population & archive (greedy) | 7.23 | 7.49 | 0.72 | 0.92 | **0.66** | 0.73 | 0.75 |

*Component ablations on 15 SAGE scenes (Table 3, Yeshwanth & Dai, 2026).*

The table exposes three practical lessons for anyone building agentic 3D editing scaffolds, echoing patterns seen in broader [agent harness benchmarks](/tutorials/harnessdev-agent-harness-benchmark/):

- **Numeric geometry beats VLM prose for spatial hygiene**: Dropping the 10 abstract VLM principles barely moves Circulation (0.74 to 0.75) and nudges CP from 0.75 to 0.72. Dropping the 9 numeric geometric checks drags down every single metric—including VLM-judged Prompt Adherence (7.37 to 7.13) and Design Principles (7.65 to 7.41)—because exact meter-and-degree feedback stops the mutator from drifting into subtly cluttered or misaligned layouts.
- **Multi-turn sandbox debugging matters more than one extra prompt**: Collapsing the multi-turn agentic mutator into a single VLM turn drops PA from 7.37 to 7.10, CP from 0.75 to 0.70, and Diversity from 0.80 to 0.68. Letting the agent run its own collision and metric tests before submitting saves wasted evaluation steps.
- **MAP-Elites lifts quality alongside variety**: Removing the MAP-Elites archive while keeping seeds and redesigns barely changes Diversity (0.80 to 0.79), yet causes the sharpest drop in Prompt Adherence (7.37 to 7.00). Retaining high-scoring layouts from distinct anchor quadrants gives the mutator better stepping stones when a local optimum stalls.

## SceneDesigner3D VLM ablation and $10 cost per room {#scenedesigner3d-vlm-model-cost}

Running SceneDesigner3D with Claude Opus 5.5 costs $10 and roughly 24 minutes per indoor scene (averaging 35 evaluated proposals), and swapping the mutator to smaller commercial or open-weight VLMs trades prompt adherence down from 7.37 to 5.93–7.20 while preserving most of the diversity advantage (0.66–0.73).

On the same 15-scene SAGE ablation subset, the authors replaced Claude Opus 5.5 in the mutation step with two smaller Anthropic tiers (`Sonnet 5.5`, `Haiku 5.5`) and three 27B–35B open-weight VLMs (`MiniCPM-V-4.7-35B-A3B`, `Qwen3.8-27B`, and `Muse-Glimmer-30B`):

| Mutation VLM (15 SAGE scenes) | PA (0–10) | DP (0–10) | Circulation | Focal | Clutter | CP (0–1) | Diversity |
|---|---|---|---|---|---|---|---|
| **Claude Opus 5.5 (Full)** | **7.37** | **7.65** | **0.74** | 0.90 | **0.64** | **0.75** | **0.80** |
| Claude Sonnet 5.5 | 7.20 | 7.31 | 0.60 | **0.99** | 0.52 | 0.69 | 0.73 |
| MiniCPM-V-4.7-35B-A3B (open-weight) | 6.73 | 7.08 | 0.67 | 0.92 | 0.54 | 0.67 | 0.70 |
| Claude Haiku 5.5 | 6.70 | 6.99 | 0.60 | 0.89 | 0.51 | 0.67 | 0.66 |
| Qwen3.8-27B (open-weight) | 6.23 | 6.86 | 0.54 | 0.76 | 0.50 | 0.64 | 0.72 |
| Muse-Glimmer-30B (open-weight) | 5.93 | 6.69 | 0.61 | 0.80 | 0.56 | 0.65 | 0.67 |

*Mutation-step VLM swap ablation on 15 SAGE scenes (Table 5, Yeshwanth & Dai, 2026). Note: Table 5 lists Full model focal score as 0.90 versus 0.91 in Table 3 due to independent evaluation runs.*

Two operational takeaways follow from Table 5. First, `MiniCPM-V-4.7-35B-A3B` edges `Claude Haiku 5.5` across every column (PA 6.73 vs 6.70, DP 7.08 vs 6.99, Diversity 0.70 vs 0.66), showing that mid-sized open-weight VLMs can drive the evolutionary loop when frontier API budgets are tight. Second, because SceneDesigner3D reserves medium-effort reasoning for scheduled Redesign passes (10 turns) and Redesign-Refinements (8 turns) while running routine Explore/Refine mutations at low effort without thinking, teams sensitive to [Claude Opus 5.5 per-task effort pricing](/tutorials/claude-opus-5-5-pricing/) should note that the paper does not report exact dollar costs per cheaper model or a cost-matched best-of-$N$ Opus-Agent baseline at $10.

## Indoor scene rearrangement planning: physically feasible move paths {#indoor-scene-rearrangement-planning}

Adding a deterministic Dijkstra move planner inside the evolutionary loop cuts blocked objects by 13.6% (0.022 to 0.019), reduces excess carrying distance by 23.1% (0.39 to 0.30), and lowers empty-handed walk overhead by 15.8% (0.57 to 0.48) compared to Opus-Agent receiving the same planner feedback—at an extra $5 search budget per scene.

<img src="/images/3d-scene-editing-scenedesigner3d/rearrangement-move-plan.jpg" alt="Four-frame indoor scene rearrangement sequence showing the input co-working lounge, two intermediate collision-free furniture move paths plotted across the floor, and the rearranged functional layout" width="1800" height="334" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Physical rearrangement planning on a co-working lounge: input room (left), multi-step collision-free furniture transfer trajectories computed on a 5 cm occupancy grid (center), and final rearranged room (right). Source: [SceneDesigner3D project page](https://cy94.github.io/scenedesigner3d/).*

Standard 3D scene editing treats furniture teleportation as free. For embodied AI or real-world interior resets—where a sofa cannot pass through a dining table to reach the opposite wall, much like motion-feasibility bottlenecks in [LLM-based robot manipulation](/tutorials/llm-based-robot-manipulation/) and [robot world-model failure analysis](/tutorials/robot-world-model-simulated-failures/)—final layout quality is useless if objects cannot physically reach their destinations.

SceneDesigner3D extends its loop by resuming evolution for an extra $5 and running a fixed floor-grid planner (5 cm cells, $15^\circ$ orientation bins) on every valid candidate. It tests multiple move orders (largest first, nearest next, dependency order), parks obstructing items temporarily in free space, and carries small tabletop items together with their supporting furniture. The planner reports blocked items, parking detours, and dependencies back to the mutator, then selects the highest move-score layout within 2% of the top aesthetic fitness:

| Method (33 SAGE scenes, move planner feedback) | Blocked Fraction ↓ | Extra Carry Distance ↓ | Walk Overhead ↓ |
|---|---|---|---|
| Opus-Agent | 0.022 | 0.39 | 0.57 |
| **SceneDesigner3D** | **0.019** | **0.30** | **0.48** |

*Rearrangement planning metrics on 33 SAGE scenes (Table 4, Yeshwanth & Dai, 2026).*

## SceneDesigner3D limits and open verification gaps {#scenedesigner3d-evaluation-limits}

SceneDesigner3D is bounded to repositioning existing rigid meshes inside synthetic rooms, has no public code release as of December 2, 2026, and leaves compute-matched baseline comparisons untested.

Before treating the paper's gains as drop-in production numbers for game studios, interior CAD tools, or [embodied world-action simulators](/tutorials/world-action-model-architecture/), note five concrete constraints documented in the paper and project page:

1. **Rigid, fixed object sets only**: The `rearrange()` API moves and rotates existing rigid objects around the vertical axis. It cannot open drawers or doors (articulated assets), deform soft furnishings, or retrieve/remove furniture when a room has too many or too few pieces for a prompt.
2. **Small-object blind spots**: The authors explicitly note that VLM visual feedback becomes unreliable on very small objects—an issue familiar across [3D and 4D rigid-object pipelines](/tutorials/monocular-4d-reconstruction-dynmf2/) where multi-view renders lose fine detail.
3. **Synthetic-only evaluation (89 scenes total)**: All experiments run on agent-generated scenes (33 SAGE, 31 SAGE-Opus, 25 SceneSmith) rather than messy real-world RGB-D scans with noisy meshes, irregular walls, or partial occlusions.
4. **Unequal compute budget and in-loop metric overlap**: SceneDesigner3D spends $10 and 24 minutes searching ~35 candidates per scene (and $15 with move planning), while baselines are evaluated across three independent runs without a $10 best-of-$N$ control. Meanwhile, the largest quantitative jump (+15.2% CP) is measured on the same nine geometric formulas used as fitness signals inside evolution.
5. **Code not yet released**: Although the paper states code will be made public, the [official TUM project page](https://cy94.github.io/scenedesigner3d/) lists `Code (Coming Soon)` with no repository link as of December 2, 2026, preventing independent reproduction or latency profiling.

For teams building 3D scene editing pipelines today—or exploring multi-layout tooling alongside [camera-controlled 3D/video generation](/tutorials/camera-controlled-video-generation/) and the broader [AgentsPulse research archive](/)—the most transferable piece is the **programmatic API + deterministic 7-rule validity gate + 9 geometric checks** paired with a small MAP-Elites archive. Even without a $10 Opus 5.5 search budget, forcing layouts through executable code and hard circulation, clearance, and focal metrics removes the worst VLM spatial failures while producing distinct room options.

## References {#references}

1. Chandan Yeshwanth and Angela Dai, *SceneDesigner3D: Agentic Evolutionary Search for Principled Rearrangement of 3D Indoor Scenes*, arXiv:2611.34783v1 (submitted November 25, 2026), [https://arxiv.org/abs/2611.34783](https://arxiv.org/abs/2611.34783).
2. SceneDesigner3D Official Project Page (Technical University of Munich, last updated November 27, 2026), [https://cy94.github.io/scenedesigner3d/](https://cy94.github.io/scenedesigner3d/).
3. Hongchi Xia et al., *SAGE: Scalable Agentic 3D Scene Generation for Embodied AI* (NVIDIA Cosmos Lab, CVPR 2026), [https://research.nvidia.com/labs/cosmos-lab/sage/](https://research.nvidia.com/labs/cosmos-lab/sage/).
4. Nicholas Pfaff et al., *SceneSmith: Agentic Generation of Simulation-Ready Indoor Scenes* (ICML 2026 Spotlight), [https://scenesmith.github.io/](https://scenesmith.github.io/).
5. Alexander Novikov et al., *AlphaEvolve: A Coding Agent for Scientific and Algorithmic Discovery* (arXiv:2506.13131, 2025), [https://arxiv.org/abs/2506.13131](https://arxiv.org/abs/2506.13131).
