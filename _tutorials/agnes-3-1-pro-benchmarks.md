---
layout: article-sky
article_variant: research-review
lang: en
title: "Agnes 3.1 Pro Benchmarks, 198B Architecture, vLLM Setup & Qwen License"
seo_title: "Agnes 3.1 Pro Benchmarks: 198B MoE, vLLM & Qwen License"
description: "Agnes 3.1 Pro benchmarks vs Kimi K3.1 Pro, Opus 5.5 and GPT-6.3 Astra: 79.6% DeepSWE, 50.8% Terminal-Bench, 345 GB VRAM vLLM setup, and Qwen License."
keywords: "agnes 3.1 pro benchmarks, agnes 3.1 pro, agnes 3.1 flash, agnes 3.1"
tags: [agnes-ai, open-weights, benchmarks, vllm, mixture-of-experts, licensing]
categories: [frontier-research]
permalink: /tutorials/agnes-3-1-pro-benchmarks/
thumbnail: "/images/agnes-3-1-pro-benchmarks/cover.jpg"
og_image: "/images/agnes-3-1-pro-benchmarks/cover.jpg"
date: 2027-01-02
last_modified_at: 2027-01-02
author_name: "AgentsPulse Editorial Team"
cover_alt: "Architecture diagram of Agnes 3.1 Pro showing its 396.3 GB BF16 weights split between ~345 GB GPU VRAM for the 147B 56-layer hybrid looped-depth MoE decoder and 0.45B vision encoder, and ~100 GB host CPU RAM for the 51B n-gram embedding table offloaded via vLLM engram-config, plus Qwen Community License 1.0 boundary"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Open-weight model analysis"
research_scope: "Agnes-AI/Agnes-3.1-Pro and Agnes-AI/Agnes-3.1-Flash Hugging Face repositories (README.md, config.json, LICENSE, model.safetensors.index.json, vllm_plugin/__init__.py, assets/benchmarks.json, released Dec 31, 2026) · Agnes AI international API documentation and pricing (wiki.agnes-ai.com) · Independent weight and license analyses by OpenLux and HOL Blog, all verified Jan 2, 2027"
scope_note: "Architecture hyperparameters, weight shard sizes, zero-MTP tensor count, vLLM qwen4_exp mapping and license clauses are verified directly from the published Hugging Face repositories. All Agnes 3.1 Pro and Agnes 3.1 Flash benchmark scores are internal evaluations reported by Agnes AI alongside published comparator figures from other vendors and leaderboards; no independent third-party benchmark run (such as Artificial Analysis) has been published as of Jan 2, 2027. We did not run GPU inference or paid API benchmarks ourselves."
dek: "Agnes 3.1 Pro claims top marks on DeepSWE 1.1 (79.6%) and OfficeQA Pro v2 (64.44%) while landing dead last among six compared models on Terminal-Bench 4.1 (50.8%). Underneath its 396.3 GB BF16 checkpoint sit three practical engineering details: a 51B n-gram table offloaded to 100 GB of host RAM, a vLLM plugin that remaps directly onto qwen4_exp with zero shipped MTP weights, and Qwen Community License 1.0 restrictions that do not apply to Apache-2.0 Agnes 3.1 Flash."
key_takeaways:
  - "On Agnes AI's internal evaluation table, Agnes 3.1 Pro leads DeepSWE 1.1 (79.6%) and OfficeQA Pro v2 (64.44%) and places second on GPQA-Diamond (94.42%), but finishes last of six models on Terminal-Bench 4.1 (50.8% vs 68.2% for Kimi K3.1 Pro) and fourth on HLE-Diamond (40.7% vs 73.9% for GPT-6.3 Astra)."
  - "Total parameter count reaches ~198B (~147B language MoE with ~8.3B active per token, 51B host-RAM n-gram table, 0.45B vision encoder), requiring ~345 GB GPU VRAM before KV cache (8×80 GB TP8 or 4×180 GB TP4) plus ~100 GB host RAM."
  - "The bundled vLLM plugin maps agnes_pro directly onto vLLM's built-in qwen4_exp architecture and shims Qwen3VLVideoProcessor; although config.json declares one MTP layer, model.safetensors.index.json contains zero MTP tensors, so speculative decoding is disabled."
  - "Agnes AI's international API bills agnes-3.1-pro at $0.15 input, $0.003 cached input (2% rate), and $0.60 output per million tokens—making dedicated 8-GPU self-hosting hard to justify on token spend alone without strict data residency or fine-tuning needs."
  - "Agnes 3.1 Pro ships under Qwen Community License 1.0 (requiring a separate Qwen license for commercial Model-as-a-Service or standalone AI Work Assistant products), whereas same-day sibling Agnes 3.1 Flash ships under Apache 2.0 and runs on two 80 GB GPUs with shipped 0.9B MTP weights."
