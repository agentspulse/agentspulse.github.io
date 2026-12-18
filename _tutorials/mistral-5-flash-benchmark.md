---
layout: article-sky
article_variant: research-review
lang: en
title: "Mistral 5 Flash Benchmark: Cost per Task, vs DeepSeek V4.1, and $1B License"
seo_title: "Mistral 5 Flash Benchmark: Scores, Cost per Task & Limits"
description: "Mistral 5 Flash benchmark audit: 40.4 AA Intelligence, 43.1 Coding Agent gap vs DeepSeek 1214, $0.83/task math, 2 GB KV cache, and $1B license limits."
keywords: "mistral 5 flash benchmark, mistral 5 flash, mistral 5 flash vs deepseek, nemochonk flash, mistral 5 nano"
tags: [mistral, nvidia, open-weights, benchmarks, moe]
categories: [frontier-research]
permalink: /tutorials/mistral-5-flash-benchmark/
thumbnail: "/images/mistral-5-flash-benchmark/cover.jpg"
og_image: "/images/mistral-5-flash-benchmark/cover.jpg"
date: 2026-12-18
last_modified_at: 2026-12-18
author_name: "AgentsPulse Editorial Team"
cover_alt: "Mistral AI official launch artwork for Mistral 5 Flash and Mistral 5 Nano showing pixel-art orange cats on a green grid"
cover_width: 1200
cover_height: 720
zoomable_images: true
review_eyebrow: "Benchmark, architecture & license audit"
research_scope: "Mistral AI official announcement (Dec 17, 2026) · Hugging Face model card, params.json, and LICENSE.md for mistralai/NemoChonk-Flash-422B-A24B-Preview · Artificial Analysis Intelligence Index v5.0.2, Coding Agent Index v2.1, and Cyber Index v1 (Dec 17, 2026) · Plotly DataAnalyticsBench independent run (Dec 17, 2026) · Hacker News developer discussion, all verified December 18, 2026"
scope_note: "We did not run private GPU benchmarks against the 258 GB checkpoint. Independent quantitative evidence comes from Artificial Analysis's model and article evaluations, Plotly's 43-question DataAnalyticsBench run, and direct inspection of Mistral's published params.json and LICENSE.md on Hugging Face. Self-reported monorepo PR and Surge AI blind win-rate figures are explicitly labeled as vendor-reported."
dek: "Mistral 5 Flash scores 40.4 on the Artificial Analysis Intelligence Index and leads all open-weight models on defensive cybersecurity (65.0), yet independent Coding Agent tests trail DeepSeek V4.1 Flash 1214 by 5.9 points, 113k output tokens per task pull its $0.83 task cost close to GPT-6.2 Sol ($1.01), and the modified MIT license gates MaaS providers and $1B-revenue organizations."
key_takeaways:
  - "On Artificial Analysis Intelligence Index v5.0.2 (max effort), Mistral 5 Flash (422.1B total, 24.1B active) scores 40.4—ranking third among open-weight models and first outside China—ahead of 1.1T Amazon Ergo (38.0) and practically tied with DeepSeek V4.1 Flash 1214 (40.6)."
  - "Coding agent scores split sharply by benchmark: Mistral reports a 64%–36% Surge AI blind win rate over DeepSeek V4.1 Flash 1214, yet Artificial Analysis Coding Agent Index v2.1 places Flash in Mistral Vibe at 43.1—only two points above Mistral Large 4 (41) and 5.9 points behind DeepSeek 1214 (49.0)."
  - "At $0.21 input / $0.60 output per million tokens (with 88% prompt-cache discount), Flash averages 113k output tokens per Intelligence Index task, resulting in $0.83 per task—roughly equal to DeepSeek 1214 ($0.86), 10x Muse Ember 1.1 ($0.08), and only 18% cheaper than closed GPT-6.2 Sol ($1.01 at score 57)."
  - "Direct inspection of params.json shows 92 sublayers combining 40 GDP linear-attention layers, 12 sparse MQA attention layers (1 KV head, FP8 KV cache, top-k 2048), 36 MXFP4 512-expert MoE layers, and a 3-token MTP draft layer—keeping 262k-context KV and state overhead near 2.0 GB (+0.3 GB MTP)."
  - "The Mistral 5 Ecosystem Open-Weight License requires a separate commercial agreement for Model-as-a-Service operators and any group whose aggregate revenue exceeds $1 billion over any consecutive 12 months, even for internal production use."
