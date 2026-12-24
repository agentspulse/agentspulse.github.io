---
layout: article-sky
article_variant: research-review
lang: en
title: "Mistral Discovery Benchmarks: 40 Math Traces, Physics Stack & Open Limits"
seo_title: "Mistral Discovery: 40 Math Traces, Physics & Limits"
description: "Mistral Discovery audit: 40 MIT math traces (IMO 42/42, Putnam 119/120, Erdős), MathArena #18/#22, NQS/PAdaNorm physics stack, and $1B weight limits."
keywords: "mistral discovery, mistral ai discovery, mistral ai for science, mistral ai science team, mistral ai applied science"
tags: [mistral, ai-for-science, open-weights, benchmarks, physics-ai]
categories: [frontier-research]
permalink: /tutorials/mistral-discovery/
thumbnail: "/images/mistral-discovery/cover.jpg"
og_image: "/images/mistral-discovery/cover.jpg"
date: 2026-12-24
last_modified_at: 2026-12-24
author_name: "AgentsPulse Editorial Team"
cover_alt: "Mistral Discovery launch graphic reading AI for Science and Science for AI Open to all alongside pixel-art scientists and lab instruments"
cover_width: 1200
cover_height: 675
zoomable_images: true
review_eyebrow: "Trace audit, physics stack & open-science comparison"
research_scope: "Mistral Discovery announcement & inline benchmark specs (Dec 22, 2026) · GitHub mistral/mistral-5-discovery-release-20261222 (maths_traces README, manifest.json, quasi2d-webgpu) · arXiv:2612.08449, 2612.15105, and 2610.14687 · CERN–Mistral statement of intent (Oct 15, 2026) · Live MathArena.ai model pages & Hacker News discussion (checked Dec 24, 2026)"
scope_note: "We inspected the 40-record trace manifest, evaluation metadata, and validation schema directly rather than re-running the 22M+ token rollouts on private GPUs. Competition scores come from Mistral's unofficial Astra 6.3 automated blind grading, while independent math scores come from MathArena.ai's live Vibe harness evaluations."
dek: "Mistral Discovery ships 40 MIT-licensed reasoning traces, three physics preprints, and a WebGPU hydrodynamics sandbox—yet inspecting the trace ledger exposes unofficial Astra grading, provenance flags on two Flash IMO proofs, a 5x token inversion making 95B Nano pricier than 422B Flash on IMO, and a $1B/MaaS weight license split."
key_takeaways:
  - "All 40 released traces in mistral-5-discovery-release-20261222 carry unofficial automated grades from Astra 6.3 (xhigh) or Astra (is_official: false), with zero official IMO/MAA scoring and zero Lean formalization."
  - "Mistral 5 Flash scored 42/42 on IMO 2026 for under $1 (1.45M net tokens), yet P3 and P6 triggered possible_recall_flagged provenance warnings (4/6 cleared both checks), whereas 95B Nano cleared 6/6 provenance checks at 38/42 while burning 6.85M–7.24M net tokens (~$2)."
  - "On four Erdős problems (#205, #457, #871, #1202), Nano used offline Python and a pre-2026-01-01 literature index across 582 turns and 842 tool calls (13.91M–14.09M net tokens); three of the four problems had earlier 2026 public solves."
  - "Independent MathArena.ai evaluations place Mistral 5 Flash at 51.5% expected performance (#18 overall, $0.61/problem) and Nano at 46.6% (#22, $0.57/problem), while Mistral's blog charts benchmark against Claude Fable 5.1 and DeepSeek 1017 rather than newer releases."
  - "Shipped physical-simulation code and preprints (École Polytechnique NQS, ASML PAdaNorm cutting up to 36% per-step FLOPs, and quasi2d-webgpu) are distinct from CERN's October 2026 statement of intent, which has not yet delivered trained weights."
