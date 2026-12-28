---
layout: article-sky
article_variant: research-review
lang: en
title: "Grok 4.8 Benchmarks: 56.8 Artificial Analysis v5.1.1 Score, 1.8T Looped Specs, and Cost Gap"
seo_title: "Grok 4.8 Benchmarks: 56.8 Artificial Analysis Score & Audit"
description: "Grok 4.8 benchmarks checked against live Artificial Analysis v5.1.1 data: 56.8 score, 1.8T looped SFT/RL gains, Grok 4.7's $16.07 cost gap, and beta status."
keywords: "grok 4.8 benchmarks, grok 4.8 artificial analysis benchmarks, grok 4.8, grok 4.8 release date, grok 4.8 beta"
tags: [grok, spacexai, benchmarks, artificial-analysis, looped-transformer]
categories: [frontier-research]
permalink: /tutorials/grok-4-8-benchmarks/
thumbnail: "/images/grok-4-8-benchmarks/cover.jpg"
og_image: "/images/grok-4-8-benchmarks/cover.jpg"
date: 2026-12-28
last_modified_at: 2026-12-28
author_name: "AgentsPulse Editorial Team"
cover_alt: "Artificial Analysis Intelligence Index v5.1.1 bar chart shared by Elon Musk showing SpaceXAI internal Grok 4.8 1.8T frontrunner at 56.8 (#6) and Grok 4.7 at 34.4 (#26)"
cover_width: 2048
cover_height: 1002
zoomable_images: true
review_eyebrow: "Benchmark audit & architecture analysis"
research_scope: "Elon Musk X disclosures (Dec 24–27, 2026) · Live Artificial Analysis Intelligence Index v5.1.1 leaderboard & methodology (verified Dec 28, 2026 UTC) · SpaceXSI Developer Docs (docs.grok.com, verified Dec 28, 2026)"
scope_note: "Grok 4.8 is unreleased as of December 28, 2026 UTC: no grok-4.8 model ID appears on SpaceXSI's developer docs and no Grok 4.8 entry exists on Artificial Analysis's public leaderboard. All Grok 4.8, 500B, 1.8T SFT, and 1.7T SFT scores come from the internal chart Elon Musk posted on X on December 27, 2026; all competitor scores, cost-per-task, token-usage, and time-per-task metrics come directly from Artificial Analysis's live v5.1.1 JSON payload."
dek: "SpaceXAI's unreleased 1.8T looped Grok 4.8 frontrunner hits 56.8 (#6) on an Artificial Analysis Intelligence Index v5.1.1 chart posted by Elon Musk—a +22.4-point leap over Grok 4.7 (34.4), powered by a +5.5-point SFT gain from looping and +18.7 points of RL. With no live API or cost-per-task telemetry yet, the real test is whether looping fixes or worsens Grok 4.7's $16.07-per-task efficiency penalty."
key_takeaways:
  - "Elon Musk's December 27 chart places the internal 1.8T frontrunner at 56.8 (#6 against Artificial Analysis's 47 headline releases), trailing five live models led by Claude Opus 5.6 (65.23) and edging past Gemini 4 Carbon (55.32), Gemini Helium (55.31), and Claude Opus 5.5 (55.1)."
  - "The same chart exposes why SpaceXAI swapped out the planned 1.7T unlooped candidate: 1.7T SFT base scored 32.6 (#29, below Grok 4.7's 34.4, with pending tasks still open), whereas 1.8T SFT base started at 38.1 (#20) before RL added +18.7 points."
  - "A smaller internal checkpoint, d47-500B front runner (called 'Baby Grok' by Musk), reached 46.7 (#13)—12.3 points above released Grok 4.7—though SpaceXAI has announced no release commitment for it."
  - "Live Artificial Analysis v5.1.1 telemetry shows Grok 4.7 (xhigh) costs $16.07 per Intelligence Index task (126.3k output tokens, 32.4 min/task)—more expensive per task than Claude Opus 5.6 ($11.54), Gemini 4 Neon ($10.81), GPT-6.3 Astra ($8.71), and 4.2x pricier than Gemini Helium ($3.80)."
  - "As of December 28, 2026 UTC, docs.grok.com still lists grok-4.7 ($2/$6 per 1M tokens, 500k context) as the sole flagship API model, and Artificial Analysis publishes no Grok 4.8 entry."
