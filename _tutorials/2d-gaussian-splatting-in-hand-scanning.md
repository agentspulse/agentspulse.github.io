---
layout: article-sky
article_variant: research-review
lang: en
title: "2D Gaussian Splatting for In-Hand Object Scanning: CamStitch, OA-2DGS, and Benchmarks"
seo_title: "2D Gaussian Splatting for In-Hand Scanning: Benchmarks"
description: "How Castoags pairs CamStitch with occlusion-aware 2D Gaussian Splatting (OA-2DGS) to hit 93.80 F1 in 0.5h vs 12h Color-NeuS and 3D foundation models."
keywords: "2d gaussian splatting, 2d gaussian splatting 2dgs, in hand 3d object scanning from an rgb sequence, 2d gaussian splatting explained, 2d gaussian splatting paper, CamStitch, OA-2DGS, ToysRUs dataset"
tags: [2d-gaussian-splatting, 3d-reconstruction, computer-vision, sfm, colmap, frontier-research]
categories: [frontier-research]
permalink: /tutorials/2d-gaussian-splatting-in-hand-scanning/
thumbnail: "/images/2d-gaussian-splatting-in-hand-scanning/cover.jpg"
og_image: "/images/2d-gaussian-splatting-in-hand-scanning/cover.jpg"
date: 2026-12-04
last_modified_at: 2026-12-04
author_name: "AgentsPulse Editorial Team"
cover_alt: "Castoags pipeline diagram for monocular in-hand object scanning: smartphone RGB video segmented into object, hand, and background masks, followed by Step 1 subsequence SfM, Step 2 camera trajectory stitching, and Step 3 occlusion-aware 2D Gaussian Splatting producing a colored 3D figurine mesh"
cover_width: 1600
cover_height: 436
zoomable_images: true
paper_count: 1
review_eyebrow: "Architecture & benchmark review"
research_scope: "Wu, Kim, and Kong arXiv:2611.33824v1 (Nov 25, 2026, main text and Appendices A–F) · Official project page (diwu96063.github.io/ToysRus) · GitHub release status verified Dec 4, 2026"
scope_note: "We did not run the pipeline ourselves because the authors' public GitHub profile does not yet host the Castoags repository or the 11 GB ToysRUs video archive as of December 4, 2026. All geometric, photometric, and timing numbers are reported by the paper on an Intel Core i7-13700 CPU and single NVIDIA RTX 4090 GPU."
dek: "Reconstructing a colored 3D mesh while fingers constantly turn and block the object breaks standard 2D Gaussian Splatting and COLMAP alike. On the new 40-figurine 4K ToysRUs benchmark, Castoags splits 60 fps smartphone video into 5-frame subsequences, stitches sub-trajectories via Sim(3), and excludes hand pixels from 2DGS opacity loss—reaching 93.80 F1 in 0.5 hours against 81.75 F1 in 12 hours for Color-NeuS and 19.74–35.52 F1 for modern 3D foundation models."
key_takeaways:
  - "Direct COLMAP on masked 4K handheld video hits a triangulation dilemma: dense frames drift from tiny baselines, while sparse frames lose matches under hand occlusion and terminate early."
  - "CamStitch runs parallel COLMAP on subsequences sampled every 5 frames (~2 degrees between frames across two 360-degree turns), aligns sub-trajectories via Umeyama Sim(3), and cuts pose runtime on IHO from 3.25h to 0.44h while dropping ATE from 0.48 m to 0.10 m."
  - "Adding foreground opacity supervision alone to 2D Gaussian Splatting (2DGS) removes background floaters but carves holes under fingers; multiplying both RGB and opacity losses by a per-pixel hand mask W lifts OA-2DGS from 63.99 to 96.31 F1 and cuts Chamfer Distance from 1.86 to 0.63."
  - "On the 40-object ToysRUs benchmark (single RTX 4090), Castoags achieves 93.80 F1, 0.74 CD, and 17.68 dB PSNR in 0.5 hours, outperforming Color-NeuS (81.75 F1, 2.24 CD, 12.0 hours) and 3D foundation models including VGGT, MASt3R-SfM, MapAnything, MAtCha, Dynhor, and ForeHOI (19.74–35.52 F1)."
  - "Key caveats remain: VGGT, MapAnything, and MAtCha were subsampled to 16–32 frames to fit 24 GB VRAM; Castoags still breaks on textureless single-color, transparent, and glossy surfaces; and public code plus the 11 GB dataset have not yet been uploaded to GitHub."
