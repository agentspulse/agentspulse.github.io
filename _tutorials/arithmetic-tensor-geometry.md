---
layout: article-sky
article_variant: research-review
lang: en
title: "Arithmetic Tensor Geometry: How OpenAI's Math Framework Scales From Circuits to Number Theory"
seo_title: "Arithmetic Tensor Geometry: How OpenAI's New Math Works"
description: "How OpenAI's arithmetic tensor geometry turns planar tensor bounds into number-theory proofs, what the Dec 31 release adds, and what Lean actually verified."
keywords: "arithmetic tensor geometry, tensor geometry openai, arithmetic tensor geometry explained, arithmetic tensor geometry paper, unconventional ai math"
tags: [openai, ai-for-math, formal-verification, lean, tensor-geometry, number-theory]
categories: [frontier-research]
permalink: /tutorials/arithmetic-tensor-geometry/
thumbnail: "/images/arithmetic-tensor-geometry/cover.png"
og_image: "/images/arithmetic-tensor-geometry/cover.png"
date: 2027-01-01
last_modified_at: 2027-01-01
author_name: "AgentsPulse Editorial Team"
cover_alt: "Architecture diagram tracing OpenAI's arithmetic tensor geometry from Strassen's asymptotic spectrum and Euclidean tensor geometry to the December 30 arithmetic tensor curve series alongside the Lean 4 verification boundary"
cover_width: 1200
cover_height: 675
zoomable_images: true
review_eyebrow: "Mathematical Framework Analysis"
research_scope: "OpenAI openai/math (Dec 31, 2026) · Tokuhiro Eto (arXiv:2612.39031) · MathOverflow Q519908 (Will Sawin) · Andrew Sutherland & Michael Rubinstein Lean replay logs · TechCrunch / Mediaite Dec 31 NYT summaries"
scope_note: "All theorem statements, manuscript counts, and page totals come directly from OpenAI's openai/math repository files as of December 31, 2026, paired with independent Lean replay logs and public mathematician analyses. None of the OpenAI manuscripts have completed journal peer review, and OpenAI labels the repository 'raw research data.'"
dek: "A December 31 New York Times report put OpenAI's unconventional AI math back in headlines on the same day OpenAI added 39 manuscripts totaling 19,125 pages on 'the arithmetic tensor curve.' How the framework bridges circuit complexity and number theory, where it meets Alpöge's Claude proof, and what Lean actually verified."
key_takeaways:
  - "Arithmetic tensor geometry assigns geometric costs—half the convex-hull perimeter in 2D—to tensors placed in metric spaces, then adds simultaneous Euclidean (Archimedean) and 2-adic/p-adic perturbation bounds to reach number theory."
  - "On December 31, 2026, OpenAI expanded its openai/math repository (now 821 manuscripts across 386 families) with Family 389, 'The arithmetic tensor curve'—39 papers totaling 19,125 pages targeting Grand RH and Langlands reciprocity for GL_n."
  - "Tokuhiro Eto (arXiv:2612.39031) showed that Levent Alpöge's Claude-assisted proof and OpenAI's arithmetic tensor geometry share the same preorder on integral tensors and unified finite-place functionals, while leaving open whether the full axioms alone imply the needed arithmetic estimate."
  - "Roughly 42% of top-line openai/math results have Lean 4 formalizations; MIT's Andrew Sutherland replayed checks for abc, Schanuel, ERH, and weak BSD, while cautioning that kernel compilation does not confirm formal statements match informal paper claims."
