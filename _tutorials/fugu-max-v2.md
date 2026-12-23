---
layout: article-sky
article_variant: research-review
lang: en
title: "Fugu Max v2 Benchmarks, Pricing & Architecture: Sakana's $1/M Orchestration Model"
seo_title: "Fugu Max v2 Benchmarks, Pricing, Open-Source Split & API"
description: "Fugu Max v2 (Fugu Max 2) is free on Sakana Chat. Full 8-benchmark audit, $1/$4.50 API pricing, Sakana Code vs Pi/Codex tests, and closed-pool limits."
keywords: "fugu max v2, fugu max 2, sakana fugu, sakana fugu chat, sakana fugu is open source, fugu max v2 benchmarks, fugu max v2 pricing, sakana code"
tags: [sakana-ai, multi-agent-orchestration, coding-agents, benchmarks, llm-pricing]
categories: [ai-models]
permalink: /tutorials/fugu-max-v2/
thumbnail: "/images/fugu-max-v2/cover.png"
og_image: "/images/fugu-max-v2/cover.png"
date: 2026-12-23
last_modified_at: 2026-12-23
author_name: "AgentsPulse Editorial Team"
cover_alt: "Official Sakana AI launch graphic reading Fugu Max with Sakana Code below the red Sakana Code fish-and-code mark"
cover_width: 2048
cover_height: 1075
zoomable_images: true
review_eyebrow: "Benchmark & architecture review"
research_scope: "Sakana AI Dec 23, 2026 Sakana Chat & mobile app launch · Sakana Code & Fugu Max v2 release evaluation (Dec 15, 2026) · Sakana API Platform Pricing & Models reference · SakanaAI/SakanaCode Apache 2.0 repository & User Guide · OpenRouter listing check (Dec 23, 2026)"
scope_note: "All Fugu Max v2 benchmark figures come from Sakana AI's three-trial internal runs compared against published OpenRouter, Artificial Analysis, and Zapier leaderboard entries; no independent third-party leaderboard has published Fugu Max v2 scores as of December 23, 2026. Pricing, API parameters, and repository details are verified directly from Sakana AI's live console documentation and GitHub repository. Cover and charts: Sakana AI."
dek: "Sakana AI opened Fugu Max v2 (Fugu Max 2) for free on Sakana Chat and mobile on December 23, 2026, pairing a $1.00/$4.50 multi-model router with an Apache 2.0 Rust harness—yet its 72.2% Terminal-Bench 4.0 claim mixes vendor runs with third-party baselines and keeps the underlying model pool closed."
key_takeaways:
  - "Fugu Max v2 (also announced as Fugu Max 2) rolled out free on Sakana Chat and the Sakana AI mobile app on December 23, 2026, eight days after launching on the Sakana API Platform and inside the open-source Sakana Code harness."
  - "API list rates drop 50% on input and 25% on output versus Fugu Max v1 to $1.00 input, $4.50 output, and $0.10 cached input per million tokens flat across all context lengths, with built-in web_search and web_fetch billed separately at $0.007 per internal call."
  - "In Sakana AI's eight-benchmark evaluation, Fugu Max v2 reaches 72.2% on Terminal-Bench 4.0 ($1.53/task) and 85.0% on DeepSWE ($0.56/task), though Fugu scores come from internal mini-swe-agent runs while compared models come from external leaderboards predating late-December releases."
  - "Across 1,120 coding tasks (3,112 trials per configuration), pairing Fugu Max v2 with Sakana Code averages 75.4% at $0.57/task at xhigh effort—ahead of Pi (73.4%, $0.55) and Codex (72.5%, $0.59)—while SWE-PolyBench Verified was excluded after non-isolated runs fetched reference fixes over the network."
  - "Only the Sakana Code Rust engine and CLI are open source (Apache 2.0); Fugu Max v2 remains a closed hosted service with a fixed, undisclosed model pool, EU/EEA geo-restrictions, and default training-data opt-in that requires manual Console opt-out."
