---
layout: article-sky
article_variant: research-review
lang: en
title: "Claude Code Bug Prevention Results: What 30–40% and a 120-Bug Test Actually Show"
seo_title: "Claude Code Bug Prevention Results: 30–40% vs 120-Bug Test"
description: "Claude Code bug prevention results: Boris Cherny's 30–40% run, Vivian Cromwell's 77% test, and JP Caparas's 120-bug Codex vs Claude Code benchmark."
keywords: "claude code bug prevention results, codex vs claude code, claude code eval builder, claude code code review, ai generated ci checks, past bugs prompt"
tags: [claude-code, codex, coding-agents, testing, ci-cd, code-review]
categories: [ai-coding-agents]
permalink: /tutorials/claude-code-bug-prevention-results/
thumbnail: "/images/claude-code-bug-prevention-results/cover.jpg"
og_image: "/images/claude-code-bug-prevention-results/cover.jpg"
date: 2026-12-29
last_modified_at: 2026-12-29
author_name: "AgentsPulse Editorial Team"
cover_alt: "Illustration of an orange Claude emblem atop a green hill above a winding road, with a flatbed truck delivering new metal guardrails to fill gaps along the roadside"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Benchmark & Engineering Analysis"
research_scope: "Boris Cherny's X posts (Dec 26–27, 2026), Vivian Cromwell's replication (Dec 26, 2026), JP Caparas's 120-bug Actual Budget test on Sulat (Dec 28, 2026), Anthropic's /eval-builder docs, The New Stack (Dec 28, 2026), and GitHub Agentic Workflows' custom linter loop (Jun 26, 2026)"
scope_note: "Cherny's 30–40% figure and Cromwell's 69%→77% figure are self-reported without public sample sizes or merged CI diffs. Sulat's 120-bug benchmark is a single-run smoke test on one mature repository (Actual Budget), excludes Claude Code's Playwright click-bot and build checks from the 60-bug replay loop, and carries the author's disclosure as an OpenAI, Firecrawl, and Devin ambassador."
dek: "Boris Cherny's prompt telling Claude Code to turn Git bug history into deterministic CI checks reached an estimated 30–40% of past breakages overnight on Anthropic's repo—against a 90% target. When JP Caparas re-ran the exact prompt on Actual Budget across 120 real bugs, Codex raised historical catches from 32 to 36 of 60, Claude Code's two extra alarms fired on unrelated nearby code, neither suite caught an unseen future fix, and the real payoff turned out to be six live bugs uncovered during the audit."
key_takeaways:
  - "Reported Claude Code bug prevention results span three incompatible scoring definitions: Cherny's unverified 30–40% overnight estimate on Claude Code, Cromwell's 69%→77% gain (+18 checks) on a well-tested repo, and Sulat's matched 60-bug replay where Codex moved catches from 32 to 36 while Claude Code's two extra failures flagged nearby code instead of the replayed defect."
  - "Self-reported percentages from the same prompt diverge wildly by denominator: on Actual Budget, Codex reported 91% (84 of 92 selected shared-core regressions including existing tests), while Claude Code reported 16% (55 of 347 app-wide bugs counting only its new checks)."
  - "Neither agent's new CI checks caught a single unseen bug across 60 later November–December fixes, because a guardrail must pass CI before merging and therefore stays silent on defects already sitting in the repository on cut-off day."
  - "Enabling strict TypeScript checks across 315 files let Claude Code flag two real live bugs in October—a missing await on batch delete and a blank-amount bank import—yet filing ~3,500 pre-existing errors into a ratchet baseline kept every check green while both bugs shipped."
  - "The highest-value output was live bug discovery during rule authoring: both agents surfaced six real bugs in October 31 code, five of which Actual Budget maintainers later fixed in December and one timezone scheduling defect still unfixed on December 26."