article_toc:
  - id: "in-hand-3d-object-scanning-from-an-rgb-sequence"
    label: "Why COLMAP Drifts on In-Hand Video"
  - id: "camstitch-2d-gaussian-splatting-explained"
    label: "CamStitch Subsequence SfM & Sim(3)"
  - id: "occlusion-aware-2d-gaussian-splatting-2dgs"
    label: "OA-2DGS Occlusion-Aware Loss"
  - id: "benchmarks-2d-gaussian-splatting-paper"
    label: "ToysRUs, IHO & OmniObject3D Benchmarks"
  - id: "toysrus-dataset-material-limits-and-code-status"
    label: "Dataset, Failure Cases & Code Status"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/monocular-4d-reconstruction-dynmf2/"
    title: "Monocular 4D Reconstruction with DynMF2"
    description: "How closed-form SE(3) rigid EM replaces foreground masks and soft blending in monocular 4D Gaussian splatting."
  - url: "/tutorials/3d-scene-editing-scenedesigner3d/"
    title: "3D Scene Editing with SceneDesigner3D"
    description: "Evolutionary program search and geometric verification for 3D indoor scene rearrangement."
  - url: "/tutorials/camera-controlled-video-generation/"
    title: "Camera-Controlled Video Generation"
    description: "How explicit camera trajectories, depth warps, and 3D anchors keep generated video views consistent."
---

