---
layout: article-sky
article_variant: research-review
lang: en
title: "Atlas World Model Architecture: 14B RICE Diffusion, Benchmarks, and Rollout Limits"
seo_title: "Atlas World Model Architecture, RICE & 14B Benchmarks"
description: "How World Labs' 14B Atlas world model unifies 3D reconstruction and generation via RICE and teacher forcing, plus Orbia, Mip-NeRF 360, and Atlas-3D limits."
keywords: "atlas world model, world labs atlas, world labs atlas paper, atlas world model paper, world labs atlas api, RICE camera encoding, Atlas-3D"
tags: [world-labs, world-models, 3d-reconstruction, diffusion-transformers, benchmarks]
categories: [frontier-research]
permalink: /tutorials/atlas-world-model-architecture/
thumbnail: "/images/atlas-world-model-architecture/cover.jpg"
og_image: "/images/atlas-world-model-architecture/cover.jpg"
date: 2026-12-10
last_modified_at: 2026-12-10
author_name: "AgentsPulse Editorial Team"
cover_alt: "World Labs Atlas technical report graphic showing a posed camera trajectory of frames sweeping across a street scene beside the paper summary"
cover_width: 1300
cover_height: 682
zoomable_images: true
review_eyebrow: "World model architecture & benchmarks"
research_scope: "World Labs Atlas technical report (arXiv:2612.12474v1, Dec 8, 2026) · World Labs official Atlas paper page & platform pages · World Labs Marble discontinuation notice · Hacker News Q&A with World Labs cofounder Justin Johnson (#49528424)"
scope_note: "Checked December 10, 2026. All benchmark scores and ablation numbers come from World Labs' December 8 technical report (arXiv:2612.12474); weights and code are scheduled for early 2027, so no independent third-party model runs exist yet."
dek: "World Labs—now part of AMD—published the full technical report for its 14B Atlas world model on December 8, 2026, unifying sparse-to-dense 3D reconstruction and world generation inside one block-causal autoregressive diffusion transformer. The paper shows why RICE ray-frame attention and hierarchical rollouts outperform 3DGS, Zip-NeRF, and WorldCrafter-Fast across most benchmarks, and where the design still stops short of real-time interactive simulation."
key_takeaways:
  - "Atlas-14B (13.7B transformer layer parameters) uses a single-stream parallel-layer diffusion transformer with alternating global block-causal and local attention, 8 GQA KV heads, a frozen FLUX.2 VAE, and a frozen Qwen3-4B-FP8 text encoder across a native 128-view (460K-token) 720p context."
  - "Training uses double-sequence teacher forcing instead of diffusion forcing: despite costing 1.89x the FLOPs per sample, FLOP-matched 5B ablations reach lower LPIPS (0.311 vs 0.319) and MIND (5.84 vs 6.83) by keeping prior context blocks clean as at inference."
  - "RICE (Rigid Invariant Camera Encoding) attaches a local SE(3) ray frame to every patch, cutting 5B rotation error to 6.29 degrees vs 9.09 for PRoPE and 9.52 for Raymap while remaining FlashAttention-4 compatible and generalizing zero-shot to barrel and fisheye lenses."
  - "On World Labs' benchmarks, the 8-step distilled 14B model leads Mip-NeRF 360 and DL3DV-140 from 2 to 128 input views (trailing only Zip-NeRF on all-view Mip-NeRF 360 at 0.143 vs 0.135 LPIPS), scores 85.8 overall on Orbia (vs 80.9 for WorldCrafter-Fast), and yields Atlas-3D for state-of-the-art depth and Gaussian splat reconstruction."
  - "Appendix D clarifies a critical operational boundary: the paper's Atlas is not a real-time interactive model. Its 2,048-view stability (0.219 LPIPS) relies on hierarchical rollouts over a pre-specified camera trajectory; sequential sliding-window generation degrades to 0.839 LPIPS, high-FPS clips still flicker, and camera poses must be supplied externally."
article_toc:
  - id: "atlas-world-model-architecture"
    label: "14B Architecture & Teacher Forcing"
  - id: "rice-camera-encoding"
    label: "RICE Camera Encoding & Scale Anchors"
  - id: "world-labs-atlas-benchmarks"
    label: "Benchmarks: NVS, Orbia, Atlas-3D & 4D"
  - id: "atlas-world-model-limits"
    label: "Rollout Drift & Non-Interactive Limits"
  - id: "world-labs-atlas-api"
    label: "API, AMD Open Weights & Marble"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/genie-4-api/"
    title: "Genie 4 API: Pricing, Limits and How to Build a Live World"
    description: "How Google's action-conditioned interactive world model compares on control signals and live sessions."
  - url: "/tutorials/camera-controlled-video-generation/"
    title: "Camera-Controlled Video Generation"
    description: "Comparing camera parameters, depth warps, and anchor-object conditioning across video models."
  - url: "/tutorials/monocular-4d-reconstruction-dynmf2/"
    title: "Monocular 4D Reconstruction with DynMF2"
    description: "Mask-free rigid EM versus 4D Gaussian splatting for dynamic scene reconstruction."
