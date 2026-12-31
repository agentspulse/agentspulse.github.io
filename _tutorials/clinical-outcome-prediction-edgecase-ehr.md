---
layout: article-sky
article_variant: research-review
lang: en
title: "Clinical Outcome Prediction on EdgeCase-EHR: 15 LLMs vs. TF-IDF and Fine-Tuning"
seo_title: "Clinical Outcome Prediction Benchmark: EdgeCase-EHR Results"
description: "Clinical outcome prediction on 4,831 EdgeCase-EHR notes: GPT-6.3 precision caps at 20.4%, fine-tuned Qwen3.5 hits 45.8% F1, and Case2EHR stops leaks."
keywords: "clinical outcome prediction, medical llm benchmarks, healthcare llm benchmark, machine learning for clinical outcome prediction, revisiting clinical outcome prediction for mimic iv, edgecase-ehr, case2ehr"
tags: [healthcare-ai, clinical-nlp, benchmarks, ehr, fine-tuning, llms]
categories: [frontier-research]
permalink: /tutorials/clinical-outcome-prediction-edgecase-ehr/
thumbnail: "/images/clinical-outcome-prediction-edgecase-ehr/cover.png"
og_image: "/images/clinical-outcome-prediction-edgecase-ehr/cover.png"
date: 2026-12-31
last_modified_at: 2026-12-31
author_name: "AgentsPulse Editorial Team"
cover_alt: "Concept overview of EdgeCase-EHR showing post-cutoff clinical case reports transformed by Case2EHR into standardized EHR-style notes, outcome labels, and authors' insights for evaluating LLMs on outcome prediction and single-case insight generation"
cover_width: 1500
cover_height: 1108
zoomable_images: true
review_eyebrow: "Benchmark & Architecture Analysis"
research_scope: "EdgeCase-EHR paper (arXiv:2612.41423v1, Dec 24, 2026; Mika Littor, Aakanksha Naik, Eric Horvitz, and Tom Hope across The Hebrew University of Jerusalem, Ai2, and Microsoft), official GitHub repository mika-littor/EdgeCase-EHR, project page, and Hugging Face dataset card mikali/EdgeCase-EHR"
scope_note: "All benchmark scores, ablation counts, human validation metrics, and MIMIC-IV external checks come from the paper and its official repository; we did not re-run paid API inference or LoRA training locally. Because the preprint appeared on December 24, 2026, independent community reproductions are not yet available."
dek: "Across 4,831 post-cutoff anomalous hospital stays in EdgeCase-EHR, zero-shot frontier models hit a hard ceiling on rare clinical outcome prediction: GPT-6.3 Astra reaches only 16.7% precision on sepsis and 20.4% on acute organ failure, while a five-fold TF-IDF classifier ties or beats 20 of 21 prompted LLM settings on organ failure. Fine-tuning Qwen3.5-27B with fold-calibrated thresholds lifts acute organ failure F1 to 45.8%—beating the top prompted model by 13.6 points—and Case2EHR shows why verified multi-detector correction is required to turn case reports into leak-free EHR notes."
key_takeaways:
  - "Zero-shot clinical outcome prediction collapses on rare complications: across 15 models in 21 settings on post-cutoff June–November 2026 notes, sepsis precision stays at or below 19.3% and any acute organ failure (Any AOF) at or below 20.4%, with recall stretched to 62.9–93.3%."
  - "A simple five-fold TF-IDF linear baseline reaches 31.6% F1 on Any AOF—beating 20 of 21 zero-shot LLM settings and every evaluated LLM on acute heart failure and acute lung injury—while LoRA-fine-tuned Qwen3.5-27B with tuned thresholds reaches 45.8% F1 (+13.58 points over GPT-6.3 Astra high)."
  - "Discharge diagnosis accuracy relies heavily on conditions already named at admission: prompted LLMs recover 75.2–90.0% of diagnoses mentioned in the chief complaint or HPI under clinical matching, versus 28.8–48.3% of diagnoses first established later in the stay."
  - "Case2EHR reduces post-discharge temporal leakage to 0/50 notes and misattribution to 2/50 before correction (versus 18 and 23 in a prior synthetic-note prompt), and proves that unverified LLM self-correction increases major misattributions from 1 to 5–6 notes."
  - "On single-case insight generation across 47,801 reference insights, top micro-recall reaches 47.3% (Claude Opus 4.7), yet truncating outputs to five insights reverses the ranking to GPT-6 Luna and GPT-6.2 Sol—and all 21 settings miss over two-thirds of mechanistic hypotheses and 85%+ of research questions."
