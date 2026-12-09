---
layout: article-sky
article_variant: research-review
lang: en
title: "Unhobbling Agent Harnesses: Anti-Patterns, Cost Benchmarks, and Static Audit Architecture"
seo_title: "Unhobbling Agent Harnesses: Anti-Patterns & Audit Guide"
description: "Anthropic's unhobbling agent harnesses playbook and harness-audit skill: 9 anti-patterns, +11% to +89% cost benchmarks, API 400 traps, and keep lists."
keywords: "unhobbling agent harnesses, agent harness engineering, unhobbling agent harnesses claude, agent harnesses, ai agent harness"
tags: [agent-harness, claude-code, claude-api, context-engineering, llm-evals]
categories: [frontier-research]
permalink: /tutorials/unhobbling-agent-harnesses/
thumbnail: "/images/unhobbling-agent-harnesses/cover.jpg"
og_image: "/images/unhobbling-agent-harnesses/cover.jpg"
date: 2026-12-09
last_modified_at: 2026-12-09
author_name: "AgentsPulse Editorial Team"
cover_alt: "Conceptual curve from Anthropic showing performance versus harness structure shifting left for newer models, leaving an older model's optimal harness over-constraining"
cover_width: 1200
cover_height: 675
zoomable_images: true
review_eyebrow: "Architecture & source audit"
research_scope: "Anthropic claude.dev playbook 'Unhobbling agent harnesses' (Lance Martin, Dec 8, 2026) · anthropics/skills claude-api shared/harness-audit.md (205 lines) & shared/prompt-audit.md (294 lines, commit c82f95b) · Anthropic FLT multi-agent report (Nov 9, 2026) · Bl0ck154/unhobbling-agent-harnesses"
scope_note: "Verified December 9, 2026 directly against Anthropic's published blog post, all ten original figures, and the Apache-2.0 audit rulebooks in anthropics/skills. Benchmark percentages are Anthropic's own self-reported measurements on a 44-ticket toy support-desk suite (no independent reproduction published yet)."
dek: "Adding guardrails around older models made agents reliable; keeping those same rules on frontier models raises cost per task by 11% to 89% or breaks requests outright. A close read of Anthropic's new playbook and the open-source harness-audit and prompt-audit rulebooks shows what to strip, what breaks with HTTP 400 on Claude 5-series models, and which boundaries stay."
key_takeaways:
  - "On Anthropic's self-reported 44-ticket support-desk benchmark with Claude Opus 5.5, a per-tool-call reviewer raised cost 89% (1.81¢ to 3.42¢), mandatory sub-agent delegation added 55% (1.63¢ to 2.52¢), verification rituals added 23% (1.59¢ to 1.95¢), and 'be extra careful' boosters added 11% (1.59¢ to 1.77¢)—all with no accuracy gain."
  - "An unenforced 6,000-token countdown across 12-ticket shifts cut late-shift resolution from 100% (90/90) to 41% (37/90) because Claude stopped early to write hand-off notes that nothing consumed."
  - "Inside anthropics/skills (commit c82f95b), harness-audit.md and prompt-audit.md go well beyond prompt trimming: they run a 7-step static audit using git blame provenance, classify harness components into four buckets, and flag hard HTTP 400 API fossils such as thinking: disabled, budget_tokens, trailing assistant prefills, and forced tool_choice."
  - "Both audit guides ship explicit keep lists—7 rules for harness code and 12 for prompts—protecting file-staleness checks, deterministic tests, policy-backed safety reviewers, 3-to-4-sentence tool contracts, and fragile command scripts."
  - "Every diff is a hypothesis: Anthropic's verification protocol tests one change at a time across 20–30 real full-length tasks, injects the original failure back into the eval before deleting a guard, and scores cost per completed task."
