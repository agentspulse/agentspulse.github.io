---
layout: article-sky
article_variant: research-review
lang: en
title: "Cardiac CT Scan AI: How NHS-Approved CaRi-Heart Works, NICE HTG788 Limits, and Comparison vs HeartFlow & Cleerly"
seo_title: "Cardiac CT Scan AI: CaRi-Heart NICE HTG788 & Comparison"
description: "Cardiac CT scan AI after NICE HTG788: how CaRi-Heart measures inflammation, ORFAN 40,091-patient accuracy, £4,309/QALY limits, and HeartFlow vs Cleerly."
keywords: "cardiac ct scan ai, cari heart, cari heart risk score, cari heart nice, cardiac ct and ai"
tags: [cardiac-ct-scan-ai, cari-heart, healthcare-ai, medical-imaging, nice-htg788]
categories: [frontier-research]
permalink: /tutorials/cardiac-ct-scan-ai/
thumbnail: "/images/cardiac-ct-scan-ai/cover.png"
og_image: "/images/cardiac-ct-scan-ai/cover.png"
date: 2026-12-03
last_modified_at: 2026-12-03
author_name: "AgentsPulse Editorial Team"
cover_alt: "Flowchart of the NHS cardiac CT scan AI pathway under NICE HTG788: adults aged 30 to 80 undergoing CTCA branch into routine core-funded CaRi-Heart use for non-obstructive CAD (<50% stenosis) versus conditional three-year evidence generation until December 2029 for obstructive CAD (>=50% stenosis)"
cover_width: 1600
cover_height: 907
zoomable_images: true
review_eyebrow: "Clinical AI & benchmark review"
research_scope: "NICE HealthTech guidance HTG788 (Chapters 1, 2, 3, and 5, published December 2, 2026), the ORFAN multicentre study (Chan et al., The Lancet 2024; PMC11664027), University of Oxford and British Heart Foundation announcements (December 2, 2026), and Caristo Diagnostics FDA De Novo and technology documentation, read December 3, 2026"
scope_note: "We did not run CaRi-Heart on clinical scans ourselves. Regulatory scope, economic modelling (£700 per scan, £4,309/QALY), and clinical caveats come directly from NICE HTG788; validation hazard ratios and ROC AUCs come from the peer-reviewed ORFAN study in The Lancet."
dek: "NICE HealthTech guidance HTG788 (December 2, 2026) recommends Oxford spin-out Caristo Diagnostics' CaRi-Heart cardiac CT scan AI for routine NHS use in England. Routine core funding covers the ~81% of chest-pain CT scans with no obstructive narrowing, while obstructive CAD stays conditional for three years, no randomised trial has yet proved direct mortality reduction, and NICE's £4,309/QALY model assumes 100% lifelong statin adherence."
key_takeaways:
  - "NICE HTG788 (December 2, 2026) splits NHS access into two tiers for adults aged 30–80: routine core-funded use when CTCA shows no obstructive CAD (<50% stenosis), and conditional three-year use under evidence generation until ~December 2029 when obstructive CAD (>=50%) is present."
  - "CaRi-Heart runs on existing CT coronary angiography images with no second scan or added radiation; it measures perivascular adipose tissue (PVAT) inflammation via the FAI-Score and outputs an individualised 8-year probability of a fatal cardiovascular event (validated across 10-year ORFAN outcomes)."
  - "In ORFAN (40,091 UK NHS patients; 3,393 nested validation cohort over 7.7 years median follow-up), 81.1% had no obstructive CAD yet suffered 66.3% of all MACE and 63.7% of cardiac deaths; adding AI-Risk lifted 10-year cardiac mortality ROC AUC over QRISK3 + CAD-RADS 2.0 from 0.838 to 0.854 overall (0.788 to 0.816 in non-obstructive CAD)."
  - "NICE's committee flagged three key limits: no randomised trial directly proves CaRi-Heart-guided care lowers events, the £4,309/QALY model (at £700/scan) assumed 100% statin adherence and omitted extra clinic follow-up costs, and CaRi-Heart was dominated by current care if obstructive-CAD patients already receive guideline maximum-dose statins."
  - "Among commercial cardiac CT scan AI platforms, CaRi-Heart targets perivascular inflammation for long-term preventive therapy, whereas HeartFlow FFRct simulates blood-flow physiology to triage stenting and Cleerly quantifies plaque volume and composition."
