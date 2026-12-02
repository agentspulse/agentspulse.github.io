---
layout: article-sky
article_variant: research-review
lang: en
title: "Dimensionless Learning With AI Buckingham: Architecture, Benchmarks, and Limits"
seo_title: "Dimensionless Learning With AI Buckingham: Benchmarks & Limits"
description: "How AI Buckingham automates dimensionless learning with RAG-checked SI units, GPR regime clustering, and mutual information, plus IT-π benchmarks."
keywords: "dimensionless learning, dimensionless learning based on information, dimensionless scaling law, AI Buckingham, Buckingham pi theorem"
tags: [scientific-ai, ai-agents, dimensionless-learning, langgraph, physics-ai, benchmarks]
categories: [frontier-research]
permalink: /tutorials/dimensionless-learning-ai-buckingham/
thumbnail: "/images/dimensionless-learning-ai-buckingham/cover.jpg"
og_image: "/images/dimensionless-learning-ai-buckingham/cover.jpg"
date: 2026-12-02
last_modified_at: 2026-12-02
author_name: "AgentsPulse Editorial Team"
cover_alt: "Overview of physical similarity settings in AI Buckingham: multi-regime gradient clustering on a GPR surrogate, Type I complete similarity without output rescaling, and Type II incomplete similarity with learned power-law output rescaling"
cover_width: 1600
cover_height: 902
zoomable_images: true
review_eyebrow: "Scientific AI architecture"
research_scope: "AI Buckingham preprint (arXiv:2611.33961v1, submitted Nov 25, 2026, by Ao Cheng, Lei Zhang, and Guowei He, Institute of Mechanics, CAS & UCAS) including its supplementary ablation and comparison sections, plus the official GitHub repository (ChengAo21/ai-buckingham), all read Dec 2, 2026"
scope_note: "All benchmark errors, MARE scores, and LLM parsing ablation results below are author-reported from the Nov 25, 2026 preprint and repository. No independent third-party reproduction was published as of Dec 2, 2026. Figures are reproduced from the paper."
dek: "AI Buckingham turns dimensionless learning from disconnected scripts into a three-layer LangGraph pipeline that verifies SI units against a curated knowledge base, partitions physical regimes with Gaussian-process gradients, and selects dominant scaling laws by mutual information."
key_takeaways:
  - "AI Buckingham splits autonomous dimensionless learning into three LangGraph-orchestrated layers: RAG-checked semantic planning, deterministic numerical inference (GPR regime clustering + Kraskov MI via CMA-ES), and literature-grounded synthesis."
  - "On rough-wall sand-grain roughness (104 surfaces), two rationalized dimensionless groups discovered by the system cut test MARE from 26.74% to 18.75% (R² 0.879 vs. 0.766) compared with feeding all seven raw surface statistics into the same GPR model."
  - "For compressible wall-bounded turbulence, its local algebraic scaling cuts six-profile normalized RMS error to 1.94% (viscous/buffer layer) and 1.43% (log-law layer), ahead of Trettel–Larsson (2.88% / 2.37%) and IT-π (5.51% / 2.81%), without profile differentiation or integration."
  - "In a 600-trial semantic-parsing ablation, RAG-based dimensional checking lifts GPT-4o mini accuracy by 52.5 percentage points and brings GPT-5 mini to 98–99% while cutting GPT-5 mini's revision token share to 2.5%."
  - "Key limits remain: smooth GPR gradient errors leak across sharp regime boundaries, splitting data shrinks per-cluster sample sizes for MI estimation, and the monomial ansatz excludes additive or general nonlinear dimensionless groups."