article_toc:
  - id: "claude-code-bug-prevention-results-3040-overnight-vs-independent-tests"
    label: "30–40% vs. Independent Tests"
  - id: "codex-vs-claude-code-on-120-real-bugs-why-91-and-16-are-not-comparable"
    label: "Codex vs. Claude Code (120 Bugs)"
  - id: "why-ai-generated-ci-checks-caught-0-of-60-unseen-bugs"
    label: "Why 0 of 60 Unseen Bugs Caught"
  - id: "static-ci-bug-prevention-ceiling-why-90-stays-out-of-reach"
    label: "Why 90% Stays Out of Reach"
  - id: "claude-code-eval-builder-and-code-review-vs-static-ci-checks"
    label: "/eval-builder vs. Static CI"
  - id: "how-to-run-the-past-bugs-ci-prompt-with-holdout-scoring"
    label: "Holdout CI Workflow"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/claude-code-verification/"
    title: "Claude Code Verification: How to Set Up Checks Agents Can't Game"
    description: "Build a /verify skill, Stop hooks, and non-editable checks so coding agents validate changes before declaring success."
  - url: "/tutorials/claude-approvals/"
    title: "Claude Approvals: How to Write approvals.yml Without Losing Human Review"
    description: "How repository policy files and GitHub branch protection interact with automated PR approval classifiers."
  - url: "/tutorials/prompting-claude-opus-5-6/"
    title: "Prompting Claude Opus 5.6: Effort Calibration, API Fixes, and Prompt Trade-Offs"
    description: "Measured token and quality trade-offs when running Opus 5.6 across effort levels on real engineering tasks."
---

**Claude Code bug prevention results** jumped from an informal 30–40% overnight estimate to a sharp engineering reality check within 48 hours. On December 26, 2026, Claude Code creator Boris Cherny shared a prompt instructing an agent to inspect a repository's entire bug history and write static CI checks—preferring type constraints and lint rules—toward a 90% prevention target ([Cherny on X](https://x.com/bcherny/status/2136639215517786301)). Cherny reported that Claude reached roughly 30–40% of past breakages overnight on the Claude Code codebase. Two days later, JP Caparas at Sulat ran the exact prompt verbatim in both Claude Code (Opus 5.6) and Codex (GPT-6.3 Astra) against Actual Budget and scored both suites on 120 real bugs ([Sulat, Dec 28](https://news.sulat.com/2026/12/28/cherny-past-bugs-prompt/)).

Across 60 replayed historical bugs, Actual Budget's existing tests already caught 32; Codex's checks lifted confirmed catches to 36, while Claude Code's checks triggered 34 failures whose two extra alarms pointed to unrelated nearby code. Across 60 subsequent fixes hidden behind an October 31 cut-off, neither suite caught a single unseen defect for the right reason—yet both agents uncovered six live bugs sitting in the codebase during their audit, five of which maintainers fixed weeks later. That gap between retrospective headline percentages, static-check ceilings, and live-bug discovery is the core pattern across our [AI coding agent engineering coverage](/), echoing what we saw when evaluating [Claude Code verification loops with /verify and Stop hooks](/tutorials/claude-code-verification/) and [Claude-BugHunter's skills-on vs. skills-off benchmark](/tutorials/claude-code-bug-bounty/).

<img src="/images/claude-code-bug-prevention-results/cover.jpg" alt="Illustration of an orange Claude emblem atop a green hill above a winding road, with a flatbed truck delivering new metal guardrails to fill gaps along the roadside" width="1600" height="900" loading="eager" decoding="async" data-zoomable title="Click to enlarge" />

*Illustration from JP Caparas's Actual Budget test on Sulat AI & Tech News (Dec 28, 2026), visualizing AI-generated CI guardrails retrofitted onto a brownfield codebase.*

## Claude Code bug prevention results: 30–40% overnight vs. independent tests

Three public runs of Boris Cherny's past-bugs prompt report numbers ranging from 16% to 91%, and none measure the same quantity. Only JP Caparas's Actual Budget experiment separates seen historical regressions from hidden future fixes under a shared scoring script.

Cherny originally posted the prompt as item "1b" in reply to product designer Vivian Cromwell's list of large autonomous tasks for coding agents, then quote-posted it on December 27 as *"a fun prompt to try on large brownfield codebases"* ([Cherny quote-post](https://x.com/bcherny/status/2136982002243101156)):

```text
Look at every past bug and regression, and implement the ci checks that would have prevented them. Prefer simple checks like using types and lint rules where possible. Make sure your fixes are robust and won't quickly regress as the codebase evolves. Hill climb until you find the guardrails that would have prevented 90% of past breakages.
```

