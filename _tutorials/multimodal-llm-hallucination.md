---
layout: article-sky
article_variant: research-review
lang: en
title: "Multimodal LLM Hallucination: How EVA Checks Visual Evidence Before It Answers"
seo_title: "Multimodal LLM Hallucination: How EVA Checks the Evidence"
description: "Multimodal LLM hallucination survives debate and self-refine. EVA, a training-free visual agent, replans tool calls and checks answers against evidence."
keywords: "multimodal llm hallucination, multimodal hallucination benchmark, multimodal hallucination detection, iterative tool replanning, evidence-seeking visual agent, EVA"
tags: [multimodal, hallucination, tool-use, visual-agents, research]
categories: [frontier-research]
permalink: /tutorials/multimodal-llm-hallucination/
thumbnail: "/images/multimodal-llm-hallucination/cover.jpg"
og_image: "/images/multimodal-llm-hallucination/cover.jpg"
date: 2026-11-30
last_modified_at: 2026-11-30
author_name: "AgentsPulse Editorial Team"
cover_alt: "EVA framework overview: an input question and image enter Selective Evidence Routing, which sends simple or low-risk queries to a direct VLM answer and complex or high-risk queries to the EVA pipeline; Iterative Evidence Acquisition loops through Planner, Tool Executor, Observation and Replanner while an evidence buffer stores OCR text, grounding and DrawLine results; Evidence-Consistent Reasoning synthesizes a candidate answer, verifies it against the evidence and outputs the final answer"
cover_width: 1600
cover_height: 900
zoomable_images: true
paper_count: 1
review_eyebrow: "Multimodal agents"
research_scope: "The EVA paper from Peking University (arXiv 2611.33706v1, November 25, 2026, full PDF), its code repository and tool setup guide, the project page, and the Google results page for \"multimodal llm hallucination\", read November 30, 2026"
scope_note: "All benchmark, latency and failure-analysis numbers are the authors' own measurements. Ablations and the controlled tool-use comparison cover one benchmark (HallusionBench) and one backbone (Qwen2.5-VL-7B). We found no independent replication or community evaluation yet. Figures are from the authors' project page."
dek: "Peking University researchers built EVA, a training-free agent that answers image questions by collecting evidence with OCR, object grounding and chart-reading tools, revising its tool plan when the evidence is weak, and rejecting answers the evidence does not support. On a 7B open model it lifts HallusionBench from 46.4 to 54.4 at under half the latency of multi-agent debate."
key_takeaways:
  - "Multimodal LLM hallucination often comes from an unchecked visual assumption. Debate and self-refine run in language space, so several agents that misread the same image can agree on the same wrong answer."
  - "EVA routes easy questions to a direct answer and sends hard ones through a loop of tool calls, replanning and a final check that the answer is entailed by the collected evidence."
  - "With Qwen2.5-VL-7B, EVA raised HallusionBench from 46.4 to 54.4 and MMMU from 45.0 to 51.4. It does not win every metric: on POPE F1 it trails MUG, and on InternVL3-14B it scores below direct inference."
  - "With the same tools and backbone, EVA beat one-shot tool use by 2.3 points, ReAct by 2.9 and a self-refine pass over identical evidence by 1.3, at 9.84 seconds per sample against 26.35 for MUG."
  - "In 50 failure cases, 68% went wrong while collecting evidence, mostly from the wrong tool or wrong parameters. Running the released code needs Linux, NVIDIA GPUs and three separate tool environments."
article_toc:
  - id: "multimodal-llm-hallucination-vs-multi-agent-debate"
    label: "Why Debate Fails"
  - id: "eva-architecture"
    label: "EVA Architecture"
  - id: "iterative-tool-replanning"
    label: "Iterative Tool Replanning"
  - id: "multimodal-hallucination-detection"
    label: "Answer Verification"
  - id: "multimodal-hallucination-benchmark-results"
    label: "Benchmark Results"
  - id: "eva-vs-react-and-self-refine"
    label: "EVA vs ReAct"
  - id: "eva-latency-and-tool-cost"
    label: "Latency and Cost"
  - id: "eva-failure-cases"
    label: "Failure Cases"
  - id: "how-to-run-eva-locally"
    label: "Running EVA"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/ocria-nano-1/"
    title: "OCRia-nano-1 Benchmarks"
    description: "How small OCR models compare, the tool EVA calls most often."
  - url: "/tutorials/claude-code-verification/"
    title: "Claude Code Verification"
    description: "Setting up checks that agents cannot talk their way past."
  - url: "/tutorials/agent-framework-harness-runtime-production/"
    title: "Agent Harnesses in Production"
    description: "Why the tool loop and its state live in the harness, not the framework."
