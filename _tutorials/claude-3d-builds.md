---
layout: article-sky
article_variant: research-review
lang: en
title: "Claude 3D Builds: BenchCAD 2.1 Benchmarks, STEP Limits & CAD Comparison"
seo_title: "Claude 3D Builds: Benchmarks, Setup, STEP Limits & CAD Guide"
description: "Claude 3D Builds BenchCAD 2.1 scores (Opus 5.6 91.4%, Sonnet 5.6 82.0%), Pro/Max/Ultra setup, STEP deleted-part limits, stress-test gaps, and CAD tradeoffs."
keywords: "claude 3d builds, claude 3d builds artifact, claude 3d modeling, claude 3d design, claude 3d modeling blender"
tags: [anthropic, claude, 3d-modeling, cad, 3d-printing, benchmarks]
categories: [ai-coding-agents]
permalink: /tutorials/claude-3d-builds/
thumbnail: "/images/claude-3d-builds/cover.jpg"
og_image: "/images/claude-3d-builds/cover.jpg"
date: 2026-12-22
last_modified_at: 2026-12-22
author_name: "AgentsPulse Editorial Team"
cover_alt: "Architecture diagram of Claude 3D Builds showing prompt and CAD file imports up to 400 MB STEP flowing into Cloud Code Execution on Pro, Max, and Ultra plans across Editor, Try it, single-part Stress Test, and Build it views, then out to 3MF, STL, and STEP export gates"
cover_width: 1600
cover_height: 1000
zoomable_images: true
review_eyebrow: "Benchmarks, workflow & CAD audit"
research_scope: "Anthropic Claude 3D Builds launch post and Changelog (Dec 21, 2026), Claude Help Center article 19151300, Claude Opus 5.6 and Sonnet 5.6 release post, and BenchCAD 2.1 Core leaderboard (100 held-out cases)"
scope_note: "Technical evaluation of Claude 3D Builds beta: BenchCAD 2.1 programmatic CAD scores separated by harness scope, Pro/Max/Ultra setup and 3MF slicing workflow, STL/3MF/STEP export and privacy constraints, single-part stress-test boundaries, and tool selection against OpenSCAD/CadQuery, Blender MCP, and parametric CAD."
dek: "Anthropic shipped Claude 3D Builds in beta alongside Claude Opus 5.6 and Sonnet 5.6, moving programmatic 3D modeling into a native chat artifact backed by cloud code execution. BenchCAD 2.1 data shows why the 5.6 release made the feature viable—Opus 5.6 jumps +40.5 points over Opus 5.5 on the standard harness—while Anthropic's Help Center documents concrete engineering boundaries around featureless STEP exports, deleted-part residue, and single-part stress tests."
key_takeaways:
  - "On BenchCAD 2.1 Core (100 held-out programmatic CAD cases, deterministic evaluation), Claude Opus 5.6 reaches 0.895 (≈$10/case) on the standard 2.1 harness versus 0.490 ($8.1/case) for Opus 5.5, and 91.4% with tools; Sonnet 5.6 jumps from 0.645 to 82.0% when paired with tools."
  - "Claude 3D Builds requires an individual Pro, Max, or Ultra plan (Free accounts receive Sonnet 5.6 without 3D Builds), Cloud code execution and file creation enabled in Settings > Capabilities, and iOS or Safari 26.2+ on Apple devices."
  - "STEP exports carry shapes without parametric feature history, exclude scanned or sculpted meshes, and can retain residual data from deleted parts—Anthropic advises exporting STL or 3MF whenever removed geometry is confidential."
  - "Built-in stress tests evaluate one part at a time without modeling joints, tipping, sudden impacts, or full print infill, and view-only share links still let recipients with 3D Builds duplicate and export their own copy."
