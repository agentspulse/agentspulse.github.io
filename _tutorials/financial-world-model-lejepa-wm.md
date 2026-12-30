---
layout: article-sky
article_variant: research-review
lang: en
title: "Financial World Model: How LeJEPA-WM Beats Direct Sharpe Training at 27% Compute"
seo_title: "Financial World Model: LeJEPA-WM Architecture & Benchmarks"
description: "How LeJEPA-WM builds a three-stage financial world model with LeJEPA, causal latent prediction, and a Sharpe policy head—plus 2015–2024 backtest benchmarks."
keywords: "financial world model, lejepa wm, lejepa world model, lejepa sigreg, finance world model, Market-1T, gradient SNR, quantitative trading"
tags: [world-models, jepa, quantitative-finance, time-series, self-supervised-learning]
categories: [frontier-research]
permalink: /tutorials/financial-world-model-lejepa-wm/
thumbnail: "/images/financial-world-model-lejepa-wm/cover.png"
og_image: "/images/financial-world-model-lejepa-wm/cover.png"
date: 2026-12-30
last_modified_at: 2026-12-30
author_name: "AgentsPulse Editorial Team"
cover_alt: "LeJEPA-WM three-stage financial world model architecture: Stage 1 LeJEPA encoder with time warps and SIGReg, Stage 2 frozen-encoder causal transformer dynamics model across trading days, and Stage 3 lightweight Sharpe policy head"
cover_width: 1200
cover_height: 675
zoomable_images: true
review_eyebrow: "Quantitative AI architecture review"
research_scope: "Preprint arXiv:2612.41421v1 (December 24, 2026, 24 pages), official fin-ai-lab/learning_to_trade_efficiently repository, and project site, inspected December 30, 2026"
scope_note: "All backtest figures, gradient SNR measurements, and portfolio statistics come from the authors' preprint and replication code. The repository includes source code and unit tests only; licensed Market-1T, CRSP, and WRDS datasets and trained checkpoints are not publicly released, and no independent third-party reproduction exists yet."
dek: "Researchers at Brown University and the University of Chicago Booth School of Business train LeJEPA-WM—a three-stage financial world model—to outscore end-to-end Sharpe optimization (8.55 vs 7.43 net Sharpe on liquid US stocks over 2015–2024) using 27% of its training compute, while showing why early-year backtest gains decay sharply after 2021."
key_takeaways:
  - "LeJEPA-WM freezes each of its three stages in turn: an 8-layer LeJEPA+SIGReg order-book encoder, a 6-layer causal transformer forecasting the next 15-minute window's 64 whitened principal components, and a 2-hidden-layer MLP policy head optimizing net Sharpe across 128-day batches."
  - "A local gradient-estimation criterion shows why staging pays off even when the policy head's own gradient signal-to-noise ratio (SNR) matches direct supervision: predictive training runs at 100–1,000+ initial SNR, letting 95%–98% of FLOPs train the large backbone cleanly while restricting noisy Sharpe gradients to a cheap head."
  - "Across 2015–2024 walk-forward backtests on liquid US equities with WRDS TAQ effective-over-quoted spread costs, LeJEPA-WM reaches 8.55 annualized 15-minute net Sharpe (35.3% participation) at 3.8e17 FLOPs, ahead of Frozen Return (6.81 at 1.2e18 FLOPs) and direct Supervised Sharpe (7.43 at 1.4e18 FLOPs); concatenating world-model and return features raises net Sharpe to 9.61."
  - "In pooled daily portfolio metrics, LeJEPA-WM posts 14.25% annual return and a -0.42% worst day (vs -7.86% for direct supervision), though Frozen Return posts a higher pooled daily Sharpe (6.84 vs 5.93) on lower volatility."
  - "All three architectures suffer steep net-Sharpe decay across the decade—steepest in 2021 right after the late-2020 Vision Transformer release—which the authors attribute mainly to technological look-ahead bias; the results establish finite-compute efficiency rather than asymptotic superiority or live-trading return guarantees."
