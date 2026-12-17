---
layout: article-sky
article_variant: research-review
lang: en
title: "Cohere North Code Architecture: Governance Layer, Model Vault Limits, and vs North Mini Code"
seo_title: "Cohere North Code Architecture: Governance & Model Vault"
description: "Cohere North Code architecture: OpenCode and T3 Code harness, central governance, cubic PR security review, Model Vault Encrypted limits, and 2027 on-prem."
keywords: "cohere north code, cohere north, north code, cohere north mini code 1.0, cohere model vault"
tags: [cohere, ai-coding-agents, enterprise-governance, security, model-vault]
categories: [ai-coding-agents]
permalink: /tutorials/cohere-north-code/
thumbnail: "/images/cohere-north-code/cover.jpg"
og_image: "/images/cohere-north-code/cover.jpg"
date: 2026-12-17
last_modified_at: 2026-12-17
author_name: "AgentsPulse Editorial Team"
cover_alt: "Official Cohere North Code launch graphic with white wordmark and Cohere emblem over a dark green ASCII character grid"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Architecture & deployment audit"
research_scope: "Cohere Introducing North Code launch post (Dec 17, 2026) · Cohere AISLE and cubic acquisition announcement (Nov 13, 2026) · Cohere Open Models on Model Vault documentation & compatibility matrix · Cohere North Mini Code 1.0 model docs & Hugging Face release notes (Jun 9, 2026) · BetaKit interview with Paul Sanglé-Ferrière (Dec 17, 2026), all verified December 17, 2026"
scope_note: "Cohere North Code is an enterprise-only product sold via direct sales with no self-serve trial; we did not deploy a live tenant or benchmark its proprietary pre-merge security model. Every architectural detail, deployment milestone, and compatibility limit below comes from Cohere's published launch documentation, Model Vault matrices, North Mini Code specifications, and on-the-record executive interviews."
dek: "Cohere North Code combines OpenCode and T3 Code harnesses, a central policy gateway, cubic-based PR security review, and Model Vault routing into one enterprise coding platform—yet customer VPC and on-premises deployments wait until 2027, and Model Vault Encrypted currently excludes Command, DeepSeek, GLM, and NVIDIA Nemotron."
key_takeaways:
  - "Cohere North Code is an enterprise coding platform (sold separately from the Cohere North workplace suite), whereas North Mini Code 1.0 is an Apache 2.0 30B/3B MoE open-weight coding model released in June 2026."
  - "The platform stitches together four layers Cohere shipped or acquired across 2026: OpenCode and T3 Code open-source harnesses, a central governance proxy with downward-only policy inheritance, cubic-backed PR review plus an optional cyber-model security check, and model-agnostic routing across Model Vault, Bedrock, Azure, Vertex AI, and self-hosted GPUs."
  - "Sovereign deployment ships in stages: December 2026 deployments run on dedicated Cohere-hosted infrastructure, while customer cloud accounts and on-premises installations are scheduled for 2027."
  - "Cohere's published Model Vault matrix shows a critical confidential-computing gap: Model Vault Encrypted (data encrypted in use) is US-only today and excludes Command, DeepSeek, GLM, MiMo, NVIDIA Nemotron, and Hy3."
  - "Cohere reports 3x higher internal engineer usage than its prior top coding tool and nearly 90% four-week retention, but has published no public per-seat pricing, coding-speed benchmarks, or vulnerability false-positive rates."
article_toc:
  - id: "cohere-north-code-architecture"
    label: "Four-Layer Architecture"
  - id: "north-code-vs-north-mini-code"
    label: "North Code vs North Mini Code"
  - id: "north-code-security-review"
    label: "cubic & Cyber PR Security Review"
  - id: "sovereign-deployment-model-vault"
    label: "Sovereign Deployment & Model Vault"
  - id: "governance-comparison"
    label: "Governance vs Coding Rivals"
  - id: "pricing-and-adoption-audit"
    label: "Pricing & Adoption Audit"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/t3-code/"
    title: "T3 Code: The Open-Source Control Plane for Claude Code and Codex"
    description: "Architecture of one of the open-source coding harnesses Cohere built North Code on top of."
  - url: "/tutorials/model-gateway-enterprise-ai-control-plane/"
    title: "The Model Gateway Is Becoming the Control Plane for Enterprise AI"
    description: "Why routing every agent call through a central policy and budget proxy is replacing per-tool controls."
  - url: "/tutorials/openai-private-inference/"
    title: "OpenAI Private Inference vs ZDR: What Confidential Computing Covers"
    description: "How confidential computing for data in use differs from single-tenant isolation and zero data retention."
