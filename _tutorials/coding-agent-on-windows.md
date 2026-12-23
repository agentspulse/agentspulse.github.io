---
layout: article-sky
article_variant: research-review
lang: en
title: "Coding Agent on Windows: WSL2 vs Git Bash and /mnt/c Benchmarks"
seo_title: "Coding Agent on Windows: WSL2 vs Git Bash & /mnt/c Benchmarks"
description: "Running a coding agent on Windows? SemiAnalysis replayed 5,597 commands: Linux took 67 s, WSL2 disk 112 s, Git Bash 507 s, and /mnt/c 940 s."
keywords: "coding agent on windows, wsl2 performance vs native linux, wsl2 filesystem performance, wsl2 performance optimization, claude code agent on windows"
tags: [windows, wsl2, coding-agents, claude-code, benchmarks]
categories: [ai-coding-agents]
permalink: /tutorials/coding-agent-on-windows/
thumbnail: "/images/coding-agent-on-windows/cover.png"
og_image: "/images/coding-agent-on-windows/cover.png"
date: 2026-12-23
last_modified_at: 2026-12-23
author_name: "AgentsPulse Editorial Team"
cover_alt: "Horizontal bar comparison of 5,597 replayed coding-agent commands across bare-metal Linux (67 s), WSL2 native Linux disk (112 s), Git Bash on Windows (507 s), and WSL2 on /mnt/c (940 s)"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Benchmark & Setup Guide"
research_scope: "SemiAnalysis 112-session dual-boot benchmark (Dec 23, 2026) · Microsoft Learn WSL 2 & Dev Drive docs · Anthropic Claude Code WSL docs · OpenAI Codex CLI WSL docs · Git for Windows performance docs"
scope_note: "All command-replay timings come from SemiAnalysis's single dual-boot laptop test on Linux and Windows 11 with Microsoft Defender enabled, excluding agents' find and disk-wide scans. End-to-end session time also includes LLM API latency, which was not part of the replay."
dek: "Running a coding agent on Windows costs 112 seconds on WSL2's native Linux disk, 507 seconds in Git Bash, and 940 seconds when the repo sits under /mnt/c—compared with 67 seconds on bare-metal Linux. Here is why the gap is so wide and how to set up WSL2 cleanly."
key_takeaways:
  - "In SemiAnalysis's replay of 112 recorded coding-agent sessions (5,597 commands) on one dual-boot laptop, bare-metal Linux finished in 67 s and WSL2 on its own Linux disk finished in 112 s (1.67× Linux)."
  - "Git Bash took 507 s (7.6× Linux) and WSL2 pointing at a repository under /mnt/c took 940 s (14.0× Linux)—8.4× slower than keeping the same repository inside WSL2's ext4 virtual disk."
  - "The runs kept Windows 11 Defender enabled, excluded agents' find and disk-wide scans, and showed no difference across Windows power profiles."
  - "Microsoft's WSL 2 docs, Anthropic's Claude Code WSL guide, and OpenAI's Codex CLI WSL guide all give the same rule: run the agent inside WSL 2 and store repositories under /home/<user>/..., never under /mnt/c/."
article_toc:
  - id: "wsl2-performance-vs-native-linux-the-5597-command-replay"
    label: "WSL2 vs Native Linux Replay"
  - id: "wsl2-filesystem-performance-why-mntc-is-slower-than-git-bash"
    label: "Why /mnt/c Is Slower"
  - id: "wsl2-performance-optimization-moving-repos-off-mntc"
    label: "Move Repos Off /mnt/c"
  - id: "claude-code-agent-on-windows-and-codex-cli-in-wsl2"
    label: "Claude Code & Codex in WSL2"
  - id: "native-windows-coding-agent-speed-dev-drive-and-git-bash-mitigations"
    label: "Native Windows Fallbacks"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/windows-11-telemetry-coding-agents/"
    title: "Windows 11 Telemetry Flags Your Coding Agents"
    description: "What Windows diagnostic data records about Codex, Claude Code, Copilot, and Cursor, and how to turn it off."
  - url: "/tutorials/claude-code-auto-compact-window/"
    title: "Claude Code Auto Compact Window: 400K Default and Settings"
    description: "How Claude Code manages long-session context windows once your local shell loop is fast."
  - url: "/tutorials/agent-framework-harness-runtime-production/"
    title: "The Agent Framework Is Not the Runtime"
    description: "Why the execution harness and host runtime shape real-world agent reliability and speed."
---
Running a **coding agent on Windows** can feel sluggish even when the underlying model streams fast, because agent loops execute dozens of local shell commands—`git`, test runners, linters, search tools, and file edits—between every model turn. SemiAnalysis quantified that host overhead by replaying 112 recorded coding-agent sessions containing 5,597 commands on a single laptop dual-booted into Linux and Windows 11. Bare-metal Linux finished in **67 seconds**, WSL2 with the repository on WSL's own Linux disk finished in **112 seconds**, Git Bash took **507 seconds**, and WSL2 running against a repository stored under `/mnt/c` took **940 seconds**.

