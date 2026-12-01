---
layout: article-sky
article_variant: research-review
lang: en
title: "Visual Foundation Models and Force: 13 Models Benchmarked on Contact and Magnitude"
seo_title: "Visual Foundation Models and Force: A 13-Model Benchmark"
description: "A new benchmark probes 13 visual foundation models, from V-JEPA to GR00T, on robot contact force: most see when contact happens, none read how hard."
keywords: "visual foundation models, vision foundation models, world models, world models ai, force estimation, v-jepa, robot manipulation"
tags: [robotics, world-models, computer-vision, embodied-ai, benchmarks, research]
categories: [frontier-research]
permalink: /tutorials/visual-foundation-models-force/
thumbnail: "/images/visual-foundation-models-force/cover.jpg"
og_image: "/images/visual-foundation-models-force/cover.jpg"
date: 2026-12-01
last_modified_at: 2026-12-01
author_name: "AgentsPulse Editorial Team"
cover_alt: "Overview figure from the paper: a cartoon robot pulls open a drawer while two camera views feed a frozen foundation model and a linear probe; below, a force plot over time shows the measured force peaking near 20 N while V-JEPA (video encoder) and Wan 14B (world model) predictions rise at contact but stay below 10 N, annotated when (check) and how much (question mark)"
cover_width: 1474
cover_height: 1303
zoomable_images: true
review_eyebrow: "Robot learning research"
research_scope: "The preprint \"Can Visual World Models See Force?\" (arXiv 2611.34422v1, November 25, 2026) including its supplement, the RH20T and intuitive-physics (Garrido et al.) arXiv abstracts, and the Google results page for \"visual foundation models\", all read December 1, 2026"
scope_note: "This is a six-day-old preprint and no code link is given in the paper. Every number below is the authors' own measurement with a linear probe on frozen features; we found no independent reproduction or public discussion yet. Figures are from the paper."
dek: "Researchers at the Technical University of Munich trained a tiny linear readout on 13 frozen image, video, world and robot-policy models to see how much of a robot's contact force their features carry. Nearly all of them flag the moment of contact. None recovers how hard the push was, and robot training does not change that."
key_takeaways:
  - "The study separates three skills: detecting when contact force is applied, tracking how it changes within a contact, and recovering how large it is. Every model probed does the first well above chance."
  - "Magnitude is where they fail. The best within-contact correlation is 0.53 on the Hoi! dataset and 0.20 on the larger RH20T robot dataset, and no model explains more than 17% of the variance in contact force."
  - "V-JEPA 2.1, a 1B-parameter video encoder that predicts features rather than pixels, leads on both datasets and beats world models of up to 14B parameters."
  - "Robot-trained checkpoints (Cosmos3 DROID, GR00T N1.7, DreamZero) do not reliably beat the models they were built on; VLA policies score lowest."
  - "LoRA fine-tuning V-JEPA 2.1 on force labels lifts RH20T correlation from 0.19 to 0.33 and transfers to Hoi! without retraining, which points to force supervision rather than more video or more demonstrations."
article_toc:
  - id: "visual-foundation-models-force-benchmark"
    label: "What Was Tested"
  - id: "force-probe-method"
    label: "How the Probe Works"
  - id: "contact-vs-force-results"
    label: "Contact vs Magnitude"
  - id: "v-jepa-vs-world-models"
    label: "V-JEPA vs World Models"
  - id: "robot-training-force"
    label: "Robot Training"
  - id: "multimodal-llm-force"
    label: "Multimodal LLMs"
  - id: "force-fine-tuning"
    label: "Force Fine-Tuning"
  - id: "choosing-a-vision-backbone"
    label: "Choosing a Backbone"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/world-action-model-architecture/"
    title: "World Action Model Architecture"
    description: "The 72 attention heads that steer robot manipulation inside a WAM."
  - url: "/tutorials/physical-agents-world-action-models/"
    title: "World Action Models"
    description: "Why physical agents need video-predicting world models alongside VLA policies."
  - url: "/tutorials/libero-benchmark-results/"
    title: "LIBERO Benchmark Results"
    description: "Why near-perfect LIBERO scores no longer separate robot policies."
