# Hong Kong Market (HK Top100) — Structured Research Conclusions

> **Sample Period:** `2016-12-07` to `2026-12-07` (2,460 trading sessions, 571 historical HK equities).  
> **Universe:** Daily top 100 HK equities ranked by 20-day average turnover (`20D ADV = mean(volume × P_HKD)`), excluding primary-listed-elsewhere fungible lines (`5 HK` HSBC, `9987 HK` Yum China) and `1177 HK`, with new IPOs admitted on `L+1`.  
> **Primary Sources:** `HK Top100/CLAUDE.md`, `ls_dashboard/ftst_replica.py`, `ls_dashboard/replica_rule_tiers.py`, `ls_dashboard/rule_strat.py`, `ls_dashboard/output/replica_rule_tiers.csv`, `strat_returns.json`, `replica_deciles.json`.  
> **Exact Factor & Score Definitions:** See [01_Scoring_Framework_2_to_minus2.md](01_Scoring_Framework_2_to_minus2.md) (HK rule tiers use 252-day `vol` with `min_periods=60`, 21-trading-day momentum vs `vol × 0.15 / √12`, 14-day Wilder RSI, 30-day rolling `hl30` long/short stop, and 7-row `TP_1W` from `TP.xlsx`).

---

## 1. FTST Composite Replication & Data-Hygiene Audit Trail

Replicating Bloomberg FTST model `HKTOP100+Div+MOM+TP1W+Daily` uncovered **five critical data/construction traps** that explain nearly the entire gap between naive backtests (`+17.3%`) and Bloomberg FTST (`+107.67%` in H1 2026):

| Replication Stage | H1 2026 D1 | H1 2026 D10 | H1 2026 QSpread | Full 10Y QS (0 bp / Sharpe) | Key Diagnostic Lesson |
|---|---:|---:|---:|---:|---|
| 1. Percentile rank + per-factor NA + `TP_chg.xlsx` | +17.3% | −11.9% | +28.3% | — | Wrong score construction (FTST uses z-scores, not percentiles) |
| 2. Z-score sum + STRICT NA (`35/35/30`) | +68.5% | −33.4% | +146.4% | — | Confirms most of the gap was z-score + STRICT NA, not look-ahead |
| 3. Replace flickering `TP_chg.xlsx` with 7-row `TP.xlsx` | +91.9% | −38.5% | +204.4% | +1,492% (1.00) | FTST `UF_TP_1W` = `TP(t)/TP(t-7) - 1`, retaining revisions for a full week |
| 4. **Stale dividend filter (`≥ 10` identical days → `NaN`)** | +104.4% | −36.2% | +209.7% | +2,505% (1.17) | Frozen yields (`1918` Sunac at `43.25%`) blew up div z-scale; D1 corr jumps to `0.976` |
| 5. **Volume.xlsx ADV universe (`L+1` IPOs, drop 5/9987/1177) + `DIV_unfiltered`** | **+110.1%** | **−36.1%** | **+218.0%** | **+2,544% (1.17)** | Reproduces FTST lists on 12-01 & 12-03 **exactly**; Univ corr `0.9975`, N.A. corr `0.994` |
| **Bloomberg FTST Official Benchmark** | **+107.67%** | **−39.52%** | **+232.96%** | — | 1Y (`2025-12-08 → 2026-12-07`): FTST `+57.3 / −55.0 / +228.4%` vs Replica `+56.0 / −52.8 / +210.3%` |

- **Timing verification:** Daily correlation against FTST's 1Y export confirms **no look-ahead** in `FCGL_MOM` (`RT100` = total return confirmed via `TRI.xlsx`, MAE `0.028`).
- **Universe caveat:** Using BQL `equitiesuniv(['ALL','PRIMARY'])` drops all A+H H-shares (`1398, 3968, 2601, ...`) and US-listed HK lines (`9988, 9618, 9999, ...`), missing 25/100 names. Always use HK-exchange `20D ADV` ranking excluding only fungible primary-elsewhere lines (`5, 9987`) and `1177`.

---

## 2. 10-Year Calendar-Year Performance of HK FTST Replica (`replica_deciles.json`, 0 bps, TRI)

| Year (Days) | Universe (`U_n`) | D1 Long (`_n`) | D10 Short (`_n`) | **QSpread (`_n`, FTST timing)** | **QSpread (`_c`, `t−1` tradable)** |
|---|---:|---:|---:|---:|---:|
| 2017 (246) | +41.1% | +54.5% | +30.4% | +18.3% | −4.4% |
| 2018 (246) | −17.2% | −7.9% | −37.2% | +42.8% | +32.8% |
| 2019 (246) | +18.0% | +0.5% | +11.9% | −13.1% | −18.6% |
| 2020 (248) | +27.6% | +43.2% | −6.4% | +49.4% | +44.2% |
| 2021 (247) | −13.7% | +30.8% | −29.7% | +69.5% | +42.6% |
| 2022 (246) | −17.7% | −25.0% | −51.2% | +25.1% | −5.0% |
| 2023 (243) | −18.6% | +7.9% | −21.7% | +27.2% | +33.2% |
| 2024 (246) | +8.5% | +37.1% | +5.5% | +17.9% | −7.3% |
| 2025 (246) | +27.9% | +65.2% | +27.6% | +25.3% | +12.9% |
| **2026 (230)** | **−21.3%** | **+54.3%** | **−51.6%** | **+198.8%** | **+110.2%** |
| **Full 10Y (0 bp)** | — | **+675.6%** | **−84.8%** | **+2,544% (Sharpe 1.17)** | **+494% (Sharpe 0.72)** |