The economic pitch behind the prompt is straightforward, as [The New Stack](https://thenewstack.io/claude-generated-ci-checks/) highlighted on December 28: multi-agent AI code review burns inference tokens on every pull request, whereas a type rule or custom linter written once by an agent runs deterministically in CI on every future commit at zero ongoing LLM cost. Engineering teams have hand-authored rules like this for years—r2c wrote a Semgrep rule in 2020 to catch unmasked `token`, `key`, or `secret` SQLAlchemy columns in logs, and OpenAI documented in February 2026 embedding remediation instructions for Codex directly inside custom linter error messages. Cherny's twist was delegating the historical mining and rule authoring to the agent itself.

Comparing every public result side by side shows why headline numbers cannot be collapsed into a single accuracy rate:

| Run & Author | Repository & Baseline | Agent / Model | Reported Result | What the Number Actually Measures |
|---|---|---|---|---|
| **Boris Cherny** (Dec 26, 2026) | Claude Code repo (baseline undisclosed) | Claude Code (model undisclosed) | **~30–40%** overnight (target: 90%) | Self-reported retrospective estimate; sample size, starting catch rate, scoring method, and whether checks merged into Anthropic CI were not disclosed. |
| **Vivian Cromwell** (Dec 26, 2026) | Private project with one test per fix | Claude Code | **69% → 77%** (+8 pp, 18 new checks) | Self-reported retrospective replay; one new check caught a design-guide error inside another new check before merge. Repo and bug count not public. |
| **JP Caparas / Sulat** (Dec 28, 2026) | Actual Budget (`>5,600` commits, `>2,200` files, 13 custom lint rules, strict types in much of codebase) | Claude Code (Opus 5.6, extra high, >3h) | Self-score **16%** (55/347); **34/60** old bugs; **0/60** unseen bugs | Controlled single-run test with Oct 31 cut-off. Baseline caught 32/60 old bugs; Claude's 2 extra failures flagged unrelated nearby code, though its checks independently overlapped 6 bugs already caught by existing tests. |
| **JP Caparas / Sulat** (Dec 28, 2026) | Same Actual Budget snapshot (Oct 31, 2026) | Codex (GPT-6.3 Astra, extra high, 45 min) | Self-score **91%** (84/92); **36/60** old bugs; **0/60** unseen bugs | Same controlled test. +4 confirmed catches on the 60-bug replay; 0 unseen catches via CI checks; fixed 2 live bugs during the run. |

The starting maturity of the codebase explains much of the spread. A repository with loose typing and sparse unit tests offers easy gains for automated static rules. Actual Budget—with seven years of public Git history since 2019, 13 existing custom lint rules, and a habit of pairing bug fixes with regression tests—already stopped 32 of 60 replayed bugs (53%) before either agent touched a file. Cromwell's project likewise started at 69% because her team already wrote tests with every fix, leaving only an 8-point incremental lift from 18 new checks ([Cromwell on X](https://x.com/viviancromwell/status/2136687102658220108)).

## Codex vs Claude Code on 120 real bugs: why 91% and 16% are not comparable

In JP Caparas's controlled **Codex vs Claude Code** test on Actual Budget, Codex's 91% self-score and Claude Code's 16% self-score came from different bug denominators and opposite rules on counting pre-existing tests. When both suites faced the same 60 replayed historical bugs, Codex added 4 confirmed catches (36/60 vs. 32/60 baseline) while Claude Code added 2 false-cause failures (34/60) plus 6 overlapping catches on bugs already covered by existing tests.

Caparas froze Actual Budget's repository at October 31, 2026, hid all November and December commits, blocked GitHub access while allowing `npm`, and ran each agent once at its extra-high effort setting on a 4-core, 15 GB RAM Ubuntu 24 machine (the box restarted mid-way through Claude Code's session and Caparas instructed it to resume). Because both agents ran under the exact same prompt, their divergence shows two distinct engineering styles—much like the effort-allocation differences documented in our guide to [Claude Opus 5.6 effort calibration and prompt trade-offs](/tutorials/prompting-claude-opus-5-6/):

