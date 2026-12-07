---
layout: article-sky
article_variant: research-review
lang: en
title: "Colossus 2 Data Center Architecture: 500 kV TVA Power, Five Buildings, and the GB300 Rental Split"
seo_title: "Colossus 2 Data Center: Power Architecture, GPUs & Limits"
description: "Inside SpaceX's Colossus 2 data center: the 500 kV TVA link, Southaven turbines, Epoch AI's 1,246 MW audit, and why SpaceX still rents GB300s for Grok."
keywords: "colossus 2 data center, colossus 2, spacex colossus 2, spacex colossus 1 and 2, spacex colossus 2 ai cluster capacity, colossus 2 data center memphis"
tags: [ai-infrastructure, spacex, nvidia, blackwell, gpu, data-centers]
categories: [ai-infrastructure]
permalink: /tutorials/colossus-2-data-center/
thumbnail: "/images/colossus-2-data-center/cover.jpg"
og_image: "/images/colossus-2-data-center/cover.jpg"
date: 2026-12-07
last_modified_at: 2026-12-07
author_name: "AgentsPulse Editorial Team"
cover_alt: "Epoch AI satellite imagery of SpaceX's Colossus 2 data center campus in Memphis, Tennessee and the Southaven, Mississippi gas turbine power plant on October 28, 2026"
cover_width: 1200
cover_height: 675
zoomable_images: true
review_eyebrow: "Infrastructure & power audit"
research_scope: "Elon Musk X walkthrough & GB300 rental posts (Dec 5, 2026) · TVA 500 kV grid confirmation & Memphis Commercial Appeal reporting (Nov 29–Dec 4, 2026) · Epoch AI AI Data Centers Directory for Colossus 2 (updated Nov 27, 2026), Colossus 1 (updated Jun 16, 2026), and top peer campuses (Dec 7, 2026) · Anthropic May 6, 2026 Colossus 1 lease announcement · Mississippi PSD air-permit & NAACP/SELC public filings"
scope_note: "Power, compute, and buildout figures combine SpaceX's S-1 disclosures (as cited by Epoch AI), Epoch AI's satellite cooling-equipment model, utility board records, and public statements from SpaceX, TVA, Anthropic, and Southaven officials. Neither SpaceX nor TVA has published metered campus load or contract pricing."
dek: "Six days after energizing a 500 kV Tennessee Valley Authority grid link at its Colossus 2 data center in Memphis, SpaceX publicly asked providers for immediate online NVIDIA GB300 clusters to run Grok inference. Reconciling utility filings, satellite cooling audits, and multi-tenant leases explains how the largest single-site AI campus on Earth can still be short on serving racks."
key_takeaways:
  - "Colossus 2 connected to the TVA grid at 500 kV on November 29, 2026. Elon Musk said the link adds nearly 1 GW, while TVA confirmed the connection and on-site battery storage without publishing a contracted megawatt figure."
  - "Epoch AI estimates operational capacity across Colossus 2's first three buildings at 1,246 MW of IT power and 1,475k H100-equivalents ($47.2B estimated capex), projecting 1,776 MW and 2,122k H100e in Q1 2027 once Buildings 4 and 5 finish."
  - "SpaceX still urgently sought live external GB300 clusters on December 5 because Colossus 1 (>300 MW, >220,000 GPUs) is leased entirely to Anthropic, Colossus 2 serves external tenants alongside SpaceXAI, and Building 5 ('Spam')—slated for inference—is still under construction."
  - "On-site temporary gas turbines in Southaven, Mississippi are stepping down from 45 units on November 30 to 21 within a week and 12 by year-end, under a July 2027 state removal deadline alongside 41 permitted permanent turbines."
article_toc:
  - id: "colossus-2-power-architecture"
    label: "500 kV Power Architecture"
  - id: "colossus-2-cluster-capacity"
    label: "Five Buildings & Capacity"
  - id: "colossus-1-and-2-tenant-split"
    label: "Tenants & GB300 Rental Split"
  - id: "colossus-2-vs-hyperscale-peers"
    label: "Colossus 2 vs Peer Clusters"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/cloud-gpu-prices/"
    title: "Cloud GPU Prices in Late 2026"
    description: "Hourly rental pricing across NVIDIA GPU tiers and why cluster networking splits the market."
  - url: "/tutorials/cerebras-disaggregated-inference/"
    title: "Cerebras Disaggregated Inference"
    description: "How separating inference workloads from training clusters reshapes hardware utilization."
  - url: "/tutorials/project-suncatcher/"
    title: "Project Suncatcher: Space Data Centers"
    description: "Engineering constraints behind orbital AI compute after SpaceX's xAI acquisition."