article_toc:
  - id: "claude-3d-builds-benchcad-benchmarks"
    label: "BenchCAD 2.1 Benchmarks"
  - id: "claude-3d-builds-setup-requirements"
    label: "Setup, Plans & 3MF Workflow"
  - id: "claude-3d-builds-export-limits"
    label: "STL, 3MF & STEP Limits"
  - id: "claude-3d-builds-vs-openscad-blender-cad"
    label: "vs OpenSCAD, Blender & CAD"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/claude-opus-5-6/"
    title: "Claude Opus 5.6: How to Tell If Claude Code Is Routing You to It"
    description: "Model rollout and routing checks for the Opus 5.6 release powering Claude 3D Builds."
  - url: "/tutorials/claude-code-pcb-design/"
    title: "Claude Code PCB Design: How an Agent Built a Working Analog Synth"
    description: "A hands-on hardware workflow showing how Claude agents iterate on physical engineering constraints."
  - url: "/tutorials/claude-artifacts-desktop-apps/"
    title: "Claude Artifacts as Desktop Apps: Install, Permissions and Limits"
    description: "Permissions, sharing boundaries, and runtime constraints across Anthropic's broader artifact platform."
---
Anthropic launched **Claude 3D Builds** in beta alongside [Claude Opus 5.6](/tutorials/claude-opus-5-6/) and Claude Sonnet 5.6, adding a dedicated artifact for generating, stress-testing, and exporting physical 3D parts directly inside Claude's web, desktop, and mobile apps. Unlike text-to-mesh generators that output opaque triangle soups, the Claude 3D Builds artifact runs inside Anthropic's cloud code-execution sandbox to produce editable multi-part assemblies, interactive physics views, and downloadable `3MF`, `STL`, and `STEP` files.

That shift puts Claude directly into the prototyping loop for enclosures, brackets, fixtures, and hobbyist prints—building on Anthropic's interactive artifacts alongside [Claude Whiteboards](/tutorials/claude-whiteboards/) and [installable Claude Artifacts](/tutorials/claude-artifacts-desktop-apps/). Beneath the three-step launch demo sit concrete engineering tradeoffs: Opus 5.6 jumps +40.5 percentage points over Opus 5.5 on BenchCAD 2.1, yet exported STEP files strip parametric feature history and can keep residual data from deleted parts, built-in stress tests ignore multi-part joints and impact loads, and view-only share links still let other 3D Builds users duplicate and export a copy.

## Claude 3D Builds BenchCAD 2.1 benchmarks: Opus 5.6 vs Sonnet 5.6 and Opus 5.5 {#claude-3d-builds-benchcad-benchmarks}

On BenchCAD 2.1 Core's 100 held-out programmatic CAD tasks, Claude Opus 5.6 scores **0.895** on the standard 2.1 harness (+40.5 percentage points over Opus 5.5's 0.490) and **91.4%** with tools, while Sonnet 5.6 rises from **0.645** to **82.0%** when equipped with tools.

