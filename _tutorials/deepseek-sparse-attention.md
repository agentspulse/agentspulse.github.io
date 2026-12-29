---
layout: article-sky
article_variant: research-review
lang: en
title: "DeepSeek Sparse Attention Architecture: Why the Shared Indexer Drops Copying-Head Tokens"
seo_title: "DeepSeek Sparse Attention: Shared Indexer & Copying Heads"
description: "How DeepSeek Sparse Attention's shared indexer works, why copying accuracy drops 20–30 points at flat perplexity, and what a 24-head fix recovers."
keywords: "deepseek sparse attention, deepseek dsa indexer, sparse attention, sparse attention vs dense attention, deepseek sparse attention explained"
tags: [deepseek, sparse-attention, long-context, llm-architecture, kv-cache, benchmarks]
categories: [frontier-research]
permalink: /tutorials/deepseek-sparse-attention/
thumbnail: "/images/deepseek-sparse-attention/cover.png"
og_image: "/images/deepseek-sparse-attention/cover.png"
date: 2026-12-29
last_modified_at: 2026-12-29
author_name: "AgentsPulse Editorial Team"
cover_alt: "Four-stage token selection schematic comparing dense attention, per-head top-k, ideal shared top-k, and a trained DeepSeek Sparse Attention indexer missing a copying head's red-outlined token"
cover_width: 1297
cover_height: 1002
zoomable_images: true
review_eyebrow: "Long-Context Architecture & Benchmark"
research_scope: "Das & Datta (NYU, arXiv:2612.40731v1, Dec 24, 2026), DeepSeek-V3.2 (arXiv:2512.02556), Zhang & Chen (arXiv:2611.21917, Nov 2026), and Wang & Ma FlashAdapter-KV (arXiv:2612.39343, Dec 2026)"
scope_note: "All Qwen3-1.7B and Qwen3-0.6B accuracy numbers come from Das & Datta's reproduction of DeepSeek's Stage-1 indexer training on frozen GQA models (3 seeds, 100 prompts per test). Stage-2 joint sparse training on MLA backbones such as production DeepSeek-V3.2 was not run in that study and is contrasted via Zhang & Chen (2026)."
dek: "In NYU's controlled tests of DeepSeek Sparse Attention indexers trained on frozen Qwen3 models, sharing one token set across heads and imperfect indexer mimicry cut copying accuracy by 30 and 21 points under look-alike distractors—while held-out perplexity moves by just 0.01."
key_takeaways:
  - "DeepSeek Sparse Attention (DSA) places a lightweight learned indexer before each attention layer so every head in the layer reads the same top-k historical tokens."
  - "On Qwen3-1.7B at 8K context (k=256, 3.1% budget) with 128 look-alike distractors, per-head top-k stays within 5 points of dense attention (0.880 vs. 0.926), shared selection drops 29.7 points (to 0.584), and the trained indexer drops another 21.2 points (to 0.371)—even though perplexity stays at 3.86 vs. 3.85."
  - "At equal distinct tokens read per layer, one shared set matches or beats per-head selection because per-head top-k unions read ~7x more distinct tokens, validating DSA's decode-bandwidth choice."
  - "The indexer's imitation errors concentrate on 24 induction and retrieval heads (5% of 448 heads): letting only those heads append 32 of their own top tokens adds under 11% reads and beats an equal-read larger shared set by 12.8 points (0.562 vs. 0.434)."
  - "These measurements isolate Stage-1 frozen-backbone GQA distillation; independent tests on fully Stage-2 trained DeepSeek-V3.2 report zero loss on multi-key retrieval, while another frozen-GQA distillation study reproduces the same minority-head starvation."