article_toc:
  - id: "dimensionless-learning-architecture-in-ai-buckingham"
    label: "3-Layer Architecture"
  - id: "dimensionless-learning-based-on-information-vs-it-pi-and-pydimension"
    label: "Comparison vs. IT-π & PyDimension"
  - id: "dimensionless-scaling-law-benchmarks-across-10-systems"
    label: "10-System Benchmarks"
  - id: "rag-dimensional-checking-llm-ablation"
    label: "600-Trial LLM Ablation"
  - id: "dimensionless-learning-limits-and-failure-modes"
    label: "Limits & Failure Modes"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/agent-framework-harness-runtime-production/"
    title: "The Agent Framework Is Not the Runtime"
    description: "Why production agent systems separate LLM planning from deterministic runtime control loops and verification."
  - url: "/tutorials/riemann-hypothesis-lean-proof/"
    title: "Riemann Hypothesis Lean Proof Verification"
    description: "How formal verification kernels bound AI-assisted mathematical claims."
  - url: "/tutorials/visual-foundation-models-force/"
    title: "Visual Foundation Models and Contact Force"
    description: "Where physical representation benchmarks expose gaps between frozen features and physical quantities."
---
Classical Buckingham Π dimensional analysis guarantees unit consistency, yet leaves three harder problems unsolved: which dimensionless combinations govern a dataset, whether those combinations change across physical regimes, and when the dependent variable needs power-law rescaling. In the November 25, 2026 preprint *AI Buckingham: Agentic Discovery of Dimensionless Scaling Laws Across Physical Regimes* (`arXiv:2611.33961`), Ao Cheng, Lei Zhang, and Guowei He at the Institute of Mechanics, Chinese Academy of Sciences and UCAS introduce an end-to-end **dimensionless learning** pipeline that combines LLM semantic planning with symbolic null-space algebra, Gaussian-process gradient clustering, and mutual-information optimization.

Across ten physical systems covering magnetohydrodynamics, wall-bounded turbulence, thermal convection, and laser additive manufacturing, AI Buckingham recovers canonical similarity laws, finds two compact roughness groups that drop test error on sand-grain roughness from 26.74% to 18.75% MARE, and beats both the analytical Trettel–Larsson transformation and IT-π on compressible velocity-profile collapse. Every measurement below comes from the preprint and official repository (`ChengAo21/ai-buckingham`), as no independent third-party reproduction has been published yet.

## Dimensionless learning architecture in AI Buckingham {#dimensionless-learning-architecture-in-ai-buckingham}

AI Buckingham separates language-model reasoning from numerical optimization through a three-layer LangGraph workflow: a semantic-planning layer for SI unit checking and basis construction, a deterministic numerical-inference layer for regime clustering and mutual-information optimization, and a synthesis layer for physical interpretation. That boundary matches the split seen in [production agent runtimes and harnesses](/tutorials/agent-framework-harness-runtime-production/), where the LLM handles problem parsing and schema configuration while deterministic tools enforce mathematical constraints.

<figure>
<img src="/images/dimensionless-learning-ai-buckingham/workflow-architecture.jpg" alt="Three-layer AI Buckingham workflow showing LLM semantic planning with RAG dimensional checking and SymPy null-space basis construction, numerical inference with GPR regime clustering and MI-based CMA-ES optimization, and synthesis reporting" width="1600" height="1243" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Figure 2. AI Buckingham's three-layer architecture: semantic planning with retrieval-grounded SI checking, numerical inference with explicit acceptance gates, and regime-wise reporting. Source: Ao Cheng, Lei Zhang, and Guowei He (arXiv:2611.33961).</em></figcaption>
</figure>

### Semantic planning and RAG-grounded SI checking

Given a plain-English problem description and a CSV preview, the LLM identifies the dimensionless dependent variable, lists the governing input quantities, and proposes SI dimensional exponents. Before any numerical solver runs, a hybrid retriever queries an offline knowledge base of **247 physical-quantity records** curated with Codex and embedded with GLM-Embedding-3. Dimensional checking weights lexical matching at `0.65` and embedding cosine similarity at `0.35` (minimum score `0.22`, up to 3 records per variable and 30 per audit round) so symbol and unit names match strictly.

