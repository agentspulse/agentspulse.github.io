---
layout: article-sky
article_variant: research-review
lang: en
title: "Ideogram 4.6 dev Architecture, Open Weights, Benchmarks, and $1M License Limits"
seo_title: "Ideogram 4.6 dev: Architecture, Weights & $1M License"
description: "Ideogram 4.6 dev architecture & weights audit: 9.3B single-stream DiT, bf16/fp8/nf4/ComfyUI caveats, hosted vs dev Rapidata gap, and $1M license rules."
keywords: "ideogram 4.6 dev, ideogram 4.6 open weights, ideogram 4.6 comfyui, ideogram 4.6 lora, ideogram 4.6 prompt guide"
tags: [ideogram, open-weights, image-editing, diffusion-transformer, comfyui, quantization]
categories: [ai-models]
permalink: /tutorials/ideogram-4-6-dev/
thumbnail: "/images/ideogram-4-6-dev/cover.jpg"
og_image: "/images/ideogram-4-6-dev/cover.jpg"
date: 2026-12-10
last_modified_at: 2026-12-10
author_name: "AgentsPulse Editorial Team"
cover_alt: "Minimalist studio editorial illustration of a portrait passing through three translucent precision glass editing planes with locked alignment lines and subtle cobalt, terracotta, and amber regional shifts"
cover_width: 1300
cover_height: 731
zoomable_images: true
review_eyebrow: "Open-weight image editing architecture"
research_scope: "ideogram-oss/ideogram4.6 (README, model_architecture.md, pipeline.md, inference.md, prompting.md, safety.md, lora_training/README.md) · Ideogram Non-Commercial Model Agreement (Dec 9, 2026) · Hugging Face repos (Ideogram-4.6-dev, -fp8, -nf4, -Comfy) · Rapidata Multi-step Image Edit leaderboard snapshot (Dec 9, 2026)"
scope_note: "Checked December 10, 2026 against Ideogram's official GitHub documentation, Hugging Face model cards, and the December 9, 2026 license text. No independent local GPU throughput or blind quality benchmarks between bf16, fp8, nf4, and int8 checkpoints are available yet; all hardware and leaderboard boundaries reflect documented specifications."
dek: "Ideogram 4.6 dev puts a 9.3B single-stream Diffusion Transformer and 12-step CFG-free image editing on Hugging Face—with four gated repos, a split between Diffusers and CLI/ComfyUI quantization support, a Rapidata #1 score that belongs to the hosted API rather than the local weights, and six strict rules inside its under-$1M commercial license."
key_takeaways:
  - "Ideogram 4.6 dev packs text tokens (13 concatenated layers of Qwen3-VL-8B-Instruct), reference image latents (4×4 patches, 4× cheaper per pixel than output tokens), and noisy target latents into one 34-layer single-stream DiT, sampling in 12 CFG-free Euler steps with Snapback pixel restoration to curb multi-turn drift."
  - "Four gated Hugging Face repos cover different runtimes: only 38 GB bf16 has official Diffusers support, while 21 GB fp8 and 14 GB nf4 (CUDA/ROCm only) require Ideogram's CLI and ComfyUI ships separate int8_convrot files paired with flux2-vae.safetensors."
  - "The headline #1 Rapidata Multi-step Image Edit score (1,818 ±29 on Dec 9, 2026) evaluates hosted Ideogram 4.6 (Precise Edit, High Quality), which applies server-side post-processing and a different magic prompt than the open-weight dev release."
  - "The weights license permits commercial use under US$1M in trailing 12-month gross revenue across all sources and affiliates, while banning APIs/model hosting at any revenue tier, extending the $1M cap to employers or clients you deploy for, and prohibiting competitive model training on generated outputs."
