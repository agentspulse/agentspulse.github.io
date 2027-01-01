---
layout: article-sky
article_variant: research-review
lang: en
title: "Waterproof Proof Assistant Architecture: How Waterproof River Verifies LLM Hints and Where 4B QLoRA Fails"
seo_title: "Waterproof Proof Assistant: River Architecture & QLoRA"
description: "Inside the Waterproof proof assistant's River LLM tutor: Pétanque 3-retry hint verification, 7/15 Socratic leaks, and why local Gemma-3-4B QLoRA overfits."
keywords: "waterproof proof assistant, waterproof river, autoformalization llm, ai autoformalization, rocq-lsp, petanque, controlled natural language"
tags: [formal-verification, llm-agents, rag, qlora, autoformalization, rocq]
categories: [frontier-research]
permalink: /tutorials/waterproof-proof-assistant/
thumbnail: "/images/waterproof-proof-assistant/cover.png"
og_image: "/images/waterproof-proof-assistant/cover.png"
date: 2027-01-01
last_modified_at: 2027-01-01
author_name: "AgentsPulse Editorial Team"
cover_alt: "Three-tier neuro-symbolic architecture diagram of Waterproof River linking the VS Code Waterproof CNL editor and @River chat participant through proof context tools, rocq-lsp with Pétanque isolated step checking, and lecture-notes retrieval to Cloud Copilot LLMs or a local Gemma-3-4B QLoRA prototype"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Neuro-Symbolic System Analysis"
research_scope: "Waterproof River: An AI Tutor for Waterproof (EPTCS 460, pp. 98–118; arXiv:2612.41392v1, Dec 24, 2026; Dick Arends, Pim Otte, Mikołaj Pujanek, and Jim Portegies), plus the MIT-licensed impermeable/waterproof-river extension and Visual Studio Marketplace listings"
scope_note: "All architectural mechanisms, classroom deployment counts, 15-conversation restraint checks, and local Gemma-3-4B QLoRA observations come from the 21-page EPTCS 460 paper and official extension documentation. As the authors note, the Analysis 1 pilot did not include a controlled educational study, and local QLoRA experiments were evaluated qualitatively rather than with a published pass-rate table."
dek: "Pairing an LLM with a deterministic proof kernel solves hallucinated tactics, yet classroom deployment of Waterproof River inside the Waterproof proof assistant exposes three harder bottlenecks: prompt-only Socratic restraint leaked direct fixes in 7 of 15 runs, free cloud models missed earlier logical mistakes, and QLoRA fine-tuning on Gemma-3-4B learned syntax without generalizing to unseen proof strategies."
key_takeaways:
  - "Waterproof River connects VS Code's @River chat participant to rocq-lsp and Pétanque, testing candidate proof steps in an isolated proof environment for up to 3 error-feedback retries before rewriting a verified step into a Socratic hint."
  - "Passing every parser-error line to the LLM failed because one typo cascades across subsequent lines; narrowing context to the single syntax error at the cursor enabled reliable inline diagnostics and one-click fixes."
  - "In 15 repeated conversations on the same proof, VS Code's auto model (mai-code-2-flash) spotted the student's logical error 15/15 times but leaked the direct Waterproof fix 7/15 times; verified code also did not stop hallucinated explanations."
  - "Fine-tuning gemma-3-4b-it with QLoRA on replayed Analysis 1 Pétanque states taught valid Waterproof controlled-natural-language syntax on a 4 GB VRAM budget, yet logical correctness held only when overfitted to homework proofs."
  - "For lecture-note grounding, the authors skipped JS-runtime vector databases in favor of a secondary-LLM topic index in production, and prototyped LaTeX structural chunking with reranker thresholding that injects zero context on conversational follow-ups."
article_toc:
  - id: "waterproof-proof-assistant-architecture"
    label: "Pétanque Verified Hint Loop"
  - id: "waterproof-river-tool-calling"
    label: "Tool Loop & Vectorless RAG"
  - id: "waterproof-river-cloud-llm-restraint"
    label: "Cloud Restraint & Model Gaps"
  - id: "waterproof-river-local-gemma-3-4b-qlora"
    label: "Local 4B QLoRA & LaTeX RAG"
  - id: "waterproof-proof-assistant-vs-lean-copilot"
    label: "vs. Lean Copilot & Autoformalization"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/deepmind-formal-papers/"
    title: "DeepMind Formal Papers Architecture: PaperLib, Megatheorems, and Verification Limits"
    description: "How large-scale formalization pipelines pair LLM search with Lean verification and where proof checking still bottlenecks."
  - url: "/tutorials/riemann-hypothesis-lean-proof/"
    title: "Riemann Hypothesis Lean Proof: How the Claude-Assisted Proof Was Checked"
    description: "Why a deterministic proof kernel separates plausible mathematical prose from machine-checked arguments."
  - url: "/tutorials/claude-code-verification/"
    title: "Claude Code Verification: How to Set Up Checks Agents Can't Game"
    description: "Practical harness patterns for backing generative coding agents with deterministic verifiers."