---

SpaceX's **Colossus 2 data center** in Memphis crossed two conflicting milestones within a single week. On November 29, 2026, the campus energized a 500-kilovolt connection to the Tennessee Valley Authority (TVA) power grid, and on December 5 Elon Musk walked through SpaceX Colossus 1 and 2 and its neighboring Mississippi gas plant praising "world speed records" for bringing compute online. Yet on that same Saturday, December 5, Musk posted an urgent request for cloud operators with live NVIDIA GB300 clusters to rent SpaceX immediate inference capacity for Grok so it can dedicate "all unrented Colossus 2" to training.

Reconciling those two events requires looking past headline gigawatt claims to the physical layout of the Memphis–Southaven complex. After SpaceX acquired xAI in a $1.25 trillion all-stock merger in February 2026, the combined company leased out every rack of Colossus 1 to Anthropic, opened Colossus 2 to outside tenants including Anthropic, Cursor, and Reflection, and hit construction lead times on its fourth and fifth buildings. The result is a 1.25-gigawatt campus running at the top of global AI infrastructure rankings while still short on dedicated inference silicon.

## Colossus 2 Data Center Power Architecture: 500 kV TVA Grid, Southaven Turbines, and Megapacks {#colossus-2-power-architecture}

The Colossus 2 data center runs on a three-part hybrid power architecture: a newly energized 500 kV TVA transmission hookup in Tennessee, a behind-the-meter methane gas-turbine plant one mile south across the Mississippi state line, and large-scale Tesla Megapack battery banks that absorb rapid GPU load swings.

<img src="/images/colossus-2-data-center/colossus-2-power-compute-architecture.webp" alt="Architecture diagram of SpaceX Colossus 2 hybrid power supply and compute allocation: 500 kV TVA grid link, Southaven MZX Tech gas plant, and Tesla Megapacks feed Colossus 2's 1,246 MW active buildings, while Colossus 1 is 100% leased to Anthropic and SpaceX seeks external online GB300s for Grok inference" width="1600" height="920" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Hybrid power supply and workload split across SpaceX Colossus 1 and 2 as of early December 2026. Based on Epoch AI (Nov 27 & Jun 16, 2026), SpaceX S-1 p. 76 (via Epoch AI), Anthropic (May 6, 2026), TVA, and Southaven public records. Diagram: AgentsPulse.*

Unlike traditional hyperscale campuses that wait years for utility substations before installing racks, xAI—and later SpaceXAI—inverted the build sequence. It installed mobile gas turbines and battery storage first to bring Blackwell racks online in months, then built private high-voltage transmission lines and transformers to tap the federal grid once utility approvals cleared.

### TVA 500 kV interconnection terms and the 1 GW gap

On November 29, 2026, Musk announced on X that SpaceX was connecting Colossus 2 to TVA at "half a megavolt" (500 kV), adding that it would supply "almost a gigawatt of additional power." Five hours later, TVA confirmed the energization and highlighted on-site battery storage, but omitted any megawatt figure, contract duration, or electricity rate.

Public board records show what had been approved before the switch flipped. On August 20, 2026, TVA's board approved a service agreement supplying "greater than 100 megawatts" of firm power to MZX Tech LLC—the SpaceXAI subsidiary holding 186.13 acres along Tulane Road in Memphis and 104 acres across the border in Southaven. Under TVA's August data-center policy for loads above 5 MW, MZX Tech pays a 10% higher tariff tier, funds and builds its own transmission lines and transformers, and accepts demand-response curtailment obligations. Memphis Commercial Appeal noted that TVA officials cited roughly $1.5 million per megawatt for new large data-center grid connections in August, though SpaceX's exact contract terms remain undisclosed.

### Southaven gas plant permits, temporary turbine ramp-down, and lawsuit

Until the 500 kV tie-in went live, Colossus 2 depended heavily on behind-the-meter natural gas generation at a former Duke Energy site on Stanton Road in Southaven, Mississippi—the "Duke powerplant" Musk toured on December 5. That rapid bridge created significant regulatory and community friction:

