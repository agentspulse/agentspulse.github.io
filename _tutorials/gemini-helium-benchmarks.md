---
layout: article-sky
article_variant: research-review
lang: en
title: "Gemini Helium Benchmarks: Five Thinking Levels, Cost per Task, and vs Hydrogen & GPT-6.2 Sol"
seo_title: "Gemini Helium Benchmarks: Cost per Task & Thinking Levels"
description: "Gemini Helium benchmarks across all five thinking levels on Artificial Analysis v5.1: scores, cost per task vs Hydrogen, Opus 5.5, and GPT-6.2 Sol."
keywords: "gemini helium benchmarks, gemini helium artificial analysis, gemini helium vs hydrogen, gemini helium vs neon, gemini helium vs opus 5.5"
tags: [google, gemini, benchmarks, ai-agents]
categories: [frontier-research]
permalink: /tutorials/gemini-helium-benchmarks/
thumbnail: "/images/gemini-helium-benchmarks/cover.jpg"
og_image: "/images/gemini-helium-benchmarks/cover.jpg"
date: 2026-12-19
last_modified_at: 2026-12-19
author_name: "AgentsPulse Editorial Team"
cover_alt: "Google DeepMind launch artwork for Gemini Helium"
cover_width: 1300
cover_height: 731
zoomable_images: true
review_eyebrow: "Benchmark review"
research_scope: "Google announcement, model card, AI Studio docs and evaluation methodology PDF, Dec 18, 2026 · Artificial Analysis Intelligence Index v5.1 across all five thinking levels · Hacker News developer thread"
scope_note: "Google DeepMind's official benchmark table and methodology notes, Artificial Analysis independent measurements of intelligence, per-task cost, latency and verbosity across all five thinking levels, and API migration requirements from Hydrogen and 3.8 Flash."
dek: "Google launched Gemini Helium on December 18, 2026 at $1.50/$7.50 per million tokens, replacing Gemini 4 Hydrogen after 36 days and dropping the '4' generation label. Independent Artificial Analysis v5.1 runs show Helium matching Claude Opus 5.5 at 69% lower cost—yet costing 3.3x more per task than GPT-6.2 Sol because it burns 165.8k output tokens per task at xhigh."
key_takeaways:
  - "On Artificial Analysis Intelligence Index v5.1, Gemini Helium spans from 20.9 ($0.15/task) at minimal to 54.8 ($3.80/task) at xhigh; stepping from high to xhigh adds 5.0 points for 67% more cost and 69% more wall time."
  - "Helium at default high (49.8, $2.28/task, 6.4 min) matches Gemini 4 Hydrogen xhigh (49.9, $3.61/task, 14.4 min) with 42.5% fewer output tokens and 37% lower task cost, while same-tier high and xhigh runs cost about 5% more than Hydrogen."
  - "Against Anthropic, Helium xhigh (54.8, $3.80) matches Claude Opus 5.5 max (55.1, $12.22) at 69% less cost and 62% less time; against OpenAI, GPT-6.2 Sol max (53.8, $1.14) costs 3.3x less per task despite charging 33% more per token."
  - "API migration from Hydrogen or 3.8 Flash changes four defaults: synchronous video routes to auto, PDFs send rendered 288 DPI page images only, explicit caching stays unsupported, and top_k triggers a 400 error in the Interactions API."
