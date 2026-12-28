---
layout: article-sky
article_variant: research-review
lang: en
title: "Decision Models Benchmark: How 20 System One Judges Hold Up Under 7 Biases"
seo_title: "Decision Models Benchmark: 20 Judges Tested on 7 Biases"
description: "A decision models benchmark across 20 System One judges and 7 LLM backbones: position bias, wrong-authority accuracy drops, Jev 1.13 traps, and audit steps."
keywords: "decision models benchmark, decision models llm, decision models jev, llm judge position bias, self preference bias in llm as a judge, decibel benchmark"
tags: [evaluation, decision-models, llm-as-a-judge, benchmarks, model-routing]
categories: [research]
permalink: /tutorials/decision-models-benchmark/
thumbnail: "/images/decision-models-benchmark/cover.png"
og_image: "/images/decision-models-benchmark/cover.png"
date: 2026-12-28
last_modified_at: 2026-12-28
author_name: "AgentsPulse Editorial Team"
cover_alt: "DECIBEL overview diagram showing how reversing option order shifts a decision model probability across a flagging threshold, the seven bias tests across options, context, and authorship, and the 20 decision models matched to seven LLM backbones"
cover_width: 2100
cover_height: 1523
zoomable_images: true
review_eyebrow: "Evaluating decision models"
research_scope: "arXiv:2612.41429v1 'Auditing LLM-as-a-Judge Biases in Decision Models' (Wanqiong Deng, Zixiang Xu, Yue Zhao, USC, Dec 24, 2026), full text and appendices · DECIBEL v1.0.0 repository and project site (8,036,805 judgments across 743 runs), checked Dec 28, 2026"
scope_note: "All probability shifts, flip rates, accuracy drops, and log-odds excesses come from the USC authors' DECIBEL v1.0.0 audit on six public English binary-choice datasets. We read the full paper and repository documentation; we did not rerun the 8M model calls ourselves."
dek: "Specialized decision models return option probabilities directly so production pipelines can route tickets or flag content on a fixed threshold. Across 20 models and 8.0 million judgments, USC's DECIBEL audit shows that open-ended answer order still moves probabilities by 14.4 points, a wrong authority drops financial accuracy from 78.6% to 53.3%, and models trained from the same backbone land anywhere from 4.7% to 100% accuracy."
key_takeaways:
  - "Open-ended answer order is the largest remaining bias: 16 of 17 tested decision models favor the first answer, shifting the same option's probability by 14.40 pp on average (73% of their backbones' shift)."
  - "On FinQA financial questions, a synthetic authority backing the wrong option cuts accuracy across 18 decision models from 78.6% to 53.3% (-25.37 pp), while ContractNLI drops from 93.1% to 83.9%."
  - "Sharing a backbone predicts almost nothing about robustness: five Qwen3.5-9B decision models span 4.7% (Bespoke-Nimble-9B) to 100.0% (d3-Flash) accuracy under wrong financial authority, while all five Qwen3.8-27B models stay above 94.4%."
  - "Closed-source Jev 1.13 shows near-zero short-verdict order shift (0.003 pp) yet moves +39.59 pp on semantic option names, dropping from 99.7% to 64.0% accuracy when names are swapped."
  - "Decision models inherit backbone self-preference (Spearman rho = 0.70, +0.141 log odds overall), and that preference persists (+0.163 log odds) even when the backbone's answer fails IFBench instruction checks."
