# 22 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Jan 14].en

*Summary generated from transcript*

---

# NQ Futures Live Trading Session Summary: Jan 14 Scalping (Order Flow + Price Action)

## 1. Overview
Live scalping session on Nasdaq 100 E-mini Futures (NQ) during NY open, focusing on a **rotational market** trapped in a 400-point range (25,600–26,000). Trader returns after 10-day break, easing in with low-risk scalps. Emphasis on multi-timeframe analysis (daily/hourly/5m/1m), volume profile, order flow (delta, large lots), and key levels from prior weeks. Market shows weakness in tech (MAG7 gaps down, VIX bidding), rejecting 26,000+ resistance 8x. Trades: Short scalps on fades/breaks (e.g., 700s to POC), one long reclaim test. Session ends ~1.5% down on NQ, with ~200-pt rotations. Goal: Translate to algos via levels, traps, and flow signals for mean-reversion/breakout.

## 2. Key Concepts & Technical Details
- **Market Structure & Ranges**:
  - **Weekly Initial Balance**: Mon-Tue high/low = weekly range; wait for acceptance outside for continuation.
  - **Daily**: 26,000+ resistance (passive selling, 8 rejections); LVN bids ~25,600; 400-pt rotation (25,600–26,000); node ~25,800s. Bollingers contracting, EMAs tight (bids in LVN).
  - **Hourly**: Stuck between old 2W balances (Dec 29+); failing to shift POC/value higher. Under developing week value; key POCs: prior week (~25,680–700s, 3 weeks' worth), 25,550s target if <680s.
  - **Intraday**: IB (9:30–10:30 high/low); gray boxes = VPAs/nodes (e.g., 25,720s bids, 25,830s resistance). Rotation if heavy <680s/850s; upside to 25,900 if >850s base/hold.
  - **2-Leg Patterns**: Common for traps (e.g., 2-leg up to fade, 2-leg pullback in trend).

- **Trading Strategies/Techniques**:
  - **Fade Pushes**: Short failed upside into resistance (26,000, 830s, 720s sellers); long dip/reclaim if flip (e.g., NY open 740s).
  - **Break/Reclaim Scalps**: Short break 700s to prior week POC (scalped); long prior week POC reclaim (dip/rip test).
  - **Order Flow Biases**: Passive selling 26,000+ (unloading); big sellers (e.g., 720s 158-lot, 15s); delta outliers (buy @511/617 trapped, sell @700/780). Aggressive buy/sell vs passive (e.g., aggressive buy + passive sell = absorption).
  - **Traps & Liquidity**: Build liquidity (e.g., buyers trapped NY open/820s for downside); wash trapped delta (e.g., 190-lot buy @lows).
  - **Expansion vs Rotation**: Trend if outside IB (e.g., <IB heavy = downside to 550s/300s); rotation inside (full range 680–900). IB reclaim → VWAP target (Tyson's trade).
  - **Correlations**: NQ weakest (tech heavy); monitor ES/SPY (990s rejection), QQQ (20/50DMA), VIX (18/18.6 breakout = downside), MAG7 (gaps down, NVDA rejects 86s).

- **Mathematical/Statistical Concepts**:
  - **Volume Profile (VP)**: Anchored 9:30 (2 ticks/row or 1000 rows); POCs, VAL/VAH, LVNs/nodes for S/R. Fixed-range VP identical for session highs/lows.
  - **Delta/Outliers**: Volume/delta spikes (e.g., buy delta @17s trapped); divergence (price high/low vs delta).
  - **Imbalances**: Untested gaps (e.g., 662–679, 682–687) for fills.
  - **Measured Moves**: 2W range edges (20-pt blocks ~540–560s); 200-pt rotations.
  - **EMAs/Bollinger**: Tight EMAs/BB contraction = low vol buildup.

## 3. Development Tips & Best Practices
- **Coding Tips for Python**:
  - Use **anchored VP** (e.g., `ta-lib` or custom TPO calc anchored to 9:30 ET); plot POCs/VAL/VAH as dynamic S/R.
  - Order flow: Parse tick data for delta (bid/ask vol diff), outliers (>avg lot size, e.g., 100+ lot thresholds).
  - Multi-TF: Align daily/hourly levels with 1m/5m entries (e.g., `pandas` resample for IB high/low).
  - Trap detection: Scan for delta flips post-break (e.g., buy delta after low = trap).

- **Best Practices**:
  - **Risk/Sizing**: Low risk easing in (1 account); pay self on way (scale out TP1 @POC, TP2 @prior open/low). Hard stops; trail to 1R+ on runners.
  - **Avoid Pitfalls**: No mid-range trades; no new shorts in discount (deep 2SD); avoid low-of-day shorts (wait 2-leg trap). Respect structure (reclaim = exit).
  - **Optimization**: Backtest IB breaks (e.g., <IB heavy → 550s); filter by VIX >18, MAG weakness. Use CVD for divergence.

## 4. Tools & Technologies
- **Platforms/Charts**: TradingView (free: VP footprint, anchored VP); NinjaTrader (footprint, Flow Zone Pros indicators, Bookmap integration).
- **Indicators**:
  - Anchored VP (9:30, 2 ticks/1000 rows, right-aligned).
  - VWAP (24h, NY open); EMAs/BB; Flow Zone Pros (custom? for zones).
  - Footprint charts (delta/vol); Bookmap (heatmaps, DOM stacking, spoof detection).
- **Data/APIs**: CME tick data (order flow); FinancialJuice/Squawk for news. Correlate: VIX, ES/NQ/QQQ/SPY/RTY/YM, MAG7 ETFs (QQQ/SPY).
- **Dev Stack**: Python (`pandas`/`numpy` for VP calc, `mplfinance` plot); backtest `backtrader`/`zipline`; live `ib_insync` (Interactive Brokers) or `ccxt` for futures.

## 5. Actionable Insights
- **Algo Implementation Steps**:
  1. **Fetch Data**: Daily/hourly OHLCV + tick for delta/VP (e.g., `yfinance` daily, CME API tick).
  2. **Compute Levels**: Anchor VP 9:30 ET; extract POC/VAL/VAH/IB (9:30–10:30 high/low). Pre-market: Weekly Mon-Tue range.
  3. **Signals**: Short fade >POC/reject (vol spike + neg delta); long reclaim IB + pos delta. Filter: VIX>18, NQ-ES spread >thresh.
  4. **Entry/Exit**: Entry on 1m break/reject (e.g., <700s short to POC); TP1 POC, TP2 prior week open (32s), trail runners. SL above reclaim.
  5. **Params**: Lot thresh=100+; delta div=2SD; RR min 1:2; max DD 1R.

- **Testing/Validation**: Backtest 1/1–1/14 on rotations (80% win?); walk-forward on IB breaks. Validate vs ES/VIX corr (>0.7 downside bias).

## 6. Important Notes & Warnings
- **Risks**: Rotational chop (mid-range traps); news (10am tariffs delayed, PPI/retail sales mixed); low vol traps (passive absorption). First day: Low size, no big risk.
- **Limitations/Caveats**: No continuation bias (balance creation > stops); tech weak but mean-reverts (20/50DMA bids). Avoid overtrade post-news/beige book (2pm).
- **Edge Cases**: VIX<18 = no downside; MAG strength = NQ lead; H1 spike (cover pre-new hour). Personal: Trader easing post-break (mental sharpness key). Always use hard stops; no own capital pre-profitable.