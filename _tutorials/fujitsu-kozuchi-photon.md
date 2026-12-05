---
layout: article-sky
article_variant: research-review
lang: en
title: "Fujitsu Kozuchi PHOTON Architecture, 10x Conversion Benchmarks & 35B A3B Audit"
seo_title: "Fujitsu Kozuchi PHOTON: Architecture, 10x Benchmarks & 35B A3B"
description: "Fujitsu Kozuchi PHOTON technical audit: ACL 2026 hierarchical RecGen design, 11.4x/9.3x 1M-token conversion conditions, 35B A3B vs Gemma 4 26B A4B, and gaps."
keywords: "fujitsu kozuchi photon, fujitsu photon, photon architecture, fujitsu kozuchi photon 35b a3b"
tags: [fujitsu, photon, inference, long-context, open-weights, architecture]
categories: [frontier-research]
permalink: /tutorials/fujitsu-kozuchi-photon/
thumbnail: "/images/fujitsu-kozuchi-photon/cover.jpg"
og_image: "/images/fujitsu-kozuchi-photon/cover.jpg"
date: 2026-12-05
last_modified_at: 2026-12-05
author_name: "AgentsPulse Editorial Team"
cover_alt: "Conceptual comparison of standard flat Transformer token attention against Fujitsu Kozuchi PHOTON hierarchical summary-to-detail processing and model conversion"
cover_width: 1200
cover_height: 630
zoomable_images: true
review_eyebrow: "Architecture & benchmark audit"
research_scope: "Fujitsu Kozuchi PHOTON press release (Dec 4, 2026) · Fujitsu Research PHOTON topic (Jun 24, 2026) · ACL 2026 paper arXiv:2512.20687v2 (Ichikawa et al.) · lead author Dec 4 disclosure · GitHub/public weight check (Dec 5, 2026)"
scope_note: "We did not self-host Fujitsu Kozuchi PHOTON or its converter because Fujitsu has not released public weights, conversion code, or API access as of December 5, 2026. The 11.4x, 9.3x, 8.3x, 56.5%, and 87% enterprise figures come from Fujitsu's December 4 announcement; the architectural equations, 475x TPM metric, and WikiText perplexity trade-offs come from the peer-reviewed ACL 2026 paper (arXiv:2512.20687v2)."
dek: "Fujitsu Kozuchi PHOTON converts existing open-weight Transformer LLMs into a hierarchical attention structure that reaches 11.4x higher throughput on Laguna S 2.1 and 9.3x on Inkling 2 Small at 1M tokens—alongside a scratch-trained 35B A3B model beating Gemma 4 26B A4B on 21 of 26 benchmarks. Every headline multiplier carries distinct hardware, concurrency, and accuracy conditions, and neither weights nor conversion tools are public yet."
key_takeaways:
  - "Fujitsu's December 4, 2026 announcement combines three releases entering customer PoC trials: an open-weight Transformer-to-PHOTON converter, the scratch-trained Fujitsu Kozuchi PHOTON 35B A3B model, and the Fujitsu Kozuchi Multi LLM Orchestrator."
  - "The ~10x headline (11.4x on Poolside Laguna S 2.1 118B and 9.3x on Thinking Machines Lab Inkling 2 Small 594B) is measured by Fujitsu on 4 NVIDIA B300 GPUs under concurrent ~1M-token agent traffic with a 15:1 input-to-output ratio and 90% KV cache hit rate; at ~131K tokens, the speedup drops to 2.7x–2.8x."
  - "The earlier 475x number from Fujitsu's ACL 2026 paper measures throughput-per-memory (TPM, K tok/s/GiB) on a 1.2B model in a 2,048-token decode-heavy setup—where single-pass WikiText perplexity rose from 19.68 to 23.79 before parallel multi-query aggregation."
  - "Fujitsu Kozuchi PHOTON 35B A3B scores a 56.5% geometric mean across 26 benchmarks versus 37.6% for Google's Gemma 4 26B A4B (winning 21 of 26) with up to 8.3x higher throughput, though individual benchmark breakdowns and the 8.3x hardware setup remain undisclosed."
  - "As of December 5, 2026, no model weights, conversion scripts, pricing, or independent third-party benchmarks are publicly available; evaluation currently requires an enterprise PoC with Fujitsu."
