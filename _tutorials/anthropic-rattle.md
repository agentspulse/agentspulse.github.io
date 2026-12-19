---
layout: article-sky
article_variant: research-review
lang: en
title: "Anthropic Rattle Architecture: Trust Boundary, Verified zlib Benchmarks, and Rust Differences"
seo_title: "Anthropic Rattle: Architecture, Threat Model & Benchmarks"
description: "Anthropic Rattle architecture, TCB threat model, zlib and ray-tracer benchmarks, and Rust differences—verified from anthropics/rattle primary docs."
keywords: "anthropic rattle, rattle programming language, anthropic rattle programming language, anthropic rattle syntax, rattle language examples"
tags: [anthropic, formal-verification, systems-programming, benchmarks, ai-agents]
categories: [frontier-research]
permalink: /tutorials/anthropic-rattle/
thumbnail: "/images/anthropic-rattle/cover.jpg"
og_image: "/images/anthropic-rattle/cover.jpg"
date: 2026-12-19
last_modified_at: 2026-12-19
author_name: "AgentsPulse Editorial Team"
cover_alt: "Photorealistic room scene with 5.9 million shapes rendered by Anthropic Rattle's formally verified ray tracer"
cover_width: 1920
cover_height: 1080
zoomable_images: true
review_eyebrow: "Architecture & benchmark review"
research_scope: "anthropics/rattle commit 3237c14 (Dec 17, 2026): README, GUIDE, THREAT_MODEL, THREAT_MODEL_DETAILS, zlib and ray-tracer benchmarks, AnTT and x86-model docs · Vanja Petreski proofloop independent test (Dec 19, 2026)"
scope_note: "Primary-source architecture breakdown of Rattle's MIR-to-x86 verification chain, trusted computing base and AI-audit findings, official zlib and ray-tracer benchmark conditions including small-input reversals, and semantic differences from Rust."
dek: "Anthropic published Rattle on December 17, 2026 as an unmaintained Apache-2.0 research preview that pairs Rust-like systems code with machine-checked proofs down to x86-64 Linux bytes. Reading past the README headlines reveals a verified O3 backend that beats libdeflate at 1,880 MiB/s on warm held-out decompression—alongside an unverified frontend with ~40 known bugs, an AI-authored proof kernel nobody has read line by line, and a 0.21x–0.36x reversal on fresh 4 KiB inputs."
key_takeaways:
  - "Anthropic Rattle splits verification across three layers—rattle/ (self-hosted compiler and MIR logic), antt/ (Cartesian cubical proof assistant), and x86-model/ (x86-64-v3 and Linux 6.18 operational semantics)—proving semantic preservation from MIR to ELF bytes while leaving the source-to-MIR frontend, AnTT kernel/cache, and machine model inside the trusted base."
  - "Anthropic's December 2026 AI audit found zero miscompilations in the verified backend without foreign code, but uncovered ~40 frontend bugs, ~10 foreign-function bugs, over a dozen misleading contract patterns, and ≥5 post-landing wrong answers in the AI-written AnTT kernel."
  - "The viral '10x faster debug builds than Rust' and '<100ms incremental' figures are stated goals in the README with no published compile-time benchmark; bootstrapping the compiler from source takes 4–6 hours on 12 cores and 32 GiB RAM."
  - "On 42 held-out files (warm process, AMD EPYC 9R45 Zen 5), verified rattle-assembly decompresses raw deflate at 1,880 MiB/s vs libdeflate's 1,179 MiB/s (1.56x in zlib format), yet drops to 0.21x–0.36x on fresh 4 KiB pieces because C libraries reuse huge-page state while Rattle allocates per call."
article_toc:
  - id: "anthropic-rattle-architecture"
    label: "Three-Layer Architecture"
  - id: "anthropic-rattle-threat-model"
    label: "Threat Model & TCB"
  - id: "anthropic-rattle-benchmarks"
    label: "Benchmarks & Reversals"
  - id: "anthropic-rattle-syntax"
    label: "Syntax & Contracts"
  - id: "rattle-programming-language-vs-rust"
    label: "Rattle vs Rust"
  - id: "rattle-language-examples-build"
    label: "Examples & Linux Build"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/claude-code-verification/"
    title: "Claude Code Verification"
    description: "How deterministic checks prevent coding agents from gaming test suites."
  - url: "/tutorials/anthropic-siren-test/"
    title: "Anthropic Siren Test"
    description: "Measured escape rates when Claude agents run inside weak sandboxes."
  - url: "/tutorials/claude-conjectures/"
    title: "Claude Conjectures Architecture"
    description: "Anthropic's December 17 scientific discovery release and its validation limits."
