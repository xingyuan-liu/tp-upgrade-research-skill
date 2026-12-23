# US QQQ, SPY & FTST — Structured Research Conclusions

> **Sample Periods:** QQQ `2019-04-01` to `2026-11-19/20` (1,922 sessions; historical quarterly constituent snapshots); SPY / FTST `2018-01-03` to `2026-11-23`.  
> **Primary Sources:** `qqq_top10_long_backtest.py`, `QQQ Top 10 Long Only Results/` (`summary.csv`, `yearly.csv`, `daily_nav.csv`), `QQQ Pure TP Daily Backtest.ipynb`, `QQQ 1D TP Technical Backtest.ipynb`, `QQQ TP Leverage and Cash*.ipynb`, `SPY Pure TP*.ipynb`, `FTST/`.  
> **Exact Factor & Score Definitions:** See [01_Scoring_Framework_2_to_minus2.md](01_Scoring_Framework_2_to_minus2.md) (QQQ uses Bloomberg `QQQ vol.xlsx`, MTD 1-month return `Close_t / PriorMonthEndClose - 1`, hurdle `vol × 0.15 / √12`, and `TP_t / TP_{t-k} - 1` for `k ∈ {1, 5}`).

---

## 1. Executive Takeaways

1. **Same-day close (`same`) QQQ models are not tradable as reported**: 1D Pure TP (`80.26%` CAGR) and Top 10 `1D same` (`86.73%` CAGR) rely on executing at the same day's close using same-day TP prints (timestamp look-ahead) with `155.92%` average daily turnover. Lagging TP by 1–2 sessions (`lag1 / lag2`) brings returns back to a realistic **`17%–20%` CAGR**.
2. **QQQ Top 10 Long-Only (V2 mode — no 85% month-high filter) is the cleanest US deployment**:
   - Under realistic **`1D lag1 V2`**, dynamic `2×/1×` weighting achieves **`20.11%` CAGR** (Sharpe **`0.84`**, MDD `−33.77%`), outperforming both QQQ Cap-Wt ETF (`17.12%` / `0.77` / `−35.62%`) and QQQ 100% EW (`12.36%` / `0.63` / `−31.68%`).
   - Under conservative **`5D lag2 V2`**, it achieves **`19.61%` CAGR** (Sharpe **`0.78`**, MDD `−36.30%`), generating **`+7.57%/yr`** excess vs QQQ EW and **`+3.04%/yr`** vs QQQ ETF.
   - Dynamic `+2 / +1` weighting adds **`+1.5% to +2.6%/yr`** over equal-weighted Top 10 (`EW10`) across `lag1 / lag2`.
3. **Dropping the 85% month-high filter (V2) is backed by the exact same rebound mechanism seen in Taiwan and HK**: Stocks excluded by the 85% filter (`Filtered 0`, 414 stock-days in `1D lag1 Prior QQQ`) actually posted **`+70.3 bps`** 1-day and **`+116.1 bps`** 5-day average forward returns (`+29.6 bps` and `+40.4 bps` vs QQQ EW).
4. **Trailing stops and slippage severely erode L/S models**: Enabling monthly trailing stops on the 50/50 benchmark lowers CAGR (`85.77% → 78.42%`) and worsens MDD (`−13.11% → −19.23%`). On 5D New Excel L/S, one-way slippage of `0 / 10 / 20 bps` cuts CAGR from **`31.18%` → `17.46%` → `5.17%`**.

---

## 2. QQQ Top 10 Long-Only Full Grid (`2019-04-01` to `2026-11-19`, 1,922 Sessions)

**Construction:** Daily top 10 active QQQ constituents ranked by positive TP revision (`TP_chg > 1e-12`); dynamic weighting `+2` (`2×`) / `+1` (`1×`) normalized to 100% cap (frictionless).  
**Benchmarks:** QQQ Cap-Wt ETF **`17.12%` CAGR** (`+234.2%` tot, Sharpe `0.77`, MDD `−35.62%`); QQQ 100% EW **`12.36%` CAGR** (`+143.5%` tot, Sharpe `0.63`, MDD `−31.68%`).