article_toc:
  - id: "photon-architecture-how-vertical-scanning-and-recgen-work"
    label: "PHOTON Architecture & RecGen"
  - id: "fujitsu-photon-conversion-benchmarks-11-4x-and-9-3x-conditions"
    label: "11.4x & 9.3x Conversion Math"
  - id: "fujitsu-photon-475x-vs-10x-vs-8-3x-metrics-compared"
    label: "475x vs 10x vs 8.3x Metrics"
  - id: "fujitsu-kozuchi-photon-35b-a3b-vs-gemma-4-26b-a4b"
    label: "35B A3B vs Gemma 4 26B A4B"
  - id: "fujitsu-kozuchi-multi-llm-orchestrator-architecture"
    label: "Multi LLM Orchestrator Split"
  - id: "fujitsu-kozuchi-photon-availability-and-unverified-gaps"
    label: "Availability & Open Gaps"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/minimax-m4-benchmark/"
    title: "MiniMax M4 Benchmark & MSA2 SSD Offload"
    description: "Another December 2026 approach to long-context KV cache pressure using 128-to-1 sparse attention and 4 KiB SSD KV streaming."
  - url: "/tutorials/inkling-2-small/"
    title: "Inkling 2 Small"
    description: "Architecture and evaluation profile of the 594B open-weight model Fujitsu converted for its 9.3x throughput test."
  - url: "/tutorials/qwen-4-35b-a3b-benchmarks/"
    title: "Qwen 4 35B A3B Benchmarks"
    description: "Benchmark and serving limits for another 35B-total, 3B-active sparse MoE targeting local and private deployment."
---

**Fujitsu Kozuchi PHOTON** (Parallel Hierarchical Operation for Top-down Networks) converts existing Transformer-based open-weight models into a hierarchical inference layout that Fujitsu reports runs **11.4x faster** on Poolside's Laguna S 2.1 (118B) and **9.3x faster** on Thinking Machines Lab's [Inkling 2 Small](/tutorials/inkling-2-small/) (594B) at one-million-token contexts. Announced on December 4, 2026 alongside a scratch-trained **Fujitsu Kozuchi PHOTON 35B A3B** model and the **Fujitsu Kozuchi Multi LLM Orchestrator**, the release moves Fujitsu's ACL 2026 research architecture out of 1.2B-parameter academic tests into enterprise proof-of-concept trials.

Understanding what those numbers mean for actual serving hardware requires separating three different metrics that social posts have blended together. The **475x** figure from Fujitsu's June 2026 ACL paper measures throughput per gigabyte of KV memory on a 1.2B model at 2,048 tokens; the **9.3x–11.4x** figure comes from concurrent 1M-token agent benchmarks on four NVIDIA B300 GPUs with a 90% KV cache hit rate; and the **8.3x** figure belongs to the new 35B A3B model against Google's Gemma 4 26B A4B. As of December 5, 2026, Fujitsu has released none of the weights, conversion code, or per-task scores publicly.

