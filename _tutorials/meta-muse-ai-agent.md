---
layout: article-sky
article_variant: research-review
lang: en
title: "Meta Muse AI Agent Architecture: EU Rollout, Sandbox Limits, and Privacy Controls"
seo_title: "Meta Muse AI Agent: Sandbox Architecture, EU & Privacy"
description: "Meta Muse AI agent is now live in the EU. Inside its systemd-nspawn VM, Sentinel egress control, WhatsApp tool leaks, pricing tiers, and privacy opt-outs."
keywords: "meta muse ai agent, muse ai agent, meta muse pricing, meta muse app, meta muse review"
tags: [meta, ai-agents, security, privacy, whatsapp]
categories: [ai-agents]
permalink: /tutorials/meta-muse-ai-agent/
thumbnail: "/images/meta-muse-ai-agent/cover.jpg"
og_image: "/images/meta-muse-ai-agent/cover.jpg"
date: 2026-12-11
last_modified_at: 2026-12-11
author_name: "AgentsPulse Editorial Team"
cover_alt: "Meta Muse official product graphic showing the blue Muse icon, mascot avatar, and approval chat bubbles for booking and budgeting tasks"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Architecture & privacy audit"
research_scope: "Meta EU rollout (Dec 7, 2026) · Meta Muse safety engineering post · Meta Help Centre privacy & subscription docs · WhatsApp Android 2.26.48.74 unreleased strings"
scope_note: "Cross-checks Meta's December 7 EU announcement, November 23 controls post, Tarek Sheasha's Muse safety architecture write-up, Meta Help Centre privacy and subscription pages, Politico EU's DMA reporting, and GSMArena/ShiftDelete coverage of unreleased WhatsApp Android 2.26.48.74 strings. No independent runtime benchmark or public Confidential VM audit was available as of December 11, 2026."
dek: "Meta rolled out its Muse AI agent across all 27 EU member states on December 7, 2026, putting an unattended cloud Linux VM behind iOS, Android, muse.ai, and WhatsApp. Meta's Sentinel and systemd-nspawn isolation keeps raw passwords away from the model, yet several defaults catch new users off guard: model training starts enabled, Accounts Center auto-links Meta apps, WhatsApp has no switch to hide the Muse icon, and Meta staff access is currently limited by policy rather than hardware encryption."
key_takeaways:
  - "Each Meta Muse AI agent runs inside a dedicated cloud Linux VM split into two security domains: an unprivileged systemd-nspawn runtime cell for the agent harness and host-side systemd services (Sentinel, hatch-authd, privsep, and hatch-safety) that hold OAuth tokens and gate every outbound network call."
  - "Meta uses eBPF cgroup interception plus a custom Linux Security Module hook for tainted egress tracking—once a tool reads user data, it loses automatic allowlisting and must route outbound actions through human approval."
  - "Current Muse VMs protect data from Meta staff via operational policy only; cryptographically verified Muse Confidential VMs remain in limited trusted testing and external source audit."
  - "AI training on Muse interactions is on by default when you first use Muse, signing up with a Meta account auto-connects Facebook, Instagram, and Threads in the same Accounts Center, and deleting chats or uninstalling the mobile app does not stop background VM tasks or wipe MEMORY.md."
  - "Unreleased code in WhatsApp for Android 2.26.48.74 reveals six upcoming Muse tools—one read-only unread-chat lookup plus five write actions to send messages, create polls, start groups, create chat events, and bulk-delete chat media."
