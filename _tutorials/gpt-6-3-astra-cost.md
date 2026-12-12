---
layout: article-sky
article_variant: research-review
lang: en
title: "GPT-6.3 Astra Cost: Real Cost per Task by Effort, Caching and Rivals"
seo_title: "GPT-6.3 Astra Cost: API Pricing & Real Cost per Task"
description: "GPT-6.3 Astra cost starts at $8/$40 per million tokens, but effort sets the bill: $0.39 to $18.53 per task, caching share, 272K cliff, and rival costs."
keywords: "gpt 6.3 astra cost, gpt 6.3 astra pricing, 6.3 astra cost vs 6.2, gpt 6.3 astra vs fable 5.2, gpt 6.3 astra persistent"
tags: [openai, gpt-6-3-astra, pricing, benchmarks, ai-agents]
categories: [frontier-research]
permalink: /tutorials/gpt-6-3-astra-cost/
thumbnail: "/images/gpt-6-3-astra-cost/cover.jpg"
og_image: "/images/gpt-6-3-astra-cost/cover.jpg"
date: 2026-12-12
last_modified_at: 2026-12-12
author_name: "AgentsPulse Editorial Team"
cover_alt: "Official OpenAI launch artwork for GPT-6.3 Astra showing a glowing arc of blue and gold starlight against a deep navy background with GPT-6.3 above and Astra below"
cover_width: 1200
cover_height: 675
zoomable_images: true
review_eyebrow: "Cost review"
research_scope: "OpenAI's GPT-6.3 Astra launch post, API pricing docs, gpt-6.3-astra model documentation, migration guide and Fast mode rate sheet · Artificial Analysis's GPT-6.3 Astra evaluation and model comparisons against GPT-6.2 Astra, GPT-6.2 Sol, Claude Fable 5.2, Claude Opus 5.5 and Gemini 4 Neon · Vals AI's GPT-6.3 Astra evaluation · OpenRouter live provider pricing · GitHub Copilot and AWS Bedrock release notes, all read December 12, 2026"
scope_note: "Per-token rates are official list prices from OpenAI, Anthropic and Google. Per-task costs come from Artificial Analysis's Intelligence Index v5.0.2, Vals AI's evaluation and OpenAI's launch table, with each source labeled where cited. We did not run paid API benchmarks ourselves. Cover: OpenAI; charts: Artificial Analysis."
dek: "OpenAI kept GPT-6.3 Astra at $8 per million input tokens and $40 per million output tokens, the exact rate card of GPT-6.2 Astra. Independent runs show the real bill per task swings 47x across reasoning modes—from $0.39 at low effort to $18.53 in persistent mode—and 70% of the max-effort invoice goes to prompt caching rather than output tokens."
key_takeaways:
  - "Standard short-context pricing is $8 input, $0.40 cached input and $40 output per million tokens. Crossing 272,000 input tokens reprices the entire request to $16 input, $0.80 cached and $60 output."
  - "On Artificial Analysis's Intelligence Index v5.0.2, GPT-6.3 Astra costs $0.39 per task at low, $1.01 at medium, $1.95 at high, $2.74 at xhigh, $6.13 at max and $18.53 in persistent mode."
  - "Input caching drives the max-effort bill: $4.28 of the $6.13 task cost comes from cache hits ($2.61) and cache writes ($1.67), compared with $1.79 for reasoning and answer tokens."
  - "Against GPT-6.2 Astra at the same list price, GPT-6.3 Astra costs 38% less at medium ($1.01 vs $1.62 for the same 57 score) but 53% more at max ($6.13 vs $4.00 for +2 points)."
  - "At max effort, GPT-6.3 Astra ($6.13, score 64) costs under a quarter of Claude Fable 5.2 ($26.54, score 65) and less than Claude Opus 5.5 ($10.04) and Gemini 4 Neon ($6.44), though Neon stays cheaper on several Vals and data-science evaluations."
