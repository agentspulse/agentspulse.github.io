---
layout: article-sky
article_variant: research-review
lang: en
title: "Long Video Generation: Why Models Stall at Seconds and How DeltaRAE Reaches a Minute"
seo_title: "Long Video Generation: How DeltaRAE Reaches One Minute"
description: "Why long video generation stalls at a few seconds, and how DeltaRAE's derivative tokens fit one minute of video into 19,584 tokens. Results and limits."
keywords: "long video generation, video tokenizer, causal video tokenizer, long video generation benchmark, long video generation model, deltarae"
tags: [ai-video, video-generation, video-tokenizer, diffusion-models, research]
categories: [frontier-research]
permalink: /tutorials/long-video-generation/
thumbnail: "/images/long-video-generation/cover.png"
og_image: "/images/long-video-generation/cover.png"
date: 2026-11-30
last_modified_at: 2026-11-30
author_name: "AgentsPulse Editorial Team"
cover_alt: "DeltaRAE overview: (a) UCF-101 gFVD of 21 for DeltaRAE against 46 to 58 for MAGVIT-v2, DeRA and W.A.L.T.-L, and Kinetics-600 gFVD of 2.9 against 3.3 to 4.3; (b) relative tokens per minute of 18.8 times for a dense baseline, 3.8 to 5.9 times for MAGVIT-v2 and W.A.L.T., 2.4 to 4.7 times for LARP, DeRA and VideoRAE, and 1 times for DeltaRAE, with tokenizer GFLOPs down 49.7 percent, DiT GFLOPs down 87.5 percent and tokenizer CPU latency 2.4 times faster on 16 frames; (c) a one-minute streaming rollout that stays coherent with DeltaRAE and collapses without the pretrained encoder"
cover_width: 825
cover_height: 411
zoomable_images: true
review_eyebrow: "AI video research"
research_scope: "The DeltaRAE preprint (arXiv 2611.33886v1, November 25, 2026), the LongLive paper abstract (arXiv 2509.22622v2), and the Google results page for \"long video generation\", all read November 30, 2026"
scope_note: "DeltaRAE is a five-day-old preprint with no public code or project page linked. Its one-minute generation results are video continuation on Ego4D, judged by the authors' own coherence criterion; the authors have not trained a text-to-video model. We found no independent reproduction or community discussion yet. Figures are from the DeltaRAE paper."
dek: "Most video generators are trained on clips a few seconds long, and a new preprint from researchers at Google, Google DeepMind and Rutgers argues the tokenizer is a large part of the reason. Their DeltaRAE tokenizer gives full detail only to periodic anchor frames, describes every other frame with a few change tokens, and gets a minute of video down to 19,584 tokens. Here is how the design works, what the benchmarks show, and how it compares with autoregressive approaches such as NVIDIA's LongLive."
key_takeaways:
  - "Long video generation is capped by sequence length: a dense tokenizer turns one minute of video into 368,640 tokens, far too many for a diffusion transformer to train on."
  - "For one-minute video, DeltaRAE gives a four-frame anchor group 256 tokens every 1.67 seconds and each group in between 32 tokens, so one minute takes 19,584 tokens, 18.8 times fewer than dense per-frame features."
  - "Its encoder and decoder are causal, so a video can be generated chunk by chunk in latent space; a diffusion transformer trained on 10-second chunks continued all 455 held-out Ego4D videos for a full minute without collapsing."
  - "Reading tokens from a frozen DINOv2 encoder mattered more than reconstruction quality: a pixel-only variant reconstructed better but stayed coherent in only 2 of 455 rollouts."
  - "On 16-frame benchmarks DeltaRAE reports a UCF-101 gFVD of 21 and Kinetics-600 prediction gFVD of 2.9; there is no code, no text conditioning and no standard metric yet for its one-minute results."
