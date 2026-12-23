# US Peer Pairs & Coverage Sector-Neutral — Structured Conclusions

> **Bottom Line:** Neither peer-pair score-gap trading nor sector-neutral 10D baskets deliver robust out-of-sample standalone alpha once realistic execution (`10 bps` one-way), borrow (`1%/yr`), and zero-cash-rate normalization are applied. Not recommended for standalone capital allocation.

---

## 1. US Peer Pairs Research

### 1.1 Universe, Corporate Actions & Data Coverage (`Expanded Pair Results/pair_coverage.csv`)
**Setup:** Score gap = difference between two peers' V1 scores (see [01_Scoring_Framework_2_to_minus2.md](01_Scoring_Framework_2_to_minus2.md)). Next-day close entry, 25% of pair capital per leg (fixed shares during hold), `10 bps` one-way execution cost, `1.0%/yr` borrow. Train `2018–22`, Validation `2023–24`, Test `2025–2026-11-23`.

| Pair | Cohort | Status | Included in 9-Pair Portfolio | Paired Score Window (Sessions) | Data / Corporate-Action Notes |
|---|---|---|---|---|---|
| `STX–WDC` | Core 6 | Backtested | Yes | `2018-02-02` ~ `2026-11-23` (2,214) | Forced exit prior to WDC/SNDK spin-off |
| `CNC–MOH` | Core 6 | Backtested | Yes | `2022-03-02` ~ `2026-03-20` (1,017) | Shorter TP coverage window |
| `TXN–ADI` | Core 6 | Backtested | Yes | `2018-02-02` ~ `2026-11-23` (2,214) | Full history |
| `LRCX–AMAT` | Core 6 | Backtested | Yes | `2018-02-02` ~ `2026-11-23` (2,214) | Full history |
| `CRWV–NBIS` | Core 6 | Backtested | Yes | `2025-04-28` ~ `2026-11-20` (396) | `NBIS` masked prior to `2024-10-21`; recent IPO |
| `MU–SNDK` | Core 6 | Backtested | Yes | `2025-03-24` ~ `2026-11-23` (421) | `SNDK` masked prior to `2025-02-24` spin-off |
| `UBER–DASH` | Expanded | Backtested | Yes | `2021-01-11` ~ `2026-11-23` (1,470) | Post-DASH IPO |
| `FTNT–PANW` | Expanded | Backtested | Yes | `2019-02-04` ~ `2026-11-23` (1,963) | — |
| `NVDA–AMD` | Expanded | Backtested | Yes | `2018-10-15` ~ `2026-11-23` (2,038) | — |
| `DELL–SMCI` | Expanded | Backtested | **No** (excluded) | `2020-02-14` ~ `2026-11-23` (1,618) | Excluded at portfolio level due to extreme idiosyncratic risk |
| `MU–SKHY`, `LLY–NVO`, `UMC–GFS`, `KLAC–ONTO` | Expanded | Missing inputs | No | 0 | Missing price & TP for non-US / uncovered leg (`SKHY, NVO, UMC, ONTO`) |

### 1.2 Study-by-Study Results & Multiple-Testing Audit

| Study | Representative Result | Multiple-Testing / OOS Verdict |
|---|---|---|
| **Base Score Gap** (`pair_score_backtest.py`) | Daily `gap ≥ 2` full-sample CAGR **`−4.27%`**; weekly `gap ≥ 2` **`−1.81%`**; daily `gap ≥ 3` gross `+0.44%`, break-even `3.05 bps`, net **`−0.95%`** | Execution costs exceed gross edge |
| **Fixed Holding** (`pair_holding_study.py`) | All 4 pre-selected rules on 6 pairs are negative in 2025–26 (**`−7.09%` to `−1.16%`**) | 198-config block-bootstrap adjusted $p \approx 0.57 / 0.75$ |
| **Gap ≥ 2** (`pair_gap_two_study.py`) | 6-pair weekly 15D baseline: test CAGR **`+6.46%`** (Sharpe `1.56`), but full-sample only **`+0.47%`**; train/val-frozen rule test CAGR **`+0.85%`** | Adjusted $p \approx 0.72 / 0.74$ |
| **Lagging High-Score** (`pair_lagging_score_study.py`) | 5D persistent gap + 1M lagging high-score + max 10D hold: full-sample **`+0.76%`** (43 trades); pre-2025 frozen rule test **`+0.34%`** | Low trade count, thin edge |
| **Pair Momentum** (`pair_momentum_study.py`) | 6-pair weekly 20D baseline: full-sample **`−0.50%`**, test `+3.85%` (in-sample best `+10.54%`) | Adjusted $p \approx 0.40 / 0.34$ |
| **Expanded Pairs** (`expanded_pair_backtest.py`) | 9-pair portfolio full-sample **`+0.54%`** (MDD `−1.02%`, 84 trades); all 10 testable pairs **`+0.33%`**; newly added pairs **`−0.35%`** | Edge dilutes when expanding beyond original 6 pairs |