---
World Labs—now operating inside AMD following its September 2026 acquisition agreement—published the full technical report for its 14-billion-parameter **Atlas world model** (*Atlas: Autoregressive View Synthesis from Reconstruction to Generation*, [arXiv:2612.12474](https://arxiv.org/abs/2612.12474)) on December 8, 2026, alongside a commitment to open-source the weights and code in early 2027. World Labs first previewed Atlas in September 2026 and opened its web tools and developer API in November; the new paper exposes the exact backbone, camera geometry, training kernels, and ablation numbers behind the system.

The core engineering bet in the World Labs Atlas paper is that 3D reconstruction and 3D world generation sit at opposite ends of one view-synthesis spectrum. Feed the model 64 to 128 posed photos and it behaves like a high-precision neural reconstructor; feed it one image or a caption and it synthesizes consistent novel views, depth maps, or Gaussian splats. Equally important are the boundaries disclosed in the paper's appendices: as evaluated, Atlas requires pre-specified camera poses, depends on non-sequential hierarchical rollouts to hold geometry steady over thousands of frames, and does not run as a real-time action-conditioned simulator.

## Atlas World Model Architecture: Block-Causal 14B Backbone and Teacher Forcing {#atlas-world-model-architecture}

The Atlas world model architecture is a single-stream, 32-layer parallel diffusion transformer (13.7B transformer layer parameters, marketed as 14B) that generates one posed frame at a time via rectified flow over a native 128-view, 720p (460K-token) context. Alternating global block-causal layers and local within-frame layers let Atlas cache keys and values across views while keeping attention compute tractable.

| Component | Atlas-5B (Ablations) | Atlas-14B (Production) | Design Role |
|---|---|---|---|
| Transformer layers (L) | 28 (14 global / 14 local) | 32 (16 global / 16 local) | Alternating global block-causal and local within-block attention |
| Hidden width (d) / SwiGLU (3d) | 4,096 / 12,288 | 6,144 / 18,432 | Parallel attention + SwiGLU layer (GPT-J / PaLM style) |
| Query heads / GQA KV heads | 32 / 8 (4:1) | 48 / 8 (6:1) | 8 KV heads cut global KV-cache footprint by 6× in 14B |
| Transformer layer parameters | 5.40B (193M / layer) | 13.7B (428M / layer) | Shared adaLN-single saves ~113M params/layer vs standard DiT |
| Image encoder | Frozen FLUX.2 VAE | Frozen FLUX.2 VAE | H/16 × W/16 × 128 latents (3,600 tokens per 720×1280 view) |
| Text encoder | Frozen Qwen3-4B-FP8 | Frozen Qwen3-4B-FP8 | Layer 35 of 36, up to 1,024 tokens (2,560 channels) |
| Native context / training pack | Variable (256p–720p) | 128 views @ 1280×720 (460K tokens) | Double-sequence teacher forcing reaches 921,600 tokens in Phase 3 |
| Attention head split (128 dims) | 108 RoPE + 20 RICE | 108 RoPE + 20 RICE | 28 time + 40 row + 40 col RoPE; 5×4 RICE ray-frame channels |

Every input modality—caption text, scale anchors, clean reference views (`t = 0`), noisy target views, and posed depth maps in Atlas-3D—enters the same token stream. Because only the 16 global layers attend across blocks, local layers represent just 12.6% of forward FLOPs at 460K tokens and require no KV caching. Once a target frame finishes denoising, Atlas runs a single clean pass (`t = 0`) and appends its post-QK-norm, post-RoPE/RICE keys and values to the global cache for all subsequent frames.

<img src="/images/atlas-world-model-architecture/attention-masks.webp" alt="Comparison of Atlas inference KV-cache mask, diffusion forcing noisy-context training mask, and Atlas double-sequence teacher forcing clean-context mask" width="1400" height="469" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Block-causal attention masks across inference, diffusion forcing, and double-sequence teacher forcing. Source: World Labs Atlas technical report (Figure 3).*

### Teacher Forcing vs Diffusion Forcing FLOPs and KV-Cache Trade-Offs

Most autoregressive video models train with diffusion forcing, where every target block is noised independently and attends to noisy prior blocks. That introduces a train-test mismatch because at inference every prior block in the KV cache is already clean. World Labs resolves this with double-sequence teacher forcing: every output block except the last appears twice during training (a clean copy and a noisy copy), and each noisy target attends strictly to clean prior blocks.

| Training Recipe (5B, 130K FLOP-Matched Steps) | Inference Order | Sample Cost vs TF | Mean LPIPS (↓) | Mean MIND (↓) | Supports KV Cache |
|---|---|---|---|---|---|
| Bidirectional (upper bound) | Joint denoising | 1.71× cheaper | **0.280** | 5.51 | No |
| Bidirectional → Teacher Forcing (2-stage) | Bit-reversal | Mixed | 0.298 | **5.47** | Yes |
| Double-sequence Teacher Forcing (Atlas) | Bit-reversal | 1.00× (baseline) | 0.311 | 5.84 | Yes |
| Diffusion Forcing | Bit-reversal | 1.89× cheaper | 0.319 | 6.83 | Yes |

*Source: World Labs (arXiv:2612.12474, Tables 5 & H3), 5B undistilled ablations averaged across 2, 4, 8, and 16 input views on Mip-NeRF 360 and DL3DV at 256×256.*

Doubling the training sequence raises per-sample compute to 1.89× diffusion forcing (457 vs 242 TFLOPs on the Phase 1 mix), so World Labs matched total run compute to within 0.4% by giving cheaper methods larger effective batches. Even at equal FLOPs, teacher forcing beats diffusion forcing on every dataset average. A fully bidirectional model still holds the LPIPS ceiling (0.280), confirming the fundamental tax of causal generation: Atlas gives up a small slice of joint-denoising fidelity in exchange for KV caching and arbitrary rollout length.

After Phase 3 pretraining, World Labs distills the 50-step CFG teacher into an 8-step student using self-gradient forcing (SGF) with distribution-matching distillation, a causal critic, baked classifier-free guidance (scale 2.5), and a lightweight adversarial head (λ<sub>adv</sub> = 0.003). On a single warmed-up NVIDIA B200 GPU at 2 sampling steps on the Garden demo scene, the official blog reports 0.57 s/view for the distilled model versus 1.2 s/view (and visibly blurry output) before distillation. World Labs does not publish wall-clock latency for the full 8-step, 128-view 720p setting; cofounder Justin Johnson noted on Hacker News that throughput varies sharply with step count, context length, and device count, pointing toward semi-interactive iteration followed by offline bake-out.

### B200 Training System: MXFP8, Ulysses, and Range-Based Attention

Although World Labs is now part of AMD, Appendix C documents that Atlas-14B was trained on NVIDIA B200 GPUs using BF16 attention paired with custom CUTLASS MXFP8 block-scaled GEMMs for linear layers and weight gradients. On 1,024-GPU Phase 2b tests, MXFP8 ran 1.6× to 1.8× faster than cuBLAS BF16, lifted MFU from 35% to 45%, trimmed peak memory from 141 to 136 GiB alongside SwiGLU recomputation, and stayed within 0.2% of BF16 training loss.

In Phase 3, each 921,600-token training pack spans 24 GPUs via HSDP with Ulysses sequence parallelism, reaching 47% MFU (relative to B200 BF16 peak) at 145 GiB/GPU by checkpointing only the low-FLOP local layers and overlapping Ulysses all-to-all communication with the parallel SwiGLU branch (up to 5% step-time reduction). Extending FlashAttention-4 kernels to consume merged block ranges directly shrunk the 128-view mask table from 114 GiB to 2.6 GiB.

<p><strong>Orchestrating prompts and multimodal APIs.</strong> Atlas relies on vision-language captioners during training and a frozen text encoder at inference, so teams prototyping spatial pipelines still pair 3D models with frontier LLMs such as Claude, GPT, and Gemini for scene scripting, prompt expansion, or automated grading. If you want one API billing layer across those models instead of managing separate vendor accounts, a shared gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=atlas-world-model-architecture" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> is an option.</p>

## RICE Camera Encoding: SE(3)-Invariant Ray Attention and Scale Anchors {#rice-camera-encoding}

RICE (Rigid Invariant Camera Encoding) attaches a local SE(3) ray coordinate frame <em>T<sub>i</sub></em> to each individual image patch instead of a whole-camera projection matrix, transforming queries by <em>T<sub>i</sub></em><sup>−1</sup> and keys by <em>T<sub>j</sub></em><sup>⊤</sup> so attention logits depend solely on relative ray geometry <em>T<sub>i</sub></em><sup>−1</sup><em>T<sub>j</sub></em>. This keeps attention strictly invariant to global coordinate shifts, generalizes to barrel and fisheye lenses, and runs on unmodified FlashAttention-4 kernels.

Inside each 128-channel attention head, Atlas allocates 108 channels to rotary position embeddings (28 for wall-clock time in seconds, 40 for centered row coordinates, and 40 for centered column coordinates—a partial-axis split reminiscent of how modern [RoPE variants](/tutorials/rotary-position-embedding/) budget frequency bands) and reserves 20 channels (five 4×4 matrix blocks) for RICE. Centering row and column indices on the image midpoint lets one trained network run across unseen resolutions and aspect ratios. For unposed training images or camera-dropped classifier-free guidance, RICE multiplies keys by the reflection matrix <em>S</em> = diag(1, 1, 1, −1) (det <em>S</em> = −1); because no rigid camera transform in SE(3) has negative determinant, missing cameras stay mathematically distinct from a static camera.

<img src="/images/atlas-world-model-architecture/rice-camera-encoding.webp" alt="RICE camera encoding diagram showing SE(3)-invariant local ray frames Ti and Tj on two camera views observing a dog and resulting cross-view attention peak" width="1400" height="778" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*RICE per-patch ray frames and cross-view attention between cameras 90 degrees apart: moving all cameras rigidly changes T<sub>i</sub> and T<sub>j</sub> without changing T<sub>i</sub><sup>−1</sup>T<sub>j</sub>. Source: World Labs Atlas technical report (Figure 5).*

### RICE vs PRoPE, Raymap, and MeRoPE on Non-Pinhole Lenses

Existing [camera-controlled video generation](/tutorials/camera-controlled-video-generation/) methods generally pick between two compromises: global raymaps (CAT3D, SEVA) encode coordinates in an arbitrary world frame and degrade outside training trajectories, while per-view relative transforms (GTA, PRoPE) lock the model to pinhole projection matrices. Query-dependent ray encodings like MeRoPE avoid pinhole assumptions, yet re-encode keys per query—preventing standard KV caching and making naive training 11× slower than RICE (2.5× slower even with a custom fused kernel).

| Camera Encoding (5B, 4 Input / 28 Output Views) | FA4 Compatible | Rotation Error (° ↓) | Translation Error (↓) | Mean LPIPS (↓) | Hard Lens LPIPS (Barrel/Fisheye ↓) |
|---|---|---|---|---|---|
| **RICE (full, with v-transform)** | Yes | **6.29** | **0.0125** | **0.391** | **0.336** |
| RICE (no v-transform — used in 14B) | Yes | 6.43 | 0.0169 | 0.418 | 0.374 |
| MeRoPE | No (2.5–11× slower) | 10.6 | 0.0159 | 0.406 | 0.353 |
| PRoPE | Yes | 9.09 | 0.0219 | 0.416 | 0.370 |
| UCPE | Yes | 11.5 | 0.0220 | 0.425 | 0.341 |
| Plücker Raymap | Yes | 11.6 | 0.0274 | 0.463 | 0.433 |
| Raymap | Yes | 9.52 | 0.0259 | 0.470 | 0.435 |

*Source: World Labs (arXiv:2612.12474, Tables 6 & H2). Pinhole metrics average RE10K, DL3DV, and Mip-NeRF 360 against VGGT-Ω oracle poses; Hard Lens column tests zero-shot transfer from 256×256 pinhole training to barrel distortion (k<sub>1</sub> = −0.25) and fisheye lenses.*

One notable production compromise appears in Table 6: transforming value vectors alongside queries and keys (`v-transform`) gives RICE its sharpest 5B scores (0.391 LPIPS), yet World Labs omits `v-transform` in the 14B model to reduce system complexity. Without `v-transform`, rotation error rises barely 0.14 degrees (6.43°), still beating every rival encoding by more than 2.6 degrees. Because RICE unprojects each patch directly to a viewing ray, Atlas also trains natively on Kannala–Brandt and Brown–Conrady camera calibrations instead of undistorting videos to pinhole crops.

### Scale Anchors for Single-View Depth Ambiguity

A single photograph fixes geometry only up to an unknown global scale factor: moving a camera "0.5 units forward" means nothing without knowing whether the room is 2 meters or 20 meters deep. Atlas solves this with optional **scale anchor** tokens that attach a pixel's ray frame and log z-depth embedding directly into the input sequence.

During training, World Labs randomly rescales every scene's camera centers and anchor depths by a shared factor between 0.125× and 8× (log<sub>2</sub> λ ∈ [−3, 3]). In 5B evaluations with 1 input view, adding scale anchors cuts translation error by 4.0× on DL3DV (1.00 to 0.247) and 2.6× on Mip-NeRF 360 (0.303 to 0.115), while cutting log-scale error by 11.6× on DL3DV (0.788 to 0.0682) and 2.9× on Mip-NeRF 360 (0.193 to 0.0663). With 4 input views, anchors make almost no difference (0.147 to 0.146 LPIPS on DL3DV) because multiple posed views triangulate scene scale automatically.

## World Labs Atlas Benchmarks: Mip-NeRF 360, Orbia, Atlas-3D, and 4D Scenes {#world-labs-atlas-benchmarks}

Across four benchmark suites in the December 8 technical report, the 8-step distilled 14B Atlas model outperforms dedicated single-scene optimizers, feedforward regressors, and prior diffusion models across nearly every view-count regime—from 2-view sparse generation to 128-view dense reconstruction, 7-dataset depth estimation, and 4D dynamic view synthesis. Every number below is vendor-reported from arXiv:2612.12474; methodological caveats and losses are listed alongside each table.

### Sparse-to-Dense Reconstruction vs 3DGS, Zip-NeRF, and GenRec

Novel view synthesis has historically split into two camps: single-scene optimization (3DGS, Mip-Splatting, Zip-NeRF) excels when given dozens or hundreds of views but collapses with 2 to 8 views, whereas prior generative models (SEVA, RoGe, GenRec) shine on sparse inputs and actually degrade once input counts pass 8 to 32 views. Atlas improves monotonically across the entire curve from 2 to 128 views.

<img src="/images/atlas-world-model-architecture/reconstruction-lpips.webp" alt="Mip-NeRF 360 mean LPIPS curve from 2 to 128 input views comparing Atlas against SSO methods Zip-NeRF and Mip-Splatting, regression baselines, and diffusion models GenRec and RoGe" width="1400" height="497" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Mean VGG LPIPS on Mip-NeRF 360 (9 scenes, lower is better) from 2 to 128 input views: GenRec and RoGe worsen past 8–32 views, whereas Atlas tracks downward across the full range. Source: World Labs Atlas technical report (Figure 7).*

| Method (Category) | Mip-NeRF 360: 2v | Mip-NeRF 360: 8v | Mip-NeRF 360: 128v | Mip-NeRF 360: All | DL3DV-140: 2v | DL3DV-140: 128v | DL3DV-140: All |
|---|---|---|---|---|---|---|---|
| **Atlas 14B (8-step)** | **0.437** | **0.284** | **0.149** | 0.143 | **0.355** | **0.114** | **0.127** |
| Zip-NeRF (SSO) | 0.693 | 0.620 | 0.218 | **0.135** | 0.636 | 0.147 | 0.139 |
| Mip-Splatting (SSO) | 0.704 | 0.614 | 0.162 | 0.145 | 0.663 | 0.162 | 0.146 |
| 3DGS-MCMC (SSO) | 0.703 | 0.615 | 0.182 | 0.148 | 0.647 | 0.155 | 0.144 |
| GenRec (Diffusion) | 0.469 | 0.427 | 0.499 | 0.399 | 0.471 | 0.398 | 0.337 |
| SEVA (Diffusion) | 0.554 | 0.478 | 0.426 | 0.330 | 0.496 | 0.251 | 0.221 |
| LaCT (Regression) | 0.695 | 0.518 | 0.326 | 0.274 | 0.608 | 0.182 | 0.157 |

*Source: World Labs (arXiv:2612.12474, Table E6). Metric is mean VGG LPIPS (↓). In the "All" column, SSO methods optimize over every training image while finite-context models receive the 64 most covisible input views per test camera.*

Two caveats matter when interpreting Table E6. First, Zip-NeRF still beats Atlas on all-view Mip-NeRF 360 (0.135 vs 0.143 LPIPS) because single-scene optimization ingests every training image without a 64-view selection cap. Second, World Labs centers on LPIPS rather than PSNR; on pixel-wise PSNR (Tables E7–E8), regression models lead at 2 views by predicting smooth averages (LagerNVS 16.8 vs Atlas 15.5 on Mip-NeRF 360), and Zip-NeRF leads at all views (29.6 vs Atlas 27.0).

### Orbia World Generation vs WorldCrafter-Fast, Genie 3, and Seedance 2.5

On the 720-case Orbia benchmark (480 short 357-frame clips and 240 long 961-frame clips at 1280×720, 16 fps, where the camera leaves a single input image and loops back to it), Atlas runs a single 16-keyframe hierarchical rollout grounded by 16 MoGe-2 depth scale anchors. It takes the top overall score at 85.8—4.9 points ahead of WorldCrafter-Fast (80.9) and 19.1 points ahead of Google's Genie 3 leaderboard entry (66.7).

| Model (Control Type) | Cam Ctrl (↑) | Vis Qual (↑) | Input Pres (↑) | Content Pers (↑) | 3D Cons (↑) | Temp Stab (↑) | Overall (↑) |
|---|---|---|---|---|---|---|---|
| **Atlas 14B (Camera)** | **93.3** | 77.0 | **83.6** | **90.9** | 75.3 | **91.1** | **85.8** |
| WorldCrafter-Fast (Camera) | 85.8 | 73.3 | 78.2 | 84.8 | 74.7 | 86.8 | 80.9 |
| SolarWM-H3 (Camera) | 80.1 | 74.7 | 69.5 | 70.3 | 72.7 | 84.1 | 76.8 |
| Lyra2 (Camera) | 81.6 | 71.3 | 68.9 | 70.2 | 65.4 | 82.3 | 75.1 |
| GEN3C (Camera) | 75.5 | 67.5 | 75.5 | 68.6 | 64.2 | 78.9 | 72.4 |
| Seedance 2.5* (Text) | 43.2 | 77.0 | 72.8 | 67.7 | 72.5 | 80.4 | 67.4 |
| Genie 3* (Action) | 55.3 | 74.4 | 61.0 | 54.4 | 61.3 | 83.2 | 66.7 |
| Cosmos3-Super (Text) | 27.9 | **79.0** | 66.2 | 69.6 | **79.2** | 79.3 | 64.1 |

*Source: World Labs (arXiv:2612.12474, Tables 1 & F1). Models marked \* had no public videos, so their scores come from the public Orbia leaderboard before World Labs' estimated-intrinsics evaluator patch.*

Read the sub-scores carefully alongside Appendix F's disclosures:

- **Evaluator re-scoring gap:** World Labs spotted an intrinsics mismatch in Orbia's 3D Consistency scorer and patched it for Atlas and 24 open-video baselines (raising those baselines' 3D Consistency by 2.0 to 5.1 points and overall scores by up to 0.7 points, or 1.2 for EVOKE). Because five closed-video models—including Genie 3, Kling 3.0, and [Seedance 2.5](/tutorials/seedance-2-5-api/)—could not be re-scored, their 3D Consistency numbers in Table 1 are likely underestimated by a few points.
- **Visual Quality vs camera motion:** Six of eight text-conditioned video generators (including Cosmos3-Super at 79.0 and MiniMax-H3 at 78.1) outscore Atlas (77.0) on Visual Quality. Those models barely move the camera (Camera Control 23.7 to 43.2), which also inflates 3D Consistency—as Appendix F demonstrates with a static-image baseline that beats every model on Visual Quality and 3D Consistency simply by repeating frame 1.
- **Architectural apples-to-oranges vs Genie:** On Hacker News, World Labs cofounder Justin Johnson drew the sharpest line between Atlas and Google's Genie family (which has since expanded to the [Genie 4 API](/tutorials/genie-4-api/)): Genie takes raw WASD/keyboard actions and emits only pixels in real time, whereas Atlas takes explicit 3D camera poses—giving tighter trajectory control and optional 3D geometry output, at the cost of offline path planning.

### Atlas-3D Depth and Gaussian Splatting vs Pixel Synthesis

Post-training the 14B Atlas checkpoint on posed depth maps yields **Atlas-3D**, which regresses pixel-space log-depth (no VAE, preserving sparse sensor masks) in a single forward pass and predicts per-pixel 3D Gaussian splats refined by an 84K-parameter convolutional head. Across seven depth benchmarks (DTU, ETH3D, KITTI, NRGBD, 7-Scenes, Tanks and Temples, and ScanNet), Atlas-3D achieves the lowest average absolute relative error (AbsRel × 10<sup>−3</sup>) in both posed and unposed settings—and 5B ablations confirm that text-to-image + novel-view-synthesis pretraining cuts 5-dataset depth AbsRel from 0.136 (from scratch) to 0.0877 (T2I only) to 0.0630 (T2I+NVS), with KITTI as the one dataset where T2I edges out T2I+NVS.

| Metric & Regime | Atlas-3D | Next Best Baseline | Other Key Baselines |
|---|---|---|---|
| **Depth AbsRel ×10⁻³ (7 datasets, GT pose ↓)** | **25.5** | π³X: 29.1 | DA3: 39.8 · MapAnything: 47.3 |
| **Depth AbsRel ×10⁻³ (7 datasets, unposed ↓)** | **33.8** (VGGT-Ω poses) | π³: 35.7 (π⁴: 34.3 on blog, within noise) | VGGT-Ω 1B: 38.2 |
| **Gaussian Splats LPIPS (6 datasets, 4/8/16v avg ↓)** | **0.293** (**0.284** w/ 2× densification) | InfiniSplat v2: 0.321 | SplatAnything: 0.338 · WorldMirror 2.0: 0.354 |
| **Direct Atlas View Synthesis (no Gaussians ↓)** | **0.188** (DISTS 0.0599) | — | Explicit splats trade 0.105 LPIPS for fast engine rendering |

*Source: World Labs (arXiv:2612.12474, Tables 2 & 3). View densification generates one additional RGB view per input view before predicting splats.*

That final row is the single most practical takeaway for 3D pipeline engineers: explicit [Gaussian splatting](/tutorials/2d-gaussian-splatting-in-hand-scanning/) makes scenes fast to rasterize inside Blender, Unity, or Unreal, yet rendering from Atlas-3D's predicted splats degrades novel-view LPIPS from 0.188 to 0.284–0.293 compared with querying Atlas for pixels directly. World Labs also tests depth-to-views generation on 50 scenes where Atlas-3D beats four depth-to-video baselines, while candidly noting that Atlas generated those 50 scenes and Atlas-3D predicted their depth, which may favor it.

### 4D Dynamic Scenes: Cam×Time, NVDynScene, DyCheck, and AnyViewBench

Encoding wall-clock timestamps via RoPE independently of RICE camera poses lets the same Atlas weights handle moving scenes—freezing time for bullet-time orbits, reversing time, or re-rendering a video from new cameras. World Labs splits four dynamic benchmarks by pixel covisibility (the fraction of target pixels observed in at least one input frame) and compares against explicit 4D reconstructors, geometry-warping video models, and direct camera-conditioned models, echoing the trade-offs seen in [monocular 4D reconstruction](/tutorials/monocular-4d-reconstruction-dynmf2/).

| Dynamic Benchmark (Mean Covisibility) | Primary Metric (↓) | Atlas 14B | Best 4D Recon Baseline | Best Warp / Direct Baseline |
|---|---|---|---|---|
| Cam×Time (92.8% — reconstruction) | VGG LPIPS | **0.189** | MoVieS: 0.256 | SpaceTimePilot: 0.272 · Vista4D: 0.290 |
| NVDynScene (90.7% — reconstruction) | VGG LPIPS | **0.236** | Shape of Motion: 0.406 | Holo4D: 0.507 · ReDirector: 0.541 |
| DyCheck (69.9% — generation) | MIND | **16.2** | MoVieS: 92.5 | Vista4D: 25.4 · Holo4D: 26.3 |
| AnyViewBench zero-shot (28.2% — generation) | MIND | **36.4** | MoVieS: 295 | Vista4D: 36.8 · Holo4D: 45.1 |

*Source: World Labs (arXiv:2612.12474, Table 4). High-covisibility datasets score reconstruction fidelity with VGG LPIPS; low-covisibility datasets score generative plausibility with MIND.*

On high-covisibility dynamic scenes, Atlas beats even per-video optimization methods like Shape of Motion by a wide margin (0.236 vs 0.406 LPIPS on NVDynScene). On the extreme 28.2%-covisibility AnyViewBench split, however, the margin over Vista4D narrows to 0.4 MIND points (36.4 vs 36.8).

## Atlas World Model Limits: Non-Interactive Rollouts, Drift, and Pose Inputs {#atlas-world-model-limits}

The December 8 paper states explicitly in Appendix D that Atlas, as presented, is not an interactive world model: it generates views for camera poses supplied in advance and does not study real-time response to online actions. Four architectural constraints govern where Atlas fits today and where it breaks.

### Hierarchical Rollouts vs Sequential Sliding-Window Drift

Because RICE and block-causal attention decouple generation order from temporal order, Atlas can render thousands of consistent views beyond its 128-view context window using **hierarchical rollouts**: first generate and KV-cache sparse keyframes spanning the full camera path, then synthesize intermediate segments in parallel conditioned on the inputs, all keyframes, and prior frames in that segment.

<img src="/images/atlas-world-model-architecture/rollout-orders.webp" alt="Atlas rollout order diagram comparing Sequential, Bit-reversal, and Hierarchical keyframe-first rendering across seven views A through G" width="1400" height="1211" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Sequential, bit-reversal, and hierarchical rollout orders over the same seven camera poses: hierarchical caching holds the peak context to 4 views instead of 6 and enables parallel segment rendering. Source: World Labs Atlas technical report (Figure 4).*

The catch shows up immediately in Figure 9's long-rollout stress test across 20 DL3DV-140 scenes (8 input views densified to 2,048 output views):

- **Hierarchical rollout:** LPIPS stays tightly anchored at **0.219** across 2,048 generated views.
- **Sequential sliding-window rollout:** Dropping older frames from the cache causes compounding [long-video autoregressive drift](/tutorials/long-video-generation/), pushing LPIPS to **0.839**—more than double SEVA's **0.402**.

Streaming, user-steered exploration requires sequential generation because future camera poses are unknown in advance. World Labs notes that self-gradient forcing distillation reduces drift but does not eliminate it, so anyone expecting real-time keyboard-driven exploration from the paper's 14B checkpoint will hit this wall unless a separate keyframe-memory or interactive distillation layer (such as World Labs' separate Frameboy demo) sits on top.

