---
layout: article-sky
article_variant: research-review
lang: en
title: "Claude Conjectures Architecture: 50x Scaling, Wet-Lab Hit Rates, and VIA-align Limits"
seo_title: "Claude Conjectures: Architecture, 50x Scaling & Lab Audit"
description: "Audit of Claude Conjectures: 2.3M-lead agent funnel, 50x model scaling, 4 cell-free hit rates, Methods caveats, VIA-align security, and $100M grants."
keywords: "claude conjectures, anthropic conjectures, claude conjectures biology, claude conjectures grant, claude conjectures genome gazing"
tags: [anthropic, claude, ai-for-science, multi-agent, bioinformatics]
categories: [ai-for-science]
permalink: /tutorials/claude-conjectures/
thumbnail: "/images/claude-conjectures/cover.jpg"
og_image: "/images/claude-conjectures/cover.jpg"
date: 2026-12-18
last_modified_at: 2026-12-18
author_name: "AgentsPulse Editorial Team"
cover_alt: "Anthropic genome gazing scientific illustration showing raw soil-virus DNA and an eight-letter codon paired with a two-anticodon-arm tRNA"
cover_width: 1280
cover_height: 720
zoomable_images: true
review_eyebrow: "Architecture, scaling & experimental audit"
research_scope: "Anthropic announcement (Dec 17, 2026) · 52-page technical paper Scaling agentic discovery reveals anomalous biological phenomena (Yoon et al., Dec 17, 2026) · anthropics/via-align v0.3.1 README and METHODS.md · conjectures.claude.com grant terms and mgdb connector docs · Nature News (Dec 17, 2026) and Hacker News discussion (#50938868), verified December 18, 2026"
scope_note: "We did not run private wet-lab assays or re-execute the 2.27M-structure all-by-all VIA-align cluster job. Quantitative figures come directly from Anthropic's 52-page technical paper, the open-source VIA-align v0.3.1 README, and published legal and connector documentation, with all vendor-reported benchmarks, internal unreleased models, and Methods exclusions explicitly separated."
dek: "Anthropic's Claude Conjectures pipeline compresses 2.3 million AI-generated leads across 601 billion raw DNA bases and 2.6 trillion protein pairs into 270 public biology conjectures—yet 75% came from an unreleased internal model, only four have cell-free biochemical support (none in living organisms), and the technical paper discloses provisional patents alongside post-hoc exclusions on its spotlight claims."
key_takeaways:
  - "Three multi-agent campaigns—genome gazing across 601B raw DNA bases, FLSHclust repeat-array mining, and an agent-built VIA-align search across 2.6 trillion protein pairs—generated ~2.3 million unique leads, narrowing through automated grading and 17 human scientists to 270 public conjectures."
  - "In 24-hour unsupervised benchmarks across six Claude models, top-rated leads per billion output tokens scaled roughly 50-fold with capability index (AECI), and a 100-agent Model 7 swarm matched an estimated two months of single-agent output—though Model 7 remains unreleased and graded all runs."
  - "Anthropic's four experimentally supported hits all rest on cell-free or purified biochemical assays, not living organisms: E. coli EbgA+EbgC hydrolyzed Gal-Hyl, 4 of 24 FRIDGE orthologs cleaved target DNA, 3 of 12 coral nucleases degraded phage DNA, and 5 of 5 animal inteins spliced—with provisional patents filed on FRIDGE and Ebg."
  - "Materials and Methods (pp. 37–41) record material caveats across the six untested spotlight conjectures, including excluded codon-discordant mass spectra on the candidate 23rd amino acid, 0/27 held-out hits on Mucorales ring swarms, and non-held-out alignment selection on Wolbachia repeat proteins."
  - "VIA-align v0.3.1 (Apache 2.0) runs up to 380x faster per pair than DALI on CPU, yet ships unmaintained with no prebuilt binaries, requires Linux glibc + g++ 11+ + mkdssp >=4.3 and ~200 GB RAM at full AlphaFold scale, and disables stack protector, FORTIFY, and PIE—requiring sandboxing on untrusted files."