---
A multimodal LLM hallucination can survive any amount of discussion if every participant misread the image the same way. Three agents debating a photo of a speed-limit sign can settle on "50" when the sign says "30". EVA, an Evidence-seeking Visual Agent from Peking University posted to arXiv on November 25, 2026, handles that case differently: it crops the sign with an object-grounding tool, switches to OCR when that is not enough, reads "30" and then checks that its final answer matches what the tools returned. The method needs no training, and the authors released code for two open models.

## Multimodal LLM hallucination vs multi-agent debate: why agreement is not evidence {#multimodal-llm-hallucination-vs-multi-agent-debate}

Multimodal LLM hallucination often starts with a perception error, and debate or self-refine cannot fix an error that every reasoning path shares. Those methods judge an answer by agreement, consistency or confidence in language space. When each agent reads the same wrong number off the image, more rounds only make the wrong answer more confident.

The EVA authors, Ting Lei, Yu Chen and Yang Liu, frame hallucination as a failure of evidence acquisition and verification. Their fix is to make the model look again with tools that return checkable output: OCR for text, GroundingDINO for locating objects, and a chart reader for bar values.

<img src="/images/multimodal-llm-hallucination/debate-vs-evidence.jpg" alt="EVA Figure 1: on the left, three agents in a multi-agent debate look at a speed limit 30 sign over several rounds, two of them insist it is 50 and the majority or judge decision is 50, which is wrong; on the right, EVA makes an initial grounding call on the sign region, replans and switches to OCR, reads 30, verifies that the extracted text is consistent with the sign region and answers 30" width="1536" height="1024" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 1 from the EVA paper: opinion-driven debate converges on a shared misreading, while EVA grounds the sign, replans to OCR and verifies the reading.*

Adding tools does not settle the problem on its own. The paper names two ways tool-augmented models still go wrong: they call the wrong tool or pass bad parameters, and they ignore or contradict the evidence they just collected. EVA's design targets both, and the same distinction shows up again in its failure analysis. Harness builders will recognize the pattern from [production agent loops, where tool calls and their state live in the harness](/tutorials/agent-framework-harness-runtime-production/) around the model.

## EVA architecture: routing, replanning and verification {#eva-architecture}

EVA's architecture has three stages: a router that decides whether a question needs external evidence, an evidence-acquisition loop that plans, runs and revises tool calls, and an answer stage that writes a candidate from the evidence and then verifies it. Easy questions take a fast path straight to the base vision-language model.

The overview at the top of this page, taken from the authors' project page (Figure 2 in the paper), traces one question through all three stages: asked whether the pizza on a box is pepperoni, EVA reads "Margherita" from the box text and answers no.

- **Selective Evidence Routing** predicts whether a question needs external evidence. On HallusionBench it sent only 19.87% of samples into the tool pipeline, for an average of 0.323 tool calls per sample.
- **Iterative evidence acquisition** keeps a shared evidence buffer across rounds and lets each observation shape the next tool plan.
- **Evidence-consistent reasoning** writes a candidate answer from the buffer, then checks whether the evidence actually supports it.

The released code wires this to five tools (OCR, GroundingDINO, DrawLine, DrawShape and GetBarInfo) and to two backbones, Qwen2.5-VL-7B-Instruct and InternVL3-14B. Nothing is fine-tuned. That separates EVA from earlier tool-using models such as LLaVA-Plus, CogCoM and TACO, which learn tool use from curated training data.

## Iterative tool replanning: how EVA recovers from a bad tool call {#iterative-tool-replanning}

