---
layout: article-sky
article_variant: research-review
lang: en
title: "MiniMax M4 Benchmark vs Opus 5.5, MSA2 SSD Offload & Open Weights"
seo_title: "MiniMax M4 Benchmark vs Opus 5.5, MSA2 & Open Weights"
description: "MiniMax M4 benchmark audit: 27/30 open-weight leads, 0/30 overall SOTA, Plotly test, MSA2 + MFlashKV 4 KiB SSD offload on Ascend 950DT, and open weights."
keywords: "minimax m4 benchmark, minimax m4, minimax m4 vs opus 5.5, minimax sparse attention, minimax m4 open source"
tags: [minimax, open-weights, benchmarks, moe, sparse-attention, inference]
categories: [frontier-research]
permalink: /tutorials/minimax-m4-benchmark/
thumbnail: "/images/minimax-m4-benchmark/cover.jpg"
og_image: "/images/minimax-m4-benchmark/cover.jpg"
date: 2026-12-04
last_modified_at: 2026-12-04
author_name: "AgentsPulse Editorial Team"
cover_alt: "MiniMax M4 official benchmark bar charts across six agentic tasks paired with Huawei Ascend 950DT versus NVIDIA GB300 and GB200 per-chip decoding throughput curves"
cover_width: 1200
cover_height: 630
zoomable_images: true
review_eyebrow: "Benchmarks & architecture"
research_scope: "MiniMax M4 launch blog & 78-page technical report (Dec 3, 2026) · Hugging Face MiniMaxAI API & OpenRouter model metadata (Dec 5, 2026) · Plotly DataAnalyticsBench independent run · Hacker News developer thread"
scope_note: "We did not self-host MiniMax M4 because its weights are not yet public. The 30-benchmark comparison, MSA2/MFlashKV specifications, and Ascend 950DT throughput figures come from MiniMax's technical report and launch post (which cite SemiAnalysis InferenceX for NVIDIA GB200/GB300 peers); data-analysis accuracy, cost, and speed come from Plotly's independent OpenRouter run; pricing and context limits are verified against OpenRouter's live API."
dek: "MiniMax M4 posts the top open-weight score on 27 of 30 launch benchmarks while winning zero overall against Claude Opus 5.5, Fable 5.2, GPT-6.2 Sol, and Gemini 4 Neon. Beneath the scores sits a 2.74T MoE co-designed around 4 KiB SSD-aligned sparse attention (MSA2 + MFlashKV) for domestic HBM-constrained accelerators—and weights that are still not on Hugging Face."
key_takeaways:
  - "Across MiniMax's 30-benchmark table (all M4 scores run at max reasoning effort), M4 leads Kimi K3.1 Pro, DeepSeek-V4.1-Flash-1017, and GLM-5.3 on 27 tasks, loses to open peers on Terminal Bench 4.1 (56.6 vs Kimi 68.2), PMPP-Hard (85.5 vs 86.9), and GDPx v1.0 (5.3 vs 6.3), and posts 0 overall wins against proprietary frontier models."
  - "Appendix B of the 78-page technical report flags protocol differences inside the headline table: M4's Code Arena WebDev score (1725.0) uses AutoEval while peer scores use human votes, Terminal Bench Science configurations vary by model, and Code++ runs across three different coding harnesses."
  - "In Plotly's independent 43-question DataAnalyticsBench run over OpenRouter, MiniMax M4 scored 41/43 (95%, tied #10 of 63 models) at $3.52 per run and a 50-second median—3.7x faster than MiniMax M3.1 Flash at the same score, yet outside the cost-accuracy frontier set by Tencent Hy4 (42/43 for $2.11) and GPT-6.1 Sol (43/43 for $2.61)."
  - "MSA2 applies 128-to-1 shared-KV Multi-Query Attention with 192-dim rotary-free values and 16-token blocks (4 KiB in FP8), letting MFlashKV overlap asynchronous SSD KV reads across a 2-layer lookahead window and reach 1,589 tok/s per chip at 100 tok/s per user on Huawei Ascend 950DT."
  - "As of December 5, 2026, no MiniMax-M4 weights exist on Hugging Face; MiniMax cites ongoing internal and third-party safety evaluations and plans a release within weeks, while serving the model via API at $0.80 input / $3.10 output / $0.05 cached input per million tokens with always-on reasoning."
