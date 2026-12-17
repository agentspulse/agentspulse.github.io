---
layout: article-sky
article_variant: research-review
lang: en
title: "Molmo 3 Architecture & vLLM Plugin: Text-Free Pointing, Side Channels, and 4B vs 8B Benchmarks"
seo_title: "Molmo 3 Architecture & vLLM Plugin: Side Channels & 4B vs 8B"
description: "How Molmo 3's pointing and segmentation heads run in vLLM-Omni via six side channels, which vLLM features break, and Molmo3-4B vs 8B benchmarks."
keywords: "molmo 3, molmo3, visual grounding, visual grounding vlm, visual grounding dataset, molmo3 vllm, vllm-omni"
tags: [allenai, molmo3, vllm, visual-grounding, vision-language-models, 3d-vision]
categories: [frontier-research]
permalink: /tutorials/molmo-3-vllm-architecture/
thumbnail: "/images/molmo-3-vllm-architecture/cover.jpg"
og_image: "/images/molmo-3-vllm-architecture/cover.jpg"
date: 2026-12-17
last_modified_at: 2026-12-17
author_name: "AgentsPulse Editorial Team"
cover_alt: "Abstract Ai2 illustration of a wireframe 3D cube connected by a dotted pink trajectory passing through six angled dark teal planes toward a pink circle, symbolizing Molmo 3 grounding data flowing through the six stages of vLLM"
cover_width: 1600
cover_height: 1143
zoomable_images: true
review_eyebrow: "Architecture & serving"
research_scope: "Ai2's Molmo 3 vLLM engineering post on Hugging Face (Dec 17, 2026) · Molmo 3 release post (Dec 3, 2026) · allenai/molmo3-vllm repository README · allenai/Molmo3-8B and allenai/Molmo3-4B model cards · vllm-project/vllm#52306"
scope_note: "All benchmark scores, H100 latency measurements, and implementation details come from Ai2's published blog posts, model cards, and plugin repository as of December 17, 2026. We did not deploy molmo3-vllm on a GPU ourselves and found no independent third-party benchmark reproductions yet. Diagrams: Ai2."
dek: "Ai2's December 17 engineering post shows what happens when a vision-language model stops emitting coordinates as text: Molmo 3's three-scale pointing and native segmentation heads fit into vLLM only through vLLM-Omni and six side channels, disabling prefix caching and full CUDA graph compilation along the way."
key_takeaways:
  - "Molmo 3 replaces text coordinate generation with attention-based pointing (<|PATCH|>, <|SUBPATCH|>, <|LOCATION|>) and native segmentation (<|MASK|>) heads scored across 28x28, 14x14, and 3.5x3.5 pixel image keys."
  - "Porting Molmo 3 into vLLM without a fork requires vLLM-Omni and six side channels, including fake extended tokens (<|PATCH_591|>), wider bf16 multimodal tensors with base-256 integer encoding, and per-request CPU or KV-group grounding state."
  - "The plugin disables FULL and FULL_AND_PIECEWISE compilation, prefix caching, pipeline parallelism, speculative decoding, beam search, and logprobs, and monkey-patches vLLM 0.26.0 at runtime for upstream bugs including vllm#52306."
  - "In Ai2's own benchmark tables, the 20 GB Molmo3-4B matches or edges out the 35 GB Molmo3-8B on Depth-Eval (83.6 vs 83.0), Distance-Eval (77.3 vs 76.0), 2D MVP-Eval (84.3 vs 83.4), and RefDet3D-Eval (63.6 vs 61.7), while 8B leads on surface normals and general image QA."
  - "Weights and code carry an Apache 2.0 license, yet the model cards warn that training includes third-party datasets restricted to academic and non-commercial research use."
article_toc:
  - id: "molmo-3-architecture"
    label: "Pointing & Segmentation Architecture"
  - id: "molmo-3-vllm-data-flow"
    label: "Six Side Channels in vLLM-Omni"
  - id: "molmo-3-vllm-setup"
    label: "vLLM Setup & Grounding Modes"
  - id: "molmo-3-vllm-limitations"
    label: "Runtime Patches & Limitations"
  - id: "molmo-3-4b-vs-8b-benchmarks"
    label: "4B vs 8B & Baseline Benchmarks"
  - id: "molmo-3-license-and-scope"
    label: "Training Data, License & Scope"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/qwen-3-8-27b/"
    title: "Qwen 3.8 27B Benchmarks & Local Setup"
    description: "One of the main open-weight baselines Molmo 3 is evaluated against on depth, normals, and spatial QA."
  - url: "/tutorials/megakernel-vs-cuda-graphs/"
    title: "Megakernel vs CUDA Graphs + PDL"
    description: "Why CUDA graph capture modes shape serving throughput in modern inference engines."
  - url: "/tutorials/best-open-weight-models/"
    title: "Best Open Weight Models (Dec 2026)"
    description: "How open-weight releases compare on capability lag and self-hosting economics."