---

**Cohere North Code** launches on December 17, 2026 as Cohere's enterprise AI coding platform—sold as a separate subscription from its existing **Cohere North** workplace suite—pairing multi-model coding agents with automated pull-request review, optional pre-merge security scanning, and a single governance proxy across developer laptops and cloud sandboxes. Three operational boundaries define what enterprise teams actually get at launch: the stack assembles open-source harnesses (`OpenCode` and `T3 Code`) alongside Cohere's November 2026 acquisitions (`cubic` and `AISLE`), December 2026 deployments run on dedicated Cohere-managed infrastructure while customer cloud accounts and on-premises installations wait until 2027, and **Model Vault Encrypted** currently excludes every flagship coding model in Cohere's catalog (`Command`, `DeepSeek`, `GLM`, `MiMo`, and `NVIDIA Nemotron`).

Those details resolve two immediate ambiguities for platform and security teams researching **Cohere North Code** alongside broader [AgentsPulse enterprise agent architecture audits](/). First, search results for the name still surface five pages about **Cohere North Mini Code 1.0**, an Apache 2.0 open-weight coding model Cohere released in June 2026. Second, Cohere's "sovereign AI coding platform" positioning spans two distinct technical boundaries today: single-tenant managed hosting with zero data retention on Cohere's hardware versus customer-premise deployment and hardware-encrypted inference in use.

## Cohere North Code architecture: how the four layers fit together {#cohere-north-code-architecture}

Cohere North Code separates agent execution, policy enforcement, pull-request verification, and model hosting into four decoupled layers so platform teams can swap underlying LLMs without changing developer workflows or loosening security rules. Every model call—whether triggered from a developer laptop or an automated cloud sandbox—routes through one central governance layer before reaching an approved inference endpoint.

| Architecture layer | Concrete components named by Cohere | Primary runtime location | What platform admins control |
|---|---|---|---|
| **1. Agent harness & UX** | Built on **OpenCode**, **T3 Code**, additional OSS libraries, desktop app + background automations | Developer laptop (signed MDM installer) and cloud sandboxes | Pinned client versions, shared skills, standard coding instructions, scheduled/webhook triggers |
| **2. Central governance plane** | Single policy proxy, hierarchical RBAC, budget caps, corporate SSO, exportable audit logs | Dedicated Cohere tenant today; customer cloud & on-prem planned for 2027 | Allowed models, tools, shell commands, MCP servers, human-approval gates, blocked actions, per-user/team spend caps |
| **3. PR review & security layer** | Code review engine built on **cubic** (acquired Nov 2026) + optional pre-merge check via Cohere's proprietary cyber-capable model | Triggered on pull-request open, repository scan on request, or one-click fix loop | Mandatory first-pass PR review, test generation, optional pre-merge vulnerability check |
| **4. Model routing & inference** | **Cohere Model Vault**, self-hosted open-weight GPU endpoints, Amazon Bedrock, Microsoft Azure, Google Vertex AI | Cohere regional single-tenant GPUs (US/EU/Canada), customer GPUs, or existing cloud contracts | Organization-approved model catalog and single-setting team default model switch |

### OpenCode and T3 Code execution harness

Cohere built North Code's client and agent runtime on top of **OpenCode**, [T3 Code](/tutorials/t3-code/), and supporting open-source libraries, then added an enterprise hardening and governance layer. That open-source base fits North Code's model-agnostic routing design: OpenCode and T3 Code drive terminal and repository workflows across multiple model providers without locking prompts to a single lab's CLI.

<img src="/images/cohere-north-code/north-code-build-workspace.png" alt="Cohere North Code desktop workspace showing an agent prototyping Jira ticket KES-142, editing refund TypeScript files, running npm test, and opening GitHub PR #218" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Cohere North Code's desktop Build workspace executing a Jira ticket (KES-142), running local tests, and opening PR #218 with file, skill, and command mentions. Source: Cohere Introducing North Code launch post (Dec 17, 2026).*