article_toc:
  - id: "financial-world-model-architecture"
    label: "LeJEPA-WM Architecture"
  - id: "gradient-snr-compute-allocation"
    label: "Gradient SNR & Compute Split"
  - id: "lejepa-wm-benchmarks"
    label: "2015–2024 Benchmarks & Ablations"
  - id: "portfolio-risk-comparison"
    label: "Portfolio Risk & Tail Behavior"
  - id: "technological-look-ahead-bias"
    label: "Look-Ahead Bias & 2021–2024 Decay"
  - id: "reproducibility-and-limits"
    label: "Code, Hardware & Data Limits"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/jepa-world-model-origin-0/"
    title: "JEPA World Model: Inside ORIGIN-0"
    description: "How a 1B action-conditioned JEPA world model trains from scratch across driving and robotics."
  - url: "/tutorials/world-action-model-vs-vla/"
    title: "World Action Model vs VLA: Controlled Benchmarks"
    description: "When predicting environment dynamics outperforms direct end-to-end policy supervision."
  - url: "/tutorials/time-series-foundation-models-edge/"
    title: "Time Series Foundation Models on Edge Devices"
    description: "Latency and accuracy benchmarks across nine streaming time-series foundation models."
---

A **financial world model** trained to forecast abstract market representations before learning how to trade beat direct end-to-end Sharpe ratio optimization across a ten-year US equity backtest using roughly a quarter of the training compute. In a December 24, 2026 preprint titled *Learning to Trade Efficiently with Financial World Models* ([arXiv:2612.41421](https://arxiv.org/abs/2612.41421)), Humzah Merchant, Bradford Levy, and Randall Balestriero (Brown University and the University of Chicago Booth School of Business) introduce **LeJEPA-WM** and test a sharper question than robotics world models usually face: when the downstream objective is already known, realized profit labels exist for every time step, and trades are assumed not to move prices, why spend FLOPs predicting market state instead of optimizing profit directly?

Their answer comes down to gradient noise under finite compute. Realized 15-minute trading profits carry an exceptionally low signal-to-noise ratio, so pushing those noisy gradients through a multi-layer transformer consumes far more FLOPs than training the same transformer on self-supervised latent prediction and leaving the noisy Sharpe objective to a two-layer MLP. Across 2015–2024 walk-forward tests on liquid NYSE, NYSE American, and Nasdaq stocks with measured WRDS TAQ transaction costs, **LeJEPA-WM** reaches **8.55** annualized 15-minute net Sharpe at **3.8×10¹⁷ FLOPs**, compared with **7.43** at **1.4×10¹⁸ FLOPs** for direct supervision—while exposing steep post-2021 performance decay that the authors attribute largely to technological look-ahead bias. This review sits alongside our broader [frontier AI research coverage](/) and our look at [LLM benchmarks for financial services research](/tutorials/chatgpt-for-financial-services-benchmarks/).

<img src="/images/financial-world-model-lejepa-wm/architecture.png" alt="LeJEPA-WM three-stage financial world model architecture: Stage 1 LeJEPA encoder with time warps and SIGReg, Stage 2 frozen-encoder causal transformer dynamics model across trading days, and Stage 3 lightweight Sharpe policy head" width="1400" height="838" loading="eager" decoding="async" data-zoomable title="Click to enlarge" />

*LeJEPA-WM separates representation learning, latent dynamics prediction, and portfolio sizing into three sequentially frozen stages. Figure 1 from Merchant, Levy, and Balestriero (arXiv:2612.41421v1).*

## Financial world model architecture: LeJEPA-WM three-stage pipeline {#financial-world-model-architecture}

LeJEPA-WM splits trading into three sequentially frozen modules—an 8-layer LeJEPA encoder over 15-minute order-book views, a 6-layer causal transformer forecasting the next window's 64 whitened principal components, and a 2-hidden-layer MLP policy head maximizing net Sharpe ratio—so noisy trading gradients never backpropagate through the large transformer backbone.

Unlike robotics systems such as the action-conditioned [JEPA world model architecture in ORIGIN-0](/tutorials/jepa-world-model-origin-0/) or pixel-space [diffusion world models like Atlas](/tutorials/atlas-world-model-architecture/), this **LeJEPA world model** is not action-conditioned. Under the authors' exogenous market assumption—`p(Y | X, w) = p(Y | X)`—each trade incurs a spread cost without altering future market dynamics, eliminating the need to imagine counterfactual price impact.

| Stage | Module & Exact Config (`run_fold.sh`) | Input / Context | Training Objective | Compute & Freezing |
|---|---|---|---|---|
| **Stage 1: Encoder** | ViT-style Transformer: 8 layers, width 144, patch 16 | Single 15-min window of 1 Hz quotes & trades (≥2s/token avg), per-view normalized | LeJEPA (`‖z_a − z_b‖² + λ SIGReg(z)`) on pairs of random time warps (8 knots, strength 0.75) | 250k steps, batch 512 (~10¹⁷ FLOPs shared across all arms); **frozen** |
| **Stage 2: Dynamics Model** | Causal Transformer: 6 layers, width 384, learned pos + day token | Frozen embeddings of current day so far + 2 prior trading days (`--days-back 2`) | MSE on next window's 64 leading whitened principal components (`--dims 64`) | 10 epochs over 10 time-shifted copies (`shift1..shift10`), batch 1024; **frozen** |
| **Stage 3: Policy Head** | 2-hidden-layer MLP (`--hidden 256`) + ridge-initialized linear score `β` | Predicted latent `ẑ_i` plus spread, trailing vol, time of day, and cost level `a_i` | Portfolio net Sharpe `−μ̂ / σ̂` over 22 daily windows, costs ramped over first 10% | 2,000 steps × 128 whole trading days, 10 shifted copies, 3 head seeds per fold |

*Stage specifications combined from Section 4 of arXiv:2612.41421v1 and `scripts/run_fold.sh` in `fin-ai-lab/learning_to_trade_efficiently`. Shared encoder FLOPs (~10¹⁷) are excluded from comparative training FLOP totals across all three arms.*

### LeJEPA SIGReg encoder for 15-minute order-book views

Stage 1 builds on the team's earlier NeurIPS 2026 study *Towards Financial World Modeling* (`arXiv:2610.09048`) and applies **LeJEPA SIGReg** from Balestriero and LeCun ([arXiv:2511.08544](https://arxiv.org/abs/2511.08544)). Rather than using exponential moving average (EMA) teacher networks or stop-gradient tricks to prevent representation collapse, Sketched Isotropic Gaussian Regularization projects embeddings onto random 1D directions and matches each projection to a standard Gaussian in linear time with a single trade-off weight `λ`.

Each 15-minute stock view from Market-1T's 1 Hz top-of-book and candlestick stream is normalized independently so the encoder cannot cheat by memorizing absolute share prices. The sole data augmentation is smooth random time warping (8 knots, strength 0.75), forcing the encoder to learn structural intraday order-book patterns that survive local pacing distortions—a distinct paradigm from general-purpose [time-series foundation models benchmarked for streaming](/tutorials/time-series-foundation-models-edge/).

### Causal transformer dynamics model vs joint training

With the encoder frozen, each trading day is partitioned into consecutive 15-minute windows shifted by a random daily offset between 1 and 899 seconds (generating 10 shifted training copies for LeJEPA-WM and 38 copies for the baselines). The 6-layer causal transformer reads a stock's embedding sequence across the current day and the two preceding trading days, then predicts the next window's representation `ẑ_{k+1}` under standard MSE over its top 64 whitened principal components.

The authors explicitly test and reject end-to-end joint training of the encoder and dynamics model. When the encoder updates under the temporal prediction loss, it lowers MSE by suppressing hard-to-predict price-change signals in favor of slow, persistent features such as quoted spread and volatility—hurting downstream trading utility even as prediction loss drops. Freezing Stage 1 preserves short-horizon price dynamics inside the prediction targets.

### Lightweight Sharpe policy head and batch-size bias

Stage 3 freezes the causal transformer and fits a two-hidden-layer MLP (`width = 256`) that converts each predicted latent `ẑ_i` plus auxiliary state `a_i` (quoted spread, trailing volatility stripped by per-view normalization, time of day, and cost level) into a signed position `w_i`. The linear direction `β` starts from a ridge regression of realized returns on `ẑ`, and the MLP's final layer starts at zero, so training begins from a volatility-scaled return forecast rather than random noise.

Because portfolio Sharpe is nonseparable across time windows, batch size changes both variance and bias. Appendix C (Figure 6) shows that a one-day mini-batch underestimates profit standard deviation by missing cross-day variance and rare extreme windows, inflating in-sample Sharpe estimates by roughly **1.4×** without costs and **1.7×–1.9×** with full costs before training. Training the cheap policy head on **128 whole trading days per step**—eight times the 16-day batch size used by the end-to-end supervised transformer—hits an interior optimum where gradient SNR is high enough without starving the head of weight updates.

<p><strong>Operational note on model pipelines.</strong> Research teams that pair custom PyTorch forecasting models with LLM-assisted evaluation, data-cleaning scripts, or agentic research workflows often juggle separate billing accounts across model providers. Routing those auxiliary LLM API calls through a unified gateway such as <a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=financial-world-model-lejepa-wm" rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> is one way to keep keys and usage tracking in a single place.</p>
<p><small>Disclosure: this page contains an affiliate link. If you sign up through it, we may earn a commission at no extra cost to you.</small></p>

## Predictive world modeling vs direct Sharpe supervision: gradient SNR compute allocation {#gradient-snr-compute-allocation}

Separating prediction from policy learning saves compute even when the policy head's own gradient signal-to-noise ratio (SNR) is no better than end-to-end Sharpe training: allocating **95%–98%** of FLOPs to high-SNR latent prediction cuts total training compute to roughly **27%–29%** of direct supervision.

To formalize why a known objective still benefits from a task-agnostic first stage, Section 3 models whole-batch stochastic gradients at a fixed checkpoint via `SNR = ‖g‖² / tr(Σ)`. Under compute budget `C` and per-evaluation cost `c`, the relative mean-squared gradient estimation error scales as `c / (C · SNR)`. Splitting compute into fraction `α` for the predictor (`c_f, S_f`) and `1 − α` for the policy head (`c_h, S_h`) minimizes total estimation error `V_hier(α) = V_f + V_h` at:

```text
α* = 1 / (1 + sqrt((c_h / c_f) * (S_f / S_h)))
V_hier(α*) / V_s = ( sqrt((c_f / c_s) * (S_s / S_f)) + sqrt((c_h / c_s) * (S_s / S_h)) )²
N_h* / N_f* = sqrt((c_f / c_h) * (S_f / S_h))
```

The algebra exposes the core mechanism: even if `S_h = S_s` (or `S_h < S_s`), having `S_f ≫ S_s` shrinks the first term while a tiny MLP head (`c_h ≪ c_s`) shrinks the second. Most FLOPs go to the clean predictive loss, yet the policy head still gets dozens of cheap gradient evaluations per predictor step. This echoes the computational logic seen in [controlled world action model vs VLA comparisons](/tutorials/world-action-model-vs-vla/), except here the market is exogenous and yields supervision at every bar.

<img src="/images/financial-world-model-lejepa-wm/gradient-snr.png" alt="Start and end gradient signal-to-noise ratio across test years 2014 to 2024 comparing World Model, Frozen Return, Supervised Sharpe, and policy heads" width="1400" height="658" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Diagnostic batch gradient SNR at the start (left) and end (right) of each training stage across folds. Predictive stages start two to three orders of magnitude cleaner than Sharpe supervision, while policy-head SNR closely tracks direct supervision. Figure 3 from arXiv:2612.41421v1.*

| Compute Allocation Route (vs Supervised Sharpe) | First-Stage Compute Share (`α`) | Total Compute Ratio | Policy Head Evals per First-Stage Eval |
|---|---:|---:|---:|
| **World Model — Theoretical (Eq. 4–6, fold range)** | 0.95 (0.92–0.97) | 0.29 (0.19–0.63) | 47 (25–60) |
| **World Model — Empirical (realized FLOPs)** | 0.98 | 0.27 | 20 |
| **Frozen Return — Theoretical (Eq. 4–6, fold range)** | 0.93 (0.88–0.98) | 0.16 (0.03–1.15) | 55 (17–143) |
| **Frozen Return — Empirical (realized FLOPs)** | 0.99 | 0.83 | 5 |

*Table 1 from arXiv:2612.41421v1. Theoretical rows plug end-of-stage gradient statistics into Equations 4–6 before fixed setup costs. The criterion is local to checkpoint gradient precision and does not bound generalization error or out-of-sample Sharpe.*

For LeJEPA-WM, the theoretical compute ratio (**0.29**, below 1.0 in every fold) closely matches the realized **0.27** FLOP ratio. For Frozen Return, theory (**0.16**) and practice (**0.83**) diverge because its end-of-stage gradient SNR stayed at or above 1.0 in five of the eleven folds (Figure 3, right panel), indicating that the return-ranking transformer had not fully converged inside its training budget.

## LeJEPA-WM benchmarks: 2015–2024 net Sharpe, compute, and ablations {#lejepa-wm-benchmarks}

Over ten walk-forward test years (2015–2024) with WRDS TAQ transaction costs, **LeJEPA-WM** posts **8.55** annualized 15-minute net Sharpe on liquid US stocks (**11.86** full sample) using **3.8×10¹⁷ FLOPs**, beating both Frozen Return (**6.81** at **1.2×10¹⁸ FLOPs**) and direct Sharpe supervision (**7.43** at **1.4×10¹⁸ FLOPs**).

All three arms share the exact same frozen LeJEPA encoder, 6-layer causal transformer backbone, walk-forward splits (5-year train, 1-year test; all hyperparameters fixed on the 2014 validation fold), and trading protocol:

- **Universe & liquidity filter:** NYSE, NYSE American, and Nasdaq common stocks priced ≥$5; liquid subset requires ≥$10M trailing 20-day mean daily dollar volume, trades in ≥20% of 1-minute bars, and ≥$1B prior-close market cap. Models train once on the full universe and are graded on both samples.
- **Execution & cost model:** 22 decision windows per day (skipping the first three and last 15-minute bars). Trades enter 10 seconds into each window (blocking trivial quote-bouncing), close at 15 minutes, hedge with the VTI market ETF, and pay each stock-day's measured effective-over-quoted spread ratio (**EFQ** from WRDS Intraday Indicators) times the window's quoted spread at entry and exit. EFQ is never fed to any model.
- **Minimum position filter:** Before grading, any trade smaller than the model's training-period root-mean-square size is zeroed out, preventing tiny residual weights from paying spread without intending a trade.

<img src="/images/financial-world-model-lejepa-wm/compute-scaling.png" alt="Net Sharpe ratio and percent traded against training FLOPs on liquid US stocks for World Model, Frozen Return, and Supervised Sharpe" width="1400" height="669" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Liquid-stock 15-minute annualized net Sharpe (left) and trading participation (right) versus training compute across three seeds (2015–2024 mean, excluding ~10¹⁷ shared encoder FLOPs). Figure 2 from arXiv:2612.41421v1.*

| Model / Ablation Variant (2015–2024 Mean, 3 Seeds) | Shifted Copies | Training FLOPs | Liquid Net Sharpe (% Traded) | Full Sample Net Sharpe (% Traded) |
|---|---:|---:|---:|---:|
| **LeJEPA-WM (World Model)** | 10 | 3.8×10¹⁷ | **8.55** (35.3%) | **11.86** (33.6%) |
| **Frozen Return (pairwise rank softplus)** | 38 | 1.2×10¹⁸ | 6.81 (28.5%) | 8.71 (27.0%) |
| **Supervised (Sharpe end-to-end)** | 38 | 1.4×10¹⁸ | 7.43 (21.1%) | 9.43 (19.0%) |
| **World Model + Frozen Return (concatenated)** | 10 + 38 | — | **9.61** (44.0%) | **12.66** (42.0%) |
| Encoder only — latest embedding (no dynamics) | 38 | 4.2×10¹⁷ | 1.08 (1.5%) | 1.69 (1.3%) |
| Encoder only — latest + mean of earlier embeddings | 38 | 4.2×10¹⁷ | 3.22 (4.2%) | 4.37 (3.7%) |
| Encoder only — latest four embeddings | 38 | 4.2×10¹⁷ | 1.90 (2.6%) | 2.69 (2.3%) |

*Combined from Tables 2 and 3 of arXiv:2612.41421v1. Net Sharpe is annualized from 15-minute window profits (`×√(252×22)`). Shared encoder pretraining (~10¹⁷ FLOPs) is omitted from all FLOP figures.*

Two ablations clarify where the edge actually comes from:

1. **The frozen encoder alone cannot trade profitably.** Feeding the policy head the latest frozen LeJEPA embedding without Stage 2 yields just **0.56** liquid net Sharpe on 10 copies (**1.08** on 38 copies). Even adding fixed summary averages of prior embeddings across 38 copies (4.2×10¹⁷ FLOPs—more compute than LeJEPA-WM) tops out at **3.22** net Sharpe with only **4.2%** participation. Sequence-level latent forecasting drives the gain.
2. **Latent prediction and return ranking are complementary.** Concatenating LeJEPA-WM's predicted latent `ẑ` with Frozen Return's 64 hidden-state principal components and retraining one policy head pushes liquid net Sharpe to **9.61** (44% traded) and full-sample net Sharpe to **12.66** (42% traded). The self-supervised world model retains market structure—order-flow regimes, liquidity dynamics, cross-window transitions—that pure return ranking discards.

## Financial world model portfolio risk: World Model vs Frozen Return vs Supervised {#portfolio-risk-comparison}

Converted into pooled daily market-neutral portfolios over 2015–2024 (liquid stocks, after costs), **LeJEPA-WM** leads in annual return (**14.25%**) and diversification (top 10 stocks: **4.2%** of profit; worst day: **−0.42%**), while **Frozen Return** posts a higher daily Sharpe (**6.84 vs 5.93**) and **Supervised (Sharpe)** drops **−7.86%** on its worst day.

To evaluate investor-level risk, Appendix C.1 averages each arm's nine models per fold (three first-stage seeds × three policy heads for the staged models; three seeds for Supervised) scaled to equal mean gross exposure. Capital per year is defined ex post as the arm's largest gross stock exposure in any 15-minute window; scaling capital shifts percentage returns and alpha proportionally while leaving Sharpe ratios and `t`-statistics unchanged.

<img src="/images/financial-world-model-lejepa-wm/growth-of-dollar.png" alt="Growth of 1 dollar invested from 2015 to 2025 after costs for World Model, Frozen Return, and Supervised Sharpe compared against VTI, SPY, IWM, and QQQ" width="1400" height="607" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Growth of $1 after costs on liquid stocks (2015–2024) alongside VTI, SPY, IWM, and QQQ for scale. All three strategies hold 15-minute VTI-hedged intraday positions with zero overnight exposure. Figure 5 from arXiv:2612.41421v1.*

| Portfolio Metric (2015–2024, Liquid Stocks, After Costs) | LeJEPA-WM (World Model) | Frozen Return | Supervised (Sharpe) |
|---|---:|---:|---:|
| Annualized Return (%) | **14.25** | 10.49 | 11.43 |
| Annualized Volatility (%) | 2.40 | **1.53** | 4.50 |
| Pooled Daily Sharpe Ratio | 5.93 | **6.84** | 2.54 |
| Six-Factor Alpha, %/yr (`t`-stat) | **12.59** (9.4) | 8.83 (12.3) | 9.71 (6.1) |
| Market Beta (`s.e.`) | −0.004 (0.009) | −0.003 (0.005) | 0.000 (0.005) |
| Six-Factor `R²` (%) | 1.2 | 0.6 | 0.2 |
| Worst Day (%) | **−0.42** | −0.44 | −7.86 |
| Worst Month (%) | **−0.46** | −0.67 | −7.23 |
| Months with a Gain (%) | 92.5 | **93.3** | 83.3 |
| Unique Stocks Traded | 3,014 | 3,025 | 2,681 |
| Profit Share of Top 10 Stocks (%) | **4.2** | 6.0 | 25.8 |

*Table 4 from arXiv:2612.41421v1 (2,516 trading days; Fama–French five factors plus momentum with Newey–West standard errors). Pooled daily Sharpe differs from the per-year 15-minute window Sharpe reported in Table 3.*

Three risk-structure differences stand out across the table:

- **Zero daily factor exposure:** Because every position closes inside 15 minutes against VTI and carries no overnight inventory, market betas stay within one standard error of zero and all six Fama–French + momentum factors explain at most **1.2%** of daily variance (`R²`).
- **Why Frozen Return beats LeJEPA-WM on pooled daily Sharpe:** LeJEPA-WM's 2.40% daily volatility is elevated largely by three outsized positive days of **+2.5% to +3.4%** during March 2020's pandemic turbulence (visible as the jump in Figure 5), whereas Frozen Return kept volatility at **1.53%** with zero losing quarters across the decade. On the full stock universe (Table 5), LeJEPA-WM retakes the pooled daily Sharpe lead (**8.07** vs **7.38** for Frozen Return and **4.22** for Supervised).
- **Direct supervision concentrates tail risk:** Although all three arms share a similar median profit per traded dollar (2.0–2.6 bps across stocks), Supervised (Sharpe) derives **25.8%** of its 10-year profit from just ten tickers—led by volatile names such as AMC (+6.60% of capital) and MRTX (+5.45%)—while losing **−7.89%** on a single stock (TWNK). By contrast, no single stock moves LeJEPA-WM's 10-year total by even 0.8% of capital (best: JELD +0.78%; worst: HSIC −0.48%).

## Technological look-ahead bias in financial world models: 2021–2024 decay {#technological-look-ahead-bias}

Every model in the study loses most of its absolute net Sharpe between 2014 and 2024—with the steepest drop in **2021**—and the authors warn that early double-digit Sharpe figures likely reflect **technological look-ahead bias** rather than returns achievable live in 2015.

Even with survivorship-bias-free universes, strict walk-forward training, and hyperparameters locked on 2014, applying post-2020 transformer architectures retrospectively to 2015–2019 order books gives the model an algorithmic edge contemporary participants did not possess. Merchant, Levy, and Balestriero note that the sharpest drop arrives in 2021, immediately after the Vision Transformer paper appeared in late 2020. As better models spread across market participants, short-horizon order-book patterns get competed away.

<img src="/images/financial-world-model-lejepa-wm/sharpe-by-year.png" alt="Year-by-year net Sharpe ratio and percent traded from 2014 to 2024 showing decline across all models with World Model staying positive while Supervised Sharpe turns negative in 2023 and 2024" width="1400" height="647" loading="lazy" decoding="async" data-zoomable title="Click to enlarge" />

*Annual out-of-sample net Sharpe (left) and trading participation (right) from 2014 (validation fold) through 2024 on liquid stocks. All three methods decay across the decade; Supervised (Sharpe) drops below zero in 2023–2024 while LeJEPA-WM stays positive. Figure 4 from arXiv:2612.41421v1.*

Two empirical signals help separate regime decay from training breakdown:

- **Relative advantage widens in recent years:** In 2023 and 2024, direct Supervised (Sharpe) falls into negative net Sharpe territory and its trading participation collapses toward zero, whereas LeJEPA-WM and Frozen Return maintain positive net Sharpe (above 1.0 in both years in Figure 4) and steady participation. Because gradient SNR shows no matching downward trend across folds (Figure 3), optimization mechanics did not break—either 2014-tuned hyperparameters aged poorly or market efficiency rose faster than direct supervision could adapt.
- **Models still go stale without annual retraining:** Appendix Figure 8 evaluates each fold's trained weights on subsequent years without retraining and finds rapid performance decay across all arms. Direct supervision keeps positive net Sharpe slightly longer when frozen in place, likely due to its narrower, more selective trade filter.

## Finance world model reproducibility: code, 80 GB GPU memory, and licensed data limits {#reproducibility-and-limits}

The official `fin-ai-lab/learning_to_trade_efficiently` repository publishes the full Python 3.12 / PyTorch training, grading, and plotting codebase, but **no market data, trained weights, or result files** are included, and replicating a fold requires licensed institutional feeds plus an **80 GB CUDA GPU**.

Anyone adapting this **finance world model** pipeline to proprietary tick data or another noisy decision domain should account for four concrete boundaries verified in the paper and repository:

1. **Licensed data dependencies:** Running `scripts/run_fold.sh` requires four external licensed sources configured via environment variables (`CFWM_RAW` 1 Hz top-of-book & trade snapshots, `CFWM_CRSP` CRSP daily files, `CFWM_WRDS` WRDS Intraday Indicators for EFQ spreads, and `CFWM_MINUTE_BARS` 1-minute trade bars for liquidity filtering), alongside the public pinned `stable-finance` helper library. Only unit tests (`uv run pytest -q`) run without data or a GPU.
2. **VRAM footprint favors staged training:** Each reported run used a single 80 GB CUDA GPU. End-to-end Supervised (Sharpe) holds three shifted sets on GPU (~73 GiB VRAM), whereas staged policy-head training caches frozen embeddings and rotates six sets through GPU memory (`--pool-at-once 2`) for fast 2,000-step sweeps.
3. **Finite-compute scope, not asymptotic proof:** Section 6 explicitly flags that Supervised (Sharpe) is still climbing steeply at `1.4×10¹⁸` FLOPs (Figure 2) and Frozen Return has not converged in five of eleven folds. Under substantially larger compute budgets—or architectures tuned separately per objective instead of forced to share one backbone—either baseline could close or reverse the gap.
4. **Exogenous dynamics limit capacity:** Unlike robotics pipelines that wrestle with [compounding rollout failure modes in robot world models](/tutorials/robot-world-model-simulated-failures/), LeJEPA-WM never simulates multi-step price impact from its own orders. That keeps single-step latent prediction clean at 15-minute horizons, but scaling capital to sizes that move top-of-book quotes would break the `p(Y | X, w) = p(Y | X)` assumption and require action-conditioned market simulation.

For engineering teams working on low-SNR forecasting and control—whether intraday equities, energy dispatch, or ad bidding—the practical engineering step is to measure the gradient SNR gap between self-supervised latent prediction and your task loss before training a large sequence backbone end to end. When `S_f ≫ S_s` and a lightweight head suffices for the decision rule, freezing a task-agnostic predictor and shifting 95% of FLOPs upstream delivers roughly 3.7× lower training FLOPs than end-to-end supervision (27% compute ratio) alongside far tighter tail risk.

## References {#references}

1. Humzah Merchant, Bradford Levy, and Randall Balestriero, [Learning to Trade Efficiently with Financial World Models](https://arxiv.org/abs/2612.41421), arXiv:2612.41421v1, December 24, 2026.
2. Financial AI Lab (Brown University & University of Chicago Booth), [learning_to_trade_efficiently Official Repository](https://github.com/fin-ai-lab/learning_to_trade_efficiently), GitHub (code and `scripts/run_fold.sh`), accessed December 30, 2026.
3. Financial AI Lab, [Learning to Trade Efficiently Project Page](https://fin-ai-lab.github.io/learning_efficiently_website/), December 2026.
4. Randall Balestriero and Yann LeCun, [LeJEPA: Provable and Scalable Self-Supervised Learning Without the Heuristics](https://arxiv.org/abs/2511.08544), arXiv:2511.08544v3, November 2025.
5. Humzah Merchant, Alec Guthrie, Simon Mahns, Randall Balestriero, and Bradford Levy, [Towards Financial World Modeling](https://arxiv.org/abs/2610.09048), NeurIPS 2026 (arXiv:2610.09048).