article_toc:
  - id: "unhobbling-agent-harnesses-anti-patterns"
    label: "Nine Anti-Patterns & Cost Benchmarks"
  - id: "how-claude-harness-audit-works"
    label: "Static Audit Architecture (H1–H4)"
  - id: "claude-5-api-breaking-changes"
    label: "Claude 5 API 400 Breaking Changes"
  - id: "agent-harness-keep-list"
    label: "Keep List: What Not to Remove"
  - id: "how-to-run-harness-audit"
    label: "CLI Commands & Verification Protocol"
  - id: "unhobbling-non-claude-harnesses"
    label: "Non-Claude & Small-Model Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/agent-framework-harness-runtime-production/"
    title: "The Agent Framework Is Not the Runtime"
    description: "Why production agent reliability lives in the runtime harness rather than thin wrapper frameworks."
  - url: "/tutorials/harnessdev-agent-harness-benchmark/"
    title: "HarnessDev Benchmark: Can LLMs Improve Their Harnesses?"
    description: "How autonomous harness-editing benchmarks measure whether models can optimize their own scaffolding."
  - url: "/tutorials/claude-code-verification/"
    title: "Claude Code Verification: Checks Agents Can't Game"
    description: "Designing end-of-task verification checks that replace redundant intermediate review loops."
---

**Unhobbling agent harnesses** means stripping out outdated prompts, review loops, and rigid scaffolding written for weaker models once a stronger model handles those jobs on its own. Anthropic engineer Lance Martin formalized this shift on December 8, 2026 in *Unhobbling agent harnesses*, pairing nine named anti-patterns with two open-source static audit guides (`harness-audit` and `prompt-audit`) inside the `anthropics/skills` repository. On Anthropic's own 44-ticket support-desk test with Claude Opus 5.5, leaving yesterday's safeguards in place inflated cost per ticket by **11% to 89%** without improving accuracy—and an undersized 6,000-token countdown dropped late-shift ticket resolution from **100% to 41%**.

In [production agent architectures](/tutorials/agent-framework-harness-runtime-production/), the harness—the loop, tool layer, context policy, sub-agent routing, and request config around an LLM—accumulates patches after every incident. Teams rarely delete a rule once a model generation improves. Reading Anthropic's playbook alongside the actual 499 lines of Apache-2.0 audit specifications in `skills/claude-api/shared/` (`harness-audit.md` and `prompt-audit.md`, commit `c82f95b`) reveals a stricter engineering rulebook than "delete your prompt": legacy scaffolding can now trigger hard HTTP 400 errors or silent refusals on Claude 5-series models, while deleting the wrong guardrails (staleness checks, safety boundaries, detailed tool contracts) breaks production systems.

<img src="/images/unhobbling-agent-harnesses/goldilocks-harness-structure.png" alt="Anthropic conceptual chart plotting performance against harness structure, showing the optimal structure band shifting left for newer models so a previous model's optimal harness becomes over-constraining" width="1600" height="642" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*As models improve, the performance peak shifts toward less harness structure; keeping an earlier model's scaffolding pushes a newer model down the over-constrained right slope. Source: Lance Martin, Anthropic (`claude.dev/blog/unhobbling-agent-harnesses/`, Figure 1).*

## Unhobbling agent harnesses: nine anti-patterns and cost benchmarks {#unhobbling-agent-harnesses-anti-patterns}

Anthropic's playbook groups nine common **agent harness engineering** anti-patterns into three failure families: patching capability gaps the model no longer has, dictating how the model must solve a problem, and hiding or distorting time, token, and effort signals. Across Anthropic's self-reported toy support-desk benchmark on Claude Opus 5.5, every single injected anti-pattern increased cost or damaged task completion with zero accuracy upside.

Each benchmark row below comes from Anthropic's own controlled runs (44 tickets per cost test; 18 shifts of 12 tickets for the budget test) measured independently against its own baseline, so percentages are directional rather than additive and have no independent third-party reproduction yet:

