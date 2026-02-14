# 30 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Dec 18].en

*Summary generated from transcript*

---

# NQ Futures Live Day Trading Session Summary: Scalping with Order Flow + Price Action (Dec 18)

## 1. Overview
This live session (Thursday, post-CPI print rally) focuses on **scalping NQ Futures** using **price action, volume profile, Fibonacci retracements, and real-time order flow**. The trader analyzes multi-timeframe structure (daily/hourly/lower TFs), correlated assets (ES/SPY/QQQ/MAG7/VIX/Gold), and live tape reading via footprint/bookmap. **Bullish bias on pullbacks** to previous day value area high (PDVAH ~25,100-25,150), targeting 25,350 (confluence) and 25,500 (extension), within an inside bar rotation day. Live trades include longs on dips holding key supports (e.g., NY open, LVNs), scaling out at resistance. Emphasis on trapped liquidity, absorption, and avoiding poor R:R. Session highlights OPEX/rollover week dynamics, expecting liquidity buildout and chop.

Key session flow:
- Pre-open: Multi-TF bias setup.
- Open: NY open rotation, shorts trapped below PDVAH.
- Mid-session: Long scalps on LVN holds (e.g., 25,225), targets hit at POC/supply.
- Lunch+: Rotation into weekly POC (25,340s), warnings on trapped buyers at highs.

## 2. Key Concepts & Technical Details
### Trading Strategies & Techniques
- **Multi-Timeframe Bias (Top-Down)**:
  - **Daily**: Inside bar after sell-off; bid at 61.8% fib (~25,088 low); pro-trend down channel; targets 25,350 (50% fib + bear flag liquidity) or 25,500 (channel top).
  - **Hourly/Weekly Profile**: Developing D-shape; excess lows at PDVAL (~25,088); LVN at 25,225; thick POC at 25,340s (weekly resistance); PDVAH ~25,160-25,210.
  - **Lower TFs (1-5min)**: NY open shelf (25,280s); W-patterns at LVNs for longs; lower highs for shorts.
- **Price Action Setups**:
  - **Bullish Dips**: Buy PDVAH/LVN holds (25,100-25,225) if reclaim NY open/POC; scale out at 25,350 (TP1, 60-80% position).
  - **Bear Traps**: Shorts trapped below PDVAL/NY open; use for squeezes on reclaims.
  - **Failed Breakouts**: Look above/fail at weekly POC (25,340s) or channel top for shorts; 250pt reversals possible in thin areas.
  - **Rotations**: Inside day liquidity build (e.g., 25,100-25,350); no-trade zones in prior day range.
- **Order Flow Insights**:
  - **Tape Reading**: Track large players (e.g., "Mr. 175" bid spoofing lows at 25,075/25,150/25,162; absorbs sells); absorption (positive delta on sells); spoofing (large bids/asks pull).
  - **Trapped Liquidity**: Bears trapped below 25,082 (11x tests); bulls trapped above 25,410 (564-lot buy at 25,410).
  - **Biases**: Sellside delta below 25,200 (bear control); buyside delta above LVN (bull reclaim); delta divergence (ES/SPY vs NQ).
  - **Volume Profile**: LVNs as magnets/shelves (25,225 resistance); thick nodes (25,340 POC) as rejection; excess lows for bids.
- **Fib & Math/Stats**:
  - 61.8% retrace of swing (25,500-25,088) = key bid (~25,088).
  - 50% fib + confluence (25,350); 100%/200% extensions for targets.
  - 2x initial balance/opening range projections (~25,500).
- **Correlations**:
  - **ES/SPY**: Gamma walls (670 SPX/600 QQQ); channel mean reversion; 5/20-day MAs.
  - **MAG7**: Gaps up trap shorts (NVDA >75, TSLA >81, AMZN >27); relative strength.
  - **VIX**: Range 16-18; >18 breakout = market rollover.
  - **Gold**: Bullish hold >3000 (ATH target); carry trade unwind risk.