article_toc:
  - id: "mistral-5-flash-benchmark-results"
    label: "Benchmark Scoreboard"
  - id: "mistral-5-flash-vs-deepseek"
    label: "vs DeepSeek V4.1 Flash 1214"
  - id: "mistral-5-flash-pricing-cost"
    label: "Pricing & Cost per Task"
  - id: "nemochonk-flash-architecture"
    label: "92-Layer Hybrid Architecture"
  - id: "mistral-5-license-limits"
    label: "$1B Revenue & MaaS License"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/deepseek-v4-1-flash-1214-benchmarks/"
    title: "DeepSeek V4.1 Flash 1214 Benchmarks: 1214 vs 1017, 8K Token Cliff, and Computer Use"
    description: "Head-to-head open-weight rival scoring 40.6 on AA Intelligence Index and 49.0 on Coding Agent Index."
  - url: "/tutorials/amazon-ergo-benchmarks/"
    title: "Amazon Ergo Benchmarks vs Claude Opus 5.5: Cost per Task and Limits"
    description: "1.1T open-weight baseline ($1.67/task, 38.0 Intelligence Index) that Mistral 5 Flash outperforms at 422B."
  - url: "/tutorials/muse-ember-1-1/"
    title: "Muse Ember 1.1: Benchmarks, Pricing, and Independent Eval Limits"
    description: "Ultra-low-cost $0.08/task rival scoring 41 on the Artificial Analysis Intelligence Index."
---

Every **Mistral 5 Flash benchmark** published on December 17, 2026 points to a lopsided profile: Mistral AI and NVIDIA's new 422.1B-parameter open-weight preview (`24.1B` active per token, Hugging Face ID `mistralai/NemoChonk-Flash-422B-A24B-Preview`) lands **40.4** on the Artificial Analysis Intelligence Index—the highest score for any open-weight model built outside China—and takes first place among open models on defensive cybersecurity (**65.0** on the AA Cyber Index), while still trailing [DeepSeek V4.1 Flash 1214](/tutorials/deepseek-v4-1-flash-1214-benchmarks/) by **5.9 points** on the independent Artificial Analysis Coding Agent Index (`43.1` vs `49.0`).

Checking primary artifacts beyond the launch post—Artificial Analysis's per-task token logs, Plotly's independent 43-question data-analytics run, and the raw `params.json` and `LICENSE.md` files on Hugging Face—changes three practical engineering assumptions. First, Flash's low `$0.21 / $0.60` list pricing combines with high reasoning verbosity (`113k` output tokens per task) to produce `$0.83` per Intelligence Index task, leaving only an 18% discount against closed `GPT-6.2 Sol` (`$1.01/task` at score `57`). Second, its 92-sublayer hybrid design puts linear attention in 40 layers and single-head FP8 sparse attention in just 12 layers, compressing a 262k-token KV footprint to roughly `2.0 GB`. Third, the modified MIT license is free for startups and researchers, yet requires a commercial agreement from any organization exceeding **$1 billion** in gross 12-month revenue.

## Mistral 5 Flash benchmark results: Intelligence, Coding Agent, and Cyber scores {#mistral-5-flash-benchmark-results}

Across Artificial Analysis's three independent suites at maximum reasoning effort, **Mistral 5 Flash benchmark** results place it #3 among >150B open-weight models on Intelligence Index v5.0.2 (**40.4**, displayed as `40`), #1 among open-weight models on Cyber Index v1 (**65.0**), and mid-pack on Coding Agent Index v2.1 (**43.1** in Mistral Vibe, up just two points from Mistral Large 4).

