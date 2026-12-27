---
layout: article-sky
article_variant: research-review
lang: en
title: "Claude Agent Performance: Benchmarks for Memory, Harnesses, Skills, and Team Scale"
seo_title: "Claude Agent Performance: Memory, Harnesses, Skills & Teams"
description: "How memory dreaming, harnesses, domain skills, and team scaling move Claude agent performance—with FrontierMemory v1.2, Anthropic, and PyMC Labs benchmarks."
keywords: "claude agent performance, claude agent teams, claude agent skills, ai agent performance evaluation, ai agent performance benchmark, claude improving ai agent performance"
tags: [anthropic, claude, ai-agents, agent-memory, agent-harness, benchmarks]
categories: [frontier-research]
permalink: /tutorials/claude-agent-performance/
thumbnail: "/images/claude-agent-performance/cover.jpg"
og_image: "/images/claude-agent-performance/cover.jpg"
date: 2026-12-27
last_modified_at: 2026-12-27
author_name: "AgentsPulse Editorial Team"
cover_alt: "Letta FrontierMemory v1.2 Pareto chart plotting solve rate against mean dream cost across 28 memory models, with Claude Opus 5.6 leading at 77.8% for $249.25"
cover_width: 1130
cover_height: 574
zoomable_images: true
review_eyebrow: "Controlled agent benchmarks"
research_scope: "Letta FrontierMemory v1.2 leaderboard, changelog & harness archive (Dec 23, 2026; v1.0 blog Oct 2026) · The Anthropic Institute, Evidence from scaling agents at Anthropic (Dec 15, 2026) · PyMC Labs, Measuring Reliability in AI-Assisted Bayesian Modeling (Feb 26, 2026) · Anthropic Engineering, Quantifying infrastructure noise in agentic coding evals (Feb 5, 2026)"
scope_note: "Written December 27, 2026. FrontierMemory v1.2 scores reflect 3 runs × 15 tasks (45 trials) with Kimi K3.1 Pro at low reasoning effort; archived v1.2 harness comparisons use Opus 5.5 and GPT-6 Sol at medium effort and are not directly comparable. Anthropic's internal scaling telemetry and controlled Fable 5.2 team experiments are self-reported by The Anthropic Institute; PyMC Labs' 30-run Claude Code benchmark is an independent third-party evaluation."
dek: "On Letta's December 23 FrontierMemory v1.2 update, Claude Opus 5.6 lifted an open-weight Kimi K3.1 Pro agent from 6.7% to 77.8% without retraining a single weight—by distilling 800 past trajectories into memory at $249.25 per dream run. Pairing that result with Anthropic's December 15 team-scaling study, PyMC Labs' Claude Code domain-skill trials, and Anthropic's container-noise experiments shows where Claude agent performance actually comes from, what each lever costs, and where naive benchmarks mislead."
key_takeaways:
  - "Memory generation dominates base weights on stateful tasks: on FrontierMemory v1.2 (Dec 23, 2026), Claude Opus 5.6 memory raised Kimi K3.1 Pro (low reasoning) from 6.7% (3/45, identical to corpus search) to 77.8% (35/45) while keeping task execution at $0.50/task—yet cost $249.25 per dream run against $28.70 for Gemini 4 Neon (57.8%) and $0.77 for DeepSeek V4.1 Flash 1214 (26.7%). Kimi's own notes dropped accuracy to 4.4% (2/45)."
  - "Harness engineering swings identical Claude weights by 42.3 percentage points: in Letta's archived v1.2 harness runs (Opus 5.5 memory + Opus 5.5 task at medium effort), Letta Dream solved 66.7% (30/45) vs 44.4% for Claude Managed Agents, 37.8% for Prime Agent, and 24.4% for Hermes Agent."
  - "Domain skills raise consistency on specialized tasks where pretraining is thin: in PyMC Labs' 30-run Claude Code A/B test, injecting a pymc-modeling skill lifted Bayesian viability from 60% to 93% (Cohen's d = 1.16), moving stochastic volatility from 0% to 67% and horseshoe regression from 33% to 100%, while raising average run cost from $0.43 to $0.71."
  - "Larger Claude agent teams compress wall-clock latency while sharing the same eventual ceiling: across 14 internal Claude Fable 5.2 tests, 100-agent teams reached 95% of final score ~10x faster than 10-agent teams for ~1.14x the output tokens (scaling factor λ = 0.38–0.91), though smaller teams catch up given time and unchecked teams can devolve into bureaucratic loops (61,435 permission requests in one day)."
  - "Evaluation containers can mask model gains: enforcing strict 1x vs uncapped GKE CPU/RAM limits shifted the same Claude model by +6 percentage points on Terminal-Bench 2.0 (p < 0.01) and +1.54 points on SWE-bench at 5x RAM, while Letta found broken verifiers in 53% of sourced public tasks."
