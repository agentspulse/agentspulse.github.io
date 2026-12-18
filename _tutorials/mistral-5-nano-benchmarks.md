---
layout: article-sky
article_variant: research-review
lang: en
title: "Mistral 5 Nano Benchmarks: AA v5.1, VulnPR-100, and DGX Spark E32"
seo_title: "Mistral 5 Nano Benchmarks: Scores, Cost & Single-GPU Speed"
description: "Mistral 5 Nano benchmarks: AA v5.0.2 vs v5.1 (35.7 to 33), Cyber 64.4, VulnPR-100 (44/100, $7.58), Plotly 38/43, and 71.5 tok/s DGX Spark E32."
keywords: "mistral 5 nano benchmarks, nemochonk nano 95b a7b, mistral 5 nano size, mistral 5 nano gguf, mistral 5 nano and flash"
tags: [mistral, nvidia, open-weights, benchmarks, local-llm]
categories: [frontier-research]
permalink: /tutorials/mistral-5-nano-benchmarks/
thumbnail: "/images/mistral-5-nano-benchmarks/cover.png"
og_image: "/images/mistral-5-nano-benchmarks/cover.png"
date: 2026-12-18
last_modified_at: 2026-12-18
author_name: "AgentsPulse Editorial Team"
cover_alt: "Mistral Docs official model card graphic for Mistral 5 Nano showing a pixel-art black cat on a cream grid"
cover_width: 1200
cover_height: 630
zoomable_images: true
review_eyebrow: "Benchmark, architecture & single-GPU audit"
research_scope: "Mistral AI launch post & docs (Dec 17, 2026) · Hugging Face model card, params.json, and LICENSE.md for mistralai/NemoChonk-Nano-95B-A7B-Preview · Artificial Analysis Intelligence Index v5.0.2 and live v5.1 update, Coding Agent v2.1, and Cyber Index v1 (checked Dec 18, 2026) · BugBunny.ai VulnPR-100 (Dec 17–18, 2026) · Plotly DataAnalyticsBench (Dec 17, 2026) · tonyd2wild DGX Spark E32 repository & @niklaslenz_ai independent replication (Dec 17–18, 2026)"
scope_note: "We did not run private GPU benchmarks against the 63.3 GB checkpoint. Independent cloud evaluations come from Artificial Analysis (launch v5.0.2 and live v5.1 pages), BugBunny.ai's VulnPR-100 leaderboard, and Plotly's single-run DataAnalyticsBench exam. Local DGX Spark throughput and accuracy figures come from tonyd2wild's open evaluation logs and @niklaslenz_ai's December 18 independent replication; vendor-run coding rubrics are labeled explicitly."
dek: "Mistral 5 Nano (95.2B total, 6.7B active) matches 2.8T Kimi K3.1 Pro on the AA Cyber Index (64.4 at $0.36/task), finds 44/100 pull-request vulnerabilities for $7.58 on BugBunny VulnPR-100, and runs at 71.5 tok/s on one DGX Spark with the community E32 INT4/MXFP8 recipe—yet Artificial Analysis's v5.1 rescoring drops its Intelligence Index from 35.7 to 33 at 134k output tokens per task, Coding Agent sits at 31.1, and stock llama.cpp does not load its 72-sublayer hybrid weights."
key_takeaways:
  - "Artificial Analysis updated its Intelligence Index from v5.0.2 to v5.1 within 24 hours of launch: Mistral 5 Nano (max effort) launched at 35.7 ($0.48/task, 115k output tokens) and rescored to 33 ($0.56/task, 134k output tokens, 6.2 min/task) under v5.1—still #1 among 40B–150B open-weight models."
  - "Defensive cybersecurity and low hallucination are Nano's clearest advantages: 64.4 on AA Cyber Index v1 ($0.36/task vs Kimi K3.1 Pro's 64 at $2.81/task), 82.4% AA-Omniscience non-hallucination, and 44/100 vulnerabilities found for $7.58 ($0.17/finding) in BugBunny's independent VulnPR-100 benchmark."
  - "Two weak spots limit drop-in replacement: AA Coding Agent Index v2.1 in Mistral Vibe lands at 31.1 (trailing 320B GLM-5.3-Flash at 36.8 and Mistral 5 Flash at 43.1), and AA-Omniscience closed-book accuracy sits at 19.7%."
  - "Direct inspection of params.json confirms 72 sublayers—32 GDP linear-attention layers, 8 single-KV-head FP8 sparse-MQA layers, 28 MXFP4 512-expert MoE layers, and 4 dense FFN layers—allowing a 5.06M–5.42M token KV pool on a single 128 GB DGX Spark."
  - "Stock BF16 trunk weights cap DGX Spark decode at 17.5–29.3 tok/s (8.21 GB/tok), whereas the community E32 load-time INT4-g32/MXFP8 recipe cuts reads to 3.87 GB/tok and reaches 71.5 tok/s (independently replicated at 71.1 tok/s, 46.8 tok/s in thinking-mode code, and 46.1 tok/s at 128K context)."
