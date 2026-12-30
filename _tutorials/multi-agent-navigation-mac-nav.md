---
layout: article-sky
article_variant: research-review
lang: en
title: "Multi-Agent Navigation via CoT Trace Sharing: MAC-Nav Architecture and Benchmarks"
seo_title: "Multi-Agent Navigation With CoT Sharing: MAC-Nav"
description: "How MAC-Nav runs training-free multi-agent navigation via 5-field CoT messages on Qwen2-VL-2B: 90% SR, 38.3% lower overlap, and context overload cliffs."
keywords: "multi agent navigation, embodied navigation, multi agent vision language navigation, mac nav, multi agent system"
tags: [robotics, multi-agent, navigation, embodied-ai, benchmarks]
categories: [frontier-research]
permalink: /tutorials/multi-agent-navigation-mac-nav/
thumbnail: "/images/multi-agent-navigation-mac-nav/cover.png"
og_image: "/images/multi-agent-navigation-mac-nav/cover.png"
date: 2026-12-30
last_modified_at: 2026-12-30
author_name: "AgentsPulse Editorial Team"
cover_alt: "Success rates across all MAC-Nav experimental conditions on 13 HM3D scenes with Qwen2-VL-2B-Instruct, showing the 73.3% single-agent baseline, 90% for N=5 and independent dual agents, 93% for minimal messages, and drops to 57%–63% for N=3, N=10, and rich messages"
cover_width: 1400
cover_height: 776
zoomable_images: true
paper_count: 1
research_scope: "Northeastern University · MAC-Nav (arXiv:2612.40565) · Habitat-Sim + HM3D + Qwen2-VL-2B-Instruct"
dek: "Two vision-language agents searching an unseen 3D house can cut redundant exploration by 38.3% without shared maps or fine-tuning—yet adding too many tokens or syncing every three steps drops success below a single agent."
key_takeaways:
  - "In MAC-Nav's 30-episode HM3D evaluation on Qwen2-VL-2B-Instruct, adding a second independent agent raises Success Rate from 73.3% to 90.0%; periodic CoT message exchange matches that 90.0% rate while cutting Exploration Overlap by 38.3% (6.67% to 4.12%)."
  - "Communication carries a latency and path-efficiency trade-off: Steps to Success rises from 19.0 for independent pairs to 33.8 for standard collaborative pairs, and SPL stays at 0.282 versus 0.733 for a single agent."
  - "Both overly frequent sync (N=3, 56.7% SR) and raw CoT excerpts (Rich messages, 63.3% SR) overwhelm the 2B VLM and fall below the 73.3% single-agent baseline; Minimal messages (location plus target status at N=5) reach the highest Success Rate (93.3%) and dual-agent SPL (0.350)."
  - "All numbers come from a small-scale setup—13 HM3D scenes, 30 episodes per condition on seed 42, single-instance simulator state swapping, and text-based CoT target confirmation rather than ground-truth simulator distance."
article_toc:
  - id: "mac-nav-multi-agent-navigation-architecture-how-cot-trace-sharing-works"
    label: "MAC-Nav Architecture"
  - id: "mac-nav-hm3d-benchmark-results-parallelism-vs-communication"
    label: "HM3D Benchmark Results"
  - id: "multi-agent-vlm-sync-frequency-ablation-why-n5-beats-n3-and-n10"
    label: "Sync Frequency Ablation"
  - id: "cot-message-richness-ablation-why-minimal-messages-beat-rich-excerpts"
    label: "Message Richness Ablation"
  - id: "multi-agent-vision-language-navigation-compared-mac-nav-vs-slam-commnet-and-co-navgpt"
    label: "Comparison & Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/navigation-vla-gear-nav/"
    title: "Navigation VLA Without Robot Demos: GEAR-Nav"
    description: "How a single-agent navigation VLA trains waypoint refinement from egocentric video."
  - url: "/tutorials/deepseek-super-agent-architecture/"
    title: "DeepSeek Super-agent: Router–Worker Multi-Agent Architecture"
    description: "How a resident Router coordinates isolated parallel Workers under tight context budgets."
  - url: "/tutorials/llm-based-robot-manipulation/"
    title: "LLM-Based Robot Manipulation With Sparse Keyposes"
    description: "How SOLVE cuts training-free robot LLM cost 12× using sparse 6-DoF keyposes."
