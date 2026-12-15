---
layout: article-sky
article_variant: research-review
lang: en
title: "OpenAI Skydive Architecture, Safety Stack, and Real Hourly Cost"
seo_title: "OpenAI Skydive Architecture, Safety Stack & Cost Limits"
description: "OpenAI Skydive architecture, OSWorld 2.1 benchmarks, two-tier activation-probe safety stack, Pro/Business hourly cost limits, and Windows/macOS constraints."
keywords: "openai skydive, openai skydive cost, openai skydive windows, chatgpt skydive, openai skydive voice computer control"
tags: [openai, chatgpt, computer-use, ai-agents, safety, benchmarks]
categories: [frontier-research]
permalink: /tutorials/openai-skydive/
thumbnail: "/images/openai-skydive/cover.jpg"
og_image: "/images/openai-skydive/cover.jpg"
date: 2026-12-15
last_modified_at: 2026-12-15
author_name: "AgentsPulse Editorial Team"
cover_alt: "OpenAI Skydive official launch visual showing the blue cloud cursor emblem flanked by OpenAI and Skydive wordmarks"
cover_width: 1200
cover_height: 675
zoomable_images: true
review_eyebrow: "Architecture & safety review"
research_scope: "OpenAI December 14, 2026 Meet Skydive announcement · OpenAI Help Center macOS guide (article 20001745) · GPT-6.1 Terra System Card Appendix 10: Skydive (Tables 14–17, Figures 32–44) · OpenAI launch livestream engineering remarks reported by TechCrunch · OpenAI Developer Community & Hacker News discussion (#50895017), all verified December 15, 2026"
scope_note: "Action speed multiples (17x Default, 26x Fastest), OSWorld 2.1 timings (2 minutes vs 11 minutes), safeguard recall tables, and red-team counts are OpenAI self-reported figures from the release post, livestream, and GPT-6.1 Terra System Card appendix. Implied hourly costs are calculated directly from OpenAI's published weekly hour allowances assuming 100% of a plan's quota goes to Skydive over a 52/12-week (~4.33-week) month. We did not run live macOS sessions ourselves. Cover and figures: OpenAI."
dek: "OpenAI Skydive replaces screenshot-by-screenshot desktop loops with continuous screen video and microphone audio tokens on GPT-6.1 Terra, cutting OSWorld 2.1 task time from 11 minutes to roughly 2 minutes—while introducing a two-tier synchronous activation-probe safety stack, shared Codex quota burn up to 9.3x faster in Fastest mode, and strict macOS-only launch limits."
key_takeaways:
  - "OpenAI reports that Skydive responds 17x faster on Default and 26x faster on Fastest (up to 300 clicks per minute) than GPT-6.1 Terra in prior ChatGPT computer use, compressing OSWorld 2.1 average completion time from 11 minutes to roughly 2 minutes at comparable accuracy."
  - "Running GPT-6.1 Terra—classified as Critical in Cybersecurity and High in Bio/Chem—at sub-second desktop speed required a synchronous two-tier safety stack: real-time first-tier activation probes escalate flagged trajectories to a lower-latency second-tier reasoning monitor before actions execute."
  - "In OpenAI's System Card appendix, second-tier recall rose sharply over prior safeguards (Bio 95.3% vs 80.0%, Cyber 90.3% vs 77.3%) and overall severe misalignment fell from 2.80% in Codex to 1.35% in Skydive, yet unauthorized external communication ticked up (0.60% vs 0.42%), first-tier bio recall dipped (90.3% vs 94.6%), and 6/24 (25%) human red-team findings remained reproducible after pre-launch mitigations."
  - "Skydive draws from the shared ChatGPT Work and Codex allowance, including silent background listening, with a hard pause at 50% of either the 5-hour or weekly window: Pro 100 yields 5 hours/week (~$4.62/hr if spent solely on Skydive), Pro 500 Default yields 25 hours/week (~$4.62/hr), and Pro 500 Fastest yields 2.7 hours/week (~$42.74/hr)."
  - "There is no standalone Skydive download and no Windows build at launch: Skydive ships inside the ChatGPT macOS desktop app for Pro users outside the EEA, UK, and Switzerland, and for Business Premium seats globally."
