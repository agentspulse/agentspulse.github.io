---
layout: article-sky
article_variant: research-review
lang: en
title: "Copilot CLI Benchmarks: Hugging Face Harness Leaderboard, Cost, and BYOK Limits"
seo_title: "Copilot CLI Benchmarks: HF Harness Leaderboard & Cost"
description: "Copilot CLI v1.0.109 scores 53.2% across six open models on Hugging Face's Harness Leaderboard—tied #1 on all 6—at $0.40/trial, with key BYOK limits."
keywords: "copilot cli, copilot cli vs claude code, coding agent harness benchmark, coding agent harness leaderboard, coding agent harness"
tags: [github-copilot, copilot-cli, agent-harness, coding-agents, benchmarks]
categories: [ai-coding-agents]
permalink: /tutorials/copilot-cli-benchmarks/
thumbnail: "/images/copilot-cli-benchmarks/cover.jpg"
og_image: "/images/copilot-cli-benchmarks/cover.jpg"
date: 2026-12-11
last_modified_at: 2026-12-11
author_name: "AgentsPulse Editorial Team"
cover_alt: "Hugging Face Harness Leaderboard v0.1.16 Pareto frontier scatter plot comparing macro-average resolve rate against log-scale cost per trial across 20 coding-agent harnesses, with Mistral Vibe, OpenClaw, OpenHands SDK, Cline, OpenCode, and Copilot CLI on the Pareto frontier"
cover_width: 1273
cover_height: 693
zoomable_images: true
review_eyebrow: "Coding-agent harness benchmarks"
research_scope: "Hugging Face Harness Leaderboard v0.1.16 (updated Dec 11, 2026, 20 harnesses × 6 open-weight models, 95,040 scored attempts) · Harness Leaderboard CHANGELOG.md, harness-settings.md, and harnesses.json · Joël Niklaus release thread (Dec 5, 2026) and Satya Nadella post (Dec 8, 2026) · GitHub Blog agentic harness engineering post (June 25, 2026)"
scope_note: "Checked December 11, 2026. All open-weight benchmark scores, 95% confidence intervals, per-trial dollar costs, and offline probe configurations come directly from Hugging Face's Harness Leaderboard v0.1.16. GitHub's June 2026 closed-model figures are cited separately as vendor-reported architecture context."
dek: "Early December coverage focused on Copilot CLI v1.0.109 tying OpenCode at 52.3% across five models. On Hugging Face's live v0.1.16 Harness Leaderboard—after adding Qwen4-35B-A3B and re-running 2,575 throttled Flint trials—six harnesses share first place in raw resolve rate, yet Copilot CLI stands alone as the only harness tied for first on all six open-weight models."
key_takeaways:
  - "On Hugging Face Harness Leaderboard v0.1.16 (updated December 11, 2026), Copilot CLI v1.0.109 leads point estimates at 53.2% macro-average resolve rate (95% CI 50.7%–55.6%) in a six-way statistical tie with OpenCode (52.9%), Kimi Code (52.3%), mini-swe-agent (51.9%), Grok Build (51.7%), and DeepSeek Harness (51.3%)."
  - "Cross-model consistency separates Copilot CLI from the rest of the 20-harness field: it is the only harness statistically tied for first on all 6 of 6 open-weight models, whereas OpenCode ties on 4 of 6, Codex drops to 20th on GLM-5.3-Flash (47.3%), and Claude Code ties on 3 of 6."
  - "At $0.40 per trial ($0.82 per solved task), Copilot CLI sits on the six-harness Pareto frontier alongside OpenCode ($0.36, $0.76/solve), Cline ($0.33, $0.76/solve), and OpenHands SDK ($0.26, $0.67/solve), tying for first in the 70/30 score-cost index at 88.0 behind OpenHands SDK's 90.7 point estimate."
  - "Swapping harnesses flips 27.6% of tasks versus 24.4% from re-running the same harness (+3.2 points above rerun noise), while cost varies by 2.5× across the board ($0.24 to $0.61 per trial)."
  - "Running Copilot CLI on custom open-weight models via BYOK providers.json carries sharp configuration traps: omitting maxPromptTokens forces a 128,000-token prompt budget even on 1M-context models, omitting capabilities.supports.vision disables image reading, and mismatched reasoning fields cut GLM-5.3-Flash and DeepSeek-V4.1-Flash scores by 6 to 23 points before Hugging Face patched its proxy."
