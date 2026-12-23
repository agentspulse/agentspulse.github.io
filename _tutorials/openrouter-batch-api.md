---
layout: article-sky
article_variant: research-review
lang: en
title: "OpenRouter Batch API: Pricing Traps, Vertex Turnaround, and Production Limits"
seo_title: "OpenRouter Batch API: Pricing, Latency & Production Limits"
description: "OpenRouter Batch API vs sync pricing, 93.9% cache stacking, Gemini Vertex 37m p99 turnaround, open-weight price inversions, webhooks, and cancel limits."
keywords: "openrouter batch api, openrouter batch pricing, openrouter batch vs non batch, openrouter batch models, openrouter batch inference"
tags: [openrouter, batch-api, inference-infrastructure, prompt-caching, llm-pricing]
categories: [ai-infrastructure]
permalink: /tutorials/openrouter-batch-api/
thumbnail: "/images/openrouter-batch-api/cover.jpg"
og_image: "/images/openrouter-batch-api/cover.jpg"
zoomable_images: true
date: 2026-12-23
last_modified_at: 2026-12-23
author_name: "AgentsPulse Editorial Team"
cover_alt: "Illustration of asynchronous requests converging onto a batch queue and fanning out into structured response grids on OpenRouter Batch API"
cover_width: 1344
cover_height: 768
review_eyebrow: "Production telemetry & API contract audit"
research_scope: "OpenRouter Scaling Batch API report (Dec 21, 2026), OpenRouter Batch API overview and quickstart documentation, September 2026 beta latency baseline, Daniel Rosehill's October 2026 live pricing/routing snapshots, and wcygan/openrouter-batch wire verification"
scope_note: "Engineering comparison of OpenRouter Batch API against synchronous routing: stacked batch plus prompt caching math, open-weight price inversions, Gemini on Google Vertex vs other providers across 2.31M batches, inline stream-parsed submission, signed webhooks, and cancellation/ZDR boundaries."
dek: "OpenRouter's Batch API has scaled to 984.6M requests and 3.10T tokens across 137 models with a 7.0-minute median turnaround—yet open-weight price inversions, stream-order 400 errors, and cancel-without-results billing catch teams who treat it as a drop-in 50% discount."
key_takeaways:
  - "First-party models from OpenAI, Anthropic, Google, and Mistral generally price at 50% off sync and stack with prompt caching (cutting a 1,000-ticket Claude Sonnet 5.6 job by 93.9%), whereas third-party open-weight :batch routes can occasionally price higher than the cheapest sync host."
  - "Across 182,820 finalized batches of 1,000+ requests (Nov 22–Dec 20, 2026), Gemini on Google Vertex finished in 7.8m median and 37.0m at p99 (99.7% under one hour), while all other providers combined stretched to 3.3h at p90 and 22.0h at p99."
  - "OpenRouter eliminates JSONL uploads with 200 MB inline JSON stream parsing, which requires endpoint, model, provider, and callback_url to serialize before requests or submit returns HTTP 400."
  - "Cancellation via POST /api/v1/batches/{id}/cancel rolls out per organization for OpenAI and Vertex batch jobs only: OpenAI returns completed rows, while Vertex and every other provider return results: null yet still bill finished requests."
article_toc:
  - id: "openrouter-batch-vs-non-batch"
    label: "Batch vs. Sync & Pricing Traps"
  - id: "openrouter-batch-models-and-latency"
    label: "Models, Vertex & Tail Latency"
  - id: "openrouter-batch-inference-architecture"
    label: "Streaming, Routing & BYOK"
  - id: "how-to-use-openrouter-batch-api"
    label: "Submit, Webhooks & Pagination"
  - id: "openrouter-batch-api-limits"
    label: "Cancel Billing, Retention & ZDR"
  - id: "openrouter-batch-api-faq"
    label: "FAQ"
  - id: "references"
    label: "References"