---
Visual foundation models can tell when a robot gripper touches a drawer handle, but they cannot tell how hard it is pulling. Felix Tristram, Benjamin D. Killeen and Nassir Navab at the Technical University of Munich and the Munich Center for Machine Learning measured this in a benchmark posted to arXiv on November 25, 2026. They trained the same tiny readout on 13 frozen models, from DINOv3 and V-JEPA 2.1 to NVIDIA's Cosmos world models and the GR00T and OpenVLA robot policies, and asked each one to recover the force a sensor measured during real manipulation.

Every model flags the moment of contact well above chance. The best within-contact correlation with measured force is 0.53 on the human-operated Hoi! dataset and 0.20 on the much larger RH20T robot dataset, and no model explains more than 17% of the variance in contact force. A 1B-parameter V-JEPA encoder leads, world models up to 14B parameters trail it, and checkpoints fine-tuned on robot data are no better than the models they started from.

## Visual foundation models force benchmark: what was tested {#visual-foundation-models-force-benchmark}

The benchmark asks whether the internal features of vision and vision-action models already encode interaction force, the quantity that separates opening a light cabinet door from opening a stiff fridge door along the same path. The authors split this "force awareness" into three skills and score each separately: detecting when contact force is applied, tracking how the force rises and falls within one contact, and recovering how large it is in newtons.

The models fall into four families:

| Family | Models probed |
|---|---|
| Image and geometry encoders | DINOv3 ViT-H+, VGGT-Omega 1B |
| Self-supervised video encoders | V-JEPA 2.1 ViT-G, VideoMAEv2 giant |
| Generative video world models | Wan 2.1 (1.3B and I2V 14B), Cosmos-Predict2 2B, Cosmos3-Edge and Cosmos3-Nano with their DROID robot checkpoints, DreamZero-DROID |
| Vision-language and VLA models | Cosmos-Reason2, GR00T N1.7, π0, OpenVLA-7B |

None of these models takes force as input or predicts it. Several come in matched pairs, a base checkpoint and a version trained on robot data, which is what lets the study ask whether robot training helps. If world action models such as DreamZero are new to you, our [guide to world action models for physical agents](/tutorials/physical-agents-world-action-models/) covers where they sit next to VLA policies.

Two datasets supply video with synchronized force. Hoi! records a person opening drawers, doors and cabinets with a handheld gripper that measures force, filmed from a head-mounted "human" view and a gripper-mounted view; its six held-out evaluation environments contain 131 and 132 contact episodes. RH20T contains teleoperated robot manipulation across more than 140 tasks with a wrist force-torque sensor; the study uses its in-hand camera, with 7,241 training windows and 11,768 test windows from 2,439 recordings, almost 80 times the Hoi! test set.

## How force probing works on frozen visual foundation models {#force-probe-method}

Force probing means freezing a pretrained model, extracting its token features from intermediate layers, and training only a minimal readout on top to predict measured force. Here the readout is one affine map applied to every spatial token, followed by max pooling over the tokens of each time step. It has no hidden layer and no temporal module, and it is identical for every model, so differences in the score come from the features.

Each input is a 64-frame window at 7.5 Hz, 8.5 seconds of video, split into 32 time steps; the target is the mean force magnitude in each step. A separate probe is trained for every layer, and the layer and epoch are picked on validation scenes only. World models receive the clean video latents with an empty text prompt, and VLA models get a fixed instruction on Hoi! ("Manipulate the drawer.") and each recording's task description on RH20T.

The study then reports a separate metric for each skill:

