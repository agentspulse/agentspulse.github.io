---
layout: article-sky
article_variant: research-review
lang: en
title: "Muse Ember 1.1: Benchmarks, Pricing, and Independent Eval Limits"
seo_title: "Muse Ember 1.1: Benchmarks, Pricing & Independent Tests"
description: "Muse Ember 1.1 cuts API prices 30% to $0.07/$0.35, drops the 200K surcharge, and scores 41 on Artificial Analysis—with higher hallucinations and mixed costs."
keywords: "muse ember 1.1, muse ember 1.1 benchmark, muse ember 1.1 price, muse ember 1.1 api, muse ember 1.1 openrouter, muse ember 1.1 weights"
tags: [meta, small-models, ai-agents, benchmarks]
categories: [frontier-research]
permalink: /tutorials/muse-ember-1-1/
thumbnail: "/images/muse-ember-1-1/cover.jpg"
og_image: "/images/muse-ember-1-1/cover.jpg"
date: 2026-12-09
last_modified_at: 2026-12-09
author_name: "AgentsPulse Editorial Team"
cover_alt: "Abstract geometric blue hexagonal frames and crossing ellipses on a pale pink and violet background, Meta's header artwork for Muse Ember 1.1"
cover_width: 1200
cover_height: 675
zoomable_images: true
review_eyebrow: "Model benchmark audit"
research_scope: "Meta Muse Ember 1.1 research & developer posts (Dec 8, 2026) · Meta Model API pricing docs · Artificial Analysis independent eval · Plotly DataAnalyticsBench · OpenRouter live telemetry"
scope_note: "Official Meta research benchmarks and sparse-attention serving estimates cross-checked against Artificial Analysis v5.0.2, Plotly's 43-task DataAnalyticsBench, Anthropic's Haiku 5.5 pricing, and OpenRouter runtime metrics."
dek: "Meta's Muse Ember 1.1 drops token rates 30% to $0.07/$0.35 per million, removes the 3x surcharge above 200K tokens, and pushes its Artificial Analysis score from 36 to 41 at $0.077 per task. Independent tests add two sharp caveats: AA-Omniscience hallucinations rose from 17.4% to 24.2%, and Plotly's DataAnalyticsBench run cost more than GPT-6 Luna and Claude Haiku 5.5."
key_takeaways:
  - "Muse Ember 1.1 (`muse-ember-1.1`) uses sparse attention to flatten long-context serving cost, letting Meta cut prices 30% to $0.07 input / $0.35 output / $0.002 cached input per million tokens and eliminate the 3x >200K surcharge."
  - "Artificial Analysis Intelligence Index v5.0.2 rises from 36 to 41 at $0.077 per task (~1.75x cheaper than Ember 1.0), and in Muse Code it scores 46 on Coding Agent Index v2.1—two points ahead of Meta's flagship Muse Wonder (44 at $7.59/task)."
  - "The trade-off is factual reliability and verbosity: AA-Omniscience accuracy sits at 25.0% while hallucinations climbed from 17.4% to 24.2%, and output grew from 84k to 95.9k tokens per Intelligence Index task."
  - "On Plotly's independent 43-task DataAnalyticsBench, Ember 1.1 tied Ember 1.0 at 38/43 (88%) for $0.80 per run—faster and cheaper than 1.0 ($1.04), yet six times pricier than GPT-6 Luna (38/43 at $0.13) and double Claude Haiku 5.5 (37/43 at $0.38)."
article_toc:
  - id: "muse-ember-1-1-vs-1-0"
    label: "1.1 vs 1.0 & Sparse Attention"
  - id: "muse-ember-1-1-price"
    label: "Pricing & Long-Context Cliffs"
  - id: "muse-ember-1-1-benchmarks"
    label: "Official & AA Benchmarks"
  - id: "muse-ember-1-1-independent-tests"
    label: "Hallucinations & Plotly Audit"
  - id: "muse-ember-1-1-api-openrouter"
    label: "API, OpenRouter & Weights"
  - id: "muse-ember-1-1-faq"
    label: "FAQ"
  - id: "references"
    label: "References"
---

Meta's **Muse Ember 1.1** (`muse-ember-1.1`) replaces last month's [Muse Ember 1.0](/tutorials/muse-ember/) as a drop-in subagent model that cuts base API rates by 30%, eliminates the 3x long-context surcharge past 200K tokens, and lifts its Artificial Analysis Intelligence Index score from 36 to 41 at $0.077 per task. On Artificial Analysis's Coding Agent Index v2.1 inside Muse Code, the small model even edges past Meta's flagship Muse Wonder (46 vs. 44) at roughly 1% of the per-task bill.

