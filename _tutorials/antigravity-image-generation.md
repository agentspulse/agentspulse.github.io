---
layout: article-sky
article_variant: research-review
lang: en
title: "Antigravity Image Generation with Nano Banana 3: Measured Limits, Quotas & Skills"
seo_title: "Antigravity Image Generation: Nano Banana 3 Limits & Quota"
description: "Google Antigravity image generation with Nano Banana 3: 6 measured RGBA and HEX tests, plan and BYOK quota limits, SKILL.md batching, and Flow vs API."
keywords: "antigravity image generation, google antigravity image generation, antigravity image generation quota, antigravity image generation limit, antigravity image generation skill, antigravity cli image generation"
tags: [google, antigravity, nano-banana-3, image-generation, coding-agents]
categories: [ai-products]
permalink: /tutorials/antigravity-image-generation/
thumbnail: "/images/antigravity-image-generation/cover.png"
og_image: "/images/antigravity-image-generation/cover.png"
date: 2026-12-12
last_modified_at: 2026-12-12
author_name: "AgentsPulse Editorial Team"
cover_alt: "Google Antigravity launch graphic for Gemini Nano Banana 3 showing the four-color Gemini spark beside the Gemini Nano Banana 3 wordmark on a deep navy background"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Subagent architecture, tests & quotas"
research_scope: "Google Antigravity Blog (Dec 8, 2026 & Nov 20, 2025) · Google Antigravity Docs (Models, Plans, Workspace, Skills, checked Dec 12, 2026) · Independent 6-pattern mechanical test by nurutto_ai (Dec 9, 2026) · maobao-ai/banana3-25d-parallax SKILL.md & verify_layers.py (Dec 9–11, 2026) · Google DeepMind Nano Banana 3 Model Card (Dec 8, 2026)"
scope_note: "Checked December 12, 2026. Rollout scope, non-customizable model rules, plan refresh windows, BYOK API key routing, and skill directories come from official Google Antigravity documentation. Pixel dimensions, RGBA alpha percentages, HEX drift readings, and C2PA metadata findings come from nurutto_ai's single-shot (n=1) measurement on December 9, 2026; batch concurrency guardrails come from the open-source banana3-25d-parallax Antigravity skill. We did not run live image generation benchmarks ourselves."
dek: "Google upgraded Antigravity's built-in image generation subagent to Nano Banana 3 on December 8, 2026 for personal Google Accounts. Official docs and independent pixel-level tests expose the practical boundaries the launch post left out: you cannot pick or verify the image model ID, opaque widescreen renders default to 1344×756 lossy JPEG with slight HEX drift, transparent outputs write real 4-channel RGBA PNGs one file per call with no SVG export, and production skills cap parallel calls at three to avoid 429 throttling."
key_takeaways:
  - "Google Antigravity generates images natively through a built-in image generation subagent (invoked as image-generator or generate_image) with no separate setup on personal Google Accounts, writing one raster PNG or JPEG file per call straight into conversation artifacts and workspace folders."
  - "The image model is non-customizable in Antigravity's UI, and C2PA headers record only 'Google C2PA Core Generator Library / Google LLC' without a model ID; as of December 12, 2026, official Choose a Model docs still list 'Nano Banana 2' under Additional Models."
  - "In an independent 6-pattern single-shot (n=1) measurement on December 9, transparent icons and subject cutouts produced genuine 1024×1024 RGBA PNGs (IHDR colorType=6, 87.2% and 92.4% A=0 transparency)—even when the agent's text reply falsely claimed transparency was unsupported."
  - "Opaque widescreen assets defaulted to 1344×756 lossy JPEG, creating small RGB deviations from requested HEX codes (#059669 measured #10986A–#0A956B; #B45309 measured #B4560C; #18181B measured #1A1A1C); Antigravity's built-in tool outputs raster files only, with no multi-layer bundle or editable SVG."
  - "Google publishes no fixed image cap for Antigravity: image calls share your personal account quota (weekly refresh on Free and AI Plus; 5-hour refresh plus weekly cap on paid AI Pro and Ultra), Google Workspace accounts are excluded from Pro/Ultra plans, and production SKILL.md workflows cap concurrent image-generator calls at three to avoid HTTP 429 RESOURCE_EXHAUSTED."
