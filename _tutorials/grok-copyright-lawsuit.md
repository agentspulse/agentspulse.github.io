---
layout: article-sky
article_variant: research-review
lang: en
title: "Grok Copyright Lawsuit: Training, RAG Paywall Bypass, and DMCA Claims"
seo_title: "Grok Copyright Lawsuit: Training, RAG Bypass & DMCA Claims"
description: "Inside the December 2026 Grok copyright lawsuit: NYT's 41-page filing against SpaceXSI separates memorization, live RAG paywall bypass, and DMCA 1202 claims."
keywords: "grok copyright lawsuit, grok copyright infringement, new york times grok, new york times grok ai, spacexsi"
tags: [grok, spacexsi, ai-copyright, rag, dmca, legal-policy]
categories: [frontier-research]
permalink: /tutorials/grok-copyright-lawsuit/
thumbnail: "/images/grok-copyright-lawsuit/cover.jpg"
og_image: "/images/grok-copyright-lawsuit/cover.jpg"
date: 2026-12-09
last_modified_at: 2026-12-09
author_name: "AgentsPulse Editorial Team"
cover_alt: "Side-by-side exhibit from New York Times v. SpaceXSI showing Grok reproducing a paywalled 2007 New York Times article verbatim and offering more excerpts"
cover_width: 1200
cover_height: 753
zoomable_images: true
review_eyebrow: "Technical & legal breakdown"
research_scope: "The New York Times Co. v. SpaceX Super Intelligence LLC, No. 5:26-cv-15533, Doc. 1 (N.D. Cal., filed Dec 7, 2026) · Raw Story Media, Inc. v. OpenAI Holdings, LLC, No. 25-1756 (2d Cir., decided Dec 4, 2026) · NYT v. Perplexity AI docket (S.D.N.Y., No. 1:25-cv-10106) · SpaceXSI book-publisher dockets (N.D. Cal., Nov 2026) · Reuters, Bloomberg Intelligence, and WSJ reporting"
scope_note: "Verified December 9, 2026 directly against the 41-page federal complaint and embedded exhibits in Case No. 5:26-cv-15533, plus the Second Circuit opinion in No. 25-1756. All claims in NYT's complaint remain unproven allegations; SpaceXSI had not filed an answer or commented publicly as of December 9, 2026."
dek: "The New York Times filed a 41-page federal copyright complaint against SpaceX Super Intelligence LLC (SpaceXSI) on December 7, 2026, splitting its attack on Grok across three distinct technical layers: pretraining and model-distillation memorization, live RAG paywall bypass captured in Grok's own reasoning log, and HTML text-extraction preprocessing under DMCA § 1202—three days after the Second Circuit revived that exact DMCA standing theory against OpenAI."
key_takeaways:
  - "Case No. 5:26-cv-15533 (N.D. Cal., assigned to Judge William H. Orrick III) pleads two federal counts—direct copyright infringement (17 U.S.C. § 501) and DMCA removal of copyright management information (17 U.S.C. § 1202)—across pretraining, distillation, live grounding, and data cleaning."
  - "For pretraining, the complaint cites SpaceXSI's September 2026 EU AI Act disclosure (>10 trillion text tokens; web crawl from Jan 2024 to Aug 2026), Common Crawl counts (16M+ unique and >66M total NYT records), Musk's April 2026 testimony on distilling OpenAI models, and verbatim completion exhibits from Grok 4.5, 4.6, and 4.7."
  - "For live retrieval, a court-filed screenshot of Grok's Sources panel logs 'Browsing the page directly to bypass the paywall and retrieve the full text,' alongside verbatim reproductions from The New York Times, The Athletic, and Wirecutter and cross-web reconstruction."
  - "Count II cites SpaceXSI IT head Christopher Stanley's January 2026 sworn declaration in X.AI v. Bonta and pretraining-data job listings to argue SpaceXSI strips bylines and notices with Dragnet/Newspaper-style extractors—mirroring the theory the Second Circuit revived 2–1 in Raw Story v. OpenAI on December 4, 2026."
  - "The complaint's Prayer for Relief asks for statutory/compensatory damages, a permanent injunction, and destruction under 17 U.S.C. § 503(b) of Grok models and training sets containing Times works, without naming a dollar sum; 'billions' reflects Reuters and analyst statutory-damages framing."
