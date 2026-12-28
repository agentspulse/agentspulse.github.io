---
layout: article-sky
article_variant: research-review
lang: en
title: "Astra 6.3 Games: Challenges, Three.js Workflow, MCP & Access Limits"
seo_title: "Astra 6.3 Games: Contests, Codex 3D Workflow & MCP Guide"
description: "Build and submit Astra 6.3 games: compare 12 Days of Astra ($8.5k), India Builders Challenge, Codex 0.177.3+ Three.js audio workflow, MCP, and limits."
keywords: "astra 6.3 games, gpt 6.3 astra games, codex astra 6.3, chatgpt 6.3 astra games, astra 6.3 free"
tags: [openai, gpt-6-3-astra, codex, 3d-games, threejs, mcp]
categories: [tutorials]
permalink: /tutorials/astra-6-3-games/
thumbnail: "/images/astra-6-3-games/cover.png"
og_image: "/images/astra-6-3-games/cover.png"
date: 2026-12-28
last_modified_at: 2026-12-28
author_name: "AgentsPulse Editorial Team"
cover_alt: "Official Y Combinator Astra Games artwork showing isometric 3D worlds, a red-brick YC building, sailboat, soccer field, and yellow car built with GPT-6.3 Astra"
cover_width: 1200
cover_height: 630
zoomable_images: true
review_eyebrow: "Builder guide"
research_scope: "Y Combinator Astra Games gallery and llms.txt MCP specification · OpenAI Developer Community announcements for 12 Days of Astra, Astra Worlds, and stereo sound generation · OpenAI India and Opraah Astra 6.3 Game Builders Challenge rules, submission guide, and Astra Arcade showcase · OpenAI GPT-6.3 Astra launch post and Help Center sound documentation · VibeGamer Codex hands-on timings, AgentPlugins creator prompt corpus, and Reddit /r/vibecoding 23-game comparison, all verified December 28, 2026"
scope_note: "Contest rules, deadlines, prize structures, and MCP endpoints come directly from Y Combinator, OpenAI Developer Community, OpenAI Help Center, and astragamechallenge.com as read on December 28, 2026. Build times, prompt lengths, and model comparisons cite named independent builder tests; we did not submit an entry or run paid API evals ourselves. Cover: Y Combinator; screenshots/artwork: OpenAI and OpenAI India; workflow diagram: AgentsPulse."
dek: "Two active contests are accepting Astra 6.3 games in late December 2026—a global Y Combinator and OpenAI sprint for $8,500 in API credits due January 5, and an India-only ChatGPT Sites contest due December 31—after OpenAI's 72-hour Astra Worlds event closed on December 21. Here is how the rules split, how builders ship single-file Three.js games with layered stereo audio in Codex, and how YC's native MCP server automates prompt remixing and submission."
key_takeaways:
  - "Three distinct late-December 2026 GPT-6.3 Astra game contests are frequently conflated: Astra Worlds (72h, closed Dec 21), Astra 6.3 Game Builders Challenge (India solo entrants 13+, due Dec 31 23:59 IST for a Miami trip or ~INR 400,000), and 12 Days of Astra (global via YC Astra Games, due Jan 5 EOD for $8,500 in OpenAI API credits)."
  - "As of December 28, 2026, Y Combinator's Astra Games gallery lists 720 creations and Astra Arcade catalogs 318 playable browser games, dominated by single-file HTML Three.js builds (under 15 MB with no external assets) and Blender-plus-Three.js pipelines."
  - "Codex CLI 0.177.3 or newer is required to call GPT-6.3 Astra; independent VibeGamer tests produced a playable Three.js kart racer in 7 minutes at default effort and 20 minutes at Ultra effort."
  - "OpenAI shipped layered stereo sound generation (ambience, sound effects, instrumental music, speech) inside ChatGPT and Codex on December 23–24, 2026 for paid web and desktop plans—requiring higher reasoning in ChatGPT, unavailable in Instant mode, and not yet exposed via the API."
  - "Y Combinator's Astra Games exposes a native Streamable HTTP MCP server (/mcp for OAuth or 90-day bearer token submissions; /mcp/public for read-only prompt browsing) that plugs directly into Codex and Claude Code."
