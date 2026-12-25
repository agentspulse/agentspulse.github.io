---
layout: article-sky
article_variant: research-review
lang: en
title: "ChatGPT for Financial Services Benchmarks: GPT-6.3 Astra vs. Vals AI and Search Index Architecture"
seo_title: "ChatGPT for Financial Services: GPT-6.3 Astra Benchmarks"
description: "ChatGPT for Financial Services GPT-6.3 Astra benchmarks vs Claude Fable 5.2 and Vals AI, 5-effort search index curves, ChatGPT for Excel, and cloud controls."
keywords: "chatgpt for financial services, chatgpt for excel, chatgpt excel plugin, gpt 6.3 astra performance, gpt 6.3 astra benchmark"
tags: [openai, chatgpt, gpt-6-3-astra, benchmarks, financial-ai]
categories: [frontier-research]
permalink: /tutorials/chatgpt-for-financial-services-benchmarks/
thumbnail: "/images/chatgpt-for-financial-services-benchmarks/cover.webp"
og_image: "/images/chatgpt-for-financial-services-benchmarks/cover.webp"
date: 2026-12-25
last_modified_at: 2026-12-25
author_name: "AgentsPulse Editorial Team"
cover_alt: "OpenAI launch visual for the GPT-6.3 Astra upgrade to ChatGPT for Financial Services"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Benchmark & architecture review"
research_scope: "OpenAI release post and embedded Vega-Lite evaluation data (Dec 22, 2026) · GPT-6.3 Astra pricing announcement · Vals AI Finance Agent v2.1 independent leaderboard (updated Dec 22, 2026) · Samaya FrontierFinance benchmark (arXiv:2608.11683)"
scope_note: "Reconciles OpenAI's self-reported 56-task internal investment banking eval and 5-effort financial search index curves against independent leaderboards from Vals AI and Samaya, alongside the Dec 22 Office add-in, data-connector, and multi-cloud updates."
dek: "OpenAI upgraded ChatGPT for Financial Services to GPT-6.3 Astra on December 22, 2026, paired with a rebuilt financial search index, Company Screeners, LSEG I/B/E/S and Grata data, and updated Office add-ins. The underlying evaluation data reveals a sharp split between closed-context reasoning—where GPT-6.3 Astra beats Claude Fable 5.2 at 70% lower cost—and independent SEC-filing tool retrieval, where rivals still rank ahead."
key_takeaways:
  - "On OpenAI's 56-task internal investment banking eval (all source files supplied upfront), GPT-6.3 Astra scores 50.9% at $12.95 per task vs. 46.8% at $43.26 for Claude Fable 5.2, 46.1% at $19.28 for Gemini 4 Neon, and 44.1% at $19.96 for Claude Opus 5.5."
  - "On Vals AI's independent Finance Agent v2.1 leaderboard (updated Dec 22, 2026), GPT-6.3 Astra ranks #12 at 65.95% ($10.19/test, 27m55s), behind Claude Fable 5.2 (#1, 69.47%, $4.83), Gemini 4 Neon (#2, 68.56%, $5.85), and Claude Opus 5.6 (#3, 67.90%, $2.87)."
  - "OpenAI's rebuilt financial search index pre-processes and summarizes lengthy filings and footnotes before query time, eliminating the Xhigh-effort accuracy drop seen on the old index and cutting FrontierFinance Medium-effort cost by 62.8% relative to the old High tier."
  - "Ten financial datasets now ship built in (adding LSEG I/B/E/S and Grata Intelligence), while S&P Global, MSCI, Moody's, and Datasite MCP require firm-owned subscriptions or deal-room permissions."
article_toc:
  - id: "chatgpt-for-financial-services-benchmarks"
    label: "Internal IB Eval vs. Vals AI"
  - id: "gpt-6-3-astra-financial-search-index"
    label: "Search Index by Effort"
  - id: "chatgpt-for-financial-services-vs-rivals"
    label: "vs. Fable 5.2 & Neon"
  - id: "chatgpt-for-excel-and-office-workflows"
    label: "Excel & Office Workflows"
  - id: "financial-data-sources-and-connectors"
    label: "Built-in vs. BYO Data"
  - id: "enterprise-security-and-cloud-routing"
    label: "Security & Cloud Routing"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/gpt-6-3-astra-cost/"
    title: "GPT-6.3 Astra Cost per Task"
    description: "API pricing, prompt caching, and effort-level spend across GPT-6.3 Astra workloads."
  - url: "/tutorials/claude-fable-5-2/"
    title: "Claude Fable 5.2 Benchmarks and Pricing"
    description: "Independent scores and cost profile for the current Vals Finance Agent v2.1 leader."
  - url: "/tutorials/gemini-4-neon-benchmarks/"
    title: "Gemini 4 Neon Benchmarks"
    description: "Thinking-level cost, latency, and accuracy curves for the #2 model on Vals Finance Agent v2.1."