- **AUROC** for contact detection: does predicted force rank contact steps (2 N or more) above non-contact steps? 0.5 is chance.
- **Within-episode correlation (r)** for tracking: does the prediction rise and fall with measured force inside each contact? It ignores scale and offset.
- **Contact R²** for magnitude: are the predicted newtons right? A negative value means the probe is less accurate than always predicting the mean contact force.
- **Response amplitude (A)**: predicted force variation divided by measured variation. Below 1 means the prediction is compressed.

Every run fits on a single GPU, an NVIDIA H200 for most feature extraction and an RTX 3090 for some smaller encoders and the open-weight multimodal LLMs in the appendix.

<p><strong>Comparing hosted models on your own clips.</strong> The appendix also asks four commercial and open multimodal LLMs to estimate force straight from video frames. If you want to run a similar side-by-side check on your own robot footage without managing a separate key for each vendor, a shared gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=visual-foundation-models-force" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> is one option for calling several providers' models through one API key.</p>
<p><small>Disclosure: this page contains an affiliate link. If you sign up through it, we may earn a commission at no extra cost to you.</small></p>

## Visual foundation models benchmark results: contact vs force magnitude {#contact-vs-force-results}

Detecting contact is easy for these models and recovering force magnitude is not. Every probe separates contact from non-contact steps well above chance on both datasets, and in the Hoi! gripper view the single-image encoders DINOv3 and VGGT do it as reliably as V-JEPA. On magnitude, Hoi! contact R² is negative for every model in the human view and for all but three in the gripper view, so most probes would be more accurate if they always predicted the average contact force.

| Model | Family | Hoi! gripper r | Hoi! gripper R² | RH20T r | RH20T R² | RH20T A |
|---|---|---|---|---|---|---|
| V-JEPA 2.1 ViT-G | Video encoder | **0.527** | **0.166** | **0.203** | **0.133** | **0.71** |
| VideoMAEv2 giant | Video encoder | 0.480 | −0.012 | 0.192 | 0.071 | 0.37 |
| DreamZero-DROID | World model (robot-trained) | 0.458 | −0.118 | 0.150 | 0.081 | 0.69 |
| Cosmos3-Nano | World model | 0.419 | −0.037 | – | – | – |
| DINOv3 ViT-H+ | Image encoder | 0.406 | 0.008 | 0.081 | 0.037 | 0.36 |
| VGGT-Omega 1B | Geometry encoder | 0.400 | 0.018 | 0.077 | 0.058 | 0.31 |
| Cosmos3-Nano DROID | World model (robot-trained) | 0.383 | −0.063 | – | – | – |
| Cosmos-Predict2 2B | World model | 0.368 | −0.146 | – | – | – |
| Cosmos3-Edge | World model | 0.358 | −0.204 | 0.134 | 0.043 | 0.36 |
| Wan 2.1 I2V 14B | World model | 0.353 | −0.064 | 0.184 | 0.073 | 0.53 |
| Cosmos3-Edge DROID | World model (robot-trained) | 0.338 | −0.086 | 0.132 | 0.032 | 0.34 |
| Wan 2.1 1.3B | World model | 0.333 | −0.047 | – | – | – |
| Cosmos-Reason2 (video) | Vision-language model | 0.327 | −0.117 | – | – | – |
| GR00T N1.7 (2 frames) | VLA (robot-trained) | 0.300 | −0.129 | 0.032 | 0.020 | 0.18 |
| π0 | VLA | 0.231 | −0.098 | 0.069 | −0.014 | 0.17 |
| OpenVLA-7B | VLA | 0.152 | −0.061 | – | – | – |

*Hoi! values are from Table 1 of the paper (gripper view, pooled validation and test scenes); RH20T values from Table 2. "–" means the checkpoint was not run on RH20T. A video-free baseline that predicts each RH20T task's average force scores r = 0.023.*

The predictions are also squeezed. Nearly every probe outputs less force variation than was measured, often under half of it, and on the strongest 10% of Hoi! forces even the best probes miss by more than 6 N, only about 40% better than a constant guess. Most models put the force peak within one time step in fewer than 40% of episodes, against 22% for a random time step.

