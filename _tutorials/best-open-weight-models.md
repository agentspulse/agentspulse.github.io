---
layout: article-sky
article_variant: research-review
lang: en
title: "Best Open Weight Models (Dec 2026): Lag, Benchmarks & TCO"
seo_title: "Best Open Weight Models (Dec 2026): Lag, Benchmarks & TCO"
description: "Best open weight models ranked across four independent benchmarks: Kimi K3.1 Pro, Tencent Hy4, Amazon Ergo, the 2–7 month lag, MaxxBench drops, and TCO."
keywords: "best open weight models, open weight llm, open weight models vs closed weight models, open weight models benchmark, open weight llm leaderboard"
tags: [open-weights, benchmarks, llm-evaluation, inference, self-hosting]
categories: [frontier-research]
permalink: /tutorials/best-open-weight-models/
thumbnail: "/images/best-open-weight-models/cover.jpg"
og_image: "/images/best-open-weight-models/cover.jpg"
date: 2026-12-06
last_modified_at: 2026-12-06
author_name: "AgentsPulse Editorial Team"
cover_alt: "Epoch AI chart comparing Epoch Capabilities Index scores of closed-weight and open-weight models from January 2023 through May 2026"
cover_width: 1600
cover_height: 1213
zoomable_images: true
review_eyebrow: "Benchmarks & economics"
research_scope: "Sebastian Raschka open-weight lag study (Dec 3, 2026) · Artificial Analysis Progress Index v1 (513 models, Dec 2026) · Plotly DataAnalyticsBench (65 models, updated Dec 4, 2026) · Epoch AI ECI & Cyber ECI (May & Oct 2026) · unLAP MaxxBench (21 configs, Oct–Nov 2026)"
scope_note: "We did not self-host every frontier model on private clusters. Capability scores and dates come directly from Artificial Analysis Progress Index v1, Epoch AI's ECI and Cyber ECI datasets, Plotly's OpenRouter DataAnalyticsBench runs, and unLAP's MaxxBench coding-mutation leaderboard. Models with announced but unreleased weights as of December 6, 2026—including MiniMax M4, GLM 5.4, and Step 5—are tracked separately rather than counted in the open-weight frontier."
dek: "In December 2026, Kimi K3.1 Pro, Tencent Hy4, and Amazon Ergo lead the open-weight field—yet independent benchmarks disagree by more than 3x on how far behind proprietary frontier models they sit. Measuring short-horizon analytics, longitudinal IRT capability, mutated coding tasks, and cybersecurity puts the real lag between 2 and 7 months, while small closed models have erased open weights' default per-token price advantage."
key_takeaways:
  - "On Artificial Analysis Progress Index v1 (highest reasoning effort), Kimi K3.1 Pro (337.33) leads open-weight LLMs at a 93-day (~3-month) lag behind Claude Fable 5.2 (367.60) as of December 3, 2026, while Amazon Ergo (323.43) leads U.S. open weights at 177 days (~6 months)."
  - "Lag varies sharply by domain: ~2 months on Plotly's short-horizon DataAnalyticsBench (Kimi K3.1 Pro and Tencent Hy4 at 42/43 vs 43/43 closed), 3–4 months on general IRT capability indexes (AA Progress Index v1 and Epoch AI ECI), and 6–7 months on Epoch AI's Cyber ECI (GLM-5.3 at 160 vs 171 for Opus 5.5 and GPT-6 Astra)."
  - "Public benchmark parity hides generalization risk: when unLAP MaxxBench mutates 89 DeepSWE tasks by a median of 17 patch lines (3.5%), Claude Opus 5.5 (-2.2 pp) and GPT-6 Astra (2.2 pp) hold steady, whereas DeepSeek V4.1 Flash 1017 drops 18.0 pp and GLM-5.3 drops 12.2 pp—a pattern that also hits mid-tier closed models like Gemini 3.8 Flash (20.5 pp) and GPT-5.6 Luna (21.1 pp)."
  - "Hosted API pricing no longer favors open weights by default: GPT-6 Luna and Claude Haiku 5.5 match DeepSeek V4.1 Flash at $0.10/$0.50 per million tokens, and GPT-6.1 Sol completes DataAnalyticsBench at 43/43 for $2.61 versus $13.47 for Kimi K3.1 Pro (42/43), leaving Tencent Hy4 (42/43 for $2.11) and Hy4 flash (39/43 for $0.13) as the clearest open-weight cost leaders."
  - "Self-hosting frontier open weights is a privacy, behavioral-stability, and fine-tuning play rather than a cost-cutting move: serving 1,000 staff at 10 queries/day requires $700k–$1.5M in on-prem 8-GPU servers before power and ops, versus $7,500–$150,000/year over OpenRouter APIs."