| Lookback | Timing | Mode | Dyn CAGR | Dyn Tot | Dyn Sharpe | Dyn MDD | Dyn Vol | EW10 CAGR | Ann. Excess vs ETF ($t$) | Ann. Excess vs EW ($t$) | Avg Names (`+2`/`+1`) |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 1D | `same` ⚠️ | Prior QQQ | 82.48% | +9,775% | 2.07 | −33.65% | 31.41% | 80.90% | +46.23% (4.97) | +50.75% (5.51) | 5.4 / 3.4 |
| 1D | `same` ⚠️ | **V2** | 86.73% | +11,676% | 2.14 | −29.10% | 31.48% | 84.20% | +48.56% (5.20) | +53.08% (5.76) | 5.4 / 3.6 |
| **1D** | **`lag1`** | Prior QQQ | 16.77% | +226.7% | 0.73 | −38.38% | 25.78% | 14.00% | +0.09% (0.01) | +4.61% (0.75) | 5.3 / 3.5 |
| **1D** | **`lag1`** | **V2** | **20.11%** | **+305.2%** | **0.84** | **−33.77%** | 25.97% | 17.94% | **+2.96% (0.49)** | **+7.48% (1.27)** | 5.3 / 3.7 |
| 1D | `lag2` | Prior QQQ | 16.63% | +223.8% | 0.71 | −42.66% | 26.60% | 14.03% | +0.18% (0.03) | +4.70% (0.72) | 5.2 / 3.6 |
| 1D | `lag2` | **V2** | 17.25% | +237.2% | 0.72 | −40.38% | 27.16% | 14.28% | +0.86% (0.14) | +5.38% (0.85) | 5.2 / 3.8 |
| 5D | `same` ⚠️ | Prior QQQ | 46.21% | +1,719% | 1.48 | −40.62% | 28.50% | 46.93% | +23.36% (3.25) | +27.88% (3.70) | 6.1 / 3.6 |
| 5D | `same` ⚠️ | **V2** | 48.85% | +1,985% | 1.54 | −34.04% | 28.63% | 48.97% | +25.19% (3.67) | +29.71% (4.15) | 6.2 / 3.8 |
| 5D | `lag1` | Prior QQQ | 16.45% | +219.9% | 0.69 | −44.68% | 27.43% | 16.99% | +0.25% (0.04) | +4.77% (0.68) | 6.0 / 3.7 |
| 5D | `lag1` | **V2** | 18.03% | +254.6% | 0.74 | −41.32% | 27.75% | 18.31% | +1.69% (0.28) | +6.21% (0.94) | 6.0 / 4.0 |
| 5D | `lag2` | Prior QQQ | 17.87% | +251.0% | 0.74 | −38.35% | 27.25% | 16.56% | +1.42% (0.24) | +5.94% (0.92) | 5.8 / 3.8 |
| **5D** | **`lag2`** | **V2** | **19.61%** | **+292.4%** | **0.78** | **−36.30%** | 27.84% | 17.86% | **+3.04% (0.51)** | **+7.57% (1.19)** | 5.8 / 4.1 |

---

## 3. Calendar-Year Breakdown (`2019–2026`, `yearly.csv`)

| Year (Sess.) | QQQ Cap-Wt ETF | QQQ 100% EW | **`1D lag1 V2` Dyn** | `1D lag1 V2` vs ETF | **`5D lag2 V2` Dyn** | `5D lag2 V2` vs ETF | `1D lag1 V2` vs EW10 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2019 (191) | +18.7% | +14.2% | +17.8% | −1.0% | +22.0% | +3.3% | −0.6% |
| 2020 (253) | +43.1% | +34.3% | +40.4% | −2.7% | +28.4% | −14.7% | +9.0% |
| 2021 (252) | +29.9% | +19.7% | **+39.9%** | **+10.1%** | +28.7% | −1.1% | −5.8% |
| 2022 (251) | −34.2% | −24.0% | **−29.3%** | **+4.9%** | **−28.5%** | **+5.7%** | +0.3% |
| 2023 (250) | +52.2% | +34.0% | +34.0% | −18.3% | +35.5% | −16.8% | +1.6% |
| 2024 (252) | +26.7% | +8.5% | +23.6% | −3.1% | +14.0% | −12.8% | +3.2% |
| 2025 (250) | +20.2% | +16.9% | **+33.8%** | **+13.6%** | **+38.7%** | **+18.6%** | +1.5% |
| 2026 (223) | −0.8% | +2.6% | **+11.7%** | **+12.5%** | **+27.0%** | **+27.7%** | +7.0% |