| Evaluation suite (independent, max effort) | Mistral 5 Flash (422B / 24B) | Mistral 5 Nano (95B / 7B) | DeepSeek V4.1 Flash 1214 (552B / 8–16B) | Amazon Ergo (1.1T / 55B) | Kimi K3.1 Pro (2.8T / 104B) |
|---|---|---|---|---|---|
| **AA Intelligence Index v5.0.2** | **40.4** (`40`) | 35.6 (`36`) | 40.6 (`41`) | 38.0 (`38`) | **46.5** (`47`) |
| **AA Coding Agent Index v2.1** (default harness) | 43.1 (`43`, Vibe) | 31 (Vibe) | **49.0** (DeepSeek Harness) | — | — |
| **AA Cyber Index v1** (preliminary, defensive) | **65.0** (`65`) | 64 | 56.8 (`1017` checkpoint*) | — | 64 |
| **Plotly DataAnalyticsBench** (43 tasks, single run) | **41/43 (A)** | 38/43 (B+) | A- (below 41) | 40/43 (A) | >41/43 |
| **Intelligence Index cost / task** | `$0.83` | `$0.48` | `$0.86` | `$1.67` | `$3.68` |
| **Cyber Index cost / task** | `$0.60` | **`$0.36`** | — | — | `$2.81` |

*Note: Artificial Analysis's article and summary cards round headline index totals to whole integers (`40`, `41`, `38`, `47`), while Mistral's Hugging Face model card reproduces the one-decimal v5.0.2 values (`40.4`, `40.6`, `38.0`, `46.5`). Neither DeepSeek V4.1 Flash 1214 nor [Amazon Ergo](/tutorials/amazon-ergo-benchmarks/) had a Cyber Index v1 score on launch day; the table shows the earlier DeepSeek `1017` checkpoint reported by Artificial Analysis.*

Two contrasts stand out across that table before diving into sub-benchmarks:

- **Cyber defense is the clearest open-weight moat.** Mistral 5 Flash leads the preliminary AA Cyber Index (`65.0`), topping Kimi K3.1 Pro (`64`) at roughly one-fifth the task cost (`$0.60` vs `$2.81`) and beating proprietary Grok 4.7 (`56`). Flash beats Kimi on vulnerability patching (`CWE-Bench-AA`: `67.5` vs `61%`) and scanner triage (`DeepsecBench-AA F2`: `45.2` vs `37%`), while trailing Kimi on end-to-end memory-safety reproduction (`CyberGym-E2E-AA`: `82.4` vs `95%`). Its smaller sibling, Mistral 5 Nano (`64` at `$0.36/task`), matches Kimi on a single Hopper GPU. At the same time, Mistral's model card notes that Flash is weaker on offensive security and pairs strong defensive scores with the highest malicious-request refusal rates among open weights (`82.3%` on CyberSecEval 4; `97.7%–100%` across StrongREJECT, JailbreakBench, and AgentHarm cyber subsets). Organizations seeking legitimate offensive red-teaming must apply through Mistral's KYC-gated Cyber Program—a split similar to Google's defensive-versus-gated boundary in [our Gemini Titanium audit](/tutorials/gemini-titanium-benchmarks/).

<img src="/images/mistral-5-flash-benchmark/cyberseceval-4-refusal.webp" alt="Mistral AI bar chart of CyberSecEval 4 refusal rates showing Mistral 5 Flash at 82.3 percent and Mistral 5 Nano at 81.8 percent compared with Mistral Large 4, Kimi K3.1 Pro, and DeepSeek V4.1 Flash 1214" width="830" height="518" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*CyberSecEval 4 malicious cyber request refusal rates reported by Mistral AI: Mistral 5 Flash (82.3%) and Nano (81.8%) refuse substantially more prompts than Kimi K3.1 Pro (66.2%) and DeepSeek V4.1 Flash 1214 (54.5%). Source: Mistral AI launch post (December 17, 2026).*

- **Vendor-reported coding benchmarks read much stronger than AA Coding Agent.** Mistral's launch post emphasizes three vendor-run or commissioned coding results: **77%** pass@1 on 200 held-out merged PRs from Mistral's own monorepo (up from `60%` on Mistral Large 4 and `6%` on Devstral 2), **72.1%** on an internal 301-task multi-turn rubric (ahead of DeepSeek 1214's `59.3%` and Kimi K3.1 Pro's `69.7%`), and **Surge AI** blind human win rates of `68%–32%` against Kimi K3.1 Pro and `64%–36%` against DeepSeek V4.1 Flash 1214 (while losing `28%–72%` to Claude Opus 5.5). In Artificial Analysis's standardized Coding Agent Index v2.1, however, running Flash inside Mistral Vibe yields `43.1`—only two points above Mistral Large 4 (`41`), consuming `1.8×` more tokens per task (`17.4M` vs `9.4M`), though cutting per-task spend in half (`$0.67` vs `$1.34`). Because Coding Agent scores couple the model with its default agent harness, Vibe's scaffolding accounts for part of the variance, yet teams evaluating automated repository repair should test both harnesses directly rather than extrapolating from Surge AI's preference rankings.