- **Temporary turbine count and lawsuit:** While xAI initially acknowledged 27 mobile turbines, a Reuters investigation reported up to 59 unpermitted temporary units capable of generating roughly 495 MW (and an estimated 2,500 tons of NOx and 4,000 tons of CO annually at 80% utilization). On April 14, 2026, the NAACP—represented by the Southern Environmental Law Center and Earthjustice—filed a federal Clean Air Act lawsuit against xAI and MZX Tech. In June 2026, the U.S. Department of Justice moved to intervene and dismiss the suit on national and energy security grounds.
- **Permanent 1.2 GW permit and phased removal:** On March 10, 2026, Mississippi's Environmental Quality Permit Board approved a Prevention of Significant Deterioration (PSD) permit allowing MZX Tech to install **41 permanent methane gas turbines** (~1.2 GW nameplate capacity) at Stanton Road. By October 28, Epoch AI's satellite audit counted **9 Solar Titan 350** and **17 ProEnergy 6000** permanent turbines already installed. A July 2026 agreed order with state regulators sets July 2027 as the deadline to remove all temporary units.
- **Immediate post-TVA drop:** At a December 1 Board of Aldermen meeting reported by the Commercial Appeal, Southaven Mayor Darren Musselwhite said the TVA link lets SpaceX retire noisy mobile generators far ahead of the legal cutoff: **45 temporary turbines** were operating on November 30, scheduled to fall to **21** by the end of that week and **12** by the end of 2026.

Battery storage ties the grid and gas layers together. Synchronous AI training runs create sharp step changes in electrical draw when checkpoints fire or jobs restart. Large Tesla Megapack yards next to each hall buffer those millisecond-to-minute transients so neither the gas turbines nor TVA's 500 kV bus absorbs raw rack-level spikes.

<p><strong>Routing across Grok and Claude.</strong> Both SpaceXAI and Anthropic now run frontier workloads out of the Memphis Colossus campuses, and teams benchmarking their models often end up juggling separate vendor accounts and rate limits. If you need one API endpoint covering xAI, Anthropic, OpenAI, and Google models, a shared gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=colossus-2-data-center" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> is an option.</p>

## SpaceX Colossus 2 AI Cluster Capacity: Five Buildings vs Epoch AI Satellite Audit {#colossus-2-cluster-capacity}

Across its three operational buildings in Memphis, SpaceX's Colossus 2 AI cluster holds an estimated **1,246 MW of IT power** and **1,475k H100-equivalents** of NVIDIA B200 and B300 compute (Epoch AI, Nov 27), rising to a projected **1,776 MW** and **2,122k H100e** in Q1 2027.

<img src="/images/colossus-2-data-center/colossus-2-satellite-campus.webp" alt="Annotated October 28, 2026 satellite photograph of the SpaceX Colossus 2 campus showing Building 1 Macrohard, Building 2 Macroharder, Building 3 Minihard, Building 5 Spam, the H-shaped Building 4 Gun Range, cooling arrays, battery yards, and the pink-outlined Southaven gas turbine plant" width="637" height="720" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Annotated satellite view of the Colossus 2 campus on October 28, 2026. Teal outlines mark data center halls (Macrohard, Macroharder, Minihard, Spam, and H-shaped Gun Range); blue marks dry-cooling fan arrays and chillers; purple marks battery storage; orange marks the substation; pink marks the Southaven gas-turbine plant. Image: Epoch AI (CC-BY).*

Public numbers around Colossus 2 often clash because commentators mix GPU server power, total IT facility load, nameplate gas generation, and future buildings still under construction. Mapping each phase against SpaceX's S-1 filing (page 76, as cited by Epoch AI) and late-October satellite cooling measurements resolves the discrepancies.

### Buildings 1–3 operational capacity vs SpaceX S-1 disclosures

Epoch AI reconciles SpaceX's S-1 cluster milestones against visible dry-cooling fan arrays (mostly 6×24 condenser grids) and portable air-cooled chillers:

| Building / Phase | Status (late Nov 2026) | Hardware & Cooling Signature | Power & Compute Estimate |
|---|---|---|---|
| **Building 1 ("Macrohard")** | Operational | First ~110,000 GB200 cluster (~210 MW server power in S-1); 66 large dry-cooling fans, mobile chillers reduced 224→138, completed battery bank | Part of 1,246 MW IT / 1,475k H100e active total |
| **Building 2 ("Macroharder")** | Operational | Second 110,000 GB300 cluster (220 MW server power in S-1) plus June expansion; two 6×24 dry-cooling arrays, 148 mobile chillers | Part of 1,246 MW IT / 1,475k H100e active total |
| **Building 3 ("Minihard")** | Operational | Two completed 6×24 dry-cooling fan arrays (north and south); included in Aug 20 TVA >100 MW approval | Brought active Bldgs 1–3 to 1,246 MW IT / $47.2B capex |
| **Building 4 ("Gun Range", 8325 Tulane Rd)** | Under construction | H-shaped hall; 1 of 2 6×24 cooling arrays complete by Oct 28, south battery yard building | Musk (Oct 31): ~220k GB300s by late Nov; Epoch AI: ~128k GB300s by **Feb 5, 2027** (+265 MW) |
| **Building 5 ("Spam", former Hormel site)** | Under construction | Two 6×24 cooling arrays building north of hall; east and west battery yards building | Musk (Oct 31): ~200k inference GB300s in Dec; Epoch AI: ~128k GB300s by **Mar 5, 2027** (+265 MW) |

By June 15, 2026, SpaceX's S-1 reported at least 220,000 additional GB300s (>400 MW compute power) on top of the first two 110,000-GPU clusters—putting GPU server load near ~830 MW across ~440,000 Blackwell processors. Epoch AI's independent cooling model (~850 MW) and turbine output calculation (~900 MW) closely matched that mid-year step, then climbed to 1,246 MW IT power by October 28 as Building 3's second 6×24 fan array finished. For how Blackwell NVLink domains and FP4 training dynamics behave once clusters reach this scale, see our audit of [DeepSeek NVIDIA Blackwell training](/tutorials/deepseek-nvidia-blackwell-training/).

### Gun Range and Spam expansion: Musk's timeline vs Epoch AI's cooling model

The gap between Musk's October 31 schedule and Epoch AI's satellite projection explains much of December's compute crunch. On October 31, Musk indicated that Building 4 ("Gun Range") was tracking to come online by the end of November with roughly 220,000 GB300s, followed by Building 5 ("Spam") in December with roughly 200,000 GB300s configured specifically for inference.

Epoch AI's October 28 satellite imagery shows neither building ready for full-load heat rejection on that timetable. Gun Range had one of its two 6×24 dry-cooling arrays finished and the second still under construction; Spam still had both 6×24 arrays under construction. Based on prior build speeds at Buildings 1–3, Epoch AI projects Gun Range to reach full operation on **February 5, 2027** and Spam on **March 5, 2027**. Even after both finish, Epoch AI's cooling-equipment power model supports roughly **128,000 GB300s per building**—well below Musk's 220,000 and 200,000 targets unless SpaceX installs additional chillers or dry-cooling arrays not yet visible from orbit.

## SpaceX Colossus 1 and 2 Tenant Split: Why SpaceX Is Renting External GB300s {#colossus-1-and-2-tenant-split}

SpaceX is urgently seeking live external NVIDIA GB300 capacity for Grok inference because **100% of Colossus 1 is leased to Anthropic**, external tenants share Colossus 2, and Building 5 ("Spam")—intended to handle Grok inference—is still under construction.

<img src="/images/colossus-2-data-center/colossus-1-satellite-campus.webp" alt="Epoch AI June 15, 2026 satellite image of SpaceX Colossus 1 in South Memphis showing the former Electrolux warehouse, west solar array, three orange-outlined substations, purple battery yards, blue cooling towers, and south turbine pad" width="1200" height="675" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Satellite view of SpaceX Colossus 1 in South Memphis on June 15, 2026, showing the retrofitted Electrolux plant, adjacent solar array, three substations (orange), battery banks (purple), cooling towers (blue), and turbine yard (pink). Image: Epoch AI (CC-BY).*