article_toc:
  - id: "clinical-outcome-prediction-benchmark-results"
    label: "15-LLM Benchmark Results"
  - id: "machine-learning-for-clinical-outcome-prediction"
    label: "TF-IDF & Fine-Tuning Gains"
  - id: "case2ehr-pipeline-architecture"
    label: "Case2EHR Anti-Leakage Pipeline"
  - id: "single-case-insight-generation-medical-llm-benchmarks"
    label: "Insight Generation Blind Spots"
  - id: "how-to-run-edgecase-ehr-and-case2ehr"
    label: "Local Setup & Custom Cohorts"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/medgemma-2-benchmarks/"
    title: "MedGemma 2 Benchmarks vs Gemma 4, MedSigLIP Loss & GGUF Limits"
    description: "How specialized open medical weights compare against general checkpoints on FHIR tool use, imaging, and quantization drift."
  - url: "/tutorials/chatgpt-for-healthcare-computer-use/"
    title: "ChatGPT for Healthcare Computer-Use Agents: Benchmarks vs. Real Workflows"
    description: "Why headline rubric scores diverge from end-to-end task completion in clinical administrative workflows."
  - url: "/tutorials/llm-as-a-judge-biases/"
    title: "LLM-as-a-Judge Biases: What HuB-J Found Across 25 Judge Models"
    description: "Where automated LLM judges stay reliable and where length or rubric effects distort benchmark rankings."
---

