# TP Upgrade Cross-Market Quant Research Skill

A self-contained **Agent Skill & Knowledge-Base Bundle** consolidating structured empirical research on target-price (TP) revision strategies across **Hong Kong (HK Top100)**, **United States (QQQ, SPY, FTST, Peer Pairs, Coverage Sector-Neutral)**, and **Taiwan (89 & 114-stock KT/AY/LZ universes)**.

## Repository Structure

```text
tp-upgrade-research-skill/
├── README.md                                   # Repo overview & installation guide
├── SKILL.md                                    # Agent entry point: guardrails, V2 scoring matrix & reference routing
└── references/                                 # Full institutional research docs (loaded on demand)
    ├── 00_README_Executive_Summary.md          # Cross-market matrix & universal structural laws
    ├── 01_Scoring_Framework_2_to_minus2.md     # Exact formulas, decision tables & execution/hedge specs
    ├── 02_US_QQQ_and_ETF_Research.md           # QQQ Top 10 Long-Only, L/S, SPY & FTST
    ├── 03_Taiwan_Market_Research.md            # Taiwan microstructure, V1→V2, tax/hysteresis & KT/AY/LZ
    ├── 04_US_Pairs_and_Sector_Neutral.md       # US Peer Pairs & Coverage 12-signal OOS screen
    └── 05_Hong_Kong_Market_Research.md         # HK Top100 FTST replica, D1/D10 tiers & weekly HSCEI hedge
```

## How to Use

### 1. As an AI Agent Skill (Muse / Claude / Antigravity / Cursor)
Clone or download this repository into your agent's skills directory (e.g., `skills/tp-upgrade-research/`).
- The agent reads **`SKILL.md`** automatically when TP scoring, HK/US/Taiwan equity research, or backtest design is discussed.
- Detailed tables, formulas, and historical audit trails in **`references/`** are loaded on demand via progressive disclosure without bloating the main context window.

### 2. As a Knowledge Base / Obsidian Vault
Drop the entire folder (or `references/`) directly into Obsidian or any Markdown-based RAG workspace. All internal cross-links are relative and work out of the box.

## Headline Cross-Market Summary

- **Hong Kong (HK Top100):** Weekly rebalance (Tue/Thu, weekday `|t| < 1.3`) **D1 Long (`30%` rank buffer, `λ = 0.5`) + HSCEI futures beta hedge**; mandatory `≥10`-day stale dividend filter.
- **US (QQQ):** **Top 10 Long-Only (V2, no 85% month-high filter)** with dynamic `+2` (`2×`) / `+1` (`1×`) weighting (`1D lag1 V2` `20.11%` CAGR / `0.84` Sharpe vs QQQ ETF `17.12%` / `0.77`); pair with portfolio-level Volatility Target overlay.
- **Taiwan (89 / 114 stocks):** **V2 (`3×2` TP × 1M Momentum)** drops counterproductive trailing stops/RSI (`lag1` `+10.7%/yr`, $t=4.93$; strict 5-bucket monotonicity). Due to `18–25 bps` one-way tax/cost floor, deploy via **hysteresis (`enter ±2, hold until flip`)** or as a **long-book overlay / `−2` avoidance filter** on KT and LZ portfolios.