On December 5, 2026—the same day he toured both campuses—Musk replied to a December 4 SemiAnalysis note reporting that B300 and GB300 rental contract prices had eased 10% month over month in November. Musk drew a sharp line through that average: *"SpaceX is seeing GPU rental prices increase significantly for large blocks of GPUs with high-quality networking. Prices are decreasing for small blocks of GPUs below ~5000 and where network speed is not very important."* He then issued a direct call: *"We ourselves desperately want to rent AI/SI compute for Grok inference, so that we can focus all unrented Colossus 2 on training! Please reach out to us if you have any available right now."* A follow-up reply narrowed the spec to **GB300 systems already powered and online today**, with strong software and physical security—ruling out future delivery promises.

### Colossus 1 Anthropic lease: 300+ MW off SpaceX's internal pool

The phrase **"all unrented Colossus 2"** highlights how much of SpaceX's Memphis footprint now generates cloud-lease revenue from outside frontier labs:

- **Colossus 1 is completely spoken for:** Built in 2024 inside a former Electrolux factory in South Memphis (100,000 H100s in 122 days, expanded to an Epoch AI estimate of ~150,000 H100s, 50,000 H200s, and 30,000 B200s drawing 340 MW IT power and $12.9B in capex), Colossus 1 was rented in full by Anthropic on **May 6, 2026**. Anthropic's announcement put the lease at **more than 300 MW** and **over 220,000 NVIDIA GPUs**, immediately allowing Anthropic to double five-hour Claude Code rate limits. In the same announcement, Anthropic expressed interest in partnering with SpaceX on multi-gigawatt orbital AI compute—a long-term rationale behind SpaceX's February 2, 2026 acquisition of xAI (for the thermal and link-budget physics of space clusters, see our breakdown of [Google's Project Suncatcher space data centers](/tutorials/project-suncatcher/)).
- **Colossus 2 is multi-tenant:** Epoch AI lists four active users on Colossus 2: **SpaceXAI, Anthropic, Cursor, and Reflection**. Every rack allocated to Anthropic, Cursor, or Reflection reduces the unrented slice left inside Buildings 1–3 for Grok's own training and serving.

### Training vs inference cluster economics in late 2026

Renting external GB300s while owning the world's largest operational GPU campus makes structural sense once you separate pretraining interconnects from inference serving. Frontier pretraining requires tens of thousands of GPUs locked into a single low-latency RDMA/InfiniBand or Ethernet fabric; splitting a training job across distant data centers degrades scaling efficiency. Inference serving is embarrassingly parallel across user sessions—especially under disaggregated architectures where prefill and decode can scale independently (see our analysis of [Cerebras disaggregated inference](/tutorials/cerebras-disaggregated-inference/)).

That workload asymmetry directly mirrors the price split Musk described against SemiAnalysis's November data. Smaller blocks below ~5,000 GPUs with standard networking have softened in price (see our [late-2026 cloud GPU pricing tracker](/tutorials/cloud-gpu-prices/) and [Higgsfield GPU harness cost breakdown](/tutorials/higgsfield-gpu-harness/) for how smaller cloud blocks price per hour), while cohesive, high-bandwidth mega-clusters are getting more expensive. Leasing live external GB300 blocks for Grok inference buys cheaper, fragmented serving capacity on the open market so SpaceX does not burn scarce, tightly networked Colossus 2 training fabric on prompt traffic—at least until Building 5 ("Spam") finishes its cooling buildout in early 2027.

## Colossus 2 vs OpenAI Stargate Abilene, Amazon New Carlisle, Meta Prometheus, and Microsoft Fairwater {#colossus-2-vs-hyperscale-peers}

Measured on Epoch AI's unified satellite and cooling-model methodology as of December 7, 2026, **Colossus 2 ranks first globally in both operational IT power (1,246 MW) and estimated AI compute (1,475k H100-equivalents)**—ahead of OpenAI's Stargate Abilene site by 422 MW and 456k H100e.

| AI Data Center | Operator / Users | Operational IT Power | Estimated Compute (H100e) | Est. Capex | Primary Chips | Epoch AI Audit Date |
|---|---|---|---|---|---|---|
| **Colossus 2** (Memphis, TN) | SpaceXAI / SpaceXAI, Anthropic, Cursor, Reflection | **1,246 MW** (1,776 MW Q1 2027 proj.) | **1,475k** (2,122k Q1 2027 proj.) | $47.2 B ($67.3 B proj.) | NVIDIA B200, B300 | Nov 27, 2026 |
| **OpenAI Stargate Abilene** (Abilene, TX) | Oracle / OpenAI | 824 MW | 1,019k | $31.2 B | NVIDIA B200, B300 | Nov 1, 2026 |
| **Anthropic-Amazon New Carlisle** (IN) | Amazon / Anthropic (Project Rainier) | 1,037 MW (1,925 MW Q1 2028 proj.) | 818k (1,746k Q1 2028 proj.) | $39.3 B ($72.9 B proj.) | Amazon Trainium2 | Oct 19, 2026 |
| **Meta Prometheus** (New Albany, OH) | Meta / Meta | 676 MW (1,022 MW Q3 2028 proj.) | 770k (1,164k Q3 2028 proj.) | $25.6 B ($38.7 B proj.) | NVIDIA B300 | Nov 30, 2026 |
| **Microsoft Fairwater Atlanta** (GA) | Microsoft (QTS) / OpenAI, Microsoft (likely) | 636 MW | 769k | $24.1 B | NVIDIA B200 (GB200) | Jul 17, 2026 |

Three engineering trade-offs separate Colossus 2 from its hyperscale peers:

1. **Speed via behind-the-meter gas vs grid-first permitting:** Colossus 2 reached 1.25 GW first by deploying mobile and permanent natural gas turbines across the state line in Mississippi before securing a 500 kV TVA link, accepting Clean Air Act litigation and local noise pushback in exchange for a 12-to-18-month schedule advantage. Meta's Prometheus used a parallel shortcut on the construction side—weatherproof tents and colocation buildings across New Albany Business Park—while Amazon's New Carlisle campus skips external chillers via direct air cooling.
2. **Compute density per megawatt:** Colossus 2 extracts roughly **1,184 H100e per MW** of IT power using NVIDIA Blackwell B200/B300 racks, closely matching Stargate Abilene (~1,237 H100e/MW). Amazon's New Carlisle campus draws 1,037 MW—second highest in power—for 818k H100e (~789 H100e/MW) on Trainium2 ASICs, illustrating why custom-silicon campuses trade per-megawatt FLOP density for unit economics and supply independence (a trade-off also visible in Google's [TPU 8i Max architecture](/tutorials/tpu-8i-max/)).
3. **Multi-tenant utilization vs dedicated captivity:** Unlike Meta Prometheus or Amazon's Project Rainier site in Indiana, SpaceX monetizes its Memphis power lead by leasing Colossus 1 outright and selling slices of Colossus 2 to rival frontier labs. That financing model helps carry a $47.2 billion buildout, while forcing SpaceX back onto the external spot and contract market whenever Grok inference demand outruns its remaining unrented racks.

For engineering teams tracking cloud GPU supply or gigawatt AI buildouts on [AgentsPulse](/), December's Colossus 2 milestones show a concrete gap between headline campus power and available serving silicon. Once a frontier operator leases out existing halls and locks remaining Blackwell racks into monolithic training runs, immediate inference capacity has to come from powered third-party clusters already online—and the gap between utility claims, satellite-verified cooling capacity, and contracted tenant share decides whether a gigawatt site actually has free GPUs.

## References {#references}

1. Elon Musk, [Walkthrough post on SpaceX Colossus 1 & 2 and the Southaven power site (X, Dec 5, 2026)](https://x.com/elonmusk/status/2129280423226380508).
2. Epoch AI, [Colossus 2 — AI Data Centers Directory (updated Nov 27, 2026)](https://epoch.ai/data/ai-data-centers/directory/colossus-2) and [Colossus 1 (updated Jun 16, 2026)](https://epoch.ai/data/ai-data-centers/directory/colossus-1).
3. Anthropic, [Higher usage limits for Claude and a compute deal with SpaceX (May 6, 2026)](https://www.anthropic.com/news/higher-limits-spacex).
4. Annie Goldman, Memphis Commercial Appeal, [SpaceXAI's Colossus 2 now connected to TVA. What it means for Southaven (Dec 4, 2026, via Yahoo)](https://www.yahoo.com/news/us/articles/spacexais-colossus-2-now-connected-110551675.html).
5. Southern Environmental Law Center, [Civil rights group sues xAI for illegal pollution from data center power plant (Apr 14, 2026)](https://www.selc.org/press-release/civil-rights-group-sues-xai-for-illegal-pollution-from-data-center-power-plant/).
