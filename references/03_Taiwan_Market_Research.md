# Taiwan Market — Structured Research Conclusions

> **Sample Period:** `2016-12-21` to `2026-12-21` (2,436 trading sessions; weekends/holidays dropped via ≥20% price-change filter while preserving Taiwan Saturday make-up sessions).  
> **Universe:** 89 core Taiwan equities (main study) + expanded 114-stock coverage split into **KT (47 tech) / AY (42 tech) / LZ (25 industrial & consumer)**.  
> **Primary Sources:** `Taiwan/Taiwan_TP_Score_Backtest_Summary.md`, `taiwan_score_backtest.py`, `taiwan_score_v2_backtest.py`, `taiwan_portfolio_v2_backtest.py`, `Taiwan Score V2 Results/`, `Taiwan KT_AY Results/`.  
> **Exact Factor & Score Definitions:** See [01_Scoring_Framework_2_to_minus2.md](01_Scoring_Framework_2_to_minus2.md) (Taiwan estimates `vol` from trailing 1-calendar-month trading-day close returns `ddof=1, n≥10, ×√252`, Wilder 14-session RSI, rolling 1-calendar-month momentum vs `vol × 0.15 / √12`, and evaluates score-weighted daily rewards `Σ s_i·r_i` normalized by `Σ |s_i|`).

---

## 1. Taiwan Market Structure & Bias Audit

### 1.1 Extreme Overnight vs Intraday Split & 7-Component Attribution (`TP lag 1`, Frictionless)
Across the 89-stock universe, equal-weight **overnight returns (`Close → Next Open`) average `+28.4 bps/day`** (median `+27.1 bps`, `+71.5%/yr`), while **intraday returns (`Open → Close`) average `−16.2 bps/day`** (median `−20.5 bps`, `−40.6%/yr`).

| Signal Component | Overnight (`C→O`) | Intraday (`O→C`) | Full Day (`C→C`) | Interpretation |
|---|---:|---:|---:|---|
| **V1 Final Score** | +9.3% ($t=7.17$) | −2.7% ($t=-1.58$) | +6.5% ($t=3.05$) | Edge is 100% overnight; intraday fades |
| **TP direction only (`lag 1`)** | **+12.9% ($t=8.72$)** | +0.5% ($t=0.23$) | **+13.2% ($t=5.17$)** | **Pure TP does NOT fade intraday** |
| TP direction only (`lag 5`, stale) | +4.8% ($t=3.52$) | +0.6% ($t=0.28$) | +5.4% ($t=1.98$) | Half-life decay over 1 week |
| Momentum pass (`+1`) / fail (`−1`) | +7.8% ($t=7.14$) | −4.2% ($t=-2.98$) | +3.4% ($t=1.88$) | Gaps overnight, gives back half intraday |
| **Above stop (`+1`) / below (`−1`)** | −0.6% ($t=-1.08$) | **−3.6% ($t=-3.79$)** | **−4.2% ($t=-3.80$)** | **Statistically significant negative alpha!** |
| 1-month return rank (demeaned) | +16.3% ($t=7.25$) | −14.9% ($t=-4.83$) | +1.1% ($t=0.29$) | Pure price momentum cancels out full-day |
| Today's return (`Close t-1 → t`) | +24.1% ($t=7.40$) | −29.4% ($t=-9.04$) | −5.4% ($t=-1.29$) | Strong overnight continuation + intraday reversal |

- **US tech spillover ruled out**: Regressing Taiwan score overnight excess on equal-weight QQQ overnight returns gives correlation `−0.02`, beta `−0.003`, and unchanged alpha (`+7.3%/yr`).
- **Open/Close alignment & static stock habits ruled out**: Median `O/C` is stable across years (`1.0021` in 2017, `1.0026` in 2021, `1.0034` in 2026); double-demeaning (daily cross-section + per-stock full-sample mean) leaves V1 `lag1` overnight excess at **`+9.5%`** ($t=7.46$) and `c2c` at **`+5.3%`** ($t=2.55$).

### 1.2 Look-Ahead Bias Audit (Fresh TP Revision Event Study)
Day `0` = first session where raw `TP_chg` moves from `0` to `>0` (5,992 events) or `<0` (4,489 events). Excess returns vs universe (bps):