<img src="/images/visual-foundation-models-force/force-timelines-hoi.jpg" alt="Three panels of force over time around a contact peak in the Hoi! dataset, each topped by four video frames at minus 2.5, minus 0.75, 0 and plus 2 seconds. In panel (a), gripper view, DreamZero's red line tracks the black measured curve up to about 17 N while V-JEPA's blue line peaks near 10 N and Wan I2V 14B and GR00T stay around 5 N. In panel (b), human view, measured force peaks at 21 N and V-JEPA reaches about 18 N. In panel (c), a sustained push peaking near 20 N, every model stays below 7 N" width="1600" height="489" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />
*Figure: Probe predictions against measured force for three Hoi! contacts. Every model reacts to contact; none follows the sustained push in (c). Source: Tristram et al., "Can Visual World Models See Force?", Fig. 3.*

That gap matters for anyone who reads a high contact-detection score as evidence of physical understanding. In the Hoi! gripper view, the Spearman rank correlation between a model's contact AUROC and its force-tracking r is only 0.32.

## V-JEPA vs VideoMAE vs world models: why a 1B encoder leads {#v-jepa-vs-world-models}

V-JEPA 2.1 is the only model whose Hoi! contact R² sits more than two standard errors above zero, and on RH20T it also has the highest correlation, the widest response amplitude (0.71) and the lowest error on high forces (9.62 N). It is still far from a force sensor: in the Hoi! human view its R² is −0.055, as negative as everyone else's.

Video input alone does not explain the lead. VideoMAEv2 sees the same clips and tracks force within one standard error of V-JEPA on both datasets, yet it recovers less magnitude (RH20T R² 0.071 against 0.133). The two encoders differ mainly in what they predict during training: VideoMAEv2 reconstructs masked pixels, while V-JEPA predicts masked features. The authors' hypothesis is that predicting in feature space pushes the model toward abstract variables that merge appearance and dynamics, which makes hidden quantities like force easier to read out. That matches earlier work by Garrido et al., who found that feature-predicting video models detect physically impossible events and pixel-predicting models do not.

Scale does not close the gap either. Wan 2.1 I2V 14B tracks force no better than Wan 1.3B on Hoi!, and world models of up to 14B parameters stay below the 1B-parameter V-JEPA encoder. On Hoi!, the generative world models track force no better than single-image encoders, and their correlation stays nearly flat across transformer blocks, while the video encoders build up force information with depth. The larger RH20T set separates the families more clearly: image encoders fall well behind every video model there, which suggests per-frame features show that contact happens but not how it develops. For a look at what the attention heads inside world action models do track, see our breakdown of [world action model architecture](/tutorials/world-action-model-architecture/).
## Does robot training improve force awareness? DROID, GR00T and DreamZero {#robot-training-force}

Robot training does not reliably improve force awareness in this benchmark. The model set holds four base-and-robot pairs, and in three of them the robot-trained version tracks force within one standard error of its base: the DROID checkpoints of Cosmos3-Edge and Cosmos3-Nano in both Hoi! views (and Edge DROID on RH20T), and GR00T N1.7 against Cosmos-Reason2, the vision-language model it is built on. No robot-trained model reaches a positive contact R² on Hoi!.

The fourth pair is mixed. DreamZero, which predicts future video and robot actions jointly, tracks Hoi! gripper-view force better than its base model Wan 2.1 I2V 14B (r of 0.46 against 0.35, more than two standard errors apart) but not on RH20T (0.15 against 0.18). Its predictions do cover far more of the measured force range, with an amplitude of 0.82 against 0.47 in the Hoi! gripper view and 0.69 against 0.53 on RH20T. The authors suspect joint action prediction forces the video features to carry whatever determines the next action, possibly including how forceful a contact is, and flag that as a hypothesis: DreamZero also processes video causally in chunks while Wan attends over the full window, so the pair does not isolate robot training.