article_toc:
  - id: "meta-muse-ai-agent-architecture"
    label: "VM & Sentinel Architecture"
  - id: "meta-muse-eu-rollout-and-whatsapp-tools"
    label: "EU Rollout & WhatsApp Tools"
  - id: "meta-muse-pricing-and-plans"
    label: "Pricing & Usage Caps"
  - id: "meta-muse-privacy-defaults-and-trust-boundaries"
    label: "Privacy Defaults & VM Limits"
  - id: "how-to-turn-off-meta-muse"
    label: "Disconnect, Opt Out & Reset"
  - id: "meta-muse-ai-agent-vs-chatgpt-dots"
    label: "Muse vs. ChatGPT Dots"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/chatgpt-dotmail/"
    title: "ChatGPT Dotmail: Setup, Auto-Review Risks, and Privacy Rules"
    description: "How OpenAI's standalone agent email address isolates Gmail and Outlook compared with Muse's VM connectors."
  - url: "/tutorials/muse-ember-1-1/"
    title: "Muse Ember 1.1: Benchmarks, Pricing, and Independent Eval Limits"
    description: "Benchmarks and API pricing for Meta's subagent model alongside Muse Spark and Muse Wonder."
  - url: "/tutorials/ai-agent-internal-access-security-boundary/"
    title: "When AI Agents Get Internal Access"
    description: "Why giving an agent inbox, calendar, and messaging permissions shifts the security boundary."
---

The **Meta Muse AI agent** went live for adults across all 27 European Union member states on December 7, 2026, bringing Meta's cloud-hosted personal agent to iOS, Android, `muse.ai`, and WhatsApp. Three days later, unreleased strings in WhatsApp for Android 2.26.48.74 revealed six upcoming Muse tools—including direct write actions to send messages, build polls, create groups, and bulk-delete chat media.

Behind the consumer interface, every Muse account provisions an always-on cloud Linux virtual machine (codenamed `Hatch`) running Muse Spark with shell, browser, and connector access. Meta's `systemd-nspawn` container and `Sentinel` egress proxy keep raw passwords and OAuth tokens away from the model, while four operational boundaries remain for EU and global users: model training starts enabled by default, signing up with a Meta account auto-links Accounts Center apps, current VMs limit Meta staff access by policy instead of hardware encryption, and WhatsApp offers no setting to hide the Muse icon.

## Meta Muse AI agent architecture: systemd-nspawn, Sentinel, and tainted egress {#meta-muse-ai-agent-architecture}

The Meta Muse AI agent separates untrusted model execution from credentials and network permissions by splitting each user's dedicated Linux VM into two security domains: a locked-down `systemd-nspawn` runtime cell and a set of host-side systemd services controlled by an independent `Sentinel` authority.

Meta security engineer Tarek Sheasha documented this design in *"How We Built Safety Into Muse"*. Meta assumes the model will encounter prompt injections over untrusted web pages and emails, so it isolates every layer that touches secrets or external traffic away from the agent harness.

<img src="/images/meta-muse-ai-agent/muse-system-architecture.png" alt="Meta Muse system architecture diagram showing User Control clients on the left, a User VM in the center split between a systemd-nspawn runtime cell with LUKS persistent storage and host-side services including hatch-safety, hatch-authd, postgres, privsep, and Sentinel communicating via Unix domain sockets with SO_PEERCRED, and External Services on the right" width="2000" height="956" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Meta's documented Muse VM architecture (Tarek Sheasha, Muse blog, September 8, 2026): the agent harness stays inside the `systemd-nspawn` runtime cell while credentials, classifier checks, and outbound approvals run outside on the VM host.*

### Runtime cell vs. host-side security services

Inside the `systemd-nspawn` runtime cell, the `hatch` daemon runs the agent harness, workspace files, memory files, a full Debian root filesystem backed by LUKS-encrypted persistent storage, and an `execd` seccomp sandbox. Container `root` maps to an unprivileged host user, system calls such as `io_uring` are filtered out, and kernel capabilities including `CAP_SYS_PTRACE` and `CAP_NET_ADMIN` are stripped. The runtime cell holds no host secrets and no `Sentinel` state.

All security-sensitive work runs outside that cell as separate host systemd units communicating over Unix domain sockets authenticated by kernel `SO_PEERCRED` and peer ACLs—leaving no static inter-process API keys to steal:

| VM Component | Location | Responsibility | Isolation Primitive |
|---|---|---|---|
| `hatch` daemon & `execd` | `systemd-nspawn` cell | Runs Muse Spark harness, workspace, and user tools | Unprivileged user namespace, seccomp filters, no `io_uring` / `CAP_SYS_PTRACE` / `CAP_NET_ADMIN` |
| `hatch-safety` | Host systemd unit | Runs independent risk and prompt-injection classifiers on model inputs/outputs | Out-of-cell; prompt injection inside cell cannot disable classifiers |
| `privsep` workers | Host systemd units | Execute built-in connector business logic (mail, calendar, etc.) | Per-worker systemd sandbox + cgroup credential allowlist |
| `hatch-authd` | Host systemd unit | Stores OAuth tokens & captured passwords inside the user's VM; issues surrogate tokens | Model and runtime cell only ever see surrogate placeholders |
| `Sentinel` | Host systemd unit | Sole permission authority for connector actions and all L4/L7 network egress | `veth` forward proxy, eBPF filtering, SSRF validation, TLS inspection, JIT credential insertion |
| `postgres` | Host service | Persistent application state | Separated from runtime cell and credential store |

Because built-in connector CLIs inside the runtime cell only parse arguments and pass typed parameters plus file descriptors over Unix sockets to `privsep`, a prompt-injected agent cannot rewrite connector code to harvest another service's credentials. Meta notes that a calendar worker is pinned by cgroup so it cannot request email credentials from `hatch-authd`.

### Tainted egress, browser isolation, and checkout controls

To stop silent data exfiltration without prompting users on every harmless web fetch, Meta implements kernel-level **tainted egress** tracking. Every tool process starts clean; the moment it reads user data, an eBPF program attached to a custom Linux Security Module (LSM) hook propagates a taint flag, while eBPF cgroup hooks intercept outbound traffic. Clean requests matching strict policies can pass automatically, whereas tainted or unverifiable processes lose auto-allow eligibility and fall back to normal `Sentinel` review.

Three high-risk surfaces receive extra containment:

- **Browser subagent:** Muse runs real Chromium managed by an external Chrome DevTools Protocol (CDP) proxy. The browser subagent only receives Accessibility Tree snapshots rather than the raw DOM, cannot execute JavaScript inside the page, has DevTools disabled, and pauses completely whenever the user takes over or the Credential Capture UI fills a login form.
- **Email connector:** Deterministic filters and classifiers strip one-time passcodes (OTPs), password-reset links, and magic login links before the model sees connected email, reducing the risk of account takeover through an inbox connector.
- **Shopping and checkout:** On sites without saved cards, Meta's wallet integrates with Stripe Link (with Shop Pay listed as upcoming) to mint a one-time virtual card bound to a specific merchant, amount, and expiry window. Purchases require explicit human approval every time via an out-of-band client dialog routed directly back to `Sentinel` rather than through chat text.

Meta opened a public Muse Bug Bounty offering up to **$300,000** for valid vulnerability reports, including up to **$130,000** for a successful single-user prompt-injection attack. Meta's engineering post states plainly that prompt injection remains unsolved industry-wide and designs these layers to cap blast radius. That matches the broader [internal-access security boundary shift](/tutorials/ai-agent-internal-access-security-boundary/) whenever agents hold live inbox and browser sessions.

## Meta Muse EU rollout and WhatsApp tools: availability and Android 2.26.48.74 changes {#meta-muse-eu-rollout-and-whatsapp-tools}

Meta opened the Meta Muse AI agent to adults aged 18 and over across all 27 EU member states on December 7, 2026 on iOS, Android, `muse.ai`, and WhatsApp—three months after its September 8 US debut and two weeks after the November 23 UK launch.

The geographic rollout moved through five waves: the United States (September 8), Singapore (October 27), Australia (November 17), the United Kingdom (November 23), and the EU (December 7). Meta states that Muse is powered by **Muse Spark** (with its safety post specifically citing Muse Spark 1.3 for prompt-injection awareness and browser control), sitting in the same model family alongside Meta's lower-cost subagent model we audited in our [Muse Ember 1.1 benchmarks and pricing breakdown](/tutorials/muse-ember-1-1/). Support for Meta AI glasses is listed as "coming in the months ahead" rather than available in the EU at launch.