article_toc:
  - id: "best-open-weight-models-leaderboard"
    label: "Dec 2026 Leaderboard"
  - id: "open-weight-models-vs-closed-weight-models-lag"
    label: "Real Lag: 2 vs 7 Months"
  - id: "open-weight-models-benchmark-generalization"
    label: "MaxxBench Drop Audit"
  - id: "open-weight-llm-cost-and-speed"
    label: "Hosted Cost & Speed"
  - id: "self-hosting-open-weight-llm-hardware-tco"
    label: "Self-Hosting Hardware TCO"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/kimi-k3-1-pro/"
    title: "Kimi K3.1 Pro"
    description: "Deep dive on the highest-scoring open-weight model on Artificial Analysis Progress Index v1 and its 2.8T/104B architecture."
  - url: "/tutorials/tencent-hy4/"
    title: "Tencent Hy4"
    description: "Benchmarks, pricing, and 462 GB 4-bit footprint of the cheapest 42/43 open-weight model on DataAnalyticsBench."
  - url: "/tutorials/amazon-ergo-benchmarks/"
    title: "Amazon Ergo Benchmarks"
    description: "Per-task cost, reasoning latency, and coding limits for the leading U.S. open-weight model of December 2026."
---

The **best open weight models** in December 2026—Moonshot AI's [Kimi K3.1 Pro](/tutorials/kimi-k3-1-pro/), [Tencent Hy4](/tutorials/tencent-hy4/), and [Amazon Ergo](/tutorials/amazon-ergo-benchmarks/)—sit closer to proprietary labs on public leaderboards than at any point since Llama 3.1, yet four independent evaluation datasets disagree by more than threefold on how far behind they actually are. Measuring an **open weight llm** against the proprietary frontier depends on what you test: short-horizon SQL analytics shows a **2-month** lag, longitudinal general-capability indexes show **3 to 4 months**, cybersecurity evaluations show **6 to 7 months**, and minor coding-specification edits trigger double-digit accuracy drops on several leading open-weight checkpoints.

That gap came into sharp focus on December 3, 2026, when Sebastian Raschka published a longitudinal lag analysis built on the Artificial Analysis Progress Index v1 right after Amazon released Ergo's open weights (December 1) and Plotly updated its 65-model analytics benchmark (December 4). Combining those datasets with Epoch AI's capability indexes and unLAP's MaxxBench generalization audit clarifies which open-weight models lead right now, where benchmark parity breaks under requirement changes, and when hosted APIs beat self-hosted GPUs on total cost.

| Evaluation lens | Independent source | Top open-weight model | Top closed-weight baseline | Measured lag or gap | Scope boundary |
|---|---|---|---|---|---|
| Longitudinal general capability | Artificial Analysis Progress Index v1 (Raschka, Dec 3, 2026) | Kimi K3.1 Pro (337.33); Amazon Ergo (323.43, U.S.) | Claude Fable 5.2 (367.60) | **93 days (~3 mo)** China / **177 days (~6 mo)** U.S. | Highest effort variant; compares against publicly released closed models only |
| General capability (H1 2026 avg.) | Epoch AI ECI (May 29, 2026) | Rotating open frontier (Jan–May 2026) | Rotating closed frontier | **4 months** avg. (8 ECI pts; **6 mo** under strict point parity) | Analysis window ends May 28, 2026; excludes unreleased private checkpoints |
| Short-horizon data analytics | Plotly DataAnalyticsBench (43 tasks, updated Dec 4, 2026) | Kimi K3.1 Pro & Tencent Hy4 (42/43) | GPT-6.1 Sol, Fable 5.2, Gemini 4 Neon (43/43) | **~2 months** (49–59 days to 41–42/43) | Short SQL/analytics Q&A on a 19.9M-row warehouse, not long-horizon coding |
| Cybersecurity capability | Epoch AI Cyber ECI (Oct 16, 2026) | Z.ai GLM-5.3 (160) | Claude Opus 5.5 & GPT-6 Astra (171) | **6–7 months** (between GPT-5.4 and Mythos Preview) | Requires ≥2 cyber benchmarks per model; newer Nov–Dec releases not yet fitted |
| Mutated coding generalization | unLAP MaxxBench (89 mutated DeepSWE tasks, Nov 2026) | DeepSeek V4.1 Flash 1017 (59.0%, −18.0 pp); GLM-5.3 (56.7%, −12.2 pp) | Claude Opus 5.5 (76.4%, +2.2 pp); GPT-6 Astra (71.9%, −2.2 pp) | **12–19 pp** larger drop on tested open models | Mid-tier closed models (Gemini 3.8 Flash, GPT-5.6 Luna) also drop 20+ pp |

