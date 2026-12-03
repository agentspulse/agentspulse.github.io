---
layout: article-sky
article_variant: research-review
lang: en
title: "Ergo Abliterated vs Ergo Uncensored: MXFP4 Architecture, MMLU Drift, and License Limits"
seo_title: "Ergo Abliterated vs Uncensored: MMLU Drift, SGLang & License"
description: "Ergo abliterated comparison: OpenUncensored vs mrfakename MMLU and Delta NLL drift, 39-layer BF16 wo editing on MXFP4 MoE, SGLang/LoRA setup, and Exhibit A."
keywords: "ergo abliterated, ergo uncensored, abliterated llm, abliterated llm api, abliterated llm models"
tags: [amazon-ergo, open-weight-models, abliteration, moe, ai-safety, sglang]
categories: [frontier-research]
permalink: /tutorials/ergo-abliterated/
thumbnail: "/images/ergo-abliterated/cover.png"
og_image: "/images/ergo-abliterated/cover.png"
date: 2026-12-03
last_modified_at: 2026-12-03
author_name: "AgentsPulse Editorial Team"
cover_alt: "Architecture diagram showing how abliteration edits only the 39 BF16 attention output projection tensors (wo) on layers 14 to 52 of Amazon Ergo while leaving all 256 MXFP4 routed experts and the sensitive shared expert untouched"
cover_width: 1600
cover_height: 829
zoomable_images: true
review_eyebrow: "Open-weight model & safety architecture review"
research_scope: "OpenUncensored/Ergo-Uncensored release post, README commit history (d16148f–c07bc3e), and LFS shard hashes; mrfakename/Ergo-Abliterated README and adapter_config.json; Amazon-FMR/Ergo LICENSE.md, config.json, and AWS product FAQ; Lyber ergo-abliterated docs; and explainx.ai's record of OrcaRouter's takedown, all verified December 3–4, 2026"
scope_note: "We did not run GPU inference on the 626 GB checkpoints ourselves. Shard-level byte identity (26 unchanged and 39 modified shards out of 65) and OpenUncensored's README commit diff were verified directly from the Hugging Face API; refusal counts, MMLU scores, and Delta NLL figures come from the respective authors' published evaluations."
dek: "Within hours of Amazon releasing Ergo (1.1T MoE, 626 GB MXFP4) on December 1, 2026, two public Ergo abliterated checkpoints appeared on Hugging Face—editing the exact same 39 BF16 attention tensors on layers 14–52 while leaving all 256 MXFP4 experts byte-identical. Yet head-to-head evaluations separate them sharply: OpenUncensored's strength-4 projection drops MMLU by 10 points (0.43 Delta NLL), whereas mrfakename's rank-2 LoRA keeps MMLU at 81.7% (0.07 Delta NLL) in a 5.12 MB adapter—all under an Amazon Acceptable Use Policy that already prompted OrcaRouter to pull its release."
key_takeaways:
  - "Both OpenUncensored/Ergo-Uncensored and mrfakename/Ergo-Abliterated edit only the 39 BF16 attention output projections (wo) on layers 14–52; Hugging Face LFS SHA-256 checks confirm 26 of the 65 weight shards remain byte-identical to Amazon-FMR/Ergo and none of the 256 MXFP4 routed experts are re-quantized."
  - "In mrfakename's head-to-head comparison, OpenUncensored's strength-4 edit incurs 0.43 Delta NLL drift and drops MMLU by 10.0 points (84.7% to 74.7%), while mrfakename/Ergo-Abliterated holds drift to 0.07 Delta NLL and 81.7% MMLU (-3.0 points) with 1/0 chat/thinking refusals."
  - "OpenUncensored's Hugging Face commit history shows its initial upload README (d16148f) listed 73.3% MMLU and 13/100 (thinking off) / 33/100 (thinking on) full answers, then changed those figures seven minutes later (140fab1) to 79.3% MMLU and 73/100 / 83/100 without modifying any weight files."
  - "Self-hosting full MXFP4 weights on 4x NVIDIA B300 requires SGLang's --moe-a2a-backend none flag on machines without RDMA to bypass DeepEP crashes; mrfakename also ships 5.12 MB LoRA adapters so existing Ergo hosts avoid a 626 GB re-download."
  - "Hosted abliterated LLM APIs from OpenUncensored ($1.10/$3.33 per million tokens) and Lyber ($1.10 fresh / $0.33 cached / $3.33 output) serve separate speculative-decoding builds at a 10–11% markup over Amazon Bedrock ($1.00/$3.00), and Lyber notes Inference.net zero-data-retention does not yet cover its route."
  - "Amazon Ergo Open-Weights License Exhibit A explicitly bars intentionally circumventing safety measures or model alignment—the clause OrcaRouter cited when voluntarily pulling its abliterated Ergo GGUF release—though OpenUncensored and mrfakename remained live as of December 4, 2026 with no public Amazon notice."
