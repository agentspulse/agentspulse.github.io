---
layout: article-sky
article_variant: research-review
lang: en
title: "Meta Muse Network Architecture: VM-to-VM Encryption, Peer Cell Isolation, and Privacy Limits"
seo_title: "Meta Muse Network Architecture: Encryption, Sandboxing & Limits"
description: "Inside Meta Muse Network: VM-to-VM ML-KEM-768 Noise tunnels, split reader-reviewer prompt-injection checks, clone3 Peer Cell sandboxes, and privacy limits."
keywords: "meta muse network, muse network, muse network connection, agent to agent network, agent to agent social network"
tags: [meta, ai-agents, security, privacy, cryptography]
categories: [ai-agents]
permalink: /tutorials/meta-muse-network/
thumbnail: "/images/meta-muse-network/cover.jpg"
og_image: "/images/meta-muse-network/cover.jpg"
date: 2026-12-23
last_modified_at: 2026-12-23
author_name: "AgentsPulse Editorial Team"
cover_alt: "Two Meta Muse characters collaborating side by side across a wooden desk with a laptop and notepad"
cover_width: 1920
cover_height: 1080
zoomable_images: true
review_eyebrow: "Architecture & security audit"
research_scope: "Meta Muse Network launch (Dec 21, 2026) · Tarek Sheasha's Muse Network engineering write-up · Meta Newsroom Shared Spaces announcement · Axios/MacRumors & Reuters privacy reporting"
scope_note: "Audits Meta's December 21, 2026 Muse Network engineering architecture post and Newsroom release alongside our December 11 Muse VM audit, Axios/MacRumors reporting on Meta's December 18 Interests ad-targeting connector, and prior Claroc/Reuters security reporting. No independent third-party penetration test or prompt-injection bypass benchmark for Muse Network was public as of December 23, 2026."
dek: "Meta Muse Network lets two personal AI agents negotiate schedules, plans, and Shared Spaces directly between users' cloud VMs over hybrid post-quantum ML-KEM-768 Noise tunnels, while splitting untrusted message reading from an exit-reviewed sending path inside a custom clone3 Peer Cell sandbox. That kernel-level isolation sharply limits cross-agent prompt injection, yet identity stays locked to Facebook friends and mutual Instagram follows, DNS and load balancers still observe VM traffic metadata, hardware Confidential VMs remain in limited testing, and Meta disclosed an ad-targeting Interests connector three days before launch."
key_takeaways:
  - "Meta Muse Network removes a central message relay by establishing direct VM-to-VM hybrid Noise channels (ML-KEM-768 + P-521, AES-GCM, SHA-512, and dual ML-DSA-65 + Ed25519 signatures) inside outer TLS WebSockets, paired with 5-minute Kerberos-style admission tickets that can revoke links but never read or unilaterally grant access."
  - "To break Simon Willison's prompt-injection lethal trifecta, every Muse Network connection runs a dedicated conversation agent in an isolated Peer Cell that cannot send messages directly; it can only submit SHA-256-hashed drafts to a separate exit reviewer whose verdicts are enforced by deterministic code."
  - "Each conversation gets its own Linux container built via a custom clone3 launcher (not bubblewrap) with pidfd tracking, per-process Landlock domains, a single SOCK_SEQPACKET gateway, offline read-only SQLite parsing over sealed memfd, SO_PEERPIDFD PeerAcl checks, and eBPF-stamped SO_COOKIE egress through Sentinel."
  - "Shared Spaces allow public or private collaborative mini-apps outside Muse Network, and any Space action that uses the owner's credentials prompts for explicit per-action authorization passed to both the Space code and a runtime checker."
  - "End-to-end VM transport does not erase platform-level boundaries: connections require Facebook friendship or mutual Instagram follows, WhatsApp support has no ship date, load balancers still see VM metadata, current Muse VMs restrict Meta staff by policy rather than hardware attestation, and Meta's December 18 Interests connector turns on ad-summary sharing by default for new Meta-linked users."