---
Anthropic Rattle compiles a Rust-like, dependently typed systems language through a verified O3 backend into x86-64 Linux machine bytes, carrying mathematical proofs of function contracts past compiler optimizations. Anthropic pushed the single Apache-2.0 "Initial release" commit (`3237c14`, by Sujay Jayakar, built with Ben Driscoll and Rohan Yadav) on December 17, 2026 with no accompanying launch blog post, explicitly framing the repository as an unmaintained, unaudited research preview for a future where LLMs write most software. That framing aligns with the broader engineering shift toward [checks coding agents cannot game](/tutorials/claude-code-verification/): instead of asking reviewers to inspect thousands of lines of agent-generated code, Rattle asks them to inspect short mathematical contracts while a proof checker accepts or rejects the implementation.

Without a launch blog post, the engineering details sit across nested repository docs—especially `THREAT_MODEL_DETAILS.md`, the `zlib` and ray-tracer benchmark logs, and `GUIDE.md`. Those files separate what the compiler proves today from where the trusted computing base (TCB) still leaks, which benchmark wins reverse on small inputs, and how the Rattle programming language diverges from Rust.

## Anthropic Rattle Architecture: Rattle MIR, AnTT, and x86-Model {#anthropic-rattle-architecture}

Anthropic Rattle divides end-to-end program verification into three coupled layers inside one monorepo: `rattle/` lowers source code to Mid-level Intermediate Representation (MIR) and compiles MIR through verified backends, `antt/` checks dependent-type proofs, and `x86-model/` defines the formal x86-64-v3 processor and Linux 6.18 process semantics that the backend theorems target.

| Layer | Folder & implementation | Role in the verification pipeline | Checked or trusted? |
|---|---|---|---|
| Frontend & MIR lowering | `rattle/compiler/` (Rattle, Polonius borrowck) | Parses `.rt`/`.rs`, runs borrow checking, lowers to MIR and proof obligations | Borrow checker & proof generator are untrusted (rechecked); source-to-MIR lowering is **trusted** |
| Program logic & MIR semantics | `rattle/logic/` (AnTT libraries; Iris/RustBelt/RefinedRust lineage) | Formalizes MIR operational semantics, separation logic, termination, and deadlock freedom | **Trusted** definitions |
| Proof assistant | `antt/` (Rust library; predicative Cartesian cubical type theory) | Checks contracts, handwritten proofs, and compiler-generated proof terms; ships fast kernel + Aeneas-verified slow kernel (`antt-core`) | **Trusted** kernel, elaborator, and cache |
| Verified backends | `rattle/compiler/backend/` (self-hosted baseline, quick, and O3) | Lowers MIR to x86-64 Linux ELF with semantic-preservation proofs (CompCert/Concurrent CompCert lineage) | **Verified** for programs without foreign code |
| Machine & OS model | `x86-model/` (Lean executable runner + AnTT model) | Formal semantics of x86-64-v3 instructions, x86-TSO memory, and Linux 6.18 user-space syscalls | **Trusted** model; Lean version tested against hardware, AnTT copy assumed equivalent |

The architecture's most important split happens at MIR. Functions written in `.rt` carry `requires` and `ensures` clauses expressed in AnTT. The frontend lifts those clauses into proof obligations over MIR, automatically discharges routine ownership and aliasing obligations from its Polonius-based borrow checker, and hands remaining obligations to tactics or handwritten `.antt` proofs. Because AnTT independently rechecks every proof term emitted by the borrow checker and proof generator, bugs in either component can only cause proof failures, never unsound verdicts.

From MIR downward, the self-hosted backends (including the optimizing O3 code generator) prove refinement theorems stating that the emitted x86-64 Linux executable preserves MIR semantics. That design borrows directly from CompCert and Concurrent CompCert, extended with weak-memory sequential reasoning and inline verified assembly (`asm fn`). Unlike `rustc` paired with LLVM—where miscompilations turn memory-safe source into broken machine code—Rattle's backend carries the contract guarantee to the executable bytes, provided the binary calls no foreign C code.