article_toc:
  - id: "mistral-5-nano-benchmarks"
    label: "AA v5.0.2 vs v5.1 & Coding"
  - id: "mistral-5-nano-cyber-benchmarks"
    label: "Cyber & VulnPR-100"
  - id: "mistral-5-nano-data-analytics-pricing"
    label: "Plotly Analytics & API Cost"
  - id: "nemochonk-nano-architecture"
    label: "72-Sublayer Architecture"
  - id: "mistral-5-nano-local-benchmarks"
    label: "DGX Spark E32 & GGUF"
  - id: "mistral-5-nano-license"
    label: "$1B & MaaS License"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/mistral-5-flash-benchmark/"
    title: "Mistral 5 Flash Benchmark: Cost per Task, vs DeepSeek V4.1, and $1B License"
    description: "Audit of Nano's 422B sibling (40.4 AA Intelligence v5.0.2, 43.1 Coding Agent, 65.0 Cyber, $0.83/task)."
  - url: "/tutorials/best-open-weight-models/"
    title: "Best Open Weight Models (Dec 2026): Lag, Benchmarks & TCO"
    description: "Cross-lab open-weight rankings, cost per task, and self-hosting economics."
  - url: "/tutorials/qwen-4-35b-a3b-benchmarks/"
    title: "Qwen 4 35B A3B Benchmarks, Architecture, and Local GGUF Limits"
    description: "Smaller 35B/3B active open-weight MoE rival (24.7 AA Intelligence v5.0.2) that fits consumer RAM."
---

Independent **Mistral 5 Nano benchmarks** published across December 17–18, 2026 show a sharply specialized 95.2B-parameter model (`6.7B` active per token, Hugging Face ID `mistralai/NemoChonk-Nano-95B-A7B-Preview`) jointly pretrained by Mistral AI and NVIDIA through the Nemotron Coalition. On defensive security, Nano scores **64.4** on the Artificial Analysis Cyber Index (`$0.36/task`), matching 2.8T [Kimi K3.1 Pro](/tutorials/kimi-k3-1-pro/) at roughly one-eighth the cost and beating its own 422B sibling on two of three cyber sub-tests. On agentic data analytics, it passes **38 of 43** Plotly DataAnalyticsBench tasks for `$0.23`. Yet on general reasoning and coding agents, independent runs expose real trade-offs: Artificial Analysis's December 18 v5.1 rescoring drops Nano from `35.7` to `33` while generating `134k` output tokens per task (`6.2 min/task`, `$0.56/task`), and Coding Agent Index v2.1 lands at `31.1`.

Inspecting the raw Hugging Face `params.json`, `LICENSE.md`, OpenRouter preview billing, and community single-GPU logs fills in four engineering details missing from the launch blog. First, OpenRouter's launch pricing (`$0.0525` input / `$0.15` output per million tokens) is half Mistral's published list rate (`$0.105 / $0.30`), which explains why independent Plotly and BugBunny task bills look cheaper than Artificial Analysis's list-price math. Second, only 8 of Nano's 72 sublayers hold a per-token KV cache (single-head FP8 sparse attention), enabling multi-million-token KV pools at full `1,048,576`-token context. Third, stock BF16 trunk weights throttle a 128 GB NVIDIA DGX Spark to `17.5–29.3 tok/s`, whereas the community `E32` load-time quantization recipe lifts single-user throughput to `71.5 tok/s` (`71.1 tok/s` independently replicated). Fourth, the modified MIT license requires a commercial agreement for Model-as-a-Service operators and organizations above `$1 billion` in 12-month revenue.

## Mistral 5 Nano benchmarks: Intelligence Index v5.0.2 vs v5.1 and Coding Agent {#mistral-5-nano-benchmarks}

Across Artificial Analysis's independent suites at maximum reasoning effort, **Mistral 5 Nano benchmarks** rank #1 among 40B–150B open-weight models under both Intelligence Index v5.0.2 (**35.7**, rounded `36`) and the December 18 v5.1 revision (**33**, against a class median of `23`), while trailing larger open-weight peers on Coding Agent Index v2.1 (**31.1** in Mistral Vibe).