| Release component | Verified Fujitsu figure | Conditions & current status |
|---|---|---|
| PHOTON model conversion | 11.4x on Laguna S 2.1 (118B); 9.3x on Inkling 2 Small (594B) | Fujitsu test: 4x NVIDIA B300 (1 PRIMERGY GX2580 M8s node), ~1M tokens, concurrent, 15:1 in:out, 90% KV hit rate |
| Fujitsu Kozuchi PHOTON 35B A3B | 56.5% geometric mean across 26 benchmarks (vs 37.6% Gemma 4 26B A4B); wins 21/26; up to 8.3x throughput | Trained from scratch in Japan; individual 26-task scores and 8.3x hardware setup not published; no public weights |
| ACL 2026 PHOTON paper (1.2B) | 475x TPM (1,216.67 vs 2.56 K tok/s/GiB) in decode-heavy regime; 10.8x lower KV memory | arXiv:2512.20687v2, L=2 (C1=4, C2=4), 2,048 context on DGX H200; single-pass WikiText PPL rises 19.68 → 23.79 |
| Multi LLM Orchestrator | ~87% fewer external AI tokens (coding example); LiveCodeBench 90.2% → 92.2% (private multi-model) | Customer PoC from Dec 4, 2026; Note [7] cautions abstraction/detection cannot guarantee zero leakage |
| Planned CPU target | FUJITSU-MONAKA (Japan-developed many-core CPU with SVE2 vector processing) | Future evaluation roadmap; no CPU throughput numbers published yet |

## PHOTON architecture: how vertical scanning and RecGen work {#photon-architecture-how-vertical-scanning-and-recgen-work}

The **PHOTON architecture** replaces a Transformer's flat, token-by-token horizontal attention scan with a vertical multi-resolution hierarchy: a bottom-up encoder compresses tokens into coarse contextual states, while lightweight top-down decoders reconstruct fine-grained tokens in parallel inside bounded local windows, cutting global KV cache size by a factor of `C<=L` (16x in the paper's main configuration).

In a standard autoregressive Transformer, generating token `T` requires reading keys and values for all `T - 1` preceding tokens across HBM. As sequence lengths reach hundreds of thousands of tokens or many agents share one GPU, inference shifts from compute-bound to memory-bandwidth-bound. Other December 2026 serving designs attack this same KV wall from different angles—[MiniMax M4](/tutorials/minimax-m4-benchmark/) packs 128-to-1 shared-KV sparse blocks onto NVMe SSDs, [Cerebras disaggregated inference](/tutorials/cerebras-disaggregated-inference/) splits GPU prefill from wafer-scale SRAM decode, and [GLM-5.4 Loop Transformer](/tutorials/glm-5-4-loop-transformer/) trades repeated layer passes for parameter count. Fujitsu's ACL 2026 paper (Ichikawa et al., *arXiv:2512.20687v2*, developed with RIKEN AIP, Institute of Science Tokyo, and Tokai University) instead changes the sequence timeline itself.

<img src="/images/fujitsu-kozuchi-photon/photon-hierarchical-overview.png" alt="Diagram comparing flat Transformer token-level attention on the left with Fujitsu Kozuchi PHOTON hierarchical summary-to-detail context traversal on the right" width="980" height="434" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Fujitsu's conceptual comparison of standard Transformer token attention versus Kozuchi PHOTON's hierarchical summary-to-detail traversal and progressive model conversion. Note that the vertical axis represents context-summary resolution, not neural network layers. Diagram by Fujitsu Limited (December 4, 2026).*

Inside the ACL 2026 formulation, an `L`-level PHOTON model splits generation into two halves:

1. **Bottom-up hierarchical encoder (`Context Chunker` + `Context Encoder`)**: At each level `l`, contiguous chunks of `C_l` units from level `l - 1` are grouped and compressed into `M_l = M_(l-1) / C_l` coarser contextual latents. With `L = 2` and `C_1 = 4, C_2 = 4`, the top-level stream runs at 1/16th the token rate (`C<=L = 16`).
2. **Top-down hierarchical decoder (`Context Converter` + `Context Decoder`)**: Conditioned on a coarse parent latent, local causal decoders expand each chunk back into finer representations and ultimately output tokens. Because each local decoder attends only within a fixed chunk window, independent chunks decode in parallel without touching global token history.

