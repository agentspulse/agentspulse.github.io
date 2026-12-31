---
layout: article-sky
article_variant: research-review
lang: en
title: "Asmongold AI Game Jam: Rules, itch.io ZIP Scanner Limits & 28-Day Dev Guide"
seo_title: "Asmongold AI Game Jam: Rules, ZIP Scanner & Submission Guide"
description: "Developer guide to the Asmongold AI Game Jam (Jan 1–Feb 1, 2027): itch.io ZIP scanner limits, Discord cutoff, $100K trailer vote, AI rules, and terms."
keywords: "asmongold ai game jam, asmongolds ai game jam, asmongold ai game jam discord, itch.io game jams, joinaigamejam rules"
tags: [ai-game-dev, game-jam, itch-io, ai-coding-agents, tutorials]
categories: [tutorials]
permalink: /tutorials/asmongold-ai-game-jam/
thumbnail: "/images/asmongold-ai-game-jam/cover.jpg"
og_image: "/images/asmongold-ai-game-jam/cover.jpg"
zoomable_images: true
date: 2026-12-31
last_modified_at: 2026-12-31
author_name: "AgentsPulse Editorial Team"
cover_alt: "Official artwork for Asmongold's AI Game Jam 2027 showing dates January 1 to February 1, 2027 and $100,000 in cash prizes plus 5,000 gifted subscriptions"
cover_width: 1200
cover_height: 630
review_eyebrow: "2027 developer submission & compliance guide"
research_scope: "joinaigamejam.com Overview, Competition Rules (Sections 01–10), all 56 official FAQ entries, Community Safety guide, Draft Entry Terms (Sections 1–42), and Dec 30–31, 2026 announcement coverage"
scope_note: "Technical breakdown of Asmongold's AI Game Jam (Jan 1–Feb 1, 2027), covering automated itch.io ZIP archive constraints, Discord account-age gates, trailer-only community voting vs. panel build judging, AI disclosure and start-date verification, and draft legal terms."
dek: "Ninety percent of the $100,000 prize pool goes to trailers voted on without downloads, yet every build must still clear an automated itch.io ZIP scanner with SHA-256 pinning, 200x expansion caps, and team-wide Discord age checks."
key_takeaways:
  - "Asmongold's AI Game Jam runs January 1 (12:00 AM CT / 06:00 UTC) to January 28, 2027 (11:59 PM CT) at joinaigamejam.com; unrelated itch.io jams with similar names do not qualify."
  - "Every submission must host one free standalone Windows PC or browser ZIP on a new itch.io page (max 512 MiB compressed, 2 GiB unpacked, 10,000 entries, 200x expansion, Stored/Deflate only, zero nested archives), locked by SHA-256 on first verified download."
  - "Every confirmed teammate must hold a Discord account created before December 1, 2026 (12:00 AM CT) and link Twitch; a single failed Discord age check blocks the entire team's submission."
  - "Community voting distributes $90,000 ($50K / $25K / $15K) purely from 60-second-plus trailers with 30 seconds of unedited gameplay, while a judging panel tests builds for the $10,000 Judges' Choice award and 5,000 gifted subscriptions."
article_toc:
  - id: "how-to-submit-asmongold-ai-game-jam"
    label: "itch.io ZIP Scanner & Setup"
  - id: "asmongold-ai-game-jam-discord-rules"
    label: "Discord Cutoff & Team Locks"
  - id: "asmongold-ai-game-jam-prizes-voting"
    label: "Prizes & Trailer-Only Voting"
  - id: "asmongold-ai-game-jam-ai-rules-workflow"
    label: "AI Tool Rules & 28-Day Workflow"
  - id: "asmongold-ai-game-jam-draft-terms"
    label: "Draft Terms, IP & Payout Risks"
  - id: "asmongold-ai-game-jam-dates-checklist"
    label: "Dates & Pre-Submit Checklist"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/astra-6-3-games/"
    title: "Astra 6.3 Games: Challenges, Three.js Workflow, MCP & Access Limits"
    description: "Practical browser game workflow using GPT-6.3 Astra and Codex, one of the models cited as inspiration for the jam."
  - url: "/tutorials/sonnet-5-6-vs-astra-6-3/"
    title: "Claude Sonnet 5.6 vs GPT-6.3 Astra: Real Cost, Benchmarks and Verdict"
    description: "Token cost and benchmark trade-offs when self-funding an AI-assisted 28-day build."
  - url: "/tutorials/ai-pixel-art-benchmark/"
    title: "AI Pixel Art Benchmark: Which Models Draw Real Pixel Grids"
    description: "PixelBench rankings across 12 models for developers generating 2D game sprites and tilesets."