article_toc:
  - id: "challenges-compared"
    label: "3 Astra 6.3 Contests Compared"
  - id: "codex-workflow"
    label: "Codex Three.js & Stereo Audio"
  - id: "submission-tracks"
    label: "YC MCP vs ChatGPT Sites"
  - id: "free-access-and-limits"
    label: "Free Plan Access & Usage Caps"
  - id: "astra-vs-opus-games"
    label: "Astra 6.3 vs Claude Opus 5.6"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/gpt-6-3-astra-cost/"
    title: "GPT-6.3 Astra cost breakdown"
    description: "Per-task billing, 272K context surcharge, and effort economics for GPT-6.3 Astra."
  - url: "/tutorials/sonnet-5-6-vs-astra-6-3/"
    title: "Claude Sonnet 5.6 vs GPT-6.3 Astra"
    description: "Head-to-head pricing, verbosity, and benchmark comparison across effort tiers."
  - url: "/tutorials/claude-3d-builds/"
    title: "Claude 3D Builds"
    description: "How frontier coding models generate procedural 3D scenes and interactive browser builds."
---

Builders searching for **Astra 6.3 games** in late December 2026 run into three separate contests that summaries routinely scramble together: OpenAI Developers' 72-hour Astra Worlds event (already closed on December 21), OpenAI India and Opraah's Astra 6.3 Game Builders Challenge (India residents only, closing December 31 at 11:59 PM IST), and Y Combinator and OpenAI's global 12 Days of Astra contest (closing end of day January 5, 2027, for $8,500 in API credits). Picking the wrong track sends a global developer to a region-locked form or leaves an entrant preparing a video walkthrough when the judges require a signed-out playable web link.