When the Checker flags a mismatch between proposed exponents and retrieved definitions, the parsing model gets one revision pass followed by a fresh lookup. Once accepted, SymPy computes the exact null space of the dimensional matrix `D` (`Dw = 0`, dimension `n = p - rank(D)`), constructing a Buckingham–Π basis where every downstream candidate automatically obeys dimensional homogeneity. The LLM then selects a schema-validated workflow policy—single-regime, multi-regime, or automatic; Type I, Type II, or automatic—which deterministic LangGraph nodes compile into numerical tool calls.

### Gradient-based regime clustering and MI optimization

When multi-regime analysis is enabled or set to automatic, AI Buckingham maps the orthonormalized Buckingham–Π basis into logarithmic coordinates `z` and fits a Gaussian-process regression (GPR) surrogate `g(z) ≈ log(Π_y)` to compute analytical posterior-mean gradients at every sample. Samples are clustered by eigenvalue-weighted directional similarity across candidate counts `K ∈ {2, 3, 4}`. A partition passes only if every cluster meets `λ_1 / λ_n ≥ 50`, sample fraction `N_I / N ≥ 0.05`, and `N_I ≥ 60`, while the leading eigenvectors of the `K = 2` split also satisfy directional separation `s_dir < 0.90`.

Within each regime (or the full dataset for single-regime cases), AI Buckingham maximizes mutual information (MI) between candidate dimensionless groups and the response using the Kraskov nearest-neighbor estimator (or an optional histogram estimator) and CMA-ES global search (3 restarts, population 300, up to 30,000 iterations, bounds `[-1, 1]`). Six explicit numerical gates govern selection and simplification:

| Stage | Decision criterion | Default threshold | Purpose |
|---|---|---|---|
| Regime admissibility | Eigenvalue ratio, cluster fraction, count, `K=2` cosine alignment | `λ_1/λ_n ≥ 50`, `N_I/N ≥ 0.05`, `N_I ≥ 60`, `s_dir < 0.90` | Separates distinct local scalings from over-partitioning |
| Similarity-type screening | Relative MI drop at `k = 1` when omitting output rescaling | `τ_MI = 0.15` (≤15% picks Type I; >15% picks Type II) | Decides automatically whether dependent-variable power rescaling is needed |
| Group-count selection | Reduction in normalized score `ε_k = exp(-max(I_k, 0))` | Stop when `Δε_k < 0.08`; cosine penalty `c_max = 0.7` for `k ≥ 2` | Prevents redundant or collinear dimensionless groups |
| Sparsification | Max normalized variable exponent across groups | Mask `< 0.05`, re-optimize; keep if `Δε ≤ 0.05` | Drops weakly contributing physical quantities while keeping `Dw = 0` |
| Rationalization | Continued-fraction approximation `a/q` | `q ≤ 5`, `|γ - a/q| ≤ 0.05`; keep if MI loss `≤ 10%` | Converts noisy decimals into compact physical exponents |
| Collapse validation | Held-out 80/20 non-parametric GPR test fit | Mean test `R² ≥ 0.85` | Verifies that discovered groups collapse unseen samples |

After validation, the synthesis layer queries a second knowledge base of **251 dimensionless-relation records**, flipping retrieval weights to `0.20` lexical and `0.80` semantic (top 5 records) so newly discovered expressions match known physical numbers even when variable symbols differ.

## Dimensionless learning based on information vs. IT-π and PyDimension {#dimensionless-learning-based-on-information-vs-it-pi-and-pydimension}

Dimensionless learning based on information uses mutual information (MI) because MI stays invariant under arbitrary invertible variable rescalings, whereas gradient-sensitivity rankings such as active subspaces change when inputs are rescaled. In the paper's 14-method capability comparison (Supplementary Table 28), earlier tools address isolated pieces of the pipeline, whereas AI Buckingham combines Type I/II discovery, pre-MI regime clustering, simplification, RAG dimensional checking, and LangGraph orchestration.