- **Regime profile:** Strongest outperformance occurs in broad/dispersed or rotating tech markets (`2021, 2022, 2025, 2026`); underperformance occurs in narrow mega-cap rallies (`2023`, when Cap-Wt QQQ beat QQQ EW by `+18.2%`).
- **Dynamic weighting lift:** `+2` (2×) / `+1` (1×) beats equal-weighted `EW10` in 6 of 8 calendar years in `1D lag1 V2`.

---

## 4. Multi-Horizon Forward Returns by Score Bucket (bps)

### 4.1 `1D lag1 V2` vs `5D lag2 V2` (Excess vs QQQ EW / Cap-Wt ETF)
| Horizon | Bucket | `1D lag1 V2` Raw / exCap / **exEW** ($n$) | `5D lag2 V2` Raw / exCap / **exEW** ($n$) |
|---|---|---|---|
| **1D** | **Score +2** | +10.3 / +2.1 / **+4.1 bps** (10,266) | +7.9 / +2.0 / **+3.9 bps** (11,227) |
| **1D** | Score +1 | +7.0 / −0.4 / **+1.6 bps** (7,063) | +8.4 / −1.3 / **+0.3 bps** (7,968) |
| **1D** | QQQ Rest | +5.3 / −2.1 / **−0.3 bps** (182,861) | +5.4 / −2.0 / **−0.3 bps** (180,985) |
| **5D** | **Score +2** | +36.5 / +7.6 / **+17.5 bps** (10,251) | +39.3 / +9.2 / **+18.4 bps** (11,203) |
| **5D** | Score +1 | +37.0 / −7.2 / **+3.7 bps** (7,040) | +42.8 / −5.0 / **+3.7 bps** (7,952) |
| **5D** | QQQ Rest | +27.8 / −9.9 / **−1.1 bps** (182,491) | +27.3 / −10.2 / **−1.3 bps** (180,617) |
| **10D** | **Score +2** | +85.0 / +19.1 / **+41.9 bps** (10,222) | +85.9 / +18.9 / **+40.8 bps** (11,178) |
| **10D** | Score +1 | +57.6 / −23.7 / **−4.9 bps** (7,021) | +74.1 / −14.0 / **+1.0 bps** (7,927) |
| **20D** | **Score +2** | +139.1 / +15.8 / **+61.9 bps** (10,166) | +140.1 / +18.5 / **+60.9 bps** (11,127) |
| **20D** | Score +1 | +125.6 / −56.1 / **−21.7 bps** (6,977) | +135.9 / −65.0 / **−31.9 bps** (7,878) |

### 4.2 Why the 85% Month-High Filter Was Dropped (`1D lag1 Prior QQQ` `Filtered 0` Bucket)
| Horizon | `Filtered 0` (TP Up, Below 85% Month High, $n \approx 410$) | Raw Return | Excess vs Cap-Wt ETF | Excess vs QQQ EW |
|---|---|---:|---:|---:|
| **1D** | Excluded by Prior QQQ filter | **+70.3 bps** | **+27.5 bps** | **+29.6 bps** |
| **5D** | Excluded by Prior QQQ filter | **+116.1 bps** | **+31.3 bps** | **+40.4 bps** |
| **10D** | Excluded by Prior QQQ filter | **+152.1 bps** | **+26.4 bps** | **+24.7 bps** |

> **Structural Insight:** Exactly like Taiwan V1's `R6b` (`+72.1 bps` 20D) and HK D1's score `0` (`+19.6 bp/d`), stocks receiving positive TP revisions after a pullback produce the strongest short-term rebounds. Filtering them out destroys alpha.

---

## 5. Pending Build Spec: Portfolio-Level Volatility Target Overlay for QQQ Top 10

