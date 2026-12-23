# TP Upgrade Cross-Market Research — Executive Summary

> **Compiled:** 2026-12-23  
> **Source Directory:** `C:\Users\xingyuan.liu\Desktop\Backtest\TP_upgrade` (US QQQ / SPY / FTST / Pairs / Coverage, Taiwan 89 & 114-stock universes, and HK Top100)  
> **Purpose:** Structured knowledge-base consolidation of market structure, `+2 / +1 / 0 / -1 / -2` scoring mechanics, execution/rebalancing design, and production recommendations.

---

## Knowledge Base Index

| File | Scope | Status |
|---|---|---|
| [00_README_Executive_Summary.md](00_README_Executive_Summary.md) | Cross-market comparison matrix, universal structural laws, and open items | Complete |
| [01_Scoring_Framework_2_to_minus2.md](01_Scoring_Framework_2_to_minus2.md) | Evolution of the `+2 / +1 / 0 / -1 / -2` scoring system (V1 → V2 / Excel / QQQ Top 10 / HK D1–D10) | Complete |
| [02_US_QQQ_and_ETF_Research.md](02_US_QQQ_and_ETF_Research.md) | US QQQ (Top 10 Long-Only, Full L/S, Leverage & Trailing Stop), SPY, and FTST | Complete (Vol Target pending) |
| [03_Taiwan_Market_Research.md](03_Taiwan_Market_Research.md) | Taiwan market structure, overnight/intraday split, V2 upgrade, transaction tax, hysteresis, and KT/AY/LZ portfolios | Complete |
| [04_US_Pairs_and_Sector_Neutral.md](04_US_Pairs_and_Sector_Neutral.md) | US Peer Pairs (6 / 9 / 10 pairs) and Coverage / Matched Sector long-short studies | Complete |
| [05_Hong_Kong_Market_Research.md](05_Hong_Kong_Market_Research.md) | Hong Kong Top100 (FTST replica, D1/D10 rule tiers, turnover control, weekly rebalance & L/S preference) | Complete |

---

## 1. Cross-Market Structured Comparison Matrix

| Dimension | Hong Kong (HK Top100) | US QQQ (US Tech) | Taiwan (89 / 114 Equities) |
|---|---|---|---|
| **Market Structure** | • Daily top 100 HK stocks by 20D ADV (excluding `5 HK`, `9987 HK`, `1177 HK`; new IPOs enter at `L+1`); evaluated on total return (`TRI`)<br>• FTST composite is a **cross-sectional z-score sum with STRICT NA exclusion** (`35%` Net Div + `35%` MOM + `30%` TP_1W); **filtering stale/frozen dividend yields (≥10 identical days)** is critical<br>• Rule-overlay alpha concentrates overnight; raw daily turnover (`71%/day`) is wiped out at 20 bps | • Mega-cap tech dominated; Cap-Wt QQQ ETF has strong structural beta (`17.12%` CAGR)<br>• Fast TP reaction: `same`-day close models suffer severe timestamp look-ahead and `155.9%` daily turnover; realistic performance requires `lag1 / lag2`<br>• Single-stock shorting drags in structural bull markets; pairs and sector-neutral books are highly sensitive to costs and 4% cash interest | • **Extreme overnight/intraday split**: universe EW averages `+28.4 bps/day` overnight vs `−16.2 bps/day` intraday (correlation with US tech overnight is `−0.02`; purely local microstructure)<br>• **High transaction tax floor**: `0.30%` sell tax → `18–25 bps` minimum one-way cost; high-frequency rebalancing guaranteed to lose money<br>• Fresh TP event peak occurs on `day +1` (`+59.6 / −39.4 bps`), confirming `same` is tainted; evaluate on `lag1 / lag2` |
| **Scoring Mechanism (`+2 / +1 / 0 / -1 / -2`)** | • V1 rule score applied **inside FTST D1 (long) & D10 (short)**:<br>  - D1 **`+2`** is the core long engine (`+10.4 bp/d` full sample; **`+19.1 bp/d`** OOS 2022+)<br>  - D1 **`0`** (TP up but below 30-day stop) rebounds **`+19.6 bp/d`** — confirming hard stops cut winners<br>  - D10 **`−2`** is the primary short bucket (`−10.3 bp/d`) | • **Top 10 Long-Only**: top 10 positive-TP-revision QQQ names; momentum pass = **`+2`** (`2×` weight), fail = **`+1`** (`1×` weight), dynamically normalized to 100% cap<br>• **V2 (dropping the 85% month-high filter)** dominates prior QQQ across all lookbacks & lags<br>• Momentum hurdle: `1M Ret > Vol × 0.15 / √12` | • **V2 (`3×2` TP × 1M Momentum grid)** decisively beats V1:<br>  `+2` TP↑ & Mom pass; `+1` TP↑ fail or TP flat & Mom pass; `0` TP flat & fail; `−1` TP↓ & pass; `−2` TP↓ & fail<br>• **Drops trailing stop & RSI entirely** (stocks below V1 stop rebounded `+72 to +77 bps` over 20d) |
| **Key Empirical Results** | • **FTST Replica QSpread (10Y)**: `0 bps` `+2,544%` (Sharpe `1.17`); `10 bps` `+381%` (`0.65`); `t−1` timing `0 bps` `+494%` (`0.72`)<br>• **Turnover control (`EMA10 + Buffer 30–40`)**: daily turnover `90% → 8–10%`, break-even `13 → 76–110 bps`, `10 bps` net Sharpe `0.52–0.68`<br>• **Hysteresis (`confirm=8, open t+1`)**: `20 bps` net Sharpe `0.50` (net-hedged `0.63`, OOS `0.53`) | • **Top 10 Long-Only (V2)**:<br>  - `1D lag1`: CAGR **`20.11%`** / Sharpe **`0.84`** vs QQQ ETF `17.12%` (`0.77`) / QQQ EW `12.36%` (`0.63`)<br>  - `5D lag2`: CAGR **`19.61%`** / Sharpe `0.78` (`+7.57%` ann. excess vs EW; `+3.04%` vs ETF)<br>• **5D Excel New L/S**: `0 bps` `31.18%` → `10 bps` `17.46%` → `20 bps` `5.17%` | • **89-stock V2 (frictionless)**: `lag1` **`+10.7%/yr`** ($t=4.93$), `lag2` **`+6.7%/yr`** ($t=3.09$); strict monotonicity across all 5 buckets; beats V1 in 9/10 years<br>• **Low-turnover + hysteresis (`18–25 bps` cost)**: weekly/EOM `enter ±2, hold until flip` cuts turnover to `7–21×/yr`, raises break-even to `34–79 bps`, net **`+2.0% to +5.7%/yr`**<br>• **KT/AY/LZ (`lag1`)**: KT LO CAGR `46.6%` (vs EW `38.6%`); LZ `24.9%` (vs EW `17.7%`) |
| **Rebalancing & L/S Preference (Production)** | • **Weekly rebalance** (weekday choice is statistically insignificant, `\|t\| < 1.3`; Tue/Thu execution is operationally clean without alpha loss)<br>• **L/S Preference**: **D1 Long-Only (30% rank buffer, `λ = 0.5`) hedged with HSCEI index futures at holdings beta** — avoids single-stock short friction and net-long drift | • **Top 10 Long-Only (V2)** is the cleanest deployment, avoiding bull-market short drag; pair with portfolio-level **Volatility Target** (pending backtest implementation)<br>• Avoid 1D same-close models, monthly trailing stops, peer pairs, and sector-neutral L/S | • **Do not run standalone daily/weekly L/S** (tax and borrow consume alpha)<br>• **Best deployment**: **Portfolio Overlay / Avoidance Filter** on existing Taiwan long books (KT / LZ) — trim/avoid `−2` names and tilt toward `+2` using hysteresis or monthly cadence |