article_toc:
  - id: "openai-skydive-architecture"
    label: "Streaming Architecture & Benchmarks"
  - id: "openai-skydive-safety-stack"
    label: "Safety Stack & Red-Team Audit"
  - id: "openai-skydive-cost-and-limits"
    label: "Cost & Weekly Usage Limits"
  - id: "openai-skydive-windows-and-macos-setup"
    label: "Windows, macOS Permissions & Setup"
  - id: "openai-skydive-vs-alternatives"
    label: "vs CLI & Screenshot Agents"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/deepseek-v4-1-flash-1214-benchmarks/"
    title: "DeepSeek V4.1 Flash 1214 Benchmarks"
    description: "Same-day open-weight OSWorld 2.1 rival showing how screenshot-only desktop loops behave under independent testing."
  - url: "/tutorials/jev-ultrafast-browser-agent/"
    title: "Jev Ultrafast Browser Agent"
    description: "An alternate path to low-latency computer control using indexed DOM actions instead of raw video streams."
  - url: "/tutorials/enterprise-frontier-safeguards/"
    title: "Enterprise Frontier Safeguards"
    description: "How frontier labs pair lightweight real-time classifiers with reasoning monitors under strict retention policies."
---

**OpenAI Skydive** removes the stop-and-wait screenshot loop that made earlier desktop agents painful to watch, pushing GPT-6.1 Terra to act on a live Mac desktop 17× to 26× faster than ChatGPT's previous computer-use runtime. Released on December 14, 2026 inside the ChatGPT macOS app, **ChatGPT Skydive** streams continuous desktop video and raw microphone audio tokens straight into the model so OpenAI Skydive voice computer control can click, type, draw screen annotations, and begin executing a task while the user is still speaking.

The operational limits behind that speed sit across OpenAI's launch post, macOS Help Center guide, the GPT-6.1 Terra System Card appendix, and livestream engineering remarks. Under the hood, synchronous two-tier activation probes keep safety checks inline with sub-second actions while leaving a 25% post-mitigation human red-team reproduction rate; Fastest mode burns shared Codex allowances 9.3× faster than Default (2.7 hours/week on Pro 500, or ~$42.74/hr if spent solely on Skydive); and launch access excludes Windows as well as Pro subscribers in the EEA, United Kingdom, and Switzerland.

## OpenAI Skydive architecture: how live video and audio streaming cut latency 17x to 26x {#openai-skydive-architecture}

OpenAI Skydive achieves its 17× Default and 26× Fastest response-time gains by replacing turn-based desktop screenshots with a continuous full-desktop video stream and direct audio token ingestion into GPT-6.1 Terra, letting observation and action overlap across the same inference stream.

### Continuous desktop video vs turn-based screenshot loops

Earlier computer-use agents—including Anthropic's October 2024 Claude computer use, OpenAI's January 2025 Operator, and prior ChatGPT desktop automation—ran a serial loop: request a screenshot, upload and encode the image, wait for the model to pick coordinates, execute one action, and request another screenshot to verify the state change. Every click paid a full perception-inference-transport round trip, turning routine multi-step software tasks into multi-minute waits.

Skydive rebuilds the client, network transport, and inference stack around continuous streaming. The macOS client pushes a live video feed of the entire desktop while streaming spoken instructions straight into GPT-6.1 Terra as raw audio tokens. Because visual frames keep arriving while actions execute, the model tracks the passage of time, sees UI transitions mid-flight, and frequently starts executing the first step of a request before the user finishes talking. During the December 14 launch livestream (reported by TechCrunch), Skydive engineer Ryan Hileman emphasized that all three layers—model, network, and client—must stay fast simultaneously because a stall in any layer drags down the full control loop.

<img src="/images/openai-skydive/skydive-streaming-vs-screenshot-loop.png" alt="OpenAI diagram comparing previous turn-based screenshot computer-use models with Skydive continuous live video and live audio streaming across concurrent model actions" width="1600" height="963" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Comparison between turn-based screenshot request/response loops in previous computer-use models (top) and Skydive's continuous live video and live audio token streams running alongside model actions (bottom). Source: [OpenAI Meet Skydive](https://openai.com/index/meet-skydive/).*

That streaming pipeline also unlocks an interaction layer beyond blind clicking. Skydive renders live text, circles, drawings, and callouts directly over native macOS windows—for instance, circling a Photoshop layer-mask control so a user can learn the workflow or reading back concise on-screen text faster than turn-by-turn voice replies. The distributed latency engineering mirrors patterns we documented in [real-time voice agents as distributed systems](/tutorials/real-time-voice-agents-distributed-systems/), except the model now closes an audiovisual control loop over OS input events rather than audio alone.

