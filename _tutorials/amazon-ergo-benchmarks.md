---
layout: article-sky
article_variant: research-review
lang: en
title: "Amazon Ergo Benchmarks vs Claude Opus 5.5: Cost per Task and Limits"
seo_title: "Amazon Ergo Benchmarks vs Opus 5.5: Cost per Task & Speed"
description: "Amazon Ergo benchmarks vs Claude Opus 5.5: 12 official scores, Artificial Analysis 5 effort tiers, $1/$3 pricing vs $1.67 per task, and self-hosting limits."
keywords: "amazon ergo benchmarks, ergo vs opus, amazon ergo vs opus 5.5, amazon ergo pricing, amazon ergo open weight"
tags: [amazon-ergo, claude-opus-5-5, open-weight-models, benchmarks, coding-agents]
categories: [frontier-research]
permalink: /tutorials/amazon-ergo-benchmarks/
thumbnail: "/images/amazon-ergo-benchmarks/cover.png"
og_image: "/images/amazon-ergo-benchmarks/cover.png"
date: 2026-12-02
last_modified_at: 2026-12-02
author_name: "AgentsPulse Editorial Team"
cover_alt: "Amazon Frontier Model Research bar chart comparing Amazon Ergo against seven open-weights models across five coding benchmarks: AI SWE (65.4), Ultra Long Horizon (20.5), Code Quality (32.1), FrontierSWE v2 (31.5), and DeepSWE (74.2)"
cover_width: 1436
cover_height: 772
zoomable_images: true
review_eyebrow: "Benchmark review"
research_scope: "Amazon FMR launch post, Hugging Face model card and license, AWS Bedrock Ergo-1.0 and Claude Opus 5.5 model cards, AWS coding-tools guide, Artificial Analysis release comparison, and Second Talent's seven-prompt test, all read December 2, 2026"
scope_note: "We did not run the models ourselves. Amazon's 12-row table mixes Amazon's own evaluations with independently run public leaderboards (marked †). Artificial Analysis's five-tier comparison is an independent nine-benchmark evaluation; Second Talent's side-by-side is a seven-prompt hands-on test."
dek: "Amazon Ergo lists at $1/$3 per million tokens and beats Claude Opus 5.5 on DeepSWE (74.2% vs 71.3%), yet independent per-task tests tell a tighter story. Because Ergo's reasoning is always on and fixed, it costs $1.67 and 8.5 minutes per task on Artificial Analysis—only 32% cheaper and slightly slower than Opus 5.5 at its default medium effort ($2.45, 7.0 minutes), while trailing by 20 to 40 points on long-horizon coding benchmarks."
key_takeaways:
  - "In Amazon's 12-row launch table, Ergo beats Claude Opus 5.5 on two tests—DeepSWE (74.2% vs 71.3%) and AutomationBench-AA (70.0 vs 69.5)—while Opus 5.5 leads on the other 10, including FrontierSWE v2 (62.3 vs 31.5) and Ultra Long Horizon (60.1 vs 20.5)."
  - "On Artificial Analysis's Intelligence Index v5.0.2, Ergo scores 38 at $1.67 and 8.5 minutes per task. That is roughly 6x cheaper than Opus 5.5 at max ($10.04, score 59), but only 32% cheaper—and slower—than Opus 5.5 at default medium ($2.45, 7.0 minutes, score 48)."
  - "Ergo always reasons and rejects reasoning effort none with a 400 error, shrinking its 4x input and 6.7x output token-price discount at the task level."
  - "Ergo 1.0 is text-only (no screenshots or UI diagrams), weighs 626 GB in MXFP4 to 2.22 TB in BF16 for multi-GPU vLLM/SGLang clusters, and restricts Model-as-a-Service resellers above $20M annual revenue."
  - "OpenCode and Codex CLI call Ergo directly on Amazon Bedrock's OpenAI-compatible endpoint; Claude Code requires a local LiteLLM proxy because it speaks Anthropic's Messages API."