---

## 2. Four Universal Cross-Market Structural Laws

1. **Trailing Stops and Near-High Filters Consistently Destroy Value in TP Strategies**
   - **Taiwan**: V1 names with rising/flat TP that dipped below the trailing stop rebounded **`+72 to +77 bps`** over the next 20 sessions; removing stops in V2 improved returns in 9 of 10 years.
   - **Hong Kong**: D1 names scored `0` (TP up but below the 30-day stop) delivered **`+19.6 bp/d`** excess — outperforming the `+2` tier (`+10.4 bp/d`); hard stops cut `|rule|` cumulative return from `+1,572%` to `+929%`.
   - **US QQQ**: Adding monthly trailing stops to the 50/50 baseline lowered CAGR (`85.77% → 78.42%`) and worsened max drawdown (`−13.11% → −19.23%`); dropping the 85% month-high filter in Top 10 improved every `lookback × timing` combo.
2. **Long-Side Stock Selection + Index Hedge (or Long-Only) Beats Single-Stock Long-Short**
   - Across all three markets, single-stock short legs suffer from borrow cost, liquidity friction, turnover, or secular bull-market drag. Production designs naturally converge to **Long D1 + HSCEI Futures Hedge (HK)**, **Top 10 Long-Only (US QQQ)**, and **Long-Book Overlay / Avoidance (Taiwan)**.
3. **Eliminating Same-Day Look-Ahead and Controlling Turnover Are Mandatory**
   - Unfiltered daily signals generate `71%–156%/day` turnover and collapse under `10–25 bps` costs. Tradable alpha requires **hysteresis (`enter ±2, hold until flip` / `confirm = 8`)** or **EMA smoothing + rank buffers (`30%–40%`) + partial rebalancing (`λ = 0.5`)**.
4. **Extreme Tiers (`+2` and `−2`) Carry Nearly All Actionable Information**
   - Middle tiers (`+1`, `0`, `−1`) exhibit weak monotonicity and high churn. Portfolio tilts, overlays, and entry triggers should focus on **`+2` (TP upgrade + momentum confirmed)** and **`−2` (TP downgrade + momentum weak)**.

---

## 3. Remaining Open Item

- **QQQ Top 10 + Portfolio-Level Volatility Target**: `qqq_top10_long_backtest.py` implements the Top 10 Long-Only `+1/+2` dynamic weighting (100% cap) and stock-level volatility-scaled momentum hurdle, but does not yet include a portfolio-level **Volatility Target** scaling overlay. This can be added directly on top of `QQQ Top 10 Long Only Results/daily_nav.csv` when ready.
