---
layout: article-sky
article_variant: research-review
lang: en
title: "Kimi K3.2 Flash Benchmarks: $0.33 Cost per Task, 3.4x Verbosity, and K3.1 Pro Trade-Offs"
seo_title: "Kimi K3.2 Flash Benchmarks, Pricing & K3.1 Pro Comparison"
description: "Kimi K3.2 Flash benchmarks on Agent Arena Index (1,245, $0.33/task) and Artificial Analysis (43, 277K output tokens), API pricing, and K3.1 Pro limits."
keywords: "kimi k3.2 flash, kimi k3.2, agent arena index, kimi k3.2 release date, kimi k3.2 flash benchmarks, kimi k3.2 flash pricing, kimi k3.2 flash vs kimi k3.1 pro"
tags: [moonshot-ai, open-weight-models, benchmarks, coding-agents, llm-pricing]
categories: [ai-models]
permalink: /tutorials/kimi-k3-2-flash/
thumbnail: "/images/kimi-k3-2-flash/cover.jpg"
og_image: "/images/kimi-k3-2-flash/cover.jpg"
date: 2026-12-22
last_modified_at: 2026-12-22
author_name: "AgentsPulse Editorial Team"
cover_alt: "Official Kimi K3.2 Flash launch artwork showing white K3.2 FLASH typography over a copper speed-blur background"
cover_width: 1280
cover_height: 720
zoomable_images: true
review_eyebrow: "Benchmark review"
research_scope: "Arena.ai Agent Arena Index & Code Arena WebDev results (Dec 21–22, 2026) · Artificial Analysis Intelligence Index v5.1 launch evaluation, model card & K3.1 Pro comparison · Moonshot AI Kimi K3.2 Flash blog & live API pricing documentation · Hacker News developer discussion"
scope_note: "Independent leaderboard figures come from Arena.ai and Artificial Analysis; vendor-reported coding and office scores come from Moonshot AI's launch post and are labeled as such. Because public API access and open weights are not yet live as of December 22, 2026, we did not run our own API trials. Cover: Moonshot AI; charts: Arena.ai and Artificial Analysis."
dek: "Moonshot AI's Kimi K3.2 Flash lands at 1,245 on the Agent Arena Index ($0.33 median cost per task) and ties Kimi K3.1 Pro at 43 on Artificial Analysis Intelligence Index v5.1, while burning 3.4x as many output tokens, dropping 11.1 points on Terminal-Bench 4.1, and launching without a public API or open weights yet."
key_takeaways:
  - "On Arena.ai's Agent Arena Index, Kimi K3.2 Flash (Max) scores 1,245 ± 41 (#14 of 79 overall, #6 on Task Completion) at a $0.33 median cost per task, 88 points ahead of Kimi K3.1 Pro at 78% lower task cost, and #5 of 176 on Code Arena WebDev (1,776 ± 19)."
  - "On Artificial Analysis Intelligence Index v5.1, Kimi K3.2 Flash ties Kimi K3.1 Pro and MiniMax-M4 at 43 (+5 over DeepSeek V4.1 Flash 1214) and hits 1,747 Elo on AA-Briefcase, matching GPT-6.3 Astra's 1,750."
  - "Verbosity erodes part of the headline discount: Flash emits 277K output tokens per weighted Artificial Analysis task (158K reasoning + 119K answer), 3.4x K3.1 Pro's 81K, trimming output-only savings from 88% on token price to roughly 59% per task."
  - "Capability shifts sharply inside the tied 43 overall score: Flash beats K3.1 Pro on AA-Briefcase (+84 Elo), FrontierCode-AA 2.0 (+4.8 pp), and FrontierPhysics (10.4% vs 5.0%), while dropping on Terminal-Bench 4.1 (57.1% vs 68.2%) and AA-Omniscience net score (16 vs 30)."
  - "Planned API rates are $0.30 input, $1.20 output, and $0.006 cached input per million tokens (with separate $0.30 5m and $0.60 1h cache-write charges), matching DeepSeek V4.1 Flash peak rates, while public API access, open weights, parameter count, and license remain unreleased as of December 22, 2026."