article_toc:
  - id: "benchmarks"
    label: "Benchmarks vs Frontier Models"
  - id: "architecture"
    label: "198B Architecture & Memory Split"
  - id: "vllm-pricing"
    label: "vLLM Setup, Hardware & Pricing"
  - id: "pro-vs-flash"
    label: "Agnes 3.1 Pro vs Agnes 3.1 Flash"
  - id: "license"
    label: "Qwen Community License 1.0"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/kimi-k3-1-pro/"
    title: "Kimi K3.1 Pro: Pricing, Benchmarks & License"
    description: "Direct open-weight rival leading Agnes 3.1 Pro on Terminal-Bench 4.1 and τ³-Banking."
  - url: "/tutorials/glm-5-4-loop-transformer/"
    title: "GLM-5.4 Loop Transformer Architecture"
    description: "How checkpoint-folded looped depth compares across recent sparse MoE models."
  - url: "/tutorials/local-ai-intelligence-index/"
    title: "Local AI Intelligence Index: VRAM & Cost"
    description: "Where self-hosted open-weight nodes pay back versus hosted API pricing."
---

**Agnes 3.1 Pro benchmarks** show a sharply split capability profile across eight published evaluations: Sapiens AI's open-weight multimodal model reports **79.6%** on DeepSWE 1.1 (#1 of 3) and **64.44%** on OfficeQA Pro v2 (#1 of 5), yet finishes dead last of six compared models on Terminal-Bench 4.1 at **50.8%**—17.4 points behind Kimi K3.1 Pro and 15.6 points behind Claude Opus 5.5. Agnes AI released the 396.3 GB BF16 checkpoint (`Agnes-AI/Agnes-3.1-Pro`) alongside the smaller Apache-2.0 sibling `Agnes-AI/Agnes-3.1-Flash` on December 31, 2026, and inspecting the repository's `config.json`, `model.safetensors.index.json`, `vllm_plugin`, and `LICENSE` clarifies far more about deployment viability than the headline leaderboard chart alone.

Three technical constraints govern whether a team should self-host Agnes 3.1 Pro, call its **$0.15/$0.60 per million token** API, or step down to Agnes 3.1 Flash. First, the ~198B parameter package splits across **~345 GB of GPU VRAM** (before KV cache) and **~100 GB of host CPU RAM** for a 51B n-gram table, and ships **zero multi-token-prediction (MTP) weights** even though `config.json` declares an MTP layer. Second, the bundled vLLM plugin remaps `agnes_pro` onto vLLM's built-in `qwen4_exp` implementation. Third, unlike Flash's Apache 2.0 terms, Pro inherits **Qwen Community License 1.0**, which requires a separate commercial license from Qwen if your company or affiliate operates a Model-as-a-Service API or a standalone coding or office AI Work Assistant. Across our [AgentsPulse model benchmarks](/), few same-day sibling releases diverge this cleanly on infrastructure and licensing.

## Agnes 3.1 Pro benchmarks vs Kimi K3.1 Pro, Claude Opus 5.5 and GPT-6.3 Astra {#benchmarks}

