---
layout: article-sky
article_variant: research-review
lang: en
title: "Pi Roam Architecture: Chord Runtime, 55 MiB Workers, and Alpha Security Limits"
seo_title: "Pi Roam Architecture: Chord, 55 MiB Workers & Limits"
description: "How Earendil's Pi Roam wires Chord, per-session Pi Durable workers, and pi-env—plus why Things RBAC stops at the shell in public alpha."
keywords: "pi roam, earendil pi roam, open source agentic operating system, agentic operating system"
tags: [pi-roam, pi-agent, agent-infrastructure, coding-agents, agent-security]
categories: [ai-infrastructure]
permalink: /tutorials/pi-roam-architecture/
thumbnail: "/images/pi-roam-architecture/cover.png"
og_image: "/images/pi-roam-architecture/cover.png"
zoomable_images: true
date: 2026-12-22
last_modified_at: 2026-12-22
author_name: "AgentsPulse Editorial Team"
cover_alt: "Pi Roam four-column architecture diagram showing web clients and Radius relay, Chord and Things RBAC server on port 8799, 55 MiB per-session Pi Durable workers, and the unsandboxed pi-env Rust daemon trust boundary"
cover_width: 1600
cover_height: 900
review_eyebrow: "Source-code & security-boundary audit"
research_scope: "earendil-works/pi monorepo (apps/roam, packages/chord, packages/env), Earendil launch posts (Dec 21, 2026), badlogic/pi-gamelab plugin source, and Hacker News community feedback"
scope_note: "Architecture breakdown of Earendil's Pi Roam public alpha across Chord, Pi Durable session workers, and the pi-env Rust daemon, auditing the gap between Things RBAC and unsandboxed shell access, Pi Roam vs Pi CLI vs Pi Durable tradeoffs, and self-hosting constraints."
dek: "Earendil's Pi Roam public alpha turns its terminal coding harness into a self-hosted, multiplayer agentic operating system built on Chord, Pi Durable, and a Rust remote daemon—while shipping an explicit alpha trust split where fine-grained workspace roles stop short of the shell."
key_takeaways:
  - "Pi Roam separates a thin base server (port 8799) from 45 built-in plugins on Chord, forks one crash-isolated Pi Durable worker per session under a 55 MiB release USS budget, and executes tools on local or SSH machines via the Rust pi-env daemon."
  - "The Things layer enforces atomic commit-time RBAC across five roles with no existence oracle, capping session agents at Participant on inherited workspaces—yet public alpha includes no OS sandbox, so shell tools run with full host-user access."
  - "Locally, the pi-roam CLI communicates over a tokenless Unix socket (server.sock) trusted by OS user, meaning any owner process or unsandboxed shell command shares that control boundary."
  - "Pi Roam does not replace Pi CLI: standalone CLI installs currently omit bundled npm (blocking npm: plugin sources under ERNDL-1375), Windows remains experimental without SSH hosts, and Linux/mobile lack native apps."
article_toc:
  - id: "pi-roam-architecture"
    label: "Chord, Workers & pi-env"
  - id: "pi-roam-security-and-permissions"
    label: "RBAC vs. Shell Boundary"
  - id: "pi-roam-plugin-design"
    label: "pi-gamelab Plugin Pattern"
  - id: "pi-roam-vs-pi-cli-vs-pi-durable"
    label: "Roam vs. CLI vs. Durable"
  - id: "pi-roam-self-hosting-setup"
    label: "Setup, Radius & Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/pi-agent-harness-v2-crash-recovery/"
    title: "Pi Harness v2 to Pi Durable: Crash Recovery Explained"
    description: "How Pi Durable checkpoints conversations, documents, and safe tool replay across restarts."
  - url: "/tutorials/deepseek-harness-vs-pi-agent/"
    title: "DeepSeek Harness vs Pi Agent"
    description: "Comparing plugin-first runtimes against Pi CLI's minimal terminal coding harness."
  - url: "/tutorials/ai-agent-internal-access-security-boundary/"
    title: "When AI Agents Get Internal Access"
    description: "Why granting shell and internal-network access to agents breaks traditional role-based boundaries."
