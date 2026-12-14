---
layout: article-sky
article_variant: research-review
lang: en
title: "RSCode vs VS Code: Which Extensions Work and How Fast Is Startup?"
seo_title: "RSCode vs VS Code: Extension Support and Startup Tests"
description: "RSCode opened a window 0.27 seconds ahead of VS Code in the author's test. Check Open VSX, Bun and remote dependencies before moving your workspace."
keywords: "rscode, vsrustium"
tags: [rust, ai-agents, developer-tools, benchmarks]
categories: [frontier-research]
permalink: /tutorials/rscode/
thumbnail: /images/rscode/cover.jpg
og_image: /images/rscode/cover.jpg
date: 2026-12-14
last_modified_at: 2026-12-14
author_name: "AgentsPulse Editorial Team"
cover_alt: "RSCode with the VS Code source tree and range.ts open in its dark workbench"
cover_width: 1600
cover_height: 1200
zoomable_images: true
review_eyebrow: "Editor comparison"
research_scope: "RSCode 1.150.0.1 release notes, extension host design, December 11 project benchmark and user reports"
scope_note: "Performance figures come from the project's Mac Studio tests. Screenshots by Artur Rok."
dek: "RSCode keeps VS Code’s extension host but leaves out remote services. A local project can be a good trial; a remote workspace needs a different test."
key_takeaways:
  - "Check the exact extension in Open VSX before moving settings."
  - "The first window appeared in 0.83 seconds. The 1.94-second figure measures when CPU activity settled."
  - "A switch to Node changes the extension runtime, not the services the editor provides."
article_toc:
  - {id: compatibility, label: Extension compatibility}
  - {id: startup, label: Startup and memory}
  - {id: migration, label: Migration test}
  - {id: references, label: References}
---

RSCode opened a window 0.27 seconds sooner than VS Code in the project's benchmark. The much bigger gap, 10.63 seconds, came from timing how long CPU activity took to settle. If you spend the first minute waiting for a language server or a remote connection, neither number tells you when you can start work.

## RSCode vs VS Code extension compatibility {#compatibility}

Local extensions can run unchanged in RSCode. Check two limits before switching: your extension may be missing from the default store, Open VSX, or it may rely on a service the port leaves out.

Artur Rok used AI agents across 1,997 sessions to rebuild the VS Code workbench in Rust. The [first release under the RSCode name](https://github.com/rokartur/rscode/releases/tag/v1.150.0.1), formerly VSRustium, targets VS Code 1.150.0. The agents helped write the editor. The port itself omits upstream AI features, Microsoft services, remote access and tunnels.

The [extension host](https://github.com/rokartur/rscode/blob/main/ARCHITECTURE.md) is still VS Code's. Each window runs one host process on Bun by default. If an installed extension fails on activation, launch the same build with `--node` and repeat the action. A change in behavior points to a runtime difference. Switching runtimes won't add a missing remote service.

On [Hacker News](https://news.ycombinator.com/item?id=50872936), DrealForm reported installing their own extension from Open VSX in an Ubuntu 24.04 virtual machine. It spawned a companion app, communicated over local IPC and used file watchers and save hooks. It used no webviews, so the report tells us little about an extension whose main interface is a web panel.

For a coding assistant, test the editor integration separately from the model. A tool that runs in the terminal, such as the one in our [Copilot CLI tests](/tutorials/copilot-cli-benchmarks/), can still be useful even if an inline action is missing.

<p><strong>Keeping the API constant.</strong> If your external assistant supports a configurable endpoint, you can use the same gateway in both trials. One option is <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=rscode" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a>. Disclosure: We may earn a commission through this affiliate link.</p>

## RSCode startup benchmark vs VS Code and Zed {#startup}

RSCode showed the first window fastest in the [project's December 11 benchmark](https://github.com/rokartur/rscode/blob/main/port/results/benchmark.md). Its lead over Zed was 0.24 seconds. The memory ranking depends on which counter you read.

| Median | RSCode | VS Code 1.150.0 | Zed 1.32.0 |
|---|---:|---:|---:|
| First window | 0.83 s | 1.10 s | 1.07 s |
| CPU settled | 1.94 s | 12.57 s | 2.71 s |
| Footprint at 90 s | 176 MiB | 747 MiB | 185 MiB |
| RSS at 90 s | 270 MiB | 1,375 MiB | 143 MiB |

The timer for “CPU settled” stops at the **start** of the first two-second stretch after the window appears in which the process tree uses less than 10% of one core in every half-second sample. An editor can accept keystrokes while indexing keeps that timer running. It can also sit idle waiting for a network response.

At 90 seconds, RSCode's footprint was 9 MiB below Zed's, yet its resident set size (RSS) was 127 MiB higher. Even on the same machine, “uses less memory than Zed” needs a metric. Against VS Code, both counters favored RSCode.

Rok opened the VS Code 1.148.0 source tree (21,627 files) on a 32 GB M1 Max Mac Studio. The test alternated five measured runs per editor after a warm-up. Other jobs were running, and AI features were off in VS Code and Zed. A cold launch with your own extensions is a different workload.

## How to test an RSCode migration on one repository {#migration}

Keep VS Code installed. Pick one repository and a change you made recently, then time the first successful edit in each editor. A familiar file makes it easy to spot a wrong result.

<img src="/images/rscode/workspace.jpg" alt="Light RSCode workbench with range.ts selected in the Explorer and its symbol breadcrumb above the editor" width="1600" height="1200" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Artur Rok's light-theme screenshot shows the file tree and breadcrumbs. To test navigation, follow a symbol into another file and back.*

1. **Check availability.** Record the publisher, extension ID and version of your formatter and language tools. Find the same packages in Open VSX. Mark missing packages separately from installed ones that fail to activate.
2. **Check behavior.** Open the same revision. Jump to a definition, rename a symbol across files and save. Compare the diff with VS Code's. A successful launch won't catch a formatter that silently skipped a save.
3. **Check the environment.** Run your usual test command where the project normally lives. For a remote workspace, opening a local copy only tests the local path. Keep VS Code for the remote step if your connection depends on an omitted service.
4. **Check agent work separately.** Use a clean working copy for each run and the same task, model and permissions. As in a [coding harness comparison](/tutorials/harnessdev-agent-harness-benchmark/), keep the runner fixed. Count only changes that pass the tests when comparing [cost per successful task](/tutorials/coding-agents-finops-cost-per-successful-task/).

If your assistant runs for longer than an editing session, add a restart to the trial. Check whether you can [resume the agent's work](/tutorials/pi-agent-harness-v2-crash-recovery/) and recover the same diff. For a local project, that saved change is a better switching criterion than the time the window first appeared.

## References {#references}

- [Artur Rok, RSCode implementation and scope](https://github.com/rokartur/rscode)
- [RSCode 1.150.0.1 release notes](https://github.com/rokartur/rscode/releases/tag/v1.150.0.1)
- [RSCode architecture: extension host bridge](https://github.com/rokartur/rscode/blob/main/ARCHITECTURE.md)
- [Project benchmark: methodology and raw samples, December 11](https://github.com/rokartur/rscode/blob/main/port/results/benchmark.md)
- [Hacker News: DrealForm's extension trial](https://news.ycombinator.com/item?id=50872936)