article_toc:
  - id: "copilot-cli-benchmark-scores"
    label: "HF Harness Leaderboard Scores"
  - id: "copilot-cli-vs-claude-code"
    label: "Copilot CLI vs Other Harnesses"
  - id: "copilot-cli-harness-architecture"
    label: "Harness Mechanics & Compaction"
  - id: "copilot-cli-byok-limits"
    label: "BYOK Configuration Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/deepseek-harness-vs-pi-agent/"
    title: "DeepSeek Harness vs Pi Agent"
    description: "Architectural comparison of two other coding-agent harnesses evaluated on the same leaderboard."
  - url: "/tutorials/unhobbling-agent-harnesses/"
    title: "Unhobbling Agent Harnesses"
    description: "How harness anti-patterns inflate token cost and stall autonomous coding runs."
  - url: "/tutorials/claude-code-auto-compact-window/"
    title: "Claude Code Auto Compact Window"
    description: "Context compaction thresholds and 1M-window behavior in Claude Code versus Copilot CLI."
---
GitHub's **Copilot CLI** (v1.0.109) is the only coding-agent harness out of 20 on Hugging Face's live Harness Leaderboard v0.1.16 to finish statistically tied for first place on every single open-weight model tested—6 out of 6—while posting the highest macro-average resolve rate at **53.2%** (95% CI 50.7%–55.6%). When Microsoft CEO Satya Nadella amplified the benchmark on December 8, 2026 ("Same models, different harnesses, and the harness makes the difference"), most coverage quoted the December 4 v0.1.14 release, where Copilot CLI shared first place only with OpenCode at 52.3% versus 52.0% across five models.

Two subsequent leaderboard updates changed that picture in ways that matter for teams choosing a [coding agent harness](/tutorials/agent-framework-harness-runtime-production/). Adding `Qwen4-35B-A3B-FP8` (v0.1.15) and re-running 2,575 throttled Flint Terminal-Bench trials (v0.1.16) widened the statistical tie at the top from two harnesses to six, pulled Claude Code up by 6.7 points on Flint, and underscored a sharper reality: at the top of the leaderboard, per-trial cost varies far more reliably than single-task accuracy, and bring-your-own-key (BYOK) configuration bugs can wipe out 20 points faster than any prompt tweak.

## Copilot CLI benchmark scores on Hugging Face Harness Leaderboard {#copilot-cli-benchmark-scores}

On Hugging Face's Harness Leaderboard v0.1.16 (updated December 11, 2026), Copilot CLI v1.0.109 posts a **53.2%** macro-average resolve rate (95% CI 50.7%–55.6%) across six open-weight models—63.6% on Terminal-Bench 2.1 and 42.7% on DeepSWE v1.1—finishing statistically tied for first on all six models.

The evaluation, maintained by Hugging Face researchers Joël Niklaus and Younes Belkada, isolates the harness layer by pinning model weights, reasoning effort, task prompts, and container timeouts across 20 coding agents. Every harness runs 198 tasks (87 of 89 Terminal-Bench 2.1 tasks and 111 of 113 DeepSWE v1.1 repository tasks) three times per model and effort level, totaling 95,040 scored attempts on the live board and $37,489 in metered inference across 112,000 trials. Whereas vendor benchmarks and synthetic [harness improvement benchmarks](/tutorials/harnessdev-agent-harness-benchmark/) vary setups across labs, every run here executes inside an isolated HF Sandbox through Harbor and publishes its raw trajectories in a public bucket.

| Open-Weight Model | Context Window | Copilot CLI Score | Copilot CLI Rank | Best vs. Worst Harness Spread |
|---|---|---|---|---|
| `zai-org/GLM-5.3-Flash` | 1,048,576 | **61.2%** | `=1` | 16 points (Grok Build 63.3% vs. Codex 47.3%) |
| `deepseek-ai/DeepSeek-V4.1-Flash` | 1,048,576 | **68.5%** | `=1` | 10 points (Grok Build 71.0% vs. oh-my-pi 61.5%) |
| `RecursiveSI/flint` | 262,144 | **28.3%** | `=1` | 25 points (Copilot CLI 28.3% vs. Antigravity CLI 3.4%) |
| `ricursiveAI/Ripple-65B-Preview` | 262,144 | **55.9%** | `=1` | 21 points (Codex 56.1% vs. OpenClaw 35.3%) |
| `thinkingmachines/Inkling-2-Mini` | 1,048,576 | **47.5%** | `=1` | 36 points (OpenCode 48.5% vs. Mistral Vibe 12.6%) |
| `Qwen/Qwen4-35B-A3B-FP8` | 1,048,576 | **57.5%** | `=1` | 14 points (Claude Code 62.1% vs. Mistral Vibe 48.3%) |
| **All 6 Models (Macro Avg)** | — | **53.2%** (CI 50.7%–55.6%) | `=1` (**6 of 6**) | **12 points** (Copilot CLI 53.2% vs. Mistral Vibe 41.2%) |