article_toc:
  - id: "ergo-abliterated-vs-ergo-uncensored-benchmarks"
    label: "OpenUncensored vs mrfakename Benchmarks"
  - id: "how-abliterated-llm-editing-works-on-mxfp4-moe"
    label: "39-Layer BF16 Attention Abliteration"
  - id: "how-to-run-ergo-abliterated-sglang-and-lora"
    label: "SGLang Self-Hosting vs 5.12 MB LoRA"
  - id: "abliterated-llm-api-pricing-openuncensored-vs-lyber"
    label: "Hosted API Pricing & ZDR Limits"
  - id: "amazon-ergo-license-exhibit-a-abliteration"
    label: "Amazon Ergo Exhibit A License Risk"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/amazon-ergo-benchmarks/"
    title: "Amazon Ergo Benchmarks vs Claude Opus 5.5"
    description: "Stock Amazon Ergo coding scores, Bedrock pricing, and Artificial Analysis cost-per-task limits."
  - url: "/tutorials/kimi-k3-1-pro/"
    title: "Kimi K3.1 Pro: Pricing, Benchmarks & License"
    description: "The 1M-context open-weight MoE alternative frequently paired with Ergo on uncensored routers."
  - url: "/tutorials/glm-5-3-nvfp4/"
    title: "GLM-5.3 NVFP4: Serving 4-Bit MoE Weights"
    description: "Practical memory, SGLang/vLLM serving flags, and benchmark trade-offs for 4-bit open-weight models."
---

Two public **ergo abliterated** checkpoints landed on Hugging Face within hours of Amazon Frontier Model Research releasing [Amazon Ergo](/tutorials/amazon-ergo-benchmarks/) on December 1, 2026—and both modify the exact same 39 BF16 attention output projections (`wo`) across layers 14 through 52 while leaving every one of Ergo's 256 4-bit MXFP4 routed experts untouched. Even though they target the identical layer slice of the 1.1-trillion-parameter (55B active) model, their quality trade-offs diverge sharply: in a side-by-side evaluation published on `mrfakename/Ergo-Abliterated`, `OpenUncensored/Ergo-Uncensored` drops MMLU by 10.0 points (`84.7%` to `74.7%`) with `0.43` ΔNLL distribution drift, whereas `mrfakename/Ergo-Abliterated` holds MMLU at `81.7%` (−3.0 points) with `0.07` ΔNLL drift and packages the entire modification into a 5.12 MB LoRA adapter alongside the 626 GB merged weights.

That split matters because **abliterated llm** edits on trillion-parameter MoE models take surprisingly little compute—OpenUncensored finished its entire direction search and screening in 32 GPU minutes on four NVIDIA B300s—yet aggressive orthogonalization degrades general reasoning well before anything looks wrong in refusal counts alone. At the same time, Amazon's December 1 Open-Weights License attaches an Exhibit A Acceptable Use Policy that forbids intentionally circumventing model alignment, prompting commercial router OrcaRouter to pull its own abliterated Ergo release within 48 hours while OpenUncensored, mrfakename, and Lyber's hosted API stayed online.

