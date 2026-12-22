---
layout: article-sky
article_variant: research-review
lang: en
title: "MIT No Claude License (MITNC-1.0) vs MIT: Clauses, Compliance & Legal Limits"
seo_title: "MIT No Claude License (MITNC-1.0) vs MIT: Legal & Compliance"
description: "How the MIT No Claude license (MITNC-1.0) compares to MIT: Section 2 flow-down, GPLv3 and Apache Category X breaks, EU DSM vs US fair use, and SPDX setup."
keywords: "mit no claude license, mitnc 1.0, mitnc, mit no claude"
tags: [open-source, licensing, anthropic, claude, ai-policy, spdx]
categories: [ai-coding-agents]
permalink: /tutorials/mit-no-claude-license/
thumbnail: "/images/mit-no-claude-license/cover.jpg"
og_image: "/images/mit-no-claude-license/cover.jpg"
date: 2026-12-22
last_modified_at: 2026-12-22
author_name: "AgentsPulse Editorial Team"
cover_alt: "Architecture diagram of the MITNC-1.0 license grant splitting between independent developers with MIT-style rights plus mandatory Section 1 flow-down and Excluded Parties centered on Anthropic, PBC with all rights reserved"
cover_width: 1600
cover_height: 1000
zoomable_images: true
review_eyebrow: "Licensing & compliance audit"
research_scope: "the-shop/mitnc LICENSE and README (commit c60939f), Anthropic's Dec 18, 2026 research safeguards post, OSI Open Source Definition §5–6, GNU GPLv3 §7, Apache Category X policy (LEGAL-706), EU DSM Directive 2019/790 Art. 4(3), Bartz v. Anthropic (2025), and delip/autorubric v1.9.2"
scope_note: "Clause-by-clause breakdown of the MIT + NO CLAUDE License (MITNC-1.0) against standard MIT, its downstream incompatibility with OSI Open Source, GPLv3, Apache Category A, and GitHub/SCA tooling, the EU vs. U.S. legal enforceability gap for AI training bans, and verified package-manager and fork adoption rules."
dek: "The MIT No Claude license (MITNC-1.0) pairs MIT-style permissions with a persistent exclusion of Anthropic, PBC following Anthropic's December 18, 2026 LLM pretraining blocks. Beneath the protest framing sit concrete engineering tradeoffs: Section 1's mandatory flow-down breaks GPLv3 and Apache compatibility, flips GitHub license detection to Other/NOASSERTION, and faces an asymmetric legal test between Europe's statutory TDM opt-out and U.S. fair use."
key_takeaways:
  - "MITNC-1.0 expands beyond software to cover datasets, weights, benchmarks, research, and prose, and attaches a mandatory Section 1 flow-down that keeps the Anthropic exclusion bound to every derivative work."
  - "Because Section 2 excludes a named corporation, MITNC-1.0 fails OSI Open Source Definition Clause 5, conflicts with GNU GPLv3 Section 7 ('further restrictions'), falls outside Apache Software Foundation Category A, and registers on GitHub as Other / NOASSERTION."
  - "Enforceability splits by jurisdiction: EU Directive 2019/790 Article 4(3) gives machine-readable text-and-data-mining opt-outs statutory footing inside the EEA, whereas U.S. summary judgment in Bartz v. Anthropic (2025) treated LLM training on lawfully acquired works as transformative fair use."
  - "MITNC-1.0 contains no sunset clause and explicitly permits independent developers to use their own tools on MITNC code without granting Anthropic rights; maintainers adopting it on forks must separate upstream MIT code from post-fork changes, as delip/autorubric v1.9.2 does."
article_toc:
  - id: "mitnc-vs-mit"
    label: "MITNC-1.0 vs Standard MIT"
  - id: "mitnc-compatibility"
    label: "OSI, GPLv3, Apache & SCA Impact"
  - id: "mitnc-enforceability"
    label: "EU DSM Art. 4(3) vs US Fair Use"
  - id: "mitnc-loopholes"
    label: "Gaps & No-Sunset Risk"
  - id: "how-to-apply-mitnc"
    label: "SPDX, Forks & robots.txt Setup"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/ai-generated-code-copyright/"
    title: "AI-Generated Code Copyright: Who Owns It and Can It Be Open Source?"
    description: "How U.S. copyright boundaries govern AI-assisted codebases and open-source licensing claims."
  - url: "/tutorials/enterprise-frontier-safeguards/"
    title: "Enterprise Frontier Safeguards: How Claude's ZDR Misuse Monitoring Works"
    description: "How Anthropic implements automated safeguard monitoring and fallback controls on Claude endpoints."
  - url: "/tutorials/mistral-5-flash-benchmark/"
    title: "Mistral 5 Flash Benchmark: Cost per Task, vs DeepSeek V4.1, and $1B License"
    description: "Another example of how custom source-available revenue thresholds diverge from OSI open-source licensing."