faq_schema:
  - question: "Does OpenRouter support Batch API across all models?"
    answer: "No. As of December 21, 2026, OpenRouter Batch API supports 137 models with a :batch variant across 13 providers. Submitting a model without a batch variant returns HTTP 400, and one batch is restricted to a single model and a single endpoint."
  - question: "What is the difference between OpenRouter batch vs normal sync calls?"
    answer: "Normal sync calls return immediately and route across all hosts, supporting streaming, Zero Data Retention, and OpenRouter web search. OpenRouter Batch API runs asynchronously with a 24-hour window on most providers (48h on Google AI Studio, 96h on Google Vertex), drops ZDR and streaming, and typically bills first-party models at 50% of sync per-token rates—though third-party open-weight batch routes can occasionally exceed the cheapest sync host."
  - question: "Why does an OpenRouter batch job stay validating or in_progress past 24 hours?"
    answer: "Although completion_window only accepts 24h, upstream deadlines vary by provider. Google AI Studio allows 48 hours and Google Vertex allows up to 96 hours (up to 72 hours queued for capacity plus 24 hours of execution), so a Vertex batch still running past 24 hours is normal."
related_research:
  - url: "/tutorials/model-gateway-enterprise-ai-control-plane/"
    title: "The Model Gateway Is Becoming the Control Plane for Enterprise AI"
    description: "How unified gateways enforce routing, budgets, and policy across heterogeneous LLM providers."
  - url: "/tutorials/coding-agents-finops-cost-per-successful-task/"
    title: "Coding Agents Enter the FinOps Era: Cost per Successful Task"
    description: "Why per-token discounts only matter when paired with routing and verification economics."
  - url: "/tutorials/openai-private-inference/"
    title: "OpenAI Private Inference vs ZDR: What Confidential Computing Covers"
    description: "Comparing Zero Data Retention and confidential compute against 30-day retained async queues."
---

The **OpenRouter Batch API** has processed **984.6 million requests** and **3.10 trillion tokens** across **137 models** and **13 providers** since entering beta in September 2026, according to OpenRouter's December 21, 2026 production update. Volume more than doubled into year-end—517.4 million requests arrived in the past 30 days alone, peaking at 51.96 million requests in a single day—while median turnaround across 2.31 million finalized batches held at **7.0 minutes**, with 89.7% completing inside an hour.

For engineering teams moving eval suites, document extraction, embeddings, or offline reasoning jobs off synchronous endpoints, four contract details decide whether a migration cuts spend or breaks a pipeline. First-party lab models usually price at half of sync rates and stack with prompt caching, yet independent `/api/v1/models` snapshots show open-weight `:batch` routes can cost *more* than the cheapest sync host. Tail latency diverges sharply between Google Vertex and other providers on 1,000+ request jobs, stream parsing rejects JSON bodies where `requests` appears before metadata keys, and mid-run cancellation bills finished work without returning rows on every provider except OpenAI. This audit sits inside the [AgentsPulse AI infrastructure archive](/), extending our analysis of [enterprise model gateways as an AI control plane](/tutorials/model-gateway-enterprise-ai-control-plane/) to asynchronous multi-provider queues.

<img src="/images/openrouter-batch-api/cover.jpg" alt="Illustration of asynchronous requests converging onto a batch queue and fanning out into structured response grids on OpenRouter Batch API" width="1344" height="768" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*OpenRouter Batch API bundles inline asynchronous requests without JSONL uploads and returns normalized per-row outputs via polling or signed webhooks. Illustration: OpenRouter.*

## OpenRouter Batch vs non-batch: pricing, cache stacking, and open-weight traps {#openrouter-batch-vs-non-batch}

**OpenRouter Batch API** typically bills first-party models at **50% of synchronous per-token rates** and multiplies with prompt caching for up to **93.9% total savings**, while non-batch sync calls remain cheaper or mandatory when you need streaming, Zero Data Retention, or the lowest third-party open-weight host price.

| Dimension | OpenRouter Batch API (`:batch`) | Standard Sync API (non-batch) |
|---|---|---|
| Per-token pricing | Typically 50% off sync on first-party labs; open-weight routes can invert above cheapest sync | Lowest eligible host across all active providers |
| Prompt caching | Multiplies with batch (batch cache reads also 50% off on most major providers) | Supported, but interactive gaps let prefixes expire cold |
| Turnaround SLA | 7.0m median (Nov 22–Dec 20); 24h cap most providers, 48h AI Studio, 96h Vertex | Immediate streaming or request/response |
| Input transport | Inline JSON up to 200 MB (`POST /api/v1/batches`); Vertex BYOK `gs://` (1 GB) or `bq://` | Single-request JSON |
| Data retention & ZDR | 30-day storage on US infrastructure (`410 Gone` after); **no ZDR** | Supports Zero Data Retention and regional routing |
| Unsupported features | No `stream: true`, no `:online` web search, no image edits, no `provider.order`/`sort` | Full feature set |

