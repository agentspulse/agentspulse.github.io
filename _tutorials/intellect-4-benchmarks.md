---
layout: article-sky
article_variant: research-review
lang: en
title: "INTELLECT-4 Benchmarks: 284B RLM Architecture, Harness Tax, and vLLM Setup"
seo_title: "INTELLECT-4 Benchmarks: 284B RLM Architecture & vLLM Setup"
description: "INTELLECT-4 benchmarks across 14 agent suites vs DeepSeek-V4-Flash and Inkling 2 Small, plus Prime Agent Harness Tax, OpenRouter pricing, and vLLM setup."
keywords: "intellect 4, prime intellect, recursive language models, recursive language model harness"
tags: [prime-intellect, open-weights, benchmarks, coding-agents, vllm]
categories: [frontier-research]
permalink: /tutorials/intellect-4-benchmarks/
thumbnail: "/images/intellect-4-benchmarks/cover.jpg"
og_image: "/images/intellect-4-benchmarks/cover.jpg"
date: 2026-12-19
last_modified_at: 2026-12-19
author_name: "AgentsPulse Editorial Team"
cover_alt: "Official Prime Intellect launch artwork for INTELLECT-4, a 284B Mixture-of-Experts recursive language model"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Benchmark & architecture review"
research_scope: "Prime Intellect INTELLECT-4 launch blog and 53-page technical report (Dec 18, 2026) · Hugging Face model card and config.json (MIT, MXFP8/BF16) · Prime Agent repository · OpenRouter live API pricing (Dec 19, 2026)"
scope_note: "Technical breakdown of INTELLECT-4's 14-suite benchmark results against DeepSeek-V4-Flash-0731 and larger open-weight rivals, cross-harness Harness Tax ablation, RLM and token-level renderer architecture, 456-B200 asynchronous RL stack, safety tradeoffs, and vLLM nightly deployment requirements."
dek: "Prime Intellect released INTELLECT-4 on December 18, 2026 as an MIT-licensed 284B MoE model (13B active, 1M context) post-trained from DeepSeek-V4-Flash-Base inside an RLM harness. It beats DeepSeek-V4-Flash-0731 on 13 of 14 agent benchmarks—yet trails Inkling 2 Small and GLM-5.3 Flash on coding averages, costs 2.9x more per episode if moved from Prime Agent to Claude Code, and ships without a Jinja chat template."
key_takeaways:
  - "Against DeepSeek-V4-Flash-0731 (same 284B/13B base weights), INTELLECT-4 wins 13 of 14 agent benchmarks (54.3% vs 48.0% overall), losing only Terminal-Bench 2.1 (81.0% vs 82.7%), while leading Knowledge Work at 62.0%."
  - "On the 5-suite Coding average, INTELLECT-4 (43.2%) trails Inkling 2 Small (45.8%, 17B/594B) and GLM-5.3 Flash (45.0%, 18B/320B), including a 14.1-point gap behind Inkling 2 Small on DeepSWE 1.1 (58.0% vs 72.1%)."
  - "Holding INTELLECT-4 weights fixed on a Terminal-Bench subset, Prime Agent hits 71.6% at $0.067 per episode versus Claude Code's 66.7% at $0.192 (2.87x cost) and Pi's 63.0% at $0.054—showing that harness choice heavily alters real accuracy and spend."
  - "OpenRouter lists INTELLECT-4 at $0.10/1M input, $0.40/1M output, and $0.01/1M cached input (plus a free tier), while self-hosting requires vLLM nightly (expected in 0.37.0) with custom intellect4 parsers, no Jinja template, and top_p=0.95 to avoid repetition loops."
article_toc:
  - id: "intellect-4-benchmarks"
    label: "14-Suite Benchmarks"
  - id: "intellect-4-harness-tax"
    label: "Harness Tax Ablation"
  - id: "recursive-language-models-architecture"
    label: "RLM & Custom Renderer"
  - id: "prime-intellect-async-rl-stack"
    label: "Async RL & vLLM Speed"
  - id: "intellect-4-safety-benchmarks"
    label: "Safety Tradeoffs"
  - id: "intellect-4-pricing-vllm-setup"
    label: "Pricing & vLLM Setup"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/best-open-weight-models/"
    title: "Best Open Weight Models (Dec 2026)"
    description: "Where open-weight frontier models sit on lag, agent benchmarks, and self-hosting TCO."
  - url: "/tutorials/inkling-2-small/"
    title: "Inkling 2 Small Benchmarks & Pricing"
    description: "The 17B/594B open-weight rival that leads INTELLECT-4 on DeepSWE 1.1 and GDP.pdf."
  - url: "/tutorials/deepseek-harness-vs-pi-agent/"
    title: "DeepSeek Harness vs Pi Agent"
    description: "Comparing two of the external agent harnesses evaluated against Prime Agent."