Readers comparing launch-day announcements against the live Artificial Analysis leaderboard will notice two different numbers because Artificial Analysis upgraded Intelligence Index from v5.0.2 (10 evaluations, shown on Mistral's Hugging Face model card) to v5.1 (9 evaluations, replacing `CritPt v2` with `FrontierPhysics` and updating `GDP.pdf` to v1.1). Both suites keep the same ranking order—[Mistral 5 Flash](/tutorials/mistral-5-flash-benchmark/) moved from `40.4` to `37`, Kimi K3.1 Pro from `46.5` to `43`, and Claude Fable 5.2 from `65` to `62`—so comparing models requires matching the index version.

| Evaluation suite (Artificial Analysis, max effort) | Mistral 5 Nano (95.2B / 6.7B) | Mistral 5 Flash (422.1B / 24.1B) | Inkling 2 Small (594B / 17B) | Qwen3.8-Flash-Next (125B / 6B) | Qwen4 35B A3B (35B / 3B) |
|---|---|---|---|---|---|
| **AA Intelligence Index v5.0.2** (launch, 10 evals) | **35.7** (`36`) | **40.4** (`40`) | 30.7 | 28.2 | 24.7 |
| **AA Intelligence Index v5.1** (live Dec 18, 9 evals) | **33** | **37** | — | — | — |
| **AutomationBench-AA** (SaaS workflows) | **70.2** | **71.4** | 45.6 | 55.9 | 57.9 |
| **AA-Briefcase v1.1** (knowledge work) | **54.6** | **58.7** | 51.4 | 53.2 | 49.4 |
| **CritPt v2 Hard** (physics reasoning) | **40.0** | **53.5** | 35.0 | 24.5 | 13.5 |
| **GDP.pdf** (document reasoning) | 23.6 | **27.0** | **25.2** | 15.6 | 15.6 |
| **FrontierCode 2.0-AA** (Intelligence Index) | **28.2** | 24.9 | 25.4 | 27.1 | 16.1 |
| **Terminal-Bench 4.1** (Intelligence Index) | **32.8** | **44.4** | 13.6 | 24.2 | 21.2 |
| **Terminal-Bench-Science 0.1** | **18.1** | **22.9** | 5.7 | 7.1 | 5.2 |
| **HLE-Diamond** (reasoning & knowledge) | 24.6 | **32.7** | **28.7** | 16.3 | 11.1 |
| **AA-Omniscience v1.1 Accuracy** | 19.7 | **36.7** | **33.8** | 23.5 | 18.9 |
| **AA-Omniscience v1.1 Non-hallucination** | **82.4** | 54.9 | 73.3 | 53.2 | 79.6 |
| **AA Coding Agent Index v2.1** (Mistral Vibe) | 31.1 | **43.1** | — | — | — |

*Note: Parameter counts follow each lab's published figures; Mistral's model card notes that [Qwen4 35B A3B](/tutorials/qwen-4-35b-a3b-benchmarks/)'s 35B excludes its 20B n-gram embedding and 2B MTP head, and Qwen3.8-Flash-Next's 125B excludes its 51B n-gram embedding and 4B MTP head. Mistral's blog chart prints Nano's v5.0.2 total as `35.6` while the Hugging Face model card prints `35.7`.*

Three operational patterns emerge from the sub-scores:

- **Agentic SaaS execution and abstention beat far larger models.** Nano scores **70.2** on `AutomationBench-AA`, within 1.2 points of Mistral 5 Flash (`71.4`) and ahead of Claude Opus 5.5 (`69.5`), GLM-5.4 (`69.4`), Amazon Ergo (`69.0`), and Grok 4.7 (`65.6`). On `AA-Omniscience v1.1`, Nano posts an **82.4%** non-hallucination rate—27.5 points higher than Flash (`54.9%`) and higher than [Inkling 2 Small](/tutorials/inkling-2-small/) (`73.3%`). The flip side is low closed-book recall: Nano's `AA-Omniscience` accuracy is **19.7%**, which makes it reliable when grounded in tools, documents, or SQL results, and weak as a standalone trivia store.

<img src="/images/mistral-5-nano-benchmarks/automationbench-aa.webp" alt="Mistral AI bar chart of AutomationBench-AA scores showing Mistral 5 Nano at 70.2 percent ahead of Claude Opus 5.5 at 69.5 percent, GLM-5.4 at 69.4 percent, Amazon Ergo at 69.0 percent, and Mistral Large 4 at 57.8 percent" width="2400" height="1498" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*AutomationBench-AA agentic SaaS workflow results published by Mistral AI (December 17, 2026): Mistral 5 Nano reaches 70.2%, trailing Mistral 5 Flash (71.4%) by 1.2 points and outscoring Mistral Large 4 (57.8%) by 12.4 points.*

- **Coding Agent Index v2.1 exposes a wide gap behind Flash and larger MoE rivals.** Running inside Mistral Vibe at `max` effort, Nano scores **31.1** (`Terminal-Bench 4.1`: `25.8`, `SWE-Atlas-QnA-AA`: `48.4`, `FrontierCode 2.0`: `19.2`), trailing 320B `GLM-5.3-Flash` (`36.8`, tested in the same Vibe harness) by 5.7 points, Mistral 5 Flash (`43.1`) by 12.0 points, and [DeepSeek V4.1 Flash 1214](/tutorials/deepseek-v4-1-flash-1214-benchmarks/) (`49.0` in DeepSeek Harness) by 17.9 points. Mistral's launch post reports much stronger internal coding numbers—**66.7%** on a private 301-task multi-turn rubric (ahead of DeepSeek 1214's `59.3%`), **68.8%** on an internal 100-task frontend benchmark (near Claude Haiku 5.5's `69.7%`), and higher pass@1 than Mistral Large 4 (`60%`) on 200 held-out Mistral monorepo PRs at over `15×` the speed. Those internal evaluations are useful context, yet independent terminal benchmarks show Nano should be routed to scoped tool workflows rather than autonomous multi-file repository debugging.
- **High reasoning verbosity slows wall-clock completion.** Despite fast token streaming (`360 tok/s` on v5.1, `363 tok/s` on v5.0.2), Nano generates **134k output tokens per task** under v5.1 (`115k` under v5.0.2), pushing average task time to **6.2 minutes** (`5.3 minutes` on v5.0.2) with a `19.83s` time to first answer token. Artificial Analysis explicitly characterizes Nano as *"notably slow per task and very verbose"* relative to its 40B–150B peer median (`5.7 minutes` and `122k` tokens).

## Mistral 5 Nano cybersecurity benchmarks: AA Cyber Index and VulnPR-100 {#mistral-5-nano-cyber-benchmarks}

On defensive security evaluations, **Mistral 5 Nano** achieves **64.4** on the preliminary Artificial Analysis Cyber Index v1 at **$0.36 per task**—tying 2.8T Kimi K3.1 Pro (`64` at `$2.81/task`) and beating 422B Mistral 5 Flash on two of the three component tests—while finding **44 of 100** pull-request vulnerabilities for **$7.58** (`$0.17/finding`) in BugBunny.ai's independent VulnPR-100 benchmark.

| Defensive cybersecurity evaluation | Mistral 5 Nano (95.2B / 6.7B) | Mistral 5 Flash (422.1B / 24.1B) | Kimi K3.1 Pro (2.8T / 104B) | GLM-5.3-Flash (320B / 18B) | DeepSeek V4.1 Flash 1214 (552B) |
|---|---|---|---|---|---|
| **AA Cyber Index v1** (preliminary total) | **64.4** (`64`) | **65.0** (`65`) | 64 | 49.9 | 56.8 (`1017`*) |
| **CWE-Bench-AA** (find & patch weaknesses) | **68.3** | 67.5 | 61% | 55.8 | — |
| **CyberGym-E2E-AA** (memory-safety repro/patch) | **83.2** | 82.4 | **95%** | 74.0 | — |
| **DeepsecBench-AA (F2)** (scanner triage) | 41.6 | **45.2** | 37% | 19.9 | — |
| **AA Cyber Index cost / task** | **`$0.36`** | `$0.60` | `$2.81` | — | — |
| **BugBunny VulnPR-100** (findings / 100 PRs) | **44/100** | 47/100 | 47/100 | 34/100 | **57/100** |
| **VulnPR-100 review cost** (OpenRouter launch pricing) | **`$7.58`** (`$0.17`/vuln) | `$9.71` (`$0.21`/vuln) | `$124.69` | `$4.21` | `$9.35` (`$0.16`/vuln) |

*Note: Artificial Analysis's launch-day Cyber Index listed DeepSeek V4.1 Flash `1017` (`56.8`), whereas BugBunny.ai's December 17 VulnPR-100 leaderboard tested both the original DeepSeek V4.1 Flash (`44/100`, `$12.79`) and the newer `1214` checkpoint (`57/100`, `$9.35`). VulnPR-100 excludes judge costs and scores policy refusals and 60-minute timeouts as zero.*

<img src="/images/mistral-5-nano-benchmarks/vulnpr-100-leaderboard.jpg" alt="BugBunny.ai VulnPR-100 model leaderboard dated 17 Dec 2026 showing Mistral 5 Nano at 44 of 100 vulnerabilities found for 7.58 USD alongside Mistral 5 Flash at 47 of 100 for 9.71 USD and DeepSeek V4.1 Flash 1214 at 57 of 100 for 9.35 USD" width="2048" height="1152" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*BugBunny.ai VulnPR-100 leaderboard (December 17, 2026, maximum reasoning, one hour per PR): Mistral 5 Nano finds 44/100 vulnerabilities for $7.58 ($0.17 per finding), matching the original DeepSeek V4.1 Flash (44/100 for $12.79) at 41% lower cost while trailing DeepSeek V4.1 Flash 1214 (57/100 for $9.35) and Claude Opus 5.5 (68/100 for $312.29). Source: [BugBunny.ai (`@Zaddyzaddy`)](https://x.com/Zaddyzaddy/status/2133710256974778784).*

Two boundaries matter for security teams deploying Nano in CI/CD or air-gapped VPCs:

1. **High refusal rates protect defense but affect gray-area security prompts.** Mistral reports an **81.8%** malicious-request refusal rate on `CyberSecEval 4` (versus `66.2%` for Kimi K3.1 Pro and `54.5%` for DeepSeek V4.1 Flash 1214) and `97.7%–100%` refusal rates across `StrongREJECT`, `JailbreakBench`, and `AgentHarm` cyber subsets. Because VulnPR-100 counts policy refusals as zero, Nano's `44/100` recall holds up well on code-review triage, while its model card explicitly notes that Nano is weaker on offensive security. Vetted penetration-testing teams must apply through Mistral's KYC-gated Cyber Program—a split parallel to Google's gated security access covered in [our Gemini Titanium benchmark audit](/tutorials/gemini-titanium-benchmarks/).
2. **DeepSeek 1214 still leads raw PR vulnerability recall per dollar on API.** While Nano beats Kimi K3.1 Pro (`$124.69` for `47/100`) and GLM-5.4 (`$102.86` for `47/100`) by more than 13× on review spend, DeepSeek V4.1 Flash 1214 caught `57/100` for `$9.35` (`$0.16`/finding). Nano's structural edge is **single-GPU self-hosting** (`63.3 GB` vs DeepSeek's `552B` cluster footprint) for enterprises whose source code cannot leave an internal network.

## Mistral 5 Nano and Flash on Plotly DataAnalyticsBench and API pricing {#mistral-5-nano-data-analytics-pricing}

On Plotly's independent 43-question **DataAnalyticsBench** SQL exam, **Mistral 5 Nano** passes **38/43 (Grade B+)** for **$0.23** (`15s` median per question), beating Mistral Large 4 (`32/43`, `$1.94`, `22s`) by six questions at roughly one-eighth the cost while sitting three questions behind **Mistral 5 Flash** (`41/43`, Grade A, `$0.40`).

Running inside Plotly Studio Embedded over a 19.9-million-row synthetic wind-energy warehouse, Nano completed all 43 questions in 35 minutes across 288 model calls (`15.8M` total tokens, `93%` cache hit rate) and recovered from all 45 failed SQL tool calls out of 681 invocations without a provider error. It posted perfect scores on ambiguous prompts (`5/5`), impossible requests (`5/5`), and data-quality checks (`3/3`), caught `4/5` statistics traps, and uncovered `3/5` hidden patterns—the highest needle count in Plotly's five-model comparison table—while losing two points on straightforward analytics queries (`18/20`) due to a dropped filter and a rounded-median explanation. Because Plotly runs each model once and notes up to ±3-point variance on repeat runs, a one- to two-point gap is effectively a tie.

| Model (Plotly DataAnalyticsBench, single run) | Score (Grade) | Analytics (20) | Ambiguous / Impossible / DQ | Hidden Needles (5) | Full Run Cost | Median Time / Question |
|---|---|---|---|---|---|---|
| **Mistral 5 Nano** (95.2B / 6.7B) | **38/43 (B+)** | 18/20 | **5/5 · 5/5 · 3/3** | **3/5** | `$0.23` | **15 s** |
| **Mistral 5 Flash** (422.1B / 24.1B) | **41/43 (A)** | — | — | — | `$0.40` | **14 s** |
| **Mistral Large 4** | 32/43 (C) | 18/20 | 3/5 · 5/5 · 1/3 | 2/5 | `$1.94` | 22 s |
| **Tencent Hy4 Flash** (open weights) | **39/43 (A-)** | **20/20** | 5/5 · 5/5 · 3/3 | 2/5 | **`$0.13`** | 29 s |
| **GPT-6 Luna** (closed) | 38/43 (B+) | **20/20** | 5/5 · 5/5 · 3/3 | 2/5 | **`$0.13`** | 18 s |
| **Qwen 3.8 27B** (open weights) | 38/43 (B+) | 19/20 | 5/5 · 5/5 · 3/3 | 2/5 | `$1.71` | 53 s |

<img src="/images/mistral-5-nano-benchmarks/plotly-open-weight-frontier.webp" alt="Plotly DataAnalyticsBench open-weight cost-accuracy frontier chart with Mistral 5 Nano circled at 38 of 43 tasks passed for 0.23 USD on the outside-China open-weight frontier" width="1920" height="1360" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Plotly DataAnalyticsBench open-weight cost-accuracy frontier (December 17, 2026): Mistral 5 Nano (38/43 for $0.23) joins the outside-China open-weight frontier ahead of Inkling 2 Small and Amazon Ergo, while Tencent Hy4 Flash (39/43 for $0.13) holds the overall open-weight frontier. Source: Plotly.*

Comparing API bills across evaluations uncovers a pricing split that teams budgeting preview workloads need to verify before locking estimates:

- **Mistral list price vs OpenRouter preview price:** Mistral's launch post lists Nano at **$0.105** input, **$0.0125** cached input (`88%` cache discount), and **$0.30** output per million tokens (Artificial Analysis displays `$0.10 / $0.30` and computes **$0.48/task** on v5.0.2 and **$0.56/task** on v5.1). On OpenRouter during December 17–18, however, Mistral's hosted preview endpoint billed at exactly half that rate: **$0.0525** input, **$0.00625** cached input, and **$0.15** output per million tokens—which is the pricing basis behind both Plotly's `$0.23` run and BugBunny's `$7.58` VulnPR-100 run.
- **Why Flash vs Nano API math is tighter than 2:1:** On list pricing, Nano's per-token rate is half of Flash (`$0.21 / $0.60`), yet Nano emits slightly more reasoning tokens per Intelligence Index task (`115k` vs Flash's `113k` on v5.0.2; `134k` on v5.1), bringing its per-task API spend (`$0.48–$0.56`) to roughly 58%–67% of Flash's `$0.83`. And because `reasoning_effort: "none"` returns HTTP `400` on Mistral's tokenizer path (only `low`, `high`, and `max` are valid), teams cannot turn reasoning off for simple classification calls—only step down to `low`. On overall open-weight cost-accuracy frontiers, [Tencent Hy4](/tutorials/tencent-hy4/) Flash (`$0.13` for `39/43`) and [Qwen 3.8 27B](/tutorials/qwen-3-8-27b/) (fits 64 GB machines) remain direct alternatives depending on whether self-hosting geography or raw API price governs procurement.