article_toc:
  - id: "why-long-video-generation-is-short"
    label: "Why Clips Stay Short"
  - id: "video-tokenizer-token-budget"
    label: "Video Tokenizer Budgets"
  - id: "deltarae-architecture"
    label: "DeltaRAE Architecture"
  - id: "causal-video-tokenizer"
    label: "Causal Streaming"
  - id: "long-video-generation-benchmark"
    label: "Benchmark Results"
  - id: "long-video-generation-approaches"
    label: "DeltaRAE vs LongLive"
  - id: "deltarae-availability"
    label: "Availability"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/magi-2-ai/"
    title: "MAGI-2 AI"
    description: "A 480B video model that makes up to 30 seconds of 1080p video with audio."
  - url: "/tutorials/genie-4-api/"
    title: "Genie 4 API"
    description: "Google's interactive world model, billed per second for sessions of up to two minutes."
  - url: "/tutorials/seedance-2-5-api/"
    title: "Seedance 2.5 API"
    description: "What a 10- or 30-second clip costs when video is billed by the token."
---
Long video generation is held back less by the video model than by the tokenizer in front of it, according to DeltaRAE, a preprint posted to arXiv on November 25, 2026 by Mingzhuo Yu, Shengcao Cao, Chengzhi Mao, Yong Cheng, Di Jiang and Lijun Yu of Google, Google DeepMind and Rutgers University. Their tokenizer compresses one minute of video into 19,584 tokens, 18.8 times fewer than keeping every patch of every frame, and a standard diffusion transformer trained on those tokens continued 455 out of 455 held-out videos for a full minute without the scene breaking apart.

The idea borrows from video codecs: a frame that looks almost the same as the one before it does not need a full description, so DeltaRAE spends its token budget on periodic anchor frames and gives every other frame a handful of tokens that describe what changed. The paper also shows that a second design choice, reading those tokens from a frozen image encoder, decides whether a one-minute rollout survives at all.

## Why long video generation stops at a few seconds {#why-long-video-generation-is-short}

Long video generation stops at a few seconds mainly because of sequence length. A latent video generator never sees pixels; it works on tokens produced by a video tokenizer, and the longer the video, the more tokens it has to model at once. DeltaRAE's authors note that latent video generators have grown from convolutional U-Nets to large diffusion transformers, yet they are still trained on clips of a few seconds. Commercial models show the same ceiling: [MAGI-2 generates up to 30 seconds of 1080p video](/tutorials/magi-2-ai/), and its open-weight Preview is fixed at 10-second clips.

To generate a minute with one model, the paper argues, you need two things from the latent sequence. It has to be short enough to train on, and it has to be producible in temporal order, so that the model can keep extending a video it has already started. Most current tokenizers fail at least one of those tests.

Tokenizers that map video onto a uniform spatiotemporal grid spend the same number of tokens on every frame, whether anything moves or not. A minute at that rate is too long to train on, so long videos end up stitched together from short clips. Global 1D tokenizers such as LARP, SweetTok, DeRA and VFRTok use far fewer tokens per clip, but every token depends on the whole clip. A prefix cannot be encoded on its own, and no frame can be decoded until the entire clip exists, which rules out generating a video piece by piece.

## Video tokenizer token budgets: dense grid vs 1D vs derivative {#video-tokenizer-token-budget}

A video tokenizer's token budget sets the cost of everything downstream, and DeltaRAE's budget is several times smaller than the alternatives for the same minute. The paper counts one minute of video, 1,440 frames, under each approach:

| Tokenizer family | Tokens for one minute, relative to DeltaRAE | How it allocates tokens |
|---|---|---|
| Dense per-frame features (every DINOv2 patch, every frame) | 18.8× (368,640 tokens) | Same full grid for every frame |
| MAGVIT-v2, W.A.L.T. (3D-convolutional, uniform grid) | 3.8–5.9× | Same number per latent frame |
| LARP, DeRA, VideoRAE (one sequence per 16-frame clip) | 2.4–4.7× | Fixed count per clip, clips stitched |
| DeltaRAE | 1× (19,584 tokens) | Full set at anchors, a few tokens elsewhere |

*Figures from DeltaRAE Figure 1 (shown at the top of this page) and Table 3. Counts for clip-based tokenizers assume independent 16-frame clips stitched across a minute.*

