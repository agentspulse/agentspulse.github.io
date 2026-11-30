---
layout: article-sky
article_variant: research-review
lang: en
title: "Camera-Controlled Video Generation: Camera Parameters vs Depth Warps vs AnyCam's Anchor Object"
seo_title: "Camera-Controlled Video Generation: AnyCam vs GEN3C"
description: "Camera-controlled video generation compared: why camera parameters and depth warps fail on orbits, and how AnyCam's anchor object fixes it on benchmarks."
keywords: "camera controlled video generation, camera control video diffusion, anycam, anycam-ar, wan ai video generation, object-centric camera control"
tags: [ai-video, video-generation, camera-control, diffusion-models, research]
categories: [frontier-research]
permalink: /tutorials/camera-controlled-video-generation/
thumbnail: "/images/camera-controlled-video-generation/cover.jpg"
og_image: "/images/camera-controlled-video-generation/cover.jpg"
date: 2026-11-30
last_modified_at: 2026-11-30
author_name: "AgentsPulse Editorial Team"
cover_alt: "AnyCam Figure 1: a source video of two people ordering at a food truck in the middle; on the right the user picks the truck as anchor object A with a green camera trajectory orbiting it, and the top row shows the generated video turning to the truck's front; on the left the chalkboard menu sign is anchor object B with a red trajectory, and the bottom row shows the camera moving in until the menu fills the frame while the people keep moving as in the source"
cover_width: 1600
cover_height: 658
zoomable_images: true
review_eyebrow: "AI video research"
research_scope: "The AnyCam preprint (arXiv 2611.34944v1, November 25, 2026) including its appendix, the AnyCam project page, and the Google results page for \"camera controlled video generation\", all read November 30, 2026"
scope_note: "AnyCam is a five-day-old preprint. Its project page lists code as coming soon, and no weights are public. All benchmark numbers are the authors' own runs of their method and of the baselines' official code; we found no independent reproduction or community discussion yet. Figures are from the AnyCam paper and project page."
dek: "Most camera-controlled video generators can pan, tilt and zoom, but break when the camera has to travel around an object. A new preprint from UC Merced, Adobe Research and the University of Pennsylvania argues the problem is how the camera is described to the model, and replaces camera numbers with a rendered 3D copy of one object in the scene. Here is how the three families of camera conditioning compare, what AnyCam's benchmarks show, and what its streaming version costs per frame."
key_takeaways:
  - "Camera-controlled video generation usually describes the camera either as numbers (extrinsics or Plücker rays) or as a warped point cloud or depth map; the first is scale-ambiguous in monocular video and the second is empty on the side of an object the input never saw."
  - "AnyCam reconstructs one object in the scene with SAM 3D, renders it along the target path and feeds that rendering to a fine-tuned Wan2.2 5B video model, so the anchor's size fixes the scale and its full 3D shape covers unseen sides."
  - "On the authors' CO3D test, AnyCam's anchor IoU is 0.814, more than double every video-generation baseline (best 0.386); on DAVIS its translation error is 0.028 against 0.046 for the next best, though GEN3C and ReDirector have lower rotation error."
  - "AnyCam-AR, the distilled streaming version, runs 4 denoising steps per chunk at 3.6 FPS on one RTX PRO 6000 Blackwell Max-Q GPU, or 11.2 FPS pipelined over four, with the first chunk after about 2.5 seconds."
  - "Small or rotationally symmetric anchors give weak rotation control, open landscapes have no usable anchor, and the code is not released yet."
article_toc:
  - id: "object-centric-camera-control"
    label: "Why Orbits Fail"
  - id: "camera-representations-compared"
    label: "Three Camera Representations"
  - id: "anycam-architecture"
    label: "AnyCam Architecture"
  - id: "anycam-ar-streaming"
    label: "AnyCam-AR Streaming"
  - id: "camera-control-benchmark"
    label: "Benchmark Results"
  - id: "long-video-camera-control"
    label: "Long Video Control"
  - id: "anycam-anchor-object"
    label: "Choosing an Anchor"
  - id: "anycam-availability"
    label: "Availability"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/long-video-generation/"
    title: "Long Video Generation"
    description: "Why video models stall at a few seconds, and how DeltaRAE's tokenizer reaches a minute."
  - url: "/tutorials/genie-4-api/"
    title: "Genie 4 API"
    description: "Google's interactive world model, steered with movement and camera keys."
  - url: "/tutorials/physical-agents-world-action-models/"
    title: "World Action Models"
    description: "Why physical agents need video-predicting world models alongside VLA policies."
