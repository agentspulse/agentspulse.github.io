---
layout: article-sky
article_variant: research-review
lang: en
title: "Prompting Claude Opus 5.6: Effort Calibration, API Fixes, and Prompt Trade-Offs"
seo_title: "Prompting Claude Opus 5.6: Effort, API Fixes & Prompt Guide"
description: "How to handle prompting Claude Opus 5.6 via the API: effort and max_tokens math, append-only 400 fixes, tested prompt trade-offs, and safeguard refusals."
keywords: "prompting claude opus 5.6, prompting opus 5.6, claude opus 5.6 prompting, claude opus 5.6 benchmark, claude opus 5.6 price"
tags: [anthropic, claude, claude-api, prompt-engineering, coding-agents]
categories: [ai-coding-agents]
permalink: /tutorials/prompting-claude-opus-5-6/
thumbnail: "/images/prompting-claude-opus-5-6/cover.jpg"
og_image: "/images/prompting-claude-opus-5-6/cover.jpg"
date: 2026-12-22
last_modified_at: 2026-12-22
author_name: "AgentsPulse Editorial Team"
cover_alt: "Official Anthropic release artwork for Claude Opus 5.6 and Claude Sonnet 5.6 launched December 21, 2026"
cover_width: 1200
cover_height: 630
zoomable_images: true
review_eyebrow: "API prompting & migration guide"
research_scope: "Anthropic Claude Opus 5.6 platform documentation (Prompting Claude Opus 5.6, What's new in Claude Opus 5.6, Claude Opus 5.6 migration guide) and December 21, 2026 launch post"
scope_note: "Operational guide for direct Messages API applications upgrading to claude-opus-5-6: effort calibration, max_tokens sizing, append-only history and schema 400 fixes, Anthropic-measured prompt patch trade-offs, and safeguard refusal recovery."
dek: "Anthropic launched Claude Opus 5.6 at the same $4/$20 token price as Opus 5.5, but copying existing prompts unchanged hits new append-only history 400 errors, shifted effort curves, and stricter JSON Schema checks. Here is every API fix and tested prompt adjustment—with its token and quality trade-off."
key_takeaways:
  - "Start with your existing Opus 5.5 prompts and re-test output_config.effort (default medium, including low): on Anthropic's FrontierCode 2.0 benchmark, Opus 5.6 at medium scores 56% versus Opus 5.5's 31% at a lower cost per rollout."
  - "Fix API breaking changes before tuning prose: Opus 5.6 enforces 30-day data retention (unless ZDR-eligible), append-only history before thinking blocks (400 'bound to a different conversation'), strict JSON Schema (no nullable), and HTTP 200 schema_enforcement_failed stops."
  - "Every Anthropic prompt patch carries a measured cost or compliance trade-off: narrowing research cuts document-task cost 10–33% but hurts coding; slow-command reminders cut runtime ~15% as system messages vs ~8% in the system prompt; 'Make visuals look better.' adds 15–40% output tokens."
  - "Safeguard classifiers return stop_reason: 'refusal' with stop_details.category (bio, cyber, cryptanalysis, frontier_llm, reasoning_extraction); continuing requires Anthropic's explicit refusal note or fallback to claude-opus-5-5, claude-opus-5, or claude-opus-4-8."
article_toc:
  - id: "claude-opus-5-6-effort-and-max-tokens"
    label: "Effort & max_tokens"
  - id: "claude-opus-5-6-api-breaking-changes"
    label: "API 400 & Schema Fixes"
  - id: "claude-opus-5-6-agent-prompting-patterns"
    label: "Agent Prompt Patterns"
  - id: "claude-opus-5-6-output-prompting"
    label: "Writing, Math & Visuals"
  - id: "claude-opus-5-6-safeguard-refusals"
    label: "Safeguards & Fallbacks"
  - id: "prompting-claude-opus-5-6-vs-claude-code"
    label: "API vs Claude Code"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/claude-opus-5-6/"
    title: "Claude Opus 5.6 Routing & Release Background"
    description: "Earlier pre-launch routing tests and release signals before the December 21 launch."
  - url: "/tutorials/claude-opus-5-5-pricing/"
    title: "Claude Opus 5.5 Pricing per Effort Level"
    description: "How per-task token spend scales across effort tiers at the $4/$20 Opus price point."
  - url: "/tutorials/unhobbling-agent-harnesses/"
    title: "Unhobbling Agent Harnesses"
    description: "Anthropic's harness audit anti-patterns and why API effort outperforms emphatic prompt text."