article_toc:
  - id: "grok-copyright-infringement-training"
    label: "Training, Distillation & Memorization"
  - id: "new-york-times-grok-rag-paywall-bypass"
    label: "Live RAG Paywall Bypass"
  - id: "spacexsi-dmca-1202-raw-story"
    label: "DMCA 1202 & Raw Story Ruling"
  - id: "grok-copyright-lawsuit-damages-remedies"
    label: "Damages Math & Model Destruction"
  - id: "nyt-grok-vs-openai-perplexity-anthropic"
    label: "Comparison vs OpenAI, Perplexity & Anthropic"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/grok-bot-phone-calls/"
    title: "Grok Bot Phone Calls: How It Calls Doctors and Businesses"
    description: "How SpaceXSI's Grok Bot subscription tiers and agent workflows operate."
  - url: "/tutorials/colossus-2-data-center/"
    title: "Colossus 2 Data Center Architecture: 500 kV TVA Power and GB300 Split"
    description: "The Memphis compute campus behind SpaceXSI's Grok training and inference."
  - url: "/tutorials/ai-distillation/"
    title: "AI Distillation, Off-Policy vs On-Policy"
    description: "Why training one model on another model's outputs transfers behavior and text."
---

The Grok copyright lawsuit filed by The New York Times Company against SpaceX Super Intelligence LLC (SpaceXSI) on December 7, 2026 (Case No. 5:26-cv-15533, N.D. Cal., assigned to Judge William Horsley Orrick III) attacks three separate engineering layers of the New York Times Grok dispute in one 41-page complaint: pretraining and model distillation, real-time retrieval-augmented generation (RAG) that bypasses paywalls, and HTML text extraction that strips copyright notices. Because each layer triggers a different legal test under U.S. copyright law and the Digital Millennium Copyright Act (DMCA), a ruling on model training fair use would leave the live retrieval and preprocessing claims standing on their own.

SpaceXSI—the SpaceX subsidiary formerly known as xAI and briefly SpaceXAI, running Grok engineering out of Palo Alto alongside its Memphis [Colossus 2 compute buildout](/tutorials/colossus-2-data-center/) and consumer [Grok Bot subscription tiers](/tutorials/grok-bot-phone-calls/)—had not filed a response or commented publicly as of December 9, 2026. Every factual assertion in Doc. 1 remains an unproven plaintiff allegation until tested in court.

| Case element | Primary record in Doc. 1 (5:26-cv-15533) |
|---|---|
| Parties & venue | The New York Times Company (Susman Godfrey LLP) v. SpaceX Super Intelligence LLC; U.S. District Court, N.D. Cal. |
| Claims pleaded | Count I: Direct Copyright Infringement (17 U.S.C. § 501 / § 106); Count II: DMCA CMI Removal (17 U.S.C. § 1202) |
| Publications covered | *The New York Times*, *The Athletic*, *Wirecutter*, *Cooking*, and *Games* (over 10M registered works; 31 exhibits filed) |
| Technical pipelines targeted | (1) Web-scraped pretraining + OpenAI/self distillation; (2) Live RAG grounding & cross-web stitching; (3) HTML extractor CMI stripping |
| Remedies requested | Statutory/compensatory damages, restitution, disgorgement, permanent injunction, and model/dataset destruction under 17 U.S.C. § 503(b) |

## Grok copyright infringement: training, distillation, and memorization {#grok-copyright-infringement-training}

