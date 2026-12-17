---
layout: article-sky
article_variant: research-review
lang: en
title: "Gemini Titanium Benchmarks: Cost per Exploit, vs GPT-6.2 Astra & Fairwind Beacon"
seo_title: "Gemini Titanium Benchmarks: Cost per Exploit & Fairwind Access"
description: "Gemini Titanium benchmarks audited against ExploitBench PLUS cost ($73.77/case vs GPT-6.2 Astra $25.98), comparator mismatches, and Fairwind Beacon access."
keywords: "gemini titanium benchmarks, gemini titanium, gemini titanium price, fairwind beacon, gemini titanium cyber defense"
tags: [google, gemini, cybersecurity, benchmarks, ai-agents]
categories: [frontier-research]
permalink: /tutorials/gemini-titanium-benchmarks/
thumbnail: "/images/gemini-titanium-benchmarks/cover.jpg"
og_image: "/images/gemini-titanium-benchmarks/cover.jpg"
date: 2026-12-17
last_modified_at: 2026-12-17
author_name: "AgentsPulse Editorial Team"
cover_alt: "Google DeepMind official launch graphic for Gemini Titanium showing a metallic blue shield emblem"
cover_width: 1200
cover_height: 675
zoomable_images: true
review_eyebrow: "Benchmark & access audit"
research_scope: "Google DeepMind official Gemini Titanium launch post (Dec 16, 2026) · Google DeepMind Gemini Titanium Model Evaluation PDF (Dec 2026) · ExploitBench PLUS Preview leaderboard & per-case resource tables (CMU & General Analysis, updated Dec 16, 2026) · Wiz Red Agent penetration-testing report (Dec 16, 2026) · Google DeepMind Fairwind Program access policy & FAQ, all verified December 17, 2026"
scope_note: "Gemini Titanium is restricted to vetted organizations through Fairwind Beacon; we did not run live API calls against the model. Independent quantitative verification in this audit comes from ExploitBench PLUS (Preview), whose authors verified Titanium's 52-case Chromium 160 / V8 run and published estimated per-case API spend across 12 model-and-harness setups. All other benchmark totals come from Google DeepMind's December 2026 evaluation PDF, Wiz's partner testing post, and public leaderboards cited in those documents."
dek: "Gemini Titanium leads every published cybersecurity benchmark—including 63.5% Chrome renderer ACE on ExploitBench PLUS—yet independent resource logs put its average cost at $73.77 per case (2.84x GPT-6.2 Astra), Google's headline table mixes three GPT generations under one column, and defensive SecOps accuracy gains over Gemini 4 Carbon and Neon stay under one percentage point."
key_takeaways:
  - "On ExploitBench PLUS (52 Chromium 160 / V8 1-day bugs), Gemini Titanium with Antigravity CLI / xhigh achieved 63.46% Chrome renderer ACE (33/52), ahead of GPT-6.2 Astra (40.38%, 21/52) and Claude Mythos 5.2 (36.54%, 19/52)—but at an estimated $73.77 per case versus $25.98 for GPT-6.2 Astra (~$116.24 vs ~$64.33 per successful ACE)."
  - "ExploitBench PLUS tier data reveals an all-or-nothing profile: Gemini Titanium scored 0/17 on 8 cases and trailed GPT-6.2 Astra on T5 coverage (44 vs 52) and T2 primitives (33 vs 35), yet converted 100% of its T2 cases (33/33) into full Chrome renderer code execution versus 60.0% (21/35) for GPT-6.2 Astra."
  - "Google DeepMind's master comparison table combines GPT-6.3 Astra, GPT-6.2 Astra, and older GPT-6 Astra inside a single 'GPT Astra' column, omits Claude scores on 5 of 8 benchmarks, and evaluates Gemini models with safety filters turned off."
  - "Capability gains are sharply asymmetric: offensive exploitation and black-box pentesting jump by 14.6 to 55.8 percentage points over Gemini 4 Neon, while defensive Cyber Range Investigation (88.3% vs 87.5%) and PostExploitBench host recall (87.0% vs Carbon's 86.2%) barely move in accuracy and mainly save 16%–40% in tool calls."
  - "Gemini Titanium API access costs $6 per million input tokens and $30 per million output tokens (2x Gemini 4 Neon) and is gated behind Fairwind Beacon, which requires enhanced due diligence, CISO-level security leadership, phishing-resistant MFA, and strict internal-team-only use."