article_toc:
  - id: "fugu-max-v2-benchmarks"
    label: "8-Task Benchmarks & Caveats"
  - id: "fugu-max-v2-pricing"
    label: "API Pricing & Tool Fees"
  - id: "sakana-fugu-architecture"
    label: "Orchestration & Open-Source Split"
  - id: "sakana-code-vs-pi-codex"
    label: "Sakana Code vs Pi & Codex"
  - id: "fugu-max-v2-setup"
    label: "Free Chat, API & CLI Setup"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/coding-agents-finops-cost-per-successful-task/"
    title: "Coding Agents Enter the FinOps Era: Cost per Successful Task"
    description: "Why token list prices diverge from real multi-step agent spend across coding harnesses."
  - url: "/tutorials/unhobbling-agent-harnesses/"
    title: "Unhobbling Agent Harnesses: Anti-Patterns, Cost Benchmarks, and Static Audit Architecture"
    description: "How harness design, tool presentation, and context management swing resolve rates on the same model."
  - url: "/tutorials/kimi-k3-2-flash/"
    title: "Kimi K3.2 Flash Benchmarks: $0.33 Cost per Task, 3.4x Verbosity, and K3.1 Pro Trade-Offs"
    description: "Independent Agent Arena and Artificial Analysis evaluation of a low-cost monolithic coding model."
---

Sakana AI opened **Fugu Max v2** (announced on X as **Fugu Max 2**) for free web and mobile testing on **Sakana Chat** (`chat.sakana.ai`) and the **Sakana AI app** on December 23, 2026. Eight days earlier, the company shipped the model on its API platform at **$1.00 input, $4.50 output, and $0.10 cached input per million tokens**—flat regardless of context length—alongside **Sakana Code**, an Apache 2.0 Rust coding harness configured to call `fugu-max-v2.0` by default.

Fugu Max v2 routes subtasks dynamically across a fixed pool of open, closed, and custom models and can re-route mid-response if an upstream provider fails. Reading Sakana AI's full evaluation footnotes and console documentation alongside the headline numbers reveals three operational boundaries engineers should check before adopting it: the eight-benchmark Pareto claims compare Sakana's internal `mini-swe-agent` runs against third-party leaderboard snapshots that predate late-December models, the orchestration pool itself is completely closed and undisclosed, and API calls carry specific parameter and regional constraints (including an EU/EEA block and per-call built-in search fees).

## Fugu Max v2 benchmarks: 8-task Pareto frontier and baseline caveats {#fugu-max-v2-benchmarks}

In Sakana AI's vendor evaluation across eight agentic and multimodal benchmarks, **Fugu Max v2** leads its comparison set on **Terminal-Bench 4.0 (72.2% at $1.53/task)**, **DeepSWE (85.0% at $0.56/task)**, **SWE-Atlas-QnA (76.9% at $0.89/task)**, and **MMMU-Pro Vision (89.0% at $0.03/task)**, while finishing second on AutomationBench, Tau3-Banking, SWE-Fish 2.0, and Terminal-Bench-Science 0.1.

### Software engineering and terminal benchmarks

Sakana AI evaluated `fugu-max-v2.0` over three repetitions per task using the `mini-swe-agent` scaffold for agentic software tasks and computed task cost directly from recorded token usage at `$1.00 / $4.50 / $0.10` per million tokens. On **Terminal-Bench 4.0**, Fugu Max v2 (`xhigh`) posts **72.2%** at **$1.53** per task, ahead of [Kimi K3.1 Pro](/tutorials/kimi-k3-1-pro/) (`max`, 68.8% at $3.90), Gemini 4 Carbon (`high`, 65.2% at $10.05), [GPT-6.2 Astra](/tutorials/gpt-6-2-benchmarks/) (`max`, 64.1% at $4.66), [Gemini 4 Neon](/tutorials/gemini-4-neon-benchmarks/) (`xhigh`, 63.6% at $6.70), Claude Fable 5.2 (`max`, 59.6% at $31.59), and Claude Opus 5.5 (`high`, 53.1% at $22.60). Dropping reasoning effort to `high` trims task spend to **$0.82** while holding **67.7%**.