article_toc:
  - id: "mistral-discovery-math-benchmarks"
    label: "40 Math Traces Audit"
  - id: "mistral-discovery-physics-math-evals"
    label: "CritPt, Riemann & MathArena"
  - id: "mistral-discovery-physics-architecture"
    label: "Physics Simulation Stack"
  - id: "mistral-discovery-vs-anthropic-deepmind"
    label: "vs Anthropic & DeepMind"
  - id: "mistral-discovery-licensing-limits"
    label: "MIT Code vs $1B Weights"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/mistral-5-flash-benchmark/"
    title: "Mistral 5 Flash Benchmark: Cost per Task, vs DeepSeek V4.1, and $1B License"
    description: "Independent AA v5.0.2/v5.1 scores, coding-agent cost per task, and modified MIT terms for the 422B model."
  - url: "/tutorials/mistral-5-nano-benchmarks/"
    title: "Mistral 5 Nano Benchmarks: AA v5.1, VulnPR-100, and DGX Spark E32"
    description: "Single-GPU throughput, cyber defense scores, and 72-sublayer architecture for the 95B model."
  - url: "/tutorials/crashtral-benchmarks/"
    title: "Crashtral Benchmarks and Armadillo Architecture: Mistral's 1.5B Crash Simulation Model"
    description: "Mistral AI for Engineering's millimeter-scale automotive crash surrogate."
---

**Mistral Discovery** enters open scientific AI with a concrete public artifact—40 verbatim mathematical reasoning traces, three physics preprints, and a browser-run WebGPU hydrodynamics engine—backed by a dozen-scientist team inside Mistral AI targeting what the lab calls scientific sovereignty. Launching on December 22, 2026, three days after Anthropic announced LLM pretraining restrictions for its next Opus model, the **Mistral AI Discovery** division pairs two workstreams: neural surrogates for physical simulation and low-cost open-weight scientific reasoning built on [Mistral 5 Flash](/tutorials/mistral-5-flash-benchmark/) (422B total / 24B active) and [Mistral 5 Nano](/tutorials/mistral-5-nano-benchmarks/) (95B total / 7B active).

Auditing the accompanying MIT repository (`mistral/mistral-5-discovery-release-20261222`) alongside live MathArena.ai standings surfaces five engineering realities compressed out of the launch post. Every IMO 2026, Putnam 2026, and Erdős score in the release is an unofficial automated blind grade from `Astra 6.3 (xhigh)` or `Astra`, with no official competition judging or Lean verification. Flash's 42/42 IMO sweep carried `possible_recall_flagged` provenance alerts on two of six proofs (`P3` and `P6`), whereas smaller Nano cleared every provenance check while consuming five times as many tokens—making Nano cost more per competition than Flash. On independent MathArena leaderboards, Flash ranks #18 overall (`51.5%`) and Nano #22 (`46.6%`). And while the research traces and WebGPU simulator ship under plain MIT, the underlying Mistral 5 weights remain bound by a modified MIT license requiring commercial agreements for MaaS hosts and organizations above `$1 billion` in revenue.

## Mistral Discovery math benchmarks: IMO 2026, Putnam, and Erdős traces {#mistral-discovery-math-benchmarks}

Inspecting `maths_traces/manifest.json` and `README.md` confirms that **Mistral Discovery** released 40 single-attempt (`a01`) trajectories across IMO 2026, Putnam 2026, and four Erdős problems, all graded unofficially (`is_official: false`) by automated `Astra` evaluators without Lean formalization.

Separating competition rollouts from the Erdős runs clarifies how Mistral reached its sub-dollar and sub-three-dollar cost figures. All 36 IMO and Putnam trajectories ran under `no_tools` (no Python, no shell, no web access, `temperature = 1.0`, `top_p = 1.0`, `reasoning_effort = "max"`, `1M` context budget, `20M` net token budget). By contrast, the four Erdős trajectories ran under `offline_tools`, giving Mistral 5 Nano an offline Python execution sandbox plus read-only search and read access to a frozen literature corpus restricted to snapshots strictly before `2026-01-01T00:00:00Z` (`#205` used Python only; zero runs had live internet).