| Relative Session | Fresh TP UP (`C→O / O→C / C→C`) | Fresh TP DOWN (`C→O / O→C / C→C`) | Audit Verdict |
|---|---:|---:|---|
| day −2 | −1.1 / +13.4 / **+12.4** | −6.6 / −3.9 / **−10.6** | Pre-revision drift |
| day −1 | +6.0 / +30.6 / **+36.8** | −5.3 / −6.8 / **−12.0** | Price leads consensus TP updates |
| day 0 (TP changes) | +15.7 / +14.9 / **+30.7** | −6.7 / −10.2 / **−16.9** | — |
| **day +1 (`same` captures)** | +30.0 / +29.0 / **+59.6** | −17.6 / −22.1 / **−39.4** | ⚠️ **Peak reaction — proves `same` is tainted by look-ahead** |
| **day +2 (`lag1` captures)** | +11.3 / +6.8 / **+18.3** | −10.6 / −8.2 / **−18.6** | **Primary realistic benchmark** |
| **day +3 (`lag2` captures)** | +1.8 / +0.4 / **+2.1** | −8.6 / −0.6 / **−9.1** | **Conservative lower bound** (1–2d backfill guard) |
| day +5 | +2.4 / +1.2 / **+3.6** | −5.9 / −7.1 / **−13.2** | Downgrade drift persists longer than upgrade |

- **Survivorship bias**: The 89 / 114-stock universe is a current survivor list (83 listed since 2016), inflating raw long returns and slightly flattering excess returns.

---

## 2. Rule Diagnostics & V1 → V2 Optimization

### 2.1 V1 Per-Rule Diagnostics (`TP lag 1`, Excess vs Universe)

| V1 Sub-Rule | Stock-Days | 1d Excess | 5d Excess | 20d Excess | Diagnosis |
|---|---:|---:|---:|---:|---|
| `R1 (−2)`: TP down, mom fail, RSI ≥ 28 | 20,979 | −7.2 bps | −24.2 bps | −70.7 bps | Strong short |
| `R2 (−1)`: TP down, >stop, mom ok or RSI > 28 | 10,190 | −6.1 bps | −20.0 bps | −73.8 bps | Strong short |
| `R3a (+2)`: TP **UP**, >stop, mom ok | 30,595 | +4.5 bps | +13.8 bps | +53.9 bps | Strong long |
| `R3b (+2)`: TP **FLAT**, >stop, mom ok | 52,620 | +1.1 bps | +8.0 bps | +19.1 bps | Weak (~1/3 of R3a); dilutes `+2` |
| `R4 (+1)`: TP UP, >stop, mom fail | 13,256 | +0.6 bps | −11.4 bps | −16.6 bps | Weak |
| **`R5 (−1)`: TP FLAT, `< stop`, RSI ≥ 28** | 9,568 | **+10.5 bps** | **+21.3 bps** | **+77.1 bps** | **Completely inverted!** |
| **`R6b (0)`: TP UP, `≤ stop`** | 2,852 | **+12.5 bps** | **+24.1 bps** | **+72.1 bps** | **Strongest rebounds discarded** |

### 2.2 Candidate Optimization Benchmark (Why Scheme D / V2 Was Selected)

| Candidate Scheme | Non-Zero | Full (`lag1`) ($t$) | IS `17–21` ($t$) | OOS `22–26` ($t$) | `TP lag 2` ($t$) | 5d Excess (`−2 / −1 / 0 / +1 / +2`) |
|---|---:|---:|---:|---:|---:|---|
| 0. V1 Original | 71% | 6.5% (3.05) | 4.0% (1.51) | 9.1% (2.72) | 4.3% (1.99) | −24 / 0 / −3 / −11 / +10 |
| A. V1 minus Rule 5 | 66% | 8.0% (3.77) | 6.5% (2.57) | 9.5% (2.80) | 5.2% (2.45) | −24 / −20 / 0 / −11 / +10 |
| B. V1 `±2` only | 54% | 7.9% (3.30) | 5.5% (1.97) | 10.2% (2.65) | 5.6% (2.32) | −24 / — / −4 / — / +10 |
| C. TP + Mom (no stop, flat=0) | 42% | 13.8% (5.05) | 14.1% (4.20) | 13.6% (3.16) | 6.7% (2.37) | −21 / −20 / +3 / −6 / +14 |
| **D. V2 (TP + Mom + Flat-Mom=+1)** | **69%** | **10.7% (4.93)** | **9.6% (3.75)** | **11.8% (3.38)** | **6.6% (3.06)** | **−21 / −20 / −2 / +5 / +14** |
| F. Pure TP sign (`+2 / 0 / −2`) | 42% | 13.3% (5.17) | 14.3% (4.64) | 12.3% (3.01) | 6.7% (2.55) | −21 / — / +3 / — / +7 |
| G. Pure TP tiers (`±1%`) | 42% | 15.3% (5.53) | 17.6% (5.26) | 13.0% (2.98) | 7.5% (2.67) | −22 / −20 / +3 / −8 / +14 |

> **Why Scheme D (V2) was chosen over C / F / G:** Pure TP schemes (C/F/G) only score **42%** of stock-days (dropping all TP-flat trending names) and have weaker `lag2` $t$-stats (`2.37–2.67`) and non-monotonic `+1` buckets (`−6` to `−8 bps`). **V2 (Scheme D)** preserves **69%** coverage, delivers the **highest `lag2` $t$-stat (`3.06`)**, and is the **only candidate with strict monotonicity across all 5 buckets**.