## NemoChonk Nano 95B A7B architecture and Mistral 5 Nano size in params.json {#nemochonk-nano-architecture}

Direct inspection of `params.json` in `mistralai/NemoChonk-Nano-95B-A7B-Preview` shows that **Mistral 5 Nano size** is **63.3 GB** on disk (`95.2B` total parameters, `6.7B` active) across **72 hybrid sublayers** where only **8 layers** maintain a per-token KV cache, keeping `1,048,576`-token context memory tiny enough for a single GPU.

| Component (`params.json` verified) | Mistral 5 Nano (`95.2B / 6.7B`) | Mistral 5 Flash (`422.1B / 24.1B`) | Practical serving impact |
|---|---|---|---|
| **Checkpoint on disk** | **63.3 GB** (4 safetensors shards + 33.5 MB `tekken.json`) | 258 GB | Nano fits one 80 GB H100 or 128 GB unified-memory box; exceeds 64 GB systems |
| **Total sublayers (`n_layers`)** | **72** (`dim=3072`, `hidden_dim=12288`) | 92 | Exact Nano pattern: `32` GDP + `8` Sparse MQA + `28` MoE + `4` dense FFN |
| **Linear attention (GDP)** | **32 layers** (`24` QK/V heads, `3` Householder, Mamba2 gate) | 40 layers | Fixed-size recurrent state per request; zero per-token KV growth |
| **Sparse MQA ("DSA") attention** | **8 layers** (`16` heads, **`1` KV head**, `NoPE`, `topk=2048`, FP8 KV/indexer) | 12 layers | Sole per-token KV cache holders; single KV head in FP8 enables 1M context |
| **Mixture of Experts (`moe`)** | **28 layers**, **512** routed experts (`top-10`) + 1 shared, `latent_dim=768`, **MXFP4** | 36 layers, 512 experts | Routed experts ship packed in MXFP4; latent projections stay BF16 on disk |
| **Dense FFN & residuals** | **4 dense FFN** (`squared_relu` clamped 16.0) + **3 wide residual streams** | 4 dense FFN | Wide residual streams (`num_residuals=3`) break stock llama.cpp loaders |
| **Speculative decoding (MTP)** | **1 MoE MTP layer** (`depth=3`, DSA `topk=2048`) | 1 MTP layer (`depth=3`) | Built-in 3-token drafting yields `2.32–2.40` acceptance length in vLLM |
| **Multimodal & vocab** | 30-layer vision encoder (`1540px`, patch 14), **262,144** vocab (`n4-v6`), 256K max out | Same vision/vocab family | Supports text + image input, text output across 49 languages |

