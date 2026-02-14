# 17 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Jan 22].en

*Summary generated from transcript*

---

# NQ Futures Live Scalping Session Summary: Order Flow + Price Action [Jan 22]

## 1. Overview
Live day trading session focused on **scalping NQ Futures** (Nasdaq E-mini) using **order flow (tape reading, delta, absorption)** and **price action (nodes, pivots, imbalances, trapped volume)**. Session starts pre-market (~9:15 ET), covers open through lunch, with real-time analysis across timeframes (daily/hourly/5min/1min). Key context: Gap filled on daily (~700 level), market in **big wedge/old range** (weeks 1-4 highs unaccepted), testing previous week value area low (~25,440). Two scenarios: **bullish squeeze to naked weekly POC (~900s)** if holds bids; **rotation down to prior pivots (~25,500/480)** if fails nodes. Trump news (Greenland deal, no tariffs) caused volatility. **PCE news (10:00 ET)** in-line (core PCE YoY, personal spending), no major reaction. Trader executes small scalps (longs/shorts at 650/670/700 pivots), misses big short (~100pts from 650 flip), emphasizes bias flips, patience, no rushing. Choppy "build liquidity" day in range, ends neutral after scalps netting ~140pts.

## 2. Key Concepts & Technical Details
### Trading Strategies & Techniques
- **Multi-Timeframe Structure Narrative**:
  - **Daily**: Gap fill under 700, old range/wedge (fail acceptance above weeks 1-4 highs), blue box bid (~25,500 demand).
  - **Hourly**: Previous week VA low (~25,440 node, thin drive up), naked EC (external combo) to 900s if holds; pivot retests (PD VAH/POC).
  - **5min/1min**: ORB (opening range break), flow zones (bullish/green above momentum EMAs, bearish/red below), low-volume nodes/imbalances for targets.
- **Order Flow & Tape Reading**:
  - **Bids/Asks Stacking**: Stat bids at 650/520/450 (limit orders waiting), aggressive sells from 670 (delta divergence).
  - **Absorption/Trapped Traders**: Aggressive sells absorbed by passive limits (e.g., under 660 trap shorts for upside fuel); spoofing (flash/pull orders at 70/60).
  - **Delta/Volume Signals**: Buying delta at lows = poor auction (no excess, avoid longs); outlying delta (65/80/90s) indicates trapped buyers/sellers.
  - **Footprint Insights**: Red delta at highs/lows + reversal = traps; unfinished auctions (no excess wicks) signal weakness.
- **Price Action Setups**:
  - **Pivots/Flips**: Resistance → support (blue box post-Trump spike); 450/520/650/670/700 key.
  - **Imbalances/Nodes**: Low-vol nodes (naked POCs, gaps) as magnets; single prints for runners.
  - **Mean Reversion**: 20-day MA, Bollinger mean (50% retrace room up/down).
  - **Bias Flips**: Hold previous week VAL → long squeeze; lose 650/670 aggressively → short to PD VAH/VWAP.
- **Correlations**: ES/SPY/QQQ gap fills lagging (ES ~4976, SPY 9160-9170); MAG7 strength (META/NVDA up), VIX fade under pivots → squeeze potential; DXY pressure off.
- **Mathematical/Statistical Concepts**:
  - **Volume Profile (VP)**: Anchored 9:30-16:00; POC/VAH/VAL for support (e.g., PD POC strong bid).
  - **Fib Retracements**: 50%/61.8% golden pocket (~previous day high + LTF algo).
  - **Excess/Auctions**: Poor excess (no long wicks/red delta lows) = invalid lows/highs.
  - **Order Flow Bias**: Delta divergence (price up/sell delta = reversal); trapped volume (high delta extremes + structure break).

No explicit algos/code, but emphasis on **quantifiable edges**: Level acceptance/rejection, delta thresholds, VP nodes.

## 3. Development Tips & Best Practices
- **Coding Tips for Python Algo Translation**:
  - **VP Computation**: Use `pandas` + `numpy` to bin price/volume (9:30 anchor); compute POC (max volume bin), VAH/VAL (70% volume range).
  - **Order Flow Simulation**: Replay tick data; detect absorption (high delta vs. price stall); spoofing (rapid bid/ask flash/pull > threshold).
  - **Trap Detection**: High delta (>2x avg) at extremes + reversal (close > open wick); backtest on structure breaks (higher highs/lows).
  - **Bias Flip Logic**: If price < key level (e.g., 650) AND delta negative AND volume spike → short signal.