| Family | Anti-pattern | Mechanism / legacy assumption | Anthropic self-reported measurement | Recommended replacement |
|---|---|---|---|---|
| **Patching resolved gaps** | Verification rituals | Prompting Opus 5.5 to re-lookup an order after every refund or escalation | **+23% cost** (`1.59¢ → 1.95¢` / ticket, 44 tickets); no accuracy gain | Delete generic double-check rituals; keep explicit completion criteria |
| **Patching resolved gaps** | Redundant review steps | Separate reviewer model checking every tool call before execution | **+89% cost** (`1.81¢ → 3.42¢` / ticket); no accuracy gain | Move from per-step review to one final check (`/goal` or dynamic workflow) |
| **Patching resolved gaps** | Reasoning scaffolds | `<brainstorm>` tags, dedicated `think` tools, or "write out your reasoning" | Redundant since Claude 4 interleaved thinking; can trigger refusal on Opus 5.5 | Native adaptive thinking (`thinking: {type: "adaptive"}`) + `effort` |
| **Dictating the solution** | Fixed process guidance | Hardcoded step sequences and blanket style bans (e.g., "no comments") | Claude Code deleted **>80%** of its system prompt for Opus 5 / Fable 5 with no measurable coding-eval loss | State goals, context, and idioms ("match surrounding comment density") |
| **Dictating the solution** | Narrow tools | Single-purpose tools (custom messaging APIs) capping model actions | 1,000 early Fable 5.2 agents on git + shared SQL beat Prove2Me: **28.7h**, **1/3** output tokens, **1/7** proof length | General simple-interface tools (shell, SQL); keep narrow tools only for boundaries |
| **Dictating the solution** | Mis-calibrated sub-agents | Mandatory fact-finding delegation to a specialist agent | **+55% cost** (`1.63¢ → 2.52¢` / ticket); both specialist and lead ran duplicate lookups | Offer specialists optionally; fold domain procedures into skills in one loop |
| **Distorting resource signals** | Undersized token budgets | 6,000-token unenforced countdown across 12-ticket shifts (thinking always on in Opus 5.5) | Late-shift resolution fell **−59 points**: **41% (37/90)** vs **100% (90/90)** at 40,000 tokens | Size budgets from unbudgeted p99 usage; provide a resume path |
| **Distorting resource signals** | No sense of time | Enforcing a wall-clock timeout without showing elapsed time | Model starts work it cannot finish or stops with time left to verify | Pass elapsed time against the real limit so the agent paces parallel work |
| **Distorting resource signals** | Effort boosters | Adding "be extra careful on every ticket" or `IMPORTANT`/`MUST`/`CRITICAL` | **+11% cost** (`1.59¢ → 1.77¢` / ticket) from unnecessary refund-history lookups | Control depth with the API `effort` parameter, not shouting in prose |

<p><strong>Testing harness changes across models.</strong> Running single-variable ablations across Claude Opus 5.5, Claude Sonnet 5.5, and Claude Fable 5.2 means swapping model IDs against the same evaluation suite without rewriting billing or routing wrappers, and a shared API gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=unhobbling-agent-harnesses" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> provides one option for routing those models under one account.</p>

Three visual results from Anthropic's benchmark explain why these costs compound faster than prompt token counts alone suggest.

First, **per-step review multiplies full-context turns**. Earlier in 2026, Anthropic's own game-maker harness paired Claude Opus 4.5 with an evaluator agent after every build stage; by Opus 4.6, they moved that check to a single completion pass at the end (the same end-of-task pattern covered in our breakdown of [Claude Code verification checks](/tutorials/claude-code-verification/)). Keeping a per-tool-call reviewer on Opus 5.5 nearly doubled ticket spend (`1.81¢ → 3.42¢`) because every tool invocation paid for an extra full-context pass without catching errors Opus 5.5 missed.

<img src="/images/unhobbling-agent-harnesses/redundant-reviewer-cost.png" alt="Diagram of a reviewer model checking every tool call in an agent loop alongside a bar chart showing cost per ticket rising 89% from 1.81 cents to 3.42 cents" width="1600" height="583" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Per-tool-call review raised support-desk cost by 89% (1.81¢ to 3.42¢ per ticket) with no accuracy gain. Source: Anthropic (`claude.dev/blog/unhobbling-agent-harnesses/`, Figure 3).*