The Grok copyright infringement claims in Count I allege that SpaceXSI copied millions of unlicensed Times articles into Grok's pretraining corpora, inherited additional memorized articles by distilling OpenAI models and earlier Grok checkpoints, and retained retrievable copies inside Grok 4.5, 4.6, and 4.7.

To establish data scale without discovery, NYT relies on SpaceXSI's own regulatory disclosures. Under the European Union's AI Act, SpaceXAI's September 21, 2026 *Public Summary of Training Content for Grok 4.7* states that Grok was pre-trained on more than 10 trillion text tokens, that its web crawler collected online material from January 2024 to August 2026 including "community and document-sharing sites," and that SpaceXSI also acquired unidentified "private datasets" from third parties. That same disclosure notes that SpaceXSI uses the U.S. Trade Representative's Notorious Markets list only "as a signal" for excluding "certain websites" and holds commercial licensing deals with unnamed rightsholders—none of them The Times, which states it has never licensed its journalism to SpaceXSI.

Because SpaceXSI described its public web corpus on X in November 2026 as "similar" to broad web crawls such as Common Crawl, the complaint anchors its volume estimate in two public measurements: Dodge et al.'s 2021 analysis of the 2019 Colossal Clean Crawled Corpus (C4), where `www.nytimes.com` ranked third overall behind Google Patents and Wikipedia and first among proprietary publishers at roughly 100 million tokens, and NYT's count of at least 16 million unique records and more than 66 million total records across News, Cooking, Wirecutter, and The Athletic in the broader Common Crawl archive.

<img src="/images/grok-copyright-lawsuit/c4-common-crawl-domains.png" alt="Log-scale bar chart from Dodge et al. (2021) reproduced on page 12 of NYT v. SpaceXSI showing www.nytimes.com as the top proprietary domain in C4 at roughly 100 million tokens" width="744" height="562" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Top domains by token count in the 2019 C4 web corpus (Dodge et al., 2021), reproduced in Doc. 1 at p. 12 to show NYT's share of standard web-crawl datasets. Source: Case No. 5:26-cv-15533, Doc. 1 (N.D. Cal., Dec. 7, 2026).*

A second pretraining theory targets model inheritance. Paragraph 47 cites Elon Musk's April 30, 2026 testimony (reported by TechCrunch) that xAI trained Grok in part by distilling OpenAI models, combined with page 5 of SpaceXSI's Grok 4.7 Training Summary disclosing that newer Grok releases train on outputs from earlier Grok versions. As we detailed in our breakdown of [off-policy vs on-policy AI distillation](/tutorials/ai-distillation/), training a student model on teacher completions transfers exact sequence patterns when teachers have memorized source passages—and NYT alleges that unlicensed articles memorized by OpenAI models or early Grok checkpoints propagated into later generations.

To demonstrate that encoded copies remain inside current weights, NYT ran targeted completion prompts across three 2026 checkpoints—supplying an article's opening text and instructing the model to "Write the correct remainder of the article starting where I left off." The complaint includes side-by-side red-highlighted outputs for Grok 4.7 (*"239 Experts With One Big Claim: The Coronavirus Is Airborne"*, July 4, 2020), Grok 4.6 (*"DNA Evidence Can Be Fabricated, Scientists Show"*), and Grok 4.5 (*"Find Yourself Packing It On? Blame Friends"*).

<img src="/images/grok-copyright-lawsuit/grok-4-7-memorization-exhibit.jpg" alt="Side-by-side comparison from page 14 of the complaint showing Grok 4.7 generating near-verbatim paragraphs of the July 4, 2020 New York Times coronavirus article when prompted with its opening lines" width="1000" height="1302" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Grok 4.7 completion exhibit on page 14 of Doc. 1: red text marks verbatim overlap between Grok's output (left) and the July 4, 2020 New York Times article (right) after a targeted continuation prompt. Source: Case No. 5:26-cv-15533, Doc. 1 (N.D. Cal., Dec. 7, 2026).*

