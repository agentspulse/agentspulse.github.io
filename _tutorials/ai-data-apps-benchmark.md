---
layout: article-sky
article_variant: research-review
lang: en
title: "AI Data Apps Benchmark: Deepnote's 250-Dashboard Test of Claude Code, Codex & Gemini"
seo_title: "AI Data Apps Benchmark: Claude Code vs Codex, Snowflake & Gemini"
description: "Deepnote Data Apps Benchmark audit across 250 AI data apps: Claude Code 3.46/5, Codex 2.0% data errors at $0.35, 29x harness spread, and AI judge splits."
keywords: "ai data apps, ai data analysis apps, deepnote ai, deepnote open source, deepnote data apps benchmark"
tags: [agent-harnesses, benchmarks, claude-code, codex, gemini-cli, data-apps]
categories: [frontier-research]
permalink: /tutorials/ai-data-apps-benchmark/
thumbnail: "/images/ai-data-apps-benchmark/cover.png"
og_image: "/images/ai-data-apps-benchmark/cover.png"
date: 2026-12-25
last_modified_at: 2026-12-25
author_name: "AgentsPulse Editorial Team"
cover_alt: "Deepnote Data Apps Benchmark chart showing serious issues across 250 working apps: Codex 6% (3 of 49), Claude Code 27% (13 of 49), Snowflake 40% (19 of 48), Gemini 56% (27 of 48), and Databricks 68% (32 of 47)"
cover_width: 1200
cover_height: 630
zoomable_images: true
review_eyebrow: "Agent harness benchmark audit"
research_scope: "Deepnote Data Apps Benchmark (Dec 22, 2026 · 250 apps across 5 harnesses & 50 tasks) · Embedded 95% CI, per-judge scores, and Holm-adjusted sign-test metadata · PageMantle Company Dataset v1.0.0 on Hugging Face (CC BY 4.0)"
scope_note: "We did not rerun the 250 dashboard generations independently. All scores, 95% intervals, cost/latency distributions, error classifications, and Holm-adjusted win-rate tests come from Deepnote's December 22, 2026 research release and embedded evaluation data, cross-checked against the public PageMantle dataset specification on Hugging Face. Deepnote sells collaborative data-app tooling; its benchmark is vendor-authored, though the 10.11 GB dataset and blind rating arena are public."
dek: "Only 17 of 250 AI data apps built by Claude Code, Snowflake Cortex Code, Codex, Gemini CLI, and Databricks Genie Code delivered all five expected business insights clearly without detected data errors—and 66 of 241 working dashboards shipped with silent numerical mistakes."
key_takeaways:
  - "Claude Code (Claude Opus 5.5) won Deepnote's Data Apps Benchmark at 3.46/5 (95% CI 3.25–3.63) and led all five human-rated facets, yet placed last in UX and accessibility (2.06/5) with 27 of 34 high-design apps failing mobile usability checks."
  - "Codex (GPT-6.2 Sol) placed third overall at 3.00/5 while occupying all three Pareto frontiers: $0.35 mean cost per app (13x cheaper than Gemini CLI at $4.62), 2.0% serious data error rate (1/49), and zero serious UX issues."
  - "Harness engineering changed error rates dramatically on identical weights: Claude Code and Snowflake Cortex Code both ran Claude Opus 5.5, yet Snowflake had five times as many serious data errors (20.8% vs. 4.1%), while Holm-adjusted sign testing (p = 0.240) shows their overall-score win-rate gap (65% vs. 35%) remains statistically uncertain on unseen tasks."
  - "Silent errors dwarfed crashes: 9 apps visibly failed, whereas 66 of 241 working apps (27.4%) contained 92 serious data errors—including Databricks turning $536,446 in cents into $53.6 million."
  - "Automated AI judges reversed the human winner: both GPT-6.2 Astra (3.12 vs. 2.90) and Claude Fable 5.2 (3.04 vs. 3.02) ranked Codex #1 over Claude Code, driven almost entirely by harsher AI slop-free penalties (−1.84 and −1.33 points vs. humans)."
