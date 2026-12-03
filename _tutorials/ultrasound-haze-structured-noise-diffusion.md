---
layout: article-sky
article_variant: research-review
lang: en
title: "Ultrasound Haze Removal with Structured Noise Diffusion: Architecture, Benchmarks, and Video Limits"
seo_title: "Ultrasound Haze Removal: Structured Noise Diffusion Guide"
description: "How structured noise diffusion removes ultrasound haze in echocardiography, DehazingEcho2025 and zero-shot NUH benchmarks, ablations, and video TWE limits."
keywords: "ultrasound haze, structured noise diffusion, dehazing ultrasound, dehazing ultrasound using diffusion models, removing structured noise with diffusion models"
tags: [ultrasound-haze, diffusion-models, medical-imaging, echocardiography, computer-vision]
categories: [frontier-research]
permalink: /tutorials/ultrasound-haze-structured-noise-diffusion/
thumbnail: "/images/ultrasound-haze-structured-noise-diffusion/cover.png"
og_image: "/images/ultrasound-haze-structured-noise-diffusion/cover.png"
date: 2026-12-03
last_modified_at: 2026-12-03
author_name: "AgentsPulse Editorial Team"
cover_alt: "Comparison between conventional isotropic pixel-level Gaussian diffusion and fan-constrained structured noise diffusion for ultrasound haze removal in echocardiography"
cover_width: 1417
cover_height: 709
zoomable_images: true
review_eyebrow: "Medical imaging & diffusion architecture review"
research_scope: "Luo et al., Structured Noise Diffusion for Echocardiography Haze Removal (arXiv:2611.33860v1, November 25, 2026), DehazingEcho2025 MICCAI 2025 Challenge specifications, Stevens et al. (IEEE TMI 2024, arXiv:2307.11204), and Choi et al. EchoNet-Quality (ICCV 2025 Workshop, arXiv:2505.00043)"
scope_note: "We did not retrain the model or run clinical inference ourselves—no public code repository is linked in the v1 preprint. All quantitative tables, ablations, and temporal warping error tests come from arXiv:2611.33860v1."
dek: "Standard DDPM diffusion collapses to 0.188 tissue edge preservation on echocardiography dehazing because isotropic white noise clashes with fan-shaped near-field clutter. A November 2026 NUS framework replaces global noise with localized 2D Gaussian blobs and a dual-head anchor U-Net, reaching 0.715 gCNR on DehazingEcho2025 and generalizing zero-shot to two Singapore clinical cohorts—while exposing a statistically significant temporal warping trade-off on post-infarction echo videos."
key_takeaways:
  - "Ultrasound haze in transthoracic echocardiography is localized, anisotropic, and concentrated in the near-field due to shallow-tissue reverberation and multipath reflections—unlike uniform atmospheric fog or pixel-independent white noise."
  - "Luo et al. (NUS, November 25, 2026) replace global isotropic noise with a fan-masked sequence of single localized 2D Gaussian blobs (T = 500, sigma = 5) and train a dual-head U-Net to predict a softmax anchor probability map plus scale parameters, eliminating the center bias of direct coordinate regression."
  - "On DehazingEcho2025, structured noise diffusion reaches the highest mean gCNR (0.715 +/- 0.090) among 8 methods while keeping tissue edge preservation at 0.979 (second only to RCOT at 0.997) and FID at 96.69 (second only to EchoNet-Quality at 94.68)."
  - "Without retraining or fine-tuning, the model keeps the highest mean gCNR on two National University Hospital Singapore cohorts: 0.701 on NUH-HCM (122 frames) and 0.785 on NUH-MI (735 frames), and raises downstream ventricular septum U-Net Dice from 0.805 to 0.844."
  - "Three constraints govern deployment: frame-by-frame dehazing significantly increases Temporal Warping Error on NUH-MI echo videos (p_adj < 0.01), Gaussian blobs approximate haze appearance rather than acoustic wave physics, and the v1 preprint includes no public code release."