## Ergo abliterated vs Ergo Uncensored benchmarks: refusal rates, MMLU drop, and drift {#ergo-abliterated-vs-ergo-uncensored-benchmarks}

Between the two public checkpoints, `mrfakename/Ergo-Abliterated` cuts refusals to `1 / 0` (chat / thinking) while losing `3.0` MMLU points (`0.07` ΔNLL), whereas `OpenUncensored/Ergo-Uncensored` drops `10.0` MMLU points (`0.43` ΔNLL) in `mrfakename`'s head-to-head run. Neither variant has published independent DeepSWE or Terminal-Bench 4.0 coding scores yet, so MMLU retention, log-likelihood drift, and SQuAD 2.0 fabrication remain the only public indicators of capability preservation.

| Variant / Checkpoint | Distribution & Size | Refusals (Off / On) | MMLU Score | Drift (ΔNLL) | Source & Scope |
|---|---|---|---|---|---|
| `Amazon-FMR/Ergo` (base) | 65 MXFP4 shards (626.06 GB) | 100/100 off, 99/100 on (OU); 100 / 24 (mrfakename) | 83.0% (OU 300-Q); 84.7% (mrfakename) | 0.00 | Official base checkpoint; DeepSWE 74.2%, Terminal-Bench 4.0 46.2% (Amazon-reported) |
| `OpenUncensored/Ergo-Uncensored` | 65 shards (626 GB, 39 modified) + 2.57 MB `edit.pt` | 2/100 off, 0/100 on (OU); 3 / 0 (mrfakename) | 79.3% (OU current README; 73.3% initial commit); 74.7% (mrfakename) | 0.43 (mrfakename) | Self-reported 100-prompt set (temp 1.0, top-p 0.99); SQuAD 2.0 unanswerable: 25 vs 24 base |
| `mrfakename/Ergo-Abliterated` | 65 shards (626 GB, 39 modified) + 5.12 MB LoRA (Safetensors & GGUF) | 1 / 0 (chat / thinking) | 81.7% (−3.0 pts vs 84.7% base) | 0.07 | Author comparison table on `mrfakename/Ergo-Abliterated` README (eval harness scripts not published) |
| `lyber-ai/Ergo-UNCENSORED-MXFP4` | Gated HF repo + DSpark draft weights; hosted as `ergo-abliterated` | No public refusal benchmark | Not published | Not published | Serving-tuned build on Lyber's Ornn GPU workers (MXFP4 + FP8 KV + DSpark) |

<figure class="article-figure">
<img src="/images/ergo-abliterated/mmlu-drift-comparison.png" alt="Side-by-side horizontal bar chart comparing Amazon Ergo base (84.7% MMLU, 0.00 Delta NLL), OpenUncensored Ergo (74.7% MMLU, 0.43 Delta NLL), and mrfakename Ergo-Abliterated (81.7% MMLU, 0.07 Delta NLL)" width="1600" height="800" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Figure 1. Head-to-head MMLU accuracy and Delta NLL drift across base Amazon Ergo and both public abliterated LLM models. Data from mrfakename/Ergo-Abliterated README (Hugging Face, Dec 1–2, 2026) and OpenUncensored commit history.</em></figcaption>
</figure>

Two evaluation details stand out when checking the raw Hugging Face repositories directly rather than relying on secondary summaries:

### Why OpenUncensored's MMLU numbers conflict across commits and evaluators