| Problem set | Model | Rollout mode | Unofficial score (`Astra`) | Proof reviews accepted | Provenance checks clear | Cleared both | Reported net tokens (output tokens) | Reported API cost |
|---|---|---|---|---:|---:|---:|---|---|
| **IMO 2026** (6 problems) | Mistral 5 Flash | `no_tools` | **42 / 42** | 6 / 6 | **4 / 6** (`P3`, `P6` flagged) | 4 / 6 | `1,446,217` (`917,271`) | `< $1` (list math `~$0.66`) |
| **IMO 2026** (6 problems) | Mistral 5 Nano | `no_tools` | **38 / 42** (`P2`: `3/7`) | 5 / 6 | **6 / 6** | 5 / 6 | `6,850,561–7,240,795` (`2,228,510`) | `~$2` |
| **Putnam 2026** (12 problems) | Mistral 5 Flash | `no_tools` | **119 / 120** (`D3`: `9/10`) | 11 / 12 (`D3` rejected) | 11 / 12 (`B1` flagged) | 10 / 12 | `282,764` (`267,355`) | `< $0.20` |
| **Putnam 2026** (12 problems) | Mistral 5 Nano | `no_tools` | **119 / 120** (`C2`: `9/10`) | **12 / 12** | **12 / 12** | **12 / 12** | `256,135` (`241,945`) | `< $0.10` |
| **Erdős `#205, #457, #871, #1202`** | Mistral 5 Nano | `offline_tools` | 4 informal proofs / disproofs | 4 / 4 | `not_recorded` | — | `13,908,625–14,093,877` (`2,057,025`) | `< $3` |

*Source: `maths_traces/README.md` and `manifest.json` in `mistral/mistral-5-discovery-release-20261222` (Dec 22, 2026). Net tokens equal `input_tokens - cached_input_tokens + output_tokens` across solver and helper calls. Ranges reflect missing cached-prompt telemetry on two Nano IMO `P3` calls and one Erdős `#871` call.*

Reading the raw ledger next to Mistral's blog post turns up three sharp divergences:

