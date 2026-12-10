---
layout: article-sky
article_variant: research-review
lang: en
title: "MFlashKV SSD KV Cache: Architecture, Benchmarks, and Open-Source Scope"
seo_title: "MFlashKV SSD KV Cache: Architecture & Benchmarks vs Janus"
description: "How MiniMax MFlashKV serves an SSD KV cache at HBM speed: 2-layer lookahead, 4x Softmax Pool, Janus benchmarks, and what the MIT engine actually ships."
keywords: "ssd kv cache, kv cache ssd offloading, mflashkv paper, minimax mflashkv open source engine, sparse attention serving, rdma nvme"
tags: [ai-infrastructure, inference, kv-cache, sparse-attention, minimax, cuda]
categories: [ai-infrastructure]
permalink: /tutorials/mflashkv-ssd-kv-cache/
thumbnail: "/images/mflashkv-ssd-kv-cache/cover.jpg"
og_image: "/images/mflashkv-ssd-kv-cache/cover.jpg"
date: 2026-12-10
last_modified_at: 2026-12-10
author_name: "AgentsPulse Editorial Team"
cover_alt: "Sequence diagram of MFlashKV asynchronous GPU-driven RDMA I/O between a serving GPU and a remote NVMe SSD, splitting issue and finish kernels while bypassing remote CPU cores"
cover_width: 1200
cover_height: 630
zoomable_images: true
review_eyebrow: "AI inference storage architecture"
research_scope: "MFlashKV paper (arXiv:2612.09588, Dec 6, 2026, 35 pp.) · MiniMax-AI/MFlashKV MIT repository (commit d9abc9d, README, DESIGN.md, API_IOLINK.md, CUDA/Ascend/target source tree)"
scope_note: "Written December 10, 2026. All serving throughput, latency, cache-hit, and model-accuracy measurements come from MiniMax's paper on MiniMax-M4 with 32 NVMe SSDs across four nodes; no independent third-party benchmark replication has been published yet. Code scope and hardware constraints were verified directly against the cloned MiniMax-AI/MFlashKV repository."
dek: "MiniMax's MFlashKV paper shows an SSD KV cache matching All-HBM decode throughput at 768 concurrent agent sessions and scaling to 53.8K tokens/s at 1,920 sessions under a 25 ms median TPOT target—without a host DRAM KV tier. Two catches govern adoption: the architecture requires ~420B tokens of continued model training, and the MIT-licensed repository ships only the low-level 4 KiB NVMe I/O transport."
key_takeaways:
  - "In MiniMax's cluster tests on 3T-class MiniMax-M4 (429 DeepSWE sessions averaging 114.4K prompt tokens, 32 SSDs across four nodes), MFlashKV sustains 53.8K tok/s under a 25 ms median TPOT cap—1.39x All-HBM (38.8K) and HiCache (38.6K), 1.25x DRAM-backed MFlashKV (42.9K), and 1.5–1.8x Janus at 48–52% lower TPOT."
  - "Hiding remote RoCEv2 NVMe latency (65.6 µs P50 single 4 KiB read vs 32.3 µs local) depends on four linked design choices: trained 2-layer pre-MoE lookahead, 4x Softmax Pool FP4 index compression (14.2x smaller than FP16), 4 KiB page-aligned shared KV blocks, and a prefill-warmed global exact-LRU HBM pool paired with CPU-bypass GPU RDMA–NVMe I/O."
  - "MFlashKV is not a drop-in runtime for existing weights: enabling 2-layer lookahead plus 4x Softmax Pool without retraining drops RULER-32K multi-key retrieval from 81.8% to 32.8% (and uniform 4x AvgPool alone collapses it to 28.2%). Recovery took ~420B tokens of staged mid-training."
  - "Inspecting MiniMax-AI/MFlashKV (MIT) shows it releases only the accelerator-driven 4 KiB NVMe block I/O library (CUDA SM90+ local/RoCE and Ascend 950 AIV local URMA) plus the exclusive-ownership mflashkv_target.ko kernel module—not MiniMax-M4 weights, lookahead indexer kernels, Softmax Pool, or the global LRU cache planner."
article_toc:
  - id: "ssd-kv-cache-bottleneck"
    label: "Why Remote SSD Offloading Stalls"
  - id: "kv-cache-ssd-offloading-architecture"
    label: "4-Part Co-Design Architecture"
  - id: "gpu-driven-rdma-nvme-io"
    label: "GPU-Driven RDMA–NVMe I/O"
  - id: "mflashkv-paper-benchmarks"
    label: "Benchmarks vs HBM, DRAM & Janus"
  - id: "mflashkv-retraining-accuracy"
    label: "Retraining Cost & Accuracy"
  - id: "minimax-mflashkv-open-source-engine"
    label: "Open-Source Engine Scope"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/minimax-m4-benchmark/"
    title: "MiniMax M4 Benchmarks & MSA2"
    description: "30-benchmark audit, Plotly independent run, and Ascend 950DT throughput for the model MFlashKV serves."
  - url: "/tutorials/cerebras-disaggregated-inference/"
    title: "Disaggregated Prefill and Decode"
    description: "How separating prefill from decode changes memory placement and inter-node transfer budgets."
  - url: "/tutorials/megakernel-vs-cuda-graphs/"
    title: "Megakernel vs CUDA Graphs + PDL"
    description: "Why keeping decode steps inside captured CUDA Graphs matters for low-latency serving."