article_toc:
  - id: "grok-4-8-artificial-analysis-benchmarks"
    label: "What the 56.8 Chart Shows"
  - id: "grok-4-8-vs-frontier-models"
    label: "Live v5.1.1 Scores & Cost Gap"
  - id: "grok-4-8-looped-architecture"
    label: "1.8T Looped vs 1.7T & 3.6T Run"
  - id: "artificial-analysis-v5-1-1-methodology"
    label: "AA v5.1.1 Methodology & Limits"
  - id: "grok-4-8-release-date-beta"
    label: "Release Date & API Status"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/claude-opus-5-6/"
    title: "Claude Opus 5.6: How to Tell If Claude Code Is Routing You to It"
    description: "Verification details for the #1 model on Artificial Analysis Intelligence Index v5.1.1 (65.23)."
  - url: "/tutorials/gpt-6-3-astra-cost/"
    title: "GPT-6.3 Astra Cost: Real Cost per Task by Effort, Caching and Rivals"
    description: "Per-task spend and token efficiency for #3 GPT-6.3 Astra ($8.71 per Intelligence Index task)."
  - url: "/tutorials/gemini-helium-benchmarks/"
    title: "Gemini Helium Benchmarks: Five Thinking Levels and Cost per Task"
    description: "How Google's $3.80-per-task model hits 55.31 on v5.1.1—setting the efficiency bar near Grok 4.8's 56.8 band."
---

**Grok 4.8 benchmarks** jumped to the center of frontier model comparisons after Elon Musk posted an internal **Artificial Analysis Intelligence Index v5.1.1** chart placing SpaceXAI's 1.8T looped candidate at **56.8**—sixth among tracked headline releases and **22.4 points** ahead of released Grok 4.7 (`34.4`). Cross-checking that screenshot against Artificial Analysis's live v5.1.1 leaderboard and SpaceXSI's developer documentation on December 28, 2026 confirms every competitor score on the chart to two decimal places, while exposing what is still missing: no public `grok-4.8` API endpoint, no independent Artificial Analysis leaderboard entry, and zero telemetry on cost per task, output tokens, or decode latency.