In Cohere's Build workspace preview, developers interact through project-scoped threads supporting `@ files`, `$ skills`, and `/ commands`, while background automations run on cron schedules (dependency updates, overnight migrations) or inbound webhooks (failed CI builds, new Jira bugs). IT teams distribute the client via standard device-management tools (MDM) using signed installers and strict version pinning, syncing user seats and permissions through corporate single sign-on (SSO).

### Central governance layer and hierarchical policies

North Code's architectural core is a [central model and agent gateway](/tutorials/model-gateway-enterprise-ai-control-plane/) positioned between every agent runtime and every model endpoint. In a December 17, 2026 interview with BetaKit, Paul Sanglé-Ferrière—director of Cohere's coding vertical and founder of cubic—stated the exact threat model driving that proxy: *"What people are really scared [of] is that a developer runs an AI agent, that agent goes rogue, and takes all your code and customer data and uploads it to the internet."*

Cohere enforces two structural controls across developer laptops and cloud sandboxes to bound that failure mode:

- **Downward-only policy inheritance:** Administrators specify which models, tools, shell commands, and [Model Context Protocol (MCP) servers](/tutorials/stateless-mcp-agent-gateway/) each group may invoke, which commands pause for human approval, and which actions are blocked outright. Individual teams and repositories can tighten inherited policies, never loosen them.
- **Split transcript and prompt routing:** Local agent conversation transcripts remain on the developer's laptop, while prompts and source snippets travel only to model endpoints approved in the central control plane. Every model request is written to an exportable audit log tied to per-user and per-team spend caps.

Platform teams centrally publish internal MCP servers, reusable skills, and repository instructions—wiring agents into code hosts, CI/CD pipelines, issue trackers, and internal documentation while blocking unvetted third-party MCP endpoints on corporate laptops. This architecture treats [internal agent tool access as a hard security boundary](/tutorials/ai-agent-internal-access-security-boundary/) enforced above individual developer machines.

## Cohere North Code vs North Mini Code 1.0: platform vs open-weight model {#north-code-vs-north-mini-code}

**Cohere North Code** is a commercial enterprise coding platform launched on December 17, 2026, while **Cohere North Mini Code 1.0** is an Apache 2.0 open-weight Mixture-of-Experts coding model released six months earlier on June 9, 2026. Teams can run North Mini Code 1.0 inside North Code—alongside external frontier models—or download North Mini Code's weights directly without buying a North Code subscription.

Because Google search results for `cohere north code` currently mix both releases across the top seven slots, engineering teams evaluating Cohere's developer stack need an explicit comparison between the model and the platform:

| Dimension | Cohere North Code (Dec 17, 2026) | Cohere North Mini Code 1.0 (Jun 9, 2026) |
|---|---|---|
| **Product type** | Governed enterprise AI coding platform (agents, PR review, admin control plane) | Open-weight agentic coding LLM (`north-mini-code-1.0`) |
| **License & commercial terms** | Proprietary enterprise subscription (separate from Cohere North workplace AI); direct sales | **Apache 2.0** open weights on Hugging Face (`bf16`, `fp8`, `w4a16`) and Ollama |
| **Model architecture / scope** | Model-agnostic router supporting Cohere, NVIDIA Nemotron, DeepSeek, Bedrock, Azure, Vertex AI, and self-hosted GPUs | 30B total / **3B active** MoE (128 experts, 8 active/token; 3:1 sliding-window RoPE to global NoPE), 256K context, 64K max output |
| **Minimum deployment footprint** | Dedicated Cohere-managed tenant today; customer VPC and on-prem planned for 2027 | Single `1× H100` at FP8 or FP4; also hosted on Cohere API, Model Vault, and OpenRouter |
| **Published coding benchmarks** | None published at launch (only internal token-usage adoption multiples) | `33.4` on Artificial Analysis Coding Index; Cohere reports up to `2.8×` higher output throughput and `30%` lower inter-token latency vs Devstral Small 2 |

Small teams or individual developers who only need a fast local coding model inside OpenCode or Ollama can run North Mini Code 1.0 directly under Apache 2.0 with zero enterprise contract. Cohere North Code addresses a separate problem: regulated engineering organizations running multiple frontier and open-weight models that require unified laptop governance, MCP allowlists, pull-request review, and per-team spend caps.

## Cohere North Code security review: cubic PR checks and cyber model limits {#north-code-security-review}