article_toc:
  - id: "gpt-6-3-astra-pricing"
    label: "API Pricing & Tiers"
  - id: "cost-per-task-by-effort"
    label: "Cost per Task by Effort"
  - id: "persistent-mode-cost"
    label: "Persistent Mode Cost"
  - id: "cost-vs-gpt-6-2"
    label: "vs GPT-6.2 Astra & Sol"
  - id: "cost-vs-rivals"
    label: "vs Fable 5.2, Opus & Neon"
  - id: "lower-gpt-6-3-astra-cost"
    label: "Lowering the API Bill"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/gpt-6-2-benchmarks/"
    title: "GPT-6.2 benchmarks"
    description: "Baseline scores and token costs for GPT-6.2 Astra and GPT-6.2 Sol."
  - url: "/tutorials/claude-opus-5-5-pricing/"
    title: "Claude Opus 5.5 pricing"
    description: "How reasoning effort sets per-task cost on Anthropic's $4/$20 tier."
  - url: "/tutorials/claude-fable-5-2/"
    title: "Claude Fable 5.2"
    description: "Anthropic's $8/$40 flagship benchmarked against OpenAI and Google."
---

GPT-6.3 Astra cost starts at $8 per million input tokens and $40 per million output tokens—identical to GPT-6.2 Astra—yet the actual invoice for finishing one job swings from $0.39 to $18.53 depending on the reasoning mode you pick. On Artificial Analysis's independent Intelligence Index v5.0.2, OpenAI's new flagship scores 64 at max effort for $6.13 per task, sitting one point behind Claude Fable 5.2 (65) at less than a quarter of Fable's $26.54 task cost.

OpenAI shipped GPT-6.3 Astra on December 11, 2026—24 days after GPT-6.2 Astra—across the API (`gpt-6.3-astra`), ChatGPT, Codex, GitHub Copilot and Amazon Bedrock. While the token rate card stayed flat, per-task spending moved in opposite directions across effort tiers: compared with GPT-6.2 Astra, GPT-6.3 Astra is 38% cheaper at medium effort for the same index score, and 53% more expensive at max effort because multi-turn agent loops carry more than twice the cached context.

## GPT-6.3 Astra pricing per million tokens and API tiers {#gpt-6-3-astra-pricing}

GPT-6.3 Astra pricing on the OpenAI API is $8.00 per million input tokens, $0.40 per million cached input tokens (a 95% discount) and $40.00 per million output tokens for requests up to 272,000 input tokens. Crossing 272,000 input tokens triggers long-context rates across the entire request, doubling input and cache prices and raising output by 50%.

| `gpt-6.3-astra` rate per 1M tokens | Short context (≤272K input) | Long context (>272K input) |
|---|---|---|
| Standard input | $8.00 | $16.00 |
| Standard cached input (read) | $0.40 | $0.80 |
| Standard cache write (30-min retention) | $10.00 | $20.00 |
| Standard cache write (12-hour retention) | $20.00 | $40.00 |
| Standard output (includes reasoning) | $40.00 | $60.00 |
| Fast mode (`service_tier: "fast"`) input / cached / output | $16.00 / $0.80 / $80.00 | $32.00 / $1.60 / $120.00 |
| Batch API input / cached / output | $4.00 / $0.20 / $20.00 | $8.00 / $0.40 / $30.00 |