Iterative tool replanning means EVA inspects the evidence after each round of tool calls and issues a new plan when that evidence is incomplete, irrelevant or uncertain. New results are added to the evidence buffer, so later rounds build on earlier ones instead of starting over.

A single tool pass fails in predictable ways. The first plan may pick an unsuitable tool, crop the wrong region or use OCR settings that miss the text. The paper's example: if object grounding cannot find the queried entity, EVA can switch to OCR or rewrite the target description and try again.

The behavior shows up in the logs. On HallusionBench, the share of samples that called a tool rose from 20.34% in the first round to 56.61% in the second round, meaning that once EVA decided to look, it usually went back for more. Samples that triggered tools scored 76.72% accuracy against 68.37% for samples answered directly, even though the tool path handles the harder, perception-heavy questions. OCR was the most frequently called tool, followed by chart reading and grounding, which fits the paper's view that much of the remaining hallucination comes from reading text and structured visuals. If OCR quality is your bottleneck, our [OCRia-nano-1 benchmark comparison](/tutorials/ocria-nano-1/) covers how small OCR models differ on real documents.

Removing replanning cost 3.1 points on HallusionBench (54.4 to 51.3) in the authors' ablation with Qwen2.5-VL-7B.

## Multimodal hallucination detection: verifying the answer against the evidence {#multimodal-hallucination-detection}

EVA detects a hallucinated answer by testing whether the candidate answer is entailed by the collected evidence; if the answer ignores an observation, contradicts a tool output or rests on an unsupported assumption, the verifier revises it or rejects that reasoning path. This check runs after the answer is written, as a separate step.

It exists because good evidence does not guarantee a faithful answer. In a case on the project page, EVA was asked whether China, Hong Kong SAR was the leading importer of gold, silverware and jewelry in 2018. GetBarInfo returned Switzerland at 16,000 million US dollars and Hong Kong at 13,500, yet the synthesis step still answered "yes", putting Hong Kong at about 15,000. The consistency check compared that answer with the tool output and changed it to "no".

<img src="/images/multimodal-llm-hallucination/consistency-verification-example.jpg" alt="EVA example: the question asks whether China, Hong Kong SAR was the leading importer of gold, silverware and jewelry in 2018; EVA plans a GetBarInfo call, the tool returns Switzerland 16000, China Hong Kong SAR 13500, United Arab Emirates 13500 and United States 12000 million US dollars; answer synthesis still says yes at about 15,000 million; consistency verification notes the answer contradicts the evidence because Switzerland is higher and changes the final answer to no" width="1400" height="1399" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Worked example from the EVA project page: GetBarInfo returns the right values, the synthesis step still answers "yes", and the consistency check flips it to "no".*

In the ablation, dropping this verification step hurt more than dropping replanning: HallusionBench fell from 54.4 to 50.6, with figure accuracy down 4.5 points and question accuracy down 3.8. Removing both replanning and verification left 48.6, so each step catches errors the other misses. The same idea, checking an agent's claim against an independent signal it cannot argue with, is what makes [verification gates for coding agents](/tutorials/claude-code-verification/) hold up.

## Multimodal hallucination benchmark results: HallusionBench, POPE, MMStar and MMMU {#multimodal-hallucination-benchmark-results}

On the four multimodal hallucination and reasoning benchmarks the authors ran through VLMEvalKit, EVA gave its largest gain on HallusionBench and smaller gains elsewhere. HallusionBench (346 samples) uses misleading visual cues to provoke hallucination; POPE (3,000 yes/no questions) tests object hallucination; MMStar (1,500 questions) and MMMU (11,500 college-level problems) measure general multimodal reasoning.

