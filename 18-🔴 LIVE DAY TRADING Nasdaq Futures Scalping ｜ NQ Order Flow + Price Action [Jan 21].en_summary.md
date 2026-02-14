# 18 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Jan 21].en

*Summary generated from transcript*

---

# NQ Futures Live Day Trading Session Summary: Scalping with Order Flow + Price Action [Jan 21]

## 1. Overview
This live session covers a **pre-market to midday scalping session on NQ Futures** (Nasdaq E-mini), starting ~9:20 AM ET amid high volatility from news (Trump at Davos, Fed Cook at 10AM, construction spending/pending home sales at 10AM). The trader analyzes multi-timeframe charts (daily, hourly, 5min, 1min), identifies key pivots/value areas, and executes **one major long (counter-trend squeeze ~100-120 points profit)** from low-volume nodes post-W formation near current week VAL (~185). Session evolves into rotational/choppy action between gray boxes (high-volume nodes), with failed short attempts at highs (~465-500). Ends with **late short fade (~50-70 points)** on break of structure post-POC rejection. Emphasis on **patience, liquidity builds, trapped participants**, and protrend bias (bearish below daily Bollinger ~19900s). Total P&L highlights: ~86k on 10 Apex accounts; viewer wins reported (e.g., 6k, 4k).

## 2. Key Concepts & Technical Details
- **Multi-Timeframe Structure & Profiles**:
  - **Daily**: Faded under Bollinger Bands (rare; signals relief/continuation lower). Key pivot **19900s** (900s shorthand); 5-day BB cross possible for liquidity build.
  - **Hourly/Weekly**: Current week developing profile VAL **~185**, thick nodes **200-225/230**, POC **~350**. PD VAL **1940**, PD VAH/POC targets **240/280-350**.
  - **Intraday (5min/1min)**: NY open (~200s), 24h VWAP (~228 gap fill), PDC. Rotations between **gray boxes** (high-volume nodes, e.g., 185-240, 300-350).
  - **Volume Profile (VP) Settings**: Anchored to NY open on 1min; M1/M5 footprints. VAL/VAH/POC shift dynamically (e.g., session VAH ~290s, VAL ~300 late).

- **Trading Strategies & Techniques**:
  - **Counter-Trend Squeeze**: Long after failed auction low (look above/fail PD VAL, reclaim NY open/W formation ~185-200). Targets POC/high-volume nodes (280/300/350). Scale in on dips holding volume; trim into resistance (e.g., PD POC 280 Ninja vs 350 TV discrepancy).
  - **Protrend Fade**: Short overextensions (e.g., post-squeeze highs ~465; break structure below 65s/POC). Bias: Bearish below PD close/19900s; rotational inside value.
  - **Liquidity Traps & Order Flow Biases**:
    - **Trapped Buyers/Sellers**: Aggressive bid traps shorts (morning squeeze); delta divergence (buy-side exhaustion at highs). Large orders (e.g., 271lot seller 212, 180lot bidder 390-435 spoofed).
    - **Imbalances/Failed Auctions**: Gaps (e.g., PDC 228), thin LVNs (low-volume nodes ~230/860 ES). Peak above/lose bid → follow-through (e.g., London high fail).
    - **Rotations**: Gray box to gray box (e.g., 185-240); inside bars build liquidity (no expansion = rotational market).
  - **Correlations**: NQ weak vs ES/RTY/YM (tech rotation); MAG7 inside bars/gaps (Nvidia/TSLA lead squeezes); VIX pivot 18/17.50; Treasuries breakout (30yr high cautionary).
  - **Math/Stats**: ATR high (~73 open); delta/CVD (5min strong upside early, divergence late); % changes (e.g., NVDA +1.79%, MSFT weak).

- **Entry/Exit Rules Observed**:
  - Long: Base above CW VAL/NY open post-gap fill/W; delta positive.
  - Short: Look above/fail VAH/POC/IB high; negative delta/excess highs.
  - Risk: Stops beyond nodes/imbalances (e.g., 77s vs ideal 80s delta).