article_toc:
  - id: "ideogram-4-6-dev-architecture"
    label: "Architecture & Snapback"
  - id: "ideogram-4-6-open-weights"
    label: "Open Weights, VRAM & ComfyUI"
  - id: "ideogram-4-6-dev-benchmarks"
    label: "Hosted vs Dev Benchmarks"
  - id: "ideogram-4-6-prompt-and-lora"
    label: "Prompt Guide & LoRA Training"
  - id: "ideogram-4-6-dev-license"
    label: "$1M License Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/nano-banana-3-benchmarks/"
    title: "Nano Banana 3 Benchmarks & Limits"
    description: "API pricing and evaluation context for Google's Nano Banana 3, ranked #5 on the same Rapidata multi-step edit board."
  - url: "/tutorials/minimax-h3-image-vs-p-h3-image/"
    title: "MiniMax H3 Image vs P-H3-Image"
    description: "VRAM sizing, quantization trade-offs, and local deployment comparison for open-weight image models."
  - url: "/tutorials/best-open-weight-models/"
    title: "Best Open Weight Models (Dec 2026)"
    description: "How hosted frontier endpoints diverge from downloadable checkpoints across benchmarks and self-hosting TCO."
---
**Ideogram 4.6 dev** is Ideogram's 9.3B-parameter open-weight image editing and generation model, released on December 9, 2026 across four gated Hugging Face repositories and an Apache-2.0 inference repo (`ideogram-oss/ideogram4.6`). Three weeks after the hosted Ideogram 4.6 API launched on November 19, 2026, the open release exposes the full single-stream Diffusion Transformer, a 13-layer `Qwen3-VL-8B-Instruct` conditioning path, and quantized 21 GB `fp8` and 14 GB `nf4` packages aimed at single 24 GB GPUs.

Engineers evaluating **ideogram 4.6 dev** for local pipelines run into four technical boundaries that the launch headline leaves out. First, only the 38 GB `bf16` checkpoint carries official Diffusers support, whereas `fp8` and `nf4` require the repository CLI and ComfyUI uses separate `int8_convrot` files. Second, the headline #1 Rapidata multi-step editing score (`1,818 ±29`) was measured on the hosted Ideogram 4.6 Precise Edit endpoint rather than the local dev weights. Third, multi-turn fidelity depends on an inference-time pixel restoration pass (`--snapback`) and a 2.9 GB Qwen3-VL magic-prompt LoRA. Fourth, the free commercial clause for businesses under US$1M annual revenue carries six legal restrictions covering total affiliate revenue, client revenue pass-through, and a complete ban on hosted model APIs.

## Ideogram 4.6 dev architecture: single-stream DiT, 4×4 reference patching, and Snapback {#ideogram-4-6-dev-architecture}

Ideogram 4.6 dev combines a 34-layer, 9.3B-parameter fully single-stream Diffusion Transformer (`Ideogram4_6Transformer`) with a 13-layer `Qwen3-VL-8B-Instruct` text encoder, asymmetric 4×4 latent patching for reference images, 12-step classifier-free-guidance-free Euler flow matching, and default Snapback pixel restoration to keep unedited regions stable across sequential edits.

Ideogram packs all conditioning and target tokens into a single self-attention sequence: `[left padding | text tokens (≤2,048) | reference latent tokens (≤20,480) | output image tokens (grid_h × grid_w)]`. Each modality enters through its own linear projection (`llm_cond_proj`, `ref_latent_proj`, or `input_proj`) and shares one 3D Multimodal RoPE (MRoPE) positional grid (`rope_theta = 5,000,000`, `mrope_section = (24, 20, 20)`). Text-to-image runs the exact same forward pass with zero reference tokens.

<figure>
<img src="/images/ideogram-4-6-dev/architecture.png" alt="Architecture diagram of Ideogram 4.6 dev showing Qwen3-VL-8B-Instruct 13-layer text conditioning, KL VAE 4x4 reference image patching, and 2x2 target latents packed into a 34-layer 9.3B single-stream DiT, followed by 12-step CFG-free Euler flow matching, KL VAE decode, and Snapback pixel restoration" width="1600" height="981" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>End-to-end Ideogram 4.6 dev inference architecture, including 4×4 reference latent compression and the Snapback loop that restores unchanged pixels from the first reference image. Diagram: AgentsPulse, based on official ideogram-oss/ideogram4.6 documentation.</em></figcaption>
</figure>

