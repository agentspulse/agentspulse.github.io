---
layout: article-sky
article_variant: research-review
lang: en
title: "World Action Model Architecture: The 72 Attention Heads That Steer Robot Manipulation"
seo_title: "World Action Model Architecture: Which Heads to Fine-Tune"
description: "World action model architecture, head by head: 72 of 720 attention heads find grasps and track motion, and training only those paths beats full fine-tuning."
keywords: "world action model architecture, world action models explained, world action models wams, headlight, zero-wam, lingbot-va, robotwin, parameter-efficient fine-tuning"
tags: [robotics, world-models, embodied-ai, fine-tuning, research]
categories: [frontier-research]
permalink: /tutorials/world-action-model-architecture/
thumbnail: "/images/world-action-model-architecture/cover.jpg"
og_image: "/images/world-action-model-architecture/cover.jpg"
date: 2026-11-30
last_modified_at: 2026-11-30
author_name: "AgentsPulse Editorial Team"
cover_alt: "HeadLight overview figure: (a) a pick-and-place episode split into approach, grasp, transport, release and retract, with interaction points marked in purple and motion phases in green, and two failure cases where the robot misses the cube or drops it; (b) a world action model with rows of video heads and action heads, a few highlighted as Next-Interaction Heads (purple) and Motion Heads (green), with examples of a head attending to the grasp and release targets and a head whose cross-frame attention matches optical flow"
cover_width: 1716
cover_height: 808
zoomable_images: true
review_eyebrow: "Robot learning research"
research_scope: "The HeadLight preprint (arXiv 2611.33963v1, November 25, 2026) including its appendix, the HeadLight project page, and the Google results page for \"world action model architecture\", all read November 30, 2026"
scope_note: "HeadLight is a five-day-old preprint and its code is listed as coming soon. Every success rate below is the authors' own measurement; we found no independent reproduction or public discussion yet. Figures are from the HeadLight project page."
dek: "World action models generate a robot's future video and its actions in one transformer. A new preprint from UC Berkeley, the University of Toronto, USC and MIT finds that a handful of their attention heads decide where the gripper goes next and how things move, and that fine-tuning only those heads generalizes better than full fine-tuning or LoRA."
key_takeaways:
  - "In a joint-attention world action model, every action head reads the keys and values of the video head at the same layer and index, so picking a video head also picks its action partner."
  - "Out of 720 video heads in Zero-WAM, 24 Next-Interaction Heads track the next grasp or release target and 48 Motion Heads follow optical flow; removing the 48 Motion Heads drops unseen-task success from 57.9% to 0.94%, against 47.4% for 48 random heads."
  - "HeadLight trains the 24 interaction heads plus the 48 action heads paired with the Motion Heads, 113.3M parameters or 1.1% of Zero-WAM's 10.0B, and reaches 62.28% on six unseen RoboTwin 2.0 tasks against 57.89% for full fine-tuning and 58.66% for an equally sized LoRA."
  - "On a real Franka Panda arm, unseen-task success rises to 68.75% on Zero-WAM and 72.50% on LingBot-VA, about 9 and 11 points above LoRA, from 20 rollouts per task."
  - "Finding the interaction heads needs demonstrations labeled with the next interaction target, the gains are the authors' own numbers, and the code is not public yet."
article_toc:
  - id: "world-action-model-architecture"
    label: "Joint Attention"
  - id: "interaction-and-motion-heads"
    label: "Two Head Families"
  - id: "head-ablation"
    label: "Head Ablation"
  - id: "headlight-fine-tuning"
    label: "What HeadLight Trains"
  - id: "robotwin-benchmark"
    label: "RoboTwin Benchmark"
  - id: "real-robot-results"
    label: "Real Robot"
  - id: "heads-in-other-wams"
    label: "Other WAMs"
  - id: "headlight-limitations"
    label: "Limits and Code"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/physical-agents-world-action-models/"
    title: "World Action Models"
    description: "Why physical agents need video-predicting world models alongside VLA policies."
  - url: "/tutorials/libero-benchmark-results/"
    title: "LIBERO Benchmark Results"
    description: "Why near-perfect LIBERO scores no longer separate robot policies."
  - url: "/tutorials/bit-flip-attack-vla/"
    title: "Bit Flip Attack on VLA Models"
    description: "How flipping 68 weight bits plants a backdoor in a robot policy."