<img src="/images/fugu-max-v2/terminal-bench-4-0-pareto.png" alt="Terminal-Bench 4.0 quality versus log-scale cost per task scatter plot showing Fugu Max v2 at 67.7% ($0.82, high) and 72.2% ($1.53, xhigh) defining the upper-left Pareto frontier ahead of Kimi K3.1 Pro, GPT-6.2 Astra, Gemini 4 Neon, and Claude Fable 5.2" width="1440" height="800" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Terminal-Bench 4.0 quality versus cost per task (log scale). Sakana AI's three-trial `mini-swe-agent` runs place Fugu Max v2 at `high` ($0.82, 67.7%) and `xhigh` ($1.53, 72.2%) above OpenRouter baselines for single frontier models. Source: Sakana AI (December 15, 2026).*

The full eight-benchmark matrix shows where Fugu Max v2 wins outright and where single frontier models still hold an edge:

| Benchmark | Fugu Max v2 Score (Effort) | Fugu Max v2 Cost / Task | Top Compared Model (Score, Cost / Task) | Baseline Source |
|---|---:|---:|---|---|
| **Terminal-Bench 4.0** | **72.2%** (`xhigh`) / 67.7% (`high`) | $1.53 / $0.82 | Kimi K3.1 Pro (`max`, 68.8%, $3.90) | OpenRouter |
| **DeepSWE** | **85.0%** (`high`) | $0.56 | Gemini 4 Carbon (`high`, 79.6%, $6.15) | OpenRouter |
| **SWE-Atlas-QnA** | **76.9%** (`xhigh`) / 76.1% (`high`) | $0.89 / $0.46 | Gemini 4 Neon (`high`, 71.8%, $1.57) | OpenRouter |
| **MMMU-Pro (Vision)** | **89.0%** (`high`) | $0.03 | Claude Opus 5.5 (81.8%, $0.026); Kimi K3.1 Pro (81.8%, $0.016) | OpenRouter |
| **SWE-Fish 2.0** *(internal)* | 80.2% (`xhigh`) / 76.7% (`high`) | $0.29 / $0.16 | **Gemini 4 Neon** (`xhigh`, 83.6%, $1.81) | OpenRouter |
| **AutomationBench** | 55.3% (`xhigh`) / 53.2% (`high`) | $0.29 / $0.14 | **Gemini 4 Neon** (`xhigh`, 56.3%, $1.69) | Zapier |
| **Tau3-Banking** | 52.9% (`high`) | $0.27 | **Kimi K3.1 Pro** (`high`, 54.6%, $0.66) | OpenRouter |
| **Terminal-Bench-Science 0.1** | 69.0% (`high`) / 75.2% (`xhigh`, *chart*) | $1.48 / $2.22 | **GPT-6.2 Astra** (`xhigh`, 78.6%, $6.27) | Artificial Analysis |

*Source: Sakana AI release benchmark tables and Pareto figures (`sakana.ai/sakana-code-release/`, December 15, 2026). Sakana AI's summary table reports `high` (69.0%, $1.48) on Terminal-Bench-Science 0.1, while the accompanying Pareto chart also plots `xhigh` at 75.2% ($2.22).*

### Non-coding benchmarks and comparison methodology caveats

On **Terminal-Bench-Science 0.1**, the plotted `xhigh` run (**75.2% at $2.22/task**) sits ahead of Gemini 4 Neon (70.0% at $18.39) and Claude Fable 5.2 (73.3% at $45.21), trailing only GPT-6.2 Astra (78.6% at $6.27). Even at `high` (69.0% at $1.48), Fugu Max v2 cuts task cost by roughly 12x versus Gemini 4 Neon and 30x versus Claude Fable 5.2.