On Agnes AI's internal evaluation snapshot against five frontier comparators, **Agnes 3.1 Pro benchmarks** rank first on DeepSWE 1.1 (79.6%) and OfficeQA Pro v2 (64.44%), second on GPQA-Diamond (94.42%), third on τ³-Banking (54.2%) and AA-Omniscience v1.1 (52.3% accuracy, 50.4% non-hallucination), fourth on HLE-Diamond (40.7%), and sixth of six on Terminal-Bench 4.1 (50.8%). All Agnes scores are self-reported with no independent third-party verification yet.

| Benchmark | Agnes 3.1 Pro (self-eval) | Kimi K3.1 Pro | MiniMax M4 | DeepSeek V4.1 Flash | GPT-6.3 Astra | Claude Opus 5.5 | Rank |
|---|---:|---:|---:|---:|---:|---:|---:|
| DeepSWE 1.1 (software engineering) | **79.6** | 75.5 | — | — | — | 74.2 | 1 / 3 |
| OfficeQA Pro v2 (office documents) | **64.44** | 64.4 | 50.0 | 48.0 | — | 62.2 | 1 / 5 |
| GPQA-Diamond (scientific reasoning) | 94.42 | 94.2 | 91.0 | 92.2 | **96.6** | 94.1 | 2 / 6 |
| τ³-Banking (office agent, Pass@1) | 54.2 | **59.8** | — | 47.1 | 52.6 | 55.0 | 3 / 5 |
| AA-Omniscience v1.1 · Non-hallucination | 50.4 | **58.2** | 57.4 | 37.7 | 33.3 | 48.5 | 3 / 6 |
| AA-Omniscience v1.1 · Accuracy | 52.3 | 47.3 | 41.3 | 41.7 | 66.0 | **66.3** | 3 / 6 |
| HLE-Diamond (frontier reasoning) | 40.7 | 39.4 | 43.7 | 33.1 | **73.9** | 67.9 | 4 / 6 |
| Terminal-Bench 4.1 (terminal agent) | 50.8 | **68.2** | 56.6 | 61.1 | 66.2 | 66.4 | 6 / 6 |

*Source: `Agnes-AI/Agnes-3.1-Pro` `assets/benchmarks.json` and `README.md` (Dec 2026 snapshot). Comparator figures are taken by Agnes AI from vendor releases and public leaderboards; `—` denotes no published score. AA-Omniscience v1.1 uses the Public 300 split (`non-hallucination = 100% − hallucination`). τ³-Banking uses Mercor's official Pass@1 (Agnes AI excludes MiniMax M4's unverified 53.8% entry).*

<img src="/images/agnes-3-1-pro-benchmarks/pro-benchmarks.webp" alt="Official Agnes 3.1 Pro benchmark comparison bar chart across eight evaluations comparing Agnes 3.1 Pro, Kimi K3.1 Pro, MiniMax M4, DeepSeek V4.1 Flash, GPT-6.3 Astra, and Claude Opus 5.5" width="1600" height="933" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Official eight-benchmark comparison from `Agnes-AI/Agnes-3.1-Pro` (`assets/agnes-3.1-pro_benchmarks.png`; Chinese sublabels in the original). Every vertical axis starts at 0%; Agnes 3.1 Pro scores come from Agnes AI's internal evaluation, while comparator bars pull from vendor releases and public leaderboards.*

Reading the table by workload separates where the checkpoint looks competitive from where it trails peers we have tracked separately—including [Kimi K3.1 Pro](/tutorials/kimi-k3-1-pro/), [MiniMax M4](/tutorials/minimax-m4-benchmark/), [DeepSeek V4.1 Flash](/tutorials/deepseek-v4-1-flash-1214-benchmarks/), and [GPT-6.3 Astra](/tutorials/grok-5-vs-astra-6-3/):

