# 46 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Nov 18].en

*Summary generated from transcript*

---

# NQ Futures Live Scalping Session Summary: Nov 18

## 1. Overview
Live day trading session focused on scalping NQ Futures using **order flow, price action, volume profiles, and multi-timeframe analysis**. Session opened with bearish bias amid high volatility (elevated VIX ~23-25), market gapping down into yearly volume cluster (~25,700s lows). Trader emphasized **poor short location at lows** due to lower Bollinger Band, put walls (SPY 660, QQQ 600), and bear market squeezes. Key events: Violent 100+ point 1-min candles, 400+ point initial balance (IB) range, rotations between gray volume boxes (overnight shelves), liquidity builds, and counter-trend squeezes. Overall bearish (lower lows/highs, fractal H&S breakdown), but intraday chop with no prime setups for trader (took counter-trend longs on IB reclaims). Pre-lunch close with range-bound rotation; warned of post-lunch potential for liquidity sweeps.

## 2. Key Concepts & Technical Details
- **Trading Strategies & Techniques**:
  - **Rotation Trading**: Focus on liquidity builds (e.g., gray boxes from overnight volume shelves) for rotations. Play **look below/fail/reclaim** (e.g., previous day low/PDL, GlobeEx low, IB low) for counter-trend longs; reject above shelves/POC for shorts. Example: Long after IB low reclaim (440-400 selling exhausted), target VWAP/New York open.
  - **Bear Market Squeezes**: Violent upside moves (100+ pts) trap shorts at lows; wait for exhaustion (e.g., failed breakdown under put walls) before fading.
  - **Fractal Patterns**: H&S breakdowns on hourly/daily; rotations mimic prior 7K-25K swings. Lower lows/highs confirm bearish.
  - **Liquidity Sweeps & Builds**: Sweep previous week low/GlobeEx to hunt stops, then reclaim. Build liquidity in ranges (e.g., gray boxes) before breakouts.
  - **Order Flow Biases**: **Absorption** (high volume, no price move = trapped traders); delta divergence (CBD up but price down = bearish). Excess lows/highs signal exhaustion. Tape reads: Market orders for squeezes, passive sellers at highs.
  - **Key Levels**:
    | Level Type | Specifics |
    |------------|-----------|
    | Yearly Cluster | 25,700s (thick profile, thin below to 24K) |
    | Bollinger Bands | Daily lower BB (~25,400s) - avoid new shorts outside 2SD |
    | PD Levels | PDL/PDVAH/POC - rotations around these |
    | Put Walls (OPEX) | SPY 660, QQQ 600; fail below = deeper purge |
    | Volume Shelves | Overnight gray boxes (e.g., 25,600s), yearly green box (~25,400s) |
    | VWAPs | NY open, 24hr, session - directional bias |
    | IB Range | 402 pts (extreme; normal ~120 pts) |

- **Mathematical/Statistical Concepts**:
  - **Volume Profile**: POC flips signal control shift; thick nodes = shelves/resistance; thin areas = expansion targets (e.g., 500pt thin liquidity to 24K).
  - **Bollinger Bands**: 2SD extremes rare for acceptance; black swan for sustained breaks.
  - **Delta/Footprint**: Cumulative delta divergence (e.g., CBD up since 10AM despite price lows); absorption = high delta no advance.
  - **ATR**: ~40 pts sustained; size positions accordingly (1-2 micros max for volatility).

- **Order Flow Understanding/Biases**: Bears control HTF (breakouts lower), but LTF shorts trapped at lows (put walls, BB). Bulls defend weekly lows/IB; expect resells into squeezes. Tape speed insane (hundreds-lot orders, hedge fund battles).

## 3. Development Tips & Best Practices
- **Coding Tips for Python Algo Translation**:
  - **Level Detection**: Use `pandas` to compute PDVAH/L, POC from session profiles (e.g., `volume_profile` lib or custom TPO). Detect shelves via rolling volume max/min.
  - **Reclaim Signals**: Entry on close > sweep low + delta absorption (tick data via `numpy` cumsum for delta).
  - **Squeeze Detection**: High vol/low range + negative delta exhaustion → long; backtest on 1-min data.
  - **Volumetric Candles**: Simulate NinjaTrader Voltric with `open-high-low-close-volume` aggregation; code delta as (buy vol - sell vol).
  - **Pitfalls**: Avoid low-location shorts (filter entries > BB lower + 20pts buffer). No size in high-vol (ATR >30); max 1-2% risk.
  - **Optimization**: Multi-TF confluence (e.g., HTF bearish + LTF reclaim). Walk-forward test on OPEX weeks; regime filter (VIX>20 = small size).

- **Best Practices**:
  - Zoom out for liquidity (HTF first); wait for "leave volume" (break shelves).
  - Small size in chop (1-2 micros); lock profits on counter-trend (scale out at VWAP/POC).
  - No new money at extremes; hands off if no momentum (e.g., GlobeEx chop).
  - Discipline: "Don't be dick for tick" – pay self early; calm heads post-loss.

- **Common Pitfalls**: Chasing lows/highs (lost location); over-sizing (10 micros = $8k risk/40pt move); ignoring HTF (daily BB rejection); forcing vs. tape (e.g., no entry without reclaim).

## 4. Tools & Technologies
- **Platforms**: TradingView (profiles, BB, levels); NinjaTrader (Voltric candles, flow zones indicator, footprint).
- **Libraries/Frameworks**: 
  - Python: `pandas`/`numpy` for levels/profiles; `talib` for BB; `backtrader`/`zipline` for backtesting rotations; tick data libs (e.g., `polygon.io` for order flow sim).
- **Data Sources/APIs**: CME tick data for NQ (order flow); options data (CBOE) for put walls; ETFs (SPY/QQQ/VIX) correlation.
- **Development Tools**: Bookmap/Footprint for live tape (absorption visualization); Quantower/QuantConnect for algo prototyping.

## 5. Actionable Insights
- **Implementation Steps**:
  1. Fetch 1-min OHLCV + tick (e.g., `yfinance` for ETFs, CME API for NQ).
  2. Compute levels: PDVAH/L/POC (session profile), VWAP (session/24hr), BB (daily), IB (9:30-10:30 ET).
  3. Signal: Long if price < level (PDL/IB low) → reclaim + delta >0 + vol absorption; short on shelf reject + negative delta.
  4. Params: Risk 0.5-1% (stop 10-20pts); targets VWAP/POC/opposite level; filter VIX>20 (halve size).
  5. Exit: Scale 50% at 1R; trail on structure break.

- **Configuration**: ATR filter (>30 = volatile mode); multi-TF (M1 entry, H1 bias); OPEX flag (boost vol filter).

- **Testing/Validation**: Backtest 2023-2024 NQ (high-vol periods); forward-test paper (focus squeezes); Sharpe >1.5 target; win rate 55%+ on reclaims.

## 6. Important Notes & Warnings
- **Risk Considerations**: **Extreme volatility** (100pt 1-min candles, 400pt IB); bear rallies violent (short squeezes trap at lows). Size tiny (1-2 micros); no revenge after chops.
- **Limitations/Caveats**: Discretionary tape reads hard to algo (use proxies like delta/vol); no edge in pure chop (wait for breaks). HTF bearish overrides LTF.
- **Edge Cases**: Black swans (BB breaks → panic); OPEX pinball (put walls); news (Nvidia earnings Wed → prop/hold). Cloudflare outages affected platforms (redundancy needed). Avoid "buy dip" bias in sells (retail trap).