---
Developer Mladen Lotar's **MIT No Claude license** (`MITNC-1.0`, custom SPDX `LicenseRef-MITNC-1.0`), published under [`the-shop/mitnc`](https://github.com/the-shop/mitnc) on December 19, 2026, grants MIT-style permissions to everyone except Anthropic, PBC. The text appeared one day after Anthropic co-founder and Responsible Scaling Officer Sam McCandlish announced in [*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research) that starting with Anthropic's next Opus model, Claude will visibly block public users from LLM pretraining research across pretraining data, tokenizers, model architectures, optimizers, and scaling at all model sizes—and confirmed that Anthropic has also modified public model training since [Claude Fable 5.2](/tutorials/claude-fable-5-2/) to keep released LLM R&D capabilities near Claude Opus 5.5 while leaving its internal research models uncapped.

Three days later, on December 21, 2026, Anthropic shipped [Claude Opus 5.6](/tutorials/claude-opus-5-6/) and Claude Sonnet 5.6, while the Hacker News thread on `MITNC-1.0` climbed past 2,148 points and 528 comments. For maintainers considering switching a repository or dataset to the MIT No Claude license, the political signal is straightforward, while the legal and dependency mechanics are far heavier than a drop-in MIT edit. Replacing `MIT` with `LicenseRef-MITNC-1.0` reclassifies a project as source-available, breaks compatibility with GNU GPLv3 and Apache Software Foundation projects, trips automated enterprise license allowlists, and still leaves open whether a copyright license alone can stop model training under U.S. fair-use precedent.

## MIT No Claude license vs standard MIT: clause-by-clause differences {#mitnc-vs-mit}

The MIT No Claude license (`MITNC-1.0`) departs from standard MIT in four structural ways: it expands covered material to datasets and model weights, carves out a three-tier Excluded Party definition for Anthropic, imposes a mandatory Section 1 flow-down on every derivative work, and embeds an explicit EU text-and-data-mining opt-out.

Standard MIT is a short permissive grant with one condition: preserve the copyright and permission notices. `MITNC-1.0` keeps that permissive phrasing for non-excluded recipients while adding a persistent downstream restriction that behaves like a targeted anti-sublicensing tether. As the cover diagram illustrates, every copy, fork, trained checkpoint, or benchmark derived from an `MITNC-1.0` work must carry Section 2 forward.

| License Dimension | Standard MIT (Expat) | MIT No Claude License (`MITNC-1.0`, commit `c60939f`) |
|---|---|---|
| **SPDX identifier** | `MIT` (OSI-approved) | `LicenseRef-MITNC-1.0` (custom, non-OSI) |
| **Covered subject matter** | Software and associated documentation files | Software, source code, research, prose, documentation, benchmarks, datasets, weights, configurations, and associated files |
| **Eligible recipients** | Any person obtaining a copy | Any person or entity **except** Excluded Parties defined in Section 2(a) |
| **Downstream flow-down** | Preserve copyright & permission notices only | Section 1 forces Section 2 onto every redistribution, sublicense, and derivative work (including trained weights, datasets, and benchmarks); any purported grant to an Excluded Party is void |
| **Excluded uses** | None | Section 2(b) reserves all copyright, patent, and other rights against Excluded Parties across crawling, scraping, indexing, pretraining, post-training, fine-tuning, RL, distillation, benchmarking, and synthetic data generation |
| **AI / TDM opt-out** | None | Express machine-readable and contractual opt-out under Article 4(3) of EU Directive 2019/790 and equivalent laws |
| **Independent user tools** | Unrestricted | Section 2(c) allows independent third-party licensees to use their own tools for non-Anthropic purposes without granting Anthropic any rights |
| **Breach & termination** | Standard copyright remedies | Section 2(d) auto-terminates breaching party's rights while preserving compliant downstream recipients; 30-day cure period after written notice for unintentional breaches by non-Excluded licensees |