article_toc:
  - id: "deepseek-dsa-indexer-architecture-how-shared-top-k-selection-works"
    label: "DSA Indexer Architecture"
  - id: "sparse-attention-vs-dense-attention-budget-sharing-and-imitation-benchmarks"
    label: "Dense vs. Sparse Benchmarks"
  - id: "shared-sparse-attention-vs-per-head-selection-memory-traffic-and-head-level-losses"
    label: "Memory Traffic & Head Losses"
  - id: "deepseek-sparse-attention-copying-heads-fix-targeted-top-k-vs-larger-shared-budgets"
    label: "24-Head Targeted Fix"
  - id: "deepseek-sparse-attention-stage-1-vs-stage-2-limits-gqa-distillation-and-mla-models"
    label: "Stage-1 vs. Stage-2 Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/mflashkv-ssd-kv-cache/"
    title: "MFlashKV SSD KV Cache: Architecture, Benchmarks, and Open-Source Scope"
    description: "How unadapted sparse-attention indexers collapse RULER-32K multi-key retrieval from 81.8% to 32.8%."
  - url: "/tutorials/glm-5-4-loop-transformer/"
    title: "GLM-5.4 Loop Transformer: How Z.ai Runs 28 Layers Twice"
    description: "Production reuse of top-2,048 sparse-attention indexer selections across recurrent passes."
  - url: "/tutorials/minimax-m4-benchmark/"
    title: "MiniMax M4 Benchmark: MSA2 SSD Offload & Open Weights"
    description: "How MiniMax Sparse Attention 2 shares a single KV head and 16-token block indexer across 128 query heads."
---