*Source: [OpenAI API pricing](https://developers.openai.com/api/docs/pricing), [gpt-6.3-astra model documentation](https://developers.openai.com/api/docs/models/gpt-6.3-astra) and [Fast mode rate card](https://openai.com/api-fast-mode/), read December 12, 2026.*

Five billing rules and tier limits change what shows up on a real invoice:

- **Full-request 272K cliff:** GPT-6.3 Astra accepts up to 922,000 input tokens inside a 1,050,000-token context window (128,000 max output), but a single prompt at 275,000 tokens bills every token in that request at $16 input and $60 output, rather than only the 3,000 excess tokens.
- **Background discounts without Flex:** GPT-6.3 Astra drops Flex processing. Eligible asynchronous background requests receive a 30% discount below Standard for a 2-hour completion window and a 40% discount for an 8-hour window, while Batch API cuts Standard rates by 50%.
- **No Ultrafast or Pro mode:** OpenAI's migration guide flags that `gpt-6.3-astra` drops both `service_tier: "ultrafast"` (which remains available on GPT-6.2 Astra at $24/$120 promotional pricing through February 28, 2027) and `reasoning.mode: "pro"`. OpenAI says Standard and Fast serving speeds increased by 25% over GPT-6.2 Astra.
- **Compliance surcharges:** Regional processing (data residency) adds 10% and FedRAMP adds 10%, capped at a combined 10% premium when both apply on GPT-6.3 Astra. Private Inference (alpha), covered in our [OpenAI Private Inference vs ZDR breakdown](/tutorials/openai-private-inference/), adds 40% to standard rates.
- **Subscriptions and cloud partners:** ChatGPT Plus, Pro and Business subscribers receive 3× more GPT-6.3 Astra usage than they had with GPT-6.2 Astra; Edu and Enterprise also have access, while Free and Go plans do not. GitHub Copilot Pro+, Max, Business and Enterprise bill GPT-6.3 Astra at provider list pricing under usage-based billing, and Amazon Bedrock lists the same $8/$40 base rate (with US in-region endpoints at $8.80/$44 on OpenRouter).

Early production traffic already reflects how aggressively prompt caching lowers effective input spend. On December 11–12, OpenRouter's live routing data showed a weighted average effective input price of $1.20 per million tokens across OpenAI direct (93.4% cache hit rate), $1.13 on OpenAI ZDR (93.2% hit rate) and $1.34 on Amazon Bedrock (92.5% hit rate), alongside a weighted average output price of $41.63 per million tokens.

Native audio and multi-frame video understanding also alter multimodal billing. Rather than relying on external transcription or single-frame extraction tools, GPT-6.3 Astra tokenizes audio directly and encodes groups of video frames together; VentureBeat reported from OpenAI's launch briefing that multi-frame encoding cut estimated LVBench hour-long video analysis cost by roughly 95%, from $5.11 to $0.26 per answer at 90.6% accuracy.

## GPT-6.3 Astra cost per task by effort level {#cost-per-task-by-effort}

GPT-6.3 Astra cost per task spans $0.39 at low effort to $6.13 at max effort on Artificial Analysis's Intelligence Index v5.0.2—a 15.7× spread across fixed effort settings before turning on persistent mode. Because reasoning tokens bill at the $40 per million output rate and higher efforts trigger longer multi-turn tool loops, the `reasoning.effort` parameter dominates total spend just as it does in [Claude Opus 5.5 pricing](/tutorials/claude-opus-5-5-pricing/).

| GPT-6.3 Astra setting | AA Intelligence Index | Cost per task (USD) | Time per task | Terminal-Bench 4.1 (AA) | FrontierCode-AA 2.0 |
|---|---|---|---|---|---|
| `low` | 43 | $0.39 | 0.9–1.0 min | 48.5% | 23.3% |
| `medium` (default) | 57 | $1.01 | 2.2 min | 60.6% | 44.8% |
| `high` | 61 | $1.95 | 4.0–4.1 min | 64.1% | 45.0% |
| `xhigh` | 62 | $2.74 | 5.5–5.6 min | 66.7% | 44.6% |
| `max` | 64 | $6.13 | 11.7–12.5 min | 66.2% | 48.4% |
| `persistent` | 63 | $18.53* | — | 63.6% | 48.1% |

*Source: [Artificial Analysis GPT-6.3 Astra model and comparison pages](https://artificialanalysis.ai/models/gpt-6-3-astra), Intelligence Index v5.0.2 (9 evaluations), read December 12, 2026. \*Persistent mode deadlines were capped at each evaluation's time limit rather than the 24-hour maximum.*

Four of those fixed settings—`medium`, `high`, `xhigh` and `max`—sit directly on Artificial Analysis's Cost per Task Pareto frontier, meaning no other tested model achieves a higher index score for the same dollar spend at those price points. Moving from `medium` to `high` nearly doubles the bill ($1.01 to $1.95) for a 4-point jump (57 to 61). Pushing from `xhigh` to `max` more than doubles the bill again ($2.74 to $6.13) and doubles wall-clock time (5.5 to ~12 minutes) for two final index points, mostly driven by FrontierCode-AA 2.0 (44.6% to 48.4%) and Terminal-Bench-Science 0.1 (79.0% to 82.9%).

<img src="/images/gpt-6-3-astra-cost/cost-pareto-frontier.webp" alt="Artificial Analysis scatter chart titled Intelligence Index vs. Cost per Task plotting score against weighted average USD cost per task on a log scale. Four GPT-6.3 Astra points—medium at $1 and score 57, high at $1.95 and score 61, xhigh at $2.74 and score 62, and max at $6.13 and score 64—lie directly along the dotted Pareto frontier, while Claude Fable 5.2 max reaches score 65 at $26.54 and Gemini 4 Neon xhigh sits below the line at score 62 and $6.44" width="1200" height="776" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Intelligence Index v5.0.2 score against weighted average cost per task (log scale). GPT-6.3 Astra occupies four points along the Pareto frontier from $1.01 to $6.13. Source: [Artificial Analysis](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence).*

Independent testing from [Vals AI](https://www.vals.ai/blogs/gpt-6-3-astra-evaluation) reaches a similar practical threshold. Across 21 benchmarks, GPT-6.3 Astra at `high` effort scored within two points of `max` on 12 evaluations, prompting Vals AI to recommend starting at `high` and escalating only when tests fail. On the full Vals Index, Vals AI's model ledger records $19.70 per test (56 minutes 38 seconds average latency) for 71.74% accuracy at `max`, versus $1.68 per test (6 minutes) for 56.28% at `low`. (OpenAI's launch table cites $15.94 for Vals Index v2.3 under its launch snapshot.)

Prompt caching accounts for 70% of that $6.13 max-effort bill: GPT-6.3 Astra averaged 44.6k output tokens per task (below the 58.4k median for comparable models) against 6.7 million input tokens across multi-turn agent loops. Cache hits ($2.61) and cache writes ($1.67) combined for $4.28, compared with $1.79 for all reasoning and final answer tokens.

## GPT-6.3 Astra persistent mode cost: when 3x spend pays off {#persistent-mode-cost}

GPT-6.3 Astra persistent mode costs $18.53 per task on Artificial Analysis's Intelligence Index—three times the $6.13 max-effort bill—while scoring 63, one point below max effort's 64. Turning on persistent reasoning replaces fixed effort levels with a time deadline (up to 24 hours in the Responses API beta, or via the infinity button in Codex), letting the model revisit failed hypotheses across repeated tool attempts.

<img src="/images/gpt-6-3-astra-cost/effort-and-persistent-scores.webp" alt="Artificial Analysis bar chart titled Artificial Analysis Intelligence Index comparing nine model configurations: Claude Fable 5.2 max at 65, GPT-6.3 Astra max at 64, GPT-6.3 Astra persistent highlighted at 63, GPT-6.2 Astra max at 62, GPT-6.3 Astra xhigh at 62, Gemini 4 Neon xhigh at 62, GPT-6.3 Astra high at 61, GPT-6.3 Astra medium at 57, and GPT-6.3 Astra low at 43" width="1400" height="749" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Artificial Analysis Intelligence Index v5.0.2 scores across all GPT-6.3 Astra effort levels and persistent mode. Persistent mode landed at 63 (between xhigh and max) at $18.53 per task under each evaluation's time limit. Source: [Artificial Analysis](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence).*

The gap between OpenAI's demos and Artificial Analysis's composite score comes down to two conditions: time horizon and verifiability. Artificial Analysis set each persistent-mode deadline to the evaluation's built-in time limit, which is shorter than the 24-hour maximum, so its $18.53 figure does not reflect overnight runs. Even within those shorter windows, gains were selective:

- **Where persistent mode helped:** In the Artificial Analysis Coding Agent Index using Codex, persistent reasoning lifted FrontierCode-AA 2.0 by 3 points, from 45 at `max` to 48—within 1 point of Claude Code with Claude Fable 5.2 (49). On OpenAI's own internal evaluations with up to 24 hours per problem, persistent mode pushed open mathematical research problems from 67.3% (`max`) to 78.5%, and KernelGen 1P custom hardware kernels from 60.8% to 76.5%.
- **Where persistent mode lost ground or wasted spend:** On Terminal-Bench-Science 0.1, persistent mode dropped nearly 4 points below `max` (79.0% vs 82.9%) while spending far more tokens. On Terminal-Bench 4.1 (AA), it scored 63.6% versus 66.2% at `max` and 66.7% at `xhigh`.

That pattern mirrors the wider lesson in our [coding-agent FinOps cost-per-successful-task analysis](/tutorials/coding-agents-finops-cost-per-successful-task/) and [Claude Fable 5.2 overnight run review](/tutorials/fable-5-2-review/): open-ended reasoning budgets burn tokens quickly unless an automated test suite, compiler or simulator can reject bad attempts and guide the next loop. OpenAI's own ChatGPT Learn documentation warns that persistent mode can consume substantially more tokens, and the API requires omitting `reasoning.effort` when enabling it.

## GPT-6.3 Astra cost vs GPT-6.2 Astra and GPT-6.2 Sol {#cost-vs-gpt-6-2}

GPT-6.3 Astra charges the exact same $8/$40 per-million-token rate card as GPT-6.2 Astra, yet its actual task bill moves in opposite directions depending on effort: 38% cheaper at `medium` ($1.01 vs $1.62 for the same 57 score) and 53% more expensive at `max` ($6.13 vs $4.00 for a 2-point gain). Against GPT-6.2 Sol ($2/$10 list), GPT-6.3 Astra at `medium` matches Sol's max-effort score and $1.01 bill while finishing more than five times faster.

| Model & effort | List price (in / out / cache per 1M) | AA Index | Cost per task | Time per task |
|---|---|---|---|---|
| GPT-6.3 Astra (`low`) | $8 / $40 / $0.40 | 43 | $0.39 | 0.9–1.0 min |
| GPT-6.2 Astra (`low`) | $8 / $40 / $0.40 | 46 | $0.66 | 2.4 min |
| GPT-6.3 Astra (`medium`) | $8 / $40 / $0.40 | 57 | $1.01 | 2.2 min |
| GPT-6.2 Astra (`medium`) | $8 / $40 / $0.40 | 57 | $1.62 | 5.8 min |
| GPT-6.2 Sol (`max`) | $2 / $10 / $0.10 | 57 | $1.01 | 12.4 min |
| GPT-6.3 Astra (`high`) | $8 / $40 / $0.40 | 61 | $1.95 | 4.0–4.1 min |
| GPT-6.2 Astra (`high`) | $8 / $40 / $0.40 | 60 | $2.07 | — |
| GPT-6.3 Astra (`xhigh`) | $8 / $40 / $0.40 | 62 | $2.74 | 5.5–5.6 min |
| GPT-6.2 Astra (`xhigh`) | $8 / $40 / $0.40 | 62 | $2.52 | — |
| GPT-6.3 Astra (`max`) | $8 / $40 / $0.40 | 64 | $6.13 | 11.7–12.5 min |
| GPT-6.2 Astra (`max`) | $8 / $40 / $0.40 | 62 | $4.00 | 17.9 min |

*Source: [Artificial Analysis GPT-6.3 Astra](https://artificialanalysis.ai/models/gpt-6-3-astra) and [GPT-6.2 Astra](https://artificialanalysis.ai/models/gpt-6-2-astra) model pages, Intelligence Index v5.0.2, read December 12, 2026.*

The `max`-effort jump from $4.00 to $6.13 happened with almost no extra verbosity: GPT-6.3 Astra generated 44.6k output tokens per task versus 41k for GPT-6.2 Astra (+3.6k output tokens), while average input tokens per task more than doubled from 3.1M to 6.7M across longer multi-turn tool contexts. Even with that extra input volume, OpenAI's faster serving cut max-effort task time from 17.9 minutes on GPT-6.2 Astra to ~12 minutes on GPT-6.3 Astra (60–64 tok/s vs 38 tok/s).

One practical upgrade takeaway stands out from our earlier [GPT-6.2 benchmarks comparison](/tutorials/gpt-6-2-benchmarks/): teams currently running GPT-6.2 Sol at `max` ($1.01/task, 12.4 min, score 57) or GPT-6.2 Astra at `medium` ($1.62/task, 5.8 min, score 57) can move straight to GPT-6.3 Astra at `medium` ($1.01/task, 2.2 min, score 57) for equal or lower cost and a sharp latency reduction. The only reason to keep calling `gpt-6.2-astra` is a hard dependency on Ultrafast mode, which `gpt-6.3-astra` does not support. Watch one quality regression when migrating: Artificial Analysis measured GPT-6.3 Astra's AA-Omniscience hallucination rate at 64%, five points worse than GPT-6.2 Astra's 59%, because it abstains less often on uncertain knowledge queries.

## GPT-6.3 Astra vs Claude Fable 5.2, Opus 5.5 and Gemini 4 Neon {#cost-vs-rivals}

GPT-6.3 Astra ($6.13/task at `max`) beats Claude Fable 5.2 ($26.54), Claude Opus 5.5 ($10.04) and Gemini 4 Neon ($6.44) on cost per task across Artificial Analysis's Intelligence Index, even though Opus 5.5 ($4/$20) and Gemini 4 Neon ($3/$15) carry much lower per-token list prices. Token conciseness accounts for the inversion: Claude Fable 5.2 spends roughly 230,000 more output tokens per task than GPT-6.3 Astra for its single-point lead (65 vs 64).

<img src="/images/gpt-6-3-astra-cost/cost-breakdown-by-model.webp" alt="Artificial Analysis stacked bar chart titled Cost per Intelligence Index Task segmented by Answer, Reasoning, Cache Write, Cache Hit, and Input. GPT-6.3 Astra max totals $6.13 ($2.61 cache hit, $1.67 cache write, and $1.79 reasoning and answer), below Gemini 4 Neon xhigh at $6.44, Claude Sonnet 5.5 max at $10.02, Claude Opus 5.5 max at $10.04, and Claude Fable 5.2 max at $26.54 ($8.53 cache hit, $7.05 cache write, $7.67 reasoning, $3.23 answer)" width="1400" height="749" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Weighted average cost per Intelligence Index v5.0.2 task segmented by token type. On GPT-6.3 Astra, cache hits and cache writes make up $4.28 of the $6.13 total; Claude Fable 5.2 spends $10.90 on reasoning and answer tokens alone before adding $15.58 in cache reads and writes. Source: [Artificial Analysis](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence).*

Comparing list rates alone misstates how each flagship prices real workloads. Even on Anthropic's lower-priced tiers, higher output verbosity pushes task bills above GPT-6.3 Astra: Claude Sonnet 5.5 ($2/$10 list) reaches $10.02 per task at `max` for a score of 55, and Claude Opus 5.5 ($4/$20) reaches $10.04 for a score of 59. On [Claude Fable 5.2](/tutorials/claude-fable-5-2/), which matches GPT-6.3 Astra's $8/$40 list price (with cheaper $0.20 cache reads), `medium` effort costs $3.80 for a score of 56—nearly four times GPT-6.3 Astra `medium`'s $1.01 for a score of 57.

OpenAI's launch table across nine evaluations shows where that cost advantage holds and where Google's [Gemini 4 Neon](/tutorials/gemini-4-neon-benchmarks/) still undercuts Astra:

| Benchmark | GPT-6.3 Astra | Claude Fable 5.2 | Claude Opus 5.5 | Gemini 4 Neon |
|---|---|---|---|---|
| AA Intelligence Index v5.0.2 | 64.0 ($6.13) | **64.8** ($26.54) | 59.1 ($10.04) | 61.5 ($6.44) |
| Terminal-Bench 4.1 (coding) | **67.3%** ($4.40) | 65.8% ($49.98) | 65.8% ($14.30) | 61.2% ($5.82) |
| FrontierCode-AA 2.0 (coding) | 48.4% ($7.78) | **48.8%** ($43.37) | 46.9% ($13.46) | 44.4% ($8.65) |
| Vals Code Migration v1.1 | **89.6%** ($46.77) | 85.8% ($68.68) | 80.5% ($72.30) | 75.8% (**$18.09**) |
| Vals Index v2.3 (prof. work) | **71.7%** ($15.94) | 70.4% ($17.93) | 68.6% ($24.93) | 69.8% (**$7.36**) |
| Terminal-Bench-Science 0.1 | **78.9%** ($10.28) | 74.6% (—) | 63.3% ($23.21) | 70.5% (—) |
| Harvey Legal Agent v1.1 | **17.5%** ($13.22) | 7.2% ($39.84) | 4.2% ($17.93) | 5.8% (**$7.57**) |
| Julius DeepFinance | **64.7%** ($5.99) | 62.0% ($37.77) | 54.8% ($8.63) | — |
| Data Science (OpenAI internal) | **51.0%** ($13.83) | 43.5% ($42.31) | 38.9% ($15.74) | 45.7% (**$5.24**) |

*Source: [OpenAI GPT-6.3 Astra launch post](https://openai.com/index/introducing-gpt-6-3-astra/), read December 12, 2026. Vendor-compiled table; bold marks the highest score or lowest dollar figure where Gemini 4 Neon undercuts Astra.*

Two boundary conditions stand out in the cross-vendor data:

- **Gemini 4 Neon stays cheaper on long document and migration runs:** Although GPT-6.3 Astra undercuts Neon on Artificial Analysis's composite index ($6.13 vs $6.44, and $2.74 vs $6.44 at matched score 62), Neon's $3/$15 list price wins on dollar cost across Vals Index ($7.36 vs $15.94), Vals Code Migration ($18.09 vs $46.77), Harvey Legal ($7.57 vs $13.22) and OpenAI's internal Data Science suite ($5.24 vs $13.83). Neon also leads AutomationBench-AA (79.3% vs 76.2%).
- **Claude models still win rubric-graded and visual-bug tasks:** Vals AI found GPT-6.3 Astra set new highs on 9 of 23 benchmarks—six of them graded by automated tests or proofs—while trailing earlier leaders on 9 of 12 rubric or answer-key evaluations. On SWE-bench Multimodal (screenshot-reported bugs), GPT-6.3 Astra (`max`) resolved 43.1% of issues versus 70.2% for Claude Opus 5.5 (`max`) and 62.3% for Claude Fable 5.2 (`high`).

## How to lower GPT-6.3 Astra API cost in production {#lower-gpt-6-3-astra-cost}

To keep GPT-6.3 Astra API bills close to $1–$2 per task instead of $6–$18, start requests at `medium` or `high` effort, enforce a hard 272,000-token prompt ceiling, design for high prompt-cache hit rates and shift non-interactive jobs to Batch or Background tiers.

1. **Default to `medium` or `high`, escalate only on test failure:** Artificial Analysis puts `medium` at $1.01/task (score 57) and `high` at $1.95/task (score 61), while Vals AI found `high` stayed within two points of `max` on 12 of 21 benchmarks. Escalate to `xhigh` ($2.74) or `max` ($6.13) only after a failing unit test, compiler check or eval gate, instead of setting `max` globally.
2. **Keep prompts under 272,000 input tokens:** Compact conversation history or trim retrieved files before crossing 272K input tokens. A request at 275K tokens doubles the input and cache rate ($16 / $0.80) and adds 50% to output ($60) across the entire turn, turning a routine multi-step coding loop into a long-context surcharge.
3. **Structure system prompts and tool schemas for 90%+ cache hits:** Because cache reads ($0.40/1M) are 95% cheaper than fresh input ($8.00/1M) and account for the majority of agent token volume, keep static instructions, repo summaries and tool definitions pinned at the prefix. OpenRouter's first-day traffic already averaged 93% cache hits ($1.20 effective input/1M); use 30-minute cache writes ($10/1M) for active sessions and reserve 12-hour writes ($20/1M) for long-lived shared prefixes.
4. **Use Background (30–40% off) or Batch (50% off) for async work:** Since Flex is unavailable on GPT-6.3 Astra, route evals, code migrations and overnight document pipelines through Batch API ($4/$20) or eligible background windows (2-hour −30%, 8-hour −40%). Reserve Fast mode ($16/$80) strictly for interactive user-facing turns where latency justifies doubling the bill.
5. **Gate persistent mode behind verifiable checks:** Only enable persistent reasoning (`reasoning.effort` omitted) on tasks with automated verification—such as benchmark suites, compiler/kernel optimization or simulation loops—and set explicit deadlines and spend caps, since even short evaluation runs tripled max-effort spend to $18.53 per task.

## References {#references}

1. OpenAI, [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) (December 11, 2026) — Official benchmark and cost-per-task table, 3× ChatGPT usage limits, 25% faster API serving, persistent mode evaluations and availability.
2. OpenAI API Documentation, [Pricing](https://developers.openai.com/api/docs/pricing) & [GPT-6.3 Astra Model Guide](https://developers.openai.com/api/docs/models/gpt-6.3-astra) (read December 12, 2026) — Official per-million-token short/long-context rates, 272K threshold, cache write retention tiers, Fast/Batch/Background pricing and unsupported Flex/Ultrafast tiers.
3. Artificial Analysis, [OpenAI's GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) & [GPT-6.3 Astra Model Page](https://artificialanalysis.ai/models/gpt-6-3-astra) (December 11–12, 2026) — Independent Intelligence Index v5.0.2 scores, per-task cost across all six modes, token-type cost breakdown and rival comparisons.
4. Vals AI, [GPT-6.3 Astra: what it is good at and which reasoning effort to use](https://www.vals.ai/blogs/gpt-6-3-astra-evaluation) (December 11, 2026) — Independent evaluation across 23 benchmarks, `high` vs `max` effort guidance, and test-graded vs rubric-graded performance split.
5. OpenRouter, [OpenAI: GPT-6.3 Astra Pricing & Provider Stats](https://openrouter.ai/openai/gpt-6.3-astra) (read December 12, 2026) — Live observed effective input/output pricing, 93%+ provider cache hit rates and Amazon Bedrock regional pricing.
