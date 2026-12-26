---
layout: article-sky
article_variant: research-review
lang: en
title: "AI Coding Agent Debugging Ruby: rdbg Batch Mode, Rake Traps & Limits"
seo_title: "AI Coding Agent Debugging Ruby: rdbg Batch Mode & Rake Fix"
description: "Why an AI coding agent debugging Ruby hangs on interactive rdbg or rake test, how rdbg --batch works, Rails commands, and v1.13.3's 80-col limit."
keywords: "ai coding agent debugging ruby, ruby debugger, ruby debugger gem, ruby debugger commands, debugger ruby on rails"
tags: [coding-agents, ruby, rdbg, debugging, rails, agent-infrastructure]
categories: [ai-coding-agents]
permalink: /tutorials/ai-coding-agent-debugging-ruby/
thumbnail: "/images/ai-coding-agent-debugging-ruby/cover.png"
og_image: "/images/ai-coding-agent-debugging-ruby/cover.png"
date: 2026-12-26
last_modified_at: 2026-12-26
author_name: "AgentsPulse Editorial Team"
cover_alt: "Architecture comparison showing interactive rdbg hanging on an AI coding agent's open stdin pipe versus Ruby 4.1 rdbg --batch running startup breakpoints and logpoints without a TTY and flushing prefixed output immediately"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Coding-agent tooling & Ruby 4.1 debugger audit"
research_scope: "Ruby 4.1.0 release notes & gems/bundled_gems (v4.1.0, Dec 25, 2026) · ruby/debug PR #1230, #1225, #1231, #1257, #1267, #1268 · ruby/debug v1.12.0–v1.13.3 & master diff"
scope_note: "Audited December 26, 2026 directly against ruby/debug source code (lib/debug/local.rb, lib/debug/session.rb, exe/rdbg), PR #1230 trial logs, and the Ruby 4.1.0 release tag. Tool-call counts (6 vs. 14) come from Koichi Sasada's single-run agent trials in PR #1230, where the underlying LLM model names were not disclosed."
dek: "Ruby 4.1.0 ships rdbg --batch (bundled in debug v1.13.3 and installable back to Ruby 2.7 via debug >= 1.12.0) so an AI coding agent can inspect live Ruby state in a single shell command without hanging on stdin or editing source files—though rake test's child-process boundary and an unshipped 80-column truncation fix still trip up automated runs."
key_takeaways:
  - "Interactive rdbg breaks inside coding-agent shell tools for two mechanical reasons: an open stdin pipe hangs indefinitely at the first breakpoint, while redirected stdout buffers debugger output until exit and mixes in ANSI color escapes."
  - "rdbg --batch with --break, --catch, and log: logpoints runs startup breakpoints without reading $stdin, flushes every line immediately with a DEBUGGER (log@file:line): prefix, auto-answers confirmation prompts with defaults, and exits cleanly once -e commands drain."
  - "In Koichi Sasada's PR #1230 agent trials, an agent pointed only at rdbg --help located a bug in a plain Ruby app on its first run in 6 tool calls, whereas an agent given a failing rake test needed 14 tool calls and 3 failed attempts because rdbg -c -- rake test attached to rake instead of the child test process."
  - "Teams do not need Ruby 4.1 to adopt batch mode: debug v1.12.0 (December 16, 2026) supports Ruby (MRI) 2.7 and later, while Ruby 4.1.0 bundles debug v1.13.3."
  - "Code inspection of v1.13.3..master reveals a version gap: PR #1268's 1000-column default width for batch mode and RUBY_DEBUG_WIDTH=0 landed on December 23—two days after v1.13.3—so Ruby 4.1.0's bundled gem still clips info locals output at 80 columns without a TTY."
article_toc:
  - id: "ai-coding-agent-debugging-ruby-why-interactive-rdbg-hangs"
    label: "Why Interactive rdbg Hangs"
  - id: "ruby-debugger-batch-mode-how-rdbg---batch-works-without-a-tty"
    label: "How rdbg --batch Works"
  - id: "ruby-debugger-commands-for-ai-agents---break-log-pre-and---catch"
    label: "Commands: --break, log:, pre:, --catch"
  - id: "debugger-ruby-on-rails-and-minitest-how-to-fix-the-rake-test-child-process-trap"
    label: "Minitest, Rake & Rails Fix"
  - id: "ruby-debugger-gem-compatibility-using-rdbg---batch-on-ruby-27-through-41"
    label: "Gem Versions (Ruby 2.7–4.1)"
  - id: "rdbg-batch-mode-failure-modes-and-limitations"
    label: "5 Failure Modes & Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/claude-code-verification/"
    title: "Claude Code Verification"
    description: "How to set up checks and runtime evidence that coding agents cannot misread from exit codes alone."
  - url: "/tutorials/unhobbling-agent-harnesses/"
    title: "Unhobbling Agent Harnesses"
    description: "Harness anti-patterns, tool-call overhead, and how runtime interfaces shape agent debugging cost."
  - url: "/tutorials/coding-agent-on-windows/"
    title: "Coding Agent on Windows"
    description: "How shell and process boundaries affect coding-agent tool execution across environments."
