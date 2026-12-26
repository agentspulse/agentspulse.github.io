---
layout: article-sky
article_variant: research-review
lang: en
title: "MemoraX AI Memory: W1 Dedicated Writer Architecture & Benchmarks"
seo_title: "MemoraX AI Memory: W1 Architecture & Benchmarks"
description: "Audit of MemoraX AI Memory (W1): five-field add-only writer schema, expand-then-compress GRPO cutting tokens 52.1%, and 8-benchmark comparisons vs Mem0."
keywords: "memorax ai memory, memorax ai, ai agent memory systems, ai agent memory test benchmark, ai agent memory system design"
tags: [agent-memory, reinforcement-learning, grpo, qwen3-5, benchmarks, agent-infrastructure]
categories: [frontier-research]
permalink: /tutorials/memorax-ai-memory/
thumbnail: "/images/memorax-ai-memory/cover.png"
og_image: "/images/memorax-ai-memory/cover.png"
date: 2026-12-26
last_modified_at: 2026-12-26
author_name: "AgentsPulse Editorial Team"
cover_alt: "Storage-versus-QA trajectory plot for MemoraX W1 showing Quality RL expanding from 32.2% to 100% storage (92.49 QA) and Efficiency RL compressing back to 47.9% storage at 89.36 QA"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Agent memory architecture & benchmark audit"
research_scope: "MemoraX AI technical report arXiv:2612.37536v1 (28 pages, December 22, 2026) · Official platform memoraxai.com · Cross-system evaluation across MemoraX-MemBench and 8 public benchmarks"
scope_note: "Audited December 26, 2026 directly against the 28-page MemoraX-Text-Writer-1.0 (MemoraX W1) technical report. All scores are reported by the MemoraX AI team under a fixed EvalFramework pipeline (DeepSeek-V4.1-Flash-1017 answer model, GPT-6.1 Sol judge). Model weights and MemoryHarness Lite are not publicly released yet; no independent third-party reproduction exists as of publication."
dek: "MemoraX AI's 9B dedicated memory-writing models (MemoraX W1, built on Qwen3.5-9B) top eight public agent-memory benchmarks and private MemoraX-MemBench inside a lightweight fixed harness, while a second GRPO compression phase cuts serialized memory tokens by 52.1% at a 3.13-point offline QA cost."
key_takeaways:
  - "Pairing a dedicated 9B writer (MemoraX W1 on Qwen3.5-9B) with a fixed Add/Search harness (MemoryHarness Lite) reaches 75.54 (Quality Writer) and 71.78 (Efficient Writer) on MemoraX-MemBench, ahead of EverMemOS (64.99), Supermemory (58.31), Mem0 (57.60), and Hy-Memory-30B-A3B (53.38) under identical DeepSeek-V4.1-Flash-1017 answer and GPT-6.1 Sol judge settings."
  - "Across eight public benchmarks evaluated after model selection, Quality Writer posts the highest score on six (LoCoMo 65.65, LoCoMo-Refined 82.05, PersonaMem-32K 75.55, PersonaMem-v2-32K 62.54, ScriptMem 86.21, BEAM-1M 54.14), while Efficient Writer leads MemoryArena Travel (92.87) and Shop (65.44)."
  - "Sequential expand-then-compress GRPO outperforms both supervised fine-tuning and prompt-level conciseness: Quality RL raises internal 600-question offline QA from 76.68 to 92.49 (+15.81), and Efficiency RL then removes 52.1% of serialized tokens while retaining 89.36 QA (~0.60 QA lost per 10% storage saved)."
  - "Compression affects memory capabilities unevenly: Efficient Writer beats Quality Writer on Personalization (61.45 vs 57.57), Travel, and Shop, but drops 5.19 points on Multi-hop Reasoning, 6.85 on Temporal Sequence, and 9.62 on ScriptMem."
  - "Two deployment constraints apply immediately: the writer is strictly add-only (no deduplication, conflict resolution, or deletion against existing memories), and neither the W1 weights nor MemoryHarness Lite are open-sourced yet."
