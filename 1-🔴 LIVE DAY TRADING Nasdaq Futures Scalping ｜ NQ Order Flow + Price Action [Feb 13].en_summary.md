# 1 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Feb 13].en

*Summary generated from transcript*

---

# NQ Futures Live Trading Session Summary: "1 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Feb 13]"

## Overview
Live scalping session on NQ Futures (Nasdaq E-mini) on **Friday, Feb 13** (Friday the 13th). Trader (Alex) starts with multi-timeframe analysis (daily/hourly/5min), identifies rotational/choppy market inside prior day/week value areas after heavy weekly selling. Session focuses on **order flow reading** (trapped buyers/sellers, absorption, stop hunts) amid compression post-selloff. Live commentary on rotations between **725-850/900 range**, GEX levels, failed breaks, and traps. Trader takes small scalps (e.g., micro 120pts, partials at 800/850), emphasizes **patience on Fridays** ("job is not to lose money"), avoids forcing trades in slop. Market pins in ~100pt range, builds liquidity; bearish HTF bias (gap down Monday expected). No major news post-CPI; ends with giveaways, recaps week of big wins (100-400pt moves).

## Key Concepts & Technical Details
- **Trading Strategies/Techniques**:
  - **Multi-Timeframe Top-Down**: Always start daily (Bollinger lower band touch, 200-day MA hold, Monday low/Tue-Wed high breaks). Hourly: Prior day VAL (725), POC, range rotation. 5min: GEX walls (pre-open put wall ~725, call walls 850/900), compression post-sell.
  - **Order Flow Bias**: Heavy focus on **trapped players** (e.g., seller at 795 -> long squeeze; buyers at 825/830 trapped -> short). Absorption at lows (725/770 bids), thin highs (stop hunts above 850). Failed breaks/reclaims (e.g., reclaim 725 -> upside to 800 POC; fail 850 -> wash to PW VAL).
  - **Rotational/Chop Plays**: 100pt range (725-850); play edges (long dips to VAL, short rips to call walls). Fade inside range unless breakout + hold (e.g., over 850 -> 900 PD VAH).
  - **Trap/Stop Hunt Setups**: Bull/bear traps (e.g., seller trapped low -> 200pt rip; buyers trapped high -> wash). Failed looks (e.g., dip to GlobeX low 742 -> reclaim).
  - **GEX/Order Flow Insights**: Pre-open put wall 725 (holds dips), call walls 850/900 align with pivots/VA. Post-open shifts; watch delta flips (sell delta -> buy on traps).
  - No explicit algos/math; qualitative (e.g., "big 281-lot buyer at 500", CVD divergence ignored in chop).

- **Mathematical/Statistical Concepts**: None quantitative; Bollinger Bands (lower band catch-up), value areas (70% volume range), % moves (e.g., 65% Netflix swing target). HTF: 3mo trapped volume risks 24k low.

## Development Tips & Best Practices
- **Coding Tips for Python/Algs**:
  - Translate levels to scripts: Anchor VWAP/POC to 9:30 ET; plot PD/PW VA (e.g., `ta.value_area_high/low` via custom func).
  - Order flow sim: Use CME API for L2/DOM replays; detect "traps" via delta divergence (buy vol > sell on lows) or size thresholds (>100 lots).
  - Hotkeys emulation: Script rapid partials (e.g., 25% at TP1 via `ib_insync` for TWS/CME).
- **Best Practices**:
  - **Patience**: Wait outside ranges/VA; no forcing Fridays (preserve weekly gains). "No setup? No trade."
  - **Risk Mgmt**: Trail to BE post-TP1; partial aggressively (e.g., peel at 800/825/850/900). Stops at invalidation (e.g., reclaim key shelf).
  - **Pitfalls**: Tilt delta (cumulative BE/misses -> blowup); FOMO in chop; holding runners over weekend (gap risk); oversized in vol.
  - **Optimization**: Clean charts (remove noise lines); emotion journal (track tilt triggers); range trade edges only.

## Tools & Technologies
- **Platforms**: NinjaTrader (footprint/delta, DOM/L2, hotkeys), Bookmap (heatmaps, order flow), TradingView (GEX, free indicator setup).
- **Libraries/Indicators** (Pythonizable):
  | Tool | Description | Python Equiv |
  |------|-------------|--------------|
  | **Flowzone Pro** (custom) | EMA trend/flow zones, buy/sell signals | `ta-lib` EMAs + delta filter (e.g., `pandas_ta.ema`) |
  | Anchored VWAP/VPOC | Pinned right, tick/row=2, width=20; 9:30 anchor | `tradingview_ta` or `finta` VWAP; custom POC via vol profile |
  | Session Vol Profile | Current session, right-pinned | `mplfinance` volplot; `orderflow` libs like `finmarketpy` |
  | GEX Levels | Pre-open put/call walls | `gammaexposure` lib or CME API scrape |
- **Data/APIs**: CME real-time (NQ/ES/SPY/QQQ/ETFs); no retail delays with data sub.
- **Envs**: Live DOM/tape reading; paper for tilt mgmt.

## Actionable Insights
- **Specific Steps**:
  1. Pre-open: Plot PD VAL (725), PW POC (800), GEX (850 call), Bollinger low.
  2. Entry Long: Trap seller low (e.g., 795 absorb) + reclaim VAL -> target 800/825/850/900.
  3. Entry Short: Trap buyer high (850 rip fail) -> target 770/730/700/593 low-of-day.
  4. Scale: Partial 25-50% TP1 (next shelf), trail rest BE.
- **Parameters**: Risk 0.5-1% acct; 1:2+ RR; max 3 trades/day; stop shelf invalidation.
- **Testing/Validation**: Replay CME data (Ninja/Bookmap); backtest traps (delta > threshold + reclaim); forward-test paper (e.g., 50pt scalps in 100pt range).

## Important Notes & Warnings
- **Risks**: **Friday traps/gaps** (don't hold inventory); high vol (wicks 5pts stop you); chop/slops (no edge inside VA); tilt delta (BE/miss buildup -> oversize).
- **Limitations/Caveats**: Rotational (no trend; stats like "76% green IB" ignore context); GEX shifts post-open; thin highs/lows = whipsaws. HTF bearish (3mo trap vol, 200DMA test).
- **Edge Cases**: VIX rip (>22-23) = tank; ES/SPY divergence (e.g., SPY holds 682 -> NQ squeeze); news-free but CPI reaction (holds low). **DYOR/not advice**; trader notes personal swings (e.g., Netflix fade).