- **Best Practices**:
  - **Narrative Building**: Daily → hourly (value shift?) → 5min (overnight action) → 1min (tape confirmation).
  - **Scalping Discipline**: Trim into nodes/imbalances; no hold through pivots; hotkeys for fast entry (Crosshair keyboard).
  - **Risk Sizing**: 1% risk; small size in chop ("not big risk day"); pay self on way up/down.
- **Common Pitfalls to Avoid**:
  - **Hesitation/Tilt**: Missing flips (e.g., 650 short) from overthinking; delta builds errors after 3 missed 100+pt moves.
  - **Rushing/Chop**: Avoid trading inside boxes/ranges ("chop chop"); wait for acceptance.
  - **No Excess**: Invalid auctions (e.g., no wick/excess at LOD) → fakeouts/knocks.
  - **Overextension**: No entries far from EMAs/flow zones; counter-trend risky without traps.
- **Optimization Techniques**:
  - Backtest multi-TF confluence (e.g., VP node + delta div + EMA hug).
  - Filter news (PCE in-line = ignore; BoJ CPI potential unwind).
  - Replay sessions for tape simulation; optimize delta thresholds (e.g., >avg vol).

## 4. Tools & Technologies
- **Platforms**: TradingView (VP, alerts), NinjaTrader (footprint, real-time POC flip).
- **Order Flow Tools**:
  - **Bookmap Pro**: Heatmap for liquidity/stuck traders (outlying delta, spoofing).
  - **Footprint Charts**: 1min/5min delta/volume profiles (sell/buy imbalance).
- **Indicators**:
  - Anchored VP (9:30), session VP, flow zones (momentum color candles), 20/21-day EMA, Bollinger Bands.
  - DOM columns: Price, Delta, Bid/Ask, Vol Profile Sell/Buy, Session VP.
- **Data/APIs**: Tick data (Ninja for precise POC); CME futures feed; no specific Python libs mentioned, but imply `yfinance`/`ccxt` for replay.
- **Hardware**: Crosshair keyboard (hotkeys for entries).
- **Funded Firms**: Apex (cheap evals), TPT (daily payouts, code: flowzone), Lucid/Tradeify/FundedNext (no intraday trail).

## 5. Actionable Insights
- **Implementation Steps**:
  1. **Pre-Market**: Anchor VP 9:30; mark PD VAH/POC/VAL, weekly VA low/gaps, 20-day EMA.
  2. **Bias Setup**: Bull if bids hold 25,440/650 (target naked POC 900); bear if aggressive under 650/670 (target PD VAH ~25,440/VWAP).
  3. **Entry Triggers**: Long on absorption (buy delta lows + structure hold); short on rejection (sell delta highs + flow zone red).
  4. **Targets/Exits**: Imbalances/nodes (e.g., 520/450 bids); trim 50% at pivots.
  5. **Validation**: Replay tape; confirm delta > avg + price stall.
- **Parameters**:
  - Key Levels: 25,440 (PW VAL), 25,650/670/700 (pivots), 25,900 (bear cap).
  - Delta Threshold: 2x avg for traps; excess wick >5pts.
  - Time Filters: Avoid pre-9:30/16:00; news ±15min.
- **Testing Approaches**:
  - Backtest: Level breaks + delta div on historical ticks (e.g., Jan data).
  - Forward Test: Paper trade flips (lose 650 → short).
  - Metrics: Win rate on confluence (VP node + tape); Sharpe >1.5 target.

## 6. Important Notes & Warnings
- **Risk Considerations**: **High chop risk** in boxes/old ranges ("chop chop"); 1% max risk; hard stops always (no guessing bottoms).
- **Limitations/Caveats**: Scalpy day (no big holds); spoofing common (flash/pulls); news non-reaction still volatile (PCE in-line).
- **Edge Cases**: **Fake auctions** (no excess → invalid); tilt from missed moves (3x 100pt misses → sit out); correlations break (ES/SPY lag NQ); overnight BoJ CPI (carry unwind risk). **No criminal/illegal advice**; pure educational. Be patient—liquidity build days precede breakouts.