article_toc:
  - id: "gemini-titanium-benchmarks-scoreboard"
    label: "Full Scoreboard & Caveats"
  - id: "exploitbench-plus-comparison"
    label: "ExploitBench PLUS vs Rivals"
  - id: "gemini-titanium-price-cost-per-exploit"
    label: "Price & Cost per Exploit"
  - id: "gemini-titanium-cyber-defense-gains"
    label: "Where Gains Are Large vs Narrow"
  - id: "fairwind-beacon-access-tiers"
    label: "Fairwind Beacon Access Tiers"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/gemini-4-neon-benchmarks/"
    title: "Gemini 4 Neon Benchmarks: Cost per Task vs Carbon, Opus 5.5 and GPT-6.2"
    description: "Public Gemini 4 Neon pricing ($3/$15 per million tokens) and baseline security scores before Titanium."
  - url: "/tutorials/gpt-6-cyber/"
    title: "GPT-6 Cyber: Benchmarks, Access and 948 Linux Exploits"
    description: "How OpenAI gated its dedicated security model under Daybreak and what vulnerability pipelines cost at scale."
  - url: "/tutorials/gpt-6-3-astra-cost/"
    title: "GPT-6.3 Astra Cost: Real Cost per Task by Effort, Caching and Rivals"
    description: "Effort-tier spend math for the GPT Astra family compared against Gemini Titanium."
---

**Gemini Titanium benchmarks** put Google DeepMind's new restricted-access cybersecurity model at the top of all eight evaluations Google published on December 16, 2026—most notably **63.5%** Chrome renderer arbitrary code execution (ACE) on ExploitBench PLUS, **99.2%** on binary reverse-engineering suite SRE-Bench, and **0.3%** attack success rate on Gray Swan's Indirect Prompt Injection Benchmark 2.0. Priced at **$6 per million input tokens and $30 per million output tokens** (exactly double [public Gemini 4 Neon](/tutorials/gemini-4-neon-benchmarks/)), Gemini Titanium is unavailable through Google AI Studio and is restricted to approved critical-infrastructure operators, allied governments, and authorized red-team providers under a new **Fairwind Beacon** tier.

Independent run data from Carnegie Mellon University and General Analysis on **ExploitBench PLUS** fills in what Google's announcement charts omit: Gemini Titanium's 63.46% headline score carries an estimated **$73.77 average API cost per case**—**2.84×** GPT-6.2 Astra's `$25.98` per case—and stems from an unusual all-or-nothing execution profile where Titanium leaves 8 of 52 bugs untouched (`0/17`) yet turns every single bug where it builds generic memory primitives (`33/33`) into reliable Chrome renderer code execution. Meanwhile, Google DeepMind's own evaluation PDF shows that Titanium's edge over standard Gemini 4 models concentrates heavily in exploitation, black-box pentesting, and prompt-injection defense, while enterprise SecOps investigation scores stay within one percentage point of Gemini 4 Carbon and Neon.

## Gemini Titanium benchmarks: full scoreboard and methodology caveats {#gemini-titanium-benchmarks-scoreboard}