---

An **AI coding agent debugging Ruby** runs into a deadlock the moment an interactive debugger hits a breakpoint: the agent's shell tool waits for the command to exit, while `rdbg` waits for a human to type at `(rdbg)`. Ruby 4.1.0—released December 25, 2026 with `debug` v1.13.3 bundled, and available down to Ruby 2.7 via `gem install debug` (`>= 1.12.0`)—adds `--batch`, `--break`, `--catch`, and `log:` logpoints so agents inspect live variables in a single non-interactive invocation without editing source files.

Even with batch mode, process boundaries still catch agents off guard. In `ruby/debug` author Koichi Sasada's PR #1230 trials, an agent given only `rdbg --help` found a bug in a plain Ruby app on its first run in **6 tool calls**, while another agent debugging a failing `rake test` spent **14 tool calls** across **3 failed attempts** because `rake` spawned the test in a child process and left `rdbg` attached to `rake` itself. A check of `ruby/debug`'s git history also shows a version lag: PR #1268's 1000-column output width fix landed on `master` two days after `v1.13.3` was cut for Ruby 4.1.0, leaving `info locals` clipped at 80 columns when no TTY is attached.

## AI coding agent debugging Ruby: why interactive rdbg hangs

An AI coding agent debugging Ruby hangs because `rdbg`'s default local console calls `readline` on `$stdin` at every breakpoint, while coding-agent shell tools run without a TTY and wait for process exit before returning control to the model.

Sasada documented both sides of this failure in `ruby/debug` PR #1230 ("A program started by an agent or a script has no one to type at a stop"):

- **Open-pipe `stdin` (most agent shell runners):** When the harness keeps `stdin` open as a pipe, `rdbg` blocks on `$stdin` until the shell tool hits its timeout. Sasada's minimal reproduction (`rdbg --catch RuntimeError t.rb < <(sleep 30)`) sat idle for the full 30 seconds.
- **Closed `stdin` (`EOF` / `/dev/null`):** When `stdin` is closed immediately, the console exited at the first stop with prompt noise and `Really quit? [Y/n]` in stdout before the agent could inspect anything.
- **Redirected `stdout` buffering:** Before PR #1230, redirecting output to a file or log buffer kept local-console output stuck in Ruby's output buffer until process exit and emitted raw ANSI color escape sequences. In Sasada's first agent trial prior to the flushing fix, the agent lost two steps waiting on buffered output.

Faced with hangs and broken output, coding agents typically fall back to editing source files—inserting `p` or `puts`, re-running tests, and deleting the debug statements afterward. That adds extra edit-run-revert cycles and risks leaving stray debug lines in diffs, a classic harness-friction pattern also examined in our [Unhobbling Agent Harnesses](/tutorials/unhobbling-agent-harnesses/) and [Agent Framework vs. Harness Runtime](/tutorials/agent-framework-harness-runtime-production/) audits.

## Ruby debugger batch mode: how `rdbg --batch` works without a TTY

Ruby debugger batch mode (`--batch`) replaces interactive console input in `UI_LocalConsole` with a non-blocking command queue: it never reads `$stdin`, drains any `-e` commands in order, answers confirmation prompts with defaults, flushes every line immediately, and quits automatically when no commands remain (illustrated in the header diagram above).

Reading `lib/debug/local.rb` and `lib/debug/session.rb` in `ruby/debug` shows five concrete changes that make single-shot agent execution deterministic:

1. **No `$stdin` reads (`UI_LocalConsole#readline`):** When `CONFIG[:batch]` is enabled, `readline` splits `CONFIG[:commands]` (populated from `-e`) on `;;` and newlines, shifts one command per stop, prints `(rdbg:batch) <cmd>`, and returns `'quit'` once the queue is empty.
2. **Default prompt answers (`UI_LocalConsole#ask`):** Instead of blocking on `$stdin.gets`, `ask` prints `#{prompt}(batch: default)` and returns `""`, so `Really quit? [Y/n]` immediately accepts `Y`.
3. **IRB console disabled (`Session#activate_irb_integration`):** Because IRB reads terminal input directly, batch mode returns early and rejects the `irb` command with `"IRB is not supported in batch mode."`
4. **Line-by-line flush and clean pipes (`UI_LocalConsole#puts`):** Every debugger line calls `$stdout.flush`, ANSI coloring turns off automatically whenever stdout is not a TTY, and `Errno::EPIPE` is caught so piping output into `head` stops printing without crashing the Ruby process.
5. **Startup option passing via `RUBY_DEBUG_OPT`:** `rdbg` forwards `--break` and `--catch` to the debuggee inside `RUBY_DEBUG_OPT` (modeled on `RUBYOPT`) rather than through `-e`. Splitting `-e` on `;;` would corrupt compound breakpoint actions like `do: a ;; b`, and `-e` runs at the first stop—too late to register breakpoints when `--break` skips stopping at line 1.

<p><strong>Debugging loops across models.</strong> Cutting a failing test investigation from 14 shell calls down to 6 reduces both wall-clock latency and repeated context-window replays across coding sessions. Teams testing Ruby debugging workflows across Anthropic, OpenAI, and Google coding models under a single API key can route requests through a shared gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=ai-coding-agent-debugging-ruby"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> as an option.</p>

## Ruby debugger commands for AI agents: `--break`, `log:`, `pre:`, and `--catch`

The core Ruby debugger commands for AI agents split into two single-shot patterns: stop once at a breakpoint or exception with `pre:` (or `-e`) and quit, or run to completion while streaming structured values with `log:` or `do:`.

| Pattern | Command | Execution behavior | Best use case |
|---|---|---|---|
| **Logpoint (no stop)** | `rdbg --batch --break 'lib/cart.rb:32 log: total={total}' app.rb` | Prints `DEBUGGER (log@file:line): ...` on every hit and runs to completion | Tracing loop variables without editing source files |
| **Inspect & quit (`pre:`)** | `rdbg --batch --break 'target.rb:2 pre: info locals' target.rb` | Runs to line 2, prints locals, then emits `(rdbg:batch) quit` | Snapshotting full local state at one point |
| **Non-stopping action (`do:`)** | `rdbg --batch --break 'target.rb:2 do: bt 2' target.rb` | Prints source/stop and runs `bt 2` at each hit, then continues | Collecting compact call stacks across repeated calls |
| **Exception capture (`--catch`)** | `rdbg --batch --catch 'RuntimeError pre: bt 3' target.rb` | Runs until `RuntimeError` is raised, prints 3 stack frames, then quits | Diagnosing unexpected exceptions with live frame state |
| **Queued `-e` commands** | `rdbg --batch --catch RuntimeError -e 'p x ;; bt 5' target.rb` | Executes `p x` and `bt 5` sequentially at the stop, then quits | Evaluating arbitrary expressions at an exception site |

`--break` accepts `FILE:LINE`, `Class#method`, or `Class.method`, plus `if: <expr>` guards, and both `--break` and `--catch` can be repeated on one command line. Multiple commands inside `pre:` or `do:` are separated with ` ;; `. A breakpoint placed on a method's `end` line stops on method return after the final body line executes.