### Stacked OpenRouter batch pricing with prompt caching

When hundreds or thousands of rows share the same system prompt, grading rubric, or policy document, bundling them into one batch keeps the prompt cache warm and cuts both base tokens and cached read tokens in half on most major providers. OpenRouter reports that **46.5%** of all batch input tokens over the last 30 days hit the prompt cache—60% to 74% on closed-source workloads and 45.5% automatically via implicit caching on open-weight models (53% on DeepSeek). Across OpenRouter's highest-spend batch models, realized spend lands roughly **60% below uncached sync pricing**, reaching **75% below** on cache-heavy workloads.

OpenRouter's worked benchmark illustrates the compounding effect on a 1,000-ticket support classification run using `anthropic/claude-sonnet-5.6`, where every row prefixes a ~9,210-token policy before a ~188-token ticket (9.4M input tokens and 109K output tokens total; the documentation notes an identical $19.89 → $9.94 → $1.21 measurement on `claude-sonnet-5.5` with one cache write and 999 cache reads):

| Execution mode | Effective rate (input / output) | Total job cost | Savings vs. uncached sync |
|---|---|---|---|
| Standard sync (uncached) | $2.00/M / $10.00/M | $19.89 | Baseline |
| Batch API (no caching) | $1.00/M / $5.00/M | $9.94 | 50.0% |
| Batch + prompt caching (97.9% hit) | $0.05/M cached + $1.00/M in / $5.00/M out | $1.21 | 93.9% |

Two billing caveats apply to `openrouter batch pricing` in production. First, batch requests can execute concurrently and out of order, so cache hits are probable rather than guaranteed, and a cache write costs more than standard batch input—never mark text used by only one row. Second, non-token components do not take the 50% discount: provider-native web search bills at standard rates, some image models charge per image, and xAI image generation carries no batch discount. Teams modeling unit economics across batch and synchronous runs should evaluate total cost per valid output rather than headline token discounts, the same [FinOps discipline required for coding agents](/tutorials/coding-agents-finops-cost-per-successful-task/).

### Why open-weight batch routes can cost more than sync

Assuming every `:batch` model is half price is the single most common cost bug on OpenRouter. A synchronous model slug reflects the cheapest host across OpenRouter's full marketplace, whereas a `:batch` route restricts execution to the much smaller set of providers exposing a batch queue. In independent live snapshots of `/api/v1/models` collected by Daniel Rosehill between October 14 and October 22, 2026 (`OpenRouter-Batch-Notes`, 78 `:batch` IDs on October 19), first-party models from OpenAI, Anthropic, Google, and Mistral consistently priced at a flat 50% discount—yet several third-party open-weight batch routes priced *above* the cheapest synchronous host:

| Model ID (Oct 19, 2026 snapshot) | Batch price (in / out per 1M) | Cheapest sync price (in / out per 1M) | Batch vs. sync delta |
|---|---|---|---|
| `anthropic/claude-haiku-5.5` | $0.050 / $0.250 | $0.100 / $0.500 | -50.0% (expected) |
| `openai/gpt-oss-120b` | $0.030 / $0.136 | $0.150 / $0.600 | -80.0% / -77.3% |
| `deepseek/deepseek-v4.1-flash` | $0.050 / $0.150 | $0.028 / $0.080 | **+78.6% / +87.5% dearer** |
| `openai/gpt-oss-20b` | $0.024 / $0.112 | $0.018 / $0.090 | **+33.3% / +24.4% dearer** |
| `z-ai/glm-5.3-flash` | $0.050 / $0.180 | $0.048 / $0.160 | **+4.2% / +12.5% dearer** |

Prices also moved within days: on October 14, `deepseek/deepseek-v4.1-flash:batch` had dearer input ($0.112 vs $0.020) and cheaper output ($0.336 vs $0.891), inverted on both sides by October 19, and shifted again three days later. Before scheduling recurring open-weight jobs, query `/api/v1/models` on the day of submission and compare the active `:batch` route against the sync floor (just as teams verify spot vs. on-demand spreads when tracking [late-2026 cloud GPU prices](/tutorials/cloud-gpu-prices/)).