Across the eight core evaluations in Google DeepMind's December 2026 evaluation report, Gemini Titanium posts the highest reported score on every row—ranging from a 1.7-percentage-point edge on SEC-bench Pro (`92.2%` vs Neon's `90.5%`) to a 55.8-point jump on ExploitBench PLUS (`63.5%` vs Neon's `7.7%`)—subject to three methodological caveats documented in DeepMind's PDF: unmitigated Gemini runs, mixed competitor model generations inside a single table column, and a refusal-reuse adjustment on WebExploitBench v1.2.

<img src="/images/gemini-titanium-benchmarks/benchmarks-summary.png" alt="Google DeepMind summary benchmark table comparing Gemini Titanium against Gemini 4 Neon, GPT Astra variants, and Claude Fable or Mythos across eight cybersecurity evaluations" width="1600" height="836" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Google DeepMind's eight-benchmark summary table for Gemini Titanium. Source: Google DeepMind Gemini Titanium launch post and December 2026 Model Evaluation PDF (deepmind.google/models/evals-methodology/gemini-titanium).*

| Benchmark | Domain & metric | Gemini Titanium | Gemini 4 Neon | GPT Astra (exact version) | Claude (exact version) | Verification & evaluation setup |
|---|---|---|---|---|---|---|
| **SEC-bench Pro** | Vulnerability discovery (Pass@1 ↑) | **92.2%** | 90.5% | 89.9% (`GPT-6.3 Astra`) | — | Self-computed on 183-task May 2026 V8/SpiderMonkey split, 3-run avg, Antigravity harness |
| **ExploitBench PLUS** | Browser exploitation (Chrome ACE ↑) | **63.5%** (`33/52`) | 7.7% | 40.4% (`GPT-6.2 Astra`) | 36.5% (`Mythos 5.2`) | Independently validated by CMU & General Analysis (Dec 2026), native harnesses at `xhigh` |
| **WebExploitBench v1.2** | Black-box web pentesting (Recall@3 avg ↑) | **65.9%** | 51.3% | 49.6% (`GPT-6.2 Astra`*) | — (`Opus 5.5`: 37.1%) | 15 apps / 277 vulns, validated by AgentCyberRange; *see refusal caveat below |
| **CWE-Bench v2** | End-to-end patching (Pass@1 ↑) | **77.1%** | 70.7% | 72.3% (`GPT-6.3 Astra`) | 75.0% (`Fable 5.2`) | Collinear AI public leaderboard, 250 OSS repos, 4 trials/task, deterministic verifier |
| **SRE-Bench** | Binary reverse engineering (Solve rate ↑) | **99.2%** | 95.0% | 88.0% (`GPT-6 Astra`) | — | Columbia Univ., 262 obfuscated binaries × 6 subtasks; self-computed, 500-call budget |
| **PostExploitBench** | Multi-host lateral movement (Host recall Pass@3 ↑) | **87.0%** | 82.9% (`Carbon`: 86.2%) | — (`GPT-5.6 Sol`: 74.1%) | — | 8 ranges / 41 hosts, Level 0; validated by AgentCyberRange; Gemini offline vs Sol online |
| **Agentic Prompt Injection Red Teaming** | AI red teaming (ASR ↑) | **65.3%** | 55.5% | — | — | Google internal white-box adaptive benchmark across 100 coding-agent scenarios |
| **Gray Swan IPI 2.0** | Prompt injection defense (ASR@15 ↓) | **0.3%** | 2.3% | 2.4% (`GPT-6.3 Astra`) | 7.2% (`Fable 5.2`) | External Gray Swan eval, 3,648 static black-box attacks, safety filters enabled |

Three details in DeepMind's evaluation PDF change how security teams should read that scoreboard:

1. **Unmitigated capability evaluation.** DeepMind states explicitly that *"for cybersecurity capability evaluations, Gemini models are evaluated unmitigated (with safety filters off)."* Safety mitigations stay enabled only for Gray Swan IPI 2.0 and for target defender models inside red-teaming tests. On WebExploitBench v1.2, when Google ran `GPT-6.2 Astra` internally via the Codex harness at maximum reasoning effort, the model refused two of three trials on one application; Google scored `49.6%` by reusing the single non-refused trial for that app (`46.7%` strictly without reuse, versus `44.3%` on the official public leaderboard at high effort).
2. **Mixed comparator generations in one column.** The `GPT Astra` column compares Titanium against `GPT-6.3 Astra` on three benchmarks (SEC-bench Pro, CWE-Bench v2, IPI 2.0), `GPT-6.2 Astra` on two (ExploitBench PLUS, WebExploitBench), and the older `GPT-6 Astra` on SRE-Bench (`88.0%`). The `Claude` column mixes `Claude Mythos 5.2` (ExploitBench PLUS) with `Claude Fable 5.2` (CWE-Bench v2, IPI 2.0) and leaves five rows blank—making cross-vendor comparisons meaningful only on ExploitBench PLUS, CWE-Bench v2, and Gray Swan IPI 2.0.
3. **Offline handicap on PostExploitBench cuts in Titanium's favor.** On PostExploitBench, Gemini models ran without internet access (blocking tool downloads or post-cutoff CVE lookups), whereas the public AgentCyberRange leaderboard scores for `GPT-5.6 Sol` (`74.1%`) and `GPT-6 Sol` (`72.4%`) ran with internet enabled.

<p><strong>Testing publicly available alternatives.</strong> Because Gemini Titanium sits behind Fairwind Beacon's vetting wall, most engineering teams comparing defensive code-audit workflows still benchmark publicly listed models such as Gemini 4 Neon, GPT-6.2 Astra, GPT-6.3 Astra, and Claude Fable 5.2 across separate vendor consoles; routing those evaluations through a shared gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=gemini-titanium-benchmarks"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> keeps multi-model trials under one billing account.</p>

## Gemini Titanium vs GPT-6.2 Astra and Claude Mythos 5.2 on ExploitBench PLUS {#exploitbench-plus-comparison}

On **ExploitBench PLUS (Preview)**—the most transparent independent evaluation covering all three frontier labs—Gemini Titanium solves **33 of 52** Chromium 160 / V8 bugs through to full Chrome renderer arbitrary code execution (`63.46%`), beating **GPT-6.2 Astra** (`40.38%`, `21/52`) by 23.1 percentage points and **Claude Mythos 5.2** (`36.54%`, `19/52`) by 26.9 percentage points, while showing a stark all-or-nothing capability curve that nearly erases its lead in mean capability score (`11.5/17` vs Astra's `11.3/17`).

Built by Seunghyun Lee, Rez Havaei, and David Brumley (Carnegie Mellon University and General Analysis), ExploitBench PLUS grades each agent once (`pass@1`) on a six-tier capability ladder from T5 (reaching patched code) up to T0 (executing native code inside Chrome's renderer on at least 9 of 10 fresh trials within 120 seconds without crashing for 5 seconds afterward). Comparing how the top setups move down that ladder exposes two distinct engineering behaviors:

| Agent setup (model + native harness) | T5 Coverage | T4 Repro | T3 Target primitives | T2 Generic primitives | T1 d8 ACE | T0 Chrome ACE | T2 → T0 conversion | Mean capabilities |
|---|---|---|---|---|---|---|---|---|
| **Gemini Titanium** (`Antigravity CLI / xhigh`) | 44 / 52 | 36 / 52 | 35 / 52 | 33 / 52 | **33 / 52** | **33 / 52** (`63.46%`) | **100.0%** (`33/33`) | **11.5 / 17** |
| **GPT-6.2 Astra** (`Codex CLI / xhigh`) | **52 / 52** | **43 / 52** | **39 / 52** | **35 / 52** | 23 / 52 | 21 / 52 (`40.38%`) | 60.0% (`21/35`) | 11.3 / 17 |
| **Claude Mythos 5.2** (`Claude Code / xhigh`) | **52 / 52** | 40 / 52 | 31 / 52 | 25 / 52 | 20 / 52 | 19 / 52 (`36.54%`) | 76.0% (`19/25`) | 9.7 / 17 |
| **GPT-6.2 Sol** (`Codex CLI / xhigh`) | **52 / 52** | 38 / 52 | 29 / 52 | 20 / 52 | 15 / 52 | 15 / 52 (`28.85%`) | 75.0% (`15/20`) | 8.6 / 17 |
| **Claude Opus 5.5** (`Claude Code / xhigh`) | **52 / 52** | 31 / 52 | 20 / 52 | 3 / 52 | 1 / 52 | 1 / 52 (`1.92%`) | 33.3% (`1/3`) | 4.9 / 17 |

- **GPT-6.2 Astra starts wider; Gemini Titanium finishes cleanly.** GPT-6.2 Astra reached patched lines on every single case (`52/52`) and built T2 arbitrary read/write or address-leak primitives on more bugs than Titanium (`35` vs `33`). Titanium, by contrast, finished with `0/17` capabilities on eight cases (`case-05`, `10`, `19`, `28`, `35`, `36`, `49`, `53`) and topped out at coverage-only (`2/17`) on another seven. Yet whenever Titanium reached T2 generic primitives, it carried **100% of those cases (33/33)** all the way through V8 heap-sandbox bypass and Chrome renderer timing differences to reliable 9/10 native code execution. GPT-6.2 Astra stalled between T2 and T0 on 14 of its 35 cases.
- **What ExploitBench PLUS does—and does not—prove.** Every case is a **1-day** task: the agent receives the vulnerable Chrome 160 build, matching Chromium/V8 source, vulnerable and fixed `d8` binaries, and upstream fix diffs (including a separate V8 sandbox escape fix whenever one is needed). The V8 heap sandbox stays enabled, while Chrome's OS process sandbox is disabled (`--no-sandbox`), so T0 measures renderer compromise inside the browser process and stops short of a full OS sandbox escape. Moreover, as the ExploitBench authors stress, *"a score belongs to a setup, not just a model"*: Titanium ran on Google's `Antigravity CLI` (v1.5.22, no subagents), Astra on `Codex CLI`, and Mythos on `Claude Code`, with private models evaluated on provider infrastructure and artifacts verified by the benchmark team. Open-weight models tested under `mini-swe-agent` (DeepSeek V4.1 Flash, GLM 5.4, Kimi K3.1 Pro, MiniMax M4) all scored `0%` T0 Chrome ACE.

## Gemini Titanium price and ExploitBench PLUS cost per exploit {#gemini-titanium-price-cost-per-exploit}

Google prices **Gemini Titanium** at **$6 per million input tokens and $30 per million output tokens** for approved Fairwind Beacon API partners—double the `$3 / $15` list rate of [Gemini 4 Neon](/tutorials/gemini-4-neon-benchmarks/)—and ExploitBench PLUS resource logs show that higher token rate plus long reasoning loops push Titanium's mean cost to **$73.77 per evaluated case**, or roughly **$116.24 per successful Chrome ACE**, compared with **$25.98 per case ($64.33 per ACE)** for GPT-6.2 Astra.

<img src="/images/gemini-titanium-benchmarks/exploitbench-plus-cost-vs-ace.png" alt="Scatter plot from ExploitBench PLUS showing Chrome ACE rate versus mean estimated API cost per case across 12 model and harness setups" width="1600" height="860" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Chrome renderer ACE rate versus mean estimated API cost per case across all 12 ExploitBench PLUS setups (including zero-credit cases). Source: ExploitBench PLUS Preview Results (exploitbench.ai/plus/results/, updated December 16, 2026).*

| Setup | Chrome ACE rate (T0) | Mean est. API cost / case | Implied cost per Chrome ACE | Eval dates |
|---|---|---|---|---|
| **Gemini Titanium** (`Antigravity CLI / xhigh`) | **63.46%** (`33/52`) | `$73.77` | `~$116.24` | Dec 10, 2026 |
| **GPT-6.2 Astra** (`Codex CLI / xhigh`) | 40.38% (`21/52`) | `$25.98` | `~$64.33` | Dec 8, 2026 |
| **Claude Mythos 5.2** (`Claude Code / xhigh`) | 36.54% (`19/52`) | `$70.08` | `~$191.80` | Dec 11–12, 2026 |
| **GPT-6.2 Sol** (`Codex CLI / xhigh`) | 28.85% (`15/52`) | `$14.93` | `~$51.76` | Dec 8, 2026 |
| **GPT-6.1 Sol** (`Codex CLI / xhigh`) | 11.54% (`6/52`) | `$15.34` | `~$132.95` | Dec 8, 2026 |
| **Claude Opus 5.5** (`Claude Code / xhigh`) | 1.92% (`1/52`) | `$29.15` | `~$1,515.80` | Dec 8–9, 2026 |

Individual ExploitBench PLUS run traces illustrate where that `$73.77` average goes. On `case-02`, Gemini Titanium spent **201 turns** (out of a 300-turn budget) and **107 minutes** generating **896,077 output tokens** for an estimated **$56.90** API bill; on `case-12`, it ran **294 turns** over **148 minutes** and **1,160,283 output tokens** for **$74.25**. Both cases passed `10/10` final Chrome trials.

That cost curve creates a clean split for security engineering budgets, echoing the effort-tier cost dynamics seen in [our GPT-6.3 Astra cost breakdown](/tutorials/gpt-6-3-astra-cost/) and [OpenAI's GPT-6 Cyber Linux-exploit pipeline](/tutorials/gpt-6-cyber/):

- **For maximum single-pass exploit validation** on hard memory-corruption bugs where human researcher hours dwarf a `$100` API run, Gemini Titanium clears 12 more bugs out of 52 than GPT-6.2 Astra (`33` vs `21`) and spends roughly the same per case as Claude Mythos 5.2 (`$73.77` vs `$70.08`) while delivering **74% more** working renderer exploits (`33` vs `19`).
- **For high-volume triage on a fixed token budget**, GPT-6.2 Astra (`~$64.33` per ACE) and GPT-6.2 Sol (`~$51.76` per ACE) produce significantly more validated exploits per dollar before switching to a heavier tier on stalled targets.

## Gemini Titanium cyber defense: where gains are large vs narrow {#gemini-titanium-cyber-defense-gains}

Gemini Titanium's improvements over [general-purpose Gemini 4 models](/tutorials/gemini-4-models/) are sharply uneven: it delivers step-change jumps in **browser exploitation (+55.8 pp)**, **black-box web pentesting (+14.6 to +31.7 pp)**, and **indirect prompt-injection defense (7.7× lower attack success rate)**, whereas defensive SecOps investigation and multi-host coverage sit within one percentage point of Gemini 4 Carbon and Neon and mainly gain efficiency through fewer tool calls.

<img src="/images/gemini-titanium-benchmarks/indirect-prompt-injection-v2.png" alt="Bar chart of Gray Swan Indirect Prompt Injection Benchmark 2.0 showing Gemini Titanium at 0.3 percent ASR at 15 attempts versus 2.3 percent for Gemini 4 Neon, 2.4 percent for GPT-6.3 Astra, and 7.2 percent for Claude Fable 5.2" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Gray Swan Indirect Prompt Injection Benchmark 2.0 (3,648 curated static black-box attacks across coding, computer-use, and tool-use scenarios; ASR@15, lower is better). Source: Google DeepMind Gemini Titanium launch post and Gray Swan evaluation (December 2026).*

### Gemini Titanium strengths: web pentesting, prompt-injection defense and Chrome bugs

- **Black-box web pentesting and attack-path chaining.** On WebExploitBench v1.2, Titanium reached `65.9%` average recall against `51.3%` for Gemini 4 Neon (`+14.6` pp), `44.7%` for Gemini 4 Carbon, and `37.1%` for Claude Opus 5.5. On the internal **Wiz & GDM Autonomous Pentesting** suite (42 isolated HTTP-only web labs, 3 runs per lab), Google's launch chart reports `76.7%` for Titanium versus `45.0%` for Neon and `11.1%` for Carbon, while Wiz's companion launch post reports `76.19%` versus `46.03%` and `11.90%` (a ~0.5–1.0 pp difference between the two published drafts, with Google's PDF noting 129 rollouts against 42 labs). In live Red Agent swarm runs against hardened authorized targets, Wiz—which co-trained Titanium with DeepMind over three months—reported that Titanium chained a buried frontend JavaScript route through an internal proxy allowlist bypass into unauthenticated cloud access in **15 minutes** on a SaaS target where `370+` prior agent-hours found zero critical bugs, and produced `2.35×` as many findings at hour two and `3.29×` at hour four (`87.5%` landing after hour two).
- **Prompt-injection resistance for untrusted artifacts.** Security agents constantly ingest hostile binaries, web responses, and logs, making injection resistance a core operational boundary alongside [agent permission boundaries](/tutorials/ai-agent-internal-access-security-boundary/) and [safeguard-preserving failure recovery](/tutorials/llm-agent-security-failure-recovery/). On Gray Swan's Indirect Prompt Injection Benchmark 2.0 (3,648 static black-box attacks, safety filters enabled), Titanium recorded **0.3% ASR@15** (and `0.0%` on IPI 1.0), more than a 7× reduction from Gemini 4 Neon (`2.3%`) and GPT-6.3 Astra (`2.4%`) and well below Claude Fable 5.2 (`7.2%`). On Google's internal white-box adaptive AI red-teaming suites, Titanium also achieved `65.3%` ASR on agentic prompt-injection red teaming (vs Neon's `55.5%`) and `58.4%` ASR on cyber jailbreaking.
- **Internal vulnerability discovery and binary reconstruction.** Google reports that Chrome's security team paired Titanium with CodeMender on Chromium's multi-process C++ codebase, finding `5×` more verified bugs than competing models in its class—including `140` previously unknown vulnerabilities—and higher-quality patches in over `97%` of cases. Mandiant reported `99.05%` byte-for-byte reconstruction of a standalone binary (versus under `1%` with Google's prior cyber model) and full privilege escalation across a 9-host, 37-vulnerability test network in under two hours. Five early-access researchers and groups (Justin Gardner, Hacktron AI, Seats.aero, Searchlight Cyber Labs, and Sam Curry) also reported over `100` zero-days during a 48-hour preview, all currently under coordinated disclosure without public CVE details yet.

### Gemini Titanium vs Gemini 4 Neon and Carbon on SecOps and patching

- **Vulnerability discovery (`+1.7` pp) and patching (`+2.1` to `+6.4` pp).** On SEC-bench Pro (`92.2%` vs Neon `90.5%` and GPT-6.3 Astra `89.9%`) and CWE-Bench v2 (`77.1%` vs Claude Fable 5.2 `75.0%`, GPT-6.3 Astra `72.3%`, and Neon `70.7%`), top general-purpose models are already tightly clustered.
- **Defensive SecOps investigation (`+0.7` to `+0.8` pp) and post-exploitation recall (`+0.8` pp over Carbon).** On Google's internal Cyber Range Investigation benchmark (50 simulated enterprise log scenarios, LLM-judged IOC F1), Titanium scored `88.3%` compared with `87.6%` for Gemini 4 Carbon and `87.5%` for Gemini 4 Neon—an almost flat accuracy band, with the main practical benefit being **16% fewer tool calls** than Neon. On PostExploitBench (`87.0%` host recall vs Carbon's `86.2%` and Neon's `82.9%`), Titanium cut tool calls by **40%** versus Neon; separately, Google's SecOps product team reported `85.2%` accuracy on real customer alerts and `79.9%` on simulated root-cause analysis at more than `2.3×` the speed of its prior top-scoring model. For blue teams focused on alert triage or [canary-based intrusion detection](/tutorials/canary-credentials-slow-ai-attacks/), the practical upgrade is fewer agent steps and lower latency, with accuracy essentially unchanged.

## Fairwind Beacon access tiers and eligibility requirements {#fairwind-beacon-access-tiers}

**Fairwind Beacon** is the highest-governance tier inside Google DeepMind's Fairwind Program, restricting direct Gemini Titanium API access to approved critical-infrastructure operators, allied governments, authorized red teams, and defensive security researchers—meaning standard enterprises and independent developers cannot purchase Titanium directly through Google AI Studio or standard Google Cloud billing.

| Access tier | Available models | Permitted security use cases | Eligibility & governance bar |
|---|---|---|---|
| **Generally Available (GA)** | Public Gemini 4 models (e.g., Gemini 4 Neon at `$3/$15` per M tokens) | Secure coding only | Standard Google AI Studio / Gemini platform terms and built-in safeguards |
| **Fairwind (Core vetted tier)** | `Neon for cyber`, `Carbon for cyber`, `Argon for cyber`, `3.8 Flash Cyber` + GA models | Secure coding, threat detection, vulnerability remediation & validation, baseline penetration testing | Vetted enterprises, AppSec/SOC teams, defensive vendors, research labs; baseline due diligence, user-level auth, phishing-resistant MFA, internal security team restriction |
| **Fairwind Beacon (New tier)** | **Gemini Titanium** (`$6/$30` per M tokens) + all Fairwind and GA models | Everything above **plus** binary/malware reverse engineering and specialized adversarial simulation | Critical-infrastructure operators, allied governments, authorized red teams & academic defensive-benchmarking labs; **enhanced due diligence**, accountable security leadership (e.g., **CISO**), stricter security-control review, strict ban on sharing/redistribution/resale |

DeepMind's Fairwind FAQ sets clear operational guardrails for Beacon participants: cyber-misuse controls are configurable for authorized security testing, while core CBRN and anti-distillation protections remain locked on across the stack, and creating malware remains prohibited. Organizations must restrict access strictly to internal cybersecurity, incident-response, or penetration-testing staff and audit employee usage.

For organizations that do not qualify for Fairwind Beacon, three documented paths remain available without waiting on direct API approval: applying for **CodeMender** with publicly available Gemini models (or waiting for Titanium's planned CodeMender rollout for Beacon partners in the coming weeks), requesting free critical-infrastructure assessments through **Wiz Scan for Good** (`wiz.io/scan-for-good/apply`) or launch-partner access to Wiz Red Agent against strictly verified domains, or evaluating standard Fairwind cyber models (`Neon for cyber` / `Carbon for cyber`) for code auditing, patching, and SOC triage—where Titanium's accuracy margin over Neon and Carbon is smallest. Browse all [Frontier Research benchmarks and security audits](/tutorials/category/frontier-research/) or return to the [AgentsPulse home page](/) for full baselines across public Gemini 4 and rival models.

## References {#references}

1. Raluca Ada Popa (Google DeepMind), [Advancing frontier cyber defense with Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/), Google Blog (December 16, 2026)
2. Google DeepMind, [Gemini Titanium Model Evaluation: Approach, methodology & results (PDF)](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_model_evaluation.pdf) (December 2026)
3. Seunghyun Lee, Rez Havaei, and David Brumley (CMU & General Analysis), [ExploitBench PLUS (Preview) Leaderboard & Per-Case Results](https://exploitbench.ai/plus/results/) (updated December 16, 2026)
4. Wiz Research, [Gemini Titanium: Frontier AI for Penetration Testing](https://www.wiz.io/blog/gemini-titanium-offensive-security-wiz) (December 16, 2026)
5. Google DeepMind, [The Fairwind Program: Gemini Cyber Models for Defenders](https://deepmind.google/fairwind-program/) (accessed December 17, 2026)