For engineering teams tracking frontier evaluations across [AgentsPulse's benchmark coverage](/), the missing efficiency numbers matter as much as the 56.8 headline. On Artificial Analysis's live v5.1.1 board, released `Grok 4.7 (xhigh)` lists at `$2/$6` per million tokens yet burns `$16.07` per Intelligence Index task—more than `#1` Claude Opus 5.6 (`$11.54`) and more than four times `#7` Gemini Helium (`$3.80`). Whether Grok 4.8's looped-transformer architecture trims that per-task bill or compounds it through extra per-token layer passes remains completely unverified until a callable endpoint ships.

## Grok 4.8 Artificial Analysis benchmarks: what the 56.8 chart actually shows {#grok-4-8-artificial-analysis-benchmarks}

The **Grok 4.8 Artificial Analysis benchmarks** circulating since December 27 originate from a single `2048×1002` bar chart Elon Musk posted on X in reply to Epic Games CEO Tim Sweeney, captioned *"These are the last AA benchmarks, but we've made many improvements since then."* The chart highlights six SpaceXAI entries—five unreleased internal checkpoints plus published `Grok 4.7 (xhigh)`—placed against Artificial Analysis's 47 published headline model releases without letting internal variants push each other's ranks down.

The chart's subtitle adds an explicit scope note: *"Midpoint of pending-task range (black whisker shows exact [min, max] bounds)."* On the `2048×1002` image itself, `1.7T SFT base` (`32.6`) displays a clearly visible black error whisker at the top of its bar indicating unfinished evaluation tasks, whereas `1.8T frontrunner` (`56.8`), `d47-500B front runner` (`46.7`), `d47-1224-soup (-a)` (`43.1`), and `1.8T SFT base` (`38.1`) show no visible pending-task whisker.

| SpaceXAI Entry on Musk's Chart | AA v5.1.1 Score | Placement vs. 47 Headline Models | Delta vs. Grok 4.7 | Pending Whisker Visible | Public Status (Dec 28, 2026) |
|---|---:|---:|---:|---|---|
| **`1.8T frontrunner`** (Grok 4.8 candidate) | **56.8** | **#6** | **+22.4** | No | Unreleased internal checkpoint |
| **`d47-500B front runner`** ("Baby Grok") | **46.7** | **#13** | **+12.3** | No | Unreleased; no launch commitment |
| **`d47-1224-soup (-a)`** | **43.1** | **#17** | **+8.7** | No | Unreleased internal checkpoint |
| **`1.8T SFT base`** | **38.1** | **#20** | **+3.7** | No | Pre-RL supervised fine-tuning base |
| **`Grok 4.7 (xhigh)`** | **34.4** (`34.39` live) | **#26** | `0.0` | Published | Live API flagship (`grok-4.7`) |
| **`1.7T SFT base`** | **32.6** | **#29** | **−1.8** | Yes (exact bounds shown) | Dropped pre-RL 1.7T candidate |

*Sources: Elon Musk X post (`x.com/elonmusk/status/2137052839180681674`, Dec 27, 2026) and live Artificial Analysis Intelligence Index v5.1.1 JSON (verified Dec 28, 2026 UTC).*

Three details stand out once every bar is tabulated:

- **RL supplies most of the gain on top of a stronger looped base.** `1.8T SFT base` opens `5.5` points ahead of `1.7T SFT base` (`38.1` vs. `32.6`), and reinforcement learning adds another **+18.7 points** (`38.1 → 56.8`) to reach `1.8T frontrunner`.
- **The 500B variant already clears Grok 4.7 by double digits.** At `46.7` (`#13`), `d47-500B front runner` sits ahead of Meta's `Muse Wonder Full` (`46.5`), `Kimi K3.1 Pro` (`43.2`), `DeepSeek V4.1 Flash 1214` (`39.6`), and `Qwen4 Max` (`39.4`). Musk separately called the 500B "Baby Grok" model *"insanely fast,"* though SpaceXAI has not confirmed whether it will ship alongside Grok 4.8.
- **Why older Grok 4.7 reviews cite 46 instead of 34.4.** When Artificial Analysis first reviewed Grok 4.7 in September 2026, the model scored `46` on an earlier Intelligence Index edition. Recalibrating onto v5.1.1's harder nine-benchmark suite puts `Grok 4.7 (xhigh)` at `34.39` (`34.4` on Musk's chart), sitting between [Amazon Ergo](/tutorials/amazon-ergo-benchmarks/) (`35.1`, `#25`) and `Claude Haiku 5.5` (`34.2`, `#27`).

<p><strong>Running side-by-side evals while Grok 4.8 stays unreleased.</strong> Because SpaceXSI has not published a <code>grok-4.8</code> endpoint yet, teams comparing current frontier leaders such as Claude Opus 5.6, Claude Sonnet 5.6, Gemini, OpenAI, and xAI models against their own test suites can route across providers through a single API gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=grok-4-8-benchmarks" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> while waiting for independent Grok 4.8 endpoints to go live.</p>
<p><small>Disclosure: this page contains an affiliate link. If you sign up through it, we may earn a commission at no extra cost to you.</small></p>

## Grok 4.8 vs Claude Opus 5.6, GPT-6.3 Astra, and Gemini 4 Neon: live v5.1.1 scores and cost per task {#grok-4-8-vs-frontier-models}

Against Artificial Analysis's live Intelligence Index v5.1.1 leaderboard on December 28, 2026, SpaceXAI's self-reported **56.8** score places Grok 4.8 behind five published models—led by [Claude Opus 5.6](/tutorials/claude-opus-5-6/) (`65.23`), [Claude Fable 5.2](/tutorials/claude-fable-5-2/) (`61.89`), [GPT-6.3 Astra](/tutorials/gpt-6-3-astra-cost/) (`61.46`), [Gemini 4 Neon](/tutorials/gemini-4-neon-benchmarks/) (`59.39`), and `Claude Sonnet 5.6` (`59.31`)—and `+1.5` points ahead of `Gemini 4 Carbon` (`55.32`), [Gemini Helium](/tutorials/gemini-helium-benchmarks/) (`55.31`), and [Claude Opus 5.5](/tutorials/claude-opus-5-5-pricing/) (`55.1`).