*Source: Hugging Face Harness Leaderboard v0.1.16, checked December 11, 2026. Ranks reflect 95% paired bootstrap confidence intervals over tasks; harnesses whose difference interval includes zero share rank `=1`.*

<figure>
<img src="/images/copilot-cli-benchmarks/ranks-by-model.jpg" alt="Hugging Face Harness Leaderboard v0.1.16 Ranks by Model matrix showing 20 coding-agent harnesses across six open-weight models, with Copilot CLI highlighted in gold as rank =1 on all 6 of 6 models while Codex drops to rank 20 on GLM-5.3-Flash and OpenCode drops to rank =17 on Qwen4 35B-A3B" width="1277" height="953" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Ranks by model on Hugging Face Harness Leaderboard v0.1.16 (updated December 11, 2026). Gold cells denote harnesses statistically tied with the top performer on that model; Copilot CLI is the only harness tied for first on all 6 of 6 models. Source: Hugging Face Harness Leaderboard.</em></figcaption>
</figure>

Three version jumps explain why live numbers differ from the viral December 5–8 social posts:

1. **v0.1.14 (December 4):** Copilot CLI 1.0.109, Cline 3.0.74, and OpenHands SDK 1.62.0 joined across five models. Copilot CLI posted 52.3% versus OpenCode's 52.0%, creating the two-way tie cited by Niklaus and Nadella.
2. **v0.1.15 (December 5):** Hugging Face added [Qwen4-35B-A3B-FP8](/tutorials/qwen-4-35b-a3b-benchmarks/) (11,880 scored attempts). Its harness ordering barely correlated with the first five models (0.05 rank correlation versus 0.29–0.59 for the others): Claude Code jumped from 12th to 1st on Qwen4 (62.1%) and OpenHands SDK moved from 14th to 2nd (62.0%), while Copilot CLI sat 14th by raw point estimate (57.5%) yet stayed inside the 16-harness statistical tie for first.
3. **v0.1.16 (December 5–10):** Hugging Face discovered that mixing DeepSWE and Terminal-Bench on overloaded Flint servers had slowed model calls 2–3× before December 4. Re-running 2,575 Flint Terminal-Bench attempts on dedicated servers lifted 12 harnesses by up to 6.7 points (Claude Code +6.7, mini-swe-agent +6.5, Kimi Code +5.9), widening the overall first-place performance bracket from two harnesses to six.

Two methodological caveats sit directly beside these numbers. First, Hugging Face moved its [Ripple-65B-Preview](/tutorials/ripple-65b-preview/) endpoints to a strict tool-call parser partway through testing: 95% of Copilot CLI's Ripple attempts ran on the earlier streaming parser (which could salvage broken JSON), whereas OpenHands SDK, OpenClaw, Mistral Vibe, and Reasonix ran 100% on the strict parser—where 201 of OpenHands SDK's 600 Ripple attempts stopped early on plain-text tool calls. Direct Ripple comparisons between Copilot CLI and those four harnesses are therefore uneven. Second, Hugging Face's automated `atif-scan` audit counts any pass that inspected upstream fixes or published solutions as a failure; 15 Copilot CLI passes (14 on `fix-ocaml-gc` and 1 on `regex-chess`) were failed under that rule and are already baked into its 53.2% score.

## Copilot CLI vs Claude Code, OpenCode, Codex, and OpenHands SDK {#copilot-cli-vs-claude-code}