article_toc:
  - id: "minimax-m4-vs-opus-5-5-and-open-weight-peers"
    label: "Benchmarks vs Opus 5.5 & Peers"
  - id: "minimax-m4-independent-benchmark-plotly"
    label: "Independent Plotly Cost & Speed"
  - id: "minimax-sparse-attention-msa2-mflashkv-architecture"
    label: "MSA2 & MFlashKV Architecture"
  - id: "minimax-m4-ascend-950dt-vs-gb300-throughput"
    label: "Ascend 950DT vs GB300 Math"
  - id: "minimax-m4-open-source-weights-pricing-and-effort-cost"
    label: "Open Weights, Pricing & Effort"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/kimi-k3-1-pro/"
    title: "Kimi K3.1 Pro"
    description: "MiniMax M4's closest open-weight rival on Terminal Bench 4.1, PMPP-Hard, and GB300 serving curves."
  - url: "/tutorials/qwen-4-35b-a3b-benchmarks/"
    title: "Qwen 4 35B A3B Benchmarks"
    description: "Another December 2026 open-weight MoE using block-sparse attention and SSD offloading, scaled for single-GPU local runs."
  - url: "/tutorials/claude-opus-5-5-pricing/"
    title: "Claude Opus 5.5 Pricing"
    description: "Effort-level token cost analysis for the proprietary model MiniMax M4 targets across finance and agentic benchmarks."
---

**MiniMax M4 benchmark** results from MiniMax's December 3, 2026 release split sharply along two lines: across 30 tasks in the 78-page technical report, the 2.74-trillion-parameter Mixture-of-Experts model (66B active per token, 1M context, native image and video input) leads open-weight rivals on **27 benchmarks**, yet wins **zero** overall against [Claude Opus 5.5](/tutorials/claude-opus-5-5-pricing/), [Claude Fable 5.2](/tutorials/claude-fable-5-2/), [GPT-6.2 Sol](/tutorials/gpt-6-2-benchmarks/), and [Gemini 4 Neon](/tutorials/gemini-4-neon-benchmarks/). The gap is narrowest in institutional finance, analog circuit design, and desktop computer use, and widest in multi-file repository engineering, where M4 trails Opus 5.5 by 28.5 points on SWE-Marathon v1.2 (44.0 vs 72.5).

Equally consequential for teams evaluating M4 today is what sits outside the headline bar charts. Despite being billed as an open-weight model, no MiniMax-M4 weights are on Hugging Face as of December 5, 2026—MiniMax says release awaits internal and third-party safety reviews over the coming weeks—and API reasoning is forced on at $0.80 input / $3.10 output per million tokens. Meanwhile, the architecture itself is built around a specific hardware constraint: cutting per-token KV cache 4x via **MiniMax Sparse Attention 2 (MSA2)** and streaming cold history from NVMe SSDs via **MFlashKV** so a 2.74T model can run at high concurrency on HBM-limited domestic accelerators such as Huawei's Ascend 950DT.