article_toc:
  - id: "google-antigravity-image-generation-how-the-subagent-works"
    label: "Subagent Architecture"
  - id: "antigravity-image-generation-limits-measured-outputs"
    label: "6 Measured Output Tests"
  - id: "antigravity-image-generation-quota-and-byok-rules"
    label: "Quotas, Plans & BYOK"
  - id: "antigravity-image-generation-skill-and-cli-workflow"
    label: "Skills & CLI Batching"
  - id: "antigravity-vs-google-flow-vs-gemini-api-vs-svg"
    label: "Antigravity vs Flow & API"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/nano-banana-3-benchmarks/"
    title: "Nano Banana 3 Benchmarks, API Pricing, and Limits"
    description: "DeepMind Model Card scores, 7,000-vote blind test results, and exact v1beta API pricing from 1K to 8K."
  - url: "/tutorials/google-flow-nano-banana-3/"
    title: "Google Flow Nano Banana 3: Daily Limits and 8 Tools"
    description: "Where Flow's 0-credit rolling 24-hour caps, Image Extract, and SVG Editor diverge from Antigravity."
  - url: "/tutorials/antigravity-gemini-quota/"
    title: "Antigravity Gemini Quota: 5-Hour and Weekly Limits"
    description: "How Antigravity's shared Gemini quota pool resets across Free, Pro, and Ultra plans."
---
**Antigravity image generation** runs natively inside Google Antigravity through a built-in image generation subagent that Google began upgrading to **Nano Banana 3** on December 8, 2026 for personal Google Accounts, requiring zero extra configuration. Ask an agent to produce an app icon, empty-state illustration, 2D sprite, UI mockup, or subject cutout, and it writes the generated PNG or JPEG straight into your workspace and components.

Google's two-minute announcement leaves out the operational constraints developers hit on day one. Official documentation lists the generative image model as non-customizable, file headers omit the backend model ID, opaque widescreen outputs default to lossy `1344×756` JPEG with minor `#HEX` shifts, and the built-in subagent emits one flat raster file per call without Google Flow's layer UI or live-text SVG export.

## Google Antigravity image generation with Nano Banana 3: how the subagent works {#google-antigravity-image-generation-how-the-subagent-works}

Google Antigravity image generation delegates visual requests from your main coding agent (such as Gemini 4 Hydrogen, Carbon, or Neon) to an internal image generation subagent—invoked in current skill workflows as `invoke_subagent` with `TypeName: "image-generator"` and in earlier IDE skill guides as `generate_image`—which returns one raster file per call.

When you ask for a visual asset or reference an existing file in your workspace, the coding agent handles planning and file placement while the built-in image subagent handles pixel synthesis. In Antigravity's runtime storage model (documented in James O.'s Antigravity skill engineering walkthrough), `generate_image` writes assets to the conversation's internal artifacts folder (`<appDataDir>/brain/<conversation-id>/`) and returns the absolute path so the agent can preview the file inline or copy it into a repository path such as `public/assets/`.

Compared against Google's November 20, 2025 rollout of Nano Banana Pro (`Gemini 3 Pro Image`) in Antigravity—which targeted UI mockups, architecture diagrams, and stock-photo replacements—the December 8, 2026 [Nano Banana 3 announcement](https://antigravity.google/blog/nano-banana-3/) adds two production workflows directly inside the coding loop:

- **Native transparent PNG assets and cutouts:** Generate app icons, badges, empty-state illustrations, or 2D game sprites on alpha transparency, or isolate a subject from an existing workspace image without running an external background-removal script.
- **Reference-grounded brand styling:** Pass existing app screenshots or design-system assets as reference images alongside `#HEX` colors and named fonts so hero banners, onboarding cards, and product illustrations stay aligned across multi-turn edits.

Two architectural details distinguish this subagent from Antigravity's main reasoning models:

1. **No user-facing model picker:** Google Antigravity's [Choose a model documentation](https://antigravity.google/docs/models/) (checked December 12, 2026) explicitly places the generative image tool under **Additional models** that "aren't customizable"—and still names `Nano Banana 2` in that bullet four days after the Nano Banana 3 blog post. You cannot pin `gemini-nano-banana-3` or roll back to Nano Banana Pro from the UI.
2. **Bounded single-asset subagent:** Whereas `/swarm`, `/boost`, and `/teamwork` coordinate multiple reasoning agents across code files (see our [Antigravity Teamwork vs Boost vs Swarm breakdown](/tutorials/antigravity-teamwork/)), the image subagent executes one bounded asset request and returns one file path.

## Antigravity image generation limits: six measured outputs for RGBA, HEX, and edits {#antigravity-image-generation-limits-measured-outputs}