---
Ai2 ported **Molmo 3**—its 4B and 8B open-weight visual grounding models—into vLLM without forking the serving engine, and Christopher Clark's December 17 engineering post-mortem shows how much plumbing non-standard vision-language architectures force onto modern inference frameworks. Released on December 3, 2026, Molmo 3 unifies 3D geometric perception, 2D and 3D grounding, native segmentation, and spatial reasoning inside a single model built on Qwen3 backbones and a SigLIP 2 vision encoder. Its core modeling choice—replacing text-generated pixel coordinates with attention-based pointing and mask heads—produces strong spatial accuracy while clashing directly with the linear six-stage pipeline that makes vLLM fast.

Deploying Molmo 3 today means trading away standard vLLM speedups: the `allenai/molmo3-vllm` plugin must run on `vllm-omni` 0.26.0, disables prefix caching and full CUDA graph compilation, and patches seven engine internals at startup. Across Ai2's two Hugging Face model cards, release blog, and plugin README, two operational surprises stand out as well: the 20 GB Molmo3-4B matches or edges out the 35 GB Molmo3-8B on several core 3D benchmarks, and both Apache 2.0 checkpoints carry a third-party non-commercial dataset caveat that teams need to clear before commercial production.

## Molmo 3 architecture: how text-free pointing and native segmentation work {#molmo-3-architecture}

Molmo 3 replaces literal coordinate text generation (`x=64.2, y=45.2`) with four grounding tokens (`<|PATCH|>`, `<|SUBPATCH|>`, `<|LOCATION|>`, and `<|MASK|>`) that trigger dot-product attention heads over three scales of cached image keys. Both sizes share `google/siglip2-so400m-patch14-384` as the vision transformer (ViT), paired with `Qwen/Qwen3-4B-Instruct-2507` for Molmo3-4B (20 GB in fp32) and `Qwen/Qwen3-8B` for Molmo3-8B (35 GB in fp32).

The ViT encodes each image into features over 14×14 pixel patches, and a connector pools those features into 28×28 visual tokens fed alongside text embeddings into the language model. Building on MolmoPoint, Molmo 3 constructs image keys at three resolutions so a lightweight head can select exact locations without wasting autoregressive decoding steps on coordinate digits:

- **Patch keys (28×28 pixels):** built from each visual token's final LLM hidden state.
- **Subpatch keys (14×14 pixels):** built directly from pre-pooling ViT features.
- **Location keys (3.5×3.5 pixels):** 16 fine-grained regions inside each subpatch, also derived from ViT features.

<img src="/images/molmo-3-vllm-architecture/pointing-regions.webp" alt="Ai2 architecture diagram showing how Molmo 3 points to a location: ViT features branch into subpatch keys and pooled image tokens, while LLM hidden states form patch keys with RoPE; grounding tokens <|PATCH|>, <|SUBPATCH|>, and <|LOCATION|> produce queries scored against those keys" width="1400" height="870" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Coarse-to-fine attention pointing in Molmo 3. Instead of generating numeric coordinates as text, the model emits grounding tokens that score cached image keys across scales. Diagram: Ai2, December 17, 2026.*

To point at an object, the language model emits `<|PATCH|>` followed by `<|SUBPATCH|>` and `<|LOCATION|>`. Each grounding token projects its final hidden state into a query vector, applies RoPE embeddings encoding relative distance from the prior point, and takes the highest-scoring key index—a **location ID**. That chosen location ID is immediately encoded from the corresponding visual features and added to the next token's input embedding, giving the model exact spatial feedback before the next decoding step. Post-processing maps the sequence of location IDs back into original image pixel coordinates. In Ai2's ablations, swapping this pointing head back to text-generated coordinates reduced grounding performance.

### Native segmentation mask decoder without a secondary model {#molmo-3-mask-decoder}