*Source: Comparison of the standard MIT License text against `the-shop/mitnc` `LICENSE` (commit `c60939f`, December 19, 2026).*

Section 2(a) defines **Excluded Party** across three specific layers rather than a single corporate name:

1. **Corporate entity and affiliates (`2(a)(i)`):** Anthropic, PBC, its successors and assigns, and any affiliate under common control, where "control" means ownership of more than 50% of voting interests or the direct power to direct management or policies.
2. **Personnel acting for Anthropic (`2(a)(ii)`):** Any officer, director, employee, contractor, or agent when acting for, on behalf of, or at the direction of Anthropic, PBC or its affiliates. An Anthropic employee writing weekend personal code is outside clause (ii) only when not acting for or at Anthropic's direction.
3. **Anthropic-operated systems (`2(a)(iii)`):** Any crawler, scraper, training pipeline, evaluation harness, model, product, service, or automated system owned, operated, or controlled by Anthropic or its affiliates—explicitly naming `Claude`, `Claude Code`, `ClaudeBot`, `Claude-Web`, `Claude-User`, `Claude-SearchBot`, `anthropic-ai`, and internal research models—to the extent they operate for Anthropic's benefit.

## MITNC-1.0 compatibility with OSI, GPLv3, Apache, and enterprise scanners {#mitnc-compatibility}

`MITNC-1.0` is source-available rather than open source: it fails Open Source Definition Clause 5, is incompatible with GNU GPLv3 under Section 7, falls into Apache Software Foundation Category X, and surfaces as `Other` (`NOASSERTION`) in GitHub's license API and corporate Software Composition Analysis (SCA) scanners.

For teams building libraries or evaluation harnesses that other developers import, those four ecosystem gates matter more than the name "MIT" in the title. A license that adds a single entity-specific restriction changes how package registries, downstream copyleft projects, and corporate legal policies treat the dependency graph.

<img src="/images/mit-no-claude-license/mitnc-ecosystem-compatibility.png" alt="Three-stage diagram tracing LicenseRef-MITNC-1.0 through four ecosystem compliance gates (OSI OSD Clause 5 fail, GNU GPLv3 Section 7 incompatibility, Apache Category X block, GitHub Other/NOASSERTION) and two legal regimes (EU DSM Art. 4(3) statutory opt-out versus U.S. Bartz v. Anthropic fair-use hurdle)" width="1600" height="920" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*How `LicenseRef-MITNC-1.0` propagates through open-source compatibility gates and diverges across European and U.S. copyright law. Diagram: AgentsPulse, based on OSI OSD §5, GNU GPLv3 §7, ASF Resolved Policy, GitHub API, EU Directive 2019/790 Art. 4(3), and Bartz v. Anthropic (2025).*

### MITNC-1.0 and OSI Open Source Definition vs Apache Category X