The saving shows up directly in compute. On a 16-frame clip, DeltaRAE's 736-token setting halves tokenizer cost compared with a dense grid of 4,096 tokens, from 5,999 to 3,015 GFLOPs, and runs 2.4 times faster on CPU (5.55 seconds against 13.41). The larger win is in the generator: one diffusion transformer forward pass drops from 5,859 to 730 GFLOPs, an 87.5% cut, and sampling one video with 250 steps takes 10.0 seconds instead of 16.6.


At the one-minute scale the authors split the 18.8× reduction into two parts: a factor of 4 from grouping four consecutive frames into one unit, and a factor of 4.7 from the anchor-and-derivative schedule. The result is 13.6 tokens per frame, and a 10-second chunk holds 3,264 tokens, short enough to train a diffusion transformer on.

Token counts are also what commercial video APIs bill by: [Seedance 2.5 prices each clip by its video tokens](/tutorials/seedance-2-5-api/), which grow with every added second.

## DeltaRAE architecture: anchor frames, derivative tokens and a frozen DINOv2 encoder {#deltarae-architecture}

DeltaRAE is a causal representation autoencoder for video: it gives full detail to periodic anchor frames, a few "derivative" tokens to every frame in between, and reads all of them from a frozen pretrained image encoder. The authors call the scheduling part derivative tokenization.

<img src="/images/long-video-generation/deltarae-architecture.png" alt="DeltaRAE Figure 2: (a) causal representation autoencoder with a frozen semantic encoder, a pixel stem, patch features, learnable registers, a causal encoder, project and normalize, latent tokens and a causal decoder that reconstructs the chunk; (b) derivative tokenization with 256 primitive tokens at anchor frames and 32 derivative tokens at the frames in between, each reading earlier frames as context; (c) streaming generation where a DiT generates chunk i plus 1 from the tail latents of chunk i and the assembled latent sequence is decoded into a 60-second video" width="825" height="451" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 2 from the DeltaRAE paper: (a) the causal representation autoencoder, (b) derivative tokenization, (c) streaming generation.*

**Anchor and derivative tokens.** An anchor frame gets a full set of 256 primitive tokens. Every other frame gets 32 derivative tokens in the smaller setting or 64 in the larger one, and those tokens can attend to earlier frames. A 16-frame clip with one anchor therefore costs 736 or 1,216 tokens, against 4,096 for a dense per-frame grid. Nothing in the training loss forces derivative tokens to encode only motion, but their small number and their access to the past push them in that direction. For one-minute video the unit becomes a group of four frames, with an anchor every 40 frames, or every 1.67 seconds, so no frame is ever far from a full description of the scene.

**Frozen semantic features.** The tokens are not learned from raw pixels. A frozen DINOv2 ViT-B/14 image encoder produces patch features for each frame, and a lightweight transformer with learnable register tokens reads those features under a causal mask; the updated registers become the latent tokens, projected and normalized onto a unit sphere. The authors also tested SigLIP 2 as the backbone for reconstruction.

**Pixel-residual stem.** DINOv2 features drop fine position and color detail. A decoder that sees the whole clip can recover some of it from neighboring frames, but a causal decoder cannot, so DeltaRAE adds a small convolutional stem that looks at the current frame and its difference from the previous one. In a matched comparison at 1,216 tokens, the stem lowered reconstruction FVD from 5.20 to 3.50 and generation FVD from 4.9 to 3.8.

## Causal video tokenizer and streaming generation {#causal-video-tokenizer}

A causal video tokenizer encodes and reconstructs each frame using only that frame and earlier ones, which is what lets DeltaRAE generate a minute of video in pieces. Both its encoder and decoder follow that rule within 240-frame (10-second) chunks. The authors checked it numerically: replacing every frame after a 4-, 8- or 12-frame prefix with noise changed the prefix's latents and reconstruction by exactly zero.

That property gives one tokenizer and one generator for both unconditional generation and prediction from a prefix. For one-minute video, a diffusion transformer trained with a rectified-flow objective learns on single 240-frame chunks of 3,264 tokens, conditioned on the first 40 frames (544 tokens). At inference, each new chunk is conditioned on the last 40 frames of the previous one. Because the tokenizer is causal, those latents are already final, so they are copied to the start of the next chunk without decoding to pixels and re-encoding. Seven chunks cover the minute.