## 3. Development Tips & Best Practices
- **Coding Tips for Python Algo Translation**:
  - **Volume Profiles**: Use `mplfinance` or custom TPO (Time Price Opportunity) calc on 1min bars anchored to NY open (9:30ET). Detect thick/thin nodes via std dev of TPO counts; alert on VAL/VAH breaches.
  - **Order Flow**: Simulate CVD/delta with `pandas` on tick data (buy vol - sell vol per bar). Thresholds: Aggressive bid > +500 delta/5min; trap signals on exhaustion (divergence vs price).
  - **VWAP Anchors**: Multi-VWAP (24h, NY, session) via cumulative (price*vol)/vol. Deviations >1-2std for entries (e.g., long <0.5std post-reclaim).
  - **Gray Boxes/Nodes**: Cluster high-vol bars (vol > 1.5*mean); use KMeans/DBSCAN for dynamic support/resistance.
  - **Squeezes/Rotations**: Detect via BB squeeze (low vol) + reclaim; rotational bias if inside PD VA (70% time high/low).

- **Best Practices**:
  - **Patience/Confirmation**: Wait for "price acceptance" (close beyond level + vol confirmation); avoid chop between gray boxes.
  - **Scaling**: Feather in on retests (small size early); trim 50% into targets, trail rest on structure breaks.
  - **Pitfalls Avoided**: No front-running squeezes; tight stops wick-outs (e.g., risk delta highs not shelves); tilt from repeated BE stops (self-aware sizing reduction post-2 losses).
  - **Optimization**: Backtest on news days (vol > ATR*1.5); multi-asset confirm (ES > NQ = rotation out tech).

## 4. Tools & Technologies
- **Platforms**: **NinjaTrader** (primary; Flowzone Pro indicator free w/course, upgradeable). TradingView secondary (discrepancies noted, e.g., POC 280 vs 350).
- **Indicators/Data**:
  - **Flowzone Pro**: Custom (VP, CVD/delta, large orders/bookmap-like, flow zones for supply/demand).
  - **Order Flow**: Footprint (M1/M5), delta/CVD, large orders (e.g., 271lot visuals).
  - **Profiles**: VP (NY-anchored 1min), imbalances, POC/VAH/VAL shifts.
  - **Data Sources**: Futures data (NQ/ES/RTY/YM); MAG7 (NVDA/TSLA/MSFT etc.); VIX/Treasuries. APIs: Likely CME for ticks (translate to `yfinance`/`polygon.io` for Python).
- **Dev Stack for Algo**: Python (`numpy/pandas` for profiles, `ta-lib` BB/ATR, `bookmap` sim via tick replay); backtest `backtrader/zipline`; live `ib_insync` or `ccxt` for futures.

## 5. Actionable Insights
- **Implementation Steps**:
  1. Fetch 1min/ tick data (NY session filter 9:30-16ET).
  2. Compute VP/CW profile daily; anchor VWAP/PD levels pre-open.
  3. Signal Long: Price reclaim CW VAL/NY open post-W/gap fill + CVD >0 + vol >mean.
     - Params: Entry ~185-200; scale to 280/300/350; stop beyond LVN (~10pts).
  4. Signal Short: Break POC/IB high + neg delta + trapped buy excess highs.
     - Params: Entry ~465 (65s shorthand); TP1 35s/VAL (~50pts), TP2 20s/PD VAL (~100pts); trail on structure.
  5. Multi-confirm: ES strength (>0.5% vs NQ), VIX <18 pivot.

- **Config/Params**:
  - VP Thresholds: Thick node >20% total vol; LVN <5%.
  - Delta: +500/5min aggressive buy; divergence |price-delta| >2std.
  - Risk: 0.5-1% acct/pt; max 3 attempts/setup.

- **Testing/Validation**:
  - Backtest 2023-2024 news days (vol filter); walk-forward on rotations (sharpe>1.5).
  - Replay: Simulate wicks (e.g., 77-80 delta); stress thin LVNs.
  - Live Paper: Alert on gray box rotations; log tilt metrics (consec BE stops).

## 6. Important Notes & Warnings
- **Risks**: **High vol/news whipsaws** (e.g., Trump/Fed); tight stops wick-outs (3pts cost 200pt trade). Counter-trend squeezes trap (e.g., shorts morning). Tilt from BE repeats (reduce size post-2 losses).
- **Limitations/Caveats**: Platforms differ (Ninja POC vs TV); spoofing (390-435 bidder unfilled). No structure = fast reversals (200pt squeezes). Protrend bearish (under 19900s/26100 long-term).
- **Edge Cases**: Inside bars/rotations (chop; sit out); LVN squeezes (thin/fast); correlations break (tech vs broad mkt). **Always pay yourself** (scale 50% early); anything possible (no bias fixation). Max drawdown on news: Scale 0.25R.