Four architectural choices directly govern speed, memory budget, and multi-turn editing stability:

| Component | Exact Specification (Official Docs) | Practical Impact on Local Inference |
|---|---|---|
| **DiT Backbone (`Ideogram4_6Transformer`)** | 9.3B params, 34 layers, `emb_dim = 4,608`, 18 heads, SwiGLU MLP `12,288`, AdaLN `512`, QK-RMSNorm | Unified self-attention lets every layer attend jointly across text, references, and target pixels. |
| **Text Encoder (`Qwen3-VL-8B-Instruct`)** | Text-only mode; hidden states concatenated from 13 layers (`0, 3, 6, ..., 33, 35`); max 2,048 tokens | Multi-scale visual-semantic features replace CLIP/T5, while adding an 8B LLM to the pipeline footprint. |
| **Reference Conditioning (KL VAE + 4×4 patches)** | 8× VAE spatial compression (32 base channels) + 4×4 patches = 512 ch/token (32×32 px/token); max 20,480 ref tokens | Reference images cost **4× fewer tokens per pixel** than output tokens (2×2 patches, 128 ch, 16×16 px/token), fitting multiple high-res inputs in one sequence. |
| **Sampler (`V4_6_TURBO_12`)** | 12-step Euler flow matching (`dz/dt = v(z_t, t)`), **no CFG** (1 forward pass/step); logit-normal `μ=1.25, σ=2.25, α=0.25` | Cuts per-step compute in half versus CFG models; `μ` shifts automatically via `μ_base + α·log(num_pixels / 512²)` up to 4K (`4096×4096`, max `6:1` ratio). |

Because a flow-matching DiT regenerates every pixel on every edit, untouched background textures accumulate subtle drift across three or four sequential turns. Ideogram's `run_inference.py` counters this with **Snapback** (`--snapback`, enabled by default), which copies back pixels the edit left unchanged directly from the first reference image.

<figure>
<img src="/images/ideogram-4-6-dev/mural-build.webp" alt="Official Ideogram 4.6 dev multi-step edit progression turning a blank brick wall step by step into a heron mural with IDEOGRAM 4.6 lettering while preserving the wall geometry and surrounding street frame" width="1200" height="960" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Multi-turn editing progression from Ideogram's official repository: a blank brick wall is iteratively updated into a finished mural with typography while preserving unedited structure. Source: Ideogram (ideogram-oss/ideogram4.6).</em></figcaption>
</figure>

Snapback carries two operational constraints documented in `docs/inference.md`. It only activates when the output dimensions match the first reference image (so omitting `--width` and `--height` on edits preserves alignment; custom output sizes disable Snapback). On subtle whole-image restyles, Snapback can partially revert the requested global change, in which case `--no-snapback` (`snapback=False` in Python) returns the raw model output.

## Ideogram 4.6 open weights: bf16, fp8, nf4, and ComfyUI int8 compared {#ideogram-4-6-open-weights}

Ideogram publishes four gated Hugging Face repositories for **ideogram 4.6 open weights**: full-precision `bf16` (38 GB), `fp8` (21 GB), `nf4` (14 GB), and a separate ComfyUI single-file distribution using `int8_convrot` weights. All four repositories require accepting the license gate on Hugging Face and authenticating via `hf auth login` or `HF_TOKEN`; unauthenticated downloads fail with `404` or `GatedRepoError`.

