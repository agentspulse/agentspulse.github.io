---
layout: article-sky
article_variant: research-review
lang: en
title: "QVAC Grid Benchmarks vs vLLM & SGLang: C++ Architecture, Sidecar & Limits"
seo_title: "QVAC Grid Benchmarks vs vLLM & SGLang: C++ Architecture & Limits"
description: "QVAC Grid claims 2.6x over SGLang on NVIDIA GPUs. Here is how its lead shrinks at 64 users, where vLLM wins, how the Python sidecar works, and limits."
keywords: "qvac grid, llm inference, llm inference engines, tether qvac, tether qvac fabric"
tags: [llm-inference, open-weight-models, ai-infrastructure, benchmarks, cuda]
categories: [ai-infrastructure]
permalink: /tutorials/qvac-grid-benchmarks/
thumbnail: "/images/qvac-grid-benchmarks/cover.jpg"
og_image: "/images/qvac-grid-benchmarks/cover.jpg"
date: 2026-12-19
last_modified_at: 2026-12-19
author_name: "AgentsPulse Editorial Team"
cover_alt: "Official Tether QVAC Grid banner showing optical signal lines connecting eight NVIDIA GPUs inside an open server rack"
cover_width: 1200
cover_height: 670
zoomable_images: true
review_eyebrow: "AI infrastructure"
research_scope: "Tether QVAC engineering post 'QVAC Grid Under The Hood' & embedded benchmark JSON (Dec 18, 2026) · 'Introducing QVAC Grid' launch post · tetherto/qvac-grid README, docs/ARCHITECTURE.md, and docs/RUNNING.md, all read Dec 19, 2026"
scope_note: "Every throughput, prompt-processing, and GPU-memory measurement below comes from Tether QVAC's December 2026 self-reported benchmarks (vLLM 0.35.0 and SGLang nightly 51d9f3de). No independent third-party reproduction existed at publication time, and we did not run our own GPU node."
dek: "Tether QVAC open-sourced QVAC Grid on December 18, 2026 under Apache 2.0, porting SGLang's serving loop into pure C++20 and LibTorch. The launch headline cites 2.6x higher speed than SGLang on 8x B300, yet the raw benchmark tables tell a narrower story: at 64 concurrent users on B300, QVAC Grid leads vLLM 0.35.0 by 7.3%, vLLM beats Grid on Qwen3.8-Flash-Next at every user count, and host deployment still requires a Python compile sidecar."
key_takeaways:
  - "The 2.6x headline comes from a single user running DeepSeek V4.1 Flash on 8x B300 against SGLang (509 vs 195 tok/s). At 64 concurrent users on the same hardware, QVAC Grid reaches 14,672 tok/s against vLLM 0.35.0's 13,675 tok/s (+7.3%) and SGLang's 8,748 tok/s (+67.7%)."
  - "On 8x H100 with a matched 39.28M-token KV cache, QVAC Grid generates 7,568 tok/s at 64 users (+24.4% over vLLM, +38.5% over SGLang) while cutting peak busiest-GPU memory by roughly 9 GiB (66.4 GiB vs vLLM's 75.4 GiB)."
  - "Tether's raw benchmark JSON contradicts the summary claim that Grid wins every tested model: on Qwen3.8-Flash-Next (2x H100), vLLM 0.35.0 beats QVAC Grid at every concurrency level on both 16K and 64K prompts, and SGLang uses less GPU memory."
  - "QVAC Grid removes Python and the GIL from qvac_grid_server and its GPU rank workers, but hosts still need a Python environment, nvcc, and a patched SGLang tree for the out-of-process compile sidecar, which pushes cold startup past 15 minutes."
  - "Launch support is narrow: five model families (DeepSeek V4.1 Flash, GLM-5.3, GLM-5.3-Flash, Qwen3.8-Flash-Next, Qwen3.8-27B) on four NVIDIA GPUs (H100, B300, RTX 5090, DGX Spark), with prefix caching disabled in all published benchmarks."