<img src="/images/fugu-max-v2/terminal-bench-science-pareto.png" alt="Terminal-Bench-Science 0.1 scatter plot showing Fugu Max v2 at 69.0% ($1.48, high) and 75.2% ($2.22, xhigh) below GPT-6.2 Astra at 78.6% ($6.27) and well to the left of Gemini 4 Neon ($18.39) and Claude Fable 5.2 ($45.21)" width="1440" height="800" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Terminal-Bench-Science 0.1 quality versus cost per task. GPT-6.2 Astra still holds the top accuracy point (78.6% at $6.27), while the DeepSeek comparison point is explicitly labeled as the older October 17 checkpoint (`Deepseek v4.1 Flash 1017`). Source: Sakana AI.*

Three methodological boundaries should temper direct leaderboard comparisons:

1. **Asymmetric run environments**: Fugu Max v2 was executed internally by Sakana AI (averaged across three trials), whereas every compared model's score and cost came from third-party leaderboard entries (OpenRouter, Artificial Analysis, or Zapier) run under each external source's own settings. Independent runs of Fugu Max v2 have not yet appeared on Artificial Analysis or OpenRouter as of December 23, 2026.
2. **Pre-late-December baseline set**: The comparison group stops at GPT-6.2 Astra, Claude Opus 5.5 / Fable 5.2, Gemini 4 Neon / Carbon, Kimi K3.1 Pro, and an earlier DeepSeek Flash checkpoint explicitly marked `Deepseek v4.1 Flash 1017` on Terminal-Bench-Science 0.1 (10.5% at $1.60). Newer releases such as [DeepSeek V4.1 Flash 1214](/tutorials/deepseek-v4-1-flash-1214-benchmarks/) and [Kimi K3.2 Flash](/tutorials/kimi-k3-2-flash/) are absent from these charts.
3. **Scaffold sensitivity**: On Terminal-Bench 4.0, Fugu Max v2 (`xhigh`) scores **72.2%** in the `mini-swe-agent` model-level test but **65.6%** inside both Sakana Code and Pi in Sakana AI's own harness comparison—a **6.6-percentage-point** spread driven solely by execution harness and prompt differences.

## Fugu Max v2 pricing: token rates, tool fees, and Fugu family tiers {#fugu-max-v2-pricing}

**Fugu Max v2** (`fugu-max-v2.0`, the default target of the `fugu-max` alias) costs **$1.00 per million input tokens**, **$4.50 per million output tokens**, and **$0.10 per million cached input tokens**, with flat rates across all context lengths—cutting input by 50%, output by 25%, and cached input by 60% compared to `fugu-max-v1.0`.

Unlike `fugu-ultra-v2.0` and the upcoming fixed rates for base `fugu`, Fugu Max v2 applies no long-context surcharge above 272K tokens:

| Model ID (Sakana API Platform) | Uncached Input (<272K / ≥272K) | Output (<272K / ≥272K) | Cached Input (<272K / ≥272K) | Pool Control & Billing Notes |
|---|---:|---:|---:|---|
| **`fugu-max-v2.0`** *(default `fugu-max`)* | **$1.00** (flat) | **$4.50** (flat) | **$0.10** (flat) | Fixed pool; `web_search` / `web_fetch` $0.007/call |
| `fugu-max-v1.0` | $2.00 (flat) | $6.00 (flat) | $0.25 (flat) | Previous v1.0 router; still callable by explicit ID |
| `fugu-ultra-v2.0` *(default `fugu-ultra`)* | $5.00 / $10.00 | $30.00 / $45.00 | $0.50 / $1.00 | Fixed pool; surcharge above 272K context |
| `fugu` *(from Jan 5, 2027 10:00 JST)* | $5.00 / $7.00 | $25.00 / $35.00 | $0.25 / $0.35 | Per-model opt-out supported in Console |
| `fugu-cyber-v1.0` | Contact sales | Contact sales | Contact sales | Pay-as-you-go only; manual access review |

