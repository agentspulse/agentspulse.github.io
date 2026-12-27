---
layout: article-sky
article_variant: research-review
lang: en
title: "Streaming Video Reasoning With StreamFork: AV-Fork Attention, Benchmarks & Limits"
seo_title: "Streaming Video Reasoning: StreamFork Architecture & Benchmarks"
description: "How StreamFork speeds up streaming video reasoning via 0-decode monitoring, Ring KV, and AV-Fork Attention—plus latency, audio, and code-release limits."
keywords: "streaming video reasoning, streaming video understanding, streaming video understanding benchmark, online video understanding, streaming long video understanding, av-fork attention"
tags: [multimodal-ai, video-llm, streaming-inference, attention-architecture, triton, qwen3]
categories: [frontier-research]
permalink: /tutorials/streaming-video-reasoning-streamfork/
thumbnail: "/images/streaming-video-reasoning-streamfork/cover.jpg"
og_image: "/images/streaming-video-reasoning-streamfork/cover.jpg"
date: 2026-12-27
last_modified_at: 2026-12-27
author_name: "AgentsPulse Editorial Team"
cover_alt: "StreamFork overview showing a shared audio-video ring buffer at 32.8 seconds feeding four parallel decision primitives—Trigger, Choice, Verify, and Score—aligned with a live video timeline and audio waveform"
cover_width: 1600
cover_height: 1098
zoomable_images: true
review_eyebrow: "Multimodal streaming inference architecture"
research_scope: "StreamFork paper (arXiv:2612.41453v1, Dec 24, 2026, 31 pp., NUS & University of Oxford) · OmniJev/StreamFork GitHub repository and project page live check (Dec 27, 2026)"
scope_note: "Written December 27, 2026. All benchmark accuracy, responder-call, and NVIDIA H20 latency measurements come from You Qin et al. (arXiv:2612.41453v1); no independent third-party replication exists yet. Repository and project-page availability were verified directly on December 27, 2026."
dek: "Proactive streaming video reasoning spends most of its GPU budget deciding to stay silent: OneStreamer-4B made 29,955 generator calls to deliver 377 replies on OmniMMI-PA. StreamFork splits waiting into a 0-decode monitor over a shared 4-segment Ring KV cache with AV-Fork Attention, cutting responder calls 41.4%–99.4% and update latency 3.53x—though the paper's own ablations show shared encoding drives the headline 8.36x speedup, 21.66% of PVQA updates still miss 500 ms, and the public repo currently ships only a README."
key_takeaways:
  - "With a Qwen3-VL-4B visual monitor gating a frozen OneStreamer-4B responder, StreamFork raised all four proactive benchmarks while cutting responder calls 41.4% to 99.4%: OmniMMI-PA first-alert accuracy climbed from 50.5% to 64.0% (29,955 to 171 calls), PVQA PAUC rose from 48.7 to 53.8 (−84.9% calls), OVO-Timing F1 rose from 42.14 to 45.60, and ViSpeak improved from 3.00 to 3.24 out of 5."
  - "Separating shared encoding from AV-Fork Attention matters: encoding each frame once across 16 concurrent watches (+L2 and WriteGate) drives the 8.36x monitor speedup (1,885.4 ms to 225.6 ms on one NVIDIA H20). Once KV is shared, AV-Fork nearly ties padded batching on uniform watches (216.9 vs 226.2 ms) and on PVQA end-to-end replay (296.6 vs 295.3 ms); its packed Triton kernel pays off on skewed rule lengths (2.22x faster at 32 branches, 1.52 GiB less peak VRAM at 64 branches)."
  - "Real-time and numerical limits remain visible inside the paper's own appendices: 21.66% of PVQA updates still exceed the 500 ms frame interval before queueing delay, bfloat16 rounding drops AV-Fork's full PVQA trigger-sequence agreement with serial execution to 82 of 103 questions (97/103 on first trigger), and switching X-Stream Forward from a 6-slot schedule to 1 Hz live checks collapses StreamFork from 22.88 to 5.69."
  - "As of December 27, 2026, the project page cited in the paper (omnijev.github.io/StreamFork) returns HTTP 404 and github.com/OmniJev/StreamFork (Apache-2.0) contains only README files and media assets marked 'Code coming soon'—neither the Triton AV-Fork kernel nor the LoRA monitor adapters are downloadable yet."