article_toc:
  - id: "qvac-grid-benchmarks-vs-vllm-sglang"
    label: "Benchmarks vs vLLM & SGLang"
  - id: "qvac-grid-prompt-processing-gpu-memory"
    label: "Prompt speed & GPU memory"
  - id: "qvac-grid-benchmark-methodology"
    label: "Benchmark methodology audit"
  - id: "qvac-grid-architecture-cpp-sidecar"
    label: "C++ loop vs Python sidecar"
  - id: "qvac-grid-supported-models-gpus"
    label: "Supported models & GPUs"
  - id: "how-to-deploy-qvac-grid"
    label: "Deploy & OpenAI/Codex API"
  - id: "qvac-grid-production-limits"
    label: "Production limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/sarvam-token-factory/"
    title: "Sarvam Token Factory benchmarks"
    description: "How disaggregated prefill/decode and shared prefix caches behave against stock vLLM and SGLang."
  - url: "/tutorials/megakernel-vs-cuda-graphs/"
    title: "Megakernel vs CUDA Graphs + PDL"
    description: "Why CUDA graph replay and kernel launch overhead dominate decode latency on modern NVIDIA GPUs."
  - url: "/tutorials/deepseek-v4-1-flash-1214-benchmarks/"
    title: "DeepSeek V4.1 Flash 1214 benchmarks"
    description: "Evaluations and long-context behaviour for the flagship model QVAC Grid benchmarks."
---

**QVAC Grid** hits 509 output tokens per second for a single user running DeepSeek V4.1 Flash on eight NVIDIA B300 GPUs—2.6 times SGLang's 195 tokens per second—and drops to a 7.3% lead over vLLM 0.35.0 once 64 users run concurrently on the same node. Released on December 18, 2026 under the Apache 2.0 license by Tether QVAC, the open-source LLM inference engine rewrites SGLang's Python scheduler, memory pools, and model runner into a C++20 and LibTorch server process.

Those two numbers frame the real engineering decision for teams operating dedicated NVIDIA hardware. Removing Python and the Global Interpreter Lock from the serving loop delivers measurable decode, prefill, and memory gains on large 8-GPU MoE deployments, especially on H100 nodes where CPU launch gaps and VRAM ceilings bind tightly. At the same time, inspecting Tether QVAC's raw benchmark JSON and repository documentation exposes where the gap narrows, where vLLM still wins, and why the five-model launch matrix keeps vLLM and SGLang in production for general workloads.

## QVAC Grid benchmarks vs vLLM and SGLang: 1 user vs 64 users {#qvac-grid-benchmarks-vs-vllm-sglang}

Across Tether QVAC's December 2026 vendor benchmarks, QVAC Grid leads both vLLM 0.35.0 and SGLang nightly (`51d9f3de`, December 8) in multi-user generation throughput on DeepSeek V4.1 Flash, GLM-5.3, and GLM-5.3-Flash, while trailing vLLM on Qwen3.8-Flash-Next at every concurrency level. Every test fed 16,384-token (16K) or 65,536-token (64K) prompts built from ShareGPT simultaneously to all concurrent users and measured aggregate output tokens per second across 1,024-token completions after the first token.

<img src="/images/qvac-grid-benchmarks/qvac-grid-vs-vllm-sglang-benchmarks.webp" alt="Horizontal bar chart comparing total generation throughput in tokens per second across QVAC Grid, vLLM 0.35.0, and SGLang nightly 51d9f3de on 16K-token prompts: DeepSeek V4.1 Flash on 8x B300 at 64 users (14,672 vs 13,675 vs 8,748), DeepSeek V4.1 Flash on 8x H100 at 64 users (7,568 vs 6,082 vs 5,463), GLM-5.3-NVFP4 on 8x B300 at 64 users (6,515 vs 5,509 vs 4,622), and Qwen3.8-Flash-Next on 2x H100 at 32 users where vLLM leads at 2,199 vs QVAC Grid 2,164 and SGLang 1,877" width="1600" height="1040" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*High-concurrency generation speed across four models on 16K-token prompts (prefix caching off). Based on Tether QVAC's December 2026 benchmark dataset at [QVAC Grid Under The Hood](https://qvac.tether.io/blog/qvac-grid-under-the-hood).*

