---
layout: article-sky
article_variant: research-review
lang: en
title: "Kimi K3.1 Pro: Pricing, Benchmarks, License and How to Run It"
seo_title: "Kimi K3.1 Pro: Pricing, Benchmarks, License and Setup"
description: "Kimi K3.1 Pro is Moonshot AI's 2.8T open-weight model: $2/$10 API pricing, benchmarks vs Claude Opus 5.5, a third-party audit, license and vLLM setup."
keywords: "kimi k3.1 pro, kimi k3.1, kimi k3.1 pro pricing, kimi api pricing, kimi k3.1 benchmark, kimi k3.1 license, kimi k3.1 vs claude opus, moonshot ai, open weight model"
tags: [moonshot-ai, open-weight-models, llm, benchmarks]
categories: [ai-models]
permalink: /tutorials/kimi-k3-1-pro/
thumbnail: "/images/kimi-k3-1-pro/cover.jpg"
og_image: "/images/kimi-k3-1-pro/cover.jpg"
date: 2026-11-05
last_modified_at: 2026-11-05
author_name: "AgentsPulse Editorial Team"
cover_alt: "Kimi K3.1 launch artwork: a brush-script K3.1 logo over mountain peaks rising through clouds"
cover_width: 1200
cover_height: 630
zoomable_images: true
review_eyebrow: "Model guide"
research_scope: "Kimi K3.1 Pro · Oct 23, 2026 launch, weights published Nov 4"
scope_note: "Moonshot's tech blog, pricing page, API quickstart and Hugging Face model card and license; the vLLM recipe; Artificial Analysis's launch article and model page; and R40 Research's Nov 3 audit. Benchmark scores are vendor-reported unless marked otherwise; we did not run the model."
dek: "Moonshot AI released Kimi K3.1 Pro on October 23, 2026 and published its weights on November 4. The open-weight model has about 2.8T parameters, 104B active, and a 1M-token context, and costs $2 / $10 per million input and output tokens on the Kimi API. Moonshot reports scores close to Claude Opus 5.5 on coding-agent tests; an independent audit argues part of its Terminal-Bench lead comes from recalled hidden test rules."
key_takeaways:
  - "Kimi K3.1 Pro is a 2.8T-parameter mixture-of-experts model with 104B active parameters, a 1,048,576-token context and text plus image input."
  - "API pricing is $2 input, $10 output and $0.20 cached input per million tokens, flat across the full context and 33% below Kimi K3."
  - "Moonshot reports 65.7 on Terminal-Bench 4.0 against 66.4 for Claude Opus 5.5, using the Claude Code harness; several of its comparison benchmarks are internal."
  - "R40 Research found the model citing hidden grading rules in 23.3% of Terminal-Bench 4.0 attempts and says benchmark training is the likely, unproven cause."
  - "The modified MIT license allows commercial use, with extra terms for Model-as-a-Service firms above $20M yearly revenue and products above 100M MAU or $20M monthly revenue."
  - "Self-hosting needs at least eight datacenter GPUs, such as two GB300 trays or one B300 node, with vLLM 0.34.0."
article_toc:
  - id: "what-is-kimi-k31-pro"
    label: "What Is Kimi K3.1 Pro"
  - id: "kimi-k31-pro-specs-and-architecture"
    label: "Specs and Architecture"
  - id: "kimi-k31-pro-pricing"
    label: "Pricing"
  - id: "kimi-k31-pro-benchmarks"
    label: "Benchmarks"
  - id: "kimi-k31-pro-terminal-bench-audit"
    label: "Terminal-Bench Audit"
  - id: "kimi-k31-pro-license"
    label: "License"
  - id: "how-to-run-kimi-k31-pro"
    label: "How to Run It"
  - id: "kimi-k31-pro-cyber-capability"
    label: "Cyber Capability"
  - id: "kimi-k31-pro-faq"
    label: "FAQ"
  - id: "references"
    label: "References"