## OpenRouter Batch API models and latency: Gemini on Vertex vs other providers {#openrouter-batch-models-and-latency}

Across **2.31 million** batches (Nov 22–Dec 20, 2026), OpenRouter logged a **7.0-minute median turnaround** (89.7% under one hour), yet 1,000+ request tail latency splits sharply: **Gemini on Google Vertex hit 37.0 minutes p99 versus 22.0 hours elsewhere**.

Weekly volume grew **8.3×** between launch week (22.5M requests) and the week of November 30 (187.1M requests), holding beta-era median latency at five times the job count. What teams run inside `openrouter batch models` has shifted far beyond trivial tagging. Between November 9 and December 8, 2026, **39.8%** of all batch completion tokens (**58.1 billion** of 146.1 billion, and 139.2 billion all-time) went to reasoning tokens as teams offloaded heavy chain-of-thought runs to asynchronous queues. Over the same 30 days, OpenRouter logged more than **16.6 million** batch requests exceeding 10K context tokens—including **290,000** in the 1M-token context bucket—plus **6.23 million** in-batch tool calls and **24.6 million** all-time Gemini embedding requests.

On OpenRouter's live batch leaderboard through December 21, 2026, weekly subrequest volume concentrates in fast, low-cost reasoning and classification models: `DeepSeek V4.1 Flash 1017` (34M weekly subrequests, +373%), `DeepSeek V4.1 Flash 1214` (18.8M, newly launched—see our [DeepSeek V4.1 Flash 1214 vs 1017 benchmark breakdown](/tutorials/deepseek-v4-1-flash-1214-benchmarks/)), `GPT-6 Luna` (13.8M, +40%), `GLM 5.3 Flash` (10.2M, -8%), and `Claude Haiku 5.5` (6.37M, -42%).

### Gemini on Google Vertex vs all other batch providers

By cumulative volume, Gemini is OpenRouter's largest batch destination at **436.6 million** all-time requests (**217.8 million** from November 22 to December 21), handling individual jobs up to **200,000 requests** across models including [Gemini 4 Neon](/tutorials/gemini-4-neon-benchmarks/) and [Gemini Helium](/tutorials/gemini-helium-benchmarks/) (`$0.75 / $3.75` per 1M tokens in `:batch`, with `$0.0375/M` cache reads). Across all 434,687 finalized Gemini jobs on Google Vertex from November 22 to December 20, **99.2%** completed inside one hour (7.2-minute median, 50.5-minute p99), compared with **87.4%** across 1,868,799 jobs on all other providers combined.

<img src="/images/openrouter-batch-api/turnaround-cdf.jpg" alt="Cumulative distribution chart comparing OpenRouter Batch API job completion share over time for 434,687 Gemini jobs on Google Vertex (99.2% within 1 hr) versus 1,868,799 jobs across all other batch providers (87.4% within 1 hr), November 22 to December 20, 2026" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Cumulative turnaround across 2.30 million finalized jobs (Nov 22–Dec 20, 2026): Gemini on Vertex reaches 99.2% completion inside one hour, while other providers trail across the 24-hour window. Chart: OpenRouter (`openrouter.ai/blog/announcements/batch-api-update/`).*

The spread widens sharply once batch sizes cross 1,000 requests. OpenRouter's December telemetry separates 103,985 large Gemini jobs on Vertex (215.3M requests) from 78,835 large jobs across all remaining providers:

| Large batch metric (1,000+ reqs, Nov 22–Dec 20, 2026) | Gemini on Google Vertex (103,985 jobs) | All other providers combined (78,835 jobs) |
|---|---|---|
| Median (p50) | 7.8 min | 15.5 min |
| 90th percentile (p90) | 14.5 min | 3.3 hrs |
| 95th percentile (p95) | 19.2 min | 6.2 hrs |
| 99th percentile (p99) | 37.0 min | 22.0 hrs |
| Share finishing under 1 hour | 99.7% | 75.4% |