Script-level inspection of Antigravity's `image-generator` confirms true 4-channel RGBA transparency (`1024×1024` PNG, up to `92.4%` `A=0` pixels) and clean localized edits, alongside three limits: `1344×756` lossy JPEG defaults, small `#HEX` RGB shifts, and raster-only output with no SVG.

On December 9, 2026—one day after Google's rollout—developer `nurutto_ai` ran [six single-shot (`n=1`, zero retries) tests](https://note.com/nurutto_ai/n/ne21e91cd5971) through Antigravity's built-in `image-generator` and inspected every file programmatically for pixel dimensions, PNG `IHDR colorType`, alpha-channel percentages, sampled pixel `#HEX` values, and C2PA metadata:

| Test Pattern (`n=1`) | Output Format & Size | Mechanical Measurement | Key Finding |
|---|---|---|---|
| **1. Transparent app icon** (`>_` terminal badge) | `1024×1024` PNG | `IHDR colorType=6 (RGBA)`, `87.2%` pixels at `A=0` | Genuine alpha transparency, even though the agent's text reply falsely claimed transparency was unsupported |
| **2. HEX + Japanese thumbnail** (`GUIDE` badge) | `1344×756` JPEG | Requested `#059669` → measured `#10986A` to `#0A956B` | Crisp Japanese typography with zero garbled characters; slight RGB drift partly from lossy JPEG default |
| **3. Partial edit** (`GUIDE` → `LOG` on Test 2) | `1344×756` JPEG | Requested `#B45309` → measured `#B4560C` | Left stripe and badge swapped cleanly; title, subtitle, margins, and 3-layer line graphic stayed locked |
| **4. Dense Japanese tech diagram** (3 cards, 9 bullets) | `1344×756` JPEG | Visual text audit across heading + 9 bullet items | Zero typos or character corruption on a single generation pass |
| **5. Reference-matched series thumbnail** (`BUILD`) | `1344×756` JPEG | Requested `#18181B` → measured `#1A1A1C` | Passing Test 2 as a reference preserved stripe width, badge position, typography, and right-side icon slot |
| **6. Subject cutout from Test 2 JPEG** | `1024×1024` PNG | `IHDR colorType=6 (RGBA)`, `92.4%` pixels at `A=0` | Extracted the 3-layer line illustration with zero white background or text artifacts left behind |

*Source: Mechanical measurements from `nurutto_ai` (published December 9, 2026, JST). All six outputs were single-shot (`n=1`) via Antigravity's built-in `image-generator`.*

<img src="/images/antigravity-image-generation/hex-before-guide.jpg" alt="Single-shot 1344x756 JPEG thumbnail generated in Antigravity with emerald green #059669 accent stripe, GUIDE badge, Japanese title text, and three-layer stack icon" width="1200" height="675" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Test 2 baseline (`1344×756` JPEG): requested `#059669` emerald accent measured `#10986A`–`#0A956B` on sampled pixels. Output via `nurutto_ai` (Dec 9, 2026).*

<img src="/images/antigravity-image-generation/hex-after-log.jpg" alt="Partial edit of the Test 2 thumbnail in Antigravity replacing only the left stripe and GUIDE badge with an amber LOG badge targeting #B45309 while preserving typography and line art" width="1200" height="675" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Test 3 localized edit (`1344×756` JPEG): changing `GUIDE` (`#059669`) to `LOG` (`#B45309`, measured `#B4560C`) held the Japanese text, spacing, and three-layer illustration steady without full redraw drift. Output via `nurutto_ai` (Dec 9, 2026).*

Four operational caveats from those measurements directly affect production pipelines:

1. **Verify the file header when testing transparency.** In Test 1, the conversational wrapper replied that transparent backgrounds were unsupported while the underlying PNG written to disk was `IHDR colorType=6 (RGBA)` with `87.2%` `A=0` background pixels. Run a Pillow or PNG header check before rejecting an asset based on chat text.
2. **You cannot verify the model version from file metadata.** Every output carries SynthID watermarking and C2PA Content Credentials, yet the C2PA creator field records only `Google C2PA Core Generator Library / Google LLC` without naming `gemini-nano-banana-3`. Strict model-version audits require calling `gemini-nano-banana-3` explicitly over the Gemini API (detailed in our [Nano Banana 3 benchmarks and API limits audit](/tutorials/nano-banana-3-benchmarks/)).
3. **Strict brand `#HEX` values require post-processing or SVG.** Because opaque widescreen outputs save as lossy `1344×756` JPEG by default, measured RGB values shift slightly (`#059669` → `#10986A`–`#0A956B`, `#18181B` → `#1A1A1C`). Visually the match looks right, but pixel-exact brand tokens still belong in CSS or SVG.
4. **No native SVG or multi-layer export.** Unlike Google Flow's `SVG Editor` and `Image Extract` or the paid Gemini API's `SVG_LAYERING` mode, Antigravity's built-in subagent emits flat raster PNGs and JPEGs only.