<img src="/images/fujitsu-kozuchi-photon/photon-encoder-decoder-architecture.png" alt="ACL 2026 PHOTON architecture diagram showing the bottom-up Context Chunker and Context Encoder alongside the parallel top-down Context Converter and Context Decoder" width="2048" height="512" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*PHOTON's encoder-decoder layout from Ichikawa et al. (ACL 2026, arXiv:2512.20687v2): bottom-up compression produces low-rate contextual streams, while top-down decoders execute in parallel across independent local chunks.*

Standard hierarchical generation (`HierGen`) still needs to re-encode newly generated tokens from the bottom up and keep intermediate KV caches alive. To eliminate that overhead, the paper introduces **Recursive Generation (`RecGen`)**: after one initial prefill, PHOTON keeps only the coarsest top-level KV cache (`O(T / C<=L)` size, `O((T / C<=L)^2)` global KV reads) and updates that top-level stream directly from decoder-side bottleneck summaries. During training, an auxiliary recursive consistency loss (weighted by `alpha`, with `alpha ~ 0.3` maximizing zero-shot accuracy in ablations) aligns those decoder summaries with bottom-up encoder states. Dropping the encoder during decode halves the GPU-resident model footprint in the paper's 600M test.

<img src="/images/fujitsu-kozuchi-photon/photon-recursive-generation.png" alt="Diagram of PHOTON Recursive Generation showing one-time prefill, top-level KV retention, top-down parallel decoding, and the recursive consistency shortcut arrow updating the coarse latent stream" width="1890" height="1063" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Recursive Generation (`RecGen`) from arXiv:2512.20687v2: after one-time prefill, decoding updates only the coarsest latent stream via bottleneck summaries, removing bottom-up re-encoding.*

One structural distinction remains undocumented between the June/July academic paper and the December 4 commercial release. The ACL 2026 paper trained PHOTON models from scratch up to 1.2B parameters with fixed chunk ratios (`C_1 = 4, C_2 = 4`), whereas Fujitsu's December 4 announcement describes a **model conversion technology** that progressively converts pre-trained open-weight Transformers into an adaptive summary-to-detail Kozuchi PHOTON structure while preserving their knowledge. Fujitsu has not published a technical paper or algorithm spec explaining how pre-trained attention weights and rotary embeddings are transformed into PHOTON's hierarchy, nor how much post-conversion calibration compute is required.

## Fujitsu PHOTON conversion benchmarks: 11.4x and 9.3x test conditions {#fujitsu-photon-conversion-benchmarks-11-4x-and-9-3x-conditions}

**Fujitsu PHOTON** model conversion delivers **11.4x** higher inference throughput on Poolside's Laguna S 2.1 (118B) and **9.3x** on [Inkling 2 Small](/tutorials/inkling-2-small/) (594B) at **1,048,576 tokens**—but those numbers apply specifically to high-concurrency, million-token AI-agent serving on four NVIDIA B300 GPUs with a 15:1 input-to-output ratio and 90% KV cache hit rate, dropping to **2.7x–2.8x** at ~131K tokens.

Footnote `[1]` of Fujitsu's December 4 press release spells out the exact measurement rig:

- **Hardware**: 1 node of a Fujitsu PRIMERGY GX2580 M8s server using **4 of its 8 NVIDIA B300 GPUs**.
- **Models converted**: Poolside **Laguna S 2.1** (118B total parameters, ~8B active per token, 1M context, specialized for agentic coding) and Thinking Machines Lab **Inkling 2 Small** (594B total parameters, ~17B active per token, text + image, 1M context).
- **Workload assumptions**: Concurrent multi-stream execution modeled on AI-agent workflows, **15:1 input-to-output token ratio**, **90% KV cache hit rate**, with Fujitsu reporting equivalent evaluated accuracy before and after conversion.

Fujitsu's published Figure 2 curves show how sharply the speedup scales with sequence length—an essential detail missing from headlines that summarize the release as a flat "10x faster LLM":