North Code runs automated code review the moment a pull request opens—built on **cubic**, the London-based AI code-review startup Cohere acquired on November 13, 2026—and layers an optional pre-merge security check powered by a proprietary cyber-capable model trained by Cohere. When the reviewer flags a bug or vulnerability, engineers or agents can inspect the explanation, challenge the finding, or apply the proposed fix in one click.

<img src="/images/cohere-north-code/north-code-pr-review.png" alt="Cohere North Code pull request review bot flagging a P1 partial-refund race condition in src/refunds/issue.ts with an explanation and Fix with North Code button" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Cohere North Code's GitHub pull-request review bot flagging a P1 partial-refund check flaw in `src/refunds/issue.ts`, explaining the concurrent-request edge case, and offering a one-click fix trigger. Source: Cohere Introducing North Code launch post (Dec 17, 2026).*

Cohere's launch example illustrates the exact diff workflow: in a payment refund handler (`src/refunds/issue.ts`), `north-code bot` flags a P1 logic flaw where checking each partial refund independently against `charge.capturedAmount` lets a `$60` refund and a `$50` refund both pass on a `$100` charge, recommends checking remaining balance inside the same database transaction as the insert, and exposes both a collapsible agent prompt and a `Fix with North Code` button. Beyond PR diffs, the review layer generates unit tests on request and scans repositories for vulnerabilities on demand.

The security stack ties back to two November 13, 2026 acquisitions folded into Cohere's sovereign roadmap: **cubic** (whose code-review agents already supported on-premises and air-gapped environments, now leading Cohere's secure coding vertical under Paul Sanglé-Ferrière) and **AISLE** (an autonomous vulnerability discovery and remediation firm whose co-founders now lead **Cohere Cyber**, corporate CISO duties, and AI security research from a Prague engineering center).

What security teams cannot verify yet from public material is the accuracy of that optional pre-merge security model. Cohere's December 17 announcement omits the model name, parameter count, vulnerability-detection recall, false-positive rate, and PR latency overhead. Teams familiar with public offensive and patching suites—such as [CWE-Bench v2 or ExploitBench PLUS runs on specialized security models](/tutorials/gemini-titanium-benchmarks/)—will need to measure signal-to-noise ratio on historical vulnerabilities during a pilot while keeping existing SAST, dependency scanners, and human security review in place.

## Cohere North Code sovereign deployment and Model Vault Encrypted limits {#sovereign-deployment-model-vault}

At launch on December 17, 2026, North Code's "sovereign deployment" means running on **dedicated Cohere-managed infrastructure reserved for one organization**—while customer cloud-account (VPC) and on-premises installations are scheduled for 2027. Furthermore, Cohere's published Model Vault compatibility matrix shows that **Model Vault Encrypted** (confidential computing that hides prompts and outputs in use from both Cohere and cloud providers) is currently US-only and excludes every flagship coding and general-purpose generative model family on the platform.

### Dedicated Cohere infrastructure today vs 2027 on-premises

Regulated buyers in banking, defense, public sector, and healthcare should separate day-one availability from the 2027 roadmap:

| Deployment & inference option | Status on Dec 17, 2026 | Data & infrastructure boundary |
|---|---|---|
| **Dedicated Cohere infrastructure** | **Available now** | Single-tenant North Code control plane reserved for your organization, operated by Cohere |
| **Customer cloud account (VPC)** | **Planned for 2027** | Control plane inside the customer's own AWS / Azure / GCP account (no launch quarter specified) |
| **On-premises deployment** | **Planned for 2027** | Self-hosted stack on customer-owned servers (cubic had prior air-gapped support, while full North Code on-prem ships in 2027) |
| **Cohere Model Vault (standard)** | **Available now (US, EU, Canada)** | Dedicated single-tenant inference managed by Cohere with **zero data retention (ZDR)** by default; regional residency |
| **Cohere Model Vault Encrypted** | **Available now (US only)** | Confidential computing protects data in use so neither Cohere nor the cloud provider can read prompts or outputs; EU and Canada listed as coming soon |
| **BYO cloud or self-hosted GPUs** | **Available now** | Route North Code calls to existing Amazon Bedrock, Microsoft Azure, Google Vertex AI agreements, or self-hosted open-weight GPU endpoints |