### 2.3 V2 Score Distribution & Multi-Horizon Bucket Returns (`C→C`, Excess vs Universe)
- **V2 Stock-Day Distribution (`lag1`):** **`+2`**: `14.6%` | **`+1`**: `32.6%` | **`0`**: `28.3%` | **`−1`**: `4.9%` | **`−2`**: `10.9%` | **Missing**: `8.8%` (vs V1: `+2` `39.5%`, `+1` `6.3%`, `0` `26.2%`, `−1` `9.4%`, `−2` `10.0%`).

| Timing | Horizon | Score `−2` | Score `−1` | Score `0` | Score `+1` | Score `+2` | **`+2` minus `−2` Spread** |
|---|---|---:|---:|---:|---:|---:|---:|
| **`lag1`** | **1D** | −7.2 bps | −5.9 bps | −0.3 bps | +1.5 bps | +4.6 bps | **+11.8 bps** |
| **`lag1`** | **5D** | −21.5 bps | −19.7 bps | −1.8 bps | +5.2 bps | +14.4 bps | **+35.9 bps** |
| **`lag1`** | **20D** | −68.5 bps | −70.7 bps | −7.6 bps | +15.4 bps | +54.0 bps | **+122.5 bps** |
| **`lag2`** | **1D** | −3.8 bps | −5.4 bps | −0.9 bps | +2.1 bps | +1.7 bps | **+5.5 bps** |
| **`lag2`** | **5D** | −17.0 bps | −18.8 bps | −3.1 bps | +5.5 bps | +12.8 bps | **+29.8 bps** |
| **`lag2`** | **20D** | −64.1 bps | −65.5 bps | −9.5 bps | +16.0 bps | +51.8 bps | **+115.9 bps** |

### 2.4 10-Year Calendar-Year Breakdown: V2 vs V1 (`C→C`, Score-Weighted Annualized Excess)

| Year | `lag1` V2 ($t$) | `lag1` V1 | `lag2` V2 ($t$) | `lag2` V1 | V2 Non-Zero Share |
|---|---:|---:|---:|---:|---:|
| 2017 | **+14.2%** (+2.77) | +8.8% | **+9.2%** (+1.87) | +5.4% | 49.2% |
| 2018 | **+12.9%** (+1.88) | +11.7% | +7.4% (+0.98) | +8.2% | 52.4% |
| 2019 | **+4.4%** (+1.03) | −3.2% | **−3.8%** (−0.83) | −9.1% | 63.8% |
| 2020 | **+4.0%** (+0.70) | −1.9% | **+0.3%** (+0.05) | −3.0% | 62.7% |
| 2021 | **+12.5%** (+2.23) | +4.8% | **+9.5%** (+1.66) | +2.9% | 64.2% |
| 2022 | **−4.7%** (−0.82) | −6.6% | **−4.8%** (−0.94) | −5.2% | 61.7% |
| 2023 | **+7.4%** (+1.34) | +5.3% | **+6.4%** (+1.00) | +3.6% | 72.1% |
| 2024 | **+11.3%** (+1.89) | +8.8% | **+11.0%** (+2.10) | +9.0% | 65.0% |
| 2025 | **+27.1%** (+3.81) | +21.1% | **+18.4%** (+2.62) | +15.8% | 70.2% |
| 2026 | **+18.3%** (+1.75) | +17.2% | +13.6% (+1.28) | +16.5% | 69.6% |
| **Full** | **+10.7% (+4.93)** | **+6.5% (+3.05)** | **+6.7% (+3.09)** | **+4.3% (+2.01)** | **63.0%** |

---

## 3. Tradability, Transaction Tax & Hysteresis (V2)

**Taiwan Cost Floor (one-way):** `0.30%` sell transaction tax (`15 bps` avg one-way) + commission/slippage → **`18 bps`** (institutional), **`25 bps`** (standard), **`30 bps`** (high impact). Single-stock borrow (`1%–3%/yr` on shorts) is additional.