### High-FPS Flicker, External Pose Dependency, and Unverified Physics

Three further constraints appear directly in Section 5 and community scrutiny:

1. **High-FPS temporal flicker:** Atlas uses a per-frame image autoencoder (FLUX.2 VAE) instead of a spatiotemporal video VAE. The authors observe frame-to-frame flicker in high-frame-rate video generations and attribute it to that image-VAE choice.
2. **External camera pose requirement:** Unlike pose-free 3D foundation models such as VGGT-Ω or π³, Atlas takes camera poses as input and cannot estimate them. Unposed footage must first pass through SfM or a pose predictor; pairing Atlas-3D with VGGT-Ω poses raises 7-dataset depth AbsRel from 25.5 to 33.8 (essentially tied with π⁴'s 34.3 within noise).
3. **Visual fidelity vs closed-loop physics:** While World Labs positions Atlas for robotics and simulation, the December 8 paper evaluates visual view synthesis, depth, and splats—not contact dynamics, object mass, or closed-loop policy evaluation. Teams building embodied simulators still need to verify physical rollouts separately, much like the failure-mode gaps analyzed in [robot world model evaluations](/tutorials/robot-world-model-simulated-failures/).

## World Labs Atlas API, AMD Open Weights, and Marble Migration {#world-labs-atlas-api}

Developers can access Atlas today through World Labs' hosted web apps (Viewfinder, Chisel, Splats to Mesh, Relight) and Developer API (`docs.atlas.worldlabs.ai`, including Blender integration), while open weights and inference code for the 14B model are scheduled for early 2027 under AMD. World Labs is simultaneously retiring its earlier Marble product and Marble API on January 8, 2027, with Marble API credit purchases ending December 8, 2026.

For engineering teams deciding what to build now versus wait for early 2027:

- **Use the hosted Atlas API today** if your workflow fits pre-planned camera paths, sparse-view scene reconstruction, graybox-to-render look development (Chisel / depth-to-views), or rapid Gaussian splat / mesh export for VFX and architecture—and keep direct view synthesis in mind when visual fidelity matters more than real-time rasterization.
- **Wait for the early-2027 open-weights release** before committing self-hosted GPU budgets: World Labs has not yet published the model license, VRAM floors for 8-step 14B inference, or ROCm optimization benchmarks on AMD Instinct hardware (the technical report's training and timing numbers were measured on NVIDIA B200 GPUs).
- **Keep interactive or physics-critical workloads separate** until streaming drift, high-FPS flicker, and action-conditioned control are benchmarked independently—areas we continue tracking across spatial and frontier model reviews on the [AgentsPulse research index](/).

## References {#references}

1. Atlas Team, World Labs (Keunhong Park, Justin Johnson, Ben Mildenhall, Li Fei-Fei, et al.), [*Atlas: Autoregressive View Synthesis from Reconstruction to Generation*](https://arxiv.org/abs/2612.12474), arXiv:2612.12474v1, December 8, 2026.
2. World Labs, [*Atlas: Autoregressive View Synthesis from Reconstruction to Generation (Official Research Post)*](https://worldlabs.ai/blog/atlas-paper), December 8, 2026.
3. World Labs, [*Atlas Platform & Developer Tools*](https://worldlabs.ai/atlas), accessed December 10, 2026.
4. World Labs Documentation, [*Marble & World API Discontinuation Notice*](https://docs.worldlabs.ai/api/pricing), accessed December 10, 2026.
5. Justin Johnson (`jcjohns`), [*World Labs Cofounder Q&A on Atlas vs Genie 3 and Inference Trade-Offs*](https://news.ycombinator.com/item?id=49528424), Hacker News, September 2026.


