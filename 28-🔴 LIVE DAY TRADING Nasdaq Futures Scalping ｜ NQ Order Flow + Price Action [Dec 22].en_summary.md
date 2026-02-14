# 28 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Dec 22].en

*Summary generated from transcript*

---

# NQ Futures Live Trading Session Summary: Dec 22 Scalping (Order Flow + Price Action)

## 1. Overview
Live scalping session on NQ1! (Nasdaq E-mini Futures) during low-volume pre-holiday period (2 days to Christmas). Trader analyzes multi-timeframe structure (daily/hourly/overnight), order flow traps, and correlations with ES, SPY, QQQ, VIX, and MAG7 stocks (AAPL, AMZN, GOOG, META, MSFT, NVDA, TSLA). Session focuses on **gap fills, balance rotations, and trap setups** amid expected drifts/flushes. Key bias: Bullish on pullbacks to support (LVNs, MAs) but cautious near supply (2-week balance 8900-9230). Trades: 1 main long scalp (~30-40 pts profit after partials/trailing), multiple small flips on props. Market pins in rotation (~120-200 pt range); ends sleepy post-lunch.

**Session P&L**: Green across accounts (flips + scalps); emphasizes low-volume risk management over forcing trades.

## 2. Key Concepts & Technical Details
- **Market Structure & Levels**:
  - **Daily**: Gap up over Friday close/LVN (~previous low volume node as support). Bollinger Bands contracting (MAs tight); expects expansion/volatility post-holidays. 20/50-day MAs as pullback support. Highs liquidity above (~9300+).
  - **Weekly/Multi-Week Balance**: 2-week range 8890-9230 (old POC ~9223 naked). Gaps over prior week value (bullish but near supply).
  - **Hourly/Intraday**: Old week value below; gray box (POC ~700s), blue boxes (PD VAH, Globex highs/lows, trendline liquidity). VWAP (session/NY), imbalances (e.g., 33-39, 60s).
  - **Overnight**: Cash gap fill possible; no washouts (extended longs untested).

- **Trading Strategies/Techniques**:
  - **Trap & Reclaim Setups**: Buy after **look below/fail** (e.g., IB low, Globex/PD highs). Wait for **absorption/excess** (e.g., 179 sellers trapped at lows). Long bias on reclaim of blue boxes (e.g., 670s-705s).
  - **Low-Hanging Fruit**: PD/prior week highs/lows, gamma levels (SPY 84-85, QQQ 184-176).
  - **Rotations/Auctions**: Avoid mid-value chops; trade edges (e.g., IB break to VWAP). Partial on imbalances (e.g., 37-45).
  - **Order Flow Biases**: **Delta divergence** (huge sell delta at 704 trapped). Track passive buyers/sellers (e.g., bid walking up 70→90). Trap shorts via flush to LVN + reclaim.
  - **Multi-Asset Confirmation**: ES stronger (reclaims old range); SPY gamma pins (84s); QQQ flyer but rejects thick balance. MAG7: Long dips if reclaim ranges (e.g., AAPL >76, AMZN double bottom 226-232).
  - **Mathematical/Stats**: Volume nodes (LVN as support/resistance), fib retraces (30-50% pullbacks), POC/VAH/VAL shifts (e.g., session POC 697→720). VIX <15 = low vol grind.

- **Algo-Relevant Insights**:
  - **Trap Detection**: Excess volume at edges (sellers at 704-705, buyers reloading 70-90). Failed 3x drives lower = reclaim bias.
  - **Imbalances**: Thin areas (e.g., 33-39 pts) for targets; fill on momentum.
  - **Correlations**: NQ lags ES/SPY on Apple weakness; VIX divergence signals unwind.

## 3. Development Tips & Best Practices
- **Coding Tips**:
  - Detect **traps**: Volume spikes + failed break (e.g., wick > body, delta divergence > threshold). Use cumulative delta for seller absorption.
  - **Level Automation**: Anchor VP from session open/IB; track POC/VA shifts dynamically. Code LVN as min volume bars (e.g., <avg vol * 0.5).
  - **Entry/Exit Logic**: Limit orders at blue boxes; market break if unfilled + momentum (e.g., delta > +500). Trail stops under PC/LVN (e.g., 10-20 pt buffer).
  - **Python Impl**: Use `pandas_ta` for VWAP/EMA; `tvdatafeed` for live NQ1! data. Backtest traps with `vectorbt` on 1-min OHLCV + delta.

- **Best Practices**:
  - **Size/Scale**: Small size in low vol (holiday drifts); partial 50% at imbalances/VWAP.
  - **Avoid Pitfalls**: No chasing highs (near supply); cut on no momentum (e.g., static bids). No mid-value rotation trades.
  - **Optimization**: Multi-TF confluence (daily bias → intraday exec). Correlate ES/SPY (if ES reclaims NY open, long NQ).

- **Common Pitfalls**:
  - Buying unwashed extensions (no traps/absorption).
  - Ignoring low vol: "Juggling bids" (pulling orders) = no conviction.
  - Overtrading post-lunch (volume dies).

## 4. Tools & Technologies
- **Platforms**:
  - **TradingView**: Analysis (VP, VWAP, imbalances, MAG7/indices). Native volume footprint (2-tick, right-positioned).
  - **NinjaTrader**: Execution (DOM/order flow); City Footprint for delta/volume.

- **Libraries/Frameworks** (Algo Impl):
  - **Python**: `yfinance`/`cqg` for futures data; `mplfinance` for VP; `numpy` for delta calc; `backtrader` for backtests.
  - **Indicators**: Flow Zones (rolling fibs), session/NY VWAP, anchored VP (free native TV).

- **Data/APIs**:
  - NQ1! continuous contract (avoid new contract for old balance vol).
  - Finnviz/heatmap for breadth; gamma levels (SPY 70/75/80/82/85).

- **Environments**: Prop firms (Apex, TPT, Lucid); copiers (Affordable Indicators Trade Copier for multi-acct).

## 5. Actionable Insights
- **Implementation Steps**:
  1. **Pre-Open**: Anchor VP (daily/weekly); mark LVN/POC/balances (8890-9230). ID traps (overnight gaps).
  2. **Entry Rules**: Long on IB low reclaim + delta absorption (e.g., bid reload 70→90). Limits at blue boxes (670s/705s).
  3. **Targets**: Imbalances (33-39 pts), VWAP/PC, VAH. Partial scale-out (50% at first imbalance).
  4. **Stops**: Under LVN/PC (10-20 pts); trail on reclaim.
  5. **Params**: Vol threshold (LVN <0.5 avg); delta >±500 for traps; max hold 1-2 hrs low vol.

- **Testing/Validation**:
  - Backtest holiday low-vol days (VIX<15): Trap reclaims yield 60-70% WR.
  - Forward test: Multi-asset (ES lead > NQ); sim 40 props with copier lag mitigation.
  - Optimize: Walk-forward on 1-min data; Sharpe >1.5 target.

## 6. Important Notes & Warnings
- **Risks**: **Low vol = traps/flushes**; drifts unwashed (no shakeouts). Size down (holiday mode); no revenge after cuts.
- **Limitations**: New contracts distort old vol (use NQ1!). No auto-liq on some props (manual/time-based rules).
- **Caveats/Edges**: Relative weakness NQ vs ES (Apple drag); crowded shorts (JPY curve ignored). Avoid post-NY open if no volume.
- **Edge Cases**: Failed pops (e.g., 705 sellers reload); VIX sub-15 grind (slow, no fades); multi-leg traps (2-3 fails = strength).