| Model (Live AA v5.1.1 Effort) | Provider | AA v5.1.1 Score | Cost / Task | Output Tokens / Task | Time / Task | Verification |
|---|---|---:|---:|---:|---:|---|
| **Claude Opus 5.6** (Max, Default Fallback) | Anthropic | **65.23** | $11.54 | 199,718 | 27.5 min | Live AA v5.1.1 |
| **Claude Fable 5.2** (Max, Default Fallback) | Anthropic | **61.89** | $32.67 | 333,702 | 51.3 min | Live AA v5.1.1 |
| **GPT-6.3 Astra** (Max) | OpenAI | **61.46** | $8.71 | 52,586 | 16.0 min | Live AA v5.1.1 |
| **Gemini 4 Neon** (Xhigh) | Google | **59.39** | $10.81 | 158,003 | 22.1 min | Live AA v5.1.1 |
| **Claude Sonnet 5.6** (Max, Default Fallback) | Anthropic | **59.31** | $7.96 | 223,188 | 21.9 min | Live AA v5.1.1 |
| **Grok 4.8 (`1.8T frontrunner`)** | SpaceXAI | **56.8** | — | — | — | Vendor X chart only |
| **Gemini 4 Carbon** (High) | Google | **55.32** | $8.75 | 133,658 | 29.9 min | Live AA v5.1.1 |
| **Gemini Helium** (Xhigh) | Google | **55.31** | $3.80 | 166,047 | 12.7 min | Live AA v5.1.1 |
| **GPT-6.2 Sol** (Max) | OpenAI | **53.81** | $1.14 | 45,378 | 9.4 min | Live AA v5.1.1 |
| **GPT-6.1 Terra** (Max) | OpenAI | **47.06** | $1.08 | 66,321 | 14.8 min | Live AA v5.1.1 |
| **Grok 4.7** (Xhigh) | SpaceXAI | **34.39** | **$16.07** | 126,348 | 32.4 min | Live AA v5.1.1 |

*Sources: Live Artificial Analysis Intelligence Index v5.1.1 JSON payload (`artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index`, retrieved Dec 28, 2026 UTC); Grok 4.8 score from Elon Musk's Dec 27 X chart. Unpublished Grok 4.8 metrics marked `—`.*

Every competitor score printed on Musk's screenshot matches Artificial Analysis's live v5.1.1 payload to one decimal place (`65.2`, `61.9`, `61.5`, `59.4`, `59.3`, `55.3`, `55.3`, `53.8`, `47.1`, `34.4`), confirming the comparison bars come straight from current v5.1.1 data. What the vertical bar chart hides is the horizontal axis: **weighted average cost per task**.

<img src="/images/grok-4-8-benchmarks/aa-v511-score-vs-cost.png" alt="Scatter plot of live Artificial Analysis Intelligence Index v5.1.1 scores vs. weighted average cost per task in USD, showing Claude Opus 5.6 ($11.54, 65.2), GPT-6.3 Astra ($8.71, 61.5), Claude Sonnet 5.6 ($7.96, 59.3), Gemini Helium ($3.80, 55.3), GPT-6.2 Sol ($1.14, 53.8), Grok 4.7 as an expensive outlier ($16.07, 34.4), and Grok 4.8's self-reported 56.8 band with unpublished cost" width="1680" height="990" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Live Artificial Analysis Intelligence Index v5.1.1 score vs. weighted average cost per task (log scale) as of December 28, 2026 UTC. Grok 4.8's 56.8 score sits as a horizontal band because SpaceXAI has published no API pricing or token-usage telemetry. Based on Artificial Analysis v5.1.1 live data and Elon Musk's Dec 27 chart.*

Plotting the live cost axis turns the headline comparison upside down for production buyers:

