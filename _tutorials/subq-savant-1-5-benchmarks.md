---
layout: article-sky
article_variant: research-review
lang: en
title: "SubQ Savant 1.5 Benchmarks, 4M Context Economics, and Claude Code Setup"
seo_title: "SubQ Savant 1.5 Benchmarks: Cost, Latency & Claude Code"
description: "SubQ Savant 1.5 benchmarks across Artificial Analysis and Plotly, real cached cost vs 277k-token verbosity, 4M SSA vs RAG, and Claude Code ZDR setup."
keywords: "subq savant 1.5, subq savant benchmarks, subq savant artificial analysis, subq savant, long context llm vs rag"
tags: [subquadratic, long-context, coding-agents, benchmarks, claude-code, api-pricing]
categories: [frontier-research]
permalink: /tutorials/subq-savant-1-5-benchmarks/
thumbnail: "/images/subq-savant-1-5-benchmarks/cover.png"
og_image: "/images/subq-savant-1-5-benchmarks/cover.png"
date: 2026-12-24
last_modified_at: 2026-12-24
author_name: "AgentsPulse Editorial Team"
cover_alt: "SubQ Savant 1.5 title card showing Savant in serif lettering above a pixel-matrix 1.5 grid with colored accent squares on a black background"
cover_width: 1200
cover_height: 675
zoomable_images: true
review_eyebrow: "Long-context coding model benchmarks & engineering review"
research_scope: "SubQ Savant 1.5 (subq-savant-1.5) · 4M-token closed API · released Dec 21, 2026"
scope_note: "Based on Subquadratic's December 21, 2026 release post and API documentation, Artificial Analysis Coding Agent Index v2.1 and Intelligence Index v5.1/v5.1.1 evaluations (checked December 24, 2026), Plotly's December 22 DataAnalyticsBench run, live OpenRouter and Vercel AI Gateway telemetry, and Iluvatar Labs' December 7 retrieval comparison (which tested Savant 1.4, not 1.5)."
dek: "Subquadratic released SubQ Savant 1.5 with a flat-priced 4M-token context window ($0.10 input / $0.50 output per 1M tokens) and a #1 score of 73.7% on SWE-Atlas-QnA-AA. Independent evaluations from Artificial Analysis and Plotly reveal a sharper trade-off: elite codebase Q&A at $0.39 per task paired with a mid-pack Intelligence Index of 37–38, heavy 277k-token reasoning verbosity, and strict API and Zero Data Retention constraints."
key_takeaways:
  - "On Artificial Analysis Coding Agent Index v2.1 (Claude Code, max effort), SubQ Savant 1.5 scores 51.3 at $0.49 per task—21.7 points ahead of Claude Haiku 5.5 and 25.4 points ahead of GPT-6 Luna—driven by a #1 finish on SWE-Atlas-QnA-AA (73.7%, leading Python at 79%, Go at 76%, and C at 59%)."
  - "Capability splits sharply by task type: Savant 1.5 scores 76.1% on AutomationBench-AA and 73.7% on codebase Q&A, while trailing frontier models on FrontierCode-AA 2.0 (31.1%), Terminal-Bench 4.1 (49.0%), Intelligence Index (37 on v5.1; 38 on v5.1.1), AA-Omniscience non-hallucination (36.3%, #72/94), and MLCR-AA medical long-context (18.9%)."
  - "Always-on reasoning drives heavy token burn on multi-step benchmarks: Artificial Analysis records 277k output tokens and 29.7 minutes per Intelligence Index task ($0.92/task), and Plotly's DataAnalyticsBench logs 59.1M total tokens ($1.15 list, 48s median), putting Savant 1.5 behind Mistral 5 Flash ($0.40) and Hy4 Flash ($0.13) on short-to-medium context analytics."
  - "Live interactive gateways tell a different cost story when caching hits: OpenRouter reports a 96.3% cache hit rate ($0.0069/M effective input, 2.90s P50 latency) and Vercel AI Gateway logs 98% cache hits (3.15s P50 TTFT)."
  - "Production setup has four concrete traps: temperature is locked at 1 and reasoning cannot be disabled (HTTP 400 otherwise), Claude Code requires a local proxy plus CLAUDE_CODE_MAX_CONTEXT_TOKENS=4000000 to avoid 1M compaction, and self-serve Zero Data Retention works only on SubQ's direct API—while OpenRouter flags Subquadratic as Provisional and Vercel AI Gateway lists ZDR as No."