article_toc:
  - id: "ai-data-apps-benchmark-results"
    label: "8-Facet Benchmark Results"
  - id: "ai-data-apps-cost-and-latency"
    label: "Cost, Latency & Pareto"
  - id: "ai-data-analysis-apps-accuracy"
    label: "Silent Data Errors & Harnesses"
  - id: "llm-as-a-judge-for-ai-data-apps"
    label: "AI Judges vs. Humans"
  - id: "deepnote-open-source-pagemantle-dataset"
    label: "PageMantle & Verification"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/agent-framework-harness-runtime-production/"
    title: "The Agent Framework Is Not the Runtime: Why Harnesses Are Taking Over Production"
    description: "Why the execution harness around tool calling and verification determines production reliability more than framework wrappers."
  - url: "/tutorials/coding-agents-finops-cost-per-successful-task/"
    title: "Coding Agents Enter the FinOps Era: Cost per Successful Task"
    description: "How unit economics shift when teams price agent runs by verified task completion instead of raw token rates."
  - url: "/tutorials/llm-as-a-judge-biases/"
    title: "LLM-as-a-Judge Biases: What HuB-J Found Across 25 Judge Models"
    description: "Systematic failure modes when frontier models grade outputs in place of human reviewers."
---

Across 250 **AI data apps** generated from 50 business prompts in Deepnote's December 22, 2026 Data Apps Benchmark, only 17 dashboards (6.8%) surfaced all five expected business insights clearly without detected data errors, and just 11 (4.4%) also cleared basic usability checks. Nine apps crashed or loaded blank; 66 working apps (27.4%) rendered convincing charts built on wrong numbers—including a Databricks dashboard that reported $536,446 in customer revenue as $53.6 million.

Deepnote evaluated five frontier agent harnesses—**Claude Code**, **Snowflake Cortex Code**, **Codex**, **Gemini CLI**, and **Databricks Genie Code**—against the same 10.11 GB simulated company dataset (**PageMantle**, spanning 11 business tools). Every agent started in an empty folder, queried records through a shared Model Context Protocol (MCP) interface, and shipped a single offline HTML file. Examining the full 8-facet score matrix alongside the benchmark's collapsed statistical notes reveals three sharp trade-offs that surface summaries miss: **Claude Code** leads human preference at 3.46/5 but finishes last on mobile UX, **Codex** dominates cost ($0.35/app) and data accuracy (2.0% error rate) and wins when AI models judge the apps, and even the 30-percentage-point same-model win-rate lead of Claude Code over Snowflake loses statistical significance once Holm multiple-testing correction is applied (`p = 0.240`).

## AI Data Apps Benchmark Results: Claude Code vs. Snowflake, Codex, Gemini, and Databricks {#ai-data-apps-benchmark-results}

Claude Code ranked first overall at **3.46 out of 5** (95% CI 3.25–3.63), ahead of Snowflake Cortex Code (**3.15**), Codex (**3.00**), Gemini CLI (**2.99**), and Databricks Genie Code (**2.58**). No harness crossed 3.5 out of 5—a D+ ceiling across the field—and no single platform led both human review and automated verification.

Human raters inspected each app blind in a browser across five subjective dimensions: Clarity, Content and analysis, Interactivity, Design, and AI slop-free polish. Automated pipelines graded three objective dimensions: Insights coverage (how many of five undisclosed business questions the app answered), Data quality (re-verifying figures against source tables, including after filter changes), and UX and accessibility (keyboard navigation, text contrast, 200% zoom, and 390 px phone layout). All eight facets carried equal weight in the 0–5 composite score, with failed or blank apps scored as zero.

| Agent Harness | Underlying Model | Overall Score (95% CI) | Clarity | Content | Interactivity | Design | AI Slop-Free | UX & A11y | Data Quality | Insights Coverage | Failed Apps |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **Claude Code** | Claude Opus 5.5 | **3.46** (3.25–3.63) | **4.14** | **3.60** | **3.51** | **3.81** | **3.99** | 2.06 | 3.42 | 65.2% (3.26) | 1 / 50 |
| **Snowflake Cortex Code** | Claude Opus 5.5 | 3.15 (2.92–3.35) | 3.94 | 3.08 | 3.14 | 3.17 | 3.53 | 2.38 | 3.04 | 64.4% (3.22) | 2 / 50 |
| **Codex** | GPT-6.2 Sol | 3.00 (2.81–3.18) | 3.52 | 2.67 | 2.84 | 2.97 | 2.67 | **2.92** | **3.70** | 60.8% (3.04) | 1 / 50 |
| **Gemini CLI** | Gemini 4 Carbon | 2.99 (2.74–3.21) | 3.31 | 3.48 | 2.99 | 3.34 | 2.92 | 2.22 | 2.38 | **69.6%** (3.48) | 2 / 50 |
| **Databricks Genie Code** | OpenAI (undisclosed) | 2.58 (2.35–2.78) | 3.78 | 2.50 | 2.16 | 2.61 | 2.98 | 2.60 | 2.18 | 45.2% (2.26) | 3 / 50 |