| Hugging Face Repository | Quantization | Download Size | Supported Hardware | Official Diffusers Support | Runtime Path |
|---|---|---|---|---|---|
| `ideogram-ai/Ideogram-4.6-dev` | `bf16` (full precision) | 38 GB | CUDA, ROCm, Apple Silicon (MPS), CPU | **Yes** (`Ideogram46Pipeline`) | `run_inference.py` or Diffusers (`main`) |
| `ideogram-ai/Ideogram-4.6-dev-fp8` | `fp8` (8-bit) | 21 GB | All | **No** | `run_inference.py --weights-repo` |
| `ideogram-ai/Ideogram-4.6-dev-nf4` | `nf4` (4-bit) | 14 GB | **CUDA and ROCm only** | **No** | `run_inference.py --weights-repo` |
| `ideogram-ai/Ideogram-4.6-dev-Comfy` | `bf16` and `int8_convrot` | Single-file split | ComfyUI-supported GPUs | N/A (ComfyUI native) | ComfyUI text-to-image / edit workflows |

Three details in that matrix routinely trip up first-time local setups:

1. **Bundle size vs peak VRAM.** Each main download (38 GB, 21 GB, 14 GB) bundles the 9.3B DiT, `Qwen3-VL-8B-Instruct` text encoder, KL VAE, and the 2.9 GB magic-prompt LoRA. Ideogram states that `fp8` and `nf4` fit on a single 24 GB GPU, trading some image quality for memory. As with [Edge0-145B hardware sizing](/tutorials/edge0-145b-hardware-requirements/) and [MiniMax H3 Image VRAM trade-offs](/tutorials/minimax-h3-image-vs-p-h3-image/), download size measures checkpoint files on disk, while peak GPU memory also holds activations, 4K targets, multi-reference sequences up to 20,480 tokens, and any co-located magic-prompt LLM. On smaller GPUs running `bf16` via Diffusers, official docs point to `pipe.enable_model_cpu_offload()`.
2. **Diffusers mismatch on `nf4` and `fp8`.** Hugging Face's auto-generated library widget on `Ideogram-4.6-dev-nf4` prints a generic `DiffusionPipeline.from_pretrained("ideogram-ai/Ideogram-4.6-dev-nf4")` snippet, yet Ideogram's official Model Zoo explicitly lists Diffusers support as **No** for both `fp8` and `nf4`. Using `Ideogram46Pipeline` in Diffusers requires installing Diffusers from `main` alongside `transformers>=5.18.0`, `accelerate`, and `opencv-python`, and targets the `bf16` repo. For `fp8` or `nf4`, use `ideogram-oss/ideogram4.6` with `--weights-repo`.
3. **Hardware lock on `nf4`.** Unlike `bf16` and `fp8`, the 14 GB `nf4` build supports only CUDA and ROCm; Apple Silicon (MPS) and CPU users must step up to `fp8` or `bf16` (or inspect [quantization build trade-offs](/tutorials/hy4-flash-gguf/) before committing disk space).

### Ideogram 4.6 ComfyUI file layout and Diffusers compatibility {#ideogram-4-6-comfyui}

**Ideogram 4.6 ComfyUI** users should pull from `ideogram-ai/Ideogram-4.6-dev-Comfy` rather than manually unpacking Diffusers folders. The ComfyUI model card exposes a revealing implementation detail: the pipeline reuses `flux2-vae.safetensors` as its VAE and ships `int8_convrot` checkpoints for both the DiT and the Qwen3-VL-8B text encoder:

```text
ComfyUI/models/
├── diffusion_models/
│   ├── ideogram_4.6_bf16.safetensors
│   └── ideogram_4.6_int8_convrot.safetensors
├── loras/
│   └── qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors
├── text_encoders/
│   ├── qwen3vl_8b_bf16.safetensors
│   └── qwen3vl_8b_int8_convrot.safetensors
└── vae/
    └── flux2-vae.safetensors
```

In ComfyUI, attach `qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors` to the `qwen3vl_8b` text encoder with a Load LoRA node only inside the Ideogram 4.6 Magic Prompt node (connecting reference images for edits), then encode the resulting JSON caption using the base `qwen3vl_8b` text encoder **without** the LoRA applied.

## Ideogram 4.6 dev benchmarks: hosted Rapidata score vs open weights {#ideogram-4-6-dev-benchmarks}