On the flagship model, [DeepSeek V4.1 Flash 1214](/tutorials/deepseek-v4-1-flash-1214-benchmarks/), the gap between QVAC Grid and vLLM depends heavily on both GPU generation and batch size. At one user, CPU scheduling overhead dominates a fast B300 step, so QVAC Grid's native C++ loop nearly doubles vLLM and reaches 2.61× SGLang. At 64 concurrent users, GPU compute and memory bandwidth absorb more of each step, narrowing Grid's edge over vLLM on B300 to 7.3% at 16K prompts and 5.7% at 64K prompts.

| Model & GPU setup (16K prompt unless noted) | Users | QVAC Grid (tok/s) | vLLM 0.35.0 (tok/s) | SGLang `51d9f3de` (tok/s) | Grid vs vLLM |
|---|---:|---:|---:|---:|---:|
| DeepSeek V4.1 Flash · 8× B300 | 1 | **509** | 270 | 195 | +88.5% |
| DeepSeek V4.1 Flash · 8× B300 | 64 | **14,672** | 13,675 | 8,748 | +7.3% |
| DeepSeek V4.1 Flash · 8× B300 (64K) | 64 | **10,496** | 9,926 | 3,320 | +5.7% |
| DeepSeek V4.1 Flash · 8× H100 | 1 | **337** | 279 | 201 | +21.1% |
| DeepSeek V4.1 Flash · 8× H100 | 64 | **7,568** | 6,082 | 5,463 | +24.4% |
| DeepSeek V4.1 Flash · 8× H100 (64K) | 1 | 268 | **274** | 166 | -2.2% |
| DeepSeek V4.1 Flash · 8× H100 (64K) | 64 | **4,636** | 4,010 | 2,307 | +15.6% |
| GLM-5.3-NVFP4 · 8× B300 | 64 | **6,515** | 5,509 | 4,622 | +18.3% |
| GLM-5.3-Flash-NVFP4 · 8× B300 | 64 | **13,152** | 12,365 | 7,238 | +6.4% |
| GLM-5.3-Flash-NVFP4 · 8× H100 | 48 | **3,505** | 2,920 | 2,636 | +20.0% |
| Qwen3.8-Flash-Next · 2× H100 | 32 | 2,164 | **2,199** | 1,877 | -1.6% |
| Qwen3.8-Flash-Next · 2× H100 (64K) | 8 | 765 | **795** | 693 | -3.8% |

*Source: Tether QVAC December 2026 vendor benchmark JSON (`qvac-grid-under-the-hood`). Figures rounded to whole tokens/s.*

Three details stand out in that table compared with social-media summaries of the release:

- **H100 gains hold up better under load than B300 gains.** On 8× H100 running DeepSeek V4.1 Flash at 64 users, Grid leads vLLM by 24.4% (16K) and 15.6% (64K). On 8× B300, vLLM closes most of the gap at 64 users while SGLang collapses sharply at 64K prompts (dropping to 3,320 tok/s, less than a third of Grid's 10,496 tok/s).
- **vLLM wins Qwen3.8-Flash-Next across every single point.** Although the launch blog summarizes Grid as "also the fastest on GLM-5.3, GLM-5.3-Flash and Qwen3.8-Flash-Next," the underlying JSON shows vLLM ahead on 2× H100 at 1, 8, and 32 users on 16K prompts (316.6, 1,217.8, and 2,198.8 tok/s vs Grid's 296.8, 1,204.0, and 2,163.5 tok/s) and at 1 and 8 users on 64K prompts (327.1 and 795.0 vs 314.4 and 764.8).
- **Single-user H100 anomalies.** vLLM also slightly edges out Grid at 1 user on DeepSeek V4.1 Flash 64K on 8× H100 (274.4 vs 268.4 tok/s) and on GLM-5.3-Flash 16K on both 8× H100 (213.6 vs 200.4) and 4× H100 (204.3 vs 195.8).

<p><strong>Self-hosting vs. shared endpoints.</strong> Reaching the multi-user throughput above requires renting or owning a full 4- to 8-GPU H100 or B300 node, which only pays back once sustained traffic fills those GPUs. Teams evaluating open and frontier models before committing to dedicated nodes can route standard OpenAI-compatible requests through a unified gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=qvac-grid-benchmarks" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> as an option.</p>
<p><small>Disclosure: this page contains an affiliate link. If you sign up through it, we may earn a commission at no extra cost to you.</small></p>

## QVAC Grid prompt processing and GPU memory vs vLLM and SGLang {#qvac-grid-prompt-processing-gpu-memory}

On prompt processing (prefill), QVAC Grid beat vLLM and SGLang in all 16 DeepSeek V4.1 Flash tests and all 8 GLM-5.3 tests, while cutting peak memory on the busiest H100 GPU by roughly 9 GiB under a matched KV cache budget. Tether defines prompt processing speed as total prompt tokens divided by elapsed time from test start until the last user receives their first token, so queueing time is baked directly into the rate.

The widest prefill margin appears at moderate concurrency rather than full saturation. With eight concurrent users sending 16K prompts to DeepSeek V4.1 Flash on 8× B300, QVAC Grid processed 418,700 prompt tokens per second—2.43× vLLM's 172,444 and 2.45× SGLang's 170,858. By 64 users, vLLM catches up substantially (510,900 vs Grid's 536,000 tok/s, a 4.9% difference), while SGLang stays at 252,236 tok/s. On GLM-5.3 (8× B300, 8 users, 16K prompts), Grid reached 105,068 prompt tok/s against 35,928 for vLLM (2.92×) and 55,621 for SGLang (1.89×). On Qwen3.8-Flash-Next (2× H100), Grid and vLLM roughly tie around 30.6K–31.8K tok/s while beating SGLang (~25K tok/s) by about 20%.

| Benchmark (16K prompt) | QVAC Grid | vLLM 0.35.0 | SGLang `51d9f3de` | Memory control |
|---|---:|---:|---:|---|
| DeepSeek V4.1 Flash · 8× H100 peak VRAM | **66.4 GiB** | 75.4 GiB | 77.0–78.1 GiB | Equal 39.28M-token KV pool |
| DeepSeek V4.1 Flash · 8× B300 peak VRAM | **207.3 GiB** | 225.2 GiB | 246.8 GiB | Non-matched engine defaults |
| GLM-5.3-NVFP4 · 8× B300 peak VRAM | **205.3 GiB** | 216.2 GiB | 210.0 GiB | Equal 17.9M-token KV pool |
| GLM-5.3-Flash · 8× H100 peak VRAM | 69.2 GiB | 71.9 GiB | **69.2 GiB** | Matched 48-user cap |
| Qwen3.8-Flash-Next · 2× H100 peak VRAM | 61.6 GiB | 67.0 GiB | **60.4 GiB** | Same node, 2 GPUs each |

*Peak VRAM recorded on the busiest GPU across concurrency levels. Source: Tether QVAC December 2026 benchmark JSON.*

The 9 GiB saving on 8× H100 is the most directly comparable memory figure because all three engines held the exact same 39.28 million KV-token pool. Part of that headroom comes from QVAC Grid sharing the target model's embedding and LM head with the MTP draft head instead of loading a separate copy, alongside lower non-Python runtime overhead. When allowed to claim that headroom on eight H100 80GB GPUs with MXFP4 experts, QVAC Grid's default pool scales to roughly 90 million KV tokens—enough for 90 concurrent users filling a 1-million-token context, though long-context requests share each shard's pool and queue before all slots saturate.

## QVAC Grid benchmark methodology: what the December 2026 tests left out {#qvac-grid-benchmark-methodology}

Tether QVAC's published launch flags reveal five caveats in the December 2026 benchmarks: prefix caching was disabled, parallelism differed across engines, GLM-5.3-Flash used asymmetric tuning and separate H100 nodes, and no third-party reproduction exists yet.

1. **Prefix caching was turned off in every test.** Coding agents and multi-turn assistants reuse 90%+ of prompt tokens across turns—the exact workload where shared KV stores determine real throughput, as shown in our [Sarvam Token Factory benchmark analysis](/tutorials/sarvam-token-factory/). Measuring only cold ShareGPT prompts isolates raw prefill and decode overhead, not cache hit routing or radix eviction.
2. **Parallelism topologies differed between vLLM and Grid/SGLang.** On DeepSeek V4.1 Flash, GLM-5.3, and GLM-5.3-Flash, vLLM 0.35.0 ran `TP1` with `DP8` and expert parallelism, whereas QVAC Grid and SGLang ran `TP8`, attention `DP8`, `EP8`, and a sharded output layer. That layout difference changes inter-GPU collective patterns across batch sizes.
3. **Engine-specific optimizations were asymmetric on GLM-5.3-Flash.** On 4× and 8× B300, QVAC Grid enabled `ReplaySSM` speculative verification and a 60 ms prefill delayer (2 ms for a lone request) so attention-DP shards prefill in sync, while SGLang ran a December 8 nightly (`51d9f3de`) with FlashInfer autotune disabled and without peak-memory logging.
4. **Hardware and memory controls were not identical across every series.** On DeepSeek V4.1 Flash 8× B300, each engine ran its own memory configuration (SGLang's 246.8 GiB peak came from a separate rerun without its token cap). On GLM-5.3-Flash 4× and 8× H100, QVAC Grid was measured on December 15 on a second H100 node of the same type rather than the earlier node used for vLLM and SGLang.
5. **No independent third-party reproduction exists yet.** QVAC Grid launched on December 18, 2026. Every number in this review is vendor self-reported, and H100 runs executed 4-bit MXFP4/NVFP4 expert weights using 16-bit math (Humming kernels on Grid and vLLM; Marlin on SGLang for GLM-5.3-Flash and Qwen3.8-Flash-Next) because H100 lacks native FP4 tensor cores.

## QVAC Grid architecture: C++ serving process vs Python compile sidecar {#qvac-grid-architecture-cpp-sidecar}

QVAC Grid splits execution along a strict process boundary: `qvac_grid_server` and every per-GPU `qvac_grid_rank_worker` run pure C++20 on LibTorch/ATen with zero Python interpreter, zero GIL, and `CUDA_DISABLE_PTX_JIT=1`, while a separate Python compile sidecar handles on-demand kernel compilation outside the serving process.

<img src="/images/qvac-grid-benchmarks/qvac-grid-runtime-boundary.webp" alt="Architecture diagram of QVAC Grid runtime boundary showing two zones: on the left, the C++20/LibTorch serving process tree with qvac_grid_server frontend, Rank 0 scheduler and ModelRunner, MessagePack/ZeroMQ dispatch to follower rank workers, AOT prebuilt kernel packages, and GPU execution layer with zero Python or NVRTC; on the right, the out-of-process Python compile sidecar (triton_compile_sidecar.py) compiling Triton, FlashInfer, CuTe DSL, DeepGEMM, TileLang, and Humming kernels into a persistent SHA-256 kernel cache loaded back by the GPU execution layer" width="1600" height="907" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Process boundary between QVAC Grid's C++ serving tree and its Python compile sidecar. Based on `tetherto/qvac-grid` [ARCHITECTURE.md](https://github.com/tetherto/qvac-grid/blob/main/docs/ARCHITECTURE.md) and [RUNNING.md](https://github.com/tetherto/qvac-grid/blob/main/docs/RUNNING.md).*

In Python-driven LLM inference engines like vLLM and SGLang, GPU kernels run in native CUDA, yet batch scheduling, request accounting, and kernel launch orchestration still pass through Python between steps. When a fast GPU finishes a decode step in sub-millisecond time—particularly at low concurrency or under speculative decoding—the GPU stalls waiting for the CPU scheduler. QVAC Grid targets that gap with four concrete mechanisms documented in `ARCHITECTURE.md`:

- **Native process tree and MessagePack/ZeroMQ dispatch.** One C++ frontend handles HTTP and tokenization and spawns one rank worker per local GPU via `posix_spawn`. Rank 0 broadcasts request batches and control steps over typed MessagePack/ZeroMQ frames; empty steps travel over a bounded process-shared semaphore queue, and any fatal worker crash brings the entire server down cleanly so health checks never lie.
- **Overlapped scheduling and breakable CUDA graphs.** `ModelRunner::decode_relay()` launches step N+1 on the GPUs before the CPU finishes post-processing step N. Decode replays fixed batch buckets via CUDA graphs (see our breakdown of [CUDA Graphs and kernel launch overhead](/tutorials/megakernel-vs-cuda-graphs/)), while prefill uses `BreakableCudaGraph` to capture dense layers and break eagerly only for attention and recurrent cores.
- **Ahead-of-time kernel packages with per-GPU defaults.** Core operators (`sgl-kernel`, FlashMLA, SGLang C++/CUDA) ship precompiled per SM target (`sm90`, `sm103`, `sm120`) and are SHA-256 verified against `manifest.json` at startup. A built-in catalog loads measured memory fractions, CUDA graph buckets, and speculative settings automatically so operators can start without tuning flags.
- **Out-of-process Python compile sidecar.** The "no Python" claim applies strictly to the serving processes (verified by `tools/deepseek_parity/deepseek_runtime_purity.py`). Kernels that still require JIT specialization—Triton, FlashInfer, DeepGEMM, Humming, CuTe DSL, TileLang, and `torch.compile` Inductor launches—are built on cache misses by `tools/aot/triton_compile_sidecar.py` into `~/.cache/qvac-grid/triton-compile` via atomic rename. Consequently, the host still needs the build's Python environment, `nvcc`, `sgl-deep-gemm`, and a patched SGLang source tree, and cold startup can exceed **15 minutes** before the persistent cache warms. An optional prebuilt cache bundle avoids runtime compiles for most kernel families, though CuTe DSL still routes to the local sidecar.

## QVAC Grid supported models and GPUs: H100, B300, RTX 5090 and DGX Spark {#qvac-grid-supported-models-gpus}

At launch, QVAC Grid supports **five model families** across **four NVIDIA GPU architectures** on x86_64 Linux with CUDA 13.0—a much narrower compatibility matrix than vLLM or SGLang. Within the broader Tether QVAC ecosystem, **Tether QVAC Fabric** handles local inference on phones, laptops, and desktops, while QVAC Grid targets dedicated single-node GPU servers from one to eight GPUs.

| Model | Modalities | Supported GPUs | GPUs per server | Default context & notes |
|---|---|---|---|---|
| [DeepSeek V4.1 Flash](/topics/deepseek/) | Text, images | H100 (80GB), B300 | 8 (H100); 4 or 8 (B300) | 1,048,576 ctx on 8× H100 (MXFP4: 90 reqs; NVFP4: 80 reqs); 524,288 ctx on B300 |
| GLM-5.3-Flash | Text, images | H100, B300 | 4 or 8 | Uses DFlash2 drafter (7 draft tokens) |
| [GLM-5.3](/tutorials/glm-5-3-nvfp4/) | Text only | B300 | 8 | NEXTN draft layer; no H100 profile listed |
| Qwen3.8-Flash-Next | Text, images | H100 | 2 | NVFP4 experts run W4A16 on H100; MTP spec decode |
| [Qwen3.8-27B](/tutorials/qwen-3-8-27b/) | Text, images | H100, RTX 5090, DGX Spark (GB10) | 1 (H100/GB10); 1 or 2 (RTX 5090) | 1× RTX 5090: 180,224 ctx, 1 concurrent req; 2× 5090 or 1× GB10/H100: 262,144 ctx, 4 reqs |

*Source: `tetherto/qvac-grid` README.md and docs/RUNNING.md (December 18, 2026 release).*

Two boundaries stand out for hardware planners. First, consumer and workstation cards (RTX 5090 and DGX Spark GB10) only support **Qwen3.8-27B** (Qwen3.5 architecture) at launch, and a single RTX 5090 caps out at one concurrent 180K-context request with prefill CUDA graphs disabled. Second, older datacenter GPUs such as A100 and L40S—still common in rented fleets covered in our [late-2026 cloud GPU pricing tracker](/tutorials/cloud-gpu-prices/)—have no built-in kernel packages or autotune tables; other SM90 variants fail startup unless you supply their own autotune tables.

## How to deploy QVAC Grid and connect OpenAI or Codex clients {#how-to-deploy-qvac-grid}

Deploying QVAC Grid takes three steps inside the repository's pinned Docker build image (which bundles CUDA 13.0, LibTorch, NCCL, and the compile sidecar's Python dependencies): build the SM-specific target, launch `qvac_grid_server` with a persistent cache volume, and point any OpenAI Chat Completions or Responses API client at port `30000`.

```bash
git clone https://github.com/tetherto/qvac-grid.git
cd qvac-grid
docker build -f docker/build.Dockerfile -t qvac-grid-build .

docker run --rm -it --gpus all --ipc=host -p 127.0.0.1:30000:30000 \
  -v "$PWD:/src" \
  -v "/absolute/path/to/DeepSeek-V4.1-Flash-1214:/model:ro" \
  -v qvac-grid-cache:/root/.cache \
  -w /src qvac-grid-build bash
```

Inside the container, compile the SM90 target (`release-sm103` for B300, `release-sm120` for RTX 5090) and start the server without manual parallelism flags:

```bash
cmake --preset release-sm90
cmake --build --preset release-sm90 --target qvac_grid_server
CUDA_DISABLE_PTX_JIT=1 ./build-release-sm90/qvac_grid_server \
  --model /model \
  --artifacts ./build-release-sm90/artifacts \
  --host 0.0.0.0 --port 30000
```

Mount `qvac-grid-cache:/root/.cache` on persistent storage—without it, every container restart pays the 15-minute DeepGEMM and Triton sidecar warmup penalty again. Wait for `QVAC Grid server listening` (or poll `/ready` for HTTP 200) before sending traffic.

Beyond `/v1/chat/completions`, QVAC Grid exposes SGLang-compatible endpoints (`/generate`, `/server_info`, `/flush_cache`, `/metrics` with `sglang:*` Prometheus series) and a stateless OpenAI `/v1/responses` endpoint that works directly with OpenAI Codex (`~/.codex/config.toml`):

```toml
model = "deepseek-v4.1-flash"
model_provider = "grid"

[model_providers.grid]
name = "qvac-grid"
base_url = "http://127.0.0.1:30000/v1"
wire_api = "responses"
```

Because `/v1/responses` holds no server-side state, it maps `custom` tools like `apply_patch` to single-string function tools and round-trips `reasoning.encrypted_content` for `store=false` clients, while rejecting `previous_response_id`, `background`, `GET/cancel` on response IDs, and built-in `shell` tools (`web_search` is ignored).

## QVAC Grid production limits and when to keep vLLM or SGLang {#qvac-grid-production-limits}

Teams should keep vLLM or SGLang if they serve models outside QVAC Grid's five-family whitelist, rely on A100 or L40S GPUs, require built-in TLS or confidential computing today, or operate multi-node disaggregated pools. Five documented constraints define the first release:

- **No TLS termination.** QVAC Grid links no OpenSSL, libcurl, or TLS library by design (`ARCHITECTURE.md`, `RUNNING.md`). Exposing it outside localhost requires a TLS reverse proxy (Nginx, Envoy, or Caddy) alongside `--api-key` and `--admin-api-key`.
- **Confidential computing is not production-ready yet.** Tether has tested QVAC Grid on B300 GPUs with NVIDIA Confidential Computing enabled (`src/utils/confidential_compute.cpp`), using pageable staging and `AsyncD2HCopyWorker` for readback, but full support is still under development and transport encryption remains an external layer.

<img src="/images/qvac-grid-benchmarks/confidential-computing.webp" alt="Official Tether QVAC diagram of Confidential Computing marked Coming soon: shows a prompt entering a locked 8-GPU server run by an external operator while the operator sees only encrypted ciphertext, with footnote stating it requires hardware such as NVIDIA B300 plus a separate software layer and is not part of the first release of QVAC Grid" width="1200" height="675" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Tether QVAC's roadmap illustration for Confidential Computing on rented GPU servers—explicitly marked "Coming soon" and excluded from the first QVAC Grid release. Source: [Tether QVAC](https://qvac.tether.io/blog/introducing-qvac-grid).*

- **Speculative decoding API constraints.** Under speculative decoding, any request sending `min_p > 0` is rejected with HTTP 400. On `/v1/completions`, `echo` and prompt logprobs are not supported.
- **Single-node ceiling (1 to 8 GPUs).** Current documentation covers tensor, expert, and attention data parallelism up to one 8-GPU node; multi-node disaggregated prefill/decode pools (such as those built around vLLM + Dynamo + Mooncake) are outside the launch scope.
- **Narrow model coverage.** If your serving fleet runs Llama, Mistral, Gemma, custom fine-tunes, LoRA adapters, or older A100/L40S hardware, vLLM and SGLang remain the practical defaults.

For teams running dedicated 8× H100 or 4×/8× B300 nodes on DeepSeek V4.1 Flash, GLM-5.3, or GLM-5.3-Flash, the practical next step is to replay a real prefix-cached traffic slice against vLLM 0.35.0 on your own node with a persistent sidecar cache volume mounted. Teams serving Qwen3.8-Flash-Next, a rotating set of Hugging Face checkpoints, or non-H100/B300 GPUs get little return from switching today.

## References {#references}

1. Thomas Blanc, Tether QVAC — [QVAC Grid Under The Hood: A C++ Engine With No Python In The Serving Process](https://qvac.tether.io/blog/qvac-grid-under-the-hood) (December 18, 2026; primary source for December 2026 benchmark dataset, GPU memory figures, and engine launch flags).
2. Thomas Blanc, Tether QVAC — [Introducing QVAC Grid: The Fastest Inference Engine For NVIDIA GPUs](https://qvac.tether.io/blog/introducing-qvac-grid) (December 18, 2026).
3. Tether QVAC — [tetherto/qvac-grid GitHub Repository (README.md, Apache 2.0)](https://github.com/tetherto/qvac-grid) (accessed December 19, 2026).
4. Tether QVAC — [QVAC Grid Architecture Documentation (`docs/ARCHITECTURE.md`)](https://github.com/tetherto/qvac-grid/blob/main/docs/ARCHITECTURE.md) (accessed December 19, 2026; runtime purity boundary, compile sidecar, process model, CUDA graphs).
5. Tether QVAC — [QVAC Grid Running Guide (`docs/RUNNING.md`)](https://github.com/tetherto/qvac-grid/blob/main/docs/RUNNING.md) (accessed December 19, 2026; per-model defaults, RTX 5090/DGX Spark limits, `/v1/responses` API and Codex config).