## Best open weight models leaderboard: December 2026 rankings {#best-open-weight-models-leaderboard}

Across public weights available on December 6, 2026, Moonshot AI's [Kimi K3.1 Pro](/tutorials/kimi-k3-1-pro/) leads overall general capability (337.33 on Artificial Analysis Progress Index v1), [Tencent Hy4](/tutorials/tencent-hy4/) delivers the strongest accuracy-per-dollar balance among top open models (325.75 AA Progress; 42/43 on DataAnalyticsBench for $2.11), and [Amazon Ergo](/tutorials/amazon-ergo-benchmarks/) leads open-weight releases from outside China (323.43 AA Progress; 40/43 on DataAnalyticsBench). Below the trillion-parameter tier, [Qwen 3.8 27B](/tutorials/qwen-3-8-27b/) and [Qwen 4 35B A3B](/tutorials/qwen-4-35b-a3b-benchmarks/) anchor single-workstation local deployments.

Reading any **open weight llm leaderboard** in late 2026 requires filtering out "announced open" models whose weights are not downloadable yet. [MiniMax M4](/tutorials/minimax-m4-benchmark/) (announced December 3; 41/43 on Plotly), GLM 5.4 (December 2; 39/43), and Step 5 (38/43) all promise future weight releases after safety reviews, while [Qwen4 Max](/tutorials/qwen4-max-benchmarks/) (334.45 AA Progress) remains closed API-only. Until weights are actually published, Plotly and Artificial Analysis exclude those checkpoints from the open-weight frontier—a distinction that prevents teams from planning self-hosted deployments around models they cannot download.

| Open-weight model (origin) | Weights public | AA Progress Index v1 | Plotly DataAnalyticsBench | 4-bit memory footprint | Primary fit |
|---|---|---|---|---|---|
| **Kimi K3.1 Pro** (China) | Nov 4, 2026 | **337.33** | **42/43** ($13.47, 2.5 min) | ~1.56–1.7 TB (multi-GPU server) | Highest general open-weight ceiling |
| **Tencent Hy4** (China) | Nov 2026 | **325.75** | **42/43** ($2.11, 117 s) | ~462 GB (NVIDIA DGX Station) | Best open cost-accuracy frontier at 42/43 |
| **Amazon Ergo** (U.S.) | Dec 1, 2026 | **323.43** | **40/43** ($4.21, 31 s) | Fits DGX Station (1.1T/55B active) | Top U.S. open-weight model; fast hosted pickup |
| **DeepSeek V4.1 Flash 1017** (China) | Oct 17, 2026 | **321.20** | 36/43 base ($0.46, 21 s) | Multi-GPU / ~30 OpenRouter hosts | Ultra-low-cost API baseline; strong RL fine-tune base |
| **GLM-5.3** (China) | Aug 18, 2026 | **319.91** | 38/43 (Flash, $0.69, 87 s) | Two DGX Stations ([NVFP4 guide](/tutorials/glm-5-3-nvfp4/)) | Top open Cyber ECI score (160) |
| **MiniMax M3.1 Flash** (China) | Oct 23, 2026 | **316.57** | **41/43** ($4.09, ~3 min) | Fits 512 GB Mac Studio | High analytics recall; slow token generation |
| **Inkling 2 Small** (U.S.) | Nov 12, 2026 | — | **39/43** ($1.81, 13 s) | Mid-tier local / hosted ([details](/tutorials/inkling-2-small/)) | Fastest high-accuracy open model on Plotly |
| **Qwen 3.8 27B** (China) | Aug 2026 | — | **38/43** ($1.71, 53 s) | Fits **64 GB Mac mini** | Best accuracy on a single 64 GB desktop |
| **Qwen 4 35B A3B** (China) | Dec 4, 2026 | — | **34/43** ($0.15, 15 s) | 21–25 GB at 4-bit (SSD-offloaded table) | Cheapest fast local-capable Apache 2.0 MoE |