| Method | Dimensional homogeneity | Type I | Type II | Regime analysis | Simplification | RAG dim check | Workflow autonomy |
|---|---|---|---|---|---|---|---|
| Active subspaces (Constantine et al., 2017) | Computed | Yes | No | No | No | No | No |
| PyDimension (Xie et al., 2022) | Computed | Yes | No | No | Yes | No | No |
| BuckiNet (Bakarji et al., 2022) | Loss penalty | Yes | No | No | Yes | No | No |
| CDL (Zhang et al., 2024) | Computed | Yes | No | Yes | No | No | No |
| Barenet / Watanabe et al. (2025) | Provided a priori | No | Yes | No | No | No | No |
| IT-π (Yuan & Lozano-Durán, 2025) | Computed | Yes | Yes | Yes (post-hoc) | Yes | No | No |
| **AI Buckingham (2026)** | **Computed** | **Yes** | **Yes** | **Yes (pre-MI)** | **Yes** | **Yes** | **Yes** |

The closest numerical baseline is **IT-π**, which also maximizes MI and covers Type I, Type II, and multi-regime problems. The two methods differ in execution order. IT-π optimizes global dimensionless groups across the full dataset first, partitions that global space into a prescribed number `M` of geometric k-means regions, and evaluates local relevance ratios `I_r(Π_i; Π_y) / I_r(Π; Π_y)` inside each region. That sequence makes IT-π's regime map depend on the chosen `M`, restricts local discovery to the globally learned basis, and requires repeated MI estimation over smaller subsets.

AI Buckingham runs gradient-based clustering on the global GPR surrogate first to isolate regions with distinct local physical sensitivity, then optimizes MI independently inside each regime. On the 1,000-sample Cess eddy-viscosity benchmark, AI Buckingham selects `K = 3` and isolates an inner near-wall regime (`y⁺`, 77.9% of samples), an outer channel-center regime (`Re_τ`, 10.7%), and an intermediate transition band (`Re_τ^0.43 (y⁺)^0.57`, 11.4%) blending inner and outer scaling. On the same 1,000 samples with `M = 3` and `M = 5`, IT-π's relevance categories extend across both sides of the intermediate band and do not isolate the transition regime as a separate category.

<figure>
<img src="/images/dimensionless-learning-ai-buckingham/multi-regime-cess-pipe.jpg" alt="Multi-regime discovery in AI Buckingham for the Cess eddy-viscosity model (three regimes: inner y+, transition Re_tau^0.43 (y+)^0.57, outer Re_tau) and rough circular pipe flow (low-Re laminar regime Re^-1 and high-Re roughness regime epsilon/D)" width="1600" height="1720" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Figure 3. Autonomous multi-regime partitioning on the Cess eddy-viscosity model (left, K = 3) and rough circular pipe flow (right, K = 2 around Re = 3,000). Source: Ao Cheng, Lei Zhang, and Guowei He (arXiv:2611.33961).</em></figcaption>
</figure>

## Dimensionless scaling law benchmarks across 10 systems {#dimensionless-scaling-law-benchmarks-across-10-systems}

Across ten physical systems—six Type I complete-similarity problems, two Type II incomplete-similarity problems, and two multi-regime systems—AI Buckingham recovers canonical dimensionless scaling laws and delivers two quantitative gains: lower sand-grain roughness prediction error on rough walls and tighter compressible velocity-profile collapse than Trettel–Larsson and IT-π.