**2D Gaussian Splatting** recovers sharp, view-consistent 3D meshes from static multi-view photos, yet applying it to a casual smartphone video of an object turned in your hand breaks at two places: COLMAP camera tracking either drifts on adjacent 60 fps frames or aborts when fingers block keypoints, and vanilla 2DGS turns moving fingers into floating dark clouds or carved holes on the object surface. In [Revisiting Monocular In-Hand Object Scanning](https://arxiv.org/abs/2611.33824) (arXiv:2611.33824, submitted November 25, 2026), Di Wu and Shu Kong (University of Macau) with Jeeeun Kim (Texas A&M University) pair a subsequence Structure-from-Motion stitcher (**CamStitch**) with **Occlusion-Aware 2D Gaussian Splatting (OA-2DGS)** in a pipeline called **Castoags**, alongside a 40-figurine 4K handheld benchmark named **ToysRUs**.

On a single NVIDIA RTX 4090, Castoags reconstructs a complete colored 3D figurine mesh from a 30-second 4K smartphone video in **0.5 hours**, reaching **93.80 F1**, **0.74 Chamfer Distance**, and **17.68 dB PSNR** across ToysRUs. The strongest prior baseline, Color-NeuS (COLMAP plus neural implicit SDF), needs **12.0 hours** per object and scores **81.75 F1** and **2.24 Chamfer Distance**, while six 3D foundation-model baselines (VGGT, MASt3R-SfM, MapAnything, MAtCha, Dynhor, and ForeHOI) land between **19.74 and 35.52 F1**—combining weak generalization to custom figurines with single-GPU frame-count caps.

<img src="/images/2d-gaussian-splatting-in-hand-scanning/cover.jpg" alt="Castoags pipeline diagram for monocular in-hand object scanning: smartphone RGB video segmented into object, hand, and background masks, followed by Step 1 subsequence SfM, Step 2 camera trajectory stitching, and Step 3 occlusion-aware 2D Gaussian Splatting producing a colored 3D figurine mesh" width="1600" height="436" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Castoags end-to-end architecture: hand, object, and background masks guide subsequence COLMAP SfM (Step 1), Sim(3) trajectory stitching (Step 2), and occlusion-aware 2D Gaussian Splatting surface reconstruction (Step 3). Source: [Wu, Kim & Kong, arXiv:2611.33824](https://arxiv.org/html/2611.33824v1) (Figure 4).*

## In-hand 3D object scanning from an RGB sequence: why COLMAP drifts {#in-hand-3d-object-scanning-from-an-rgb-sequence}

In-hand 3D object scanning from an RGB sequence fails in default COLMAP because 60 fps handheld video creates a triangulation-angle trap even after hands and backgrounds are masked out. Dense consecutive frames have baselines too small for reliable depth triangulation, while wider frame strides lose feature tracks whenever fingers move across the object.

Most earlier in-hand scanning systems dodged that trap by assuming a **firm grasp**—the hand and object move rigidly together so hand pose helps track the object—at the cost of permanently hiding whatever patches the fingers cover. Natural **toying** (rolling an object through your fingers so every surface eventually faces the phone camera) exposes 100% of the geometry, but makes the relative motion between hand, object, and background completely non-rigid.

To isolate the object, Wu et al. first segment and track three masks on every frame using an egocentric hand segmentation model and SAM2: foreground object, hand, and background. Even when COLMAP only sees foreground object pixels, tuning its minimum triangulation angle exposes two opposing failure modes:

- **Small minimum angle (dense frames)**: COLMAP registers most of the 1,800–2,000 frames, but tiny inter-frame parallax magnifies depth triangulation noise and causes the camera ring to drift off the true orbit.
- **Large minimum angle (sparse frames)**: Wide baselines stabilize triangulation, yet dynamic hand occlusions reduce surviving 2D matches across distant views, causing COLMAP to terminate early with only a partial arc recovered.

<img src="/images/2d-gaussian-splatting-in-hand-scanning/sfm-baseline-dilemma.jpg" alt="Comparison of two COLMAP Structure-from-Motion failure modes on an in-hand figurine video: panel A shows dense consecutive frames producing large depth errors and trajectory drift; panel B shows sparse long-range frames yielding few feature matches and an incomplete camera sub-trajectory" width="1600" height="295" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*The SfM dilemma on masked in-hand video: (A) dense frames suffer small-baseline depth drift; (B) sparse long-range frames lack enough matches and stop with an incomplete trajectory. Source: [Wu, Kim & Kong, arXiv:2611.33824](https://arxiv.org/html/2611.33824v1) (Figure 3).*

That foreground-mask dependency mirrors a broader split in monocular 3D/4D pipelines: systems like [DynMF2 for monocular 4D reconstruction](/tutorials/monocular-4d-reconstruction-dynmf2/) avoid masks altogether by factoring rigid `SE(3)` motions via expectation-maximization, whereas static-object scanning needs dense per-pixel boundaries so moving fingers never leak into the final mesh. On a full ToysRUs video, running naive COLMAP on unmasked frames stalls for **6.0 hours** and collapses to **1.46 F1** and **6,860 Chamfer Distance**; restricting COLMAP to foreground pixels (`SfM w/ fg`) recovers **95.47 F1**, but still takes **2.0 hours** for pose estimation alone and leaves trajectory gaps.

<p><strong>Testing multimodal baselines alongside custom pipelines.</strong> Re-implementing proxy-based baselines such as Dynhor—where the authors paired GPT-5.2 or GPT-6 with a text-to-3D generator—or automating prompt-driven evaluations across models like GPT-6, Claude, and Gemini often means managing separate API accounts; teams comparing vision-language models in one workflow can route calls through a unified gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=2d-gaussian-splatting-in-hand-scanning" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> as an optional API layer.</p>

## CamStitch + 2D Gaussian Splatting explained: subsequence SfM and Sim(3) stitching {#camstitch-2d-gaussian-splatting-explained}

CamStitch resolves COLMAP's triangulation dilemma by splitting one 60 fps video into interleaved subsequences spaced at a wider angular stride, running COLMAP in parallel on each subsequence, and aligning the resulting sub-trajectories into one global coordinate frame with a `Sim(3)` similarity transform and global bundle adjustment.

The paper formulates two subsequence variants:

1. **Iterative SfM**: Run COLMAP at a strict minimum triangulation angle on all frames, keep the registered sub-trajectory, then rerun SfM repeatedly on the remaining unregistered frames until no more frames register. This avoids setting a stride hyperparameter, but executes sequentially.
2. **Parallel SfM (used in Castoags)**: Partition the full frame set into interleaved subsequences by taking every `k`-th frame (`k = 5` by default). In a 30-second, 60 fps video (1,800 frames) covering two full rotations (`720°`), sampling every 5 frames yields roughly `2°` of angular change between consecutive frames—wide enough for stable triangulation while dense enough to preserve feature overlap.

Because each subsequence runs SfM independently, every sub-trajectory lives in its own arbitrary scale, rotation, and translation frame. Directly matching one frame from subsequence 1 against one frame from subsequence 2 often fails when fingers block shared regions. CamStitch sidesteps sparse pairwise matching by aggregating 2D feature matches across *multiple* inter-subsequence frame pairs and lifting them via each subsequence's existing intra-subsequence 2D-to-3D tracks. That yields a dense pool of co-visible 3D point correspondences `{P_1, P_2}`.

<img src="/images/2d-gaussian-splatting-in-hand-scanning/camstitch-sim3-stitching.jpg" alt="CamStitch Sim(3) trajectory stitching diagram showing two separate COLMAP camera sub-trajectories P1 and P2 linked via inter-subsequence 2D feature matches and intra-subsequence 2D-to-3D correspondences, merged into a single stitched global camera trajectory and point cloud" width="1600" height="360" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*CamStitch aggregates 2D matches across multiple inter-subsequence frames and lifts them through each subsequence's 3D points to solve a Sim(3) transform via Umeyama alignment, merging separate sub-trajectories into a global orbit. Source: [Wu, Kim & Kong, arXiv:2611.33824](https://arxiv.org/html/2611.33824v1) (Figure 5).*

With 3D correspondences in hand, CamStitch uses the Umeyama algorithm to solve for the optimal similarity transform `T = (s, R, t) in Sim(3)` minimizing `sum ||p_1^i - (s R p_2^i + t)||_2^2`. Applying `T` maps the second subsequence's 3D points as `P'_2 = T P_2` and updates its camera extrinsics with the inverse transform `E'_2 = E_2 T^-1` so camera-space observations remain unchanged. After iteratively aligning all sub-trajectories, one final global Bundle Adjustment refines every camera pose and the merged point cloud.

### Sampling interval sensitivity and COLMAP speedups {#camstitch-sampling-interval-speedup}

In Appendix B.1's interval sweep from 1 to 9, CamStitch holds steady accuracy and completeness across intervals **2 through 8**. An interval of **1** falls back into small-baseline drift, while intervals **above 8** drop too many matches and degrade reconstruction. On a ToysRUs test sequence (Table 3), swapping default foreground COLMAP (`SfM w/ fg`) for CamStitch cuts SfM runtime from **2.0 hours to 0.3 hours**, lowers mean reprojection error (`mRE`) from **0.77 px to 0.51 px**, and raises downstream OA-2DGS mesh quality from **95.47 to 97.90 F1** (Chamfer Distance **0.50 to 0.36**).

On the IHO dataset—which provides ground-truth camera poses across four handheld objects (Table 4)—CamStitch cuts pose estimation time by more than 7x while reducing translation and rotation error by nearly 5x:

| Pose Method (IHO, 4 objects) | mRE (px) ↓ | ATE (m) ↓ | RPE_r (°) ↓ | RPE_t (m) ↓ | Time (hours) ↓ |
|---|---:|---:|---:|---:|---:|
| COLMAP SfM w/ fg | 1.11 | 0.48 | 0.45 | 1.80 | 3.25 |
| CamStitch (parallel + Sim(3)) | 0.54 | 0.10 | 0.10 | 1.73 | 0.44 |

*Source: Wu et al., arXiv:2611.33824 Table 4 (averaged across 4 IHO handheld videos on i7-13700 + RTX 4090).*

## Occlusion-aware 2D Gaussian Splatting (2DGS): why opacity masks alone fail {#occlusion-aware-2d-gaussian-splatting-2dgs}

Occlusion-aware **2D Gaussian Splatting** (OA-2DGS) fixes two distinct failure modes of standard 2DGS on handheld video: without opacity supervision, masked backgrounds spawn dark floating splats; with opacity supervision but no hand-exclusion weight, fingers moving across the figurine train 2DGS to erase valid object geometry.

Original [2D Gaussian Splatting](https://arxiv.org/abs/2403.17888) (Huang et al., SIGGRAPH 2024) collapses 3D ellipsoids into oriented 2D planar disks and enforces ray-splat depth and normal consistency, making Marching Cubes mesh extraction far cleaner than volumetric 3DGS on static multi-view captures. When fed masked handheld frames, however, vanilla 2DGS has no explicit signal telling it that background pixels should carry zero opacity. In Wu et al.'s ablation (Table 5), vanilla 2DGS trained on CamStitch poses leaves dense dark floaters around the figurine, scoring only **56.71 F1** and **114.59 Chamfer Distance**.

Adding a foreground target opacity mask `A` (1 on the segmented object, 0 elsewhere) via an `L1` loss `||A_hat - A||_1` clears those background floaters, dropping Chamfer Distance from **114.59 to 1.86**. Yet it introduces a subtler bug: wherever fingers cover the figurine in a frame, the foreground mask `A` marks those pixels as `0`. The optimizer interprets the occluded object patch as empty space and carves dents or dark artifacts straight into the figurine's torso.

OA-2DGS resolves this with a per-pixel hand-exclusion weight `W`—set to `0` on hand pixels and `1` everywhere else (both foreground object and true background)—applied inside both the RGB and opacity terms (`lambda = 0.2`):

```text
L_c = (1 - lambda) * ( || W ⊙ (I_hat - I) ||_1 + || W ⊙ (A_hat - A) ||_1 )
    + lambda * L_D-SSIM( W ⊙ I_hat, W ⊙ I )
```

Because hand-occluded pixels contribute zero gradient to either color or opacity, Gaussians on the figurine only update from frames where that patch is actually visible, while unoccluded background pixels still receive full zero-opacity supervision.

<img src="/images/2d-gaussian-splatting-in-hand-scanning/oa-2dgs-ablation.jpg" alt="OA-2DGS loss ablation across splat mode, Gaussian centers, RGB rendering, and surface mesh: top row vanilla 2DGS shows heavy black floaters; middle row 2DGS with opacity mask A removes floaters but leaves surface artifacts where hands occluded the figurine; bottom row full OA-2DGS with opacity A and hand weight W produces a clean colored mesh" width="1600" height="630" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*OA-2DGS ablation across splat mode, Gaussian centers, RGB rendering, and final surface mesh: vanilla 2DGS leaves dense floaters (top); adding opacity loss A clears floaters but introduces hand-occlusion artifacts marked by the red arrow (middle); adding hand-exclusion weight W recovers a clean surface (bottom). Source: [Wu, Kim & Kong, arXiv:2611.33824](https://arxiv.org/html/2611.33824v1) (Figure 9).*

| OA-2DGS Variant (Fixed CamStitch Poses) | Opacity Mask A | Hand Weight W | Acc. ↑ | Compl. ↑ | F1 ↑ | CD ↓ |
|---|---:|---:|---:|---:|---:|---:|
| Vanilla 2DGS (foreground input) | No | No | 48.95 | 67.39 | 56.71 | 114.59 |
| 2DGS w/ A (opacity loss only) | Yes | No | 88.42 | 90.80 | 63.99 | 1.86 |
| Full OA-2DGS (opacity + hand weight) | Yes | Yes | 96.16 | 96.47 | 96.31 | 0.63 |

*Source: Wu et al., arXiv:2611.33824 Table 5. Note: the paper reports 88.42 Acc., 90.80 Compl., and 63.99 F1 for row 2 as published.*

## 2D Gaussian Splatting paper benchmarks: Castoags vs Color-NeuS and 3D foundation models {#benchmarks-2d-gaussian-splatting-paper}

Across all 40 figurines in ToysRUs (Intel Core i7-13700 + single NVIDIA RTX 4090, unit-scale ICP geometry alignment, albedo rendering for appearance), Castoags leads every geometric and photometric metric in **0.5 hours** per object (the authors also note roughly **20 minutes** per figurine on individual IHO and ToysRUs qualitative examples), outperforming 12-hour implicit SDF reconstruction and six 3D foundation-model pipelines by wide margins.

To keep the comparison fair across methods that do not natively ignore hands, the authors supplied hand- and background-masked frames to every baseline. Three groups of baselines were tested:

1. **Default COLMAP + surface reconstruction**: Classic Delaunay and Screened Poisson meshing, plus Color-NeuS (an implicit SDF optimizer).
2. **3D foundation-model pose + OA-2DGS**: VGGT, MASt3R-SfM, and MapAnything estimate poses and point clouds, followed by the exact same OA-2DGS surface reconstruction step.
3. **Direct 3D foundation / proxy models**: MAtCha (direct mesh output), ForeHOI (feed-forward in-hand mesh predictor), and Dynhor (generative text-to-3D proxy initialization).

| Method | Pipeline Category | Time (h) ↓ | Acc. ↑ | Compl. ↑ | F1 ↑ | CD ↓ | PSNR ↑ | SSIM ↑ | LPIPS ↓ |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Delaunay (CGF'09) | Default COLMAP + mesh | 10.0 | 67.98 | 83.83 | 74.53 | 86.11 | 15.53 | 0.56 | 0.48 |
| Poisson (TOG'13) | Default COLMAP + mesh | 10.0 | 67.40 | 92.64 | 76.76 | 3.29 | 15.25 | 0.52 | 0.53 |
| Color-NeuS (3DV'24) | Default COLMAP + SDF | 12.0 | 82.88 | 80.67 | 81.75 | 2.24 | 14.16 | 0.65 | 0.39 |
| VGGT (CVPR'25)* | 3D FM pose + OA-2DGS | 0.2 | 23.90 | 19.17 | 19.74 | 138.22 | 7.27 | 0.21 | 0.89 |
| MASt3R-SfM (3DV'25) | 3D FM pose + OA-2DGS | 1.0 | 20.42 | 29.85 | 23.06 | 114.85 | 12.44 | 0.58 | 0.54 |
| MapAnything (3DV'26)* | 3D FM pose + OA-2DGS | 0.2 | 36.80 | 40.54 | 35.52 | 97.07 | 10.34 | 0.47 | 0.67 |
| MAtCha (CVPR'25)* | Direct 3D FM mesh | 0.3 | 22.11 | 56.10 | 31.49 | 137.35 | 15.43 | 0.67 | 0.44 |
| Dynhor (CVPR'25)† | LLM + text-to-3D proxy | 9.0 | 28.83 | 28.84 | 28.46 | 45.81 | 6.33 | 0.15 | 0.97 |
| ForeHOI (CVPR'26) | Feed-forward IHOS | 0.1 | 29.58 | 28.34 | 28.51 | 57.14 | 5.67 | 0.09 | 1.00 |
| **Castoags (Ours)** | **CamStitch + OA-2DGS** | **0.5** | **94.23** | **93.39** | **93.80** | **0.74** | **17.68** | **0.75** | **0.29** |

*Source: Wu et al., arXiv:2611.33824 Table 2 (40 figurines, i7-13700 + RTX 4090). \*Due to 24 GB GPU memory limits, VGGT and MapAnything were run on 32 uniformly sampled frames and MAtCha on 16 frames, while MASt3R-SfM, COLMAP baselines, and Castoags processed full videos. †Dynhor's original code and Luma model were unavailable/deprecated; the authors re-implemented its proxy stage with GPT-5.2 (listed as GPT-6 on the project page) plus TRELLIS without the unreleased joint-optimization stage.*

<img src="/images/2d-gaussian-splatting-in-hand-scanning/toysrus-visual-comparison.jpg" alt="Visual surface reconstruction comparison on three ToysRUs figurines (loopy, jessie, stitch) across 11 columns from left to right: ground truth, Delaunay, Poisson, Color-NeuS, VGGT, MASt3R-SfM, MapAnything, MAtCha, Dynhor, ForeHOI, and Castoags" width="1600" height="463" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Qualitative comparison on three ToysRUs figurines (loopy, jessie, stitch). Columns from left to right: ground truth, Delaunay, Poisson, Color-NeuS, VGGT, MASt3R-SfM, MapAnything, MAtCha, Dynhor, ForeHOI, and Castoags. Source: [Wu, Kim & Kong, arXiv:2611.33824](https://arxiv.org/html/2611.33824v1) (Figure 6).*

Two details in that table matter for practitioners deciding between explicit SfM and feed-forward 3D foundation models. First, VGGT, MapAnything, and MAtCha trail by 60+ F1 points for two reasons: dynamic hand occlusions and rapid relative rotation violate the static-scene pose priors these models learned from COLMAP pseudo-labels, and single-GPU VRAM caps forced them down to 16–32 frames instead of ~2,000. Even without that frame cap, **MASt3R-SfM** processes the full video sequentially over 1.0 hour and still stops at **23.06 F1** (**114.85 CD**). Second, generative proxy pipelines (Dynhor and ForeHOI) synthesize generic dolls instead of reproducing the specific figurine in hand—a geometry-grounding gap that also shows up in [3D scene editing with SceneDesigner3D](/tutorials/3d-scene-editing-scenedesigner3d/) and [camera-controlled video generation](/tutorials/camera-controlled-video-generation/).

### Generalization on IHO and OmniObject3D {#iho-and-omniobject3d-generalization}

To verify that Castoags is not overfit to its own 40 figurines, the authors evaluated it on two external benchmarks:

- **IHO (4 real handheld videos)**: Castoags beats Color-NeuS on Chamfer Distance across the dataset while cutting reconstruction time from **~12 hours to ~20 minutes** per object (Figure 7).
- **OmniObject3D (5 objects with synthetic full-orbit camera trajectories, Tables 7–8)**: CamStitch cuts pose ATE from **29.46 m to 3.32 m**, rotation error `RPE_r` from **21.65° to 2.02°**, and pose runtime from **0.43h to 0.16h** compared with `SfM w/ fg`. Downstream, Castoags beats Color-NeuS on every tested object, lowering Chamfer Distance to **0.08–0.45** versus Color-NeuS's **0.27–1.91**. (Because OmniObject3D provides semi-spherical real captures, these 5 trajectories were synthetically rendered without real hand occlusion.)

## ToysRUs 4K dataset, material failure modes, and code availability {#toysrus-dataset-material-limits-and-code-status}

ToysRUs replaces low-resolution robotics grasp benchmarks with **40 customized figurines** recorded in **4K UHD (3840×2160) at 60 fps** on a handheld smartphone (~30 seconds, ~2,000 frames per object, with objects spanning 300–3,000 pixels in frame), paired with turntable multi-view photogrammetry ground-truth meshes built in KIRI Engine.

| Dataset | Target Task | Public? | Handheld Phone? | Frame Res. | Frames / Object | Manipulation | Custom Objects? | #Objects |
|---|---|---|---|---|---|---|---:|---:|
| HOD | IHOS | No | No | 4K | ~1,800 | Firm grasp | Yes | 35 |
| HOPE | 6DoF pose | Yes | No | 1080p | ~300 (sparse) | Toying | No | 28 |
| HO3D | 6DoF pose | Yes | No | 480p | ~1,500 | Firm grasp | No | 10 |
| IHO | IHOS | Yes | No | 1080p | ~2,000 | Toying | No | 4 |
| **ToysRUs** | **IHOS** | **Planned / Listed** | **Yes** | **4K UHD** | **~2,000** | **Toying** | **Yes** | **40** |

*Source: Wu et al., arXiv:2611.33824 Tables 1 & 6. Note: each 4K video exceeds 300 MB (>11 GB total for 40 objects).*

### Where Castoags breaks: textureless, glossy, and transparent materials {#castoags-material-failure-modes}

Because Castoags still relies on COLMAP feature matching inside CamStitch and view-independent diffuse color inside OA-2DGS, three physical object properties reliably break reconstruction (Appendix C, Figure 14):

1. **Single-color, textureless surfaces**: Uniform plastic areas (such as the solid blue back of a figurine) provide almost no distinctive 2D keypoints, starving CamStitch of matches and leaving large holes in the reconstructed shell.
2. **Smooth, glossy surfaces under changing light**: Moving specular highlights shift color across viewpoints as the object rotates in hand; OA-2DGS has no explicit relighting or shadow model, so specular glare smears color and warps surface normals.
3. **Transparent and translucent materials**: Refracted backgrounds and internal reflections violate opaque ray-splat intersections, producing dark distorted geometry.

<img src="/images/2d-gaussian-splatting-in-hand-scanning/failure-cases-materials.jpg" alt="Castoags failure cases on three challenging figurines: top row solid single-color blue back leaves a large mesh hole; middle row glossy painted back suffers specular highlight color distortion; bottom row translucent purple figurine produces dark distorted surfaces" width="1116" height="770" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Castoags failure boundaries: solid single-color backs lack COLMAP features (top), glossy smooth paint creates moving specular highlights (middle), and translucent plastics break opaque 2DGS assumptions (bottom). Source: [Wu, Kim & Kong, arXiv:2611.33824](https://arxiv.org/html/2611.33824v1) (Figure 14).*

### From 2DGS mesh to 3D printing—and current code status {#from-2dgs-mesh-to-3d-printing-and-code-status}

In Appendix F, the authors exported reconstructed meshes to `.stl` and printed figurines on a Bambu Lab multi-color AMS printer (4-color PLA, 0.2 mm layer height, 0.4 mm nozzle, 15% infill, 200–300 mm/s). The test confirmed two practical caveats for anyone hoping for one-click phone-to-printer capture: meshes still require **manual watertight repair** before slicing, and fine overhangs (such as small figurine pigtails) fail at small print scales while multi-color filament swaps generate noticeable purge waste.

Before planning a local reproduction, check release status. Appendix E documents a lightweight stack—**COLMAP 3.13.0.dev0**, **Python 3.8.18**, and **PyTorch 2.0.0**—organized into three Jupyter notebooks (`step1_pose_estimation.ipynb`, `step2_surf_reconstruction.ipynb`, `step3_surf_evaluation.ipynb`) slated for an MIT license, noting that the >11 GB video archive was excluded from the paper supplementary zip. As of **December 4, 2026**, the project page's Code button still links only to the first author's GitHub profile (`github.com/diwu96063`), where no public Castoags or ToysRUs repository has appeared yet. Until the authors upload their repository, both core modifications are straightforward to reproduce inside an existing SAM2 + COLMAP + 2DGS stack (alongside perception pipelines covered in [semantic segmentation distillation](/tutorials/knowledge-distillation-semantic-segmentation/), [LLM-based robot manipulation](/tutorials/llm-based-robot-manipulation/), and [visual foundation model contact benchmarks](/tutorials/visual-foundation-models-force/)): interleave 5-frame COLMAP subsequences with Umeyama `Sim(3)` alignment, and multiply both RGB and opacity 2DGS losses by a binary non-hand mask `W`.

## References {#references}

1. Di Wu, Jeeeun Kim, Shu Kong. *Revisiting Monocular In-Hand Object Scanning: Dataset, Pose Estimation, and Surface Reconstruction*. arXiv:2611.33824, November 25, 2026. [https://arxiv.org/abs/2611.33824](https://arxiv.org/abs/2611.33824)
2. Di Wu, Jeeeun Kim, Shu Kong. *ToysRUs Project Page & Interactive 3D Mesh Comparison*. Visual Intelligence Lab, University of Macau, November 2026. [https://diwu96063.github.io/ToysRus/](https://diwu96063.github.io/ToysRus/)
3. Binbin Huang, Zehao Yu, Anpei Chen, Andreas Geiger, Shenghua Gao. *2D Gaussian Splatting for Geometrically Accurate Radiance Fields*. SIGGRAPH 2024 (arXiv:2403.17888). [https://arxiv.org/abs/2403.17888](https://arxiv.org/abs/2403.17888)
4. *2D Gaussian Splatting Official Reference Implementation*. GitHub (`hbb1/2d-gaussian-splatting`). [https://github.com/hbb1/2d-gaussian-splatting](https://github.com/hbb1/2d-gaussian-splatting)