The proof assistant powering this layer, AnTT (pronounced "ant"), implements predicative Cartesian cubical type theory with higher inductive types and controlled unfolding. Anthropic built AnTT specifically for large codebases dominated by agent-authored proofs: definitions remain opaque by default so declaration-level parallel caching stays predictable, and tactics act as bidirectional checking or synthesis rules without Lean's mutable goal state. On a cold 16-core run, Anthropic reports AnTT checks a translation of over 230,000 theorems from Lean's Mathlib in roughly six minutes, and checked 1.4 GB of AnTT proof terms translated from an un-peer-reviewed Lean proof of the Generalized Riemann Hypothesis.

Bootstrapping closes the loop without shipping a prebuilt Rattle binary. Cargo compiles AnTT from Rust; AnTT interprets a reference Rattle compiler written inside AnTT to compile the real Rattle compiler source; the resulting compiler then rebuilds itself four times, checking that the final two O3 binaries match byte for byte. Because the final `rattle` executable statically links AnTT and musl without verifying its own build, Anthropic ships a separate `bootstrap/recheck` step that re-verifies the backend proofs using AnTT alone.

## Anthropic Rattle Threat Model: Trusted Base and Known Soundness Holes {#anthropic-rattle-threat-model}

Anthropic Rattle's verified builds guarantee freedom from undefined behavior, adherence to `main`'s contract, and termination for `#[total]` programs—but those guarantees end at an explicit trusted computing base where Anthropic's own December 2026 audits documented dozens of active bugs and soundness holes.

| Component or boundary | What the threat model assumes or admits | Concrete audit evidence from `THREAT_MODEL_DETAILS.md` |
|---|---|---|
| Compiler frontend (`.rt` → MIR) | No formal surface semantics; silent miscompilations still verify against the wrong MIR | Dec 2026 AI audit found **~40 bugs** in the frontend; several remain open and unlisted |
| Foreign function interface (FFI) | Every foreign contract becomes an axiom (`NAME.verdict.axioms`); verified only down to MIR | AI audit found **~10 bugs** in foreign code support; callbacks into Rattle require `proved = False` |
| Misleading contracts | A contract can silently assert far less than its surface text suggests | Over **12 patterns** found (e.g., `Some LIMIT` in a pattern binds a fresh variable matching any `Some`) |
| AnTT fast kernel & elaborator | Written by AI agents in Dec 2026; **"no person has read the kernel line by line"** | Kernel tests caught 4,710 of 7,081 planted faults; post-landing kernel gave **≥5 wrong answers** (≥4 proofs of false, including two 32-bit overflows near 50 GiB RAM); elaborator drafts had ~380 bug classes (>130 reached trunk) |
| AnTT cache | Called AnTT's weakest part; stale files or moved axioms can produce false verdicts | **Over half** of AnTT's known false acceptances entered through its cache |
| Verified backend (no FFI) | Proved semantics preservation from MIR to x86-64 ELF | Fuzzing against the MIR interpreter + AI audits found **zero miscompilations** in proved builds without foreign code |
| Stack overflow & resource limits | Backend theorem allows stack overflow (`SIGTRAP`) at any function call | A binary that immediately overflows its stack formally satisfies any contract; progress still requires execution |
| Machine & OS assumptions | Assumes bug-free x86-64-v3 CPU, Linux 6.18 behavior, no debugger, no `/proc` memory writes, open FDs 0–2 | Linux 6.18 model tests skip ~half of threaded programs and refused a few traces for unknown reasons |

Two operational caveats stand out for anyone evaluating Rattle as an AI-code guardrail—a concern closely tied to [security boundaries when agents touch internal codebases](/tutorials/ai-agent-internal-access-security-boundary/). First, `rattle build --unproved` disables proof checking entirely and provides **no memory safety at all**, even for code outside `unsafe` blocks. Second, Rattle's own threat model notes that an adversarial or careless author does not need to defeat the proof kernel if they can exploit an under-specified contract.