- **Regime warning:** `2026` (`+198.8%` `_n` / `+110.2%` `_c`) is an extraordinary outlier year; typical annual QSpread is `+18% to +50%` gross before costs, and daily turnover of `~71%/day` wipes out unbuffered daily QSpread at `20 bps` (`−20.1%` total).

---

## 3. `+2 / +1 / 0 / -1 / -2` Rule-Tier Diagnostics Inside D1 / D10 (`replica_rule_tiers.csv`)

Applying V1 rule scores (`hl30` 30-day stop, FTST timing, `TRI`, frictionless) inside D1 (~7.9 names) and D10 (~7.0 names):

### 3.1 Excess Return vs Top100 EW by Score Tier (bps/day per name)

| Leg | Score Tier | Full 2016–26 Excess ($t$) | Cum. Return | IS `<2022` Excess | OOS `2022+` Excess | Avg Names (Active %) | Structural Diagnosis |
|---|---:|---:|---:|---:|---:|---:|---|
| **D1 Long** | **+2** | **+10.4 bp/d (+2.82)** | **+764.6%** | +3.7 bp/d | **+19.1 bp/d (+2.57)** | 4.7 (96%) | **Core long engine; stronger OOS** |
| **D1 Long** | +1 | −4.6 bp/d (−0.79) | −62.4% | −5.7 bp/d | −3.2 bp/d | 1.8 (58%) | Weak; drags long leg |
| **D1 Long** | **0** | **+19.6 bp/d (+2.43)** | **+965.5%** | +30.6 bp/d | +6.7 bp/d | 2.1 (54%) | **TP up below 30d stop (dip rebounds)** — mirrors Taiwan & US! |
| **D1 Long** | −1 / −2 | +2.2 / −10.1 bp/d | +41% / −33% | +3.6 / −12.9 | +0.9 / −7.3 | 1.5 / 1.5 | `−2` inside D1 underperforms; avoidance flag |
| **D1 Total** | **All** | **+7.7 bp/d (+2.98)** | **+675.6%** | +5.2 bp/d | **+10.7 bp/d (+2.64)** | 7.9 (100%) | **Highly consistent long-side alpha** |
| **D10 Short** | **−2** | **−10.3 bp/d (−2.17)** | **−85.3%** | −13.8 bp/d | −6.4 bp/d | 3.8 (92%) | **Primary short driver** (negative = profitable short) |
| **D10 Short** | −1 / 0 / +1 | +0.8 / −4.0 / −0.3 bp/d | −50% to −32% | +4.6 / −0.4 / −2.4 | −5.2 / −7.8 / +3.8 | 1.8 / 2.3 / 1.4 | Weak middle-tier differentiation |
| **D10 Short** | +2 | −15.0 bp/d (−1.84) | −41.6% | −3.8 bp/d | −43.4 bp/d | 1.3 (22%) | Rare trigger (small sample) |
| **D10 Total** | **All** | **−6.8 bp/d (−2.91)** | **−84.8%** | −6.5 bp/d | −7.2 bp/d | 7.0 (100%) | Short `−2` weakened in recent 1Y (`−9.1 bp/d`) |

### 3.2 Complete D1 / D10 Rule-Weighted Strategy Table (`rule_strat.py`, Daily Reset, No Borrow)