---

## 2. Coverage & Matched Sector Long-Short Studies

### 2.1 Sector 10D Basket Workbooks
Pairs intra-sector `+2` longs against `−2` shorts held for 10 trading days (`4%` cash interest, `5.5%` financing, `1%` borrow, `10 bps` one-way fee):

| Workbook Scenario | Sample | Cum. Net Return | Ann. Net Return | Max DD | Decomposition |
|---|---|---:|---:|---:|---|
| Coverage 10D (Same-Day Entry) | 2017-01 ~ 2026-12 | −27.89% | −3.25% | −28.32% | Gross already `−7.38%` |
| Coverage 10D (Next-Day Entry) | 2017-01 ~ 2026-12 | −28.87% | −3.38% | −29.19% | Gross `−8.91%` |
| QQQ Matched Sector 10D Base | 2019-04 ~ 2026-11 | +34.09% | +3.91% | −25.47% | 700 baskets; deep drawdowns |
| QQQ Fixed Weights + 100% Sector Cap | 2019-04 ~ 2026-11 | **+42.06%** | +4.70% | −2.30% | **Avg gross only `7.23%`; at `0%` cash rate, cum. return drops to `+7.14%`** |
| QQQ `+1 / −1` Only | 2019-04 ~ 2026-11 | **+40.53%** | +4.56% | −1.91% | **Avg gross only `1.98%`; at `0%` cash rate, cum. return drops to `+4.15%`** |
| S&P 500 Sector 10D | 2018-01 ~ 2026-02 | **−60.42%** | −10.81% | −73.08% | **Gross `+82.43%` completely wiped out by costs across 4,855 baskets** |

### 2.2 Coverage Strict Out-of-Sample 12-Signal Screen (`Coverage/sector_neutral_research.py`)
Splits: **Research `2017–21`**, **Validation `2022–24`**, **Holdout `2025–2026-12-02`**. Screened 12 signals across Sector/Subgroup, 1–2 names/side, beta-gap cap (`none` or `≤ 0.35`), and 5/10/20D holding periods (`143` total configs):

| Signal Screened | Best Validation Config: Research CAGR (Sharpe) | Best Validation Config: Validation CAGR (Sharpe) | Configs Positive in Both Res & Val |
|---|---:|---:|---:|
| **Target upside** (`ln(TP / P)`) | **+0.49% (+0.11)** | **+4.19% (+0.58)** | **3 / 11 (only survivor)** |
| TP revision 5d (`ln(TP_t / TP_{t-5})`) | −3.06% (−1.02) | −1.39% (−0.26) | 0 / 12 |
| TP revision 20d (`ln(TP_t / TP_{t-20})`) | −5.11% (−0.93) | +0.41% (+0.09) | 0 / 12 |
| TP 5d upgrades vs downgrades | −2.83% (−0.82) | −1.76% (−0.34) | 0 / 12 |
| TP 20d upgrades vs downgrades | −4.48% (−0.99) | −1.00% (−0.12) | 0 / 12 |
| TP revision minus price 5d | +0.70% (+0.26) | −3.45% (−0.98) | 0 / 12 |
| TP revision minus price 20d | +1.74% (+0.45) | −1.18% (−0.19) | 0 / 12 |
| Price momentum 20d (vol-scaled) | −9.99% (−1.57) | −0.73% (−0.05) | 0 / 12 |
| Price momentum 60d skip 5d | −3.62% (−0.50) | −3.28% (−0.31) | 0 / 12 |
| Price reversal 5d | +2.13% (+0.79) | −1.29% (−0.38) | 0 / 12 |
| Residual momentum 20d | −7.85% (−1.30) | +3.49% (+0.46) | 0 / 12 |
| Residual reversal 5d | +0.52% (+0.24) | −1.19% (−0.35) | 0 / 12 |

### 2.3 Surviving Shortlist Performance (`Target Upside`, Sector, 1/side, Beta Cap ≤ 0.35, 10D Hold)

| Period | CAGR | Cumulative | Sharpe | Max DD | Gross PnL / yr | Avg Gross | Turnover / yr | Trade Cost / yr | Borrow / yr |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Research (`2017–21`) | +0.74% | +3.77% | +0.15 | −11.36% | +3.17% | 80.5% | 18.3× | 1.83% | 0.40% |
| Validation (`2022–24`) | +0.78% | +2.35% | +0.14 | −13.51% | +3.60% | 91.0% | 20.4× | 2.04% | 0.46% |
| **Holdout (`2025–26`)** | **−1.79%** | **−3.38%** | **−0.14** | **−18.11%** | **+1.67%** | **87.9%** | **25.8×** | **2.58%** | **0.44%** |

- Zero-cost Holdout CAGR is only **`+1.23%`**; raising execution cost to `20 bps` drops Holdout CAGR to **`−4.29%`**. Monthly block-bootstrap 95% CI: **`−12.92%` to `+9.96%`**.