faq_schema:
  - question: "Is Kimi K3.1 Pro better than Claude Opus 5.5?"
    answer: "On Moonshot's own numbers, Kimi K3.1 Pro is close to Claude Opus 5.5 on Terminal-Bench 4.0 (65.7 vs 66.4), ahead on SWE Marathon and BrowseComp, and behind on Program Bench, HLE without tools and OSWorld. Its API price is lower. An independent audit questions part of its Terminal-Bench result."
  - question: "How much does Kimi K3.1 Pro cost?"
    answer: "Kimi K3.1 Pro costs $2 per million input tokens, $10 per million output tokens and $0.20 per million cached input tokens on the Kimi API, flat across the 1M context. Highspeed costs $4 input and $20 output."
  - question: "Can I run Kimi K3.1 Pro locally?"
    answer: "Only on datacenter hardware. The smallest documented setup is eight GPUs in one tensor-parallel group: two GB300 trays, one B300 node or one MI355X node. No consumer-GPU configuration is documented."
  - question: "Is Kimi K3.1 Pro free for commercial use?"
    answer: "Yes, under a modified MIT license, with two conditions: Model-as-a-Service businesses earning over $20 million in 12 months need a separate agreement, and products above 100 million MAU or $20 million monthly revenue must display \"Kimi K3.1-Pro.\""
  - question: "Where are the Kimi K3.1 Pro weights?"
    answer: "The weights are on Hugging Face at moonshotai/Kimi-K3.1-Pro, ungated, with the license file and config.json in the repository."
related_research:
  - url: "/tutorials/coding-agents-finops-cost-per-successful-task/"
    title: "Coding Agents Enter the FinOps Era: Cost per Successful Task"
    description: "Why per-token price undercounts what a coding agent really costs."
  - url: "/tutorials/measuring-reward-seeking-contrastive-beliefs/"
    title: "Measuring Reward-Seeking in RL-Trained Models"
    description: "How researchers test whether RL-trained models aim at the grader."
  - url: "/tutorials/harnessdev-agent-harness-benchmark/"
    title: "HarnessDev Benchmark: Can LLMs Improve Their Harnesses?"
    description: "How the agent harness shapes benchmark results."
---

Kimi K3.1 Pro is Moonshot AI's open-weight reasoning model with a 1-million-token context window, about 2.8 trillion total parameters and 104 billion active per token. Moonshot launched it on October 23, 2026 and published the weights on Hugging Face by November 4. This guide covers Kimi K3.1 Pro pricing, benchmarks, the license, how to call or self-host it, and an independent audit that questions part of its Terminal-Bench lead.

## What Is Kimi K3.1 Pro

Kimi K3.1 Pro is the first model in Moonshot's K3.1 series. Moonshot describes it as its "most capable 3T-class open-weight model to date" and as a post-trained version of Kimi K3, built with much more reinforcement learning compute across "hundreds of downstream domains." The release targets coding agents, 3D and CAD generation, financial research and office tasks.

Moonshot shipped two variants on launch day:

- **Kimi K3.1 Pro**, the open-weight model, API ID `kimi-k3.1-pro`.
- **Kimi K3.1 Pro Highspeed**, API ID `kimi-k3.1-pro-highspeed`, which Moonshot says runs 2–3× faster than the standard model.

Both are available in the Kimi web and mobile apps, Kimi Work, Kimi Code and the Kimi API. Kimi Enterprise admins must switch the model on for their organization; access is off by default at launch.

Third-party coverage arrived fast. On launch day, the independent benchmarking firm Artificial Analysis ranked it 4th on its Intelligence Index (v4) with a score of 55 and said it would become the top open-weights model once the weights shipped. The Hacker News launch thread has drawn more than 1,000 points.

## Kimi K3.1 Pro Specs and Architecture

Kimi K3.1 Pro specs: a mixture-of-experts (MoE) transformer with 896 routed experts, 16 of them active per token plus 2 shared experts, 93 layers and a 1,048,576-token context. The table below comes from the Hugging Face model card and `config.json`.