---
A world action model architecture packs two jobs into one transformer: predicting how a scene will look over the next few frames and producing the robot actions that make it happen. A preprint posted to arXiv on November 25, 2026 by Yuze Zhu, Trevor Darrell, Roei Herzig and colleagues at UC Berkeley, the University of Toronto, USC and MIT looks inside two of these models and finds that a small, fixed set of attention heads handles two core manipulation skills: locating the next contact point and tracking motion. Their method, HeadLight, fine-tunes only those heads.

In Zero-WAM, 72 of the 720 video attention heads stand out. Switching off 48 of them at inference drops success on unseen RoboTwin tasks from 57.9% to under 1%. Training only the heads tied to those 72, about 1.1% of the model's parameters, lifts unseen-task success to 62.28%, above both full fine-tuning and a LoRA adapter of the same size.

## World action model architecture: joint video and action attention {#world-action-model-architecture}

World action models (WAMs) are robot policies that generate future video and actions together, and the joint-attention version studied here runs both through one transformer with a video stream and an action stream. At every layer, each action head attends to the video tokens by querying the keys and values of its partner video head, the one with the same layer and head index. That one-to-one pairing is what HeadLight exploits: once you know which video heads matter, you also know which action heads read from them.

The two models in the paper wire this up differently. Zero-WAM keeps separate video and action streams coupled through joint attention and is told what to do with an in-context human demonstration video. LingBot-VA processes future video and action tokens in a single transformer with shared attention weights and takes a language instruction. Both use 30 transformer layers with 24 heads of dimension 128 per layer, which gives 720 video heads to examine. Zero-WAM has 10.0B parameters in total.

For a broader look at where world action models sit next to vision-language-action (VLA) policies, see our earlier review of [world action models for physical agents](/tutorials/physical-agents-world-action-models/). The rest of this article stays inside the transformer.

## Next-Interaction Heads and Motion Heads in world action models {#interaction-and-motion-heads}

Next-Interaction Heads are the attention heads that lock onto where the gripper will grasp or release next, and Motion Heads are the ones whose attention across frames follows how the arm and objects move. The authors start from a simple split of manipulation into discrete contact events and continuous motion, then score every video head of a frozen WAM on each.

To find Next-Interaction Heads, they mask the video token covering the upcoming interaction target and measure how much a head's output changes. The same test runs on four control tokens: a random token, one at the same distance from the gripper, the previous target and the target after next. A head only scores well if losing the true next target hurts it more than losing any of the controls, which filters out heads that simply attend to whatever is salient. In Zero-WAM, head 23 of layer 10 is one of them: its attention sits on the object to be grasped, then moves to the release spot once the object is in hand.

For Motion Heads, each head's attention from the current frame to the previous frame is turned into a motion field, where every patch points to the patch it attends to one frame earlier. Heads are ranked by the cosine similarity between that field and optical flow.

<img src="/images/world-action-model-architecture/motion-head-optical-flow.jpg" alt="Four panels over the same frame of a robot arm placing bread in a basket: the top-left and bottom-left show optical flow as blue arrows; the top-right shows Motion Head L7h0, whose green arrows follow the arm and gripper much like the flow; the bottom-right shows random head L7h20, whose gray arrows point in scattered directions across the frame" width="850" height="704" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Motion Head L7h0 against optical flow, with random head L7h20 for comparison. From the HeadLight project page.*

Discovery needs one teacher-forced forward pass over a few demonstrations per task and no gradients. The top 24 heads by interaction score and the top 48 by motion score are kept and reused across downstream tasks. The two sets do not overlap. The Motion Head set stays stable even when selection uses a single demonstration per task; the interaction set becomes more consistent as more demonstrations are added.

