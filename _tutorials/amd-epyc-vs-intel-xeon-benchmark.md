---
layout: article-sky
article_variant: research-review
lang: en
title: "AMD EPYC vs Intel Xeon Benchmark: AI Coding Agent Machine Time"
seo_title: "AMD EPYC vs Intel Xeon Benchmark: AI Coding Agent Speed"
description: "AMD EPYC vs Intel Xeon benchmark for AI coding agents: SemiAnalysis's 19% vs 30% rollout share, 1.83x CPU time math, Phoronix EC2 tests, and core caveats."
keywords: "amd epyc vs intel xeon benchmark, amd epyc vs intel xeon 6, amd epyc vs intel xeon 2026, amd epyc vs intel xeon market share, intel xeon 6, intel amd ai coding benchmark"
tags: [benchmarks, amd-epyc, intel-xeon, coding-agents, aws-ec2]
categories: [ai-infrastructure]
permalink: /tutorials/amd-epyc-vs-intel-xeon-benchmark/
thumbnail: "/images/amd-epyc-vs-intel-xeon-benchmark/cover.png"
og_image: "/images/amd-epyc-vs-intel-xeon-benchmark/cover.png"
date: 2026-12-28
last_modified_at: 2026-12-28
author_name: "AgentsPulse Editorial Team"
cover_alt: "Stacked horizontal bar chart comparing AMD EPYC at 19% machine share and Intel Xeon at 30% machine share for identical coding-agent replays under fixed model wait time of 100 units, showing 1.83x host CPU time and 15.7% longer total rollout time on Intel Xeon"
cover_width: 1600
cover_height: 920
zoomable_images: true
review_eyebrow: "Infrastructure benchmark"
research_scope: "SemiAnalysis Dec 27, 2026 EC2 replay preview (via TIKR/Yahoo Finance and 24/7 Wall St., original X status 2136913973920305333 returned 404 on Dec 28, 2026), Phoronix 10-page AWS EC2 4xlarge benchmark (July 13, 2026), SemiAnalysis AgentX v1.0 methodology, AMD PACE-Agent v0.2.0 technical blog (Dec 23, 2026), Intel Q3 2026 earnings release (Oct 29, 2026), and AMD EC2 C9a preview announcement (Nov 30, 2026)"
scope_note: "SemiAnalysis's 19% vs 30% figures come from a preview post that omitted instance generations, sample size, and Arm results, and the X link returned 404 on December 28, 2026. Independent EC2 measurements in this analysis come from Phoronix's July 2026 120-benchmark suite across m8a.4xlarge, m8i.4xlarge, and m9g.4xlarge."
dek: "Replaying recorded AI coding-agent sessions on AWS EC2 gave host machines 19% of rollout time on AMD EPYC and 30% on Intel Xeon. Here is the 1.83x CPU-time math behind those shares, how Phoronix's 120-benchmark EC2 suite explains the gap through AWS core allocation, and how to pick or test instances for your own agent fleet."
key_takeaways:
  - "Under identical LLM wait times, a machine-time share increase from 19% (AMD EPYC) to 30% (Intel Xeon) implies roughly 1.83x longer host CPU execution and +15.7% longer end-to-end rollout duration."
  - "SemiAnalysis's December 27 preview omitted exact EC2 instance generations, physical-core counts, sample size, hourly cost, and where Arm instances landed; the original X status returned HTTP 404 on December 28, 2026."
  - "In Phoronix's 120+ independent Linux benchmarks on 16-vCPU AWS EC2 4xlarge instances, AWS Graviton5 (m9g.4xlarge) ran ~19% faster than Intel Xeon 6 Granite Rapids (m8i.4xlarge), and AMD EPYC Turin (m8a.4xlarge) ran ~17% faster than Graviton5."
  - "A major share of Intel's EC2 deficit comes from AWS instance sizing: m8a.4xlarge and m9g.4xlarge provide 16 physical cores with no SMT, while m8i.4xlarge supplies 8 physical cores plus Hyper-Threading."
  - "For Linux-compatible coding sandboxes, AWS Graviton5 ($0.783/hr) competes closely with AMD EPYC Turin ($0.974/hr) on code compilation and leads on performance per dollar."