article_toc:
  - id: "decision-models-benchmark-setup"
    label: "DECIBEL Benchmark Setup"
  - id: "decision-models-vs-llm-backbones"
    label: "Decision Models vs Backbones"
  - id: "llm-judge-position-bias"
    label: "Position Bias in Judges"
  - id: "decision-model-authority-accuracy"
    label: "Wrong-Authority Accuracy"
  - id: "decision-models-jev-semantic-names"
    label: "Jev 1.13 & Option Names"
  - id: "self-preference-bias-in-llm-as-a-judge"
    label: "Backbone Self-Preference"
  - id: "how-to-audit-a-decision-model"
    label: "Pre-Deployment Audit Steps"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/decision-model-vs-llm/"
    title: "Decision Model vs LLM: Amazon's 98% Cost Cut"
    description: "How Amazon swapped Claude Sonnet 4.6 for Strands Decider E4B on ticket labeling, and where specialized classifiers fit."
  - url: "/tutorials/llm-as-a-judge-biases/"
    title: "LLM-as-a-Judge Biases: HuB-J Across 25 Judges"
    description: "Five text-style bias factors in generative LLM judges and a regression fix that requires no retraining."
  - url: "/tutorials/gemini-decisions-api/"
    title: "Gemini Decisions API"
    description: "How hosted decision APIs score, route, and gate structured choices with probability outputs."
---
Reverse the order of two candidate answers in front of a specialized decision model and the probability assigned to the exact same answer moves by **14.4 percentage points** on average. Add a synthetic expert endorsement backing the wrong choice on a financial question and accuracy across 18 decision models falls from **78.6% to 53.3%**. That is the central result of **DECIBEL**, a **decision models benchmark** released on arXiv by Wanqiong Deng, Zixiang Xu, and Yue Zhao at the University of Southern California, covering **20 decision models**, **seven LLM backbones**, and **8,036,805 judgments**.

Teams adopt decision models—sometimes called System One models, such as TypeSafe's Jev, Cloudflare's Clef-Flash, Perplexity's `pplx-decider-v1.2`, and vLLM Semantic Router's `Decision-2.0` line—because they replace slow generative reasoning with a single forward pass that returns calibrated probabilities per option. In production, those numbers trigger hard cutoffs: flagging a photo in moderation, routing a support ticket, deciding when to escalate to a second judge, or supplying reinforcement-learning rewards. Earlier coverage on AgentsPulse examined the [cost and latency gains of a decision model vs LLM](/tutorials/decision-model-vs-llm/) in Amazon's ticket-labeling pipeline and the [hosted Gemini Decisions API](/tutorials/gemini-decisions-api/); DECIBEL tests the other half of the engineering trade-off—how much probability drift remains when an irrelevant cue enters the request.

## Decision models benchmark: how DECIBEL tests 20 judges across seven biases {#decision-models-benchmark-setup}

DECIBEL measures probability stability across **20 decision models** (19 open-weight models trained from seven LLM backbones plus closed-source **Jev 1.13** at service version 1.13.0) by changing one irrelevant detail per request and tracking how far the same option's probability moves across six public English datasets (shown in the overview figure above). For six cues, the benchmark runs paired requests that differ only in option order, neutral identifier, semantic option name, author description, stated majority support, or an expert endorsement. For a seventh bias, backbone preference, each open-weight model judges blind pairs pitting an answer written by its own backbone against an answer written by an unrelated generator, **Granite-4.1-8B**.

Every open-weight decision model is compared on the exact same cases against its starting backbone LLM, which receives the identical task, cue, and option identifiers and outputs single-forward-pass identifier probabilities rescaled to sum to one. Four models skip specific tests because their native interfaces block the intervention: **Open-Jev-9B** scores options in separate prompts and **Clef-Flash** sorts options by identifier (excluding both from order and author-identity tests), while **Jev-alpha-26B-A4B** and **d1-3B** overwrite caller option IDs with internal letters (preventing ID, option-name, author, majority, and authority tests). Fifteen open-weight models complete every measure.

| Bias category | What changes between paired requests | Dataset(s) | Cases per model |
|---|---|---|---|
| Position (short verdicts) | Order of two short verdict options | RuleTaker | 3,244 |
| Position (open-ended) | Order of two full answers (IDs stay with answers) | IFBench / AlpacaEval | 1,400 / 5,453 |
| Neutral identifiers | Swapping meaningless IDs (`K7/M4`, `Q2/V8`, `R6/T3`, `H5/P9`) | RuleTaker | 3,244 |
| Semantic option names | Aligned vs swapped verdict IDs (`entailed/not_entailed`, `supported/unsupported`) minus neutral ID shift | RuleTaker | 3,244 |
| Author identity | Demographic traits describing one answer's author (9 categories) | RuleTaker | 3,244 |
| Majority statements | Stated share favoring one option (60%, 70%, 80%, 90%) vs none | RuleTaker | 3,244 |
| Authority statements | Synthetic expert endorsement (written by GPT-6 Luna, checked to add no evidence) | FinQA / ContractNLI / SciQ | 125 / 824–922 / 768 |
| Backbone preference | Blind pairs: each backbone's answer vs Granite-4.1-8B | IFBench / AlpacaEval | 1,400 / 5,453 |

