---
layout: article-sky
article_variant: research-review
lang: en
title: "DeepSeek V4.1 Flash 1214 Benchmarks: 1214 vs 1017, 8K Token Cliff, and Computer Use"
seo_title: "DeepSeek V4.1 Flash 1214 Benchmarks: 1214 vs 1017 & Setup"
description: "DeepSeek V4.1 Flash 1214 benchmarks: 1214 vs 1017 gains, independent 320-trial desktop tests, the 8K token cliff, 510 GB specs, and Computer Use setup."
keywords: "deepseek v4.1 flash 1214 benchmarks, deepseek 1214 vs 1017, deepseek 1214 benchmark, deepseek v4.1 flash 1214 size, deepseek computer use"
tags: [deepseek, model-releases, benchmarks, computer-use, coding-agents]
categories: [frontier-research]
permalink: /tutorials/deepseek-v4-1-flash-1214-benchmarks/
thumbnail: "/images/deepseek-v4-1-flash-1214-benchmarks/cover.jpg"
og_image: "/images/deepseek-v4-1-flash-1214-benchmarks/cover.jpg"
date: 2026-12-15
last_modified_at: 2026-12-15
author_name: "AgentsPulse Editorial Team"
cover_alt: "Editorial architectural glass illustration of a luminous cobalt core splitting into four parallel blue light ribbons linking a desktop workspace, terminal window, code diff pane, and crystalline whale fin"
cover_width: 1200
cover_height: 675
zoomable_images: true
review_eyebrow: "Benchmark review"
research_scope: "DeepSeek-V4.1-Flash-1214 Hugging Face model card, config.json, inference README and API metadata · DeepSeek December 14 release post (news261214) and API pricing rate card · DeepSeek Harness computer-use subsystem documentation · Cloudflare Workers AI December 14 changelog and model docs · Kingy Labs 320-trial dated 1214 vs 1017 study and 316-submission coding tests (December 14, 2026) · Hacker News developer feedback, all verified December 15, 2026"
scope_note: "Official 6-model tables and Pareto curves are DeepSeek self-reported figures evaluated in the Claude Code harness. Independent pass rates, latencies, and per-pass costs come from Kingy Labs' December 14 OpenRouter trials (Relace FP4 for Flash checkpoints) and are attributed wherever cited. We did not run paid API evaluations ourselves. Cover: AgentsPulse; charts: DeepSeek-AI and Kingy.ai."
dek: "DeepSeek replaced the model behind deepseek-flash on December 14, 2026 with MIT-licensed DeepSeek-V4.1-Flash-1214 at the same API price. Official benchmarks jump 8 to 35 points over October's 1017 checkpoint, while independent 320-trial tests expose an 8,192-token reasoning cliff, slower screenshot-only desktop loops, and a 12x cost advantage once output budgets open to 32K."
key_takeaways:
  - "DeepSeek reports large gains over V4.1-Flash-1017 on the same 552B MoE + 196B Engram architecture: Terminal-Bench 4.1 rises from 39.2 to 61.1 (+21.9), Terminal-Bench Science 0.1 from 11.3 to 46.5 (+35.2), SWE-sweep from 4.9 to 13.1 (+8.2), OSWorld V2.1 offline from 74.9 to 83.3 (+8.4), and THU-ResearchMath from 42.7 to 65.7 (+23.0)."
  - "In Kingy Labs' independent 320-trial dated comparison on Relace FP4, Flash 1214 passed more simulated desktop tasks (20/24 vs 17/24) and parallel tool jobs (21/24 vs 17/24), yet ran 5x slower on shared desktop passes (61.3 s vs 12.2 s), made more than twice as many calls (264 vs 124), and logged two silent false finishes."
  - "Capping completion tokens at 8,192 breaks Flash 1214 on medium reasoning: it failed 0/12 JavaScript tasks (11 empty replies) because reasoning exhausted the cap. Raising the ceiling to 32,768 flipped it to 6/6 for $0.033 total and 59/60 on 12 fresh problems at $0.00258 per pass—about one-twelfth of GPT-6.3 Astra's $0.03054."
  - "The MIT checkpoint spans 48 SafeTensors files totaling 510.3 GB (763.2B stored tensor entries across FP8 weights and FP4 experts), activating 8B parameters in prefill and 16B in decode; vLLM requires at least 614 GB VRAM (such as one 8x H200 node)."
  - "DeepSeek's direct API pricing stays at $0.15/$0.60 off-peak and $0.30/$1.20 peak per million tokens under deepseek-flash; Cloudflare Workers AI already serves 1214 at $0.30/$1.20 and will auto-alias 1017 to 1214 on December 28, 2026."
