---
layout: article-sky
article_variant: research-review
lang: en
title: "Looped Weight-Space Programming Architecture: Why 20K Written Weights Beat Gradient Descent"
seo_title: "Looped Weight-Space Programming: Architecture & Benchmarks"
description: "How looped weight-space programming builds 20K-weight looped transformers, why gradient descent scores 0%, and where FP64 and format limits hit."
keywords: "looped weight space programming, looped transformer, looped transformer architecture, looped transformers for length generalization, looped transformers explained"
tags: [weight-space-programming, looped-transformers, mechanistic-interpretability, algorithmic-reasoning]
categories: [research]
permalink: /tutorials/looped-weight-space-programming/
thumbnail: "/images/looped-weight-space-programming/cover.jpg"
og_image: "/images/looped-weight-space-programming/cover.jpg"
date: 2026-12-27
last_modified_at: 2026-12-27
author_name: "AgentsPulse Editorial Team"
cover_alt: "Two-panel comparison from MBZUAI's LoopedWSP repository: on the left, Claude asked to solve Maze-Hard directly in text hits a wall and solves 26% of test mazes; on the right, Claude writes the weights of a small looped transformer that repeats a single block and solves 100% of test mazes"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Looped Transformer Architecture & Optimization"
research_scope: "arXiv:2612.41432v1 “Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning” (Dec 24, 2026, 29 pages, Sections 1–10 and Appendices A–I) · mbzuai-oryx/LoopedWSP MIT repository (weights, prompts, runner) · mbzuai-oryx.github.io/LoopedWSP project blog, all read Dec 27, 2026"
scope_note: "Written three days after the preprint appeared. All accuracy, compute, cost, and interpretability numbers are author-reported under the evaluation protocols noted beside each table; we found no independent third-party rerun yet and did not execute the checkpoints ourselves."
dek: "MBZUAI researchers had Claude Opus 5.5 compile single algorithmic steps directly into the weights of tiny looped transformers. A 19,936-weight block solves 100% of Maze-Hard and scales to a 100,000×100,000 grid, while gradient descent on the exact same architecture scores 0% even at 1,690 PFLOPs."
key_takeaways:
  - "In looped weight-space programming, an LLM sets every weight of a weight-tied, normalization-free transformer block by closed-form formula—using exact lookup attention and two-ReLU snapping so binary states never drift across hundreds of thousands of loops."
  - "On Maze-Hard (1,000 30×30 test mazes), the written 19,936-weight transformer (922 nonzero; 928 total under a 1K cap) solves 100% in 39 minutes for $18.71 in API list-price equivalent tokens, whereas gradient descent on the identical architecture solves 0% across 111 checkpoints and up to 1,690 PFLOPs."
  - "Random-weight blending exposes why training misses the solution: mixing 0.01% random weights (λ = 10^-4) drops the written maze transformer from 100% to 0%, whereas trained HRM and TRM checkpoints tolerate a 1,000× larger perturbation (λ = 10^-2)."
  - "Checked only on inputs up to 45×45 or 6 disks, the same written block weights solve a 100,000×100,000 maze (10 billion cells, 238,791 loops in FP64) and 20-disk Tower of Hanoi (1,048,575 moves), plus 100% across eight additional algorithmic benchmarks."
  - "Known ground-truth weights expose tool blind spots and hard engineering limits: attribution patching misses 87.1% of needed maze MLP neurons (AUROC 0.56), BBEH text transformers drop from 100% to 12.5%–15% under rewording or reordering, and Sudoku-Extreme requires 2.17×10^13 operations per puzzle."
article_toc:
  - id: "looped-transformer-architecture"
    label: "Looped Architecture"
  - id: "looped-transformer-vs-gradient-descent"
    label: "Why Training Scores 0%"
  - id: "looped-weight-space-programming-benchmarks"
    label: "9-Task Benchmarks"
  - id: "looped-transformers-length-generalization"
    label: "Length Generalization"
  - id: "looped-wsp-interpretability"
    label: "Interpretability & Edits"
  - id: "looped-wsp-limits"
    label: "Limits & Fragility"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/weight-space-programming/"
    title: "What Is Weight-Space Programming? How LLMs Edit Network Weights"
    description: "MIT CSAIL's Nov 2026 Sparks of Weight-Space Programming experiments where GPT-6 Astra read, fixed, and wrote neural weights without gradients."
  - url: "/tutorials/pytorch-kl-divergence/"
    title: "PyTorch KL Divergence: Why It Goes Negative and How to Fix It"
    description: "How small floating-point and KL implementation errors distort circuit discovery and mechanistic interpretability benchmarks."