On classic reference benchmarks, the workflow recovers the Poiseuille-equivalent group `h ρ^(1/3) (dp/dx)^(1/3) / μ^(2/3)` in magnetohydrodynamic duct flow (masking out weak resistivity and magnetic-field terms via sparsification, `N = 483`), the Rayleigh number `Ra^(1/3)` in Rayleigh–Bénard convection (`N = 182`), the Keyhole number `(π Ke)^(2/3)` in laser powder-bed fusion (`N = 90`), the Blasius similarity variable `η = y sqrt(U / (νx))` (`N = 200`), a four-factor shape-and-Reynolds group for turbulent skin friction under pressure gradients (`N = 144`), and Goldenfeld's rough-pipe criticality scaling `f Re^(1/4) = Φ(Re^(3/5) (r/D)^(4/5))` across 414 Nikuradse pipe measurements (equivalent to `[Re^(3/4)(r/D)]^(4/5)`). On rough circular pipe flow (`N = 1,200`, synthetic laminar/Colebrook switch at `Re = 3,000`), it separates low-Re laminar scaling (`Re⁻¹`, 18.8% of samples) from high-Re roughness scaling (`ε/D`, 81.2%).

### Rough-wall sand-grain roughness parameterization

The engineering highlight is predicting equivalent sand-grain roughness `k_s / R_a` from seven surface statistics (`R_a, k_t, k_rms, S_k, K_u, E_S, P_o`) across 104 rough surfaces (83 training, 21 test; Type I prescribed, with skewness shifted via `S_k + 2` for positive power bases). Adaptive MI selection (`Δε_2 = 0.098 ≥ 0.08`, `Δε_3 = 0.0006 < 0.08`) chooses two groups and rationalizes them with a 4.93% relative MI drop into compact power products `Π_1*` and `Π_2*`.

| GPR surrogate input (83 train / 21 test) | Train MARE (%) | Test MARE (%) | Overall MARE (%) | Test `R²` |
|---|---|---|---|---|
| All 7 raw surface descriptors | 22.56 | 26.74 | 23.40 | 0.766 |
| 1 learned dimensionless group | 18.52 | 31.24 | 21.09 | 0.639 |
| 2 learned groups (unrationalized) | 16.60 | 18.36 | 16.96 | 0.882 |
| **2 learned groups (rationalized)** | **16.52** | **18.75** | **16.97** | **0.879** |
| 3 learned groups | 16.56 | 16.66 | 16.58 | 0.902 |

Compressing seven surface statistics into two rationalized dimensionless groups lowers held-out test MARE by nearly 8 percentage points (`26.74%` down to `18.75%`) and raises test `R²` from `0.766` to `0.879`. Because `N = 104` is a single 83/21 split compiled from prior DNS and experimental datasets, the improvement measures tighter low-dimensional conditioning for GPR on that corpus; generalization to unseen roughness families remains untested.

<figure>
<img src="/images/dimensionless-learning-ai-buckingham/sand-grain-roughness-results.jpg" alt="Sand-grain roughness discovery in AI Buckingham showing roughness geometries, scatter plots of six dimensionless statistics, MI and epsilon selection for k=2 rationalized groups, and GPR prediction accuracy comparing seven raw descriptors (26.74% test MARE) against two learned groups (18.75% test MARE)" width="1600" height="1544" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Figure 4. Equivalent sand-grain roughness parameterization: compressing seven raw topographic statistics into two rationalized groups drops GPR test MARE from 26.74% to 18.75% across the 104-surface dataset. Source: Ao Cheng, Lei Zhang, and Guowei He (arXiv:2611.33961).</em></figcaption>
</figure>

### Compressible wall-bounded turbulence vs. Trettel–Larsson and IT-π

In compressible channel and pipe turbulence (`N = 1,109` DNS samples spanning `M_b ∈ [1.5, 4.0]` and `Re_b ∈ [8,430, 23,978]`), wall-normal density (`R = ρ/ρ_w`) and viscosity (`M = μ/μ_w`) variations break the incompressible law of the wall `U⁺ = f(y⁺)`. With the prompt fixing the wall-unit exponent to 1 in the input coordinate and 0 in the output rescaling factor, AI Buckingham learns a local algebraic Type II transformation:

`U⁺ · (ρ/ρ_w)^0.86 · (μ/μ_w)^0.40 = Φ( y⁺ · (ρ/ρ_w)^(2/3) · (μ/μ_w)^(-1/3) )`

The classical Trettel–Larsson (TL) velocity transformation requires wall-normal derivatives `dR/dy⁺`, `dM/dy⁺` and profile integration; AI Buckingham's learned mapping is purely local and algebraic. Evaluated across six compressible DNS profiles (four channel, two pipe) against an incompressible zero-pressure-gradient boundary-layer DNS reference (`Re_θ = 6,500`), the six-profile mean normalized RMS error is lower in both near-wall and logarithmic regions:

| Velocity transformation | Viscous & buffer layer (`0 ≤ y⁺ ≤ 30`) | Log-law region (`30 ≤ y⁺ ≤ 200`) | Requires profile integration? |
|---|---|---|---|
| **AI Buckingham (learned algebraic)** | **1.94%** | **1.43%** | **No** |
| Trettel–Larsson (analytical integral) | 2.88% | 2.37% | Yes |
| IT-π (Yuan & Lozano-Durán, 2025) | 5.51% | 2.81% | No |

As in [other physical-representation benchmarks](/tutorials/visual-foundation-models-force/) and [pretraining scaling-curve analyses](/tutorials/openai-pretraining-loss-curve/), metric scope matters: these errors measure collapse onto one incompressible reference (`Re_θ = 6,500`) across six DNS profiles; higher-Mach hypersonic heat-transfer validation requires separate testing.

## RAG dimensional checking LLM ablation {#rag-dimensional-checking-llm-ablation}

In a 600-trial ablation across all ten cases (original and rephrased prompts, 10 repetitions each), retrieval-grounded dimensional checking lifts parsing success by **+52.5 percentage points** on GPT-4o mini, **+15.0 percentage points** on GPT-4.1 mini, and **+2.0 percentage points** on GPT-5 mini, while GPT-5 mini finishes with the lowest total token spend and fastest average API time (`74.4 s/trial`).

Every trial required the parsing LLM to extract the governing quantities, assign SI exponents, identify the dependent variable, pass a review by GPT-5 mini against the 247-record physical-quantity knowledge base, and produce a valid SymPy Buckingham–Π basis. One revision round was allowed when the Checker flagged an error.

| Parsing LLM | Original prompt (Init → Final) | Rephrased prompt (Init → Final) | Average RAG revision gain | Revision + 2nd check share of LLM tokens |
|---|---|---|---|---|
| **GPT-5 mini** | **97% → 99%** | **96% → 98%** | **+2.0 pp** | **2.5%** |
| GPT-4.1 mini | 79% → 97% | 85% → 97% | +15.0 pp | Intermediate (revisions mainly on MHD & PresGrad) |
| GPT-4o mini | 40% → 88% | 33% → 90% | +52.5 pp | 43.1% |

The failure logs show why ungrounded LLM dimensional analysis breaks silently without an external checker—the same verification lesson seen in [automated Lean proof checking](/tutorials/riemann-hypothesis-lean-proof/). In the MHD case, GPT-5 mini occasionally confused electrical resistivity `η` (`M L³ T⁻³ I⁻²`) with magnetic diffusivity (`L² T⁻¹`) until the retrieved record caught the mismatch. GPT-4o mini dropped the inverse-temperature dimension in specific heat capacity during laser keyhole parsing, and both GPT-4o mini and GPT-4.1 mini misassigned the wall-normal integral `∫ u² dy` in the pressure-gradient boundary layer.