## 3. Development Tips & Best Practices
- **Coding Tips for Python Algos**:
  - **Profile Calculation**: Use `pandas` + `numpy` for TPO/volume profiles (e.g., bin prices into 1000 rows/2-tick bins); detect LVNs (low volume < threshold), POC (max volume bin), VAH/VAL (70% volume range).
  - **Order Flow**: Simulate footprint with tick data (CBOE/NinjaTrader export); compute delta (buy - sell volume per bar); track large orders (>500 lots) via cumulative volume delta (CVD).
  - **Fib Retracements**: `scipy`/`ta-lib` for auto-fib (61.8% of recent swing high-low).
  - **Trapped Liquidity**: Flag "traps" on failed extremes (e.g., 3+ tests of LVN without close beyond); momentum on reclaim (RSI >50 + delta flip).
- **Best Practices**:
  - **Risk Management**: Structure-based stops (e.g., below LVN/NY open); max 30pt risk; scale out 60-80% at TP1 (POC).
  - **Entry Filters**: Wait for absorption (positive delta on sell bars); avoid front-running (no new longs above POC).
  - **Avoid Pitfalls**: No longs into fib resistance (61.8% + POC); ignore thin liquidity repricing (250pt slams); no chasing squeezes (poor R:R).
  - **Optimization**: Backtest on OPEX/rollover days (low vol chop); use walk-forward on inside bars; optimize for 68-74% win rate (scalps 20-100pts).
- **Common Pitfalls**:
  - Chasing highs/lows (e.g., no longs post-CPI without pullback).
  - Ignoring traps (e.g., bears under PDVAL).
  - Multi-tool discrepancies (NinjaTrader vs TradingView VAH ~40pt diff; verify manually).

## 4. Tools & Technologies
- **Platforms**: NinjaTrader 8 (footprint, volume profile, DOM delta/price priority; anchored to 9:30ET); TradingView (periodic profiles, fibs); Bookmap (heatmaps for spoofing/liquidity).
- **Libraries/Frameworks (for Python Impl.)**:
  - Data: `yfinance`, `ccxt` (futures), or CME/NinjaTrader API for tick/order flow.
  - Analysis: `pandas`/`numpy` (profiles), `ta-lib` (EMA/fib), `matplotlib`/`plotly` (visuals).
  - Order Flow: Custom CVD/footprint via `vectorbt` or `pyorderflow`.
- **Data Sources**: CME real-time (NQ H/M contracts); gamma levels (SpotGamma); pre-market GlobeX.
- **Dev Tools**: VS Code/Jupyter for backtesting; Pine Script for TradingView prototypes.

## 5. Actionable Insights
- **Implementation Steps**:
  1. Fetch tick data; compute session profiles (930-1600ET, 1000 rows).
  2. Detect setups: Long if price > PDVAH/LVN + delta >0 + reclaim NY open.
  3. Entry: On absorption (sellside delta flip); stop below structure (e.g., -20pts).
  4. Exits: TP1 60% at POC/LVN resist (25,340); trail runners to fib ext (25,500).
  5. Params: Fib levels (0.618 retrace); LVN thresh (bottom 20% volume); min delta flip (100 lots).
- **Testing/Validation**:
  - Backtest 100+ inside bar days (OPEX); Sharpe >1.5, drawdown <5%.
  - Forward test: Paper trade 20 sessions; validate on ES/NQ divergence.
  - Config: Risk 0.5-1% per trade; max 2-3 micros/50k acct.

## 6. Important Notes & Warnings
- **Risk Considerations**: High vol in thin areas (250pt reversals); OPEX/rollover chop; carry trade unwind (24-48h risk, gold/JPY hedges).
- **Limitations/Caveats**: Profiles shift intraday (recalc every 30min); NinjaTrader discrepancies (VAH 25,160-25,210); no pro-trend longs (down channel bias).
- **Edge Cases**: Straight squeezes (no pullback); spoof bids (e.g., Mr.175 at lows); VIX >18 (rollover); MAG7 weakness (Apple sells drag NQ).
- **General Warnings**: Use hard stops; no over-sizing (2-3 micros/50k); avoid no-trade zones (prior day range); thin liquidity = fast repricing. Trading involves substantial risk of loss.