| Specification | MiniMax M4 verified figure | Source & caveat |
|---|---|---|
| Release & weights status | Announced Dec 3, 2026; weights not yet on Hugging Face (expected within weeks after safety review) | Official blog, GitHub README, HF API (Dec 5, 2026) |
| Parameters & context | 2.74T total, 66B active/token, 68 layers (4 dense + 64 MoE), 1M input / 524,288 max output | Technical report Section 4.2, OpenRouter API |
| MoE & vision pathway | 384 routed experts (top-4) + 1 shared expert (dim 5,120); 631M 32-layer ViT with 3D RoPE | Technical report Sections 2.2, 2.4.1, 4.2 |
| Official benchmark tally (Max effort) | 27/30 open-weight leads; 0/30 overall SOTA; loses to Kimi K3.1 Pro on Terminal Bench 4.1 (56.6 vs 68.2) | Technical report Table 2 & Appendix B |
| Independent benchmark (Plotly) | 41/43 (95%, tied #10/63) on DataAnalyticsBench; $3.52/run; 50 s median (~156 tok/s) | Plotly blog (Dec 3, 2026, single run on OpenRouter) |
| Reported serving peak | 1,589 tok/s per chip at 100 tok/s per user on Huawei Ascend 950DT | Technical report Fig. 1 (NVIDIA peers from SemiAnalysis) |
| Hosted API pricing | $0.80 input / $3.10 output / $0.05 cached input per 1M tokens; reasoning always on | MiniMax API docs & OpenRouter (`minimax/minimax-m4`) |

## MiniMax M4 vs Opus 5.5, Kimi K3.1 Pro, and DeepSeek V4.1 {#minimax-m4-vs-opus-5-5-and-open-weight-peers}

In MiniMax's Table 2 (evaluated at `max` reasoning effort), **MiniMax M4 vs Opus 5.5** is a story of domain parity paired with a wide coding deficit: M4 surpasses Opus 5.5 on Frontier Finance (64.1 vs 57.2), matches it on Tax Agent Bench (44.5) and YC-Bench ($2.9M net worth), and sits within 1.8 points on OSWorld v2.1 (80.0 vs 81.8), while trailing Opus 5.5 by 13.9 to 36.2 points across core repository coding suites (FrontierCode-AA 2.0, SWE-Marathon v1.2, Frontier SWE-v2, and Code++). Against open-weight peers—[Kimi K3.1 Pro](/tutorials/kimi-k3-1-pro/), DeepSeek-V4.1-Flash-1017, and GLM-5.3—M4 leads 27 of 30 rows, losing only on Terminal Bench 4.1 (56.6 vs Kimi's 68.2), PMPP-Hard (85.5 vs Kimi's 86.9), and GDPx v1.0 (5.3 vs Kimi's 6.3 and DeepSeek's 5.4).

| Benchmark | Domain | MiniMax-M4 (Open) | Kimi K3.1 Pro (Open) | DeepSeek-V4.1-Flash (Open) | Claude Opus 5.5 (Prop.) | Claude Fable 5.2 (Prop.) | Gemini 4 Neon (Prop.) |
|---|---|---:|---:|---:|---:|---:|---:|
| FrontierCode-AA 2.0 | Agentic coding | 33.0 | 25.5 | 28.2 | 46.9 | **48.8** | 44.4 |
| Terminal Bench 4.1 | Terminal agent | 56.6 | **68.2** | 32.3 | 59.1 | 61.6 | 65.2 |
| SWE-Marathon v1.2 | Long-horizon SWE | 44.0 | 39.2 | 29.2 | 72.5 | **73.3** | 58.3 |
| Frontier SWE-v2 | Repo issue fixing | 38.8 | 34.4 | 33.9 | 62.3 | **69.9** | 62.4 |
| Code Arena (WebDev)* | Frontend eval | 1725.0* | 1682.0 | 1661.0 | 1818.0 | **1819.0** | 1759.0 |
| FrontierCS 2 (FCI) | Research / CS | 46.6 | 32.0 | 26.1 | 53.0 | — | **56.3** |
| Posttrain Bench v1.2 | Post-training RSI | 38.2 | 36.5 | 30.5 | 43.8 | **44.6** | 40.6 |
| PMPP-Hard | GPU kernel eng. | 85.5 | **86.9** | 85.5 | **86.9** | — | 85.5 |
| Agent Arena | General agent | 1194.0 | 1146.0 | 1104.0 | 1350.0 | **1433.0** | 1313.0 |
| OSWorld v2.1 | Computer use | 80.0 | 79.6 | 69.3 | 81.8 | **89.3** | — |
| GDPx v1.0 | Broad tasks | 5.3 | 6.3 | 5.4 | 11.9 | **16.4** | 10.1 |
| Razavi-Bench | Analog circuits | 94.3 | 84.8 | 77.3 | **97.7** | 95.8 | 97.5 |
| Frontier Finance | Finance | 64.1 | 56.8 | 57.4 | 57.2 | — | **66.6** |
| Finance Agent v2 | Financial research | 66.7 | 61.5 | 62.9 | 67.9 | **69.5** | 68.6 |

*Source: MiniMax-M4 Technical Report, Table 2 (p. 55) and Appendix B (p. 76). Bold marks the highest score in each row among shown models; dashes indicate unreported results. \*Code Arena WebDev uses AutoEval for MiniMax-M4 and human votes for peers.*

<img src="/images/minimax-m4-benchmark/benchmarks-overview.jpg" alt="MiniMax M4 official six-panel agentic benchmark bar charts comparing MiniMax M4 against Kimi K3.1, DeepSeek V4.1, GLM 5.3, Gemini 4 Neon, GPT-6.2 Sol, Claude Opus 5.5, and Claude Fable 5.2 across FrontierCode-AA 2.0, Code Arena WebDev, Agent Arena, Posttrain Bench v1.2, Finance Agent v2.1, and Design Arena HTML" width="1600" height="1046" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Official six-panel benchmark overview from MiniMax's launch announcement: M4 leads open-weight peers on all six panels while proprietary models hold the top score on each. Source: [MiniMax M4 Launch Blog](https://www.minimax.io/blog/m4).*

Three protocol caveats disclosed in Appendix B (p. 76) matter before quoting these margins as apples-to-apples rankings:

- **Mixed human and automated scoring on Code Arena**: MiniMax-M4's 1725.0 WebDev rating came from AutoEval, whereas every peer score on the same row came from human preference votes as of December 3, 2026.
- **Different agent harnesses on internal and science suites**: On `Code++ (Internal)` (50 tasks, 8 runs), Gemini 4 Neon ran on Antigravity CLI, GPT-6.2 Sol ran on Codex, and the remaining models ran on Claude Code. On `Terminal Bench Science` (M4 42.9 vs Kimi 38.1), MiniMax explicitly notes that "evaluation configurations vary by model."
- **Uncontrolled token budgets at `max` effort**: Table 2 reports M4 at maximum reasoning effort without normalizing output tokens across competitors—a significant lever given how steeply M4 scales output length at higher effort settings.

MiniMax's own conclusion (Section 7, p. 64) stays unusually candid about the gap: it acknowledges that a substantial software-engineering margin remains relative to top proprietary models, and adds that M4 still needs tighter control over fine-grained expert requirements and stronger consistency between the artifacts it generates and the claims it makes about them.

<p><strong>Testing M4 against Opus 5.5 and Kimi K3.1 on one bill.</strong> MiniMax's benchmark lead shifts sharply by domain—strong in finance and computer use, behind on multi-file coding—so routing each workflow to the right model matters more than picking one default. If you want to benchmark <code>MiniMax-M4</code> alongside Claude, GPT-6, and Gemini models under one API key, a unified gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=minimax-m4-benchmark" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> lists MiniMax-M4 in its model catalog as an option.</p>

## MiniMax M4 independent benchmark: Plotly DataAnalyticsBench cost and speed {#minimax-m4-independent-benchmark-plotly}

In the first full independent agentic evaluation published on launch day—Plotly's 43-question **DataAnalyticsBench** run via OpenRouter defaults—MiniMax M4 passed **41 of 43 questions (95%)** for **$3.52 per full run** at a median of **50 seconds per question** (~156 tok/s writing speed, sub-second time to first token, 20 tool calls on average). That places M4 in a seven-way tie for **10th out of 63 models**, matching MiniMax's own much smaller M3.1 Flash on accuracy while cutting median wall-clock time by **3.7x** (50 seconds vs 3 minutes 5 seconds) and using roughly one-sixth as many tokens.

| Model | Lab | Score (of 43) | Full-run cost | Median time / question | Open weights status |
|---|---|---:|---:|---:|---|
| MiniMax M4 | MiniMax | 41 / 43 | $3.52 | 50 s | Announced (not uploaded) |
| MiniMax M3.1 Flash | MiniMax | 41 / 43 | $4.09 | 3 m 05 s | Yes |
| Tencent Hy4 | Tencent | 42 / 43 | $2.11 | 117 s | Announced |
| Kimi K3.1 Pro | Moonshot AI | 42 / 43 | — | — | Yes |
| GPT-6.1 Sol | OpenAI | **43 / 43** | $2.61 | **18 s** | No |

*Source: [Plotly DataAnalyticsBench](https://plotly.com/blog/minimax-m4-plotly-data-analytics-bench/) (Dec 3, 2026). Single sample per model using provider defaults on OpenRouter.*

Where M4 dropped points is instructive. It went 20/20 on straightforward analytics, 5/5 on ambiguous queries, 5/5 on impossible requests, 3/3 on data-quality audits, and 5/5 on statistics traps—fixing both of M3.1 Flash's earlier mistakes—yet missed **2 of 5 "hidden needle" pattern questions** even after spending a median of 45 tool calls probing them. Plotly concludes that M4 does not join its cost-accuracy frontier because Tencent's Hy4 beat it by one question for $1.41 less ($2.11) and GPT-6.1 Sol solved all 43 for $2.61 in 18 seconds median. Note that Plotly runs one sample per model at default `max` reasoning effort, so dialing M4's effort down could shift cost and speed.

Early developer discussion on [Hacker News](https://news.ycombinator.com/item?id=50747624) (549 points, 189 comments) echoed that wait-and-see tone: engineers praised the technical report's depth on RL infrastructure and domestic chip serving, while several developers who used M2 and M3 locally cautioned that prior MiniMax checkpoints felt tuned toward benchmarks or leaked stray Chinese characters—issues that cannot be checked broadly until M4's weights ship. On a single prompt sweep across all five effort levels (`low` through `max`), Simon Willison noted that all outputs were strong, though `high` unexpectedly consumed more reasoning tokens than `xhigh` on that task.

## MiniMax Sparse Attention 2 (MSA2) and MFlashKV SSD offloading {#minimax-sparse-attention-msa2-mflashkv-architecture}

The engineering core of MiniMax M4 is **MiniMax Sparse Attention 2 (MSA2)** paired with **MFlashKV**, a model-storage co-design across all 68 attention layers that shrinks per-token KV cache memory **4x** versus the original MSA and offloads cold session history to NVMe SSDs without stalling attention kernels. Every layer uses 128 query heads sharing a single 256-dimensional KV head, selects 128 blocks of 16 tokens (a 2,048-token attention budget per query), and runs its block indexer **two layers ahead** so asynchronous SSD reads complete while intervening layers execute.

<img src="/images/minimax-m4-benchmark/msa2-architecture.jpg" alt="Figure 3 from the MiniMax-M4 technical report showing stacked MSA2 and MoE layers with 2-layer indexer lookahead, shared-KV MQA with RoPE and NoPE subspaces, 4x compressed index keys, and token-choice text routing versus expert-choice image routing" width="1600" height="1002" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*MSA2 and MoE block architecture: shared-KV MQA with rotary-free values, 4x compressed 2-layer lookahead indexer, and modality-separated MoE routing. Source: MiniMax-M4 Technical Report, Figure 3 (p. 5).*

Four tightly linked hardware constraints explain every architectural parameter in Section 2.1 and Section 3.1 of the report:

- **Shared-KV MQA with rotary-free values (`Hq=128`, `Hkv=1`, `dh=256`)**: Caching one shared 256-dim vector per token per layer cuts KV footprint 4x and keeps matrix-multiply tiles full across 128 query heads. Only 64 dimensions carry RoPE; the value vector reads solely from the remaining **192 non-rotary dimensions**. MiniMax chose this over DeepSeek-V4's VO-RoPE inverse rotation because BF16/FP8 outlier channels introduce irreversible rounding errors between the two rotations on self-attended positions.
- **16-token blocks aligned to a 4 KiB SSD page**: Earlier MSA used 128-token blocks (`k=16`) to preserve GPU arithmetic intensity. Shared-KV MQA decouples tile utilization from block length, letting MSA2 drop block size 8x to **16 tokens (`k=128`, still 2,048 tokens)**. In 8-bit KV cache format, `16 tokens × 256 dims × 1 byte = 4,096 bytes (4 KiB)`—matching one standard NVMe SSD page exactly and eliminating read amplification. At 1M context, 65,536 block IDs fit in 16 bits, packed alongside FP16 scores into single 32-bit TopK keys.
- **Compressed 2-layer lookahead indexer**: The Index Branch uses 16 query heads and 1 key head (`dI=128`), pooling every 4 consecutive index keys into one representative key (4x smaller index cache kept in HBM). For layer *n* (`n ≥ 2`), the indexer taps layer *n−2*'s post-attention residual stream, creating a scheduling window of **two MoE blocks and one attention block** before layer *n*'s Main Branch needs the blocks.
- **GPU-driven async SSD I/O (MFlashKV)**: Complete multi-turn KV histories live on local or remote SSDs while HBM retains compressed indices, pinned sink/local blocks, and hot cached blocks. A GPU submission kernel issues batched SSD reads and exits without a resident polling kernel; a separate completion kernel verifies data visibility right before attention executes. If an SSD read finishes late, attention waits rather than altering block selection.

<img src="/images/minimax-m4-benchmark/mflashkv-timeline.jpg" alt="Figure 11 from the MiniMax-M4 technical report illustrating the MFlashKV execution timeline across Main, Indexer, and I/O streams where layer n-2 triggers asynchronous SSD KV fetches that complete before layer n attention" width="1600" height="460" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*MFlashKV execution timeline: layer n-2's lookahead indexer dispatches asynchronous SSD KV loads so blocks land in reserved HBM slots before layer n attention begins. Source: MiniMax-M4 Technical Report, Figure 11 (p. 21).*

In kernel-only microbenchmarks (Figure 6, p. 12 and p. 14—explicitly excluding indexer compute and TopK selection, with each method using its native head config), MSA2 delivers **3.98x** BF16 forward, **1.54x** BF16 backward, **4.48x** FP8 prefill, and **8.00x** FP8 decode TFLOP/s relative to original MSA, outpacing QSA (used in [Qwen 4 35B A3B](/tutorials/qwen-4-35b-a3b-benchmarks/)), GLM DSA, and DeepSeek-V4-Pro CSA across all four workloads.

Outside attention, three architectural choices keep the 2.74T backbone trainable under tight memory and precision budgets: **modality-separated MoE routing** (text tokens use stateful per-expert bias balancing across 384 routed experts, while visual tokens from the 631M 3D-RoPE ViT use block-wise expert-choice routing so similar image patches cannot collapse onto a few hotspot experts); **1D block-scaled FP4 quantization-aware training (QAT)** for routed MoE experts from the 1M-context mid-training stage through RL so training, rollouts, and serving share one low-precision scheme; and a **5-layer dense DSpark draft model** (replacing pre-training's single MTP head, with stopped gradients) for speculative decoding.

## Huawei Ascend 950DT vs NVIDIA GB300 throughput: how the claim holds up {#minimax-m4-ascend-950dt-vs-gb300-throughput}

MiniMax's headline infrastructure claim—that 2.74T M4 running on Huawei's **Ascend 950DT** reaches **1,589 tok/s per chip at 100 tok/s per user**, matching or beating smaller open-weight peers on NVIDIA GB300 and delivering 3x the throughput of Kimi K3.1 on GB300—rests on a hardware-software mismatch that works in M4's favor, plus one important citation caveat. According to the Figure 1 inset, Ascend 950DT has half of GB300's HBM capacity (**144 GB vs 288 GB**), half its HBM bandwidth (**4 vs 8 TB/s**), **0.20x** its FP8 peak (**1 vs 5 PFLOP/s**), and **0.13x** its FP4 peak (**2 vs 15 PFLOP/s**).

Why can a chip with 13% of GB300's FP4 compute push 1,589 tok/s per chip on a 2.74T model? Three mechanisms stack together in Section 3.3:

1. **Low active compute and tiny KV footprint**: Only 66B parameters (~2.4% of 2.74T) activate per token in block-scaled FP4, while MSA2 + MFlashKV prevent 1M-context KV caches from crowding concurrent requests out of 144 GB HBM.
2. **Supernode-specific kernel fusion**: On both Huawei Ascend 950DT and T-Head Zhenwu M890 supernodes, MiniMax adds speculative online softmax (~10% faster MSA2 kernel), moves the 2-layer lookahead indexer onto dedicated parallel devices (~10% lower end-to-end latency for <2% throughput loss), and fuses post-GEMM RMSNorm/RoPE/FP8 quantization plus O-GEMM reduce-scatter (~8% lower latency).
3. **Power-wall optimization and AFD**: On non-supernode GPUs, Attention–FFN Disaggregation (AFD) decouples small attention micro-batches from EP16 FFN groups using INT8 combine traffic, while power-aware kernel scheduling prevents frequency throttling during sustained prefill.

The caveat sits in Footnote 2 on page 1: **the NVIDIA GB200 and GB300 comparison curves for DeepSeek-V4-Pro (1.6T), GLM-5.3 (0.75T), and Kimi K3.1 (2.8T) are sourced from SemiAnalysis InferenceX rather than benchmarked by MiniMax on the same serving stack**. Figure 1 demonstrates that M4's co-designed sparse architecture lets MiniMax serve a 2.74T flagship competitively on domestic silicon at 100 tok/s per user; an apples-to-apples hardware comparison between Ascend 950DT and GB300 would require running the same model and engine on both chips.

<img src="/images/minimax-m4-benchmark/ascend-950dt-throughput.jpg" alt="Per-chip decoding throughput versus per-user speed comparing MiniMax M4 on Huawei Ascend 950DT at 1,589 tokens per second per chip and 100 tokens per second per user against DeepSeek-V4-Pro, GLM-5.3, and Kimi K3.1 on NVIDIA GB300 and GB200 with a hardware specs inset" width="1200" height="1173" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Per-chip decoding throughput versus per-user speed on Huawei Ascend 950DT (144 GB HBM, 4 TB/s bandwidth, 2 PF FP4) compared with GB200/GB300 peer curves sourced from SemiAnalysis InferenceX. Source: [MiniMax M4 Launch Blog](https://www.minimax.io/blog/m4).*

For post-training compute, MiniMax reports spending the equivalent of **20% of pre-training compute on RL** (targeting 50% in future models), using its CISPO algorithm to train **28 domain-specialized RL experts** in parallel across clusters (9 coding, 6 terminal/agent, 4 computer use, 2 design, 2 science, 2 finance, 1 cybersecurity, and 2 legal/circuit experts) before consolidating them into a single model via Multi-Teacher On-Policy Distillation (MOPD). At inference time, callers query that single unified model directly.

## MiniMax M4 open source weights, API pricing, and reasoning effort cost {#minimax-m4-open-source-weights-pricing-and-effort-cost}

**MiniMax M4 open source** weights are not available on Hugging Face yet, and API pricing is $0.80 input / $3.10 output / $0.05 cached input per million tokens with always-on reasoning across five effort levels. Checking the official `MiniMaxAI` Hugging Face organization API on December 5, 2026 shows `MiniMax-H3`, `MiniMax-M3`, and `MiniMax-M3.1-Flash` as the newest weights; `MiniMax-M4` has only a GitHub repository containing the README and technical report PDF ("We will release the weights soon"). MiniMax's launch blog states it hopes to open-source weights within a few weeks after internal and third-party safety evaluations—and notes it attenuated certain offensive cybersecurity skills in the public model while offering a separate Cyber edition to vetted security researchers.

Even once weights drop, self-hosting a 2.74T model is datacenter work: MiniMax has not published a minimum VRAM requirement, and its reference deployments target multi-node supernodes (Ascend 950DT, Zhenwu M890) with NVMe SSD tiers for MFlashKV—a sharp contrast with local-first models like [Qwen 4 35B A3B](/tutorials/qwen-4-35b-a3b-benchmarks/) or [GLM-5.3 NVFP4](/tutorials/glm-5-3-nvfp4/).

Until then, M4 is API- and subscription-only at **$0.80 per million input tokens, $3.10 per million output tokens, and $0.05 per million cached input tokens** (verified identically on MiniMax's pricing page and OpenRouter, where MiniMax is the sole provider).

| Model (via OpenRouter / official API) | Input / 1M | Output / 1M | Cached input / 1M | Context | Max completion |
|---|---:|---:|---:|---:|---:|
| MiniMax M4 (`minimax/minimax-m4`) | $0.80 | $3.10 | $0.05 | 1,000,000 | 524,288 |
| MiniMax M3 (`minimax/minimax-m3`) | $0.30 | $1.20 | $0.06 | 1,048,576 | 512,000 |
| MiniMax M3.1 Flash (`minimax/minimax-m3.1-flash`) | $0.075 | $0.30 | $0.0075 | 1,048,576 | 524,288 |

*Source: OpenRouter live `/api/v1/models` metadata (Dec 5, 2026) and MiniMax API launch announcement. M3.1 Flash uses time-of-day off-peak/peak overrides ($0.075/$0.30 off-peak, $0.15/$0.60 peak).*

Two operational constraints directly govern API bills:

- **Reasoning cannot be disabled**: OpenRouter's model listing confirms reasoning is always on and defaults to `max` effort across five supported levels (`low`, `medium`, `high`, `xhigh`, `max`).
- **Effort scaling costs vary 3.8x across workloads**: In Figure 28 (p. 56), moving from `low` to `max` yields **+18.3 points** on Code++ (32.0 → 50.3) for **1.5x** output tokens and **+10.6 points** on OSWorld v2.1 (69.4 → 80.0) for **1.9x** tokens—both reasonable trades. On Frontier Finance, however, pushing from `low` (56.7) to `max` (64.1) adds only **+7.4 points** while inflating output tokens **5.7x** (from ~60k to ~340k tokens per trajectory).

<img src="/images/minimax-m4-benchmark/reasoning-effort-scaling.jpg" alt="Figure 28 from the MiniMax-M4 technical report plotting score versus output tokens per trajectory across low, medium, high, xhigh, and max reasoning effort on Code++, OSWorld v2.1, and Frontier Finance" width="1600" height="441" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Score versus output tokens per trajectory across M4's five reasoning effort levels. Frontier Finance requires 5.7x more output tokens to gain 7.4 points from low to max, compared with 1.5x on Code++ for 18.3 points. Source: MiniMax-M4 Technical Report, Figure 28 (p. 56).*

For production teams deciding today: use **MiniMax M4** (tuned to `medium` or `high` effort rather than default `max` on token-heavy analysis) when you need strong open-ecosystem economics on finance, desktop automation, or long-context synthesis at $0.80/$3.10; keep **Claude Opus 5.5**, **Fable 5.2**, or **Gemini 4 Neon** on hard multi-file repository engineering where M4 still trails by 14–29 points; and hold off on self-hosting plans until the actual weights, license terms, and community quantization benchmarks land on Hugging Face. If you also evaluate smaller MiniMax multimodal releases, see our earlier breakdown of [MiniMax H3 Image vs P-H3-Image](/tutorials/minimax-h3-image-vs-p-h3-image/) or compare frontier open-weight pricing against [Qwen4-Max benchmarks](/tutorials/qwen4-max-benchmarks/).

## References {#references}

1. MiniMax, *MiniMax M4: The Intelligence Frontier Under Compute Constraints* (December 3, 2026): [https://www.minimax.io/blog/m4](https://www.minimax.io/blog/m4)
2. MiniMax, *MiniMax-M4: Scaling Model Intelligence Under Compute Constraints (Technical Report, 78 pp.)* (December 3, 2026): [https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf](https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf)
3. Plotly, *MiniMax M4 Benchmark Results for Data Analysis (DataAnalyticsBench)* (December 3, 2026): [https://plotly.com/blog/minimax-m4-plotly-data-analytics-bench/](https://plotly.com/blog/minimax-m4-plotly-data-analytics-bench/)
4. OpenRouter, *MiniMax Models & Live API Pricing (`minimax/minimax-m4`)* (checked December 5, 2026): [https://openrouter.ai/minimax](https://openrouter.ai/minimax)
5. Hacker News Discussion, *MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model* (December 3–4, 2026): [https://news.ycombinator.com/item?id=50747624](https://news.ycombinator.com/item?id=50747624)