| Method (backbone) | MMMU acc. | MMStar acc. | HallusionBench avg. | POPE F1 |
|---|---|---|---|---|
| Qwen2.5-VL-7B, direct | 45.0 | 61.2 | 46.4 | 85.9 |
| Qwen2.5-VL-7B + Self-Refine | 45.8 | 61.5 | 48.8 | 84.0 |
| Qwen2.5-VL-7B + MAD-Judge | 47.4 | 62.3 | 50.2 | 83.5 |
| Qwen2.5-VL-7B + MUG | 50.3 | 63.8 | 53.8 | **87.4** |
| Qwen2.5-VL-7B + EVA | **51.4** | **64.3** | **54.4** | 87.3 |
| InternVL3-14B, direct | 59.8 | 68.7 | 55.1 | 89.5 |
| InternVL3-14B + MUG | 60.7 | **69.1** | 58.0 | **91.1** |
| InternVL3-14B + EVA | **62.7** | **69.1** | **58.8** | 88.9 |

*Source: Table 1 of the EVA paper. MAD-Judge is multi-agent debate with a judge; MUG is Multi-agent Undercover Gaming, which uses counterfactual image edits to expose hallucinating agents. All scores are the authors' runs.*

On the 7B model, EVA's HallusionBench average of 54.4 is higher than the table's GPT-4V (46.5) and Claude 3.5 Sonnet (49.9) entries, both older proprietary models. MUG, the strongest multi-agent baseline, comes within 0.6 points on HallusionBench and edges EVA on POPE F1 and on HallusionBench question accuracy (47.9 against 47.3). On InternVL3-14B, EVA's POPE F1 of 88.9 is below plain direct inference at 89.5, so object-hallucination gains do not carry over to the larger model.

The authors also wrapped GPT-5.5 with EVA. Scores moved from 78.2 to 79.3 on MMMU, 75.4 to 76.2 on MMStar, 62.3 to 64.4 on HallusionBench and 87.0 to 89.6 on POPE, with 0.14 tool calls per sample. They report a 4.2% gain on OCR-related questions, consistent with OCR being the tool EVA reaches for most.

## EVA vs ReAct and self-refine with the same tools {#eva-vs-react-and-self-refine}

With the same backbone (Qwen2.5-VL-7B), the same tools and the same evaluator, EVA scored 54.4 on HallusionBench against 52.1 for a single round of tool use, 51.5 for ReAct, 52.5 for a forced second tool round and 53.1 for self-refine over EVA's own evidence. This controlled test answers the obvious objection that EVA simply gets more tools or more compute.

| Method | HallusionBench avg. | Model calls | Generated tokens | Tool calls | Latency (s) |
|---|---|---|---|---|---|
| OneShot (one tool round) | 52.1 | 1.92 | 175.80 | 1.06 | 7.98 |
| ReAct | 51.5 | 2.18 | 183.54 | 1.18 | 8.72 |
| FixedSecondRound | 52.5 | 2.84 | 242.80 | 1.98 | 13.53 |
| SameEvidenceSelfRefine | 53.1 | 2.62 | 221.38 | 0.32 | 10.20 |
| EVA | **54.4** | 2.62 | 218.26 | 0.32 | 9.84 |

*Source: Table 4 of the EVA paper. Per-sample averages; all methods are training-free.*

ReAct, which also picks tools from intermediate observations, used more tool calls than EVA (1.18 against 0.32) and scored 2.9 points lower. The forced second round spent the most compute and still trailed by 1.9. The sharpest comparison is SameEvidenceSelfRefine: it receives exactly the evidence EVA collected and makes the same number of model and tool calls, yet lands 1.3 points lower. That gap is what EVA's structured replan-and-verify reasoning adds on top of the evidence itself. These margins come from one benchmark and one backbone, so treat them as a direction to test on your own data.

## EVA latency and tool cost vs multi-agent debate {#eva-latency-and-tool-cost}

EVA took 9.84 seconds per HallusionBench sample on a single NVIDIA RTX 4090 with Qwen2.5-VL-7B, against 22.83 seconds for MAD-Judge and 26.35 seconds for MUG, while scoring higher than both. Direct inference took 4.35 seconds at 46.4%.

<img src="/images/multimodal-llm-hallucination/performance-latency.jpg" alt="EVA Figure 4: HallusionBench performance against average inference time per sample for Qwen2.5-VL-7B variants; direct inference at about 4.4 seconds and 46.4%, EVA at about 9.8 seconds and 54.4%, EVA without routing at about 17.5 seconds and 53.5%, MAD-Judge at about 22.8 seconds and 50.2%, and MUG at about 26.4 seconds and 53.8%" width="1425" height="1019" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 4 from the EVA paper: HallusionBench performance against average inference time per sample, measured on one RTX 4090.*