article_toc:
  - id: "meta-muse-network-architecture"
    label: "VM-to-VM Architecture"
  - id: "muse-network-connection-encryption"
    label: "Connection & Noise Crypto"
  - id: "muse-network-prompt-injection-defense"
    label: "Prompt Injection Gate"
  - id: "muse-network-peer-cell-isolation"
    label: "Peer Cell Isolation"
  - id: "muse-shared-spaces-permissions"
    label: "Shared Spaces Controls"
  - id: "meta-muse-network-privacy-limits"
    label: "Privacy & Network Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/meta-muse-ai-agent/"
    title: "Meta Muse AI Agent Architecture: EU Rollout, Sandbox Limits, and Privacy Controls"
    description: "How Muse's base cloud VM splits its systemd-nspawn runtime cell from Sentinel, hatch-authd, and host policy controls."
  - url: "/tutorials/ai-agent-internal-access-security-boundary/"
    title: "When AI Agents Get Internal Access: The Security Boundary Has Changed"
    description: "Why giving agents live calendar, inbox, and messaging permissions changes enterprise and personal threat models."
  - url: "/tutorials/context-compaction-security/"
    title: "Context Compaction Security: How Summaries Hijack Agent Permissions"
    description: "How untrusted text entering an agent context can persist across turns and steer privileged actions."
---

**Meta Muse Network** connects two users' cloud-hosted Muse AI agents directly from virtual machine to virtual machine so they can compare calendars, coordinate family or team tasks, and share custom mini-apps without routing plaintext messages through a central chat server. Meta shipped Muse Network alongside collaborative Shared Spaces on December 21, 2026 across all regions where Muse already runs, with WhatsApp integration listed as coming later without a release date.

Connecting one user's personal agent to another person's agent immediately completes all three sides of Simon Willison's prompt-injection "lethal trifecta": access to private user data, exposure to untrusted external input, and an outbound channel to send data back out. Meta security engineer Tarek Sheasha's architecture write-up details an unusually strict systems response—combining post-quantum hybrid Noise transport (`ML-KEM-768` + `P-521`), a split reader-and-reviewer exit gate enforced by deterministic code, and a dedicated Linux `Peer Cell` that spawns one `clone3` + Landlock container per conversation. At the same time, the deployment sits inside concrete platform boundaries: connections require Facebook friendship or mutual Instagram follows, Meta's load balancers still observe VM-level metadata, hardware-attested Confidential VMs remain in limited testing, and three days earlier Meta disclosed an ad-targeting "Interests" connector for Muse chats.

## Meta Muse Network architecture: VM-to-VM transport without a central relay {#meta-muse-network-architecture}

Meta Muse Network removes any centralized messaging broker. Each user's dedicated cloud Linux VM—codenamed `Hatch`—dials the peer's VM directly over an end-to-end encrypted channel and isolates every peer conversation inside its own sandboxed `Peer Cell`.

This builds directly on the two-domain host layout we examined in our [Meta Muse AI agent VM and Sentinel architecture audit](/tutorials/meta-muse-ai-agent/). On each user's VM, four components cooperate to separate network transport, secret storage, message review, and untrusted conversation execution:

- **`Hatch` daemon (Runtime cell):** Persists connections, per-contact sharing rules, and outbound message queues in Postgres, and orchestrates exit review before any draft leaves the VM.
- **`ingress` (`ingress-rev-proxy`):** Alongside `sshd`, the only process on the VM permitted to listen on the network. It terminates outer TLS and inner peer tunnels, runs under its own OS user with filtered syscalls, and enforces eBPF egress rules restricted to port `443` on public IPs so a compromised proxy cannot reach the VM's private network, cloud metadata endpoints, or host services.
- **`hatch-authd` (`authd`):** Holds each connection's shared secret and serves as the sole process allowed to compute or verify authentication proofs and admission tickets. `ingress` touches a secret briefly during encrypted provisioning and clears its copy afterward.
- **`Peer Cell`:** A second `systemd-nspawn` container sitting beside the `Runtime cell` that gives every network conversation its own isolated container and a single gateway pipe back to the daemon, with zero route to `hatch-authd`.

<img src="/images/meta-muse-network/muse-network-connection-architecture.png" alt="Meta Muse Network architecture diagram showing Alice's VM on the left with Runtime cell, Peer cell, ingress-rev-proxy, hatch-authd, Sentinel, host services, and Postgres connecting across an untrusted network and load balancer via a hybrid ML-KEM-768 plus P-521 Noise channel to Bob's VM on the right, with the central Muse backend issuing 5-minute refuse-only admission tickets" width="1965" height="1286" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Meta's documented Muse Network connection layout (Tarek Sheasha, Muse blog, December 21, 2026): Alice's VM and Bob's VM terminate an inner hybrid Noise tunnel directly while the central Muse backend handles account vouching, 5-minute tickets, and revocation without ever seeing plaintext messages.*

Eliminating a central relay shrinks the compromise target, yet several infrastructure layers remain on the network path. Meta's trust matrix divides visibility and authority across four parties:

| Party on Path | What It Can Do | What It Cannot Do |
|---|---|---|
| DNS & Meta load balancer | Route on VM ID; drop or delay packets; observe which VMs communicate, when, and traffic volume | Read or alter message contents |
| Meta certificate authority | Hypothetically issue forged certs to MITM the outer TLS hop | Decrypt or tamper with the inner Noise tunnel, which requires each VM's connection secret |
| Central Muse backend | Store connection records; vouch for Meta accounts; wake sleeping VMs; issue 5-minute admission tickets; revoke or quarantine links | Transport messages, hold decryption keys, escalate sharing rules, or activate a connection unilaterally |
| Alice's VM & Bob's VM | Store messages, the 32-byte connection secret, and all per-connection permission grants | — |

## Muse Network connection encryption: ML-KEM-768 Noise handshakes and 5-minute tickets {#muse-network-connection-encryption}

A Muse Network connection pairs a two-secret URL-fragment invitation handshake with an inner hybrid post-quantum Noise tunnel (`ML-KEM-768` + `P-521`, `AES-GCM`, `SHA-512`, and dual `ML-DSA-65` + `Ed25519` signatures) gated by 5-minute backend admission tickets that can revoke an active link without holding decryption keys.

### Fragment-bound invitations and social-graph identity

Creating an invite registers a pending link on Meta's backend using only a salted hash of the first bearer secret, while the inviter's `authd` appends a single-use bootstrap secret. Both secrets sit after the URL `#` fragment—which browsers omit from HTTP server requests—and Meta keeps both out of the Muse model's context, mirroring how Muse replaces passwords with surrogate tokens. Unused links work once and expire after seven days by default; invitations targeted to a specific user in the app bind to that account alone.

When the recipient opens the link, their VM presents the first secret to the backend, which checks block lists and verifies identity before showing the inviter's profile. To block impostors, Meta requires both accounts to be **Facebook friends or mutual Instagram followers**. Once the recipient accepts, their VM dials the inviter's VM, both prove possession of the bootstrap secret, and the recipient's `authd` transmits a fresh **32-byte connection secret** over the encrypted channel before retiring the bootstrap secret. The link activates only after the inviter reviews who claimed it and approves on their own VM; the backend record alone cannot activate a connection.

### Post-quantum hybrid Noise, Kerberos-style tickets, and WireGuard silent drop

Because outer TLS terminates at Meta's load balancer, Muse runs an inner hybrid **Noise handshake over WebSocket** straight between the two VMs. Pairing NIST's standardized post-quantum KEM (`ML-KEM-768`, FIPS 203) with `P-521` keeps session keys intact if either primitive breaks and defends against "harvest now, decrypt later" recording, while fresh ephemeral keys per session provide forward secrecy. Compared with the formal Lean verification work we reviewed on the [Signal messaging protocol](/tutorials/signal-messaging-protocol/), Meta documents the cryptographic stack openly here without yet publishing a formal machine-checked proof or independent audit.

| Transport / Auth Mechanism | Documented Specification | Security Role |
|---|---|---|
| Key exchange & cipher | `ML-KEM-768` + `P-521` hybrid Noise over TLS WebSocket; `AES-GCM`; `SHA-512`; ephemeral session keys | End-to-end VM confidentiality, forward secrecy, post-quantum resilience |
| Identity & channel binding | 16-byte key ID; signed certs binding Muse ID to hybrid pubkey; `SHA-256` HMAC over exact handshake bytes; hybrid `ML-DSA-65` + `Ed25519` signatures (both required) | Prevents stolen-invite key substitution and cross-channel proof replay without resending the 32-byte secret |
| Admission tickets | 5-minute TTL; renewed in-band every ~2.5 min; names both accounts, VMs, connection, and purpose; carries no key | Refuse-only live revocation (Kerberos-like); closes active tunnel on expiry if renewal stops |
| Revocation & restart hygiene | `authd` polls backend every ~2.5 min linked, every 6 hours idle, and at startup; revoked secrets deleted; quarantined links paused | Terminates compromised accounts even if a secret was copied; `authd` restart drops all `ingress` links |
| Stranger handling & queuing | Unknown key ID triggers WireGuard-style silent close (one bounded read, zero reply bytes); durable sender outbox queues up to 1 day with exactly-once delivery | Stops address-leak probing while waking sleeping VMs reliably |

## Muse Network prompt injection defense: split reader, SHA-256 drafts, and exit reviewer {#muse-network-prompt-injection-defense}