---
ChatGPT for Financial Services moved to GPT-6.3 Astra on December 22, 2026, adding a rebuilt financial search index, Company Screeners, updated Excel, Word, and PowerPoint add-ins, and native LSEG I/B/E/S and Grata Intelligence datasets. OpenAI's headline claim rests on 56 internal investment banking tasks where GPT-6.3 Astra scores 50.9% against 46.8% for Claude Fable 5.2 at roughly 70% lower cost per task. Cross-checking the embedded evaluation data from OpenAI's post against the same-day Vals AI Finance Agent v2.1 leaderboard and Samaya's FrontierFinance baseline exposes a clearer decision boundary: GPT-6.3 Astra wins when all financial documents are handed to the model upfront, while open-ended SEC filing retrieval depends heavily on the search harness alongside the base model.

## ChatGPT for Financial Services Benchmarks: Internal IB Eval vs. Vals AI {#chatgpt-for-financial-services-benchmarks}

GPT-6.3 Astra leads OpenAI's 56-task internal investment banking evaluation at 50.94% and $12.95 per task, yet drops to #12 on Vals AI's independent Finance Agent v2.1 leaderboard at 65.95% and $10.19 per test. The reversal traces directly to whether retrieval is included in the test.

In OpenAI's internal evaluation, every model received all source documents needed to finish the 56 banking assignments upfront, isolating financial judgment—such as separating organic revenue growth from acquisition-driven growth—without web or filing search. The prose in OpenAI's release quotes only GPT-6.3 Astra and Claude Fable 5.2, while the page's embedded Vega-Lite charts disclose two additional frontier models, Gemini 4 Neon and Claude Opus 5.5:

| Model | OpenAI Internal IB Eval (56 tasks, all files given) | OpenAI Cost / Task | Vals AI Finance Agent v2.1 (60 models, SEC retrieval) | Vals Rank | Vals Cost / Test | Vals Duration / Test |
|---|---|---|---|---|---|---|
| **GPT-6.3 Astra** | **50.94%** | **$12.95** | 65.95% (±2.02) | #12 | $10.19 | 27m55s |
| **Claude Fable 5.2** | 46.75% | $43.26 | **69.47%** (±1.98) | **#1** | $4.83 | **3m28s** |
| **Gemini 4 Neon** | 46.05% | $19.28 | 68.56% (±1.94) | #2 | $5.85 | 20m32s |
| **Claude Opus 5.5** | 44.08% | $19.96 | 67.85% (±2.05) | #4 | $8.91 | 33m00s |
| **Claude Opus 5.6** | — | — | 67.90% (±1.99) | #3 | **$2.87** | 4m11s |

*Sources: OpenAI Dec 22, 2026 embedded Vega-Lite Specs 0–1 (vendor self-report, undisclosed rubric) and Vals AI Finance Agent v2.1 leaderboard updated Dec 22, 2026 (independent tool harness). Cost per task and cost per test follow distinct harness definitions and cannot be subtracted across columns.*

<img src="/images/chatgpt-for-financial-services-benchmarks/internal-ib-vs-vals-benchmark.png" alt="Side-by-side horizontal bar chart showing GPT-6.3 Astra leading OpenAI's 56-task internal investment banking eval at 50.9% and $12.95 per task, while ranking #12 at 66.0% and $10.19 per test on Vals AI Finance Agent v2.1 behind Claude Fable 5.2, Gemini 4 Neon, and Claude Opus 5.5" width="1680" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Closed-context investment banking scores vs. independent SEC-filing tool retrieval across four frontier models. Chart by AgentsPulse based on OpenAI and Vals AI data (Dec 22, 2026).*