article_toc:
  - id: "semianalysis-coding-agent-replay"
    label: "19% vs 30% Replay Math"
  - id: "phoronix-ec2-benchmarks"
    label: "Phoronix EC2 Benchmarks"
  - id: "why-coding-agents-stall-on-cpu"
    label: "Why Agents Stall on CPU"
  - id: "deterministic-agent-replay"
    label: "Trace Replay Method"
  - id: "epyc-vs-xeon-market-share"
    label: "Market Share & Demand"
  - id: "ec2-selection-guide"
    label: "EC2 Selection Guide"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/qwen3-0-6b-cpu-benchmark/"
    title: "Qwen3-0.6B CPU Benchmark"
    description: "Thread-by-thread CPU decode behavior and L3 cache limits on AMD EPYC hardware."
  - url: "/tutorials/coding-agents-finops-cost-per-successful-task/"
    title: "Coding Agents Enter the FinOps Era"
    description: "Cost per successful task, verification loops, and trace-level spend accounting."
---
When SemiAnalysis replayed recorded AI coding-agent sessions command for command on Amazon EC2, host machine execution took 19% of each rollout on AMD EPYC and 30% on Intel Xeon. That preview, published on X on December 27, 2026 and quickly picked up by financial outlets covering the Intel AMD AI coding benchmark, puts server CPUs back at the center of any serious **AMD EPYC vs Intel Xeon benchmark** evaluation.

Stock-market summaries read the 19% and 30% shares as a 1.58x gap and stopped there. Holding model wait time constant changes the math: a jump from 19% to 30% of total rollout time implies roughly 1.83x longer raw CPU execution on Intel Xeon and a 15.7% increase in total wall-clock session time. More importantly, independent Amazon EC2 testing by Phoronix across 120+ Linux benchmarks shows that equal-vCPU cloud comparisons mix silicon speed with an AWS provisioning split: 16 full physical cores on AMD EPYC and AWS Graviton5 against 8 physical cores with Hyper-Threading on Intel Xeon 6.

## AMD EPYC vs Intel Xeon benchmark: what SemiAnalysis's 19% vs 30% replay means {#semianalysis-coding-agent-replay}

In SemiAnalysis's December 27, 2026 preview, replaying the same recorded coding-agent commands across x86 and Arm EC2 instances produced a machine-time share ranging from 19% on AMD EPYC to 30% on Intel Xeon. Because the agent executed identical tool commands while waiting on the same recorded model behavior, the wider share reflects slower host execution on the tested Xeon instance.