article_toc:
  - id: "cari-heart-nice-htg788-approval"
    label: "NICE HTG788 Two-Tier Approval"
  - id: "cari-heart-risk-score-and-fai-score"
    label: "How CaRi-Heart & FAI-Score Work"
  - id: "cardiac-ct-and-ai-accuracy-orfan"
    label: "ORFAN Benchmarks vs QRISK3"
  - id: "cari-heart-cost-effectiveness-limits"
    label: "£700 Cost & Model Assumptions"
  - id: "cari-heart-vs-heartflow-vs-cleerly"
    label: "CaRi-Heart vs HeartFlow vs Cleerly"
  - id: "cardiac-ct-scan-ai-faq"
    label: "Clinical Workflow & FAQ"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/chatgpt-for-healthcare-computer-use/"
    title: "ChatGPT for Healthcare Computer-Use Agents"
    description: "How clinical benchmark scores compare against real hospital workflow constraints."
  - url: "/tutorials/alphagenome-2/"
    title: "AlphaGenome 2 vs AlphaGenome 1"
    description: "Another domain-specific biological AI system moving from research benchmarks to targeted clinical interpretation."
  - url: "/tutorials/decision-model-vs-llm/"
    title: "Decision Model vs LLM in Production"
    description: "Why specialized domain models beat general-purpose LLMs on calibrated risk scoring and cost."
---