article_toc:
  - id: "subq-savant-15-benchmarks-coding-agent-index-vs-intelligence-index"
    label: "Coding vs Intelligence Benchmarks"
  - id: "subq-savant-15-latency-and-verbosity-artificial-analysis-vs-live-gateways"
    label: "Latency, Verbosity & Plotly"
  - id: "subq-savant-15-pricing-and-rate-limits-list-rates-vs-cached-cost"
    label: "Pricing, Caching & Rate Limits"
  - id: "long-context-llm-vs-rag-subq-ssa-4m-window-and-open-retrieval"
    label: "4M SSA Context vs Open Retrieval"
  - id: "how-to-set-up-subq-savant-15-in-claude-code-and-api-restrictions"
    label: "Claude Code & API Setup"
  - id: "subq-savant-15-data-retention-and-zero-data-retention-limits"
    label: "Data Retention & ZDR Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/claude-code-auto-compact-window/"
    title: "Claude Code Auto Compact Window: 400K Default, Settings, and 1M Fix"
    description: "How Claude Code triggers context compaction and how context environment overrides work."
  - url: "/tutorials/mistral-5-flash-benchmark/"
    title: "Mistral 5 Flash Benchmark: Cost per Task, vs DeepSeek V4.1, and $1B License"
    description: "Benchmarks and cost-per-task profile of the open-weight peer that ties Savant 1.5 on Intelligence Index and beats it on Plotly's exam."
  - url: "/tutorials/qwen-4-35b-a3b-benchmarks/"
    title: "Qwen 4 35B A3B Benchmarks, Architecture, and Local GGUF Limits"
    description: "The 35B MoE open-weight model Iluvatar Labs paired with open retrieval to challenge SubQ Savant's 4M window."
---

Subquadratic released **SubQ Savant 1.5** (`subq-savant-1.5`) on December 21, 2026, nineteen days after launching Savant 1.4. The checkpoint keeps the same **4,194,304-token (4M)** context window and flat **$0.10 input / $0.01 cached / $0.50 output per 1M tokens** list pricing—with a 50% launch discount through December 27, 2026—while targeting the coding, tool-calling, and long-horizon gaps reported across the 100 trillion tokens Subquadratic says it served to more than 250,000 users during its first 19 days.

Independent measurements from Artificial Analysis and Plotly now separate what SubQ Savant 1.5 excels at from where its economics break down. In Artificial Analysis's Coding Agent Index v2.1, Savant 1.5 running inside Claude Code ranks **#1 overall on SWE-Atlas-QnA-AA at 73.7%** ($0.39 per task) and hits **51.3 overall at $0.49 per task**, placing it on the cost-accuracy Pareto frontier. On general reasoning and shorter-context agentic analytics, however, its always-on reasoning loop emits **277k output tokens per Intelligence Index task** (29.7 minutes per task, Intelligence Index **37–38**) and **59.1M total tokens on Plotly's DataAnalyticsBench** ($1.15 list price), trailing faster, less verbose models whenever a 4M window is unnecessary.

## SubQ Savant 1.5 benchmarks: Coding Agent Index vs Intelligence Index

On Artificial Analysis Coding Agent Index v2.1 (run in Claude Code at `max` effort), SubQ Savant 1.5 scores **51.3** (rounded to 51) at **$0.49 per task**, beating Claude Haiku 5.5 (29.6) by 21.7 points and GPT-6 Luna (25.9) by 25.4 points, while landing at **37** on Intelligence Index v5.1 (**38** on the updated December 24 v5.1.1 model page).

<img src="/images/subq-savant-1-5-benchmarks/coding-agent-pareto.png" alt="Artificial Analysis Coding Agent Index v2.1 bar chart and log-scale score vs cost per task Pareto frontier chart highlighting Claude Code with SubQ Savant 1.5 at 51 points and $0.49 per task" width="1600" height="1614" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Figure 1. Artificial Analysis Coding Agent Index v2.1 overall scores (top) and average pay-per-token cost per task Pareto frontier (bottom). Source: Artificial Analysis, December 21, 2026.*