The #1 Rapidata Multi-step Image Edit leaderboard score featured in Ideogram's release materials (`1,818 ±29` as of December 9, 2026) measures the **hosted Ideogram 4.6 API** (Precise Edit at High Quality), rather than the downloadable `Ideogram 4.6 dev` checkpoint. No official Rapidata score has been published for the local `bf16`, `fp8`, `nf4`, or ComfyUI `int8_convrot` weights.

<figure>
<img src="/images/ideogram-4-6-dev/rapidata-multistep-edit.png" alt="Rapidata Multi-step Image Edit overall leaderboard snapshot from December 9, 2026 showing hosted Ideogram 4.6 first at 1,818 plus or minus 29, ahead of Ideogram 4.5 at 1,799, Seedream 5.5 at 1,729, FLUX 3 Image at 1,648, Nano Banana 3 High Thinking at 1,517, FLUX 3.1 Image at 1,439, and Muse Image at 1,367" width="1600" height="964" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Rapidata Multi-step Image Edit overall leaderboard (December 9, 2026 snapshot). The top row evaluates hosted Ideogram 4.6 (Precise Edit, High Quality), not the open-weight dev checkpoint. Source: Rapidata (benchmark.ai/multi-step-image-edit), via ideogram-oss/ideogram4.6.</em></figcaption>
</figure>

Across the December 9, 2026 Rapidata snapshot, hosted Ideogram 4.6 (`1,818 ±29`) sits within the error bars of Ideogram 4.5 (`1,799 ±27`, High Quality / High Precision) and leads ByteDance's Seedream 5.5 (`1,729 ±26`), Black Forest Labs' FLUX 3 Image (`1,648 ±25`), Google's [Nano Banana 3 (High Thinking)](/tutorials/nano-banana-3-benchmarks/) (`1,517 ±49`), FLUX 3.1 Image (`1,439 ±27`), and Meta's Muse Image (`1,367 ±20`).

Three documented differences separate that hosted leaderboard result from what runs locally on your GPU:

- **Extra server-side edit processing:** Both `README.md` and `docs/inference.md` state explicitly that the hosted Ideogram API applies additional edit processing absent from `ideogram-oss/ideogram4.6`, so identical prompts and reference images can produce different outputs locally.
- **Different magic-prompt stack:** `docs/prompting.md` notes that the shipped open-source `qwen3-vl-lora` magic prompt is separate from the production magic prompt running on `ideogram.ai`.
- **Quantization trade-offs:** Running `fp8` (21 GB) or `nf4` (14 GB) on a 24 GB GPU trades image quality for memory compared with `bf16` (38 GB). Until independent blind comparisons test local `bf16`, `fp8`, `nf4`, and `int8_convrot` checkpoints against hosted endpoints—a recurring gap across [open-weight model evaluations](/tutorials/best-open-weight-models/) and [local-versus-cloud photo workflows](/tutorials/topaz-photo-enhancement/)—teams should treat the `1,818` score as a hosted-API ceiling rather than a verified local guarantee.

## Ideogram 4.6 prompt guide and LoRA training: JSON captions, vLLM magic prompt, and autocast limits {#ideogram-4-6-prompt-and-lora}

Ideogram 4.6 dev accepts plain English prompts, yet produces its most reliable layouts and multi-turn edits when fed a structured JSON caption—specifically a five-field `instruction_caption` object for edits—expanded automatically by the bundled 2.9 GB `qwen3-vl-lora` magic-prompt adapter.

For image-to-image editing, reference images are passed out-of-band (`--reference-image` or `reference_images=[[img1, img2]]`) and referenced strictly by position (`"image 1"`, `"image 2"`). `docs/prompting.md` defines the exact ordered schema validated by `CaptionVerifier`:

1. `high_level_instruction`: One sentence describing how the output relates to the reference image(s).
2. `content_change_instructions`: List of `{type, desc}` objects listing only requested content additions, removals, or modifications.
3. `content_that_stay_the_same`: List of `{type, desc}` objects naming every preserved subject or background from its reference index.
4. `style_change_instructions`: List of `{type, desc}` objects naming both endpoints of any lighting, palette, or material shift (for example, `"from brushed steel to pale oak"`).
5. `style_that_stay_the_same`: List of `{type, desc}` objects locking unchanged photographic or artistic styling.