For organizations whose compliance mandate prohibits any vendor-hosted control plane, the December 2026 release serves as an evaluation candidate until the 2027 VPC and on-premises packages ship. Enterprises that accept single-tenant managed SaaS with regional residency—or want to route inference strictly to existing Bedrock, Azure, or self-hosted GPU clusters while keeping local transcripts on laptops—can deploy the control plane immediately.

### Model Vault vs Model Vault Encrypted compatibility matrix

When teams evaluate private inference for proprietary source code, the boundary between single-tenant zero data retention and hardware-enforced confidential computing mirrors the distinction analyzed in [OpenAI Private Inference vs ZDR](/tutorials/openai-private-inference/). In Cohere's published open-models compatibility table for Model Vault, hardware-encrypted inference in use currently omits the coding workhorse models Cohere promotes alongside North Code:

| Model family | Developer | Model Vault (Single-tenant ZDR: US / EU / Canada) | Model Vault Encrypted (Confidential compute: US only) |
|---|---|---|---|
| **Command** | Cohere | Yes | **No** |
| **DeepSeek** (incl. V4.1 Flash) | DeepSeek | Yes | **No** |
| **GLM** (incl. 5.3 Flash) | Z.ai | Yes | **No** |
| **MiMo** (incl. V2.6 Pro) | Xiaomi | Yes | **No** |
| **Nemotron** (agentic coding) | NVIDIA | Yes | **No** |
| **Hy3** | Tencent | Yes | **No** |
| **Gemma** (incl. Gemma 4) | Google | Yes | Yes |
| **GPT-OSS** | OpenAI | Yes | Yes |
| **Phi** | Microsoft | Yes | Yes |
| **Embed / Rerank / Parse / Transcribe / Translate** | Cohere | Yes | Yes |

Cohere notes in its Model Vault roadmap that larger models in Model Vault Encrypted are coming over the next several months alongside EU and Canada regional availability. Until those updates arrive, security teams requiring confidential-compute encryption for agentic coding on Command, DeepSeek, GLM, or NVIDIA Nemotron must choose between standard single-tenant Model Vault ZDR and self-hosting open weights on their own confidential-compute GPU hardware.

## Cohere North Code governance vs Claude Code, Cursor, and GitHub Copilot {#governance-comparison}

Cohere North Code differentiates from incumbent coding tools on **where governance and model switching live**: it places a single model-agnostic policy proxy above OpenCode/T3 Code clients, cloud sandboxes, and cubic-powered pull-request reviews, decoupling enterprise policy enforcement from any single model vendor's billing.

| Control dimension | Cohere North Code | Single-vendor agent CLIs & IDEs (e.g., Claude Code, Cursor, GitHub Copilot) |
|---|---|---|
| **Model lock-in & switching** | Model-agnostic control plane; switch default model across Model Vault, Bedrock, Azure, Vertex AI, or self-hosted GPUs in one admin setting | Anchored primarily to each vendor's model catalog or IDE-managed gateway; switching enterprise billing often requires separate contracts |
| **Execution surface & policy scope** | Identical policy proxy across developer laptops (MDM-signed installers, pinned versions) and cloud sandboxes | Often split across local developer config files, IDE settings, and separate CI/PR review tools |
| **Approval & inheritance model** | Hierarchical downward-only policies (teams/repos can tighten model, tool, shell, and MCP rules, never loosen them) | Repo-level rule files such as [Claude Approvals `approvals.yml`](/tutorials/claude-approvals/) provide fine-grained local review controls, while cross-org enforcement depends on each vendor's enterprise tier |
| **Built-in PR security review** | Native first-pass cubic review + optional cyber-model security check + one-click fix loop inside one suite | Typically pairs the coding assistant with GitHub Advanced Security, SAST scanners, or a separate AI PR reviewer |
| **Sovereign / on-prem path** | Dedicated Cohere tenant today; customer VPC and on-premises planned for 2027; local transcripts stay on laptop | Cloud-hosted SaaS control planes with enterprise ZDR/VPC add-ons; full on-premises control-plane deployment remains rare |

That positioning is strongest in regulated enterprises running heterogeneous model stacks—for example, routing routine refactors to self-hosted North Mini Code or NVIDIA Nemotron while reserving Bedrock or Vertex AI frontier models for complex migrations—under one audit log and one budget cap. Organizations already standardized on a single cloud model vendor with lighter data-residency constraints get less incremental leverage from adding a separate governance subscription before 2027 on-premises delivery arrives.