The practical takeaway for Windows developers is direct: install your CLI coding agent inside WSL2 and keep every repository inside the Linux filesystem (such as `~/code`), leaving Windows NTFS paths out of the inner tool loop. Storing a repository on `/mnt/c` while running commands from WSL2 creates the worst possible combination—8.4× slower than WSL2's native disk and nearly twice as slow as Git Bash.

## WSL2 performance vs native Linux: the 5,597-command replay

WSL2 with the repository on its own Linux disk trails bare-metal Linux by 45 seconds across 5,597 commands (**112 s vs. 67 s**, or **1.67×**), making it the only Windows 11 configuration in SemiAnalysis's test that stays close to native Linux speed. Git Bash needed **507 s** (**7.6×** Linux), and WSL2 reading `/mnt/c` needed **940 s** (**14.0×** Linux).

<img src="/images/coding-agent-on-windows/semianalysis-benchmark.jpg" alt="SemiAnalysis benchmark chart showing total replay time for 112 recorded coding-agent sessions and 5,597 commands: Linux 67 s, WSL2 repo on WSL disk 112 s, Git Bash 507 s, WSL2 repo on /mnt/c 940 s" width="1024" height="1024" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*SemiAnalysis's original replay chart across four environments on one dual-boot Linux and Windows 11 laptop. Windows runs kept Microsoft Defender enabled and excluded agents' `find` and disk-wide scans. Figure: SemiAnalysis (December 23, 2026).*

| Environment | Repository location | Total replay time (5,597 commands) | Relative to Linux | Relative to WSL2 native disk |
|---|---|---:|---:|---:|
| Bare-metal Linux | Local ext4 (`/home/...`) | 67 s | 1.00× | 0.60× |
| WSL2 (native disk) | WSL ext4 VHDX (`~/...`) | 112 s | 1.67× | 1.00× |
| Git Bash on Windows | Windows NTFS (`C:\...`) | 507 s | 7.57× | 4.53× |
| WSL2 on `/mnt/c` | Windows NTFS via `/mnt/c/...` | 940 s | 14.03× | 8.39× |

Several test conditions define what these numbers do and do not measure:

- **Local tool time only, not API wait time:** Replaying recorded commands isolates OS process creation and filesystem latency. Total wall-clock session time still includes model inference latency, so the percentage speedup a developer feels depends on how command-heavy the task is.
- **Microsoft Defender stayed enabled:** The chart footer specifies `"Defender on"`, matching default Windows 11 security posture. SemiAnalysis did not publish a separate Defender-off ablation, so the Git Bash and `/mnt/c` totals combine OS translation overhead with antivirus scanning.
- **Broad disk scans were excluded:** The footer also notes `"Excludes the agents' find / disk-wide scans."` Workloads that trigger recursive directory walks across large repositories stress filesystem metadata even harder than the excluded subset.
- **Power profiles changed nothing:** SemiAnalysis reported that switching Windows power profiles made no difference to the timing—confirming the bottleneck sits in process and filesystem paths rather than CPU boost policy.
- **One dual-boot laptop:** Hardware specs, Linux distribution, and exact WSL build were not disclosed in the post, so exact multipliers will vary across CPUs and NVMe drives even when the ordering holds.

Those host delays compound directly with the execution-harness and cost dynamics covered in our [agent harness runtime guide](/tutorials/agent-framework-harness-runtime-production/) and [coding agents FinOps cost breakdown](/tutorials/coding-agents-finops-cost-per-successful-task/): slower local tool feedback lengthens every edit-test iteration and keeps developer machines tied up longer per completed task.

<p><strong>API routing alongside local speed.</strong> Shaving minutes off local shell loops removes the host bottleneck, while model inference still dominates multi-step coding runs. If your team switches between frontier coding models across tools and prefers one billing account, a shared gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=coding-agent-on-windows" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> is an option.</p>

## WSL2 filesystem performance: why /mnt/c is slower than Git Bash

WSL2 on `/mnt/c` runs slower than Git Bash (**940 s vs. 507 s**) because every Linux filesystem syscall has to cross the Hyper-V virtual machine boundary through WSL's DrvFs / 9P file server bridge before hitting Windows NTFS and Microsoft Defender real-time scanning. Keeping the repository on WSL2's own ext4 virtual hard disk (VHDX) avoids that cross-OS bridge completely and cuts replay time from 940 s down to 112 s.