<img src="/images/openrouter-batch-api/large-batch-turnaround.jpg" alt="Horizontal bar chart showing OpenRouter Batch API completion percentiles for batches of 1,000 or more requests: Gemini on Vertex at 7.8m median, 14.5m p90, 19.2m p95, and 37.0m p99 versus all other batch providers at 15.5m median, 3.3h p90, 6.2h p95, and 22.0h p99" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Large-job (1,000+ requests) tail latency from November 22 to December 20, 2026: Vertex holds p99 under 37 minutes, whereas combined non-Vertex providers push p99 close to the 24-hour deadline. Chart: OpenRouter.*

Per-request reliability stayed high over the same four-week window. Across **203.3 million** Gemini batch requests from November 23 to December 20, **99.8%** succeeded overall—running at 99.70% (Nov 23–29), peaking at 99.93% (Nov 30–Dec 6), and dipping slightly to 98.50% (Dec 7–13) and 98.67% (Dec 14–20).

<img src="/images/openrouter-batch-api/reliability.jpg" alt="Line chart of weekly Gemini batch request success rate on OpenRouter from November 23 to December 20, 2026, showing 99.70%, 99.93%, 98.50%, and 98.67% across 203.3 million requests (99.8% overall)" width="1600" height="900" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*Weekly Gemini batch request success rate across 203.3 million requests (Nov 23–Dec 20, 2026), averaging 99.8%. Chart: OpenRouter.*

One scheduling pattern from OpenRouter's earlier September beta report (230k+ batches) still matters if you run non-Vertex providers on a daily cron: **submission hour affected tail latency more than batch size**. Jobs submitted between 5am and noon US Pacific saw p90 turnaround climb to 2.0–4.5 hours (peaking at 4.5 hours at 9am PT, and up to 6.8 hours for 100+ request jobs between midnight and noon PT), whereas submissions after 6pm Pacific stayed under 50 minutes at p90. Shifting nightly evals to evening Pacific hours avoids peak US business-day queues without changing model or code.

## OpenRouter Batch inference architecture: inline streaming, routing, and BYOK {#openrouter-batch-inference-architecture}

**OpenRouter Batch inference** replaces provider-specific JSONL file uploads with a single stream-parsed `POST /api/v1/batches` call up to **200 MB** across seven endpoint schemas, layered over health-aware multi-provider routing and optional Bring Your Own Key (BYOK) cloud storage execution.

### Stream-parsed inline JSON and credit pre-checks

Every batch targets **one model** and **one endpoint** chosen from seven supported request shapes: `/v1/chat/completions`, `/v1/responses`, `/v1/messages`, `/v1/embeddings`, `/v1/images/generations`, `/v1/audio/transcriptions`, and `/v1/audio/speech` (private preview, allowlisted per account). Each element in `requests` carries a unique `custom_id` (capped at 64 characters in live-wire verification by `wcygan/openrouter-batch`) and the same `body` JSON you send synchronously.

To accept 200 MB inline payloads without buffering the entire body in memory, OpenRouter **stream-parses the JSON request**. That architectural choice creates a hard wire rule documented in the quickstart and confirmed in `wcygan/openrouter-batch`: `endpoint`, `model`, `provider`, `completion_window`, and `callback_url` **must serialize before `requests`**. If a serializer sorts keys alphabetically and emits `requests` early—or places `provider` after `requests`—the submit endpoint immediately returns **HTTP 400**.

Before accepting a platform-billed batch, OpenRouter estimates maximum cost against your credit balance and returns **HTTP 402** if funds fall short. For text generation, the estimate reads `max_completion_tokens` (or `max_tokens`) on Chat Completions, `max_output_tokens` on Responses, or `max_tokens` on Messages, falling back to **1,024 completion tokens per request** when omitted; for image generation, it reserves output cost for every requested image (`n`, default 1). Two subtleties matter in production:

- **Long-prompt tier jumps are excluded from the upfront estimate**: if a model's price rises above a prompt-size threshold, every over-threshold row is billed at the higher tier across all its tokens at finalization.
- **`202 Accepted` confirms storage, not validity**: OpenRouter returns `202` with `status: "validating"` immediately, then checks each request asynchronously (invalid rows transition the job to `failed` with `error.message`). Client libraries also note brief `404` responses on polls sent milliseconds after submit due to eventual consistency.

### Health-aware routing, provider pinning, and BYOK