## World action model head ablation: what breaks without each head family {#head-ablation}

Removing either head family at inference causes a large, specific failure, far bigger than removing the same number of random heads. The authors zeroed each group in Zero-WAM after full fine-tuning and ran the six unseen RoboTwin tasks:

| Heads removed at inference | Success on unseen tasks |
|---|---|
| None | 57.9% |
| 24 random heads | 53.9% |
| 24 Next-Interaction Heads | 40.61% |
| 48 random heads | 47.4% |
| 48 Motion Heads | 0.94% |

*Zero-WAM after full fine-tuning, from Figure 6 of the HeadLight paper.*

The failures look different. Without Next-Interaction Heads, the predicted video shows an imprecise grasp and the executed rollout misses the cup. Without Motion Heads, the predicted video shows ghosted, inflated objects, the cup is never lifted and execution stalls. Removing equal numbers of random heads leaves those rollouts largely intact.

The paper also checks how many heads each family needs. Going beyond the top 24 interaction heads increasingly disturbs video prediction without improving unseen-task success, while adapting the action heads paired with Motion Heads keeps helping up to 48. Those two numbers set HeadLight's budget.

## HeadLight fine-tuning: which parameters it updates {#headlight-fine-tuning}

HeadLight fine-tunes 24 video heads and 48 action heads and freezes everything else. Each pathway gets its own loss signal from the same forward pass:

- **Video pathway.** The video-prediction loss updates only the 24 Next-Interaction Heads, which sharpens where grasps and releases appear in the predicted video.
- **Action pathway.** The 48 video Motion Heads stay frozen, since they already encode scene motion. The action loss updates the 48 action heads paired with them, so the generated actions learn to follow the predicted motion without any optical-flow supervision during training.

<img src="/images/world-action-model-architecture/headlight-method-overview.jpg" alt="HeadLight method in three steps: (1) from demos and a pretrained WAM with 720 heads, Next-Interaction heads are found by masking the next target against same-distance, after-next and random controls, and Motion heads by agreement with optical flow, giving a layer-by-head grid with 24 purple and 48 green heads selected; (2) ablation results where removing selected Next-Interaction heads makes the robot miss the cup and removing Motion heads leaves a ghosted, inflated cup that is not lifted, while removing random heads still succeeds; (3) fine-tune only those heads, with fire icons on selected video and action heads and snowflakes on frozen ones" width="1883" height="1112" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*HeadLight's three steps: find the two head groups, verify them by ablation, fine-tune only those heads. From the HeadLight project page.*

Each selected head gets a zero-initialized additive update on the 128 output rows of its query, key and value projections, including biases, and on the 128 input columns of the output projection. That is 1.57M trainable parameters per head and 113.3M in total, 1.1% of Zero-WAM's 10.0B. All other heads, the feed-forward layers, normalizations and embeddings stay frozen, which cuts training memory compared with full fine-tuning. Because the updates are additive on existing linear layers, they merge into the base weights after training, so inference cost and architecture do not change.

On LingBot-VA, where video and action tokens share one set of attention weights, HeadLight applies interaction-head updates only to video tokens and motion-head updates only to action tokens, keeping separate updates when a head is in both sets.

## HeadLight vs full fine-tuning vs LoRA on RoboTwin {#robotwin-benchmark}

On six RoboTwin 2.0 tasks the models never saw during adaptation, HeadLight scores 62.28% on Zero-WAM, against 57.89% for full fine-tuning and 58.66% for LoRA. All methods start from the same checkpoint, train on the same 43 seen bimanual tasks and are scored over 100 trials and three seeds per task. LoRA uses rank 77 on the query, key, value and output projections of every head, which matches HeadLight's budget at 113.5M parameters.