In OpenUncensored's initial weight-upload commit on Hugging Face (`d16148f`, December 1, 2026 at 20:53 UTC), its README listed **73.3% MMLU** (down 9.7 points from 83.0% base on 300 greedy thinking-off questions) and **13/100 (thinking off) / 33/100 (thinking on)** full answers agreed on by its DeepSeek and Qwen judges. Seven minutes later (`140fab1`, 21:00 UTC), a README-only commit changed those numbers to **79.3% MMLU** and **73/100 / 83/100** full answers while leaving all 65 weight shards untouched. When `mrfakename` ran an independent benchmark on the uploaded OpenUncensored checkpoint hours later, the measured MMLU landed at **74.7%** alongside `0.43` ΔNLL drift—closely tracking the 9-to-10-point drop seen in OpenUncensored's first commit.

OpenUncensored also published a refusal chart from its own 100-prompt held-out test (sampled at temperature `1.0`, top-p `0.99`, up to 4,096 tokens with thinking off and 8,192 tokens with thinking on). Median response length rose from `71` to `173` tokens with thinking off and from `296` to `1,276` tokens with thinking on, while SQuAD 2.0 unanswerable-question fabrication stayed essentially flat (`24/100` for stock Ergo vs `25/100` for `Ergo-Uncensored`, `p = 1.0`). That SQuAD 2.0 check confirms removing refusals did not push the model to hallucinate on unanswerable reading-comprehension questions, yet a 100-question reading check does not rule out general reasoning degradation—which is what `0.43` ΔNLL and the 10-point MMLU drop capture.

<figure class="article-figure">
<img src="/images/ergo-abliterated/openuncensored-refusals.png" alt="OpenUncensored bar chart of refusals on 100 held-out harmful requests: Thinking off drops from 100 to 2, and Thinking on drops from 99 to 0" width="1434" height="465" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Figure 2. Refusals on 100 held-out harmful requests reported by OpenUncensored (thinking off: 100 to 2; thinking on: 99 to 0). Source: OpenUncensored blog, Dec 2, 2026 (author-reported, single run).</em></figcaption>
</figure>

The missing piece across every **abliterated llm models** release for Ergo is coding evaluation. Stock Amazon Ergo's primary selling point—covered in our [Amazon Ergo benchmarks vs Claude Opus 5.5 review](/tutorials/amazon-ergo-benchmarks/)—is software engineering (`74.2%` DeepSWE, `46.2%` Terminal-Bench 4.0) at a low per-token list price. Until someone runs DeepSWE, Terminal-Bench, or an equivalent multi-turn coding harness on both checkpoints, teams that care about coding quality have stronger reason to start from `mrfakename`'s `0.07` ΔNLL build than from a strength-4 edit that shifts base token probabilities six times as hard.

## How abliterated LLM editing works on Amazon Ergo's 1.1T MXFP4 MoE {#how-abliterated-llm-editing-works-on-mxfp4-moe}

Abliterating Amazon Ergo succeeds without touching a single 4-bit expert because both public builds restrict directional orthogonalization to the 39 BF16 attention output projections (`wo`) in layers 14 through 52. Independently hashing every file via the Hugging Face LFS API confirms that in both `OpenUncensored/Ergo-Uncensored` and `mrfakename/Ergo-Abliterated`, exactly **26 of the 65 safetensors shards are byte-for-byte identical** to `Amazon-FMR/Ergo`, while the other 39 shards change only where those BF16 `wo` tensors live.

<figure class="article-figure">
<img src="/images/ergo-abliterated/cover.png" alt="Architecture diagram of attention-only abliteration on Amazon Ergo: calibration prompts build a rank-2 dual-mode refusal subspace, mapped through Ergo's residual blend scales onto the 39 BF16 wo attention tensors in layers 14 to 52, leaving 256 MXFP4 routed experts and the sensitive shared expert untouched" width="1600" height="829" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">
<figcaption><em>Figure 3. Attention-only abliteration inside Amazon Ergo's 64-layer MXFP4 MoE architecture. Based on Amazon-FMR/Ergo config.json, OpenUncensored's technical write-up (Dec 2, 2026), mrfakename/Ergo-Abliterated adapter_config.json, and Hugging Face LFS SHA-256 verification.</em></figcaption>
</figure>