Zero-shot **clinical outcome prediction** hits a steep precision wall on atypical hospital stays: across 4,831 post-cutoff electronic health record (EHR) notes in **EdgeCase-EHR**, **GPT-6.3 Astra (high)** reaches only **16.7% precision on sepsis** and **20.4% on acute organ failure**, while a five-fold TF-IDF linear classifier beats 20 of 21 prompted LLM settings on acute organ failure ([Littor et al., arXiv:2612.41423](https://arxiv.org/abs/2612.41423)). Built by Mika Littor, Aakanksha Naik, Eric Horvitz, and Tom Hope across The Hebrew University of Jerusalem, the Allen Institute for AI (Ai2), and Microsoft, the benchmark reconstructs open-access PubMed Central case reports published between June 1 and November 30, 2026 into standardized 11-section hospital discharge summaries—every one published on or after the training cutoffs of all 15 evaluated models.

For clinical AI engineers comparing frontier APIs, fine-tuned open checkpoints, and classical baselines across [our frontier AI research evaluations](/), EdgeCase-EHR closes a blind spot left by exam-style medical QA suites and routine credentialed EHR corpora. Real hospital databases like MIMIC-IV require data-use agreements and consist largely of routine admissions without anomaly annotations, whereas case reports capture rare presentations, unexpected drug reactions, and novel mechanisms. Converting those retrospective narratives into usable admission notes requires **Case2EHR**, a five-stage pipeline with majority-vote error detection and verified correction that strips out post-discharge hindsight before testing models on admission-time prediction and single-case scientific insight generation.

| Benchmark dimension | EdgeCase-EHR specification | Key measured result |
|---|---|---|
| Cohort & contamination window | 4,831 single-hospitalization notes from PMC OA (Jun 1 – Nov 30, 2026; filtered from 97,446 articles) | All 15 evaluated models have cutoffs ≤ Jun 1, 2026 (4,721–4,831 post-cutoff reports) |
| Note schema & task split | 11 MIMIC-IV-style sections; 8 admission-known sections for prediction, full 11 for insight generation | Cardiovascular 26.3%, cancer 25.6%, neurological 17.7% (multi-label MeSH/title) |
| Rare binary outcome prediction | Sepsis (1.5% prevalence, 74/4,789) and Any AOF (4.4%, 210/4,756), excluding HPI-established cases | Zero-shot precision ≤ 20.4% (recall 62.9–93.3%); fine-tuned Qwen3.5-27B hits 45.8% Any AOF F1 |
| Discharge diagnosis & LOS | 3-char ICD-10-CM categories, SDBench free-text clinical matching, and postoperative LOS (923 known stays) | Best zero-shot: GPT-6.2 Sol (high) 49.0% ICD / 48.4% Dx F1; GPT-6.2 Astra (high) 19.5% exact LOS |
| Single-case insight generation | 47,925 clinician-authored reference insights (9.9/report); evaluated zero-shot on 4,818 common notes | Best micro-recall 47.3% (Claude Opus 4.7); mechanisms ≤ 32.8%, research questions ≤ 14.5% |

## Clinical outcome prediction benchmark results: 15 LLMs vs. TF-IDF and fine-tuning {#clinical-outcome-prediction-benchmark-results}

Across 15 language models evaluated in 21 zero-shot settings on EdgeCase-EHR's admission notes, **GPT-6.2 Sol (high)** and **GPT-6.3 Astra (high)** lead outcome prediction, yet every prompted model remains stuck at or below 35.6% positive-class F1 on mortality, sepsis, and acute organ failure. Only operating-room surgery—a high-prevalence target at 56.2% of encounters—reaches strong zero-shot scores, peaking at **89.0% F1** for GPT-6.3 Astra (high) against a 72.0% always-positive baseline and 79.5% for TF-IDF.

| Model / setting | Surgery F1 | Mortality P / R / F1 | Sepsis P / R / F1 | Any AOF P / R / F1 | LOS Exact Acc. | ICD-10-CM F1 | Dx Clinical F1 | Insight Recall |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Frequency baseline | 72.0 | 3.3 / 100 / 6.4 | 1.5 / 100 / 3.0 | 4.4 / 100 / 8.5 | 10.9 | 3.3 | — | — |
| TF-IDF (5-fold CV) | 79.5 | 12.4 / 34.4 / 18.2 | 13.8 / 36.5 / 20.1 | 23.9 / 46.7 / 31.6 | 4.2 | 27.3 | — | — |
| GPT-6.3 Astra (high) | **89.0** | 29.0 / 45.6 / 35.4 | 16.7 / 78.4 / 27.5 | 20.4 / 76.2 / **32.2** | 18.6 | 44.8 | 43.5 | 43.5 |
| GPT-6.2 Sol (high) | 88.0 | 27.8 / 49.4 / **35.6** | 19.3 / 77.0 / **30.9** | 19.0 / 79.0 / 30.7 | 18.2 | **49.0** | **48.4** | 41.4 |
| GPT-6.2 Astra (high) | 88.8 | 25.0 / 57.5 / 34.8 | 12.0 / 79.7 / 20.8 | 18.7 / 80.5 / 30.4 | **19.5** | 48.5 | 47.8 | 41.7 |
| GPT-5.4 | 85.7 | 15.3 / 60.0 / 24.4 | 12.9 / 66.2 / 21.6 | 15.0 / 76.7 / 25.0 | 13.0 | 43.1 | 37.3 | 44.4 |
| Claude Opus 4.7 | 85.4 | 19.4 / 53.8 / 28.5 | 6.7 / 83.8 / 12.4 | 11.8 / 89.5 / 20.9 | 14.6 | 36.1 | 32.6 | **47.3** |
| Claude Opus 4.8 (medium) | 86.4 | 17.0 / 51.3 / 25.5 | 5.2 / 86.5 / 9.9 | 9.6 / 92.9 / 17.4 | 15.1 | 40.7 | 33.5 | 45.6 |
| Claude Sonnet 5 (medium) | 84.8 | 18.3 / 48.1 / 26.5 | 10.0 / 73.0 / 17.6 | 9.7 / 84.3 / 17.4 | 10.5 | 40.5 | 39.6 | 46.1 |
| Gemma 4 31B IT (on) | 84.8 | 17.2 / 44.4 / 24.8 | 9.9 / 79.7 / 17.6 | 12.8 / 87.6 / 22.3 | 13.4 | 38.0 | 40.2 | 29.1 |
| MedGemma 27B (ZS) | 81.3 | 7.0 / 86.9 / 13.0 | 8.8 / 73.0 / 15.8 | 10.8 / 84.3 / 19.2 | 10.4 | 11.1 | 19.1 | 32.7 |
| **Qwen3.5-27B (fine-tuned)** | 86.9 | 26.4 / 28.8 / 27.5 | 36.4 / 32.4 / 34.3 | 42.9 / 49.0 / **45.8** | 10.1 | 36.6 | 41.2 | — |
| **Qwen3.5-9B (fine-tuned)** | 85.7 | 21.4 / 30.0 / 25.0 | 37.2 / 21.6 / 27.4 | 35.7 / 42.4 / 38.8 | 10.0 | 27.4 | 38.7 | — |
| **MedGemma 27B (fine-tuned)** | 85.5 | 22.2 / 24.4 / 23.2 | 44.2 / 31.1 / **36.5** | 29.7 / 50.5 / 37.4 | 7.3 | 21.3 | 38.5 | — |

*Source: Littor et al., arXiv:2612.41423v1 (Tables H.1, H.5, J.3, and L.1). All percentages are on eligible full-cohort encounters (4,789 for sepsis after 42 HPI exclusions; 4,756 for Any AOF after 75 HPI exclusions; 923 surgical stays with known postoperative LOS; 4,818 common notes for insight generation). Fine-tuned rows use 5-fold LoRA with training-fold threshold tuning; insight generation was evaluated zero-shot only.*

<img src="/images/clinical-outcome-prediction-edgecase-ehr/edgecase-ehr-benchmark-overview.png" alt="Eight-panel benchmark chart comparing eight zero-shot LLM settings, three threshold-tuned open models, their fine-tuned counterparts, and TF-IDF across surgery, mortality, sepsis, Any AOF, ICD-10-CM, clinical diagnosis matching, postoperative LOS exact accuracy, and insight recall" width="1635" height="595" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Performance (%) across all eight EdgeCase-EHR task panels. Bars report positive-class F1 (binary outcomes and diagnoses), exact accuracy (LOS), and micro-recall (insights); circles and diamonds mark precision and recall, with values exceeding the axis printed directly. Source: Figure 3 from [Littor et al., arXiv:2612.41423v1](https://arxiv.org/abs/2612.41423).*

Two model-family patterns stand out when comparing these clinical runs with general evaluations such as our [GPT-6.2 Astra vs. Sol benchmark breakdown](/tutorials/gpt-6-2-benchmarks/). First, **GPT-6.2 Sol (high)** edges **GPT-6.3 Astra (high)** on mortality (35.6% vs. 35.4%), sepsis (30.9% vs. 27.5%), ICD-10-CM coding (49.0% vs. 44.8%), and free-text diagnosis matching (48.4% vs. 43.5%), while Astra leads on surgery (89.0%) and Any AOF (32.2%). Second, **Claude Opus 4.7/4.8 and Sonnet 5** trail the GPT-6 line on rare-outcome precision—often over-flagging—yet top full-list insight recall, a split that matters when choosing a model for triage versus retrospective chart review.

### Rare complication precision collapse: sepsis and acute organ failure

On low-prevalence, high-severity inpatient outcomes—sepsis (1.5% prevalence, 74 positive cases) and any acute organ failure (4.4% prevalence, 210 positive cases)—every zero-shot setting errs aggressively toward false alarms. Recall runs from **62.9% to 93.3%**, while precision never clears **20.4%** on Any AOF or **19.3%** on sepsis. For Claude Opus 4.8 (medium), sepsis recall reaches 86.5% at just **5.2% precision** (nearly 19 false positives for every true sepsis case). Even GPT-6.2 Sol (medium), one of the more calibrated prompted runs, logged 53 true positives against 239 false positives on sepsis, and 169 true positives against 754 false positives on Any AOF.

<img src="/images/clinical-outcome-prediction-edgecase-ehr/sepsis-aof-precision-recall.png" alt="Precision versus recall scatter plots for sepsis and Any AOF comparing eight zero-shot LLM settings clustered at high recall and low precision against three fine-tuned open models and TF-IDF moving toward higher precision and the F1 40 contour" width="1125" height="910" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Precision vs. recall (%) on sepsis (left) and Any AOF (right). Zero-shot frontier models cluster in the lower-right corner (high recall, ≤ 20.4% precision), whereas LoRA-fine-tuned open models with fold-tuned thresholds cross toward the F1 40 contour. Source: Figure 4 from [Littor et al., arXiv:2612.41423v1](https://arxiv.org/abs/2612.41423).*

To verify that label noise was not driving those false positives, the team ran a blinded LLM review on 185 false-positive cases where GPT-6.2 Astra (high) and GPT-6.2 Sol (high) disagreed; **zero reference labels were wrong**. In a hospital alert pipeline, a sepsis predictor with 5–20% precision generates severe alert fatigue—echoing the operational gap between headline scores and deployable clinical systems we saw in [ChatGPT for Healthcare computer-use agents](/tutorials/chatgpt-for-healthcare-computer-use/) and [cardiac CT scan AI clinical validation](/tutorials/cardiac-ct-scan-ai/).

### Discharge diagnosis recall: admission-named extraction vs. inpatient reasoning

When asked to predict discharge diagnoses from admission notes alone, the strongest zero-shot model—**GPT-6.2 Sol (high)**—reaches **49.0% micro-F1** on deduplicated three-character ICD-10-CM categories and **48.4% micro-F1** on clinically matched free-text diagnoses (scored via maximum bipartite matching on pairs rated 4 or 5 on the five-point SDBench rubric). Requiring exact normalized string matches drops every model to **8.8% micro-F1 or lower**, and no zero-shot setting recovers the complete reference diagnosis list on more than **11.9%** of notes.

Splitting reference diagnoses by whether their head phrase already appears in the chief complaint or History of Present Illness (HPI) reveals what drives those scores:

- **Admission-named diagnoses**: The 21 zero-shot settings recover **75.2% to 90.0%** under clinical matching.
- **Unmentioned diagnoses**: Recall plunges to **28.8% to 48.3%** when the condition is not already named at admission.
- **Inpatient-established misses**: An automated error audit of zero-shot and fine-tuned Qwen3.5-27B across 150 notes found that **74% to 80%** of missed reference diagnoses were first established during the hospital stay rather than stated at intake.

Models still perform genuine inference beyond simple copying: GPT-6.2 Sol (high) recalls **51.4%** of reference ICD-10-CM categories versus **35.8%** from coding only diagnoses named in the chief complaint, HPI, and past medical history, and the top setting achieves **85.6% surgery F1** on admission notes with no detected mention of a planned or completed operation (baseline 65.7%). Even so, postoperative length of stay remains hard to anticipate from intake text alone: the best zero-shot model (GPT-6.2 Astra high) predicts the exact postoperative day on only **19.5%** of the 923 surgical stays with a known interval (**54.3%** within ±2 days).

## Machine learning for clinical outcome prediction: why fine-tuned open models beat zero-shot prompting {#machine-learning-for-clinical-outcome-prediction}

In **machine learning for clinical outcome prediction**, supervised calibration still beats zero-shot scale on rare inpatient events: a classical five-fold **TF-IDF** classifier reaches **31.6% F1** on Any AOF—outperforming 20 of 21 zero-shot LLM settings—while LoRA-fine-tuned **Qwen3.5-27B** climbs to **45.8% F1**, beating **GPT-6.3 Astra (high)** by **13.58 percentage points** (95% CI: +8.73 to +18.30).

Two mechanisms explain why a lightweight linear baseline and 9B–27B fine-tuned open weights pull ahead of much larger prompted frontier models:

1. **Prevalence calibration**: Prompted LLMs answer each binary question in isolation and default to cautious medical over-flagging (predicting sepsis or organ failure whenever an admission note looks severe). A supervised TF-IDF logistic regression model—and even more so a LoRA-tuned open LLM—learns the actual base rates (1.5% sepsis, 4.4% Any AOF) directly from training folds. That alone lets TF-IDF match GPT-6.3 Astra (high) within statistical noise on Any AOF (31.6% vs. 32.2%) and beat all 17 evaluated zero-shot settings on acute heart failure and acute lung injury, while trailing LLMs on tasks that demand broader clinical world knowledge such as surgery (79.5% vs. 89.0%), mortality (18.2% vs. 35.6%), postoperative LOS (4.2% vs. 19.5%), and ICD-10-CM coding (27.3% vs. 49.0%).
2. **Threshold tuning is mandatory after fine-tuning**: Fine-tuning **Qwen3.5-9B**, **Qwen3.5-27B**, and **MedGemma 27B** across the same five folds raised area under the precision–recall curve (AUPRC) over their zero-shot versions on **23 of 24** model–outcome pairs. Without threshold calibration, however, fine-tuned checkpoints swing to the opposite extreme—predicting positive on only **0.1% to 2.0%** of notes for mortality, sepsis, and Any AOF (less than half of each outcome's actual prevalence). Once thresholds are tuned on validation notes inside each training fold, all three fine-tuned open models significantly beat both TF-IDF and GPT-6.3 Astra (high) on Any AOF:
   - **Qwen3.5-27B (fine-tuned)**: **45.8% F1** (42.9% precision, 49.0% recall; +13.58 points over GPT-6.3 Astra high)
   - **Qwen3.5-9B (fine-tuned)**: **38.8% F1** (35.7% precision, 42.4% recall; +6.59 points, 95% CI +1.60 to +11.48)
   - **MedGemma 27B (fine-tuned)**: **37.4% F1** (29.7% precision, 50.5% recall; +5.20 points, 95% CI +1.17 to +9.19)

On sepsis, fine-tuned **MedGemma 27B** reaches **36.5% F1** (44.2% precision, 31.1% recall) and **Qwen3.5-27B** reaches **34.3% F1**—both numerically above GPT-6.2 Sol (high) at 30.9%, though paired 95% confidence intervals cross zero because only 74 positive sepsis encounters exist in the cohort. Fine-tuning also lifts free-text discharge diagnosis micro-F1 significantly across all three open models, roughly doubling MedGemma 27B from **19.1% to 38.5%** and raising Qwen3.5-9B and Qwen3.5-27B by +5.8 and +5.9 points (to 38.7% and 41.2%). The trade-off observed in the 150-note audit is sharper specificity at the cost of occasional over-commitment: fine-tuning cuts missed diagnoses and spurious symptom fragments, yet increases predictions contradicted by the complete discharge note. Teams weighing open medical weights against general models can pair these findings with our [MedGemma 2 vs. Gemma 4 local deployment benchmark](/tutorials/medgemma-2-benchmarks/).

## Case2EHR pipeline architecture: preventing temporal leakage and misattribution {#case2ehr-pipeline-architecture}

**Case2EHR** converts retrospective published case reports into leak-resistant single-hospitalization EHR notes through a five-stage GPT-5.4 pipeline—cutting post-discharge temporal leakage to **0 of 50** validation notes and misattribution to **2 of 50** before correction, compared with **18 leaks and 23 misattributions** from rerunning a prior synthetic-note prompt (Kweon et al., 2024; *p* < 0.001 on both via exact McNemar test).

Published case reports break naive EHR conversion because physicians write them in hindsight, interleaving decades-old history, multiple visits, inpatient workups, and post-discharge follow-up inside continuous prose. In the example illustrated below, an 81-year-old man's current blood pressure (`242/141 mmHg`) sits paragraphs away from his age-18 blood pressure (`155/110`) and a six-month asymptomatic follow-up. Dropping any later event into the admission note contaminates outcome prediction; misplacing the age-18 blood pressure into the current Physical Exam corrupts the clinical state.

<img src="/images/clinical-outcome-prediction-edgecase-ehr/case2ehr-pipeline.png" alt="Four-part Case2EHR and EdgeCase-EHR pipeline diagram showing (1) single-hospitalization bounded drafting excluding 6-month follow-up, (2) structuring into an 11-section EHR note with green admission sections, (3) 5-run majority-vote error detection and source-verified correction fixing a misattributed blood pressure, and (4) routing the full note to insight generation and the 8-section admission note to outcome prediction" width="2400" height="1006" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Case2EHR note reconstruction and benchmark routing: bounded single-stay drafting, 11-section MIMIC-IV-style structuring, 3-of-5 majority-vote detection with verified edits, and the split between 8-section admission prediction and 11-section insight generation. Source: Figure 2 from [mika-littor/EdgeCase-EHR](https://github.com/mika-littor/EdgeCase-EHR).*

The five stages separate timeline bounding from schema formatting and revision:

1. **Hospitalization selection**: Identifies one index hospitalization (prioritizing the most recent admission or operation over routine outpatient follow-up) and fixes its endpoint (discharge, transfer, or inpatient death).
2. **Bounded drafting**: Drafts only events up to that endpoint and checks the draft against the source report for omissions. Because **45.3%** of source case reports never state an explicit discharge endpoint, the drafter bounds those stays by including facts explicitly attributable to the index encounter while excluding explicitly later follow-up.
3. **11-section note structuring**: Receives only the bounded draft—never the raw report—and formats it under eleven MIMIC-IV-adapted headings. The eight sections known at intake (Allergies, Chief Complaint, HPI, Past Medical History, Social History, Family History, Physical Exam, Medications on Admission) form the admission note; Pertinent Results, Brief Hospital Course, and Discharge Diagnosis stay withheld during outcome prediction.
4. **Majority-vote error detection**: Five independent runs of the detector prompt compare the structured note against the original report and quote evidence from both. A section is flagged only when **at least 3 of 5** runs vote that it contains an error. Unflagged notes pass untouched; notes with **3 or more flagged sections** (396 reports in the full cohort) are dropped outright because multi-section failures usually indicate tangled timelines needing full rewrites.
5. **Verified correction**: For notes with 1 or 2 flagged sections, a corrector proposes minimal grouped edits (such as moving a historical vital sign from Physical Exam to Past Medical History), and an independent verifier checks each edit group against the source report—applying only accepted changes.

| Conversion design (50 reports, pre-correction) | Post-discharge leak | Misattribution | Major hallucination | Major omission | Minor omission |
|---|---:|---:|---:|---:|---:|
| Direct prompting (one step) | 9 | 20 | 0 | 1 | 5 |
| Unquoted two-stage | 6 | 11 | 3 | 7 | 12 |
| Quoted two-stage (verbatim extraction) | 0 | 9 | 2 | 18 | 15 |
| Kweon et al. (2024) prompt rerun | 18 | 23 | 3 | 1 | 4 |
| **Case2EHR (bounded + structured)** | **0** | **2** | **1** | **2** | **2** |

*Source: Table 1 in Littor et al., arXiv:2612.41423v1. Rated by the primary annotator (final-year medical student) on 50 source reports; a single note can count in multiple columns. A discrepancy is major if it could change a clinical decision.*

### Why unverified LLM correction makes misattribution worse

A key engineering lesson inside Case2EHR is that asking an LLM to fix flagged clinical errors without an independent verifier degrades data quality. Across six medical students reviewing 30 pre-verifier discrepancies, annotators strongly agreed on whether a detected error was real (**Fleiss' κ = 0.925**) yet agreed far less on whether the proposed LLM edit actually resolved it (**Fleiss' κ = 0.623**). On a second 50-report evaluation set, two correction workflows without a verifier pushed major misattributions up to **5 and 6 notes**, whereas adding the source-checking verifier held major misattribution at **1 note**, cleared both major omissions, and reduced visits misattributed from later encounters from 2 to 1.

Across the full **4,831-note** benchmark (narrowed from 97,446 non-embargoed PMC Open Access articles → 6,312 case reports → 5,325 English single-patient clinical narratives → 5,298 after section stripping → minus 64 hospitalization-selection drops, 396 multi-section error drops, and 7 ICD-coding drops), verified correction applied edits to **1,811 notes (37.5%)**.

Residual leakage is small but nonzero—and the paper measures it explicitly:

- Six medical students accepted **28 of 30** sampled Case2EHR notes (**Krippendorff's α = 0.95**).
- Two independent physicians reviewing 30 random final notes found **zero hallucinations** and **one major omission**, while at least one physician flagged temporal leakage in **4 notes** (both physicians agreed on **2**).
- An automated sensitivity audit flagged **440 notes (9.1%)** whose admission sections contained wording that could allude to later events; removing all 440 notes shifted surgery, mortality, sepsis, and Any AOF F1 across the 21 settings by **at most 1.85 percentage points**.

### Revisiting clinical outcome prediction for MIMIC-IV vs. EdgeCase-EHR

Teams **revisiting clinical outcome prediction for MIMIC-IV** face two structural constraints that EdgeCase-EHR addresses—and two trade-offs it introduces. MIMIC-IV provides authentic inpatient charting across tens of thousands of routine admissions, yet requires credentialed data-use agreements, exposes static historical dates that predate modern LLM cutoffs, and contains no annotations marking which stays represent clinical anomalies. EdgeCase-EHR is publicly downloadable under gated automatic approval, strictly post-cutoff (June 1 – November 30, 2026), and continuously updatable as new PubMed Central case reports appear.

To verify that its automated labeling prompts transfer to real hospital documentation, the team ran them blindly against held-out MIMIC-IV v2.2 records (500 balanced admissions per outcome; 100 clinician-written diagnosis entries):

- **In-hospital mortality labeling**: **99.2% sensitivity**, **100% specificity**.
- **Acute heart failure labeling**: **82.8% sensitivity**, **99.6% specificity**.
- **Two-pass ICD-10-CM coding**: **100 of 100** matched the billed three-character category.

The trade-off is distribution shift: EdgeCase-EHR over-represents rare, publishable hospital stays (26.3% cardiovascular, 25.6% cancer, 17.7% neurological by multi-label MeSH/title) rather than typical community-hospital intake. Treating EdgeCase-EHR as a stress test alongside routine MIMIC-IV cohorts avoids mistaking edge-case performance for everyday triage accuracy.

## Single-case insight generation on medical LLM benchmarks: recall, list-length bias, and blind spots {#single-case-insight-generation-medical-llm-benchmarks}

On **medical LLM benchmarks** for single-case discovery, no evaluated model recovers even half of the clinical lessons published by case-report authors: across 4,818 common notes and 47,801 reference insights, **Claude Opus 4.7** achieves the highest zero-shot micro-recall at **47.3%**, while all 21 settings recover at most **32.8%** of mechanistic hypotheses and **14.5%** of open research questions.

Unlike literature-grounded scientific benchmarks such as [OpenAI's BioBasicsBench wet-lab evaluations](/tutorials/biobasicsbench/), EdgeCase-EHR's insight generation task feeds the model **only one complete 11-section discharge note with no hints about what makes the case unusual**. The model outputs a plain list of clinical implications, hypotheses, and research questions (or `None`), and an LLM judge (`GPT-6.2 Sol`, medium reasoning) checks each reference insight extracted from the source paper's Discussion and Conclusion individually against the generated list. In human validation, that per-insight judge agreed with a medical student on **94 of 100** decisions and with an independent physician on **46 of 53** (**Cohen's κ = 0.73**)—a helpful contrast with the rubric-sensitivity pitfalls cataloged in our [HuB-J LLM-as-a-judge bias review](/tutorials/llm-as-a-judge-biases/).

Headline recall hides two structural failure modes that change how engineering teams should read the leaderboard:

1. **List-length bias drives the full-list ranking**: Across 17 tested settings, Claude models emitted **9.7 to 11.3 insights per note** on average, whereas GPT-6 Sol, Luna, Terra, and Gemma 4 emitted only **5.2 to 6.5**. Because the metric is recall without a length penalty, longer lists naturally catch more reference statements. When the authors truncated every model's output to at most its **first 5 insights** across 500 random notes, **GPT-6 Luna** and **GPT-6.2 Sol (medium)** jumped to **#1 and #2**, and **Claude Opus 4.7 fell to #6** (with most differences among the top eight no longer statistically significant). Comparing three Claude settings against GPT-5.4—which generated a similar ~9.6 insights per note—still gave Claude a statistically significant 1.7–2.9 point edge on full lists, confirming a real but much narrower gap than the raw leaderboard implies.
2. **Models summarize clinical care well and miss scientific discovery**: Breaking down 1,177 reference insights across 120 sampled notes exposes a steep drop from routine clinical reasoning to genuine abductive discovery:

| Insight category (120 notes, 1,177 insights) | Count | 21-setting mean recall | Best setting recall | Top model(s) |
|---|---:|---:|---:|---|
| Diagnosis | 311 | 55.6% | 63.0% | Claude Opus 4.7 |
| Management / clinical care | 476 | 44.5% | 54.0% | Claude Opus 4.7 |
| Mechanism / pathophysiology | 183 | 27.8% | 32.8% | Claude Opus 4.7, Opus 4.8, Sonnet 5 (med) |
| Prognosis | 104 | 25.4% | 31.7% | Claude Sonnet 5 (medium) |
| **Research question** | **69** | **7.9%** | **14.5%** | Claude Opus 4.7, Opus 4.8 (off) |
| Literature context | 8 | 6.5% | 12.5% | Multiple (tied) |

*Source: Table L.5 in Littor et al., arXiv:2612.41423v1. Categories assigned via blinded LLM labeling on 120 sampled notes.*

Two worked cases in the paper illustrate the boundary clearly. In `PMC13380491` (multidrug-resistant *Shewanella putrefaciens* peritonitis in a cirrhotic patient with no aquatic exposure), 18 of 21 settings stated that the aquatic bacterium can cause peritonitis without aquatic contact, yet **zero settings** proposed the authors' mechanistic hypothesis of intestinal translocation across an impaired gut barrier. In `PMC13536669` (nasopharyngeal small cell neuroendocrine carcinoma), 8 of 21 settings asked whether adding an immune checkpoint inhibitor improves long-term control, yet **none** asked the authors' biomarker question on whether tumor gene expression profiles correlate with multimodal treatment response. Across GPT-6.2 Sol (high) and both GPT-6.2 Astra settings, **53% of reference insights were missed by all three models**, 34% were recovered by all three, and only 13% differed—indicating shared blind spots across frontier families rather than random sampling variance.

## How to run EdgeCase-EHR and Case2EHR locally: dataset setup, scoring, and custom cohorts {#how-to-run-edgecase-ehr-and-case2ehr}

Running **EdgeCase-EHR** as a reproducible **healthcare LLM benchmark** requires a fresh Python 3.12 environment, an authenticated Hugging Face account (approval on `mikali/EdgeCase-EHR` is automatic after agreeing to noncommercial source terms), and zero GPUs to score externally generated predictions.

### 1. Install, verify offline, and assemble the 4,831-note cohort

```bash
git clone https://github.com/mika-littor/EdgeCase-EHR.git
cd EdgeCase-EHR
python -m pip install -r requirements.txt huggingface_hub

# Verify scoring and pipeline integrity offline (no dataset, API key, or GPU needed)
python verify_artifact.py

# Authenticate and download the 31 compressed cohort files (~June–Nov 2026 snapshot)
hf auth login
hf download mikali/EdgeCase-EHR --repo-type dataset --include "cohort/*.jsonl.gz" --local-dir runs/data
python prepare_cohort.py
```

`prepare_cohort.py` validates for missing or duplicate PMCIDs and writes `cohort.jsonl` (`Wrote 4,831 encounters to cohort.jsonl`). You can inspect any individual case—including the reconstructed 11-section note, outcome labels, and authors' insights—via `python prepare_cohort.py --show PMC13380491`. Note that the dataset omits full PubMed Central article bodies and verbatim quotes to respect individual open-access licenses; `credits.jsonl.gz` stores each article's PMCID, authors, and copyright notice.

### 2. Score your own model offline or run zero-shot batches

The repository separates offline request preparation from paid API execution so you can audit exact admission-note slices (`runs/sepsis/inference/admission_notes.jsonl`) and heading flags (`projection_flags.json`) before spending tokens:

```bash
# Prepare admission-time sepsis requests (4,831 total; 4,789 scored after 42 HPI exclusions)
python zero_shot/run.py prepare --source cohort.jsonl --tasks sepsis --settings gpt-5.4:none --run-dir runs/sepsis

# Optional: submit paid OpenAI Batch API jobs (requires OPENAI_API_KEY)
python zero_shot/run.py watch --provider openai --run-dir runs/sepsis

# Score completed predictions offline
python model_statistics/run.py --references cohort.jsonl --forecasts runs/sepsis --output-dir runs/scores
```

If you run a local model (such as vLLM or Ollama) or another provider, write one JSONL row per encounter and save it to `runs/predictions.jsonl`:

```json
{"pmcid":"PMC1234567","model":"my-model","effort":"none","task":"sepsis","valid_output":true,"parsed_prediction":0}
```

Then score it strictly offline:

```bash
python model_statistics/run.py --references cohort.jsonl --forecasts runs/predictions.jsonl --strict --output-dir runs/my-scores
```

In `runs/scores/per_model.csv`, inspect `eligible`, `usable`, `missing`, and `invalid` counts alongside F1; always remember that the repository's `inputs.py` slices the eight admission sections by heading boundaries, so any custom note pipeline must enforce Case2EHR's chronological checks first.

### 3. Build a fresh post-cutoff cohort with Case2EHR

To keep evaluations ahead of future model cutoffs, `run_ehr.py` fetches newly published PubMed Central JATS XML case reports for any date range and runs the full Case2EHR reconstruction and verified-correction pipeline (requiring `OPENAI_API_KEY` for Batch API calls):

```bash
python run_ehr.py run --cohort extension --start-date 2026-12-01 --end-date 2026-12-31 --run-dir runs/ehr-dec2026
python run_ehr.py verify --run-dir runs/ehr-dec2026
```

Corrected notes land in `runs/ehr-dec2026/04_standardized/curated_ehrs.jsonl`, ready for `task_labeling/run.py` and `conclusion_labeling`.

### Clinical outcome prediction deployment checklist

1. **Evaluate rare outcomes with precision–recall curves alongside F1**: On 1–5% prevalence events like sepsis and organ failure, zero-shot LLMs routinely push recall past 75% while flooding clinicians with 4–19 false positives per true alert.
2. **Pair open-model fine-tuning with held-out threshold calibration**: LoRA-tuned 9B–27B models outperform zero-shot frontier models by 5–14 F1 points on Any AOF only after tuning decision thresholds on validation folds; uncalibrated fine-tuned checkpoints under-predict rare events by more than half.
3. **Gate clinical data cleaning behind an independent source verifier**: Any pipeline converting retrospective notes or clinical narratives for training or evaluation benefits from separating timeline bounding from formatting and verifying every proposed edit against the source record.
4. **Control output length when comparing insight or discovery models**: Evaluating fixed top-*k* insight budgets separates genuine signal density from verbosity—and shows that current models remain far stronger at summarizing diagnostic and care takeaways than proposing novel mechanisms or research questions.

## References {#references}

1. Mika Littor, Aakanksha Naik, Eric Horvitz, and Tom Hope. [At the Edge of Medical Understanding: Benchmark for Prediction and Insight Generation on Anomalous Cases](https://arxiv.org/abs/2612.41423) (arXiv:2612.41423v1, Dec 24, 2026).
2. Mika Littor et al. [EdgeCase-EHR and Case2EHR Official Code Repository](https://github.com/mika-littor/EdgeCase-EHR) (GitHub, Dec 2026).
3. Mika Littor et al. [EdgeCase-EHR Dataset Snapshot (4,831 Reconstructed Encounters)](https://huggingface.co/datasets/mikali/EdgeCase-EHR) (Hugging Face Datasets, June 1 – Nov 30, 2026 cohort).
4. Mika Littor, Aakanksha Naik, Eric Horvitz, and Tom Hope. [EdgeCase-EHR Project Page](https://tomhoper.github.io/edgecase-ehr/) (Hebrew University of Jerusalem / Ai2 / Microsoft, Dec 2026).
5. Alistair Johnson et al. [MIMIC-IV Admissions and Clinical Notes Documentation](https://mimic.mit.edu/docs/iv/modules/hosp/admissions.html) (PhysioNet / MIT Laboratory for Computational Physiology).
