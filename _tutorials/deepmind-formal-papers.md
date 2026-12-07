---
layout: article-sky
article_variant: research-review
lang: en
title: "DeepMind Formal Papers Architecture: PaperLib, Megatheorems, and Verification Limits"
seo_title: "DeepMind Formal Papers: Architecture, Megatheorems & Limits"
description: "Audit of DeepMind Formal Papers in Lean 4: PaperLib's 4-layer stack, 17,899 remark flags vs 1,109 refutations, megatheorem axioms, and sparse-checkout steps."
keywords: "deepmind formal papers, google deepmind formal papers, lean 4 formalization, theorem proving in lean 4, paperlib, megatheorem"
tags: [google-deepmind, lean, formal-verification, ai-for-math, gemini-4]
categories: [frontier-research]
permalink: /tutorials/deepmind-formal-papers/
thumbnail: "/images/deepmind-formal-papers/cover.jpg"
og_image: "/images/deepmind-formal-papers/cover.jpg"
date: 2026-12-07
last_modified_at: 2026-12-07
author_name: "AgentsPulse Editorial Team"
cover_alt: "Google DeepMind Formal Papers Lean 4 Formalization Atlas homepage displaying the Experimental AI-Generated Corpus Expect Mistakes notice banner and a catalog of 24,205 papers"
cover_width: 1400
cover_height: 623
zoomable_images: true
review_eyebrow: "Architecture & verification audit"
research_scope: "google-deepmind/formal-papers (README, AGENTS.md, CONTRIBUTING.md, lakefile.toml, PaperLib/Meta/Megatheorem.lean, scripts/Axioms.lean) · Live GitHub API inventory of all 42 formal-papers-* period shards (Dec 7, 2026 UTC) · Formal Papers Atlas static JSON catalog (24,205 papers, built Dec 6, 2026 09:29 UTC) · Spot checks of arXiv:2407.14091, arXiv:2312.17095, arXiv:2203.09361, arXiv:2605.23805, and arXiv:2305.06423 · i10X Dec 5 full-clone audit · Academia Stack Exchange & GitHub Issue #21"
scope_note: "We audited the repository source, kernel axiom checker, Atlas catalog JSON shards, live GitHub repository counts, and five individual formalized papers directly. We did not locally run lake build across the 25,000-paper corpus."
dek: "Google DeepMind published Formal Papers on GitHub between December 2 and 4, 2026: 42 period-sharded Lean 4 repositories backed by an 84,032-module shared library called PaperLib. Viral posts framed the drop as an AI audit catching errors across centuries of math. The repository code and Atlas catalog data show a sharper engineering design—and a clear boundary on what Lean checking actually establishes."
key_takeaways:
  - "Public counts differ because Copybara imports are still adding and pruning entries: i10X counted 27,939 works on Dec 5, the official Atlas indexed 24,205 allowlisted works on Dec 6, and our Dec 7 GitHub API sweep found 25,031 work directories across all 42 non-empty period shards."
  - "The Atlas flags 17,899 of 24,205 papers (73.9%) under tier_disproof_count, which labels general statement differences and omitted hypotheses; only ~1,109 papers (4.0% in i10X's Dec 5 scan) carry a Refuted Key Results section, and every entry is marked agent-reviewed with authors not-contacted."
  - "PaperLib isolates unproved literature prerequisites as monomorphic private kernel axioms (thm.megatheoremAx) audited by lake exe axioms; 3,579 megatheorems are registered, yet only 82 of 24,205 Atlas papers transitively depend on one."
  - "Every work is a standalone Lean 4 v4.36.0 Lake package with no root lakefile.toml, so engineers can sparse-checkout a single paper, fetch prebuilt caches, and run lake exe axioms locally without cloning 80 million lines of PaperLib."