*Source: Deepnote Data Apps Benchmark (Dec 22, 2026), main results table and embedded 95% bootstrap intervals (`n = 50` apps per platform; Clarity `n = 40–48` because zero-insight apps omit clarity).*

<img src="/images/ai-data-apps-benchmark/facet-scores-matrix.png" alt="Deepnote Data Apps Benchmark heatmap comparing Claude Code, Snowflake, Codex, Gemini, and Databricks across Overall score, five human-rated facets, and three automated checks" width="2210" height="1084" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Eight-facet score breakdown showing the split between human-rated polish (all five led by Claude Code) and automated checks (UX and Data quality led by Codex; Insights coverage led by Gemini). Figure: Deepnote Research.*

### How Deepnote AI Scored 250 Offline Dashboards Across Eight Facets

Deepnote paired blind task prompts with strict score caps so a single deceptive metric could not hide behind attractive styling. Before running any agent, researchers wrote five hidden business questions for each one-sentence prompt—such as "Build a customer support performance dashboard"—and recorded which tables across PageMantle's 11 services answered them. Across 1,250 total possible answers (5 questions × 250 apps), automated checks found **763**; on **27 of the 50 tasks**, even the most complete dashboard missed at least one core question.

Coverage and clarity were decoupled deliberately: an app answering four of five hidden questions earned 4/5 on Insights coverage, while Clarity scaled by the share of those found answers visible at a glance. On Content, Interactivity, Design, UX, and Data quality, one minor defect capped a facet at 4/5 (multiple minor defects at 3/5), one serious issue capped it at 2/5, and multiple serious issues capped it at 1/5. Any app that failed to load or showed fabricated numbers in its run log without querying data scored zero overall. For example, on Task 020 (customer support), Codex answered all five hidden questions with custom date filters and thread drill-downs (3.88/5 overall), whereas Claude Code built a customer-satisfaction trend chart that never measured team response times (0/5 insights coverage).

## AI Data Apps Cost and Latency: Codex vs. Claude Code and Gemini Pareto Frontier {#ai-data-apps-cost-and-latency}

Codex delivered the strongest unit economics in the benchmark, averaging **$0.35 per app** ($0.12 per score point) with a **4m 11s** median build time—13 times cheaper and over six times faster than Gemini CLI ($4.62 mean cost, 26m 27s median) for virtually identical overall scores (3.00 vs. 2.99).

Deepnote priced every generation at standard vendor API rates and tracked median, mean, and 90th-percentile (P90) spend and runtime. Across all 50 prompts, Codex cost **$17.46** total and remained the cheapest harness on every single task. Gemini CLI's 50 runs cost **$231**, exceeding the **$196** spent on all other 200 apps combined.

| Agent Harness | Mean Cost / App | Median / P90 Cost | Cost per Score Point | Median Build Time | P90 Build Time | On Cost–Score Pareto Frontier? |
|---|---|---|---|---|---|---|
| **Codex** | **$0.35** | $0.32 / $0.48 | **$0.12** | 4m 11s | **6m 14s** | Yes (all 3 frontiers) |
| **Databricks Genie Code** | $0.85 | $0.79 / $1.20 | $0.33 | **3m 20s** | 6m 52s | Dominated on cost–score |
| **Claude Code** | $1.23 | $1.13 / $1.86 | $0.36 | 5m 44s | 8m 33s | Yes (cost–score & time–score) |
| **Snowflake Cortex Code** | $1.49 | $1.45 / $2.02 | $0.47 | 7m 14s | 20m 28s | Dominated |
| **Gemini CLI** | $4.62 | $3.73 / $6.89 | $1.54 | 26m 27s | 39m 38s | Dominated |

*Source: Deepnote Data Apps Benchmark (Dec 22, 2026) and embedded cost/latency distribution records. Target build time in the study design was 3 minutes; Gemini's longer runs were not penalized in overall scores.*