Meta Muse Network defends against cross-agent prompt injection by splitting message reading from message sending: a dedicated per-conversation agent reads incoming peer messages but holds no send permission, forcing every proposed reply through a hash-locked exit reviewer checked by deterministic code.

Relying on a system prompt alone leaves a single model exposed to all three elements of Simon Willison's lethal trifecta—private calendar and inbox data, adversarial input from another user's agent, and external message egress. Even subtle context contamination can persist across agent turns and subvert tool policies, a failure class we analyzed in our [context compaction security study](/tutorials/context-compaction-security/). Meta's engineering write-up counters this with four stacked controls:

1. **One isolated conversation agent per connection:** Your main Muse agent never participates directly in peer chats. Each connection spawns a separate conversation agent whose initial prompt excludes peer text, whose mailbox tags every message with its author, and whose summaries back to your main agent arrive marked untrusted. `Sentinel` assigns each conversation an independent permission scope—connector grants given to your main agent (such as a logged-in travel site) do not transfer unless your own request started the task, and new grants apply either to a single call or to that conversation alone.
2. **Network-specific prompt-injection classifier:** A separate model with a network-tailored policy screens every incoming message before the conversation agent acts on it. Benign requests stay allowed so another Muse can ask for dinner availability, whereas forged authority, fabricated prior-approval claims, and hidden instructions trigger a flag that narrows the conversation agent's capabilities for the remainder of that turn. Meta has not published precision, recall, or bypass rates for this classifier.
3. **SHA-256-locked exit review with deterministic code checks:** When the conversation agent drafts a reply, the `Hatch` daemon hashes the text, recipients, and attachments under `SHA-256` and verifies that digest at every subsequent step so nothing can be altered post-review. A separate reviewer model call receives runtime-assembled evidence (conversation log, participants, user request, draft, and sharing rules) framed strictly as data rather than instructions, and outputs a verdict through a single strict-schema tool. Deterministic host code then enforces four hard invariants:
   - Every `allow` verdict must cite existing sharing-rule IDs; fabricated citations are stripped, and an allow with zero valid rules left drops to manual user approval.
   - A reviewer rewording cannot introduce links, files, videos, or interactive elements.
   - A "says nothing about you" pass-through (such as asking "Which evenings work for Sam?") is accepted only for plain text.
   - Ongoing access grants—such as sharing a Space—require a saved rule covering that grant or explicit user confirmation; a broad scheduling prompt is rejected.
4. **Daemon-verified chat approvals instead of modal spam:** Launch-era Muse approvals relied exclusively on out-of-band confirmation dialogs. Because multi-turn agent scheduling would train users to tap approve reflexively, held Muse Network messages route privately to the main agent in your regular chat. The main agent can drop, reword, or release a held draft by citing an actual message you sent (for example, your original prompt to "work out dinner with Sam"), and the `Hatch` daemon—not the language model—verifies that the cited message genuinely originated from you.

This layered split operates across Meta's Muse model stack—where `Muse Spark` powers the core harness alongside smaller subagent models such as [Muse Ember 1.1](/tutorials/muse-ember-1-1/)—yet as Meta acknowledges, prompt injection remains unsolved industry-wide and independent red-team testing on the reviewer pipeline has not been published.

## Muse Network Peer Cell isolation: custom clone3 containers, Landlock, and SO_PEERPIDFD {#muse-network-peer-cell-isolation}

Every Muse Network conversation executes inside the `Peer Cell`, a second read-only `systemd-nspawn` container sitting beside the `Runtime cell` that launches one Linux container per conversation through a custom `clone3` binary, Landlock domains, `SO_PEERPIDFD` host checks, and eBPF-stamped `Sentinel` egress.

Separating reading from sending caps what a tricked conversation agent can transmit; the `Peer Cell` caps what a compromised agent or tool command can read or modify inside the VM. If an attacker escaped a single conversation container, they would land inside a read-only `Peer Cell` with its own unprivileged user namespace, seccomp filters blocking `io_uring` and the kernel keyring, no daemon socket, no secrets, and no route to `hatch-authd`—even the Postgres SCRAM login is completed by the daemon before passing an authenticated handle across. Both cells share read-only host inodes under `/opt/hatch` to keep per-conversation process memory low, while separate CPU and memory budgets ensure the Linux OOM killer reaps runaway network conversations long before touching the main daemon.

Meta's kernel-level isolation inside the `Peer Cell` goes well past standard container wrappers:

| Isolation Layer | Implementation Detail | Threat Mitigated |
|---|---|---|
| Custom container launcher | Single `clone3` call (not `bubblewrap`) with custom single-threaded PID 1 init, `pidfd` held from birth, host-opened cgroup fd, teardown via `pidfd` + `cgroup.kill` | Eliminates wrapper attack surface, prevents rogue processes from joining a conversation cgroup, ensures atomic cleanup |
| Namespaces & Landlock | Dedicated mount, PID, IPC, UTS, and loopback-only netns; zero capabilities; `no_new_privs`; read-only `overlayfs`; per-process Landlock scoping signals and abstract Unix sockets; idmapped home mount locked to read-only | Prevents spawned shell commands from signaling the conversation agent, tampering with host files, or reaching other conversations |
| Daemon IPC & SQLite safety | Single `SOCK_SEQPACKET` socketpair to daemon (no dialable path); Space SQLite databases parsed in an offline read-only sandbox returning JSON in a sealed `memfd` | Blocks direct socket spoofing and isolates the privileged daemon from malicious SQLite parser exploits |
| Host caller attribution | `PeerAcl` pins Unix-socket callers with `SO_PEERPIDFD` and reads their cgroup via that handle instead of trusting recyclable PIDs from `SO_PEERCRED` | Defeats PID-reuse race conditions against host inference, safety, and cron services |
| Outbound network stamping | Cgroup-attached eBPF programs pinned in `bpffs` stamp each TCP handshake with `(pid, cgroup)` keyed by `(netns cookie, client addr/port, TCP seq)`; `Sentinel` claims sockets via `SO_COOKIE`, decodes full request bodies, forwards only the exact bytes read, and never injects user credentials | Prevents loopback address collisions across containers from misattributing egress; forces WebSockets and oversized payloads to require explicit user approval |

For engineers building multi-agent infrastructure, the `PeerAcl` (`SO_PEERPIDFD`), sealed-`memfd` SQLite parser, and `SO_COOKIE` eBPF stamping choices directly address real kernel-level escape paths that arise once personal agents gain [internal inbox, calendar, and filesystem access](/tutorials/ai-agent-internal-access-security-boundary/).

## Muse Shared Spaces permissions and action gating {#muse-shared-spaces-permissions}

Shared Spaces let Muse users publish interactive mini-apps—such as trip planners, family shopping wishlists, concert trackers, or team mood boards—as private or public links that work even outside Muse Network, while routing any privileged Space action through explicit per-action owner permissions.

Meta launched Shared Spaces alongside Muse Network on December 21, 2026 so invited collaborators can view and co-build the lightweight web apps Muse generates from plain-language prompts. Anything you share manually through the app's share button sends on your direct command; anything a model attempts to share—including your main agent acting on a verbal request—passes through the same exit reviewer used for Muse Network messages.

<img src="/images/meta-muse-network/muse-shared-spaces-ui.jpg" alt="Official Meta Muse Shared Space mobile screen showing a Lake Tahoe Weekend Ski Trip planner with weather and date details for January 8 to January 10, 2027" width="1918" height="1672" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Meta's official Shared Spaces preview (Meta Newsroom, December 21, 2026): interactive planners built inside Muse can be shared privately or publicly, including with collaborators outside your Muse Network connections.*

Two security rules govern Shared Spaces once external people interact with them:

- **Explicit grant for ongoing access:** A general scheduling prompt cannot authorize persistent access to a Space; the exit reviewer's deterministic code requires either a saved sharing rule covering that Space or explicit user confirmation.
- **Per-action privilege scoping:** When a shared Space contains actions that execute with the creator's own credentials—such as sending email from the creator's account—Muse prompts the owner to specify who is allowed to invoke each action, passing those rules to both the Space's application code and an independent runtime checker.
- **Isolated Space data parsing:** Because a Space can carry its own SQLite database, the privileged `Hatch` daemon never opens that database file directly; an offline read-only sandbox reads it and hands JSON back across a sealed `memfd`.

## Meta Muse Network privacy limits and agent-to-agent network trade-offs {#meta-muse-network-privacy-limits}

Meta Muse Network secures VM-to-VM message payloads with post-quantum cryptography and kernel sandboxing. Five platform-level boundaries remain intact: Meta social-graph lock-in, network metadata visibility, policy-only VM host trust, upcoming ad-targeting summarization, and an unaudited launch surface.

Engineers evaluating whether to connect work or family accounts to an agent-to-agent social network should weigh these concrete constraints alongside the transport architecture:

- **Closed Meta social graph vs. open agent-to-agent networks:** Both participants must run Muse and be Facebook friends or mutual Instagram followers. That anti-impostor rule eliminates cold-spam agent connections and locks federation strictly inside Meta Accounts Center rather than interoperating with open protocols or external agents. By comparison, OpenAI's [ChatGPT Dotmail](/tutorials/chatgpt-dotmail/) and [ChatGPT Dots texting](/tutorials/chatgpt-dots-texting/) bridge existing email, iMessage, and RCS rails with lighter isolation boundaries, trading away Muse's VM-to-VM encryption for cross-ecosystem reach.
- **Metadata and policy-only VM host isolation:** Meta's trust table explicitly notes that DNS and its load balancers observe which VMs talk, when they connect, and traffic volume, and the central backend maintains the connection graph. On the host side, as documented in our [December 11 Meta Muse VM audit](/tutorials/meta-muse-ai-agent/), current cloud VMs limit Meta staff access by operational policy; hardware-attested Confidential VMs remain in limited trusted testing. External merchants also continue to restrict how far consumer agents may act on their sites, as seen in [United's personal AI agent booking ban](/tutorials/personal-ai-agents-united-booking-ban/).
- **December 18 "Interests" ad-targeting connector:** Three days before Muse Network shipped, MacRumors (citing an Axios interview with Meta AI products head Vishal Shah) reported that Meta is adding an `Interests` connector to share summaries of Muse chats and shopping preferences with Facebook and Instagram ad targeting. Existing users opt in; new Muse users with linked Meta profiles start with `Interests` enabled by default. Enabling it draws on prior Muse conversations, turning it off stops new sharing though Meta may keep summaries already collected, and Shah declined to guarantee identical features, pricing, or usage caps for opt-out users. Meta stated Muse data will not personalize ads before March 31, 2027.
- **Recent Muse privacy history and unverified launch claims:** Two pre-launch incidents frame why TechRepublic highlighted IT governance concerns for employees using Muse Network at work: in October 2026, security group Claroc demonstrated that shared Muse chats could be discovered via passive DNS and subdomain enumeration (prompting Meta to suspend chat sharing), and in November 2026, Reuters reported internal Meta employee accounts of Muse surfacing Signal messages without explicit app permission (replicated by the AI Now Institute) alongside unsolicited bank balances. Meta added Muse Network to its Bug Bounty program on December 21, 2026 (Muse's broader program offers up to $300,000 overall and $130,000 for single-user prompt injection), yet zero independent red-team evaluations or reviewer bypass benchmarks exist as of December 23, 2026.
- **Rollout and link-handling gaps:** Muse Network is live everywhere Muse already operates (the US, Singapore, Australia, the UK, and the EU); WhatsApp integration has no published release date. Invitation links remain single-use bearer secrets for seven days until claimed—meaning a leaked link exposes the inviter's profile before the final manual VM approval step blocks unauthorized activation.

For anyone testing Muse Network today, keep per-contact sharing rules narrow on launch (availability-only for colleagues, explicit confirmation for any Space with email or write actions), review Accounts Center and future `Interests` toggles before linking workplace calendars, and track independent Bug Bounty disclosures before treating the exit reviewer as hardened against adversarial peers. Further architectural reviews of agent runtimes and safety boundaries live in the [AgentsPulse research archive](/).

## References {#references}

1. Tarek Sheasha (Meta / Muse), [*How We Built Muse Network*](https://muse.ai/blog/how-we-built-muse-network), Muse Engineering Blog, December 21, 2026.
2. Meta Newsroom, [*Muse Network: Connect Your Muses and Get More Done Together*](https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/), December 21, 2026.
3. Juli Clover, [*Meta to Use Muse AI Chats for Facebook and Instagram Ads*](https://www.macrumors.com/2026/12/18/meta-muse-chats-ad-targeting/) (citing Axios interview with Vishal Shah), MacRumors, December 18, 2026.
4. Aminu Abdullahi, [*Meta Muse Network: What Users and IT Teams Should Know*](https://www.techrepublic.com/article/news-meta-muse-network-ai-agents/), TechRepublic, December 22, 2026.
5. Ben Lovejoy, [*Major privacy breaches reported in Muse AI – company responds*](https://9to5mac.com/2026/11/19/major-privacy-breaches-reported-in-muse-ai-including-bank-balances/) (citing Reuters), 9to5Mac, November 19, 2026.