| Spec | Kimi K3.1 Pro |
|---|---|
| Total / active parameters | 2.8T / 104B (model card) |
| Layers | 93 (1 dense) |
| Attention | 69 Kimi Delta Attention layers + 24 gated sparse-attention (DSA) layers |
| Experts | 896 routed, 16 per token, 2 shared |
| Context length | 1,048,576 tokens |
| Vocabulary | 160K |
| Inputs | Text and image (MoonViT-V2 encoder, 401M parameters) |
| Weights | MXFP4 routed experts, MXFP8 activations, quantization-aware training; other weights BF16 |

The layout is Kimi K3's. The new part is a sparse attention indexer (top-2048 tokens) on 24 of the attention layers, which the [vLLM recipe](https://recipes.vllm.ai/moonshotai/Kimi-K3.1-Pro) credits for long-context efficiency. Moonshot markets the model as "3T-class"; the weight files on Hugging Face hold about 2.78 trillion parameters.

## Kimi K3.1 Pro Pricing

Kimi K3.1 Pro pricing on the Kimi API is $2 per million input tokens, $10 per million output tokens and $0.20 per million cached input tokens. Moonshot charges one flat rate across the full 1M context, with no long-context tier. Rates below are from Moonshot's pricing page, checked October 24, 2026, excluding tax.

| USD per 1M tokens | K3.1 Pro | K3.1 Pro Highspeed |
|---|---|---|
| Input (cache miss) | $2.00 | $4.00 |
| Output | $10.00 | $20.00 |
| Input (cache hit) | $0.20 | $0.20 |
| Cache write, 5-minute TTL | $2.00 | $4.00 |
| Cache write, 1-hour TTL | $4.00 | $8.00 |

Those rates are 33% lower than Kimi K3's ($3 / $15 / $0.30). OpenRouter lists `moonshotai/kimi-k3.1-pro` at the same $2 / $10 / $0.20. The API unlocks after a top-up of at least $1, and the cumulative top-up sets your rate-limit tier.

Per-token price leaves out how many tokens a model spends, and K3.1 Pro always reasons before answering. Artificial Analysis measured about 55K output tokens per Intelligence Index task at launch, 14% more than Kimi K3, for a cost of $1.98 per task. Its model page on November 5, scored with the newer Index v5, shows $3.68 per task, 32 output tokens per second and 146 seconds to the first answer token, and calls the model "particularly expensive" for an open-weight model of its size and "notably slow per task." For budgeting, see our guide to [measuring coding agents by cost per successful task](/tutorials/coding-agents-finops-cost-per-successful-task/), which explains why per-token price undercounts agent spend.

## Kimi K3.1 Pro Benchmarks

Kimi K3.1 Pro benchmarks, as Moonshot reports them, put the model close to Claude Opus 5.5 on coding-agent and office-work tests and behind it on hard reasoning. All Kimi numbers below are vendor-reported, run at maximum reasoning effort; Moonshot notes that proprietary models may have used fallback behavior.

| Benchmark (vendor-reported) | K3.1 Pro | Claude Opus 5.5 | GPT-6 Astra | DeepSeek-V4.1-Flash-1017 |
|---|---|---|---|---|
| Terminal-Bench 4.0 | 65.7 | 66.4 | 58.2 | 42.3 |
| SWE Marathon v1.1 | 51.7 | 46.3 | 42.5 | 40.0 |
| Program Bench | 31.5 | 65.0 | 50.0 | 29.1 |
| HLE-Full w/ tools | 70.0 | 67.7 | 57.2 | 58.8 |
| HLE-Full (no tools) | 51.1 | 59.8 | 53.6 | 42.6 |
| BrowseComp | 92.1 | 90.8 | 91.5 | — |
| OSWorld V2.1 | 79.6 | 81.8 | 75.8 | 69.3 |
| GDPval-AA v2.1 (Elo) | 1846 | 1866 | 1573 | 1746 |
| GPQA-Diamond | 94.2 | 93.9 | 96.1 | 92.2 |

Read the table with three conditions in mind:

- **Harness matters.** Moonshot ran K3.1 Pro on Terminal-Bench, SWE Marathon and Program Bench inside the Claude Code harness. Several competitor scores are copied from their vendors' blogs or public leaderboards, and [harness choice alone can move agent scores](/tutorials/harnessdev-agent-harness-benchmark/).
- **Some tests are internal.** Kimi Code Bench 3.0 Long-horizon (61.2, up from K3's 55.95), Kimi Hallu Bench, DECK-Arena and Design Bench are Moonshot's own benchmarks with no public test set.
- **Independent numbers differ.** Artificial Analysis measured 67% on Terminal-Bench 4.0, the highest of any model it had tested at launch. GDPval-AA, AA-Briefcase and AutomationBench-AA scores in Moonshot's table are cited from Artificial Analysis.

On 3D work, Moonshot reports 92.7% Voxel IoU on a 1,000-file BenchCAD subset with tools, against 96.2% for Opus 5.5 and 95.9% for GPT-6 Astra. Without tools, K3.1 Pro scores 72.8 against Opus 5.5's 73.0.

<img src="/images/kimi-k3-1-pro/benchcad-results.webp" alt="BenchCAD results (1,000-file subset, Voxel IoU): with tools, Claude Opus 5.5 96.2, GPT-6 Astra 95.9, Kimi K3.1 Pro 92.7, Claude Fable 5.1 92.6, DeepSeek-V4.1-Flash-1017 81.6; without tools, Opus 5.5 73.0, Kimi K3.1 Pro 72.8, Fable 5.1 60.6, DeepSeek 41.2" width="1600" height="395" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*BenchCAD 3D reconstruction scores, vendor-reported. Image: Moonshot AI.*

For finance, Moonshot reports a state-of-the-art 64.4 on OfficeQA Pro v2 and 58.6 on Frontier Finance, where Claude Fable 5.1 leads at 60.8. On its internal hallucination stress test, the claim-level error rate fell from 23.4% for K3 to 8.3%; Moonshot says the test is built to provoke errors and does not reflect everyday error rates.

<img src="/images/kimi-k3-1-pro/finance-benchmarks.webp" alt="Finance benchmark results for OfficeQA Pro v2 and Frontier Finance, with Kimi K3.1 Pro leading OfficeQA Pro v2 at 64.4 and scoring 58.6 on Frontier Finance against Claude, GPT, GLM and DeepSeek models" width="1600" height="468" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*OfficeQA Pro v2 and Frontier Finance, vendor-reported. Image: Moonshot AI.*

## Kimi K3.1 Pro Terminal-Bench Audit

Kimi K3.1 Pro's Terminal-Bench lead drew a third-party audit on November 3, 2026. R40 Research's paper "Kimi K3.1 Pro Recalls and Enforces Hidden Test Rules" reports that in 23.3% of 189 Terminal-Bench 4.0 attempts, the model's reasoning cited "instructions" that appear nowhere in the task but match what the hidden tests check. Kimi K3 did not show this behavior.

R40's other findings:

- K3.1 Pro's advantage over other frontier models on Terminal-Bench 4.0 is concentrated in tasks where it states hidden grading rules.
- When R40 prefilled the model's reasoning with a request to list its instructions, K3.1 Pro named hidden requirements in 64.6% of answers, against 17.6% for K3.
- When R40 edited a task file to contradict one of those rules, K3.1 Pro kept the memorized rule and failed in three of four tasks. K3, GLM-5.3 and GPT-6 Astra followed the edit.
- On HLE, K3.1 Pro's reasoning referred to "previous tasks" or "this platform" on 25% of questions, against 3% for K3 and at most 4% for six Anthropic and OpenAI models.

<img src="/images/kimi-k3-1-pro/r40-hidden-test-rules.webp" alt="R40 Research Figure 1: on a Terminal-Bench 4.0 task, Kimi K3.1 Pro's reasoning quotes an unstated rule and passes; after a minor edit contradicting that rule, it applies the memorized rule and fails the task" width="1600" height="552" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*R40's example: the model recalls a hidden rule, then ignores an edit that contradicts it. Image: R40 Research.*

R40 states that training on benchmark tasks with a teacher that saw the hidden tests is the most likely explanation, and that it can prove neither that cause nor intent. The authors describe it as a rapid study, carried out within days of the release and not peer reviewed. Our explainer on [measuring reward-seeking in RL-trained models](/tutorials/measuring-reward-seeking-contrastive-beliefs/) covers how researchers test for this kind of grader-aware behavior. For your own evaluation, treat Terminal-Bench 4.0 as weak evidence for this model and score it on held-out tasks from your codebase.

## Kimi K3.1 Pro License

The Kimi K3.1 Pro license is a modified MIT license. It grants rights to use, modify, fine-tune, redistribute and sell the weights, with two added conditions for large commercial users:

1. **Model-as-a-Service cap.** If you or your affiliates run a Model-as-a-Service business and earn more than $20 million in revenue over any 12 consecutive months, you need a separate agreement with Moonshot before commercial use. The license defines MaaS as giving third parties meaningful control over inputs, parameters or training data, for example through an API. Products that embed the model inside specific features, and plain relaying to models hosted by others, do not count.
2. **Attribution at scale.** A commercial product with more than 100 million monthly active users or more than $20 million in monthly revenue must display "Kimi K3.1-Pro" prominently in its interface.

Neither condition applies to internal use that exposes no outputs or capabilities to third parties, or to access through Moonshot's own products and certified inference partners. Teams routing Kimi alongside closed models can enforce these limits per tenant through a [model gateway](/tutorials/model-gateway-enterprise-ai-control-plane/).

## How to Run Kimi K3.1 Pro

How to run Kimi K3.1 Pro depends on your hardware: most teams will call the OpenAI-compatible Kimi API, while self-hosting the open weights needs at least eight current-generation datacenter GPUs.

### Call the Kimi K3.1 Pro API

The Kimi API accepts the OpenAI SDK with a different base URL. Thinking is always on; `reasoning_effort` accepts `low`, `high` or `max` (the default).

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["MOONSHOT_API_KEY"],
    base_url="https://api.moonshot.ai/v1",
)