article_toc:
  - id: "memorax-ai-memory-benchmarks"
    label: "Benchmarks vs EverMemOS, Mem0 & Hy-Memory"
  - id: "ai-agent-memory-system-design"
    label: "Five-Field Schema & Add-Only Write Path"
  - id: "memorax-w1-training-architecture"
    label: "SFT & Two-Phase GRPO Architecture"
  - id: "quality-vs-efficient-writer-tradeoffs"
    label: "Quality vs Efficient Writer Trade-Offs"
  - id: "memorax-ai-memory-limits-availability"
    label: "0.8B Scaling, Unification & Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/stateful-long-horizon-agents-review/"
    title: "Stateful Long-Horizon Agents: 10 Key Papers"
    description: "Broader survey of episodic memory, working state, and retrieval patterns for long-running agents."
  - url: "/tutorials/claude-dreaming/"
    title: "Claude Dreaming: How Dreams Rewrites Agent Memory in Managed Agents"
    description: "How Anthropic approaches asynchronous memory consolidation inside hosted agent harnesses."
  - url: "/tutorials/context-compaction-security/"
    title: "Context Compaction Security: How Summaries Hijack Agent Permissions"
    description: "Security and fidelity risks when agents compress interaction history into shorter representations."
---

A 9B model trained solely to write structured records outperforms prompted frontier writers running inside complex memory operating systems across nine agent-memory evaluations. That result comes from the **MemoraX AI memory** technical report (*Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents*, arXiv:2612.37536v1), in which the MemoraX AI team (`memoraxai.com`, distinct from the unrelated `memorax.ai` project) trains **MemoraX-Text-Writer-1.0 (MemoraX W1)** on `Qwen3.5-9B` and pairs it with a minimal, fixed Add/Search harness called `MemoryHarness Lite`.

Most production [AI agent memory systems](/tutorials/stateful-long-horizon-agents-review/) lean on a general-purpose LLM behind a long extraction prompt, then try to patch extraction errors with heavier graph indices, tiered storage, or multi-step rerankers. MemoraX W1 flips that allocation of effort: holding retrieval, answering (`DeepSeek-V4.1-Flash-1017`), and judging (`GPT-6.1 Sol`) constant, two independent GRPO-trained checkpoints—**Quality Writer** and **Efficient Writer**—top private `MemoraX-MemBench` and all eight public benchmarks while exposing an explicit 52.1% token-storage lever. This audit joins the [AgentsPulse frontier research archive](/), alongside our analyses of [Claude Dreaming memory consolidation](/tutorials/claude-dreaming/) and [context compaction security](/tutorials/context-compaction-security/).

## MemoraX AI memory benchmarks vs EverMemOS, Mem0, and Hy-Memory {#memorax-ai-memory-benchmarks}

Across all eight public benchmarks evaluated after model freeze under `EvalFramework`, a `MemorySystem` built on **MemoraX AI memory** (`MemoryHarness Lite` + W1) posts the top score in every task: **Quality Writer** wins six suites (leading second-place `EverMemOS` by +2.01 on LoCoMo through +7.44 on ScriptMem), while **Efficient Writer** wins MemoryArena `Travel` (92.87) and `Shop` (65.44).

All scores below are reported by the MemoraX AI team using fixed downstream models (`DeepSeek-V4.1-Flash-1017` to generate answers from retrieved evidence and `GPT-6.1 Sol` to grade). External systems ran their officially recommended retrieval and writing paths: `EverMemOS`, `Mem0`, and `OpenBear AI` used open-source deployments configured with `DeepSeek-V4.1-Flash-1017` as writer; `Hy-Memory` used its open-source `Hy-Memory-30B-A3B` writer; and `MemOS` and `Supermemory` ran through their hosted APIs. Because each benchmark defines a distinct primary metric, scores are comparable only within each column.

<img src="/images/memorax-ai-memory/public-benchmarks.png" alt="Grouped bar charts comparing MemoraX W1 Quality Writer, Efficient Writer, SFT Model, Qwen3.5-9B Base, Hy-Memory, MemOS, EverMemOS, Supermemory, Mem0, and OpenBear AI across eight public benchmarks" width="1406" height="1974" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*End-to-end scores across eight public benchmarks under EvalFramework with DeepSeek-V4.1-Flash-1017 as answer model and GPT-6.1 Sol as judge. Source: MemoraX AI Team, arXiv:2612.37536v1 (Figure 1).*