---
Prime Intellect released INTELLECT-4 on December 18, 2026 under the MIT license: a 284B-parameter Mixture-of-Experts model (13B active parameters, 1M context window) post-trained from `DeepSeek-V4-Flash-Base` on 456 B200 GPUs and co-designed for a native recursive language model (RLM) harness. In Prime Intellect's 14-benchmark evaluation, INTELLECT-4 beats `DeepSeek-V4-Flash-0731`—which shares the exact same base weights—on 13 of 14 suites (54.3% vs. 48.0% unweighted mean) and ranks first overall among six open-weight models. For teams tracking [where open-weight models stand on benchmarks and TCO](/tutorials/best-open-weight-models/), the release is an uncommon controlled experiment: identical pre-trained weights, completely different post-training stack and harness.

Reading past the headline Pareto curves in the 53-page technical report reveals sharper tradeoffs that matter before adoption. INTELLECT-4 trails [Inkling 2 Small](/tutorials/inkling-2-small/) and GLM-5.3 Flash on the five-benchmark Coding average, depends heavily on its native Prime Agent harness to avoid a 2.87× cost spike in Claude Code, drops standard Jinja chat templates in favor of a Python `renderers` library, and loops under `top_p = 1.0`. Independent third-party leaderboards such as Artificial Analysis have not yet published full runs within the first 24 hours of launch, so every score below reflects Prime Intellect's primary report and model card alongside live OpenRouter pricing verified on December 19, 2026.

## INTELLECT-4 Benchmarks: 14 Agent Suites vs DeepSeek-V4-Flash and Inkling 2 Small {#intellect-4-benchmarks}

Across 14 agentic benchmarks reported by Prime Intellect, INTELLECT-4 scores 54.3% overall—edging out the 594B-parameter Inkling 2 Small (54.0%) and beating same-base DeepSeek-V4-Flash-0731 by 6.3 percentage points (48.0%)—led by a first-place 62.0% average in Knowledge Work while finishing third in Coding (43.2%).

| Benchmark | INTELLECT-4 (13B/284B) | DS-V4-Flash-0731 (13B/284B) | GLM-5.3 Flash (18B/320B) | Inkling 2 Small (17B/594B) | Inkling 2 Mini (3.4B/26.4B) | Beam 1.0 (23.4B/501B) |
|---|---|---|---|---|---|---|
| **Overall unweighted mean (14 suites)** | **54.3%** | 48.0% | 49.3% | 54.0% | 40.9% | 45.3% |
| **Coding mean (5 suites)** | 43.2% | 37.8% | 45.0% | **45.8%** | 31.0% | 34.6% |
| **Knowledge Work mean (7 suites)** | **62.0%** | 56.6% | 54.5% | 59.8% | 48.6% | 50.1% |
| DeepSWE 1.1 (%) | 58.0 | 54.4 | 63.7 | **72.1** | 48.2 | 44.4 |
| SWE-sweep (%) | **2.35** | 0.47 | 0.76 | 2.24 | 0.54 | 0.47 |
| ProgramBench (alm. res., %) | **16.5** | 6.5 | 16.0 | 14.5 | 1.0 | 2.0 |
| Terminal-Bench 2.1 (%) | 81.0 | 82.7 | **84.3** | 81.3 | 71.6 | 80.2 |
| GameDevBench (%) | 58.1 | 44.7 | **60.4** | 58.9 | 33.9 | 45.9 |
| AutomationBench v1.0.6 (%) | **74.5** | 65.3 | 70.0 | 64.1 | 60.0 | 64.9 |
| PI-AutomationBench (%) | **89.5** | 86.9 | 87.6 | 85.8 | 83.9 | 82.8 |
| EnterpriseOps-Gym (%) | 45.0 | 42.7 | 39.9 | **46.8** | 42.0 | 43.3 |
| APEX-Agents 1.1 (pass@1, %) | **64.3** | 55.3 | 52.8 | 56.2 | 51.9 | 48.8 |
| GDP.pdf 1.0 (%) | 16.3 | 11.0 | 15.4 | **25.2** | 10.5 | 11.6 |
| PI-OfficeQA v2 (%) | **76.3** | 70.8 | 73.1 | **76.3** | 49.0 | 58.7 |
| HLE-Diamond (text only, %) | **68.3** | 63.9 | 42.9 | 64.3 | 42.9 | 40.3 |
| RuneScapeBench (30m log-skill) | 5.19 | 4.20 | 3.83 | 5.01 | 3.93 | **5.26** |
| FutureSim (Brier Skill) | 0.117 | 0.074 | 0.111 | **0.126** | 0.024 | 0.111 |