Independent evaluations split that headline into two very different workload profiles. Artificial Analysis measured higher output verbosity (95.9k tokens per task, up from 84k) alongside a jump in AA-Omniscience hallucinations from 17.4% to 24.2%, while Plotly's 43-question DataAnalyticsBench run billed $0.80 for a 38/43 score that GPT-6 Luna matched for $0.13. The numbers below separate where Muse Ember 1.1 genuinely cuts production agent bills from where a cheaper or better-calibrated model wins.

## Muse Ember 1.1 vs 1.0: Sparse Attention and Long-Context Cost {#muse-ember-1-1-vs-1-0}

Muse Ember 1.1 keeps the same 1,048,576-token context window, 524,288-token output limit, native multimodal inputs (text, images, audio, video, and PDF), and six reasoning-effort settings (`minimal` to `max`, default `max`) as Ember 1.0, while switching to sparse attention so long prompts add far less serving compute per token.

Meta's developer blog attributes the faster long-input processing to sparse attention, and its research post publishes relative GPU serving cost estimates normalized to Muse Ember 1.0 at 32K context (1.0x). Prefill measures new input tokens after a cached prefix, and decode is measured at up to 15 ms per token. Those figures reflect Meta's measured GPU throughput rather than customer billing rates, yet they show why Meta could drop long-context tiering altogether:

| Context Length | Ember 1.0 Prefill | Ember 1.1 Prefill | Ember 1.0 Decode | Ember 1.1 Decode |
|---|---:|---:|---:|---:|
| 32K | 1.0x | 0.8x | 1.0x | 0.8x |
| 48K | 1.2x | 0.9x | 1.2x | 0.8x |
| 64K | 1.3x | 0.9x | 1.3x | 0.8x |
| 128K | 2.1x | 0.9x | 2.2x | 0.9x |
| 256K | 3.5x | 1.0x | 3.8x | 1.2x |
| 512K | 6.6x | 1.2x | 6.9x | 2.2x |
| 1M | 11.9x | 1.9x | 13.1x | 3.5x |

*Relative GPU serving cost estimates from Meta's Muse Ember 1.1 research post (December 8, 2026); Ember 1.0 at 32K = 1.0x.*

At 256K tokens of context, Ember 1.1's estimated decode cost (1.2x) matches what Ember 1.0 needed at 48K (1.2x), and prefill sits flat at 1.0x. At the full 1M-token ceiling, relative prefill drops from 11.9x to 1.9x and decode falls from 13.1x to 3.5x. For multi-step coding or document agents that resend a growing conversation prefix on every tool call, that architectural change matters more than the headline 30% list-price discount.

<img src="/images/muse-ember-1-1/long-context-cost.png" alt="Line charts comparing Muse Ember 1.0 and Muse Ember 1.1 relative serving cost per token across context lengths from 32K to 1M for input prefill and output decode" width="1600" height="863" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Meta AI Research: Relative GPU serving cost per token for prefill (left) and decode (right) from 32K to 1M context, normalized to Muse Ember 1.0 at 32K = 1x.*

## Muse Ember 1.1 Price: Flat 1M Context vs Ember 1.0 and Haiku 5.5 {#muse-ember-1-1-price}

Muse Ember 1.1 costs $0.07 per million input tokens, $0.002 per million cached input tokens, and $0.35 per million output tokens across its entire 1M-token context window once its free launch week ends at 11:59pm PT on December 15, 2026.

During the promotional window (December 8–15), input, output, and cached tokens are $0 on Meta Model API, Muse Code, Google Cloud (subject to capacity), OpenCode, OpenRouter, Oracle, and Vercel. Meta's pricing docs cap free-tier traffic on Meta Model API at **150 RPM and 3,000,000 TPM**, and `muse-ember-1.1` runs in Standard mode only—your prompts and outputs are not used to train Meta models, and Contributor mode discounts are not offered on the API (Muse Code subscriptions still default to Contributor mode unless toggled off in settings). Web search grounding adds $2.50 per 1,000 queries.

The bigger billing shift shows up once prompts cross rival long-context cliffs. Both Muse Ember 1.0 (above 200K input tokens, cached tokens included) and Anthropic's Claude Haiku 5.5 (above 100K prompt tokens) reprice the entire request at a higher tier rather than only the overflow tokens:

| Model & Prompt Tier | Input / 1M | Cached Read / 1M | Output / 1M | Context Cliff |
|---|---:|---:|---:|---|
| **Muse Ember 1.1** (all lengths) | **$0.07** | **$0.002** | **$0.35** | None (flat to 1M) |
| Muse Ember 1.0 (≤200K input) | $0.10 | $0.004 | $0.50 | — |
| Muse Ember 1.0 (>200K input) | $0.30 | $0.012 | $1.50 | 3x on full request past 200K |
| Claude Haiku 5.5 (≤100K input) | $0.10 | $0.010 | $0.50 | Cache writes $0.125 (5m) / $0.20 (1h) |
| Claude Haiku 5.5 (>100K input) | $0.50 | $0.050 | $2.50 | 5x on full request past 100K |
| Muse Spark 1.3 (Standard) | $1.25 | $0.150 | $4.25 | None |
| Muse Wonder 1.0 (Standard) | $4.00 | $0.200 | $20.00 | None |

*List rates from Meta Model API pricing docs and Anthropic Claude Platform pricing docs, verified December 9, 2026. Anthropic notes that Claude 4.7+ models also use a tokenizer that produces roughly 30% more tokens for the same text.*

Below 100K tokens, Muse Ember 1.1 is 30% cheaper than Ember 1.0 and Claude Haiku 5.5 on fresh tokens, and 5x cheaper than Haiku 5.5 on cache hits ($0.002 vs. $0.010). Above 100K tokens, Haiku 5.5 jumps to $0.50/$2.50—making Ember 1.1 roughly 7x cheaper on input and output and 25x cheaper on cached reads before accounting for tokenizer differences. Above 200K tokens, Ember 1.1 cuts Ember 1.0's effective rate by 76.7% on fresh tokens and 83.3% on cached reads. As we broke down in our [coding agent FinOps analysis](/tutorials/coding-agents-finops-cost-per-successful-task/), list token rates only tell half the story; actual spend still depends on how many reasoning tokens and tool calls a model burns per task.

## Muse Ember 1.1 Benchmarks: Official Scores vs Independent Baselines {#muse-ember-1-1-benchmarks}

On Artificial Analysis Intelligence Index v5.0.2 at maximum reasoning effort, Muse Ember 1.1 scores 41 (exact 40.8) at $0.077 per task—up 5 points from Ember 1.0 (36 at $0.136), ahead of Claude Haiku 5.5 (37 at $0.411) and GPT-6 Luna (28 at $0.152), and ranking #1 of 12 models priced below $0.15 per million blended tokens.

Artificial Analysis reports that Ember 1.1 is the cheapest model scoring 30 or higher on its Intelligence Index: GPT-6.2 Sol at low effort matches the 41 score, but costs $0.18 per task—more than twice as much. Compared against Meta's own frontier lineup, Ember 1.1 trails Muse Wonder (max, 44) by 3 index points while costing roughly 1/90th as much per task ($0.0773 vs. $6.95). It also outscores [Amazon Ergo](/tutorials/amazon-ergo-benchmarks/) (38) despite Ergo's 1.1T-parameter open-weight MoE footprint.

<img src="/images/muse-ember-1-1/intelligence-vs-cost.png" alt="Scatter plot of Artificial Analysis Intelligence Index v5.0.2 scores against cost per task in USD comparing Muse Ember 1.1, Muse Ember 1.0, Claude Haiku 5.5, and GPT-6 Luna across reasoning effort settings" width="1600" height="828" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Meta AI Research using Artificial Analysis Intelligence Index v5.0.2 data (December 8, 2026): each point marks one reasoning-effort setting at list pricing.*

Meta's release table splits across third-party benchmarks (Artificial Analysis, Vals AI) and Meta's own evaluation suite. All runs use maximum reasoning effort except Claude Haiku 5.5 at high effort on Agent Arena Index and Arena-3D:

| Benchmark | Source / Harness | Ember 1.1 (max) | Ember 1.0 (max) | Haiku 5.5 (max) | GPT-6 Luna (max) |
|---|---|---:|---:|---:|---:|
| **Artificial Analysis Index v5.0.2** | Artificial Analysis | **41** | 36 | 37 | 28 |
| **Vals Index v2.2** | Vals AI | **61.7** | 58.1 | 57.0 | 50.3 |
| **AutomationBench-AA** (pass@1) | Artificial Analysis | **42.2** | 37.8 | 13.9 | 20.2 |
| **Agents' Last Exam** (Linux split*) | Meta internal loop | **66.4** | 61.6 | 57.0 | 57.1 |
| **Personal Superintelligence Index** | Meta internal composite | **50.6** | 46.7 | 36.1 | 37.8 |
| **Agent Arena Index** | Agent Arena (Dec 8) | **1,125** | 1,098 | 1,103 (high) | 1,100 |
| **Terminal-Bench 4.1-AA** | AA (`mini-swe-agent`) | **54.0** | 41.9 | 33.3 | 12.6 |
| **Coding Agent Index v2.1-AA** | AA (vendor harnesses) | **46** | 40 | 30 | 26 |
| **FrontierCode 2.0.1-AA** | Artificial Analysis | 29.7 | 27.0 | **34.9** | 25.2 |
| **Arena-3D (Elo)** | AA-3D (Dec 8) | **1,690** | 1,577 | 1,630 (high) | 1,586 |
| **GDP.pdf-AA** | Artificial Analysis | **27.4** | 22.8 | 20.8 | 22.8 |
| **OSWorld 2.1** (partial / binary) | Meta eval suite | **75.7 / 39.1** | 69.5 / 33.8 | 68.9 / 27.8 | 50.5 / 17.0 |

*Table from Meta's Muse Ember 1.1 launch post and evaluation methodology (December 8, 2026). \*Agents' Last Exam excludes 5 of 105 Linux tasks across all models due to storage limits or script errors; Meta notes internally run competitor setups are best-effort.*

### Muse Ember 1.1 vs Claude Haiku 5.5 coding benchmarks

Two coding results stand out. First, Terminal-Bench 4.1 jumped 12.1 points (41.9 to 54.0) under the same `mini-swe-agent` harness, and on Artificial Analysis's Coding Agent Index v2.1—where each lab's model runs inside its own coding harness (Muse Code, Claude Code, Codex)—Muse Ember 1.1 scored **46 at $0.08 per task**, beating Meta's own flagship Muse Wonder (**44 at $7.59 per task**) and Ember 1.0 (40). On AA-3D interactive 3D generation, Ember 1.1 climbed from 18th to 10th out of 34 models at $0.07 per task.

Second, Ember 1.1 still trails Claude Haiku 5.5 on **FrontierCode 2.0.1-AA** (29.7 vs. 34.9), which grades whether a repository maintainer would merge a proposed code change. For teams comparing low-cost coding subagents, our [MAI Code 2 Flash benchmark breakdown](/tutorials/mai-code-2-flash/) tracks the same cost-per-task tradeoff across rival lightweight coding models.

## Muse Ember 1.1 Hallucination Rate and Plotly DataAnalyticsBench Results {#muse-ember-1-1-independent-tests}

Independent runs from Artificial Analysis and Plotly expose two practical limits missing from Meta's launch post: Muse Ember 1.1 hallucinates more often on ungrounded knowledge questions (24.2% vs. 17.4%) and costs $0.80 on Plotly's 43-question SQL benchmark—six times GPT-6 Luna's $0.13 for the same 38/43 score.

### Muse Ember 1.1 hallucination rate and token verbosity

Artificial Analysis measured **95.9k output tokens per Intelligence Index task** on Muse Ember 1.1 (max), up from 84k on Ember 1.0 and above the 83.6k median for comparable low-price models. The 1.75x drop in per-task cost ($0.136 to $0.0773) happened because Meta's 30% fresh-token cut and 50% cache-read cut outweighed the extra reasoning tokens.

The sharper change is on **AA-Omniscience v1.1**, Artificial Analysis's factual-knowledge exam. Accuracy edged up from **21.1% to 25.0%**, which remains the lowest among similarly scoring peers. Because Ember 1.1 abstains less frequently than Ember 1.0 did (Ember 1.0 declined 64% of Omniscience questions), its **hallucination rate climbed from 17.4% to 24.2%**. That makes grounding mandatory: feed Muse Ember 1.1 files, tool outputs, schemas, or search results rather than asking it to answer factual queries from parametric memory.

### Plotly DataAnalyticsBench cost vs GPT-6 Luna and Hy4 flash

On December 8, Plotly ran Muse Ember 1.1 through OpenRouter inside its Plotly Studio Embedded agent harness on **DataAnalyticsBench**, a private 43-question SQL and data-analysis exam over a synthetic 19.9M-row wind-energy warehouse (44 tables, 554 columns), priced at published list rates. Every model gets a single run (Plotly notes repeat runs of other models vary by up to 3 points, so 1–2 point differences are close to ties):