Molmo 3 generates segmentation masks natively inside the same visual grounding VLM without calling an external segmenter. The model first emits a `<|PATCH|>` token as a coarse anchor, then emits `<|MASK|>`. That mask token activates a decoder head that builds patch, subpatch, and location queries, scores them against the same three-scale keys, sums the score maps, and passes the result through a lightweight edge-weighted refinement step (`Diffuse ×2` in Ai2's schematic) before rescaling to the original image dimensions.

<img src="/images/molmo-3-vllm-architecture/mask-decoder.webp" alt="Ai2 diagram of Molmo 3's mask decoder: ViT patch features feed 3x3 conv and MLP branches to build K_patch, K_sub, and K_loc keys; the <SEG_MASK> token produces Q_patch, Q_sub, and Q_loc queries whose dot products sum into a Diffuse x2 edge-weighted refinement module and sigmoid output mask" width="1400" height="1148" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Molmo 3's native mask decoder reuses the three-scale pointing keys and refines boundaries using edge weights predicted from ViT patch features. Diagram: Ai2, December 3, 2026.*

Molmo 3 also accepts optional depth maps as input and estimates presence confidence so callers can tune when the model abstains instead of hallucinating a match—a failure mode closely related to the visual evidence checks analyzed in our [multimodal LLM hallucination review](/tutorials/multimodal-llm-hallucination/).

## Molmo 3 vLLM data flow: six side channels in vLLM-Omni {#molmo-3-vllm-data-flow}

Porting Molmo 3 into vLLM requires switching from base vLLM to **vLLM-Omni** and routing metadata across six side channels because the pointing and segmentation heads add cross-stage dependencies that vLLM's standard pipeline cannot express. In a normal VLM, vLLM executes six clean steps in order: `pre_process` → `embed_multimodal` → `embed_input_ids` → `forward` → `compute_logits` → `post_process`. In Molmo 3, `forward` needs pre-pooling ViT features and per-request grounding history, `compute_logits` needs that state to block out-of-order grounding tokens, and `post_process` needs the original image dimensions and patch-to-pixel location mapping from `pre_process`.

<img src="/images/molmo-3-vllm-architecture/vllm-sidechannels.webp" alt="Ai2 diagram titled How Molmo 3 data moves through vLLM: standard dark teal arrows connect pre_process, embed_multimodal, embed_input_ids, forward, compute_logits, and post_process, while pink side channels carry location IDs via extended tokens, ViT features via extra image embedding columns, model fields between embed_input_ids/forward/compute_logits, vLLM-Omni per-request grounding state, and OmniOutput to post_process" width="1400" height="1557" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Data flow and side channels in `allenai/molmo3-vllm`. Every pink arrow represents state smuggled around vLLM's standard stage interfaces without forking the core engine. Diagram: Ai2, December 17, 2026.*

Ai2's `molmo3-vllm` plugin implements six explicit workarounds to bridge those stages:

| vLLM stage | What Molmo 3 needs | Side channel used in `molmo3-vllm` |
|---|---|---|
| `pre_process` | Pass user-supplied input point IDs to `embed_input_ids`, plus location mapping and image size to `embed_multimodal` | Registers fake extended tokens (such as <code>&lt;&#124;PATCH_591&#124;&gt;</code>) in the tokenizer to smuggle location IDs inside the token ID stream; passes location mapping and image size via multimodal kwargs |
| `embed_multimodal` | Forward pre-pooling ViT features, location mapping, and image size to `embed_input_ids` without breaking vLLM's image embedding cache | Returns an over-wide `bf16` tensor packing image embeddings, ViT features, and repeated location mapping and image size into extra columns; vLLM never validates tensor width and caches the wider tensor intact. Integers are split into base-256 digits because `bf16` represents integers exactly only up to 256 |
| `embed_input_ids` | Unpack ViT features, metadata, and input location IDs and hand them to `forward` | Cannot widen the output tensor because vLLM writes it into pre-reserved embedding memory; stores unpacked payloads on a model attribute picked up immediately by `forward` |
| `forward` | Build 3-scale keys, update grounding token embeddings, run pointing/mask heads, and survive concurrent batches and request preemption | Uses **vLLM-Omni**'s per-request state dictionary (offloaded to CPU by default, or placed in a dedicated GPU KV cache group with `MOLMO3_GROUNDING_STORE=kv`); tracks prior location IDs for prefill replay after preemption; returns points, masks, and metadata through `OmniOutput.multimodal_outputs` |
| `compute_logits` | Prevent invalid grounding token sequences (for example, <code>&lt;&#124;SUBPATCH&#124;&gt;</code> may follow only <code>&lt;&#124;PATCH&#124;&gt;</code>) | Reads per-batch-row grounding state from a second model attribute populated immediately beforehand by `forward`, then masks illegal token logits |
| `post_process` | Decode location IDs into pixel coordinates and resize/compress masks | Reads location IDs, location mapping, and image size attached to `OmniOutput.multimodal_outputs`, decodes coordinates, and thresholds/encodes masks into COCO RLE |

<p><strong>Pairing local grounding with API models.</strong> Self-hosting Molmo 3 covers 2D/3D pointing, depth, and native masks, while general coding and multi-step tool use sit explicitly outside its model card scope. If your pipeline pairs a local visual grounding server with commercial API models for downstream reasoning, a shared gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=molmo-3-vllm-architecture" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> is one option for consolidating API access behind one endpoint.</p>

Clark's coding post-mortem also flags an engineering lesson beyond vLLM itself. He wrote nearly the entire plugin with Claude Opus 5.1 through 5.4 and noted two recurring failure patterns: the agent repeatedly claimed a workaround was impossible until explicitly told to inspect how other models extended the same framework, and it spent long stretches patching brittle model-field side channels when cleaner hooks (such as tokenizer extended tokens and widened cached embeddings) already existed. More broadly, Clark describes the effort as **infrastructure lock-in**: when serving engines heavily optimize for standard token-only transformers, research teams face real pressure to stick to vanilla architectures even when specialized heads outperform text coordinates.

## Molmo 3 vLLM setup: installation, serving flags, and grounding modes {#molmo-3-vllm-setup}

Running **Molmo 3** in vLLM requires installing `allenai/molmo3-vllm` on `vllm==0.26.0` and `vllm-omni==0.26.0`, upgrading `transformers>=5.26` afterward, and launching `vllm-omni serve` with `--omni` explicitly enabled. Omitting `--omni` falls back to plain vLLM, which drops the grounding head outputs completely.

Because `transformers>=5.26` (where native Molmo3 support lives, removing the need for `--trust-remote-code`) conflicts with `vllm-omni`'s `diffusers` dependency, Ai2 documents a two-step install order and notes that the `diffusers` warning can be ignored because Molmo 3 never imports it:

```bash
git clone https://github.com/allenai/molmo3-vllm.git && cd molmo3-vllm
pip install -e .                    # installs vllm==0.26.0 and vllm-omni==0.26.0
pip install "transformers>=5.26"    # ignore diffusers dependency warning
pip install torchcodec              # optional, required for video inputs
```

Start the server with `vllm-omni serve` and explicit multimodal limits:

```bash
vllm-omni serve allenai/Molmo3-4B --omni --served-model-name molmo3 \
  --dtype bfloat16 --max-model-len 12800 --max-num-batched-tokens 12800 \
  --limit-mm-per-prompt '{"image": 5, "video": 1}'
```

Two preprocessing defaults affect accuracy and latency. First, `molmo3-vllm` resizes images and video frames with torchvision's `uint8` kernel, which runs several times faster on CPU than the `float32` resize used during training but can shift pixel values by one level; pass `--mm-processor-kwargs '{"uint8_resize": false}'` when reproducing training-exact preprocessing. Second, in Hugging Face `transformers`, images default to 8 crops while many official Ai2 evaluations use `max_crops=24`.

### OpenAI-compatible grounding output modes and H100 latency {#molmo-3-grounding-modes}

Callers choose how points and masks come back through `extra_body={"vllm_xargs": {"grounding": "..."}}` on the standard OpenAI Chat Completions client:

| `vllm_xargs.grounding` | `message.content` format | Where decoded points & masks live | Streaming behavior |
|---|---|---|---|
| `json_objects` | JSON document containing `text`, `multi_modal` (pixel/normalized points & COCO RLE masks), and `tokens` (for multi-turn replay) | Inside the JSON document | Text streams first; each grounded span holds until its tag closes; elements arrive at the end |
| `grounding_tokens` | Raw model text with extended location tokens (<code>&lt;&#124;PATCH_578&#124;&gt;&lt;&#124;SUBPATCH_0&#124;&gt;&lt;&#124;LOC_1&#124;&gt;</code>) | Returned separately in `message.grounding` | Text streams normally; decoded elements arrive in the final chunk as `delta.grounding` |
| Unset | Raw model text with extended location tokens | Not returned | Standard token streaming |

Input points can be passed in a prompt either as raw extended tokens or as a JSON text block containing `{"multi_modal": [{"type": "points", "coordinates": [...]}]}` with pixel (`x`, `y`) or normalized (`x_norm`, `y_norm`) coordinates and image index `mm_ix`. For multi-turn conversations, send `response.choices[0].message.content` back verbatim as the assistant message; in `json_objects` mode, the plugin replays from the `tokens` field, so manual edits to `text` or coordinates inside the JSON have no effect.

On latency, Ai2's model card reports that one H100 serving 32 concurrent requests with its vLLM implementation completes image requests in **1.5–4.5 seconds** with **0.35–0.55 seconds** time-to-first-token (TTFT). Short pointing and segmentation replies (20–30 tokens) finish in about **1.5 seconds**, longer captions run at **17–21 ms per output token**, and a single 128-frame video (default 2 fps cap) takes roughly **8 seconds**, mostly spent processing frames. Teams deploying on other GPUs can validate their own throughput and TTFT curves using our [vLLM endpoint benchmarking guide with gBench](/tutorials/gbench/).

## Molmo 3 vLLM limitations: runtime monkey-patches and broken optimizations {#molmo-3-vllm-limitations}

Registering `molmo3-vllm` patches seven internals of vLLM and vLLM-Omni at runtime and turns off several production throughput optimizations that depend on static token-only execution. The plugin is pinned tightly to `vllm==0.26.0` and `vllm-omni==0.26.0`, and Ai2 warns that other versions may fail because of the monkey-patches applied on startup:

- **Forced `PIECEWISE` CUDA graphs:** vLLM's default `FULL_AND_PIECEWISE` and `FULL` compilation modes do not work because memory pre-allocation breaks around the dynamic grounding heads. That constraint directly limits the graph-level dispatch gains covered in our [CUDA Graphs vs megakernel analysis](/tutorials/megakernel-vs-cuda-graphs/).
- **No prefix caching, pipeline parallelism, or speculative decoding:** all three are disabled for the same state-tracking reasons (see our [speculative decoding calibration breakdown](/tutorials/speculative-decoding-draft-model/) for what token-only serving normally recovers there).
- **No beam search or `logprobs`:** beam search is unsupported in both vLLM and `transformers` (`num_return_sequences > 1` is also unsupported), and any OpenAI chat request asking for `logprobs` fails on vLLM-Omni's chat path.
- **CPU vs GPU grounding state trade-off:** grounding keys and ViT features offload to CPU by default because each grounding token reads only a few rows; setting `MOLMO3_GROUNDING_STORE=kv` moves them onto GPU inside vLLM's KV cache memory accounting at the expense of available KV capacity.

Stress-testing Molmo 3 inside vLLM also uncovered a core upstream bug, [`vllm#52306`](https://github.com/vllm-project/vllm/issues/52306): even with `disable_chunked_mm_input=True`, vLLM could split one image across two prefill chunks. For standard VLMs using bidirectional image attention that caused quiet accuracy degradation; for Molmo 3 it broke grounding state tracking completely. Although closed upstream, the bug remains in vLLM 0.26.0, so `molmo3-vllm` patches it at registration time alongside `vllm-omni#6218` (single-stage payload retention), `vllm-omni#6243` (KV cache sizing miscalculation), a V1-runner vs V2-scheduler crash on preempted request resumption, and a chat handler bug where `vllm-omni` ignored `max_completion_tokens` and stopped generation at 16 tokens.

## Molmo 3 4B vs 8B benchmarks: where 4B beats 8B and where specialist models still win {#molmo-3-4b-vs-8b-benchmarks}

In Ai2's published evaluations (with prompts and thinking settings tuned for competing baselines), **Molmo 3** leads frontier API models such as Gemini 4 Argon and GPT-6 Astra on low-level 3D geometry and multi-view correspondence, while the smaller **Molmo3-4B** unexpectedly matches or edges out **Molmo3-8B** across several core 3D benchmarks. All numbers below are vendor-reported from the official Molmo3-8B model card and December 3 release blog; no independent third-party benchmark reproductions were available at publication time.

<img src="/images/molmo-3-vllm-architecture/benchmark-radar.webp" alt="Ai2 radar chart comparing Molmo 3-8B against GPT-6 Astra, Qwen3.8-27B, Nemotron Omni 30B-A3B, and specialist models across 12 spatial, 3D geometry, grounding, and embodied axes, each scaled to the best model shown" width="1400" height="1129" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Ai2's 12-axis comparison of Molmo 3-8B against general-purpose VLMs and specialist models. Each axis is normalized to the highest-scoring model shown; unsupported or below-chance results plot at 0%. Chart: Ai2, December 3, 2026.*

| Task & Benchmark | Metric | Molmo3-4B (20 GB fp32) | Molmo3-8B (35 GB fp32) | Best API baseline (Ai2 table) | Best open-weight baseline (Ai2 table) |
|---|---|---:|---:|---:|---:|
| Depth — Depth-Eval (17 datasets) | δ1.25 ↑ | **83.6** | 83.0 | 62.0 (Gemini 4 Argon) | 36.7 (Qwen3.8-27B) |
| Distance — Distance-Eval | δ1.25 ↑ | **77.3** | 76.0 | 58.3 (Gemini 4 Argon) | 36.3 (Qwen3.8-27B) |
| Camera FoV — Stanford2D3D | error ↓ | **4.0** | 4.6 | 7.0 (GPT-6 Astra) | 13.2 (Gemma 4 26B A4B) |
| Surface normals — Normal-Eval (answerable) | <11.25° ↑ | 72.8 | **74.7** | 56.7 (GPT-6 Astra) | 23.4 (Qwen3.8-27B) |
| Surface normals — NYUv2 | <11.25° ↑ | 67.7 | **67.8** | 55.9 (Gemini 4 Argon) | 16.1 (Qwen3.8-27B) |
| Multi-view — 2D MVP-Eval | Loc. J_src ↑ | **84.3** | 83.4 | 68.8 (GPT-6 Astra) | 7.9 (Qwen3.8-27B) |
| Multi-view — 3D MVP-Eval | Loc. J_src ↑ | 65.7 | **66.6** | 12.3 (GPT-6 Astra) | -3.3 (Qwen3.5-4B) |
| 3D detection — RefDet3D-Eval | LET F1 ↑ | **63.6** | 61.7 | 21.3 (Claude Opus 5.5) | 13.0 (Qwen3-VL-4B) |
| 2D pointing — PixMo-Points2 | F1 ↑ | 86.4 | **86.8** | **89.0** (Gemini 4 Argon) | 69.8 (Qwen3.8-27B) |
| Spatial QA — 7-benchmark avg. | avg. ↑ | 64.5 | **64.9** | **70.6** (Gemini 4 Argon) | 55.1 (Qwen3.8-27B) |
| General Image QA (11 benchmarks) | avg. ↑ | 81.8 | **82.8** | — | 81.7 (Molmo2-8B) |
| Long Video QA avg. | avg. ↑ | 62.0 | 62.5 | — | **64.1** (Molmo2-8B) |

### Choosing between Molmo3-4B, Molmo3-8B, and specialists {#molmo-3-tradeoffs}

Reading the table carefully changes the default sizing choice:

- **Molmo3-4B vs Molmo3-8B:** Molmo3-4B uses 43% less checkpoint storage (20 GB vs 35 GB fp32) yet beats Molmo3-8B on Depth-Eval (83.6 vs 83.0), Distance-Eval (77.3 vs 76.0), Stanford2D3D camera FoV error (4.0 vs 4.6), 2D MVP-Eval (84.3 vs 83.4), RefDet3D-Eval (63.6 vs 61.7), and embodied planning average (63.0 vs 61.2). Molmo3-8B justifies its larger footprint mainly on surface normals (Normal-Eval 74.7 vs 72.8; RefNorm-Eval 84.5 vs 82.2), 3DSRBench (69.1 vs 67.4), and general Image QA (82.8 vs 81.8). Both sit well ahead of general open-weight models such as the [Qwen 3.8 27B release](/tutorials/qwen-3-8-27b/) on 3D and spatial tasks despite being 3×–7× smaller.
- **Where frontier APIs and specialists still win:** Gemini 4 Argon remains ahead on 2D pointing (89.0 vs 86.8 F1 on PixMo-Points2), spatial QA average (70.6 vs 64.9), and PixMoPoints-Eval2 segmentation (69.5 vs 68.7 mIoU). On SACo/Gold segmentation, specialist **SAM 3** leads Molmo3-8B by 8.2 points (**92.2 vs 84.0 mIoU**), which Ai2 attributes to SAM 3's stronger abstention on absent targets. Conversely, on Normal-Eval's full split including sky and undefined surfaces, Molmo3-8B beats specialist Metric3D v2 (**75.4% vs 70.6%**) precisely because Molmo 3 refuses 88.2% of unanswerable points while dense estimators output guesses everywhere.
- **Robotics VLA backbone and long-video regression:** Used as a vision-language-action (VLA) policy backbone—swapping only the backbone—Molmo3-4B reaches 98.2% on LIBERO, 86.2% on LIBERO-Plus, **28.7%** on RoboTwin 2.0 Hard (vs 16.3% for Qwen3.5-4B), and 62.8% on RoboSPA-Spatial (vs 58.0%), complementing the manipulation benchmarks tracked in our [GPT-6 Astra robotics evaluation](/tutorials/gpt-6-astra-robotics/). On long videos lasting more than a few minutes, however, Molmo3-8B drops behind Molmo2-8B (62.5 vs 64.1) because Ai2 omitted long-context fine-tuning and removed inter-frame bidirectional attention to save training compute.

## Molmo 3 license, training data, and deployment scope {#molmo-3-license-and-scope}

Molmo 3's weights and code carry an **Apache 2.0** license, yet Ai2's model cards explicitly warn that the models were trained on third-party visual grounding datasets restricted to **academic and non-commercial research use only**. Teams evaluating Molmo 3 for commercial products should review those upstream dataset terms before shipping—a distinction that matters alongside the TCO factors in our [open-weight models comparison](/tutorials/best-open-weight-models/).

On data engineering, Ai2 trained Molmo3-4B (~4,000 B300 GPU hours) and Molmo3-8B (~4,900 B300 GPU hours, 32–64 GPUs across ~3 days wall-clock) in two stages—image-only first, then a Stage 2 mix of **22.32 million** unique examples adding video, multi-image, and 11 new spatial datasets. Three geometry datasets (DepthPoints, NormPoints, MultiViewPoints) filter noisy RGB-D, LiDAR, SLAM, and stereo sources at individual points using geometric agreement, yielding accepted surface normals with a **0.79° median angular error** relative to laser scans. A human-in-the-loop dataset, DoPoints, combines 24,000 object renders (75,000 points from 552 annotators) and 23,000 task frames (66,000 points) for point-plus-motion instructions. To bridge scarce 3D labels, Ai2 adds placeholder 3D values masked out of the training loss on 2D-only grounding examples; removing that augmentation in a single-task fine-tuning ablation dropped RefDet3D-Eval from **67.7 to 48.0 F1**.

Finally, the model cards set clear operational boundaries before you integrate Molmo 3 into an agent or serving stack:

- **Explicitly out of scope:** coding, tool use, computer use, other agentic workflows, and direct robotic action prediction (robotics gains require wrapping Molmo 3 as a VLA policy backbone).
- **Input format restrictions:** no interleaved image/text turns in a single message and no combined video-plus-image input in the same request.
- **Accuracy drop zones:** 3D estimation works substantially better on indoor scenes than unusual lenses such as panoramic images, and native masks are not tuned for ultra-precise pixel-level boundary tolerances.

## References {#references}

1. Christopher Clark & Kyle Wiggers (Ai2), ["Adding segmentation and text-free pointing to vLLM for Molmo 3"](https://huggingface.co/blog/allenai/molmo3-vllm), Hugging Face Blog, December 17, 2026.
2. Allen Institute for AI (Ai2), ["Molmo 3: Bringing 3D understanding and grounding to an open vision-language model"](https://huggingface.co/blog/allenai/molmo3), Hugging Face Blog, December 3, 2026.
3. Allen Institute for AI (Ai2), [`allenai/molmo3-vllm` plugin repository and README](https://github.com/allenai/molmo3-vllm), GitHub, accessed December 17, 2026.
4. Allen Institute for AI (Ai2), [`allenai/Molmo3-8B`](https://huggingface.co/allenai/Molmo3-8B) and [`allenai/Molmo3-4B`](https://huggingface.co/allenai/Molmo3-4B) Model Cards, Hugging Face, December 2026.
5. vLLM Project, ["Issue #52306: A multimodal item can still be split across prefill chunks with disable_chunked_mm_input=True"](https://github.com/vllm-project/vllm/issues/52306), GitHub, 2026.