The `the-shop/mitnc` README explicitly acknowledges that `MITNC-1.0` is a source-available license rather than OSI Open Source or FSF Free Software. Clause 5 of the [Open Source Definition](https://opensource.org/osd) ("No Discrimination Against Persons or Groups") states that an open-source license "must not discriminate against any person or group of persons," while Clause 6 bars field-of-endeavor restrictions. Naming Anthropic, PBC violates Clause 5 on its face—much like revenue-capped AI model licenses we have examined for [Mistral 5 Flash's $1B threshold](/tutorials/mistral-5-flash-benchmark/) and [Ideogram 4.6 dev's $1M commercial cap](/tutorials/ideogram-4-6-dev/), except targeted at one company rather than a revenue bracket.

History shows how sharply that classification affects downstream adoption. The [Apache Software Foundation Third-Party License Policy](https://www.apache.org/legal/resolved.html) sets two baseline criteria for components included in ASF projects: the license must satisfy the Open Source Definition, and it must not impose significant restrictions beyond Apache-2.0. On November 3, 2016, ASF moved Douglas Crockford's MIT-derived JSON License—which added just nine words ("The Software shall be used for Good, not Evil")—onto its prohibited **Category X** list. Downstream friction persisted until `JSON-java` relicensed to the public domain in September 2022 (`20220924` release, tracked in ASF Jira `LEGAL-706`). Under the same rule, ASF projects cannot bundle `MITNC-1.0` code.

### GNU GPLv3 Section 7 compatibility and enterprise license scanners

Copyleft compatibility breaks for a narrower statutory reason inside [GNU GPLv3 Section 7](https://www.gnu.org/licenses/gpl-3.0.txt). Section 7 enumerates six specific non-permissive terms (items a–f: warranty/liability disclaimers, legal notices, marking modified versions, publicity limits, trademark reservations, and indemnification) that may be added to GPLv3 material. Every other non-permissive restriction is classified as a "further restriction" under Section 10: a project may incorporate third-party code carrying a further restriction only if that restriction does not survive conveying under GPLv3. Because `MITNC-1.0` Section 1 mandates that Section 2 survive every redistribution and derivative work—and voids any grant to an Excluded Party—combining `MITNC-1.0` code into a GPLv3 codebase produces mutually contradictory terms.

Automated tooling flags the change immediately. Querying the GitHub REST API on December 22, 2026 shows GitHub's Licensee detector returning `license.key: "other"` and `spdx_id: "NOASSERTION"` for both `the-shop/mitnc` and early Python adopter `delip/autorubric`. In corporate CI pipelines configured with strict SPDX allowlists (`MIT`, `Apache-2.0`, `BSD-3-Clause`, `ISC`), any dependency resolving to `NOASSERTION` or `LicenseRef-MITNC-1.0` fails build gates until legal counsel reviews the custom text. Even non-Anthropic companies that have zero interest in violating Section 2 often decline custom `LicenseRef-` dependencies to avoid legal-review overhead and indemnification risk if an affiliate or contractor accidentally falls under Section 2(a).

| Downstream Target | Result with `MITNC-1.0` | Concrete Mechanism |
|---|---|---|
| **OSI Open Source / FSF Free Software** | Not compliant | Violates OSD Clause 5 (names Anthropic, PBC) and implicates Clause 6 |
| **GNU GPLv3 projects** | Incompatible | Section 1 forces Section 2 to survive conveying, violating GPLv3 Section 7's bar on surviving "further restrictions" |
| **Apache Software Foundation projects** | Blocked (Category X) | ASF criteria require OSD compliance and no restrictions beyond Apache-2.0 (same rule applied to JSON License in 2016) |
| **GitHub Licensee & enterprise SCA** | `Other` / `NOASSERTION` | Unrecognized custom license triggers allowlist failures and manual legal review |
| **Permissive proprietary or MIT apps (non-Anthropic)** | Permitted with flow-down | Allowed under Section 2(c), provided downstream notices preserve Section 2 and no pass-through occurs |

## MIT No Claude license enforceability: EU DSM Article 4(3) vs US fair use {#mitnc-enforceability}

The MIT No Claude license carries stronger statutory footing in the European Economic Area than in the United States, because EU Directive 2019/790 Article 4(3) recognizes machine-readable text-and-data-mining opt-outs while U.S. courts evaluate model training on lawfully accessed works under fair use before copyright license restrictions take hold.

This jurisdictional divide is the central legal question around `MITNC-1.0`—and it mirrors the broader legal boundary we documented in [our breakdown of AI-generated code copyright](/tutorials/ai-generated-code-copyright/). A copyright license only controls acts that would otherwise constitute copyright infringement. When a party uses a copyrighted work in a way that statute exempts from copyright liability, withholding a copyright license does not automatically create an infringement claim.

- **European Economic Area (EU Directive 2019/790 Article 4(3)):** Article 4 of the EU Copyright in the Digital Single Market (DSM) Directive establishes a copyright exception for commercial text and data mining (TDM) on lawfully accessible works. However, Article 4(3) withdraws that exception whenever the rightholder has "expressly reserved" the use in an appropriate manner—and Recital 18 states that for online content, appropriate reservation means machine-readable means such as metadata or website terms. `MITNC-1.0` Section 2 explicitly invokes Article 4(3), though on a public GitHub repository a plain-text `LICENSE` file alone is weaker than pairing it with machine-readable crawler controls on self-hosted documentation or datasets.
- **United States (fair use and contract privity):** In *Bartz et al. v. Anthropic PBC*, No. 3:24-cv-05417 (N.D. Cal. June 23, 2025), Judge William Alsup ruled on summary judgment that Anthropic's training of LLMs on lawfully acquired books was "spectacularly" transformative **fair use** (while separately finding that retaining pirated book copies in a central library was infringing). Although *Bartz* addressed books rather than public GitHub code repositories, the underlying legal principle applies directly to `MITNC-1.0`: if U.S. courts treat training on publicly accessible source code as fair use, a unilateral copyright carve-out inside a `LICENSE` file cannot override fair use on copyright grounds alone. Enforcing Section 2 as a **contract** instead requires mutual assent (privity)—which is straightforward in clickwrap API agreements or enterprise contracts, and far harder to establish against an automated web scraper reading a public GitHub URL without agreeing to terms.

Where `MITNC-1.0` *does* bite cleanly in the United States is **non-fair-use copying and product integration**. If Anthropic employees directly vendor, redistribute, or bundle an `MITNC-1.0` library, benchmark harness, or dataset inside an Anthropic commercial product or customer-facing agent—acts that fall squarely outside fair use—Section 2 leaves Anthropic with zero license defense.

## MITNC-1.0 loopholes: Claude Code end users, funded evals, and no sunset clause {#mitnc-loopholes}

Three practical gaps sit inside `MITNC-1.0` commit `c60939f`: independent developers may still run `MITNC-1.0` code through Claude Code for non-Anthropic work, third-party labs funded by Anthropic to return only benchmark scores sit in an ambiguous boundary, and the license text contains no sunset clause if Anthropic later reverses its pretraining policy.

Developers who inspected the repository immediately surfaced these edge cases across open GitHub issues and pull requests:

- **Independent developers using Claude Code (Section 2(c)):** Section 2(c) explicitly states that nothing in Section 2 "restricts independent third-party licensees from using the Work with their own chosen tools or services for their own non-Anthropic purposes," while adding that such use grants Anthropic no rights to retain, train on, or distill from the Work. In practice, an independent developer editing an `MITNC-1.0` repository inside Claude Code is not breaching `MITNC-1.0`—and enterprise Claude configurations with zero-data-retention policies (see our analysis of [Anthropic's ZDR safeguard controls](/tutorials/enterprise-frontier-safeguards/)) are built around non-training terms anyway. Community pull requests `#4` and `#89` (`MITNC-Strict-1.0`) proposed prohibiting user-directed Claude processing altogether, but neither was merged into `main`.
- **Anthropic-funded third-party evaluations (Issue `#7`):** Section 2(a)(ii) excludes contractors and agents acting "at the direction of" Anthropic, yet GitHub issue `#7` highlighted a narrower scenario: an independent research partner receives funding or compute credits, runs an `MITNC-1.0` benchmark on its own machines using its own methods, and sends Anthropic only aggregate scores without transferring the code. Proving agency or direction in that chain is legally murky.
- **No sunset or revocation mechanism (PR `#107`):** Anthropic framed its December 18, 2026 announcement around compute multipliers—algorithmic breakthroughs where three 2× efficiency gains compound to an 8× reduction in compute—and noted that its six-week pretraining delay and 14-day internal waiting period are voluntary while it advocates for 60–90 day statutory rules. Even if Anthropic lifts public pretraining blocks in a future model generation, `MITNC-1.0` has no policy-triggered sunset clause (PR `#107`, which proposed Section 2(e) to restore standard MIT terms if Anthropic changed course, was closed unmerged). Any release tagged under `MITNC-1.0` stays permanently non-OSI unless every copyright holder agrees to relicense.

## How to apply MITNC-1.0 safely: SPDX metadata, forks, and robots.txt {#how-to-apply-mitnc}

To adopt `MITNC-1.0` without breaking package managers or infringing upstream licenses, declare `LicenseRef-MITNC-1.0` (never bare `MITNC-1.0`) in SPDX-validated manifests, restrict `MITNC-1.0` strictly to copyright you own on forks, and recognize that `robots.txt` blocks apply only to self-hosted domains rather than GitHub.

### SPDX LicenseRef-MITNC-1.0 setup for Python, npm, and Cargo

Under [SPDX 3.0.1 Annex B](https://spdx.github.io/spdx-spec/v3.0.1/annexes/spdx-license-expressions/), licenses absent from the official SPDX License List must use the `LicenseRef-[idString]` form. Putting bare `MITNC-1.0` into strict manifest fields fails registry validation on PyPI, npm, and crates.io:

| Ecosystem | Manifest File | Valid Configuration | Constraint |
|---|---|---|---|
| **Python (PEP 639)** | `pyproject.toml` | `license = "LicenseRef-MITNC-1.0"` + `license-files = ["LICENSE"]` | Bare `MITNC-1.0` rejected by PEP 639 SPDX parsers |
| **Node / TypeScript** | `package.json` | `"license": "SEE LICENSE IN LICENSE"` | npm validates SPDX expressions; `SEE LICENSE IN <file>` points to root `LICENSE` |
| **Rust (Cargo)** | `Cargo.toml` | `license-file = "LICENSE"` | Remove the `license = "..."` key; Cargo treats `license` and `license-file` as mutually exclusive |
| **Self-hosted docs / datasets** | `robots.txt` | Disallow `ClaudeBot`, `Claude-Web`, `Claude-User`, `Claude-SearchBot`, `anthropic-ai` | Governs your own domain only; `robots.txt` has no effect on GitHub-hosted repositories |

*Source: `the-shop/mitnc` `README.md`, SPDX 3.0.1 Annex B, and Python Packaging User Guide (PEP 639).*

### How to apply MITNC-1.0 on a forked MIT repository (`delip/autorubric`)

A common mistake when adopting custom source-available licenses is overwriting an entire forked repository's `LICENSE` file. You can apply `MITNC-1.0` only to code, prose, weights, or datasets for which you hold copyright or relicensing authority; stripping upstream MIT, Apache-2.0, BSD, or GPL notices violates the upstream license.

Early adopter [`delip/autorubric`](https://github.com/delip/autorubric) (a Python LLM-as-a-judge evaluation library that switched in v1.9.2 on December 19, 2026) illustrates the legally clean boundary for a hard fork. Because `AutoRubric` forked from the MIT-licensed `rubric` library at v1.2.8 (commit `9d57ade`), its `LICENSE` file explicitly scopes `MITNC-1.0` to post-fork modifications and new contributions copyright Delip Rao (2025–2026), reproduces the original MIT License of The LLM Data Company for all v1.2.8-and-earlier code in the same file, and declares `license = "LicenseRef-MITNC-1.0"` with `license-files = ["LICENSE"]` in `pyproject.toml`.

Before copying that pattern onto your own project, check three operational questions:

1. **Will downstream GPLv3, Apache, or enterprise SCA users need your library?** If adoption by large engineering teams or ASF/GPL projects matters to your roadmap, switching from `MIT` to `LicenseRef-MITNC-1.0` introduces real dependency-graph friction—an automatic `NOASSERTION` flag on GitHub and allowlist failures—for every non-Anthropic downstream user.
2. **Are you publishing model weights, benchmarks, or research prose rather than a shared software library?** Datasets, evaluation suites, and standalone research repositories rarely sit inside GPLv3 or ASF software dependency trees, making `MITNC-1.0`'s ecosystem cost much lower there than on a core npm, PyPI, or Cargo utility.
3. **Do you have contributor agreements or sole ownership?** If external contributors submitted PRs under `MIT` without a Contributor License Agreement (CLA), you cannot unilaterally relicense their past commits to `MITNC-1.0`; apply any license change prospectively and keep historical notices intact.

Related analyses of AI model licensing, copyright boundaries, and frontier safeguards are indexed on the [AgentsPulse home page](/).

## References {#references}

1. Mladen Lotar / The Shop, [*MIT + NO CLAUDE License (MITNC-1.0)*](https://github.com/the-shop/mitnc) (`LICENSE` and `README.md`, commit `c60939f`, December 19, 2026).
2. Sam McCandlish / Anthropic, [*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research) (December 18, 2026).
3. Open Source Initiative, [*The Open Source Definition*](https://opensource.org/osd) (Clauses 5 & 6, accessed December 22, 2026).
4. Free Software Foundation, [*GNU General Public License, Version 3 — Section 7 (Additional Terms)*](https://www.gnu.org/licenses/gpl-3.0.txt) (June 29, 2007).
5. European Parliament and Council, [*Directive (EU) 2019/790 on copyright and related rights in the Digital Single Market*](https://eur-lex.europa.eu/eli/dir/2019/790/oj) (Article 4(3) & Recital 18, April 17, 2019).