The gap between Savant 1.5's coding-agent rank and its general intelligence rank comes straight from task asymmetry. Across the three benchmarks that make up the Coding Agent Index, Savant 1.5 leads every evaluated model on **SWE-Atlas-QnA-AA** (124 codebase technical-question tasks) at **73.7%** ($0.39 per task), ahead of Muse Wonder Full (`max` in Muse Code, 69%, no public API), MAI Code 2.1 (`max` in GitHub Copilot, 68%, no public API), Gemini 4 Neon (`xhigh`, 68%), Claude Opus 5.5 (65.9%), Claude Sonnet 5.5 (64.2%), and [DeepSeek V4.1 Flash 1214](/tutorials/deepseek-v4-1-flash-1214-benchmarks/) (63.4%). Artificial Analysis notes that Savant 1.5 posts the top public coding-agent score in three of SWE-Atlas-QnA-AA's four languages: **Python (79%)**, **Go (76%)**, and **C (59%)**.

<img src="/images/subq-savant-1-5-benchmarks/swe-atlas-qna.png" alt="Bar chart of SWE-Atlas-QnA-AA benchmark scores showing Claude Code with SubQ Savant 1.5 ranked first at 74 ahead of Muse Wonder Full at 69, MAI Code 2.1 at 68, and Gemini 4 Neon at 68" width="1600" height="689" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Figure 2. SWE-Atlas-QnA-AA codebase question-answering scores across public and preview coding agents. Source: Artificial Analysis, December 21, 2026.*

Once the task shifts from reading a repository to shipping merge-ready patches or solving open-ended terminal and science problems, the curve bends the other way. On **FrontierCode-AA 2.0** (132 repository implementation tasks), Savant 1.5 scores **31.1%** in Claude Code ($0.32 per task; 31.9% standalone)—still on the cost-efficiency Pareto frontier, yet 8 to 13.5 points behind Claude Sonnet 5.5 (39.1%), GPT-6.2 Sol (40.4%), Claude Opus 5.5 (44.0%), and [GPT-6.3 Astra](/tutorials/sonnet-5-6-vs-astra-6-3/) (44.6%). On **Terminal-Bench 4.1** (66 end-to-end terminal tasks), Savant 1.5 reaches **49.0%** in Claude Code (47.0% standalone), beating Haiku 5.5 (31.8%) and GPT-6 Luna (15.2%) while trailing MAI Code 2.1 (54%), DeepSeek V4.1 Flash 1214 (54.0%), and frontier models above 60%.

<img src="/images/subq-savant-1-5-benchmarks/coding-breakdown.png" alt="Grouped bar chart comparing FrontierCode-AA 2.0, Terminal-Bench 4.1, and SWE-Atlas-QnA-AA component scores, showing SubQ Savant 1.5 at 31, 49, and 74" width="1600" height="732" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Figure 3. Coding Agent Index v2.1 split by component benchmark, showing Savant 1.5's concentration in SWE-Atlas-QnA-AA (74) relative to Terminal-Bench 4.1 (49) and FrontierCode-AA 2.0 (31). Source: Artificial Analysis, December 21, 2026.*

The table below compiles all Artificial Analysis scores published across Subquadratic's December 21 table (run as of December 20, each model in its own official coding harness) and Artificial Analysis's live December 24 evaluation feed.

| Model (Official Harness) | Coding Agent Index | SWE-Atlas QnA | Terminal-Bench 4.1 | FrontierCode 2.0 | AutomationBench | AA Intelligence Index | Context |
|---|---|---|---|---|---|---|---|
| **SubQ Savant 1.5** | **51.3** ($0.49/task) | **73.7%** ($0.39) | 49.0% (47.0% standalone) | 31.1% ($0.32) | 76.1% | 37 / 38 (v5.1.1) | **4M** |
| Claude Haiku 5.5 | 29.6 | 33.9% | 31.8% | 23.1% | 45.9% | 34 | 1M |
| GPT-6 Luna | 25.9 | 38.4% | 15.2% | 24.1% | 45.9% | 24 | 1M |
| DeepSeek 4.1 Flash 1214 | 49.0 | 63.4% | 54.0% | 29.5% | 75.8% | 38 / 40 | 1M |
| Gemini 4 Hydrogen | 52.3 | 60.2% | 60.1% | 36.6% | **85.4%** | 50 | 1M |
| Claude Sonnet 5.5 | 56.3 | 64.2% | 65.7% | 39.1% | 69.3% | 52 | 1M |
| Claude Opus 5.5 | **58.2** | 65.9% | 64.6% | 44.0% | 64.7% | 55 | 1M |
| GPT-6.3 Astra | 55.3 | 55.1% | **66.2%** | **44.6%** | 82.4% | **61** | 1M |