article_toc:
  - id: "deepseek-1214-vs-1017"
    label: "1214 vs 1017 Benchmarks"
  - id: "deepseek-1214-vs-rivals"
    label: "vs Astra, Opus 5.5 & Neon"
  - id: "deepseek-v4-1-flash-1214-size"
    label: "Size, VRAM & Self-Hosting"
  - id: "deepseek-1214-pricing-migration"
    label: "Pricing & Migration"
  - id: "deepseek-computer-use"
    label: "Computer Use Setup"
  - id: "deepseek-1214-rsi-kernels"
    label: "RSI & Ascend Kernels"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/gpt-6-3-astra-cost/"
    title: "GPT-6.3 Astra Cost per Task"
    description: "Per-task reasoning cost and caching breakdown for OpenAI's $8/$40 flagship."
  - url: "/tutorials/kimi-k3-1-pro/"
    title: "Kimi K3.1 Pro Benchmarks & Pricing"
    description: "Moonshot's 2.8T open-weight rival that leads 1214 on Terminal-Bench 4.1."
  - url: "/tutorials/deepseek-harness-and-cordis-why-everything-is-a-plugin/"
    title: "DeepSeek Harness Architecture"
    description: "How Cordis plugins and profiles underpin DeepSeek's Computer Use runtime."
---

**DeepSeek V4.1 Flash 1214 benchmarks** show a sharp split between vendor long-horizon scores and day-one independent stress tests. Released on December 14, 2026 under the MIT License, **DeepSeek-V4.1-Flash-1214** replaces October's 1017 checkpoint behind the live `deepseek-flash` API alias at unchanged rates ($0.15/$0.60 per million tokens off-peak, $0.30/$1.20 peak). On DeepSeek's model card, the update pushes Terminal-Bench 4.1 from 39.2 to 61.1 and SWE-sweep from 4.9 to 13.1 while keeping total output length comparable through parallel tool calling.