| System (Writer / Deployment) | LoCoMo (1,986 Q · F1/Bin) | LoCoMo-Refined (1,382 Q · Judge) | PersonaMem-32K (589 Q · EM) | PersonaMem-v2-32K (5,000 Q · EM) | Travel (270 tasks · sPS) | Shop (150 tasks · PS) | ScriptMem (457 Q · EM) | BEAM-1M (700 Q · Nugget) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **MemoraX W1 (Quality)** · 9B RL | **65.65** | **82.05** | **75.55** | **62.54** | 92.47 | 62.78 | **86.21** | **54.14** |
| **MemoraX W1 (Efficient)** · 9B RL | 65.54 | 80.10 | 72.50 | 61.28 | **92.87** | **65.44** | 76.59 | 51.55 |
| SFT Model · 9B SFT (same harness) | 55.31 | 64.04 | 72.50 | 56.60 | 85.93 | 60.89 | 75.71 | 51.91 |
| Qwen3.5-9B Base (same harness) | 48.05 | 43.42 | 66.89 | 46.86 | 81.22 | 63.33 | 72.21 | 51.82 |
| EverMemOS (`DeepSeek-V4.1-Flash-1017`) | 63.64 | 77.21 | 74.02 | 60.84 | 89.97 | 64.89 | 78.77 | 49.63 |
| Mem0 (`DeepSeek-V4.1-Flash-1017`) | 63.41 | 70.62 | 72.67 | 53.62 | 45.50 | 45.44 | 67.61 | 47.88 |
| Supermemory (Hosted API) | 59.78 | 66.35 | 70.12 | 56.72 | 70.90 | 57.67 | 68.71 | 40.38 |
| Hy-Memory (`Hy-Memory-30B-A3B`) | 56.35 | 58.10 | 64.69 | 41.68 | 72.91 | 59.22 | 63.02 | 45.21 |
| MemOS (Hosted API) | 47.16 | 38.28 | 61.80 | 46.10 | 31.24 | 50.11 | 55.36 | 43.45 |
| OpenBear AI (`DeepSeek-V4.1-Flash-1017`) | 37.44 | 26.99 | 59.59 | 41.22 | 64.38 | 58.11 | 40.04 | 27.14 |

Three details in the public numbers matter when reading the table critically. First, on **LoCoMo-Refined**—which audits questions and enforces stricter temporal and evidence constraints than original LoCoMo—the gap from untrained `Qwen3.5-9B` (43.42) to `SFT` (64.04) to `Quality Writer` (82.05) totals **+38.63 points**, showing that RL contributes +18.01 points on top of supervised fine-tuning. Second, on **BEAM-1M** (51.82 base vs 54.14 Quality) and **Shop** (63.33 base vs 65.44 Efficient, with Quality slightly below base at 62.78), the untrained `Qwen3.5-9B` model inside `MemoryHarness Lite` already sits near or above external baselines, leaving smaller room for writer-only gains. Third, `ScriptMem` is maintained under the `memorax-ai` GitHub organization (`github.com/memorax-ai/ScriptMem`), making the other seven suites cleaner external checks.

Before running the eight public benchmarks, the team selected checkpoints on **MemoraX-MemBench**, a private development benchmark spanning 31 sources, 7 primary capability families, and 25 subcategories modeled on the Agent Memory Leaderboard taxonomy. Because MemoraX-MemBench guided model selection, its numbers serve as development-set diagnostics rather than held-out proof, yet the capability breakdown reveals where dedicated training helps most:

| System | Overall | Fact Recall | Multi-hop | Temporal | Governance | Personalization | ICL &amp; Rules | Safety &amp; Privacy |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **MemoraX W1 (Quality)** | **75.54** | **82.81** | **77.35** | **85.38** | **72.54** | 57.57 | **36.84** | **87.22** |
| **MemoraX W1 (Efficient)** | 71.78 | 78.69 | 72.16 | 78.53 | 72.27 | **61.45** | 32.87 | 84.57 |
| EverMemOS | 64.99 | 73.66 | 69.21 | 66.58 | 67.64 | 55.34 | 19.13 | 79.97 |
| SFT Model | 63.92 | 70.09 | 67.97 | 63.50 | 67.59 | 52.35 | 24.21 | 84.11 |
| Supermemory | 58.31 | 65.79 | 59.84 | 50.73 | 66.61 | 52.74 | 24.50 | 81.81 |
| Mem0 | 57.60 | 64.77 | 56.98 | 52.73 | 68.52 | 57.82 | 15.82 | 80.09 |
| Qwen3.5-9B Base | 56.54 | 61.77 | 58.94 | 57.33 | 57.68 | 41.10 | 22.27 | 81.41 |
| Hy-Memory (`30B-A3B`) | 53.38 | 59.09 | 54.53 | 50.68 | 59.38 | 44.02 | 18.60 | 77.39 |
| MemOS | 41.39 | 46.14 | 39.76 | 34.12 | 37.67 | 39.95 | 15.32 | 84.82 |
| OpenBear AI | 37.55 | 28.16 | 35.01 | 32.79 | 50.14 | 39.57 | 15.01 | 80.59 |

On the same `MemoryHarness Lite` pipeline, SFT alone lands at **63.92**—still 1.07 points behind `EverMemOS` (64.99). Quality RL adds +11.62 overall points, led by **+28.05** over base in Temporal Sequence (57.33 → 85.38), **+21.04** in Fact Recall, **+18.41** in Multi-hop Reasoning, and **+14.57** in In-Context Learning &amp; Rules (where SFT added only +1.94 points over base).

<p><strong>Multi-model evaluation stack.</strong> Replicating a controlled memory benchmark like EvalFramework requires routing answer generation and rubric grading across separate providers (for example, pairing DeepSeek V4 Flash models with GPT-6.1 Sol judges); teams running cross-provider evals under one API key can route through a unified gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=memorax-ai-memory" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> as an option.</p>
<p><small>Disclosure: this page contains an affiliate link. If you sign up through it, we may earn a commission at no extra cost to you.</small></p>

## AI agent memory system design: five-field schema and add-only write path {#ai-agent-memory-system-design}

The **AI agent memory system design** behind MemoraX W1 decouples memory writing from storage lifecycle management: the model outputs structured five-field records (`bucket_type`, `subject_key`, `predicate_key`, `text`, `source_ids`) under a strict add-only protocol and never queries existing memories during automatic writes.

Every extracted record follows the same five-field contract across SFT, RL, and inference so schema mismatches never appear between training and deployment:

| Field | Responsibility | Illustrative Example (Appendix A.1) |
|---|---|---|
| `bucket_type` | Semantic storage category (`evidence`, `timeline`, etc.) | `evidence` |
| `subject_key` | Entity or task identifier preventing cross-entity misattribution | `task:project_timeline_reminder` |
| `predicate_key` | Structured relation for preferences, goals, plans, or states | `task.goal` |
| `text` | Self-contained factual statement preserving qualifiers, timestamps, and state | `"The user requested a reminder to send the revised project timeline to the design team at 9:30 AM on June 18, 2026."` |
| `source_ids` | Message IDs binding the memory back to raw source evidence | `["m1"]` |

Preserving qualifiers such as `"revised"` and exact timestamps inside `text` alongside explicit `source_ids` directly targets the two failure modes that hurt free-form summaries: dropped constraints and unverifiable claims. Because `MemoryHarness Lite` stores `source_ids` atomically alongside vector indices, downstream retrieval can return memories in original source order with provenance intact—a critical guardrail compared with lossy summaries that can silently alter instructions, as seen in [context compaction security failures](/tutorials/context-compaction-security/).

Equally deliberate is what the writer refuses to do. Each write call receives only `history_turns` (optional preceding messages used solely for coreference resolution and interpreting confirmations or corrections) and `current_turn` (the sole permitted source of new facts). Facts that appear only in `history_turns` without being reaffirmed or updated in `current_turn` are omitted; explicit corrections emit a new incremental record rather than editing an old one; and turns without durable facts emit an empty list. This mirrors the ADD-only automatic write path in Mem0 V3, while pushing deduplication, conflict resolution, versioning, and deletion to higher-level storage components outside the writer.

Inside `MemoryHarness Lite`, the rest of the runtime stays intentionally thin—a design philosophy consistent with [minimal production agent harnesses](/tutorials/agent-framework-harness-runtime-production/) and [unhobbling agent harnesses](/tutorials/unhobbling-agent-harnesses/):