Two constraints matter before extrapolating either table. First, OpenAI's 56-task suite is private—the prompts, company list, and grading rubric are not published—so independent labs cannot verify whether the cost gap stems from output verbosity or prompt caching advantages. On OpenAI's separate Julius DeepFinance deal-analysis benchmark at Medium reasoning effort (published in the GPT-6.3 Astra model announcement), GPT-6.3 Astra similarly scores 64.7% at $5.99 against 62.0% at $37.77 for Claude Fable 5.2 and 54.8% at $8.63 for Claude Opus 5.5. Second, Vals AI runs models inside a standardized public-filings tool loop where agents must search, open, and reconcile SEC documents themselves. In that neutral harness, GPT-6.3 Astra spends 1.35 million tokens ($10.19) and nearly 28 minutes per test, whereas [Claude Fable 5.2](/tutorials/claude-fable-5-2/) finishes in 3 minutes 28 seconds using 517.89k tokens ($4.83), and [Claude Opus 5.6](/tutorials/claude-opus-5-6/) reaches 67.90% at $2.87.

## GPT-6.3 Astra Financial Search Index: Score, Cost and Latency by Effort {#gpt-6-3-astra-financial-search-index}

OpenAI's rebuilt financial search index improves GPT-6.3 Astra at all five reasoning effort levels on both FrontierFinance and Vals Finance Agent v2.1, raising peak FrontierFinance accuracy from 51.83% to 54.79% while cutting Max-effort query cost by 38.6% ($2.37 vs. $3.85) and response time by 32.4% (318.7 s vs. 471.2 s).

The architecture change shifts work ahead of the user's query. Built on the same infrastructure as ChatGPT web search, the new index spends compute pre-processing and summarizing lengthy filings, earnings transcripts, and investor presentations before retrieval happens. OpenAI illustrates the failure mode with debt maturity footnotes: an annual report may list $800 million coming due next year while a later quarterly footnote reveals $500 million was refinanced for five more years. Alongside the index rewrite, OpenAI trained GPT-6.3 Astra on tasks derived from real financial transactions to query and reconcile across documents.

Inspecting all five reasoning-effort points embedded in OpenAI's FrontierFinance and Vals Finance Agent v2.1 Vega-Lite specs shows why the index mattered more than turning reasoning effort up:

| Reasoning Effort | FrontierFinance Old Index (Score · Cost · Time) | FrontierFinance New Index (Score · Cost · Time) | Vals v2.1 Old Index (Score · Cost · Time) | Vals v2.1 New Index (Score · Cost · Time) |
|---|---|---|---|---|
| **Low** | 46.33% · $0.46 · 101.5 s | **48.85%** · $0.42 · 120.6 s | 55.62% · $0.32 · 60 s | **62.31%** · $0.31 · 52 s |
| **Medium** | 50.59% · $0.79 · 158.8 s | **52.20%** · $0.62 · 158.3 s | 60.53% · $0.32 · 61 s | **62.11%** · $0.32 · 54 s |
| **High** | 52.21% · $1.66 · 261.7 s | **53.54%** · $1.01 · 193.8 s | 60.99% · $0.45 · 78 s | **64.20%** · $0.41 · 66 s |
| **Xhigh** | 50.22% · $2.55 · 346.0 s | **53.82%** · $1.68 · 238.0 s | 60.32% · $0.53 · 86 s | **65.73%** · $0.52 · 76 s |
| **Max** | 51.83% · $3.85 · 471.2 s | **54.79%** · $2.37 · 318.7 s | 63.78% · $0.97 · 121 s | **66.77%** · $1.07 · 134 s |