article_toc:
  - id: "claude-conjectures-architecture"
    label: "3-Campaign Discovery Funnel"
  - id: "claude-conjectures-benchmarks"
    label: "50x Scaling & Swarm Benchmarks"
  - id: "claude-conjectures-biology-results"
    label: "4 Wet-Lab Assays vs 6 Caveats"
  - id: "via-align-mgdb-engineering-audit"
    label: "VIA-align & mgdb Audit"
  - id: "claude-conjectures-grant-terms"
    label: "$100M Grant Terms & Debate"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/biobasicsbench/"
    title: "BioBasicsBench: How OpenAI Tests AI Agents on Wet-Lab Data"
    description: "Contrasting Anthropic's open-ended hypothesis discovery with wet-lab analysis benchmarks."
  - url: "/tutorials/alphagenome-2/"
    title: "AlphaGenome 2 vs AlphaGenome 1: What Changed and How to Use It"
    description: "Specialist genomic sequence modeling versus Anthropic's raw-DNA genome gazing with general LLMs."
  - url: "/tutorials/vercel-board-agent-swarms/"
    title: "Vercel Board Architecture: How Leases, Tasks and Watchers Run Agent Swarms"
    description: "Multi-agent coordination primitives compared with Anthropic's 100-agent discovery teams."
---

**Claude Conjectures**—launched by Anthropic on December 17, 2026 alongside the 52-page technical paper *Scaling agentic discovery reveals anomalous biological phenomena* and widely searched as **Anthropic Conjectures**—shows that autonomous LLM agent fleets can compress public genomic and structural archives into **270** scientist-curated biological leads, while shifting the true scientific bottleneck onto wet-lab validation, statistical discipline, and deployment tooling.

Inspecting the paper's Methods (pages 29–41), the `anthropics/via-align` repository, and the Exploration Grant legal terms exposes four operational gaps absent from launch-day headlines. An unreleased internal model (`Model 7`) generated **~75%** of the 270 conjectures and graded every 24-hour scaling benchmark. All four experimentally backed hits rely on purified enzyme or cell-free biochemical assays—none has been confirmed in a living organism—with ortholog hit rates of **4/24** on FRIDGE nucleases, **3/12** on coral nucleases, and **5/5** on animal inteins, alongside provisional Anthropic patent filings on FRIDGE and Ebg. Meanwhile, the Methods appendix documents post-hoc exclusions and unblinded screens across the six untested spotlight conjectures, and the Apache-2.0 **VIA-align** v0.3.1 aligner ships unmaintained with stack protection, FORTIFY, and PIE disabled for speed.

## Claude Conjectures architecture: genome gazing, FLSHclust, and VIA-align funnel {#claude-conjectures-architecture}

The **Claude Conjectures** discovery pipeline runs thousands of Claude agents across three data tiers—raw DNA sequences, a published repeat-cluster dataset, and an agent-built all-by-all protein structure index—compressing roughly **2.3 million** unique leads into **331,000** flagged candidates, **~60,000** forum posts, **~2,000** human-engaged threads, and **270** curated conjectures.

| Campaign tier | Starting corpus | Agent workflow | Leads produced | Notable output |
|---|---|---|---|---|
| **1. Raw sequence (Genome gazing)** | 533,564 genomes & contigs; 15.4M windows up to 64 kb (**601B** distinct bases) | Read raw DNA + ORFs without tools or organism names at extra-high effort -> 280M observations -> top 1.5% checked up to 4 h each -> 4.2M reports (3.8M unrefuted) | **~2.1M** unique leads (estimated from 1.23M merges at 62% sampled accuracy) | *E. coli* `ebg` Gal-Hyl substrate; candidate 23rd amino acid; 8-letter codons |
| **2. Processed genomics (FLSHclust)** | 127,994 repeat-associated protein clusters (Altae-Tran et al., *Science* 2023) | Reviewed ~100,000 clusters with up to 10 kb flanking DNA; predicted AlphaFold2 structures for 3,196 unknown families | **~7,600** leads | **FRIDGE** dual-guide RNA-guided endonucleases |
| **3. Agent-built index (VIA-align)** | 2.27M protein structures (mostly AlphaFold DB cluster reps) | Claude agents built VIA-align -> screened **2.6 trillion** pairs -> 19.5B (<1%) aligned -> top 5B scanned | **73,000** leads | Coral restriction-like nucleases; animal Polinton self-splicing inteins |