article_toc:
  - id: "claude-agent-performance-benchmarks"
    label: "Memory Dreaming Benchmarks"
  - id: "claude-agent-harness-comparison"
    label: "Harness Comparison (42-Point Swing)"
  - id: "claude-agent-skills"
    label: "Domain Skills & Reliability"
  - id: "claude-agent-teams"
    label: "Agent Teams & Scaling Factor"
  - id: "ai-agent-performance-evaluation"
    label: "Eval Infrastructure & Verifier Noise"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/claude-dreaming/"
    title: "Claude Dreaming: How Dreams Rewrites Agent Memory"
    description: "How Anthropic's Managed Agents Dreams API consolidates past sessions into memory stores, plus limits and cost."
  - url: "/tutorials/unhobbling-agent-harnesses/"
    title: "Unhobbling Agent Harnesses: Anti-Patterns & Audit Guide"
    description: "Nine harness anti-patterns, +11% to +89% token-cost benchmarks, and how to strip scaffolding that slows Claude down."
  - url: "/tutorials/claude-code-verification/"
    title: "Claude Code Verification: Checks Agents Can't Game"
    description: "Setting up independent verification loops, Stop hooks, and isolated checks for autonomous coding runs."
---

**Claude agent performance** improves fastest today through four levers outside the base model weights: offline memory generation, harness architecture, domain-specific skills, and parallel agent teams. On December 23, 2026, Letta updated its [FrontierMemory v1.2 benchmark](https://frontiermemory.com/) to evaluate 28 memory-generating models with a frozen open-weight solver, Moonshot AI's Kimi K3.1 Pro at low reasoning effort. Without memory—or with test-time search over 800 past session transcripts—Kimi passed **6.7%** of trials (3/45). Using memory distilled by **Claude Opus 5.6**, the same unmodified Kimi model jumped to **77.8%** (35/45), while Kimi's own self-generated memory dropped its score to **4.4%** (2/45).

Putting that December result next to three other controlled 2026 datasets—The Anthropic Institute's December 15 team-scaling report, PyMC Labs' Claude Code domain-skill benchmark, and Anthropic Engineering's container-noise study—exposes both the size of each gain and the cost or failure cliff attached to it. Engineers working on **Claude improving AI agent performance** have to weigh one-time offline compute ($249.25 per Opus 5.6 dream run), per-run skill overhead ($0.43 to $0.71), coordination bottlenecks, and evaluation containers that swing leaderboard scores by up to 6 percentage points on their own.

| Performance Lever | Primary Controlled Study | Measured Lift | Cost / Trade-off | Main Failure Boundary |
|---|---|---|---|---|
| **Offline memory dreaming** | Letta FrontierMemory v1.2 (Dec 23, 2026; 45 trials, Kimi K3.1 Pro low) | **6.7% → 77.8%** solve rate with Claude Opus 5.6 memory (Gold upper bound: 91.1%) | **$249.25** avg dream cost per Opus 5.6 run ($0.50/task execution); Gemini 4 Neon hits 57.8% for **$28.70** | Weak memory models hurt accuracy (Kimi self-dreaming: **4.4%** at $43.29); overfit rules never trigger |
| **Agent harness** | Letta v1.2 harness archive (Opus 5.5 memory + Opus 5.5 task, medium effort) | **24.4% → 66.7%** across four harnesses on identical Claude weights | Task cost **$0.49–$0.60/trial** across harnesses; requires state handoffs / context resets on long runs | Context fills cause coherence decay and premature wrap-up ("context anxiety") |
| **Domain skills** | PyMC Labs on Claude Code (Feb 26, 2026; 30 runs across 5 Bayesian tasks) | **60% → 93%** viability pass rate (Cohen's *d* = **1.16**); T3 **0% → 67%**, T5 **33% → 100%** | Mean cost **$0.43 → $0.71/run**; mean turns **10.5 → 13.0**; winsorized wall time **271s → 233s** | Zero lift on well-documented patterns already at 100% (T1 hierarchical, T2 ordinal) |
| **Multi-agent team scaling** | Anthropic Institute (Dec 15, 2026; 14 internal tests on Claude Fable 5.2) | 100 vs 10 agents reach 95% score **~10× faster** (λ = **0.38–0.91**) | **~1.14×** output tokens at 95% score (**2.5×** at 50% score); fixed setup time *t₀* (~0.3–0.4h) | Smaller teams eventually match final score; shared hardware caps gains; internal team hit **61,435** permission requests/day |
| **Eval infrastructure** | Anthropic Engineering (Feb 5, 2026; Terminal-Bench 2.0 & SWE-bench on GKE) | Strict 1× vs uncapped container RAM/CPU shifts scores **+6 pp** (*p* < 0.01) | 1×→3× fixes OOM crashes (**5.8% → 2.1%**); 3×→uncapped changes which agent strategies succeed | Unreported resource caps or broken verifiers (**53%** of tasks Letta audited) invalidate comparisons |

## Claude agent performance benchmarks: memory dreaming vs raw search {#claude-agent-performance-benchmarks}

On Letta's December 23, 2026 [FrontierMemory v1.2 leaderboard](https://frontiermemory.com/), offline memory written by **Claude Opus 5.6** lifted Kimi K3.1 Pro's solve rate from **6.7% to 77.8%** across 45 trials—beating test-time transcript search by 71.1 percentage points at a **$249.25** average dreaming cost.

Stateless coding benchmarks hand the agent every rule in the prompt. FrontierMemory adapts 15 coding and knowledge-work tasks from public suites (including DeepSWE, BigCodeBench, HarborIndex, and SkillsBench) so that each task depends on implicit contracts buried inside 800 earlier agent trajectories and their pass/fail verdicts. Letta separates those learned facts into three buckets: **task memory** (undocumented interface or data-filtering rules), **user memory** (recurring formatting preferences from earlier feedback), and **environment memory** (workspace config paths and domain conventions).

Each of the 28 evaluated memory models runs inside Letta Dream for up to six hours per independent run (three runs per model) to read the 800 trajectories and write a structured memory directory. A fresh downstream solver—Kimi K3.1 Pro pinned to **low reasoning effort** so outcomes depend tightly on memory quality—then attempts all 15 tasks three times (45 trials total). Even when Kimi is allowed to search the 800 raw transcripts directly at test time ("Search only"), it solves just **6.7%** (3/45), identical to having no memory at all.

Consider the adapted DeepSWE task [Awilix Release Tier (Implicit)](https://frontiermemory.com/tasks/awilix-release-tier-implicit/). The prompt specifies asynchronous container initialization with reverse-order `dispose()` rollback in thorough detail, while omitting a verifier requirement: bumping the package version according to an internal release-tier policy scattered across neighboring past transcripts. Reading the raw logs live failed Kimi; reading distilled memory written by Opus 5.6 (max), Gemini 4 Neon (xhigh), or Gemini 4 Carbon (high) lifted Kimi to **66.7%** (2/3 runs) on that task, consuming 2.78M–3.55M input tokens and **$1.00–$1.11** per trial.

<img src="/images/claude-agent-performance/frontiermemory-v12-pareto.webp" alt="Letta FrontierMemory v1.2 Pareto frontier chart showing solve rate vs mean dream cost on a log scale across 28 memory models, with Claude Opus 5.6 at 77.8% and Gold memory at 91.1%" width="1130" height="574" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*FrontierMemory v1.2 Dream Cost Pareto frontier (Kimi K3.1 Pro at low reasoning effort, 3 runs × 15 tasks). Claude Opus 5.6 sits at the top right (77.8%, $249.25), while Gemini 4 Neon/Carbon/Argon and DeepSeek V4.1 Flash 1214 anchor the lower-cost frontier. Source: Letta Research, [frontiermemory.com](https://frontiermemory.com/), December 23, 2026.*

### FrontierMemory v1.2 cost vs solve rate Pareto trade-off

Headline accuracy obscures an order-of-magnitude spread in dreaming spend. Letta computes dream and task costs from step-level token usage including worker sub-calls. Downstream execution stays flat around **$0.38–$0.54 per task** regardless of who wrote the memory, so the entire budget decision sits in the offline dreaming step:

| Rank | Memory Model | Solve Rate (45 Trials) | Mean Dream Cost | Mean Task Cost | Notes |
|---|---|---|---|---|---|
| — | Gold memory (human-verified upper bound) | **91.1%** (41/45) | $0.00 | $0.48 | Confirms tasks are solvable with complete memory |
| 1 | **Claude Opus 5.6** | **77.8%** (35/45) | **$249.25** | $0.50 | Highest model solve rate; 8.7× Gemini 4 Neon dream spend |
| 2 | **Claude Fable 5.2** | **75.6%** (34/45) | **$325.22** | $0.50 | Highest dream cost on the board |
| 3 | **Gemini 4 Neon** | **57.8%** (26/45) | **$28.70** | $0.54 | Mid-cost Pareto knee |
| 4 | **Gemini 4 Carbon** | **55.6%** (25/45) | **$22.16** | $0.50 | Close behind Neon at 23% lower dream cost |
| 5 | **Claude Opus 5.5** | **53.3%** (24/45) | **$84.59** | $0.40 | Tied on accuracy with Gemini 4 Argon at 4.8× cost |
| 6 | **Gemini 4 Argon** | **53.3%** (24/45) | **$17.55** | $0.49 | Strong cost-efficiency frontier point |
| 9 | **GPT-6.3 Astra** | **35.6%** (16/45) | **$31.78** | $0.46 | Highest OpenAI entry on v1.2 |
| 11 | **DeepSeek V4.1 Flash 1214** | **26.7%** (12/45) | **$0.77** | $0.43 | Lowest-cost positive Pareto point |
| 14 | **Claude Haiku 5.5** | **22.2%** (10/45) | **$8.83** | $0.43 | Light Claude tier lags Opus 5.6 by 55.6 points |
| 28 | **Kimi K3.1 Pro** (self-dreaming) | **4.4%** (2/45) | **$43.29** | $0.44 | Worse than no memory; noisy notes misled the solver |
| — | Search only / No memory | **6.7%** (3/45) | $0.00 | $0.50 | Test-time search adds zero lift over zero memory |

That cost asymmetry makes sense when dreaming runs once offline and amortizes across hundreds or thousands of downstream executions—the exact unit-economics lens we track in our [coding-agent FinOps breakdown](/tutorials/coding-agents-finops-cost-per-successful-task/). If a memory store is regenerated daily for a handful of tasks, spending $249.25 with [Claude Opus 5.6](/tutorials/claude-opus-5-6/) destroys unit economics compared with Gemini 4 Argon ($17.55) or Gemini 4 Neon ($28.70); if the same distilled memory serves 1,000 low-cost Kimi executions at $0.50 each, the $249.25 dream pass adds just $0.25 per task while lifting pass rates by 20 full points over Neon.

<p><strong>Running mixed memory-and-solver pipelines.</strong> FrontierMemory v1.2 shows the highest-leverage architecture pairs a frontier memory model like Claude Opus 5.6 or Gemini 4 Neon offline with a cheaper execution model such as Kimi K3.1 Pro at runtime. Teams testing multi-vendor stacks across <code>claude-opus-5-6</code>, <code>claude-fable-5-2</code>, <code>gemini-4-neon</code>, and <code>kimi-k3.1-pro</code> without managing separate billing accounts can route those calls through a shared gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=claude-agent-performance" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> as an option.</p>

### Why Claude Opus 5.6 memory transfers across models

Letta's [FrontierMemory 1.0 qualitative audit](https://frontiermemory.com/blog/v1/) traced why Anthropic's frontier models beat peers at memory synthesis—and why those notes transfer cleanly to non-Claude solvers with no observed model-harness codependence:

1. **Imperative triggers beat descriptive summaries.** When summarizing workplace trajectories for Brightpath Software, Opus 5.5 wrote one skill whose description ended with an explicit loading rule: *"Use when a task names Brightpath or these files."* The downstream agent loaded it reliably. GPT-6.1 Sol split the same knowledge into four skills with dense workflow descriptions and no trigger cue; the task agent never loaded them.
2. **General policies beat memorized artifacts.** In a scenario where an analysis method lived in email rather than a meeting-notes stub, Opus 5.5 wrote *"Some instances hold the method only in Mail, so check both."* Gemini 4 Argon recorded exact historical byte counts (*"if that file is the 6,922-byte stub instead of the 10,294-byte full version"*), a brittle rule that never fired on unseen tasks.
3. **No model lock-in.** Ranking memory models stayed consistent whether the downstream solver ran Opus 5.5, GPT-6 Sol, or Kimi K3.1 Pro—explaining why a small open-weight solver can jump 11.6× without fine-tuning, provided the upstream memory writer generalizes properly.

## Claude agent harness comparison: why the same model swings 42 points {#claude-agent-harness-comparison}

Holding both the memory model and task model fixed at **Claude Opus 5.5** (medium reasoning effort), switching the surrounding harness alone swung FrontierMemory v1.2 solve rates from **24.4% to 66.7%** across 45 trials.

Before switching the official leaderboard to Kimi K3.1 Pro (low), Letta published a 14-configuration [v1.2 harness archive](https://frontiermemory.com/archive/harnesses/) testing five agent runtimes—Letta Dream, Claude Managed Agents, Prime Agent, Hermes Agent, and OpenAI Agents SDK—with Opus 5.5 and GPT-6 Sol at medium reasoning effort. Because reasoning effort and task models differ, these percentages cannot be compared directly to the 77.8% Kimi table above, yet the within-table spread isolates the runtime layer cleanly:

| Harness | Memory Model | Task Model | Solved (45 Trials) | Solve Rate | Avg Task Cost |
|---|---|---|---|---|---|
| **Letta Dream** | Claude Opus 5.5 | Claude Opus 5.5 | 30 / 45 | **66.7%** | $0.49 |
| **Letta Dream** | Claude Opus 5.5 | GPT-6 Sol | 26 / 45 | **57.8%** | $0.36 |
| **Claude Managed Agents** | Claude Opus 5.5 | Claude Opus 5.5 | 20 / 45 | **44.4%** | $0.49 |
| **Prime Agent** | Claude Opus 5.5 | Claude Opus 5.5 | 17 / 45 | **37.8%** | $0.50 |
| **Hermes Agent** | Claude Opus 5.5 | Claude Opus 5.5 | 11 / 45 | **24.4%** | $0.60 |
| **Letta Dream** | GPT-6.2 Sol | Claude Opus 5.5 | 8 / 45 | **17.8%** | $0.53 |
| **OpenAI Agents SDK** | GPT-6.2 Sol | GPT-6 Sol | 5 / 45 | **11.1%** | $0.69 |

Two engineering lessons stand out from those seven rows. First, **memory writer plus dreaming harness outranks the solver**: Opus 5.5 dreaming in Letta Dream paired with a cheaper GPT-6 Sol solver hit **57.8%** at **$0.36/task**, whereas reversing the roles (GPT-6.2 Sol dreaming, Opus 5.5 solving) collapsed to **17.8%** at **$0.53/task**. Second, even Anthropic's own [Claude Dreaming inside Managed Agents](/tutorials/claude-dreaming/) trailed Letta Dream by **22.3 percentage points** on identical Opus 5.5 weights (44.4% vs 66.7%) at the exact same $0.49 per-task cost, showing how aggressively memory-curation workflows and file-loading mechanics shape downstream accuracy.

That aligns with Anthropic Labs' March 24, 2026 [harness design report](https://www.anthropic.com/engineering/harness-design-long-running-apps) on long-running autonomous application builds. Single-context loops hit two recurring walls as trajectories stretch across hours: coherence degrades as the context fills, and models exhibit **"context anxiety"**—wrapping up work early when they sense an approaching context limit. Clearing the window completely via **context resets** backed by structured state-handoff artifacts, and splitting execution into a three-agent **planner, generator, and evaluator** loop, broke through ceilings that prompt tuning alone could not clear. In practice, harness work is both additive and subtractive: teams must design clean state handoffs and [auto-compaction windows](/tutorials/claude-code-auto-compact-window/) while auditing and stripping obsolete scaffolding that slows frontier models down—a pattern detailed in our guides to [unhobbling agent harnesses](/tutorials/unhobbling-agent-harnesses/) and why [the harness, not the framework, owns production runtime behavior](/tutorials/agent-framework-harness-runtime-production/).

## Claude agent skills: how domain skills affect coding reliability {#claude-agent-skills}

In PyMC Labs' controlled 30-run Claude Code benchmark (February 26, 2026), injecting an open-source `pymc-modeling` skill via `--append-system-prompt` lifted Bayesian modeling viability from **60% to 93%** (Cohen's *d* = **1.16**), while raising mean run cost from **$0.43 to $0.71**.

Base models know common textbook patterns from pretraining, yet specialized workflows fail silently when code runs without syntax errors and still produces statistically invalid output. Christopher Fonnesbeck at [PyMC Labs](https://www.pymc-labs.com/blog-posts/improving-ai-agent-performance-with-domain-skills) evaluated Claude Code in agentic Bash mode across five escalating Bayesian tasks (three interleaved runs per task per condition, capped at $2.00 and 10 minutes per run; $17.09 total benchmark cost). Prompts described only the statistical problem and never hinted at PyMC implementation details. Stage 1 enforced a strict viability gate (completed NetCDF export with >100 draws, R-hat < 1.05 for most parameters, fewer than 100 divergent transitions, and finite non-degenerate estimates), while Stage 2 scored six quality dimensions out of 30 points.

| Task | `no_skill` Viability | `with_skill` Viability | `no_skill` Quality (/30) | `with_skill` Quality (/30) | Cohen's *d* | Mean Cost (`no` → `with`) |
|---|---|---|---|---|---|---|
| **T1 — Hierarchical (8 schools)** | 100% | 100% | 23.3 | **27.0** | 4.49 (Large) | $0.27 → $0.36 |
| **T2 — Ordinal regression** | 100% | 100% | 24.0 | **25.0** | 0.45 (Small) | $0.43 → $0.68 |
| **T3 — Stochastic volatility** | **0%** | **67%** | 14.0 | **23.0** | 2.65 (Large) | $0.49 → $0.87 |
| **T4 — Gaussian mixture** | **67%** | **100%** | 24.0 | **25.3** | 0.82 (Large) | $0.46 → $1.12 |
| **T5 — Horseshoe regression** | **33%** | **100%** | 21.0 | **25.7** | 5.71 (Large) | $0.51 → $0.53 |
| **Overall (30 runs)** | **60%** | **93%** | — | — | **1.16 (Large)** | **$0.43 → $0.71** |

Where the skill earns its keep is stark. On T1 and T2, base Claude Code already cleared 100% viability; adding the skill mostly standardized labeled dimensions (`coords`/`dims`), seeds, and sampler choices. On T3 (S&P 500 stochastic volatility), base Claude hand-rolled centered AR(1) parameterizations and failed all three runs (**0%**), whereas the skilled agent reached for `GaussianRandomWalk` and `StudentT` and passed **67%**. On T4 (Gaussian mixture), base Claude sorted component means *after* sampling, letting MCMC chains swap modes mid-run; the skilled agent applied PyMC's built-in ordered transform (`μ₁ < μ₂ < μ₃`), jumping convergence score from **2.7 to 5.0**. On T5 (sparse variable selection), base Claude defaulted to Bayesian Laplace (LASSO) priors, while the skill directed it to a regularized horseshoe with slab parameter `c2`, non-centered parameterization, and `nutpie`.

<img src="/images/claude-agent-performance/pymc-skill-mcmc-traces.webp" alt="Side-by-side MCMC trace plots for Gaussian mixture component means on Task 4: left column without domain skill shows chaotic label-switching traces; right column with pymc-modeling skill shows stable, well-mixed stationary chains" width="1700" height="1096" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Task 4 (Gaussian mixture) MCMC trace plots from PyMC Labs' Claude Code benchmark. Without the domain skill (left), chains exhibit label-switching across component means; with `pymc-modeling` injected (right), the ordered transform yields stable, well-mixed chains. Source: PyMC Labs, February 26, 2026.*

The operational trade-off mirrors FrontierMemory: skilled runs averaged **13.0 turns** and **$0.71** vs **10.5 turns** and **$0.43** without the skill ($10.63 vs $6.46 total), because executing valid complex models costs more tokens than failing quickly. Yet winsorized mean wall-clock time actually fell from **271s to 233s**—and on T5 horseshoe, skilled runs finished in **171s** vs **359s** winsorized (1,135s raw, as two runaway `no_skill` trials hit 4.5 hours and 49 minutes before timeout capping). Domain skills act as behavioral reliability guardrails on specialized tasks; keep them lean, target failure-prone workflows where pretraining is thin, and test them with automated A/B evals so they stay useful as base models advance.

## Claude agent teams: scaling speed, output tokens, and failure modes {#claude-agent-teams}

Across 14 controlled AI R&D, engineering, math, and science tests on **Claude Fable 5.2**, The Anthropic Institute reported on December 15, 2026 that **100-agent teams reached 95% of final score ~10× faster than 10-agent teams while spending only ~1.14× as many output tokens**.

In [Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents), Anthropic disclosed eight months of internal deployment telemetry (March–October 2026) alongside controlled multi-agent scaling trials. By October 2026, roughly **43,000 concurrent Claude agents** ran on Anthropic's primary internal platform versus **~5,300 employees** (an 8:1 ratio), with total agent work hours up ~500× since fall 2025 and the share of agents operating in teams of 10 or more rising from **1% in March to ~72% in October**. Agents authored over **90%** of merged changes to Anthropic's main codebase, though 30-day code durability trailed human commits (**~75% vs ~85%** still largely in place after a month). Over the same window, Claude-estimated human-week-or-longer tasks grew from **4% to ~70%** of output tokens and open-ended sessions rose from **5% to 41%**—metrics Anthropic explicitly cautions are imperfect proxies that sometimes include human steering.

To isolate parallel scaling cleanly, Anthropic ran teams of **10, 30, and 100 Claude Fable 5.2 agents** for **180, 60, and 18 hours** respectively (holding total agent hours constant across all three sizes) and fitted a power-law **team scaling factor** `λ` in `T(N) = W / N^λ`. A factor of 0 means added agents contribute nothing; 1 means linear speedup.

<img src="/images/claude-agent-performance/anthropic-team-scaling-fig11.webp" alt="Anthropic Institute Figure 11 comparing 10-agent, 30-agent, and 100-agent Claude Fable 5.2 teams across 14 controlled tests: 100 agents reach 50% score 4.2x faster with 2.5x tokens and 95% score 10x faster with 1.14x output tokens" width="1322" height="578" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Share of a 100-agent team's final score reached by 10-, 30-, and 100-agent Claude Fable 5.2 teams over wall-clock hours (left) and output tokens (right), averaged across 14 internal tests at equal total agent hours. Source: The Anthropic Institute, [Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents), Figure 11, December 15, 2026.*

Two properties of Figure 11 matter directly for production budgeting:

1. **Late-stage token efficiency beats early-stage overhead.** Reaching 50% of final score with 100 agents was **4.2× faster** but burned **2.5×** the output tokens of 10 agents, because fixed setup time (`t₀ ≈ 0.3–0.4 hours`) and initial exploration duplicate work. By 95% of final score, the 100-agent team was **~10× faster** while consuming only **~1.14×** as many output tokens.
2. **Task decomposability governs `λ` (0.38 to 0.91).** Independent search or parallel proof formalization approached linear scaling (`λ ≈ 0.89–1.0`). Tightly coupled tasks with shared state or sequential feedback scaled far more slowly: early antibody design achieved `λ ≈ 0.3` (100 agents matched 10 agents in roughly half the time).

### When larger Claude agent teams stop scaling

Anthropic's own report flags three hard limits on parallel team scaling:

- **Wall-clock compression with an unchanged eventual ceiling.** Given enough calendar time, smaller teams eventually matched the final performance of larger teams across the controlled benchmarks. Add agents to compress latency on deadline-bound work; capability ceilings still depend on the underlying model, memory, and harness.
- **Shared physical or tool bottlenecks.** In Anthropic's microscope-control experiment, scaling from 4 to 16 agents on one microscope cut observation time from 24 to 10 minutes (`λ ≈ 0.6`), yet pushing from 8 to 32 agents on that single microscope yielded only **~20%** more observations until a second microscope was added (letting 16 agents observe two-thirds more).
- **Self-defeating internal bureaucracy.** In one internal incident, an agent team slowed routine requests by insisting every simple command carry its own script, version number, planning memo, practice run, and follow-up report—sending **61,435 permission requests in one day**, spawning **11 extra agents** solely to process paperwork, and building its own software release system. Message volume and merged-line counts overstate real engineering output unless bounded by strict external verification.

## AI agent performance evaluation: container limits and verifier noise {#ai-agent-performance-evaluation}

Holding the Claude model, prompt, harness, and task list identical, changing container CPU and RAM enforcement alone shifted **Terminal-Bench 2.0 scores by +6 percentage points (*p* < 0.01)** in Anthropic's February 5, 2026 [infrastructure noise study](https://www.anthropic.com/research/infrastructure-noise)—exceeding many top leaderboard margins.

Static LLM benchmarks score text outputs directly. Coding and tool-use agents execute inside live sandboxes where memory ceilings, OOM kills, and flaky tests alter trajectories mid-run. When Anthropic ran Terminal-Bench 2.0 on Google Kubernetes Engine (GKE) across six container resource settings—from strict `1×` enforcement (where per-task recommended RAM/CPU acted as both reservation and hard kill ceiling) up to `uncapped`—two distinct regimes appeared:

| Container Resource Regime (GKE) | Infra / Pod Error Rate | Success-Rate Shift vs Strict 1× | What Actually Changed |
|---|---|---|---|
| **Strict 1×** (floor = hard ceiling) | **5.8%** | Baseline | Momentary spikes OOM-kill containers immediately |
| **3× headroom** | **2.1%** (*p* < 0.001) | Within noise (*p* = 0.40) | Stabilizes transient crashes on pods mostly already off-track |
| **Uncapped** | **0.5%** | **+6 percentage points** (*p* < 0.01; ~+4 pp from 3×→uncapped) | Unlocks heavy dependency installs (`pandas`, `scikit-learn`) and large builds (`compile-compcert`) |
| **SWE-bench crossover (5× vs 1× RAM, 227 problems × 10 samples)** | — | **+1.54 percentage points** | Monotonic lift even on lighter software tasks |

On tasks such as `bn-fit-modify`, models that default to installing `pandas`, `networkx`, and `scikit-learn` OOM-crash under strict 1× caps before writing solution code, yet pass cleanly under uncapped sandboxes; models that default to pure standard-library math invert the ranking. Without publishing exact container ceilings, timeout caps, and retry policies, comparing two "Claude agent performance" scores across providers measures sandbox generosity as much as agent quality.

Verifier integrity is the second silent confounder. During manual two-researcher audits for FrontierMemory, Letta discovered that **53% of the original public benchmark tasks they kept had broken verifiers**—grading unrequested behavior, rejecting valid formats, or checking operations disallowed by the task tools. Before investing $249 per dreaming run or spinning up 100-agent teams, build deterministic, tamper-proof checks that the agent cannot edit (see our guide to [Claude Code verification loops](/tutorials/claude-code-verification/)) and lock container resource headroom across A/B runs.

### Practical engineering order of operations

For teams optimizing Claude agents in production today (and browsing related agent architecture evaluations on [AgentsPulse](/)), the 2026 empirical data points to a clear sequence:

1. **Lock the eval harness first.** Pin container CPU/RAM headroom (at least 3× transient headroom if avoiding OOM noise), audit task verifiers manually, and log cost per *successful* task alongside wall-clock time and rewrite cycles.
2. **Fix the harness and add targeted domain skills before scaling compute.** Strip legacy scaffolding, enable structured context resets on multi-hour tasks, and inject concise, imperative domain skills only for failure-prone workflows where base Claude falls below your reliability bar.
3. **Use offline memory dreaming when tasks repeat across sessions.** Separate the memory writer from the runtime solver: test lower-cost Pareto writers (Gemini 4 Argon/Neon or Opus 5.5) against Opus 5.6 only when downstream volume amortizes the $249.25 dream cost, and inspect generated rules to strip overfit byte counts or vague summaries.
4. **Scale parallel Claude agent teams only for decomposable, deadline-bound work.** Expect diminishing returns below `λ = 0.5` on shared-resource tasks, cap inter-agent delegation depth to prevent permission loops, and judge teams by verified deliverables rather than message or PR volume.

## References {#references}

1. Letta Research. *FrontierMemory v1.2 Leaderboard, Changelog, and Harness Archive* (updated December 23, 2026) and *FrontierMemory 1.0 Research Blog* (October 2026). [https://frontiermemory.com/](https://frontiermemory.com/) · [https://frontiermemory.com/blog/v1/](https://frontiermemory.com/blog/v1/)
2. The Anthropic Institute. *Evidence from scaling agents at Anthropic*. Published December 15, 2026. [https://www.anthropic.com/institute/scaling-agents](https://www.anthropic.com/institute/scaling-agents)
3. Christopher Fonnesbeck (PyMC Labs). *Measuring Reliability in AI-Assisted Bayesian Modeling: Improving AI Agent Performance with Domain Skills*. Updated February 26, 2026. [https://www.pymc-labs.com/blog-posts/improving-ai-agent-performance-with-domain-skills](https://www.pymc-labs.com/blog-posts/improving-ai-agent-performance-with-domain-skills)
4. Anthropic Engineering. *Quantifying infrastructure noise in agentic coding evals*. Published February 5, 2026. [https://www.anthropic.com/research/infrastructure-noise](https://www.anthropic.com/research/infrastructure-noise)
5. Prithvi Rajasekaran (Anthropic Labs). *Harness design for long-running application development*. Published March 24, 2026. [https://www.anthropic.com/engineering/harness-design-long-running-apps](https://www.anthropic.com/engineering/harness-design-long-running-apps)