---
Camera-controlled video generation handles pans, tilts and zooms well, but asking a model to walk the camera around an object is where most methods break: the subject tears apart, slides out of frame or dissolves into noise. AnyCam, a preprint posted to arXiv on November 25, 2026 by Weijie Lyu, Zhixin Shu, Yuntian Ke and Ming-Hsuan Yang of UC Merced, Adobe Research and the University of Pennsylvania, traces the failure to how the camera is described to the model. It replaces camera numbers with a rendered 3D copy of one object in the scene, and its streaming version, AnyCam-AR, re-renders an incoming video along a new camera path at 3.6 frames per second on a single GPU.

The change matters most for object-centric shots. On the authors' CO3D video-to-video test, where the target camera circles real objects, the object in AnyCam's output overlaps its true position with an IoU of 0.814; no other video generator in the comparison reaches 0.4.

## Why camera-controlled video generation fails on orbits {#object-centric-camera-control}

Camera-controlled video generation fails on orbits because the two usual ways of telling a video model where the camera should go both lose information exactly when the camera swings around a subject. The AnyCam authors call this setting object-centric camera control: a trajectory defined relative to an object, such as a 90-degree orbit or a push toward it, rather than a generic pan or dolly.

The first problem is scale. A single video only pins down the scene up to an unknown global size: a small toy loader close to the lens and a larger one farther away can produce the same frame. If the model is told to move the camera half a unit to the left, it has to guess what a unit means in that scene, so the same instruction can produce a small shift in one clip and a sweep past the subject in another.

The second problem is coverage. Methods that warp the input into 3D estimate depth, lift the pixels into a point cloud and render that cloud from the new viewpoint. The cloud only contains surfaces the input camera saw. Swing to the back of an object and the rendering is mostly empty, or full of points from the wrong surface, and those holes and stretches are what the video model is asked to follow.

## Camera parameters vs depth warps vs anchor rendering {#camera-representations-compared}

Camera parameters are compact but scale-ambiguous, depth warps fix scale but cover only what the input saw, and AnyCam's anchor rendering is built to have neither gap. The table summarizes the three families as the AnyCam paper groups the methods it tested:

| Camera representation | What the video model receives | Methods tested in the paper | Where it breaks in object-centric shots |
|---|---|---|---|
| Camera parameters | Target rotation and translation, often encoded as Plücker rays | ReCamMaster, ReDirector, Wan2.2-Fun-Control-Camera (Wan-Fun-Cam) | Translation length is a guess; on single photos the camera barely moves, on large orbits frames can collapse into noise |
| Explicit geometry | A point cloud or depth map of the input, warped to the target view | GEN3C, TrajectoryCrafter, DepthDirector | Unseen sides are empty, so large rotations tear or stretch the subject |
| Anchor rendering (AnyCam) | A full 3D reconstruction of one object, rendered along the target path | AnyCam, AnyCam-AR | Needs a visible, reasonably large object with a clear front and back |

<img src="/images/camera-controlled-video-generation/camera-representations.png" alt="AnyCam Figure 2 comparing camera representations for a toy loader: (a) camera parameters are scale-ambiguous, because a small near loader and a large far loader give the same input image but different target views; (b) a point cloud or depth warp is incomplete and distorted, with holes and points from the wrong surface in the target views; (c) the anchor rendering of the complete reconstructed loader gives correct size and pose from any target camera" width="642" height="629" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 2 from the AnyCam paper: (a) camera parameters, (b) point cloud or depth warp, (c) anchor rendering.*