---

Serving a 3-trillion-parameter sparse-attention model directly from an **SSD KV cache**—with no host-DRAM KV tier—reaches **53.8K output tokens/s** under a 25 ms median time-per-output-token (TPOT) cap in MiniMax's December 6, 2026 MFlashKV paper ([arXiv:2612.09588](https://arxiv.org/abs/2612.09588), co-authored with Peking University and UCAS), beating All-HBM (38.8K) and a host-DRAM baseline (42.9K) across 32 disaggregated NVMe SSDs. Alongside the paper, MiniMax open-sourced its low-level GPU/NPU NVMe block engine under an MIT license on [GitHub](https://github.com/MiniMax-AI/MFlashKV).

Two engineering realities sit directly behind that headline. First, MFlashKV hits HBM-level decode speed on remote SSDs by modifying the model's attention indexer and training it with 2-layer lookahead and 4x Softmax Pool compression; enabling those changes on an unadapted checkpoint drops RULER-32K multi-key retrieval from **81.8% to 32.8%**. Second, while launch coverage calls MFlashKV an open-source SSD KV cache engine, inspecting `MiniMax-AI/MFlashKV` shows the public repository ships only the low-level 4 KiB NVMe I/O transport (`IoLink`/`IoBatch` and `mflashkv_target.ko`), leaving the lookahead indexer, cache planner, and serving integration inside MiniMax's private stack.

| Layer / Metric | MiniMax MFlashKV Paper (Full Stack) | `MiniMax-AI/MFlashKV` (MIT Repo) |
|---|---|---|
| Storage hierarchy | GPU HBM + disaggregated NVMe SSD pool (no host-DRAM KV tier) | 4 KiB NVMe block transport (`IoLink` / `IoBatch`) + `mflashkv_target.ko` |
| Target model / hardware | MiniMax-M4 (68 layers, MSA2); 32 SSDs across 4 nodes over RoCEv2 | NVIDIA Hopper+ (SM90+, CUDA 12.2+, DOCA 3.4) & Huawei Ascend 950 AIV |
| Model co-design | 2-layer pre-MoE lookahead + 4x Softmax Pool FP4 index (~420B-tok adaptation) | Not included in repository |
| Cache management | Global exact-LRU HBM pool per GPU + 512-token prefill tail warm-up | Not included in repository |
| Peak reported throughput (≤25 ms TPOT) | 53.8K tok/s (1.39x All-HBM, 1.25x DRAM, 1.5–1.8x Janus) | Block I/O examples only (`read` / `write` single 4 KiB block) |

## SSD KV cache bottleneck: why black-box offloading stalls on remote NVMe {#ssd-kv-cache-bottleneck}

Black-box **SSD KV cache** offloading stalls on remote NVMe pools for three measured reasons: RoCEv2 doubles single-page read latency to 65.6 µs, uncompressed sparse indexers grow to 63% of decode compute and 95% of HBM KV memory at 1M context, and training-free prefetch speculation misses 12.4%–18.0% of blocks (47%–54% in worst layers), forcing critical-path corrective reads that stall decode 20.5%–23.4% of the time.

The capacity pressure behind that shift comes from multi-turn coding and research agents, whose paused sessions retain multi-gigabyte KV histories between tool calls while sparse attention changes which historical blocks each decode step reads. In MiniMax's DeepSWE traces on MiniMax-M4 (covered at the model level in our [MiniMax M4 evaluation](/tutorials/minimax-m4-benchmark/)), a median session holds **5.48 GB** of KV state; by Little's law, a two-node serving unit running 1,700–4,000 concurrent sessions needs **9.4–21.9 TB** against **4 TB** of host DRAM. MiniMax places raw storage economics at roughly **$220/GB** for GPU HBM and **$10–34/GB** for host DRAM versus **$1.25/GB** for NVMe SSDs—the same [HBM memory wall](/tutorials/tpu-8i-max/) driving both specialized accelerators and [cloud GPU rental economics](/tutorials/cloud-gpu-prices/).

Prior sparse-attention SSD systems such as SolidAttention and Janus keep the model unchanged and target local SSDs attached to a single node. Moving to a disaggregated SSD pool across nodes—required for [disaggregated prefill and decode](/tutorials/cerebras-disaggregated-inference/) and global prefix deduplication across data-parallel ranks—exposes three bottlenecks measured in Section 3 of the paper:

1. **Cross-node latency and CPU I/O saturation.** Adding RoCEv2 doubles the median latency of a single 4 KiB read from **32.3 µs** (local `fio` at queue depth 1) to **65.6 µs** (82.4 µs P99). If a layer fetches 16 blocks serially over the network, median latency reaches **802.1 µs**—almost an entire 812 µs decode layer. Meanwhile, driving small random reads from the host CPU saturates quickly: on eight local SSDs, `fio` with interrupt coalescing plateaus at **20.6 MIOPS** at 4 jobs per SSD (27.8 equivalent cores) and burns **42.4 cores** at 8 jobs per SSD with zero extra throughput, whereas GPU-issued 4 KiB random reads reach **28.2 MIOPS** at one job per SSD. Sub-page fetches compound the waste: reading a single 256-byte per-token KV entry still pulls a 4 KiB flash page, discarding **93.8%** of transferred bytes.
2. **Uncompressed indexer compute and HBM bloat.** Sparse attention bounds attention compute to O(Lk), but the indexer scoring every historical token still scales as O(L²) in context length. On MiniMax-M4 at 1M context, the indexer grows from **16%** of per-layer decode compute at batch size 2 to **56%** at batch size 64 and **63%** at batch size 128 (excluding SSD I/O), and from **17%** at 64K to **66%** at 1M during 16K-token append prefill. Memory follows the same curve: once main KV is offloaded to SSD with a 16K-token HBM working set (0.27 GiB/request), unpooled FP4 index keys (72 B/token/layer including scales) expand from **0.30 GiB** at 64K to **4.78 GiB** at 1M, taking **53%–95%** of each request's HBM KV footprint.
3. **Training-free speculation forces critical-path corrective reads.** Janus runs layer L's indexer on an earlier layer's hidden state to speculate which blocks to prefetch, then re-runs exact indexing at layer L and issues synchronous corrective reads for misses. On MiniMax-M4 without retraining, feeding layer L's indexer an earlier hidden state omits a median of **12.4%** (layer L−1 pre-attention), **16.0%** (layer L−2 pre-MoE), or **18.0%** (layer L−2 pre-attention) of target blocks, peaking at **47%–54%** in the worst layers. Skipping corrective reads degrades accuracy; executing them stalls attention for **20.5%–23.4%** of decode rank time.

| 4 KiB Read Path (MiniMax RoCEv2 Testbed) | Blocks | P50 Latency (µs) | P99 Latency (µs) | Amortized / Block (µs) |
|---|---:|---:|---:|---:|
| Local NVMe (`fio`, QD1) | 1 | 32.3 | 37.1 | 32.3 |
| Remote NVMe, single read (1 SSD) | 1 | 65.6 | 82.4 | 65.6 |
| Remote NVMe, serial completion (1 SSD) | 16 | 802.1 | 825.6 | 50.1 |
| Remote NVMe, batched read (1 SSD) | 64 | 137.0 | 155.7 | 2.14 |

*Source: MFlashKV paper, Table 1 (p. 7) and Section 8.5 (p. 27). Multi-block rows report full-batch completion time.*

## KV cache SSD offloading: MFlashKV's 4-part model-storage co-design {#kv-cache-ssd-offloading-architecture}

MFlashKV eliminates the host DRAM tier by treating block-selection timing, index size, block alignment, and cache pooling as joint model–storage choices so every remote SSD fetch finishes before target attention starts. It replaces fixed-model speculative prefetching with four linked components: trained 2-layer lookahead selection, a 14.2x smaller HBM-resident index, 4 KiB page-aligned shared KV blocks, and one global exact-LRU HBM pool warmed from prefill.

<img src="/images/mflashkv-ssd-kv-cache/mflashkv-architecture.webp" alt="MFlashKV system architecture showing Serving GPU modules (Indexer with 4:1 pooled FP4 index, MFlashKV cache planner, GPU-driven I/O engine) reading 4 KiB KV blocks from a Disaggregated SSD Pool over RDMA while bypassing remote CPU cores" width="1600" height="486" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*End-to-end MFlashKV read path for decode layer L: steps 1–3 run selection and HBM LRU planning on GPU, steps 4–7 issue and complete batched 4 KiB reads from remote NVMe staging slots without remote CPU involvement, and step 8 hands ready KV to attention. Source: MFlashKV paper, Figure 6 (p. 10).*

### 2-layer pre-MoE lookahead: creating a 1.5-layer overlap window {#two-layer-lookahead}

For every offloaded layer L (layers 2–67 of 68-layer MiniMax-M4), MFlashKV routes the detached residual state right after layer L−2's attention—before layer L−2's MoE block—into layer L's Index Branch. Layer L re-normalizes that early residual with its own RMSNorm parameters (stopping gradients into the shared norm weights) and produces both its index queries (16 heads, dim 128) and index key (1 shared head) in one shared representation space. Attention at layer L then consumes those exact Top-k block IDs (`k = 128`) directly, with zero second-pass re-indexing and zero corrective reads.