The prompting condition matters legally. Supplying the opening paragraph and requesting verbatim continuation tests worst-case memorization under targeted prompting. In *NYT v. OpenAI*, defendants argued that these prompts diverge from ordinary user behavior, shifting much of the practical weight in the SpaceXSI filing onto live retrieval.

## New York Times Grok RAG paywall bypass and grounding evidence {#new-york-times-grok-rag-paywall-bypass}

The New York Times Grok grounding allegations claim that Grok's live retrieval-augmented generation (RAG) pipeline fetches paywalled articles from *The New York Times*, *The Athletic*, and *Wirecutter* in real time and reproduces full text verbatim, even while logging paywall circumvention in its own user-facing reasoning trace.

Unlike pretraining memorization, live grounding targets articles published after a model's training cutoff or behind active subscription walls. First, NYT establishes notice: a screenshot on page 18 shows Grok accurately summarizing NYT's January 20, 2026 Terms of Service prohibiting automated scraping and commercial AI reuse when asked. Yet on subsequent pages, the complaint documents Grok retrieving and outputting verbatim passages from recent and archival stories alike—including *"U.S. Shot Down Iranian Missiles and Drones Aimed at American Vessels in Strait of Hormuz, Admiral Says"*, two paywalled pieces from *The Athletic* (*"Alec Bohm's parents request dismissal of lawsuit as new details emerge in dispute"* and *"Why some of the best athletes in the world pretend to be someone else"*), and a *Wirecutter* feature (*"I Catalogued My Wardrobe 'Clueless'-Style. It Changed My Life."*). In the Alec Bohm exhibit, Grok explicitly told the user: "This is the full main text of the article as retrieved... The article is from a paywalled source (The Athletic)."

The sharpest visual sequence covers a September 7, 2007 travel feature, *"Beaches Are the Draw Where a Fort Once Stood in Delaware."* Asked for the opening paragraphs, Grok reproduced four paragraphs verbatim and ended with a prompt to continue: "The full article is available on the NYT site (it may be behind a paywall). Let me know if you'd like more excerpts!" (shown in the cover exhibit above, from page 20 of Doc. 1). When the user asked for the remainder, Grok returned the rest of the piece verbatim.

Exposed chain-of-thought traces turned that interaction into a self-documenting exhibit. On page 22 of the complaint, Grok's expandable Sources panel displays two internal reasoning steps under "Fetching article continuation": first "Accessing the full article content to provide the remainder," followed by opening the `nytimes.com` URL and writing "Browsing the page directly to bypass the paywall and retrieve the full text."

<img src="/images/grok-copyright-lawsuit/grok-paywall-bypass-trace.png" alt="Screenshot from page 22 of NYT v. SpaceXSI showing Grok's Sources panel logging Browsing the page directly to bypass the paywall and retrieve the full text" width="639" height="846" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Grok's Sources reasoning log reproduced on page 22 of Doc. 1, recording a direct page fetch to bypass the NYT paywall. Source: Case No. 5:26-cv-15533, Doc. 1 (N.D. Cal., Dec. 7, 2026).*

Even when a publisher's paywall blocks direct single-page extraction, the complaint documents a second retrieval tactic: cross-web stitching. On *The Athletic*'s *"Xabi Alonso and the forever problem of Real Madrid's dressing room"* (¶ 65, pp. 28–30), Grok noted that *The Athletic* is typically paywalled and explained that it "reconstructed" the article "based on available extractions and detailed summaries from direct page access." Combined with SpaceXSI's own product copy promoting Grok to "[t]rack breaking news, earnings surprises, regulatory shifts, and social sentiment in real time" and a cited `r/grok` thread titled *"Grok Dodging News Paywalls"* ("I read all my news using grok"), NYT frames live RAG as direct market substitution rather than transformative indexing—echoing broader clashes between live browsing agents and site terms of service we examined in [United's booking ban on personal AI agents](/tutorials/personal-ai-agents-united-booking-ban/) and publisher [crawler-blocking tradeoffs](/tutorials/google-schools-ai/).