Two concrete gaps stand out in the EU release compared with earlier regions:

- **Unnamed local partners and retail friction:** Unlike the UK launch—where Sainsbury's, M&S, and easyJet signed on as named connectors—Meta's EU announcement mentions "local connector partners" without naming a single European retailer or airline. Meanwhile, TNW (citing Fortune) notes that Amazon still blocks Muse from its store while the two companies remain in talks, echoing the commercial pushback examined in our analysis of [personal AI agents and United's booking ban](/tutorials/personal-ai-agents-united-booking-ban/).
- **Active EU regulatory scrutiny:** Politico EU reported on December 7 that Meta notified the European Commission ahead of launch, and a Commission spokesperson said releasing Muse would affect Meta's "overall compliance" with EU Digital Markets Act (DMA) competition rules, with discussions ongoing. Ireland's Data Protection Commission (DPC) also held talks with Meta prior to the rollout.

### WhatsApp Android 2.26.48.74 unreleased Muse tools

Inside WhatsApp today, Muse acts as a contact you message directly; it answers prompts and runs cloud tasks, while leaving your other WhatsApp chats untouched. That boundary looks set to expand. According to GSMArena (December 10) and ShiftDelete (December 11), citing tipster Abhishek Yadav, unreleased code in **WhatsApp for Android 2.26.48.74** (compared with 2.26.47.82) adds strings for six new Muse tools:

| Unreleased Tool (Android 2.26.48.74) | Access Type | Documented String Behavior | Current Status |
|---|---|---|---|
| Unread chats | Read-only | Lists chats with unread messages, newest first | Unreleased code |
| Send a message | Write | Sends a plain-text message to a chat ("actually delivers the message") | Unreleased code |
| Polls | Write | Creates a poll inside an existing 1:1 or group chat | Unreleased code |
| New groups | Write | Creates a WhatsApp group with a subject and initial participants | Unreleased code |
| Calendar / chat events | Write | Creates a WhatsApp event tied to an existing chat; separate string notes device calendar access starts off and must be allowed in the Muse chat first | Unreleased code |
| Media cleanup | Write | Bulk-deletes photos and videos from a single chat based on criteria | Unreleased code |

Five of the six tools are labeled as write actions, shifting Muse from a passive WhatsApp contact to an agent that can send messages and delete media across threads. None of these tools are live in WhatsApp beta yet, Meta has announced no ship date, and strings discovered in APK builds can change or be dropped before release. ShiftDelete also notes that the expansion arrives as Meta tightens WhatsApp rules for third-party assistants, with rival assistant Instinct exiting WhatsApp in the US and most other countries while remaining available in Turkey.

## Meta Muse pricing and plans: free limits, Power $20, and Maximum $100 {#meta-muse-pricing-and-plans}

Meta Muse is free to use with a rolling usage cap, while Meta's Help Center documents two paid subscription tiers for heavier workloads: **Power at $20/month** (500M Muse tokens per week and 10 phone calls per day) and **Maximum at $100/month** (3B Muse tokens per week and 20 phone calls per day).

| Plan | Price (Meta Help Center) | Weekly Token Allowance | Daily Phone Calls | Key Regional Caveat |
|---|---|---|---|---|
| **Free** | $0 | Rolling free usage limit (exact token cap undisclosed) | Not listed in paid tier table | Available across US, UK, EU, Singapore, Australia |
| **Power** | $20 / month | 500M Muse tokens / week | 10 phone calls / day | Benefits & availability vary by region and account |
| **Maximum** | $100 / month | 3B Muse tokens / week | 20 phone calls / day | Business phone calling is documented for US users |

Meta's Help Center explicitly warns that "Muse subscription benefits and availability may vary by region and account" and that subscribers must be 18+ (or the age of majority), hold a Meta account, and sit in a supported country. For European users specifically, Meta's December 7 EU newsroom post confirms optional paid plans exist without publishing euro pricing or confirming whether the US business phone-calling quota applies in EU member states. Subscriptions renew monthly through the Meta Muse app or `muse.ai` until canceled.

## Meta Muse privacy defaults and trust boundaries: current VM vs. Confidential VM {#meta-muse-privacy-defaults-and-trust-boundaries}

Meta's current Muse VMs isolate your data from other users and from Meta's advertising systems, with three defaults and one unfinished hardware boundary to check before connecting an inbox or social account: model training starts **on** by default, signing up with a Meta account auto-connects Accounts Center apps, and Meta staff access is currently limited by operational policy instead of cryptographic isolation.

### Default-on model training and Accounts Center auto-linking

Meta's Help Centre guide *"How Muse handles your privacy, safety and security"* confirms that using your interactions—including conversations, tool calls, and subagent trajectories—to train Meta's AI models is **enabled when you first use Muse**. You can switch it off under **Settings > Data controls**, and Meta states the change applies retroactively to earlier interactions while stripping categories of PII (names, email addresses, phone numbers, and Social Security numbers) when training is on.

Two finer details appear only when reading Meta's privacy documents side by side:

- **Email training wording gap:** Meta's December 7 EU newsroom post states that Meta does not use interactions containing private messages—such as emails or Instagram Direct Messages—to develop and improve its AI models. However, Meta's separate Help Centre page *"Information for people who don't use Muse"* states that information from emails sent to or shared with an `@muse.ai` address "may be used to develop and improve our AI models, depending on the Muse user's settings."
- **Automatic Meta app linking and indirect ads:** Signing up with an existing Meta account automatically links Facebook, Instagram, and Threads if they sit in the same Accounts Center. While Meta commits that Muse chats and VM contents are never shared with Meta's ad systems, Meta's safety blog explicitly notes that Muse's web browsing and Marketplace actions still appear as your activity—meaning merchants you visit or Marketplace items Muse checks can still indirectly shape the ads you see on Instagram or Facebook.

### Current cloud VM vs. upcoming Muse Confidential VM

Every Muse user gets an isolated cloud VM with LUKS-encrypted persistent storage and continuous backups. In its current release, Meta restricts employee access to that VM through operational policy while reserving access when needed "to support, protect, or operate the service."

To close that gap, Meta is building **Muse Confidential VM**, designed to prevent Meta itself from inspecting VM contents through cryptographic isolation and public verification. As of December 2026, Confidential VM is still restricted to a small group of trusted testers while external auditors review its design and source code; it is not yet selectable by general US, UK, or EU users. That mirrors the distinction between policy-backed zero data retention and hardware-attested enclaves examined in our [OpenAI Private Inference vs. ZDR breakdown](/tutorials/openai-private-inference/).

## How to turn off Meta Muse and disconnect it from WhatsApp {#how-to-turn-off-meta-muse}

Meta documents no single off switch for Muse, and WhatsApp provides no built-in setting to hide the Muse button on the Chats tab. Because Muse runs on a cloud VM rather than on your phone, closing or uninstalling the Meta Muse app leaves background tasks running and connectors active until you revoke them separately.

### Five steps to stop Muse, opt out of training, and wipe VM data

If you activated Muse in WhatsApp or the standalone app and want to shut down its access cleanly, handle each layer in order:

1. **Disconnect Muse inside WhatsApp:** On your primary phone (not WhatsApp Web), open the Muse chat, tap Muse's profile name or picture, choose **Disconnect**, and then delete the chat thread. That stops WhatsApp message access, though the floating Muse icon on the Chats tab remains visible.
2. **Revoke connectors and Accounts Center links:** Inside the Meta Muse app or `muse.ai`, open **Settings** to remove third-party connectors (such as Gmail, Google Calendar, or retail logins) and review linked Facebook, Instagram, and Threads accounts in **Accounts Centre**.
3. **Disable model training:** Go to **Settings > Data controls** and toggle off AI model training. Meta states turning this off also excludes prior Muse interactions from future model development.
4. **Clear memory or run Reset Muse:** Deleting individual messages or side chats removes the transcript while leaving facts Muse already wrote into files such as `MEMORY.md`. Asking Muse to `forget` a topic only removes references "to the best of its ability"; to delete all chats, workspace files, and active cloud data at once, run **Reset Muse** under **Settings > Data controls**.
5. **EU / UK non-user or third-party data forms:** If someone else's Muse processed your email or details, Meta's Help Centre notes it can only honor data-subject requests for data linked to an identifiable account; EU and UK residents can still submit objections for Meta product data via account settings or report third-party personal data in AI outputs through Meta's dedicated EU/UK form.

## Meta Muse AI agent vs. ChatGPT Dots and Dotmail: permission boundary comparison {#meta-muse-ai-agent-vs-chatgpt-dots}

Both Meta Muse and OpenAI's ChatGPT Dots expanded into the European Union in early December 2026 with opposite permission designs: Muse connects directly to your inbox, browser sessions, and Meta apps inside a cloud Linux VM, while OpenAI's [ChatGPT Dotmail](/tutorials/chatgpt-dotmail/) and [ChatGPT Dots Texting](/tutorials/chatgpt-dots-texting/) route messages through a standalone `@dotmail.com` address or SMS/iMessage thread without touching Gmail or Outlook credentials.

| Dimension | Meta Muse AI Agent | OpenAI ChatGPT Dots / Dotmail |
|---|---|---|
| **EU Availability (Dec 2026)** | Live across all 27 EU countries (Dec 7, 18+) | Expanded in the EU the prior week; Dotmail rolling out to Pro/Business globally |
| **Execution Environment** | Dedicated cloud Linux VM (`systemd-nspawn` + Chromium browser + shell) | Managed OpenAI runtime; standalone `@dotmail.com` email or Linq texting channel |
| **Inbox & App Access** | Direct OAuth connectors + captured browser credentials (`hatch-authd`), auto-links Accounts Center Meta apps | No Gmail/Outlook OAuth required; you forward or CC specific threads to your dot |
| **Outbound Approval Model** | Out-of-band `Sentinel` dialogs; purchases require approval every time; eBPF tainted egress blocks silent exfiltration | Private forwards return drafts; CC'ing others triggers Auto-review, which can send Reply-All without asking |
| **Pricing Structure** | Free tier + Power ($20/mo, 500M tokens/wk) + Maximum ($100/mo, 3B tokens/wk) | Tied to ChatGPT Pro / Business / Enterprise preview (Plus Dotmail listed as coming soon) |
| **Hardware Confidentiality** | Standard VM today (policy-restricted); Confidential VM in trusted testing | Standard cloud terms; separate Enterprise/Confidential controls |

For users evaluating which permission model fits real workflows, the trade-off echoes what we saw in [Claude Approvals](/tutorials/claude-approvals/): Muse's out-of-band `Sentinel` dialogs and Stripe Link virtual cards give stronger enforcement per checkout and credential hop than pure prompt-level checks, yet connecting live OAuth accounts and an always-on cloud VM creates a much wider surface to audit if you ever want to walk away. Before connecting personal email or calendar data to Muse in the EU, switch off model training in **Settings > Data controls**, audit **Accounts Centre** links, keep connectors read-only until needed, and treat the current VM as policy-protected rather than hardware-confidential until Meta ships public Confidential VM verification.

## References {#references}

1. Meta Newsroom, ["Meet Muse: Your Personal AI Agent, Now in the EU"](https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/), December 7, 2026.
2. Tarek Sheasha (Meta / Muse Engineering), ["How We Built Safety Into Muse"](https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse), September 8, 2026.
3. Meta Newsroom, ["Muse Is Rolling Out to More People Around the World: Muse Does the Work. You Stay in Control"](https://about.fb.com/news/2026/11/muse-is-rolling-out-to-more-people-around-the-world-muse-does-the-work-you-stay-in-control/), November 23, 2026.
4. Meta Help Centre, ["How Muse handles your privacy, safety and security"](https://www.meta.com/en-gb/help/superintelligence/1047255454427887/), accessed December 11, 2026.
5. Meta Help Centre, ["Information for people who don't use Muse"](https://www.meta.com/en-gb/help/superintelligence/4532990443643263/), accessed December 11, 2026.