1. **Add**: A unified tokenizer segments incoming dialogue or documents under a fixed token budget, assigns message IDs, builds history-aware windows, runs the writer, validates schema and `source_ids`, and commits structured records, vector indices, and provenance links atomically.
2. **Search**: Exact vector search fetches candidate structured memories and their provenance, applies deduplication and coverage filtering, and returns ordered evidence to the answer model.

Keeping Add and Search fixed across `Qwen3.5-9B Base`, `SFT`, `Quality Writer`, and `Efficient Writer` isolates the +19.00-point jump on MemoraX-MemBench directly to writer training rather than retrieval engineering.

## MemoraX W1 training architecture: SFT and two-phase GRPO {#memorax-w1-training-architecture}

**MemoraX AI** trains W1 in two stages on `Qwen3.5-9B`: full-parameter 32K supervised fine-tuning establishes five-field formatting and abstention, followed by two sequential **Group Relative Policy Optimization (GRPO)** phases that reuse one composite reward—downstream QA accuracy plus a relative output-length penalty—with different penalty weights.

<img src="/images/memorax-ai-memory/training-pipeline.png" alt="Two-stage training and fixed-pipeline evaluation architecture of MemoraX W1: full-parameter 32K SFT on Qwen3.5-9B followed by sequential Quality RL and Efficient RL using GRPO under frozen EvalFramework" width="1590" height="786" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Two-stage SFT and sequential GRPO training pipeline with frozen Retriever, Answer, and Judge components inside EvalFramework. Source: MemoraX AI Team, arXiv:2612.37536v1 (Figure 3).*

In **Stage 1 (SFT)**, the team assembles a multi-route corpus across finance, healthcare, companion dialogues, office tasks, and fiction—covering multi-turn chats, task logs, domain documents, and narratives. Source-specific adapters standardize records into ordered sequences, screen for long-term memory relevance, and slice them into history-aware windows paired with five-field targets (including empty targets for abstention). Automated checks and sampled audits verify schema consistency, evidence validity, factual accuracy, and redundancy. Full-parameter cross-entropy training optimizes only response tokens; crucially, the team selects the SFT checkpoint via downstream `EvalFramework` validation rather than validation loss alone.

In **Stage 2 (RL)**, imitation alone cannot teach a writer which qualifiers are load-bearing for downstream answers or how tightly it can compress without losing facts. Each RL step feeds the writer a single non-repeating source chunk (`history_turns` empty) while hiding chunk-level QA pairs and rubrics inside the frozen scorer.

<img src="/images/memorax-ai-memory/rl-reward-pipeline.png" alt="Offline QA verification gates (W1 Key Details, W2 Attribution, W3 State/Time, and Omission Checks) feeding online GRPO rollout scoring with frozen DeepSeek-V4.1-Flash-1017 answer model and GPT-6.1 Sol judge" width="1595" height="659" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Offline evidence-anchored QA verification gates and online GRPO group rollout scoring pipeline. Source: MemoraX AI Team, arXiv:2612.37536v1 (Figure 4).*

The offline QA pipeline checks four failure modes before any question enters RL training:

- **W1 (Critical details)**: whether numeric values and qualifiers survive extraction.
- **W2 (Attribution)**: whether facts stay bound to the correct entity, event, or source.
- **W3 (Temporal &amp; state updates)**: whether superseded states stay separated from current ones.
- **Omission checks**: when instructions tell the writer to ignore specific information, paired checks verify the answer model recovers the fact if present and abstains when removed.

Two verification gates prune noisy reward signals offline: any retention question that receives non-zero credit when the answer model is given an **empty memory** is discarded (eliminating general-knowledge shortcuts), and every surviving question is checked directly against the raw source chunk for answerability. During online rollouts, the writer samples multiple candidate memory sets per chunk; candidates must pass schema and `source_ids` validation (>99% format validity across standard RL checkpoints) before the frozen `DeepSeek-V4.1-Flash-1017` answer model (whose 1017 vs 1214 behavior we examined in our [DeepSeek V4.1 Flash benchmark audit](/tutorials/deepseek-v4-1-flash-1214-benchmarks/)) responds using only the candidate memories and the frozen `GPT-6.1 Sol` judge assigns rubric scores in `[0, 1]`. Following `Hy-Memory`, the length penalty scales relative to each source chunk rather than a fixed token cap, and group-normalized rewards drive clipped full-LM GRPO updates with a small KL penalty toward each phase's frozen initial reference policy.