Text-to-image uses a separate whole-scene JSON schema supporting hex `color_palette` conditioning and explicit `bbox` layout coordinates. Running `qwen3-vl-lora` locally offers two distinct VRAM-vs-latency paths:

| Magic Prompt Mode | How It Runs | VRAM & Speed Trade-Off | Key Configuration Gotcha |
|---|---|---|---|
| **In-pipeline local LoRA (default)** | Attaches 2.9 GB LoRA directly to the loaded `Qwen3-VL-8B-Instruct` text encoder (`--magic-prompt-model qwen3-vl-lora`) | Zero extra LLM in VRAM; slower because `transformers` decodes several hundred JSON tokens one by one | Switches adapter off before DiT encoding; `expand()` raises if JSON breaks or hits token cap (retry with new `--seed`). |
| **Separate vLLM server (recommended for speed)** | Serves `Qwen/Qwen3-VL-8B-Instruct` + `magic_prompt_lora/` via `vllm serve` (tested on vLLM 0.34), passed to `--magic-prompt-url` | Removes decoding bottleneck and serves multiple image workers; holds a second copy of the 8B VLM in GPU memory | **Requires `--enable-tower-connector-lora`** (plus `--enable-lora --max-lora-rank 128`); omitting it skips the vision encoder and degrades reference reading. Four 1024 px refs + caption consume ~5,000 tokens. |
| **Hosted OpenRouter LLM / disabled** | `--magic-prompt-model claude-opus-v1` (or `gemini-flash-v1`) via `MAGIC_PROMPT_API_KEY`, or `--no-magic-prompt` | Offloads prompt expansion at the cost of sending prompts and reference images to OpenRouter | `--no-magic-prompt` keeps all data local and fast, while requiring hand-authored JSON or accepting raw natural-language quality. |

### Ideogram 4.6 LoRA training requirements and CFG switch {#ideogram-4-6-lora}

**Ideogram 4.6 LoRA** fine-tuning ships as a Diffusers DreamBooth recipe (`train_dreambooth_lora_ideogram4_6.py`) supporting both text-to-image and paired image-to-image datasets (`metadata.jsonl` with a `reference_path` column—never ending in `file_name`, which the loader treats as a second target). Official defaults target rank/alpha `256`, constant learning rate `1e-5` (no warmup), AdamW (`beta2=0.95`, `eps=1e-15`, zero weight decay), batch size `48` (`8 GPUs × 6`), `2,500` steps, and EMA decay `0.999`.

Three technical requirements in `examples/lora_training/README.md` can break training or inference silently if missed:

- **Disable training autocast:** `--disable_training_autocast` is mandatory alongside `bf16` base weights and `--fp32_trainable_params`; Ideogram warns that PyTorch autocast corrupts the model's forward pass and small `bf16` LoRA updates round away.
- **Inference switches back to CFG:** While base Ideogram 4.6 dev runs 12 steps without guidance, LoRAs trained with the recommended `0.1` caption dropout (dropping caption and reference image together) enable classifier-free guidance—`infer_lora.py` defaults to `guidance_scale=3` and `48` steps, requiring 8× as many transformer forward passes (96 vs 12) as the base pipeline.
- **Snapback turns off for LoRAs:** `infer_lora.py` disables Snapback because full-image style LoRAs get partially reverted if unchanged pixels are copied back from the input.

## Ideogram 4.6 dev license limits: six commercial rules behind the $1M revenue threshold {#ideogram-4-6-dev-license}

Ideogram splits licensing cleanly between code and weights: the repository (`ideogram-oss/ideogram4.6`, including magic-prompt system prompts) is **Apache-2.0**, while all four Hugging Face weight repositories are governed by the **Ideogram Non-Commercial Model Agreement** (dated December 9, 2026). That agreement allows commercial use only when your trailing 12-month gross revenue is under US$1,000,000, subject to six enforceable boundaries.