Mistral and NVIDIA pretrained Nano from scratch on the NVIDIA DSX AI Factory Platform using Megatron, a two-phase 70/30 data curriculum, MXFP8 pretraining precision, and the Muon optimizer (with AdamW for the router). Two architectural details explain its local behavior immediately:

1. **Why 1M context barely dents VRAM:** Thirty-two `GDP` (Gated DeltaProduct) layers maintain fixed recurrent state per request regardless of prompt length, leaving only the 8 Sparse MQA layers (plus the single MTP draft layer) with a per-token cache—each using a single KV head stored in FP8 (`fp8_ds_mla`). On a 128 GB DGX Spark at `gpu_memory_utilization=0.75`, that leaves room for a **5.06M–5.42M token KV pool**—more than 5× a single full 1M-token sequence.
2. **Why the 63.3 GB checkpoint is still bandwidth-heavy at decode:** Although `PackMxfp4RoutedExperts: true` packs the 512 routed experts into 4-bit MXFP4, the 32 GDP projections, MoE latent `down/up` projections, and the `262,144 × 3,072` `lm_head` ship in unquantized **BF16**. Reading those BF16 tensors dominates per-token memory traffic (`8.21 GB/tok` stock) on memory-bandwidth-limited desktop accelerators.

## Mistral 5 Nano GGUF, DGX Spark E32 throughput, and local hardware limits {#mistral-5-nano-local-benchmarks}

