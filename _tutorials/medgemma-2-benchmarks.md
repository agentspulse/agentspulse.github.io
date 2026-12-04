---
layout: article-sky
article_variant: research-review
lang: en
title: "MedGemma 2 Benchmarks vs Gemma 4, MedSigLIP Loss & GGUF Limits"
seo_title: "MedGemma 2 Benchmarks vs Gemma 4, MedGemma 1.5 & GGUF"
description: "MedGemma 2 benchmarks vs Gemma 4 and MedGemma 1.5: FHIR/Python tool calling, 4B imaging drops without MedSigLIP, Unsloth GGUF KLD, and HAI-DEF terms."
keywords: "medgemma 2, medgemma 2 gguf, medgemma 1.5, medgemma, medgemma 2 vs gemma 4"
tags: [medgemma, gemma, healthcare-ai, open-weights, benchmarks, gguf]
categories: [frontier-research]
permalink: /tutorials/medgemma-2-benchmarks/
thumbnail: "/images/medgemma-2-benchmarks/cover.jpg"
og_image: "/images/medgemma-2-benchmarks/cover.jpg"
date: 2026-12-04
last_modified_at: 2026-12-04
author_name: "AgentsPulse Editorial Team"
cover_alt: "Google Research benchmark bar chart comparing MedGemma 2 and Gemma 4 across MedAgentBench, MedCalc-Bench-Verified, AgentEHR, and ClinSeek-Bench for both E4B and 26B MoE sizes"
cover_width: 1200
cover_height: 630
zoomable_images: true
review_eyebrow: "Benchmarks & local deployment"
research_scope: "Google Research MedGemma 2 launch blog & official model card v2.0.0 (Dec 3, 2026) · Hugging Face model metadata & LiteRT-LM on-device benchmarks · Unsloth Dynamic GGUF KLD tables · ComputingForGeeks Q4_K_M RTX 4090 test (Dec 4, 2026) · HAI-DEF Terms of Use"
scope_note: "We did not run clinical validation or self-host BF16 checkpoints. All BF16 task scores, architecture tables, and dataset disclosures come from Google's MedGemma 2 model card and launch posts; quantization KL divergence comes from Unsloth's five-domain evaluation; mobile and desktop throughput figures come from Google's LiteRT-LM card; small-sample Q4_K_M local comparisons come from ComputingForGeeks's RTX 4090 Ollama test (50 MedQA questions, two open images, and one FHIR loop)."
dek: "MedGemma 2 brings native FHIR/SQL tool calling, sandboxed Python medical calculation, and reference grounding to Gemma 4 backbones in 26B MoE and E4B sizes. Three concrete trade-offs decide whether to adopt it: dropping MedSigLIP leaves E4B trailing MedGemma 1.5 on chest X-ray, pathology, and dermatology classification; quantization degrades medical tokens more than any other domain; and HAI-DEF Terms add redistribution rules absent from Apache 2.0 Gemma 4."
key_takeaways:
  - "On Google's BF16 tool-use evaluations, MedGemma 2 outperforms base Gemma 4 across every agentic suite—lifting E4B from 37.9 to 59.1 on MedCalc-Bench-Verified and 10.2 to 27.7 F1 on AgentEHR common, and pushing 26B MoE to 86.3 on MedAgentBench—while grounding accuracy jumps to 94.8 (E4B) and 95.6 (26B)."
  - "Dropping MedGemma 1.5's medically pre-trained MedSigLIP vision encoder in favor of native Gemma 4 vision encoders produces measurable 4B imaging regressions: MedGemma 2 E4B trails MedGemma 1.5 4B on MIMIC-CXR (86.3 vs 89.5 Macro F1), PathMCQA (63.3 vs 70.0), and US-DermMCQA (68.5 vs 73.5), even as Chest ImaGenome localization IoU jumps from 38.0 to 53.7."
  - "In ComputingForGeeks's independent Q4_K_M Ollama comparison on an RTX 4090, base Gemma 4 tied or edged MedGemma 2 on a 50-question MedQA sample (40/50 at E4B; 46/50 vs 45/50 at 26B) and FHIR eGFR loops while running faster (271 vs 164 tok/s at E4B); MedGemma 2 26B earned its keep on 24 GB imaging stability."
  - "Unsloth's five-domain KL divergence audit shows medical tokens suffer the highest quantization drift at every bit width—0.01190 Medical KLD vs 0.00511 General chat on 26B UD-Q4_K_XL—while Google's offline LiteRT-LM phone build (~4–5 GB, 17–22 tok/s on Pixel 11 Pro, S26 Ultra, and iPhone 17 Pro) publishes zero accuracy scores."
  - "Unlike Apache 2.0 Gemma 4, MedGemma 2 weights ship under Google's HAI-DEF Terms of Use, requiring downstream use-restriction pass-through, regulatory authorization when applicable, and explicit non-clinical-use boundaries."