article_toc:
  - id: "kimi-k3-2-flash-benchmarks"
    label: "Agent Arena & AA Benchmarks"
  - id: "kimi-k3-2-flash-pricing"
    label: "Pricing & Real Task Cost"
  - id: "kimi-k3-2-flash-vs-k3-1-pro"
    label: "vs Kimi K3.1 Pro"
  - id: "kimi-k3-2-flash-vs-deepseek"
    label: "vs DeepSeek V4.1 Flash 1214"
  - id: "kimi-k3-2-release-date"
    label: "Release Date, API & Weights"
  - id: "kimi-k3-2-flash-guardrails"
    label: "Orchestrator Setup & Guardrails"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/kimi-k3-1-pro/"
    title: "Kimi K3.1 Pro: Pricing, Benchmarks, License and How to Run It"
    description: "Specs, $2/$10 API rates, modified MIT license, and 8-GPU vLLM serving math for Moonshot's 2.8T flagship."
  - url: "/tutorials/deepseek-v4-1-flash-1214-benchmarks/"
    title: "DeepSeek V4.1 Flash 1214 Benchmarks"
    description: "Live MIT-licensed rival priced at $0.15/$0.60 off-peak with independent desktop and coding stress tests."
  - url: "/tutorials/coding-agents-finops-cost-per-successful-task/"
    title: "Coding Agents Enter the FinOps Era: Cost per Successful Task"
    description: "Why per-token list price diverges from real multi-step agent spend."
---

**Kimi K3.2 Flash** scores **1,245** on Arena.ai's **Agent Arena Index** at a **$0.33** median cost per task—88 points ahead of [Kimi K3.1 Pro](/tutorials/kimi-k3-1-pro/) at 78% lower task cost—and ties K3.1 Pro at **43** on the Artificial Analysis Intelligence Index v5.1. Moonshot AI's first small, speed-focused **Kimi K3.2** model pairs a 1,048,576-token context window and native text, image, and video input with planned API pricing of **$0.30** input, **$1.20** output, and **$0.006** cached input per million tokens.