<img src="/images/coding-agent-on-windows/windows-io-paths.png" alt="Architecture diagram comparing process and filesystem I/O paths for Bare-metal Linux (67 s), WSL2 native disk (112 s), Git Bash (507 s), and WSL2 on /mnt/c (940 s)" width="1600" height="960" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Process and filesystem paths across the four tested setups. Architecture based on Microsoft WSL 2 and Git for Windows documentation; timings from SemiAnalysis (December 23, 2026).*

Three architectural mechanisms explain the full spread from 67 s to 940 s:

1. **WSL2 native disk stays inside the Linux kernel (112 s):** WSL 2 runs a full Microsoft-built Linux kernel inside a lightweight managed VM with an ext4 filesystem stored on a virtual hard disk. Process creation uses native Linux `fork()`/`exec()`, and metadata-heavy commands such as `git status`, `pytest`, or `rg` read local ext4 structures directly without crossing back to Windows. The remaining gap against bare-metal Linux (112 s vs. 67 s) reflects lightweight VM virtualization overhead.
2. **Git Bash pays Windows process creation, MSYS2 emulation, and Defender scanning (507 s):** Git Bash ships with Git for Windows and runs Bash and GNU utilities atop MSYS2, a Cygwin-derived POSIX compatibility layer. Windows has no native POSIX `fork()`, so shell pipelines and subshells pay Windows `CreateProcess` overhead plus MSYS2 path and POSIX emulation on every spawn, while NTFS handles thousands of small metadata reads under Microsoft Defender's real-time scan hook.
3. **WSL2 on `/mnt/c` combines Linux tools with cross-OS 9P overhead (940 s):** Microsoft's own [Comparing WSL Versions](https://learn.microsoft.com/en-us/windows/wsl/compare-versions) table marks WSL 2 with a red cross for **"Performance across OS file systems."** When a coding agent inside WSL2 touches `/mnt/c/Users/...`, every `stat()`, `open()`, and `readdir()` serializes across the VM boundary into Windows NTFS and triggers Defender checks. Coding agents are small-file metadata workloads—5,597 short commands across 112 sessions multiply that per-syscall tax into nearly 16 minutes of waiting.

Cross-OS paths also introduce subtle bugs beyond raw speed. Microsoft's [Working across Windows and Linux file systems](https://learn.microsoft.com/en-us/windows/wsl/filesystems) documentation highlights case-sensitivity mismatches between Windows NTFS (case-insensitive by default) and Linux ext4 (case-sensitive), while Anthropic's WSL documentation notes that accessing WSL repositories from Windows through the network filesystem bridge breaks file watching as well as slowing I/O.

## WSL2 performance optimization: moving repos off /mnt/c

To capture the 8.4× WSL2 speedup, confirm your distribution runs on WSL version 2, clone or move repositories under your Linux home directory (`~/code/...`), and launch editors and agents from inside that Linux shell rather than opening `/mnt/c/...`.

Start in an elevated Windows PowerShell window to verify WSL version 2:

```powershell
# Install WSL 2 with Ubuntu if not yet installed
wsl --install

# Confirm your distro is VERSION 2 (not 1)
wsl --list --verbose

# Convert a legacy WSL 1 distro to WSL 2 if needed
wsl --set-version Ubuntu 2
```

Inside your WSL 2 terminal, verify you are on the Linux filesystem and clone fresh instead of working in `/mnt/c`:

```bash
# Confirm active WSL distro and Linux home path
echo "$WSL_DISTRO_NAME"
pwd

# Keep repositories on WSL's native ext4 disk
mkdir -p ~/code && cd ~/code
git clone https://github.com/<org>/<repo>.git
cd <repo>

# Launch VS Code connected via Remote - WSL (not Windows NTFS)
code .
```

If you need to inspect generated files or artifacts from Windows Explorer, run `explorer.exe .` from the WSL terminal or open `\\wsl$\<Distro>\home\<user>` in Explorer—keeping git, build tools, and the coding agent itself inside Linux.

For heavy parallel builds or multi-agent test suites, Microsoft's [WSL advanced settings guide](https://learn.microsoft.com/en-us/windows/wsl/wsl-config) separates global VM tuning (`%UserProfile%\.wslconfig` on Windows, covering memory and CPU allocation) from per-distribution settings (`/etc/wsl.conf` inside Linux, covering DrvFs automounts, interop, and systemd). After editing either file, apply changes with a clean VM restart:

```powershell
wsl --shutdown
```

Microsoft notes that WSL also takes roughly eight seconds after closing all shells to shut down automatically; `wsl --shutdown` forces an immediate reload. If you are auditing your Windows 11 developer environment alongside WSL2, check our guide to [Windows 11 telemetry tracking of coding agents](/tutorials/windows-11-telemetry-coding-agents/) to verify what diagnostic data is sent when optional telemetry is on.

## Claude Code agent on Windows and Codex CLI in WSL2