That specification gap already showed up in independent testing. On December 19, 2026, developer Vanja Petreski compiled AnTT on an Apple M4 Max in seven minutes (compared with Anthropic's 15-minute, 9 GiB estimate on Linux) and built `proofloop`, an open-source loop feeding seven specifications across three Claude models for 21 total runs against the AnTT kernel. Opus and Sonnet passed 13 of 14 runs on their first submission while Haiku needed up to 12 kernel-guided rounds—yet omitting a single compression-ratio clause allowed a model to produce a kernel-accepted proof for a "compressor" that compressed nothing. Just as [explicit human review rules in approvals workflows](/tutorials/claude-approvals/) remain essential for agent permissions, formal verification shifts human review from implementation code to specification completeness.

## Anthropic Rattle Benchmarks: Verified zlib, Ray Tracer, and the 10x Build Claim {#anthropic-rattle-benchmarks}

Anthropic Rattle's published preliminary benchmarks show formally verified binaries matching or beating unverified C/C++ libraries on large warm workloads—reaching 1,880 MiB/s on raw deflate decompression versus libdeflate's 1,179 MiB/s—while reversing sharply to 0.21x–0.36x on fresh 4 KiB inputs, and providing no published benchmark table for the README's 10x compilation-speed target.

Start by separating stated goals from measured artifacts. Social posts after release widely cited "10x faster debug builds than Rust" and "under 100ms incremental edit-to-binary" as finished benchmark results. In `README.md`, Anthropic phrases both strictly as design goals ("aims for"), with no `rustc` compile-time comparison script or numbers in the repository.

### Verified zlib vs libdeflate, ISA-L, zlib-rs, and lean-zip

Anthropic ported the `lean-zip` experiment into Rattle around a 500-line reference decoder covering RFC 1950 and RFC 1951, then proved three implementations against the exact same `compress` and `decompress` contracts: `rattle-lean-zip` (direct port), `rattle-faster` (block-planned search tuned on Silesia and Canterbury), and `rattle-assembly` (adding six formally verified inline AVX-512 `asm fn` kernels). Every variant is marked `#![total]` (proven to terminate and never panic), lacks streaming APIs and preset dictionaries, and was benchmarked on a held-out set of 42 public files cut at 32 MiB on busy 12-core slices of an AMD EPYC 9R45 (Zen 5) and an Intel Xeon 6975P-C.

<img src="/images/anthropic-rattle/zlib-decompression.png" alt="Bar chart comparing raw deflate decompression throughput in MiB/s on 42 held-out files on AMD EPYC 9R45 Zen 5, showing rattle-assembly and rattle-faster at 1880 MiB/s ahead of libdeflate at 1179 MiB/s" width="1600" height="1032" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*Verified raw deflate decompression throughput on 42 held-out files (warm process, AMD EPYC 9R45 Zen 5). Source: Anthropic `anthropics/rattle` (`rattle/examples/zlib/plots/decompression.svg`), preliminary benchmark.*

On warm held-out raw decompression on AMD Zen 5, `rattle-assembly` (1,880 MiB/s, range 1,799–1,980) and `rattle-faster` (1,880 MiB/s, 1,801–1,977) outpace every unverified codec in the harness: `libdeflate` 1.26 (1,179 MiB/s), Intel `isa-l` 2.32.1 (1,071 MiB/s), `rattle-lean-zip` (1,014 MiB/s), `zlib-rs` 0.6.8 (990 MiB/s), `zlib-ng` 2.3.3 (972 MiB/s), `miniz_oxide` 0.9.1 (615 MiB/s), `zlib` 1.4 (501 MiB/s), `lean-zip-pgo` (400 MiB/s), and stock `lean-zip` (369 MiB/s). The speed gap over `lean-zip` comes from Rattle's branchless multi-symbol lookup tables and low-level control without Lean's per-output allocation and zeroing overhead.

<img src="/images/anthropic-rattle/zlib-compression.png" alt="Pareto chart plotting raw deflate compression throughput in MiB/s against compressed size percentage across levels for Rattle variants, libdeflate, ISA-L, zlib-ng, zlib-rs, and lean-zip" width="1600" height="1032" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*Compression Pareto frontier (MiB/s logarithmic vs compressed size % of original; large dots mark level 6) on 42 held-out files (warm process, AMD EPYC 9R45). Source: Anthropic `anthropics/rattle` (`rattle/examples/zlib/plots/compression.svg`), preliminary benchmark.*

The full benchmark table in `rattle/examples/zlib/benchmark/README.md` shows where that lead holds and where it collapses (cells report speed multiples for `rattle-lean-zip`, `rattle-faster`, `rattle-assembly` in order; zlib format against libdeflate/ISA-L, raw format against `lean-zip-pgo`, with ~5% run-to-run variation):

| Workload (AMD Zen 5 unless noted) | Level 6 vs `lean-zip-pgo` | Decode vs `lean-zip-pgo` | Level 6 vs `libdeflate` | Decode vs `libdeflate` | Level 1 vs `ISA-L` |
|---|---|---|---|---|---|
| Held-out 42 files (warm) | 2.80× / 4.67× / 5.76× | 2.51× / 4.63× / 4.63× | 1.02× / 1.69× / 2.10× | 0.85× / 1.51× / 1.56× | 0.60× / 1.08× / 1.26× |
| Held-out 42 files (fresh) | — | — | 0.97× / 1.55× / 1.88× | 0.84× / 1.28× / 1.31× | 0.56× / 0.98× / 1.14× |
| Intel Xeon 6975P-C held-out (warm) | 3.02× / 4.69× / 5.23× | 2.89× / 5.16× / 5.18× | 1.02× / 1.58× / 1.73× | 0.82× / 1.41× / 1.45× | 0.56× / 0.98× / 1.00× |
| 32 KiB pieces (fresh) | — | — | 0.48× / 0.62× / 0.65× | 0.53× / 0.76× / 0.78× | 0.27× / 0.37× / 0.38× |
| 4 KiB pieces (warm) | 4.38× / 6.04× / 6.41× | 4.84× / 6.54× / 6.56× | 0.65× / 0.90× / 0.95× | 0.75× / 1.01× / 1.01× | 0.74× / 1.17× / 1.15× |
| 4 KiB pieces (fresh) | — | — | **0.13× / 0.21× / 0.21×** | **0.23× / 0.35× / 0.36×** | **0.12× / 0.30× / 0.30×** |

On fresh 4 KiB pieces, every unverified library in the harness beats all three Rattle variants by 3× to 8×. Anthropic attributes this directly to benchmark mechanics and allocator design: the C harness reuses codec state stored in huge pages, whereas Rattle's functions allocate fresh internal state on every call and read the clock via system calls. At Level 1, Intel's ISA-L also matches or beats Rattle across Intel hardware, Canterbury, 32 KiB chunks, and fresh runs.

### Verified Ray Tracer vs Intel Embree 4.4

Anthropic's second flagship benchmark proves a multithreaded path tracer from Kajiya's rendering equation over real numbers down to floating-point arithmetic, AVX2 SIMD, and threads (the cover image above is its 5.9-million-shape `room` scene). Against a vectorized C++ baseline calling unverified Intel Embree 4.4 (AVX-512) at 1280×720 and 256 samples per pixel on 12 vCPUs of a shared Ice Lake Xeon, the verified Rattle renderer takes **0.9×–1.0×** Embree's total render time on million-shape scenes (`hall` 11.4M shapes: 0.9×; `desk` 5.2M and `room` 5.9M: 1.0×), but **1.2×–1.6×** longer on small scenes (`town` 6,251 shapes: 1.2×; `stairs` 27 shapes: 1.6×).

<img src="/images/anthropic-rattle/raytracer-embree.png" alt="Bar chart comparing render time of Rattle verified AVX2 ray tracer relative to unverified Intel Embree AVX-512 across stairs, town, desk, room, and hall scenes" width="1800" height="880" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
*Render time relative to unverified Intel Embree 4.4 (AVX-512) across five scenes at 1280×720, 256 spp (lower is better; median of ≥3 runs on 12 vCPUs Ice Lake Xeon). Source: Anthropic `anthropics/rattle` (`rattle/examples/ray_tracer/embree.png`), preliminary benchmark.*

Three caveats apply to that chart: BVH construction alone takes Rattle 4×–5× longer than Embree on the large scenes, ratios varied by ~10% across runs, and Anthropic recorded these timings on an earlier compiler version without shipping the Embree benchmark harness in the repository.

## Anthropic Rattle Syntax and Contracts: How requires and ensures Work {#anthropic-rattle-syntax}

Anthropic Rattle syntax mirrors Rust's surface grammar—ownership, `&` and `&mut` borrows, structs, enums, traits, generics, and `async`—while attaching `requires` preconditions and `ensures` postconditions written in AnTT directly to function signatures and isolating specifications, code, and proofs into separate crate folders.

Consider the repository's canonical `Vec::at` accessor from `rattle/tests/programs/vec/vec/src/lib.rt`:

```rattle
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

Here `#[total]` obligates the function to terminate without panicking. Instead of inserting a runtime bounds check like Rust's `slice[i]`, `requires { index < length self.now }` pushes the bounds proof onto every caller at compile time, allowing the body to perform pointer arithmetic inside `unsafe` while still carrying a machine-checked memory-safety and functional-correctness proof.

A Rattle crate separates what humans must audit from what the kernel checks mechanically:

- `src/` holds `.rt` implementation files and function contracts (plain `.rs` files work for contract-free Rust-dialect code).
- `specs/` holds AnTT mathematical definitions referenced by contracts; contracts cannot depend on `proofs/`.
- `proofs/` holds AnTT proof scripts that discharge obligations the compiler's automated tactics cannot close.
- `lemmas/` holds reusable proofs exported to downstream crates (auditors must inspect `lemmas/` alongside `specs/`).
- `BUILD.bazel` declares `rattle_library` or `rattle_binary` rules, optional `o3 = True`, and any modules explicitly excluded as unproved.

Because Rattle functions cannot yet be called directly inside AnTT contracts, large examples such as `zlib` define a mathematical *twin* in AnTT (for example `format/specs/Zlib.antt`) and prove that the executable reference decoder matches the twin on every byte stream. The repository also ships two skills under `skills/` in the Agent Skills format—the same portable skill layout discussed in our guide to [Claude Plugins, Skills, and Connectors](/tutorials/claude-plugins/)—to instruct coding agents on writing `.rt` contracts and `.antt` proofs.

## Rattle Programming Language vs Rust: Semantic Breaks and Missing Features {#rattle-programming-language-vs-rust}

The Rattle programming language copies Rust's surface feel and Polonius-style borrow checker, yet changes seven foundational semantics—replacing runtime overflow and bounds panics with compile-time proof obligations, making types linear by default, aborting panics with `SIGILL`, and compiling generics with optional monomorphization.

| Dimension | Rust (`rustc` + LLVM) | Anthropic Rattle (`rattle` + AnTT) |
|---|---|---|
| Bounds & integer overflow | Runtime bounds check + panic; integer overflow panics in debug and wraps in release | Every `+`, `-`, `*`, `/`, `%`, shift, `a[i]`, `&a[i..j]`, and cast creates a **compile-time proof obligation**; use `wrapping_add` to opt into wrapping |
| Floating-point NaNs | Standard IEEE-754 propagation | Float operators and `f64::sqrt` require proving **no NaN**; opt in via `std::num::MaybeNan<f64>` (note: `mul_add` and `hypot` can still emit NaN) |
| Default value discipline | Affine (values drop automatically at scope exit) | **Linear by default** (values must be consumed once); derive `Drop` for Rust's affine behavior |
| Panics & stack overflow | Unwinds stack and runs destructors (unless `panic=abort`) | Always aborts with `SIGILL` (no unwinding or destructors); stack overflow kills silently with `SIGTRAP` |
| Generics & monomorphization | Monomorphized per concrete type at compile time | **Optional monomorphization** (Swift-style witness/metadata tables by default; specialization is an optimization); verified once per generic definition |
| Unsized types (`str`, `[T]`, `dyn`) | Built-in DSTs | Every type is sized; `&[T]` and `Box<dyn Trait>` are two-word library structs |
| Concurrency & deadlocks | `Mutex::lock()` returns `Result` (poisoning); no deadlock proof | `Mutex<T, Leveled>` proves deadlock freedom via lock-level ordering, but only when `main` is `#[total]` (no I/O); `lock()`/`join()` need no `unwrap()` |
| Platform & ecosystem | Tier-1 Linux/macOS/Windows, x86/ARM64/WASM, Cargo + crates.io | **x86-64 Linux with AVX2 only** (no glibc, no macOS/Windows/ARM64); Bazelisk monorepo only, no package registry |

Rattle's `GUIDE.md` also catalogs critical features still absent from the preview: no `static mut`, `union`, `repr(packed)`, `repr(C)` on enums, `asm!`, `core::arch`, `include_bytes!`, procedural macros, build scripts, `mmap`, `io_uring`, or process spawning. Executables include function names but no line-number or unwind tables, so inlined functions collapse under their caller's symbol in profilers and debuggers. Because generic type layouts can be computed at runtime, an oversized or deeply nested generic type (default depth limit 128) can compile cleanly and still abort at runtime in a verified build.

## Rattle Language Examples and Build Requirements on Linux {#rattle-language-examples-build}

Running Rattle language examples locally requires an x86-64 Linux host with AVX2, Bazelisk, `rustup`, `gcc`, at least 32 GiB of RAM, and four to six hours on 12 cores to bootstrap the compiler from source—while building the standalone AnTT proof checker alone takes roughly 15 minutes and 9 GiB of memory.

Beyond `zlib` and the ray tracer, the monorepo bundles two additional benchmark-grade demonstrations:

- **Verified expression compiler (`rattle/examples/exprc`)**: Compiles a small expression language straight to x86-64 ELF binaries with a one-line top-level theorem proving that when Linux loads and executes the emitted bytes, stdout matches a reference interpreter.
- **Executable x86-64 & Linux model (`x86-model/`)**: The Lean runner (`x86-run`) boots a four-processor Linux kernel from reset to a shell in 5 minutes and executes real unmodified user-space workloads—`nginx` TLS server (3 min), OpenJDK with JIT (11 min), GCC compiling a ray tracer (14 min), 70 frames of Doom at 320×200 (15 min), nested KVM Linux-in-Linux (15 min), CPython with NumPy (17 min), and Lean checking a proof about `x86-model` while running on `x86-model` itself (50 min).

To build and verify a sample crate from a clean checkout on x86-64 Linux:

```sh
# 1. Bootstrap the self-hosted compiler (4–6 hours on 12 cores, 32 GiB RAM)
cd rattle
(cd ../antt && rustup target add x86_64-unknown-linux-musl)
./bootstrap.sh

# 2. Prove and run a small program (first build checks logic + stdlib in ~5 min)
echo hello | bazel run //tests/programs/cat

# 3. Iterate incrementally on one crate or function prefix
bazel run //examples/zlib/compress:compress.dev -- --only encode
```

Two practical rules from Anthropic's build documentation prevent false confidence. First, run the test suite (`bazel test --define checked=off //...`, ~90 minutes and up to 100 GB disk) inside a VM or strong container because it executes unverified programs—our analysis of [the Anthropic Siren Test](/tutorials/anthropic-siren-test/) shows why weak sandboxes fail quickly under agent workloads. Second, if you only want to experiment with agent-in-the-loop theorem proving inside an [agent execution harness](/tutorials/agent-framework-harness-runtime-production/), compile `antt` alone (`cargo build --release -p antt -p antt-core`) and re-verify critical theorems with a fresh cache and the slow Aeneas-verified kernel via `antt-core --show NAME $ANTT_CACHE_DIR`.

Evaluating the repository alongside Anthropic's other December 17 research release in our [Claude Conjectures architecture breakdown](/tutorials/claude-conjectures/) points to a concrete reading order for engineers tracking AI verification systems on [AgentsPulse](/): inspect `THREAT_MODEL.md` and `specs/` before running any benchmark, check `NAME.verdict.axioms` whenever foreign code enters a crate, and treat the current preview as an architectural testbed for machine-checked agent code while keeping production systems on Rust.

## References {#references}

1. Anthropic PBC, *anthropics/rattle — Top-level README and Repository*, GitHub commit `3237c14`, December 17, 2026: https://github.com/anthropics/rattle
2. Anthropic PBC, *Rattle Threat Model & Threat Model Details*, `rattle/docs/THREAT_MODEL.md` and `rattle/docs/THREAT_MODEL_DETAILS.md`, December 17, 2026: https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md
3. Anthropic PBC, *A Verified zlib in Rattle & Benchmark Results*, `rattle/examples/zlib/README.md` and `benchmark/README.md`, December 17, 2026: https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/benchmark/README.md
4. Anthropic PBC, *AnTT Proof Assistant & Rattle Language Guide*, `antt/README.md` and `rattle/docs/GUIDE.md`, December 17, 2026: https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md
5. Vanja Petreski, *Anthropic Rattle: Don't Read the Code, Prove It (`proofloop` 21-run AnTT experiment)*, December 19, 2026: https://vanja.io/anthropic-rattle/