---
On Maze-Hard, Claude Opus 5.5 solves 26% of test mazes when answering in text—yet in 39 minutes and about $19 of API list-price equivalent tokens, the same model wrote 19,936 weights for a looped transformer that solves 100% of all 1,000 test mazes and scales unchanged to a 100,000×100,000 grid. Published on December 24, 2026 by Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, and Salman Khan at Mohamed bin Zayed University of Artificial Intelligence (arXiv:2612.41432, MIT-licensed weights and code in `mbzuai-oryx/LoopedWSP`), **looped weight-space programming** moves long algorithmic execution out of fragile autoregressive text tokens and into a tiny, weight-tied neural block that repeats until the algorithm converges.

When the MBZUAI team took that exact 20K-weight architecture, reset its parameters to random values, and trained it with gradient descent on the Maze-Hard training split, every run solved 0% of the test mazes—even after adding RMSNorm, rotary position encodings, curriculum training, and scaling width 16× to 1,690 PFLOPs. That 100%-versus-0% gap extends [MIT CSAIL's November 2026 weight-space programming experiments](/tutorials/weight-space-programming/) from short fixed-depth edits into arbitrarily long looped execution, giving optimization and mechanistic interpretability researchers a set of exact, open ground-truth circuits across nine benchmarks—alongside concrete evidence of where written transformers break on wording changes, precision, and compute.

## Looped weight-space programming: looped transformer architecture {#looped-transformer-architecture}

In looped weight-space programming, an LLM compiles a single deterministic state-transition step into one shared decoder-style transformer block—multi-head softmax attention followed by a ReLU MLP with all normalization layers removed—and runs that identical block `R` times per input before a linear per-token readout picks the output symbol. Because the loop count `R` grows with input size (`R = 2n` for an `n`-cell maze) while the block weights stay fixed, larger inputs simply run more passes with the same parameter count.

<img src="/images/looped-weight-space-programming/looped-block-architecture.jpg" alt="Looped weight-space programming pipeline from arXiv:2612.41432 Figure 5: left panel shows task description and example mazes feeding an LLM that writes weights analytically; center panel shows the resulting looped transformer repeating one Attention plus MLP block as a search wave spreads from the green goal dot and traces a path back from the blue start dot; right panel zooms into one parallel block pass reading four cell neighbors and updating cell states" width="1600" height="429" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 1. How looped weight-space programming turns a task brief into a weight-tied Attention+MLP block executed in parallel across all cells. Source: Elsayed et al., arXiv:2612.41432, Figure 5.*

Each transformer was built inside a single [Claude Code](/tutorials/claude-code-code-mode/) session running Claude Opus 5.5 under strict anti-leakage rules (Appendix A and B.4). The builder received a task brief, a generic task-agnostic runner (`embed → R × shared block → linear readout`), and access to the development split (capped at 20 full DEV runs, or 60 across the three PlanBench domains). Python code could only compute weights analytically by formula—no gradients, no fitting to labels, and no task logic inside the inference loop. Every candidate also had to pass a fixed-point check producing identical outputs at `R`, `2R`, and `4R` loops so it could not rely on stopping at a lucky step count; only then did a fixed script run the hidden test split once (with one disclosed rebuild on CLRS-Text strongly connected components after an initial brief misstated test graph sizes).

### Exact lookup and ReLU snapping: how looped transformers prevent drift {#exact-lookup-relu-snapping}

Trained looped transformers frequently degrade when run for more iterations than seen in training because small floating-point errors compound from loop to loop. The LLM-written blocks eliminate state drift with two analytical mechanisms shared across every benchmark (Section 2.1 and Appendix B.1):

- **Exact lookup attention.** Each token's position embedding stores integer coordinates `p_u`, their squared norm `||p_u||^2`, and a constant `1`. To read a target token at fixed offset `δ` (`q = p_c + δ`, such as one row down in a grid), an attention head expands `-s ||p_u - q||^2` into a linear dot product `(2s q, -s) · (p_u, ||p_u||^2)` (with `s = 100` in the maze model). The target scores `0` while every other integer coordinate scores at most `-100`, placing at least `1 - n e^-100` of the softmax mass on the single intended neighbor—leaving total leakage below `10^-39` on a 128×128 grid and below `4 × 10^-34` even on a 10-billion-cell grid.
- **Two-ReLU snapping.** After attention copies neighbor flags, the MLP restores every binary state bit cleanly to `0` or `1` via `τ(z) = ReLU(z) - ReLU(z - 1)`, which evaluates to exactly `0` for `z ≤ 0` and `1` for `z ≥ 1`. The builder chooses biases so true conditions land at `z ≥ 1.5` and false conditions at `z ≤ -0.5`. Any perturbation smaller than `0.5` stays inside the flat saturation band and disappears on the very next pass.

### Inside the 35-number maze residual stream {#maze-residual-stream}

The primary Maze-Hard model packs full two-phase breadth-first search into **19,936 total weights** (**922 nonzero**), four attention heads of width 8, and **86 ReLU MLP neurons** over a 35-dimensional per-cell residual stream (Section 2.3 and Appendix B.2):

| Residual Slice | Dimensions | Role Inside Each Loop |
|---|---:|---|
| Cell description (fixed) | 7 | Constant `1`, row `r`, column `c`, `r^2 + c^2`, and binary flags for `wall`, `start`, `goal` |
| Search state (rewritten) | 8 | 3 one-hot distance-mod-3 flags (`m_0, m_1, m_2`), 4 one-hot parent pointers (`↓, ←, →, ↑`), and 1 `path` flag |
| Neighbor buffer (transient) | 20 | 5 search flags copied from each of the 4 cardinal neighbors by the 4 attention heads, then zeroed by 40 cleanup MLP neurons (`ReLU(-x) - ReLU(x)`) |

Storing distance modulo 3 rather than raw integer distance is what unlocks unbounded grid scaling inside fixed binary flags: every grid step flips `(r + c)` parity, so adjacent open cells differ in distance by exactly `±1`, and `d - 1` versus `d + 1` always occupy distinct residues modulo 3 (modulo 2 would conflate them). Phase 1 spreads a visited wave from the goal at one cell per loop (6 MLP neurons); every newly visited cell sets a single parent pointer toward the first qualifying `k - 1` neighbor in dataset tie-break order `down, left, right, up` (24 neurons plus 8 reset neurons); Phase 2 traces the path back from start to goal at one cell per loop (8 neurons). Under exact arithmetic, Proposition B.1 proves this 86-neuron block outputs the exact shortest path on any solvable maze with fewer than `10^40` cells once `R ≥ 2D`.

To test parameter minimality, the authors ran five fresh sessions with strict weight caps from 40K down to 1K and zero design hints. Every session still hit 100% on Maze-Hard; the tightest build used **928 total weights (136 nonzero)**—roughly **1,900× fewer** than trained baseline LDT—by omitting position embeddings altogether and spending its first 945 loops counting token coordinates before starting the search.

<p><strong>Building with frontier reasoning models.</strong> Writing the nine transformers in this study required long, iterative agent sessions ranging from 12 minutes to nearly five hours, with most token spend coming from prompt cache reads across repeated verification rounds. Teams running similar multi-model build and verification workflows across providers can consolidate access under a single API key through a shared gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=looped-weight-space-programming"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> as an option.</p>
<p><small>Disclosure: this page contains an affiliate link. If you sign up through it, we may earn a commission at no extra cost to you.</small></p>

## Looped transformer vs gradient descent: why training scores 0% {#looped-transformer-vs-gradient-descent}

Gradient descent scores 0% on the exact same looped transformer architecture because the written algorithm sits on a razor-thin optimization peak where a 0.01% random-weight perturbation destroys accuracy and flat ReLU snapping leaves zero local gradient for attention routing. Across 111 evaluated checkpoints—including RMSNorm, 2D rotary position encodings, curriculum training from 10×10 mazes, and a 16× wider model given 1,690 PFLOPs—random-start training never solved a single Maze-Hard test grid.

<img src="/images/looped-weight-space-programming/maze-training-vs-written.jpg" alt="Line chart comparing Maze-Hard test mazes solved against wall-clock time on a log scale: the Claude-written transformer hits 100% in 39 minutes ($19 in tokens), while gradient-trained EBR (93.5%), FPRM (92.6%), Looped Flows (92.2%), TRM (91.6%), HRM (81.7%), and a standard transformer (45.8%) plateau below it, and gradient descent on the identical written architecture stays flat at 0%" width="1036" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 2. Maze-Hard solve rate versus time to obtain weights on one H200 GPU. Gradient descent on the identical 20K-weight architecture stays at 0% across all runs. Source: Elsayed et al., mbzuai-oryx/LoopedWSP (MIT license).*

To verify that training was not merely under-resourced, the authors ran the 16× wider variant for 90,300 AdamW updates totaling **1,690 PFLOPs**—more compute than strong trained baselines EBR (1,160 PFLOPs) and LDT (1,300 PFLOPs)—and also tested 12-hour single-GPU runs (roughly 50,000 updates) with fixed written position embeddings and with 2D RoPE (Appendix E). Loss flattened around 11,000 updates with 87% cell-level accuracy, the trivial baseline achieved by copying the input maze without marking a path.

A three-level single-loop distillation ladder pinpoints where optimization breaks (Section 4 and Appendix Table 7). Student models of the exact same architecture were trained directly on the written model's per-loop hidden-state transitions `h_t → h_{t+1}`—skipping final-answer supervision altogether—and evaluated over 1,800 loops with per-loop value rounding:

| Distillation Ladder Level (Maze-Hard, 3 seeds) | Changed Cells Right (1 loop) | Test Mazes Solved (with rounding) | Test Mazes Solved (no rounding) |
|---|---:|---:|---:|
| 1. All weights initialized randomly (100k updates) | 88%–99% | **0%** | 0% |
| 2. Written `W_Q, W_K` given; train `W_V, W_O` + MLP | 99.5% ± 0.2% | **45.4% ± 9.9%** | 0% |
| 3. All attention weights given; train MLP only | 100% | **97.7% ± 2.1%** | 0% |
| All weights written analytically (LoopedWSP) | 100% | **100%** | **100%** |

*Source: Elsayed et al., arXiv:2612.41432, Figure 6 and Table 7.*

Two mechanics stand out in that ladder. First, even when a from-scratch student learns 88%–99% of single-step cell updates, it still fails to learn exact neighbor lookup in attention; without exact routing, errors compound across 1,800 loops to 0% end-to-end accuracy. Even on Level 3, where every attention matrix is handed to the student, removing per-loop rounding drops accuracy from 97.7% back to 0%, showing that gradient-trained MLPs do not spontaneously discover clean saturation margins. Second, the bottleneck shifts by task: repeating the ladder on the three-layer graph search transformer (Appendix Table 8), giving the student 100% of the written attention weights still yielded 0% across all three seeds until the MLPs of layers 1 and 2 were also fixed. Just as specialized attention routing governs physical control in [world action model attention heads](/tutorials/world-action-model-architecture/), exact cross-token routing is the hardest piece for gradient descent to assemble from scratch.

<img src="/images/looped-weight-space-programming/narrow-peak-perturbation.jpg" alt="Perturbation sensitivity plot from arXiv:2612.41432 Figure 8 showing Maze-Hard test accuracy as a random weight share lambda is blended into model parameters: the written transformer drops from 100% at lambda=10^-5 to 0% at lambda=10^-4, whereas trained TRM and HRM checkpoints hold steady up to lambda=10^-2—a 1,000x wider tolerance band—before dropping to 0% at lambda=0.3" width="1059" height="608" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 3. Weight-space sharpness: blending `W = (1 − λ)W_written + λW_random` breaks the written model at `λ = 10^-4` (0.01%), while trained TRM and HRM survive 1,000× larger noise. Source: Elsayed et al., arXiv:2612.41432, Figure 8.*

Weight interpolation explains why even warm-started optimization walks off the solution. Mixing just `0.01%` random weights (`λ = 10^-4`) collapses the written maze model from 100% to 0%, driven almost entirely by the weights that write back into the residual stream—especially the three position coordinates (blending `W_Q/W_K` alone still holds 100% at `λ = 10^-3`, and blending read-side weights holds at `10^-4`). Trained HRM and TRM checkpoints, by contrast, survive up to `λ = 10^-2` (1,000× wider) and hit 0% only at `λ = 0.3`. Even starting gradient descent *directly on the exact written weights* degrades performance: because the analytical readout separates the winning symbol by a margin of 1, cross-entropy sits at 0.86 and keeps pushing parameters off the peak. Scaling the readout by 20× drives last-group cross-entropy down to `7.5 × 10^-9`, which lets plain SGD (`1e-5`) hold 100% for 1,000 updates—yet AdamW (`1e-5`) normalizes gradients by their running magnitude, takes a full-sized first step anyway, drops to 0% within 10 updates, and diverges to non-finite loss by update 260 (Appendix E).

## Looped weight-space programming benchmarks across nine tasks {#looped-weight-space-programming-benchmarks}

Across nine algorithmic reasoning suites—Maze-Hard, Sudoku-Extreme, Tower of Hanoi, GraphWalks, BIG-Bench Hard (BBH), BIG-Bench Extra Hard (BBEH), CLRS-Text, PlanBench, and SATLIB—Claude Opus 5.5 wrote looped transformers that scored **100%** on every evaluated test split at an API list-price equivalent of **$1.19 to $37.06** per benchmark.

| Benchmark / Task | Written Transformer (Nonzero / Total Weights) | Build Time & List-Price Equiv. | Written Score | Strongest Trained Baseline | Strongest LLM in Text |
|---|---|---|---:|---:|---:|
| **Maze-Hard** (1,000 30×30) | 922 / 19,936 (928 cap build: 136 / 928) | 39 min · $18.71 (3 DEV runs) | **100%** | LDT 99.8% (1.8M) · EBR 93.5% · TRM 91.6% | GPT-6.2 Sol 94% · Opus 5.5 26% (50 max) |
| **Sudoku-Extreme** (141,040 run) | 17,014 / 2.97M | 2 h 22 min · $3.16 (1 DEV run) | **100%** | CRAM 99.996%* · LDT 99.988%* · EBR 99.6% | GPT-6 Astra 68% · Opus 5.5 54% (50 items) |
| **GraphWalks** (200 prompts, 256K–1M tok) | 7,777 / 8.33M | 1 h 57 min · $4.35 (2 DEV runs) | **100.0% F1** | — (context up to 1.75M chars) | Gemini 4 Carbon 96.2% · Opus 5.5 66.8% |
| **Tower of Hanoi** (up to 20 disks) | 3,686 / 427,654 | 27 min · $4.98 | **100%** | All 8 trained models 0% (7–12 disks) | Opus 5.5 / GPT-6.2 Sol 100% (≤12); 0% at ≥13 |
| **BBH** (Boolean Expr. / Dyck) | 6,756 / 183,856 · 8,491 / 58,695 | 50 min · $6.38 (3 DEV runs) | **100% / 100%** | HRM / Std / Looped 100% / 100% | Opus 5.5 / GPT-6.2 Sol 100% / 100% |
| **BBEH** (Web of Lies / Shuffled Obj.) | 44,550 / 10.90M · 40,316 / 6.66M | 3 h 14 min · $37.06 (4 DEV runs) | **100% / 100%** | 8.9% / 16.1% (best trained GD) | Opus 5.5 100% / 58% · GPT-5.4 96% / 74% |
| **CLRS-Text** (SCC / LCS) | 40,061 / 9.79M · 334,313 / 833,752 | 1 h 43 m ($1.97) · 12 m ($1.19) | **100% / 100%** | Looped 29.2% / 22.2% (1.7M) | Opus 5.5 96% / 92% · GPT-6.2 Sol 80% / 92% |
| **PlanBench** (3 domains) | 482K–494K nonzero (8.65M–33.61M) | 4 h 47 min · $7.94 (4 DEV runs) | **100%** | Looped 67.1% · Std 65.6% | Opus 5.5 / GPT-5.4 / GPT-6.2 Sol 100% |
| **SATLIB** (3 random 3-SAT sets) | 27,228 / 1.65M | 4 h 12 min · $11.08 (4 DEV runs) | **100%** | NeuroSAT 89.4–98.4%; others 33.3% | GPT-6.2 Sol 87.7% · Opus 5.5 87.3% |

*Source: Elsayed et al., arXiv:2612.41432, Tables 1, 4, 5, 12–17. Build costs are Claude Opus 5.5 API list-price equivalents ($4/M input, $20/M output, $0.20/M cache read, $5/M cache write); actual builds ran under a Claude subscription. \*CRAM (412,786 test items, energy model) and LDT (422,786 full test set) scores come from their published papers; written Sudoku ran an unbroken prefix of 141,040 test puzzles before stopping with zero errors. API LLM rows cover 50 sampled test items per task (standard error up to ±7 pp at 50%).*

The cost profile reframes how teams think about [cost per successful task in coding and reasoning agents](/tutorials/coding-agents-finops-cost-per-successful-task/). Executing Maze-Hard directly in text costs **$0.29 per maze** with Claude Opus 5.5 (26% accuracy, rising to at most 50% even when given the full BFS procedure and asked for path-only output, where the median first mistake lands one-third of the way along the path) and **$0.09 per maze** with GPT-6.2 Sol (94% accuracy). Writing the maze transformer once costs **$18.71** in list-price tokens—roughly 65 Claude Opus 5.5 text queries or 200 GPT-6.2 Sol queries—and every subsequent maze runs locally in NumPy or PyTorch with zero API calls, using `2.2 × 10^11` operations per 30×30 grid (14× fewer operations than HRM and 17× fewer than TRM). On SATLIB, where Claude Opus 5.5 missed 9 of 50 unsatisfiable formulas after emitting a median of **88,309 output tokens** per failed item, the written backtracking solver reached 100% within 808 of its 1,224 allocated loops.

Compared with [MIT CSAIL's earlier weight-space programming study](/tutorials/weight-space-programming/), where GPT-6 Astra edited a fraction of existing parameters or hand-wrote small fixed-depth MLPs for short control tasks, MBZUAI's looped protocol solves tasks that require hundreds to millions of sequential state transitions—such as parallel constraint propagation plus stack-based guess-and-backtrack on Sudoku-Extreme (using up to 16 of 24 saved grids and 14,904 loops) or 400-loop breadth-first search over 1-million-token GraphWalks prompts. On benchmarks where frontier LLMs already hit 100% (BBH, PlanBench), the written blocks trade generality for deterministic execution, tiny active parameter counts, and near-zero marginal inference cost.

## Looped transformers for length generalization: 100,000×100,000 mazes to 20-disk Hanoi {#looped-transformers-length-generalization}

Looped transformers written by formula generalize far outside their checking range because repeating one invariant update rule with snapped binary states never overthinks or drifts as input dimensions expand. Checked only on grids up to 45×45, the same 19,936-weight maze block solved generated mazes up to **100,000×100,000** (10 billion cells, 119,395-step shortest path, 238,791 loops), whereas released HRM, TRM, and EBR checkpoints trained on 30×30 grids dropped to **0%** from 60×60 through 512×512.

| Maze Side Length | Cells | Shortest Path Length | Written Exact Match | Runtime (96 GB GPU) | Peak Memory | Trained HRM / TRM / EBR |
|---:|---:|---:|---:|---:|---:|---:|
| 60 × 60 | 3,600 | 218–239 | 30 / 30 (100%) | 0.7 s | 0.04 GiB | 0% / 0% / 0% |
| 512 × 512 | 262,144 | 1,868–1,892 | 3 / 3 (100%) | 13 s | 0.5 GiB | 0% / 0% / 0% (226–5,358 s) |
| 1,024 × 1,024 | 1.05M | 3,793–4,400 | 3 / 3 (100%) | 140 s | 1.9 GiB | 0% / 0% / OOM |
| 4,096 × 4,096 | 16.78M | 15,988 | 1 / 1 (100%) | 5.1 h | 13.6 GiB | — |
| 10,000 × 10,000 | 100M | 18,167 | 1 / 1 (100%) | 23 min* | 5.0 GiB | — |
| **100,000 × 100,000** | **10B** | **119,395** | **1 / 1 (100%)** | **82 min*** | **23.5 GiB** | — |

*Source: Elsayed et al., arXiv:2612.41432, Table 6 and Appendix D. Extending beyond 128×128 expands the position embedding table by the exact same closed-form formula and switches from FP32 to FP64. \*From side 10,000 onward, runtime drops below the 4,096 run because the runner uses two mathematically equivalent inference shortcuts: restricting attention to each cell's 5×5 neighborhood (outside weight is below `e^-400`) and recomputing only cells whose neighborhood changed on the prior loop (verified cell-for-cell identical against full attention across 27 mazes from side 30 to 4,096).*

The same zero-degradation pattern held across four controlled length-extrapolation benchmarks (Section 5 and Appendix Tables 9–11):

<img src="/images/looped-weight-space-programming/length-generalization-hanoi.jpg" alt="Tower of Hanoi accuracy plot from 1 to 20 disks: the Claude-written transformer (3,686 nonzero weights) stays flat at 100% from 1 to 20 disks—emitting 1,048,575 moves with zero mistakes—after being checked only up to 6 disks, whereas Claude 3.7 Sonnet (thinking) and DeepSeek-R1 drop sharply past 5 disks and hit 0% by 11 disks" width="1209" height="677" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 4. Tower of Hanoi length generalization up to 20 disks (`2^20 − 1 = 1,048,575` moves). Checked only up to 6 disks, the written block holds 100% where text-reasoning LLMs collapse or hit output ceilings. Source: Elsayed et al., mbzuai-oryx/LoopedWSP (MIT license).*

- **Tower of Hanoi and Checker Jumping.** Checked only up to 6 disks, the written Hanoi transformer (3,686 nonzero weights, 427,654 total, running in FP64) executes all **1,048,575 moves** for 20 disks with zero mistakes—whereas GPT-6.2 Sol refused at 13 and 14 disks because the move sequence exceeded its output limit, and earlier MAKER voting needed over 3 million LLM calls to reach 20 disks. On Checker Jumping, checked only up to 3 checkers per side, an 11,062-weight block solved every size through 40 per side (1,680 moves).
- **Graph search, parity, and reasoning chains.** Trained baselines (including models up to 99× larger than the 6,966-weight written graph transformer) dropped to **0%** on held-out 8–16-edge graph paths and **0.5%–4.0%** on 12–32-step reasoning chains, while the written blocks stayed at 100%. On parity (checked ≤20 bits, tested 21–128 bits), most trained models fell near the 50% guessing floor; Looped Flows held 94.1% up to 40 bits before collapsing, and a length-generalization training recipe (Fan et al., 2025) held 100% through 40 bits but fell to an average of 75% across three seeds at 128 bits (and 46% when using its test-time loop-stopping rule).

Running extra loops also never causes "overthinking." Once the BFS wave reaches the start cell and the path chain reaches the goal, every subsequent loop maps the hidden state to itself identically; even at `4×` the checked loop budget, the written maze model stays at 100% while trained DeepThinking models peak and lose previously solved grids.

## Looped weight-space programming interpretability: attribution patching vs integrated gradients {#looped-wsp-interpretability}

Because every residual coordinate and MLP neuron in a written looped transformer has a known ground-truth specification, these checkpoints serve as an exact diagnostic benchmark for mechanistic interpretability tools—and expose a sharp blind spot in gradient-based attribution patching. On the 86-neuron maze MLP, switching neurons off one by one across 32 random 15×15 mazes showed **62 needed neurons** that alter at least one output; **attribution patching found only 12.9% (8 of 62, AUROC 0.56)**, scoring 54 essential neurons as zero, whereas 20-step **integrated gradients found all 62 (AUROC 1.00)**.

| Written Transformer | MLP Units | Ground-Truth Needed | Attribution Patching Missed (AUROC) | Integrated Gradients Missed (AUROC) |
|---|---:|---:|---:|---:|
| Maze-Hard | 86 | 62 | 54 / 62 missed (**0.56**) | 0 / 62 missed (**1.00**) |
| Graph search | 34 | 11 | 6 / 11 missed (**0.70**) | 0 / 11 missed (**0.87**) |
| Parity | 8 | 6 | 1 / 6 missed (**0.92**) | 0 / 6 missed (**1.00**) |
| Reasoning chains | 13 | 5 | 5 / 5 missed (**0.50**) | 5 / 5 missed (**0.50**) |

*Source: Elsayed et al., arXiv:2612.41432, Section 8 and Appendix Table 19.*

The failure mechanism is directly tied to ReLU snapping. Attribution patching estimates a neuron's importance from the local first-order derivative at gate `= 1`. Because snapped neurons sit inside the flat saturation region (`z ≤ -0.5` or `z ≥ 1.5`), an infinitesimal perturbation moves the answer by exactly zero, blinding first-order local attribution. Integrated gradients ramps each gate from `0` to `1` across 20 steps, crossing the threshold jump and recovering every needed maze, graph, and parity neuron—though on **reasoning chains**, even 20-step integrated gradients dropped to **0.50 AUROC** (5/5 missed), underscoring how subtle numerical and discretization artifacts can break automated circuit discovery just as [floating-point KL divergence bugs distort auto-circuit edge scores](/tutorials/pytorch-kl-divergence/).

Two further interpretability tests round out the picture (Section 8 and Appendices H–I):

- **Blind weight reading and sparse autoencoders.** Given only neutral `weights.npz` arrays and `ARCH.md` (no mention of mazes, grids, or paths, and zero network access), Claude Opus 5.5, GPT-6.2 Sol, and Gemini 4 Carbon each scored **11/11** on a fixed design rubric in roughly two minutes—even after multiplying the 35-dimensional residual stream by a random orthogonal matrix that turned 922 nonzero weights into 17,538 dense entries (while correctly reporting 0/11 on random Gaussian weights). By contrast, sparse autoencoders (L1 and TopK, 64–256 features) trained on 600,000 rotated hidden states recovered **0 of 11** binary features on raw states (because large integer position coordinates dominated reconstruction loss) and only **2 to 7 of 11** after whitening, whereas supervised linear probes recovered all 11 at 100%.
- **Zero-training surgical weight edits.** Knowing exact neuron semantics lets engineers rewrite the compiled algorithm directly without retraining. Changing **4 weights** in the character embedding swaps start and goal so the wave spreads from start; removing the wall input on 6 wave neurons (**6 weights**) lets shortest paths cut through walls; rewriting pointer inputs (**72 weights**) reverses tie-breaking from `down, left, right, up` to `up, right, left, down`. All three edited networks verified at **100% accuracy** under their new rules across 1,000 mazes.

<img src="/images/looped-weight-space-programming/weight-editing-interpretability.jpg" alt="Three maze rollouts from arXiv:2612.41432 Figure 14 showing zero-training weight edits on the written maze transformer: left shows the unedited shortest path; center shows 6 weights edited so the path crosses walls marked with red squares; right shows 72 weights edited to reverse tie-break direction order and trace an alternate shortest path" width="1059" height="387" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 5. Surgical edits without training: modifying 6 weights disables wall blocking, and modifying 72 weights reverses tie-breaking order—both 100% exact under their revised rules. Source: Elsayed et al., arXiv:2612.41432, Figure 14.*

## Looped weight-space programming limits: format fragility, FP64, and compute {#looped-wsp-limits}

Looped weight-space programming applies only when a task has a known deterministic algorithm, and Appendices C, D, and G.6 document concrete engineering ceilings in prompt sensitivity, floating-point precision, and per-query compute that prevent it from replacing learned models or standard code interpreters in open-ended production systems.

1. **Severe prompt-format fragility on text tasks.** When the authors generated 40 fresh BBEH problems and applied meaning-preserving rewrites (Appendix Table 16), accuracy held at 100% for renamed people—but **Web of Lies collapsed from 100% to 12.5%** when formatted as one sentence per line or paraphrased in equivalent words (answering `"unknown"`), and **Shuffled Objects collapsed from 100% to 15%** when the initial item list was reordered. Hard-coded token parsing in weights is far more brittle than an LLM reading natural language.
2. **FP64 and custom softmax requirements.** Standard 32-bit floats fail on large mazes (`>128×128`), 20-disk Tower of Hanoi, and both BBEH models. Because BBEH attention scores reach `~10^13`, running Web of Lies with a standard library softmax returned zeroed rows and dropped accuracy from 100% to **77%** until replaced with explicit max-subtracted FP64 softmax.
3. **Compute overhead and silent failure on hard search budgets.** While the written maze block is 14×–17× cheaper in operations than HRM/TRM, the written Sudoku-Extreme backtracking block runs up to 40,000 fixed loops and consumes **`2.17 × 10^13` operations per puzzle** (~0.8 s on an H200)—nearly **99× HRM's** `2.2 × 10^11` ops and **53× TRM's** `4.1 × 10^11` ops. If stopped before a puzzle finishes, the Sudoku model outputs a full grid containing plausible but wrong digits rather than abstaining (though exhausting its 24-grid stack writes all `1`s to signal overflow). Tower of Hanoi likewise only handles starting stacks on peg 1 moving to peg 3 and requires `~9 × 10^13` operations at 20 disks because each move attends over all prior moves.
4. **Build scope and composability.** Every model in the paper was compiled by a single builder (Claude Opus 5.5) on well-known public benchmarks whose task families likely appear in pretraining data; three earlier briefs (graph search, Tower of Hanoi, BBH) contained design notes drafted by Claude itself, and composing multiple written algorithmic modules inside one shared transformer remains an open research problem.

For teams building production [LLM agent harnesses and tool loops](/tutorials/claude-agent-performance/), a Python or Rust interpreter remains the simpler, cheaper way to run known algorithms on real inputs. Where looped weight-space programming matters right now is research infrastructure: it gives optimization researchers an exact, runnable target showing *why* AdamW and standard gradient descent miss crisp algorithmic circuits on small looped transformers, and it gives mechanistic interpretability teams a ground-truth testbed that catches silent false negatives in attribution patching and sparse autoencoders—a theme we track across our [AgentsPulse frontier AI research archive](/).

## References {#references}

1. Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, and Salman Khan, *Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning*, arXiv:2612.41432v1 (Dec 24, 2026) — https://arxiv.org/abs/2612.41432
2. MBZUAI Oryx Lab, *LoopedWSP: Official Code, Prompts, and MIT-Licensed Written Transformer Weights* — https://github.com/mbzuai-oryx/LoopedWSP
3. MBZUAI Oryx Lab, *Looped Weight-Space Programming Project Blog and Interactive Maze / Hanoi Demos* — https://mbzuai-oryx.github.io/LoopedWSP/
4. Rikiya Takehi, Jayden Teoh, Alex Zhang, and Omar Khattab (MIT CSAIL), *Sparks of Weight-Space Programming: LLMs Can Natively Read & Write Neural Network Weights* (Nov 2, 2026) — https://rikiyat.github.io/blog/weight-space-programming/
5. Ying Fan, Yilun Du, Kannan Ramchandran, and Kangwook Lee, *Looped Transformers for Length Generalization*, ICLR 2025 (arXiv:2409.15647) — https://arxiv.org/abs/2409.15647