<img src="/images/mflashkv-ssd-kv-cache/lookahead-schedule.webp" alt="MFlashKV offloaded-layer execution schedule showing layer L indexer overlapping layer L-2 MoE and all-to-all communication while batched KV issue and finish span layer L-1 before layer L attention" width="1600" height="416" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Execution schedule across layers L−2, L−1, and L: selection runs on a side stream alongside layer L−2's MoE all-to-all phases, leaving the entire duration of layer L−1 for remote SSD reads. Source: MFlashKV paper, Figure 8 (p. 13).*

That tap point opens a two-part latency budget: index selection and cache planning fit inside layer L−2's MoE block (filling idle GPU compute cycles during expert-parallel all-to-all communication), while batched SSD reads execute across the entire duration of layer L−1. Picking layer L−1 pre-attention would force indexing and remote reads to share a single layer; picking layer L−2 pre-attention adds another attention layer of state drift without widening the fetch window. Layers 0 and 1 have no source two layers earlier and keep their KV resident in HBM; layers 2–5 tap MiniMax-M4's four dense early layers (0–3), which lack MoE all-to-all gaps and produce small read stalls at lower batch sizes that vanish as batch size increases.

### 4x Softmax Pool and 4 KiB page-aligned shared KV {#softmax-pool-4kib-layout}

Lookahead only hides indexing if the scan fits inside layer L−2's MoE block and the full index fits in HBM without capping concurrency. Naive 4x uniform average pooling (`AvgPool`) dilutes high-scoring tokens and breaks retrieval. MFlashKV instead trains a per-layer learnable probe (`d = 128`, initialized to the offline mean of index queries) called **Softmax Pool**, which computes softmax weights across each non-overlapping 4-token window so salient keys dominate their pooled representative. Quantizing each pooled key to FP4 (72 bytes including 8 bytes of scales) amortizes to **18 bytes per token per layer**—shrinking each 16-token block's index from **4,096 bytes (FP16) to 288 bytes**, a **14.2x** total reduction (4x over unpooled FP4). Because the compressed index stays resident in HBM, selection never reads SSDs.