article_toc:
  - id: "medgemma-2-vs-gemma-4-and-medgemma-1-5-benchmarks"
    label: "Benchmarks vs Gemma 4 & 1.5"
  - id: "medgemma-2-architecture-and-medsiglip-tradeoffs"
    label: "26B MoE vs E4B & MedSigLIP"
  - id: "medgemma-2-gguf-quantization-and-local-setup"
    label: "GGUF Quantization & Local Setup"
  - id: "medgemma-2-litert-lm-on-device-and-audio-limits"
    label: "LiteRT-LM Speed & Audio Limits"
  - id: "medgemma-2-hai-def-license-vs-apache-2"
    label: "HAI-DEF License vs Apache 2.0"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/chatgpt-for-healthcare-computer-use/"
    title: "ChatGPT for Healthcare Computer-Use Agents"
    description: "How clinical benchmark scores diverge from real-world healthcare EHR and browser workflows."
  - url: "/tutorials/qwen-4-35b-a3b-benchmarks/"
    title: "Qwen 4 35B A3B Benchmarks & Local GGUF Limits"
    description: "Another December 2026 open-weight MoE evaluated across vendor benchmarks, Unsloth KLD, and single-GPU memory."
  - url: "/tutorials/hy4-flash-gguf/"
    title: "Hy4 Flash GGUF Memory & Quantization Sizing"
    description: "How 4-bit GGUF download sizes translate into real VRAM and unified memory budgets."
---

**MedGemma 2** brings native FHIR/SQL tool calling, sandboxed Python clinical calculations, and reference grounding to unmodified Gemma 4 backbones—and produces a split verdict once you check the model card and local benchmarks. In Google Research's December 3, 2026 `bfloat16` evaluations, `MedGemma 2 26B MoE` reaches **86.3%** on FHIR-based MedAgentBench and **72.8%** on MedCalc-Bench-Verified, while `MedGemma 2 E4B` climbs from 10.2 to **27.7 F1** on AgentEHR common SQL queries. Yet three facts inside the model card, Unsloth's quantization tables, and early RTX 4090 tests narrow where it beats alternatives: dropping MedSigLIP leaves `MedGemma 2 E4B` behind `MedGemma 1.5 4B` on chest X-ray, pathology, and dermatology classification; 4-bit quantization degrades medical tokens more than any other domain; and the weights ship under Google's **HAI-DEF Terms of Use** rather than Gemma 4's Apache 2.0 license.

That split matters for teams choosing between MedGemma 2, base Gemma 4, and MedGemma 1.5 across hospital VPC servers, local 24 GB GPUs, and offline phones. Much like the gap between headline evaluations and real workflows documented in our audit of [ChatGPT for healthcare computer-use agents](/tutorials/chatgpt-for-healthcare-computer-use/), the right checkpoint depends on whether a pipeline prioritizes full-precision tool orchestration, 2D imaging classification on 8 GB VRAM, or permissive commercial redistribution.

| Specification | MedGemma 2 E4B (`google/medgemma-2-E4B-it`) | MedGemma 2 26B MoE (`google/medgemma-2-26B-A4B-it`) | Source & caveat |
|---|---|---|---|
| Architecture & params | Dense E4B: ~8B total with PLE (8.00B BF16 on HF), 4.5B effective, 42 layers | MoE A4B: 25.2B nominal (25.81B BF16 on HF), 3.8B active/token, 30 layers, 128 experts (8 active + 1 shared) | Official model card v2.0.0 & HF API (Dec 2026) |
| Context & attention | 128K context; 5:1 local-to-global attention; 512 sliding window | Up to 256K architectural context (**validated at 128K**); 5:1 local-to-global; 1,024 sliding window | Model card specifications & Inputs/Outputs |
| Modalities & encoders | Text, vision (~150M native Gemma 4), **audio (~300M native Gemma 4, 16 kHz / 30s max)** | Text, vision (~550M native Gemma 4); **no audio** (pair with MedASR) | Drops MedSigLIP pre-training used in MedGemma 1/1.5 |
| BF16 memory / hardware | ~18 GB (24 GB+ GPU like L4 / RTX 4090, or 24 GB+ MacBook Pro) | ~58 GB (single 80 GB+ GPU: A100, H100, RTX PRO 6000) | Google Research launch blog |
| Quantized local footprint | 5.13 GB (`UD-Q4_K_XL` + ~1.0 GB F16 projector); ~4–5 GB `.litertlm` (no accuracy published) | 17.01 GB (`UD-Q4_K_XL` + ~1.2 GB F16 projector); 18–19 GB Ollama build | Unsloth, LiteRT-LM card, Ollama library |
| License | HAI-DEF Terms of Use (weights gated on HF; Cookbook code Apache 2.0) | HAI-DEF Terms of Use (weights gated on HF; Cookbook code Apache 2.0) | Contrasts with Apache 2.0 base Gemma 4 |