- **Repository coding and office document workflows are its claimed strengths.** DeepSWE 1.1 reaches **79.6%**, 4.1 points above Kimi K3.1 Pro (75.5%) and 5.4 points above Claude Opus 5.5 (74.2%), while OfficeQA Pro v2 edges Kimi K3.1 Pro by 0.04 points (64.44% vs 64.4%) and beats MiniMax M4 (50%) and DeepSeek V4.1 Flash (48%) cleanly. On GPQA-Diamond, 94.42% sits 2.18 points behind GPT-6.3 Astra (96.6%) and marginally ahead of Kimi K3.1 Pro (94.2%) and Opus 5.5 (94.1%).
- **Autonomous terminal execution and hardest reasoning lag markedly.** On Terminal-Bench 4.1, Agnes 3.1 Pro scores **50.8%**—last among all six models, trailing even smaller or cheaper alternatives such as DeepSeek V4.1 Flash (61.1%) and MiniMax M4 (56.6%), and sitting 17.4 points behind Kimi K3.1 Pro (68.2%). On HLE-Diamond, 40.7% stays close to Kimi K3.1 Pro (39.4%) and MiniMax M4 (43.7%) but trails closed frontier leaders GPT-6.3 Astra (73.9%) and Claude Opus 5.5 (67.9%) by 27 to 33 points.
- **Knowledge reliability lands in the middle.** On AA-Omniscience v1.1 (Public 300), Agnes 3.1 Pro posts 52.3% factual accuracy and 50.4% non-hallucination—ahead of Kimi K3.1 Pro and MiniMax M4 on accuracy, behind both on abstention/non-hallucination, and roughly 14 points behind GPT-6.3 Astra (66.0%) and Opus 5.5 (66.3%) on raw factual recall.
- **Evaluation conditions limit direct ranking.** The model card explicitly notes that Agnes 3.1 Pro numbers are internal runs while comparators used their own agent scaffolds (Kimi Code CLI, DSH, Codex, Claude Code), prompts, and token budgets. As of January 2, 2027, neither Artificial Analysis nor another independent leaderboard has published standardized runs for Agnes 3.1 Pro, and the model card's own Limitations section states that these scores do **not** validate image, video, or 1M-context performance.

<p><strong>Running head-to-head evals across providers.</strong> Because Agnes 3.1 Pro's published scores are self-reported and lack independent Artificial Analysis runs, teams validating the model against hosted baselines often send identical prompts to several frontier APIs at once; a shared gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=agnes-3-1-pro-benchmarks" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> is one option for keeping API keys and billing under a single account.</p>

## Agnes 3.1 Pro architecture: 147B MoE, 51B CPU n-gram table and looped depth {#architecture}

Agnes 3.1 Pro packs **~198B total parameters** into 396.26 GB of BF16 weights by combining a **~147B sparse MoE decoder (~8.3B active per token)**, a **51B n-gram embedding table** offloaded to host CPU RAM, and a **0.45B 27-layer vision encoder**. Its 56 decoder layers repeat 14 four-layer hybrid groups (`3 × Gated DeltaNet` linear attention plus `1 × sparse global attention` with a 2,048-token indexer budget) with checkpoint-folded looped depth and 4-stream hyper-connections.

<img src="/images/agnes-3-1-pro-benchmarks/cover.jpg" alt="Architecture diagram of Agnes 3.1 Pro showing its 396.3 GB BF16 weights split between ~345 GB GPU VRAM for the 147B 56-layer hybrid looped-depth MoE decoder and 0.45B vision encoder, and ~100 GB host CPU RAM for the 51B n-gram embedding table offloaded via vLLM engram-config, plus Qwen Community License 1.0 boundary" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Memory split and layer layout of Agnes 3.1 Pro. Based on `Agnes-AI/Agnes-3.1-Pro` `README.md`, `config.json`, `model.safetensors.index.json`, and `vllm_plugin/__init__.py` (verified Jan 2, 2027).*

Inspecting `config.json`, `model.safetensors.index.json` (1,819 tensors, `396,263,278,712` bytes), and `vllm_plugin/agnes_pro_vllm_plugin/__init__.py` reveals five architectural decisions that directly affect inference speed and memory planning:

| Component | Verified hyperparameter (`config.json` & repo) | Operational effect |
|---|---|---|
| Text decoder | 56 layers, `hidden_size: 2560`, 4-stream hyper-connections (`hc_count: 4`, `hc_lowrank: 320`) | Looped middle layers are pre-expanded in the checkpoint so runtimes execute 56 layers with separate KV/recurrent caches per pass |
| Hybrid attention (3:1) | 42 `agnes_delta_attention` layers (16K / 48V heads, dim 128, conv 4) + 14 `agnes_global_attention` layers (24Q / 2KV heads, dim 256) | Linear layers hold constant-size recurrent state; sparse global layers use a 4-head indexer selecting a 2,048-token budget per query |
| Sparse MoE FFN | 512 routed experts (`num_experts_per_tok: 10`) + 1 shared expert, `moe_intermediate_size: 640` | Only ~8.3B parameters activate per generated token despite the ~147B language-model footprint |
| Host-RAM n-gram table | `ngram_vocab_size_base: 20,000,000`, `ngram_size: 3`, 128 shards, injected at layer 2 (`ple_layer_ids: [2]`) | Holds 51B parameters (~100 GB in BF16) in host RAM via `--engram-config '{"cpu_offload":true}'`, saving ~100 GB of GPU VRAM |
| Vision & context | 27-layer ViT (`hidden_size: 1152`, patch 16, merge 2, 0.45B); YaRN 4× over 262,144 base (`max_position_embeddings: 1,000,000`) | Handles text, images, and video frames; 1M context is a config ceiling, not benchmarked end-to-end |
| Multi-token prediction | `mtp_num_hidden_layers: 1` declared in `config.json`, **0 MTP tensors** in `model.safetensors.index.json` | No speculative decoding drafter ships with the checkpoint (confirmed in README and Hugging Face discussion #3) |

Two implementation findings stand out inside the repository code itself:

- **The vLLM plugin maps directly to `qwen4_exp`.** Inside `vllm_plugin/agnes_pro_vllm_plugin/__init__.py`, the comment states plainly that vLLM runs `AgnesProForConditionalGeneration` on its built-in `Qwen4ExpForConditionalGeneration` (`qwen4_exp`) engine by translating `agnes_delta_attention` to `linear_attention` and `agnes_global_attention` to `full_attention`, while adding an `isinstance` shim so vLLM's `Qwen3VLVideoProcessor` accepts `AgnesProVideoProcessor`. That plugin pattern mirrors how other custom-named checkpoints hook into existing vLLM kernels, as we documented in [Molmo 3 architecture and vLLM plugin](/tutorials/molmo-3-vllm-architecture/).
- **Weight lineage and looped depth.** Independent file inspection by OpenLux (January 1, 2027) compared sampled slices of `Agnes-3.1-Pro` against Alibaba's August 2026 `Qwen3.8-Flash-Next` release and reported byte-identical matches on one set of normalization weights across all 42 linear-attention layers, all 9 sampled n-gram table slices, and all 13 sampled vision-encoder slices, while expert layers, word embeddings, and the output head differed. OpenLux also reported that compared with Qwen's 48-layer base, layers 20–23 appear three times in sequence—matching Agnes AI's description of checkpoint-folded looped depth (a design trend we previously examined in [GLM-5.4 Loop Transformer](/tutorials/glm-5-4-loop-transformer/)). Agnes AI also highlights dedicated 3D modeling trajectories covering visual understanding, code generation, render verification, and iterative self-correction for browser-rendered 3D scenes and external modeling harnesses, though no standardized 3D benchmark appears in `assets/benchmarks.json`.

## Agnes 3.1 Pro vLLM setup, hardware requirements and API pricing {#vllm-pricing}

Self-hosting **Agnes 3.1 Pro** in BF16 requires **~345 GB of GPU VRAM** before KV cache (**8×80 GB GPUs at TP8** or **4×180 GB GPUs at TP4**), **~100 GB of host CPU RAM** for the offloaded n-gram table, **≥400 GB of disk space**, and **vLLM ≥ 0.32** with the bundled `vllm_plugin/` directory on `PYTHONPATH`. By contrast, Agnes AI's international API (`apihub.agnes-ai.com`) bills `agnes-3.1-pro` at **$0.15 input, $0.003 cached input (2% rate), and $0.60 output per million tokens**.

### Serving Agnes 3.1 Pro locally with vLLM

Download the full repository (`139` safetensors shards, 396.26 GB), review the custom Python files before passing `--trust-remote-code`, and launch from the directory containing `config.json` and `vllm_plugin/`:

```shell
PYTHONPATH="$PWD/vllm_plugin${PYTHONPATH:+:$PYTHONPATH}" CUDA_VISIBLE_DEVICES=0,1,2,3,4,5,6,7 \
  vllm serve "$PWD" \
  --served-model-name agnes-3.1-pro \
  --tensor-parallel-size 8 \
  --engram-config '{"cpu_offload":true}' \
  --max-model-len 8192 \
  --trust-remote-code \
  --host 127.0.0.1 --port 8000
```

For four 180 GB GPUs, switch to `CUDA_VISIBLE_DEVICES=0,1,2,3` and `--tensor-parallel-size 4`. Agnes AI notes that model loading takes **10 to 15 minutes on eight GPUs**; verify readiness with `curl http://localhost:8000/v1/models`, then send OpenAI-compatible requests with `enable_thinking` (on by default) and `reasoning_effort` (`xhigh` default, `medium`, or `low`):

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v1", api_key="EMPTY")
resp = client.chat.completions.create(
    model="agnes-3.1-pro",
    messages=[{"role": "user", "content": "Audit this SQL migration for locking risks."}],
    max_tokens=1024,
    extra_body={
        "chat_template_kwargs": {
            "enable_thinking": True,
            "reasoning_effort": "medium",
        }
    },
)
print(resp.choices[0].message.reasoning_content)
print(resp.choices[0].message.content)
```

Five operational details matter before deploying this stack into production:

- **VRAM headroom scales with context and media.** The 345 GB figure covers model weights only; raising `--max-model-len` toward the 1M YaRN ceiling or serving image/video batches requires substantial extra KV-cache and activation memory beyond the baseline.
- **No official GGUF or speculative drafter yet.** Hugging Face community threads (#1, #3, #5) flag three current gaps: no official GGUF quantizations for `llama.cpp`/Ollama/LM Studio, zero shipped MTP/drafter tensors in the checkpoint, and no documented `--reasoning-parser` or `--tool-call-parser` CLI flags in the README.
- **Forced identity system turn.** `chat_template.jinja` automatically prepends a fixed `forced_system` identity turn (`You are Agnes 3.1 Pro, a language model developed by Sapiens AI...`) plus the reasoning-effort instruction before any caller-supplied system prompt (and after tool definitions when tools are passed).
- **Transformers loading is for research, not serving.** `AutoModelForCausalLM` works with Transformers ≥ 5.19 and `trust_remote_code=True`, using `generation_config.json` defaults (`do_sample: true`, `temperature: 1.0`, `top_p: 0.95`, `top_k: 20`), but Agnes AI designates it for inspection and fine-tuning rather than high-throughput inference.
- **Hosted API vs. 8-GPU economics.** Official international API pricing (`wiki.agnes-ai.com`) sets `agnes-3.1-pro` at **$0.15/M input**, **$0.003/M confirmed cache hit** (2% of uncached input), and **$0.60/M output**, billed at list price with no free Angel User Trial and no Token Plan eligibility (Token Plan covers Flash models only). As we found in our [Local AI Intelligence Index VRAM and self-hosting cost analysis](/tutorials/local-ai-intelligence-index/), renting an 8×80 GB GPU node only beats $0.15/$0.60 hosted tokens when sustained traffic saturates the node or when strict data residency, custom fine-tuning, or private weight control is mandatory.

## Agnes 3.1 Pro vs Agnes 3.1 Flash: hardware, benchmarks and license {#pro-vs-flash}

Comparing **Agnes 3.1 Pro vs Agnes 3.1 Flash** comes down to a four-way trade-off across GPU count, speculative decoding, benchmark ceiling, and commercial license. Agnes 3.1 Flash cuts GPU weight memory by 76% (~84 GB VRAM on two 80 GB GPUs vs ~345 GB on eight), ships its 0.9B MTP module, lowers API output cost by 3× ($0.20/M list, currently $0 under Angel User Trial), and uses **Apache 2.0**, while trailing Pro by 6.15 to 30.04 points on self-reported benchmarks.

| Dimension | Agnes 3.1 Pro | Agnes 3.1 Flash |
|---|---|---|
| License | **Qwen Community License 1.0** (MaaS & AI Work Assistant restricted) | **Apache License 2.0** (permissive commercial use) |
| Language MoE params | ~147B total (~8.3B active / token), 512 experts (top-10 + 1 shared) | ~42B total (~4.4B active / token), 256 experts (top-8 + 1 shared) |
| Decoder layers & hidden size | 56 layers, `hidden_size: 2560` | 48 layers (layers 16–27 share 4-layer block 3×), `hidden_size: 2048` |
| Host-RAM n-gram table | 51B params (20M entries, ~100 GB RAM) | 20B params (10M entries, ~41 GB RAM) |
| Shipped MTP drafter | **None (0 tensors shipped)** | **0.9B MTP module shipped** |
| Weight payload & storage | 396.26 GB (139 shards), ≥400 GB disk | 127.2 GB (37 shards), ≥130 GB disk |
| Minimum GPU layout (BF16) | ~345 GB VRAM pre-KV (8×80 GB TP8 or 4×180 GB TP4) | ~84 GB VRAM pre-KV (2×80 GB TP2 or 1×180 GB) |
| vLLM / Transformers versions | vLLM ≥ 0.32 (`agnes_pro` → `qwen4_exp`), Transformers ≥ 5.19 | vLLM ≥ 0.36 nightly (`agnes_moe`), Transformers ≥ 5.27 |
| Official API pricing (per 1M) | $0.15 in / $0.003 cached / $0.60 out (no free trial) | $0.05 in / $0.0025 cached / $0.20 out ($0 Angel Trial for eligible default users) |
| Self-eval DeepSWE 1.1 / OfficeQA Pro v2 | **79.6%** / **64.44%** | 73.45% / 34.40% |
| Self-eval GPQA-Diamond / HLE-Diamond | **94.42%** / **40.7%** | 85.86% / 23.80% |
| Self-eval Terminal-Bench 4.1 / τ³-Banking | **50.8%** / **54.2%** | 27.87% / 28.90% |

*Sources: `Agnes-AI/Agnes-3.1-Pro` and `Agnes-AI/Agnes-3.1-Flash` Hugging Face model cards, `config.json`, `LICENSE`, and `wiki.agnes-ai.com` pricing table, verified Jan 2, 2027.*

<img src="/images/agnes-3-1-pro-benchmarks/flash-benchmarks.webp" alt="Official Agnes 3.1 Flash 11-benchmark comparison bar chart comparing Agnes 3.1 Flash against GPT-6 Luna, Claude Opus 4.8, Qwen4-35B-A3B, and GLM-5.3 Flash" width="1600" height="1227" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Official eleven-benchmark comparison for sibling release `Agnes-AI/Agnes-3.1-Flash` (`assets/agnes-3.1-flash_benchmarks.png`), shown alongside smaller or older comparators (GPT-6 Luna, Claude Opus 4.8, Qwen4-35B-A3B, GLM-5.3 Flash). Like Pro, Agnes 3.1 Flash scores are internal evaluations by Agnes AI.*

The gap between the two models is uneven across tasks. On DeepSWE 1.1, Flash keeps **92% of Pro's score** (73.45% vs 79.6%) on one-quarter of the GPUs while adding a working MTP layer, a Python chat encoder designed to block special-token injection, and an SGLang tool parser (`agnes_moe_detector.py`). On OfficeQA Pro v2 (34.40% vs 64.44%), Terminal-Bench 4.1 (27.87% vs 50.8%), and τ³-Banking (28.90% vs 54.2%), however, Pro leads by 23 to 30 percentage points—meaning Pro is where Agnes AI's heavy office-document and multi-step agent capability sits, provided your legal and hardware budgets allow it.

## Agnes 3.1 Pro license: Qwen Community License 1.0 commercial restrictions {#license}

**Agnes 3.1 Pro** is released under **Qwen Community License 1.0** (`Copyright (c) 2026 Qwen`), which permits free internal use and most commercial deployments but imposes two hard commercial gates: prominent UI model attribution above **100 million MAU** or **$20 million monthly revenue**, and a **mandatory separate commercial license from Qwen** for any company or affiliate operating a **Model as a Service (MaaS)** or standalone **AI Work Assistant** business.

Reading the `LICENSE` file in `Agnes-AI/Agnes-3.1-Pro` line by line clarifies which deployments clear automatically and which require contacting `model-business@notice.qwencloud.com` before commercial launch (this summary tracks the exact license text and is not legal advice):

- **Allowed without a separate Qwen deal:**
  - **Internal enterprise deployment:** Self-hosting Agnes 3.1 Pro inside your organization, including internal coding assistants, document workflows, or research, as long as third parties cannot access the model, its outputs, or its underlying capabilities.
  - **Embedded AI features in vertical products:** Products whose primary purpose is neither AI-assisted coding nor office productivity (Clause 2 explicitly exempts single-purpose tools such as translation, domain-specific shopping/map assistants, and secondary AI features inside non-coding/non-office software).
  - **Relaying third-party hosted endpoints:** Simply forwarding user requests to an externally hosted endpoint does not count as operating a Model as a Service.
- **Requires separate commercial licensing from Qwen first:**
  - **Model as a Service (MaaS):** Hosting `Agnes-3.1-Pro` inference or fine-tuning for external users (via API or hosted endpoint) where those users control inputs, parameters, or training data—a restriction that applies if the licensee *or any of its affiliates* runs a MaaS business.
  - **Standalone AI Work Assistant products:** Independent AI products primarily built for AI-assisted coding or office productivity (the license cites Qoder and QwenWork as examples).
- **Attribution threshold for large consumer or enterprise apps:** Any commercial product exceeding **100,000,000 monthly active users** or **US$20,000,000 monthly revenue** must prominently display the model name in its user interface and retain Qwen's copyright and permission notice.

For teams building a hosted inference API, an IDE/coding agent startup, or a commercial office-copilot product, **Agnes 3.1 Pro's license is a blocker without Qwen's sign-off**—whereas **Agnes 3.1 Flash** carries standard **Apache License 2.0** with none of those restrictions. Teams that need Pro-class terminal or coding performance without Qwen Community License 1.0 constraints should weigh Apache-licensed or independently verified alternatives across [Kimi K3.1 Pro](/tutorials/kimi-k3-1-pro/) and [Qwen4-Max](/tutorials/qwen4-max-benchmarks/) before committing 8-GPU infrastructure.

## References {#references}

- [Agnes AI, *Agnes-AI/Agnes-3.1-Pro* (Model Card, `config.json`, `LICENSE`, `vllm_plugin/`, `assets/benchmarks.json`, Dec 31, 2026)](https://huggingface.co/Agnes-AI/Agnes-3.1-Pro)
- [Agnes AI, *Agnes-AI/Agnes-3.1-Flash* (Model Card, `config.json`, Apache 2.0 `LICENSE`, Dec 31, 2026)](https://huggingface.co/Agnes-AI/Agnes-3.1-Flash)
- [Agnes AI Docs, *International Model Pricing* (`wiki.agnes-ai.com`, verified Jan 2, 2027)](https://wiki.agnes-ai.com/en/docs/pricing)
- [OpenLux, *Agnes 3.1 Pro: 396 GB of Weights Under a Qwen License* (Jan 1, 2027)](https://www.openlux.ai/ai-news/1244)
- [HOL Blog, *Agnes 3.1 Pro and Flash weights, hardware and licenses* (Jan 1–2, 2027)](https://hol.org/blog/agnes-3-1-pro-flash)