The ablations show why both halves have to be causal. A fully bidirectional tokenizer had the best reconstruction score and the worst generation score of the four combinations the authors tried, a gFVD of 31. Making the decoder causal raised gFVD from 26 to 30, and adding the pixel stem brought it back to 27. Only the fully causal design can stream, because with a bidirectional encoder the latents of a prefix depend on frames that have not been generated yet.

## Long video generation benchmark results: UCF-101, Kinetics-600 and one-minute rollouts {#long-video-generation-benchmark}

DeltaRAE's results cover two kinds of long video generation benchmark: standard 16-frame tests where it can be ranked against other tokenizers, and one-minute continuations where no standard metric exists yet.

On the short benchmarks, a diffusion transformer trained on DeltaRAE latents reached a class-conditional generation FVD (gFVD) of 21 on UCF-101 with 736 tokens, and 2.9 on Kinetics-600 frame prediction with 1,216 tokens. Lower is better. Numbers for the other tokenizers come from their own papers:

| Tokenizer | Tokens per 16 frames | UCF-101 gFVD | Kinetics-600 prediction gFVD |
|---|---|---|---|
| MAGVIT-v2 | 1,280 | 58 | 4.3 |
| LARP | 1,024 | 57 | 5.1 |
| DeRA | 1,024 | 50 | 4.1 |
| W.A.L.T.-L | 1,280 | 46 | 3.3 |
| DeltaRAE (736 tokens) | 736 | 21 | 5.2 |
| DeltaRAE (1,216 tokens) | 1,216 | 26 | 2.9 |

*Selected rows from DeltaRAE Table 1. ViTok, which used extra training data, reports a UCF-101 gFVD of 27.*

One comparison runs the other way. VideoRAE, the closest prior work that also decodes from a frozen pretrained encoder, evaluates its continuous latents with 2,048 samples; under that protocol DeltaRAE scores 82, below the values VideoRAE reports.

The one-minute experiments use Ego4D, first-person video, with 9,935 training videos and held-out videos that share no participant with training. Starting from a 1.67-second prefix, the generator produced 58.3 more seconds in seven chunks. The authors call a rollout coherent if its scene does not break down into distorted textures, and by that criterion DeltaRAE stayed coherent in all 455 held-out videos.

<img src="/images/long-video-generation/one-minute-continuation.webp" alt="DeltaRAE Figure 6: three rows per block show ground truth, DeltaRAE and DeltaRAE without the pretrained encoder for a one-minute continuation of a held-out first-person Ego4D video of someone cutting plants, one frame every two seconds; DeltaRAE keeps the garden scene and hands throughout, while the variant without the pretrained encoder turns into blurred grey and dark textures within seconds" width="1600" height="1617" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 6 from the DeltaRAE paper: one-minute continuation from a 1.67-second prefix (framed) on a held-out Ego4D video, one frame every 2 seconds. Rows show ground truth, DeltaRAE, and DeltaRAE without the pretrained encoder.*

The control experiment is the most useful result in the paper. The authors built a variant with the same token schedule, the same causal masks and the same generator recipe, but reading pixel patches instead of frozen DINOv2 features. It reconstructed video better, 23.29 dB PSNR against DeltaRAE's 19.84 dB on Ego4D, yet only 2 of its 455 rollouts stayed coherent. Of 27 rollouts rendered in full, the variant broke down within 15 seconds in 22. DeltaRAE kept the scene layout through 60 seconds in 25; in the other two the picture faded to black in the second half of the minute.

The authors draw a broader lesson from this and their ablations: bidirectional context and pixel-level latents improve reconstruction but do not make latents easier to generate. For anyone picking or training a tokenizer for long video, reconstruction scores alone are a poor guide.

Reconstruction itself stays flat across the minute, with no drop at the 10-second chunk boundaries. On YouCook2 cooking videos the tokenizer never saw in training, it reached 17.25 dB PSNR, 0.551 SSIM and 0.255 LPIPS, against 19.84 dB, 0.568 and 0.213 on Ego4D. The one-minute generation results are qualitative and on Ego4D only, since there is no standard distributional metric for videos this long.

## Long video generation approaches: tokenizer compression vs autoregressive rollouts {#long-video-generation-approaches}