<img src="/images/claude-conjectures/agentic-discovery-funnel.webp" alt="Anthropic technical paper Figure 1 showing the three-campaign Claude Conjectures discovery funnel from 2.3 million unique leads across genome gazing, FLSHclust, and VIA-align down to 270 conjectures and 4 validated findings" width="1440" height="1315" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Figure 1 from Anthropic's technical paper (Yoon et al., Dec 17, 2026): the three data campaigns feed a shared agent search, ranking, and human-curation funnel yielding 270 public conjectures and four biochemically tested findings.*

### Claude Conjectures genome gazing and multi-agent triage

Each campaign operated inside a code sandbox stocked with standard bioinformatics binaries, public sequence archives, and Anthropic's internal metagenomic database (`mgdb`). Agents received high-level mandates to find anything novel or anomalous that would revise biological understanding or yield a molecular tool.

- **No-tool raw DNA pattern recognition ("genome gazing").** During weeks 3 through 11, an early version of Mythos 5.2, two internal models, and (from week 8) internal Model 7 read up to 64,000-base windows alongside open reading frames without calling external annotation programs or seeing organism names. Purpose-built genomic foundation models such as [AlphaGenome 2](/tutorials/alphagenome-2/) target variant-effect prediction through dedicated DNA architectures; Anthropic's genome gazing instead tests how far general text-reasoning models go on raw nucleotide sequences alone.
- **Cross-campaign collaboration and automated red-teaming.** Separate tool-equipped agents spent up to four hours checking each top-1.5% observation against sequence databases, predicted folds, and open literature, classifying leads as known, new variants, new family members, or categorically new. Peer agents attempted to reproduce calculations and scored significance on a 1–5 rubric before posting ~60,000 leads to an internal forum—an estimate extrapolated from sampling, as was the ~2,000 human-engaged count (paper Methods, p. 31).
- **Human bottleneck at the final mile.** Seventeen Anthropic scientists reviewed roughly **690** highest-ranked leads, pressed agents to narrow overbroad claims to match available evidence, and selected the **270** conjectures released at `conjectures.claude.com`. Even with automated triage eliminating >97% of raw leads before human eyes saw them, human review remained the rate-limiting step before wet-lab selection.

## Claude Conjectures benchmarks: 50x model scaling and 100-agent swarm speed {#claude-conjectures-benchmarks}

In Anthropic's controlled 24-hour unsupervised campaigns across six Claude models, top-rated leads (rubric score 4–5) per billion output tokens rose roughly **50-fold** exponentially with capability index (AECI), while scaling a **Model 7** team to **100** coordinated agents compressed an estimated **two months** of single-agent discovery into **24 hours**.

| Model (controlled 24h & component evals) | Exon junctions found (35 post-cutoff genomes, no tools) | Genetic systems named (post-cutoff bioRxiv loci) | Rederivation: central claim stated (270 conjectures) | Rederivation: >=90% of all claims recovered | Release status |
|---|---|---|---|---|---|
| **Claude Opus 5** | **25%** | **26%** | Unprinted (above Opus 4.6 in Fig. 4j) | Unprinted | Publicly released baseline |
| **Claude Mythos 5.2** | Unprinted (below Model 4 in Fig. 2f) | Unprinted (below Model 4 in Fig. 2g) | **91%** | **53%** | Commercial / LSVP tier |
| **Internal Model 4** (weeks 1–7) | Unprinted (close to Model 7 in Fig. 2f) | **47%** | **97%** | **79%** | Internal unreleased |
| **Internal Model 7** (weeks 8–11) | **96%** (matches Evo 2 finder) | **66%** (above pooled specialist tools) | **99.7%** (1 of 270 without data) | **89%** | Internal unreleased |

*Source: Anthropic technical paper (pp. 5–6, 11–12, 32–37). All benchmark numbers above are vendor-reported.*

<img src="/images/claude-conjectures/scaling-model-and-team-size.webp" alt="Anthropic technical paper Figure 4 showing 24-hour unsupervised agent campaigns across six models, 50-fold top-rated leads per billion tokens scaling against AECI, team-size time equivalence, and blinded rederivation heatmap over 270 conjectures" width="1427" height="1356" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Figure 4 from Anthropic's technical paper (Yoon et al., Dec 17, 2026): Model 7 dominates all three dataset tiers in 24-hour unsupervised runs (b–f), drives the ~50x yield jump per billion tokens (g), compresses single-agent months into one day at 100 agents (h), and recovers central claims in 99.7% of blinded rederivation attempts (j–k).*