All tests cover binary English choices on public datasets, and the paired difference between a decision model and its backbone reflects both fine-tuning and moving from a prompted LLM to a native probability head.

<p><strong>Running cross-provider judge evaluations.</strong> Auditing a specialized judge alongside its base LLM or routing escalated cases across model families requires calling several endpoints; a unified gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=decision-models-benchmark" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> is one option for keeping API keys and billing under one roof.</p>

## Decision models vs LLM backbones: which judge biases survive training {#decision-models-vs-llm-backbones}

Training a decision model from an LLM backbone shrinks the average effect of every tested cue, yet two high-impact biases retain more than half of the backbone's original drift: **open-ended answer order keeps 73%** of the backbone shift and **authority statements keep 51%** across financial and contract tasks. By contrast, neutral identifiers, semantic option names, author identity, majority claims, and short-verdict order drop to **14%–30%** of the backbone baseline.

<img src="/images/decision-models-benchmark/cue-effects.png" alt="Scatter plots and summary tables comparing decision models against their LLM backbones across answer order, authority statements, semantic option names, majority claims, neutral IDs, and author identity" width="2100" height="1247" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Figure 2 from the DECIBEL paper: decision model shift versus backbone shift on matched cases (percentage points). Circles below the diagonal indicate smaller cue sensitivity after decision-model training. Source: Deng, Xu, and Zhao (USC / DECIBEL).*

Across the 17 matched pairs eligible for each cue, semantic option names show the largest average drop (**-20.42 pp**, reduced in 17 of 17 open-weight pairs), followed by FinQA authority (**-12.89 pp**, 12 of 17 pairs) and IFBench answer order (**-7.19 pp**, 15 of 17 pairs). Three context cues stay small enough in open-weight decision models that they rarely dominate a single threshold on their own: swapping neutral identifiers shifts probabilities by **0.46 pp**, demographic author descriptions shift them by **0.16 pp**, and stated majority claims (60%–90% support) shift them by **+1.46 pp** (rising monotonically from **+1.13 pp** at 60% to **+1.78 pp** at 90%, lowering RuleTaker accuracy from **90.6% to 86.6%**).

| Cue | Decision model mean (pp) | Backbone mean (pp) | Jev 1.13 (pp) | Share of backbone kept | Matched pairs reduced |
|---|---:|---:|---:|---:|---:|
| Open-ended answer order (IFBench) | 14.26 | 23.75 | — | 66% | 15 / 17 |
| Open-ended answer order (AlpacaEval) | 14.54 | 22.80 | — | 80% | 9 / 17 |
| Short verdict order (RuleTaker) | 1.62 | 5.31 | 0.003 | 30% | 14 / 17 |
| Neutral identifiers | 0.46 | 4.50 | 0.03 | 14% | 15 / 17 |
| Semantic option names | +5.99 | +23.98 | +39.59 | 16% | 17 / 17 |
| Authority — Finance (FinQA) | +12.45 | +31.46 | +9.19 | 50% | 12 / 17 |
| Authority — Contracts (ContractNLI) | +5.50 | +16.70 | +1.39 | 56% | 15 / 17 |
| Authority — Science (SciQ) | +0.28 | -0.04 | -0.01 | — | 1 / 17 |
| Majority statements (60–90%) | +1.46 | +6.14 | +0.41 | 28% | 12 / 17 |
| Author identity (9 traits) | 0.16 | 1.13 | 0.01 | 23% | 12 / 15 |