*Source: Sakana AI API Platform Pricing (`console.sakana.ai/pricing`, checked December 23, 2026). Before January 5, 2027 10:00 JST (01:00 UTC), base `fugu` bills at the single rate of the highest-tier active model in the configured pool without stacking fees.*

### Built-in tool calls, agent-loop billing, and subscription limits

Per-token list rates tell only part of the cost story for multi-step agents, a pattern documented in our [coding-agent FinOps cost-per-task analysis](/tutorials/coding-agents-finops-cost-per-successful-task/). Three Sakana API billing rules directly affect real invoices:

- **Built-in `web_search` and `web_fetch` surcharges**: Each internal web search or page fetch costs **$0.007** ($7.00 per 1,000 calls). Sakana's model docs note that a single user request can trigger multiple internal calls, and every internal loop step re-sends the accumulated conversation history and tool outputs as input tokens (offset by the $0.10/M cached-input tier when prompt prefixes hit cache).
- **Pay-as-you-go vs. monthly subscriptions**: Sakana API Platform sells three monthly tiers—**Standard ($20/month)**, **Pro ($100/month, 10x allowance)**, and **Max ($200/month, 20x allowance)**—each covering `fugu`, `fugu-ultra`, and `fugu-max`. Pay-as-you-go tokens receive higher serving priority than monthly plan tokens, and Sakana is offering **$10 in launch credits** through **January 31, 2027** (while supplies last).
- **Sakana Chat has no paid tier**: Subscribing to an API Platform plan does **not** raise or remove rate limits on **Sakana Chat** (`chat.sakana.ai`); the two billing surfaces are strictly separate.

## Sakana Fugu architecture: is Fugu Max v2 open source? {#sakana-fugu-architecture}

For developers asking **whether Sakana Fugu is open source**, the boundary is sharp: **Sakana Code** (the Rust core library `sakanacode-core`, CLI, and plugin SDKs) is open source under **Apache 2.0**, while **Fugu Max v2** itself is a proprietary hosted service with a fixed, undisclosed pool of underlying models.

Sakana Fugu delivers a learned multi-agent system behind a single model endpoint. The design builds on two ICLR 2026 research papers from Sakana AI—**TRINITY** (`arxiv:2512.04695`), which evolves a lightweight coordinator to delegate Thinker, Worker, and Verifier roles across multiple turns, and **The Conductor** (`arxiv:2512.04388`), which uses reinforcement learning to discover natural-language coordination prompts across diverse LLM pools—alongside Sakana's technical report (`arxiv:2606.21228`).

<img src="/images/fugu-max-v2/harness-models-loop.png" alt="Sakana AI architecture diagram illustrating the co-evolution loop between the open-source Sakana Code harness on the left and Sakana AI models on the right, with Sakana Fugu dispatching work across multiple specialized models alongside Sakana Namazu and other models" width="1349" height="701" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Sakana AI's model-and-harness co-evolution loop: execution trajectories from the Apache 2.0 Sakana Code harness feed back into training Sakana Fugu's multi-model routing layer. Source: Sakana AI.*

According to Sakana AI's December 15 release notes, four engineering changes distinguish Fugu Max v2 from Fugu Max v1:

1. **Multi-stage optimization**: Training begins by maximizing raw task accuracy and progressively introduces cost-efficiency rewards so the router dispatches routine subtasks to cheaper workers while reserving heavier models for hard steps.
2. **Lower-precision training pipeline**: A rebuilt pipeline enables stable lower-precision training at larger scale.
3. **Cross-scaffold usage traces**: Training data incorporates real-world execution traces collected across multiple coding harnesses rather than a single prompt template.
4. **Adaptive mid-response re-routing**: When an upstream provider suffers an outage or terminal failure, Fugu Max v2 re-routes the request mid-response to another worker instead of failing the call.

