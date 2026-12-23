# Technical Specification: `+2 / +1 / 0 / -1 / -2` Scoring Framework, Factor Definitions & Evaluation Methodology

> **Purpose:** Complete, reproducible mathematical and implementation specification of every input factor (volatility, momentum, trailing stop, RSI, TP revision), every scoring variant (V1, V2, QQQ Top 10, QQQ Tech/Excel, HK FTST Composite), and every performance/statistical metric across the `TP_upgrade` research repository.

---

## 1. Exact Input Factor Definitions (Cross-Market Comparison)

Because each market has different raw data availability (Bloomberg exports vs price-only panels), exact implementation details differ slightly across modules. All definitions below are strictly causal (using information available at or before session $t$).

### 1.1 Trading-Session Calendar Construction
- **US QQQ (`qqq_top10_long_backtest.py`)**: Weekdays (`dayofweek < 5`) where $\ge 20\%$ of non-null constituents print a price change vs the prior row, capped at the earliest end date across `price`, `tp`, and `vol`.
- **US Pairs (`pair_score_backtest.py`)**: All rows in `FTST/SPY_price.xlsx` with any positive price (US trading days, excluding holidays such as `2025-01-09`).
- **US Coverage (`sector_neutral_research.py`)**: Weekdays where $\ge 4$ of the 7 liquid bellwether names (`AAPL, AMZN, GOOGL, META, MSFT, NVDA, TSLA`) print a price change.
- **Taiwan (`taiwan_score_backtest.py`)**: Raw Excel files contain 3,653 calendar-day rows with weekends/holidays forward-filled. A row is kept as a valid trading session iff $\ge 20\%$ of quoted stocks print a new close vs the prior row (2,436 sessions; drops weekends/holidays while preserving Taiwan's Saturday make-up sessions).
- **Hong Kong (`ftst_replica.py`)**: Exact 2,460 trading-day index from `In hk.xlsx` (`2016-12-07` to `2026-12-07`).

---

### 1.2 Target Price Revision (`TP_chg`) & Direction Thresholds

Numerical zero tolerance: $\varepsilon = 10^{-10}$ (Taiwan & Pairs) or $\varepsilon = 10^{-12}$ (QQQ Top 10).
- **TP Up**: $\text{TP\_chg}_{i,t} > +\varepsilon$
- **TP Down**: $\text{TP\_chg}_{i,t} < -\varepsilon$
- **TP Flat**: $|\text{TP\_chg}_{i,t}| \le \varepsilon$
- **Missing (`NaN`)**: Never coerced to `0`; leaves the stock's score `NaN` (excluded from scoring that day).

| Market / Module | Exact Formula | Source Field | Lag / Timing Conventions Tested |
|---|---|---|---|
| **US QQQ (1D / 5D)** | $\text{TP}_{i,t} / \text{TP}_{i,t-k} - 1$, $k \in \{1, 5\}$ trading sessions | `QQQ tp.xlsx` (levels, `> 0`) | `same` (`shift(0)`), `lag1` (`shift(1)`), `lag2` (`shift(2)`) |
| **US Pairs** | 5-session QQQ revision $\text{TP}_t / \text{TP}_{t-5} - 1$, backfilled by SPY `TP_CHG_1W / 100` | `QQQ tp.xlsx` + `SPY_history.xlsx` | Next-day close entry (`t+1` close) |
| **US Coverage OOS** | $\ln(\text{TP}_t / \text{TP}_{t-n})$ for $n \in \{5, 20\}$; Target Upside = $\ln(\text{TP}_t / P_t)$ | `Coverage TP.xlsx` | Next-day close entry |
| **Taiwan** | Directly supplied 1-week consensus TP revision in decimals | `Taiwan/TP_chg.xlsx` (+ `TP1.xlsx` for LZ) | `same` (`shift(0)` — tainted), `lag1` (`shift(1)` — benchmark), `lag2` (`shift(2)` — lower bound) |
| **Hong Kong (FTST Replica)** | $(\text{TP}_{i,t} / \text{TP}_{i,t-7} - 1) \times 100$ (**7 trading rows** earlier; matches Bloomberg FTST `UF_TP_1W` to `0.044 pp` MAE) | `HK Top100/TP.xlsx` | `_n` (FTST timing: close $t$ data & trade), `_c` (data $t-1$, trade close $t$) |

---

### 1.3 Annualized Volatility (`vol`)

| Market / Module | Source / Formula | Window & Minimum Obs | Notes |
|---|---|---|---|
| **US QQQ** | Direct Bloomberg export (`QQQ vol.xlsx`, filtered to $\ge 0$) | Bloomberg standard | Used directly in `qqq_top10_long_backtest.py` and QQQ notebooks |
| **US Pairs** | Bloomberg `QQQ vol.xlsx`, fallback to estimated $\text{std}(r_{\text{daily}}, \text{ddof}=1) \times \sqrt{252}$ | Trailing **20 calendar days**, `min_periods = 10` | Ensures coverage for non-QQQ peers (e.g., `SNDK`, `NBIS`) |
| **Taiwan** | Estimated from trading-session close returns: $\text{std}(r_{\text{daily}}, \text{ddof}=1) \times \sqrt{252}$ | Trailing **1 calendar month** $(t - 1\text{M}, t]$, requiring $\ge 10$ finite returns | Strictly causal; `NaN` if $< 10$ valid returns |
| **Hong Kong (`replica_rule_tiers.py`)** | Estimated from daily `P_HKD` close returns: $\text{std}(r_{\text{daily}}, \text{ddof}=1) \times \sqrt{252}$ | Trailing **252 trading days**, `min_periods = 60` | Longer 1Y window smooths HK stop-bucket transitions |
| **US Coverage OOS** | Daily return std (`rolling(20).std()`), floored at `0.01` (`0.008` for residual vol) | **20 trading days** | Used as denominator for risk-adjusted momentum/reversal |

---

### 1.4 One-Month Momentum (`momentum`) & Volatility-Scaled Hurdle (`threshold`)

- **Volatility-Scaled Momentum Hurdle** (identical across US QQQ, US Pairs, Taiwan, and HK):
  $$\text{threshold}_{i,t} = \text{vol}_{i,t} \times \frac{0.15}{\sqrt{12}} \approx 0.043301 \times \text{vol}_{i,t}$$
  - **Economic meaning:** Requires the stock's 1-month return to exceed an annualized `0.15` Sharpe-equivalent move ($\frac{0.15}{\sqrt{12}}$ monthly standard deviations).
  - **Pass condition (strict inequality):**
    $$\text{Momentum Pass} \iff \text{momentum}_{i,t} > \text{threshold}_{i,t}$$
    Exact equality ($\text{momentum}_{i,t} = \text{threshold}_{i,t}$) counts as **fail / weak**.
  - *Exception:* The QQQ Excel Score Comparison replaces this hurdle with a fixed absolute `3.0%` 1-month return threshold.

- **Exact 1-Month Return (`momentum`) Definition by Market:**
  1. **US QQQ (`qqq_top10_long_backtest.py` & QQQ notebooks) — Month-to-Date (MTD) Return:**
     $$\text{momentum}_{i,t} = \frac{P_{i,t}}{P_{i,\text{prior month-end}}} - 1$$
     where $P_{i,\text{prior month-end}}$ is the closing price on the last trading session of the previous calendar month.
  2. **Taiwan & US Pairs (`pair_score_backtest.py`, `taiwan_score_v2_backtest.py`) — Rolling 1-Calendar-Month Return:**
     $$\text{momentum}_{i,t} = \frac{P_{i,t}}{P_{i,t^*}} - 1, \quad t^* = \max\{\tau : \tau \le t - 1\text{ calendar month}\}$$
  3. **Hong Kong (`replica_rule_tiers.py`) — Rolling 21-Trading-Day Return:**
     $$\text{momentum}_{i,t} = \frac{P^{\text{ffill}}_{i,t}}{P^{\text{ffill}}_{i,t-21}} - 1$$

---

### 1.5 Trailing Stop-Loss Level (`stop`, V1 & HK only — Deprecated in V2)

- **Volatility-Bucket Stop Ratio $r(\text{vol}_{i,t})$:**

| Annualized Volatility ($\text{vol}_{i,t}$) | Taiwan & US Pairs (`pair_score_backtest.py`) | Hong Kong (`replica_rule_tiers.py`) |
|---|---|---|
| $\text{vol} < 20\%$ | `8%` (`0.08`) | `8%` (`0.08`) |
| $20\% \le \text{vol} < 40\%$ | `12%` (`0.12`) | `12%` (`0.12`) |
| $40\% \le \text{vol} \le 60\%$ (`< 60%` in HK) | `15%` (`0.15`) | `15%` (`0.15`) |
| $\text{vol} > 60\%$ (`≥ 60%` in HK) | `20%` (`0.20`) | `20%` (`0.20`) |
| Missing `vol` | `NaN` | Default `12%` (`0.12`) |

- **Stop Level Calculation:**
  - **Taiwan & US Pairs:** $\text{stop}_{i,t} = (1 - r_{i,t}) \times \max_{\tau \in (t^*, t]} P_{i,\tau}$ (highest close over trailing 1 calendar month). `above stop` iff $P_{i,t} > \text{stop}_{i,t}$; `below stop` iff $P_{i,t} < \text{stop}_{i,t}$.
  - **Hong Kong (`hl30` 30-day rolling stop):**
    - **Long leg (D1):** $\text{stop}^L_{i,t} = (1 - r_{i,t}) \times \max_{\tau \in [t-29, t]} P_{i,\tau}$; `safe` iff $P_{i,t} > \text{stop}^L_{i,t}$, `hit` iff $P_{i,t} < \text{stop}^L_{i,t}$.
    - **Short leg (D10):** $\text{stop}^S_{i,t} = (1 + r_{i,t}) \times \min_{\tau \in [t-29, t]} P_{i,\tau}$; `safe` iff $P_{i,t} < \text{stop}^S_{i,t}$, `hit` iff $P_{i,t} > \text{stop}^S_{i,t}$.
  - **US QQQ Near-High Filter (Prior QQQ mode):** $\text{close\_to\_high}_{i,t} = P_{i,t} / \max_{\tau \in \text{current month}} P_{i,\tau} \ge 0.85$ (dropped in V2 mode).

---

### 1.6 Wilder 14-Day RSI (`rsi`, V1 & HK only — Deprecated in V2)

- **US QQQ:** Bloomberg export `QQQ rsi.xlsx`, filtered to $[0, 100]$.
- **US Pairs:** Bloomberg `QQQ rsi.xlsx`, fallback to Wilder 14-day RSI computed on calendar-day forward-filled prices.
- **Taiwan (`taiwan_score_backtest.py`):** Wilder 14-session RSI on trading-session closes ($\Delta P_t = P_t - P_{t-1}$):
  $$\text{up}_t = \text{EWMA}_{\alpha = 1/14}(\max(\Delta P_t, 0)), \quad \text{dn}_t = \text{EWMA}_{\alpha = 1/14}(\max(-\Delta P_t, 0)), \quad \text{RSI}_t = 100 \times \frac{\text{up}_t}{\text{up}_t + \text{dn}_t}$$
  (`min_periods = 14`, `ignore_na = True`).
- **Hong Kong (`replica_rule_tiers.py`):** Same Wilder 14-session RSI on forward-filled `P_HKD` (`adjust=False, min_periods=14`): $\text{RSI}_t = 100 - \frac{100}{1 + \text{up}_t / \text{dn}_t}$.

---

## 2. Exact Decision Tables for Every Scoring Variant

### 2.1 V1: Original Final Excel Score (`pair_score_backtest.score_rules` — Taiwan V1, US Pairs, HK D1/D10)

**Validity mask:** Requires all 6 inputs (`tp`, `momentum`, `threshold`, `price`, `stop`, `rsi`) to be non-null; otherwise `score = NaN`.  
**Evaluation order:** Top-to-bottom (**first match wins**):

| Rule ID | Score | Exact Boolean Condition | Plain-English Meaning |
|---:|---:|---|---|
| **R1** | **−2** | `tp < -EPS` AND `momentum <= threshold` AND `rsi >= 28` | TP down, weak momentum, not deeply oversold (ignores stop) |
| **R2** | **−1** | `tp < -EPS` AND `safe` (`price > stop` on long / `< stop` on short) AND (`momentum > threshold` OR `rsi > 28`) | TP down, still on safe side of stop, either strong momentum or RSI > 28 |
| **R3** | **+2** | `tp >= -EPS` (up **or flat**) AND `safe` AND `momentum > threshold` | TP not down, safe vs stop, strong momentum |
| **R4** | **+1** | `tp > +EPS` AND `safe` AND `momentum <= threshold` | TP up, safe vs stop, weak momentum |
| **R5** | **−1** | `|tp| <= EPS` (flat) AND `hit` (`price < stop` on long / `> stop` on short) AND `rsi >= 28` | TP flat, breached stop, RSI ≥ 28 |
| **R6** | **0** | Default (valid inputs, none of R1–R5 matched) | Includes TP flat & weak momentum, or TP up & breached stop |

> **Why V1 was retired in Taiwan and questioned in HK:** R5 (`TP flat + below stop`) and R6b (`TP up + below stop`) threw away or shorted stocks that rebounded **`+72 to +77 bps`** over 20 days in Taiwan and **`+19.6 bp/day`** in HK D1. R3 also diluted `+2` by mixing `TP flat` with `TP up`.

---

### 2.2 V2: Simplified `3 × 2` TP × Momentum Grid (`taiwan_score_v2_backtest.score_v2` — Recommended Standard)

**Validity mask:** Requires only `tp`, `momentum`, `threshold`, and `close` to be non-null (no stop-loss or RSI).  
**Exhaustive partition** of `{TP up, TP flat, TP down} × {momentum > threshold, momentum <= threshold}`:

| Rule ID | Score | Exact Boolean Condition | Economic Role |
|---:|---:|---|---|
| **R1** | **+2** | `tp > +EPS` AND `momentum > threshold` | Fundamental upgrade + price confirmation (strongest long) |
| **R2** | **+1** | `tp > +EPS` AND `momentum <= threshold` | Fundamental upgrade leading price |
| **R3** | **+1** | `|tp| <= EPS` AND `momentum > threshold` | Pure trend continuation (demoted from V1's `+2`) |
| **R4** | **0** | `|tp| <= EPS` AND `momentum <= threshold` | Neutral / no trade |
| **R5** | **−1** | `tp < -EPS` AND `momentum > threshold` | Fundamental downgrade vs strong price (warning / light short) |
| **R6** | **−2** | `tp < -EPS` AND `momentum <= threshold` | Fundamental downgrade + weak price (strongest short / avoid) |

---

### 2.3 QQQ Top 10 Long-Only Dynamic Scoring (`qqq_top10_long_backtest.py`)

1. **Candidate Pool (Daily):** From active historical quarterly QQQ constituents, filter `tp_sig > 1e-12` and take the **Top 10** descending (ties broken stably by ticker).
2. **Score Assignment:**

| Rule ID | Score | Prior QQQ Mode (`use_nh = True`) | V2 Mode (`use_nh = False`, Recommended) |
|---:|---:|---|---|
| **R1** | **+2** | Technicals valid AND `close_to_high >= 0.85` AND `month_return > threshold` | Technicals valid AND `month_return > threshold` |
| **R2** | **+1** | Technicals valid AND `close_to_high >= 0.85` AND `month_return <= threshold` | Technicals valid AND `month_return <= threshold` |
| **R3** | **0** | `close_to_high < 0.85` (filtered out) | Never triggered |
| **R4** | **0** | Missing `month_return`, `vol`, `close` (or `close_to_high`) | Missing `month_return`, `vol`, or `close` |

3. **Dynamic Portfolio Weighting (100% Cap):**
   $$w_{i,t} = \frac{\text{score}_{i,t}}{\sum_{j \in \text{Qualified}_t} \text{score}_{j,t}} \quad \text{for } \text{score}_{i,t} \in \{1, 2\}$$
   A `+2` stock always receives **2× the weight** of a `+1` stock; if `score_sum == 0`, portfolio holds 100% cash.

---

### 2.4 HK Top100 FTST 3-Factor Composite & Decile Construction (`ftst_replica.py`)

1. **Daily Universe ($U_t$):** Top 100 HK stocks by 20-day mean HKD turnover (`Volume × P_HKD`, `min_periods=1`), excluding `5 HK`, `9987 HK`, and `1177 HK` prior to ranking. New IPOs enter on `L+1`.
2. **Stale Dividend Hygiene (`drop_frozen`):** Any contiguous run of **$\ge 10$ identical consecutive values** in `div` is masked to `NaN` (removes frozen yields such as `1918 HK` at `43.25%`).
3. **Cross-Sectional Z-Score (`zrow`):** For each factor $f \in \{\text{Div}, \text{FCGL\_MOM}, \text{TP\_1W}\}$, standardize across universe members with non-null $f$:
   $$z_{i,t}^{(f)} = \frac{x_{i,t}^{(f)} - \mu_t^{(f)}}{\sigma_t^{(f)}}$$
4. **Composite Score (STRICT NA):**
   $$S_{i,t} = 0.35\, z_{i,t}^{(\text{Div})} + 0.35\, z_{i,t}^{(\text{MOM})} + 0.30\, z_{i,t}^{(\text{TP\_1W})}$$
   Any stock missing **any** of the 3 factors is assigned to the `N.A.` bucket (~30 names/day; ~61–70 names scored).
5. **Decile Buckets:** Ranked descending by $S_{i,t}$ (`method='first'`):
   $$g_{i,t} = \left\lfloor \frac{(\text{rank}_{i,t} - 1) \times 10}{n_t} \right\rfloor + 1 \in \{1, \dots, 10\}$$
   `D1` ($g=1$, ~7.9 names) is the long decile; `D10` ($g=10$, ~7.0 names) is the short decile.

### 2.5 Legacy QQQ Full-Universe Technical Score & Excel Comparison Variants

#### A. Original QQQ Technical Score (`QQQ 1D TP Technical Backtest.ipynb`)
Applied to the daily top 10 positive-TP and bottom 10 negative-TP QQQ constituents:

| Side | Score | Exact Condition | Position Weight (50%/50% Baseline) |
|---|---:|---|---:|
| Long | **+2** | `TP up` AND `close >= 0.85 × month_high` AND `month_return > vol × 0.15 / √12` | `+5.0%` |
| Long | **+1** | `TP up` AND `close >= 0.85 × month_high` AND `month_return <= vol × 0.15 / √12` | `+2.5%` |
| Short | **−1** | `TP down` AND `RSI >= 25` AND `month_return > vol × 0.15 / √12` | `−2.5%` |
| Short | **−2** | `TP down` AND `RSI >= 25` AND `month_return <= vol × 0.15 / √12` | `−5.0%` |
| Neutral | **0** | Fails filter (`close < 0.85 × month_high` on long, `RSI < 25` on short, or missing data) | `0%` (remainder in cash) |

#### B. Excel Score Comparison (Old vs New, `QQQ TP Tier and Leg Returns Dashboard - Excel Score Comparison.html`)
Replaces the volatility-scaled hurdle with a fixed absolute **`3.0%`** 1-month return threshold and adds trailing-stop / RSI branches:
- **Old Excel Score**: Evaluates price vs trailing stop before assigning `−2` on TP downgrades.
- **New Excel Score (V1 precursor)**: Prioritizes **`−2`** whenever `TP down` AND `1M return <= 3%` AND `RSI >= 28` regardless of price position relative to the stop line.
- On 5D TP (net cash, no exit stop, zero slippage): Original Technical Score (`32.17%` CAGR) > New Excel (`31.18%`) > Old Excel (`27.83%`).

---

## 3. Turnover Control, Hysteresis & Beta-Hedging Specifications

Raw daily scoring generates `71%–156%/day` turnover and fails after realistic costs. Four mathematical mechanisms are used across the repository to make signals tradable:

### 3.1 Exponential Moving Average (EMA) Score Smoothing (HK)
Smooths daily composite z-scores $S_{i,t}$ with half-life $h$ trading days:
$$\alpha = 1 - 0.5^{1/h}, \qquad \tilde{S}_{i,t} = \alpha\, S_{i,t} + (1 - \alpha)\, \tilde{S}_{i,t-1}$$
Tested for $h \in \{5, 10, 15, 20\}$ (`EMA10` and `EMA15` are optimal when paired with rank buffers).

### 3.2 Rank Buffer (`M` or `%` Buffer, HK)
Prevents churn at the boundary of top/bottom $N$ (or D1):
- **Entry rule:** A non-held stock enters the long book only if its rank $\le N$ (or top decile).
- **Hold rule:** An already-held stock remains in the book as long as its rank stays $\le M$ (e.g., $N = 10, M \in \{30, 40\}$, or D1 with a `30%` rank buffer). Vacated slots are filled by the highest-ranked non-held names.

### 3.3 Partial Rebalancing ($\lambda$, HK Weekly Production)
Blends current drifted weights $w^{\text{drift}}_{i,t}$ toward target weights $w^{\text{target}}_{i,t}$ on each rebalance date:
$$w_{i,t} = (1 - \lambda)\, w^{\text{drift}}_{i,t} + \lambda\, w^{\text{target}}_{i,t}, \qquad \lambda \in (0, 1]$$
HK weekly production uses **`λ = 0.5`** alongside a `30%` rank buffer.

### 3.4 Score Hysteresis State Machines (Taiwan & HK)
- **Taiwan `enter ±2, hold until flip` (Weekly / EOM):**
  $$\text{pos}_{i,t} = \begin{cases} +1 & \text{if } s_{i,t} = +2 \\ -1 & \text{if } s_{i,t} = -2 \\ 0 & \text{if } (\text{pos}_{i,t-1} = +1 \text{ and } s_{i,t} < 0) \text{ or } (\text{pos}_{i,t-1} = -1 \text{ and } s_{i,t} > 0) \\ \text{pos}_{i,t-1} & \text{otherwise (holds through } \pm 1 \text{ and } 0\text{)} \end{cases}$$
  Cuts Taiwan annual turnover from `94.1×` (daily) to `20.8×` (weekly) and `6.8×` (EOM).
- **HK Confirmation Hysteresis (`confirm = n` days, `hysteresis_study.py`):**
  A stock's active rule tier updates to a new target only after the new rule score (with stop folded in) persists for **$n$ consecutive trading sessions** (`n = 1–3` hurts; `n ≥ 4` plateaus; production test uses **`n = 8`** with `EMA15 + B30`).

### 3.5 Beta Estimation, Residualization & Index Hedging
- **US Coverage Rolling Beta & Residual (`sector_neutral_research.py`):**
  - Market proxy $r_{M,t}$: equal-weight daily return of `{AAPL, AMZN, GOOGL, META, MSFT, NVDA, TSLA}`.
  - Rolling 60-day beta (`min_periods = 45`): $\beta_{i,t} = \text{Cov}_{60}(r_i, r_M) / \text{Var}_{60}(r_M)$.
  - Residual return (strictly causal using lagged beta): $\epsilon_{i,t} = r_{i,t} - \beta_{i,t-1} r_{M,t}$.
  - Pair beta cap: $|\beta_{L,t} - \beta_{S,t}| \le 0.35$.
- **HK Holdings-Beta Futures Hedge (Weekly Production):**
  - Hedge ratio $h_t = \sum_{i \in \text{D1}} w_{i,t}\, \beta_{i,t}^{\text{HSCEI}}$; shorts $h_t \times \text{NAV}_t$ notional of HSCEI futures to neutralize market beta without incurring single-stock short borrow or illiquidity.
- **HK Net-Exposure Hedge (Diagnostic in `rule_strat.py`):**
  - $r^{\text{hedged}}_t = r_t - (L_t - S_t)\, r_{U,t}$, removing net exposure against the Top100 equal-weight universe return $r_{U,t}$.

---

## 4. Performance, Return Timing, Cost & Statistical Conventions

### 3.1 Return Timing Conventions
- **Close-to-Close (`c2c`):** $r^{(h)}_{i,t} = C_{i,t+h} / C_{i,t} - 1$ (standard portfolio evaluation).
- **Next-Open-to-Close (`o2c`, intraday):** $r^{(h)}_{i,t} = C_{i,t+h} / O_{i,t+1} - 1$ (tests post-open tradability).
- **Close-to-Next-Open (`c2o`, overnight):** $r^{(h)}_{i,t} = O_{i,t+h} / C_{i,t} - 1$ (isolates overnight gap alpha).

### 3.2 Score-Weighted Daily Reward Convention (Taiwan)
For any session $t$ with score $s_{i,t} \in \{-2, -1, 0, +1, +2\}$ and next-session return $r_{i,t}$:
- **Raw Reward:** $\text{Raw}_t = \sum_{i \in \text{valid}} s_{i,t} \cdot r_{i,t}$
- **Excess Reward vs Universe:** $\text{Excess}_t = \sum_{i \in \text{valid}} s_{i,t} \cdot (r_{i,t} - \bar{r}_t)$, where $\bar{r}_t$ is the equal-weight mean return of all scored stocks on session $t$.
- **Gross Score Units:** $\text{Units}_t = \sum_{i \in \text{valid}} |s_{i,t}|$
- **Per-Unit Normalized Excess (100% Gross Book Equivalent):** $\text{pu\_excess}_t = \text{Excess}_t / \text{Units}_t$; annualized as $\overline{\text{pu\_excess}} \times 252$.

### 3.3 Risk, Turnover, Cost & Statistical Significance
- **CAGR:** $(\text{NAV}_T / \text{NAV}_0)^{1 / \text{Years}} - 1$ (`calendar days / 365.25` in US ETF studies; `trading sessions / 252` in Pairs, Coverage, Taiwan, and HK).
- **Annualized Volatility & Sharpe:** $\sigma_{\text{ann}} = \text{std}(r_t, \text{ddof}=1) \times \sqrt{252}$; $\text{Sharpe} = (\bar{r}_t \times 252) / \sigma_{\text{ann}}$ ($r_f = 0$).
- **Max Drawdown (MDD):** $\min_t (\text{NAV}_t / \max_{\tau \le t} \text{NAV}_\tau - 1)$.
- **Turnover:** $\text{TO}_t = \sum_i |w^{\text{target}}_{i,t} - w^{\text{drifted}}_{i,t}|$ (two-sided traded notional / NAV; annualized $= \overline{\text{TO}}_t \times 252$).
- **Break-Even One-Way Cost (bps):** $\frac{\overline{r}_{\text{gross}} - \overline{c}_{\text{borrow}}}{\overline{\text{TO}}_t} \times 10{,}000$.
- **Newey-West HAC $t$-Statistic (`hac`):**
  $$t_{\text{HAC}} = \frac{\bar{x}}{\sqrt{\hat{S} / n}}, \quad \hat{S} = \frac{1}{n}\sum_{t=1}^n u_t^2 + \frac{2}{n}\sum_{k=1}^L \left(1 - \frac{k}{L+1}\right)\sum_{t=k+1}^n u_t u_{t-k}, \quad u_t = x_t - \bar{x}$$
  with default lag $L = \min(20, n - 1)$ to adjust for serial autocorrelation.
- **Financing & Cost Benchmarks by Market:**
  - **US ETFs:** Positive cash `+4.0%/yr`, negative cash `−5.5%/yr` (`Net cash` earns interest on short proceeds; `Restricted` holds short proceeds at `0%`).
  - **US Pairs & Coverage:** `10 bps` one-way execution + `1.0%/yr` short borrow (accrued on prior-close short notional $\times \text{actual days}/365$).
  - **Taiwan:** `0.30%` sell transaction tax (`15 bps` avg one-way) + brokerage/slippage = **`18 bps`** (institutional), **`25 bps`** (standard), **`30 bps`** (high impact); single-stock borrow `1%–3%/yr` separate.
  - **Hong Kong:** Evaluated across `0 / 10 / 20 bps` per unit turnover (HK stamp duty is `0.10%` each side = `10 bps` tax floor before brokerage/impact).