Second, **mandatory sub-agent delegation causes duplicate work instead of cleaner separation**. When the harness forced Claude to delegate fact-finding to a specialist rather than letting the lead choose, the specialist started cold, ran its own lookups, and returned a lossy summary—and Claude frequently looked up the exact same order again afterward, pushing cost up 55% (`1.63¢ → 2.52¢`).

<img src="/images/unhobbling-agent-harnesses/subagent-mandate-cost.png" alt="Diagram showing a must-delegate prompt instruction spawning a specialist agent while Claude still runs its own lookups, with cost per ticket rising 55% from 1.63 cents to 2.52 cents" width="1600" height="583" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Mandatory delegation to a specialist agent added 55% cost per ticket (1.63¢ to 2.52¢) over making the specialist optional. Source: Anthropic (`claude.dev/blog/unhobbling-agent-harnesses/`, Figure 6).*

Third, **general tools and visible budgets reshape long-horizon execution**. In Anthropic's November 2026 Fermat's Last Theorem (FLT) follow-up experiment, replacing the specialized Prove2Me graph platform with plain `git` and an empty shared SQL database let 1,000 early [Claude Fable 5.2](/tutorials/claude-fable-5-2/) agents invent their own coordination schema (`announce`, `assign`, `notes`, `subtasks`, `landed`, and `other`), logging **36,612 writes and 311,734 reads** by hour 30 (`notes` alone handled 20,625 writes and 177,177 reads). Reusing 47 proved lemmas from their earlier 11-day, ~6B-token formalization inside no-internet sandboxes with pre-action safety classifiers, the team finished in 28.7 hours using one-third the output tokens and one-seventh the proof length.

<img src="/images/unhobbling-agent-harnesses/flt-shared-database.png" alt="Data-flow chart at hour 30 of Anthropic's 1,000-agent Fermat's Last Theorem run showing 36,612 writes and 311,734 reads across self-created SQL tables announce, assign, notes, subtasks, landed, and other" width="1600" height="775" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Given an empty SQL database with no schema instructions, a 1,000-agent Fable 5.2 team created six coordination tables and ran 36,612 writes and 311,734 reads across 30 hours. Source: Anthropic (`claude.dev/blog/unhobbling-agent-harnesses/`, Figure 5).*

By contrast, showing an unrealistically tight token budget actively induces premature surrender—especially on [Claude Opus 5.5](/tutorials/claude-opus-5-5-pricing/), where extended thinking is always on (unlike Opus 4.8 and earlier models where thinking defaulted off). Even with zero hard enforcement, appending a 6,000-token countdown across 12-ticket shifts caused Claude to abandon tickets early and draft hand-off notes for a next shift that did not exist, slashing late-shift completion from 90/90 to 37/90.

<img src="/images/unhobbling-agent-harnesses/token-budget-cutoff.png" alt="Diagram showing a 6,000-token countdown attached to tool results causing Claude to write an uncollected hand-off note, dropping late-shift ticket resolution 59 percentage points from 100% to 41%" width="1600" height="583" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*An unenforced 6,000-token countdown cut late-shift resolution (last 5 tickets across 18 shifts) from 100% at 40,000 tokens to 41%. Source: Anthropic (`claude.dev/blog/unhobbling-agent-harnesses/`, Figure 8).*

## How Claude harness-audit and prompt-audit architecture works {#how-claude-harness-audit-works}

Anthropic's `harness-audit` and `prompt-audit` tools operate as a 7-step static codebase audit—reading source files, prompt assemblies, git history, and saved run logs without executing project code or calling the target model—to produce a confidence-ranked report plus a one-finding-per-hunk proposed diff.

