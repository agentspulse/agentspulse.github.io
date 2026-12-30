---
layout: article-sky
article_variant: technical-analysis
lang: en
title: "Haiku OS LLM Forks Compared: RenkuOS, air/OS, Beacon, and R5 OS"
seo_title: "Haiku OS LLM Forks: RenkuOS, air/OS, Beacon & R5 OS"
description: "How Haiku OS LLM forks—RenkuOS, air/OS, Beacon 0.7.1, and R5 OS—compare on ARM64, RISC-V, GPU drivers, and upstream Haiku's anti-AI policy."
keywords: "haiku os llm forks, renkuos, haiku os ai policy, haiku os ai, air/os, beacon os, r5 operating system"
tags: [ai-coding-agents, open-source, operating-systems, haiku-os, risc-v, arm64]
categories: [ai-coding-agents]
permalink: /tutorials/haiku-os-llm-forks/
thumbnail: "/images/haiku-os-llm-forks/cover.jpg"
og_image: "/images/haiku-os-llm-forks/cover.jpg"
date: 2026-12-30
last_modified_at: 2026-12-30
author_name: "AgentsPulse Editorial Team"
cover_alt: "R5 Operating System 2026.1 Alpha 1 dark desktop built on Haiku, showing the redesigned Settings window, floating Deskbar, and Tracker browsing a multi-user home folder at /boot/home/users/user/Documents"
cover_width: 1600
cover_height: 900
zoomable_images: true
dek: "Haiku Project bans every line of LLM-generated code, yet four AI-assisted forks—RenkuOS, air/OS, Beacon, and R5 OS—now ship Apple Silicon M1, six-board RISC-V, GPU acceleration, and multi-user UAC while flooding upstream with bug discoveries."
key_takeaways:
  - "Upstream Haiku bans LLM-generated code and bug-report prose, yet paid contractor waddlesplash logged ~300 commits in 30 days (371 across November and mid-December 2026) hand-fixing bugs surfaced by pro-LLM forks."
  - "Each active fork targets a distinct hardware or architectural gap: RenkuOS focuses on x86/ARM64 VMs and Vulkan spec reservation, air/OS targets ARM64 SBCs, M1 Macs, and 23 native apps, Beacon 0.7.1 boots six RISC-V SBCs from one 708 MiB microSD image, and R5 OS adds x86-64 multi-user accounts with UAC and AMD GPU acceleration."
  - "Three of the four forks check AGENTS.md or CLAUDE.md directly into their source trees, while upstream Haiku warns that many downstream LLM fixes are incorrect even when the underlying bug is real."
  - "Every fork remains pre-release (nightlies, Alpha 1, or microSD-only images), and Vitruvian OS 0.7.0 pairs Haiku's desktop with a Linux kernel instead of forking Haiku's kernel."
article_toc:
  - id: "haiku-os-ai-policy-how-upstream-bans-llm-code-yet-hand-fixes-fork-bugs"
    label: "Haiku OS AI Policy"
  - id: "haiku-os-llm-forks-compared-renkuos-vs-airos-vs-beacon-vs-r5-os"
    label: "Four Forks Compared"
  - id: "tabby-ppc-and-vitruvian-os-vs-haiku-forks-powerpc-and-linux-kernel-alternatives"
    label: "Tabby-PPC & Vitruvian OS"
  - id: "how-to-test-haiku-os-llm-forks-choosing-a-build-for-vm-risc-v-or-arm64"
    label: "How to Choose & Test"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/mit-no-claude-license/"
    title: "MIT No Claude License (MITNC-1.0) vs MIT"
    description: "How license-level anti-AI clauses compare to project contribution rules and SPDX compliance."
  - url: "/tutorials/unsafe-rust-llm-agents/"
    title: "Unsafe Rust Audits with LLM Agents"
    description: "Measuring defect discovery rates and cost per bug when coding agents audit systems code."
  - url: "/tutorials/artcraft-adobe-clones/"
    title: "ArtCraft: AI-Built Open Source Adobe Clones"
    description: "A closer look at the LLM-built creative suite connected to air/OS's Craft applications."
---

The Haiku Project bans LLM-generated code from its source tree, yet its paid contractor logged roughly 300 commits in 30 days—371 across November and mid-December 2026—mostly fixing bugs discovered by LLMs working on **Haiku OS LLM forks**. Between September and December 2026, four independent forks embracing coding agents—**RenkuOS**, **air/OS**, **Beacon**, and **R5 Operating System**—pushed the 25-year-old BeOS-inspired codebase onto hardware and features upstream still lacks, from a single microSD image booting six RISC-V boards to Apple Silicon M1 builds, hardware Vulkan acceleration, and multi-user login screens.