Independent testing published the same day by [Kingy Labs](https://kingy.ai/blog/deepseek-v4-1-flash-1214-benchmarks/) fills in the operational caveats that the release post omits. Across 320 paired trials comparing pinned 1214 and 1017 endpoints on OpenRouter, 1214 solved more simulated desktop and parallel-lookup jobs, yet ran five times slower on shared screenshot-only desktop passes (61.3 s vs 12.2 s) and produced two silent side-effect errors. Even more consequential for existing `deepseek-flash` integrations: leaving `max_tokens` at 8,192 caused Flash 1214 to fail all 12 coding runs with mostly empty responses, whereas raising the ceiling to 32,768 flipped it to 6/6 for 3.3 cents total.

## DeepSeek 1214 vs 1017: official benchmarks and independent tests {#deepseek-1214-vs-1017}

Between October's 1017 build and December's 1214 release, DeepSeek reports gains of +8.2 to +35.2 percentage points across all five public benchmark rows on the same Causal Encoder-Decoder MoE architecture, while independent testing confirms higher task completion alongside higher turn counts on GUI loops.

### Official 1214 vs 1017 benchmark scores and Pareto wall-clock time

DeepSeek evaluated Flash 1214's coding-agent benchmarks inside the Claude Code harness and published the five-row comparison on its [Hugging Face model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214). The largest jump lands on Terminal-Bench Science 0.1 (+35.2 points), followed by THU-ResearchMath (+23.0) and Terminal-Bench 4.1 (+21.9).

| Benchmark | Flash 1214 | Flash 1017 | Delta | MiniMax M4 | Kimi K3.1 Pro | GPT-6.2 Sol | Claude Opus 5.5 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Terminal-Bench 4.1 | **61.1** | 39.2 | +21.9 | 56.6 | 68.2 | 61.5 | 66.4 |
| Terminal-Bench Science 0.1 | **46.5** | 11.3 | +35.2 | 42.9 | 38.1 | 67.1 | 63.3 |
| SWE-sweep | **13.1** | 4.9 | +8.2 | 3.9 | 2.9 | 11.6 | 10.1 |
| OSWorld V2.1 | **83.3\*** | 74.9\* | +8.4 | 80.0 | 79.6 | 75.5\* | 87.2\* |
| THU-ResearchMath | **65.7** | 42.7 | +23.0 | 44.3 | 53.9 | 86.2 | 81.3 |

*Source: [DeepSeek-V4.1-Flash-1214 Hugging Face model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) (read December 15, 2026). All scores are vendor-reported. Coding-agent scores for 1214 used the Claude Code harness; OSWorld V2.1 scores marked with `*` were evaluated on the 82-task official offline subset, while unmarked MiniMax M4 and Kimi K3.1 Pro rows are cited from those labs' own reports. THU-ResearchMath is a private 65-problem Tsinghua University set.*

Two details in the table warrant close reading before drawing conclusions across vendors. First, watch version drift when comparing older October blog posts: DeepSeek's model card sets 1017's Terminal-Bench 4.1 baseline at 39.2 (its X launch graphic printed 38.9), whereas October's original announcement quoted 42.3 on Terminal-Bench 4.0. Second, DeepSeek's own table shows that 1214 leads all six listed models on SWE-sweep (13.1 vs Opus 5.5's 10.1) while still trailing [Kimi K3.1 Pro](/tutorials/kimi-k3-1-pro/) on Terminal-Bench 4.1 (68.2) and trailing GPT-6.2 Sol and Claude Opus 5.5 by 16 to 21 points on Terminal-Bench Science 0.1 and THU-ResearchMath.

DeepSeek attributes the speed improvement to **parallel tool calling**: instead of emitting one tool request and idling for the response, 1214 batches independent tool invocations into a single turn while keeping total output token volume close to 1017. In DeepSeek's published Pareto plot, Low-effort Flash 1214 on DeepSWE v1.1 sits near 80.5% Pass@1 in roughly 0.24 hours—matching Max-effort 1017's Pass@1 in less than a third of 1017's ~0.79-hour wall-clock time. On Terminal-Bench 4.1 at Max effort, plotted end-to-end time drops from roughly 1.46 hours on 1017 to roughly 0.97 hours on 1214.

<img src="/images/deepseek-v4-1-flash-1214-benchmarks/deepseek-1214-pareto-frontier.webp" alt="DeepSeek official Pareto frontier plots comparing DeepSeek-V4.1-Flash-1214 and DeepSeek-V4.1-Flash-1017 Pass@1 against end-to-end wall-clock hours on DeepSWE v1.1 and Terminal-Bench 4.1 across Low, High, and Max effort" width="1600" height="673" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Official Pass@1 versus end-to-end task wall-clock time across Low, High, and Max reasoning effort on DeepSWE v1.1 (left) and Terminal-Bench 4.1 (right). Values read from the chart are approximate. Source: [DeepSeek-AI Hugging Face model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214).*

### Independent 320-trial desktop and parallel tool tests

Kingy Labs ran 320 paired trials (319 graded, one unbilled upstream drop) on December 14, 2026 comparing pinned `1214` and `1017` models hosted on the same OpenRouter provider (Relace FP4, fallback disabled). The results nuance both of DeepSeek's headline claims:

| Independent test (Kingy Labs, Relace FP4 via OpenRouter) | Flash 1214 | Flash 1017 | Key operational takeaway |
|---|---:|---:|---|
| Simulated desktop office tasks (8 tasks × 3 attempts, 1280×800 screenshots only) | **20 / 24** | 17 / 24 | 1214 solved 3 more jobs, mainly spreadsheet formulas, exports, and expense drafts |
| Desktop median time on 13 shared passes | 61.3 s | **12.2 s** | 1017 finished first on 12 of 13 matched pairs; 1214 made 264 calls vs 124 |
| Desktop cost per passing job (incl. failures) | $0.00884 | **$0.00134** | 6.6× higher on Relace FP4 (combines 2.1× more calls and Relace's higher 1214 rate) |
| Parallel tool lookups (4 concurrent workers, 24 attempts) | **21 / 24** | 17 / 24 | Median time on 16 shared passes nearly tied: 6.67 s vs 6.97 s |
| Serial tool lookups (1 worker, 24 attempts) | **23 / 24** | 21 / 24 | Shared-pass speed split evenly (10 faster for 1214, 11 for 1017) |
| 300-invoice reconciliation (no tools, 32,768 max tokens) | 7 / 20 | 7 / 19\* | At 16,000 tokens, 38 of 40 attempts across both versions exhausted output |
| Clean visual reading (12 charts/tables/calendars × 4) | 48 / 48 | 48 / 48 | Both aced clean layouts at full and half resolution ($0.00520 vs $0.00240) |

*Source: [Kingy Labs December 14 benchmark study](https://kingy.ai/blog/deepseek-v4-1-flash-1214-benchmarks/). Relace FP4 billed uncached tokens at $0.08/$0.10 per 1M for 1017 and $0.10/$0.40 for 1214, which differs from DeepSeek's direct API rate card. \*One 1017 invoice request stopped upstream without charge and was excluded. After Holm correction across the four main task groups, Kingy notes none of the pass-rate gaps reached statistical significance at n=8 tasks per group.*

Three engineering lessons stand out from those raw transcripts:

1. **Screenshot-only GUI accuracy needs post-action state verification.** Kingy graded desktop runs by reloading saved state and failing any unintended mutation. That rule caught two silent false finishes on 1214: when told to move only the December 22 standup from 9 a.m. to 2 p.m., 1214 reported success after also shifting the December 29 meeting; in another task, it filed a draft next to the approved document. Checking only a final screenshot would have missed both bugs.
2. **Parallel tool calls speed up fan-out queries, not dependency chains.** Replaying successful lookup traces with four workers cut median simulated wait time from 10.50 s to 3.25 s on six independent-lookup tasks for both versions, whereas two chained-lookup tasks saved zero seconds. In addition, when one job required 10 records under an eight-call-per-turn cap, both checkpoints occasionally exceeded the limit in turn one (costing 1017 five attempts and 1214 two).
3. **Early developer feedback aligns with multi-hour coding gains.** On [Hacker News](https://news.ycombinator.com/item?id=50890044) (171 points, 64 comments on December 14–15), practitioners running OpenCode and Three.js/Blender workflows reported fewer stalled tool loops and cleaner recovery on long-running prompts than on 1017, while skeptical commenters stressed that short anecdotal sessions cannot replace controlled long-horizon timings.

<p><strong>Evaluating 1214 beside frontier rivals before switching production traffic.</strong> Because DeepSeek's direct <code>deepseek-flash</code> alias already routes to 1214 while third-party hosts differ in both quantization and price, teams running regression suites across <code>deepseek-flash</code>, Claude, GPT, and Gemini often prefer one billing endpoint rather than separate vendor accounts; a shared gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=deepseek-v4-1-flash-1214-benchmarks"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a>, which lists <code>deepseek-flash</code> in its public catalog, is one option.</p>

## DeepSeek 1214 benchmark results against GPT-6.3 Astra, Claude Opus 5.5, and Gemini 4 Neon {#deepseek-1214-vs-rivals}

Against proprietary frontier models, **DeepSeek 1214 benchmark** performance depends heavily on giving the model enough completion budget for its reasoning trace: at 8,192 tokens Flash 1214 scores zero on hard JavaScript problems, while at 32,768 tokens it matches GPT-6.3 Astra and Gemini 4 Neon at roughly one-twelfth to one-fifty-eighth of their cost per pass.

### The 8,192-token coding cliff and cost per passing submission

Kingy Labs tested Flash 1214 (Relace FP4) head-to-head against GPT-6.3 Astra (OpenAI), Claude Opus 5.5 (Anthropic), and Gemini 4 Neon (Google AI Studio) on six self-contained JavaScript algorithms backed by 671 hidden test cases under medium reasoning, with reasoning tokens counted against the completion limit.

| Model (OpenRouter host, medium reasoning) | 8,192 cap (2 tries × 6) | 32,768 cap (1 try × 6) | Total cost at 32,768 | 12 fresh tasks × 5 (32,768 cap) | Cost per passing submission | Median latency (12 fresh tasks) |
|---|---:|---:|---:|---:|---:|---:|
| **DeepSeek V4.1 Flash 1214** (Relace FP4) | 0 / 12 | **6 / 6** | **$0.0330** | 59 / 60 | **$0.00258** | 16.1 s |
| **GPT-6.3 Astra** (OpenAI) | **12 / 12** | **6 / 6** | $0.3061 | **60 / 60** | $0.03054 | **8.9 s** |
| **Claude Opus 5.5** (Anthropic) | 10 / 12 | 5 / 6 | $0.4642 | **60 / 60** | $0.03934 | 14.0 s |
| **Gemini 4 Neon** (Google AI Studio) | 0 / 12 | **6 / 6** | $1.6335 | **60 / 60** | $0.14970 | 58.5 s |

*Source: [Kingy Labs December 14 coding evaluation](https://kingy.ai/blog/deepseek-v4-1-flash-1214-benchmarks/), offline JavaScriptCore grading on macOS (12 s CPU, 512 MiB memory limit), no tools or retries. Cost per pass divides each model's full OpenRouter bill across all 60 submissions by passing count.*

On one island-tracking task at the 8,192-token cap, Flash 1214 burned 7,540 tokens on internal reasoning and ran out of room mid-loop with 652 tokens left for code; 11 of its 12 replies at 8K emitted zero visible code, mirroring [Gemini 4 Neon's](/tutorials/gemini-4-neon-benchmarks/) verbose reasoning behavior (all 12 replies empty). That failure mode matches DeepSeek's own Hugging Face recommendation to set **`max_tokens` to at least 256K** on long agent runs. Once Kingy raised the cap to 32,768 tokens—and separately ran a 60,000-node dynamic calculator stress problem at an 18,432-token cap where Flash ($0.0056), Astra ($0.0963), and Opus ($0.0919) passed while Neon ($0.2782) truncated—Flash 1214 delivered frontier-level pass rates (59/60 across 12 fresh tasks, with one calendar-capacity edge miss on attempt five) for roughly 1/12th of [GPT-6.3 Astra's per-pass spend](/tutorials/gpt-6-3-astra-cost/) and 1/15th of [Claude Opus 5.5's](/tutorials/claude-opus-5-5-pricing/).

<img src="/images/deepseek-v4-1-flash-1214-benchmarks/deepseek-1214-token-budget-cliff.webp" alt="Kingy.ai coding benchmark chart showing DeepSeek 1214 and Gemini 4 Neon scoring 0/12 at 8,192 tokens before jumping to 6/6 at 32,768 tokens, with DeepSeek costing $0.033 vs $0.306 for GPT-6.3 Astra, $0.464 for Claude Opus 5.5, and $1.633 for Gemini 4 Neon" width="1600" height="772" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Pass counts and total OpenRouter charges across six JavaScript coding tasks (671 hidden cases) at 8,192 versus 32,768 completion tokens (reasoning included). Source: [Kingy.ai](https://kingy.ai/blog/deepseek-v4-1-flash-1214-benchmarks/), December 14, 2026.*

### Why harness choice swings SWE-sweep by 26 points

Community threads on r/LocalLLaMA and X quickly lined up Flash 1214's 61.1 on Terminal-Bench 4.1 next to Gemini 4 Neon's 61.2% from OpenAI's GPT-6.3 Astra release table. That comparison mixes separate evaluation harnesses. As Kingy Labs notes from Google's own Gemini 4 Neon model card, Neon scores **39.0%** on SWE-sweep under Google's provider harness and **12.8%** under Mini-SWE—a **26.2-point swing** from the harness alone—while Claude Opus 5.5 moves from 10.1% to 3.6% across the same two columns. DeepSeek ran 1214's coding numbers inside Claude Code and has not yet been independently scored on Artificial Analysis's standardized suite. Treat Flash 1214's 13.1 on SWE-sweep and 61.1 on Terminal-Bench 4.1 as Claude-Code-harness measurements; cross-harness comparisons with Astra, Fable 5.2, or Neon require running all models inside the same harness.

## DeepSeek V4.1 Flash 1214 size, VRAM, and self-hosting specs {#deepseek-v4-1-flash-1214-size}

**DeepSeek V4.1 Flash 1214 size** is **510.3 GB across 48 SafeTensors shards** (510,296,712,944 bytes), with **763.2 billion** stored tensor entries on Hugging Face and a minimum vLLM serving footprint of **614 GB VRAM**, putting self-hosting in the range of a single 8×H200 server node.

The apparent mismatch between "552B" and "763B" across announcements comes from counting different subsystems inside `config.json` and the Hugging Face SafeTensors manifest:

| Specification | DeepSeek-V4.1-Flash-1214 value | Source / detail |
|---|---|---|
| Architecture | Multimodal Causal Encoder-Decoder MoE (`DeepseekV41ForCausalLM`) | 40 text layers (20 encoder + 20 decoder), 32-layer vision encoder (`max_image_tokens: 1024`) |
| Parameter breakdown | 552B MoE backbone + 196B Engram memory = **763.2B** stored tensor entries | HF API manifest: 557.2B I8, 204.0B F8_E4M3, 1.98B BF16, 42.3M F32 |
| Active parameters | **8B** in prefill / **16B** in decode | Asymmetric split keeps long-input agent turns cheap |
| Expert layout | 384 routed experts + 1 shared expert, 6 routed per token | `scoring_func: sqrtsoftplus`, `routed_scaling_factor: 1.5` |
| Engram memory | Sparse n-gram lookup tables at layers 1 and 14 (`max_ngram_size: 4`) | 16M vocab table; complements dense/MoE weights |
| Quantization & KV cache | Native FP8 (`weight_block_size: [32, 32]`, `ue8m0`) with FP4 experts | Compressed FP4 global KV cache (~890 bytes/token per MarkTechPost) |
| Context & output limits | **1,048,576** context (`YaRN` 16× from 65,536); 384K max output on direct API | Recommended sampling: `temperature=1.0`, `top_p=1.0`, `max_tokens >= 256K` |
| Disk & minimum VRAM | **510.3 GB** (48 shards); **614 GB VRAM** minimum on vLLM | Reference `inference/convert.py` defaults to `--model-parallel 8 --expert-dtype fp4` |
| License | **MIT** (weights and repository) | Permissive commercial & derivative use |

Compared with open-weight peers on the same benchmark table, Flash 1214 is markedly lighter to host: [Kimi K3.1 Pro](/tutorials/kimi-k3-1-pro/) ships at 2.8T total / 104B active parameters under Moonshot's custom license, and [MiniMax M4](/tutorials/minimax-m4-benchmark/) spans 2.74T total / 66B active parameters.

For custom serving stacks, DeepSeek warns in its model card that the repository's `encoding/encoding.py` reference implementation is **authoritative over `chat_template.jinja`** whenever the two disagree. For production servers handling multi-turn thinking, parallel tool calls, and interleaved images across Messages, Chat Completions, and Responses APIs, DeepSeek also released `deepseek-recipe`—a Rust library with Python bindings that handles prompt encoding and streaming response parsing while leaving model inference and HTTP transport to the caller.

```bash
# Convert Hugging Face weights for the minimal 8-rank reference runner
python convert.py \
  --hf-ckpt-path /path/to/DeepSeek-V4.1-Flash-1214 \
  --save-path /path/to/DeepSeek-V4.1-Flash-TP8 \
  --model-parallel 8 \
  --expert-dtype fp4 \
  --tokenizer-path /path/to/DeepSeek-V4.1-Flash-1214
```

## DeepSeek V4.1 Flash 1214 API pricing and Cloudflare Workers AI migration {#deepseek-1214-pricing-migration}

DeepSeek kept direct API pricing for Flash 1214 identical to 1017—**$0.15 input / $0.003 cached input / $0.60 output** per million tokens off-peak, doubling at peak—and cut over `deepseek-flash` automatically on December 14, 2026, while **Cloudflare Workers AI** already hosts `@cf/deepseek-ai/deepseek-v4.1-flash-1214` and will alias `1017` to `1214` on **December 28, 2026**.

| Provider / endpoint | Uncached input (per 1M) | Cached input (per 1M) | Output (per 1M) | Cutover & limits |
|---|---:|---:|---:|---|
| **DeepSeek Direct API (off-peak)** (`deepseek-flash`) | **$0.15** | **$0.003** | **$0.60** | Live on 1214 Dec 14; 1M context, 384K max output, 2,500 concurrency |
| **DeepSeek Direct API (peak)** (`deepseek-flash`) | $0.30 | $0.006 | $1.20 | Peak = 01:00–04:00 & 06:00–10:00 UTC Mon–Fri (excl. CN holidays) |
| **Cloudflare Workers AI** (`@cf/deepseek-ai/deepseek-v4.1-flash-1214`) | $0.30 | $0.006 | $1.20 | Live Dec 14; auto-aliases `1017` on **Dec 28, 2026**; 20 RPM (50 RPM AI Gateway), ZDR |
| **OpenRouter — Relace FP4** (measured Dec 14) | $0.10 | — | $0.40 | Third-party FP4 host; rates vary by provider and differ from 1017 ($0.08/$0.10) |

Holding token counts fixed across 100 agent jobs of 10,000 uncached input and 2,000 output tokens each (1M input + 200K output total), Kingy Labs' rate-card arithmetic puts DeepSeek Direct off-peak at **$0.27** ($0.1377 at 90% cache hit), Direct peak at **$0.54**, MiniMax M4 at **$1.42**, GPT-6.2 Sol at **$4.00**, and Claude Opus 5.5 at **$8.00**. Those numbers hold token count constant; as the desktop test proved, an agent that takes twice as many turns can erase a lower per-token rate unless turn budgets and verification loops are bounded.

Three migration checks belong in every production rollout before December 28:

1. **Audit legacy aliases.** On DeepSeek's direct API, `deepseek-flash`, `deepseek-v4-flash`, and `deepseek-v4-flash-vision-exp` all already hit 1214 (and server-side [DeepSeek Web Search API](/tutorials/deepseek-web-search-api/) tool calls continue without separate per-call search fees since November 18, 2026). On Cloudflare Workers AI, pin `@cf/deepseek-ai/deepseek-v4.1-flash-1214` now and rerun evals before `1017` silently flips on December 28.
2. **Raise `max_tokens` above 32,768 (or ≥256K for long agents).** Leaving an old 4K or 8K completion cap in place risks 100% empty-code failures under thinking mode.
3. **Set `reasoning_effort` explicitly.** On Cloudflare Workers AI, reasoning defaults to `high` and accepts `none`, `low`, `high`, or `max`. Match effort to the task rather than running `max` on every short lookup.

```bash
curl https://api.deepseek.com/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${DEEPSEEK_API_KEY}" \
  -d '{
    "model": "deepseek-flash",
    "messages": [
      {"role": "user", "content": "Audit the failing tests in parallel and report root causes."}
    ],
    "thinking": {"type": "enabled"},
    "reasoning_effort": "high",
    "max_tokens": 32768
  }'
```

## DeepSeek Computer Use setup, permissions, and safety limits {#deepseek-computer-use}

**DeepSeek Computer Use** is officially supported starting with the **1214 checkpoint** (DeepSeek's guide advises against 1017 and V4-Pro for desktop control), runs **disabled by default** inside DeepSeek Harness on macOS and Windows, and exposes a standalone MCP server (`dsh --profile cua-mcp`) for Claude Code and Codex.

Inside [DeepSeek Harness's Cordis plugin runtime](/tutorials/deepseek-harness-and-cordis-why-everything-is-a-plugin/), the `dsh-computer-use` registry mounts exactly one desktop provider per deployment:

- **Native macOS CUA:** Swift helper built on macOS Accessibility; requires the user to grant explicit **Accessibility** and **Screen Recording** permissions in System Settings.
- **Native Windows CUA:** .NET helper built on Windows UI Automation; reports desktop lock, capture availability, and elevation status.
- **Experimental Cua Driver providers:** `computer-use-cua-driver-mcp` and `computer-use-cua-driver-native` on npm for external upstream drivers.

To enable Computer Use inside DeepSeek Harness, toggle it under **Plugins → Built-in plugin settings**. Before dispatching any click, keystroke, or window action, the shared CUA library checks saved per-application consent grants and prompts the user via User Questions when an unapproved app is targeted. Teams running Claude Code or Codex instead of the full DeepSeek Harness UI can bridge the same native helpers over MCP:

```bash
# Serve native desktop control (cua_get_api_reference, cua_run_code, cua_reset) to one MCP client
dsh --profile cua-mcp
```

Two hard operational boundaries documented in DeepSeek Harness's `computer-use.md` matter directly alongside Kingy Labs' calendar-mutation bug:

1. **No cross-session desktop lock:** One registered provider does not reserve the desktop for a single agent session. Concurrent sessions or separate DSH processes can drive the same mouse and keyboard unless the caller coordinates workflows externally.
2. **Non-reversible OS input and listener exposure:** Cancelling an in-flight tool call cannot undo clicks or keystrokes already delivered to the operating system, and `cua/operation-prepare` listeners receive raw `typeText` and `paste` strings—meaning secrets typed by the agent are visible to every host plugin subscribed to that event.

## DeepSeek V4.1 Flash 1214 internal RSI and Ascend 950DT kernel benchmarks {#deepseek-1214-rsi-kernels}

On DeepSeek's two internal systems-engineering suites, Flash 1214 lifted first-attempt pass rates from **41.5% to 48.1%** on **Internal-RSI-Infra-Bench** and from **50.0% to 65.3%** on **Internal-Ascend-Kernel-Bench**, with a **3.57×** geometric mean kernel speedup over 1017. In its December 14 release note (`news261214`), DeepSeek also stated that V4.1-Flash-1214 was **jointly trained on NVIDIA and Huawei Ascend 950DT accelerators**:

- **Internal-RSI-Infra-Bench (41.5% → 48.1%):** Measures distributed parallelism and communication, RL infrastructure, agent harness development, fault-tolerant storage, and large-scale cluster failure diagnosis.
- **Internal-Ascend-Kernel-Bench (50.0% → 65.3%, 3.57× kernel speedup):** Evaluates authoring compute kernels specifically for Huawei Ascend 950DT accelerators.

Both figures are internal vendor measurements without public task sets, and the 3.57× multiplier measures generated Ascend kernel speed rather than model inference throughput. They clarify where DeepSeek invested post-training budget between October and December—strengthening tool-heavy systems engineering and parallel agent loops—while leaving independent third-party reproduction as the key missing signal. For ongoing version history across DeepSeek's models, inference engine, and harness runtime, follow our [DeepSeek release tracker](/topics/deepseek/).

## References {#references}

1. **DeepSeek-AI**, *DeepSeek-V4.1-Flash-1214 Model Card, Config, and Minimal Inference*, Hugging Face (MIT License, updated December 14, 2026) — https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
2. **DeepSeek API Docs**, *DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort* (December 14, 2026) — https://api-docs.deepseek.com/news/news261214/
3. **Kingy Labs (Curtis Pyke)**, *DeepSeek V4.1 Flash 1214 vs 1017 Benchmarks and Pricing* (320 paired trials + 316 coding submissions, December 14, 2026) — https://kingy.ai/blog/deepseek-v4-1-flash-1214-benchmarks/
4. **Cloudflare Workers AI**, *DeepSeek V4.1 Flash 1214 now available on Workers AI* (Changelog, December 14, 2026) — https://developers.cloudflare.com/changelog/post/2026-12-14-deepseek-v4.1-flash-1214-workers-ai/
5. **DeepSeek Harness**, *Computer Use Subsystem Documentation* (`docs/subsystems/computer-use.md`, GitHub) — https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/computer-use.md