Inside `anthropics/skills` (`skills/claude-api/shared/harness-audit.md` and `prompt-audit.md`, merged December 4, 2026 in PR #2335 / commit `c82f95b`), both rulebooks treat every **ai agent harness** configuration as a per-model artifact rather than a permanent best practice. Before touching any file, the auditor runs strict read-isolation checks: it refuses to open `.env` files, credentials, `.claude/settings*.json`, or MCP server configs (running only `jq '.mcpServers | keys' .mcp.json` to list server names), blocks symlink escapes, and isolates `git blame`/`git log` with `core.hooksPath=/dev/null` and `core.fsmonitor=` (requiring git 2.45+) so an untrusted repository cannot execute hooks during an audit.

The architectural core of `harness-audit.md` is its **4-class component taxonomy** (Step 3). Rather than blindly trimming lines, the auditor classifies every discovered loop limit, tool guard, context manager, sub-agent spawner, and injected reminder into one of four buckets:

| Component class | Examples in harness code | Audit action |
|---|---|---|
| **1. Guards the model now supplies itself** | Read-before-edit gates on file tools, mandatory `todo`/`plan`/`think` tools, fixed multi-step code chains, per-step reviewers | Propose removal one at a time; test on evals |
| **2. Per-model settings** | Delegation nudges, verification lines, progress-update cadences, autonomy rules, tool-batching triggers | `re-set` from target model's migration doc; never delete wholesale |
| **3. Measured values** | `effort`, `max_tokens`, turn/step caps, timeouts, token budgets, compaction thresholds, concurrency caps | Emit `measure` only—never guess new numbers (3 narrow exceptions below) |
| **4. Facts & capabilities the model cannot supply** | UI visibility, compaction state, date/elapsed time, permission boundaries, file-staleness checks (file modified since read) | Keep permanently |

That third class enforces unusual restraint: `harness-audit` refuses to invent replacement numbers for `effort`, `max_tokens`, caps, or compaction triggers except in three explicit cases—when the target model rejects the configuration outright (HTTP 400), when a token-based compaction trigger sits below the API's default with no recorded target measurement, or when an unenforced shown token budget sits below the API's minimum with no recorded measurement.

To catch concrete defects across **agent harnesses**, `harness-audit.md` organizes its scan into four groups (H1–H4), while `prompt-audit.md` scans Groups 1–4 across system prompts, `CLAUDE.md`/`AGENTS.md`, skills, and tool definitions:

- **Group H1 (Obsolete model guards):** Read-before-edit preconditions (explicitly distinguished from file-staleness checks, which stay), forced `todo`/`think` tools, full context resets instead of server-side compaction (compare our analysis of [Claude Code's 400K auto-compact window](/tutorials/claude-code-auto-compact-window/)), fixed code chains for open-ended work, per-step lead-tier reviewers, org-chart specialist routers, and always-loading >10K tokens of tool schemas instead of deferring rarely used tools via tool search.
- **Group H2 (Per-model behavioral tuning):** Delegation, verification, progress narration, autonomy/stop conditions, and tool-batching reminders—all cross-referenced against `shared/model-migration.md` using `git blame` to ask *which failure, on which retired model, motivated this line?*
- **Group H3 (Mechanics that break on newer models):** Stale caps/timeouts, mid-conversation top-level `effort` changes (which invalidate prompt caches), `max_tokens` sized for thinking-off routes, history-editing compaction, remaining-context countdowns shown alongside active compaction, harness reminders concatenated into `tool_result` blocks (mixing trusted system text into untrusted tool output), fire-then-poll long-running tools, overly broad denial messages, and prompt-only security guardrails that lack structural enforcement.
- **Group H4 (Model-independent harness bugs):** Cache-breaking dynamic timestamps or unordered tool lists, silent tool-output truncation without markers, per-line formatting overhead (repeated absolute paths or ANSI color codes), XML/JSON tool calls parsed from prose instead of native `tools`, silent acceptance of empty `end_turn` replies, and non-idempotent `SessionStart` hooks that append duplicate entries or overwrite agent edits when firing on resume or after compaction.

## Claude 5 API breaking changes in legacy agent harnesses {#claude-5-api-breaking-changes}

Migrating a legacy harness to Claude 5-series models triggers hard runtime failures alongside token overhead: seven parameters and message patterns from earlier Claude generations now return HTTP 400 errors, `reasoning_extraction` refusals, or broken preserved-thinking blocks.

According to the API Drift table in `skills/claude-api/SKILL.md` and the Group 1b / Group H3 / Group 4 rules in `prompt-audit.md` and `harness-audit.md`, engineering teams upgrading **unhobbling agent harnesses claude** stacks must clear seven concrete breaking points:

| Legacy pattern in harness or prompt | What happens on current Claude models | Required migration |
|---|---|---|
| `thinking: {type: "enabled", budget_tokens: N}` | Deprecated on Opus/Sonnet 4.6; **HTTP 400** on Opus 5.5 / 5 / 4.8 / 4.7, Sonnet 5.5 / 5, and Fable 5 / 5.1 / 5.2 | Switch to `thinking: {type: "adaptive"}` and tune `effort` |
| `thinking: {type: "disabled"}` | **HTTP 400** on Opus 5.5 and Sonnet 5.5 (thinking is always on in Opus 5.5) | Remove the field; on Sonnet 5.5 use adaptive thinking at `low` effort or `{type: "between_tools"}` |
| Trailing assistant-turn prefill (`{"role": "assistant", "content": "{"}`) | **HTTP 400** on 4.6+ Opus/Sonnet, Haiku 5.5, Fable 5–5.2, and Mythos 5–5.2 | Replace with `output_config.format` structured outputs and delete JSON regex/retry shims |
| Forced `tool_choice` (`{type: "any"}` or `{type: "tool", name: ...}`) | **HTTP 400** on Opus 5.5, Sonnet 5.5, Fable 5.1–5.2, and Mythos 5.1–5.2 | Use `tool_choice: auto` with `strict: true` schemas or structured outputs |
| "Show your thinking" / JSON `reasoning` fields | May trigger a **`reasoning_extraction` refusal** (not retried on fallback) on Opus 5/5.5, Fable 5–5.2, and Sonnet 5.5 | Read API thinking blocks (`display: "summarized"`) or ask for a brief answer explanation |
| Editing `system`, `tools`, or earlier turns mid-session | Invalidates preserved-thinking blocks (causing 400s on resume) and busts the prompt cache on Fable 5.1–5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5 | Keep conversation history append-only; use turn-scoped mid-conversation system messages (`clear_at`) or server-side compaction |
| User mid-task text inside `tool_result` or post-tool countdowns | On Sonnet 5.5 and Haiku 5.5, the model can misread user input as prompt injection | Deliver user input as a text block after the last `tool_result`; separate harness notices into system messages |

Another quiet migration trap lives in `max_tokens`. Because extended thinking tokens count toward `max_tokens` even when hidden from rendered output, a cap sized for a thinking-off model silently truncates replies on Opus 5.5. `prompt-audit.md` flags low `max_tokens` caps—pointing to 64K as a reasonable starting backstop for long agentic coding turns—and recommends tracking `max_tokens` cutoffs as their own failure class rather than lumping them into task failures.

## Agent harness engineering keep list: what not to remove {#agent-harness-keep-list}

Both `harness-audit.md` (7 keep-list rules) and `prompt-audit.md` (12 keep-list rules) protect five categories of structure during cleanup: domain context, structural security boundaries, deterministic checks, detailed tool contracts, and fragile operational scripts.

Because "Claude Code cut 80% of its system prompt" is easy to misread as a license for indiscriminate deletion, the open-source audit rulebooks draw hard lines around what stays—even when a grep pattern fires:

1. **Structural security and safety reviewers stay in place.** Permission gates, secret vaults or egress proxies, prompt-injection delimiters, and safety classifiers that check an explicit written policy stay where they run and are never moved to the end of a run. A reviewer that only says "block anything unsafe" without naming a written policy gets flagged so its owner can document the policy, rather than silently deleted.
2. **Deterministic checks and file-staleness guards stay.** Unit tests, linters, schema validators, and staleness checks that verify a file has not changed on disk since the agent last read it provide facts the model cannot infer on its own. By contrast, a read-before-edit precondition that forces precautionary reads on unchanged files is a removal candidate.
3. **Tool descriptions require contract depth over brevity.** `prompt-audit.md` (Group 3) states that under-description is the most common failure in tool performance. It sets a floor of **3 to 4+ sentences** per tool contract—covering what the tool does, when to use and skip it, parameter semantics, caveats, and what it does *not* return—while stripping out behavioral shouting (`CRITICAL: MUST use`) and fake worked dialogues. Skill routing descriptions in frontmatter keep calibrated urgency because skills still under-trigger.
4. **Fragile sequences and domain context stay.** Exact command scripts for destructive actions, auth flows, or compliance steps remain low-freedom. Similarly, facts only the team knows—audience, environment quirks, quality bar, and the *reasons* behind constraints—are context, never cruft. Even working redundancy stays untouched unless two loaded files actively contradict each other (resolved via `git blame`).
5. **Re-baselining works in both directions.** Matching a prompt to a newer model can require *adding* targeted guidance. For example, `prompt-audit.md` (Group 1e) explicitly preserves concrete frontend design anti-pattern lists on Claude Opus 5.5 (such as banning cream backgrounds, numbered `01/02/03` headers, or pill buttons) because vague positive prompts cause the model to cycle between default templates, while Group 1g tracks code-ownership phrasing on Claude Fable 5.2 depending on whether you want minimal diffs or structural refactors.

## How to run harness-audit and prompt-audit in Claude Code {#how-to-run-harness-audit}

To audit your own prompts or custom Claude Platform harness, update Claude Code (`claude update`) and run `/doctor prompt-audit` for local `CLAUDE.md` and skill files, or `/claude-api prompt-audit` and `/claude-api harness-audit` inside your agent repository's working directory.

```text
# 1. Audit Claude Code instructions (CLAUDE.md, rules, skills)
$ claude update
$ claude
> /doctor prompt-audit

# 2. Audit custom Claude Platform prompts, tool definitions, and harness code
$ claude update
$ claude
> /claude-api prompt-audit
> /claude-api harness-audit
```

Both `/claude-api` commands run non-interactively, state their scope and target-model assumptions at the top of the report, and output two artifacts without editing files unless explicitly asked: a confidence-ranked audit report (`file:line`, pattern, provenance, action) and a proposed diff labeling every hunk as either **mechanical** (such as adding token accounting, stable tool ordering, or visible truncation markers) or **behavioral** (anything that can alter model trajectories).

To test whether the commands actually catch these issues, Anthropic planted eight anti-patterns—five prompt patterns and three harness patterns—one at a time into its support-desk benchmark and applied the matching audit recommendations. Across those eight runs, average cost per ticket dropped **23%** (`2.23¢ → 1.72¢`) while accuracy rose **0.8 points** (`99.1% → 99.9%`). Anthropic explicitly labels this experiment illustrative because its own team planted the defects.

<img src="/images/unhobbling-agent-harnesses/audit-benchmark-impact.png" alt="Two bar charts from Anthropic showing support-desk cost per ticket falling 23% from 2.23 cents to 1.72 cents and accuracy rising 0.8 points from 99.1% to 99.9% after applying prompt-audit and harness-audit to eight planted anti-patterns" width="1600" height="584" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Illustrative before-and-after results across eight planted anti-patterns (five prompt, three harness) in Anthropic's support-desk suite. Source: Anthropic (`claude.dev/blog/unhobbling-agent-harnesses/`, Figure 10).*

For unattended batch jobs, evals, or background agents, `harness-audit.md` also recommends adding two missing feedback paths when absent: a dedicated **problem-report tool** that lets the agent log broken credentials, missing files, or silent tool failures without exposing secrets (which future audits ingest as evidence), and an **elapsed-time clock** (`elapsed 340s / 1200s`) passed per request when task latency matters—without rewriting `system` or earlier turns.

Because static audits never execute code, Step 7 of `harness-audit.md` enforces a strict verification loop before merging any behavioral diff—mirroring the [cost-per-successful-task FinOps discipline](/tutorials/coding-agents-finops-cost-per-successful-task/) and automated ablation methodology tested in [HarnessDev](/tutorials/harnessdev-agent-harness-benchmark/):

- **Test one finding at a time** against **20 to 30 real, full-length tasks** plus the hardest tasks your agent currently fails; run the baseline multiple times first and ignore deltas inside baseline variance.
- **Inject the original failure before deleting a guard.** If a suite passes nearly 100% already, add test cases that reproduce the exact bug a guard was written to stop before removing it.
- **Measure cost per completed task across every call.** Sum uncached input, cache writes, cache reads, and output tokens across the lead agent, all sub-agents, and retries, then divide by *completed* tasks—and track capped or `max_tokens`-truncated runs separately.
- **Re-audit on every model upgrade.** A setting removed for one flagship generation can become load-bearing again if your team shifts routes to a faster or smaller tier.

## Unhobbling non-Claude and smaller-model agent harnesses {#unhobbling-non-claude-harnesses}

Evidence that a frontier Claude 5 model no longer needs a harness guard does not prove the same removal is safe on smaller, cheaper, or open-weight models—or on fallback routes in a multi-model stack.

Anthropic's entire dataset comes from frontier Claude releases (Opus 5 / 5.5 and Fable 5 / 5.2), and `claude-api` explicitly skips non-Anthropic routes when auditing mixed-provider repositories. Independent ecosystem work highlights both the broader relevance and the boundaries of unhobbling:

- **Harness overhead shows up across competing runtimes at identical model tiers.** GitHub's November 17, 2026 Copilot benchmarks update added a side-by-side Harnesses view comparing GitHub Copilot CLI, Claude Code, and Codex CLI running the same underlying model at the same reasoning effort, tracking resolution rate against mean cost per task—confirming that harness scaffolding measurably shifts both completion and spend even with the model held constant.
- **Provider-neutral ports enforce model-by-model gating.** Community adaptations such as `Bl0ck154/unhobbling-agent-harnesses`—which port Anthropic's Apache-2.0 `prompt-audit.md` and `harness-audit.md` to GPT, Gemini, DeepSeek, Qwen, and GLM—explicitly warn auditors to identify every production model and fallback route first. As we saw when comparing [plugin-heavy vs minimal coding harnesses](/tutorials/deepseek-harness-vs-pi-agent/), lighter local or open-weight models often still rely on tighter tool schemas, explicit verification steps, and narrower workflows that frontier models have outgrown.

Treat harness scaffolding as versioned configuration tied to a specific model ID, keep deterministic tests and structural security gates outside the prompt layer, and re-run single-variable ablations whenever the underlying model or fallback route changes.

## References {#references}

1. Lance Martin (Anthropic), *Unhobbling agent harnesses*, claude.dev Blog, December 8, 2026: [https://claude.dev/blog/unhobbling-agent-harnesses/](https://claude.dev/blog/unhobbling-agent-harnesses/)
2. Anthropic, `claude-api` Skill (`SKILL.md`, `shared/harness-audit.md`, `shared/prompt-audit.md`, PR #2335 / commit `c82f95b`), GitHub (`anthropics/skills`), December 4, 2026: [https://github.com/anthropics/skills/tree/main/skills/claude-api](https://github.com/anthropics/skills/tree/main/skills/claude-api)
3. Barry Zhang, Tianyi Peng, Elle Najt, Keller Scholl, and Lance Martin (Anthropic), *Safely scaling multi-agent teams with Claude Fable 5.2*, claude.dev Blog, November 9, 2026: [https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/)
4. `@ClaudeDevs`, Official announcement of *Unhobbling agent harnesses* and audit skills, X, December 8, 2026: [https://x.com/claudedevs/status/2130377920824877172](https://x.com/claudedevs/status/2130377920824877172)
5. Bl0ck154, *Unhobbling Agent Harnesses — provider-neutral adaptation of Anthropic's prompt-audit and harness-audit*, GitHub, December 2026: [https://github.com/Bl0ck154/unhobbling-agent-harnesses](https://github.com/Bl0ck154/unhobbling-agent-harnesses)