## Mistral 5 Flash vs DeepSeek V4.1 Flash 1214: where each model wins {#mistral-5-flash-vs-deepseek}

Comparing **Mistral 5 Flash vs DeepSeek V4.1 Flash 1214** shows a composite tie (`40.4` vs `40.6`) with opposite strengths: Flash leads physics (`CritPt v2`: `+11.5`), documents (`GDP.pdf`: `+4.2`), and non-hallucination (`+19.1`), while DeepSeek leads terminal coding (`Terminal-Bench 4.1`: `+8.6`, `Coding Agent`: `+5.9`).

| Sub-evaluation (Artificial Analysis, max effort) | Mistral 5 Flash (422B / 24B) | DeepSeek V4.1 Flash 1214 (552B / 8–16B) | Amazon Ergo (1.1T / 55B) | GLM-5.3 (744B / 40B) | Advantage (Flash vs DeepSeek) |
|---|---|---|---|---|---|
| **CritPt v2 (Hard Subset)** (physics reasoning) | **53.5** | 42.0 | 38.0 | 33.5 | Flash `+11.5` |
| **AA-Omniscience v1.1 Non-hallucination** | **54.9** | 35.8 | 77.4 | 61.1 | Flash `+19.1` |
| **GDP.pdf** (complex document reasoning) | **27.0** | 22.8 | 16.2 | 11.2 | Flash `+4.2` |
| **AA-Briefcase v1.1** (knowledge work) | **58.7** | 56.8 | 56.5 | 49.9 | Flash `+1.9` |
| **HLE-Diamond** (reasoning & knowledge) | 32.7 | **33.1** | 20.5 | 17.9 | Tie (`-0.4`) |
| **AutomationBench-AA** (SaaS workflows) | 71.4 | **73.4** | 69.0 | 62.2 | DeepSeek `+2.0` |
| **AA-Omniscience v1.1 Accuracy** | 36.7 | **38.8** | 34.0 | 32.3 | DeepSeek `+2.1` |
| **FrontierCode 2.0-AA** (Index / Coding Agent) | 24.9 / 24.7 | **28.4 / 29.5** | **28.8** / — | 21.6 / 21.3 | DeepSeek `+3.5 / +4.8` |
| **SWE-Atlas-QnA-AA** (Coding Agent v2.1) | 57.5 | **63.4** | — | 58.6 | DeepSeek `+5.9` |
| **Terminal-Bench-Science 0.1** | 22.9 | **30.5** | 19.5 | 9.5 | DeepSeek `+7.6` |
| **Terminal-Bench 4.1** (Index / Coding Agent) | 44.4 / 47.0 | **53.0 / 54.0** | 49.0 / — | 40.9 / 40.4 | DeepSeek `+8.6 / +7.0` |

That split makes routing straightforward. For terminal-heavy coding agents, shell workflows, and repository-scale debugging, [DeepSeek V4.1 Flash 1214](/tutorials/deepseek-v4-1-flash-1214-benchmarks/) remains ahead across every Coding Agent v2.1 sub-metric—even before considering that its 8B prefill / 16B decode active parameter count is smaller per token than Mistral 5 Flash's 24.1B. For long-document analysis, theoretical science, lower hallucination rates, and defensive security auditing, Mistral 5 Flash pulls ahead while occupying 24% fewer total parameters (`422.1B` vs `552B`).

### GDP.pdf and the viral Claude Opus 5.5 claim {#gdp-pdf-opus-claim}

Mistral 5 Flash scores **27.0** on `GDP.pdf`, narrowly ahead of [Claude Fable 5.2](/tutorials/claude-fable-5-2/) (`26.8`) and Qwen4 Max (`26.2`), and **behind Claude Opus 5.5 (`28.8`)**—contrary to a widely shared launch-day X post claiming Flash beat all three frontier Claude models on the benchmark.