- **Codex (GPT-6.3 Astra) went narrow and deep:** It finished in 45 minutes, touched 45 files, and added roughly 740 lines. After sifting 1,829 candidate fixes and inspecting 252 closely, it targeted gaps in Actual Budget's shared core—including running calendar tests under New York and Auckland time zones so UTC-hidden date bugs would surface—and left a reproducible audit script. Its final message reported **84 of 92 selected core regressions (91%)** while explicitly warning that the web client remained its largest uncovered gap and that pre-existing tests counted toward the score.
- **Claude Code (Opus 5.6) went broad and structural:** It ran for just over three hours and touched 315 files, roughly 230 of which only stripped comments disabling strict TypeScript checks. It turned on strict typing across the repository with a shrinking ratchet list of ~3,500 existing errors, authored 8 new lint rules (one banning hard-coded colors—a rule Actual Budget's own maintainers independently shipped three weeks later under the exact same name in commit `6f339adb0`), wrote property-based invariant tests checking rules such as split transactions summing to their total, and built a Playwright click-bot executing 978 clicks across pages (three CI jobs of roughly five minutes each). Its final report scored **55 of 347 app-wide historical bugs (16%)**, counting only its newly added checks and noting that even 16% was slightly optimistic because some checks were written after seeing missed bugs.

<img src="/images/claude-code-bug-prevention-results/scores-different-bugs.png" alt="Side-by-side comparison showing Codex reported 84 of 92 bugs picked from the shared core including pre-existing tests, whereas Claude Code reported 55 of 347 bugs from the whole app counting only its newly added checks" width="1400" height="1100" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Why self-reported percentages cannot be compared across runs: Codex scored a curated core subset with baseline tests included (91%), while Claude Code scored app-wide historical bugs using only new checks (16%). Source: JP Caparas / Sulat AI & Tech News.*

To put both agents on one ruler, Caparas sampled 60 historical bugs whose fixes peeled cleanly off the October 31 snapshot, re-introduced each bug one at a time, and ran lint, type checks, and unit tests across three copies of the repository: the original codebase, Codex's branch, and Claude Code's branch.

<img src="/images/claude-code-bug-prevention-results/sixty-old-bugs-caught.png" alt="Grid of 60 replayed old bugs in Actual Budget showing 32 caught by the original test suite, 36 with Codex checks, and 34 with Claude Code checks" width="1400" height="1100" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Matched 60-bug historical replay on Actual Budget (lint, type checks, and unit tests). Note on the green squares: Codex's +4 failures were all confirmed catches of the replayed bug; after manual inspection, Caparas found both of Claude Code's +2 extra failures were triggered by unrelated nearby code rather than the replayed defect. Source: JP Caparas / Sulat AI & Tech News.*

Three methodological bounds govern how to read that 32 / 36 / 34 result, echoing the measurement discipline we apply across [Claude agent performance benchmarks](/tutorials/claude-agent-performance/):

1. **Manual failure inspection changes the verdict:** Counting every red CI run at face value makes Claude Code look like +2 net catches. Inspecting each failure showed both alarms fired on adjacent code; however, Claude's general invariants (such as amount and split-transaction rules) independently caught 6 bugs that Actual Budget's existing unit tests already caught, proving the rules generalized beyond copying old tests.
2. **Browser and build checks were excluded from the 60× loop:** Re-running Claude Code's Playwright click-bot (15 minutes per pass) and full production build checks 60 times was impractical. When Claude tested its click-bot separately on 10 past crash bugs, it caught 2.
3. **Single-run variance and disclosure:** Caparas emphasizes that one run per agent on one repo is a smoke test—running either agent again yields a different check suite—and discloses that he serves as an ambassador for OpenAI, Firecrawl, and Devin. The full diff, bug lists, and scoring script are published as a downloadable archive in the Sulat report for independent verification.

## Why AI-generated CI checks caught 0 of 60 unseen bugs

Across 60 real bugs fixed in Actual Budget during November and December 2026, neither Codex's nor Claude Code's newly generated CI checks caught a single unseen defect for the right reason—because any new CI check must pass against the current codebase before merging, leaving pre-existing live bugs unflagged unless the agent spots them manually.

Caparas tested generalization by transplanting each agent's checks onto the exact commit preceding each of the 60 post-October fixes (keeping upstream app code and lint rules when newer commits conflicted with an agent's branch) and manually reading every alarm. Six alarms from Claude Code failed on unrelated nearby code and were discarded. Zero previously unseen bugs triggered a valid alarm in either suite.

Two CI mechanics produce that 0-of-60 outcome regardless of which model writes the rules:

1. **The green-CI merge constraint:** Most bugs fixed in November and December were already sitting in the repository on October 31. An agent asked to "implement CI checks" must leave the pipeline green at the end of its run. Any static rule strict enough to catch an existing latent bug immediately breaks CI on October 31, forcing the agent to narrow the rule, skip it, or suppress existing violations.
2. **The 3,500-error strict-type baseline trap:** Claude Code hit this exact wall when turning on strict TypeScript across all files. Its type checker immediately pointed at two real live bugs in October 31 code: a batch-delete handler missing `await` (fixed by maintainers on November 22 in commit `6aa9dba61`) and a bank-file import that silently converted a missing amount into `0.00` (fixed December 3 in commit `5be73c400`).

```ts
// Actual Budget batch-delete bug flagged by Claude Code's strict types in October,
// filed into the ~3,500-error ratchet baseline, and fixed upstream Nov 22 (6aa9dba61)
- return handlers['transactions-batch-update'](diff)['deleted'];
+ return (await handlers['transactions-batch-update'](diff))['deleted'];
```

Because switching strict types on surfaced roughly 3,500 legacy errors at once, Claude Code recorded them in a downward-only ratchet baseline so new code stayed strict without blocking the PR. That is standard brownfield engineering practice—and it guaranteed CI remained green while two confirmed production bugs sat inside the suppressed pile.

<img src="/images/claude-code-bug-prevention-results/live-bug-hidden-in-old-errors.png" alt="Flowchart showing a missing-await transaction deletion bug flagged by strict types, then filed into a baseline of about 3,500 old errors so every CI check stays green while the bug remains live" width="1400" height="1100" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*How ratchet baselines mask live defects: strict types caught the exact missing-await line in October, but filing ~3,500 legacy errors kept CI green until maintainers fixed the bug in November. Source: JP Caparas / Sulat AI & Tech News.*

What did deliver immediate engineering value was the **audit side effect**. Writing invariants, fuzzing inputs, and running tests across time zones forced both agents to exercise edge cases nobody had reported yet, surfacing six live bugs present in October 31 code:

| Live Bug Found in Oct 31 Code | Found By | Upstream Status in Actual Budget |
|---|---|---|
| Bank files with blank Windows-style (`\r\n`) lines fail to import | Codex (and fixed during run) | Fixed Dec 3 (`5ceb03c7d`); upstream Dec tests passed on Codex's independent fix |
| Same bank files fail on lines containing only spaces | Claude Code (listed) | Fixed Dec 3 (`5ceb03c7d`) |
| Certain report pages hang in an infinite loading state | Claude Code (listed) | Fixed Dec 3 (`068222f51`) |
| Setting budget to 6- or 12-month average reports completion before saving values | Claude Code (listed) | Fixed Dec 7 (`e49700921`) |
| Literal `%` character in a filter matches everything | Claude Code (listed) | Fixed Dec 16 (`cb64a87ef`) |
| Scheduled transaction starts on wrong day in time zones behind UTC (e.g., Dec 31, 2016 vs. Jan 7, 2017 in New York time; passes in UTC) | Codex (and fixed during run) | Still unfixed upstream on Dec 26 (reproduced by Sulat) |

Claude Code left its findings documented and marked as known failures in tests with reminders to remove the annotations once fixed, while Codex patched the two bugs it found. For teams running this prompt on a mature repository, triaging the live-bug report and auditing high-risk entries inside any generated error baseline yields more immediate payoff than chasing a higher historical replay percentage.

## Static CI bug prevention ceiling: why 90% stays out of reach

Static types, lint rules, and general tests top out around 30–40% of real application bugs because most production defects are syntactically valid, type-safe code implementing the wrong business or UI behavior. After classifying 1,523 historical bugs in Actual Budget, Claude Code estimated that general checks could stop roughly 40%, scripted browser tests another 20%, and about 30% had no sensible automated guardrail at all.

<img src="/images/claude-code-bug-prevention-results/past-bugs-what-checks-can-catch.png" alt="Bar chart of Claude Code's classification of 1,523 historical Actual Budget bugs: about 40% catchable by general checks like types, rules, and generated tests, about 20% needing scripted browser tests, and about 30% with no sensible check" width="1400" height="1100" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Claude Code's own triage of 1,523 historical bugs in Actual Budget explains why Cherny's 30–40% overnight figure matches the structural ceiling of static analysis. Source: JP Caparas / Sulat AI & Tech News.*