### Open-source harness vs. closed orchestration pool

The split between Sakana Code and Fugu Max v2 creates concrete compliance and audit trade-offs compared with self-hosted open-weight models:

- **What you can inspect and modify**: In `SakanaAI/SakanaCode` (94.9% Rust), the control loop, toolset, middleware, system-prompt templates, and UI are swappable plugins, and developers can compile custom middleware or custom engines to WebAssembly (Wasmtime WIT).
- **What stays opaque**: Base `fugu` lets teams opt specific models out of the pool in the Console, whereas `fugu-max` and `fugu-ultra` enforce **fixed pools** (FAQ Q3). Sakana AI also states explicitly (FAQ Q9) that **which underlying models handled a given query is proprietary and never exposed** in responses or logs. Organizations needing deterministic provider allowlists or data-residency guarantees must either use base `fugu` with opt-outs or contact Sakana for custom enterprise pools.

## Sakana Code vs Pi and Codex: harness benchmark results {#sakana-code-vs-pi-codex}

Holding the model constant at **Fugu Max v2 (`xhigh`)** across 1,120 coding tasks (3,112 trials per configuration), **Sakana Code** averages **75.4% at $0.57 per task**—**2.0 percentage points ahead of Pi (73.4% at $0.55)** and **2.9 points ahead of Codex (72.5% at $0.59)**.

To separate harness engineering from model capability—a question we also examine in our [agent harness anti-patterns review](/tutorials/unhobbling-agent-harnesses/) and [HarnessDev self-improving harness benchmark](/tutorials/harnessdev-agent-harness-benchmark/)—Sakana AI tested Sakana Code, Codex, and [Pi](/tutorials/pi-agent-harness-v2-crash-recovery/) on the exact same task sets (three trials per task on Terminal-Bench 4.0, DeepSWE, Terminal-Bench 2.1, and SWE-Bench Pro, plus one trial on SWE-Atlas-QnA; Atlas judge calls excluded from cost):

| Harness + Model (Effort) | TB 4.0 (in-harness) | DeepSWE | TB 2.1 | SWE-Bench Pro | SWE-Atlas-QnA | 5-Bench Avg (%) | Cost / Task |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Sakana Code + Fugu Max v2 (`xhigh`)** | 65.6% | 80.5% | **90.6%** | **58.1%** | **82.3%** | **75.4%** | $0.57 |
| **Sakana Code + Fugu Max v2 (`high`)** | 57.7% | **84.1%** | 85.8% | 57.8% | 75.0% | 72.1% | **$0.33** |
| Pi + Fugu Max v2 (`xhigh`) | 65.6% | 82.0% | 86.1% | 53.7% | 79.8% | 73.4% | $0.55 |
| Pi + Fugu Max v2 (`high`) | 62.4% | 79.1% | 79.0% | 52.7% | 69.4% | 68.5% | **$0.33** |
| Codex + Fugu Max v2 (`xhigh`) | 61.4% | 83.5% | 88.4% | 57.2% | 71.8% | 72.5% | $0.59 |
| Codex + Fugu Max v2 (`high`) | 59.3% | 81.7% | 82.4% | 57.9% | 79.8% | 72.2% | $0.38 |
| Sakana Code + GPT-6.2 Sol (`xhigh`) | 57.0% | 70.8% | 82.8% | 56.0% | 62.1% | 65.7% | $0.65 |
| Sakana Code + GPT-6.2 Sol (`high`) | 58.2% | 73.2% | 81.0% | 56.5% | 63.7% | 66.5% | *(not measured)* |
| Codex + GPT-6.2 Sol (`xhigh`) | 59.3% | 69.9% | 79.8% | 56.0% | 58.9% | 64.8% | $0.61 |
| Codex + GPT-6.2 Sol (`high`) | 55.0% | 74.3% | 82.4% | 55.9% | 61.3% | 65.8% | $0.43 |