---

Backing an LLM tutor with the **Waterproof proof assistant** guarantees valid formal proof steps, yet it still leaked direct answers in 7 of 15 repeated runs and could not prevent a local 4B QLoRA model from overfitting homework solutions. Built by Dick Arends, Pim Otte, Mikołaj Pujanek, and Jim Portegies across Radboud University, Utrecht University, and Eindhoven University of Technology (TU/e), **Waterproof River** (`@River`) connects GitHub Copilot models to Waterproof's Rocq-backed controlled natural language editor through `rocq-lsp` and Pétanque ([EPTCS 460 / arXiv:2612.41392](https://arxiv.org/abs/2612.41392), submitted December 24, 2026).

During the 2025–2026 Analysis 1 course at TU/e—nearly 300 enrolled students using compulsory Waterproof, with download counts indicating 50–100 opt-in River users—the 21-page system report captured concrete failure modes across both cloud and local inference. Cloud model tiers produced uneven error detection inside the same VS Code extension, verified code suggestions still shipped with hallucinated prose explanations, and a local `gemma-3-4b-it` adapter mastered Waterproof's syntax without generalizing to unseen proof paths. For teams building verifier-backed developer tools on [AgentsPulse](/), the design documents reusable engineering trade-offs in isolated state checking, cursor-scoped diagnostics, vectorless retrieval, and small-model fine-tuning ceilings.

## Waterproof proof assistant architecture: how Waterproof River verifies hints with Pétanque {#waterproof-proof-assistant-architecture}

The **Waterproof proof assistant** pairs a strict controlled natural language (CNL) parser with a deterministic Rocq (formerly Coq) or Lean kernel, and Waterproof River extends it by executing every candidate LLM proof step inside an isolated Pétanque proof state before writing a student-facing hint. Separating generative proposals from deterministic verification keeps the proof kernel as the source of truth while leaving the student's live document untouched.

Waterproof is designed to teach undergraduates proof construction that transfers to pen-and-paper mathematics, so it constrains students to a small set of English-like proof constructions rather than native Rocq tactics. That rigid phrasing reinforces proof patterns, yet earlier TU/e studies showed beginners lose substantial time to spelling mistakes and misplaced parentheses, while Waterproof's built-in `Help.` command only inspects local tactic states instead of proof strategy. Out-of-the-box LLMs struggle on the same syntax because public training corpora contain very few Waterproof scripts. Arends et al. supply Waterproof syntax instructions and few-shot examples in context, then verify candidate steps directly against Rocq via `rocq-lsp` and its **Pétanque** plugin.

### Five-step verified hint pipeline and 3-retry error loop

When a student invokes `@River /hint` or asks for a hint in free-flow chat, River runs a five-stage pipeline before displaying any reply:

1. **Trigger and state capture**: River queries Waterproof for the active proof state at the cursor, including the current goal, remaining sub-goals, partial proof text, and active hypotheses.
2. **Candidate generation (`Hint Prompt`)**: The model is prompted to output a single concrete Waterproof step that advances the proof.
3. **Isolated verification in Pétanque**: Through Pétanque inside `rocq-lsp`, River creates an independent proof environment matching the student's exact state and runs the candidate step. Failed trials roll back cleanly without mutating the student's file.
4. **Error-feedback retry (up to 3 attempts)**: When the output is malformed or Rocq rejects the step, River appends the failed step and Rocq's error message to the prompt and retries, capped at 3 attempts.
5. **Pedagogical rewrite (`Rewrite Prompt`)**: Once Rocq accepts a step, a second prompt rewrites that verified step into a Socratic hint tailored to the conversation; if all 3 attempts fail, River informs the student that no verified hint could be found.