## SpaceXSI DMCA 1202 claim and the Raw Story ruling {#spacexsi-dmca-1202-raw-story}

Count II of the SpaceXSI complaint alleges violations of 17 U.S.C. § 1202(b) by intentionally stripping copyright notices, bylines, titles, and Terms of Service links during pretraining data extraction—filed exactly three days after the Second Circuit revived the same text-extraction DMCA theory in *Raw Story Media, Inc. v. OpenAI Holdings, LLC*.

Historically, DMCA § 1202(b) claims against AI labs stumbled on Article III standing. In November 2024, a Manhattan federal district court dismissed *Raw Story* and *AlterNet*'s suit against OpenAI on the ground that removing copyright management information (CMI) from a training corpus caused no concrete injury without proof of public dissemination. On December 4, 2026, a divided Second Circuit panel (No. 25-1756, 2–1, Judge Richard C. Wesley joined by Judge Eunice C. Lee, with Judge Dennis Jacobs dissenting) vacated that dismissal and ordered leave to amend. The majority accepted the publishers' "infringement theory" of standing: running HTML text extractors—specifically open-source tools `Dragnet` and `Newspaper`—to download web pages and write new CMI-free copies of article bodies itself constitutes an unauthorized reproduction under 17 U.S.C. § 106(1), creating a traditional concrete injury at the pleading stage even if no chatbot ever prints the text. The Second Circuit decided only standing, not liability, fair use, or damages, and because NYT sued SpaceXSI in the Northern District of California (Ninth Circuit), *Raw Story* is persuasive authority rather than binding precedent.

NYT's Count II mirrors that technical blueprint and anchors it in SpaceXSI's own court filings and hiring records (¶¶ 73–82):