Since OpenAI released GPT-6.3 Astra on December 11, 2026 across ChatGPT, Codex, and the API, browser 3D game creation has grown into the model's highest-volume public showcase. As of December 28, 2026, Y Combinator's [Astra Games gallery](https://astra-games.ycombinator.com/) lists **720** games, 3D scenes, and videos, while the [Astra Arcade showcase](https://astragamechallenge.com/showcase/) catalogs **318** playable games with X video previews reaching up to 7.6 million views. Alongside our broader [AgentsPulse model and agent engineering coverage](/), the real operational divide comes down to contest rules, single-file Three.js and stereo-audio tooling in Codex, Y Combinator's MCP submission endpoints, and paid-tier usage limits.

## GPT-6.3 Astra games challenges: 12 Days of Astra vs India Builders vs Astra Worlds {#challenges-compared}

Two GPT-6.3 Astra games challenges remain open as of December 28, 2026—Y Combinator and OpenAI's global **12 Days of Astra** (due January 5, 2027) and OpenAI India's **Astra 6.3 Game Builders Challenge** (due December 31, 2026)—while OpenAI Developers' 72-hour **Astra Worlds** challenge closed on December 21 at noon PT.

| Contest | 12 Days of Astra (YC + OpenAI) | Astra 6.3 Game Builders Challenge | GPT-6.3 Astra Worlds |
|---|---|---|---|
| **Status (Dec 28, 2026)** | **Open** | **Open** | **Closed** (Dec 21, noon PT) |
| **Organizers** | Y Combinator (Jared Friedman) & OpenAI | OpenAI India & Opraah | OpenAI Developers |
| **Eligibility** | Global (no country cap stated; YC account required) | **India residents only**, age 13+, solo entrant, follow `@chatgptindia` on Instagram | Global (public X post) |
| **Deadline** | **EOD Jan 5, 2027** (timezone unspecified) | **11:59 PM IST, Dec 31, 2026** | Dec 21, 2026, noon PT (72h) |
| **Submission portal** | `astra-games.ycombinator.com` (web or MCP) | `astragamechallenge.com/submit` (2-step form, same email) | X post + Astra Worlds gallery |
| **Accepted format** | 3D games, 3D scenes/worlds, or videos | Playable public web game (works signed out, zero install) + 1-line pitch | Public video walkthrough under 3 minutes on X |
| **Prizes** | **$8,500 OpenAI API credits** ($5k / $2.5k / $1k; non-cash) | 1st: Miami trip (or ~INR 400,000 cash if travel blocked); 2nd: PS5 + GTA 6; 3rd: ModRetro handheld | Community showcase gallery |
| **Judging criteria** | Most impressive technical work; tracks linked X popularity; **boost for shared code & prompts** | Clear goal, original idea, replay value; **views, likes & showcase placement ignored** | Community votes & review |

*Sources: [OpenAI Developer Community 12 Days of Astra thread](https://community.openai.com/t/12-days-of-astra-build-something-awesome-in-3d-and-compete-for-8-5k-in-openai-api-credits/1448277), [astragamechallenge.com](https://www.astragamechallenge.com/), and [GPT-6.3 Astra Worlds](https://gpt-6-3-astra-worlds.openai.chatgpt.site/), verified December 28, 2026.*

The judging mechanics push builders toward different deliverables on the two active tracks:

- **12 Days of Astra rewards technical depth and public artifacts.** Announced on December 25, 2026 by Y Combinator partner Jared Friedman and amplified by OpenAI president Greg Brockman, the contest accepts interactive games, rendered 3D scenes, and fly-through videos. Top-liked entries on `astra-games.ycombinator.com` lean heavily on architectural and historical 3D simulations—such as `Old London Bridge 1600` (291 likes), `Santa Catalina Island Simulation` (291 likes), `YC Building in 1900` (278 likes), and `1848 Cincinnati Path Traced` (268 likes)—alongside physics puzzles like `Bridge-e-oo` and browser worlds like `Single-File 3D World` (224 likes). Publishing your GitHub repository and exact prompt explicitly earns a judging boost, and linking an X post lets organizers track community traction.
- **Astra 6.3 Game Builders Challenge rewards immediate signed-out playability.** Organizers Opraah and OpenAI India explicitly exclude views, likes, and Astra Arcade showcase placement from judging. Entrants can submit multiple distinct games as separate entries, retain ownership of their work, and receive winner announcements via participating creators' channels in the first week of January 2027. Because judges test entries directly, any build that requires login, local dependencies, or external files that fail to load in an incognito tab risks disqualification.

<img src="/images/astra-6-3-games/astra-worlds-cover.jpg" alt="Official OpenAI GPT-6.3 Astra Worlds promotional banner displaying four floating miniature 3D islands—voxel castle with waterfall, origami fox mountain, lantern-lit pagoda, and canyon monorail—around a central yellow mascot" width="1200" height="630" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Official GPT-6.3 Astra Worlds artwork. Submissions for the 72-hour Astra Worlds sprint closed December 21 at noon PT, leaving 12 Days of Astra (global) and Game Builders Challenge (India) as the two active contests. Source: [OpenAI Astra Worlds](https://gpt-6-3-astra-worlds.openai.chatgpt.site/).*

## Codex Astra 6.3 game workflow: Three.js builds, stereo sound, and effort tiers {#codex-workflow}

Building a playable 3D browser game with **Codex Astra 6.3** requires a paid ChatGPT plan, Codex CLI `0.177.3` or newer, and a short goal-first prompt targeting Three.js—producing a working single-file HTML game in roughly 7 minutes at default effort or 20 minutes at Ultra effort, plus native stereo sound layering added on December 23–24.

Independent testing and public creator prompts from December 2026 show a consistent stack behind the most reliable browser entries:

1. **Upgrade Codex CLI before starting.** In [VibeGamer's December 12 hands-on test](https://vibegamer.io/blog/gpt-6-3-astra-threejs-3d-game), running Codex CLI `0.171` failed with an unsupported-model error when selecting GPT-6.3 Astra; upgrading to `0.177.3` or newer resolved model selection immediately. On the API side, OpenAI reports 25% faster serving across standard and fast modes and an internal reviewer preference of nearly four out of five over GPT-6.2 Astra across 855 website prompts.
2. **Target single-file Three.js or Blender-plus-Three.js.** Across 29 verbatim creator prompts compiled by [AgentPlugins](https://agentplugins.pro/ai-games/gpt-6-3-astra/prompts/) from 475 cataloged GPT-6.3 Astra games as of December 26, pure **Three.js** and **Blender (Python-generated meshes) + Three.js** account for the majority of playable builds. Creator `@TokenGremlin` documented building [Single-File 3D World](https://astra-games.ycombinator.com/g/single-file-3d-world-79) in **1 hour and 11 minutes** as one self-contained HTML file under **15 MB** with zero external assets, eliminating broken asset URLs during contest judging.
3. **Start with a concrete gameplay loop, then iterate visually.** Published prompts range from 99 characters (`Pirate Ship Cannon Battle`) to 3,296 characters (`Last Trace`). Aarav Iyer's full published prompt for the 3D physics game `Bridge-e-oo` on [YC Astra Games](https://astra-games.ycombinator.com/prompts/606) is 38 words long—specifying the game mechanic ("realistic bridge building game like poly bridge"), library ("in 3js"), and asset scope ("do all the modelling yourself"). VibeGamer's single-prompt Three.js kart racer finished in **7 minutes** at default effort and **20 minutes** at Ultra effort with noticeably higher visual polish, matching the effort-versus-cost curve we measured in our [GPT-6.3 Astra cost breakdown](/tutorials/gpt-6-3-astra-cost/).
4. **Layer native stereo audio before exporting.** On December 23–24, 2026, OpenAI shipped dedicated sound generation inside ChatGPT and Codex on web and desktop for all paid plans. According to [OpenAI's Help Center guide](https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex), builders can generate and layer ambience, sound effects, instrumental music, and speech in stereo using plain text cues (for example, specifying quiet rain throughout a scene plus thunder timed to a lightning flash, then asking for a two-second delay). Because GPT-6.3 Astra perceives motion and audio directly, it can sync sound cues to visual events. Two constraints apply: ChatGPT requires higher reasoning enabled (**Instant mode does not support sound generation**), and the sound-generation model is **not yet available through the OpenAI API**.

<img src="/images/astra-6-3-games/astra-game-workflow.png" alt="Flowchart showing the GPT-6.3 Astra game build and dual-track submission workflow from paid ChatGPT or Codex CLI 0.177.3+ access through single-file Three.js 3D build and layered stereo audio into Track A global 12 Days of Astra via YC MCP and Track B India-only Game Builders Challenge via ChatGPT Sites" width="1600" height="880" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*End-to-end build and dual-track submission workflow for GPT-6.3 Astra browser games as of December 28, 2026. Based on OpenAI Help Center, YC Astra Games `llms.txt`, `astragamechallenge.com/guide`, and VibeGamer Codex timings.*

## ChatGPT 6.3 Astra games submission: YC Astra Games MCP vs ChatGPT Sites {#submission-tracks}

Submitting **ChatGPT 6.3 Astra games** follows two separate publishing paths: global 12 Days of Astra builders submit to `astra-games.ycombinator.com` via a Y Combinator account or YC's native Streamable HTTP MCP server, whereas India Game Builders Challenge entrants publish a signed-out ChatGPT Sites link alongside a one-line pitch.

### Track A: Global 12 Days of Astra via YC Web or Native MCP

Y Combinator's [Astra Games `llms.txt` specification](https://astra-games.ycombinator.com/llms.txt) exposes two Streamable HTTP MCP endpoints so developers and coding agents can inspect community prompts for remixing and manage submissions directly from the terminal:

- **Authenticated MCP (`https://astra-games.ycombinator.com/mcp`)**: Supports OAuth with a Y Combinator account or a 90-day bearer token from `astra-games.ycombinator.com/agents/token`. Exposes `list_games`, `get_game`, `get_prompt`, `my_games`, `submit_game`, `edit_game`, and `delete_game`.
- **Read-only public MCP (`https://astra-games.ycombinator.com/mcp/public`)**: Requires no account and exposes `list_games`, `get_game`, and `get_prompt`.

```bash
# Connect from Codex CLI
codex mcp add astra-games --url https://astra-games.ycombinator.com/mcp
codex mcp login astra-games

# Connect from Claude Code
claude mcp add --transport http astra-games https://astra-games.ycombinator.com/mcp

# Or query hot games directly over JSON-RPC 2.0 (using a 90-day bearer token)
curl -s https://astra-games.ycombinator.com/mcp \
  -H "Authorization: Bearer $ASTRA_GAMES_TOKEN" \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_games","arguments":{"sort":"hot"}}}'
```

When calling `submit_game`, pass your public game URL (or X post), the prompt or transcript used, and a public GitHub repository URL as `source_url` to capture the judging boost. Every submission passes an automated model review—and occasionally YC staff review—before listing, with a maximum of **three links in review at once**. Agent tokens enforce stricter rate limits than web logins: **5 new submissions per hour** (10 per day per person), **60 `get_prompt` calls per hour** (200 per day), and **60 requests per minute per token** (120 per minute per person), returning HTTP 429 on overflow. Because the January 5 EOD announcement omits a timezone, submit at least 12–24 hours ahead of local midnight on January 5.

### Track B: India Game Builders Challenge via ChatGPT Sites

The [Astra 6.3 Game Builders Challenge submission guide](https://astragamechallenge.com/guide/) requires a two-step flow that must share the **exact same email address** on registration and submission (corrections require emailing Opraah at `info@opraahfx.com`):

1. **Register once** at `astragamechallenge.com` with your name, email, and phone number, and follow `@chatgptindia` on Instagram.
2. **Publish publicly on ChatGPT Sites** (`Share → Link access → Public → Publish → Copy link`) or host the single-file HTML on your own domain.
3. **Verify signed-out playback** by opening the link in a private/incognito browser window with no active login; players must be able to start a round immediately with zero installation.
4. **Submit at `astragamechallenge.com/submit`** before **11:59 PM IST on December 31, 2026** with your one-line pitch (what the player does and what creates the challenge) and optional recorded demo link. Entries are final; if a link breaks before the deadline, resubmit the fixed game and only the corrected entry is judged.

<img src="/images/astra-6-3-games/india-challenge-miami.jpg" alt="Official Astra 6.3 Game Builders Challenge visual showing a silver suitcase with neon Miami lettering on a sunset beach and the caption Make a game on ChatGPT" width="1200" height="630" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Official Astra 6.3 Game Builders Challenge banner for India solo entrants (13+, due December 31 at 11:59 PM IST). If visa or travel constraints prevent taking the Miami first prize, organizers substitute approximately INR 400,000 before taxes. Source: [astragamechallenge.com](https://www.astragamechallenge.com/).*

## Astra 6.3 free plan access and usage limits for game builders {#free-access-and-limits}

There is no **Astra 6.3 free** tier inside ChatGPT: OpenAI restricts GPT-6.3 Astra—and its December 23–24 layered stereo sound generator—to paid ChatGPT plans (Plus, Pro, Business, Edu, and Enterprise), Codex on paid accounts, or pay-as-you-go OpenAI API billing.

That restriction created immediate friction once contest registration opened. On December 27, 2026, an India-based participant on the [OpenAI Developer Community forum](https://community.openai.com/t/astra-6-3-game-builders-challenge-no-astra-model-access-on-free-plan/1449469) reported registering for the Astra 6.3 Game Builders Challenge only to discover that Free-plan accounts cannot select GPT-6.3 Astra in ChatGPT, leaving no published free path before the December 31 cutoff.

Paid builders face a second operational constraint: **usage-cap exhaustion during iterative 3D debugging**. Although OpenAI tripled GPT-6.3 Astra limits relative to GPT-6.2 Astra on Plus, Pro, and Business, commenters on the [December 25 12 Days of Astra announcement thread](https://community.openai.com/t/12-days-of-astra-build-something-awesome-in-3d-and-compete-for-8-5k-in-openai-api-credits/1448277) immediately noted running out of credits and asked for mid-contest usage resets (OpenAI had issued a reset during the earlier 72-hour Astra Worlds sprint). Three practical habits stretch a fixed Plus or Pro quota across a full contest entry:

- **Prototype mechanics at default effort before escalating to Ultra.** VibeGamer's Three.js tests showed a ~3x wall-clock jump from default (7 min) to Ultra (20 min); locking down controls, collision detection, and win/restart states at medium/default effort before spending high-effort turns on shaders cuts wasted tokens, mirroring our [coding-agent FinOps cost-per-successful-task findings](/tutorials/coding-agents-finops-cost-per-successful-task/).
- **Keep assets procedural inside one file.** Inline Three.js geometry and procedural textures stay well below 15 MB and avoid multi-file context bloat that pushes API requests past GPT-6.3 Astra's 272K-token surcharge cliff ($8/$40 to $16/$60 per million tokens, detailed in our [GPT-6.3 Astra cost breakdown](/tutorials/gpt-6-3-astra-cost/)).
- **Add stereo audio in a dedicated late pass.** Because ChatGPT sound generation requires higher reasoning and consumes paid usage limits, lock gameplay and camera timing first, then request layered ambience and event-synced sound effects in one focused pass.

## GPT-6.3 Astra vs Claude Opus 5.6 for browser 3D game iteration {#astra-vs-opus-games}

For rapid multi-prototype sprints, **GPT-6.3 Astra** finishes browser 3D game builds faster than **Claude Opus 5.6**, while independent creator reruns report stronger single-shot 3D visual polish from Opus 5.6 at longer wait times.

Both flagship releases landed within ten days of each other in December 2026 (GPT-6.3 Astra on December 11; [Claude Opus 5.6](/tutorials/claude-opus-5-6/) and Sonnet 5.6 on December 21), prompting game makers to test identical prompts across both models. In a December 23 `/r/vibecoding` write-up summarized by [KBlip](https://kblip.com/social/i-vibe-coded-23-games-with-friends-on-gpt-6-3-astra-for-my-YZZbRwZ), a developer who vibe-coded 23 games with friends on GPT-6.3 Astra and reran many of the same prompts on Claude Opus 5.6 reported a clear tradeoff:

- **Speed and volume favor GPT-6.3 Astra.** The author recommended Astra for fast ideation and high-volume iteration ("23 games in a day"), noting tighter, clearer conversational steering. That matches Artificial Analysis max-effort task timing (17 minutes for GPT-6.3 Astra versus 26 minutes for Opus 5.6) and our [Claude Sonnet 5.6 vs GPT-6.3 Astra comparison](/tutorials/sonnet-5-6-vs-astra-6-3/), where Astra's lower token verbosity kept wall-clock runs shorter.
- **Visual and 3D detail favored Claude Opus 5.6 on rerun prompts.** The same builder found Opus 5.6 outperformed Astra on visual understanding, 3D aesthetics, and video editing, though it ran slower and communicated less clearly—consistent with spatial-build workflows we examined in [Claude 3D Builds](/tutorials/claude-3d-builds/) and [Prompting Claude Opus 5.6](/tutorials/prompting-claude-opus-5-6/).
- **Contest rules decide the model.** Both active December 2026 contests—12 Days of Astra and the India Game Builders Challenge—explicitly require entries to be built with **GPT-6.3 Astra** (via ChatGPT or Codex). If you are targeting either prize pool, stay inside Astra for the full build and reserve cross-model comparisons for post-contest remixes.

For developers deciding what to ship next, pick your track first: global entrants should connect Codex or Claude Code to `astra-games.ycombinator.com/mcp`, inspect top `Has prompt` entries to see what holds up in Three.js, build a self-contained single-file 3D experience with layered stereo sound, and submit code plus prompts well before January 5. India-based solo builders targeting the December 31 cutoff should prioritize a crisp core loop, verify zero-install playback in a signed-out private browser window, and double-check that registration and submission emails match.

## References {#references}

1. Y Combinator (YC Labs), [*Astra Games Gallery & MCP Specification (`llms.txt`)*](https://astra-games.ycombinator.com/llms.txt) (verified December 28, 2026).
2. OpenAI Developer Community, [*12 Days of Astra — Build something awesome in 3D and compete for $8.5k in OpenAI API credits*](https://community.openai.com/t/12-days-of-astra-build-something-awesome-in-3d-and-compete-for-8-5k-in-openai-api-credits/1448277) (December 25, 2026).
3. OpenAI India & Opraah, [*Astra 6.3 Game Builders Challenge — Official Rules & Submission Guide*](https://astragamechallenge.com/guide/) (verified December 28, 2026).
4. OpenAI Help Center, [*Generating sound in ChatGPT and Codex*](https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex) (December 2026).
5. VibeGamer, [*How to Make a Three.js 3D Game With GPT-6.3 Astra in Codex (Prompts Included)*](https://vibegamer.io/blog/gpt-6-3-astra-threejs-3d-game) (December 12, 2026).