## MedGemma 2 vs Gemma 4 and MedGemma 1.5 benchmarks {#medgemma-2-vs-gemma-4-and-medgemma-1-5-benchmarks}

Google's model card shows **MedGemma 2** beating base Gemma 4 on every agentic tool-use and grounding benchmark in `bfloat16`, matching Gemma 4 within noise on EHR summarization, and trailing **MedGemma 1.5 4B** on three core 2D image-classification benchmarks. All official evaluations ran at Gemma 4's default sampling (`temperature=1.0`, `top_p=0.95`, `top_k=64`), with multi-turn agent tests wrapped in a basic ReAct loop and no web search on ClinSeek-Bench.

### MedGemma 2 tool calling, grounding, and EHR benchmarks

On multi-step clinical workflows—where MedGemma 1.5 had no native tool calling—MedGemma 2 posts its largest gains over Gemma 4 at the E4B size. On MedCalc-Bench-Verified, where the model extracts clinical variables and writes Python executed inside an isolated sandbox, MedGemma 2 E4B rises **21.2 percentage points** over Gemma 4 E4B (59.1 vs 37.9), and AgentEHR common SQL F1 rises from 10.2 to **27.7**. At 26B MoE, base Gemma 4 starts much higher, narrowing MedGemma 2's margin to 5.0 points on MedAgentBench (86.3 vs 81.3), 6.6 points on MedCalc-Bench-Verified (72.8 vs 66.2), and 1.9 points on ClinSeek-Bench (49.1 vs 47.2).

| Benchmark | Task & metric | MedGemma 2 E4B | Gemma 4 E4B | MedGemma 2 26B MoE | Gemma 4 26B |
|---|---|---:|---:|---:|---:|
| MedAgentBench | Multi-step FHIR EHR lookup/order (success %) | **53.3** | 48.7 | **86.3** | 81.3 |
| MedCalc-Bench-Verified | Sandboxed Python clinical calculation (acc %) | **59.1** | 37.9 | **72.8** | 66.2 |
| AgentEHR (common) | SQL EHR decision prediction (F1) | **27.7** | 10.2 | **30.7** | 23.5 |
| AgentEHR (rare) | SQL EHR rare-case prediction (F1) | **23.3** | 7.1 | **26.5** | 22.5 |
| ClinSeek-Bench* | Offline EHR evidence search (F1) | **44.0** | 33.5 | **49.1** | 47.2 |
| Grounded Clinical QA** | Source-cited clinical QA (acc %) | **94.8** | 85.2 | **95.6** | 90.8 |
| EHRQA (FHIR)** | Longitudinal FHIR QA (acc %) | **95.6** | 94.6 | **95.2** | 94.7 |
| DischargeMe (course)*** | Hospital course summary (0–10 LLM judge) | 7.08 | **7.09** | 7.29 | **7.31** |
| DischargeMe (discharge)*** | Discharge summary (0–10 LLM judge) | **7.35** | 7.26 | **7.58** | 7.49 |

*Source: Google MedGemma 2 Model Card (v2.0.0, Dec 3, 2026), BF16 weights. \*ClinSeek-Bench run without internet access. \*\*Internal Google datasets (MedGemma 1.5 4B scored 13.1 on Grounded Clinical QA and 38.0 on EHRQA FHIR). \*\*\*DischargeMe uses a 2,000-example LLM-judge rubric (factuality, grounding, clarity, length), not the BioNLP 2024 metric.*

<img src="/images/medgemma-2-benchmarks/medgemma-2-tool-benchmarks.jpg" alt="Google Research bar chart comparing MedGemma 2 and Gemma 4 across MedAgentBench, MedCalc-Bench-Verified, AgentEHR, and ClinSeek-Bench for E4B and 26B MoE variants" width="1600" height="1106" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Official BF16 agentic benchmark chart comparing MedGemma 2 against base Gemma 4 using a basic ReAct loop. Note that AgentEHR shows the MIMIC-IV-Common split and ClinSeek-Bench disables internet search. Source: [Google Research Blog](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/).*