## Quality Writer vs Efficient Writer: 52.1% token reduction trade-offs {#quality-vs-efficient-writer-tradeoffs}

Continuing RL from Quality Writer under a stronger length penalty cuts total serialized memory tokens by **52.1%** (to 47.9% of Quality Writer's volume) while dropping three-set offline QA by **3.13 points** (from 92.49 to 89.36), beating both SFT (+12.68 QA) and early Quality RL checkpoints at the same storage budget.

Two empirical results justify running two sequential RL phases over stopping Quality RL early or prompting Quality Writer to be brief. First, appending a conciseness instruction to Quality Writer without further training barely reduces output length on the team's diagnostic split (Section 7.2). Second, plotting every evaluated RL checkpoint across three disjoint 200-question internal monitoring sets (298 chunks, 600 questions total; zero overlap with RL training chunks) reveals a clear path-dependence gap: expanding detail first under a relaxed length penalty (Phase 1, quadratic log-storage fit `R² = 0.992`) and compressing back under a stricter penalty (Phase 2, linear log-storage fit `R² = 0.907`) traces a higher QA frontier than stopping near 48% storage on the way up (shown in the cover chart above and the phase curves below).

<img src="/images/memorax-ai-memory/rl-dynamics.png" alt="Two-panel plot of MemoraX W1 sequential RL dynamics showing relative pooled storage expanding from 32.2% to 100% then compressing to 47.9% while three-set offline QA rises from 76.68 to 92.49 and holds at 89.36" width="1577" height="539" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Sequential RL dynamics across Phase 1 (Quality RL) and Phase 2 (Efficiency RL) on the three disjoint 200-question internal monitoring sets (298 chunks, 600 questions). Source: MemoraX AI Team, arXiv:2612.37536v1 (Figure 5).*

| Checkpoint | Set-A (74 chunks · QA / Rel. Len) | Set-B (74 chunks · QA / Rel. Len) | Set-C (150 chunks · QA / Rel. Len) | Avg Offline QA | Pooled Rel. Storage (Δ) |
|---|---:|---:|---:|---:|---:|
| SFT Model | 74.67 / 32.3% | 80.71 / 32.1% | 74.67 / 32.1% | 76.68 | 32.2% (−67.8%) |
| **Quality Writer (RL)** | **91.37** / 100.0% | **94.78** / 100.0% | **91.31** / 100.0% | **92.49** | 100.0% (baseline) |
| **Efficient Writer (RL)** | 89.01 / 49.3% | 89.43 / 44.7% | 89.64 / 49.0% | 89.36 (−3.13) | **47.9% (−52.1%)** |

Across the internal monitoring sets, Efficiency RL averages roughly **0.60 QA points lost per 10 percentage points of Quality Writer storage saved**. End-to-end benchmarks show that this cost is sharply uneven across workloads, giving builders a concrete routing rule:

- **Prefer Efficient Writer for preference-heavy and action-constraint tasks**: On `MemoraX-MemBench`, Efficient Writer beats Quality Writer in **Personalization** (61.45 vs 57.57, +3.88) and matches it in **Governance** (72.27 vs 72.54). On public MemoryArena agent tasks, Efficient Writer edges Quality Writer on **Travel** (92.87 vs 92.47) and leads by +2.66 on **Shop** (65.44 vs 62.78), suggesting tighter memory banks reduce retrieval noise when tracking user preferences and task constraints.
- **Prefer Quality Writer for relational, temporal, and narrative recall**: Compression hits **ScriptMem** hardest (−9.62 points, 86.21 → 76.59), followed by **Temporal Sequence** (−6.85, 85.38 → 78.53) and **Multi-hop Reasoning** (−5.19, 77.35 → 72.16). On `ScriptMem`, the SFT checkpoint (75.71) sits only 0.88 points behind Efficient Writer, indicating that relational and chronological links are the first details pruned when length pressure rises.

## AI agent memory test benchmark limits, 0.8B edge scaling, and availability {#memorax-ai-memory-limits-availability}

While the **AI agent memory test benchmark** numbers favor MemoraX W1 under `EvalFramework`, engineering teams evaluating adoption face two immediate operational constraints: model weights and `MemoryHarness Lite` are not yet publicly released, and the add-only write contract still requires external deduplication, conflict resolution, and deletion layers in production.

Three further findings and boundaries from Sections 6.3–8 and Resource Availability shape how to read the report:

- **0.8B on-device writer scaling**: In preliminary `MemoraX-MemBench` experiments using the same data and training pipeline, a **0.8B** dedicated writer gains **+22.87 points** over its own base model and reaches roughly **90.4%** of the 9B Quality Writer's overall score with less than one-tenth the parameters. The report does not disclose the 0.8B base model name or absolute score, but the ratio points toward local smartphone/desktop memory extraction paired with cloud reasoning.
- **Single-model Quality/Efficient unification (offline research only)**: Running two separate 9B checkpoints doubles serving memory and complicates mixed-traffic routing. In a separate offline single-chunk study (Section 7, greedy decoding, not yet run through Section 6 end-to-end benchmarks), the team uses **directional DPO** to separate mode prompts followed by **dual-teacher offline distillation** from frozen Quality and Efficient teachers. On the held-out split, one dense model switches modes via system prompt alone, stays within **2%** of each teacher's length, produces strictly shorter Efficient outputs on **98.0%** of valid chunks, keeps Quality QA close to the Quality teacher, and exceeds the Efficient teacher on Efficient QA.
- **Evaluation scope and lifecycle boundaries**: Every cross-system score depends on the fixed `DeepSeek-V4.1-Flash-1017` answer model and `GPT-6.1 Sol` judge; swapping retrieval strategies, answer models, or judges can shift relative gaps. Likewise, add-only writing keeps extraction clean and auditable, yet long-lived production assistants still need upper-layer governance to merge duplicates, resolve contradictory facts, and honor user deletion requests.
- **Current access and name disambiguation**: Neither the W1 weights nor `MemoryHarness Lite` ship with arXiv:2612.37536v1. MemoraX AI (`https://www.memoraxai.com/`, `github.com/memorax-ai`, `huggingface.co/memoraxai`) states that W1 models will arrive in a future update to the MemoraX online platform, while teams wishing to benchmark W1 immediately can email the authors (`liujinyi@memoraxai.com` or `youheng@memoraxai.com`) to request free API credits on an evaluation server wired to `MemoryHarness Lite`. Verify the domain before signing up: `memorax.ai` (`MemoraXLabs/MemoraX`) is a separate project unaffiliated with this paper.

For teams building long-horizon agents today, the directly reusable engineering takeaway requires zero access to MemoraX's weights: structure extraction around a strict schema with mandatory `source_ids` provenance, keep automatic writes add-only with explicit abstention on low-value turns, and—when fine-tuning a small writer—optimize recall first before introducing a chunk-relative length penalty.

## References {#references}

1. Heng You, Jinyi Liu, Haoran Li, et al. (MemoraX AI Team), *Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents (MemoraX-Text-Writer-1.0 / MemoraX W1)*, arXiv:2612.37536v1, December 22, 2026: [https://arxiv.org/abs/2612.37536](https://arxiv.org/abs/2612.37536)
2. MemoraX AI Official Platform (`memoraxai.com`), December 2026: [https://www.memoraxai.com/](https://www.memoraxai.com/)
3. MemoraX AI Official GitHub Organization (`memorax-ai`, including ScriptMem & MemoraX Code): [https://github.com/memorax-ai](https://github.com/memorax-ai)
4. T. Fei et al., *Hy-Memory-30B-A3B: Attributed Reinforcement Learning for Long-Term Memory Writing*, arXiv:2610.22196, 2026: [https://arxiv.org/abs/2610.22196](https://arxiv.org/abs/2610.22196)
5. Z. He et al., *MemoryArena: Benchmarking Agent Memory in Interdependent Multi-Session Agentic Tasks*, arXiv:2602.16313, 2026: [https://arxiv.org/abs/2602.16313](https://arxiv.org/abs/2602.16313)