That 30–40% ceiling aligns with earlier empirical software-engineering studies cited in the Sulat analysis:

- **Static types alone (Gao, Bird & Barr, 2017):** Inspecting 400 bugs across public JavaScript projects in *"To Type or Not to Type"* found that adding static type annotations would have caught **15%** of them.
- **Off-the-shelf static bug finders (Habib & Pradel, 2018):** Running three widely used static analyzers across 594 real Java bugs in *"How Many of All Bugs Do We Find?"* surfaced **27 bugs** combined (~4.5%).
- **One-off business logic and UI layout:** A dropdown menu clipped in Italian translation, a mislabeled button, or an off-by-one fiscal rule breaks no type constraint and no reusable AST pattern. Writing bespoke rules for one-off UI defects raises maintenance cost faster than it prevents future regressions.

Cherny's 90% target works as a hill-climbing prompt anchor to keep an agent from stopping after three trivial lint rules, while production static-CI expectations sit near 30–40% even on mature codebases.

## Claude Code /eval-builder and code review vs. static CI checks

Teams evaluating **Claude Code code review** and **Claude Code /eval-builder** alongside Cherny's static CI prompt are choosing between two different enforcement layers: zero-inference deterministic checks in CI versus LLM-powered pull-request review tuned against historical PRs. Both can be paired with adversarial linter workflows like GitHub's `gh-aw` loop to close each layer's blind spots.

Anthropic's `/eval-builder` command (currently in public beta for Claude Code v2.1.346+ on a Claude subscription with telemetry enabled, excluding `ANTHROPIC_API_KEY` runs and HIPAA-enabled orgs) tackles the same historical-bug question at the PR-review layer ([Claude Code `/eval-builder` docs](https://code.claude.com/docs/en/eval-builder)). Instead of writing linters, `/eval-builder` mines Git history for bug-introducing pull requests plus healthy control PRs, saves them under `.claude/code-review/eval/`, runs `/code-review` three times per PR at high effort by default, and reports two metrics:

- **Recall:** share of known bugs caught (a finding counts as caught only when more than half of the PR's reviews assign severity `important`).
- **Noise:** average comments posted per healthy PR, including nits and pre-existing warnings, so rule changes that spam reviewers show up immediately.

Crucially, once a test set reaches 20 bug-introducing PRs, `/eval-builder` automatically holds out roughly one-third as a blind final check—showing only aggregate scores—to verify whether a new `REVIEW.md` rule generalizes to unseen bugs. The same command (`/eval-builder classifier <name>`) also validates custom risk classifiers tied to [Claude Approvals policy configuration in `approvals.yml`](/tutorials/claude-approvals/).

A third production pattern comes from GitHub Agentic Workflows (`gh-aw`), which maintains 35 custom Go analyzers in `cmd/linters/main.go` by splitting the job across three specialized workflows ([GitHub `gh-aw` blog, Jun 26, 2026](https://github.github.com/gh-aw/blog/2026-06-26-custom-linters-sergo-linter-miner-and-lintmonster/)): **Linter Miner** proposes one analyzer PR at a time from issues and discussions; **Sergo** adversarially stress-tests each landed analyzer for false positives, false negatives, and `//nolint:` suppression gaps (filing scoped issues such as #40947 and #41163 and closing sprawling PR #40247 unmerged); and **LintMonster** consolidates backlog findings (tracking 653→660 function-length items without duplicate issues) and assigns up to three Copilot agent sessions to burn them down.

| Approach | Enforcement Cost per PR | What It Catches Best | Holdout / False-Positive Control | Main Operational Risk |
|---|---|---|---|---|
| **Cherny's Past-Bugs Prompt** (static types, lint, invariants) | Zero LLM tokens (deterministic CI) | Type mismatches, banned patterns, core domain invariants, timezone edge cases | None built-in; requires manual holdout split and alarm inspection | 300+ file mega-PRs; ratchet baselines hiding live bugs; slow browser click-bots |
| **Claude Code `/eval-builder` + `/code-review` (`REVIEW.md`)** | Ongoing LLM usage per PR and per eval (3× high-effort runs) | Semantic logic errors, missing context across diffs, review-level regressions | Built-in Recall vs. Noise tracking; automatic ~1/3 holdout at ≥20 buggy PRs | Inference cost and latency; non-determinism across identical runs |
| **GitHub `gh-aw` Loop (Linter Miner + Sergo + LintMonster)** | LLM cost only on rule authoring, adversarial testing, and cleanup PRs | Recurring language/repo idioms (`timeafterleak`, `wgdonenotdeferred`) at zero per-PR inference cost | Dedicated adversarial agent (Sergo) tests precision and suppression parity | Higher initial workflow setup; scoped one rule per PR rather than overnight sweep |

Pairing deterministic checks for repeatable invariants with targeted LLM review—and grounding agent execution in [deterministic debugging loops for AI coding agents](/tutorials/ai-coding-agent-debugging-ruby/)—keeps CI fast while reserving model inference for semantic bugs that types and AST rules cannot express.

## How to run the past-bugs CI prompt with holdout scoring

Running Cherny's prompt productively on a real brownfield repository requires four guardrails added up front: a blind holdout window of recent fixes, mandatory red-to-green verification per check, top-of-report triage for live bugs, and one-category-per-PR scoping.

Drawing directly on what succeeded and failed in the Actual Budget replication and on `/eval-builder`'s holdout design, Caparas proposed extending Cherny's original prompt with explicit evaluation and delivery constraints (note: Caparas has not yet benchmarked this extended prompt version):

```text
Look at every past bug and regression, and implement the ci checks that would have prevented them. Prefer simple checks like using types and lint rules where possible. Make sure your fixes are robust and won't quickly regress as the codebase evolves. Hill climb until you find the guardrails that would have prevented 90% of past breakages.

Before you start, set aside the bugs fixed in the last two months. Don't read them.
For every check, put the old bug back and show me the check going red, then green again.
Count only bugs that the existing checks miss. Tell me how you picked them.
When you find a bug that's still live, list it at the top with steps to reproduce it.
At the end, score your checks on the bugs you set aside.
Send the work as small pull requests, one kind of check at a time.
```

Five concrete operating rules turn an overnight experiment into mergeable CI improvements:

1. **Triage live bugs and baseline piles before debating replay scores:** Review every live defect the agent surfaced first, then audit high-severity categories inside any generated error-ratchet file (such as unhandled promises or `null`/`undefined` coercions in payment, auth, or import paths) instead of filing thousands of warnings away permanently.
2. **Enforce matched denominators on every self-report:** Require the agent to report incremental catches strictly over bugs missed by existing CI, separating core-library samples from app-wide samples so 91% and 16% numbers never get conflated.
3. **Inspect every red alarm for root-cause match:** An extra failure triggered by nearby refactoring noise is a false positive; verify the failing assertion names the replayed defect.
4. **Budget CI wall-clock time explicitly:** Keep fast type and lint rules in blocking PR checks, and move heavy fuzzers or Playwright click-bots (such as Claude Code's three five-minute jobs) to nightly schedules.
5. **Split delivery into small, single-category PRs:** Nobody can review 315 changed files in one pass; land one PR for a lint rule, one for a scoped strict-type directory, and one for core invariant tests, then run an adversarial pass (modeled on Sergo) against each new rule before enforcing it repository-wide.

## References

1. Boris Cherny, [Original past-bugs CI prompt and 30–40% overnight report on X](https://x.com/bcherny/status/2136639215517786301) (Dec 26, 2026) and [brownfield codebase quote-post](https://x.com/bcherny/status/2136982002243101156) (Dec 27, 2026).
2. JP Caparas, [Boris Cherny's past bugs prompt, tested in Codex and Claude Code](https://news.sulat.com/2026/12/28/cherny-past-bugs-prompt/), Sulat AI & Tech News (Dec 28, 2026; includes downloadable check suites, bug lists, and scoring script).
3. Vivian Cromwell, [Follow-up replication reporting 69% to 77% coverage with 18 new checks on X](https://x.com/viviancromwell/status/2136687102658220108) (Dec 26, 2026).
4. Anthropic, [Test and tune code review with `/eval-builder` — Claude Code Docs](https://code.claude.com/docs/en/eval-builder) (public beta documentation, accessed Dec 29, 2026).
5. GitHub Agentic Workflows, [Custom Linters in Practice: Sergo, Linter Miner, and LintMonster](https://github.github.com/gh-aw/blog/2026-06-26-custom-linters-sergo-linter-miner-and-lintmonster/) (Jun 26, 2026).