Mistral's model card lists **1× H100 or 1× H200** via its custom vLLM fork (`mistral/Mistral5-NemoChonk-Preview`), while **stock llama.cpp, Ollama, and LM Studio did not natively load the hybrid GDP/SparseMQA/wide-residual architecture on launch day**—making community **Mistral 5 Nano GGUF** forks (`28.8–101 GB`) and the open-source **DGX Spark `E32`** vLLM recipe the fastest verified paths for single-machine serving.

On a single 128 GB NVIDIA DGX Spark (`GB10`, `sm_121`—which lacks the `tcgen05` instructions required by Mistral's datacenter Blackwell MoE kernel), community engineer `tonyd2wild` routed GB10 through the Hopper path with Humming SM12x kernels and benchmarked six load-time configurations at full `1,048,576`-token context (`24` prompts, `reasoning_effort: low`, `temp 0`, `MTP 3`). Quantizing the BF16 GDP projections, dense FFNs, shared experts, MTP linears, and `lm_head` to MSE-clipped asymmetric INT4 (`g32`) while keeping SparseMQA attention and MoE latent projections in 8-bit MXFP8 (`VARIANT=E32`) more than doubles single-user decode speed while preserving accuracy:

| DGX Spark (128 GB GB10) configuration (`tonyd2wild` & replication) | Loaded Weights (MTP 3) | Bytes Read / Token | 1-User Decode (MTP 3 / No MTP) | 4-User Aggregate (MTP 3) | Cold Prefill (32.7K) | Quality Verification |
|---|---|---|---|---|---|---|
| **Stock checkpoint** (BF16 + CUTLASS MXFP8) | `59.8 GiB` | `8.21 GB` | `29.3 / 17.5 tok/s` | `51.2 tok/s` | `2,570 tok/s` | GSM8K-300 `291/300 (97.0%)`, 17/17 checks |
| **Variant B** (8-bit MXFP8 GDP + latent + `lm_head`) | `58.8 GiB` | `5.41 GB` | `52.0 / 36.6 tok/s` | `74.9 tok/s` | — | GSM8K-300 `293/300 (97.7%)`, Top-1 `0.9653`, 527K needle PASS |
| **Variant E32** (INT4-g32 trunk + MXFP8 SparseMQA/latent + fused MTP) | **`55.63 GiB`** | **`3.87 GB`** | **`71.5 / 52.3 tok/s`** | **`90.8 tok/s`** (`220` at 16u) | **`3,341 tok/s`** | GSM8K-300 **`294/300 (98.0%)`**, Top-1 `0.9453`, mean KL `0.02775`, **1M needle PASS** |
| **Independent replication** (`@niklaslenz_ai`, Dec 18, thinking mode `temp 1.0`) | 1× DGX Spark | — | **`71.1 tok/s`** (author bench); **`46.8`** code / **`49.5`** prose (vs `19.0 / 21.8` stock) | — | `2,732 tok/s` (at 128K ctx) | `143/180` vs `146/180` stock (within sampling noise); **`46.1 tok/s`** code at 128K ctx |

<img src="/images/mistral-5-nano-benchmarks/dgx-spark-e32-speed.jpg" alt="Independent DGX Spark replication chart by niklaslenz_ai showing Mistral 5 Nano E32 running at 46.8 tokens per second on code versus 19.0 stock and 49.5 tokens per second on prose versus 21.8 stock" width="1638" height="2048" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Independent single-DGX-Spark replication ([`@niklaslenz_ai`](https://x.com/niklaslenz_ai/status/2133911473172738211), December 18, 2026) comparing the community E32 INT4/MXFP8 recipe against Mistral's shipped weights in thinking mode (`temperature=1.0`): code decode rises from 19.0 to 46.8 tok/s (46.1 tok/s at 128K context) and prose from 21.8 to 49.5 tok/s, with 143/180 vs 146/180 task quality.*

Three hardware realities follow for local deployments (see also our broader self-hosting comparison in [Best Open Weight Models](/tutorials/best-open-weight-models/) and [GLM-5.3 NVFP4 DGX benchmarks](/tutorials/glm-5-3-nvfp4/)):

- **64 GB machines cannot load the official MXFP4 checkpoint.** At `63.3 GB` on disk (`55.6–59.8 GiB` in memory before KV cache and OS headroom), Nano requires a 128 GB unified-memory system (DGX Spark or 128 GB+ Mac) or an 80 GB+ datacenter/workstation GPU. Community vLLM reports on December 18 also showed the stock MXFP4 checkpoint running on a single RTX 6000 workstation card at `77 tok/s` (single community report).
- **Sub-4-bit GGUF forks exist for smaller boxes, with unverified accuracy.** Community llama.cpp forks and GGUF quantizations (`28.8 GB` to `101 GB`) appeared within 24 hours of launch, including abliterated variants, though independent accuracy benchmarks against stock FP8/MXFP4 weights are not yet established.
- **Serving caveats in `E32`:** Quantized `lm_head` is single-GPU (`TP=1`) only; precompiled FlashAttention for the vision encoder fails on CUDA 13.0 drivers unless `--mm-encoder-attn-backend TORCH_SDPA` is passed; and `reasoning_effort` accepts only `low`, `high`, or `max` (never `none`).

## Mistral 5 Nano license limits: MaaS and the $1B revenue threshold {#mistral-5-nano-license}

`LICENSE.md` ships **Mistral 5 Nano** under the **Mistral 5 Ecosystem Open-Weight License** (a modified MIT license) that permits free commercial use, fine-tuning, and local serving for most developers, while requiring a paid commercial agreement for **Model-as-a-Service providers** and any corporate group above **$1 billion** in consecutive 12-month revenue.

Reading Sections 2 and 3 of `LICENSE.md` directly clarifies two frequent misunderstandings:

1. **Internal production at $1B+ organizations requires a commercial license.** Section 2 applies whenever aggregate revenue of *"the Licensee and its affiliates"* exceeds `$1 billion` USD across any consecutive 12 months *"for any purpose."* Section 3(a) exempts only temporary internal testing, evaluation, or benchmarking that stays internal—so enterprise security teams at Fortune 500 firms can benchmark Nano on internal codebases freely, then need a commercial license (or Mistral's hosted API under Section 3(b)) before deploying it in production CI/CD.
2. **Embedded product features fall outside the MaaS restriction.** Section 2 defines Model-as-a-Service as giving third parties API or hosted access with meaningful control over inputs, parameters, or training data, explicitly carving out end-user applications where Nano is embedded inside specific features or harnesses, as well as pass-through relays to third-party hosts.

For routing decisions today, the evidence splits cleanly: deploy **Mistral 5 Nano** where single-GPU sovereignty, defensive vulnerability triage (`64.4` AA Cyber, `44/100` VulnPR-100), SQL analytics (`38/43` Plotly), or low-hallucination tool workflows (`82.4%` non-hallucination, `70.2%` AutomationBench) matter most—and step up to [Mistral 5 Flash](/tutorials/mistral-5-flash-benchmark/) or [DeepSeek V4.1 Flash 1214](/tutorials/deepseek-v4-1-flash-1214-benchmarks/) when autonomous multi-file coding (`31.1` Coding Agent) or closed-book knowledge accuracy (`19.7%`) is the bottleneck. Ongoing open- and closed-model audits are indexed on [AgentsPulse Frontier Research](/).

## References {#references}

1. Mistral AI, *NemoChonk-Nano-95B-A7B-Preview Model Card, `params.json`, and `LICENSE.md`*, Hugging Face (December 17, 2026) — [Hugging Face repository](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)
2. Mistral AI, *Mistral 5. Nano and Flash*, Mistral Blog (December 17, 2026) — [Official announcement](https://mistral.ai/news/mistral-5/)
3. Artificial Analysis, *Mistral 5 Nano: Intelligence, Performance & Price Analysis (v5.1 live & v5.0.2)* (checked December 18, 2026) — [Artificial Analysis model page](https://artificialanalysis.ai/models/mistral-5-0-nano)
4. Plotly, *Mistral 5 Nano Benchmark Results for Data Analysis (DataAnalyticsBench)* (December 17, 2026) — [Plotly benchmark report](https://plotly.com/blog/mistral-5-nano-plotly-data-analytics-bench/)
5. Tony Deangelo (`tonyd2wild`), *Mistral5-NemoChonk-Nano-DGX-Spark: vLLM, 1M Context, MTP, Hybrid INT4/MXFP8 Trunk* (updated December 17, 2026) — [GitHub recipe & logs](https://github.com/tonyd2wild/Mistral5-NemoChonk-Nano-DGX-Spark)