Routing accounts for most of the speedup. Without it, EVA sends every question through the tool pipeline and takes 17.50 seconds for 53.5%; with it, latency drops to 9.84 seconds and the score rises slightly to 54.4. Debate methods pay for repeated model calls on every question, easy or not. For teams that budget agents per completed task, as in our [cost-per-successful-task analysis of coding agents](/tutorials/coding-agents-finops-cost-per-successful-task/), the relevant trade is about 2.3 times the direct-inference latency for an 8-point gain on this benchmark.

## EVA failure cases: where multimodal LLM hallucination remains {#eva-failure-cases}

Most of EVA's remaining errors happen while it is still collecting evidence. The authors examined 50 failure cases and tagged each with its earliest decisive error:

- 46% (23 of 50): the wrong tool or wrong tool parameters.
- 22% (11 of 50): the tool returned incorrect or insufficient output.
- 32% (16 of 50): the evidence was correct and sufficient, but the model misread or misused it.

That puts 68% of failures in evidence acquisition and 32% in evidence use. Tool execution itself was stable: undefined tool names appeared in 0.11% of samples. The practical reading is that better tool planning and stronger OCR or chart models have the most headroom, and the verification step still matters because a third of failures occur after good evidence is in hand. Tagging each failure by its earliest decisive error is also how [Alibaba's text-to-SQL agent decides whether to retrain its model or edit its harness](/tutorials/text-to-sql-agent/).

## How to run EVA locally: GPUs, tools and setup {#how-to-run-eva-locally}

Running EVA from the released repository needs a Linux machine with NVIDIA CUDA, Python 3.10 and PyTorch 2.7.1, plus separate environments for the tool workers. The code supports Qwen2.5-VL-7B-Instruct and InternVL3-14B; InternVL3 can be split across two 24 GB GPUs.

1. Create the main `eva` environment and install the package with `pip install -e .`, then add flash-attn for Qwen2.5-VL or the InternVL requirements file.
2. Build three tool environments: a shared worker environment with GroundingDINO (Swin-T OGC checkpoint), an OCR environment using PP-OCRv6 medium detection and recognition models, and a chart environment for GetBarInfo, which runs PaddleOCR-VL-1.6 and needs Transformers 5 or later. The setup guide warns against upgrading the Qwen environment to Transformers 5.
3. Start the tools with `scripts/start_tools.py` and run `tool_service_tests/test_five_tools.py`, which prints PASS or FAIL for each of the five tools.
4. Run a benchmark, for example `BACKBONE=qwen GPU=2 DATA=HallusionBench bash scripts/run_eva.sh`. Each sample writes a `trace.json`, which is the quickest way to see where replanning and verification changed an answer.

The tool workers listen on local HTTP ports starting at 20001 and have no authentication. The launcher binds them to 127.0.0.1, and the guide says not to expose them to the public internet. `SAMPLE_N=50` evaluates a fixed random subset if you want a quick check before a full run.

The pattern is simple enough to borrow for other visual agents: route only risky questions to tools, let each observation shape the next tool call, and refuse any answer the evidence does not support. Before adopting it, rerun the controlled comparison on your own images, since every number above comes from the authors and from public benchmarks.

## References {#references}

1. Ting Lei, Yu Chen and Yang Liu (Wangxuan Institute of Computer Technology, Peking University), ["EVA: Evidence-seeking Visual Agent for Hallucination-Resistant Multimodal Reasoning"](https://arxiv.org/abs/2611.33706), arXiv 2611.33706v1, November 25, 2026.
2. oceanflowlab, [EVA code repository](https://github.com/oceanflowlab/EVA) and [tool setup guide](https://github.com/oceanflowlab/EVA/blob/main/docs/tools.md), GitHub, Apache-2.0, accessed November 30, 2026.
3. Ting Lei, Yu Chen and Yang Liu, [EVA project page](https://ltttpku.github.io/EVA-page/), accessed November 30, 2026.