article_toc:
  - id: "arithmetic-tensor-geometry-december-31-release"
    label: "Dec 31 Release & Timeline"
  - id: "how-arithmetic-tensor-geometry-works"
    label: "How ATG Works"
  - id: "arithmetic-tensor-geometry-paper-applications"
    label: "Applications & Reuse"
  - id: "arithmetic-tensor-geometry-vs-alpoge-claude-proof"
    label: "ATG vs. Alpöge's Proof"
  - id: "arithmetic-tensor-geometry-lean-verification"
    label: "Lean Verification Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/riemann-hypothesis-lean-proof/"
    title: "Riemann Hypothesis Lean Proof: How the Claude-Assisted Proof Was Checked"
    description: "How the Lean and Mathlib communities certified Levent Alpöge's November 2026 Claude-assisted proof and what Clay's rules still require."
  - url: "/tutorials/deepmind-formal-papers/"
    title: "DeepMind Formal Papers Architecture: PaperLib, Megatheorems, and Verification Limits"
    description: "Where automated Lean 4 verification succeeds at scale and why compilation alone does not settle mathematical correspondence."
  - url: "/tutorials/exponential-time-hypothesis-ai/"
    title: "Exponential Time Hypothesis Refuted by AI: What It Means for Theoretical CS"
    description: "Earlier October 2026 complexity-theory preprints from OpenAI and Anthropic and how researchers audited their claims."
---