*Sources: Artificial Analysis Progress Index v1 embedded scores (highest effort variant), Plotly DataAnalyticsBench (updated Dec 4, 2026), and AgentsPulse model audits. Dashes mark models not yet listed in the AA Progress Index v1 export.*

For U.S.-origin open weights specifically, developer adoption moved quickly once a model crossed the 320 Progress Index line: OpenRouter reported on December 4, 2026 that Amazon Ergo recorded the strongest first three days of paid token usage (excluding free and BYOK traffic) of any American open-weight model launched in 2026. Even so, the capability table shows a clear geographic split: Chinese labs (Moonshot, Tencent, DeepSeek, Z.ai, MiniMax, Alibaba) still populate five of the top six open-weight slots, while U.S. labs—aside from Amazon Ergo and Thinking Machines' [Inkling 2 Small](/tutorials/inkling-2-small/)—mostly keep flagship weights closed (Anthropic, OpenAI, Google, and Meta's Muse Wonder).

## Open weight models vs closed weight models: how far behind are they? {#open-weight-models-vs-closed-weight-models-lag}

Comparing **open weight models vs closed weight models** on a single longitudinal scale puts the top open-weight leader **93 days (~3 months)** behind the proprietary frontier as of December 3, 2026, and the top U.S. open-weight model **177 days (~6 months)** behind. Across domain-specific tests, that gap compresses to roughly **2 months** in short-horizon SQL analytics and stretches to **6–7 months** in cybersecurity.

To make multi-year comparisons valid even as individual benchmarks retire, Artificial Analysis built its **Progress Index v1** (launched October 2026) using Item Response Theory (IRT), anchored so `o3-mini (high)` scores 220 and `GPT-5.5 (xhigh)` scores 320. Each model is represented by its highest-scoring reasoning-effort variant across current and retired evaluations, including private question sets. Using that index, Sebastian Raschka measured the release-day lag from May 2024 to December 2026: take the day an open-weight model's weights went public, then count backward to the first day a publicly available proprietary model matched or beat its score.

<img src="/images/best-open-weight-models/raschka-open-weight-lag.webp" alt="Stepped timeline chart and December 3, 2026 summary table by Sebastian Raschka showing open-weight model lag in days against the proprietary frontier on Artificial Analysis Progress Index v1 from May 2024 to December 2026" width="1410" height="1748" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Longitudinal open-weight lag measured on Artificial Analysis Progress Index v1 (May 2024 – Dec 2026), with the December 3, 2026 snapshot showing Kimi K3.1 Pro 93 days behind Claude Fable 5.2's frontier via Fable 5.1 and Amazon Ergo 177 days behind via Fable 5. Source: [Sebastian Raschka](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html).*

Three structural patterns stand out from the raw Progress Index v1 numbers:

- **The release-day lag oscillated between 2 and 6 months rather than shrinking smoothly.** Llama 3.1 405B launched 71 days behind (164.03), DeepSeek-R1 130 days behind (209.00), gpt-oss-120b 133 days behind (239.76), Kimi K2 Thinking 91 days behind (264.17), Kimi K2.5 173 days behind (269.70), Kimi K3 95 days behind (319.82), Kimi K3.1 Pro 64 days behind on November 4 (337.33, matching September 1's Claude Fable 5.1 at 343.23), and Amazon Ergo 175 days behind on December 1 (323.43, matching June 9's Claude Fable 5 at 330.39). Gemma 4 31B's 351-day lag (252.70) reflects its compact 31B size class rather than a trillion-parameter flagship attempt.
- **Public-date lags understate private lab leads.** As Raschka notes on the chart and Hacker News engineers emphasized in the 626-comment thread, counting from public API dates misses internal checkpoints—for example, Anthropic previewed Claude Mythos on April 7, two months before Fable 5 opened on June 9 (and briefly paused before resuming July 1). By December 3, the open frontier was also already 29 days older than Kimi K3.1 Pro's November 4 weights drop, stretching its live lag from 64 days to 93 days while [Claude Fable 5.2](/tutorials/claude-fable-5-2/) (367.60), [GPT-6.2 Astra](/tutorials/gpt-6-2-benchmarks/) (364.78), and Gemini 4 Neon (360.62) pulled the closed ceiling 23–30 points higher.
- **Methodological choices alone move the estimate by 2 months.** In its May 29, 2026 [Epoch Capabilities Index (ECI)](https://epoch.ai/data-insights/open-closed-eci-gap) study covering January–May 2026, Epoch AI found an average open-weight lag of **4 months** (8 ECI points, 90% CI 7–11), slightly wider than the 3-month average from January 2023 to October 2025. Switching from Epoch's 5% paired-bootstrap non-inferiority threshold to strict point-estimate parity expands the exact same dataset's average lag from **4 months to 6 months**.

Domain specialization widens the spread further. On Plotly's 43-question DataAnalyticsBench, the open-weight lag narrowed from 3–9 months across 2025 to roughly **2 months** in fall 2026: MiniMax M3.1 Flash hit 41/43 just 49 days after GPT-6 Astra cleared that bar on September 4, and Kimi K3.1 Pro hit 42/43 at 59 days. In contrast, Epoch AI's October 16, 2026 **Cyber ECI** (35 cybersecurity benchmarks across 57 models) places top open-weight performer Z.ai GLM-5.3 at **160** (based on three CAISI benchmarks)—ahead of March 2026's GPT-5.4, behind April 2026's Claude Mythos Preview and GPT-5.5, and **6–7 months** behind the closed cyber frontier held jointly by Claude Opus 5.5 and GPT-6 Astra at **171**.

<img src="/images/best-open-weight-models/epoch-cyber-eci-gap.webp" alt="Epoch AI Cyber ECI step chart from January 2025 to October 2026 showing closed-weight frontier models reaching 171 with Claude Opus 5.5 while open-weight GLM-5.3 reaches 160, trailing by 6 to 7 months" width="1600" height="1513" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Cybersecurity capability gap on Epoch AI's Cyber ECI (35 benchmarks, October 2026 update): open-weight GLM-5.3 sits 6–7 months behind the closed-weight frontier, roughly double the general-capability lag. Source: [Epoch AI](https://epoch.ai/data-insights/open-closed-cyber-eci-gap) (CC-BY).*

## Open weight models benchmark audit: MaxxBench generalization drops {#open-weight-models-benchmark-generalization}

Any **open weight models benchmark** comparison runs into a sharper question raised by both Epoch AI and production coding teams: do open-weight checkpoints match closed frontier models when familiar tasks change slightly? On unLAP's **MaxxBench**, the answer splits cleanly between top Anthropic/OpenAI flagships and most high-scoring open-weight coding models.

MaxxBench takes 89 medium-duration feature-implementation tasks from DeepSWE and makes small, realistic requirement or interface changes—such as requiring lowercase browser report filenames (`chrome.xml` instead of `Chrome.xml`) or switching FastAPI timestamps to UTC with a trailing `Z`. Across all 89 tasks, the revised reference patches grow by a median of just **17 lines (3.5%)**. Yet unLAP's leaderboard across 21 model configurations shows large divergence between original DeepSWE scores and mutated MaxxBench pass rates:

| Model (effort) | Weights | DeepSWE baseline | MaxxBench score | Score drop | Mean cost / attempt |
|---|---|---:|---:|---:|---:|
| Claude Opus 5.5 (`max`) | Closed | 74.2% | **76.4%** | **−2.2 pp** | $16.18 |
| GPT-6 Astra (`xhigh`) | Closed | 74.1% | **71.9%** | **2.2 pp** | $4.38 |
| Gemini 4 Argon (`high`) | Closed | 77.9% | 69.7% | 8.2 pp | $3.68 |
| GPT-5.6 Sol (`max`) | Closed | 72.7% | 69.1% | 3.6 pp | $5.95 |
| Claude Sonnet 5.5 (`max`) | Closed | 71.0% | 66.9% | 4.1 pp | $10.52 |
| Claude Haiku 5.5 (`max`) | Closed | 59.9% | 59.8% | **0.1 pp** | $2.83 |
| **DeepSeek V4.1 Flash 1017** (`max`) | **Open** | **77.0%** | **59.0%** | **18.0 pp** | **$0.26** |
| Qwen 4 Max (`xhigh`) | Closed | 75.7% | 57.9% | 17.8 pp | $1.50 |
| **GLM-5.3** (`max`) | **Open** | 69.0% | **56.7%** | **12.2 pp** | $5.56 |
| **DeepSeek V4.1 Flash** (`max`) | **Open** | 74.2% | **55.6%** | **18.6 pp** | $0.62 |
| **GLM-5.3 Flash** (`max`) | **Open** | 63.4% | **55.1%** | **8.3 pp** | $0.73 |
| Gemini 3.8 Flash (`high`) | Closed | 73.8% | 53.4% | 20.5 pp | $2.53 |
| GPT-5.6 Luna (`max`) | Closed | 67.2% | 46.1% | 21.1 pp | $0.53 |
| **Qwen3.8 Flash Next** (`xhigh`) | **Open** | 58.7% | **46.1%** | **12.6 pp** | $0.36 |
| **DeepSeek V4 Flash 0731** (`max`) | **Open** | 53.3% | **28.1%** | **25.2 pp** | $0.58 |

*Source: [unLAP MaxxBench Leaderboard](https://maxxbench.unlap.ai/) (89 mutated DeepSWE tasks, Oct–Nov 2026). Score drop equals DeepSWE baseline minus MaxxBench score; negative values indicate higher pass rates on MaxxBench.*

Two patterns keep this comparison grounded in the actual numbers:

- **Flagship closed models hold their coding scores under spec drift, while tested open models fall 8–25 points.** On DeepSWE alone, DeepSeek V4.1 Flash 1017 (77.0%) beats Claude Opus 5.5 (74.2%) by 2.8 points; after 17-line requirement mutations, Opus 5.5 leads by **17.4 points** (76.4% vs 59.0%). Even Claude Haiku 5.5 (59.8%, 0.1 pp drop) edges out DeepSeek V4.1 Flash 1017 despite starting 17.1 points lower on DeepSWE. That directly corroborates Epoch AI's warning that public benchmark indexes can understate the real closed-vs-open gap when open models hillclimb harder on public suites.
- **High benchmaxxing drop also appears in closed mid-tier and budget models.** Closed checkpoints such as Qwen 4 Max (17.8 pp drop), Gemini 3.8 Flash (20.5 pp), GPT-5.6 Luna (21.1 pp), and Step 5 Preview (25.0 pp) fall just as steeply as open-weight models. Meanwhile, DeepSeek V4.1 Flash 1017 still costs **$0.26 per attempt**—62x cheaper than Opus 5.5 ($16.18)—meaning teams that can afford retries and automated test suites often prefer running multiple cheap open-weight passes before escalating to a closed frontier model.

## Open weight LLM hosted cost and speed vs closed APIs {#open-weight-llm-cost-and-speed}

Once total reasoning tokens per task are counted, an **open weight llm** loses its automatic price and speed edge over closed APIs. On Plotly's 65-model DataAnalyticsBench (run via OpenRouter through December 4, 2026), small closed models match open list prices at **$0.10 input / $0.50 output** per million tokens, and closed reasoning models occupy most of the top-accuracy cost-and-latency frontier.

Per-token list prices still show a wide spread at the top tier—DeepSeek V4.1 Flash lists at $0.10/$0.50 per million tokens compared with $4/$20 for [Claude Opus 5.5](/tutorials/claude-opus-5-5-pricing/)—but total run cost depends on how many tokens a model writes to reach an answer. Because verbose open-weight reasoning models generate far more output tokens (MiniMax M3.1 Flash writes roughly 32,000 tokens per analytics question), their per-task cost and latency climb rapidly:

| Model | Weights | DataAnalyticsBench | Cost (full 43-task run) | Median time / question |
|---|---|---:|---:|---:|
| **Tencent Hy4 flash** | Open | **39 / 43** | **$0.13** | 29 s |
| GPT-6 Luna | Closed | 38 / 43 | **$0.13** | 18 s |
| **Qwen 4 35B A3B** | Open | 34 / 43 | $0.15 | 15 s |
| **MiMo-V2.6-Flash-MOPD** | Open | 36 / 43 | $0.35 | **8.4 s** |
| Claude Haiku 5.5 | Closed | 37 / 43 | $0.38 | 14 s |
| **DeepSeek V4.1 Flash** | Open | 36 / 43 | $0.46 | 21 s |
| **Inkling 2 Small** | Open | 39 / 43 | $1.81 | 13 s |
| **Tencent Hy4** | Open | **42 / 43** | **$2.11** | 117 s |
| GPT-6.1 Sol | Closed | **43 / 43** | **$2.61** | **18 s** |
| **Amazon Ergo** | Open | 40 / 43 | $4.21 | 31 s |
| **MiniMax M3.1 Flash** | Open | 41 / 43 | $4.09 | ~3 min |
| Gemini 4 Hydrogen | Closed | **43 / 43** | $6.36 | 32 s |
| **Kimi K3.1 Pro** | Open | **42 / 43** | $13.47 | 2.5 min |
| Claude Fable 5.2 | Closed | **43 / 43** | $35.74 | 40 s |

*Source: [Plotly Open Models vs. Closed Models in 2026](https://plotly.com/blog/open-models-vs-closed-models-2026/) (OpenRouter runs, updated Dec 4, 2026). Models with announced-but-unreleased weights—MiniMax M4 (41/43, $3.52, 50 s), GLM 5.4 (39/43, $6.40, 21 s), and Step 5 (38/43, $3.16, 32 s)—are omitted from the open-weight tier until weights ship.*

<img src="/images/best-open-weight-models/plotly-cost-accuracy-frontier.webp" alt="Plotly DataAnalyticsBench scatter plot showing open-weight models plotted by full-run USD cost on a log scale against percentage of 43 data analytics tasks passed, highlighting the open-weight Pareto frontier through Hy4 flash and Hy4" width="1920" height="1360" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Cost-accuracy Pareto frontier for open-weight models on Plotly DataAnalyticsBench (43 tasks, 19.9M-row warehouse): Tencent Hy4 flash ($0.13, 39/43) and Tencent Hy4 ($2.11, 42/43) define the sharpest open-weight price-performance curve. Source: [Plotly](https://plotly.com/blog/open-models-vs-closed-models-2026/).*

Two exceptions stand out on the open-weight side: **Tencent Hy4** ($2.11 for 42/43) is the cheapest model at 42/43—open or closed—and Xiaomi's **MiMo-V2.6-Flash-MOPD** (309B total, 15B active; $0.35, 36/43) is the fastest model on Plotly's board at **8.4 seconds** per question. On the closed side, **GPT-6.1 Sol** hits 43/43 for **$2.61** in 18 seconds—5.2x cheaper and more than 8x faster than Kimi K3.1 Pro ($13.47, 2.5 minutes) for one extra correct answer. And because open models are hosted by ~30 competing independent providers (Together, Fireworks, DeepInfra, CoreWeave) on OpenRouter, their low per-token pricing reflects competitive serving economics rather than vendor subsidies—DeepSeek reported in March 2025 a theoretical 545% gross return on GPU serving costs at list price, while labs absorb training costs upfront.

## Self-hosting open weight models: hardware requirements and TCO {#self-hosting-open-weight-llm-hardware-tco}

Self-hosting the **best open weight models** in December 2026 pays off through data residency, behavioral stability, and custom fine-tuning rather than lower monthly spend against hosted APIs. Trillion-parameter flagship weights have pushed local parity far past consumer hardware, splitting self-hosted deployments into desktop workstations for 27B–35B models and datacenter GPU servers for frontier open weights.

At 4-bit quantization, hardware thresholds break down sharply by capability tier:

- **Single desktop ($2,000–$7,000):** A **64 GB Mac mini** runs [Qwen 3.8 27B](/tutorials/qwen-3-8-27b/) (38/43 on Plotly) or [Qwen 4 35B A3B](/tutorials/qwen-4-35b-a3b-benchmarks/) (21–25 GB at 4-bit via SSD-offloaded lookup tables), while a **128 GB NVIDIA DGX Spark** (~$6,950) fits Nemotron 3.5 Super VL. Interactive speed is the main constraint: Plotly estimates Qwen 3.8 27B on a desktop takes roughly **3.5 minutes per analytics question** versus under one minute hosted, making local desktops better suited to background batch workflows than live chat.
- **High-memory workstation ($90,000–$160,000):** An **NVIDIA DGX Station** (up to 748 GB unified memory) fits Tencent Hy4 (~462 GB at 4-bit) and Amazon Ergo (1.1T total, 55B active). For Apple silicon, Apple's October 15, 2026 MLX benchmarks ran Muse Spark Open (~493 GB at 4-bit) across two 512 GB M5 Ultra Mac Studios over Thunderbolt 5 RDMA at **~25 tok/s** (or **~37 tok/s** on four machines, with ~40 seconds time-to-first-token at 65k context).
- **On-prem GPU server ($350,000–$500,000+ per 8-GPU node):** Serving **Kimi K3.1 Pro** (2.8T total, 104B active, ~1.56–1.7 TB at 4-bit) requires an 8-GPU H200/B200 or B300 server node (two H200 nodes in higher precision or high-concurrency production).

Plotly's team-sizing calculation makes the rent-versus-buy math explicit. For **1,000 employees asking 10 questions per day** (~30 concurrent active requests), self-hosting requires **2 to 3 eight-GPU servers—$700,000 to $1.5 million upfront** before power, cooling, and engineering operations. Running the exact same annual query volume through OpenRouter costs roughly **$7,500/year** on GPT-6 Luna (38/43), **$22,000/year** on Claude Haiku 5.5 (37/43), **$150,000/year** on GPT-6.1 Sol (43/43), and **$300,000/year** on hosted Muse Spark Open (38/43). Even under heavy always-on background-agent load (1,000 concurrent agents), hardware reaches $10M–$25M upfront and takes 1–3 years just to break even against a hosted open model—while remaining far more expensive than a compact closed API.

Where open-weight models consistently win—even at a 3-month capability lag—is control that closed APIs cannot offer:

1. **Zero silent model drift:** Once weights are pinned internally, regulated pipelines and eval suites do not break from unannounced provider updates, quantization changes, or sudden deprecations.
2. **Hard data boundaries:** On-prem or single-tenant VPC hosting keeps proprietary codebases, financials, and regulated records inside your own network—whereas calling an open model on a multi-tenant third-party host sends prompts out just like a closed API.
3. **Targeted fine-tuning gains:** Open weights let teams close domain gaps directly. On Plotly's benchmark, Fireworks' **Ember-1** (a fine-tune of Kimi K3 trained to reason more concisely) jumped **+4 points** from 35 to 39/43, and **Particle-1** (an RL fine-tune of DeepSeek V4.1 Flash) jumped **+4 points** from 36 to 40/43 at $0.35 per run—narrowing the gap with frontier closed models on specific production workloads without waiting for the next base release.

For teams choosing between an open-weight model and a closed API in December 2026, the four benchmarks point to a clear split: use hosted APIs when cost-per-verified-task and spec-change reliability dominate (pairing a low-cost open pass like DeepSeek V4.1 Flash or Tencent Hy4 with a closed fallback like Claude Opus 5.5 or GPT-6.1 Sol), and budget for self-hosted open weights when data residency, pinned reproducibility, or custom domain fine-tuning is mandatory. Full site archive: [AgentsPulse Tutorials](/tutorials/).

## References {#references}

1. Sebastian Raschka, *[How Far Behind Are Open-Weight Models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html)* (Dec 3, 2026) — Artificial Analysis Progress Index v1 lag analysis (May 2024 – Dec 2026) and December 3, 2026 baseline table.
2. Artificial Analysis, *[Artificial Analysis Progress Index v1](https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index)* and *[Methodology](https://artificialanalysis.ai/methodology/progress-index)* (Oct–Dec 2026) — IRT capability scale, anchor definitions, and exact scores across 513 models.
3. Plotly, *[Open Models vs. Closed Models in 2026](https://plotly.com/blog/open-models-vs-closed-models-2026/)* (Nov 18, 2026; updated Dec 4, 2026) — 65-model DataAnalyticsBench accuracy, cost, latency, fine-tuning gains, and on-prem vs OpenRouter TCO analysis.
4. Epoch AI, *[Open models lag state-of-the-art closed models by 4 months](https://epoch.ai/data-insights/open-closed-eci-gap)* (May 29, 2026) and *[Open-weight models trail closed models in cyber capabilities by 6–7 months](https://epoch.ai/data-insights/open-closed-cyber-eci-gap)* (Oct 16, 2026) — ECI and Cyber ECI lag studies.
5. unLAP, *[MaxxBench Leaderboard & Research](https://maxxbench.unlap.ai/research/why-maxxbench)* (Oct 20 – Nov 19, 2026) — 89 mutated DeepSWE tasks measuring generalization and benchmaxxing drops across 21 model configurations.


