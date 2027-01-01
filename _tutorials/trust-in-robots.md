---
layout: article-sky
article_variant: research-review
lang: en
title: "Trust in Robots: Why Mobile Service Robots Outscore Humanoids"
seo_title: "Trust in Robots: Mobile vs Humanoid Service Robots Study"
description: "Trust in robots across 58 within-subject evaluations: mobile service robots beat humanoids on trust (5.46 vs 5.26) and safety (4.72 vs 4.51)."
keywords: "trust in robots, mobile service robots, humanoid service robots, service robots, trust in robots scale, perceived safety, human-robot interaction, autonomous mobile robots"
tags: [robotics, embodied-ai, benchmarks, research]
categories: [frontier-research]
permalink: /tutorials/trust-in-robots/
thumbnail: "/images/trust-in-robots/cover.png"
og_image: "/images/trust-in-robots/cover.png"
date: 2027-01-01
last_modified_at: 2027-01-01
author_name: "AgentsPulse Editorial Team"
cover_alt: "Line plot comparing mean trust ratings (1-7 scale with standard error bars) for autonomous mobile versus humanoid service robots across university campus, railway station, and hospital scenarios from Danner et al. (arXiv:2612.40767)"
cover_width: 1600
cover_height: 1034
zoomable_images: true
review_eyebrow: "Empirical HRI comparison"
research_scope: "SCIS & ISIS 2026 accepted conference paper (arXiv:2612.40767v1, posted December 24, 2026) alongside companion field and safety-engineering literature from IJSR (2022), NIOSH/IISE (2024), and MDPI Electronics (2025)"
scope_note: "No independent reproduction of Danner et al. (2026) has been published yet. Ratings come from 58 complete responses to an online scenario survey (86% male, 93% engineering students, primarily at one German university) rather than physical robot encounters."
dek: "Hold the navigation and guidance task constant across a campus, railway station, and hospital: wheeled autonomous mobile service robots earn higher trust (5.46 vs. 5.26) and perceived safety ratings (4.72 vs. 4.51) than humanoid robots, while willingness to use stays statistically flat."
key_takeaways:
  - "Across 58 within-subject evaluations of six randomized scenarios, wheeled mobile service robots outscore humanoid service robots on trust (M = 5.46 vs. 5.26, F(1,57) = 6.38, p = .014, ηp² = .101) and perceived safety and security (M = 4.72 vs. 4.51, F(1,57) = 8.30, p = .006, ηp² = .127)."
  - "Deployment environment shifts both constructs independently of robot shape: campus scenarios score significantly higher than crowded railway-station scenarios for trust (pHolm = .040) and perceived safety (pHolm = .043), with no robot-by-context interaction."
  - "Intention to use shows no statistically significant difference by robot type (5.28 vs. 5.20, p = .294) or setting (p = .060), indicating that practical wayfinding utility keeps willingness positive above the 4.0 midpoint even when safety ratings dip."
  - "Trust has the strongest correlation with intention to use (r = .75, p < .001), ahead of safety-to-trust (r = .65) and safety-to-intention (r = .42), though the correlational design cannot prove causation."
  - "The absolute gap is modest (~0.20 points on a 1–7 scale) and bounded by static visuals, a predominantly male German engineering sample, and a combined physical-safety/privacy/security subscale whose Cronbach's α drops to 0.68 in the humanoid railway condition."
article_toc:
  - id: "mobile-vs-humanoid-scores"
    label: "Mobile vs Humanoid Scores"
  - id: "deployment-context-effects"
    label: "Campus, Station, Hospital"
  - id: "trust-vs-intention-correlation"
    label: "Trust vs Intention"
  - id: "study-design-and-limits"
    label: "Scale Design and Limits"
  - id: "embodiment-selection-guidance"
    label: "Embodiment Selection"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/world-action-model-vs-vla/"
    title: "World Action Model vs VLA: Controlled Benchmarks Across 114 Robot Tasks"
    description: "Controlled robotics evaluation separating policy architecture from pretraining."
  - url: "/tutorials/robot-world-model-simulated-failures/"
    title: "Robot World Model Failure Modes: How WorldReforge Cuts Motion Error by 28.2%"
    description: "How off-nominal contact and motion errors undermine robot reliability."
  - url: "/tutorials/bit-flip-attack-vla/"
    title: "Bit Flip Attack on VLA Robot Models: How 68 Bits Plant a Backdoor"
    description: "Why unauthorized control and hardware security sit inside robot safety."