article_toc:
  - id: "ultrasound-haze-causes-and-standard-diffusion-failure"
    label: "Ultrasound Haze & DDPM Failure"
  - id: "structured-noise-diffusion-architecture"
    label: "Structured Noise Diffusion Design"
  - id: "dehazing-ultrasound-benchmarks-dehazingecho2025"
    label: "DehazingEcho2025 Benchmarks"
  - id: "removing-structured-noise-with-diffusion-models-ablations"
    label: "Ablations & Anchor Behavior"
  - id: "dehazing-ultrasound-using-diffusion-models-approaches"
    label: "B-Mode vs RF Diffusion Routes"
  - id: "zero-shot-clinical-cohorts-and-video-limits"
    label: "Clinical Generalization & Video TWE"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/cardiac-ct-scan-ai/"
    title: "Cardiac CT Scan AI: CaRi-Heart NICE HTG788 & Comparison"
    description: "How clinical cardiac imaging AI moves from benchmark AUC gains to real NHS workflow boundaries."
  - url: "/tutorials/knowledge-distillation-semantic-segmentation/"
    title: "Knowledge Distillation for Semantic Segmentation (CIRKDV2)"
    description: "Structured spatial priors and boundary preservation in dense pixel-level segmentation models."
  - url: "/tutorials/generative-video-compression-llmvc/"
    title: "Generative Video Compression with LLMVC"
    description: "Where frame-level generative restoration meets temporal consistency limits across video sequences."
---