Sharing one learned token set across every attention head in a layer cuts **DeepSeek Sparse Attention** copying accuracy in half under heavy look-alike distractors—while leaving held-out perplexity virtually unchanged at **3.86 vs. 3.85**. In a December 24, 2026 study ([arXiv:2612.40731](https://arxiv.org/abs/2612.40731)), NYU researchers Rivujit Das and Srirupa Datta reproduced DeepSeek's first-stage indexer training on frozen Qwen3-1.7B and Qwen3-0.6B checkpoints to separate three failure sources: a small token budget, cross-head sharing, and imperfect imitation by the trained indexer. At 8K context with a 3.1% budget (`k=256`, matching DeepSeek-V3.2's `2,048 / 64K` ratio), cross-head sharing cost **29.7 points** and indexer imitation cost another **21.2 points** on a 128-distractor induction task, while RULER variable tracking lost **23.8 points** to imitation even with zero distractors.

Launch notes and kernel docs explain DeepSeek Sparse Attention through FLOP savings and perplexity, leaving out what happens to specialized attention heads under distractor pressure. DSA—introduced in [DeepSeek-V3.2](https://arxiv.org/abs/2512.02556), adopted by GLM-5, and carried into a variant in DeepSeek-V4—wins on decode bandwidth precisely because every head in a layer reads one shared cache subset. The NYU diagnostic shows both why that bandwidth choice holds up at equal memory traffic and where Stage-1 distilled indexers quietly drop the exact tokens needed by a tiny 5% subset of induction and retrieval heads. This breakdown sits alongside our [DeepSeek research and infrastructure hub](/topics/deepseek/) and broader [frontier AI research archive](/).

<img src="/images/deepseek-sparse-attention/cover.png" alt="Four-stage token selection schematic comparing dense attention, per-head top-k, ideal shared top-k, and a trained DeepSeek Sparse Attention indexer missing a copying head's red-outlined token" width="1297" height="1002" loading="eager" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 1 from Das & Datta (2026): four selection regimes on four heads, ten earlier tokens, and budget k=3. Stepwise drops isolate budget cost (a→b), sharing cost (b→c), and imitation cost (c→d), where the trained indexer misses the red-outlined token needed by copying head h1. Source: [arXiv:2612.40731](https://arxiv.org/abs/2612.40731).*

## DeepSeek DSA indexer architecture: how shared top-k selection works

The **DeepSeek DSA indexer** sits ahead of each attention layer, scores every earlier token `s` for query `t` with a small ReLU dot-product network, and hands the exact same top-`k` token indices to every attention head in that layer. Each attention head then renormalizes its softmax probabilities strictly over that shared set `S_t`.

For query position `t` and historical position `s <= t`, the indexer computes a scalar relevance score across `H_I` lightweight indexer heads:

```text
I[t, s] = sum_{j=1..H_I} w[t, j] * ReLU( q_I[t, j] · k_I[s] )
```

Here `q_I[t, j]` and gating weights `w[t, j]` come from token `t`, while a single compact key vector `k_I[s]` comes from earlier token `s`. Because `H_I` and vector dimensions stay small—in Das & Datta's reproduction, `H_I = 8` heads with 64-dimensional queries and keys where half the dimensions carry rotary positional encoding (similar to the [partial RoPE dimension split](/tutorials/rotary-position-embedding/) examined in long-context models)—scoring the full prefix costs far less than running dense multi-head attention.

DeepSeek trains this indexer in two stages:

1. **Stage 1 (frozen-backbone distillation).** The base model stays frozen while the indexer learns to match the layer's full attention summed across all `H` heads and normalized into a single distribution `p[t, s] = sum_h a_h[t, s] / sum_{s', h} a_h[t, s']`, minimizing `KL(p[t, ·] || softmax(I[t, ·]))`. No gradients flow back into the backbone.
2. **Stage 2 (joint sparse training).** Sparse attention is turned on and both the backbone and indexer continue training together so the model can adapt to its own token selector.

Das & Datta isolate where Stage-1 sparse attention loses accuracy by running four selections on identical prompts, with all layers sparse simultaneously so downstream layers see upstream sparse outputs just as in deployment:

| Selection Regime | How `k` Tokens Are Chosen | Failure Source Isolated |
|---|---|---|
| **Dense** | Every head reads every earlier token | Full-attention reference |
| **PerHead** | Each head keeps its own top-`k` most-attended tokens | **Budget cost** (`Dense − PerHead`) |
| **Summed** | All heads share the top-`k` tokens of summed full attention `p[t, s]` | **Sharing cost** (`PerHead − Summed`) |
| **Indexer** | All heads share the top-`k` tokens picked by the trained DSA indexer | **Imitation cost** (`Summed − Indexer`) |

The tension lives in `p[t, s]`. Specialized heads—such as **induction heads**, which match the current token against an earlier copy and read the following token, and **retrieval heads**, which pull a specific earlier fact into the output—make up only a small slice of a layer. A token that matters critically to one copying head contributes only that head's share to the layer sum, leaving it exposed once distractors crowd the budget or a small indexer approximates the sum imperfectly.

<p><strong>Testing long-context models side by side.</strong> Because copying and variable-tracking regressions show up differently across sparse-attention architectures and dense frontier checkpoints, teams running multi-model long-context evals across DeepSeek, Qwen, Claude, GPT, and Gemini endpoints often route requests through a unified gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=deepseek-sparse-attention"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> as an option.</p>

## Sparse attention vs dense attention: budget, sharing, and imitation benchmarks

Comparing **sparse attention vs dense attention** on Qwen3-1.7B-Base at 8K context (`k=256`, 3.1% of the window) reveals a sharp split by task structure: on single-key needle retrieval, every sparse selection scores **1.00**, whereas on 128-distractor induction, cross-head sharing costs **29.7 points** and indexer imitation costs another **21.2 points**, cutting accuracy from **0.926** (Dense) to **0.371** (Indexer).

Das & Datta trained three random-seed indexers per setting on frozen **Qwen3-1.7B-Base** (28 layers × 16 heads = 448 heads) over 6,000 steps of 8,192-token windows (~49M tokens drawn from the books, arXiv, and GitHub subsets of SlimPajama-6B, reaching a final held-out KL divergence of **0.13**). Every evaluation ran on 100 fresh prompts embedded in PG-19 test-set book text, with paired bootstrap confidence intervals (97.5% intervals when a single test evaluates both sharing and mimicry to keep a joint 95% level).

Three tasks probe different positional demands:

- **Induction (multi-position copying):** A random 32-token target sequence appears once between 5% and 60% into the text and repeats at the end; accuracy measures exact next-token prediction across all 31 continuation positions. Distractors (`D`) are additional random 32-token sequences sharing no tokens with the target—16 distractors fill 6% of an 8K prompt and 128 fill 50%.
- **RULER Variable Tracking (multi-position chaining):** Five sequential assignments (such as `X=5, Y=X`) spread through the filler with zero synthetic distractors, testing whether the model reproduces all five variable names.
- **RULER Single-Key Needle (single-position lookup):** One hidden key-value magic number requiring exact digit reproduction.

| Task, Distractors (`D`) | Budget (`k`) | Dense | PerHead | Summed | Indexer Mean (3-Seed Range) | Imitation Loss (`Summed − Indexer`, 95% CI) |
|---|---:|---:|---:|---:|---:|---:|
| Induction, `D=0` | 256 | 0.967 | 0.958 | 0.945 | 0.915 (0.90–0.93) | +0.030 [0.023, 0.039] |
| Induction, `D=16` (6% input) | 256 | 0.966 | 0.958 | 0.942 | 0.883 (0.86–0.92) | +0.058 [0.046, 0.071] |
| Induction, `D=128` (50% input) | 128 | 0.926 | 0.771 | 0.405 | 0.189 (0.15–0.22) | +0.215 [0.187, 0.245] |
| Induction, `D=128` (50% input) | 256 | 0.926 | 0.880 | 0.584 | 0.371 (0.32–0.45) | +0.212 [0.184, 0.242] |
| Induction, `D=128` (50% input) | 512 | 0.926 | 0.912 | 0.850 | 0.702 (0.61–0.83) | +0.148 [0.125, 0.173] |
| RULER Variable Tracking, `D=0` | 256 | 0.846 | 0.838 | 0.752 | 0.514 (0.49–0.55) | +0.238 [0.201, 0.275] |
| RULER Needle, `D=0` | 256 | 0.990 | 1.00 | 1.00 | 1.00 | 0.000 |

*Table 1 data from Das & Datta (2026), Qwen3-1.7B-Base at 8K context, 100 prompts per row. Under the joint 97.5% CI for Induction `D=128, k=256`, sharing loss is +0.297 [0.248, 0.346] and imitation loss is +0.212 [0.179, 0.246].*

<img src="/images/deepseek-sparse-attention/sharing-vs-imitation-loss.png" alt="Line chart showing induction accuracy lost to sharing and to indexer imitation on Qwen3-1.7B at 8K context as distractor share grows from 0% to 50% for budgets k=256 and k=512" width="1263" height="749" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 2 from Das & Datta (2026): accuracy lost to sharing (PerHead vs. Summed) and imperfect imitation (Summed vs. Indexer) on 8K induction as look-alike distractors grow from 0% to 50% of the prompt. Shaded bands show 95% confidence intervals across 100 prompts, averaged over three indexer seeds. Source: [arXiv:2612.40731](https://arxiv.org/abs/2612.40731).*

Two control checks rule out narrow interpretations of the 8K Qwen3-1.7B numbers:

- **The summed target formula works as intended.** Replacing `Summed` with **Max** (ranking each token by the highest single-head attention weight) or **Quota** (splitting the `k` budget evenly across heads) lands within **2 points** of `Summed` on 128-distractor induction. Under exact full attention, copying heads concentrate probability mass so sharply that `Summed` preserves their top tokens reliably; the drop happens because the shared budget fills up once look-alike sequences draw competing attention.
- **The loss holds across context lengths and model sizes.** Indexers trained only at 8K break at 16K, so the authors continued training each seed for 1,500 steps on 16,384-token windows (~25M additional tokens). On 16K with `D=128`, sharing costs **38.7 points** (97.5% CI [0.341, 0.432]) and imitation costs another **10.9 points** ([0.072, 0.148]). On smaller **Qwen3-0.6B-Base** at 8K (`D=128`), both costs shrink yet remain statistically clear: **10.7 points** for sharing ([0.084, 0.133]) and **7.1 points** for imitation ([0.047, 0.097]).

### Why perplexity and single-needle tests miss sparse-attention failures

Standard evaluation gates overlook both failure modes. On held-out 8K text, the three trained indexers achieve **3.86 perplexity** against **3.85** under `Summed`—a 0.01 gap—and on held-out 16K text they post **4.91–4.94** against `Summed`'s **4.96** at `k=256`. Because perplexity averages cross-entropy over every token in a document, routine local predictions drown out the handful of positions where long-range copying decides correctness—the same averaging effect that also makes [held-out pretraining perplexity blind to post-training capability shifts](/tutorials/ai-singularity/).

Single-key needle tests fail as a gate for a different reason: locating one isolated fact requires keeping only a single earlier token in the top-256 budget, so even an imperfect selector scores **1.00**. Once a task requires holding multiple earlier links at once—whether five assignments in RULER variable tracking (`0.514` vs. `0.752` under `Summed`, with zero distractors) or 32-token pattern copying amid same-format distractors—perplexity and single-needle pass rates stop predicting task accuracy.

## Shared sparse attention vs per-head selection: memory traffic and head-level losses

At equal memory traffic, one shared token set matches or beats per-head selection—confirming why DSA shares a single set per layer for memory-bound decoding—while the trained indexer's extra accuracy drop falls disproportionately on **24 induction and retrieval heads** (5% of Qwen3-1.7B's 448 heads).

Table 1 compares `PerHead` and `Summed` at the same per-head budget (`k=256`), which hides a large bandwidth gap. When each of the 16 heads in a layer chooses its own 256 tokens, their union spans roughly **7× `k` distinct tokens** per layer—forcing the GPU to fetch seven times as many distinct KV entries from HBM. When Das & Datta plot accuracy against **distinct tokens read per query** on a separate 100-prompt evaluation, the ranking flips: a shared set of `k=1,024` already beats `PerHead` at `k=256`, and a shared set matched to the per-head union recovers full accuracy at both 8K and 16K context.

<img src="/images/deepseek-sparse-attention/equal-memory-traffic-accuracy.png" alt="Two-panel line chart comparing induction accuracy with 128 distractors against distinct tokens read per layer at 8K and 16K context for one shared set versus per-head selection" width="1265" height="685" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 3 from Das & Datta (2026): induction accuracy with 128 distractors versus distinct tokens read per layer at (a) 8K and (b) 16K context. At matched KV-cache traffic, one shared set matches or exceeds per-head top-k. Source: [arXiv:2612.40731](https://arxiv.org/abs/2612.40731).*

That bandwidth result explains why production systems across the industry—including [MiniMax Sparse Attention 2 (MSA2)](/tutorials/minimax-m4-benchmark/) with its 128 query heads sharing one KV head and [GLM-5.4's reused top-2,048 sparse-attention indices](/tutorials/glm-5-4-loop-transformer/)—converge on shared layer-level or group-level token selection. In Table 1, sharing loses accuracy only because fixing `k=256` cuts each head's effective token coverage relative to a 7× wider per-head union; per byte of memory traffic, sharing carries zero penalty.

The trained indexer's **imitation loss**, by contrast, is head-selective. Before any sparse run, Das & Datta labeled all 448 heads in Qwen3-1.7B-Base under full attention on separate calibration data: **15 induction heads** (induction score >= 0.3), **19 retrieval heads** (retrieval score >= 0.1 on 50 needle prompts at 4K), and **6 previous-token heads** (score >= 0.5), with overlap leaving **24 unique induction and retrieval heads** (~5% of the model). In an exploratory tracking pass across induction answer positions (ignoring the first-token attention sink), `Summed` kept **over 99%** of every head type's single most-attended token even at 128 distractors. The trained indexer kept **91–92%** of top tokens for majority heads, while falling to **71–77%** for induction and retrieval heads. Measuring the exact token required to answer the task showed an even steeper cliff: the indexer kept it at **42–50%** of answer positions versus **79%** under `Summed`.

<img src="/images/deepseek-sparse-attention/head-type-token-retention.png" alt="Two-panel line chart showing top-token retention rate at induction answer positions across 0, 16, and 128 distractors for induction, retrieval, and other heads under ideal shared selection versus the trained DSA indexer" width="1257" height="684" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Figure 4 from Das & Datta (2026, exploratory analysis): fraction of answer positions where each head type's most-attended token (excluding token 0) survives at 8K, k=256. Under the trained indexer, retention drops sharply for induction and retrieval heads at 128 distractors while remaining above 90% for other heads. Source: [arXiv:2612.40731](https://arxiv.org/abs/2612.40731).*

To verify that missing these tokens causes the accuracy collapse, the authors ran a causal restoration test on 100 fresh prompts (`8K, k=256, D=128`), letting one subset of heads choose their own `k` tokens while all remaining heads kept the trained indexer's shared set:

| Selection Configuration (`8K, k=256, D=128`) | Induction Accuracy | Share of `Indexer → Summed` Gap Recovered |
|---|---:|---:|
| Trained `Indexer` (baseline) | 0.387 | 0% |
| `Indexer` + 15 random heads choose own `k` | 0.377 | 0% (below baseline) |
| `Indexer` + 15 induction heads choose own `k` | 0.485 | 45% (+10.8 pp vs. random, 97.5% CI [0.083, 0.134]) |
| `Indexer` + 19 retrieval heads choose own `k` | 0.501 | 53% |
| `Indexer` + all 24 induction & retrieval heads choose own `k` | 0.514 | **59%** |
| `Summed` (ideal shared set) | 0.604 | 100% |
| `PerHead` (all 448 heads choose own `k`) | 0.879 | — |

*Table 2 data from Das & Datta (2026), mean of three trained indexers across 100 fresh prompts; random-head control averaged over three draws from the same layers.*

Giving just 5% of heads their own selections recovers **59%** of the indexer's imitation gap while 15 layer-matched random heads recover nothing—pinpointing copying-head token drops as the primary causal driver of the indexer's extra loss.

## DeepSeek Sparse Attention copying heads fix: targeted top-k vs larger shared budgets

Letting only the **24 copying heads** append **32 of their own top tokens** to the shared set raises 128-distractor induction accuracy to **0.562** against **0.434** for an equal-read larger shared set (`k'=284`)—a **+12.8-point** gain (95% CI [0.105, 0.151]) at under **11%** extra token reads.

Full restoration (`k=256` per restored head) is costly for serving because 24 heads reading up to 256 private tokens apiece can add up to **86%** more KV reads across the model. Das & Datta instead append a tiny private tail `k_s` strictly to the 24 induction and retrieval heads while keeping the shared indexer set intact for all 448 heads. To keep the comparison conservative, they spread the worst-case extra reads (`24 * k_s` tokens, ignoring overlap with the shared set) evenly across all 28 layers, yielding a matched shared-budget baseline of `k' = 256 + ceil(24 * k_s / 28)`:

| Extra-Read Strategy (`8K, D=128`) | Max Extra Reads Across 28 Layers | Matched Shared Budget (`k'`) | Induction Accuracy | Gain Over Equal-Read Shared Set |
|---|---:|---:|---:|---:|
| Enlarged shared set (`k'=284`) | +768 / 7,168 (<11%) | 284 | 0.434 | baseline |
| **Targeted fix (`k_s=32` on 24 copying heads)** | **<= +768 (<11%)** | — | **0.562** | **+12.8 pp** [0.105, 0.151] |
| Control (`k_s=32` on 24 random heads) | <= +768 (<11%) | — | 0.393 vs. 0.389 | no meaningful gain |
| Exploratory (`k_s=16` on 24 copying heads vs. `k'=270`) | <= +384 (<5.4%) | 270 | **0.581** vs. 0.407 | **+17.4 pp** (recovers **84%** of gap to `Summed`) |

Every one of the three indexer seeds improved under `k_s=32`, and the exploratory `k_s=16` run scored even higher (`0.581`), recovering **84%** of the gap to `Summed` at half the extra read ceiling. A few dozen private token slots are enough to keep look-alike distractors from evicting a copying head's key matches.

One serving caveat remains explicit in the paper's implementation: to pick those `k_s` private tokens, each of the 24 copying heads currently computes exact scores over all earlier tokens—the same full-prefix scan the indexer runs per layer, now repeated across 24 of the model's 448 heads (5.4%). Turning this diagnostic fix into a production serving kernel requires testing a lighter private scorer, such as the 4-bit head scorer evaluated in block-sparse repair work.

## DeepSeek Sparse Attention Stage-1 vs Stage-2 limits: GQA distillation and MLA models

Das & Datta's experiments measure **Stage-1 frozen-backbone distillation on small GQA models** (Qwen3-0.6B and Qwen3-1.7B), leaving open whether DeepSeek's **Stage-2 joint sparse training on Multi-Head Latent Attention (MLA)** closes the copying-head gap—and independent 2026 studies point to a sharp boundary between the two regimes.

Four concrete architectural differences separate the NYU benchmark from production checkpoints such as DeepSeek-V3.2 and [DeepSeek V4.1 Flash](/tutorials/deepseek-v4-1-flash-1214-benchmarks/):

1. **Stage-2 co-adaptation.** During DeepSeek's second training stage, sparse attention stays active while both the model weights and the indexer update together, with the indexer trained only on its selected tokens. Backbones can shift copying responsibilities or sharpen attention spikes to match what the indexer reliably retrieves.
2. **MLA vs. GQA.** Production DSA runs on Multi-Head Latent Attention, where every head in a layer already reads from one shared compressed latent KV cache. Qwen3 uses Grouped-Query Attention (GQA) with separate key-value groups, which can produce more divergent per-head key spaces when an indexer tries to collapse them.
3. **Model scale.** Larger checkpoints have more redundant copying circuits across layers; whether a 600B+ model loses 20–30 points or routes around dropped tokens via sibling heads has yet to be measured under this four-way protocol.
4. **Independent cross-checks on both sides.** In *Lost in a Few Heads* ([arXiv:2611.21917](https://arxiv.org/abs/2611.21917)), Wenhe Zhang and Boxing Chen showed that block-sparse selectors (InfLLM-V2, NOSA-8B, SeerAttention-R, NSA) suffer steep multi-key retrieval drops inside a few "blind" heads—for instance, fixing just 3 blind heads on MiniCPM4.1-8B lifted 64K multi-key retrieval from **54.1% to 97.5%**—yet reported that **DeepSeek-V3.2's fully trained indexer lost nothing** on their multi-key retrieval benchmark. Conversely, in *FlashAdapter-KV* ([arXiv:2612.39343](https://arxiv.org/abs/2612.39343)), YongShun Wang and Yong Ma distilled cross-head-collapsed shared keys onto a 100% frozen dense GQA backbone and independently observed the same failure, calling it the **Minority Spike-Head Starvation Paradox**: **82.44%** mean diffuse attention-mass recall paired with a collapse to **46.0%** on RULER-32K multi-needle retrieval. A similar unadapted-indexer cliff appeared in [MiniMax's MFlashKV study](/tutorials/mflashkv-ssd-kv-cache/), where enabling indexer changes without continued training dropped RULER-32K multi-key retrieval from **81.8% to 32.8%**.

| Regime | Backbone & Training Stage | Observed Retrieval / Copying Behavior | Source |
|---|---|---|---|
| **Frozen GQA + Stage-1 DSA indexer** | Qwen3-1.7B / 0.6B (frozen), KL to summed attention | −29.7 pp sharing, −21.2 pp imitation (`D=128`); −23.8 pp RULER var. tracking; perplexity Δ0.01 | Das & Datta (`arXiv:2612.40731`) |
| **Frozen GQA + cross-head collapsed keys** | 100% frozen dense GQA backbone, 50M-token distillation | 82.44% attention-mass recall, yet RULER-32K multi-needle collapses to 46.0% | Wang & Ma (`arXiv:2612.39343`) |
| **Block-sparse selectors (unrepaired)** | InfLLM-V2 / MiniCPM4.1-8B / Qwen3-8B SeerAttention-R | 3–18 blind heads drive multi-key drop (54.1% → 97.5% on MiniCPM4.1-8B after repair) | Zhang & Chen (`arXiv:2611.21917`) |
| **Full Stage-2 DSA on MLA** | Shipped DeepSeek-V3.2 checkpoint | Reported zero accuracy drop on Zhang & Chen's multi-key retrieval suite | Zhang & Chen (`arXiv:2611.21917`) |

For engineering teams retrofitting **sparse attention** onto dense checkpoints or auditing long-context models, three actions follow directly from this evidence:

- **Pair perplexity and single-needle checks with multi-position tests.** Add RULER variable tracking and same-format distractor copying (12.5%–50% distractor share) to your long-context eval gate, because copying-head failures hide behind a 0.01 perplexity delta.
- **Run the four-way decomposition (`Dense / PerHead / Summed / Indexer`) before tuning `k`.** A gap between `PerHead` and `Summed` calls for a larger shared `k` or wider cache bandwidth; a gap between `Summed` and `Indexer` responds far better to protecting the ~5% of induction and retrieval heads than to nudging shared `k` upward.
- **Budget for Stage-2 co-adaptation when converting dense GQA models.** Distilling a shared indexer onto frozen GQA weights starves minority copying heads unless you either run joint sparse continued training or reserve a small private token allowance (`k_s = 16–32`) for calibrated copying heads.

## References

1. Rivujit Das and Srirupa Datta (New York University), *Does Sparse Attention Fail the Heads That Copy?*, arXiv:2612.40731v1, December 24, 2026. [https://arxiv.org/abs/2612.40731](https://arxiv.org/abs/2612.40731)
2. DeepSeek-AI, *DeepSeek-V3.2: Pushing the Frontier of Open Large Language Models*, arXiv:2512.02556, December 2, 2025. [https://arxiv.org/abs/2512.02556](https://arxiv.org/abs/2512.02556)
3. Wenhe Zhang and Boxing Chen, *Lost in a Few Heads: Diagnosing and Repairing Block Selection in Sparse Attention*, arXiv:2611.21917v2, November 28, 2026. [https://arxiv.org/abs/2611.21917](https://arxiv.org/abs/2611.21917)
4. YongShun Wang and Yong Ma, *FlashAdapter-KV: Post-Training Cross-Layer Latent Indexing for SSD-Based Sparse Attention Serving*, arXiv:2612.39343, December 2026. [https://arxiv.org/abs/2612.39343](https://arxiv.org/abs/2612.39343)
5. Cheng-Ping Hsieh et al., *RULER: What's the Real Context Size of Your Long-Context Language Models?*, arXiv:2404.06654, 2024. [https://arxiv.org/abs/2404.06654](https://arxiv.org/abs/2404.06654)
