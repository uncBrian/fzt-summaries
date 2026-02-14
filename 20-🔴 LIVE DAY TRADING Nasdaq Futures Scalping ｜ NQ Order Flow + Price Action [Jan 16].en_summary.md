# 20 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Jan 16].en

*Summary generated from transcript*

---

# NQ Futures Live Day Trading Scalping Session Summary (Jan 16)

## 1. Overview
Live scalping session on Nasdaq Futures (NQ) focusing on **order flow + price action**. Session occurred on a "messy" Friday after a volatile week, with NQ opening near the **61-70% Fibonacci retracement** of the weekly range (Tuesday high to Wednesday low). Market rotated in a tight **800-900 point range** (key battleground), testing low volume nodes (LVN), high volume nodes (HVN), value areas, and POCs. Trader avoided early chop, took small long at VAL (stopped out), then shorts on breakdowns (100+ point runners). Chips (NVDA, AMD) showed relative strength; broader MAG7 mixed. Emphasis on patience in ranges, liquidity traps, and news awareness (home builder confidence, Trump speech at 10AM, Fed talks). Session ended flat/neutral into lunch, highlighting range-bound indecision ahead of earnings.

Key price action: Rotation 900s→800s (multiple tests), drip lower to 700s/675s (gap fills, weekly VAL), relief bounces to VWAP/PC. Total move ~100-150 pts; no major breakout.

## 2. Key Concepts & Technical Details
- **Volume Profile & Nodes**:
  - **LVN**: Protected bids (e.g., 800s as key support; low volume shelf from Oct). Fast moves through LVNs (e.g., 675-725 single prints for fills).
  - **HVN**: Resistance (e.g., thickest area since Oct near 900s; daily/weekly POCs).
  - Visible Range (VPVR) for session context; weekly/daily profiles for VAL/VAH/POC.
  - **Bias**: No acceptance outside prior day/week value → rotation. Loss of 800s = flush to 755/550s; break 900s/925 = upside drift.

- **Value Areas & POCs**:
  - Current week VAL/VAH/POC, prior week POC/VAH, prior day VAL/PDC/PDL.
  - Stuck inside prior day/week value → no trend. Overhead resistance (prior week POC, developing POC ~885).

- **Fibonacci & EMAs**:
  - Weekly fib 61.8-70.8% (open midpoint).
  - EMAs: 5-day/20-day/50-day for mean reversion (e.g., low caught 20/5-day EMA + 50-day).

- **VWAPs & Sessions**:
  - NY Open VWAP (blue line), 24hr VWAP, session VWAP (9:30 anchor).
  - IB (initial balance, purple box), OR (15min opening range) – fails signaled fades.

- **Order Flow & Liquidity**:
  - **Absorption**: Heavy selling absorbed at lows (820s drip); bids at 800/775/600.
  - **Trapped Traders**: 250-300 lot sellers trapped (e.g., 820-800s → stop hunts → squeezes). Delta divergence (buy delta despite price drop = absorption).
  - **Imbalances/Single Prints**: Fills post-break (e.g., 675-725).
  - **Tape Reading**: Slow tape = indecision; CVD non-divergent = momentum continuation.

- **Strategies/Techniques**:
  - **Range Rotation**: Fade edges (800-900); long VAL bids, short VAH rejects.
  - **Failed Breaks/Look-Aboves**: Short post-fail (e.g., 900s fail → 800s).
  - **Liquidity Runs**: Target stops beyond nodes/gaps (e.g., below weekly VAL → 550/500s).
  - **Mean Reversion**: EMAs/LVNs (Asia/London bids on 200EMA).
  - **Scalps**: IB→VWAP (long reclaim); VA low→POC.
  - **Broader Context**: VIX box (stuck = range); MAG7/chips strength (NVDA 190 break →193/196); rotation to small caps/financials.

- **Math/Stats**:
  - No explicit formulas, but implied: Volume % for nodes (thick/thin areas); fib retracements (61.8%); Bollinger contraction → volatility expansion.
  - Gamma levels (ES 95/90); measured moves (leg-to-leg extensions).