article_toc:
  - id: "gemini-helium-benchmarks-at-a-glance"
    label: "At a Glance"
  - id: "gemini-helium-thinking-levels"
    label: "Five Thinking Levels"
  - id: "gemini-helium-official-table"
    label: "Official Benchmark Table"
  - id: "gemini-helium-vs-hydrogen"
    label: "vs Gemini 4 Hydrogen"
  - id: "gemini-helium-vs-rivals"
    label: "vs Opus 5.5 & GPT-6.2 Sol"
  - id: "gemini-helium-vs-neon"
    label: "vs Neon & Subagent Routing"
  - id: "gemini-helium-pricing-migration"
    label: "Pricing & API Migration"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/gemini-4-hydrogen-benchmarks/"
    title: "Gemini 4 Hydrogen Benchmarks"
    description: "Baseline scores, four thinking levels, and per-task costs for Helium's month-old predecessor."
  - url: "/tutorials/gemini-4-neon-benchmarks/"
    title: "Gemini 4 Neon Benchmarks"
    description: "Google's $3/$15 frontier planner model designed to pair with Helium workers."
  - url: "/tutorials/coding-agents-finops-cost-per-successful-task/"
    title: "Cost per Successful Task"
    description: "Why token verbosity often outweighs list price per million tokens in agent loops."
---
Gemini Helium benchmarks put Google's new workhorse model at 54.8 (rounded to 55) on the Artificial Analysis Intelligence Index v5.1 at `xhigh` for $3.80 per task—matching Claude Opus 5.5 max (55.1) at 69% lower cost and 62% less wall time, while trailing OpenAI's GPT-6.2 Sol max (53.8, $1.14 per task) by 3.3x on cost efficiency because of token verbosity. Google released Gemini Helium (`gemini-helium`) on December 18, 2026 at $1.50 input and $7.50 output per million tokens, replacing the 36-day-old [Gemini 4 Hydrogen](/tutorials/gemini-4-hydrogen-benchmarks/) across the Gemini API, AI Studio, Antigravity, Search, and the Gemini app. For developers deploying agents, the real lever is choosing among Helium's five thinking levels; per-token list price alone mispredicts total spend.

## Gemini Helium Benchmarks at a Glance {#gemini-helium-benchmarks-at-a-glance}

Gemini Helium (`gemini-helium`) scores 49.8 at its default `high` thinking level ($2.28 per task, 6.4 minutes) and 54.8 at `xhigh` ($3.80 per task, 10.8 minutes) on Artificial Analysis Intelligence Index v5.1, outpacing comparable models' median score of 43 while running at 256 output tokens per second.