| Processed context length | Laguna S 2.1 (118B, ~8B active) speedup | Inkling 2 Small (594B, ~17B active) speedup | Observed curve behavior (Fujitsu Fig. 2) |
|---|---:|---:|---|
| ~131,072 tokens | 2.8x | 2.7x | Baseline starts ~48K–55K tok/s; PHOTON holds ~133K–150K tok/s |
| 262,144 tokens | 5.2x | 4.7x | Baseline throughput roughly halves; PHOTON stays near flat |
| 524,288 tokens | 9.2x | 8.5x | Baseline falls below 20K tok/s; PHOTON remains ~125K–152K tok/s |
| 1,048,576 tokens | **11.4x** | **9.3x** | Baseline drops to ~7K–10K tok/s; PHOTON sustains ~82K–92K tok/s |

<img src="/images/fujitsu-kozuchi-photon/photon-conversion-throughput.png" alt="Side-by-side throughput charts comparing baseline and Kozuchi PHOTON-converted Laguna S 2.1 and Inkling 2 Small from 131K to 1,048,576 tokens, showing speedups rising from 2.7x-2.8x to 9.3x-11.4x" width="980" height="348" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Fujitsu's inference throughput curves on 4x NVIDIA B300 GPUs (15:1 input/output ratio, 90% KV cache hit rate, concurrent execution). Baseline Transformers decay rapidly past 262K tokens while converted PHOTON runs retain ~82K–92K tok/s at 1M tokens. Chart by Fujitsu Limited.*

Two practical consequences follow directly from these curves. First, the "10 GPU servers reduced to 1 server" example in Fujitsu's announcement reflects aggregate **throughput** across many concurrent million-token agent sessions—useful for coding agents indexing large repositories—rather than single-user short-chat latency. Second, Fujitsu states that converted models maintained "an equivalent level" of evaluation accuracy without publishing pre-conversion versus post-conversion benchmark scores for either Laguna S 2.1 or Inkling 2 Small. Because the ACL 2026 paper measured non-trivial perplexity shifts under heavy compression, independent accuracy deltas on long-context retrieval (such as needle-in-a-haystack or repository-wide edits) remain the primary missing evidence for conversion.

## Fujitsu PHOTON 475x vs 10x vs 8.3x: what each multiplier measures {#fujitsu-photon-475x-vs-10x-vs-8-3x-metrics-compared}

Three separate speedup figures circulate around **Fujitsu PHOTON**—**475x** (and **1,856x** with RecGen), **~10x** (9.3x–11.4x), and **8.3x**—and each measures a different quantity, model scale, and quality trade-off across Fujitsu's June and December 2026 disclosures.

| Reported multiplier | Exact metric & denominator | Model & hardware | Context & regime | Quality trade-off disclosed |
|---|---|---|---|---|
| **475x** (Jun 2026 / ACL 2026) | Throughput-per-Memory (`TPM = tok/s / GiB per sample`): 1,216.67 vs 2.56 K tok/s/GiB | 1.2B LLaMA-style PHOTON (`HierGen`, L=2, C1=4, C2=4) vs Vanilla Transformer on DGX H200 | 128 in / 2,048 out (decode-heavy); raw throughput +43.8x, KV memory -10.8x | Single-pass WikiText PPL rises **19.68 → 23.79**; SciQ drops **81.50 → 69.30**; 9-query aggregation matched Vanilla quality |
| **1,856x** (ACL 2026 Table 2) | `TPM` (`RecGen` 13,642.50 vs Vanilla 7.35 K tok/s/GiB) | 600M PHOTON (`RecGen`) on DGX H200 | 128 in / 2,048 out (decode-heavy); `RecGen` adds 2.3x throughput and 1.9x memory reduction over `HierGen` | Evaluates drop-in decoding consistency via recursive loss; small-scale Pile 1-epoch pretraining |
| **11.4x / 9.3x** (Dec 4, 2026) | Raw concurrent inference throughput (`tokens/s`) vs unconverted baseline | Converted Laguna S 2.1 (118B) & Inkling 2 Small (594B) on 4x NVIDIA B300 | ~1M tokens, concurrent, 15:1 in:out, 90% KV hit rate | Fujitsu reports "equivalent" accuracy; exact before/after task scores not disclosed |
| **Up to 8.3x** (Dec 4, 2026) | Inference throughput vs Google Gemma 4 26B A4B | Scratch-trained Fujitsu Kozuchi PHOTON 35B A3B | Exact context length, batch size, and GPU setup not specified in press release | 56.5% vs 37.6% geometric mean across 26 benchmarks (Fujitsu measurements) |