- **Grok 4.7's `$2/$6` list price turned into `$16.07` per Intelligence Index task.** Although `grok-4.7` lists at `$2.00` input / `$6.00` output per million tokens—less than half Claude Opus 5.6's rate card—Artificial Analysis's live v5.1.1 run logged `8.35 billion` total input tokens (`$9,269` in input cost out of `$10,272` total evaluation spend) and `126,348` output tokens per task (`116M` reasoning tokens vs. `28M` answer tokens across the suite), pushing `Grok 4.7 (xhigh)` to **`$16.07` per task** and `32.4 minutes` per task.
- **The Pareto bar right around 56.8 is tight.** `Gemini Helium (Xhigh)` scores `55.31`—just `1.5` points below Grok 4.8's internal bar—at **`$3.80` per task** and `12.7 minutes`. `Claude Sonnet 5.6 (Max)` scores `2.5` points *above* Grok 4.8 (`59.31`) at **`$7.96` per task**, and `GPT-6.3 Astra (Max)` leads Grok 4.8 by `4.7` points (`61.46`) at **`$8.71` per task** using only `52.6k` output tokens. For Grok 4.8 to land on the Pareto frontier once live, SpaceXAI needs both the `56.8+` score and a sharp reduction in per-task spend below `$7.96`.
- **The "Gemini 4 Neon 2" comparison that triggered the chart was fake.** Thirty minutes before posting the chart, Musk replied to Tim Sweeney that *"Grok 4.8 is bearing [beating] Neon on several benchmarks, but, if Neon 2 numbers are right, we probably need the 3.6T to match Neon 2."* The quoted "Gemini 4 Neon 2 leaked Benchmarks" post by `@vikasjkn` carried an X Community Note confirming the image was fabricated AI-generated content with invented projected scores; Google has announced no Gemini 4 Neon 2.

## Grok 4.8 1.8T looped model vs 1.7T unlooped: SFT, RL gains, and the 3.6T run {#grok-4-8-looped-architecture}

SpaceXAI replaced the planned `1.7T` unlooped Grok 4.8 candidate with a **`1.8T` looped transformer** on December 24, 2026 because the looped architecture opened a `+5.5`-point lead before reinforcement learning (`38.1` vs. `32.6` on SFT base checkpoints) and climbed another `+18.7` points under RL to `56.8`.

Elon Musk originally slated the `1.7T` unlooped model for Grok 4.8 on December 17—describing it as *"not yet a leading model"*—with the `1.8T` looped model planned three to four weeks later as Grok 4.9. On December 24, Musk reversed that schedule on X, writing that SpaceXAI *"decided to go with the 1.8T looped model for Grok 4.8, as it far outperformed the 1.7T unlooped"* and that the `1.8T` checkpoint was *"now in RL and climbing."*

### Why looping helps pre-RL capability—and raises inference questions {#looped-transformer-tradeoff}