[BenchCAD 2.1](https://benchcad.com/) measures code-based 3D modeling and hardware engineering across six task families: building single parts from dimensioned engineering drawings, assembling parts from 3D files plus assembly drawings, combining fabricated and off-the-shelf parts, reverse-engineering parts and assemblies from four rendered views, and reconstructing circuit wiring graphs from six board renders. Each output is checked deterministically against reference geometry with no LLM judge. Because BenchCAD publishes two separate leaderboards—the **Standard 2.1 harness** (fixed harness, no custom tools) and **With-Tools / Agent harnesses**—scores must be read inside their own column.

<img src="/images/claude-3d-builds/benchcad-2-1-comparison.png" alt="Two-panel horizontal bar chart comparing BenchCAD 2.1 Core scores across 100 held-out tasks: Standard 2.1 harness on the left (Opus 5.6 max 89.5%, Fable 5.2 max 75.4%, Opus 5.6 low 72.6%, Sonnet 5.6 max 64.5%, Opus 5.5 max 49.0%, Sonnet 5.5 max 46.8%) and With-Tools harness on the right (Opus 5.6 91.4%, OpenAI internal 87.5%, Fable 5.2 83.0%, GPT-6.2 Astra 82.5%, Sonnet 5.6 82.0%, Opus 5.5 65.0%)" width="1600" height="920" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*BenchCAD 2.1 Core scores separated by harness scope. Standard 2.1 harness runs for Claude models are credited to Anthropic on benchcad.com; with-tools scores for Opus 5.6 and Sonnet 5.6 come from Anthropic's December 21, 2026 release post. Diagram: AgentsPulse, based on Anthropic and BenchCAD data.*

| Model | Standard 2.1 Harness Score | Standard Est. Cost / Case | With-Tools / Agent Harness Score | With-Tools Cost / Case | Source & Scope |
|---|---|---|---|---|---|
| **Claude Opus 5.6** | **0.895** (`max`) | ≈$10 (est.) | **91.4%** (highest effort) | Not disclosed | Anthropic release & benchcad.com (credit: Anthropic) |
| **Claude Sonnet 5.6** | **0.645** (`max`) | ≈$5 (est.) | **82.0%** (highest effort) | Not disclosed | Anthropic release & benchcad.com (credit: Anthropic) |
| **Claude Fable 5.2** | **0.754** (`max`) | ≈$23 (est.) | **83.0%** (max setting) | ≈$50.90 | benchcad.com (credit: Anthropic) |
| **OpenAI internal model** | — | — | **87.5%** (setting 4) | ≈$37.80 | benchcad.com (unreleased; read from system card chart) |
| **GPT-6.2 Astra** | — | — | **82.5%** (`max`) | $5.43 | benchcad.com Pareto frontier |
| **GPT-6.2 Sol** | — | — | **73.1%** (`max`) | $1.60 | benchcad.com Pareto frontier |
| **Claude Opus 5.5** | **0.490 ±0.013** (`max`) | $8.10 | **65.0%** (max setting) | $19.95 | benchcad.com (credit: Anthropic) |
| **Claude Sonnet 5.5** | **0.468 ±0.014** (`max`) | $6.10 | **61.0%** (max setting) | $15.65 | benchcad.com (credit: Anthropic) |

*Note: All BenchCAD 2.1 Core runs cover 100 held-out cases. Do not compare Standard 2.1 harness numbers directly against With-Tools harness numbers. Claude scores on benchcad.com are lab-submitted (`credit to Anthropic`); independent third-party reruns of Opus 5.6 and Sonnet 5.6 have not yet been published.*

Two architectural signals jump out of that table. First, Claude 3D Builds exists because the 5.5 generation failed roughly half of standard programmatic CAD tasks (`0.490` for Opus 5.5, `0.468` for Sonnet 5.5), whereas Opus 5.6 climbs to `0.895` on the exact same harness—and even [Claude Fable 5.2](/tutorials/claude-fable-5-2/), which Anthropic used to build its winged unicorn gear-toy demo, reached `0.754` at more than twice the estimated cost per case. Second, giving Sonnet 5.6 a tool-execution harness lifts its score by **17.5 percentage points** (`64.5%` to `82.0%`), putting it within half a point of [GPT-6.2 Astra](/tutorials/gpt-6-2-benchmarks/) (`82.5%` at `$5.43/case`). That tool lift explains why Claude 3D Builds refuses to run without cloud code execution enabled: iterative geometry compilation and inspection close most of the gap between a mid-tier model and a frontier one.

### Effort scaling, cost per CAD case, and supporting spatial tests

BenchCAD's effort breakdown shows that **Opus 5.6 at `low` effort scores approximately 0.726 at roughly $1 per case**—beating Opus 5.5 at `max` effort (`0.490` at `$8.10/case`) by 23.6 percentage points for roughly one-eighth the compute spend. Pushing Opus 5.6 from `low` to `medium` (`≈0.748`, `≈$2`), `high` (`≈0.796`, `≈$2`), `xhigh` (`≈0.845`, `≈$4`), and `max` (`0.895`, `≈$10`) delivers diminishing returns per dollar, echoing the effort-tier cost curve we previously analyzed in [Claude Opus 5.5 pricing](/tutorials/claude-opus-5-5-pricing/). Sonnet 5.6 scales similarly on the standard harness, moving from `≈0.490` (`low`, `≈$1`) to `≈0.623` (`high`, `≈$2`) and `0.645` (`max`, `≈$5`).

Anthropic's December 21 release post adds three supporting spatial checks alongside BenchCAD:

- **RoboDojo Sim (robotics simulation, Anthropic's own runs):** Opus 5.6 scored **82.2%** and Sonnet 5.6 **59.6%**, compared with **75.5%** for GPT-6.3 Astra and **44.2%** for Gemini 4 Neon (methodology differences are noted in the system card).
- **Motor-doubling PCB engineering test (5 runs, simulated only):** Asked to design a circuit board that doubles as an electric motor and adapt to mid-stream specification changes, Opus 5.6 passed all automated design checks in **3 of 5 attempts** (missing one check in the other two), whereas Opus 5.5 missed critical connections and passed **0 of 5**—relevant context for teams already experimenting with [Claude Code PCB design](/tutorials/claude-code-pcb-design/). None of the test boards were physically fabricated.
- **Spatial computer use and Blender GUI (mouse and keyboard only):** Without a guide image, Opus 5.6 solved a jigsaw puzzle in **5 of 5 runs** (13–17 minutes per run) while Opus 5.5 finished **0 of 5**; Anthropic also demonstrated Opus 5.6 animating a dawn-to-night Golden Gate Bridge scene inside Blender using only pointer and keyboard controls without coding tools.

## Claude 3D Builds setup, plans, and 3MF printing workflow {#claude-3d-builds-setup-requirements}

To use Claude 3D Builds, you need an **individual Pro, Max, or Ultra plan**, **Cloud code execution and file creation** (`Create and edit files`) switched on in `Settings > Capabilities`, and **iOS or Safari 26.2 or later** if running on iPhone, iPad, or Safari.

Although Anthropic made Claude Sonnet 5.6 the default model on the claude.ai Free plan on December 21, 2026, both the [Claude Help Center](https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds) and Anthropic's product changelog (`Account type: Individual`) restrict the 3D Builds beta to individual paid tiers: **Pro, Max, and Ultra**. Team and Enterprise workspaces are not listed in the current beta rollout. Anthropic notes that the artifact performs best on the web or in Claude Desktop; mobile apps on iOS and Android are supported, though large assemblies can lag or fail to open on phones.

### Enabling the Claude 3D Builds artifact and writing a clean first prompt

1. Open [Settings > Capabilities](https://claude.ai/settings/capabilities) and turn on **Cloud code execution and file creation** (labeled **Create and edit files** in the updated Settings layout). Without this toggle, Claude cannot execute the modeling backend that builds the artifact.
2. Start a build either by asking directly in chat (`"Use 3D Builds to design a headphone hook that clips onto a 25 mm desk. I'll print it in PLA."`) or from the sidebar on web/Desktop by hovering over **Your library** or **Artifacts**, clicking **`+`**, and selecting **3D Builds** (sometimes nested under **More**).
3. Front-load physical constraints in your first message: intended function, exact mating dimensions in millimeters or inches, printer model or hand tools, material (such as PLA, PETG, wood, or cardboard), and optional reference photos, sketches, or existing CAD files. Expect **several minutes** for an initial build and longer for multi-part assemblies.

<img src="/images/claude-3d-builds/claude-3d-builds-led-case-ui.jpg" alt="Official Anthropic three-view screenshot of Claude 3D Builds showing a wall-mounted LED display case in Editor view, an Exploded assembly view pulling housing panels apart, and a single-part Stress Test view reporting 0.886 mm deflection and 3.9 safety factor for PETG with 4 walls and 20% infill" width="1600" height="1377" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*Official Claude 3D Builds interface showing a wall-mounted LED display case built with Opus 5.6 across Editor, Exploded assembly, and single-part Stress Test views—note the permanent footer notice ("Have someone qualified check any design before it's used") and the simplified-simulation warning inside the stress panel. Image: Anthropic.*

### Editing controls, manual-edit sync, and the 3MF print path

Once the artifact renders, Claude exposes six built-in editing tools inside the **Editor** tab so you do not have to re-prompt from scratch for minor dimensional tweaks:

| Artifact Control | Action | Practical Detail |
|---|---|---|
| **Change** | Click or circle a spot on the model and describe an edit | Anchors natural-language feedback to a specific face or sub-part |
| **Parts** | Open the parts list, pick a component, and type an exact dimension | Fastest way to tighten tolerances without rewriting geometry |
| **Edit by hand** | Draw or adjust a shape manually | Can leave `Build it` assembly steps out of date—click **Update** afterward to resync |
| **Measure** | Check point-to-point distances | Verify clearances before exporting to a slicer |
| **Section / Explode** | Slice through the interior or pull sub-parts apart | Check wall thickness, fastener bosses, and internal collisions |
| **Version dropdown (`v3`, etc.)** | Pick an earlier snapshot and click **Restore this version** | Safe rollback when an iterative prompt breaks an assembly |

Every new design opens with **Try it** (an interactive scene with simulated physics) and **Build it** (a parts breakdown, optional assembly steps, and print preparation). For 3D printing, the documented path is:

1. Switch to **Build it**; if the print bed is hidden, open **Parts** and click **View bed**.
2. Select your printer profile.
3. Click **Download 3MF**.
4. Open the `.3mf` file in your slicer (such as Bambu Studio, OrcaSlicer, or PrusaSlicer).
5. Inspect orientation, wall count, infill, and **enable supports manually** where overhangs require them—3D Builds does not replace final slicer verification.

For non-3D-printed projects (woodworking, cardboard, foam), Claude can instead output shopping lists, cut steps, and printable templates inside the same workflow.

**Usage quota note:** Anthropic explicitly states that 3D Builds counts toward plan usage limits and consumes more capacity per design than a typical chat. Eligible Pro, Max, and Ultra accounts created before December 21 at 10 a.m. PT automatically receive up to **2x usage limits** from December 21, 2026 through January 3, 2027 at 4 p.m. PT (plus one banked usage reset usable by December 24 at 11:59 p.m. PT), which makes the launch window the cheapest period to iterate on multi-part builds under a fixed subscription.

## Claude 3D Builds STL, 3MF, and STEP export limits and privacy risks {#claude-3d-builds-export-limits}

Claude 3D Builds exports **STL** (geometry only), **3MF** (colors and print settings), and **STEP** (CAD shapes without feature history and excluding scans or sculpted meshes), while Anthropic warns that STEP exports can retain data from deleted parts and view-only share links can still be duplicated and exported.

In a production hardware pipeline, the export format, import ceiling, sharing permission model, and simulation scope documented in Anthropic's Help Center determine whether a file can safely enter a commercial CAD workflow or be shared outside your team.

### STEP import and export boundaries (400 MB cap and deleted-part residue)

To bring existing geometry into a Claude 3D design session, drag a `STEP`, `STL`, `3MF`, or `OBJ` file onto an open artifact, or attach any of those formats—plus `DXF` or `SVG`—in chat and prompt `"Open this in a 3D Builds artifact."` Two hard boundaries apply immediately:

- **400 MB STEP ceiling and no native CAD formats:** Imported `STEP` files can be up to **400 MB**, though Anthropic notes large files run slowly. Proprietary native files (such as `.sldprt`, `.f3d`, or `.skp`) cannot be opened directly; export a neutral `STEP` file from your CAD program first.
- **No parametric feature tree on export:** Exporting via **Share > Export > STEP** produces solid boundary geometry that opens in Fusion, SolidWorks, FreeCAD, or Onshape, without sketches, constraints, or feature history. Any mesh-based model—such as 3D scans or sculpted figures—cannot be exported as `STEP` at all and must leave as `STL` or `3MF`.

| Format | Import Supported | Export Supported | Key Engineering & Privacy Constraints |
|---|---|---|---|
| **3MF** | Drag or chat | Yes (`Download 3MF` or `Export`) | Carries colors and print settings for modern slicers; safe alternative when deleted parts are confidential |
| **STL** | Drag or chat | Yes (`Export`) | Universal triangle mesh (shape only, no color or print metadata); safe alternative when deleted parts are confidential |
| **STEP** | Drag or chat (up to **400 MB**) | Yes (`Export`, solids only) | Shapes only (no feature history); **cannot export meshes/scans/sculpts**; **can retain residual data from deleted parts** |
| **OBJ** | Drag or chat | No | Import-only reference mesh |
| **DXF / SVG** | Chat attachment only | No | 2D profile/blueprint input; attach in chat and ask Claude to open in a 3D Builds artifact |

Two confidentiality traps deserve explicit attention before using Claude 3D Builds on client or proprietary hardware:

1. **Deleted-part leakage in STEP exports:** Under Current Limitations, Anthropic's Help Center states directly: *"A STEP export can keep a little data from a part you deleted. If that part is confidential, share an STL or 3MF file instead."* If you iterate on a proprietary mating component inside a session, delete it, and hand a `STEP` file to a vendor, residual geometry or metadata from the removed part may still travel inside the file.
2. **View-only share links are not export-proof:** Clicking **Share** blocks direct file export for viewers on a view-only or public link, yet Anthropic notes that any viewer who has access to 3D Builds *"may be able to duplicate it, then change or export their copy."* Treat public or view-only 3D Builds links as redistributable designs rather than protected IP previews.

### Stress test simulation limits and policy blocks

Inside the artifact, **Try it** gives every new design an interactive physics sandbox, and asking Claude in chat adds a **Stress test** tab estimating where a part might bend or break under a load. In Anthropic's official LED display case screenshot above, the stress panel displays concrete readouts (`Deflection 0.886 mm` against a `1 mm` limit, `Safety factor 3.9` against `3.0` required, `Peak 25.8% of strength`, modeled as `PETG, 4 walls, 20% infill, laying flat`), alongside `Add force` and `Add clamp` controls.

Those numbers serve as early geometry sanity checks, while certified structural validation still requires full finite-element analysis (FEA) and physical testing. Anthropic's Help Center lists four structural blind spots right beside the feature:

- **Single-part scope only:** Stress tests evaluate **one part at a time** and ignore multi-part **joints**, fasteners, snap-fits, and adhesives.
- **No dynamic or stability modeling:** Simulations do not account for **tipping** or **sudden impacts**.
- **Incomplete print-infill fidelity:** Estimates may not fully capture a 3D print's internal **infill** geometry or anisotropic layer-adhesion weakness along the Z-axis.
- **Explicit error disclaimer:** Both the Help Center and the in-app panel warn that *"a design that passes can still fail"* and *"This simulation is simplified and can be wrong,"* advising qualified human review for any load-bearing or safety-critical part.

Three additional product boundaries govern day-to-day use: Claude is designed to **decline weapons and weapon parts** (explicitly including replicas, props, and scale models) as well as **copyrighted characters**; large assemblies can slow down or fail to open on mobile devices; and while you can chat in other languages, all **artifact buttons and menus are currently English-only**.

## Claude 3D Builds vs OpenSCAD, Blender MCP, and parametric CAD {#claude-3d-builds-vs-openscad-blender-cad}

Use **Claude 3D Builds** for zero-setup functional prototypes and one-off 3MF prints; switch to **OpenSCAD or CadQuery/build123d scripts** for Git-versioned parametric parts, **Blender MCP** for organic or rendered scenes, and **Fusion, Onshape, or SolidWorks** when downstream teams require native feature trees or real FEA.

Before December 21, 2026, Claude 3D modeling relied on prompting Claude to write OpenSCAD, Python (`CadQuery`, `build123d`, `trimesh`), Three.js, or Blender Python scripts—often paired with local MCP servers or multi-pass render loops—which we have also tracked in broader agentic 3D workflows such as [SceneDesigner3D](/tutorials/3d-scene-editing-scenedesigner3d/). Claude 3D Builds compresses the preview, measurement, sectioning, physics check, and `3MF`/`STEP` export into a single browser tab, trading local script control and full parametric history for speed.

| Workflow | Setup & Cost Basis | Editable Parametric Source | Export & Slicer Path | Best Fit |
|---|---|---|---|---|
| **Claude 3D Builds (Beta)** | Zero local install; Individual Pro, Max, or Ultra plan (higher quota burn than chat) | In-artifact `Parts` edits & chat versions; **no feature history in exported STEP** | Native `3MF` (bed + printer), `STL`, `STEP` (solids only) | Fast enclosures, mounts, brackets, woodworking cut lists, and non-CAD users prototyping to print |
| **Claude + OpenSCAD / CadQuery / build123d** | Local install or API (`Opus 5.6` $4/$20 per M tokens; `Sonnet 5.6` $2/$10) | Full text source code in Git; deterministic variables & diffable PRs | Script-exported `STL`, `3MF`, `STEP` via local CLI/slicer | Repeatable hardware libraries, parameterized enclosures, and teams needing code review and clean IP hygiene |
| **Claude + Blender (MCP or Python)** | Local Blender install + MCP server or script runner | `.blend` scene graph, modifiers, shaders, and animation timelines | `GLB`, `OBJ`, `FBX`, `STL`, rendered stills/video | Stylized props, multi-pass beveled visuals, architectural renders, and animations (where Opus 5.6 also showed GUI control) |
| **Traditional Parametric CAD (Fusion, Onshape, SolidWorks)** | Desktop/cloud CAD seat + engineering skill | Full native sketch/constraint/assembly feature tree + certified FEA/CAM | Native CAD + clean `STEP`, `IGES`, `3MF`, CNC toolpaths | Production enclosures, multi-part mechanical joints, load-bearing structures, and vendor manufacturing packages |

In practice, the cleanest boundary is **handoff intent**:

- **Stay in Claude 3D Builds** when you want to go from a caliper measurement, sketch, or house blueprint to a printable `.3mf` or cardboard/wood cut plan in one session—as Anthropic CPO Mike Krieger did for a home-printed ocarina and early testers did with blueprint-to-house models—and you do not need another engineer to edit parametric sketches downstream.
- **Move to CadQuery / OpenSCAD or native CAD** as soon as a part enters revision control, carries confidential deleted sub-assemblies (avoiding the `STEP` residue caveat), depends on multi-part joint strength rather than single-part deflection estimates, or needs to be shared with external teams under strict export restrictions.

You can browse more model benchmarks, runtime audits, and hands-on agent workflows across the [AgentsPulse research index](/).

## References {#references}

1. Anthropic, [*Turn ideas into physical objects with Claude 3D Builds*](https://claude.com/resources/articles/claude-3d-builds) (December 21, 2026).
2. Claude Help Center, [*Get started with Claude 3D Builds*](https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds) (Article 19151300, updated December 21–22, 2026).
3. Anthropic, [*Introducing Claude Opus 5.6 and Claude Sonnet 5.6*](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) (December 21, 2026).
4. BenchCAD, [*BenchCAD 2.1 Core Leaderboard and Benchmark Methodology*](https://benchcad.com/) (100 held-out cases across six hardware engineering tasks, accessed December 22, 2026).
5. Anthropic (`@ClaudeDevs`), [*Claude 3D Builds Beta Announcement (quoting Mike Krieger)*](https://x.com/ClaudeDevs/status/2135106428486791660) (December 21, 2026).