The ACL 2026 Table 1 numbers clarify why **TPM** looks orders of magnitude larger than raw throughput: TPM multiplies raw throughput speedup (`43.8x` at 1.2B decode-heavy) by KV-memory savings (`10.8x`, dropping from 0.390 GiB to 0.036 GiB per sample), because smaller per-sample KV caches let a fixed GPU host proportionally more concurrent streams.

| ACL 2026 Baseline vs PHOTON (1.2B, Decode-Heavy: 128 in / 2,048 out) | KV Memory / sample (GiB) | Throughput (K tok/s) | TPM (K tok/s/GiB) | WikiText PPL (↓) | HellaSwag (↑) | SciQ (↑) | ARC-Easy (↑) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Vanilla Transformer (1.2B) | 0.390 | 1.00 | 2.56 | **19.68** | **45.65** | **81.50** | **49.33** |
| Block Transformer (1.2B) | 0.051 | 27.55 | 540.20 | 22.84 | 41.74 | 74.90 | 45.83 |
| **PHOTON 1.2B (`L=2, C1=4, C2=4`)** | **0.036** | **43.80** | **1,216.67** | 23.79 | 40.70 | 69.30 | 46.25 |

*Source: Table 1 of Ichikawa et al., arXiv:2512.20687v2 (all models trained for matched FLOPs on the Pile for 1 epoch on NVIDIA DGX H200).*

Notice the trade-off right next to the 475x gain. On a single greedy pass at 1.2B scale, PHOTON dominates Block Transformer on the TPM-quality Pareto frontier, yet gives up 4.11 WikiText perplexity points and 12.2 SciQ points relative to a matched-FLOP Vanilla Transformer. In its June 2026 research summary, Fujitsu addressed that gap with **multi-query integration**: because each PHOTON generation consumes ~10x less KV memory, the GPU can run multiple slightly varied query paths in parallel and combine them via majority voting or best-of-N selection—matching conventional Transformer quality with 9 parallel queries in Fujitsu's validation tests. Whether the December 2026 converted 118B/594B models avoid that single-pass quality loss entirely or rely on extra compute during conversion is something only published before/after eval tables can answer.

## Fujitsu Kozuchi PHOTON 35B A3B vs Gemma 4 26B A4B {#fujitsu-kozuchi-photon-35b-a3b-vs-gemma-4-26b-a4b}

**Fujitsu Kozuchi PHOTON 35B A3B**—a 35-billion-parameter model trained from scratch in Japan on the PHOTON architecture—posts a **56.5% geometric mean** across 26 benchmarks versus **37.6%** for Google DeepMind's **Gemma 4 26B A4B** (25.2B total, ~3.8B active per token), winning **21 of 26** tasks with up to **8.3x** higher inference throughput in Fujitsu's internal testing.