## Antigravity image generation quota, plans, and BYOK API key rules {#antigravity-image-generation-quota-and-byok-rules}

Google publishes no per-day image count for Antigravity: image calls consume your account's shared quota, refreshing weekly on Free (`$0/month`) and Google AI Plus or every five hours up to a weekly cap on paid Pro and Ultra.

Because Google Antigravity's [Plans documentation](https://antigravity.google/docs/plans/) ties quota consumption to total work performed by the agent, heavy visual iteration competes directly with coding turns in the same pool (see our full [Antigravity Gemini quota 5-hour and weekly limits guide](/tutorials/antigravity-gemini-quota/)). The rollout boundary also separates personal and corporate accounts sharply:

| Account / Plan Type | Quota Refresh & Rate Limit | Nano Banana 3 Rollout & Reasoning Access | Practical Limit for Image Work |
|---|---|---|---|
| **Personal Free (`$0/mo`) & Google AI Plus** | Weekly-refreshed quota + weekly cap | Included in Dec 8 personal-account rollout; core agent runs Gemini 4 Hydrogen | Tightest pool; repeated image iterations can exhaust weekly coding quota early |
| **Google AI Pro (Paid)** | High quota refreshed every 5 hours until weekly cap | Included; unlocks Gemini 4 Neon, Gemini 4 Carbon, Orchestrator, and Claude 5.5 | Standard free/promo Pro trials receive lower quotas and fewer models than paid Pro |
| **Google AI Ultra** | Highest 5-hour and weekly rate limits | Included; full frontier model access across App, CLI, and IDE extensions | Best personal tier for multi-asset sessions, still subject to burst rate limits (`429`) |
| **Google Workspace (`you@company.com`)** | Limited starter quota only (Workspace plans do not include Antigravity Pro/Ultra) | Outside personal-account rollout; requires personal Gmail, GCP pay-as-you-go, or Gemini Enterprise | Teams on Workspace accounts cannot buy Pro/Ultra for that domain login |

*Source: Google Antigravity Docs (`Plans`, `Pricing`, `Google Workspace accounts`, and Dec 8 Nano Banana 3 blog, checked December 12, 2026). For reasoning model tiers across these subscriptions, see our [Gemini 4 models breakdown](/tutorials/gemini-4-models/).*