Across identical open-weight models on Harness Leaderboard v0.1.16, Copilot CLI beats Claude Code by 2.5 percentage points (53.2% vs. 50.7%) and costs less per trial ($0.40 vs. $0.44), while tying OpenCode on accuracy (53.2% vs. 52.9%) at a slightly higher cost ($0.40 vs. $0.36). OpenHands SDK delivers the lowest cost per solved task at $0.67 versus Copilot CLI's $0.82.

| Harness (Version) | Macro Avg (95% CI) | TB 2.1 | DeepSWE v1.1 | Cost / Trial | Cost / Solve | Time / Trial | Tied #1 Models |
|---|---|---|---|---|---|---|---|
| **Copilot CLI** `v1.0.109` *(Pareto)* | **53.2%** (50.7–55.6) `=1` | **63.6%** | 42.7% | $0.40 | $0.82 | 30.1 min | **6 of 6** |
| **OpenCode** `v2.2.6` *(Pareto)* | **52.9%** (50.4–55.3) `=1` | 60.3% | 45.5% | $0.36 | $0.76 | 31.1 min | 4 of 6 |
| **Kimi Code** `v2.2.0` | **52.3%** (49.9–54.7) `=1` | 60.5% | 44.1% | $0.43 | $0.91 | 36.2 min | 5 of 6 |
| **mini-swe-agent** `v2.4.6` | **51.9%** (49.5–54.4) `=1` | 61.2% | 42.6% | $0.41 | $0.92 | 32.9 min | 5 of 6 |
| **Grok Build** `v1.0.77` | **51.7%** (49.3–54.1) `=1` | 58.0% | 45.4% | $0.46 | $1.07 | 36.7 min | 5 of 6 |
| **DeepSeek Harness** `v0.2.2-rc.1` | **51.3%** (48.9–53.8) `=1` | 56.2% | **46.4%** | $0.39 | $0.89 | 32.6 min | 4 of 6 |
| **Pi** `v1.2.0` | 51.1% (48.7–53.6) `=7` | 59.5% | 42.8% | $0.37 | $0.79 | 36.7 min | 4 of 6 |
| **Claude Code** `v2.1.300` | 50.7% (48.3–53.1) `=7` | 58.1% | 43.3% | $0.44 | $1.04 | 38.3 min | 3 of 6 |
| **Cline** `v3.0.74` *(Pareto)* | 50.4% (48.0–52.8) `=7` | 61.0% | 39.9% | $0.33 | $0.76 | 28.3 min | 2 of 6 |
| **Codex** `v0.162.1` | 49.9% (47.5–52.2) `=7` | 61.9% | 37.8% | $0.36 | $0.77 | 28.7 min | 5 of 6 |
| **OpenHands SDK** `v1.62.0` *(Pareto)* | 48.0% (45.7–50.4) `=13` | 58.4% | 37.7% | $0.26 | **$0.67** | 24.7 min | 3 of 6 |
| **OpenClaw** `v2026.11.1` *(Pareto)* | 46.4% (44.0–48.8) `=13` | 52.4% | 40.4% | $0.26 | $0.78 | 25.9 min | 2 of 6 |
| **Antigravity CLI** `v1.5.6` | 46.8% (44.5–49.1) `=13` | 51.9% | 41.8% | $0.61 | $3.75 | 38.0 min | 3 of 6 |
| **Mistral Vibe** `v3.1.2` *(Pareto)* | 41.2% (38.9–43.5) `20` | 48.9% | 33.5% | **$0.24** | $0.69 | 36.4 min | 1 of 6 |

*Source: Hugging Face Harness Leaderboard v0.1.16, all 6 open-weight models, updated December 11, 2026. All 20 harnesses were scored; 14 key contenders are shown (ZCode 51.0%, Hermes Agent 49.9%, oh-my-pi 47.7%, Reasonix 46.0%, Qwen Code 44.6%, and fx 43.4% complete the table).*

Splitting the macro average by benchmark, cost, and model highlights four trade-offs:

- **Terminal tasks vs. long-horizon repo edits:** Copilot CLI posts the highest Terminal-Bench 2.1 score in the field at **63.6%**, beating OpenCode by 3.3 points (60.3%) and Claude Code by 5.5 points (58.1%). On DeepSWE v1.1 multi-file repository fixes, DeepSeek Harness leads at **46.4%**, followed by OpenCode (45.5%) and Grok Build (45.4%), while Copilot CLI drops to **42.7%**—right next to [Pi Agent](/tutorials/deepseek-harness-vs-pi-agent/) (42.8%) and Claude Code (43.3%).
- **Cost-weighted Overall ranking (70% accuracy / 30% cost):** Only six harnesses sit on the accuracy-versus-cost Pareto frontier shown in the cover chart: Mistral Vibe ($0.24), OpenClaw ($0.26), OpenHands SDK ($0.26), Cline ($0.33), OpenCode ($0.36), and Copilot CLI ($0.40). Under the board's default 70/30 Overall score, five harnesses tie for first: **OpenHands SDK (90.7)**, **OpenCode (89.4)**, **OpenClaw (88.6)**, **Cline (88.2)**, and **Copilot CLI (88.0)**. Claude Code ($0.44/trial, $1.04/solve) and Antigravity CLI ($0.61/trial, $3.75/solve) fall inside the dominated region.
- **Model fragility exposes brittle defaults:** Codex ties for first on five models yet finishes dead last (20th, 47.3%) on GLM-5.3-Flash. Antigravity CLI collapses to 3.4% on Flint because Flint repeatedly sends shell argument names outside Antigravity's Gemini schema, triggering a 95% tool-call refusal rate. Mistral Vibe drops to 12.6% on [Inkling 2 Mini](/tutorials/inkling-2-mini-ollama/) (passing 0 of 333 DeepSWE attempts) because it hard-codes `temperature: 0.2`, trapping Inkling in single-call reasoning loops until timeout—creating a 36-point gap against OpenCode's 48.5% on the exact same weights.
- **How big is the harness effect relative to noise?** Hugging Face's noise analysis measures how often two attempts disagree on the same task. Re-running the exact same harness flips **24.4%** of tasks (20.0% on TB 2.1, 28.9% on DeepSWE v1.1). Swapping to a different harness flips **27.6%** (+3.2 points above rerun noise), compared with **32.6%** when swapping the underlying model and **27.1%** when changing reasoning effort. Between the best and worst harness on the board sits a real 12-point accuracy gap, yet among the top six harnesses the gap is within statistical noise while token cost across all 20 spans **2.5×**—echoing earlier findings on [unhobbling agent harnesses](/tutorials/unhobbling-agent-harnesses/) where scaffolding drives billable cost even more reliably than peak accuracy.

These results measure six open-weight models routed through Chat Completions proxies; they do not directly rank Claude Code on Anthropic's native Messages API or Codex on OpenAI's proprietary models. In GitHub's own June 25, 2026 engineering post—a vendor-run evaluation on closed frontier models (Claude Sonnet 4.6, Claude Opus 4.7, GPT-5.4, and GPT-5.5 across SWE-bench Verified, SWE-bench Pro, SkillsBench, TerminalBench 2.0, and internal Win-Hill)—GitHub reported that Copilot CLI matched Claude Code and Codex CLI within ±1σ run-to-run variance while consuming fewer tokens across most configurations. Hugging Face's December 2026 independent run confirms that the efficiency carries over to open weights, though OpenCode ($0.36) and Cline ($0.33) still undercut Copilot CLI's $0.40 per trial.

## Copilot CLI harness architecture: prompt rules, compaction, and tools {#copilot-cli-harness-architecture}

Copilot CLI runs on the shared GitHub Copilot SDK agentic harness, pairing a 100-word reply cap and persistent no-user looping with 19 offline tools and background context compaction that fires at 80% of the prompt budget (blocking at 95%).

Because the binary itself is closed source, Hugging Face mapped Copilot CLI v1.0.109's exact runtime behavior through offline probes against fake endpoints (`docs/harness-settings.md`) and trajectory audits across the board's public results bucket. Combined with GitHub's June 2026 architecture disclosure—which confirmed that one shared Copilot SDK harness drives Copilot CLI, the GitHub Copilot app, VS Code, Xcode, and Copilot code review across 20+ frontier models plus BYOK—four design choices explain why it stayed tied for first on every open model:

<figure>
<img src="/images/copilot-cli-benchmarks/copilot-harness-architecture.png" alt="GitHub architecture diagram titled One harness powers every GitHub Copilot experience showing GitHub Copilot CLI, Copilot App, VS Code and Xcode IDEs, and custom SDK apps connected to the GitHub Copilot SDK Agentic Harness with model routing, tool routing, context and memory, limits and recovery, and telemetry and evals over 20 plus frontier models and bring your own key" width="1600" height="924" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>GitHub Copilot's shared SDK agentic harness architecture spanning Copilot CLI, the Copilot app, IDE surfaces, and BYOK model endpoints. Source: GitHub Blog (June 25, 2026).</em></figcaption>
</figure>