For systems engineers following [AI coding agent engineering on AgentsPulse](/), this cluster is a rare natural experiment on one shared C++ operating-system codebase. Upstream Haiku keeps a strict human-only policy, while four forks check `AGENTS.md` and `CLAUDE.md` directly into their repositories and ship at very different speeds and quality boundaries. Comparing their hardware targets, measured benchmarks, and upstream friction clarifies which fork solves a real systems gap and where LLM-accelerated OS work still breaks down.

## Haiku OS AI policy: how upstream bans LLM code yet hand-fixes fork bugs

Upstream Haiku prohibits LLM-generated code in its source tree and LLM-generated prose in bug reports or forum posts, while treating real defects surfaced in pro-LLM forks as fair game for hand-written fixes.

In the [Haiku Activity & Contract Report for November 2026](https://www.haiku-os.org/blog/waddlesplash/2026-12-14-haiku_activity_contract_report_november_2026/) (covering `hrev60317` through `hrev60523`, published December 14, 2026), paid contract developer `waddlesplash` drew an explicit three-part line on AI contributions—distinct from license-level bans like the [MIT No Claude License (MITNC-1.0)](/tutorials/mit-no-claude-license/) because Haiku leaves its MIT source license open to forks while enforcing strict governance at its own merge boundary:

1. **Source tree**: Zero LLM-generated code is accepted. Every patch merged into Haiku must be written by a human contributor.
2. **Bug tracker and forums**: LLM-generated prose is prohibited. Contributors who cannot explain a bug in their own words—or cannot demonstrate a practical problem—are asked not to file tickets.
3. **Tests and external bug discovery**: LLM-generated tests *"may be tolerated if they're attached to tickets"* (still barred from the source tree), and developers routinely inspect problems found in pro-LLM forks to write clean upstream fixes by hand.

That asymmetric loop immediately changed upstream Haiku's workload. By December 14, `waddlesplash` reported around 300 personal commits in the prior 30 days and 371 across November and December, admitting that after initially keeping up with the influx, *"at this point we're falling behind somewhat."* `waddlesplash` also flagged a quality caveat echoed in [evaluations of AI coding-agent bug fixes](/tutorials/claude-code-bug-prevention-results/): many defects surfaced by pro-LLM forks were *"fixed, i.e. incorrectly, in many cases"* downstream, so upstream maintainers must re-analyze root causes from scratch before landing patches.

The concrete commits listed in the November report show what kind of legacy C++ bugs automated code auditing turns up, mirroring patterns seen when [LLM agents audit unsafe systems code](/tutorials/unsafe-rust-llm-agents/):

- **API bounds safety**: Haiku added a size-checked `BMessage::Unflatten` overload and deprecated the original BeOS-era raw `void*` variant that could overrun buffers on malformed headers.
- **Filesystem and query integrity**: Fixes for improperly sized index keys in BFS and generic queries uncovered a missing reset in a failure-rollback path that risked disk corruption.
- **Kernel and driver concurrency**: Race conditions and logic errors were patched across HDA audio, PS/2, USB, PC serial, XHCI bounds checks, NVMM Intel kernel panics, and x86_64 signal-frame validation (refactored into userspace so corrupted frames trigger `SIGSEGV` instead of crashing the kernel).

Upstream Haiku continues to develop ARM64, RISC-V, and SPARC ports manually—its November report notes Raspberry Pi 4 ARM64 now reaches the kernel with SMP enabled, though it still cannot mount a boot device. `waddlesplash` framed Haiku's stance around personal computing remaining *"by humans and for humans,"* predicting the wave of LLM-found bugs will subside once finite latent defects in existing lines of code are exhausted.

## Haiku OS LLM forks compared: RenkuOS vs air/OS vs Beacon vs R5 OS

The four active **Haiku OS LLM forks** each target a distinct engineering gap: RenkuOS focuses on community driver velocity and Vulkan plumbing, air/OS focuses on ARM64 boards and native productivity apps, Beacon focuses on single-image RISC-V hardware enablement, and R5 OS overhauls x86-64 desktop security and graphics.

| Dimension | RenkuOS | air/OS | Beacon (0.7.1) | R5 OS (2026.1 Alpha 1) |
|---|---|---|---|---|
| **Primary hardware** | x86-32, x86-64, ARM64 (QEMU & UEFI VMs), PPC 750 cross-compile | x86-64 (AMD/Nvidia, Framework), ARM64 (Pi 4/5, Radxa, Apple M1) | 6 RISC-V SBCs on one microSD (JH7110 & SpacemiT K1) | x86-64 PCs only (so far) |
| **Graphics & GPU** | Khronos `RENKU` author ID & `VK_RENKU_surface` reserved | Hardware GPU acceleration + GPU MediaConverter | PowerVR @ 594 MHz (Mesa `pvr` Vulkan, Zink OpenGL 2.1, HW decode) | Native AMD desktop/Vulkan/OpenGL accel (Intel planned next) |
| **AI repo conventions** | `AGENTS.md`, `Agents/security-reviewer`, `UPSTREAM.md` | Public Git changelog + CI; "Extended with AI" | `AGENTS.md`, `CLAUDE.md`, `AGENTS.Haiku.md`; never submits upstream | `AGENTS.md` in repo root |
| **Flagship apps & store** | Spritz Depot, Gobe Productive, Ladybird port, RDP server | 23 new native apps (Craft suite, Summit WebKit, Proton CI); Sente | Webscape Netfarer (rebranded Firefox), retro games, Genesis emulators | Aomi (Servo browser), Writan word processor, Appsolutely store |
| **Haiku compatibility** | Binary/repo compatible (`pkgman` in-place switch) | Builds on Haiku kernel & native APIs; Summit also runs on stock Haiku | Explicit Haiku/BeOS binary compatibility | Keeps Haiku programming interfaces; adds multi-user uid ≥ 1000 |
| **Maturity & scale** | Nightlies; 150 PRs in first 2 months, past PR #1850 by late Dec | Dev builds; site lists 10,453 changelog commits (Dec 28 UTC) | Release 0.7.1 (~708 MiB SD image; microSD boot only) | 2026.1 Alpha 1 (Build 10131); claims 170+ Haiku tickets fixed |

Across the group, repository structure reflects modern [production agent harness practices](/tutorials/agent-framework-harness-runtime-production/): instead of treating AI use as ad-hoc copy-paste, maintainers check explicit `AGENTS.md`, `CLAUDE.md`, or dedicated reviewer skills straight into version control so coding agents follow project build rules and safety checks.

### RenkuOS: Vulkan spec reservation, community velocity, and pkgman migration

Forked on September 2, 2026 (with its first pull request landing September 3), [RenkuOS](https://renkuos.org/) was created specifically because contributors hit policy walls trying to use AI coding tools on upstream Haiku. Unlike single-developer experiments, RenkuOS grew quickly as a multi-contributor fork: its October 30 progress report tallied 150 merged pull requests from 15 contributors in two months, and by late December 2026 `RenkuOS/Source` had passed PR #1850 across x86-32, x86-64, and two ARM64 VM variants (QEMU and UEFI, targeting setups such as Apple Silicon hypervisors).

<img src="/images/haiku-os-llm-forks/renkuos-arm64.png" alt="RenkuOS running on ARM64 inside QEMU, displaying the RenkuOS Deskbar, native Terminal listing arm64 hpkg packages, and R Memo sticky notes" width="1436" height="976" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*RenkuOS running an ARM64 build in QEMU with Terminal showing `.hpkg` package builds and the RenkuOS Deskbar. Source: RenkuOS official screenshots gallery (renkuos.org).*

Two technical milestones distinguish RenkuOS inside the **Haiku OS AI** ecosystem:

- **Upstream Vulkan specification reservation**: In late November 2026, Phoronix reported that the upstream Khronos Vulkan API specification merged a patch—assisted by Claude Opus 5.5—reserving the `RENKU` author ID and an extension number for the forthcoming `VK_RENKU_surface` window-system extension. The patch reserves the specification slot ahead of a finished GPU driver, signaling long-term graphics-stack work.
- **Structured agent review and hardware bring-up**: `RenkuOS/Source` ships an `Agents/` directory (including `Agents/security-reviewer`), an `UPSTREAM.md` tracking file, and hardware fixes contributed across odd real-world machines—including Raspberry Pi 4 ARM64 USB, AMD Chromebook GPU-hosted audio (Acer Kasumi), MacBook7,1 internal disk boot, eMMC boot, and UAC2 USB audio.

RenkuOS ships nightly builds only (no versioned stable release) alongside its own Spritz Depot package repository and an optional `RenkuRemoteDesktop` RDP server.

### air/OS: ARM64 single-board computers, Apple Silicon M1, and native Craft apps

[air/OS](https://airos.works/) takes the broadest surface-area bet: *"Built on Haiku. Extended with AI."* As of December 28, 2026 UTC, its public dashboard reports **23 new native applications**, **6 newly supported ARM64 single-board computers**, **101 tracked source branches**, and **10,453 commits** in its public changelog. These counts are self-reported project metrics, and air/OS ships as development builds.

Hardware reach is air/OS's headline draw. On x86-64 it ships editions targeting AMD and Nvidia GPUs as well as Framework laptops; on ARM64 it targets Raspberry Pi 4, Raspberry Pi 5, several Radxa boards, and an Apple Silicon M1 build—tested mainly on an M1 iMac per The Register, with broader M1 MacBook and Mac mini support still unverified in day-to-day testing.

<img src="/images/haiku-os-llm-forks/airos-wordcraft.png" alt="WordCraft native document editor running on air/OS inside a classic yellow-tabbed Haiku window with ribbon formatting controls" width="1292" height="853" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*WordCraft—part of air/OS's native Craft office suite—running inside Haiku's yellow-tabbed window chrome. Source: air/OS project site (airos.works).*

Software expansion runs in parallel with hardware bring-up. air/OS bundles early native ports of the Craft office suite (`WordCraft`, `GridCraft`, `PDFCraft`, `DeckCraft`—linked in The Register's coverage to the LLM-built [ArtCraft suite](/tutorials/artcraft-adobe-clones/)), `Summit` (a native WebKit browser with reader mode, PDFs, Firefox Add-ons extension prompts, and developer tools that also runs on stock Haiku and Linux), CI-built community ports of Proton VPN and Proton Mail Bridge, a GPU-accelerated `MediaConverter`, and Android app support. A companion effort called `Sente` adds an alternative app store (`Bento`), the `Flit` browser, and native media/IPTV players, many written in OCaml.

### Beacon 0.7.1: six RISC-V boards on one microSD card and hardware benchmarks

[Beacon](https://github.com/JoeCommando/Beacon-OS) is the most transparently benchmarked fork in the cluster. Its repository README opens by stating *"Development is AI-assisted"*, keeps `AGENTS.md`, `CLAUDE.md`, and `AGENTS.Haiku.md` side by side in the root directory, preserves Haiku binary compatibility, and explicitly promises *"it never submits code to Haiku."*

Beacon **0.7.1 ("A Driver Saved My Night")**, released in December 2026 (with dual desktop themes—OS/2 Warp 3-inspired *Alternate Universe* and *Original Haiku*—added December 29), boots **six RISC-V single-board computers from a single ~708 MiB microSD image** without flashing board firmware: four StarFive JH7110 boards (Orange Pi RV, VisionFive 2, VisionFive 2 Lite, Milk-V Mars) and two 8-core 1.6 GHz SpacemiT K1 boards (Orange Pi RV2, Milk-V Jupiter). On the K1 boards, 0.7.1 enables 1080p60 HDMI desktop output, PowerVR Vulkan graphics, HDMI audio, Wi-Fi/Ethernet, and hardware H.264, H.265, and VP9 video decoding on the display video layer.

<img src="/images/haiku-os-llm-forks/beacon-071-jupiter-netfarer.jpg" alt="Beacon 0.7.1 running Webscape Netfarer on a RISC-V Milk-V Jupiter, playing a YouTube video with hardware decoding alongside the Beacon Deskbar" width="1280" height="720" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Webscape Netfarer (Beacon's rebranded Firefox port in retro look) playing hardware-decoded YouTube on a RISC-V Milk-V Jupiter running Beacon 0.7.1. Source: Beacon-OS GitHub repository.*

Unlike projects that only cite commit totals, Beacon publishes author-measured before-and-after benchmarks captured on an Orange Pi RV between December 4 and 7, 2026:

| Orange Pi RV benchmark (author-measured) | Before (0.5 / stock) | Beacon 0.6–0.7 | Engineering mechanism |
|---|---|---|---|
| CPU clock | 1.0 GHz | 1.5 GHz (0.6) | Clock/frequency enablement |
| GPU stack | Software OpenGL | PowerVR @ 594 MHz (0.7) | Mesa `pvr` Vulkan + Zink OpenGL 2.1 (thermal-limited) |
| Chocolate Doom 1080p (window / fullscreen) | 18 fps / 0.1–8 fps | 55.8 fps / ~51 fps (0.7) | Direct 4-buffer scan-out bypassing `app_server` copies |
| WebGL 1 in Webscape Netfarer | Unavailable | ~47–55 fps on GPU (0.7) | No WebGL 2 or antialiasing yet |
| YouTube full page load in Netfarer | 234–254 s (0.5) | ~45 s warm (0.6) / ~48 s fresh (0.7) | First launch after cold boot still takes 60 s usable / 78 s full |
| Misaligned 4 KB memory copy | 349 MB/s | ~3,000–3,100 MB/s (0.6) | Low-level RISC-V memory-copy optimization |
| 720p video frame to overlay plane | — | 3.4 ms (10% of one core) (0.6) | Hardware video overlay offload |

Beacon's documentation is equally candid about limits: it boots strictly from the microSD card slot (USB storage, NVMe, and GRUB boot remain unsupported), and single-board hardware bottlenecks still make cold-boot web browsing feel slow despite the 5× speedup.

### R5 Operating System: multi-user UAC, AMD GPU acceleration, and the Aomi browser

[R5 Operating System](https://www.r5os.org/) (**2026.1 Alpha 1**, Build 10131, December 2026) stays exclusively on x86-64 for now, but makes the deepest architectural break with traditional single-user BeOS/Haiku security assumptions. Its repository (`nickrusman-bot/r5os`) includes `AGENTS.md`, preserves Haiku application API compatibility, and claims **170+ tickets from Haiku's bug tracker fixed** alongside **500+ additional changes** since Alpha 1. (Contributors inspecting licensing should check current headers carefully: the `r5os.org` footer labels R5 code MIT and logo artwork GPL-3.0-or-later, while an earlier November 2026 repository README described a multi-license tree with new R5-owned files defaulting to GPL-3.0-or-later.)

<img src="/images/haiku-os-llm-forks/r5os-uac-dark.jpg" alt="R5 Operating System dark desktop dimmed behind a yellow-tabbed Administrator elevation dialog asking permission for Settings to make system changes" width="1152" height="707" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*R5 OS pairs Haiku's classic yellow window tab with a screen-dimming Administrator elevation prompt, separating normal accounts from root. Source: R5 Operating System project site (r5os.org).*

Where stock Haiku runs the desktop user as root (`uid 0`), R5 OS assigns standard accounts user IDs `1000+` with private folders under `/boot/home/users/<name>`, adds a pre-Tracker sign-in screen, lock screen, guest mode, `sudo` in Terminal, a per-account encrypted keystore backed by Monocypher 4.0.2, and screen-dimming UAC-style prompts when an application requests system-wide changes. On the desktop and graphics side, R5 Alpha 1 adds hardware-accelerated compositing, Vulkan, and OpenGL on selected AMD GPUs (Intel graphics are slated for the next alpha), dual-monitor layouts, touch gestures, IPv6/WPA3, MediaTek Wi-Fi 6, and driverless AirPrint/IPP printing. Its native app lineup pairs **Aomi** (an experimental browser wrapping the Rust-based Servo engine) with **Writan** (a native word processor) and the upcoming **Appsolutely** app store.

## Tabby-PPC and Vitruvian OS vs Haiku forks: PowerPC and Linux-kernel alternatives

Two neighboring projects frequently appear alongside **Haiku OS LLM forks** in late-2026 coverage, yet occupy separate architectural niches: **Tabby-PPC** is an earlier Claude-assisted PowerPC port, while **Vitruvian OS** runs Haiku's desktop atop Linux.

- **Tabby-PPC (`ActionRetro/Tabby-PPC` & `warpdesign/Haiku-PowerPC`)**: Created by YouTuber Sean Malseed (ActionRetro) using Claude assistance when Haiku Beta 6 arrived in September 2026, Tabby-PPC is an out-of-tree build bringing Haiku to 32-bit PowerPC G3 and G4 Macs; a community fork (`warpdesign/Haiku-PowerPC`) extends it to boot to desktop on real Pegasos 2 hardware. Around the same time, developer Rui Carmo halted an unofficial ARM64 Haiku effort after running into Haiku's anti-LLM stance—an early preview of the split that produced RenkuOS, air/OS, Beacon, and R5 OS.
- **Vitruvian OS (V\OS 0.7.0, December 2026)**: Vitruvian OS keeps a **Linux kernel** underneath and runs Haiku's display server (`app_server`) plus the open-sourced BeOS Tracker desktop on top. In The Register's December 29 test inside UTM, V\OS 0.7.0 installed cleanly and booted rapidly to a Haiku-like desktop, though networking failed to come up in that VM run. Choosing Vitruvian OS solves hardware driver availability through Linux itself, whereas the four Haiku forks keep Haiku's native kernel and APIs.

## How to test Haiku OS LLM forks: choosing a build for VM, RISC-V, or ARM64

All four active **Haiku OS LLM forks** are pre-release builds (nightlies, development builds, or Alpha 1), so testing belongs in a virtual machine, a spare USB stick, or a dedicated microSD card—never on a primary production disk.

Match the build to the hardware you actually own:

- **Testing in QEMU, UTM, or converting an existing Haiku x86-64 VM → RenkuOS**: If you already run a stock Haiku x86-64 installation and want to switch in place without flashing a fresh image, RenkuOS documents a three-step `pkgman` repository migration in Terminal:

```bash
pkgman add-repo https://renkuos.freemyip.com/repo/x86_64
pkgman drop-repo Haiku
pkgman full-sync
```

  Take a VM snapshot first, because nightly builds track main-branch commits directly and can break between updates.
- **Testing on RISC-V single-board computers → Beacon 0.7.1**: Flash `beacon-0.7.1-riscv64.image.xz` (~708 MiB; verify the full SHA-256 checksum starting `d2fd25c490ca` in the Beacon 0.7.1 README) onto a microSD card for Orange Pi RV/RV2, VisionFive 2/2 Lite, or Milk-V Mars/Jupiter. Remember that USB, NVMe, and GRUB booting are unsupported.
- **Testing on Raspberry Pi 4/5, Radxa ARM64 boards, Framework laptops, or an M1 iMac → air/OS**: Check air/OS's per-device hardware status page before flashing, since Apple Silicon M1 support has primarily been verified on an M1 iMac and individual driver branches move fast.
- **Testing multi-user security, dual monitors, or AMD GPU compositing on x86-64 → R5 OS 2026.1 Alpha 1**: Boot from a spare USB stick on supported AMD hardware; if you rely on Intel graphics acceleration or display DPI scaling, wait for the next alpha milestone listed on `r5os.org`.

For open-source maintainers evaluating AI policies beyond Haiku, the operational lesson is already clear on the ground. Banning LLM code in an upstream repository does not insulate a project from AI-driven activity when its license permits forks: agents will still audit the upstream codebase, fork around hardware bottlenecks, and push defect reports back to the core team faster than a single paid maintainer can hand-rewrite fixes. Teams that choose a human-only source tree—much like developers tightening [debugging boundaries around coding agents](/tutorials/ai-coding-agent-debugging-ruby/)—need explicit triage rules separating verifiable reproductions and minimal test cases from unreviewed AI patches.

## References

1. waddlesplash (Haiku Project), [*Haiku Activity & Contract Report, November 2026*](https://www.haiku-os.org/blog/waddlesplash/2026-12-14-haiku_activity_contract_report_november_2026/) (hrev60317–hrev60523), December 14, 2026.
2. RenkuOS Project, [*RenkuOS Source Repository & Download Guide*](https://github.com/RenkuOS/Source) and [renkuos.org](https://renkuos.org/) (accessed December 30, 2026); Michael Larabel (Phoronix), [*AI Fueled Fork Of Haiku OS Working On Vulkan Support*](https://www.phoronix.com/news/RenkuOS-AI-Haiku-Vulkan), November 29, 2026.
3. air/OS Project, [*air/OS — Built on Haiku. Extended with AI*](https://airos.works/) (build data refreshed December 28, 2026 UTC).
4. JoeCommando, [*Beacon-OS 0.7.1 Repository & Orange Pi RV Benchmarks*](https://github.com/JoeCommando/Beacon-OS), December 2026.
5. R5 Operating System Project, [*R5 OS 2026.1 Alpha 1 (Build 10131)*](https://www.r5os.org/) and [nickrusman-bot/r5os](https://github.com/nickrusman-bot/r5os); Liam Proven (The Register), [*AI-free Haiku OS seeing lots of AI-related activity*](https://www.theregister.com/os-platforms/2026/12/29/ai-free-haiku-os-seeing-lots-of-ai-related-activity/5318553), December 29, 2026.