Logpoints (`log:`, added in PR #1225 and prefixed in PR #1230) replace `{expr}` with each expression's `to_s` output—showing `#<Class: message>` (first line only) if evaluation raises—and prefix every emitted line with `DEBUGGER (log@<path>:<line>):`. That prefix lets an agent parse debugger telemetry cleanly out of noisy application stdout, much like structured tool output keeps token usage predictable in [Claude Code Code Mode](/tutorials/claude-code-code-mode/).

```console
$ rdbg --batch --break "target.rb:2 log: sum={sum} x={x}" target.rb
(rdbg:breakpoints) break target.rb:2 log: sum={sum} x={x}
#0  BP - Line (pending)  /path/to/app/target.rb:2 log: sum={sum} x={x}
DEBUGGER (log@/path/to/app/target.rb:2): sum=0 x=1
DEBUGGER (log@/path/to/app/target.rb:2): sum=1 x=2
DEBUGGER (log@/path/to/app/target.rb:2): sum=3 x=3
sum=6
```

Invalid startup breakpoints fail before the program runs: a bare line number (`--break 3`), a missing file, or a file path missing its line number (`--break foo.rb`, fixed in PR #1257 and included in `v1.13.3`) exits immediately with status `1` instead of letting the target script run uninstrumented.

## Debugger Ruby on Rails and Minitest: how to fix the rake test child-process trap

To use the debugger on Ruby on Rails or Minitest without missing breakpoints, run the test file directly under `rdbg` (or invoke `bin/rails test`) rather than wrapping `rake test`, because `rake test` spawns tests in a separate child process that `rdbg -c` never attaches to.

<img src="/images/ai-coding-agent-debugging-ruby/rake-child-process-trap.png" alt="Process attachment diagram comparing rdbg -c -- rake test attaching to the parent rake process while tests run unattached in a child ruby process (14 tool calls across 3 failed attempts) versus running the test file or bin/rails test directly under rdbg --batch (6 tool calls on the first run)" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Why `rdbg -c -- rake test` leaves breakpoints `(pending)` and triples agent tool calls compared with direct test-file invocation. Based on `ruby/debug` PR #1230 ("Tried") and README Batch mode docs (Koichi Sasada, Dec 2026).*

Sasada's PR #1230 trial notes illustrate how fast a hidden process boundary multiplies agent effort (these are single-run author trials with undisclosed model names):

- **Direct Ruby app (6 tool calls):** Told only to use `rdbg` and read `rdbg --help`, an agent with no TTY ran `rdbg --batch --break "lib/cart.rb:32 log: ..."` and isolated the bug on its first execution.
- **Failing `rake test` (14 tool calls, 3 failed attempts):** A separate agent hit three walls in sequence before switching to direct file execution:
  1. `rdbg -c -- rake test` attached only to `rake`; the breakpoints stayed `(pending)` and emitted zero debugger lines while the child process ran the tests.
  2. `RUBYOPT=-rdebug ... bundle exec rake test` crashed with `Gem::LoadError`, because `bundle` loaded the default `debug` gem before Bundler activated the version pinned in the `Gemfile`.
  3. `rdbg -c -- bundle exec rake test` hit `NoMethodError` in `start.rb` (Sasada notes this third error occurred only with a local `path:` `debug` entry in the `Gemfile`, not with the released gem).

The working commands documented in `ruby/debug`'s README and `rdbg --help` bypass the Rake child-process boundary directly:

```shell
# Plain Ruby / Minitest: run the test file directly inside rdbg
bundle exec rdbg --batch \
  --break 'lib/foo.rb:10 log: x={x}' \
  -- -Ilib -Itest test/foo_test.rb

# Ruby on Rails: bin/rails test runs in its own process (and forked parallel workers)
bundle exec rdbg --batch \
  --break 'app/models/foo.rb:10 log: x={x}' \
  -- bin/rails test test/models/foo_test.rb

# Without rdbg (for test suites that load debug themselves via -rdebug or require "debug")
RUBY_DEBUG_OPT="--batch --break 'lib/foo.rb:10 log: x={x}'" bundle exec rake test
```

Sasada verified the `bin/rails test` command on a `rails new --minimal` Rails 8.1.4.1 application, including parallel workers forked from the test process. Putting these two commands—plus a one-line instruction to check `rdbg --help`, as the Ruby 4.1.0 release post recommends—directly into `AGENTS.md` or `CLAUDE.md` prevents an agent from repeating the same three Rake misses on every test failure. For a broader look at how shell and process layers trip up coding agents on other platforms, see [Coding Agent on Windows](/tutorials/coding-agent-on-windows/) and [Pi Harness v2 to Pi Durable](/tutorials/pi-agent-harness-v2-crash-recovery/).

## Ruby debugger gem compatibility: using `rdbg --batch` on Ruby 2.7 through 4.1

You do not need to upgrade to Ruby 4.1 to use `rdbg --batch`: the `ruby/debug` gem supports Ruby (MRI) 2.7 and later, and batch mode shipped in `debug` v1.12.0 on December 16, 2026—nine days before Ruby 4.1.0 bundled v1.13.3.

| Version | Release date | What changed for AI coding agents |
|---|---|---|
| `debug` v1.12.0 | Dec 16, 2026 | Added `--batch`, `--break`, `--catch`, `RUBY_DEBUG_OPT`, `log:` logpoints, stdout flush, non-TTY color suppression, and fail-fast exit 1 on invalid startup breakpoints (PR #1225, #1230, #1231) |
| `debug` v1.13.0 | Dec 19, 2026 | Redesigned thread control around a single session thread verified with TLA+ models to remove multi-thread stop deadlocks; added Ruby completion and multi-line input |
| `debug` v1.13.3 (Ruby 4.1.0) | Dec 21 / Dec 25, 2026 | Bundled in Ruby 4.1.0 (`gems/bundled_gems`); includes PR #1257 (fail fast on `--break foo.rb` missing a line number) and PR #1262 (separate `-e` from `RUBY_DEBUG_COMMANDS`) |
| `ruby/debug` `master` | Dec 23–25, 2026 | Added `--config NAME=VALUE` (PR #1267) and `width` setting defaulting batch mode to **1000 columns** with `RUBY_DEBUG_WIDTH=0` unlimited (PR #1268); **not yet in Ruby 4.1.0's bundled v1.13.3** |

On Ruby 2.7 through 4.0, pin the gem in your `Gemfile` (the `>= 1.0.0` floor matters because versions below `1.0.0` belong to an older, unrelated gem) and run `bundle exec rdbg`:

```ruby
# Gemfile (development/test group)
gem "debug", ">= 1.13.3"
```

## rdbg batch mode failure modes and limitations

Five operational limits still cause silent errors when an AI coding agent uses `rdbg --batch` in automated runs, starting with exit-status false positives and the 80-column truncation gap in `debug` v1.13.3.

1. **Exit code `0` does not confirm the breakpoint fired.** When batch mode runs `quit` at a stop, Ruby exits via `exit` and runs `at_exit` handlers: a plain script exits `0` even if it quit on the first hit before reaching the failing branch, while a Minitest file exits `1`. If the program runs to completion without hitting a `(pending)` breakpoint, it also returns the script's own status. Agents should parse `DEBUGGER (log@...)` or `(rdbg:break)` output directly rather than treating exit status `0` as proof—the same verification discipline covered in [Claude Code Verification](/tutorials/claude-code-verification/).
2. **`info locals` clips at 80 columns in Ruby 4.1.0 (`debug` v1.13.3).** Without a TTY, `ruby/debug` falls back to an 80-column console width, truncating structs and arrays with `...` and forcing extra agent turns. Comparing `v1.13.3...master` shows PR #1268 (1000-column batch default and `RUBY_DEBUG_WIDTH=0`) and PR #1267 (`--config NAME=VALUE`) merged on December 23—two days after `v1.13.3` was cut for Ruby 4.1.0. Until the next gem release ships, instruct agents to use `p <var>` instead of `info locals` whenever a value is cut off, or track `master` in development.
3. **Rails `require "debug/prelude"` delays debugger activation.** Rails Gemfiles often load `debug/prelude`, which defers loading `ruby/debug` until the first `debugger` or `binding.break` call. Any `--break` passed via `RUBY_DEBUG_OPT` targeting code executed earlier will never fire, and `--batch` without `-e` quits immediately at that first `debugger`. Launch tests through `bundle exec rdbg --batch ... -- bin/rails test` or load `debug` explicitly (`ruby -rdebug`) when setting startup breakpoints.
4. **One-line blocks fire once at line entry before block parameters exist, then once per iteration.** On a line such as `3.times { |i| foo(i) }`, `rdbg` hits once when the line begins—before `i` is defined—and then once each time the block executes (PR #1238). A `log: i={i}` breakpoint prints a `NameError` on that initial hit before logging `0`, `1`, and `2`; agents should expect that first line or place the breakpoint inside a multi-line block.
5. **Local console only—remote attach and `-O` reject batch mode.** With a remote console (`rdbg -O`, `require "debug/open"`, or `RUBY_DEBUG_OPEN`), `--batch` and `RUBY_DEBUG_BATCH` are ignored with a warning. Passing `--break`, `--catch`, or `--batch` to `rdbg -A` (`--attach`) aborts immediately with an argument error (`exe/rdbg`).

For Ruby repositories using Claude Code, Codex, or other shell-driven agents, the practical setup takes three lines in your project instructions: require `debug >= 1.13.3`, tell the agent to inspect `rdbg --help`, and pin the exact `bundle exec rdbg --batch` invocation for your test runner (`-Ilib -Itest` or `bin/rails test`) so it never wastes turns attaching to `rake`. Explore related tooling audits in our [AI Coding Agents](/tutorials/category/ai-coding-agents/) archive or browse the latest runtime benchmarks on [AgentsPulse](/).

## References

- [Ruby 4.1.0 Released — Ruby Programming Language (Dec 25, 2026)](https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/)
- [ruby/debug PR #1230: Add `--break`, `--catch` and `--batch`, to debug with no one at the console (Koichi Sasada, Dec 16, 2026)](https://github.com/ruby/debug/pull/1230)
- [ruby/debug README: Batch mode (especially for AI agents)](https://github.com/ruby/debug/blob/master/README.md#batch-mode-especially-for-ai-agents)
- [ruby/debug v1.12.0 Release Notes (Dec 16, 2026)](https://github.com/ruby/debug/releases/tag/v1.12.0)
- [ruby/debug PR #1268: Add the width configuration; batch mode fits the output in 1000 columns (Dec 23, 2026)](https://github.com/ruby/debug/pull/1268)