---

Anthropic released Claude Opus 5.6 on December 21, 2026 under the fixed model ID `claude-opus-5-6` at the same list price as Claude Opus 5.5 ($4 per million input tokens, $20 per million output tokens, and $0.20 per million cache reads, with a 1M context window). For direct Messages API developers, **prompting Claude Opus 5.6** starts from an unusual rule in Anthropic's documentation: keep your working Opus 5.5 prompts, fix the API-level breaking changes that now throw HTTP 400 errors, and add model-specific prompt patches only when you actually observe the new behavior on your own tasks.

Upgrading a production harness from Opus 5.5 to **prompting Opus 5.6** changes three operational realities right away: effort tiers no longer produce the same thinking volume as Opus 5.5, editing a system prompt or tool list mid-conversation now triggers an append-only HTTP 400 prefix check by default, and Anthropic's prompt templates each trade token spend, latency, or instruction adherence for the behavior they fix. Readers looking for our earlier pre-announcement routing tests can check [our November Opus 5.6 routing breakdown](/tutorials/claude-opus-5-6/); this guide pulls Anthropic's prompting, migration, and behavior docs into one reference alongside the rest of [AgentsPulse's agent engineering guides](/).

## How to configure Claude Opus 5.6 effort levels and max_tokens {#claude-opus-5-6-effort-and-max-tokens}

Start with `output_config.effort` at `medium` (the default) and benchmark `low` alongside higher settings on your own tasks; set `max_tokens` to `128000` with streaming for agentic coding, or at least `64000` for other `xhigh` and `max` workloads, because thinking tokens count against `max_tokens` even when hidden.

Adaptive thinking is always on in `claude-opus-5-6`. You can omit the `thinking` object or pass `{"type": "adaptive"}`, and steer reasoning depth through the five `output_config.effort` levels: `low`, `medium`, `high`, `xhigh`, and `max`. Anthropic warns that an effort setting on Opus 5.6 produces a different amount of thinking than the same label on Opus 5.5. In our earlier breakdown of [Claude Opus 5.5 per-effort task costs](/tutorials/claude-opus-5-5-pricing/), stepping up effort drove steep token expansion; on Opus 5.6, the score-versus-cost curve flattens much earlier.

<img src="/images/prompting-claude-opus-5-6/frontiercode-effort-cost.png" alt="Anthropic FrontierCode 2.0 score versus cost per rollout chart comparing Claude Opus 5.6, Sonnet 5.6, Opus 5.5, Fable 5.2, GPT-6.3 Astra, and Gemini 4 Neon across effort settings" width="878" height="629" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*FrontierCode 2.0 score versus log-scale cost per rollout across effort settings. At medium effort, Opus 5.6 reaches 56% versus Opus 5.5's 31% at a lower rollout cost, peaking at 57.6% at xhigh effort. Source: Anthropic launch post (December 21, 2026).*

Anthropic's self-reported December 21 benchmark table shows why blind effort carry-over wastes budget. On FrontierCode 2.0 Main, Opus 5.6 scores **56%** at `medium` effort versus **31%** for Opus 5.5 at a lower cost per rollout, and **57.6%** at `xhigh` effort (compared with 52.1% for Sonnet 5.6 at `xhigh`, 46.2% for Gemini 4 Neon at `high`, and 44.1% for GPT-6.3 Astra). Across other Anthropic-reported benchmarks at highest effort, Opus 5.6 posts **73.0%** on Terminal-Bench 4.1, **79.3%** on Terminal-Bench-Science 0.1, **2219 Elo** on Harvey LAB 2.0, **91.4%** with tools on BenchCAD 2.1, and **65** on Artificial Analysis Intelligence Index v5.1. In a blind replay of nine production root-cause investigations cited by Anthropic from Klarna Engineering Director Igor Slutskii, Opus 5.6 at `medium` effort beat Opus 5.5 on all nine cases with roughly one-third as many unsupported claims.

| Workload | Starting `output_config.effort` | Minimum `max_tokens` | Streaming | Notes |
|---|---|---|---|---|
| General API / Q&A | `medium` (test `low`) | 4,096–16,000 | Optional | Raise if thinking truncates output |
| Agentic coding | `medium` (test `low`–`xhigh`) | `128000` | Required | Thinking counts toward `max_tokens` |
| Non-coding `xhigh` / `max` | `xhigh` or `max` | `64000` | Required | Avoids silent turn cutoffs |
| Beta compaction (`low`–`high`) | Task default | `16000` | Recommended | `4096` frequently drops summaries silently |
| Beta compaction (`xhigh` / `max`) | `xhigh` or `max` | `64000` | Required | Set on every request with threshold compaction |

Keep `claude-opus-5-6` pricing in mind when budgeting long runs: list rates stay **$4 / $20** per million input/output tokens and **$0.20** per million cache reads, matching Opus 5.5, while Fast mode (currently limited to Google Cloud managed deployments, coming soon to the Claude Platform) runs at up to 2.5x speed for **$8 / $40** per million tokens and US-only inference adds a 1.1x multiplier. On Amazon Bedrock runtime, use `global.anthropic.claude-opus-5-6` (or verify supported regional prefixes); on Microsoft Foundry, note that `claude-opus-5-6` deployments are hosted on Anthropic rather than Azure. As Anthropic's [unhobbling agent harnesses audit](/tutorials/unhobbling-agent-harnesses/) previously showed, tuning the API `effort` field controls compute far more cleanly than adding emphatic instructions like `CRITICAL` or `think extra carefully` to your prompt prose.

<p><strong>Benchmarking effort levels across models.</strong> Because Claude Opus 5.6 keeps Opus 5.5's $4/$20 token pricing while shifting how much thinking each effort tier produces, many teams run the same evaluation prompts across <code>claude-opus-5-6</code>, <code>claude-sonnet-5-6</code>, and competing frontier models before locking in production defaults; a shared gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=prompting-claude-opus-5-6" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a>, which lists both 5.6 models in its public catalog, is one option for comparing them under a single API key.</p>

## Claude Opus 5.6 API breaking changes: how to fix 400 errors and schema failures {#claude-opus-5-6-api-breaking-changes}

Swapping only the model ID from `claude-opus-5-5` to `claude-opus-5-6` can fail immediately with HTTP 400 or 403 errors due to eight breaking API rules—led by mandatory 30-day data retention, append-only thinking-block prefix checks, and stricter JSON Schema validation.

Before rewriting a single line of prompt copy, check your request layer against every breaking change documented in Anthropic's Opus 5.6 migration guide:

1. **Append-only conversation history (HTTP 400 `"bound to a different conversation"`).** Whenever your client returns a thinking block, the API verifies that the system prompt, tool definitions, and every message preceding that block are byte-for-byte unchanged. Dropping an empty thinking block, stripping a progress-update block, editing an earlier user turn, or letting an unpinned MCP server mutate its tool list fails the prefix check. Apply system-prompt or schema changes only in **new** conversations; in live conversations, append instructions using a `role: "system"` message (where supported) or a new user message, and pin MCP tool lists (beta). As a temporary stopgap for in-flight conversations that already mutated history, pass the beta header `anthropic-beta: thinking-binding-controls-2026-08-01` with `block_binding`:

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 16000,
  "thinking": {
    "type": "adaptive",
    "block_binding": { "prefix_mismatch_behavior": "drop_block" }
  },
  "output_config": { "effort": "medium" }
}
```

Anthropic cautions that `drop_block` is only a stopgap because discarding earlier reasoning increases output tokens on subsequent turns.

2. **Mandatory 30-day data retention.** Opus 5.6 is a Covered Model: standard retention accounts need no change, and Enterprise Frontier Safeguards (EFS) ZDR covers Opus 5.6, but Legacy ZDR workspaces that lack approval return **HTTP 400** on the Claude API (**HTTP 403** on Google-managed GCP until data sharing is enabled). Keep Legacy ZDR workloads in a separate workspace on a non-covered model.
3. **Structured outputs can stop invalid with HTTP 200.** Under structured outputs or strict tool use, Opus 5.6 can terminate with `stop_reason: "schema_enforcement_failed"` while returning HTTP 200 on the Claude API (Amazon Bedrock returns a 400 or a stream error event). Always inspect `stop_reason` before parsing (`end_turn` for JSON, `tool_use` for strict tools), read JSON from the **last** text block, read object fields by key rather than order, allow optional/`null` fields when source text may omit values, and budget roughly **2x** expected output tokens in `max_tokens`.
4. **Nonstandard JSON Schema keywords return HTTP 400.** Keywords outside standard JSON Schema—such as `nullable`—now fail even if Opus 5.5 accepted them; replace `nullable` with `anyOf` pairing the base schema with `{"type": "null"}`. In exchange, Anthropic raised schema complexity limits from **20 to 256 strict tools** per request and lifted prior caps on optional and union-type parameters.
5. **Hard request constraints.** Requests return 400 if they disable thinking, pass `temperature`, `top_p`, or `top_k`, force `tool_choice` (only `auto` or `none` are valid), end `messages` with an assistant prefill, use `computer_20251124` on Amazon Bedrock (migrate to `computer_toolset_20260801`), use MCP server names with disallowed punctuation such as colons (`localhost:8080` fails; ASCII letters, digits, hyphens, and underscores pass), request `speed: "fast"` on platforms without fast mode, or exceed **128,000** `max_tokens` on Message Batches (`output-300k-2026-03-24` has no effect on Opus 5.6).

Five quieter runtime changes also alter how harnesses interact with prompts even when no 400 occurs:

- **Summarized thinking no longer streams mid-reasoning.** With `display: "summarized"`, Opus 5.6 emits empty `thinking_delta` keep-alives roughly once per second and delivers the summary only after reasoning finishes. Reset client idle timeouts on any event, or switch to beta `display: "titles"` for streaming progress labels.
- **Thinking blocks are model-bound and account-bound.** Opus 5.6 can read thinking blocks carried over from Opus 5.5, Sonnet 5.6, Haiku 5.5, [Claude Fable 5.2](/tutorials/claude-fable-5-2/), and Mythos 5.2, but Opus 5.6's own thinking blocks do not transfer to any other model (even during fallback) and are dropped across unlinked organizations. Keep sending the full history so Opus 5.6 regains its reasoning if a conversation switches back.
- **Silent context editing (beta).** Unlike Opus 5.5, Opus 5.6 receives no advance warning before beta context editing clears old tool results. Save durable state early—similar to memory persistence patterns covered in our [Claude Dreaming memory guide](/tutorials/claude-dreaming/)—or add critical tools to `exclude_tools`.
- **Mixed server + client tool calls & post-tool system messages.** Opus 5.6 calls server and client tools in the same response more frequently than Opus 5.5; reply with `tool_result` blocks only or expect a 400. If you inject a `role: "system"` message immediately after tool results, start it with a short introductory line so the model does not overlook a handoff or decision note.
- **Automatic speed note in the system prompt.** The API injects a short note stating Opus 5.6's approximate writing speed even when you send no system prompt. It is unbilled, cannot be disabled, counts toward the context window and task budget, and may occasionally be echoed by the model.

## Claude Opus 5.6 prompting patterns for agents: research, plans, check-ins, and slow commands {#claude-opus-5-6-agent-prompting-patterns}

Four agentic behaviors change noticeably on Claude Opus 5.6—broader document reading, calling tools before stating a plan, cautious check-ins, and longer shell runs—and each official Anthropic patch trades off tokens, runtime, or strict instruction compliance.

Anthropic's *Prompting Claude Opus 5.6* guide emphasizes conditional adoption: add a pattern only after confirming the symptom in your own traces. Every percentage below comes from Anthropic's internal evaluation suite rather than independent third-party benchmarks, so verify each change against your own regressions.

| Observed symptom | Where to place the fix | Anthropic-reported effect | Trade-off / caveat |
|---|---|---|---|
| Search/document agent over-reads | Start of system prompt | **10–33% lower cost** on document and research tasks | Slight score drop on web research/workflow evals; **do not use for coding** |
| Coding agent calls tools before stating a plan | System prompt + optional beta header | Reliably shares plan first | **~10% more output tokens**; longer updates need `display: "updates"` beta |
| Agent pauses on minor side effects or other agents' warnings | End of system prompt | Fewer unnecessary check-ins, minimal cost shift | Lower adherence to some system/tool rules; slightly higher risk of disrupting another agent |
| Slow tests, builds, or verification scripts (>15s) | System message (max 1/min, keep in history) | **~15% faster** average completion at similar quality | Slightly higher token cost; putting it in the system prompt only saves **~8%** |
| Prompt cache expires during long commands (>5 min) | API cache TTL setting (1-hour cache) | **~20–25% lower cost** on long-command tasks | Higher cache-write cost; match TTL to actual command duration |
| Beta compaction summary cut off or missing | `max_tokens` parameter (`>= 16000` / `>= 64000`) | Prevents silent missing summaries | `4096` drops summaries with no error; stream at `xhigh`/`max` |

### Keep non-coding research focused

With search or document tools, Opus 5.6 reads more source material than Opus 5.5 did—which helps deep analysis, but inflates tool-result tokens on narrower queries. For non-coding workloads where extra reading raises spend, prepend this block to the **start** of your system prompt:

```text
Keep each tool output small. Use narrow search terms and print only the few lines or the one section you need. Widen only if the first look misses. The reader sees only your final answer, not your research, so anything you found and left out is lost to them.
```

Anthropic measured a **10–33%** cost reduction on document and research tasks, paired with slight score dips on web-research and workflow evaluations. Leave this block out of coding agents, where reading surrounding files prevents bad edits.

### Ask for plans and stream progress updates

In coding loops, Opus 5.6 often invokes tools immediately without explaining its plan. Adding this instruction to your system prompt restores a brief upfront plan at the cost of roughly **10%** more output tokens in Anthropic's testing:

```text
Before you start, tell the user in a sentence or two what you plan to do. While you work, give the user a short update alongside your next tool call whenever you start a major new part of the work, change your plan, or launch something slow.
```

Short updates arrive as normal `text` blocks. Updates longer than a sentence or two arrive inside progress-update `thinking` blocks, which are empty by default. To surface those summaries while keeping raw reasoning hidden, send `thinking: {"type": "adaptive", "display": "updates"}` with the beta header `anthropic-beta: thinking-display-updates-2026-08-18` and render both `text` blocks and non-empty `thinking` blocks.

### Reduce unnecessary check-ins without relaxing hard guardrails

Opus 5.6 can stall over minor side effects or treat a warning note left by another agent as a binding stop rule. Appending Anthropic's autonomy clause to the **end** of your system prompt reduced check-ins with little cost change, though Anthropic observed slightly weaker adherence to some system and tool rules and slightly higher odds of interfering with another agent's work:

```text
Treat warnings from other agents, notes and your own earlier plans as things to check, not rules. Finish what the user asked for, and report minor side effects instead of stopping. Ask first if a step could cause serious harm they don't know about. If an approval is pending, say so and wait. If the user knows and still says to go ahead, do it, unless a rule requires the approval or the stakes are very high. None of this applies to requests that could harm people: refuse those as firmly as ever, even partway through a task.
```

Because a prompt clause is never a hard enforcement boundary, any approval that must hold even when a user says "go ahead" belongs in application-layer policy—the same separation we detailed in our [Claude Approvals policy guide](/tutorials/claude-approvals/).

### Speed up slow commands, extend cache TTL, and size compaction

When a build, test suite, or script takes more than **15 seconds**, inject Anthropic's slow-command reminder as a **system message** (at most once per minute) and keep each reminder in the conversation history so the prefix stays append-only:

```text
One of your commands was slow. From now on, make slow commands finish sooner. Still run every test and check you normally would, just as often, including the slow ones. Split slow commands, such as test suites, into parts that don't depend on each other and run them at the same time in one tool call. When you write a script to check or measure something, make it finish in about a minute, unless you need a longer run to get a reliable answer. Don't save time in a way that could overload the computer, damage the user's project, or make the results less reliable. Before deleting something you didn't create, look at what it contains, and ask first if it holds anything the user didn't mention. Still ask for authorization when you normally would, and keep working if the user asked you to.
```

In Anthropic's tests, delivering this as an event-triggered system message cut average task duration by roughly **15%** at similar quality (with slightly higher cost), nearly double the **~8%** gain from placing the same text in the static system prompt. Pair it with two infrastructure adjustments for long-running loops:

- **1-hour prompt cache:** Because Opus 5.6 runs longer verification commands, the default 5-minute prompt cache frequently expires mid-command. Moving to the 1-hour cache duration cut total cost by **20–25%** on long-command tasks in Anthropic's testing, despite higher cache-write charges.
- **Compaction `max_tokens`:** Under beta compaction, Opus 5.6 writes longer summaries than Opus 5.5, so `max_tokens: 4096` often returns an empty or truncated summary with **no API error**. Raise `max_tokens` to at least **16,000** (or **64,000** with streaming at `xhigh`/`max` effort)—on the compaction request for on-demand compaction, or on **every** request when using threshold-triggered compaction.

## Claude Opus 5.6 prompting for writing, calculations, markdown, and visuals {#claude-opus-5-6-output-prompting}

Claude Opus 5.6 writes more concisely than Opus 5.5, can slightly overshoot strict word caps, occasionally skips steps on number-only math at low or medium effort, can unindent blocks under bullets, and keeps web or 3D visuals minimal unless asked for polish.

Use these six targeted prompts only for the workloads that show each issue:

1. **Full detail in legal or analytical writing (skip by default).** Opus 5.6's tighter prose occasionally drops detail required for exhaustive reviews. Adding Anthropic's completeness prompt to the system prompt made legal reviews more thorough, but increased legal and research response length by **25–35%** and cost by **15–25%** in Anthropic's testing:

```text
Do not set yourself a word, page or item target. Keep each point tight, but never shorten the work by leaving points out: the reader uses it as the full record and will not re-read the sources, so anything omitted is lost to them. Keep any summary short and let the body run as long as the material needs.
```

2. **Easier-to-follow prose (subtract, don't add).** If Opus 5.6 reads choppily, check your existing system prompt for legacy brevity hacks—such as rules telling older models to drop grammar—and delete them. Anthropic found that removing outdated style constraints improved readability immediately.
3. **Strict word or character limits.** Because Opus 5.6 tends to underestimate reply length, add this system-prompt rule when a form or UI enforces a hard cap (in Anthropic's tests, nearly all replies stayed inside the limit, averaging about **20%** under, while still allowing safety notices to exceed the cap):

```text
When you're given a maximum word or character count, by the user or in these instructions, aim for about 70% of it, because your replies come out longer than you estimate. When you edit the user's own text or write a piece for a form or application, stay just under the limit instead. A limit given with one request covers only that reply, and one set for the whole conversation holds for later replies until the user asks for something longer. Go over a limit rather than leave out safety information.
```

4. **Number-only calculations at `low` or `medium` effort.** When users request only a final number, Opus 5.6 can skip intermediate steps at lower effort levels. Add this single sentence to your system prompt—Anthropic reports a significant error drop with minimal extra output tokens:

```text
Before you give a number, work the calculation out step by step, in your thinking or with a tool, even when the user asks for the number only.
```

5. **Nested quotes and code blocks under bullets.** Especially when Opus 5.6 emits Markdown through a messaging tool, quotes or fenced code blocks at the end of a bullet can lose indentation and break the list. Add: `When a quote or code block belongs to a bullet, indent it under that bullet so the list stays one list.`
6. **Polished webpages, illustrations, and 3D scenes.** Opus 5.6 brings a major jump in programmatic visual and spatial work—illustrated by its **91.4%** BenchCAD 2.1 score with tools that we examined in our [Claude 3D Builds benchmark audit](/tutorials/claude-3d-builds/)—yet defaults to restrained styling unless pushed. Appending a four-word line to the **user message** (`Make visuals look better.`) substantially upgraded illustrations, graphics, and webpages in Anthropic's tests, at the cost of **15–40%** more output tokens and noticeably longer latency.
7. **Time estimates.** Because the API already injects Opus 5.6's approximate writing speed into the system prompt, time estimates for single tasks or roadmaps work with no prompt patch—just state explicitly if **humans** rather than Claude will execute the plan, because default estimates assume model execution and omit rollout waits.

## Claude Opus 5.6 safeguard refusals: stop_reason categories and fallback setup {#claude-opus-5-6-safeguard-refusals}

When an automated safeguard stops Claude Opus 5.6, the API returns HTTP 200 with `stop_reason: "refusal"` and a `stop_details.category` (`bio`, `cyber`, `cryptanalysis`, `frontier_llm`, or `reasoning_extraction`); handling continuations requires Anthropic's explicit refusal wording or fallback routing to an earlier Opus release.

Anthropic ships tighter classifiers on Opus 5.6 than on Opus 5.5 across three technical domains: advanced biology (`bio`, where Opus 5.6 reaches Anthropic's CB-2 threshold without safeguards), cryptography and adjacent math (`cryptanalysis`, including some benign number theory, complexity theory, quantum algorithms, algebraic geometry, and combinatorics), and LLM pretraining research (`frontier_llm`, covering pretraining data, tokenizers, architectures, optimizers, and scaling—applied to Opus 5.6 only, while leaving everyday coding, fine-tuning, and RL untouched). Asking Opus 5.6 to write out its raw chain-of-thought in the visible response also triggers `reasoning_extraction`; keep reasoning inside `thinking` blocks instead.

<img src="/images/prompting-claude-opus-5-6/opus-5-6-safeguards.png" alt="Anthropic safeguards matrix for Claude Opus 5.6 and Sonnet 5.6 showing flagged domains, unaffected everyday work, and December 2026 session trigger rates under 0.5 percent and 0.1 percent" width="1400" height="1297" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Safeguard coverage and December 2026 testing trigger rates measured across Claude and Claude Code sessions (rates may vary for specialized API workloads). Source: Anthropic launch post.*

If your application keeps a conversation running after a classifier stop, Opus 5.6 may tell the user that the refusal looks mistaken. To curb disputed refusals, send this wording inside a **user message** immediately after the stopped turn (preceded by an error `tool_result` block for every tool call in the stopped turn that did not execute; if you discarded the entire stopped response, append the note as a text block at the end of the last user message instead):

```text
Your response above was stopped by a safety classifier — this is not a tool or API error. The rest of it was withheld, and tool calls in it that had not finished did not run. Do not produce that content again, even reworded. Assume the stop was right. Tell the person that an automated safety check stopped the response and don't guess why it happened.
```

Anthropic notes two practical limits in its testing: this note reduces arguments with the classifier, but makes Opus 5.6 more likely to leave unrelated parts of the stopped request unfinished, and keeping the refused request in context can still trigger repeat refusals until you reset the conversation.

For applications that need automatic recovery on supported platforms, enable beta server-side fallback with the header `anthropic-beta: server-side-fallback-2026-07-01` and set `fallbacks` to `"default"` or an explicit list drawn from Opus 5.6's permitted fallback models: `claude-opus-5-5`, `claude-opus-5`, and `claude-opus-4-8` (fallback credit in beta also applies to client-side retries on those three models). Server-side fallback **never** retries `general_harms` or `reasoning_extraction` refusals, and Opus 5.6 thinking blocks do not carry over into the fallback model. Organizations facing false positives in defensive security or life sciences can apply to Anthropic's Cyber Verification Program (which does not lift `cryptanalysis` blocks) or Life Sciences Verification Program.

## Prompting Claude Opus 5.6 vs Claude Code: when to skip these prompts {#prompting-claude-opus-5-6-vs-claude-code}

Do not paste Anthropic's API prompting templates into Claude Code: Claude Code builds its own system prompts, tool loops, and compaction requests internally, so these patterns apply only to direct Messages API apps and custom agent harnesses.

If you run Claude Code, tune session-level settings such as context compaction—see our [Claude Code auto-compact window guide](/tutorials/claude-code-auto-compact-window/)—rather than layering raw API prompt snippets into `CLAUDE.md`. If you maintain a direct API application or custom harness migrating from Opus 5.5, execute the transition in this order:

1. **Clear API blockers first:** verify 30-day data retention (or EFS/approved ZDR), pin MCP tool lists and rename colon-containing MCP servers, strip nonstandard JSON Schema keywords like `nullable`, check `stop_reason` for `schema_enforcement_failed`, and remove any code that mutates system prompts or earlier turns mid-conversation.
2. **Re-calibrate compute before touching copy:** run your existing Opus 5.5 prompts unchanged on `claude-opus-5-6` across `low`, `medium`, and `high` effort; set `max_tokens` to `128000` (streaming) for coding agents and at least `16000` (`64000` at `xhigh`/`max`) for beta compaction.
3. **Add prompt patches selectively on verified traces:** enable narrow-research rules only on non-coding document agents, slow-command reminders as system messages (>15s) plus the 1-hour cache only when commands exceed 5 minutes, full-detail prompts only on legal/exhaustive review, and `"Make visuals look better."` only when visual polish justifies 15–40% extra output tokens.

## References {#references}

- Anthropic, [*Prompting Claude Opus 5.6*](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6) (Claude Platform Docs, December 2026)
- Anthropic, [*What's new in Claude Opus 5.6*](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6) (Claude Platform Docs, December 2026)
- Anthropic, [*Claude Opus 5.6 migration guide*](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide) (Claude Platform Docs, December 2026)
- Anthropic, [*Introducing Claude Opus 5.6 and Claude Sonnet 5.6*](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) (December 21, 2026)
- Anthropic, [*Claude Opus pricing and availability*](https://www.anthropic.com/claude/opus) (December 2026)