| Metric | Fujitsu Kozuchi PHOTON 35B A3B | Google Gemma 4 26B A4B | Disclosure status |
|---|---|---|---|
| Total / active parameters | 35B total (`A3B` naming implies ~3B active; exact MoE routing undisclosed) | 25.2B total, ~3.8B active/token | Fujitsu PR Note [5] confirms Gemma 4; PHOTON internal layer/expert specs undisclosed |
| 26-benchmark geometric mean | **56.5%** | 37.6% | Fujitsu internal evaluation; no per-task scores published |
| Head-to-head wins | **21 / 26** | 5 / 26 (implied remainder) | Winning and losing tasks not itemized |
| Inference throughput | **Up to 8.3x** vs Gemma 4 26B A4B | 1.0x baseline | Hardware, quantization, batch size, and context length not stated |
| Training background | ~2 months from Oct 2026; >3x training speedup via data-mix optimization & AI agents | Google DeepMind open-weight baseline | Lead researcher Yuma Ichikawa Dec 4, 2026 post; FLOPs/token count undisclosed |

The 26-benchmark battery listed in Note `[6]` of the press release spans broad reasoning, Japanese language, long context, math, and software engineering: **MMLU, MMLU-Pro, ARC-Easy, ARC-Challenge, HellaSwag, PIQA, WinoGrande, BBH, GPQA Diamond (bounded-choice), JCommonsenseQA, JNLI, RULER 4K, GSM-Infinite, GSM8K (strict & flexible), MATH500 (exact & `math_verify`), MATH (exact & `math_verify`), HumanEval+, MultiPL-E (8-language avg), CRUXEval-I/O, LiveCodeBench, BigCodeBench, and APTBench-SWE (`env_setup/action`)**.

Two caveats matter when interpreting that 18.9-point geometric-mean margin:

- **Geometric mean amplifies near-zero gaps**: Because a geometric mean multiplies all 26 scores, a model scoring very low on even two or three strict tasks (for instance `APTBench-SWE`, `GSM-Infinite`, or `MATH` exact match) pulls down the entire aggregate dramatically. Without the 26-row table, readers cannot tell whether PHOTON 35B A3B leads uniformly or primarily avoids near-zero scores on a handful of coding and math splits.
- **No peer comparison against newer 35B-class sparse MoEs**: Comparing against Gemma 4 26B A4B—a 25.2B model that also serves as the base reference in domain derivatives like [MedGemma 2](/tutorials/medgemma-2-benchmarks/)—leaves open how PHOTON 35B A3B stacks up against similarly sized December 2026 open-weight MoEs such as [Qwen 4 35B A3B](/tutorials/qwen-4-35b-a3b-benchmarks/) on standardized harnesses.

## Fujitsu Kozuchi Multi LLM Orchestrator: private and external AI split {#fujitsu-kozuchi-multi-llm-orchestrator-architecture}

**Fujitsu Kozuchi Multi LLM Orchestrator** routes high-level planning to external cloud models using abstracted prompts while keeping confidential data analysis and deliverable generation on private LLMs (Takane, PHOTON models, or open-weight models)—reducing external AI token consumption by roughly **87%** in Fujitsu's coding test and lifting private multi-model **LiveCodeBench** accuracy from **90.2% to 92.2%**.

<img src="/images/fujitsu-kozuchi-photon/kozuchi-multi-llm-orchestrator.png" alt="Architecture diagram of Fujitsu Kozuchi Multi LLM Orchestrator showing enterprise private environment running Takane, PHOTON, and open-weight models alongside optional policy-gated external AI, with 87% external cost reduction and 90.2% to 92.2% LiveCodeBench gain" width="980" height="551" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Fujitsu Kozuchi Multi LLM Orchestrator separates enterprise-managed private models (Takane, PHOTON, open-weight LLMs) from disclosure-gated external cloud AI, with an option to sever external connections entirely. Diagram by Fujitsu Limited.*

The orchestrator targets regulated Japanese finance, manufacturing, public-sector, and infrastructure teams trying to migrate off public cloud APIs without absorbing a sudden quality drop. In practice, it works across three policy tiers:

1. **Hybrid transition mode**: External frontier models receive only approved, abstracted context to draft overall plans or analysis policies, while local private models process raw sensitive files and write the final outputs (yielding the ~87% external token cut in Fujitsu's coding benchmark).
2. **Air-gapped private mode**: For data barred from leaving enterprise boundaries, connectivity to external AI is disabled completely. Inside that private boundary, cross-checking and integrating responses across multiple local models pushed Fujitsu's LiveCodeBench score from 90.2% to 92.2%.
3. **Documented privacy boundary**: Fujitsu's own Note `[7]` explicitly notes that information abstraction and confidential-data detection lower exposure risk but **cannot completely eliminate detection failures or the possibility that original sensitive information is inferred from abstracted text**—a realistic caveat for teams comparing policy-layer routing against hardware-level guarantees such as [OpenAI private inference and confidential computing](/tutorials/openai-private-inference/) or an [enterprise AI model gateway control plane](/tutorials/model-gateway-enterprise-ai-control-plane/).

## Fujitsu Kozuchi PHOTON availability, hardware roadmap, and unverified gaps {#fujitsu-kozuchi-photon-availability-and-unverified-gaps}

**Fujitsu Kozuchi PHOTON** is not downloadable or testable via public API as of December 5, 2026: customer proof-of-concept trials started December 4, 2026, with no public model weights, converter repository, licensing terms, or pricing announced.

For engineering teams deciding whether to track PHOTON or build on available stacks today, the current evidence divides cleanly into what is verified versus what remains closed:

- **Verified in peer-reviewed research**: The core hierarchical encoder-decoder design, bounded local parallel decoding, and `RecGen` top-level KV cache update are published in ACL 2026 (`arXiv:2512.20687v2`) with full parameter tables and ablations up to 1.2B parameters on DGX H200.
- **Reported by Fujitsu, pending independent verification**: Open-weight conversion speedups (11.4x Laguna S 2.1, 9.3x Inkling 2 Small on 4x B300), pre- vs post-conversion accuracy retention, the 35B A3B 26-benchmark breakdown and 8.3x throughput setup, and the 87% Orchestrator token savings.
- **CPU evaluation target**: Fujitsu plans to test Takane and Kozuchi PHOTON on **FUJITSU-MONAKA**, its Japan-developed many-core CPU with SVE2 vector extensions, pairing GPU clusters for training with many-core CPUs for private inference once hardware testing completes.

Engineers sizing private clusters should treat the 9.3x–11.4x and 8.3x multipliers as long-context, high-concurrency vendor ceilings and verify prompt length, KV hit rate, and post-conversion accuracy on their own workloads once weights or PoC access become available.

## References {#references}

1. Fujitsu Limited (December 4, 2026): [Fujitsu accelerates transformer-based LLMs up to 10x with new AI architecture and model conversion technology](https://global.fujitsu/en-global/pr/news/2026/12/04-02)
2. Yuma Ichikawa, Naoya Takagi, Takumi Nakagawa, Yuzi Kanazawa, and Akira Sakai (ACL 2026 / arXiv:2512.20687v2, revised January 8, 2026): [PHOTON: Hierarchical Autoregressive Modeling for Lightspeed and Memory-Efficient Language Generation (arXiv)](https://arxiv.org/abs/2512.20687)
3. Association for Computational Linguistics (July 2026, Vol. 1 Long Papers, pp. 38365–38383): [ACL Anthology 2026.acl-long.1778 — PHOTON](https://aclanthology.org/2026.acl-long.1778/)
4. Fujitsu Global Research & Development Topics (June 24, 2026): [A Hierarchical Architecture Achieves Up to 475× Higher Output Tokens per GPU than Transformer](https://global.fujitsu/en-global/technology/research/article/topics/202606-photon-architecture)
5. ITmedia AI+ (December 4, 2026): [Fujitsu develops scratch-trained domestic LLM PHOTON 35B A3B (Japanese coverage)](https://www.itmedia.co.jp/aiplus/article/2612/04/2000003723/)