1. **Smaller weights inverted the IMO cost curve.** Mistral's launch post compares Flash's `< $1` IMO 42/42 bill against Claude Fable 5's `$51` run (from Deedy Das's July 2026 test, where Fable 5 finished in 2.5 hours and GPT-5.6 Sol scored 42/42 in 3.8 hours for `$20`). Inside Mistral's own family, however, 95B Nano cost roughly twice as much as 422B Flash on IMO (`~$2` vs `< $1`) while scoring four points lower (`38/42`, losing four points on `P2` via a false length equality). Nano required two context-compaction resets (`P3` and `P6`) and burned `6.85M–7.24M` net tokens—roughly `5×` Flash's `1.45M` net tokens—outweighing its 2× lower per-token API rate (`$0.105/$0.30` vs Flash's `$0.21/$0.60` per million tokens).
2. **Provenance flags hit Flash, while Nano ran cleaner on both competitions.** Automated provenance screening flagged `possible_recall_flagged` on Flash's IMO `P3` and `P6` as well as Putnam `B1`, with no live external retrieval detected. Mistral notes accurately that a recall flag is an automated warning rather than proof of leakage, yet only `4/6` Flash IMO records and `10/12` Flash Putnam records cleared both proof review and provenance checks (`D3` scored `9/10` and was rejected by the separate proof reviewer). Nano cleared `6/6` provenance checks on IMO and `12/12` on both proof review and provenance for Putnam (`C2` took a one-point deduction for a minor error).
3. **The four Erdős proofs relied on heavy offline tool loops and pre-solved problems.** Across the four December 2026 runs, Nano executed **30 context segments, 582 solver turns, and 842 tool calls** (`282` Python, `478` search, `82` read)—ranging from a compact 8-turn Python-only disproof on `#205` (`71,742` net tokens) to 18 context segments and 494 tool calls on `#871` (`8.78M–8.97M` net tokens). The repository README discloses that `#205`, `#457`, and `#871` already had public solutions earlier in 2026, `#1202` had no separate training-exposure adjudication, and per-problem provenance transcripts were not archived (`provenance_check_status: "not_recorded"`). Raw retrieved excerpts from `unified_search` and `unified_read` were replaced with redaction stubs while preserving all four final proofs byte-for-byte verbatim.

<p><strong>Running multi-model math checks.</strong> Reproducing trace evaluations across open-weight and proprietary API endpoints means juggling separate keys, billing tiers, and rate limits for solver and judge models. Teams running side-by-side scientific benchmarks often route requests through a unified gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=mistral-discovery" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> to keep multi-provider testing on one endpoint.</p>

## Mistral Discovery CritPt, Riemann-bench, and MathArena results {#mistral-discovery-physics-math-evals}

On research-level physics and math suites, **Mistral 5 Flash** leads open-weight models on CritPt v2 Hard (**53.5%**) and Riemann-bench v1.1 (**73.3%**) in Mistral's charts, while independent **MathArena.ai** evaluations place Flash at **51.5%** expected performance (**#18 overall**, `$0.61`/problem) and Nano at **46.6%** (**#22**, `$0.57`/problem).

Reading Mistral's two launch charts alongside the live MathArena pages highlights two comparison details that matter when sizing these models for research workflows:

<img src="/images/mistral-discovery/critpt-v2.png" alt="Mistral AI bar chart for CritPt v2 hard subset research-level physics reasoning showing Mistral 5 Flash 422B at 53.5 percent ahead of Claude Fable 5.1 at 52.5 percent, Kimi K3.1 Pro at 49.5 percent, DeepSeek V4.1 Flash 1214 at 42.0 percent, Amazon Ergo at 38.0 percent, and Mistral Large 4 at 27.0 percent, behind Muse Wonder Full at 56.5 percent" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*CritPt v2 (hard subset) research-level physics reasoning scores published by Mistral AI (December 22, 2026). Mistral 5 Flash (422B) jumps 26.5 points over 1T Mistral Large 4 (27.0%) and leads open-weight rivals including 2.8T Kimi K3.1 Pro (49.5%) and DeepSeek V4.1 Flash 1214 (42.0%), trailing Muse Wonder Full (56.5%).*

<img src="/images/mistral-discovery/riemann-bench-v1-1.png" alt="Mistral AI bar chart for Riemann-bench v1.1 showing Mistral 5 Flash 422B at 73.3 percent run on Surge Terminus 2 harness compared against Surge AI December 21 2026 leaderboard scores for Gemini 4 Argon at 74.4 percent, Claude Fable 5.1 at 71.2 percent, Muse Wonder Full at 63.2 percent, Kimi K3.1 Pro at 60.8 percent, Amazon Ergo at 41.6 percent, DeepSeek V4.1 Flash 1017 at 38.4 percent, and Mistral Large 4 at 20.0 percent" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Riemann-bench v1.1 scores published by Mistral AI (December 22, 2026): Mistral ran Mistral 5 Flash on the Surge Terminus 2 harness at max reasoning (73.3%) and plotted peer scores from the December 21, 2026 Surge AI leaderboard, including DeepSeek V4.1 Flash 1017 (38.4%) rather than the December 14 checkpoint.*

- **Baseline versions lag the latest proprietary and open checkpoints.** Both charts benchmark Mistral 5 Flash against **Claude Fable 5.1** (`52.5%` on CritPt v2 Hard, `71.2%` on Riemann-bench v1.1); Anthropic's newer [Claude Fable 5.2](/tutorials/claude-fable-5-2/) and Claude Opus 5.6 are absent. On Riemann-bench v1.1, DeepSeek is plotted using its older `1017` checkpoint (`38.4%`) instead of the `1214` release (`42.0%` on CritPt), and Flash's `73.3%` comes from Mistral's own run on Surge's Terminus 2 harness alongside peer numbers copied from the December 21 Surge AI leaderboard. Even under those caveats, Flash's 26.5-point jump over 1T Mistral Large 4 on CritPt and 53.3-point jump on Riemann-bench confirm substantial gains over Mistral's prior generation—at one-seventh the parameter count of 2.8T [Kimi K3.1 Pro](/tutorials/kimi-k3-1-pro/).
- **MathArena confirms open-weight strength alongside a clear gap to top closed models.** Live MathArena.ai runs (Mistral Vibe harness `v2.26.1`, `max` reasoning effort, `1M` context window, checked December 24, 2026) evaluate both models across `BrokenArXiv` and `ArXivMath` monthly competitions:

| MathArena.ai metric (live Dec 24, 2026) | Mistral 5 Flash Preview (`max`) | Mistral 5 Nano Preview (`max`) | Key operational takeaway |
|---|---|---|---|
| **Expected Performance / Overall Rank** | **51.5%** (`#18`) | 46.6% (`#22`) | Strong open-weight tier; trails top proprietary frontier models |
| **Expected Cost / Problem** | `$0.61` | `$0.57` | Nearly identical overall spend despite 2× API price gap |
| **OverallBrokenArXiv** (accuracy / rank) | **66.32% ± 7.14%** (`6/10`) | 62.40% ± 7.31% (`7/10`) | Flash uses `149,544` output tokens (`$0.34`); Nano uses `211,618` (`$0.23`) |
| **OverallArXivMath** (accuracy / rank) | **49.86% ± 7.81%** (`8/11`) | 42.66% ± 7.76% (`10/11`) | Nano's `220,301` output tokens cost **`$0.58`** vs Flash's **`$0.50`** (`138,386` tok) |
| **Published API pricing (per 1M tokens)** | `$0.21` in / `$0.60` out / `$0.025` cache | `$0.105` in / `$0.30` out / `$0.0125` cache | Verbosity erases Nano's per-token discount on harder proofs |

The `OverallArXivMath` split mirrors the IMO trace audit: when a problem demands sustained multi-step proof search, Nano generates roughly `60%` more output tokens than Flash (`220k` vs `138k`), flipping per-problem API spend in Flash's favor (`$0.50` vs `$0.58`) while delivering `7.2` percentage points higher accuracy.

## Mistral Discovery physical simulation architecture: NQS, PAdaNorm, and WebGPU {#mistral-discovery-physics-architecture}

The **Mistral AI for science** roadmap separates itself from pure literature-automation tools by investing in neural physical simulators, yet its deliverables sit at three distinct maturity stages: three arXiv preprints, one MIT-licensed WebGPU sandbox, and an early-stage CERN letter of intent.

| Project / Artifact | Partners & Team | Technical mechanism & measured scope | Maturity & availability (Dec 24, 2026) |
|---|---|---|---|
| **Quasiparticle NQS** (`arXiv:2612.08449`) | École Polytechnique (`Baldelli`, `Vicentini`) | Vision Transformer ground state + String Bond State head; Hamiltonian projected onto a single head tensor's tangent space for a linear eigenvalue solve. Dynamical Structure Factor validated up to `48×48` square-lattice Heisenberg and `N = 1,728` triangular-lattice spins | Preprint v2 (Dec 12, 2026); not peer-reviewed |
| **Foundation NQS** (`arXiv:2612.15105`) | École Polytechnique (`Shokry` et al.) | Differentiable Foundation Neural Quantum States computing fidelity susceptibility across transverse field `h` and interaction exponent `α` in long-range Ising chains; shows quantum geometric tensor approaches rank-one for `α ≳ 3/2` | Preprint v1 (Dec 9, 2026); not peer-reviewed |
| **PAdaNorm PDE Surrogate** (`arXiv:2610.14687`) | ASML + **Mistral AI Applied Science** (`Gottlob` et al.) | Patchwise Adaptive Normalization partitions static exogenous fields (medium density, obstacles) into tokens aligned with state patches inside a Walrus-style transformer. Matches or cuts 60-step rollout RMSE by up to **`16%`** across 3 PDE families; caches static embeddings to cut inference FLOPs per step by up to **`36%`** | Preprint v1 (Oct 10, 2026); parameter-matched baseline comparisons |
| **`quasi2d-webgpu` sandbox** | Mistral Discovery (PhD student + `vibe-cli` / Flash) | TypeScript + WebGPU (`fft.ts`, `simulation-shaders.ts`, `simulation.ts`, `renderer.ts`) implementing stochastic hydrodynamics (`arXiv:1802.07356`) with custom GPU FFT, simulating hundreds of thousands of particles in real time + Playwright SwiftShader physics tests | **Shipped MIT code** in release repo (Dec 22, 2026) |
| **Crashtral** | Mistral AI for Engineering | 1.5B physics foundation model (Armadillo architecture) predicting automotive crash deformation at millimeter scale (audited separately in [our Crashtral benchmark review](/tutorials/crashtral-benchmarks/)) | Shipped engineering model (prior release) |
| **Large Physics Model (LHC)** | CERN (Oct 15, 2026 announcement) | Planned single pretrained foundation model trained on billions of simulated LHC proton-proton collisions across CERN's `~1 exabyte` archive ahead of `10×` collision growth at HL-LHC (`~2030`) | **Statement of intent only**; no model weights or benchmarks yet |

For computational scientists evaluating the **Mistral AI science team**, two implementation details carry immediate practical weight:

- **Static-field caching solves a concrete PDE bottleneck.** In industrial fluid and lithography simulations (the ASML problem class), obstacle geometry and material properties stay fixed while velocity and pressure fields evolve across dozens of autoregressive steps. `PAdaNorm` avoids re-encoding exogenous fields at every step—cutting per-step FLOPs by up to `36%` while enforcing hard physical boundaries such as zero flow inside impenetrable porous-media solids.
- **Coding agents turn physics papers into verifiable interactive tools when paired with physics tests.** `quasi2d-webgpu` was generated from a single prompt to `vibe-cli` backed by Mistral 5 Flash pointing at `arXiv:1802.07356` (with minor visual follow-up edits). Alongside the WebGPU frontend, the repository includes a browser physics harness (`tests/physics-harness.ts` and `tests/physics-browser.ts`) running under Playwright Chromium with SwiftShader in GitHub Actions CI—a practical template for labs using coding models to build custom visualizers.

## Mistral Discovery vs Anthropic, DeepMind, and OpenAI science programs {#mistral-discovery-vs-anthropic-deepmind}

Comparing **Mistral Discovery** against rival lab science initiatives comes down to three concrete axes: whether researchers can inspect and self-host weights, whether policy gates restrict research topics, and how mathematical claims are verified.

Mistral's timing directly targeted a policy rift opened three days earlier. On December 19, 2026, Anthropic co-founder Sam McCandlish announced that Anthropic's next Opus model will block LLM pretraining research and that training adjustments since Fable 5.2 aim to keep publicly released models from advancing substantially beyond Opus 5.5 on LLM research. Mistral framed Discovery around the opposite premise—open weights, published thinking traces, and unrestricted academic access—drawing over `1,566` points and `328` comments on Hacker News within 48 hours.

| Science AI initiative | Primary technical focus | Model & trace openness | Verification standard | Notable trade-off |
|---|---|---|---|---|
| **Mistral Discovery** (Dec 2026) | Physics neural surrogates (NQS, PDEs, LHC intent) + open-weight math reasoning (`Mistral 5 Flash/Nano`) | **Open weights** (modified MIT) + **MIT traces & WebGPU code** + planned CNRS/INRIA math dataset | Unofficial `Astra 6.3` automated blind review; **no Lean formalization** | Trails top closed labs on MathArena (`#18/#22`); includes commercial partners (ASML, Samsung) |
| **Anthropic (`Claude Conjectures` / Opus policy)** | Wet-lab hypothesis generation & frontier reasoning ([Claude Conjectures architecture](/tutorials/claude-conjectures/)) | Proprietary API; next Opus model blocks external LLM pretraining research | Wet-lab hit rates & partner benchmarks; community Lean checks in separate efforts ([Riemann Lean proof audit](/tutorials/riemann-hypothesis-lean-proof/)) | Topic-level policy restrictions and higher API cost (`$51` IMO run on Fable 5) |
| **Google DeepMind (`Formal Papers`)** | Formalized mathematics, PaperLib, and theorem proving ([DeepMind Formal Papers audit](/tutorials/deepmind-formal-papers/)) | Closed frontier models with selected public formal libraries | **Machine-checked Lean verification** for formal claims | Stronger proof certainty than informal LLM grading, narrower open-weight self-hosting |
| **OpenAI (`Voyager` partnerships)** | Co-developing frontier scientific capabilities with institutional/enterprise partners | Proprietary models; learnings fold back into OpenAI's closed stack | Partner-scoped evaluations | Hacker News reviewers noted similar institutional-plus-industry partnership structure, minus open weights |

The sharpest contrast is **proof verification vs accessibility**. Google DeepMind's formal-math pipeline emphasizes machine-checked Lean proofs, which eliminates judge-model hallucination. Mistral Discovery's December release prioritizes raw transparency—publishing 40 verbatim JSONL solver transcripts so mathematicians can inspect failures like Nano's false length equality on IMO `P2` or Flash's rejected Putnam `D3` argument—while leaving formal verification to downstream users.

## Mistral Discovery licensing and access limits: MIT code vs $1B weights {#mistral-discovery-licensing-limits}

Organizations adopting **Mistral AI for science** tools need to separate two different licenses: the Discovery code and trace repository is standard **MIT**, while the underlying **Mistral 5 Flash and Nano model weights** carry a **modified MIT license** with commercial thresholds.

- **Research code and traces (`mistral-5-discovery-release-20261222`)**: Standard MIT License. Academic groups, startups, and industrial R&D labs can redistribute, fine-tune evaluation harnesses on, or embed `quasi2d-webgpu` and the 40 `maths_traces` JSONL files without revenue caps.
- **Model weights (`Mistral 5 Flash` 422B and `Mistral 5 Nano` 95B)**: Modified MIT terms require a commercial agreement with Mistral AI for **Model-as-a-Service (MaaS)** providers and any organization exceeding **`$1 billion` in trailing 12-month revenue** (documented across our [Mistral 5 Flash](/tutorials/mistral-5-flash-benchmark/) and [Best Open Weight Models](/tutorials/best-open-weight-models/) audits). Universities, public institutes (CNRS, INRIA, CERN), and sub-`$1B` startups fall outside the revenue trigger; large pharmaceutical, semiconductor, and industrial R&D divisions above `$1B` do not.
- **Workflow tooling friction**: In Hacker News feedback on the launch, developers praised Mistral's non-US, non-China open-weight positioning while flagging that Mistral's consumer Pro subscription currently binds coding-agent usage to Mistral's own Vibe client instead of letting subscribers authenticate third-party harnesses such as OpenCode or Pi. Self-hosting `Mistral 5 Nano` locally (`95B` total, `7B` active) or calling the pay-as-you-go API (`$0.105/$0.30` per 1M tokens) avoids that client lock-in.

For academic labs and sub-`$1B` engineering teams, the split between Mistral's two models is clear: call `Mistral 5 Flash` via API for hard multi-step proofs (where lower verbosity beats Nano on both accuracy and spend), reserve `Mistral 5 Nano` for air-gapped single-GPU self-hosting, and treat the released `maths_traces` JSONL files and `PAdaNorm` / `NQS` preprints as inspectable research artifacts awaiting peer review and formal Lean checking.

## References {#references}

1. Mistral AI, *Mistral Discovery: Frontier AI in the hands of scientists* (December 22, 2026): [https://mistral.ai/news/mistral-discovery/](https://mistral.ai/news/mistral-discovery/)
2. Mistral AI, *mistral-5-discovery-release-20261222 (`maths_traces` & `quasi2d-webgpu`, MIT License)* (December 22, 2026): [https://github.com/mistral/mistral-5-discovery-release-20261222](https://github.com/mistral/mistral-5-discovery-release-20261222)
3. MathArena.ai, *Live Competition Evaluations for Mistral 5 Flash Preview & Mistral 5 Nano Preview* (checked December 24, 2026): [https://matharena.ai/models](https://matharena.ai/models)
4. Emmanuel Gottlob, Hugo Thimonier et al. (ASML / Mistral Applied Science), *One-Way Coupling via Patchwise Adaptive Normalization in Transformer Surrogates*, arXiv:2610.14687 (October 10, 2026), and Niccolò Baldelli & Filippo Vicentini, *Large scale spectroscopy of quantum matter with quasiparticle neural quantum states*, arXiv:2612.08449v2 (December 12, 2026): [https://arxiv.org/abs/2610.14687](https://arxiv.org/abs/2610.14687)
5. CERN, *CERN and Mistral join forces to accelerate AI for science* (October 15, 2026): [https://home.cern/cern-and-mistral-join-forces-to-accelerate-ai-for-science/](https://home.cern/cern-and-mistral-join-forces-to-accelerate-ai-for-science/)