## 3. Development Tips & Best Practices
- **Coding Tips**:
  - Python: Use `mplfinance`/`plotly` for VPVR/anchored profiles; `numpy` for fib calcs/EMAs; `ta-lib` for VWAP/IB/OR.
  - Detect LVN/HVN: Bin price levels by volume (>avg = HVN; <avg = LVN).
  - Order Flow Proxy: Cumulative Volume Delta (CVD) via `pandas` (buy vol - sell vol); absorption = price stall + delta divergence.
  - Trapped Liquidity: Track iceberg orders/large lots via L2 sim (e.g., `ccxt` for futures data).

- **Best Practices**:
  - **Patience**: Skip choppy opens; wait for acceptance outside value/IB. No fixed wait (e.g., 15/30min rules obsolete).
  - **Risk Mgmt**: Micros (1-3) on 50k; scale in (1→3); trail stops (e.g., breakeven post-5pts); trim 50-90% at TPs (e.g., 1st box).
  - **Position Sizing**: Account ATR-based (e.g., 3 minis on 300k w/6k DD); lock runners at +100pts.
  - **Avoid Pitfalls**: No revenge/FOMO; Friday caution (give-back week P&L); counter-trend needs tight risk (e.g., IB reclaim).
  - **Optimization**: Backtest range rotations (800-900); news filters (Fed/Trump); multi-TF (5m for entry, hourly/daily for bias).

- **Common Pitfalls**:
  - Trading ranges without edge (sit out if no clear liquidity).
  - Overstaying (e.g., no trim → black swan whips).
  - Ignoring tape slowness (drip ≠ snap flush).

## 4. Tools & Technologies
- **Platforms**: NinjaTrader (order flow, Flowzone Pro indicator, ATM strategies); TradingView (alerts, fibs, EMAs, multi-asset); Bookmap (L2 heatmaps, CME direct feed recommended – buy via site).
- **Indicators/Data**:
  - Flowzone Pro (momentum, sentiment, IB/OR/VWAP/PC auto).
  - Anchored VP (9:30-4PM); Order Flow Footprint (City/Cyd); CVD/DOM ladder.
  - Data: CME feed (no prop feeds for reliability); no web-based (disconnect risk).
- **Hardware**: PC (not MacBook – poor compatibility); high-spec for Bookmap.
- **APIs/Sources**: CME for L2/order flow; no specific Python libs mentioned (use `ninjatrader-py` or `bookmap-api` sims).
- **Other**: Discord for levels/alerts; no TradingView bugs (alert fails noted).

## 5. Actionable Insights
- **Implementation Steps**:
  1. Compute daily/weekly VP → extract POC/VAL/VAH/LVN/HVN.
  2. Anchor VWAP/IB/OR at 9:30; fib weekly extremes.
  3. Entry: Long VAL/IB reclaim (risk below LVN); short VAH/PDC reject (target next node/gap).
  4. Exit: Scale at boxes (1st TP 50%, trail runner); stop at prior swing/EMA.
  5. Filter: Volume > avg; delta divergence; no trade in VIX box.

- **Parameters**:
  | Parameter | Value/Example |
  |-----------|---------------|
  | Range Threshold | 100pts (e.g., 800-900) |
  | TP Levels | Node edges (e.g., 755, 550); gaps (yellow lines) |
  | Stop | 5pts ITM trail; shelf opposite |
  | Size | 1-3 micros initial; scale on confirm |
  | Time Filters | Post-NY open; avoid news (10AM Trump/Fed) |

- **Testing/Validation**:
  - Backtest: Range rotations (80% win in chop); drip breakdowns (delta filter).
  - Forward Test: Paper on Ninja; validate L2 sims vs. live CME.
  - Metrics: RR 1:2+; max DD <5%; win% 60%+ on scalps.

## 6. Important Notes & Warnings
- **Risks**: Friday P&L give-back; news volatility (Trump/Fed → whips); low volume holiday (MLK Monday midday close).
- **Limitations**: Messy ranges = low edge (sit out); no macro bias (technical only); drip moves lack snap (miss if impatient).
- **Edge Cases**: Failed news reactions (e.g., chip strength overrides); VIX pivot breaks (16.25/30 → heavy); trapped liquidity flips (300lot seller → squeeze).
- **Trader Mindset**: Physically/mentally fit; morning routine (mark levels); no overtrading (3 attempts max). Trading not sole income (landlord/music royalties). PC only; avoid web tools.