Both Anthropic's **Claude Code agent on Windows** and OpenAI's Codex CLI explicitly endorse WSL 2 over WSL 1 and warn against storing active repositories under `/mnt/c`. Running the CLI binary inside the Linux distribution keeps the agent process, git, search tools, and sandbox on the same ext4 disk.

| Coding agent | WSL version requirement | Install / launch inside WSL 2 | Key official caveat |
|---|---|---|---|
| **Claude Code CLI** | WSL 2 recommended for Linux workflows | `curl -fsSL https://claude.ai/install.sh \| bash` | Avoids Windows Git Bash/MSYS2 wrapper overhead when working on Linux toolchains |
| **Claude Code Desktop (WSL mode)** | WSL 2 required (WSL 1 unsupported) | Select a WSL 2 distro under the environment selector and pick `/home/<user>/...` | Cross-OS access from Windows is slow and breaks file watching; Desktop plugins are unavailable in WSL sessions |
| **OpenAI Codex CLI** | WSL 2 required since v0.115 (WSL 1 dropped after v0.114) | `curl -fsSL https://chatgpt.com/codex/install.sh \| sh` then `codex` | Linux sandbox moved to `bubblewrap` in v0.115; OpenAI warns `/mnt/c/...` is slower and causes symlink/permission issues |

Once Claude Code is running inside WSL 2 with fast local shell execution, long coding loops shift their bottleneck back to token management and tool-call structure—covered in our deep dives on [Claude Code's auto-compact window](/tutorials/claude-code-auto-compact-window/) and [Claude Code Code Mode tool-calling speed](/tutorials/claude-code-code-mode/). For developers comparing terminal harnesses across vendors, our [Copilot CLI benchmark breakdown](/tutorials/copilot-cli-benchmarks/) tracks how another CLI coding harness fares on model routing and BYOK limits.

## Native Windows coding agent speed: Dev Drive and Git Bash mitigations

When corporate device policy blocks Hyper-V or WSL 2—or your project compiles strictly against Windows-only SDKs—you can reduce native Windows friction by placing repositories on a Windows 11 **Dev Drive** with Defender Performance Mode enabled and turning on Git for Windows's filesystem cache. Neither step eliminates MSYS2's POSIX process-spawning tax, so expect native Windows to stay noticeably slower than WSL 2's native disk.

Two official mitigations are worth applying when staying on native Windows 11:

1. **Move repositories onto a Windows 11 Dev Drive with Defender Performance Mode:** Microsoft's [Dev Drive Defender Performance Mode documentation](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint-antivirus-performance-mode) notes that Performance Mode reduces Microsoft Defender Antivirus real-time scan overhead on designated ReFS Dev Drive volumes while leaving standard real-time protection intact on OS and NTFS volumes. Because SemiAnalysis ran Windows tests with Defender on, reducing synchronous scan latency directly targets one of the contributors to Git Bash's 507 s total.
2. **Enable Git for Windows's filesystem cache:** Git for Windows's official performance diagnostics guide recommends enabling `fscache` so repeated `git status` and diff calls do not re-query Windows NTFS metadata from scratch on every turn:

```bash
git config --global core.fscache true
```

If your Windows machine allows WSL 2, moving a repository from `/mnt/c` into `~/code` inside WSL 2 cuts the 5,597-command replay from **940 seconds down to 112 seconds**—nearly 14 minutes less local tool overhead on the same laptop without changing your model, prompt, or hardware. You can browse more runtime benchmarks and setup guides in the [AI coding agents archive](/tutorials/category/ai-coding-agents/).

## References

1. SemiAnalysis (`@SemiAnalysis_`). [Running coding agents on Windows? Use WSL2 and keep the repo on WSL's own disk](https://x.com/SemiAnalysis_/status/2135561226306392081) (112 recorded coding-agent sessions, 5,597 commands replay chart). X post, December 23, 2026.
2. Microsoft Learn. [Comparing WSL Versions](https://learn.microsoft.com/en-us/windows/wsl/compare-versions) (WSL 2 managed VM architecture and cross-OS filesystem performance matrix).
3. Microsoft Learn. [Working across Windows and Linux file systems](https://learn.microsoft.com/en-us/windows/wsl/filesystems) (`/home` vs. `/mnt/c` guidance and case sensitivity).
4. Anthropic — Claude Code Docs. [Claude Code Desktop in WSL](https://code.claude.com/docs/en/desktop-wsl) (WSL 2 requirements and cross-OS file-watching caveats).
5. OpenAI — ChatGPT Learn. [Run and troubleshoot Codex in Windows Subsystem for Linux](https://learn.chatgpt.com/codex/wsl) (WSL 2 / `bubblewrap` sandbox since v0.115 and `~/code` storage recommendation).