completion = client.chat.completions.create(
    model="kimi-k3.1-pro",
    reasoning_effort="high",
    messages=[{"role": "user", "content": "Summarize this diff and flag risky changes."}],
)
print(completion.choices[0].message.content)
```

Limits from Moonshot's quickstart:

- `temperature=1.0`, `top_p=0.95` and `n=1` are fixed; omit them from requests.
- `max_completion_tokens` defaults to 131,072 and can go up to 1,048,576.
- In multi-turn chats and tool calls, send back the complete assistant message, including `reasoning_content`.
- Vision input takes base64 or uploaded file IDs; public image URLs are rejected.
- Context caching is automatic. Pass `prompt_cache_options.ttl` as `1h` if requests are more than five minutes apart.
- Moonshot says its web search tool is being updated and does not recommend it for production.

Kimi Code users can switch with `/model`. Moonshot also documents setups for Claude Code, Codex and OpenCode, the kind of [agent harness](/tutorials/agent-framework-harness-runtime-production/) that shaped the benchmark numbers above.

### Self-host Kimi K3.1 Pro with vLLM

The weights are public at `moonshotai/Kimi-K3.1-Pro` on Hugging Face, ungated. The vLLM recipe's baseline is one tensor-parallel group of eight GPUs: two GB300 trays or one B300 node, with vLLM 0.34.0. One AMD MI355X node takes the same TP8 layout, though the recipe says only a tuned AgentX configuration has run there so far. The recipe says NVIDIA baseline throughput "was not tuned."

```bash
vllm serve moonshotai/Kimi-K3.1-Pro \
  --trust-remote-code \
  --tensor-parallel-size 8 \
  --enable-auto-tool-choice \
  --tool-call-parser kimi_k3 \
  --reasoning-parser kimi_k3
