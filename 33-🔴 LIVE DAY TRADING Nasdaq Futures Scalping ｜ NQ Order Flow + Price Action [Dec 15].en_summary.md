# 33 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Dec 15].en

*Summary generated from transcript*

---

# NQ Futures Live Trading Session Summary: Dec 15 (Scalping with Order Flow + Price Action)

## 1. Overview
Live scalping session on NQ Futures (December contract until rollover ~Tue/Wed). Trader unable to execute due to NinjaTrader W8 form issue (non-US tax form glitch blocking prop/live accounts). Focused on **pre-market bias setup, real-time price action calling, and education**. Bearish protrend bias post-range breakout: expect rotation down from supply (e.g., 25,500) to high-volume nodes/targets (25,300/280/200). Observed ~150-250pt downside move with inside-bar rotation (no major news, OPEX week volatility). Key: Trap liquidity highs/lows, fade value extremes. Correlated assets (ES/SPY weak, Tesla strong drag). Session emphasized multi-TF confluence, order flow reads for traps/absorption. Total called trades: 2x shorts (~50-100pts each), 1x counter-trend long (risky, skipped personally).

## 2. Key Concepts & Technical Details
### Trading Strategies/Techniques
- **Protrend Rotation Post-Range Break**: Leave 2-week balance range (high volume node ~25,300-480); pullback leg to test VAL/POC. Short fades above PD VAH/POC (25,500-560); targets HVN/mean reversion (25,300/280/200/150). Long only on reclaim PD VAL + basing (bull trap avoidance).
- **Liquidity Traps & Failed Breaks**: Short look-above-fail at PD VAH (25,470-500); trap breakout buyers/shorts. Long look-below-fail at PD VAL/low (25,119-145). Multi-leg: 2nd leg relief sells into supply.
- **Order Flow Bias**: Heavy vs. key levels (e.g., sellers at NY open 25,470 caught). Delta divergence (sellside delta at highs/lows). Absorption (buyers defend lows → trapped sellers → relief rally).
- **Multi-TF Confluence**: 
  | Timeframe | Key Levels (Old Contract) |
  |-----------|---------------------------|
  | Weekly   | VAL ~25,450; POC ~25,560 (naked) |
  | Daily    | VAH 25,500; VAL 25,145; POC 25,340 |
  | Hourly   | PD VAH 25,470; PD VAL 25,119 |
  | Intraday | HVN 25,300; LVN 25,480-500; Fib 61.8% retrace |
- **Correlations**: ES/SPY reject VWAP (84.70-82 gamma); Tesla +4% drag (480 breakout, OPEX gamma); MAG7 weak (AAPL/MSFT/AMZN down 1-1.5%); VIX range (16.50 breakout?); BTC fail reclaim.
- **OPEX/Rollover**: Thin tape, inside bar probable; Dec→Mar rollover (volume shift Tue/Wed).

### Mathematical/Statistical Concepts
- **Volume Profile**: VAH/VAL/POC as fair value (70% volume traded); HVN (acceptance, support/resistance); LVN (acceleration zones, poor fills → rejection).
- **Delta (Order Flow)**: Cumulative buy/sell volume diff; offside delta (e.g., +delta lows = trapped sellers → relief). Imbalance thresholds implied (e.g., aggressive >100-lot Bookmap stacks).
- **Fib Retracement**: 50-61.8% on range break for pullback entries (e.g., 61.8% ~25,500 short).
- **Mean Reversion**: 20/50-day EMAs converge; Bollinger low ~24,800 extension target.
- **Liquidity Stats**: Trap size (e.g., 167-281 lot Bookmap); % trapped (visual via footprint divergence).

### Biases & Order Flow Understanding
- **Bearish Tilt**: At mean post-range; drift-up sell into supply (no reclaim 25,560/600). Protrend down unless PD VAH reclaim.
- **Order Flow Reads**: Positive delta lows = buyer defense (trap shorts); negative delta highs = seller control. Absorption (delta divergence vs. price) → reversal signal.