| Rebalancing Design (100% Gross, vs Universe) | Lag | Gross / yr | Turnover / yr | Break-Even | Net @ 18 bps ($t$) | Net @ 25 bps ($t$) | IS / OOS (@25bp) |
|---|---|---:|---:|---:|---:|---:|---|
| Daily · all scores | `lag1` | +10.7% | 94.1× | 11.4 bps | −6.2% (−2.83) | −12.8% (−5.74) | — |
| Weekly (Fri) · all scores | `lag1` | +7.2% | 53.0× | 13.5 bps | −2.4% (−1.05) | −6.1% (−2.68) | — |
| Weekly (Fri) · `±2` only | `lag1` | +11.1% | 74.6× | 14.9 bps | −2.3% (−0.64) | −7.5% (−2.10) | — |
| Weekly (Fri) · Long (`+1,+2`) + fut hedge | `lag1` | +4.5% | 46.6× | 9.7 bps | −3.9% (−1.41) | −7.1% (−2.58) | — |
| Bi-weekly (10d) · all scores | `lag1` | +5.4% | 28.0× | 19.4 bps | +0.4% (+0.19) | −1.6% (−0.78) | — |
| **Weekly · enter `±2`, hold until flip** | **`lag1`** | **+9.4%** | **20.8×** | **45.2 bps** | **+5.7% (+2.64)** | **+4.2% (+1.95)** | Positive both |
| **Weekly · enter `±2`, hold until flip** | **`lag2`** | **+7.2%** | **20.9×** | **34.4 bps** | **+3.4% (+1.62)** | **+2.0% (+0.93)** | Positive both |
| EOM snapshot V2 | `lag1` | +2.7% | 15.9× | 16.9 bps | −0.2% (−0.08) | −1.3% (−0.62) | −4.7% / +2.1% |
| **EOM · enter `±2`, hold until flip** | **`lag1`** | **+5.4%** | **6.8×** | **78.6 bps** | **+4.1% (+2.15)** | **+3.7% (+1.90)** | **+2.3% / +5.1%** |
| EOM 20d avg V2 score | `lag1` | +5.6% | 11.8× | 47.0 bps | +3.4% (+1.56) | +2.6% (+1.19) | +1.4% / +3.8% |
| **EOM · 1M-TP + Mom, enter `±2` hold flip** | **`lag2`** | **+5.5%** | **8.4×** | **65.8 bps** | **+4.0% (+1.91)** | **+3.4% (+1.63)** | **+2.5% / +4.4%** |
| EOM 20d avg V2 score | `lag2` | +5.7% | 11.8× | 48.2 bps | +3.6% (+1.62) | +2.7% (+1.25) | +1.8% / +3.7% |

---

## 4. Portfolio Breakdown: KT (47) / AY (42) / LZ (25) / All (114) (`portfolio_summary.csv`, Frictionless)

| Portfolio (Count) | Timing | EW CAGR / Tot / Sh / MDD | **LO Score-Wtd CAGR / Tot / Sh / MDD** | Avoidance CAGR (Sh) | V2 L/S Excess ($t$) | V1 L/S Excess ($t$) |
|---|---|---|---|---:|---:|---:|
| **KT (47 Tech)** | `lag1` | 38.6% / +2,172% / 1.27 / −44.3% | **46.6% / +3,808% / 1.40 / −47.0%** | 42.5% (1.36) | **+11.23% (4.70)** | +7.83% (3.15) |
| **AY (42 Tech)** | `lag1` | 20.2% / +484% / 0.89 / −36.2% | 19.6% / +457% / 0.83 / −47.4% | 20.3% (0.89) | +7.16% (2.82) | +4.06% (1.70) |
| **LZ (25 Ind/Cons)** | `lag1` | 17.7% / +376% / 0.96 / −34.5% | **24.9% / +739% / 1.12 / −30.6%** | 19.2% (1.03) | **+9.26% (2.87)** | +5.01% (1.68) |
| **All (114 Combined)** | `lag1` | 27.2% / +900% / 1.12 / −36.0% | **34.3% / +1,588% / 1.33 / −36.9%** | 29.1% (1.19) | **+11.16% (5.19)** | +6.73% (3.18) |
| **KT (47 Tech)** | `lag2` | 38.6% / +2,172% / 1.27 / −44.3% | **41.2% / +2,627% / 1.27 / −48.1%** | 39.2% (1.28) | **+6.98% (2.86)** | +4.70% (1.83) |
| **AY (42 Tech)** | `lag2` | 20.2% / +484% / 0.89 / −36.2% | 17.2% / +358% / 0.76 / −42.8% | 19.2% (0.86) | +3.86% (1.58) | +3.15% (1.34) |
| **LZ (25 Ind/Cons)** | `lag2` | 17.7% / +376% / 0.96 / −34.5% | **24.9% / +741% / 1.14 / −27.3%** | 18.0% (0.97) | +6.26% (1.90) | +4.98% (1.63) |
| **All (114 Combined)** | `lag2` | 27.2% / +900% / 1.12 / −36.0% | **30.1% / +1,143% / 1.20 / −37.5%** | 27.1% (1.12) | **+7.05% (3.32)** | +4.59% (2.17) |

- **Production takeaway:** Deploy V2 as a **long-book overlay / `−2` avoidance filter** on KT and LZ (using weekly or EOM hysteresis to respect Taiwan's `18–25 bps` cost floor); in AY, use only as a `−2` avoidance signal rather than concentrated LO weighting.