Two sub-evaluations in Artificial Analysis's live feed expose narrower boundaries beyond coding. On **AA-Omniscience v1.1**, Savant 1.5 records 39.8% accuracy (#35 of 94) and a **36.3% non-hallucination rate (#72 of 94)**, meaning it guesses frequently when asked parametric knowledge questions outside provided files. On **MLCR-AA** (medical long-context reasoning), it scores **18.9% (#48 of 126)**, showing that a 4M window alone does not close domain-specialized reasoning gaps. Its Intelligence Index score (37 on v5.1; 38 on v5.1.1) places it level with [GLM-5.4](/tutorials/glm-5-4-loop-transformer/) (37) and [Mistral 5 Flash](/tutorials/mistral-5-flash-benchmark/) (37), well above the 26 median for the $0.15–$1 blended price tier, yet 20+ points behind Claude Opus 5.6 (65), Claude Fable 5.2 (62), and GPT-6.3 Astra (61).

In practice, that split points directly to the multi-model coordinator pattern Subquadratic highlights from its production logs: use SubQ Savant 1.5 to hold full repositories, traces, or filings in context and synthesize plans, then hand high-difficulty patches or final verification to a frontier model such as Claude Opus 5.5/5.6, Sonnet 5.5, GPT-6.3 Astra, DeepSeek, or Gemini.

<p><strong>Routing companion models in a multi-model stack.</strong> When SubQ Savant 1.5 handles whole-repo context and codebase Q&amp;A while Claude, OpenAI, DeepSeek, or Gemini models handle final code edits and verification, teams running several providers under one billing key can use a shared gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=subq-savant-1-5-benchmarks" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> for those companion APIs alongside Subquadratic's direct endpoint.</p>

## SubQ Savant 1.5 latency and verbosity: Artificial Analysis vs live gateways

SubQ Savant 1.5 is cheap per token yet slow and verbose on deep-reasoning suites: Artificial Analysis measures **277k output tokens per Intelligence Index task** (vs. a 134k peer median), **77.15 seconds to first answer token**, and **29.7 minutes per task** at 155 tok/s, while live interactive traffic on OpenRouter and Vercel AI Gateway completes in **2.90–3.15 seconds P50**.

Two mechanics create that tenfold gap between benchmark runtime and interactive gateway speed:

1. **Reasoning cannot be turned off, and heavy benchmarks push `max` effort.** Because reasoning tokens bill and stream as completion tokens, hard multi-step benchmarks trigger long thinking chains before emitting the first visible answer token. On Artificial Analysis's December 24 Intelligence Index comparison, Savant 1.5 takes **29.7 minutes per task** (#24 of 28 in its class, vs. 10.5-minute median)—slower than GPT-6.2 Sol (11.8 min), GPT-6.3 Astra (17.5 min), Gemini 4 Neon (20.0 min), DeepSeek V4.1 Flash 1214 (23.1 min), Qwen4 Max (23.3 min), and Claude Opus 5.6 (26.4 min), and faster only than Kimi K3.1 Pro (40.8 min) and Claude Fable 5.2 (51.3 min). Even with 277k output tokens and 71.2M input tokens per task, its low token rates keep weighted Intelligence Index cost at **$0.92 per task**—cheaper than GPT-6.2 Sol ($1.14), DeepSeek V4.1 Flash 1214 ($1.17), Qwen4 Max ($3.65), and Opus 5.6 ($11.54).
2. **Plotly's DataAnalyticsBench confirms that token burn can erase the per-token price advantage on shorter-context tasks.** On December 22, 2026, Plotly ran SubQ Savant 1.5 through its 43-question agentic data-analytics exam (single run per model; Plotly notes repeat runs can shift 1–3 points). Savant 1.5 scored **39/43 (A-)**, tying for 27th of 76 models, at **$1.15 list price** ($0.58 at the 50% launch promo) and a **48-second median per question** (56th fastest of 76, vs. 26s board median). The culprit was volume: Savant 1.5 burned **59.1M tokens** across the 43 questions, missing Plotly's cost-accuracy frontier at both list and promo pricing.