article_toc:
  - id: "ergo-vs-opus-benchmarks"
    label: "Ergo vs Opus 5.5 Benchmarks"
  - id: "amazon-ergo-independent-benchmarks"
    label: "Independent Scores by Effort"
  - id: "amazon-ergo-pricing-cost-per-task"
    label: "Pricing vs Cost per Task"
  - id: "amazon-ergo-speed-and-reasoning"
    label: "Speed and Always-On Reasoning"
  - id: "amazon-ergo-open-weight-hosting"
    label: "Open Weights, License & Setup"
  - id: "ergo-vs-opus-routing"
    label: "When to Pick Ergo vs Opus 5.5"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/claude-opus-5-5-pricing/"
    title: "Claude Opus 5.5 Pricing"
    description: "What each Opus 5.5 effort level costs per task on Artificial Analysis."
  - url: "/tutorials/kimi-k3-1-pro/"
    title: "Kimi K3.1 Pro"
    description: "The 2.8T open-weight coding leader that edges Ergo on DeepSWE and Terminal-Bench."
  - url: "/tutorials/coding-agents-finops-cost-per-successful-task/"
    title: "Coding Agent FinOps"
    description: "Why retries, verification, and task routing decide the real agent bill."
---

Amazon Ergo benchmarks put Amazon's first open-weights frontier model ahead of Claude Opus 5.5 on DeepSWE (74.2% vs 71.3%) and level on AutomationBench-AA (70.0 vs 69.5), while listing at $1 per million input tokens and $3 per million output tokens on Amazon Bedrock—4x cheaper on input and 6.7x cheaper on output than Opus 5.5's $4/$20 list price. Amazon Frontier Model Research (FMR) launched Ergo (`Amazon-FMR/Ergo`, 1.1 trillion total parameters, 55 billion active per token) at AWS re:Invent on December 1, 2026, pitching it on stage as 3.5x faster than Claude Opus 5.5 at a tenth of the cost.