Four measurement details in Methods matter before treating those curves as plug-and-play biology benchmarks:

1. **Production jump vs. confounding changes.** Switching the live campaigns from Model 4 (weeks 1–7) to Model 7 (weeks 8–11) doubled the share of flagged leads rated 3 or higher (from 15% to 30%, Fig. 2d), lifted top-rated leads per billion tokens roughly **10x**, and generated **~75%** of all 270 conjectures in four weeks. Yet Methods (p. 31) explicitly notes the two production periods also differed in datasets, prompts, and agent counts, and weekly token-yield tracking covered only dated-token sessions (57% of top-rated leads, excluding genome gazing). The clean comparison therefore comes from the 24-hour controlled runs, not the production time series.
2. **Self-grading and circular validation risk.** Every controlled 24-hour run—spanning 1, 10, 30, and 100 agents working offline with 4.9 million PubMed Central articles, coordinated via shared message/lead/code stores akin to multi-agent harnesses analyzed in [our Vercel Board swarm architecture review](/tutorials/vercel-board-agent-swarms/) and Anthropic's [Claude Fable 5.2 scaling work](/tutorials/claude-fable-5-2/)—was graded by **Model 7** itself. Anthropic ran cross-model regrading checks (Supplementary Fig. 7h–i) showing the Model 7 lead over Mythos 5.2 held across other Claude judges, yet all judges come from the same model family. As University of Chicago sociologist James Evans cautioned in *Nature* (Dec 17, 2026), AI systems remain prone to seeing spurious connections and cross-validating each other for reasons unrelated to experimental truth.
3. **Extrapolated team-scaling ratios.** The headline equivalence—matching 24 hours of 100 Model 7 agents takes **~6 days** with 30 agents, **~2 weeks** with 10 agents, and **~2 months** with 1 agent—is extrapolated from longer Model 7 runs (54 to 124 hours) under three growth-rate models, with no 60-day single-agent run actually executed (Methods, p. 37).
4. **Blinded rederivation vs. memorization.** In the rederivation benchmark (20 attempts per conjecture, up to 15 hours and 1M output tokens each, species names and accessions stripped, judged by Claude Mythos 5), withholding the sequence data collapsed Model 7's central-claim recovery to **1** of 270 conjectures—evidence of data-driven reasoning over training-set recall, even though Anthropic notes *Ebg* and *FRIDGE* predated Model 7's training cutoff. Also note a test asymmetry in the raw-DNA genetic-system benchmark (pp. 32–33): public Opus, [Claude Opus 5.5](/tutorials/claude-opus-5-5-pricing/), and Mythos runs had the biological safety filter disabled and received continuation prompts past 160k tokens, whereas internal Models 4 and 7 ran with all safety filters active and no continuation prompt.

## Claude Conjectures biology results: 4 cell-free validations vs 6 untested caveats {#claude-conjectures-biology-results}

Across 270 published **Claude Conjectures biology** entries, Anthropic reports preliminary experimental support for **four** conjectures—all measured in purified enzyme or PURExpress cell-free systems, with zero living-organism confirmations—while its six spotlight untested conjectures carry explicit post-hoc exclusions and sampling caveats in Materials and Methods (pages 37–41).

### Wet-lab hit rates and patent disclosures on the 4 verified hits

| Verified conjecture | Discovery campaign | Biochemical assay | Observed hit rate | Scope limit & IP disclosure |
|---|---|---|---|---|
| ***E. coli* `ebg` operon (50-yr mystery)** | Genome gazing (week 3, pre-Model 7) | Purified EbgA + EbgC incubated with 10 mM galactosyl-hydroxylysine (Gal-Hyl); thin-layer chromatography | Cleaved Gal-Hyl substantially faster than LacZ, EbgA alone, or catalytic mutant E512Q | Purified enzyme TLC only; **provisional patent filed by Anthropic** (p. 28) |
| **FRIDGE RNA-guided nucleases** | FLSHclust (week 2, pre-Model 7) | PURExpress cell-free expression + 60-bp dual-dye DNA duplex | **4 of 24** assayable orthologs (26 attempted, 2 unassayable) cleaved both strands (>10% threshold) at predicted 8-bp site; RuvC mutants abolished cleavage | **16.7%** ortholog activity in cell-free system; no in-vivo editing shown; **provisional patent filed by Anthropic** (p. 28) |
| **Coral restriction-like nucleases** | VIA-align (week 7, pre-Model 7) | PURExpress cell-free expression (unpurified/unquantified) + lambda & ΦX174 phage DNA | **3 of 12** stony coral proteins degraded phage DNA; catalytic mutants did not | **25%** active in cell-free screen; physiological role in corals remains unknown |
| **Animal Polinton inteins** | VIA-align (week 9, Model 7) | PURExpress cell-free SNAP-tag–intein–GFP splicing reporter on SDS-PAGE | **5 of 5** spliced; C-terminal Asn-to-Ala catalytic mutants gave zero spliced product | **100%** reporter splicing in cell-free extracts; homing/gene-drive behavior in live animals untested |