<img src="/images/visual-foundation-models-force/rh20t-probe-overlay.jpg" alt="Two RH20T test recordings. Top row (a): a robot opening a microwave door, measured peak 16.6 N; overlays for Wan I2V 14B, DreamZero, Cosmos3-Edge and Cosmos3-Edge DROID show the highest-scoring token on the gripper with predictions of 10.6, 14.5, 9.2 and 12.4 N, and the force plot shows DreamZero overshooting near the peak. Bottom row (b): pressing a power-strip button, measured peak 23.7 N; predictions are 8.2, 5.9, 0.8 and 1.8 N and token responses spread over the background" width="1600" height="455" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />
*Figure: Where each probe looks and what it predicts at the force peak on two RH20T recordings; base models dashed, robot-trained models solid. On the button press in (b), no readout follows the force. Source: Tristram et al., Fig. 4.*

VLA policies are the weakest family. OpenVLA-7B and π0 stay well below the single-image DINOv3 encoder in the Hoi! gripper view, and on RH20T π0 and GR00T barely track force and predict less than a fifth of the measured variation. They still detect contact, so what is missing is how force evolves and how large it is. The authors give two likely reasons: imitating a demonstrated motion never requires representing the force behind it, and the vision encoders in these models are trained for alignment with language, which rewards recognizing objects over reading subtle contact cues. Their probes show the features are already weak when they leave the vision encoder, and the language model adds little. Robot policies already carry other blind spots that clean benchmarks miss, such as the [68-bit backdoor in OpenVLA-OFT and GR00T N1.7](/tutorials/bit-flip-attack-vla/), and the near-saturated [LIBERO benchmark results](/tutorials/libero-benchmark-results/) do not measure force at all.

## Can multimodal LLMs estimate force from video? {#multimodal-llm-force}

Asked zero-shot, none of the four multimodal LLMs tested, GPT-6 Astra, Claude Fable 5.1, Gemini 3.1 Pro and Qwen3.5-9B, estimates peak force reliably. In an appendix experiment, each model received 16 frames from each of the 131 Hoi! human-view contact episodes, a short description of the handheld force-sensing gripper, and a request for the peak contact force in newtons, with no examples and no force scale. Unlike the probes, they give one number per episode, so the comparison is against the measured episode peak.

| Model | Mean absolute error | Correlation with measured peak | Notes |
|---|---|---|---|
| GPT-6 Astra | 11.2 N | 0.46 | Best ordering, but overestimates almost every peak |
| Claude Fable 5.1 | 5.7 N | 0.09 | Lowest error, almost no information about which episode is forceful |
| Gemini 3.1 Pro | 8.6 N | 0.08 | Answered 0 N for 77 of 131 episodes |
| Qwen3.5-9B | 5.9 N | 0.31 | Parseable answer for 94 episodes, 75 of them 5 or 10 N |

Predicting the median training peak for every episode gives a mean absolute error of 6.7 N, so the low errors of Claude Fable 5.1 and Qwen3.5-9B come from answering in a plausible range rather than from reading the video. The result lines up with earlier findings that vision-language models give plausible but inaccurate numbers for physical quantities. If you use these models for robot planning, our [GPT-6 Astra robotics benchmark](/tutorials/gpt-6-astra-robotics/) and [Claude Fable 5.2 review](/tutorials/claude-fable-5-2/) cover how they perform on other tasks.

<img src="/images/visual-foundation-models-force/mllm-zero-shot-force.jpg" alt="Four scatter plots of predicted peak force against measured peak force in newtons for 131 Hoi! episodes, with a dashed diagonal for a correct estimate. GPT-6 Astra: MAE 11.2 N, r 0.46, points mostly above the diagonal between 10 and 30 N. Claude Fable 5.1: MAE 5.7 N, r 0.09, points clustered between 2 and 15 N regardless of measured force. Gemini 3.1 Pro: MAE 8.6 N, r 0.08, many points at 0 N. Qwen3.5-9B: MAE 5.9 N, r 0.31, n 94, points in horizontal bands at 5, 10, 20 and 30 N" width="1600" height="500" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />
*Figure: Zero-shot peak-force estimates from four multimodal LLMs on Hoi! human-view episodes. Source: Tristram et al., supplementary Fig. 5.*
## Fine-tuning visual foundation models on force labels {#force-fine-tuning}