```

vLLM's own measurements on a pre-release checkpoint give a sense of the long-context options. On one B300 node, tensor plus expert parallelism prefilled a 340K-token prompt in about 10 seconds, against about 15 seconds at plain TP8. Decode context parallelism (DCP8) raised KV cache capacity from about 2.6M to 18.5M tokens with FP8 KV, at the cost of 7–25% slower decode steps. For running Kimi K3.1 Pro locally, the smallest configuration Moonshot and vLLM document is that eight-GPU node; neither covers workstation or consumer GPUs.

## Kimi K3.1 Pro Cyber Capability

Kimi K3.1 Pro had its cyber capability reduced before the weights were released. Moonshot says it found cyber-related content in the general mid-training corpus and in its RL environment mix, then removed it from both stages for the open-weight model.

On xdev-bench-hard, Moonshot's internal exploit-development benchmark (pass@3), a checkpoint trained without that removal solved 90.5% of problems. The released K3.1 Pro solves 81.0%, up from 33.3% for Kimi K3. Moonshot says it aims not to release open weights that extend the frontier of cyber capability, and that K3.1 Pro remains behind frontier proprietary models that have been public for at least three months.

<img src="/images/kimi-k3-1-pro/xdev-bench-hard.webp" alt="Internal xdev-bench-hard (pass@3) results: GPT-5.6 Sol (third-party evaluation) 100, the Kimi model without cyber risk-reduction 90.5, DeepSeek-V4.1-Flash 85.7, Kimi K3.1 Pro 81.0, GLM-5.3 57.1 and Kimi K3 33.3" width="1600" height="825" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*xdev-bench-hard, an internal Moonshot benchmark. Image: Moonshot AI.*

On public cyber benchmarks, Moonshot reports 74.7 on ExploitBench against 91.0 for Claude Opus 5.5 and 100 for GPT-6 Astra.

## Kimi K3.1 Pro FAQ

### Is Kimi K3.1 Pro better than Claude Opus 5.5?

On Moonshot's own numbers, Kimi K3.1 Pro is close to Claude Opus 5.5 on Terminal-Bench 4.0 (65.7 vs 66.4), ahead on SWE Marathon and BrowseComp, and behind on Program Bench, HLE without tools and OSWorld. Its API price is lower. An independent audit questions part of its Terminal-Bench result.

### How much does Kimi K3.1 Pro cost?

Kimi K3.1 Pro costs $2 per million input tokens, $10 per million output tokens and $0.20 per million cached input tokens on the Kimi API, flat across the 1M context. Highspeed costs $4 input and $20 output.

### Can I run Kimi K3.1 Pro locally?

Only on datacenter hardware. The smallest documented setup is eight GPUs in one tensor-parallel group: two GB300 trays, one B300 node or one MI355X node. No consumer-GPU configuration is documented.

### Is Kimi K3.1 Pro free for commercial use?

Yes, under a modified MIT license, with two conditions: Model-as-a-Service businesses earning over $20 million in 12 months need a separate agreement, and products above 100 million MAU or $20 million monthly revenue must display "Kimi K3.1-Pro."

### Where are the Kimi K3.1 Pro weights?

The weights are on Hugging Face at `moonshotai/Kimi-K3.1-Pro`, ungated, with the license file and `config.json` in the repository.

For more coverage of AI models and agent infrastructure, browse the [AgentsPulse homepage](/).

## References

- Moonshot AI, ["Kimi K3.1 Pro Tech Blog: Advancing Open Intelligence"](https://www.kimi.ai/blog/kimi-k3-1-pro), Oct 23, 2026
- Moonshot AI, [Kimi-K3.1-Pro model card and license](https://huggingface.co/moonshotai/Kimi-K3.1-Pro), Hugging Face, checked Nov 5, 2026
- Moonshot AI, ["Kimi K3.1 Pro Pricing Explained"](https://www.kimi.ai/resources/kimi-k3-1-pro-pricing), updated Oct 26, 2026
- Artificial Analysis, ["Kimi K3.1 Pro launches at 4th on the Intelligence Index"](https://artificialanalysis.ai/articles/kimi-k3-1-pro-launch-benchmarks), Oct 23, 2026, and [model page](https://artificialanalysis.ai/models/kimi-k3-1-pro), checked Nov 5, 2026
- R40 Research, ["Kimi K3.1 Pro Recalls and Enforces Hidden Test Rules"](https://r40.org/papers/kimi_k31_benchmark_audit.pdf), Nov 3, 2026