<img src="/images/claude-conjectures/experimental-validation-assays.webp" alt="Anthropic technical paper Figure 3 showing biochemical validation data for four conjectures: Ebg thin-layer chromatography, FRIDGE dual-guide cleavage gels, coral nuclease phage DNA digestion, and animal Polinton intein SDS-PAGE splicing reporters" width="1438" height="1353" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Figure 3 from Anthropic's technical paper (Yoon et al., Dec 17, 2026): biochemical validation across E. coli Ebg (a–b), FRIDGE dual-guide RNA-guided nucleases (c–e), stony coral restriction-like nucleases (f–h), and animal Polinton self-splicing inteins (i–k).*

Two structural facts stand out from those four experiments. First, **experimental throughput trails model generation by months**: three of the four biochemically validated hits originated in weeks 2–7 under older models before Model 7 came online, while none of the four has yet been confirmed in a living organism (*Nature*, Dec 17, 2026). That physical bottleneck separates wet-lab biology from formally verifiable domains like [Lean theorem proving](/tutorials/riemann-hypothesis-lean-proof/) or software testing—an issue also surfaced in [our BioBasicsBench audit](/tutorials/biobasicsbench/) and [CellGemma evaluation](/tutorials/cellgemma-model/), where computational proxies diverge from wet-lab outcomes. Second, while Anthropic waives IP over outside grantees' work, page 28 of the paper explicitly discloses that **Anthropic filed provisional patent applications on FRIDGE and Ebg**—the two highest-commercial-potential findings it tested in-house.

### Methods audit of the 6 spotlight untested conjectures

Anthropic highlights six Model 7–era conjectures awaiting wet-lab verification. Reading the Methods appendix alongside the headline claims clarifies exactly how much uncertainty outside labs inherit when choosing a conjecture to test:

- **Candidate 23rd amino acid (homocysteate at GAA in soil Solirubrobacterales).** Agents found >100 unique GAA-encoded peptide positions matching homocysteate's mass (`+35.967 Da` over glutamate) across four public soil metaproteomes. *Methods caveat (p. 38)*: After manual inspection, "dozens [of matches] that were discordant with the codon and one contrary test were excluded" before counting remaining sites by codon.
- **Guide-RNA-assembled mitochondrial mRNAs (marine flagellate 10D).** Overlapping ~35-nt guide RNAs from ~800-bp minicircle-like DNAs tile >500 codons of `cox1` with no conventional gene detected across 940 million seawater metagenome reads. *Methods caveat (p. 38–39)*: 43 mRNA fragments inconsistent with guide assembly were excluded, and 5'-leader-to-internal junctions occurred at equal frequency in control mRNAs that had neither guides nor detectable genes.
- **1- and 2-nucleotide exon arrays (peritrich ciliates).** Long-read assemblies across three ciliate species carry ~700 genes with short-exon arrays where only the `TGA` stop codon is depleted in the spliced frame. *Methods caveat (p. 39)*: Splicing quantification kept only exact-match reads (~10% of reads, yielding 1,338 reads across 94 arrays).
- **Shark GPR139-like olfactory receptors.** Transcripts exceed the four classic vertebrate olfactory receptor families by 24–42x across five olfactory RNA-seq samples from three shark species. *Methods caveat (p. 39)*: Including two nose-enriched MS4A-like genes pushed the GPR139-like transcript share below half in three of six tested species.
- **Wolbachia repeat proteins as a candidate natural base editor.** C-to-T changes appear in 80% of moth/butterfly species carrying the repeat gene versus 8% without, and a fitted residue-to-base cipher predicts 58–70% of target bases versus a 31% control (TAL effector baseline: 72%). *Methods caveat (p. 40)*: Best-fitting alignments were selected using **all sites including those later held out**, and the proteins contain no known deaminase domain.
- **Mucorales DNA ring swarms.** Hundreds of capsid-free circular DNAs carrying 15 of 19 giant-virus core genes appear in 235 of 1,101 surveyed mold strains and persist across >=10 spore generations in one lineage. *Methods caveat (p. 40)*: The 1,101-strain survey was unblinded, and **0 of 27** held-out strains screened positive.