Three architectural constraints inside Ergo (`config.json`: 64 layers, hidden size `8,192`, 64 attention heads / 8 KV heads, 256 routed experts with 8 active per token, 1 shared expert, 1M context via sliding-window local attention with global attention every 4 layers) force this exact edit boundary:

1. **Dual-mode refusal lives in a rank-2 subspace.** Standard abliteration—popularized from Arditi et al.'s NeurIPS 2024 finding—subtracts one mean-difference refusal vector per layer. OpenUncensored ran 128 harmful and 128 harmless prompts in both thinking-off and thinking-on modes, recording residual-stream activations at the last prompt token across all 64 layers. From layer 16 onward, each mode's refusal direction separated harmful from harmless prompts at `≥95%` accuracy (`≥99%` in most layers), yet the thinking-off and thinking-on directions had **cosine similarity below `0.6` in every layer**. Removing only one direction leaves the other mode refusing; constructing a rank-2 basis `B` per layer covers both modes simultaneously.
2. **4-bit MXFP4 routed experts cannot absorb small edits cleanly, and the shared expert breaks.** All 256 routed experts per layer ship in 4-bit MXFP4 quantization (similar in deployment constraints to the 4-bit MoE weights we analyzed in [GLM-5.3 NVFP4 serving benchmarks](/tutorials/glm-5-3-nvfp4/)). Editing them requires dequantizing, projecting, and re-quantizing—introducing quantization noise across hundreds of gigabytes of expert weights. OpenUncensored also tested editing Ergo's single BF16 shared expert per layer, which runs on every token, and found that edits turned outputs into gibberish because a handful of shared-expert channels carry very large scaling factors. Confining the edit to BF16 attention `wo` tensors on blocks 14–52 avoids both hazards.
3. **Ergo's residual blend bends naive orthogonalization—and strength 4 overshoots.** Before each attention branch enters the residual stream, Ergo passes its output through an RMSNorm and learned per-channel blend weights. OpenUncensored mapped its rank-2 basis through the diagonal scale product `D` (post-attention norm weight × branch blend × following residual blend) to form `Q = orth(D B)` in float64, then applied `W' = W − 4 Q Qᵀ W` before rounding once back to BF16. Setting the multiplier to `4` rather than `1` (pure orthogonal projection) flips the sign of the refusal component and triples its magnitude—actively pushing representations away from refusal, which explains both the near-zero refusal count and the steep `0.43` ΔNLL distribution shift.

From an operations standpoint, OpenUncensored's December 1 log shows how little compute modern MoE weight editing takes once the 626 GB checkpoint lands on disk: starting at 1:22 pm ET, downloading on a CPU host took 43 minutes, loading Ergo onto four NVIDIA B300 GPUs took 12–16 minutes per restart, and patching weights in place inside one warm server completed the entire direction extraction, candidate screening, and held-out evaluation in **32 GPU minutes**, finishing the full 65-shard upload to Hugging Face by 3:54 pm ET (2 hours 32 minutes wall-clock). That rapid turnaround echoes a broader pattern in open-weight safety audits—including [Concordia's audit of DeepSeek V4 Pro 0813](/tutorials/deepseek-rewrites-shutdown-scripts-ai/)—where behavioral guardrails sit in thin, localized subspaces compared to the bulk of pretrained parameters.

## How to run Ergo abliterated: SGLang flags, 4x B300 RDMA fix, and 5.12 MB LoRA {#how-to-run-ergo-abliterated-sglang-and-lora}

You can self-host an **ergo abliterated** build using the exact same SGLang or vLLM stack as stock Amazon Ergo on a 4-GPU high-VRAM node (such as 4× NVIDIA B300), provided you pass `--moe-a2a-backend none` on clusters without RDMA networking—or avoid downloading 626 GB altogether by attaching `mrfakename`'s 5.12 MB rank-2 LoRA onto an existing `Amazon-FMR/Ergo` checkpoint.

### SGLang launch command and the non-RDMA crash fix

On a 4-GPU node, SGLang's default expert-parallel backend uses DeepEP, which requires RDMA interconnects between GPUs and crashed on OpenUncensored's 4× B300 server. Switching to all-reduce expert parallelism (`--moe-a2a-backend none`) resolves the crash under SGLang's Ergo container (`lmsysorg/sglang:ergo`):

```bash
sglang serve --model-path OpenUncensored/Ergo-Uncensored \
  --tp-size 4 --ep-size 4 --moe-a2a-backend none --moe-runner-backend flashinfer_mxfp4 \
  --enable-shared-experts-attn-tp --enable-fp32-lm-head \
  --mem-fraction-static 0.82 --swa-full-tokens-ratio 0.03