| Method | Trainable parameters | Zero-WAM, unseen avg. | LingBot-VA, unseen avg. |
|---|---|---|---|
| No adaptation | – | 44.95% | 15.47% |
| Full fine-tuning | 10.0B (all) | 57.89% | 32.61% |
| LoRA, rank 77 | 113.5M | 58.66% | 34.11% |
| HeadLight | 113.3M | 62.28% | 38.17% |

*Average success on six unseen RoboTwin 2.0 tasks, from Table 1 of the HeadLight paper. Parameter counts are for Zero-WAM.*

Zero-WAM trains for 2,000 steps and LingBot-VA for 10,000. The released LingBot-VA RoboTwin checkpoint had been trained on all 50 tasks, including the held-out ones, so the authors first re-adapted the pretrained model to the 43 seen tasks to get a clean starting point. One RoboTwin task, Open Microwave, is excluded because of a simulator issue.

The gains are uneven across tasks. On Zero-WAM, HeadLight lifts "place object on scale" from 43.33% under full fine-tuning to 54.00% and "place bread in basket" from 42.67% to 52.67%, ties full fine-tuning on "stamp seal" at 73.33%, and falls behind it on "stack blocks three", 7.67% against 11.33%. LingBot-VA scores 0% on stack blocks three with every method.

<img src="/images/world-action-model-architecture/place-object-on-scale-rollout.jpg" alt="Two rows of six head-camera frames from the unseen task place object on scale at matching steps t equals 56, 80, 96, 112, 128 and the end: in the Full FT row the gripper reaches the gray object but never lifts it and the episode ends at t equals 400 marked Failure; in the HeadLight row the gripper grasps the object, carries it onto the digital scale and the episode ends at t equals 133 marked Success" width="1695" height="412" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Same unseen scene, Zero-WAM: full fine-tuning closes on the object but fails to lift it; HeadLight places it on the scale. From the HeadLight project page.*

The paper also separates the two pathways. Training only the interaction heads (37.8M parameters) reaches 56.17%, and training only the motion pathway (75.5M) reaches 56.11%; each beats a random-head control of the same size, at 52.22% and 54.33%. Training 113.3M parameters' worth of random heads gives 57.33%. Combining both selected pathways adds about six points over either alone, which is the paper's case that the two families do complementary work.

## HeadLight on a real Franka robot {#real-robot-results}

HeadLight also leads on a real 7-DoF Franka Panda arm, and its margin over full fine-tuning roughly doubles on tasks the policy was not trained on. The setup uses a third-person ZED 2i camera and a wrist-mounted ZED Mini. Each model is adapted on four tasks with 100 teleoperated demonstrations apiece, then tested on those four and on four unseen tasks that recombine the same plush toys, plate, bowl and drawer into new goals, with 20 rollouts per task.

<img src="/images/world-action-model-architecture/franka-real-robot-tasks.jpg" alt="Real-robot setup: a Franka Panda arm over a green tabletop with a yellow drawer, a bowl with a lemon plush and a blue plate with a strawberry plush, a ZED 2i camera on a stand and a ZED Mini on the wrist; seen tasks are strawberry plate, red cube on plate, two plushies and cube drawer; unseen tasks are swap plushies, lemon plate, lemon drawer and strawberry drawer" width="1308" height="525" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Real-robot workspace with four seen and four unseen tasks. From the HeadLight project page.*

| Model and method | Seen tasks | Unseen tasks |
|---|---|---|
| Zero-WAM + full fine-tuning | 80.00% | 48.75% |
| Zero-WAM + LoRA | 77.50% | 60.00% |
| Zero-WAM + HeadLight | 87.50% | 68.75% |
| LingBot-VA + full fine-tuning | 73.75% | 50.00% |
| LingBot-VA + LoRA | 71.25% | 61.25% |
| LingBot-VA + HeadLight | 83.75% | 72.50% |

*Average success over four tasks per split, 20 rollouts each, from Table 8 of the HeadLight paper.*