Cardiac CT scan AI moved into routine UK public healthcare on December 2, 2026, when the National Institute for Health and Care Excellence (NICE) published [HealthTech guidance HTG788](https://www.nice.org.uk/guidance/htg788) recommending **CaRi-Heart**—developed by University of Oxford spin-out Caristo Diagnostics—for NHS use across England. Roughly 300,000 people in England undergo CT coronary angiography (CTCA) each year for chest pain and suspected coronary artery disease, and around four in five scans show no major arterial narrowing. Yet in the UK ORFAN cohort published in *The Lancet*, that non-obstructive group accounted for nearly two-thirds of subsequent major cardiac events and cardiac deaths.

Reading NICE's full committee discussion alongside the ORFAN paper clarifies what the headlines compress. University of Oxford and British Heart Foundation announcements highlight modelling projections of up to 12% fewer cardiac deaths—extrapolated linearly to 7,740 deaths a year across 300,000 scans—if the tool runs nationwide. NICE HTG788 itself is narrower: it grants routine core NHS funding only for scans without obstructive narrowing, places obstructive coronary artery disease on a three-year conditional evidence track until roughly December 2029, states that no randomised trial has yet proved CaRi-Heart-guided treatment directly lowers mortality, and notes that its £4,309/QALY cost-effectiveness estimate assumes 100% lifelong statin adherence.

## CaRi-Heart NICE HTG788 approval: routine vs conditional NHS use {#cari-heart-nice-htg788-approval}

NICE HTG788 replaces the agency's March 2023 research-only assessment (HTG663) with a two-tier NHS deployment pathway for adults aged 30 to 80 undergoing CTCA for suspected coronary artery disease: routine core-funded use when scans show no obstructive narrowing (<50% stenosis), and conditional use during a three-year evidence generation period when obstructive disease (>=50% stenosis) is present.

<img src="/images/cardiac-ct-scan-ai/cover.png" alt="Flowchart of the NHS cardiac CT scan AI pathway under NICE HTG788 showing routine core-funded CaRi-Heart use for non-obstructive CAD (<50% stenosis, 81.1% of scans) versus conditional three-year evidence generation until December 2029 for obstructive CAD (>=50% stenosis, 18.9% of scans)" width="1600" height="907" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Two-tier NHS pathway under [NICE HealthTech guidance HTG788](https://www.nice.org.uk/guidance/htg788/chapter/1-Recommendations) (December 2, 2026) and scan shares from the UK ORFAN cohort (n = 40,091). Based on NICE HTG788 and Chan et al., The Lancet 2024.*

The split reflects where standard clinical care leaves its largest diagnostic gap:

- **No obstructive CAD (<50% stenosis, §1.1):** Patients with normal coronary arteries or mild non-obstructive plaque are often discharged back to primary care without intensive lipid-lowering therapy. NICE concluded there is enough prognostic and economic evidence to pay for CaRi-Heart from core NHS funding routinely in this group, provided the software maintains regulatory approval and NHS England Digital Technology Assessment Criteria (DTAC) compliance.
- **Obstructive CAD (>=50% stenosis, §1.2–1.4):** Patients with significant narrowing are already eligible for secondary prevention under existing NICE guidelines. NICE therefore restricted NHS use in this group to a three-year evidence generation window running until approximately December 2029. Caristo Diagnostics must fund and organise data collection, NICE will audit progress annually, and the agency can revise or withdraw the guidance if data requirements are missed.
- **Hard clinical guardrail:** Across both pathways, CaRi-Heart operates strictly as an add-on to standard CTCA reporting and clinical assessment. NICE explicitly instructs clinicians that a **low CaRi-Heart risk score must never be used to stop or scale back preventive therapy** that is otherwise clinically indicated.

Outside the UK, CaRi-Heart cleared a parallel U.S. regulatory milestone earlier in 2026: on July 29, 2026, the U.S. FDA granted De Novo marketing authorization (`DEN250042`) for CaRi-Heart as the first U.S.-authorized software to quantify coronary inflammation from routine CCTA, paired with AMA Category III CPT codes `0992T` and `0993T` effective since January 1, 2026.

## CaRi-Heart risk score and FAI-Score: how the AI reads coronary inflammation {#cari-heart-risk-score-and-fai-score}

CaRi-Heart analyzes existing CTCA images without requiring another scan, extra contrast dye, or additional radiation. Its AI pipeline measures subtle radiodensity shifts in the perivascular adipose tissue (PVAT) immediately surrounding the three major epicardial coronary arteries, producing a standardized **Fat Attenuation Index Score (FAI-Score)** that combines with plaque burden and clinical risk factors to estimate an individual's **8-year risk of a fatal cardiovascular event**.

<img src="/images/cardiac-ct-scan-ai/pvat-inflammation-mechanism.png" alt="Anatomical illustration of a coronary artery surrounded by perivascular adipose tissue (PVAT), showing how inflammatory signals from the vessel wall alter adjacent fat cells and change their CT radiodensity" width="600" height="300" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Perivascular adipose tissue (PVAT) acts as a local biological sensor: inflammatory signals from the coronary vessel wall trigger perivascular lipolysis and structural shifts detectable in routine CT attenuation values. Source: [Caristo Diagnostics](https://www.caristo.com/cari-heart-overview-fai-score-inflammation/).*

Standard CTCA reporting inspects the vessel lumen for narrowing (stenosis) and visible calcified or non-calcified plaque. Active vascular inflammation—the biological process that destabilizes small, non-obstructive plaques and triggers rupture—remains invisible to visual lumen grading. Inflammatory cytokines released by the vessel wall inhibit lipid accumulation in neighboring PVAT adipocytes, shifting local CT attenuation values (Hounsfield units) toward water-like density.

CaRi-Heart converts that physical signal into two distinct clinical outputs:

1. **Per-vessel FAI-Score:** Computed separately for the left anterior descending (LAD), left circumflex (LCx), and right coronary artery (RCA). Rather than reporting raw attenuation, the proprietary algorithm adjusts for CT scanner parameters, tube voltage, anatomical geometry, age, and sex, outputting a standardized score and percentile against a matched reference population.
2. **CaRi-Heart Risk Score (AI-Risk):** Feeds the single highest-inflammation vessel's FAI-Score into a locked prognostic model alongside plaque burden (modified Duke CAD index) and traditional risk factors (diabetes, smoking, hyperlipidaemia, and hypertension). According to [NICE HTG788 §2.2](https://www.nice.org.uk/guidance/htg788/chapter/2-Information-about-the-technology), this composite score estimates an adult's **8-year percentage risk of a fatal cardiac event**—a specific timeframe that differs from press headlines citing "10 years in advance," which come from the ORFAN study's 10-year survival validation horizon. The combined AI-Risk Classification system then places patients into three actionable tiers: **low/medium**, **high**, or **very high risk**.

<img src="/images/cardiac-ct-scan-ai/cari-heart-fai-score-gauge.png" alt="Example CaRi-Heart FAI-Score output gauge displaying a score of 7.6 at the 97th percentile for the most inflamed coronary artery" width="700" height="439" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Sample FAI-Score output plotting an individual patient's highest-inflammation vessel against an age- and sex-matched reference percentile. Source: [Caristo Diagnostics](https://www.caristo.com/cari-heart-overview-fai-score-inflammation/).*

Operationally, CaRi-Heart runs as a cloud-based Software as a Service (SaaS) medical device with mandatory human verification. Hospitals securely transfer anonymised CTCA DICOM data and accompanying clinical risk factors to Caristo, where trained company operators verify every AI segmentation and output before returning a structured report to the hospital imaging system (PACS) or as a PDF. Caristo states typical turnaround is within 48 hours of order—a human-in-the-loop pattern increasingly common across regulated clinical AI deployments, similar to the verification boundaries we examined in [ChatGPT for Healthcare computer-use evaluations](/tutorials/chatgpt-for-healthcare-computer-use/).

<p><strong>Building clinical AI workflows around specialist models.</strong> Domain-specific imaging models like CaRi-Heart handle calibrated risk scoring on DICOM data, while engineering teams building clinical literature review, radiology reporting assistants, or multi-model evaluation pipelines around them often test frontier APIs side by side through a unified gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=cardiac-ct-scan-ai"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> instead of managing separate vendor keys.</p>

## Cardiac CT and AI accuracy: ORFAN 40,091-patient benchmarks vs QRISK3 {#cardiac-ct-and-ai-accuracy-orfan}

The primary clinical validation behind NICE's shift from research-only (2023) to routine non-obstructive use (2026) is the **ORFAN** (*Oxford Risk Factors and Non-invasive imaging*) multicentre study published in *The Lancet* in June 2024 ([Chan et al., PMC11664027](https://pmc.ncbi.nlm.nih.gov/articles/PMC11664027/)). Across **40,091 consecutive UK NHS patients** undergoing clinically indicated CTCA at eight hospitals (median follow-up 2.7 years), **32,533 patients (81.1%) had no obstructive CAD**—yet they experienced **2,857 of 4,307 major adverse cardiac events (66.3%)** and **1,118 of 1,754 cardiac deaths (63.7%)**, nearly double the absolute event count of the obstructive-CAD group.

To test long-term discrimination, ORFAN evaluated the locked US-trained **CaRi-Heart v2.0** algorithm in a nested cohort of **3,393 consecutive patients** from Royal Brompton and Harefield Hospitals with a median follow-up of **7.7 years** (IQR 6.4–9.1), benchmarking it directly against **QRISK3** (the UK's standard primary-care cardiovascular risk calculator) and **CAD-RADS 2.0** (the UK CTCA stenosis grading system).

| Model / Subgroup (ORFAN Cohort B, n = 3,393, 10-year horizon) | Cardiac Mortality ROC AUC | MACE ROC AUC | Key Statistical Finding |
|---|---|---|---|
| **QRISK3 alone** (whole cohort) | 0.831 | 0.784 | Strong UK baseline (originally trained on NHS Digital data) |
| **QRISK3 + CAD-RADS 2.0** (whole cohort) | 0.838 (p = 0.36 vs QRISK3) | 0.789 (p = 0.38) | Adding anatomical stenosis grade did **not** significantly improve AUC |
| **QRISK3 + CAD-RADS 2.0 + AI-Risk** (whole cohort) | **0.854** (p = 7.7×10⁻⁷) | **0.805** (p = 3.4×10⁻⁸) | Significant lift; continuous NRI 0.38 (mortality), 0.27 (MACE) |
| **No obstructive CAD: QRISK3 → +CAD-RADS 2.0 → +AI-Risk** | 0.786 → 0.788 → **0.816** | 0.731 → 0.734 → **0.748** | Largest gain in non-obstructive scans (p = 0.0017 mortality; p = 1.2×10⁻⁴ MACE) |
| **Obstructive CAD: QRISK3 → +CAD-RADS 2.0 → +AI-Risk** | 0.747 → 0.732 → **0.773** | 0.750 → 0.731 → **0.764** | Mortality AUC significant (p = 8.9×10⁻⁴); MACE borderline (p = 0.066) |

*Source: ORFAN multicentre longitudinal cohort study ([Chan et al., The Lancet 2024; PMC11664027](https://pmc.ncbi.nlm.nih.gov/articles/PMC11664027/)).*

Hazard ratios show how sharply coronary inflammation separates outcomes even when lumen scans look benign. Comparing patients in the top versus bottom FAI-Score quartile across all three main coronary arteries revealed an additive risk gradient: **HR 29.8** (95% CI 13.9–63.9, p < 0.001) for 10-year cardiac mortality and **HR 12.6** (8.5–18.6, p < 0.001) for MACE. Using the full AI-Risk Classification tiers (Figure 5 below), patients classed as **very high risk** versus **low/medium risk** carried:

- **Whole cohort:** Cardiac mortality HR **6.75** (5.17–8.82); MACE HR **4.68** (3.93–5.57).
- **No obstructive CAD:** Cardiac mortality HR **4.56** (3.17–6.56); MACE HR **3.42** (2.70–4.32).
- **No or minimal visible plaque (CAD-RADS 0/1):** **9.5×** higher hazard of cardiac mortality and **5.5×** higher hazard of MACE.

<img src="/images/cardiac-ct-scan-ai/orfan-ai-risk-kaplan-meier.jpg" alt="Six-panel Kaplan-Meier survival curves from ORFAN Figure 5 showing 10-year cardiac mortality (panels A-C) and MACE (panels D-F) stratified by CaRi-Heart AI-Risk Classification across the whole cohort, patients without obstructive CAD, and patients with obstructive CAD" width="1432" height="1800" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*ORFAN 10-year Kaplan-Meier curves for cardiac mortality (A–C) and MACE (D–F) stratified by AI-Risk Classification. In patients without obstructive CAD (panels B and E), very-high AI-Risk carried a 4.56× cardiac mortality hazard and 3.42× MACE hazard versus low/medium risk. Source: [Chan et al., The Lancet 2024 (PMC11664027, Figure 5)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11664027/).*

### How often AI-Risk changes prescriptions in NHS clinics

Prognostic accuracy saves lives only when clinicians and patients alter preventive treatment. Two UK real-world datasets measure that step:

1. **ORFAN prospective survey (744 consecutive CCTA patients across 4 NHS hospitals):** Giving clinicians the AI-Risk Classification altered management in **45%** of patients—initiating statins in **24%**, raising existing statin doses in **13%**, and adding non-statin therapies in **8%** (colchicine 8.3%, aspirin 2.4%, icosapent-ethyl 0.4%).
2. **Ongoing NHS England pilot (>1,600 patients across 5 hospital trusts—Oxford, Milton Keynes, Leicester, Liverpool, and Wolverhampton):** Roughly **half** of patients were prescribed a statin for the first time or moved to a higher dose after reclassification. In the NHS pilot patient survey cited by NICE (§3.7), **76%** of patients reported a change in willingness to take tablet medication and **78%** reported a change in willingness to make diet, exercise, or smoking changes.

Both datasets carry clear methodological boundaries noted by the ORFAN authors and NICE committee. First, ORFAN lacked blood-based systemic inflammation markers like **hs-CRP**, so incremental accuracy over low-cost blood tests still requires prospective evaluation. Second, in obstructive CAD, AI-Risk underestimated observed events because standard CTCA findings triggered immediate revascularisation and aggressive therapy. Third, the locked v2.0 model scores only the single most-inflamed artery rather than integrating multi-vessel inflammation counts.

## CaRi-Heart cost and NICE economic limits: what £4,309/QALY assumes {#cari-heart-cost-effectiveness-limits}

In NICE's External Assessment Group (EAG) 30-year economic model, adding CaRi-Heart to standard care at **£700 per successful analysis** raised net lifetime costs by **£834** per person and added **0.19 quality-adjusted life years (QALYs)**—yielding an incremental cost-effectiveness ratio (ICER) of **£4,309 per QALY gained**, well below NICE's usual UK threshold. Yet [NICE HTG788 Chapter 3](https://www.nice.org.uk/guidance/htg788/chapter/3-Committee-discussion) details four structural assumptions that determine whether those savings hold up in routine hospitals:

| Evidence / Cost Dimension | Headline Claim or Base Case | NICE HTG788 Committee Audit |
|---|---|---|
| **Direct clinical outcome proof** | Oxford modelling projects 12% fewer cardiac deaths (129 per 5,000 scans; 7,740/yr scaled to 300,000 scans) | **No direct RCT evidence** proves CaRi-Heart-guided management reduces heart attacks or deaths (§3.8, §3.12); projections rely on inferred statin benefit |
| **Statin adherence assumption** | Base-case ICER = £4,309/QALY (+£834 cost, +0.19 QALYs over 30 years) | Model assumed **100% lifelong statin adherence** (§3.10, §3.14); real-world adherence is lower and no data proves CaRi-Heart sustains long-term uptake |
| **Obstructive CAD baseline care** | Conditional NHS funding during 3-year evidence period | When obstructive-CAD patients already receive guideline maximum-dose statins, **CaRi-Heart was dominated by current care** (§3.13) |
| **NHS implementation overhead** | Modelled device fee = £700 per successful scan | **Excluded extra NHS staff time and follow-up appointments** needed to explain personalised risk scores to discharged non-obstructive patients (§3.15) |

NICE's committee (§3.12) also raised a direct alternative: prescribing high-intensity statins more broadly after CTCA, or improving how standard CTCA results are communicated, could capture part of the benefit at lower cost—options that fell outside the formal scope of this evaluation. That is why NICE's **Evidence Generation Plan (Chapter 5)** makes CaRi-Heart's obstructive-CAD status contingent on real-world evidence for sustained prescribing, adherence, and clinic resource use by December 2029. As we have seen across [production decision models](/tutorials/decision-model-vs-llm/) and [enterprise AI safeguards](/tutorials/enterprise-frontier-safeguards/), downstream workflow compliance—not model AUC alone—decides whether an AI deployment delivers its projected return.

## CaRi-Heart vs HeartFlow vs Cleerly: cardiac CT scan AI compared {#cari-heart-vs-heartflow-vs-cleerly}

Commercial cardiac CT scan AI tools do not all measure the same biology or answer the same clinical question. Across hospital cardiology pathways, **CaRi-Heart**, **HeartFlow FFRct**, and **Cleerly** operate on three distinct layers of the same CTCA scan:

| Dimension | CaRi-Heart (Caristo Diagnostics) | HeartFlow FFRct (HeartFlow) | Cleerly (Cleerly Health) |
|---|---|---|---|
| **Primary biological / physical target** | **Coronary inflammation** in perivascular adipose tissue (PVAT) | **Blood-flow physiology** via computational fluid dynamics (virtual FFR) | **Quantitative plaque phenotyping** (calcified, non-calcified, low-density volume) |
| **Core clinical question answered** | Who with a "clear" or non-obstructive scan still faces high long-term heart-attack risk? | Is this visible narrowing restricting blood flow enough to need invasive angiography or a stent? | How much total and vulnerable soft plaque is present across every vessel segment, and is it changing over time? |
| **Primary clinical action** | Start or intensify preventive therapy (statins, anti-inflammatory care, lifestyle) | Gatekeep the cath lab; avoid unnecessary invasive angiograms | Preventive staging, lipid targets, and serial plaque tracking |
| **Key regulatory status** | NICE HTG788 routine NHS use for non-obstructive CAD (Dec 2026); FDA De Novo `DEN250042` (Jul 2026) | Referenced in NICE chest-pain pathway; first FDA De Novo `DEN130045` (Nov 2014) plus plaque module | FDA 510(k) cleared (plaque 2020, ischemia 2023) |
| **Delivery & verification model** | Cloud SaaS with trained company operator verification (~48h typical turnaround); £700 in NICE model | Off-site cloud 3D fluid simulation with analyst review | Cloud deep-learning 3D reconstruction + structured reporting |
| **Where it adds least value** | Obstructive-CAD patients already on maximum-dose statins (dominated in NICE scenario) | Patients with zero or minimal stenosis where blood flow is obviously unimpaired | Acute functional ischemia gating without separate ischemia workflow |

In practice, these systems complement each other across the chest-pain pathway. HeartFlow already sits inside NICE's existing chest-pain guideline (`HTG788 §3.2`) for stenoses of uncertain functional significance—deciding who needs a stent. Cleerly focuses on quantifying the volume and vulnerability of plaque itself. CaRi-Heart addresses the upstream biological layer that precedes plaque rupture: active vessel-wall inflammation in the four-fifths of CTCA patients whose arteries are not narrowed enough for a stent. For hospital buyers and clinical informatics leaders—much like teams evaluating specialized scientific AI in [AlphaGenome 2](/tutorials/alphagenome-2/) or [BioBasicsBench](/tutorials/biobasicsbench/)—selection hinges on which bottleneck (cath-lab triage, plaque staging, or non-obstructive preventive prescribing) dominates the local clinic.

## Cardiac CT scan AI workflow and FAQ {#cardiac-ct-scan-ai-faq}

### How much radiation is in a cardiac CT scan with CaRi-Heart AI?

CaRi-Heart adds **zero extra radiation** and requires **no second CT scan**. As documented in [NICE HTG788 §2.4](https://www.nice.org.uk/guidance/htg788/chapter/2-Information-about-the-technology), the software runs retrospectively on the standard CT coronary angiography images already captured during a patient's routine chest-pain appointment (typically 3–5 mSv for modern CCTA protocols, depending on scanner and heart rate), transferring anonymised DICOM images to Caristo for cloud analysis.

### Are cardiac CT scans accurate without AI?

Standard CTCA is highly accurate at ruling out obstructive arterial blockages (>=50% stenosis), which is why NICE recommends it as the first-line diagnostic test for suspected stable angina. The gap is prognostic: in the 40,091-patient UK ORFAN cohort, 81.1% of patients had no obstructive blockage on standard CTCA yet accounted for 66.3% of major cardiac events and 63.7% of cardiac deaths, because standard reads do not quantify perivascular inflammation. Adding CaRi-Heart AI-Risk raised 10-year cardiac mortality ROC AUC in non-obstructive patients from 0.788 (QRISK3 + CAD-RADS 2.0) to 0.816 (p = 0.0017), while NICE notes no randomised outcome trial has yet proved direct mortality reduction from AI-guided care.

### Who is eligible for NHS CaRi-Heart analysis under NICE HTG788?

Under NICE HTG788, CaRi-Heart is licensed for **adults aged 30 to 80 years** undergoing CTCA in England for suspected coronary artery disease. It is recommended for routine core NHS funding when the scan shows **no obstructive CAD (<50% stenosis)**, and conditionally during a three-year evidence generation period (to ~December 2029) when obstructive CAD (>=50% stenosis) is present. Availability at an individual hospital still depends on local NHS Trust commissioning, DTAC compliance, and PACS integration. For broader context on how regulated AI systems move from academic benchmarks into deployment, explore our [Frontier Research archive](/) and [OpenAI LifeVal benchmark analysis](/tutorials/openai-lifeval/).

## References {#references}

1. National Institute for Health and Care Excellence (NICE), *CaRi-Heart for predicting cardiac risk in adults with suspected coronary artery disease (HealthTech guidance HTG788)*, December 2, 2026 — [nice.org.uk/guidance/htg788](https://www.nice.org.uk/guidance/htg788)
2. Kenneth Chan, Elizabeth Wahome, Charalambos Antoniades et al. (ORFAN Consortium), *Inflammatory risk and cardiovascular events in patients without obstructive coronary artery disease: the ORFAN multicentre, longitudinal cohort study*, *The Lancet* 2024;403(10444):2606–2618 — [pmc.ncbi.nlm.nih.gov/articles/PMC11664027/](https://pmc.ncbi.nlm.nih.gov/articles/PMC11664027/)
3. University of Oxford, *AI technology that predicts heart attack risk approved for NHS use*, December 2, 2026 — [ox.ac.uk/news/2026-12-02-ai-technology-that-predicts-heart-attack-risk-approved-for-nhs-use](https://www.ox.ac.uk/news/2026-12-02-ai-technology-that-predicts-heart-attack-risk-approved-for-nhs-use)
4. British Heart Foundation (BHF), *AI technology that predicts heart attacks approved for NHS use*, December 2, 2026 — [bhf.org.uk/what-we-do/news-from-the-bhf/news-archive/2026/december/ai-technology-that-predicts-heart-attacks-approved-for-nhs-use](https://www.bhf.org.uk/what-we-do/news-from-the-bhf/news-archive/2026/december/ai-technology-that-predicts-heart-attacks-approved-for-nhs-use)
5. Caristo Diagnostics, *CaRi-Heart Coronary Inflammation Technology Authorized by U.S. FDA (De Novo DEN250042)*, July 29, 2026 — [caristo.com/caristo-diagnostics-cari-heart-coronary-inflammation-technology-authorized-by-u-s-fda/](https://www.caristo.com/caristo-diagnostics-cari-heart-coronary-inflammation-technology-authorized-by-u-s-fda/)