---

Give a wheeled robot and a humanoid robot the exact same orientation and guidance task in shared public spaces, and **trust in robots** tilts consistently toward the wheeled machine. In a controlled 2 × 3 within-subject study presented at SCIS & ISIS 2026 and posted to arXiv on December 24, 2026 ([arXiv:2612.40767](https://arxiv.org/abs/2612.40767)), Michael Danner, Jan Weber, Bakir Hadžić, Wenjing Cao, and Matthias Rätsch—researchers at Bochum University of Applied Sciences, Reutlingen University of Applied Sciences, and Sophia University—asked 58 university students to evaluate autonomous mobile and humanoid service robots across a campus, a railway station, and a hospital. Mobile service robots scored significantly higher than humanoid robots on both trust (**5.46 vs. 5.26** on a 7-point scale, *p* = .014) and perceived safety and security (**4.72 vs. 4.51**, *p* = .006), while overall intention to use stayed statistically flat (**5.28 vs. 5.20**, *p* = .294).

Robotics teams investing heavily in humanoid form factors often assume human-like shape automatically lowers friction in human-facing spaces. Comparing two embodiments on an identical task—answering basic questions, navigating autonomously around bystanders, and guiding a visitor to a room, platform, or clinic—isolates how much of user acceptance comes from form factor versus environment. These human-robot interaction measurements sit alongside our [frontier AI research coverage](/) and broader [robotics and embodied AI research archive](/tutorials/tag/robotics/), including recent policy evaluations of [physical agents and world action models](/tutorials/physical-agents-world-action-models/).

<img src="/images/trust-in-robots/cover.png" alt="Line plot comparing mean trust ratings (1-7 scale with standard error bars) for autonomous mobile versus humanoid service robots across university campus, railway station, and hospital scenarios from Danner et al. (arXiv:2612.40767)" width="1600" height="1034" loading="eager" decoding="async" data-zoomable title="Click to enlarge" />

*Mean trust ratings (1–7 scale, error bars show standard errors) for autonomous mobile versus humanoid service robots across campus, railway station, and hospital scenarios (N = 58). Figure 1 from Danner et al. (arXiv:2612.40767v1).*

## Mobile service robots vs humanoid service robots: trust and safety scores {#mobile-vs-humanoid-scores}

Across all three public environments, wheeled **mobile service robots** beat **humanoid service robots** on trust (5.46 vs. 5.26, *F*(1, 57) = 6.38, *p* = .014, ηp² = .101) and perceived safety and security (4.72 vs. 4.51, *F*(1, 57) = 8.30, *p* = .006, ηp² = .127), whereas intention to use stays statistically indistinguishable (5.28 vs. 5.20, *p* = .294).

| Context | Robot type | Trust *M* (*SD*) | Perceived safety & security *M* (*SD*) | Intention to use *M* (*SD*) |
|---|---|---:|---:|---:|
| University campus | Mobile | **5.65** (1.05) | **4.89** (1.25) | **5.44** (1.07) |
| University campus | Humanoid | 5.31 (1.03) | 4.64 (1.30) | 5.28 (1.01) |
| Railway station | Mobile | **5.36** (1.07) | **4.56** (1.20) | 5.11 (1.29) |
| Railway station | Humanoid | 5.21 (0.94) | 4.45 (1.16) | **5.15** (0.98) |
| Hospital | Mobile | **5.36** (1.07) | **4.70** (1.35) | **5.29** (1.10) |
| Hospital | Humanoid | 5.25 (0.98) | 4.44 (1.22) | 5.19 (1.06) |
| **Overall mean** | **Mobile** | **5.46** | **4.72** | **5.28** |
| **Overall mean** | **Humanoid** | **5.26** | **4.51** | **5.20** |

*Condition means and standard deviations on a 1–7 Likert scale (N = 58 complete responses) from Table I and Section IV-A of Danner et al. (arXiv:2612.40767v1).*

Two quantitative details matter when reading Table I. First, every single cell sits comfortably above the scale midpoint of 4.0: participants rated both embodiments favorably, leaving no evidence of outright rejection toward humanoids. Second, the absolute lead for wheeled platforms is narrow—**0.20 points** on trust and **0.21 points** on perceived safety—yet consistent within participants, producing medium-to-large partial eta-squared effect sizes (ηp² = .101 for trust and .127 for safety and security) in repeated-measures ANOVA.

| Dependent variable | Effect | *F* | *p* | ηp² |
|---|---|---:|---:|---:|
| Trust | Robot type | 6.38 | **.014** | .101 |
| Trust | Context | 3.83 | **.026** | .063 |
| Trust | Robot × context | 1.81 | .172 | .031 |
| Perceived safety & security | Robot type | 8.30 | **.006** | .127 |
| Perceived safety & security | Context | 3.98 | **.023** | .065 |
| Perceived safety & security | Robot × context | 1.26 | .287 | .022 |
| Intention to use | Robot type | 1.12 | .294 | .019 |
| Intention to use | Context | 2.93 | .060 | .049 |
| Intention to use | Robot × context | 1.05 | .347 | .018 |

*2 × 3 repeated-measures ANOVA results with Greenhouse–Geisser-corrected degrees of freedom for context effects (Table II of arXiv:2612.40767v1).*

<img src="/images/trust-in-robots/perceived-safety-by-context.png" alt="Line plot comparing mean perceived safety and security ratings (1-7 scale with standard error bars) for autonomous mobile versus humanoid service robots across university campus, railway station, and hospital scenarios from Danner et al. (arXiv:2612.40767)" width="1600" height="1034" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Mean perceived safety and security ratings (1–7 scale, error bars show standard errors) across all six experimental conditions (N = 58). Figure 2 from Danner et al. (arXiv:2612.40767v1).*

### Why humanoid embodiment loses ground on guidance tasks {#why-humanoid-loses-ground}

The study held functional capabilities fixed: both robots navigated autonomously, recognized people and obstacles, answered basic orientation questions, and guided users to a destination. The wheeled platform paired a mobile base with a display and speech interface; the humanoid robot had a human-like body and speech interface. Under those matched capabilities, Danner and colleagues point to **form-to-function fit**: a wheeled robot with a screen signals a narrow, predictable guidance tool, whereas a human-like body triggers stronger expectations of social intelligence, fluent communication, and coherent human-like behavior. When the task itself remains a simple wayfinding prompt, humanoid shape raises expectations without delivering extra utility, pulling down perceived predictability and safety.

Engineering literature reinforces why humanoids also carry a wider safety and security perception gap. A December 2025 scoping review by Dávid Kóczi and József Sárosi in *Electronics* ([MDPI 14(23):4734](https://www.mdpi.com/2079-9292/14/23/4734)) divides everyday humanoid safety engineering into four risk domains—physical collision and fall tolerance, cybersecurity and software robustness, regulatory standards, and ethical impacts. Bipedal balance introduces fall and actuator-failure hazards that stable wheeled bases largely avoid, and humanoid platforms often trigger heightened scrutiny over cameras, microphones, and remote hijacking. Those hardware and control risks parallel recent robotics work on [off-nominal robot failure modes](/tutorials/robot-world-model-simulated-failures/) and [bit-flip backdoor attacks on robot vision-language-action models](/tutorials/bit-flip-attack-vla/).

## Service robots in public spaces: campus vs railway station vs hospital {#deployment-context-effects}

Application context shifts **service robots** ratings independently of shape: university campuses outscore railway stations on trust (*p*Holm = .040) and perceived safety (*p*Holm = .043), while hospitals fall in between with no post-hoc gap after Holm correction.

None of the three ANOVA models showed a significant robot-by-context interaction (trust *p* = .172; safety *p* = .287; intention *p* = .347). Wheeled mobile robots held their lead across every environment tested:

- **University campus (highest trust and safety).** Students imagined locating a seminar room in a partially unfamiliar building. Mobile robots hit the study's peak ratings here (5.65 trust, 4.89 safety/security, 5.44 intention). High baseline familiarity with campus layouts and norms lowers uncertainty about how an autonomous machine will behave around bystanders.
- **Railway station (lowest trust and safety).** Participants imagined finding a platform, exit, ticket machine, or service desk in a large, moderately crowded station. Ratings dropped to their floor for both embodiments (mobile 5.36 trust / 4.56 safety; humanoid 5.21 trust / 4.45 safety). Crowds, luggage, rushed schedules, and strangers overhearing spoken interactions amplify concerns over unexpected motion, privacy, and third-party tampering.
- **Hospital (intermediate scores, mixed signals).** Visitors searching for a ward, outpatient clinic, registration desk, or waiting area rated mobile robots at 5.36 trust and 4.70 safety versus 5.25 trust and 4.44 safety for humanoids. Structured hospital corridors and institutional rules likely offset part of the risk associated with sensitive health information and vulnerable patients, keeping hospital scores statistically indistinguishable from campus after multiple-comparison correction.

Field evidence from real public deployments helps explain why railway stations trigger the sharpest drop in perceived safety. In a qualitative field study published in the *International Journal of Social Robotics* ([Babel, Kraus, & Baumann, 2022](https://doi.org/10.1007/s12369-022-00894-x)), researchers observed **344 passersby** encountering an autonomous cleaning robot at a German train station alongside 54 interviews and 32 questionnaires. Real-world station friction centered on crowded social navigation around vulnerable pedestrians, bystanders intentionally testing or blocking the robot's path ("robot bullying"), and unclear communication cues—exact operational pressures that also challenge [multi-agent navigation systems](/tutorials/multi-agent-navigation-mac-nav/) and [video-trained navigation policies](/tutorials/navigation-vla-gear-nav/) in unstructured environments.

## Trust in robots vs intention to use: correlation strength and limits {#trust-vs-intention-correlation}

Averaged across all six scenarios, **trust in robots** correlates far more strongly with intention to use (*r* = .75, *p* < .001) than perceived safety and security does (*r* = .42, *p* = .001), while safety and security correlates strongly with trust (*r* = .65, *p* < .001).

| Construct pair | Pearson *r* | *p*-value | Interpretation boundary |
|---|---:|---:|---|
| Trust – Intention to use | **.75** | < .001 | Strongest link; correlational, not causal |
| Perceived safety & security – Trust | **.65** | < .001 | Strong positive association across participant means |
| Perceived safety & security – Intention to use | **.42** | .001 | Moderate direct association |

*Participant-level Pearson correlations averaged across all six conditions (N = 58), Table III of arXiv:2612.40767v1.*

That triangle resolves an apparent contradiction in the ANOVA table: how can humanoid robots score lower on trust and safety while matching wheeled robots on intention to use (5.20 vs. 5.28, *p* = .294)? For a short, low-commitment interaction—asking for directions to a room or train platform—practical utility clears the adoption threshold for both embodiments. In the railway-station condition, intention to use for humanoids even edged slightly higher in raw mean (5.15 vs. 5.11), well inside statistical noise. Users will still approach a helpful robot when they need directions, even if they rate its movement predictability or privacy posture slightly lower.

Once the interaction moves beyond one-off wayfinding, however, that *r* = .75 trust-to-intention correlation becomes a deployment bottleneck. Safety perceptions feed into trust (*r* = .65), and trust tracks willingness to rely on the system (*r* = .75). Because Danner et al. compute participant-level correlations rather than longitudinal or multilevel mediation models, the study cannot prove that raising safety directly causes higher adoption, yet the pattern aligns with prior acceptance research showing trustworthiness mediates broader usability beliefs in autonomous systems.

## Trust in robots scale: study design, reliability, and N=58 limits {#study-design-and-limits}

The **trust in robots scale** in Danner et al. (2026) pairs nine 7-point Likert items—three each for trust, perceived safety/security, and intention—across randomized SoSci Survey scenarios completed by 58 students (9.1-minute median).

| Construct | Items measured (1 = strongly disagree, 7 = strongly agree) | Cronbach's α range across 6 conditions |
|---|---|---:|
| Trust | Reliability of the robot; understandable and predictable behavior/movement; willingness to trust its directions and information | .74 – .92 |
| Perceived safety & security | Physical safety against malfunctions or unexpected movement; privacy regarding personal data collection/disclosure; security against third-party manipulation or unauthorized control | .68 – .81 |
| Intention to use | Willingness to approach for orientation help; willingness to follow a suggested route or guidance; willingness to reuse a similar robot | .82 – .88 |

*Measurement model and internal consistency across six experimental conditions from Sections III-B and IV-A of arXiv:2612.40767v1.*

Trust and intention to use demonstrated strong internal consistency across every scenario. Perceived safety and security dipped slightly below the conventional 0.70 reliability threshold in the humanoid railway-station condition (α = .68). Combining three distinct anxieties—physical collision risk, data privacy in earshot of bystanders, and unauthorized remote control—into one three-item subscale captures the full public-deployment threat surface, yet also mixes distinct risk perceptions that future field instruments need to measure separately.

### Sample skew and scenario-survey boundaries {#sample-and-survey-boundaries}

Four hard boundaries define how far these numbers generalize:

- **Small, homogenous engineering sample.** Out of 95 recorded survey sessions, 5 lacked consent and 32 were incomplete, leaving **N = 58** valid responses (0 missing scenario items). Participants averaged 25.43 years old (*SD* = 7.34, range 19–59) and semester 5.67 (*SD* = 3.46), with **50 male**, 6 female, 1 diverse, and 1 unspecified respondent. Nearly all studied technical disciplines—32 in electrical engineering or computer science and 22 in mechatronics or mechanical engineering—primarily recruited at Bochum University of Applied Sciences (47 German, 7 English, and 4 Japanese questionnaires). Technical students typically show higher baseline familiarity with autonomous hardware than hospital patients, elderly rail passengers, or non-technical visitors.
- **Static visuals instead of physical proximity.** Each scenario paired written context with a visual representation of the robot in that space. An online survey cannot reproduce motor noise, approach velocity, physical bulk, sudden stops, navigation stalls, or recovery errors—the exact embodied cues that separate simulated benchmarks from real hardware in [controlled robot policy evaluations](/tutorials/world-action-model-vs-vla/).
- **Broader field-research gap in AMR studies.** This measurement gap spans the wider autonomous mobile robotics literature. A 2024 NIOSH systematic PRISMA review by Justin Haney and Ci-Jyun Liang in *IISE Transactions on Occupational Ergonomics and Human Factors* ([CDC/NIOSH manuscript](https://stacks.cdc.gov/view/cdc/155558/cdc_155558_DS1.pdf)) examined **50 experimental studies** spanning 27 autonomous mobile robot types and found that nearly all took place in controlled laboratories using questionnaires, with only **two studies** deploying commercially available industrial mobile robots.
- **Modest effect magnitude.** A 0.20-point difference on a 7-point scale is statistically reliable inside a within-subject design, yet both robot types scored well above neutral (4.51–5.65). Physical trials with real speech latency, crowd detours, and bipedal balance noises are needed before treating the survey gap as a fixed deployment penalty.

## Service robot embodiment selection: when wheeled beats humanoid {#embodiment-selection-guidance}

For public orientation, information, and wayfinding tasks, wheeled **mobile service robots** are the lower-friction default because they match visible form to functional navigation, whereas **humanoid service robots** require explicit social or manipulation payoffs to offset lower baseline trust and perceived safety.

| Deployment factor | Wheeled mobile service robot | Humanoid service robot | Design lever to raise trust |
|---|---|---|---|
| Public wayfinding & info desks | Clear form-function fit; highest trust (5.46) and safety (4.72) in Danner et al. | Higher social expectation without extra wayfinding utility | Pair screen output with concise speech so users verify directions visually |
| Crowded transit hubs (stations, airports) | Lowest absolute scores (4.56 safety), yet stays ahead of humanoids | Lowest reliability on combined safety/privacy scale (α = .68) | Signal turn trajectories, speed limits, and obstacle stops explicitly |
| Hospitals & sensitive venues | Moderate trust (5.36) and safety (4.70); clear utility | Lower perceived safety (4.44) near vulnerable visitors | Minimize voice eavesdropping; display clear privacy and data-handling cues |
| Complex human-tool manipulation | Limited workspace and stairs/reach constraints | Justified when human-ergonomic reach or physical versatility is the core task | Separate safety assurance for physical stability, privacy, and remote-control security |

*Deployment trade-offs synthesized from Danner et al. (2026), Babel et al. (2022), and Kóczi & Sárosi (2025).*

For robotics engineers and facility operators scoping a public deployment, three operational choices follow directly from the data:

1. **Match embodiment to the primary task.** If a unit spends most of its shift navigating flat corridors, answering routine orientation questions, and escorting visitors, a wheeled mobile base with a display outperforms a humanoid on user trust and perceived safety while keeping willingness to use unchanged. Reserve humanoid hardware for brownfield manipulation or multi-purpose physical tasks where human reach and dexterity are genuinely required—the broader engineering trade-off tracked in our [robotics benchmark coverage](/tutorials/gpt-6-astra-robotics/).
2. **Design for crowded, unfamiliar bystanders first.** Trust and perceived safety drop most in high-density transit settings; test navigation signaling (approach speed, stopping distance, directional indicators, and path-yield cues) under peak crowd pressure and bystander interference before scaling beyond pilot corridors.
3. **Treat privacy and security as visible trust features.** Participants evaluated physical safety alongside personal-data exposure and unauthorized third-party control. Making camera/microphone states legible, offering silent on-screen alternatives when conversations can be overheard, and hardening onboard control stacks turn abstract safety compliance into visible predictability.

## References {#references}

1. Michael Danner, Jan Weber, Bakir Hadžić, Wenjing Cao, and Matthias Rätsch, *Acceptance of Autonomous Mobile and Humanoid Service Robots in Application Contexts: The Role of Trust, Perceived Safety, and Intention to Use*, accepted at SCIS & ISIS 2026 (Tokyo, November 2–5, 2026), [arXiv:2612.40767v1](https://arxiv.org/abs/2612.40767) (posted December 24, 2026).
2. Franziska Babel, Johannes Kraus, and Martin Baumann, *Findings From a Qualitative Field Study with an Autonomous Robot in Public: Exploration of User Reactions and Conflicts*, *International Journal of Social Robotics*, 2022, [DOI: 10.1007/s12369-022-00894-x](https://doi.org/10.1007/s12369-022-00894-x).
3. Justin M. Haney and Ci-Jyun Liang, *A Literature Review on Safety Perception and Trust During Human-Robot Interaction with Autonomous Mobile Robots That Apply to Industrial Environments*, *IISE Transactions on Occupational Ergonomics and Human Factors*, vol. 12, no. 1–2, pp. 6–27, 2024, [CDC/NIOSH Public Access PDF](https://stacks.cdc.gov/view/cdc/155558/cdc_155558_DS1.pdf).
4. Dávid Kóczi and József Sárosi, *Safety Engineering for Humanoid Robots in Everyday Life—Scoping Review*, *Electronics*, vol. 14, no. 23, p. 4734, December 1, 2025, [MDPI](https://www.mdpi.com/2079-9292/14/23/4734).