Each cell averages 80 rollouts, so a single extra success moves it by 1.25 points; the table supports the direction of the result more firmly than the exact margins.

## Do other world action models have the same heads? {#heads-in-other-wams}

The same two head families show up in four other public world action models, but how much they matter depends on whether actions are computed from predicted future frames. The authors re-ran head discovery on released checkpoints of Fast-WAM, Motus, an OpenWAM model and Cosmos3-Edge, then removed the heads at inference without any fine-tuning:

| Model | Benchmark | Original | Remove random heads (interaction / motion) | Remove Next-Interaction Heads | Remove Motion Heads |
|---|---|---|---|---|---|
| Fast-WAM | RoboTwin 2.0 | 91.9% | 90.0% / 91.8% | 85.6% | 90.5% |
| Motus | RoboTwin 2.0 | 88.7% | 85.9% / 85.0% | 85.5% | 75.8% |
| OpenWAM | LIBERO | 99.3% | 98.6% / 99.4% | 91.9% | 98.5% |
| Cosmos3-Edge | LIBERO | 98.0% | 81.9% / 96.6% | 51.7% | 37.5% |

*Inference-time head ablation on released checkpoints, from Table 4 of the HeadLight paper.*

Cosmos3-Edge reacts most strongly to both. Motion Heads barely matter in Fast-WAM, which does not generate future frames at inference and denoises actions from current-frame features, and in the OpenWAM model, whose action tokens also see the clean current frame and which replans after executing 10 of its 32 predicted steps. Removing interaction heads hurts Motus least because its action tokens can also attend to a separate vision-language understanding branch that encodes the current image and instruction. If you are choosing where to adapt a world action model, that routing question comes first: heads only help if the action stream actually reads from them. LIBERO scores near 99% leave little room to show gains, as our [LIBERO benchmark analysis](/tutorials/libero-benchmark-results/) explains.

## HeadLight limitations and code availability {#headlight-limitations}

HeadLight's code is listed as "coming soon" on the project page, and five days after the preprint we found no independent reproduction or public discussion. Every number in this article is the authors' measurement.

Two requirements limit where the method applies today. Finding Next-Interaction Heads needs demonstrations annotated with the upcoming interaction target, though the selected heads are then reused across tasks. Finding Motion Heads relies on attention from the current frame to the previous one, so world action models with a different temporal attention design need another discovery method. The experiments were run on 8 NVIDIA A100 or H100 GPUs.

For teams adapting a world action model to new tasks, the reusable part is the procedure rather than the specific head indices: score video heads on next-target dependence and on agreement with optical flow, confirm with a random-head ablation, and spend the trainable budget there instead of spreading a LoRA across every head. Small, targeted weight edits can also change a robot policy for the worse, as the [68-bit backdoor in VLA models](/tutorials/bit-flip-attack-vla/) shows. For a contrasting approach that drives a robot with a general-purpose model instead of a fine-tuned policy, see the [GPT-6 Astra robotics benchmark](/tutorials/gpt-6-astra-robotics/); for interactive world models outside robotics, see the [Genie 4 API guide](/tutorials/genie-4-api/).

## References {#references}

1. Yuze Zhu, Jacky Li, Yusen Luo, Ken Jiankun Zheng, Chancharik Mitra, Trevor Darrell and Roei Herzig, ["Targeted Adaptation of World-Action Models via Interaction and Motion Heads"](https://arxiv.org/abs/2611.33963), arXiv 2611.33963v1, November 25, 2026 ([HTML version](https://arxiv.org/html/2611.33963) with appendix).
2. HeadLight authors, [HeadLight project page](https://headlight-wam.github.io/), UC Berkeley, University of Toronto, USC and MIT, accessed November 30, 2026.
3. Zero-WAM authors, ["Zero-WAM: In-Context World-Action Modeling from Human Videos for Open-Ended Task Generalization"](https://arxiv.org/abs/2608.26103), arXiv 2608.26103, August 26, 2026, the main backbone in the HeadLight experiments.