Current `qqq_top10_long_backtest.py` runs unscaled 100% long exposure (`26%–28%` annualized vol, `−34% to −41%` MDD). To implement the boss's **"QQQ TP10 with Volatility Target"** mandate cleanly without look-ahead:
- **Realized portfolio volatility:** $\hat{\sigma}_{p,t} = \text{std}(r^{\text{dyn}}_{t-L+1 \dots t}) \times \sqrt{252}$ (test $L \in \{20, 60\}$ trading days, using strictly lagged returns up to close $t$).
- **Scaling factor:** $k_t = \min\!\left(\text{cap},\; \dfrac{\sigma_{\text{target}}}{\hat{\sigma}_{p,t}}\right)$ with $\sigma_{\text{target}} \in \{15\%, 20\%\}$ and $\text{cap} \in \{1.0, 1.5\}$.
- **Scaled return:** $r^{\text{VT}}_{t+1} = k_t\, r^{\text{dyn}}_{t+1} + (1 - k_t)\, r_{\text{cash},t+1}$ (test `0%` and `4%` cash rate).

---

## 6. Legacy QQQ Full-Universe L/S, Leverage, Trailing Stop & Slippage

> Financing: Net cash (`+4.0%` positive cash, `−5.5%` negative cash); omits standalone borrow, commissions, dividends, and margin calls unless noted.

| Scenario | Specification | CAGR | Max DD | Diagnosis |
|---|---|---:|---:|---|
| Pure TP 1D | Same-day close, top/bottom 10, 50% side cap | 80.26% | −16.21% | `155.92%` daily turnover; same-day timestamp look-ahead |
| Pure TP 5D | Same Pure TP notebook baseline | 33.28% | −32.51% | Much weaker than 1D; still same-day close |
| 1D TP + Technical + Proxy Stop | Early model using stop threshold as fill price | 82.84% | −13.27% | Optimistic fill assumption on price gaps |
| 1D TP Tech (50%/50%, No Stop) | Baseline sizing, no exit stop | 85.77% | −13.11% | — |
| 1D TP Tech (50%/50%, **Monthly Stop**) | `8/12/15/20%` trailing stop exited at actual close | **78.42%** | **−19.23%** | **Hurts both CAGR and MDD** |
| 1D TP Tech (200%/200%, No Stop) | High-leverage test | 324.59% | −43.06% | Excludes borrow, fees, and forced liquidation |
| 5D TP + New Excel (**0 / 10 / 20 bps**) | Daily rebalance, one-way slippage sweep | **31.18% / 17.46% / 5.17%** | — | **Highly cost-sensitive**; fixed-shares-to-exit yields `17.87%` (10 bps) / `6.52%` (20 bps) |

---

## 7. SPY Pure TP & FTST Composite

| Strategy | Rule Summary | Sample | Headline Result | Diagnosis |
|---|---|---|---|---|
| **SPY Pure TP (10×10)** | 1W TP revision rank, next-day close entry, 37.5% side cap | 2018-01 ~ 2026-11 | `0%` cash: **`+0.54%`**; Net cash: **`+4.79%`** | Nearly all return comes from 4% cash interest |
| **SPY Pure TP (50×50)** | Same, expanded to 50×50 | 2018-01 ~ 2026-11 | `0%` cash: **`−0.36%`**; Net cash: **`+3.87%`** | Same |
| **FTST Technical (No Stop)** | Cross-sectional z-score: `35% Sales Surprise + 35% 3M EPS Rev + 30% 1W TP Rev`, next-day close | 2018-02 ~ 2026-11 | Pure rank **`3.85%`** (MDD `−17.45%`); + TP sign **`3.70%`** (`−15.57%`) | Weak standalone L/S even with net cash interest |
| **FTST Equal-Weight Tiers (Tier 1)** | Independent EW decile study (frictionless) | 2018-02 ~ 2026-11 | Tier 1 Long **`14.62%`** vs SPY `11.77%`; hedged vs RSP **`+5.40%`**; vs Tier 10 **`+1.46%`** | **Long leg (or index-hedged long) strongly outperforms L/S** |