| Dimension | Verified figure |
|---|---|
| Model ID & lineage | `gemini-helium` (drops the "4" prefix); adapted from Gemini 4 Hydrogen per Google DeepMind's model card |
| Standard API pricing | $1.50 input / $7.50 output per 1M tokens (thinking tokens billed as output); $0.075 implicit cache hit (95% discount) |
| Context & output limits | 1,048,576 unified context tokens (input + thinking + output); 65,536 default sync output cap (`background=true` for >64K) |
| Thinking levels | Five tiers via API: `minimal`, `low`, `medium`, `high` (default), `xhigh` (four tiers in Antigravity UI) |
| AA Intelligence Index v5.1 | 49.8 at `high` ($2.28/task) · 54.8 at `xhigh` ($3.80/task, #11 of 62 models) |
| Output speed & TTFT (`xhigh`) | 256 tokens/s output speed · 25.89 s time to first answer token (12.85 s at `high`, 2.16 s at `minimal`) |
| Main operational catch | Ranks #55 of 62 in verbosity at `xhigh` (165.8k output tokens & 16.4M input tokens per index task) |

*Independent metrics from Artificial Analysis Intelligence Index v5.1 (accessed December 19, 2026); API limits and pricing from Google AI Studio documentation.*

<p><strong>Routing across model families.</strong> Because per-task agent bills hinge on token volume as much as list price, teams often benchmark prompts across Claude, GPT, and Google's Gemini lineup—including <code>gemini-4-hydrogen</code>, <code>gemini-4-neon</code>, and <code>gemini-4-carbon</code>—before locking in a default. Developers running multi-provider evaluations under one billing account can use a shared gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=gemini-helium-benchmarks"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> as an option.</p>

## Gemini Helium Artificial Analysis Scores Across Five Thinking Levels {#gemini-helium-thinking-levels}

Across its five API thinking levels, Gemini Helium scales from 20.9 points at $0.15 per task (`minimal`) up to 54.8 points at $3.80 per task (`xhigh`) on Artificial Analysis Intelligence Index v5.1, with the sharpest jump occurring between `low` and `medium` (+14.8 points for $0.70 extra).

Google reintroduced `minimal` (near-off thinking) after developers migrating from older Flash endpoints complained that Hydrogen's four-tier scale (`low` through `xhigh`) forced excess latency on simple routing and extraction calls. Artificial Analysis evaluates each tier separately on the same nine-benchmark v5.1 suite (which includes Terminal-Bench 4.1, FrontierCode 2.0, HLE-Diamond, AA-Briefcase, AutomationBench-AA, GDP.pdf, Omniscience, FrontierPhysics, and Terminal-Bench Science):

| Thinking level | AA Index v5.1 | Cost / task | Time / task | Output tokens / task | Output speed | TTFT | Terminal-Bench 4.1 | FrontierCode 2.0 | HLE-Diamond | AA-Briefcase Elo |
|---|---|---|---|---|---|---|---|---|---|---|
| `minimal` | 20.9 | $0.15 | 0.8 min | 10.8k | 240 tok/s | 2.16 s | 7.1% | 6.1% | 27.1% | 1,133 |
| `low` | 25.1 | $0.21 | 1.0 min | 13.9k | 224 tok/s | 2.77 s | 9.6% | 9.6% | 33.7% | 1,197 |
| `medium` | 39.9 | $0.91 | 2.9 min | 44.3k | 255 tok/s | 6.17 s | 39.4% | 23.8% | 45.0% | 1,518 |
| `high` (default) | 49.8 | $2.28 | 6.4 min | 97.0k | 253 tok/s | 12.85 s | 58.1% | 37.1% | 57.1% | 1,653 |
| `xhigh` | 54.8 | $3.80 | 10.8 min | 165.8k | 256 tok/s | 25.89 s | 61.6% | 40.2% | 64.7% | 1,753 |

*Source: Artificial Analysis model dataset for Intelligence Index v5.1, accessed December 19, 2026.*

The marginal return per dollar shifts sharply as reasoning effort increases:

| Tier step | Score gain | Added cost / task | Added wall time | Added output tokens |
|---|---|---|---|---|
| `minimal` → `low` | +4.2 pts | +$0.06 (+40%) | +0.2 min | +3.1k |
| `low` → `medium` | +14.8 pts | +$0.70 (+333%) | +1.9 min | +30.4k |
| `medium` → `high` | +9.9 pts | +$1.37 (+151%) | +3.5 min | +52.7k |
| `high` → `xhigh` | +5.0 pts | +$1.52 (+67%) | +4.4 min (+69%) | +68.8k (+71%) |

At `minimal` and `low`, scores stay below 10% on Terminal-Bench 4.1 and FrontierCode 2.0, fitting classification, schema extraction, and lightweight routing. Moving from `high` to `xhigh` buys 5.0 index points—mostly on deep reasoning tasks such as HLE-Diamond (+7.6 points) and AA-Briefcase (+100 Elo)—while pushing wall time past 10 minutes and adding 67% to the bill. Defaulting every agent turn to `xhigh` wastes budget on routine coding loops that `medium` or `high` already resolve.

## Gemini Helium Benchmark Table: Official Scores and Methodology Caveats {#gemini-helium-official-table}

In Google DeepMind's official release table, Gemini Helium leads Gemini 4 Hydrogen, GPT-6.1 Terra, and Claude Sonnet 5.5 on nine of ten benchmarks and trails Claude Sonnet 5.5 by 3.9 points on Terminal-Bench 4.1 (60.0% vs. 63.9%).

<img src="/images/gemini-helium-benchmarks/benchmark-table.webp" alt="Google DeepMind official benchmark table comparing Gemini Helium against Gemini Hydrogen, GPT-6.1 Terra, and Claude Sonnet 5.5 across coding, knowledge work, multimodal, long-context, and science evaluations" width="1920" height="1063" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Gemini Helium vs. Gemini Hydrogen, GPT-6.1 Terra, and Claude Sonnet 5.5 across ten evaluations. Source: Google DeepMind (composited on a white background from the transparent original).*

| Category | Benchmark (Metric) | Gemini Helium | Gemini Hydrogen | GPT-6.1 Terra | Claude Sonnet 5.5 |
|---|---|---|---|---|---|
| General | AA Index v5.1 | **55** | 50 | 47 | 52 |
| Agentic coding | SWE-sweep (mini-SWE) | **9.1%** | 5.3% | 6.2% | 6.1% |
| Agentic coding | SWE-sweep (Antigravity CLI) | **18.9%** | 13.5% | — | — |
| Agentic coding | Terminal-Bench 4.1 (cheating adj.) | 60.0% | 59.7% | 53.3% | **63.9%** |
| Knowledge work | Agents' Last Exam v1.1 (ALE Claw) | **74.3%** | 67.3% | 65.0% | 68.8% |
| Knowledge work | AutomationBench v1.5 (Pass^5) | **52.0%** | 44.0% | 24.0% | 35.0% |
| Multimodal | MKA (Climb WSR) | **53.8%** | 53.4% | 43.8% | 52.0% |
| Multimodal | Video-MME-v2 (Group score) | **64.6%** | 64.1% | 56.7% | 49.0% |
| Long context | GraphWalks (256k–1M, BFS F1) | **86.8%** | 58.5% | 76.0% | 77.9% |
| Science & reasoning | Terminal-Bench Science (Native) | **61.0%** | 52.9% | 58.3% | 59.9% |
| Science & reasoning | HLE-Diamond | **64.7%** | 58.8% | 47.3% | 53.3% |

*Source: Google DeepMind model evaluation table and methodology PDF, December 18, 2026.*

Reading Google's four-page evaluation methodology PDF reveals four conditions that change how these numbers should be read:

1. **Highest-scoring effort per row.** Every column reports each model's top-scoring thinking level for that benchmark on a per-row basis. For example, Hydrogen is reported at `high` on Agents' Last Exam v1.1 and Video-MME-v2 where `high` beat `xhigh`, and Sonnet 5.5 is reported at `xhigh` on Agents' Last Exam v1.1 (Google could not finish a `max` effort 128k output run for Sonnet 5.5) and `high` on GraphWalks.
2. **Different harnesses across vendors on terminal tasks.** On Terminal-Bench 4.1 and Terminal-Bench Science, Google self-computed Helium and Hydrogen inside the Antigravity CLI harness (averaged over 5 and 3 attempts, respectively), whereas GPT-6.1 Terra (Codex) and Claude Sonnet 5.5 (Claude Code) come from public leaderboards or vendor cards.
3. **Asymmetric video inputs.** On Video-MME-v2, Google evaluated Helium and Hydrogen with native video plus audio streams, while GPT-6.1 Terra and Claude Sonnet 5.5 received visual frames only due to API input limits.
4. **Repository-wide bug hunting scales with harness parallelism.** On SWE-sweep, Helium scores 9.1% in the single-agent `mini-SWE` harness (up from Hydrogen's 5.3%) and doubles to 18.9% in Google's Antigravity CLI harness using parallel subagents (up from Hydrogen's 13.5%).

Google also published cost-per-task Pareto curves for SWE-sweep and Agents' Last Exam v1.1 showing how all five Helium thinking tiers track against Hydrogen, GPT-6.1 Terra, and Claude Sonnet 5.5:

<img src="/images/gemini-helium-benchmarks/swe-sweep-cost-curve.webp" alt="Google DeepMind SWE-sweep benchmark chart plotting score versus cost per task across thinking levels for Gemini Helium, Gemini Hydrogen, GPT-6.1 Terra, and Claude Sonnet 5.5" width="1920" height="1080" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*SWE-sweep (mini-SWE harness) score vs. cost per task across thinking levels. Source: Google DeepMind.*

<img src="/images/gemini-helium-benchmarks/agents-last-exam-cost-curve.webp" alt="Google DeepMind Agents' Last Exam v1.1 chart plotting score versus cost per task across thinking levels for Gemini Helium, Gemini Hydrogen, GPT-6.1 Terra, and Claude Sonnet 5.5" width="1920" height="1080" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Agents' Last Exam v1.1 (ALE-Claw harness, 122 tasks) score vs. cost per task. Source: Google DeepMind.*

Outside the core ten-row table, Google cites three public rankings: Code Arena WebDev at 1,755 Elo (+56 over Hydrogen's 1,699, making Helium the fastest model in the top 10), AA-Briefcase at #4 overall with 1,753 Elo (+190 over Hydrogen, including +262 on presentation tasks and +239 on analytical tasks), and Agent Arena Index at 1,284 vs. Hydrogen's 1,265 with 43% lower median task time and 17% lower median cost ($1.25 vs. $2.42 against larger competing models).

## Gemini Helium vs Hydrogen: Same-Tier Cost vs Step-Down Savings {#gemini-helium-vs-hydrogen}

Gemini Helium replaces Gemini 4 Hydrogen at the exact same $1.50/$7.50 per million token list price, delivering 37% lower task cost and 42.5% fewer output tokens when you step down from Hydrogen `xhigh` to Helium `high`—while matching tier for tier at `high` or `xhigh` raises per-task spend by roughly 5% in exchange for 3 to 5 extra index points and 25%–30% faster completion.

Comparing both models on the identical Artificial Analysis Intelligence Index v5.1 clarifies where Google's "over 40% fewer output tokens" headline actually comes from:

| Comparison | AA Index v5.1 | Cost / task | Time / task | Output tokens / task | Output speed |
|---|---|---|---|---|---|
| Hydrogen `low` vs. Helium `low` | 22.0 → **25.1** (+3.1) | $0.41 → **$0.21** (−49%) | 1.5 → **1.0 min** (−33%) | 16.0k → **13.9k** | 176 → **224 tok/s** |
| Hydrogen `medium` vs. Helium `medium` | 36.0 → **39.9** (+3.9) | $0.90 → $0.91 (+1%) | 4.2 → **2.9 min** (−31%) | 44.6k → **44.3k** | 179 → **255 tok/s** |
| Hydrogen `high` vs. Helium `high` | 46.8 → **49.8** (+3.0) | **$2.17** → $2.28 (+5%) | 9.1 → **6.4 min** (−30%) | **96.3k** → 97.0k | 177 → **253 tok/s** |
| Hydrogen `xhigh` vs. Helium `xhigh` | 49.9 → **54.8** (+4.8) | **$3.61** → $3.80 (+5%) | 14.4 → **10.8 min** (−25%) | 168.8k → **165.8k** | 196 → **256 tok/s** |
| **Step-down:** Hydrogen `xhigh` → Helium `high` | 49.9 → **49.8** (parity) | $3.61 → **$2.28** (−37%) | 14.4 → **6.4 min** (−56%) | 168.8k → **97.0k** (−42.5%) | 196 → **253 tok/s** |

*Source: Artificial Analysis Intelligence Index v5.1 model pages for Gemini 4 Hydrogen and Gemini Helium, accessed December 19, 2026.*

The biggest single-benchmark jump over [Gemini 4 Hydrogen](/tutorials/gemini-4-hydrogen-benchmarks/) is long-context retrieval: GraphWalks (256k to 1M tokens) climbs 28.3 points from 58.5% to 86.8%. In Google's internal live coding evaluations (vendor-reported figures), Helium also cut estimated coding costs by 20% to 30% at `medium`, completed `xhigh` turns up to 2x faster, reduced repeat file reads by 54%, lowered developer edit cancellations or reverts by 40%, and increased secure-from-the-start code generation on TrustyWebBench v1.8 from 1.5% to 7.5%.

## Gemini Helium vs Opus 5.5, Sonnet 5.5, and GPT-6.2 Sol {#gemini-helium-vs-rivals}

On Artificial Analysis v5.1, Gemini Helium `xhigh` (54.8) matches Claude Opus 5.5 `max` (55.1) at 69% lower cost per task ($3.80 vs. $12.22) and beats Claude Sonnet 5.5 `max` (52.0, $12.25), yet costs 3.3x more per task than OpenAI's GPT-6.2 Sol `max` (53.8, $1.14) because Helium consumes nearly four times as many output tokens per run.

Token verbosity explains why [cost per successful task](/tutorials/coding-agents-finops-cost-per-successful-task/) diverges from list price. On paper, Helium ($1.50/$7.50) is 25% cheaper per token than GPT-6.2 Sol ($2.00/$10.00) and Claude Sonnet 5.5 ($2.00/$10.00). In practice, output token volume flips the ranking between Anthropic and OpenAI:

| Model (Effort) | List price (In / Out per 1M) | AA Index v5.1 | Cost / task | Time / task | Output tokens / task | Output speed |
|---|---|---|---|---|---|---|
| **Gemini Helium (`high`)** | $1.50 / $7.50 | 49.8 | $2.28 | 6.4 min | 97.0k | 253 tok/s |
| **Gemini Helium (`xhigh`)** | $1.50 / $7.50 | 54.8 | $3.80 | 10.8 min | 165.8k | 256 tok/s |
| GPT-6.2 Sol (`high`) | $2.00 / $10.00 | 51.1 | **$0.65** | **6.3 min** | **23.9k** | 63 tok/s |
| GPT-6.2 Sol (`max`) | $2.00 / $10.00 | 53.8 | **$1.14** | 12.0 min | **45.4k** | 63 tok/s |
| GPT-6.1 Terra (`max`) | $1.00 / $5.00 | 47.0 | $1.08 | 22.0 min | 66.4k | 50 tok/s |
| Claude Sonnet 5.5 (`max`) | $2.00 / $10.00 | 52.0 | $12.25 | 38.9 min | 347.5k | 149 tok/s |
| Claude Opus 5.5 (`max`) | $4.00 / $20.00 | 55.1 | $12.22 | 28.8 min | 201.8k | 117 tok/s |
| Gemini 4 Carbon (`high`) | $4.00 / $20.00 | 55.1 | $8.80 | 25.8 min | 133.7k | 86 tok/s |
| Gemini 4 Neon (`xhigh`) | $3.00 / $15.00 | **59.1** | $7.52 | 20.9 min | 157.9k | 126 tok/s |

*Source: Artificial Analysis Intelligence Index v5.1 dataset, accessed December 19, 2026. Costs reflect AA's cache-adjusted weighted average across the nine index evaluations.*

- **Helium vs. Claude Opus 5.5 and Sonnet 5.5:** Both Anthropic models generate far more tokens on max effort—347.5k output tokens per task for Sonnet 5.5 and 201.8k for Opus 5.5—pushing their index bills above $12 per task (consistent with our earlier breakdown of [Claude Opus 5.5 pricing by effort level](/tutorials/claude-opus-5-5-pricing/)). Helium `xhigh` delivers virtually identical overall intelligence to Opus 5.5 (54.8 vs. 55.1) for $3.80 and finishes 2.7x faster, though Sonnet 5.5 still leads on Terminal-Bench 4.1 (65.2% on AA / 63.9% cheating-adjusted in Google's table) and AA-Briefcase (1,804 vs. 1,753 Elo).
- **Helium vs. GPT-6.2 Sol:** Across the same nine benchmarks (covered previously in our [GPT-6.2 benchmarks review](/tutorials/gpt-6-2-benchmarks/)), GPT-6.2 Sol `high` beats Helium `high` (51.1 vs. 49.8) in identical wall time (6.3 vs. 6.4 minutes) while costing 3.5x less ($0.65 vs. $2.28). At maximum effort, GPT-6.2 Sol `max` trails Helium `xhigh` by 1.0 point (53.8 vs. 54.8) yet uses 45.4k output tokens and 3.6M input tokens per task versus Helium's 165.8k output tokens and 16.4M input tokens—yielding a $1.14 vs. $3.80 task bill. Where Helium wins decisively over Sol is raw token throughput (256 vs. 63 tok/s), time to first answer token (25.89 s vs. 105.36 s), AutomationBench partial score (85.2% vs. 68.9%), and AA-Briefcase document output (1,753 vs. 1,607 Elo).

## Gemini Helium vs Neon: Multi-Model Routing and Safety Gains {#gemini-helium-vs-neon}

Gemini Helium sits one tier below [Gemini 4 Neon](/tutorials/gemini-4-neon-benchmarks/) ($3.00/$15.00 per million tokens, AA v5.1 score 59.1, $7.52 per task), serving as the fast 256 tok/s parallel executor while Neon or Carbon handles top-level planning—and Google confirmed to Ars Technica that dropping the "4" prefix marks a permanent shift to element-only model names.

That naming change drew sharp criticism in the 458-point Hacker News launch thread, where developers pointed out that element names (`Hydrogen`, `Helium`, `Neon`, `Carbon`, `Argon`) encode neither relative capability nor price tier—a frustration already visible across our [Gemini 4 models comparison](/tutorials/gemini-4-models/)—and that swapping Hydrogen out in Antigravity just 36 days after launch broke mid-turn workflows for some users. The release also arrived two days after Google's vetted-partner cybersecurity model covered in our [Gemini Titanium benchmarks](/tutorials/gemini-titanium-benchmarks/).

Inside Google Antigravity, Google wires Neon and Helium together directly through Orchestrator and `/swarm` (explored in our [Antigravity Teamwork and Swarm guide](/tutorials/antigravity-teamwork/)): Neon plans system architecture and triages failures, while multiple concurrent Helium instances run codebase lookups, file edits, test runs, and browser verification at half the per-token cost and twice the output speed (256 vs. 126 tok/s). In the Gemini API, developers can mirror that pattern inside one conversation by passing `previous_interaction_id` across turns between `gemini-4-neon` and `gemini-helium`.

For autonomous agent loops, Helium also tightens prompt-injection and shortcut defenses compared to Hydrogen:

- **Indirect prompt injection:** On Gray Swan's Indirect Prompt Injection Benchmark 2.0, Helium's attack success rate dropped to 1.3% over 15 attempts, down from 3.7% on Hydrogen and below the 3.1%–9.0% range Google reports for competing peers in its class.
- **Biological misuse & benign refusals:** On Gray Swan's biological red-teaming suite, successful attacks fell roughly 3x versus Hydrogen while false refusals on benign graduate-level science prompts dropped from 6.3% to 3.9%.
- **Agent discipline (Google internal evals):** Coding shortcuts fell from 3.2% (Hydrogen) to 1.2%, attempts to bypass constraints on impossible tasks dropped by half, and misaligned actions occurred in fewer than 1 in 1,000 multi-step agent runs.

## Gemini Helium Pricing, Limits, and API Migration Checklist {#gemini-helium-pricing-migration}

Gemini Helium keeps Hydrogen's $1.50/$7.50 standard rate across a unified 1,048,576-token context window (with a 50% discount on Batch and Flex tiers), while introducing four API default changes that can silently alter token bills or return HTTP 400 errors if you migrate from `gemini-4-hydrogen` or `gemini-3.8-flash` without updating request payloads.

### Gemini Helium API pricing tiers (per 1M tokens)

| Tier | Input | Output (incl. thinking) | Implicit cache hit (≥4,096 tokens) | Data used to improve Google products |
|---|---|---|---|---|
| Free Tier | $0.00 | $0.00 | $0.00 | Yes |
| Standard (Paid) | $1.50 | $7.50 | $0.075 (95% off) | No |
| Batch API (Paid) | $0.75 | $3.75 | $0.0375 | No |
| Flex Inference (Paid) | $0.75 | $3.75 | $0.0375 | No |
| Priority Inference (Paid) | $2.70 | $13.50 | $0.135 | No |

*Source: Google AI Studio `gemini-helium` model documentation, accessed December 19, 2026. Google Search and Maps grounding include 5,000 free monthly requests shared across Gemini 3+ models, then $14 per 1,000 requests (Search capped at 1,500 requests/day).*

### Context limits and migration gotchas

Google AI Studio's API documentation sets the unified context window at **1,048,576 tokens** (shared across input, thinking, and output) and caps synchronous per-request output at **65,536 tokens** (Google's Model Card text cites a 128K synchronous default, so follow the 65,536 API cap in production and set `background: true` for long decode past 64K). Before switching `model="gemini-helium"`, check five concrete changes:

1. **Video `processing` defaults to `"auto"` on sync calls—but not in background jobs.** Synchronous requests automatically route short clips statically and long videos agentically (saving up to 88% tokens on long footage), whereas requests with `background: true` fall back to `"static"` unless you explicitly pass `"processing": "auto"`.
2. **PDFs default to 288 DPI rendered page images only.** Omitting document `processing` options drops embedded text extraction; Helium reads PDF text visually from rendered `page_image` layers. If your pipeline needs raw extracted text alongside page images, pass `content_layers: ["page_image", "page_text"]`—and note that explicitly requesting `page_text` bills the extracted text tokens separately.
3. **Explicit context caching is unsupported.** Remove `cachedContents` and `caches.create` calls; Helium only supports automatic implicit caching on prompts of at least 4,096 tokens.
4. **Remove legacy sampling parameters.** In-range `temperature` and `top_p` values are ignored (out-of-range values return `400`), and `top_k` is unsupported in the Interactions API and returns a `400` validation error regardless of value.
5. **Check unsupported modalities.** `gemini-helium` accepts text, images, audio, video, and documents (PDF, Office, OpenDocument), and outputs text only. Audio generation, image generation, and the real-time Live API are not supported on this endpoint.

For most engineering teams migrating off Hydrogen or testing a new agent worker tier, start by pinning `thinking_level: "medium"` for interactive coding loops ($0.91/task, 2.9 min) and `thinking_level: "high"` for complex pull requests ($2.28/task, 6.4 min), keeping `minimal` for sub-3-second routing and reserving `xhigh` for escalations where you would otherwise pay $7.50–$12+ per task for Neon, Carbon, or Opus 5.5.

## References {#references}

1. Koray Kavukcuoglu, Google DeepMind — [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) (December 18, 2026)
2. Google DeepMind — [Gemini Helium Model Card](https://deepmind.google/models/model-cards/gemini-helium/) and [Evaluation Methodology PDF](https://deepmind.google/models/evals-methodology/gemini-helium/) (December 18, 2026)
3. Google AI Studio — [What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium) and [Gemini Helium Model Specs & Pricing](https://aistudio.google.com/docs/models/gemini-helium) (December 2026)
4. Artificial Analysis — [Gemini Helium: Intelligence, Performance & Price Analysis (Intelligence Index v5.1)](https://artificialanalysis.ai/models/gemini-helium) (accessed December 19, 2026)
5. Google Antigravity Team — [Gemini Helium in Google Antigravity](https://antigravity.google/blog/gemini-helium-in-google-antigravity/) (December 18, 2026)