---
Earendil released **Pi Roam** in public alpha on December 21, 2026 alongside a $25 million Series Seed led by USV, Accel, and Balderton, turning its open-source coding harness into a self-hosted, multiplayer **agentic operating system** inside `earendil-works/pi` (`apps/roam`). You run one Pi server on hardware you control, open it from a browser or thin desktop wrapper, invite collaborators via shareable links without requiring accounts, and let agents hot-reload custom plugins live—from coding workspaces to 3D-printing parameter panels and shared games.

Reading Earendil's monorepo source and internal docs surfaces two operational realities that headline launch coverage compresses. First, **Earendil Pi Roam** runs as a three-layer distributed runtime—combining the **Chord** cross-process object engine, per-session forked **Pi Durable** workers capped at a 55 MiB release memory budget, and the Rust **`pi-env`** remote execution daemon. Second, the public alpha ships with a sharp trust split: Chord and the Things layer enforce atomic, existence-hiding role permissions on every workspace object, yet agents executing `bash` or file tools still run unsandboxed with full host-user permissions. This audit sits within the [AgentsPulse AI agent infrastructure archive](/), examining how production harnesses separate runtime state, plugin extensibility, and OS containment.

## Pi Roam architecture: Chord, Pi Durable workers, and pi-env {#pi-roam-architecture}

Pi Roam runs as a three-tier open source agentic operating system: a single Node 26.15.1+ base server on port 8799 coordinating 45 built-in Chord plugins, one forked Pi Durable worker process per active session, and a Rust `pi-env` daemon executing files, terminals, and MCP processes on local or remote working machines.

<img src="/images/pi-roam-architecture/cover.png" alt="Pi Roam four-column architecture diagram showing web clients and Radius relay, Chord and Things RBAC server on port 8799, 55 MiB per-session Pi Durable workers, and the unsandboxed pi-env Rust daemon trust boundary" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Pi Roam's four-stage execution path and alpha trust boundary. Diagram: AgentsPulse, based on `earendil-works/pi` (`apps/roam`, `packages/chord`, `packages/env`) and Earendil's December 21, 2026 release notes.*