<img src="/images/mistral-5-flash-benchmark/gdp-pdf-comparison.webp" alt="Mistral AI bar chart of GDP.pdf scores showing Mistral 5 Flash at 27.0 ahead of Claude Fable 5.2 at 26.8 and DeepSeek V4.1 Flash 1214 at 22.8 but behind Claude Opus 5.5 at 28.8" width="1660" height="1036" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*GDP.pdf document-reasoning comparison published in Mistral AI's launch post: Mistral 5 Flash (27.0) edges past Claude Fable 5.2 (26.8) and outperforms DeepSeek V4.1 Flash 1214 (22.8) by 4.2 points, while Claude Opus 5.5 remains ahead at 28.8. Source: Mistral AI (December 17, 2026).*

Mistral's own prose was careful on this point, writing that Flash *"rivals Claude Fable 5.2 on GDP.pdf"* and [Gemini 4 Neon](/tutorials/gemini-4-neon-benchmarks/) on `AA-Briefcase v1.1` (`58.8%` vs `59.6%` on Mistral's blog chart). The viral misreading conflated Fable 5.2 with Opus 5.5; on the actual chart, Opus 5.5 stays 1.8 points above Flash.

### Plotly DataAnalyticsBench independent test {#plotly-dataanalyticsbench}

In Plotly's independent **DataAnalyticsBench** evaluation (43 agentic SQL and analytics tasks over a 19.9-million-row synthetic wind-energy warehouse run inside Plotly Studio Embedded), Mistral 5 Flash passed **41 of 43 questions (Grade A)** in a single run at a total API cost of **$0.40** and a median response time of **14 seconds per question**, placing it on both the overall and outside-China open-weight cost-accuracy frontiers.