- **Short replies reduce token bloat per turn:** Joël Niklaus highlighted a direct instruction in Copilot CLI's system prompt: `"Limit your response to 100 words or less."` On Flint, Copilot CLI emitted roughly a third fewer tokens per call than the field median (**579 vs. 887 tokens**), leaving more context room for shell outputs and file diffs over long debugging sessions.
- **Persistent headless execution with no user-question bailout:** In non-interactive mode (`copilot --prompt=<task> --yolo --output-format=json`), Copilot CLI's prompt tells the model there is no user present and instructs it to try alternate approaches until the task succeeds, while removing any `ask_user` tool. On Flint Terminal-Bench failures that the harness ended itself, Copilot CLI ran a median of **81 model calls** without stopping to ask a question. Niklaus's December 5 post initially contrasted that with 20 to 33 calls for Claude Code, OpenHands SDK, Codex, and OpenCode; after v0.1.16 re-ran those rivals on dedicated fast servers, their medians widened to **7 to 59 calls**—narrower than first reported, yet Copilot CLI still persisted longer at equal server speed.
- **Background compaction ahead of hard overflow:** Copilot CLI reserves output space inside its prompt budget (`min(maxPromptTokens, window - maxOutputTokens)`), starts an asynchronous tool-less LLM summary when the last reported prompt reaches **80%** of that budget, replaces older history roughly three calls later, and blocks only at **95%**. On `GLM-5.3-Flash` (1M window, 131K max output), background compaction starts at 734,003 tokens and blocks at 871,628; on `DeepSeek-V4.1-Flash` (393K max output), it triggers at 524,288 and blocks at 622,592; on 262K models (`Flint`, `Ripple-65B-Preview`), it fires at 209,715 and blocks at 249,036. That proactive margin contrasts with blocking-only thresholds examined in our [Claude Code auto-compact window](/tutorials/claude-code-auto-compact-window/) breakdown and fixed 240-event condensers like OpenHands SDK.
- **19 offline tools and fixed sampling:** With `COPILOT_OFFLINE` enabled, Copilot CLI exposes 19 built-in tools—`bash`, `read_bash`, `stop_bash`, `list_bash`, `view`, `create`, `edit`, `grep`, `glob`, `task` (subagents at the same model and effort), `read_agent`, `list_agents`, `write_agent`, `skill`, `sql`, `session_store_sql`, `run_dynamic_workflow`, `dynamic_workflows_manage`, and `fetch_copilot_cli_documentation`—with `web_fetch`, `semantic_code_search`, and GitHub MCP disabled. It fixes `temperature: 1` with no `top_p` on every call, avoiding the deterministic-loop failure mode that crippled Mistral Vibe (`temperature: 0.2`) on Inkling 2 Mini and Qwen4, and Hugging Face's probes hit no hard turn cap inside the harness.

## Copilot CLI BYOK limits: maxPromptTokens, vision, and reasoning fields {#copilot-cli-byok-limits}

Running Copilot CLI offline against custom OpenAI-compatible endpoints via `providers.json` and `COPILOT_OFFLINE` requires explicit context, output, vision, and reasoning-field configuration; omitting those fields causes silent 128K compaction caps, disabled image inputs, startup rejections, or 6-to-23-point accuracy drops.

Hugging Face's integration log (`CHANGELOG.md` and `harness-settings.md`) documents five concrete failure modes that affect any team wiring Copilot CLI to self-hosted SGLang/vLLM servers or third-party OpenAI-compatible routers:

1. **Missing `maxPromptTokens` forces 128K compaction on 1M models:** If a `providers.json` entry sets `maxContextWindowTokens` without `maxPromptTokens`, Copilot CLI falls back to a 128,000-token input budget regardless of the model's real window. On a 1,048,576-token model, Hugging Face observed it triggering background compaction at roughly 102,000 reported tokens—discarding 90% of the available context.
2. **Equal `maxOutputTokens` and context window aborts the model entry:** Because Copilot CLI subtracts `maxOutputTokens` from `window` to compute prompt headroom, models whose maximum reply equals their full context window (such as Flint and Ripple-65B-Preview at 262,144 tokens) fail with `"Output token reservation 262144 leaves no room in the 262144-token context window."` The working pattern is to omit `maxOutputTokens` on shared-budget endpoints so the server allocates remaining window room dynamically.
3. **Vision is off by default for BYOK entries:** Unless `capabilities.supports.vision` is explicitly set to `true` in `providers.json`, calling `view` on an image returns a text notice stating the image attachment was omitted rather than sending an `image_url` payload.
4. **Reasoning-field mismatch silently strips multi-turn thinking:** Copilot CLI echoes a model's prior reasoning back in whichever JSON field name it originally read. Before Hugging Face updated its proxy on December 1 to match the field name expected by upstream inference providers, `GLM-5.3-Flash` reasoned on roughly 1 reply in 10 instead of half or more, dragging Copilot CLI to **40.5%** (low effort, 18th) and **41.9%** (high effort, 19th), and cutting `DeepSeek-V4.1-Flash` to **61.1%** (low, 17th) and **56.3%** (high, last). Mapping the exact reasoning field immediately restored those cells to **57.8% / 64.6%** and **66.8% / 70.3%**, moving both models to tied first place.
5. **Headless JSON stdout streams can exceed 64 MiB:** In automated pipelines capturing stdout (`--output-format=json`), verbose ephemeral shell and token-delta events pushed long runs to 70–110 MiB and broke 31 early trials on a 64 MiB command-output cap. Redirecting logs to disk and stripping redundant partial-delta events avoids transport crashes without altering agent behavior.

For teams selecting a terminal harness to pair with open-weight coding models today, the live v0.1.16 Pareto frontier draws a clear split. Pick **Copilot CLI** when you run multiple open models behind a verified `providers.json` setup and want the lowest risk of a model-specific collapse—especially on terminal-heavy workflows (63.6% on TB 2.1, tied `#1` on all 6 of 6 models)—and can tolerate a closed-source binary at $0.40 per trial. Pick **OpenCode** if you want an open-source harness with statistically identical macro accuracy (52.9%), stronger DeepSWE repo editing (45.5%), and 10% lower trial cost ($0.36). Pick **OpenHands SDK** ($0.26/trial, $0.67/solve) or **Cline** ($0.33/trial, $0.76/solve) when inference spend per resolved task outweighs peak single-model consistency, and always check your custom endpoint's reasoning-field mapping and `maxPromptTokens` before trusting any BYOK evaluation.

## References {#references}

1. Joël Niklaus and Younes Belkada, Hugging Face. *Harness Leaderboard v0.1.16 (Live Space & Public Results Bucket)*, updated December 11, 2026. [https://huggingface.co/spaces/harness-hub/harness-leaderboard](https://huggingface.co/spaces/harness-hub/harness-leaderboard)
2. Hugging Face `harness-hub`. *Harness Leaderboard Settings Audit (`docs/harness-settings.md`) and Release Changelog (`CHANGELOG.md`)*, v0.1.14–v0.1.16, December 2026. [https://huggingface.co/spaces/harness-hub/harness-leaderboard/blob/main/CHANGELOG.md](https://huggingface.co/spaces/harness-hub/harness-leaderboard/blob/main/CHANGELOG.md)
3. Joël Niklaus (`@joelniklaus`). *Release announcement for Copilot CLI, Cline, and OpenHands SDK on the Hugging Face Harness Leaderboard*, X, December 5, 2026. [https://x.com/joelniklaus/status/2128885485246521438](https://x.com/joelniklaus/status/2128885485246521438)
4. Satya Nadella (`@satyanadella`). *Comment on Copilot CLI tying for first on the Hugging Face Harness Leaderboard*, X, December 8, 2026. [https://x.com/satyanadella/status/2130105136706167114](https://x.com/satyanadella/status/2130105136706167114)
5. Shibani Basava and Carlos Castro, GitHub. *Evaluating performance and efficiency of the GitHub Copilot agentic harness across models and tasks*, The GitHub Blog, June 25, 2026. [https://github.blog/ai-and-ml/github-copilot/evaluating-performance-and-efficiency-of-the-github-copilot-agentic-harness-across-models-and-tasks/](https://github.blog/ai-and-ml/github-copilot/evaluating-performance-and-efficiency-of-the-github-copilot-agentic-harness-across-models-and-tasks/)