Reporting from [TIKR and Yahoo Finance](https://www.tikr.com/blog/ai-coding-agents-spend-very-different-machine-time-on-intel-and-amd-chips-per-semianalysis-thats-bad-news-for-intel) and [24/7 Wall St.](https://247wallst.com/investing/2026/12/28/amd-stock-is-up-125-in-2026-and-a-new-ai-agent-test-hands-it-another-win-over-intel/) preserved SemiAnalysis's exact preview wording: *"Same agent work, very different machine time. The machine's share of a rollout ranged from 19% on AMD EPYC to 30% on Intel Xeon."* When we checked the linked X post (`status/2136913973920305333`) on December 28, 2026, X returned HTTP 404, leaving those contemporaneous quotes as the available record until SemiAnalysis publishes the full study.

### Fixed-model-wait math: why 19% vs 30% equals 1.83x CPU time {#fixed-model-wait-math}

Dividing 30% by 19% gives 1.58x, which understates the actual CPU speed difference because total rollout time—the denominator—grows as the CPU slows down. Under a command-for-command replay where non-machine wait time `M` (LLM inference plus network round trips) stays fixed at 100 units:

- **AMD EPYC (19% share):** `T_EPYC / (100 + T_EPYC) = 0.19`, so host execution takes **23.46 units** and total rollout length is **123.46 units**.
- **Intel Xeon (30% share):** `T_Xeon / (100 + T_Xeon) = 0.30`, so host execution takes **42.86 units** and total rollout length is **142.86 units**.
- **Implied gap:** Intel Xeon spends `42.86 / 23.46 = 1.827x` (**1.83x**) as much raw machine time on the same tool commands, stretching end-to-end wall-clock duration by `142.86 / 123.46 - 1 = +15.7%`.

The chart at the top of this page puts both rollouts on that normalized scale (model wait = 100). This derivation assumes non-machine wait time stays identical across both replays; any async overlap between LLM streaming and tool execution would narrow the implied ratio slightly.

For teams tracking [cost per successful coding-agent task](/tutorials/coding-agents-finops-cost-per-successful-task/), that 15.7% wall-clock stretch matters in two ways. It extends interactive developer wait time on every multi-step fix, and it holds rented sandbox instances—and any attached idle concurrency slots—open longer per merged pull request.

### What the SemiAnalysis preview did not disclose {#semianalysis-undisclosed-variables}

The 19% vs 30% headline is an early preview; five details needed for a procurement decision were missing from the December 27 post:

1. **Exact EC2 instance families and CPU generations:** Whether the test paired 5th Gen EPYC Turin (`m8a`/`c8a`) or preview 6th Gen EPYC Venice (`c9a`) against Intel Xeon 6 Granite Rapids (`m8i`/`c8i`) or older 4th/5th Gen Xeon (`m7i`/`c7i`).
2. **Physical cores per vCPU:** As Phoronix's EC2 benchmarks below demonstrate, AWS assigns full physical cores per vCPU on modern AMD and Graviton families while using Hyper-Threading sibling threads on Intel `m8i`.
3. **Arm / AWS Graviton placement:** SemiAnalysis stated it replayed the sessions on both x86 and Arm EC2 instances, but did not report where AWS Graviton landed inside the 19%–30% band.
4. **Workload mix and sample size:** No breakdown between C++/Rust compilation, Python test suites, grep/regex search, and container startup, nor total session count.
5. **Hourly cost normalization:** A faster instance that costs 15%–24% more per hour can tie or lose on cost per rollout depending on how large the CPU share is.

## AMD EPYC vs Intel Xeon 6 on AWS EC2: 120+ Phoronix benchmarks {#phoronix-ec2-benchmarks}

In independent AWS EC2 testing published by [Phoronix](https://www.phoronix.com/review/graviton5-epyc-xeon) on July 13, 2026, AMD 5th Gen EPYC Turin (`m8a.4xlarge`) delivered the highest overall raw speed across 120+ Linux benchmarks, finishing ~17% ahead of AWS Graviton5 (`m9g.4xlarge`), which in turn ran ~19% faster than Intel Xeon 6 Granite Rapids (`m8i.4xlarge`). Combining those two reported geometric-mean steps places `m8a.4xlarge` roughly 39% ahead of `m8i.4xlarge` on the same 16-vCPU, 64 GB memory tier.

Michael Larabel ran every instance on Ubuntu 26.04 LTS with Linux kernel 7.0 and GCC 15.2, alongside a fourth Graviton4 (`m8g.4xlarge`) baseline. Because all four are current AWS general-purpose `4xlarge` options with identical vCPU and RAM quotas, they offer the clearest public baseline for what coding-agent sandboxes experience on EC2 today.

| EC2 Instance | Processor | Physical Cores / vCPUs | Memory | On-Demand Rate (July 2026) | Geo-Mean Index (`m8i` = 100) |
|---|---|---|---|---:|---:|
| `m8a.4xlarge` | AMD 5th Gen EPYC Turin (9R45, up to 4.5 GHz) | 16 physical cores (no SMT) / 16 vCPUs | DDR5-6400 (64 GB) | $0.97376 / hr | ~139 (+17% vs `m9g`) |
| `m9g.4xlarge` | AWS Graviton5 (Arm Neoverse-V3) | 16 physical cores (no SMT) / 16 vCPUs | DDR5-8800 (64 GB) | $0.78272 / hr | 119 (+19% vs `m8i`) |
| `m8i.4xlarge` | Intel Xeon 6 Granite Rapids (6975P-C, 3.9 GHz all-core) | 8 physical cores + HT / 16 vCPUs | DDR5-7200 (64 GB) | $0.84672 / hr | 100 (baseline) |

*Specifications, US on-demand hourly rates at test time, and geometric-mean deltas from Phoronix's July 13, 2026 review (`m8a.4xlarge`, `m9g.4xlarge`, `m8i.4xlarge`). The ~139 index compounds Phoronix's reported +19% (`m9g` vs `m8i`) and +17% (`m8a` vs `m9g`) geometric-mean gains.*

<img src="/images/amd-epyc-vs-intel-xeon-benchmark/ec2-4xlarge-benchmarks.png" alt="Horizontal bar chart of Phoronix 120+ Linux benchmarks on AWS EC2 4xlarge 16-vCPU instances indexed to Intel Xeon 6 m8i.4xlarge at 100: AWS Graviton5 m9g.4xlarge scores 119 at $0.783/hr with 16 physical cores, and AMD EPYC Turin m8a.4xlarge scores 139 at $0.974/hr with 16 physical cores, while m8i.4xlarge uses 8 physical cores plus Hyper-Threading at $0.847/hr" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Phoronix's 120+ benchmark geometric mean alongside physical core allocation and on-demand hourly rates on AWS EC2 4xlarge instances (July 2026). Source: Phoronix.*

### Code compilation, regex, JSON, and database breakdown {#workload-breakdown}

Across the specific Linux workloads that mirror coding-agent tool calls, Phoronix's 10-page breakdown splits cleanly by workload:

- **Code compilation (Page 5):** Build times were a toss-up between AMD EPYC Turin (`m8a.4xlarge`) and AWS Graviton5 (`m9g.4xlarge`) depending on the codebase. Graviton5 led Rust compilation (Wasmer) and won performance per dollar thanks to its $0.78272/hr rate. Intel Xeon 6 (`m8i.4xlarge`) typically finished last.
- **Regex processing (Page 6):** Phoronix specifically flagged regex benchmarks as recommended by NVIDIA for modern agentic AI CPU workloads. AMD EPYC Turin won most regex tests, while Intel Xeon 6 Granite Rapids remained competitive in single-threaded regex cases.
- **JSON parsing and serialization (Page 3):** Both x86 chips led `simdjson` via hand-tuned AVX-512 paths where Arm optimization is still catching up. In ByteDance's Sonic JSON, Graviton5 led decoding while AMD EPYC Turin reclaimed encoding and overall throughput.
- **Databases and caching (Page 7):** AMD EPYC Turin led PostgreSQL and Pogocache; Graviton5 led in-memory CockroachDB benchmarks, aided by its DDR5-8800 memory bandwidth.

### The AWS EC2 physical-core vs Hyper-Threading caveat {#ec2-core-caveat}

Phoronix emphasizes a structural caveat that applies directly to any cloud **AMD EPYC vs Intel Xeon benchmark**: on `m8i.4xlarge`, AWS pairs 8 physical Intel Xeon 6 Granite Rapids cores with Hyper-Threading sibling threads to expose 16 vCPUs at $0.84672/hr. On `m8a.4xlarge` ($0.97376/hr) and `m9g.4xlarge` ($0.78272/hr), AWS assigns 16 dedicated physical cores with no SMT.

That provisioning choice explains why `m8i.4xlarge` held its own on single-threaded regex and AVX-512 `simdjson` tests yet dropped to last place on parallel code compilation and linear algebra (`libxsmm`). Two SMT threads sharing one physical core contend for execution ports, L1/L2 caches, and front-end bandwidth during `cargo build`, `gcc -j16`, or parallel `pytest` runs. For an AWS buyer renting by vCPU size, the deficit shows up directly on the bill; at the silicon level, an equal-vCPU EC2 test compares 16 physical Zen 5 cores against 8 physical Granite Rapids cores with SMT.

## Why AI coding agents stall on server CPUs {#why-coding-agents-stall-on-cpu}

AI coding agents stall on server CPUs because every turn pauses for synchronous host execution—file search, dependency installs, compilation, and test suites—before the next model request can be sent. As GPU serving engines push KV cache hit rates above 95%, host CPU tool time moves from background noise directly onto the session's critical path.

SemiAnalysis's open [AgentX v1.0 methodology](https://inferencex.semianalysis.com/infx/agentx) documents the exact request shape across 393 real opt-in Claude Code sessions (each with at least 20 requests and up to 10 concurrent subagents):

- **142k median input tokens per request** paired with **444 median output tokens per request**.
- **95.4% median KV cache hit rate**, meaning inference engines only prefill the fresh tool outputs and instructions each turn without reprocessing the entire repository context.
- **44% of sessions spawn parallel subagents**, creating bursts of concurrent repository reads, edits, and command executions on the host sandbox.

Every time an agent harness runs `git grep`, compiles a binary, or executes an integration test—such as the synchronous CLI debugging loops examined in our [AI coding agent Ruby debugging analysis](/tutorials/ai-coding-agent-debugging-ruby/)—the LLM sits idle until stdout returns. That runtime split is why production deployments separate model APIs from a dedicated [agent harness runtime](/tutorials/agent-framework-harness-runtime-production/), and why [agent harness benchmarks](/tutorials/harnessdev-agent-harness-benchmark/) increasingly treat sandbox execution speed as a first-class systems variable alongside model intelligence. On pure CPU workloads such as local small-model decoding, we have already seen how [AMD EPYC cache capacity and thread scaling](/tutorials/qwen3-0-6b-cpu-benchmark/) set hard ceilings; in agentic coding, the same host CPU layer bottlenecks build-test-fix loops even when the LLM itself runs on remote GPUs.

## AI coding agent CPU benchmark: how to run deterministic trace replay {#deterministic-agent-replay}

Measuring an **AMD EPYC vs Intel Xeon benchmark** on live coding agents is unreliable unless you replay a fixed trace, because stochastic token generation changes which files and commands the agent invokes on each run. Replaying recorded tool commands isolates hardware latency from model path drift.

On December 23, 2026, AMD Research and Advanced Development released [AMD PACE-Agent v0.2.0](https://www.amd.com/en/developer/resources/technical-articles/2026/amd-pace-agent.html), an open-source profiling and replay harness that illustrates how severe live variance is. Across 25 live WebVoyager runs of the same task, AMD measured two distinct execution paths, context lengths spanning 5.4K to 17K tokens, and nearly 3x variation in end-to-end latency. Because this comes from AMD's own developer blog, it serves as methodological evidence on trace replay while offering no independent cross-vendor CPU numbers.

PACE-Agent handles path variance in two stages:

```bash
# 1. Sample N live runs and capture the statistically modal trajectory
pace-agent profile --benchmark testgen --config run.json --characterize 10 --trace --out runs/repo-trace

# 2. Replay only CPU tool and sandbox steps on each candidate EC2 host
pace-agent replay runs/repo-trace/ --scope tools,sandbox --platform cpu
```

The `--scope` flag separates `llm`, `tools`, and `sandbox` timing so teams can hold model latency fixed while comparing `m8a.4xlarge`, `m8i.4xlarge`, and `m9g.4xlarge` on identical builds and test suites. Even without PACE-Agent, engineering teams can capture their own repository's recorded shell command sequence from 20–50 real coding-agent pull requests and replay those commands sequentially with fixed inter-command sleep intervals representing observed API latency.

## AMD EPYC vs Intel Xeon market share: why CPU demand hit 15-year highs {#epyc-vs-xeon-market-share}

Agentic workflows drove server CPU demand to 15-year highs in Q3 2026, lifting both Intel's Data Center and AI revenue (+78% YoY to $7.3 billion) and AMD's x86 server CPU shipment share to a record 35.5%. Supply scarcity kept slower instances selling in late 2026, though buyers gain leverage as capacity catches up.

In [Intel's Q3 2026 financial release](https://www.intc.com/news-events/press-releases/detail/1786/intel-reports-third-quarter-2026-financial-results) (October 29, 2026), total revenue reached $16.5 billion (+21% YoY), with CFO David Zinsner noting Intel's strongest data center revenue growth in 15 years. CEO Lip-Bu Tan wrote that Intel's *"immediate priority is to unlock additional supply to meet extraordinary demand for our Xeon family."* Intel management told investors that modern AI deployments approach one CPU per GPU, up sharply from roughly one CPU per eight GPUs during traditional pre-training (reported by TIKR).

On the cloud demand side, TIKR noted that AWS AgentCore customers deployed twice as many agents in Q3 2026 as in the prior three quarters combined. According to 24/7 Wall St., AMD's share of x86 server CPU shipments climbed to 35.5% in Q3 2026 (up from 34.5% in Q2 and 27.8% a year earlier), while Intel's share declined from 72.2% to 64.5% (figures exclude Arm processors; AMD's total data center revenue rose 97% to $8.5 billion, a figure that includes Instinct AI GPUs). Looking into 2027, AWS announced the [Amazon EC2 C9a preview](https://newsroom.amd.com/news/6th-gen-epyc-power-amazon-ec2-c9a-instance-preview/) on November 30, 2026 using 6th Gen AMD EPYC ("Venice", Zen 6) CPUs—with AWS reporting up to 37% faster CPU AI inference than previous-generation C8a instances in vendor preview testing, pending independent third-party verification.

## AMD EPYC vs Intel Xeon 2026: how to pick EC2 instances for coding agents {#ec2-selection-guide}

For AWS coding-agent fleets in late 2026, pick AMD EPYC (`m8a`/`c8a`) when you need maximum x86 build speed and single-session responsiveness, pick AWS Graviton5 (`m9g`) when your Linux toolchain runs cleanly on Arm64 and cost per task dominates, and verify physical core count before deploying Intel Xeon 6 (`m8i`) for compile-heavy sandboxes.

| Sandbox Priority | Recommended EC2 Tier | Why It Fits | Main Trade-off |
|---|---|---|---|
| Fastest x86 builds & x86-only binaries | `m8a` / `c8a` (AMD EPYC Turin; evaluate `c9a` preview as GA lands) | 16 physical cores per 16 vCPUs; led Phoronix's 120+ geo-mean and regex/PostgreSQL workloads | Highest hourly rate ($0.974/hr on `m8a.4xlarge`, ~24% above `m9g.4xlarge`) |
| Best performance per dollar on Linux | `m9g` (AWS Graviton5, Arm64) | 16 physical cores, DDR5-8800, competitive code compilation (led Rust/Wasmer), $0.783/hr (~8% below `m8i`) | Linux-only Arm64; requires Arm-compatible Docker images, wheels, and native deps |
| Existing x86 Windows / AVX-512 single-thread or committed Intel reservations | `m8i` (Intel Xeon 6 Granite Rapids) | Competitive in single-threaded regex and AVX-512 `simdjson`; cheaper hourly rate ($0.847/hr) than `m8a` | Half the physical cores (8 cores + HT at `4xlarge`); trailed in parallel compilation and overall geo-mean |

Before signing a Savings Plan or migrating an agent sandbox pool, compare your host CPU hourly spend against your [cloud GPU and token costs](/tutorials/cloud-gpu-prices/) and run a three-step check:

1. **Measure your own machine-time share first.** Log wall-clock duration for every LLM API call versus every local shell/build/test tool call across 50 real sessions. If host execution is under 10% of session time, CPU swaps barely move end-to-end latency.
2. **Replay identical commands across `m8a`, `m9g`, and `m8i`.** Pin the model response latency (or replay tool commands offline) so path randomness does not corrupt the timing comparison.
3. **Price per completed rollout.** Multiply each instance's hourly rate by its measured total rollout duration—an instance that costs 15% more per hour still saves money if it finishes parallel test suites fast enough to pack more rollouts per host, or if shorter waits cut developer idle time.

## References {#references}

1. Michael Larabel, Phoronix, *Graviton5 Outperforming Intel Xeon Granite Rapids But Falls Short Of AMD EPYC Turin* (10-page AWS EC2 4xlarge benchmark), July 13, 2026: [https://www.phoronix.com/review/graviton5-epyc-xeon](https://www.phoronix.com/review/graviton5-epyc-xeon)
2. Rexielyn Diaz, TIKR (syndicated on Yahoo Finance), *AI Coding Agents Spend "Very Different Machine Time" on Intel and AMD Chips, per SemiAnalysis* (contemporaneous quotes of SemiAnalysis's Dec 27, 2026 X preview), December 27, 2026: [https://www.tikr.com/blog/ai-coding-agents-spend-very-different-machine-time-on-intel-and-amd-chips-per-semianalysis-thats-bad-news-for-intel](https://www.tikr.com/blog/ai-coding-agents-spend-very-different-machine-time-on-intel-and-amd-chips-per-semianalysis-thats-bad-news-for-intel)
3. SemiAnalysis InferenceX, *AgentX v1.0 Methodology and Datasets*, accessed December 28, 2026: [https://inferencex.semianalysis.com/infx/agentx](https://inferencex.semianalysis.com/infx/agentx)
4. AMD Research and Advanced Development, *AMD PACE Agent: Deterministic Agentic AI Evaluation Across Platforms* (v0.2.0), December 23, 2026: [https://www.amd.com/en/developer/resources/technical-articles/2026/amd-pace-agent.html](https://www.amd.com/en/developer/resources/technical-articles/2026/amd-pace-agent.html)
5. Intel Corporation, *Intel Reports Third-Quarter 2026 Financial Results*, October 29, 2026: [https://www.intc.com/news-events/press-releases/detail/1786/intel-reports-third-quarter-2026-financial-results](https://www.intc.com/news-events/press-releases/detail/1786/intel-reports-third-quarter-2026-financial-results)

