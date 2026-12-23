---
name: tp-upgrade-research
description: Institutional quant research framework, +2/+1/0/-1/-2 target-price scoring rules, market-structure guardrails, and empirical backtest conclusions across Hong Kong (HK Top100), US (QQQ, SPY, FTST, Peer Pairs, Coverage Sector-Neutral), and Taiwan (89 & 114-stock KT/AY/LZ universes). Use whenever evaluating TP-revision signals, scoring stocks on the +2 to -2 scale, designing or auditing backtests, reviewing portfolio overlays, or answering questions on HK/US/Taiwan TP strategy performance and methodology.
---

# TP Upgrade Cross-Market Quant Research Skill

Use this skill whenever the user asks about **target-price (TP) revision strategies**, **`+2 / +1 / 0 / -1 / -2` scoring**, **HK Top100 / US QQQ / Taiwan market structure**, or **new backtest / portfolio-construction design** built on this research.

---

## 1. Non-Negotiable Quant Guardrails (Enforce Always)

1. **Never trust `TP same` (same-day close) results.**
   - Both US QQQ (`86.7%` → `20.1%` CAGR) and Taiwan (`day +1` event peak `+59.6 / −39.4 bps`) prove same-day TP prints carry severe timestamp look-ahead.
   - Always report **`lag1`** as the primary realistic benchmark and **`lag2`** as the conservative lower bound (guarding against 1–2 day Bloomberg backfilling).
2. **Never add trailing stops or near-high price filters to TP scores.**
   - Empirically counterproductive in all three markets:
     - **Taiwan V1:** TP-flat/up stocks below stop rebounded **`+72 to +77 bps`** over 20d.
     - **HK D1:** Score `0` (TP up, below 30d stop) delivered **`+19.6 bp/d`** (beating `+2` at `+10.4 bp/d`); hard stops cut `|rule|` return from `+1,572%` to `+929%`.
     - **US QQQ:** `Filtered 0` (below 85% month high) returned **`+70.3 bps`** (1D) / **`+116.1 bps`** (5D); monthly trailing stops lowered 50/50 CAGR (`85.8% → 78.4%`) and worsened MDD (`−13.1% → −19.2%`).
3. **Always enforce market-specific execution, cost, and data-hygiene rules.**
   - **Hong Kong (HK Top100):** Mask runs of **≥ 10 identical consecutive dividend yields** to `NaN` (fixes frozen yields like `1918 HK` at `43.25%`); use `20D ADV` volume ranking excluding `5, 9987, 1177` (not BQL primary-company filter, which drops A+H & US-listed HK lines); production = **Weekly (Tue/Thu, weekday `|t| < 1.3`) D1 Long (`30%` rank buffer, `λ = 0.5`) hedged with HSCEI futures at holdings beta**.
   - **US QQQ:** Prefer **Top 10 Long-Only (V2, no 85% filter)** with dynamic `+2` (`2×`) / `+1` (`1×`) weights capped at 100% (`1D lag1 V2` CAGR `20.11%`, Sharpe `0.84` vs QQQ ETF `17.12%`). Pair with a portfolio-level **Volatility Target** overlay (15%–20% target vol, pending implementation). Do **not** deploy standalone peer pairs or sector-neutral 10D baskets (fail OOS & multiple-testing after `10 bps` cost + `1%` borrow + `0%` cash normalization).
   - **Taiwan:** `0.30%` sell tax sets a **`18–25 bps` one-way cost floor** — daily/weekly full rebalancing is guaranteed to lose money (`11–15 bps` break-even). Use **hysteresis (`enter ±2, hold until flip`)** or **monthly `1M-TP + Momentum`** (`34–79 bps` break-even), or deploy V2 as a **long-book overlay / `−2` avoidance filter** on KT / LZ portfolios.
4. **Concentrate decisions on `±2` extremes.**
   - Middle tiers (`+1 / 0 / −1`) exhibit weak monotonicity and high churn; demote `TP flat + momentum pass` from `+2` to `+1` so `+2` stays pure to fundamental upgrades.

---

## 2. Quick-Reference V2 Scoring Matrix (`3 × 2` TP × Momentum)

- **Momentum Hurdle (strict `>`):** $\text{momentum}_{i,t} > \text{vol}_{i,t} \times \dfrac{0.15}{\sqrt{12}} \approx 0.043301 \times \text{vol}_{i,t}$
- **Missing inputs:** Leave score `NaN` (never coerce missing `TP_chg` to `0`).

| Score | Condition | Portfolio Role |
|---:|---|---|
| **+2** | TP **up** (`> +EPS`) AND 1M momentum **passes** | Core long / `2×` weight (QQQ Top 10) / hysteresis long entry |
| **+1** | TP **up** (momentum fails), **OR** TP **flat** AND 1M momentum **passes** | Secondary long / `1×` weight (QQQ Top 10) |
| **0** | TP **flat** (`|TP| ≤ EPS`) AND 1M momentum **fails** | Neutral / cash |
| **−1** | TP **down** (`< -EPS`) AND 1M momentum **passes** | Caution / light short |
| **−2** | TP **down** AND 1M momentum **fails** | Core short / avoidance filter / hysteresis short entry |

> **Market-specific factor nuances:** `vol` and `momentum` windows differ slightly across US QQQ (Bloomberg `vol`, MTD return), Taiwan (1-calendar-month `vol` `ddof=1, n≥10`, rolling 1M return), and HK (252D `vol` `min_periods=60`, 21-trading-day return, 7-row `TP_1W`). Always check `references/01_Scoring_Framework_2_to_minus2.md` before coding or comparing numbers.

---

## 3. Reference Routing (Progressive Disclosure)

Load only the specific file(s) needed for the user's question:

| User Topic / Question | Read This Reference File |
|---|---|
| Cross-market overview, boss summary, universal laws | [references/00_README_Executive_Summary.md](references/00_README_Executive_Summary.md) |
| Exact formulas (`vol`, `momentum`, `TP_chg`, `RSI`, `stop`, `EMA`, rank buffer, `λ`, hysteresis, beta hedge, HAC $t$-stat) & V1/V2/Excel/FTST decision tables | [references/01_Scoring_Framework_2_to_minus2.md](references/01_Scoring_Framework_2_to_minus2.md) |
| US QQQ Top 10 Long-Only (full grid, 2019–26 yearly, multi-horizon buckets, Volatility Target spec), QQQ L/S, SPY, FTST | [references/02_US_QQQ_and_ETF_Research.md](references/02_US_QQQ_and_ETF_Research.md) |
| Taiwan overnight/intraday split, look-ahead event study, V1→V2 optimization (Schemes 0–G), 2017–26 yearly, transaction tax & hysteresis, KT/AY/LZ portfolios | [references/03_Taiwan_Market_Research.md](references/03_Taiwan_Market_Research.md) |
| US Peer Pairs (6/9/10 pairs, corporate actions, multiple testing) & Coverage Sector-Neutral (12-signal OOS screen, Target Upside holdout) | [references/04_US_Pairs_and_Sector_Neutral.md](references/04_US_Pairs_and_Sector_Neutral.md) |
| Hong Kong Top100 (5-stage FTST replication audit trail, stale-dividend fix, 2017–26 yearly, D1/D10 rule tiers, turnover/hysteresis, weekly Tue/Thu + HSCEI futures hedge) | [references/05_Hong_Kong_Market_Research.md](references/05_Hong_Kong_Market_Research.md) |
