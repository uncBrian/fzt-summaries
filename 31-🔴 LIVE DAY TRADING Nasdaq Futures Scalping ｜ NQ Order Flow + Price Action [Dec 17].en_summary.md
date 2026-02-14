# 31 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Dec 17].en

*Summary generated from transcript*

---

# NQ Futures Live Day Trading Session Summary: Dec 17 (Scalping with Order Flow + Price Action)

## 1. Overview
Live scalping session on NQ Futures (/NQ) during rollover week, starting pre-market (Asia/NY open) and running through NY session. Trader analyzes multi-timeframe context (daily/weekly/hourly), identifies no A+ setups due to balance/rotation at key levels (e.g., 50% fib pullback, POC, VAH/VAL). Focuses on 2 main plays: **look above and fail shorts** (above 520s LVN) or **dip-buy longs** (hold developing weekly profile or PD VAH ~350-320). Avoids yesterday's choppy range (930 level, 330s-220s). Live trades small scalps (longs/shorts ~20pts), observes heavy rotation/chop until late-session downside expansion (~1.4% down). Cross-references ES/SPY/QQQ/VIX/MAG7 for confluence. Emphasizes patience, no trading inside ranges, and end-of-auction signals. No major news; cautions OPEX/rollover traps.

## 2. Key Concepts & Technical Details
- **Multi-Timeframe Analysis**:
  - **Daily/Weekly**: Broke range last week; Monday-Tuesday sell continuation; Tuesday gap to old weekly POC. >50% fib pullback + thick yearly profile (red/blue box = weekly range). EMAs clustered (5/20/50-day). Balance (±2SD, flat, 0-line). Low-volume nodes (LVN) for traps.
  - **Hourly**: Developing weekly profile bid test; naked old POC held NY open; channel build (swing high/low); failed 70% fib. PD VAH/VAL, 930 level confluence.
  - **Intraday**: ORB (opening range break), IB (initial balance), PD levels (high/low/close/POC/VAH/VAL). No-trade zone: 330s-220s (liquidity build).

- **Trading Strategies/Techniques**:
  - **Fail Breaker/Look Above & Fail Shorts**: Take high (520s LVN), smack rejection → trade inside range. Avoid inside chop.
  - **Dip-Buy Longs**: Hold developing weekly profile or PD VAH (350-320 confluence); TP1 ~TP2 200pts banger.
  - **Expansion Models**: Trade breaks outside ranges (e.g., PD value reject → downside). Bear traps at lows (absorption, delta flip).
  - **Order Flow Biases**:
    - **Absorption/Delta Divergence**: Positive delta at lows = passive buying (end auction signal). Negative delta wicks = excess/sellers trapped.
    - **Refresh Sellers**: Passive reloads at levels (e.g., 20s/40s/56s); spoofing bids to flush.
    - **Delta per Bar**: Offside delta (sellside at highs = trapped bears).
    - **Footprint**: Imbalances (buy/sell side), unfinished auctions (no excess).
  - **Confluence**: VAH/VAL/POC + EMAs + fibs (50/61/70%) + LVN/HVN + gamma (SPY 675/680/75s).
  - **Cross-Market**: ES/SPY/QQQ/VIX/MAG7 alignment (e.g., SPY VWAP/PDC/20-day mean reversion). VIX stair-step rotations.

- **Mathematical/Statistical Concepts**:
  - **Volume Profile**: HVN (thick nodes = balance/rotation), LVN (thin = acceleration/traps). POC = most traded price.
  - **Fibs**: 50% pullback defense, 70% fail, 61.8% extensions (e.g., Tesla 261.8=500).
  - **Standard Deviation**: ±2SD bands for balance.
  - **EMAs**: Rolling Fib EMAs (Flow Zone Pro) for dynamic support/resistance.
  - **Delta**: Cumulative/per-bar divergence for aggression/passivity.