The token economics favor stronger initial parsers. GPT-5 mini spends more than twice as many tokens as GPT-4o mini on its first pass (`2.35–3.26k` vs. `0.99–1.45k` tokens per trial). Because GPT-4o mini triggers revision and a second check so often—putting `43.1%` of its LLM tokens into repair loops—GPT-5 mini uses fewer total LLM tokens overall (`7.59–11.71k` vs. `9.20–22.34k` per trial) and completes the semantic stage in a mean `74.4 s/trial`. In the sand-grain case, all initial dimensional assignments were correct, yet 6 trials still failed strict consistency checks on the Checker's cited records, showing that rigid citation validation can produce false rejections.

## Dimensionless learning limits and failure modes {#dimensionless-learning-limits-and-failure-modes}

AI Buckingham hits four technical boundaries acknowledged in the paper and visible in its benchmark setup: smooth-surrogate gradient leakage across abrupt transitions, shrinking sample counts per regime, monomial-only group forms, and lingering prompt-level physical priors.

1. **GPR gradient leakage at discontinuities.** Regime clustering relies on posterior-mean gradients from a smooth global GPR surrogate. Near sharp branch switches—such as the synthetic `Re = 3,000` transition between laminar flow and the Colebrook equation in rough circular pipes—a smooth kernel smears local gradients, making cluster assignments sensitive for samples next to the boundary. Sparsely sampled regions carry the same risk.
2. **Finite-sample variance in Kraskov MI.** Splitting a dataset into `K` physical regimes shrinks the samples available inside each cluster. Because k-NN mutual-information estimators lose stability as dimensionality `k` rises and sample count drops, adaptive group-count gates (`Δε_k ≥ 0.08`) become noisier in high-dimensional or small-`N` regimes.
3. **Product-of-powers ansatz.** Every candidate group and Type II output rescaling is restricted to monomials `∏ x_i^{w_i}`. Similarity variables containing sums, logarithms, or general nonlinear combinations require pairing the framework with dimensionally constrained symbolic regression.
4. **Prompt-specified priors and API dependencies.** Several benchmark runs still supply explicit physical priors in the prompt—prescribing Type I in sand-grain roughness, shifting skewness to `S_k + 2`, fixing the wall-unit exponent to 1 in compressible turbulence, and fixing the `r/D` output exponent to 0 in Goldenfeld's pipe flow. Running new analyses locally through the LangGraph notebooks or Streamlit app also requires live LLM and embedding API services.

Teams evaluating dimensionless learning workflows alongside [physical world-action models](/tutorials/physical-agents-world-action-models/) and [multi-agent orchestration patterns](/tutorials/deepseek-super-agent-architecture/) can use `ChengAo21/ai-buckingham` when they need automated SI auditing, pre-MI regime discovery, and compact rationalized monomials from tabular physics data, while checking boundary points manually and reserving symbolic regression for non-monomial laws. More AI research and engineering breakdowns live on the [AgentsPulse home page](/).

## References {#references}

1. Ao Cheng, Lei Zhang, and Guowei He, [AI Buckingham: Agentic Discovery of Dimensionless Scaling Laws Across Physical Regimes](https://arxiv.org/abs/2611.33961), arXiv:2611.33961v1 (submitted November 25, 2026).
2. Ao Cheng, [AI Buckingham Official Repository, LangGraph Notebooks & Results Explorer](https://github.com/ChengAo21/ai-buckingham), GitHub (updated November 30, 2026).
3. Yuan, Y., and Lozano-Durán, A., [Dimensionless learning based on information (IT-π)](https://www.nature.com/articles/s41467-025-64425-8), *Nature Communications* (2025).
4. Xie, X., Samaei, A., Guo, J., Liu, W. K., and Gan, Z., [Data-driven discovery of dimensionless numbers and governing laws from scarce measurements (PyDimension)](https://www.nature.com/articles/s41467-022-35084-w), *Nature Communications* 13 (2022).
5. Trettel, A., and Larsson, J., [Mean velocity scaling for compressible wall turbulence with heat transfer](https://pubs.aip.org/aip/pof/article/28/2/026102/259283), *Physics of Fluids* 28, 026102 (2016).