---

When two vision-language agents search an unseen 3D house for a sofa, sharing full reasoning transcripts every few steps hurts **multi-agent navigation** more than staying silent. That is the sharpest engineering result from **MAC-Nav** (*Multi-Agent Collaborative Navigation via Text-Based Reasoning Trace Sharing*, [arXiv:2612.40565](https://arxiv.org/abs/2612.40565)), released on December 24, 2026 by Li Wang, Yi Gao, and Yasin Yazıcıoğlu at Northeastern University. Across 30 episodes on 13 HM3D indoor scenes running zero-shot `Qwen2-VL-2B-Instruct` in Habitat-Sim, adding a second agent raises Success Rate from **73.3% to 90.0%**, and exchanging structured 5-field summaries parsed from each agent's Chain-of-Thought (CoT) every 5 steps cuts redundant Exploration Overlap by **38.3%**—from 6.67% down to 4.12%—with zero model retraining, no shared semantic map, and no centralized planner.

That separation matters for anyone building embodied AI systems. Headline summaries often conflate the jump from 73.3% to 90.0% with the communication protocol itself, yet the paper's uncommunicating dual-agent control group already hits 90.0% in fewer steps (19.0 vs. 33.8). What MAC-Nav's CoT trace sharing actually delivers—and where it breaks down on a 2B-parameter VLM—reveals concrete design rules for lightweight text protocols across any [multi-agent system](/), from indoor robots to concurrent software agents.

## MAC-Nav multi-agent navigation architecture: how CoT trace sharing works

MAC-Nav coordinates two embodied agents by repurposing the Chain-of-Thought reasoning text each VLM already emits before picking a discrete action, parsing that trace into a five-field `AgentMessage`, and prepending it to the partner's prompt every `N` steps.

In standard **embodied navigation** pipelines built on zero-shot vision-language models, each agent receives an egocentric RGB frame and a goal string such as `"Find the sofa."`, generates step-by-step spatial reasoning (room identity, visible objects, intended turn), executes one discrete action—`MOVE_FORWARD` (0.25m), `TURN_LEFT` (10°), `TURN_RIGHT` (10°), or `STOP`—and discards the reasoning trace. Earlier CoT navigation work such as Nav-R1, ECoT, and NavCoT kept those traces strictly inside a single agent's decision loop.

MAC-Nav adds a four-part closed loop around `Habitat-Sim 0.3.3` and half-precision (FP16) `Qwen2-VL-2B-Instruct`, averaging 1.4 seconds per VLM inference step on an NVIDIA RTX A6000 (48GB). Instead of building a shared occupancy grid or training a differentiable message encoder, the framework treats the surrounding orchestration layer—much like [production agent harnesses that own state and control loops outside the model](/tutorials/agent-framework-harness-runtime-production/)—as a lightweight text router. Both agents run on the same frozen VLM weights, alternating poses inside a single Habitat-Sim instance via per-step state swapping to avoid OpenGL context conflicts.

### Negation-aware CoT parser and 5-field AgentMessage schema

Raw free-form reasoning traces are noisy and full of negative statements ("No sofa here", "I don't see a table"). Passing them straight through naive keyword matching would hallucinate objects into a partner's context. MAC-Nav's `CoT Parser` therefore executes three deterministic stages over a sliding window of the last `K` reasoning traces (the paper defines `K` in Algorithm 1 without specifying a numeric default or releasing the full regex dictionary):

1. **Word-boundary keyword extraction**: Regex matchers pull room names (`kitchen`, `hallway`), object names (`table`, `refrigerator`), and directional intent (`explore left`, `go through the door`) using strict word boundaries so substrings like `"indoor"` never trigger `"door"`.
2. **Negation filtering**: Explicit denials such as `"No sofa here"` or `"I don't see a table"` strip the mentioned object from the observed list, while existence-context phrases like `"sofa is not visible"` are distinguished as out-of-view rather than absent from the scene.
3. **Windowed field aggregation**: Extracted entries accumulate across the recent `K`-step trace window into a single structured `AgentMessage` containing five fields: `Location`, `Areas explored`, `Objects observed`, `Target found`, and `Suggestion`.

<img src="/images/multi-agent-navigation-mac-nav/cot-protocol-example.png" alt="MAC-Nav communication protocol example showing Agent A free-form CoT trace parsed with negation filtering and word-boundary matching into a 5-field AgentMessage and injected as a Partner Update block at the top of Agent B's prompt" width="1400" height="550" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Illustrative protocol walkthrough: Agent A's CoT trace passes through negation-aware parsing ("No sofa" excluded; "indoor" distinct from "door") into a 5-field AgentMessage injected ahead of Agent B's instruction and RGB frame. Source: Wang et al., arXiv:2612.40565 (Fig. 4).*

### Bidirectional coordinator sync and prompt injection

Every `N` steps (`t mod N = 0`), the `Coordinator` parses both agents' recent trace histories simultaneously and swaps their formatted blocks. Between sync intervals, each agent keeps navigating with the last partner update it received. On the next step, the `[Partner Update]` block is concatenated at the **very beginning** of the multimodal prompt—before both the goal instruction and the egocentric RGB image—so the VLM attends to spatial context before interpreting the current camera frame:

```text
[Partner Update - Step 5]
- Location: kitchen
- Areas: kitchen, hallway
- Objects: table, fridge
- Target: NOT found yet
- Suggestion: explore left
Find the sofa. [Image]
```

Episode termination also runs on text parsing rather than simulator coordinates. To suppress single-frame VLM hallucinations, MAC-Nav requires at least **10 navigation steps** followed by **three consecutive positive CoT confirmations** matching high-confidence phrases (`"I can see the sofa"`) while filtering goal-seeking or negated phrasing (`"looking for"`, `"need to find"`, `"no sofa"`).

<p><strong>Testing across VLM backbones.</strong> MAC-Nav's experiments stop at a single 2B model, and checking whether the same <code>N=5</code> sync cliff holds on larger vision-language models means running the same prompt protocol against several providers. Teams comparing models without juggling separate billing accounts can route those evaluations through a shared gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=multi-agent-navigation-mac-nav" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> as an option.</p>

## MAC-Nav HM3D benchmark results: parallelism vs communication

Adding a second agent drives the headline jump from **73.3% to 90.0% Success Rate**, while CoT communication's main contribution in the default five-field setup is cutting **Exploration Overlap by 38.3%** (from 6.67% to 4.12%) at the cost of slower discovery.

The main experiment evaluates three conditions across **30 episodes** on **13 HM3D scenes** (3 from the `example` split and 10 from `minival`, 5 of which have full semantic annotations) using seed 42, a 200-step budget, eight target categories (`sofa`, `bed`, `toilet`, `chair`, `table`, `TV`, `desk`, `couch`), and at least 2 meters of initial separation between paired agents:

- **C1 (Single Agent)**: One `Qwen2-VL-2B-Instruct` agent navigating alone.
- **C2 (Dual-Independent, `N=∞`)**: Two agents searching the same scene with zero communication.
- **C3 (Dual-Collaborative, `N=5`, standard)**: Two agents exchanging 5-field `AgentMessage` updates every 5 steps.

| Metric | C1: Single | C2: Indep. (`N=∞`) | C3: Collab. (`N=5`) |
|---|---|---|---|
| **Success Rate (SR)** | 73.3% (22/30) | 90.0% (27/30) | 90.0% (27/30) |
| **SPL** | **0.733** | 0.294 | 0.282 |
| **Steps to Success** | 29.3 | **19.0** | 33.8 |
| **Exploration Overlap** | — | 6.67% | **4.12%** (−38.3%) |

Three engineering realities stand out directly from Table II:

1. **Parallel coverage accounts for the 73.3% to 90.0% SR gain.** C2 and C3 both solve 27 of 30 episodes. Putting a second agent at a distinct starting position (≥2m apart) increases the chance that at least one camera view encounters the target before the 200-step cap expires.
2. **CoT sharing genuinely reduces spatial duplication.** Measured by the Jaccard index over visited discretized grid cells, C3 lowers Exploration Overlap from 6.67% to 4.12%. That 38.3% relative reduction confirms that a small 2B VLM can condition its room-level turns on structured natural-language summaries without a shared metric map.
3. **Deliberation slows time-to-target and lowers combined path efficiency.** Independent pairs reach the target in an average of **19.0 steps**, whereas standard collaborative pairs take **33.8 steps**—even slower than a lone agent's 29.3 steps. Single-agent SPL sits at 0.733 because only one agent's trajectory counts toward path length, while dual-agent conditions split travel across two bodies (C2: 0.294, C3: 0.282). The authors attribute C3's higher step count to prompt-processing overhead making the VLM more hesitant when reconciling partner updates with its own egocentric view, an interpretation left as hypothesis rather than directly isolated in the paper.

<img src="/images/multi-agent-navigation-mac-nav/main-benchmark-results.png" alt="Four-panel bar chart of MAC-Nav main benchmark results across Success Rate, Exploration Overlap, Steps to Success, and SPL for Single, Independent, and Collaborative conditions" width="1400" height="1048" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Main HM3D results across four metrics (30 episodes, 13 scenes, seed 42). Note: Exploration Overlap applies only to agent pairs; Table II lists Single Agent EO as "—" (plotted as 0.00% in the paper's figure). Source: Wang et al., arXiv:2612.40565 (Fig. 6).*

## Multi-agent VLM sync frequency ablation: why N=5 beats N=3 and N=10

On `Qwen2-VL-2B-Instruct`, syncing every **5 steps (`N=5`)** matches independent dual agents on Success Rate (90.0%) while reaching the lowest Exploration Overlap (4.12%); `N=3` (56.7%) and `N=10` (63.3%) both drop below the 73.3% single-agent baseline.

The first ablation varies sync interval `N` across `{3, 5, 10, ∞}` under Condition 3 with standard five-field messages:

| Metric | `N=3` | `N=5` (Best) | `N=10` | `N=∞` (C2) |
|---|---|---|---|---|
| **Success Rate (SR)** | 56.7% | **90.0%** | 63.3% | **90.0%** |
| **SPL** | 0.175 | 0.282 | 0.201 | **0.294** |
| **Steps to Success (STS)** | 48.5 | 33.8 | 38.8 | **19.0** |
| **Exploration Overlap (EO)** | 5.56% | **4.12%** | 6.38% | 6.67% |

Two failure modes bound the sweet spot from opposite directions:

- **Frequent updates (`N=3`) destabilize action selection.** Refreshing the prepended `[Partner Update]` every 3 steps drops SR by 33.3 percentage points (from 90.0% to **56.7%**), cuts SPL to **0.175**, stretches successful episodes to **48.5 steps**, and still yields worse spatial overlap (**5.56%**) than `N=5`. Because each forward step covers only 0.25m and each turn rotates 10°, three steps barely change an agent's room context, leaving the 2B decoder reacting to churning prompt prefixes rather than finishing a local scan.
- **Infrequent updates (`N=10`) inject stale spatial cues.** Waiting 10 steps between swaps drops SR to **63.3%** and pushes EO up to **6.38%**—nearly as redundant as zero communication (6.67%), while keeping the overhead of a prepended partner block that may describe a room the partner left several meters ago.

<img src="/images/multi-agent-navigation-mac-nav/sync-frequency-ablation.png" alt="Dual-axis line chart showing MAC-Nav Success Rate and Exploration Overlap across sync intervals N=3, N=5, N=10, and N=infinity, highlighting N=5 as the optimal balance" width="1400" height="902" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Sync frequency trade-off on 13 HM3D scenes (30 episodes/setting). N=5 matches N=∞ on Success Rate (90.0%) while reaching the lowest Exploration Overlap (4.12%). Source: Wang et al., arXiv:2612.40565 (Fig. 7).*

## CoT message richness ablation: why minimal messages beat rich excerpts

Sending only **Location and Target Status (`Minimal`)** at `N=5` achieves the highest overall Success Rate (**93.3%**, 28/30) and best dual-agent SPL (**0.350**), whereas appending raw CoT excerpts (`Rich`) slashes Success Rate by 26.7 percentage points below standard messages to **63.3%** (19/30).

The second ablation fixes `N=5` and tests three serialization formats for `AgentMessage`:

- **Minimal**: Location and target status only.
- **Standard**: All five fields (`Location`, `Areas explored`, `Objects observed`, `Target found`, `Suggestion`).
- **Rich**: All five fields plus a raw CoT excerpt from the partner.

| Metric (`N=5`) | Minimal | Standard | Rich |
|---|---|---|---|
| **Success Rate (SR)** | **93.3%** (28/30) | 90.0% (27/30) | 63.3% (19/30) |
| **SPL** | **0.350** | 0.282 | 0.243 |
| **Steps to Success (STS)** | 28.0 | 33.8 | 15.6\* |
| **Exploration Overlap (EO)** | 5.83% | **4.12%** | 5.56% |

*\*Rich's 15.6-step STS averages only its 19 successful episodes (versus 28 for Minimal and 27 for Standard), reflecting fast wins on easy scenes rather than faster overall search.*

The ablation splits cleanly into a **task-completion vs. spatial-deconfliction choice**. Minimal messages preserve attention capacity for egocentric visual grounding, beating even uncommunicating pairs on both SR (93.3% vs. 90.0%) and SPL (0.350 vs. 0.294), while trimming EO only modestly (5.83% vs. 6.67%). Standard five-field messages trade 3.3 points of SR and 5.8 extra steps to push EO down to **4.12%**. Rich messages lose on both axes: raw CoT paragraphs dilute the `"Find the <target>."` instruction inside a 2B VLM's context window, echoing the same strict context-budgeting discipline seen in [DeepSeek Super-agent's Inline-and-Spill Router–Worker architecture](/tutorials/deepseek-super-agent-architecture/) and [Vercel Board's structured lease-and-message coordination for coding agent swarms](/tutorials/vercel-board-agent-swarms/).

<img src="/images/multi-agent-navigation-mac-nav/message-richness-ablation.png" alt="Four-panel bar chart comparing Minimal, Standard, and Rich CoT message formats at N=5 across Success Rate, Exploration Overlap, Steps to Success, and SPL" width="1400" height="1044" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Message richness ablation at N=5. Minimal messages maximize Success Rate (93.3%) and SPL (0.350); Standard minimizes Exploration Overlap (4.12%); Rich drops SR to 63.3%. Source: Wang et al., arXiv:2612.40565 (Fig. 8).*

## Multi-agent vision language navigation compared: MAC-Nav vs SLAM, CommNet, and Co-NavGPT

MAC-Nav occupies a low-infrastructure niche in **multi-agent vision language navigation**: it coordinates frozen zero-shot VLMs through plain-text summaries, avoiding pre-built geometric maps, joint vector training, and centralized semantic planners.

| Paradigm / System | Communication Medium | Shared Map / Central Planner | Joint Retraining Required | Open-Ended Semantic Goals |
|---|---|---|---|---|
| **Classical SLAM / Frontier** (Burgard et al.) | Occupancy grid & frontier assignment | Yes (geometric map) | No | Limited (geometry-first) |
| **Learned Vector Comm** (CommNet, TarMAC, IC3Net) | Differentiable latent tensors | Usually decentralized | Yes (all agents jointly) | Task-specific; poor transfer |
| **Map-Based Multi-Robot LLM** (Co-NavGPT, CoELA, RoCo) | Semantic maps + language planner / modules | Yes (shared semantic map or central planner) | No (frozen LLMs) | High |
| **Single-Agent VLA / RL Nav** ([GEAR-Nav](/tutorials/navigation-vla-gear-nav/), [RUA-R1](/tutorials/robot-use-agent-rua-r1/)) | None (single-agent policy) | No | Yes (video energy / multi-sim RL) | High |
| **MAC-Nav** (Wang et al., 2026) | 2–5 field text parsed from CoT traces | **No** | **No** (zero-shot VLM) | High (bounded by 2B VLM) |

*Architectural comparison compiled from Wang et al. (Section 2 & Section 6). MAC-Nav was not benchmarked head-to-head against Co-NavGPT, CoELA, or RoCo on shared HM3D episodes.*

This zero-training, map-free design parallels training-free manipulation approaches such as [SOLVE's sparse 6-DoF keypose compression for LLM robot control](/tutorials/llm-based-robot-manipulation/), and complements broader embodied policy studies comparing [world action models against VLAs across 114 robot tasks](/tutorials/world-action-model-vs-vla/): removing heavy mapping and joint training lowers integration cost, while shifting failure modes onto prompt sensitivity and perception reliability.

Four evaluation boundaries determine how far these numbers generalize today:

- **Small evaluation footprint**: All results come from **13 of HM3D's 1,000 scenes** (only 5 with full semantic annotations), 30 episodes per condition, and one random seed (seed 42). On 30 episodes, the 3.3 percentage point gap between Minimal (28/30) and Standard/Independent (27/30) equals a single episode.
- **Text-based success detection**: Target arrival is scored by three consecutive positive CoT self-confirmations after step 10 rather than ground-truth Euclidean distance in Habitat-Sim, introducing potential false positives or missed detections when the 2B model misdescribes furniture.
- **Simulated alternation and single backbone**: Both agents time-share one Habitat-Sim process via state swapping at ~1.4s/step on an RTX A6000, and no larger VLM, navigation-specialized VLM, or 3+ agent team was evaluated.
- **No public reference implementation yet**: As of December 30, 2026, the paper lists no public GitHub repository, leaving the exact `K` trace window and regex lexicon unverified outside the manuscript.

For teams designing a **multi-agent system** around compact VLMs or edge LLMs, the actionable lesson from MAC-Nav holds across indoor robots and multi-agent tool runners alike: treat inter-agent communication as a **strictly budgeted schema** rather than forwarding raw reasoning transcripts. Start with a minimal two-field state header (`location` + `target status`) synced at a moderate cadence, measure against an uncommunicating parallel baseline first, and add extra fields only when spatial or work-duplication metrics justify the extra tokens and step latency.

## References

1. Li Wang, Yi Gao, and Yasin Yazıcıoğlu (Northeastern University). *MAC-Nav: Multi-Agent Collaborative Navigation via Text-Based Reasoning Trace Sharing*. arXiv:2612.40565v1, December 24, 2026. [https://arxiv.org/abs/2612.40565](https://arxiv.org/abs/2612.40565)
2. Peng Wang et al. *Qwen2-VL: Enhancing Vision-Language Model's Perception of the World at Any Resolution*. arXiv:2409.12191, 2024. [https://arxiv.org/abs/2409.12191](https://arxiv.org/abs/2409.12191)
3. Peter Anderson, Angel Chang, Devendra Singh Chaplot et al. *On Evaluation of Embodied Navigation Agents*. arXiv:1807.06757, 2018. [https://arxiv.org/abs/1807.06757](https://arxiv.org/abs/1807.06757)
4. Q. Liu, T. Huang, Z. Zhang, and H. Tang. *Nav-R1: Reasoning and Navigation in Embodied Scenes*. arXiv:2509.10884, 2025. [https://arxiv.org/abs/2509.10884](https://arxiv.org/abs/2509.10884)
5. Zhao Mandi, Shreeya Jain, and Shuran Song. *RoCo: Dialectic Multi-Robot Collaboration with Large Language Models*. arXiv:2307.04738, 2024. [https://arxiv.org/abs/2307.04738](https://arxiv.org/abs/2307.04738)