Each batch executes on a single provider. By default, OpenRouter selects the cheapest eligible batch host while tracking live queue wait times, admission lag, and recent failure rates. If the cheapest host accumulates a backlog or starts failing rows, new jobs fail over automatically to the next cheapest healthy peer within the fallback price cap—without double-submitting an already-accepted batch. In OpenRouter's December report, health-aware routing shifted **over 11 million requests** away from an open-weight provider experiencing a **15% failure rate** and **4+ hour backlog**, completing them in minutes on a healthy peer.

That automatic price routing introduces a governance trade-off for open-weight models. In Daniel Rosehill's October 22, 2026 test, an unpinned `deepseek-v4.1-flash` batch routed to third-party host **Sail Research** rather than DeepSeek directly—meaning quantization, serving flags, and data boundaries can differ from a synchronous run unless pinned. Batch mode **rejects `provider.order` and `provider.sort`**; pinning requires top-level `provider.only` alongside `allow_fallbacks: false` (placed *before* `requests`; embeddings batches do not accept `provider`).

For teams with existing cloud commitments or enterprise quotas, **BYOK** skips OpenRouter's balance pre-check: the upstream provider bills inference directly and OpenRouter charges only its BYOK fee. On Google Vertex with BYOK enabled (rolled out per account), you can bypass the 200 MB inline body cap entirely by passing `"input": { "uri": "gs://bucket/file.jsonl" }` (up to **1 GB**, including audio and media files) or `"input": { "uri": "bq://project.dataset.table" }` while retaining OpenRouter's unified request schema, signed webhooks, and spend logs.

## How to use OpenRouter Batch API: submit, signed webhooks, and pagination {#how-to-use-openrouter-batch-api}

To run a production **OpenRouter Batch API** pipeline, post metadata keys before `requests` to `POST /api/v1/batches`, verify `X-OpenRouter-Signature` on an IPv4-reachable HTTPS webhook instead of tight-loop polling, and stream large outputs in 4 MiB pages via `GET /api/v1/batches/{id}/results`.

### 1. Submit a batch with explicit prompt caching and provider pinning

Place `endpoint`, `model`, `provider`, and `callback_url` ahead of `requests`. When rows share a long system prompt or policy exceeding the model's minimum cacheable length (512 tokens on Claude Sonnet 5.6), attach Anthropic's `cache_control` (or `prompt_cache_breakpoint` on OpenAI GPT-5.6 and newer) to the identical prefix block:

```python
import json
import os
from pathlib import Path
import requests

policy = Path("support-policy.md").read_text(encoding="utf-8")
tickets = [
    ("ticket-001", "I was charged twice this month."),
    ("ticket-002", "The export button returns a 500 error."),
]

shared_system = {
    "role": "system",
    "content": [{
        "type": "text",
        "text": policy,
        "cache_control": {"type": "ephemeral", "ttl": "1h"},
    }],
}

# Preserve key order: metadata keys MUST precede "requests" for OpenRouter's stream parser.
payload = {
    "endpoint": "/v1/chat/completions",
    "model": "anthropic/claude-sonnet-5.6",
    "callback_url": "https://api.example.com/webhooks/openrouter-batch",
    "requests": [
        {
            "custom_id": tid,
            "body": {
                "max_tokens": 500,
                "messages": [
                    shared_system,
                    {"role": "user", "content": f"Classify this ticket: {text}"},
                ],
            },
        }
        for tid, text in tickets
    ],
}

resp = requests.post(
    "https://openrouter.ai/api/v1/batches",
    headers={
        "Authorization": f"Bearer {os.environ['OPENROUTER_API_KEY']}",
        "Content-Type": "application/json",
    },
    data=json.dumps(payload),  # preserves insertion order (avoid sort_keys=True)
)
resp.raise_for_status()
batch = resp.json()  # HTTP 202 Accepted, status="validating"
print(batch["id"], batch["provider"], batch["expires_at"])
```

Note the explicit `json.dumps(payload)` without `sort_keys=True`: alphabetical sorting moves `requests` ahead of `url`/trailing keys or breaks languages whose serializers reorder map keys. If you need to lock an open-weight job to a single host, add `"provider": {"only": ["google-vertex"], "allow_fallbacks": false}` immediately after `"model"`.

### 2. Verify signed webhooks (and respect the IPv4 DNS rule)