On the Main Branch, MFlashKV pairs that block size with a shared-KV Multi-Query Attention layout: all 128 query heads share one 256-dimensional FP8 vector per token, applying RoPE to the first 64 dimensions for the key and reusing the remaining 192 rotation-free dimensions directly as the value. One 16-token block therefore occupies `16 × 256 = 4,096 bytes`—mapping **one cache miss to one aligned 4 KiB NVMe page read and one HBM cache slot**, eliminating sub-page read amplification. This contrasts with local single-GPU designs like [Qwen 4 35B A3B's local SSD offloading](/tutorials/qwen-4-35b-a3b-benchmarks/), which target single-node host-attached NVMe rather than cluster-wide disaggregated pools.

### Global exact-LRU HBM pool and prefill tail warm-up {#global-lru-prefill-warmup}

Even with a full layer of fetch slack, worst-case miss bursts across a GPU's batch must stay bounded. Replaying 1,533 production decode traces (64K–512K+ tokens), MiniMax finds that 8 speculative query tokens selecting 128 blocks each (1,024 selections/layer/step) collapse to **294–311 distinct blocks**, with roughly two-thirds reselected on the next step. Misses, however, skew heavily across layers (clustering in layers 5–8 and layer 64, which miss ~2x the mean and ~6x the coldest layer) and across short versus long requests.

Instead of per-request, per-layer partitions (as in HiSparse), MFlashKV puts all spare decode GPU HBM into **one global exact-LRU pool** shared across every offloaded layer and request. At a 32K-token per-request-per-layer quota (64 mixed-length requests), global pooling lifts mean hit rate from **91.9% to 93.8%** and raises the worst-layer hit rate from **85.2% to 89.3%**, cutting busiest-layer reads by **30%**—fewer reads than isolated partitions achieve with double the HBM. Tracking recency in 256-slot descriptor blocks keeps eviction exact across plans in GPU memory without per-slot pointer chasing or per-slot pins, while freeing a paused history invalidates its slots in O(1) via a generation counter.

To fix cold starts after prefill—where decode step 1 otherwise misses every historical block and reads ~12x a steady-state step—prefill records the union of Top-k blocks selected by up to the last **512 newly computed prompt tokens** (capped at 2,048 blocks/layer, or 512 MiB/request) and writes them from prefill HBM into decode HBM over RDMA before step 1 begins. That prefill tail warm-up lifts step-1 hit rate to **84%** (versus **49%** for preloading 32K contiguous recent tokens and **18%** for random blocks), raises per-request turn hit rate from **81.6% to 90.5%**, and cuts decode-time SSD reads by **25%**.

## GPU-driven RDMA to NVMe I/O: how MFlashKV bypasses remote CPUs {#gpu-driven-rdma-nvme-io}

MFlashKV eliminates per-I/O CPU intervention on both the serving and storage nodes by letting GPU warps construct 64-byte NVMe commands, write them directly to remote NVMe submission queues over one-sided RoCEv2 RDMA, ring PCIe MMIO doorbells, and pull 4 KiB pages back into reserved HBM slots—all captured inside a single [CUDA Graph](/tutorials/megakernel-vs-cuda-graphs/).

<img src="/images/mflashkv-ssd-kv-cache/gpu-rdma-nvme-io.webp" alt="Asynchronous sequence diagram of MFlashKV GPU-driven RDMA-to-NVMe reads showing issue kernel writing SQEs and SQ-tail doorbell, SSD executing 4 KiB reads autonomously without polling, and finish kernel pulling CQEs and KV pages in one RDMA chain" width="1600" height="841" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Split issue/finish cross-node I/O protocol: the issue kernel posts commands and exits so GPU SMs run layer L−1 compute while SSDs read autonomously; the finish kernel retrieves completions and 4 KiB pages in one fenced RDMA chain before layer L attention starts. Source: MFlashKV paper, Figure 12 (p. 20).*

During initialization, a Linux kernel module (`mflashkv_target.ko`) on the storage host claims exclusive ownership of each NVMe controller, creates dedicated submission and completion queues (SQ/CQ) per GPU link with one 4 KiB staging slot per queue entry (only 1 MiB of staging plus 20 KiB of SQ/CQ at depth 256), and exports five RDMA memory regions: SQ, CQ, staging buffer, SQ-tail doorbell, and CQ-head doorbell. CPUs handle setup and recovery only; zero CPU cores participate in data-path reads or writes.

Two micro-architectural choices make this transport viable during decode:

- **Chained one-sided submission and split `issue` / `finish` kernels.** In MiniMax's baseline protocol, the GPU waits for an SQ readback before ringing the doorbell; MFlashKV's `issue` kernel instead posts the SQ write, an 8-byte ordering readback, and a fenced SQ-tail doorbell write as one ordered RDMA chain—cutting median submission latency **3.4x** from **55.26 µs to 16.22 µs** (and whole-batch latency from **151.39 µs to 110.11 µs**, −27%, on 150 reads across 8 remote SSDs). Immediately after `issue` returns, no resident polling kernel occupies GPU SMs (unlike synchronous GPU-initiated designs such as BaM). Deferring `finish` until just before layer L saves **16.0–75.2 µs** at layer 31, estimating **1.1–5.0 ms/step (2.7%–4.4% of decode step time)** across 66 offloaded layers.
- **Device-side miss counts keep I/O inside captured graphs.** Because the cache planner writes each layer's miss list and `d_count` directly to GPU memory, `issue` reads variable miss counts on-device with no GPU-to-host synchronization or per-layer graph break. Asynchronous CPU schedulers stay ahead of the GPU, and completed 16-token decode blocks write back to SSDs on separate low-priority queues with NVMe FUA (force unit access).

Across MiniMax's storage microbenchmarks, single-node bandwidth across 1–8 SSDs scales **7.92x** (**99.0%** linear efficiency). In a paced cross-node scaling test from 1 to 32 GPU/SSD pairs (512 random 4 KiB reads per batch at a 1 ms nominal period across 5.22 million calls), P50 and P99 batch service latency rose **6.6%** and **4.4%** with zero I/O or data-validation errors and no call above 5 ms (the authors note this paced test validates post-admission latency stability rather than sustained saturation throughput).

## MFlashKV paper benchmarks: SSD vs All-HBM, DRAM, HiCache, and Janus {#mflashkv-paper-benchmarks}

Under a 25 ms median TPOT ceiling on MiniMax-M4, MFlashKV sustains **53.8K output tokens/s** from 32 disaggregated NVMe SSDs—**1.39x** All-HBM (38.8K), **1.39x** SGLang HiCache (38.6K), and **1.25x** a stronger host-DRAM baseline (`MFlashKV (DRAM)`, 42.9K)—while Janus misses the 25 ms target at every tested load. All results in Section 8 are MiniMax's own cluster measurements: three pipeline-parallel prefill instances plus one 16-rank DP-attention / EP-MoE decode instance serving 429 replayed DeepSWE agent sessions (51,225 requests, averaging 114.4K prompt tokens and 0.77K output tokens) with simulated speculative decoding (`p = 0.8` acceptance, averaging 4.16 tokens/step) and 90% GPU HBM allocated to weights and KV.

| System | KV Tier | Peak Tok/s (≤20 ms TPOT) | Peak Tok/s (≤25 ms TPOT) | 768 Sessions (Tok/s / P50 TPOT / Stall) | 1,920 Sessions (Tok/s / P50 TPOT / Stall) | Primary Bottleneck |
|---|---|---:|---:|---|---|---|
| All-HBM | GPU HBM | 38.8K | 38.8K | 38.8K / 14.2 ms / N/A | Collapses at 1,152 (2.1K) | HBM capacity |
| HiCache (SGLang) | HBM + DRAM | 38.5K | 38.6K | 38.5K / 14.8 ms / N/A | Exceeds DRAM | Step time & DRAM copy |
| MFlashKV (DRAM)* | HBM + 1.4 TB DRAM/node | 42.9K | 42.9K | 37.0K / 15.1 ms / 0.0% | Exceeds DRAM | Per-node DRAM capacity |
| Janus (SSD) | Disaggregated SSD | — | — | 22.6K / 27.8 ms / 23.4% | 35.7K / 45.9 ms / 20.6% | Corrective read stalls |
| **MFlashKV (SSD)** | **Disaggregated SSD** | **47.6K** | **53.8K** | **38.5K / 14.2 ms / 1.7%** | **53.8K / 23.1 ms / 0.2%** | Largest load tested |

*Source: MFlashKV paper, Table 3 (p. 23) and Figure 13 (p. 22). \*MFlashKV (DRAM) substitutes pinned host DRAM for SSD while keeping MFlashKV's lookahead and global cache, making it stronger than stock HiSparse.*

Three regimes show how storage capacity turns directly into serving throughput:

- **Inside HBM (768 sessions):** MFlashKV delivers **38.5K tok/s**—**99.3%** of All-HBM (38.8K)—at an identical **14.2 ms** median TPOT and only **1.7%** read stall. On the exact same SSDs, Janus stalls **23.4%** of decode time on corrective reads, dropping throughput to **22.6K tok/s** at **27.8 ms** median TPOT (MFlashKV delivers **1.71x** Janus's throughput at **48.9%** lower median TPOT).
- **Past HBM, inside DRAM (1,152 sessions):** Active decode histories (~7.7M tokens/rank) exceed the 5.45M-token HBM pool (~48 mean-length requests). All-HBM evicts and recomputes histories, collapsing to **2.1K tok/s**. HiCache restores evicted histories from host DRAM—copying **29.9 TB** (~3.1 GB/s/rank) over 600 s—holding throughput flat at **38.6K tok/s** while TPOT jumps to **23.3 ms**. MFlashKV keeps only active working sets in HBM and reaches **47.6K tok/s** at **17.1 ms** median TPOT (**0.8%** stall, **58.4 req/s** vs **54.0** for DRAM and **48.3** for HiCache), beating even the DRAM baseline because the shared SSD pool avoids per-node DRAM affinity skew across decode ranks.
- **Past DRAM (1,536–1,920 sessions):** Only SSDs retain full histories. MFlashKV reaches **53.8K tok/s** and **70.0 completed req/s** at 1,920 sessions (**23.1 ms** median TPOT, **32.8 ms** P99 TPOT, **0.2%** read stall), delivering **1.51x** Janus's throughput (**35.7K tok/s**, **45.9 ms** median TPOT, **20.6%** stall, **42.9 req/s**). Larger decode batches widen the compute window for early dense layers, driving read stalls down from 1.7% (768 sessions) to 0.2% (1,920 sessions).

<img src="/images/mflashkv-ssd-kv-cache/fixed-batch-and-cache-quota.webp" alt="Four-panel chart of MFlashKV fixed-batch decoding: (a) decode throughput scaling to 59.1K tok/s at batch 128 per rank, (b) SSD read volume reaching 205.9 MB/rank/step at 2.32% miss rate, (c) KV fetch finishing ahead of layer-32 overlap window, and (d) cache-quota sweep showing step overhead jumping 276–464% at 4K tokens" width="1600" height="904" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Fixed-batch scaling and cache-quota sweep on MiniMax-M4: at equal batch size, MFlashKV matches 95.1%–97.5% of All-HBM and then climbs to 59.1K tok/s at 128 requests/rank; cutting the per-request HBM cache quota below 8K tokens hits a steep thrashing cliff at 4K (+276% to +464% step overhead). Source: MFlashKV paper, Figure 14 (p. 24).*

Fixed-batch and schedule ablations isolate where the speed comes from. At equal batch sizes, MFlashKV tracks **95.1%–97.5%** of All-HBM and climbs to **59.1K tok/s** at 128 requests/rank (**15.5%** above `MFlashKV (DRAM)`'s peak of 51.2K at batch 64), pulling **205.9 MB/rank/step** (**2.32%** deduplicated miss rate) while finishing **0.12–0.28 ms** ahead of layer-32 attention at every batch size. At batch 64 per rank (4 accepted tokens/step), shrinking the cache quota from 64K to 12K tokens adds at most **1.7%** step-time overhead (7%–8% at 8K), whereas an isolated per-layer LRU like HiSparse would overflow on **85%** of traces at 8K because the busiest layer averages 9.2K active tokens. Dropping to a 4K quota crosses below the 294–311 distinct blocks needed per step and causes step time to blow up **3.8–5.6x**.

<img src="/images/mflashkv-ssd-kv-cache/step-time-ablation-vs-janus.webp" alt="Horizontal stacked bar chart comparing decode-step time breakdown at 64K and 8K cache quotas for No lookahead, 0.5-layer lookahead, Janus d=1, Janus d=2, and MFlashKV, showing MFlashKV cutting exposed KV read to 0.59 ms and 0.86 ms versus 9.42 ms and 19.03 ms for Janus" width="1600" height="347" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Fetch-schedule ablation at batch 64/rank: MFlashKV keeps 97.1%–97.2% of step time in model compute and communication (77.5 ms at 64K, 84.5 ms at 8K), cutting exposed KV reads to 0.59–0.86 ms versus 9.42–22.08 ms for Janus. Source: MFlashKV paper, Figure 15 (p. 25).*

Comparing schedules with identical selections explains why Janus trails even when predicting two layers ahead (`d = 2`): Janus's corrective pass still exposes **9.42–9.66 ms/step** of KV reads at 64K (**19.03–22.08 ms** at 8K), and its speculative reads (~70% of read bytes) contend with model kernels—slowing attention **1.5x** and MoE **1.3x** at 8K while faster ranks wait at MoE dispatch/combine barriers. MFlashKV leaves only **0.59 ms** (64K) and **0.86 ms** (8K) of KV read time exposed.

## MFlashKV model retraining cost: training-free accuracy drop vs recovery {#mflashkv-retraining-accuracy}

MFlashKV cannot be bolted onto an existing sparse-attention checkpoint without retraining: applying 2-layer pre-MoE lookahead and 4x Softmax Pool together without adaptation drops RULER-32K multi-key retrieval on MiniMax-M4 from **81.8% to 32.8%**, and uniform 4x AvgPool alone collapses it to **28.2%**. Full recovery required two-stage continued mid-training—first enabling 2-layer lookahead, then enabling 4x Softmax Pool with window-level KL distillation—requiring roughly **420B tokens** to restore long-context scores across 256K–512K evaluations.

| Adaptation Regime / Benchmark | Unadapted / Pre-Switch Baseline | Training-Free / Initial Switch | After Continued Training / Post-SFT |
|---|---:|---:|---:|
| RULER-32K MK (early 32K ckpt, 2-M lookahead only) | 81.8% | 70.2% | — |
| RULER-32K MK (early 32K ckpt, 4x AvgPool only) | 81.8% | 28.2% | — |
| RULER-32K MK (early 32K ckpt, 4x Softmax Pool only) | 81.8% | 53.2% | — |
| RULER-32K MK (early 32K ckpt, 2-M + 4x Softmax Pool) | 81.8% | 32.8% | — |
| RULER-128K MK (mid-training switch, 2-M lookahead) | 98.0% | 97.6% | 99.8% |
| RULER-512K avg (mid-training switch, 4x Softmax Pool) | 78.5% | 70.2% | 78.2% (~420B tok) |
| LongBio-512K (mid-training switch, 4x Softmax Pool) | 71.7% | 64.6% | 72.1% (~420B tok) |
| Post-SFT AIME (P50/P95 context 6.5K / 58K) | 87.39% | — | 88.52% (MFlashKV) |
| Post-SFT MMMU-Pro (P50/P95 context 2.9K / 25K) | 73.86% | — | 73.37% (MFlashKV) |
| Post-SFT DeepSWE (P50/P95 context 294K / 440K) | 40.22% | — | 43.48% (+3.26 pp) |

*Source: MFlashKV paper, Tables 4, 5, and 6 (pp. 26–27). Training-free rows test an early 32K pre-training checkpoint; mid-training rows test later long-context checkpoints; post-SFT rows compare identically fine-tuned variants.*

Two nuances stand out in Tables 4–6. First, MiniMax did not restart pre-training from scratch: keeping existing optimizer states and learning-rate schedules produced a matched-batch language-modeling loss shift of just **0.002** on the lookahead switch, with global gradient norm spiking briefly before settling. Second, after SFT under an identical recipe, MFlashKV stayed within **−0.49 to +1.13 percentage points** of the unmodified baseline on MMMU-Pro and AIME while gaining **+3.26 percentage points** on long-horizon DeepSWE (43.48% vs 40.22%). For frontier labs training their own sparse-attention models, a 420B-token mid-training switch is tractable; for serving teams running off-the-shelf open weights, it means MFlashKV's full paper speedups only apply to models explicitly trained with the lookahead and Softmax Pool interface.

## MiniMax MFlashKV open source engine: what ships vs hardware limits {#minimax-mflashkv-open-source-engine}

The MIT-licensed **MiniMax MFlashKV open source engine** (`MiniMax-AI/MFlashKV`, commit `d9abc9d`) ships the C++17 accelerator-driven 4 KiB NVMe I/O library (`include/mflashkv/`, `src/cuda/`, `src/ascend/`), the Linux kernel storage target (`target/mflashkv_target.c`, `target_ctl.c`, `target_hbm.c`), and single-block read/write examples—not the full sparse-attention serving stack described in the paper. Teams cloning the repository to deploy SSD KV cache offloading must still bring or build three missing pieces: a lookahead-adapted model and indexer, the global exact-LRU HBM cache planner with prefill warm-up, and serving-engine integration (vLLM, SGLang, or custom runtime).

For engineers evaluating the released transport layer itself—for example, to integrate CPU-bypass NVMe I/O into a custom inference engine or [FP4 serving stack on high-memory GPUs](/tutorials/glm-5-3-nvfp4/)—the `IoLink` / `IoBatch` API is clean and uniform across both backends (`mflashkv::cuda` and `mflashkv::ascend`), accepting a device-side request count `d_count`, 64-byte-aligned `IoStatus` results (avoiding AIV cache-line sharing), and two-stage stream launches (`submit_batches` → independent work → `finish_batches`) with `Fused` (default) or `Pipelined` CUDA read policies. Deployment, however, carries strict hardware and operational boundaries verified in `README.md` and `API_IOLINK.md`:

- **NVIDIA CUDA local SSD:** Requires Linux x86-64, Hopper (`sm_90`) or newer GPU, CUDA Toolkit 12.2+, and direct GPU access to the SSD doorbell (`make cuda-local DEPTH=256`). Default completion uses Hopper TMA and 16 warps to scatter pages.
- **NVIDIA CUDA RoCEv2 (cross-node):** Adds a RoCEv2 NIC supported by **DOCA GPUNetIO 3.4**, `libibverbs`, `libmlx5`, and GPUDirect RDMA peer-memory registration (`DEPTH` of 256, 512, 1024, or 2048).
- **Huawei Ascend 950 AIV:** Linux AArch64 with Ascend 950 AIV, UDMA, CANN 9.2.0 (Bisheng), matching ACLSHMEM source/library, and `hcomm` v9.2.2 HCCP headers—currently limited to a **local-host CPU URMA endpoint at fixed depth 256**, not cross-node RDMA.
- **Exclusive raw SSD takeover:** Loading `mflashkv_target.ko` unbinds Linux's native `nvme` driver and takes exclusive control of the PCIe NVMe controller via `/dev/mflashkv_target` (requiring `PAGESIZE=4096` and `CAP_SYS_RAWIO`). Linux loses block-device and filesystem visibility while the module is active, and raw 4 KiB writes address namespace 1 from block 0—meaning any write against a non-dedicated drive can permanently destroy partition tables and filesystems.
- **PCIe topology bottleneck:** Section 9 of the paper notes that in standard eight-GPU servers, eight host-attached PCIe ×4 SSDs expose only 32 lanes against 128 GPU host lanes (one quarter of GPU–host bandwidth) and force NIC-to-SSD traffic across the CPU root complex. MiniMax proposes future hardware routing four ×4 SSDs (16 lanes) off each GPU's paired NIC PCIe switch—up to 32 SSDs per eight-GPU server—to match host-DRAM bandwidth ceilings without CPU traversal.

For teams building long-horizon agent clusters, MFlashKV defines two concrete engineering paths: labs training sparse-attention models can co-design 2-layer lookahead, Softmax Pool compression, and 4 KiB shared-KV blocks during mid-training to drop host DRAM from the KV hierarchy altogether, while inference infrastructure teams on Hopper+ GPUs (with DOCA 3.4) or Ascend 950 NPUs can adopt the MIT-licensed `IoLink` engine today as a CPU-bypass NVMe transport on dedicated raw drives—knowing they must still supply their own cache planner and model-side prefetch window.

## References {#references}

1. Weiqi Xu, Weiwei Chen, Xunhao Lai, et al. (MiniMax, Peking University, UCAS), *MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving* (December 6, 2026): [https://arxiv.org/abs/2612.09588](https://arxiv.org/abs/2612.09588)
2. MiniMax-AI, *MFlashKV Official Repository (MIT License, README, DESIGN.md, API_IOLINK.md, CUDA/Ascend/Target Source)* (accessed December 10, 2026, commit `d9abc9d`): [https://github.com/MiniMax-AI/MFlashKV](https://github.com/MiniMax-AI/MFlashKV)
3. MiniMax, *MFlashKV Open-Source Announcement: Chinese-Made SSDs Cut KV Cache Costs by About 99%* (December 2026): [https://www.minimax.io/blog/mflashkv-open](https://www.minimax.io/blog/mflashkv-open)
4. MiniMax, *MiniMax-M4: Scaling Model Intelligence Under Compute Constraints (Technical Report)* (December 3, 2026): [https://github.com/MiniMax-AI/MiniMax-M4](https://github.com/MiniMax-AI/MiniMax-M4)