Long video generation models attack the length problem from different ends: some change how the generator extends a short-clip model, and DeltaRAE changes the token sequence the generator sees. DeltaRAE's related-work section lists the generator-side routes as rolling a short-clip model over sliding windows, compressing the frame history, adding test-time-training layers and planning in a semantic space.

NVIDIA's LongLive, which tops Google's results for "long video generation" today, is a prominent example of the autoregressive route. Its paper describes a frame-level autoregressive model with causal attention, which allows a KV cache for fast inference. LongLive adds three pieces to keep quality over long horizons: a KV-recache step that refreshes cached state when the user switches prompts, "streaming long tuning" that trains on long videos the way they are generated, and short-window attention paired with a "frame sink" that preserves long-range consistency. Its authors report fine-tuning a 1.3-billion-parameter short-clip model to minute-long generation in 32 GPU-days, 20.7 frames per second on one NVIDIA H100, and videos of up to 240 seconds on a single H100.

The two lines answer different questions:

| | DeltaRAE | LongLive |
|---|---|---|
| Where it intervenes | The tokenizer: fewer, causal tokens per minute | The generator: frame-level autoregression with cache management |
| Longest result reported | One-minute continuation (58.3 s from a 1.67 s prefix) | Up to 240 seconds on one H100 |
| Conditioning | Class labels and video prefixes; no text-conditioned model trained | Text prompts, including prompts switched mid-video |
| Public code | None linked in the paper | GitHub repository and project page |
| Evaluation | FVD on 16-frame benchmarks; coherence count for one-minute rollouts | VBench on short and long videos (authors' report) |

*DeltaRAE figures from arXiv 2611.33886; LongLive figures from the abstract of arXiv 2509.22622. Neither has been tested against the other.*

The two routes can also be combined, since a shorter, causal token sequence is exactly what an autoregressive or chunked generator needs, so DeltaRAE reads more as a component that other long video generation systems could adopt than as a finished product. The same pressure shows up in world models: Google's [Genie 4 runs interactive sessions of up to 120 seconds](/tutorials/genie-4-api/), and robotics groups are building [world action models on top of video prediction](/tutorials/physical-agents-world-action-models/), the task DeltaRAE was evaluated on.

## DeltaRAE code and availability {#deltarae-availability}

DeltaRAE is not something you can download yet: the preprint links no code, weights or project page, and five days after posting we found no independent reproduction or public discussion of it. What exists is the method description, the ablations and the appendix, which list layer counts, training schedules and checkpoint choices.

Three gaps matter if you are deciding whether to follow this line. The authors have not trained a text-conditioned model, so there is no evidence yet on prompt-driven generation, the most common way video models are used. One-minute generation was shown on a single dataset, first-person Ego4D footage, and judged by the authors' coherence criterion rather than a distributional metric. And DINOv2 is one choice of backbone; the paper studies whether a frozen semantic encoder helps, not which encoder is best.

The practical takeaway for teams working on long video generation is the tokenizer test the paper suggests: measure candidate tokenizers by how well a generator trained on their latents holds up over long rollouts, and treat reconstruction quality as a secondary signal. A token budget small enough to train on whole minutes, and causal enough to extend a video chunk by chunk, is the other half of the recipe.

## References {#references}

1. Mingzhuo Yu, Shengcao Cao, Chengzhi Mao, Yong Cheng, Di Jiang and Lijun Yu, ["DeltaRAE: Derivative Tokenization for Long Video Generation"](https://arxiv.org/abs/2611.33886), arXiv 2611.33886v1, November 25, 2026 ([HTML version](https://arxiv.org/html/2611.33886v1) with figures).
2. Shuai Yang, Wei Huang, Ruihang Chu, Yicheng Xiao, Yuyang Zhao, Xianbang Wang, Muyang Li, Enze Xie, Yingcong Chen, Yao Lu, Song Han and Yukang Chen, ["LongLive: Real-time Interactive Long Video Generation"](https://arxiv.org/abs/2509.22622), arXiv 2509.22622v2, October 13, 2025.
3. NVIDIA Labs, [LongLive repository](https://github.com/NVlabs/LongLive), GitHub, accessed November 30, 2026.