article_toc:
  - id: "streaming-video-reasoning-waiting-cost"
    label: "Why Waiting Dominates Streaming Cost"
  - id: "streamfork-dual-system-architecture"
    label: "Dual-System & AV-Fork Architecture"
  - id: "streaming-video-understanding-benchmark"
    label: "Proactive, Perception & Audio Benchmarks"
  - id: "online-video-understanding-latency"
    label: "Latency: Shared Encoding vs Packing"
  - id: "streamfork-code-status-limits"
    label: "Code Release Status & Deployment Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/mflashkv-ssd-kv-cache/"
    title: "MFlashKV SSD KV Cache Architecture"
    description: "How bounded KV tiers and asynchronous cache layouts keep long-context serving under strict latency targets."
  - url: "/tutorials/gemini-live-duplex-1/"
    title: "Gemini Live Duplex 1 Benchmarks & Limits"
    description: "Measured turn-taking latency, pricing, and WebRTC constraints in full-duplex live audio-video models."
  - url: "/tutorials/rotary-position-embedding/"
    title: "Rotary Position Embedding (RoPE) in 2026"
    description: "How rotary position schemes govern long-context attention and slot reuse across modern transformers."
---

**Streaming video reasoning** spends almost all of its compute waiting rather than answering. In local replays reported by researchers from the National University of Singapore and the University of Oxford in their December 24, 2026 paper *StreamFork* ([arXiv:2612.41453](https://arxiv.org/abs/2612.41453)), the proactive baseline OneStreamer-4B invoked its autoregressive generator **29,955 times** to deliver **377 replies** across 200 OmniMMI-PA requests, and ran slower than the 500 ms frame interval on **90.19%** of ProactiveVideoQA updates. StreamFork removes that polling tax by pairing a lightweight **0-decode monitor** (System 1) over a shared four-segment Ring KV cache with **AV-Fork Attention**, waking a frozen responder (System 2) only when accumulated evidence justifies a caption, probe, or reply.

Reading past the abstract reveals three engineering boundaries that matter before anyone builds on this pattern. First, the headline **8.36×** concurrency speedup at 16 watches comes from sharing frame encoding once, whereas AV-Fork's packed-suffix Triton kernel essentially ties simple padded batching on uniform prompt lengths and on end-to-end ProactiveVideoQA replay (**296.6 ms vs 295.3 ms**). Second, even after a **3.53×** end-to-end latency cut, **21.66%** of updates still miss a 500 ms real-time frame budget before queueing delay, and bfloat16 rounding breaks exact-arithmetic branch equivalence on **21 of 103** full PVQA trigger sequences. Third, checking `github.com/OmniJev/StreamFork` on December 27, 2026 shows an Apache-2.0 placeholder repository containing only READMEs and demo assets ("Code coming soon"), while the paper's project-page URL returns HTTP 404.

| Dimension | Generator-Driven Baseline (`OneStreamer-4B`) | StreamFork Visual (`Qwen3-VL-4B` S1 + `OneStreamer-4B` S2) | StreamFork Audio-Visual (`Qwen3-Omni-30B-A3B` S1 + `OneStreamer-4B` S2) |
|---|---|---|---|
| Waiting decision path | Full autoregressive generator at every update | Single forward pass, 0-decode output-head logits | Single forward pass, 0-decode output-head logits (video + 16 kHz audio) |
| Multi-request observation sharing | Separate pass / re-encoding per request | Encode once into 4-segment Ring KV + AV-Fork private branches | Same shared Ring KV (256 video + 768 audio slots) + AV-Fork |
| OmniMMI-PA first-alert accuracy | 50.5% (local replay; 50.0% published) | **64.0%** (early alerts cut 64 → 37) | **73.0%** (+10 timely, +15 early vs V-only 68.0%) |
| ProactiveVideoQA PAUC (ω = 0.5) | 48.7 (64-turn history) | **53.8** (32-turn history; −84.9% S2 calls) | **56.4** (+0.69 over V-only 55.7; 95% CI [−0.13, +1.49]) |
| Responder calls saved (4 tasks) | Baseline (29,955 on OmniMMI-PA) | **41.4% to 99.4%** fewer S2 calls | **41.8% to 99.4%** fewer S2 calls (more PVQA calls with audio) |
| PVQA mean update service time (1× H20) | 1,046.8 ms (90.19% > 500 ms) | **296.6 ms** (3.53× faster; 21.66% > 500 ms) | Not reported end-to-end |

## Streaming video reasoning waiting cost: why proactive models fall behind live frames {#streaming-video-reasoning-waiting-cost}

Proactive **streaming video reasoning** falls behind live video because every silent frame triggers the same expensive machinery used to generate an answer, and adding concurrent user requests multiplies frame encoding linearly unless requests share one cache without leaking prompts across one another.

Offline video models read a finished clip once with a single question in hand. A live assistant handling hands-free task guidance, broadcast monitoring, or personal memory has to decide on every tick whether to stay silent, log a memory caption for future recall, or speak immediately—without knowing how long the stream will last or when an event window opens. Those silent ticks dominate runtime in production, much like the turn-taking and frame-budget constraints we track across [real-time multimodal voice and video agents](/tutorials/real-time-voice-agents-distributed-systems/) and [live duplex streaming APIs](/tutorials/gemini-live-duplex-1/).

Two concrete bottlenecks show up in the StreamFork authors' baseline measurements on a single NVIDIA H20 GPU:

1. **Autoregressive polling on silent frames.** OneStreamer-4B runs its answer generator on every update simply to emit a control token (`Silent`, `Standby`, record, or reply). Across 200 OmniMMI-PA requests, that produced **29,955 generator calls** for just **377 replies**—roughly 79 generator runs per spoken answer. On a 6,197-update ProactiveVideoQA subset, OneStreamer-4B averaged **1,046.8 ms** per update (P50 **852.8 ms**, P95 **1,909.9 ms**), blowing past the 500 ms frame interval on **90.19%** of ticks.
2. **Concurrent-request re-encoding vs. cross-prompt interference.** Real video streams rarely carry one question: one rule watches for a train whistle, another waits for the train to enter the frame, a third verifies an obstacle on the tracks, and a background writer decides whether to archive a caption. Running a separate monitor per request re-encodes the exact same frames and audio chunks `B` times, pushing 16 concurrent watches (plus L2 verification and WriteGate) to **1,885.4 ms** per update. Concatenating all active prompts into one joint pass eliminates re-encoding, as in VideoJev's Joint mode, yet causal self-attention lets later requests attend to earlier prompts—meaning adding a whistle watch can shift when the train-in-view alert fires.

StreamFork separates both problems cleanly: System 1 scores fixed decision options in one forward pass without generating tokens, encodes each multimodal tick once into a fixed-size cache, and isolates every active request inside a temporary attention branch.

## Streaming video understanding architecture: how StreamFork's dual-system monitor works {#streamfork-dual-system-architecture}

StreamFork's **streaming video understanding** pipeline splits every live tick into a frozen-head System 1 monitor (`Qwen3-VL-4B` or `Qwen3-Omni-30B-A3B Thinker` with rank-64 LoRA on text attention projections) and an on-demand frozen System 2 responder (`OneStreamer-4B` or a Qwen3 model), connected by a controller that tracks per-request history and evidence thresholds.

<img src="/images/streaming-video-reasoning-streamfork/av-fork-architecture.webp" alt="StreamFork dual-system architecture showing video and audio entering a four-segment O(1) Ring KV cache with physical-time TM-RoPE, a 0-decode System 1 AV-Fork monitor outputting Trigger, Noul/L2, Choice, and Score primitives, a block-sparse attention mask isolating sibling forks, and a frozen System 2 responder triggered on demand" width="1469" height="924" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*StreamFork online pipeline (top) and single-timestep multi-query execution (bottom): each multimodal update ∆t commits once to the shared Ring KV snapshot Pt, temporary forks read Pt with sibling branches masked, and the frozen System 2 responder runs only on Wake, Full caption write, or external recall/perception queries. Source: StreamFork paper (arXiv:2612.41453), Figure 2 (p. 4).*

On every incoming update `∆t` (video frames, optional 16 kHz audio chunks, and aligned subtitles/text), System 1 commits `∆t` once and evaluates `B_t` active branches without text decoding. Instead of sampling tokens, each branch projects its final hidden state `h_t(b)` directly onto the rows of the frozen output head corresponding to single-token option labels and applies softmax across that allowed label set:

- **Trigger** (`Silent`, `Precursor`, `Onset`): monitors each active watch `q_1..q_n` and feeds onset log-odds `ℓ_t = z_on − log(exp z_sil + exp z_pre)` to the controller.
- **Noul / L2** (`No`, `Yes`): runs a secondary visual/audio-visual verification check only when a Trigger proposal crosses threshold, reducing false alerts similar to explicit visual evidence checks studied in [multimodal LLM hallucination mitigation](/tutorials/multimodal-llm-hallucination/).
- **Choice** (`Skip`, `Light`, `Full`): drives `WriteGate` at `f_w` Hz to decide whether to skip captioning or invoke System 2 to archive a scene description into hierarchical memory `M_t` before a future question arrives.
- **Score** (`0`, `1`, `2`, `3`): outputs expected ordinal salience or audio-visual progress levels.

System 1 and System 2 maintain separate visual encoders and caches. Whenever System 1 proposes a probe followed by a reply, the paper counts both passes as two System 2 calls—each carrying its own visual encoding cost.

### Streaming long video understanding: bounded 4-segment Ring KV cache {#bounded-ring-kv}

For **streaming long video understanding**, an unbounded prefix would make even silent frames progressively slower as minutes pass. Adapting StreamingLLM's attention-sink layout, StreamFork partitions the shared System 1 KV cache into four fixed-capacity segments: pinned system prompt slots (`C_sys`), an independent video ring (`C_v`, **256 tokens** at **336 px** long edge in default training/eval settings), an optional audio ring (`C_a`, **768 tokens** at **16 kHz**), and a working-text segment (`C_w`, overwritten only when its hash changes).

Two implementation details keep the ring well-behaved across evictions:

1. **Independent modality eviction and chunk-end audio exposure.** Video and audio evict their oldest tokens in separate rings, preventing a dense audio burst from pushing recent video frames out of context. Because an audio chunk's earliest embedding can depend on its final waveform sample, StreamFork exposes audio tokens only once the chunk finishes.
2. **Physical-time TM-RoPE slot reuse.** Reusing evicted ring slots requires updating positional indices cleanly; StreamFork encodes rotary positions with each incoming token's physical media timestamp while preserving spatial coordinates for visual patches (building on the same rotary position mechanics analyzed in our [2026 RoPE architecture breakdown](/tutorials/rotary-position-embedding/)).

That `O(1)` bound applies strictly to the shared snapshot `P_t`; temporary branch activations, per-request controller histories, the external 1 Hz frame archive, and the frozen System 2 responder cache sit outside the ring budget—a distinction analogous to how [disaggregated SSD KV cache engines](/tutorials/mflashkv-ssd-kv-cache/) separate active HBM working sets from external storage pools.

When a recall or forward question arrives later, StreamFork separates recording from retrieval: for history recall (`HR`), `WriteGate` populates OneStreamer's hierarchical caption bank `M_t` without seeing the question, and the responder reads `M_t` plus up to 16 recent frames. For forward active responding (`FAR`), Trigger rescores earlier frames from a separate 1 Hz archive (`Recent-8 + Peak-8`, preferring peaks at least 2 seconds apart) rather than uniform sampling. On OVO-Bench's 1,567 checkpoints across 134 videos, replacing uniform past frames with `Peak-8` raised `FAR` accuracy from **52.06% to 56.89%** and clue recall (`CRR`) from **48.75% to 60.83%**, while holding responder frame count fixed at 16 (by shifting **97,451** frame-scoring operations onto the monitor).

### AV-Fork Attention: private branch isolation and bfloat16 drift {#av-fork-attention}

**AV-Fork Attention** lets all active requests read the shared post-eviction snapshot `P_t` in one forward pass without padding or cross-request leakage, matching separate per-request passes in exact arithmetic while saving `(B − 1)|∆t|` token projections per layer.

Extending Flide's state forking to a live mutating cache, AV-Fork packs all branch suffix tokens `L = ∑ L_b` contiguously with zero padding and zero separator tokens, starting every branch at the exact same logical position immediately after `P_t`. GPU metadata maps each packed token to its branch ID `b` and local offset `i`. Inside each transformer layer, a block-sparse Triton kernel restricts attention for token `(b, i)` to `P_t ∪ {(b, j) : 1 ≤ j ≤ i}`, masking every sibling branch before softmax. Once option logits are read, all branch keys and values are discarded so private prompts never enter the shared cache—similar in spirit to how [Molmo 3's vLLM side channels](/tutorials/molmo-3-vllm-architecture/) keep per-request multimodal state isolated during batched serving.

Appendix A proves this yields identical hidden states and option probabilities to separate single-branch passes in **exact arithmetic**. Appendix C.2 tests what happens in real **bfloat16** inference against serial reads over the same shared prefix:

- Across the concurrency sweep, the maximum total variation distance (TVD) between paired option distributions was **0.0165**.
- On OVO-CRR (**17/17**) and ViSpeak (**19/19**), AV-Fork matched serial trigger sequences completely.
- On ProactiveVideoQA, rounding near alert thresholds changed decisions on a non-trivial minority of clips: AV-Fork matched serial execution on **97 of 103** first triggers and **82 of 103** full trigger sequences.

Aggregate benchmark scores stay steady across that rounding noise, so engineers building reproducible alert pipelines should treat exact branch equivalence as a mathematical baseline that bfloat16 accumulation can perturb near tight thresholds.

### CUSUM alert timing and two-stage FHT episode training {#cusum-fht-timing}

Single-frame onset scores frequently fire on precursors before an event truly starts, so StreamFork separates step-level recognition from episode-level alert timing using a **cumulative-sum (CUSUM)** controller paired with two-stage LoRA training on 16 NVIDIA H20 GPUs (leaving media encoders, output head, and responder frozen).

At inference, each pending request maintains an exponentially smoothed baseline `m_t = (1 − α)m_{t−1} + α min(0, ℓ_t)` and running evidence accumulator `G̃_t = max(0, G_{t−1} + ℓ_t − m_{t−1} − δ)`. Once cooldown `τ_cool` expires, crossing `G̃_t ≥ θ` proposes an alert and resets `G_t` to zero; an optional L2 verifier can still veto the proposal. On development episodes holding false alarms fixed at two on 191 negatives, switching from a raw `p_on ≥ 0.5` trigger to CUSUM cut false alarms from **13 to 2** while retaining **85 of 87** hits before recalibration.

Training runs in two stages on the same rank-64 LoRA adapter (116,241 decisions / 28,117 episodes for visual 4B; 184,686 decisions / 41,522 episodes for Omni 30B-A3B):

1. **Stage I (step-level calibration and option-order invariance).** Each training item is scored twice—original option order and cyclic shift—with a symmetric KL penalty (`RD-SKL`), class-weighted cross-entropy, Brier score, and `CORA` confidence calibration. On 1,600 development examples (Table 4), removing `RD-SKL` caused option-order prediction flips to jump from **5.00% to 17.94%** (single seed); across three seeds, full SFT cut flips from **11.25% to 5.90%** versus plain cross-entropy at a modest **66.11 → 65.06** composite-score cost.
2. **Stage II (differentiable First-Hitting-Time episode tuning).** Because an alert at time `t` counts as first only if every earlier step stayed silent, Stage II replaces the hard CUSUM reset with a smooth `softplus` accumulator and optimizes first-hitting-time (`FHT`) probability mass inside valid target windows while replaying 40% Stage I data. Across 321 positive and 191 negative episodes matched at two false alarms (Figure 4, with 133 of 512 episodes used for checkpoint selection), FHT tuning raised timely first alerts from **55 to 89** and cut mean hit delay from **1.45 s to 0.82 s** (−0.74 s on 39 shared hits)—while simultaneously increasing early alerts from **16 to 37**, illustrating the core sensitivity-versus-premature-alert tradeoff.

## Streaming video understanding benchmark results: proactive, perception, and audio tradeoffs {#streaming-video-understanding-benchmark}

Across four proactive benchmarks, StreamFork's visual **Qwen3-VL-4B** monitor gating a frozen **OneStreamer-4B** responder beats the authors' local OneStreamer-4B replay on every task while eliminating **41.4% to 99.4%** of responder calls, whereas fixed-time **streaming video understanding benchmark** scores stay broadly flat (within −2.2 to +1.4 points) because the responder stays frozen.

All proactive evaluations replay 2,599 requests (`PVQA` and `ViSpeak` graded by a local `Qwen3-235B-A22B` judge at temperature 0). In Table 2 and Table 6 of the paper, two protocol caveats sit beside the numbers: on `PVQA`, the OneStreamer-4B baseline uses a 64-turn history while StreamFork uses 32 turns; and whenever StreamFork runs a responder probe followed by a reply, both steps count as separate System 2 calls.

| Benchmark (Metric) | OneStreamer-4B (Local / Published) | StreamFork Visual 4B + OneStreamer-4B | StreamFork Omni 30B-A3B (AV) + OneStreamer-4B | Responder Calls (Baseline → Visual 4B) |
|---|---:|---:|---:|---|
| **OmniMMI-PA** (First-alert Acc. %) | 50.5 / 50.0 | **64.0** | **73.0** | 29,955 → **171** (−99.4%, 0 probes) |
| **ProactiveVideoQA** (PAUC, ω = 0.5) | 48.7 | **53.8** | **56.4** | 237,218 → **35,714** (−84.9%, 3,862 probes) |
| **OVO-Timing** (Mean F1) | 42.14 / 41.6 | **45.60** | 44.7 | 15,982 → **9,362** (−41.4%, 8,572 probes) |
| **ViSpeak** (Score / 5) | 3.00 / 2.87 | **3.24** | 3.22 | 5,417 → **2,436** (−55.0%, 1,683 probes) |
| **OVO-Bench** (Overall %) | 72.1 | 72.1 | 72.0 | 76.7% (4B) / 22.1% (Omni AV) caption calls |
| **StreamingBench** (%) | 86.9 | 86.4 | 86.3 | 83.5% (4B) / 20.8% (Omni AV) caption calls |
| **OVBench** (%) | 66.8 | 64.6 | 64.8 | 19.7% input frames retained |
| **ODV-Bench** (%) | 71.3 | **72.7** | 72.6 | 52.5% input frames retained |

*Source: StreamFork paper (arXiv:2612.41453), Table 2 (pp. 7–8), Table 6 (p. 10), and Figure 6 (p. 10). Published baseline rows in Table 2A come from Zeng et al. (2026); OmniMMI-PA 50.5%, OVO-Timing 42.14, and ViSpeak 3.00 are the authors' local OneStreamer-4B replays.*

Two workload patterns explain why call savings vary by more than 50 percentage points across tasks:

- **One-shot alerts vs. repeated event counting.** On `OmniMMI-PA`, the visual 4B monitor verifies alerts itself with L2, dropping early replies from **64 to 37** and slashing OneStreamer-4B calls from **29,955 to 171** (−99.4%; even stopping the baseline after its first reply saves **98.9%**). On `OVO-Timing`, where repeated actions can stay on screen across ticks, probes make up **8,572 of 9,362** remaining calls (**91.6%**), capping total call savings at **41.4%**.
- **Prompt interface sensitivity on general responders.** Swapping OneStreamer-4B for a frozen `Qwen3-Omni-30B-A3B` responder (Table 2C and Table 8) raised OmniMMI-PA from **49.5%** (forced reply prefix) to **70.0%** with a native chat prompt, and PVQA from **38.17 to 51.84**—but the unrestricted native prompt generated **8.51×** more output tokens on PVQA (1,753,897 vs. 206,210) and sent **19,251** out-of-window replies. Capping native output to the forced-prefix token budget cut PVQA back to **41.62** and OmniMMI-PA to **58.5%**, showing how much of the raw System 2 score depends on verbosity rather than monitor timing alone.

### Audio in streaming video reasoning: when sound helps and when it hurts {#audio-tradeoffs}

Adding the 16 kHz audio stream to the frozen **Qwen3-Omni-30B-A3B** monitor delivers strong gains under controlled false-alarm budgets, yet produces mixed or uncertain results on open-ended benchmarks when the downstream responder cannot hear audio or fires more frequently.

1. **Controlled episode detection (clear win).** Across 3,760 local decisions and 622 positive episodes matched at three false alarms on 338 negatives (Table 5), `Video + Audio` beat `Video` alone on every metric: audio-visual conflict detection rose from **53.4% to 67.4%**, user rules from **79.9% to 88.9%**, Trigger from **62.7% to 67.1%**, timely first alerts jumped from **44.9% (279) to 64.8% (403)**, and early alerts dropped from **47 to 17**. Swapping in mismatched audio across 200 positive episodes lowered in-window onset detection from **93% to 78%**, confirming genuine cross-modal grounding.
2. **Unconstrained PVQA and OmniMMI-PA replays (noisy tradeoff).** On `OmniMMI-PA`, adding audio lifted accuracy from **68.0% to 73.0%** while increasing responder calls from **156 to 182** (+10 timely alerts, +15 early alerts). On `PVQA` (where the OneStreamer-4B responder receives video and subtitles but no audio), mean PAUC rose by **+0.69 points** (55.74 → 56.43: `WEB` +2.96, `TV` +1.59, `EGO` 0.00, `VAD` **−1.79**), with a paired 95% confidence interval of **[−0.13, +1.49]** crossing zero—while triggering **4,102 extra responder calls** (2,541 on `TV` alone).
3. **Monitor-only audio and 1 Hz over-checking on X-Stream Forward (regression).** On `X-Stream Forward`'s 803 questions with sound (Appendix D.2, Table 9), running decisions every second with audio given *only* to the monitor lowered the score from **5.06 to 4.46**; passing audio to the responder as well lifted it to **5.55**. Even more revealing, moving `X-Stream Forward` (1,978 questions, Table 10) from a 6-slot schedule tied to onset (**22.88** for StreamFork vs. **39.14** for uniform slot draws) to live **1 Hz** checking turned **443 of 574** timely replies into early replies, collapsing StreamFork to **5.69**—below a trivial fixed 5-second delay (**12.00**). That failure highlights an unsolved timing hazard for continuous proactive assistants: every extra pre-onset check is another chance to close a one-shot request prematurely.

## Online video understanding latency: shared encoding vs AV-Fork packing and 500 ms budgets {#online-video-understanding-latency}

In **online video understanding** benchmarks on one NVIDIA H20 GPU (bfloat16), sharing frame encoding delivers StreamFork's **8.36×** monitor speedup at 16 watches, whereas AV-Fork's packed-suffix Triton kernel matches padded batching on uniform prompts and shines mainly when branch prompt lengths are heavily skewed; end-to-end PVQA latency drops **3.53×** to **296.6 ms**, yet **21.66%** of updates still overrun a 500 ms frame interval.

<img src="/images/streaming-video-reasoning-streamfork/monitor-scaling.webp" alt="Two-panel NVIDIA H20 latency chart: panel (a) shows Ring-256 monitor update time dropping 8.36x from 1,885.4 ms with separate encodings to 225.6 ms with shared AV-Fork at 16 watches (+100.2 MiB peak VRAM); panel (b) shows Ring-1024 unequal-length branch reads where AV-Fork beats padded batching by 2.22x at 32 branches and saves 1.52 GiB peak VRAM at 64 branches" width="1438" height="488" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Isolating the two sources of monitor speedup on one NVIDIA H20 (bfloat16): (a) shared encoding across K watches plus L2 and WriteGate cuts monitor time 8.36× at K = 16; (b) with KV already shared over a 1,110-token prefix, AV-Fork packing beats padded batching by 2.22× at 32 branches when one 195-token rule runs beside short watches, saving 1,553 MiB (1.52 GiB) peak VRAM at B = 64. Source: StreamFork paper (arXiv:2612.41453), Figure 7 (p. 11).*

Separating those two mechanisms prevents misattributing where the latency win actually lives:

- **Shared encoding drives the 8.36× concurrency headline.** With `K = 16` watches plus L2 and WriteGate (18 total branches, `Ring-256`), encoding each update once instead of per branch drops monitor time from **1,885.4 ms to 225.6 ms** while adding only **100.2 MiB** of peak VRAM from `K = 1` to `K = 16`.
- **AV-Fork packing beats padded batching only under skewed prompt lengths.** When both methods already share the KV cache across 16 similar-length watches, padded batching (**226.2 ms**) and AV-Fork (**216.9 ms**) are within 4%. Introducing a single **195-token** user rule beside `B − 1` short watches forces padded batching to pad every row to 195 tokens; there, AV-Fork cuts median read time from **675.2 ms to 303.7 ms** (**2.22×**) at `B = 32` and **2.10×** at `B = 64` while saving **1,553 MiB (1.52 GiB)** of peak VRAM.
- **Public benchmarks barely exercise concurrency.** Replaying 370 requests across 170 videos from `OVO-CRR`, `PVQA`, and `ViSpeak` (Appendix C.2, Figure 10), shared encoding saved only **2,440 of 157,998** encodings (**1.54%**), and **95.4%** of overlapping updates (2,298 of 2,409) had just two active questions (`K = 2`), where padded batching (**130.3 ms**) and AV-Fork (**131.1 ms**) tied on `PVQA` monitor reads.

<img src="/images/streaming-video-reasoning-streamfork/pvqa-service-time.webp" alt="End-to-end PVQA service time comparison over 6,197 updates on one NVIDIA H20: OneStreamer-4B averages 1,046.8 ms (P50 852.8 ms, P95 1,909.9 ms, 90.19% over 500 ms), StreamFork padded batch averages 295.3 ms (P50 103.6 ms, P95 1,193.5 ms, 21.67% over 500 ms), and StreamFork AV-Fork averages 296.6 ms (P50 104.2 ms, P95 1,217.0 ms, 21.66% over 500 ms)" width="1467" height="290" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*End-to-end ProactiveVideoQA service time across 6,197 updates (103 requests, 51 videos, 32-turn history, excluding frame loading, queueing, and judging): both StreamFork readers cut mean latency 3.53× and push median time well below 500 ms, while serial System 2 replies keep P95 above 1.19 s and 21.66% of updates over the 500 ms frame interval. Source: StreamFork paper (arXiv:2612.41453), Figure 8 (p. 11).*

Cutting silent-frame waiting shrinks median latency, while serial reply generation still governs the tail. StreamFork pulls median (`P50`) update time from **852.8 ms** down to **104.2 ms** (well inside a 2 Hz / 500 ms stream) and reduces responder calls from **10,066 to 1,975** (including 252 probes) while delivering more replies (**1,723 vs. 1,527**). Because System 2 generation still executes serially on the same GPU whenever an update triggers a reply, `P95` sits at **1,217.0 ms** (**1,193.5 ms** for padded batching) and **21.66%** of ticks still exceed 500 ms—before adding real-world frame decoding or request queueing delay. Production video pipelines facing similar tail spikes (see [GPT Live 1.2's real-time video API limits](/tutorials/gpt-live-1-2/)) have to decouple System 2 generation onto an asynchronous worker or separate GPU so a slow spoken reply never stalls System 1's ring ingestion.

## StreamFork open-source code status and deployment limits {#streamfork-code-status-limits}

StreamFork's open-source code and LoRA monitor adapters are **not yet downloadable** (verified December 27, 2026): the project page linked in the paper (`omnijev.github.io/StreamFork/`) returns **HTTP 404**, and [github.com/OmniJev/StreamFork](https://github.com/OmniJev/StreamFork) (Apache-2.0) holds only README translations, license notices, and demo media marked **"Code coming soon"**.

Inspecting the repository tree (`29` entries, last pushed December 24, 2026) confirms that neither the `src/` package, the block-sparse Triton AV-Fork Attention kernel, nor the trained `Qwen3-VL-4B` / `Qwen3-Omni-30B-A3B` LoRA adapters have been uploaded yet. The README documents the planned software stack and CLI surface for once code lands:

- **Target runtime:** Python 3.10+, PyTorch 2.6–2.8, Transformers 4.57.6, CUDA BF16 (`--device cuda:0`, defaulting to CPU FP32).
- **Planned offline verification and CLI:** `python -m streamfork demo` (replaying two requests on one clip), `python -m streamfork verify --report` (checking saved benchmark scores for Tables 2 and 8 without GPU weights), and `streamfork run --watch ... --arch omni --audio --write --responder ...`.
- **Unrelated name collision:** Searching bare `streamfork` returns `streamfork.com`, an unrelated commercial browser video-downloader extension; teams tracking the NUS/Oxford research release should follow `OmniJev/StreamFork` or arXiv `2612.41453` directly.

For teams building live streaming assistants today before those weights drop, three design choices from StreamFork can be adopted immediately inside existing inference stacks (alongside the broader serving patterns cataloged in our [research archive](/)):

1. **Separate waiting from answering first.** Replacing autoregressive control-token polling with a frozen-head 0-decode option classifier (`Silent / Precursor / Onset` plus a CUSUM accumulator and cooldown) removes the majority of System 2 calls even before custom attention kernels enter the picture.
2. **Share the media encoding pass before optimizing suffix attention.** Unless your live stream runs dozens of concurrent rules with heavily skewed prompt lengths (e.g., 200-token compound policies beside short watches), shared-KV padded batching captures almost the entire concurrency speedup with standard PyTorch kernels.
3. **Run System 2 asynchronously and match audio modalities end to end.** Serial responder calls on the monitor's GPU still push over one in five updates past a 500 ms frame interval, and feeding audio only to the monitor without exposing it to the responder degraded 1 Hz performance on `X-Stream Forward`.

## References {#references}

1. You Qin, Bobo Li, Roger Zimmermann, and Hao Fei (NUS & University of Oxford). *StreamFork: Ultra-Fast Parallel Streaming Video Reasoning*. arXiv:2612.41453v1, December 24, 2026. [https://arxiv.org/abs/2612.41453](https://arxiv.org/abs/2612.41453)
2. You Qin et al. *StreamFork Full Manuscript (PDF, 31 pp., 19 figures, 14 tables)*. arXiv:2612.41453, December 24, 2026. [https://arxiv.org/pdf/2612.41453](https://arxiv.org/pdf/2612.41453)
3. OmniJev. *StreamFork GitHub Repository (Apache-2.0, README & demo assets; code pending as of December 27, 2026)*. [https://github.com/OmniJev/StreamFork](https://github.com/OmniJev/StreamFork)
4. Guangxuan Xiao et al. *Efficient Streaming Language Models with Attention Sinks (StreamingLLM)*. ICLR 2024 / arXiv:2309.17453. [https://arxiv.org/abs/2309.17453](https://arxiv.org/abs/2309.17453)
5. E. S. Page. *Continuous Inspection Schemes (CUSUM)*. Biometrika, 41(1/2):100–115, 1954. [https://doi.org/10.1093/biomet/41.1-2.100](https://doi.org/10.1093/biomet/41.1-2.100)