<img src="/images/mistral-5-flash-benchmark/plotly-open-weight-frontier.webp" alt="Plotly DataAnalyticsBench open-weight cost-accuracy frontier chart with Mistral 5 Flash circled at 41 of 43 tasks passed for 0.40 USD on both global and outside-China open-weight frontiers" width="1920" height="1360" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Open-weight cost-accuracy frontiers on Plotly DataAnalyticsBench (43 tasks, 19.9M-row warehouse): Mistral 5 Flash (41/43, $0.40 at OpenRouter's launch-day rate) sits on both the global and outside-China open-weight frontiers ahead of Mistral 5 Nano (38/43, $0.23) and behind Tencent Hy4 (42/43, $2.11). Source: Plotly (December 17, 2026).*

Two methodological details from Plotly's report keep that result grounded:
- **Launch-day promo pricing halves the displayed run cost.** Plotly evaluated Flash via OpenRouter on December 17, where Mistral listed preview pricing at a 50% discount (`$0.105` input / `$0.30` output per million tokens). At Mistral's standard list rates (`$0.21` / `$0.60`), the same 12.7M-token run costs roughly `$0.80`—still less than half of Tencent Hy4 (`$2.11`, `117s/question`) and Mistral Large 4 (`$1.94`, `32/43`).
- **Strong tool-error recovery, shallow drill-down on hidden anomalies.** Flash completed all 43 tasks with zero provider errors and self-corrected all 27 failed SQL tool calls (binder, parser, and type errors out of 659 total calls). It scored `20/20` on core analytics, `5/5` on ambiguous questions, `5/5` on impossible requests, `3/3` on data quality, and `5/5` on statistics traps, missing only two of five "hidden needle" questions where it stopped at broad category averages instead of drilling into site-level recurring patterns. Plotly notes that repeat runs of models on this exam can vary by up to `±3` points.

## Mistral 5 Flash pricing and cost per task vs GPT-6.2 Sol and Muse Ember 1.1 {#mistral-5-flash-pricing-cost}

Mistral prices **Mistral 5 Flash** at **$0.21 per million input tokens, $0.025 per million cached input tokens (an 88% discount), and $0.60 per million output tokens** on its own API (`$0.105 / $0.0125 / $0.30` on OpenRouter during its undated 50% launch preview), yet high reasoning verbosity (**113k output tokens per task**) pushes its Artificial Analysis Intelligence Index cost to **$0.83 per task**—nearly identical to DeepSeek V4.1 Flash 1214 (`$0.86`) and only 18% below closed `GPT-6.2 Sol` (`$1.01`).

| Model (Artificial Analysis Intelligence Index) | Score (max/xhigh) | List API price (In / Out per 1M) | Avg cost / task | Time / task | Output speed |
|---|---|---|---|---|---|
| **Muse Ember 1.1** (max) | 41 | Open-weight / hosted ultra-low tier | **`$0.08`** | — | — |
| **Mistral 5 Nano** (max) | 36 (`35.6`) | `$0.105 / $0.30` (`$0.0125` cached) | `$0.48` | — | — |
| **Mistral 5 Flash** (max) | 40 (`40.4`) | `$0.21 / $0.60` (`$0.025` cached) | `$0.83` | **7.2 min** | **259 tok/s** |
| **DeepSeek V4.1 Flash 1214** (max) | 41 (`40.6`) | Open-weight API tier | `$0.86` | — | — |
| **GPT-6.2 Sol** (max, closed) | **57** | Closed frontier tier | `$1.01` | 10.2 min | — |
| **Amazon Ergo** (open weights) | 38 (`38.0`) | Open-weight API tier | `$1.67` | — | — |
| **Qwen4 Max** (closed) | 43 | Closed tier | `$3.27` | 19.7 min | — |
| **Kimi K3.1 Pro** (open weights) | 47 (`46.5`) | Open-weight API tier | `$3.68` | 35.5 min | — |

The verbosity metric is easy to miss if you only read token price cards. Across Artificial Analysis's >150B open-weight cohort, the median model emits `82k` output tokens per Intelligence Index task; Mistral 5 Flash emits **113k** (`23.9M` input tokens per task, `0.472%` output-to-input ratio), and its lowest configurable reasoning setting is `low` rather than off (`high` is default). Because it streams at **259 tokens/second** (with a `29.95s` time to first answer token), wall-clock completion stays fast at **7.2 minutes per task** versus the `12.9`-minute peer median—faster than GPT-6.2 Sol (`10.2 min`) and almost five times quicker than Kimi K3.1 Pro (`35.5 min`).

From a pure API budget perspective, however, two alternatives bracket Mistral 5 Flash tightly:
- If you do not need self-hosting and want maximum intelligence per dollar on reasoning tasks, closed **GPT-6.2 Sol** scores **17 points higher** (`57` vs `40`) for just `$0.18` more per task (`$1.01` vs `$0.83`), because Sol uses far fewer reasoning tokens per problem.
- If you optimize strictly for ultra-low-cost agentic volume, [Muse Ember 1.1](/tutorials/muse-ember-1-1/) scores `41` at `$0.08` per Intelligence Index task—one-tenth of Flash's `$0.83` and one-sixth of Nano's `$0.48`.

Mistral 5 Flash's real pricing advantage shows up when **prompt caching** dominates (long multi-turn agent loops where cached inputs drop 88% to `$0.025/1M`), when **defensive cyber scanning** is the workload (`$0.60/task` vs Kimi's `$2.81`), or when **VPC/on-prem hosting** rules out closed APIs altogether. Plan production budgets around Mistral's `$0.21 / $0.60` list rate rather than OpenRouter's undated `$0.105 / $0.30` preview discount.

## NemoChonk Flash architecture: 92 hybrid layers, 2 GB KV cache, and vLLM setup {#nemochonk-flash-architecture}

Direct inspection of `params.json` in `mistralai/NemoChonk-Flash-422B-A24B-Preview` shows why **NemoChonk Flash** supports a **1M-token context window** (`1,048,576` max input, `256K` max output) on `8×H100`, `4×H200`, or `2×B200` GPUs: out of **92 sublayers**, only **12** use attention—and each of those 12 layers stores a single FP8 KV head (`n_kv_heads: 1`, `head_dim: 256`), holding a 262k-token context to roughly **2.0 GB** of KV and state memory (`+~0.3 GB` for the MTP draft layer).