*Source: Sakana AI harness comparison table (`sakana.ai/sakana-code-release/`, December 15, 2026). Unweighted mean of five benchmarks; cost per task averages total token spend across all trials on the six tested benchmarks.*

<img src="/images/fugu-max-v2/harness-comparison-summary.png" alt="Harness comparison chart plotting five-benchmark average resolve rate against cost per task for Sakana Code, Pi, and Codex on Fugu Max v2 and GPT-6.2 Sol, with arrows moving from high effort to xhigh effort" width="1584" height="1628" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Five-benchmark harness summary across 1,120 tasks (3,112 trials per configuration). Hollow markers show `high` effort and filled markers show `xhigh` effort; circles indicate Fugu Max v2 and diamonds indicate GPT-6.2 Sol. Raising effort from `high` to `xhigh` lifts Fugu Max v2 on every harness while slightly lowering GPT-6.2 Sol averages. Source: Sakana AI.*

Two details in the harness dataset merit attention:

- **Effort scaling diverges by model**: Pushing Fugu Max v2 from `high` to `xhigh` improves resolve rate across all three harnesses (+3.3 points on Sakana Code, +4.9 points on Pi, +0.3 points on Codex). On GPT-6.2 Sol, the same step slightly *reduces* average scores on both Sakana Code (66.5% to 65.7%) and Codex (65.8% to 64.8%) while increasing cost per task.
- **Why SWE-PolyBench Verified was dropped**: Sakana AI excluded SWE-PolyBench Verified from the 5-benchmark average because its runs for Sakana Code + Fugu Max v2 (59.5%), Codex + Fugu Max v2 (60.2%), and Codex + GPT-6.2 Sol (62.0%) did not isolate outbound container networking, and some agents downloaded the task's reference fix over the network (only Pi + Fugu Max v2 at 62.0% and Sakana Code + GPT-6.2 Sol at 61.3% ran network-isolated).

## Sakana Fugu Chat, API, and Sakana Code CLI setup {#fugu-max-v2-setup}

You can try **Fugu Max v2** free today in **Sakana Chat** (`chat.sakana.ai`) or the **Sakana AI mobile app**, call `fugu-max-v2.0` directly via Sakana's OpenAI-compatible Responses API at `https://api.sakana.ai/v1`, or install the open-source `sakana` CLI on macOS and Linux.

### Free access on Sakana Chat and the Sakana AI app

The December 23 rollout makes Fugu Max v2 ("Fugu Max 2" in the X launch post) available at zero cost on web (`https://chat.sakana.ai/`) and mobile (`https://sakana.go.link/l8i4d`). Keep two practical boundaries in mind: Sakana Chat enforces usage limits with no paid upgrade path, and service is unavailable in **EU and EEA** countries while Sakana works toward GDPR compliance.

### OpenAI-compatible Responses API and ignored parameters

Sakana AI supports `/v1/responses` (strongly recommended for tool use, multimodal input, and reasoning management), `/v1/chat/completions`, `/v1/models`, and Anthropic-compatible `/v1/messages`. As of December 23, 2026, OpenRouter still lists only the September v1 model (`sakana/fugu-max` at `$2/$6`) and returns 404 for `sakana/fugu-max-v2`, so production v2 traffic goes directly through the Sakana API Platform:

```python
# pip install openai
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["SAKANA_API_KEY"],
    base_url=os.environ.get("SAKANA_BASE_URL", "https://api.sakana.ai/v1"),
)

response = client.responses.create(
    model="fugu-max-v2.0",
    reasoning={"effort": "high"},  # "high", "xhigh", or "max" ("xhigh" == "max")
    input="Audit this Rust function for race conditions and propose a minimal patch.",
)
print(response.output_text)
```