---

The **Asmongold AI Game Jam** (officially titled *Asmongold's AI Game Jam · 2027* on [joinaigamejam.com](https://joinaigamejam.com/) and announced on X as the *Asmongold Initiative Game Jam*) gives solo developers and teams 28 days—from January 1 to January 28, 2027—to ship a free Windows PC or browser game with at least 30 minutes of gameplay for **$100,000 in cash prizes and 5,000 gifted livestream subscriptions**. On his December 30, 2026 stream, covered by [Inven Global](https://www.invenglobal.com/articles/30668/think-you-can-make-a-better-game-than-concord-asmongold-launches-100000-ai-game-jam), host Zack "Asmongold" Hoyt said the contest grew out of one-shot games built with models such as Astra 6.3 and Claude 5.6 Opus, asking what developers could ship with a full month instead of a weekend.

Behind the headline prize pool, the official rules, 56 FAQ entries, and 42 draft legal clauses enforce a strict security and verification pipeline that differs sharply from casual weekend jams. Voters never download or run any submitted build—90% of the cash pool is decided exclusively on 60-second gameplay trailers—yet every entry still has to pass an automated itch.io ZIP scanner, SHA-256 hash pinning, a team-wide Discord account-age gate, and a pre-January 1 ban that reaches down to game-specific AI prompts. Developers should also avoid two unrelated community jams currently listed on itch.io under similar titles (`AI Game Jam 2027` and `AI GAME JAM`): official entries only run through `joinaigamejam.com`. This developer reference sits in the [AgentsPulse AI tutorials archive](/).

## How to submit to Asmongold AI Game Jam: itch.io ZIP scanner limits and setup {#how-to-submit-asmongold-ai-game-jam}

To submit to the **Asmongold AI Game Jam**, publish one free standalone Windows PC or playable browser ZIP as the sole main upload on a new public itch.io page dated January 1, 2027 or later, authorize that itch.io account inside `joinaigamejam.com`, and paste your entry verification code into the public game description before January 28 at 11:59 PM Central Time.

The jam website does not accept direct file uploads from your machine. Once you authorize itch.io in **My entry**, the organizer's automated scanner pulls the ZIP directly from itch.io, pins that specific upload, computes its **SHA-256 fingerprint** on the first verified download, scans for threats, and periodically rechecks the file. Disconnecting your itch.io authorization suspends eligibility, and editing the ZIP without resubmitting for a fresh scan and approval invalidates the revision.

<img src="/images/asmongold-ai-game-jam/submission-scanner-pipeline.png" alt="Four-stage submission pipeline diagram showing Account Gates, itch.io Packaging, Automated ZIP Scanner limits (512 MiB compressed, 2 GiB unpacked, 10,000 files, 200x ratio, SHA-256 lock), and isolated Public Trailer Gallery versus Private Organizer Review" width="1200" height="620" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*End-to-end compliance flow from account checks through the automated itch.io ZIP scanner to isolated public voting and private build review. Diagram: AgentsPulse, based on [joinaigamejam.com Rules](https://joinaigamejam.com/#/rules) and [FAQ](https://joinaigamejam.com/#/faq).*

Every build must clear seven hard archive constraints documented in Competition Rules Section 04 and the official FAQ:

| Scanner constraint | Hard limit / rule | Common failure cause |
|---|---|---|
| Compressed archive size | ≤ **512 MiB** | Uncompressed WAV audio, 4K textures, or bundled debug symbols |
| Unpacked size | ≤ **2 GiB** | Large procedural assets or unstripped engine runtimes |
| Single file size | ≤ **512 MiB** | Monolithic engine asset bundle exceeding the per-file ceiling |
| Total archive entries | ≤ **10,000** files/directories | Unbundled `node_modules`, thousands of tiny tile PNGs, or raw source trees |
| Compression algorithm | **Stored** or **Deflate** only | Repacking with LZMA, Zstd, or 7z-wrapped ZIP methods |
| Expansion ratio | ≤ **200×** per file and overall | Sparse zero-filled binary blobs or huge repetitive text/JSON dumps triggering zip-bomb defenses |
| Prohibited internals | Zero passwords, nested archives, disk images, or file links | Bundling `.zip`/`.tar`/`.iso` installers, symlinks, or auto-updaters inside the build |

Two additional hosting restrictions eliminate several popular web and indie workflows up front:

- **No hosted-only platforms or Steam-only entries**: The FAQ explicitly rules out games hosted only via external links on platforms such as Spawn or Roblox. A Steam store page is optional and stays private inside the entry form, never replacing the itch.io ZIP.
- **Main download only—never mark as demo**: On itch.io, the jam ZIP must be the sole upload and marked as the free main download. Files flagged as "demo" uploads are rejected by the scanner, and even a game framed as a demo must still deliver a self-contained **30-minute** playable loop with a clear beginning and ending.

### Engine packaging caveats for Unreal, Electron, and browser exports

If you package with Unreal Engine or wrap a web game in Electron, check the contents of your export carefully before uploading. The official FAQ states that the scanner does not auto-reject Unreal `.pak`/`.ucas` files or Electron `.asar` bundles by file extension alone, *but it inspects file contents*. A nested archive or disk image buried inside an engine export can still place your submission on hold for manual triage in `#submission-support`.

For browser games, the ZIP must contain a working, self-contained playable export (HTML5/WebGL/WASM) rather than a redirect page pointing to an external server. Multiplayer and online games qualify under the same 30-minute beginning-to-end rule, provided you include server availability, player-count needs, and setup instructions in the private **Instructions and controls** field so organizers can test the build.

### Asmongold AI Game Jam vs. standard itch.io game jams

Developers accustomed to typical **itch.io game jams** often expect community play-and-rate pages where entrants swap builds and upload hotfixes after deadline. Asmongold's jam reverses that model for security isolation:

1. **Store and download links stay hidden**: The jam site deliberately strips itch.io and optional Steam links from public entry pages, finalist cards, and final results. Only organizers and the submitting entrant see the build details on `joinaigamejam.com`.
2. **No post-deadline patches without permission**: Revisions are allowed only until January 28 at 11:59 PM CT, and every new ZIP triggers a fresh scan and review. Once voting opens, your entry is locked unless organizers authorize a critical fix.
3. **No local-file testing on jam members**: Soliciting playtests or sharing builds in Discord—even by DM—is a disqualifiable violation under Section 10.

## Asmongold AI Game Jam Discord rules, account cutoff, and team locks {#asmongold-ai-game-jam-discord-rules}

Participation in the **Asmongold AI Game Jam Discord** requires an account created before **December 1, 2026 at 12:00 AM Central Time**; this cutoff applies to both voters and every member of a submitting team, and a single ineligible teammate blocks the entire entry.

According to Rules Sections 01 and 03 and the FAQ, the Discord age gate is enforced automatically rather than on an honor system:

- **Account creation date, not server join date**: Joining the jam server in January 2027 is fine as long as the Discord account itself predates December 1, 2026 at 12:00 AM CT. A newly created replacement account cannot inherit an older account's age.
- **Automated bot enforcement**: The jam bot periodically checks membership and bans ordinary members confirmed to miss the cutoff (leaving existing messages intact while organizers review unclear cases). Entrants can verify status inside the server using `/verify`.
- **Role-specific account linking**: Voters need Discord only. Every creator—solo or team member—must sign in with Discord, link a **Twitch** account, be **18 or older** (and of legal age locally), and personally accept the final terms using private team codes generated in **My entry**. Only the designated team representative authorizes the owning itch.io account and submits.
- **One game per person and hard lock on first submit**: You cannot enter both a solo game and a team game, even across different accounts. Withdrawing an entry does not free a slot. The first submission permanently locks the team roster, itch.io project, and listing addresses.

Inside the jam Discord, Community Safety rules strictly govern what you can post:

- **Never share builds or repository links**: Do not post executables, installers, archives, file-sharing links, browser build URLs, GitHub/repo links, or storefront pages in public channels or DMs. For coding help in `#programming`, paste short non-sensitive code snippets or error messages as plain text and name libraries without linking repos.
- **Trailer feedback only via clean links**: Post work-in-progress footage in `#work-in-progress` or `#trailers` using either your official `joinaigamejam.com` entry URL or a clean YouTube/Vimeo link (`https://www.youtube.com/watch?v=VIDEO_ID` or `https://vimeo.com/VIDEO_NUMBER`) on its own line—tracking or sharing parameters can cause Discord filters to block the message.

## Asmongold AI Game Jam prizes and trailer-only voting mechanics {#asmongold-ai-game-jam-prizes-voting}

The **Asmongold AI Game Jam** prize pool totals **$100,000 in cash plus 5,000 gifted livestream subscriptions**, and **90% of the cash ($90,000)** is awarded purely through Discord community votes on gameplay trailers rather than hands-on playtesting by voters.

<img src="/images/asmongold-ai-game-jam/prize-voting-architecture.png" alt="Dual-track evaluation diagram splitting the $100,000 prize pool into Track A ($90,000 community vote on trailers only: $50K 1st, $25K 2nd, $15K 3rd) and Track B (Independent judging panel reviewing actual builds for $10,000 Judges' Choice with 40/20/15/15/10% weights plus 5,000 gifted subscriptions Best Creator award)" width="1200" height="600" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*How the two evaluation tracks split the cash pool and judging criteria. Diagram: AgentsPulse, based on [joinaigamejam.com Rules](https://joinaigamejam.com/#/rules) Sections 06, 08, and 09.*

Because one game can win multiple awards, developers face two distinct evaluation surfaces:

| Award | Value | Decided by | Eligibility / Scoring basis |
|---|---|---|---|
| **1st Place** | **$50,000** | Community vote (trailers only) | Fresh Feb 1 live-finals ballot (pick up to 3 finalists) |
| **2nd Place** | **$25,000** | Community vote (trailers only) | Fresh Feb 1 live-finals ballot |
| **3rd Place** | **$15,000** | Community vote (trailers only) | Fresh Feb 1 live-finals ballot |
| **Judges' Choice** | **$10,000** | Independent judging panel | 1 finalist scored on actual build: Fun & gameplay **40%**, Originality **20%**, Execution & polish **15%**, Visual & audio **15%**, Replayability **10%** |
| **Best Creator Game** | **5,000 gifted subs** | Independent judging panel | Registered Twitch, Kick, or YouTube livestream channel with **≥500 followers/subscribers** (not combined across platforms), verified public count, meaningful dev contribution; open even outside top 30 |

Notice three practical details that shape how you plan both the build and the video:

1. **Qualifying uses upvotes, downvotes, and rating count**: From January 29 to January 31, eligible Discord members browse trailers in random order or by title and cast upvotes or downvotes. Standings stay hidden until final results are published, and the top 30 eligible entries advance after verification. On February 1, qualifying votes reset; Asmongold gives each finalist roughly five minutes of live showcase airtime, followed by a fresh community ballot where each voter picks up to three finalists (the judging panel breaks ties).
2. **Strict 60-second / 30-second unedited trailer compliance**: Your YouTube or Vimeo trailer must run at least **60 seconds** and include at least **30 seconds of unedited gameplay**. In the official FAQ, organizers specify that the clearest way to pass is **one continuous 30-second take at normal speed with zero cuts or visual effects**, keeping studio logos and credits outside that 30-second window. You enter the unedited gameplay duration in whole seconds inside the form and play the embedded video so the form detects total length.
3. **Zero off-site calls to action anywhere in the video**: Trailers, video descriptions, thumbnails, cover images, overlays, and end cards must contain zero download links, QR codes, store URLs, external instructions, or invitations to DM for a build. Because voters cannot play your build, visual readability, tactile combat or interaction feedback, clean HUD legibility, and an unmistakable core loop inside that continuous 30-second gameplay clip carry disproportionate weight for the $90,000 community track. Meanwhile, you still need a genuine 30-minute playable build with a beginning and end to clear organizer screening and compete for the $10,000 Judges' Choice rubric.

Cash prizes require zero follower count—you only register a 500+-follower channel if you want to compete for the 5,000 gifted subscriptions. Linking Twitch for creator identity does not automatically enter your channel into the creator award; YouTube entrants must also temporarily place a proof code in their public channel description, and hidden subscriber counts disqualify the creator award. On his December 30 livestream, Asmongold noted his team was lining up sponsors that could expand the prize pool beyond $100,000, though `joinaigamejam.com` lists the fixed $100,000 + 5,000 gifted subscriptions pool as of December 31.

## Asmongold AI Game Jam AI tool rules, start-date proof, and 28-day workflow {#asmongold-ai-game-jam-ai-rules-workflow}

AI tools are **optional** in the **Asmongold AI Game Jam**—0% AI handmade games and heavily AI-assisted projects compete in the same pool under the same judging rubric—provided every AI tool used for code, art, writing, or audio is disclosed and all game-specific work starts on or after **January 1, 2027 at 12:00 AM Central Time (06:00 UTC)**.

Start-date enforcement is stricter than many developers expect. Before 06:00 UTC on January 1, you may brainstorm broad concepts, learn an engine, recruit teammates, and gather general-purpose licensed assets or reusable utility libraries (such as a generic camera controller). You **cannot** write a game design document, draft project-specific AI implementation prompts, generate game-specific art or music, design levels or menus, or prototype code for the entry. Continuing an existing prototype, reskinning a prior release, or rewriting an earlier game from scratch with new assets does not reset its start date.

Organizers explicitly warn in Section 02 and the FAQ that a newly created itch.io page or a freshly copied repository does not prove when development started. Under Draft Terms Section 6, the Administrator can privately request dated development logs, version histories, screenshots, intermediate exports, and AI usage records; failure to supply them can trigger disqualification. Keeping a clean Git repository initialized after 06:00 UTC on January 1, committing daily milestones, and maintaining a lightweight `AI_DISCLOSURE.md` log (recording tool name, model version, and category—code, art, writing, or audio) protects you if your build hits the top 30 verification audit.

One specific rule addresses autonomous agents: **an AI agent cannot enter its own game**. An eligible human aged 18+ must submit the entry, disclose all AI tools, verify third-party rights, test the playable build, and accept legal responsibility. All tool subscriptions and API token costs are paid by the entrant.

### Choosing AI coding and asset models for a 28-day budget

Because entrants pay their own compute and API bills—and have to deliver 30 minutes of bug-free gameplay inside a 512 MiB ZIP—model selection directly affects both speed and cost. In our earlier breakdown of [Astra 6.3 browser game workflows with Three.js and Codex](/tutorials/astra-6-3-games/), browser-first 3D and 2D stacks proved fastest for shipping single-ZIP playable builds without native installer bloat. When balancing coding quality against a month of API usage, our [Claude Sonnet 5.6 vs. GPT-6.3 Astra cost and benchmark comparison](/tutorials/sonnet-5-6-vs-astra-6-3/) shows how reasoning-effort settings shift real per-task spend even when list prices differ by 4×, while our guide to [prompting Claude Opus 5.6 with effort calibration](/tutorials/prompting-claude-opus-5-6/) covers avoiding token blowups and API refusal traps during long coding loops.

Two other engineering choices save days inside a 28-day sprint:

- **2D art & sprite pipelines**: Keeping asset sizes small makes the 512 MiB / 10,000-file scanner limits trivial to satisfy. If you generate retro tilesets or character sprites with language or image models, our [AI Pixel Art Benchmark (PixelBench)](/tutorials/ai-pixel-art-benchmark/) compares which models output clean pixel grids versus blurry upscaled artifacts that require manual cleanup.
- **Windows build environment**: Because the jam requires a Windows PC or browser build, teams running coding agents on Windows laptops should note our [Windows coding agent benchmarks comparing WSL2, Git Bash, and `/mnt/c`](/tutorials/coding-agent-on-windows/), where filesystem placement alone creates an 8× gap in shell command throughput during tight build-test loops.

## Asmongold AI Game Jam draft terms: IP ownership, payout, and legal limits {#asmongold-ai-game-jam-draft-terms}

Under the **Draft Entry Terms** published on `joinaigamejam.com/#/terms` as of December 31, 2026, developers keep **100% ownership, publishing rights, equity, and commercial monetization rights** to their games—including selling the finished title on Steam after the event—while granting organizers a broad promotional footage license and accepting several pending administrative boundaries.

Because `joinaigamejam.com` explicitly flags both the entry terms and privacy notice as **draft / pending confirmation** ahead of January 1, review these five legal and operational clauses before locking your final submission:

1. **Pending Administrator identity & no personal claim against Asmongold**: Section 2 omits the Administrator's legal entity name pending confirmation and designates Asmongold as promotional host and potential judge—not legal administrator or prize guarantor. The draft expressly bars any contractual or equitable claim for prize payment against Asmongold personally; all payout obligations sit solely with the Administrator.
2. **Identity verification, 60-day payout window, and single-payee teams**: The submitting representative for each of the 30 provisional finalists (plus any potential creator-award recipient) must pass a private government-ID and age/residence check through a separate secure service—never via Discord, email, or support tickets. Verified cash prizes are paid within **60 calendar days** after all verification and tax paperwork clears, and the verification provider and country-specific payment methods are still pending confirmation. For teams, Section 19 pays the entire cash prize to one verified representative or designated legal entity, leaving internal revenue splits to the team's own written agreement.
3. **180-day playable license vs. perpetual broadcast license**: Under Section 21, organizers receive a non-exclusive, royalty-free license to distribute playable copies only for competition operations plus an administrative wind-down period of up to **180 days** after the jam ends. By contrast, the license covering gameplay recordings, trailers, streams, highlights, and promotional clips (including monetized content on Asmongold's channels) is **perpetual and irrevocable** to the extent permitted by law.
4. **Strict likeness, voice, and fan-game prohibitions**: Section 22 and the FAQ prohibit using the name, likeness, voice, or persona of Asmongold or any other real person—explicitly including **AI voice clones and recognizable lookalikes**—without express written authorization. Discontinued games are not fair game either: you cannot reuse code, characters, maps, music, or branding from Concord or any other third-party title. (The jam announcement arrived days after Asmongold showcased an AI-assisted game called *Soul* that briefly drew legal threats from the developers of *Moteborn*, as reported by [Dexerto](https://www.dexerto.com/gaming/asmongold-dares-devs-to-make-a-better-game-than-concord-in-28-days-for-100000-3440472/).)
5. **AI copyrightability and security warranties**: Under Section 22, the Administrator makes no representation that AI-generated assets qualify for copyright protection—evaluating licensing and legal status is solely the entrant's responsibility. Under Section 8, entrants also warrant that they have inspected third-party dependencies and AI-generated code for hidden executables, credential collection, unauthorized auto-updaters, or security vulnerabilities.

## Asmongold AI Game Jam dates and pre-submission checklist {#asmongold-ai-game-jam-dates-checklist}

Every phase of **Asmongold's AI Game Jam** runs on **Central Time (CT)**, starting at the exact same global instant—**January 1, 2027 at 12:00 AM CT (06:00 UTC)**—regardless of your local clock.

| Milestone | Central Time (CT) | UTC | Key developer action |
|---|---|---|---|
| **Build window opens** | Jan 1, 2027, 12:00 AM CT | Jan 1, 06:00 UTC | Initialize Git repo; start GDD, prompts, code, and game-specific assets |
| **Submission & edit cutoff** | Jan 28, 2027, 11:59 PM CT | Jan 29, 05:59 UTC | Final itch.io ZIP scanned, ownership code verified, trailer & disclosures locked |
| **Qualifying trailer vote** | Jan 29–31, 2027 CT | Jan 29–Feb 1 UTC | Watch **My entry** for ID/age verification invites; top 30 advance |
| **Live finals & final vote** | Feb 1, 2027 CT | Feb 1–2 UTC | Asmongold live showcase (~5 min/finalist); fresh 3-pick ballot crowns top 3 |

Before uploading your ZIP to itch.io and locking your submission in **My entry**, run this local pre-flight check against the scanner's exact ceilings:

```bash
# Inspect entry count, compression methods, compressed vs. unpacked size, and expansion ratio
python3 - <<'PY'
import hashlib, pathlib, zipfile

zpath = pathlib.Path("dist/my-game-build.zip")
compressed = zpath.stat().st_size
with zipfile.ZipFile(zpath) as zf:
    infos = zf.infolist()
    unpacked = sum(i.file_size for i in infos)
    max_file = max((i.file_size for i in infos), default=0)
    bad_methods = {i.compress_type for i in infos} - {zipfile.ZIP_STORED, zipfile.ZIP_DEFLATED}
    nested = [i.filename for i in infos if i.filename.lower().endswith((".zip", ".7z", ".rar", ".tar", ".gz", ".iso", ".dmg"))]
    max_ratio = max(((i.file_size / i.compress_size) for i in infos if i.compress_size > 0), default=0)
    total_ratio = (unpacked / compressed) if compressed else 0

sha256 = hashlib.sha256(zpath.read_bytes()).hexdigest()
print(f"Compressed : {compressed / 1048576:.1f} MiB (limit 512 MiB)")
print(f"Unpacked   : {unpacked / 1073741824:.2f} GiB (limit 2.00 GiB)")
print(f"Entries    : {len(infos)} (limit 10000)")
print(f"Max file   : {max_file / 1048576:.1f} MiB (limit 512 MiB)")
print(f"Bad methods: {bad_methods or 'None (OK)'}")
print(f"Max ratio  : {max_ratio:.1f}x file / {total_ratio:.1f}x total (limit 200x)")
print(f"Nested ext : {nested or 'None (OK)'}")
print(f"SHA-256    : {sha256}")
PY
```

Complete these final manual checks right before clicking submit:

- **Accounts**: Run `/verify` in the jam Discord for every teammate; confirm every creator linked Twitch and accepted the final published terms (not just the Dec 31 draft).
- **itch.io listing**: Created on or after Jan 1, 2027, public, free main download (not flagged as demo), single ZIP upload only, and verification code pasted into the public description.
- **Trailer & cover**: YouTube or Vimeo video ≥60 seconds with one continuous ≥30-second unedited gameplay take, zero links/QR codes/DM requests in video, description, thumbnail, or end cards.
- **Disclosures & audit trail**: Every AI tool listed by category (code, art, writing, audio) or `None`; dated Git log and intermediate build exports archived privately in case organizers request start-date proof.

## References {#references}

1. Asmongold's AI Game Jam · 2027 — Official Overview, Prize Pool, and Schedule: [joinaigamejam.com](https://joinaigamejam.com/) (accessed Dec 31, 2026).
2. Asmongold's AI Game Jam — Competition Rules (Sections 01–10) & Community Safety: [joinaigamejam.com/#/rules](https://joinaigamejam.com/#/rules) (accessed Dec 31, 2026).
3. Asmongold's AI Game Jam — Official FAQ (56 Answers covering ZIP scanner limits, Unreal/Electron exports, AI agents, and trailer rules): [joinaigamejam.com/#/faq](https://joinaigamejam.com/#/faq) (accessed Dec 31, 2026).
4. Asmongold's AI Game Jam — Draft Entry Terms (Sections 1–42 covering Administrator liability, IP ownership, 180-day/perpetual licenses, and AI representations): [joinaigamejam.com/#/terms](https://joinaigamejam.com/#/terms) (draft pending confirmation as of Dec 31, 2026).
5. Inven Global (Vito Oh) — *'Think you can make a better game than Concord?': Asmongold launches $100,000 AI game jam*: [invenglobal.com](https://www.invenglobal.com/articles/30668/think-you-can-make-a-better-game-than-concord-asmongold-launches-100000-ai-game-jam) (Dec 30, 2026).