On long-context EHR QA (text and FHIR), base Gemma 4 already scores 94.6–97.1%, leaving MedGemma 2 less than one percentage point of headroom; on DischargeMe hospital course summaries, base Gemma 4 edges MedGemma 2 at both sizes (7.09 vs 7.08 at E4B; 7.31 vs 7.29 at 26B). On medical text benchmarks—reported in the model card only for the 4B size—MedGemma 2 E4B reaches **82.3%** on MedQA (up from 69.1 on MedGemma 1.5 4B and 74.0 on Gemma 4 E4B), **78.6%** on PubMedQA (vs 73.0), and **81.6%** on MMLU Med (vs 79.0). No equivalent 26B text table is included in the model card.

### MedGemma 2 vs MedGemma 1.5 imaging classification regressions

On 2D medical image classification, **MedGemma 1.5 4B outperforms MedGemma 2 E4B** on three of the five main classification datasets—a regression Google acknowledges by keeping MedGemma 1.5 available for image classification tasks. Only anatomical bounding-box localization (Chest ImaGenome IoU) improves sharply at 4B, climbing from 38.0 to **53.7**, while moving up to the 26B MoE checkpoint recovers or exceeds MedGemma 1.5 4B on MIMIC-CXR, CheXpert, and US-DermMCQA (still trailing 1.5 4B on PathMCQA at 68.0 vs 70.0).

| Imaging benchmark | Metric | MedGemma 2 E4B | MedGemma 1.5 4B | Gemma 4 E4B | MedGemma 2 26B MoE | Gemma 4 26B |
|---|---|---:|---:|---:|---:|---:|
| MIMIC-CXR (top 5) | Macro F1 | 86.3 | **89.5** | 74.2 | **89.8** | 84.9 |
| CheXpert CXR (top 5) | Macro F1 | 48.8 | 48.2 | 34.9 | **51.2** | 49.3 |
| PathMCQA* (histopathology) | Accuracy | 63.3 | **70.0** | 42.7 | 68.0 | 49.6 |
| US-DermMCQA* (dermatology) | Accuracy | 68.5 | 73.5 | 62.0 | **77.2** | 70.2 |
| MS-CXR-T (longitudinal) | Macro accuracy | 65.1 | **65.7** | 62.1 | **65.7** | 63.0 |
| Chest ImaGenome (anatomy bbox) | IoU | 53.7 | 38.0 | 21.5 | **54.2** | 34.1 |

*Source: Google MedGemma 2 Model Card (v2.0.0). \*Internal datasets. Single-image 2D evaluations used the 1,120 visual-token budget rather than the 280-token default.*

### MedGemma 2 Q4_K_M local test vs BF16 official scores

In the first independent local benchmark published on December 4, 2026—ComputingForGeeks's RTX 4090 test under Ollama 0.40.19 using `Q4_K_M` quantizations across six models—base Gemma 4 matched or beat MedGemma 2 on most local checks. That test covers a small sample (50 MedQA questions, two openly licensed images, one FHIR eGFR tool loop, and 32K speed/VRAM; no BF16, audio, or 3D scans), so it measures quantized edge behavior rather than overturning Google's full BF16 suites, yet its failure patterns mirror the model card's warnings:

- **MedQA 50-question sample**: Both E4B builds tied at **40/50**; at 26B, Gemma 4 scored **46/50** vs **45/50** for MedGemma 2 26B and MedGemma 1 27B—statistical parity within sample noise.
- **8 GB-tier chest X-ray**: MedGemma 1.5 4B identified 4 of 5 findings across all 3 runs at 4.8 GiB VRAM, whereas `MedGemma 2 E4B` hallucinated a medical device and called the heart normal in all 3 runs.
- **24 GB-tier image stability**: `MedGemma 2 26B` delivered the clearest win in the suite—hitting 4 of 5 X-ray findings and flagging melanoma in 3 of 3 runs—while Gemma 4 26B burned **32,216 thinking tokens** on one skin-lesion run and returned no final answer.
- **FHIR eGFR loop & token speed**: On a small GPU, Gemma 4 E4B completed 3 of 3 runs cleanly and generated **271 tok/s** (aided by a speculative draft model bundled in Ollama's Gemma 4 build) vs **164 tok/s** for MedGemma 2 E4B, which pulled a year-old creatinine value in 1 of 3 runs.

As we saw with [MiniMax M4's launch numbers versus independent evaluations](/tutorials/minimax-m4-benchmark/), BF16 vendor tables do not guarantee quantized local margins. Teams running 4-bit builds on 8–24 GB GPUs should test their exact quant against base Gemma 4 and MedGemma 1.5 on representative cases before migrating.

## MedGemma 2 architecture: 26B MoE vs E4B and dropping MedSigLIP {#medgemma-2-architecture-and-medsiglip-tradeoffs}

**MedGemma 2** leaves the underlying Gemma 4 decoder-only transformer architecture completely unchanged and removes the medically pre-trained **MedSigLIP** vision encoder used in MedGemma 1 and 1.5. Both checkpoints instead reuse Gemma 4's native vision encoder (plus Gemma 4's native audio encoder on E4B only), relying on medical post-training across text, FHIR/EHR trajectories, radiology, pathology, dermatology, ophthalmology, ECGs, surgical video, genomics, and tool-use traces.

That architectural choice explains both the Day-0 tooling compatibility and the 4B imaging drop:

- **Shared Gemma 4 attention mechanics**: Both models use a 5:1 local-to-global attention ratio with a 262K vocabulary, applying partial RoPE (`p = 0.25`, `theta = 1M`) on global layers and standard RoPE (`theta = 10k`) on local sliding-window layers (512 tokens on E4B, 1,024 on 26B MoE). Keeping the base topology identical gives MedGemma 2 immediate support across vLLM, llama.cpp, Ollama, Unsloth, MLX, and LiteRT-LM—a deployment advantage shared by other sparse/MoE open weights such as [Qwen 4 35B A3B](/tutorials/qwen-4-35b-a3b-benchmarks/).
- **Why E4B lost ground on 2D classification**: Without MedSigLIP's dedicated medical image pre-training, E4B's ~150M general-purpose vision encoder absorbs radiology and histopathology exclusively during post-training. That suffices for bounding-box localization and grounding, yet trails MedGemma 1.5 4B's MedSigLIP encoder on fine-grained pathology (63.3 vs 70.0) and dermatology (68.5 vs 73.5). The 26B MoE's larger ~550M vision encoder recovers most of that deficit.
- **Parameter & context counts**: Google's spec sheet lists E4B as "4.5B effective" and "~8B total including per-layer embeddings" (7.996B BF16 parameters on Hugging Face) across 42 layers, while 26B MoE stores 25.2B nominal / 25.81B Hugging Face BF16 parameters across 30 layers and 128 routed experts (8 active + 1 shared, ~3.8B active per token). Although the Gemma 4 26B A4B architecture supports 256K tokens, Google's model card validates both MedGemma 2 sizes only up to **128K tokens**.
- **Visual token budget**: Both models accept configurable `max_soft_tokens` per image (70, 140, 280 default, 560, or 1,120). Single-image 2D benchmarks in the model card ran at **1,120 visual tokens**—four times the 280-token default—while multi-slice 3D CT, MRI, or whole-slide imaging uses 70 or 140 tokens per slice (with 3-window Hounsfield Unit RGB normalization for CT). Running 2D chest X-rays at the 280-token default silently reduces visual resolution relative to Google's reported scores.

<img src="/images/medgemma-2-benchmarks/medgemma-2-capabilities.jpg" alt="Google Research capability diagram for MedGemma 2 26B MoE and E4B across 2D imaging, clinical audio via MedASR or native E4B, text and FHIR records, and agentic tool calling, code generation, grounding, and extraction" width="1600" height="721" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Capability split across MedGemma 2 26B MoE and E4B. Native audio transcription exists only in E4B; server deployments using 26B MoE pair it with dedicated MedASR. Source: [Google Research Blog](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/).*

### MedGemma 2 tool calling and unbenchmarked clinical modalities

MedGemma 2 structures tool-calling workflows around three patterns shown in the model card and open-source **HAI-DEF Cookbook**: querying HL7 FHIR R4 or SQL EHR databases, generating typed Python calculation scripts executed inside an isolated container, and retrieving passages from local clinical guidelines (such as a SQLite vector index backed by EmbeddingGemma 2) with inline citations.

<img src="/images/medgemma-2-benchmarks/medgemma-2-medcalc-workflow.jpg" alt="Three-step MedCalc-Bench-Verified workflow diagram showing a clinical case prompt, MedGemma 2 26B generating prose reasoning and Cockcroft-Gault Python code in one completion, and an isolated sandbox returning 41.0 mL/min" width="1600" height="821" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Single-turn Python calculation workflow from MedCalc-Bench-Verified: the harness passes a case note, MedGemma 2 emits prose reasoning plus Cockcroft-Gault Python code, and an isolated sandbox computes the result (`41.0 mL/min`). Source: [Google Research Blog](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/).*

One significant gap appears in the Model Data section of the model card: Google discloses that post-training included **CT, MRI, whole-slide histopathology, genomics, ECGs, endoscopy/surgical video, ultrasound, and mammography**, yet **zero evaluation scores** for any of those eight modalities appear in the card. Teams targeting specialized imaging—such as cardiac ultrasound denoising analyzed in our [structured-noise diffusion ultrasound study](/tutorials/ultrasound-haze-structured-noise-diffusion/)—should treat those eight modalities as unbenchmarked starting points that require local validation.

## MedGemma 2 GGUF quantization, VRAM requirements, and local setup {#medgemma-2-gguf-quantization-and-local-setup}

Running **MedGemma 2 GGUF** locally cuts model weights from ~58 GB (26B BF16) and ~18 GB (E4B BF16) down to **17.01 GB** and **5.13 GB** at Unsloth's recommended `UD-Q4_K_XL` quant—plus ~1.0–1.2 GB for the F16 multimodal projector and KV cache overhead—while exposing an important domain penalty: across every bit width in Unsloth's five-domain KL divergence (KLD) benchmark, **medical tokens drift farther from BF16 than general chat, multilingual text, code, or agent tool-use tokens**.

| Model & Unsloth GGUF quant | Weight size (GB) | General chat KLD ↓ | Medical KLD ↓ | Code / reasoning KLD ↓ | Agent / tool use KLD ↓ | 5-domain mean KLD ↓ |
|---|---:|---:|---:|---:|---:|---:|
| E4B `UD-Q2_K_XL` | 3.72 | 0.01671 | **0.02502** | 0.00481 | 0.00894 | 0.01497 |
| E4B `UD-Q3_K_XL` | 4.59 | 0.00539 | **0.00791** | 0.00165 | 0.00351 | 0.00497 |
| E4B `UD-Q4_K_XL` (rec.) | 5.13 | 0.00240 | **0.00324** | 0.00063 | 0.00128 | 0.00209 |
| E4B `UD-Q6_K_XL` | 7.42 | 0.00042 | **0.00050** | 0.00011 | 0.00025 | 0.00035 |
| E4B `UD-Q8_K_XL` | 8.71 | 0.00038 | **0.00044** | 0.00010 | 0.00024 | 0.00032 |
| 26B-A4B `UD-Q2_K_XL` | 10.55 | 0.04957 | **0.09676** | 0.01129 | 0.03401 | 0.04978 |
| 26B-A4B `UD-Q3_K_XL` | 12.91 | 0.01481 | **0.03437** | 0.00347 | 0.01110 | 0.01623 |
| 26B-A4B `UD-Q4_K_XL` (rec.) | 17.01 | 0.00511 | **0.01190** | 0.00111 | 0.00420 | 0.00557 |
| 26B-A4B `UD-Q6_K_XL` | 23.30 | 0.00210 | **0.00510** | 0.00038 | 0.00192 | 0.00237 |
| 26B-A4B `UD-Q8_K_XL` | 27.64 | 0.00212 | **0.00510** | 0.00036 | 0.00200 | 0.00238 |

*Source: [Unsloth MedGemma 2 Local Guide](https://unsloth.ai/docs/models/medgemma-2) (Dec 2026). KLD measured on assistant tokens vs BF16 reference; lower is closer to BF16 and does not directly equal clinical accuracy. Bold highlights Medical KLD as the worst-affected domain in every row.*

Two practical deployment takeaways emerge from those tables, echoing the VRAM sizing trade-offs we tracked in [Hy4 Flash GGUF sizing](/tutorials/hy4-flash-gguf/) and [Edge0-145B local hardware requirements](/tutorials/edge0-145b-hardware-requirements/):

- **Keep 26B MoE at Q4 or Q6**: Dropping `26B-A4B` from `UD-Q4_K_XL` (17.01 GB) to `UD-Q3_K_XL` (12.91 GB) nearly triples Medical KLD from 0.01190 to **0.03437**, and `UD-Q2_K_XL` spikes to **0.09676**. Stepping up from `UD-Q4_K_XL` to `UD-Q6_K_XL` (23.30 GB) cuts Medical KLD in half to 0.00510—matching `UD-Q8_K_XL` (27.64 GB) at 4.3 GB less memory. On a 32 GB GPU or 36–48 GB unified-memory Mac, `UD-Q6_K_XL` is the clean sweet spot.
- **Required runtime flags for `llama.cpp`, `transformers`, and Ollama**:
  - In `llama.cpp`, `--reasoning-budget 0` does **not** disable thinking mode; pass `--chat-template-kwargs '{"enable_thinking":false}'` for short JSON extractions or structured reports.
  - When serving `26B-A4B` with images in `llama-server`, keep `-b 2048 -ub 2048` so llama.cpp does not truncate image tokens.
  - Place **image content before text** and **audio content after text**, and omit prior `<|channel>thought` blocks from multi-turn chat history except inside active tool-calling turns.
  - In Hugging Face `transformers`, install `transformers>=5.15.0` (5.10.1 adds baseline Gemma 4 support; 5.15.0+ adds prefix-aware response parsing for thinking + tool calls).
  - Ollama ships `medgemma2:e4b` (6.6–7.5 GB, 128K) and `medgemma2:26b` (18–19 GB, 256K), mirroring the single-command local setup covered in our [Inkling 2 Mini Ollama guide](/tutorials/inkling-2-mini-ollama/), and Unsloth/ggml-org GGUF repos on Hugging Face are ungated (`gated: false`), while remaining governed by HAI-DEF terms.

## MedGemma 2 LiteRT-LM on-device speed and medical audio limits {#medgemma-2-litert-lm-on-device-and-audio-limits}

Google's offline `.litertlm` build for **MedGemma 2 E4B** (`litert-community/medgemma-2-e4b-it-litert-lm`) fits in **4–5 GB** and decodes at **17.2–21.7 tokens/s** on flagship phones and **58.1–96.0 tokens/s** on desktop GPUs, yet Google published **zero accuracy benchmarks** for this quantized checkpoint. On clinical speech, E4B's new native audio encoder cuts Gemma 4's dictation word error rate by more than half while still trailing Google's dedicated **MedASR** model by 1.4x–2.0x.

### MedGemma 2 LiteRT-LM phone and desktop speed

Measured across 5 runs (median, 1,024 prefill / 256 decode tokens, 4,096 context, 280-token 960×672 PNG vision), the mixed-precision 4/8-bit `.litertlm` checkpoint reaches interactive decode speeds across mobile and desktop hardware:

| Device & backend | Prefill (tok/s) | Decode (tok/s) | Vision encoder (s) | Reported Text + Vision memory (MB)* |
|---|---:|---:|---:|---:|
| Google Pixel 11 Pro (TPU) | 1,353 | 18.2 | 1.09 | 561 (CPU RSS; NPU mem separate) |
| Samsung Galaxy S26 Ultra (GPU) | 1,138 | 17.2 | 0.68 | 978 (CPU RSS) |
| Samsung Galaxy S26 Ultra (CPU) | 162 | 13.7 | 2.19 | 3,766 (CPU RSS) |
| Apple iPhone 17 Pro (GPU) | 1,433 | 21.7 | 0.49 | 527 (CPU/GPU footprint) |
| MacBook Pro M5 (GPU) | 1,109 | 58.1 | 0.31 | 717 (CPU/GPU footprint) |
| MSI Vector 16 HX RTX 5080 (GPU) | 2,024 | 89.2 | 0.14 | 4,195 |
| Linux NVIDIA RTX 4090 (GPU) | 2,229 | 96.0 | 0.15 | 1,046 (CPU RSS) |

*Source: `litert-community/medgemma-2-e4b-it-litert-lm` Hugging Face card (Dec 3, 2026). \*Memory numbers reflect host OS process counters (`ru_maxrss` / `phys_footprint` / `PrivateUsage`), which primarily capture CPU RAM on discrete GPU/NPU setups; total model footprint is ~4–5 GB. The HAI-DEF Cookbook targets mobile devices with 12 GB of GPU memory for agentic offline recipes.*

Because the model card warns that quantized and converted checkpoints (GGUF, LiteRT, MLX) may behave differently from the BF16 reference—and Unsloth's KLD tables confirm medical tokens drift fastest—any team deploying `.litertlm` offline needs its own accuracy evaluation against 16-bit E4B rather than relying on Google's BF16 scores.

### MedGemma 2 E4B audio transcription vs MedASR

Native audio input is limited to **MedGemma 2 E4B** (16 kHz sampling, 30-second maximum clip, batch audio only—no live streaming microphone capture or ambient listening). Under the Massive Sound Evaluation Benchmark (MSEB) framework, E4B's fine-tuned audio encoder cuts error rates sharply against base Gemma 4 E4B while staying behind standalone MedASR across all five dictation sets:

| Dictation dataset (WER % ↓) | MedGemma 2 E4B | Gemma 4 E4B | Dedicated MedASR |
|---|---:|---:|---:|
| Audio Dataset 1* (radiology) | 10.6% | 27.2% | **5.4%** |
| Audio Dataset 1* (family medicine) | 11.9% | 28.4% | **7.3%** |
| Audio Dataset 1* (general & internal med.) | 15.9% | 29.5% | **9.5%** |
| Audio Dataset 1* (internal medicine) | 17.6% | 43.2% | **10.2%** |
| Eye Gaze (chest X-ray dictation) | 7.3% | 24.2% | **5.2%** |

*Source: Google MedGemma 2 Model Card (v2.0.0). \*Internal datasets. Lower WER is better.*

Google's own HAI-DEF Cookbook reflects this split: its offline *Three input paths* and *Audio transcription hand-off* recipes pair MedGemma 2 E4B with **MedASR** to produce a human-reviewed draft transcript instead of feeding dictation straight into E4B's native audio encoder.

## MedGemma 2 license: HAI-DEF Terms of Use vs Gemma 4 Apache 2.0 {#medgemma-2-hai-def-license-vs-apache-2}

**MedGemma 2** weights ship under Google's **Health AI Developer Foundations (HAI-DEF) Terms of Use**, whereas base Gemma 4 and Google's HAI-DEF Cookbook Python scripts use **Apache 2.0**. Every MedGemma 2 checkpoint—including official BF16 safetensors, `.litertlm` mobile bundles, and third-party GGUF or Ollama conversions—inherits the HAI-DEF agreement.

Four clauses in Sections 2–3 of the HAI-DEF Terms shape product and compliance decisions:

- **Downstream restriction pass-through (Section 3.1)**: Any redistribution of weights or Model Derivatives—including fine-tuned checkpoints or synthetic-data distillations—must pass Section 3.2's use restrictions as an enforceable agreement, supply a copy of the HAI-DEF Terms, and ship a Notice file.
- **Medical-device manufacturer shield (Section 3.2)**: Developers must seek Health Regulatory Authorization where applicable and may not use the models in any manner that could cause a regulator to deem Google a "manufacturer" of a medical device.
- **Remote restriction clause (Section 3.2)**: Google reserves the right to restrict usage ("remotely or otherwise") of HAI-DEF Services that it reasonably believes violate the agreement.
- **Non-clinical baseline boundary**: Both the model card and launch blog specify that MedGemma 2 outputs are preliminary starting points only—unsuited for direct diagnosis, patient management, treatment recommendations, or clinical calculations without developer adaptation, sandboxing, and independent clinical validation.

### MedGemma 2 vs Gemma 4 vs MedGemma 1.5 selection matrix

| Workload & hardware constraint | Recommended starting point | Measured basis |
|---|---|---|
| Hospital VPC / 80 GB+ GPU: multi-step FHIR/SQL agents, Python clinical calculators, RAG grounding | **MedGemma 2 26B MoE** (BF16, ~58 GB) | Highest verified tool-use accuracy (86.3 MedAgentBench, 72.8 MedCalc, 95.6 Grounded QA) and strongest 2D imaging recovery |
| Local 24–32 GB GPU or 36–48 GB Mac: multimodal imaging + reasoning | **MedGemma 2 26B MoE** (`UD-Q4_K_XL` or `UD-Q6_K_XL`) | Preserves 24 GB imaging stability; `UD-Q6_K_XL` (23.3 GB) cuts Medical KLD in half vs Q4 |
| Pure 2D radiology/pathology/dermatology classification on 8–16 GB VRAM | **MedGemma 1.5 4B** (or **MedSigLIP** for non-text) | Retains medically pre-trained MedSigLIP encoder; beats MedGemma 2 E4B on MIMIC-CXR, PathMCQA, and US-DermMCQA |
| Text-heavy EHR QA, discharge summaries, or commercial products needing Apache 2.0 | **Gemma 4** (E4B or 26B A4B) | Matches or edges MedGemma 2 on DischargeMe course summaries and small-sample Q4_K_M MedQA, with Apache 2.0 licensing and faster Ollama draft decoding |
| Offline clinical dictation pipelines | **MedASR + MedGemma 2** | Cuts dictation WER nearly in half vs E4B native audio (5.4% vs 10.6% on radiology) and enables human transcript review |

## References {#references}

1. Fereshteh Mahvar and Maddie Traverse, Google Research. [Introducing MedGemma 2: Our most capable open model for health AI developers](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/) (Dec 3, 2026).
2. Google Health AI Developer Foundations. [MedGemma 2 Official Model Card (v2.0.0)](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card) and [HAI-DEF Terms of Use](https://developers.google.com/health-ai-developer-foundations/terms) (Dec 3, 2026).
3. Unsloth AI. [MedGemma 2 — Run Locally Guide & 5-Domain GGUF KLD Benchmarks](https://unsloth.ai/docs/models/medgemma-2) (Dec 2026).
4. LiteRT Community / Google AI Edge. [litert-community/medgemma-2-e4b-it-litert-lm On-Device Benchmarks](https://huggingface.co/litert-community/medgemma-2-e4b-it-litert-lm) and [HAI-DEF Cookbook](https://github.com/google-health/medgemma/tree/main/cookbook) (Dec 3, 2026).
5. Klinsmann Öteyo, ComputingForGeeks. [MedGemma 2 vs Gemma 4 vs MedGemma 1.5: Local Q4_K_M Benchmark on RTX 4090](https://computingforgeeks.com/medgemma-2-vs-gemma-4-vs-medgemma-1-5-benchmark/) (Dec 4, 2026).