| License Clause (Dec 9, 2026 Agreement) | What It Permits | What It Prohibits or Triggers |
|---|---|---|
| **1. Revenue scope (Sec. 1(g), 2(b))** | Commercial use while trailing 12-month gross revenue is **< US$1,000,000**. | Counts **all gross revenue from all sources** (not just model revenue) across you and every **Affiliate** (>50% voting/management control). Individuals count business/freelance revenue (excluding employee wages) plus controlled entities. |
| **2. Employer & client pass-through (Sec. 2(b), 2(c))** | Generating **Outputs** yourself and delivering those images to clients of any size (with no weights, API access, or dedicated deployment). | Operating, hosting, deploying, or fine-tuning the model for an employer or client whose own annual revenue is **≥ $1M**, or routing deployment through a smaller contractor/affiliate to bypass the cap. |
| **3. No Model Services (Sec. 1(i), 2(c)(i))** | End-user UIs inside your own product where users never get weights or programmatic access. | Offering APIs, SDKs, endpoints, model hosting, inference/fine-tuning marketplaces, or white-label resale **at any revenue level**, even under $1M. |
| **4. Output IP & training ban (Sec. 7)** | Ideogram claims no ownership in generated Outputs; you keep incremental rights in your own LoRA/derivatives. | Using Outputs to develop, train, fine-tune, or distill any model, product, or service competitive with Ideogram. |
| **5. Audit & 60-day cliff (Sec. 2(d)–(e))** | Prior compliant Outputs remain commercially usable even after crossing $1M. | Ideogram may request signed written revenue certification once per 12 months (30-day response). Crossing $1M ends commercial rights automatically **60 days** after month-end without a paid license. |
| **6. Safety filters, high-risk bans & termination (Sec. 4, 9; `docs/safety.md`)** | Local testing skips Hive moderation with a warning if keys are unset. | Bans military/surveillance, biometric processing, and high-risk automated decisions; `docs/safety.md` treats serving/redistribution without Hive or equivalent/stronger prompt, reference, and output filters as unsupported. Ideogram may terminate upon notice, and patent litigation against Ideogram terminates the license immediately. |

For individual designers, studios, and sub-$1M startups building internal creative pipelines or UI-only tools, Ideogram 4.6 dev is legally usable without a commercial contract—provided none of their controlled affiliates push combined gross revenue over US$1M and they never expose an API or host dedicated deployments for enterprise clients. Any SaaS inference provider, agency deploying onto a Fortune 500 client's infrastructure, or company above the $1M threshold must negotiate a commercial agreement via `sales@ideogram.ai` or run the hosted API instead.

## References {#references}

1. Ideogram AI, [*ideogram-oss/ideogram4.6* — README, Model Architecture, Pipeline, Inference, Prompting, Safety, and LoRA Training Documentation](https://github.com/ideogram-oss/ideogram4.6), GitHub (Apache-2.0 code), December 9, 2026.
2. Ideogram, Inc., [*Ideogram Non-Commercial Model Agreement* (`LICENSE-IDEOGRAM-4-6-NON-COMMERCIAL`)](https://github.com/ideogram-oss/ideogram4.6/blob/main/model_licenses/LICENSE-IDEOGRAM-4-6-NON-COMMERCIAL), Last Updated December 9, 2026.
3. Ideogram AI, [*ideogram-ai/Ideogram-4.6-dev* (bf16), *-fp8*, and *-nf4* Model Repositories](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev), Hugging Face, December 9, 2026.
4. Ideogram AI, [*ideogram-ai/Ideogram-4.6-dev-Comfy* — ComfyUI Repackaged Weights and Workflows](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy), Hugging Face, December 9, 2026.
5. Rapidata, [*Multi-step Image Edit Leaderboard*](https://www.benchmark.ai/multi-step-image-edit) and Ideogram AI, [*Ideogram 4.6 Model Page*](https://ideogram.ai/models/4.6), December 9, 2026 snapshot.