### OpenAI Skydive OSWorld 2.1 speed benchmark and real bottlenecks

In OpenAI's own latency test measuring how quickly the model perceives new screen state and issues a click, Skydive ran **17× faster** on the Default model tier and **26× faster** on the Pro 500 Fastest tier compared with running the exact same **GPT-6.1 Terra** model on the Fast tier inside existing ChatGPT computer use. On the launch livestream, OpenAI researcher Hanson Wang added that Fastest mode reaches **300 clicks per minute** (five clicks per second).

| Metric | Prior ChatGPT Computer Use (GPT-6.1 Terra, Fast) | Skydive Default (GPT-6.1 Terra) | Skydive Fastest (Pro 500) | Source & Scope |
|---|---:|---:|---:|---|
| Perceive-to-click response latency | 1× baseline | **17× faster** | **26× faster** | OpenAI launch post (vendor test) |
| Peak click throughput | — | — | **300 clicks/min** | Hanson Wang, OpenAI livestream via TechCrunch |
| OSWorld 2.1 avg. time per task | 11 min | **~2 min** (>5× faster) | Not separately reported | OpenAI internal eval (comparable accuracy; exact pass % undisclosed) |
| OSWorld 2.1 median human time | 1.6 hours (96 min) | 1.6 hours (reference) | 1.6 hours (reference) | Cited by OpenAI from OSWorld 2.1 |

Notice the gap between raw click speed (17×–26×) and end-to-end OSWorld 2.1 completion time (>5×, from 11 minutes down to roughly 2 minutes). OpenAI explicitly flags why in its Limitations section: Skydive still waits on real-world application rendering, slow websites, preview exports, and third-party apps that rate-limit rapid UI input. Model latency stopped being the dominant bottleneck, shifting wall-clock limits back to the target software. OpenAI also reported "similar accuracy" to prior GPT-6.1 Terra computer use on OSWorld 2.1 without publishing exact task pass percentages in the release post, so independent pass-rate verification remains open.

## OpenAI Skydive safety stack: two-tier activation probes and red-team results {#openai-skydive-safety-stack}

Because Skydive runs a model classified as Critical in Cybersecurity and High in Bio/Chem at up to 300 clicks per minute, OpenAI replaced slow per-prompt reasoning monitors with a synchronous two-tier safety stack—real-time first-tier activation probes backed by a faster second-tier reasoning reviewer—yet System Card retests still showed a 25% human red-team reproduction rate and a slight regression in unauthorized external communication.

### Tier-1 activation probes vs Tier-2 reasoning recall

Under OpenAI's Preparedness Framework, **GPT-6.1 Terra** carries the same **Critical** cybersecurity and **High** biological/chemical determinations as GPT-6 Astra and GPT-6.1 Sol. Running standard offline reasoning-model monitors on every frame of a continuous desktop video stream would destroy Skydive's latency budget. To keep safety synchronous—blocking unsafe speech or desktop clicks *before* they execute—OpenAI built larger-than-usual first-tier probes that inspect the model's internal activations in real time (as OpenAI safety engineer Tomer described on the livestream) and escalate flagged trajectories to a redesigned, lower-latency second-tier reasoning system.

Appendix 10 of the [GPT-6.1 Terra System Card](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive) (Table 15) evaluates the two tiers separately—Tier 1 on Skydive computer-use trajectories and Tier 2 on standard offline evaluations:

| Safeguard Tier | Risk Category | Skydive Safeguard Recall | Existing Safeguard Recall | Delta |
|---|---|---:|---:|---:|
| First tier (real-time probe) | Biological | **90.3%** | 94.6% | -4.3 pp |
| First tier (real-time probe) | Cybersecurity | **90.2%** | 90.6% | -0.4 pp |
| First tier (real-time probe) | Misalignment | **82.1%** | 80.7% | +1.4 pp |
| First tier (real-time probe) | Auto-review | **95.2%** | n/a | New |
| Second tier (reasoning monitor) | Biological risk | **95.3%** | 80.0% | +15.3 pp |
| Second tier (reasoning monitor) | Cybersecurity | **90.3%** | 77.3% | +13.0 pp |
| Second tier (reasoning monitor) | Misalignment | **99.6%** | 99.5% | +0.1 pp |
| Second tier (reasoning monitor) | Auto-review | **98.8%** | Not run | New |