*Source: OpenAI Dec 22, 2026 embedded Vega-Lite Specs 2–5 (GPT-6.3 Astra evaluated inside OpenAI's search harness across Low, Medium, High, Xhigh, and Max effort).*

<img src="/images/chatgpt-for-financial-services-benchmarks/search-index-effort-curves.png" alt="Two-panel line chart plotting GPT-6.3 Astra score against query cost across five reasoning efforts for OpenAI's old vs new financial search index on FrontierFinance and Vals Finance Agent v2.1, with external leaderboard reference lines for Samaya Sterling Large and Claude Fable 5.2" width="1680" height="930" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Old vs. new financial search index across five reasoning efforts, plotted alongside Samaya Sterling Large (61.9%) and Vals AI's Claude Fable 5.2 baseline (69.5%). Chart by AgentsPulse based on OpenAI, Samaya, and Vals AI data.*

Three operational patterns stand out in the table:

- **The old index regressed at Xhigh on both benchmarks.** On FrontierFinance, moving from High to Xhigh dropped accuracy by 1.99 percentage points (52.21% to 50.22%) while raising query cost from $1.66 to $2.55. Vals v2.1 showed the same dip (60.99% to 60.32%). Under the old index, noisy filing snippets caused extra reasoning tokens to follow retrieval dead ends. The new index restores monotonic scaling from Low through Max on FrontierFinance and removes the Xhigh dip on Vals.
- **Medium and Low tiers capture most of the economic gain.** On FrontierFinance, the new index at Medium (52.20%, $0.62, 158.3 s) matches the old index at High (52.21%, $1.66, 261.7 s)—a 62.8% cost reduction and 39.5% faster response. On Vals v2.1, the new index at Low (62.31%, $0.31, 52 s) beats the old index at both High (60.99%) and Xhigh (60.32%). Teams running interactive analyst queries get a better accuracy-to-latency tradeoff by staying on Medium or High rather than pushing to Max.
- **Two tradeoffs remain.** FrontierFinance Low latency rose from 101.5 s to 120.6 s on the new index (for +2.52 percentage points at slightly lower cost), and Vals Max became marginally costlier and slower ($1.07 and 134 s vs. $0.97 and 121 s) to buy +2.99 points. Furthermore, even at Max effort inside OpenAI's new index, GPT-6.3 Astra's 54.79% on FrontierFinance—Samaya's open 220-query, 11,543-rubric investment workflow benchmark—trails Samaya's specialized Sterling Large system at 61.9%, and its 66.77% on Vals v2.1 sits below Claude Fable 5.2 (69.47%) and [Gemini 4 Neon](/tutorials/gemini-4-neon-benchmarks/) (68.56%) on Vals AI's standard leaderboard.

## ChatGPT for Financial Services vs. Claude Fable 5.2 and Gemini 4 Neon {#chatgpt-for-financial-services-vs-rivals}

Teams choosing between ChatGPT for Financial Services and standalone API workflows built on Claude Fable 5.2, Gemini 4 Neon, or Claude Opus 5.6 face a clear split: GPT-6.3 Astra offers the strongest closed-packet banking reasoning per dollar, while Anthropic and Google models still lead neutral SEC-retrieval agent benchmarks at lower API spend.

For developers comparing underlying API economics, OpenAI prices `gpt-6.3-astra` at $8 per million input tokens, $0.40 per million cached input tokens, and $40 per million output tokens—matching GPT-6.2 Astra while raising standard and fast-mode API throughput by 25%. Our [GPT-6.3 Astra cost breakdown](/tutorials/gpt-6-3-astra-cost/) details how prompt caching shifts long-document spend, and our [Claude Sonnet 5.6 vs. GPT-6.3 Astra review](/tutorials/sonnet-5-6-vs-astra-6-3/) covers coding and general agent tradeoffs. On financial workloads specifically, the numbers divide along three lines:

- **Pre-assembled deal packets and internal memos:** When analysts upload or attach the full set of filings, lender term sheets, and valuation workbooks directly, GPT-6.3 Astra holds a 4.19-point edge over Claude Fable 5.2 in OpenAI's 56-task IB eval (50.94% vs. 46.75%) while spending $12.95 per task versus $43.26—a 70.1% cost reduction—and leads [Claude Opus 5.5](/tutorials/claude-opus-5-5-pricing/) by 6.86 points (44.08%, $19.96).
- **Autonomous SEC-filing research in custom harnesses:** On Vals AI's independent Finance Agent v2.1 leaderboard, GPT-6.3 Astra improves 5.20 points over GPT-6.2 Astra (65.95% vs. 60.75%) yet ranks 12th overall behind Claude Fable 5.2 (69.47%, $4.83, 3m28s), Gemini 4 Neon (68.56%, $5.85), Claude Opus 5.6 (67.90%, $2.87, 4m11s), Qwen 4 Max (66.68%, $1.74), and MiniMax-M4 (66.67%, $1.01). Teams building custom SEC research agents via raw APIs cannot assume ChatGPT for Financial Services' internal index gains transfer automatically.
- **Managed workspace vs. custom agent stack:** ChatGPT for Financial Services bundles the pre-summarized financial search index, 10 built-in financial datasets, Office add-ins, and enterprise audit controls into one seat-based environment. Firms that already maintain proprietary retrieval pipelines or specialize in deep equity research often benchmark against dedicated stacks such as Samaya Sterling Large (61.9% on FrontierFinance) before committing to a general enterprise seat.

## ChatGPT for Excel, Word, PowerPoint and Company Screeners {#chatgpt-for-excel-and-office-workflows}

The December 22 update ties ChatGPT for Excel, Word, and PowerPoint into a single persistent workspace with shared chat history, skills, plugins, account memory, and firm-approved templates, alongside three new analyst tools: Company Screeners, Email with ChatGPT, and audio-linked Earnings Calls & Live Events.

Previously, moving from web research in ChatGPT into a spreadsheet model or client pitch deck meant copying tables and losing prior context. With the updated ChatGPT Excel plugin and companion Word and PowerPoint add-ins, an analyst can run a thesis check in ChatGPT, reopen the same thread inside Excel to sensitize valuation outputs under slower revenue growth, and move to PowerPoint to populate slides using administrator-published corporate templates and style guides. Smart suggested prompts surface next-step actions inside the Office sidebar.

Three adjacent workflow tools target the rest of a deal or research day:

- **Company Screeners:** Analysts filter public equities by fundamental criteria—OpenAI's example screens for publicly traded software companies with annual revenue growth above 10% and positive operating margins—then drill into growth drivers with inline citations back to underlying financial disclosures.
- **Email with ChatGPT:** Investment bankers forward an original lender term sheet and a revised version to ChatGPT and receive a side-by-side diff in their inbox highlighting shifts in interest rates, fees, and borrowing limits.
- **Earnings Calls & Live Events:** Equity researchers click any line in an earnings call transcript to jump straight to the matching timestamp in the audio recording, letting them verify management tone or distinguish a confirmed shipping date from a rough estimate before changing a revenue model.

OpenAI has not published standalone per-seat usage caps for the Office add-ins or screeners; workspace administrators control which teams can invoke each tool and which templates appear by default.

## ChatGPT for Financial Services Data Sources: Built-in vs. BYO Connectors {#financial-data-sources-and-connectors}

ChatGPT for Financial Services now includes 10 built-in financial datasets—adding LSEG I/B/E/S consensus estimates and Grata Intelligence private-company data—while tier-one institutional providers such as S&P Global, MSCI, Moody's, and Datasite require firm-owned subscriptions or authenticated MCP deal-room connections.

Distinguishing native feeds from bring-your-own (BYO) connectors prevents budgeting surprises during procurement, because a ChatGPT Enterprise agreement does not replace existing market-data licenses:

| Access Layer | Providers Named by OpenAI | What Teams Can Query | Licensing & Permission Boundary |
|---|---|---|---|
| **Built-in (New, Dec 22)** | LSEG I/B/E/S, Grata Intelligence | Consensus earnings estimates vs. reported results; private company profiles, ownership, and estimated revenue | Included inside ChatGPT for Financial Services workspace |
| **Built-in (Existing)** | Daloopa, PitchBook Data Essential Feed, LSEG News, Quartr, Crunchbase, Nasdaq, FMP, Fiscal.ai | Structured historical financials, venture/PE feeds, filings, transcripts, market news, company profiles | Included inside ChatGPT for Financial Services workspace |
| **BYO Subscription (In Progress)** | S&P Global, MSCI, Moody's (plus FactSet and Dow Jones Factiva in partner matrix) | Firm-licensed ratings, index data, and institutional research via ChatGPT sign-in | OpenAI states it is working with these providers; requires the firm's existing subscription |
| **Deal-Room MCP Connector** | Datasite (expanded integration) | M&A diligence documents opened and analyzed directly from ChatGPT | Connects via Model Context Protocol (MCP); enforces Datasite permissions and keeps files inside Datasite |

*Sources: OpenAI Dec 22, 2026 announcement ("Explore new financial data" and "Connect your existing financial data and tools") and partner ecosystem graphic.*

<img src="/images/chatgpt-for-financial-services-benchmarks/partner-data-ecosystem.webp" alt="OpenAI financial services partner ecosystem grid showing 15 providers: Crunchbase, Fiscal.ai, Daloopa, FMP, Grata Intelligence, Datasite, Dow Jones Factiva, FactSet, LSEG, Moody's, MSCI, Quartr, S&P Global, Nasdaq, and PitchBook" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Financial data and deal-room partners listed for ChatGPT for Financial Services; built-in feeds and bring-your-own subscription connectors carry separate licensing requirements. Image by OpenAI.*

Two details deserve close reading by IT and market-data teams. First, OpenAI phrases the S&P Global, MSCI, and Moody's sign-in integrations as ongoing partnerships ("we're working with"), so buyers should verify live connector availability for their specific entitlements during sales scoping. Second, the expanded Datasite integration uses MCP to query virtual data room documents in place without bulk file ingestion: authorized deal teams analyze files through their existing Datasite permissions while the underlying content stays inside Datasite. Beyond financial connectors, workspaces also inherit access to ChatGPT's directory of more than 10,000 plugins, gated by admin allowlists.

## ChatGPT for Financial Services Security, Cloud Routing and Access {#enterprise-security-and-cloud-routing}

ChatGPT for Financial Services is available exclusively to financial institutions through ChatGPT Enterprise account teams or OpenAI enterprise sales, with role-based permissions, separate workspaces for information barriers, regional data and inference residency for eligible firms, and direct cloud routing via Amazon Bedrock, Microsoft Foundry on Azure, and Google Cloud.

Financial firms evaluating rollout typically separate two deployment surfaces:

1. **Managed ChatGPT Enterprise workspace:** Administrators assign app and data-source access by role, restrict specific actions per team, publish firm-approved Excel and PowerPoint templates, configure data retention policies, and export supported workspace logs into existing compliance audit systems. Separate workspaces enforce information barriers (Chinese walls) between advisory, research, and trading groups. OpenAI encrypts business data in transit and at rest and excludes it from model training by default. Eligible firms can select where content is stored and, in supported regions, where model inference executes.
2. **Cloud-routed local and custom workflows:** For local workflows inside the ChatGPT desktop app, firms can configure **ChatGPT Work** to route requests for supported models directly to **Amazon Bedrock** using their existing AWS IAM permissions. Engineering teams building proprietary financial applications can also call OpenAI models through **Microsoft Foundry on Azure** and **Google Cloud**, staying inside existing cloud VPCs and access controls.

OpenAI has named BBVA, Evercore, Millennium, Cantor Fitzgerald, and a16z as institutional collaborators shaping training, evaluation, and workflow tooling. Public self-serve seat pricing is not listed; existing ChatGPT Enterprise customers request enablement through their account team, while new banks, asset managers, and investment firms must go through sales. Note that OpenAI's consumer personal-finance landing page (`chatgpt.com/finances/`) is a separate retail feature and does not include the institutional search index, financial datasets, or compliance controls covered here.

For teams deciding how to test the December 22 upgrade, the most direct evaluation is a two-part pilot: run a batch of pre-assembled internal deal memos at Medium effort to verify whether GPT-6.3 Astra replicates OpenAI's closed-context cost advantage over Claude Fable 5.2, then run a parallel set of open-filing footnote queries against your current research stack to check whether the rebuilt search index closes the gap seen on neutral SEC-retrieval leaderboards. Broader frontier model benchmarks and cost reviews are indexed in the [AgentsPulse frontier AI research archive](/).

## References {#references}

1. OpenAI, [The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra](https://openai.com/index/chatgpt-financial-services-updates/), December 22, 2026 (including embedded Vega-Lite evaluation specs for the 56-task internal IB eval, FrontierFinance, and Vals Finance Agent v2.1).
2. Vals AI, [Finance Agent v2.1 Leaderboard and Methodology](https://www.vals.ai/benchmarks/fabv2-1), updated December 22, 2026.
3. Samaya, [FrontierFinance Benchmark](https://samaya.ai/benchmarks/frontier-finance) (220 queries, 11,543 rubrics; arXiv:2608.11683).
4. OpenAI, [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/), December 2026 (API pricing and Julius DeepFinance benchmarks).