<img src="/images/ai-data-apps-benchmark/cost-vs-score-pareto.png" alt="Log-scale Pareto frontier scatter plot of mean cost per app versus overall score showing Codex ($0.35, 3.00) and Claude Code ($1.23, 3.46) on the frontier while Databricks, Snowflake, and Gemini are dominated" width="2210" height="1137" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Mean cost per app (log scale) vs. overall score. Codex and Claude Code define the cost–score frontier; Snowflake, Databricks, and Gemini sit strictly behind it. Figure: Deepnote Research.*

Three operational details stand out when sizing agent spend using the [cost-per-successful-task FinOps framing](/tutorials/coding-agents-finops-cost-per-successful-task/):

- **What the extra $0.88 buys with Claude Code**: Moving from Codex ($0.35) to Claude Code ($1.23) multiplies cost by 3.5x and adds 93 seconds at the median in exchange for a 15% lift in overall score (+0.45 points) and much stronger executive presentation (Design 3.81 vs. 2.97; AI slop-free 3.99 vs. 2.67).
- **Where waiting stops paying off**: Databricks finished fastest (3m 20s median) but suffered the lowest score (2.58). Codex added 51 seconds for +0.42 points, and Claude Code added 93 seconds for another +0.45 points. Beyond Claude Code's 5m 44s median, the time–score frontier ends: both Snowflake (7m 14s, P90 20m 28s) and Gemini CLI (26m 27s, P90 39m 38s) took longer and scored lower.
- **Why Gemini's coverage lead did not pay off**: Gemini found 22 more hidden answers than Codex across 50 prompts (174/250 vs. 152/250), but spent over 22 extra minutes per median task and introduced serious data errors in more than half of its working apps—neutralizing the extra retrieval work.

<p><strong>Routing across multiple model backends.</strong> Benchmarks like this show teams often pair a low-cost OpenAI coding harness for bulk data verification with an Anthropic frontier model for high-polish dashboards—or compare Google endpoints side by side as pricing shifts. If you want one API billing endpoint across Anthropic, OpenAI, and Google models instead of maintaining separate vendor accounts, a unified gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=ai-data-apps-benchmark"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> is one option.</p>

## AI Data Analysis Apps Accuracy: Why 27.4% of Working Dashboards Had Serious Data Errors {#ai-data-analysis-apps-accuracy}

Serious numerical errors in generated **AI data analysis apps** appeared seven times more often than outright build failures: 9 of 250 apps visibly broke, whereas **66 of 241 working apps (27.4%)** contained at least one serious data error—92 distinct errors in total.

Deepnote separated serious data errors (wrong or unsupported answers that change a business decision) from minor defects (such as an export dropping a decimal place while preserving the value). Across all 92 serious errors logged during source-record verification, failures clustered into six concrete modes:

- **Calculation mistakes (21)** — wrong unit scaling, aggregation errors, or broken arithmetic formulas.
- **Wrong records selected (20)** — querying an unrelated table, ignoring status transitions, or mixing sales and support rows.
- **Made-up estimates (15)** — extrapolating metrics without backing rows.
- **Broken interactive filters (15)** — charts that looked accurate on initial load but diverged from source tables once a user filtered by date or category.
- **Incomplete data (13)** — truncating totals (such as summing only the top 45 active vendors and dropping over $3,500 in monthly spend).
- **Invented values or conclusions (8)** — hardcoding plausible numbers with no query trail.

The platform spread spanned nearly 30x between the most and least accurate harnesses:

| Agent Harness | Working Apps Tested | Apps with ≥1 Serious Data Error | Serious Data Error Rate | Apps with ≥1 Serious Issue (Any Facet) | Serious Issues per 100 Tested Apps |
|---|---|---|---|---|---|
| **Codex** | 49 | **1** | **2.0%** | **6%** (3 / 49) | **6.1** (0.0 UX · 2.0 Data) |
| **Claude Code** | 49 | 2 | 4.1% | 27% (13 / 49) | 34.7 (24.5 UX · 6.1 Data) |
| **Snowflake Cortex Code** | 48 | 10 | 20.8% | 40% (19 / 48) | 58.3 (22.9 UX · 22.9 Data) |
| **Gemini CLI** | 48 | 25 | 52.1% | 56% (27 / 48) | 116.7 (16.7 UX · 77.1 Data) |
| **Databricks Genie Code** | 47 | 28 | 59.6% | 68% (32 / 47) | 142.6 (8.5 UX · 85.1 Data) |