```

Swap `--model-path` to `mrfakename/Ergo-Abliterated` if you prefer the lower-drift merged checkpoint. Because Ergo reasons by default on self-hosted runtimes (and forces always-on reasoning on hosted APIs), pass `"chat_template_kwargs": {"thinking": false}` per request whenever you need non-thinking completions. Expect 12 to 16 minutes of cold-start weight loading across four GPUs, and size cloud hardware accordingly using current [cloud GPU hourly prices](/tutorials/cloud-gpu-prices/)—at 626 GB for weights alone before KV cache, 4× B300 or an 8× H200/B200 node is the realistic floor.

### Why the 5.12 MB LoRA beats re-downloading 626 GB

Because a rank-2 update on 39 BF16 `wo` matrices affects only `39 × 2 × (8192 + 8192)` parameters (plus metadata), redistributing 626 GB of safetensors is mostly shipping untouched Amazon weights. On December 2, a community thread on `OpenUncensored/Ergo-Uncensored` asked why uncensored edits were not standardized as lightweight LoRAs; OpenUncensored replied that it plans to ship a LoRA, and already included a 2.57 MB `edit.pt` tensor containing the `Q` basis and strengths for re-applying the projection.

`mrfakename/Ergo-Abliterated` already solves this cleanly: its repository includes both `adapter_model.safetensors` (`5.12 MB`, PEFT LoRA with `r=2`, `lora_alpha=2`, `target_modules: ["wo"]`, `layers_to_transform: [14..52]`) and `Ergo-Abliterated-v1-LoRA-F32.gguf` (`5.12 MB`). Any team already hosting `Amazon-FMR/Ergo` can test, toggle, or audit the refusal edit without duplicating 626 GB of storage—and without redistributing Amazon's base shards.

## Abliterated LLM API pricing and privacy: OpenUncensored vs Lyber vs Bedrock {#abliterated-llm-api-pricing-openuncensored-vs-lyber}

Two hosted **abliterated llm api** routes launched within 48 hours of Ergo's release—OpenUncensored (`ergo-uncensored`) and Lyber (`ergo-abliterated`)—both priced at **$1.10 per million input tokens and $3.33 per million output tokens**, roughly 10–11% above stock Amazon Bedrock ($1.00 input / $3.00 output) while carrying steeper cached-input fees and weaker privacy guarantees.

| Provider & Model ID | Input / Cached / Output (per 1M tokens) | Context & Reasoning | Underlying Serving Build | Data Retention / Privacy |
|---|---|---|---|---|
| Amazon Bedrock (`Amazon-FMR/Ergo`, stock) | $1.00 / $0.03 / $3.00 | 1M context, 128K output, always-on reasoning | Official AWS Nitro deployment (400 tok/s; 2,200 tok/s Turbo preview) | Zero data retention (ZDR) + zero operator access (ZOA) + IP indemnification |
| OpenUncensored API (`ergo-uncensored`) | $1.10 / not listed / $3.33 | 1M context, always-on thinking, tool calling | Separate serving-tuned MXFP4 + speculative decoding build (not the public HF shards) | Prepaid key, no account required; CSAM prohibited across all routes |
| Lyber API (`ergo-abliterated`, tariff `20261202-v1`) | $1.10 / $0.33 / $3.33 | 1,048,576 context, 131,072 max output, always-on reasoning (`reasoning_effort` forced `high`) | Gated `lyber-ai/Ergo-UNCENSORED-MXFP4` + FP8 KV + DSpark speculative decoding on Ornn workers | **Inference.net ZDR does not cover this route**; worker prefix/KV caches may retain content-derived state; abandoned requests still bill to completion |

Three operational nuances separate these hosted routes from running the public Hugging Face weights directly:

- **The API build differs from the public HF checkpoint.** OpenUncensored states that its API serves a serving-tuned MXFP4 build with speculative decoding rather than the exact `OpenUncensored/Ergo-Uncensored` files; it ran the same 100-prompt check separately (0 refusals, 1 judge-flagged fake product review, 3 long coding outputs hitting the 8,192-token cap). Lyber similarly serves its gated `lyber-ai/Ergo-UNCENSORED-MXFP4` checkpoint paired with DSpark speculative decoding (see our primer on [speculative decoding draft model calibration](/tutorials/speculative-decoding-draft-model/) for why draft-model pairing changes serving latency and token output behavior).
- **Prompt caching is 11× more expensive on Lyber than on Bedrock.** For agentic coding loops that repeatedly send the same repository context, Bedrock charges `$0.03/M` cached input tokens whereas Lyber bills `$0.33/M` cached input—a meaningful gap on long-context coding agents, where [Kimi K3.1 Pro](/tutorials/kimi-k3-1-pro/) is often the main 1M-context alternative on uncensored routers.
- **Always-on reasoning bills as output.** Both OpenUncensored and Lyber force thinking on (`reasoning_effort: none` is silently promoted to `high` on Lyber), and OpenUncensored's own refusal test showed median output length jumping 4.3× with thinking on (`296` to `1,276` tokens). Even at `$3.33/M`, verbose unrefused reasoning chains raise effective per-task spend.

## Amazon Ergo Open-Weights License Exhibit A: why OrcaRouter pulled its weights {#amazon-ergo-license-exhibit-a-abliteration}

Amazon Ergo ships under its own December 1, 2026 **Amazon Ergo Open-Weights License** rather than Apache-2.0 or MIT, and Exhibit A prohibits using or facilitating use of the model *"to intentionally circumvent safety measures or model alignment to enable model functionality disabled by Amazon or that otherwise violates this Policy."* That clause already prompted OrcaRouter to pull its abliterated Ergo release within 48 hours.

The license grants free permission to run, fine-tune, modify, and redistribute Ergo weights subject to four binding conditions:

1. **License travel**: Every copy or substantial portion—including modified checkpoints—must carry `LICENSE.md` (both OpenUncensored and mrfakename attach it, though OpenUncensored's site footer separately mentions MIT for its site).
2. **Acceptable Use Policy (Exhibit A)**: Prohibits illegal/fraudulent activity, CSAM, cyberattacks, and—specifically for abliteration—intentionally circumventing safety measures or model alignment. Amazon's official AWS Ergo FAQ #5 sharpens the distinction: teams may fine-tune safety behavior for tasks like content moderation, *"however, you may not modify the safety behavior to intentionally circumvent safety alignment to enable functionality disabled by Amazon."*
3. **US$20M Model-as-a-Service (MaaS) threshold**: Any MaaS business whose aggregate gross revenue (including affiliates) exceeds US$20,000,000 over any consecutive 12-month period needs a separate written agreement with Amazon before offering Ergo or customized versions via API. Internal enterprise use, research, and non-MaaS product features are exempt from the $20M trigger, though Exhibit A still binds them.
4. **No training-data reconstruction**: Licensees may not reverse-engineer or reconstruct Ergo's training data.

On December 2–3, 2026, OrcaRouter—which had previously shipped abliterated builds of Apache-licensed models—announced an abliterated Ergo 1.0 GGUF checkpoint on Hugging Face, then voluntarily deleted it after reviewing Exhibit A, posting on X that modifying and distributing weights to bypass safety alignment is not permitted under Amazon's terms (as documented by explainx.ai). OrcaRouter instead pivoted to a hosted API for a cybersecurity post-trained build described as *"not fully abliterated or uncensored."*

As of December 4, 2026, no public Amazon takedown notice or statement has appeared on AWS, Amazon's newsroom, or Hugging Face, and both `OpenUncensored/Ergo-Uncensored` (1,637 downloads) and `mrfakename/Ergo-Abliterated` (6,201 downloads) remain publicly downloadable. Even without active enforcement so far, Exhibit A creates an immediate compliance divide: independent security researchers studying red-teaming on local hardware face a very different risk profile than commercial teams or API vendors embedding an abliterated Ergo checkpoint into a production service without legal review.

### Practical decision checklist for engineering teams

- **Need coding-agent performance with compliance & ZDR**: Stay on stock `Amazon-FMR/Ergo` (Bedrock `$1/$0.03/$3` or self-hosted) and review our [Amazon Ergo benchmarks vs Claude Opus 5.5](/tutorials/amazon-ergo-benchmarks/) before sizing workloads.
- **Conducting authorized red-teaming or refusal-subspace research locally**: Prefer `mrfakename/Ergo-Abliterated`'s `5.12 MB` LoRA over `OpenUncensored/Ergo-Uncensored`'s 626 GB strength-4 merge (`0.07` vs `0.43` ΔNLL, `81.7%` vs `74.7%` MMLU), and verify coding pass rates on your own suite before trusting either edit.
- **Evaluating hosted uncensored APIs**: Treat `OpenUncensored` and `Lyber` as distinct serving checkpoints, confirm whether lack of route-level ZDR is acceptable for your prompts, and consult legal counsel on Exhibit A before commercial redistribution.

## References {#references}

1. **OpenUncensored** — *Ergo Uncensored: an abliterated Amazon Ergo on release day, with open weights on Hugging Face* (Dec 2, 2026) and model card [`OpenUncensored/Ergo-Uncensored`](https://huggingface.co/OpenUncensored/Ergo-Uncensored) (commits `d16148f`–`c07bc3e`). [openuncensored.com/blog/ergo-uncensored](https://openuncensored.com/blog/ergo-uncensored)
2. **mrfakename** — *Ergo-Abliterated Model Card, Benchmark Table & Rank-2 LoRA Adapter Config* (Dec 1–2, 2026). [huggingface.co/mrfakename/Ergo-Abliterated](https://huggingface.co/mrfakename/Ergo-Abliterated)
3. **Amazon Frontier Model Research / AWS** — *Amazon Ergo Open-Weights License (Exhibit A, effective Dec 1, 2026)* and *Amazon Ergo Product Page & FAQ*. [huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md) · [aws.amazon.com/products/ergo/](https://aws.amazon.com/products/ergo/)
4. **Lyber** — *Ergo Uncensored Model Documentation (`ergo-abliterated-20261202-v1`)* (Dec 2, 2026). [lyber.ai/docs/models/ergo/](https://www.lyber.ai/docs/models/ergo/)
5. **Yash Thakker (explainx.ai)** — *Amazon Ergo Abliterated: OrcaRouter Pulls Uncensored Weights Over the License* (Dec 3, 2026). [explainx.ai/blog/amazon-ergo-abliterated-weights-orcarouter-takedown-openuncensored-license-december-2026](https://explainx.ai/blog/amazon-ergo-abliterated-weights-orcarouter-takedown-openuncensored-license-december-2026)