article_toc:
  - id: "deepmind-formal-papers-architecture-four-layer-stack"
    label: "4-Layer Architecture"
  - id: "deepmind-formal-papers-counts-and-coverage"
    label: "Reconciling the Counts"
  - id: "deepmind-formal-papers-disproofs-vs-formalization-remarks"
    label: "17,899 Remarks vs 1,109 Refutations"
  - id: "paperlib-megatheorems-and-lean-4-axiom-audit"
    label: "Megatheorems & Axiom Gate"
  - id: "how-to-sparse-checkout-and-verify-deepmind-formal-papers"
    label: "Local Verification Guide"
  - id: "deepmind-formal-papers-vs-single-theorem-ai-proofs"
    label: "Corpus vs Single Proofs"
  - id: "academic-norms-and-provenance-limits"
    label: "Norms & Provenance"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/riemann-hypothesis-lean-proof/"
    title: "Riemann Hypothesis Lean Proof: How the Claude-Assisted Proof Was Checked"
    description: "The four-part Lean verification checklist applied to a single 17-million-line frontier proof."
  - url: "/tutorials/exponential-time-hypothesis-ai/"
    title: "Exponential Time Hypothesis Refuted by AI"
    description: "How Lean checks and human review interact when AI models claim major theoretical results."
  - url: "/tutorials/gemini-4-models/"
    title: "Gemini 4 Models Compared: Argon, Carbon, Neon and Hydrogen"
    description: "Overview of the Gemini 4 model family named across Formal Papers automation metadata."
---

Google DeepMind quietly published **DeepMind Formal Papers** on GitHub between December 2 and 4, 2026, releasing 42 period-sharded Lean 4 repositories, an 84,032-module shared library (`PaperLib`), and a live Formal Papers Atlas web index with no accompanying blog post or technical paper. Social posts quickly cast the release as an AI audit catching errors across centuries of published math. Reading the kernel code, the Atlas JSON catalog shards, and live repository commits separates fact from hype: every proof compiles under Lean 4 `v4.36.0` with zero `sorry` placeholders, yet human mathematicians have reviewed none of the statements, the viral "17,899 disproofs" count comes from an internal Atlas tier that mostly tracks omitted standing hypotheses, and the lasting engineering contribution sits in `PaperLib`'s sharded architecture and kernel-verified `megatheorem` gate.

## DeepMind Formal Papers Architecture: The 4-Layer Lean 4 Stack {#deepmind-formal-papers-architecture-four-layer-stack}

DeepMind Formal Papers uses a four-layer Lean 4 `v4.36.0` stack that separates 25,031 standalone paper packages from one shared textbook library (`PaperLib`) and four upstream proof libraries, all gated by a custom kernel axiom checker.

<img src="/images/deepmind-formal-papers/formal-papers-architecture.webp" alt="Four-layer architecture diagram of Google DeepMind Formal Papers: L4 holds 42 period-sharded repos with 25,031 standalone Lake packages, L3 holds the shared PaperLib library of 84,032 modules and 3,579 megatheorems behind a two-form airgap, L2 holds upstream Mathlib, TauCeti, cslib, and cslib-frontier, and L1 enforces Lean 4 v4.36.0 kernel and lake exe axioms checks" width="1600" height="994" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*The four-layer dependency and verification stack of DeepMind Formal Papers and PaperLib. Based on `google-deepmind/formal-papers` README, `lakefile.toml`, `PaperLib/Meta/Megatheorem.lean`, and Atlas metadata (Dec 6–7, 2026). Diagram: AgentsPulse.*

Every repository in the 43-repo collection uses Apache-2.0. The layout is split so autonomous agents and external contributors can formalize thousands of works in parallel without central merge contention:

- **Layer 4 — 42 period-sharded paper repositories (`formal-papers-pre1500` through `formal-papers-2026`):** Each period repository has **no root `lakefile.toml`**. Every work lives in its own standalone Lake package (for example, `arxiv/2407.14091/` in `formal-papers-2024`, or `bce300/books/euclid-elements-ix-20/` in `formal-papers-pre1500`) with its own `lakefile.toml`, `formalization.yaml` (v0.4), `README.md`, and Lean files under `Papers/<mod_id>/`. Each package pins a revision of `PaperLib`.
- **Layer 3 — `PaperLib` (`google-deepmind/formal-papers`):** One Lake package holding 84,032 modules across 30 subject areas (79,911,532 lines of Lean code in the December 6 Atlas build) and 83,985 companion bibliographic annotation files (`annotations/PaperLib/**/*.jsonl`) linking declarations to 48,474 resolved mathematical works. The root `PaperLib.lean` file stays intentionally empty (`globs = ["PaperLib.*"]` in `lakefile.toml`) so parallel agents never contend on a central import index.
- **Layer 2 — Four upstream Lean 4 libraries:** `lakefile.toml` pins `Mathlib` (`v4.36.0`, 8,712 modules), `TauCeti` (`v4.36.0`, 33,900 modules), `cslib` (`v4.36.0`, 306 modules), and `cslib-frontier` (`release-v4.36.0`). DeepMind plans to retire modules from `PaperLib` as upstream libraries expand to cover them.
- **Layer 1 — Lean 4 `v4.36.0` kernel and Lake verification executables:** Root and paper-level `lakefile.toml` files enforce `warn.sorry = true`, `warningAsError = true`, `autoImplicit = false`, and `style.longFile = 1500`, paired with custom Lake executables: `lake exe axioms`, `lake exe runLinter`, `lake exe module-system`, `lake exe kernel-check`, and `lake exe cache get`.