## 3. Development Tips & Best Practices
- **Coding Tips for Python Translation**:
  - Use `marketprofile` lib or custom POC/VAH calc: Aggregate volume by price bins (e.g., 0.25pt ticks); POC = argmax(volume); VAH/VAL = 70% volume tails.
  - Order Flow: `orderflow` or `dxFeed` for L2/footprint sim; delta = bid_vol - ask_vol per bar; threshold alerts (>2σ deviation).
  - Algo Entries: Short if price > PD VAH + delta < -threshold + LVN break; scale-out at HVN (e.g., 25% at each Fib target).
  - Backtest: Replay via `zipline`/`backtrader`; sim traps with liquidity sweeps (wick > body * 1.5).
- **Best Practices**:
  - Multi-TF Filter: HTF bias (weekly POC reject → intraday shorts); LTF confirmation (5min delta flip).
  - Position Mgmt: Partial at TPs (25% TP1 HVN, 50% TP2 VAL, runners to extension); trail stops on VWAP/POC reclaims.
  - Alerts: Price + delta (e.g., TradingView: `ta.delta > 1000` at VAH).
- **Common Pitfalls**:
  - FOMO counter-trend (e.g., long in discount without VAL reclaim → trap).
  - Ignoring traps: New shorts below PD low without flush (stuck shorts defend).
  - Rollover Blindness: Levels thinner on old contract; switch at 40%+ new vol.
- **Optimization**:
  - Param Sweep: VA % (68-80%), delta thresh (1-3σ), fib levels (38.2-78.6%).
  - Walk-Forward: Test OPEX weeks separately (higher vol/var).

## 4. Tools & Technologies
- **Platforms**: NinjaTrader 8 (primary DOM/footprint; issue-prone logins); TradingView (volume delta/footprint, anchored VP from 9:30 NY).
- **Indicators/Tools**:
  - Footprint Chart (2-tick rows, delta/profile); Bookmap (iceberg/absorption stacks).
  - Anchored VP (NY open); VWAP (24h/NY); EMAs (20/50-day).
- **Data/APIs**: CME Futures (dxFeed/Rithmic for L2/order flow); no explicit Python libs mentioned, but imply `yfinance` (spot corr), `cqg`/`tt` for futures replay.
- **Libs for Algo (Suggested)**: `pandas`/`numpy` (VP calc); `matplotlib` (profile viz); `ta-lib` (VWAP/EMA); `pyorderflow` (delta sim); `backtrader` (BT w/ custom indicators).

## 5. Actionable Insights
- **Implementation Steps**:
  1. Fetch OHLCV + L2 (e.g., `ccxt` CME proxy or `polygon.io`).
  2. Compute VP: Bin price (0.25pt), POC/VA (70% vol); PD/Weekly via session splits.
  3. Signals: Short `price > PD_VAH & delta < -1000 & vol_ratio < 0.3` (LVN); TP1=PD_POC (33%), TP2=HVN (50%), TP3=VAL (17%).
  4. Entry Filter: NY open fail (9:30 wick reject); corr check (ES VWAP reject).
  5. Params: Row size=2 ticks; Delta thresh=±500 (scale by vol); Max hold=30min (scalps).
- **Config/Details**: Contract=NQM24 (post-roll); Alerts: VAH/VAL ±0.25%; OPEX mode (+vol filter).
- **Testing/Validation**: Replay Dec 15 data; Sharpe>1.5 on 100 runs; out-sample OPEX weeks; sim traps (winrate>65% on HVN hits).

## 6. Important Notes & Warnings
- **Risks**: OPEX gamma/vol spikes (Tesla 0DTE wild); rollover thin tape (false breaks); 1-stock drag (Tesla +4% vs. MAG weak → divergence traps).
- **Limitations/Caveats**: Visual order flow (no pure quant; delta estimates); no news → inside bar (low R:R post-move); old contract levels till Tue (adjust +20pts new).
- **Edge Cases**: Reclaim PD VAH/POC → flip long (thesis invalid); Tesla breakout >480 → invalidate shorts; VIX>17 → panic flush (extension to 24,800); trap absorption (delta vs. price diverge → reversal). Always hard stops (e.g., VAH reclaim); no overleverage (1-2% risk/scalp).