The anchor rendering keeps the strengths of both rivals. Because the anchor has a size, the rendering shows how far the camera actually moved relative to it, which fixes the scale. Because it is a complete object reconstruction, it still exists on the far side, although that side is estimated by the reconstruction model's learned priors rather than observed. And a trajectory such as "orbit 90 degrees around the truck" can be written directly against the object, without knowing the scene's metric size.

<p><strong>Trying camera moves on hosted models.</strong> AnyCam is research code that has not been released, so today the practical route to a camera move is a hosted video generator prompted for one. If you want to compare several of them side by side, a shared gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=camera-controlled-video-generation"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> lists video models from MiniMax and PixVerse next to chat models under one key.</p>
<p><small>Disclosure: this page contains an affiliate link. If you sign up through it, we may earn a commission at no extra cost to you.</small></p>

## AnyCam architecture: anchor reconstruction, H-Concat and a Wan2.2 base {#anycam-architecture}

AnyCam's architecture is a fine-tuned Wan2.2 video model that reads two extra inputs: the anchor as it appears in the source video, and the anchor rendered along the target path. Building those inputs takes four steps:

1. **Pick and track the anchor.** The user selects an object; SAM 2 segments it in every source frame, giving the "source camera representation," the anchor cut out on a white background.
2. **Reconstruct it.** SAM 3D Objects turns the frame where the anchor is most visible into a set of 3D Gaussians.
3. **Place it.** Source cameras come from ViPE, a camera-pose estimator, and the reconstruction is aligned to them by rendering it and comparing against the SAM masks.
4. **Render the target path.** The user defines the trajectory relative to the anchor, for example an orbit at the current camera-to-anchor distance, and the rendering along it becomes the "target camera representation."

<img src="/images/camera-controlled-video-generation/anycam-architecture.jpg" alt="AnyCam Figure 3 overview: a source video of a skater in front of a graffiti wall; the user selects the wall as anchor; SAM 2 produces the source camera representation and SAM 3D reconstructs the wall, which is rendered from new cameras as the target camera representation; the source video and both representations pass through the VAE, the representations enter as channel conditions, the source latent is H-concatenated with a noise latent, and a diffusion transformer and VAE decoder produce the target video from the new viewpoint" width="1600" height="692" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Overview of AnyCam, from the project page: the anchor (here the graffiti wall) is reconstructed, rendered along the target path and fed to the diffusion transformer as a camera signal.*

The video model is Wan2.2-Fun-5B-InP, the 5-billion-parameter variant of the open Wan2.2 family. The authors fine-tune only its self-attention layers and input patch embedding, for 10,000 steps at batch size 32. Training pairs come from 7,810 clips of MultiCamVideo, synthetic dynamic scenes filmed by synchronized cameras, and 5,217 clips of DL3DV, real static scenes where two clips of the same capture act as source and target. To build them, the vision-language model Qwen3-VL-32B proposes an anchor in each video, SAM 3 locates it, and the alignment step makes every rendering pixel-aligned with the real target frames.

The rendering only has to carry the camera. In one example the anchor, a car's center console, is reconstructed with almost no texture, yet the output recovers the console's real appearance from the source video and still moves the camera correctly. Wrong colors on the unseen side of a reconstruction therefore do not leak into the result.

H-Concat is how the model sees source and target together. The noisy target latent is stacked on top of the clean source latent along the image height, and each half gets its camera representation through extra input channels. With the model's 3D rotary position encoding, a target frame and the source frame from the same moment share one temporal position. That detail is what makes streaming possible.

## AnyCam-AR streaming: speed and latency per frame {#anycam-ar-streaming}

AnyCam-AR streams at 3.6 frames per second at 832×480 on one NVIDIA RTX PRO 6000 Blackwell Max-Q GPU, with the first chunk ready after 2.5 seconds, according to the paper's runtime table. Spreading its stages over four GPUs as a pipeline raises throughput to 11.2 FPS with identical output, while the first chunk still takes 2.4 seconds.