## VIA-align and mgdb engineering audit: 200 GB RAM, build limits, and security {#via-align-mgdb-engineering-audit}

Alongside the catalog, Anthropic released two bioinformatics tools—the open-source **VIA-align** v0.3.1 protein-structure aligner (`github.com/anthropics/via-align`, Apache 2.0) and the **mgdb** MCP connector (`https://mgdb.mcp.claude.com/mcp`, indexing **>15 billion** proteins)—each carrying clear deployment constraints documented in their technical READMEs.

<img src="/images/claude-conjectures/via-align-benchmarks.webp" alt="Anthropic technical paper Supplementary Figure 3 comparing VIA-align five-stage pipeline, accuracy on ECOD and Pfam held-out pairs, active-site alignment, and CPU runtime against DaliLite, Foldseek, TM-align, and LoL-align" width="1428" height="1351" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Supplementary Figure 3 from Anthropic's technical paper (Yoon et al., Dec 17, 2026): VIA-align pairs a learned residue encoder (<1% pair screening pass rate) with DALI distance-matrix domain alignment and transitive third-chain refinement ("via").*

### VIA-align v0.3.1: fast DALI accuracy, strict Linux build, sandbox mandatory

| Engineering dimension | Measured / documented specification (`via-align` v0.3.1) | Operational implication |
|---|---|---|
| **Accuracy vs. DALI** | Held-out at 1% FPR: **41.5%** shared domains on hard ECOD (DALI **36.1%**), **83.8%** on easier Pfam (DALI **76.6%**); 248 unseen hard pairs: `+2.3` pts (95% CI `−4.4` to `+10.4`, statistically comparable) | Preserves domain-level detection inside long multidomain chains where whole-chain TM-align degrades |
| **Speed & memory** | **~380x** less CPU/pair than DALI (**~84x** incl. prep); 1,480 AF models: `1.85 s` unindexed / `0.16 s` indexed (`62 MB` RAM); 2.27M AF DB: `~10 s` search + `~10 s` align on 16 threads | Full 2.27M database needs **~200 GB RAM** (`95 + 51 GB` files; index `35–42 kB/chain`); `allvsall` >100k chains needs `--max-hits` or RAM is unbounded |
| **Build & OS support** | Linux glibc (x86-64/ARM64), **g++ 11+** (no clang), `make`, `zlib`; requires **mkdssp >=4.3** (`conda-forge dssp` 4.6; Ubuntu 24.04's `4.2` fails); macOS untested | **Unmaintained research artifact**—no prebuilt binaries, no conda package, no PRs accepted |
| **False positives & misses** | Order/set-dependent scores (`63–76%` rows change blocks unless `--adjust off`); ~1 in 4 high-Z helical hits can be chance; missed **28 of 91** long helical membrane pairs (`Z >= 10`) in 2.27M all-vs-all | Inspect superpositions on all-alpha/helical hits; use `--exhaustive` (`5–6 min` on 2.27M) for membrane families |
| **Security hardening** | Compiled **without stack protector, FORTIFY, or PIE**; vector code reads/writes slightly past buffers; no security response team | **Sandbox mandatory** before parsing untrusted PDB/mmCIF files or downloaded databases |

### mgdb connector: 15B proteins via MCP, no bulk open dump

Unlike VIA-align, **mgdb** is not released as a downloadable open-source repository. Anthropic exposes its >15-billion-protein metagenomic index exclusively as a hosted Model Context Protocol (MCP) connector at `https://mgdb.mcp.claude.com/mcp`, letting researchers query protein families, flanking genes, and source samples inside Claude (Free, Pro, Max, Ultra, Team, or Enterprise—and inside Claude Code on paid plans; Team/Enterprise admins must enable it first). Labs wanting offline cluster pipelines can self-host VIA-align inside a Linux container, but genomic neighborhood lookups through mgdb remain coupled to Claude's hosted runtime.

## Claude Conjectures grant terms: $120K cash, $20K indirect cap, and IP rules {#claude-conjectures-grant-terms}

Under the **Claude Conjectures grant** program (up to **$100 million** total, rolling applications with reviews starting the first week of January 2027), each accepted proposal receives **$120,000** in cash plus **$100,000** in Claude credits—with zero IP claim by Anthropic, alongside strict institutional eligibility and overhead rules.

| Grant term | Official rule (`conjectures.claude.com/grant-terms`, effective Dec 17, 2026) | Practical friction for labs |
|---|---|---|
| **Initial award** | **$120,000** cash (includes up to **$20,000** indirect costs; unused indirect shifts to direct research) + **$100,000** Claude credits via AI for Science | $20K cap (~16.7% of total / 20% of $100K direct) falls well below standard 50%+ U.S. university F&A rates, requiring institutional overhead waivers |
| **Eligibility** | U.S. 501(c)(3), U.S. public university under 170(c)(1), or equivalent non-U.S. public/nonprofit research institute; **for-profit companies and individuals ineligible** | Students and postdocs may apply with PI approval only if the host institution receives the funds |
| **Sign-off & Claude plan** | Authorized institutional signatory must sign the Organization Acknowledgement before review; applicant must have **Claude Enterprise or Team Plan** (incl. Team plan for scientists) | Individual Pro/Max accounts do not satisfy the grant eligibility requirement; labs also need Life Sciences Verification Program (LSVP) approval to avoid routine bio-safety refusals |
| **IP & publication** | Grantees own all data and inventions; Anthropic cannot direct experiments or delay publication; public sharing (including null results) within **6 months** unlocks follow-up funding | Open null-result reporting is scientifically strong, though one grant per conjecture creates race pressure on high-interest entries |

Community reaction on Hacker News (577 points, 341 comments within 24 hours) split along that exact boundary. Supporters called the grant pool—direct cash to academic wet labs with zero IP strings and explicit support for null results—a rare flow of AI capital into empirical science. Skeptics pointed to two structural tensions: first, Anthropic used an unreleased internal model (`Model 7`) to generate 75% of the catalog and patented its top two in-house verified hits (`FRIDGE` and `Ebg`), raising concerns about frontier-lab concentration if future catalogs close; second, working biologists reported hitting commercial Claude biology guardrails on routine genetics queries, underscoring why LSVP onboarding is a prerequisite before outside labs can replicate Anthropic's internal agent workflows.

For bioinformaticians and academic PIs evaluating whether to engage with Claude Conjectures today, the actionable path is narrow and concrete: audit a candidate conjecture's Methods caveats and negative controls before budgeting wet-lab reagents, run VIA-align v0.3.1 strictly inside an isolated Linux container with `mkdssp >= 4.5` and `--adjust off` when reproducibility across database subsets matters, and confirm institutional overhead waiver plus LSVP onboarding before filing an Exploration Grant application.

## References {#references}

1. Anthropic — *Introducing Claude Conjectures* (Dec 17, 2026): [https://www.anthropic.com/conjectures](https://www.anthropic.com/conjectures)
2. Peter H. Yoon, Jonah Kallenbach, Tianyi Peng, Raul S. Molina et al. (Anthropic) — *Scaling agentic discovery reveals anomalous biological phenomena* (52 pp., Dec 17, 2026): [https://www.anthropic.com/document/scaling-agentic-discovery-reveals-anomalous-biological-phenomena](https://www.anthropic.com/document/scaling-agentic-discovery-reveals-anomalous-biological-phenomena)
3. Anthropic — *VIA-align v0.3.1 Source Repository and README* (Apache 2.0, Dec 17, 2026): [https://github.com/anthropics/via-align](https://github.com/anthropics/via-align)
4. Anthropic — *Exploration Grant Program Terms & mgdb Connector Documentation* (Dec 17, 2026): [https://conjectures.claude.com/grant-terms](https://conjectures.claude.com/grant-terms)
5. Elie Dolgin (*Nature* News) — *Anthropic releases hundreds of AI biology 'conjectures' — and offers $100 million for testing them* (Dec 17, 2026): [https://www.nature.com/articles/d41586-026-04156-y](https://www.nature.com/articles/d41586-026-04156-y)