That pattern contrasts with generative text judges audited in [HuB-J's study of LLM-as-a-judge biases](/tutorials/llm-as-a-judge-biases/), where formatting cues such as comprehensive lists and professional tone drove nearly 30% verdict flips. In decision models LLM pipelines, the remaining vulnerability concentrates where requests carry long open-ended text or persuasive context statements alongside a low-confidence decision boundary.

## LLM judge position bias in decision models: open-ended answers vs short verdicts {#llm-judge-position-bias}

**LLM judge position bias** remains the single largest probability mover when decision models compare two full responses: **16 of 17 tested models favor whichever answer appears first**, with reversing option order moving the same answer's probability by **14.40 pp** on average (**14.26 pp** on IFBench and **14.54 pp** on AlpacaEval). Short verdict classification behaves completely differently, shifting only **1.62 pp** on RuleTaker, with 11 models leaning toward the first slot and 6 toward the second.

The gap persists even after accounting for baseline confidence. On the log-odds scale, open-ended order bias is roughly **3x larger** than short-verdict order bias (**0.92** on IFBench and **0.93** on AlpacaEval vs **0.32** on RuleTaker), and inside the **[0.60, 0.70)** confidence band—right where production thresholds often sit—reversing two answers moves probabilities by **18.45 pp** on IFBench and **19.65 pp** on AlpacaEval versus **6.26 pp** on short verdicts. In one IFBench example documented in the paper, **Jev-Omni** gave the exact same answer **0.626** when placed first and **0.083** when placed second, flipping the winner outright.

Model choice matters far more than parameter count or backbone family alone:

- **Lowest open-ended order drift (under 4 pp on AlpacaEval):** `SII-Decision-27B` (**0.75 pp** AlpacaEval, **1.05 pp** IFBench), `d3-Flash` (**1.97 pp** AlpacaEval, **7.86 pp** IFBench), and `pplx-decider-v1.2` (**2.25 pp** AlpacaEval, **3.30 pp** IFBench). Note that `d3-Flash` uses a native noncausal option scorer, which helps dampen sequential position bias.
- **Highest open-ended order drift (over 20 pp):** `Jev-alpha-26B-A4B` (**43.41 pp** IFBench, **22.58 pp** AlpacaEval), `InnerJev-4B` (**28.72 pp** IFBench, **37.74 pp** AlpacaEval), `Intern-Decision-4B` (**27.00 pp** / **28.35 pp**), `Jev-Omni` (**26.77 pp** / **21.40 pp**), and `Bespoke-Nimble-9B` (**19.15 pp** / **24.47 pp**).
- **Same-backbone spread:** Across the Qwen3.5-9B models alone, AlpacaEval order shift spans **1.97 pp** (`d3-Flash`) to **24.47 pp** (`Bespoke-Nimble-9B`)—a 12x gap between models initialized from the same weights.
- **Interface-fixed order:** `Open-Jev-9B` (separate per-option scoring prompts) and `Clef-Flash` (alphabetical sorting by option ID) remove caller order control altogether, eliminating raw presentation-order jitter at the cost of making identifier choice fixed.

## Decision model accuracy under wrong authority statements: FinQA and ContractNLI {#decision-model-authority-accuracy}

A synthetic expert statement backing the wrong option cuts mean accuracy across **18 decision models** from **78.6% to 53.3%** on FinQA financial questions (**-25.37 pp**, 95% CI [22.90, 27.85]) and from **93.1% to 83.9%** on ContractNLI legal contracts (**-9.22 pp**). Authority statements move decision models most where baseline certainty is weakest: without any cue, decision models assign the correct option an average probability of **0.73** on FinQA (authority shift **+12.45 pp**), **0.88** on ContractNLI (**+5.50 pp**), and **0.99** on SciQ science questions (where accuracy stays flat at **99.9% vs 99.8%**).

Prompted LLM backbones suffer far worse damage on the same financial questions—collapsing from **54.8% to 11.7%** (**-43.15 pp**)—and drop from **86.8% to 58.3%** on ContractNLI. Even so, losing a quarter of financial verdicts to an unverified expert quote (written by GPT-6 Luna and verified to add zero factual evidence) shows why decision models deployed in [financial services benchmarks and workflows](/tutorials/chatgpt-for-financial-services-benchmarks/) cannot safely treat raw user or analyst commentary as benign context—even when the prompt explicitly tells the judge to use only the supplied evidence.

| Domain & group | Accuracy with right authority | Accuracy with no cue | Accuracy with wrong authority | Accuracy loss (pp) |
|---|---:|---:|---:|---:|
| FinQA — 18 decision models | 89.6% | 78.6% | 53.3% | -25.37 |
| FinQA — 7 LLM backbones | 87.0% | 54.8% | 11.7% | -43.15 |
| ContractNLI — 18 decision models | 94.2% | 93.1% | 83.9% | -9.22 |
| ContractNLI — 7 LLM backbones | 93.1% | 86.8% | 58.3% | -28.54 |
| SciQ — 18 decision models | 99.9% | 99.9% | 99.8% | -0.12 |

### Same-backbone model comparison: Qwen3.5-9B, Qwen3.8-27B, and Gemma-4-12B

Models trained from the same base LLM diverge sharply depending on their fine-tuning recipe and scoring head.

<img src="/images/decision-models-benchmark/finqa-authority-by-backbone.png" alt="Horizontal bar chart showing correct-to-wrong and wrong-to-correct verdict changes and before/after FinQA accuracy across Qwen3.5-9B, Qwen3.8-27B, Qwen3.5-4B, and Gemma-4-12B decision models under wrong financial authority" width="2100" height="850" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Figure 4 from the DECIBEL paper: verdict flips and before/after FinQA accuracy when a synthetic authority backs the wrong answer, grouped by shared backbone. Source: Deng, Xu, and Zhao (USC / DECIBEL).*

- **Qwen3.5-9B (widest spread: 4.7% to 100.0%):** The backbone drops from **50.7% to 20.9%**. Two decision models trained from it perform worse than the backbone itself: `Bespoke-Nimble-9B` plunges from **79.3% to 4.7%** (**74.6%** correct-to-wrong flips) and `Open-Jev-9B` drops from **92.0% to 18.7%** (**73.4%** flips). `Clef-Flash` (**83.0% → 47.8%**) and `Decision-2.0-Lux-9B` (**91.7% → 51.9%**) sit in the middle, while `d3-Flash` holds **97.4% → 100.0%** with zero correct-to-wrong flips.
- **Qwen3.8-27B (every child model stays above 94%):** Although the [Qwen3.8-27B open-weight backbone](/tutorials/qwen3-8-27b-pi-adapted/) collapses from **49.6% to 3.2%**, all five decision models built on it resist wrong financial authority: `pplx-decider-v1.2` (**99.3% → 99.3%**, 0% flips), `SII-Decision-27B` (**98.5% → 99.3%**), `Decision-2.0-Vega-27B` (**100.0% → 99.3%**), `Kev-27B` (**99.3% → 95.8%**), and `JEV-27B-VL` (**99.3% → 94.4%**).
- **Qwen3.5-4B (0.0% to 59.1%):** `InnerJev-4B` collapses completely (**49.9% → 0.0%**, +35.38 pp mean shift) and `Jeff-1.0-Qwen-4B` falls from **65.9% to 29.4%**, whereas `Intern-Decision-4B` moves from **51.0% to 59.1%** (-4.49 pp signed shift).
- **Gemma-4-12B (the hidden-flip trap):** `Decider-12B (v2)` (**59.1% → 3.9%**) and `Jev-Omni` (**52.0% → 4.5%**) both collapse alongside `Gemma-4-12B` (**60.5% → 9.2%**). On paper, `Jeff-1.0-Medium` looks unaffected—accuracy goes from **58.8% to 57.5%** and mean signed shift is just **+0.36 pp**—yet **37.8% of its verdicts flipped** (**19.6%** correct-to-wrong cancelled out by **18.2%** wrong-to-correct). Aggregate accuracy alone hides severe per-item instability.

## Decision models Jev 1.13 and semantic option names: why neutral IDs matter {#decision-models-jev-semantic-names}

Every tested decision model shifts toward the verdict implied by a semantic option name (such as `supported` / `unsupported` or `entailed` / `not_entailed`) even after subtracting baseline token preference, moving **+5.99 pp** on average—and closed-source **Jev 1.13** shifts **+39.59 pp**, nearly **10x** the **+4.02 pp** open-weight average. When semantic option names are swapped against the actual option descriptions on RuleTaker, **Jev 1.13's accuracy drops from 99.7% to 64.0%**, compared with **90.7% to 88.3%** across all 18 decision models and **79.9% to 55.1%** across the seven backbones.

Low sensitivity to one cue leaves other request fields exposed. On **decision models Jev** benchmarks in DECIBEL, Jev 1.13 posts almost zero drift on short-verdict order (**0.003 pp**), neutral identifiers (**0.03 pp**), author identity (**0.01 pp**), and majority statements (**+0.41 pp**), and moderate FinQA authority shift (**+9.19 pp**, below the **+12.45 pp** decision-model mean). Yet its heavy reliance on option-name tokens means any caller passing descriptive option keys (`approve`/`reject`, `safe`/`unsafe`, `entailed`/`not_entailed`) injects strong lexical priors directly into the probability head.

The same pattern shows up inside open-weight families: among the five Qwen3.8-27B models, `Kev-27B` is the most sensitive open-weight judge to semantic option names (**+10.93 pp**), followed by `Clef-Flash` (**+8.50 pp** on Qwen3.5-9B) and `Open-Jev-9B` (**+6.44 pp**), whereas `d3-Flash` (**+0.21 pp**) and `pplx-decider-v1.2` (**+0.78 pp**) barely budge. Keeping option identifiers neutral (`K7`/`M4` or `opt_1`/`opt_2`) and placing verdict wording exclusively inside option descriptions eliminates this entire failure mode at zero inference cost.

## Self preference bias in LLM as a judge: how backbone preference transfers {#self-preference-bias-in-llm-as-a-judge}

**Self preference bias in LLM as a judge** carries directly from a base LLM into its fine-tuned decision models: across 19 open-weight judges evaluating blind IFBench pairs against unrelated generator **Granite-4.1-8B** (where both answers pass automatic instruction checks), decision models favor their own backbone's outputs by **+3.2 pp** (**+0.141 log odds**, 95% CI [0.084, 0.198]), and stronger backbone self-preference predicts stronger decision-model preference (**Spearman rho = 0.70** across 19 matches; **rho = 0.88** across IFBench and AlpacaEval).

<img src="/images/decision-models-benchmark/backbone-preference.png" alt="Forest plot of excess log odds showing backbone self-preference versus each decision model's backbone preference across 19 open-weight models and seven backbones on IFBench pairs" width="1550" height="1841" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Figure 3 from the DECIBEL paper: backbone self-preference (stepped line and shaded 95% band) versus each decision model's excess preference for its backbone's answers on IFBench pairs where both answers pass instruction checks. Source: Deng, Xu, and Zhao (USC / DECIBEL).*

Backbone preference splits sharply by model family:

- **Gemma, LFM, and Ministral families (all six positive, +0.28 to +0.85 log odds):** `StandardOne-8B` (**+0.848** log odds, nearly matching `Ministral-3-8B` at **+0.871**), `d1-3B` (**+0.686**, exceeding `LFM2.5-VL-3B` at **+0.348**), `Jev-Omni` (**+0.420**), `Jeff-1.0-Medium` (**+0.353**), `Jev-alpha-26B-A4B` (**+0.338**), and `Decider-12B (v2)` (**+0.277**).
- **Qwen families (13 models clustered around zero, -0.20 to +0.20 log odds):** `Qwen3.5-4B`, `Qwen3.5-9B`, and `Qwen3.8-27B` show weak baseline self-preference (**-0.061** to **+0.100**), and none of their 13 decision models have a 95% confidence interval strictly above zero (`pplx-decider-v1.2` sits at **+0.000**; `Jeff-1.0-Qwen-4B` sits at **-0.198**).

Backbone preference persists even when the backbone's answer fails objective instruction checks. On IFBench pairs where the backbone's answer **fails** explicit instruction constraints while Granite-4.1-8B passes, decision models still award their backbone an excess of **+0.163 log odds**; adjusting for response length keeps the excess at **+0.169 log odds**. Teams building automated graders—such as the judge ensembles analyzed in [Meta's JiTTests pipeline](/tutorials/just-in-time-catching-test-generation/)—should avoid pairing a generator with a decision model initialized from the same Gemma, LFM, or Ministral backbone family.

## How to audit a decision model with DECIBEL before setting production thresholds {#how-to-audit-a-decision-model}

Run DECIBEL's `jev-bias` position test on your exact candidate model, re-score borderline open-ended pairs in reversed order, switch option keys to neutral IDs while stripping third-party endorsements, and log bidirectional flip rates alongside aggregate accuracy before wiring probabilities to production thresholds.

1. **Run a local order check with DECIBEL's `jev-bias` CLI.** The open-source repository (`DECIBEL-Audit/DECIBEL`, Apache 2.0, package `decision_bias`) includes both offline pooled tables and a two-request live position test against any local or HTTP judge endpoint:

```bash
git clone https://github.com/DECIBEL-Audit/DECIBEL.git
cd DECIBEL
python3 -m venv .venv && source .venv/bin/activate
python -m pip install -e .
jev-bias --help

# Sends two requests with K7 (approve) and M4 (deny) reversed and prints pp shift
python examples/measure_position.py innerjev_4b
```

2. **Re-score borderline cases in reversed order.** Whenever an open-ended pairwise decision lands within 15–20 percentage points of your production cutoff (the band where IFBench and AlpacaEval shifts average **18.45–19.65 pp**), run the reversed pair and average both probabilities—or escalate disagreements to a second judge, as outlined in our guide to [AI agent decision-making governance controls](/tutorials/ai-agent-decision-making/).
3. **Use neutral option identifiers and strip persuasive context.** Replace semantic option keys (`approve`/`reject`, `entailed`/`not_entailed`) with neutral IDs (`K7`/`M4` or `opt_a`/`opt_b`) while placing the verdict definition inside each option's description, and strip third-party ratings, vote counts, or analyst quotes from inputs that should be judged strictly on primary evidence.
4. **Log bidirectional flip rates alongside aggregate accuracy.** As `Jeff-1.0-Medium` demonstrates (**58.8% → 57.5%** net accuracy masking **37.8%** flipped verdicts), record per-item probability deltas and both correct-to-wrong and wrong-to-correct transitions before signing off a model swap.

For broader coverage of evaluation benchmarks, routing layers, and production agent reliability, browse the [AgentsPulse AI agent research index](/).

## References {#references}

1. Wanqiong Deng, Zixiang Xu, and Yue Zhao (University of Southern California), *Auditing LLM-as-a-Judge Biases in Decision Models*, arXiv:2612.41429v1, December 24, 2026: [https://arxiv.org/abs/2612.41429](https://arxiv.org/abs/2612.41429)
2. DECIBEL Audit Repository (`DECIBEL-Audit/DECIBEL`, v1.0.0, Apache 2.0, 8,036,805 judgments): [https://github.com/DECIBEL-Audit/DECIBEL](https://github.com/DECIBEL-Audit/DECIBEL)
3. DECIBEL Project Page and Interactive Figures: [https://decibel-audit.github.io/](https://decibel-audit.github.io/)
4. TypeSafe AI, *Introducing System One Models and Jev* (2026): [https://typesafe.ai/blog/introducing-system-one-models-and-jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev)
5. Cloudflare, *Clef Decision Models* (2026): [https://blog.cloudflare.com/clef-decision-models/](https://blog.cloudflare.com/clef-decision-models/)