| Model (Plotly DataAnalyticsBench, Dec 22, 2026) | Score (43 Qs) | Full Run Cost (List) | Median Time / Q | Total Tokens Used |
|---|---|---|---|---|
| **SubQ Savant 1.5** | 39/43 (A-) | $1.15 ($0.58 promo) | 48s | **59.1M** |
| **Mistral 5 Flash** | **41/43 (A)** | **$0.40** | **14s** | 12.7M |
| **Tencent Hy4 Flash** | 39/43 (A-) | **$0.13** | 29s | 15.2M |
| **GPT-6 Luna** | 38/43 (B+) | **$0.13** | 18s | **5.6M** |
| **Claude Sonnet 5.6** | **42/43 (A+)** | $7.08 | 15s | 7.8M |

That cross-benchmark comparison aligns with the [cost-per-successful-task FinOps framework](/tutorials/coding-agents-finops-cost-per-successful-task/): low list rates do not guarantee the lowest invoice when an agent loops through verbose reasoning on small-to-medium contexts. On Plotly's exam, Savant 1.5 used 4.7× more tokens than Mistral 5 Flash and 10.5× more than GPT-6 Luna, ending up both slower and pricier per completed run.

Live gateway telemetry captures the opposite workload—shorter interactive turns and warm prompt caches. Checked on December 24, 2026, OpenRouter's 3-day telemetry for `subquadratic/subq-savant-1.5` shows **2.90s P50 latency**, **100 tok/s P50 throughput**, **99.99% uptime**, and **99.83% availability**; Vercel AI Gateway's 24-hour telemetry logs **3.15s P50 TTFT** (4.2s table latency), **524.20 tps P50 throughput**, and **99.90%** provider uptime. Those figures reflect mixed production requests rather than cold 4M-token prefills (for Savant 1.4, Subquadratic previously reported cold TTFT of 10.28s at 1M tokens and 45.00s at 4M tokens).

## SubQ Savant 1.5 pricing and rate limits: list rates vs cached cost

SubQ Savant 1.5 lists at **$0.10 input, $0.01 cached input, and $0.50 output per 1M tokens** across its entire 4M context window with no long-context surcharge ($0.20/M for image inputs), discounted **50% ($0.05 / $0.005 / $0.25)** through December 27, 2026 at 11:59 PM PST.