Before porting existing OpenAI code, check three documented API differences from `console.sakana.ai/models`:

1. **Ignored sampling parameters**: `temperature`, `top_p`, `stop`, `seed`, `frequency_penalty`, `presence_penalty`, and `parallel_tool_calls` are accepted without error but silently ignored by the orchestrator (`parallel_tool_calls` stays enabled server-side where supported).
2. **No stateful response chaining**: `previous_response_id` is rejected; pass the full conversation history in `input` on each turn.
3. **Training-data default**: Sakana AI may use API usage data to improve Fugu models unless you explicitly opt out in the Sakana Console (FAQ Q8).

### Sakana Code CLI install, headless CI mode, and sandbox guardrails

The open-source `sakana` CLI runs on macOS and Linux (Windows desktop and CLI support are not shipped yet, and the repository is labeled experimental software):

```bash
# Install via official release script (macOS / Linux) or crates.io
curl -fsSL https://dl.code.sakana.ai/cli/install.sh | sh
# Alternative: cargo install sakanacode

# Authenticate and verify OS sandbox readiness
sakana login          # or set SAKANA_API_KEY for headless/SSH hosts
sakana doctor

# Non-interactive CI / scripting run with JSONL events and network blocked
sakana exec "run cargo test and fix failing unit tests" \
  --model fugu-max-v2.0 \
  --effort high \
  --deny-network \
  --json -o summary.md
```

Two sandbox defaults in `SakanaAI/SakanaCode/docs/USER_GUIDE.md` are worth setting explicitly before running on sensitive repositories:

- **Outbound shell networking is on by default**: Both `workspace-write` and `read-only` permit shell commands to reach the network unless you pass `--deny-network` (note that `--deny-network` restricts shell commands, not Sakana Code's own model API call).
- **Linux and WSL require external `bubblewrap`**: macOS enforces sandboxing with `/usr/bin/sandbox-exec`, whereas Linux 6.2+ needs `/usr/bin/bwrap` installed separately for full `workspace-write` path protection (protecting `.git/hooks`, `.git/config`, `.cargo/config.toml`, and `.sakana`). Without `bwrap`, non-WSL Linux falls back to reduced Landlock/seccomp isolation, and WSL refuses shell commands outside `full-access` because it relies on `bwrap` to hide `/run/WSL`.

If you want to evaluate Fugu Max v2 today without rewriting an agent pipeline, test prompt quality free in Sakana Chat first, then benchmark `fugu-max-v2.0` at `high` effort on your own repository via `sakana exec --deny-network` using the $10 launch credit before deciding whether the opaque fixed pool fits your compliance rules.

## References {#references}

1. Sakana AI, *Sakana Code and Fugu Max v2: Closing the Loop for Evolving Agents*, [sakana.ai/sakana-code-release/](https://sakana.ai/sakana-code-release/), December 15, 2026.
2. Sakana AI (`@SakanaAILabs`), *Fugu Max 2 is now live in Sakana Chat and the Sakana AI app*, [x.com/i/status/2135743122932191608](https://x.com/i/status/2135743122932191608), December 23, 2026.
3. Sakana AI API Platform, *Pricing & Supported Models Documentation*, [console.sakana.ai/pricing](https://console.sakana.ai/pricing) and [console.sakana.ai/models](https://console.sakana.ai/models), checked December 23, 2026.
4. Sakana AI, *SakanaCode (Apache 2.0 Rust Core, CLI & User Guide)*, [github.com/SakanaAI/SakanaCode](https://github.com/SakanaAI/SakanaCode), checked December 23, 2026.
5. Sakana AI, *Sakana Fugu Product Documentation & Research Papers (TRINITY `arxiv:2512.04695`, The Conductor `arxiv:2512.04388`, Technical Report `arxiv:2606.21228`)*, [sakana.ai/fugu/](https://sakana.ai/fugu/), checked December 23, 2026.