| Model | Score (of 43) | Hidden Needles | Data Quality | Stats Traps | Full Run Cost | Median Time / Q | Open Weights |
|---|---:|---:|---:|---:|---:|---:|---|
| **Muse Ember 1.1** | 38 (88%) | 3 / 5 | 2 / 3 | 3 / 5 | $0.80 | 18 s | No |
| Muse Ember 1.0 | 38 (88%) | 1 / 5 | 3 / 3 | 4 / 5 | $1.04 | 28 s | No |
| **GPT-6 Luna** | 38 (88%) | 2 / 5 | 3 / 3 | 3 / 5 | **$0.13** | 18 s | No |
| **Hy4 flash** | 39 (91%) | — | — | — | **$0.13** | — | Yes |
| **Particle-1** | **40 (93%)** | 3 / 5 | 2 / 3 | 5 / 5 | $0.35 | 16 s | No |
| Claude Haiku 5.5 | 37 (86%) | 2 / 5 | 3 / 3 | 2 / 5 | $0.38 | 14 s | No |

*Source: Plotly DataAnalyticsBench report (December 8, 2026); all models passed 20/20 analytics, 5/5 ambiguous, and 5/5 impossible questions. Hy4 flash breakdown rows are not itemized in Plotly's summary table.*

<img src="/images/muse-ember-1-1/plotly-data-analytics-frontier.webp" alt="Plotly DataAnalyticsBench scatter plot showing tasks passed against log-scale cost per full run across 67 models, with Muse Ember 1.1 circled at 88 percent for $0.80 to the right of the GPT-6 Luna, Hy4 flash, and Particle-1 frontier" width="1600" height="1133" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Plotly DataAnalyticsBench (December 8, 2026): Muse Ember 1.1 (circled at 88% / $0.80) sits to the right of the cost-accuracy frontier formed by GPT-6 Luna, open-weight Hy4 flash, Particle-1, Hy4, and GPT-6.1 Sol.*

Against Ember 1.0, version 1.1 is clearly a better analytics worker: it cut total run time from 1 hour 42 minutes to 25 minutes, used 25% fewer total tokens (19.9M), lowered run cost from $1.04 to $0.80, and found 3 of 5 hidden needles instead of 1 (in one case executing 77 tool calls to dig out the pattern, with only 1 provider error across 387 requests). Yet it gave back one point each on data quality and statistics traps, tying 1.0 at 38/43 (28th of 67 models). Because it burns far more tokens per analytics query than GPT-6 Luna or [Hy4 Flash](/tutorials/hy4-flash-gguf/), both of those models match or beat its score at $0.13—roughly one-sixth of Ember 1.1's $0.80 bill.

## Muse Ember 1.1 API, OpenRouter Speed, and Open Weights Status {#muse-ember-1-1-api-openrouter}

Muse Ember 1.1 is available immediately through the Meta Model API (`muse-ember-1.1`), Muse Code, Google Cloud, Cloudflare, Oracle, Vercel, Box, OpenCode (`muse-ember-1.1-free`), and OpenRouter (`meta/muse-ember-1.1:free`), with no downloadable open weights and no disclosed parameter count.

### Muse Ember 1.1 OpenRouter latency and throughput

Switching from `muse-ember-1.0` to `muse-ember-1.1` requires only changing the model ID string. It shares the same request schema as Muse Spark across Meta's Responses, Chat Completions, and Messages endpoints, making it straightforward to sit behind an [enterprise model gateway](/tutorials/model-gateway-enterprise-ai-control-plane/) where a frontier planner (Muse Wonder, Opus 5.5, or Gemini 4 Neon) delegates repetitive file reads, tests, and extraction loops to Ember 1.1.

During the free launch week on OpenRouter, only the `meta/muse-ember-1.1:free` slug is active (a separate paid slug is not listed yet). Live OpenRouter telemetry on December 9 shows two backing providers:
- **Meta direct**: P50 latency 2.09 s, **351 tok/s** throughput, 100.00% uptime.
- **Google Vertex**: P50 latency 3.21 s, **175 tok/s** throughput, 99.45% uptime.