Outside a minimal base in `apps/roam/src/`—process entry points, local sockets, the `/v1*` plugin API, and the `things` access layer—every product feature ships as a plugin under `apps/roam/plugins/`. The repository currently includes 45 built-in plugins covering `coding`, `sessions`, `harness`, `runner`, `transcript`, `canvas`, `markdown-documents`, `html-widgets`, `terminals`, `vcs`/`git`, `mcp`, `secrets`, `backup`, `radius`, `subagents`, and `debug` (Session Info). That plugin-everything split mirrors the extensibility trade-offs we analyzed in [DeepSeek Harness's Cordis plugin runtime](/tutorials/deepseek-harness-and-cordis-why-everything-is-a-plugin/), with one structural difference: Pi Roam enforces cross-process object contracts so live reloads preserve active server state and running sessions.

<img src="/images/pi-roam-architecture/pi-roam-3d-plugin.webp" alt="Pi Roam desktop app showing a live session where the agent resizes a Pi logo 3D model to 4 by 4 cm beside an interactive custom 3D printing plugin with parameter sliders" width="1600" height="1047" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Live Pi Roam desktop session running an agent-built 3D printing plugin beside the chat transcript and workspace sidebar. Screenshot: Earendil (`earendil.com/posts/pi-roam/`).*

### Chord object runtime and live plugin hot reload

`@earendil-works/chord` (`packages/chord`) is the object runtime bridging Pi Roam's server, forked session workers, and browser tabs. Chord defines every object type as a versioned JSON Schema contract (`@earendil-works/pi-schema`) and hands callers live, reference-counted handles instead of raw mutable objects, behaving identically over in-memory links, Unix IPC (`ipcLink`), and WebSockets (`webSocketLink`).

Each plugin declares separate **facets** per host (`server`, `worker`, `web`, and an optional sandboxed `tui` surface). Every call on a Chord link carries a stamped **principal**, and object instances are keyed per principal so multiplayer state stays isolated per caller. Persistent state lives in transactional JSON documents backed by SQLite (`@earendil-works/chord/sqlite/node`, with a Cloudflare Durable Objects adapter also present in the package). State updates flow through `@earendil-works/chord/delta` and `WatchHandle<T>`: queued mutations fold into minimal structural diffs, collapsing past 10,000 pending operations into a single root replacement (`[["r", newest]]`), while a per-origin flow window (`WINDOW = 2`) prevents a slow mobile browser tab from stalling updates for other clients.

Running `pi-roam apply` rebuilds modified plugin facets with esbuild and rolls them out host by host inside the running Pi without tearing down connections or persisted jobs; edits to base files under `src/` are never hot-loaded and print `"restart needed"` for `pi-roam restart`. In Earendil's own server-start CPU profile (`apps/roam/docs/performance.md`), cold starts rebuild plugins via esbuild and spent 15 of 16.7 seconds waiting on those child-process builds—a cross-start build cache remains tracked as an open issue (`ERNDL-1515`), while the runtime's per-awaited-call deletion-accounting overhead measures roughly 95 ns and 360 bytes (within its 150 ns budget).

### Per-session Pi Durable workers and the 55 MiB USS budget

Execution inside each session runs on `@earendil-works/pi-durable`, the crash-recoverable harness whose task checkpoints and safe tool replay we documented in our [Pi Durable crash-recovery breakdown](/tutorials/pi-agent-harness-v2-crash-recovery/). CEO Colin Daymond Hanna told TechCrunch that Pi Durable sees 2.4 million weekly downloads. In Pi Roam, the `runner` plugin forks **one Node process per active session** on demand, stops it after its idle timeout, and blocks workers from reaching sibling session workers. A worker crash or broken link fails only that session until a retry or `pi-roam apply`.

Because a shared team Pi can host dozens of concurrent sessions, Earendil enforces a hard release memory cap of **55 MiB settled Unique Set Size (USS)** per session worker (`apps/roam/docs/performance.md`, tested across 10 workers after idle, response, 20 tool-calling turns, and image bursts, excluding transient in-call image peaks; source checkouts read roughly double). Four concrete engineering choices keep worker memory inside that envelope:

| Mechanism | Role in keeping worker USS ≤ 55 MiB | Source reference |
|---|---|---|
| Per-host facet bundles | Workers load only worker-side bundles, excluding all server plugins and HTTP code | `apps/roam/docs/performance.md` |
| Lazy model providers | Inference provider SDKs load on first call (`loadProvider`) rather than process boot | `apps/roam/docs/performance.md` |
| `WORKER_V8_FLAGS` | Forks workers with V8 tuning including `--liftoff-only` and forbids `--enable-source-maps` | `apps/roam/src/install.ts`, `performance.md` |
| Post-burst image GC | Explicitly collects dropped image buffers via `pi-images`'s `onDropped` hook | `apps/roam/src/worker.ts` |

### pi-env Rust daemon for remote SSH machines and kept terminals

While the Pi server, SQLite store, and secrets stay on the owner's machine, agents can run tools on `This device`, any SSH host, or a Radius-enrolled machine—and switch machines mid-session. `@earendil-works/pi-env` (`packages/env`) handles that boundary via a small compiled Rust daemon shipped for eight targets (Linux, macOS, Android Termux, and Windows across `x64` and `arm64`).

Over SSH, `pi-env` enforces `BatchMode`, strict host-key checking against an application-owned `known_hosts` file under a fixed alias, and zero port, agent, or X11 forwarding. It auto-deploys the matching daemon binary to the remote machine's tools directory and verifies its SHA-256 hash before every start. Once connected, the daemon exposes three primitives that solve long-standing remote-agent failure modes:

- **Kept pseudo-terminals (`keep: { scope }`)**: A holder process acts like `dtach`, keeping interactive shells and the last **4 MiB** of terminal output alive across browser disconnects, `pi-roam apply` reloads, and server restarts, with byte-offset replay on reattach.
- **Plain-pipe process groups (`openProcess`)**: Runs stdio protocols such as local MCP servers (`~/.config/pi/mcp.json` or project `.pi/mcp.json`) directly on the working machine and terminates the entire process group on exit so wrappers like `npx` leave no orphaned child processes.
- **Machine-local HTTP (`connectionFetch`)**: Issues standard `fetch` requests from the remote machine's own network stack, OS trust store, and proxy variables, letting tools reach that machine's `localhost` or corporate VPN endpoints without exposing them to the Pi server.

## Pi Roam security and permissions: Things RBAC vs unsandboxed shell {#pi-roam-security-and-permissions}

Pi Roam enforces strict, atomic role-based access control on every workspace object inside its Things layer and isolates browser widgets in opaque-origin iframes, yet its public alpha ships with **no OS-level sandboxing**—so coding tools (`read`, `write`, `edit`, `bash`) execute with full host-user privileges on whichever machine the session targets.

### Atomic Things RBAC and opaque-origin browser widgets

Inside Pi Roam's object model, every item is a **thing** (a document, instruction set, SSH host, or model-provider sign-in) living inside a hierarchy of **places** (`Global` → workspace kinds such as a Coding project → individual sessions). People, groups, and a session's agents receive one of five roles at a place or thing: `Viewer`, `Participant`, `Editor`, `Admin`, or `None` to stop inheritance. Each plugin kind defines its own capability ticks (`Read`, `Write`, `Use`, and custom actions) mapped to role rungs.

<img src="/images/pi-roam-architecture/pi-roam-roles-share.webp" alt="Pi Roam Share Family calendar interface showing Admin, Editor, Participant, and Viewer role dropdowns for human collaborators alongside the Pi Agent assigned Editor role with live multiplayer cursors" width="1440" height="1326" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Pi Roam's role-based sharing model assigns explicit roles to both human collaborators and the Pi agent. Image: Earendil (`pi.dev/roam`).*

Three internal guarantees in `apps/roam/src/things/` make the object layer unusually rigorous for an alpha release:

1. **Commit-time atomic checks**: `ThingsStore` is the sole writer. Permission evaluation (`tx.check`) executes inside the same SQLite commit transaction as the mutation, eliminating time-of-check/time-of-use races when an admin revokes access mid-action.
2. **No existence oracle**: Missing objects, hidden items, and unauthorized targets all return one identical `denied` refusal across `Locate`, admissions, and list queries, preventing guests from probing workspace names or IDs.
3. **Capped agent inheritance with revocable elevation**: A session's agents hold `Editor` on their own session and are capped at `Participant` on objects inherited from parent workspaces. Temporary timed `Admin` elevations (`elevations.ts`) appear explicitly in the Share sheet and can be revoked immediately via "Take back."
4. **Sandboxed browser widgets**: Generated HTML from the built-in `html-widgets` plugin is versioned and served inside a sandboxed iframe on an opaque origin—keeping Pi sign-in tokens and storage unreachable from generated scripts while routing widget runtime errors back into the agent's next turn.

For IT-managed environments, Pi Roam also reads root-owned device policies—`/etc/pi/` on Linux, `/Library/Application Support/Pi/` and macOS MDM (`com.earendil.pi`), and `HKLM\SOFTWARE\Policies\Pi\Policy` on Windows—letting administrators enforce `allowSources`, `required`, and `deny` rules for plugins at every server start.

### Where alpha isolation stops: full-OS shell and server.sock

Earendil's release post states the current boundary plainly: *"We don't ship sandboxing yet. Agents run with full access to the machines they work on, the same yolo mode you know from the CLI. Roles decide what agents can do with things in Roam, not what they can do in a shell."*

That distinction matters immediately in multiplayer sessions. As we saw in our [analysis of AI agent internal-access security boundaries](/tutorials/ai-agent-internal-access-security-boundary/) and the [OpenAI EIM1 command-forwarding incident](/tutorials/openai-eim1-incident/), application-layer permission rules collapse whenever an agent can invoke an unrestricted shell on a networked host. Two additional details from `apps/roam/README.md` sharpen the operational boundary:

| Layer | Enforced isolation in public alpha | Practical implication for shared Pis |
|---|---|---|
| Chord / Things objects | Atomic RBAC (`Viewer`–`Admin`), Private places, uniform `denied` | Reliable for separating app views, documents, and Roam-managed secrets |
| Browser `html-widgets` | Opaque-origin sandboxed iframe, no Pi token/storage | Untrusted generated UI scripts cannot read Pi session credentials |
| Working-machine tools (`bash`, `read`, `write`, `edit`) | **None (full OS-user access)** | Any collaborator allowed to prompt an agent with coding tools enabled can drive full shell execution on that working machine |
| Local CLI socket (`server.sock`) | OS-user trust boundary, **no auth token** | Any process running as the owner's OS user—explicitly including an agent's shell tools on `This device`—can issue `pi-roam stop` or `pi-roam apply`; agent tools are only *instructed* to leave data/state folders alone |
| Built-in key vault on Windows | Unencrypted key file protected only by user-profile ACL | Not equivalent to macOS Keychain migration; avoid production credentials on Windows alpha |

Until Earendil ships OS sandboxing, safe multiplayer sharing requires separating trust zones at configuration time: either assign coding-enabled sessions only to trusted peers sharing the same host-level trust boundary, point remote work at disposable SSH VMs via `pi-env`, or disable the `Coding tools` plugin entirely inside guest-facing workspaces.

## Pi Roam plugin design: how pi-gamelab separates roles and subagents {#pi-roam-plugin-design}

Mario Zechner's open-source [`badlogic/pi-gamelab`](https://github.com/badlogic/pi-gamelab) plugin (`demo.gamelab`) shows the exact blueprint for shipping a safe, non-coding multiplayer app on Pi Roam: switch off all coding tools at workspace creation, render distinct UIs per role, isolate generated HTML behind strict CSP, and offload slow builds to a non-blocking subagent.

When a parent creates a Game Lab, `demo.gamelab.lab` provisions four fixed components together: a `Robot` settings/games store, parent-editable kid-safety `Robot rules`, a `Speech service` whose bearer token is sealed into Pi Roam's `Secrets` vault (never exposed back to browser or worker), and **`Coding tools` with every tool switched off** so the robot has zero file or shell access.

From that single plugin repository (`contract.ts`, `store.ts`, `server.ts`, `worker.ts`, `web.tsx`), Pi Roam renders two completely different applications keyed by Chord role:

- **Child (`Participant`)**: Sees a chromeless full-screen voice robot (`frame: "app"`) with glowing eyes tracking listening/thinking/speaking states and large game buttons—no sidebar, no settings, no raw transcript.
- **Parent (`Editor`)**: Gets full Pi Roam chrome, a "View as child" preview toggle, the live chat and tool-call transcript, a Games manager (play locally, push to the child's screen, single-step undo, hide, delete), and a Robot tab for safety rules and invite links.

Two architectural patterns in `pi-gamelab` are directly reusable for any team building interactive Pi Roam plugins. First, the main conversation acts purely as the fast voice interface and hands every game creation or edit to a background builder subagent (`pi__subagents__tools__spawn` scoped only to `demo__gamelab__robot` tools) without waiting—so when a child barges in mid-sentence and interrupts the main voice turn, the background build keeps running and posts its completion back into the session. Second, generated games are stored as self-contained HTML up to **512 KiB** (keeping the previous revision for one undo) and served from single-use routes (`GET /x/demo.gamelab/game/<lab>/<robot>/<game>`) with a hardened Content-Security-Policy: opaque origin (no Pi cookie or storage), `connect-src 'none'` (zero outbound network calls), allowlisted static CDN hosts (`jsdelivr`, `unpkg`, `cdnjs`), and an inline error-relay script that feeds runtime exceptions back into the agent's `errors` tool for self-repair.

## Pi Roam vs Pi CLI vs Pi Durable: when to use each {#pi-roam-vs-pi-cli-vs-pi-durable}

Pi Roam does **not** replace Pi CLI: Earendil explicitly splits its ecosystem into four layers—`Pi AI` (LLM provider library), `Pi Durable` (embeddable crash-recoverable harness), `Pi CLI` (single-user terminal coding agent), and `Pi Roam` (multiplayer web/desktop agentic operating system)—and notes that Pi Roam and Pi CLI do not yet map cleanly onto each other.

| Dimension | Pi CLI | Pi Durable (`@earendil-works/pi-durable`) | Pi Roam (`apps/roam`) |
|---|---|---|---|
| **Primary surface** | Terminal UI (TUI) | TypeScript library embedded in your own app | Web browser + thin macOS desktop wrapper |
| **Users per session** | Single local developer | Multi-client stream/steer (you build auth & UI) | Native multiplayer with roles, `@` mentions, guest links |
| **State & recovery** | Local session files | Checkpointed SQLite entries, documents, tasks | Pi Durable inside per-session forked workers + Chord SQLite store |
| **Extensibility** | Local TypeScript extensions, skills, prompts | Custom tools, extensions, storage adapters | 45 built-in + live hot-reloaded Chord plugins (`pi-roam apply`) |
| **Remote execution** | Local shell (or manual SSH) | Host-supplied `ExecutionEnv` (or `pi-env`) | Built-in `pi-env` SSH/Radius machines, switchable mid-session |
| **OS sandboxing** | Unsandboxed ("yolo" CLI mode) | Delegated to host `ExecutionEnv` | **Unsandboxed in public alpha** (Things RBAC only) |
| **Best fit today** | Fast single-player terminal coding | Embedding durable agents in custom SaaS/backends | Shared agent workspaces, non-coding custom UIs, phone-to-desktop continuity |

For solo terminal developers already running Pi CLI—whose minimal harness design we compared against plugin-heavy runtimes in [DeepSeek Harness vs Pi Agent](/tutorials/deepseek-harness-vs-pi-agent/)—switching to Pi Roam today sacrifices terminal ergonomics because Roam still lacks a full terminal interface (while Chord's `@earendil-works/chord/tui` surface exists in the package, Earendil states Roam's terminal experience is not yet ready). Conversely, teams that want non-engineers, reviewers, or mobile users to join live sessions and interact with bespoke interfaces get primitives in Pi Roam that terminal harnesses cannot offer.

That split also surfaced directly in the Hacker News launch thread (886 points, 247+ comments): developers praised Chord and Pi Durable as real primitives for persistent, distributed multi-user agent apps, while small-team engineers pushed back on DevOps churn and the tension between individually malleable workspaces and repo-wide deterministic guardrails (linters, committed hooks, shared policies)—the same runtime-governance boundary we explored in [why agent harnesses are replacing frameworks in production](/tutorials/agent-framework-harness-runtime-production/).

## Pi Roam self-hosting setup: CLI install, Radius vs own tunnel, and alpha limits {#pi-roam-self-hosting-setup}

Self-hosting Pi Roam requires Node 26.15.1+ (or the bundled CLI installer) on macOS or glibc Linux plus a browser supporting the Navigation API (Chrome 102+, Safari 26.2+, Firefox 147+); the default server binds locally on port `8799` and works either with Earendil's optional Radius relay or your own domain and tunnel.

```sh
# Install both the Pi Roam server and local pi-env daemon (macOS / glibc Linux)
curl -fsSL https://pi.dev/roam/install.sh | sh

# Start the default Pi under its background supervisor (port 8799) and print status
pi-roam
pi-roam status

# Build and hot-reload changed plugins live without dropping active sessions
pi-roam apply

# Machine-only enrollment (installs only the pi-env Rust daemon, no Node)
curl -fsSL https://pi.dev/roam/install.sh | PI_ENV_CODE=CODE sh -s -- --machine --gateway https://radius.pi.dev
```

The standalone installer downloads exact SHA-256-verified `.tar.gz` pieces from `dl.earendil.com` (pinned Node + `esbuild`, Linux `libatomic.so.1` with `$ORIGIN/../lib` `RUNPATH`, all eight `pi-env` daemon targets for SSH deployment, and the JS Pi Roam package). On macOS, config lives in `~/.config/pi/server/<name>` and private SQLite data in `~/Library/Application Support/Pi/pis/<name>`; on Linux, Pi Roam follows `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_STATE_HOME`, and `XDG_CACHE_HOME`. Every server refuses to start if its config or plugin root is group- or world-writable (`chmod o-w` / `g-w`).

### Radius sharing rules vs self-hosted tunneling

**Radius** is Earendil's optional commercial companion service (Radius Roaming is free during public alpha, with paid tiers planned around Roaming, Inference, Storage, and Compute). Under host protocol `pi-server.host.v6` (`apps/roam/docs/radius-sharing.md`), Radius avoids holding an independent copy of your invite database through two strict rules:

1. **The Pi decides; Radius mirrors**: On every role change or reconnect, the Pi pushes its complete `{ "users": [...], "admissions": [...] }` access set via `PUT /v1/servers/<server>/access`. Revoking a role or ending a sign-in removes that entry on the next report; guest cookies (30-day rolling TTL) stop working the moment their admission drops.
2. **Channel-bound relayed sign-ins**: A Pi Roam sign-in token relayed through Radius is honored only when it matches the identity of that channel's Radius cookie (`owner`, `user`, or `admission`), preventing token replay across accounts in a shared browser. Invite links (`https://radius.earendil.com/j/<handle>/<id>.<secret>`) never redeem on `GET`, protecting links from email scanners and chat unfurlers.

If you prefer zero third-party relay, Pi Roam's built-in `public-address` plugin lets you bind your own HTTPS hostname or reverse tunnel (such as Tailscale, Cloudflare Tunnel, or WireGuard) and generate direct `/_pi-roam/invite/#<id>.<secret>` links—with the only operational difference being that Pi Roam without Radius sends no invite emails and shows no centralized "Shared with you" directory.

### Current platform, npm plugin, and homonym limits

Before deploying the alpha beyond personal experiments, verify five concrete limitations documented in the repository:

- **No bundled `npm` in the standalone CLI install (`ERNDL-1375`)**: Because the packaged Node piece currently omits `npm`, `pi-roam plugin install npm:...` is refused (`"npm isn't available to this Pi"`). Local folder plugins and zero-dependency `git:` plugin repositories work; git plugins with a `package.json` require `npm` on `PATH`.
- **Platform gaps**: macOS ships a native thin-wrapper desktop app; Linux requires running the server and opening a browser (no desktop app yet); iOS and Android rely on mobile browsers or PWA; Alpine/musl Linux and Android Termux cannot run the server (no official Node build) but **do** work in `--machine` mode as `pi-env` targets.
- **Experimental Windows status (`ERNDL-1059`)**: Every Windows CLI call warns that Windows support is in progress; SSH hosts are refused, forced stops kill processes immediately without graceful process-group signals, and the built-in key vault stores its key unencrypted behind user-profile ACLs.
- **Missing alpha features**: Beyond OS sandboxing, Earendil's launch post lists automated backups (a `backup` plugin exists in source, though end-to-end backup UX remains under development) and scheduled tasks as incomplete.
- **Homonym check (`npm:pi-roam`)**: An unrelated community extension published on `pi.dev/packages/pi-roam` in May 2026 (`w-winter`, v0.1.2) handles `tmux` session handoff for Pi CLI. Official Pi Roam installs from `pi.dev/roam` or `github.com/earendil-works/pi` (`apps/roam`).

If you want to evaluate Pi Roam safely this week, run the server on an isolated Linux VM or dedicated Mac user account, point coding sessions at disposable SSH boxes via `pi-env`, and turn off `Coding tools` in any workspace you share with untrusted guests.

## References {#references}

1. Earendil Inc. (2026-12-21). *Pi Goes Roaming* (Public alpha technical announcement & explicit alpha limits). [https://earendil.com/posts/pi-roam/](https://earendil.com/posts/pi-roam/)
2. Earendil Inc. (2026-12-21). *Announcing Pi Roam & Our Seed Round* ($25M Series Seed, Radius Roaming, enterprise Pi integrations). [https://earendil.com/posts/announcing-roam-and-seed/](https://earendil.com/posts/announcing-roam-and-seed/)
3. Earendil Inc. (2026-12-22). *earendil-works/pi Monorepo — `apps/roam`, `packages/chord`, `packages/env`* (Architecture, Things RBAC, 55 MiB worker budget, Radius sharing v6, CLI install docs). [https://github.com/earendil-works/pi](https://github.com/earendil-works/pi)
4. Mario Zechner (2026-12-21). *badlogic/pi-gamelab* (Open-source third-party Pi Roam plugin demonstrating role-split views, disabled coding tools, subagent builds, and CSP-sandboxed HTML games). [https://github.com/badlogic/pi-gamelab](https://github.com/badlogic/pi-gamelab)
5. Tim Fernholz, TechCrunch (2026-12-21). *Earendil releases Pi Roam, an open source agentic operating system* (Funding details, Pi Durable 2.4M weekly downloads, co-founder interview). [https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/](https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/)