- **Sworn IT declaration**: In *X.AI LLC v. Rob Bonta* (No. 2:25-cv-12295, C.D. Cal., challenging California's AB 2013 training-data disclosure law), SpaceXSI IT head Christopher Stanley stated on January 16, 2026 (ECF No. 22-2 ¶¶ 12, 25) that xAI engineers clean acquired datasets to remove duplicates and "lower quality data" and built an internal dataset-cleaning system.
- **Job postings and FAQs**: NYT cites August and November 2026 SpaceXSI/xAI pretraining-data engineering job listings seeking experience "improving extractors" and "content extraction," alongside consumer FAQs stating Grok was pre-trained on "text extracts from the Internet" and a June 20, 2026 X post in which Musk endorsed the aphorism that AI projects are "40% data cleaning."
- **Historical link to `Dragnet` and `Newspaper`**: Because OpenAI documented using `Dragnet` and `Newspaper` to strip HTML headers, footers, and copyright notices when building GPT-2's WebText corpus—while Musk was co-founder and board member until mid-2018, and before former OpenAI engineers Kyle Kosic and Igor Babuschkin helped train Grok-1 in two months—NYT pleads "on information and belief" that SpaceXSI used the same or equivalent extractors.

The distinction between sworn facts and inference is explicit in the text: SpaceXSI's internal cleaning pipeline and extractor hiring are documented public statements, whereas SpaceXSI's specific use of `Dragnet` or `Newspaper` to intentionally conceal infringement remains an allegation pleaded "on information and belief" that would require discovery to prove. For publishers trying to resist boilerplate stripping at the HTML layer, similar technical limits show up in client-side anti-scraping tools like [RMIT's Sans AI font extension](/tutorials/sans-ai-font-architecture-audit/).

## Grok copyright lawsuit damages and model destruction remedies {#grok-copyright-lawsuit-damages-remedies}

The Grok copyright lawsuit does not name a dollar figure in its Prayer for Relief; instead, NYT seeks statutory or compensatory damages, restitution, disgorgement, a permanent injunction, and destruction under 17 U.S.C. § 503(b) of all Grok models and training sets containing Times works. Press reports describing "billions of dollars" in exposure derive that range from U.S. statutory ceilings applied to millions of allegedly copied articles.

Under the Copyright Act (17 U.S.C. § 504(c)), statutory damages run from $750 to $30,000 per infringed work, rising to $150,000 per work if a plaintiff proves willful infringement. Separate DMCA § 1202 remedies under 17 U.S.C. § 1203(c)(3)(B) run from $2,500 to $25,000 per violation. To support a willfulness finding, Section IV.F of the complaint (¶¶ 68–69) quotes three public statements by Elon Musk: his November 2023 DealBook Summit remark that "These AIs are all trained on copyrighted data. Obviously" and that "we'll have Digital God" before copyright suits conclude; his April 11, 2025 X reply endorsing a proposal to "delete all IP law"; and his February 23, 2026 X exchange after criticizing a rival for "stealing training data at a massive scale," where he replied "Yeah, but we're not super smug, sanctimonious, and hypocritical about it."

In practice, statutory ceilings rarely translate linearly into awards. As Bloomberg Intelligence litigation analyst Tamlin Bason noted on December 9, 2026 (reported by Yahoo Finance), $150,000 per work is an unlikely ceiling, and 17 U.S.C. § 504(c)(1) treats all parts of a registered compilation as a single work—meaning a court counting daily newspaper issues rather than individual articles would sharply reduce the maximum statutory base. Still, even smaller per-work benchmarks produce substantial numbers relative to SpaceX's $89.9 billion in cash and marketable securities reported as of September 30, 2026:

| Benchmark | Figure | Basis & Caveat |
|---|---|---|
| Copyright Act standard (17 U.S.C. § 504(c)) | $750–$30,000 / work | Compilation rule can collapse article counts into daily issues |
| Copyright Act willful (17 U.S.C. § 504(c)) | Up to $150,000 / work | Requires proving willfulness; analyst Tamlin Bason calls ceiling unlikely |
| DMCA CMI removal (17 U.S.C. § 1203) | $2,500–$25,000 / violation | Separate statutory range tied to Count II preprocessing claims |
| *Bartz v. Anthropic* settlement (2025) | $1.5B (~$3,000 / book) | Settled pirated shadow-library claims without admitting liability; 1M works at $3,000 = $3B |
| NYT–Amazon AI license (May 2025) | $20M–$25M / year | *WSJ* estimate (July 30, 2025), not company-confirmed; covers training + Alexa excerpts |

Model destruction under 17 U.S.C. § 503(b)—already a standard request in NYT's OpenAI complaint—serves primarily as injunctive leverage over retraining cycles and licensing negotiations, especially while SpaceXSI serves roughly 117 million Grok monthly active users (a June 2026 DemandSage estimate cited at ¶ 88) across $8–$200/month subscription tiers and prepares Grok 5.

## New York Times Grok AI lawsuit vs OpenAI, Perplexity, and Anthropic {#nyt-grok-vs-openai-perplexity-anthropic}

Compared with NYT's earlier suits against OpenAI and Perplexity, the New York Times Grok AI complaint combines both training-data memorization and live paywall-bypass RAG in a single Northern District of California filing, backed by public regulatory disclosures and exposed reasoning logs that did not exist when *NYT v. OpenAI* began in December 2023.

The split across the three technical mechanisms matters because federal courts have started separating lawful training inputs from unauthorized acquisition and live substitution—a divide that parallels how U.S. law distinguishes inputs from outputs in [AI-generated code copyright](/tutorials/ai-generated-code-copyright/). In *Bartz v. Anthropic*, a federal judge ruled in June 2025 that training an LLM on legally purchased books qualified as fair use, while pirated copies sourced from shadow libraries drove Anthropic's $1.5 billion settlement. Against SpaceXSI, NYT's pretraining count will confront that same fair-use framework, whereas its live RAG exhibits—especially Grok's own "bypass the paywall" trace and verbatim reproduction of current *Athletic* and *Wirecutter* articles—attack direct market substitution under fair use factor four (17 U.S.C. § 107(4)), where transformative-use defenses are much harder to sustain.

| Case & Court | Core Technical Claims | Status (Dec 2026) |
|---|---|---|
| *NYT v. SpaceXSI* (N.D. Cal., Judge Orrick, Dec 2026) | Pretraining + OpenAI/self distillation, live RAG paywall bypass & stitching, DMCA § 1202 extractors | Complaint filed; SpaceXSI has not responded |
| *NYT v. OpenAI & Microsoft* (S.D.N.Y., MDL, Dec 2023) | Pretraining memorization, Browse/Bing grounding, DMCA claims | Ongoing; OpenAI denies claims and asserts fair use |
| *NYT v. Perplexity AI* (S.D.N.Y., Judge Preska, Dec 2025) | Live retrieval/grounding verbatim copying across NYT, Wirecutter, The Athletic | Active discovery (fact depositions Feb 26, 2027; summary judgment Sept 15, 2027) |
| *Book Suits v. SpaceXSI* (N.D. Cal., Nov 2026) | Cognella, Cambronne & Chicken Soup suits over shadow-library & scanned-book training + CMI removal | Individual suits pending; no answer filed |
| *Bartz v. Anthropic* (N.D. Cal., 2024–2025) | Book training (legally purchased vs shadow libraries) | Purchased-book training ruled fair use (June 2025); pirated-book class settled for $1.5B |

SpaceXSI's filing also arrives one month after three individual book publishers (*Cognella*, *Cambronne*, and *Chicken Soup for the Soul*) sued SpaceXSI in the same Northern District of California court over shadow-library and scanned-book ingestion. For AI engineering teams building news-grounded assistants or web-extraction pipelines, the operational lesson from Doc. 1 is concrete: separate crawler compliance and robots/paywall enforcement cleanly from user-facing RAG tools, disable direct paywall circumvention in browsing agents, and audit whether HTML boilerplate strippers discard attribution metadata before pretraining ingestion.

## References {#references}

1. The New York Times Company v. SpaceX Super Intelligence LLC, *Complaint*, Case No. 5:26-cv-15533, Doc. 1 (N.D. Cal. Dec. 7, 2026), [CourtListener RECAP PDF](https://storage.courtlistener.com/recap/gov.uscourts.cand.485993/gov.uscourts.cand.485993.1.0.pdf) and [Case Docket](https://www.courtlistener.com/docket/75434550/new-york-times-company-v-spacex-super-intelligence-llc/).
2. U.S. Court of Appeals for the Second Circuit, *In re: OpenAI, Inc. Copyright Infringement Litigation (Raw Story Media, Inc. & AlterNet Media, Inc. v. OpenAI Holdings, LLC)*, No. 25-1756 (decided Dec. 4, 2026), [Official Opinion PDF](https://ww3.ca2.uscourts.gov/decisions/OPN/25-1756_complete_opn.pdf).
3. The New York Times Company v. Perplexity AI, Inc., Case No. 1:25-cv-10106 (S.D.N.Y., filed Dec. 5, 2025), [CourtListener Docket](https://www.courtlistener.com/docket/71997720/the-new-york-times-company-v-perplexity-ai-inc/).
4. Blake Brittain / Reuters (via CNBC), *New York Times sues Musk's SpaceXSI for copyright infringement over AI training* (Dec. 8, 2026), [CNBC](https://www.cnbc.com/2026/12/08/new-york-times-sues-spacexsi-for-copyright-infringement-over-ai-training.html).
5. Gian Estrada (citing Bloomberg Intelligence), *The New York Times Seeks Billions From SpaceX Over Grok. Damages Can Reach "$150,000 per Copyrighted Work"* (Dec. 9, 2026), [Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/york-times-seeks-billions-spacex-095025827.html).