Artificial Analysis separately measured Meta's first-party endpoint at 349–382 tok/s with a 7.73–8.21 s time to first answer token (including reasoning) and 4.2–4.6 minutes per Intelligence Index task. OpenRouter's early traffic leaderboard confirms the coding-subagent pull: Kilo Code (38.8B tokens), Hermes Agent (26.7B), pi (16.5B), and omp (14.4B) account for the top public volume.

### Muse Ember 1.1 open weights and parameter status

Early Hacker News discussion split along predictable lines. Developer Simon Willison noted a clear jump in SVG code generation quality on `1.1 max` over `1.0 max`, while multiple commenters criticized Meta for keeping even its smallest utility model proprietary. One commenter contrasted Ember 1.1's closed API with Meta's small open-weight Muse Glimmer (score 6 on Artificial Analysis vs. 25 for [Qwen4 35B A3B](/tutorials/qwen-4-35b-a3b-benchmarks/)), though another noted Meta did ship the much larger Muse Spark Open (816B-A42B) in October. Teams that require self-hosting or data residency still need to look at our [best open-weight models roundup](/tutorials/best-open-weight-models/) rather than Muse Ember.

### Should you upgrade from Muse Ember 1.0 to 1.1

- **Upgrade immediately from Ember 1.0**: Same request body, 30% lower base price, 76.7%–83.3% cheaper past 200K context, faster execution, and higher agent/coding scores.
- **Strong fit for long-context coding and SaaS subagents**: Workloads regularly crossing 100K–256K cached context—where Claude Haiku 5.5 hits its 5x price cliff—and terminal/tool loops grounded in repository files or API responses.
- **Test before deploying on analytics or open-ended Q&A**: Unretrieved factual tasks hit the 24.2% hallucination rate, and verbose SQL-agent loops can cost more than GPT-6 Luna or Hy4 Flash. Run your own prompt traces during the free window before December 15.

## Muse Ember 1.1 FAQ {#muse-ember-1-1-faq}

### How much does Muse Ember 1.1 cost after December 15?

Muse Ember 1.1 is free through 11:59pm PT on December 15, 2026 (rate limited to 150 RPM and 3M TPM on Meta Model API). Starting December 16, Meta charges $0.07 per million input tokens, $0.002 per million cached input tokens, and $0.35 per million output tokens flat across the entire 1M-token context window, with no long-context surcharge.

### Does Muse Ember 1.1 have open weights or disclosed parameters?

No. Muse Ember 1.1 is a proprietary, API-only model available on Meta Model API, Muse Code, and partner clouds such as Google Cloud and OpenRouter. Meta has not published its weights or parameter count; Meta's open-weight Muse releases remain Muse Spark Open and Muse Glimmer.

### Should you use Muse Ember 1.1 instead of Claude Haiku 5.5?

For multi-step terminal coding, SaaS workflow automation, and prompts over 100K tokens, Muse Ember 1.1 scores higher on Artificial Analysis (41 vs. 37; Terminal-Bench 4.1 54.0 vs. 33.3) and avoids Haiku 5.5's 5x surcharge past 100K tokens. Keep Claude Haiku 5.5 if your workload prioritizes FrontierCode mergeable patches (34.9 vs. 29.7) or lower-hallucination knowledge recall without retrieval.

## References {#references}

1. Meta AI Research, [Muse Ember 1.1: Pushing the Intelligence-Efficiency Frontier](https://research.meta.ai/blog/muse-ember-1-1), December 8, 2026.
2. Meta for Developers, [Build for everyday coding and agent workflows with Muse Ember 1.1](https://dev.meta.ai/resources/blog/build-with-muse-ember-1-1) and [Pricing and rate limits](https://dev.meta.ai/docs/pricing-rate-limits), December 2026.
3. Artificial Analysis, [Meta's Muse Ember 1.1 scores 41 on the Intelligence Index, up 5 points at about 1.75x lower Cost per Task](https://artificialanalysis.ai/articles/muse-ember-1-1) and [model page](https://artificialanalysis.ai/models/muse-ember-1-1), December 8–9, 2026.
4. Plotly, [Meta Muse Ember 1.1 Benchmark Results for Data Analysis](https://plotly.com/blog/meta-muse-ember-1-1-plotly-data-analytics-bench/), December 8, 2026.
5. Anthropic, [Claude Platform Pricing](https://platform.claude.com/docs/en/about-claude/pricing) (Claude Haiku 5.5 tier reference) and OpenRouter [Muse Ember 1.1 live telemetry](https://openrouter.ai/meta/muse-ember-1.1:free), accessed December 9, 2026.