Two independent evaluations expose the operational trade-offs behind those headline numbers. On Artificial Analysis v5.1, Kimi K3.2 Flash reaches 43 by emitting **277K output tokens per weighted task** (3.4x K3.1 Pro's 81K), while falling **11.1 percentage points** behind K3.1 Pro on Terminal-Bench 4.1 and losing nearly half its knowledge reliability score on AA-Omniscience. Developers also face an immediate access gap: K3.2 Flash is rolling out inside Kimi's consumer and desktop apps today, whereas public API access, open weights, parameter counts, and the license are still weeks away.

## Kimi K3.2 Flash benchmarks: Agent Arena Index vs Artificial Analysis {#kimi-k3-2-flash-benchmarks}

Across both independent leaderboards, Kimi K3.2 Flash (Max) delivers strong agentic knowledge work and frontend coding at Flash-tier pricing, ranking **#14 of 79** overall on the **Agent Arena Index** (1,245 ± 41), **#5 of 176** on **Code Arena | WebDev** (1,776 ± 19), and **#43 of 110** on **Artificial Analysis Intelligence Index v5.1** (43).

### Agent Arena Index and Code Arena WebDev results

In [Arena.ai's December 22 announcement](https://x.com/arena/status/2135216410515448056) and Agent Arena Index model record (2,617 sessions, median 12.3 minutes and 62.6K tokens per task), Kimi K3.2 Flash (Max) posts its highest sub-signal rank at **#6 of 79** on Task Completion. Arena.ai states that once weights publish, K3.2 Flash will overtake Kimi K3.1 Pro (1,157 ± 12, #27 of 78) by **+88 points** to become the top open-weight model on the index, while sitting **+91 points** above [DeepSeek V4.1 Flash 1214](/tutorials/deepseek-v4-1-flash-1214-benchmarks/) (1,154 ± 15, #29 of 79).

At a **$0.33** median cost per task over the October 22–December 21, 2026 evaluation window, Arena.ai places Kimi K3.2 Flash (Max) directly on the Agent Arena Pareto frontier:

- **91% lower cost** than GPT-6.2 Astra (Max) ($0.33 vs $3.60) while trailing by 3 points.
- **65% lower cost** than GPT-6.1 Terra (Max) ($0.33 vs $0.97) while leading by +9 points.
- **65% lower cost** than Claude Sonnet 5.5 (High) ($0.33 vs $0.95) while leading by +15 points.

<img src="/images/kimi-k3-2-flash/agent-arena-pareto.jpg" alt="Arena.ai Agent Arena Index Pareto Frontier scatter plot placing Kimi K3.2 Flash (Max) at 1,245 points and $0.33 median cost per task between GPT-6.1 Terra (Medium) and GPT-6.3 Astra (Medium)" width="1200" height="1200" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Agent Arena Index Pareto frontier (October 22–December 21, 2026 UTC). Kimi K3.2 Flash (Max) sits at 1,245 points and $0.33 median cost per task, above DeepSeek-V4.1-Flash-20261214 (Max) and below GPT-6.3 Astra (Medium). Source: Arena.ai.*

On **Code Arena | WebDev**, Kimi K3.2 Flash (Max) reaches **1,776 ± 19** (rank spread 4–13), landing on the cost-per-battle Pareto frontier and earning Arena.ai's "Daily Driver" badge on both the WebDev 3D and Simulations sub-leaderboards. Both Arena.ai model cards currently label the license **Proprietary** because downloadable weights have not shipped yet.

### Artificial Analysis Intelligence Index v5.1 and AA-Briefcase

[Artificial Analysis's independent Intelligence Index v5.1 evaluation](https://artificialanalysis.ai/articles/kimi-k3-2-flash) runs nine benchmarks weighted across knowledge work, coding, science, and general reasoning at Max effort. Kimi K3.2 Flash scores **43**, tying Kimi K3.1 Pro (43) and [MiniMax-M4](/tutorials/minimax-m4-benchmark/) (max, 43), beating DeepSeek V4.1 Flash 1214 (max, 38) by 5 points, and trailing proprietary frontier models such as GPT-6.2 Sol (54), Gemini 4 Neon (59), [GPT-6.3 Astra](/tutorials/gpt-6-3-astra-cost/) (61), and [Claude Opus 5.6](/tutorials/claude-opus-5-6/) (65) by 11 to 22 points.

<img src="/images/kimi-k3-2-flash/aa-intelligence-index.png" alt="Artificial Analysis Intelligence Index v5.1 bar chart showing Kimi K3.2 Flash tied with Kimi K3.1 Pro and MiniMax-M4 at 43, ahead of DeepSeek V4.1 Flash 1214 at 38 and behind Claude Opus 5.6 at 65" width="1400" height="589" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Artificial Analysis Intelligence Index v5.1 overall scores. Kimi K3.2 Flash matches Kimi K3.1 Pro and MiniMax-M4 at 43 while outscoring DeepSeek V4.1 Flash 1214 (38), GLM-5.4 (37), and Mistral 5 Flash (37). Source: Artificial Analysis.*

The standout result sits in agentic knowledge work. On **AA-Briefcase v1.1**, Kimi K3.2 Flash jumps **+84 Elo** over Kimi K3.1 Pro (1,747 vs 1,663), virtually matching **GPT-6.3 Astra (1,750)** and beating Claude Sonnet 5.6 (1,732) and DeepSeek V4.1 Flash 1214 (1,634). On **GDP.pdf v1.1** (all-pass reasoning over long professional PDFs), Flash holds **49.0%** (#3 overall on Artificial Analysis's chart, behind K3.1 Pro's 50.6% and Muse Wonder Full's 50.0%, and ahead of GPT-6.3 Astra at 47.6% and Claude Opus 5.6 at 42.0%).

<img src="/images/kimi-k3-2-flash/aa-briefcase-gdppdf.png" alt="Artificial Analysis bar charts for AA-Briefcase Elo and GDP.pdf v1.1 showing Kimi K3.2 Flash at 1,747 Elo (level with GPT-6.3 Astra at 1,750) and 49.0% on GDP.pdf v1.1" width="1400" height="1137" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*AA-Briefcase v1.1 Elo (top) and GDP.pdf v1.1 all-pass scores (bottom). Flash closes the gap to GPT-6.3 Astra on multi-file business workflows and stays near the top of long-PDF extraction. Source: Artificial Analysis.*

## Kimi K3.2 Flash pricing and real cost per task {#kimi-k3-2-flash-pricing}

Moonshot's [Kimi API pricing schedule](https://platform.kimi.ai/docs/pricing/chat) lists `kimi-k3.2-flash` at **$0.30 per million input tokens**, **$1.20 per million output tokens**, and **$0.006 per million cached input tokens**—85% lower input, 88% lower output, and 97% lower cached input than `kimi-k3.1-pro` ($2.00 / $10.00 / $0.20). Actual task spend depends heavily on token volume and cache write tiers, as detailed in our [coding-agent FinOps cost-per-task analysis](/tutorials/coding-agents-finops-cost-per-successful-task/).

| Model (Kimi API & DeepSeek peer) | Uncached Input | Output | Cached Input | 5m Cache Write | 1h Cache Write | API Status (Dec 22, 2026) |
|---|---:|---:|---:|---:|---:|---|
| `kimi-k3.2-flash` | $0.30 / MTok | $1.20 / MTok | $0.006 / MTok | $0.30 / MTok | $0.60 / MTok | Planned (sales contact only) |
| `kimi-k3.1-pro` | $2.00 / MTok | $10.00 / MTok | $0.20 / MTok | $2.00 / MTok | $4.00 / MTok | Live (+ Batch API at 60%) |
| `kimi-k3.1-pro-highspeed` | $4.00 / MTok | $20.00 / MTok | $0.20 / MTok | $4.00 / MTok | $8.00 / MTok | Live |
| `kimi-k3` | $3.00 / MTok | $15.00 / MTok | $0.30 / MTok | $3.00 / MTok | $6.00 / MTok | Live (+ Batch API at 60%) |
| DeepSeek V4.1 Flash 1214 (peak) | $0.30 / MTok | $1.20 / MTok | $0.006 / MTok | — | — | Live |
| DeepSeek V4.1 Flash 1214 (off-peak) | $0.15 / MTok | $0.60 / MTok | $0.003 / MTok | — | — | Live |

*Sources: Moonshot AI `platform.kimi.ai/docs/pricing/chat` (checked December 22, 2026, excluding tax) and DeepSeek API pricing as cross-checked in December 22 launch analyses. DeepSeek peak hours run 01:00–04:00 and 06:00–10:00 UTC on weekdays excluding Chinese public holidays.*

### Output token inflation: why an 88% price cut saves closer to 59%

Artificial Analysis ranks Kimi K3.2 Flash **#106 of 110** on verbosity: completing a weighted Intelligence Index v5.1 task at Max effort consumes **277K output tokens** (**158K reasoning + 119K answer**) alongside 45.4M input tokens. That is **3.4x** Kimi K3.1 Pro's 81K output tokens (46K reasoning + 35K answer), 17.5% more than DeepSeek V4.1 Flash 1214's 235K (162K reasoning + 73K answer), and higher than Claude Opus 5.6's 199K, trailing only Claude Fable 5.2 (333K) on the chart.

Multiplying those output counts by list output rates shows how verbosity compresses the discount:

| Model (AA v5.1, Max effort) | Reasoning Tokens | Answer Tokens | Total Output | List Output Rate | Output-Only Spend / Task |
|---|---:|---:|---:|---:|---:|
| Kimi K3.2 Flash | 158K | 119K | **277K** | $1.20 / MTok | **~$0.33** |
| Kimi K3.1 Pro | 46K | 35K | **81K** | $10.00 / MTok | **~$0.81** |
| DeepSeek V4.1 Flash 1214 (peak) | 162K | 73K | **235K** | $1.20 / MTok | **~$0.28** |
| DeepSeek V4.1 Flash 1214 (off-peak) | 162K | 73K | **235K** | $0.60 / MTok | **~$0.14** |

*Output-only arithmetic based on Artificial Analysis Intelligence Index v5.1 weighted output token counts and published output token rates; excludes input and cache charges. Artificial Analysis has not yet published full end-to-end task cost or speed for Kimi K3.2 Flash because no public API is live.*

Even on output tokens alone, K3.2 Flash cuts spend by roughly **59%** versus K3.1 Pro (~$0.33 vs ~$0.81), far less than the 88% drop in per-token output price. Against DeepSeek V4.1 Flash 1214, Flash used slightly fewer reasoning tokens (158K vs 162K) and spent roughly 46K extra tokens on the visible answer itself, matching Moonshot's admission that K3.2 Flash tends to over-explain. Arena.ai's **$0.33** median total task cost reflects a different workload distribution (median 62.6K tokens and 12.3 minutes on Agent Arena tasks) and sits on a separate scale from Artificial Analysis's 277K-output suite.

### Prompt caching math: $0.006 reads vs 5m and 1h write fees

Moonshot advertises a **98% discount** on cached input ($0.006 vs $0.30 per million tokens), which dominates billing for multi-step agents that resend a large system prompt and repository context on every turn. K3-series billing charges cache writes separately by TTL: **$0.30/MTok** for the default 5-minute TTL (refreshed on each hit) and **$0.60/MTok** for a 1-hour TTL. For an agent loop processing 10 million total input tokens with 90% cache hits and 100K output tokens (fixing equal token counts and excluding initial cache writes), list rates work out to roughly **$0.47** on Kimi K3.2 Flash versus **$4.80** on Kimi K3.1 Pro and **$0.24** on DeepSeek V4.1 Flash off-peak. Batch API inference (60% of standard rates) is currently listed only for `kimi-k3.1-pro` and `kimi-k3`, and non-streaming requests enforce a 900-second server timeout that still bills consumed compute if a call times out.

<p><strong>Evaluating live alternatives while Kimi's API waits.</strong> Because public <code>kimi-k3.2-flash</code> API access is not open yet, teams benchmarking multi-step agent costs against live endpoints such as DeepSeek Flash, Claude Sonnet 5.5, and Gemini often test models side by side under one billing view, and a shared gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=kimi-k3-2-flash" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> is one option for routing across those providers from a single account.</p>

## Kimi K3.2 Flash vs Kimi K3.1 Pro: where Flash wins and where it drops {#kimi-k3-2-flash-vs-k3-1-pro}

Both **Kimi K3.2** Flash and [Kimi K3.1 Pro](/tutorials/kimi-k3-1-pro/) finish at **43** on Artificial Analysis Intelligence Index v5.1, yet their sub-scores diverge sharply: Flash gains ground on knowledge workflows, scoped repository edits, and physics, while losing double digits on shell-heavy terminal tasks and factual reliability.

Moonshot omitted Kimi K3.1 Pro from its own launch benchmark table, so Artificial Analysis's [side-by-side release comparison](https://artificialanalysis.ai/models/comparisons/kimi-k3-2-flash-vs-kimi-k3-1-pro) provides the clearest view of what moving down from Pro to Flash buys and gives up:

| Evaluation (Artificial Analysis v5.1, Max) | Domain | Kimi K3.2 Flash | Kimi K3.1 Pro (Max) | Delta (Flash − Pro) |
|---|---|---:|---:|---:|
| AA-Briefcase v1.1 (Elo) | Agentic knowledge work | **1,747** | 1,663 | **+84 Elo** |
| FrontierPhysics | Agentic physics research | **10.4%** | 5.0% | **+5.4 pp** |
| FrontierCode-AA 2.0 | Open-source repo edits | **30.3%** | 25.5% | **+4.8 pp** |
| AutomationBench-AA v1.5 | Agentic SaaS workflows | **75.7%** | 73.2% | **+2.5 pp** |
| HLE-Diamond | Hard reasoning & knowledge | **39.3%** | 37.3% | **+2.0 pp** |
| Terminal-Bench-Science 0.1 | Scientific terminal tasks | 33.3% | **34.3%** | −1.0 pp |
| GDP.pdf v1.1 | Long PDF reasoning (all-pass) | 49.0% | **50.6%** | −1.6 pp |
| **Terminal-Bench 4.1** | Shell & terminal coding agent | 57.1% | **68.2%** | **−11.1 pp** |
| **AA-Omniscience v1.1** | Knowledge reliability (−100 to 100) | 16 | **30** | **−14 pts** |

*Source: Artificial Analysis Intelligence Index v5.1 comparison page (checked December 22, 2026). All scores independently measured at Max effort.*

Two regressions explain why Moonshot explicitly cautions that K3.1 Pro remains stronger on demanding tasks. On **Terminal-Bench 4.1**, Flash drops from **68.2%** (#2 on Artificial Analysis's chart, behind only Claude Opus 5.6 at 73.2%) down to **57.1%**. On **AA-Omniscience v1.1**, which penalizes hallucinations while allowing refusals, Flash falls from **30** to **16**, staying ahead of Mistral 5 Flash (8), Tencent Hy4 (5), and DeepSeek V4.1 Flash 1214 (−1) while giving up nearly half of K3.1 Pro's reliability score and trailing Claude Opus 5.6 (69).

<img src="/images/kimi-k3-2-flash/aa-tokens-terminal-omniscience.png" alt="Three Artificial Analysis bar charts showing Kimi K3.2 Flash output token verbosity rising to 277k from Kimi K3.1 Pro's 81k, Terminal-Bench 4.1 dropping from 68.2% to 57.1%, and AA-Omniscience net score falling from 30 to 16" width="1400" height="1775" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*The three main trade-offs between Kimi K3.1 Pro and Kimi K3.2 Flash: output tokens jump 3.4x to 277k (top), Terminal-Bench 4.1 falls 11.1 percentage points to 57.1% (middle), and AA-Omniscience net reliability drops from 30 to 16 (bottom). Source: Artificial Analysis.*

Across Artificial Analysis's domain capability indexes, the two models stay within two points of each other: Strategy & Ops (Flash 59 vs Pro 58), Engineering (47 vs 47), Economics (53 vs 53), Finance & Accounting (53 vs 54), and Legal (48 vs 50). The practical split is workload shape: Flash fits bounded patches, document extraction, and SaaS workflows, whereas K3.1 Pro holds a clear edge on open-ended shell debugging and high-stakes factual synthesis.

## Kimi K3.2 Flash vs DeepSeek V4.1 Flash 1214 {#kimi-k3-2-flash-vs-deepseek}

Against [DeepSeek V4.1 Flash 1214](/tutorials/deepseek-v4-1-flash-1214-benchmarks/), Kimi K3.2 Flash leads on both independent benchmarks (+91 points on Agent Arena Index, +5 points on Artificial Analysis v5.1) and beats DeepSeek on 29 of 33 rows in Moonshot's own launch table, while trailing DeepSeek on off-peak API price, immediate API availability, and downloadable MIT weights.

| Benchmark | Source | Kimi K3.2 Flash | DeepSeek V4.1 Flash 1214 | GPT-6.2 Sol | Claude Opus 5.5 / 5.6 |
|---|---|---:|---:|---:|---:|
| Agent Arena Index | Independent (Arena.ai) | **1,245** | 1,154 | — | — |
| Intelligence Index v5.1 | Independent (AA) | **43** | 38 | 54 | 65 (Opus 5.6) |
| AA-Briefcase v1.1 (Elo) | Independent (AA) | **1,747** | 1,634 | 1,607 | 1,758 (Opus 5.6) |
| GDP.pdf v1.1 | Independent (AA) | **49.0%** | 38.8% | 44.8% | 42.0% (Opus 5.6) |
| Terminal-Bench 4.1 | Independent (AA) | **57.1%** | 53.0% | 60.1% | 73.2% (Opus 5.6) |
| Terminal-Bench 4.1 | Vendor (Moonshot) | 60.6 | **61.1** | 61.5 | 66.4 (Opus 5.5) |
| SWE-marathon v1.2 | Vendor (Moonshot) | **48.3** | 46.7 | 69.2 | 72.5 (Opus 5.5) |
| FrontierSWE v2 | Vendor (Moonshot) | **46.2** | 39.7 | 48.8 | 62.3 (Opus 5.5) |
| APEX-Agents | Vendor (Moonshot) | **76.2** | 74.0 | 66.6 | 73.5 (Opus 5.5) |
| OSWorld v2.1 | Vendor (Moonshot) | 82.1 | **83.3** | 77.1 | 81.8 (Opus 5.5) |
| PerceptionBench | Vendor (Moonshot) | **68.3** | 59.3 | 81.7 | 72.1 (Opus 5.5) |

*Note: Independent rows come from Arena.ai and Artificial Analysis (Max effort). Vendor rows are Moonshot-reported scores at Max effort (temperature 1.0, top-p 0.95, Claude Code harness for coding; Moonshot compared against Claude Opus 5.5, whereas Artificial Analysis v5.1 includes Claude Opus 5.6).*

The two evaluators reverse order on **Terminal-Bench 4.1**: Artificial Analysis puts Kimi K3.2 Flash 4.1 points ahead of DeepSeek V4.1 Flash 1214 (57.1% vs 53.0%), whereas Moonshot's own table (evaluated in Claude Code) puts DeepSeek half a point ahead (61.1 vs 60.6). Both sources agree on where Kimi pulls far ahead—document-heavy office work (GDP.pdf 49.0% vs 38.8%, AA-Briefcase 1,747 vs 1,634, PerceptionBench 68.3 vs 59.3)—and where both Flash models still trail frontier proprietary models by 20+ points (SWE-marathon v1.2 at 48.3 vs Claude Opus 5.5's 72.5, HLE-Diamond at 39.0–39.3 vs Opus 5.5's 67.9).

In the [Hacker News launch thread](https://news.ycombinator.com/item?id=51000756), developers immediately focused on pricing and self-hosting math: DeepSeek V4.1 Flash 1214 cuts rates to $0.15/$0.60/$0.003 off-peak without Kimi's separate cache-write tiers, serves live traffic today, and publishes MIT weights on Hugging Face. Until Kimi's API and weights ship, DeepSeek remains the deployable choice for production pipelines and self-hosted clusters (see our [best open-weight models tracker](/tutorials/best-open-weight-models/) for current live alternatives).

## Kimi K3.2 release date, API access, and open-weight limits {#kimi-k3-2-release-date}

The **Kimi K3.2 release date** for Kimi K3.2 Flash is **December 22, 2026**, starting with a staged 12-hour rollout inside Kimi's first-party products while leaving developer API access and open weights pending for "the coming weeks."

| Surface | Status on Dec 22, 2026 | Access Path & Known Gaps |
|---|---|---|
| Kimi.ai & Kimi mobile app | Rolling out (up to 12 hours) | Web, iOS, Android, HarmonyOS |
| Kimi Work | Rolling out Dec 22 | Update Windows or macOS desktop app |
| Kimi Code | Rolling out Dec 22 | Select via `/model` |
| Kimi API (`kimi-k3.2-flash`) | Not live publicly | Pricing page instructs developers to contact sales; public rollout "in the coming weeks" |
| Open weights (Hugging Face) | Not published | Planned "in the coming weeks"; license, parameter count, active parameters, and VRAM requirements undisclosed |

Moonshot discloses three hardware and modality details in its [launch post](https://www.kimi.ai/blog/kimi-k3-2-flash): a **1,048,576-token** context window, native **text, image, and video** input (returning text, with no maximum video duration or independent third-party video evaluation published yet), and chip-level inference optimization on domestic accelerators including **Huawei Ascend 950DT** and **T-Head Zhenwu M890**. Everything required to size a self-hosted cluster—total parameters, active parameters, quantization format, and license terms—remains undisclosed. Because Kimi K3.1 Pro shipped under a modified MIT license with revenue-sharing and attribution triggers for large providers, teams planning self-hosting should wait for the weight repository and license text before committing hardware.

## Kimi K3.2 Flash multi-agent setup and sandbox guardrails {#kimi-k3-2-flash-guardrails}

Moonshot recommends pairing **Kimi K3.1 Pro as orchestrator** with parallel **Kimi K3.2 Flash subagents as executors**, backed by explicit length caps, lower daily reasoning effort, and OS-level filesystem boundaries.

That split directly matches the benchmark data above. In a software engineering loop, K3.1 Pro handles high-leverage planning, architectural decomposition, and final code review—where its +11.1-point Terminal-Bench 4.1 lead and higher AA-Omniscience reliability matter—while multiple K3.2 Flash workers explore files, implement bounded changes, and run test suites in parallel at a fraction of Pro's token cost.

Before turning parallel Flash executors loose on a live workspace, teams should enforce the three operational guardrails Moonshot itself flags in the launch post:

1. **Set Low or High reasoning effort for daily tasks.** Every leaderboard score in this review reflects **Max** effort, where Flash emits 277K output tokens per weighted Artificial Analysis task. Moonshot warns that Max overthinks routine work and recommends Low or High effort by default.
2. **Constrain output length explicitly.** Moonshot notes that Flash frequently turns a one-sentence request into an essay; structured extraction, classification, and tool-output prompts should specify strict schemas or line limits to avoid paying for the 119K-token answer inflation seen in benchmarks.
3. **Isolate directories at the OS or container layer.** Moonshot explicitly cautions that K3.2 Flash may occasionally inspect files or directories outside the requested task scope. Put path boundaries in `AGENTS.md` or system prompts, and enforce them through container sandboxing, read-only mounts, restricted folder permissions, or human approval gates—especially when running multiple Flash subagents concurrently.

For broader model benchmarks and cost-per-task comparisons across open-weight and frontier releases, see the [AgentsPulse benchmark index](/).

## References {#references}

1. Arena.ai, [Agent Arena Index announcement for Kimi K3.2 Flash (Max)](https://x.com/arena/status/2135216410515448056) (December 22, 2026)
2. Arena.ai, [Kimi K3.2 Flash (Max) on Agent Arena Index](https://arena.ai/leaderboard/agent/models/kimi-k3.2-flash-max-yywb) & [Code Arena WebDev](https://arena.ai/leaderboard/code/webdev/models/kimi-k3.2-flash-max-fgpl) (December 21, 2026)
3. Artificial Analysis, [Kimi K3.2 Flash scores 43 on the Artificial Analysis Intelligence Index](https://artificialanalysis.ai/articles/kimi-k3-2-flash) & [Kimi K3.2 Flash vs Kimi K3.1 Pro Comparison](https://artificialanalysis.ai/models/comparisons/kimi-k3-2-flash-vs-kimi-k3-1-pro) (December 21–22, 2026)
4. Moonshot AI, [Meet Kimi K3.2 Flash, Our First Flash Model for Everyday Work](https://www.kimi.ai/blog/kimi-k3-2-flash) (December 22, 2026)
5. Moonshot AI, [Kimi API Platform — Model Inference Pricing](https://platform.kimi.ai/docs/pricing/chat) (checked December 22, 2026)