Setting `callback_url` (or a workspace default webhook URL) triggers one `POST` when the batch reaches `batch.completed`, `batch.failed`, `batch.expired`, or `batch.cancelled`. The webhook payload carries only `event.data.id`; your worker still fetches results over the API. OpenRouter enforces strict delivery checks at submit and pre-delivery:

- The URL must be **public HTTPS** resolving exclusively to public IPs (private/internal DNS fails with `400`; resolver outages fail with retryable `503`).
- **IPv4 is mandatory**: OpenRouter delivers webhooks over IPv4 only, so your hostname must publish at least one public **`A` record**—an IPv6-only (`AAAA`) endpoint silently receives zero deliveries.
- Verify `X-OpenRouter-Signature` (`t=<unix>,v1=<hex>`) by computing HMAC-SHA256 over `<timestamp>,<rawBody>` against the **raw unparsed body** with a 300-second replay window, and deduplicate jobs using `event.id` or `X-OpenRouter-Idempotency-Key` (`<batch_id>-<status>`).

Because a webhook can arrive a few seconds before `GET /api/v1/batches/{id}` reflects the terminal state, enqueue the `batch_id` durably, return `200`, and retry `GET` briefly if the status has not yet flipped. Keep a slow fallback poll (once per minute, backing off to 2 minutes on `429`) for missed deliveries.

### 3. Paginate large results and guard per-row failures

For small batches, `GET /api/v1/batches/{id}` returns `results` inline. For multi-thousand-row jobs—or Google Vertex BYOK file/table jobs where inline `results` stays `null`—stream normalized rows in bounded **4 MiB** pages via `GET /api/v1/batches/{id}/results` (retrying `409` while the batch is still running or finalizing):

```bash
curl "https://openrouter.ai/api/v1/batches/batch_123/results" \
  -H "Authorization: Bearer $OPENROUTER_API_KEY"
```

Every completed batch can still contain row-level errors: check `request_counts.failed` and inspect whether `response` or `error` is populated per item (a corrupted upstream row surfaces as a non-billable row error rather than failing the whole batch). On Anthropic models using structured outputs or tool calling, check each row's stop reason *before* parsing JSON: an HTTP `200` row can still report `stop_reason: "schema_enforcement_failed"` on `/v1/messages` (`finish_reason: "error"` on Chat Completions; `status: "failed"` on Responses), in which case output may be incomplete and client tool calls are omitted.

## OpenRouter Batch API limits: cancellation billing, 30-day retention, and ZDR {#openrouter-batch-api-limits}

Production rollouts of **OpenRouter Batch API** hit four hard operational boundaries: **asymmetric cancellation billing**, **30-day US-only data retention (no Zero Data Retention)**, **provider-specific timeout windows up to 96 hours**, and **payload/concurrency caps returning `413` or `429`**.

### Mid-run cancellation and deletion asymmetry

`POST /api/v1/batches/{id}/cancel` is enabled **per organization** (unenabled orgs receive `403`) and works only on **OpenAI** and **Google Vertex batch jobs** (Anthropic and other providers return `409`; batches still in `validating` also return `409` and must be retried once `in_progress`). OpenAI can take up to 10 minutes to confirm cancellation.

The sharpest billing trap lies in what happens to requests that already finished before cancellation took effect:

| Provider | Partial results returned after cancel? | Billing on already-finished rows | Upstream cleanup via `DELETE /batches/{id}` |
|---|---|---|---|
| **OpenAI** | **Yes** — finished rows stay in `results`; unrun rows in error file show `error.type: batch_cancelled` | Billed at batch rate; unrun rows uncharged | Deletes uploaded input, output, and error files (`upstream.status: unsupported` for batch record) |
| **Google Vertex** | **No** (`results: null`, though BYOK `gs://`/`bq://` `output.uri` remains readable) | **Still billed** for finished rows; unrun rows uncharged | Deletes Vertex batch record + OpenRouter-owned output; caller GCP bucket untouched |
| **Anthropic, Mistral, Fireworks, Google AI Studio** | Cancel unsupported (`409`) | Full run billed | Deletes native batch record + upstream files/datasets (Anthropic takes inline requests, no files) |
| **Together** | Cancel unsupported (`409`) | Full run billed | Deletes uploaded input only; **Together prohibits deleting generated output** |