- **Live Observations**: Choppy open (20pt range 400-220); seller traps at lows; late expansion to PD low/weekly POC. Bearish: Nvidia cracks, MAG rotation out of AI.

## 3. Development Tips & Best Practices
- **Coding Tips for Python Algos**:
  - Use **TA-Lib** for EMAs/fibs; **pandas_ta** for volume profile approx (custom POC/VAH/VAL via TPO logic).
  - Order flow sim: Track delta (bid/ask imbalance) via tick data; detect absorption (high volume, no price move).
  - **Backtest Ranges**: Avoid trading inside PD/IB ranges (e.g., if price in 330s-220s, no entries).
  - Pitfalls: Rollover contract levels incorrect → hardcode weekly levels (e.g., PWL 741).
  - Optimization: Multi-TF confluence filter (e.g., enter long only if hourly hold + daily fib >50%).

- **Best Practices**:
  - **Patience/Confirmation**: Wait for reclaim/hold dips (e.g., PD VAH); no entries in "no-go" zones (yesterday's range).
  - **Position Sizing**: Small scalps (e.g., 20pts); trim on pivots (50% size at targets); runners for expansion.
  - **Risk Management**: Stops on pivots; cover on washes/excess; no counter-trend without divergence.
  - **Pitfalls Avoid**: Trading chop (barcoding/stairs); FOMO into traps (LVN pokes); ignoring cross-market (VIX stair).
  - **Optimization**: Pre-mark levels (PD/weekly VA/POC); monitor delta flips for traps.

## 4. Tools & Technologies
- **Platforms**: NinjaTrader (primary execution; smooth indicators, footprint, volume); TradingView (volume profile/footprint, free videos on setup).
- **Indicators**:
  - Flow Zone Pro (rolling Fib EMAs, PD/PW levels).
  - Anchored Volume Profile (930 session, row size 2/ticks, right placement).
  - Delta bars, footprint charts (bid/ask volume).
  - Bookmap (heatmaps for absorption/spoofing).
- **Data/APIs**: Tick volume for VAL/VAH/POC; gamma from SpotGamma/MentholQ/Unusual Whales (SPY levels: 675/680/75s).
- **Environments**: Prop firms (Apex 80% sale/$65 activation; avoid Topstep issues).

## 5. Actionable Insights
- **Implementation Steps**:
  1. Pre-session: Plot PD/PW VAH/VAL/POC/EMAs/fibs; mark no-trade ranges (e.g., 330s-220s).
  2. Entry: Long on dip-hold (confluence 350-320, delta flip); short on high-reject (520s LVN).
  3. Confirmation: Reclaim levels + absorption (positive delta lows); avoid if no excess.
  4. Exits: TP1 PD VAH (~100pts); runners to fib extensions (200pts banger).

- **Parameters/Config**:
  - Volume Profile: Anchor 930, row size 2/ticks, 1000 rows.
  - EMAs: 5/20/50-day clusters.
  - Fibs: 50/61.8/70%; targets 261.8 extensions.
  - Delta Threshold: >200 offside for traps.

- **Testing/Validation**:
  - Backtest: Rollover weeks (incorrect levels); chop vs expansion (delta divergence >80% win rate).
  - Forward Test: Paper trade confluence (e.g., VAH hold + VIX stair fail).
  - Metrics: Sharpe >1.5; avoid drawdowns in ranges (>3 tests = exit).

## 6. Important Notes & Warnings
- **Risk Considerations**: Counter-trend deadly (e.g., low-of-day shorts cook); chop gives gains back (no inside-range trades). Rollover: Wrong weekly levels on new contract.
- **Limitations/Caveats**: Low volume = traps (LVN pokes); no big news → rotations. VIX not breaking highs = no panic.
- **Edge Cases**: Bear traps at lows (delta flip, no excess); OPEX/Christmas thin liquidity; MAG divergence (Nvidia drag). Prop issues (Topstep crashes → switch firms). Always zoom out (yearly profile thin below 25k).