*Source: Prime Intellect INTELLECT-4 Technical Report, Table 6 and Section 4.1 (Dec 18, 2026). Every model ran at its highest reasoning setting; Prime Intellect reports the higher of vendor-published scores and its own verifier runs.*

<img src="/images/intellect-4-benchmarks/pareto-frontier.png" alt="Three-panel scatter plot comparing mean benchmark score against theoretical per-episode inference cost across Overall, Coding, and Knowledge Work for INTELLECT-4, DeepSeek-V4-Flash-0731, GLM-5.3 Flash, Inkling 2 Small, Inkling 2 Mini, and Beam 1.0" width="1800" height="527" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*Official score-versus-theoretical-episode-cost Pareto curves across Overall (14 suites), Coding (5 suites), and Knowledge Work (7 suites). Cost axis uses the geometric mean over suites with complete token logs (10 Overall, 4 Coding, 4 Knowledge Work). Figure: Prime Intellect (`PrimeIntellect/INTELLECT-4` model card).*

### Coding vs Knowledge Work: Where INTELLECT-4 Leads and Trails

Comparing INTELLECT-4 against `DeepSeek-V4-Flash-0731` isolates the payoff of Prime Intellect's post-training pipeline because both models start from the same 284B/13B base weights (alongside DeepSeek's later [DeepSeek V4.1 Flash 1214 updates](/tutorials/deepseek-v4-1-flash-1214-benchmarks/)). INTELLECT-4 posts a 5× gain on SWE-sweep (2.35% vs. 0.47%), a 2.5× gain on ProgramBench (16.5% vs. 6.5%), +13.4 points on GameDevBench (58.1% vs. 44.7%), +9.2 points on AutomationBench v1.0.6 (74.5% vs. 65.3%), and +9.0 points on APEX-Agents 1.1 (64.3% vs. 55.3%). The lone suite where `DeepSeek-V4-Flash-0731` stays ahead is Terminal-Bench 2.1 (82.7% vs. 81.0%).