*Source: Deepnote Data Apps Benchmark (Dec 22, 2026). Working apps exclude the 9 failed/blank builds. A single dashboard can accumulate multiple serious issues across UX, Data quality, Content, Interactivity, and Design.*

<img src="/images/ai-data-apps-benchmark/serious-data-error-rates.png" alt="Horizontal bar chart of serious data error rates across working apps: Codex 2.0% (1 of 49), Claude Code 4.1% (2 of 49), Snowflake 20.8% (10 of 48), Gemini 52.1% (25 of 48), and Databricks 59.6% (28 of 47)" width="2210" height="1189" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Share of working dashboards with at least one serious data error. Codex (2.0%) and Claude Code (4.1%) sit an order of magnitude below Snowflake (20.8%), Gemini (52.1%), and Databricks (59.6%). Figure: Deepnote Research.*

Four named examples from Deepnote's error audit illustrate why visual inspection alone fails:

1. **Databricks Genie Code (cents-as-dollars unit error)**: The dashboard accurately identified all 353 customers who resubscribed, then rendered Stripe amounts stored in cents directly as dollars—turning **$536,446** into **$53.6 million**.
2. **Snowflake Cortex Code (incomplete event-state filtering)**: The app flagged **189** website publishing jobs as failed after seeing error rows in logs, even though all 189 jobs subsequently retried and succeeded.
3. **Claude Code (cosmetic currency switcher)**: A meeting cost calculator let users toggle between USD, EUR, and GBP by swapping the currency prefix while leaving the numeric value unchanged.
4. **Gemini CLI (fabricated defaults)**: The dashboard assigned an identical **4.2** customer satisfaction score to 12 companies that had no satisfaction records in the database.

Filtering all 250 apps through four strict production criteria—runs without error, covers all five insights, makes every answer clear at a glance, has no detected data errors, and has no serious UX defects—leaves a steep drop-off: 9 could not be evaluated, 66 hit serious data errors, 125 missed insights, 31 were unclear at a glance, 2 had minor data errors only, and 6 of the remaining 17 failed usability checks, leaving **11 apps (4.4%)** across all five platforms.

### Agent Harness vs. Model: Same-Model Tests and Statistical Limits

Running identical model weights inside two different harnesses separated error rates by **5x**: both Claude Code and Snowflake Cortex Code ran **Claude Opus 5.5** (see our [Claude Opus 5.5 pricing and effort breakdown](/tutorials/claude-opus-5-5-pricing/)), yet Snowflake produced serious data errors in **20.8%** of working apps (10/48) compared with **4.1%** for Claude Code (2/49). Claude Code also cost less ($1.23 vs. $1.49), ran 90 seconds faster at the median (5m 44s vs. 7m 14s), and delivered **7** apps that answered all five questions clearly with zero detected data errors against **0** for Snowflake (both built 14 apps with 5/5 coverage). This reinforces why [the agent harness acts as the real production runtime](/tutorials/agent-framework-harness-runtime-production/) and why [removing harness anti-patterns](/tutorials/unhobbling-agent-harnesses/) often yields larger reliability gains than swapping base models.

Deepnote's collapsed statistical robustness note adds an essential boundary that headline summaries overlook. Across all 50 prompts, Claude Code won **76.25%** of pairwise matchups overall (150 wins, 5 ties, 45 losses; 65% against Snowflake at 32–17–1, 71% vs. Gemini, 79% vs. Codex, and 90% vs. Databricks). After applying a two-sided exact sign test with Holm multiple-testing correction across all ten pairs at the 5% level, four leads stayed statistically significant: Claude Code over Codex, Gemini, and Databricks, plus Snowflake over Databricks. For **Claude Code versus Snowflake**, the p-value rose from **0.044** unadjusted to **0.240** after Holm adjustment—meaning the magnitude and direction of the overall-score gap on unseen prompts remain uncertain, even though both Bradley–Terry and Thurstone–Mosteller models preserved the exact 1-to-5 ordering and 300 random 40-prompt subsamples kept Claude Code #1, Snowflake #2, and Databricks #5 in every draw (with Gemini #3 in 251 subsets, Codex #3 in 41, and 8 ties).