Training on force labels directly is the one intervention in the study that improved force awareness. The authors fine-tuned V-JEPA 2.1 with LoRA adapters on RH20T's force labels and probed its final block:

| Setting | Frozen V-JEPA 2.1 | LoRA on RH20T force |
|---|---|---|
| RH20T r | 0.185 | 0.325 |
| RH20T contact R² | 0.098 | 0.234 |
| Hoi! gripper r, RH20T readout reused (zero-shot) | 0.033 | 0.205 |
| Hoi! gripper r, new Hoi! readout | 0.427 | 0.524 |

*Source: Table 4 of the paper.*

The adapted encoder also transfers to Hoi!. Applying the RH20T-trained readout to Hoi! without any retraining, the adapted encoder tracks gripper-view force with r = 0.21, while the frozen encoder with the same readout does not (0.03). What carries over is the shape of the force curve, not its scale: contact R² stays strongly negative in that zero-shot setting because the readout keeps RH20T's force normalization, measured with a different sensor on a different robot. With a freshly trained Hoi! readout, correlation rises from 0.43 to 0.52, but the R² gain is within its standard error, and human-view results do not change.

So force supervision on one robot dataset improved force tracking on another, which none of the four robot-training pairs achieved. The adapted model is still far from accurate.

## How to choose a vision backbone for force-aware robot manipulation {#choosing-a-vision-backbone}

Choose a backbone for contact-rich manipulation by testing force separately from contact, starting from a feature-predicting video encoder, and planning for a direct force signal. In more detail:

- **Do not treat contact detection as force understanding.** Every model here detects contact; that tells you little about whether its features carry force. Score tracking (within-contact correlation) and magnitude (R² or error on high forces) separately.
- **Prefer feature-predicting video encoders as a starting point.** Among frozen models, V-JEPA 2.1 carried the most force information on both datasets and beat world models more than ten times its size. Image encoders and VLA vision stacks carried the least.
- **Expect robot pretraining to leave force where it was.** DROID fine-tuning and GR00T's robot training did not measurably help in three of four pairs. If your policy needs force, plan for a force signal.
- **Add force supervision or a sensor.** LoRA on force labels from one robot improved tracking on a different dataset. The authors argue that embodied models should learn from the proprioceptive and force signals robots already record during manipulation, rather than from appearance alone.

Keep the scope in mind: these are linear probes on frozen features, so they measure what is linearly readable, not what a fine-tuned policy could learn. Hoi! is small and its standard errors are often as large as the gaps between models; RH20T, with about 80 times the test windows, confirms the same ordering. Hyperparameters and input context follow each model's released inference protocol, so they are matched within a family but not across families.

## References {#references}

1. Felix Tristram, Benjamin D. Killeen, Nassir Navab. "Can Visual World Models See Force?" arXiv 2611.34422v1, November 25, 2026. [arxiv.org/abs/2611.34422](https://arxiv.org/abs/2611.34422)
2. Hao-Shu Fang et al. "RH20T: A Comprehensive Robotic Dataset for Learning Diverse Skills in One-Shot." ICRA 2024, arXiv 2307.00595. [arxiv.org/abs/2307.00595](https://arxiv.org/abs/2307.00595)
3. Quentin Garrido et al. "Intuitive physics understanding emerges from self-supervised pretraining on natural videos." arXiv 2502.11831, February 17, 2025. [arxiv.org/abs/2502.11831](https://arxiv.org/abs/2502.11831)