A looped transformer passes hidden states through shared transformer blocks multiple times (`k` iterations per token—Musk explicitly specified `k=2` for SpaceXAI's `3.6T` follow-up) rather than stacking unique weights for every layer. Like other [looped computation designs](/tutorials/looped-weight-space-programming/), reusing weights expands effective network depth and reasoning capacity without proportionally multiplying parameter memory footprint.

That same weight reuse creates an inference trade-off that a score-only bar chart cannot resolve:

- **Memory efficiency improves relative to an unlooped model of equal depth**, because the GPU cluster stores one set of shared layer weights instead of `k` distinct copies.
- **Per-token compute and decode latency still scale with the loop count `k`**, because each generated token runs through the recurrent block `k` times before emitting the next token.
- **Combined with high reasoning-token verbosity, latency compounds quickly.** Released `Grok 4.7 (xhigh)` already sits at `76.62s` time-to-first-answer-token and `65 tok/s` output speed (`32.4 min/task` on Artificial Analysis v5.1.1). Whether Grok 4.8's looped `1.8T` checkpoint keeps output speed competitive at `xhigh` effort—or leans on shorter reasoning traces to offset extra layer passes—will only become clear once independent inference benchmarks run on a public API.

### SpaceXAI's 3.6T looped teacher run on 220k GB300s {#spacexai-3-6t-looped-run}

In the same December 24–25 thread, Musk disclosed that SpaceXAI started pretraining a **`3.6T` looped (`k=2`) model** over an approximately **`130T`-token horizon**, estimating roughly **`20 days` to completion** (putting pretraining finish around mid-January 2027) on **`220,000` Nvidia GB300 GPUs** running a custom C/C++ training stack. Musk contrasted that run against SpaceXAI's older JAX stack, claiming the JAX setup *"could not scale beyond ~45k GPUs"* and would have required *"over 6 months."*

These cluster and training-speed claims come solely from Musk's X posts and lack independent logs. Musk also noted earlier that the `3.6T` model is too large to serve efficiently for everyday inference and is intended instead as a **teacher and reinforcement-learning evaluator** to distill and train smaller production models—making the `1.8T` looped model (and potentially the `500B` variant) the realistic serving tier for Grok 4.8 and subsequent releases.

## Artificial Analysis Intelligence Index v5.1.1 methodology: why 60% private weight matters {#artificial-analysis-v5-1-1-methodology}

**Artificial Analysis Intelligence Index v5.1.1** aggregates nine evaluations across four equally weighted pillars—Knowledge Work (`25%`), Coding (`25%`), Science (`25%`), and General (`25%`)—and holds **five of the nine evaluations (`60%` of total index weight) private** to guard against benchmark contamination and overfitting.

Moving from v5.1 to v5.1.1 updated `Terminal-Bench 4.1` and `Terminal-Bench-Science 0.1` to `mini-swe-agent 3.1.0` with context compaction, and expanded `FrontierPhysics` grading to include runs hitting the 20-hour tool-call timeout.

| Pillar (Weight) | Evaluation | Tasks & Repeats | Index Weight | Tool Use | Private |
|---|---|---|---:|---|---|
| **Knowledge Work (25%)** | `AA-Briefcase v1.1` | 91 tasks (4 scenarios) · 1× | **15%** | Yes | **Private** |
| | `AutomationBench-AA v1.5` | 100 SaaS REST tasks · 3× | **5%** | Yes | **Private** |
| | `GDP.pdf v1.1` | 100 long-PDF tasks · 5× | **5%** | Yes | Public |
| **Coding (25%)** | `FrontierCode-AA 2.0` | 132 OSS repo tasks · 3× | **15%** | Yes | **Private** |
| | `Terminal-Bench 4.1` | 66 terminal tasks · 3× | **10%** | Yes | Public |
| **Science (25%)** | `Terminal-Bench-Science 0.1` | 70 tasks (5 domains) · 3× | **15%** | Yes | Public |
| | `FrontierPhysics` | 54 research tasks · 3× | **10%** | Yes | **Private** |
| **General (25%)** | `AA-Omniscience v1.1` | 3,000 open answers · 1× (10% acc + 5% non-hallucination) | **15%** | No | **Private** |
| | `HLE-Diamond` | 1,000 questions · 1× | **10%** | No | Public |

*Source: Artificial Analysis Intelligence Benchmarking Methodology (`artificialanalysis.ai/methodology/intelligence-benchmarking`, verified Dec 28, 2026 UTC).*

That `60%` private share explains why a vendor-posted screenshot cannot substitute for an official Artificial Analysis leaderboard entry. Until Artificial Analysis publishes a live Grok 4.8 model card tested against the production API endpoint under fixed reasoning-effort settings, four operational questions stay open:

1. **Per-pillar split:** Whether Grok 4.8's `+22.4`-point jump came evenly across coding (`FrontierCode-AA 2.0`, `Terminal-Bench 4.1`), science, and general knowledge, or concentrated in agentic knowledge work (`AA-Briefcase`, where Grok 4.7 previously focused its gains).
2. **Hallucination component:** `AA-Omniscience v1.1` dedicates `5%` of the entire index specifically to `1 − Hallucination Rate`.
3. **Reasoning effort & fallback behavior:** Published leaders specify exact effort configurations (`Max`, `Xhigh`, `High`); Musk's chart labels the candidate only as `1.8T frontrunner`.
4. **Live production parity:** Pre-release checkpoints undergoing active RL frequently diverge in verbosity, latency, and refusal rates from the quantized or safety-filtered endpoint that eventually reaches the API.

## Grok 4.8 release date and beta status: what is live in SpaceXSI docs today {#grok-4-8-release-date-beta}

SpaceXAI has set **no confirmed Grok 4.8 release date**, pricing sheet, or context window as of December 28, 2026 UTC; Elon Musk's December 24 post promised *"at least a beta version of it shortly after Christmas,"* and live SpaceXSI developer documentation at `docs.grok.com/developers/models` still lists `grok-4.7` as the sole flagship model for code and chat.

| Specification | Live `grok-4.7` (`docs.grok.com`) | Announced `Grok 4.8` (Musk X posts) |
|---|---|---|
| **API Model ID** | `grok-4.7` | None published |
| **Architecture / Scale** | Undisclosed | `1.8T` looped transformer (swapped from `1.7T` unlooped) |
| **Context Window** | `500,000` tokens (`grok-4.20-0309-reasoning`: `1M`) | Unpublished |
| **API List Pricing (In / Out per 1M)** | `$2.00 / $6.00` (`$0.50` cached input) | Unpublished |
| **Knowledge Cutoff** | May 2026 | Unpublished |
| **AA Intelligence Index v5.1.1** | `34.39` (live, `#26` among 47 headline releases) | `56.8` (Dec 27 internal chart, `#6`, unverified publicly) |
| **AA Cost / Output Tokens / Time per Task** | `$16.07` · `126,348` tokens · `32.4 min` | Unpublished |

*Sources: SpaceXSI Developer Docs (`docs.grok.com/developers/models`), Artificial Analysis live v5.1.1 leaderboard, and Elon Musk X posts (Dec 24–27, 2026).*

Teams building production agents today cannot route traffic to Grok 4.8 yet, and historical SpaceXAI rollouts—including Musk's earlier November soft-rollout target for Grok 4.8 and the December 17-to-24 architecture swap—show pre-release timelines shift without notice. If you need verifiable `55–65` Intelligence Index v5.1.1 performance right now, live endpoints with published per-task economics already exist across [Claude Opus 5.6](/tutorials/claude-opus-5-6/) (`65.23`, `$11.54/task`), [GPT-6.3 Astra](/tutorials/gpt-6-3-astra-cost/) (`61.46`, `$8.71/task`), `Claude Sonnet 5.6` (`59.31`, `$7.96/task`), and [Gemini Helium](/tutorials/gemini-helium-benchmarks/) (`55.31`, `$3.80/task`), alongside other audited releases in our [AI benchmark archive](/tutorials/tag/benchmarks/). Once `grok-4.8` appears in SpaceXSI's developer docs and Artificial Analysis publishes an independent v5.1.1 card, check four metrics first before switching workloads: the public composite score, the per-pillar breakdown (`FrontierCode-AA 2.0` and `Terminal-Bench 4.1` for coding agents), weighted cost per task against `$7.96` (`Claude Sonnet 5.6`) and `$3.80` (`Gemini Helium`), and output speed under `xhigh` reasoning.

## References {#references}

1. Elon Musk, [Artificial Analysis Intelligence Index v5.1.1 internal chart post (`x.com/elonmusk/status/2137052839180681674`)](https://x.com/elonmusk/status/2137052839180681674), December 27, 2026 (05:07 UTC).
2. Elon Musk, [1.8T looped Grok 4.8 swap and 3.6T looped (k=2) 220k GB300 training thread (`x.com/elonmusk/status/2136222634945790377`)](https://x.com/elonmusk/status/2136222634945790377), December 24–25, 2026.
3. Artificial Analysis, [Artificial Analysis Intelligence Index v5.1.1 Live Leaderboard](https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index), verified December 28, 2026 UTC.
4. Artificial Analysis, [Intelligence Benchmarking Methodology (v5.1.1)](https://artificialanalysis.ai/methodology/intelligence-benchmarking), verified December 28, 2026 UTC.
5. SpaceXSI Developer Documentation, [Grok Models & Pricing (`docs.grok.com/developers/models`)](https://docs.grok.com/developers/models), verified December 28, 2026 UTC.