| Architecture field (`params.json` / HF card) | Mistral 5 Flash (`NemoChonk-Flash-422B-A24B-Preview`) | Operational implication |
|---|---|---|
| **Total / active parameters** | `422.1B` total / `24.1B` active (`dim: 5632`, `vocab_size: 262,144`) | `~258 GB` download (13 safetensors shards); routed experts packed natively in **MXFP4** |
| **92-sublayer hybrid pattern** | `40` GDP linear attention (`M`) + `12` sparse MQA (`*`) + `36` MoE FFN (`E`) + `4` dense FFN (`-`) | Linear-attention layers hold fixed-size recurrent state regardless of prompt length |
| **Sparse MQA attention (`dsa`)** | `32` Q heads, **`1` KV head**, `head_dim: 256`, `topk: 2048`, NoPE, `fp8_kv_cache: true`, `fp8_indexer: true` | Only `6 KB/token` across all 12 attention layers (`~1.50 GiB` raw KV at 262k tokens before fixed GDP state and indexer keys) |
| **Mixture-of-Experts (`moe`)** | `512` routed experts (`top-10` active) + `1` shared expert, `shortcut_moe_pos1: true`, `squared_relu`, `expert_latent_dim: 1536` | High parameter sparsity (`5.7%` active per token) keeps decode throughput near `259 tok/s` |
| **Speculative decoding (`mtp`)** | `1` MTP draft layer, `depth: 3` (MoE + sparse attention, `fp8_kv_cache: false`) | Built-in 3-token Multi-Token Prediction trained from scratch |
| **Training stack** | NVIDIA DSX AI Factory, 2-phase `70/30` data curriculum, Muon optimizer (AdamW for GDP router), MXFP8 | Pretrained jointly with NVIDIA Nemotron Coalition; 3-stream `wide_residual` connections |
| **Vision encoder** | `30` layers, `16` heads, `2048` hidden size, patch `14`, max `1540px`, `spatial_merge_size: 2` | Native text + image input; text-only output |

As researcher Benjamin Marie highlighted in his launch-day memory breakdown, the sparse top-`2048` attention indexer reduces compute during attention rather than eliminating KV storage—every token's K and V still sit in memory across those 12 attention layers (`indices 5, 12, 19, 26, 33, 40, 47, 56, 63, 70, 77, 84`). What actually keeps memory small is the combination of **Multi-Query Attention (`n_kv_heads: 1`)**, **FP8 KV cache quantization**, and pushing 40 sequence-mixing layers onto **GDP linear attention** (`40` QK heads × `128`, `40` V heads × `64`, Mamba-2 output gating, three Householder transforms). That follows a broader Mistral hardware-efficiency push also visible in its smaller specialized releases like [Crashtral](/tutorials/crashtral-benchmarks/).

**Day-one self-hosting constraints to factor in:**
- **Custom vLLM fork required.** Upstream vLLM and `llama.cpp` do not yet ship full production kernels for NemoChonk's hybrid GDP + sparse-MQA + MXFP4 stack (`llama.cpp` support was still in draft on launch day). Mistral recommends cloning `github.com/mistral/Mistral5-NemoChonk-Preview`, building from source on Blackwell GPUs (`TORCH_CUDA_ARCH_LIST="10.0;10.3"`) to enable SM100 FlashMLA sparse-MQA kernels, or installing precompiled wheels on Hopper. Mistral explicitly flags the fork as a reference implementation (*"this is not max brrrr"*).
- **Recommended serving flags and sampling.** Quantization auto-detects from the checkpoint; pass `temperature=1.0`, `top_p=1.0`, `min_p=0.005`, and explicit `reasoning_effort` (`low`, `high`, or `max`):

```bash
vllm serve mistralai/NemoChonk-Flash-422B-A24B-Preview \
  --tokenizer-mode mistral \
  --config-format mistral \
  --speculative-config '{"method": "mtp", "num_speculative_tokens": 3}' \
  --reasoning-parser mistral \
  --tool-call-parser mistral \
  --enable-auto-tool-choice \
  --tensor-parallel-size 4 \
  --max-model-len 1048576
```
- **Workstation sizing (Flash vs Nano).** At `258 GB` of weights, local single-machine inference for Flash requires a `512 GB` unified-memory Mac Studio or multi-GPU server (`8×H100`, `4×H200`, `2×B200`, or `2×B300`). Teams targeting single-GPU or 64–128 GB workstation deployment should step down to **Mistral 5 Nano** (`95.2B` total / `6.7B` active, `~63 GB` checkpoint, `~1.3 GB` KV/state at 262k context, single H100/H200).