| Strategy | Net Hedged | Cost | Total Return | CAGR | Sharpe | Max DD | H1-26 | 1Y | Turnover / Avg L / S / Net | Long / Short Book Cum. |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|---|
| **`ew` (Baseline)** | No | 0 bp | +2,544.3% | +40.0% | **+1.17** | −36.5% | +218.0% | +210.3% | 71.4%/d · 100% / 100% / 0% | +675.6% / +86.5% |
| `ew` | No | 10 bp | +359.9% | +17.0% | **+0.64** | −48.4% | +195.5% | +159.8% | — | — |
| `ew` | No | 20 bp | −20.1% | −2.3% | **+0.10** | −74.9% | +174.5% | +117.5% | — | — |
| `f21c` (`+2/+1` 20/10%) | No | 0 / 10 / 20 | +1,638% / +119% / −73% | +34.1 / +8.4 / −12.4% | 0.93 / 0.40 / −0.12 | −47 / −67 / −92% | +166% | +194% | 84.5%/d · 101% / 77% / +24% | +200.4% / +307.9% |
| `f21c` | **Yes** | 0 / 10 / 20 | +2,648% / +247% / −56% | +40.6 / +13.6 / −8.2% | 1.13 / 0.54 / −0.06 | −39 / −58 / −87% | +189% | +214% | — | — |
| `x2f` (`±2` 20%) | No | 0 / 10 / 20 | +2,002% / +209% / −55% | +36.8 / +12.3 / −7.8% | 0.98 / 0.49 / +0.01 | −41 / −55 / −86% | +170% | +195% | 78.2%/d · 91% / 69% / +22% | +252.0% / +357.7% |
| **`x2f`** | **Yes** | 0 / 10 / 20 | **+3,155%** / +379% / −30% | **+43.1** / +17.5 / −3.6% | **1.21** / **0.64** / +0.07 | **−32** / −45 / −77% | +195% | +208% | — | — |
| `e20` (In-Sample) | No | 0 / 10 / 20 | +7,879% / +407% / −68% | +56.9 / +18.2 / −11.0% | 1.35 / 0.62 / −0.10 | −45 / −50 / −87% | +240% | +253% | 112.6%/d · 100% / 100% / 0% | +2,149.7% / +92.9% |

- **Hard 30-day stops hurt**: Adding a hard stop cut `|rule|` cumulative return from `+1,572%` (Sharpe `1.01`) to `+929%` (Sharpe `0.83`).
- **`e20` is in-sample cherry-picking**: Walk-forward tier selection only yields `1.19` Sharpe (OOS `1.28` vs `ew` `1.28`), and `112.6%/d` turnover makes `e20` lose to `ew` at `10–20 bps`.

---

## 4. Turnover Control, Open-Entry, Hysteresis & Weekly Production Design

### 4.1 Turnover, Timing & Hysteresis Study Comparison (`CLAUDE.md`)

| Study / Configuration | Entry Timing | Daily Turnover | Break-Even | 0 bps Sharpe | 10 bps Sharpe | 20 bps Sharpe | Exposure / Notes |
|---|---|---:|---:|---:|---:|---:|---|
| Plain Top/Bottom 10 Daily (`SCORE_FTST`) | Close $t$ | ~91% | ~13 bps | 0.92 | 0.23 | < 0 | Unusable at HK stamp duty |
| **`EMA (hl=10) + Rank Buffer (M=30–40)`** | Close $t$ / `lag1` | **8–10%** | **76–110 bps** | — | **0.52–0.68** | **~0.50** | **Timing-insensitive** (`0.70 / 0.68 / 0.75` across `close t / open t+1 / close t+1`) |
| Fixed-Weight `x21` (`hl=0, B=10`, drift) | Close $t$ | 134% | — | 0.99 (`+4,199%`) | — | — | Gross avg `252%` (max `399%`), Net `+40%`, MDD `−57%` |
| Fixed-Weight `x21` (`EMA20 + B30`) | Close $t$ / Open $t+1$ / Close $t+1$ | — | 28 bps | 0.88 / 0.75 / 0.63 | 0.56 / 0.44 / 0.33 | — | Hedged Sharpe `1.14`; 73% of log P&L from best 1% of days |
| **Hysteresis `x21` (`EMA15 + B30`, `confirm=8`, stop folded in)** | **Open $t+1$** | **10%** | — | — | — | **0.50** (`+230%`) | **Net-hedged: `+390%` (Sharpe `0.63`; OOS `0.53` vs EW `0.28`)**; Net drifts to **`+74%`** (`116% L / 42% S`) → requires index hedge |

### 4.2 Final Production Design: Weekly Rebalance (Tue/Thu) + Long D1 / HSCEI Futures Hedge
From the `2026-12-10` weekly rebalancing, hedge, and beta study:
1. **L/S Preference — Long D1 + HSCEI Futures Beta Hedge:**
   - **Long book:** Weekly D1 selection with **`30%` rank buffer** and **`λ = 0.5` partial rebalancing**.
   - **Short hedge:** Short **HSCEI index futures at the portfolio's holdings beta** rather than shorting single-stock D10 names.
   - **Why:** D1 long alpha is persistent and stronger OOS (`+10.7 bp/d`; `+2` tier `+19.1 bp/d`), whereas single-stock D10 shorting suffers from HK borrow/liquidity friction, recent-year decay, and uncontrolled net-long drift (`+22% to +74%`) under rule overlays.
2. **Weekly Rebalance Weekday (Tue / Thur):**
   - Weekday sensitivity tests show **no statistically significant difference across weekdays (`|t| < 1.3` on monthly returns)**.
   - Executing weekly on **Tuesday / Thursday** is operationally optimal (avoiding Monday open gaps and Friday/month-end crowding) with zero alpha degradation.