Standard denoising diffusion probabilistic models (DDPM) lose nearly all tissue boundary sharpness when applied to **ultrasound haze** in cardiac imaging, dropping to a tissue edge preservation index (β/EPI) of `0.188` on the DehazingEcho2025 benchmark. The failure comes straight from a geometry mismatch: clinical echocardiography haze is localized, depth-dependent clutter concentrated inside a fan-shaped acoustic sector, whereas standard diffusion corrupts every pixel independently across the entire square frame. On November 25, 2026, researchers at the National University of Singapore (NUS), Shanghai Jiao Tong University, and the National University Heart Centre Singapore proposed a [structure-informed diffusion framework (arXiv:2611.33860)](https://arxiv.org/abs/2611.33860) that replaces pixel-wise white noise with fan-constrained 2D Gaussian components and a dual-head probabilistic anchor U-Net.

Across eight compared methods on DehazingEcho2025, the model reaches the highest mean generalized contrast-to-noise ratio (`gCNR = 0.715 ± 0.090`) while holding tissue edge preservation at `0.979 ± 0.016` and improving downstream ventricular septum segmentation Dice from `0.805` to `0.844`. Evaluated zero-shot on two internal Singapore hospital cohorts—hypertrophic cardiomyopathy (`NUH-HCM`) and post-myocardial infarction (`NUH-MI`)—it stays first in gCNR on both. The same external video test also surfaces the sharpest deployment boundary: dehazing frames independently significantly raises Temporal Warping Error (`p_adj < 0.01`) on `NUH-MI` cineloops, showing that clearer still frames can introduce interframe flicker where cardiac walls move abnormally.

<img src="/images/ultrasound-haze-structured-noise-diffusion/cover.png" alt="Comparison between conventional isotropic pixel-level Gaussian diffusion (top) and fan-constrained structured noise diffusion (bottom) for ultrasound haze removal" width="1417" height="709" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Conventional isotropic diffusion perturbs every pixel into uniform noise across the whole canvas; structured noise diffusion accumulates localized anisotropic 2D Gaussian blobs strictly inside the valid ultrasound fan. Source: [Luo et al., arXiv:2611.33860v1](https://arxiv.org/html/2611.33860v1) (Fig. 2).*

## Ultrasound haze causes and why standard diffusion fails {#ultrasound-haze-causes-and-standard-diffusion-failure}

**Ultrasound haze** is spatially structured acoustic clutter caused by strong reverberation and multipath reflections at shallow tissue interfaces—skin, subcutaneous fat, intercostal muscle, and the probe-skin contact zone—before depth-dependent attenuation dampens the echoes. Unlike atmospheric fog in outdoor photography, echo haze clusters heavily in the near-field apex close to the transducer while leaving deeper far-field chambers relatively clear.

<img src="/images/ultrasound-haze-structured-noise-diffusion/near-field-haze-residual.png" alt="Ultrasound near-field versus far-field acoustic geometry (a) and three raw echocardiography images above their extracted noise residuals concentrated near the transducer apex (b)" width="842" height="417" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Near-field dominance of ultrasound haze: subtracting denoised outputs from raw four-chamber echo frames exposes dense clutter residuals concentrated in the shallow apical zone (arrows). Source: [Luo et al., arXiv:2611.33860v1](https://arxiv.org/html/2611.33860v1) (Fig. 1).*

That physical profile breaks three families of restoration models for distinct reasons:

- **Patch-statistical filters (BM3D, non-local means):** Assume stationary noise statistics across similar patches. On localized near-field clutter, BM3D alters myocardial texture and injects block artifacts (`β/EPI = 0.396`, `FID = 285.86` on DehazingEcho2025).
- **Unpaired image-to-image translation (CycleGAN, CycleDiff):** Map degraded images toward a clean image distribution without modeling where clutter sits, which smooths fine ventricular borders or alters local wall appearance (`CycleDiff β/EPI = 0.257`).
- **Standard isotropic diffusion (DDPM):** Adds globally uniform, pixel-independent Gaussian noise across the full square frame, including black corners outside the ultrasound sector and clean far-field tissue. The reverse denoiser either under-models severe near-field haze or blurs clean anatomical boundaries (`DDPM gCNR = 0.650`, `β/EPI = 0.188`, `FID = 268.15`).

The same gap between generic image restoration and domain-calibrated clinical modeling shows up across other medical imaging pipelines, as we saw in our breakdown of [cardiac CT scan AI under NICE HTG788](/tutorials/cardiac-ct-scan-ai/) and [topaz-style photo enhancement filter order](/tutorials/topaz-photo-enhancement/). When the artifact follows sensor geometry, matching the degradation prior matters more than scaling a generic denoiser.

## Structured noise diffusion architecture: fan mask, forward blobs, and dual-head U-Net {#structured-noise-diffusion-architecture}

**Structured noise diffusion** reformulates echo dehazing as iterative modeling and subtraction of localized, fan-constrained 2D Gaussian haze components rather than dense pixel-wise white noise. At each forward step, one Gaussian blob is placed inside a binary ultrasound sector mask; during reverse restoration, a dual-head U-Net predicts a positional probability map and scale parameters to reconstruct and peel away the clutter step by step.

<img src="/images/ultrasound-haze-structured-noise-diffusion/structured-noise-diffusion-framework.png" alt="Architecture of the structure-informed diffusion model showing the binary fan-shaped mask M, forward localized Gaussian blob accumulation, and reverse U-Net with convolutional probability-map head and linear scale head" width="1002" height="572" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Forward structured corruption inside fan mask `M` and reverse restoration via a dual-head U-Net predicting a softmax anchor probability map (`L_map`) and Gaussian scale parameters (`L_sigma`). Source: [Luo et al., arXiv:2611.33860v1](https://arxiv.org/html/2611.33860v1) (Fig. 3).*

### Forward process: fan-masked mixture of localized Gaussians

First, the authors define a binary fan mask `M` tuned to the valid ultrasound sector so black corner regions never receive noise. At every diffusion timestep `t` in `1..T`, the forward process samples one anchor point `c_t = (i_t, j_t)` uniformly from valid pixels satisfying `M(i, j) = 1` and depth bound `j <= ℓ * L` (where `L` is image height and `ℓ` in `[0, 1]` sets the top proportion of the frame), plus a covariance scale parameter `σ_t` drawn from a predefined scale set.

It then generates one localized 2D Gaussian component `h_t ~ N_2(μ_t(c_t), Σ_t(σ_t)) ⊙ M` and accumulates it onto the image using a cosine noise schedule `α_t`, gated by a binary support mask `H` that equals `1` only where `h_t` is non-zero:

```text
x_tilde_t = sqrt(alpha_t) * x_{t-1} + sqrt(1 - alpha_t) * h_t
x_t       = H ⊙ x_tilde_t + (1 - H) ⊙ x_{t-1}
```

Accumulated across `T = 500` steps, the total haze distribution approximates a multi-blob Gaussian mixture strictly inside the echo sector. Unlike standard diffusion—whose terminal state `x_T` is pure static across the full rectangle—this forward process ends in an image filled with spatially correlated clutter inside the fan while keeping corners black.

### Reverse process: softmax anchor probability map to prevent center bias

During reverse denoising, directly regressing the `(x, y)` coordinates of anchor `c_t` suffers from **center bias**: to hedge empirical regression loss across varying haze positions, a regressor pulls predictions toward the middle of the image. Instead, Luo et al. attach two decoder heads to a U-Net backbone (base channel width `64`, channel multipliers `[1, 2, 4, 8]` across four resolution stages, `4` residual blocks per stage):

1. **Convolutional probability-map head (`Φ_prob`):** Outputs a 2D spatial activation map passed through softmax to form `P_t` (`H × W`). At inference, the anchor coordinate is extracted via `(μ̂_x, μ̂_y) = argmax P_t(i, j)`. During training, `L_map = E[||h_t - P_t||^2]` lets the network represent multi-modal spatial uncertainty rather than collapsing to an average coordinate.
2. **Linear scale head:** Regresses the Gaussian spread parameter `σ̂_t` under MSE loss `L_sigma = ||σ̂_t - σ_t||^2`.

To prevent either objective from dominating optimization without tuning a fixed scalar weight `λ`, the authors dynamically rescale gradients from the larger loss term to match the smaller one using the detached ratio between them. From `(μ̂_t, σ̂_t)`, the model reconstructs `ĥ_t`, runs a **deterministic** DDPM mean update (omitting the random noise injection term for reproducibility), and masks the update with `Ĥ` so pixels outside the active clutter region remain untouched.

All training ran on a single **NVIDIA RTX 4090 (24 GB)** using Adam with gradient clipping, batch size `4`, `100` epochs, initial learning rate `5e-5`, grayscale inputs, and random flipping. The paper does not report total training wall-clock time or per-frame 500-step inference latency.

<p><strong>Evaluating vision and medical AI architectures side by side.</strong> Specialist restoration models like structured noise diffusion run locally on a single 24 GB GPU, while research teams building automated literature triage, radiology report synthesis, or multimodal evaluation harnesses around imaging pipelines often route frontier LLM calls through a single gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=ultrasound-haze-structured-noise-diffusion"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> rather than juggling separate API accounts.</p>

## Dehazing ultrasound benchmarks on DehazingEcho2025: 8 methods compared {#dehazing-ultrasound-benchmarks-dehazingecho2025}

On the **DehazingEcho2025** benchmark (MICCAI 2025), structured noise diffusion leads all eight compared methods in **gCNR (`0.715 ± 0.090`)**, while ranking second in tissue edge preservation (`β/EPI = 0.979 ± 0.016`) and feature fidelity (`FID = 96.69`).

The dataset—organized by Fudan University and VINNO Technology—supplies `4,500` four-chamber echo images from `75` easy-to-image patients (split `9:1` between training and validation/test for clean images) plus `2,400` images from `40` difficult-to-image patients, with `237` masked noisy images used for evaluation. Each mask marks two regions: **Region A** (haze-affected apical left ventricle chamber) and **Region B** (ventricular septum wall). Three metrics track the core tension of clinical dehazing: **gCNR ↑** measures histogram separation between chamber and wall (higher means cleaner contrast), **β/EPI ↑** measures whether tissue edges inside Region B survive intact, and **FID ↓** measures Inception feature distance to the clean reference set.

| Method | Category | gCNR ↑ | β/EPI ↑ | FID ↓ | Main Trade-off Observed |
|---|---|---|---|---|---|
| **BM3D** | Patch statistical filter | 0.637 ± 0.130 | 0.396 ± 0.111 | 285.86 | Block artifacts; misses extended haze |
| **CycleGAN** | Unpaired GAN translation | 0.651 ± 0.111 | 0.794 ± 0.038 | 97.49 | Smooths myocardial texture and wall borders |
| **DDPM** | Isotropic pixel diffusion | 0.650 ± 0.147 | 0.188 ± 0.116 | 268.15 | Severe edge loss; residual diffuse haze |
| **RCOT** | Structure-preserving optimal transport | 0.679 ± 0.110 | **0.997 ± 0.003** | 100.74 | Highest edge preservation, but leaves intracavitary haze |
| **CycleDiff** | Unpaired diffusion translation | 0.675 ± 0.150 | 0.257 ± 0.077 | 147.72 | Weak boundary fidelity (`0.257` β/EPI) |
| **FrDiff** | Frequency-domain diffusion | 0.689 ± 0.144 | 0.871 ± 0.033 | 101.91 | Second-highest gCNR, lower edge retention |
| **EchoNet-Quality** | B-mode generative noise simulator | 0.681 ± 0.128 | 0.948 ± 0.035 | **94.68** | Best FID, lower chamber-wall contrast than structured diffusion |
| **Structured Noise Diffusion (Ours)** | Fan-masked Gaussian diffusion | **0.715 ± 0.090** | 0.979 ± 0.016 | 96.69 | Top gCNR with balanced edge preservation (#2) and FID (#2) |

*Source: Author-reported evaluation on DehazingEcho2025 (237 masked noisy test frames) in [Luo et al., arXiv:2611.33860v1](https://arxiv.org/html/2611.33860v1) (Table II).*

No single method wins all three columns, and the split explains why single-metric ultrasound leaderboards mislead. **RCOT** tops tissue edge preservation (`0.997`), yet its `0.679` gCNR lags by `0.036` because leaving residual haze inside the chamber trivially preserves input edges. **EchoNet-Quality** posts the lowest FID (`94.68`), indicating close statistical match to clean images overall, but scores lower on both contrast separation (`0.681`) and edge preservation (`0.948`).

<img src="/images/ultrasound-haze-structured-noise-diffusion/dehazingecho2025-comparison.png" alt="Visual comparison of eight ultrasound dehazing methods on three DehazingEcho2025 echocardiography cases with zoomed apical boxes and per-image gCNR scores" width="1757" height="1159" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Qualitative comparison across three DehazingEcho2025 patients (click to enlarge). Yellow and cyan arrows mark chamber interiors and septal borders where structured noise diffusion clears apical clutter without eroding myocardial texture; per-image gCNR reaches 0.776, 0.785, and 0.702 across the three shown cases. Source: [Luo et al., arXiv:2611.33860v1](https://arxiv.org/html/2611.33860v1) (Fig. 5).*

To test whether cleaner contrast helps downstream perception, the authors ran a U-Net ventricular septum segmentation model before and after dehazing (Table V). Dehazing with EchoNet-Quality lifted Dice from `0.805 ± 0.134` (raw) to `0.824 ± 0.103` and IoU from `0.688 ± 0.135` to `0.713 ± 0.112`. Structured noise diffusion pushed Dice to **`0.844 ± 0.091`** (`+0.039`) and IoU to **`0.746 ± 0.102`** (`+0.058`)—a pattern consistent with other boundary-sensitive pixel tasks we reviewed in [knowledge distillation for semantic segmentation](/tutorials/knowledge-distillation-semantic-segmentation/). The authors describe these gains as modest and note that segmentation was tested on the ventricular septum only, not on full ejection fraction quantification or clinician diagnosis.

## Removing structured noise with diffusion models: ablations and anchor behavior {#removing-structured-noise-with-diffusion-models-ablations}

Three ablation results in **removing structured noise with diffusion models** contradict common intuition: dropping Gaussian parameterization collapses gCNR from `0.715` to `0.244`, restricting noise anchors to the near-field hurts performance relative to full-fan sampling (`ℓ = 1.0`), and adding more than one Gaussian blob per timestep degrades FID monotonically from `96.69` to `156.55`.

| Ablation Variant (DehazingEcho2025) | Setting Tested | gCNR ↑ | β/EPI ↑ | FID ↓ | Takeaway |
|---|---|---|---|---|---|
| **Full model (baseline)** | Gaussian param + Fan mask + `ℓ=1.0`, `Num=1`, `T=500`, `σ=5` | **0.715 ± 0.090** | 0.979 ± 0.016 | **96.69** | Balanced optimum |
| **w/o Gaussian parameterization** | Dense pixel-wise noise prediction | 0.244 ± 0.047 | 0.424 ± 0.058 | 280.96 | Catastrophic collapse across all metrics |
| **w/o Fan mask** | Anchors unconstrained by sector mask `M` | 0.681 ± 0.106 | **0.991 ± 0.006** | 100.41 | Worse contrast (`-0.034`) & FID; slightly higher EPI |
| **Near-field only (`ℓ = 0.3`)** | Top 30% of image height only | 0.660 ± 0.090 | 0.979 ± 0.019 | 105.54 | Under-models deeper/variable haze |
| **Upper half (`ℓ = 0.5`)** | Top 50% of image height | 0.659 ± 0.084 | 0.988 ± 0.009 | 107.59 | Similar contrast deficit |
| **Near-full (`ℓ = 0.9`)** | Top 90% of image height | 0.693 ± 0.092 | 0.992 ± 0.007 | 98.49 | Approaches full-sector optimum |
| **2 blobs per step (`Num = 2`)** | Two Gaussians sampled & predicted per step | 0.708 ± 0.116 | 0.970 ± 0.020 | 108.08 | FID rises `+11.39` |
| **5 blobs per step (`Num = 5`)** | Five Gaussians per step | 0.692 ± 0.164 | 0.931 ± 0.082 | 156.55 | Sharp FID & edge degradation |

*Source: Tables I, III, and IV in [Luo et al., arXiv:2611.33860v1](https://arxiv.org/html/2611.33860v1).*

### Why full-sector sampling (`ℓ = 1.0`) and single blobs (`Num = 1`) win

Two design choices carry practical lessons for anyone adapting structured diffusion to other sensor modalities:

1. **Parameterization does the heavy lifting:** Replacing the compact `(anchor, scale)` prediction with a dense pixel-level noise map crashes gCNR to `0.244` and sends FID to `280.96`. Constraining the decoder to output a low-dimensional spatially coherent blob stops the network from erasing real anatomical speckle.
2. **Accumulate complexity over timesteps, not inside one step:** Even though echo haze concentrates near the transducer, clamping anchors to the top 30%–50% (`ℓ = 0.3–0.5`) prevents the model from cleaning mid-field and lateral clutter, costing `0.055` gCNR. Likewise, forcing the network to localize 2–5 simultaneous blobs in one pass makes reverse estimation noisier; sampling **1 blob per step over 500 steps** builds rich spatial mixtures while keeping each reverse step tractable. For step/scale tuning, `T = 500, σ = 5` beat both `σ = 4` (`gCNR = 0.683`, `FID = 104.88`) and `T = 600, σ = 6` (`gCNR = 0.714`, `β/EPI = 0.969`, `FID = 112.24`).

<img src="/images/ultrasound-haze-structured-noise-diffusion/reverse-anchor-evolution.png" alt="Spatial trajectory of predicted anchor coordinates across reverse diffusion steps 1 to 30 versus steps 471 to 500 on three hazy echocardiography scans" width="864" height="742" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Predicted anchor evolution during reverse restoration: in early steps (1–30), anchors cluster inside the dashed near-field haze zones; in late steps (471–500), anchors disperse across the ultrasound fan and tissue boundaries for fine cleanup rather than collapsing to the image center. Source: [Luo et al., arXiv:2611.33860v1](https://arxiv.org/html/2611.33860v1) (Fig. 7).*

## Dehazing ultrasound using diffusion models: B-mode structured noise vs RF posterior sampling {#dehazing-ultrasound-using-diffusion-models-approaches}

Three distinct architectures now compete for **dehazing ultrasound using diffusion models**, separated by whether they operate on raw radio-frequency (RF) signals or clinical B-mode images and whether they learn an explicit clutter model:

| Approach | Representative Work | Input Domain | How Haze Is Modeled | Practical Strength & Constraint |
|---|---|---|---|---|
| **RF Joint Posterior Sampling** | Stevens et al., *IEEE TMI 2024* ([arXiv:2307.11204](https://arxiv.org/abs/2307.11204)) | Pre-log-compression RF ultrasound data | Two separate unsupervised diffusion priors (clean signal + haze) combined via joint posterior sampling | Closer to acoustic signal physics and weakly reflected tissue; requires raw RF access unavailable in standard PACS B-mode exports |
| **B-Mode Generative Noise Simulation** | Choi et al., *EchoNet-Quality*, ICCV 2025 Workshop ([arXiv:2505.00043](https://arxiv.org/abs/2505.00043)) | Clinical B-mode echo images | Deep generative model synthesizes paired clean/noisy training data for a downstream denoiser | Scales directly to hospital B-mode archives with public weights and low FID (`94.68`), but lower gCNR (`0.681`) on DehazingEcho2025 |
| **B-Mode Structured Noise Diffusion** | Luo et al., NUS, Nov 2026 ([arXiv:2611.33860](https://arxiv.org/abs/2611.33860)) | Clinical B-mode echo images (fan-masked) | Forward accumulation of localized 2D Gaussian blobs inside fan mask `M`; dual-head U-Net predicts anchor map + scale | Runs on standard B-mode images with highest gCNR across 3 cohorts (`0.715`, `0.701`, `0.785`), but Gaussian blobs approximate appearance rather than wave physics and no code is released yet |

For hospital AI teams working off DICOM/B-mode archives without vendor RF tap access, B-mode structured diffusion and synthetic-pair models like EchoNet-Quality are the only directly deployable routes today. Where raw RF beamformer streams are accessible—such as scanner-integrated research systems—physics-aligned RF posterior sampling avoids the information loss introduced by log compression.

## Ultrasound haze removal on clinical cohorts and echo video limits {#zero-shot-clinical-cohorts-and-video-limits}

Tested zero-shot (zero retraining or fine-tuning) on two clinical cohorts from National University Hospital (NUH) Singapore, structured noise diffusion retains the highest mean gCNR on both **`NUH-HCM` (`0.701 ± 0.148`, 122 noisy frames)** and **`NUH-MI` (`0.785 ± 0.100`, 735 noisy frames)**, while revealing a statistically significant drop in video frame-to-frame stability on post-infarction sequences.

To build the external evaluation sets, the authors trained a noisy-frame classifier on DehazingEcho2025, froze it, and filtered apical four-chamber (A4C) frames from NUH hypertrophic cardiomyopathy (`NUH-HCM`) and post-myocardial infarction (`NUH-MI`) studies.

| External Cohort (Zero-Shot, NUH Singapore) | Method | gCNR ↑ | β/EPI ↑ | FID ↓ |
|---|---|---|---|---|
| **NUH-HCM** (122 frames, manual masks) | DDPM | 0.465 ± 0.144 | 0.100 ± 0.073 | 348.95 |
| | RCOT | 0.660 ± 0.156 | **0.997 ± 0.003** | 118.94 |
| | EchoNet-Quality | 0.691 ± 0.195 | 0.943 ± 0.019 | 159.50 |
| | **Structured Noise Diffusion (Ours)** | **0.701 ± 0.148** | 0.993 ± 0.010 | **112.74** |
| **NUH-MI** (735 frames, pretrained seg masks) | DDPM | 0.687 ± 0.141 | 0.123 ± 0.106 | 367.89 |
| | RCOT | 0.782 ± 0.100 | **0.999 ± 0.001** | **49.70** |
| | EchoNet-Quality | 0.775 ± 0.108 | 0.950 ± 0.023 | 64.68 |
| | **Structured Noise Diffusion (Ours)** | **0.785 ± 0.100** | **0.999 ± 0.002** | 50.18 |

*Source: Selected key baselines from Table VI in [Luo et al., arXiv:2611.33860v1](https://arxiv.org/html/2611.33860v1). Full table also evaluates BM3D, CycleGAN, CycleDiff, and FrDiff; all four trail Ours on gCNR across both cohorts.*

Four concrete boundaries separate these numbers from clinical readiness:

1. **Interframe flicker on echo videos (TWE):** Cardiologists read echocardiography as moving cineloops rather than static stills. When Luo et al. ran single-frame dehazing independently across `NUH-HCM` and `NUH-MI` videos and measured **Temporal Warping Error (TWE)** using identical optical flow estimated on raw inputs (two-sided paired tests with Benjamini–Hochberg correction), TWE increased on both cohorts—**statistically significantly on `NUH-MI` (`p_adj < 0.01`)** and nonsignificantly on `NUH-HCM` (`p_adj = 0.125`). The authors attribute the post-MI gap to regional wall-motion abnormalities amplifying sensitivity to frame-by-frame intensity shifts. As seen in [generative video compression](/tutorials/generative-video-compression-llmvc/) and [long video generation](/tutorials/long-video-generation/), frame-independent restoration needs explicit temporal conditioning before moving into real-time video review.
2. **Appearance approximation vs acoustic physics:** Localized 2D Gaussian blobs capture the spatial look of near-field haze, but do not model wave propagation, depth-dependent attenuation, or tissue-specific scattering.
3. **Single-center external data and asymmetric masks:** Both external cohorts came from one hospital (NUH Singapore) and used different mask protocols—manual left-ventricle/myocardium masks on `NUH-HCM` versus DehazingEcho2025-pretrained segmentation masks on `NUH-MI`—so raw metrics cannot be compared directly across cohorts.
4. **No public code or inference-speed benchmark yet:** The v1 preprint links no GitHub repository and omits wall-clock runtime for its 500-step deterministic reverse pass, leaving real-time bedside feasibility (typically 30+ fps on clinical scanners) unmeasured. Similar verification gaps between benchmark wins and hospital workflows also define [healthcare computer-use agent evaluations](/tutorials/chatgpt-for-healthcare-computer-use/).

For medical-imaging engineers designing diffusion denoisers today, the reusable architectural takeaway is clear: replace global white noise with geometry-masked, low-dimensional structured corruption (`1` component per step across the full valid sensor sector) and predict spatial anchors through a softmax probability map rather than direct coordinate regression—then add temporal consistency constraints before shipping on ultrasound cineloops.

## References {#references}

1. Zike Luo, Hao Li, Mengxiao Wang, Qingya Li, Ching-Hui Sia, and Lei Li, *Structured Noise Diffusion for Echocardiography Haze Removal*, arXiv:2611.33860v1 (November 25, 2026), [https://arxiv.org/abs/2611.33860](https://arxiv.org/abs/2611.33860) and [HTML version](https://arxiv.org/html/2611.33860v1).
2. DehazingEcho2025 Challenge (MICCAI 2025, Fudan University & VINNO Technology), *Dehazing Echocardiography Challenge 2025*, [https://dehazingecho2025.grand-challenge.org/](https://dehazingecho2025.grand-challenge.org/).
3. Tristan S. W. Stevens, Faik C. Meral, Jason Yu, Iason Z. Apostolakis, Jean-Luc Robert, and Ruud J. G. van Sloun, *Dehazing Ultrasound Using Diffusion Models*, IEEE Transactions on Medical Imaging 43(10):3546–3558 (2024; arXiv:2307.11204v3, March 16, 2025), [https://arxiv.org/abs/2307.11204](https://arxiv.org/abs/2307.11204).
4. David Choi, Milos Vukadinovic, Bryan He, Christina Binder, Yuki Sahashi, and David Ouyang, *EchoNet-Quality: Denoising Echocardiograms via Deep Generative Modeling of Ultrasound Noise*, ICCV 2025 Workshop CVAMD (arXiv:2505.00043v3, July 16, 2025), [https://arxiv.org/abs/2505.00043](https://arxiv.org/abs/2505.00043).