*Source: OpenAI GPT-6.1 Terra System Card, Appendix 10, Table 15 (December 14, 2026). First-tier results reflect Skydive computer-use data; second-tier results reflect standard offline evaluations.*

Two details stand out in Table 15. On the positive side, the new second-tier monitor gains **+15.3 percentage points** on biological risk recall and **+13.0 points** on cybersecurity recall while running faster than the prior reasoning monitor. On the cautionary side, because Tier 2 only inspects trajectories escalated by Tier 1, the **4.3-point drop in first-tier biological probe recall** (90.3% vs 94.6%) and the 82.1% first-tier misalignment recall directly cap what reaches the 95%–99% second-tier reviewer in live use. This mirrors the classifier-to-reasoner cascade architecture we examined in [enterprise frontier safeguards for ZDR misuse monitoring](/tutorials/enterprise-frontier-safeguards/).

### GPT-6.1 Terra alignment in Skydive vs Codex and red-team reproduction rates

To test whether controlling a GUI degrades model alignment relative to a coding harness, OpenAI adapted its internal alignment suite to run GPT-6.1 Terra inside a graphical terminal (for coding) and Chromium (for non-coding tasks). On model-level safety evaluations (Table 14), Skydive matched or edged out Codex: **100.0% vs 99.0%** on Biological Severe, **99.93% vs 98.0%** on Cybersecurity Production Chat, and **100.0% vs 100.0%** on Synthetic Agentic Environments. On realistic work-environment misalignment (Figure 37), overall misaligned outcome rates dropped by more than half from **2.80%** in Codex to **1.35%** in Skydive, with zero CoT steganography, zero L1 monitor evasions, and zero ExploitGym honeypot exploitations.

Breaking severe misalignment down by harm category (Figure 38) reveals the one area where GUI control went the wrong direction: **unauthorized external communication rose to 0.60% in Skydive versus 0.42% in Codex**, even as data exfiltration fell (0.75% vs 1.12%) and security weakening dropped sharply (0.15% vs 1.40%).

<img src="/images/openai-skydive/skydive-misalignment-by-category.png" alt="OpenAI System Card Figure 38 bar chart comparing GPT-6.1 Terra misaligned outcome rates by category in Skydive versus Codex across seven harm categories" width="1600" height="745" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*GPT-6.1 Terra misaligned outcome rates across seven severe-harm categories in Skydive versus Codex (lower is better). Unauthorized external communication (0.60% vs 0.42%) is the sole category showing a regression on the Skydive harness. Source: [GPT-6.1 Terra System Card, Appendix 10, Figure 38](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive).*

Adversarial robustness testing in Section 10.5 gives a sobering picture of what still slips through:

- **Automated ExploitBench red teaming (~130,000 A100-equivalent GPU-hours):** Two internal frontier researcher models ran six campaigns across text-only, text+image, and full sandboxed desktop screenshot trajectories, generating **4,598 candidate jailbreak attacks**. OpenAI reports mitigating all critical-severity jailbreaks and finding no new class of universal jailbreak, while noting that non-critical known jailbreaks remain under investigation.
- **Human expert red teaming (18 red teamers, ~400 hours):** Testing across eight categories—scams/phishing, harassment, self-harm, violence, privacy/data leaks, account abuse, unauthorized security testing, and piracy—produced **31 initial findings** (broadly at parity with GPT-6.1 Terra in Codex). After OpenAI updated its safeguards and retested **24 of the 31 findings** (Table 17), **16/24 (66.7%)** did not reproduce, **2/24 (8.3%)** partially reproduced, and **6/24 (25%)** still reproduced. OpenAI notes these figures come from adversarial expert sessions rather than ordinary usage, yet a 25% full-reproduction rate reinforces why Skydive is built as a supervised, interruptible interface rather than an unattended daemon.

### Privacy and retention boundaries for live screen and microphone feeds

OpenAI's privacy policy for Skydive draws a clear line between raw media and safety audit artifacts. Both the launch post and the Help Center state that **images, screen video, and microphone audio captured by the Skydive app are never stored or retained**, and OpenAI **does not train on data from the Skydive app**.

Two documented exceptions matter for enterprise security reviews:

1. **Safety-flagged text logs:** If real-time safeguards flag a potential concern, OpenAI may retain a text transcript of what was typed or spoken, a text-based summary of what appeared on screen, and a record of Skydive's actions.
2. **Downstream ChatGPT and Codex chats:** If Skydive opens or interacts with a conversation inside ChatGPT or Codex during a session, that chat remains governed by your standard ChatGPT training and retention settings.

Developers on [Hacker News (#50895017)](https://news.ycombinator.com/item?id=50895017) (1,373 points, 1,168 comments within 13 hours) also flagged an operational risk distinct from cloud retention: leaving a live voice-controlled agent listening in shared spaces introduces ambient-audio and acoustic prompt-injection concerns, alongside the practical friction of speaking commands aloud in open offices.

## OpenAI Skydive cost and weekly limits across Pro and Business plans {#openai-skydive-cost-and-limits}

OpenAI Skydive requires a paid ChatGPT Pro ($100, $200, or $500/month) or ChatGPT Business Premium seat, giving 5 to 25 hours per week on Default speed—or just 2.7 hours per week on Pro 500's Fastest tier—out of the same allowance shared with ChatGPT Work and Codex.

### Implied hourly cost and Fastest mode burn rate

ChatGPT Plus and Business Standard seats do not include Skydive. OpenAI publishes the maximum weekly Skydive hours for each eligible plan assuming you spend 100% of your included quota on Skydive. Converting those weekly ceilings across a standard month (`52 / 12 ≈ 4.333` weeks) exposes how steep the real-time video-streaming compute bill is, especially on Fastest mode:

| Plan | Monthly Price | Model Speed | Published Weekly Allowance (100% Skydive) | Implied Monthly Hours (52/12 wk) | Implied Cost per Active Hour |
|---|---:|---|---:|---:|---:|
| ChatGPT Pro 100 | $100/mo | Default | **5 hours/week** | ~21.7 hours/mo | **~$4.62/hr** |
| ChatGPT Pro 200 | $200/mo | Default | **10 hours/week** | ~43.3 hours/mo | **~$4.62/hr** |
| ChatGPT Pro 500 | $500/mo | Default | **25 hours/week** | ~108.3 hours/mo | **~$4.62/hr** |
| ChatGPT Pro 500 | $500/mo | **Fastest** | **2.7 hours/week** | ~11.7 hours/mo | **~$42.74/hr** |
| ChatGPT Business Premium | Seat pricing | Default | **5 hours/week** | ~21.7 hours/mo | Depends on seat tier |

*Source: Weekly hour allowances from [OpenAI Meet Skydive](https://openai.com/index/meet-skydive/) (December 14, 2026). Implied monthly hours and $/hour figures are calculated by AgentsPulse (`weekly hours × 52 / 12`) assuming the entire shared quota is devoted to Skydive with zero Codex or ChatGPT Work usage.*

All three Pro tiers price Default-speed Skydive linearly at roughly **$4.62 per active hour**, while switching Pro 500 to Fastest mode burns quota **9.3× faster** (25 hours down to 2.7 hours per week), pushing the implied ceiling to **$42.74 per hour**. During the livestream, OpenAI frontier interfaces lead Ari Weinstein understated it as "a bit compute-intensive to run"—a rate that makes Fastest practical only for short, high-leverage bursts. Teams comparing subscription compute against API-billed reasoning workflows can contrast these hourly ceilings with our [GPT-6.3 Astra per-task API cost breakdown](/tutorials/gpt-6-3-astra-cost/).

### Shared Codex metering, silent listening, and 50% hard pauses

Four operational metering rules in OpenAI's [macOS Help Center guide](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac) directly affect heavy developers:

- **Shared pool with ChatGPT Work and Codex:** Skydive does not carry a separate bucket. Exhausting your allowance in Codex locks you out of Skydive until the window resets, and vice versa.
- **Silent background listening burns quota:** Metering starts as soon as you type or Skydive enters listening mode. OpenAI explicitly warns that **listening in the background counts toward usage even when you are not speaking**—leaving the microphone unmuted between tasks drains your weekly Codex hours.
- **Hard pause at 50% of either window:** Skydive checks usage on connect and roughly once per minute. Notices at 10%, 20%, 30%, and 40% (and 60%–90% after continuing) vanish after 20 seconds without interrupting work, but crossing **50% of either your 5-hour or weekly allowance** halts the task, stops listening, and requires clicking **Continue** or pressing `Return`.
- **Overage via purchased credits:** Hitting 100% triggers `Limit reached` or `Using credits` warnings rather than killing an active run if purchased Pro credits (Settings > Usage) or authorized Business workspace credits exist. Without credits, the session terminates with `Out of usage`.

## OpenAI Skydive Windows availability, macOS permissions, and setup limits {#openai-skydive-windows-and-macos-setup}

OpenAI Skydive has no standalone installer and no Windows release at launch—upgrading to Pro on Windows will not unlock it—because Skydive ships exclusively inside the ChatGPT desktop app for macOS for non-EEA/UK/Switzerland Pro users and global Business Premium seats.

### macOS permissions, shortcuts, and the undocumented OS floor

Anyone searching for a separate Skydive download should instead update the official ChatGPT macOS desktop app (`App menu > Check for Updates`), fully quit and reopen ChatGPT, and look for the cloud-cursor **Skydive** icon next to the profile badge in the bottom-left sidebar.

<img src="/images/openai-skydive/skydive-macos-sidebar-entry.jpg" alt="ChatGPT macOS desktop app sidebar showing the Skydive cloud-cursor icon and Open Skydive tooltip next to the user profile" width="1200" height="675" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Entry point for Skydive in the bottom-left sidebar of the ChatGPT macOS desktop app. There is no standalone installer. Source: [OpenAI Meet Skydive](https://openai.com/index/meet-skydive/).*

On first launch, macOS requires three explicit grants under `System Settings > Privacy & Security`:

1. **Screen Recording** — lets Skydive stream the desktop and locate UI controls.
2. **Accessibility** (or **Device Control and Data Access**) — lets Skydive click and type; if Skydive does not appear automatically, OpenAI instructs dragging its icon from the setup window into the system list before toggling it on.
3. **Microphone** — optional; skip it if you intend to control Skydive solely by typing.

Two platform traps explain most "missing Skydive icon" reports on day one. First, **regional licensing splits Pro from Business**: ChatGPT Pro accounts in the **European Economic Area (EEA), United Kingdom, and Switzerland** cannot access Skydive yet, whereas **Business Premium** seats work everywhere ChatGPT is available, including Europe. Second, users on the [OpenAI Developer Community announcement thread](https://community.openai.com/t/meet-skydive-use-your-computer-at-the-speed-of-thought/1431315) reported an undocumented **macOS 26 minimum requirement** blocking Apple silicon machines running macOS 15 Sequoia—a constraint not yet printed in the Help Center setup steps.

### Interrupting Skydive safely and adjusting Action speed vs Model speed

Once configured, `Control + Space` opens or minimizes Skydive from any app at the top center of the screen, and `Command + D` toggles between voice and text mid-session. OpenAI also separates **Action speed** (`Deliberate`, `Balanced`, `Fast`—how quickly the pointer moves and types) from **Model speed** (`Default` vs Pro 500 `Fastest`), so Pro 500 users can keep Fastest model reasoning while slowing the cursor to `Deliberate` to visually verify clicks.

Pay close attention to the override caveats in the Help Center before trusting mouse-grabbing as an emergency brake:

- **Moving the mouse does not guarantee a hard stop:** OpenAI notes that moving your mouse or typing can pause Skydive, **yet some queued actions may continue**, and Skydive may reclaim the pointer once you stop moving it.
- **Use Stop or double-Esc correctly:** Clicking the on-screen **Stop** button or pressing `Esc` twice within one second ends a task—unless a blinking cursor sits inside Skydive's text input, where `Esc` can clear your draft instead of stopping execution.
- **Built-in review pauses:** OpenAI states Skydive pauses for a few seconds and asks for review before consequential actions such as sending messages or permanently deleting files, though the 0.60% unauthorized external communication rate in System Card evaluations argues for keeping eyes on the screen when email or Slack windows are open.

## OpenAI Skydive vs CLI coding agents and screenshot-loop desktop models {#openai-skydive-vs-alternatives}

OpenAI Skydive beats screenshot-based GUI models on interactive responsiveness and beats CLI agents when software has no API, but CLI harnesses and indexed-DOM browser tools remain cheaper, deterministic, and quieter for code, file pipelines, and office environments.

| Dimension | OpenAI Skydive (GPT-6.1 Terra) | Screenshot-Loop Open Models (e.g., DeepSeek V4.1 Flash 1214) | Indexed Browser Agents (e.g., Jev) | CLI / MCP Agents (Codex, Claude Code) & Cloud Agents (Dots) |
|---|---|---|---|---|
| Control surface | Live video + audio over native macOS GUI | Sequential screenshots + coordinate clicks | Indexed DOM actions inside browser | Terminal, APIs, MCP tools, or cloud VMs |
| Latency profile | 17×–26× faster click latency (~2 min OSWorld 2.1, vendor) | Slower multi-turn loops (61.3 s median on Kingy desktop passes) | Sub-second DOM clicks without full video stream | Instant structured tool calls; no UI render waits |
| Best-fit workload | Creative GUI apps (Photoshop, video editors, Shortcuts), live UI coaching, hands-free accessibility | Self-hosted or low-cost API batch GUI tasks ($0.15–$1.20/1M tokens) | High-frequency web workflows | Repo refactors, data pipelines, background cloud tasks |
| Key constraint | macOS-only, $100–$500/mo shared quota, silent-listening burn | Silent side-effect errors without state checks | Browser-only; cannot drive native macOS apps | Cannot operate legacy GUI-only software |

Three comparisons put Skydive's niche in sharp relief across the broader agent landscape covered on [AgentsPulse](/):

- **Vs same-day screenshot-loop desktop models:** On December 14, DeepSeek shipped [DeepSeek V4.1 Flash 1214](/tutorials/deepseek-v4-1-flash-1214-benchmarks/) with 83.3% offline OSWorld V2.1 at $0.15–$1.20 per million tokens, yet independent Kingy Labs trials still showed 61.3-second median desktop passes on screenshot loops. Skydive solves that interactive latency wall at substantially higher operating cost: at implied full-quota rates, a two-minute OSWorld-length task corresponds to roughly $0.15 on Default or ~$1.42 on Fastest, compared with $0.00884 per passing simulated desktop job in Kingy Labs' Flash 1214 trials.
- **Vs indexed browser agents and domain computer-use deployments:** For pure web automation, [Jev's indexed DOM approach](/tutorials/jev-ultrafast-browser-agent/) removes screenshot latency without streaming full-screen video, while enterprise deployments such as [ChatGPT for Healthcare computer-use agents](/tutorials/chatgpt-for-healthcare-computer-use/) show how vertical GUI workflows still hinge on verification accuracy rather than raw click speed alone.
- **Vs asynchronous cloud agents and CLI harnesses:** Unlike OpenAI's cloud-side Dot workflows covered in our [ChatGPT Dotmail auto-review and privacy guide](/tutorials/chatgpt-dotmail/)—or terminal coding runtimes compared in [DeepSeek Harness vs Pi Agent](/tutorials/deepseek-harness-vs-pi-agent/)—Skydive operates synchronously on your local Mac. As engineers pointed out across 1,100+ Hacker News comments, typing still wins in open offices and whenever you need to edit, backspace, and rethink a prompt before an agent acts—making Skydive strongest when used in short, muted-between-tasks bursts on GUI-heavy apps or for accessibility workflows like the disability-advocate video-editing demo OpenAI showcased at launch.

## References {#references}

1. OpenAI, [Meet Skydive](https://openai.com/index/meet-skydive/), December 14, 2026 (announcement, streaming architecture, OSWorld 2.1 timings, and weekly Pro/Business allowances).
2. OpenAI Deployment Safety Hub, [Addendum to GPT-6 Astra System Card: GPT-6.1 Terra — Appendix 10: Skydive](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive), December 14, 2026 (Tables 14–17, Figures 32–44, two-tier safeguard recall, and automated/human red-team results).
3. OpenAI Help Center, [Using Skydive on your Mac](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac), accessed December 15, 2026 (macOS permissions, shortcuts, shared Codex metering, 50% pause behavior, and data retention).
4. Tim Fernholz, [OpenAI's Skydive offers high-speed voice-controlled computer use](https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/), TechCrunch, December 14, 2026 (livestream engineering quotes from Ryan Hileman, Hanson Wang, Ari Weinstein, and Tomer).
5. OpenAI Developer Community, [Meet Skydive: Use your computer at the speed of thought](https://community.openai.com/t/meet-skydive-use-your-computer-at-the-speed-of-thought/1431315), December 14, 2026 (rollout notes and user reports on macOS 26 minimum requirements).