Because H-Concat gives each source frame and its target frame the same time index, the video can be cut into chunks of three latent frames, each of which needs only the matching source chunk and earlier output. The authors start from the full bidirectional model, train a LoRA of rank 128 with teacher forcing, then apply distribution matching distillation in the style of Self Forcing so the model learns from its own rollouts and needs only four denoising steps per chunk. In streaming mode the anchor is placed once from the first frame, and only SAM 2 tracking and the anchor rendering run per frame.

<img src="/images/camera-controlled-video-generation/h-concat-layouts.jpg" alt="AnyCam Figure 3b comparing ways to combine target and source frames: (a) frame concatenation, not streamable; (b) channel concatenation; (c) frame interleave; (d) shared position plus role phase; (e) H-Concat, where target and source frames at the same time step share a temporal index, with attention maps showing target chunk 1 sees source chunk 0 through the KV cache and source chunk 1 directly, while later chunks are masked" width="1200" height="1166" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Ways to combine target (T) and source (S) frames, from the AnyCam project page. H-Concat (e) keeps one temporal index per time step, so generation can stream without new parameters or attention masks.*

| Stage (RTX PRO 6000 Blackwell Max-Q, 832×480) | Cost |
|---|---|
| Once per video: SAM 3 + SAM 3D on the first frame | 5.5 s |
| Per frame: SAM 2 tracking + anchor rendering | 35 ms |
| Per frame: VAE encoding | 79 ms |
| Per frame: diffusion transformer, 4 steps per chunk | 84 ms |
| Per frame: VAE decoding | 79 ms |
| Throughput / first chunk, 1 GPU | 3.6 FPS / 2.5 s |
| Throughput / first chunk, 4 GPUs pipelined | 11.2 FPS / 2.4 s |

*From AnyCam Table 9, median of four DAVIS videos.*

The two VAE passes cost almost twice as much as the diffusion transformer itself, which is why pipelining across GPUs pays off. The bidirectional AnyCam is much slower: it needs the full conditions before it starts, about three minutes per clip for tracking, reconstruction, camera estimation, alignment and rendering on an RTX 6000 Ada, then generates 81-frame clips with 50 sampling steps at 0.57 FPS. For comparison, Google's [Genie 4 world model responds to movement and camera keys in about 0.2 to 0.5 seconds](/tutorials/genie-4-api/), but it generates a world from a prompt or image rather than re-rendering footage you already have. If you are pricing the hardware, our [Higgsfield GPU Harness breakdown](/tutorials/higgsfield-gpu-harness/) lists hourly rates for RTX PRO 6000 machines.

## Camera control benchmark: AnyCam vs GEN3C, ReCamMaster and TrajectoryCrafter {#camera-control-benchmark}

In the authors' camera control benchmark, AnyCam has the best image quality and the most accurate camera translation, while two geometry-aware baselines keep a small edge in rotation accuracy. All baselines were run with their official code and default settings, given the same target trajectories in meters and resized to 832×480.

On CO3D, 34 real object-centric captures with easy, medium and hard target arcs (102 cases with ground-truth frames), the clearest gap is anchor IoU, which tracks the object in the generated video and compares it with its true mask:

| Method (CO3D, video to video) | PSNR ↑ | LPIPS ↓ | FID ↓ | Anchor IoU ↑ |
|---|---|---|---|---|
| GEN3C (depth warp) | 12.89 | 0.632 | 96.9 | 0.346 |
| TrajectoryCrafter (point cloud) | 11.98 | 0.690 | 103.7 | 0.167 |
| ReCamMaster (camera parameters) | 12.55 | 0.631 | 75.3 | 0.273 |
| Wan-Fun-Cam (camera parameters) | 11.74 | 0.666 | 82.8 | 0.282 |
| Wan-Fun-Cam retrained on AnyCam's data | 11.92 | 0.627 | 74.8 | 0.343 |
| **AnyCam** | **14.08** | **0.500** | **56.0** | **0.814** |