## Mistral 5 Ecosystem Open-Weight License: the $1B revenue and MaaS limits {#mistral-5-license-limits}

The **Mistral 5 Ecosystem Open-Weight License** (`LICENSE.md` in the Hugging Face repo) is a modified MIT license with no acceptable-use policy, allowing free commercial use, fine-tuning, and redistribution—**unless** your organization operates a Model-as-a-Service business or exceeds **$1 billion in gross aggregate revenue** across any consecutive 12-month window.

Reading Sections 2 and 3 of `LICENSE.md` verbatim clarifies three points that came up immediately in Hacker News enterprise procurement discussions:

1. **The $1B threshold measures gross revenue across all affiliates, not profit.** Section 2(ii) triggers whenever *"the aggregate revenue of the Licensee and its affiliates exceeds 1 billion US dollars (or the equivalent in other currencies) in total over any consecutive 12 months."* Once triggered, you need a separate commercial agreement with Mistral *"before using the Model or its derivative works for any purpose"*—even for internal, non-revenue-generating workloads such as CI security scanning.
2. **MaaS is restricted, while embedded product features are carved out.** Section 2(i) blocks unapproved *"Model as a Service"* offerings—giving third parties inference or post-training access via API or hosted endpoints where they exercise *"meaningful control over the inputs, parameters, or training data."* The license explicitly carves out `(a)` end-user products where model capabilities are solely embedded inside specific features or harnesses, and `(b)` mere relaying of requests to models hosted by others.
3. **Internal benchmarking and Mistral's hosted API are exempt.** Section 3 exempts temporary internal testing, evaluation, or benchmarking (provided third parties get no access) and any usage consumed through Mistral's official hosted products under their platform terms.

For startups, mid-sized engineering teams, and researchers under the $1B line, the license works like MIT in practice—with the caveat that weights are open-weight rather than OSI open-source because training datasets are not published. For Fortune 500 enterprises or multi-tenant cloud inference providers, legal sign-off with Mistral is mandatory before deploying self-hosted checkpoints in production.

In practice, **Mistral 5 Flash** fits teams under the $1B revenue threshold that need self-hosted European open weights for defensive security triage (`65.0` Cyber Index), long-document or physics reasoning (`27.0` GDP.pdf, `53.5` CritPt v2), or low-cost SQL analytics (`41/43` on Plotly DataAnalyticsBench). Teams prioritizing automated terminal and repository coding agents still get higher scores from [DeepSeek V4.1 Flash 1214](/tutorials/deepseek-v4-1-flash-1214-benchmarks/), while API-only buyers should compare closed `GPT-6.2 Sol` (`$1.01/task`) and [Muse Ember 1.1](/tutorials/muse-ember-1-1/) (`$0.08/task`) before locking in spend. Ongoing open- and closed-model audits are indexed on [AgentsPulse Frontier Research](/).

## References {#references}

1. Mistral AI. *Mistral 5. Nano and Flash* (official announcement, benchmark charts, and pricing). December 17, 2026. [https://mistral.ai/news/mistral-5/](https://mistral.ai/news/mistral-5/)
2. Mistral AI. *mistralai/NemoChonk-Flash-422B-A24B-Preview* (Hugging Face model card, `params.json`, and `LICENSE.md`). December 17, 2026. [https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)
3. Artificial Analysis. *Mistral 5 Flash scores 40 on the Intelligence Index, the leading open weights model developed outside China*. December 17, 2026. [https://artificialanalysis.ai/articles/mistral-5-flash-and-nano](https://artificialanalysis.ai/articles/mistral-5-flash-and-nano)
4. Artificial Analysis. *Mistral 5 Flash: Intelligence, Performance & Price Analysis* (model benchmark, speed, verbosity, and cost-per-task metrics). December 17, 2026. [https://artificialanalysis.ai/models/mistral-5-0-flash](https://artificialanalysis.ai/models/mistral-5-0-flash)
5. Plotly. *Mistral 5 Flash Benchmark Results for Data Analysis* (DataAnalyticsBench independent 43-task evaluation). December 17, 2026. [https://plotly.com/blog/mistral-5-flash-plotly-data-analytics-bench/](https://plotly.com/blog/mistral-5-flash-plotly-data-analytics-bench/)