### How the two-form airgap protects PaperLib

To prevent paper-specific proof glue from polluting the shared library, `AGENTS.md` enforces a "two-form airgap" between `Papers/<mod_id>/` and `PaperLib/`. Any request or contribution targeting `PaperLib/` may pass only (1) a well-known theorem or construction name with an optional published citation, or (2) a standalone textbook-general mathematical description. Source paper manuscripts (staged locally in gitignored `.source/`), paper slugs, call-site Lean snippets, and proof-specific constants stay inside `Papers/<mod_id>/`. Raw `axiom` declarations and workflow scaffolding filenames (`Skeleton.lean`, `*Witness`, `subgoal_*`) are also banned from `PaperLib/`.

## DeepMind Formal Papers Counts: Why 27,939, 24,205, and 25,031 All Appear Online {#deepmind-formal-papers-counts-and-coverage}

The conflicting paper counts circulating online come from three valid snapshots of a live Copybara-synced corpus: i10X counted 27,939 works on December 5, the official Formal Papers Atlas indexed 24,205 allowlisted works on December 6, and our live GitHub API sweep on December 7 found 25,031 work directories across all 42 period shards.

| Snapshot source | Date (UTC) | Works counted | Non-empty shards | Scope & explanation |
|---|---|---|---|---|
| i10X full-clone audit | Dec 5, 2026 | 27,939 | 23 of 42 | Cloned all 42 repos before late-Dec 5/6 Copybara pruning and historical backfills; 237,968 Lean files; pre-1500 through 2003 were still empty |
| Formal Papers Atlas (`overview.json`) | Dec 6, 2026 09:29 | 24,205 | 23 of 42 | Official GitHub Pages static index (`release_mode: allowlist`); 180,998,880 paper LOC + 79,911,532 PaperLib LOC; 12,489,984 declarations |
| AgentsPulse GitHub API sweep | Dec 7, 2026 | 25,031 | 42 of 42 | Live count of all `arxiv`, `journals`, `books`, and `other` work directories across all 42 repos (24,876 arXiv, 112 other, 40 journals, 3 books) |

Two mechanics explain the movement between December 5 and December 7. First, DeepMind's Copybara sync is actively adding and pruning works—commit `8cd73ce` on `formal-papers-2026` (December 6, 18:36 UTC) added 2,037,786 lines and deleted 78,507 lines in one import. Second, historical period repositories that stood empty on December 5 received seed formalizations over the weekend: all 42 shards were non-empty on December 7, including Euclid's *Elements*, Book IX, Proposition 20 (`bce300/books/euclid-elements-ix-20`) in `formal-papers-pre1500`.

Licensing rules keep the corpus concentrated in recent open-access preprints. Under `CONTRIBUTING.md`, Google DeepMind formalizes only permissively licensed works (`CC BY`, `CC0`, `MIT`, `Apache-2.0`, `BSD`, or public domain), excluding third-party `arXiv-1.0`, `CC BY-NC`, `CC BY-ND`, `CC BY-SA`, and copyleft licenses, and commits no raw PDFs or TeX sources. Across our December 7 inventory of 25,031 works, 22,776 (91.0%) sit in the six repositories covering 2021 through 2026—with `formal-papers-2026` alone holding 4,913 works—while the 19 repositories from `pre1500` through 2003 hold 30 works combined.