*Selected rows from AnyCam Table 1. A per-scene 3D Gaussian Splatting fit scores the highest SSIM (0.546) because it reproduces surfaces it saw, but its FID of 236.6 shows how badly it renders the unseen side.*

The retrained row is the paper's control experiment. The authors trained Wan-Fun-Cam with its original Plücker-ray camera input on exactly AnyCam's training data and recipe. It improved, but stayed well behind on every column, which points to the camera representation, not the extra data, as the source of the gain.

DAVIS has no ground truth, so the authors took 50 dynamic videos, applied 9 object-centric moves (60-degree arcs and rises, zooms to 0.6 and 1.5 times the anchor distance, small pans and tilts) and estimated the camera path of each generated video with ViPE. AnyCam's translation error is 0.028 against 0.046 for the next best method, GEN3C, and its FID of 41.26 is the lowest. GEN3C (3.78) and ReDirector (4.10) have lower rotation error than AnyCam (4.60), but their frames degrade under large motions.

<img src="/images/camera-controlled-video-generation/davis-comparison.webp" alt="AnyCam Figure 6 comparing AnyCam, GEN3C, TrajectoryCrafter, DepthDirector, ReCamMaster, ReDirector and Wan-Fun-Cam on three DAVIS clips: an airliner with a 60-degree left orbit, a model train with a zoom in, and a skateboarder over a picnic table with a 60-degree rise; AnyCam keeps each scene intact, TrajectoryCrafter tears the airplane apart, GEN3C leaves stripes, DepthDirector breaks down on zoom and rise, ReCamMaster loses the plane, Wan-Fun-Cam zooms past the train into a tree, and ReDirector and Wan-Fun-Cam turn into noise on the large orbit and rise" width="1522" height="620" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 6 from the AnyCam paper: DAVIS clips under a 60° orbit, a zoom in and a 60° rise.*

The pattern holds with a single photo as input. On Mip-NeRF 360, where target paths pass through other real photos of the scene, AnyCam has the best PSNR, SSIM, LPIPS and FID; ReCamMaster has a higher VBench score, which rates the frames themselves but not whether they reach the target viewpoint. Given only the first frame of each CO3D case, AnyCam scores 13.52 PSNR and 0.401 LPIPS inside the object mask, against about 10 PSNR and 0.49 LPIPS for 3D reconstruction models such as TRELLIS and SAM 3D, so the output is not capped by the quality of its own anchor reconstruction.

## Long video camera control: AnyCam-AR vs HY-WorldPlay and InSpatio-World {#long-video-camera-control}

For long videos, AnyCam-AR keeps the camera on its path far longer than the autoregressive baselines it was tested against, HY-WorldPlay and InSpatio-World. On RealEstate10K, the generator starts from one photo and follows the real camera path of 100 clips for 165, 249 or 417 frames; each output frame is registered to the ground truth, and frames that cannot be registered count as a 90-degree error.

| Method (RealEstate10K, 417 frames out and back) | mPSNR ↑ | Rotation error ↓ | Anchor IoU ↑ |
|---|---|---|---|
| HY-WorldPlay | 10.13 | 58.86° | 0.063 |
| InSpatio-World | 12.99 | 26.56° | 0.309 |
| Wan-Fun-Cam-AR (retrained, Plücker rays) | 11.75 | 27.93° | 0.120 |
| **AnyCam-AR** | **13.24** | **10.94°** | **0.516** |

*From AnyCam Table 5. At 165 frames AnyCam-AR's rotation error is 4.84° against 13.92° for InSpatio-World.*

The reason is structural: H-Concat hands every target chunk the anchor rendering for the same moment, so each chunk is told where the object should be and errors do not pile up from one chunk to the next. Beyond the training length, each chunk attends to the first chunk and the five most recent ones, and finished chunks are cached with a little noise to limit color drift.