Developers hitting plan caps often look at Antigravity App's **Bring your own Gemini API key** option (`Settings > Models > API Keys`, added in desktop Antigravity App v2.38.0+ for personal Google Accounts). Before turning it on, check four constraints explicitly documented on [Antigravity's Choose a model page](https://antigravity.google/docs/models/):

- **Documented routing scope:** Only local agent conversations and commit message generation are documented as routing through your personal Gemini API key; cloud (remote) conversations and non-model features stay on your Antigravity plan quota. Google's table does not state whether the non-customizable built-in image subagent bills against BYOK or plan quota.
- **No toggle and no fallback:** Saving a key activates it after an app relaunch and takes strict precedence over your plan. If the key hits a rate limit, exhausts billing, or fails authentication, requests fail outright instead of falling back to your Antigravity plan—you must delete the key and relaunch to switch back.
- **Partner models turn off locally:** While a Gemini API key is active in local conversations, third-party models (Claude and OpenAI) become unavailable until you delete the key and relaunch.
- **Surface lock:** GUI key storage works only in desktop Antigravity App (`antigravity.byok` keychain on macOS/Windows; `~/.config/antigravity/byok-secrets.json` with `0600` permissions on Linux). Antigravity CLI uses `modelProvider` and `GEMINI_API_KEY` (and is the only surface supporting `GOOGLE_GEMINI_BASE_URL`).

## Antigravity image generation skill and CLI workflow: batching without 429s {#antigravity-image-generation-skill-and-cli-workflow}

To turn **Antigravity image generation** from ad-hoc chat prompts into repeatable asset pipelines across Antigravity App, Antigravity IDE, and **Antigravity CLI (`agy`)**, package your prompt rules, batch concurrency cap, and alpha checks inside an Agent Skill (`SKILL.md`).

According to [Google Antigravity's Agent skills documentation](https://antigravity.google/docs/skills/) (checked December 12, 2026), skills follow an open `SKILL.md` directory bundle discovered automatically from standard paths across surfaces:

- **Workspace-scoped (all surfaces, team-shared via Git):** `<workspace-root>/.agents/skills/<skill-folder>/SKILL.md` (with backward compatibility for `.agent/skills/`).
- **Global (shared across Antigravity App, CLI, and IDE):** `~/.gemini/config/skills/<skill-folder>/SKILL.md`.
- **CLI-only extras:** Antigravity CLI also loads `~/.gemini/antigravity-cli/skills/`, `~/.gemini/skills/`, and plugin bundles under `~/.gemini/config/plugins/<plugin-folder>/skills/` (managed with `agy plugin list --json`). Every skill automatically converts into a `/<skill-name>` slash command inside the CLI TUI; run `/skills reload` after adding one mid-session.

Because Antigravity's built-in `image-generator` emits one file per call, multi-asset tasks—such as splitting an illustration into 3 to 6 parallax depth planes or generating a cohesive icon set—need explicit orchestration rules. The open-source [banana3-25d-parallax Antigravity skill](https://github.com/maobao-ai/banana3-25d-parallax/blob/main/SKILL.md) (built specifically for Antigravity's Nano Banana 3 `image-generator`) codifies four practical guardrails worth reusing in any image skill:

1. **Cap concurrent subagent calls at three:** Never fire more than three `invoke_subagent (TypeName: "image-generator")` calls in parallel. For a 5- or 6-layer split, run `L1–L3`, wait for all three to complete, then launch `L4–L6` to avoid triggering `HTTP 429 RESOURCE_EXHAUSTED` or `HTTP 503 UNAVAILABLE`.
2. **Persist prompts before spending quota and fail fast:** Write `prompts.md` and `prompts.json` to a timestamped task directory before calling `image-generator`. If any call returns `429` or `503`, stop launching remaining batches immediately without retry loops so finished layers stay on disk and remaining prompts can be run in Google Flow or AI Studio.
3. **Ban green-screen wording in transparency prompts:** Never mention `#00FF00`, chroma key, or solid-color fallbacks. Request explicitly: `Output a PNG with a 100% true transparent alpha background (no solid color fill, no white background, no black background, no checkerboard pattern).`
4. **Verify alpha channels programmatically:** Run a lightweight Pillow check (`verify_layers.py`) confirming `im.mode in ("RGBA", "LA")` and measuring `alpha == 0` coverage (flagging any foreground layer below `1.0%` transparent pixels) plus generating a checkerboard composite QA sheet.

<img src="/images/antigravity-image-generation/skill-rgba-layers.jpg" alt="Composite QA sheet showing five separated layers from Antigravity's image-generator subagent—opaque background L1 BG, four transparent RGBA layers L2 through L5 over a dark checkerboard, and the final Re-Composited verification panel" width="1926" height="611" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Five-layer native RGBA PNG decomposition (`L1 BG` opaque plate plus `L2–L5` transparent alpha layers) and recomposited alignment check produced via batched `image-generator` calls in the `banana3-25d-parallax` Antigravity skill. Image via `maobao-ai/banana3-25d-parallax` (Dec 9, 2026).*

## Antigravity vs Google Flow vs Gemini API vs hand-authored SVG {#antigravity-vs-google-flow-vs-gemini-api-vs-svg}

Use **Google Antigravity** for in-repo transparent icons, sprites, mockups, and reference-matched thumbnails; switch to **Google Flow**, the **Gemini API**, or **code-generated SVG** for fixed daily image caps, one-call layer splits, 4K/8K upscaling, or pixel-exact `#HEX` vectors.

Google rolled Nano Banana 3 across all four surfaces on December 8, 2026, yet each wrapper exposes a different slice of the model's feature set:

| Decision Factor | Google Antigravity | Google Flow (Desktop Web) | Gemini API (`gemini-nano-banana-3`) | Hand-Authored / Code-Generated SVG |
|---|---|---|---|---|
| **Billing & published quota** | Shared Antigravity account quota (weekly on Free/Plus; 5h + weekly on Pro/Ultra); no fixed image number | 0-credit rolling 24h caps (Free 20/day 1K; Plus/Pro 150 1K & 75 2K; Ultra 600 1K & 300 2K) | Paid tier only: `$0.0336` (1K), `$0.0504` (2K), `$0.113` (4K), `$0.3402` (8K); Batch 50% off | Free / uses standard coding-agent text tokens |
| **Model pinning & auditability** | Non-customizable subagent; C2PA omits model ID | Selectable in prompt bar | Explicit `gemini-nano-banana-3` model ID | Deterministic source code in Git |
| **Transparent RGBA PNGs** | Yes (`1024×1024` RGBA PNG, 1 file/call; check header, ignore chat disclaimers) | Yes (native + desktop `Extract`, spends NB3 daily cap) | Yes (`imageConfig.background = "transparent"`) | Native transparent vector canvas |
| **Multi-layer split (3–6 layers)** | Manual batching via Skill (max 3 concurrent calls) | Built-in `Image Extract` (30/day Plus/Pro; 120/day Ultra) | Single-request layer decomposition (3–6 layers) | Native `<g>` SVG layers |
| **Editable live-text SVG** | Not supported (raster PNG/JPEG only) | Built-in `SVG Editor` (15/day Plus/Pro; 60/day Ultra) | `imageConfig.task = "SVG_LAYERING"` (single-turn) | Full editable text, exact `#HEX`, zero raster bloat |
| **Exact `#HEX` brand accuracy** | Approximate on default `1344×756` lossy JPEG | Interactive `#HEX` color picker + eyedropper | Prompt/mask controlled (still raster) | Exact RGB/HEX guaranteed |
| **Best fit in dev workflow** | In-repo icons, empty states, sprites, quick diagram drafts, series thumbnails | Visual exploration, 14-reference style packs, interactive browser edits, 4K/8K Ultra upscales | CI/CD pipelines, deterministic model IDs, hard masks, 8K upscaling | Architecture diagrams, pricing tables, logos, reusable UI icons |

*Compiled from Google Antigravity Docs (checked Dec 12, 2026), [Google Flow Nano Banana 3 daily limits and tools](/tutorials/google-flow-nano-banana-3/), [Nano Banana 3 benchmarks and API limits](/tutorials/nano-banana-3-benchmarks/), DeepMind's Nano Banana 3 Model Card (Dec 8, 2026), and `nurutto_ai`'s measurement (Dec 9, 2026).*

A hybrid rule avoids almost every frustration teams hit with Antigravity image generation:

- **Keep inside Antigravity** any visual that benefits from direct repository context—transparent PNG icons and 2D sprites, quick UI mockups, subject cutouts from existing workspace assets, and brand-matched blog thumbnails guided by a reference image and a `SKILL.md` batching cap of three concurrent calls.
- **Move to Google Flow** when you want transparent daily counters (`20` free 1K images/day or `150`/day on Plus/Pro without draining your Antigravity coding quota) or interactive browser layer/SVG tools—see our [Google Flow Nano Banana 3 quota and tool limits guide](/tutorials/google-flow-nano-banana-3/).
- **Move to the Gemini API or local open-weight models** when automation requires pinned model IDs, deterministic billing, or offline control (for local 16-reference open-weight alternatives, compare our [MiniMax H3 Image vs P-H3-Image benchmark](/tutorials/minimax-h3-image-vs-p-h3-image/)).
- **Generate pure SVG code instead of calling `image-generator`** whenever a diagram needs exact `#HEX` brand compliance, frequent number updates, or infinite zoom crispness. Browse more hands-on agent tooling and model audits in the [AgentsPulse research archive](/).

## References {#references}

1. Google Antigravity Team, *Nano Banana 3 in Google Antigravity* (December 8, 2026): https://antigravity.google/blog/nano-banana-3/
2. Google Antigravity Docs, *Choose a model* (Additional models & Bring your own Gemini API key, checked December 12, 2026): https://antigravity.google/docs/models/
3. Google Antigravity Docs, *Plans*, *Google Workspace accounts*, and *Agent skills* (checked December 12, 2026): https://antigravity.google/docs/skills/
4. nurutto_ai, *Measuring 6 Patterns of Antigravity Image Generation (Post-Nano Banana 3 Integration)* (December 9, 2026): https://note.com/nurutto_ai/n/ne21e91cd5971
5. maobao-ai, *banana3-25d-parallax: Antigravity Agent Skill (`SKILL.md` & `verify_layers.py`)* (December 9–11, 2026): https://github.com/maobao-ai/banana3-25d-parallax/blob/main/SKILL.md