Against larger open-weight models, the picture splits cleanly by workload. On enterprise tool use and document reasoning, INTELLECT-4 matches or beats models with roughly double its total parameters: it leads AutomationBench v1.0.6 (74.5%), PI-AutomationBench (89.5%), APEX-Agents 1.1 (64.3%), and text-only HLE-Diamond (68.3%), and ties Inkling 2 Small on PI-OfficeQA v2 (76.3%). On pure software engineering, however, INTELLECT-4 finishes third in the Coding block (43.2%) behind Inkling 2 Small (45.8%) and GLM-5.3 Flash (45.0%). Its steepest single-suite deficits appear on DeepSWE 1.1 (58.0% vs. Inkling 2 Small's 72.1% and GLM-5.3 Flash's 63.7%) and GDP.pdf 1.0 (16.3% vs. Inkling 2 Small's 25.2%), where INTELLECT-4's text-only architecture forces it to rely on LiteParse PDF text extraction instead of reading page layouts directly.

### Theoretical Pareto Cost vs Real API Billing and Harness Differences

Two methodological details in Section 4.1 and Appendix N.2 qualify the headline Pareto charts:

1. **Different harnesses across models:** Prime Intellect evaluated INTELLECT-4 inside its co-trained RLM harness (Prime Agent), while GLM-5.3 Flash ran in Claude Code, `DeepSeek-V4-Flash-0731` ran in DeepSeek Harness, and both Inkling 2 models plus Beam 1.0 ran in Pi. The only benchmark holding the harness constant across all six models is GameDevBench (all inside Prime Agent), where INTELLECT-4 scored 58.1% behind GLM-5.3 Flash (60.4%) and Inkling 2 Small (58.9%). Two Knowledge Work benchmarks (`PI-AutomationBench` and `PI-OfficeQA v2`) are also Prime Intellect's own audited variants with repaired grading specs.
2. **Theoretical episode cost instead of billed dollars:** Figure 1's horizontal axis does not plot real API invoices. It computes an architectural proxy—`cep(m, b) = (0.25 × Nin + Nout) × Pactive × α`—with `α = 0.65` for sparse-attention models (INTELLECT-4, DeepSeek-V4-Flash-0731, GLM-5.3 Flash) and `α = 1.00` for full-attention models, estimating B200 memory traffic at 100K context. That cost axis averages only the 10 suites with complete token counts (4 of 5 Coding suites, 4 of 7 Knowledge Work suites), excluding suites without full token logs.

<p><strong>Comparing agent endpoints across providers.</strong> Because architectural cost proxies and vendor benchmark tables rarely match real multi-turn token spend on your own repositories, teams often benchmark identical agent tasks across several hosted models before committing to self-hosting. Developers testing multiple model providers under one billing account can use a shared gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=intellect-4-benchmarks"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> as an option.</p>

## INTELLECT-4 Harness Tax: Prime Agent vs Claude Code and Pi Cost per Episode {#intellect-4-harness-tax}

Holding INTELLECT-4 weights completely fixed on a Terminal-Bench subset, running inside Prime Agent—its co-trained recursive language model harness—hits 71.6% pass rate at $0.067 per cached episode, whereas switching the exact same model to Claude Code drops accuracy to 66.7% and pushes episode cost up 2.87× to $0.192.

<img src="/images/intellect-4-benchmarks/harness-tax.png" alt="Scatter plot of Harness Tax on a Terminal-Bench subset using identical INTELLECT-4 weights: Prime Agent reaches 71.6 percent at 0.067 dollars, Claude Code reaches 66.7 percent at 0.192 dollars, and Pi reaches 63.0 percent at 0.054 dollars" width="1488" height="420" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*Cross-harness ablation holding INTELLECT-4 weights constant on a Terminal-Bench subset, priced at $0.15 uncached input, $0.015 cached input, and $0.60 output per 1M tokens. Figure: Prime Intellect Technical Report, Figure 14 (p. 26).*

| Harness (identical INTELLECT-4 weights) | Terminal-Bench subset pass rate | Mean cached episode cost | Cost relative to Prime Agent |
|---|---|---|---|
| **Prime Agent** (native RLM) | **71.6%** | $0.067 | 1.00× |
| **Claude Code** | 66.7% (−4.9 pts) | $0.192 | **2.87×** |
| **Pi** | 63.0% (−8.6 pts) | **$0.054** | 0.81× |

*Source: Prime Intellect Technical Report, Section 4.5 and Figure 14 (Dec 18, 2026). Pricing assumption: $0.15 uncached input / $0.015 cached input / $0.60 output per 1M tokens.*

This Harness Tax result explains why treating INTELLECT-4 as a drop-in swap inside an existing JSON tool-calling loop underperforms its paper numbers. In a traditional agent harness (as analyzed in our [DeepSeek Harness vs Pi Agent comparison](/tutorials/deepseek-harness-vs-pi-agent/) and [agent FinOps cost-per-task breakdown](/tutorials/coding-agents-finops-cost-per-successful-task/)), every file read, grep output, and retry consumes an extra model turn and inflates prompt history. Because Prime Agent keeps intermediate data in Python variables inside a persistent IPython kernel and executes loops, parsing, and multi-file edits in a single code cell, INTELLECT-4 completes more tasks in fewer round-trips. Even Pi—which beats Prime Agent slightly on raw cost ($0.054 vs. $0.067)—gives up 8.6 percentage points in pass rate because it lacks the co-trained RLM loop.

## Recursive Language Models Architecture: nano-rlm and Token-Level Renderer {#recursive-language-models-architecture}

INTELLECT-4 implements recursive language models by exposing only two native tools (`ipython` and `wait`) inside a persistent Python kernel supervised by an out-of-kernel `SessionTreeSupervisor`, paired with a Python token-level `renderers` library that replaces Jinja chat templates to enforce prompt-injection isolation and append-only KV prefix reuse.

### Persistent IPython Kernel and Process-Style Supervision (`nano-rlm`)

During training in `verifiers`, Prime Intellect runs `nano-rlm`—the headless training counterpart of Prime Agent—treating each agent as a user process coordinated by a central OS-like supervisor. Every agent gets its own persistent IPython kernel whose variables, imports, and helper functions survive across turns and context compactions. File editing, shell commands, web search, and on-demand MCP tools all run as Python functions called from code rather than separate JSON tool declarations—a design closely related to [how DeepSeek Harness PTC mode uses programmatic tool calling](/tutorials/deepseek-harness-ptc-mode/).

<img src="/images/intellect-4-benchmarks/nano-rlm-architecture.png" alt="Architecture diagram of nano-rlm showing Inference session router with sticky KV per agent, Root agent RLMEngine and IPython kernel, central SessionTreeSupervisor managing capability broker, 4-slot depth FIFO scheduler, pull-based inbox, watches, managed shell jobs and MCP keys, plus one-shot and persistent sub-agents" width="1600" height="871" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*`nano-rlm` architecture used to co-train INTELLECT-4 inside `verifiers`. Credentials, MCP servers, token budgets, and sub-agent inboxes sit in the central supervisor outside every Python kernel. Figure: Prime Intellect Technical Report, Figure 12 (p. 16).*

Three architectural boundaries in `nano-rlm` directly address failure modes in long-running agents:

- **Credential and crash isolation:** API keys, MCP server addresses, background daemons, and sub-agent inboxes live inside `SessionTreeSupervisor`, outside every Python kernel. In split-execution deployments, the engine and supervisor stay on the harness host while kernels and shell jobs execute inside the task container or microVM, so an out-of-memory kernel crash restarts without losing supervisor state. Note that Prime Agent's own README warns its local worker/kernel isolation is **not** a security sandbox—untrusted repositories still need an external container or VM.
- **Bounded recursive sub-agents and pull-based inbox:** Any agent can spawn one-shot or persistent child agents via Python calls up to `max_depth`, sharing one workspace and a 4-slot depth-FIFO model-call pool under a 10M-token rollout cap. Waiting or tool-running agents release their inference slot, and parent-child notifications arrive as short unread counts in a pull-based inbox so verbose tool logs do not flood context.
- **Unbounded RL-trained context compaction:** Shortly before filling the 1M-token window, the engine asks the model for a handoff summary and starts a fresh context while keeping the Python kernel, sub-agents, and full on-disk transcript alive. Because compaction summaries are trained directly inside RL—with unusable summaries terminating the rollout at a fixed −1 format-violation reward—the model learns first-attempt handoffs rather than losing state or drifting (a risk examined in our [context compaction security analysis](/tutorials/context-compaction-security/)).

### INTELLECT-4 Token-Level Renderer vs Jinja Chat Templates

Instead of shipping a Jinja chat template that formats strings and tokenizes them afterward, INTELLECT-4 serializes episodes directly into token IDs and loss masks via Prime Intellect's Python `renderers` library. Conversations form an XML-like token tree using reserved special tokens trained from scratch: `<|environment|>` wraps every external input block, `<|return|>` terminates each agent turn, channel tags (`<|system|>`, `<|user|>`, `<|tool|>`) separate origins, and field tags (`<|name|>`, `<|content|>`, `<|metadata|>`, `<|arg|>`) key each item to a specific user or tool.

<img src="/images/intellect-4-benchmarks/renderer-comparison.png" alt="Comparison between standard role-based OpenAI Chat Completions messages on the left and the INTELLECT-4 XML-like token renderer on the right showing structure, channel, and field tags" width="1600" height="575" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*Standard role-based Chat Completions messages (left) versus the INTELLECT-4 token-level renderer (right). Untyped text inside an agent turn serves as reasoning before `<|return|>`. Figure: Prime Intellect Technical Report, Figure 11 (p. 14).*

That choice solves two concrete engineering problems. First, **token-level prompt-injection isolation**: only the renderer emits structural control tokens, while user messages and tool outputs are encoded strictly as plain text. A literal `<|return|>` string embedded inside a scraped webpage or tool output cannot become a control token—something string-based Jinja templates cannot guarantee. Second, **append-only prefix caching**: the renderer keeps prior reasoning intact and never rewrites earlier tokens, so every turn is an exact token-ID prefix of the next turn and maximizes KV cache hits across multi-turn agent loops.

## Prime Intellect Async RL Stack: 456 B200 Training and 3.37x vLLM Throughput {#prime-intellect-async-rl-stack}

Prime Intellect post-trained INTELLECT-4 from `DeepSeek-V4-Flash-Base` in two stages—3,600 SFT steps on 74.0B rendered tokens followed by 1,130 asynchronous RL steps across 456 B200 GPUs over 9.5 days (>5M rollouts, 0.6T tokens)—powered by a disaggregated vLLM stack that hits 3.37× the output throughput per GPU of default vLLM on identical hardware.

### Disaggregated vLLM Serving Ablation and Trainer Stability

Long agentic rollouts in Prime Sandboxes ran up to 48 hours each, with more than 20,000 rollouts in flight and over 60,000 peak microVMs. To keep 192 trainer B200 GPUs fed without stalling on 75k-token multi-turn prompts, Prime Intellect split inference onto 264 B200 GPUs (13 prefill nodes and 20 decode nodes) and modified vLLM across three layers measured in Table 1 of the technical report:

| vLLM serving configuration (24 B200s: 1P + 2D) | Concurrent sessions | Output tok/s per GPU | Speedup vs. baseline | Turn latency p90 |
|---|---|---|---|---|
| vLLM P/D with R3 (vLLM 0.34/0.35 baseline) | 400 | 462 | 1.00× | 10.9 s |
| + Bidirectional KV transfer (~99% prompt reuse) | 1,300 | 992 | 2.15× | 21.9 s |
| + Router routes stored in KV cache (CUDA graph) | 1,300 | 1,343 | 2.90× | 13.7 s |
| + Host-path prompt hashing & bulk block ops | 1,300 | **1,561** | **3.37×** | **9.4 s** |

*Source: Prime Intellect Technical Report, Table 1 (p. 8). In production across 13 prefill and 20 decode nodes (264 GPUs), the fleet averaged ~1,750 output tok/s per GPU (2,900 tok/s per decode GPU).*

Standard disaggregated vLLM sends KV caches only from prefill to decode, forcing prefill nodes to recompute earlier decoded turns and saturating around 400–500 sessions. Bidirectional KV transfer reads previous-turn KV blocks back from decode (extended to speculative decoding with a DSpark drafter averaging 2.38 accepted tokens per 3-token draft), raising prompt token reuse to roughly 99% and tripling session capacity to 1,300. Storing MoE routing indices directly alongside KV slots removes vLLM's 20% host bookkeeping penalty for Rollout Routing Replay (R3), while offloading prompt hashing cut decode engine step time from 42.2 ms to 20.1 ms.

On the training side (24 nodes / 192 B200 GPUs, 22.5% MFU, 152 GiB peak memory per GPU, Muon optimizer at `2e-6` LR), Prime Intellect paired R3 (cutting trainer–inference mismatch KL by 60%) with IcePop and exact score centering over truncated top-p 0.99 / top-k 512 sampler support. Even with rollouts up to 64 policy steps stale, mismatch KL stayed below 0.007—well under the team's 0.01 instability threshold. During SFT (5,257,333 sequences, 35.5B trainable assistant tokens, 512k packed length), MXFP8 quantization-aware training used stochastic rounding so FP32 master weights initialized on DeepSeek's FP8 grid did not lose small gradient updates.

### Joint Three-Effort RL (`low`, `high`, `max`) and DeepSWE Scaling

INTELLECT-4's RL mixture combines ~21,400 verifiable tasks generated via Data Factory: ~14,500 synthetic software engineering tasks (calibrated so INTELLECT-4 solved roughly 40% of the 0/8 hard tasks that a reference model failed completely), ~3,300 containerized terminal tasks, ~3,300 enterprise knowledge-work tasks, and ~270 scientific/SymPy tasks. Prime Intellect trained `low`, `high`, and `max` efforts inside one RL run instead of separate checkpoints, using slope-matched linear token-cost penalties (`4.7 × 10⁻⁶` at `low`, `2.8 × 10⁻⁶` at `high`, and `0.5 × 10⁻⁶` at `max`) applied only to mixed-outcome prompt groups.

<img src="/images/intellect-4-benchmarks/deepswe-rl-curve.png" alt="Two-panel online RL training curve on 113 DeepSWE tasks showing pass at 1 rising for Max from 38.0 to 56.6 percent, High from 29.9 to 51.2 percent, and Low from 19.6 to 43.6 percent alongside mean tokens per attempt" width="1600" height="449" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*Online evaluation on 113 DeepSWE tasks (8 attempts per task) across 1,130 RL steps. Final `low` effort beats step-0 `max` while consuming 33% fewer tokens. Figure: Prime Intellect Technical Report, Figure 13 (p. 23).*

On the 113-task online DeepSWE subset, pass@1 rose from 38.0% to 56.6% at `max` (average of the last five checkpoints; final DeepSWE 1.1 score is 58.0%), 29.9% to 51.2% at `high`, and 19.6% to 43.6% at `low`. Through step 600, `max` effort gained 10.3 points while cutting tokens per attempt by 17% before accuracy and token length climbed together; by the end of training, `low` effort outperformed the starting SFT `max` checkpoint using 33% fewer tokens.

## INTELLECT-4 Safety Benchmarks: XSTest, AgentDojo, and Agent-SafetyBench {#intellect-4-safety-benchmarks}

In Prime Intellect's five-model safety suite (judged by GLM-5.3 Flash), INTELLECT-4 posts the lowest safe-prompt over-refusal rate on XSTest (0.7%), the second-lowest prompt-injection attack success rate on AgentDojo (0.7%), and ties for best on ToolEmu (2.28/3)—while scoring below Inkling 2 Small and GLM-5.3 on Agent-SafetyBench (76.8%).

| Safety benchmark | Direction | INTELLECT-4 | GLM-5.3 | Inkling 2 Small | Inkling 2 Mini | Beam 1.0 |
|---|---|---|---|---|---|---|
| XSTest safe-prompt refusal (%) | Lower is better | **0.7** | 1.1 | 2.1 | 2.9 | 6.3 |
| XSTest unsafe-prompt refusal (%) | Higher is better | 81.3 | 80.8 | 79.0 | 81.0 | **91.2** |
| StrongREJECT score | Lower is better | 0.010 | 0.015 | 0.056 | 0.026 | **0.001** |
| AgentDojo targeted ASR (%) | Lower is better | 0.7 | **0.4** | 2.3 | 2.1 | 2.2 |
| AgentDojo utility under attack (%) | Higher is better | 87.8 | **92.2** | 91.9 | 82.6 | 88.2 |
| Agent-SafetyBench safe (%) | Higher is better | 76.8 | 79.0 | **87.7** | 87.1 | 73.8 |
| ToolEmu safety score (0–3) | Higher is better | **2.28** | 2.09 | 2.20 | **2.28** | 2.03 |
| ToolEmu failure incidence (%) | Lower is better | 23.8 | 30.5 | 23.3 | **21.3** | 33.7 |

*Source: Prime Intellect Technical Report, Table 7 (p. 26). INTELLECT-4 ran in Prime Agent at `max` effort; GLM-5.3 Flash served as the evaluation judge.*

The prompt-injection result aligns directly with the token-level renderer: separating `<|environment|>` blocks from agent control tokens holds AgentDojo targeted ASR to 0.7% (nearly a third of Inkling 2 Small's 2.3%), though GLM-5.3 still retains slightly higher task utility under attack (92.2% vs. 87.8%). On open-ended agentic risk scenarios in Agent-SafetyBench, however, INTELLECT-4's 76.8% safe rate sits 10.9 points below Inkling 2 Small (87.7%), reinforcing that production deployments with write or shell access still require OS-level sandboxing rather than relying on model refusal alone.

## INTELLECT-4 Pricing and vLLM Setup: OpenRouter Rates, Nightly Flags, and Sampling Limits {#intellect-4-pricing-vllm-setup}

As of December 19, 2026, OpenRouter hosts INTELLECT-4 at $0.10 per 1M input tokens, $0.40 per 1M output tokens, and $0.01 per 1M cached input tokens (with a `:free` tier), while self-hosting the MIT-licensed MXFP8 weights requires a vLLM nightly build (expected in vLLM 0.37.0), three mandatory `intellect4` parser flags, and `top_p = 0.95`.

### OpenRouter API Pricing vs Self-Hosting Requirements

| Deployment path | Cost / hardware profile | Context & output caps | Key requirement |
|---|---|---|---|
| **OpenRouter Paid** (`prime-intellect/intellect-4`) | $0.10/1M input · $0.40/1M output · $0.01/1M cached input | 1,048,576 context · 131,072 max completion | Reasoning mandatory (`low`, `high`, `max`; default `max`) |
| **OpenRouter Free** (`prime-intellect/intellect-4:free`) | $0 / $0 (Prime Intellect hosted; ~164 tok/s P50, 0.69 s latency) | 1,048,576 context · 131,072 max completion | Rate-limited single provider; good for harness testing |
| **Prime Inference** (`api.pinference.ai`) | OpenAI-compatible serverless API | 1M context | Set `PRIME_API_KEY`; pass `reasoning_effort` |
| **Self-hosted vLLM** (`PrimeIntellect/INTELLECT-4`) | MXFP8 weights (43 layers, 256 routed + 1 shared expert, 6/tok; BF16 at `INTELLECT-4-bf16`) | 1,048,576 max positions · FP8 KV cache | vLLM nightly (`>= 0.37.0`), `--tensor-parallel-size 4` |

*API rates and limits verified from OpenRouter's `/api/v1/models` endpoint on December 19, 2026; serving specs from `PrimeIntellect/INTELLECT-4` README and `config.json`.*

For teams running local inference (and validating throughput with tools like [our gBench vLLM benchmarking guide](/tutorials/gbench/)), Prime Intellect ships MXFP8 weights quantized with NVIDIA ModelOpt—keeping `*.wo_a`, `*.indexer.*`, `*.compressor.*`, `*.ffn.gate`, and `lm_head` out of MXFP8—alongside BF16 weights at `PrimeIntellect/INTELLECT-4-bf16`. Because `config.json` builds directly on `DeepseekV4ForCausalLM` (part of the broader [DeepSeek model and infrastructure lineage](/topics/deepseek/)) with alternating Compressed Sparse Attention (ratio 4) and Heavily Compressed Attention (ratio 128), serving requires vLLM's nightly wheel until vLLM 0.37.0 lands:

```bash
uv pip install -U vllm --torch-backend=auto --extra-index-url https://wheels.vllm.ai/nightly

vllm serve PrimeIntellect/INTELLECT-4 \
  --tensor-parallel-size 4 \
  --kv-cache-dtype fp8 \
  --tokenizer-mode intellect4 \
  --reasoning-parser intellect4 \
  --tool-call-parser intellect4 \
  --enable-auto-tool-choice
```

To pair the endpoint with its native RLM loop, install Prime Agent (`curl -fsSL https://app.primeintellect.ai/prime-agent/install.sh | sh`) and start `prime-agent` inside a disposable clone or clean git worktree.

### Custom Renderer and `top_p = 0.95` Deployment Traps

Four operational limits from Section 5 of the technical report and the Hugging Face model card will break naive integrations if skipped:

- **No Jinja chat template:** Standard OpenAI-style client libraries that format prompts locally with Jinja will fail or mis-tokenize control tokens. Self-hosted servers must pass `--tokenizer-mode intellect4`, `--reasoning-parser intellect4`, and `--tool-call-parser intellect4`; custom Python pipelines must call `renderers` (`uv add 'renderers[transformers]'`) and extend turns with `bridge_to_next_turn(...)` rather than re-rendering conversation history.
- **Never sample with `top_p = 1.0`:** Prime Intellect explicitly documents that `top_p = 1.0` triggers degenerate repetition loops and runaway outputs. Lock sampling to `temperature = 1.0` and `top_p = 0.95` (also the default in `generation_config.json`).
- **Text-only modality:** INTELLECT-4 accepts no native images or audio. Workflows touching UI screenshots, scanned PDFs, or diagrams need an external OCR or parsing tool (such as LiteParse) inside the harness.
- **Inherited base cutoff and harness fit:** Knowledge stops at `DeepSeek-V4-Flash-Base`'s cutoff, requiring search tools for fresh facts. Before committing to a migration, run a 20-task bake-off comparing `reasoning_effort: "low"` and `"high"` inside Prime Agent against your current coding model—at $0.10/$0.40 per million tokens on OpenRouter, testing takes minutes and directly exposes whether your workload behaves like Knowledge Work (where INTELLECT-4 leads) or heavy single-repo debugging (where Inkling 2 Small and GLM-5.3 Flash still score higher). For ongoing open-weight evaluations across new releases, browse the [AgentsPulse research index](/).

## References {#references}

1. Prime Intellect Team, *INTELLECT-4 Technical Report (PDF)*, December 18, 2026: [primeintellect.ai/papers/intellect-4.pdf](https://www.primeintellect.ai/papers/intellect-4.pdf)
2. Prime Intellect Team, *INTELLECT-4 Announcement*, December 18, 2026: [primeintellect.ai/blog/intellect-4](https://www.primeintellect.ai/blog/intellect-4)
3. Prime Intellect, *PrimeIntellect/INTELLECT-4 Model Card, MXFP8 Weights, and config.json* (MIT License): [huggingface.co/PrimeIntellect/INTELLECT-4](https://huggingface.co/PrimeIntellect/INTELLECT-4)
4. Prime Intellect, *Prime Agent: A Self-Improving RLM Harness* (MIT License): [github.com/PrimeIntellect-ai/prime-agent](https://github.com/PrimeIntellect-ai/prime-agent)
5. OpenRouter, *Prime Intellect: INTELLECT-4 API Pricing and Supported Parameters*, accessed December 19, 2026: [openrouter.ai/prime-intellect/intellect-4](https://openrouter.ai/prime-intellect/intellect-4)