## DeepMind Formal Papers Disproofs vs Formalization Remarks: What 17,899 and 1,109 Actually Mean {#deepmind-formal-papers-disproofs-vs-formalization-remarks}

The widely quoted "17,899" figure is the Atlas internal counter (`tier_disproof_count`) for any paper carrying statement-difference remarks, whereas only ~1,109 papers (4.0% in i10X's December 5 full scan) contain an explicit `Refuted Key Results` section.

Downloading all 16 static catalog shards (`c_0.json` through `c_15.json`) from the Formal Papers Atlas (24,205 papers total) and checking `app.js` shows how each internal `axiom_tier` maps to the public interface:

| Atlas `axiom_tier` | Count (of 24,205) | Share | How Atlas UI labels it | What it actually covers |
|---|---|---|---|---|
| `standard` | 5,053 | 20.9% | Standard Lean Axioms Only | Compiles with no formalization remarks and no megatheorems |
| `megatheorems` | 19 | 0.1% | Uses Cited Megatheorems | Uses PaperLib megatheorems with no remarks (82 papers total use megatheorems across all tiers) |
| `erratum` | 1,234 | 5.1% | Has Formalization remarks | Minor formalization notes or clarifications |
| `disproof` | 17,899 | 73.9% | Formalization remarks (Statement Differences) | Omitted standing hypotheses, notation typos, counterexamples to unguarded statements, or explicit refutations |

<img src="/images/deepmind-formal-papers/atlas-paper-detail.jpg" alt="Formal Papers Atlas detail view for arXiv:2611.23640 showing Standard Lean Axioms Only badge alongside Formalization remarks (4), statement correspondence tab, and disclaimer banner" width="1400" height="623" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*How the Formal Papers Atlas presents a paper with statement notes (`arXiv:2611.23640`): standard Lean axioms verified, paired with a four-item Formalization remarks tab. Screenshot of `google-deepmind.github.io/formal-papers/`, Dec 7, 2026.*

Spot-checking individual repositories shows the gap between the 17,899 remark tier and the 1,109 refutation subset:

- **Omitted assumptions and local repairs (`axiom_tier: disproof`, no `Refuted Key Results`):** In `formal-papers-2023/arxiv/2312.17095` (*Topologies of open complemented subsets*, 11 remarks), the Lean formalization constructs small finite-type counterexamples (`Fin 2`, `Fin 3`, `Bool`) when symmetry, cotransitivity, or inhabitedness assumptions left implicit in prose are dropped, then proves the intended propositions once those hypotheses are stated explicitly. In `formal-papers-2022/arxiv/2203.09361` (*Expressivity of Planning with Horn Description Logic Ontologies*), the single remark adds an `Orig` guard to effect variables in Definition 5—and proves Theorems 5, 6, and Corollary 1 *unconditionally*, strengthening the preprint's conditional claims.
- **Explicit `Refuted Key Results` sections (180 in `formal-papers-2023`, 128 in `formal-papers-2026`, 1,109 across all repos in i10X's Dec 5 scan):** Here the AI claims a named theorem fails as written and supplies a compiling Lean counterexample. In `formal-papers-2023/arxiv/2305.06423` (*CSS-T Codes from Reed-Muller Codes*, `arXiv:2305.06423v2`), Lean refutes Theorem 14's displayed logical-qubit dimension formula because the text wrote the polynomial degree difference `floor((m-1)/2) - t(m) - r₂(m)` instead of the true subspace dimension `dim C₁ - dim C₂ = Σ C(m, i)`—a printed formula slip that leaves downstream examples intact. In `formal-papers-2026/arxiv/2605.23805` (*Small Circuit Classes via Discrete Differential Equations*, `arXiv:2605.23805v2`), Lean refutes three Section 4.3 claims (`completeness`, `precompleteness`, `p-LIND*`) by proving the printed `n-PIND` rule collapses `TAC⁰[n]` to `TAC⁰`, while confirming the Section 4.2 `TACn⁰` system in full.

Even inside that 4% `Refuted Key Results` subset, a compiling Lean disproof proves only that the AI's formal statement is false under Lean's logic. DeepMind's `README.md` opens with an **Expect Mistakes** warning: definitions and theorem statements were generated autonomously by AI (named as Gemini 4 in 27,286 of i10X's 27,939 metadata records; see our [Gemini 4 models breakdown](/tutorials/gemini-4-models/) and [Gemini 4 Neon benchmarks](/tutorials/gemini-4-neon-benchmarks/)) and can misstate, oversimplify, or formalize an outdated preprint version. In i10X's check of the 1,109 flagged papers, roughly a quarter of checkable entries already had newer arXiv versions. Every entry in the initial dump carries `review.status: agent-reviewed` and `author_endorsement: not-contacted`.

## PaperLib Megatheorems and the Lean 4 Axiom Audit Gate {#paperlib-megatheorems-and-lean-4-axiom-audit}

PaperLib handles deep external theorems absent from Mathlib through a custom `megatheorem` command in `PaperLib/Meta/Megatheorem.lean`, paired with a zero-I/O kernel auditor in `scripts/Axioms.lean` that blocks silent axiom leakage.

<img src="/images/deepmind-formal-papers/atlas-megatheorems.jpg" alt="Formal Papers Atlas Allowlisted Literature Megatheorems page displaying IsWagnerPlanar.colorable_four (Four Color Theorem) used by 25 papers and 8 modules with full journal citations and Prove and Upstream button" width="1400" height="623" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*The Megatheorems Ledger in the Formal Papers Atlas, showing the Four Color Theorem (`IsWagnerPlanar.colorable_four`) as the most-cited pillar across 25 papers and 8 PaperLib modules. Screenshot of `google-deepmind.github.io/formal-papers/#/megatheorems`, Dec 7, 2026.*

Inspecting `PaperLib/Meta/Megatheorem.lean` and `scripts/Axioms.lean` shows five concrete guardrails built into the Lean 4 formalization toolchain:

1. **Monomorphic private kernel axioms:** Writing `megatheorem foo <sig>` elaborates a monomorphic `private axiom foo.megatheoremAx <sig>` capturing exact section variables, universe levels, and binders, paired with a `@[megatheorem] theorem foo <sig>` whose proof term is that constant. The metaprogram enforces `isProp` on the target type so a megatheorem cannot introduce data or a polymorphic `∀ P : Prop, P` escape hatch.
2. **Strict namespace confinement:** `Megatheorem.lean` throws an elaboration error if `megatheorem` is invoked inside `Papers.*`, root `PaperLib`, or `PaperLib.Meta.*`. Individual papers can depend on `PaperLib` megatheorems, never declare their own.
3. **No `@[simp]` contagion:** Applying `@[simp]` to a `megatheorem` is rejected at elaboration time so `simp` tactics cannot silently pull an unproved literature axiom into unrelated proofs.
4. **Transitive corollary tagging:** Any `PaperLib` theorem or instance that transitively depends on a `megatheorem` must carry `@[megatheorem_corollary]`. Once someone replaces the private axiom with a formal proof, downstream theorems automatically drop the dependency.
5. **Pure kernel verification via `lake exe axioms`:** `scripts/Axioms.lean` inspects the compiled `.olean` environment directly—with no external JSON allowlist I/O—and permits only the three standard Lean axioms (`propext`, `Classical.choice`, `Quot.sound`) plus kernel-matched `PaperLib.*` `.megatheoremAx` constants. It rejects `sorryAx`, `Lean.ofReduceBool`, `Lean.trustCompiler`, raw axioms, and duplicate declaration names.

The Atlas Megatheorems Ledger registers **3,579 megatheorems** across 30 subject areas, led by Number Theory (818), Analysis (655), Geometry (429), Combinatorics (299), Algebraic Geometry (280), and Probability (252). The single most-used entry is the Four Color Theorem (`IsWagnerPlanar.colorable_four`, cited by 25 papers and 8 modules), followed by the Schaefer–Sedgwick–Štefankovič string-graph NP theorem (11 papers, 4 modules). Yet across all 24,205 papers in the December 6 Atlas catalog, **only 82 papers** transitively depend on any megatheorem; the remaining 99.7% depend exclusively on Lean's three standard axioms. Community contributors have already opened GitHub pull requests to discharge megatheorems—including open PRs on December 7 targeting Tutte's 4-connected planar Hamiltonian theorem (#26), Venkov–McMullen parallelohedra (#25), Bell's 1983 order theorem (#19), and the 1-2-3 Conjecture (#18).

## How to Sparse-Checkout and Verify DeepMind Formal Papers Locally {#how-to-sparse-checkout-and-verify-deepmind-formal-papers}

Because every formalized work is an independent Lake package, you can build and audit a single paper from DeepMind Formal Papers in minutes using Git sparse-checkout and prebuilt Lake caches—without cloning `PaperLib` or all 42 repositories.

**Prerequisites:** `git` (`>= 2.25`), `curl`, and [`elan`](https://github.com/leanprover/elan) (which installs the pinned `leanprover/lean4:v4.36.0` toolchain automatically).

### Step 1: Sparse-checkout one paper and fetch prebuilt caches

Never compile `Mathlib`, `TauCeti`, or `PaperLib` from scratch. Pull just the target subdirectory (here, `arXiv:2407.14091`, Hao Huang and Yi Zhang's *d*-degree Erdős–Ko–Rado theorem in `formal-papers-2024`) and download precompiled `.olean` caches:

```bash
git clone --filter=blob:none --sparse https://github.com/google-deepmind/formal-papers-2024
cd formal-papers-2024
git sparse-checkout set arxiv/2407.14091
cd arxiv/2407.14091

lake exe cache get
lake build
```

### Step 2: Run the kernel axiom, linter, and statement checks

Once `lake build` passes under `warningAsError = true`, run the same verification gates DeepMind uses before accepting pull requests, then inspect the exact Lean statement against the source PDF:

```bash
# Audit duplicate declarations and transitive axioms across the paper
lake exe axioms --root Papers
lake exe axioms --module Papers.arxiv_2407_14091.MainTheorem

# Verify a single headline theorem's axiom footprint directly in Lean
printf 'import Papers.arxiv_2407_14091.MainTheorem\n#print axioms Papers.arxiv_2407_14091.minDegreeAt_le_choose_of_sized_intersecting\n' | lake env lean --stdin

# Check Mathlib/PaperLib linters and Lean 4 module-system opt-in
lake exe runLinter --no-build Papers.arxiv_2407_14091.MainTheorem
lake exe module-system Papers.arxiv_2407_14091.MainTheorem
```

To verify mathematical fidelity—the layer Lean's kernel cannot check—compare each unfolded definition and theorem binder (`#check @decl`) against the paper's numbered statements and inspect any non-vacuity witness showing the hypotheses are jointly satisfiable. In `arXiv:2407.14091`, `formalization.yaml` records `sorry_count: 0`, standard Lean axioms only, and a dedicated `Witnesses.lean` file checking boundary cases alongside the main theorem. The discipline matches [Claude Code verification loops](/tutorials/claude-code-verification/) and [reward-seeking evaluations in RL models](/tutorials/measuring-reward-seeking-contrastive-beliefs/): an automated pass only certifies what the specification constrains.

## DeepMind Formal Papers vs Single-Theorem AI Lean Proofs {#deepmind-formal-papers-vs-single-theorem-ai-proofs}

DeepMind Formal Papers takes the opposite path from recent single-theorem milestones such as the [Riemann Hypothesis Lean proof](/tutorials/riemann-hypothesis-lean-proof/) and Anthropic's Fermat's Last Theorem formalization: it trades exhaustive multi-kernel certification of one landmark conjecture for breadth-first reusable infrastructure across 25,000 papers.

| Dimension | DeepMind Formal Papers (Dec 2026) | Riemann Hypothesis Lean Proof (Nov 2026) |
|---|---|---|
| Goal | Reusable literature-scale corpus (`PaperLib` + 25,031 papers) | One frontier open problem + Dirichlet GRH |
| Scale | ~181M paper LOC + 79.9M PaperLib LOC (Dec 6 Atlas); 43 repos | ~17M LOC across 175,187 modules |
| Model & workflow | Autonomous Gemini 4 (`method: autonomous`); Copybara sharding | Human-steered mathematician (Levent Alpöge) + Claude |
| External axioms | Standard Lean axioms + 3,579 PaperLib megatheorems (82 papers depend on them) | Standard Lean axioms only; depends directly only on Mathlib |
| Statement verification | `agent-reviewed`, `author_endorsement: not-contacted`, "Expect Mistakes" | Certified by Lean & Mathlib communities against Mathlib's `RiemannHypothesis` |
| Kernel certification | Lean 4 `v4.36.0` + `lake exe axioms` + `kernel-check` | Lean v4.33.1 + independent checkers (`nanoda`, `con-leche`, `lean4lean`) |

For theorem proving in Lean 4, the two strategies target different bottlenecks. As seen in the [Exponential Time Hypothesis AI preprints](/tutorials/exponential-time-hypothesis-ai/) and [FlashProve's Lean-verified cryptographic specs](/tutorials/flashprove/), formal verification is only as trustworthy as its statement layer. DeepMind's breadth-first corpus supplies 84,032 modules of background definitions and lemmas absent from Mathlib, lowering setup overhead for future proofs while pushing statement-level review downstream onto the community.

## Academic Norms and Provenance Limits of Autonomous Formalization {#academic-norms-and-provenance-limits}

Publishing 25,000 AI-generated formalizations—and over a thousand machine-flagged refutations—without author contact or human review has already drawn pushback over academic norms and module provenance.

On December 6, a thread on Academia Stack Exchange asked whether hiring and tenure committees should treat unreviewed AI error flags as actionable evidence, pointing out that Formal Papers names living authors and specific theorems as false while marking every record `agent-reviewed` and `not-contacted`. Because a committee cannot tell at a glance whether a counterexample reflects a genuine mathematical bug, an omitted standing hypothesis, an outdated arXiv v1, or an AI translation error, mass-publishing refutation banners shifts an unrequested verification burden onto authors who may never know the repository exists.

Provenance questions have also surfaced inside `PaperLib`. On December 7, mathematician Felipe Voloch opened [GitHub Issue #21](https://github.com/google-deepmind/formal-papers/issues/21) after finding a ring-theoretic generalization of his 1987 Garcia–Voloch Wronskian work inside `PaperLib/RingTheory/Derivation/TruncTaylorProjector.lean`. He observed that the formulation matched his later polynomial-factorization paper (`arXiv:2107.09865`), yet neither that paper nor any downstream application appeared in the public repositories, prompting him to ask how the module originated. That gap follows directly from the release filter: `PaperLib` accumulated reusable modules during internal runs across a broader corpus, while the public period repositories ship only the allowlisted subset whose source licenses permit open adaptation.

If you plan to build on Google DeepMind Formal Papers today, treat `PaperLib` as a high-coverage, low-curation staging library—audit every imported definition and `megatheorem` signature before relying on it—and treat any `Formalization Notes` or `Refuted Key Results` banner as a machine lead to check against the latest published PDF rather than a verdict.

## References {#references}

1. Google DeepMind, *Formal Papers & PaperLib* (`README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `lakefile.toml`, `PaperLib/Meta/Megatheorem.lean`, `scripts/Axioms.lean`), GitHub, released Dec 2–5, 2026: [github.com/google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers)
2. Google DeepMind, *Formal Papers — Lean 4 Formalization Atlas* (`data/overview.json`, `data/megatheorems.json`, `data/catalog/c_0..15.json`, built Dec 6, 2026 09:29 UTC): [google-deepmind.github.io/formal-papers](https://google-deepmind.github.io/formal-papers/)
3. i10X News Desk, *DeepMind Formal Papers: Gemini 4 Put 27,939 Papers in Lean, 1,109 With Refutations*, Dec 5, 2026: [i10x.ai/news/deepmind-formal-papers-lean-4-gemini-4-27939-papers-refuted-results](https://i10x.ai/news/deepmind-formal-papers-lean-4-gemini-4-27939-papers-refuted-results)
4. Academia Stack Exchange, *Should hiring or tenure committees expect researchers to respond to AI-generated claims of errors in their work?*, Dec 6, 2026: [academia.stackexchange.com/questions/229258](https://academia.stackexchange.com/questions/229258/should-hiring-or-tenure-committees-expect-researchers-to-respond-to-ai-generated)
5. Felipe Voloch, *Provenance of the Garcia–Voloch Wronskian descent formalization* (Issue #21), `google-deepmind/formal-papers`, Dec 7, 2026: [github.com/google-deepmind/formal-papers/issues/21](https://github.com/google-deepmind/formal-papers/issues/21)