The flat long-context rate is where Savant 1.5 pulls away from models that look comparable at short prompt lengths. Subquadratic reports that **68%** of its first 100 trillion tokens sat in prompts above 300K tokens and **34%** exceeded 1M tokens. Above 100K tokens, Claude Haiku 5.5 jumps 5× to **$0.50 input / $2.50 output**; above 272K tokens, GPT-6 Luna doubles to **$0.20 input / $0.75 output**; Claude Sonnet 5.5 stays at **$2.00 input / $10.00 output** (20× Savant's list rate), and GPT-6.3 Astra climbs to **$16.00 input / $60.00 output** above its threshold.

Live gateway billing shows how aggressively prompt caching compresses real input spend in multi-turn coding sessions. On OpenRouter, SubQ Savant 1.5 currently achieves a **96.3% cache hit rate**, pushing the weighted-average effective input price users actually pay down to **$0.006905 per 1M tokens** (during the 50% launch window; output averages $0.2497/M). Vercel AI Gateway records a **98% cache hit rate**. To keep those cache hits across multi-turn agent loops on the direct API, SubQ's documentation specifies sending the same `prompt_cache_key` (or `x-session-id` header) on every turn.

For developers who prefer predictable monthly billing without 5-hour rolling caps, Subquadratic offers two team-shared subscription plans covering both Savant and Snap, alongside cumulative credit-based API rate limit tiers:

| Tier / Plan | Qualification or Price | Savant Rate Limit (RPM / Input TPM / Output TPM) | Snap Rate Limit (RPM / Input TPM / Output TPM) |
|---|---|---|---|
| **Start** (PAYG) | $0 cumulative credits | 250 / 5M / 500K | 1.2K / 6M / 6M |
| **Build** (PAYG or **Explorer $50/mo**) | $100 cumulative credits (or $50/mo sub) | 500 / 10M / 1M | 2.4K / 12M / 12M |
| **Scale** (PAYG or **Adventurer $100/mo**) | $500 cumulative credits (or $100/mo sub) | 1K / 20M / 2M | 4.8K / 24M / 24M |
| **Enterprise** | Custom contract | Custom | Custom |

Watch the output TPM cap on Start (500K output tokens/minute) if you run parallel agents at `max` reasoning effort: because reasoning tokens bill and count against `completion_tokens`, a handful of concurrent verbose coding sessions will hit the output TPM ceiling before the 5M input TPM ceiling.

## Long context LLM vs RAG: SubQ SSA 4M window and open retrieval

Subquadratic builds Savant on **Subquadratic Sparse Attention (SSA)**—a proprietary, natively trainable content-dependent sparse attention mechanism that it reports uses **575× fewer prefill FLOPs per attention layer at 4M tokens** than dense O(n²) attention (2.0 PFLOP vs. 1,157 PFLOP)—yet independent tests by Iluvatar Labs on Savant 1.4 show that open-weight models with external retrieval still outperform native 4M reading on exact aggregation and consumer hardware.

<img src="/images/subq-savant-1-5-benchmarks/ssa-compute-comparison.png" alt="Line chart comparing prefill compute in PFLOP per attention layer from 128K to 4M input tokens for dense O(n squared) attention reaching 1,157 PFLOP versus SubQ SSA staying flat at 2.0 PFLOP, a 575x reduction at 4M tokens" width="2048" height="1346" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Figure 4. Vendor-reported prefill compute per attention layer (projections, selection, and attention) for dense O(n²) attention versus Subquadratic Sparse Attention (SSA) up to 4M tokens. Source: Subquadratic Savant launch post, December 2, 2026.*

Subquadratic has not published Savant's parameter count, weights, or a full technical paper on SSA, so the FLOP curve above is vendor-reported theoretical analysis rather than audited open code. On empirical 4M retrieval, Subquadratic reports **90.8% on RULER at 4M tokens** for Savant 1.5, down 1.8 points from the **92.6%** it published for Savant 1.4 on December 2.

On December 7, 2026, Iluvatar Labs tested the native-4M versus external-retrieval trade-off directly, comparing **SubQ Savant 1.4** (not 1.5—keep the version boundary clear) against open-weight [Qwen4-35B-A3B](/tutorials/qwen-4-35b-a3b-benchmarks/) running locally on two used RTX 3090 GPUs plus 64 GB RAM with Actuator's Apache-2.0 `LongContextClient` (which keeps the 4M corpus in CPU RAM and feeds only retrieved passages plus a Python sandbox to the GPU).

| Long-Context Evaluation (Iluvatar Labs, Dec 7, 2026) | SubQ Savant 1.4 (Closed API, Native 4M) | Qwen4-35B-A3B + Actuator (2× RTX 3090) | Key Mechanism Behind the Gap |
|---|---|---|---|
| **Official NVIDIA/RULER 4M** (n=65) | 92.31% live (92.6% pub) | **98.46%** (low effort) | Global word counting (`cwe`): Savant 20.0% vs. Python sandbox 100.0% |
| **Official NVIDIA/RULER 2M** (n=65) | 90.46% live | **100.0%** (low effort) | Retrieval dropped 7 of 13 native tasks on Savant 1.4 |
| **sammy143 3.85M novels** (n=72) | 55/72 native (60/72 w/ Actuator client) | **67/72** (w/ identical client) | Multi-hop chains: 15/30 native vs. 30/30 with client |
| **AA-LCR v1.1** (n=100) | **84/100** live (84.5% pub avg@3) | 83/100 (`native_repl`) | Statistical tie within 1 point |
| **LongBench-v2** (503 tasks, 8K–2M) | **68%** pub | 67.0% (337/503, auto) | Statistical tie within 1 point |

By keeping the corpus in CPU RAM and sending only 2,459 to 8.8K tokens to the GPU per query (277×–1,464× fewer tokens than Savant 1.4's 1.90M–3.81M native prefill), Actuator finished 4M queries in 2.6–8.6 seconds. Iluvatar Labs also noted tokenizer and context-cap similarities with DeepSeek's model family (4,194,304 is exactly 4× DeepSeek-V4.1-Flash's 1,048,576 window), though that remains an unverified external hypothesis.

The practical split between **long context LLM vs RAG** is clear from both datasets:

- **Native 4M context (SubQ Savant 1.5) wins** when you want zero retrieval engineering over messy, cross-referenced corpora or whole codebases (as seen in its #1 73.7% SWE-Atlas-QnA-AA result), especially when repeated queries hit the 96%–98% prompt cache so you pay ~$0.01/M cached list price instead of maintaining chunking, embeddings, and rerankers.
- **External retrieval + tool execution wins** when tasks need exact global aggregation (counting, deterministic filtering), self-hosted open weights for strict data residency, or sub-10-second cold-corpus answers without paying for 4M-token prefills.

## How to set up SubQ Savant 1.5 in Claude Code and API restrictions

To run SubQ Savant 1.5 (`subq-savant-1.5`) in Claude Code with its full 4M context window, you must route Anthropic Messages API traffic through a local translator (`claude-code-router` or LiteLLM), export `CLAUDE_CODE_MAX_CONTEXT_TOKENS=4000000`, omit `temperature` (or pass `1`), and keep reasoning enabled (`low`, `high`, or `max`).

### Direct OpenAI-compatible API call and HTTP 400 traps

SubQ's direct endpoint (`https://api.subq.ai/v1`) implements OpenAI's Chat Completions and Responses APIs. Two parameter locks catch teams migrating existing OpenAI client wrappers:

- **Temperature is fixed at `1`.** Omit `temperature` or set it explicitly to `1`; passing `0` or any other value to Chat Completions returns **HTTP 400**.
- **Reasoning is always enabled.** Default effort is `high`, with `low`, `high`, and `max` supported; passing `none` returns **HTTP 400**, and reasoning tokens bill as output (`completion_tokens`).
- **Model ID vs alias.** Pass `subq-savant-1.5` explicitly rather than `subq-savant-latest` if you want to pin the 1.5 checkpoint (`subq-savant-latest` points to the current default alias, listed as `subq-savant-1.4` in SubQ's model docs).
- **Multi-turn cache key.** Send the same `prompt_cache_key` (or `x-session-id` HTTP header) on every turn in an agent session to trigger the $0.01/M cached input rate.

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.subq.ai/v1",
    api_key=os.environ["SUBQ_API_KEY"],
)

response = client.responses.create(
    model="subq-savant-1.5",
    input=entire_repo_text + "\n\nTrace every auth middleware path and list missing token expiry checks.",
    reasoning={"effort": "high"},
    extra_headers={"x-session-id": "repo-audit-session-01"},
)
print(response.output_text)
```

### Claude Code 4M setup with LiteLLM (preventing 1M compaction)

Because Claude Code speaks Anthropic's Messages API, Subquadratic documents two local translators (tested on Claude Code v2.1.346): `claude-code-router` (v3.1.6, Node.js 22+) and `litellm[proxy]` (v1.113.2). The critical variable is **`CLAUDE_CODE_MAX_CONTEXT_TOKENS=4000000`**—without it, Claude Code assumes a 1M cap and triggers [early auto-compaction](/tutorials/claude-code-auto-compact-window/) before you reach Savant's 4M window.

```bash
# 1. Install LiteLLM proxy
uv tool install 'litellm[proxy]'

# 2. Save ~/.config/subq/litellm.yaml
cat <<'EOF' > ~/.config/subq/litellm.yaml
model_list:
  - model_name: "*"
    litellm_params:
      model: openai/subq-savant-1.5
      api_base: https://api.subq.ai/v1
      api_key: os.environ/SUBQ_API_KEY
general_settings:
  master_key: sk-subq-local
EOF

# 3. Start proxy (terminal 1)
litellm --config ~/.config/subq/litellm.yaml --host 127.0.0.1 --port 4000

# 4. Launch Claude Code with full 4M context (terminal 2)
export ANTHROPIC_BASE_URL=http://127.0.0.1:4000
export ANTHROPIC_AUTH_TOKEN=sk-subq-local
export ANTHROPIC_MODEL=subq-savant-1.5
export CLAUDE_CODE_MAX_CONTEXT_TOKENS=4000000
claude
```

If you prefer not to run a local proxy, Vercel AI Gateway (`npx vercel@latest ai-gateway setup`, selecting `subquadratic/subq-savant-1.5`) and OpenRouter (`subquadratic/subq-savant-1.5`) also expose Savant 1.5—though routing through third-party gateways changes data-retention and security flags substantially.

## SubQ Savant 1.5 data retention and Zero Data Retention limits

By default, SubQ retains Chat Completions and Decisions inputs and outputs for up to **60 days** (`store` defaults to `true`), and Zero Data Retention (ZDR) is available only on SubQ's direct API after an org owner enables it in Console Settings—while Vercel AI Gateway lists Subquadratic as **ZDR: No** and OpenRouter flags it as **Provisional**.

Teams evaluating Savant 1.5 on proprietary repositories need to check three route-specific compliance details before sending code:

| Route / Setting | Prompt & Output Retention | Practical API & Compliance Caveats |
|---|---|---|
| **Direct API (default)** | Up to **60 days** for Chat Completions & Decisions; saved Responses threads and Files API uploads persist until manually deleted | Send `"store": false` per request to skip storage on Decisions or Responses (disables `previous_response_id` continuation) |
| **Direct API (Console ZDR enabled)** | **0 days** on prompts/outputs (org owner enables in Settings with payment method on file; must contact support to disable) | Conversations API returns **403 `zero_data_retention`**; Responses turns are not saved; inline PDF/Word `file_data` returns **400 `document_source_unsupported`** (Files API uploads persist until deleted) |
| **OpenRouter** (`subquadratic/subq-savant-1.5`) | Single provider (Subquadratic) | Flagged **Provisional**: *"OpenRouter has not finished reviewing this provider's security practices. Requests reach it only when provisional providers are allowed in your privacy settings."* |
| **Vercel AI Gateway** (`subquadratic/subq-savant-1.5`) | Governed by Subquadratic Terms & Privacy | Provider table lists **Audited ZDR: No**, **Self-reported ZDR: No**, **No Training on Prompt Data: No**, Batch: No |

That gap is easy to overlook if you test Savant 1.5 through a gateway and promote the same config to production. Compare those rules against [Anthropic's Enterprise Frontier Safeguards ZDR architecture](/tutorials/enterprise-frontier-safeguards/): if your compliance boundary requires Zero Data Retention, connect directly to `api.subq.ai/v1`, enable ZDR at the organization level before sending private source trees, avoid the Conversations API and inline `file_data` PDFs, and pass full conversation history explicitly on each Responses request.

For most engineering teams, the clearest production split is straightforward: route **whole-codebase architecture Q&A, multi-file dependency tracing, log/filing triage, and long-horizon SaaS automation** to SubQ Savant 1.5 over the direct API with `prompt_cache_key` enabled; keep **hard repository patching, short-context data analytics, and parametric knowledge queries** on frontier coding models or faster open-weight peers such as Mistral 5 Flash and DeepSeek V4.1 Flash. Browse all [AgentsPulse model benchmarks and architecture reviews](/) to compare sibling coding checkpoints side by side.

## References

1. Subquadratic, *SubQ Savant 1.5: Improved Coding and Long-Horizon Agentic Tasks* (December 21, 2026) — [https://subq.ai/subq-savant-1-5](https://subq.ai/subq-savant-1-5)
2. Artificial Analysis, *SubQ Savant 1.5 scores 51 on the Coding Agent Index* & Live Model Page (December 21–24, 2026) — [https://artificialanalysis.ai/articles/subq-savant-1-5](https://artificialanalysis.ai/articles/subq-savant-1-5) and [https://artificialanalysis.ai/models/subq-savant-1-5](https://artificialanalysis.ai/models/subq-savant-1-5)
3. Plotly, *SubQ Savant 1.5 Benchmark Results for Data Analysis (DataAnalyticsBench)* (December 22, 2026) — [https://plotly.com/blog/subq-savant-1-5-plotly-data-analytics-bench/](https://plotly.com/blog/subq-savant-1-5-plotly-data-analytics-bench/)
4. Subquadratic API Documentation, *Models, Data Retention, and Claude Code Integration* — [https://docs.subq.ai/using-the-api/models/](https://docs.subq.ai/using-the-api/models/), [https://docs.subq.ai/using-the-api/data-retention/](https://docs.subq.ai/using-the-api/data-retention/), and [https://docs.subq.ai/cookbook/coding-agents/claude-code/](https://docs.subq.ai/cookbook/coding-agents/claude-code/)
5. Iluvatar Labs, *Simple open retrieval beats SubQ Savant's 4M long context model* (December 7, 2026, Savant 1.4 baseline) — [https://iluvatarlabs.com/blog/2026/12/simple-open-retrieval-beats-subq-savant/](https://iluvatarlabs.com/blog/2026/12/simple-open-retrieval-beats-subq-savant/)