## Cohere North Code pricing, internal adoption metrics, and missing benchmarks {#pricing-and-adoption-audit}

Cohere has **not published public per-seat pricing** for North Code—selling it via enterprise sales as a separate subscription from Cohere North—while underlying **Model Vault** inference is billed by GPU type (hourly on-demand or monthly/annual reserved commits) and customers routing through Bedrock, Azure, Vertex AI, or self-hosted GPUs pay their existing infrastructure rates.

<img src="/images/cohere-north-code/north-code-admin-analytics.png" alt="Cohere North Code Admin console preview showing Analytics tabs for Adoption, Cost, Impact, and People alongside group, model, and repository filters" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Cohere North Code's Admin console preview showing organization-wide filters across groups, models, and repositories alongside Spend and Analytics views. Plotted PR counts (`2,212 merged`, `85% merge rate`) come from Cohere's illustrative product UI preview, not an audited customer benchmark. Source: Cohere Introducing North Code launch post (Dec 17, 2026).*

North Code ships with per-person and per-team spend caps plus real-time usage dashboards across every agent and model. That gives engineering and finance teams direct token-level cost visibility, while Cohere's launch announcement leaves three open questions that buyers should validate during scoping:

1. **Internal adoption tracks usage volume, not engineering outcomes.** Cohere reports that within weeks of internal rollout, its engineers used North Code more than **3×** as much as the coding tool they previously used most, weekly active users nearly tripled, and nearly **9 in 10** stayed active four weeks later. Those vendor-reported figures measure adoption inside Cohere itself and do not establish task-completion speed, PR cycle time, defect escape rate, or [cost per successful coding task](/tutorials/coding-agents-finops-cost-per-successful-task/).
2. **No public agent or security-review benchmarks.** Unlike Cohere's open-weight North Mini Code 1.0 release (which published Artificial Analysis Coding Index and throughput measurements), North Code launches without SWE-bench scores, PR-review precision/recall figures, or vulnerability-detection benchmarks for either cubic or the proprietary cyber-capable model.
3. **Total cost spans two distinct layers.** Because North Code is a separate enterprise platform subscription layered over dedicated inference (Model Vault GPU capacity, self-hosted GPUs, or third-party cloud tokens), platform teams should price both the control-plane contract and GPU reservation overhead when comparing against seat-bundled cloud coding assistants.

Enterprise teams scoping a Q1 pilot can verify fit quickly with three checks: confirm whether internal security policy accepts a dedicated Cohere-hosted control plane prior to 2027 on-premises delivery, verify whether target coding models require standard Model Vault ZDR or hardware-encrypted Model Vault Encrypted, and replay historical production bugs through cubic plus the optional cyber-model PR reviewer before enabling blocking merge gates.

## References {#references}

1. Cohere Team, *"Introducing North Code: The sovereign AI coding platform, built for enterprise control"*, Cohere Blog, December 17, 2026 — [cohere.com/blog/introducing-north-code](https://cohere.com/blog/introducing-north-code)
2. Cohere, *"Cohere Expands Its Sovereign AI Platform with AISLE and cubic"*, Cohere Blog, November 13, 2026 — [cohere.com/blog/cohere-expands-its-sovereign-ai-platform-with-aisle-and-cubic](https://cohere.com/blog/cohere-expands-its-sovereign-ai-platform-with-aisle-and-cubic)
3. Cohere, *"Open Models on Model Vault & Model Vault Encrypted"*, Cohere Blog & Model Compatibility Matrix — [cohere.com/blog/open-source-model-vault](https://cohere.com/blog/open-source-model-vault)
4. Cohere Code Agents Team, *"North Mini Code: Agentic Coding for Developers"* & Documentation (`north-mini-code-1.0`), June 9, 2026 — [cohere.com/blog/north-mini-code](https://cohere.com/blog/north-mini-code)
5. Madison McLauchlan, *"Cohere breaks into AI coding with new North Code platform"* (interview with Paul Sanglé-Ferrière), BetaKit, December 17, 2026 — [betakit.com/cohere-breaks-into-ai-coding-with-new-north-code-platform/](https://betakit.com/cohere-breaks-into-ai-coding-with-new-north-code-platform/)