Similarly, Codex ([GPT-6.2 Sol benchmarks](/tutorials/gpt-6-2-benchmarks/)) beat Databricks 31–16–3 and posted a **29x lower** serious data error rate (2.0% vs. 59.6%), yet Databricks Genie Code did not disclose which OpenAI checkpoint it used—so that 29x spread reflects both harness behavior and an undisclosed model difference.

### Visual Polish vs. Mobile UX: Why High-Design Dashboards Still Fail

High visual design scores predicted neither numerical accuracy nor mobile usability. Across the benchmark, **one in six apps rated 4/5 or higher for design** still reported a wrong or unsupported answer. Even sharper was the split inside Claude Code's own portfolio: Claude Code ranked **#1 in Design (3.81)** and **#5 in UX and accessibility (2.06)**, with **27 of its 34 apps** rated ≥4 on design scoring **≤2** on automated UX checks (24.5 serious UX issues per 100 apps).

In Deepnote's billing-forecast example, Claude Code rendered cleanly on a 1,240 px desktop viewport, then stayed fixed at **788 px wide** on a 390 px phone screen—pushing interactive controls off-screen. By contrast, Codex led automated UX and accessibility (**2.92**) and logged **zero** serious UX issues across 49 working apps, even though human reviewers scored its visual design fourth (2.97).

## LLM-as-a-Judge for AI Data Apps: Why GPT-6.2 Astra and Claude Fable 5.2 Picked Codex {#llm-as-a-judge-for-ai-data-apps}

Replacing human reviewers with frontier AI judges reversed the top of the leaderboard: both **GPT-6.2 Astra** (3.12 vs. 2.90) and **Claude Fable 5.2** (3.04 vs. 3.02) ranked **Codex #1** ahead of human favorite Claude Code, driven almost entirely by harsher penalties on the `AI slop-free` facet.

Deepnote had GPT-6.2 Astra and Claude Fable 5.2 open each dashboard in a real browser and score the same five subjective facets humans graded, then merged those scores with the three automated checks. Four of five harnesses dropped under AI judging; only Codex rose:

| Agent Harness | Human Overall (Rank) | GPT-6.2 Astra Overall | Claude Fable 5.2 Overall | AI Judge Mean (Rank) | Shift (AI Mean − Human) |
|---|---|---|---|---|---|
| **Codex** | 3.00 (#3) | **3.12** | **3.04** | **3.08 (#1)** | **+0.08** (#3 → #1) |
| **Claude Code** | **3.46 (#1)** | 2.90 | 3.02 | 2.96 (#2) | −0.49 (#1 → #2) |
| **Snowflake Cortex Code** | 3.15 (#2) | 2.80 | 2.89 | 2.84 (#3) | −0.31 (#2 → #3) |
| **Gemini CLI** | 2.99 (#4) | 2.81 | 2.77 | 2.79 (#4) | −0.20 (#4 → #4) |
| **Databricks Genie Code** | 2.58 (#5) | 2.44 | 2.40 | 2.42 (#5) | −0.16 (#5 → #5) |

*Source: Deepnote Data Apps Benchmark (Dec 22, 2026) and embedded per-judge score records (`GPT-6.2 Astra` and `Claude Fable 5.2`).*

<img src="/images/ai-data-apps-benchmark/ai-judges-vs-humans.png" alt="Dumbbell chart comparing human overall scores against average AI judge scores across five platforms, showing Codex moving from #3 to #1 (+0.08) while Claude Code drops from #1 to #2 (-0.49)" width="2210" height="1218" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Human overall scores vs. two-model AI judge averages. Codex rises from #3 to #1 while every other harness drops. Figure: Deepnote Research.*

Inspecting per-facet deltas explains the inversion. On Clarity, Content, Interactivity, and Design, both AI judges stayed within **±0.23 points** of human reviewers (Astra: +0.21 Clarity, −0.08 Content, −0.15 Interactivity, +0.23 Design; Fable: −0.04, −0.18, +0.04, −0.11). On **AI slop-free**, however, GPT-6.2 Astra scored **1.84 points below humans** and Claude Fable 5.2 scored **1.33 points below humans**. Humans treated redundant badges and filler cards as minor clutter while giving Claude Code 3.99/5 and Codex 2.67/5; AI judges penalized Claude Code's denser UI components harshly (Astra gave Claude Code 1.14 on AI slop-free vs. 2.34 for Codex; Fable gave 2.28 vs. 2.48). For engineering teams automating QA, this aligns with broader [LLM-as-a-judge bias measurements](/tutorials/llm-as-a-judge-biases/): frontier judges track structural clarity reasonably well, yet diverge sharply from human taste on visual polish and severity classification.

Three study limitations documented by Deepnote apply when interpreting both human and AI rankings:

- **Single run per prompt**: Each harness generated one app per prompt, leaving run-to-run variance unmeasured.
- **Unnormalized build times**: Although prompts targeted roughly 3 minutes, Gemini CLI's 26m 27s median runtime was not penalized, giving it extra query iterations that boosted Insights coverage.
- **Partial judge-family overlap**: Some apps were built and judged by models from the same vendor family (mitigated by averaging across OpenAI and Anthropic judges, though not fully eliminated).

## Deepnote Open Source PageMantle Dataset: Specs and Verification Workflow for AI Data Apps {#deepnote-open-source-pagemantle-dataset}

Engineering teams can reproduce Deepnote's testbed immediately using the **Deepnote open source** **PageMantle Company Dataset** (`deepnote/pagemantle-company-dataset` on Hugging Face, Version 1.0.0, CC BY 4.0, DOI `10.5281/zenodo.24005613`), which packages **10.11 GB** extracted (**5.97 GB** compressed, **101,337 files**) across **11 simulated services** with records through September 30, 2026:

- **Work tools (4)**: Slack, Linear, Notion, Google Calendar.
- **Customers & billing (2)**: HubSpot, Stripe.
- **Analytics & warehouses (5)**: PostHog, Google Analytics, Google Search Console, BigQuery, Snowflake.

Files ship in SQLite, Parquet, Markdown, JSON, and PDF, with a 1.3 MB quickstart sample and per-service archives (such as `linear.tar.gz`, 344 KB) verifiable locally via `python3 tools/verify.py`. Deepnote also hosts a public blind review arena at `ratedataapps.deepnote.com` where teams can inspect generated apps directly.

Translating these benchmark results into production workflow choices comes down to separating **data correctness** from **visual presentation**—a split documented across [HarnessDev agent harness evaluations](/tutorials/harnessdev-agent-harness-benchmark/) and broader engineering audits in our [tutorials archive](/tutorials/):

1. **Match the harness to failure cost**: Use **Codex** when numerical reliability, predictable spend ($0.35/app), and responsive layout matter most—especially for internal operational dashboards where a 2.0% vs. 20.8%–59.6% error rate decides whether stakeholders trust the tool. Use **Claude Code** when narrative clarity and executive visual design are the bottleneck, paired with mandatory post-generation checks for mobile overflow (390 px viewport) and currency/unit logic.
2. **Pin metric definitions in a shared semantic layer before prompting**: Prompts like "Build a customer support performance dashboard" failed largely because agents guessed table joins, event states, and denominator scopes (such as counting retry errors as permanent failures or capping totals at 45 rows). Exposing canonical SQL views or semantic metrics via MCP prevents agents from reinventing revenue and churn formulas per run.
3. **Gate releases with deterministic SQL and layout checks**: Because 1 in 6 high-design dashboards carried wrong figures and LLM judges disagreed with humans on slop severity, validate generated apps with [non-gameable automated verification checks](/tutorials/claude-code-verification/)—re-running aggregation SQL against source tables, asserting unit conversions (cents vs. dollars, FX rates), exercising every filter state programmatically, and testing 390 px mobile layout plus 200% zoom before sharing any link with business teams.

## References {#references}

1. Deepnote Research, *Data Apps Benchmark: frontier harnesses built 50 dashboards each. Who won?* (December 22, 2026) — [https://deepnote.com/research/data-apps-benchmark](https://deepnote.com/research/data-apps-benchmark)
2. Deepnote, *PageMantle Company Dataset (Version 1.0.0, CC BY 4.0, DOI: 10.5281/zenodo.24005613)*, Hugging Face Datasets — [https://huggingface.co/datasets/deepnote/pagemantle-company-dataset](https://huggingface.co/datasets/deepnote/pagemantle-company-dataset)
3. Deepnote, *Data Apps Rating Arena (Public Blind Evaluation)* — [https://ratedataapps.deepnote.com/](https://ratedataapps.deepnote.com/)
4. Deepnote Research, *Agent Initiative Benchmark* — [https://deepnote.com/research/benchmark](https://deepnote.com/research/benchmark)