<img src="/images/waterproof-proof-assistant/hinting-pipeline.png" alt="Flowchart of Waterproof River's five-step verified hinting pipeline showing user trigger, Hint Prompt, isolated Rocq proof assistant verification with a failed error-message retry loop, and Rewrite Prompt producing a rewritten hint for chat or tool output" width="903" height="1473" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Figure 5 from [Arends et al., EPTCS 460 / arXiv:2612.41392](https://arxiv.org/abs/2612.41392) (CC BY 4.0): Waterproof River's verified hinting loop. Steps 3–4b iterate up to three times against an isolated Pétanque/Rocq state before Step 5 rewrites the verified step into a student hint.*

This generate–verify–retry loop mirrors the harness design in our guide on [deterministic verification checks for coding agents](/tutorials/claude-code-verification/), with one pedagogical twist: a coding agent returns the verified patch directly, whereas River treats the verified step as an internal oracle that the Rewrite Prompt must conceal from the student.

## Waterproof River tool-calling loop: cursor diagnostics, hidden hypotheses, and vectorless RAG {#waterproof-river-tool-calling}

Waterproof River ships as a separate MIT-licensed VS Code extension (`waterproof-tue.waterproof-river`) built on the **VS Code Chat Participant API**, exposing four modular tools inside a standard request–execute–append tool-calling loop instead of stuffing entire proof files or course lecture notes into every prompt. Keeping River separate from the compulsory Waterproof extension gives TU/e students an explicit opt-in boundary for privacy and sustainability preferences.

### Four tools and why River exposes hidden hypotheses to the model

The extension separates proof inspection into four distinct tools so the chat model pulls only the state each question requires:

| Tool category | Information returned | Key engineering design choice |
|---|---|---|
| **Text document reader** | Exercise statement + partial proof + explicit `cursor marker` | Anchors LLM reasoning to the exact cursor line because active goals depend on cursor position |
| **Proof state reader** | Current goal, all remaining sub-goals, and active hypotheses | Hypotheses are **hidden from students by default** in Waterproof, yet explicitly exposed to the LLM for richer context |
| **Isolated step evaluator** | Success/updated proof state or Rocq error via `rocq-lsp` + Pétanque | Evaluates candidate steps off-document with clean rollback on failure |
| **Lecture-notes retriever** | Relevant sections of Analysis 1 course notes | Uses a smaller secondary LLM over a predefined topic index instead of a JS vector database |

Two choices carry over directly to engineers tuning [agent harness context budgets](/tutorials/unhobbling-agent-harnesses/). Exposing hypotheses that Waterproof hides from first-year students gives the LLM full formal context without cluttering the student UI. For course retrieval, the authors deliberately avoided embedding-based vector databases in the shipped VS Code extension: running embedding models inside VS Code's JavaScript runtime would require external software installations for every student, and at the scale of a single Analysis 1 course, bundling a dedicated vector database added more installation friction than retrieval value.

### Cursor-scoped syntax help vs. cascading parser errors

Earlier builds of `/syntaxHelp` passed the LLM every line flagged as erroneous in the file. Because one typo in a controlled natural language script breaks parsing for downstream lines, the model received noisy multi-line error lists and struggled to locate the actual mistake. Narrowing syntax inspection strictly to the **cursor position** resolved the ambiguity and let River pair its chat explanation with an inline editor diagnostic and a one-click `Replace` button.

<img src="/images/waterproof-proof-assistant/syntax-help-editor.png" alt="Side-by-side VS Code screenshots showing Waterproof River flagging the misspelled tactic Taek as Take with an inline Replace action in the editor window and a Socratic hint in the chat panel" width="2016" height="627" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Figure 2 from [Arends et al., EPTCS 460 / arXiv:2612.41392](https://arxiv.org/abs/2612.41392) (CC BY 4.0): cursor-scoped syntax diagnostics for a misspelled `Take` tactic (`Taek`), pairing an inline editor autofix button with a guided chat response.*

### Free-form proof translation and the over-helpfulness bug

Extending syntax assistance further, `/translateProof` converts a student's free-form natural-language argument into valid Waterproof controlled natural language. Even GitHub Copilot's free `GPT-4.1` backend generates working syntax translations alongside line-by-line explanations. The harder constraint is keeping the model strictly faithful: it is supposed to translate without fixing mathematical errors or extending the proof. In the paper's worked example below, `GPT-4.1` still added an unrequested domain-verification comment on `M3 ∈ R` and pointed toward the next step, underscoring how loosely prompt instructions enforce strict non-intervention.

<img src="/images/waterproof-proof-assistant/proof-translation.png" alt="Side-by-side comparison of an informal student proof in the Waterproof editor on the left and River's GPT-4.1 translation into valid Waterproof controlled natural language syntax on the right" width="1600" height="662" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Figure 3 from [Arends et al., EPTCS 460 / arXiv:2612.41392](https://arxiv.org/abs/2612.41392) (CC BY 4.0): free-form proof input (left) translated into Waterproof CNL syntax by GPT-4.1 (right), including an extra domain-check comment on `M3` that the student did not write.*

## Waterproof River cloud LLM restraint: Gemini Pro 3.1 vs. GPT-4.1 and mai-code-2-flash {#waterproof-river-cloud-llm-restraint}

Verifying candidate steps in Rocq guarantees mathematical validity for the internal step, yet it does not enforce Socratic restraint or accurate explanations: across 15 repeated conversations on the same proof, VS Code's `auto` backend (`mai-code-2-flash`) caught the logical error all 15 times but printed the direct Waterproof fix in 7 of the 15 runs. Different GitHub Copilot model tiers also produced uneven debugging quality inside the same classroom tool.

In the TU/e Analysis 1 pilot (nearly 300 enrolled students, 50–100 estimated River users from downloads), students rated River moderately useful in course evaluations, though the authors note they did not run a controlled educational study while the software remained in active development. Classroom logs and repeated probes surfaced four production limits:

- **Prompt-only Socratic restraint leaks solutions**: In the paper's Figure 1 dialogue, `Gemini Pro 3.1 preview` spotted an invalid earlier choice in the student's proof and asked a guiding question instead of revealing the fix. Repeating variations of that same proof prompt 15 times several months later on Copilot's `auto` model—which selected `mai-code-2-flash` on every run (evaluated in our [MAI Code 2 Flash benchmarks](/tutorials/mai-code-2-flash/))—the model identified the logical mistake 15/15 times yet gave away the exact Waterproof fix 7/15 times. Because Step 5 relies solely on prompt adherence with no deterministic leak filter, restraint remains probabilistic.
- **Tiered model access introduces classroom equity gaps**: `Gemini Pro 3.1 preview` consistently flagged mistakes introduced in earlier proof steps, while the free default `GPT-4.1` frequently overlooked them. GitHub Education provides students free Copilot Pro access, yet premium request quotas remain finite; students who purchase extra premium credits gain stronger mathematical debugging than peers on the default tier.
- **Verified code still ships with hallucinated explanations**: Passing Pétanque guarantees the suggested Waterproof line is valid, while the surrounding prose remains unchecked. River repeatedly told students that Waterproof tactics must start with a capital letter even when capitalization was already right and the real error lay elsewhere.
- **VS Code Chat API locks the system prompt and excludes VSCodium**: Because the Chat Participant API fixes the system prompt, River must inject its "Socratic tutor" role inside a user message, where models often follow rules less reliably than in a system prompt. Coupling to GitHub Copilot's API also locks out VSCodium, the telemetry-free VS Code build that Waterproof itself supports.

## Waterproof River local Gemma-3-4B QLoRA: syntax gains vs. logical overfitting {#waterproof-river-local-gemma-3-4b-qlora}

Fine-tuning `gemma-3-4b-it` with QLoRA on replayed Analysis 1 Pétanque proof states taught a 4-billion-parameter model valid Waterproof controlled natural language syntax within a 4 GB VRAM laptop budget, yet logical generalization failed on unseen proofs: the adapter produced valid next steps only when overfitted to the homework corpus, effectively compressing fixed solutions into weights instead of learning reusable proving tactics.

Section 5 of the paper tests local open-weight deployment to address student privacy, energy use on routine theory questions, full control over the system prompt, and editor independence. Setting a baseline of **16 GB RAM and a 4 GB VRAM GPU** (matching TU/e's 2020–2021 laptop program, below the 2026–2027 standard of 32 GB RAM and 8 GB GPU), the authors selected `gemma-3-4b-it` so all layers could offload onto GPU memory for responsive latency.

### Zero-shot failure, QLoRA adapter switching, and why overfitting breaks tutoring

Out of the box, `gemma-3-4b-it` (roughly three orders of magnitude smaller than cloud frontier models) had zero knowledge of Waterproof. Asked about Waterproof software, it hallucinated a data-wiping utility that "completely and permanently erases data from digital storage devices" and invented Wikipedia and TechRadar links. Prompted for a next Waterproof step, it either wrote lengthy prose explanations or fell back to raw Rocq.

To support both general chat and Waterproof step generation inside 4 GB VRAM without hosting two full models, the team trained a modular **QLoRA** adapter with Unsloth on a free Google Colab **NVIDIA Tesla T4 (16 GB VRAM)**:

1. **Replay-generated training pairs**: Replaying Analysis 1 homework proofs through Pétanque captured exact pre-step states—current goal, active hypotheses, partial proof text, and lemma statement—paired with the single next Waterproof line (such as `Take a ∈ R.`). All input fields match what River extracts live at runtime.
2. **On-demand adapter attachment**: One base `gemma-3-4b-it` model remains loaded in VRAM for general questions, while the extension attaches the lightweight LoRA adapter only when the student invokes `/hint`.

Qualitative benchmarks exposed a sharp divide between syntax learning and mathematical generalization. With the adapter enabled, `gemma-3-4b-it` stopped emitting prose essays and generated valid Waterproof constructions (`Choose k := n.`, `We need to show that ...`). On proofs outside the training set, however, logical accuracy remained poor. Allowing the adapter to overfit restored valid step predictions on homework exercises by memorizing the dataset—a pedagogical dead end whenever a student takes a valid alternative proof strategy, because an overfitted adapter cannot adapt to unfamiliar proof states and may push the student back toward its memorized path. Despite being trained exclusively on single-step pairs and prompted to stop after one step, the local model also repeatedly output multiple consecutive steps that grew increasingly wrong.

### Local deployment friction and LaTeX RAG with reranker thresholding

Testing on local student-grade hardware surfaced immediate systems hurdles. Standard CUDA acceleration failed on older GPU drivers, forcing a fallback to **Vulkan** and manual compilation of the inference stack—ruling out manual installation for first-year students without a bundled or containerized distribution. Serving the local model behind an HTTP API proved significantly cleaner than running inference in-process inside VS Code's JavaScript runtime.

The most immediately deployable result from the local track was a **LaTeX lecture-notes RAG pipeline**:

- **Structural LaTeX chunking**: Raw teacher-supplied `.tex` lecture notes are split on chapters, sections, and subsections while isolating `definition`, `theorem`, `lemma`, and `proof` environments. Naive parsing still needs refinement, since splitting a lemma from its proof or indexing empty heading-only chunks lowers chunk utility.
- **Secondary reranker with relevance thresholding**: A dedicated reranking model scores candidate chunks against the user's query and filters out low-information structural fragments. When all retrieved chunks fall below a score threshold, the pipeline injects **zero** extra context—preventing irrelevant lecture text from bloating conversational follow-ups such as "Explain the last step in more detail."

Because this retrieval and reranking stack is model-agnostic, the authors note it can be ported directly to cloud models to trim prompt size rather than sending all Waterproof syntax rules on every request. Beyond pure client-side inference, they highlight institutional hosting on national academic compute (such as SURF in the Netherlands) to eliminate 4 GB VRAM limits and VSCodium restrictions, alongside emerging techniques like [weight-space programming](/tutorials/weight-space-programming/) noted in the paper's outlook.

| Deployment architecture | Model & hardware | System prompt & VSCodium | Verified-hint reliability | Main operational bottleneck |
|---|---|---|---|---|
| **Cloud via VS Code Copilot (shipped)** | Gemini Pro 3.1 preview, GPT-4.1, `mai-code-2-flash` | Locked system prompt; VS Code only (no VSCodium) | High on frontier tiers; weaker error spotting on free GPT-4.1; 7/15 fix leaks on `auto` | Paid request equity, privacy, energy overhead |
| **Local student laptop (prototype)** | `gemma-3-4b-it` + QLoRA adapter (16 GB RAM, 4 GB VRAM) | Full system prompt control; HTTP API works with VSCodium | Learns CNL syntax; fails logical generalization unless overfitted; ignores single-step cap | Driver/CUDA→Vulkan setup friction and 4B reasoning ceiling |
| **University / national host (proposed, e.g. SURF)** | Larger open-weight model + task adapters on institutional GPUs | Full system prompt control; editor-agnostic HTTP API | Expected closer to frontier models without third-party telemetry | Peak classroom concurrency (hundreds of students at once) and access control |

*Comparison of the three deployment architectures evaluated or proposed in [Arends et al., EPTCS 460 / arXiv:2612.41392](https://arxiv.org/abs/2612.41392), Sections 4–6.*

## Waterproof proof assistant vs. Lean Copilot and AI autoformalization {#waterproof-proof-assistant-vs-lean-copilot}

The **Waterproof proof assistant** with River differs from **Lean Copilot**, **LLMSTEP**, and research **AI autoformalization** pipelines in both interface layer and success metric: autoformalization systems optimize for closing formal goals in native Lean or Rocq tactics, whereas Waterproof keeps a controlled natural language layer and restricts the LLM to a scaffold that leaves proof construction to the human student.

That architectural divide shapes what teams should borrow from each system. Large-scale pipelines such as [DeepMind's Formal Papers architecture](/tutorials/deepmind-formal-papers/) or kernel-checked workflows like the [Claude-assisted Lean proof verification setup](/tutorials/riemann-hypothesis-lean-proof/) succeed whenever the proof assistant accepts a complete formal script. In undergraduate mathematics courses, letting an **autoformalization LLM** finish the proof undermines skill transfer to paper exams.

| Dimension | Waterproof + River (`rocq-lsp` / Pétanque) | Verbose Lean | Lean Copilot / LLMSTEP | Research AI autoformalization (e.g., AlphaProof-class) |
|---|---|---|---|---|
| **Primary goal** | Teach pen-and-paper proof structure with verified hints | Teach math proofs in Lean using controlled natural language | Accelerate formalization by suggesting native Lean tactics | Autonomously translate and prove theorems in formal kernels |
| **Proof language** | Controlled natural language over Rocq (or Lean) | Controlled natural language over Lean | Native Lean tactic language | Native Lean / Rocq / Isabelle tactics |
| **Role of LLM** | Socratic tutor, cursor syntax repair, informal→CNL translation, lecture Q&A | None built-in (deterministic CNL layer) | Tactic suggestion & premise/proof search inside editor | End-to-end search, RL, or formalization |
| **Verifier loop** | Isolated Pétanque check (≤3 retries) → Rewrite Prompt hides answer | Direct kernel checking of student script | Kernel checks suggested tactics directly for insertion | High-budget search / RL loop against kernel |
| **Key unsolved gap** | Enforcing Socratic non-disclosure & generalizing small local adapters | Rigid CNL syntax friction without LLM repair | Steep native-tactic learning curve for beginners | Compute cost & open-domain formalization coverage |

*Architectural positioning of Waterproof River against related formal-methods tools cited in [Arends et al., EPTCS 460 / arXiv:2612.41392](https://arxiv.org/abs/2612.41392), Sections 1–2.*

For engineers pairing LLMs with any strict domain-specific language—formal proof checkers, SQL dialects, or configuration compilers—Waterproof River's field notes establish four concrete rules: isolate speculative verifier checks from the user's live buffer, scope syntax diagnostics to the cursor to avoid cascading parser noise, put a score-thresholded reranker ahead of documentation retrieval before shipping a client-side vector store, and treat code verification and prose/policy compliance as two separate verification problems.

## References {#references}

1. Dick Arends, Pim Otte, Mikołaj Pujanek, and Jim Portegies. *Waterproof River: An AI Tutor for Waterproof*. In Proceedings of ThEdu'25/'26, EPTCS 460, 2026, pp. 98–118 (submitted December 24, 2026). [arXiv:2612.41392](https://arxiv.org/abs/2612.41392)
2. Waterproof Team (TU/e). *Waterproof River* (MIT-licensed VS Code Chat Participant extension, v0.1.5). [GitHub: impermeable/waterproof-river](https://github.com/impermeable/waterproof-river)
3. Waterproof Team (TU/e). *Waterproof River* & *Waterproof* Visual Studio Code Extensions. [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=waterproof-tue.waterproof-river)
4. Emilio Jesús Gallego Arias & contributors. *rocq-lsp: Visual Studio Code Extension and Language Server Protocol for Rocq* (with Pétanque integration). [GitHub: ejgallego/rocq-lsp](https://github.com/ejgallego/rocq-lsp)
5. Jelle Wemmenhove et al. *Waterproof: Educational Software for Learning How to Write Mathematical Proofs*. EPTCS 400, 2024, pp. 96–119. [DOI: 10.4204/EPTCS.400.7](https://doi.org/10.4204/EPTCS.400.7)