<img src="/images/camera-controlled-video-generation/long-video-comparison.webp" alt="AnyCam Figure 8 long-video comparison: on CO3D, a keyboard, a slice of red velvet cake and a phone at frames up to 280 of 333, where AnyCam-AR matches the ground truth while HY-WorldPlay and InSpatio-World lose the objects; on RealEstate10K, a house from a drone, a bedroom and a deck with a pool, where the baselines turn away from the house and deck" width="1600" height="584" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 8 from the AnyCam paper: long-video results on CO3D (left) and RealEstate10K (right); frame numbers are marked on the ground truth.*

Speed is close among the three. On CO3D, AnyCam-AR streams at 3.63 FPS, against 3.24 for HY-WorldPlay and 3.45 for InSpatio-World, with conditions computed per frame included. The retrained Wan-Fun-Cam-AR is faster at 5.42 FPS, but its anchor IoU of 0.386 is under half of AnyCam-AR's 0.814. Drift over long rollouts is the same problem we covered in [why long video generation stalls at a few seconds](/tutorials/long-video-generation/), where the fix sits in the tokenizer rather than in the camera signal.

## AnyCam anchor object: what works and what fails {#anycam-anchor-object}

An AnyCam anchor object only has to be visible in the source video and reconstructable from one frame, and the authors show that it can even move. Their examples use a swimming swan, a walking dinosaur and a person as anchors: the rendering is built from a single frame and stays rigid, while the generated video keeps the legs and arms moving as in the source. One video can also be steered through different anchors, each with its own path.

Anchors can be swapped mid-shot. All anchors in a video are reconstructed from its first frame in the same coordinate frame, so when the camera passes one object and it leaves the view, the condition can switch to a second object and the trajectory continues without a break.

Three conditions weaken control, and all of them follow from how the anchor carries rotation:

- **Small or symmetric anchors.** Rotation is read from the anchor's changing appearance. An object covering about 1% of the frame, or one that looks the same from every side, gives weak rotation control, and the output camera turns much less than requested. That is why the training-time selector asks for objects with a clear orientation.
- **No distinct object.** Open landscapes offer nothing suitable to anchor on.
- **Wrongly placed reconstructions.** A rough or untextured reconstruction still works, but one with the wrong orientation or scale produces the wrong camera.

The authors also flag the obvious risk: the method re-renders real footage from viewpoints that were never filmed, so generated videos should be labeled as such.

## AnyCam code and availability {#anycam-availability}

AnyCam's code is listed as "coming soon" on the project page, and no weights are public. Five days after the preprint went up, we found no independent reproduction or public discussion of it, so every number above is the authors' measurement.

The building blocks are mostly public already. The base model belongs to the open Wan2.2 family, and the pipeline relies on SAM 2, SAM 3, SAM 3D Objects, ViPE and Qwen3-VL. What is missing is the fine-tuned checkpoint, the distilled AnyCam-AR weights and the alignment code that makes each rendering pixel-aligned with its target video.

For teams working on camera-controlled video generation now, the paper's most reusable result is its control experiment: the same base model, data and training recipe gave much better camera accuracy when the camera arrived as a rendered object instead of as Plücker rays. If your shots revolve around a product, a vehicle or a building, test candidate methods on orbit and rise trajectories with a ground-truth object mask, as the CO3D anchor IoU does, rather than on pans and zooms alone, because that is where the representations separate. For text-prompted generation, camera movement is still something you ask for in words, as in [Seedance 2.5's recommended prompt order](/tutorials/seedance-2-5-api/). The AnyCam authors list simulation, AR/VR and robotics as uses for this kind of novel view synthesis; on the robotics side, video prediction is also the core of [world action models for physical agents](/tutorials/physical-agents-world-action-models/).

## References {#references}

1. Weijie Lyu, Zhixin Shu, Yuntian Ke and Ming-Hsuan Yang, ["AnyCam: Anything Can Represent Camera for Video Generation"](https://arxiv.org/abs/2611.34944), arXiv 2611.34944v1, November 25, 2026 ([HTML version](https://arxiv.org/html/2611.34944v1) with figures and appendix).
2. Weijie Lyu et al., [AnyCam project page](https://weijielyu.github.io/AnyCam/), UC Merced, Adobe Research and University of Pennsylvania, accessed November 30, 2026.