Independent testing narrows that gap quickly. On [Artificial Analysis's Intelligence Index v5.0.2](https://artificialanalysis.ai/models/comparisons/amazon-ergo-vs-claude-opus-5-5), Ergo scores 38 at $1.67 and 8.5 minutes per task. That beats Claude Opus 5.5 at `max` effort ($10.04, 25.1 minutes, score 59) by 6x on cost, yet against Opus 5.5 at its default `medium` effort ($2.45, 7.0 minutes, score 48), Ergo saves only 32% per task, finishes 1.5 minutes slower, and trails by 10 index points. Because Ergo's reasoning is always on and cannot be dialed down, simple tasks burn output tokens faster than the per-token price suggests.

## Ergo vs Opus 5.5: official and independent coding benchmarks {#ergo-vs-opus-benchmarks}

In Amazon's 12-row launch table, Claude Opus 5.5 wins 10 benchmarks and Amazon Ergo wins 2: DeepSWE (74.2% vs 71.3%) and AutomationBench-AA (70.0 vs 69.5). The gap is widest on multi-hour and multi-file engineering tasks, where Opus 5.5 leads by 20 to 40 points.

Amazon's published comparison covers internal held-out software engineering suites (FMR-Bench) alongside public coding, science, and professional-work leaderboards. The chart below plots the seven shared 0–100 benchmarks from Amazon's table, ordered by Ergo's margin against Opus 5.5.

<img src="/images/amazon-ergo-benchmarks/ergo-vs-opus-benchmarks-dumbbell.png" alt="Dumbbell chart comparing Amazon Ergo and Claude Opus 5.5 on seven 0-100 benchmarks from Amazon's launch table: Ergo leads on DeepSWE (74.2 vs 71.3) and AutomationBench-AA (70.0 vs 69.5), while Opus 5.5 leads on Terminal-Bench 4.0 (65.2 vs 46.2), FMR-Bench AI SWE (85.3 vs 65.4), FrontierSWE v2 (62.3 vs 31.5), Ultra Long Horizon (60.1 vs 20.5), and Terminal-Bench Science 0.1 (61.2 vs 21.3)" width="1000" height="580" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Ergo vs. Claude Opus 5.5 across seven 0–100 benchmarks from Amazon's December 1, 2026 launch table. Based on [Amazon FMR](https://www.aboutamazon.com/amazon-ergo); † denotes independently run public leaderboards.*

The full 12-row table also includes [Kimi K3.1 Pro](/tutorials/kimi-k3-1-pro/)—currently the strongest open-weights rival—and OpenAI's GPT-6 Astra to show where Ergo sits between open models and closed frontier releases.

| Benchmark (Metric) | Amazon Ergo | Claude Opus 5.5 | Kimi K3.1 Pro | GPT-6 Astra |
|---|---|---|---|---|
| **DeepSWE** (pass@1) | **74.2** | 71.3 | 77.9 | 71.2 |
| **AutomationBench-AA** (AA score) | **70.0†** | 69.5† | 73.3† | 68.5† |
| **FMR-Bench AI SWE** (internal, pass@1) | 65.4 | **85.3** | 58.6 | 80.8 |
| **FMR-Bench Ultra Long Horizon** (internal, pass@1) | 20.5 | **60.1** | 13.1 | 44.9 |
| **FMR-Bench Code Quality** (internal, rubric) | 32.1 | **49.6** | 28.1 | 45.2 |
| **FrontierSWE v2** (score) | 31.5 | **62.3†** | 29.3 | 65.5† |
| **Terminal-Bench 4.0** (pass@1) | 46.2 | **65.2†** | 63.3 | 58.3 |
| **ProgramBench** (almost resolved) | 23.5 | **68.8** | 24.1 | 54.8 |
| **Terminal-Bench Science 0.1** (pass@1) | 21.3 | **61.2** | 35.7 | 67.9 |
| **FrontierML** (score) | 24.5 | **57.5** | 29.6† | 42.9 |
| **GDPval-AA 1.0** (weighted) | 86.2 | **90.8** | 89.0 | 87.5 |
| **Briefcase-AA 1.1** (Elo) | 1615† | **1797†** | 1672† | 1570† |

*Source: [Introducing Amazon Ergo](https://www.aboutamazon.com/amazon-ergo), December 1, 2026. † marks results pulled from independently run public leaderboards; unmarked cells are Amazon's own evaluations.*

Two patterns stand out. First, Ergo is genuinely competitive among open-weights releases: it tops Amazon's three internal FMR-Bench coding tests and FrontierSWE v2 against Kimi K3.1 Pro, [GLM 5.3](/tutorials/glm-5-3-nvfp4/), and Mistral Large 4, while trailing Kimi K3.1 Pro on DeepSWE (74.2 vs 77.9) and Terminal-Bench 4.0 (46.2 vs 63.3). Amazon's Hugging Face model card summarizes the open-weights cohort in the chart below.

<img src="/images/amazon-ergo-benchmarks/cover.png" alt="Amazon Frontier Model Research five-panel bar chart comparing Ergo against Kimi K3.1 Pro, Inkling 2 Small, GLM 5.3, Mistral Large 4, Muse Spark Open, Beam, and Nemotron 3 Ultra on AI SWE, Ultra Long Horizon, Code Quality, FrontierSWE v2, and DeepSWE" width="1436" height="772" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Amazon's open-weights coding comparison from the Hugging Face model card. Source: [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo).*

Second, against current-generation closed models—Opus 5.5, [Claude Fable 5.2](/tutorials/claude-fable-5-2/), and [GPT-6.2 Astra](/tutorials/gpt-6-2-benchmarks/)—Ergo's strongest result is bounded GitHub issue resolution (DeepSWE) and structured automation (AutomationBench-AA). When tasks require deep terminal debugging, scientific reasoning, or multi-hour planning without human checkpoints, Opus 5.5 doubles or triples Ergo's pass rate. Amazon's own Hugging Face model card states this plainly: Ergo's first-attempt accuracy trails the strongest closed models, so long-running agents need test harnesses to verify changes.

<p><strong>Testing multiple models on the same repo.</strong> Because no single model wins every coding benchmark—Ergo leads U.S. open-weight coding suites while Claude Opus 5.5 dominates long-horizon terminal debugging—teams comparing both often route Anthropic models like Claude Opus 5.5 and Sonnet 5.5 alongside other frontier APIs through a unified gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=amazon-ergo-benchmarks"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> while evaluating Bedrock or self-hosted endpoints separately.</p>

## Amazon Ergo independent benchmarks by Opus 5.5 effort level {#amazon-ergo-independent-benchmarks}

On Artificial Analysis's independent Intelligence Index v5.0.2, Amazon Ergo scores 38 overall—3 points above Claude Opus 5.5 at `low` effort (35), 10 points below Opus 5.5 at default `medium` (48), and 21 points below Opus 5.5 at `max` (59). Comparing Ergo against every Opus 5.5 effort tier clarifies where Ergo is actually competitive.

Because [Claude Opus 5.5 exposes five effort levels](/tutorials/claude-opus-5-5-pricing/) (`low`, `medium`, `high`, `xhigh`, `max`) while Ergo has fixed reasoning effort, a single headline comparison against Opus 5.5 hides most of the tradeoff. Artificial Analysis evaluated all six configurations across the same nine benchmarks (read December 2, 2026):

| Artificial Analysis metric | Ergo | Opus 5.5 (`low`) | Opus 5.5 (`medium`, default) | Opus 5.5 (`high`) | Opus 5.5 (`xhigh`) | Opus 5.5 (`max`) |
|---|---|---|---|---|---|---|
| **Intelligence Index v5.0.2** | 38 | 35 | 48 | 52 | 58 | 59 |
| **Engineering domain** | 43 | 43 | 54 | 58 | 63 | 65 |
| **AutomationBench-AA** | 69.0% | 52.9% | 61.2% | 63.2% | 65.0% | 69.5% |
| **Terminal-Bench 4.1** | 49.0% | 31.3% | 53.0% | 56.1% | 59.6% | 59.1% |
| **FrontierCode-AA 2.0** | 28.8% | 15.8% | 33.1% | 35.9% | 44.2% | 46.9% |
| **AA-Briefcase v1.1 (Elo)** | 1633 | 1278 | 1615 | 1681 | 1758 | 1796 |
| **CritPt v2 (Hard)** | 38.0% | 36.0% | 54.0% | 59.5% | 67.5% | 68.0% |
| **Terminal-Bench Science 0.1** | 19.5% | 24.3% | 43.3% | 49.0% | 61.9% | 59.0% |
| **HLE-Diamond** | 20.5% | 41.7% | 51.4% | 55.6% | 64.0% | 67.9% |
| **AA-Omniscience v1.1** | 19 | 39 | 40 | 42 | 43 | 48 |
| **Cost per task (USD)** | **$1.67** | **$0.98** | **$2.45** | **$3.46** | **$6.05** | **$10.04** |
| **Time per task (min)** | **8.5** | **3.0** | **7.0** | **9.6** | **16.1** | **25.1** |

*Source: [Artificial Analysis Ergo vs. Claude Opus 5.5 comparison](https://artificialanalysis.ai/models/comparisons/amazon-ergo-vs-claude-opus-5-5), Intelligence Index v5.0.2, read December 2, 2026.*

The per-suite breakdown explains Ergo's overall 38 score. Ergo was deliberately post-trained for coding and enterprise automation, and it shows: on AutomationBench-AA (69.0%), Ergo beats Opus 5.5 `low`, `medium`, `high`, and `xhigh`, landing within half a point of Opus 5.5 `max` (69.5%). On Terminal-Bench 4.1 (49.0%) and FrontierCode-AA 2.0 (28.8%), Ergo comfortably outperforms Opus 5.5 `low` (31.3% and 15.8%) and sits 4 to 5 points behind Opus 5.5 `medium` (53.0% and 33.1%).

Outside coding and workflow automation, Ergo drops sharply. On HLE-Diamond (20.5% vs 41.7% for Opus `low` and 67.9% for Opus `max`), AA-Omniscience v1.1 (19 vs 39–48), and Terminal-Bench Science 0.1 (19.5% vs 24.3%–61.9%), even Opus 5.5 at its lowest effort setting outperforms Ergo. Amazon's Hugging Face model card acknowledges this narrow focus directly, warning teams to expect lower relative scores on general knowledge and scientific reasoning.

### Hands-on prompt tests vs benchmark split

In a seven-prompt engineering and fact-checking test run by [Second Talent on December 2, 2026](https://www.secondtalent.com/resources/amazon-ergo-vs-claude/), Claude Opus 5.5 passed 7 of 7 prompts while Amazon Ergo passed 6 of 7 (scoring partial on a recent World Cup fact-check because it did not invoke web search). On a password-strength checker task, both models produced working code, yet Ergo's implementation rated `Password123!` as Strong while Opus 5.5's rated it Weak (25/100). Seven prompts is a small sample, but it aligns with Amazon's own rubric gap on FMR-Bench Code Quality (32.1 vs 49.6).

## Amazon Ergo pricing vs Claude Opus 5.5 cost per task {#amazon-ergo-pricing-cost-per-task}

Amazon Ergo pricing on Amazon Bedrock is $1.00 per million input tokens, $3.00 per million output tokens, and $0.03 per million cache reads for Global cross-Region inference—4x cheaper on input and 6.7x cheaper on output than Claude Opus 5.5 ($4/$20, $0.20 cache read). On actual tasks, however, the bill difference depends on which Opus 5.5 effort level you compare against.

| Pricing tier (per 1M tokens) | Amazon Ergo (Global CRIS) | Amazon Ergo (US CRIS) | Claude Opus 5.5 (Standard) |
|---|---|---|---|
| **Input tokens** | $1.00 | $1.10 | $4.00 |
| **Output tokens (incl. reasoning)** | $3.00 | $3.30 | $20.00 |
| **Cache read** | $0.03 | $0.033 | $0.20 |
| **Cache write** | $1.25 (30m TTL) | $1.375 (30m TTL) | $5.00 (5m) / $8.00 (1h) |
| **Batch / Flex discount** | Same as standard | Same as standard | Batch 50% off ($2 / $10); US-only +10% |

*Source: [AWS Bedrock Amazon Ergo-1.0 model card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html) and Anthropic pricing docs, read December 2, 2026.*

At Amazon's re:Invent keynote, AWS senior vice president Peter DeSantis reported that Ergo completed Amazon's internal AI SWE tasks 3.5x faster than Claude Opus 5.5 at a tenth of the cost. That ratio holds when comparing Ergo ($1.41 per task on Amazon's AI SWE set) against high-effort Opus 5.5 runs ($10.04 on Artificial Analysis's `max` tier; $14.12 reported in keynote commentary for Opus 5.5 on AI SWE).

When you compare Ergo against Opus 5.5's full effort curve on Artificial Analysis, the economics look very different:

<img src="/images/amazon-ergo-benchmarks/ergo-vs-opus-cost-intelligence.png" alt="Scatter plot of Artificial Analysis Intelligence Index v5.0.2 score versus weighted cost per task in USD: Claude Opus 5.5 rises from low (35, $0.98, 3.0m) through medium default (48, $2.45, 7.0m), high (52, $3.46, 9.6m), xhigh (58, $6.05, 16.1m), to max (59, $10.04, 25.1m); Amazon Ergo sits below the curve at score 38, $1.67, and 8.5 minutes" width="1000" height="560" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Intelligence Index score against weighted average cost per task across all five Claude Opus 5.5 effort tiers and Amazon Ergo. Based on [Artificial Analysis](https://artificialanalysis.ai/models/comparisons/amazon-ergo-vs-claude-opus-5-5), read December 2, 2026.*

- **Versus Opus 5.5 `max` ($10.04) or `xhigh` ($6.05):** Ergo ($1.67) cuts per-task spend by 72% to 83%, though you give up 20 to 21 overall index points.
- **Versus Opus 5.5 `medium` ($2.45, the API and Claude Code default):** Ergo saves 32% per task ($1.67 vs $2.45), takes 1.5 minutes longer (8.5 min vs 7.0 min), and trails by 10 overall points (11 points in Engineering).
- **Versus Opus 5.5 `low` ($0.98):** Opus 5.5 `low` costs 41% less per task and runs nearly 3x faster (3.0 min vs 8.5 min), though Ergo leads it decisively on coding-agent suites (49.0% vs 31.3% on Terminal-Bench 4.1; 69.0% vs 52.9% on AutomationBench-AA).

In our analysis of [coding-agent FinOps and cost per successful task](/tutorials/coding-agents-finops-cost-per-successful-task/), retries and reasoning verbosity consistently outweigh headline token rates. Teams comparing non-Anthropic alternatives like [Gemini 4 Neon](/tutorials/gemini-4-neon-benchmarks/) see the same dynamic: effort controls move the real invoice as much as list rates.

## Amazon Ergo speed, Trainium3 throughput, and always-on reasoning {#amazon-ergo-speed-and-reasoning}

Amazon Ergo streams at over 400 output tokens per second on Amazon Bedrock (AWS Trainium3) and up to 2,200 tokens per second in limited-preview Turbo mode (Trainium3SR), compared with 104–115 tokens per second for Claude Opus 5.5 on Artificial Analysis. Even so, Ergo finishes an average Artificial Analysis task in 8.5 minutes versus 7.0 minutes for Opus 5.5 at `medium` effort.

The gap between raw streaming speed and wall-clock task time comes down to token volume and reasoning controls:

- **Fixed reasoning effort:** Amazon's [Bedrock coding-tools documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-coding-tools.html) notes that Ergo-1.0 always reasons, returns a `400` error if you pass `reasoning.effort: none`, and recommends setting an output limit of at least 8,192 tokens so reasoning does not truncate the final answer. In Second Talent's test, Ergo spent 12,668 tokens on a single coding prompt while streaming at 402.7 tokens per second.
- **Measured vs. headline throughput:** Artificial Analysis recorded 277 output tokens per second for Ergo (about 2.4x to 2.7x faster than Opus 5.5's 104–115 tok/s) and a time-to-first-answer of 17.81 seconds (versus 14.23 s for Opus 5.5 `medium` and 338.16 s for `max`). Mean single-request end-to-end time was nearly identical between Ergo (78.94 s) and Opus 5.5 `medium` (79.50 s).
- **Turbo mode pricing:** Trainium3SR pairs Trainium3 with an SRAM-based chip dedicated to token generation to reach 2,200 tok/s, currently in limited preview with pricing still unannounced; standard $1/$3 Bedrock rates apply only to Trainium3.

## Amazon Ergo open-weight hosting, license, and coding tool setup {#amazon-ergo-open-weight-hosting}

Amazon Ergo's open weights are free to download from Hugging Face under the Amazon Ergo Open-Weights License, starting at 626 GB in MXFP4 and scaling to 2.22 TB in BF16—a multi-GPU cluster deployment for vLLM or SGLang rather than a single-workstation download. On Amazon Bedrock, Ergo runs under Zero Data Retention (ZDR) and AWS Nitro zero operator access, with no in-Region endpoint yet.

### Weight sizes and hardware reality

Ergo is a sparse Mixture-of-Experts (MoE) transformer with 1.1 trillion total parameters and 55 billion active per token (256 routed experts with 8 active per token, plus 1 shared expert per layer), a 1M-token context window, and 128K maximum output tokens. Three precisions are published on Hugging Face:

| Precision | Hugging Face repository | Download size | Serving stack |
|---|---|---|---|
| **MXFP4** | `Amazon-FMR/Ergo` | 626 GB | vLLM, SGLang (day-one) |
| **MXFP8** | `Amazon-FMR/Ergo-mxfp8` | 1.17 TB | vLLM, SGLang |
| **BF16** | `Amazon-FMR/Ergo-bf16` | 2.22 TB | Multi-node GPU cluster |

*Source: [Amazon-FMR/Ergo model card](https://huggingface.co/Amazon-FMR/Ergo), read December 2, 2026.*

Even the smallest MXFP4 checkpoint (626 GB) exceeds any single GPU or consumer workstation and requires an 8-GPU datacenter node (similar in operational tier to [self-hosting GLM-5.3 NVFP4 across multi-GPU setups](/tutorials/glm-5-3-nvfp4/)). Note also that Ergo 1.0 is strictly text-only: it cannot inspect UI screenshots, browser captures, or architecture diagrams, whereas Claude Opus 5.5 accepts both text and images and supports Computer Use.

### Amazon Ergo Open-Weights License ($20M MaaS clause)

The [Amazon Ergo Open-Weights License](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md) permits free commercial use, modification, fine-tuning, and embedding inside your own products, subject to an Acceptable Use Policy and two explicit restrictions:

1. **Model-as-a-Service (MaaS) threshold (Section 3):** If you or your affiliates operate a MaaS business—offering third parties API or hosted inference/fine-tuning access where they control inputs and receive outputs—and combined gross revenue exceeds US$20 million in any consecutive 12-month period, you need a separate written agreement with Amazon. Internal enterprise use and product features powered by Ergo are explicitly exempt.
2. **No training-data reconstruction (Section 4):** Licensees may not use Ergo to reverse-engineer or reconstruct Amazon's training data.

### Connecting Ergo to Claude Code, Codex CLI, and OpenCode

On Amazon Bedrock, you cannot invoke the bare model ID `amazon.ergo-1.0` in-Region; every call must target a cross-Region inference profile (`global.amazon.ergo-1.0` or `us.amazon.ergo-1.0` at +10% cost). AWS documents three coding-agent setups:

- **OpenCode and Codex CLI:** Connect directly to `https://bedrock-runtime.<region>.amazonaws.com/openai/v1` using an `AWS_BEARER_TOKEN_BEDROCK` key (Chat Completions for OpenCode, Responses API for Codex). Codex requires `web_search = "disabled"` and an explicit `AWS_REGION` environment variable.
- **Claude Code:** Because Claude Code speaks the Anthropic Messages API, AWS requires a local LiteLLM proxy (`uv tool run --from 'litellm[proxy]' litellm`) translating Messages requests into Bedrock Responses API calls, with `drop_params: true` and `CLAUDE_CODE_USE_BEDROCK` unset. For teams already invested in [Claude Code workflows](/tutorials/claude-code-verification/), that extra local proxy is a real operational step compared with native Opus 5.5 access.

## When to use Amazon Ergo vs Claude Opus 5.5 {#ergo-vs-opus-routing}

Use Claude Opus 5.5 (`medium` or `high`) when tasks span multiple hours, require reading screenshots or UI mockups, or depend on first-attempt accuracy without a complete test suite; use Amazon Ergo when you run high-volume bounded coding tickets backed by automated tests, need rapid 400+ tok/s streaming on Bedrock, or must keep model weights inside your own VPC.

| Workload constraint | Better default | Why |
|---|---|---|
| **Bounded GitHub issues with CI tests** | Amazon Ergo | Matches or edges Opus 5.5 on DeepSWE (74.2% vs 71.3%) and AutomationBench-AA (69–70%) at $1/$3 token rates |
| **Multi-hour architecture, hard debugging, or FrontierSWE-class work** | Claude Opus 5.5 (`medium` / `high` / `xhigh`) | Leads by 20–40 points on FrontierSWE v2 (62.3 vs 31.5), Ultra Long Horizon (60.1 vs 20.5), and ProgramBench (68.8 vs 23.5) |
| **Frontend/UI debugging or Computer Use** | Claude Opus 5.5 | Ergo 1.0 is text-only and cannot read screenshots or diagrams |
| **Strict data residency / self-hosted fine-tuning** | Amazon Ergo | Open weights (626 GB MXFP4) run on private vLLM/SGLang clusters; Bedrock also enforces Zero Data Retention |
| **Scientific or general-knowledge agents** | Claude Opus 5.5 (even `low`) | Beats Ergo on Terminal-Bench Science 0.1 (24.3%–61.9% vs 19.5%) and HLE-Diamond (41.7%–67.9% vs 20.5%) |
| **Lowest cost on short, simple edits** | Claude Opus 5.5 (`low`) or tiered routing | Opus 5.5 `low` averaged $0.98 and 3.0 min per task on Artificial Analysis vs Ergo's $1.67 and 8.5 min because Ergo cannot lower reasoning effort |

A two-tier router fits both models' strengths: send deterministic, test-verified repo tasks and high-volume automation pipelines to Amazon Ergo (or [Kimi K3.1 Pro](/tutorials/kimi-k3-1-pro/) for stronger open-weights terminal scores), and escalate failed test loops, visual UI tickets, and deep architectural refactors to Claude Opus 5.5 at `medium` or `high`. Before committing to either model, run your own repo prompts with retries tracked alongside our [Frontier Research archive](/) and [Claude Opus 5.5 pricing breakdown](/tutorials/claude-opus-5-5-pricing/).

## References {#references}

1. Amazon Frontier Model Research (FMR), *Introducing Amazon Ergo: A fast, cost-effective open-weights model*, December 1, 2026 — [aboutamazon.com/amazon-ergo](https://www.aboutamazon.com/amazon-ergo)
2. Amazon Frontier Model Research (FMR), *Amazon-FMR/Ergo Model Card & Open-Weights License*, December 1, 2026 — [huggingface.co/Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)
3. AWS Documentation, *Amazon Ergo-1.0 Model Card & Use Amazon Ergo-1.0 with Coding Tools*, read December 2, 2026 — [docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
4. Artificial Analysis, *Amazon Ergo vs Claude Opus 5.5: Release Comparison (Intelligence Index v5.0.2)*, read December 2, 2026 — [artificialanalysis.ai/models/comparisons/amazon-ergo-vs-claude-opus-5-5](https://artificialanalysis.ai/models/comparisons/amazon-ergo-vs-claude-opus-5-5)
5. Matt Li (Second Talent), *Amazon Ergo vs Claude Opus 5.5, Tested*, December 1–2, 2026 — [secondtalent.com/resources/amazon-ergo-vs-claude/](https://www.secondtalent.com/resources/amazon-ergo-vs-claude/)