`DELETE /api/v1/batches/{id}` only succeeds on finalized batches (`409` if still running) and does not issue refunds. If an upstream file-deletion call fails transiently, OpenRouter retries cleanup in the background for up to **30 days** (or until you delete the originating BYOK key).

### Retention, Zero Data Retention (ZDR), and hard quotas

OpenRouter stores submitted batch requests and finalized result artifacts on **US-based infrastructure for 30 days** from when each artifact is written (`410 Gone` afterward; generated image URLs expire after **24 hours**). Because artifacts persist for 30 days, **Batch API cannot run on accounts or models whose privacy settings require Zero Data Retention (ZDR)**, nor does it support non-US regional data residency. Teams handling regulated data that require strict non-retention or enclave guarantees must stay on synchronous ZDR endpoints or confidential compute (see our breakdown of [OpenAI Private Inference vs ZDR](/tutorials/openai-private-inference/)).

Finally, account for four hard payload and feature limits before migrating synchronous workloads:

- **HTTP `413` payload limits**: 200 MB inline JSON body cap, provider-specific request-count caps (commonly 50,000 requests per batch, though Vertex handles up to 200,000), and a default **100-image cap** (`sum(n)`) on `/v1/images/generations`.
- **HTTP `429` account throttles**: per-account limits on batches in progress, requests in progress, and requests submitted per minute (dynamic per account; exact threshold prints in `error.message`).
- **Provider timeout windows**: although `completion_window` only accepts `"24h"`, actual `expires_at` windows are 24 hours on most providers, **48 hours on Google AI Studio**, and **96 hours on Google Vertex** (up to 72 hours queued plus 24 hours executing).
- **Rejected synchronous features**: `stream: true`, OpenRouter's `:online` web search plugin, Chat Completions audio output, image edits/`input_references`, base64 images (outside enterprise allowlists), non-YouTube video URLs, inline base64 audio on `/v1/audio/transcriptions` (must pass public HTTP(S) URLs), and Google-backed batches mixing multiple structured-output JSON schemas in one job.

## OpenRouter Batch API FAQ {#openrouter-batch-api-faq}

### Does OpenRouter support Batch API across all models?

No. As of December 21, 2026, OpenRouter Batch API supports **137 models** with a `:batch` variant across **13 providers**. Submitting a model slug without a batch variant returns `400`, and each batch must use one model and one endpoint.

### What is the difference between OpenRouter batch vs normal sync calls?

Normal synchronous calls execute immediately across all active providers and support streaming, Zero Data Retention, `:online` web search, and `provider.order`/`sort`. OpenRouter Batch API runs asynchronously over a 24-to-96-hour window, retains artifacts for 30 days on US servers (no ZDR), and bills first-party models at roughly 50% of sync rates—though third-party open-weight batch routes must be checked against sync prices on submission day.

### Why does an OpenRouter batch job stay validating or in_progress past 24 hours?

OpenRouter sets `expires_at` based on the upstream provider actually running the batch rather than the `"24h"` `completion_window` input. Google AI Studio allows 48 hours and Google Vertex allows up to 96 hours (up to 72 hours queued for capacity plus 24 hours executing), so a Vertex batch still `in_progress` after 24 hours is operating within normal bounds.

## References {#references}

1. Charles Rockhead (OpenRouter), [Scaling Batch API: reliable and half-price inference at scale](https://openrouter.ai/blog/announcements/batch-api-update/), December 21, 2026.
2. OpenRouter Documentation, [Batch API – Half-Price Asynchronous Inference](https://openrouter.ai/docs/guides/features/batch-api), accessed December 23, 2026.
3. OpenRouter Documentation, [Batch API Quickstart](https://openrouter.ai/docs/batch-quickstart), accessed December 23, 2026.
4. Daniel Rosehill, [OpenRouter-Batch-Notes: Batch vs. Sync Pricing & Provider Routing](https://github.com/danielrosehill/OpenRouter-Batch-Notes/blob/main/notebook/02-batch-vs-sync-pricing.md), live `/api/v1/models` snapshots October 14–22, 2026.
5. Will Cygan, [openrouter-batch: Live-wire verified Rust client for OpenRouter Batch API](https://github.com/wcygan/openrouter-batch), GitHub repository, accessed December 23, 2026.