**Arithmetic tensor geometry**—OpenAI's AI-generated framework bridging circuit complexity and number theory—returned to headlines on December 31, 2026 through two simultaneous developments. First, a *New York Times* report by Cade Metz (summarized by [TechCrunch](https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/) and Mediaite) highlighted how OpenAI's "tensor geometry" (widely searched as unconventional AI math) prompted Oxford number theorist James Maynard to remark that AI models "are starting to do proper theory-building, where they are creating strange new mathematical theories," adding that the math "looks totally strange to me." On the same day, OpenAI updated its public [`openai/math`](https://github.com/openai/math) repository with **Family 389 (*The arithmetic tensor curve*)**, a 39-paper, 19,125-page series extending its December tensor-geometry framework toward the Grand Riemann Hypothesis and global Langlands reciprocity for GL<sub>n</sub>.

OpenAI itself labels the 821-manuscript repository "raw research data, rather than polished academic papers," and notes that roughly 42% of its top-line results carry Lean 4 formalizations while unformalized manuscripts may contain errors. Zero papers in the corpus have completed journal peer review, and—as across other AI-for-math coverage on [AgentsPulse](/)—MIT number theorist Andrew Sutherland has cautioned that Lean compilation verifies deduction from formal statements without confirming that those statements match the informal claims in the PDFs.

## Arithmetic tensor geometry: what OpenAI released through December 31 {#arithmetic-tensor-geometry-december-31-release}

**Arithmetic tensor geometry** is a mathematical framework produced by an unnamed internal OpenAI model and released in `openai/math` across five waves between November 24 and December 31, 2026. It began as a geometric method for tensor-rank lower bounds in computational complexity (*Euclidean tensor geometry*) and expanded within five weeks into claimed proofs across transcendence theory, Diophantine geometry, L-functions, and the Langlands program.

| Wave (2026) | Papers | Core mechanism | Headline claimed targets |
|---|---:|---|---|
| Nov 23–24 · Family 379 (ETG) | 7 (+ VP/VNP) | Placed tensors in Hilbert/Euclidean space; convex-hull mean-width cost | Matrix multiplication ω = 9/4, VF ⊊ VBP ⊊ VP ⊊ VNP, sunflowers |
| Dec 12 · Families 382–384 (ATG) | 12 | Simultaneous Euclidean + 2-adic error bounds; adelic & Hodge filtrations | Schanuel (classic & p-adic), odd zeta independence, abc (82 pp), Vojta, Extended RH (145 pp) |
| Dec 14 · Family 385 | 4 | Simultaneous adelic comparison for sums of perfect powers | Beal's conjecture (45 pp PDF; implies FLT), Erdős–Mollin–Walsh |
| Dec 19 · Family 386 | 4 | ATG restriction families on elliptic curves and abelian varieties | Weak BSD rank over ℚ, elliptic-curve RH, Tate–Shafarevich finiteness |
| Dec 31 · Family 389 (Tensor Curve) | 39 (19,125 pp) | "Arithmetic tensor curve" over number fields (Papers I–XXIX + 10 companions, 34–2,888 pp) | Grand RH, Generalized Ramanujan, global Langlands for GL<sub>n</sub>, Bloch–Kato |

Between the December 19 and December 31 waves, OpenAI also posted Family 387 on December 25 (*Synthetic arithmetic cohomology*, claiming strong Birch and Swinnerton-Dyer for abelian varieties over number fields). Across the entire repository as of December 31, `openai/math` catalogues **821 manuscripts in 386 families**—a pace of output that mirrors the rapid scaling discussed in our analysis of [OpenAI's pretraining loss curve](/tutorials/openai-pretraining-loss-curve/), while outstripping traditional human refereeing by orders of magnitude.

<p><strong>Cross-checking multi-model math workflows.</strong> Engineers and researchers dissecting dense preprints—or comparing how OpenAI, Anthropic, and Google models summarize definitions and draft Lean helper tactics—often test several frontier models against the same section. Instead of juggling separate vendor billing accounts, a unified API gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=arithmetic-tensor-geometry"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> exposes OpenAI, Anthropic, and Google endpoints through one interface.</p>

## How arithmetic tensor geometry works: planar mean width and double-error bounds {#how-arithmetic-tensor-geometry-works}

**Arithmetic tensor geometry** works in two stages: first, it places the legs (factors) of a tensor at geometric points in a metric space and prices shared information using **Volker Strassen's (1988) asymptotic spectrum of tensors**; second, it proves asymptotic lower bounds that survive two simultaneous perturbations—one small in Euclidean (Archimedean) norm and one divisible by a high power of 2 or a prime p (non-Archimedean).

In the first stage—developed in OpenAI's November 24 *Euclidean tensor geometry* preprint—a geometric cost is formally log<sub>2</sub> F(T) for a spectral point F in Strassen's asymptotic spectrum (a functional that is additive on direct sums, multiplicative on tensor products, monotone under contraction/restriction, and bounded above by tensor rank). Think of the two-leg tensor e<sub>0</sub> ⊗ e<sub>0</sub> + e<sub>1</sub> ⊗ e<sub>1</sub> as a single bit shared between two locations a and b: its geometric cost equals the Euclidean distance d(a, b). When a d-valued index is shared across a finite set of sites I in ℝ<sup>n</sup> (or a real Hilbert space), its cost equals log<sub>2</sub> d multiplied by the **normalized mean width** of the convex hull conv(I).

In the plane (ℝ<sup>2</sup>), normalized mean width reduces to **half the perimeter of the convex hull**—matching the planar mean-width diversity introduced by mathematicians David Bryant and Paul Tupper in 2014. On a unit equilateral triangle, that rule produces a counterintuitive gap: wiring the three vertices with a two-edge spanning tree costs length 2, and a 120-degree Euclidean Steiner tree costs √3 ≈ 1.732, yet sharing one bit across all three vertices carries geometric cost W(Π) = 3/2 = 1.5.

<img src="/images/arithmetic-tensor-geometry/planar-mean-width-pricing.png" alt="Four-panel mathematical diagram comparing planar directional width via orthogonal projection with three unit-equilateral-triangle wiring costs: two-edge spanning tree of length 2, Euclidean Steiner tree of length square root of 3, and shared-bit convex hull tensor price 3/2" width="1280" height="1112" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Planar mean-width pricing on a triangle: (a) orthogonal projection yielding W(Π) = ½(a + b + c); on a unit equilateral triangle, (b) spanning tree length 2, (c) Steiner tree √3 ≈ 1.732, and (d) three-site shared-bit tensor price 3/2. Figure: A~64914 (Wikimedia Commons, MIT License), illustrating OpenAI's November 24 Euclidean tensor geometry Theorem 1.1.*

OpenAI's December 11 *Arithmetic tensor geometry* README poses the exact transition from geometry to arithmetic in one question: *"How much wire does it take to reproduce that index if one allows two errors, one small in Euclidean norm and one divisible by a large power of two?"* Formally, in standard bases, the 104-page preprint decomposes a product Y of shared-index tensors as:

<p><code>Y = Z + G + L</code></p>

Here Z has dyadic rational entries in 2<sup>−b</sup>ℤ, G has integer entries divisible by 2<sup>q</sup>, and L has small Frobenius norm ‖L‖<sub>F</sub> relative to ‖Y‖<sub>F</sub>. Ordinary complex-analytic continuity fails here because G can be 2-adically tiny while having huge Euclidean magnitude. Defining the Euclidean perturbation α = log<sub>2</sub>(1 + 3‖L‖<sub>F</sub> / ‖Y‖<sub>F</sub>) and the precision-to-divisibility ratio β = b / (b + q), OpenAI derives a lower bound whenever α + β &lt; 1:

<p><code>(1 − α − β)(𝒫(Y) − 𝒫(Z)) ≤ (α + β) · diam(S) · log<sub>2</sub> D<sub>Y</sub> + W(S) · log<sub>2</sub> 3</code></p>

where 𝒫 is the pointwise supremum over compatible planar cost functionals and D<sub>Y</sub> is the total number of entries in Y. Passing to high tensor powers Y<sup>⊗n</sup> with b<sub>n</sub>/q<sub>n</sub> → 0 and ‖L<sub>n</sub>‖<sub>F</sub> / ‖Y‖<sub>F</sub><sup>n</sup> → 0 forces any decomposition of Z<sub>n</sub> into subexponentially many two-site network restrictions to include a summand of asymptotic weighted length at least 𝒫(Y).

In the companion preprint *Adelic comparison for tensors and Hodge filtrations* (December 11), the framework lifts to a number field K. It pairs a global planar functional H with probability distributions of local functionals P<sub>v</sub> across every Archimedean and finite place v. With scale parameter λ &gt; 0, local norms F<sub>v</sub>, normalized local degrees n<sub>v</sub>, and projective logarithmic height h(T) = Σ<sub>v</sub> n<sub>v</sub> ln F<sub>v</sub>(T), the expected local comparison gaps Γ<sub>v</sub>(T) = H(T) + λ ln F<sub>v</sub>(T) − 𝔼[P<sub>v</sub>(T)] ≥ 0 obey:

<p><code>Σ<sub>v</sub> n<sub>v</sub> Γ<sub>v</sub>(T) ≤ λ h(T)</code></p>

On nonzero scalars in K<sup>×</sup>, this global inequality reduces to the classical **product formula**. On a unit-distance two-site tensor T<sub>m</sub> = diag(1, p<sup>m</sup>), reducing modulo p collapses ordinary matrix rank to 1, whereas the p-adic local gap ln 2 − ln(1 + p<sup>−mλ</sup>) preserves the valuation m—and transporting those height bounds through Hodge filtrations yields lower bounds on the transcendence degree of periods.

### Arithmetic tensor geometry explained with Will Sawin's matrix rank analogy {#will-sawin-matrix-rank-analogy}

On December 23, 2026, Columbia mathematician Will Sawin posted the clearest human intuition so far on [MathOverflow (Q519908)](https://mathoverflow.net/questions/519908/what-the-heck-is-arithmetic-tensor-geometry), synthesizing discussions from the RH Polymath Zulip. Before touching tensors, Sawin starts with an ordinary n × n integer matrix A congruent modulo a prime power p<sup>k</sup> to a matrix B whose entries satisfy |B<sub>ij</sub>| ≤ x. Using Smith normal form over ℤ (writing UAV diagonally with r = rank(A) nonzero diagonal entries) and Hadamard's determinant bound |det B| ≤ (x√n)<sup>n</sup>, divisibility of det(B) by p<sup>k(n−r)</sup> gives an immediate rank lower bound:

<p><code>rank(A) ≥ (1 − (log x + ½ log rank(B)) / (k log p)) · rank(B)</code></p>

Over a polynomial ring 𝔽<sub>q</sub>[T], the analogous bound for a matrix A = Σ A<sub>i</sub> T<sup>i</sup> with a zero gap A<sub>d+1</sub> = … = A<sub>d+e−1</sub> = 0 yields rank(A) ≥ (e / (d + e)) · rank(A<sub>d</sub>). In Sawin's reading, arithmetic tensor geometry performs **two upgrades at the same time**: (1) swapping matrices and matrix rank for higher-order tensors and Euclidean tensor geometry ranks, and (2) replacing 𝔽<sub>q</sub>[T] coefficient gaps with integer congruences modulo p<sup>k</sup> plus small Archimedean noise. Either modification alone is short; combining both forces the 104-page machinery. Sawin also flags the central remaining mystery: why tensor-rank inequalities of this type unlock number-theory problems that look completely unrelated to tensors, noting that prior to late 2026 "no one even considered the possibility that Strassen's theory would be relevant to any of these problems in number theory."

## Arithmetic tensor geometry paper applications: from matrix multiplication to number theory {#arithmetic-tensor-geometry-paper-applications}

**Arithmetic tensor geometry paper** releases in `openai/math` span three domains—algebraic complexity, combinatorics, and number theory—and by late December 2026 independent academic researchers had begun testing its intermediate inequalities on separate problems in circuit complexity, automorphic L-functions, and knot theory.

In computational complexity, the November 24 Euclidean tensor geometry family claimed three landmark results: fixing the matrix multiplication exponent at **ω = 9/4** over every field (ruling out ω = 2), separating Leslie Valiant's full algebraic hierarchy **VF ⊊ VBP ⊊ VP ⊊ VNP** (which Harvard's Leslie Valiant described in a December 17 Harvard SEAS release as surprising for sharing one common framework), and proving the Erdős–Rado sunflower conjecture. Those complexity drops followed OpenAI and Anthropic's October 26 preprints on the [exponential time hypothesis and 3-SAT](/tutorials/exponential-time-hypothesis-ai/), signaling that internal reasoning models were increasingly targeting structural lower bounds.

Twelve days later, the December 11–12 batch moved the same tensor-pricing engine into number theory—eight transcendence papers (Schanuel's conjecture, p-adic Schanuel, Leopoldt, algebraic independence of odd zeta values), three Diophantine papers (an 82-page abc conjecture manuscript, Vojta's conjecture, effective Zilber–Pink), and a ~145-page manuscript on the Extended Riemann Hypothesis for Dedekind zeta functions. Subsequent drops extended the mechanism to Beal's conjecture (December 14), weak Birch and Swinnerton-Dyer and Tate–Shafarevich finiteness (December 19), and the 39-paper *The arithmetic tensor curve* series (December 31).

What makes late December notable is early **external reuse**—academic researchers adapting pieces of ETG and ATG outside OpenAI (all currently in preprint form, without journal peer review):

- **Boolean circuit complexity:** Independent computer scientists extracted an intermediate tensor-network volume theorem from the November matrix-multiplication paper to derive a superlinear Ω(n (log n)<sup>a</sup>) general Boolean circuit lower bound for element distinctness.
- **Matrix rank and rigidity:** MIT complexity theorist Ryan Williams posted December 13 manuscripts applying ATG techniques to exponential rank lower bounds and Fourier matrix rigidity; Princeton's Ran Raz posted `arXiv:2612.06725v2` extending non-commutative circuit bounds.
- **Number theory and knot theory:** Purdue mathematician Baiying Liu posted two mid-December arXiv preprints (`arXiv:2612.21460` and `arXiv:2612.28560`) using ATG inequalities in alternative proofs of Artin holomorphy and ERH; Komazawa University professor Makoto Ozawa applied ATG spectral separation to lattice knot theory (BFACF move graphs).

Number theorist Abhishek Saha (quoted by PeakMath on December 14) summarized the disorientation many specialists felt reading OpenAI's ERH manuscript: it reads *"like a psychedelic dream conjured up by a superhuman AI, bearing little resemblance to recognisable human mathematics."* Yet outside pure math, executives including Microsoft CISO Igor Tsyganskiy publicly floated whether a framework linking complexity lower bounds and number theory could eventually carry implications for cryptography—a speculative point cited in a December 19 *Washington Post* column, though no cryptographic break has been demonstrated.

## Arithmetic tensor geometry vs Alpöge's Claude proof: where both theories meet {#arithmetic-tensor-geometry-vs-alpoge-claude-proof}

**Arithmetic tensor geometry** and Anthropic researcher Levent Alpöge's Claude-assisted Riemann proofs share the same mathematical core on integral tensors: in a December 23 analysis ([arXiv:2612.39031](https://arxiv.org/abs/2612.39031)), mathematician Tokuhiro Eto showed that Alpöge's preorder coincides with OpenAI's on integral tensors and that Alpöge's functionals and OpenAI's local functionals at finite places are instances of one definition.

The public race between the two labs unfolded over three weeks. On November 20, 2026, Alpöge released a 17-million-line Lean 4 proof of the Riemann Hypothesis (and GRH for Dirichlet L-functions) developed with an internal Claude model, certified the next day by the Lean FRO and Mathlib communities and trimmed to 300,000 lines by Luke Sernau on November 25—as detailed in our breakdown of the [Riemann Hypothesis Lean proof](/tutorials/riemann-hypothesis-lean-proof/). On December 7, Alpöge announced further Lean formal statements covering Diophantine and Riemann-family problems; five days later, OpenAI released its December 12 arithmetic tensor geometry batch while explicitly disclaiming any priority claim.

<img src="/images/arithmetic-tensor-geometry/atg-vs-alpoge-verification.png" alt="Structural comparison diagram based on Tokuhiro Eto arXiv:2612.39031 showing how OpenAI arithmetic tensor geometry and Levent Alpöge's Claude proof coincide on integral-tensor preorders and finite-place functionals while leaving the full-axiom arithmetic estimate open" width="1200" height="620" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Structural overlap and open gaps between OpenAI's arithmetic tensor geometry and Levent Alpöge's Claude-assisted proofs. Based on Tokuhiro Eto, arXiv:2612.39031 (December 23, 2026) and OpenAI / Lean FRO release records.*

Eto's study separates what is structurally proven in Lean from what remains open across both frameworks:

- **What the axioms alone establish:** Even without the sum law, the geometric axioms imply the mean-width law and uniquely determine every functional on a family of square tensors—including the four-qubit cluster state from quantum information. Adding the sum law is equivalent to Volker Strassen's spectral structure. Eto formalized these results on axioms, preorders, and square tensors in Lean (partly relative to Alpöge's library).
- **How OpenAI's five flagship proofs reuse ATG:** Across OpenAI's manuscripts for ERH, abc, elliptic-curve RH, weak BSD rank equality, and Beal's conjecture, ATG supplies a **local-global product inequality** applied to tensor powers with errors uniform in size. Eto found it appears in **four distinct forms** that known implications do not collapse into a single linear hierarchy, while the surrounding arithmetic constructions differ for each conjecture.
- **Where the bridge stays open:** For a fixed functional, the upper-bound form of OpenAI's product inequality implies Alpöge's required arithmetic estimate restricted to rational tensors, yet that implication does not prove such a functional exists. Worse, a Crofton-type functional satisfies every axiom except the sum law while violating the arithmetic estimate for two primes; whether the full axioms imply the estimate—and whether a nine-point spectral comparison problem holds—remains open.

## Arithmetic tensor geometry Lean verification: what is checked and what remains open {#arithmetic-tensor-geometry-lean-verification}

Roughly **42% of top-line results** across OpenAI's 821-manuscript `openai/math` repository include Lean 4 formalizations as of December 31, 2026, and independent mathematicians have replayed several headline ATG files—yet **zero manuscripts have completed journal peer review**, and Lean kernel compilation leaves two major verification gaps open.

On the verified side, MIT number theorist **Andrew Sutherland** replayed OpenAI's Lean formalizations for the abc conjecture, Schanuel's conjecture, and the Extended Riemann Hypothesis between December 14 and 15, 2026, while **Michael Rubinstein** (University of Waterloo) independently checked the ERH formalization on December 12. On December 19, Sutherland and Jack McCarthy confirmed that the Lean exports for weak BSD and Tate–Shafarevich finiteness compiled cleanly using only standard Lean axioms. Those checks mirror the machine-checking boundary we documented in [DeepMind's Formal Papers architecture](/tutorials/deepmind-formal-papers/) and in neuro-symbolic tooling such as the [Waterproof proof assistant](/tutorials/waterproof-proof-assistant/): a deterministic proof kernel guarantees that every logical step follows from the encoded definitions.

What Lean compilation does **not** certify is equally concrete:

1. **Statement correspondence:** Sutherland explicitly cautioned that replaying the Lean kernel does not establish whether the formalized Lean statements actually match the informal mathematical claims printed in OpenAI's PDFs.
2. **PDF-to-Lean divergence:** In its December 14 Beal conjecture release, OpenAI noted that the accompanying Lean proof followed a different mathematical argument from the 45-page written manuscript.
3. **Human comprehension and attribution gaps:** None of the 39 papers (19,125 pages) in the December 31 *The arithmetic tensor curve* release have been audited end to end by human referees. On MathOverflow, Timothy Chow warned that expecting an immediate verdict on thousands of AI-generated pages makes no sense, and mathematical physicist John Baez noted that clear expositions remain scarce. Attribution also drew scrutiny: David Bryant recognized notation and results from his 2014 diversity-theory papers with Paul Tupper inside OpenAI's November 24 ETG manuscript (initially uncited, then cited in 7 of the 12 December 12 preprints; Bryant and Tupper posted `arXiv:2612.34058` on December 21).
4. **Reproducibility on public models:** Because OpenAI's manuscripts come from an unnamed internal model—similar to the unreleased-model bottleneck in Anthropic's [Claude Conjectures pipeline](/tutorials/claude-conjectures/)—FrontierMath contributor Elliot Glazer argued that the decisive test of AI theory-building is whether independent researchers can reproduce comparable proofs using the same tensor-geometry ideas and publicly accessible models.

Engineers and mathematicians inspecting **arithmetic tensor geometry** directly have a concrete starting sequence: work through Will Sawin's integer-matrix analogy on MathOverflow to see why simultaneous Archimedean and p-adic bounds require new machinery, check Tokuhiro Eto's Lean-formalized axiom analysis in `arXiv:2612.39031` to track which steps connect to Alpöge's proof and which remain open, and read OpenAI's December 11 foundational preprint alongside Sutherland's verification logs before treating any Millennium-class conjecture as settled.

## References {#references}

1. **OpenAI** (December 11, 2026). *Arithmetic tensor geometry (README & preprint)*, `openai/math` GitHub repository. [https://github.com/openai/math/blob/main/preprints/Arithmetic-tensor-geometry-December-11-2026/README.md](https://github.com/openai/math/blob/main/preprints/Arithmetic-tensor-geometry-December-11-2026/README.md)
2. **OpenAI** (December 31, 2026). *OpenAI Mathematics Repository Release History & The Arithmetic Tensor Curve Guide (Papers I–XXIX)*, `openai/math`. [https://github.com/openai/math/blob/main/history.md](https://github.com/openai/math/blob/main/history.md)
3. **Tokuhiro Eto** (December 23, 2026). *The Integers We Thought We Knew: Arithmetic Tensor Geometry through the Proofs of Alpöge and OpenAI*, arXiv:2612.39031 [math.NT]. [https://arxiv.org/abs/2612.39031](https://arxiv.org/abs/2612.39031)
4. **Will Sawin et al.** (December 22–24, 2026). *What the heck is arithmetic tensor geometry?*, MathOverflow Q519908. [https://mathoverflow.net/questions/519908/what-the-heck-is-arithmetic-tensor-geometry](https://mathoverflow.net/questions/519908/what-the-heck-is-arithmetic-tensor-geometry)
5. **Connie Loizos** (December 31, 2026). *AI is coming up with math that even experts find strange* (summarizing Cade Metz's December 31 *New York Times* report), TechCrunch. [https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/](https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/)
